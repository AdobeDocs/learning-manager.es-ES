---
title: 'Adobe Learning Manager xAPI: Guía del desarrollador'
description: Conecta experiencias de aprendizaje externas, finalización de módulos y registros de aprendizaje con Adobe Learning Manager.
product: Adobe Learning Manager
api_version: xAPI 1.0.3
endpoint_count: 18
http_methods:
  - GET
  - POST
  - PUT
  - DELETE
source-git-commit: 3c6d3dec8801036d695bd80f9d862fbc79213b65
workflow-type: tm+mt
source-wordcount: '19706'
ht-degree: 2%
---

# Adobe Learning Manager xAPI

**URL de solicitud regional:** Los ejemplos de solicitud de esta guía utilizan la región de EE. UU. Confirme la región de su cuenta y utilice las direcciones URL de solicitud regional correspondientes. Los ejemplos se probaron en una cuenta regional de los Estados Unidos y no se probaron por separado en las demás regiones.

**Límites aplicables a todas las operaciones de esta guía**

- **Token de acceso rechazado.** El servicio de autorización rechaza una solicitud con un token de acceso no válido, caducado o de ámbito insuficiente con HTTP 401 y el título `Execution Error` antes de que llegue al almacén de registros.
- **Demasiadas solicitudes.** Una solicitud que supere el límite se rechaza con HTTP 429 y el cuerpo `{"message":"429 Too many requests"}`. La respuesta incluye `Retry-After` (el número de segundos de espera), `x-rate-limit` (la velocidad configurada) y `x-burst` (la ráfaga configurada). Adobe Learning Manager configura la tasa de cumplimiento y puede variar según la cuenta, la aplicación o el usuario. Espere `Retry-After` y vuelva a intentarlo más despacio y con una concurrencia menor.

Lleva experiencias de aprendizaje externas a Adobe Learning Manager (ALM). Usa instrucciones xAPI para registrar lo que hizo un alumno, capturar el resultado y conectar actividades externas elegibles al progreso del módulo ALM. Recupere registros de aprendizaje para la creación de informes, guarde los datos de reanudación de actividad/alumno mediante Estado y almacene documentos de aplicación mediante las API Perfil de agente y Perfil de actividad.

Esta guía cubre 18 operaciones en este orden: **Instrucción, Agentes, Actividad, Estado, Perfil De Agente, Perfil De Actividad, Acerca De**. En él se explica el acceso de alumnos y administradores por separado, cuerpos prácticos de solicitudes, detección de identificadores, navegación de respuestas y solución de problemas.

**Antes de comenzar:** Utilice una cuenta de prueba y los permisos correctos de xAPI OAuth. Reemplace todos los mensajes de correo electrónico, ID, UUID y IRI de actividad de ejemplo por sus valores de prueba autorizados. Un ejemplo bien formado no autoriza a un llamador ni crea una inscripción de alumno.

## Índice

