---
title: 'API de aprendizaje externo de Adobe Learning Manager: Guía del desarrollador'
description: Captura el aprendizaje completado fuera de Adobe Learning Manager y ayuda a los alumnos a administrar sus envíos.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: external learning
endpoint_count: 5
http_methods:
  - GET
  - POST
  - PUT
source-git-commit: d01a03e81ca961e40458be16fa0fcc6425e382dc
workflow-type: tm+mt
source-wordcount: '10794'
ht-degree: 1%
---

# API de aprendizaje externas de Adobe Learning Manager

**URL de solicitud regional:** Los ejemplos de solicitud de esta guía utilizan la región de EE. UU. Confirme la región de su cuenta y utilice las direcciones URL de solicitud regional correspondientes. Los ejemplos se probaron en una cuenta regional de los Estados Unidos y no se probaron por separado en las demás regiones.

**Respuestas y límites aplicables a cada operación de esta guía**

- **Formato de error.** Una respuesta de error de API contiene el estado HTTP, un `title` en inglés y un mensaje `source.info` con los detalles. Se devuelve un campo `code` solo para errores del tipo &quot;el objeto no existe&quot;. Coincidir en el estado y `title`.
- **Errores inesperados.** Un error inesperado del lado del servidor devuelve HTTP 400 con el título `Generic Error. Check your input.`
- **Token de acceso rechazado.** El servicio de autorización rechaza una solicitud con un token de acceso no válido, caducado o de ámbito insuficiente con HTTP 401 y el título `Execution Error` antes de que llegue a la API.
- **Demasiadas solicitudes.** Las tasas de solicitud que se muestran en la referencia de API son etiquetas informativas. Adobe Learning Manager configura la tasa de cumplimiento y puede variar según la cuenta, la aplicación o el usuario. Las operaciones que no tienen una tasa propia pueden compartir un presupuesto de solicitud para cada usuario y método HTTP. Una solicitud que supere el límite se rechaza con HTTP 429 y el cuerpo `{"message":"429 Too many requests"}`, que no sigue el formato de error anterior. La respuesta incluye `Retry-After` (el número de segundos de espera), `x-rate-limit` (la velocidad configurada) y `x-burst` (la ráfaga configurada). Espere `Retry-After` y vuelva a intentarlo más despacio y con una concurrencia menor.

Incorporar el aprendizaje completado fuera de Adobe Learning Manager al historial de envío de aprendizaje externo de un alumno. Utilice estas API para leer los campos de envío de la cuenta, capturar una experiencia de aprendizaje externa y mostrar al alumno su estado de envío y revisión.

Esta guía trata cinco operaciones de la API de aprendizaje externo. Los cinco utilizan el acceso de alumno y funcionan en la cuenta del alumno que ha iniciado sesión. Las responsabilidades administrativas de configuración y revisión no convierten a estos puntos finales en API de administración.

**Antes de comenzar:** Registre la aplicación y obtenga los permisos de alumno necesarios. Utilice una cuenta de prueba para crear o actualizar envíos. Ejemplos ilustrativos son los ID, UUID, nombres, marcas de tiempo y URL; sustitúyalos por los valores de la cuenta. Los ejemplos no garantizan el éxito con valores de ejemplo o una configuración de campo diferente.

