---
description: Conecta tus propios asistentes de inteligencia artificial y herramientas agénticas directamente a las funciones de asistente de aprendizaje de Adobe Learning Manager mediante el protocolo Agent2Agent (A2A) abierto.
jcr-language: en_us
title: Compatibilidad con A2A
exl-id: 888e7b3c-f22c-433a-abc7-8a51890b77bd
contentowner: mmanuel
internal-label: Learning Manager
source-git-commit: 06b32934ea1219574ed03ec605520f97f8f35d31
workflow-type: tm+mt
source-wordcount: '4195'
ht-degree: 1%
---

# Compatibilidad de Agent2Agent (A2A) con Adobe Learning Manager

Adobe Learning Manager muestra un agente de asistente de alumno, `almLearnerAssistant`, a través del protocolo A2A abierto. Cualquier cliente compatible con A2A (incluidos tus propios agentes personalizados o los asistentes de IA de terceros compatibles) puede descubrir sus capacidades y llamarlo directamente, utilizando las credenciales existentes de Adobe Learning Manager OAuth de tu organización.

El agente puede responder a preguntas de aprendizaje basadas en el catálogo de su propia organización, crear rutas de aprendizaje personalizadas de varios cursos y guiar a los alumnos mediante Adobe Learning Manager, todo ello a través de una interfaz estándar y detectable.

## ¿Qué es el A2A y por qué es importante aquí?

Agent2Agent (A2A) es un protocolo abierto y neutral con respecto al proveedor que permite a los agentes independientes de inteligencia artificial descubrir las capacidades de los demás y comunicarse directamente, sin trabajo de integración punto a punto personalizado. En lugar de crear un conector a medida para cada asistente de IA que utilice tu organización, puedes realizar la integración una vez con el protocolo A2A y cualquier cliente compatible con A2A podrá comunicarse con el asistente de aprendizaje de Adobe Learning Manager.

Esto significa que las iniciativas de IA de tu organización (asistentes internos, plataformas de orquestación de agentes o herramientas de terceros compatibles) pueden ofrecer ayuda relacionada con el aprendizaje a tus empleados sin salir de las herramientas que ya utilizan.

## Qué puede hacer tu integración

La tarjeta de agente público de Adobe Learning Manager anuncia tres aptitudes distintas. Cada uno se asigna a una capacidad especializada en segundo plano, pero se expone a usted como un agente único y coherente.


### Preguntas y respuestas de aprendizaje

**answer_assistant**

Responde a preguntas de aprendizaje reales, conceptuales y específicas del contenido basadas en el catálogo de Adobe Learning Manager de la organización: cursos, certificaciones, planes de aprendizaje y ayudas de trabajo. Puede resumir un elemento específico o comparar dos elementos en paralelo.

&quot;¿Cuál es la diferencia entre el curso Agile Foundations y la certificación Scrum Master?&quot;

### Rutas de aprendizaje personalizadas

**learning_path_assistant**

Ejecuta una conversación guiada para comprender el objetivo, la función de destino o la falta de habilidades de un alumno, y produce una ruta de aprendizaje guardada, estructurada y de varios cursos, no solo una respuesta puntual.

&quot;Prepararme para una función de responsable de producto&quot;

### Guía de procedimientos

**Knowledge_Assistant**

Orientación paso a paso para utilizar Adobe Learning Manager como alumno: inscripción en cursos, seguimiento del progreso, insignias y certificados. Se obtiene de la documentación oficial del Experience League.

&quot;¿Cómo me inscribo en un curso en Adobe Learning Manager?&quot;

## Introducción

1. Descubrir la tarjeta del agente

   Recupere la tarjeta del agente pública no autenticada de la ruta de descubrimiento conocida de su dominio de Adobe Learning Manager. Indica al cliente A2A el nombre del agente, sus aptitudes, las versiones de protocolo compatibles, el punto final y cómo autenticarse.

   `<your-alm-domain>` es el host de Adobe Learning Manager en el que inicia sesión su organización, por ejemplo `learningmanager.adobe.com` o un host regional como `learningmanagereu.adobe.com`. Utilice el mismo host para la API de búsqueda y tome el terminal A2A de la tarjeta en lugar de crearlo usted mismo.

   ```
   GET https://<your-alm-domain>/.well-known/agent-card.json
   Accept: application/json
   ```