1. [Propósito y asignación de recursos](#purpose-and-resource-map)
2. [Referencia rápida y matriz de funciones](#quick-reference-and-role-matrix)
3. [Configurar un módulo xAPI y un curso de prueba](#set-up-an-xapi-module-and-test-course)
4. [Autenticación, regiones y encabezados de solicitud](#authentication-regions-and-request-headers)
5. [Identificadores, cargas útiles, paginación y límites](#identifiers-payloads-pagination-and-limits)
6. [Carga útil de finalización y referencia de campo JSON](#completion-payload-and-json-field-reference)
7. [Declaración](#statement)
8. [Agentes](#agents)
9. [Actividad](#activity)
10. [Estado](#state)
11. [Perfil del agente](#agent-profile)
12. [Perfil de actividad](#activity-profile)
13. [Acerca de](#about)
14. [Navegación de respuestas e incluir soporte](#response-navigation-and-include-support)
15. [Errores y solución de problemas](#errors-and-troubleshooting)
16. [Flujos de trabajo comunes y comprobaciones de inicio](#common-workflows-and-launch-checks)
17. [Preguntas más frecuentes](#faq)
18. [Recursos adicionales](#additional-resources)

## Propósito y asignación de recursos

### Qué hace xAPI

La API de Experience, comúnmente llamada **xAPI**, describe las experiencias de aprendizaje como **actor, verbo y objeto**: un alumno ha completado un módulo, ha respondido a una pregunta o ha practicado un procedimiento. Un resultado opcional registra la finalización, aprobado o suspenso, puntuaciones, duración y respuestas. El contexto y las extensiones añaden detalles útiles para la aplicación de aprendizaje y las herramientas de creación de informes.

Un **almacén de registros de aprendizaje (LRS)** acepta y recupera estas instrucciones. ALM tiene un LRS integrado que recibe declaraciones de proveedores de actividad de xAPI externos. El reproductor ALM no graba declaraciones xAPI del contenido alojado en ALM; utilice un proveedor de actividad de xAPI externo para enviar instrucciones al LRS. Es compatible con xAPI 1.0.3. No suponga que la compatibilidad con xAPI 1.0.3 también establece la compatibilidad con xAPI 2.0, un perfil de xAPI concreto o un flujo de trabajo de inicio de cmi5.

Consulte [xAPI.com](https://xapi.com/) y su [Descripción general del desarrollador](https://xapi.com/developer-overview/) para obtener el estándar más amplio. Utilice las reglas de permisos, identificadores y finalización específicas de ALM de esta guía para las solicitudes de ALM.

### Donde ayuda

- Conecte una plataforma de formación, evaluación o simulador externos a un módulo xAPI de ALM.
- Captura resultados más detallados que un indicador de finalización solo, incluidos los datos de respuesta y el tiempo dedicado.
- Correlacionar una experiencia entre varias sentencias mediante un UUID de registro.
- Recuperar registros de aprendizaje para un flujo de trabajo de informes o almacén de datos aprobado.
- Almacene las preferencias de la aplicación para un agente o metadatos compartidos para una actividad sin tratar esos documentos como configuración de curso de ALM.

El registro de una experiencia en el LRS y la actualización de un módulo ALM están relacionados pero son resultados diferentes. Una sentencia se puede almacenar sin cambiar el progreso del curso si su alumno, IRI del módulo, curso o instancia del curso no se puede resolver. La finalización del curso sigue dependiendo de los requisitos del curso configurado.

### Glosario de recursos

| Recurso | Significado | Identidad |
| --- | --- | --- |
| Declaración | El registro de una experiencia. Una instrucción existente no se edita mediante PATCH. | UUID de instrucción. |
| Agente | Persona representada en una instrucción de alumno de ALM. | Usar el correo electrónico registrado en `mbox`, precedido por `mailto:`. |
| Persona | La respuesta de información combinada de los GET/agentes. | Los valores de identidad aparecen en matrices como `mbox`. |
| Verbo | Qué ha ocurrido, por ejemplo completado o contestado. | Un IRI de vocabulario en `verb.id`. |
| Actividad | La experiencia o actividad de aprendizaje. | Un IRI en `object.id` o `activityId`. |
| Definición de actividad | Detalles legibles por los seres humanos y estructurados sobre una actividad. | Parte de la actividad, no un nuevo curso de ALM. |
| Documento de estado | Datos de reanudación/marcador/respuesta de la aplicación para un agente y una actividad, con registro opcional. | Un UUID de estado distinto; el esquema body pertenece a su aplicación. |
| Perfil del agente | Documento de aplicación asociado a un agente. | Un nuevo UUID de perfil y un valor de consulta de agente. |
| Perfil de actividad | Documento de aplicación utilizado para una actividad. | Un nuevo UUID de perfil y un IRI de actividad. |
| Registro | Un identificador de correlación para una experiencia o intento en particular. | UN UUID; no es un ID de inscripción compuesto de ALM. |
| Objeto de aprendizaje ALM, instancia, inscripción, recurso de módulo | El curso de ALM y la asignación de alumno se utilizaban para conectar un resultado de aprendizaje. | ID v2 independientes; no los sustituya por un IRI de actividad. |

## Referencia rápida y matriz de funciones

Las rutas siguientes son relativas a la base de LRS que se muestra en la referencia de la API xAPI para su cuenta. Para la referencia de Estados Unidos, la base es `https://captivateprimelrs.adobe.com/api/xapi`. Vea [regiones y encabezados](#authentication-regions-and-request-headers).

Los ámbitos de OAuth son concesiones de aplicaciones, no funciones de cuentas. Si se mantiene el administrador en la interfaz de usuario, no se agrega `admin:xapi` a un token, y si se selecciona una función en la referencia de API, no se cambia un token existente. No considere el acceso de administrador como un superconjunto universal de acceso de alumno.

| Conjunto | Operación | Permiso y límite del alumno | Límite y permiso de administrador |
| --- | --- | --- | --- |
| Declaración | `POST https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi`; actor debe ser quien llama. | `admin:xapi`; El actor debe ser un usuario registrado en la cuenta. |
| Declaración | `PUT https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi`; actor debe ser quien llama. | `admin:xapi`; El actor debe ser un usuario registrado en la cuenta. |
| Declaración | `GET https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi`; colección relacionada con el llamador; las lecturas individuales también validan la identidad del alumno. Las lecturas de instrucciones anuladas están restringidas. | `admin:xapi`; registros de cuenta, con filtros compatibles. |
| Agentes | `GET https://captivateprimelrs.adobe.com/api/xapi/agents` | `learner:xapi`; búsqueda del agente de la cuenta registrada. Este no es un directorio público sin restricciones. | `admin:xapi`; búsqueda del agente de la cuenta registrada. |
| Actividad | `GET https://captivateprimelrs.adobe.com/api/xapi/activities` | `learner:xapi`; Actividad almacenada en la cuenta por IRI. | `admin:xapi`; Actividad almacenada en la cuenta por IRI. |
| Estado | `GET https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; el agente suministrado debe ser el llamador; seleccione el UUID a través de la asignación de aplicación correcta. | `admin:xapi`; agente de cuenta elegible; se aplican advertencias de asociación de UUID único. |
| Estado | `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; el agente suministrado debe ser el llamador; nuevo UUID de estado. | `admin:xapi`; agente de cuenta elegible; nuevo UUID de estado. |
| Estado | `POST https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; el agente suministrado debe ser el llamador; crear o actualizar el documento seleccionado. | `admin:xapi`; agente de cuenta elegible; crear o actualizar el documento seleccionado. |
| Estado | `DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; el agente suministrado debe ser el llamador; aprobación explícita de documento/colección. | `admin:xapi`; agente de cuenta elegible; aprobación explícita de documento/colección. |
| Perfil del agente | `GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; El agente proporcionado debe ser el llamador. | `admin:xapi`; El agente proporcionado debe estar registrado en la cuenta. |
| Perfil del agente | `PUT https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; El agente proporcionado debe ser el llamador. | `admin:xapi`; El agente proporcionado debe estar registrado en la cuenta. |
| Perfil del agente | `POST https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; El agente proporcionado debe ser el llamador. | `admin:xapi`; El agente proporcionado debe estar registrado en la cuenta. |
| Perfil del agente | `DELETE https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; El agente proporcionado debe ser el llamador. | `admin:xapi`; El agente proporcionado debe estar registrado en la cuenta. |
| Perfil de actividad | `GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`; documento Actividad con ámbito de cuenta. | `admin:xapi`; documento Actividad con ámbito de cuenta. |
| Perfil de actividad | `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`; documento Actividad con ámbito de cuenta. | `admin:xapi`; documento Actividad con ámbito de cuenta. |
| Perfil de actividad | `POST https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`; documento Actividad con ámbito de cuenta. | `admin:xapi`; documento Actividad con ámbito de cuenta. |
| Perfil de actividad | `DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`; documento Actividad con ámbito de cuenta. | `admin:xapi`; documento Actividad con ámbito de cuenta. |
| Acerca de | `GET https://captivateprimelrs.adobe.com/api/xapi/about` | Detección de versiones; no hay datos específicos del alumno. | Detección de versiones; sin datos específicos del administrador. |

**Tasas para las 18 operaciones:** No se ha establecido aquí un valor fijo por solicitud de operación por minuto. Utilice volúmenes de solicitud delimitados, respete un `429` y `Retry-After` cuando se devuelvan, y pregunte al servicio de asistencia de ALM sobre los límites aplicables a su cuenta. No utilice la ausencia de una tarifa establecida como permiso para llamadas ilimitadas. Esta misma regla se aplica a cada sección de extremo.

**Incluir para ambas funciones:** Estas operaciones de xAPI no proporcionan la característica del recurso relacionado con la versión 2 `include`. [Navegación de respuesta](#response-navigation-and-include-support) explica las formas JSON RAW correctas y el tutorial de descubrimiento de la versión 2 independiente.

## Configurar un módulo xAPI y un curso de prueba

Los pasos de módulo/curso siguientes son compatibles con los flujos de trabajo vinculados entre aprendizaje y resultados. Para el almacenamiento independiente de datos de reanudación, use [Preparar un flujo de trabajo de estado](#prepare-a-state-workflow); la publicación o inscripción de un curso no es un requisito previo únicamente para el almacenamiento de ese documento.

### Administrador de integración: registrar y autorizar la solicitud

1. Inicie sesión como administrador de integración y abra **Aplicaciones > Registrar**.
2. Registre la aplicación y sus dominios de redirección permitidos.
3. Habilite los permisos de **acceso de lectura y escritura xAPI de la función de alumno** o **acceso de lectura y escritura xAPI de la función de administrador**. Otorgue únicamente lo que necesite la aplicación.
4. Guarde la aplicación. Guarde el secreto del cliente en su entorno de integración de confianza.
5. Autorización completa para la concesión requerida de `learner:xapi` o `admin:xapi` en la región de cuenta. Genere y verifique cada token de función efectivo por separado.
6. Si la integración también descubre usuarios, recursos de cursos o inscripciones a través de la versión 2, conceda el permiso correspondiente de `learner:read` o `admin:read`. Una concesión de xAPI no concede automáticamente lecturas de la versión 2 y una concesión de lectura de la versión 2 no concede automáticamente acceso a xAPI.

El cambio de un permiso de aplicación por sí solo no sustituye a la obtención de la concesión aprobada prevista. No se debe suponer que la actualización de un token agrega un ámbito que falta.

### Autor: crear el módulo de actividad

1. Abra el flujo de trabajo de creación del curso y agregue un **Módulo de actividad**.
2. En **Type**, elija **Módulo basado en xAPI**.
3. Especifique el IRI de actividad que la plataforma externa enviará como `object.id` o permita que ALM genere un IRI.
4. Vuelva a la página Módulo de actividad y copie exactamente el IRI guardado. Mantenga sincronizada la configuración de la plataforma externa y el módulo ALM.
5. Publish muestra el módulo y el curso a través del flujo de trabajo de creación normal.

Una IRI identifica una actividad lógica y debe ser única para la configuración de módulo correspondiente. No reutilice un IRI para módulos no relacionados. Los flujos de trabajo de cuenta compartida y certificación periódica pueden producir un IRI diferente; descubra el destino actual en lugar de conservar un valor antiguo.

### Administrador: preparar al alumno y la instancia del curso

1. En **Usuarios > Internos** o **Usuarios > Externos**, confirme que el alumno está registrado y cumple los requisitos en la cuenta de destino.
2. Abra el curso y confirme su estado de publicación y la instancia prevista.
3. Inscriba al alumno de prueba en esa instancia mediante el flujo de trabajo de inscripción normal.
4. Confirme que el módulo xAPI es el módulo de destino y compruebe otros módulos obligatorios, requisitos previos, fechas límite y requisitos de finalización.
5. Si hay varias inscripciones o instancias de cursos implicadas, identifique explícitamente la inscripción prevista antes de enviar la finalización. Un UUID de registro personalizado no selecciona por sí solo una instancia de curso de ALM. Consulte [6.11 Alumnos con más de una inscripción en un curso](#learners-with-more-than-one-enrollment-in-a-course).

### Conectar el proveedor de actividad externo

Proporcione al proveedor de actividad el punto final de LRS correcto, el mecanismo de autorización aprobado, la identidad del alumno registrado y el IRI de actividad del módulo. Un IRI de actividad es un identificador; no tiene por qué ser la misma URL que abre el curso de formación. No incluya tokens de portador en el IRI de actividad, cuerpo del documento, extensiones ni capturas de pantalla compartidas.

Para una simple prueba de módulo asignado, use la [carga de finalización](#complete-an-alm-xapi-module) después de reemplazar su buzón y el IRI de actividad. Lea la sentencia devuelta y confirme el resultado del módulo en ALM. Una operación HTTP correcta confirma el procesamiento de solicitudes, no que se hayan cumplido todos los requisitos del curso.

### Descargar el informe de xAPI

**Administrador:** Abra **Informes > Informes de Excel > Informe de actividad de xAPI**. Genere y descargue el informe utilizando los controles de informe disponibles; a continuación, compruebe el alumno, la actividad y el período de informe relevantes. El informe es independiente de la transcripción del alumno y de la respuesta de la GET de la instrucción raw.

**Administrador de integración:** Los flujos de trabajo del conector de FTP y Box pueden generar o programar un **informe de actividad de xAPI** para una integración descendente aprobada. Configure el destino y la programación a través del conector, no a través de un extremo no documentado en esta familia.

Los `result.response` opcionales, los metadatos descriptivos y las extensiones personalizadas siguen siendo útiles en las instrucciones recuperadas incluso cuando no se representan como columnas de transcripción dedicadas. No se comprometa a que cada clave personalizada se convierta en una interfaz de usuario o una columna de informe de ALM independientes.

Consulta [xAPI en Learning Manager](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/xapi) para obtener información sobre el flujo de trabajo de configuración de productos e informes.

## Autenticación, regiones y encabezados de solicitud

### Abra la referencia de la región de su cuenta

| Región Cuenta | Referencia de la API xAPI Swagger | Referencia de la API Swagger v2 para admitir la detección |
| --- | --- | --- |
| US | [Referencia de xAPI de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/xapi/) | [Referencia de la versión 2 de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) |
| UE | [Referencia de xAPI de la UE](https://learningmanagereu.adobe.com/docs/primeapi/xapi/) | [Referencia de la versión 2 de la Unión Europea](https://learningmanagereu.adobe.com/docs/primeapi/v2/) |
| APAC | [Referencia de APAC xAPI](https://learningmanagerapac.adobe.com/docs/primeapi/xapi/) | [Referencia de APAC v2](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) |
| Francia | [Referencia de xAPI de Francia](https://learningmanagerfr.adobe.com/docs/primeapi/xapi/) | [Referencia de Francia v2](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) |

Utilice el host ALM regional asignado a la cuenta para el inicio de sesión y la autorización de OAuth. Use el **host de solicitud LRS que muestra esa referencia regional de xAPI** para las operaciones de xAPI. El host de autorización de ALM y el host de solicitud de LRS pueden diferir. No anexe estas rutas de acceso xAPI a `/primeapi/v2` y no deduzca un nombre de host LRS de APAC o EU editando el nombre de host de EE. UU.

### Prueba en la referencia de la API Swagger

1. Abra la referencia de xAPI de la región de su cuenta. Si es necesario, use el selector de API para elegir **xAPI**.
2. En **Seleccionar rol**, elige **Alumno** o **Administrador** para la operación que estés probando.
3. Seleccione **Autorizar** y autorice la cuenta coincidente y el ámbito de xAPI. El selector cambia el contexto de función mostrado; no actualiza el token.
4. Expanda el conjunto y la operación previstos. Introduzca el encabezado exacto, los valores de consulta y el cuerpo de la solicitud requeridos por el extremo.
5. Seleccione **Probar!**. Compruebe la **URL de solicitud**, el **Curl** generado, el estado de respuesta, los encabezados de respuesta y el cuerpo de la respuesta. El Curl generado es útil para inspeccionar lo enviado; esta guía no requiere una solicitud de línea de comandos.
6. Elimine los tokens, la información personal y las direcciones URL protegidas antes de compartir cualquiera de estos detalles.

**Pruébalo! envía una solicitud real.** Utilice una cuenta de prueba para escribir instrucciones, actualizaciones de perfil y eliminaciones. Si no hay disponible un campo de consulta opcional en el formulario de prueba, utilice una herramienta de API HTTP con los parámetros que se indican aquí; no invente un cuerpo de solicitud JSON para una GET de solo consulta.

### Encabezados estándar

Para operaciones protegidas de xAPI:

```http
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Accept: application/json
```

Para las escrituras de JSON-body, también envíe:

```http
Content-Type: application/json
```

Utilice el tipo de medio exacto `application/json` para los ejemplos de perfil JSON y estado. La adición de un sufijo de conjunto de caracteres cambia el tratamiento de la combinación de documentos y puede provocar un error de tipo de medio incompatible. Para un documento de perfil o estado recuperado, use el `Content-Type` devuelto para elegir el analizador. Para las instrucciones solicitadas con `attachments=true`, controle una respuesta `multipart/mixed` en lugar de suponer que toda la respuesta es JSON.

Para las solicitudes de perfil con `If-Match` o `If-None-Match`, utilice un servidor de confianza o un cliente de API HTTP si el explorador bloquea la comprobación preliminar de origen cruzado. La política de origen cruzado LRS puede rechazar estos encabezados condicionales antes de que el extremo reciba la solicitud. No elimine una condición de simultaneidad necesaria para evitar esa restricción del navegador.

Se puede llamar a la operación Acerca de sin un token de función o un encabezado de versión de solicitud. Sólo informa de la capacidad de la versión; su éxito no verifica las concesiones requeridas para los puntos finales protegidos.

Enviar `X-Experience-API-Version` en cada solicitud protegida. La solicitud se enruta en función de si el encabezado está presente y su valor se comprueba posteriormente. Una solicitud autenticada que omite el encabezado se gestiona como una solicitud heredada: para las instrucciones, actividades y solicitudes de agentes, devuelve HTTP 400 sin cuerpo, por lo que es fácil confundir un encabezado que falta con un problema de token o parámetro.

### Privacidad y cambios seguros

- Utilizar la autorización individual del alumno para los flujos de trabajo de alumno registrados con sesión iniciada. No publique un token de alumno compartido como fuente de datos anónima.
- Mantenga la autorización administrativa en un servidor de confianza y aplique comprobaciones de permisos en su propia aplicación.
- Las declaraciones, respuestas, documentos de perfil, nombres, correos electrónicos y adjuntos pueden contener información personal o confidencial. Recopila solo los detalles aprobados.
- Utilice un nuevo UUID de instrucción para un evento genuinamente nuevo y reutilice su UUID original al comprobar o reintentar ese evento.
- No vuelva a intentar un evento de aprendizaje con un nuevo UUID después de agotarse el tiempo de espera: un segundo evento puede agregar duración o actualizar una calificación nuevamente.
- Utilice un UUID nuevo y distinto para cada documento independiente de estado, perfil de agente y perfil de actividad. Mantenga separados los UUID de estado entre las actividades y los registros, y aplique la asignación de documentos en su aplicación. No utilice valores de agente/actividad proporcionados por el llamador como único mecanismo de aislamiento para un UUID reutilizado.
- Mantén los tokens y la configuración confidencial de las aplicaciones alejados de las extensiones y documentos personalizados.

## Identificadores, cargas útiles, paginación y límites

### De dónde proviene cada identificador

| Entrada o filtro | Dónde obtenerlo. | Regla de uso y reemplazo |
| --- | --- | --- |
| `statementId` o instrucción `id` | La matriz UUID devuelta por el POST /statement; `statements[].id` de GET /statement; o un nuevo UUID generado por la aplicación para PUT. | Mantener el UUID devuelto. Para el PUT, un cuerpo opcional `id` debe coincidir con el UUID de la consulta. |
| `voidedStatementId` | El UUID de la instrucción original obtenido antes de la anulación o el `object.id` de la referencia de instrucción de anulación. | Este es el ID original anulado, no el ID de la nueva declaración de anulación. Las lecturas del alumno que utilizan este filtro están restringidas. |
| `agent`, `actor.mbox` | v2 GET /usuario para sí mismo o un administrador autorizado GET /usuarios/{id}; usar `data.attributes.email`. Los GET/agentes proporcionan información combinada de la persona. | Anteponga el correo electrónico registrado a `mailto:` y envíe el agente como JSON estringido para una consulta de `agent`. GET /agents no crea un alumno de ALM ni asigna un nuevo ID de usuario. |
| `activity`, `activityId`, Actividad `object.id` | El IRI del módulo de actividad de autor guardado; el recurso v2 relacionado correcto `attributes.location`; o el ID de actividad en una declaración/GET/respuesta de actividades existente. | Copie el IRI actual exactamente. `activity` es el nombre del filtro Instrucción; Los extremos de Actividad y Perfil de actividad usan `activityId`. |
| `verb`, `verb.id` | El vocabulario de xAPI elegido, como el IRI completado de ADL, o un `statements[].verb.id` existente. | No hay punto final de lista de verbos en estos siete conjuntos. Preservar el vocabulario IRI y su significado. |
| Agente/Actividad `profileId` | Un nuevo UUID generado por la aplicación al crear un documento; a continuación, GET el extremo de Profile relevante sin `profileId` para mostrar los UUID almacenados. | No hay un extremo de emisión de UUID de perfil. Mantenga los UUID independientes para documentos independientes y reutilice únicamente el UUID del documento que se va a actualizar. |
| `stateId` | Generar un nuevo UUID de aplicación para un documento de estado; GET /activities/state sin stateId muestra las listas que coinciden con los UUID almacenados. | No hay punto final de emisión de Id. de estado. Mantenga un UUID distinto y la asignación correcta de cuenta/agente/actividad/registro para cada documento independiente. |
| `registration`, `context.registration` | El UUID de registro asignado por el proveedor de actividad o `context.registration` de una instrucción recuperada anteriormente. | No hay ningún punto final de creación de registro en esta familia. Conserve un UUID para la experiencia que desee correlacionar. No sustituya un ID de inscripción de ALM. |
| ID del curso de ALM | v2 /learningObjects o una lectura autorizada de detalles del curso. | Sólo para instalación de soporte, por ejemplo `course:70001`. No es el IRI de actividad de xAPI. |
| ID de instancia de curso de ALM | La relación `instances` o la instancia incluida en la lectura del detalle del curso. | Seleccione la instancia deseada. Su ID público no es un UUID de registro. |
| ID de inscripción de ALM | Alumno: v2 GET/inscripciones. Administrador: v2 GET /users/{id}/enrollments. | Utilice el punto final de inscripción específico de la función adecuado. No divida un ID de inscripción compuesto para crear la identidad xAPI. |
| ID de módulo/recurso | La instancia del curso `loResources` y cada relación del módulo `resources` en la versión 2. | Utilícelo para localizar el módulo correcto y su IRI; no utilice ese ID compuesto como ID de objeto de xAPI. |
| ID de actividad de contexto y claves de extensión personalizadas | El vocabulario del proveedor de actividades aprobado, el contexto existente en una instrucción recuperada o un espacio de nombres que controla su organización. | Ningún punto final en estos conjuntos emite IRI de vocabulario personalizado. Una clave de extensión es un IRI, no un ID de objeto ALM. |
| Datos adjuntos `fileUrl`, `length`, `sha2` | El almacén de pruebas aprobado, la longitud exacta de bytes de archivo y el hash de esos bytes. | Ningún punto final genera metadatos de datos adjuntos válidos. Reemplace todos los valores juntos cuando cambie el archivo. |

[El tutorial de descubrimiento de la versión 2](#discover-the-module-iri-through-v2) muestra la exploración exacta de `data`, `attributes`, `relationships` y `included`. Las lecturas de soporte necesitan su propio ámbito de la versión 2.

### Valores de consulta y familias de cuerpos

xAPI utiliza instrucción raw y JSON de documento, no un sobre de la versión 2 `data.type.attributes`. Los ejemplos de GET y DELETE son **sólo consulta: ningún cuerpo**. POST /statement acepta un objeto Statement o una matriz. PUT /statement acepta un objeto Statement. El PUT/POST del perfil y el PUT/POST de estado aceptan el documento de la aplicación en sí, no un contenedor `content` obligatorio. Utilice un objeto JSON raíz para los ejemplos exactos de documentos JSON; se permiten matrices anidadas. No hay ninguna operación de PATCH en este ámbito de siete conjuntos.

Por ejemplo, el valor lógico de una consulta `agent` es:

```json
{
  "mbox": "mailto:xyzuser@example.com",
  "objectType": "Agent"
}
```

Codifica mediante URL el valor JSON completo una vez al colocarlo en una cadena de consulta. Mantenga los valores booleanos como `true`/`false` y los valores numéricos como números en JSON; no los cite. Utilice matrices donde la carga defina matrices, incluidas `attachments` y `contextActivities.parent`, `grouping`, `category` y `other`.

### Paginación y ordenación de instrucciones

| Parámetro o comportamiento | Regla |
| --- | --- |
| `limit` | El valor predeterminado efectivo es 5. Los valores que faltan, cero o negativos utilizan el valor predeterminado; envía un valor limitado positivo para una paginación predecible. No se ha establecido aquí un máximo positivo universal. |
| `offset` | El valor predeterminado es 0. Los valores no positivos comienzan en 0. Prefiera seguir la dirección URL `more` devuelta para volver a generar la siguiente consulta. |
| `ascending` | El valor predeterminado es `false`: tiempo almacenado descendente. `true` solicitudes de tiempo almacenado ascendente. |
| `since` | Selecciona instrucciones almacenadas estrictamente después de la marca de tiempo proporcionada. |
| `until` | Selecciona las instrucciones almacenadas en la marca de tiempo proporcionada o antes de ella. |
| `more` | Una URL de continuación que incluye parámetros basados en desplazamiento; puede estar ausente cuando no se proporciona la continuación. Una página completa puede ir seguida de una página vacía. |
| Tiempos de almacenamiento iguales | No se supone que existe un orden secundario estable para los registros con el mismo tiempo almacenado. |
| Cursor, ordenación, incluir | No agregue `page[cursor]`, `page[limit]`, `page[offset]`, `sort` o `include` a una GET de instrucción xAPI. No son la sintaxis de este parámetro de punto final. |

Una dirección URL `more` no es un punto de comprobación de sincronización duradero. Antes de reenviar la autorización, valide sus parámetros de host HTTPS, ruta pública y consulta con los puntos finales aprobados para la región de su cuenta. Una continuación puede utilizar un nombre de host LRS de Adobe diferente del de la referencia de API. Si ese nombre de host no se ha aprobado para su integración, mantenga el extremo LRS HTTPS conocido y aplique la consulta de paginación validada a la misma ruta de acceso `https://captivateprimelrs.adobe.com/api/xapi/statements`; no envíe un token a un origen no verificado. Conserva todos los filtros devueltos y el desplazamiento actualizado.

Para la extracción incremental, utilice una ventana de tiempo almacenado limitada aprobada, conserve los UUID de extractos para la desduplicación, siga cada continuación validada y dé cuenta de la visibilidad tardía y los registros de igual tiempo. No utilice el evento de aprendizaje `timestamp` como si fuera el filtro de tiempo almacenado LRS.

Las listas de ID de estado y perfil no tienen parámetros de tamaño de página, desplazamiento, cursor u orden expuestos. Su `since` opcional filtra la hora de actualización del documento. La selección de la lista de estados también utiliza el agente, la actividad y el registro opcional; omitir el registro puede incluir documentos coincidentes entre registros. Los agentes y lecturas de detalle de actividad no son colecciones paginadas.

### Tamaño de carga útil y seguridad de lotes

No se ha establecido aquí el número de lotes de instrucciones universales, el byte de instrucciones o el máximo de bytes de perfiles. Mantenga los lotes pequeños y las cargas enfocadas, luego siga las instrucciones de la cuenta y devuelva los errores. Las escrituras del perfil de actividad pueden rechazar un cuerpo de gran tamaño con `403`; no asuma el mismo umbral numérico para cada cuenta o para los perfiles de agente.

No envíe un lote mixto de instrucciones nuevas e ID de instrucciones almacenadas previamente suponiendo que se procesarán todos los elementos. Un identificador comparable existente puede devolver `204` sin la matriz new-ID normal. Verifique los ID deseados después de un reintento o una respuesta inusual. Una matriz de POST vacía puede devolver `200` con `[]`, lo que no es prueba de que se haya producido un evento de finalización.

### Reglas de combinación de perfiles y concurrencia

| Operación | Comportamiento |
| --- | --- |
| PUT de perfil, nuevo UUID | Proporcione `If-None-Match: *` para uso de solo creación. Se produce un error en un PUT incondicional de documentos nuevos. |
| PUT de perfil, UUID existente | Lea el documento y reutilice su ETag entrecomillada exacta en `If-Match`. Una actualización incondicional entra en conflicto; una etiqueta obsoleta no cumple la condición previa. |
| PUT o POST de perfil, exacto `application/json` | Teclas JSON de nivel superior de combinación superficial. Los nuevos valores sobrescriben las mismas claves; las claves de nivel superior ausentes permanecen. Los objetos y matrices anidados se reemplazan en su clave de nivel superior, no se combinan recursivamente. |
| PUT o POST de perfil, otro tipo de contenido | Reemplazo de contenido sin procesar en lugar de la regla de combinación JSON. El cambio entre contenido JSON y contenido que no sea JSON puede dar errores. |
| POST de perfil | No exige `If-Match` o `If-None-Match` proporcionados. Prefiere PUT para las actualizaciones protegidas. |
| DELETE de perfil | No exige esos encabezados condicionales. Confirme el documento deseado antes de eliminarlo. |
| GET de perfil, falta UUID | Una respuesta correcta no puede tener cuerpo del documento. No trate un `200` vacío como un documento JSON rellenado. |

La semántica de actualización de estados está separada de la semántica de perfiles: El PUT crea un nuevo UUID de estado y entra en conflicto si ya existe; POST lo crea o lo actualiza. No aplique las condiciones de actualización de Profile ETag a State. Vea [State](#state) para su ámbito de combinación y eliminación de JSON.

## Carga útil de finalización y referencia de campo JSON

### Completar un módulo ALM xAPI

**Método y ruta:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements` en la base de LRS de la cuenta. **Cuerpo:** una instrucción JSON sin procesar. **Permiso:** `learner:xapi` para el alumno autenticado o `admin:xapi` para un flujo de trabajo de alumno con la misma cuenta autorizado.

**Requisitos previos:** un alumno registrado, una inscripción elegible en la instancia del curso prevista y un módulo de actividad de xAPI publicado cuya IRI guardada es exactamente igual a `object.id`. Reemplace `xyzuser@example.com` por ese correo electrónico de alumno registrado y sustituya el IRI de actividad de ejemplo por el IRI del módulo guardado. No se garantiza que estos valores de ejemplo existan en su cuenta.

**JSON listo para pegar:**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

La sentencia registra una actividad finalizada y correcta con los valores de puntuación suministrados. `result.completion` y `result.success` expresan hechos diferentes: hecho y aprobado. Una puntuación por sí sola no es una instrucción de finalización.

**Confirmar el resultado:**
1. Compruebe la respuesta del POST y conserve el UUID de extracto devuelto. Una respuesta normal de nueva instrucción es una matriz de UUID JSON.
2. Lea ese UUID con GET /statement?statementId={returned-uuid}; compruebe el actor, el IRI de actividad, el resultado, la marca de tiempo y el tiempo almacenado.
3. Confirme el resultado del módulo de destino y la instancia del curso en el flujo de trabajo de alumno/curso. Otros módulos necesarios pueden mantener el curso incompleto.
4. Pida al administrador que genere el informe de actividad de xAPI durante el período adecuado e inspeccione la experiencia grabada.

### Cada tecla de la muestra de finalización

| Ruta JSON | Tipo | Valor y propósito de la muestra |
| --- | --- | --- |
| `verb` | objeto | Contiene la acción. |
| `verb.id` | cadena IRI | ADL completado identifica la acción de finalización; no lo reemplace por texto para mostrar. |
| `actor` | objeto | Identifica a la persona cuya experiencia se registra. |
| `actor.mbox` | cadena | `mailto:xyzuser@example.com`; correo electrónico ALM registrado, con el prefijo mailto. |
| `actor.objectType` | cadena | `Agent`; la representación de persona utilizada para la finalización de este módulo. |
| `object` | objeto | La actividad de aprendizaje finalizada. |
| `object.id` | cadena IRI | El IRI de actividad del módulo xAPI guardado, no un ID de curso, de recurso ni de inscripción. |
| `object.objectType` | cadena | `Activity`; lo distingue de un objeto Agent, StatementRef o SubStatement. |
| `result` | objeto | Resultado medido asociado con esta actividad. |
| `result.score` | objeto | Valores de puntuación suministrados; no marca por sí mismo la finalización. |
| `result.score.max` | Días | 100 es el límite superior de la escala de puntuación RAW. |
| `result.score.min` | Días | 30 es el límite inferior de la escala de puntuación bruta. No es un umbral de paso. |
| `result.score.raw` | Días | 70 es el resultado bruto obtenido. Cuando se suministran límites, deben estar dentro de ellos. |
| `result.score.scaled` | Días | 0,77 es una puntuación normalizada suministrada por separado. El intervalo permitido es de -1 a 1; para la puntuación porcentual ordinaria representa el 77%. ALM no se deriva de los tres valores de puntuación RAW de esta solicitud. |
| `result.success` | booleano | `true` indica que el alumno ha superado o alcanzado la condición de éxito deseada. |
| `result.completion` | booleano | `true` indica que la actividad se ha completado. |

**Coherencia de puntuación:** Este ejemplo conserva una puntuación bruta de 70 y una puntuación graduada de 0,77. Envíelos juntos solo si representan con precisión la política de puntuación de su plataforma externa. Si su intención es simplemente el 70 %, elija el valor escalado correspondiente de 0,70. La API no reinterpreta `min: 30` como una marca de aprobado ni calcula una puntuación graduada para usted.

### Añadir información descriptiva, contexto y resultados personalizados

En el ejemplo siguiente se conservan los mismos valores de finalización y puntuación y se agregan propiedades opcionales. Es un ejemplo independiente del mismo diseño de carga útil, no un segundo evento para publicar inmediatamente después del primero. Reemplace su UUID y las marcas de hora por los valores del evento real y use solo los campos opcionales relevantes para su integración. Deje `stored` administrado por el servidor y normalmente `authority` fuera de la solicitud.

**Método y ruta:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`. **Requisitos previos de módulos y permisos:** iguales que en la sección 6.1. Las IRI de extensión `example.com` personalizadas ilustran un esquema de aplicación; sustitúyalos por tu vocabulario aprobado. Los IRI de actividad de contexto describen la experiencia y no crean ni inscriben un curso de ALM.

**JSON expandido y listo para pegar:**

```json
{
  "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed",
    "display": {
      "en-US": "completed"
    }
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent",
    "name": "Jordan Learner"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity",
    "definition": {
      "name": {
        "en-US": "Safe equipment operation"
      },
      "description": {
        "en-US": "Complete the external equipment safety module."
      },
      "type": "http://adlnet.gov/expapi/activities/lesson",
      "moreInfo": "https://example.com/module-guides/safe-operation",
      "extensions": {
        "https://example.com/xapi/extensions/module-category": "safety",
        "https://example.com/xapi/extensions/content-version": "2.0"
      }
    }
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true,
    "duration": "PT12M30S",
    "extensions": {
      "https://example.com/xapi/extensions/attempt-number": 1,
      "https://example.com/xapi/extensions/competency-breakdown": {
        "procedure": 0.8,
        "judgement": 0.7
      },
      "https://example.com/xapi/extensions/feedback": "All required safety steps completed."
    }
  },
  "context": {
    "registration": "6a170993-6b78-4c77-9399-1f1a62a478ca",
    "platform": "External learning platform",
    "language": "en-US",
    "revision": "2.0",
    "contextActivities": {
      "parent": [
        {
          "id": "https://example.com/xapi/courses/equipment-safety",
          "objectType": "Activity"
        }
      ],
      "grouping": [
        {
          "id": "https://example.com/xapi/programs/onboarding",
          "objectType": "Activity"
        }
      ],
      "category": [
        {
          "id": "https://example.com/xapi/profiles/safety-training",
          "objectType": "Activity"
        }
      ],
      "other": [
        {
          "id": "https://example.com/xapi/campaigns/new-starter-training",
          "objectType": "Activity"
        }
      ]
    },
    "extensions": {
      "https://example.com/xapi/extensions/delivery-mode": "external-platform",
      "https://example.com/xapi/extensions/tags": [
        "onboarding",
        "safety"
      ]
    }
  },
  "timestamp": "2026-01-15T10:30:00.000Z",
  "version": "1.0.3"
}
```

**Confirmar:** conserve el UUID y lea la instrucción exacta con ese ID. Compruebe los metadatos añadidos y el resultado del módulo deseado por separado. Las extensiones personalizadas no añaden automáticamente columnas de IU de ALM ni crean nuevas reglas de gradación.

### Propiedades de nivel superior opcionales

| Propiedad | Tipo | Propósito y uso de ALM |
| --- | --- | --- |
| `id` | cadena UUID | Identidad de instrucción asignada por el cliente para seguimiento y reintentos. El POST puede asignarla cuando se omite. El PUT utiliza un UUID de consulta obligatorio. |
| `timestamp` | Cadena de fecha y hora ISO | Cuando ocurrió la experiencia. Utilice un valor UTC con milisegundos, por ejemplo `2026-01-15T10:30:00.000Z`. Si se omite, se proporciona la hora actual. Utilice la hora del evento, no una fecha de inscripción fabricada. |
| `stored` | Cadena de fecha y hora ISO en respuestas | Cuando el LRS almacenó el registro. Para una escritura pública, ALM proporciona este valor; no trate de antedatarlo. |
| `version` | cadena | versión de la instrucción xAPI; usar `1.0.3`. Si se omite, ALM proporciona su versión de xAPI. |
| `authority` | Agente o grupo | Atribución de envío. Normalmente, omítalo y permite que ALM rellene la información autenticada del remitente/aplicación. No es una forma de suplantar a un alumno o conceder autorización. |
| `attachments` | matriz de metadatos de datos adjuntos | Pruebas vinculadas a una declaración. Consulte la tabla de campos adjuntos; una referencia de archivo no es una insignia o un certificado emitido por ALM. |
| `result` | objeto | Opcional para registros de aprendizaje generales. Incluya el resultado adecuado para un flujo de trabajo de resultados del módulo de ALM. Las propiedades de finalización, éxito y puntuación omitidas no se convierten en false o cero simplemente porque existe el valor DTO de instrucción. |
| `context` | objeto | Información opcional que conecta este evento con la experiencia más amplia. |
| Propiedades arbitrarias de nivel superior | no es una ubicación de extensión compatible | No agregue una propiedad de nivel superior personalizada `attributes`, `extensions`, `voided` o no relacionada. Coloque los datos personalizados en las ubicaciones de extensión definidas. |

### Propiedades de agente, verbo y actividad

| Propiedad | Tipo | Propósito y límites |
| --- | --- | --- |
| `actor.name` | cadena | Nombre legible por los seres humanos opcional. No identifica ni cambia el nombre de un usuario de ALM. |
| `actor.mbox` | cadena | Identidad de buzón registrado para la instrucción de alumno de ALM. Utilice una identidad admitida, no identificadores de la competencia. |
| `actor.objectType` | cadena | Use `Agent` en los ejemplos de finalización. Un grupo no sustituye a una finalización de alumno asignada. |
| `verb.id` | cadena IRI | Identidad de vocabulario estable de la acción. |
| `verb.display` | mapa de idiomas | Texto de acción adaptado opcional, por ejemplo `{"en-US":"completed"}`. |
| `object.id` | cadena IRI | Identidad de actividad estable. Copie el IRI del módulo ALM guardado al actualizar ese módulo. |
| `object.objectType` | cadena | `Activity` para el ejemplo de finalización. Cuando se omite para un objeto con forma de actividad, se utiliza el formulario de actividad. |
| `object.definition` | objeto | Datos descriptivos/de interacción opcionales sobre esa actividad lógica. |
| `object.definition.name` | mapa de idiomas | Título de actividad localizada. No cambia el nombre del curso de ALM. |
| `object.definition.description` | mapa de idiomas | Descripción de la actividad localizada. |
| `object.definition.type` | cadena IRI | Tipo de actividad de vocabulario, como lección, evaluación o cmi.interacción; no es un parámetro de tipo de curso de ALM. |
| `object.definition.moreInfo` | cadena de URL | Ubicación de información legible por los seres humanos, independiente del identificador de actividad. |
| `object.definition.extensions` | Objeto JSON con clave IRI | Metadatos de definición de actividad personalizada. |
| `object.definition.interactionType` | cadena | Categoría de interacción para registros de preguntas e interacciones. Utilice los valores de interacción compatibles coincidentes que se describen a continuación. |
| `object.definition.correctResponsesPattern` | conjunto de cadenas | Patrones de respuesta para una interacción. Incluir un tipo de interacción al proporcionar patrones de respuesta correctos. |
| `object.definition.choices` | conjunto de componentes | Opciones de elección para una interacción de elección o secuencia. |
| `object.definition.scale` | conjunto de componentes | Opciones de escala para una interacción likert. |
| `object.definition.source` | conjunto de componentes | Componentes de origen para interacciones coincidentes. |
| `object.definition.target` | conjunto de componentes | Componentes de destino para interacciones coincidentes. |
| `object.definition.steps` | conjunto de componentes | Pasos para las interacciones de rendimiento. |
| Componente `id` | cadena | Un identificador de opción/escala/paso local definido por el proveedor de actividad. No es un UUID de declaración ni un ID de usuario de ALM. |
| Componente `description` | mapa de idiomas | Descripción localizada de ese componente de interacción. |
| Clave de mapa de idioma, como `en-US` | etiqueta de idioma | Identificador de idiomas. Cada valor es una cadena; un mapa de idioma no es un valor de texto sin formato. |

Para instrucciones de alumno de ALM y operaciones de perfil de agente, utilice la identidad `mbox` registrada. Solo se admite `mbox` para el actor: una identidad `account`, `openid` o `mbox_sha1sum` copiada de un ejemplo general de xAPI se rechaza con HTTP 400 y un cuerpo vacío. El buzón debe pertenecer a un usuario activo de la misma cuenta y un token de alumno debe utilizar el propio buzón del alumno. Una autoridad rellenada por servidor o un modelo de persona pueden tener una forma de identidad diferente.

Los valores de interacción utilizados para las definiciones de interacción de xAPI incluyen `true-false`, `choice`, `fill-in`, `long-fill-in`, `matching`, `performance`, `sequencing`, `likert`, `numeric` y `other`. Mantenga la codificación de respuestas y las matrices de componentes coherentes con la interacción seleccionada. Un registro de nivel de pregunta no completa por sí mismo el módulo ALM cuyo IRI identifica toda la formación.

### Propiedades de los resultados y efectos de aprendizaje

| Propiedad | Tipo | Propósito y comportamiento |
| --- | --- | --- |
| `result.completion` | booleano | Estado de finalización de la actividad o el módulo asignados. No lo infiera de una partitura. |
| `result.success` | booleano | Estado correcto/aprobado, independiente de la finalización. |
| `result.score.scaled` | Días | Puntuación normalizada; debe estar entre -1 y 1. Proporcione una fracción no negativa para un resultado porcentual ordinario. |
| `result.score.raw` | Días | Puntuación obtenida en la escala de proveedores. |
| `result.score.min` | Días | Límite inferior de la escala sin procesar, no umbral de aprobado. |
| `result.score.max` | Días | Límite superior de escala sin procesar. Mantener el máximo en o por encima del mínimo y crudo dentro de los límites suministrados. |
| `result.response` | cadena | Respuesta del alumno o respuesta específica de la actividad. Esto enriquece el registro; no es un punto final de configuración de preguntas de prueba de ALM automático. |
| `result.duration` | Cadena de duración ISO | Tiempo transcurrido, por ejemplo `PT12M30S` durante 12 minutos y 30 segundos. Para un resultado de módulo asignado, la duración se puede añadir al tiempo de aprendizaje acumulado. |
| `result.extensions` | Objeto JSON con clave IRI | Datos de resultados personalizados Una extensión de gradación reconocida por ALM puede tener un efecto diferente al de su propia extensión descriptiva. |

Utilice las horas/minutos/segundos transcurridos para el tiempo de aprendizaje del módulo en lugar de meses o años del calendario. No utilice una puntuación para codificar el progreso, no envíe una duración como un número no cualificado y no reproduzca un evento con un nuevo UUID solo para comprobar la finalización.

ALM resuelve el alumno, el curso, el módulo y la instancia del curso antes de aplicar el resultado del módulo. Un resultado coincidente puede marcar el aprendizaje iniciado, actualizar los valores de finalización/éxito/puntuación proporcionados, añadir duración y activar las comprobaciones de finalización. Todavía puede haber otros requisitos del curso. No prometa que un resultado almacenado es equivalente a un curso completado.

**Qué decide el progreso del módulo.** El `verb` de la instrucción no se usa para actualizar el progreso del módulo. Cualquier instrucción cuyo `object.id` coincida con el IRI de actividad de un módulo y que incluya `result` puede actualizar ese módulo para el alumno resuelto y la instancia del curso:

- `result.completion: true` marca el módulo como completado y registra la instrucción `timestamp` como la fecha de finalización. Una instrucción posterior con `result.completion: false` reemplaza el estado de finalización almacenado, por lo que no envíe `completion: false` para un módulo que el alumno ya ha completado a menos que pretenda ese cambio.
- `result.success` y los valores `result.score` reemplazan los valores almacenados en instrucciones anteriores. `result.duration` se agrega al tiempo acumulado.
- La primera instrucción con `result` para un módulo que no se ha iniciado registra la instrucción `timestamp` como fecha de inicio.

**Cómo se elige la instancia del curso.** Al enviarlo, ALM utiliza la extensión `courseInstanceId` en `object.definition.extensions` (un IRI que termina en `/object/extensions/courseInstanceId`; pregunte al soporte de ALM por el IRI exacto para su entorno). De lo contrario, ALM utiliza la única inscripción del alumno en el curso. Si el alumno no tiene ninguna inscripción o tiene más de una, ALM no puede elegir una instancia. La solicitud sigue teniendo éxito con una respuesta normal y la instrucción se almacena, pero el resultado del módulo es **no** actualizado. Cuando un alumno tenga más de una inscripción en un curso, incluida una inscripción adicional creada a través de varias inscripciones, envíe siempre la extensión `courseInstanceId`. Consulte [6.11 Alumnos con más de una inscripción en un curso](#learners-with-more-than-one-enrollment-in-a-course).

### Propiedades de contexto

| Propiedad | Tipo | Propósito y límites |
| --- | --- | --- |
| `context.registration` | cadena UUID | Correlaciona las declaraciones relacionadas de una experiencia o intento. No es un ID de inscripción de ALM ni un conmutador de instancia automático. |
| `context.instructor` | Agente o grupo | El contexto del instructor. La validación del actor también se aplica a esta identidad: un administrador puede utilizar un agente de la misma cuenta que cumpla los requisitos; un alumno no debe utilizar este campo para enviar una identidad de agente no autorizada. |
| `context.team` | Grupo | El contexto del equipo; los miembros seguirán sujetos a comprobaciones de identidad y permisos admitidas. No incluya identidades de grupo en el ejemplo de finalización de alumno de línea base sin probar el flujo de trabajo previsto. |
| `context.contextActivities` | objeto | Asociaciones de actividad que utilizan las cuatro matrices siguientes. |
| `context.contextActivities.parent` | conjunto de actividades | Un curso que contiene directamente la actividad, como el curso externo que contiene esta lección. |
| `context.contextActivities.grouping` | conjunto de actividades | Asociaciones más amplias, como un programa o un grupo de aprendizaje organizativo. |
| `context.contextActivities.category` | conjunto de actividades | Un vocabulario de categoría/perfil que describe la convención de declaración; no es un documento de perfil de usuario de ALM. |
| `context.contextActivities.other` | conjunto de actividades | Asociaciones de Actividad adicionales no representadas por las categorías anteriores. |
| Actividad de contexto `id` y `objectType` | Cadena IRI y cadena | Los mismos campos de identidad de actividad utilizados en `object`; estos ejemplos usan `objectType: Activity`. |
| `context.revision` | cadena | Revisión del contenido experimentado. No cambia la versión de un módulo ALM. |
| `context.platform` | cadena | Plataforma en la que se produjo la experiencia. |
| `context.language` | cadena de etiqueta de idioma | El idioma de la experiencia, por ejemplo `en-US`. No cambia la preferencia de la IU del alumno. |
| `context.statement` | Objeto StatementRef | Referencia a otra declaración conexa; usar su UUID real y `objectType: StatementRef`. |
| `context.extensions` | Objeto JSON con clave IRI | Las circunstancias personalizadas de esta experiencia. |

Si se incluye `revision` o `platform`, el objeto de instrucción debe ser Activity. No los agregue a un objeto Agent, Group, StatementRef o SubStatement que espere el mismo comportamiento.

### Extensiones: elegir la ubicación correcta y las teclas estables

| Ubicación | Utilícelo para | Ejemplos de la carga ampliada |
| --- | --- | --- |
| `object.definition.extensions` | Propiedades de la actividad/contenido lógico. | `.../module-category` = `safety`; `.../content-version` = `2.0`. |
| `context.extensions` | Circunstancias de esta experiencia específica. | `.../delivery-mode` = `external-platform`; `.../tags` = la matriz de cadenas de seguridad/incorporación. |
| `result.extensions` | Resultados medidos o comentarios. | `.../attempt-number` = 1; `.../competency-breakdown` = el objeto numérico; `.../feedback` = la cadena de comentarios. |

Cada clave de extensión debe ser un IRI completo. Prefiera un vocabulario existente o un espacio de nombres que su organización posea o tenga permiso para usar. Mantenga el mismo significado y la misma forma del valor JSON para cada clave entre las instrucciones. Los valores pueden ser cadenas, números, valores booleanos, matrices u objetos; ALM no requiere que todos los valores de extensión sean una cadena.

Las claves `procedure` y `judgement` dentro del valor de desglose por competencias son nombres de métrica definidos por la aplicación, cada uno con un valor numérico. No son ID de aptitudes de ALM y no otorgan una aptitud de ALM. El valor `tags` es una matriz de cadenas, no una cadena separada por comas. Ninguna de estas claves personalizadas de ejemplo proporciona un token, cambia una función, crea una inscripción o anula la directiva del curso.

ALM puede reconocer las extensiones de resultados designadas para el progreso del módulo y los comentarios. Sus IRI exactos deben ser los identificadores ALM configurados y aprobados para su entorno. No adivine esas IRI de un nombre de host ni trate una clave personalizada arbitraria que termine en `progress` o `comment` como una instrucción de gradación de ALM. Las claves `example.com` anteriores son datos personalizados descriptivos.

Para confirmar una extensión añadida, lea la sentencia almacenada exacta y compruebe su ubicación, clave IRI, tipo de valor y valor. No suponga que una clave personalizada es un filtro de instrucciones admitido o una columna de informe dedicada.

### Objetos de instrucciones polimórficas y atribución

| `object.objectType` | Campos de clave | Significado y precaución de ALM |
| --- | --- | --- |
| `Activity` | `id`, opcional `definition` | El formulario de finalización del módulo asignado. |
| `Agent` | `mbox`, opcional `name` | Una experiencia sobre una persona. Todavía se aplican las comprobaciones de identidad de agente admitidas; no es el formulario de actividad que se utiliza para completar módulos. |
| `Group` | Identidad de grupo y miembros | Un modelo xAPI general. No la sustituya por una finalización de alumno de ALM individual ni asuma una compatibilidad de flujo de trabajo de grupo no restringida. |
| `StatementRef` | UUID DE `id` | Referencia a una instrucción almacenada, incluido el destino de una instrucción de anulación. |
| `SubStatement` | `actor`, `verb`, `object`, resultado/contexto/marca de tiempo opcional | Una instrucción incrustada. No puede contener otra SubStatement como su objeto y no tiene un UUID de LRS independiente. |

Una respuesta `authority` puede ser un agente o un grupo que represente la aplicación y el remitente autenticado. Para un grupo, `member` es una matriz; un miembro puede incluir una aplicación `account` con `homePage` y `name`. Se trata de valores de atribución, no de credenciales o ID de cuenta de ALM recién emitidos. Lea el tipo de objeto antes de asumir que cada autoridad es un agente de solo correo electrónico.

### Propiedades de datos adjuntos

| Propiedad | Tipo | Finalidad y requisitos |
| --- | --- | --- |
| `attachments` | matriz | Uno o varios objetos de metadatos, no los bytes de archivo binario. |
| `attachments[].usageType` | cadena IRI | Por qué el archivo adjunto acompaña a la declaración. Requerido. |
| `attachments[].display` | mapa de idiomas | Nombre de archivo adjunto legible por humanos. Requerido. |
| `attachments[].description` | mapa de idiomas | Descripción más completa opcional. |
| `attachments[].contentType` | cadena MIME | El tipo de medio de archivo real. Requerido. |
| `attachments[].length` | entero | Longitud real de bytes distinta de cero. Obligatorio para estos ejemplos/flujos de trabajo. |
| `attachments[].sha2` | cadena hash | Hash de los bytes de datos adjuntos reales. Obligatorio; nunca inventes un hash ficticio para una carga real. |
| `attachments[].fileUrl` | cadena de URL | Ubicación aprobada para recuperar el archivo cuando no se proporciona como contenido de varias partes. |
| Multipart `X-Experience-API-Hash` | valor de encabezado | Hace coincidir una parte de datos adjuntos suministrada con su hash de metadatos. |

Las muestras de finalización omiten intencionalmente los archivos adjuntos para que no dependan de un archivo no disponible, hash falso o URL de prueba de ejemplo. Si añade un archivo adjunto, proporcione sus metadatos reales requeridos y el contenido del archivo en la solicitud de varias partes admitida o la referencia de archivo adecuada. El control de adjuntos de varias partes de ALM no es una interfaz binaria de lotes de varias instrucciones general. Utilice una única sentencia para una carga de varias partes y compruebe los bytes y el hash cargados durante la recuperación.

Conserve los metadatos de datos adjuntos, el hash, la longitud de byte y la dirección URL del archivo originales en el diario de integración. Las respuestas de GET de instrucciones ALM pueden omitir la matriz de metadatos `attachments`, incluida la parte JSON de una respuesta de varias partes `attachments=true`. El contenido cargado todavía se puede devolver en partes múltiples independientes con encabezados de contenido y un hash coincidente. Una referencia `fileUrl` por sí sola no significa que ALM descargue o refleje ese archivo; no se espera una parte adicional del contenido del fichero únicamente porque se haya aceptado la referencia.

Para obtener más información sobre el diseño de campos, vea [Instrucciones 101](https://xapi.com/statements-101/), [Resultado](https://xapi.com/blog/deep-dive-result/), [Contexto](https://xapi.com/blog/deep-dive-context/), [Extensiones](https://xapi.com/blog/deep-dive-extensions/) y [Archivos adjuntos](https://xapi.com/blog/deep-dive-attachments/).

### Alumnos con más de una inscripción en un curso

Un alumno puede realizar más de una inscripción en el mismo curso: una inscripción primaria y, cuando el curso permite varias inscripciones, inscripciones adicionales en otras instancias. La sección inscripción múltiple de la Guía del desarrollador de objetos de aprendizaje describe cómo se crean esas inscripciones. ALM aplica un resultado de módulo a una instancia de curso, por lo que una instrucción para dicho alumno debe identificar la instancia deseada.

**Cómo ALM elige la instancia.** Para una instrucción de un proveedor de actividad externo, ALM resuelve la instancia en este orden:

1. **Extensión `courseInstanceId`.** Si `object.definition.extensions` contiene la extensión `courseInstanceId`, ALM utiliza su valor como instancia. El valor es el identificador de instancia numérico, por ejemplo `81401`, no el identificador público `course:70001_81401`.
2. **Inscripciones del alumno en el curso.** Sin la extensión, ALM examina todas las inscripciones de alumnos en el curso: la inscripción primaria y todas las inscripciones adicionales, en cualquier estado, incluidas las inscripciones completadas. Utiliza la instancia solo cuando hay exactamente una inscripción.
3. **Un IRI de módulo específico de instancia.** Si el IRI de actividad del módulo pertenece a una instancia de curso específica en lugar del módulo en su conjunto, ALM puede tomar la instancia del IRI cuando los dos primeros pasos no ofrecen ninguna instancia. Pregunte al autor o al administrador si el módulo IRI es específico de la instancia; no confíe en este paso.
4. **No hay instancia.** Si ninguno de los pasos proporciona una instancia, ALM no actualiza el resultado del módulo. La solicitud sigue devolviendo una respuesta de éxito y la instrucción se almacena.

`context.registration` no participa en esta elección.

| Las inscripciones del alumno en el curso. | Extensión `courseInstanceId` | Resultado del módulo |
| --- | --- | --- |
| Exactamente una inscripción | No enviado | Aplicado a la instancia de esa inscripción |
| Una inscripción primaria y una o más inscripciones adicionales | No enviado | No se aplica, a menos que el módulo IRI sea específico de la instancia |
| Cualquier número | Enviado | Se aplica a la instancia de la extensión. Enviar una instancia en la que esté inscrito el alumno |
| Ninguno | No enviado | No se aplica. El alumno debe estar inscrito |

**Qué enviar.**

- Envíe la extensión `courseInstanceId` en cada instrucción de finalización o progreso de un curso que permita varias inscripciones, incluso cuando el alumno solo tenga una inscripción actualmente. Al agregar una inscripción adicional más adelante se cambia la forma en que se resuelven las instrucciones sin la extensión: detienen la actualización del módulo.
- Utilice el ID numérico de la instancia en la que se inscribe el alumno. Léalo de `data.relationships.loInstance.data.id` de la inscripción prevista (por ejemplo, `course:70001_81401`) y mantenga el número después del guión bajo. La lista de alumnos devuelve inscripciones adicionales solo con `includeMultiInstanceEnrollments=true`. También puede leer los ID de instancia en los detalles del curso con `include=instances`, como se muestra en [Descubrir el módulo IRI hasta la versión 2](#discover-the-module-iri-through-v2).
- Pregunte al soporte de ALM por la extensión exacta de IRI para su entorno. Termina en `/object/extensions/courseInstanceId`.

**Ejemplo.** La extensión se encuentra en la definición de actividad de `object`. Reemplace la base de extensión con el IRI exacto del soporte de ALM y reemplace el buzón, el IRI de actividad y el ID de instancia con valores de su cuenta.

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity",
    "definition": {
      "extensions": {
        "https://REPLACE-WITH-BASE-FROM-ALM-SUPPORT/object/extensions/courseInstanceId": 81401
      }
    }
  },
  "result": {
    "success": true,
    "completion": true
  }
}
```

**Confirmar el resultado.**

1. Lea el UUID de instrucción devuelto con `GET /statements?statementId={returned-uuid}`.
2. Lea la inscripción de la instancia deseada con su propio identificador de inscripción, con `include=loResourceGrades.loResource`, y confirme el resultado del módulo en ese caso. Compruebe que no se han modificado las otras inscripciones del alumno en el curso.
3. Si el módulo no ha cambiado y la respuesta ha sido satisfactoria, examine primero el número de inscripciones y el valor de la extensión. Un resultado de módulo omitido no se notifica como un error.

## Declaración

Usa las instrucciones para registrar, recuperar e invalidar experiencias de aprendizaje. Un evento de módulo completado pertenece a este conjunto. registros de almacén de POST y PUT; tampoco es una edición de estilo PATCH de una instrucción existente.

### Extremo 1: POST /statement

**Propósito:** almacena una instrucción de aprendizaje o una pequeña matriz de instrucciones. El cuerpo de finalización de un objeto es útil cuando una plataforma externa finaliza un módulo xAPI de ALM.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; todos los agentes de alumnos relevantes deben pasar la validación de identidad del llamador. |
| Administrador | `admin:xapi`; agentes de cuentas registradas elegibles. |
| Cuerpo de la solicitud | Instrucción o matriz JSON sin formato; necesario. |
| Paginación | Ninguno para la escritura; La respuesta suele ser una matriz de UUID de instrucciones. |
| Ordenación | No aplicable a la escritura. |
| Incluir | No se admite para ninguno de los roles; Solo respuesta de xAPI/documento sin formato. |
| Manejo de tarifas | No se ha establecido aquí una tasa numérica fija; use volúmenes delimitados y siga [instrucciones de limitación](#server-errors-and-throttling). |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `X-Experience-API-Version` | Sí | Enviar `1.0.3`. |
| `Content-Type` | Sí para este ejemplo | Enviar `application/json`. |
| `Authorization` | Sí | Coincidencia con la concesión de portador de xAPI. |
| Cuerpo JSON | Sí | La instrucción en sí o una matriz; no hay sobre `data` o `attributes`. |
| Instrucción `id` | No para el POST | UUID nuevo para un nuevo evento; conserve el mismo UUID para reintentar/verificar. |

**Requisitos previos y reemplazos:** tras la [configuración del módulo](#set-up-an-xapi-module-and-test-course). Reemplace el buzón por el alumno registrado autorizado y el IRI de actividad por el IRI del módulo xAPI guardado. Las llamadas al contexto del alumno no pueden atribuir el evento a otro alumno. Un IRI coincidente no crea una inscripción.

**Solicitud HTTP:**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/statements
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Accept: application/json
```

**JSON listo para pegar:**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

Todas las claves se explican en [la tabla de campos de finalización](#every-key-in-the-completion-sample). Para los valores opcionales de nombre, definiciones adaptadas, duración, contexto y extensión personalizada, utilice la [carga ampliada](#add-descriptive-information-context-and-custom-results) que se explica por separado. No publique ambos ejemplos como dos registros del mismo evento.

**Respuesta típica de nuevo evento:** `200 OK`, con una matriz UUID:

```json
[
  "2b5581fa-413c-4f11-8ad8-fa604c408d16"
]
```

El UUID es la nueva identidad de instrucción. No es un ID de usuario, actividad o inscripción. Para una solicitud de matriz, conserve los identificadores devueltos y confirme los registros deseados en lugar de depender únicamente de la longitud de la matriz después de un reintento poco habitual.

**Cuerpo de lote pequeño:** la matriz siguiente muestra la forma JSON para un evento. Añade solo eventos auténticamente distintos con sus propios UUID.

```json
[
  {
    "verb": {
      "id": "http://adlnet.gov/expapi/verbs/completed"
    },
    "actor": {
      "mbox": "mailto:xyzuser@example.com",
      "objectType": "Agent"
    },
    "object": {
      "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
      "objectType": "Activity"
    },
    "result": {
      "score": {
        "max": 100,
        "min": 30,
        "raw": 70,
        "scaled": 0.77
      },
      "success": true,
      "completion": true
    },
    "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16"
  }
]
```

**Confirmar el resultado:**
1. Conserve cada UUID devuelto.
2. Lea cada registro deseado usando instrucciones /GET sólo con `statementId`, además de las opciones de formato de respuesta admitidas.
3. Confirmar la identidad del actor, el IRI de actividad y el resultado; permitir la visibilidad de los registros después del procesamiento.
4. Compruebe el módulo asignado y la instancia del curso correspondiente por separado.

**Errores y advertencias:**
- `401` u otro error de autorización: Errores de autenticación y concesión: consulte [permisos](#authentication-and-permissions). Un token v2 válido por sí solo no establece el acceso a xAPI.
- `400`: JSON incorrecto o incompatible, identidad no válida, ID en conflicto dentro de un lote, puntuaciones o horas no válidas o adjuntos no válidos. Siga [comprobaciones JSON](#headers-query-values-and-json) y [comprobaciones de identidad](#identity-course-and-activity-checks).
- `409`: un UUID existente entra en conflicto con el registro enviado. Siga [comprobaciones de Id. de instrucción](#statement-ids-duplicates-and-voiding).
- `500`: fallo de procesamiento; siga las [instrucciones de error del servidor](#server-errors-and-throttling) y compruebe los identificadores originales antes de volver a intentarlo.
- Una matriz vacía puede devolver `200` con `[]`. Un UUID comparable previamente almacenado puede devolver `204` en lugar de una nueva matriz UUID. Ninguna de las respuestas prueba que se hayan almacenado todos los eventos nuevos de un lote de reintentos mixto.
- **UUID existente en un lote.** Si algún identificador de instrucción de la matriz ya está almacenado con contenido comparable, toda la solicitud devuelve `204` sin cuerpo y no se almacena ninguna de las demás instrucciones de la matriz, incluidas las nuevas. Un identificador almacenado con contenido diferente devuelve `409`. Un identificador repetido dentro de la misma matriz, o cualquier instrucción no válida, devuelve `400` para toda la solicitud y no se almacena nada; la comprobación de un Id. ya almacenado se ejecuta primero, por lo que un lote que contenga uno puede devolver `204` antes de que se validen las demás instrucciones. Envíe instrucciones que no haya enviado antes en una solicitud independiente.
- **El almacenamiento es asincrónico.** Una instrucción se almacena poco después de que se acepte la solicitud, por lo que la comprobación duplicada de un reintento inmediato puede no realizarla. Si se vuelve a intentar de inmediato con el mismo identificador de sentencia, se puede aplicar la puntuación y la duración del resultado por segunda vez, y un GET poco después de que un POST haya obtenido el resultado no puede encontrar temporalmente la sentencia. Espere antes de volver a leer la instrucción y no vuelva a enviarla sólo porque todavía no esté visible.
- Los efectos de duración y gradación hacen que un reintento de UUID nuevo no sea seguro para el mismo evento de aprendizaje. En esta guía no se supone que exista una garantía transaccional automática o máxima de recuento de lotes.

### Extremo 2: PUT /statement

**Propósito:** almacena una única instrucción en el UUID que ha asignado la aplicación. Utilícelo para un nuevo evento con una identidad conocida, no para cambiar un registro almacenado.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; el actor del alumno debe coincidir con el que llama. |
| Administrador | `admin:xapi`; debe ser elegible en la cuenta. |
| Cuerpo de la solicitud | Una instrucción JSON sin formato; necesario. |
| Paginación | Ninguno. |
| Ordenación | Ninguno. |
| Incluir | No se admite para ninguno de los roles; Solo respuesta de xAPI/documento sin formato. |
| Manejo de tarifas | No se ha establecido aquí una tasa numérica fija; use volúmenes delimitados y siga [instrucciones de limitación](#server-errors-and-throttling). |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `statementId` | Sí | UUID de consulta para el registro único. Genere un nuevo UUID para un nuevo evento o utilice el UUID de evento original para un reintento controlado. |
| `X-Experience-API-Version` | Sí | `1.0.3`. |
| `Authorization` | Sí | Coincidencia con la concesión de portador de xAPI. |
| `Content-Type` | Sí para JSON | `application/json`. |
| Cuerpo JSON | Sí | Una Declaración. Si el cuerpo `id` está presente, debe ser igual a `statementId`. |

**Requisitos previos y reemplazos:** usa el mismo alumno registrado, IRI del módulo guardado, inscripción y condiciones de función que el POST. Reemplace el UUID de consulta por el UUID de este evento. El siguiente cuerpo omite deliberadamente `id`, por lo que no hay ninguna discrepancia entre la ruta de acceso y la identidad del cuerpo.

**Solicitud HTTP:**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/statements?statementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**JSON listo para pegar:**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

**Respuesta:** `204 No Content` tras ejecutarse correctamente; no lo analice como un objeto JSON. Un evento comparable repetido también puede producir `204` sin cambiar la instrucción almacenada.

**Confirme:** GET /statementId={the-same-uuid}; a continuación, compruebe el registro y el módulo asignado por separado. Para un evento almacenado, conserve su identidad y contenido originales en lugar de intentar sobrescribirlo.

**Errores y advertencias:** UUID no válido/no disponible, versión/encabezado no válido, cuerpo con formato incorrecto, error de identidad o falta de coincidencia de ID de cuerpo/consulta puede devolver `400`; un UUID conflictivo reutilizado puede devolver `409`; los errores de procesamiento pueden devolver `500`. Siga [comprobaciones de consulta/JSON](#headers-query-values-and-json), [comprobaciones de identidad](#identity-course-and-activity-checks) y [comprobaciones de Id. de instrucción/reintento](#statement-ids-duplicates-and-voiding). Errores de autenticación y concesión: consulte [permisos](#authentication-and-permissions). Un token v2 válido por sí solo no establece el acceso a xAPI.

### Extremo 3: GET/instrucciones

**Propósito:** recuperar una instrucción normal o invalidada mediante UUID, o una colección filtrada para un flujo de trabajo de registro de aprendizaje aprobado.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; El filtro de recopilación está restringido al agente autenticado. Las lecturas individuales también validan la identidad del alumno. `voidedStatementId` no está disponible como lectura de alumno sin restricciones. |
| Administrador | `admin:xapi`; registros de cuenta, incluidas las lecturas de extractos anulados elegibles. |
| Cuerpo de la solicitud | Sólo consulta: no hay cuerpo. |
| Paginación | `limit`, `offset` y se devolvió la continuación de `more`. Límite predeterminado efectivo 5. |
| Ordenación | Tiempo almacenado descendente de forma predeterminada; `ascending=true` solicita orden ascendente. |
| Incluir | No se admite para ninguno de los roles; Solo respuesta de xAPI/documento sin formato. |
| Manejo de tarifas | No se ha establecido aquí una tasa numérica fija; use volúmenes delimitados y siga [instrucciones de limitación](#server-errors-and-throttling). |

| Consulta/encabezado | Obligatorio | Predeterminado/tipo | Propósito y restricciones |
| --- | --- | --- | --- |
| `X-Experience-API-Version` | Sí | `1.0.3` | Encabezado de versión requerido. |
| `Authorization` | Sí | Token del portador | Concesión de xAPI coincidente. |
| `statementId` | No | cadena UUID | Recuperar un registro no invalidado. No combinar con filtros de recopilación. |
| `voidedStatementId` | No | cadena UUID | Recuperar un registro original que se ha anulado. Mutuamente excluyente con `statementId`; las lecturas del alumno están restringidas. |
| `agent` | No | Agente Stringified JSON | El administrador selecciona un agente de cuenta registrado; la identidad del alumno está restringida al autor de la llamada. |
| `verb` | No | cadena IRI | Filtrar por `verb.id` del vocabulario o de un registro anterior. |
| `activity` | No | cadena IRI | Filtrar por ID de actividad. No se denomina `activityId` en este extremo. |
| `registration` | No | cadena UUID | Filtrar por el `context.registration` grabado. |
| `related_agents` | No | `false`, booleano | Expanda Coincidencia del agente a posiciones relacionadas del agente, como autoridad y contexto. No concede permisos adicionales. |
| `related_activities` | No | `false`, booleano | Conmutador opcional de coincidencia de actividad. No dependa de él para descubrir coincidencias de Actividad solo de contexto; siga las instrucciones que se indican a continuación. |
| `since` | No | Fecha y hora ISO | Almacenado estrictamente después de este tiempo. |
| `until` | No | Fecha y hora ISO | Almacenado en o antes de este momento. |
| `limit` | No | Efectivo 5, entero | Tamaño de página limitado positivo; los valores no positivos utilizan el valor predeterminado. |
| `offset` | No | 0, entero | Número de filas omitidas; prefiera la continuación devuelta. |
| `ascending` | No | `false`, booleano | Ordene por tiempo almacenado. |
| `format` | No | `exact`, cadena | Valores permitidos: `exact`, `ids`, `canonical`. Mantén `exact` para completar la verificación del registro original. |
| `attachments` | No | `false`, booleano | `true` solicita una respuesta de varias partes con control de contenido de datos adjuntos. |
| `Accept-Language` | No | Preferencias de idioma | Relevante para el renderizado localizado/canónico; no es una configuración de autorización ni de IU de alumno. |

**Restricciones de registro único:** `statementId` y `voidedStatementId` no se pueden usar juntos. No combine ningún id. con `agent`, `verb`, `activity`, `registration`, los indicadores relacionados, `since`, `until`, `offset`, `limit` o `ascending`. `format` y `attachments` son opciones de respuesta, pero usa `format=exact` y ningún archivo adjunto para la verificación de identidad más sencilla.

**Detección de actividad de contexto:** Una respuesta correcta con `related_activities=true` no garantiza que se devuelvan todos los `contextActivities` principales, grupos, categorías u otras actividades coincidentes. Mantenga el ID de actividad principal como el filtro de actividad fiable para los ejemplos de esta guía. Para un requisito de creación de informes de solo contexto, recupere el conjunto de registro/tiempo almacenado autorizado adecuado e inspeccione las matrices `context.contextActivities` devueltas. No interprete una consulta de sólo contexto vacía como prueba de que no se ha registrado dicha declaración.

**Llamada de colección limpia:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
Accept: application/json
```

**Respuesta de colección típica:**

```json
{
  "statements": [
    {
      "verb": {
        "id": "http://adlnet.gov/expapi/verbs/completed"
      },
      "actor": {
        "mbox": "mailto:xyzuser@example.com",
        "objectType": "Agent"
      },
      "object": {
        "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
        "objectType": "Activity"
      },
      "result": {
        "score": {
          "max": 100,
          "min": 30,
          "raw": 70,
          "scaled": 0.77
        },
        "success": true,
        "completion": true
      },
      "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
      "timestamp": "2026-01-15T10:30:00.000Z",
      "stored": "2026-01-15T10:30:02.000Z",
      "authority": {
        "mbox": "mailto:xyzuser@example.com",
        "objectType": "Agent"
      },
      "version": "1.0.3"
    }
  ],
  "more": "https://captivateprimelrs.adobe.com/api/xapi/statements?offset=1&limit=1"
}
```

Esta es una página ilustrativa de una fila con una continuación. La dirección URL `more` real contiene los parámetros de esa solicitud; utilice la dirección URL devuelta en lugar de esta dirección URL de ejemplo. `more` puede estar ausente. Una consulta válida sin registros coincidentes puede devolver `{"statements":[]}`.

**Agrega un filtro y, a continuación, una ventana de tiempo limitada:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?activity=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&limit=5

GET https://captivateprimelrs.adobe.com/api/xapi/statements?activity=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&since=2026-01-15T00%3A00%3A00.000Z&until=2026-01-15T23%3A59%3A59.000Z&limit=5&ascending=true
```

Reemplace el IRI de actividad y la ventana de tiempo por su objetivo de generación de informes real. Un filtro de alumno de recopilación puede coincidir con el agente autenticado en el actor u otra posición directa de agente admitida; no significa que todos los extractos de cuenta sean visibles. Una lectura de ID individual puede aplicar una validación de identidad de alumno más estricta que una asociación de recopilación.

**Llamada de registro único:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?statementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
```

**Respuesta de un solo registro:** la instrucción en sí, no un contenedor de `statements` de un elemento:

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  },
  "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
  "timestamp": "2026-01-15T10:30:00.000Z",
  "stored": "2026-01-15T10:30:02.000Z",
  "authority": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "version": "1.0.3"
}
```

`id` es el UUID del registro, `timestamp` es la hora del evento, `stored` es la hora de almacenamiento de LRS, `authority` es la atribución de envío y `version` es la versión de xAPI. Los campos de actor/verbo/objeto/resultado se explican en la sección 6. Los valores de autoridad pueden diferir entre los envíos de alumnos y administradores.

**Formatos de respuesta:** `exact` es la representación de registro predeterminada. `ids` reduce la identificación de objetos y puede omitir los detalles de visualización/nombre/definición. `canonical` usa las definiciones almacenadas disponibles y las preferencias de idioma. No se requieren las mismas claves descriptivas o detalles de datos adjuntos de todos los formatos, y no se convierten estos formatos en solicitudes de la versión 2 de `include`.

Usar `exact` para la verificación rutinaria de registros. Si se produce un error en una lectura no exacta o se agota el tiempo de espera, intente el mismo UUID con `format=exact` en lugar de cambiar o volver a publicar el evento de aprendizaje. Una lectura exacta correcta no garantiza que otra representación del mismo registro tenga éxito. Si el fallo es específico de una representación, conserve los detalles de estado/solicitud redactados y póngase en contacto con el servicio de asistencia de ALM.

**Errores y advertencias:**
- La versión no es válida, el parámetro desconocido, el agente/UUID/time mal formado o los filtros de un solo ID incompatibles pueden devolver `400`. Siga [comprobaciones de solicitud](#headers-query-values-and-json).
- Un UUID de instrucción normal no existente puede devolver `404`. La lectura de un original anulado a través de `statementId` también puede devolver `404`; una solicitud de registro anulado incorrecta devuelve `400`, y un token de alumno que se lee con `voidedStatementId` siempre devuelve `400`. Siga [comprobaciones de ID/anulación](#statement-ids-duplicates-and-voiding).
- La discrepancia entre el llamador y el agente puede devolver `400`, aunque el propio token sea válido. Siga [comprobaciones de identidad](#identity-course-and-activity-checks).
- Los errores de procesamiento pueden devolver `500`. Errores de autenticación y concesión: consulte [permisos](#authentication-and-permissions). Un token v2 válido por sí solo no establece el acceso a xAPI.
- No agregue los parámetros `include`, `ids`, `sort` o v2 `page[...]`. Siga a `more` solo dentro del contexto de solicitud de LRS/cuenta de confianza y no lo trate como un punto de control de sincronización duradero.

## Agentes

### Extremo 4: GET/agentes

**Propósito:** obtener información combinada de la persona para un agente de cuenta registrado. Esto no crea un usuario de ALM, ni emite un UUID de usuario, ni enumera a cada alumno.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; búsqueda del agente de la cuenta registrada. Información personal de Protect en la aplicación circundante. |
| Administrador | `admin:xapi`; búsqueda del agente de la cuenta registrada. |
| Cuerpo de la solicitud | Sólo consulta: no hay cuerpo. |
| Paginación | Ninguno; La información de persona es un objeto que contiene matrices de identidad. |
| Ordenación | Ninguno. |
| Incluir | No se admite para ninguno de los roles; Solo respuesta de xAPI/documento sin formato. |
| Manejo de tarifas | No se ha establecido aquí una tasa numérica fija; use volúmenes delimitados y siga [instrucciones de limitación](#server-errors-and-throttling). |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `agent` | Sí | Agente Stringified JSON. Usar el `mbox` registrado con `mailto:`; obtener el correo electrónico a través de un usuario autorizado leído. |
| `X-Experience-API-Version` | Sí | `1.0.3`. |
| `Authorization` | Sí | Concesión de xAPI coincidente. |

**Valor de consulta lógica:**

```json
{
  "mbox": "mailto:xyzuser@example.com",
  "objectType": "Agent"
}
```

**Solicitud HTTP codificada:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Respuesta ilustrativa:** `200 OK`:

```json
{
  "objectType": "Person",
  "name": [
    "Jordan Learner"
  ],
  "mbox": [
    "mailto:xyzuser@example.com"
  ]
}
```

`objectType` es **Persona**, no Agente. `name` y `mbox` son matrices de valores combinados. El nombre se puede tomar del perfil de cuenta registrado en lugar de del texto opcional de la consulta. Un modelo de persona también puede representar matrices de identidad estándar como `account`, `openid` o `mbox_sha1sum`; no asuma que estos pueden reemplazar el buzón ALM registrado en una escritura de finalización.

**Confirmar:** compruebe el nombre y el buzón registrados devueltos, mediante el control de datos aprobado. Mantenga la detección de ID de usuario de ALM en el flujo de trabajo de usuario de la versión 2 independiente.

**Errores y advertencias:** los datos de versión/consulta/agente no válidos o un buzón de alumno registrado desconocido pueden devolver `400`; una respuesta errónea puede ser `{}`. No se supone `404` para un agente no registrado. Siga [comprobaciones de consulta](#headers-query-values-and-json) y [comprobaciones de usuario registrado](#identity-course-and-activity-checks). Errores de autenticación y concesión: consulte [permisos](#authentication-and-permissions). Un token v2 válido por sí solo no establece el acceso a xAPI.

## Actividad

### Extremo 5: GET/actividades

**Propósito:** leer la definición almacenada de una actividad de cuenta por su IRI. Utilícelo para inspeccionar una actividad ya representada en el LRS; no es la API de creación de módulo/curso de ALM.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; Cuenta Búsqueda de actividad. |
| Administrador | `admin:xapi`; Cuenta Búsqueda de actividad. |
| Cuerpo de la solicitud | Sólo consulta: no hay cuerpo. |
| Paginación | Ninguno; una actividad. |
| Ordenación | Ninguno. |
| Incluir | No se admite para ninguno de los roles; Solo respuesta de xAPI/documento sin formato. |
| Manejo de tarifas | No se ha establecido aquí una tasa numérica fija; use volúmenes delimitados y siga [instrucciones de limitación](#server-errors-and-throttling). |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `activityId` | Sí | IRI de actividad exacta de la configuración del módulo guardada o una sentencia Activity recuperada previamente. |
| `X-Experience-API-Version` | Sí | `1.0.3`. |
| `Authorization` | Sí | Concesión de xAPI coincidente. |

**Solicitud HTTP:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Respuesta ilustrativa:** `200 OK`:

```json
{
  "objectType": "Activity",
  "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
  "definition": {
    "name": {
      "en-US": "Safe equipment operation"
    },
    "description": {
      "en-US": "External equipment safety module."
    },
    "type": "http://adlnet.gov/expapi/activities/lesson"
  }
}
```

`id` es el IRI de actividad. `definition` contiene datos descriptivos almacenados; sus `name` y `description` son mapas de idioma, y `type` es un IRI de vocabulario de tipo Actividad. No todas las actividades tienen todas las claves de definición opcionales. Esta respuesta no devuelve la inscripción v2 ni las relaciones de módulo.

**Confirmar:** compare el IRI devuelto exacto con la configuración del módulo de autor y la actividad en la instrucción almacenada. Un módulo publicado puede existir antes de que su definición de Actividad esté disponible a través de la lectura detallada de LRS.

**Errores y advertencias:** versión/consulta/IRI no válida puede devolver `400`; Una actividad no almacenada para la cuenta devuelve `404`. Un identificador de curso como `course:70001` no sustituye al IRI del módulo previsto. Siga [Comprobaciones de identidad de actividad](#identity-course-and-activity-checks). Errores de autenticación y concesión: consulte [permisos](#authentication-and-permissions). Un token v2 válido por sí solo no establece el acceso a xAPI.

## Estado

Los documentos de estado contienen datos de aplicación para un **Agente y Actividad**, con un UUID de registro opcional para una experiencia o intento. Utilice este conjunto para marcadores, respuestas guardadas, páginas visitadas o información que su aplicación externa necesita para reanudar una experiencia. La aplicación elige el esquema del documento y lee los valores guardados al reanudarlo.

El estado es independiente del resultado de una instrucción, un perfil de agente y un perfil de actividad. Almacenar `resumePosition`, `answers` u otras claves personalizadas no marca un módulo de ALM completado, no agrega tiempo de aprendizaje, no cambia un perfil de alumno ni crea una instrucción de aprendizaje. Utilice las API de instrucciones para obtener resultados de aprendizaje y generar informes sobre eventos.

### Preparar un flujo de trabajo de estado

1. **Administrador de integración:** registre o autorice la aplicación para la concesión de `learner:xapi` o `admin:xapi` prevista en la región de cuenta. Una concesión solo para la versión 2 no es suficiente.
2. **Administrador:** confirma que el buzón del alumno seleccionado está registrado y cumple los requisitos de la cuenta. Para un token de alumno, el agente proporcionado debe coincidir con el alumno que ha iniciado sesión.
3. **Autor o proveedor de actividad:** proporciona el IRI de actividad absoluto exacto que usa este flujo de trabajo de aplicación. El estado requiere un esquema como `https:` o `urn:`. Un identificador de módulo sin un esquema no se puede utilizar directamente. No anteponga un esquema sólo para pasar la validación, porque eso cambia la identidad de la actividad.
4. Decida si el documento pertenece a una actividad en varios intentos o a un registro. Omitir `registration` para el anterior; utilice el UUID de registro asignado por el proveedor para este último. Un UUID de registro de xAPI no es un ID de inscripción compuesto de ALM.
5. Genere un nuevo UUID de estado para cada documento independiente. Mantenga la asignación entre la cuenta, el agente, la actividad, el registro opcional, el propósito del documento lógico y el UUID en su aplicación. ALM no emite el UUID de estado ni acepta un nombre arbitrario como `bookmark` en su lugar.
6. Crea con PUT, verifica con GET y utiliza POST para las actualizaciones. Procese el documento JSON o RAW devuelto en la aplicación para restaurar la posición o las respuestas guardadas.

No es necesario publicar ningún curso o inscripción únicamente para almacenar un documento de Estado independiente. Para el estado vinculado a un módulo ALM, alinee la aplicación externa con el IRI guardado absoluto de ese módulo. Un IRI válido independiente utilizado para la prueba de documentos no se vincula automáticamente a un curso.

### Identificadores, esquemas y límites de identidad

| Valor | Dónde obtenerlo. | Utilice |
| --- | --- | --- |
| `activityId` | Configuración del proveedor de actividades, el IRI del módulo de autor guardado cuando es absoluto o un registro de actividad/instrucción existente. | Actividad absoluta exacta IRI; no es un ID de curso/recurso compuesto ni una URL de inicio normalizada automáticamente. |
| `agent` | Buzón registrado de un usuario autorizado de la versión 2 leído o del flujo de identidad de la aplicación aprobada. | JSON de agente estringido con `mbox: mailto:...`; Codifica la URL una vez. |
| `stateId` | Genere un nuevo UUID en la aplicación al crear; GET la lista de estados específicos del contexto para recuperar los UUID almacenados. | Obligatorio para PUT/POST y lecturas/eliminaciones de documentos individuales. No existe ningún punto final de emisión de Id. de estado. |
| `registration` | El UUID asignado por el proveedor de actividad o un `context.registration` registrado previamente de una instrucción. | Ámbito de correlación opcional; no emitido por una escritura estatal y no intercambiable con un ID de inscripción de ALM. |
| ETag | Encabezado de respuesta de una GET de estado rellenada. | Etiqueta de contenido opaco; guárdelo exactamente como se devuelve. No convierte al PUT de Estado o al POST en una actualización protegida. |
| Última modificación | Encabezado de respuesta de un documento o una lista rellenados cuando está disponible. | Metadatos de tiempo de actualización de documentos, no tiempo almacenado de instrucción ni marca de tiempo de sesión personalizada. |

**Importante:** Los UUID de documentos de estado deben ser distintos para los documentos independientes, incluidos los registros y las actividades. Una búsqueda de estado individual resuelve la cuenta y el UUID después de validar el contexto de solicitud y el agente proporcionados; no es una comprobación de asociación para los valores de Actividad/Registro proporcionados. Utilice una lista filtrada por contexto y su propia asignación para seleccionar el UUID correcto. No reenvíe UUID arbitrarios bajo un token de administrador ni reutilice un UUID para diferentes alumnos o intentos.

Una lista sin `registration` puede contener documentos coincidentes en todos los registros, incluidos los documentos creados sin registro. Al seleccionar un intento, proporcione su UUID de registro exacto. `since` filtra listas por hora de actualización del documento; no condiciona la lectura de un UUID de un solo documento.

### Extremo 6: GET /actividades/estado

**Propósito:** leer un documento de estado o descubrir sus UUID almacenados para el agente/actividad proporcionado y el registro opcional.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; El agente registrado proporcionado debe ser el alumno autenticado. |
| Administrador | `admin:xapi`; El agente proporcionado debe ser un usuario registrado elegible en la cuenta. |
| Cuerpo de la solicitud | Sólo consulta: no hay cuerpo. |
| Paginación y ordenación | No hay ningún parámetro de página, desplazamiento, cursor u ordenación; no se basan en el orden de lista. |
| Incluir | No hay función de inclusión de recursos relacionados para ninguno de los roles. |
| Tasas y tamaño de la carga útil | No se ha establecido aquí ninguna tasa numérica universal ni límite de tamaño del documento de estado. Mantenga los documentos de la aplicación compactos y limite los volúmenes de solicitud. |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `activityId` | Sí | Actividad absoluta IRI. |
| `agent` | Sí | Agente registrado estringido JSON. |
| `stateId` | No | UUID. Presente: leer un documento. Omitido: enumera los UUID de estado. |
| `registration` | No | Filtro UUID para la lista; utilizar el contexto del documento real al leer un UUID. |
| `since` | No | Filtro de fecha y hora ISO para listas: documento actualizado estrictamente después de este momento. Utilice un valor UTC con milisegundos, por ejemplo `2026-01-15T00:00:00.000Z`. |
| `X-Experience-API-Version` | Sí | `1.0.3`. |
| `Authorization` | Sí | Concesión de aprendizaje/administración de xAPI correspondiente. |
| `Accept` | Recomendado | Elija el analizador de documentos mediante el valor devuelto de Content-Type. |

**Solicitud de lista de contexto de limpieza: no hay cuerpo.** Reemplace el IRI de actividad y el buzón registrado. Mantenga los encabezados de autorización/versión estándar en todos los ejemplos abreviados.

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Accept: application/json
```

**Respuesta de lista ilustrativa:** `200 OK`, con cadenas UUID:

```json
[
  "08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8",
  "34f0e26e-8398-4f15-a055-83ea4fcbdb2c"
]
```

Estas cadenas son los ID de estado, no los ID de agente o inscripción. El pedido no es una garantía. Un contexto sin documentos puede devolver `[]`. No utilice un analizador de v2 `data`, `relationships` o `included`.

**Limitar la lista a un registro y una ventana de tiempo: no hay cuerpo.**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&registration=7bcbdcce-8c75-41f2-9773-f240fd4da75b&since=2026-01-15T00%3A00%3A00.000Z
```

**Leer el UUID seleccionado: no hay cuerpo.** Utilice un ID de la lista correspondiente o su propio registro de creación.

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
```

**Respuesta de documento JSON rellenado ilustrativo:**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 2,
    "offsetSeconds": 30
  },
  "visitedPages": [
    1,
    2
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Resume data for the external learning application."
}
```

Una lectura rellenada devuelve el cuerpo del documento, su tipo de contenido almacenado y los metadatos ETag/Last-Modified cuando están disponibles. Un UUID válido que falta puede devolver `200` con un cuerpo vacío; no considere que se ha rellenado como JSON ni requiera un 404.

**Confirmar:** compare los valores de aplicación devueltos con el documento deseado y la asignación de identidad guardada. Para un flujo de trabajo de reanudación, la aplicación utiliza esos valores para restaurar su propia página/posición/respuestas. La lectura de un documento de estado no reanuda automáticamente un reproductor de ALM.

**Errores y advertencias:** actividad o agente no válida/no disponible, UUID/registro/fecha/versión no válido o un parámetro de GET desconocido puede devolver `400`, a menudo sin cuerpo. No agregue `page[...]`, `sort`, `include` ni un parámetro de instrucción `format`. Los errores de token/concesión son independientes. Siga las [instrucciones para solucionar problemas por estado](#state-errors-and-troubleshooting) y la [guía de autenticación](#authentication-and-permissions).

### Extremo 7: PUT /actividades/estado

**Propósito:** crear un documento de estado con un nuevo UUID asignado por la aplicación. Este no es el patrón de actualización protegida del perfil: El PUT rechaza un UUID de estado existente aunque se proporcione un encabezado If-Match.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; El agente registrado proporcionado debe ser el alumno autenticado. |
| Administrador | `admin:xapi`; El agente proporcionado debe ser un usuario registrado elegible en la cuenta. |
| Cuerpo de la solicitud | Cuerpo del documento sin procesar; necesario. Utilice un objeto con el valor exacto de `application/json` para el ejemplo de JSON. |
| Paginación y ordenación | No hay ningún parámetro de página, desplazamiento, cursor u ordenación; no se basan en el orden de lista. |
| Incluir | No hay función de inclusión de recursos relacionados para ninguno de los roles. |
| Tasas y tamaño de la carga útil | No se ha establecido aquí ninguna tasa numérica universal ni límite de tamaño del documento de estado. Mantenga los documentos de la aplicación compactos y limite los volúmenes de solicitud. |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `activityId` | Sí | Actividad absoluta IRI. |
| `agent` | Sí | Agente registrado estringido JSON. |
| `stateId` | Sí | UUID nuevo para este documento independiente. |
| `registration` | No | UUID de experiencia/intento opcional. Mantén la coherencia con la asignación de documentos. |
| `X-Experience-API-Version` | Sí | `1.0.3`. |
| `Content-Type` | Sí para JSON | Exacto `application/json`; Objeto JSON raíz, con objetos/conjuntos anidados según sea necesario. |
| `Authorization` | Sí | Concesión de xAPI coincidente. |
| `If-Match` / `If-None-Match` | No es una condición de creación/actualización de estado | No copie el flujo de trabajo de etiqueta de perfil. Un nuevo UUID de estado no necesita esos encabezados; un UUID existente sigue en conflicto. |
| Cuerpo del documento | Sí | Datos de la aplicación en sí, no un contenedor `content`, `data` o Instrucción requerido. |

**Requisitos previos y reemplazos:** una concesión de xAPI aprobada, agente registrado, IRI de actividad absoluta y un nuevo UUID de estado. Reemplace el correo electrónico/IRI/UUID de muestra por los valores aprobados. El UUID de registro opcional pertenece a la consulta, no solo como un campo de cuerpo personalizado. No se garantiza la existencia de estos valores ficticios.

**Método y ruta:** `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state` en la base de LRS de la cuenta.

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Accept: application/json
```

**JSON listo para pegar:**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 2,
    "offsetSeconds": 30
  },
  "visitedPages": [
    1,
    2
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Resume data for the external learning application."
}
```

**Respuesta:** `204 No Content`. Conserve el UUID que ha enviado; el servidor no devuelve un ID recién asignado. GET el documento exacto y comprueba su contenido. Para un documento específico de registro, agregue el UUID real `registration` a la consulta y mantenga un UUID de estado independiente.

**Control de conflictos:** un UUID existente puede devolver `409` con texto como `document with id: <state-uuid>, already exists`. Si la operación deseada es una actualización del documento conocido, utilice POST. Si se trata realmente de un nuevo documento independiente, utilice un nuevo UUID y una nueva asignación. Después de agotar el tiempo de espera, GET el UUID original antes de crear otro documento.

**Errores:** UUID, IRI, agente, registro, versión o tipo de cuerpo o contenido que faltan o no son válidos pueden devolver `400`. El agente desconocido o no elegible y la identidad del alumno incorrecta también fallan en la validación. Consulte [Solución de problemas de estado](#state-errors-and-troubleshooting).

### Extremo 8: POST /actividades/estado

**Propósito:** crear o actualizar el documento con el UUID que proporciona la aplicación. Las actualizaciones de MIME JSON exactas realizan una combinación superficial de nivel superior.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; El agente registrado proporcionado debe ser el alumno autenticado. |
| Administrador | `admin:xapi`; El agente proporcionado debe ser un usuario registrado elegible en la cuenta. |
| Cuerpo de la solicitud | Cuerpo del documento sin procesar; necesario. MIME JSON exacta fusiona claves de objeto; se reemplazan los documentos de texto sin formato. |
| Paginación y ordenación | No hay ningún parámetro de página, desplazamiento, cursor u ordenación; no se basan en el orden de lista. |
| Incluir | No hay función de inclusión de recursos relacionados para ninguno de los roles. |
| Tasas y tamaño de la carga útil | No se ha establecido aquí ninguna tasa numérica universal ni límite de tamaño del documento de estado. Mantenga los documentos de la aplicación compactos y limite los volúmenes de solicitud. |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `activityId` | Sí | Actividad absoluta IRI. |
| `agent` | Sí | Agente registrado estringido JSON. |
| `stateId` | Sí | UUID del documento que se va a crear/actualizar. |
| `registration` | No | Utilice el ámbito real de ese documento independiente. |
| `X-Experience-API-Version` | Sí | `1.0.3`. |
| `Content-Type` | Sí para combinación JSON | Exacto `application/json`. |
| `Authorization` | Sí | Concesión de xAPI coincidente. |
| Encabezados condicionales | No aplicado para el POST de Estado | No suponga que la coincidencia If obsoleta impide la actualización. |
| Cuerpo JSON | Sí | Las claves de aplicación para escribir; sin matriz de parches JSON ni envolvente requerida. |

**Requisitos previos y reemplazos:** Para este ejemplo de actualización, cree o lea primero el documento de estado como se describe anteriormente y compruebe su asignación de identidad. Reemplace el UUID de consulta, el buzón y el IRI de actividad. El POST de documentos nuevos todavía necesita un nuevo UUID asignado por el cliente; no se emite ningún identificador en la respuesta.

**Método y ruta:** `POST https://captivateprimelrs.adobe.com/api/xapi/activities/state`.

```http
POST https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
```

**JSON listo para pegar:**

```json
{
  "resumePosition": {
    "page": 3
  },
  "visitedPages": [
    1,
    2,
    3
  ],
  "sessionNotes": "Updated resume position."
}
```

**Respuesta:** `204 No Content`. Con el MIME JSON exacto, las claves de nivel superior omitidas permanecen, mientras que un objeto o conjunto anidado proporcionado reemplaza todo ese valor de nivel superior. En este ejemplo, se quitó el antiguo `resumePosition.offsetSeconds` porque `resumePosition` se reemplazó por un objeto de solo página. Proporcione el valor anidado completo cuando necesite conservar ambos campos.

**Se esperaba un documento combinado en el GET:**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 3
  },
  "visitedPages": [
    1,
    2,
    3
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Updated resume position."
}
```

**Confirmar:** GET el mismo documento y comprueba las claves deseadas, los valores de nivel superior conservados y la sustitución de valores anidados. ETag puede cambiar después de la escritura, pero el POST de estado no exige una condición ETag previa. Coordine las actualizaciones de varios escritores en la aplicación en lugar de depender de un campo de versión personalizado de JSON o de un encabezado condicional omitido como un bloqueo atómico.

**Alternativa de texto sin formato:** usa un UUID distinto y `Content-Type: text/plain` para un documento sin formato. El POST que utiliza el mismo tipo de medio almacenado reemplaza el texto antiguo; no lo anexa ni lo combina con JSON. Mantener la coherencia del tipo de contenido No cambie un documento existente entre JSON y no JSON ni agregue un sufijo de conjunto de caracteres suponiendo que sea el MIME de combinación JSON exacto.

**Errores:** identidad/UUID/registro/versión no válida, JSON mal formado, una matriz JSON raíz con MIME JSON exacto o tipos de contenido incompatibles pueden devolver `400`. Siga [Solución de problemas de estado](#state-errors-and-troubleshooting).

### Extremo 9: DELETE /actividades/estado

**Propósito:** quitar un documento de estado seleccionado o una colección de documentos aprobados explícitamente para el agente/actividad proporcionado y el registro opcional. La eliminación afecta a los datos guardados de la aplicación, no al progreso del curso de ALM ni a las declaraciones de aprendizaje.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; El agente registrado proporcionado debe ser el alumno autenticado. |
| Administrador | `admin:xapi`; El agente proporcionado debe ser un usuario registrado elegible en la cuenta. |
| Cuerpo de la solicitud | Sólo consulta: no hay cuerpo. |
| Paginación y ordenación | No hay ningún parámetro de página, desplazamiento, cursor u ordenación; no se basan en el orden de lista. |
| Incluir | No hay función de inclusión de recursos relacionados para ninguno de los roles. |
| Tasas y tamaño de la carga útil | No se ha establecido aquí ninguna tasa numérica universal ni límite de tamaño del documento de estado. Mantenga los documentos de la aplicación compactos y limite los volúmenes de solicitud. |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `activityId` | Sí | Actividad absoluta IRI. |
| `agent` | Sí | Agente registrado JSON. |
| `stateId` | Opcional, pero necesario para la eliminación de un solo documento | Presente: eliminar el UUID seleccionado. Omitido o vacío: utilice el ámbito de eliminación de colecciones. |
| `registration` | No | Filtra la eliminación de la colección a ese registro cuando se proporciona. Sin ella, se pueden eliminar los documentos de estado coincidentes entre los registros. |
| `X-Experience-API-Version` | Sí | `1.0.3`. |
| `Authorization` | Sí | Concesión de xAPI coincidente. |
| Encabezados condicionales | No es un mecanismo de seguridad de eliminación | Usar la aprobación explícita de la aplicación y el UUID/contexto correcto; no asuma que se aplican las condiciones ETag. |

**Eliminar un documento: no hay cuerpo.** Léalo o colóquelo en la lista en primer lugar, confirme la asignación y obtenga una aprobación explícita antes de eliminar las respuestas guardadas o reanudar los datos.

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
```

**Respuesta:** `204 No Content`. Un UUID válido que falta puede producir la misma respuesta de no operación. Confirme la eliminación mostrando el contexto correcto y controlando una GET individual vacía, que todavía puede devolver 200.

**Eliminación de colecciones: no hay cuerpo.** Usar sólo después de la aprobación explícita de toda la colección seleccionada. En primer lugar, enumere el ámbito de agente/actividad/registro idéntico.

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&registration=7bcbdcce-8c75-41f2-9773-f240fd4da75b
```

**Seguridad de eliminación:** al quitar o vaciar `stateId` se cambia una solicitud de un solo documento a una solicitud de colección. Al omitir `registration`, se amplía esa colección entre los registros para el agente/actividad. No elimine ningún valor para evitar un error de entrada. Conserve el contenido de recuperación y aplique la política de retención de datos antes de la eliminación aprobada. Esta API no proporciona una operación de recuperación.

**Errores:**: falta o no es válida la identidad necesaria/IRI/versión, UUID/registro mal formado o el contexto de agente no autorizado puede devolver `400` o un error de autorización. Consulte [Solución de problemas de estado](#state-errors-and-troubleshooting).

### Errores de estado y solución de problemas

| Condición | Respuesta al control | Cheques de propietario y ordenados |
| --- | --- | --- |
| Falta el token o ha caducado o falta la concesión de xAPI | Error de autorización, normalmente 401. | El desarrollador de integración comprueba el host/token/rol; El administrador de integración comprueba el permiso de xAPI de las aplicaciones y la autorización aprobada; vuelva a intentar una pequeña GET antes de escribir. |
| Falta un agente o buzón no válido | 400, posiblemente vacíos. | El administrador comprueba Usuarios > Elegibilidad interna/externa; el desarrollador comprueba la identidad exacta de mailto y la autoregla del alumno. |
| Id. de actividad no válido o sin esquema | 400. | El proveedor/autor de la actividad proporciona el IRI absoluto exacto; el desarrollador comprueba el esquema y la codificación. No fabrique una identidad diferente anteponiendo un esquema. |
| Id. de estado no válido o ausente en PUT/POST; registro no válido | 400. | El desarrollador utiliza la asignación de UUID de la aplicación y el registro opcional real. Ninguna configuración de IU de administrador/autor corrige la sintaxis de UUID. |
| UUID de estado existente utilizado con PUT | 409; se puede devolver texto de documento existente. | El desarrollador comprueba primero el documento conocido; utilice POST para su actualización o un UUID nuevo solo para un documento realmente nuevo. If-Match no convierte al PUT en una actualización. |
| JSON mal formado, matriz JSON raíz o MIME incompatible | 400, a menudo vacíos. | El desarrollador valida un objeto JSON y un tipo de medio JSON exacto, o mantiene un documento de texto sin formato distinto y su tipo de medio. Ninguna configuración de IU corrige el formato de la solicitud. |
| Parámetro de GET desconocido o no válido desde | 400. | El desarrollador quita los parámetros include/page/sort/Statement-format y comprueba un filtro válido de tiempo de actualización de documentos. |
| Falta UUID de estado válido | Puede ser un 200 vacío; puede ser []. | El desarrollador gestiona el contenido ausente, verifica la asignación específica del contexto y evita analizar un cuerpo vacío como JSON. |
| Tiempo de espera o error de servicio | No hay estado HTTP capturado por el cliente o se ha devuelto un estado de servicio. | El desarrollador comprueba el UUID original y el estado del documento antes de volver a intentar una escritura; coordine los problemas de servicio persistentes con el administrador de integración y la asistencia de ALM. |

Aplicar este procedimiento ordenado:
1. **Desarrollador de integración:** identifica el método exacto, el host, el encabezado de versión, los valores de consulta, el tipo de contenido, el estado de respuesta y cualquier mensaje seguro. No suponga que un cuerpo vacío tiene una matriz de errores v2.
2. **Administrador de integración:** solo para errores de autorización, confirme la concesión de aplicación y la función efectiva. Un autor no puede reparar el permiso de OAuth a través de una configuración de módulo.
3. **Administrador:** para errores del agente, confirme que el alumno registrado seleccionado cumple los requisitos. Una llamada de alumno debe utilizar su propia identidad de agente.
4. **Proveedor/autor de actividad:** para errores de IRI, proporcione el identificador absoluto deseado. Para el almacenamiento independiente del Estado, no es necesario crear ni inscribir un curso únicamente para corregir una solicitud de documento.
5. **Desarrollador de integración:** valida los UUID de estado/registro, el objeto JSON sin formato, las reglas de combinación/MIME y los selectores de lista frente a uno. Utilizar el POST para un documento de estado existente. El formato, las suposiciones obsoletas o un UUID reutilizado no tienen una corrección de permisos de interfaz de usuario.
6. Lea la lista/documento de estado correspondiente para confirmar el resultado. No utilice un UUID diferente ni amplíe el ámbito de un DELETE simplemente porque no se esperaba una respuesta.

### Todas las claves del ejemplo de estado

El documento JSON es el esquema de la aplicación, no un modelo de estado ALM fijo. Estas claves de ejemplo ilustran datos de currículum útiles; su aplicación debe interpretarlos.

| Clave/ruta de JSON | Tipo | Propósito |
| --- | --- | --- |
| `schemaVersion` | Días | Versión del esquema del documento de aplicación; no la versión de API de ALM o xAPI. |
| `resumePosition` | objeto | Posición de la aplicación guardada. Un POST con esta tecla de nivel superior reemplaza todo el objeto. |
| `resumePosition.page` | Días | Valor de página/índice definido por la aplicación. Acepte la convención de indexación en su propio reproductor. |
| `resumePosition.offsetSeconds` | Días | Posición opcional dentro de los medios o una página, en segundos; no el tiempo de aprendizaje acumulado de ALM. |
| `visitedPages` | conjunto de números | Páginas de aplicación ya visitadas. POST reemplaza la matriz cuando se proporciona. |
| `answers` | conjunto de objetos | Respuestas guardadas definidas por la aplicación; no es una carga útil de clasificación o creación de pruebas de ALM. |
| `answers[].questionId` | cadena | El identificador de preguntas de la aplicación, no un UUID de recurso de instrucción o ALM. |
| `answers[].response` | cadena | La respuesta de la aplicación guardada. |
| `preferences` | objeto | Preferencias de la aplicación externa, no configuración de cuenta/usuario de ALM. |
| `preferences.captions` | booleano | La preferencia de subtítulos de la aplicación. |
| `preferences.textSize` | cadena | La preferencia de tamaño de texto de la aplicación; el ejemplo utiliza large. |
| `sessionNotes` | cadena | Nota de solicitud asociada a este documento de estado. |

Mantener los valores de consulta de identidad y registro en la asignación de la aplicación; la colocación de campos personalizados con nombres similares en el cuerpo no proporciona los parámetros de consulta necesarios. Evita almacenar tokens, secretos, detalles personales innecesarios o respuestas de texto libre confidenciales sin un propósito aprobado.

### Reanudar, actualizar y conservar el documento

1. Resuelva el agente que ha iniciado sesión, el IRI de actividad exacto, el registro opcional y el UUID de estado almacenado a través de su flujo de identidad/asignación aprobado.
2. GET el documento o enumera el contexto correcto para recuperar su UUID. Controlar un resultado vacío como sin estado guardado, no como un error del curso.
3. Restaure la posición o las respuestas mediante la lógica de la aplicación. No asuma que la GET de estado cambia la interfaz de usuario del alumno de ALM.
4. Para un documento existente, POST los valores de nivel superior completos que desea cambiar; incluir conjuntos/objetos anidados completos cuando sea necesario.
5. para comprobar de nuevo los valores de la aplicación guardados. Mantenga la asignación de UUID y ámbito para la siguiente sesión.
6. Conserve el documento según la directiva de la aplicación. Utilice DELETE solo después de la aprobación explícita de ese documento o colección. No considere la eliminación de estado como una forma de restablecer un módulo ALM.

Para conocer los conceptos generales de xAPI, consulte [API de estado y perfil de actividad](https://xapi.com/blog/deep-dive-state-activity/). Utilice las reglas de UUID, identidad, actualización y respuesta de ALM anteriores para las solicitudes reales.

## Perfil del agente

Un perfil de agente es un documento de aplicación, como las preferencias de visualización de una aplicación de aprendizaje externa. Su JSON personalizado no modifica un perfil de usuario, funciones, correo electrónico ni configuración de cuenta de ALM. Utilice nuevos UUID distintos y mantenga la asignación de agente a documento en la aplicación.

### Extremo 10: GET /agentes/perfil

**Propósito:** recuperar un documento de perfil o enumerar UUID de perfil para el agente proporcionado.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; El agente proporcionado debe coincidir con el llamador. |
| Administrador | `admin:xapi`; El agente proporcionado debe ser elegible en la cuenta. |
| Cuerpo de la solicitud | Sólo consulta: no hay cuerpo. |
| Paginación | No hay parámetros de página/desplazamiento/cursor. Omitir `profileId` para la lista de UUID. |
| Ordenación | Ningún parámetro de ordenación; no se base en el orden de listas. |
| Incluir | No se admite para ninguno de los roles; Solo respuesta de xAPI/documento sin formato. |
| Manejo de tarifas | No se ha establecido aquí una tasa numérica fija; use volúmenes delimitados y siga [instrucciones de limitación](#server-errors-and-throttling). |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `agent` | Sí | Agente registrado estringido JSON. |
| `profileId` | No | UUID. Presente: un documento. Ausente: enumera los UUID de perfil almacenados. |
| `since` | No | Filtro de fecha y hora ISO para listas de documentos: actualizado estrictamente después de este momento. No es un filtro de tiempo almacenado de instrucciones. |
| `X-Experience-API-Version` | Sí | `1.0.3`. |
| `Authorization` | Sí | Concesión de xAPI coincidente. |

**Solicitud de lista de limpieza:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D
```

**Respuesta de lista ilustrativa:**

```json
[
  "77153109-e065-48ab-aafb-98a88eecdc51"
]
```

Los valores de la matriz son UUID de perfil almacenados, no ID de agente o usuario. Una lista sin registros puede devolver `[]`.

**Recuperar el UUID devuelto:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
```

**Respuesta de documento ilustrativo:** `200 OK`, con el cuerpo del documento almacenado:

```json
{
  "schemaVersion": 1,
  "preferredLanguage": "en-US",
  "preferences": {
    "textSize": "large",
    "captions": true
  }
}
```

Un documento rellenado puede devolver `ETag`, `Last-Modified` y su `Content-Type` almacenado. Conservar la ETag exacta citada para un PUT custodiado posterior; no calcule una etiqueta a partir de una copia de JSON impresa correctamente. Las claves del documento están definidas por la aplicación: `schemaVersion` identifica su esquema; `preferredLanguage` es una preferencia de aplicación; `preferences.textSize` y `preferences.captions` configuran la aplicación externa, no ALM.

**Errores y advertencias:** parámetros de consulta desconocidos, fecha, versión o UUID no válidos pueden devolver `400`. Un UUID de documento válido pero que falta puede generar `200` sin cuerpo o encabezados de documento útiles; no intente el análisis JSON de un cuerpo vacío. Siga [comprobaciones de identidad](#identity-course-and-activity-checks) y [comprobaciones de contenido de perfil](#profile-preconditions-content-and-size). Errores de autenticación y concesión: consulte [permisos](#authentication-and-permissions). Un token v2 válido por sí solo no establece el acceso a xAPI.

### Extremo 11: PUT /agentes/perfil

**Propósito:** crear o actualizar un documento de perfil con una condición que ayuda a evitar sobrescrituras accidentales. Las actualizaciones exactas de `application/json` usan una combinación superficial de nivel superior.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; El agente proporcionado debe ser el llamador. |
| Administrador | `admin:xapi`; El agente proporcionado debe ser elegible en la cuenta. |
| Cuerpo de la solicitud | JSON del documento sin procesar; necesario. |
| Paginación | Ninguno. |
| Ordenación | Ninguno. |
| Incluir | No se admite para ninguno de los roles; Solo respuesta de xAPI/documento sin formato. |
| Manejo de tarifas | No se ha establecido aquí una tasa numérica fija; use volúmenes delimitados y siga [instrucciones de limitación](#server-errors-and-throttling). |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `agent` | Sí | Agente registrado estringido JSON. |
| `profileId` | Sí | UUID de documento nuevo para la creación; UUID de documento existente para una actualización. |
| `X-Experience-API-Version` | Sí | `1.0.3`. |
| `Content-Type` | Sí para este cuerpo | Exacto `application/json`. |
| `If-None-Match` | Uso para la creación | `*` solicita un tratamiento de solo creación. |
| `If-Match` | Usar para actualización | ETag entre comillas exactas de la GET del documento. Utilice la condición adecuada, no los valores calculados. |
| `Authorization` | Sí | Concesión de xAPI coincidente. |
| Documento JSON | Sí | El propio documento; no se requiere ningún sobre `content`. |

**Requisitos previos y reemplazos:** valida el agente y la función registrados. Reemplace el UUID de perfil por un nuevo UUID exclusivo para un nuevo documento; no reutilice un UUID asociado a un agente o perfil de actividad diferente. Esta configuración solo afecta al documento de la aplicación externa.

**Solicitud HTTP de solo creación:**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Content-Type: application/json
If-None-Match: *
Authorization: Bearer <access-token>
```

**JSON listo para pegar:**

```json
{
  "schemaVersion": 1,
  "preferredLanguage": "en-US",
  "preferences": {
    "textSize": "large",
    "captions": true
  }
}
```

**Respuesta:** `204 No Content`.

**Actualización protegida:** lee el documento, conserva exactamente la ETag actual y envía el documento deseado con `If-Match: <quoted-etag-from-get>` en lugar de la condición de solo creación. Los objetos anidados de la misma clave se reemplazarán, así que incluya todas las preferencias anidadas que desee mantener si actualiza `preferences`.

**Confirmar:** GET el mismo UUID de perfil de agente, compruebe las claves deseadas y cualquier clave de nivel superior conservada y conserve la nueva ETag.

**Errores y advertencias:** el PUT de documentos nuevos sin una condición puede devolver `400` con `expected etag not found`; un PUT de documento existente incondicional puede devolver `409` con `document conflict`; una etiqueta obsoleta o no coincidente o un destino existente de solo creación puede devolver `412` con `precondition match failed`. Otros errores de identidad/UUID/encabezado/contenido pueden devolver `400`. Sigue las [condiciones previas y el contenido del perfil](#profile-preconditions-content-and-size). Errores de autenticación y concesión: consulte [permisos](#authentication-and-permissions). Un token v2 válido por sí solo no establece el acceso a xAPI.

### Extremo 12: POST /agentes/perfil

**Propósito:** crear o actualizar el documento de perfil de la aplicación sin una condición de PUT protegida. Utilícelo únicamente cuando la aplicación haya elegido deliberadamente este comportamiento de concurrencia.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; El agente proporcionado debe ser el llamador. |
| Administrador | `admin:xapi`; El agente proporcionado debe ser elegible en la cuenta. |
| Cuerpo de la solicitud | JSON del documento sin procesar; necesario. Las claves de nivel superior se combinan superficial MIME JSON exactas. |
| Paginación | Ninguno. |
| Ordenación | Ninguno. |
| Incluir | No se admite para ninguno de los roles; Solo respuesta de xAPI/documento sin formato. |
| Manejo de tarifas | No se ha establecido aquí una tasa numérica fija; use volúmenes delimitados y siga [instrucciones de limitación](#server-errors-and-throttling). |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `agent` | Sí | Agente registrado estringido JSON. |
| `profileId` | Sí | UUID de este documento. |
| `X-Experience-API-Version` | Sí | `1.0.3`. |
| `Content-Type` | Sí para combinación JSON | Exacto `application/json`. |
| `Authorization` | Sí | Concesión de xAPI coincidente. |
| Cuerpo JSON | Sí | Teclas de documento para escribir. |
| Encabezados condicionales | No es un mecanismo de seguridad aquí | El POST no aplica los `If-Match` o `If-None-Match` proporcionados. Utilizar PUT para realizar una actualización protegida. |

**Requisitos previos y reemplazos:** elija el UUID de agente y documento registrado. Para la actualización de ejemplo, cree o lea primero el documento de la sección 11.2. Reemplace el valor de preferencia personalizado por uno admitido por su propia aplicación.

**Solicitud HTTP:**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**JSON listo para pegar:**

```json
{
  "preferredLanguage": "fr-FR"
}
```

**Respuesta:** `204 No Content`. `preferredLanguage` es una preferencia de aplicación externa personalizada, no la configuración regional del alumno de ALM. Con este MIME JSON exacto, los `schemaVersion` y `preferences` de nivel superior existentes permanecen cuando solo se proporciona `preferredLanguage`.

**Confirmar:** GET el documento y comprueba la nueva preferencia, además de las claves que deseabas conservar. Si no existiera ningún documento, el órgano presentado podrá ser el nuevo documento; no asuma un esquema de preferencias predeterminado creado por el servidor.

**Errores y advertencias:** El agente, UUID, versión, JSON no válidos o contenido JSON o no JSON incompatible pueden devolver `400`. No espere una protección ETag obsoleta del POST. Siga [comprobaciones de contenido/simultaneidad del perfil](#profile-preconditions-content-and-size). Errores de autenticación y concesión: consulte [permisos](#authentication-and-permissions). Un token v2 válido por sí solo no establece el acceso a xAPI.

### Extremo 13: DELETE /agentes/perfil

**Propósito:** quitar el documento de perfil de aplicación seleccionado. No elimina a un usuario de ALM ni borra el progreso del aprendizaje.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; El agente proporcionado debe ser el llamador. |
| Administrador | `admin:xapi`; El agente proporcionado debe ser elegible en la cuenta. |
| Cuerpo de la solicitud | Sólo consulta: no hay cuerpo. |
| Paginación | Ninguno. |
| Ordenación | Ninguno. |
| Incluir | No se admite para ninguno de los roles; Solo respuesta de xAPI/documento sin formato. |
| Manejo de tarifas | No se ha establecido aquí una tasa numérica fija; use volúmenes delimitados y siga [instrucciones de limitación](#server-errors-and-throttling). |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `agent` | Sí | Agente registrado estringido JSON. |
| `profileId` | Sí | UUID del documento que se va a quitar; obtenerlo de la lista/lectura de perfiles o de la asignación de la aplicación. |
| `X-Experience-API-Version` | Sí | `1.0.3`. |
| `Authorization` | Sí | Concesión de xAPI coincidente. |
| Encabezados condicionales | No aplicado | Confirme el UUID deseado antes de la eliminación. |

**Solicitud HTTP:**

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Respuesta:** `204 No Content`. Un UUID válido que ya falta puede producir el mismo éxito no operativo.

**Confirmar:** enumera los perfiles de agente y comprueba que el UUID previsto ya no está presente. Una GET de un solo documento posterior puede ser un `200` vacío, por lo que no es necesario un `404` para confirmar la eliminación.

**Errores y advertencias:** se omitió `profileId`, UUID/agente/versión mal formado o la identidad del agente no autorizado puede devolver `400`. No omita el UUID para intentar eliminar-todo y no confíe en los encabezados ETag del DELETE para la protección de la concurrencia. Siga [Comprobaciones de perfil](#profile-preconditions-content-and-size). Errores de autenticación y concesión: consulte [permisos](#authentication-and-permissions). Un token v2 válido por sí solo no establece el acceso a xAPI.

## Perfil de actividad

Los perfiles de actividad almacenan los metadatos de la aplicación compartidos de una actividad, como los objetivos de la aplicación externa y la duración estimada. No cambian el módulo Autor, los requisitos de finalización de cursos de ALM ni las calificaciones de los alumnos. El acceso a documentos con ámbito de cuenta es diferente de un perfil de agente específico del alumno.

Las solicitudes del perfil de actividad requieren un IRI de actividad absoluto con un esquema, como `https:` o `urn:`. Un identificador de módulo guardado sin un esquema se puede aceptar en una instrucción de finalización de módulo, pero no es válido para una solicitud de perfil de actividad. No anteponer un esquema sólo para pasar la validación: que crea una identidad de actividad diferente. Utilice un IRI de actividad absoluto diseñado adecuadamente para el flujo de trabajo del documento y manténgalo separado del identificador del módulo original.

### Extremo 14: GET /actividades/perfil

**Propósito:** recuperar un documento de perfil de actividad o enumerar sus UUID de documento almacenados.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; solicitud de documento Actividad con ámbito de cuenta. |
| Administrador | `admin:xapi`; solicitud de documento Actividad con ámbito de cuenta. |
| Cuerpo de la solicitud | Sólo consulta: no hay cuerpo. |
| Paginación | No hay parámetros de página, desplazamiento o cursor. Omitir `profileId` para la lista de UUID. |
| Ordenación | Ningún parámetro de ordenación; el pedido de listas no es una garantía. |
| Incluir | No se admite para ninguno de los roles; Solo respuesta de xAPI/documento sin formato. |
| Manejo de tarifas | No se ha establecido aquí una tasa numérica fija; use volúmenes delimitados y siga [instrucciones de limitación](#server-errors-and-throttling). |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `activityId` | Sí | IRI de actividad exacta del módulo/configuración de la aplicación o registro de actividad existente. |
| `profileId` | No | UUID para un único documento; omitir para una lista. |
| `since` | No | Hora de actualización del documento estrictamente posterior a la marca de tiempo ISO, para la recuperación de la lista. |
| `X-Experience-API-Version` | Sí | `1.0.3`. |
| `Authorization` | Sí | Concesión de xAPI coincidente. |

**Solicitud de lista de limpieza:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111
```

**Respuesta de lista ilustrativa:**

```json
[
  "314accc8-88d6-4f7b-8985-819170fc0a5b"
]
```

**Recuperar un documento de la lista:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
```

**Respuesta de documento ilustrativo:**

```json
{
  "schemaVersion": 1,
  "estimatedMinutes": 20,
  "difficulty": "introductory",
  "objectives": [
    "Identify safe operating steps",
    "Complete the safety assessment"
  ]
}
```

`schemaVersion`, `estimatedMinutes`, `difficulty` y `objectives` son su esquema de aplicación. `objectives` es una matriz de valores de texto. Estos no son identificadores de habilidades de ALM ni una forma de sobrescribir la duración del curso del autor. Una respuesta rellenada puede incluir el tipo MIME almacenado, ETag y Last-Modified; retener la ETag citada exacta para el PUT.

**Errores y advertencias:** las claves de consulta desconocidas o IRI/UUID/fecha/versión no válidas pueden devolver `400`; un UUID de documento válido que falta puede devolver un `200` vacío y una lista vacía puede devolver `[]`. Mantenga UUID independientes para los documentos independientes de agente/actividad y exija el acceso a los documentos en la aplicación circundante. Sigue [Comprobaciones de contenido del perfil](#profile-preconditions-content-and-size). Errores de autenticación y concesión: consulte [permisos](#authentication-and-permissions). Un token v2 válido por sí solo no establece el acceso a xAPI.

### Extremo 15: PUT /actividades/perfil

**Propósito:** crear o actualizar un documento de actividad compartido con una solicitud protegida. Las claves de nivel superior se combinan superficial MIME JSON exactas.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; solicitud de documento Actividad con ámbito de cuenta. |
| Administrador | `admin:xapi`; solicitud de documento Actividad con ámbito de cuenta. |
| Cuerpo de la solicitud | JSON del documento sin procesar; necesario. |
| Paginación | Ninguno. |
| Ordenación | Ninguno. |
| Incluir | No se admite para ninguno de los roles; Solo respuesta de xAPI/documento sin formato. |
| Manejo de tarifas | No se ha establecido aquí una tasa numérica fija; use volúmenes delimitados y siga [instrucciones de limitación](#server-errors-and-throttling). |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `activityId` | Sí | IRI de Actividad Exacta. |
| `profileId` | Sí | UUID nuevo para la creación; UUID de este documento para su actualización. |
| `X-Experience-API-Version` | Sí | `1.0.3`. |
| `Content-Type` | Sí para combinación JSON | Exacto `application/json`. |
| `If-None-Match` | Uso para la creación | `*` para el tratamiento de solo creación. |
| `If-Match` | Usar para actualización | ETag exactamente citado de GET. |
| `Authorization` | Sí | Concesión de xAPI coincidente. |
| Cuerpo JSON | Sí | El propio documento de aplicación. |

**Requisitos previos y reemplazos:** identifica la actividad, usa un nuevo UUID de perfil independiente para un nuevo documento y aprueba el esquema de metadatos personalizado en tu aplicación externa. Estas escrituras no son un flujo de trabajo de configuración de autor.

**Solicitud HTTP de solo creación:**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Content-Type: application/json
If-None-Match: *
Authorization: Bearer <access-token>
```

**JSON listo para pegar:**

```json
{
  "schemaVersion": 1,
  "estimatedMinutes": 20,
  "difficulty": "introductory",
  "objectives": [
    "Identify safe operating steps",
    "Complete the safety assessment"
  ]
}
```

**Respuesta:** `204 No Content`. Para una actualización, GET el documento actual y reemplace la condición de solo creación por su ETag entre comillas exacta `If-Match`.

**Confirmar:** GET el documento, compruebe los metadatos y las claves de nivel superior conservadas, y conserve la etiqueta ETag actualizada.

**Errores y advertencias:** el nuevo PUT sin una condición puede devolver `400` con `expected etag not found`; el PUT incondicional existente puede devolver `409` con `document conflict`; una etiqueta obsoleta o un destino de solo creación existente puede devolver `412` con `precondition match failed`. Un documento Activity de gran tamaño puede devolver `403`; el tamaño aplicable depende de la cuenta y no se debe inferir de otro extremo. Otros errores IRI/UUID/header/JSON pueden devolver `400`. Siga las [condiciones de perfil y comprobaciones de tamaño](#profile-preconditions-content-and-size). Errores de autenticación y concesión: consulte [permisos](#authentication-and-permissions). Un token v2 válido por sí solo no establece el acceso a xAPI.

### Extremo 16: POST /actividades/perfil

**Propósito:** escribir metadatos de la aplicación sin la condición protegida proporcionada por el PUT.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; solicitud de documento Actividad con ámbito de cuenta. |
| Administrador | `admin:xapi`; solicitud de documento Actividad con ámbito de cuenta. |
| Cuerpo de la solicitud | Documento JSON sin procesar; necesario. Las claves de nivel superior se combinan superficial MIME JSON exactas. |
| Paginación | Ninguno. |
| Ordenación | Ninguno. |
| Incluir | No se admite para ninguno de los roles; Solo respuesta de xAPI/documento sin formato. |
| Manejo de tarifas | No se ha establecido aquí una tasa numérica fija; use volúmenes delimitados y siga [instrucciones de limitación](#server-errors-and-throttling). |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `activityId` | Sí | IRI de Actividad Exacta. |
| `profileId` | Sí | UUID de este documento de aplicación. |
| `X-Experience-API-Version` | Sí | `1.0.3`. |
| `Content-Type` | Sí para combinación JSON | Exacto `application/json`. |
| `Authorization` | Sí | Concesión de xAPI coincidente. |
| Cuerpo JSON | Sí | Valores de documento personalizados. |
| Encabezados condicionales | No aplicado | Utilice PUT si la actualización necesita protección ETag. |

**Requisitos previos y reemplazos:** identifique primero la actividad y el UUID del documento. En este ejemplo, cree o lea el documento desde la sección 12.2; reemplace el valor personalizado de minutos estimados por el valor que la aplicación desea mostrar.

**Solicitud HTTP:**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**JSON listo para pegar:**

```json
{
  "estimatedMinutes": 25
}
```

**Respuesta:** `204 No Content`. Con MIME JSON exacto, otras claves de metadatos de nivel superior permanecen. Esta estimación personalizada no actualiza el tiempo de transcripción de ALM ni la duración del curso del autor.

**Confirmar:** GET el mismo documento y compruebe las claves estimadas y conservadas.

**Errores y advertencias:** IRI/UUID/version/JSON no válidos o los tipos de contenido no compatibles pueden devolver `400`; los datos de perfil de actividad de tamaño excesivo pueden devolver `403`. El POST no exige una condición ETag proporcionada. Siga [comprobaciones de tamaño/simultaneidad/contenido del perfil](#profile-preconditions-content-and-size). Errores de autenticación y concesión: consulte [permisos](#authentication-and-permissions). Un token v2 válido por sí solo no establece el acceso a xAPI.

### Extremo 17: DELETE /actividades/perfil

**Propósito:** quitar el documento de metadatos de la aplicación seleccionado sin eliminar una instrucción Activity, module, course o learning.

| Elemento | Regla |
| --- | --- |
| Administración | `learner:xapi`; solicitud de documento Actividad con ámbito de cuenta. |
| Administrador | `admin:xapi`; solicitud de documento Actividad con ámbito de cuenta. |
| Cuerpo de la solicitud | Sólo consulta: no hay cuerpo. |
| Paginación | Ninguno. |
| Ordenación | Ninguno. |
| Incluir | No se admite para ninguno de los roles; Solo respuesta de xAPI/documento sin formato. |
| Manejo de tarifas | No se ha establecido aquí una tasa numérica fija; use volúmenes delimitados y siga [instrucciones de limitación](#server-errors-and-throttling). |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| `activityId` | Sí | IRI de Actividad Exacta. |
| `profileId` | Sí | UUID de la lista/lectura del documento o de la asignación de la aplicación. |
| `X-Experience-API-Version` | Sí | `1.0.3`. |
| `Authorization` | Sí | Concesión de xAPI coincidente. |
| Encabezados condicionales | No aplicado | Compruebe el documento deseado antes de eliminarlo. |

**Solicitud HTTP:**

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Respuesta:** `204 No Content`, incluido un no operativo para un UUID válido que ya falta.

**Confirmar:** enumera los perfiles de actividad y confirma que el UUID seleccionado está ausente. Una lectura individual puede devolver un `200` vacío después de la eliminación.

**Errores y advertencias:** UUID que falta o está mal formado, versión/IRI no válida o procesamiento de solicitudes puede devolver `400`. No omita `profileId` para intentar una acción de eliminar todo. No se exige un encabezado condicional. Siga [Comprobaciones de perfil](#profile-preconditions-content-and-size). Errores de autenticación y concesión: consulte [permisos](#authentication-and-permissions). Un token v2 válido por sí solo no establece el acceso a xAPI.

## Acerca de

### Extremo 18: GET /acerca de

**Propósito:** descubrir la versión de xAPI admitida por el LRS. No se trata de una lectura de detalles de actividad ni de una prueba de permiso de token.

| Elemento | Regla |
| --- | --- |
| Administración | No se requieren datos específicos del alumno ni la asignación de alumno para esta respuesta de versión pública. |
| Administrador | No se requieren datos específicos del administrador ni permisos de administrador para esta respuesta de versión pública. |
| Cuerpo de la solicitud | Sólo consulta: no hay cuerpo. |
| Paginación | Ninguno. |
| Ordenación | Ninguno. |
| Incluir | No se admite para ninguno de los roles; Solo respuesta de xAPI/documento sin formato. |
| Manejo de tarifas | No se ha establecido aquí una tasa numérica fija; use volúmenes delimitados y siga [instrucciones de limitación](#server-errors-and-throttling). |

| Parámetro/encabezado | Obligatorio | Propósito |
| --- | --- | --- |
| Parámetros de consulta | Ninguno | No se necesita ningún identificador o filtro. |
| `X-Experience-API-Version` | No para Acerca de | La detección de versiones no requiere adivinar primero la versión. |
| `Authorization` | No para esta respuesta de versión | Una respuesta de Acerca de correcta no autoriza solicitudes de xAPI protegidas. |
| `Accept` | Recomendado | `application/json`. |

**Solicitud HTTP:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/about
Accept: application/json
```

**Respuesta:** `200 OK`:

```json
{
  "version": [
    "1.0.3"
  ]
}
```

`version` es una matriz de cadenas de versión de xAPI admitidas, no una sola cadena, UUID de instrucción o versión principal de API de ALM. No se requiere una respuesta con forma de instrucción, un gráfico `included` o un encabezado de versión devuelto para analizar esta respuesta.

**Confirmar:** utiliza la versión compatible notificada para el encabezado de la versión de solicitud protegida y, a continuación, verifica la concesión real de xAPI mediante una lectura protegida.

**Errores y advertencias:** errores de extremo, red o servidor son independientes de la autorización del alumno. Compruebe la URL de LRS de la cuenta y la disponibilidad del servicio mediante [instrucciones de error del servidor](#server-errors-and-throttling). Los filtros adicionales no añaden recursos relacionados ni expanden Acerca de en información de cuenta/actividad.

## Navegación de respuestas e incluir soporte

### Incluir soporte para cada operación y función

Las instrucciones xAPI contienen sus propias estructuras de actor, verbo, objeto, resultado y contexto. Los perfiles devuelven un documento o una lista de UUID. Estos no son gráficos de relaciones de la versión 2, y al agregar `include` no se recupera un curso, usuario o inscripción de ALM con la respuesta xAPI.

| Operación | El alumno incluye | El administrador incluye | Familia de respuesta correcta |
| --- | --- | --- | --- |
| POST /statement | No admitido | No admitido | Normalmente conjunto UUID; el control de registros existentes no puede devolver ningún cuerpo. |
| PUT /statement | No admitido | No admitido | 204 sin cuerpo. |
| GET/instrucciones | No admitido | No admitido | Una instrucción o una colección `statements` con `more` opcional. |
| GET/agentes | No admitido | No admitido | Objeto Person; matrices de nombres e identidades. |
| GET/actividades | No admitido | No admitido | Objeto Activity. |
| GET /agentes/perfil | No admitido | No admitido | Documento RAW o lista de UUID. |
| PUT /agentes/perfil | No admitido | No admitido | 204 sin cuerpo, o un error. |
| POST /agentes/perfil | No admitido | No admitido | 204 sin cuerpo, o un error. |
| DELETE /agentes/perfil | No admitido | No admitido | 204 sin cuerpo, o un error. |
| GET /actividades/perfil | No admitido | No admitido | Documento RAW o lista de UUID. |
| PUT /actividades/perfil | No admitido | No admitido | 204 sin cuerpo, o un error. |
| POST /actividades/perfil | No admitido | No admitido | 204 sin cuerpo, o un error. |
| DELETE /actividades/perfil | No admitido | No admitido | 204 sin cuerpo, o un error. |
| GET /actividades/estado | No admitido | No admitido | Documento de estado sin formato o lista de UUID coincidente. |
| PUT /actividades/estado | No admitido | No admitido | 204 sin cuerpo; un UUID de estado existente puede entrar en conflicto. |
| POST /actividades/estado | No admitido | No admitido | 204 sin cuerpo después de escribir un documento. |
| DELETE /actividades/estado | No admitido | No admitido | 204 sin cuerpo; El ámbito difiere cuando se omite stateId. |
| GET /acerca de | No admitido | No admitido | Matriz `version`. |

Para los extremos de GET xAPI con una lista blanca de consultas definida, un parámetro `include` desconocido puede devolver `400`. La ausencia de una función include no implica que el recurso ALM correspondiente no exista. Recupere ese recurso mediante un extremo v2 autorizado por separado.

### Descubra el módulo IRI hasta la versión 2

Este flujo de trabajo de soporte usa **v2**, no la base de xAPI. **Alumno:** `learner:read`, para un curso accesible. **Administrador:** `admin:read`, para el curso de la cuenta. Mantenga la misma región de cuenta y verifique ambos contextos por separado.

Los siguientes ID son ilustrativos. Los ID de usuario devueltos para su cuenta; no cree una inscripción real o un recurso de módulo concatenando estos segmentos de ejemplo. El JSON mostrado se abrevia como las teclas de navegación; se omiten los campos de respuesta no relacionados.

**Paso 1: leer el curso sin incluir.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001
Accept: application/vnd.api+json
Authorization: Bearer <v2-access-token>
```

**Respuesta abreviada:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  }
}
```

Lea `data.id` y `data.type`. `data.attributes.loType` describe el objeto de aprendizaje ALM. `data.relationships.instances.data` es una matriz de objetos de vinculación: cada uno tiene un `id` y un `type`. Esto es vinculación, no los datos de instancia completos.

**Paso 2: incluir las instancias.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances
```

**Respuesta abreviada:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    }
  ]
}
```

Busque el objeto incluido cuyo **tipo e id. coincidan** con el vínculo de la instancia deseada. No elija el primer elemento de `included` ni coincida solo con `id`. Lea la instancia `relationships.loResources.data` para descubrir sus recursos de módulo.

**Paso 3: expanda la ruta de acceso del módulo anidado.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances.loResources
```

**Respuesta abreviada:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "resourceSubType": "XAPI"
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1_resource",
              "type": "resource"
            }
          ]
        }
      }
    }
  ]
}
```

Coincidir con la vinculación de módulo mediante `(type, id)`. Para un módulo de actividad de xAPI, inspeccione los atributos de módulo devueltos para `resourceType: Activity` y `resourceSubType: XAPI`. Lea su `relationships.resources.data`, que se vincula al recurso real. Un atributo es un valor del objeto; una relación es un vínculo a otro recurso.

**Paso 4: expanda al recurso y copie el IRI de actividad.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances.loResources.resources
```

**Respuesta abreviada:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "resourceSubType": "XAPI"
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1_resource",
              "type": "resource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1_resource",
      "type": "resource",
      "attributes": {
        "contentType": "Activity",
        "location": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111"
      }
    }
  ]
}
```

Seguir la misma coincidencia de `(type, id)` de instancia de curso a módulo a recurso. En el recurso coincidente, lea **`attributes.location`** y compárelo con el IRI del módulo xAPI de autor guardado. Ese es el valor que se va a usar como actividad de instrucción de finalización `object.id` o como `activity`/`activityId` en la consulta xAPI correspondiente. Un recurso `id` no puede sustituir a `location`.

Una ruta de inclusión de puntos es una ruta de desplazamiento en la versión 2; no es un filtro xAPI. Los datos relacionados pueden no estar disponibles o estar ausentes debido a la configuración del recurso, la cuenta, el rol o la vista solicitada. La falta de vinculación no demuestra que un objeto nunca existió. Los datos incluidos vacíos o que faltan no autorizan al llamador a utilizar otro token de función ni a fabricar un IRI.

### Leer el JSON de xAPI nativo correctamente

| Respuesta | Dónde leer | Regla de identidad/navegación |
| --- | --- | --- |
| Declaración del POST | Matriz UUID de nivel superior | Cada valor es una identidad de instrucción; úselo como `statementId` en una lectura autorizada por separado. |
| GET de instrucción única | Nivel superior `id`, `actor`, `verb`, `object`, `result`, `context` | No hay envoltorio `data`. Lea el `object.objectType` real antes de interpretar `object.id`. |
| Recopilación de instrucciones | `statements[]` y `more` opcional | Lea cada instrucción raw. Seguir la continuación devuelta; no se requiere ningún gráfico v2 `links.next` o `included`. |
| Objeto Activity | `id`, `objectType`, opcional `definition` | La identificación es un IRI. La definición contiene asignaciones de idioma y datos opcionales de interacción/extensión. |
| Objeto Agent | `objectType`, `mbox`, opcional `name` | IFI de buzón para extractos de alumnos; no es un ID de usuario numérico de ALM. |
| Objeto StatementRef | `objectType: StatementRef`, `id` | El ID es un UUID de sentencia, no un IRI de actividad. |
| Objeto SubStatement | `objectType: SubStatement`, `actor`, `verb`, `object` | Instrucción incrustada; no hay ningún ID de registro LRS independiente. |
| Persona GET/agentes | `objectType: Person`, matrices como `name` y `mbox` | Información combinada, no un agente con propiedades de identidad escalares. |
| Lista de ID de perfil | Matriz UUID de nivel superior | Busque y conserve el UUID del documento de aplicación deseado. |
| Documento de perfil | Cuerpo más `Content-Type` almacenado, ETag y Last-Modified cuando se rellena | Analice según MIME y su esquema. Un 200 puede estar vacío. |
| Lista de UUID de estado | Matriz UUID de nivel superior | Utilice la lista correcta de agente/actividad/registro y la asignación de la aplicación; no hay unión de tipo/identificador JSON:API. |
| Documento de estado | Cuerpo sin formato más tipo de contenido, ETag y última modificación cuando se rellenan | Esquema definido por la aplicación. Si está vacío, 200 puede significar que no hay ningún documento. Los valores de identidad de consulta no son campos envolventes de cuerpo. |
| Acerca de | `version[]` | Sólo cadenas de versión admitidas. |

Para un objeto de instrucción con forma de actividad sin un tipo de objeto explícito, utilice la interpretación Actividad. Para los objetos Agent y Group, la identidad puede utilizar campos de buzón y miembros en lugar de un ID de actividad. No intente una unión universal `(type, id)` en estos modelos nativos de xAPI: la regla `(type, id)` se aplica al gráfico de relaciones de la versión 2 auxiliar.

Las propiedades opcionales pueden estar ausentes. No se puede equiparar la ausencia de `result.success` con un error, la ausencia de `result.completion` con un comando para restablecer el progreso o la ausencia de `definition` con un Id. de actividad no válido. Lea la respuesta real y conserve las claves de extensión desconocidas para su aplicación al archivar un registro completo.

## Errores y solución de problemas

Utilice el estado HTTP, el tipo de contenido de respuesta, el mensaje disponible y la operación o función a la que se llama. Algunos errores no tienen cuerpo y algunos mensajes son texto sin formato. No es necesario que todos los errores coincidan con una matriz v2 `errors` o que tengan un código de error xAPI con nombre universal. Censurar valores de autorización, información personal, direcciones URL protegidas y detalles de diagnóstico antes de compartir un error.

Cada una de las condiciones que se indican a continuación apunta a un procedimiento solicitado con el propietario responsable de la integración/interfaz de usuario.

| Condición | HTTP/status o mensaje disponible | Procedimiento ordenado |
| --- | --- | --- |
| Falta la autorización, ha caducado o no está aprobada | 401; un error de concesión puede indicar `Approved scopes doesn't have permission to access this resource`. | [Autenticación y permisos de 15.1](#authentication-and-permissions). |
| Versión de xAPI incorrecta o falta un encabezado obligatorio | 400, posiblemente cuerpo vacío. | [15.2 Formato de solicitud](#headers-query-values-and-json). |
| Clave de consulta desconocida, parámetro de página/inclusión/ordenación de la versión 2 o filtros de ID único incompatibles | 400, posiblemente cuerpo vacío. | [15.2 Formato de solicitud](#headers-query-values-and-json). |
| JSON incorrecto, tipo de valor incorrecto, clave de extensión no válida, etiqueta de idioma, puntuación o duración | 400, posiblemente cuerpo vacío. | [15.2 Formato de solicitud](#headers-query-values-and-json). |
| Descoincidencia de agente o actor de alumno desconocido/no elegible | 400; Los GET y agentes pueden devolver `{}` si se produce un error. | [15.3 Identidad/configuración](#identity-course-and-activity-checks). |
| Actividad no almacenada para la cuenta | 404. | [15.3 Identidad/configuración](#identity-course-and-activity-checks). |
| Falta el UUID de instrucción, no es válido o no se encuentra | La entrada no válida puede devolver 400; un registro normal inexistente puede devolver 404. | [ID y duplicados de 15.4](#statement-ids-duplicates-and-voiding). |
| El ID del cuerpo del PUT difiere del ID de instrucción de la consulta o se producen ID duplicados dentro de un lote | 400. | [ID y duplicados de 15.4](#statement-ids-duplicates-and-voiding). |
| El UUID existente entra en conflicto con la instrucción enviada | 409, normalmente sin respuesta de declaración rellenada. | [ID y duplicados de 15.4](#statement-ids-duplicates-and-voiding). |
| Método incorrecto de lectura de una lectura anulada original o restringida de un alumno anulada | La lectura anulada de ID normal puede devolver 404; las lecturas anuladas no válidas/restringidas pueden devolver 400. | [15.4 Anulación](#statement-ids-duplicates-and-voiding). |
| El PUT de nuevo perfil no tiene ninguna condición | 400; Se puede devolver `expected etag not found`. | [15.5 Condiciones previas del perfil](#profile-preconditions-content-and-size). |
| El PUT de perfil existente no tiene ninguna condición | 409; Se puede devolver `document conflict`. | [15.5 Condiciones previas del perfil](#profile-preconditions-content-and-size). |
| El perfil If-Match es obsoleto o el destino de solo creación ya existe | 412; Se puede devolver `precondition match failed`. | [15.5 Condiciones previas del perfil](#profile-preconditions-content-and-size). |
| El tipo de contenido UUID/JSON/de perfil no es válido o el DELETE omitió su UUID | 400. | [Contenido del perfil 15.5](#profile-preconditions-content-and-size). |
| Perfil de actividad grande | 403; un mensaje de rechazo de tamaño puede mencionar contenido superior a 1 MB. Confirmar el límite de cuenta real aplicable en lugar de tratar esa redacción como un umbral universal. | [15.5 Tamaño de perfil](#profile-preconditions-content-and-size). |
| Error de procesamiento del servidor | 500 u otro error de servicio. | [15.6 Errores de servidor](#server-errors-and-throttling). |
| Limitación de solicitudes, cuando se devuelve | 429; siga Retry-After cuando se suministre. | [Limitación de 15.6](#server-errors-and-throttling). |
| Instrucción almacenada pero módulo/curso no completado | Puede ser un éxito HTTP, no un sobre de error. | [15.3 Identidad/configuración](#identity-course-and-activity-checks). |
| El PUT de estado reutiliza un UUID existente | 409; se puede devolver texto de documento existente. | [Solución de problemas de estado](#state-errors-and-troubleshooting); usar POST para una actualización de documento conocida. |
| La consulta de identidad de estado, UUID, cuerpo, MIME o lista no es válida | 400, a menudo vacíos. | [Solución de problemas de estado](#state-errors-and-troubleshooting); ninguna configuración de IU corrige errores de formato. |
| El DELETE de estado omite o vacía stateId | Puede producirse una eliminación de colección, no un reintento de un solo documento. | Confirme el ámbito deseado y la aprobación en [DELETE de estado](#endpoint-9-delete-activitiesstate) antes de enviar. |
| Resultado vacío correcto | La consulta de instrucciones puede tener `statements: []`; Las listas de perfiles o estados pueden ser `[]`; un único documento que falta puede ser un 200 vacío; El DELETE de un UUID que falta puede ser 204. | Compruebe las formas de respuesta esperada antes de aplicar un procedimiento de error. |

Un error de autorización abreviado, con diagnósticos confidenciales omitidos, puede tener el siguiente aspecto:

```json
{
  "status": "UNAUTHORIZED",
  "title": "Execution Error",
  "source": {
    "info": "Approved scopes doesn't have permission to access this resource"
  }
}
```

`status` describe el resultado de la autorización, `title` describe la respuesta y `source.info` explica el error de concesión. No copie ni comparta un token o una dirección URL de diagnóstico de la respuesta completa.

### Autenticación y permisos

**Propietario:** desarrollador de integración para el control de solicitudes/tokens; Administrador de integración para permisos de aplicaciones. Un autor no puede reparar una concesión de OAuth cambiando un módulo.

1. Confirme que la solicitud utiliza la URL de LRS regional correcta y un token de portador actual, sin espacios en blanco accidentales ni credenciales de cuenta alternativa.
2. Confirme que el rol del token efectivo sea el alumno o el administrador previsto. Un selector de funciones o una función de IU de administrador no es prueba de un ámbito de xAPI concedido.
3. **IU de administración de integración:** abra **Aplicaciones**, seleccione la integración y compruebe el permiso de lectura/escritura de xAPI específico de la función. No sustituir una concesión solo para la versión 2.
4. Completar el flujo de autorización aprobado para `learner:xapi` o `admin:xapi`; obtener y verificar las credenciales adecuadas. No suponga que una actualización agrega una concesión que falta.
5. Vuelva a intentar una pequeña GET protegida antes de enviar una finalización o escritura de un documento. Si sigue fallando, comparta solo un estado/mensaje censurado y la operación/función con su propietario de asistencia técnica.

### Encabezados, valores de consulta y JSON

**Propietario:** desarrollador de integración. No hay ninguna configuración de IU de administrador o autor que corrija JSON mal formado, una consulta codificada incorrectamente, un encabezado de versión incorrecto o un tipo de valor no válido.

1. Haga coincidir el método HTTP, la ruta de xAPI, el encabezado de versión requerido y la familia de cuerpos con la tabla de extremos. Mantenga los encabezados estándar en ejemplos abreviados de GET.
2. Quite las claves de consulta desconocidas, incluidas la versión 2 `page[...]`, `sort`, `ids` y `include`. Para un único Id. de instrucción, quite los filtros de colección y no proporcione los Id. normales y anulados.
3. Compruebe que el JSON del agente está codificado en URL una vez. Compruebe los UUID, las fechas y horas, los límites de página positivos y los valores booleanos en la tabla de parámetros.
4. Validar sintaxis JSON y tipos de valor: `object` en lugar de un sobre fabricado; finalización/éxito booleano; puntuaciones numéricas; conjuntos para conjuntos; asignar valores de idioma como cadenas. Omitir valores opcionales desconocidos en lugar de insertar valores nulos en los campos Instrucción ordinarios.
5. Comprobar límites de puntuación e intervalo escalado; usar una duración ISO transcurrida como `PT12M30S`; utilice IRI completos para las claves de extensión y el tipo de valor JSON deseado.
6. Vuelva a intentar sólo la solicitud corregida. Si ya se ha aceptado una escritura, compruebe su UUID original antes de volver a enviarla.

### Comprobaciones de identidad, curso y actividad

**Propietarios:** Administrador para alumnos registrados e inscripción; Autor del módulo IRI y publicación; desarrollador de integración para identidades de solicitud coincidentes.

1. **IU de administrador > Usuarios > Internos/Externos:** confirma que el buzón pertenece al alumno registrado y apto de esta cuenta. No utilice un correo electrónico de prueba no relacionado ni un usuario de otra cuenta.
2. Compare el buzón con el titular efectivo del token para una llamada de alumno. Compruebe también las identidades de los agentes en las posiciones opcionales de instructor/equipo/objeto; la adición de contexto no omite la validación de identidad.
3. **IU de autor > curso > Módulo de actividad:** confirme el IRI del módulo xAPI guardado, el tipo de módulo xAPI y la publicación. Copie el IRI exactamente en lugar de utilizar un ID de recurso compuesto o la URL de inicio externo sin marcar.
4. **Flujo de trabajo de inscripción/curso de administración:** verifica la inscripción de alumnos prevista y la instancia del curso, especialmente cuando hay varias instancias o cursos recurrentes involucrados. El UUID de registro no es un selector de instancias automático. Cuando el alumno tenga una inscripción principal y otra adicional, envíe la extensión `courseInstanceId`; consulte [6.11 Alumnos con más de una inscripción en un curso](#learners-with-more-than-one-enrollment-in-a-course).
5. Lea la Declaración almacenada, compare su actor/IRI/resultado, y luego compruebe el módulo y otros requisitos de finalización del curso. Un registro LRS válido puede seguir siendo un registro informativo si no se resuelve la asignación de ALM.
6. Para la actividad 404, confirme que se ha registrado una actividad relevante en esta cuenta. La publicación del módulo por sí sola no es prueba de que exista el detalle de actividad de LRS.
7. Para notificar las diferencias, solicite al administrador que compare el informe de actividad de xAPI y la transcripción del alumno para el período correcto. Compruebe los valores escaled/raw/max proporcionados antes de cambiar cualquier configuración de autor.

### Id. de instrucciones, duplicados y anulaciones

**Propietario:** desarrollador de integración; El administrador/propietario de asistencia solo puede usar el flujo de trabajo de corrección de progreso de ALM aprobado por separado. No hay ninguna configuración de interfaz de usuario que repare un UUID de instrucción mal formado o reutilizado.

1. Recupere el UUID deseado de la respuesta original del POST, una instrucción recuperada previamente o el diario de eventos original. No lo cree a partir de un curso, usuario o ID de inscripción.
2. Para PUT, compare un cuerpo opcional `id` con la consulta `statementId`. Para un lote, elimine los ID duplicados dentro de esa solicitud.
3. Si ya existe un UUID de evento, recupere el original autorizado y compare el evento deseado. No utilice PUT para editar el evento almacenado y no vuelva a intentar el mismo evento con un nuevo UUID simplemente para evitar un conflicto.
4. Después de un tiempo de espera ambiguo, un lote mixto o una respuesta del POST 204, compruebe todos los UUID originales deseados antes de decidir qué debe presentarse.
5. Para un original anulado, distinga su UUID del nuevo UUID de la declaración de anulación. No lo solicite con el filtro normal `statementId`. La recuperación anulada por el administrador usa `voidedStatementId`; las lecturas del alumno que utilizan ese filtro están restringidas.
6. **IU de administrador/autor:** ninguna configuración de módulo anula una instrucción o cambia el UUID. Si es necesario corregir el progreso de ALM, coordine el flujo de trabajo administrativo que se admite por separado; al anular un registro no se deshacen los efectos de aprendizaje ya procesados.

### Condiciones previas, contenido y tamaño del perfil

**Propietario:** desarrollador de integración para identidad de documento, esquema, contenido y simultaneidad; Administrador de integración para las concesiones de acceso; Compatibilidad con ALM para el límite de tamaño de servicio aplicable. Estos documentos no son la configuración del curso de autor.

1. Obtenga el UUID de la lista de perfiles prevista o de la asignación de la aplicación. Manténgalo distinto de cualquier otro documento independiente de agente/actividad. Confirme el contexto y el permiso del agente/actividad antes de actualizar o eliminar.
2. Para la creación, envíe un nuevo UUID con `If-None-Match: *`. Para un PUT de documento existente, GET el documento actual y copie su ETag entre comillas exacta en `If-Match`.
3. En la resolución 409/412, vuelva a leer el documento y concilie los cambios previstos. No descarte la condición previa simplemente para forzar una sobreescritura. El POST y el DELETE no aplican la condición anunciada, por lo que debe utilizar un PUT protegido cuando sea necesario.
4. Usar el `Content-Type: application/json` exacto para una combinación de objetos JSON. No cambie entre JSON y otros tipos de contenido de forma involuntaria. Incluya todo el contenido de objeto/matriz anidados al reemplazar esa clave de nivel superior.
5. En el caso de un perfil de actividad de gran tamaño, elimine el contenido innecesario o divida el diseño de la aplicación en documentos independientes adecuados con UUID distintos. Solicite al Soporte de ALM que confirme el límite de la cuenta; un campo de IU de administrador/autor no anula un rechazo del tamaño de carga de servicio.
6. Para obtener una GET correcta vacía, controle un documento que falta en lugar de analizar un cuerpo JSON inexistente. En el caso del DELETE, conserve el UUID necesario y confirme su eliminación en la lista.
7. **IU del administrador de integración:** compruebe los permisos de las aplicaciones solo si el error es un problema de autorización o concesión. No considere un cambio de token como la solución para JSON no válido o una ETag obsoleta.

### Errores de servidor y limitación

**Propietario:** desarrollador de integración para la disciplina de reintento; Administrador de integración para la coordinación de soporte; Compatibilidad con ALM para errores persistentes del servicio o preguntas sobre el límite de la cuenta. No hay ninguna corrección de IU de autor para un error del servidor.

1. Registre el estado HTTP, la operación, la hora y cualquier identificador de correlación seguro; censurar tokens, registros personales y direcciones URL de diagnóstico protegidas.
2. Si una respuesta de tasa incluye Reintentar después, se debe respetar. De lo contrario, utilice un retroceso limitado y reduzca el volumen de solicitudes paralelas en lugar de repetirlo inmediatamente.
3. Reintentar lee cuando sea apropiado. Para una escritura, lea/compruebe primero el UUID original o el estado del documento para evitar crear otro evento de aprendizaje o aplicar una duración dos veces.
4. Conserva el mismo UUID de evento y la carga útil prevista para un reintento justificado. No vuelva a intentar 400, 409 o 412 como si fueran errores temporales del servidor.
5. Si los errores persisten, solicite al administrador de integración que coordine con el soporte de ALM. Proporcione la operación/función/estado censurada y los hechos de configuración relevantes, no las credenciales.

## Flujos de trabajo comunes y comprobaciones de inicio

### Completar un módulo y, a continuación, recuperar el registro e informar de él

1. El administrador de integración aprueba la concesión de xAPI específica de la función; El autor publica el módulo xAPI; El administrador inscribe al alumno de prueba.
2. Descubra el IRI del módulo actual exacto y el buzón del alumno registrado mediante el flujo de trabajo de configuración/lectura autorizado.
3. POST la muestra de finalización una vez, con sus valores reales. Mantenga el UUID del evento devuelto.
4. GET la instrucción exacta y confirme el resultado de la entrada más los metadatos de almacenamiento generados.
5. Confirme el resultado del módulo y los requisitos restantes del curso y, a continuación, genere el informe de actividad de Admin xAPI.
6. Archivar el registro según su política de retención y privacidad.

### Grabar una interacción más sofisticada de nivel de pregunta

Utilice un IRI de actividad independiente para una pregunta distinta. El identificador de esa pregunta y los ID de opción local que se indican a continuación los define su proveedor de actividad; ningún extremo de ALM los emite automáticamente. No reemplace todo el módulo IRI por una pregunta IRI y suponga que la finalización del módulo seguirá estando asignada.

**Método y ruta:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`. **Permiso:** alumno `learner:xapi` con el buzón del llamador o administrador `admin:xapi` con un agente de cuenta elegible. **Requisitos previos:** autorización xAPI aprobada, agente registrado y un esquema de pregunta/respuesta acordado. Reemplace el UUID de evento, el buzón, el IRI de pregunta, las opciones y la marca de tiempo.

**JSON listo para pegar:**

```json
{
  "id": "6f7cf43d-2907-4f77-a6e8-bc7b4fab2e44",
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/answered",
    "display": {
      "en-US": "answered"
    }
  },
  "object": {
    "id": "https://example.com/xapi/activities/safety-check-question-1",
    "objectType": "Activity",
    "definition": {
      "name": {
        "en-US": "Safety check"
      },
      "type": "http://adlnet.gov/expapi/activities/cmi.interaction",
      "interactionType": "choice",
      "correctResponsesPattern": [
        "stop"
      ],
      "choices": [
        {
          "id": "stop",
          "description": {
            "en-US": "Stop and complete the safety check"
          }
        },
        {
          "id": "continue",
          "description": {
            "en-US": "Continue without checking"
          }
        }
      ]
    }
  },
  "result": {
    "response": "stop",
    "success": true,
    "duration": "PT8S"
  },
  "timestamp": "2026-01-15T10:20:00.000Z"
}
```

`answered` identifica la acción; `definition.type` identifica una actividad de interacción; `interactionType: choice` selecciona el formato de opción; `correctResponsesPattern` muestra las cadenas de respuesta locales correctas; `choices` define la opción `id` y el mapa de idioma `description`; `result.response: stop` es el Id. local real seleccionado. `success: true` describe ese resultado de respuesta y `duration: PT8S` es de ocho segundos. Ninguno de estos ID de opción es un ID de usuario de declaración UUID o ALM.

**Confirmar:** Mantenga el nuevo UUID y GET el registro exacto. Compruebe la respuesta elegida y la definición de la interacción. Este es un registro de aprendizaje detallado, no una solicitud de creación de cursos ni una garantía de que ALM cree las correspondientes columnas de preguntas o informes de pruebas.

### Agregar metadatos personalizados sin inventar una instrucción de gradación

1. Reutilizar el diseño de finalización ampliado para un evento real; elija solo las propiedades relevantes.
2. Coloca los metadatos de contenido en `object.definition.extensions`, las circunstancias en `context.extensions` y las métricas de resultados en `result.extensions`.
3. Utilice claves IRI aprobadas y formas de valor JSON estables y documentadas. Prefiera los campos de contexto/resultado estándar cuando ya expresen el significado.
4. Confirme los valores y claves almacenados exactos con la GET de instrucciones. Usa la lógica de creación de informes descendente para tus métricas personalizadas en lugar de suponer que ALM expone cada clave como una columna de filtro, puntuación, aptitud o transcripción.

### Mantener perfiles de aplicación

1. Seleccione el agente o la familia de perfiles de actividad adecuada. No utilice ninguno de los dos como punto final de configuración de curso/usuario de ALM no documentado.
2. Generar un UUID de perfil independiente para un documento; mantenga la asignación en la aplicación.
3. Crear con PUT y `If-None-Match: *`; GET y conservar la ETag actual.
4. Para una actualización, use PUT con la `If-Match` actual exacta y las claves JSON previstas. Concilie objetos o matrices anidados antes de reemplazar su clave de nivel superior.
5. para confirmar el nuevo contenido y ETag. Utilice POST sólo si la aplicación acepta intencionadamente la combinación sin protección.
6. Elimine solo el UUID deseado y, a continuación, compruebe la lista de perfiles correspondiente.

### Anular un registro de aprendizaje incorrecto sin asumir un restablecimiento del progreso

Un registro de anulación invalida un registro de aprendizaje anterior; no es un reinicio del módulo ALM. Utilice esta opción solo en un flujo de trabajo de corrección aprobado. Una instrucción no puede anularse a sí misma ni anular una instrucción que sea en sí misma una instrucción anulatoria. Se siguen aplicando las comprobaciones de propiedad del alumno.

**Método y ruta:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`. **Permiso:** `learner:xapi` para una corrección autorizada del registro del llamador, o `admin:xapi` para una corrección de cuenta autorizada. **Requisitos previos:** recupere el original mediante una GET de declaración autorizada, confirme su UUID y propiedad reales, y acuerde el proceso de corrección de progreso de ALM independiente si es necesario. Sustituya ambos UUID: el nivel superior `id` es nuevo; `object.id` es el UUID de registro original.

**JSON listo para pegar:**

```json
{
  "id": "07d5420b-22cb-4d55-9d42-a8b6d5ff3f42",
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/voided",
    "display": {
      "en-US": "voided"
    }
  },
  "object": {
    "objectType": "StatementRef",
    "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16"
  }
}
```

La acción es ADL `voided`. El objeto es `StatementRef`: su `id` es el UUID de destino existente, no el módulo IRI. El nuevo UUID de nivel superior identifica el registro de corrección.

**Confirmar:** conserve el nuevo UUID y lea el registro de anulación. Para una comprobación de administrador autorizada del original, utilice:

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?voidedStatementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
```

No utilice esa lectura anulada de estilo de administrador como una llamada de alumno sin restricciones. No suponga que la anulación revierte las puntuaciones de ALM, el tiempo de aprendizaje, la finalización, las insignias u otros efectos procesados. Coordine cualquier corrección de progreso necesaria con el administrador mediante el flujo de trabajo admitido por separado.

### Iniciar lista de comprobación

- Compruebe la región exacta de la cuenta, la URL de LRS, la versión de xAPI y las asignaciones efectivas de alumno/administrador.
- Probar cada función por separado; no inferir la visibilidad del alumno de una respuesta del administrador.
- Compruebe el IRI del módulo guardado, el buzón del alumno, la inscripción y la instancia de curso prevista.
- Para los cursos que permiten varias inscripciones, envíe la extensión numérica `courseInstanceId` y confirme el resultado en la inscripción de la instancia deseada.
- Mantener UUID de evento para reintentos y reconciliación; mantenga los UUID de perfil distintos para los documentos independientes.
- Usar semántica de puntuación real: finalización frente a éxito, límites brutos frente a umbral de aprobado, puntuación escalada proporcionada frente a suposiciones derivadas.
- Valide formas de JSON, codificación de consulta, mapas de idioma, cadenas de duración y clave/valor de extensión.
- Confirme el resultado tanto en el registro de extracto exacto como en el flujo de trabajo pertinente del módulo/curso de ALM.
- Verifique el manejo de cuerpos vacíos, 204, listas vacías, conflictos, ETags obsoletos y cualquier continuación devuelta.
- Mantener delimitados los lotes y los volúmenes de solicitud; confirmar la orientación de tamaño/tarifa del servicio aplicable.
- Minimiza los datos confidenciales de registros, perfiles, archivos adjuntos, registros y solicitudes de asistencia técnica.

### Guardar y reanudar un documento de estado de aplicación

1. Utilice el agente aprobado, el IRI de actividad absoluto, el registro opcional y la asignación de UUID de estado distinto.
2. Crear el estado JSON inicial con PUT; GET el mismo contexto/UUID y compruebe el cuerpo.
3. Antes de reanudar una experiencia externa, GET el documento guardado y deje que la aplicación interprete resumePosition y las respuestas guardadas.
4. Utilice POST para realizar cambios, incluidos los objetos o matrices anidados completos cuando deban conservarse. para confirmar los valores guardados.
5. Conserve los datos según la directiva de la aplicación. Utilice un único documento o DELETE de colección sólo después de la aprobación explícita de ese ámbito.

El almacenamiento del estado es independiente de la finalización del aprendizaje. Mantenga el flujo de trabajo Instrucción para grados/finalización y el flujo de trabajo Estado para los datos guardados de la aplicación. Consulte las [instrucciones de estado completas](#state).

## Preguntas más frecuentes

**¿La publicación de un verbo completado completa un curso de ALM?**
No. Utilice el IRI del módulo asignado previsto, el alumno registrado, la inscripción/instancia del curso y el resultado adecuado. El resultado del módulo y los requisitos de finalización del curso son diferentes. Una instrucción informativa almacenada no establece la finalización del curso.

**¿Por qué una instrucción de finalización se realizó correctamente, pero el módulo no se actualizó para un alumno con dos inscripciones?**
ALM no pudo elegir una instancia de curso. Cuando un alumno tiene una inscripción principal y una inscripción adicional en el curso, ALM no selecciona una para usted: almacena la instrucción y no modifica el resultado del módulo. Enviar la extensión numérica `courseInstanceId` en `object.definition.extensions`. Consulte [Alumnos con más de una inscripción en un curso](#learners-with-more-than-one-enrollment-in-a-course).

**¿Puedo agregar `attributes` o un objeto `extensions` de nivel superior?**
No utilice un envolvente de la versión 2 `attributes` ni invente una ubicación de extensión personalizada de nivel superior. Use las propiedades de instrucción nativa y `object.definition.extensions`, `result.extensions` o `context.extensions`.

**¿Es 30 la marca de aprobado?`min: 30`**
No. Es el límite inferior de la puntuación bruta. Indique el resultado real de aprobado/suspenso a través de `result.success` y mantenga la puntuación coherente con la directiva de plataforma externa.

**¿Se calcula automáticamente 0,77 a partir de 70 RAW?**
No. Es la puntuación normalizada suministrada. Para un porcentaje ordinario representa el 77%. Conservarla sólo cuando coincida con la directiva de puntuación del proveedor; use 0,70 si el resultado deseado es simplemente 70%.

**¿Puedo omitir la duración, el contexto o la definición de actividad?**
Sí, cuando esas propiedades opcionales no son relevantes. Mantenga el actor/verbo/objeto principal válido y el resultado adecuado para el flujo de trabajo del módulo. No sustituya valores nulos o falsos por propiedades desconocidas. Añadir duración puede afectar al tiempo de aprendizaje acumulado del módulo.

**¿Los campos de progreso personalizado o aptitud cambian el progreso de ALM o otorgan una aptitud?**
No sólo porque una clave se denomina progreso o aptitud. Las extensiones personalizadas son datos descriptivos a menos que se aplique una instrucción ALM configurada y admitida explícitamente. No adivine un IRI de extensión reservada ni lo use para omitir la inscripción o los permisos.

**¿Una IRI de actividad es la misma que su URL de inicio o ID de curso de ALM?**
No necesariamente. Copie el IRI del módulo guardado, compárelo con la ubicación de recursos de la versión 2 correcta y conserve el valor exacto. Una dirección URL de inicio, un ID de curso y un ID de recurso compuesto tienen diferentes propósitos.

**¿Dónde puedo obtener el agente, el verbo, la declaración, el perfil y los ID de registro?**
Use [la tabla de identificador](#where-each-identifier-comes-from). La identidad del agente procede del buzón registrado, la identidad del verbo del vocabulario acordado, los ID de extractos de creación/recuperación y los UUID de perfil/registro del flujo de trabajo de aplicación/registro correspondiente. No todos los identificadores tienen un punto final de emisión de ALM.

**¿Puedo usar el acceso de administrador para leer o cambiar cada recurso de alumno?**
No asumas eso. Cada operación tiene su propio límite y las concesiones de OAuth son independientes de los roles de cuenta. Los perfiles de agente, los perfiles de actividad y las declaraciones tienen reglas de identidad diferentes. Utilice la tabla de funciones por operación y pruebe el flujo de trabajo exacto.

**¿Por qué funciona cuando falla la GET de instrucciones?**
Acerca de la capacidad de versión de informes. No verifica la concesión de xAPI necesaria para las solicitudes protegidas. Compruebe el permiso de la aplicación y el token de función aprobado antes de probar las escrituras.

**¿Funcionan el PUT de perfiles y el POST como API de combinación y sustitución genéricas?**
Utilice el comportamiento documentado de ALM: exact `application/json` realiza una combinación superficial de nivel superior para ambas. El PUT admite la condición necesaria para la creación/actualización protegida; El POST no aplica la condición ETag proporcionada. Otros tipos MIME utilizan el comportamiento de sustitución de archivos RAW.

**¿Por qué falta el UUID de mi perfil, pero GET ha devuelto 200?**
Un perfil que falta individual puede devolver un cuerpo vacío correcto. Utilice la forma de respuesta de lista/documento y no analice ciegamente el contenido vacío. El DELETE de un UUID válido que falta puede ser un operador no operativo 204.

**¿Puedo añadir include a xAPI o mantener más como cursor de sincronización?**
Aquí no se proporciona ninguna función de inclusión de recursos relacionados con la versión 2. `more` es una continuación basada en desplazamiento, no un punto de comprobación de sincronización duradero. Utilice el flujo de trabajo de detección de la versión 2 independiente para los recursos de ALM relacionados.

**¿La anulación deshace la finalización de un módulo o descarga un certificado?**
No. La anulación afecta al registro de aprendizaje. Un archivo adjunto o StatementRef no es una insignia ALM emitida automáticamente, una aserción hecha un bake o una descarga de certificado. Utilice el flujo de trabajo de ALM aprobado adecuado para esos resultados.

**¿Dónde puede descargar el administrador el informe?**
Abra **Informes > Informes de Excel > Informe de actividad de xAPI**. Los administradores de integración también pueden utilizar el flujo de trabajo de informes de FTP/Box xAPI compatible para la programación descendente.

**¿Se requiere el estado para completar un módulo xAPI de ALM?**
No. El estado almacena datos de aplicaciones como marcadores y respuestas. El flujo de trabajo de finalización utiliza el resultado de la instrucción del módulo asignado y los requisitos del curso.

**¿Cómo puedo actualizar un documento de estado cuando el PUT devuelve 409?**
Utilice el POST para el documento de estado conocido después de comprobar su UUID y la asignación de identidad. PUT crea un nuevo documento y no se convierte en una actualización cuando se proporciona un encabezado ETag. No elija un nuevo UUID simplemente para evitar un conflicto si pretendía actualizar el estado guardado existente.

**¿Puedo usar el marcador como identificador de estado o reutilizar un UUID por cada intento?**
Las solicitudes de estado de ALM requieren un UUID. Genere un UUID distinto para cada documento independiente y mantenga la asignación de actividad/agente/registro. El registro es un filtro de lista; no es una garantía de que una sola lectura de UUID verifique esa asociación.

**¿Significa un DELETE de estado sin stateId que no va a pasar nada?**
No. Al omitir o vaciar stateId, se selecciona la eliminación de la colección para el agente o la actividad, restringida opcionalmente por el registro. Confirme primero la lista coincidente y la aprobación de eliminación explícita. Si se omite el registro, esa recopilación se amplía en todos los registros.

## Recursos adicionales

- [Configuración e informes de xAPI de ALM](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/xapi).
- [Conceptos de estado y perfil de actividad](https://xapi.com/blog/deep-dive-state-activity/), con reglas de actualización/UUID de estado específicas de ALM explicadas en esta guía.
- [Manual del desarrollador de ALM](https://experienceleague.adobe.com/es/docs/learning-manager/using/integration/developer-manual), para el registro de la aplicación y la familia de API v2 independiente.
- [xAPI.com](https://xapi.com/) y [Información general para desarrolladores](https://xapi.com/developer-overview/).
- [Sentencias 101](https://xapi.com/statements-101/).
- [Definiciones de actividad](https://xapi.com/deep-dive-activity/).
- [Objetos de instrucción](https://xapi.com/blog/deep-dive-object/).
- [Campos de resultado](https://xapi.com/blog/deep-dive-result/).
- [Campos de contexto](https://xapi.com/blog/deep-dive-context/).
- [Diseño de extensión](https://xapi.com/blog/deep-dive-extensions/).
- [Metadatos adjuntos](https://xapi.com/blog/deep-dive-attachments/).
- [Especificación xAPI de ADL](https://github.com/adlnet/xAPI-Spec), para la especificación de datos y comunicaciones de xAPI 1.0.3 aplicable.
- Referencias de API de xAPI regionales: [EE. UU.](https://learningmanager.adobe.com/docs/primeapi/xapi/), [UE](https://learningmanagereu.adobe.com/docs/primeapi/xapi/), [APAC](https://learningmanagerapac.adobe.com/docs/primeapi/xapi/), [Francia](https://learningmanagerfr.adobe.com/docs/primeapi/xapi/).
