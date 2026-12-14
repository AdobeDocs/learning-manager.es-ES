---
title: 'API de objetos de aprendizaje de Adobe Learning Manager: Guía del desarrollador'
description: Conecta el descubrimiento de aprendizaje, las inscripciones, los comentarios y el aprendizaje adaptable con tus aplicaciones.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: learning object
document_version: v3
document_status: draft
endpoint_count: 31
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '33955'
ht-degree: 2%
---

# API de objetos de aprendizaje de Adobe Learning Manager

**URL de solicitud regional:** Los ejemplos de solicitud de esta guía utilizan la región de EE. UU. Confirme la región de su cuenta y utilice las direcciones URL de solicitud regional correspondientes. Los ejemplos se probaron en una cuenta regional de los Estados Unidos y no se probaron por separado en las demás regiones.

**Respuestas y límites aplicables a cada operación de esta guía**

- **Formato de error.** Una respuesta de error de API contiene el estado HTTP, un `title` en inglés y un mensaje `source.info` con los detalles. Se devuelve un campo `code` solo para errores del tipo &quot;el objeto no existe&quot;. Coincidir en el estado y `title`.
- **Errores inesperados.** Un error inesperado del lado del servidor devuelve HTTP 400 con el título `Generic Error. Check your input.`
- **Token de acceso rechazado.** El servicio de autorización rechaza una solicitud con un token de acceso no válido, caducado o de ámbito insuficiente con HTTP 401 y el título `Execution Error` antes de que llegue a la API.
- **Demasiadas solicitudes.** Las tasas de solicitud que se muestran en la referencia de API son etiquetas informativas. Adobe Learning Manager configura la tasa de cumplimiento y puede variar según la cuenta, la aplicación o el usuario. Las operaciones que no tienen una tasa propia pueden compartir un presupuesto de solicitud para cada usuario y método HTTP. Una solicitud que supere el límite se rechaza con HTTP 429 y el cuerpo `{"message":"429 Too many requests"}`, que no sigue el formato de error anterior. La respuesta incluye `Retry-After` (el número de segundos de espera), `x-rate-limit` (la velocidad configurada) y `x-burst` (la ráfaga configurada). Espere `Retry-After` y vuelva a intentarlo más despacio y con una concurrencia menor.

**Nombres de error usados en esta guía.** Si esta guía usa un nombre de error en mayúsculas, busque el `title` coincidente en la respuesta. Algunos errores no tienen texto en inglés y devuelven el nombre en mayúsculas como título (por ejemplo, `FORBIDDEN`).

| Nombre utilizado en esta guía | `title` en la respuesta |
| --- | --- |
| `UNAUTHORIZED_ACCESS` | `Unauthorized Access` (HTTP 401) |
| `USER_MISMATCH` | `User mismatch` |
| `OBJECT_DOESNT_EXIST` | `Object doesn't exist` (también devuelto como `code`) |
| `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` |
| `INCORRECT_FIELD_VALUE` | `Incorrect field value` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Incorpora acciones de descubrimiento, inscripción y aprendizaje a tus aplicaciones. Las API de objetos de aprendizaje de Adobe Learning Manager le ayudan a presentar cursos, rutas de aprendizaje, certificaciones y ayudas de trabajo, trabajar con sus instancias y conectar flujos de trabajo de alumnos y administradores compatibles.

Esta guía abarca 31 operaciones de la familia de API de objetos de aprendizaje. Utilice las tablas de funciones para elegir la concesión de OAuth necesaria, la referencia de identificador para obtener ID de cuenta reales y los ejemplos de solicitud para crear cada flujo de trabajo.

**Antes de comenzar:** Registre la aplicación y obtenga los permisos necesarios. Utilice una cuenta de prueba para los cambios de inscripción, el cambio de instancias, el envío de archivos, los comentarios, las clasificaciones, los marcadores y la actualización de finalización. Reemplace todos los ID y direcciones URL de ejemplo antes de enviar una solicitud.