2. Autenticar con el token de Adobe Learning Manager OAuth

   Cada llamada después de la detección requiere un token de acceso de Adobe Learning Manager válido en el encabezado `Authorization`. El token debe emitirse *para el alumno* en nombre del cual actuará el agente. Si su organización aún no dispone de una integración de emisión de tokens, consulte [Obtención de un token de acceso de alumno](#obtain-token).

   ```
   Authorization: oauth <your-access-token>
   ```

3. Enviar un mensaje

   POST una solicitud JSON-RPC a la dirección URL en `supportedInterfaces` de la tarjeta del agente. El ejemplo siguiente usa A2A 1.0 (`SendMessage`). Use `SendStreamingMessage` con `Accept: text/event-stream` para recibir la respuesta de forma incremental. Los clientes A2A 0.3 heredados pueden seguir usando `message/send` / `message/stream`.

   ```
   POST <endpoint from supportedInterfaces>
   Content-Type: application/json
   Accept: application/json
   A2A-Version: 1.0
   Authorization: oauth <your-access-token>
   
   {
     "jsonrpc": "2.0",
     "id": "<unique-request-id>",
     "method": "SendMessage",
     "params": {
       "message": {
         "messageId": "<unique-message-id>",
         "role": "ROLE_USER",
         "parts": [{ "text": "What courses are available on leadership?" }]
       }
     }
   }
   ```

4. Lee la respuesta y sigue la conversación

   Unir el texto del agente en orden, mostrar citas y enviar seguimientos con el `contextId` devuelto (y `taskId` cuando el agente está esperando entrada).

## Tarjeta del agente, aptitudes y tarjeta ampliada

La tarjeta del agente en `/.well-known/agent-card.json` es pública y no requiere un token. Almacénelo en caché, pero actualícelo periódicamente o siempre que un extremo anunciado deje de funcionar, por lo que los cambios en el extremo y la capacidad no requieren una versión del cliente. Omita los campos que no reconozca.

| Campo | ¿Qué contiene? |
| --- | --- |
| `name` | `almLearnerAssistant` |
| `supportedInterfaces[]` | Una entrada por versión de protocolo, cada una con `url`, `protocolBinding` (`JSONRPC`) y `protocolVersion` (`1.0` y `0.3`). Ambas entradas apuntan actualmente a la misma dirección URL; elija el que coincida con la versión de su cliente. |
| `capabilities` | `streaming: true`, `extendedAgentCard: true`. Las notificaciones push no se anuncian. |
| `defaultInputModes` | `text/plain`, `application/json` (JSON se usa para [referencias de objetos de aprendizaje](#entities)) |
| `defaultOutputModes` | `text/plain` (los datos estructurados como las citas se entregan como partes de datos JSON) |
| `securitySchemes` / `securityRequirements` | Autenticación HTTP `bearer` con el token de acceso de Adobe Learning Manager; consulte [Autenticación](#auth). El esquema actualmente también contiene `bearerFormat: "JWT"`; Los tokens de acceso de Adobe Learning Manager son **cadenas opacas, no JWT**, así que no las decodifiques ni las valides como JWT. |
| `skills[]` | Las tres habilidades siguientes, cada una con `id`, `name`, `description`, `tags` y `examples`. La tarjeta ampliada muestra las aptitudes habilitadas para la cuenta del alumno que ha iniciado sesión. |

| ID de aptitud | Nombre | Utilícelo para |
| --- | --- | --- |
| `answer_assistant` | Asistente de respuestas | Preguntas de aprendizaje basadas en su catálogo; buscar contenido por tema, aptitud o función; resumir un objeto de aprendizaje o comparar dos o más. |
| `learning_path_assistant` | Asistente de rutas de aprendizaje | Conversación de varias vueltas que crea una ruta de aprendizaje personalizada y con varios cursos hacia un objetivo o una función. |
| `knowledge_assistant` | Asistente de conocimientos | Cómo usar Adobe Learning Manager *como alumno* (inscripción, progreso, insignias, certificados, navegación), obtenido del Experience League. No está destinado a tareas de administrador, autor o responsable. |

**No se elige la aptitud.** Cada solicitud va al mismo punto final. El agente lee el último mensaje del alumno y el historial de conversaciones y lo dirige a la capacidad adecuada. Reenvíe las palabras del alumno exactamente como se ha introducido. No agregue instrucciones de enrutamiento como, por ejemplo, &quot;enviar esto al asistente de ruta de aprendizaje&quot;.

### Tarjeta pública frente a tarjeta extendida (autenticada)

Dado que `capabilities.extendedAgentCard` es `true`, un cliente autenticado puede llamar a `GetExtendedAgentCard` (A2A 1.0) en el extremo del agente con el token del alumno:

```
{ "jsonrpc": "2.0", "id": "<unique-request-id>", "method": "GetExtendedAgentCard", "params": {} }
```

|  | Tarjeta pública | Tarjeta extendida |
| --- | --- | --- |
| Cómo obtenerlo. | `GET /.well-known/agent-card.json`, sin token | `GetExtendedAgentCard` con el token de acceso del alumno |
| Aptitudes enumeradas | Una descripción genérica de lo que puede hacer el asistente del alumno. | Solo las capacidades habilitadas para la cuenta del alumno. |
| Utilícelo para | Detección antes de iniciar sesión | Decidir qué funciones ofrecer una vez que el alumno haya iniciado sesión |

La aptitud `id`, `name`, `description`, `tags` y `examples` de la tarjeta extendida puede diferir de la tarjeta pública y pueden diferir entre cuentas. Esto es de esperar. Después de la autenticación, use la tarjeta ampliada y no codifique los ID de aptitudes de la tarjeta pública. Las habilidades son informativas de cualquier forma: las solicitudes siempre van al mismo punto final y el agente realiza el enrutamiento.

## Autenticación {#auth}

| Propiedad | Valor |
| --- | --- |
| Encabezado | `Authorization: oauth <access-token>` (recomendado). También se acepta `Authorization: Bearer <access-token>`, que coincide con el esquema de portador HTTP anunciado en la tarjeta del agente. |
| Tipo de token | Un token de acceso de **alumno** (contexto de usuario) para la persona que utiliza el asistente. El agente responde como ese alumno, utilizando su visibilidad del catálogo, las inscripciones y las rutas de aprendizaje guardadas. |
| Formato de token | Cadena opaca. Trátelo como un secreto y no intente analizarlo (la sugerencia `bearerFormat: "JWT"` de la tarjeta del agente no se aplica). |
| Origen de token | Una aplicación Adobe Learning Manager OAuth en su cuenta. Consulte [Obtención de un token de acceso de alumno](#obtain-token) |
| ¿Quién es el que llama? | La cuenta y el alumno se toman **solo** del token de acceso. No se necesitan identificadores de cuenta o usuario en los encabezados ni en el cuerpo de la solicitud, y se omiten los que se envían. |
| Descubrimiento | `/.well-known/agent-card.json` no necesita ningún token. |

**Controlar tokens caducados.** Los errores de autenticación devuelven **HTTP 401**, no un error de JSON-RPC. El cuerpo de la respuesta depende del motivo por el que se rechazó el token:

| Situación | Cuerpo 401 |
| --- | --- |
| No hay encabezado `Authorization` o un valor que no sea un token con el formato correcto | Página de error del HTML (`Content-Type: text/html`) |
| Token con el formato correcto que ha caducado, se ha revocado o se desconoce | JSON (`Content-Type: application/json`), por ejemplo `{"status":"UNAUTHORIZED","title":"Execution Error","source":{"info":"Invalid token", ...}}` |

Lo mismo se aplica a las solicitudes de transmisión: el 401 se devuelve como una respuesta HTTP normal, no como un evento de flujo. Basa tu lógica solo en el código de estado: en cualquier 401, actualice o vuelva a obtener el token; a continuación, vuelva a intentar la solicitud una vez. Si el reintento también devuelve 401, deténgase y solicite al alumno que inicie sesión de nuevo. Un error 401 causado por un encabezado que falta o que no está bien formado no se corregirá mediante la actualización, por lo que debe comprobar cómo se crea el encabezado. No analice el cuerpo ni dependa de sus campos, y no confíe en que esté presente un encabezado `WWW-Authenticate`.

No copie cookies del navegador, credenciales de sesión del navegador u otros encabezados generados por el navegador en una integración A2A, nunca incluya tokens en el código y nunca escriba tokens en registros ni los incluya en direcciones URL. Cuando un alumno cierre sesión o cambie de cuenta, borre cualquier tarjeta ampliada almacenada en caché y el estado de conversación.

### Obtener un token de acceso de alumno {#obtain-token}

El extremo A2A utiliza el flujo de código de autorización estándar de Adobe Learning Manager OAuth 2.0. Todas las direcciones URL de OAuth utilizan el mismo `<your-alm-domain>` que la tarjeta del agente. Encontrará todos los detalles en el [Manual del desarrollador](https://experienceleague.adobe.com/es/docs/learning-manager/using/integration/developer-manual).

1. **Registrar una aplicación.** Un administrador de integración crea una aplicación en Adobe Learning Manager (*Administrador de integración → Aplicaciones → Registrar*) con su URL de redirección y los ámbitos `learner:read` y `learner:write`. `learner:write` es necesario para las acciones que cambian los datos del alumno, como guardar una ruta de aprendizaje personalizada. Anote los `client_id` y `client_secret`.
2. **Enviar al alumno para que inicie sesión.**

   ```
   GET https://<your-alm-domain>/oauth/o/authorize?client_id=<client_id>&redirect_uri=<redirect_uri>&state=<random>&scope=learner:read,learner:write&response_type=CODE
   ```

   Después de iniciar sesión, el alumno se redirige a `redirect_uri` con `code`. Compruebe que `state` coincide.
3. **Intercambie el código para los tokens** (lado del servidor):

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'code=<code>'
   ```

   La respuesta contiene `access_token`, `refresh_token` y `expires_in` (segundos). Almacene el token de actualización de forma segura para ese alumno.
4. **Actualizar antes o al caducar** (y en cualquier HTTP 401 del agente):

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token/refresh' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'refresh_token=<refresh_token>'
   ```

   Utilice `expires_in` de la respuesta para programar la próxima actualización en lugar de suponer una duración fija. Si la actualización falla, envíe de nuevo al alumno mediante el inicio de sesión.

Mantén `client_secret` y actualiza los tokens en tu servidor. Solo para pruebas rápidas, un administrador de integración puede generar un token de alumno de corta duración a partir de *Recursos del desarrollador → Tokens de acceso para pruebas y desarrollo*; no utilice esos tokens en la producción.

## Versiones de protocolo (1.0 y 0.3)

El mismo punto final sirve para ambas versiones. El encabezado de solicitud `A2A-Version` elige la versión: enviar `A2A-Version: 1.0` para A2A 1.0; las solicitudes sin encabezado o con `A2A-Version: 0.3` se tratan como A2A 0.3. Utilice una versión de forma coherente en una conversación. Las nuevas integraciones deben utilizar 1.0; la compatibilidad con 0.3 se proporciona y puede retirarse en una futura versión.

| Concepto | Se recomienda A2A 1.0 | A2A 0.3 (heredado) |
| --- | --- | --- |
| Encabezado de versión | `A2A-Version: 1.0` | omitir |
| Enviar (bloqueo) | `SendMessage` | `message/send` |
| Enviar (streaming) | `SendStreamingMessage` | `message/stream` |
| Obtener / cancelar una tarea | `GetTask`, `CancelTask` | `tasks/get`, `tasks/cancel` |
| Función de usuario | `"role": "ROLE_USER"` | `"role": "user"` |
| Parte de texto | `{"text": "..."}` | `{"kind": "text", "text": "..."}` |
| parte de datos JSON | `{"data": {...}, "mediaType": "application/json"}` | `{"kind": "data", "data": {...}}` |
| Envolvente de eventos de transmisión | `result.task`, `result.statusUpdate`, `result.artifactUpdate` | `result.kind` = `task`, `status-update`, `artifact-update` |
| Estados de tareas | `TASK_STATE_WORKING`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_COMPLETED`, ... | `working`, `input-required`, `completed`, ... |
| Respuesta no en streaming | Tarea en `result.task` | Tarea directamente en `result`, con `"kind": "task"`; los mensajes llevan `"kind": "message"` |
| Tarjeta de agente ampliada | `GetExtendedAgentCard` | `agent/getAuthenticatedExtendedCard` |
| Fin del turno | Una actualización de estado cuyo estado es `TASK_STATE_COMPLETED`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` o `TASK_STATE_REJECTED`; entonces el flujo se cierra | La actualización de estado con `"final": true` |

El resto de esta página muestra ejemplos de A2A 1.0; aplique la asignación anterior para 0,3.

## Envío de solicitudes

### Solicitud de streaming

```
curl --no-buffer '<endpoint from supportedInterfaces>' \
  --request POST \
  --header 'Authorization: oauth <access-token>' \
  --header 'Content-Type: application/json' \
  --header 'Accept: text/event-stream' \
  --header 'A2A-Version: 1.0' \
  --data-raw '{
    "jsonrpc": "2.0",
    "id": "<unique-request-id>",
    "method": "SendStreamingMessage",
    "params": {
      "message": {
        "messageId": "<unique-message-id>",
        "contextId": "<contextId from a previous turn, or omit>",
        "role": "ROLE_USER",
        "parts": [{ "text": "<learner message>" }]
      }
    }
  }'
```

### Solicitud que no es de transmisión

Use `"method": "SendMessage"` y `Accept: application/json`. La llamada regresa una vez que el turno ha terminado. Las respuestas suelen tardar entre 5 y 30 segundos, por lo que debe establecer un tiempo de espera de cliente de al menos 120 segundos.

### Campos de solicitud

| Campo | Obligatorio | Notas |
| --- | --- | --- |
| `id` | Sí | Id. de solicitud JSON-RPC. Nuevo valor para cada solicitud. |
| `message.messageId` | Sí | Nuevo valor único para cada turno. |
| `message.role` | Sí | `ROLE_USER` |
| `message.parts` | Sí | Un fragmento de texto con el mensaje del alumno, además de un fragmento de datos JSON opcional para las referencias de objetos de aprendizaje. Se rechazan otros tipos de partes (archivos, imágenes, bytes sin procesar). |
| `message.contextId` | No | Omitir en el primer turno: el agente crea uno y lo devuelve. Envíalo en cada seguimiento. |
| `message.taskId` | No | Envíelo para responder a una tarea que está esperando una entrada (`INPUT_REQUIRED`). No enviar nunca el identificador de una tarea finalizada. |
| `configuration` | No | Configuración de solicitud A2A 1.0 opcional. `historyLength` limita el `history` devuelto (`0` no devuelve ninguno). `returnImmediately: true` hace que `SendMessage` regrese inmediatamente con una tarea de `TASK_STATE_WORKING`, que luego sondea con `GetTask`. Se omite `acceptedOutputModes` (el resultado siempre es texto más partes de datos JSON). El campo 0.3 `blocking` no tiene efecto en las solicitudes 1.0. |

## Conversaciones, tareas y estados de tareas

El trabajo se procesa como **tareas** (`taskId`) dentro de una **conversación** (`contextId`). Una conversación puede contener muchas tareas y una tarea puede abarcar varias vueltas mientras espera la entrada. Ambos identificadores se devuelven en el primer evento de una respuesta de transmisión y en `result.task` para una respuesta que no es de transmisión.

| Estado | Significado | Qué debe hacer el cliente |
| --- | --- | --- |
| `TASK_STATE_WORKING` | Se está generando la respuesta. | Sigue leyendo el arroyo. |
| `TASK_STATE_COMPLETED` | El turno está hecho. | Muestra la respuesta. Para un seguimiento, envíe un nuevo mensaje con los mismos `contextId` y **no** `taskId`. |
| `TASK_STATE_INPUT_REQUIRED` | El agente le preguntó algo al alumno y está esperando (típico en las conversaciones de la ruta de aprendizaje). | Muestra la pregunta. Envía la respuesta del alumno con los mismos `contextId` **y** que `taskId`. |
| `TASK_STATE_FAILED` / `TASK_STATE_REJECTED` / `TASK_STATE_CANCELED` | El turno terminó sin respuesta. | Mostrar un error y dejar que el alumno vuelva a intentarlo. |
| Otros estados (p. ej. `TASK_STATE_AUTH_REQUIRED`, `TASK_STATE_UNSPECIFIED`) | Este agente no lo utiliza actualmente. | Si se recibe, trátelo como el final del turno y muestre un error. |

Los seguimientos que incluyen solo `contextId` conservan el historial de conversaciones, pero inician una nueva tarea. `TASK_STATE_COMPLETED` es el final de un turno, no necesariamente el final de una conversación de varias vueltas.

Puede obtener una tarea más adelante con `GetTask` (`{"id": "<taskId>"}`), que devuelve la tarea con sus `history` y `artifacts` completos. Agregue `"historyLength": 0` si solo necesita el estado actual: `history` está vacío o ausente. Cancelar una tarea en ejecución con `CancelTask` (`{"id": "<taskId>"}`); devuelve la tarea con `TASK_STATE_CANCELED`.

**La forma de la respuesta difiere según el método.** `GetTask` y `CancelTask` devuelven la tarea *directamente* en `result`. `SendMessage` lo envuelve en `result.task`:

```
// GetTask / CancelTask
{ "jsonrpc": "2.0", "id": "1",
  "result": { "id": "<taskId>", "contextId": "<contextId>", "status": { "state": "TASK_STATE_COMPLETED" }, "history": [ … ], "artifacts": [ … ] } }

// SendMessage
{ "jsonrpc": "2.0", "id": "1", "result": { "task": { "id": "<taskId>", … } } }
```

Para generar la respuesta a partir de un resultado de `GetTask` (por ejemplo, después de `returnImmediately: true`), consulte Lectura de respuestas que no son de transmisión.

## Lectura de respuestas de transmisión

La respuesta es Eventos enviados por el servidor. Cada evento es una línea que comienza por `data:` y contiene una respuesta JSON-RPC; los eventos están separados por una línea en blanco. Los eventos pueden usar `\r\n` finales de línea: controlan `\n\n` y `\r\n\r\n` como separadores. Las lecturas de red pueden dividir o combinar eventos, por lo que el búfer hasta que se produzca un evento completo y, a continuación, analizar su JSON.

En el ejemplo abreviado siguiente, los eventos largos se ajustan y `…` marca el contenido omitido para facilitar su lectura. En el cable, cada evento es una sola línea `data:` que contiene JSON completo.

```
data: {"jsonrpc":"2.0","id":"1","result":{"task":{"id":"<taskId>","contextId":"<contextId>","status":{"state":"TASK_STATE_WORKING"}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_WORKING","message":{"messageId":"…","role":"ROLE_AGENT",
       "parts":[{"text":"The following"}],
       "metadata":{"isFullResponse":false,"respondingEntity":["…"]}}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{… "parts":[{"text":" courses are available"}] …}}}

data: {"jsonrpc":"2.0","id":"1","result":{"artifactUpdate":{"taskId":"<taskId>","artifact":{"artifactId":"…","name":"citations",
       "parts":[{"data":{"metadata":{"1":[{"lo_id":"1234567","lo_type":"course","lo_name":"…"}]}}}],
       "metadata":{"isFullResponse":false}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_COMPLETED","timestamp":"…"}}}}
```

### Creación del texto de respuesta

1. Cada mensaje de `statusUpdate` contiene una pequeña **parte** de la respuesta (unas pocas palabras). Anexe las `text` partes en orden de llegada.
2. **Omitir texto y marcos estructurados en mensajes cuyo `metadata.isFullResponse` es `true`.** Al final de un turno, el agente vuelve a enviar una copia consolidada de la respuesta; anexarla mostraría la respuesta dos veces. (La copia también puede estar vacía.)
3. **Combina siempre `citations` artefactos, incluidos los que tienen `isFullResponse: true`,** escritos por el número de marcador. La copia consolidada repite las citas que ya tenga, y la combinación mediante clave elimina los duplicados. Algunas respuestas proporcionan citas *solo* en la copia consolidada, por lo que si se omite se perderán. Ver [Citas](#structured).
4. Algunas actualizaciones de estado tienen un `message` vacío; omítalos.
5. Las partes de datos con `"type": "reasoning"` son notas de progreso sobre lo que está haciendo el agente. Mostrar `text` como indicador de progreso, u omitirlos; no son parte de la respuesta. Ejemplo: `{"type": "reasoning", "reasoningType": "thinking", "text": "Searching for the right courses…"}`. `reasoningType` es informativo y pueden aparecer nuevos valores.
6. El turno termina con una actualización de estado en uno de los estados de fin de turno enumerados en las versiones de Protocolo; el flujo se cierra.

## Lectura de respuestas que no son de transmisión

`SendMessage` devuelve `result.task` una vez completado el turno (abreviado; campos como `messageId` y `artifactId` se omiten y `…` marca contenido omitido):

```
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "task": {
      "id": "<taskId>",
      "contextId": "<contextId>",
      "status": { "state": "TASK_STATE_COMPLETED", "timestamp": "…" },
      "history":   [ { "role": "ROLE_AGENT", "parts": [{ "text": "The following" }], "metadata": { "isFullResponse": false } },
                     { "role": "ROLE_AGENT", "parts": [{ "text": " courses are" }],  "metadata": { "isFullResponse": false } },
                     {},
                     … ],
      "artifacts": [ { "name": "citations", "parts": [ { "data": { "metadata": { "1": [ … ] } }, "mediaType": "application/json" } ],
                       "metadata": { "isFullResponse": true } } ]
    }
  }
}
```

La respuesta es **no** en `status.message`. Crea de la misma forma que para el streaming: unir las `text` partes de las `ROLE_AGENT` entradas en `history` en orden, omitiendo entradas con `metadata.isFullResponse: true` y entradas vacías (`history` puede contener `{}` objetos desnudos sin `role` o `parts`). Lee citas de **cada** artefacto `citations`, combinándolas por número de cita. En las respuestas que no se transmiten, los artefactos de citas suelen llevar `isFullResponse: true`, por lo que **no los omitas**, o la respuesta no tendrá fuentes.

**Tareas de varias vueltas.** Cuando responde a una tarea que está esperando una entrada (mismo `taskId`), el `history` devuelto todavía contiene los mensajes del agente de las vueltas anteriores de esa tarea. No se incluyen los mensajes propios del alumno. Para mostrar sólo la nueva respuesta, recuerde cuántas `history` entradas tenía la respuesta anterior para esa tarea y procese únicamente las entradas que estaban después de esa posición.

## Citas y datos estructurados

### Citas

El texto de respuesta contiene marcadores como `[^1]` o `[^8][^9]`. Cada marcador se resuelve mediante un artefacto denominado `citations`. Su parte de datos asigna el número de marcador a una **matriz** de orígenes (un marcador puede hacer referencia a varios orígenes). Cuando se transmite, una cita suele llegar dos veces: una vez como secuencias de respuesta y otra vez en la copia consolidada (`isFullResponse: true`). En las respuestas que no son de transmisión, puede aparecer *solo* en la copia consolidada. Procese siempre todos los artefactos de `citations`, independientemente de `isFullResponse`, marcados por el número de marcador, por lo que los duplicados se contraen y no se pierde nada.

Los campos de origen dependen de la base de la respuesta:

| Tipo de respuesta | Campos de origen | Cómo mostrar |
| --- | --- | --- |
| Contenido de catálogo (cursos, programas de aprendizaje, certificaciones, ayudas de trabajo) | `lo_id`, `lo_type`, `lo_name` | Mostrar `lo_name`. Para obtener más información, llame a `GET /primeapi/v2/learningObjects/{lo_type}:{lo_id}` (por ejemplo, `course:1234567`). Tenga en cuenta que `lo_id` es una cadena numérica (por ejemplo, `"1234567"`), mientras que las referencias de entidad utilizan el formato con prefijo. |
| Instrucciones (Experience League) | `document_name`, `document_url`, `url`, `document_id` | Mostrar `document_name`; vínculo a `document_url` (reserva `url`). Puede ser `null`: mostrar el nombre sin un vínculo. |

```
{ "artifactUpdate": { "taskId": "<taskId>", "contextId": "<contextId>",
  "artifact": { "artifactId": "…", "name": "citations",
    "parts": [ { "data": { "metadata": {
      "1": [ { "lo_id": "1234567", "lo_type": "course", "lo_name": "Introduction to Data Analytics" } ]
    } } } ] } } }
```

Las partes de datos de citas pueden o no llevar `"mediaType": "application/json"`; identifíquelas por el nombre del artefacto `citations`, no por `mediaType`. Trate cualquier otro campo de una cita como interno y no lo muestre.

### Marcos estructurados

Además de texto y citas, el agente puede enviar marcos estructurados como partes de datos JSON dentro de un mensaje de estado o como artefactos con nombre. Despacho en el artefacto `name` o en `data.type`, y mantenga el texto y los marcos en el orden en que llegan. Ignore los tipos que no reconoce. Los marcos también se repiten en la copia `isFullResponse: true` consolidada al final de un turno; omitir esa copia, en cuanto al texto, evita mostrarlas dos veces. (Las citas son la excepción; véase más arriba).

| Tipo | Donde | Propósito |
| --- | --- | --- |
| `citations` | nombre del artefacto | Fuentes de marcadores de respuesta (arriba) |
| `reasoning` | parte de datos en mensaje de estado | Notas de progreso (opcional para mostrar): `{"type": "reasoning", "reasoningType": "…", "text": "…"}` |
| `TOPIC_TREE_CARD` | parte de datos en mensaje de estado | Temas propuestos para una ruta de aprendizaje que el alumno debe confirmar o cambiar |
| `LEARNING_PATH` | parte de datos en mensaje de estado | La ruta de aprendizaje generada |
| `PERSONALIZED_PATH_SAVED` | parte de datos en mensaje de estado | Confirmación de que se ha guardado una ruta |

## Preguntar sobre un objeto de aprendizaje específico

Para resumir, preguntar o comparar objetos de aprendizaje específicos, identifíquelos primero con la API de búsqueda de Adobe Learning Manager y, a continuación, haga referencia a ellos en el mensaje con marcadores de posición `{1}`, `{2}`, ... y un elemento de datos JSON que define cada marcador de posición.

### &#x200B;1. Buscar el objeto de aprendizaje

```
curl --get 'https://<your-alm-domain>/primeapi/v2/search' \
  --header 'Authorization: oauth <access-token>' \
  --data-urlencode 'query=<search text>' \
  --data-urlencode 'page[limit]=5' \
  --data-urlencode 'autoCompleteMode=true' \
  --data-urlencode 'sort=relevance' \
  --data-urlencode 'matchType=phrase' \
  --data-urlencode 'filter.loTypes=course,learningProgram,certification,jobAid' \
  --data-urlencode 'filter.ignoreEnhancedLP=false' \
  --data-urlencode 'filter.snippetTypes=courseName,lpName,certificationName,jobAidName' \
  --data-urlencode 'include=model.instances' \
  --data-urlencode 'persistSearchHistory=false' \
  --data-urlencode 'highlightResults=false'
```

Solo se requiere `query` y se necesita `include=model.instances` para obtener `instanceId`. El resto de parámetros son configuraciones sugeridas para un selector orientado al alumno: `filter.loTypes`/`filter.snippetTypes` restringe los resultados a los tipos de objetos de aprendizaje admitidos y sus nombres, `autoCompleteMode` y `matchType=phrase` ajustan la coincidencia de tipos anticipados y `persistSearchHistory=false` mantiene estas búsquedas fuera del historial de búsquedas del alumno.

| Campo de entidad | Tomarlo de la respuesta de búsqueda | Ejemplo |
| --- | --- | --- |
| `loId` | `data[].relationships.model.data.id` (reserva `data[].id`) | `course:1234567` |
| `loType` | `data[].attributes.modelSubType` | `course` |
| `name` | `data[].attributes.name` | Introducción a Data Analytics |
| `instanceId` | Buscar la entrada `included[]` con `type: "learningObject"` y el mismo `id` que `loId`. Sus valores `relationships.instances.data[].id` identifican sus instancias. Busque esos id. entre las `included[]` entradas con `type: "learningObjectInstance"` y prefiera la que tiene `isDefault: true` y `state: "Active"`. Recomendado pero opcional: si no hay una instancia activa predeterminada, use cualquier instancia activa u omita `instanceId`; el agente sigue respondiendo desde el objeto de aprendizaje. | `course:1234567_7654321` |

### &#x200B;2. Menciónelo en el mensaje

```
"message": {
  "messageId": "<unique-message-id>",
  "contextId": "<contextId, or omit>",
  "role": "ROLE_USER",
  "parts": [
    { "text": "Summarize {1}." },
    { "mediaType": "application/json",
      "data": { "entities": {
        "1": { "type": "LO", "loId": "course:1234567", "loType": "course",
               "instanceId": "course:1234567_7654321",
               "name": "Introduction to Data Analytics" } } } }
  ]
}
```

Cada marcador de posición del texto debe tener una clave coincidente en `entities`. Otros ejemplos: &quot;¿Cuáles son los requisitos previos para {1}?&quot;, &quot;¿Qué aprenderé después de completar {1}?&quot;, &quot;Explicar tema de {1}.&quot;, &quot;Crear un plan de revisión basado en {1}.&quot;

### &#x200B;3. Comparación de dos objetos de aprendizaje

Utilice una clave por objeto de aprendizaje en el mismo elemento de datos:

```
"parts": [
  { "text": "Which of {1} and {2} is more suitable if I want to learn advanced computer architecture?" },
  { "mediaType": "application/json",
    "data": { "entities": {
      "1": { "type": "LO", "loId": "<first loId>",  "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" },
      "2": { "type": "LO", "loId": "<second loId>", "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" } } } }
]
```

## Conversaciones personalizadas sobre rutas de aprendizaje

Empieza con un mensaje normal como, por ejemplo, &quot;Crea una ruta de aprendizaje personalizada para ayudarme a convertirme en ingeniero de datos&quot;. No se necesita ningún parámetro especial. La conversación se desarrolla luego en varios giros:

1. **Detección de objetivos**: el agente pregunta sobre la función, el objetivo, el periodo de tiempo, el tiempo semanal y la experiencia previa del alumno. El turno termina en `INPUT_REQUIRED`.
2. **Confirmación de tema**: el agente envía un `TOPIC_TREE_CARD`; el alumno lo confirma o solicita cambios.
3. **Comprobación de competencia**: el alumno puede realizar una breve prueba, describir la experiencia anterior u omitir.
4. **Revisión de ruta**: el agente envía un `LEARNING_PATH`, normalmente entre un texto de introducción y un mensaje de guardar/ajustar. El alumno puede hacer preguntas, añadir/eliminar/sustituir/reordenar cursos o cambiar el objetivo.
5. **Guardar**: &quot;Guarda esta ruta de aprendizaje&quot;. devuelve `PERSONALIZED_PATH_SAVED`. Si se produce un error al guardar (no se puede utilizar el contenido, se ha alcanzado el límite de rutas de acceso guardadas, el servicio no está disponible), el agente explica el motivo en el texto: mostrarlo.

Para cada respuesta del alumno: envíelo al mismo extremo, reutilice `contextId` (y `taskId` mientras el estado sea `INPUT_REQUIRED`), utilice nuevos valores `id`/`messageId` y reenvíe las palabras del alumno sin volver a escribirlas.

Respuestas típicas del alumno durante la conversación: &quot;Actualmente soy ingeniero de software y puedo pasar cinco horas a la semana.&quot;, &quot;Ya conozco Python básico y SQL.&quot;, &quot;Estos temas se ven bien. Continuar.&quot;, &quot;Reemplazar el segundo curso con algo centrado en Apache Spark.&quot;, &quot;Guardar esta ruta de aprendizaje.&quot;

```
{ "type": "TOPIC_TREE_CARD",
  "title": "Cloud Data Engineering Foundations",
  "topics": [ { "title": "ETL/ELT Architecture and Ingestion Patterns",
                "description": "…", "target_level": "Intermediate",
                "subtopics": [ { "title": "ETL vs ELT" }, { "title": "CDC patterns" } ] } ] }

{ "type": "LEARNING_PATH",
  "pathName": "…", "pathDescription": "…", "totalDurationSecs": 14400, "timeframe": "…",
  "courses": [ { "courseID": "…", "courseName": "…", "courseDescription": "…", "loDuration": 3600,
                 "thumbnailUrl": "…", "courseType": "…",
                 "modules": [ { "moduleId": "…", "moduleName": "…", "contentType": "…",
                               "loResourceType": "…", "resourceType": "…", "duration": 1200 } ] } ] }

{ "type": "PERSONALIZED_PATH_SAVED", "title": "…", "pathId": "…" }
```

Los cursos de fuera del catálogo pueden tener `null` `courseID` e incluir `externalUrl`, `externalProvider` y `channel`.

## Diagnóstico: `respondingEntity`

Los mensajes y artefactos del agente llevan `metadata.respondingEntity`, una matriz que nombra la capacidad interna que produjo la respuesta. En las pruebas de integración y la telemetría resulta útil confirmar que una pregunta se ha enviado de la forma prevista.

| Valor que puede ver | Petición típica |
| --- | --- |
| `yukonGenAiAgent` (los artefactos de citas pueden mostrar `yukon_genai_agent`) | Preguntas sobre el contenido de aprendizaje; buscar cursos, certificaciones, planes de aprendizaje o ayudas de trabajo por tema, aptitud o función; resumir o comparar objetos de aprendizaje; preguntas enviadas con `entities` |
| `knowledgeAgent` | Preguntas explicativas sobre el uso de Adobe Learning Manager |
| `plpAgent` | Conversaciones de rutas de aprendizaje |
| `orchestratoragent` | Saludos y preguntas generales de &quot;¿qué puedes hacer?&quot; respondidas directamente |

Tratarlo sólo como diagnóstico: los valores pueden cambiar y su ortografía puede variar según los eventos de la misma respuesta (por ejemplo, `yukonGenAiAgent` en los mensajes, pero `yukon_genai_agent` en los artefactos de citas o `knowledgeAgent` y `knowledgeagent`), así que normalícelos antes de comparar (en minúsculas y quite `_`). Puede que no exista (no rechace una respuesta válida debido a ello) y nunca debe utilizarse para la autorización o para enviar solicitudes en el lado del cliente.

## Errores {#errors}

Los errores de protocolo se devuelven como un objeto JSON-RPC `error` con **HTTP 200**. Cuando `error.data` contiene una entrada `google.rpc.ErrorInfo`, su `reason` es un código estable legible por máquina; prefiérelo sobre el texto del mensaje.

Esto también se aplica a `SendStreamingMessage`: si se rechaza la solicitud (por ejemplo, parámetros no válidos o un mensaje enviado a una tarea finalizada), la respuesta es un único error de JSON-RPC con `Content-Type: application/json`, no una secuencia de eventos. Compruebe la respuesta `Content-Type` antes de analizarla como Eventos enviados por el servidor.

```
{ "jsonrpc": "2.0", "id": "1",
  "error": { "code": -32001, "message": "Task not found",
    "data": [ { "@type": "type.googleapis.com/google.rpc.ErrorInfo",
                "reason": "TASK_NOT_FOUND", "domain": "a2a-protocol.org", "metadata": {} } ] } }
```

| Código | Razón | Si se solicita |
| --- | --- | --- |
| HTTP 401 | — | Falta el token, está mal formado, ha caducado o es desconocido. El cuerpo es el HTML de un token no disponible o con un formato incorrecto y de un JSON de un token caducado o desconocido (consulte [Autenticación](#auth)). Utilice solo el código de estado: compruebe que el encabezado está presente y bien formado, actualice el token e inténtelo de nuevo una vez; si vuelve a fallar, pida al alumno que inicie sesión. |
| HTTP 429 | — | Demasiadas solicitudes. Si hay un encabezado `Retry-After`, espere tanto; de lo contrario retrocede exponencialmente. No lo intente de nuevo en un bucle cerrado. |
| `-32601` | — | Nombre de método desconocido (compruebe los nombres de método de la versión del protocolo). |
| `-32602` | `INVALID_PARAMS` | Solicitud no válida; por ejemplo, falta `message`. Los detalles del campo están en `error.data`. |
| `-32001` | `TASK_NOT_FOUND` | `GetTask`/`CancelTask` para una tarea desconocida. |
| `-32002` | `TASK_NOT_CANCELABLE` | Cancelar una tarea que ya ha finalizado. |
| `-32004` | `UNSUPPORTED_OPERATION` | Enviar un mensaje a una tarea finalizada (p. ej., reutilizar el `taskId` de un turno completado). Envíe el seguimiento solo con `contextId`. |
| `-32005` | `CONTENT_TYPE_NOT_SUPPORTED` | Tipo de artículo no compatible, por ejemplo, un archivo o una imagen. |
| `-32009` | `VERSION_NOT_SUPPORTED` | El encabezado `A2A-Version` está establecido en una versión distinta de `1.0` o `0.3`, o en un método solo de la versión 1.0 (como `GetExtendedAgentCard`) denominado 0.3. |

Los códigos anteriores se aplican a las solicitudes A2A 1.0. Las solicitudes A2A 0.3 pueden recibir un `-32603` genérico para algunos de estos casos (por ejemplo, cancelar una tarea finalizada).

Si el propio agente no puede completar una respuesta (por ejemplo, un servicio dependiente no está disponible temporalmente), suele responder con un mensaje de texto explicativo en lugar de con un error: mostrarlo al alumno.

## Límites y funciones no compatibles

| Tema | Detalles |
| --- | --- |
| Limitación de velocidad | Las solicitudes tienen un porcentaje limitado por alumno. Los límites exactos no se publican y pueden cambiar; diseña para un único alumno interactivo (una solicitud a la vez, esperando cada respuesta) y gestiona HTTP 429 como se describe en [Errores](#errors). |
| Tiempo de respuesta | Normalmente 5-30 segundos; los pasos de la ruta de aprendizaje pueden tardar más tiempo. Utilice un tiempo de espera de cliente de al menos 120 segundos. |
| Entrada | Texto, además de partes de datos JSON para referencias de objetos de aprendizaje. No se admiten las partes de archivo, imagen y byte sin formato. |
| Transporte | Sólo JSON-RPC sobre HTTPS. Los enlaces REST y gRPC no se ofrecen. |
| Notificaciones push | No admitido. Use la transmisión o `GetTask` para comprobar una tarea más tarde. |
| Ámbito | Solo casos prácticos de alumnos. La guía de procedimientos trata el uso de Adobe Learning Manager como alumno, no como administrador, autor o responsable de tareas. |

## Protocolo y referencia técnica

| Capacidad | Detalles |
| --- | --- |
| Agente público | `almLearnerAssistant` |
| Versiones de protocolo | A2A 1.0 (actual, `A2A-Version: 1.0`). Las llamadas antiguas de estilo 0.3 también se aceptan por compatibilidad con clientes A2A más antiguos. |
| Transporte | JSON-RPC 2.0 sobre HTTPS |
| Métodos (1.0) | `SendMessage`, `SendStreamingMessage`, `GetTask`, `CancelTask`, `GetExtendedAgentCard` |
| Streaming | Admitido a través de `SendStreamingMessage` (1.0) o `message/stream` (0.3): las respuestas se entregan de forma incremental a medida que se generan |
| Formato de entrada | `text/plain`, `application/json` |
| Formato de salida | `text/plain`, con datos estructurados en elementos y partes de datos JSON |
| Autenticación | Token de acceso de Adobe Learning Manager OAuth (`Authorization: oauth <token>`) |
| Proveedor | Adobe |

## Lista de comprobación de implementación de cliente

1. Recupere `/.well-known/agent-card.json` y use el extremo en `supportedInterfaces` para su versión de protocolo; no lo programes de forma rígida. Después de iniciar sesión, llama a `GetExtendedAgentCard` para ver las capacidades habilitadas para la cuenta del alumno.
2. Enviar `Authorization: oauth <token>`; en HTTP 401, actualice el token y vuelva a intentarlo una vez; a continuación, solicite al alumno que inicie sesión. Nunca incluya en el código duro o registre tokens, ni los incluya en direcciones URL, ni copie cookies del navegador.
3. Envíe `A2A-Version: 1.0` y use nombres de método 1.0 y formato de mensaje (o 0.3 de forma coherente).
4. Generar un nuevo `id` y `messageId` para cada solicitud.
5. Omitir `contextId` en el primer turno; reutilice el devuelto para los seguimientos. Agregar `taskId` solo al responder a `INPUT_REQUIRED`.
6. Analizar cada evento SSE `data:` de forma independiente; aceptar `\r\n` finales de línea.
7. Anexar partes de texto de respuesta en orden y omitir texto y marcos con `isFullResponse: true`.
8. Resuelve `[^n]` marcadores a través de **cada** artefacto `citations` (incluidos los `isFullResponse: true`), escritos por número de marcador; admite citas de objetos de aprendizaje y documentos.
9. Utilice un token de acceso de alumno de la aplicación OAuth, actualícelo con el token de actualización y trátelo como opaco (no como JWT).
10. Lea la tarea de `result.task` para `SendMessage`, pero directamente de `result` para `GetTask`/`CancelTask`.
11. Enviar marcos estructurados por nombre de artefacto o `data.type`; mantener su orden; omitir tipos desconocidos.
12. Tratar `TASK_STATE_COMPLETED`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` y `TASK_STATE_REJECTED` como el final de un turno (0.3: `"final": true`).
13. Controlar errores de ErrorInfo `reason` cuando esté presente; de lo contrario, `error.code`; retroceder en HTTP 429; utilice un tiempo de espera de al menos 120 segundos.
14. Reenviar las palabras del alumno sin cambios; no agregue instrucciones de enrutamiento ni enrutamiento de cliente.
15. Usar `respondingEntity` solo para diagnósticos.

## Clientes basados en navegador

El punto final A2A no admite solicitudes de origen cruzado (CORS) de páginas web. Llámelo desde su servidor u otro componente de back-end y mantenga los tokens de acceso en el lado del servidor en lugar de en el código del navegador.

Si tienes alguna pregunta sobre tu integración, ponte en contacto con el equipo de tu cuenta de Adobe Learning Manager.