[Elija su referencia regional a la API Swagger](#test-in-the-swagger-api-reference).

## Índice

1. [Ámbito y asignación de recursos](#scope-and-resource-map)
2. [Referencia rápida y matriz de funciones](#quick-reference-and-role-matrix)
3. [Dependencias de configuración de administración e integración](#admin-and-integration-setup-dependencies)
4. [Autenticación, regiones, privacidad y seguridad de escritura](#authentication-regions-privacy-and-write-safety)
5. [Convenciones, paginación e inclusión de soporte](#conventions-pagination-and-include-support)
6. [Campos de recursos y valores permitidos](#resource-fields-and-allowed-values)
7. [Extremo 1: GET /externalLearningSettings](#endpoint-1)
8. [Extremo 2: GET /externalLearnings](#endpoint-2)
9. [Extremo 3: POST/externalLearnings](#endpoint-3)
10. [Extremo 4: GET /externalLearnings/{id}](#endpoint-4)
11. [Extremo 5: PUT /externalLearnings/{id}](#endpoint-5)
12. [Solucionar errores](#troubleshoot-errors)
13. [Notas importantes de uso](#important-usage-notes)
14. [Crear flujos de trabajo comunes](#build-common-workflows)
15. [Prepararse para el inicio](#prepare-for-launch)
16. [Preguntas más frecuentes](#faq)
17. [Recursos adicionales](#17-additional-resources)

## Ámbito y asignación de recursos

La familia de API **aprendizaje externo** admite los envíos propios de un alumno. Es independiente del registro de usuarios externos y de las operaciones de inscripción o progreso de la formación impartida a través de Adobe Learning Manager.

| Recurso o tarea | Lo que representa | Compatible aquí |
| --- | --- | --- |
| Configuración de aprendizaje externo | El estado habilitado de la cuenta y las definiciones de los campos de envío principales y personalizados | Leer |
| Envío de formación externa | Campos enviados de un alumno, URL de datos adjuntos opcional e información de revisión | Enumerar, crear, leer y actualizar mientras está pendiente |
| Definición de campo | El ID, la etiqueta, el tipo, el estado activado, el estado obligatorio y cualquier opción de menú desplegable de un campo | Leer en configuración |
| Respuesta de campo | Una respuesta con un identificador, un tipo opcional y un valor | Enviar dentro de un envío |
| Revisor | El usuario que revisó un envío, cuando la vinculación está disponible | Vínculo de lectura; búsqueda de usuarios autorizados por separado |
| Aprobación, rechazo o cambios en la configuración | Tareas de administración y revisión de cuentas | No hay ninguna operación de escritura en esta familia de API públicas |

### Terminología importante

- **Aprendizaje externo** significa una experiencia de aprendizaje enviada a través de esta familia. No significa un usuario externo o perfil de registro externo.
- **Envío** es el recurso principal, con el tipo JSON `externalLearning`. Una presentación recién creada está pendiente de revisión, no de aprobación automática.
- **Configuración** usa el tipo JSON `externalLearningSettings`. El identificador de recurso de configuración identifica la cuenta; no es un ID de envío.
- **El campo principal** es un campo de envío definido por la plataforma. **El campo personalizado** es un campo definido por la cuenta. Utilice las definiciones devueltas para la cuenta en lugar de suponer que todos los campos están habilitados.
- **El tipo de campo** describe un valor de respuesta, como `TEXT` o `DROPDOWN`. No es un tipo de recurso relacionado de JSON:API.
- **Contexto del alumno** significa un alumno autenticado y registrado que utiliza su propio acceso. Una persona que también tenga una función de administrador o responsable sigue necesitando un token de contexto de alumno para estas llamadas.

### Dónde obtener identificadores

| Identificador utilizado o mostrado | Obtenerlo de | Dónde leerlo. | Cómo se usa |
| --- | --- | --- | --- |
| Identificación de envío | `POST /externalLearnings` o `GET /externalLearnings` | Creación `data.id` o lista `data[].id` | Usar sin modificar en `GET` o `PUT /externalLearnings/{id}` |
| Configuración/ID de cuenta | `GET /externalLearningSettings` | `data.id` | Identificar la configuración devuelta; no hay ningún parámetro de ID de cuenta en estas cinco operaciones |
| Id. de campo principal o personalizado | `GET /externalLearningSettings` | `data.attributes.coreFields[].id` o `data.attributes.customFields[].id` | Enviar como `id` de respuesta; no generar un nuevo UUID |
| ID de opción desplegable | `GET /externalLearningSettings` | `options[].option_id` de la definición seleccionada | Enviar como esa respuesta desplegable `value`, no su etiqueta |
| ID de usuario de alumno actual | `GET /user`, con `learner:read` | `data.id` | Confirme el contexto de alumno del distintivo; no es un parámetro de segmentación para estos envíos |
| ID de usuario del revisor | `GET /externalLearnings/{id}` | `data.relationships.reviewerUserId.data.id` cuando se devuelve | Usar en un `GET /users/{id}` autorizado por separado; la visibilidad del usuario sigue siendo válida |

Tratar todos los ID como cadenas y conservarlos exactamente. Los UUID y los ID numéricos de los ejemplos son valores ficticios, no ID que se deben usar en una solicitud de producción.

## Referencia rápida y matriz de funciones

Todas las rutas son relativas al host regional de la cuenta seguido de **/primeapi/v2**. Los nombres de ruta y de campo distinguen mayúsculas de minúsculas.

| # | Operación | Propósito | Permiso de alumno | Contexto de administrador | Respuesta correcta |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /externalLearningSettings` | Leer la configuración de envío de la cuenta | `learner:read` | No admitido | 200, un recurso de configuración |
| 2 | `GET /externalLearnings` | Mostrar los envíos del alumno que ha iniciado sesión | `learner:read` | No admitido | 200, matriz de recursos |
| 3 | `POST /externalLearnings` | Crear un envío para el alumno que ha iniciado sesión | `learner:write` | No admitido | **201 Creado**, un envío |
| 4 | `GET /externalLearnings/{id}` | Leer el propio envío del alumno | `learner:read` | No admitido | 200, una presentación |
| 5 | `PUT /externalLearnings/{id}` | Actualizar el propio envío pendiente del alumno | `learner:write` | No admitido | 200, una presentación |

La referencia de API muestra **15 solicitudes por minuto** para cada operación admitida. Ese valor es una etiqueta informativa, no el límite aplicado (consulte la nota sobre límites de solicitudes en la parte superior de esta guía). Mantén el tráfico de lectura y escritura dentro de él, respeta HTTP 429 y `Retry-After`, y controla la respuesta real devuelta por el servicio.

**El administrador no es un superconjunto de acceso de alumno.** Si se selecciona Administrador en la referencia de API o se utiliza un token de contexto de administrador, no se autoriza esta familia. No hay ninguna operación pública de aprobación, rechazo, eliminación, lista administrativa ni actualización de configuración en esta etiqueta.

## Dependencias de configuración de administración e integración

### Preparar la aplicación y la cuenta

1. **Administrador de integración:** Abra **Aplicaciones**, registre la aplicación y seleccione los permisos de alumno que necesita el flujo de trabajo. La lectura de la configuración y la comprobación de envíos requiere `learner:read`; la creación o actualización requiere `learner:write`. Un flujo de trabajo que realiza ambas acciones necesita ambas concesiones.
2. **Administrador:** Confirme que el aprendizaje externo está disponible para la cuenta y revise la configuración de aprendizaje externo de la cuenta. Decida qué campos están activados y son obligatorios, incluidas las opciones del campo adjunto y del menú desplegable.
3. **Desarrollador:** Lea `GET /externalLearningSettings` con el token de alumno. Cree el formulario de envío a partir de `coreFields` y `customFields`, incluidos los identificadores de campo y de opción devueltos.
4. **Alumno:** Envía tu propia experiencia de aprendizaje en su propio contexto de alumno registrado. No utilice un token de alumno compartido para varias personas.
5. **Responsable o revisor designado:** Revise los envíos mediante el flujo de trabajo de revisión de la cuenta. Estas cinco operaciones públicas no realizan esa revisión.
6. **Desarrollador:** Lea el envío posteriormente para mostrar su estado actual e información de revisión disponible.

### Mapa de dependencias de configuración a API

| Propietario o configuración | Impacto de API | Qué comprobar |
| --- | --- | --- |
| Administrador de integración: becas de aplicación y autorización de alumnos | Acceso a las lecturas y escrituras admitidas | Permisos de lectura/escritura del alumno de la aplicación y el contexto de alumno efectivo del distintivo |
| Administrador: estado habilitado para aprendizaje externo | Los nuevos envíos requieren que la función esté habilitada | `GET /externalLearningSettings` y la configuración de aprendizaje externo de la cuenta |
| Administrador: campos habilitados y obligatorios | Identificadores de campo aceptados, respuestas obligatorias e integridad de la matriz de actualizaciones | Definiciones actuales de `coreFields` y `customFields` |
| Administrador: opciones de menú desplegable | Valores de respuesta de lista desplegable aceptados | Actual `options[].option_id`; las etiquetas son texto para mostrar |
| Administrador: campo de archivos adjuntos | Si se acepta una nueva URL y si la creación requiere una | Los valores `enabled` y `mandatory` de la definición `attachments` |
| Estudiante y revisor: estado del envío | Los envíos pendientes se pueden editar; los envíos aprobados y rechazados no pueden | El envío es `attributes.status` |
| Autor | No hay ningún requisito previo de creación de cursos ni anulación de permisos para esta familia | No cambie la publicación del curso, los módulos ni las notas para corregir una solicitud de aprendizaje externo |

### Responsabilidades de IU y API

La administración de cuentas determina la configuración de los campos, mientras que las API del alumno leen dicha configuración y gestionan los envíos del alumno. Configure las opciones a través del flujo de trabajo de administración compatible, no de una llamada `PUT /externalLearningSettings` inventada.

Un token de API no concede autoridad de revisión solo porque su propietario sea un administrador en la interfaz de usuario. Del mismo modo, un autor no puede invalidar las restricciones de propiedad de envío o estado de revisión. Compruebe el contexto real del alumno y el envío actual antes de escribir.

## Autenticación, regiones, privacidad y seguridad de escritura

Los ámbitos de OAuth son concesiones para una aplicación; no son simplemente las funciones enumeradas en el perfil de una persona. Utilice el host regional asignado a la cuenta para las solicitudes de autorización y de API. Las credenciales administrativas no deben exponerse en una aplicación que enfrente al alumno.

### Prueba en la referencia de la API Swagger

| Región Cuenta | Referencia de API Swagger | Host de API |
| --- | --- | --- |
| US | [Abrir la referencia de la API Swagger de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir la referencia de la API Swagger de la UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir la referencia de API Swagger de APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Abrir la referencia de la API de France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Abra la referencia de la región de la cuenta. En **Seleccionar rol**, seleccione **Alumno** para esta familia. El selector de funciones cambia la referencia mostrada; no concede permisos ni cambia un token existente.
2. Seleccione **Autorizar** y autorice el acceso para la cuenta y el contexto de alumno coincidentes. Pida al administrador de integración que confirme los permisos de la aplicación cuando la autorización sea insuficiente.
3. Expanda **aprendizaje externo** y abra una operación. Lea sus requisitos de permisos y parámetros. Comience con la configuración leída antes de crear un envío.
4. Introduzca los valores reales de la ruta/consulta. Para POST o PUT, pegue un cuerpo de solicitud JSON completo después de reemplazar los ID y valores de campo de ejemplo y de cumplir los requisitos previos de la cuenta.
5. Seleccione **Probar!**. Envía una petición real. Inspect **URL de solicitud**, el valor **Curl** generado y el estado y el cuerpo de la respuesta. Confirme que la URL de solicitud utiliza el host asignado a la cuenta.
6. Elimine los tokens de acceso, la información de firma, los datos personales y las direcciones URL de archivos adjuntos confidenciales de las respuestas URL de solicitud, Curl y Curl antes de compartirlas.

Utilice una cuenta de prueba para las escrituras. No envíe un cambio de producción simplemente para comprobar que se analiza un ejemplo.

El administrador de integración puede usar **Recursos del desarrollador > Tokens de acceso para pruebas y desarrollo** para el acceso de desarrollo. Mantenga la privacidad de los tokens de prueba y utilice el flujo de OAuth compatible para el flujo de trabajo implementado de la aplicación.

### Encabezados de solicitud

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para los cuerpos JSON de POST y PUT, envíe también:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Las solicitudes de GET no tienen **cuerpo**. Ambas mutaciones en esta familia utilizan cuerpos JSON; no hay una mutación de sólo consulta para sustituirlas.

### Privacidad y cambios seguros

- Utilice estas API solo para flujos de trabajo de alumno autenticados y registrados. No muestre un token de alumno como fuente de envío anónima o compartida.
- Los envíos, los archivos adjuntos, los comentarios de revisión y la vinculación del revisor pueden contener información personal. Limita el acceso, el registro y la retención al flujo de trabajo previsto.
- Un ID de revisor no tiene permiso para mostrar todos los campos del perfil de usuario de esa persona. Aplique las reglas de visibilidad de la API de usuario autorizada por separado.
- Registre el envío deseado y los campos antes de escribir. Estas operaciones no proporcionan una clave de prevención de duplicados documentada ni un parámetro de actualización condicional.
- Después de agotarse el tiempo de espera o producirse un error incierto, examine los envíos del alumno antes de repetir el proceso en el POST. Se puede producir un error al devolver un recurso después de haber realizado un cambio.
- El PUT puede avanzar `modifiedAt` incluso cuando no cambia ningún valor sustantivo. Evite las escrituras periódicas sin cambios.

## Convenciones, paginación e inclusión de soporte

### Navegación de recursos JSON

| Información | Recurso único | Lista |
| --- | --- | --- |
| Recurso principal | `data` | Cada miembro de `data[]` |
| Tipo e ID de recurso | `data.type`, `data.id` | `data[index].type`, `data[index].id` |
| Valores ordinarios | `data.attributes` | `data[index].attributes` |
| Respuestas de campo | `data.attributes.fields[]` | Cada recurso es `attributes.fields[]` |
| Vínculo del revisor | `data.relationships.reviewerUserId.data` cuando esté presente | La relación correspondiente de cada recurso cuando esté presente |
| Los recursos relacionados se amplían por incluir | No admitido por esta familia | No admitido por esta familia |
| Paginación | No aplicable a los detalles/ajustes | `links.self` y `links.next` de nivel superior en la lista de envíos |

Una respuesta de campo tiene `id`, `type` opcional y `value`. Haga coincidir su ID con la definición del campo de cuenta correspondiente. No trate esas entradas de respuesta como recursos en una matriz `included`.

Pueden omitirse los atributos nulos o la vinculación del revisor. Un revisor ausente no establece, por sí mismo, que no se haya realizado ninguna revisión: por ejemplo, un cambio del ciclo de vida de un usuario puede eliminar la información de identificación del revisor. Utilice el estado disponible y la marca de tiempo de revisión.

### Paginación, ordenación y límites

Solo se paginó `GET /externalLearnings`.

| Parámetro o control | Comportamiento |
| --- | --- |
| `page[offset]` | Valor predeterminado 0; número entero no negativo inferior a 5000 |
| `page[limit]` | Predeterminado 10; máximo 100 sin incluir; utilizar un valor positivo |
| Límite mayor | Rechazado con un error de límite de páginas, no reducido de forma silenciosa |
| Límite 0 | Se acepta como valor numérico, pero puede producir un vínculo siguiente que no avanza; no lo use para digitalizaciones |
| Pedidos fijos | Últimamente modificado en primer lugar; no dependen de un pedido secundario para marcas de tiempo iguales |
| `sort`, `filter`, `ids`, `page[cursor]` | No admitido por esta lista |
| Límite de lotes de ID | No aplicable: no hay consulta por lotes de ID admitidos |
| Incluir profundidad | No aplicable: include no es compatible |

1. Comience con `page[offset]=0&page[limit]=10` y no haya parámetros de consulta no admitidos.
2. Lea todas las entradas de `data`, no sólo la primera entrada. No modifique el tamaño de página positivo solicitado.
3. Siga a `links.next` cuando esté disponible, después de comprobar que avanza y permanece en el origen regional aprobado y por debajo del límite de desplazamiento.
4. Deténgase en un resultado vacío o cuando no haya continuación. Una última página completa puede seguir proporcionando un vínculo siguiente que devuelva un resultado vacío.
5. Deténgase antes de solicitar el desplazamiento 5000 o superior, incluso si un vínculo siguiente apunta allí. No reemplace el desplazamiento por un cursor inventado o un lote de ID.
6. Para una digitalización posterior, inicie una nueva secuencia y compare los registros por tipo de recurso e ID. Los envíos pueden moverse en la lista cuando se modifican o revisan, por lo que la paginación de desplazamiento no es una instantánea estable ni un punto de comprobación de sincronización duradero.

No suponga que todo el historial de cada usuario puede recuperarse más allá del límite de desplazamiento utilizando estos parámetros. Evite las claves de consulta no admitidas: incluir cambios en la validación del límite de páginas y una consulta de id puede suprimir la generación del siguiente vínculo sin convertirse en un filtro compatible.

### Seleccionar campos de respuesta

La selección común de campos de respuesta puede reducir los atributos devueltos. No cambia los permisos, no selecciona a otro alumno ni cambia los campos de escritura que se aceptan.

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=10&fields[externalLearning]=title,status,modifiedAt
Authorization: Bearer <access-token>
```

Use `fields[externalLearningSettings]` para el recurso de configuración y `fields[externalLearning]` para las respuestas de envío. Separe los nombres con comas y utilice los nombres exactos de recursos y campos. Incluir `reviewerUserId` en los nombres seleccionados cuando se necesite su vinculación disponible. Las claves de recurso o los nombres de campo no válidos pueden devolver un error de selección de campo 400.

### Incluir soporte por operación y rol

| Operación | El alumno incluye | El administrador incluye | Llamada limpia y alternativa compatible |
| --- | --- | --- | --- |
| `GET /externalLearningSettings` | No admitido | Operación no admitida | Lea la configuración sin incluir; las definiciones son atributos |
| `GET /externalLearnings` | No admitido | Operación no admitida | Leer la lista paginada sin incluir; inspeccionar cada recurso |
| `POST /externalLearnings` | No admitido | Operación no admitida | Crear con JSON; usar el ID de envío devuelto en su lectura detallada |
| `GET /externalLearnings/{id}` | No admitido | Operación no admitida | Lea los detalles; usar una búsqueda de usuario autorizado para obtener información del revisor |
| `PUT /externalLearnings/{id}` | No admitido | Operación no admitida | Actualizar con JSON; inspeccionar el recurso devuelto y volver a leerlo cuando sea necesario |

No hay rutas de acceso include de primer nivel o anidadas compatibles para estas operaciones. Una relación de revisor en el modelo de recursos no agrega un parámetro include. Al agregar `include=reviewerUserId` no se expande el revisor. En la lista, una consulta de inclusión no vacía también reduce el límite de páginas a 10; Omita eso.

### Comience limpio, luego recupere la información adicional que necesita

Obtenga el ID de envío de la creación o de la lista del alumno antes de la siguiente solicitud de detalle. Los siguientes ID numéricos son valores ficticios.

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86002
Authorization: Bearer <access-token>
```

Un ejemplo abreviado de envío revisado:

```json
{
  "data": {
    "id": "86002",
    "type": "externalLearning",
    "attributes": {
      "title": "Data visualization clinic",
      "status": "APPROVED",
      "reviewedAt": "2026-05-18T12:00:00.000Z",
      "reviewerComment": "Completion evidence accepted."
    },
    "relationships": {
      "reviewerUserId": {
        "data": {
          "id": "48201",
          "type": "user"
        }
      }
    }
  }
}
```

1. Leer el envío de `data`. Confirme `type=externalLearning` y el Id. de envío devuelto.
2. Lea los valores mostrados en `data.attributes`. No buscar una relación `model` genérica.
3. Si existe una vinculación de revisor, lea `data.relationships.reviewerUserId.data`. Sus `type=user` y `id=48201` identifican a un usuario, no a otro envío.
4. Para recuperar los detalles de los usuarios permitidos, envíe la llamada autorizada por separado a continuación. Las lecturas de usuario del contexto de alumno requieren `learner:read`; una búsqueda administrativa aprobada requiere `admin:read`. Ninguna de las dos becas permite la lectura administrativa del aprendizaje externo.

   ```http
   GET https://learningmanager.adobe.com/primeapi/v2/users/48201
   Authorization: Bearer <access-token-with-required-user-read-permission>
   ```

5. Haga coincidir la respuesta del usuario **con el tipo y el identificador** y, a continuación, lea los atributos devueltos. No dé por hecho que un alumno puede ver el correo electrónico u otros campos privados.
6. Si la vinculación no existe o la búsqueda de usuarios no está disponible, conserve el estado y el comentario disponibles del envío sin inventar los detalles del revisor. En su lugar, no hay una ruta de inclusión de aprendizaje externo más profunda que usar.

El `value` en una respuesta de campo también es variable en forma: puede ser un valor de texto, un número, un valor booleano, un ID de opción desplegable o un objeto estructurado. Seleccione su interpretación en la definición del campo y, para los campos de sistema siguientes, el ID de campo. Se trata de exploración de valores, no de expansión de recursos relacionados.

## Campos de recursos y valores permitidos

### Envío de formación externa

| Ubicación de JSON | Valor | Comportamiento de lectura y escritura |
| --- | --- | --- |
| `data.id` | Cadena de ID de envío | Devuelto en creación/lista/detalle; El PUT se dirige al ID de ruta, no a un ID de cuerpo |
| `data.type` | `externalLearning` | Usar este tipo exacto en los cuerpos de solicitud |
| `attributes.title` | Título del envío | Proyección de sólo lectura de la respuesta con id. `title`; escriba la respuesta en `fields` |
| `attributes.submissionUrl` | URL de datos adjuntos cuando esté disponible | Escritura condicional; las reglas de creación/actualización de URL difieren |
| `attributes.fields` | Conjunto de objetos de respuesta | Obligatorio al crear; opcional en la actualización; una matriz proporcionada reemplaza las respuestas almacenadas |
| `attributes.creationSource` | Origen de creación | Conjuntos de creación `LEARNER`; no se puede escribir aquí |
| `attributes.status` | `PENDING`, `APPROVED` o `REJECTED` | Juegos de creación pendientes; el estado de la revisión no se puede escribir aquí |
| `attributes.createdAt` | Marca de tiempo de creación | Asignado por servidor, solo lectura |
| `attributes.modifiedAt` | Marca de tiempo de modificación | Mantenimiento del servidor, solo lectura |
| `attributes.reviewedAt` | Revisar marca de tiempo cuando esté disponible | Sólo lectura; se puede omitir |
| `attributes.reviewerComment` | Comentario del revisor cuando está disponible | Sólo lectura; se puede omitir |
| `relationships.reviewerUserId.data` | Vinculación de tipo de usuario/ID cuando está disponible | Sólo lectura; no incluir expansión |

### Configuración y definiciones de campo

| Atributo Settings | Significado |
| --- | --- |
| `enabled` | Si los nuevos envíos de aprendizaje externo están habilitados para la cuenta |
| `coreFields` | Definiciones de campos principales con configuración de cuenta |
| `customFields` | Definiciones de campo definidas por la cuenta |
| `updatedAt` | Configuración actualizar marca de tiempo cuando esté disponible |

| Clave de definición de campo | Significado de la integración |
| --- | --- |
| `id` | Id. de campo estable para usar en una respuesta de envío |
| `label`, `description` | Para un campo principal, una cadena de clave de localización como `text.externallearning.title` y `text.externallearning.title.desc`; este no es un mapa de configuración regional. Para un campo personalizado, los mapas de configuración regional a texto para presentar el campo |
| `type` | Tipo de valor; Utilícelo para elegir la entrada adecuada y el valor JSON |
| `enabled` | Solo las definiciones habilitadas aceptan las respuestas enviadas |
| `mandatory` | Debe haber un campo obligatorio habilitado cuando se proporciona una matriz de campos; los archivos adjuntos se gestionan por separado |
| `editable` | Si la definición se puede configurar mediante administración; no tiene permiso para que un alumno cambie la configuración |
| `default` | Indica una definición principal/predeterminada en lugar de un campo creado por una cuenta |
| `order` | Orden de presentación de campos |
| `options` | Entradas desplegables que contienen `option_id` e información de etiqueta |

Las matrices contienen objetos, no cadenas sin formato. Si la referencia de API presenta estas matrices como listas de cadenas, utilice las formas de objeto y las claves exactas que se muestran aquí.

### Valores de campo permitidos

| Tipo | Valor a enviar | Regla importante |
| --- | --- | --- |
| `TEXT` | Cadena no vacía | En el POST y el PUT, se rechaza una respuesta `TEXT` (incluidos los campos `title` y `description_notes` principales) con HTTP 400 y &quot;Field&quot;<fieldId>&#39; tiene un valor no válido&quot; si contiene cualquiera de estas secuencias, comparado sin tener en cuenta el caso: `<script`, `javascript:`, `--`, `/*`, `*/`, `; drop ` o una comilla simple o doble seguida de un espacio, `or` y un espacio. Esta es una lista fija de secuencias rechazadas, no un desinfectante general. Envía información de aprendizaje sencilla y precisa |
| `NUMBER` | Valor compatible con enteros | Mantener dentro del intervalo de enteros; este tipo escalar es distinto del campo puntuación estructurada |
| `CHECKBOX` | JSON `true` o `false` | También se aceptan las cadenas true/false normalizadas; sí/no y 1/0 no son equivalentes |
| `DROPDOWN` | Cadena `option_id` seleccionada | Utilice el ID de opción devuelto por la configuración, no la etiqueta |
| `TIMESTAMP` | Marca de tiempo ISO 8601 para una definición escalar | Utilice un valor UTC con Z; el campo de fecha del sistema utiliza un objeto en su lugar |
| `FILE_UPLOAD` | URL de datos adjuntos en `attributes.submissionUrl` | No poner una respuesta de carga de archivos en `fields` |
| `JSON_OBJECT` | Valor estructurado del sistema | Se utiliza para la puntuación, la fecha y la duración; no es una respuesta arbitraria de objeto personalizado |

Puede omitirse la respuesta `type`. Cuando se proporciona para un campo ordinario, debe coincidir con la definición. Los campos del sistema estructurados `score`, `date` y `duration` también aceptan sus etiquetas de tipo válidas más antiguas, pero sus valores todavía utilizan las estructuras de objeto siguientes. Prefiere el tipo actual devuelto por la configuración.

### Campos del sistema estructurados

Las siguientes son **entradas de respuesta individuales**, cuerpos de POST o PUT no completos. Obtenga cada Id. de campo de `GET /externalLearningSettings`, confirme que está habilitado e incluya otras respuestas obligatorias en un envío completo.

**Duración** usa `timeSpan` y `period`:

```json
{
  "id": "duration",
  "type": "JSON_OBJECT",
  "value": {
    "timeSpan": 6,
    "period": "HOURS"
  }
}
```

`timeSpan` debe ser un entero positivo. Los valores de período permitidos son **MINUTES, HOURS, DAYS, WEEKS, MONTHS, YEARS**, exactamente en mayúsculas.

**Date** usa `start_date` y `end_date`:

```json
{
  "id": "date",
  "type": "JSON_OBJECT",
  "value": {
    "start_date": "2026-05-15T09:00:00Z",
    "end_date": "2026-05-15T15:00:00Z"
  }
}
```

Proporcione al menos una marca de tiempo cuando se requiera o se rellene la respuesta de fecha. La fecha de inicio no debe ser anterior a **1900-01-01T00:00:00Z**. Si se proporcionan ambas fechas, start debe ser anterior o igual a end. Esta regla de fecha no rechaza las fechas de inicio futuras, por lo que debe aplicar las comprobaciones de precisión del flujo de trabajo de aprendizaje. Los valores de fecha interna nulos se eliminan en lugar de conservarse como marcas de tiempo.

**Score** usa `max_score` y `achieved_score`:

```json
{
  "id": "score",
  "type": "JSON_OBJECT",
  "value": {
    "max_score": 100,
    "achieved_score": 88
  }
}
```

Ambos valores de puntuación deben ser enteros cuando se rellenan. La puntuación máxima no puede ser negativa y la puntuación obtenida no puede excederla. Establezca la puntuación conseguida en un valor no negativo en la integración; un resultado negativo alcanzado no se rechaza explícitamente mediante el mismo control negativo-máximo.

No se especifica ninguna puntuación, fecha de aprendizaje o duración predeterminadas en una respuesta omitida. Una respuesta estructurada opcional puede estar vacía, pero es preferible omitir una respuesta opcional cuando no hay ningún valor que registrar. Todavía se aplican las definiciones y reglas de valor requeridas.

### Los campos de solicitud son más estrechos que los campos de respuesta

Solo se aceptan `submissionUrl` y `fields` como atributos de escritura de envío. No copie una respuesta de GET directamente en una escritura. En particular, no envíe `attributes.title`, estado, origen de creación, marcas de tiempo, comentarios de revisión ni relaciones de revisor como cambios.

Los valores conocidos que no se pueden escribir pueden devolver **Field Unexpected**, mientras que los atributos desconocidos se pueden omitir. Los atributos ignorados no son prueba de una actualización compatible. Omitir `data.id` en ambos ejemplos de escritura: La creación asigna un ID y el PUT utiliza el ID de ruta.

En el PUT, el valor NULL o `fields` omitido no cambia las respuestas existentes. Una matriz proporcionada los reemplaza. Un `submissionUrl` nulo, omitido o vacío no elimina los datos adjuntos existentes. No hay ninguna operación de eliminación de datos adjuntos públicos en esta familia.

## Extremo 1

**GET /externalLearningSettings**

### Propósito y acceso

Lea la configuración de aprendizaje externo de la cuenta antes de presentar un formulario o preparar una escritura. La respuesta proporciona los identificadores de campo reales, los valores habilitados u obligatorios, los tipos de valor y los identificadores de opción de lista desplegable necesarios para las otras operaciones.

| Administración | Administrador | Permiso | Tasa | Correcto |
| --- | --- | --- | --- | --- |
| Admitido en la cuenta del alumno | No admitido | `learner:read` | 15 solicitudes/minuto | 200; Recurso `externalLearningSettings` |

La capacidad de un administrador para configurar la cuenta no autoriza esta GET con un token de contexto de administrador.

### Parámetros y solicitud

| Parámetro | Ubicación | Obligatorio | Valor predeterminado o significado |
| --- | --- | --- | --- |
| Ninguno para la selección de cuenta | Ruta/consulta | No aplicable | La cuenta procede del contexto de alumno autenticado |
| `fields[externalLearningSettings]` | Consulta | No | Selección opcional de campos devueltos; de lo contrario, campos no nulos disponibles |

**Ningún cuerpo.** La solicitud de limpieza es:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearningSettings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Respuesta y detección de campos

La cuenta tiene seis campos principales predeterminados: `title`, `description_notes`, `date`, `score`, `duration` y `attachments`. Solo `title` es obligatorio de forma predeterminada y `title` no se puede editar. Un administrador puede cambiar la configuración habilitada y obligatoria de los demás campos principales, por lo que debe leer las definiciones actuales antes de generar un envío. La siguiente abreviatura de **ejemplo de configuración de cuenta** muestra `title` como obligatorio, los demás campos principales enumerados como opcionales y un menú desplegable personalizado opcional. Se omite el campo principal `description_notes`. Estos indicadores de ejemplo y UUID no son valores predeterminados universales.

```json
{
  "data": {
    "id": "51001",
    "type": "externalLearningSettings",
    "attributes": {
      "enabled": true,
      "updatedAt": "2026-05-01T09:00:00.000Z",
      "coreFields": [
        {
          "id": "title",
          "label": "text.externallearning.title",
          "description": "text.externallearning.title.desc",
          "type": "TEXT",
          "enabled": true,
          "mandatory": true,
          "editable": false,
          "default": true,
          "order": 0
        },
        {
          "id": "duration",
          "label": "text.externallearning.duration",
          "description": "text.externallearning.duration.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 1
        },
        {
          "id": "date",
          "label": "text.externallearning.date",
          "description": "text.externallearning.date.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 2
        },
        {
          "id": "score",
          "label": "text.externallearning.score",
          "description": "text.externallearning.score.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 3
        },
        {
          "id": "attachments",
          "label": "text.externallearning.attachments",
          "description": "text.externallearning.attachments.desc",
          "type": "FILE_UPLOAD",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 4
        }
      ],
      "customFields": [
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "label": {
            "en_US": "Learning category"
          },
          "type": "DROPDOWN",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": false,
          "order": 0,
          "options": [
            {
              "option_id": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
            },
            {
              "option_id": "bbbbbbbb-cccc-4ddd-8eee-ffffffffffff"
            }
          ]
        }
      ]
    }
  }
}
```

Lea `data.id` como identificador de configuración/cuenta. Para cada campo enviado, copie su `id` de `coreFields` o `customFields`. Para el menú desplegable de muestra, copie un `options[].option_id` devuelto en el `value` de la respuesta. Para un campo personalizado o una opción desplegable, resuelva la etiqueta de su mapa de configuración regional para su visualización. Para un campo principal, `label` y `description` son claves de localización como `text.externallearning.title`, no muestran texto ni mapas de configuración regional; no los analice como mapas y muestre su propio texto para los campos principales. No sustituya nunca una etiqueta por `id` del campo.

Cuando no se configura ningún registro de configuración de cuenta, se puede devolver un recurso de configuración con `enabled=false`, definiciones principales predeterminadas y `customFields=[]`. `updatedAt` puede estar ausente. Un esquema predeterminado no es evidencia de que la creación esté habilitada.

### Paginación, ordenación e inclusión

Hay un recurso de configuración, sin controles de paginación u ordenación. La opción Incluir no es compatible con llamadas de alumnos; las llamadas de administrador no son totalmente compatibles. Las definiciones principales y personalizadas son atributos, no recursos incluidos.

### Errores y comprobaciones

| Condición | Respuesta a la inspección | Comprobación siguiente |
| --- | --- | --- |
| Función efectiva incorrecta | 401; `Unauthorized Access` | El administrador de integración comprueba las subvenciones de solicitud; el desarrollador utiliza el contexto del alumno |
| Clave o valor de campo disperso no válido | 400; `Incorrect field key` o `Incorrect field value` | El desarrollador corrige la consulta; este no es un cambio de configuración de campo de cuenta |
| Error de solicitud interna | Título o detalles del error, que puede incluir un título de error interno 400 | Siga los [pasos de error interno](#troubleshoot-errors) |

Una respuesta `enabled=false` son datos de configuración, no una GET errónea. Pida al administrador que revise la disponibilidad y la configuración de los campos antes de realizar un nuevo envío.

## Extremo 2

**GET /externalLearnings**

### Propósito y acceso

Muestra el historial de envíos del alumno que ha iniciado sesión y los estados de revisión actuales. La lista no se puede dirigir a otro usuario ni convertirse en una exportación de cuenta administrativa.

| Administración | Administrador | Permiso | Tasa | Correcto |
| --- | --- | --- | --- | --- |
| Envíos propios en la cuenta del token | No admitido | `learner:read` | 15 solicitudes/minuto | 200; matriz `data` |

### Parámetros

| Parámetro | Ubicación | Obligatorio | Predeterminado | Uso permitido |
| --- | --- | --- | --- | --- |
| `page[offset]` | Consulta | No | 0 | Número entero no negativo inferior a 5000 |
| `page[limit]` | Consulta | No | 10 | Máximo 100 sin incluir; usar un límite positivo |
| `fields[externalLearning]` | Consulta | No | Campos no nulos disponibles | Nombres de campos de respuesta separados por comas |

No hay parámetros admitidos de ID de usuario, filtro de estado, ID de lote, ordenación o cursor. No añadir: no expande los resultados y reduce la validación del límite de páginas a 10.

### Ejemplo de solicitud de limpieza y paginación

**Ningún cuerpo.** Comenzar sin adiciones de consulta:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para mostrar una página pequeña:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=2
Authorization: Bearer <access-token>
```

Una página abreviada de dos registros, utilizando el host de EE. UU. sólo como ejemplo:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=2",
    "next": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=2&page[limit]=2"
  },
  "data": [
    {
      "id": "86001",
      "type": "externalLearning",
      "attributes": {
        "title": "Project facilitation workshop",
        "creationSource": "LEARNER",
        "status": "PENDING",
        "createdAt": "2026-05-18T14:20:00.000Z",
        "modifiedAt": "2026-05-18T14:20:00.000Z",
        "fields": [
          {
            "id": "title",
            "type": "TEXT",
            "value": "Project facilitation workshop"
          }
        ]
      }
    },
    {
      "id": "86002",
      "type": "externalLearning",
      "attributes": {
        "title": "Data visualization clinic",
        "creationSource": "LEARNER",
        "status": "APPROVED",
        "createdAt": "2026-05-18T10:00:00.000Z",
        "modifiedAt": "2026-05-18T12:00:00.000Z",
        "reviewedAt": "2026-05-18T12:00:00.000Z",
        "reviewerComment": "Completion evidence accepted.",
        "fields": [
          {
            "id": "title",
            "type": "TEXT",
            "value": "Data visualization clinic"
          },
          {
            "id": "duration",
            "type": "JSON_OBJECT",
            "value": {
              "timeSpan": 2,
              "period": "HOURS"
            }
          }
        ]
      },
      "relationships": {
        "reviewerUserId": {
          "data": {
            "id": "48201",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

Los registros se ordenan por hora de modificación, no por título o fecha de creación. Lea cada miembro de la matriz y conserve cada `data[].id` para obtener detalles o llamadas de actualización. Utilice el host regional de la cuenta al continuar.

Un resultado vacío es una respuesta correcta, por ejemplo:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=2&page[limit]=2"
  },
  "data": []
}
```

### Paginación, ordenación e inclusión

Siga las [salvaguardias de paginación](#conventions-pagination-and-include-support), incluidos los límites positivos, las comprobaciones de vínculos repetidos y el límite de desplazamiento. Un vínculo siguiente no garantiza otro registro. Los análisis de desplazamiento no son puntos de control incrementales duraderos.

La ordenación se corrige primero a la última modificación. La inclusión no es compatible con alumnos; las operaciones de administración no son compatibles. La presencia de una vinculación de revisor no expande un perfil de usuario.

### Errores y comprobaciones

| Condición | HTTP/title | Comprobación siguiente |
| --- | --- | --- |
| Desplazamiento o límite negativo | 400; título de solicitud errónea | El desarrollador corrige la consulta numérica |
| Límite superior al máximo | 400; `Page limit exceeded` | El desarrollador utiliza 100 o menos sin incluir; quitar inclusión no compatible |
| Desplazamiento 5000 o superior | 400; `Page limit exceeded` | El desarrollador se detiene en el límite máximo admitido; no hay sustituto del cursor |
| Valor de consulta no entero | 400; título de error de entrada | El desarrollador suministra números enteros |
| Acceso a rol o token incorrecto | 401; error de autorización | El administrador de integración comprueba las subvenciones; el desarrollador utiliza el contexto del alumno |
| Error de solicitud interna | Título o detalles del error | Seguir [solución de problemas](#troubleshoot-errors) |

Ninguna coincidencia devuelve `data=[]`, no se encontró ningún error. Un administrador no puede hacer visibles los envíos de otro alumno agregando una consulta de ID de usuario a este extremo.

## Extremo 3

**POST /externalLearnings**

### Propósito y acceso

Cree un nuevo envío para el alumno autenticado. Cada POST correcto crea un nuevo registro. El nuevo registro comienza en el estado `PENDING` con `creationSource=LEARNER`.

| Administración | Administrador | Permiso | Tasa | Correcto |
| --- | --- | --- | --- | --- |
| Crear su propio envío | No admitido | `learner:write` | 15 solicitudes/minuto | **201 Created**; un recurso `externalLearning` |

Use `learner:read` también cuando el flujo de trabajo lea la configuración, prepare la información de carga o confirme el resultado. No hay ningún parámetro de ruta/consulta de ID de usuario ni ninguna creación administrativa en nombre de esta familia.

### Parámetros y carga útil

| Parámetro o clave JSON | Ubicación | Obligatorio | Significado |
| --- | --- | --- | --- |
| `data.type` | Cuerpo JSON | Sí | Valor exacto `externalLearning` |
| `data.attributes.fields` | Cuerpo JSON | Sí | matriz de respuestas; incluir todos los campos obligatorios no adjuntos activados |
| `data.attributes.submissionUrl` | Cuerpo JSON | Condicional | URL de carga S3 compatible; obligatorio en crear cuando los archivos adjuntos estén activados y sean obligatorios |
| `fields[externalLearning]` | Consulta | No | Selección opcional de los campos de respuesta; no modifica la validación de la carga útil |

No envíes `data.id`, una relación de alumno, estado, marcas de tiempo, un cambio de título de nivel superior o información de revisor. Escriba la respuesta de título en `fields`.

### Requisitos previos y valores que se van a reemplazar

1. **Administrador de integración:** Confirme `learner:write` y el contexto del alumno; conceder `learner:read` para el flujo de trabajo de lectura/confirmación.
2. **Administrador y desarrollador:** Lea la configuración actual y confirme `enabled=true`. Confirme los campos habilitados/obligatorios y la definición de anexos.
3. **Desarrollador:** Obtenga todos los identificadores de campo y los identificadores de opción de lista desplegable de `GET /externalLearningSettings`. Reemplace los UUID y valores de aprendizaje ficticios en el ejemplo elegido.
4. **Alumno:** Confirma que la experiencia, las fechas, la duración, la puntuación y las pruebas enviadas describen su propio aprendizaje.
5. **Desarrollador:** Si se incluye un archivo adjunto, completa la carga compatible y reemplaza la URL S3 ficticia por la URL real del archivo cargado antes de enviar al POST.

Elija uno de los ejemplos siguientes: son alternativas, no una secuencia de dos solicitudes. Enviar ambos crea dos envíos.

### Ejemplo A: envío de solo título, sin datos adjuntos

**Método/ruta:** `POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings`.

**Permiso requerido:** `learner:write`.

**Requisito de cuenta:** La definición de `title` está habilitada y es el único campo obligatorio sin datos adjuntos; los archivos adjuntos son opcionales o están deshabilitados. Esto coincide con las suposiciones de campo obligatorio de la configuración de ejemplo. Si la cuenta tiene campos obligatorios adicionales o anexos obligatorios, este organismo no es suficiente.

**Reemplazar:** El título de aprendizaje. Confirme el Id. de campo `title` con la configuración devuelta.

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Cuerpo de JSON listo para pegar:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        }
      ]
    }
  }
}
```

### Ejemplo B: campos y pruebas de finalización

**Método/ruta:** `POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings`.

**Permiso requerido:** `learner:write`; la información de carga y las lecturas de configuración requieren además `learner:read`.

**Requisitos previos de la cuenta:** Se habilitan el título, la duración, la fecha, la puntuación, el menú desplegable personalizado seleccionado y los datos adjuntos. Incluya todos los demás campos obligatorios configurados por la cuenta. Los indicadores opcionales/obligatorios del ejemplo no son valores predeterminados universales.

**Reemplazar:** La dirección URL S3, el UUID de campo personalizado, el UUID de opción, el título, las fechas, la duración y la puntuación. Los UUID de campo/opción proceden de `GET /externalLearningSettings`; la dirección URL del archivo adjunto procede de la carga admitida completada, no de una ruta de CDN construida.

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Cuerpo de JSON listo para pegar:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://example-upload-bucket.s3.us-east-1.amazonaws.com/external-learning/33333333-4444-4555-8666-777777777777/workshop.pdf",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 88
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

Esta dirección URL es un ejemplo de almacenamiento ficticio y no identifica un archivo cargado. El campo `attachments` está representado por `submissionUrl`; no ponga también una respuesta `FILE_UPLOAD` en `fields`.

### Compatibilidad con API de carga

Se admiten operaciones **misc**, no operaciones adicionales bajo la etiqueta de aprendizaje externa.

| Lectura de apoyo | Permiso de alumno | Parámetros | Información devuelta |
| --- | --- | --- | --- |
| `GET /uploadInfo` | `learner:read` | Ninguno; ningún cuerpo | Información de carga de objetos simples con claves `awsKey`, `bucket`, `key`, `region` |
| `GET /uploadSignature` | `learner:read` | Consulta requerida `to_sign` y `datetime`; ningún cuerpo | Valor de objeto simple `Signature` |

Utilice el cargador admitido de la cuenta con su información de carga y sus requisitos de firma. No publique credenciales de carga, entradas de firma, firmas ni direcciones URL de archivos confidenciales. El POST de aprendizaje externo envía los campos de URL y envío del archivo cargado, no el contenido del archivo binario.

Una dirección URL de creación proporcionada debe ser una dirección URL HTTPS S3 compatible. Un sitio web arbitrario, una ruta de archivo local o una URL de CDN devuelta no sustituye a esa entrada de creación. El servicio transfiere pruebas aceptadas a su ubicación de entrega de contenido, por lo que el valor devuelto `submissionUrl` puede diferir de la dirección URL S3 enviada.

### Respuesta y confirmación

Por ejemplo A, un éxito ilustrativo es **201 Created**:

```json
{
  "data": {
    "id": "86001",
    "type": "externalLearning",
    "attributes": {
      "title": "Project facilitation workshop",
      "creationSource": "LEARNER",
      "status": "PENDING",
      "createdAt": "2026-05-18T14:20:00.000Z",
      "modifiedAt": "2026-05-18T14:20:00.000Z",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        }
      ]
    }
  }
}
```

1. Lea los `data.id` y `data.type` devueltos. Mantener el identificador de envío asignado por la respuesta; no utilice el ID de muestra como entrada sin descubrir un registro real.
2. Confirme el título y el conjunto de respuestas. Para un envío de datos adjuntos, inspeccione el `submissionUrl` devuelto en lugar de suponer que es igual a la entrada S3.
3. Confirmar `status=PENDING`. Una creación exitosa no significa que la evidencia haya sido aprobada o que se hayan otorgado otros logros de aprendizaje.
4. Lee `GET /externalLearnings/{id}` con el mismo contexto de alumno y el mismo ID real devuelto cuando se necesita confirmación. La lista también proporciona los ID de envío.
5. Si una solicitud agota el tiempo de espera o devuelve un error incierto, inspeccione la lista antes de volver a enviar al POST. La devolución del resultado puede producir un error después de un cambio y otro POST puede crear un envío duplicado.

El panel de respuesta de referencia de API puede enumerar 200 para la creación; controle la respuesta de recurso **201 Created** para esta operación. No necesita una relación de revisor ni un comentario de revisión en un registro pendiente. La entrega de notificaciones no es un criterio de éxito para la creación.

### Paginación, ordenación, inclusión y errores

La respuesta de creación es un recurso, no una lista paginada. No hay controles de ordenación ni inclusión. La creación e inclusión de administrador no son compatibles.

| Condición | Respuesta del público | Recuperación |
| --- | --- | --- |
| Matriz de datos que faltan o campos obligatorios | 400; título de datos/campos que faltan | Corregir el cuerpo completo de JSON |
| Función Deshabilitada | 403; `ERROR_NO_PERMISSION` | El administrador comprueba el estado activado de aprendizaje externo |
| Falta/está deshabilitado/campo o respuesta no válidos | 400; `ERROR_BAD_REQUEST` con detalles de campo | Actualizar la configuración y los ID correctos, las respuestas necesarias y los valores |
| URL de datos adjuntos no permitida o no válida | 400; `ERROR_BAD_REQUEST` con detalles de URL | Comprobar la configuración de archivos adjuntos y la URL de carga real de S3 |
| Valores de carga útil de solo lectura | 400; `Field Unexpected` | Quitar cambios de solo respuesta |
| Acceso/función de token incorrecto | 401; error de autorización | Comprobar el contexto del alumno y las subvenciones |
| Error de transferencia, interno o de readback | Detalles del error; un fallo interno puede ser de 400 | Comprobar el estado existente antes de repetir la creación |

Siga los pasos por orden específicos del propietario en [Solucionar errores](#troubleshoot-errors).

## Extremo 4

**GET /externalLearnings/{id}**

### Propósito y acceso

Lea el propio envío del alumno autenticado, incluidos los campos disponibles y la información de revisión. Utilícelo para confirmar una escritura o mostrar el estado de un envío.

| Administración | Administrador | Permiso | Tasa | Correcto |
| --- | --- | --- | --- | --- |
| Envío propio en la cuenta del token | No admitido | `learner:read` | 15 solicitudes/minuto | 200; un recurso `externalLearning` |

### Parámetros y solicitud

| Parámetro | Ubicación | Obligatorio | Significado |
| --- | --- | --- | --- |
| `id` | Trazado | Sí | El ID de envío lo devuelve el POST o la lista del alumno |
| `fields[externalLearning]` | Consulta | No | Selección opcional de campos de respuesta |

**Ningún cuerpo.** Reemplace el identificador ficticio por un identificador real obtenido de `POST /externalLearnings` o `GET /externalLearnings` en el mismo contexto de alumno.

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86002
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Un ejemplo abreviado de envío aprobado:

```json
{
  "data": {
    "id": "86002",
    "type": "externalLearning",
    "attributes": {
      "title": "Data visualization clinic",
      "creationSource": "LEARNER",
      "status": "APPROVED",
      "createdAt": "2026-05-18T10:00:00.000Z",
      "modifiedAt": "2026-05-18T12:00:00.000Z",
      "reviewedAt": "2026-05-18T12:00:00.000Z",
      "reviewerComment": "Completion evidence accepted.",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Data visualization clinic"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 2,
            "period": "HOURS"
          }
        }
      ]
    },
    "relationships": {
      "reviewerUserId": {
        "data": {
          "id": "48201",
          "type": "user"
        }
      }
    }
  }
}
```

### Leer la respuesta

- `data.id` y `data.type` identifican el envío.
- `data.attributes.fields` contiene entradas de respuesta. Haga coincidir cada entrada con la configuración por id. de campo y, a continuación, interprete su `value` mediante las reglas de campo de definición/sistema.
- Se pueden omitir `reviewedAt`, `reviewerComment` y `relationships.reviewerUserId`. Su ausencia no es una garantía universal de no revisión.
- Cuando existe una vinculación de revisor, su `type=user` e ID se pueden usar en un `GET /users/{id}` autorizado. Consulte el [tutorial de llamada limpia](#conventions-pagination-and-include-support); este extremo no devuelve ningún perfil de usuario incluido.

### Paginación, ordenación, inclusión y errores

Se trata de una lectura de un solo recurso, sin paginación ni ordenación. Las rutas de inclusión incluidas y anidadas no son compatibles con los alumnos; las operaciones de administración no son compatibles.

Falta un identificador de envío no numérico o externo que devuelve **400**, con `code=OBJECT_DOESNT_EXIST` y el título **El objeto no existe**. No es una respuesta de detalle exitosa y vacía. La lista de alumnos, por el contrario, puede devolver correctamente un conjunto vacío.

| Condición | Respuesta a la inspección | Comprobación siguiente |
| --- | --- | --- |
| Envío no disponible para el alumno | 400; `OBJECT_DOESNT_EXIST` | Volver a descubrir un ID de envío propio de la lista; conservar el contexto de token/cuenta |
| Función/acceso incorrecto | 401; error de autorización | El administrador de integración comprueba las subvenciones; el desarrollador utiliza el contexto del alumno |
| Campos seleccionados no válidos | 400; título de selección de campo | Corregir la consulta de campos de respuesta |
| Error interno | Título o detalles del error | Seguir [Solucionar errores](#troubleshoot-errors) |

Un administrador no puede autorizar esta lectura proporcionando un ID copiado de otra cuenta o envío de alumno.

## Extremo 5

**PUT /externalLearnings/{id}**

### Propósito y acceso

Actualizar el propio envío pendiente del alumno. Esta operación utiliza PUT, pero los atributos de escritura omitidos permanecen sin cambios. Una matriz `fields` proporcionada reemplaza todas las respuestas almacenadas; no es una combinación de sólo las entradas editadas.

| Administración | Administrador | Permiso | Tasa | Correcto |
| --- | --- | --- | --- | --- |
| Propia presentación pendiente | No admitido | `learner:write` | 15 solicitudes/minuto | 200; recurso `externalLearning` actualizado |

Los envíos aprobados y rechazados no se pueden editar con esta operación. Los envíos pendientes existentes pueden seguir siendo editables cuando la cuenta deshabilita los nuevos envíos de aprendizaje externo. Todavía se aplican las comprobaciones de propiedad y campo/valor.

### Parámetros y carga útil

| Parámetro o clave JSON | Ubicación | Obligatorio | Significado |
| --- | --- | --- | --- |
| `id` | Trazado | Sí | El ID de envío propio se obtiene del POST o de la lista o el detalle del alumno |
| `data.type` | Cuerpo JSON | Sí | `externalLearning` |
| `data.attributes.fields` | Cuerpo JSON | No | Si se proporciona, complete la matriz de respuestas de reemplazo con los campos obligatorios habilitados |
| `data.attributes.submissionUrl` | Cuerpo JSON | No | Nueva URL S3 compatible para sustitución de datos adjuntos; La URL de CDN real devuelta no es de reemplazo |
| `fields[externalLearning]` | Consulta | No | Selección opcional de campos de respuesta |

La solicitud es un **PUT de cuerpo de JSON**, no una llamada de solo consulta o un PATCH. No incluir `data.id`: la ruta identifica el destino y un ID de cuerpo no se utiliza como una comprobación de igualdad o concurrencia.

### Requisitos previos y valores que se van a reemplazar

1. **Administrador de integración:** Confirma `learner:write` y el contexto del alumno, además de `learner:read` para la preparación y la confirmación.
2. **Desarrollador:** Obtenga el Id. de envío real del POST o `GET /externalLearnings` y, a continuación, lea sus detalles con el mismo contexto de alumno.
3. **Alumno y desarrollador:** Confirme `status=PENDING`. La muestra aprobada con ID 86002 es para un ejemplo de solo lectura; los ejemplos de actualización tienen como destino el identificador de prueba pendiente 86001.
4. **Administrador y desarrollador:** Revise las definiciones de campo actuales. Incluya todos los campos obligatorios activados al reemplazar las respuestas y conserve todas las respuestas opcionales que deban permanecer almacenadas.
5. **Desarrollador:** Reemplace todos los valores y los identificadores de ejemplo/UUID. Para un nuevo archivo adjunto, utilice la carga de S3 completada y confirme que los archivos adjuntos aceptan la nueva URL.

### Ejemplo A: reemplazar la matriz de respuesta, conservar el archivo adjunto

**Método/ruta:** `PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001`.

**Permiso requerido:** `learner:write`.

**Requisitos previos:** El destino real es propiedad del alumno y está pendiente. Las cinco definiciones de respuesta enumeradas están habilitadas; el cuerpo incluye todos los campos obligatorios activados. El campo desplegable ficticio y los identificadores de opción deben reemplazarse por valores de `GET /externalLearningSettings`.

**Reemplazar:** Id. de envío de ruta de la creación/lista, UUID desplegables de la configuración y los valores de aprendizaje. La omisión de `submissionUrl` no modifica los datos adjuntos almacenados.

```http
PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Cuerpo de JSON listo para pegar:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop - completed"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 92
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

No reduzca este cuerpo solo a la entrada de puntuación si el título u otros campos son obligatorios. Una respuesta opcional omitida de una matriz de reemplazo proporcionada no se conserva automáticamente.

### Ejemplo B: reemplazar sólo el archivo adjunto

**Método/ruta:** `PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001`.

**Permiso requerido:** `learner:write`; la configuración/las lecturas de carga requieren `learner:read`.

**Requisitos previos:** Destino pendiente propio y carga de S3 completada compatible; los adjuntos aceptan una nueva URL. No se proporciona ninguna matriz de respuestas, por lo que las respuestas existentes permanecen sin cambios.

**Reemplazar:** El Id. de ruta de la creación/lista y la dirección URL ficticia con la dirección URL S3 cargada real.

```http
PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Cuerpo de JSON listo para pegar:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://example-upload-bucket.s3.us-east-1.amazonaws.com/external-learning/88888888-9999-4aaa-8bbb-cccccccccccc/workshop-updated.pdf"
    }
  }
}
```

La URL de ejemplo no es una carga real. No cambie un archivo adjunto editando una URL de CDN o reenviando otra URL de CDN devuelta: una entrada de CDN reconocida se omite para su sustitución. Una dirección URL nula, no disponible o vacía tampoco borra el archivo adjunto.

### Respuesta y confirmación

Por ejemplo A, un recurso ilustrativo **200 OK** es:

```json
{
  "data": {
    "id": "86001",
    "type": "externalLearning",
    "attributes": {
      "title": "Project facilitation workshop - completed",
      "creationSource": "LEARNER",
      "status": "PENDING",
      "createdAt": "2026-05-18T14:20:00.000Z",
      "modifiedAt": "2026-05-18T14:30:00.000Z",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop - completed"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 92
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

1. Confirme que `data.id` es el destino de ruta de acceso deseado y `data.type=externalLearning`.
2. Compare el conjunto de respuestas devuelto con el reemplazo completo que pretendía. Compruebe el título mediante su respuesta `title` y su proyección de título de solo lectura.
3. Para reemplazar datos adjuntos, inspeccione el `submissionUrl` devuelto y el flujo de trabajo de visualización/descarga de pruebas permitido. Puede ser una dirección URL de distribución de contenido en lugar de la dirección URL S3 enviada.
4. Lea `GET /externalLearnings/{id}` con el mismo contexto de alumno cuando se necesite confirmación. No trate una actualización vacía o un `modifiedAt` modificado como prueba de que ha cambiado un atributo omitido.
5. Antes de volver a intentar una escritura incierta, inspeccione el registro. No utilice solicitudes repetidas del PUT como mecanismo de actualización de estado; usar GET.

### Paginación, ordenación, inclusión y errores

La respuesta es un recurso, sin paginación, ordenación ni inclusión. La actualización e inclusión de administrador no son compatibles.

| Condición | HTTP/detalles públicos | Recuperación |
| --- | --- | --- |
| Falta el destino numérico cuando la función está activada | 404; `ERROR_NOT_FOUND` | Redescubrir un ID de destino y un contexto de cuenta propios |
| Diferente propietario | 403; `ERROR_NO_PERMISSION` | Utilizar el contexto de alumno correcto; no agregar una consulta de ID de usuario |
| Ya aprobado/rechazado | 409; `ERROR_UPDATE_CONFLICT` | Lea el estado y utilice el flujo de trabajo de revisión/nuevo envío, no otro intento de edición |
| Función desactivada sin un destino pendiente elegible | 403; `ERROR_NO_PERMISSION` | El administrador comprueba el estado habilitado; el desarrollador confirma el destino real |
| Matriz de respuesta incompleta o no válida | 400; `ERROR_BAD_REQUEST` | Actualice la configuración y envíe el reemplazo completo previsto |
| Nueva URL no permitida/no válida | 400; `ERROR_BAD_REQUEST` | Comprobación de los archivos adjuntos y carga de S3 completada |
| Valores de sólo lectura o cuerpo mal formado | 400; título/detalles de la carga | Corrija el JSON; no copiar el recurso de GET completo |
| Función/acceso incorrecto | 401; error de autorización | Comprobar el contexto del alumno y las subvenciones |
| Error interno/de readback | Detalles del error | Inspect antes de repetir el cambio |

La validación puede informar primero de un requisito previo anterior que ha fallado; no se garantiza que una solicitud de cuenta deshabilitada con un destino no disponible alcance la misma comprobación de no encontrado que una solicitud de cuenta habilitada. Siga los pasos que se indican en [Solucionar errores](#troubleshoot-errors).

## Solucionar errores

Lea primero el **estado HTTP** y, a continuación, los `code`, `errorId`, `title` y `source.info` disponibles. No se supone una sola estructura `meta.error` para esta familia. No todos los errores contienen código y errorId.

Una respuesta abreviada al conflicto puede tener este aspecto:

```json
{
  "errorId": "ERROR_UPDATE_CONFLICT",
  "title": "An internal error occurred",
  "source": {
    "info": "Submission cannot be updated as it is already APPROVED"
  }
}
```

El errorId específico y la información pueden ser más útiles que el título general. En las tablas siguientes se proporcionan los pasos de solución de problemas **en el orden**. Reemplace marcadores de posición de mensaje como `<fieldId>`, `<type>` y `<submissionId>` por los valores notificados en la respuesta real.

**Propiedad de la interfaz de usuario:** El administrador de integración posee permisos de aplicación y configuración de autorización en **Aplicaciones**. El administrador posee la configuración del campo de aprendizaje externo de la cuenta. El responsable o el revisor designado es el propietario de las decisiones de revisión. Los autores no corrigen los formatos de token, JSON de respuesta a campos, bloqueos de propiedad o revisión cambiando la configuración del curso. Cuando no se aplica ningún cambio en la interfaz de usuario, el desarrollador corrige la solicitud; no invente una solución alternativa para la configuración.

### Errores de autenticación y funciones

| Respuesta o condición | Pasos de solución de problemas ordenados |
| --- | --- |
| 401; `Unauthorized Access`, error de rol efectivo o de acceso a token incorrecto | &#x200B;1. **Desarrollador:** Compruebe la autorización del host regional y del portador; utilice el token del alumno que inició sesión en lugar del contexto de administrador.<br>2. **Administrador de integración:** Revise los permisos de lectura/escritura del alumno de la aplicación en Aplicaciones y el contexto de cuenta o usuario autorizado. Un token con formato incorrecto o caducado debe corregirse mediante OAuth, no una configuración de la característica de autor o administrador.<br>3. **Desarrollador:** Vuelva a intentar la lectura o escritura necesarias con la autorización del alumno corregida; no cambie el selector de referencia de API como corrección de autorización. |

Para un token no válido, utilice el flujo de trabajo de renovación/reautorización de OAuth compatible. No envíe nunca secretos de cliente ni actualice tokens a una interfaz pública de alumno, ni tampoco los incluya en un ejemplo de asistencia técnica.

### Cuerpos de solicitud, parámetros y campos de respuesta

| Título o condición públicos | Pasos de solución de problemas ordenados |
| --- | --- |
| 400; `Data object missing` | &#x200B;1. **Desarrollador:** Agrega el objeto `data` de nivel superior y `type=externalLearning` exacto al cuerpo de JSON.<br>2. **Desarrollador:** Compare con el ejemplo completo de POST/PUT. Ninguna configuración de IU de administrador o autor corrige el sobre.<br>3. **Desarrollador:** Vuelva a enviar el cuerpo corregido en una cuenta de prueba e inspeccione el recurso devuelto. |
| 400; `Field Missing`, con `source.info=fields` al crear | &#x200B;1. **Desarrollador:** Proporcione una matriz `data.attributes.fields` no nula.<br>2. **Administrador y desarrollador:** Revisar las definiciones de campo obligatorias habilitadas; la matriz también debe cumplir esos requisitos de cuenta. No quite la configuración obligatoria para compensar la falta de un miembro JSON.<br>3. **Desarrollador:** Envíe el cuerpo de creación completo y confirme las respuestas en la respuesta de 2011. |
| 400; `Field Unexpected` | &#x200B;1. **Desarrollador:** Quite cambios conocidos de solo respuesta como el estado, las marcas de tiempo, `attributes.title` o las relaciones con los revisores; sólo los campos y submitUrl son atributos de escritura.<br>2. **Desarrollador:** Utilice el ejemplo de escritura, no un recurso de GET copiado. Ningún permiso de IU de administrador o autor permite escribir aquí a estos miembros.<br>3. **Desarrollador:** Reintente y confirme los cambios admitidos previstos. |
| 400; `Field Type incorrect` | &#x200B;1. **Desarrollador:** Compruebe el tipo JSON del atributo con nombre; fields es una matriz y submitUrl es una cadena.<br>2. **Administrador y desarrollador:** Para los valores de respuesta, compárelos con la definición de campo de la cuenta; si no se cambia la interfaz de usuario, se corrige una discrepancia entre la matriz y el sobre de cadena.<br>3. **Desarrollador:** Envía valores escritos correctamente e inspecciona la matriz de campos resultante. |
| 400; `Allowed fields` o un título de formato de cuerpo/atributo no válido | &#x200B;1. **Desarrollador:** Restaura la forma completa de datos/tipo/atributos y usa solo los atributos de escritura permitidos.<br>2. **Desarrollador:** Compruebe el JSON válido y el cuerpo real, no solo el modelo de respuesta de la referencia. Ningún cambio de IU de administrador o autor se aplica a JSON con formato incorrecto.<br>3. **Desarrollador:** Vuelva a enviar el ejemplo de POST o PUT adecuado con valores de cuenta reales. |
| 400; `Incorrect field key` | &#x200B;1. **Desarrollador:** Use `fields[externalLearning]` o `fields[externalLearningSettings]` para el tipo de respuesta real.<br>2. **Desarrollador:** Corrija la clave de consulta; esta no es una solicitud para cambiar la definición de campo de una cuenta en la IU de administración.<br>3. **Desarrollador:** Reintente primero sin seleccionar el campo y, a continuación, agregue la selección corregida. |
| 400; `Incorrect field value` para la selección de respuestas | &#x200B;1. **Desarrollador:** Utilice el nombre exacto de relación/atributo de recurso, como título, estado o reviewerUserId.<br>2. **Desarrollador:** Separar la selección de respuestas de los identificadores de respuesta personalizados; La configuración de campos de administrador o autor no es una solución para una consulta de campo de respuesta mal escrita.<br>3. **Desarrollador:** Vuelva a intentar una llamada limpia y, a continuación, la consulta corregida. |
| 400; error de paginación negativo o no entero o error genérico de entrada numérica | &#x200B;1. **Desarrollador:** Usar números enteros; el desplazamiento no debe ser negativo y el límite debe ser positivo.<br>2. **Desarrollador:** Quite las claves de consulta no admitidas. Ningún cambio de IU de administrador o autor corrige la sintaxis de consultas numéricas.<br>3. **Desarrollador:** Vuelva a intentar el desplazamiento 0/límite 10 y, a continuación, avance normalmente. |
| 400; `Page limit exceeded` porque el límite es demasiado grande | &#x200B;1. **Desarrollador:** Use 100 o menos sin incluir; quitar inclusión no admitida. Una consulta de inclusión no vacía tiene un límite máximo de 10.<br>2. **Desarrollador:** Corrige el tamaño de la página en lugar de cambiar la configuración de la cuenta o del autor.<br>3. **Desarrollador:** Inicie de nuevo la secuencia de páginas con un límite positivo válido. |
| 400; `Page limit exceeded` en el desplazamiento 5000 o superior | &#x200B;1. **Desarrollador:** Deténgase antes del techo; no siga un vínculo siguiente más allá.<br>2. **Desarrollador:** No introduzca un cursor o lote de ID para omitir el límite. No hay invalidación de IU de administrador/autor en este extremo.<br>3. **Desarrollador:** Reinicie digitalizaciones posteriores desde la primera página con protecciones de vínculo duplicado o repetido. |
| 400; `Unsupported Media Types` | &#x200B;1. **Desarrollador:** Envía el encabezado de aceptación de la API JSON y, para el POST o PUT, el tipo de contenido JSON que se muestra en esta guía.<br>2. **Desarrollador:** Compruebe el cuerpo y los encabezados de la solicitud. Si no hay ninguna configuración de IU de administrador o autor, se cambiará una solicitud de medios con formato incorrecto.<br>3. **Desarrollador:** Vuelva a intentar el método o la ruta admitidos con encabezados corregidos. |
| 400; `Method Not Supported` | &#x200B;1. **Desarrollador:** Utilice el método en la matriz del extremo; la actualización del envío es PUT, no PATCH.<br>2. **Desarrollador:** No agregue métodos de revisión, eliminación o escritura de configuración en estas rutas. Ningún cambio de función en la interfaz de usuario crea una operación pública que falta.<br>3. **Desarrollador:** Vuelva a intentar la solicitud admitida. |

Los atributos desconocidos también se pueden omitir en lugar de rechazarse. Una respuesta exitosa no es evidencia de que un campo indocumentado haya cambiado; lea los campos de resultados admitidos.

### Destino, propiedad, estado de revisión y disponibilidad

| Respuesta y mensaje | Pasos de solución de problemas ordenados |
| --- | --- |
| detalle de GET: 400; `code=OBJECT_DOESNT_EXIST`, título `Object doesn't exist` | &#x200B;1. **Desarrollador:** Obtenga un ID de envío propio del POST o de la lista del alumno; no adivine los identificadores ni use otros identificadores de alumno.<br>2. **Administrador/alumno:** Confirme la cuenta y el contexto de alumno previstos. El acceso a la IU de administración no anula la visibilidad de esta API de solo alumno.<br>3. **Desarrollador:** Vuelva a intentarlo con el mismo alumno autorizado; manejar el registro no disponible sin fabricar datos. |
| PUT: 404; `ERROR_NOT_FOUND`; Envío de aprendizaje externo con id.<submissionId>&#39; no encontrado | &#x200B;1. **Desarrollador:** Vuelva a descubrir un identificador de envío numérico de la lista del alumno y compruebe el contexto regional o de cuenta.<br>2. **Administrador/alumno:** Confirme el alumno y el registro previstos; no trate un token de administrador como un lector de destino alternativo.<br>3. **Desarrollador:** Actualice solo un registro pendiente propio existente. Una comprobación de disponibilidad anterior puede producir un fallo diferente cuando la función está desactivada. |
| PUT: 403; `ERROR_NO_PERMISSION`; El envío no pertenece al usuario especificado | &#x200B;1. **Desarrollador:** Detenga la solicitud de propietario cruzado y confirme qué token de alumno está en uso.<br>2. **Administrador o administrador de integración:** Revise la autorización de usuario o cuenta prevista; ni la configuración de autor ni las concesiones de la API de contexto de administrador autorizan la edición del envío de otro alumno aquí.<br>3. **Desarrollador:** Utilice un flujo de trabajo de registro propio autorizado, no una consulta de identificador de usuario agregada. |
| PUT: 409; `ERROR_UPDATE_CONFLICT`; El envío no se puede actualizar porque ya se ha APROBADO o RECHAZADO | &#x200B;1. **Desarrollador:** Lea el estado actual y detenga los reintentos de la misma edición.<br>2. **Responsable/revisor designado:** Compruebe la decisión de revisión registrada. Si no hay permisos de administrador o autor, se puede editar un registro cerrado mediante este PUT.<br>3. **Alumno:** Use un flujo de trabajo de nuevo envío adecuado si se necesita un nuevo registro de aprendizaje y se habilita la creación de cuentas; no sobrescriba el estado de revisión. |
| Crear actualización o no elegible: 403; `ERROR_NO_PERMISSION`; La función de aprendizaje externo no está activada para esta cuenta | &#x200B;1. **Desarrollador:** Lea la configuración y, para actualizarla, lea o identifique el registro propio deseado.<br>2. **Administrador:** Revise el estado habilitado para aprendizaje externo y la cuenta deseada. Las concesiones de integración o la configuración del curso de autor no habilitan una característica deshabilitada.<br>3. **Desarrollador:** Crear solo cuando esté habilitado; un registro pendiente propio existente puede ser elegible para la actualización, pero esto no es una omisión general de propiedad, estado de revisión o comprobaciones de campo. |

### Definiciones de campo y valores ordinarios

Estos errores de campo de negocio usan **400**, `errorId=ERROR_BAD_REQUEST` y el mensaje detallado en `source.info`.

| Mensaje | Pasos de solución de problemas ordenados |
| --- | --- |
| Faltan los campos obligatorios: <fieldIds> | &#x200B;1. **Desarrollador:** Lea la configuración e incluya todos los campos obligatorios no adjuntos notificados habilitados.<br>2. **Administrador:** Revise la configuración de campos obligatorios/habilitados. En el PUT, confirme que el reemplazo previsto contiene respuestas necesarias, no sólo entradas modificadas.<br>3. **Desarrollador:** Vuelva a enviar la matriz de campos completa deseada e inspeccione las respuestas devueltas. |
| Campo con id. &#39;<fieldId>&#39; no está definido en la configuración de la cuenta | &#x200B;1. **Desarrollador:** Reemplace el identificador adivinado/obsoleto por uno devuelto en coreFields/customFields.<br>2. **Administrador:** Revise las definiciones de campo configuradas de la cuenta; no cree un UUID en la solicitud.<br>3. **Desarrollador:** Vuelva a intentarlo con el Id. actual exacto y la forma de valor correcta. |
| Campo &#39;<fieldId>&#39; no está habilitado | &#x200B;1. **Desarrollador:** Quite la respuesta deshabilitada de la solicitud a menos que cambie la configuración de cuenta prevista.<br>2. **Administrador:** Revise el estado habilitado de ese campo; la habilitación debe ser una decisión de directiva deliberada, no una solución alternativa de formato.<br>3. **Desarrollador:** Actualice la configuración y vuelva a enviar la matriz completa adecuada. |
| Campo &#39;<fieldId>&#39; tipo no coincidente: se esperaba &#39;<type>&#39; | &#x200B;1. **Desarrollador:** Use el tipo de la definición devuelta u omita el tipo de respuesta; mantenga el valor escrito correctamente.<br>2. **Administrador:** Revise el tipo de campo configurado y el control de formulario deseado. Los autores no cambian esto publicando el contenido del curso.<br>3. **Desarrollador:** Vuelva a intentarlo con la definición o el valor correctos; la puntuación, fecha y duración del sistema aún requieren sus formas de objeto. |
| Campo &#39;<fieldId>&#39; tiene un valor no válido | &#x200B;1. **Desarrollador/alumno:** Proporcione un valor válido; las respuestas obligatorias no pueden ser nulas y `TEXT` respuestas no deben contener las secuencias rechazadas enumeradas en [Valores de campo permitidos](#allowed-field-values).<br>2. **Administrador:** Revise el tipo de definición, el estado habilitado y el estado obligatorio. No invalide un permiso o una comprobación de contenido mediante una configuración de interfaz de usuario no relacionada.<br>3. **Desarrollador:** Envíe el valor corregido y confírmelo en la respuesta. |
| Campo &#39;<fieldId>&#39; debe ser un número dentro del intervalo de enteros | &#x200B;1. **Desarrollador:** Envía un escalar compatible con enteros dentro del intervalo de enteros, no un objeto o un valor fraccionario o de cadena que no se pueda analizar.<br>2. **Administrador:** Confirme que la definición deseada es un número escalar, no el campo de puntuación estructurado.<br>3. **Desarrollador:** Vuelva a intentarlo con la respuesta numérica corregida. |
| Campo &#39;<fieldId>&#39; debe ser un valor booleano (true/false) | &#x200B;1. **Desarrollador:** Enviar JSON verdadero o falso; no utilice sí/no o 1/0.<br>2. **Administrador:** Confirme que el campo es CHECKBOX y que la integración usa el control correcto.<br>3. **Desarrollador:** Reintente e inspeccione el valor booleano. |
| Campo &#39;<fieldId>El valor &#39; no es una opción válida | &#x200B;1. **Desarrollador:** Envíe el valor de option_id actual desde las opciones de ese campo, no una etiqueta de presentación.<br>2. **Administrador:** Revise el menú desplegable configurado y sus Id. de opción; el desarrollador actualiza la configuración después de cambiar la opción.<br>3. **Desarrollador:** Vuelva a intentarlo con el Id. de opción propio del campo seleccionado. |
| Campo &#39;<fieldId>&#39; debe ser una marca de tiempo ISO 8601 UTC válida | &#x200B;1. **Desarrollador:** Envía una marca de tiempo UTC ISO 8601 válida con Z; el mensaje detallado incluye una marca de tiempo de ejemplo.<br>2. **Administrador:** Confirme la definición de MARCA DE TIEMPO escalar deseada. Para el campo de fecha del sistema, el desarrollador utiliza en su lugar el objeto de fecha. Ningún cambio de IU repara una cadena de marca de tiempo no válida.<br>3. **Desarrollador:** Vuelva a intentar el valor con la forma correcta y vuelva a leerlo. |
| Campo &#39;<fieldId>&#39; tiene un tipo no admitido | &#x200B;1. **Desarrollador:** Use una combinación de definición y valor admitida; JSON_OBJECT es para los campos del sistema estructurados, no para un objeto personalizado arbitrario.<br>2. **Administrador:** Revise el tipo configurado del campo; no reinterprete una definición deshabilitada o incompatible en el cliente.<br>3. **Desarrollador:** Actualice la configuración y envíe la forma de respuesta admitida. |

### Errores de puntuación, fecha y duración

Estos errores también utilizan **400 ERROR_BAD_REQUEST**. Las respuestas estructuradas opcionales vacías no crean valores de aprendizaje predeterminados.

| Mensaje o condición | Pasos de solución de problemas ordenados |
| --- | --- |
| El campo de puntuación debe contener valores numéricos de max_score y de managed_score | &#x200B;1. **Desarrollador:** Envíe un objeto de puntuación con ambas claves rellenadas; si la respuesta es opcional y desconocida, omítala en su lugar.<br>2. **Administrador:** Revise si la puntuación está habilitada y es obligatoria. No hay ninguna configuración de gradación de autor que rellene una puntuación de aprendizaje externo.<br>3. **Desarrollador:** Vuelva a intentar la puntuación completa y confirme sus valores almacenados. |
| El campo de puntuación max_score y managed_score deben ser enteros | &#x200B;1. **Desarrollador:** Use valores enteros, no fracciones o cadenas no numéricas.<br>2. **Administrador:** Confirme la definición de puntuación estructurada; ninguna configuración de IU repara JSON numérico.<br>3. **Desarrollador:** Vuelva a intentarlo con enteros válidos. |
| max_score no puede ser negativo | &#x200B;1. **Desarrollador/alumno:** Corrija la puntuación máxima en un entero no negativo y asegúrese de que los datos de aprendizaje sean precisos.<br>2. **Administrador:** Revise los requisitos de los campos de puntuación, no los grados de cursos no relacionados.<br>3. **Desarrollador:** Envíe la puntuación corregida; mantenga la puntuación alcanzada no negativa en la integración también. |
| la puntuación_conseguida no puede superar la puntuación_máxima | &#x200B;1. **Desarrollador/alumno:** Correcto alcanzado o puntuación máxima según el resultado real.<br>2. **Administrador:** Revise la definición de puntuación; un cambio de permiso no es una corrección numérica.<br>3. **Desarrollador:** Reintente e inspeccione ambos valores de puntuación. |
| El valor del campo de fecha debe ser un objeto JSON con al menos uno de fecha_inicial o fecha_final proporcionado | &#x200B;1. **Desarrollador:** Utilice el objeto de fecha que se muestra en esta guía e incluya una fecha de inicio o una fecha de finalización válida cuando sea necesario o se rellene; el texto de error completo también incluye el ejemplo de objeto.<br>2. **Administrador:** Fecha de revisión habilitada/configuración obligatoria. Ninguna configuración del módulo de autor proporciona este valor.<br>3. **Desarrollador:** Vuelva a intentar la entrada de fecha con la forma correcta. |
| El valor del campo &#39;fecha_inicial&#39; o &#39;fecha_final&#39; debe ser una marca de tiempo UTC ISO 8601 válida | &#x200B;1. **Desarrollador:** Corrija la cadena de marca de tiempo con nombre dentro del objeto de fecha.<br>2. **Administrador:** Confirme los requisitos del campo de fecha; ningún cambio en la interfaz de usuario hace válida una cadena de marca de hora no válida.<br>3. **Desarrollador:** Vuelva a intentar los valores UTC válidos y confirme la exploración de la fecha en los campos[].value. |
| La fecha inicial debe ser anterior o igual a la fecha final | &#x200B;1. **Desarrollador/alumno:** Corrija el orden cronológico para reflejar la experiencia de aprendizaje real.<br>2. **Administrador:** Revise la definición de fecha; no hay ninguna modificación de autor/permiso para las fechas invertidas.<br>3. **Desarrollador:** Reintente e inspeccione ambas fechas devueltas. |
| start_date no debe ser anterior a 1900-01-01T00:00:00Z | &#x200B;1. **Desarrollador/alumno:** Corrija un valor histórico no válido en una fecha de inicio exacta admitida.<br>2. **Administrador:** Revise el requisito de fecha; no fabrique una fecha únicamente para omitir la validación.<br>3. **Desarrollador:** Envíe el valor corregido admitido. |
| El valor del campo de duración debe ser un objeto JSON con timeSpan y period proporcionados | &#x200B;1. **Desarrollador:** Proporcione el objeto de duración completa; el mensaje completo incluye un ejemplo timeSpan/period.<br>2. **Administrador:** Duración de la revisión habilitada/configuración obligatoria. Esta respuesta externa no se completa con ninguna configuración de duración del curso de autor.<br>3. **Desarrollador:** Reintente con ambos valores e inspeccione el resultado. |
| duration timeSpan debe ser un entero positivo | &#x200B;1. **Desarrollador/alumno:** Proporcione una duración exacta de entero positivo; no utilice valores cero, negativos o fraccionarios.<br>2. **Administrador:** Confirme la definición de duración prevista; ninguna configuración de IU repara un número no válido.<br>3. **Desarrollador:** Vuelva a intentar leer el valor de duración. |
| El período de duración debe ser de MINUTOS, HORAS, DÍAS, SEMANAS, MESES, AÑOS (distingue entre mayúsculas y minúsculas) | &#x200B;1. **Desarrollador:** Usa uno de esos valores exactos en mayúsculas.<br>2. **Desarrollador:** Corregir formato de solicitud; no se necesita ningún cambio de IU de administrador o autor para el caso de carta.<br>3. **Desarrollador:** Vuelva a intentar el objeto de duración completa. |

### Errores de datos adjuntos

Estos errores utilizan **400 ERROR_BAD_REQUEST** a menos que se produzca otro error previo anteriormente.

| Mensaje o condición | Pasos de solución de problemas ordenados |
| --- | --- |
| se requiere submitUrl | &#x200B;1. **Desarrollador:** Complete la carga admitida e incluya la dirección URL S3 real al crearla.<br>2. **Administrador:** Revise los datos adjuntos habilitados o la configuración obligatoria. Cambie la directiva sólo si lo desea, para no omitir la evidencia necesaria.<br>3. **Desarrollador:** Vuelva a intentar crear el cuerpo completo e inspeccione la dirección URL de datos adjuntos devuelta. |
| submitUrl no se acepta cuando el campo de archivos adjuntos está desactivado | &#x200B;1. **Desarrollador:** Quite la nueva dirección URL de la solicitud cuando no se permiten datos adjuntos.<br>2. **Administrador:** Revise el estado habilitado de los datos adjuntos previstos. Una configuración de permiso o autor no la omite.<br>3. **Desarrollador:** Actualice la configuración y vuelva a enviar la solicitud correspondiente. |
| submitUrl debe ser una dirección URL S3 válida | &#x200B;1. **Desarrollador:** Usa la URL de carga HTTPS de S3 compatible completada, no una ruta de acceso local, sitio arbitrario o URL de ejemplo de CDN.<br>2. **Administrador/desarrollador de integración:** Compruebe el permiso de lectura del alumno para las llamadas de información/firma de carga compatibles; El administrador comprueba si se aceptan archivos adjuntos. Ninguna configuración de interfaz de usuario corrige una dirección URL mal formada.<br>3. **Desarrollador:** Vuelva a intentarlo con la dirección URL real del archivo cargado y confirme el resultado. |
| Campo &#39;<fieldId>&#39; de tipo FILE_UPLOAD se debe proporcionar como submitUrl, no en campos | &#x200B;1. **Desarrollador:** Mueva el control de datos adjuntos a attributes.submitUrl y quite la respuesta FILE_UPLOAD.<br>2. **Administrador:** Revisar la configuración de datos adjuntos; no cambie el tipo de valor para fingir que el contenido del archivo es texto.<br>3. **Desarrollador:** Envía el cuerpo con la forma correcta. |
| No se pudo descargar el envío desde S3 o no se pudo cargar el envío a CDN | &#x200B;1. **Desarrollador:** Compruebe que la carga compatible real existe y que la dirección URL está intacta; quitar secretos de ejemplos de diagnóstico.<br>2. **Administrador/desarrollador de integración:** Compruebe la autorización del flujo de trabajo de carga; El administrador confirma la configuración de adjuntos. Los errores de transferencia o servicio no se corrigen mediante la configuración del curso del autor.<br>3. **Desarrollador:** Envíos existentes de Inspect antes de reintentar la creación; elevar un error de transferencia persistente con detalles de solicitud redactados. |

Una URL de CDN existente reconocida en el PUT se puede omitir sin ningún error. Confirme la sustitución de archivos adjuntos desde la URL almacenada devuelta, no solo desde un estado correcto.

### Fallos internos y resultados inciertos

1. **Desarrollador:** estado de Inspect, errorId/código, título y source.info censurado. Algunos errores internos o de devolución de recursos usan 400 con **Se produjo un error interno**; no se debe suponer que cada 400 es un error de formato JSON.
2. **Desarrollador:** Lea la lista o los detalles del alumno para determinar si el cambio previsto se produjo antes de repetir una mutación. Mantenga disponibles el ID de destino y los valores deseados.
3. **Administrador de integración:** Confirme que la autorización de la aplicación sigue siendo válida. **Administrador:** Confirme la cuenta y la configuración previstas. Ni la función ni un autor deben cambiar la configuración no relacionada para ocultar un error del servicio.
4. **Desarrollador/soporte:** Vuelva a intentar las lecturas adecuadas con retrasos limitados cuando el error sea transitorio. Elevar los errores persistentes con el método/ruta, el estado HTTP, los campos de error relevantes y las configuraciones/ID censurados. No incluya tokens, secretos, valores de firma, direcciones URL de evidencia confidencial ni diagnósticos internos.

## Notas importantes de uso

- **Pendiente no aprobado.** POST crea un registro pendiente. Ni una creación correcta ni un certificado cargado significan que la revisión se haya completado.
- **Aquí solo se muestran los registros del propio alumno.** No hay ningún filtro de ID de usuario compatible ni ruta de lista/creación/actualización administrativa en esta familia.
- **PUT no es un reemplazo de recursos completos.** Los atributos de escritura omitidos permanecen sin cambios, mientras que una matriz de campos suministrados reemplaza a la matriz de respuesta almacenada. Las respuestas opcionales omitidas en esa matriz no se vuelven a combinar automáticamente.
- **No hay ninguna operación de eliminación/borrado aquí.** SubmitUrl nulo, ausente o vacío no quita los datos adjuntos; una URL de CDN devuelta no es una nueva entrada de datos adjuntos.
- **Los campos de solo lectura son de solo lectura.** Envíe el título como una respuesta de campo, no attributes.title. El estado, el origen de creación, las marcas de tiempo y la información del revisor no se pueden editar a través de estas escrituras.
- **El Id. de ruta controla el PUT.** Un ID de cuerpo no es una comprobación de igualdad de identidad, prevención de duplicados o concurrencia. Omítelo.
- **La deshabilitación de características no cierra los registros pendientes existentes.** Los envíos pendientes de propiedad pueden seguir reuniendo las condiciones para su actualización. Cuando está desactivada, la validación de los campos principales para esas ediciones sigue las definiciones principales predeterminadas en lugar de suponer que las modificaciones principales almacenadas permanecen activas; revise las respuestas básicas necesarias con el administrador si la validación de campos difiere de la configuración almacenada mostrada.
- **No se han rellenado valores inventados.** La puntuación, la duración o las fechas de aprendizaje omitidas no se convierten en una fecha de logro o finalización predeterminada. Las marcas de tiempo creadas o modificadas por el servidor son independientes de las fechas de aprendizaje enviadas.
- **La ausencia no es prueba de la inexistencia.** Se pueden omitir los atributos que aceptan valores NULL y la vinculación del revisor; los cambios del ciclo de vida del usuario pueden eliminar la información de revisión de identificación sin borrar el estado de revisión.
- **La paginación no es una fuente de cambio.** Los registros modificados pueden moverse entre páginas de desplazamiento; no hay ningún cursor compatible, consulta modificada desde, punto de control duradero o secuencia de eliminación aquí.
- **Un vínculo siguiente no es una garantía.** Puede llevar a una página vacía o más allá del límite de desplazamiento. Se requieren límites positivos, comprobaciones de origen y protecciones de vínculos repetidos para realizar un recorrido de la página fiable.
- **No depende de la entrada omitida.** Los atributos desconocidos y las claves de consulta no admitidas no son una forma de agregar funcionalidad. La inclusión no admitida afecta a los límites de la lista y los identificadores pueden afectar a la generación del siguiente vínculo sin seleccionar un lote admitido.
- **Estos envíos son registros de aprendizaje independientes.** No asuma que esta familia inscribe al alumno en cursos de formación, actualiza el progreso del curso o emite un premio de ALM como efecto secundario.

## Crear flujos de trabajo comunes

### Crear un formulario de envío basado en la configuración

1. Obtenga la autorización de lectura y escritura del alumno para el flujo de trabajo previsto.
2. Lea GET /externalLearningSettings. Compruebe el estado activado antes de ofrecer la creación; los registros propios existentes todavía se pueden mostrar cuando los nuevos envíos están deshabilitados.
3. Presente los campos principales o personalizados habilitados mediante etiquetas devueltas, tipos de valor, orden y valores obligatorios. Active una casilla de verificación para los valores booleanos y los ID de opción reales para los valores desplegables.
4. Mantenga la entrada de datos adjuntos separada de las respuestas normales. Determine si el campo de datos adjuntos acepta o requiere una carga.
5. Mantenga los ID de campo y los ID de opción de la respuesta con el formulario. Actualice las definiciones antes de enviar un formulario obsoleto después de los cambios de configuración.
6. Envíe solo los atributos permitidos y muestre el ID o el estado de envío devuelto. No haga que un formulario envíe campos de revisión de solo lectura o de marca de hora.

### Enviar aprendizaje con pruebas

1. Confirme que el aprendizaje y las pruebas pertenecen al alumno autenticado.
2. Leer los requisitos de campos/archivos adjuntos actuales con acceso de lectura del alumno.
3. Complete la carga compatible utilizando su información de carga y los requisitos de firma. Mantenga privadas las credenciales de carga y las direcciones URL confidenciales.
4. Envíe al POST/externalLearnings con la dirección URL S3 real y la matriz de respuestas necesaria completa.
5. Identificador 201 Creado y mantener data.id. Muestra el estado pendiente devuelto y la información de datos adjuntos almacenados disponibles.
6. Lea el registro más adelante para ver el estado de la revisión. No se debe inferir la aprobación de un correo electrónico, carga de archivos o HTTP correctos.

### Revisar un envío pendiente

1. Descubre el propio ID de envío de la creación o la lista del alumno.
2. Lea los detalles actuales y confirme el estado pendiente antes de la edición. El revisor puede cambiar el estado mientras el formulario del alumno está abierto.
3. Actualice la configuración. Crear la matriz de respuestas completa prevista, conservando las respuestas opcionales que deben permanecer almacenadas.
4. Envía al PUT con esa matriz, una nueva URL S3 compatible si se reemplazan pruebas, o ambas cosas. Omitir un atributo que debe permanecer sin cambios.
5. Compare el registro devuelto con los valores deseados. Controle 409 leyendo el estado de revisión actual en lugar de volver a intentar la misma edición.
6. Para un registro aprobado/rechazado, utilice el flujo de trabajo adecuado de nueva presentación/revisión; estas API no la vuelven a abrir.

### Actualizar el historial de envíos de un alumno

1. Inicie el aprendizaje GET/externo en la posición 0 con un límite positivo y el mismo contexto de alumno/cuenta durante la digitalización.
2. Procese todos los miembros de datos y compare registros mediante el tipo y el identificador. Considere modifiedAt como información devuelta, no como un filtro modificado desde compatible.
3. Siga los siguientes vínculos que avancen solo en el origen regional aprobado y por debajo de la compensación 5000. Deténgase si los resultados están vacíos o no hay continuación.
4. Evite registros duplicados, registros movidos y vínculos repetidos mientras cambia el historial del alumno.
5. Comenzar a actualizar más tarde desde la primera página. No guarde un cursor de desplazamiento o inventado como posición de sincronización duradera.

## Prepararse para el inicio

| Verificar | Propietario | Confirmación |
| --- | --- | --- |
| Cuenta regional y contexto de alumno | Administrador/desarrollador de integración | La autorización y las solicitudes utilizan el host asignado y el alumno previsto |
| Subvenciones OAuth necesarias | Administrador de integración | Lee el alumno de uso :read; escribe use learner:write; un flujo de trabajo combinado tiene |
| Configuración de cuenta y campo | Administrador/desarrollador | La lectura de la configuración proporciona campos habilitados/obligatorios actuales e identificadores reales de campo/opción |
| Escribir forma de cuerpo | Desarrollador | envolvente de datos/tipo/atributos; solo campos/subscripciónUrl; no se copiaron valores de solo lectura ni id. de cuerpo |
| Precisión del valor de aprendizaje | Alumno/desarrollador | Fechas/duración/puntuación válidas e información de aprendizaje veraz; sin valores predeterminados fabricados |
| Flujo de pruebas | Desarrollador/administrador | URL de carga admitida real completada y la configuración de anexos adecuada |
| Crear/actualizar resultados | Desarrollador | Controlar 201 para el POST, 200 para el PUT y confirmar ID, campos o estado reales |
| Bloqueos de propiedad y revisión | Desarrollador/revisor | Las ediciones de propietarios cruzados y aprobadas/rechazadas se gestionan sin soluciones alternativas a los permisos |
| Paginación e inclusión | Desarrollador | Límites positivos, límite máximo de compensación, manipulación de eslabones vacíos/repetidos; no hay claves include/filter/IDs/cursor no compatibles |
| Privacidad y recuperación | Desarrollador/Administrador de integración | No hay secretos o URL de evidencia sensible en registros/ejemplos; escrituras inciertas comprobadas antes de reintentar |

Utilice una cuenta de prueba para las creaciones de representantes, las actualizaciones pendientes, la validación de campos, el control de adjuntos y el comportamiento del estado de revisión. Prepare un registro de soporte redactado que contenga el método/ruta, el estado HTTP, los campos de error públicos relevantes y la acción deseada. Mantenga la prueba de la acción de aplicación separada de las fichas del portador y las pruebas personales.

## Preguntas más frecuentes

**¿Puede un token de administrador leer todos los envíos de aprendizaje externos?**
No. Las cinco operaciones de esta familia son solo para alumnos y se refieren a la cuenta o envíos autenticados del alumno. Las responsabilidades administrativas de configuración y revisión son independientes de estos puntos finales públicos.

**¿El aprendizaje externo es igual que un perfil de registro externo?**
No. Esta familia registra envíos de aprendizaje externos. No crea un perfil de registro de usuario externo ni realiza un flujo de trabajo de inscripción.

**¿Por qué crear devuelve 201 cuando el panel de referencia muestra 200?**
Controle **201 Created** con el recurso externalLearning devuelto para el POST /externalLearnings. Preservar data.id y confirmar estado/respuestas de ese recurso.

**¿Hay una operación de PATCH?**
No. La actualización utiliza PUT /externalLearnings/{id}. Se conservan los atributos omitidos; un conjunto de campos proporcionados reemplaza las respuestas almacenadas.

**¿Puedo enviar solo la puntuación cambiada en una matriz de campos?**
Sólo si esa matriz es también el conjunto de respuestas almacenadas previsto completo y satisface los campos obligatorios habilitados. Una matriz de reemplazo no combina las respuestas sin modificar del registro anterior.

**¿Puedo cambiar attributes.title, status o reviewerComment?**
No. Cambie la respuesta de título dentro de los campos. El estado o los comentarios de la revisión, el origen de la creación y las marcas de tiempo son de solo lectura en estas mutaciones.

**¿Puedo editar un envío rechazado o volver a abrir uno aprobado?**
No con este PUT. Los envíos aprobados y rechazados están bloqueados para las ediciones de los alumnos. Utilice un flujo de trabajo adecuado de nueva presentación/revisión cuando se necesite un nuevo registro.

**¿Por qué puede seguir funcionando una actualización pendiente si la opción activada es falsa?**
Los registros pendientes propios existentes tienen una excepción de opción de actualización. La nueva creación sigue bloqueada y se siguen aplicando restricciones de propiedad, validación de campo y estado de revisión.

**¿Debo enviar una URL de CDN o una URL S3?**
Para la creación con pruebas, utilice la dirección URL de carga S3 real admitida. Para reemplazar los datos adjuntos en el PUT, utilice una nueva URL de S3 compatible. Una URL de CDN devuelta reconocida en el PUT no reemplaza el archivo adjunto almacenado; se ignora a tal efecto.

**¿Cómo puedo eliminar un archivo adjunto?**
No se admite ninguna operación de eliminación de datos adjuntos aquí. Falta, null o submitUrl vacío no lo borra.

**¿Dónde puedo obtener los ID de campo personalizado y de opción desplegable?**
Lea GET /externalLearningSettings. Los identificadores de campo están en coreFields/customFields; Los identificadores de opción de un menú desplegable están en sus opciones[].option_id. Las etiquetas y los UUID generados por el cliente no son sustitutos.

**¿Puedo usar include=reviewerUserId o una ruta de acceso más profunda para el revisor?**
No. No hay rutas de inclusión admitidas en estas cinco operaciones. Lea la vinculación de revisor disponible y use un GET/usuarios/{id} autorizado por separado; tipo de coincidencia e ID, y respetar la visibilidad del usuario.

**¿Significa un revisor ausente que el registro nunca se revisó?**
No necesariamente. La vinculación y otros valores que aceptan valores NULL se pueden omitir, incluso después de un cambio en el ciclo de vida del usuario. Utilice el estado disponible y la marca de tiempo de revisión en lugar de inventar una identidad.

**¿Puedo guardar un cursor o desplazamiento para mi próxima sincronización?**
Aquí no existe ningún cursor compatible y las páginas desplazadas no son puntos de control duraderos. Inicie una nueva digitalización y utilice límites positivos, el techo de desplazamiento y salvaguardias de enlaces duplicados/repetidos.

**¿Significa que cada 400 mi JSON está mal formado?**
No. Inspect muestra el título real, code/errorId y source.info. Algunos errores internos o de devolución de resultados utilizan 400 y puede que una mutación se haya completado antes de que se pueda devolver el recurso. Compruebe el estado antes de reintentar el POST.

## &#x200B;17. Recursos adicionales

- [Elija la referencia de API Swagger de EE. UU., la UE o APAC](#test-in-the-swagger-api-reference).
- [Manual del desarrollador de Adobe Learning Manager](https://experienceleague.adobe.com/es/docs/learning-manager/using/integration/developer-manual).
- [Guía del usuario de Adobe Learning Manager](https://experienceleague.adobe.com/es/docs/learning-manager/using/user-guide).

Utilice la referencia regional para el host asignado a la cuenta. Seleccionar función cambia la vista de la API, no los permisos de la aplicación. Mantenga los tokens y los datos personales fuera de los ejemplos compartidos de URL de solicitud, Curl y respuesta.