[Abra la referencia de la API Swagger de la región de su cuenta](#test-in-the-swagger-api-reference).

## Índice

1. [Ámbito y asignación de recursos](#scope-and-resource-map)
2. [Referencia rápida y matriz de funciones](#quick-reference-and-role-matrix)
3. [Configuración del autor y la integración del administrador](#admin-author-and-integration-setup)
4. [Regiones de autenticación y seguridad de escritura](#authentication-regions-and-write-safety)
5. [Solicita la paginación de respuestas e incluye](#requests-responses-pagination-and-includes)
6. [Campos de recursos y relaciones de identificadores](#identifiers-resource-fields-and-relationships)
7. [Extremo 1: GET /learningObjects](#endpoint-1)
8. [Extremo 2: GET /learningObjects/{id}](#endpoint-2)
9. [Extremo 3: POST /learningObjects/query](#endpoint-3)
10. [Extremo 4: GET /learningObjects/isMemberOfVisibleCatalogs](#endpoint-4)
11. [Extremo 5: GET /learningObjects/{id}/relatedLOs](#endpoint-5)
12. [Extremo 6: GET /learningObjects/{loId}/appliedCertification](#endpoint-6)
13. [Extremo 7: GET /learningObjects/{loId}/instance/{loInstanceId}](#endpoint-7)
14. [Extremo 8: GET /learningObjects/{loId}/instance/{loInstanceId}/conflictingSessions](#endpoint-8)
15. [Extremo 9: GET /learningObjects/{loId}/instance/{loInstanceId}/l1Feedback](#endpoint-9)
16. [Extremo 10: POST /learningObjects/{loId}/instance/{loInstanceId}/refreshCompletion](#endpoint-10)
17. [Extremo 11: GET /learningObjects/{loId}/instance/{loInstanceId}/summary](#endpoint-11)
18. [Extremo 12: GET /preview/learningObjects](#endpoint-12)
19. [Extremo 13: GET /preview/learningObjects/{id}](#endpoint-13)
20. [Extremo 14: GET/recomendaciones](#endpoint-14)
21. [Extremo 15: POST /learningObjects/{id}/bookmark](#endpoint-15)
22. [Extremo 16: DELETE /learningObjects/{id}/bookmark](#endpoint-16)
23. [Extremo 17: PATCH /learningObjects/{id}/loResources/{loResourceId}](#endpoint-17)
24. [Extremo 18: GET/inscripciones](#endpoint-18)
25. [Extremo 19: POST /inscripciones](#endpoint-19)
26. [Extremo 20: PATCH /inscripciones](#endpoint-20)
27. [Extremo 21: GET /enrollments/{id}](#endpoint-21)
28. [Punto final 2: PATCH /enrollments/{id}](#endpoint-22)
29. [Extremo 23: DELETE /enrollments/{id}](#endpoint-23)
30. [Extremo 24: POST /enrollments/{id}/l1Feedback](#endpoint-24)
31. [Extremo 25: PATCH /enrollments/{id}/rate](#endpoint-25)
32. [Extremo 26: GET /enrollments/{id}/waitlistPosition](#endpoint-26)
33. [Extremo 27: GET /users/{id}/enrollments](#endpoint-27)
34. [Extremo 28: POST /users/{id}/enrollments](#endpoint-28)
35. [Extremo 29: GET /users/{id}/enrollments/{enrollmentId}](#endpoint-29)
36. [Extremo 30: PATCH /users/{id}/enrollments/{enrollmentId}](#endpoint-30)
37. [Extremo 31: DELETE /users/{id}/enrollments/{enrollmentId}](#endpoint-31)
38. [Varias inscripciones](#multi-enrollment)
39. [Solucionar errores](#troubleshoot-errors)
40. [Notas importantes de uso](#important-usage-notes)
41. [Crear flujos de trabajo comunes](#build-common-workflows)
42. [Prepararse para el inicio](#prepare-for-launch)
43. [Preguntas más frecuentes](#faq)
44. [Recursos adicionales](#additional-resources)

## Ámbito y asignación de recursos

Utilice estas API para descubrir aprendizaje, inspeccionar contenido e instancias, trabajar con inscripciones y admitir las acciones del alumno descritas en la referencia del punto final. Esta familia no proporciona una interfaz general de creación o eliminación de objetos de aprendizaje.

| Área | Qué hacen las operaciones | Manténgase separado |
| --- | --- | --- |
| Descubrimiento de aprendizaje | Enumerar y consultar los objetos de aprendizaje, recuperar detalles, resolver aprendizaje relacionado y las versiones de certificación aplicables | La detección no es idoneidad para la inscripción ni acceso de pago |
| Instancias y sesiones | Leer una instancia, conflictos, formulario de comentarios y resumen | Una instancia no es una inscripción |
| Personalización | Marcadores de Recommendations y LO | Un marcador no es una inscripción ni un marcador de tema de reproductor |
| Inscripciones | Inscripción automática del alumno y asignación de administrador compatible/lectura/actualización/eliminación | Las rutas de alumno y administrador son API diferentes |
| Envíos de alumnos | Vincular envíos de actividad y pruebas de certificación externa | Una dirección URL enviada no se carga en bytes de archivo ni en aprobación |
| Comentarios y valoraciones | Enviar comentarios de L1 configurados y una valoración de 1 a 5 | La valoración es independiente de la puntuación de comentarios de L1 y la puntuación de prueba |
| Actualización de finalización adaptable | Actualizar los cursos o programas de aprendizaje adaptativos completados que cumplan los requisitos | Esto cambia la finalización/progreso; no es una actualización de caché |

### Terminología

- **Objeto de aprendizaje (LO):** un curso, programa de aprendizaje, certificación o ayuda de trabajo. Las rutas de aprendizaje conservan el nombre de API `learningProgram`. El tipo de recurso JSON es `learningObject`; el tipo específico es `attributes.loType`.
- **Instancia:** una programación o configuración particular de un objeto de aprendizaje, representada por `learningObjectInstance`.
- **Inscripción:** una asignación de alumno a una instancia, representada por `learningObjectInstanceEnrollment`. Mantenga cada ID de inscripción devuelto, incluso después de un cambio de instancia. Cuando un curso permite la inscripción múltiple, un alumno puede mantener una **inscripción principal** e **inscripciones adicionales** en otras instancias del mismo curso; consulte [Inscripción múltiple](#multi-enrollment).
- **Módulo/recurso de objeto de aprendizaje:** `learningObjectResource` describe un módulo de curso. Su relación de `resources` se vincula a recursos de contenido o entrega representados por `resource`. Los ID no son intercambiables.
- **Grado de recurso:** `learningObjectResourceGrade` describe el progreso o los resultados del alumno para un contexto de módulo o recurso. No es la definición del módulo.
- **Insignia configurada / insignia ganada:** `badge` es una definición; `userBadge` es un premio. Una insignia de instancia no prueba que el alumno lo haya obtenido.
- **Función/ámbito:** El alumno y el administrador son contextos de API eficaces. `learner:read`, `learner:write`, `admin:read` y `admin:write` son concesiones de OAuth, no simplemente las funciones de interfaz de usuario del usuario.

### Elegir el flujo de trabajo correcto

1. Descubra el objeto de aprendizaje utilizando un distintivo para la cuenta y la función previstas.
2. Recupere sus instancias y la configuración pertinente antes de seleccionar una programación.
3. Para las acciones del alumno, utilice el contexto autorizado de ese alumno. Para las acciones de administrador admitidas, utilice la ruta de administrador independiente.
4. Después de un cambio, lea de nuevo la inscripción específica o el objeto de aprendizaje y confirme el resultado deseado. Una respuesta correcta no es una promesa de inscripción, finalización, aprobación o una nueva asignación a menos que el estado devuelto la establezca.

## Referencia rápida y matriz de funciones

Todas las rutas son relativas al host regional de la cuenta seguido de `/primeapi/v2`. Las rutas, los nombres de parámetros y las claves JSON distinguen mayúsculas de minúsculas. No compatible significa que la operación no está disponible en la referencia de API de esa función; un token de administrador no sustituye a un token de alumno.

| # | Operación | Subvención del alumno | Concesión de administrador | Propósito |
| --- | --- | --- | --- | --- |
| 1 | [`GET /learningObjects`](#endpoint-1) | `learner:read` | `admin:read` | Lista de objetos de aprendizaje |
| 2 | [`GET /learningObjects/{id}`](#endpoint-2) | `learner:read` | `admin:read` | Recuperar un objeto de aprendizaje |
| 3 | [`POST /learningObjects/query`](#endpoint-3) | `learner:read` | No admitido | Consultar objetos de aprendizaje |
| 4 | [`GET /learningObjects/isMemberOfVisibleCatalogs`](#endpoint-4) | `learner:read` | No admitido | Comprobar la suscripción al catálogo visible |
| 5 | [`GET /learningObjects/{id}/relatedLOs`](#endpoint-5) | `learner:read` | No admitido | Recuperar aprendizaje relacionado |
| 6 | [`GET /learningObjects/{loId}/applicableCertification`](#endpoint-6) | `learner:read` | No admitido | Resolver una certificación aplicable |
| 7 | [`GET /learningObjects/{loId}/instances/{loInstanceId}`](#endpoint-7) | `learner:read` | `admin:read` | Recuperar una instancia |
| 8 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions`](#endpoint-8) | `learner:read` | No admitido | Recuperar sesiones en conflicto |
| 9 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback`](#endpoint-9) | `learner:read` | No admitido | Recuperar el formulario de comentarios de L1 |
| 10 | [`POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion`](#endpoint-10) | `learner:write` | No admitido | Actualizar finalización adaptable |
| 11 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/summary`](#endpoint-11) | `learner:read` | `admin:read` | Recuperar un resumen de instancia |
| 12 | [`GET /preview/learningObjects`](#endpoint-12) | `learner:read` | No admitido | Recuperar metadatos de vista previa en un lote |
| 13 | [`GET /preview/learningObjects/{id}`](#endpoint-13) | `learner:read` | `admin:read` | Recuperar metadatos de previsualización |
| 14 | [`GET /recommendations`](#endpoint-14) | `learner:read` | No admitido | Recuperar recomendaciones de alumnos |
| 15 | [`POST /learningObjects/{id}/bookmark`](#endpoint-15) | `learner:read` | No admitido | Añadir un marcador de objeto de aprendizaje |
| 16 | [`DELETE /learningObjects/{id}/bookmark`](#endpoint-16) | `learner:read` | No admitido | Quitar un marcador de objeto de aprendizaje |
| 17 | [`PATCH /learningObjects/{id}/loResources/{loResourceId}`](#endpoint-17) | `learner:write` | No admitido | Vincular una URL de envío de actividad |
| 18 | [`GET /enrollments`](#endpoint-18) | `learner:read` | No admitido | Enumerar inscripciones de alumnos |
| 19 | [`POST /enrollments`](#endpoint-19) | `learner:write` | No admitido | Inscribir al alumno actual |
| 20 | [`PATCH /enrollments`](#endpoint-20) | `learner:write` | No admitido | Cambiar de instancia de curso o actualizar un programa de aprendizaje flexible |
| 21 | [`GET /enrollments/{id}`](#endpoint-21) | `learner:read` | No admitido | Recuperar una inscripción de alumno |
| 22 | [`PATCH /enrollments/{id}`](#endpoint-22) | `learner:write` | No admitido | Enviar prueba de certificación externa |
| 23 | [`DELETE /enrollments/{id}`](#endpoint-23) | `learner:write` | No admitido | Dar de baja al alumno actual |
| 24 | [`POST /enrollments/{id}/l1Feedback`](#endpoint-24) | `learner:write` | No admitido | Enviar comentarios de L1 |
| 25 | [`PATCH /enrollments/{id}/rate`](#endpoint-25) | `learner:write` | No admitido | Enviar una valoración basada en estrellas |
| 26 | [`GET /enrollments/{id}/waitlistPosition`](#endpoint-26) | `learner:read` | No admitido | Recuperar una posición de lista de espera |
| 27 | [`GET /users/{id}/enrollments`](#endpoint-27) | No admitido | `admin:read` | Mostrar las inscripciones de un alumno seleccionado por el administrador |
| 28 | [`POST /users/{id}/enrollments`](#endpoint-28) | No admitido | `admin:write` | Inscribir a un alumno como administrador |
| 29 | [`GET /users/{id}/enrollments/{enrollmentId}`](#endpoint-29) | No admitido | `admin:read` | Recuperar una inscripción seleccionada por el administrador |
| 30 | [`PATCH /users/{id}/enrollments/{enrollmentId}`](#endpoint-30) | No admitido | `admin:write` | Actualizar la fecha de finalización de acceso al contenido del curso |
| 31 | [`DELETE /users/{id}/enrollments/{enrollmentId}`](#endpoint-31) | No admitido | `admin:write` | Dar de baja a un alumno como administrador |

### Distinciones de permisos importantes

- Ambas operaciones de marcadores cambian los datos pero publican `learner:read`. Consérvelos con acciones deliberadas del usuario aunque la concesión contenga texto leído.
- `POST /learningObjects/query` es una consulta de solo lectura en `learner:read`, no creación de objetos de aprendizaje.
- Las acciones del alumno `/enrollments` funcionan en el contexto del alumno que ha iniciado sesión. Las operaciones del administrador `/users/{id}/enrollments` son rutas de acceso independientes con permisos y comportamiento independientes.
- Crear una inscripción adicional en otra instancia de un curso (`POST /enrollments` o `POST /users/{id}/enrollments`) no es un modificador de instancia (`PATCH /enrollments`). Consulte [Inscripción múltiple](#multi-enrollment).
- La actualización de finalización es solo para el alumno, requiere `learner:write` y cambia la finalización o el progreso de una inscripción adaptable elegible.
- Los modelos de objetos de aprendizaje de administración no exponen la relación personal `enrollment` del alumno. El acceso de lectura administrativo no añade campos o acciones de solo alumno.

Las tasas se enumeran por punto final. **rpm** significa solicitudes por minuto; **rph** significa solicitudes por hora. Los valores enumerados son etiquetas informativas de la referencia de la API, no los límites aplicados (consulte la nota sobre límites de solicitudes en la parte superior de esta guía). Un número publicado que falta no es uso ilimitado. Respetar las respuestas de limitación y `Retry-After` cuando se proporcionan.

## Configuración del autor y la integración del administrador

### Administrador de integración

1. Abra **Aplicaciones** en la aplicación Integration Administrator y registre la integración.
2. Seleccione los permisos de lectura/escritura de alumno o administrador con menos privilegios que requiera el punto final. Mantenga las credenciales administrativas en un servidor de confianza.
3. Confirme la región de la cuenta y el contexto de usuario autorizado. Si se selecciona Administrador en la referencia de API, no se cambian los permisos de un token existente.
4. Mantén las credenciales de prueba y la información personal fuera de las solicitudes compartidas y las capturas de pantalla.

### Dependencias de autor y administrador

| Propietario | Configuración o área de IU | Impacto de API |
| --- | --- | --- |
| Autor | Cursos y otros contenidos de aprendizaje; Guardar, Publish, Volver a publicar | La detección del alumno no es una vista previa del borrador del contenido. La publicación y el ciclo de vida afectan al acceso |
| Administrador | Catálogos: contenido, estado habilitado, uso compartido interno y grupos de usuarios | Un objeto de aprendizaje o un ID de catálogo conocidos no concede acceso al alumno |
| Administrador | Usuarios y pertenencia a grupos de usuarios | Determina el alumno y la audiencia de destino; utilizar el contexto del alumno deseado |
| Autor/administrador | Instancias de curso o programa de aprendizaje | Comprobar el estado de la instancia, la fecha de inicio, los plazos de inscripción/finalización/cancelación de inscripción, los límites de licencias y las sesiones |
| Autor/administrador | Tipo de inscripción | Los flujos de trabajo de inscripción automática, aprobación y nominación producen resultados diferentes |
| Autor | Configuración del curso: requisitos previos, pedidos y módulos obligatorios | La detección no renuncia a los requisitos de finalización o inicio |
| Autor/administrador | Configuración de cambio de instancia e inscripción múltiple | Cambiar una instancia es diferente de agregar otra inscripción. La configuración del curso (`multienrollmentEnabled` en lecturas de objeto de aprendizaje) y la configuración de la cuenta deciden si se puede crear una inscripción adicional. Consulte [Inscripción múltiple](#multi-enrollment) |
| Administrador | Alumnos del curso y lista de espera | Comprobar la asignación, el estado de aprobación/espera, la instancia seleccionada y la capacidad |
| Autor | Módulo de actividad y configuración de la sesión | El envío de archivos requiere el módulo/sesión inscrito previsto y el permiso de envío |
| Administrador | Certificaciones: emisor externo y configuración de la fecha de finalización | El envío de pruebas se realiza para certificaciones externas y no es una aprobación |
| Administrador | Formularios de comentarios y comentarios del alumno del curso/instancia; o Configuración > Comentarios en la interfaz de usuario de comentarios existente | Utilice el formulario de instancia real y las preguntas. Los valores predeterminados de cuenta no reemplazan todas las configuraciones de instancia existentes |
| Administrador | Ajuste de clasificación por estrellas | La presentación de la calificación depende de la configuración de la cuenta; La valoración es distinta de los comentarios de L1 |
| Autor/administrador | Contenido adaptable y audiencia del alumno | Determina los módulos accesibles y la elegibilidad para la actualización de finalización adaptable |
| Autor/administrador | Aptitudes, etiquetas, etiquetas de catálogo, traducciones y criterios de recomendación | Los filtros deben utilizar valores configurados reales; solicitar una configuración regional no crea traducciones |

### Preparar un registro de prueba

1. **Autor:** publica un curso de prueba con un módulo conocido y registra la configuración de instancia prevista.
2. **Administrador:** lo coloca en un catálogo habilitado compartido con el grupo del alumno de prueba; confirme la política de inscripción y abono de alumnos.
3. **Desarrollador:** descubra los identificadores de curso e instancia mediante los puntos finales de la sección 6. No copie los ID de otra cuenta.
4. **Administrador:** inspecciona **Cursos > curso seleccionado > Alumnos** y la instancia seleccionada al probar los cambios de inscripción.
5. Para obtener comentarios, **Admin** confirma el formulario asignado a esa instancia específica y su estado habilitado. Para un envío, **Author** confirma el tipo de módulo y la configuración de inicio/envío de la sesión.
6. Utilice contenido adaptable aprobado por separado para las pruebas de finalización y actualización. No pruebe esta acción en un curso completado ordinario o una transcripción de producción.

### Límites de interfaz de usuario y API

La interfaz de usuario puede ofrecer funciones de creación, inscripción en bloque, asistencia, clasificación, informes, nominación, administración de comentarios y previsualización de contenido, además de estas operaciones. No convierta una capacidad de interfaz de usuario en una solicitud de API no documentada. Un recurso de previsualización ligero de esta guía son los metadatos, no el contenido de previsualización de reproductor.

## Regiones de autenticación y seguridad de escritura

Utilice un token de portador de OAuth válido emitido para la región de cuenta y la concesión del extremo. La concesión de OAuth de una aplicación, la función de API efectiva del llamador y las funciones de interfaz de usuario de la persona son distintas. Conceda solo el acceso necesario para su flujo de trabajo.

<a id="test-in-the-swagger-api-reference"></a>

### Prueba en la referencia de la API Swagger

| Región Cuenta | Referencia de API Swagger | Host de API |
| --- | --- | --- |
| US | [Abrir la referencia de la API Swagger de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir la referencia de la API Swagger de la UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir la referencia de API Swagger de APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Abrir la referencia de la API de France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Utilice la referencia y el host asignados a su cuenta. Los enlaces anteriores seleccionan una referencia regional; no mueven una cuenta ni autorizan solicitudes entre regiones.

1. En **Seleccionar rol**, elija **Alumno** o **Administrador** para la operación. Seleccione **Autorizar** y autorice la cuenta o usuario correspondiente. El selector cambia los puntos finales mostrados, no los privilegios de un token existente.
2. Expanda **objeto de aprendizaje**, abra el método y la ruta de acceso, e introduzca los ID y valores de consulta necesarios. Obtenga los ID a través de los puntos finales de detección de la sección 6.
3. Para una operación con un cuerpo JSON, pegue solo su muestra JSON independiente en el campo cuerpo después de reemplazar los valores de muestra. Para una solicitud de solo consulta o sin cuerpo, deje el cuerpo vacío.
4. Seleccione **Probar!**. Esto envía una petición real. Use una cuenta de prueba y compruebe si hay cambios en el alumno.
5. Inspect **Request URL**, el valor **Curl** generado, el estado de respuesta y el cuerpo de la respuesta. Confirme el host regional y el método/ruta/consulta exactos.
6. Censurar tokens de acceso, URL firmadas, datos personales e información confidencial de la cuenta antes de compartir URL de solicitud, Curl, capturas de pantalla o respuestas. Un valor de Curl es una salida de diagnóstico, no un fragmento requerido por esta guía.

### Encabezados

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

El ejemplo anterior es una lectura. Para un POST o PATCH de cuerpo JSON, establezca también `Content-Type: application/vnd.api+json;charset=UTF-8` como se muestra en el ejemplo del extremo. El GET, el DELETE, el marcador, la actualización de finalización y la creación de inscripciones de administradores no necesitan un cuerpo JSON en estos flujos de trabajo.

### Privacidad y privilegios mínimos

- Utilice las API de alumno para alumnos registrados que han iniciado sesión. No comparta un token de alumno entre visitantes no relacionados ni trate una guía del desarrollador como acceso anónimo a la API.
- Mantenga las credenciales de administrador fuera de los paquetes de navegadores, paquetes móviles, URL, análisis y registros visibles para el cliente. Exigir autorización antes de reenviar cualquier usuario de destino arbitrario o ID de objeto de aprendizaje bajo un token de administrador.
- La inscripción, el progreso, las calificaciones, los comentarios, los envíos, las insignias y los registros de usuarios incluidos pueden ser información personal. Devolver sólo los datos aprobados y minimizar el almacenamiento y el registro.
- Tratar el contenido, la descarga, el envío, la prueba y las direcciones URL de inicio como confidenciales. No los publique ni los reutilice como vínculos anónimos permanentes.
- `include` cambia la expansión de la respuesta; no concede acceso ni consentimiento para compartir datos de usuarios relacionados.

### Realizar cambios a propósito

1. Lea el objeto de aprendizaje, la instancia y la inscripción existente antes de realizar un cambio. Registre el destino y la acción previstos en la aplicación.
2. Utilice únicamente los campos modificables documentados para ese extremo. No devuelva una respuesta de GET completa como PATCH.
3. Envíe el cambio una vez. Después de un tiempo de espera, lea el destino antes de decidir si desea repetirlo; no reintente ciegamente los cambios de inscripción, envío, comentarios, valoración o finalización.
4. Gestiona cuerpos vacíos exitosos sin tratar de analizar JSON. Confirme el estado cambiado a través de la lectura de seguimiento admitida descrita para el extremo.
5. Después de cambiar una instancia de curso, conserve el ID de inscripción devuelto y utilícelo para las acciones posteriores. Mantenga el ID anterior solo como contexto histórico.
6. Reserve la actualización de finalización adaptable para un flujo de trabajo de alumno intencionado. Puede eliminar el estado completado y actualizar el progreso; no es una GET de presentación de informes sobre los progresos realizados.

## Solicita la paginación de respuestas e incluye

### Solicitar formas

| Flujo de trabajo | Solicitar forma | Regla esencial |
| --- | --- | --- |
| Consulta de objeto de aprendizaje de solo lectura | Claves y matrices de filtro JSON planas | No hay envoltorio `data.attributes`; Los controles de URL incluyen, cursor, tamaño de página y ordenación |
| Inscripción en curso/certificación/ayuda de trabajo del alumno | `loId` y `loInstanceId` en la consulta; **ningún cuerpo** | No es aplicable un cuerpo JSON no nulo. Para un curso, `allowMultiEnrollment` es opcional y el valor predeterminado es `true` |
| Inscripción/actualización flexible del programa de aprendizaje | Mapa plano de `enroll` | Los ID de curso se asignan a ID de instancia de curso seleccionados; usar el flujo de trabajo flexible del programa |
| Conmutador de instancia de curso | Mapa plano de `enroll` en `PATCH /enrollments?enrollmentId=...` | Exactamente una instancia de destino diferente para el mismo curso |
| Prueba de certificación externa | JSON:API-style `data.id`, `type`, `attributes.url` | Usar `learningObjectInstanceEnrollment`; este no es un PATCH de progreso del curso |
| Envío de actividad | Id./tipo de módulo JSON:API-style y `attributes.submissionUrl` | Usar `learningObjectResource`, no un id. de `resource` de contenido |
| Comentarios de L1 | JSON:API-style `feedback` con `questions` y `score` atributos | Utilizar el formulario de instancia actual y una inscripción elegible completada |
| Valoración basada en estrellas | Entero plano `rating` | Del 1 al 5, no es una inscripción ajustada ni una carga útil de comentarios de L1 |
| Creación de inscripciones de administradores | Parámetros de consulta; **ningún cuerpo** | Elija `allowMultiEnrollment` explícitamente; default false |
| Administrador PATCH de inscripción | Inscripción de JSON:API-style con `attributes.lastAccessDate` | Solo fecha de finalización de acceso al contenido del curso |
| Marcador, desinscripción, actualización de finalización | **Ningún cuerpo** | Utilice el método/ruta exacta y la lectura de seguimiento |

### Formas de respuesta

La mayoría de las lecturas de recursos usan `data`, `attributes` y `relationships`. Una lista tiene `data[]`; un detalle tiene un recurso bajo `data`. Los recursos expandidos están en el nivel superior `included[]`, no en objetos completos anidados dentro de la vinculación. Los ejemplos son ilustraciones abreviadas, no garantías de campo o de estado completas.

| Operación | Interpretación de respuesta |
| --- | --- |
| LO/catalog-membership check | ID de curso público de asignación de objeto directo a booleano; no hay envoltorio `data` |
| Puesto en lista de espera | Texto de número RAW; `-1` no es suficiente para establecer un resultado de lista de espera válido |
| Valoración | Objeto pequeño, opcionalmente con `awardedPoints`; no es una inscripción |
| Marcadores | HTTP 201 con un cuerpo vacío |
| Envío de comentarios de L1 | HTTP 204 con un cuerpo vacío |
| Actualización de envío y finalización de actividad | HTTP 200 con un cuerpo vacío |
| Darse de baja | Exitoso cuerpo vacío; no requieren un recurso JSON |

### Paginación y ordenación

| Operación | Paginación | Continuar correctamente |
| --- | --- | --- |
| GET /learningObjects | Cursor | Omitir `page[cursor]` primero; conservar función, filtrar, ordenar e incluir al continuar |
| POST/learningObjects/query | Cursor | Repita el POST con el mismo cuerpo de filtro y controles, agregando el cursor devuelto; un vínculo siguiente por sí solo no lleva el cuerpo |
| Listas de inscripción de alumnos/administradores | Cursor | Usar la continuación devuelta con el mismo usuario de destino y `filter.loTypes` |
| GET/recomendaciones | Cursor | Mantener `filter.recType`, tipos de objeto de aprendizaje y `strip` sin cambios |
| GET conflictingSessions | Desplazamiento | Comenzar en `page[offset]=0`, usar `page[limit]=10` y seguir un vínculo siguiente donde se proporcione |
| Objetos de aprendizaje relacionados con GET | N superior `limit` | Predeterminado 5; resultados del límite máximo de las recomendaciones/modos de programa conexos en 10; esto no es paginación del cursor |
| Previsualización, suscripción y operaciones de detalle | Ninguno | No agregar un esquema de paginación desde un extremo diferente |

Inicie un nuevo análisis para una nueva ejecución de sincronización. **Un cursor no es un punto de control de sincronización duradero, una instantánea estable, una fuente de una sola vez o una secuencia de eliminación.** No edite ni descodifique los cursores ni los reanude después de cambiar el contexto de la solicitud. Comprobar la continuación devuelta y los diagnósticos; desduplicar por tipo de recurso e ID, y detener los bucles de cursores repetidos.

El valor predeterminado de `GET /learningObjects` es `filter.loTypes=course` y `sort=name`. La fecha de vencimiento del alumno o la ordenación de la fecha de inscripción requieren un subconjunto explícito de `filter.learnerState=enrolled,started,completed`; el conjunto implícito también incluye `notenrolled`. El administrador `dueDate` no es un orden utilizable aunque aparezca en la lista de valores permitidos. Siga las reglas del extremo en lugar de agregar un signo menos a cada token de ordenación.

### Límites

| Entrada | Regla |
| --- | --- |
| Tamaño de página inicial normal | 10 |
| Listas anotadas de objetos de aprendizaje/inscripción/recomendación sin incluir | Hasta 100; use 10 para ejemplos portátiles |
| Las mismas listas con inclusión no vacía | Máximo 10 |
| conflictingSessions | Tamaño máximo de página 10, con o sin inclusión; el desplazamiento no debe ser negativo |
| Lote estándar de ID explícito | Máximo 10 valores presentados; los duplicados no aumentan el límite máximo |
| Previsualizar lote | Máximo de 100 identificadores de objeto de aprendizaje enviados |
| Lote de suscripciones de catálogo visible | Máximo de 10 ID de curso enviados |
| Cada trazado de inclusión punteado | Máximo de 7 segmentos |
| sortLanguage en la búsqueda de objetos de aprendizaje | Como máximo 4 valores |
| Expresiones avanzadas de etiquetas y etiquetas | Como máximo 10 filas AND y 20 alternativas OR por fila |

Una página no incluida más grande no genera un límite de `ids`. Agregar include a una solicitud de 100 registros puede hacer que la solicitud no sea válida; primero reduzca la página a 10. Usa tamaños de página positivos. Las lecturas de identificador explícito seleccionan una búsqueda directa en lugar de una intersección arbitraria con cada filtro de búsqueda.

<a id="use-include-to-retrieve-related-information"></a>

### Incluir soporte por operación y rol

Utilice la opción Incluir sólo cuando se publique. Una respuesta que contiene relaciones no agrega compatibilidad de inclusión a una escritura. No publicado significa que no se basan en ese parámetro; no afirma que todos los parámetros no admitidos se rechacen de la misma manera.

| # | Operación | Administración | Administrador | La Primera Y Más Profunda Expansión | Vinculación A Inspect |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /learningObjects` | Admitido | Admitido | `instances` y después `instances,skills.skillLevel.skill` | `data[].relationships.instances.data[]` |
| 2 | `GET /learningObjects/{id}` | Admitido | Admitido | `instances` y después `instances.loResources.resources,skills.skillLevel.skill` | `data.relationships.instances.data[]` |
| 3 | `POST /learningObjects/query` | Admitido | Función no admitida | `instances` y después `instances,skills.skillLevel.skill` | `data[].relationships.skills.data[]` |
| 4 | `GET /learningObjects/isMemberOfVisibleCatalogs` | No publicado | Función no admitida | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 5 | `GET /learningObjects/{id}/relatedLOs` | Admitido | Función no admitida | `instances` y después `instances.badge` | `data[].relationships.instances.data[]` |
| 6 | `GET /learningObjects/{loId}/applicableCertification` | Admitido | Función no admitida | `instances` y después `subLOs.instances` | `data.relationships.subLOs.data[]` |
| 7 | `GET /learningObjects/{loId}/instances/{loInstanceId}` | Admitido | Admitido | `loResources` y después `loResources.resources` | `data.relationships.loResources.data[]` |
| 8 | `GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions` | Admitido | Función no admitida | `learningObjectResource` y después `learningObjectResource.resources` | `data[].relationships.learningObjectResource.data` |
| 9 | `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` | No publicado | Función no admitida | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 10 | `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` | No publicado | Función no admitida | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 11 | `GET /learningObjects/{loId}/instances/{loInstanceId}/summary` | No publicado | No publicado | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 12 | `GET /preview/learningObjects` | No publicado | Función no admitida | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 13 | `GET /preview/learningObjects/{id}` | No publicado | No publicado | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 14 | `GET /recommendations` | Admitido | Función no admitida | `learningObject` y después `learningObject.instances` | `data[].relationships.learningObject.data` |
| 15 | `POST /learningObjects/{id}/bookmark` | No publicado | Función no admitida | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 16 | `DELETE /learningObjects/{id}/bookmark` | No publicado | Función no admitida | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 17 | `PATCH /learningObjects/{id}/loResources/{loResourceId}` | No publicado | Función no admitida | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 18 | `GET /enrollments` | Admitido | Función no admitida | `learningObject` y después `loInstance,loResourceGrades.loResource` | `data[].relationships.learningObject.data` |
| 19 | `POST /enrollments` | No publicado | Función no admitida | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 20 | `PATCH /enrollments` | No publicado | Función no admitida | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 21 | `GET /enrollments/{id}` | Admitido | Función no admitida | `loInstance` y después `loResourceGrades.loResource.resources` | `data.relationships.loResourceGrades.data[]` |
| 22 | `PATCH /enrollments/{id}` | No publicado | Función no admitida | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 23 | `DELETE /enrollments/{id}` | No publicado | Función no admitida | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 24 | `POST /enrollments/{id}/l1Feedback` | No publicado | Función no admitida | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 25 | `PATCH /enrollments/{id}/rate` | No publicado | Función no admitida | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 26 | `GET /enrollments/{id}/waitlistPosition` | No publicado | Función no admitida | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 27 | `GET /users/{id}/enrollments` | Función no admitida | Admitido | `learningObject` y después `loInstance.badge` | `data[].relationships.loInstance.data` |
| 28 | `POST /users/{id}/enrollments` | Función no admitida | No publicado | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 29 | `GET /users/{id}/enrollments/{enrollmentId}` | Función no admitida | Admitido | `loInstance` y después `loInstance.badge` | `data.relationships.loInstance.data` |
| 30 | `PATCH /users/{id}/enrollments/{enrollmentId}` | Función no admitida | No publicado | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |
| 31 | `DELETE /users/{id}/enrollments/{enrollmentId}` | Función no admitida | No publicado | No incluir en esta operación; utilice su lectura de seguimiento documentada. | Lea la respuesta principal o el cuerpo vacío correcto como se ha especificado. |

Las rutas de acceso del módulo de lista/consulta de objetos de aprendizaje que contienen `loResources` están restringidas. Utilice el objeto de aprendizaje **detail** o el detalle de instancia para la expansión de módulo/contenido, como se muestra a continuación. Las respuestas de objeto de aprendizaje/instancia de administrador no obtienen la relación de `enrollment` del alumno simplemente solicitándola.

### Leer con precisión la vinculación JSON

| Pregunta | Ubicación de JSON |
| --- | --- |
| Tipo principal e ID | `data.type` y `data.id`; usar cada `data[index]` para una lista |
| Campos escalares/localizados | `data.attributes` o el recurso incluido coincidente `attributes` |
| Una relación | `data.relationships.<name>.data` como objeto `{type,id}` o nulo |
| Relación de demasiados | `data.relationships.<name>.data[]`; no completar objetos relacionados |
| Objeto expandido | `included[]` de nivel superior coincide con **tipo e id** |
| Contenido del módulo | Instancia `relationships.loResources.data[]` y, a continuación, módulo `relationships.resources.data[]` |
| Resultado del módulo Alumno | Inscripción `relationships.loResourceGrades.data[]` y, a continuación, grado `relationships.loResource.data` |
| Recurso de ganancia de insignia ganada | `userBadge.relationships.model.data` y `attributes.modelType` |

### Comenzar con una llamada de limpieza de detalles

Esta solicitud de alumno no tiene inclusión y necesita `learner:read`.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    }
  }
}
```

Lea `data.id` y `data.attributes.localizedMetadata[].name`. En el ejemplo abreviado se omite la vinculación. Esa omisión no es prueba de que no exista ninguna instancia o habilidad. Inspect utiliza el mismo modelo de función y solicita la relación admitida deseada.

### Agregar una relación

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:77341_88001",
      "type": "learningObjectInstance",
      "attributes": {
        "isDefault": true,
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Default Instance"
          }
        ]
      },
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    }
  ]
}
```

Leer `data.relationships.instances.data[0]`: su par es `(learningObjectInstance, course:77341_88001)`. Encuentra ese par en cualquier lugar de `included`. No confíe en `included[0]` ni busque una instancia dentro de `data.attributes`. La vinculación de aptitud adicional de este ejemplo abreviado no es un registro de aptitud incluido.

### Ampliar el contenido y las aptitudes de los módulos

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:77341_88001",
      "type": "learningObjectInstance",
      "attributes": {
        "isDefault": true,
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Default Instance"
          }
        ]
      },
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_88001_99001_0",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "loResourceType": "Content",
        "submissionEnabled": true
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0_resource",
              "type": "resource"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_88001_99001_0_resource",
      "type": "resource",
      "attributes": {
        "name": "Security Review Activity",
        "locale": "en-US"
      }
    },
    {
      "id": "course:77341_4101",
      "type": "learningObjectSkill",
      "relationships": {
        "skillLevel": {
          "data": {
            "id": "4101_2",
            "type": "skillLevel"
          }
        }
      }
    },
    {
      "id": "4101_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Practitioner"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "4101",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "4101",
      "type": "skill",
      "attributes": {
        "name": "Cloud Security"
      }
    }
  ]
}
```

1. Hacer coincidir la vinculación `instances` del objeto de aprendizaje con el `learningObjectInstance` incluido.
2. Desde esa instancia, resuelva `relationships.loResources.data[]` a `learningObjectResource`. Este es el ID de módulo que se debe usar para el envío de la actividad.
3. En el módulo, resuelva `relationships.resources.data[]` a `resource`. Lea el nombre del recurso, la configuración regional y los campos de contenido/entrega aplicables.
4. Resuelva por separado la vinculación de `skills` del objeto de aprendizaje en `learningObjectSkill`, después en `skillLevel` y, a continuación, en `skill`. Lea el `attributes.name` de la aptitud coincidente.
5. Mantenga separadas las matrices principal e incluida. Incluso una respuesta profunda tiene una colección plana de nivel superior incluido.

La llamada de detalles de administración puede usar estas rutas de acceso de contenido y aptitudes con `admin:read`. Los campos publicados difieren del contexto del alumno; no proporciona la relación de inscripción solo de alumno ni cada campo de intento de alumno.

### Ampliar el progreso de inscripción

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loResourceGrades
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loResourceGrades.loResource.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Comienza con la llamada de limpieza, inspecciona `data.relationships.loResourceGrades.data[]` y resuelve cada grado en `(learningObjectResourceGrade,id)`. Lea sus `attributes.progressPercent`, `completed`, `hasPassed` y los campos de puntuación cuando los haya. Siga su relación `loResource` para identificar el módulo. Nunca infiera la finalización a partir de la insignia configurada de una instancia, un nombre de módulo o solo del abono.

### Manipular modelos de insignia polimórfica

Una inscripción puede vincularse a `learnerBadge`. Para inspeccionar el recurso de ganancias de una adjudicación, solicite primero `include=learnerBadge` y, a continuación, `include=learnerBadge.model`.

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "relationships": {
      "learnerBadge": {
        "data": {
          "id": "example-earned-badge-id",
          "type": "userBadge"
        }
      }
    }
  },
  "included": [
    {
      "id": "example-earned-badge-id",
      "type": "userBadge",
      "attributes": {
        "modelType": "learningObject"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    },
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

Primero, haga coincidir la vinculación de insignia y, a continuación, su `relationships.model.data`. Un modelo `learningObject` puede seguir relaciones de objeto de aprendizaje como `instances` o `skills`. Un modelo `skillLevel` sigue a `skill` o `badge` en su lugar. `modelType` es una sugerencia de atributo, no un segmento de inclusión y no un sustituto del tipo exacto de la vinculación. No aplique una rama de nivel de aptitud a cada insignia ganada.

### Falta vinculación y rutas de acceso no válidas

- No hay ninguna clave `included` en una llamada de limpieza es normal. La falta de vinculación no es por sí misma una prueba de que el objeto relacionado no existe.
- Si existe una vinculación pero el objeto relacionado no está disponible, manténgalo sin resolver en lugar de inventar atributos.
- Usar nombres de relación, no contenedores JSON: `instances.loResources` es una ruta de acceso; `data.relationships.instances` y `included.instances` no lo son.
- `localizedMetadata`, `catalogs`, `questions` y los campos escalares ordinarios son atributos, no relaciones que agregar para incluir.
- Una ruta de acceso válida no anula los permisos de cuenta, el ciclo de vida, la visibilidad del módulo adaptable ni la configuración que falta. Una colección relacionada no es una promesa de una exportación completa e ilimitada.
- Cambie las rutas de inclusión en una nueva solicitud de primera página y manténgalas sin cambios para continuar. Mantener el cuerpo correcto al paginar una consulta de POST.
- Siga los pasos correspondientes para `MODEL_PATH_DOESNT_EXIST`, `TOO_LONG_MODEL_PATH`, `BAD_REQUEST` y `PAGE_LIMIT_OVER_MAX` en la sección 39.

## Campos de recursos y relaciones de identificadores

### Obtener ID antes de llamar a otro extremo

Todos los identificadores de muestra son ficticios. Se devuelven ID de usuario en la cuenta cuyo token realiza la solicitud. Trátelas como cadenas, guárdelas exactamente y codifique los valores de ruta/consulta. No divida, concatene ni cambie un prefijo para fabricar el identificador de otro recurso.

| Identificador O Entrada | Extremo de detección | Cómo Usarlo. |
| --- | --- | --- |
| ID de objeto de aprendizaje público | `GET /learningObjects?filter.loTypes=course,learningProgram,certification,jobAid` | Leer datos[].id; seleccione el archivo attributes.loType deseado. Los ID de padre/hijo también pueden proceder de subobjetos de aprendizaje o de la vinculación de objetos de aprendizaje previos. |
| ID de certificación raíz | `Learner GET /learningObjects/{certificationId}` | Lea data.attributes.rootCertificationId y pase el ID público exacto a la certificación correspondiente. No infiera la raíz del número de versión más reciente. |
| ID de instancia | `GET /learningObjects/{id}?include=instances` | Resuelva data.relations.instance.data[] con el tipo learningObjectInstance incluido. Compruebe la programación y el estado previstos. |
| ID de inscripción | `Learner GET /enrollments; Admin GET /users/{id}/enrollments` | Leer datos[].id. Establecer filter.loTypes deliberadamente; el valor predeterminado es course. Una relación de inscripción primaria de baja no es cada inscripción múltiple. Para las inscripciones adicionales de un alumno, envíe `includeMultiInstanceEnrollments=true` a la lista de alumnos o mantenga el ID devuelto cuando se creó la inscripción. |
| ID de usuario de destino | `GET /user for self; authorized Admin GET /users for another learner` | Utilice los ID de usuario devueltos, no los correos electrónicos ni los nombres para mostrar. Una ruta seleccionada por el administrador no cambia el propietario del token. |
| ID de módulo/recurso de objeto de aprendizaje | `LO detail with include=instances.loResources` | Siga la vinculación loResources de la instancia seleccionada; utilice el ID learningObjectResource, no el ID de recurso. |
| ID de recurso de contenido | `LO detail with include=instances.loResources.resources` | Resuelva la relación de recursos del módulo con el recurso. Un recurso localizado o de entrega es diferente de su módulo. |
| Id. de grado de recurso | `Learner GET /enrollments/{id}?include=loResourceGrades` | Lea la vinculación learningObjectResourceGrade. Siga loResource para identificar su módulo en lugar de dividir el id. de grado. |
| Id. de insignia configurada | `LO detail with include=instances.badge; or skills.skillLevel.badge` | Resolver insignia de tipo. Esta es una definición, no un premio ganado. |
| ID de insignia ganada | `Enrollment detail with include=learnerBadge; or the supported userBadges endpoints` | Resuelva el tipo userBadge. Su relación de modelo puede estar orientada a learningObject o skillLevel. |
| Aptitud e ID de nivel de aptitud | `GET /skills; GET /skills/{id}?include=levels; or LO detail include=skills.skillLevel.skill` | Utilice los ID de aptitud para las API de aptitudes. Para filter.skillName, utilice el nombre; para filter.skill.level, utilice el valor de nivel configurado, no un ID compuesto de nivel de aptitud. |
| ID de catálogo | `GET /catalogs in the matching authorized role` | Utilice los ID de catálogo devueltos en filter.catalogIds; Al enumerar un ID, no se agrega el uso compartido del catálogo. |
| Identificador de autor interno/externo | `Learner LO detail authorDetails and the authors relationship` | Utilice authorId con su authorType para un filtro de autor de consulta. Un identificador de autor externo no es automáticamente un ID de usuario. |
| ID de grupo de anuncios | `Learner GET /users/{userId}/userGroups?filter.announcedGroupsOnly=true` | Utilice un grupo disponible para el alumno para el filtrado de anuncios, no un grupo de administradores arbitrarios. |
| Identificador de valor de etiqueta de catálogo | `Learner GET /data/filters?type=catalogLabel` | Utilice los identificadores de valor de etiqueta devueltos en filtros de etiqueta avanzados; la etiqueta no es un ID de catálogo. |
| Valor de filtro de ubicación estructurada | `Learner GET /data/filters?type=structuredLocations` | Utilice el valor de jerarquía de país, país\|estado o país\|estado\|ciudad devuelto; no es un nombre de clase o un número inventado. |
| Valor de filtro de ciudad, etiqueta y nombre de aptitud | `Learner GET /data with filter.cityName, filter.tagName or filter.skillName` | Utilizar cadenas configuradas exactas. Estos filtros usan nombres, no ID de objeto. |
| Criterios de recomendación | `Learner GET /recommendationProducts and GET /recommendationRoles` | Utilice nombres/niveles de criterios configurados para los objetos de consulta. |
| ID de pregunta de comentarios | `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` | Lea data.attributes.questions[].questionId y el tipo de coincidencia, la configuración obligatoria y la configuración de intervalo/texto. |
| ID de sala | `LO detail with include=instances.loResources.resources.room` | Lea la vinculación de la sala de recursos donde se devuelve; no cree un extremo de sala pluralizando el tipo de recurso. |

### Tipos de objetos de aprendizaje públicos

| attributes.loType | Término del producto | Ejemplo de ID de objeto de aprendizaje |
| --- | --- | --- |
| curso | Curso | `course:77341` |
| learningProgram | Programa de aprendizaje/ruta de aprendizaje | `learningProgram:9102` |
| certificación | Certificación | `certification:2201` |
| jobAid | Ayuda de trabajo | `jobAid:8801` |

Todas las filas anteriores utilizan el tipo de recurso JSON `learningObject`. Una instancia, inscripción, recurso de objeto de aprendizaje y recurso de contenido mantienen sus propios tipos e identificadores devueltos. Los ejemplos siguientes no establecen un formato de generación de ID.

### Leer campos en contexto

- Un atributo de respuesta no es un campo de solicitud modificable. Utilice la muestra independiente del extremo del cuerpo y escriba las reglas.
- `duration` y `creditDuration` son campos distintos; las unidades de duración de crédito siguen la terminología configurada de la cuenta. No vuelva a etiquetar cada duración como tiempo transcurrido de la sesión en directo.
- `enrollment` en un objeto de aprendizaje es un contexto de alumno, no una lista de administradores. Utilice los puntos finales de inscripción del alumno y la instancia previstos.
- `products` y `roles` son atributos de recomendación más antiguos; utilice las relaciones `recommendationProducts` y `recommendationRoles` para nuevas expansiones.
- Una relación omitida, vacía o nula necesita un control diferente de una vinculación cuyo objeto incluido no está disponible. Siga el tutorial de la sección 5.
- Las direcciones URL de inicio/descarga/prueba pueden incluir autorización o caducidad. No los publique ni asuma que siguen siendo válidos de forma permanente.

### Referencia de campo de respuesta

### `learningObject`

Los campos siguientes describen los modelos de respuesta, no el permiso para escribirlos. Un tipo de recurso, un estado de inscripción, una configuración de cuenta o una relación disponible pueden determinar qué valores se devuelven. La presencia de un modelo en la referencia no pone todas las operaciones a disposición de esa función.

**Leyendo las etiquetas y los prefijos en la columna Significado.** `[enforced]` marca un campo que la API deja fuera de la respuesta a menos que se solicite con el parámetro de consulta `enforcedFields`, por ejemplo `enforcedFields[learningObject]=catalogLabels` (una lista separada por comas de nombres de campo para un tipo de recurso). Si se devuelve un campo etiquetado sin que se le solicite, trátelo como opcional. `[DEPRECATED]` marca un campo mantenido para la compatibilidad; utilice la sustitución indicada en las notas. Un `name::` inicial asigna un nombre al recurso o tipo de objeto de un valor relacionado o anidado; por ejemplo, `user::` significa un recurso `user`.

| Atributo | Tipo JSON | Contexto de modelo publicado | Significado |
| --- | --- | --- | --- |
| `adaptiveConfigs` | Matriz de objetos | Administrador | [forzado] adaptiveConfig:: Lista plana de reglas adaptables por-(módulo, grupo de usuarios) para el curso. Cada entrada enlaza loResource a un grupo de usuarios con un indicador obligatorio. Solo para administradores. |
| `analysisLaunchUrl` | cadena | Administración | Solo ayuda de trabajo y solo cuando loSubType es AI_COACH: la URL de reinicio de LTI para ver un análisis de AI Coach generado anteriormente, o una cadena vacía si todavía no existe ninguno |
| `authorDetails` | Matriz de objetos | Administración | autor:: Detalles de los autores del objeto de aprendizaje |
| `authorNames` | Matriz de cadena | Alumno/administrador | Nombres de autor del objeto de aprendizaje. Incluye también autores heredados |
| `bannerUrl` | cadena | Alumno/administrador | URL del banner para el objeto de aprendizaje |
| `catalogLabels` | Matriz de objetos | Alumno/administrador | [forzado] catalogLabel:: Etiquetas de catálogo asociadas al objeto de aprendizaje especificado |
| `catalogs` | Matriz de cadena | Alumno/administrador | Atributo de abono de catálogo. No es una relación denominada catálogos ni una ruta de inclusión. |
| `completionDateSameAsApprovalDate` | booleano | Alumno/administrador | Fecha de finalización del objeto de aprendizaje |
| `creditDuration` | BigDecimal | Administración | Duración de crédito del objeto de aprendizaje. Valor numérico sin formato cuya unidad se define en la nomenclatura de cuentas. |
| `dateCreated` | cadena | Alumno/administrador | Fecha de creación del objeto de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `datePublished` | cadena | Alumno/administrador | Fecha de publicación del objeto de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateUpdated` | cadena | Alumno/administrador | Fecha modificada del objeto de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `downloadable` | booleano | Alumno/administrador | Si el objeto de aprendizaje se puede descargar. |
| `duration` | entero | Administración | Duración del objeto de aprendizaje en segundos. Actualmente, este campo representa la duración total de todos los módulos con ritmo personalizado del curso. |
| `effectiveModifiedDate` | cadena | Alumno/administrador | Última fecha cuando se modifica el objeto de aprendizaje. |
| `effectivenessData` | cadena | Alumno/administrador | [forzado] Datos de efectividad del objeto de aprendizaje |
| `effectivenessIndex` | entero | Alumno/administrador | Índice de eficacia de un objeto de aprendizaje |
| `enrollmentType` | cadena | Alumno/administrador | Tipo de inscripción de un objeto de aprendizaje. Inscripción automática, Nominación de responsable, Aprobación de responsable e Inscripción automática |
| `extensionOverrides` | Matriz de objetos | Alumno/administrador | [forzado] nativeExtension:: Modificaciones de extensión en objetos de aprendizaje |
| `externalSkillNames` | Matriz de cadena | Alumno/administrador | Nombres de aptitudes externas asociadas a un objeto de aprendizaje |
| `gracePeriod` | entero | Alumno/administrador | Período de gracia de una certificación |
| `gradebookAllModules` | booleano | Alumno/administrador | Si el libro de calificaciones se aplica a todos los módulos del curso |
| `gradebookEnabled` | booleano | Alumno/administrador | Si el libro de calificaciones está habilitado para el curso |
| `gradebookPassingScore` | entero | Alumno/administrador | Puntuación de aprobado configurada para el libro de calificaciones del curso |
| `gradebookVisibleLearner` | booleano | Alumno/administrador | Si el libro de calificaciones está visible para los alumnos del curso |
| `hasOptionalLoResources` | booleano | Alumno/administrador | Si loResource del objeto de aprendizaje dado tiene algún módulo opcional presente |
| `hasPreview` | booleano | Alumno/administrador | Si el objeto de aprendizaje contiene el módulo de vista previa |
| `imageUrl` | cadena | Alumno/administrador | URL de miniatura del objeto de aprendizaje |
| `instanceSwitchEnabled` | booleano | Alumno (solo cursos) | Si el curso permite al alumno cambiar a otra instancia. La referencia de API muestra el campo para ambas funciones, pero las respuestas del administrador no lo incluyen |
| `isAdaptive` | booleano | Alumno/administrador | Si el objeto de aprendizaje es adaptable |
| `isAlternateComplete` | booleano | Administración | Si el objeto de aprendizaje ha sido completado de forma alternativa por otro objeto de aprendizaje |
| `isBookmarked` | booleano | Alumno/administrador | Indica si el objeto de aprendizaje está marcado. |
| `isEnhancedLP` | booleano | Alumno/administrador | Si el plan de aprendizaje es un objeto de aprendizaje mejorado |
| `isExternal` | booleano | Alumno/administrador | Si el objeto de aprendizaje es interno o externo |
| `isMqaEnabled` | booleano | Alumno/administrador | Si se activan varios intentos de prueba |
| `isPrerequisiteEnforced` | booleano | Alumno/administrador | ¿El orden de los objetos de aprendizaje necesarios se aplica en un objeto de aprendizaje o no? |
| `isSubLoOrderEnforced` | booleano | Alumno/administrador | ¿El orden de los subobjetos de aprendizaje se aplica en un objeto de aprendizaje o no? |
| `loFormat` | cadena | Alumno/administrador | Tipo de entrega del objeto de aprendizaje, por ejemplo, ONLINE/BLENDED/F2F/ACTIVITY/VC |
| `loResourceCompletionCount` | entero | Alumno/administrador | Número mínimo de loResources a consumir para completar el curso |
| `loSubType` | cadena | Alumno/administrador | Tipo del objeto de aprendizaje, como ONLINE, F2F, BLENDED, VC o basado en ACTIVIDAD |
| `loType` | cadena | Alumno/administrador | Tipo del objeto de aprendizaje, como curso, aprendizaje, programa, certificación, ayuda de trabajo |
| `localizedMetadata` | Matriz de objetos | Alumno/administrador | Objetos de metadatos localizados. Lea la configuración regional deseada y su nombre/descripción; no suponga que el índice de matriz cero es el idioma deseado. |
| `moduleResetEnabled` | booleano | Alumno/administrador | Habilitar restablecimiento del progreso del módulo para esta cuenta |
| `modulesMandatory` | booleano | Alumno/administrador | módulos obligatorios para una certificación |
| `multienrollmentEnabled` | booleano | Alumno (solo cursos) | Si el curso permite más de una instancia de inscripción para el alumno. La referencia de API muestra el campo para ambas funciones, pero las respuestas del administrador no lo incluyen |
| `prequisiteConstraints` | Matriz de objetos | Alumno/administrador | Restricciones de requisitos previos. La sintaxis prequisiteConstraints es la clave JSON pública. |
| `price` | Días | Alumno/administrador | Precio de los objetos de aprendizaje |
| `products` | Matriz de objetos | Alumno/administrador | [OBSOLETO] [aplicado] recomendaciónProducto:: Productos de recomendación para el objeto de aprendizaje |
| `rating` | objeto | Alumno/administrador | clasificación: Valoración de un objeto de aprendizaje |
| `recurVersion` | entero | Alumno/administrador | Versión recurrente de una certificación |
| `recurred` | booleano | Alumno/administrador | Si una certificación se ha repetido |
| `recurringMonths` | entero | Alumno/administrador | Meses recurrentes de una certificación |
| `retireOn` | cadena | Alumno/administrador | Fecha en la que se retiró el objeto de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `roles` | Matriz de objetos | Alumno/administrador | [OBSOLETO] [forzado] recommendationRole:: Funciones de recomendación para el objeto de aprendizaje |
| `rootCertificationId` | cadena | Alumno/administrador | Id. de certificación raíz pública para una cadena de certificación; utilice el resultado de detalles del alumno para la certificación correspondiente. |
| `sections` | Matriz de objetos | Alumno/administrador | [aplicado] secciones: secciones en LP |
| `showAggregatedResources` | booleano | Alumno/administrador | Mostrar los recursos de cursos constituyentes agregados en el nivel de ruta de aprendizaje |
| `state` | cadena | Alumno/administrador | Estado actual del objeto de aprendizaje. Los valores posibles son Publicado y Caducado |
| `tags` | Matriz de cadena | Alumno/administrador | Etiquetas asociadas a un objeto de aprendizaje |
| `unenrollmentAllowed` | booleano | Alumno/administrador | Si se permite que el alumno se dé de baja |
| `uniqueId` | cadena | Alumno/administrador | ID exclusivo asignado a un objeto de aprendizaje por el autor/administrador |
| `whoShouldTake` | Matriz de cadena | Alumno/administrador | Descripción de a quién se aplica el objeto de aprendizaje. Actualmente está limitado a Solo curso |

| Relación | Contexto de modelo publicado | Objetivo Y Significado |
| --- | --- | --- |
| `alternateCompletions` | Administración | learningObject: OA mediante las cuales se completó alternativamente esta OA. Devuelve sólo el último objeto de aprendizaje de este tipo. |
| `authors` | Alumno/administrador | usuario:: Autores del objeto de aprendizaje |
| `enrollment` | Administración | learningObjectInstanceEnrollment: Id. de inscripción principal de este objeto de aprendizaje para el usuario. |
| `instances` | Alumno/administrador | [forzado] learningObjectInstance:: Instancias asociadas a un objeto de aprendizaje |
| `prerequisiteLOs` | Alumno/administrador | [forzado] learningObject:: Requisitos previos de un objeto de aprendizaje |
| `recommendationProducts` | Alumno/administrador | recomendaciónProducto: Productos de recomendación para el objeto de aprendizaje |
| `recommendationRoles` | Alumno/administrador | recommendationRole:: Productos de recomendación para el objeto de aprendizaje |
| `skills` | Alumno/administrador | learningObjectSkill:: Aptitudes asociadas a un objeto de aprendizaje. En el caso del programa de aprendizaje y la certificación, ofrecerá todas las aptitudes de SubLo. |
| `subLOs` | Alumno/administrador | [forzado] learningObject:: Objetos de subaprendizaje contenidos en este objeto de aprendizaje. |
| `supplementaryLOs` | Alumno/administrador | [forzado] learningObject:: Contenido de ayuda de trabajo adicional para un objeto de aprendizaje |
| `supplementaryResources` | Alumno/administrador | [forzado] recurso:: Contenido complementario para la creación de un objeto de aprendizaje |

### `learningObjectInstance`

Los campos siguientes describen los modelos de respuesta, no el permiso para escribirlos. Un tipo de recurso, un estado de inscripción, una configuración de cuenta o una relación disponible pueden determinar qué valores se devuelven. La presencia de un modelo en la referencia no pone todas las operaciones a disposición de esa función.

| Atributo | Tipo JSON | Contexto de modelo publicado | Significado |
| --- | --- | --- | --- |
| `completionDeadline` | cadena | Alumno/administrador | Fecha límite de finalización de la instancia del objeto de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ. En el caso de las instancias de certificación, transcurrirá un número de días desde la fecha de inscripción. |
| `dateCreated` | cadena | Alumno/administrador | Fecha de creación de la instancia del objeto de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `enabledL1FeedbackForEachCourse` | booleano | Alumno/administrador | Si los comentarios de L1 están activados para cada curso del programa de aprendizaje sujeto a la configuración aplicada en el nivel del curso |
| `enrollmentDeadline` | cadena | Alumno/administrador | Fecha límite de inscripción de la instancia del objeto de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ. |
| `gamificationEnabled` | booleano | Alumno/administrador | Si la interacción está activada en la instancia de objeto de aprendizaje |
| `isAET` | booleano | Administración | ¿Es una instancia de AET? |
| `isDefault` | booleano | Alumno/administrador | ¿Es la instancia de objeto de aprendizaje predeterminada? |
| `isFlexible` | booleano | Alumno/administrador | Indica si el alumno puede elegir entre instancias de subregistro disponibles |
| `locale` | cadena | Alumno/administrador | Configuración regional asociada a la instancia |
| `localizedMetadata` | Matriz de objetos | Alumno/administrador | Objetos de metadatos localizados. Lea la configuración regional deseada y su nombre/descripción; no suponga que el índice de matriz cero es el idioma deseado. |
| `seatLimit` | entero | Alumno/administrador | Asiento máximo asignado al objeto de aprendizaje especificado. |
| `startDate` | cadena | Alumno/administrador | Fecha de inicio de la instancia del objeto de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ. |
| `state` | cadena | Alumno/administrador | Estado actual de la instancia del objeto de aprendizaje. Los valores posibles son Activo y Retirado |
| `timeZoneCode` | cadena | Administración | Código de zona horaria para la instancia de objeto de aprendizaje |
| `type` | cadena | Alumno/administrador | tipo |
| `unenrollmentDeadline` | cadena | Alumno/administrador | Fecha límite de anulación de inscripción de la instancia de objeto de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ. |
| `validity` | cadena | Alumno/administrador | Período de validez del objeto de aprendizaje. Si no está presente, entonces la validez es para siempre. Tendrá el siguiente formato: número seguido de duración. Para Ex:- 8d (significa 8 días) o 12m (significa 12 meses) o 1y (significa 1 año) etc |

| Relación | Contexto de modelo publicado | Objetivo Y Significado |
| --- | --- | --- |
| `badge` | Alumno/administrador | insignia: Insignia asociada a la instancia de objeto de aprendizaje |
| `enrollment` | Administración | [obligatoria] inscripción learningObjectInstance:: ID de inscripción de esta instancia de objeto de aprendizaje para el usuario. Actualmente, este campo solo estará disponible para cursos. |
| `l1FeedbackInfo` | Alumno/administrador | feedbackInfo:: Información de comentarios de L1 |
| `learningObject` | Alumno/administrador | learningObject: Objeto de aprendizaje asociado a la instancia de objeto de aprendizaje |
| `loResources` | Alumno/administrador | learningObjectResource:: Recursos de objetos de aprendizaje asociados a la instancia de objetos de aprendizaje |
| `subLoInstances` | Alumno/administrador | learningObjectInstance: Instancias de objetos de subaprendizaje asociadas a esta instancia de objeto de aprendizaje |

### `learningObjectInstanceEnrollment`

Los campos siguientes describen los modelos de respuesta, no el permiso para escribirlos. Un tipo de recurso, un estado de inscripción, una configuración de cuenta o una relación disponible pueden determinar qué valores se devuelven. La presencia de un modelo en la referencia no pone todas las operaciones a disposición de esa función.

| Atributo | Tipo JSON | Contexto de modelo publicado | Significado |
| --- | --- | --- | --- |
| `completionDeadline` | cadena | Alumno/administrador | Fecha límite de finalización de la inscripción de objetos de aprendizaje |
| `dateCompleted` | cadena | Alumno/administrador | Fecha en la que se completa la inscripción de objetos de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateEnrolled` | cadena | Alumno/administrador | Fecha de inscripción de la inscripción del objeto de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateStarted` | cadena | Alumno/administrador | Fecha de inicio de la inscripción de objetos de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `enrollmentSource` | cadena | Alumno/administrador | Origen de la inscripción de objetos de aprendizaje. Los valores posibles son SELF_ENROLL, ADMIN_ENROLL, MGR_ENROLL, MGR_APPROVAL, AUTO_ENROLL y LMS_MIGRATION |
| `hasPassed` | booleano | Alumno/administrador | [forzado] Si se pasa la inscripción de objetos de aprendizaje |
| `lastAccessDate` | cadena | Alumno/administrador | Fecha de finalización de acceso al contenido. No la última vez que el alumno visitó el contenido; el PATCH del curso de administrador actualiza este campo. |
| `previousExpiryDate` | cadena | Alumno/administrador | [aplicada] fecha de caducidad anterior de la certificación |
| `previousState` | cadena | Alumno/administrador | [forzado] estado de certificación anterior |
| `progressPercent` | entero | Alumno/administrador | [forzado] Porcentaje de progreso de la inscripción de objetos de aprendizaje |
| `purchasedPrice` | Días | Alumno/administrador | Precio adquirido del objeto de aprendizaje |
| `rating` | Días | Alumno/administrador | [Se ha forzado] la clasificación de un objeto de aprendizaje proporcionado por el alumno |
| `score` | Número | Alumno/administrador | [Se ha aplicado] la puntuación alcanzada en esta inscripción de objetos de aprendizaje |
| `state` | cadena | Alumno/administrador | Estado actual de la inscripción de objetos de aprendizaje. Los valores posibles son STARTED, ENROLLED, WAITING, PENDING_APPROVAL, PENDING_ACCEPTANCE, COMPLETED, EXPIRED, REJECTED, EXPIRING |
| `url` | cadena | Alumno/administrador | URL de prueba de certificación externa. El envío de pruebas de alumno utiliza esta clave pública. |

| Relación | Contexto de modelo publicado | Objetivo Y Significado |
| --- | --- | --- |
| `learner` | Alumno/administrador | usuario:: Identificador de alumno de inscripción de objetos de aprendizaje |
| `learnerBadge` | Alumno/administrador | userBadge: Insignia asociada a la inscripción de objetos de aprendizaje |
| `learningObject` | Alumno/administrador | learningObject: id de objeto de aprendizaje de la inscripción de objetos de aprendizaje |
| `loInstance` | Alumno/administrador | learningObjectInstance: Instancia de objeto de aprendizaje para la inscripción de objetos de aprendizaje |
| `loResourceGrades` | Alumno/administrador | [forzado] learningObjectResourceGrade:: ID de grado de recurso de objeto de aprendizaje válidos para este objeto de aprendizaje. Estará disponible solo para cursos. |

### `learningObjectResource`

Los campos siguientes describen los modelos de respuesta, no el permiso para escribirlos. Un tipo de recurso, un estado de inscripción, una configuración de cuenta o una relación disponible pueden determinar qué valores se devuelven. La presencia de un modelo en la referencia no pone todas las operaciones a disposición de esa función.

| Atributo | Tipo JSON | Contexto de modelo publicado | Significado |
| --- | --- | --- | --- |
| `analysisLaunchUrl` | cadena | Administración | Solo ayuda de trabajo y solo cuando loSubType es AI_COACH: la URL de reinicio de LTI para ver un análisis de AI Coach generado anteriormente, o una cadena vacía si todavía no existe ninguno |
| `checklistComment` | cadena | Administración | Comentario del revisor sobre la evaluación de la lista de comprobación |
| `checklistEvaluationStatus` | cadena | Alumno/administrador | Estado de la evaluación de la lista de comprobación: PENDIENTE, APROBADO, FALLIDO |
| `creditDuration` | BigDecimal | Alumno/administrador | Duración de crédito del módulo o sesión. Valor numérico sin formato cuya unidad se define en la nomenclatura de cuentas. |
| `externalReporting` | booleano | Alumno/administrador | Si es true, el módulo no debe enviar información de informes cuando se reproduce en Captivate Prime |
| `hasContentDrivenAttemptTracking` | booleano | Alumno/administrador | Si el recurso tiene habilitado el seguimiento de intentos controlados por contenido |
| `isChecklistMandatory` | booleano | Alumno/administrador | Si el tipo de recurso es ACTIVITY y el subtipo de recurso es CHECKLIST, el tipo de lista de comprobación puede ser obligatorio o no obligatorio |
| `isExpiredSubmission` | booleano | Administración | Si el envío ha caducado |
| `launchMode` | cadena | Alumno/administrador | Modo de inicio del módulo: EMBED se inicia dentro del reproductor; POPUP se inicia en una nueva ventana |
| `learnerAttemptInfo` | objeto | Administración | learnerAttemptInfo: Intentar la información del alumno en el objeto loResource especificado |
| `loResourceType` | cadena | Alumno/administrador | Tipo de recurso de objeto de aprendizaje. Los valores posibles son Content, Pre Work, Pre Test, Test Out |
| `localizedMetadata` | Matriz de objetos | Alumno/administrador | Objetos de metadatos localizados. Lea la configuración regional deseada y su nombre/descripción; no suponga que el índice de matriz cero es el idioma deseado. |
| `mandatory` | booleano | Administración | Si LOResource es obligatorio o no |
| `multipleAttempt` | objeto | Alumno/administrador | multipleAttempt: información de varios intentos del módulo |
| `multipleAttemptEnabled` | booleano | Alumno/administrador | Si varios intentos están habilitados en el nivel de módulo. |
| `previewEnabled` | booleano | Alumno/administrador | Si se trata de un módulo de previsualización |
| `resourceSessionState` | cadena | Administración | Presentar solo cuando el alumno está en LISTA DE ESPERA para la sesión de recursos |
| `resourceSubType` | cadena | Alumno/administrador | Tipo de actividad. Los valores posibles son Ninguno, Envío |
| `resourceType` | cadena | Alumno/administrador | Tipo de recurso. Los valores posibles son ELEARNING, ACTIVITY, F2F, VC |
| `sessionRecordingInfo` | Matriz de objetos | Alumno/administrador | sessionRecordingInfo:: Detalles de la grabación de la sesión. |
| `showChecklistComment` | booleano | Administración | Si el comentario del revisor está visible para el alumno |
| `showReviewerNameToLearner` | booleano | Administración | Si el nombre del revisor está visible para el alumno |
| `submissionDate` | cadena | Alumno/administrador | Fecha de presentación |
| `submissionEnabled` | booleano | Alumno/administrador | Si el envío de archivos para la actividad está habilitado o no |
| `submissionState` | cadena | Alumno/administrador | Estado de la presentación, a saber: PENDING_SUBMISSION, PENDING_APPROVAL, APPROVED |
| `submissionUrl` | cadena | Alumno/administrador | URL de envío de archivo para el recurso de registro de actividad de resourceSubType SUBMISSION |
| `timeSlot` | objeto | Alumno/administrador | timeSlot: Ranura de tiempo conflictiva |
| `vcHostingSystem` | cadena | Alumno/administrador | Sistema de alojamiento de VC - Adobe Connect, BJ, conector, etc |
| `version` | entero | Alumno/administrador | Versión del recurso de objeto de aprendizaje |
| `weight` | Días | Alumno/administrador | Peso del recurso de objeto de aprendizaje como porcentaje (0-100) |

| Relación | Contexto de modelo publicado | Objetivo Y Significado |
| --- | --- | --- |
| `checklistReviewedBy` | Administración | usuario:: Usuario que evaluó la lista de comprobación |
| `learningObject` | Alumno/administrador | learningObject: ID de objeto de aprendizaje (curso/ayuda de trabajo) del recurso de objeto de aprendizaje |
| `loInstance` | Alumno/administrador | learningObjectInstance: Instancia de objeto de aprendizaje del recurso de objeto de aprendizaje |
| `resources` | Alumno/administrador | recurso: Recursos basados en la configuración regional para este módulo |

### `resource`

Los campos siguientes describen los modelos de respuesta, no el permiso para escribirlos. Un tipo de recurso, un estado de inscripción, una configuración de cuenta o una relación disponible pueden determinar qué valores se devuelven. La presencia de un modelo en la referencia no pone todas las operaciones a disposición de esa función.

| Atributo | Tipo JSON | Contexto de modelo publicado | Significado |
| --- | --- | --- | --- |
| `CCCriteria` | cadena | Alumno/administrador | Dirección URL del contenido del recurso. Necesito usar un reproductor incrustable para jugar esto. Para F2F, será la ubicación de la sala de clases |
| `authorDesiredDuration` | entero | Alumno/administrador | Duración del objeto de aprendizaje definida por el autor |
| `avatarUrls` | Matriz de cadena | Administrador | URL de avatar de instructores |
| `captionData` | Matriz de cadena | Alumno/administrador | Datos de subtítulos para recursos de VÍDEO, incluidos idioma, URL y metadatos |
| `captionSourceUrl` | cadena | Alumno/administrador | URL de origen de subtítulos |
| `clearStateOnCmiExitNormal` | booleano | Alumno/administrador | [forzado] Borrar datos de estado en cmi.exit=normal |
| `completionDeadline` | cadena | Alumno/administrador | Fecha límite de finalización para recursos de tipo VC, F2F |
| `contentStructureInfoUrl` | cadena | Alumno/administrador | URL de información de estructura de contenido para recursos CAPI |
| `contentType` | cadena | Alumno/administrador | Tipo de contenido asociado al recurso. Los valores posibles son AICC, CP, DOC, OFFLINE, PDF, PPT, PR, SCORM12, SCORM2004, TINCAN, VIDEO, Clase virtual, Actividad, Clase, Adobe Connect |
| `contentZipSize` | entero | Alumno/administrador | Tamaño del código postal del contenido del recurso, si está disponible |
| `contentZipUrl` | cadena | Alumno/administrador | Dirección URL del código postal del contenido del recurso, si está disponible |
| `dateCreated` | cadena | Alumno/administrador | Fecha de creación del recurso. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateStart` | cadena | Alumno/administrador | Hora de inicio para recursos de tipo VC, F2F |
| `desiredDuration` | entero | Alumno/administrador | Duración deseada del recurso |
| `downloadUrl` | cadena | Alumno/administrador | URL de descarga del contenido del recurso, si está disponible |
| `extraData` | cadena | Alumno/administrador | Cualquier otro dato adicional para reproducir el recurso. |
| `hasQuiz` | booleano | Alumno/administrador | ¿Tiene contenido de prueba el recurso o no? |
| `hasToc` | booleano | Alumno/administrador | ¿Tiene o no el recurso una tabla de contenido? |
| `inferPassOnComplete` | booleano | Alumno/administrador | [forzado] Suponer aprobado para recursos de puntuación de prueba no basados en el estado de finalización |
| `instructorNames` | Matriz de cadena | Alumno/administrador | Nombres de instructores para recursos de clase virtual y F2F |
| `isDefault` | booleano | Alumno/administrador | Si el recurso es el predeterminado |
| `isExternalUrl` | booleano | Alumno/administrador | Si el archivo adjunto es una dirección URL externa |
| `launchUrl` | cadena | Alumno/administrador | Dirección URL de inicio asociada al módulo del objeto de aprendizaje |
| `locale` | cadena | Alumno/administrador | Configuración regional del recurso |
| `location` | cadena | Alumno/administrador | Dirección URL del contenido del recurso. Necesito usar un reproductor incrustable para jugar esto. Para F2F, será la ubicación de la sala de clases |
| `name` | cadena | Alumno/administrador | Nombre del recurso |
| `onlyQuiz` | booleano | Alumno/administrador | ¿El recurso solo tiene contenido de prueba o no? |
| `reportingInfo` | cadena | Alumno/administrador | Información de informes para este recurso |
| `reportingType` | cadena | Alumno/administrador | Tipo de informes. Los valores posibles son NONE, AICC, CAPI, SCORM12, SCORM2004, TINCAN |
| `roomLocation` | cadena | Alumno/administrador | Información de ubicación de clase virtual |
| `seatLimit` | entero | Alumno/administrador | Para F2f, será el número de asientos en el salón de clases |
| `timeZoneCode` | cadena | Alumno/administrador | Código de zona horaria de la sesión para recursos de tipo VC, F2F |
| `type` | cadena | Alumno/administrador | tipo |

| Relación | Contexto de modelo publicado | Objetivo Y Significado |
| --- | --- | --- |
| `room` | Alumno/administrador | habitación:: Habitación asociada al recurso |

### `learningObjectResourceGrade`

Los campos siguientes describen los modelos de respuesta, no el permiso para escribirlos. Un tipo de recurso, un estado de inscripción, una configuración de cuenta o una relación disponible pueden determinar qué valores se devuelven. La presencia de un modelo en la referencia no pone todas las operaciones a disposición de esa función.

| Atributo | Tipo JSON | Contexto de modelo publicado | Significado |
| --- | --- | --- | --- |
| `completed` | booleano | Alumno/administrador | Grado completado para loResource |
| `dateCompleted` | cadena | Alumno/administrador | Fecha en la que se completa la inscripción de recursos de objetos de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateStarted` | cadena | Alumno/administrador | Fecha de inicio de la inscripción de recursos de objetos de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateSuccess` | cadena | Alumno/administrador | Fecha de éxito de la inscripción de recursos de objetos de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `duration` | Días | Alumno/administrador | Tiempo en segundos dedicado a este recurso de objeto de aprendizaje |
| `hasPassed` | booleano | Alumno/administrador | Si se transfiere la inscripción de recursos de objetos de aprendizaje |
| `highestScore` | Días | Alumno/administrador | Puntuación más alta conseguida en esta inscripción de recursos de objetos de aprendizaje |
| `maxScore` | Días | Alumno/administrador | Puntuación máxima que se puede alcanzar en esta inscripción de recursos de objetos de aprendizaje |
| `progressPercent` | entero | Alumno/administrador | Porcentaje de progreso de la inscripción de recursos de objetos de aprendizaje |
| `score` | Días | Alumno/administrador | Puntuación conseguida en esta inscripción de recursos de objetos de aprendizaje |

| Relación | Contexto de modelo publicado | Objetivo Y Significado |
| --- | --- | --- |
| `loResource` | Alumno/administrador | learningObjectResource:: id de recurso de objeto de aprendizaje de inscripción de recurso de objeto de aprendizaje |

### `feedbackInfo`

Los campos siguientes describen los modelos de respuesta, no el permiso para escribirlos. Un tipo de recurso, un estado de inscripción, una configuración de cuenta o una relación disponible pueden determinar qué valores se devuelven. La presencia de un modelo en la referencia no pone todas las operaciones a disposición de esa función.

| Atributo | Tipo JSON | Contexto de modelo publicado | Significado |
| --- | --- | --- | --- |
| `questions` | Matriz de objetos | Alumno/administrador | feedbackQuestion: Preguntas sobre comentarios |
| `score` | entero | Alumno/administrador | Puntuación de votos |
| `showAutomatically` | booleano | Alumno/administrador | Si mostrar los comentarios automáticamente después de completarlos |

No se ha definido ninguna expansión de relación en este modelo de respuesta.

### `feedbackQuestion`

Los campos siguientes describen los modelos de respuesta, no el permiso para escribirlos. Un tipo de recurso, un estado de inscripción, una configuración de cuenta o una relación disponible pueden determinar qué valores se devuelven. La presencia de un modelo en la referencia no pone todas las operaciones a disposición de esa función.

| Atributo | Tipo JSON | Contexto de modelo publicado | Significado |
| --- | --- | --- | --- |
| `answer` | cadena | Alumno/administrador | Respuesta a la pregunta de comentarios |
| `localizedMetadata` | Matriz de objetos | Alumno/administrador | Objetos de metadatos localizados. Lea la configuración regional deseada y su nombre/descripción; no suponga que el índice de matriz cero es el idioma deseado. |
| `mandatory` | booleano | Alumno/administrador | ¿Es obligatoria esta pregunta? |
| `order` | entero | Alumno/administrador | El orden de la pregunta en la lista completa de preguntas de comentarios |
| `questionId` | cadena | Alumno/administrador | ID de pregunta de la pregunta de comentarios |
| `questionType` | cadena | Alumno/administrador | Tipo de pregunta de comentarios. Los valores posibles son l1Qualitative, likeability, scaleTen |
| `rangeEnd` | entero | Alumno/administrador | Fin del intervalo para preguntas de tipo NPS (aplicable solo en flujos de trabajo de formularios de comentarios nuevos) |
| `rangeStart` | entero | Alumno/administrador | Inicio del intervalo para preguntas de tipo NPS (aplicable solo en flujos de trabajo de formularios de comentarios nuevos) |
| `textMaxLength` | entero | Alumno/administrador | Longitud máxima de respuesta permitida para preguntas cualitativas o de tipo de texto (aplicable solo en flujos de trabajo de formularios de comentarios nuevos) |

No se ha definido ninguna expansión de relación en este modelo de respuesta.

### `sessionConflict`

Los campos siguientes describen los modelos de respuesta, no el permiso para escribirlos. Un tipo de recurso, un estado de inscripción, una configuración de cuenta o una relación disponible pueden determinar qué valores se devuelven. La presencia de un modelo en la referencia no pone todas las operaciones a disposición de esa función.

Este modelo no tiene atributos de negocio en su forma publicada; usar sus relaciones.

| Relación | Contexto de modelo publicado | Objetivo Y Significado |
| --- | --- | --- |
| `course` | Alumno/administrador | learningObject: Curso de la sesión conflictiva |
| `courseInstance` | Alumno/administrador | learningObjectInstance: Curso Instancia de sesión conflictiva |
| `learningObjectResource` | Alumno/administrador | learningObjectResource:: LO Recurso de la sesión conflictiva |
| `rootLearningObject` | Alumno/administrador | learningObject: Objeto de aprendizaje raíz de un curso conflictivo |
| `rootLearningObjectInstance` | Alumno/administrador | learningObjectInstance: Instancia de objeto de aprendizaje del recurso de objeto de aprendizaje |

### `recommendation`

Los campos siguientes describen los modelos de respuesta, no el permiso para escribirlos. Un tipo de recurso, un estado de inscripción, una configuración de cuenta o una relación disponible pueden determinar qué valores se devuelven. La presencia de un modelo en la referencia no pone todas las operaciones a disposición de esa función.

| Atributo | Tipo JSON | Contexto de modelo publicado | Significado |
| --- | --- | --- | --- |
| `externalSkills` | objeto | Alumno/administrador | Detalles de la aptitud externa por la que se recomendó el objeto de aprendizaje |
| `internalSkills` | objeto | Alumno/administrador | Detalles de la aptitud interna por la que se recomendó el objeto de aprendizaje |
| `reason` | Matriz de cadena | Alumno/administrador | Motivo de recomendación |
| `reasonModel` | Matriz de objetos | Alumno/administrador | recommendationReasonModel:: Motivo de recomendación |

| Relación | Contexto de modelo publicado | Objetivo Y Significado |
| --- | --- | --- |
| `learningObject` | Alumno/administrador | learningObject: ID de objeto de aprendizaje recomendado |

### `learningObjectPreview`

Los campos siguientes describen los modelos de respuesta, no el permiso para escribirlos. Un tipo de recurso, un estado de inscripción, una configuración de cuenta o una relación disponible pueden determinar qué valores se devuelven. La presencia de un modelo en la referencia no pone todas las operaciones a disposición de esa función.

| Atributo | Tipo JSON | Contexto de modelo publicado | Significado |
| --- | --- | --- | --- |
| `catalogLabels` | Matriz de objetos | Alumno/administrador | [forzado] catalogLabel:: Etiquetas de catálogo asociadas al objeto de aprendizaje especificado |
| `imageUrl` | cadena | Alumno/administrador | URL de miniatura del objeto de aprendizaje |
| `localizedMetadata` | Matriz de objetos | Alumno/administrador | Objetos de metadatos localizados. Lea la configuración regional deseada y su nombre/descripción; no suponga que el índice de matriz cero es el idioma deseado. |

No se ha definido ninguna expansión de relación en este modelo de respuesta.

### `loInstanceSummary`

Los campos siguientes describen los modelos de respuesta, no el permiso para escribirlos. Un tipo de recurso, un estado de inscripción, una configuración de cuenta o una relación disponible pueden determinar qué valores se devuelven. La presencia de un modelo en la referencia no pone todas las operaciones a disposición de esa función.

| Atributo | Tipo JSON | Contexto de modelo publicado | Significado |
| --- | --- | --- | --- |
| `asOf` | cadena | Alumno/administrador | Marca de tiempo de la respuesta más reciente |
| `completionCount` | entero | Alumno/administrador | Recuento de alumnos que ya han completado la instancia de objeto de aprendizaje especificada |
| `enrollmentCount` | entero | Alumno/administrador | Recuento de inscripciones en la instancia de learningObject dada |
| `seatLimit` | entero | Alumno/administrador | Número máximo de puestos permitidos en la instancia de learningObject dada |
| `waitlistCount` | entero | Alumno/administrador | Recuento de alumnos en la cola de espera de inscripción |
| `waitlistLimit` | entero | Alumno/administrador | Número máximo de listas de espera configuradas en una instancia de objeto de aprendizaje |

No se ha definido ninguna expansión de relación en este modelo de respuesta.

## Extremo 1

**GET /learningObjects**

**Propósito:** Mostrar objetos de aprendizaje.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 70 rpm |
| Administrador | `admin:read` | 500 rph |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadena | Opcional | Opcional | Rutas de acceso de recursos relacionados. Utilice las rutas de acceso específicas del rol en este punto final y en la Sección 5. |
| `page[cursor]` | Consulta | cadena | Opcional | Opcional | Continuación devuelta por la solicitud anterior. Omitir en la primera solicitud; mantener rol, filtros, ordenación e incluye sin cambios. |
| `page[limit]` | Consulta | entero | Opcional; predeterminado `10` | Opcional; predeterminado `10` | Tamaño de página: default 10; máximo 10 con un include no vacío y 100 sin include. Utilice 10 en los ejemplos. |
| `filter.loTypes` | Consulta | Cadenas separadas por comas | Opcional; predeterminado `"course"`; permitido: `course`, `learningProgram`, `jobAid`, `certification` | Opcional; predeterminado `"course"`; permitido: `course`, `learningProgram`, `jobAid`, `certification` | Elija el filtro en función del tipo de objeto de aprendizaje. |
| `filter.catalogIds` | Consulta | Cadenas separadas por comas | Opcional | Opcional | Mencione los ID de catálogo para filtrar el resultado |
| `filter.learnerState` | Consulta | Cadenas separadas por comas | Opcional; permitido: `enrolled`, `completed`, `started`, `notenrolled` | No publicado | Elija el filtro en función del estado del alumno en las opciones disponibles. |
| `filter.bookmarks` | Consulta | booleano | Opcional | Opcional | Elija si desea filtrar en función de los marcadores. No se aplicará ningún otro filtro o campo si elige esta opción, excepto page_limit, page_offset e includes. |
| `sort` | Consulta | cadena | Opcional; predeterminado `"name"`; permitido: `name`, `date`, `dateCreated`, `dateEnrolled`, `-name`, `-date`, `dueDate`, `-dateCreated`, `-dateEnrolled`, `effectiveness`, `rating`, `-rating`, `-recommendationScore` | Opcional; predeterminado `"name"`; permitido: `name`, `date`, `-name`, `-date`, `dueDate`, `effectiveness`, `rating`, `-rating` | Elija el tipo de ordenación que se aplicará a los resultados. La clasificación basada en la puntuación de recomendación solo se aplicará a los objetos de aprendizaje habilitados para PRL |
| `filter.cityName` | Consulta | Cadenas separadas por comas | Opcional | No publicado | Mencione el nombre exacto de la ciudad para filtrar los resultados. |
| `filter.lo.locationId` | Consulta | Cadenas separadas por comas | Opcional | No publicado | Filtrar objetos de aprendizaje por id. de ubicación (configuración regional predeterminada de la cuenta). Acepta uno o más valores de ruta jerárquica: sólo país, país\|estado o país\|estado\|ciudad. Los identificadores son devueltos por /data/filters?type=structureLocations. |
| `filter.announcedGroups` | Consulta | Cadenas separadas por comas | Opcional | No publicado | Mencione los ID de grupo de anuncios para filtrar resultados. |
| `filter.skillName` | Consulta | Cadenas separadas por comas | Opcional | No publicado | Mencione el nombre exacto de la aptitud para filtrar resultados. |
| `filter.skill.level` | Consulta | Cadenas separadas por comas | Opcional | No publicado | Mencione los niveles de aptitud exactos para filtrar resultados. |
| `filter.tagName` | Consulta | Cadenas separadas por comas | Opcional | No publicado | Mencione el nombre exacto de la etiqueta para filtrar los resultados. |
| `language` | Consulta | Cadenas separadas por comas | Opcional | No publicado | Idiomas a considerar. Ej.:- en, fr, ja, etc. |
| `ids` | Consulta | Cadenas separadas por comas | Opcional | Opcional | Como máximo, 10 ID públicos para este recurso. Búsqueda directa; no lo combine con un ejemplo de búsqueda filtrada ni dependa de la paginación ordinaria. |
| `filter.duration.range` | Consulta | Cadenas separadas por comas | Opcional | No publicado | Los intervalos de duración de las menciones están separados por comas, p. ej. &quot;filter.duration.range=0-200,300-1200&quot;. |
| `filter.priceRange` | Consulta | Cadenas separadas por comas | Opcional | No publicado | Mencione los rangos de precios separados por comas, p. ej. &quot;filter.priceRange=0-200,300-1200&quot;. |
| `filter.price` | Consulta | cadena | Opcional; permitido: `free`, `paid` | No publicado | Establezca filter.price=paid para obtener solo objetos de aprendizaje de pago. filter.price=free para obtener objetos de aprendizaje gratuitos |
| `filter.loFormat` | Consulta | Cadenas separadas por comas | Opcional; permitido: `Activity`, `Blended`, `Classroom`, `Self Paced`, `Virtual Classroom` | No publicado | Mencione uno o más tipos de entrega para aplicar como filtro |
| `filter.jobAidType` | Consulta | cadena | Opcional; permitido: `AI_COACH` | No publicado | Filtrar objetos de aprendizaje por tipo de ayuda de trabajo (solo se aplica al filtrar ayudas de trabajo) |
| `filter.ignoreHigherOrderLOEnrollment` | Consulta | booleano | Opcional | No publicado | Establezca filter.ignoreHigherOrderLOEnrollment=true para mostrar los cursos que forman parte de un objeto de aprendizaje de orden superior y el alumno está inscrito. El valor predeterminado es false, que indica que los cursos forman parte de un objeto de aprendizaje de orden superior y en los que el alumno no está inscrito no se enumerarán |
| `filter.ignoreEnhancedLP` | Consulta | booleano | Opcional; predeterminado `true` | Opcional; predeterminado `true` | Establezca filter.ignoreEnhancedLP=false para mostrar los programas de aprendizaje mejorados; el valor predeterminado es true. |
| `sortLanguage` | Consulta | Cadenas separadas por comas | Opcional | Opcional | El orden en el que los resultados de la búsqueda deben ordenarse por idioma. Se utiliza con parámetros de ordenación como el nombre. Se pueden pasar un máximo de 4 valores |
| `filter.creationDate.range` | Consulta | Cadenas separadas por comas | Opcional | Opcional | Filtro de intervalo de tiempo CreationDate. Solo se puede pasar un intervalo de tiempo, la matriz [startTime, endTime], tanto la hora de inicio como la de finalización deben estar en formato ISO 8601 |
| `filter.excludeAdaptiveLps` | Consulta | booleano | Opcional | Opcional | Excluir los programas de aprendizaje adaptables de los resultados de búsqueda |
| `filter.alternateCompleteLo.mode` | Consulta | cadena | Opcional; permitido: `union`, `intersection` | Opcional; permitido: `union`, `intersection` | Filtre los objetos de aprendizaje en función del estado de finalización alternativo. Valores permitidos: unión (incluir objetos de aprendizaje completos alternativos junto a los resultados normales), intersección (devolver sólo objetos de aprendizaje completos alternativos) |
| `filter.alternateCompleteLo.exclude` | Consulta | cadena | Opcional; permitido: `completed` | Opcional; permitido: `completed` | Excluir estados de alumno de resultados de finalización alternativos. Solo se aplica cuando se establece filter.alternativeCompleteLo.mode. Valores permitidos: completado |

### Comenzar con Una lista limpia

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

Cada registro `data[]` es un `learningObject`. Lea `attributes.localizedMetadata[].name` en lugar de `attributes.name`. Una página correcta vacía puede significar que no hay contenido accesible coincidente; inspeccione la continuación antes de declarar finalizado un análisis.

### Filtros y ordenación de alumnos

- El tipo de objeto de aprendizaje predeterminado es `course`, no los cuatro tipos. Para incluir rutas de aprendizaje, use `learningProgram`; los programas mejorados también necesitan `filter.ignoreEnhancedLP=false`.
- Obtener id. de catálogo de `GET /catalogs`; nombres de aptitud/etiqueta/ciudad del alumno `GET /data`; valores de etiqueta y ubicación estructurados del alumno `GET /data/filters`. La referencia de identificador en la sección 6 distingue los nombres, los valores de jerarquía y los ID.
- `filter.bookmarks=true` selecciona los marcadores personales del llamador. Mantener sólo la paginación e incluir controles; no lo combine con otros filtros.
- `ids` es una búsqueda directa de un máximo de 10 identificadores de objeto de aprendizaje conocidos, no una intersección con todos los filtros de búsqueda. Conservar los identificadores devueltos y no asumir el orden de entrada.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&filter.learnerState=enrolled,started,completed&sort=dueDate&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=learningProgram&filter.ignoreEnhancedLP=false&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`dueDate`, `dateEnrolled` y `-dateEnrolled` requieren un subconjunto explícito de estado de alumno de `enrolled`, `started` y `completed`. `dateCreated` y `-dateCreated` se rechazan cuando se solicita `jobAid`. Utilice sólo símbolos de ordenación en la tabla de parámetros del rol; `-dueDate` no se muestra.

### Solicitudes del administrador

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&page[limit]=10&sort=-date
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Utilice sólo filtros de administrador efectivos para una lista de administradores. No confíe en las opciones `sortLanguage`, `filter.creationDate.range`, `filter.excludeAdaptiveLps` o `filter.alternateCompleteLo` para limitar los resultados del administrador, aunque aparezcan en la referencia. `dueDate` no proporciona un orden de fecha de vencimiento de administrador y puede devolver una advertencia de metadatos con HTTP 200. Prefiera `name`, `-name`, `date`, `-date` u otro orden compatible aplicable.

Una lista de administradores no es la vista del alumno seleccionado. No añade la relación de inscripción solo de alumno. Utilice el token de alumno correspondiente para la detección de alumnos o las rutas de inscripción de administrador para las asignaciones de un alumno en particular.

### Agregar una expansión admitida

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=instances,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resuelva la vinculación de `instances` y `skills` mediante la sección 5. Use los detalles de objeto de aprendizaje, no esta lista, para expandir módulos a través de `instances.loResources.resources`.

### Errores y advertencias

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Filtros de marcadores incompatibles | 400; INCORRECT_FIELD_VALUE | &#x200B;1. Desarrollador: elimine de la llamada de marcador el catálogo, el estado del alumno, la aptitud, la etiqueta, el idioma, los ID, el precio, la duración, la entrega y otros filtros. 2. Desarrollador: iniciar una solicitud de marcador limpio solo con controles de paginación/inclusión. 3. Administrador/autor: el hecho de que no haya cambios en la IU corrige combinaciones de parámetros incompatibles. |
| Orden de fecha de vencimiento/inscripción sin los estados de alumno necesarios | 400; INCORRECT_FIELD_VALUE | &#x200B;1. Desarrollador: agregue filter.learnerState=enrolled,started,completed o elija otra ordenación permitida. 2. Desarrollador: reinicie la paginación después de cambiar la consulta. 3. Administrador/autor: no se necesita ningún cambio de interfaz de usuario para esta regla de formato. |
| Ciudad desconocida o grupo de anuncios no disponible | 400; BAD_REQUEST | &#x200B;1. Desarrollador: obtenga los valores de ciudad mediante /data y grupos de anuncios mediante la solicitud userGroups del alumno. 2. Administrador: compruebe el grupo del alumno y la audiencia del anuncio cuando falte un grupo. 3. Autor: compruebe el contenido deseado solo después de que el valor de filtro y la audiencia sean correctos. |
| Página demasiado grande o lote de ID; inclusión no válida | 400; PAGE_LIMIT_OVER_MAX, BAD_REQUEST o diagnóstico de ruta de modelo | &#x200B;1. Desarrollador: utilice el tamaño de página 10, un máximo de 10 ID y un include compatible. 2. Desarrollador: mover la expansión del módulo al detalle LO. 3. Administrador de integración: comprobar sólo concede permisos si la respuesta indica por separado un error de autorización. |

Un resultado positivo de abono, recomendación o visibilidad no es una prueba de inscripción automática, un derecho de pago, puestos disponibles, requisitos previos satisfechos o permiso de lanzamiento. La configuración de publicación, uso compartido e instancia sigue siendo válida.

### Clasificación de paginación e inclusión

- **Paginación:** Cursor; omita la página[cursor] en la primera solicitud. Con los identificadores, no dependen de la paginación de listas ordinaria. Utilice las reglas separadas de la Sección 5 para la ruta del marcador.
- **Ordenación:** Los valores predeterminados y los valores específicos del rol se encuentran en la tabla de parámetros. Se aplican las restricciones de fecha/estado de inscripción anteriores.
- **Incluye:** relaciones de objetos de aprendizaje y de soporte de administrador. Comience con instancias y, a continuación, skills.skillLevel.skill. Las rutas de módulo que contienen loResources pertenecen a solicitudes de detalle.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 2

**GET /learningObjects/{id}**

**Propósito:** Recuperar un objeto de aprendizaje.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 15 rpm |
| Administrador | `admin:read` | 500 rph |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadena | Opcional | Opcional | Rutas de acceso de recursos relacionados. Utilice las rutas de acceso específicas del rol en este punto final y en la Sección 5. |
| `id` | Trazado | cadena | Obligatorio | Obligatorio | Mencione el ID del objeto de aprendizaje para el que se solicitan los datos, que está sujeto a los permisos necesarios |

### Limpiar llamadas de alumno y administrador

Obtenga el ID de objeto de aprendizaje del resultado `GET /learningObjects` de la función coincidente.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  }
}
```

Esta respuesta abreviada muestra una vinculación, no instancias o aptitudes completamente ampliadas. Una solicitud de alumno está sujeta a la visibilidad del alumno. El contexto administrativo no es la vista personal de otro alumno.

### Expandir una página de detalles

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill,enrollment
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Use el recorrido exacto de la vinculación en la Sección 5. La relación de solo alumno `enrollment` es una inscripción principal, no el historial completo de inscripciones de varias instancias. La llamada del administrador la omite intencionadamente.

Para los nombres y descripciones, seleccione la entrada deseada en `attributes.localizedMetadata`. Una configuración regional o ruta de acceso de inclusión válida no crea traducciones que faltan ni renuncia a permisos. `instances.badge` y `skills.skillLevel.badge` configurados son definiciones de insignia, no prueba de una adjudicación.

### Errores y advertencias

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Identificador de objeto de aprendizaje desnudo, mal formado o de tipo incorrecto | 400; BAD_REQUEST | &#x200B;1. Desarrollador: utilice el ID público exacto de GET /learningObjects, incluido su prefijo de tipo. 2. Desarrollador: codifique el ID como un valor de ruta y conserve mayúsculas y minúsculas. 3. Administrador/autor: si no hay ninguna configuración de IU, se corrige un identificador mal formado. |
| Objeto de aprendizaje desconocido o invisible en el contexto del alumno | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Desarrollador: redescubra el elemento con el token de alumno y el host regional previstos. 2. Administrador: compruebe el contenido del catálogo, el estado activado, el uso compartido y la pertenencia a grupos de alumnos. 3. Autor: confirmar la publicación/ciclo de vida y las instancias previstas. |
| Nombre de inclusión incorrecto o profundidad excesiva | 400; MODEL_PATH_DOESNT_EXIST o TOO_LONG_MODEL_PATH | &#x200B;1. Desarrollador: comience por include=instance y, a continuación, extienda una relación a la vez. 2. Desarrollador: quite los nombres de los atributos/contenedores y mantenga cada trazado de puntos dentro de siete segmentos. 3. Administrador/autor: compruebe la configuración de contenido sólo cuando una relación válida no tenga datos relevantes. |

No agregue `userId` para convertir esta solicitud en la vista de otro alumno. Considere cualquier URL de inicio o descarga devuelta como confidencial y úsela solo en su contexto autorizado.

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna; esta es una lectura de un solo recurso.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** Ambas funciones admiten el gráfico de objetos de aprendizaje publicado; la inscripción de alumnos y otros campos limitados a funciones siguen siendo específicos de cada función. Una llamada limpia, instancias y, a continuación, instance.loResources.resources se muestran arriba.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 3

**POST /learningObjects/query**

**Propósito:** Consulte los objetos de aprendizaje.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 70 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de la solicitud:** JSON de filtro plano opcional. Los ejemplos independientes anteriores muestran la forma compatible; el cuerpo no es un recurso de inscripción o objeto de aprendizaje.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadena | Opcional | No publicado | Rutas de acceso de recursos relacionados. Utilice las rutas de acceso específicas del rol en este punto final y en la Sección 5. |
| `page[cursor]` | Consulta | cadena | Opcional | No publicado | Continuación devuelta por la solicitud anterior. Omitir en la primera solicitud; mantener rol, filtros, ordenación e incluye sin cambios. |
| `page[limit]` | Consulta | entero | Opcional; predeterminado `10` | No publicado | Tamaño de página: default 10; máximo 10 con un include no vacío y 100 sin include. Utilice 10 en los ejemplos. |
| `sort` | Consulta | cadena | Opcional; predeterminado `"name"`; permitido: `name`, `date`, `dateCreated`, `dateEnrolled`, `-name`, `-date`, `dueDate`, `-dateCreated`, `-dateEnrolled`, `effectiveness`, `rating`, `-rating`, `-recommendationScore` | No publicado | Elija el tipo de ordenación que se aplicará a los resultados. La clasificación basada en la puntuación de recomendación solo se aplicará a los objetos de aprendizaje habilitados para PRL |
| `body` | Cuerpo | objeto JSON | Opcional | No publicado | El cuerpo de JSON se describe por separado a continuación. Una lista de campos de respuesta no es una lista de escritura permitida. |

### Campos de cuerpo

Este POST lee los datos; no crea un objeto de aprendizaje. El cuerpo es un **objeto JSON plano** con claves de puntos literales. Coloque `include`, `page[cursor]`, `page[limit]` y `sort` en la dirección URL. No utilice un contenedor JSON:API ni un campo de cuerpo `pageLimit` para controlar la solicitud.

| Clave del cuerpo | Tipo JSON | Significado Y Fuente De Entrada |
| --- | --- | --- |
| `filter.loTypes` | Conjunto de cadenas | curso, aprendizaje, programa, certificación, jobAid; curso predeterminado. |
| `filter.catalogIds` | Conjunto de cadenas | Los ID de catálogo de los GET/catálogos están en el contexto del alumno. |
| `filter.learnerState` | Conjunto de cadenas | inscrito, iniciado, completado, no inscrito. |
| `filter.bookmarks` | Booleano | true selecciona marcadores personales; no combinar con otros filtros. |
| `filter.cityName` | Conjunto de cadenas | Valores de ciudad exactos de los datos/GET del alumno. |
| `filter.lo.locationId` | Conjunto de cadenas | Valores de jerarquía de /data/filters?type=structureLocations. |
| `filter.announcedGroups` | Conjunto de cadenas | ID de grupo de anuncios de alumno disponibles. |
| `filter.skillName` | Conjunto de cadenas | Nombres de aptitudes configurados, no identificadores de aptitudes. |
| `filter.skill.level` | Conjunto de cadenas | Los valores de nivel configurados, como 2, no son identificadores de nivel de aptitud compuestos. |
| `filter.tagName` | Conjunto de cadenas | Nombres de etiqueta configurados exactos. |
| `language` | Conjunto de cadenas | Buscar idiomas como en y fr; no traduce el contenido. |
| `ids` | Conjunto de cadenas | Como máximo 10 OA públicas; búsqueda directa en lugar de una intersección de búsqueda. |
| `filter.duration.range` | Conjunto de cadenas | Rangos numéricos como 0-200 y 300-1200. |
| `filter.priceRange` | Conjunto de cadenas | Rangos de precios numéricos. Mantén la ortografía exacta de esta clave. |
| `filter.price` | Cadena | gratis o de pago. |
| `filter.loFormat` | Conjunto de cadenas | Actividad, Combinado, Clase, Personalizado, Clase virtual. |
| `filter.jobAidType` | Cadena | AI_COACH, para consultas de ayuda de trabajo. |
| `filter.ignoreHigherOrderLOEnrollment` | Booleano | Controla la inclusión de cursos constitutivos en la búsqueda de alumnos; no una concesión de acceso. |
| `filter.ignoreEnhancedLP` | Booleano | Valor predeterminado: true; false para incluir programas de aprendizaje mejorados. |
| `filter.excludeAdaptiveLps` | Booleano | Excluir programas de aprendizaje adaptables de la búsqueda de alumnos. |
| `filter.excludeIgnoredRecommendations` | Booleano | Excluir objetos de aprendizaje recomendados ignorados. |
| `filter.creationDate.range` | Matriz de dos cadenas de marca de tiempo | Un rango de inicio/fin ISO-8601 para el tiempo de creación. |
| `sortLanguage` | Conjunto de cadenas | Como máximo, cuatro valores de ordenación de idiomas. |
| `filter.alternateCompleteLo.mode` | Cadena | unión o intersección. |
| `filter.alternateCompleteLo.exclude` | Cadena | completado; requiere modo. |
| `filter.authors` | Matriz de objetos | authorId y authorType; Interno o Externo, no mezclado en una solicitud. |
| `filter.recommendationProducts` | Matriz de objetos | Nombre y niveles del producto configurados. |
| `filter.recommendationRoles` | Matriz de objetos | Nombre de función y niveles configurados. |
| `filter.advanced.catalogLabel` | Matriz de matrices | Identificadores de valor de etiqueta; O dentro de cada fila y Y en las filas. |
| `filter.advanced.tagName` | Matriz de matrices | Cadenas de etiqueta exactas; O dentro de cada fila y Y en las filas. |
| `filter.availability` | Conjunto de cadenas | asientoDisponible y/o lista de esperaDisponible; como máximo dos valores. |
| `filter.session.range` | Conjunto de cadenas | Intervalos de marca de tiempo en el formulario startTime_endTime; final tras inicio, inicio no en el pasado, lapso máximo 365 días. |

Se aplican las restricciones de ordenación/filtro de la lista de GET del alumno. Las expresiones avanzadas de etiqueta/etiqueta permiten un máximo de 10 filas AND externas y 20 alternativas OR por fila. Por ejemplo, dos filas significan que ambas condiciones deben coincidir; los valores dentro de una fila son alternativas. Utilice cadenas de etiqueta reales o ID de valor de etiqueta de catálogo de la cuenta de destino.

### Preparar una consulta de sólo lectura

**Permiso:** `learner:read`. **Requisitos previos:** un alumno registrado, acceso al catálogo adecuado y contenido publicado. El primer cuerpo a continuación no necesita ningún ID de cuenta de ejemplo; los datos devueltos aún dependen del acceso de ese alumno.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "filter.loTypes": [
    "course"
  ]
}
```

**Respuesta ilustrativa**

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

**Confirmar:** lea los tipos e ID de objeto de aprendizaje devueltos, inspeccione la continuación y abra un registro seleccionado mediante `GET /learningObjects/{id}`. Un resultado vacío es un resultado válido para el contenido accesible no coincidente.

### Agregar un filtro de catálogo e incluye

Reemplace `123` por un id. de catálogo devuelto por el alumno `GET /catalogs`. Mantén el mismo contexto de alumno.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name&include=instances,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "filter.loTypes": [
    "course",
    "learningProgram"
  ],
  "filter.catalogIds": [
    "123"
  ],
  "filter.ignoreEnhancedLP": false
}
```

Resuelva `data[].relationships.instances` y `skills` mediante la sección 5. No agregue `ids` a un ejemplo destinado a mostrar filtros de búsqueda combinados, porque los identificadores seleccionan una ruta de búsqueda diferente. Para los detalles de módulo/contenido, siga un Id. de objeto de aprendizaje devuelto con `GET /learningObjects/{id}`.

### Notas de entrada

- Los controles de URL tienen prioridad sobre los controles de cuerpo; utilice la dirección URL de forma coherente, incluso al continuar con una consulta de POST.
- Los filtros de autor aceptan objetos, no una lista de cadenas. Obtenga los ID o tipos de autor de los metadatos de autor de objetos de aprendizaje. No mezcle tipos de autor internos y externos en un filtro.
- Los valores de ciudad/ubicación/etiqueta son valores configurados de la Sección 6. `filter.cityName=["true"]` no es un ejemplo significativo de ciudad.
- Disponibilidad describe los resultados disponibles; no se reserva un asiento. Los filtros de sesión no anulan la visibilidad ni la política de inscripción.
- Este no es un punto final de búsqueda de texto libre. No invente un objeto de consulta `q` o anidado.

### Errores y advertencias

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Envolvente del cuerpo o tipo de campo incorrecto | 400 o un filtro no aplicado; no dependen del rechazo | &#x200B;1. Desarrollador: envía un objeto plano con claves de puntos literales y matrices/valores booleanos JSON reales. 2. Desarrollador: sitúe los controles de paginación/inclusión/ordenación en la dirección URL y confirme los tipos de objeto de aprendizaje y el contexto de catálogo devueltos. 3. Administrador/autor: ningún cambio de IU repara un cuerpo con una forma incorrecta. |
| Tipos de autores mixtos | 400; INCORRECT_FILTER | &#x200B;1. Desarrollador: enviar sólo objetos de autor internos o externos en una consulta. 2. Desarrollador: utilice los identificadores y tipos devueltos para los metadatos del autor del objeto de aprendizaje. 3. Autor/administrador: confirme el contenido creado previsto si un filtro de autor válido no coincide. |
| Expresión avanzada de etiqueta/etiqueta no válida | 400; diagnóstico de entrada/filtro | &#x200B;1. Desarrollador: mantenga un máximo de 10 filas AND y 20 valores OR por fila y use cadenas o ID válidos. 2. Administrador: compruebe las etiquetas de catálogo configuradas y su uso. 3. Autor: confirme las etiquetas aplicadas al contenido publicado. |
| Ciudad, disponibilidad o intervalo no válidos | 400; BAD_REQUEST o INCORRECT_FIELD_VALUE | &#x200B;1. Desarrollador: obtener valores de ciudad/ubicación configurados; utilice sólo los valores de disponibilidad permitidos y los límites de intervalo válidos. 2. Administrador/autor: confirme la configuración de la instancia/sesión y la ubicación pertinente. 3. Desarrollador: iniciar una nueva consulta después de corregir el filtro. |

### Clasificación de paginación e inclusión

- **Paginación:** Cursor. Omita primero; repita el POST con el mismo cuerpo y otros controles cuando continúe. Una URL siguiente no sustituye al cuerpo del POST.
- **Ordenación:** El objeto de aprendizaje ordena los valores del extremo 1; pase sort en la dirección URL. Para ordenaciones de fechas de vencimiento/inscripción, establezca el subconjunto de estados de alumno necesario en el cuerpo.
- **Incluir:** Solo alumno. Comience sin incluir, añada instancias y, a continuación, skills.skillLevel.skill. No utilice rutas loResources en esta consulta.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 4

**GET /learningObjects/isMemberOfVisibleCatalogs**

**Propósito:** Comprobar la pertenencia al catálogo visible.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 15 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `ids` | Consulta | Cadenas separadas por comas | Obligatorio | No publicado | ID de curso necesarios separados por comas; máximo 10 valores enviados, incluidos duplicados. |

### Solicitud

Obtener id. de curso de `GET /learningObjects?filter.loTypes=course`. Envíe una lista separada por comas, no una matriz JSON en la dirección URL.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/isMemberOfVisibleCatalogs?ids=course:77341,course:77342
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Respuesta

```json
{
  "course:77341": true,
  "course:77342": false
}
```

Cada ID de curso único, solicitado y bien formado, es una clave. `true` indica la pertenencia a un catálogo visible para el alumno, incluida la ruta de catálogo predeterminada de la cuenta. `false` cubre la no pertenencia, la falta de un curso o un curso fuera de la cuenta; no es una prueba de que un curso no exista a nivel mundial. Los duplicados se contraen en la salida, pero el límite del ID enviado sigue contando los valores enviados.

No se trata de un permiso de objeto de aprendizaje completo ni de una comprobación de idoneidad de inscripción. Un resultado positivo no establece la publicación, puestos disponibles, un plazo abierto, requisitos previos, inscripción automática o un derecho pagado.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Id. que faltan o están vacíos o sintaxis de consulta incorrecta | 400; Falta parámetro o BAD_REQUEST | &#x200B;1. Desarrollador: proporcione identificadores no vacíos como identificadores públicos separados por comas, sin corchetes, comillas ni comas dobles. 2. Desarrollador: los ID de uso devueltos por la lista de cursos de alumno. 3. Administrador/autor: ningún cambio de IU corrige la entrada faltante o mal formada. |
| Tipo de objeto de aprendizaje no de curso | 400; BAD_REQUEST | &#x200B;1. Desarrollador: elimine el programa de aprendizaje, la certificación y los ID de ayuda de trabajo de esta llamada solo de curso. 2. Desarrollador: en su lugar, utilice los flujos de trabajo de detalles de objetos de aprendizaje admitidos. 3. Administrador: compruebe el uso compartido de catálogos solo para ver una identidad de curso válida. |
| Más de 10 ID enviados | 400; BAD_REQUEST | &#x200B;1. Desarrollador: dividir las solicitudes en lotes de un máximo de 10 valores enviados, incluidos los duplicados. 2. Desarrollador: conservar cada solicitud errónea como un error; no fabrique un mapa falso exitoso. 3. Administrador de integración: ningún permiso adicional aumenta este límite de lote. |

Para obtener un resultado falso válido que deba investigar, **Admin** comprueba los catálogos > Contenido, estado habilitado, uso compartido y el grupo del alumno de prueba. **El autor** comprueba la publicación y las instancias por separado; la condición de miembro por sí sola no responde a esas preguntas.

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna; tapa del lote 10.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado para ninguno de los roles; la respuesta es un mapa booleano directo. La función de administrador no es compatible.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 5

**GET /learningObjects/{id}/relatedLO**

**Propósito:** Recuperar aprendizaje relacionado.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 15 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadena | Opcional | No publicado | Rutas de acceso de recursos relacionados. Utilice las rutas de acceso específicas del rol en este punto final y en la Sección 5. |
| `limit` | Consulta | entero | Opcional; predeterminado `5` | No publicado | Éste es el límite superior del número de objetos de aprendizaje relacionados que se devolverán |
| `id` | Trazado | cadena | Obligatorio | No publicado | Mencione el ID del objeto de aprendizaje para el que se solicitan los datos, que está sujeto a los permisos necesarios |
| `type` | Consulta | cadena | Opcional; predeterminado `"recommendations"`; permitido: `recommendations`, `learningPrograms`, `sourceAlternateLOs` | No publicado | Tipo de objetos de aprendizaje relacionados que se van a obtener. La recomendación devolverá los objetos de aprendizaje recomendados, mientras que los programas de aprendizaje devolverán los programas de aprendizaje relacionados |

### Recuperar aprendizaje relacionado

Utilice un ID de objeto de aprendizaje de la lista/detalle de objeto de aprendizaje. Para `sourceAlternateLOs`, el destino debe ser un curso o un programa de aprendizaje.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77342",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Secure Cloud Operations"
          }
        ]
      }
    }
  ],
  "meta": {
    "count": 1
  }
}
```

### Modos de relación

| tipo | Significado | Distinción importante |
| --- | --- | --- |
| recomendaciones | Aprendizaje relacionado recomendado; defecto | Los datos de recomendación y la visibilidad del alumno determinan a los candidatos |
| programas de aprendizaje | Programas de aprendizaje relacionados | No es sinónimo de clasificación de recomendación |
| sourceAlternateLOs | Alternativas visibles que pueden completar el objeto de aprendizaje | Solo objetivos del curso/programa de aprendizaje; no el historial completado del alumno. |

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=learningPrograms&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=sourceAlternateLOs&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Agregue `instances.badge` para las definiciones de insignia configuradas cuando sea necesario. Siga el objeto de aprendizaje y los identificadores de instancia devueltos; un elemento relacionado no se convierte en una inscripción. `meta.count` puede exceder el número devuelto después de aplicar el límite, y cero candidatos visibles pueden devolver una lista correcta vacía.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Id. de origen no válido o valor de tipo no admitido | 400; BAD_REQUEST o FIELD_TYPE_INCORRECT | &#x200B;1. Desarrollador: redescubra el objeto de aprendizaje de origen y elija uno de los valores de tipo publicados. 2. Administrador: confirme el acceso del catálogo/audiencia del alumno. 3. Autor: confirmar la publicación y la configuración de aprendizaje de padres/hijos o alternativo prevista. |
| Destino de certificación o ayuda de trabajo para alternativas de origen | 400; BAD_REQUEST | &#x200B;1. Desarrollador: Utilice un destino de curso o programa de aprendizaje para objetos de aprendizaje alternativos de origen. 2. Autor/administrador: confirmar que se ha configurado una relación de finalización alternativa para ese destino. 3. Desarrollador: no inferir finalización alternativa de una lista de recomendaciones vacía o no relacionada. |
| No hay resultados | 200; lista de datos vacía | &#x200B;1. Desarrollador: confirme el alumno y el modo solicitado, y distinga una lista vacía de un error. 2. Administrador: confirme las recomendaciones pertinentes y el uso compartido de catálogos. 3. Autor: confirmar contenido publicado relacionado o alternativo; no amplíe el acceso para rellenar una lista opcional. |

Use un `limit` positivo. Recommendations y los modos de programa relacionados limitan los resultados a 10. Las alternativas de origen consideran como máximo 50 candidatos visibles; ninguno de los dos modos proporciona una exportación del cursor.

### Clasificación de paginación e inclusión

- **Paginación:** Límite superior N, valor predeterminado 5. No se publica la continuación de cursor/desplazamiento; meta.count no es prueba de una secuencia de página.
- **Ordenación:** No hay ningún parámetro de ordenación; utilice el orden devuelto específico del modo.
- **Incluir:** Solo alumno. Comience con instancias y, a continuación, instance.badge; usa los detalles de objetos de aprendizaje para necesidades de contenido más profundas.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 6

**GET /learningObjects/{loId}/appliedCertification**

**Propósito:** Resolver una certificación aplicable.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 70 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadena | Opcional | No publicado | Rutas de acceso de recursos relacionados. Utilice las rutas de acceso específicas del rol en este punto final y en la Sección 5. |
| `loId` | Trazado | cadena | Obligatorio | No publicado | ID de objeto de aprendizaje público de GET /learningObjects. Consulte los requisitos y tipos de objetos de aprendizaje admitidos a continuación. |

### Elija el ID raíz

1. Recupere la certificación utilizando el punto final de detalles del objeto de aprendizaje.
2. Leer `data.attributes.rootCertificationId`. Utilice el ID de certificación pública devuelto sin cambios.
3. Llame al punto final de resolución con el mismo contexto de alumno. No sustituya un ID de instancia/inscripción ni suponga que la última versión es la raíz.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "certification:2202",
    "type": "learningObject",
    "attributes": {
      "loType": "certification",
      "rootCertificationId": "certification:2201",
      "recurVersion": 2,
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Certification"
        }
      ]
    }
  }
}
```

En el ejemplo se muestra la raíz de entrada y una versión resuelta diferente. La inscripción no recurrente del alumno en la cadena se considera en primer lugar, en el orden de repetición de la versión. De lo contrario, se selecciona la última versión de certificación no recurrente y no eliminada. El objeto de aprendizaje seleccionado aún debe pasar la visibilidad del alumno; esta no es una promesa incondicional de devolver la última versión publicada o una versión visible anterior.

### Expandir la certificación resuelta

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification?include=subLOs.instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

El `data.id` principal de la respuesta es el Id. de certificación resuelto. Use su vinculación `instances` para una operación de instancia posterior y `subLOs` para identificar cursos constituyentes. No siga utilizando el ID raíz como si identificara la instancia de la versión devuelta.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| ID mal formado, tipo incorrecto o certificación no raíz | 400; BAD_REQUEST o diagnóstico de entrada | &#x200B;1. Desarrollador: obtenga el ID de certificación raíz del detalle de certificación del alumno y conserve el prefijo de certificación. 2. Desarrollador: no aprobar ningún curso, instancia o ID de inscripción. 3. Administrador: confirme la cadena de certificación deseada si la versión o raíz devuelta no es la esperada. |
| No hay certificación aplicable o visible | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Desarrollador: compruebe el alumno y la cuenta que ha iniciado sesión, y vuelva a descubrir la certificación con ese alumno. 2. Administrador: confirme el uso compartido del catálogo y la configuración de certificación/versión. 3. Autor/administrador: confirmar el ciclo de vida y el contenido disponible; no utilice la identidad de administrador como anulación de alumno. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna; se resuelve un objeto de aprendizaje aplicable.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** Solo alumno. Comenzar con instancias; subLOs.instance puede identificar el aprendizaje constitutivo. Lea data.id como la versión resuelta, no como la raíz de entrada.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 7

**GET /learningObjects/{loId}/instance/{loInstanceId}**

**Propósito:** Recuperar una instancia.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 15 rpm |
| Administrador | `admin:read` | No se ha publicado ninguna tasa por operación |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadena | Opcional | Opcional | Rutas de acceso de recursos relacionados. Utilice las rutas de acceso específicas del rol en este punto final y en la Sección 5. |
| `loId` | Trazado | cadena | Obligatorio | Obligatorio | ID de objeto de aprendizaje público de GET /learningObjects. Consulte los requisitos y tipos de objetos de aprendizaje admitidos a continuación. |
| `loInstanceId` | Trazado | cadena | Obligatorio | Obligatorio | ID de instancia de detalle de objeto de aprendizaje con include=instance. Seleccione una instancia del mismo objeto. |

### Seleccione una instancia del objeto de aprendizaje

Obtener `loId` y `loInstanceId` hasta `GET /learningObjects/{id}?include=instances`. Utilice el ID de instancia devuelto completo en lugar de un ID de inscripción o un número de programación adivinado.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001",
    "type": "learningObjectInstance",
    "attributes": {
      "isDefault": true,
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Default Instance"
        }
      ]
    },
    "relationships": {
      "loResources": {
        "data": [
          {
            "id": "course:77341_88001_99001_0",
            "type": "learningObjectResource"
          }
        ]
      }
    }
  }
}
```

Esta respuesta de instancia abreviada se vincula a sus módulos, pero no los expande. Inspect creó fechas/plazos, configuración de licencias y relaciones disponibles antes de ofrecer una opción de inscripción. Una definición de instancia no es una inscripción de alumno ni una reserva de licencias activas.

### Expandir módulos

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001?include=loResources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001?include=loResources.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resuelva `data.relationships.loResources.data[]` a `learningObjectResource` y, a continuación, la relación de `resources` de cada módulo a `resource`. Para obtener una insignia configurada, use `include=badge`. Para la inscripción del alumno, donde esté disponible, utilice la relación `enrollment` del modelo del alumno; no es una relación de administrador. El modelo de instancia describe la vinculación de inscripción para los cursos; no se supone que todos los objetos de aprendizaje tienen el mismo vínculo.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Par LO/instancia mal formado o no coincidente | 400; BAD_REQUEST | &#x200B;1. Desarrollador: tome ambos ID de la misma respuesta de detalle de objeto de aprendizaje y codifíquelos sin cambios. 2. Desarrollador: no sustituya un ID de inscripción de usuario como loInstanceId. 3. Administrador/autor: confirmar la instancia seleccionada en el objeto de aprendizaje deseado cuando se ha conservado un ID antiguo. |
| El alumno no puede ver el objeto de aprendizaje | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Desarrollador: pruebe la detección con el alumno y la cuenta previstos. 2. Administrador: confirme el contenido del catálogo/uso compartido y la pertenencia a grupos. 3. Autor: confirmar el estado publicado/ciclo de vida y las instancias previstas. |
| Datos de detalle vacíos o parciales | La respuesta correcta puede carecer de un recurso de instancia utilizable | &#x200B;1. Desarrollador: inspeccionar datos y diagnósticos, y redescubrir las instancias actuales. 2. Administrador/autor: compruebe si la instancia se ha retirado, reemplazado o eliminado y seleccione la instancia disponible prevista. 3. Desarrollador: no trate HTTP 200 solo como evidencia de que una instancia se puede inscribir o iniciar. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna; una sola instancia.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** Ambas funciones admiten relaciones de instancia aplicables. Se muestra una llamada de limpieza, loResources y loResources.resources. La inscripción de alumnos sigue siendo solo de alumnos.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 8

**GET /learningObjects/{loId}/instance/{loInstanceId}/conflictingSessions**

**Propósito:** Recuperar sesiones conflictivas.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 15 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadena | Opcional | No publicado | Rutas de acceso de recursos relacionados. Utilice las rutas de acceso específicas del rol en este punto final y en la Sección 5. |
| `page[offset]` | Consulta | entero | Opcional; predeterminado `0` | No publicado | Posición inicial no negativa; valor predeterminado 0. Esta operación utiliza la paginación de desplazamiento, no un cursor. |
| `page[limit]` | Consulta | entero | Opcional; predeterminado `10` | No publicado | Tamaño de página: use de 1 a 10, incluso cuando no esté incluido. |
| `loId` | Trazado | cadena | Obligatorio | No publicado | ID de objeto de aprendizaje público de GET /learningObjects. Consulte los requisitos y tipos de objetos de aprendizaje admitidos a continuación. |
| `loInstanceId` | Trazado | cadena | Obligatorio | No publicado | ID de instancia de detalle de objeto de aprendizaje con include=instance. Seleccione una instancia del mismo objeto. |

### Buscar sesiones superpuestas

Utilice el objeto de aprendizaje y los ID de instancia seleccionados de los detalles del objeto de aprendizaje. Se trata de una comprobación del contexto del alumno; no reserva plaza ni inscribe al alumno.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-conflict-id",
      "type": "sessionConflict",
      "relationships": {
        "course": {
          "data": {
            "id": "course:77342",
            "type": "learningObject"
          }
        },
        "courseInstance": {
          "data": {
            "id": "course:77342_88003",
            "type": "learningObjectInstance"
          }
        },
        "learningObjectResource": {
          "data": {
            "id": "course:77342_88003_99002_0",
            "type": "learningObjectResource"
          }
        },
        "rootLearningObject": {
          "data": {
            "id": "learningProgram:9102",
            "type": "learningObject"
          }
        },
        "rootLearningObjectInstance": {
          "data": {
            "id": "learningProgram:9102_91021",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

Lea las relaciones del conflicto en lugar de esperar el título del curso o la hora de la sesión como atributos raíz. `course` identifica el curso conflictivo; `rootLearningObject` puede identificar el programa de aprendizaje que lo contiene u otro objeto de aprendizaje raíz. Mantenga la vinculación de instancia y módulo específica cuando muestre el conflicto.

### Expandir detalles de conflicto

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10&include=learningObjectResource
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10&include=learningObjectResource.resources,course,courseInstance
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resuelva los recursos de contenido/entrega del módulo para la información de sesión aplicable. Una lista correcta vacía significa que no hay conflictos devueltos para ese contexto de solicitud; no es una prueba de puestos disponibles, un derecho pagado o la elegibilidad de inscripción. Los datos de conflicto pueden cambiar a medida que cambian las programaciones y las inscripciones.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Par de objeto de aprendizaje/instancia o destino de ayuda de trabajo incorrecto | 400; BAD_REQUEST | &#x200B;1. Desarrollador: utilice una instancia del mismo objeto de aprendizaje y no envíe un destino de ayuda de trabajo. 2. Administrador/autor: inspeccionar la instancia de curso/programa prevista y su asignación de sesión. 3. Desarrollador: repita la lectura con los identificadores devueltos corregidos. |
| Desplazamiento negativo, límite no válido o inclusión | 400; BAD_REQUEST, PAGE_LIMIT_OVER_MAX o diagnóstico de ruta de modelo | &#x200B;1. Desarrollador: comenzar desplazamiento en 0, mantener el límite de páginas de 1 a 10 y utilizar relaciones publicadas. 2. Desarrollador: utilice la misma función/instancia y los mismos controles de paginación normales en solicitudes posteriores. 3. Administrador/autor: ningún cambio en la interfaz de usuario corrige la paginación negativa o un nombre de relación no válido. |
| Error de recuperación de conflictos | diagnóstico de entrada/servicio; no es una lista de conflictos vacía | &#x200B;1. Desarrollador: mantener el estado y los detalles de la respuesta saneada; no reemplace el error sin conflictos. 2. Administrador/autor: compruebe las sesiones de instancias pertinentes si el error es específico de una instancia configurada. 3. Desarrollador: proporcionar identificadores corregidos y la respuesta al soporte si una lectura válida sigue fallando. |

### Clasificación de paginación e inclusión

- **Paginación:** Desplazamiento, valor predeterminado 0; tamaño de página predeterminado/máximo 10. Siga a continuación cuando se le proporcione, de lo contrario avance por el tamaño de página solicitado y detenerse en una página de terminal vacía.
- **Ordenación:** No se ha publicado ninguna ordenación configurable; no dependen de un pedido personalizado.
- **Incluir:** Solo alumno. Comience con learningObjectResource y, a continuación, learningObjectResource.resources. course y courseInstance pueden proporcionar el contexto correspondiente.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 9

**GET /learningObjects/{loId}/instance/{loInstanceId}/l1Feedback**

**Propósito:** Recupere el formulario de comentarios de L1.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 15 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `loId` | Trazado | cadena | Obligatorio | No publicado | ID de objeto de aprendizaje público de GET /learningObjects. Consulte los requisitos y tipos de objetos de aprendizaje admitidos a continuación. |
| `loInstanceId` | Trazado | cadena | Obligatorio | No publicado | ID de instancia de detalle de objeto de aprendizaje con include=instance. Seleccione una instancia del mismo objeto. |

### Recuperar el formulario antes de enviar respuestas

Utilice el curso o el programa de aprendizaje y sus ID de instancia seleccionados de los detalles del objeto de aprendizaje. La instancia debe tener comentarios activados. Un formulario disponible no es por sí mismo permiso para enviar antes de completar el aprendizaje requerido.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/l1Feedback
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-feedback-form-id",
    "type": "feedbackInfo",
    "attributes": {
      "score": 0,
      "showAutomatically": true,
      "questions": [
        {
          "questionId": "1",
          "questionType": "scaleTen",
          "mandatory": true,
          "order": 1,
          "rangeStart": 1,
          "rangeEnd": 10
        }
      ]
    }
  }
}
```

Leer `data.attributes.questions[]` directamente. Estos son objetos de pregunta incrustados, no una relación denominada `questions`. Conserva cada uno de los `questionId` y `questionType` devueltos. Respete `mandatory`, `rangeStart`, `rangeEnd` y `textMaxLength` cuando se devuelvan esos campos. El ejemplo es un formulario con una pregunta de escala; no reutilice esa pregunta para una instancia con un formulario diferente.

`showAutomatically` describe la configuración de presentación de comentarios. El id. del formulario no sustituye al id. de inscripción de alumnos utilizado por `POST /enrollments/{id}/l1Feedback`. Obtenga el ID de inscripción en la lista o el detalle de inscripción de alumnos.

### Configurar comentarios en la interfaz de usuario

1. **Administrador:** inspecciona el formulario asignado a la instancia específica del curso o programa de aprendizaje.
2. En las cuentas que utilicen formularios reutilizables, comprueba **los formularios de comentarios** y la configuración de **comentarios del alumno** del curso. Las instancias existentes pueden conservar su formulario asignado.
3. En la interfaz de usuario de comentarios existente, compruebe **Configuración > Comentarios** y la configuración de comentarios de L1 de la instancia.
4. Para un curso de un programa de aprendizaje, compruebe la configuración de comentarios por curso del programa y la configuración de comentarios de instancia de curso; un conmutador no reemplaza al otro.
5. **Desarrollador:** vuelva a recuperar el formulario después de realizar cambios de configuración antes de crear las respuestas.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Los comentarios están deshabilitados o no hay ningún formulario disponible | 400; OBJECT_DOESNT_EXIST; Los comentarios no están activados para el objeto de aprendizaje solicitado | &#x200B;1. Desarrollador: confirme los ID de curso/programa e instancia exactos. 2. Administrador: active o compruebe los comentarios de esa instancia y verifique el formulario asignado en la interfaz de usuario de comentarios correspondiente. 3. Desarrollador: repetir esta GET antes de presentar; no invente las preguntas que faltan. |
| Tipo de objeto de aprendizaje no admitido o par no válido | 400; INCORRECT_FIELD_VALUE o BAD_REQUEST | &#x200B;1. Desarrollador: utilice un curso o un programa de aprendizaje y una instancia que pertenezca a él. 2. Administrador: comprueba el curso de formación previsto y la selección de instancias. 3. Desarrollador: no infiera la compatibilidad de la API de certificación de una función de comentarios ofrecida en otra parte de la interfaz de usuario. |
| El alumno no puede recuperar el objeto de aprendizaje | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Desarrollador: utilice el alumno deseado y la región o cuenta correcta. 2. Administrador: consulte uso compartido de catálogos/audiencia. 3. Autor: confirmar la publicación y las instancias previstas. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna; un formulario.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado para ninguno de los roles. Lea las preguntas como atributos y utilice el punto final de envío de comentarios independiente para las respuestas.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 10

**POST /learningObjects/{loId}/instance/{loInstanceId}/refreshCompletion**

**Propósito:** Actualizar finalización adaptable.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:write` | 10 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `loId` | Trazado | cadena | Obligatorio | No publicado | ID de objeto de aprendizaje público de GET /learningObjects. Consulte los requisitos y tipos de objetos de aprendizaje admitidos a continuación. |
| `loInstanceId` | Trazado | cadena | Obligatorio | No publicado | ID de instancia de detalle de objeto de aprendizaje con include=instance. Seleccione una instancia del mismo objeto. |

### Utilizar solo para el aprendizaje adaptativo elegible

Esta acción revierte la finalización del alumno que ha iniciado sesión en un **curso adaptable o programa de aprendizaje adaptable**. Borra el resultado de finalización y aprobación de esa instancia. Para un curso, también devuelve las inscripciones de módulos inactivos del alumno a un estado activo o en espera, envía una notificación de progreso y activa la recuperación de cualquier finalización alternativa que dependa de ella. No se trata de un comando de lectura, de marcado completo genérico, de un reinicio de módulo o de una actualización de caché.

**Permiso:** `learner:write`. **Cuerpo:** ninguno. **Tipos de objetos de aprendizaje admitidos:** `course` y `learningProgram` con el requisito previo de contenido adaptable.

### Requisitos previos

1. **Administrador/autor:** confirme que el destino es aprendizaje adaptable configurado para el alumno de prueba; no cambie la configuración de cursos no relacionados simplemente para que esta llamada esté disponible.
2. **Desarrollador:** obtenga los ID de objeto de aprendizaje/instancia de los detalles de objeto de aprendizaje y confirme la inscripción de alumno actual a través de `GET /enrollments` o sus detalles.
3. El alumno debe estar inscrito y completado en la instancia pertinente. Para un curso, deben existir módulos obligatorios aplicables para ese alumno.
4. La opción de actualización de finalización se comprueba antes del cambio. Un registro completado no convierte automáticamente cada solicitud de actualización en elegible.
5. Utilice una cuenta de prueba y una confirmación deliberada del alumno porque la acción cambia el progreso del aprendizaje.

### Solicitud y respuesta

Reemplace ambos ID por el curso adaptable previsto y su instancia. Deja el cuerpo vacío.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/refreshCompletion
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

Para un programa de aprendizaje, utilice sus propios objetos de aprendizaje e ID de instancia:

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/learningProgram:9102/instances/learningProgram:9102_91021/refreshCompletion
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Confirme el resultado

1. Vuelva a leer la misma inscripción de alumno, utilizando el ID de inscripción obtenido antes del cambio, a menos que la respuesta/detección identifique una inscripción actual diferente.
2. Inspect `state`, `dateCompleted`, `progressPercent` y los grados de módulo aplicables, no solo el estado HTTP.
3. Vuelva a leer los detalles del objeto de aprendizaje/instancia para ver el contenido aplicable del alumno. Actualice cualquier vista de aplicación que muestre un aprendizaje completado.
4. No prometas que las insignias o todos los informes descendentes permanecerán sin cambios. La acción envía una notificación de progreso y deshace cualquier finalización alternativa que dependa de esta finalización. Revise el flujo de trabajo de alumno previsto con el administrador antes de utilizarlo.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| No inscrito | 400; errorId ERROR_NOT_ENROLLED cuando se devuelve | &#x200B;1. Desarrollador: Recupere la inscripción de alumno actual y verifique los ID de objeto de aprendizaje y de instancia. 2. Administrador: inspeccione al alumno en el curso o programa de destino y en la instancia seleccionada. 3. Desarrollador: utilizar el contexto de inscripción real; no agregue otro ID de usuario a esta operación de solo uso. |
| No completado | 400; errorId ERROR_NOT_COMPLETED cuando se devuelve | &#x200B;1. Desarrollador: lea el estado/fecha de inscripción Completed antes de llamar a refresh. 2. Administrador: inspeccionar el registro de finalización del alumno y la instancia seleccionada. 3. Desarrollador: no utilice refreshCompletion para marcar el aprendizaje incompleto como completado. |
| No apto para actualización de finalización | 400; errorId ERROR_NOT_ELIGIBLE_FOR_ROLLBACK cuando se devuelve | &#x200B;1. Desarrollador: detenga los reintentos automáticos y vuelva a leer el contenido o la inscripción de alumnos. 2. Administrador/autor: inspeccionar la configuración adaptable y los requisitos de finalización aplicables. 3. Desarrollador: solicitar la actualización solo a través del flujo de trabajo elegible previsto; no anula las reglas de aprendizaje. |
| Destino no adaptable o no válido | 400; un curso o programa de aprendizaje que no es adaptable devuelve el título `An internal error occurred` | &#x200B;1. Desarrollador: confirme el tipo de ID público y que la instancia le pertenece. 2. Administrador/autor: comprobar que el contenido deseado es adaptable. 3. Desarrollador: no sustituyan a un curso ordinario, certificación o ayuda de trabajo. |

El estado es 400 para estas categorías de error públicas, pero puede aparecer un nombre de flujo ascendente en `errorId` en lugar de en `code`. Una solicitud rechazada también puede llevar el título `An internal error occurred`, por lo que debe coincidir con el estado HTTP, `title` y `source.info`, no con el nombre en mayúsculas. Use la respuesta completa, como se explica en la Sección 39.

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado. La respuesta correcta está vacía; utilice las GET de inscripción/detalle posteriormente.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 11

**GET /learningObjects/{loId}/instance/{loInstanceId}/summary**

**Propósito:** Recuperar un resumen de instancia.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 80 rpm |
| Administrador | `admin:read` | No se ha publicado ninguna tasa por operación |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `loId` | Trazado | cadena | Obligatorio | Obligatorio | ID de objeto de aprendizaje público de GET /learningObjects. Consulte los requisitos y tipos de objetos de aprendizaje admitidos a continuación. |
| `loInstanceId` | Trazado | cadena | Obligatorio | Obligatorio | ID de instancia de detalle de objeto de aprendizaje con include=instance. Seleccione una instancia del mismo objeto. |
| `excludeCompletionCount` | Consulta | booleano | Opcional | No publicado | Si se excluye el recuento de finalizaciones como parte del resumen de instancias de LOI, la exclusión del recuento puede mejorar el rendimiento |

### Recuperar recuentos de una instancia

Utilice un ID de instancia devuelto por el detalle de objeto de aprendizaje, no un ID de inscripción.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-summary-id",
    "type": "loInstanceSummary",
    "attributes": {
      "seatLimit": 30,
      "enrollmentCount": 18,
      "waitlistCount": 2,
      "completionCount": 8,
      "waitlistLimit": 10
    }
  }
}
```

El resumen proporciona información a nivel de instancia. La aplicabilidad del campo varía según el tipo de objeto de aprendizaje y la configuración disponible. Un límite/recuento de plazas no es una reserva ni una garantía de que una inscripción posterior tenga éxito. Mantenga el ID de instancia real alejado de los detalles de objeto de aprendizaje para otras operaciones de instancia; un ID de registro resumido no es un identificador de inscripción o de instancia para crearse uno mismo.

### Opción de recuento de finalización del alumno

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary?excludeCompletionCount=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`excludeCompletionCount` es un parámetro de alumno. El recuento de omisiones de finalización no es igual que el de finalizaciones cero. No se publica como un control de consulta del administrador.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Identificadores de objeto/instancia incorrectos | 400 o resultado de detalle inutilizable | &#x200B;1. Desarrollador: redescubrir la instancia en el objeto de aprendizaje previsto; conservar ambos ID completos. 2. Administrador/autor: inspeccionar la instancia y el ciclo de vida seleccionados si un identificador más antiguo ya no se resuelve. 3. Desarrollador: inspeccionar datos y diagnósticos en lugar de sustituir los recuentos cero por un error. |
| Acceso del alumno o contenido no disponible | Falta el diagnóstico de acceso o no hay un resumen utilizable | &#x200B;1. Desarrollador: verifique el contexto del alumno y el host regional. 2. Administrador: compruebe el catálogo/audiencia y la instancia seleccionada. 3. Autor: confirmar el ciclo de vida del contenido cuando proceda; no considere un resumen no disponible como capacidad activa. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna; un resumen.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado. Los recuentos son atributos, no relaciones que expandir. Usar detalles de objeto de aprendizaje/instancia para recursos vinculados.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 12

**GET /preview/learningObjects**

**Propósito:** Recuperar metadatos de vista previa en un lote.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 15 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `ids` | Consulta | Cadenas separadas por comas | Obligatorio | No publicado | ID de objeto de aprendizaje públicos separados por comas requeridos; máximo de 100 ID enviados. Sin paginación ni inclusión. |

### Recuperar metadatos ligeros de objetos de aprendizaje conocidos

Obtenga los ID de objeto de aprendizaje públicos a través del alumno `GET /learningObjects`. Esta operación no es una previsualización del reproductor de contenido, una previsualización de creación ni una exportación de borrador sin restricciones.

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects?ids=course:77341,learningProgram:9102
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-course-preview-id",
      "type": "learningObjectPreview",
      "attributes": {
        "imageUrl": "https://example.com/images/cloud-security.png",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    },
    {
      "id": "example-program-preview-id",
      "type": "learningObjectPreview",
      "attributes": {
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Learning Path"
          }
        ]
      }
    }
  ]
}
```

El modelo de vista previa contiene atributos ligeros de `imageUrl`, `catalogLabels` y `localizedMetadata`. Conservar el ID de objeto de aprendizaje de entrada para operaciones de detalle, instancia o inscripción de objeto de aprendizaje; no sustituir un ID de recurso de previsualización.

El lote acepta como máximo **100 ID de objeto de aprendizaje enviados**. La descripción de los ID genéricos de la referencia de API indica 10; esta operación de previsualización tiene su propio límite de 100 ID. El ejemplo mantiene el lote pequeño. Los registros invisibles o no disponibles se pueden omitir en un resultado de lote, por lo que debe comparar los registros devueltos con el conjunto solicitado en lugar de utilizar la posición de la matriz.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Faltan ID, ID mal formados o lote excesivo | 400; Parámetro necesario o diagnóstico BAD_REQUEST | &#x200B;1. Desarrollador: proporcione identificadores de objeto de aprendizaje públicos válidos separados por comas, con un máximo de 100 valores enviados. 2. Desarrollador: quitar corchetes JSON, comillas, tokens vacíos y identificadores de otra familia de recursos. 3. Administrador/autor: ninguna configuración de IU corrige un lote formado incorrectamente o de gran tamaño. |
| Menos registros de previsualización de los solicitados | 200; lista de datos abreviada | &#x200B;1. Desarrollador: mantenga los ID de objeto de aprendizaje originales y verifique el acceso a través de la detección/detalle de alumnos. 2. Administrador: compruebe el uso compartido del catálogo y la audiencia del alumno. 3. Autor: comprobar la publicación/ciclo de vida cuando proceda; no suponga que una vista previa que falta prueba la eliminación global. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna; Sólo lotes de ID, máximo 100. No agregue controles de cursor/desplazamiento/página.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado. La vista previa de metadatos no tiene expansión de relación en este flujo de trabajo.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 13

**GET /preview/learningObjects/{id}**

**Propósito:** Recuperar metadatos de vista previa.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 15 rpm |
| Administrador | `admin:read` | No se ha publicado ninguna tasa por operación |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Trazado | cadena | Obligatorio | Obligatorio | Mencione el ID del objeto de aprendizaje para el que se solicitan los datos, que está sujeto a los permisos necesarios |

### Solicitud

Utilice un ID de objeto de aprendizaje de la detección de objeto de aprendizaje autorizado. La ruta acepta el ID de objeto de aprendizaje, no un identificador de recursos de previsualización.

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects/course:77341
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-course-preview-id",
    "type": "learningObjectPreview",
    "attributes": {
      "imageUrl": "https://example.com/images/cloud-security.png",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    }
  }
}
```

Lee los metadatos de presentaciones ligeras. Para la configuración de inscripción, instancias, módulos, relaciones de aptitudes o progreso del alumno, utilice el objeto de aprendizaje, la instancia y las operaciones de inscripción correspondientes. La disponibilidad de la vista previa no es una prueba de que un alumno pueda inscribir o iniciar el elemento.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| ID de objeto mal formado | 400; BAD_REQUEST | &#x200B;1. Desarrollador: utilizar un ID de objeto de aprendizaje público devuelto por la lista de objetos de aprendizaje autorizados coincidente. 2. Desarrollador: no utilice un ID de instancia, inscripción o recurso de vista previa. 3. Administrador/autor: ningún cambio de IU repara el formato de entrada. |
| Destino de alumno desconocido o invisible | 400; OBJECT_DOESNT_EXIST o datos de respuesta no disponibles | &#x200B;1. Desarrollador: redescubra el objeto de aprendizaje con el token de alumno deseado e inspeccione los datos de respuesta. 2. Administrador: consulte audiencia/uso compartido de catálogos. 3. Autor: comprobar publicación/ciclo de vida; el extremo de metadatos no es una solución alternativa de vista previa en borrador. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna; un registro de metadatos de previsualización.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado. Utilizar detalles de objeto de aprendizaje para recuperar relaciones admitidas.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 14

**GET /recomendaciones**

**Propósito:** Recuperar recomendaciones de alumnos.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 25 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadena | Opcional | No publicado | Rutas de acceso de recursos relacionados. Utilice las rutas de acceso específicas del rol en este punto final y en la Sección 5. |
| `page[cursor]` | Consulta | cadena | Opcional | No publicado | Continuación devuelta por la solicitud anterior. Omitir en la primera solicitud; mantener rol, filtros, ordenación e incluye sin cambios. |
| `page[limit]` | Consulta | entero | Opcional; predeterminado `10` | No publicado | Tamaño de página: default 10; máximo 10 con un include no vacío y 100 sin include. Utilice 10 en los ejemplos. |
| `filter.recType` | Consulta | cadena | Opcional; predeterminado `"standard"`; permitido: `standard`, `announcement`, `skill_interest`, `peer_group`, `multi_skill_interest` | No publicado | Filtro que permite diferentes tipos de recomendaciones |
| `filter.loTypes` | Consulta | Cadenas separadas por comas | Opcional; predeterminado `"course"`; permitido: `course`, `learningProgram`, `certification`, `jobAid` | No publicado | Elija el filtro en función del tipo de objeto de aprendizaje. |
| `strip` | Consulta | entero | Opcional; predeterminado `1` | No publicado | Mencione el valor de la tira entre 1 y 5 para obtener la recomendación de la tira correspondiente |

### Recuperar recomendaciones de alumnos

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-recommendation-id",
      "type": "recommendation",
      "attributes": {
        "reason": [
          "Recommended learning for you"
        ]
      },
      "relationships": {
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    }
  ]
}
```

Lea `data[].attributes.reason` para el texto del motivo proporcionado y `relationships.learningObject.data` para el ID de objeto de aprendizaje recomendado. Un ID de recomendación no es un ID de objeto de aprendizaje ni una inscripción. La lista devuelta es el contexto del alumno, no un inventario administrativo.

### Modos de recomendación

| filter.recType | Uso |
| --- | --- |
| estándar | Recomendaciones normalizadas; defecto |
| anuncio | Recomendaciones relacionadas con los anuncios |
| skill_interest | Recomendaciones basadas en intereses y aptitudes |
| peer_group | Recomendaciones basadas en grupos |
| multi_skill_interest | Recomendaciones por franja de interés de aptitudes; elija la franja 1 a 5 |

El tipo de objeto de aprendizaje predeterminado es `course`. Utilice los tipos permitidos en la tabla de parámetros. `strip` se establece de forma predeterminada en 1; mantenerlo sin cambios para continuar dentro de una tira. Los intereses relevantes, los anuncios, los datos de recomendaciones y la visibilidad del alumno determinan los resultados disponibles. Una lista vacía correcta no es una instrucción para mostrar contenido de otro alumno.

### Expanda el objeto de aprendizaje recomendado

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10&include=learningObject
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10&include=learningObject.instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Coincida con cada vinculación de objeto de aprendizaje por `(learningObject,id)` incluido y, a continuación, inspeccione sus instancias. La recomendación no establece la autoinscripción, una licencia disponible, requisitos previos completados o acceso de pago.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Tipo de recomendación/objeto de aprendizaje desconocido o tira no válida | 400; FIELD_TYPE_INCORRECT o BAD_REQUEST | &#x200B;1. Desarrollador: utilizar únicamente el modo publicado y los valores LO; para multi_skill_interest, seleccione la franja 1 a 5. 2. Desarrollador: reinicie la solicitud al cambiar de modo o quitar en lugar de reutilizar un cursor antiguo. 3. Administrador: inspeccionar la configuración de recomendación/interés pertinente sólo después de que los valores de solicitud sean correctos. |
| Página demasiado grande o expansión no válida | 400; PAGE_LIMIT_OVER_MAX o diagnóstico de ruta de modelo | &#x200B;1. Desarrollador: reduzca el tamaño de página a 10 cuando utilice include. 2. Desarrollador: Empiece con learningObject y, a continuación, con learningObject.instance. 3. Autor/administrador: compruebe el contenido publicado configurado si un objeto de aprendizaje vinculado válido no está disponible. |
| Lista de recomendaciones vacía | 200; lista de datos vacía | &#x200B;1. Desarrollador: confirme el alumno que ha iniciado sesión, el modo, los tipos de objeto de aprendizaje y la continuación. 2. Administrador: compruebe la configuración de anuncio/interés/recomendación correspondiente. 3. Autor: confirmar el contenido publicado y los metadatos aplicables; una lista de recomendaciones opcional vacía no es un motivo para omitir la visibilidad. |

### Clasificación de paginación e inclusión

- **Paginación:** Cursor. Omitir el cursor primero; mantenga inalterados recType, los tipos LO, strip, include y el tamaño de página. Los cursores no son puntos de control de sincronización.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; usar orden de recomendación.
- **Incluir:** Solo alumno. Empiece con learningObject y, a continuación, learningObject.instance; analizar los ID raíz de recomendación por separado de los ID de objeto de aprendizaje.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 15

**POST /learningObjects/{id}/bookmark**

**Propósito:** Agregar un marcador de objeto de aprendizaje.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 15 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Trazado | cadena | Obligatorio | No publicado | Mencione el ID del objeto de aprendizaje para el que se solicitan los datos, que está sujeto a los permisos necesarios |

### Agregar un marcador de objeto de aprendizaje personal

**Permiso:** `learner:read`, a pesar de ser un POST de cambio de datos. **Cuerpo:** ninguno. Obtenga el ID de objeto de aprendizaje de la detección/detalle de objeto de aprendizaje. Este marcador es para el objeto de aprendizaje, no un marcador de tema dentro del reproductor de contenido.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/bookmark
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 201 Created
```

### Confirmar el marcador

1. Recupere el mismo objeto de aprendizaje con el mismo token de alumno e inspeccione `attributes.isBookmarked` cuando se devuelva.
2. Como alternativa, enumere los marcadores del autor de la llamada y busque el ID de objeto de aprendizaje exacto:

   ```http
   GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.bookmarks=true&page[limit]=10
   Authorization: Bearer <learner-token>
   Accept: application/vnd.api+json;charset=UTF-8
   ```

3. Siga la continuación según sea necesario. No combine el filtro de marcadores con el catálogo, el estado del alumno, la aptitud, la etiqueta, el precio, el idioma, los ID u otros filtros de búsqueda.
4. Si read omite un atributo bookmark, no interprete omission como false; utilice la lista de marcadores admitidos.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Identidad incorrecta o permiso no disponible | 401 o diagnóstico de autorización | &#x200B;1. Desarrollador: utilice el token de alumno deseado, no un token de administrador o de usuario compartido. 2. Administrador de integración: compruebe la asignación de lectura del alumno en Aplicaciones y en la región de cuenta. 3. Administrador/autor: la configuración del catálogo o del curso no repara un token no válido. |
| Identificador de objetos mal formados o inutilizables | 400; diagnóstico de entrada/servicio | &#x200B;1. Desarrollador: seleccione un ID de objeto de aprendizaje público devuelto por la detección de alumnos y conserve su prefijo. 2. Administrador: compruebe el uso compartido o la audiencia si el alumno no puede descubrir el elemento. 3. Autor: comprobar la publicación/ciclo de vida cuando proceda; no fabrique un ID. |

La lista de éxitos generada por la referencia de API muestra 200, pero esta operación devuelve 201 sin cuerpo de recurso. No se requiere JSON ni un resultado de inscripción. Después de agotar el tiempo de espera, lea el estado del marcador antes de decidir si desea repetir la acción.

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna en el POST; la lista de marcadores independiente utiliza la continuación del cursor.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado en la escritura. Utilice los detalles del objeto de aprendizaje o la lista de marcadores admitidos posteriormente.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 16

**DELETE /learningObjects/{id}/bookmark**

**Propósito:** Quitar un marcador de objeto de aprendizaje.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 15 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Trazado | cadena | Obligatorio | No publicado | Mencione el ID del objeto de aprendizaje para el que se solicitan los datos, que está sujeto a los permisos necesarios |

### Quitar un marcador de objeto de aprendizaje personal

**Permiso:** `learner:read`. **Cuerpo:** ninguno. Utilice un identificador de objeto de aprendizaje detectado para el mismo alumno, por ejemplo, de la lista de marcadores del autor de la llamada.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/bookmark
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 201 Created
```

El estado de éxito es 201, incluso para la eliminación de marcadores; no significa que se haya creado un objeto de aprendizaje. No se requiere cuerpo de recurso JSON. El listado 200 generado por la referencia de API no describe esta respuesta 201 vacía.

### Confirmar eliminación

1. Lea el objeto de aprendizaje en el mismo contexto de alumno e inspeccione `isBookmarked` si existe.
2. Lea `GET /learningObjects?filter.bookmarks=true&page[limit]=10` y siga la continuación para confirmar que el Id. deseado ya no aparece en la lista.
3. No trate una solicitud de lista de marcadores errónea como una lista correcta vacía. Mantenga el error definido.
4. Al eliminar un marcador, el alumno no se da de baja, ni se elimina el objeto de aprendizaje ni se restablece el progreso.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Contexto incorrecto o identificador no válido | Autorización o diagnóstico de entrada 400 | &#x200B;1. Desarrollador: conservar el contexto del alumno y el ID de objeto de aprendizaje exacto, no un identificador de inscripción o de tema del reproductor. 2. Administrador de integración: compruebe la concesión de lectura de alumno solo en busca de un error de autorización. 3. Administrador/autor: comprobar la audiencia/publicación si no se puede descubrir el objeto de aprendizaje; ningún cambio de IU corrige la entrada mal formada. |
| Tiempo de espera o resultado de escritura ambiguo | No hay una respuesta final fiable | &#x200B;1. Desarrollador: leer el estado actual del marcador antes de repetir el DELETE. 2. Desarrollador: verifique el mismo alumno y el mismo objeto de aprendizaje exacto en la lista de marcadores. 3. Administrador: no dé de baja ni elimine contenido como sustituto de la eliminación de marcadores. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna en el DELETE.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado. Utilice lecturas de objetos de aprendizaje compatibles para confirmar el estado del marcador.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 17

**PATCH /learningObjects/{id}/loResources/{loResourceId}**

**Propósito:** Vincular una dirección URL de envío de actividad.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:write` | 15 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de la solicitud:** Objeto de módulo JSON:API-style necesario con data.id, type=learningObjectResource y attributes.submitUrl coincidentes.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Trazado | cadena | Obligatorio | No publicado | Mencione el ID de objeto de aprendizaje para el que se requiere el envío del archivo |
| `loResourceId` | Trazado | cadena | Obligatorio | No publicado | ID de módulo/recurso de objeto de aprendizaje de detalle con include=instance.loResources. Este no es un ID de recurso de contenido. |
| `body` | Cuerpo | objeto JSON | Obligatorio | No publicado | El cuerpo de JSON se describe por separado a continuación. Una lista de campos de respuesta no es una lista de escritura permitida. |

### Preparar el envío de la actividad

**Permiso:** `learner:write`. Este PATCH vincula una dirección URL de envío a un módulo de actividad del curso. No carga bytes y no aprueba el envío.

1. **Desarrollador:** obtenga el ID del curso de la detección de objetos de aprendizaje y el ID de módulo exacto del detalle de objetos de aprendizaje con `include=instances.loResources`. Seleccione el módulo en la instancia del curso inscrito del alumno.
2. **Autor:** confirma que el módulo de actividad/sesión permite el envío de archivos. La sesión debe haberse iniciado cuando se aplica una hora de inicio.
3. **Desarrollador:** completa el flujo de trabajo de carga de archivos compatible y conserva la dirección URL resultante. Los puntos finales de carga como `/uploadInfo` y `/uploadSignature` se documentan por separado en la [referencia de API regional](#test-in-the-swagger-api-reference).
4. Reemplace `course:77341`, el ID de recurso de objeto de aprendizaje completo y la URL de ejemplo siguiente. El host de ejemplo es un marcador de posición, no una promesa de que se aceptará una dirección URL externa arbitraria.

### Solicitud

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/loResources/course:77341_88001_99001_0
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_99001_0",
    "type": "learningObjectResource",
    "attributes": {
      "submissionUrl": "https://example.com/submissions/security-review.pdf"
    }
  }
}
```

`data.id` debe ser igual a la ruta de acceso `loResourceId`. Use `type=learningObjectResource` y solo `attributes.submissionUrl` para esta acción. No copie en el cuerpo indicadores, finalización, aprobación, información de intentos o la respuesta de todo el módulo.

### Respuesta y confirmación

```http
HTTP/1.1 200 OK
```

El cuerpo de éxito está vacío, aunque la referencia enumera un modelo de respuesta de aprendizaje-objeto-recurso.

1. Vuelva a leer los detalles de instancias o objetos de aprendizaje con la expansión del módulo seleccionada, por ejemplo `include=instances.loResources`.
2. Resuelva el mismo ID de módulo e inspeccione los campos de URL/estado/fecha de envío devueltos cuando los haya.
3. No equipare el envío con la aprobación, el estado de aprobado o la finalización del curso. Revise el progreso del módulo/inscripción del alumno por separado.
4. Después de agotarse el tiempo de espera, inspeccione el estado de envío antes de repetir la escritura.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| La identidad de la ruta/cuerpo/módulo no coincide | 400; BAD_REQUEST; loResourceIds no coincide o loResource no pertenece a lo | &#x200B;1. Desarrollador: utilice el ID learningObjectResource de la instancia seleccionada y haga que data.id sea igual al valor de ruta. 2. Desarrollador: no sustituir un recurso de contenido o ID de grado. 3. Autor/administrador: confirme que el módulo sigue perteneciendo al curso o instancia deseado si se ha sustituido el contenido. |
| No inscrito en el curso/instancia | 400; BAD_REQUEST; Inscripción no encontrada | &#x200B;1. Desarrollador: recuperar la inscripción de alumno actual y verificar la instancia del módulo. 2. Administrador: Inspeccione Cursos > curso seleccionado > Alumnos y la instancia seleccionada. 3. Desarrollador: utilizar el contexto de módulo inscrito; la visibilidad por sí sola no es la inscripción. |
| Envío no permitido o sesión no iniciada | 400; BAD_REQUEST | &#x200B;1. Desarrollador: inspeccionar la configuración de envío y temporización de la sesión/módulo devuelta. 2. Autor: compruebe el tipo de módulo de actividad y la configuración de envío. 3. Administrador/autor: confirmar la hora de inicio de sesión/instancia seleccionada; no omita la regla de tiempo. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado en este PATCH. Recupere el estado del módulo mediante los detalles de objeto de aprendizaje/instancia admitidos posteriormente.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 18

**GET /enrollments**

**Propósito:** Mostrar las inscripciones de alumnos.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 38 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadena | Opcional | No publicado | Rutas de acceso de recursos relacionados. Utilice las rutas de acceso específicas del rol en este punto final y en la Sección 5. |
| `page[cursor]` | Consulta | cadena | Opcional | No publicado | Continuación devuelta por la solicitud anterior. Omitir en la primera solicitud; mantener rol, filtros, ordenación e incluye sin cambios. |
| `page[limit]` | Consulta | entero | Opcional; predeterminado `10` | No publicado | Tamaño de página: default 10; máximo 10 con un include no vacío y 100 sin include. Utilice 10 en los ejemplos. |
| `filter.loTypes` | Consulta | Cadenas separadas por comas | Opcional; predeterminado `"course"`; permitido: `course`, `learningProgram`, `jobAid`, `certification` | No publicado | Elija el filtro en función del tipo de objeto de aprendizaje. |
| `filter.states` | Consulta | cadena | Opcional; permitido: `active` | No publicado | Seleccione Activo para obtener solo las inscripciones activas |
| `filter.hasDeadline` | Consulta | booleano | Opcional | No publicado | Seleccione solo inscripciones con fechas límite. No aplicable a ayudas de trabajo |
| `filter.completed` | Consulta | booleano | Opcional | No publicado | Filtrar inscripciones según el estado de finalización. No aplicable a ayudas de trabajo |
| `includeHierarchicalEnrollments` | Consulta | booleano | Opcional; predeterminado `false` | No publicado | Incluye las inscripciones de subobjetos en respuesta solo si los subobjetos se inscriben primero. |
| `includeMultiInstanceEnrollments` | Consulta | booleano | Opcional; predeterminado `false` | No publicado | Cuando `true`, la lista también devuelve las inscripciones adicionales del alumno en otras instancias de un curso (inscripción de varias instancias). Se aplica a las inscripciones de cursos, por lo que `filter.loTypes` debe incluir `course`. No tiene efecto cuando se proporciona `ids`. |
| `ids` | Consulta | Cadenas separadas por comas | Opcional | No publicado | Como máximo, 10 ID públicos para este recurso. Búsqueda directa; no lo combine con un ejemplo de búsqueda filtrada ni dependa de la paginación ordinaria. |
| `sort` | Consulta | cadena | Opcional; predeterminado `"dateEnrolled"`; permitido: `dateEnrolled`, `-dateEnrolled`, `dueDate` | No publicado | Elija el tipo de ordenación que se aplicará a los resultados. La clasificación basada en la puntuación de recomendación solo se aplicará a los objetos de aprendizaje habilitados para PRL |

### Mostrar las inscripciones de alumnos que han iniciado sesión

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341_88001_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED",
        "dateEnrolled": "2026-10-15T10:00:00.000Z",
        "progressPercent": 0
      },
      "relationships": {
        "learner": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        },
        "loInstance": {
          "data": {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

El punto final resuelve el alumno actual; no acepta un usuario de destino. `filter.loTypes` se establece de forma predeterminada en `course`, por lo que debe establecer los tipos de objeto de aprendizaje deseados en lugar de asumir una transcripción cruzada completa.

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Filtros e ID

- `filter.states=active` selecciona inscripciones de cursos activas; no lo trate como un filtro genérico de nombre de estado para todos los tipos de objetos de aprendizaje.
- `filter.hasDeadline` y `filter.completed` se aplican a las inscripciones relevantes, no al historial de ayudas de trabajo.
- El valor predeterminado de `includeHierarchicalEnrollments` es false. La lista predeterminada omite los cursos vinculados al programa de aprendizaje o las inscripciones de certificación del alumno. Si se establece en true, solo se muestran las inscripciones de cursos que existen por otra razón, como una inscripción independiente; sigue excluyendo las inscripciones que se crearon únicamente a través del programa o certificación principal. No crea inscripciones ni devuelve un subárbol LO completo.
- El valor predeterminado de `includeMultiInstanceEnrollments` es false. Sin ella, una lista de cursos devuelve solo la inscripción primaria de cada curso. Envía `includeMultiInstanceEnrollments=true` con `filter.loTypes` que incluya `course` para recibir también las inscripciones de instancias adicionales del alumno. Este parámetro solo está disponible en la lista de alumnos.
- `ids` acepta un máximo de 10 identificadores de inscripción y utiliza la búsqueda directa. Utilizar los identificadores reales devueltos por el llamador; no autoriza los registros de otro alumno.

### Añadir relaciones

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=loInstance,loResourceGrades.loResource
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Lea `data[].id` como identificador de inscripción. Resuelva `learningObject` en el objeto de aprendizaje, `loInstance` en la instancia real y `loResourceGrades` en los resultados del alumno. La lista de cursos predeterminada devuelve sólo las inscripciones principales. Para incluir inscripciones de instancias adicionales en la lista de alumnos, envíe `includeMultiInstanceEnrollments=true` con `filter.loTypes` que incluya `course`. También puede conservar los ID de inscripción devueltos por las acciones de inscripción individuales y recuperar esos registros por ID.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Formato de ID de inscripción no válido o ID excesivos | 400; BAD_REQUEST | &#x200B;1. Desarrollador: Utilice un máximo de 10 ID de inscripción exactos obtenidos de esta lista de alumnos. 2. Desarrollador: no pase los ID de objeto de aprendizaje o de instancia a los ID. 3. Administrador: ningún cambio de audiencia o curso corrige una forma de identificador no válida. |
| Filtro, página o inclusión no válidos | 400; FIELD_TYPE_INCORRECT, BAD_REQUEST, PAGE_LIMIT_OVER_MAX o diagnóstico de ruta de modelo | &#x200B;1. Desarrollador: utilice únicamente los valores de filtro publicados y el tamaño de página 10 al expandir relaciones. 2. Desarrollador: empiece sin incluir y, a continuación, añada learningObject o loInstance. 3. Administrador de integración: comprobar sólo concede permisos si la respuesta indica por separado un error de autorización. |
| Falta la inscripción esperada | 200; ningún registro devuelto coincidente o una lista vacía | &#x200B;1. Desarrollador: confirme el token del alumno, los tipos de objeto de aprendizaje solicitados y la continuación. 2. Administrador: inspeccione al alumno en el curso/programa/certificación e instancia reales. 3. Autor/administrador: revisar el contexto de jubilación/ciclo de vida y de inscripción jerárquica; no inferir la eliminación global o la finalización de la omisión. |

### Clasificación de paginación e inclusión

- **Paginación:** Cursor, primera solicitud sin cursor; conservar tipos de objetos de aprendizaje, filtros, ordenar e incluir. La búsqueda de ID no utiliza la paginación normal.
- **Ordenación:** dateEnrolled de forma predeterminada; -dateEnrolled y dueDate son las alternativas publicadas.
- **Incluir:** Solo alumno. Comience con learningObject o loInstance; utilice loResourceGrades.loResource para los resultados del módulo y learnerBadge.model para una insignia ganada aplicable.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 19

**POST /enrollments**

**Propósito:** Inscribir al alumno actual.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:write` | 15 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** No hay ningún cuerpo para la inscripción en el curso/certificación/jobAid o en el programa ordinario no flexible. Un programa de aprendizaje flexible admite un mapa de inscripción plano opcional.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `loId` | Consulta | cadena | Obligatorio | No publicado | ID de objeto de aprendizaje público de GET /learningObjects. Consulte los requisitos y tipos de objetos de aprendizaje admitidos a continuación. |
| `loInstanceId` | Consulta | cadena | Obligatorio | No publicado | ID de instancia de detalle de objeto de aprendizaje con include=instance. Seleccione una instancia del mismo objeto. |
| `allowMultiEnrollment` | Consulta | booleano | Opcional; predeterminado `true` | No publicado | Solo cursos. Controla si la solicitud puede crear una inscripción adicional cuando el alumno ya tiene una inscripción principal en otra instancia del curso. El valor predeterminado `true` lo permite cuando el curso permite la inscripción múltiple; envíe `false` para que se rechace dicha solicitud. Se omite para programas de aprendizaje, certificaciones y ayudas de trabajo. Este parámetro no aparece en la referencia de la API Swagger para la función de alumno. Consulte [Inscripción múltiple](#multi-enrollment). |
| `body` | Cuerpo | objeto JSON | Opcional | No publicado | El cuerpo de JSON se describe por separado a continuación. Una lista de campos de respuesta no es una lista de escritura permitida. |

### Certificación de cursos o inscripción en ayudas de trabajo: ningún cuerpo

**Permiso:** `learner:write`. **Destino:** el alumno que ha iniciado sesión. Obtenga `loId` y `loInstanceId` de los detalles del objeto de aprendizaje y sus instancias antes de realizar la solicitud.

1. **Autor/administrador:** confirma la publicación de contenido, el estado de instancia, el tipo de inscripción, las fechas límite, la capacidad y los requisitos previos aplicables.
2. **Desarrollador:** confirma el alumno previsto y la inscripción existente para evitar asignar la instancia incorrecta o repetir una acción completada.
3. Para el aprendizaje de pago, utilice el flujo de compra/inscripción admitido; la visibilidad no es permiso de pago. Para el contenido adaptable, el acceso de la audiencia del alumno también importa.
4. Reemplace ambos ID de ejemplo y deje el cuerpo vacío para un curso, certificación o ayuda de trabajo.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88001
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta ilustrativa**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

Este ejemplo es un resultado de inscripción. La aprobación, la espera y otros estados elegibles deben leerse de la respuesta real; el éxito no siempre significa inscribirse inmediatamente o asignarse de nuevo. Se puede devolver una inscripción de curso existente válida. Mantenga el ID de inscripción devuelto para las lecturas o acciones de seguimiento.

### Inscribirse en otra instancia de un curso

Utilice la misma solicitud con otro `loInstanceId` cuando el alumno ya tenga una inscripción principal en otra instancia del curso y el curso permita varias inscripciones. La solicitud crea una inscripción adicional. No cambia la instancia del alumno.

**Requisitos previos:** el alumno mantiene una inscripción principal activa en otra instancia, el valor `multienrollmentEnabled` del curso es `true` y el alumno aún no se ha inscrito en la instancia solicitada. `allowMultiEnrollment=true` es el valor predeterminado para esta operación del alumno, por lo que el parámetro es opcional. Enviar `allowMultiEnrollment=false` cuando la aplicación no deba crear nunca una inscripción adicional.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

La respuesta es un recurso de inscripción para la instancia solicitada, por ejemplo `course:77341_88002_48213`. Una solicitud de instancia en la que el alumno ya tiene una inscripción devuelve esa inscripción existente en lugar de un error. Consulte [Inscripción múltiple](#multi-enrollment) para ver todas las reglas, el resultado de cada situación y la tabla de errores.

### Programa de aprendizaje flexible: cuerpo de selección opcional

Utilice este cuerpo solo para un programa de aprendizaje flexible. **Administrador/Autor** confirma que la instancia del programa es flexible y que las instancias del curso seleccionadas pertenecen a su plan de estudios. Obtenga los ID de programa/instancia y los ID de curso/instancias a través de los detalles de LO/instancia, incluidas `subLOs` y las asignaciones de instancias aplicables.

Reemplace `learningProgram:9102` y su instancia, más cada par de curso/instancia en el mapa.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=learningProgram:9102&loInstanceId=learningProgram:9102_91021
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88001"
  }
}
```

`enroll` es una asignación plana de identificadores de cursos públicos a identificadores de instancia de cursos públicos seleccionados. No lo incluya en `data` ni lo envíe a inscripción de curso/certificación/ayuda de trabajo normal. Los programas no flexibles no aceptan este cuerpo de selección.

### Confirme el resultado

1. Recupere la inscripción devuelta usando `GET /enrollments/{id}` e inspeccione la vinculación de `state`, `learningObject` y `loInstance`.
2. Para ver un programa flexible, lea las inscripciones a los programas y cursos seleccionados; antes de volver a intentarlo, revise la información de resultados/errores por curso.
3. **Administrador:** confirma el alumno y la instancia seleccionada en la página Alumnos del curso de formación cuando sea necesario investigar una aprobación o una decisión de capacidad.
4. Para un curso, `allowMultiEnrollment` tiene el valor predeterminado `true` en esta operación del alumno. La operación de administrador tiene como valor predeterminado `false`. La configuración de inscripción múltiple de cursos y cuentas aún decide si se puede crear una inscripción adicional.
5. **Varias instancias de un curso.** Cuando el alumno ya tiene una inscripción principal en una instancia de un curso y el curso permite la inscripción múltiple, un `POST` para una instancia diferente crea una inscripción adicional en esa instancia. No cambia la instancia del alumno; use `PATCH /enrollments` para cambiar (consulte [Extremo 20](#endpoint-20)). La inscripción adicional no se muestra en la lista de inscripción predeterminada. Recuperarlo mediante su ID de inscripción o enviar `includeMultiInstanceEnrollments=true` en la lista de inscripción de alumnos. Si el curso no permite la inscripción múltiple o envía `allowMultiEnrollment=false`, la solicitud se rechaza con un error de inscripción; inspeccionar el estado de la respuesta, `title`, `errorId` y `source.info`. Una solicitud de instancia en la que el alumno ya tiene una inscripción devuelve esa inscripción existente en lugar de crear otra. Consulte [Inscripción múltiple](#multi-enrollment) para ver todas las reglas y la tabla de errores.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| JSON suministrado cuando no es aplicable | 400; PAYLOAD_NOT_APPLICABLE | &#x200B;1. Desarrollador: eliminar el cuerpo para curso, certificación, ayuda de trabajo o un programa no flexible. 2. Desarrollador: mantenga loId y loInstanceId en la consulta de URL. 3. Administrador/autor: confirme la flexibilidad solo cuando se pretenda realizar una selección de programas flexibles. |
| Selección flexible no válida | 400; INVALID_PAYLOAD o diagnóstico de entrada | &#x200B;1. Desarrollador: proporcione pares de curso a instancia no vacíos mediante ID detectados. 2. Administrador/autor: confirmar que cada instancia seleccionada se asigna al curso en el programa flexible y no se retira. 3. Desarrollador: corrija los pares y, a continuación, lea el estado de inscripción existente antes que otro POST. |
| Error de inscripción dependiente del programa flexible | 424; CREATION_FAILED con información de error por curso | &#x200B;1. Desarrollador: inspeccione los resultados de cada curso devuelto y lea las inscripciones a los programas/cursos. 2. Administrador: investigar la instancia, el alumno, los plazos o la capacidad afectados; El autor comprueba la asignación de plan de estudios/instancia. 3. Desarrollador: conciliar los resultados antes de volver a intentarlo; no asuma una transacción de todo o nada. |
| La directiva o el contenido de inscripción impiden la inscripción | 400; diagnóstico de inscripción/entrada | &#x200B;1. Desarrollador: verifica el alumno exacto, el objeto de aprendizaje y la instancia, y conserva la respuesta específica. 2. Administrador: comprueba el tipo de inscripción, la aprobación, las licencias, los plazos y el público. 3. Autor: compruebe la publicación, los requisitos previos y la configuración del módulo adaptable según corresponda. |
| No se crea la inscripción adicional | 400; CREATION_FAILED con `errorId` ERROR_CRS_DOESNT_SUPPORT_ME, ERROR_LEARNER_ALREADY_ENROLLED o ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE | &#x200B;1. Desarrollador: lea `errorId` y `source.info` y, a continuación, enumere las inscripciones del alumno con `includeMultiInstanceEnrollments=true`. 2. Desarrollador: enviar `allowMultiEnrollment=false` solo cuando se deba rechazar una inscripción adicional. 3. Administrador/autor: compruebe la configuración de inscripción múltiple de cursos y cuentas y el estado de la inscripción principal. Consulte [Errores de inscripción múltiple](#multi-enrollment-errors). |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna en el POST. Confirme una asignación adicional mediante el ID de inscripción devuelto o lea la lista de inscripción de alumnos con `includeMultiInstanceEnrollments=true`.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado en esta escritura. Recupere la inscripción devuelta con las opciones de inclusión admitidas posteriormente.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 20

**PATCH /enrollments**

**Propósito:** Cambiar de instancia de curso o actualizar un programa de aprendizaje flexible.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:write` | 15 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de la solicitud:** Asignación de inscripción plana requerida. La consulta enrollmentId identifica la inscripción de origen; este no es un PATCH de inscripción JSON:API.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `enrollmentId` | Consulta | cadena | Obligatorio | No publicado | Id. de inscripción devuelto. Para las rutas de administrador, debe identificar al alumno de destino en la dirección URL. |
| `body` | Cuerpo | objeto JSON | Obligatorio | No publicado | El cuerpo de JSON se describe por separado a continuación. Una lista de campos de respuesta no es una lista de escritura permitida. |

### Conmutador de instancia de curso

**Permiso:** `learner:write`. Esta operación usa el identificador de inscripción en un **parámetro de consulta**, no en `/enrollments/{id}`. Este último PATCH es una certificación externa.

1. Obtener el Id. de inscripción de curso actual de `GET /enrollments` o su detalle.
2. Obtener instancias de candidato de `GET /learningObjects/{id}?include=instances` y seleccionar otra instancia no retirada del mismo curso.
3. **Autor/administrador:** confirma que la configuración de cambio de instancia del curso permite el flujo de trabajo de alumno previsto. Cambiar no es una forma de omitir la directiva de inscripción.
4. Reemplace el ID de inscripción de origen y el ID de instancia de curso de destino. El mapa del curso debe contener exactamente una entrada para un cambio de curso.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments?enrollmentId=course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88002"
  }
}
```

**Respuesta ilustrativa**

```json
{
  "data": {
    "id": "course:77341_88002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "STARTED",
      "progressPercent": 40
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88002",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

El ID de inscripción de destino puede diferir del origen. Conserve el ID devuelto. El cambio de instancia de curso conserva el progreso a través de su flujo de trabajo compatible; no lo implemente como una eliminación seguida de una nueva inscripción.

**Alumnos con inscripciones adicionales.** El modificador mueve la inscripción **principal** del alumno en el curso. La instancia de `enrollmentId` se utiliza para rechazar un destino que es la misma instancia, pero no elige qué inscripción se mueve: al enviar un ID de inscripción adicional, se cambia la inscripción principal. Utilice el ID de inscripción principal como origen y mantenga todos los ID almacenados actualizados a partir del ID de destino devuelto. Consulte [Inscripción múltiple](#multi-enrollment).

### Actualización del programa de aprendizaje flexible

La descripción de referencia de API hace hincapié en los programas flexibles; esta operación también admite el cambio de curso indicado anteriormente. Para actualizar un programa flexible, utilice el ID de inscripción de ese programa y un mapa plano de las selecciones de cursos.

**Requisitos previos:** **Administrador/Autor** confirma una instancia flexible y asignaciones válidas de instancia de curso. **El desarrollador** obtiene la inscripción en el programa de `GET /enrollments?filter.loTypes=learningProgram` y cada curso/instancia del programa/objeto de aprendizaje detallado. Revisa los efectos sobre el aprendizaje relacionado antes de cambiar las selecciones.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments?enrollmentId=learningProgram:9102_91021_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88001"
  }
}
```

### Confirme el resultado

1. Para un cambio de curso, GET el **ID de inscripción de destino devuelto** y confirme su vinculación y progreso de objeto de aprendizaje/instancia.
2. Para obtener una actualización flexible del programa, lea las inscripciones en el programa y en los cursos afectados, e inspeccione cualquier resultado de error por curso.
3. **Administrador:** inspecciona al alumno en la instancia y el curso de formación previstos cuando se requiera asistencia técnica. **El autor** comprueba el plan de estudios flexible y las asignaciones de instancias.
4. Después de un tiempo de espera o un error parcial, concilie la inscripción actual antes de repetir el PATCH.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| La inscripción pertenece a otro alumno | 401; UNAUTHORIZED_ACCESS | &#x200B;1. Desarrollador: obtenga la inscripción a través del token de alumno actual y compare la identidad deseada. 2. Administrador de integración: confirme el contexto de alumno autorizado si se ha emitido un token para un usuario diferente. 3. Administrador/autor: no cambie el uso compartido para omitir la propiedad de inscripción. |
| Cuerpo de cambio de curso vacío, de varias entradas o no coincidente | 400; INVALID_PAYLOAD o UNEXPECTED_PARAM | &#x200B;1. Desarrollador: utilice una inscripción de origen válida y exactamente una entrada de inscripción para ese curso. 2. Desarrollador: seleccionar una instancia de destino diferente; mantenga el ID del curso y la instancia de destino asignados correctamente. 3. Administrador/autor: confirme que la instancia de destino está activa/no retirada y pertenece al curso. |
| Actualización de certificación/ayuda de trabajo no compatible | 400; UNSUPPORTED_PUT_CERTIFICATE o UNSUPPORTED_PUT_JOBAID | &#x200B;1. Desarrollador: use esta acción solo para cambiar de curso o actualizar un programa flexible. 2. Desarrollador: use PATCH /enrollments/{id} solo para pruebas de certificación externa, no para cambiar. 3. Administrador: seleccione en su lugar el flujo de trabajo de administración de inscripciones compatible adecuado. |
| Error dependiente del programa flexible | 424; CREATION_FAILED con los resultados del curso | &#x200B;1. Desarrollador: lea los resultados notificados y las inscripciones a los programas/cursos afectadas. 2. Administrador/autor: inspeccionar los requisitos previos de asignación e inscripción de instancias afectados. 3. Desarrollador: reconciliar antes de volver a intentarlo, en lugar de repetir la selección completa a ciegas. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado en el PATCH. Después de la actualización, utilice lecturas de lista/detalles de inscripción de alumnos compatibles.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 21

**GET /enrollments/{id}**

**Propósito:** Recuperar una inscripción de alumno.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 10 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadena | Opcional | No publicado | Rutas de acceso de recursos relacionados. Utilice las rutas de acceso específicas del rol en este punto final y en la Sección 5. |
| `id` | Trazado | cadena | Obligatorio | No publicado | El ID de inscripción lo devuelve la GET /enrollments para el alumno actual. |

### Recuperar una inscripción específica

Utilice un ID de inscripción devuelto por `GET /enrollments` para el alumno que ha iniciado sesión. Un ID de curso o de instancia no es un ID de inscripción.

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

El alumno debe coincidir con el propietario de la inscripción y se sigue aplicando la visibilidad del objeto de aprendizaje. Lea `state`, las fechas y los campos de progreso/puntuación aplicables de la respuesta real. No trate el 100 por ciento en un objeto de aprendizaje configurado, un marcador o una insignia de instancia como finalización de esta inscripción.

Para leer una inscripción adicional, envíe su propio ID de inscripción. La lista de inscripción predeterminada omite las inscripciones adicionales; recuperarlos con `includeMultiInstanceEnrollments=true` en `GET /enrollments` o mantener el identificador devuelto cuando se creó la inscripción. Consulte [Inscripción múltiple](#multi-enrollment).

### Expandir los resultados de la instancia y el módulo

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loInstance
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loInstance.badge,loResourceGrades.loResource.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Utilice `loInstance` para la instancia asignada, no para la instancia predeterminada del objeto de aprendizaje. `loResourceGrades` se aplica a los resultados del curso; cada grado se vincula a través de `loResource` a su módulo. Interprete `completed`, `hasPassed` y anote por separado y mantenga el contexto de módulo/versión devuelto por el servicio.

Para obtener una insignia, comience por `learnerBadge` y, a continuación, `learnerBadge.model`. Su modelo de aprendizaje puede ser `learningObject` o `skillLevel`; elija trazados más profundos según el tipo devuelto, como se describe en la sección 5.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| La inscripción se dirige a otro alumno | 400; USER_MISMATCH | &#x200B;1. Desarrollador: Obtenga el ID usando el token de alumno actual, no otra cuenta de alumno o una respuesta del administrador copiada en una autollamada. 2. Administrador de integración: compruebe el contexto de usuario autorizado si se ha emitido un token de alumno incorrecto. 3. Administrador/autor: no cambie el uso compartido para omitir la propiedad. |
| Objeto de aprendizaje desconocido o invisible | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Desarrollador: Compruebe que se ha detectado el objeto de aprendizaje/inscripción en la misma región/cuenta/contexto de alumno. 2. Administrador: inspeccionar la asignación y la audiencia del catálogo de alumnos. 3. Autor: compruebe la publicación/el ciclo de vida y el contenido deseado. |
| ID mal formado, inclusión no válida o inscripción no utilizable | 400 datos de diagnóstico de entrada/ruta de modelo, o datos de recursos vacíos/parciales | &#x200B;1. Desarrollador: use un ID de inscripción devuelto exacto y empiece sin incluir. 2. Desarrollador: inspeccionar los datos de respuesta y los diagnósticos; no requieren un universal 404 o sustituir un grado vacío. 3. Administrador: confirme la asignación de alumno/instancia seleccionada si el registro ya no está disponible. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna; inscripción única.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** Solo alumno. Comience con loInstance o learningObject; a continuación, loResourceGrades.loResource.resources para los resultados del módulo del curso o la rama learnerBadge.model aplicable.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 22

**PATCH /enrollments/{id}**

**Propósito:** Enviar prueba de certificación externa.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:write` | 15 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** Cuerpo de inscripción JSON:API-style obligatorio con data.id coincidente, type=learningObjectInstanceEnrollment y el attribute.url deseado.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Trazado | cadena | Obligatorio | No publicado | El ID de inscripción lo devuelve la GET /enrollments para el alumno actual. |
| `body` | Cuerpo | objeto JSON | Obligatorio | No publicado | El cuerpo de JSON se describe por separado a continuación. Una lista de campos de respuesta no es una lista de escritura permitida. |

### Preparar prueba de certificación externa

**Permiso:** `learner:write`. Este PATCH vincula la prueba a la inscripción de **certificación externa** del alumno. No puede cambiar el progreso de un curso, la puntuación o la instancia de inscripción.

1. Obtenga el ID de objeto de aprendizaje de la certificación externa de la detección/detalle de objeto de aprendizaje. Para una cadena de certificación, resuelva primero la versión aplicable cuando sea necesario.
2. Obtener el id. de inscripción real de `GET /enrollments?filter.loTypes=certification`. Utilice ese ID devuelto, no solo el ID de certificación.
3. **El administrador:** confirma que el emisor de la certificación es externo e inspecciona el estado de envío/aprobación del alumno. Una prueba enviada anteriormente se puede reemplazar a través de este flujo de trabajo cuando se rechazó, no solo porque el alumno proporcione otra dirección URL.
4. **Desarrollador:** completa el flujo de trabajo de carga compatible y conserva su URL de referencia de archivo. Reemplace el ID de inscripción y la URL de muestra a continuación. La URL de ejemplo es un marcador de posición, no una promesa de que se aceptará un host externo arbitrario.

### Solicitud

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments/certification:2202_33002_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "data": {
    "id": "certification:2202_33002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "url": "https://example.com/certificates/cloud-security-proof.pdf"
    }
  }
}
```

Usar `attributes.url` para la prueba de certificación; `submissionUrl` pertenece al extremo de actividad. `data.id` debe ser igual al Id. de inscripción de ruta de acceso y `type` es `learningObjectInstanceEnrollment`.

### Campos de prueba aceptados

| Campo | Tipo JSON | Utilice |
| --- | --- | --- |
| data.id | Cadena | El mismo ID de inscripción de certificación externa devuelto que la ruta |
| data.type | Cadena | learningObjectInstanceEnrollment |
| data.attributes.url | Cadena | URL de referencia de archivo del flujo de trabajo de carga compatible |
| data.attributes.dateCompleted | Cadena de marca de tiempo, opcional | Siga la política de fecha de finalización permitida de la certificación; usar ISO-8601 si se proporciona una fecha de finalización del alumno |

Las extensiones de nombre de archivo admitidas para este flujo de trabajo de prueba son `pdf`, `doc`, `docx`, `png`, `jpeg`, `jpg`, `gif`, `mp4` y `mov`. Mantenga la extensión en minúsculas admitida y la referencia esperada del flujo de trabajo de carga; no anexe texto de seguimiento ni edite la información de firma. La dirección URL no son los bytes del archivo.

### Respuesta y confirmación

```json
{
  "data": {
    "id": "certification:2202_33002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "url": "https://example.com/certificates/cloud-security-proof.pdf"
    }
  }
}
```

La respuesta abreviada muestra el campo URL de prueba, no la aprobación de prueba. Una URL devuelta puede protegerse o diferir en su presentación de la referencia enviada.

1. Vuelva a GET la misma inscripción e inspeccione su URL de prueba y el estado devuelto.
2. **Administrador:** inspecciona el registro de alumno/envío de la certificación y el flujo de trabajo de aprobación aplicable.
3. No notifiques la certificación como aprobada o completada solo porque el PATCH haya devuelto 200 o se haya hecho eco de una URL.
4. Si se omite o se deja `url` vacío, se puede dejar la prueba sin cambios. Envíe siempre la referencia no vacía deseada y compruébela mediante una nueva lectura.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| La ruta/cuerpo o el alumno no coinciden | 400; BAD_REQUEST o USER_MISMATCH | &#x200B;1. Desarrollador: utilice la inscripción de alumno actual y haga que data.id sea igual al ID de ruta. 2. Desarrollador: no utilice una certificación raíz, un objeto de aprendizaje o un ID de instancia como inscripción. 3. Administrador de integración: compruebe el contexto de usuario del token si el alumno deseado difiere. |
| Certificación no externa o inscripción ausente | 400; BAD_REQUEST | &#x200B;1. Desarrollador: utilice una inscripción de certificación existente en la lista de alumnos. 2. Administrador: confirme la asignación de emisor y alumno externos en Certificaciones. 3. Desarrollador: no envíe un curso, programa o destino de ayuda de trabajo a este punto final de prueba. |
| Prueba ya enviada | 400; BAD_REQUEST; La prueba de certificación ya se ha enviado | &#x200B;1. Desarrollador: GET la inscripción e inspeccione su prueba/estado existente antes de repetir la escritura. 2. Administrador: inspeccionar el resultado real de la revisión; utilice el flujo de trabajo de envío rechazado permitido cuando corresponda. 3. Desarrollador: no sobrescriba ni duplique una prueba pendiente/aprobada con reintentos a ciegas. |
| Referencia de archivo no admitida o fecha de finalización no válida | 400; BAD_REQUEST o INCORRECT_FIELD_VALUE | &#x200B;1. Desarrollador: utilice una referencia de archivo cargado compatible y una fecha ISO-8601 válida cuando se proporcione. 2. Administrador: confirme la política de fecha de finalización de la certificación si se pretende introducir una fecha proporcionada por el alumno. 3. Desarrollador: ningún cambio de autor/interfaz de usuario repara la entrada de URL/fecha mal formada; corríjalo antes de volver a intentarlo. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado en el PATCH. Después del cambio, utilice los detalles de inscripción de alumnos y las relaciones admitidas.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 23

**DELETE /enrollments/{id}**

**Propósito:** Dar de baja al alumno actual.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:write` | 10 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Trazado | cadena | Obligatorio | No publicado | El ID de inscripción lo devuelve la GET /enrollments para el alumno actual. |

### Dar de baja al alumno que ha iniciado sesión

**Permiso:** `learner:write`. **Cuerpo:** ninguno. Obtenga el ID de inscripción exacto de la lista/detalle de inscripción del alumno actual y confirme la instancia prevista antes de la eliminación.

1. **Desarrollador:** lee la inscripción actual y su vinculación de objeto de aprendizaje/instancia.
2. **Administrador/autor:** compruebe la configuración de cancelación de la inscripción del alumno del curso de formación y cualquier fecha límite de cancelación de la inscripción de la instancia. Un curso visible no se puede eliminar automáticamente.
3. Revise el estado actual. Las inscripciones de formación completadas, caducadas, rechazadas y caducadas no son candidatos normales de anulación de la inscripción de alumnos en este flujo de trabajo.
4. Pida al alumno que confirme la eliminación prevista y, a continuación, envíe al DELETE una vez.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

Un cuerpo vacío exitoso es normal. No se requiere 204 o se intenta analizar JSON cuando el cuerpo está vacío. Esta acción no elimina el objeto de aprendizaje ni la cuenta del usuario.

**Más de una inscripción en el curso.** La instancia del ID de inscripción selecciona lo que se elimina. Si se elimina una inscripción adicional, la inscripción en la enseñanza primaria y las demás inscripciones adicionales seguirán su curso. Si se elimina la inscripción primaria mientras existen inscripciones adicionales, una de ellas se convierte en primaria. Enumere las inscripciones del alumno de nuevo con `includeMultiInstanceEnrollments=true` y reemplace los ID que almacene. Consulte [Inscripción múltiple](#multi-enrollment).

### Confirme el resultado

1. Lea la lista de inscripción de alumnos del tipo de objeto de aprendizaje correspondiente e inspeccione el registro/estado y los diagnósticos de destino.
2. Si una lectura de detalle ya no devuelve un registro utilizable, no se requiere un estado de registro que falta universal; utilice la lista y la vista de alumno de instancia seleccionada por el administrador cuando sea necesario.
3. No suponga que el curso, el programa, la certificación y el historial de ayudas de trabajo tienen la misma semántica de eliminación. En concreto, la eliminación de la ayuda de trabajo del alumno no es el flujo de trabajo de eliminación de la ayuda de trabajo del administrador.
4. Después de agotar el tiempo de espera, confirme el estado actual antes de repetir el DELETE.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Id. de inscripción de propietario o formato incorrecto | 400; USER_MISMATCH o diagnóstico de entrada | &#x200B;1. Desarrollador: utilice un ID de inscripción completo devuelto para el alumno que ha iniciado sesión. 2. Administrador de integración: compruebe el contexto del token si se ha autorizado al alumno incorrecto. 3. Administrador/autor: no alteres el uso compartido de la audiencia para evitar la propiedad. |
| No se permite la anulación de la inscripción del alumno o el estado lo impide | 400; BAD_REQUEST; No se permite la desinscripción en el objeto de aprendizaje especificado | &#x200B;1. Desarrollador: lea el estado de inscripción real antes de intentar la eliminación. 2. Administrador/autor: examine la configuración de cancelación de la inscripción de formación y la política pertinente. 3. Administrador: utilizar un flujo de trabajo administrativo autorizado adecuado cuando no se permita la eliminación del alumno; no omita la regla de API de alumno. |
| Fecha límite de cancelación de inscripción cruzada | 400; BAD_REQUEST; Fecha límite cruzada para darse de baja | &#x200B;1. Desarrollador: confirmar la instancia seleccionada y el contexto de inscripción actual. 2. Administrador/autor: inspeccione el plazo de anulación de la inscripción de esa instancia y la política de formación aprobada. 3. Desarrollador: no cambie las fechas ni vuelva a intentar la misma solicitud denegada automáticamente. |
| Lo, instancia o inscripción no están disponibles | 400; OBJECT_DOESNT_EXIST, BAD_REQUEST o DELETION_FAILED | &#x200B;1. Desarrollador: redescubra el registro de alumno actual e inspeccione la respuesta específica. 2. Administrador: confirme la asignación del alumno y la instancia seleccionada. 3. Autor/administrador: comprobar el ciclo de vida o la sustitución de la formación/instancia. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna en el DELETE.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado. Utilizar lecturas de registro/objeto de aprendizaje compatibles para la confirmación; no se requiere gráfico incluido en caso de éxito.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 24

**POST /enrollments/{id}/l1Feedback**

**Propósito:** Enviar comentarios de L1.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:write` | 15 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de la solicitud:** Objeto de comentarios JSON:API-style obligatorio con las preguntas del formulario actual y la puntuación. No envíe una clasificación plana ni un objeto de progreso de inscripción.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Trazado | cadena | Obligatorio | No publicado | El ID de inscripción lo devuelve la GET /enrollments para el alumno actual. |
| `body` | Cuerpo | objeto JSON | Obligatorio | No publicado | El cuerpo de JSON se describe por separado a continuación. Una lista de campos de respuesta no es una lista de escritura permitida. |

### Preparar las respuestas de la instancia actual

**Permiso:** `learner:write`. **Tipos de objetos de aprendizaje admitidos:** curso y programa de aprendizaje. **Destino:** la inscripción elegible completada del alumno actual.

1. Obtenga el ID de inscripción y la vinculación LO/instancia de `GET /enrollments` o el detalle de inscripción.
2. Recupere `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` para esa instancia exacta.
3. **El administrador:** confirma que los comentarios están habilitados y se ha asignado el formulario deseado. Para un curso de un programa de aprendizaje, compruebe la configuración de comentarios del programa y de la instancia del curso aplicable.
4. El alumno debe cumplir las comprobaciones de finalización/aprobación de la inscripción. No envíe un formulario simplemente porque un alumno pueda ver el curso.
5. Reemplace el ID de inscripción de muestra, el ID de pregunta/tipo, la respuesta y la puntuación por los valores admitidos del formulario actual. El ejemplo de una pregunta que aparece a continuación se aplica sólo a un formulario de escala coincidente; no es un cuestionario universal ni una fórmula de puntuación.

### Solicitud

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/l1Feedback
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "feedback",
    "attributes": {
      "questions": [
        {
          "answer": "8",
          "questionId": "1",
          "mandatory": true,
          "questionType": "scaleTen"
        }
      ],
      "score": 80
    }
  }
}
```

Mantenga `data.id` alineado con la inscripción de ruta de acceso. Use `type=feedback` y los `attributes.questions` y `attributes.score` requeridos. Las respuestas son cadenas con esta forma. Utilice la configuración de texto, tipo, obligatoria e intervalo/texto devueltos de cada pregunta; no inventes identificadores de preguntas ni asumas que cada formulario usa una pregunta de diez puntos.

`score` es información de comentarios, no una puntuación de prueba, una valoración basada en estrellas o una instrucción para marcar el curso como completado. No coloque aquí un cuerpo de clasificación de estrellas.

### Respuesta y confirmación

```http
HTTP/1.1 204 No Content
```

La operación devuelve 204 sin cuerpo, a pesar de la lista generada 200 en la referencia. No necesita un recurso de comentarios ni una respuesta JSON de inscripción.

1. Tratar 204 como una respuesta de presentación aceptada, no como permiso para enviar las mismas respuestas repetidamente.
2. **Administrador:** utiliza la vista o el informe de comentarios de L1 del curso de formación y selecciona la instancia deseada para confirmar la respuesta almacenada donde sea necesario.
3. La GET de formulario recupera información del formulario; no es una confirmación de envío independiente ni una promesa de devolver las respuestas guardadas del alumno.
4. Después de un tiempo de espera ambiguo, confirme el resultado almacenado a través del flujo de trabajo de alumno/administrador aprobado antes de repetir el POST.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| La inscripción pertenece a otro alumno | 401; UNAUTHORIZED_ACCESS | &#x200B;1. Desarrollador: utilice la inscripción detectada en el token de alumno actual. 2. Administrador de integración: confirme el contexto de usuario del token si el alumno deseado difiere. 3. Administrador/autor: la opción sin catálogo anula la propiedad de un envío de comentarios. |
| No inscrito, no completado o comentario no aplicable | 400; BAD_REQUEST | &#x200B;1. Desarrollador: leer el estado de inscripción, la finalización/aprobación y la vinculación de instancias. 2. Administrador: inspeccione al alumno de ese curso o programa y de la instancia seleccionada. 3. Administrador: compruebe las reglas de comentarios del programa/curso cuando el curso pertenezca a un programa de aprendizaje. |
| Comentarios deshabilitados o formulario no disponible | 400; BAD_REQUEST u OBJECT_DOESNT_EXIST | &#x200B;1. Desarrollador: Vuelva a GET el formulario actual para la misma instancia. 2. Administrador: active o marque el formulario de comentarios de instancia asignado en la interfaz de usuario de comentarios correspondiente. 3. Desarrollador: reconstruir el cuerpo de la respuesta a partir de esa forma; no invente preguntas. |
| Respuestas no válidas o comentarios ya proporcionados | 400; diagnóstico de entrada/retroalimentación | &#x200B;1. Desarrollador: conserve la respuesta exacta y compare los ID/tipos de pregunta, las respuestas necesarias y la puntuación suministrada con el formulario actual. 2. Administrador: inspeccione el formulario o la respuesta almacenados de la instancia antes de volver a intentarlo. 3. Desarrollador: no cambie una marca obligatoria en el cuerpo para evadir el cuestionario configurado. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado en el envío. El formulario actual se recupera por separado; el cuerpo del POST correcto está vacío.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 25

**PATCH /enrollments/{id}/rate**

**Propósito:** Enviar una valoración basada en estrellas.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:write` | 10 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de la solicitud:** Objeto JSON plano obligatorio con clasificación de enteros de 1 a 5.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Trazado | cadena | Obligatorio | No publicado | El ID de inscripción lo devuelve la GET /enrollments para el alumno actual. |
| `body` | Cuerpo | objeto JSON | Obligatorio | No publicado | El cuerpo de JSON se describe por separado a continuación. Una lista de campos de respuesta no es una lista de escritura permitida. |

### Clasificar un curso o programa de aprendizaje

**Permiso:** `learner:write`. El alumno debe poseer una inscripción válida en un curso o programa de aprendizaje. No es necesario completar el formulario simplemente para enviar una valoración basada en estrellas. **El administrador** confirma que la opción de valoración correspondiente está habilitada para la experiencia del alumno.

Obtenga el ID de inscripción de la lista o el detalle de inscripción de alumnos. Reemplácelo a continuación y elija un entero entre 1 y 5.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/rate
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "rating": 4
}
```

Usar un objeto plano: no hay envoltorio `data`, `attributes` o `type`. Un valor fraccionario, una cadena o un valor fuera del 1 al 5 no es una clasificación admitida. La certificación y la clasificación de la ayuda de trabajo no están respaldadas por esta operación.

### Respuesta y confirmación

```json
{}
```

Un objeto vacío puede ser un resultado satisfactorio. Si se devuelve `awardedPoints`, se describen los puntos de esta acción; no asuma que todas las clasificaciones otorgan puntos o devuelven un recurso de inscripción.

1. Recupere la inscripción de alumno e inspeccione `attributes.rating` cuando se devuelva bajo la configuración de clasificación.
2. Lea la calificación agregada devuelta por el objeto de aprendizaje por separado si la aplicación muestra promedios/recuentos; una valoración del alumno y un objeto de aprendizaje promedio son valores diferentes.
3. El alumno puede enviar una valoración actualizada a través del flujo de trabajo compatible; no publique varios cambios como estrategia de tiempo de espera y reintento sin leer el resultado actual.
4. **Administrador:** inspeccione la configuración de clasificación de cuenta si la IU del alumno no muestra las clasificaciones. No cambie la configuración de comentarios de L1 para reparar una solicitud de clasificación por estrellas.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Tipo de objeto de aprendizaje incorrecto, propietario o inscripción no válida | 400; INCORRECT_FIELD_VALUE o USER_MISMATCH | &#x200B;1. Desarrollador: Utilice el ID de inscripción de curso/programa de alumno actual, no un ID de objeto de aprendizaje u otro registro de alumno. 2. Administrador: compruebe la asignación de alumno/instancia prevista si falta la inscripción. 3. Administrador de integración: compruebe el contexto de usuario del token cuando se autorice un alumno incorrecto. |
| Falta la clasificación, no es un entero o está fuera de rango | 400; INCORRECT_FIELD_VALUE o diagnóstico de entrada | &#x200B;1. Desarrollador: enviar un objeto JSON plano que contenga una clasificación de enteros del 1 al 5. 2. Desarrollador: no envíe un valor nulo, un número entre comillas, una fracción o un cuerpo de puntuación L1. 3. Administrador/autor: ningún cambio en la interfaz corrige la forma JSON o el intervalo numérico. |
| No se muestra la clasificación después de una solicitud correcta | Problema de campo de presentación o respuesta, no error de solicitud automática | &#x200B;1. Desarrollador: lea la inscripción y distinga la calificación individual de los valores agregados de objetos de aprendizaje. 2. Administrador: compruebe la configuración de clasificación por estrellas de la cuenta. 3. Desarrollador: no reclamar puntos otorgados ni mostrar un agregado fabricado. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado. Utilice las GET de registro y de objetos de aprendizaje para inspeccionar datos de clasificación individuales y agregados.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 26

**GET /enrollments/{id}/waitlistPosition**

**Propósito:** Recuperar una posición de lista de espera.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | `learner:read` | 15 rpm |
| Administrador | No compatible con esta operación | No aplicable |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Trazado | cadena | Obligatorio | No publicado | El ID de inscripción lo devuelve la GET /enrollments para el alumno actual. |

### Solicitar la posición de inscripción en el curso

Obtener el ID de inscripción del curso del alumno actual de `GET /enrollments` o detalle. Inspect indica su estado al mostrar una lista de espera de cursos; no sustituya el curso ni el ID de instancia.

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/waitlistPosition
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK

2
```

El cuerpo es texto numérico sin formato, no `data`, una inscripción o un objeto JSON:API. El valor de ejemplo es ilustrativo; no derivan el movimiento de la cola ni un tiempo de inscripción garantizado de una posición.

### Tratar -1 como una búsqueda no concluyente

Los errores de validación, propiedad y búsqueda dentro de este flujo de trabajo pueden devolver `-1` con HTTP 200. No etiquete cada `-1` como no en lista de espera, cero usuarios en espera o una inscripción válida confirmada. Manténgalo como una posición no disponible/no concluyente hasta que se confirme el contexto de inscripción correcto.

1. **Desarrollador:** recupere de nuevo la inscripción de alumno, confirme el llamador y compare la vinculación de objeto de aprendizaje/instancia.
2. **Administrador:** inspecciona **Cursos > curso seleccionado > Lista de espera** y la instancia/alumno seleccionado cuando sea necesario investigar un resultado de la lista de espera.
3. **Administrador:** comprueba el estado actual de inscripción/espera y la configuración de la licencia/lista de espera de la instancia.
4. **Desarrollador:** conserva una posición no concluyente como distinta de una posición de cola numérica confirmada. Nunca reemplace cero o un registro exitoso fabricado.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Raw -1 o un cuerpo vacío o no numérico inesperado | 200 pueden seguir sin ser concluyentes; la búsqueda/validación puede fallar | &#x200B;1. Desarrollador: utilice el ID de inscripción de alumno exacto actual y analice el cuerpo como el resultado numérico documentado. 2. Administrador: Inspeccione el alumno y la instancia de curso seleccionada en Lista de espera/Alumnos. 3. Desarrollador: mostrar una posición no disponible cuando no pueda confirmarse; no inferir ninguna lista de espera. |
| Error de autenticación | 401 o diagnóstico de autorización | &#x200B;1. Desarrollador: confirme el token y el host regional. 2. Administrador de integración: compruebe la concesión de lectura y el usuario autorizado del alumno. 3. Administrador/autor: ninguna configuración de formación corrige un token no válido o caducado. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna; una búsqueda de posición.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado. Utilice los detalles de inscripción de alumnos por separado para el estado de inscripción y las relaciones.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 27

**GET /users/{id}/enrollments**

**Propósito:** Enumera las inscripciones de un alumno seleccionado por el administrador.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | No compatible con esta operación | No aplicable |
| Administrador | `admin:read` | 500 rph |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadena | No publicado | Opcional | Rutas de acceso de recursos relacionados. Utilice las rutas de acceso específicas del rol en este punto final y en la Sección 5. |
| `id` | Trazado | cadena | No publicado | Obligatorio | El ID de usuario de alumno de destino de un resultado autorizado de GET/usuarios; no es un ID de inscripción. |
| `page[cursor]` | Consulta | cadena | No publicado | Opcional | Continuación devuelta por la solicitud anterior. Omitir en la primera solicitud; mantener rol, filtros, ordenación e incluye sin cambios. |
| `page[limit]` | Consulta | entero | No publicado | Opcional; predeterminado `10` | Tamaño de página: default 10; máximo 10 con un include no vacío y 100 sin include. Utilice 10 en los ejemplos. |
| `filter.loTypes` | Consulta | Cadenas separadas por comas | No publicado | Opcional; predeterminado `"course"`; permitido: `course`, `learningProgram`, `jobAid`, `certification` | Elija el filtro en función del tipo de objeto de aprendizaje. |
| `filter.states` | Consulta | cadena | No publicado | Opcional; permitido: `active` | Seleccione Activo para obtener solo las inscripciones activas |
| `sort` | Consulta | cadena | No publicado | Opcional; predeterminado `"dateEnrolled"`; permitido: `dateEnrolled`, `-dateEnrolled` | Elija el tipo de ordenación que se aplicará a los resultados. La clasificación basada en la puntuación de recomendación solo se aplicará a los objetos de aprendizaje habilitados para PRL |

### Seleccione el alumno de destino

Use `admin:read` y un id. de usuario devuelto por una solicitud `GET /users` autorizada. El ID de usuario de destino no es un curso, una dirección de correo electrónico ni un ID de inscripción. Los tokens de alumno no obtienen acceso a esta ruta sustituyendo su propio ID de usuario.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341_88001_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED",
        "dateEnrolled": "2026-10-15T10:00:00.000Z",
        "progressPercent": 0
      },
      "relationships": {
        "learner": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        },
        "loInstance": {
          "data": {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

El tipo de objeto de aprendizaje predeterminado es `course`. Para solicitar otros tipos admitidos, establezca el filtro deliberadamente:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

La lista de administradores publica menos filtros de consulta que la lista de alumnos. No copie en él los controles de fecha límite/finalización/jerarquía del alumno. `filter.states=active` se refiere a inscripciones de cursos activas; no lo trate como un filtro de estado genérico de forma libre para todos los tipos de objetos de aprendizaje.

En el caso de los cursos con varias inscripciones, la lista de administradores normales devuelve las inscripciones principales. No es una exportación completa de varias inscripciones. Conserve los identificadores de inscripción de las acciones de asignación y use el extremo de detalle de inscripción de administrador para inspeccionar una inscripción adicional específica.

### Expandir aprendizaje relacionado

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject,loInstance.badge
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resolver la vinculación de la inscripción de destino `learningObject` y `loInstance` por tipo e ID. Una insignia de instancia configurada no prueba que el alumno de destino la haya obtenido; inspeccionar un registro `learnerBadge` real cuando se necesita una adjudicación.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Error de autenticación o función | 401 o diagnóstico de autorización | &#x200B;1. Desarrollador: use un token de contexto de administrador para esta ruta. 2. Administrador de integración: compruebe la región de permisos y cuentas de lectura de administración en Aplicaciones. 3. Administrador: confirmar que la integración está autorizada para la cuenta de destino; El autor no puede cambiar los permisos de OAuth. |
| Filtro, tamaño de página, cursor o inclusión no válidos | 400; Input, PAGE_LIMIT_OVER_MAX o diagnóstico de ruta de modelo | &#x200B;1. Desarrollador: utilice únicamente el conjunto de parámetros del administrador y el tamaño de página 10 para includes. 2. Desarrollador: inicie una nueva primera página después de cambiar el alumno de destino, los filtros o la inclusión. 3. Administrador/autor: ninguna configuración de formación corrige una consulta o un nombre de relación no válidos. |
| No se espera ninguna inscripción en el resultado | 200; no hay ninguna inscripción devuelta coincidente | &#x200B;1. Desarrollador: compruebe el usuario de destino exacto, la cuenta, los tipos de objeto de aprendizaje y la continuación devuelta. 2. Administrador: Inspeccione el alumno de destino y la formación/instancia seleccionada en Alumnos. 3. Autor/administrador: comprobar el ciclo de vida y el contexto de asignación real; no concluya que el alumno no tiene historial de aprendizaje en la primera página solo del curso. |

### Clasificación de paginación e inclusión

- **Paginación:** Cursor. Omitir la página[cursor] primero y conservar el mismo alumno de destino, los tipos de objeto de aprendizaje, los filtros, la ordenación y la inclusión al continuar.
- **Ordenación:** dateEnrolled de forma predeterminada o -dateEnrolled. La fecha de vencimiento del alumno no es una ordenación publicada aquí.
- **Incluir:** Solo administrador. Empiece con learningObject y, a continuación, loInstance.badge. Utilice una vinculación de inscripción exacta en lugar de una instancia predeterminada de objeto de aprendizaje.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 28

**POST /users/{id}/enrollments**

**Propósito:** Inscribir a un alumno como administrador.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | No compatible con esta operación | No aplicable |
| Administrador | `admin:write` | No se ha publicado ninguna tasa por operación |

**Cuerpo de solicitud:** **No hay cuerpo.** Indique el usuario de destino en la ruta y loId, loInstanceId y la opción de inscripción múltiple de curso deliberado en los parámetros de consulta.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Trazado | cadena | No publicado | Obligatorio | El ID de usuario de alumno de destino de un resultado autorizado de GET/usuarios; no es un ID de inscripción. |
| `loId` | Consulta | cadena | No publicado | Obligatorio | ID de objeto de aprendizaje público de GET /learningObjects. Consulte los requisitos y tipos de objetos de aprendizaje admitidos a continuación. |
| `loInstanceId` | Consulta | cadena | No publicado | Obligatorio | ID de instancia de detalle de objeto de aprendizaje con include=instance. Seleccione una instancia del mismo objeto. |
| `allowMultiEnrollment` | Consulta | booleano | No publicado | Opcional; predeterminado `false` | Opción de inscripción múltiple en los cursos; default false cuando se omite. Inclúyala explícitamente. No anula la política de curso o cuenta. |

### Preparar una asignación de administrador

**Permiso:** `admin:write`. **Cuerpo:** ninguno. Esto es solo consulta, incluso cuando un programa de aprendizaje es flexible; no envíe aquí el mapa de selección de `enroll` del alumno.

1. Obtenga el ID de usuario de destino de la detección de usuarios de administrador autorizado.
2. Obtenga el ID de objeto de aprendizaje y sus ID de instancia mediante solicitudes de detalle/objeto de aprendizaje del administrador. Seleccione la formación y la instancia previstas, no un ID de inscripción ni un valor predeterminado adivinado.
3. **Administrador:** compruebe el alumno de destino, la política de asignación, la instancia prevista, las fechas límite y la capacidad. **El autor** confirma el contenido publicado y los requisitos previos o la configuración de módulo relevantes.
4. Comprobar si hay una inscripción existente antes de una nueva asignación.
5. Elija `allowMultiEnrollment` explícitamente para un curso. Su valor predeterminado es false cuando se omite, aunque la referencia marca el campo requerido. No anula la política de cuenta/curso y no es una regla general para todos los tipos de objeto de aprendizaje. Para agregar una inscripción en una segunda instancia para un alumno que ya tiene una inscripción principal en otra instancia, envíe `allowMultiEnrollment=true`; con el valor predeterminado `false`, esa solicitud se rechaza. Consulte [Inscripción múltiple](#multi-enrollment).

### Solicitar: ningún cuerpo

Reemplace los tres ID. Mantenga el cuerpo vacío.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_88001&allowMultiEnrollment=false
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Respuesta ilustrativa

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

Se puede devolver una inscripción de curso existente válida. HTTP 200 por sí solo no prueba que se haya creado una nueva asignación, que se haya producido una nueva inscripción múltiple o que se haya restablecido el progreso del alumno. Conserva el ID de inscripción devuelto real.

### Confirme el resultado

1. Leer `GET /users/{id}/enrollments/{enrollmentId}` usando el usuario de destino y devolvió el ID de inscripción.
2. Inspect `state`, `learningObject` y `loInstance`. La lista de administradores comunes devuelve inscripciones de cursos principales; compare asignaciones adicionales utilizando sus ID de inscripción retenidos y el punto final de detalle.
3. **Administrador:** verifique el alumno y la instancia seleccionada en la página Alumnos del curso de formación.
4. Después de agotar el tiempo de espera, lea antes de repetir el POST. Mantenga el diario de acciones separado de la suposición de que 200 significa recién creado.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Valores de usuario de destino, objeto de aprendizaje o instancia incorrectos | 400; diagnóstico de entrada/inscripción | &#x200B;1. Desarrollador: redescubra todos los ID de la cuenta de administrador y utilice una instancia del mismo objeto de aprendizaje. 2. Administrador: inspeccionar el alumno y la asignación de formación/instancia prevista. 3. Autor: confirmar contenido/ciclo de vida cuando el curso de formación seleccionado no esté disponible. |
| Política de inscripción, estado de instancia o asignación de bloques de capacidad | 400; diagnóstico de inscripción específico | &#x200B;1. Desarrollador: retener y leer la respuesta saneada completa. 2. Administrador: examine la configuración de instancia, alumno, plaza/fecha límite y la política de asignación. 3. Autor/administrador: confirmar el contenido publicado y los requisitos previos aplicables antes de una solicitud corregida. |
| No se crea la inscripción adicional | 400; CREATION_FAILED con `errorId` ERROR_LEARNER_ALREADY_ENROLLED, ERROR_CRS_DOESNT_SUPPORT_ME o ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE | &#x200B;1. Desarrollador: lea `errorId` y `source.info` y, a continuación, enumere las inscripciones del usuario de destino. 2. Desarrollador: enviar `allowMultiEnrollment=true` solo cuando se desea una inscripción adicional; el valor predeterminado es `false`. 3. Administrador/autor: compruebe la configuración de inscripción múltiple de cursos y cuentas y el estado de la inscripción principal. Consulte [Errores de inscripción múltiple](#multi-enrollment-errors). |
| Resultado ambiguo o asignación repetida | Puede que ya exista la inscripción devuelta | &#x200B;1. Desarrollador: GET/enumera las inscripciones de usuarios de destino antes que otro POST. 2. Administrador: confirme la instancia deseada y si se ha configurado la inscripción múltiple para el curso. 3. Desarrollador: no inferir una nueva asignación o un restablecimiento del progreso únicamente a partir de un estado correcto. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna en el POST. Confirmar una asignación adicional mediante el ID de inscripción devuelto; la lista de administradores ordinarios no es un inventario completo de varias inscripciones.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado al crearse. Lea la inscripción devuelta a través del punto final de detalle del administrador posteriormente.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 29

**GET /users/{id}/enrollments/{enrollmentId}**

**Propósito:** Recuperar una inscripción seleccionada por el administrador.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | No compatible con esta operación | No aplicable |
| Administrador | `admin:read` | 500 rph |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `include` | Consulta | cadena | No publicado | Opcional | Rutas de acceso de recursos relacionados. Utilice las rutas de acceso específicas del rol en este punto final y en la Sección 5. |
| `id` | Trazado | cadena | No publicado | Obligatorio | El ID de usuario de alumno de destino de un resultado autorizado de GET/usuarios; no es un ID de inscripción. |
| `enrollmentId` | Trazado | cadena | No publicado | Obligatorio | Id. de inscripción devuelto. Para las rutas de administrador, debe identificar al alumno de destino en la dirección URL. |

### Recuperar la inscripción del alumno de destino

Utilice el ID de usuario de la detección de usuarios de administrador autorizado y un ID de inscripción devuelto por la lista de inscripción de ese usuario. Mantenga la coherencia entre el usuario y el propietario de la inscripción. Un identificador de recurso no tiene permiso para leer cuentas.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

La respuesta es `learningObjectInstanceEnrollment`, no una definición de objeto de aprendizaje o instancia. Lea la vinculación, el estado, las fechas y los campos aplicables de la asignación real `learningObject` y `loInstance`. No sustituya la inscripción del propietario del token de administrador ni la instancia predeterminada del objeto de aprendizaje.

### Expandir la instancia asignada

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213?include=loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213?include=learningObject,loInstance.badge
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Resuelva `data.relationships.loInstance.data` a su registro `learningObjectInstance` incluido. Siga `badge` para la configuración, no para una credencial ganada. Los campos relacionados publicados del modelo describen las formas de recursos disponibles; la disponibilidad de los datos sigue los permisos particulares de inscripción y cuenta.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Diagnóstico USER_MISMATCH | 400; USER_MISMATCH cuando se devuelve | &#x200B;1. Desarrollador: utilice el ID de usuario cuya lista de inscripción haya devuelto el ID de inscripción. 2. Administrador: inspeccione al alumno y a la formación/instancia seleccionada, en lugar de al propietario del token. 3. Desarrollador: mantener la coherencia de ruta y propietario; no utilice una discrepancia como mecanismo de detección. |
| Identificadores incorrectos, datos ausentes o inutilizables | 400 datos de diagnóstico de entrada o ningún dato de recursos utilizables | &#x200B;1. Desarrollador: Comience desde la lista de inscripción de usuarios de destino y conserve el ID devuelto. 2. Administrador: confirmar la asignación actual y la instancia/ciclo de vida. 3. Desarrollador: inspeccionar estado, datos y diagnósticos en lugar de requerir un universal 404 o fabricar una inscripción vacía. |
| Inclusión no válida o profundidad de inclusión excesiva | 400; diagnóstico de trayectoria de modelo | &#x200B;1. Desarrollador: Empiece con loInstance y, a continuación, amplíe a loInstance.badge según sea necesario. 2. Desarrollador: utilice nombres de relación y, como máximo, siete segmentos por trazado. 3. Administrador/autor: compruebe la configuración de instancias o insignias relevantes solo después de que la ruta sea válida. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna; inscripción única.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** Solo administrador. Clean read, loInstance y loInstance.badge se muestran. Utilice las relaciones de inscripción de destino, no una inscripción principal de alumno genérica.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 30

**PATCH /users/{id}/enrollments/{enrollmentId}**

**Propósito:** Actualizar la fecha de finalización de acceso al contenido del curso.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | No compatible con esta operación | No aplicable |
| Administrador | `admin:write` | No se ha publicado ninguna tasa por operación |

**Cuerpo de la solicitud:** Objeto de inscripción de curso JSON:API-style obligatorio con data.id y attributes.lastAccessDate coincidentes.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Trazado | cadena | No publicado | Obligatorio | El ID de usuario de alumno de destino de un resultado autorizado de GET/usuarios; no es un ID de inscripción. |
| `enrollmentId` | Trazado | cadena | No publicado | Obligatorio | Id. de inscripción devuelto. Para las rutas de administrador, debe identificar al alumno de destino en la dirección URL. |
| `body` | Cuerpo | objeto JSON | No publicado | Obligatorio | El cuerpo de JSON se describe por separado a continuación. Una lista de campos de respuesta no es una lista de escritura permitida. |

### Actualizar solo la fecha de finalización de acceso al contenido del curso

**Permiso:** `admin:write`. **Tipo de objeto de aprendizaje admitido:** curso. El campo público `lastAccessDate` es la **fecha de finalización de acceso a contenido**, no la última hora de actividad del alumno. Esta acción no es un PATCH general de progreso, puntuación, estado, fecha límite o cambio de instancia.

1. Obtenga el ID de usuario de destino de la detección de usuarios de administrador y el ID de inscripción de curso de la lista o el detalle de inscripción de ese usuario.
2. Lea la inscripción actual y verifique su curso e instancia.
3. **Administrador:** confirma el período de acceso al contenido aprobado para esa instancia de alumno/curso. **El autor** no cambia las concesiones de aplicación ni utiliza esta API para omitir la directiva.
4. Reemplace los ID de usuario/inscripción y la marca de tiempo de ejemplo. Mantenga `data.id` exactamente igual al Id. de inscripción de ruta.
5. Utilice una marca de tiempo ISO-8601 válida a más tardar `2038-01-19T03:14:07.000Z`. Valide la fecha localmente antes de enviar.

### Solicitud

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "lastAccessDate": "2027-01-31T23:59:59.000Z"
    }
  }
}
```

No agregue `progressPercent`, `score`, `hasPassed`, `state`, `completionDeadline` ni otros campos que esperen una actualización de progreso. Otros campos analizados no se pueden escribir simplemente porque aparezcan en GET o en un ejemplo de modelo amplio.

### Respuesta y confirmación

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "lastAccessDate": "2027-01-31T23:59:59.000Z"
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

1. GET la misma inscripción seleccionada por el administrador después de PATCH.
2. Compare el `attributes.lastAccessDate` devuelto con la fecha de finalización de acceso prevista.
3. Confirme que la vinculación de usuario de destino/curso/instancia sigue siendo la asignación prevista. No interprete la escritura como finalización, gradación o un modificador de instancia.
4. **Administrador:** Inspeccione la directiva de asignación/acceso al contenido del alumno si es necesario investigar el comportamiento de acceso resultante.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Falta el cuerpo/id/fecha o está mal formado | 400; diagnóstico de campo/entrada; lastAccessDate no puede dejarse vacío cuando sea aplicable | &#x200B;1. Desarrollador: envía data.id, el tipo de inscripción correcto y un valor de lastAccessDate ISO-8601 no vacío. 2. Desarrollador: Haga que los ID de cuerpo y ruta sean iguales y preserve el usuario de destino. 3. Administrador/autor: ningún cambio de IU repara un JSON mal formado o una fecha que falta. |
| La fecha de acceso supera el límite admitido | 400; BAD_REQUEST; Compruebe lastAccessDate. | &#x200B;1. Desarrollador: utilice una marca de tiempo válida en o antes del 19T03:14:07.000Z 2038-01. 2. Administrador: convenir en el período de acceso permitido previsto en lugar de sustituir un valor arbitrario a largo plazo. 3. Desarrollador: vuelva a leer el campo después de una solicitud corregida. |
| Inscripción no de curso | 400; BAD_REQUEST; learningProgram, certificación y actualizaciones de inscripción de jobAid no están permitidos aquí | &#x200B;1. Desarrollador: confirmar el tipo de objeto de aprendizaje de la inscripción de destino. 2. Administrador: utilice el flujo de trabajo del producto compatible correspondiente a ese tipo de formación. 3. Desarrollador: no cambie el prefijo ni reutilice un ejemplo de curso para otro tipo de objeto de aprendizaje. |
| El usuario de destino no coincide con el propietario de inscripción | 400; USER_MISMATCH | &#x200B;1. Desarrollador: recuperar la inscripción a través de la lista de usuarios prevista/detalle. 2. Administrador: confirme la asignación del alumno. 3. Desarrollador: mantenga alineados el usuario de la URL, el ID de inscripción y el ID del cuerpo antes de volver a intentarlo. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado en el PATCH. Utilice la GET de inscripción de administrador para comprobar la fecha de finalización del acceso.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Extremo 31

**DELETE /users/{id}/enrollments/{enrollmentId}**

**Propósito:** Dar de baja a un alumno como administrador.

### Disponibilidad y tarifa

| Contexto | Disponibilidad Y OAuth Grant | Tasa de publicación |
| --- | --- | --- |
| Administración | No compatible con esta operación | No aplicable |
| Administrador | `admin:write` | No se ha publicado ninguna tasa por operación |

**Cuerpo de solicitud:** Ninguno. Esta operación no tiene cuerpo de solicitud JSON.

### Parámetros

| Parámetro | Ubicación | Tipo | Administración | Administrador | Significado |
| --- | --- | --- | --- | --- | --- |
| `id` | Trazado | cadena | No publicado | Obligatorio | El ID de usuario de alumno de destino de un resultado autorizado de GET/usuarios; no es un ID de inscripción. |
| `enrollmentId` | Trazado | cadena | No publicado | Obligatorio | Id. de inscripción devuelto. Para las rutas de administrador, debe identificar al alumno de destino en la dirección URL. |

### Eliminar una inscripción seleccionada por el administrador

**Permiso:** `admin:write`. **Cuerpo:** ninguno. Obtenga los ID de usuario e inscripción a partir de la detección de administrador autorizado; confirmar su relación antes de la retirada.

1. Lea la inscripción de destino y su curso/programa/certificación, instancia seleccionada y estado actual.
2. **Administrador:** confirme la solicitud de eliminación aprobada y el alumno previsto en la página Alumnos del curso de formación.
3. Envíe a este DELETE solo para una inscripción de formación admitida. Esta operación rechaza la desinscripción de la ayuda de trabajo del administrador.
4. Lleve un registro del usuario/inscripción previsto y lea el resultado antes de decidir si desea repetir una solicitud que ha agotado el tiempo de espera.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

No se necesita ningún cuerpo JSON a petición o respuesta correcta. No suponga 204 simplemente porque otro DELETE de ALM lo utilice. Esta acción no elimina la cuenta del alumno ni la definición de formación.

### Confirme el resultado

1. Lea o enumere las inscripciones del usuario para el tipo de objeto de aprendizaje relevante e inspeccione el estado, los datos y los diagnósticos devueltos.
2. **Administrador:** inspeccione la página Alumnos del curso de formación seleccionado y la instancia deseada.
3. Tratar los detalles faltantes, los datos históricos y una lectura fallida de manera diferente; no requieren un estado de registro universal ausente para cada tipo de formación.
4. Una acción de eliminación de ayuda de trabajo de alumno en otro lugar no es prueba de que un token de administrador pueda eliminar una ayuda de trabajo aquí.

### Errores y comprobaciones

| Condición | HTTP Y Diagnóstico | Solución de problemas ordenada |
| --- | --- | --- |
| Inscripción/usuario de destino no coincidente | 400; USER_MISMATCH | &#x200B;1. Desarrollador: obtenga la inscripción a través de esa lista de usuarios de destino y mantenga la coherencia de la ruta de acceso del usuario. 2. Administrador: inspeccione la asignación de alumno deseada, no el propietario del token de integración. 3. Desarrollador: corrija los identificadores antes que otro DELETE. |
| Destino de ayuda de trabajo | 400; BAD_REQUEST; se rechaza la desinscripción de ayuda de trabajo de administrador | &#x200B;1. Desarrollador: no envíe una inscripción jobAid a esta operación de administrador. 2. Administrador: utilizar el flujo de trabajo del producto de ayuda de trabajo compatible correspondiente; no elimine el contenido para simular la anulación de la inscripción. 3. Desarrollador: no copiar la semántica de la ayuda de trabajo del alumno al administrador. |
| La inscripción o la directiva impiden la eliminación | 400; diagnóstico específico de anulación de inscripción/entrada | &#x200B;1. Desarrollador: conservar la respuesta corregida completa y leer la asignación de destino actual. 2. Administrador: examine al alumno, la instancia de formación y la política de eliminación aprobada. 3. Autor/administrador: confirmar el ciclo de vida cuando se sustituyó o retiró la formación/instancia; no lo intente ciegamente. |

### Clasificación de paginación e inclusión

- **Paginación:** Ninguna en el DELETE.
- **Ordenación:** No se ha publicado ningún parámetro de ordenación; no agregue uno.
- **Incluir:** No publicado. Utilizar lecturas de inscripción de administrador admitidas para la confirmación; no se requiere gráfico de respuesta incluido.

### Comprobaciones de solicitud comunes

Para errores de autenticación o permisos, use [Acceso y tokens](#error-access). Para los ID, parámetros o JSON mal formados, use [Formato de solicitud](#error-format). Para un error de inclusión o paginación, use [Incluir y paginación](#error-include). Estas secciones de solución de problemas identifican al desarrollador y las comprobaciones aplicables del administrador de integración, el administrador o el autor. No vuelva a intentar una solicitud errónea sin cambios.

## Varias inscripciones

Un curso puede permitir que un alumno mantenga inscripciones en más de una de sus instancias al mismo tiempo. En esta sección se describe el comportamiento de estas inscripciones en las operaciones de esta guía. Solo se aplica a los cursos. Los programas de aprendizaje, las certificaciones y las ayudas de trabajo no crean inscripciones adicionales.

### Términos y configuración

| Término | Significado |
| --- | --- |
| Inscripción primaria | La primera inscripción del alumno en un curso. Un alumno tiene como máximo una inscripción en la enseñanza primaria por curso. Las listas de inscripción de alumnos y administradores predeterminadas lo devuelven, y la relación de solo alumno `enrollment` de un objeto de aprendizaje señala a él. |
| Inscripción adicional | Una inscripción en una instancia diferente del mismo curso, creada mientras existe la inscripción principal. Tiene su propio ID de inscripción. |
| `multienrollmentEnabled` | Booleano en un curso en lecturas de objetos de aprendizaje del alumno (solo cursos). Se muestra si el curso permite más de una inscripción para un alumno. El recurso de cuenta tiene un campo con el mismo nombre para la configuración de nivel de cuenta. |
| `allowMultiEnrollment` | Parámetro de consulta en `POST /enrollments` (alumno) y `POST /users/{id}/enrollments` (administrador). Solicita al servicio que cree una inscripción adicional cuando el alumno ya tiene una inscripción principal en otra instancia. |
| `includeMultiInstanceEnrollments` | Parámetro de consulta en la lista de alumnos `GET /enrollments`. Añade las inscripciones adicionales del alumno a la respuesta. |

Cada inscripción tiene su propio ID. Para un alumno y un curso, la inscripción principal puede ser `course:77341_88001_48213` y una inscripción adicional `course:77341_88002_48213`. Tratar los ID de inscripción como opacos: Almacene el ID que devuelve la API junto con su instancia y no cree uno desde un curso, una instancia y un usuario.

La inscripción múltiple tiene una configuración de nivel de cuenta y una configuración de **inscripción múltiple** por curso que configura un autor o un administrador. Al crear una inscripción adicional, se comprueba la configuración del curso. La lectura y la cancelación de la inscripción de inscripciones adicionales también dependen de la configuración de la cuenta, por lo que debe mantener ambas configuraciones habilitadas mientras los alumnos realicen inscripciones adicionales.

### Crear una inscripción adicional

Solo se crea una inscripción adicional cuando se cumplen todas estas condiciones:

1. El alumno ya tiene una inscripción principal y se encuentra en una instancia diferente a la solicitada.
2. La inscripción primaria está activa. Si está a la espera de aprobación o de una licencia, o no está activa, la solicitud falla con `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`.
3. El curso permite la inscripción múltiple (`multienrollmentEnabled` es `true`).
4. La solicitud lo pide. La operación del alumno lo hace de forma predeterminada, porque `allowMultiEnrollment` tiene el valor predeterminado `true`. La operación de administrador no lo hace, porque su valor predeterminado de `allowMultiEnrollment` es `false`.
5. El alumno aún no se ha inscrito en la instancia solicitada.
6. La nueva inscripción se activará inmediatamente. Se rechaza una solicitud que incluya al alumno en una lista de espera o en estado de aprobación en lugar de crear una inscripción adicional. Las reglas de instancia, como los plazos, la ventana de inscripción y la capacidad, también pueden rechazar la solicitud.

`allowMultiEnrollment` solo se aplica a los cursos y se omite para otros tipos de objetos de aprendizaje. El parámetro de alumno no aparece en la referencia de la API Swagger para la función de alumno, pero `POST /enrollments` lo acepta. Envíe `allowMultiEnrollment=false` a la operación del alumno cuando la aplicación no deba crear nunca una inscripción adicional: a continuación, la solicitud se rechaza para un alumno que ya tiene una inscripción principal en otra instancia.

### Resultado por situación

Esta tabla describe una solicitud de inscripción de curso para una instancia (`loInstanceId`). Las operaciones de alumno y administrador siguen las mismas reglas; sólo difieren en el valor predeterminado de `allowMultiEnrollment`.

| Las inscripciones del alumno en el curso. | `allowMultiEnrollment` | Resultado |
| --- | --- | --- |
| Ninguno | Cualquiera | La inscripción se crea como la inscripción principal, sujeta a las reglas de instancia habituales. |
| Una inscripción (principal o adicional, en cualquier estado) en la instancia solicitada. | Cualquiera | Una respuesta de éxito con esa inscripción existente. No se crea, cambia o restablece nada. Lea `state` y `loInstance`. |
| Inscripción primaria activa en otra instancia y el curso permite la inscripción múltiple | `true` | Se crea una inscripción adicional en la instancia solicitada, si estuviera activa inmediatamente. |
| Inscripción primaria en otra instancia y el curso permite la inscripción múltiple | `false` | HTTP 400, `Creation failed. Check inputs.`, `errorId` `ERROR_LEARNER_ALREADY_ENROLLED`. |
| La inscripción primaria en otra instancia y el curso no permite la inscripción múltiple | Cualquiera | HTTP 400, `Creation failed. Check inputs.`, `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME`. |
| La inscripción primaria en otra instancia que no está activa y el curso permite la inscripción múltiple | `true` | HTTP 400, `Creation failed. Check inputs.`, `errorId` `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`. |

**Ejemplo de alumno.** El alumno ya tiene la inscripción principal `course:77341_88001_48213`. Reemplace ambos ID por valores de su cuenta.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:30:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88002",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

La respuesta tiene la misma forma que cualquier inscripción. Un nuevo ID para una instancia diferente confirma que se ha creado una inscripción adicional. Un ID que ya tenga significa que la solicitud devolvió la inscripción existente para esa instancia.

**Ejemplo de administrador.** La respuesta tiene la misma forma. La operación de administrador necesita `allowMultiEnrollment=true` para crear la inscripción adicional.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Errores de inscripción múltiple

Estos errores de creación utilizan HTTP 400 y el título `Creation failed. Check inputs.`. Coincidir en `errorId` y `source.info`, porque el título es el mismo para todos los errores de creación.

| Condición | `errorId` | `source.info` | Causa y qué hacer |
| --- | --- | --- | --- |
| El curso no permite la inscripción múltiple | `ERROR_CRS_DOESNT_SUPPORT_ME` | `Course doesn't support Multi enrollments` | El alumno tiene una inscripción principal en otra instancia y el curso solo permite una inscripción. Esta comprobación se ejecuta antes de leer `allowMultiEnrollment`, por lo que `true` no ayuda. Use `PATCH /enrollments` para cambiar la instancia o pregunte al autor o administrador si el curso debe permitir varias inscripciones. |
| La solicitud ha rechazado una inscripción adicional | `ERROR_LEARNER_ALREADY_ENROLLED` | `Learner is already enrolled into this instance` | El curso permite la inscripción múltiple, pero `allowMultiEnrollment` era `false`. La operación de administrador utiliza `false` cuando se omite el parámetro. Enviar `allowMultiEnrollment=true` si se pretende una inscripción adicional. Use `errorId` para reconocer este caso: el texto del mensaje nombra &quot;esta instancia&quot; aunque la inscripción existente se encuentre en otra instancia. |
| La inscripción primaria no está activa | `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` | `Learner is already enrolled into another instance` | El curso permite la inscripción múltiple y la solicitud se solicita, pero la inscripción primaria está en espera, pendiente de aprobación o no está activa. Un administrador comprueba el estado de la inscripción principal. |
| La inscripción adicional no estaría activa inmediatamente o se produciría un error en otra regla de inscripción | No devuelto | `Given (Course, Learning Path OR Certification) is not available for enrollment.` | Por ejemplo, la instancia solicitada necesita aprobación o un lugar en la lista de espera. Un administrador o autor comprueba el tipo de inscripción de la instancia, su capacidad y los plazos de entrega. |

Otras reglas de inscripción, como una ventana de inscripción cerrada o una fecha límite cruzada, utilizan el mismo título con sus propios `errorId` y `source.info`.

```json
{
  "title": "Creation failed. Check inputs.",
  "errorId": "ERROR_CRS_DOESNT_SUPPORT_ME",
  "source": {
    "info": "Course doesn't support Multi enrollments"
  }
}
```

### Leer inscripciones adicionales

| Operación | Inscripción primaria | Inscripción adicional |
| --- | --- | --- |
| Alumno `GET /enrollments` | Devuelto | Se devuelve sólo cuando `includeMultiInstanceEnrollments=true` y `filter.loTypes` incluyen `course`. El parámetro no tiene efecto cuando se proporciona `ids`. |
| Alumno `GET /enrollments/{id}` | Devuelto por su ID | Devuelto por su propio ID |
| Relación de `enrollment` en un objeto de aprendizaje (alumno) | Apunta a ello | No incluido |
| Administrador `GET /users/{id}/enrollments` | Devuelto | No devuelto |
| Administrador `GET /users/{id}/enrollments/{enrollmentId}` | Devuelto por su ID | Devuelto por su propio ID |

### Conmutar, cancelar la inscripción y otras operaciones

**Cambiar la instancia (`PATCH /enrollments`).** Un modificador mueve la inscripción **principal** del alumno. La API utiliza la instancia de `enrollmentId` solo para rechazar una solicitud cuyo destino sea la misma instancia y, a continuación, solicita al administrador de aprendizaje que cambie la inscripción principal del alumno en ese curso. La instancia de `enrollmentId` no elige qué inscripción se mueve, por lo que el envío de un identificador de inscripción adicional cambia la inscripción principal, no la adicional. Utilice el ID de la inscripción principal como origen. La referencia de API no tiene ninguna operación que mueva una inscripción adicional a otra instancia.

**Dar de baja (`DELETE /enrollments/{id}` y `DELETE /users/{id}/enrollments/{enrollmentId}`).** La instancia del ID de inscripción selecciona la inscripción que se va a quitar.

- Al eliminar una inscripción adicional, solo se elimina esa inscripción. La inscripción primaria y cualquier otra inscripción adicional se mantienen.
- Si se elimina la inscripción primaria mientras el alumno mantiene inscripciones adicionales, no se abandona el curso sin una inscripción primaria: una inscripción adicional ocupa su lugar. Después de quitar una inscripción principal, enumere las inscripciones del alumno con `includeMultiInstanceEnrollments=true` y reemplace los ID principales y adicionales que almacene.
- Las reglas normales de darse de baja se aplican a la inscripción que se elimina, como la configuración de darse de baja del alumno de la formación y la fecha límite de darse de baja de la instancia.

**xAPI.** Cuando un alumno tenga más de una inscripción en un curso, envíe la extensión `courseInstanceId` con cada instrucción xAPI para que Learning Manager pueda aplicar el resultado del módulo a la instancia deseada. La guía del desarrollador de xAPI describe cómo se elige la instancia.

### Enfoque recomendado

1. Lea el curso con `GET /learningObjects/{id}?include=instances`. Confirme que `multienrollmentEnabled` es `true` y elija una instancia en la que el alumno no tenga ninguna inscripción.
2. Enumere las inscripciones del alumno con `filter.loTypes=course&includeMultiInstanceEnrollments=true`. Confirme que la inscripción principal está activa y que no se ha devuelto `loInstance` como la instancia elegida.
3. Enviar la solicitud de inscripción. No confíe en un valor predeterminado: establezca `allowMultiEnrollment` explícitamente en ambas operaciones.
4. Almacene el ID de inscripción devuelto con su instancia. Compárelo con los ID que ya tenga antes de tratarlo como nuevo.
5. Lea cada inscripción con su propio identificador y confirme `state` y `loInstance`.
6. Después de un cambio o una anulación de la inscripción de la inscripción principal, vuelva a enumerar las inscripciones y actualice todos los ID almacenados.

## Solucionar errores

Utilice el estado HTTP junto con los campos de respuesta reales. No asuma un sobre de error ni trate cada HTTP 200 como un recurso completo correcto. Los nombres de diagnóstico de esta guía identifican categorías de error; no son una promesa de que cada nombre aparezca en una propiedad `code`.

### Leer la respuesta

Los errores pueden contener `title` y `source.info` de nivel superior con `code`, `errorId` o `errors` opcionales. En su lugar, algunas respuestas de recursos contienen advertencias/errores de metadatos. Las respuestas de puerta de enlace o transporte pueden estar vacías o no ser JSON. Conserve el estado y una respuesta corregida para el diagnóstico, sin suponer que los campos que faltan no implican ningún error.

**Ejemplo abreviado de objeto ausente; Estado HTTP 400:**

```json
{
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "course:77341"
  }
}
```

**Ejemplo abreviado de límite de páginas; Estado HTTP 400:**

```json
{
  "title": "Page limit exceeded",
  "source": {
    "info": "10"
  }
}
```

Estos ejemplos omiten intencionadamente diagnósticos específicos de la solicitud. Nunca comparta tokens de acceso, direcciones URL firmadas, registros personales o detalles de diagnóstico internos de un error.

<a id="error-access"></a>

### Acceso y tokens

**Se aplica a:** errores de permisos y HTTP 401, `UNAUTHORIZED_ACCESS`; para un 403 devuelto, siga la misma investigación de permiso.

1. **Desarrollador:** confirma el host regional y un encabezado `Authorization: Bearer <access-token>` formado correctamente. Utilice un distintivo válido para la aplicación, cuenta o usuario previstos. Nunca pegue el token en un mensaje de asistencia técnica.
2. **Desarrollador:** compare el método/ruta exactos con su tabla de alumno/administrador. Un token de administrador no se acepta en todos los extremos de alumno y el selector de funciones no cambia los permisos del token.
3. **Administrador de integración:** abre **Aplicaciones**, inspecciona las concesiones de lectura/escritura y el contexto de cuenta autorizada del alumno/administrador de la aplicación registrada y usa el flujo de autorización admitido para obtener el acceso necesario.
4. **Administrador:** confirma la cuenta o el usuario de destino deseado cuando el token es válido, pero la aplicación se está utilizando en un contexto incorrecto.
5. **Autor:** ninguna edición de contenido puede reparar un token caducado, falta un encabezado de portador, una concesión incorrecta o una identidad de token incorrecta. Autorización correcta en primer lugar; investiga el acceso al contenido solo después de que la autenticación se realice correctamente.

<a id="error-format"></a>

### Formato de solicitud

**Se aplica a:** errores de entrada HTTP 400; `BAD_REQUEST`, `MISSING_PARAM`, `UNEXPECTED_PARAM`, `PARAM_NOT_AS_EXPECTED`, `INCORRECT_FIELD_KEY`, `INCORRECT_FIELD_VALUE`, `FIELD_TYPE_INCORRECT`, `DATA_OBJECT_MISSING`, diagnósticos inesperados o que faltan campos, o un título de cuerpo no válido.

1. **Desarrollador:** compare el método/ruta, los valores necesarios y la forma del cuerpo con el ejemplo del extremo. Los valores de matriz de GET/consulta están separados por comas; Las matrices de cuerpo JSON son matrices reales. Mantenga las claves literales de cuerpo de consulta con puntos sin formato.
2. **Desarrollador:** obtiene ID de la sección 6, conserva su tipo/prefijo/caso y codifica cada valor de ruta/consulta. No intercambie ningún objeto de aprendizaje, instancia, inscripción, módulo, recurso de contenido o identificador de grado.
3. **Desarrollador:** para cuerpos JSON:API-style, mantenga `data.type` correcto y haga que el ID de cuerpo sea igual al ID de ruta. Para asignaciones de clasificación plana o `enroll`, no agregue un contenedor JSON:API.
4. **Desarrollador:** usa los valores permitidos enumerados y los tipos de JSON adecuados. Evite los valores nulos u omitidos cuando la acción necesite un valor explícito, como una dirección URL de envío o una clasificación.
5. **Administrador/autor:** ninguna configuración de IU repara JSON mal formado, sintaxis de consulta no admitida o un intervalo numérico incorrecto. Pídales que comprueben los valores configurados solo cuando la solicitud utilice un valor formado correctamente que debe existir en la cuenta, como un catálogo, una ciudad, una etiqueta o un autor.
6. Corrija los datos introducidos antes de volver a intentarlo. No envíe repetidamente la misma solicitud 400.

<a id="error-include"></a>

### Incluir y paginar

**Se aplica a:** `MODEL_PATH_DOESNT_EXIST` (la ruta del modelo no existe), `TOO_LONG_MODEL_PATH` (la ruta del modelo es demasiado larga), `PAGE_LIMIT_OVER_MAX` (se ha superado el límite de páginas), ruta de acceso no accesible `BAD_REQUEST`, diagnósticos de ordenación/paginación no válidos.

1. **Desarrollador:** confirme la operación y la función de inclusión de publicación. Comience con una llamada limpia y, a continuación, establezca una relación de primer nivel con su modelo.
2. **Desarrollador:** solo usa nombres de relación. Quitar `data`, `included`, `attributes` y nombres de atributo de las rutas de acceso de inclusión; mantenga cada trazado de puntos dentro de siete segmentos.
3. **Desarrollador:** usa el tamaño de página 10 para las listas expandidas y la paginación de sesiones de conflicto. Una lista de no inclusión de 100 registros no permite 100 con ID de inclusión ni 100 explícitos.
4. **Desarrollador:** solicita rutas de módulo/contenido de objetos de aprendizaje o detalles de instancia en lugar de listas/consultas de objetos de aprendizaje. Mantenga el cuerpo de la solicitud, los filtros, la ordenación y la inclusión sin cambios mientras continúa con una secuencia de cursores.
5. **Desarrollador:** solo usa los símbolos de ordenación publicados del rol. Para la ordenación de objetos de aprendizaje con fecha de vencimiento/inscripción, proporcione el subconjunto de estados de alumno necesario. No utilice el administrador `dueDate` como pedido real.
6. **Administrador/Autor:** compruebe la configuración de instancia/módulo/insignia/aptitud solo cuando una ruta de acceso válida no tenga datos relacionados. Las ediciones de la interfaz de usuario no corrigen una ruta mal escrita o demasiado profunda, ni un tamaño de página excesivo.

### Falta la visibilidad del recurso o no coincide el usuario

**Se aplica a:** `OBJECT_DOESNT_EXIST`, `USER_MISMATCH`, un recurso que falta o no se puede usar o una lista correcta que omite un registro esperado.

1. **Desarrollador:** redescubra el elemento en la misma cuenta/región/función. Para las operaciones automáticas, se devuelven ID para el alumno que ha iniciado sesión. Para las rutas de administrador, obtenga la inscripción de la lista de usuarios de destino seleccionados y mantenga la coherencia del propietario de la ruta.
2. **Desarrollador:** inspecciona la continuación y los filtros. Una primera página de solo curso no es un historial completo de alumnos y la búsqueda de ID directos no es una búsqueda entre cuentas sin restricciones.
3. **Administrador:** compruebe la cuenta/grupo de alumnos, el catálogo habilitado, el contenido/uso compartido del catálogo y la asignación de instancia seleccionada.
4. **Autor/administrador:** comprueba la publicación/el ciclo de vida, las instancias retiradas/reemplazadas y la relación principal/secundario prevista.
5. No inferir la eliminación global de la invisibilidad u omisión del alumno. Los objetos que faltan o son invisibles suelen utilizar HTTP 400; algunos flujos de trabajo devuelven datos vacíos o parciales. Mantenga un resultado no resuelto distinto de una relación vacía confirmada.

### Creación o actualización de inscripciones

**Se aplica a:** `PAYLOAD_NOT_APPLICABLE`, `INVALID_PAYLOAD`, `CREATION_FAILED`, diagnósticos de actualizaciones no compatibles, errores de dependencia por curso o un error específico de directiva de inscripción.

1. **Desarrollador:** elija la ruta de acceso y la familia de cuerpos correcta: inscripción de solo consulta de alumno, asignación de programa flexible `enroll`, cambio de curso, envío de prueba o PATCH de fecha de acceso de administrador.
2. **Desarrollador:** Inspecciona la inscripción actual y cualquier devolución por curso `errors` antes de volver a escribir. Una inscripción de curso existente devuelta no es prueba de una nueva tarea.
3. **Administrador:** inspecciona el tipo de inscripción, el estado de aprobación/espera, la audiencia del alumno, las licencias, las fechas límite y la instancia seleccionada.
4. **Autor/administrador:** compruebe la publicación, los requisitos previos, las asignaciones/planes de estudio de programas flexibles, la configuración del cambio de instancia de curso y la configuración adaptable según corresponda.
5. Para un error de programa flexible HTTP 424 notificado, concilie cada curso afectado y la inscripción en el programa. No asumas el comportamiento de todo o nada ni repitas cada tarea a ciegas.
6. **Desarrollador:** después de la corrección, lea el identificador de inscripción, el estado y la vinculación de objeto de aprendizaje/instancia resultantes. No utilice una respuesta completa como carga grabable.

### Varias inscripciones

**Se aplica a:** `CREATION_FAILED` con `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME`, `ERROR_LEARNER_ALREADY_ENROLLED` o `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`; una solicitud de inscripción que devuelva una inscripción que no esperaba; una inscripción adicional que falta en la lista predeterminada.

1. **Desarrollador:** leyó `errorId` y `source.info` primero. El título es el mismo para todos los errores de creación. Los casos se enumeran en [Errores de inscripción múltiple](#multi-enrollment-errors).
2. **Desarrollador:** enumera las inscripciones del alumno para el curso con `includeMultiInstanceEnrollments=true` y compara cada `loInstance` devuelto con la instancia solicitada. Un ID devuelto que ya tiene significa que el alumno ya se ha inscrito en esa instancia y no se ha creado ninguna nueva inscripción.
3. **Administrador/autor:** compruebe la configuración de **inscripción múltiple** del curso, la configuración de la cuenta y el estado de la inscripción principal del alumno. Una inscripción principal pendiente o en espera de aprobación bloquea una inscripción adicional.
4. **Desarrollador:** no vuelva a intentarlo con un valor de `allowMultiEnrollment` diferente a menos que una inscripción adicional sea el resultado de trabajo previsto. Use `PATCH /enrollments` solo para mover la inscripción principal.
5. Si falta una inscripción adicional de `GET /enrollments`, agregue `includeMultiInstanceEnrollments=true` (con `filter.loTypes` incluido `course`) o léala por su propio identificador de inscripción. La lista de administradores no devuelve inscripciones adicionales.

### Darse de baja

**Se aplica a:** `DELETION_FAILED`, errores de directiva de anulación de inscripción/fecha límite, propietario incorrecto o restricción de ayuda de trabajo del administrador.

1. **Desarrollador:** confirma el alumno/inscripción de destino y lee su estado real y la instancia seleccionada antes que el DELETE.
2. **Administrador/autor:** inspecciona el permiso de anulación de la inscripción de alumnos y la fecha límite de la instancia. Los estados de formación completado/caducado/rechazado/caducado del alumno no son candidatos normales de anulación de la inscripción automática.
3. **Administrador:** solo usa un flujo de trabajo de eliminación de administrador admitido aprobado cuando se deniega la eliminación del alumno. Esta familia rechaza la desinscripción de la ayuda de trabajo del administrador.
4. **Desarrollador:** después de agotar el tiempo de espera, lea o enumere el destino antes de repetir el DELETE. Los cuerpos vacíos exitosos son normales; no convierta un cuerpo vacío en un error de error de JSON.

### Comentarios y valoraciones

1. **Desarrollador:** distingue los comentarios de L1 de una valoración basada en estrellas. Comentarios utiliza las preguntas y la puntuación del formulario actual; rating usa un entero plano `rating` de 1 a 5.
2. **Desarrollador:** confirme que el alumno es el propietario de la inscripción. El envío de L1 requiere el estado completado/aprobado aplicable; La valoración no se limita al aprendizaje completado únicamente mediante esta API.
3. **Administrador:** en busca de errores de L1, inspecciona el formulario asignado a la instancia exacta, el estado habilitado y la configuración del programa/curso aplicable en **Formularios de comentarios/Comentarios del alumno** o la interfaz de usuario **Configuración > Comentarios** existente.
4. **Administrador:** para la presentación de la clasificación, inspeccione la configuración de clasificación por estrellas, no la configuración de comentarios de L1.
5. **Desarrollador:** recupera el formulario actual y usa tipos o identificadores de pregunta reales. No edite un indicador obligatorio para evadir el formulario configurado. Si los comentarios ya se han almacenado, confirme el registro antes de repetirlo.
6. Corrija localmente los tipos/JSON con formato incorrecto. La edición de la IU sin autor corrige una clasificación fraccional, un envoltorio de cuerpo incorrecto o un token de portador no válido.

### Prueba de actividad o certificación

1. **Desarrollador:** confirme la acción: la actividad utiliza el módulo `submissionUrl`; la certificación externa usa la inscripción `url`. Ambos vinculan una referencia de archivo en lugar de cargar bytes.
2. **Desarrollador:** obtenga el ID de módulo/inscripción a través de la cadena de detección admitida y use la URL del flujo de trabajo de carga admitida. Coincide con los ID de ruta y cuerpo.
3. **Autor:** para una actividad, compruebe la configuración de módulo/sesión habilitada para envío y la hora de inicio. **El administrador** comprueba la inscripción de instancia seleccionada del alumno.
4. **Administrador:** para la prueba, compruebe el emisor de la certificación externa, la inscripción de alumnos, el estado actual de la prueba/revisión y la política de fecha de finalización. No reemplace una prueba enviada simplemente enviando otra URL.
5. **Desarrollador:** usa una extensión de prueba admitida y una fecha válida cuando se proporciona. Una URL de prueba que falta puede dejar los datos sin cambios y una URL con eco no es una prueba de aprobación. Vuelva a leer el registro.

### Actualización de finalización adaptable

1. **Desarrollador:** verifica el tipo de curso o programa de aprendizaje, el par objeto de aprendizaje/instancia devuelto y la inscripción de alumno actual. Use esta mutación solo intencionalmente.
2. **Administrador/autor:** confirma el contenido adaptable y la configuración de aprendizaje obligatorio aplicable; el contenido ordinario no es un sustituto.
3. Para `ERROR_NOT_ENROLLED`, confirme la asignación real. Para `ERROR_NOT_COMPLETED`, inspeccione el estado completado actual. Para `ERROR_NOT_ELIGIBLE_FOR_ROLLBACK`, detenga los reintentos e inspeccione los requisitos de finalización aplicables con el administrador o el autor.
4. **Desarrollador:** lee el `errorId`, título e información de la respuesta pública en lugar de esperar el nombre de la cadena principal en `code`. Estas categorías públicas de errores utilizan HTTP 400.
5. Una vez completado el proceso, vuelva a leer el progreso o la inscripción y actualice la vista del alumno. No trate 200 vacíos como un nuevo premio completado o una lectura inofensiva.

### Lista de espera o resultado de capacidad

1. **Desarrollador:** distingue una posición numérica de lista de espera de un recuento de resumen o reserva. `-1` puede ser una búsqueda no concluyente o errónea, incluso con HTTP 200.
2. **Desarrollador:** confirma la inscripción de alumno actual exacta y la instancia seleccionada.
3. **Administrador:** inspeccione las vistas del curso **Lista de espera** y **Alumnos**, el estado de espera del alumno y la configuración de la licencia o lista de espera de la instancia.
4. Mantenga los datos de posición/capacidad no disponibles separados de cero o ningún conflicto. Volver a leer antes de una decisión de inscripción; la lectura no reserva un lugar.

### Limitación y errores temporales

1. **Desarrollador:** lee el estado HTTP y `Retry-After` cuando se proporciona. Ritmo por las unidades publicadas del punto final; 500 rph por hora, no por minuto.
2. Reduzca la simultaneidad, enlace los reintentos de lectura y utilice retrasos cada vez mayores con vibraciones. No transforme una lectura errónea en una lista vacía correcta.
3. Antes de volver a intentar un cambio tras agotarse el tiempo de espera o un error temporal, compruebe si el cambio ya se ha producido.
4. **Administrador de integración:** confirme los requisitos de la aplicación y del acceso operativo. **El administrador** confirma el contexto de la cuenta si el problema es específico de la cuenta; Una edición de contenido de autor no es un remedio para la limitación.
5. Póngase en contacto con el servicio de asistencia del Adobe para obtener información sobre el método/ruta corregidos, el estado, los ID relevantes y los errores cuando una solicitud correctamente formada siga fallando. No incluya tokens, direcciones URL firmadas ni registros de respuestas personales.

## Notas importantes de uso

### Opciones de integración recomendadas

- **Comenzar con el tamaño de página 10.** Crear solo una lista de no incluir admitida cuando sea necesario; mantenga distintos los límites de ID por lotes y la excepción independiente de la vista previa.
- **Descubrir una vez y expandir deliberadamente.** Utilice los datos de lista para las vistas de lista y un objeto de aprendizaje seleccionado para los módulos, el contenido y las relaciones de aptitudes. Evite una solicitud de detalle por tarjeta de lista cuando una lista o inclusión adecuada proporcione los datos necesarios.
- **Conservar un registro de identificador con tipo.** Almacenar la cuenta/región, el tipo de recurso y el identificador devuelto juntos. La instancia de una inscripción no se debe reemplazar por una instancia predeterminada de objeto de aprendizaje, y un identificador de recurso de contenido no es un identificador de módulo.
- **Mantén separados los flujos de trabajo de alumnos y administradores.** No reenvíe ID de usuario arbitrarios bajo un token de administrador ni trate al administrador como una prueba de visibilidad del alumno.
- **Usar cuerpos de escritura mínimos.** Copie el ejemplo de solicitud del extremo, no el modelo de recursos completo. Los campos modificables difieren según la acción aunque el modelo de respuesta sea el mismo.
- **Conservar id. de inscripción actualizados.** Un cambio de curso puede devolver un nuevo ID de inscripción de destino. Utilícelo para solicitudes posteriores de valoración, comentarios y detalles.
- **Separa las inscripciones principales y adicionales.** Almacene cada ID de inscripción con su instancia. Un modificador mueve la inscripción primaria, y la anulación de la inscripción primaria puede promover una adicional. Enumere las inscripciones de nuevo después de cualquiera de las acciones. Consulte [Inscripción múltiple](#multi-enrollment).
- **Leer los cambios.** Las respuestas 2001/201/204 vacías son formularios de éxito válidos; compruebe el estado mediante el seguimiento admitido, en lugar de analizar un cuerpo no existente o asumir una nueva asignación.
- **Mantén distintos los errores y los resultados vacíos.** Un valor de pertenencia falso, una lista de recomendaciones vacía, un registro de vista previa omitido, un archivo de inclusión no resuelto y una solicitud errónea tienen significados diferentes.
- **Respetar la configuración real.** La visibilidad, la idoneidad para la inscripción, los requisitos previos, las licencias, el acceso de pago, la duración de la sesión, el permiso de envío y la finalización son decisiones independientes.
- **Considerar la actualización de finalización adaptable como una mutación.** Puede cambiar la finalización o el progreso. Nunca lo ejecute en una programación de sondeo simplemente para actualizar una pantalla.
- **Usar nuevas digitalizaciones para la sincronización.** Los cursores devueltos no son puntos de control duraderos. Desduplicar por tipo/ID, conservar el contexto de solicitud dentro de una digitalización e iniciar una nueva secuencia para la siguiente ejecución.
- **Minimizar datos personales y direcciones URL.** Los registros relacionados de alumno/insignia/envío pueden ser confidenciales, y las direcciones URL de inicio/descarga pueden incluir autorización. Mantenga los tokens y el acceso administrativo en el lado de confianza adecuado de la aplicación.

### Interpreta los campos comunes con cuidado

| Campo o relación | Interpretación correcta |
| --- | --- |
| localizedMetadata[].name | Nombre de objeto de aprendizaje localizado; no es un atributo de nombre raíz o coincidencia de primer idioma garantizada |
| enrollment | Inscripción del alumno en la enseñanza primaria en un objeto de aprendizaje; no todas las inscripciones múltiples o una lista de administradores |
| instancias | ID de instancia relacionados disponibles; no hay confirmación de la inscripción de alumno actual |
| isBookmarks | Estado del marcador de objeto de aprendizaje personal cuando se devuelve; no es la inscripción o un marcador de tema de reproductor |
| lastAccessDate | Fecha de finalización de acceso al contenido del curso en el PATCH administrador; no última actividad |
| hasPasado y completado/dateCompleted | Campos de aprobado/finalización distintos; inspeccionar el recurso real y los criterios configurados |
| clasificación | Calificación individual de matriculación o estructura de calificación de objetos de aprendizaje según el modelo; puntuación no L1 |
| url | Referencia de prueba de certificación externa en una inscripción; no es un campo de inicio de curso general |
| submitUrl | referencia de envío del módulo de actividad; no aprobación o bytes cargados |
| insignia frente a insignia de alumno | Definición configurada frente a un registro de insignia de usuario ganada |
| catálogos | atributo LO; no es una relación denominada catálogos que se va a incluir |
| prequisiteConstraints | Ortografía pública exacta; no cambie el nombre de la clave de API de forma silenciosa |

### Mantener la confirmación separada del cambio

Almacena la acción deseada y el destino antes de enviarla. Después, utilice una lista/GET autorizada para leer el estado real del recurso. Esto es especialmente importante cuando la escritura devuelve una inscripción existente, un cuerpo vacío, un valor de envío repetido o resultados por curso. No haga que una escritura ciega vuelva a intentar el mecanismo de confirmación.

## Crear flujos de trabajo comunes

### Página Descubrimiento del alumno y Detalles

1. Obtener ID de catálogo visibles para el alumno a través de `GET /catalogs` si la experiencia tiene ámbito de catálogo.
2. Use `GET /learningObjects` o la consulta de POST de solo lectura con tipos de objetos de aprendizaje, filtros, tamaño de página y ordenación deliberados.
3. Leer los campos de presentación de `data[].attributes.localizedMetadata`. Mantenga cada Id. de objeto de aprendizaje público y su `loType`.
4. Abra un objeto de aprendizaje seleccionado usando `GET /learningObjects/{id}` sin incluir primero, luego agregue `instances`, `skills.skillLevel.skill` y otras relaciones necesarias.
5. Para los módulos/contenido, utilice el detalle de objeto de aprendizaje `instances.loResources.resources` o el detalle de instancia `loResources.resources`. Resuelva cada vinculación por tipo e ID.
6. Mostrar la inscripción/capacidad/acceso de pago como decisiones independientes, no como consecuencias de la detección.

### Programa de aprendizaje e instancias constitutivas

1. Detectar el programa con `filter.loTypes=learningProgram`; incluir programas mejorados deliberadamente cuando sea necesario.
2. Lea las relaciones de instancia y `subLOs` del programa. Utilice los ID de curso reales devueltos y las asignaciones de `subLoInstances` aplicables en lugar de la instancia predeterminada supuesta de cada curso.
3. Lea un curso/instancia seleccionado antes de ofrecer una opción de sesión.
4. Para una selección de programa flexible, utilice el flujo de inscripción/actualización de alumnos con un mapa plano de `enroll` y los ID de instancia de curso seleccionados reales.
5. Después de escribir, inspeccione las inscripciones en los cursos afectados y en los programas, así como los resultados por curso. Confirme el plan de estudios o las asignaciones con el administrador o el autor cuando falle una selección.

### Inscripción automática y progreso

1. Descubra el objeto de aprendizaje y las instancias del alumno actual; leer las inscripciones existentes con el tipo de objeto de aprendizaje correcto.
2. Compruebe el tipo de inscripción configurado, la capacidad y el tiempo de la instancia, los requisitos previos y el acceso de pago o adaptativo aplicable.
3. Inscripción de alumno POST con `loId` y `loInstanceId`; ningún organismo para la inscripción en cursos ordinarios/certificaciones/ayudas de trabajo.
4. Almacene el ID de inscripción devuelto e inspeccione su estado. Esperar o aprobar no es una inscripción activa inmediata.
5. Recupere la inscripción con `include=loInstance,loResourceGrades.loResource` cuando se necesiten resultados del módulo.
6. Hacer coincidir el progreso con su contexto de módulo/recurso devuelto; no lo derive de una insignia o marcador configurado.

### Cambiar una instancia de curso

1. Lea la inscripción al curso del alumno actual y las instancias del curso disponibles.
2. Confirme la configuración del conmutador de instancias con el autor/administrador y elija otra instancia no retirada del mismo curso.
3. El PATCH `/enrollments?enrollmentId=...` usa exactamente una asignación de instancia de curso a destino.
4. Guarde el ID de inscripción de destino devuelto y léalo de nuevo para confirmar la vinculación y el progreso de la instancia.
5. No simule el cambio eliminando y volviendo a crear la inscripción.

### Inscribir a un alumno en una segunda instancia de un curso

1. Lea el curso con `GET /learningObjects/{id}?include=instances`. Confirme que `multienrollmentEnabled` es `true` y elija una instancia en la que el alumno no tenga ninguna inscripción.
2. Enumere las inscripciones del alumno con `filter.loTypes=course&includeMultiInstanceEnrollments=true`. Confirme que la inscripción principal está activa y que no se ha devuelto `loInstance` como la instancia elegida.
3. Enviar la solicitud de inscripción con `allowMultiEnrollment` establecido explícitamente: alumno `POST /enrollments` o administrador `POST /users/{id}/enrollments` con `allowMultiEnrollment=true`.
4. Almacene el ID de inscripción devuelto con su instancia. Un ID devuelto que ya tienes significa que el alumno ya se ha inscrito en esa instancia.
5. Lea la inscripción principal y la adicional por sus propios ID y confirme cada `loInstance`.
6. Use `PATCH /enrollments` solo para mover la inscripción principal. Después de un cambio o una anulación de la inscripción de la inscripción principal, vuelva a enumerar las inscripciones y actualice los ID almacenados.

### Enviar una actividad o prueba externa

1. Decida si la acción está dirigida a un módulo o a una inscripción de certificación externa.
2. Obtenga los ID de módulo de los detalles de objeto de aprendizaje/instancia o los ID de inscripción de certificación externa del descubrimiento de inscripción de alumnos.
3. Complete el flujo de trabajo de carga compatible y utilice la referencia de archivo devuelta.
4. PATCH la actividad con `submissionUrl` o la inscripción de prueba con `url`, manteniendo el tipo de recurso correcto y el Id. de cuerpo/ruta coincidente.
5. Vuelva a leer el destino. El envío no es una aprobación, un estado de aprobado o una finalización de certificación.
6. El autor comprueba la configuración de la actividad/sesión; El administrador comprueba la asignación de alumnos o la política de certificación/revisión de pruebas. Ningún cambio de IU repara un JSON mal formado o un error de token.

### Recopilar comentarios y una valoración

1. Lea la inscripción de alumno actual e identifique la instancia correcta del curso/programa.
2. Recupere el formulario L1 de esa instancia después de confirmar el estado de finalización/aprobación aplicable y la disponibilidad de comentarios.
3. Generar respuestas a partir de los identificadores/tipos de pregunta devueltos y la configuración admitida; enviar el JSON de comentarios al punto final de comentarios de inscripción.
4. Controlar 204 vacíos sin exigir un recurso. Utilice el informe o la vista Comentarios de los administradores para confirmar las respuestas almacenadas cuando sea necesario.
5. Tratar la valoración de estrellas por separado: una inscripción válida en un curso o programa puede enviar una clasificación de enteros planos de 1 a 5. Lea la información agregada de la calificación individual y el objeto de aprendizaje por separado.

### Administración de inscripciones de administradores

1. Descubra el usuario de destino autorizado, el objeto de aprendizaje y la instancia prevista mediante lecturas de administrador.
2. Enumere las inscripciones del usuario con tipos de objeto de aprendizaje y continuación deliberados antes de asignar otro.
3. POST la asignación de solo consulta con una opción de inscripción múltiple de curso explícita y sin cuerpo JSON.
4. Lea la inscripción devuelta con el mismo usuario de destino y confirme el estado y la instancia.
5. Cuando se aprueba, el PATCH solo `lastAccessDate` del curso para su fecha de finalización de acceso; no incluya campos de estado o progreso arbitrarios.
6. Para la eliminación aprobada, DELETE la inscripción de curso/programa/certificación admitida e inspeccione el resultado a través de la vista Lecturas/Alumnos administradores . No enviar un destino de ayuda de trabajo de administrador.

### Actualizar finalización adaptable elegible

1. Utilice las lecturas de instancia/objeto de aprendizaje e inscripción para identificar el contenido adaptable previsto y la inscripción completada.
2. Confirme la configuración aplicable con el administrador o el autor. La elegibilidad se verifica mediante la acción; la terminación por sí sola no es garantía de éxito.
3. Pida al alumno que confirme la acción de cambio de progreso y, a continuación, al POST `refreshCompletion` sin cuerpo.
4. Gestiona 200 inscripciones/progresos vacíos y de nueva lectura, incluido el aprendizaje relacionado afectado, según sea necesario.
5. No ejecute esta operación como una actualización de lectura, un comando de finalización genérico o un bucle de reintento automático después de una denegación de elegibilidad.

### Inventario periódico autorizado

1. Inicie una nueva secuencia de lista de objetos de aprendizaje para cada ejecución con la función deseada y los tipos de objetos de aprendizaje explícitos.
2. Mantén los filtros, la ordenación y el tamaño de la página, así como la inclusión sin cambios en esa secuencia. Para una consulta de POST, conserve su cuerpo en cada página.
3. Siga la continuación, rechace los bucles de cursores repetidos y concilie los registros por cuenta/tipo/ID.
4. Mantén distintas las páginas con errores, las páginas vacías con éxito y los recursos omitidos o invisibles. No convierta silenciosamente los errores en eliminaciones.
5. No almacene un cursor de fin como un punto de control de próxima ejecución duradero ni afirme que los filtros de fecha de creación proporcionan una fuente completa de cambio/eliminación.

## Prepararse para el inicio

Utilice estas comprobaciones con su propia cuenta de prueba y configuración antes de conectar los datos de aprendizaje de producción. Pruebe los contextos de alumno y administrador por separado.

| Verificar | Propietario | Preparación o confirmación previstas |
| --- | --- | --- |
| Región y privilegio mínimo | Administrador de integración/desarrollador | Solicitud registrada, subvenciones OAuth correctas y host regional asignado; no hay secretos en los registros visibles para el cliente |
| Audiencia y contenido | Administrador/autor | Contenido publicado, catálogo activado/compartido, grupo de alumnos correcto e instancia prevista |
| manejo de identificadores | Desarrollador | Los identificadores proceden de la tabla de detección; coincidencia de ID de cuerpo/ruta; Los ID de instancia/inscripción de origen y destino siguen siendo distintos |
| Filtros predeterminados | Desarrollador | Pruebe explícitamente el valor predeterminado de solo curso y la opción de tipos de objeto de aprendizaje/programa mejorado prevista |
| Paginación | Desarrollador | Completar varias páginas con el contexto de solicitud sin cambios; mantener órganos de POST; detener cursores repetidos; iniciar cada digitalización posterior de nuevo |
| Límites e incluye | Desarrollador | Página de inicio10; probar una inclusión válida primera/más profunda; controlar lotes o rutas de gran tamaño sin reserva silenciosa |
| Diferencias de alumno/administrador | Desarrollador / Administrador de integración | No se utilizan rutas de roles no admitidas; la respuesta del administrador no implica acceso de alumno ni inscripción personal |
| Resultados de inscripción | Administrador/desarrollador | Los resultados existentes, inscritos, en espera/aprobación y de instancia seleccionada se gestionan mediante el estado devuelto real |
| Conmutador de instancia | Autor/Administrador/Desarrollador | Configuración de curso admitida, destino válido diferente, ID de inscripción de destino devuelto conservado, progreso comprobado |
| Varias inscripciones | Autor/Administrador/Desarrollador | Configuración de inscripción múltiple de cursos y cuentas, ID almacenados independientes para las inscripciones principal y adicional, y creación, cambio y cancelación de la inscripción probados para un alumno que tenga dos inscripciones |
| Envío de actividad | Autor/Administrador/Desarrollador | Corregir módulo/sesión, inscripción propia, permiso de envío, referencia de archivo cargado admitida y lectura de seguimiento |
| Prueba externa | Administrador/desarrollador | Emisor externo, inscripción de alumno correcta, estado/fecha de revisión permitida, URL de prueba de lectura sin necesidad de aprobación |
| Comentarios y valoraciones | Administrador/desarrollador | Formulario de instancia actual, completado/aprobado para comentarios, forma de respuesta correcta y solicitud de clasificación de estrellas plana separada |
| Éxito vacío | Desarrollador | Bookmark201, feedback204, activity/refresh200 y la anulación de la inscripción de cuerpos vacíos no activan errores del analizador JSON |
| Actualización de finalización adaptable | Administrador/Autor/Desarrollador | contenido adaptable y flujo de trabajo de elegibilidad previsto; confirmación deliberada; progreso cambiado volver a leer |
| Diagnósticos y reintentos | Desarrollador | Estado HTTP más campos de error reales, advertencias de metadatos, retrasos en la limitación y no reintentos de escritura a ciegas |
| Privacidad | Administrador/administrador/desarrollador de integración | Recopilación/uso compartido de datos aprobados y tokens corregidos, direcciones URL firmadas, registros de usuarios, envíos y comentarios |

### Antes de un cambio de producción

1. Identifica el alumno, la formación, la instancia y la acción exactos, incluida cualquier fecha de acceso al contenido o instancia de destino seleccionada.
2. Confirme la aprobación de la empresa y el registro actual a través de la lista/GET de la función correspondiente.
3. Envíe solo los campos de cuerpo/consulta admitidos del extremo una vez.
4. Vuelva a leer el resultado y registre el estado o ID real resultante.
5. Detener e investigar una solicitud errónea, denegación de elegibilidad o resultado dependiente parcial; no amplíe los permisos ni modifique la configuración del contenido simplemente para que se realice correctamente una solicitud errónea.

## Preguntas más frecuentes

**¿Puede un token de administrador llamar a cada operación del alumno?**
No. El acceso de administrador no es un superconjunto. Utilice la tabla de disponibilidad para el método o la ruta exactos y la concesión de OAuth correcta. El selector de funciones de referencia de API no modifica un token.

**¿Esta familia crea o edita definiciones de cursos?**
No proporciona una interfaz CRUD de creación de objetos de aprendizaje general. `POST /learningObjects/query` es una lectura, y las escrituras de inscripción/envío/comentarios tienen sus propios propósitos específicos. Utilice flujos de trabajo de creación/producto compatibles para la configuración de contenido.

**¿Por qué faltan rutas de aprendizaje en mi primera lista?**
La lista de objetos de aprendizaje y la consulta tienen el valor predeterminado `course`. Solicite `learningProgram` explícitamente y establezca `filter.ignoreEnhancedLP=false` cuando necesite programas mejorados. Se siguen aplicando las reglas de audiencia/publicación.

**¿Dónde está el nombre del objeto de aprendizaje?**
Lea `attributes.localizedMetadata[].name` para obtener la configuración regional deseada. No es un campo de objeto de aprendizaje `attributes.name` plano, y la ordenación de la configuración regional no garantiza que la primera entrada coincida con el idioma del alumno.

**¿Cómo puedo obtener un módulo de instancia de curso o un ID de inscripción?**
Utilice la tabla de identificadores de la sección 6. El detalle de objeto de aprendizaje con `include=instances` proporciona instancias; agregar `instances.loResources` para módulos. Las listas de inscripción de alumnos o administradores proporcionan ID de inscripción. No divida ni construya ID.

**¿Por qué no se incluye la devolución de un objeto completo?**
Compruebe que la operación/función admite include, que la ruta de acceso utiliza relaciones y que cada vinculación coincide tanto por el tipo como por el identificador. La falta de vinculación o los datos incluidos no resueltos no son una prueba automática de que no existe ningún objeto. La visibilidad y la configuración de la cuenta siguen siendo válidas.

**¿Puedo usar la lista de objetos de aprendizaje para expandir cada módulo?**
Usar solicitudes de detalle/instancia para rutas de acceso de `loResources`. Comience en el objeto de aprendizaje elegido y expanda `instances.loResources.resources` en lugar de depender de rutas de módulo restringidas en la lista o consulta.

**¿Garantiza la inscripción un abono real o un resultado de recomendación?**
No. La inscripción en el catálogo, la visibilidad, la idoneidad, la capacidad, los requisitos previos, el acceso de pago y la inscripción real son independientes. Una lectura no reserva un asiento ni completa el aprendizaje.

**¿Qué PATCH cambia de instancia?**
Use `PATCH /enrollments?enrollmentId=...` con un mapa plano de `enroll` para el flujo de trabajo de curso o programa flexible compatible. `PATCH /enrollments/{id}` es una prueba de certificación externa. El PATCH de inscripción de administrador solo cambia la fecha de finalización de acceso al contenido de un curso.

**¿Cómo inscribo a un alumno en una segunda instancia del mismo curso?**
Envíe la misma solicitud de inscripción con el ID de la otra instancia. El curso y la cuenta deben permitir la inscripción múltiple, y la inscripción principal del alumno debe estar activa. La operación del alumno crea la inscripción adicional de forma predeterminada; la operación de administrador necesita `allowMultiEnrollment=true`. Consulte [Inscripción múltiple](#multi-enrollment).

**¿Por qué la solicitud de inscripción devolvió una inscripción, pero no apareció nada nuevo?**
Si el alumno ya tiene una inscripción en la instancia solicitada (principal o adicional, en cualquier estado), la API devuelve esa inscripción en lugar de un error. Compare el Id. devuelto y `state` con las inscripciones que ya tiene en su poder.

**¿Qué inscripción mueve un cambio cuando el alumno tiene más de uno?**
La inscripción primaria. La instancia de `enrollmentId` no elige la inscripción que se va a mover y ninguna operación de esta guía mueve una inscripción adicional. Consulte [Inscripción múltiple](#multi-enrollment).

**¿Qué significa lastAccessDate en administrator PATCH?**
Es la fecha de finalización de acceso al contenido, no la última actividad del alumno. Utilice el límite de marca de tiempo admitido y lea el campo de nuevo. No actualiza el progreso, el grado o el estado de finalización.

**¿Los comentarios y las valoraciones son los mismos?**
No. Los comentarios de L1 utilizan las preguntas/puntuación del formulario actual y las comprobaciones de finalización/aprobación aplicables, lo que devuelve 204 vacíos. La clasificación utiliza un entero plano entre 1 y 5 para una inscripción válida de curso/programa y puede devolver un objeto vacío o puntos otorgados.

**¿La vinculación de una dirección URL de archivo aprueba un envío o certificación?**
No. Los puntos finales de actividad/prueba vinculan las referencias de archivo admitidas. La revisión/aprobación y la finalización son independientes. Lea el destino y use el flujo de trabajo de administrador o autor correspondiente; una URL con eco o un estado 200 no es prueba de aprobación.

**¿Por qué no hay JSON después de un cambio correcto?**
Varias operaciones devuelven intencionalmente cuerpos vacíos de éxito. Los marcadores utilizan 201, los comentarios 204 y el envío o la actualización de actividades 200. Siga la lectura de confirmación del extremo en lugar de requerir un recurso JSON.

**¿Qué significa la posición -1 en la lista de espera?**
Considere que no es concluyente o que no está disponible hasta que se confirmen la inscripción del alumno y la lista de espera. Los errores de validación y búsqueda también pueden producir -1 con HTTP 200. No es un resultado universal confiable no en lista de espera.

**¿Puedo actualizar cualquier curso completado para volver a calcular el progreso?**
No. La actualización de la finalización es una mutación del alumno para los cursos adaptables y los programas de aprendizaje elegibles. Comprueba la inscripción, la finalización y la elegibilidad, y puede revertir el estado completado. No es una lectura en caché inofensiva.

**¿Puede un cursor ser mi punto de comprobación de sincronización incremental?**
No. Utilícelo solo para continuar con la misma secuencia de solicitud. Iniciar un nuevo análisis para una ejecución posterior; no lo trate como una instantánea estable, un punto de control duradero o una fuente de eliminación.

**¿Puedo reutilizar los ID y URL de ejemplo?**
No. Son ficticios. Descubre ID de cuenta reales a través de los terminales enumerados, completa el flujo de trabajo de carga compatible cuando corresponda y prueba los cambios con tus propios registros aprobados.

## Recursos adicionales

### Referencias de API

- [Referencia de la API US Swagger](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [Referencia de la API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [Referencia de API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [Referencia de la API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Manual de desarrolladores de aplicaciones](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)

Utilice el host regional asignado a la cuenta para las solicitudes de autorización y de API. Seleccione la función requerida en la referencia y consulte la operación exacta, el modelo y los valores permitidos antes de añadir un nuevo flujo de trabajo.

### Configuración del producto y experiencia del alumno

- [Crear, modificar y publicar cursos](https://experienceleague.adobe.com/en/docs/learning-manager/using/authors/courses)
- [Crear instancias de cursos, inscribir alumnos y configurar comentarios](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/courses)
- [Crear y administrar certificaciones](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/certifications)
- [Administrar catálogos y uso compartido](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/catalogs)
- [Cursos de alumnos, cambio de instancias y clasificaciones](https://experienceleague.adobe.com/en/docs/learning-manager/using/learner/courses)
- [Configurar formularios de comentarios de L1 reutilizables](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/l1-feedback-form)

Estas páginas de productos describen la configuración de la interfaz de usuario y las experiencias compatibles. No añaden métodos, permisos, campos grabables ni parámetros de solicitud a una operación de API. Utilice el punto final de esta guía y las reglas de solicitud específicas de la función al conectar esas experiencias a su aplicación.
