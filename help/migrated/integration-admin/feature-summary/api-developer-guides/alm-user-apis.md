---
title: 'API de usuario de Adobe Learning Manager: Guía del desarrollador'
description: Conecte los perfiles de alumnos, las inscripciones, los logros, las aptitudes, las notificaciones y las recompensas con sus aplicaciones.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: user
endpoint_count: 34
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '32405'
ht-degree: 2%
---

# API de usuario de Adobe Learning Manager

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
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Conecta tus flujos de trabajo de aprendizaje y personal con las API de usuario de Adobe Learning Manager. Crea experiencias de aprendizaje personalizadas, automatiza las tareas de usuario e inscripción asistidas, e incorpora logros, habilidades, notificaciones y recompensas a tus aplicaciones.

Esta guía explica 34 operaciones de la API de usuario, incluido el acceso de alumnos y administradores, ejemplos de solicitudes, información relacionada, requisitos de configuración y solución de problemas. Utilice las tablas de permisos de extremo para elegir el acceso adecuado para cada tarea.

**Antes de comenzar:** Registre la aplicación y obtenga un token de acceso con los permisos necesarios. Pruebe los cambios de usuario, las inscripciones, los ajustes preestablecidos de progreso, las calificaciones y las transacciones puntuales en una cuenta de prueba antes de utilizarlas con datos de alumno.

[Abra la referencia de la API Swagger de la región de su cuenta](#test-in-the-swagger-api-reference).

## Índice

1. [Ámbito y asignación de recursos](#scope-and-resource-map)
2. [Referencia rápida y matriz de funciones](#quick-reference-and-role-matrix)
3. [Dependencias de configuración de integración, autor y administrador](#admin-author-and-integration-setup-dependencies)
4. [Autenticación, regiones, privacidad y seguridad de escritura](#authentication-regions-privacy-and-write-safety)
5. [Convenciones, familias de cargas útiles, paginación y límites](#conventions-payload-families-pagination-and-limits)
6. [Campo de recurso y referencia de relación](#resource-field-and-relationship-reference)
7. [Extremo 1: GET/usuario](#endpoint-1)
8. [Extremo 2: GET /userGroups/{userGroupId}/users](#endpoint-2)
9. [Extremo 3: GET/usuarios](#endpoint-3)
10. [Extremo 4: POST/usuarios](#endpoint-4)
11. [Extremo 5: GET /users/{email}/accounts](#endpoint-5)
12. [Extremo 6: DELETE /users/{id}](#endpoint-6)
13. [Extremo 7: GET /users/{id}](#endpoint-7)
14. [Extremo 8: PATCH /users/{id}](#endpoint-8)
15. [Extremo 9: GET /users/{id}/enrollments](#endpoint-9)
16. [Extremo 10: POST /users/{id}/enrollments](#endpoint-10)
17. [Extremo 11: DELETE /users/{id}/enrollments/{enrollmentId}](#endpoint-11)
18. [Extremo 12: GET /users/{id}/enrollments/{enrollmentId}](#endpoint-12)
19. [Extremo 13: PATCH /users/{id}/enrollments/{enrollmentId}](#endpoint-13)
20. [Extremo 14: POST /users/{id}/userRedeemGamificationPoints](#endpoint-14)
21. [Extremo 15: GET /users/{userId}/learningObjects/{loId}/userBadges](#endpoint-15)
22. [Extremo 16: POST /users/{userId}/moduleResetPost](#endpoint-16)
23. [Extremo 17: GET /users/{userId}/skillInterests](#endpoint-17)
24. [Extremo 18: GET /users/{userId}/userBadges](#endpoint-18)
25. [Extremo 19: GET /users/{userId}/userBadges/{id}](#endpoint-19)
26. [Extremo 20: GET /users/{userId}/userGroups](#endpoint-20)
27. [Extremo 21: POST /users/{userId}/userModuleGrade](#endpoint-21)
28. [Punto final 2: GET /users/{userId}/userNotifications](#endpoint-22)
29. [Extremo 23: GET /users/{userId}/userSkills](#endpoint-23)
30. [Extremo 24: GET /users/{userId}/userSkills/{id}](#endpoint-24)
31. [Extremo 25: POST /users/externalGamificationPoint](#endpoint-25)
32. [Extremo 26: POST/avatar](#endpoint-26)
33. [Extremo 27: DELETE/avatar](#endpoint-27)
34. [Extremo 28: GET /users/{id}/calendar](#endpoint-28)
35. [Extremo 29: GET /users/userNotifications/{id}](#endpoint-29)
36. [Extremo 30: PATCH /users/{userId}/userNotifications/{id}](#endpoint-30)
37. [Extremo 31: PUT /users/{userId}/userNotificationsMarkRead](#endpoint-31)
38. [Extremo 32: GET /userSettings](#endpoint-32)
39. [Extremo 33: PATCH /userSettings](#endpoint-33)
40. [Extremo 34: GET /loResourceGrades/{id}](#endpoint-34)
41. [Solucionar errores](#troubleshoot-errors)
42. [Notas importantes de uso](#important-usage-notes)
43. [Crear flujos de trabajo comunes](#build-common-workflows)
44. [Resolver problemas y prepararse para el inicio](#resolve-issues-and-prepare-for-launch)
45. [Preguntas más frecuentes](#faq)
46. [Recursos adicionales](#additional-resources)

Para conocer las claves JSON exactas y los pasos de expansión de llamada limpia, consulte [Usar include para recuperar información relacionada](#use-include-to-retrieve-related-information).

## Ámbito y asignación de recursos

La etiqueta **user** es una agrupación de referencia de API, no un único límite de autorización uniforme. Estas operaciones abarcan varios tipos de recursos y flujos de trabajo de aplicaciones.

| Área | Operaciones | Principal preocupación |
| --- | --- | --- |
| Identidad y ciclo de vida del usuario | Usuario actual; lista de usuarios/detalle/crear/actualizar/eliminar; detección de cuentas de correo electrónico | Identidad, propiedad por parte del sistema responsable de estos detalles, privacidad, editabilidad de campo |
| Grupos | miembros del grupo; grupos de usuarios | Pertenencia y visibilidad de la audiencia, no inscripción automática |
| Inscripciones | Enumerar/crear/detalle/actualizar/eliminar en /users/{id}/enrollments | Fechas de asignación administrativa y de acceso al contenido del curso |
| Credenciales | Lista/detalle de insignias por usuario e insignias por objeto de aprendizaje | Premios ganados frente a definiciones de insignia configuradas |
| Aptitudes | Intereses de aptitudes y aptitudes de usuario ganadas/en curso | El interés no es logro y una aptitud de usuario no es una definición de aptitud |
| Notificaciones | Lista de notificaciones de usuarios, detalle, actualización y marcado-lectura | La lista es de solo lectura en la API, incluido el contexto de administración; los campos detail, update y mark-read son solo para alumnos |
| Progreso y gradación | moduleResetPost; userModuleGrade | Cambios destructivos en el progreso, efectos secundarios en el logro, identidad de contenido e instancia |
| Interacción | Canjear puntos; agregar puntos externos | Disciplina en las transacciones de tipo financiero y comprobaciones de resultados |
| Autoservicio del alumno | Avatar; calendario; configuración de no molestar; grado de recursos de un módulo | Operaciones de solo alumno que actúan sobre el alumno que ha iniciado sesión |

### Terminología importante

- **Usuario**: un usuario de cuenta de ALM, identificado por un ID de usuario de cadena. Una persona o un correo electrónico pueden estar asociados a varias cuentas. Un registro de usuario de ALM no es una API de eliminación de identidad de Adobe.
- **Interna / Externa**: poblaciones de usuarios; no funciones de OAuth. La operación de creación de usuario acepta solo INTERNAL, aunque la interfaz de usuario admita otros flujos de trabajo de incorporación de usuarios externos.
- **Alumno/administrador**: funciones de API efectivas. Una persona con ambas funciones en la interfaz de usuario no hace que un token de contexto de alumno se comporte como un token de administrador.
- **Objeto de aprendizaje (LO)**: curso, aprendizaje, programa, certificación o ayuda de trabajo. Los programas de aprendizaje (también denominados rutas de aprendizaje) mantienen el término API learning Program.
- **Instancia LO**: una instancia/programación concreta de un objeto de aprendizaje. Un ID de instancia pública no es un ID de inscripción de usuario.
- **Inscripción**: la inscripción de un usuario específico en una instancia. Se deben conservar los identificadores de retorno; no los derivan dividiendo otros identificadores en el código de la aplicación.
- **Inscripción principal y adicional**: cuando un curso permite la inscripción múltiple, un alumno tiene una inscripción principal en el curso y puede tener inscripciones adicionales en otras instancias del mismo curso. Cada uno tiene su propio ID de inscripción. La lista de inscripción predeterminada devuelve sólo las inscripciones principales. Consulte Extremo 10.
- **Distintivo de usuario / aptitud de usuario / interés en aptitudes**: un registro de asignación, un registro de aptitud/progreso del alumno y un interés del alumno, respectivamente. Ninguno es intercambiable con su insignia o definición de aptitud subyacente.

## Referencia rápida y matriz de funciones

Todas las rutas son relativas al host regional seguido de **/primeapi/v2**. En los trazados y nombres de parámetros se distingue entre mayúsculas y minúsculas. &quot;No admitido&quot; significa que no se encuentra en la referencia de la API Swagger de esa función, no es que agregar más parámetros de consulta lo autorice.

| # | Operación | Contexto del alumno | Contexto de administrador | Restricción principal |
| --- | --- | --- | --- | --- |
| 1 | `GET /user` | alumno:read | administrador:read | Llamador autenticado |
| 2 | `GET /userGroups/{userGroupId}/users` | No admitido | administrador:read | Lectura del abono de grupo de administradores |
| 3 | `GET /users` | alumno:read | administrador:read | Visibilidad del alumno y reglas de interacción |
| 4 | `POST /users` | No admitido | administrador:write | Solo creación ACTIVA interna |
| 5 | `GET /users/{email}/accounts` | Sin ámbito específico de función | Sin ámbito específico de función | Declaración especial de descubrimiento de cuentas (consulte el punto 5) |
| 6 | `DELETE /users/{id}` | No admitido | administrador:write | 204 en API; no es una operación de purga permanente |
| 7 | `GET /users/{id}` | alumno:read | administrador:read | Objetivo explícito; visibilidad y restricciones de campo de igual a igual |
| 8 | `PATCH /users/{id}` | alumno:write | administrador:write | Subconjunto autoeditable/editable del alumno; el administrador difiere |
| 9 | `GET /users/{id}/enrollments` | No admitido | administrador:read | Solo para administradores; curso de tipo de objeto de aprendizaje predeterminado |
| 10 | `POST /users/{id}/enrollments` | No admitido | administrador:write | Asignación de administrador; parámetros de consulta, sin cuerpo JSON |
| 11 | `DELETE /users/{id}/enrollments/{enrollmentId}` | No admitido | administrador:write | Solo para administradores; desinscripción de jobAid rechazada |
| 12 | `GET /users/{id}/enrollments/{enrollmentId}` | No admitido | administrador:read | La inscripción debe pertenecer al usuario de la ruta |
| 13 | `PATCH /users/{id}/enrollments/{enrollmentId}` | No admitido | administrador:write | Sólo LastAccessDate del curso |
| 14 | `POST /users/{id}/userRedeemGamificationPoints` | No admitido | administrador:write | Escritura de canje de punto de administración |
| 15 | `GET /users/{userId}/learningObjects/{loId}/userBadges` | No admitido | administrador:read | Solo para administradores; paginación del cursor |
| 16 | `POST /users/{userId}/moduleResetPost` | alumno:write, alumno:read | administrador:read, administrador:write | Cambia el progreso del alumno; controles específicos de función |
| 17 | `GET /users/{userId}/skillInterests` | alumno:read | administrador:read | Filtro de tipo de interés requerido |
| 18 | `GET /users/{userId}/userBadges` | alumno:read | administrador:read | Desplazamiento del alumno; cursor de administrador |
| 19 | `GET /users/{userId}/userBadges/{id}` | alumno:read | administrador:read | El propio alumno; comprobaciones de titularidad de adjudicación |
| 20 | `GET /users/{userId}/userGroups` | alumno:read | administrador:read | El propio alumno; filtro de anuncios solo para alumno |
| 21 | `POST /users/{userId}/userModuleGrade` | No admitido | administrador:write | Grado del módulo; no es una actualización parcial |
| 22 | `GET /users/{userId}/userNotifications` | alumno:read | administrador:read | Incluso solo para administradores |
| 23 | `GET /users/{userId}/userSkills` | alumno:read | administrador:read | El propio alumno; comprobaciones de propiedad explícitas de ID |
| 24 | `GET /users/{userId}/userSkills/{id}` | alumno:read | administrador:read | El propio alumno; propiedad de ID de aptitud de usuario |
| 25 | `POST /users/externalGamificationPoint` | No admitido | administrador:write | Escritura de evento de punto externo del administrador |
| 26 | `POST /avatar` | alumno:write | No admitido | El propio alumno; la imagen se proporciona mediante una URL |
| 27 | `DELETE /avatar` | alumno:write | No admitido | El propio alumno; elimina el avatar |
| 28 | `GET /users/{id}/calendar` | alumno:read | No admitido | Calendario del alumno; elija una ventana de mes, trimestre o año |
| 29 | `GET /users/userNotifications/{id}` | alumno:read | No admitido | Una notificación; no hay ningún ID de usuario en la ruta |
| 30 | `PATCH /users/{userId}/userNotifications/{id}` | alumno:write | No admitido | El propio alumno; estado de lectura y acción |
| 31 | `PUT /users/{userId}/userNotificationsMarkRead` | alumno:write | No admitido | El propio alumno; Cuerpo de matriz JSON |
| 32 | `GET /userSettings` | alumno:read | No admitido | Configuración de no molestar del llamador |
| 33 | `PATCH /userSettings` | alumno:write | No admitido | Actualización parcial de la configuración del llamador |
| 34 | `GET /loResourceGrades/{id}` | alumno:read | No admitido | El grado debe pertenecer al llamador |

### Reglas de autorización no obvias

- Las cinco operaciones /users/{id}/enrollments son **solo para administración**. Existen puntos finales de inscripción de alumnos independientes en otro lugar; no están disponibles sustituyendo el ID de un alumno en estas rutas.
- GET /user siempre resuelve el llamador autenticado. GET /users/{id} es un sujeto de lectura de perfil de destino explícito sujeto a visibilidad, no necesariamente una operación de solo uso.
- El PATCH de perfil de un alumno es de solo lectura, con un subconjunto editable restringido. Admin PATCH no es un superconjunto: las dos funciones pueden cambiar campos diferentes (consulte el Extremo 8).
- GET /users/{userId}/userNotifications es **solo para uno mismo incluso para un token de administrador** en la API. El administrador listado :read no significa &quot;leer la bandeja de entrada de cada usuario&quot;.
- Los intereses de aptitudes, aptitudes de usuarios, insignias de usuarios y grupos de usuarios restringen las llamadas de alumnos a sí mismos. Las lecturas de administrador están sujetas a las comprobaciones específicas de la cuenta y la operación.
- `moduleResetPost` cambia el progreso aunque la referencia de la API Swagger enumera permisos de lectura y escritura. Utilícelo solo en un flujo de trabajo de alumno o de asistencia aprobado. Pida al administrador de integración que confirme los permisos de la aplicación; no considere la acción como de solo lectura debido a una etiqueta de permiso.
- La detección de cuentas de correo electrónico se describe en la referencia de la API como que no requiere una comprobación de autenticación y no declara ningún ámbito específico de la función. Confirme los requisitos de puerta de enlace o red antes de exponerlos y consulte el terminal 5 para ver las precauciones de privacidad aplicables.
- Los extremos 26 a 34 (avatar, calendario, detalle de notificación, actualizar y marcar como leído, configuración y grado de recurso) son **solo para alumno**. Están ausentes de la referencia de la API de administración, por lo que un token de administrador no puede llamarlos, ni siquiera con el ID del alumno.

## Dependencias de configuración de integración, autor y administrador

### Configuración de identidad y administración de usuarios

1. Registre la aplicación de integración/OAuth solo con los permisos necesarios. Mantenga las credenciales administrativas en un servidor de confianza.
2. Confirme la cuenta regional de ALM, la población de usuarios, los requisitos de licencia/registro y el sistema previsto responsable de los datos de cada campo.
3. En la IU de administración, inspeccione **Usuarios > Internos / Externos**, campos activos/personalizados, valores permitidos, reglas de identificador único, asignaciones de administrador y directivas de cuenta aplicables.
4. Si una integración de HR, directorio, CSV, SSO o conector gestiona los detalles del usuario, decida qué sistema posee cada valor. Actualice el sistema responsable o coordine los cambios para que la siguiente sincronización no reemplace los valores de perfil deseados.
5. Para usuarios externos, configure el flujo de trabajo de **perfil de registro externo** compatible: habilitación, límites de licencias, caducidad, dominios permitidos y verificación por correo electrónico según corresponda. El POST/usuarios no es un extremo de registro de usuario externo.
6. Configure grupos de usuarios/reglas de audiencia y perfiles de inscripción externos antes de asumir que un alumno puede descubrir a otro o que un usuario aparece en el catálogo/tabla de posiciones deseado.
7. Prueba con tokens de alumno/administrador efectivos reales por separado. La visibilidad de la IU de administración no es una prueba adecuada de visibilidad del alumno.

### Mapa de dependencias de configuración a API

| Propietario / configuración | Impacto de API | Regla de integración |
| --- | --- | --- |
| Administrador: campos activos/metadatos personalizados | Campos de perfil de escritura, valores permitidos, agrupación, posibles errores de unicidad/validación | Utilizar nombres de campo exactos y valores admitidos por la cuenta; no inventar listas de campos de una cuenta |
| Sistema de identidades administrador/ascendente: correo electrónico e ID exclusivo | Colisiones de identidad, vinculación de inicio de sesión, sincronización futura | Tratar los cambios como operaciones de identidad, no como ediciones de solo visualización |
| Administrador: tipo de usuario / perfil de registro externo | Descubrimiento de usuarios y límites de visibilidad entre iguales de alumnos | No se supone que los alumnos internos y externos comparten un directorio global |
| Administrador: administrador y funciones | Jerarquía organizativa y permisos | Un campo de respuesta no es una prueba de que cada llamador pueda cambiarlo |
| Administrador: habilitación de interacción / ámbito / confidencialidad | Lista de usuarios y comportamiento de la tabla de clasificación; presentación de puntos | Los resultados de alumnos vacíos o restringidos pueden ser intencionales; respetar a los usuarios confidenciales y la competencia con alcance |
| Administrador: Configuración de Aprendizaje social y visibilidad del alumno | Puede afectar a la detección de otros usuarios en la lógica de visibilidad | No utilice la lista de alumnos como exportación administrativa sin restricciones |
| Administrador: grupos / reglas de agrupamiento dinámico | Listas de miembros de grupo y pertenencia a grupos de usuarios | La actualización de campos puede afectar a grupos después del procesamiento; la pertenencia no implica automáticamente una inscripción directa en cursos |
| Autor: Publicación de objetos de aprendizaje, módulos, etiquetas de aptitudes, insignias | Lo que se puede asignar, restablecer, clasificar o ganar en última instancia | Lea primero la configuración; una insignia o aptitud adjunta no es una credencial ganada |
| Administrador/autor: instancias, puestos, fechas límite, tipo de inscripción | Requisitos de inscripción/cancelación de inscripción y selección de instancias | La visibilidad o un ID de objeto de aprendizaje por sí solo no es suficiente para identificar la inscripción prevista |
| Administrador/autor: configuración de inscripción múltiple/switch de instancia | Múltiples instancias de cursos y atribución de calificaciones | Seleccione explícitamente la instancia correcta; allowMultiEnrollment no es una política de renuncia universal a la cuenta |
| Administrador/autor: reinicio del módulo / varios intentos | Controles de restablecimiento del alumno y flujos de trabajo de intentos permitidos | Usar semántica de reproducción/restablecimiento admitida; no inventar marcas de tiempo de intentos ni omitir reglas de bloqueo/directiva |
| Administrador: flujo de trabajo de interacción/recompensa externa | Premios de puntos y comprobaciones de resultados de canje | Mantener su propio diario de eventos/canje; estas cargas no establecen ninguna clave de prevención de duplicados |
| Administrador: aptitudes internas/adaptadas al sector | Tipos de interés de aptitudes y definiciones disponibles | Los intereses alineados con el sector requieren la función o configuración aplicable |
| Administrador: canales de notificación y localización | Qué notificaciones existen y su idioma procesado | El anuncio no envía notificaciones ni las marca como leídas |
| Administrador: política de eliminación/retención de usuarios | Ciclo de vida y efectos descendentes | DELETE /users/{id} es una eliminación suave y no prueba de una purga o eliminación irreversible de todos los sistemas de Adobe; la purga es un paso de administrador independiente |

### Requisitos previos de inscripción y contenido

Antes de que una inscripción escriba, lea el objeto de aprendizaje deseado y sus instancias a través de las API de contenido documentadas por separado. Utilice los ID devueltos para la cuenta de destino y compruebe el tipo de objeto de aprendizaje, el ciclo de vida de la publicación, el estado de la instancia, las fechas y la política de inscripción pertinente. Para los informes, incluya el recurso de instancia/objeto de aprendizaje relacionado adecuado en lugar de deducirlo de un ID de inscripción.

Antes de publicar notas o restablecer el progreso, confirme el alumno, la inscripción, la instancia del curso y el ID de módulo/recurso actual. Pida al autor que confirme la versión del módulo y los requisitos de finalización. Compruebe el resultado después, ya que estos cambios pueden afectar al progreso del aprendizaje y a los logros relacionados.

### Límites de IU y API

La IU de administración puede admitir importaciones en bloque, registro externo, administración de funciones, purga, generación de informes y configuración de notificaciones más allá de este conjunto de operaciones de 34 bits. La interfaz de usuario del autor administra el contenido/las instancias y la configuración de finalización. Estas API de usuario no reemplazan todas las acciones de la interfaz de usuario y no establecen puntos finales de escritura no documentados para aptitudes, insignias, notificaciones o creación de cuentas.

## Autenticación, regiones, privacidad y seguridad de escritura

La mayoría de las operaciones usan tokens de portador de OAuth con el alumno :read, el alumno :write, el administrador :read o el administrador :write, como se muestra por extremo. La detección de cuentas de correo electrónico tiene una declaración distinta: la referencia de API indica que no requiere una comprobación de autenticación. Consulte su sección de puntos finales. El selector de funciones de referencia cambia la referencia de API mostrada, no los privilegios de un token existente.

### Prueba en la referencia de la API Swagger

Abra la referencia correspondiente a la región que alberga su cuenta de Adobe Learning Manager. Utilice el mismo host regional para las solicitudes de autorización y de API. Si no sabe con seguridad qué región utilizar, pida al administrador que confirme la región de inicio de sesión de su cuenta.

| Región Cuenta | Referencia de API Swagger | Host de API |
| --- | --- | --- |
| US | [Abrir la referencia de la API Swagger de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir la referencia de la API Swagger de la UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir la referencia de API Swagger de APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Abrir la referencia de la API de France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. En **Seleccionar rol**, elija **Alumno** o **Administrador** como se especifica para el extremo. Seleccione **Autorizar** e inicie sesión en la cuenta correspondiente. Al seleccionar un rol en la referencia de API, se cambian los puntos finales mostrados; no concede a la aplicación permisos adicionales.
2. Expanda **usuario** y abra el extremo que desea probar. Introduzca la ruta de acceso y los valores de consulta necesarios. Para los puntos finales que aceptan un cuerpo JSON, pegue el cuerpo del ejemplo en el campo cuerpo de la solicitud después de reemplazar los valores de ejemplo con los detalles de la cuenta de prueba.
3. Seleccione **Probar!** para enviar la solicitud. Puede probar los puntos finales disponibles para su función y cuenta. Compruebe **URL de solicitud**, el valor **Curl** generado y el estado y el cuerpo de la respuesta en la misma página. Confirme que la URL de solicitud utiliza el host regional de su cuenta.
4. Elimine cualquier token de acceso y datos personales de la URL de solicitud, el valor de Curl o la respuesta antes de compartirlos.

**Importante:** Use una cuenta de prueba y registros de prueba para solicitudes que cambien datos. **Pruébelo** envía una solicitud real y puede cambiar perfiles, inscripciones, calificaciones, progreso o puntos.

### Encabezados

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para las escrituras de JSON-body, utilice también:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

POST no siempre significa un cuerpo JSON. La creación de inscripciones administrativas y el restablecimiento de módulos utilizan parámetros de consulta; sus ejemplos no deben reescribirse en un cuerpo JSON indocumentado.

### Privacidad y privilegios mínimos

- Utilice las API de alumno para alumnos registrados que han iniciado sesión. Mantenga el acceso de cada alumno individual; no utilice un token de alumno compartido para proporcionar una fuente de datos anónima.
- Aplica la autorización en tu propio motor. No exponga un terminal que acepte ID de usuario arbitrarios y los reenvíe bajo un potente token de administrador.
- Las direcciones de correo electrónico, los perfiles, los campos personalizados, el historial de inscripción, las notificaciones, los registros de aptitudes, las aserciones y el abono de grupo pueden ser personales u organizativamente confidenciales. Devuelve los datos aprobados y minimiza el registro/almacenamiento en caché.
- La búsqueda de cuentas puede revelar asociaciones de cuentas. No lo convierta en enumeración de correo electrónico; proteja el flujo de descubrimiento circundante y limite su velocidad.
- No publique tokens de portador, secretos de cliente, objetos de usuario incluidos enteros, direcciones URL firmadas, contenido de notificación ni diagnósticos de depuración del servidor. Censurar ejemplos y registros.
- El uso compartido de credenciales públicas necesita un consentimiento independiente, referencias de uso compartido con ámbito, caducidad/revocación y verificación compatible con el emisor. include=badge no obtiene el nombre del alumno; include=learner no autoriza la divulgación pública de todos los campos devueltos.

### Tratamiento seguro de los cambios

Mantenga una referencia de operación y el destino previsto en la aplicación antes de enviar un cambio. Estas solicitudes no proporcionan una clave de prevención de duplicados documentada. Después de agotar el tiempo de espera, compruebe si la acción ya se ha completado antes de volver a enviarla. Esto es especialmente importante para crear usuarios, cambiar las calificaciones o los intentos, y para conceder o canjear puntos. Corregir errores de validación identificables antes de enviar otra solicitud. Un HTTP 400 genérico no identifica por sí mismo la causa; si el resultado de escritura no es seguro, compruebe primero el resultado.

Utilice una cuenta de prueba y una confirmación de operador deliberada para los flujos de trabajo destructivos. Un DELETE sin un cuerpo de respuesta puede ser un éxito, no un error de análisis JSON. No confunda cada respuesta HTTP 200 con un recurso JSON y no utilice reintentos de GET como plantilla de directiva para todas las llamadas de POST, PATCH o DELETE.

## Convenciones, familias de cargas útiles, paginación y límites

### Identificadores y sobres de recursos

Utilice los ID de cadena exactamente como se devuelven. Un ID de usuario, ID de grupo, ID de cuenta, ID de inscripción, ID de módulo/recurso e ID de insignia/aptitud de usuario identifican diferentes recursos. Utilizar un generador de direcciones URL para codificar los valores de ruta/consulta; para la búsqueda de correo electrónico, codifique el segmento de ruta de correo electrónico, incluyendo caracteres especiales como + (codificado como %2B), en lugar de concatenar una dirección URL sin escape.

El descubrimiento de objetos de aprendizaje utiliza ID públicos con prefijo, como course:77341 y learningProgram:9102. Las instancias e inscripciones tienen sus propios formularios de ID públicos. **Las cargas de nivel de módulo usan las relaciones separadas course / module / courseInstance que se muestran en su ejemplo**; no sustituya mecánicamente un identificador learningObject o loResource en esas relaciones.

Estructura típica de respuesta de recursos:

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {"name": "Jordan Lee", "email": "jordan.lee@example.com"},
    "relationships": {
      "manager": {"data": {"id": "48001", "type": "user"}}
    }
  }
}
```

Este ejemplo abreviado de perfil administrativo/propio no garantiza que un alumno del mismo nivel pueda leer el correo electrónico/responsable. Las listas normalmente devuelven datos como una matriz. Incluir solicitudes de devolución de recursos relacionados en incluido cuando esté disponible; unirse por (tipo, id), no sólo posición de matriz o id. Controlar datos relacionados ausentes, nulos, vacíos, censurados y parcialmente no disponibles.

### Los organismos de solicitud no son uniformes

| Operación | Formato de solicitud | Regla importante |
| --- | --- | --- |
| POST/usuarios | Datos/tipo/atributos de JSON:API-style | type=user; no data.id; email, name, userType=INTERNAL requeridos |
| PATCH /users/{id} | Datos/ID/tipo/atributos de JSON:API-style y relaciones compatibles | data.id debe ser igual al ID de ruta; el alumno no puede mutar todos los campos de usuario legibles |
| POST /users/{id}/enrollments | Parámetros de consulta | loId y loInstanceId necesarios; incluir allowMultiEnrollment deliberadamente; no se ha publicado ningún cuerpo JSON |
| Inscripción de PATCH | JSON:API-style datos/id/tipo/atributos | Sólo LastAccessDate del curso; no progreso arbitrario/puntuación/PATCH de estado |
| Puntos canjeados por el POST | JSON plano | pointsToBeReamed; sin contenedor de datos |
| módulo del POSTResetPost | Parámetros de consulta | Identificadores de cursos/recursos; controles de intento de alumno; no es un cuerpo JSON |
| POST userModuleGrade | JSON:API-style datos/tipo/atributos/relaciones | alumno, módulo, curso obligatorio; La API no requiere courseInstance, pero envíe la instancia deseada para la gradación específica de la instancia |
| POST externalGamificationPoint | JSON plano | userId, eventTime, points, source; sin contenedor de datos |
| POST/avatar | JSON plano | Atributo único `imageUrl`; sin contenedor de datos |
| PATCH /users/{userId}/userNotifications/{id} | JSON:API-style datos/id/tipo/atributos | Se requiere `attributes.read` |
| PUT /users/{userId}/userNotificationsMarkRead | Conjunto JSON de ID de notificación | tipo de contenido `application/json`; sin contenedor de datos |
| PATCH /userSettings | JSON:API-style datos/id/tipo/atributos | `data.id` es `<userId>_setting`; solo cambian los valores DND que envía |
| Operaciones de GET / DELETE aquí | No hay cuerpo de solicitud JSON publicado | No invente un cuerpo para reemplazar los parámetros de ruta/consulta |

Las claves o atributos de carga desconocidos se pueden ignorar en partes de la API en lugar de rechazarse de forma fiable. El valor nulo de JSON también se puede tratar de forma diferente a &quot;borrar este campo&quot;. No inferir semántica de actualización/eliminación de una respuesta 200; utilice campos específicos del punto final y lea los valores deseados.

### La paginación es específica de funciones y extremos

| Lista | Referencia de API de alumno | Referencia de API de administración | Notas |
| --- | --- | --- | --- |
| /users | Desplazamiento (usar desplazamiento; el cursor devuelto no se utiliza para los alumnos) | Cursor para `sort=id` o `sort=-id` sin `ids`; desplazamiento de otro modo | Preferir continuación devuelta; offset está limitado por un techo (500 por defecto; puede diferir por cuenta), y las ordenaciones de nombres se rechazan de forma predeterminada |
| /userGroups/{userGroupId}/users | No admitido | Desplazamiento | Utiliza paginación de desplazamiento, no paginación del cursor |
| /users/{id}/enrollments | No admitido | Cursor | Filter.loTypes=course predeterminado, no todos los tipos de objetos de aprendizaje |
| /users/{userId}/learningObjects/{loId}/userBadges | No admitido | Cursor | La referencia de API de rol no publica el desplazamiento aquí |
| /users/{userId}/skillInterests | Desplazamiento | Desplazamiento | Filtro de tipo requerido; default sort=dateCreated |
| /users/{userId}/userBadges | **Desplazamiento** | **Cursor** | No copie el esquema de continuación de una función en la otra |
| /users/{userId}/userGroups | Desplazamiento | Desplazamiento | El filtro de solo anuncio del alumno no es un parámetro de administrador |
| /users/{userId}/userNotifications | Cursor | Cursor, solo yo | El cursor es una posición de número entero; tratar los valores devueltos como continuación, no como fuente de cambio |
| /users/{id}/calendar | No paginado | No admitido | Elija un mes, un trimestre, un año con mes o el mes actual en lugar de paginar |
| /users/{userId}/userSkills | Desplazamiento | Desplazamiento | Default sort=dateAchived; ids tiene comprobaciones de propiedad |
| Búsqueda de cuenta de correo electrónico | Ningún parámetro de página publicado | Ningún parámetro de página publicado | No invente una interfaz de paginación/exportación |

Inicie una nueva secuencia de solicitudes para los análisis programados. Devolver cursores devueltos solo dentro del mismo contexto de solicitud: región/cuenta, rol/usuario, filtros, includes y ordenación. Un cursor no es una posición guardada para una sincronización posterior, una instantánea estable, una fuente de exactamente una vez o una secuencia de eliminación. Quitar registros duplicados y comparar resultados por tipo de recurso e id. No mezcle esquemas de desplazamiento/cursor ni ID de análisis para crear un cursor.

Para las exploraciones de desplazamiento, prefiera los siguientes vínculos de servicio donde se proporcionan; de lo contrario, avanza según el tamaño de página solicitado, usa protectores de terminación y vuelve a comprobar los resultados cuando la lista cambie. Una página filtrada corta o parcialmente cargada no establece universalmente la finalización; inspeccionar errores y continuación. Rechazar cursores o vínculos repetidos para evitar bucles infinitos.

### Límites de páginas, límites de lotes y unidades de tasa

- Las descripciones de las páginas publicadas suelen tener un valor predeterminado de 10 y un máximo de 10. Los ejemplos de esta guía utilizan 10 de forma portátil.
- Usar `page[limit]=10` como punto de partida estándar. Varios extremos de lista (`/users`, miembros de grupo, inscripciones, intereses de aptitudes, grupos de usuarios, aptitudes de usuarios y listas de insignias) también aceptan hasta 100 cuando no se utiliza `include`; cualquier solicitud con `include` está limitada a 10. Compruebe el punto final en la referencia de la API Swagger antes de utilizar una página más grande.
- Utilice un tamaño de página de 10 para las solicitudes de notificación. No copie una configuración de tamaño de página mayor de un extremo de lista diferente.
- Las aptitudes de usuario publican `restrictPageLimitIncludes`. Está reservada y no tiene efecto, así que déjala sin ajustar. Controle PAGE\_LIMIT\_OVER\_MAX y vuelva a 10.
- Los lotes de identificadores explícitos se limitan a 10 en la validación predeterminada compartida para estas operaciones, contados como valores separados por comas (un identificador repetido cuenta de nuevo). Las páginas no incluidas más grandes no aumentan el límite de ID. Los identificadores pueden omitir la paginación ordinaria o utilizar una ruta de búsqueda directa; no se supone que la semántica normal de página/ordenación/filtro siga siendo idéntica.
- Cada trazado de inclusión individual está limitado a 7 segmentos separados por puntos. El límite se aplica por trazado, no a la cadena de inclusión total separada por comas.
- Los miembros de usuario/grupo muestran una clasificación de id / -id predeterminada en la referencia de API; nombre / -nombre están obsoletos y se rechazan a menos que la ordenación de nombres heredados esté habilitada para la cuenta. No haga que un cliente dependa de una ordenación de nombres que no esté en los valores permitidos actuales.
- El desplazamiento `/users` tiene un techo: 500 de forma predeterminada y una cuenta puede tener un valor diferente. Un desplazamiento mayor devuelve `BAD_REQUEST` con el mensaje &quot;El valor de desplazamiento de página admitido es N&quot;, donde N es el techo que se aplica. Use la paginación del cursor (administrador, `sort=id`) para realizar análisis más profundos.

Cada sección de puntos finales enumera sus propias tasas anunciadas. **rpm** significa solicitudes por minuto y **rph** solicitudes por hora. Varias operaciones de GET de usuarios/inscripciones de administración anuncian 500 rpm, no 500 rpm. La ausencia de un número publicado no es uso ilimitado; pueden aplicarse límites de cuenta/aplicación/puerta de enlace compartida. Respetar reintento: después de suministrarlo, reduzca la concurrencia y utilice el retroceso limitado con vibración para los errores de limitación o transitorios adecuados.

### Incluir información relacionada

Usar nombres de relación en `include`. Por ejemplo, un usuario tiene `manager` y `account`; una inscripción tiene `learningObject` y `loInstance`; una insignia de usuario tiene `badge`, `learner` y `model`. Agregar incluye sólo cuando el extremo muestra el parámetro. Las lecturas de notificación no lo admiten, el calendario publica las relaciones `course`, `containerLO`, `instructors` y `room`, y la lista de grupos del usuario lo omite.

```text
/user?include=manager,account
/users/48213/enrollments?include=learningObject,loInstance
/users/48213/userBadges?include=badge,model
/users/48213/userSkills?include=skill,skillLevel
```

Cada ejemplo sigue requiriendo la función y el contexto de usuario adecuados. Solicitar un usuario a través de otro recurso no elimina las restricciones de privacidad/visibilidad de los campos. Los campos seleccionados, cuando son compatibles con el marco de trabajo compartido, no son un límite de autorización y no garantizan que desaparezcan todos los datos no especificados o obligatorios. Mantenga cada inclusión útil; los gráficos de relaciones de gran tamaño aumentan el coste y la superficie de error.

### Utilizar include para recuperar información relacionada

**Nota:** Los ejemplos usan identificadores de ejemplo y respuestas abreviadas. Reemplace ID por valores de su cuenta. Los campos disponibles y la información relacionada dependen de los permisos del autor de la llamada y de la configuración de la cuenta.

#### Teclas JSON para leer antes de añadir un include

| Pregunta | Respuesta de un solo recurso | Respuesta de lista |
| --- | --- | --- |
| ¿Dónde está el recurso principal? | **datos** | Cada entrada en **data\[]**; data\[0] es sólo un ejemplo, no el resultado completo |
| ¿Qué clase de recurso es este? | **data.type** | **datos\[índice].tipo** |
| ¿Dónde está su identificación? | **data.id** | **datos\[índice].id** |
| ¿Dónde están los valores de campo ordinarios? | **data.attributes** | **datos\[índice].atributos** |
| ¿Dónde está la vinculación de una relación? | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| ¿Dónde se incluyen plenamente los recursos relacionados? | Nivel superior **incluido\[]** | El mismo nivel superior **incluido\[]**, compartido por todos los registros principales |
| ¿Dónde está la sugerencia de modelo de ganancia de un premio de insignia? | **data.attributes.modelType** | **datos\[índice].attributes.modelType** |
| ¿Dónde está el identificador exacto del modelo de ganancias? | **data.relations.model.data** cuando se devuelve | **data\[index].relations.model.data** cuando se devuelve |

El modelo **no es una clave JSON universal.** Es una relación en userBadge. Un perfil de usuario utiliza relaciones como el administrador o la cuenta; una inscripción utiliza learningObject/loInstance; un objeto de aprendizaje utiliza aptitudes/instancias/subobjetos de aprendizaje. Los atributos modelIds/modelTypes/modelNames de notificación no son relaciones genéricas.model que se puede expandir mediante include=model.

Los datos de una relación pueden ser un objeto **{type,id}**, una matriz de dichos objetos o NULL/vacío. Un objeto de vinculación de tipo/ID no es el objeto relacionado completo. Sus atributos completos, cuando se devuelven, se encuentran al hacer coincidir **el tipo y el identificador** incluidos, no al utilizar included\[0].

#### Empieza con una llamada limpia y luego amplía deliberadamente

1. Llame al extremo admitido **sin include** y confirme el rol/cuenta, el tipo de datos principal, los atributos necesarios y cualquier vinculación de relación devuelta.
2. Si la relación deseada está ausente, no concluya inmediatamente que no existe ningún registro relacionado. Algunas respuestas predeterminadas o parciales omiten la vinculación. Inspect muestra el modelo de recursos en la referencia bajo la **misma función** y confirma que el extremo publica include.
3. Solicite un nombre de relación válido, por ejemplo include=model en un userBadge o include=manager en un usuario. No cambie los filtros, la ordenación, el tamaño de página y la función existentes. Usar **?include=...** cuando no hay parámetros de consulta; use **\&amp;include=...** cuando ya existe una cadena de consulta.
4. Lea el `relationships.<name>.data` del recurso principal. Resuelva cada vinculación en la matriz plana incluida mediante el par **(type,id)** y, a continuación, lea los atributos del recurso coincidente.
5. Inspect muestra las relaciones propias del recurso coincidente o su lista de campos. Extienda la ruta de acceso include original con un punto y el **nombre de relación siguiente**, no su tipo, id. o nombre de atributo.
6. Repite solo la información que realmente necesites. Incluir profundidad de trazado se limita a siete segmentos; una ruta válida sintácticamente sigue sin invalidar los permisos, los datos no disponibles, las restricciones de extremos o la configuración de funciones.

En los ejemplos se enumeran explícitamente las rutas principales junto a las más profundas para facilitar la lectura. No confíe en un supuesto pedido en incluido. Una respuesta compuesta más profunda permanece **plana en el nivel superior incluido**; ALM no tiene que anidar el objeto de aptitud completo dentro del objeto skillLevel completo.

#### Gramática del trazado: sólo nombres de relación

| Incluir valor | Interpretación |
| --- | --- |
| **insignia,modelo** | Dos relaciones del mismo nivel desde la insignia de usuario principal |
| **model.skill** | Seguir el modelo y, a continuación, la relación de aptitudes del nivel de aptitud incluido |
| **skills.skillLevel.skill** | Siga las aptitudes de objetos de aprendizaje, luego learningObjectSkill.skillLevel y, por último, skillLevel.skill |
| **manager.manager** | Siga a user.manager, luego al administrador de ese usuario, sujeto a visibilidad |
| **data.relations.model** | Incorrecto: Las claves de contenedor de respuesta JSON no son segmentos de ruta de inclusión |
| **model.attributes.name** | Incorrecto: name es un atributo para leer después de resolver el objeto relacionado |
| **included.model** | Incorrecto: incluido es un contenedor de respuesta, no una relación |
| **model.skillLevel** | No es una forma de seleccionar el tipo del modelo; utilizar el tipo de recurso devuelto real y su lista de relaciones |

Coma significa &quot;también incluir esta ruta separada&quot;. Punto significa &quot;continuar a lo largo de esta cadena de relaciones&quot;. Una cadena **modelType** es una sugerencia sobre la forma de recurso de modelo; no es en sí mismo una relación o un segmento de inclusión.

#### Añadir includes sin cambiar la solicitud

Mantenga los filtros originales, la ordenación y el tamaño de página al agregar `include`. Comience en la primera página cuando cambie las rutas de inclusión y mantenga las mismas rutas mientras lee las páginas restantes.

#### Los datos que faltan y los no compatibles incluyen

- No se incluye clave en una respuesta limpia es normal. Ninguna vinculación de una respuesta limpia no es una garantía universal de &quot;ninguna relación&quot;.
- Si una relación es explícitamente nula o está vacía, puede que no haya ningún registro asociado en este contexto. Si hay un vínculo válido pero falta el objeto completo, manipularlo como no resuelto en lugar de fingir que existen sus atributos.
- Un modelo con relaciones no prueba por sí mismo **este extremo/rol** admite include. Compruebe primero la tabla de parámetros de punto final.
- No cree puntos finales de seguimiento pluralizando el tipo o dividiendo los identificadores. Utilice únicamente API detalladas documentadas por separado para la familia de recursos devuelta y la función permitida, o un vínculo relacionado compatible. Antes de enviar un token de portador a una dirección URL devuelta, aplique la política de origen y autorización aprobada.
- Los nombres de relación no válidos pueden producir MODEL\_PATH\_DOESNT\_EXIST; las rutas de acceso demasiado profundas pueden producir TOO\_LONG\_MODEL\_PATH. Otras restricciones de extremo pueden fallar como BAD\_REQUEST. Campos de error reales de Inspect en lugar de suponer que cada respuesta tiene una propiedad de error simple.
- Una inclusión reduce una página más grande permitida al límite normal de 10 registros. Comience con page\[limit]=10 y mantenga la paginación normal; incluir una colección relacionada no es una prueba de que cada registro relacionado se devuelve sin sus propios límites.
- Un error al cargar un recurso incluido no siempre produce una respuesta de error; `included` puede ser parcial. Compare todas las vinculaciones de `data` con `included` antes de confiar en el resultado.
- Se trata de tutoriales con forma de lectura, que no son pruebas de un aprendizaje completado, una credencial ganada, la idoneidad actual o el permiso para exponer los datos públicamente.

#### Incluir soporte para las 34 operaciones de usuario

Los números coinciden con la referencia del punto final. &quot;No publicado&quot; significa que **no se basa en la inclusión para esta operación**, no que todos los servidores devuelvan necesariamente el mismo rechazo para un parámetro de consulta desconocido. Una respuesta de creación/PATCH que contenga relaciones no agrega un parámetro include no documentado a esa escritura.

| # | Operación | Incluir publicaciones para | Primera expansión o ampliación más profunda o alternativa admitida | Vinculación/clave JSON para inspeccionar |
| --- | --- | --- | --- | --- |
| 1 | GET/usuario | Alumno/administrador | administrador, cuenta; then manager.manager donde se permita | data.relations.manager.data |
| 2 | GET /userGroups/{userGroupId}/users | Administrador | gerente; entonces manager.manager | data\[].relations.manager.data |
| 3 | GET/usuarios | Alumno/administrador | administrador, cuenta; then manager.manager donde se permita | data\[].relations.manager.data |
| 4 | POST/usuarios | No publicado | No incluir; seguir un GET autorizado /users/{id} después de crearlo | Los datos de creación no son una solicitud de inclusión |
| 5 | GET /users/{email}/accounts | No publicado | No incluir en la búsqueda de cuenta | data\[].attributes; no inferir una relación de modelo genérica |
| 6 | DELETE /users/{id} | No publicado | No incluir; el éxito vacío puede ser normal | Sin expansión de recursos relacionados en el DELETE |
| 7 | GET /users/{id} | Alumno/administrador | administrador, cuenta; then manager.manager donde se permita | data.relations.manager.data |
| 8 | PATCH /users/{id} | No publicado | No incluir; volver a leer con GET compatibles /users/{id} | Los campos de carga grabable son independientes de read includes |
| 9 | GET /users/{id}/enrollments | Administrador | learningObject; a continuación, learningObject.skills.skillLevel.skill | data\[].relations.learningObject.data |
| 10 | POST /users/{id}/enrollments | No publicado | No incluir; usar el ID de inscripción devuelto en su GET admitida | Mantener sin cambios los parámetros de consulta de inscripción necesarios |
| 11 | DELETE /users/{id}/enrollments/{enrollmentId} | No publicado | No incluir al cancelar la inscripción | No se requiere respuesta de recursos relacionados |
| 12 | GET /users/{id}/enrollments/{enrollmentId} | Administrador | learningObject, loInstance; entonces loInstance.badge | data.relations.loInstance.data |
| 13 | PATCH /users/{id}/enrollments/{enrollmentId} | No publicado | No incluir; usar la GET de inscripción admitida para la expansión | La escritura lastAccessDate del curso no es una consulta de relación |
| 14 | POST /users/{id}/userRedeemGamificationPoints | No publicado | No incluir; mantener la carga útil de los puntos planos | No se requiere ningún cuerpo de recurso JSON:API si se realiza correctamente |
| 15 | GET /users/{userId}/learningObjects/{loId}/userBadges | Administrador | insignia, alumno, modelo; entonces model.skills.skillLevel.skill para un modelo LO | data\[].relations.model.data |
| 16 | POST /users/{userId}/moduleResetPost | No publicado | No incluir al reiniciar; utilizar lecturas de progreso/detalle autorizadas por separado | La respuesta de restablecimiento es un cuerpo de servicio sin procesar, posiblemente JSON o vacío, no un gráfico incluido |
| 17 | GET /users/{userId}/skillInterests | Alumno/administrador | userSkills; a continuación, userSkills.skillLevel.skill | data\[].relations.userSkills.data\[]; mantener el filtro de tipo de interés requerido |
| 18 | GET /users/{userId}/userBadges | El alumno/administrador | insignia, alumno, modelo; elija model.skill o model.skills por tipo de modelo real | data\[].relations.model.data |
| 19 | GET /users/{userId}/userBadges/{id} | El alumno/administrador | insignia, alumno, modelo; elegir su forma de recurso real antes de extender | data.relations.model.data |
| 20 | GET /users/{userId}/userGroups | No publicado | No incluir en esta operación de suscripción; se omite un valor de inclusión | data\[].attributes; no es una lista de usuarios para expandir con include=users |
| 21 | POST /users/{userId}/userModuleGrade | No publicado | No incluir; las relaciones de grado son entrada/eco, no controles de expansión | Verificar el resultado mediante lecturas de grado/inscripción autorizadas admitidas |
| 22 | GET /users/{userId}/userNotifications | No publicado | No incluir; modelIds/modelTypes/modelNames are attributes | data\[].attributes.modelIds / modelTypes / modelNames |
| 23 | GET /users/{userId}/userSkills | El alumno/administrador | skill, skillLevel; a continuación, skillLevel.skill; o learnerBadge.badge | data\[].relations.skillLevel.data |
| 24 | GET /users/{userId}/userSkills/{id} | El alumno/administrador | skill, skillLevel; a continuación, skillLevel.skill; o learnerBadge.badge | data.relations.skillLevel.data |
| 25 | POST /users/externalGamificationPoint | No publicado | No incluir; mantener evento plano JSON | No se ha prometido ningún recurso o ID de transacción devuelto |
| 26 | POST/avatar | No publicado | No incluir; la respuesta es el recurso de usuario | data.attributes.avatarUrl |
| 27 | DELETE/avatar | No publicado | No incluir; la respuesta es el recurso de usuario | data.attributes.avatarUrl |
| 28 | GET /users/{id}/calendar | Administración | curso, contenedorLO, instructores, sala | data\[].relations.course.data |
| 29 | GET /users/userNotifications/{id} | No publicado | No incluir; modelIds/modelTypes/modelNames are attributes | data.attributes.modelIds / modelTypes / modelNames |
| 30 | PATCH /users/{userId}/userNotifications/{id} | No publicado | No incluir; volver a leer con el Extremo 29 | La escritura no tiene respuesta relacionada con el recurso |
| 31 | PUT /users/{userId}/userNotificationsMarkRead | No publicado | No incluir; volver a leer con la lista de notificaciones | La escritura no tiene respuesta relacionada con el recurso |
| 32 | GET /userSettings | No publicado | No incluir | data.attributes.dndSetting |
| 33 | PATCH /userSettings | No publicado | No incluir; volver a leer con el terminal 32 | data.attributes.dndSetting |
| 34 | GET /loResourceGrades/{id} | No publicado | No incluir; siga la vinculación loResource con los detalles del objeto de aprendizaje | data.relations.loResource.data |

Se siguen aplicando todas las restricciones de visibilidad de alumno/igual y de cuenta de administrador. El gráfico de lista de campos muestra cómo se construye un trazado; no garantiza que la cadena de gerentes privados de otra persona o los datos de usuario estén disponibles. Para skillInterests, conserve **filter.skillInterestTypes=ADMIN\_DEFINED** o el otro tipo obligatorio admitido, y para las listas, la paginación correcta del rol.

#### Ejemplo de usuario A: leer un perfil limpio

Los siguientes ejemplos de la cadena de administradores usan un **contexto de administrador autorizado:read** para el usuario de destino. Un alumno puede utilizar /user para sí mismo y solicitar una relación de responsable permitida, pero se puede censurar el responsable del siguiente compañero. Una ruta válida de manager.manager no es una forma de evitar esa restricción.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    }
  }
}
```

Lea **data.type = user** y los atributos del perfil. Esta respuesta no tiene ninguna relación de modelo genérica y omite deliberadamente la vinculación del administrador. La lista de campos de usuario publica el administrador y los detalles de usuario de GET publican las inclusiones, así que solicite **include=manager** a continuación.

#### Ejemplo de usuario B: resolver el administrador directo

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "id": "48001",
          "type": "user"
        }
      }
    }
  },
  "included": [
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      }
    }
  ]
}
```

Lea **data.relations.manager.data**; a continuación, escriba type=user/id=48001 en included y lea **attributes.name**. No espere un objeto de usuario completo en data.attributes.manager o data.relations.manager.data.attributes.

#### Ejemplo de usuario C: solicitar al responsable del responsable

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,manager.manager
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "id": "48001",
          "type": "user"
        }
      }
    }
  },
  "included": [
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      },
      "relationships": {
        "manager": {
          "data": {
            "id": "47001",
            "type": "user"
          }
        }
      }
    },
    {
      "id": "47001",
      "type": "user",
      "attributes": {
        "name": "Morgan Rivera"
      }
    }
  ]
}
```

El primer segmento comienza en el perfil principal. El segundo administrador es una relación del usuario coincidente 48001, no un segundo campo de administrador en el usuario principal. Ambos recursos de administrador completos siguen siendo entradas independientes en incluido.

La vinculación nula/no disponible/censurada debe poder distinguirse de un usuario totalmente resuelto en la aplicación. No fabrique un nombre, suponga que no existe ningún administrador global ni revele los campos de igual a igual simplemente porque la misma lista de campos públicos los enumere.

#### Ejemplo de inscripción A: lista de inscripción administrativa limpia

Esta ruta de inscripción de usuarios es solo de administrador. Solicitar el ID del propio alumno no convierte la llamada en una llamada del alumno.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": [
    {
      "id": "course:77341_81401_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED"
      }
    }
  ]
}
```

El tipo de datos principal es **learningObjectInstanceEnrollment**, no learningObject. Su relación **learningObject** apunta a la definición de contenido. Comenzar por:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&include=learningObject
Authorization: Bearer <admin-read-token>
```

A continuación, resuelva data\[index].relations.learningObject.data por tipo/id y lea los atributos del objeto de aprendizaje coincidentes.localizedMetadata para un título de presentación. No utilice include=model: el modelo de inscripción tiene learningObject/loInstance, no una relación de modelo genérica.

#### Ejemplo de inscripción B: obtención de detalles de inscripción en aptitudes de cursos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&include=learningObject,learningObject.skills,learningObject.skills.skillLevel,learningObject.skills.skillLevel.skill
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": [
    {
      "id": "course:77341_81401_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED"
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
  ],
  "included": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "state": "Published",
        "localizedMetadata": [
          {
            "locale": "en_US",
            "name": "Spreadsheet Foundations"
          }
        ]
      },
      "relationships": {
        "skills": {
          "data": [
            {
              "id": "course:77341_410",
              "type": "learningObjectSkill"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_410",
      "type": "learningObjectSkill",
      "attributes": {
        "credits": 10
      },
      "relationships": {
        "skillLevel": {
          "data": {
            "id": "410_2",
            "type": "skillLevel"
          }
        }
      }
    },
    {
      "id": "410_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Advanced",
        "level": "2"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "410",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "410",
      "type": "skill",
      "attributes": {
        "name": "Spreadsheet Analysis"
      }
    }
  ]
}
```

Siga la secuencia exacta:

1. Inscripción principal **relations.learningObject.data** -> full learningObject en incluido.
2. Se incluyen los registros **relations.skills.data\[]** -> full learningObjectSkill de ese objeto de aprendizaje.
3. Cada etiqueta de aptitud tiene **relations.skillLevel.data** -> skillLevel.
4. **relations.skill.data** -> definición de aptitud de cada nivel; lea su attribute.name.

Este trazado tiene cuatro segmentos de relación. Ninguno de los segmentos es un atributo, un ID, datos, relaciones o incluidos. En cada paso, haga coincidir los `type` y `id` vinculados con el objeto correspondiente en `included`. El orden de los objetos puede variar.

Por ejemplo, para la configuración de instancias, otra rama es **include=loInstance,loInstance.badge** en una GET de inscripción administrativa admitida. Una insignia configurada no es una asignación ganada; la relación learnerBadge de la inscripción, donde esté disponible y se permita, señala en su lugar a un userBadge real.

#### Más llamadas limpias y adiciones deliberadas

```text
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10&include=skillLevel,skillLevel.skill

GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10&include=userSkills,userSkills.skillLevel,userSkills.skillLevel.skill
```

Estas líneas emparejadas ilustran el cambio de dirección URL, no una única solicitud HTTP combinada; utilice los encabezados de autorización del extremo y corrija el contexto de alumno-sí-mismo/administrador. Un interés no tiene por qué tener una aptitud de usuario ganada, por lo que la rama aptitudes de usuario puede estar vacía. Una &quot;userSkill&quot; no es la definición de aptitud; siga sus relaciones skill/skillLevel.

Para los registros userBadge, inspeccione **attributes.modelType** y **relations.model.data.type** antes de extenderlos. Utilice **model.skill** para un modelo skillLevel o **model.skills.skillLevel.skill** para un modelo learningObject. Se aplican las mismas reglas de resolución de vínculos que en los ejemplos de limpieza/modelo/profundidad de la guía de insignias.

#### Cuando la respuesta tiene modelIds, pero no un parámetro include

Las notificaciones publican **attributes.modelIds**, **modelTypes** y **modelNames** para las referencias de mensajes. Estas matrices no son una vinculación de relación JSON:API genérica y esta GET de notificación no publica include. No agregue include=model ni cree direcciones URL de seguimiento arbitrarias a partir de esos tipos. Utilice los datos de visualización permitidos ya devueltos o una API de detalles autorizados documentada por separado para la familia de recursos real cuando el flujo de trabajo admita uno.

La lista de grupos del usuario (extremo 20) omite `include` y la búsqueda de correo electrónico o cuenta no lo admite. Para una escritura, utilice su carga útil documentada y siga con una lectura admitida por separado si necesita más información relacionada. No agregue `include` a una solicitud de grado, puntos, restablecimiento, creación o eliminación a menos que el extremo muestre ese parámetro.

## Campo de recurso y referencia de relación

En las siguientes tablas se describen los campos de respuesta principales para el acceso de alumnos y administradores. Un campo que se puede leer no se puede escribir automáticamente. Controle los valores que faltan o que están vacíos, y siga el ejemplo de solicitud del extremo al enviar cambios.

### Perfil de usuario (`user`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `avatarUrl` | cadena | Ambos | La URL del avatar del usuario |
| `binUserId` | cadena | Ambos | UserId en binario |
| `bio` | cadena | Ambos | Biografía del usuario |
| `contentLocale` | cadena | Ambos | El idioma de contenido preferido utilizado por el usuario |
| `email` | cadena | Ambos | ID de correo electrónico del usuario |
| `enrollOnClick` | booleano | Ambos | Si al hacer clic en un módulo se inscribe el usuario y se inicia el objeto de aprendizaje |
| `fields` | objeto | Ambos | El conjunto de campos de usuario definidos por cuenta |
| `gamificationEnabled` | booleano | Ambos | Indicador booleano que indica si la interacción está activada para el usuario o no |
| `lastLoginDate` | cadena | Ambos | Hora del último inicio de sesión del usuario |
| `metadata` | objeto | Ambos | El conjunto de atributos de usuario que no forman atributos agrupables |
| `name` | cadena | Ambos | Nombre del usuario |
| `pointsEarned` | entero | Ambos | Puntos obtenidos por el usuario |
| `pointsRedeemed` | entero | Ambos | Puntos canjeados por el usuario hasta el momento |
| `preferredResolution` | cadena | Ambos | Resolución preferida del usuario. Los valores posibles son AUTO, 1080px, 720px, 480px, 360px, 240px, 144px |
| `profile` | cadena | Ambos | Perfil del usuario en la organización |
| `roles` | matriz | Ambos | Funciones asociadas al usuario en Adobe Learning Manager. Los valores posibles en una respuesta son Administrador, Autor, Responsable, Alumno y Administrador de integración. Los nombres de función que acepta una solicitud son diferentes; consulte Extremo 8 |
| `state` | cadena | Ambos | Valor del ciclo de vida del usuario devuelto, por ejemplo ACTIVE o DELETED; preservar su cubierta. La creación acepta solo ACTIVO y el PATCH ignora este campo |
| `timeZoneCode` | cadena | Ambos | Zona horaria del usuario registrada en Adobe Learning Manager |
| `uiLocale` | cadena | Ambos | El idioma preferido utilizado por el usuario para la interfaz de usuario |
| `userType` | cadena | Ambos | Tipo de usuario interno o externo |
| `userUniqueId` | cadena | Ambos | ID exclusivo de usuario |

| Relación | Destino / descripción |
| --- | --- |
| `account` | cuenta: id de cuenta del usuario |
| `manager` | usuario: id de usuario del responsable del usuario |

### Inscripción (`learningObjectInstanceEnrollment`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `completionDeadline` | cadena | Ambos | Fecha límite de finalización de la inscripción de objetos de aprendizaje |
| `dateCompleted` | cadena | Ambos | Fecha en la que se completa la inscripción de objetos de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateEnrolled` | cadena | Ambos | Fecha de inscripción de la inscripción del objeto de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateStarted` | cadena | Ambos | Fecha de inicio de la inscripción de objetos de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `enrollmentSource` | cadena | Ambos | Origen de la inscripción de objetos de aprendizaje. Los valores posibles son SELF\_ENROLL, ADMIN\_ENROLL, MGR\_ENROLL, MGR\_APPROVAL, AUTO\_ENROLL y LMS\_MIGRATION |
| `hasPassed` | booleano | Ambos | \[forzado] Si se pasa la inscripción de objetos de aprendizaje |
| `lastAccessDate` | cadena | Ambos | Última fecha hasta la que se puede acceder al contenido (aplicable solo para cursos) |
| `previousExpiryDate` | cadena | Ambos | \[forzado] fecha de vencimiento anterior de la certificación |
| `previousState` | cadena | Ambos | \[forzado] estado de certificación anterior |
| `progressPercent` | entero | Ambos | \[forzado] Porcentaje de progreso de la inscripción de objetos de aprendizaje |
| `purchasedPrice` | Días | Ambos | Precio adquirido del objeto de aprendizaje |
| `rating` | Días | Ambos | \[forzado] Valoración de un objeto de aprendizaje proporcionada por el alumno |
| `score` | Días | Ambos | \[forzado] Puntuación conseguida en esta inscripción de objetos de aprendizaje |
| `state` | cadena | Ambos | Estado actual de la inscripción de objetos de aprendizaje. Los valores posibles son STARTED, ENROLLED, WAITING, PENDING\_APPROVAL, PENDING\_ACCEPTANCE, COMPLETED, EXPIRED, REJECTED, EXPIRING |
| `url` | cadena | Ambos | Dirección URL del archivo que se va a cargar como prueba. |

| Relación | Destino / descripción |
| --- | --- |
| `learner` | usuario: identificación de alumno de inscripción de objetos de aprendizaje |
| `learnerBadge` | userBadge: insignia asociada a la inscripción de objetos de aprendizaje |
| `learningObject` | learningObject: id de objeto de aprendizaje de la inscripción de objetos de aprendizaje |
| `loInstance` | learningObjectInstance: instancia de objeto de aprendizaje para la inscripción de objetos de aprendizaje |
| `loResourceGrades` | \[forzado] learningObjectResourceGrade: identificadores de grado de recurso de objeto de aprendizaje válidos para este objeto de aprendizaje. Disponible solo para cursos. |

### Distintivo de usuario (`userBadge`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `assertionUrl` | cadena | Ambos | URL de aserción de insignia para el usuario |
| `dateAchieved` | cadena | Ambos | Fecha de obtención de la insignia para el usuario. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `expiryDate` | cadena | Ambos | Fecha de caducidad de la insignia del usuario. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `modelType` | cadena | Ambos | Tipo del modelo enlazado |

| Relación | Destino / descripción |
| --- | --- |
| `badge` | insignia: identificador asociado al usuario |
| `learner` | usuario: nombre del alumno asociado a la insignia |
| `model` | learningObject\|skillLevel: objeto de aprendizaje o aptitud a través de la cual se adquiere o obtiene esta insignia |

### Interés de aptitudes (`userSkillInterest`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `dateCreated` | cadena | Ambos | Fecha de creación del interés de aptitud del usuario. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `externalSkillName` | cadena | Ambos | Nombre de aptitud externa asociado a un objeto de aprendizaje |
| `source` | cadena | Ambos | Descripción de la fuente de interés de aptitudes de usuario cuando se agrega |

| Relación | Destino / descripción |
| --- | --- |
| `skill` | aptitud: ID de la aptitud |
| `user` | usuario: el alumno asociado a este modelo |
| `userSkills` | userSkill: id. de aptitud de usuario del usuario |

### Aptitud de usuario (`userSkill`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `dateAchieved` | cadena | Ambos | Fecha de aptitudes alcanzadas del usuario. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateCreated` | cadena | Ambos | Fecha de creación del interés de aptitud del usuario. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `pointsEarned` | Días | Ambos | Puntos de aptitudes del usuario |

| Relación | Destino / descripción |
| --- | --- |
| `learnerBadge` | userBadge: insignia asociada a la aptitud del usuario |
| `learningObject` | learningObject: aptitud del curso del usuario |
| `skill` | aptitud: descripción de la aptitud |
| `skillLevel` | skillLevel: nivel de aptitud del usuario |
| `user` | usuario: el alumno asociado a este modelo |

### Notificación de usuario (`userNotification`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `actionTaken` | booleano | Ambos | Si el usuario ha realizado una acción o no. El valor es true si el usuario ha realizado una acción |
| `channel` | cadena | Ambos | Canales de comunicación al usuario. Actualmente admite inscripciones de administradores, inscripciones automáticas y anuncios. |
| `dateCreated` | cadena | Ambos | Fecha de creación de la notificación. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `message` | cadena | Ambos | Mensaje de notificación del usuario. #idX, #typeX, #nameX son variables. X puede ser un número que comienza por 0. Para cada X, habrá una entidad correspondiente en las tres matrices: modelIds, modelTypes y modelNames. |
| `metadata` | conjunto de objetos | Ambos | Entradas de metadatos de notificación con `id` y `type`; no es un conjunto de cadenas |
| `modelIds` | matriz | Ambos | Matriz de identificadores de modelo a los que se hace referencia en el mensaje |
| `modelNames` | matriz | Ambos | Matriz de nombres de modelo a los que se hace referencia en el mensaje |
| `modelTypes` | matriz | Ambos | Matriz de tipos de modelo a los que se hace referencia en el mensaje |
| `read` | booleano | Ambos | Si la notificación se ha leído |
| `role` | cadena | Ambos | Función de usuario asociada a la notificación |
| `announcement` | objeto | Ambos | objeto de anuncio: metadatos del anuncio |

### Grupo de usuarios (`userGroup`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `dateCreated` | cadena | Ambos | Fecha de creación del grupo de usuarios. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `description` | cadena | Ambos | Descripción del grupo de usuarios |
| `name` | cadena | Ambos | Nombre del grupo de usuarios |
| `readOnly` | booleano | Ambos | Si el grupo de usuarios es de solo lectura; `true` significa que el grupo no es editable |
| `state` | cadena | Ambos | Estado del grupo de usuarios. Los valores posibles son Activo y Eliminado |
| `userCount` | entero | Ambos | \[forzado] número de usuarios en el grupo de usuarios |

### Grado de módulo (`userModuleGrade`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `completed` | booleano | Administrador | Completado |
| `dateCompleted` | cadena | Administrador | Fecha de finalización |
| `dateStarted` | cadena | Administrador | Fecha de inicio |
| `dateSuccess` | cadena | Administrador | Fecha obtención |
| `duration` | entero | Administrador | Duración |
| `highestScore` | entero | Administrador | Puntuación más alta sin procesar |
| `maxScore` | entero | Administrador | Puntuación máxima |
| `minScore` | entero | Administrador | Puntuación mínima |
| `score` | entero | Administrador | puntuación |
| `started` | booleano | Administrador | Iniciado |
| `success` | booleano | Administrador | Conseguido |

| Relación | Destino / descripción |
| --- | --- |
| `course` | curso: id de curso para el grado de módulo |
| `courseInstance` | courseInstance: id de instancia de curso para el grado de módulo |
| `learner` | usuario: id de alumno de grado de módulo |
| `module` | courseModule: id. de módulo para el grado de módulo |

### Modelo de carga útil de interacción externa (`externalGamificationPoint`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `eventTime` | cadena | Administrador | La marca de tiempo cuando se obtuvieron los puntos (formato ISO 8601) |
| `points` | entero | Administrador | El número de puntos obtenidos (entre 1 y 100000) |
| `source` | cadena | Administrador | El sistema de origen en el que se obtuvieron los puntos (128 caracteres como máximo) |
| `userId` | cadena | Administrador | El seudónimo del usuario que obtuvo los puntos |

### Cuenta devuelta por detección (`account`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `catalogsVisible` | booleano | Ambos | Si los catálogos son visibles para los alumnos |
| `complianceLabelDefaultValueId` | entero | Ambos | Id. de valor predeterminado establecido para la etiqueta de cumplimiento |
| `currencyCode` | cadena | Administrador | Código de divisa de la cuenta. Las respuestas del alumno no devuelven este valor |
| `customDomain` | cadena | Ambos | Dominio personalizado de cuenta |
| `dateCreated` | cadena | Ambos | Fecha de creación de la cuenta en Adobe Learning Manager. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `disabledApps` | Conjunto | Ambos | Conjunto de aplicaciones que están deshabilitadas para esta cuenta (p. ej.: móvil) |
| `elthorLocation` | cadena | Ambos | Ubicación de descarga de la aplicación de escritorio de Elthor |
| `enableAiCoach` | booleano | Administración | Si se activa, los filtros de Entrenador virtual estarán visibles para los alumnos |
| `enableCardIcons` | booleano | Ambos | Si los iconos de las tarjetas están activados para los alumnos |
| `enableCreditDuration` | booleano | Ambos | Si la duración del crédito está activada para la cuenta |
| `enableECommerce` | booleano | Ambos | Si el comercio electrónico está activado |
| `enableEnhancedLp` | booleano | Ambos | Si los programas de aprendizaje mejorados están habilitados en esta cuenta |
| `enableExternalLearning` | booleano | Ambos | Si el aprendizaje externo está habilitado para la cuenta |
| `enableExternalSkills` | booleano | Ambos | Si las aptitudes externas están habilitadas |
| `enableLaunchMode` | booleano | Ambos | \[forzado] Si el modo de inicio está habilitado |
| `enableModulePreview` | booleano | Ambos | Si la vista previa del módulo está activada |
| `enableOffline` | booleano | Ambos | Habilitar informes sin conexión para esta cuenta |
| `enableSidebar` | booleano | Ambos | Si la barra lateral está activada |
| `enableSocialAsHome` | booleano | Ambos | Si lo social es la página de destino predeterminada para la cuenta |
| `enableSocialLearning` | booleano | Ambos | Si el aprendizaje social lo habilita el administrador o no |
| `evcEnabled` | booleano | Administración | Si está activada, la función de canales de vídeo está disponible para los alumnos |
| `expireSubmissionDuration` | entero | Administración | Número de días tras los que caducarán los envíos |
| `exploreSkills` | booleano | Ambos | Si la exploración de aptitudes está activada |
| `flexLPValidationsEnabled` | booleano | Ambos | Comprueba si las validaciones en programas de aprendizaje flexibles, como el límite de plazas y el plazo de inscripción, están activados |
| `gamificationEnabled` | booleano | Ambos | Si la interacción está activada para la cuenta |
| `gradebookVisibleLearner` | booleano | Ambos | Si el libro de calificaciones está visible para los alumnos |
| `hasExternalLearningSubmissions` | booleano | Administración | Si el alumno tiene envíos de aprendizaje externos anteriores |
| `hideRetiredTrainings` | booleano | Ambos | Si los cursos de formación retirados están ocultos para los alumnos |
| `lastSyncedDateCreatedForMagento` | cadena | Ambos | Fecha de creación del Magento en la última sincronización |
| `learnerLayout` | cadena | Ambos | Tipo de diseño de alumno (clásico, envolvente) |
| `lmsBaseUrl` | cadena | Ambos | URL base para lms |
| `locale` | cadena | Ambos | Configuración regional predeterminada para esta cuenta |
| `loginInBrowser` | booleano | Ambos | Exigir el inicio de sesión del usuario mediante un navegador web en la aplicación móvil |
| `loginUrl` | cadena | Ambos | URL de inicio de sesión para esta cuenta |
| `logoStyling` | cadena | Ambos | Estilo del logotipo de la cuenta especificada |
| `logoUrl` | cadena | Ambos | URL del logotipo de esta cuenta |
| `moduleResetEnabled` | booleano | Ambos | Habilitar restablecimiento del progreso del módulo para esta cuenta |
| `multiItemCartEnabled` | booleano | Ambos | Si se ha activado, el alumno puede añadir varios elementos al carro y comprarlos juntos |
| `multienrollmentEnabled` | booleano | Ambos | Si la inscripción múltiple está activada para la cuenta |
| `name` | cadena | Ambos | Nombre de cuenta de Adobe Learning Manager |
| `pageSetting` | cadena | Ambos | Configuración de página para el tipo de presentación |
| `personalizedPathEnabled` | booleano | Administración | Si se activa, los alumnos pueden crear y administrar rutas de aprendizaje personalizadas |
| `recommendationAccountType` | cadena | Ambos | Tipo de cuenta de recomendación (General, CPE, LMS) |
| `reportingUserIdPreference` | cadena | Ambos | Define la preferencia de creación de informes para los identificadores de usuario en el nivel de cuenta: especifica si se debe utilizar user\_id, user\_uuid o user\_email al realizar una llamada a la API de creación de informes de LMS |
| `shouldPreReqConsiderPassStatus` | booleano | Ambos | Si los criterios de finalización deben tener en cuenta el estado de aprobado |
| `showComplianceLabel` | booleano | Ambos | Si se debe mostrar la etiqueta de cumplimiento |
| `showEffectiveness` | booleano | Ambos | Muestra la eficacia de los objetos de aprendizaje |
| `showLoRatingInPlayer` | booleano | Ambos | Si la valoración baja debe mostrarse en el reproductor |
| `showRating` | booleano | Ambos | Si las clasificaciones de objetos de aprendizaje están activadas |
| `socialPostApprovalType` | cadena | Ambos | Tipo de aprobación de revisión de contenido de publicaciones sociales: AUTOMÁTICO,MANUAL,NINGUNO |
| `subdomain` | cadena | Ambos | Subdominio para esta cuenta |
| `themeData` | cadena | Ambos | Datos de URL del tema utilizados por esta cuenta |
| `timeZoneCode` | cadena | Ambos | Código de zona horaria predeterminado para esta cuenta |
| `viewType` | cadena | Ambos | tipos de vista de alumno |
| `accountTerminologies` | matriz | Ambos | Conjunto de objetos accountTerminology: terminologías utilizadas en una cuenta del usuario |
| `contentLocales` | matriz | Ambos | Matriz de objetos localizationMetadata: configuraciones regionales de contenido admitidas para esta cuenta |
| `extensions` | matriz | Ambos | \[forzado] Matriz de objetos nativeExtension: extensiones nativas configuradas |
| `filterPanelSetting` | objeto | Ambos | objeto filterPanelSetting: configuración del panel filtro |
| `gamificationLevels` | matriz | Ambos | Conjunto de objetos gamificationLevel: niveles de interacción para esta cuenta |
| `learnerHelpLinks` | matriz | Ambos | Conjunto de objetos helpLink: vínculos de ayuda de cuenta |
| `prlCriteria` | objeto | Ambos | prlCriteria, objeto: si los criterios de PRL están activados en la cuenta |
| `templateResources` | objeto | Ambos | \[forzado] objeto templateResources: campo inyecciones personalizadas para el alumno definidas por el administrador para la plantilla |
| `timeZones` | matriz | Ambos | Conjunto de objetos timeZone: zonas horarias admitidas para esta cuenta |
| `uiLocales` | matriz | Ambos | Matriz de objetos localizationMetadata: configuraciones regionales de IU admitidas para esta cuenta |

### Sesión de calendario (`userCalendar`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `course` | cadena | Administración | \[DESUSADO] Nombre del curso de la sesión. Usar `courseName` |
| `courseInstanceName` | cadena | Administración | Nombre de la instancia del curso de la sesión |
| `courseName` | cadena | Administración | Nombre del curso de la sesión |
| `courseType` | cadena | Administración | Tipo de curso: ONLINE, F2F, BLENDED, VC o ACTIVITY |
| `dateEnd` | cadena | Administración | Fecha de finalización programada de la sesión. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateStart` | cadena | Administración | Fecha de inicio programada de la sesión. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `enrolled` | booleano | Administración | Si el alumno está inscrito en el curso que contiene la sesión |
| `enrolledToCourseInstance` | booleano | Administración | Si el alumno está inscrito en la instancia del curso que contiene la sesión. |
| `instructorNames` | matriz | Administración | Nombres de los instructores de la sesión. Aplicable solo a sesiones de clase virtual. Los instructores pueden ser externos a Adobe Learning Manager |
| `location` | cadena | Administración | Ubicación de la sesión. El nombre de la sala cuando la administración de salas está disponible para la cuenta |
| `month` | entero | Administración | El mes natural en el que se celebra la sesión |
| `quarter` | entero | Administración | El trimestre, según la fecha de inicio financiero configurada en la configuración de administración de la cuenta |
| `sessionName` | cadena | Administración | Nombre de la sesión |

| Relación | Destino / descripción |
| --- | --- |
| `containerLO` | learningObject: un objeto de aprendizaje que contiene otro objeto de aprendizaje |
| `course` | learningObject: el curso del período de sesiones |
| `instructors` | usuario: los instructores de la sesión |
| `room` | sala: la sala de la sesión. Se rellena cuando se habilita la administración de salas para la cuenta. |

### Configuración de usuario (`userSetting`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `type` | cadena | Administración | El grupo de configuración. `dnd` es el único grupo que devuelven las operaciones |
| `dndSetting.blockDirectEmail` | booleano | Administración | `true` bloquea los correos electrónicos directos y `false` los desbloquea |
| `dndSetting.blockDirectReportsEmail` | booleano | Administración | `true` bloquea los correos electrónicos de informes directos y `false` los desbloquea |
| `dndSetting.blockEscalationEmailToMgr` | booleano | Administración | `true` bloquea los correos electrónicos de escalación y `false` los desbloquea |
| `dndSetting.blockSkipLevelReportsEmail` | booleano | Administración | `true` bloquea los mensajes de correo electrónico de informes de omisión de nivel y `false` los desbloquea |

El recurso `id` es el ID de usuario del alumno seguido de `_setting`. No tiene relaciones.

### Grado de recurso (`learningObjectResourceGrade`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `completed` | booleano | Administración | Si la nota se ha completado para el recurso de objeto de aprendizaje |
| `dateCompleted` | cadena | Administración | Fecha en la que se completa la inscripción de recursos. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateStarted` | cadena | Administración | Fecha de inicio de la inscripción de recursos. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateSuccess` | cadena | Administración | Fecha de éxito de la inscripción de recursos. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `duration` | Días | Administración | Tiempo en segundos empleado en el recurso |
| `hasPassed` | booleano | Administración | Si se pasa la inscripción de recursos |
| `highestScore` | Días | Administración | Puntuación más alta conseguida en la inscripción de recursos |
| `maxScore` | Días | Administración | Puntuación máxima que se puede alcanzar en la inscripción de recursos |
| `progressPercent` | entero | Administración | Porcentaje de progreso de la inscripción de recursos |
| `score` | Días | Administración | Puntuación conseguida en la inscripción de recursos |

| Relación | Destino / descripción |
| --- | --- |
| `loResource` | learningObjectResource: el recurso objeto de aprendizaje (módulo) del grado |

### Notas interpretativas que anulan las suposiciones inseguras

- Es posible que un alumno que lea el perfil de otra persona no reciba campos personales como correo electrónico, ID exclusivo, funciones, campos personalizados, perfil o responsable. La información disponible depende del llamador y de la vista de perfil permitida. Leer los campos y relaciones realmente devueltos; solicitar información relacionada no autoriza la divulgación pública.
- La clave de campo activo en el modelo de usuario público es **fields**. Enviar `fields`, no `activeFields`, en una carga JSON. `fields` y `metadata` son estructuras distintas y pueden estar gobernadas por cuentas.
- GET /user no tiene Id. de ruta de acceso y resuelve el llamador. Un Id. de ruta en GET /users/{id} no selecciona &quot;usuario actual&quot; a menos que sea realmente el Id. del llamador.
- Los valores del estado de inscripción se publican en mayúsculas, por ejemplo ENROLLED, STARTED, COMPLETED, WAITING, PENDING\_APPROVAL y EXPIRED. No son el vocabulario de filtro de búsqueda de alumno en minúsculas.
- Inscripción **lastAccessDate** significa la última fecha a través de la cual se puede obtener acceso al contenido del curso, no la marca de tiempo de la vista de contenido más reciente. No lo vuelva a etiquetar como &quot;último inicio de sesión&quot; o &quot;última actividad&quot;.
- progressPercent, score, hasPassed, state, fechas de finalización y campos de inscripción legibles similares no se admiten escrituras arbitrarias a través del PATCH de inscripción aquí documentado.
- userBadge.assertionUrl es un JSON de aserción, no una imagen de insignia o un PDF hecho un bake. Lea modelType y la relación de modelo vinculada en lugar de dividir el ID de insignia de usuario. Los campos de caducidad o aserción pueden estar ausentes.
- Los registros de interés de aptitudes no pueden tener ninguna aptitud de usuario ganada. pointsEarned on a userSkill no es el saldo general de interacción del usuario; son los créditos obtenidos por la aptitud. userSkill.dateAchived puede estar ausente cuando un registro de interés/progreso no se ha convertido en una aptitud obtenida.
- Los mensajes de notificación pueden contener marcadores de posición indexados (#idX, #typeX, #nameX) asociados a modelIds/modelTypes/modelNames. Conservar la correspondencia y evitar el texto o los vínculos procesados; no renderizar texto de notificación que no sea de confianza como HTML ejecutable.
- Un recurso de cuenta devuelto durante la detección son los metadatos de cuenta, no la prueba de un nuevo inicio de sesión, función de usuario, consentimiento o acceso a cada registro de usuario. Trate las asociaciones de cuentas como confidenciales y verifique el contexto real de la cuenta autenticada posteriormente.
- Algunas descripciones publicadas son genéricas. Utilice el contexto de recursos para interpretar un campo en lugar de basarse en un único nombre en su descripción.
- Los campos marcados con \[forzado] en la referencia se dejan fuera de la respuesta a menos que los solicite con el parámetro de consulta `enforcedFields`, por ejemplo `enforcedFields[learningObjectInstanceEnrollment]=progressPercent` (una lista separada por comas de nombres de campo para un tipo de recurso). Algunos campos etiquetados se devuelven sin que se les solicite, por lo que debe tratarlos como opcionales. También pueden no estar disponibles, depender de funciones o sólo estar vinculados en lugar de estar incluidos completamente en los recursos. Ningún analizador debe suponer que todos los recursos relacionados se rellenan en cada respuesta.
- La tabla del modelo externalGamificationPoint no cambia el **cuerpo de solicitud plana** del extremo; no lo ajuste simplemente porque la lista de campos representa un modelo de recursos.

## Extremo 1

**GET /usuario**

Lea el perfil de usuario del llamador autenticado. Esta es la llamada de inicio preferida para determinar la relación real entre el ID de usuario y la cuenta asociada con el token actual.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 15 rpm |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta/cadena | Opcional | Ambos | Recursos relacionados para devolver con el usuario, como `manager` y `account` |

### Comportamiento y dependencias

No hay ningún selector de consulta de ID de destino o de ID de usuario. Ambas funciones pueden solicitar relaciones de usuario admitidas, como responsable y cuenta. El mismo usuario humano puede tener diferentes ID de usuario o contextos de cuenta entre cuentas; no identifique al autor de la llamada únicamente por un correo electrónico proporcionado por el navegador.

**Correcto:** es un recurso de usuario con datos, además de incluir recursos cuando se solicita y está disponible. Utilice esta identidad devuelta para las llamadas posteriores de los propios alumnos. No equipare la posesión de una función de administrador en la matriz de funciones devuelta con la solicitud actual que tiene un permiso de OAuth administrativo.

**Errores/advertencias:** ámbito efectivo/token no válido, inclusión profunda/no válida, contexto regional/de cuenta incorrecto, registros relacionados no disponibles. Mantener la privacidad de los datos de autoperfil; los cambios de perfil/rol almacenados en caché necesitan una revalidación adecuada para la aplicación.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador de integración que confirme los permisos de la aplicación y al administrador que confirme el usuario y la cuenta que han iniciado sesión.
3. No se necesita ningún cambio de contenido de autor para un error de perfil propio o de token.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/user?include=manager,account
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 2

**GET /userGroups/{userGroupId}/users**

Recuperar miembros de un grupo de usuarios válido. Esta dirección de la relación es solo de administrador; es diferente de preguntar a qué grupos pertenece un alumno.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | No admitido | No aplicable |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta/cadena | Opcional | Administrador | Recursos relacionados para devolver con cada usuario, como `manager` |
| `userGroupId` | ruta/cadena | Obligatorio | Administrador | El ID del grupo de usuarios cuyos usuarios deben recuperarse. |
| `page[offset]` | consulta / entero | Opcional; `0` | Administrador | Índice inicial de los registros que se mostrarán en la página |
| `page[limit]` | consulta / entero | Opcional; `10` | Administrador | Número máximo de registros que se mostrarán por página. La referencia de API establece un máximo de 10; se pueden aceptar hasta 100 si no se usa `include` |
| `sort` | consulta/cadena | Opcional; `"id"` | Administrador | Tipo de ordenación que se aplicará a los resultados. Permitido: `id`, `-id` |

### Comportamiento y dependencias

- El userGroupId debe identificar un grupo válido en la cuenta autorizada. La API rechaza un grupo no válido con BAD\_REQUEST y &quot;userGroupId no válido&quot;.
- Se publica la paginación de desplazamiento. La ordenación predeterminada es id; use id o -id. Las ordenaciones de nombres heredados pueden rechazarse cuando no está habilitada la compatibilidad de la cuenta.
- Las solicitudes de inclusión utilizan las relaciones del modelo de usuario, no una relación de usuario ficticia en esta lista de usuarios.
- Las poblaciones estáticas o personalizadas, derivadas de reglas y de perfiles externos pueden afectar a la pertenencia. Una lectura de grupo correcta no es una asignación de inscripción y no cambia el uso compartido del catálogo.

**Correcto:** una lista de recursos de usuario. **Errores típicos:** función de alumno, identificador de grupo no válido o que falta, valores de página incorrectos, errores de inclusión, ordenación obsoleta o no válida. No se ha publicado ningún cursor para este extremo.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme el grupo y sus miembros en la IU de administración. Utilice el ID de grupo devuelto para esa cuenta.
3. No se necesita ningún cambio de autor para los errores de identidad de grupo, pertenencia o paginación.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/210/users?page[offset]=0&page[limit]=10&sort=id&include=manager
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 3

**GET /usuarios**

Enumere los usuarios de la cuenta en el contexto de directorio/interacción permitido del llamador efectivo. Una respuesta del alumno no es una exportación de directorio administrativo completo.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 15 rpm |
| Administrador | administrador:read | 500 rph |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta/cadena | Opcional | Ambos | Recursos relacionados para devolver con cada usuario, como `manager` y `account` |
| `page[offset]` | consulta / entero | Opcional; `0` | Ambos | Índice inicial de los registros que se mostrarán en la página. Sujeto a un límite máximo de compensación (véase más adelante) |
| `page[limit]` | consulta / entero | Opcional; `10` | Ambos | Número máximo de registros que se mostrarán por página. La referencia de API establece un máximo de 10; se pueden aceptar hasta 100 si no se usa `include` |
| `page[cursor]` | consulta/cadena | Opcional | Ambos | Cursor devuelto por la página anterior. Usado por administradores con `sort=id` o `sort=-id` |
| `sort` | consulta/cadena | Opcional; `"id"` | Ambos | Tipo de ordenación que se aplicará a los resultados. Permitido: `id`, `-id` |
| `filter` | consulta/cadena | Opcional | Ambos | Elija `gamification` para obtener 10 usuarios alrededor del usuario especificado por `userId`. Elija `gamificationAll` para obtener todos los usuarios en el ámbito del alumno actual. Permitido: `gamification`, `gamificationAll` |
| `userId` | consulta/cadena | Opcional | Ambos | El ID del usuario alrededor del cual se recuperarán los usuarios vinculados con la interacción, sujeto a permisos. Este campo solo funciona si `gamification` está seleccionado en el parámetro `filter` |
| `ids` | consulta/matriz | Opcional | Ambos (ID de usuario); Administrador (`email:` y `uuid:` formularios) | Identificadores de usuario separados por comas. Un alumno o administrador puede enviar ID de usuario. En el contexto del administrador, cada valor también puede ser `email:<email address>` (por ejemplo, `email:jordan.lee@example.com`) o `uuid:<user unique ID>` (por ejemplo, `uuid:emp102029`), y los valores de diferentes formas se pueden mezclar en una solicitud. Un token de alumno no puede usar los formularios `email:` o `uuid:`. Los valores `uuid:` se utilizan únicamente cuando la cuenta está habilitada para UUID. En una cuenta que no lo es, los valores `uuid:` se quitan de la búsqueda y la respuesta incluye una advertencia con el título `Failed to load some resources` en su información de `meta`; no se notifican como ID no válidos. `filter` y `userId` no se pueden usar con este campo. `page[offset]` y `page[limit]` no se respetan cuando se proporciona este campo. Máximo de 10 valores |

### Filtrar reglas y visibilidad

| Formulario de consulta | Significado/restricción |
| --- | --- |
| Sin filtro | Listado de usuarios visibles normales en la cuenta/función actual |
| filter=gamification | Interacción vecinal/contexto en torno a un usuario; el conjunto/orden/paginación devuelto no es un subconjunto de directorios genérico |
| filter=gamificationAll | Solo el contexto del alumno, a pesar de aparecer en la lista de campos de administrador |
| userId=`<id>` | Solo se permite con un filtro de interacción; no es un selector normal de &quot;buscar un usuario&quot; |
| ids=\&lt;hasta 10 valores> | Búsqueda directa por lotes por ID de usuario; los administradores también pueden usar `email:<email>` o `uuid:<unique ID>` (el formulario `uuid:` necesita una cuenta habilitada para UUID). No se puede combinar con el ID de usuario o el filtro en la API |
| filter=gamificationAll plus userId | Rechazado |

Para los alumnos, la API tiene en cuenta si la detección de directorios está disponible a través de la interacción o la capacidad social, así como la población de usuarios del alumno. La visibilidad para el usuario externo puede estar limitada por el perfil de inscripción. No simplifiques esto en &quot;el alumno puede leer a todo el mundo&quot; o &quot;el alumno solo puede verse a sí mismo&quot;. Una lista de éxitos vacía puede ser un resultado de visibilidad intencional, no un token incorrecto. La excepción de visibilidad de autor/instructor se aplica a `GET /users/{id}`, no a esta lista.

Cuando el perfil de otro usuario es visible para un alumno, los campos confidenciales se pueden eliminar. La confidencialidad de la interacción y la configuración del ámbito pueden cambiar aún más la población visible de la tabla de posiciones. No infiera a los usuarios confidenciales de las diferencias de recuento ni vuelva a publicar una lista de ámbito como tabla de posiciones pública global.

### Paginación, ordenación y respuestas

- Página **Alumnos** solo con desplazamiento; no se utiliza un cursor para los alumnos.
- **Los administradores** solo pueden realizar la página con un cursor cuando `sort` es `id` o `-id` y no se proporciona `ids`. De lo contrario, utilice desplazamiento.
- **Desplazamiento máximo:** el desplazamiento máximo predeterminado es 500 y una cuenta puede tener un valor diferente. Un desplazamiento mayor devuelve `BAD_REQUEST` con el mensaje &quot;El valor de desplazamiento de página admitido es N&quot;. La comprobación también se aplica cuando se proporciona `ids`.
- **Ordenación:** los valores de ordenación actuales son `id` y `-id`. `name` y `-name` se rechazan a menos que se habilite la ordenación de nombres heredados para la cuenta.
- Las rutas de interacción pueden tener su propio orden basado en puntos y las combinaciones de desplazamiento y filtro no admitidas pueden aparecer como advertencias de metadatos en lugar de como una respuesta limpia de solo recurso.

**Correcto:** matriz de datos de usuario, recursos opcionales incluidos y vínculos/meta. Compare los ID devueltos con los ID solicitados; Los ID directos no renuncian a las comprobaciones de privacidad. **Errores:** ID más userId/filter, gamificationAll bajo admin, userId sin filtro, número excesivo de offset/limit/ID, ordenación/inclusión no válida, función insuficiente o usuarios no disponibles.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme la configuración de rellenado de usuarios, perfil externo, si corresponde, e interacción/visibilidad social.
3. Para el perfil de autor de un curso, confirme que el curso relacionado está disponible para el alumno; no exponer campos de igual a igual ocultos.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[limit]=10&sort=id&include=manager
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?filter=gamificationAll&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?ids=48213,48214
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Buscar un usuario por identificador único (el `:` está codificado como `%3A`):

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=uuid%3Aemp102029
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Buscar dos usuarios por dirección de correo electrónico (los valores están separados por una coma, codificados como `%2C` y `@` codificado como `%40`):

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=email%3Ajordan.lee%40example.com%2Cemail%3Acasey.chen%40example.com
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Busque usuarios con una combinación de un ID de usuario, una dirección de correo electrónico y un ID único en una solicitud:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=48213%2Cemail%3Acasey.chen%40example.com%2Cuuid%3Aemp102029
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 4

**POST /usuarios**

Crear un usuario interno. Se trata de una escritura de aprovisionamiento administrativo, no de autorregistro anónimo, importación masiva de CSV o registro de perfil externo.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | No admitido | No aplicable |
| Administrador | administrador:write | No publicado |

### Parámetros

No hay parámetros de ruta de acceso o consulta; envíe el cuerpo de JSON a continuación.

### Campos de carga útil obligatorios y opcionales

| Ubicación | Requisito | Significado |
| --- | --- | --- |
| datos | Objeto requerido | Envolvente JSON:API-style |
| data.type | Obligatorio; usuario | Selecciona el modelo de usuario |
| data.id | Debe estar ausente | La API asigna el ID de usuario; se rechaza el rellenado previo |
| data.attributes.email | Obligatorio | Correo electrónico de usuario único y válido; la directiva de identidad y los usuarios existentes pueden provocar colisiones. Envíelo siempre: se rechaza un correo electrónico en blanco con &quot;El correo electrónico del usuario no es válido&quot;. |
| data.attributes.name | Obligatorio | Nombre para mostrar del usuario |
| data.attributes.userType | Obligatorio; **INTERNO** (mayúsculas) | Se rechaza EXTERNAL. Un valor en otro caso de letra, como `Internal`, también se rechaza con HTTP 400 y el mensaje &quot;UserType debe ser INTERNAL only&quot;. Las respuestas devuelven `Internal` |
| data.attributes.state | Omitir para valor por defecto ACTIVO, o suministrar valor ACTIVO | Esta API restringe a los nuevos usuarios a ACTIVE |
| Perfil/campos/metadatos y relación de responsable admitidos | Dependiente de la cuenta/flujo de trabajo | Se seguirán aplicando los campos activos obligatorios adicionales, la política de identificador, la validez del responsable y la propiedad por parte del sistema responsable de estos detalles |

La referencia de API base publicada muestra tres atributos obligatorios: email, name, userType. No describa este mínimo como una garantía de que todas las cuentas aceptarán a un usuario sin sus campos activos obligatorios/identificador único o política de conectores. El flujo de trabajo de incorporación, registro y correo electrónico de bienvenida de la interfaz de usuario no es idéntico a la validación base de la API; el éxito de la creación por sí solo no es la prueba de que la persona haya completado la autenticación, la verificación por correo electrónico o todos los pasos de registro.

**Correcto:** la API devuelve un recurso de usuario (normalmente HTTP 200 aquí, no un supuesto universal 201). Conserve el identificador devuelto. No asuma que una solicitud asigna automáticamente funciones de administrador arbitrarias o inscribe al usuario en el contenido.

**Problemas comunes:** Faltan valores obligatorios, un correo electrónico no válido, un correo electrónico existente o un identificador único, `EXTERNAL` en lugar de `INTERNAL`, un identificador proporcionado por el llamador o valores de perfil no admitidos. Un correo electrónico duplicado, un ID único duplicado o caracteres no válidos en campos activos devuelven HTTP 400 `ERROR_GENERIC` con el mismo mensaje, &quot;Ya existe el ID de correo electrónico o el UUID o ya hay caracteres no válidos en campos activos&quot;, por lo que debe comprobar cada una de esas causas. Pida al administrador que confirme el perfil deseado y los campos obligatorios. Los conflictos de identidad devuelven HTTP 400, no HTTP 409.

**Seguridad de reintento:** esta no es una solicitud de creación o actualización documentada que se pueda repetir de forma segura. Los roles se adjuntan en un segundo paso después de crear el usuario, por lo que una solicitud que falla con retraso puede dejar a un usuario que existe sin los roles deseados. Después de agotarse el tiempo de espera o producirse un error tardío, resuelva si el usuario ya existe mediante un flujo de trabajo de búsqueda/exportación admitido autorizado antes de emitir otra creación. No utilice el extremo de detección de cuentas como sustituto de la autorización de usuario o de la lógica completa de resolución duplicada.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que compruebe Usuarios > Interno, correo electrónico existente/ID exclusivo, campos activos obligatorios y el propietario del perfil.
3. No es necesario cambiar el contenido del autor. Confirme si el usuario ya se ha creado antes de volver a intentarlo.

### Ejemplos

#### Crear un usuario de prueba interno

**Antes de realizar la prueba:** Selecciona **Administrador** y autoriza con `admin:write`. Reemplace el correo electrónico de muestra por una dirección de correo electrónico única que controle. Si **Administrador > Usuarios** requiere campos activos, un identificador único o un administrador, utilice los valores de la cuenta. No añada un ID de usuario al cuerpo.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "email": "jordan.lee@example.com",
      "name": "Jordan Lee",
      "userType": "INTERNAL"
    }
  }
}
```

**Compruebe el resultado:** Compruebe la respuesta del nuevo identificador de usuario. Utilícelo para pruebas posteriores.

## Extremo 5

**GET /users/{email}/accounts**

Descubra las cuentas de ALM asociadas a una dirección de correo electrónico. Se trata de la detección de metadatos de selección de cuenta, no de un inicio de sesión de usuario, una operación de creación de cuenta o una búsqueda de usuario administrativo.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | No hay ámbito específico de función (la referencia de API indica que no se requiere comprobación de autenticación) | 15 rpm |
| Administrador | No hay ámbito específico de función (la referencia de API indica que no se requiere comprobación de autenticación) | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `email` | ruta/cadena | Obligatorio | Ambos | Correo electrónico del usuario para el que se solicitan las cuentas |
| `onlyActive` | query / boolean | Opcional; `true` | Ambos | Solo cuentas activas |
| `socialEnabledAccounts` | query / boolean | Opcional; `false` | Ambos | Cuentas habilitadas para redes sociales |

### Límites de autenticación y privacidad

La referencia de API indica que esta operación no requiere una comprobación de autenticación y declara que no hay ámbito. Aun así, aplique su propia puerta de enlace y controles de red, y utilice la búsqueda de cuentas solo como parte del flujo de trabajo de selección de cuentas admitido para su aplicación. El ejemplo siguiente se envía sin encabezado Authorization; agregue uno solo si la puerta de enlace lo requiere. Una asociación de cuenta devuelta no es un inicio de sesión o permiso para leer el perfil de esa persona. Protect muestra la búsqueda de la enumeración de correo electrónico.

Codificar el correo electrónico como un segmento de ruta: codifique `+` como `%2B` y `@` como `%40`, y mantenga otros caracteres válidos. `onlyActive` tiene el valor predeterminado true; `socialEnabledAccounts` tiene como valor predeterminado false. Los filtros seleccionan las asociaciones/capacidades de la cuenta devueltas, no si la dirección de correo electrónico ha consentido en la divulgación de datos.

**Correcto:** una lista de recursos de cuenta. Una persona puede tener múltiples asociaciones; no elija la primera cuenta ni asuma el mismo ID de usuario en todas las cuentas. Restablezca el contexto de usuario/cuenta autenticado tras la selección a través del flujo de inicio de sesión/OAuth admitido.

**Errores y advertencias:** correo electrónico mal formado o codificado incorrectamente, valores de solicitud no compatibles, restricciones de puerta de enlace, motor no disponible y resultados de asociación vacíos. No asumas un 404 o una garantía de existencia de correo electrónico. Protect frente a la enumeración de cuenta/correo electrónico, evite registrar direcciones URL que contengan correo electrónico de forma innecesaria y revele únicamente la información mínima de selección de cuenta.

Complete el flujo de inicio de sesión admitido antes de solicitar información específica del usuario.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme la asociación de cuenta y el correo electrónico deseados, y utilice el flujo de trabajo de selección de cuenta/inicio de sesión compatible.
3. No se necesita ningún cambio de autor. Una asociación de cuenta no establece un usuario que haya iniciado sesión.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/jordan.lee%2Btraining%40example.com/accounts?onlyActive=true&socialEnabledAccounts=false
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 6

**DELETE /usuarios/{id}**

Eliminar el usuario de ALM identificado durante la operación del ciclo de vida administrativo. Trátalo como un cambio destructivo de usuario de cuenta con implicaciones de inscripción, informes e identidad descendentes.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | No admitido | No aplicable |
| Administrador | administrador:write | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | ruta/cadena | Obligatorio | Administrador | El ID del usuario que se va a eliminar, sujeto a los permisos. |

### Comportamiento y salvaguardias

- Buscar el ID devuelto por ALM en la cuenta correcta; no asigne un correo electrónico a un ID de cuenta cruzada en caché arbitrario.
- No se ha publicado aquí ningún cuerpo de JSON ni indicador de modo de eliminación/purga.
- Una eliminación correcta del usuario devuelve **HTTP 204 Sin contenido**. Acepte el estado correcto sin intentar analizar un cuerpo vacío como JSON.
- La eliminación es una eliminación suave. Un usuario eliminado ya no se puede actualizar ni inscribir mediante la API.
- Este extremo **no es una purga de privacidad irreversible documentada**, no es una eliminación del Adobe ID de la persona y no es una prueba de que todos los datos históricos de aprendizaje/informes desaparezcan. La purga es un paso de administrador independiente; utilice el flujo de trabajo de retención y purga compatible cuando sea necesario.
- Coordine esta acción con el propietario de la identidad, RR. HH. o el conector de origen para que una sincronización posterior no vuelva a crear ni modifique inesperadamente el usuario de la cuenta eliminada. Confirmar los requisitos de retención y auditoría antes de la ejecución.

**Problemas comunes:** Permisos incorrectos, una directiva de cuenta que impide la acción, un usuario que tiene la función de responsable (rechazado con `INCORRECT_FIELD_VALUE` &quot;El administrador no se puede eliminar&quot;) o un usuario desconocido (HTTP 400 &quot;No se encontró el usuario&quot;). Los dos últimos no son temporales, por lo que no debe volver a intentarlo sin cambios. Si el resultado de una solicitud es incierto, solicite al administrador que compruebe el estado actual del usuario antes de volver a intentarlo. Utilice el proceso de depuración o retención administrativa compatible para los requisitos de borrado permanente.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme la persona correcta en Usuarios y coordine la eliminación prevista con cualquier sistema de identidad conectado.
3. No es necesario cambiar el contenido del autor. La eliminación del usuario es independiente de la purga irreversible.

### Ejemplos

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 7

**GET /usuarios/{id}**

Leer un usuario específico por ID. A pesar del resumen genérico que hace referencia al &quot;usuario actual&quot;, la ruta identifica un objetivo explícito; GET /user es la operación de perfil propio sin ambigüedades.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 15 rpm |
| Administrador | administrador:read | 500 rph |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta/cadena | Opcional | Ambos | Recursos relacionados para devolver con el usuario, como `manager` y `account` |
| `id` | ruta/cadena | Obligatorio | Ambos | El ID del usuario cuyos datos se solicitan, sujeto a permisos. |

### Función y visibilidad de los campos

Las lecturas de administrador funcionan en la cuenta autorizada. Las lecturas de alumno de otro usuario están limitadas por las reglas de detección de usuarios/visibilidad entre iguales, incluido el autor/instructor correspondiente, la población interna/externa y la lógica del perfil de inscripción. Un ID conocido no concede acceso.

Cuando una función que no es de administrador lee el perfil de otro usuario, se eliminan estos campos: `email`, `userUniqueId`, `timeZoneCode`, `uiLocale`, `contentLocale`, `userType`, `roles`, `fields`, `metadata`, `profile`, `lastLoginDate` y `manager`. No se quitó la relación `account`. El mismo modelo de usuario general aparece en las dos vistas de funciones de la referencia de la API, por lo que no se debe suponer que estos campos están presentes solo porque el recurso del usuario sea visible.

**Correcto:** un recurso de usuario con datos y recursos incluidos permitidos. **Errores y advertencias:** cuenta o región incorrecta, usuario no disponible o invisible, inclusión no válida, ámbito no admitido y datos relacionados no disponibles parcialmente. Los recursos que faltan o son invisibles pueden notificarse con HTTP 400 en lugar de con un 404 uniforme; utilice el cuerpo y el estado del error real.

No utilice campos includes o seleccionados como una forma de omitir la privacidad de los compañeros. Las claves de caché deben incluir el contexto autenticado, no solo el ID de usuario de destino.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme el perfil de destino y la visibilidad prevista. Las lecturas de alumno de un compañero pueden omitir campos personales.
3. Normalmente no es necesario cambiar el contenido del autor; utilice la información de perfil permitida.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 8

**PATCH /usuarios/{id}**

Modifique un usuario existente con permisos de campo específicos de función. La carga es un recurso de usuario JSON:API-style, no un objeto plano ni una matriz de operaciones de parches JSON.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:write | 10 rpm |
| Administrador | administrador:write | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | ruta/cadena | Obligatorio | Ambos | El ID del usuario que se va a modificar, sujeto a permisos. |

### Carga útil necesaria y comprobaciones de identidad

| Campo | Regla |
| --- | --- |
| data.type | interfaz |
| data.id | Obligatorio; debe ser exactamente igual al id de ruta |
| data.attributes | Solo los cambios admitidos previstos |
| attributes.email, cuando no está vacío | Debe pasar la validación del correo electrónico; la capacidad de edición del alumno sigue restringida |
| relations.manager, si está autorizado/admitido | Un identificador de recursos de usuario, no un nombre para mostrar del administrador |

Esta operación nunca aplica **`state`.** Un valor `state` en el cuerpo se omite para ambas funciones, por lo que el PATCH no puede activar, suspender ni desactivar un usuario. El único protector es que un usuario eliminado no se puede actualizar (HTTP 400 `OBJECT_DOESNT_EXIST` &quot;El usuario eliminado no se puede actualizar&quot;). No utilice PATCH para los cambios del ciclo de vida.

### Campos editables de alumno frente a administrador

El PATCH de administrador **no es un superconjunto** de PATCH de alumnos. Cada función puede cambiar un conjunto diferente de campos.

| Contexto | Comportamiento |
| --- | --- |
| El ID de ruta del alumno no es automático | Rechazado con HTTP 401 `UNAUTHORIZED_ACCESS`, &quot;El usuario que ha iniciado sesión no es el mismo que el usuario solicitado&quot;. |
| Preferencias básicas del alumno | Los alumnos pueden actualizar bio, uiLocale, contentLocale, timeZoneCode, enrollOnClick y preferredResolution en sus propios perfiles |
| Campos de alumno/metadatos | Condicional al comportamiento de actualización automática apoyado por la cuenta; se pueden procesar de forma asincrónica. No te comprometas a que todos los campos activos se puedan editar para el alumno |
| Nombre del alumno/correo electrónico/funciones/responsable/estado y otros campos de lectura | El ejemplo general de la referencia de API no es una lista de campos aprobados; no te comprometas a que se puedan editar a través del PATCH del alumno |
| Administrador | Puede establecer **name**, **email**, **profile**, **preferredResolution**, **enrollOnClick**, **userUniqueId** (se omite de forma silenciosa cuando la característica de identificador único está desactivada), **fields** (solo campos habilitados para la cuenta; de lo contrario, `INCORRECT_FIELD_VALUE`; los valores se combinan por campo), **metadata** (reemplaza toda la asignación), **manager** (el administrador debe existir, no debe eliminarse y no debe ser el usuario; no se puede cambiar para usuarios registrados automáticamente, registrados externamente o raíz) ni **roles** (vea el párrafo siguiente). El PATCH de administración omite bio, uiLocale, contentLocale, timeZoneCode, avatarUrl, userType y state, y un atributo omitido no produce ningún error |

**Funciones en una solicitud.** Utilice los nombres de función `Admin`, `Author` y `Integration Admin` (la letra no es importante). Las etiquetas `Administrator` y `Integration Administrator` que aparecen en las respuestas no se aceptan en una solicitud: devuelven HTTP 400 con el título `Incorrect field value` y el mensaje &quot;Algunas de las funciones no existen y no se pueden establecer&quot;. Una lista `roles` no vacía **reemplaza** el conjunto de estas tres funciones, por lo que se quita una función que el usuario tiene y que se deja fuera de la lista. Enviar `Learner` no tiene ningún efecto. Al agregar `Manager`, se devuelve HTTP 400 con el mensaje &quot;No se puede agregar la función de administrador desde el campo de funciones&quot; y `Instructor` tampoco se puede agregar a través de este campo. El administrador solo se puede conceder o revocar para usuarios internos. Lea siempre primero las funciones actuales del usuario y envíe la lista completa que desee conservar.

Dejar un campo fuera o establecerlo en `null` no lo borra necesariamente. Después de actualizar una preferencia o un campo activo, vuelva a leer el perfil para confirmar el nuevo valor. Los cambios en los campos activos pueden tardar en aparecer.

**Correcto:** un recurso de usuario; verifique los valores escribibles deseados mediante una lectura autorizada adecuada. **Errores:** datos/id./cuerpo/ruta no coincidentes, correo electrónico/tipos/relaciones no válidos, identidad de alumno incorrecta, conflictos o campos activos no válidos, ámbito insuficiente, validación de la secuencia anterior o recarga de respuestas errónea tras el cambio. Si se produce un error al volver a cargar después de una escritura, vuelva a leer al usuario en lugar de volver a enviar un cambio de identidad a ciegas. Un correo electrónico duplicado o un identificador único, o caracteres no válidos en un campo activo, devuelven HTTP 400 `ERROR_GENERIC` con el mensaje &quot;El ID de correo electrónico o el UUID ya existen o los caracteres no válidos en los campos activos&quot;.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que compruebe Editar perfil, el estado de la cuenta, los campos obligatorios y el sistema que administra los valores.
3. No se necesita ningún cambio de autor. Confirme el resultado de la actualización antes de reproducir un cambio de perfil.

### Ejemplos

#### Actualizar el perfil de alumno de prueba

**Antes de realizar la prueba:** Selecciona **Alumno** y autoriza con `learner:write`. Ejecute `GET /user` con acceso de lectura del alumno para el mismo alumno que inició sesión. Reemplace `48213` en la ruta de acceso y `data.id` con el identificador de esa llamada.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "bio": "Learning Manager test profile"
    }
  }
}
```

**Compruebe el resultado:** Vuelva a leer el perfil del alumno para confirmar la biografía.

#### Actualizar un campo definido por cuenta en un usuario de prueba

**Antes de realizar la prueba:** Selecciona **Administrador** y autoriza con `admin:write`. Utilice un usuario de prueba. Pregunte al administrador qué campos activos están habilitados en **Administrador > Usuarios** y qué valores aceptan. Reemplace `48213` en ambos lugares por el id. del usuario de prueba y reemplace `<enabledFieldName>` y `<value>` por un nombre de campo habilitado y un valor permitido. Un campo no habilitado para la cuenta devuelve `INCORRECT_FIELD_VALUE`.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "fields": {
        "<enabledFieldName>": "<value>"
      }
    }
  }
}
```

**Compruebe el resultado:** Vuelva a leer al usuario con `GET /users/{id}` para confirmar el valor del campo. Los cambios en los campos activos pueden tardar en aparecer.

## Extremo 9

**GET /users/{id}/enrollments**

Enumere las inscripciones de instancias de objetos de aprendizaje de un usuario especificado mediante una lectura administrativa. Un token de alumno no puede utilizar este extremo aunque el ID de ruta sea el suyo propio.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | No admitido | No aplicable |
| Administrador | administrador:read | 500 rph |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta/cadena | Opcional | Administrador | Recursos relacionados que se devuelven con cada inscripción, como `learningObject` y `loInstance` |
| `id` | ruta/cadena | Obligatorio | Administrador | El ID del usuario cuyas inscripciones se solicitan, sujeto a permisos. |
| `page[cursor]` | consulta/cadena | Opcional | Administrador | Cursor devuelto por la página anterior |
| `page[limit]` | consulta / entero | Opcional; `10` | Administrador | Número máximo de registros que se mostrarán por página. La referencia de API establece un máximo de 10; se pueden aceptar hasta 100 si no se usa `include` |
| `filter.loTypes` | consulta/matriz | Opcional; `"course"` | Administrador | Filtro basado en el tipo de objeto de aprendizaje. Permitido: `course`, `learningProgram`, `jobAid`, `certification` |
| `filter.states` | consulta/cadena | Opcional | Administrador | Seleccione Activo para obtener solo las inscripciones activas. Permitido: `active` |
| `sort` | consulta/cadena | Opcional; `"dateEnrolled"` | Administrador | Tipo de ordenación que se aplicará a los resultados. Permitido: `dateEnrolled`, `-dateEnrolled` |

### Filtros y semántica de resultados

- filter.loTypes tiene como valor predeterminado **course**, no todos los tipos de aprendizaje en los que se inscribió. Solicite explícitamente el curso, el programa de aprendizaje, la certificación y la ayuda de trabajo cuando ese sea el ámbito de notificación previsto.
- El valor filter.states publicado es **active**. No es un filtro general que acepta todos los estados de respuesta de inscripción, como COMPLETED o STARTED. Restringe solo las inscripciones a los cursos.
- sort admite dateEnrolled y -dateEnrolled; el valor predeterminado es ascendente. Esto es independiente de la clasificación de la insignia/logro de la aptitud en la fecha.
- La continuación del cursor debe conservar el mismo usuario, los tipos de objeto de aprendizaje, los filtros, la inclusión y la ordenación. No es una fuente de inscripción incremental duradera.
- learningObject y loInstance son útiles para etiquetas de informe/contexto de instancia. El recurso de inscripción puede exponer el progreso y la vinculación de grados; esto no autoriza las escrituras arbitrarias en esos campos.

**Lo que la lista deja fuera de manera predeterminada.** La lista muestra las inscripciones directas de un usuario. No incluye cursos que el usuario solo realiza como parte de un programa de aprendizaje o inscripción de certificación, ni programas de aprendizaje anidados dentro de otro programa de aprendizaje. Las inscripciones adicionales que tiene un usuario en otras instancias del mismo curso (creadas con `allowMultiEnrollment=true`) no forman parte de esta lista predeterminada. Mantenga los ID de inscripción devueltos cuando los cree y lea cada uno por ID (consulte Inscripciones múltiples en un curso en el punto final 10). La API genera filas de ayudas de trabajo: siempre muestran COMPLETADO, 100% de progreso y aprobado. La inscripción `state` también puede ser `OTHER` para un estado que no tiene ningún valor enumerado.

**Correcto:** matriz learningObjectInstanceEnrollment, recursos opcionales incluidos y metadatos/vínculos de continuación. No contraiga varias inscripciones de instancias en una sola fila únicamente mediante el ID de objeto de aprendizaje. **Errores:** ámbito del alumno, usuario de destino no disponible, valores permitidos no válidos/página/inclusión, cuenta incorrecta y errores de carga/visibilidad. Un conjunto correcto vacío no es una prueba de que el usuario no tiene historial de aprendizaje fuera del ámbito de tipo o estado solicitado.

Utilice solo los parámetros publicados en esta guía, a menos que se admitan por separado.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme al alumno y la instancia del curso o programa de aprendizaje previstos, y al autor que confirme la disponibilidad del contenido o la instancia.
3. Compruebe los tipos de objetos de aprendizaje solicitados; course es el valor predeterminado.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled&include=learningObject,loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 10

**POST /users/{id}/enrollments**

Inscriba de forma administrativa al usuario de destino en una instancia de objeto de aprendizaje. Esta operación no es el flujo de trabajo de inscripción automática del alumno documentado por separado.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | No admitido | No aplicable |
| Administrador | administrador:write | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | ruta/cadena | Obligatorio | Administrador | El ID del usuario que se va a inscribir, sujeto a los permisos. |
| `loId` | consulta/cadena | Obligatorio | Administrador | El ID del objeto de aprendizaje, sujeto a permisos. |
| `loInstanceId` | consulta/cadena | Obligatorio | Administrador | El ID de la instancia del objeto de aprendizaje. |
| `allowMultiEnrollment` | query / boolean | Obligatorio | Administrador | Si se permite una inscripción adicional cuando se aplica la inscripción múltiple. El valor predeterminado es false. Enviarlo de forma explícita |

### Forma de solicitud obligatoria

| Entrada | Regla |
| --- | --- |
| ID de ruta | ID de usuario de ALM de destino |
| Consulta loId | ID de objeto de aprendizaje público obligatorio |
| Consulta loInstanceId | Instancia requerida que pertenece a ese objeto de aprendizaje |
| Consulta allowMultiEnrollment | Se publica según sea necesario con el valor predeterminado false; envíalo explícitamente. Se aplica a los cursos y no omite la política de cuentas |
| Cuerpo de la solicitud | No se ha publicado ningún cuerpo JSON |

La API valida que el objeto de aprendizaje y la instancia se corresponden antes de enviarlos por curso/aprendizaje/programa/certificación/tipo de ayuda de trabajo. Los ID de usuario devueltos por las lecturas de contenido/instancia no son un ID de módulo vacío ni una instancia predeterminada supuesta. La gestión de inscripciones múltiples es específica del curso en la API; no suponga que la configuración allowMultiEnrollment omite la directiva o se aplica de manera idéntica a todos los tipos de objetos de aprendizaje.

### Dependencias y resultados

Antes de asignar el aprendizaje, confirme el alumno, el contenido y la instancia seleccionada. Las reglas de la cuenta, los puestos, las fechas, las aprobaciones, los requisitos previos y el acceso de pago pueden afectar al resultado. Lea el estado de inscripción devuelto y siga el flujo de trabajo de administrador admitido para la asignación prevista. No se puede inscribir a un usuario eliminado.

**Correcto:** un recurso de inscripción para el usuario o la instancia de destino. La referencia de API pública enumera 200; no se supone que todas las operaciones de creación devuelven 201. Para un curso con una inscripción ya válida, la API puede devolver esa inscripción existente incluso cuando el paso de inscripción informa de un error, de modo que 200 no es la prueba de que se haya creado una inscripción completamente nueva durante esta solicitud.

**Errores:** emparejamiento de objeto de aprendizaje/instancia no válido, campos de consulta que faltan, usuario/instancia/objeto de aprendizaje no disponible, rol no compatible y errores de directiva de inscripción. El servicio puede asignar las condiciones de inscripción, plazo y licencia en errores de solicitud; inspeccionar diagnósticos reales en lugar de inventar un estado universal para cada error.

**Seguridad de reintento:** compruebe la inscripción exacta de usuario/objeto de aprendizaje/instancia después de agotar el tiempo de espera. No habilite accidentalmente la inscripción múltiple ni cree asignaciones repetidas a través de un bucle de reintento sin límites.

### Varias inscripciones en un curso

Un curso puede permitir que un alumno realice más de una inscripción: una **inscripción principal** e **inscripciones adicionales** en otras instancias del mismo curso. Esto se aplica solo a los cursos. La inscripción múltiple debe estar activada para la cuenta y para el curso. La guía del desarrollador de objetos de aprendizaje describe las reglas con más detalle.

Solo se crea una inscripción adicional cuando se cumplen todas estas condiciones:

1. El alumno ya tiene una inscripción principal activa en una instancia diferente del curso.
2. El curso permite la inscripción múltiple.
3. La solicitud envía `allowMultiEnrollment=true`. Con el valor predeterminado `false`, se rechaza la solicitud.
4. El alumno aún no se ha inscrito en la instancia solicitada.
5. La nueva inscripción se activará inmediatamente. Se rechaza una solicitud que incluya al alumno en una lista de espera o en estado de aprobación.

| Las inscripciones del alumno en el curso. | `allowMultiEnrollment` | Resultado |
| --- | --- | --- |
| Ninguno | Cualquiera | La inscripción se crea como la inscripción principal |
| Una inscripción en la instancia solicitada, en cualquier estado | Cualquiera | Una respuesta de éxito con esa inscripción existente. No se crea nada |
| Inscripción primaria activa en otra instancia y el curso permite la inscripción múltiple | `true` | Se crea una inscripción adicional |
| Inscripción primaria en otra instancia y el curso permite la inscripción múltiple | `false` | HTTP 400, `errorId` `ERROR_LEARNER_ALREADY_ENROLLED` |
| La inscripción primaria en otra instancia y el curso no permite la inscripción múltiple | Cualquiera | HTTP 400, `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME` |
| La inscripción primaria en otra instancia que no está activa y el curso permite la inscripción múltiple | `true` | HTTP 400, `errorId` `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` |

Estos errores utilizan el título `Creation failed. Check inputs.`, el `errorId` mostrado y un mensaje en `source.info`: `Course doesn't support Multi enrollments` para `ERROR_CRS_DOESNT_SUPPORT_ME`, `Learner is already enrolled into this instance` para `ERROR_LEARNER_ALREADY_ENROLLED` y `Learner is already enrolled into another instance` para `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`. Una solicitud que no puede crear una inscripción adicional porque no estaría activa devuelve inmediatamente el mismo título con el mensaje `Given (Course, Learning Path OR Certification) is not available for enrollment.` y no `errorId`.

**Leer y quitar inscripciones adicionales.** La lista predeterminada (Extremo 9) devuelve sólo inscripciones principales, así que mantenga el Id. de inscripción que devuelve la solicitud de creación y léalo con el Extremo 12. `DELETE` (Extremo 11) utiliza la instancia en el ID de inscripción. Si se elimina una inscripción adicional, se mantiene la inscripción en la enseñanza primaria. Si se elimina la inscripción principal mientras existen inscripciones adicionales, se promociona una de ellas a primaria, por lo que debe enumerar de nuevo las inscripciones del alumno y reemplazar los ID que almacene.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que compruebe la inscripción del alumno, las licencias de instancias, las fechas límite y cualquier flujo de trabajo de aprobación.
3. Pida al autor que compruebe la publicación, el tipo de inscripción, los requisitos previos y la instancia deseada.

### Ejemplos

#### Inscribir a un alumno de prueba en una instancia de curso

**Antes de realizar la prueba:** Selecciona **Administrador** y autoriza con `admin:write`. Obtenga el ID del alumno de prueba y el ID del curso de la misma cuenta. Lea el curso con `include=instances` y use un identificador de instancia devuelto para ese curso. Pida al administrador o al autor que confirmen que la instancia acepta la inscripción y que se puede asignar al alumno. Mantener `allowMultiEnrollment=false` para una inscripción inicial.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_81401&allowMultiEnrollment=false
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud:** Ninguno. Introduzca la ruta de acceso y los valores de consulta en los campos correspondientes de la referencia de API.

**Compruebe el resultado:** Compruebe la inscripción y la instancia devueltas. Utilice el ID de inscripción de la respuesta, no un ID ensamblado a partir del ejemplo.

## Extremo 11

**DELETE /users/{id}/enrollments/{enrollmentId}**

Dar de baja administrativamente al usuario de destino de la inscripción especificada. No elimina el usuario ni el objeto de aprendizaje.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | No admitido | No aplicable |
| Administrador | administrador:write | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | ruta/cadena | Obligatorio | Administrador | El ID del usuario cuya inscripción se va a eliminar, sujeto a permisos. |
| `enrollmentId` | ruta/cadena | Obligatorio | Administrador | El ID de inscripción que se va a eliminar |

### Reglas de propiedad y tipo de objeto de aprendizaje

El ID de usuario de la ruta debe coincidir con el usuario asociado al identificador de inscripción. No se acepta una inscripción válida de otro usuario simplemente porque el autor de la llamada sea un administrador; la API devuelve USER\_MISMATCH. Conserva el ID de inscripción devuelto por ALM y valida el destino de la aplicación antes de la eliminación.

La API admite la desinscripción de cursos, programas de aprendizaje y certificaciones. **La desinscripción de la ayuda de trabajo se rechaza explícitamente como BAD\_REQUEST**, a pesar de que jobAid es un tipo admitido en algunas rutas de lectura/creación de inscripción. No describa todos los tipos de inscripción como eliminables simétricamente.

**Correcto:** la API devuelve un cuerpo de respuesta vacío (la referencia pública muestra 200). No se requiere un objeto de datos JSON o se supone que esta operación comparte el estado explícito 204 del DELETE /users/{id}.

Confirme la cuenta, el alumno y la inscripción exacta antes de anular la inscripción. Utilizar un curso, un programa de aprendizaje o un objetivo de certificación admitidos; la desinscripción de ayudas de trabajo no se admite aquí. La anulación de la inscripción no garantiza la eliminación de todo el historial de aprendizaje. Después de un tiempo de espera ambiguo, compruebe el estado de inscripción actual mediante una lectura administrativa autorizada antes de volver a reproducir. Si el registro ya está ausente o no está disponible, clasifique ese resultado deliberadamente en lugar de volver a intentarlo continuamente.

**Más de una inscripción en el curso.** La instancia del ID de inscripción selecciona lo que se elimina. Si se elimina una inscripción adicional, la inscripción en la enseñanza primaria y las demás inscripciones adicionales seguirán su curso. Si se elimina la inscripción en la enseñanza primaria mientras existen inscripciones adicionales, una de ellas se convierte en primaria; muestre de nuevo las inscripciones del alumno y sustituya los ID que almacene. Consulte Extremo 10.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme la inscripción de alumnos exacta y la acción de darse de baja permitida.
3. No cambie el contenido para solucionar un ID de inscripción incorrecto o la eliminación de ayudas de trabajo no admitidas.

### Ejemplos

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 12

**GET /users/{id}/enrollments/{enrollmentId}**

Lea la inscripción de un usuario de destino específico en el contexto administrativo. Esta no es una lectura de perfil de usuario ni una solicitud para todas las instancias de un curso.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | No admitido | No aplicable |
| Administrador | administrador:read | 500 rph |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta/cadena | Opcional | Administrador | Recursos relacionados para devolver con la inscripción, como `learningObject` y `loInstance` |
| `id` | ruta/cadena | Obligatorio | Administrador | El ID del usuario cuya inscripción se solicita, sujeto a permisos. |
| `enrollmentId` | ruta/cadena | Obligatorio | Administrador | El ID de inscripción para el que se solicita la información. |

### Interpretación y comprobaciones

Utilice un ID de inscripción devuelto para el usuario de destino. Se aplican cheques de propiedad/cuenta; un error de coincidencia de usuario/inscripción es un error, no una búsqueda de la inscripción en un usuario diferente. Incluya learningObject y loInstance cuando el consumidor necesite el título del curso y la identidad de la instancia.

**Correcto:** un recurso learningObjectInstanceEnrollment en los datos, más los datos relacionados seleccionados. los campos de estado, puntuación, progressPercent, fechas y pass/grade pueden depender del tipo o del flujo de trabajo. lastAccessDate es la fecha de finalización de acceso al contenido de los cursos, no la &quot;última vista&quot;.

**Errores:** contexto de alumno/administrador insuficiente, inscripción/usuario no disponible, falta de coincidencia de propiedad, identificadores no válidos o con formato incorrecto, e inclusiones profundas no válidas. No suponga que un registro que falta siempre produce 404 o que todos los campos obligatorios marcados no son nulos.

Para varias inscripciones, lea el ID de inscripción devuelto específico en lugar de sustituir una inscripción principal en caché o derivar un ID de objeto de aprendizaje y números de usuario.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme que la inscripción pertenece al alumno de destino y a la instancia seleccionada.
3. Pida al autor que compruebe la disponibilidad del contenido/las instancias solo cuando el error identifique ese contenido.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213?include=learningObject,loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 13

**PATCH /users/{id}/enrollments/{enrollmentId}**

Actualice la **fecha de finalización de acceso a contenido de la inscripción de cursos**. Esta no es una API genérica de edición de estado de inscripción, puntuación, progreso, finalización o fecha límite.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | No admitido | No aplicable |
| Administrador | administrador:write | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | ruta/cadena | Obligatorio | Administrador | El ID del usuario cuya inscripción se está actualizando, sujeto a permisos. |
| `enrollmentId` | ruta/cadena | Obligatorio | Administrador | El ID de inscripción que se actualizará |

### Carga útil y cambio admitido

| Ubicación | Requisito |
| --- | --- |
| datos | Objeto JSON:API-style requerido |
| data.type | learningObjectInstanceEnrollment |
| data.id | Obligatorio; usar el mismo ID de inscripción que la URL |
| data.attributes.lastAccessDate | Marca de tiempo ISO 8601 no vacía necesaria |
| Límite superior | **2038-01-19T03:14:07.000Z**, ambos incluidos |

La API valida la marca de tiempo y el límite superior, comprueba el usuario codificado por la inscripción de URL de destino y actualiza la fecha de acceso al contenido del curso. Rechaza las actualizaciones de **learningProgram, certificación y jobAid**. No establece una API general para cambiar los campos progressPercent, state, score, dateCompleted, completedDeadline u otros campos legibles.

Utilice el ID de inscripción real devuelto por ALM y coloque el mismo ID en la URL y en el cuerpo. Compruebe este par en la aplicación antes de cambiar la fecha de acceso para que la solicitud se dirija a la inscripción de alumno prevista.

La API no requiere que la fecha sea posterior. Comprueba únicamente que el valor no sea una marca de tiempo ISO 8601 vacía que no supere el límite superior, por lo que debe aplicar su propia política empresarial antes de acortar o ampliar el acceso.

**Correcto:** volvió a cargar el recurso de inscripción. **Errores típicos:** datos/id/fecha no disponibles, marca de tiempo no válida, fecha por encima del máximo de 2038, discrepancia entre el usuario de la ruta, destino no del curso, inscripción no disponible, función incorrecta o actualización/recarga incorrecta. Un tiempo de espera ambiguo necesita comprobaciones de resultados antes de que se escriba otra ventana de acceso.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme la inscripción en el curso y la fecha de finalización de acceso al contenido aprobada.
3. No es necesario cambiar el contenido del autor para una marca de tiempo no válida, un identificador que no coincide o un tipo de destino no admitido.

### Ejemplos

#### Actualizar la fecha de finalización de acceso en una inscripción de curso

**Antes de realizar la prueba:** Selecciona **Administrador** y autoriza con `admin:write`. Usar `GET /users/{id}/enrollments?filter.loTypes=course` con acceso de lectura de administrador. Reemplace `48213` por ese id. de usuario de prueba y use el id. de inscripción devuelto tanto en la dirección URL como en `data.id`. Reemplace la fecha por la fecha de finalización de acceso aprobada en UTC, a más tardar `2038-01-19T03:14:07.000Z`.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "data": {
    "id": "course:77341_81401_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "lastAccessDate": "2027-12-31T23:59:59.000Z"
    }
  }
}
```

**Compruebe el resultado:** Vuelva a leer la misma inscripción y compruebe `lastAccessDate`. Esto no cambia la finalización ni el progreso.

## Extremo 14

**POST /users/{id}/userRedeemGamificationPoints**

Registre los puntos que se van a canjear para el usuario de destino mediante una escritura administrativa. No es un punto final para la concesión de puntos ganados, la compra de una recompensa, o la configuración de cada total de puntos directamente.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | No admitido | No aplicable |
| Administrador | administrador:write | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | ruta/cadena | Obligatorio | Administrador | El ID del usuario cuyos puntos se canjean, sujeto a permisos. |

### Carga útil de JSON plana

| Propiedad | Requisito | Interpretación |
| --- | --- | --- |
| pointsToBeReamed | Valor numérico requerido, no nulo | Puntos solicitados para canje |

Proporcione un valor positivo de `pointsToBeRedeemed` aprobado por el flujo de trabajo de recompensas. Compruebe los registros de alumnos y recompensas antes del canje, gestione cualquier error de balance o política devuelto por ALM y no utilice esta solicitud para establecer o restablecer los puntos totales del usuario.

Guarda el diario de autorización, cumplimiento y canje de la recompensa en un servicio de confianza. Una acción de interfaz de usuario desencadenada por el alumno no debe convertirse en un proxy de token de administrador no autenticado. No reproducir nunca una redención a ciegas después de agotar el tiempo de espera: establecer si se aplicó antes de emitir otra solicitud.

**Éxito esperado:** no se devuelve ningún cuerpo de recurso; la referencia enumera 200. Acepte una respuesta vacía correcta real y, a continuación, confirme el canje con un recordatorio de lectura. **Errores:** función de alumno, cuerpo/valor no válido o ausente, usuario de destino no disponible y validación de puntos/cuenta. La actualización de un token de alumno no lo convierte en administrador :write.

**Si un alumno verificado recibe &quot;UserID no encontrado&quot;:** HTTP 400 con `OBJECT_DOESNT_EXIST` y `source.info` de &quot;UserID no encontrado&quot;. Puede ocurrir incluso cuando `GET /users/{id}` confirma un usuario ACTIVO con `gamificationEnabled=true` y suficientes puntos disponibles. Detecte el error exacto y envíelo como un problema de servicio. No trate el mensaje como prueba de que el usuario no existe, cambie un ID ya verificado como primera corrección o presente el ejemplo siguiente como una validación correcta garantizada. La causa precisa debe ser investigada por el Soporte de Adobe.

### Resolver un error de solicitud

1. **Usuario verificado rechazado con &quot;UserID no encontrado&quot;** (Propietario: Desarrollador): capture el estado HTTP, el cuerpo/código de respuesta exacto, el método y la ruta de la solicitud, la región de la cuenta, la hora de la solicitud y el identificador de la solicitud si se devuelve. Censurar tokens de portador y datos personales. Remite esta evidencia antes de cambiar un ID de usuario ya verificado.
2. **Comprobación y escalación de cuentas** (Propietario: Administrador): confirme el mismo usuario en Usuarios y compruebe la habilitación de interacción, el ámbito aplicable, la elegibilidad y los puntos disponibles. Si ya se han comprobado o el rechazo persiste, póngase en contacto con el servicio de soporte técnico de Adobe como problema del servicio; no sustituya a otro alumno simplemente para evitar el error.
3. **Otros errores de solicitud** (Propietario: Desarrollador; Administrador de integración para permisos): siga [Solucionar errores](#troubleshoot-errors) y compruebe el cuerpo, el extremo, la región y el permiso `admin:write` antes de volver a intentarlo. Un autor no puede corregir los permisos de token o este rechazo de búsqueda de usuario.
4. **Leer antes de reproducir** (Propietario: Desarrollador y administrador): lee al mismo usuario y consulta el diario de recompensas y canjes. Compare los totales de puntos con los valores registrados antes de la solicitud. Confirme si se ha producido algún canje antes de volver a enviarlo.

### Ejemplos

#### Grabar un canje de puntos de prueba

**Antes de realizar la prueba:** Selecciona **Administrador** y autoriza con `admin:write`. Reemplace `48213` por un alumno de prueba elegible de la misma cuenta. Lee `GET /users/{id}` con acceso de lectura del administrador y registra el estado del usuario, la elegibilidad de interacción y los totales de puntos. Pida al administrador que confirme la configuración del premio, el ámbito de interacción aplicable y los puntos disponibles suficientes. Utilice un número entero positivo que el alumno pueda canjear. Una solicitud válida puede seguir encontrando el rechazo de usuario verificado descrito anteriormente.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/userRedeemGamificationPoints
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "pointsToBeRedeemed": 10
}
```

**Compruebe el resultado:** Una respuesta correcta puede estar vacía. Vuelva a leer `GET /users/{id}` con acceso de lectura de administrador y compare `pointsEarned` y `pointsRedeemed` con los valores grabados. Confirme el asiento de recompensa/canje con el administrador. Si se produce el rechazo del usuario verificado, capture y escale; no notifique un canje completado ni repita la solicitud sin comprobar el resultado.

## Extremo 15

**GET /users/{userId}/learningObjects/{loId}/userBadges**

Leer las insignias obtenidas por un usuario especificado mediante un objeto de aprendizaje. Esta es una lectura administrativa, no una vista previa de la insignia configurada ni método abreviado de autoservicio del alumno.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | No admitido | No aplicable |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta/cadena | Opcional | Administrador | Recursos relacionados para devolver con cada insignia, como `badge`, `learner` y `model` |
| `page[limit]` | consulta / entero | Opcional; `10` | Administrador | Número máximo de registros que se mostrarán por página. La referencia de API establece un máximo de 10; se pueden aceptar hasta 100 si no se usa `include` |
| `page[cursor]` | consulta/cadena | Opcional | Administrador | Cursor devuelto por la página anterior |
| `sort` | consulta/cadena | Opcional; `"dateAchieved"` | Administrador | Tipo de ordenación que se aplicará a los resultados. Permitido: `dateAchieved`, `-dateAchieved` |
| `userId` | ruta/cadena | Obligatorio | Administrador | El ID del usuario cuyas insignias se solicitan |
| `loId` | ruta/cadena | Obligatorio | Administrador | El id. del objeto de aprendizaje **con su tipo prefix**, por ejemplo `course:77341` (también `learningProgram:<id>` y `certification:<id>`). Un id. sin el prefijo o un id. `jobAid:` devuelve HTTP 400 |

### Dependencias y respuesta

Utilice el ID de usuario de cuenta y el identificador de objeto de aprendizaje correctos devueltos por la API de contenido, incluido su prefijo de tipo. El usuario de destino se valida: un usuario no válido devuelve HTTP 400 &quot;invalid userId&quot; en lugar de un éxito vacío.

**Correcto:** matriz de datos userBadge, opcionalmente con insignia, alumno y recursos de modelo vinculados. **Cuando el usuario no tiene ninguna asignación para el objeto de aprendizaje, la API devuelve HTTP 400 con el mensaje &quot;No existe ninguna insignia de usuario para la combinación de usuario y objeto de aprendizaje dada&quot;, no una lista vacía.** Se devuelve el mismo mensaje para un id. desnudo o `jobAid:`, así que compruebe primero el formato del id. No incluya &quot;sin asignación&quot; en &quot;el curso no se ha completado&quot;, porque la finalización y la configuración/emisión de insignias son hechos independientes.

La función de administrador publica la paginación del cursor, no la página\[desplazamiento]. No hay ningún filtro de ID aquí. Solicitar sort=-dateSe ha obtenido el resultado más reciente, si procede. Lote una población de usuarios deliberadamente y las solicitudes de espacio; en esta operación no hay ninguna llamada de insignia de varios usuarios en toda la organización.

**Errores/advertencias:** token de alumno (incluso el propio usuario), usuario no válido, identificador incorrecto de cuenta/objeto de aprendizaje, valores no válidos de inclusión/ordenación/página, errores de carga de recursos y un usuario sin asignación para el objeto de aprendizaje. La ausencia de insignias no proporciona una nueva capacidad de API para emitir una. El JSON de aserción no es una exportación de imagen hecha un bake/PDF.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme el alumno y la insignia en las insignias, y al autor que confirme la configuración correcta de la instancia y el logro del curso.
3. Confirmar la finalización real; un premio devuelto no es lo mismo que una insignia configurada.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/learningObjects/course:77341/userBadges?include=badge,model&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 16

**POST /users/{userId}/moduleResetPost**

Restablecer/cerrar un intento de módulo de curso de un alumno o realizar un restablecimiento del módulo administrativo, según la función. Se trata de un cambio de progreso aunque la declaración de ámbito publicada incluya ámbitos de lectura.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:write, alumno:read | 20 rpm |
| Administrador | administrador:read, administrador:write | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `loId` | consulta/cadena | Obligatorio | Ambos | ID de objeto de aprendizaje para el que es necesario restablecer el módulo |
| `loResourceId` | consulta/cadena | Obligatorio | Ambos | loResource id para el que es necesario restablecer el módulo |
| `userId` | ruta/cadena | Obligatorio | Ambos | ID de usuario para el que se requiere el reinicio del módulo en el objeto de aprendizaje |
| `i_qp_reset` | query / boolean | Obligatorio para solicitudes de alumnos (ver a continuación) | Administración | Si es true, cerrará el intento actual y creará un nuevo intento. i\_qp\_started\_time se utilizará como hora de finalización del intento actual y hora de inicio del nuevo intento. |
| `i_qp_started_time` | consulta / entero | Obligatorio para solicitudes de alumnos (ver a continuación) | Administración | Valor de tiempo de época en segundos |
| `close` | query / boolean | Obligatorio para solicitudes de alumnos (ver a continuación) | Administración | Si es true, cerrará el intento actual y establecerá el i\_qp\_started\_time como la hora de cierre del intento actual. No se creará ningún intento nuevo. Tenga en cuenta que si i\_qp\_reset y close están establecidos en true, close tendrá prioridad, lo que significa que el intento actual se cerrará con el i\_qp\_started\_time como hora de finalización, pero no se creará un nuevo intento. |

### Requisitos previos compartidos

loId y loResourceId son necesarios. La API valida que los identificadores de objeto de aprendizaje/recurso corresponden y acepta **course** únicamente; se rechazan los objetivos learningProgram, certification y jobAid. Utilice el identificador de `learningObjectResource` devuelto para la instancia de curso prevista, por ejemplo `course:77341_81401_3532430_1`. Su objeto `resource` relacionado puede tener un identificador que termine en `_resource`; ese objeto relacionado no es `loResourceId` para esta solicitud. Haga coincidir la relación de instancia y recurso en la respuesta del curso-detalle en lugar de crear un ID a partir de los números de módulo.

### Controles de intento de alumno

| Campo de consulta | Descripción publicada | Requisitos del alumno |
| --- | --- | --- |
| i\_qp\_reset | Cerrar el intento actual e iniciar uno nuevo cuando sea verdadero | Obligatorio en la práctica (no debe estar vacío), aunque la referencia de API lo marca como opcional. Un valor que falta devuelve BAD\_REQUEST &quot;Valor i_qp_reset no válido&quot; |
| i\_qp\_started\_time | Marca de tiempo de época **en segundos** | Obligatorio en la práctica, aunque marcado como opcional en la referencia de API. Un valor que falta devuelve BAD_REQUEST &quot;Valor de i_qp_started_time no válido&quot; |
| cerrar | Cerrar el intento actual sin crear otro | Obligatorio en la práctica, aunque marcado como opcional en la referencia de API. Un valor que falta devuelve BAD_REQUEST &quot;Valor de i_qp_close no válido&quot;. Tiene prioridad cuando tanto close como i_qp_reset son true |

Envíe los tres controles de alumno mediante los nombres de consulta pública `i_qp_reset`, `i_qp_started_time` y `close`. Un error puede hacer referencia a `i_qp_close`, pero el parámetro de consulta publicado es `close`, no `i_qp_close`. Estos controles no se publican para solicitudes de administrador.

La ruta de acceso del alumno `userId` debe ser el alumno que inició sesión; de lo contrario, la API devuelve BAD\_REQUEST &quot;ID de usuario no válido&quot;. La API también requiere un registro de curso válido para el recurso y devuelve &quot;No se ha encontrado registro para el objeto loResource especificado&quot; cuando no hay ninguno. No invente una marca de tiempo, use milisegundos por accidente o llame a reset como una forma de evitar las reglas de intento, bloqueo o contenido.

### Restablecimiento administrativo

Las solicitudes de administrador solo publican loId, loResourceId y userId. La referencia de API indica que un restablecimiento del administrador solo se aplica cuando se desactivan varios intentos para el curso o se agotan todos los intentos, y que se acredita un intento adicional al alumno. Pida al administrador o al autor que confirmen la configuración del intento de curso antes de confiar en ella.

La API comprueba estas condiciones en orden y devuelve:

| Condición | Error |
| --- | --- |
| El usuario no tiene ninguna inscripción en el curso. | `FIELD_TYPE_INCORRECT` (`UNENROLLED_COURSE`) |
| El ID y la versión del módulo no están en la lista de módulos actual del curso | `FIELD_TYPE_INCORRECT` (`COURSE_MODULE_MISMATCH`) |
| La inscripción en el curso pertenece a un programa de aprendizaje o una certificación | `BAD_REQUEST` (`MODULE_RESET_NON_EXCLUSIVE_COURSE`) |

Un curso que se puede utilizar en la interfaz de usuario no se puede restablecer necesariamente a través de esta ruta. La disponibilidad de restablecimiento depende de la configuración del curso, la inscripción, el módulo y la cuenta. Pida al administrador o al autor que confirmen las opciones de restablecimiento e intento para el alumno deseado. Utilice el flujo de trabajo permitido y resuelva cualquier mensaje de directiva antes de volver a intentarlo.

**Respuesta:** el extremo devuelve el cuerpo sin formato del servicio de aprendizaje con HTTP 200, no un recurso de datos JSON:API. Sus tipos de medios declarados son `application/json;charset=UTF-8` y `application/vnd.api+json;charset=UTF-8`; el cuerpo sin formato puede ser JSON, un mensaje de error o estar vacío. No necesita `data` ni clasificarlo como `text/plain` únicamente porque el cuerpo se devuelve como texto. Lea el cuerpo de la respuesta, así como el estado: un reinicio que el servicio de aprendizaje rechace puede volver con su mensaje en el cuerpo. **Errores:** usuario incorrecto, faltan controles de alumno, registro, emparejamiento de recursos/curso no válido, módulo/versión incorrecto, curso sin inscribir, destino de no curso, restricción de curso de certificación o programa de aprendizaje, ámbito y restablecimiento de errores notificados por el servicio de aprendizaje. Un error causado por la entrada, como una discrepancia del usuario, es un error HTTP 400 que no se puede reintentar.

**Confirmar el resultado:** HTTP 200 por sí solo no prueba que se haya restablecido un intento o se haya quitado la finalización. Una respuesta del alumno puede ser metadatos de capacidad en lugar de un registro de progreso modificado. Por ejemplo, el siguiente cuerpo informa de `canReset=false`; no es evidencia de que se haya producido un reinicio. No inferir un significado no documentado para `attemptsRemaining=-1`.

```json
{
  "canReset": false,
  "canLaunch": true,
  "attemptsRemaining": -1,
  "statusCode": 0
}
```

Una solicitud de administrador también puede devolver HTTP 200 con un cuerpo vacío, mientras que el progreso del módulo y la inscripción no cambia. Registre la inscripción y el estado del módulo antes de la solicitud y, a continuación, lea la misma inscripción e inspeccione de nuevo el módulo/intento después. Se devolvió la comparación de `state`, `progressPercent` y `dateCompleted`, junto con el módulo o el estado de intento. Si el estado no cambia, no se confirma el restablecimiento; no informe de finalización basándose únicamente en el estado o reproduzca el restablecimiento automáticamente.

**Seguridad de reintento:** confirma el intento actual y el progreso después de cada solicitud de restablecimiento o cierre, incluida una respuesta correcta o vacía. La reproducción de una solicitud de restablecimiento/cierre puede alterar la secuencia de intentos. Utilice sus propios valores de alumno de prueba, curso e intento.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que compruebe la inscripción, la acción de restablecimiento disponible y la participación en el programa de aprendizaje/certificación.
3. Pida al autor que compruebe la versión del módulo y la configuración de reinicio o intento múltiple.

### Ejemplos

#### Restablecer un intento de alumno de prueba

**Antes de realizar la prueba:** Selecciona **Alumno** y autoriza el flujo de trabajo de restablecimiento aprobado. Utilice el ID de alumno de prueba que ha iniciado sesión, el ID de curso y su ID de `learningObjectResource` actual de la instancia de curso prevista. Pida al autor que confirme que existe un intento de prueba y que se permite el restablecimiento. Reemplace `{attemptTimeInSeconds}` por el tiempo de restablecimiento real en segundos desde el 1 de enero de 1970, no por milisegundos. En este ejemplo, escriba `true` para `i_qp_reset` y `false` para `close`.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/moduleResetPost?loId=course:77341&loResourceId=course:77341_81401_3532430_1&i_qp_reset=true&i_qp_started_time={attemptTimeInSeconds}&close=false
Authorization: Bearer <authorized-learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud:** Ninguno. Introduzca la ruta de acceso y los valores de consulta en los campos correspondientes de la referencia de API.

**Compruebe el resultado:** Lea `GET /enrollments/{id}` para la misma inscripción de alumno que ha iniciado sesión y compruebe el módulo/intento en el reproductor de alumnos. Compare el resultado con el estado registrado antes de la solicitud. HTTP 200 o `canLaunch=true` no establece un restablecimiento; una respuesta con `canReset=false` no se debe presentar como finalización de restablecimiento.

#### Restablecer un módulo como administrador

**Antes de realizar la prueba:** Selecciona **Administrador** y autoriza el flujo de trabajo de restablecimiento aprobado. Utilice el ID de alumno de prueba inscrito y el ID de recurso actual para el curso y la instancia. Pida al administrador y al autor que confirmen que la inscripción del curso no forma parte de un programa de aprendizaje o certificación y que el módulo es el que desea restablecer. No envíe los campos de intento de alumno para este ejemplo.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/moduleResetPost?loId=course:77341&loResourceId=course:77341_81401_3532430_1
Authorization: Bearer <authorized-admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud:** Ninguno. Introduzca la ruta de acceso y los valores de consulta en los campos correspondientes de la referencia de API.

**Compruebe el resultado:** Lea `GET /users/{id}/enrollments/{enrollmentId}` con acceso de lectura de administrador para el alumno y la inscripción exactos. Compruebe el estado del módulo o intento, así como los valores de inscripción `state`, `progressPercent` y `dateCompleted`, donde se devolvió. Un cuerpo HTTP 200 vacío puede acompañar al progreso sin cambios. Si no se confirma ningún cambio, solicite al administrador y al autor que revisen la opción de restablecimiento antes de repetir la solicitud.

## Extremo 17

**GET /users/{userId}/skillInterests**

Lea los intereses de aptitudes del usuario de destino para una taxonomía de intereses seleccionada explícitamente. Un interés significa que el alumno está interesado en una aptitud, no en que la haya alcanzado.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 15 rpm |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta/cadena | Opcional | Ambos | Recursos relacionados para devolver con cada interés, como `skill` y `userSkills` |
| `page[offset]` | consulta / entero | Opcional; `0` | Ambos | Índice inicial de los registros que se mostrarán en la página |
| `page[limit]` | consulta / entero | Opcional; `10` | Ambos | Número máximo de registros que se mostrarán por página. La referencia de API establece un máximo de 10; se pueden aceptar hasta 100 si no se usa `include` |
| `sort` | consulta/cadena | Opcional; `"dateCreated"` | Ambos | Tipo de ordenación que se aplicará a los resultados. Permitido: `dateCreated`, `-dateCreated` |
| `userId` | ruta/cadena | Obligatorio | Ambos | El ID del usuario cuyos intereses se solicitan. |
| `filter.skillInterestTypes` | consulta/cadena | Obligatorio | Ambos | Elija un tipo de interés de aptitud. Se admiten AdminDefined y IndustryAlign. Permitido: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |

### Reglas de tipo y función obligatorias

filter.skillInterestTypes es **obligatorio**, incluso para una solicitud sin ningún otro filtro. Utilice los valores permitidos exactos **ADMIN\_DEFINED** o **INDUSTRY\_ALIGNED**, no las etiquetas en prosa AdminDefined/IndustryAlign.

Los alumnos pueden leer sus propios intereses; los administradores pueden leer los usuarios permitidos en la cuenta. Los intereses alineados con el sector requieren que se habilite esa función. Si no es así, la solicitud devuelve `BAD_REQUEST` con `EXTERNAL_SKILLS_UNSUPPORTED` (un error, no una lista vacía) y esta comprobación se produce antes de la autocomprobación del alumno. Una lista vacía significa que no se ha devuelto ningún interés del tipo seleccionado, pero que el alumno no tiene aptitudes ganadas.

### Incluye y paginación

Se publican las opciones de paginación offset y sort=dateCreated / -dateCreated. aptitud, usuario y usuarioLas aptitudes son relaciones. Para un interés definido por el administrador, las aptitudes de usuario pueden vincularse a registros reales de progreso/logro de aptitudes; no suponga que todos los intereses ya tienen uno o que los intereses alineados con el sector se resuelven exactamente con la misma estructura de habilidades.

**Correcto:** matriz userSkillInterest. **Errores:** falta o no es válido el tipo de interés requerido, la función no admitida, el alumno que solicita otro usuario, el usuario no disponible, inclusiones, página u ordenación no válidos y errores descendentes. Esta GET no añade ni elimina ningún interés; las API de aptitudes independientes no están incluidas en esta guía.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme el tipo de aptitud seleccionado y las funciones de cuenta disponibles.
3. Si necesita progreso de aptitudes ganadas, pida al autor que confirme las asignaciones de aptitudes/créditos y lea aptitudes de usuarios.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[offset]=0&page[limit]=10&sort=-dateCreated&include=skill,userSkills
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=INDUSTRY_ALIGNED&page[limit]=10
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 18

**GET /users/{userId}/userBadges**

Enumere los registros de insignias obtenidas de un usuario. Esto no devuelve el catálogo de insignias de cuenta ni los mosaicos de insignias bloqueados o no ganados.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 21 rpm |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta/cadena | Opcional | Ambos | Recursos relacionados para devolver con cada insignia, como `badge`, `learner` y `model` |
| `page[offset]` | consulta / entero | Opcional; `0` | Administración | Índice inicial de los registros que se mostrarán en la página |
| `page[limit]` | consulta / entero | Opcional; `10` | Ambos | Número máximo de registros que se mostrarán por página. La referencia de API establece un máximo de 10; se pueden aceptar hasta 100 si no se usa `include` |
| `sort` | consulta/cadena | Opcional; `"dateAchieved"` | Ambos | Tipo de ordenación que se aplicará a los resultados. Permitido: `dateAchieved`, `-dateAchieved` |
| `userId` | ruta/cadena | Obligatorio | Ambos | El ID del usuario cuyas insignias se solicitan |
| `ids` | consulta/matriz | Opcional | Ambos | ID de userBadges para los que se solicitan datos. Máximo de 10 ID |
| `page[cursor]` | consulta/cadena | Opcional | Administrador | Cursor devuelto por la página anterior |

### Propiedad y paginación específicas de funciones

| Contexto | Target | Continuación publicada |
| --- | --- | --- |
| Administración | Solo ID de usuario propio | página\[desplazamiento]; no hay ninguna página\[cursor] en la referencia de API de esta función |
| Administrador | Destino de cuenta autorizada | página\[cursor]; no hay ninguna página\[offset] en la referencia de API de esta función |

La ordenación predeterminada es dateAchived (más antigua primero); use -dateConseguido primero para el más reciente. ids acepta como máximo 10 **identificadores de registro userBadge**, no identificadores de definición de insignia. La API comprueba que los ID de adjudicación solicitados pertenecen al usuario de la ruta: un alumno que aprueba los ID de asignación de otro usuario recibe `INCORRECT_FIELD_VALUE`, mientras que la función de administrador no aplica esa comprobación de propiedad. Los parámetros de paginación no se aplican cuando se proporcionan identificadores.

include=badge devuelve la definición necesaria para la ilustración/nombre; include=model devuelve el objeto de aprendizaje o el nivel de aptitud; include=learner solicita datos de usuario según las reglas de privacidad aplicables. Lea modelType y la vinculación de relación en lugar de dividir los ID de insignia de usuario. Son cadenas compuestas, no números secuenciales o una lista de campos públicos para extraer los ID de curso o aptitud.

**Correcto:** lista userBadge; ninguna adjudicación puede ser un resultado vacío normal para un usuario válido. Un resultado de adjudicación vacío no establece la existencia del usuario; confirme el destino a través de `GET /users/{id}` antes de interpretarlo. **Errores:** USUARIO\_MISMATCH/INCORRECT\_FIELD\_VALUE, condiciones de usuario no disponible/adjudicación, inclusión/página/ordenación errónea y lotes de ID sobredimensionados.

**Advertencia de sincronización:** inicia una nueva secuencia de solicitudes para las ejecuciones programadas, usa el esquema de continuación para la función real, y agrega o actualiza registros y elimina duplicados por ID de adjudicación. No hay un punto de control del cursor duradero ni una promesa garantizada de no omitir/no duplicar en un conjunto de datos cambiante. La assertionUrl es un JSON de aserción, no una descarga masiva de imágenes/PDF.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme el alumno y la insignia, y al autor que compruebe la configuración deseada de instancia o logro de nivel de aptitud.
3. Utilice la paginación de desplazamiento de alumno o la paginación del cursor de administrador como se indica para este extremo.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,model&page[offset]=0&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,model&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 19

**GET /users/{userId}/userBadges/{id}**

Lea un registro de insignia de usuario ganada. El ID de ruta identifica el registro de asignaciones del usuario, no la definición de insignia subyacente.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 15 rpm |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta/cadena | Opcional | Ambos | Recursos relacionados para devolver con la insignia, como `badge`, `learner` y `model` |
| `userId` | ruta/cadena | Obligatorio | Ambos | El ID del usuario cuya insignia se solicita. |
| `id` | ruta/cadena | Obligatorio | Ambos | El ID del userBadge para el que se solicitan los detalles |

### Autorización y respuesta

Las llamadas de alumnos son de solo lectura. Los llamadores de administrador aún deben proporcionar un registro que pertenezca a la cuenta o usuario de destino; la falta de coincidencia de propiedad se puede notificar como USER\_MISMATCH o INCORRECT\_FIELD\_VALUE, dependiendo de la comprobación. El parámetro include admite rutas de relación de insignia, alumno y modelo vinculado cuando son válidas.

**Correcto:** un recurso userBadge con datos incluidos seleccionados. modelType distingue learningObject de skillLevel; para un objeto de aprendizaje, el loType del modelo incluido distingue curso, aprendizaje, programa y certificación. dateAchived, expiryDate y assertionUrl no sustituyen a un proceso independiente de verificación de validez/revocación respaldado por el emisor/proveedor.

**Privacidad:** include=badge no obtiene únicamente el nombre del alumno. Si un flujo de trabajo de uso compartido de credenciales autorizado y con consentimiento necesita un nombre, solicite al alumno que trabaje en un motor de confianza y muestre solo una carga de visualización aprobada. No publique nunca el objeto de alumno incluido completo ni permita el proxy de ID de usuario público arbitrario/ID de asignación a través de un token de administrador. La API de ALM en sí no se hace anónima mediante una página de credenciales públicas.

**Errores:** identidad de alumno incorrecta, discrepancia de registro/usuario, asignación no disponible, errores de ruta de acceso de inclusión, cuenta o región incorrecta, y ámbito insuficiente. Los registros que faltan suelen utilizar 400 en lugar de un 404 garantizado. Obteniendo assertionUrl recupera el JSON de aserción; la ilustración configurada no es necesariamente una imagen de insignia hecha un bake específica del alumno.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme que la asignación pertenece al alumno de destino y a su cuenta.
3. Pregunte al autor sobre la finalización del contenido solo si no se ha obtenido el premio esperado.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1067320_COURSE_3750881_4186917?include=badge,learner,model
Authorization: Bearer <authorized-token-for-this-user-context>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 20

**GET /users/{userId}/userGroups**

Enumerar los grupos asociados a un usuario especificado. Esta es la dirección inversa de la lista de miembros de grupo solo para administradores y no es una API para agregar al usuario a un grupo.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 15 rpm |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `page[offset]` | consulta / entero | Opcional; `0` | Ambos | Índice inicial de los registros que se mostrarán en la página |
| `page[limit]` | consulta / entero | Opcional; `10` | Ambos | Número máximo de registros que se mostrarán por página. La referencia de API establece un máximo de 10; se pueden aceptar hasta 100 |
| `sort` | consulta/cadena | Opcional; `"name"` | Ambos | Tipo de ordenación que se aplicará a los resultados. Permitido: `name`, `-name` |
| `filter.announcedGroupsOnly` | query / boolean | Opcional; `false` | Administración | Filtrar solo los grupos de usuarios anunciados por el administrador; el valor predeterminado es false. |
| `userId` | ruta/cadena | Obligatorio | Ambos | El ID del usuario cuyos grupos se solicitan. |

### Reglas de rol y filtro

Las solicitudes de los alumnos están restringidas a su propio ID de usuario en la ruta actual. Las solicitudes de administrador funcionan en la cuenta autorizada. filter.annunciedGroupsOnly se publica **solo para contexto de alumno**, valor predeterminado false; no es un parámetro de selección de grupo de administración general, aunque no se rechaza una solicitud de administrador que lo envíe.

La paginación de desplazamiento y la ordenación de nombre / nombre se publican aquí, a diferencia de la lista de miembros de grupo ordenada por id. No se publica ningún parámetro de inclusión para esta operación y se omite un valor de inclusión. No copie en ella las opciones de lista de usuarios/inclusión/cursor simplemente porque otras API relacionadas con el grupo las admitan.

**Correcto:** matriz de datos userGroup con metadatos de grupo como nombre, estado, readOnly, userCount donde se devolvió. Un grupo con readOnly establecido en true no se puede editar; ver cualquier grupo no autoriza las ediciones directas del abono. El filtrado de grupos anunciados no es el mismo que para todos los grupos de cuentas o todas las audiencias de catálogos.

**Dependencias/errores:** grupos configurados/destinatarios de anuncios, procesamiento actual de suscripciones/reglas, usuario válido, rol/cuenta correcto, página/orden no válida o no coincide alumno/usuario. Un cambio de pertenencia a un grupo puede requerir un procesamiento de catálogo/asignación independiente; esta lectura no prueba un permiso de inscripción o visibilidad específico.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que compruebe el abono de grupo actual del usuario y cualquier regla de abono basada en campos en la IU de administración.
3. No es necesario cambiar el contenido del autor para los errores de pertenencia a grupos de usuarios o de ordenación/paginación.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[offset]=0&page[limit]=10&sort=name&filter.announcedGroupsOnly=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[offset]=0&page[limit]=10&sort=name
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 21

**POST /users/{userId}/userModuleGrade**

Enviar la nota del módulo de un alumno mediante una escritura administrativa. El resumen de &quot;nota del alumno&quot; describe la nota escrita por el alumno, no el permiso para que un testigo de alumno la envíe.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | No admitido | No aplicable |
| Administrador | administrador:write | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | ruta/cadena | Obligatorio | Administrador | El ID del usuario para el que se envía el grado de módulo, sujeto a permisos. |
| `sourceUserId` | consulta/cadena | Opcional | Administrador | Id. de usuario de origen opcional de quién está actualizando el grado del módulo de usuario |
| `sourceUserRole` | consulta/cadena | Opcional | Administrador | Función de usuario de origen opcional de quién está actualizando el grado de módulo de usuario. Los valores válidos de sourceUserRole pueden ser ADMIN,MANAGER,INSTRUCTOR,MIGRATION,CONFIG\_ROLE,SELF |

### Carga de JSON:API-style requerida

| Ubicación | Requisito/significado |
| --- | --- |
| data.type | **userModuleGrade**; necesario para seleccionar el modelo de grado. No utilizar usuario u otro tipo de recurso |
| relations.learner | Relación de usuario requerida; El destino debe coincidir con la ruta userId |
| relations.module | Relación entre módulo y curso requerida; utilizar el identificador de módulo real de esa familia de recursos |
| relations.course | Relación de curso requerida; not learningObject |
| relations.courseInstance | Envíelo para casos prácticos de inscripción de varias instancias. La API no la requiere y la ignora cuando está en blanco, por lo que al omitirla no se establece un valor predeterminado seguro para cada cuenta |
| atributos | Indicadores de calificación, puntuaciones, duración y marcas de tiempo correspondientes para la actualización prevista. Los valores numéricos deben ser números JSON enteros |
| par de consultas sourceUserId / sourceUserRole | Opcional en conjunto; sólo se rechaza el suministro de uno. Utilizar únicamente la atribución de origen autorizada y admitida; estos no son un bypass de suplantación |

En el ejemplo se envía un registro en la matriz `data` de cada relación. También se acepta un único objeto de relación para estos vínculos de registro único; cuando se envía una lista, sólo se utiliza su primer elemento y una lista vacía devuelve `MISSING_PARAM`. Envíe un alumno, un curso y un módulo por solicitud; la adición de varias entradas no crea una actualización masiva de grados.

Use `data.type=userModuleGrade` e incluya las relaciones requeridas entre el alumno, el curso y el módulo. Añada la instancia del curso para una inscripción de varias instancias. Esta es una solicitud de nivel de módulo, no una actualización de perfil de usuario.

### No es una actualización parcial

Incluya todos los valores de grado que desee guardar. Se omitieron las marcas `started`, `completed` y `success` y se convirtieron en `false`, y los valores de puntuación omitidos, incluido `highestScore`, se convirtieron en cero. `duration` y los campos de fecha permanecen vacíos cuando se omiten. Preparar el resultado previsto completo y comprobar la inscripción procesada o nota después.

Mantenga las puntuaciones, los indicadores de inicio/finalización/éxito y `dateStarted`, `dateCompleted` y `dateSuccess` coherentes con el resultado previsto del alumno. Confirme la unidad de duración requerida por el flujo de trabajo de grados antes de convertir valores. Utilice cadenas ISO 8601 para los campos de fecha; el restablecimiento del alumno utiliza segundos de época.

**Advertencia de duración de lectura a escritura:** Una duración devuelta por una inscripción o lectura de grado puede ser fraccional, como `621.09`. El POST `userModuleGrade` espera una duración de entero. No pegue un valor de GET fraccional directamente en este cuerpo. Conviértalo en un número JSON completo utilizando la unidad de duración acordada y la política de redondeo de su integración antes de enviar la solicitud. Un entero numérico como `621` cumple el requisito de tipo del campo; `621.09` y la cadena entre comillas `"621"` no lo hacen. Un valor fraccionario puede devolver HTTP 400 &quot;Tipo de campo incorrecto&quot; con `source.info` de `duration`. La corrección de tipo de entero por sí sola no establece la elegibilidad de módulo, instancia o grado.

### Validación, efectos secundarios y respuesta

La relación del alumno es obligatoria, debe coincidir con la ruta e identificar un usuario de cuenta válido. Un alumno en el cuerpo que difiere de la ruta de acceso de usuario devuelve HTTP 400 (`ERROR_INTERNAL`, &quot;El ID del alumno no coincide con el ID en la dirección URL&quot;). antes de que se escriba nada; no se puede reintentar, por lo que debe corregir la solicitud. La validez de contenido/módulo/instancia, el estado de inscripción, las reglas de finalización, el comportamiento de cuestionario/libro de calificaciones y el procesamiento de logros descendentes pueden afectar al resultado real. Una presentación de calificación exitosa no es una prueba de que cada curso / insignia / habilidad / notificación efecto secundario ya es observable en cada lectura.

**Correcto:** la respuesta hace eco de los datos enviados, incluidos los atributos que la API no reconoce, con un identificador creado a partir de los ID de módulo, instancia del curso, curso y alumno. Ese identificador no es un ID de grado guardado, así que no lo almacene como uno. Lea la inscripción o nota resultante después del procesamiento para confirmar el resultado final del aprendizaje y cualquier logro relacionado.

**Errores:** relaciones no disponibles, ruta/alumno no coincidente, alumno no válido, atribución de origen no emparejado, tipos/contenido/instancia no válidos, ámbito incorrecto y errores de validación de calificación. No se establece una garantía de prevención exactamente una vez o duplicada; después de un tiempo de espera ambiguo, lea el registro de grado o inscripción procesado del alumno antes de volver a enviar una escritura que cambia el progreso.

### Resolver un error de solicitud

1. **&quot;Tipo de campo incorrecto&quot; para la duración** (Propietario: Desarrollador): inspeccionar `data.attributes.duration`. Si se ha copiado de una respuesta de lectura, convierta cualquier valor fraccionario a un entero utilizando la unidad acordada y la política de redondeo. Envíe un número JSON completo, no una cadena entre comillas, y compruebe el cuerpo antes de volver a intentarlo. Un cambio en la configuración de administrador o autor no corrige un tipo de campo JSON no válido.
2. **Otros errores de solicitud** (Propietario: Desarrollador; Administrador de integración para permisos): siga a [Solucionar errores](#troubleshoot-errors), luego confirme los permisos del extremo, los identificadores de relación y complete los valores de grado previstos.
3. **Comprobaciones de inscripción** (Propietario: Administrador): confirme la instancia de curso seleccionada por el alumno.
4. **Comprobaciones de contenido** (Propietario: Autor): compruebe la versión del módulo, los requisitos de finalización y la configuración de aprobado/libro de calificaciones aplicable.

### Ejemplos

#### Enviar una calificación para un módulo de prueba

**Antes de realizar la prueba:** Selecciona **Administrador** y autoriza con `admin:write`. Utilice el mismo ID de alumno en la ruta de acceso y `relationships.learner`. Utilice los ID del curso, el módulo y la instancia del curso para el mismo módulo inscrito, exactamente como los devuelva su cuenta (la API pasa los ID según se indica, de modo que los ID de ejemplo son solo marcadores de posición). Pida al autor que confirme el módulo y al administrador que confirme la inscripción. No pegue un `learningObject` o `loResourceId` en esas relaciones. Reemplace los indicadores de ejemplo, las puntuaciones, la duración y las marcas de tiempo UTC por los valores del intento de prueba. Usar un entero para `duration`; no copie una duración fraccional directamente de una respuesta de GET. En el ejemplo se registra un intento de aprobado.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/userModuleGrade
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "data": {
    "type": "userModuleGrade",
    "attributes": {
      "score": 100,
      "minScore": 10,
      "maxScore": 100,
      "started": true,
      "completed": true,
      "success": true,
      "duration": 10,
      "dateCompleted": "2025-06-10T11:02:07.000Z",
      "dateSuccess": "2025-06-10T11:02:07.000Z",
      "dateStarted": "2025-06-10T11:02:07.000Z",
      "highestScore": 100
    },
    "relationships": {
      "learner": {
        "data": [
          {
            "id": "48213",
            "type": "user"
          }
        ]
      },
      "module": {
        "data": [
          {
            "id": "3334461_3532430",
            "type": "courseModule"
          }
        ]
      },
      "course": {
        "data": [
          {
            "id": "3334461",
            "type": "course"
          }
        ]
      },
      "courseInstance": {
        "data": [
          {
            "id": "3516053",
            "type": "courseInstance"
          }
        ]
      }
    }
  }
}
```

**Compruebe el resultado:** Compruebe el informe de calificación o inscripción del alumno para confirmar el resultado. La respuesta por sí sola no confirma que se hayan actualizado todos los detalles de progreso y finalización.

## Extremo 22

**GET /users/{userId}/userNotifications**

Lea las notificaciones para el usuario que ha iniciado sesión. Tanto las solicitudes de alumno como las de administrador deben utilizar el ID de usuario del autor de la llamada.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 27 rpm |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `page[cursor]` | consulta/cadena | Opcional | Ambos | Cursor devuelto por la página anterior |
| `page[limit]` | consulta / entero | Opcional; `10` | Ambos | Número máximo de registros que se mostrarán por página. Máximo 10; use 10 para este punto final |
| `read` | query / boolean | Opcional | Ambos | Seleccione verdadero para todas las notificaciones de lectura y falso para todas las notificaciones no leídas. |
| `announcementsOnly` | query / boolean | Opcional; `false` | Ambos | Elija verdadero para obtener solo los anuncios. |
| `userId` | ruta/cadena | Obligatorio | Ambos | El ID del usuario cuyas notificaciones se solicitan; debe ser el usuario que ha iniciado sesión |
| `language` | consulta/cadena | Opcional; `"en_US"` | Ambos | Obtener notificaciones en el idioma especificado. Las abreviaturas en\_US, de\_DE, fr\_FR, es\_ES, zh\_CN, it\_IT, pt\_BR y ja\_JP representan, respectivamente, los idiomas inglés, alemán, francés, español, chino simplificado, italiano, portugués y japonés de los Estados Unidos. |
| `userSelectedChannels` | consulta/matriz | Opcional | Ambos | Elija uno o más canales de notificación de la lista. Permitido: `jobAid::adminEnrollment`, `certification::adminEnrollment`, `certification::autoEnrollment`, `certification::completed`, `certification::badgeIssued`, `certification::completionReminder`, `certification::expired`, `certification::recurrenceEnrollment`, `certification::republished`, `certification::learnerCertificationApprovalRequestApproved`, `certification::learnerCertificationApprovalRequestDenied`, `certification::deadlineMissed`, `course::adminEnrollment`, `course::autoEnrollment`, `course::badgeIssued`, `course::l1FeedbackPrompt`, `course::deadlineMissed`, `course::completed`, `course::completionReminder`, `course::sessionReminder`, `course::republished`, `course::courseOpenForEnrollment`, `course::learnerEnrollmentRequestApproved`, `course::learnerEnrollmentRequestDenied`, `course::waitListCleared`, `course::learnerNominationRequest`, `learningProgram::adminEnrollment` `learningProgram::autoEnrollment`, `learningProgram::badgeIssued`, `learningProgram::republished`, `learningProgram::deadlineMissed`, `learningProgram::completionReminder`, `learningProgram::completed`, `learningProgram::l1Feedback`, `competency::assigned`, `competency::badgeIssued`, `competency::achieved`, `manager::added`, `admin::added`, `author::added`, `integrationAdmin::added`, `social::commentedOnPost`, `social::curationRequest`, `social::commentedOnComment`, `social::postLive`, `social::postRejected`, `social::reportAbuse`, `social::addedAsModerator`, `social::postUploadFailed`, `social::userTaggedOnPostCommentReply`, `announcement::received` |

### Comportamiento de filtrado y acceso de solo uso

- Un token de administrador no autoriza la lectura de notificaciones de otro usuario a través de esta ruta; la comprobación de igualdad del ID de usuario devuelve USER\_MISMATCH (HTTP 400), incluido para los tokens de administrador.
- read=true filters leer notificaciones; read=false filtra las notificaciones no leídas. Omitir lectura es distinto de seleccionar explícitamente cualquiera de los subconjuntos.
- annuncementsOnly establece el valor predeterminado false. Cuando es true, sólo se devuelven las notificaciones de anuncio (el canal anuncio::Received) y un valor userSelectedChannels que también se envía no limita el resultado, aunque debe seguir siendo válido.
- userSelectedChannels acepta todos los valores permitidos reproducidos en la tabla de parámetros. Una lista vacía u omitida selecciona un conjunto predeterminado integrado de canales; no es una promesa de todas las categorías de notificaciones históricas.
- valores predeterminados de idioma **es\_US**. Utilice valores de configuración regional documentados como en\_US, de\_DE, fr\_FR, es\_ES, zh\_CN, it\_IT, pt\_BR, ja\_JP; un valor no admitido se devuelve al inglés. Esto afecta al contenido de la notificación procesada, no al límite de autorización.

### Paginación y advertencias de respuesta

Se publica la paginación del cursor. El cursor es una posición de número entero. Un cursor que no es un número se restablece a cero, por lo que un cursor mal formado repite la primera página en lugar de fallar de forma limpia, y un número negativo se rechaza con HTTP 400. El cursor siguiente se emite sólo cuando la página devuelta está llena, por lo que una última página completa puede ir seguida de una página vacía. No hay ningún parámetro de ordenación, por lo que no se debe asumir el orden más reciente. Siga la continuación devuelta, valide localmente, detecte repeticiones y no lo reutilice como un token de marca de tiempo/cambio de flujo.

**Correcto:** lista userNotification. Esta GET no envía notificaciones, las marca como leídas, reconoce una acción ni exporta las bandejas de entrada de cada usuario. No se ha publicado ningún parámetro de inclusión aquí.

puede contener marcadores de posición indexados que hagan referencia a modelIds/modelTypes/modelNames. Conserva la correspondencia y elimina todo el contenido procesado. La descripción del canal en la tabla de atributos es más corta que la lista permitida anteriormente; utilice la lista de permitidos.

**Problemas comunes:** El usuario de la ruta de acceso no es el usuario que ha iniciado sesión, un valor de canal o página no es válido o el servicio de notificación no puede devolver los datos solicitados. Compruebe primero el usuario y los filtros. Las notificaciones reflejan los eventos y canales que se habilitaron; utilice registros de inscripción o de logros para los informes del historial de aprendizaje.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que compruebe la audiencia del evento; utilice solo las notificaciones del usuario que ha iniciado sesión.
3. Para los recordatorios de cursos, solicite al administrador o al autor que comprueben las alertas de notificación de la instancia.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications?read=false&announcementsOnly=false&language=en_US&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications?announcementsOnly=true&language=fr_FR&page[limit]=10
Authorization: Bearer <token-whose-current-user-is-48213>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 23

**GET /users/{userId}/userSkills**

Enumere los registros de progreso/logro de aptitudes del usuario de destino. Esta no es una lista de todas las definiciones de aptitudes de la cuenta y no es idéntica a los intereses de aptitudes.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 20 rpm |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta/cadena | Opcional | Ambos | Recursos relacionados para devolver con cada registro, como `skill`, `skillLevel` y `learnerBadge` |
| `page[offset]` | consulta / entero | Opcional; `0` | Ambos | Índice inicial de los registros que se mostrarán en la página |
| `page[limit]` | consulta / entero | Opcional; `10` | Ambos | Número máximo de registros que se mostrarán por página. La referencia de API establece un máximo de 10; se pueden aceptar hasta 100 si no se usa `include` |
| `restrictPageLimitIncludes` | query / boolean | Opcional; `false` | Ambos | Reservado. No tiene efecto; déjalo sin ajustar |
| `sort` | consulta/cadena | Opcional; `"dateAchieved"` | Ambos | Tipo de ordenación que se aplicará a los resultados. Permitido: `dateAchieved`, `-dateAchieved` |
| `userId` | ruta/cadena | Obligatorio | Ambos | El ID del usuario cuyas aptitudes se solicitan. |
| `ids` | consulta/matriz | Opcional | Ambos | ID de aptitudes de usuario para los que se solicitan datos. Máximo de 10 ID |

### Autorización e ID

Los alumnos solo pueden solicitar su propio ID de usuario. Las lecturas del administrador siguen funcionando en la cuenta. ids contiene como máximo 10 **ID de registro userSkill**, no ID de definición de aptitud simples; Los identificadores que no pertenecen al usuario de destino se rechazan con `INCORRECT_FIELD_VALUE` (&quot;Algunos de los identificadores no pertenecen al usuario&quot;).

Se publica la paginación de desplazamiento. La ordenación predeterminada es dateAchived; use -dateConseguido primero para los registros alcanzados más recientes. Pueden darse fechas de logro nulas o ausentes. Utilice 10 de forma portátil y controle PAGE\_LIMIT\_OVER\_MAX con un valor alternativo de 10. Las respuestas se pueden almacenar en caché, por lo que es posible que un cambio realizado hace unos momentos no aparezca inmediatamente.

### Progreso de habilidades de lectura

skill, skillLevel, user, learnerBadge y learningObject son relaciones publicadas. Un userSkill puede conectarse a una insignia ganada mediante learnerBadge; los detalles de la definición de insignia se pueden obtener a través de esa relación de asignación cuando se admita. `pointsEarned` son los créditos obtenidos para la aptitud. No se trata de un saldo general de puntos de interacción, y la ausencia de una fecha de logro no es automáticamente una solicitud fallida.

**Correcto:** matriz userSkill con recursos incluidos seleccionados. **Errores:** discrepancia de alumno/usuario, discrepancia en la propiedad del ID de aptitudes de asignación/usuario, identificadores de gran tamaño, inclusión/ordenación/página no válida, registro de usuario de cuenta o aptitud no disponible y errores de carga.

La lectura de estos registros no concede créditos ni establece un nivel de competencia. Utilice los flujos de trabajo de aprendizaje/aptitudes admitidos fuera de este GET para cambiar los logros; no invente cargas de POST/PATCH de la lista de campos de lectura.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme los registros de aptitudes y alumnos.
3. Pida al autor que compruebe el nivel de aptitud o las asignaciones de créditos y que se haya completado el aprendizaje correspondiente.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?include=skill,skillLevel,learnerBadge&page[offset]=0&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10&sort=dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 24

**GET /users/{userId}/userSkills/{id}**

Leer un registro userSkill para el usuario de destino. El ID es un identificador de registro de aptitudes específico del alumno devuelto por la lista Aptitudes del usuario, no el ID de la definición de aptitud.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 15 rpm |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta/cadena | Opcional | Ambos | Recursos relacionados para devolver con el registro, como `skill`, `skillLevel` y `learnerBadge` |
| `userId` | ruta/cadena | Obligatorio | Ambos | El ID del usuario cuyo registro de aptitud se solicita. |
| `id` | ruta/cadena | Obligatorio | Ambos | El ID del userSkill para el que se solicitan los detalles. |

### Identidad y respuesta

La API comprueba que el ID de aptitudes de usuario pertenece al usuario de la ruta y, para el contexto del alumno, que el usuario de la ruta es el autor de la llamada. Un token de administrador no renuncia a la coherencia de registro/usuario. Tratar el identificador como una cadena opaca; no lo crees uniendo los ID de usuario y aptitud.

**Correcto:** recurso userSkill más datos de skill/skillLevel/learnerBadge solicitados cuando están disponibles. dateAchived, pointsEarned y las relaciones describen el registro, no un umbral &quot;experto&quot; universal ni un saldo de cartera de interacción.

**Errores:** error de coincidencia de usuario/ruta/registro, registro no válido o no disponible, inclusiones no válidas, cuenta/función incorrecta y errores de carga. El usuario simbólico\_MISMATCH e INCORRECT\_FIELD\_VALUE pueden aparecer ambos a lo largo de diferentes comprobaciones; analizar los campos de error reales en lugar de suponer una estructura de respuesta de error simple.

Utilice un ID de registro devuelto por el Extremo 23 en lugar del marcador de posición ilustrativo que aparece a continuación.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme que el ID de aptitud del usuario pertenece al alumno de destino.
3. Pida al autor que compruebe la configuración de aptitud/crédito correspondiente si falta el logro esperado.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills/<user-skill-id>?include=skill,skillLevel,learnerBadge
Authorization: Bearer <authorized-token-for-this-user-context>
Accept: application/vnd.api+json;charset=UTF-8
```

## Extremo 25

**POST /users/externalGamificationPoint**

Añada los puntos de interacción obtenidos en un sistema externo a la cuenta ALM del alumno identificado mediante una escritura administrativa. Se trata de un flujo de trabajo de eventos aditivo, no de un definidor general de los totales de puntos.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | No admitido | No aplicable |
| Administrador | administrador:write | No publicado |

### Parámetros

No hay parámetros de ruta de acceso o consulta; envíe el cuerpo de JSON a continuación.

### Carga útil plana JSON y límites

| Propiedad | Requisito/validación |
| --- | --- |
| userId | El ID de alumno de la cuenta de destino es una cadena. La API no comprueba que el usuario exista, por lo que debe confirmar el ID con una API de usuario en primer lugar |
| eventTime | Obligatorio: Marca de tiempo ISO 8601 para el evento de ganancias externas real. No se rechaza un valor no analizable; los puntos se registran en 1970-01-01. Los valores válidos se truncan a segundos enteros |
| puntos | Número entero de 1 a 100000 |
| origen | Cadena requerida, máximo **128 caracteres**. Un valor que falta devuelve &quot;Se permiten un máximo de 128 caracteres en el origen&quot;; se acepta una cadena vacía |

La prosa de referencia dice &quot;tres atributos obligatorios&quot; pero enumera cuatro. Proporcione **a los cuatro**. No hay ningún contenedor de datos JSON:API ni ninguna propiedad de clave de prevención duplicada o ID externo por evento publicada en esta carga.

Envíe un ISO 8601 `eventTime` válido, un entero JSON para `points`, valores de cadena para `userId` y `source` y un `source` con menos de 128 caracteres. Valide estos datos en la aplicación antes de publicarlos. La API no rechaza un `eventTime` mal escrito, por lo que los puntos se registrarían de forma silenciosa en 1970-01-01, y un valor `userId` o `source` que no sea una cadena, o un valor `points` que falta, provoca un error de servidor genérico en lugar de un mensaje claro.

### Configuración, duplicados y comprobaciones de resultados

La habilitación de la interacción lúdica, la configuración del alumno interno/externo, el alcance/confidencialidad y la integración de las recompensas previstas determinan la presentación/idoneidad en la cuenta. La asignación de puntos no emite una insignia, no completa un curso, no agrega un interés de aptitud ni inscribe al alumno. No utilice el extremo para emular todas las reglas de tareas de interacción nativas.

Mantenga su propio identificador de eventos externo estable y un registro de procesamiento duradero, sin fingir que ALM desduplica de forma nativa su clave de evento. La reproducción de una solicitud puede duplicar puntos. La marca de tiempo más el origen no es una clave de prevención de duplicados documentada. Un tiempo de espera después de la publicación es un resultado de transacción desconocido, no prueba de que no se hayan aplicado puntos.

**Correcto:** La API devuelve un cuerpo vacío; la referencia enumera 200. No exija un recurso de usuario/puntos ni un identificador de transacción devuelto. Lea los informes/totales autorizados correspondientes para confirmar el resultado según el flujo de trabajo de recompensas admitido. **Errores:** rol incorrecto, puntos fuera de 1 a 100000, un origen que falta o que es demasiado largo, una cadena que no es `userId` o `source`, un valor de `points` que falta y errores de directiva de cuenta. La entrada no válida debe evitarse localmente incluso cuando los diagnósticos del servidor sean genéricos.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que compruebe Interacción > Configuración y los registros externos de eventos/recompensas del alumno.
3. No es necesario cambiar el contenido del autor. Corrija el cuerpo del evento y compruebe si una adjudicación anterior se ha realizado correctamente antes de volver a enviarla.

### Ejemplos

#### Adición de puntos de un evento de aprendizaje de prueba

**Antes de realizar la prueba:** Selecciona **Administrador** y autoriza con `admin:write`. Reemplace el ID de alumno y `eventTime` por el alumno de prueba y la hora del evento real en UTC. Envía `points` como un número entero de 1 a 100000 y usa un `source` de un máximo de 128 caracteres. Pida al administrador que confirme la configuración de interacción prevista.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/externalGamificationPoint
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "userId": "48213",
  "eventTime": "2026-11-20T08:00:00.000Z",
  "points": 10,
  "source": "External Training Portal"
}
```

**Compruebe el resultado:** Una respuesta correcta puede estar vacía. Compruebe que los puntos se han aplicado antes de volver a enviar un evento.

## Extremo 26

**POST /avatar**

Reemplace el avatar del alumno que ha iniciado sesión por una imagen que proporcione por URL. La operación actúa sobre el alumno propietario del token. No hay ningún ID de usuario en la ruta.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:write | 20 rpm |
| Administrador | No admitido | No aplicable |

### Parámetros

No hay parámetros de ruta de acceso o consulta; envíe el cuerpo de JSON a continuación.

### Cuerpo de la solicitud

| Propiedad | Tipo | Requisito |
| --- | --- | --- |
| `imageUrl` | cadena | Requerido. URL de la nueva imagen de avatar. La referencia de API lo describe como una URL S3 |

Enviar un objeto JSON plano con el único atributo `imageUrl`. No hay ningún contenedor JSON:API `data`. Un cuerpo sin un `imageUrl` no vacío se rechaza con HTTP 400, el título `Bad request. Check url, params and headers` y el mensaje `Missing attribute imageUrl in the request body`.

### Resultado

**Correcto:** HTTP 200 con el recurso `user` del alumno (`data.type` es `user`). Lea `data.attributes.avatarUrl` en la respuesta y, a continuación, vuelva a leer el perfil con `GET /user` para confirmar el avatar almacenado. Esta operación no tiene ningún parámetro `include`.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Compruebe que el cuerpo es un objeto JSON con un objeto `imageUrl` no vacío y que la dirección URL de la imagen es una que el servicio puede leer.
3. Ninguna configuración de administrador o autor repara un `imageUrl` que falta; corrija la solicitud. Pida al administrador de integración que compruebe el permiso `learner:write` si la respuesta es HTTP 401.

### Ejemplos

**Antes de realizar la prueba:** Selecciona **Alumno** y autoriza con `learner:write`. Utilice una URL de imagen del almacenamiento que controle y sustituya la URL de ejemplo.

```http
POST https://learningmanager.adobe.com/primeapi/v2/avatar
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "imageUrl": "https://example-bucket.s3.amazonaws.com/avatars/jordan-lee.png"
}
```

**Respuesta abreviada**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "avatarUrl": "https://example.com/avatars/48213.png"
    }
  }
}
```

**Compruebe el resultado:** Confirme `data.attributes.avatarUrl` y, a continuación, llame a `GET /user`. El valor `avatarUrl` de la respuesta es la dirección URL que devuelve Learning Manager; no es necesario que sea igual a `imageUrl` que envió.

## Extremo 27

**DELETE /avatar**

Elimine el avatar del alumno que ha iniciado sesión. La operación actúa sobre el alumno propietario del token. No hay ningún ID de usuario en la ruta.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:write | 15 rpm |
| Administrador | No admitido | No aplicable |

### Parámetros

Sin parámetros de ruta, consulta o cuerpo.

### Resultado

**Correcto:** HTTP 200 con el recurso `user` del alumno (`data.type` es `user`). El servicio borra la URL del avatar. Lea `GET /user` después y confirme que `avatarUrl` está vacío antes de actualizar la interfaz. Si no se encuentra el usuario, la solicitud devuelve HTTP 400 con el mensaje `User doesn't exist`.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. No envíes un cuerpo. Compruebe que el token pertenece al alumno cuyo avatar desea quitar y que tiene `learner:write`.
3. La configuración Sin administrador ni autor cambia esta operación. Un token de administrador no puede eliminar el avatar de otro alumno mediante esta ruta.

### Ejemplos

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/avatar
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Compruebe el resultado:** Llame a `GET /user` y confirme que `data.attributes.avatarUrl` está vacío.

## Extremo 28

**GET /users/{id}/calendar**

Enumere las sesiones programadas en el calendario de un alumno. Elija un mes, un trimestre, un año con un mes o el mes actual. De forma predeterminada, la respuesta contiene sólo la primera sesión de cada curso; establezca `filter.allSessions=true` para recibir cada sesión.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 12 rpm |
| Administrador | No admitido | No aplicable |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | ruta/cadena | Obligatorio | Administración | El ID de usuario del alumno. Usar el id. de alumno que inició sesión de `GET /user` |
| `include` | consulta/cadena | Opcional | Administración | Recursos relacionados para volver con cada sesión. Relaciones: `course`, `containerLO`, `instructors`, `room` |
| `month` | consulta / entero | Opcional | Administración | El mes a enumerar, de 1 a 12 |
| `year` | consulta / entero | Opcional | Administración | El año a la lista. Requiere `month`. La ventana puede comenzar como máximo 2 años después del mes actual |
| `quarter` | consulta / entero | Opcional | Administración | El trimestre a enumerar, de 1 a 4. Los trimestres siguen a la fecha de inicio financiero que el administrador configura para la cuenta. No combinar con `month` |
| `currentMonthOnly` | query / boolean | Opcional; `false` | Administración | `true` muestra sólo el mes actual. No combinar con `month`, `year` o `quarter` |
| `filter.allSessions` | query / boolean | Opcional; `false` | Administración | `true` devuelve cada sesión. `false` devuelve sólo la primera sesión de cada curso |
| `filter.catalogIds` | consulta/matriz | Opcional | Administración | ID de catálogo separados por comas. Limita la lista a los cursos de los catálogos que puede ver el alumno. El filtro se omite cuando la lista incluye el catálogo predeterminado de la cuenta |

### Reglas de ventana y validación

- `month` sin `year` usa el año actual cuando el mes es el mes actual o posterior (UTC), y el año siguiente cuando el mes es anterior al mes actual.
- `year` sin `month` devuelve HTTP 400 con el mensaje `Month must be provided when year is specified.`
- Una ventana de más de 2 años después del mes actual devuelve HTTP 400 con el mensaje `Requested date exceeds maximum allowed queryable duration. Maximum allowed is 2 years from current month.`
- `currentMonthOnly=true` con `month`, `year` o `quarter` devuelve HTTP 400 con el mensaje `currMonthOnly parameter cannot be used with month, year, or quarter parameters.`
- `month` junto con `quarter` devuelve HTTP 400 con el mensaje `Both quarter and month field can not be set.`

Estos errores de validación utilizan el título `Bad request. Check url, params and headers`, con el mensaje en `source.info`.

### Resultado

**Correcto:** una lista de `userCalendar` recursos, ordenados por `dateStart` con la primera sesión primero. Consulte [Sesión de calendario (`userCalendar`)](#calendar-session-usercalendar) para ver los campos. La entrada `id` es un valor opaco; no lo utilice como sesión, curso o ID de inscripción. Lea `courseType`, `sessionName`, `dateStart` y `dateEnd` para su presentación. Utilice `enrolled` y `enrolledToCourseInstance` para indicar una sesión en la propia instancia del alumno desde una sesión de otra instancia del mismo curso.

- Las sesiones de un curso que utiliza la inscripción designada por el responsable aparecen solo para las instancias en las que se inscribe el alumno.
- Una matriz `data` vacía no es una prueba de que el alumno no tenga sesiones. Un error al leer el calendario puede devolver una lista vacía y la ventana, `filter.catalogIds` y las inscripciones del alumno también reducen el resultado.
- La lista no tiene parámetros de paginación. Restrinja la ventana en lugar de solicitar más registros.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Compare los parámetros de la ventana con las reglas anteriores y envíe una ventana cada vez. Pida al administrador que confirme las inscripciones del alumno y el acceso al catálogo, así como la fecha de inicio financiero de la cuenta para los trimestres.
3. No se necesita ningún cambio de contenido de autor para corregir una ventana. Compruebe las sesiones del curso con el autor solo cuando falte una sesión que espera de la inscripción del propio alumno.

### Ejemplos

**Antes de realizar la prueba:** Selecciona **Alumno** y autoriza con `learner:read`. Reemplace el ID de usuario por el ID del alumno que ha iniciado sesión.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?month=11&year=2026&filter.allSessions=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?quarter=4&include=course
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?currentMonthOnly=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta abreviada**

```json
{
  "data": [
    {
      "id": "userCalendar_48213_90011",
      "type": "userCalendar",
      "attributes": {
        "courseName": "Workplace Safety Essentials",
        "courseInstanceName": "November Cohort",
        "courseType": "F2F",
        "sessionName": "Day 1: Equipment Safety",
        "dateStart": "2026-11-18T09:00:00.000Z",
        "dateEnd": "2026-11-18T12:00:00.000Z",
        "enrolled": true,
        "enrolledToCourseInstance": true,
        "location": "Room 4B",
        "month": 11,
        "quarter": 4
      },
      "relationships": {
        "course": {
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

**Compruebe el resultado:** Lea `data[].attributes` para cada sesión. Resuelva la vinculación de `course` solo cuando haya solicitado `include=course`, coincidiendo con `type` y `id` en `included`.

## Extremo 29

**GET /users/userNotifications/{id}**

Leer una notificación por su ID. Utilícelo para abrir una notificación que haya encontrado en la lista de notificaciones (Extremo 22).

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 15 rpm |
| Administrador | No admitido | No aplicable |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | ruta/cadena | Obligatorio | Administración | El identificador de notificación, tal y como lo devolvió `GET /users/{userId}/userNotifications` |
| `language` | consulta/cadena | Opcional; `"en_US"` | Administración | Idioma del mensaje de notificación. Permitido: `en_US`, `de_DE`, `fr_FR`, `es_ES`, `zh_CN`, `it_IT`, `pt_BR`, `ja_JP` |

### Comportamiento y resultado

La ruta no tiene ID de usuario: es `/users/userNotifications/{id}`. Utilice un ID de la lista de notificaciones del propio alumno que ha iniciado sesión.

**Correcto:** HTTP 200 con un recurso `userNotification`. Consulte [Notificación de usuario (`userNotification`)](#user-notification-usernotification) para ver los campos. El mensaje usa las mismas variables `#idX`, `#typeX` y `#nameX` que la lista, y `modelIds`, `modelTypes` y `modelNames` son atributos, no relaciones. Esta GET no marca la notificación como leída y no tiene ningún parámetro `include`. Un identificador desconocido devuelve HTTP 400 con el código `OBJECT_DOESNT_EXIST` y el identificador en `source.info`.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Copie el ID de notificación de la respuesta de la lista y no agregue un ID de usuario a la ruta.
3. Pida al administrador que compruebe la audiencia del evento si no existe una notificación que espera. No es necesario cambiar el contenido del autor.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/userNotifications/5403117?language=en_US
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta abreviada**

```json
{
  "data": {
    "id": "5403117",
    "type": "userNotification",
    "attributes": {
      "actionTaken": false,
      "channel": "course::adminEnrollment",
      "dateCreated": "2026-11-18T08:00:00.000Z",
      "message": "You have been enrolled in #name0.",
      "modelIds": ["course:77341"],
      "modelNames": ["Workplace Safety Essentials"],
      "modelTypes": ["learningObject"],
      "read": false
    }
  }
}
```

## Extremo 30

**PATCH /users/{userId}/userNotifications/{id}**

Establezca el estado de lectura de una notificación y registre si el alumno ha realizado la acción solicitada en la notificación.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:write | 60 rpm |
| Administrador | No admitido | No aplicable |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | ruta/cadena | Obligatorio | Administración | El ID de usuario del alumno que ha iniciado sesión |
| `id` | ruta/cadena | Obligatorio | Administración | El identificador de notificación, tal y como lo devuelve la lista de notificaciones. |
| carrocería | cuerpo/objeto JSON:API-style | Obligatorio | Administración | El cuerpo `userNotification` que se describe a continuación |

### Cuerpo de la solicitud

| Propiedad | Requisito/validación |
| --- | --- |
| `data.id` | El ID de notificación |
| `data.type` | `userNotification` |
| `data.attributes.read` | Boolean requerido. Un cuerpo sin `read` se rechaza con HTTP 400 |
| `data.attributes.actionTaken` | Boolean opcional. `true` registra que el alumno realizó la acción |
| `data.attributes.announcement` | Omitido. No confíe en esta operación para cambiar los datos del anuncio |

Envíe solo `read` y, cuando sea necesario, `actionTaken`. Los demás atributos de notificación que devuelve una lectura no se editan.

### Resultado y errores

**Correcto:** HTTP 204 con un cuerpo vacío (la referencia de API muestra 200). No analice el cuerpo de un JSON y vuelva a leer la notificación (extremo 29) para confirmar el nuevo estado.

**Errores:** un objeto `userId` que no es el alumno que ha iniciado sesión devuelve HTTP 401 con el título `Unauthorized Access` y el mensaje `Logged in user is not same as requested user!`. Un identificador de notificación desconocido devuelve HTTP 400 con el código `OBJECT_DOESNT_EXIST`.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Use `GET /user` para confirmar el ID del alumno que ha iniciado sesión y úselo en la ruta de acceso. Un token de administrador no cambia la notificación de otro alumno.
3. Enviar `Content-Type: application/vnd.api+json;charset=UTF-8` con un cuerpo que tenga `data.attributes.read`. La configuración Sin administrador ni autor cambia esta operación.

### Ejemplos

**Antes de realizar la prueba:** Selecciona **Alumno** y autoriza con `learner:write`. Utilice un ID de notificación de su propia lista de notificaciones.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications/5403117
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "data": {
    "id": "5403117",
    "type": "userNotification",
    "attributes": {
      "read": true,
      "actionTaken": false
    }
  }
}
```

**Comprobar el resultado:** Una respuesta correcta está vacía. Lea `GET /users/userNotifications/5403117` y compruebe `read` y `actionTaken`.

## Extremo 31

**PUT /users/{userId}/userNotificationsMarkRead**

Marcar varias notificaciones como leídas en una sola solicitud.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:write | 5 rpm |
| Administrador | No admitido | No aplicable |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | ruta/cadena | Obligatorio | Administración | El ID de usuario del alumno que ha iniciado sesión. Otro identificador de usuario devuelve `USER_MISMATCH` (HTTP 400) |
| carrocería | body/JSON array | Obligatorio | Administración | Los ID de notificación que se marcarán como leídos |

### Cuerpo de la solicitud

Enviar un conjunto JSON de cadenas de ID de notificación. Esta operación no usa un objeto `data` y usa un tipo de contenido diferente al de las demás operaciones de escritura de esta guía:

```http
Content-Type: application/json;charset=UTF-8
```

La referencia muestra 5 rpm, la velocidad más baja entre las operaciones de notificación, por lo que debe marcar un lote de ID en una solicitud en lugar de enviar una solicitud por cada ID. Envíe los ID que la aplicación lea de la lista de notificaciones del propio alumno.

### Resultado y errores

**Correcto:** HTTP 204 con un cuerpo vacío (la referencia de API muestra 200). No analice un cuerpo JSON. Lea la lista de notificaciones con `read=false` para confirmar qué notificaciones siguen sin leer.

**Errores:** un objeto `userId` que no es el alumno que ha iniciado sesión devuelve HTTP 400 con el título `User mismatch`.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Compruebe que el cuerpo es una matriz JSON sencilla y que `Content-Type` es `application/json;charset=UTF-8`, no el tipo de medio JSON:API.
3. La configuración Sin administrador ni autor cambia esta operación. Utilice `GET /user` para confirmar el ID del alumno que ha iniciado sesión.

### Ejemplos

**Antes de realizar la prueba:** Selecciona **Alumno** y autoriza con `learner:write`. Reemplace los ID por ID de notificación de su propia lista.

```http
PUT https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotificationsMarkRead
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
["5403117", "5403118"]
```

**Comprobar el resultado:** Una respuesta correcta está vacía. Enumere las notificaciones con `read=false` y confirme que los identificadores ya no se devuelven.

## Extremo 32

**GET /userSettings**

Lea la configuración del alumno que ha iniciado sesión. Esta operación devuelve un grupo de configuración: la configuración de correo electrónico No molestar (DND).

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 15 rpm |
| Administrador | No admitido | No aplicable |

### Parámetros

Sin parámetros de ruta, consulta o cuerpo. La operación resuelve el alumno que ha iniciado sesión.

### Resultado

**Correcto:** HTTP 200 con un recurso `userSetting`. Consulte [Configuración de usuario (`userSetting`)](#user-setting-usersetting) para los campos. Lea `data.id` (el ID de usuario del alumno seguido de `_setting`) y `data.attributes.dndSetting`. Cada valor DND es un valor booleano; `true` bloquea ese tipo de correo electrónico.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Compruebe que el token sea un token de alumno con `learner:read`. Un token de administrador no puede leer la configuración de un alumno a través de esta ruta.
3. La configuración Sin administrador ni autor cambia esta operación.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/userSettings
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta abreviada**

```json
{
  "data": {
    "id": "48213_setting",
    "type": "userSetting",
    "attributes": {
      "type": "dnd",
      "dndSetting": {
        "blockDirectEmail": false,
        "blockDirectReportsEmail": false,
        "blockEscalationEmailToMgr": false,
        "blockSkipLevelReportsEmail": false
      }
    }
  }
}
```

## Extremo 33

**PATCH /userSettings**

Cambie la configuración de correo electrónico No molestar (DND) del alumno que ha iniciado sesión. La actualización es parcial: solo cambian las opciones de configuración que envíe.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:write | 15 rpm |
| Administrador | No admitido | No aplicable |

### Parámetros

No hay parámetros de ruta de acceso o consulta; envíe el cuerpo de JSON:API-style a continuación.

### Cuerpo de la solicitud

| Propiedad | Requisito/validación |
| --- | --- |
| `data.id` | Requerido. El `id` que `GET /userSettings` devuelve: el ID de usuario del alumno que ha iniciado sesión seguido de `_setting`. Falta `id` y devuelve HTTP 400 con el título `Data object missing` y el mensaje `userSetting id not found`. Un `id` para otro usuario devuelve `USER_MISMATCH` |
| `data.type` | `userSetting` |
| `data.attributes.type` | `dnd` |
| `data.attributes.dndSetting` | Objeto requerido. Envíe uno o más de `blockDirectEmail`, `blockDirectReportsEmail`, `blockEscalationEmailToMgr` y `blockSkipLevelReportsEmail`, cada uno como un booleano. Sólo cambian los valores que envíe |

Un cuerpo sin un valor DND admitido se rechaza con HTTP 400, el título `Bad request. Check url, params and headers` y el mensaje `Either some of the DND settings are not allowed or request payload not provided`.

### Resultado

**Correcto:** HTTP 200 con el recurso `userSetting` actualizado. Lea `data.attributes.dndSetting` para confirmar los valores.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Lea `GET /userSettings` y copie su `data.id` en el cuerpo. Enviar booleanos como `true` o `false`, no como cadenas.
3. La configuración Sin administrador ni autor cambia esta operación. Un token de administrador no puede cambiar la configuración de un alumno mediante esta ruta.

### Ejemplos

**Antes de realizar la prueba:** Selecciona **Alumno** y autoriza con `learner:write`. Use el `id` de su propia respuesta de `GET /userSettings`.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/userSettings
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "data": {
    "id": "48213_setting",
    "type": "userSetting",
    "attributes": {
      "type": "dnd",
      "dndSetting": {
        "blockDirectEmail": true
      }
    }
  }
}
```

**Compruebe el resultado:** Lea la respuesta o llame a `GET /userSettings` y confirme que `blockDirectEmail` es `true` y que los demás valores no cambian.

## Extremo 34

**GET /loResourceGrades/{id}**

Lea un resultado en el nivel de módulo para el alumno que ha iniciado sesión: el tiempo dedicado, el estado de aprobado, el progreso y la puntuación de un recurso de objeto de aprendizaje (módulo) en una inscripción.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 15 rpm |
| Administrador | No admitido | No aplicable |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | ruta/cadena | Obligatorio | Administración | Un identificador `learningObjectResourceGrade`. Léalo de `data.relationships.loResourceGrades.data[]` de `GET /enrollments/{id}?include=loResourceGrades` (la operación de inscripción de alumnos en la guía de objetos de aprendizaje). Utilice el ID exactamente como se devuelve |

### Comportamiento y resultado

**Correcto:** HTTP 200 con un recurso `learningObjectResourceGrade`. Consulte [Grado de recurso (`learningObjectResourceGrade`)](#resource-grade-learningobjectresourcegrade) para los campos y siga a `relationships.loResource` para identificar el módulo. No cree un ID de grado a partir de otros ID, y no divida uno para encontrar su módulo. Un grado que pertenece a otro usuario devuelve HTTP 400 con el título `User mismatch` y el mensaje `Requested grade for another user!`. Esta operación no tiene ningún parámetro `include` y es de lectura: la escritura de grado de administrador en el Extremo 21 es una operación diferente.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Vuelva a leer la inscripción del alumno con `include=loResourceGrades` y copie el ID de nota del mismo token de alumno.
3. Pida al administrador que confirme la inscripción del alumno en la instancia deseada. Pídale al autor que revise el módulo solo cuando la inscripción no tenga calificación para un módulo que usted espera.

### Ejemplos

**Antes de realizar la prueba:** Selecciona **Alumno** y autoriza con `learner:read`. Reemplace el marcador de posición por un ID de nota devuelto por la inscripción del propio alumno.

```http
GET https://learningmanager.adobe.com/primeapi/v2/loResourceGrades/<grade-id-from-enrollment>
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta abreviada**

```json
{
  "data": {
    "id": "<grade-id-from-enrollment>",
    "type": "learningObjectResourceGrade",
    "attributes": {
      "completed": true,
      "dateCompleted": "2026-11-20T10:15:00.000Z",
      "dateStarted": "2026-11-18T09:05:00.000Z",
      "duration": 2700,
      "hasPassed": true,
      "highestScore": 90,
      "maxScore": 100,
      "progressPercent": 100,
      "score": 90
    }
  }
}
```

## Solucionar errores

Compruebe el estado de la respuesta y la información de error devuelta con la solicitud. Los detalles del error pueden aparecer en `code`, `title`, `source.info` o `meta`; no todas las respuestas contienen los mismos campos. Ajuste el mensaje a los pasos siguientes.

Los errores de validación de solicitudes suelen utilizar HTTP 400 y las comprobaciones de funciones de API utilizan HTTP 401. Los errores del servicio pueden devolver otros estados, incluido HTTP 503; no clasifique cada 5xx como una respuesta solo de puerta de enlace. Inspect muestra el estado HTTP real y los campos de error disponibles.

**Importante:** Corrija los errores de validación identificables antes de volver a intentarlo. Un HTTP 400 genérico no identifica por sí mismo la causa; inspeccionar la configuración de mensajes y destinos en lugar de suponer que cada error de este tipo es permanente. No repita un cambio de puntos, grado, restablecimiento o inscripción sin comprobar el resultado anterior.

### Problema de token de acceso o de inicio de sesión (`UNAUTHORIZED_ACCESS`, HTTP 401)

1. Compruebe que la solicitud incluye `Authorization: Bearer <access-token>` y que el token pertenece a la cuenta regional correcta. Actualice un token caducado a través del flujo de OAuth compatible.
2. Un token cuyos permisos concedidos no coinciden con la función que requiere el extremo también se rechaza con HTTP 401. Pida al **Administrador de integración** que abra **Aplicaciones**, seleccione la aplicación y compruebe sus permisos de alumno o administrador. Pida al **administrador** que confirme que la persona que autoriza la aplicación tiene la función necesaria y una cuenta activa.
3. Llame a `GET /user` con el token para confirmar el usuario que ha iniciado sesión antes de repetir la solicitud original. Un autor no necesita cambiar el contenido de un curso para resolver un problema del token.

### La aplicación no puede utilizar esta operación (HTTP 401 o HTTP 403)

1. Compruebe la tabla de permisos del extremo. Un token de alumno no se convierte en un token de administrador al cambiar un ID de usuario en la dirección URL.
2. Pida al **Administrador de integración** que compruebe los permisos de la aplicación en **Aplicaciones**. Pida al **Administrador** que confirme la función de usuario prevista en **Usuarios** y el acceso aprobado para esta integración.
3. Utilice una operación admitida para ese rol. No conceda un acceso más amplio al alumno simplemente para evitar una restricción del punto final.

### El registro no está disponible (`OBJECT_DOESNT_EXIST`, HTTP 40)

1. Compruebe el host y la cuenta regionales y, a continuación, copie el ID de una respuesta de lista autorizada. Utilice el identificador completo y el tipo de recurso correcto. Un registro oculto o que falta devuelve HTTP 400 en lugar de HTTP 404.
2. Pida al **administrador** que confirme que el usuario o elemento existe en la cuenta y que el alumno tiene el acceso deseado.
3. Pida al **autor** que confirme que el contenido está publicado y que la instancia deseada está disponible. Si el registro se elimina, se retira o no se comparte intencionadamente con ese alumno, utilice el registro disponible correspondiente en lugar de volver a intentar el mismo ID.

### El usuario y el registro no coinciden (`USER_MISMATCH`, `INCORRECT_FIELD_VALUE` o un mensaje de propiedad)

1. Use `GET /user` para identificar al llamador actual. Para el acceso propio solo de alumno, utilice ese ID de usuario. Para una solicitud de administrador, confirme que la inscripción, la insignia o el registro de aptitud pertenece al usuario en la dirección URL.
2. Pida al **administrador** que confirme el alumno deseado en **Usuarios** y, cuando corresponda, la inscripción o el logro de ese alumno. Copie los ID de registro de la API de lectura específica del usuario adecuada en lugar de crearlos.
3. Corrija el par usuario/registro e inténtelo de nuevo. Para el extremo de notificaciones, utilice el identificador del llamador actual incluso con un token de administrador; un cambio de rol de autor o de interfaz de usuario no puede eliminar esa restricción de extremo.

### Falta la información requerida (`DATA_OBJECT_MISSING`, `FILED_MISSING`, `MISSING_PARAM` o falta el parámetro)

1. Compare la solicitud con el ejemplo del punto final. Proporcione los valores de ruta/consulta necesarios y la estructura de cuerpo correcta. Algunas escrituras utilizan un objeto `data`; las transacciones de punto utilizan un objeto JSON plano.
2. Si falta un campo de usuario, pídale al **administrador** que compruebe el perfil y la información de campo activo necesarios para esa cuenta. Si falta información sobre el curso o la instancia, pídele al **autor** o al **administrador** que confirme el contenido y la instancia previstos.
3. Envíe la solicitud corregida. No es necesario cambiar una configuración de la interfaz de usuario cuando el problema es simplemente un parámetro omitido o un campo de cuerpo.

### No se acepta un valor o tipo de datos (`FIELD_TYPE_INCORRECT`, `INCORRECT_FIELD_VALUE` o HTTP 400)

1. Compruebe el nombre del campo, el uso de mayúsculas, los valores permitidos y el tipo JSON en la tabla de extremos. Enviar un número como número, un valor booleano como `true` o `false` e ID como cadenas.
2. Si el valor proviene de la configuración de la cuenta, pídale al **administrador** que confirme el nombre del campo y las opciones permitidas. Si se refiere a un curso, módulo, aptitud o instancia, pídale al **autor** que compruebe que el elemento está configurado según lo previsto.
3. Recupere nuevos ID a través de la API de lectura adecuada e inténtelo de nuevo una vez corregida la solicitud. No cambie la configuración de cuenta no relacionada para pasar un valor no válido.

### No hay disponible una ruta de acceso de información relacionada (`MODEL_PATH_DOESNT_EXIST`)

1. Quite `include` y confirme que la llamada básica se realiza correctamente. Compruebe que el extremo y la función admiten `include`.
2. Utilice las relaciones de respuesta y el modelo de la referencia de la API Swagger para añadir una relación a la vez. Utilice sólo nombres de relación, no `data`, `included`, nombres de atributo o identificadores.
3. Si la ruta de acceso es válida pero hay un valor relacionado vacío, pídale al **autor** que compruebe la aptitud, insignia, instancia o asociación de contenido aplicables. Pida al **administrador** que compruebe el acceso. Un cambio de configuración no puede hacer válido un nombre de relación no admitido.

### Una ruta de acceso de inclusión es demasiado larga (`TOO_LONG_MODEL_PATH`)

1. Cuente los nombres de relación separados por puntos en cada ruta de inclusión separada por comas. Mantenga cada trazado dentro de siete segmentos.
2. Divide una solicitud larga en una inclusión más pequeña y una llamada de detalle admitida por separado. Conserve la misma cuenta y los mismos permisos de usuario.
3. No se necesita ningún cambio en la IU del administrador ni del autor para la longitud de la ruta. Confirme el acceso por separado si la solicitud más corta sigue sin poder recuperar el elemento relacionado.

### Se proporcionaron demasiados identificadores (`BAD_REQUEST`; mensaje: el número máximo de id que se pueden pasar a la vez es 10)

1. Cuente los ID enviados, incluidos los duplicados. Mantenga cada solicitud en un máximo de 10 ID y utilice el formato de lista exacto requerido por el punto final.
2. Quite las entradas vacías, corchetes o comillas de las listas de consultas separadas por comas. Conserve las matrices JSON reales únicamente donde las espera el cuerpo de la solicitud.
3. Divide búsquedas más grandes en lotes. Ninguna configuración de administrador o autor aumenta este límite de solicitudes.

### El tamaño de página solicitado es demasiado grande (`PAGE_LIMIT_OVER_MAX`)

1. Establezca `page[limit]=10` e inténtelo de nuevo. Cualquier solicitud con `include` está limitada a 10 registros por página.
2. Mantenga la misma función, los mismos filtros y los mismos valores de continuación admitidos mientras lee las páginas posteriores. Compruebe la referencia de la API Swagger antes de usar una página más grande sin `include`.
3. Ningún administrador o autor debe cambiar ninguna configuración de contenido.

### No se reconoce un campo seleccionado (`INCORRECT_FIELD_KEY` o `INCORRECT_FIELD_VALUE`)

1. Compruebe `fields[resourceType]` y los nombres de campo seleccionados en la referencia de la API Swagger. Se lee un atributo de `attributes`; no es automáticamente una relación `include`.
2. Si está trabajando con campos de usuario personalizados, pida al **Administrador** que confirme sus nombres exactos y los valores permitidos. Si falta contenido traducido, pídale al **autor** que compruebe la entrada de idioma del curso o programa de aprendizaje.
3. Corrija la selección o elimínela para inspeccionar la respuesta estándar. Se debe corregir un error ortográfico o de tipo de recurso en la solicitud, no cambiando los permisos de un alumno.

### No se admite el criterio de ordenación seleccionado (`INCORRECT_SORT_FIELD` o `SORT_FIELD_NOT_SUPPORTED`)

1. Utilice uno de los valores de ordenación enumerados para el extremo y la función. No suponga que todas las ordenaciones admiten un signo menos principal.
2. Pida al **administrador** que compruebe la inscripción del alumno y al **autor** que compruebe las fechas de instancias relevantes solo cuando falten datos esperados; una ordenación que no se muestra para el extremo no se puede habilitar mediante un cambio de interfaz de usuario.
3. Elija otra ordenación admitida. Al cambiar la fecha límite de un curso, no se habilita una ordenación que no está disponible para ese extremo o función. En `/users` y la lista de miembros del grupo, se rechaza la ordenación de `name` a menos que se habilite la ordenación de nombres heredados para la cuenta.

### No se pueden combinar filtros (`INCORRECT_FILTER`, `FILED_UNEXPECTED` o `BAD_REQUEST`)

1. Empieza con la llamada básica y añade filtros de uno en uno. Siga las reglas de puntos finales para ID, interacción y tipos de interés de aptitudes.
2. Pida al **administrador** que compruebe los valores de cuenta utilizados por el filtro, como los grupos de usuarios o la configuración de interacción.
3. Utilizar solicitudes independientes para selecciones incompatibles. Una configuración de interfaz de usuario no puede hacer válida una combinación de filtros no admitida.

### El cuerpo, método o encabezados de la solicitud son incorrectos (HTTP 400; otros estados HTTP también pueden ocurrir)

HTTP 400 puede usar `Method Not Supported`, `Unsupported Media Types`, `Missing Parameter` o `Invalid format supplied for attributes/body, please check your input payload`. Corrija la solicitud según el título y la información devueltos.

1. Compruebe el método HTTP, la dirección URL, el encabezado `Accept` y el ejemplo de solicitud del extremo. Para un cuerpo de JSON, utilice el tipo de contenido necesario y un JSON válido.
2. No mueva parámetros de consulta a un cuerpo JSON ni agregue un contenedor `data` a una operación de cuerpo plano. Compruebe los tipos de relación y los ID de ruta/cuerpo necesarios.
3. No se requiere ningún cambio de contenido de autor o administrador. Pida al **administrador de integración** que compruebe un proxy o middleware solo si está reescribiendo el método, los encabezados o el cuerpo.

### Las solicitudes se están limitando (HTTP 429)

1. Pausar solicitudes y seguir a `Retry-After` cuando se devuelva. Compruebe si el límite del punto final es por minuto o por hora.
2. Pida al **Administrador de integración** que compruebe los trabajos paralelos, las encuestas repetidas y otras aplicaciones que utilicen la misma cuenta. Reduzca las solicitudes paralelas y utilice la paginación o los lotes dentro de los límites admitidos.
3. Vuelva a intentarlo con un retardo limitado. Un autor no necesita cambiar el contenido de aprendizaje. Para una escritura con un resultado incierto, compruebe el resultado antes de volver a enviarlo.

### No se pudo completar la solicitud (`ERROR_OTHER`, `ERROR_INTERNAL`, `CREATION_FAILED` o HTTP 5xx)

1. Registre el estado de la respuesta, el mensaje de error y cualquier ID de solicitud. Elimine tokens, secretos, direcciones URL firmadas y datos personales antes de compartir diagnósticos.
2. Para obtener una respuesta HTTP 5xx o un resultado desconocido después de agotarse el tiempo de espera, compruebe si el cambio de usuario, inscripción, calificación, restablecimiento o puntos ya ha surtido efecto antes de repetirlo. Un HTTP 400 con un nombre de error genérico no identifica por sí mismo la causa. Corrija los errores de validación conocidos antes de volver a intentarlo. Algunos ejemplos son la eliminación de un usuario desconocido (&quot;No se ha encontrado el usuario&quot;). y una solicitud de nivel de módulo cuyo alumno difiera del usuario de la ruta. Corrija la solicitud en lugar de volver a intentarlo sin cambios.
3. Pida al **Administrador** que compruebe el registro de destino y al **Autor** que compruebe el contenido relacionado cuando el mensaje identifique un problema de contenido. Si el problema persiste, póngase en contacto con el servicio de asistencia de Adobe Learning Manager para proporcionarle la solicitud y la respuesta censuradas.

### Ya existe un usuario o los valores de perfil requeridos no son válidos (`ERROR_GENERIC`)

1. Compruebe el correo electrónico, `userUniqueId` y los campos personalizados obligatorios. El mismo mensaje, &quot;Ya existe un ID de correo electrónico o un UUID, o bien hay caracteres no válidos en los campos activos&quot;, abarca un correo electrónico duplicado, un ID único duplicado y caracteres no válidos en los campos activos. No vuelva a intentar la creación con una ortografía diferente simplemente para omitir una identidad existente.
2. Pida al **administrador** que busque en **Usuarios > Internos** y **Usuarios > Externos**, inspeccione el perfil coincidente y confirme los valores correctos de los campos activos. Coordine con el propietario del HR, directorio, CSV o conector cuando el sistema administre el perfil.
3. Utilice el usuario existente y una actualización compatible cuando sea apropiado. Un autor no necesita cambiar el contenido del curso. Después de agotar el tiempo de espera, confirme si el usuario se creó antes de enviar otra solicitud de creación.

### Se rechaza una actualización de perfil o un cambio no está visible

1. Haga coincidir `data.id` con el Id. de usuario de la dirección URL y envíe solo los campos admitidos por el llamador. Un alumno puede actualizar sus preferencias admitidas, no todos los campos devueltos en un perfil, y el PATCH del administrador cambia un conjunto diferente de campos (consulte el Extremo 8).
2. Pida al **administrador** que abra la vista **Editar perfil** del usuario y compruebe los valores deseados, el estado de la cuenta actual, los campos activos obligatorios y el sistema propietario de esos detalles. El PATCH nunca cambia el estado de un usuario; se omite un valor `state` en el cuerpo.
3. Vuelva a leer el perfil después del procesamiento. Si una integración ascendente restaura un valor anterior, resuelva el conflicto de propiedad de los datos. No se requiere ningún cambio de autor para un campo de perfil de usuario o un error de permiso.

### Una solicitud de inscripción está bloqueada

1. Confirme que el usuario de destino, complete `loId` y que coincida con `loInstanceId`. Estas operaciones de inscripción de usuarios requieren acceso de administrador; La creación utiliza parámetros de consulta, no un cuerpo JSON.
2. Pida al **administrador** que inspeccione la inscripción del alumno en la instancia del curso o programa de aprendizaje deseado y compruebe las restricciones de licencias, fechas límite, aprobaciones o cuentas identificadas por la respuesta.
3. Pida al **autor** que compruebe la publicación, la configuración de la instancia, el tipo de inscripción y los requisitos previos. Vuelva a intentar el flujo de trabajo compatible después de confirmar la configuración deseada. La desinscripción de ayudas de trabajo y el PATCH de inscripción no de cursos no se habilitan al cambiar la configuración de la interfaz de usuario.

### La actualización de la fecha de acceso al curso falla

1. Utilice el mismo ID de inscripción en la URL y en el cuerpo. Proporcione `attributes.lastAccessDate` como una marca de tiempo ISO 8601 válida a más tardar el `2038-01-19T03:14:07.000Z`.
2. Pida al **administrador** que confirme la inscripción del alumno en el curso y la fecha de finalización de acceso al contenido prevista. Esta no es una marca de tiempo vista por última vez ni una actualización de finalización general.
3. Corrija la fecha o el destino de la solicitud y lea de nuevo la inscripción. Un autor no necesita cambiar el contenido del curso para corregir una fecha incorrecta o un tipo de objeto de aprendizaje no admitido.

### Se rechaza un reinicio del módulo

1. Utilice un curso y su `loResourceId` actual. En una solicitud de alumno, use el propio identificador del autor de la llamada (de lo contrario, `BAD_REQUEST` &quot;Id. de usuario no válido&quot;) y proporcione `i_qp_reset`, `i_qp_started_time` en segundos de época y `close`. En el caso de una solicitud de administrador, los nombres de error `UNENROLLED_COURSE`, `COURSE_MODULE_MISMATCH` y `MODULE_RESET_NON_EXCLUSIVE_COURSE` señalan a la inscripción que falta, a un módulo que no está en la lista de módulos actual del curso y a un curso que pertenece a un programa de aprendizaje o una certificación.
2. Pida al **administrador** que confirme que el alumno está inscrito, que el módulo seleccionado pertenece a esa instancia del curso y que la acción de restablecimiento está disponible para esa inscripción. Compruebe si el curso forma parte de un programa de aprendizaje o certificación y si se han desactivado o agotado varios intentos.
3. Pida al **autor** que confirme la versión del módulo y la configuración de reinicio o intento múltiple correspondiente. No cambie la finalización o el abono simplemente para omitir una restricción de restablecimiento. Compruebe el intento actual antes de repetir una solicitud de restablecimiento incierta y lea el cuerpo de la respuesta, no solo el estado.

### Se rechaza un grado de módulo o el progreso no es el esperado

1. Haga coincidir la ruta de acceso del alumno con la relación `learner` y use los `course`, `module` y, para la inscripción de varias instancias, los `courseInstance` ID correctos. Suministre los indicadores y las puntuaciones de los grados previstos. Un alumno del cuerpo que difiera de la ruta de acceso que el usuario devuelve HTTP 400 (`ERROR_INTERNAL`) antes de escribir nada; corrígelo en lugar de volver a intentarlo.
2. Pida al **administrador** que confirme la inscripción del alumno en la instancia seleccionada. Pida al **autor** que compruebe la versión del módulo, los requisitos de finalización, los criterios de aprobación y la configuración del libro de calificaciones, según corresponda.
3. Lea la nota o inscripción procesada antes de reintentarlo. El identificador de la respuesta no es un ID de nota guardado y no significa que todos los cursos, aptitudes, insignias y notificaciones ya se hayan actualizado. Si se utiliza la atribución de origen, proporcione los dos parámetros de origen admitidos juntos.

### Los puntos de interacción se rechazan, faltan o se duplican

1. Para puntos externos, envíe JSON planos con `userId`, una marca de tiempo ISO válida en `eventTime`, entero `points` de 1 a 100000 y un `source` de un máximo de 128 caracteres. Compruebe `eventTime` usted mismo, porque la API registra un valor no analizable en 1970-01-01 en lugar de rechazarlo. Para canjear, envíe el valor `pointsToBeRedeemed` aprobado en el cuerpo plano requerido.
2. Pida al **administrador** que compruebe **Interacción > Configuración**, incluida la **Característica de interacción**, el ámbito y la configuración de confidencialidad del alumno interno o externo al que va destinado. Compare los puntos ALM del alumno con los registros de recompensas externos.
3. Compruebe si la adjudicación o el canje anteriores ya se han aplicado antes de volver a enviarla. Mantenga su propia referencia de evento/canje para evitar duplicados. Un autor no necesita cambiar el contenido de aprendizaje para corregir el formato de solicitud de puntos o la autorización de recompensa.

### Faltan los intereses de aptitudes o aptitudes ganadas

1. Use `filter.skillInterestTypes=ADMIN_DEFINED` o `INDUSTRY_ALIGNED` para intereses y el propio identificador del autor de la llamada para solicitudes de alumnos. Lea `userSkills` por separado cuando necesite logros o progreso.
2. Pida al **administrador** que compruebe las definiciones de aptitudes de la cuenta y si los alumnos tienen disponibles aptitudes adaptadas al sector (cuando no lo están, la solicitud devuelve `EXTERNAL_SKILLS_UNSUPPORTED`). Para obtener una aptitud ganada, pídele al **Autor** que compruebe el nivel de aptitud y los créditos asignados al contenido completado.
3. Repita la lectura correcta después de confirmar el resultado de aprendizaje. Un interés por sí solo no concede créditos ni prueba que se ha alcanzado un nivel de aptitud.

### Faltan las notificaciones o falla la solicitud del usuario incorrecto

1. Use `GET /user` y solicite notificaciones para ese mismo ID de usuario, incluso con un token de administrador. Compruebe `read`, `announcementsOnly`, `language` y los canales seleccionados.
2. Pida al **administrador** que compruebe la audiencia de notificación o anuncio relevante para el evento. Para conocer la hora del recordatorio del curso, pregunta al **Administrador** o al **Autor** si desea comprobar las **alertas de notificación** en la instancia del curso en cuestión.
3. Utiliza un cursor devuelto y busca páginas repetidas. Un cambio de función de interfaz de usuario no puede hacer que este extremo lea la bandeja de entrada de otro usuario y la lista de notificaciones no los marque como leídos o enviados.

### Se rechaza una solicitud de autoservicio de alumno (avatar, calendario, actualización de notificación, configuración o grado de recurso)

1. Compruebe el funcionamiento de la carrocería. La carga del avatar toma un objeto JSON plano con `imageUrl`. Una actualización de notificación toma un cuerpo JSON:API-style con `attributes.read`. Marcar lectura toma una matriz JSON sencilla con `Content-Type: application/json;charset=UTF-8`. Una actualización de configuración toma `data.id` con el formato `<userId>_setting` y un objeto `dndSetting` con al menos un valor booleano.
2. Utilice el ID del alumno que ha iniciado sesión. Otro usuario devuelve `Unauthorized Access` para una actualización de notificación y `USER_MISMATCH` para lectura de marcas, una actualización de configuración y un grado de recurso. Estas operaciones no aceptan un token de administrador.
3. Para el calendario, envíe una ventana y siga sus reglas: `year` necesita `month`, `currentMonthOnly` no está combinado con `month`, `year` o `quarter`, y `month` no está combinado con `quarter`. Pida al **administrador** que compruebe las inscripciones del alumno, el acceso al catálogo y la fecha de inicio financiero. No se necesita ningún cambio de autor para un error de formato de solicitud.

### Ejemplos de respuesta

Utilice el estado HTTP y los detalles de la respuesta para elegir los pasos de solución de problemas adecuados. En el ejemplo siguiente se muestra una respuesta de error. Una respuesta correcta vacía no necesita ser analizada como JSON.

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "48213"}
}
```

## Notas importantes de uso

1. Las operaciones de usuario tienen permisos diferentes. Algunas son de solo administrador y varias operaciones del alumno se limitan a la propia información del autor de la llamada. Compruebe cada extremo antes de elegir los permisos de la aplicación.
2. **El administrador no es una anulación de datos ilimitada.** Las notificaciones son de solo uso propio incluso bajo admin:read; las comprobaciones de propiedad de registros/usuarios aún se aplican a inscripciones, aptitudes e insignias.
3. **Los ámbitos de lectura enumerados en una operación de restablecimiento no garantizan la seguridad del restablecimiento.** Clasifíquelo por su cambio y use un flujo de trabajo autorizado explícitamente.
4. **Los modelos de lectura no son listas de permitidos de escritura.** Un PATCH de perfil de alumno no se puede crear editando campos de usuario arbitrarios devueltos.
5. **El usuario actual frente al usuario de destino importa.** /user no tiene destino de ruta. /users/{id} es una lectura de destino explícito con comprobaciones de visibilidad.
6. **Las poblaciones internas y externas no son intercambiables.** La visibilidad del alumno externo puede estar limitada por el perfil de inscripción y el POST/usuarios solo crea INTERNAL.
7. **La detección de usuarios puede devolver el éxito vacío intencionadamente.** Las reglas de población y visibilidad social/interacción de la cuenta pueden restringir la lista de alumnos independientemente de una autenticación válida.
8. Se censuran **campos de usuario del mismo nivel.** Una lista de campos compartidos en la referencia de API no garantiza el acceso del alumno al correo electrónico, el ID exclusivo, las funciones, los campos activos o personalizados, el perfil, la configuración regional o zona horaria, la fecha del último inicio de sesión o el responsable de otro usuario. La relación de cuenta no se censura.
9. **Los campos activos son de configuración de cuenta.** Los nombres/valores de los campos, la editabilidad, los identificadores requeridos y la propiedad de la cadena principal difieren; la carga de una cuenta no es la lista de campos de otra cuenta.
10. **El PATCH nunca cambia de estado y las dos funciones editan campos diferentes.** Se omite un valor `state`. El PATCH de administración no es un superconjunto de PATCH de alumnos, y el procesamiento de campos asíncronos condicionales es un motivo para la lectura en lugar de una suposición de actualizaciones parciales atómicas.
11. **Las cinco rutas de inscripción de usuarios son solo de administrador.** Un userId propio no los convierte en puntos finales de alumno.
12. **La creación de la inscripción usa parámetros de consulta.** Un cuerpo de JSON copiado de una API diferente se puede ignorar o se puede producir un error de enlace.
13. **El PATCH de inscripción es solo lastAccessDate del curso.** Ese campo es la fecha de finalización de acceso al contenido, no la última actividad, progreso, puntuación o estado de finalización.
14. **Las operaciones de inscripción de ayudas de trabajo no son simétricas.** Ser listable/creable a través de una ruta de inscripción genérica no permite la desinscripción de ayudas de trabajo.
15. **Varias instancias requieren una identidad explícita.** Una inscripción de objeto de aprendizaje principal no es el historial completo de varias instancias. La atribución de grado de módulo necesita courseInstance para la inscripción de varias instancias. Una inscripción adicional necesita `allowMultiEnrollment=true` en la operación del administrador, tiene su propio identificador de inscripción y no está en la lista predeterminada. Eliminar la inscripción primaria puede promover una adicional.
16. **El reinicio del módulo es solo para cursos y específico de funciones.** El alumno controla que las marcas de referencia de API opcionales sean necesarias en la práctica; El restablecimiento del administrador rechaza cursos que forman parte de un programa de aprendizaje o una certificación.
17. **El grado del módulo no es parcial.** Las marcas/puntuaciones que faltan se convierten en falsas/cero. Crear un estado previsto completo y utilizar las relaciones exactas entre curso/módulo/courseInstance.
18. **La respuesta de grado se hace eco de la solicitud.** Su identificador no es un ID de nota guardado, una transcripción recalculada ni una prueba de que cada insignia, aptitud o notificación descendente sea visible de inmediato.
19. **Los intereses no son logros.** skillInterests y userSkills responden a diferentes preguntas; la compatibilidad adaptada al sector es una dependencia y el tipo de interés es obligatorio.
20. **La paginación de la lista de insignias difiere según la función.** Desplazamiento del alumno, cursor del administrador; Las insignias por objeto de aprendizaje son de solo administración y se indica que &quot;no hay ninguna adjudicación&quot; como HTTP 400. Ningún cursor debe describirse como una posición guardada para una sincronización posterior.
21. **Las aserciones no son descargas.** assertionUrl apunta a JSON, no a una imagen o PDF hechos un bake. Las ilustraciones son una definición de insignia, no una credencial descargable específica del alumno de forma automática.
22. **La GET de notificación es de sólo lectura.** No marca leer ni enviar mensajes; un flujo de notificación no es un libro mayor canónico de finalización/adjudicación.
23. **Los cursores de notificación mal formados pueden repetir datos.** Un cursor no numérico vuelve a la primera página; vigilar localmente y detectar la continuación repetida.
24. **Los errores de ámbito y visibilidad pueden ser 400.** No todas las condiciones adyacentes a la autorización utilizan 401, y los registros que faltan normalmente no utilizan 404.
25. **Las formas de respuesta al error varían.** Controle código, título y origen de nivel superior, diagnósticos de metadatos, escrituras correctas vacías y puertas de enlace que no sean JSON.
26. **Los extremos de página publicados y el comportamiento real pueden diferir.** Utilizar 10 de forma portátil; algunas listas aceptan hasta 100 sin incluir y cualquier solicitud con incluir está limitada a 10. Los ID de lote permanecen separados.
27. **Las tasas tienen unidades.** 500 rph es mucho más apretado que 500 rpm. No paralelice una exportación por usuario como si cada punto final compartiera una cuota.
28. **Los eventos de punto externo son sensibles a duplicados.** No se ha establecido aquí ninguna clave de prevención de duplicados ni propiedad de ID de evento; la marca de tiempo o el origen no son una garantía de desduplicación.
29. **El canje no es un ajustador de saldo total.** Mantener la aprobación/cumplimiento de recompensas y un registro de procesamiento; no utilice valores negativos o ambiguos como API de restablecimiento de puntos.
30. **Eliminar no es purgar.** La eliminación de usuarios es una eliminación suave y no una promesa de eliminación irreversible en la identidad, los informes, el aprendizaje histórico o todos los sistemas conectados.
31. **La creación no ha completado el registro.** Un registro creado no es una prueba de la verificación por correo electrónico, el inicio de sesión, la incorporación finalizada ni el derecho automático al contenido.
32. **La detección de cuentas de correo electrónico no es autenticación.** Una asociación de cuenta no establece un usuario que haya iniciado sesión ni autoriza la lectura del perfil de esa persona.
33. **Los premios configurados y los reales obtenidos difieren.** Una insignia o aptitud en la configuración del curso no es la prueba de que un usuario la haya obtenido; escribir un grado puede tener efectos descendentes regidos por reglas de finalización.
34. **Los modelos de lectura retrasada necesitan comprobaciones de resultados.** No es necesario actualizar al mismo tiempo el procesamiento de los campos de cuenta, los informes, la caché y los logros; aquí no se publica ningún compromiso de propagación universal.
35. **Las operaciones de autoservicio de los alumnos son solo para alumnos.** El avatar, el calendario, el detalle de la notificación, la actualización de la notificación, la marca de lectura, la configuración y las lecturas de nivel de recurso (puntos finales 26 a 34) no están disponibles en el contexto del administrador. Un token de administrador no puede actuar en nombre de un alumno a través de él.
36. **Algunas de las nuevas escrituras no devuelven ningún cuerpo.** La actualización de la notificación y la devolución de marcado-lectura son HTTP 204. La carga y eliminación de avatares devuelven el recurso del usuario y la actualización de configuración devuelve la configuración. No necesita JSON de un 204.
37. **Mark-read no es JSON:API.** Se necesita una matriz JSON sin formato con el tipo de contenido `application/json`, a diferencia de las demás operaciones de escritura de esta guía.
38. **El calendario es una ventana, no una fuente.** No tiene paginación; elija un mes, un trimestre, un año con mes o un mes actual. Una lista vacía no es prueba de que no haya sesiones.

### Comportamiento de IU frente a comportamiento de API

| Observación de IU | Interpretación de API | Acción correcta |
| --- | --- | --- |
| El administrador puede crear perfiles de registro externos | El POST/usuarios sigue aceptando solo INTERNO | Utilizar el flujo de trabajo de incorporación externo compatible |
| La interfaz de usuario muestra el nombre de un compañero | El perfil del alumno puede censurar campos personalizados o de correo electrónico | Renderizar campos opcionales y respetar la privacidad de los compañeros |
| El usuario puede editar las preferencias del perfil seleccionado | El PATCH del alumno no es un administrador arbitrario para editar su perfil | Utilizar el conjunto de campos específicos de la función y la capacidad de actualización automática configurada |
| UI ofrece muchas acciones de inscripción | Estas rutas tienen ámbitos de administración y limitaciones específicas del tipo | Utilizar la operación autorizada real y validar la identidad de la instancia |
| IU muestra la actividad &quot;último acceso&quot; | La inscripción de API lastAccessDate aquí significa la fecha de finalización de acceso | Utilizar un campo de actividad o informe admitido por separado para la última hora vista |
| El alumno ve varios intentos | Los controles de restablecimiento del alumno administran el comportamiento de intento de cierre/nuevo | Usar segundos de época reales y corregir la prioridad de cierre |
| El administrador tiene una opción de restablecimiento | La inscripción del curso, el módulo, la versión y las comprobaciones de certificación o del programa de aprendizaje pueden rechazar la llamada de la API | Comprobar requisitos previos antes de ofrecer el restablecimiento |
| La interfaz de usuario muestra una aptitud como un interés | Puede que no se logre y puede que no tenga fechaLogrado | Leer skillInterests por separado de userSkills |
| La interfaz de usuario descarga una insignia de PDF/imagen | userBadge devuelve la URL de aserción y la definición relacionada | No sustituir el JSON de aserción por la descarga de IU |
| El administrador puede ver los datos de la organización | El extremo de notificaciones sigue comprobando el ID de usuario automático | No cree un proxy de bandeja de entrada de usuario arbitrario |
| La interfaz de usuario actualiza una visualización de puntos/recompensas | El premio externo y la redención son escrituras distintas | Mantén un diario de eventos/canje y comprueba el resultado de resultados ambiguos |
| La IU tiene administración de eliminación/purga | El usuario DELETE es un flujo de trabajo de eliminación suave, no de purga documentada | Seguir acciones de ciclo de vida/retención admitidas |

## Crear flujos de trabajo comunes

### Panel y perfil de alumno autenticado

1. Identidad de Bootstrap con GET/usuario y conservar el contexto real del autor de la llamada/cuenta.
2. Recupere la insignia personal, el interés de la aptitud, la aptitud, el grupo y los datos de notificación utilizando la paginación específica de función y los filtros necesarios de cada extremo.
3. Mantén la distinción entre interés y logros, y la definición de insignia frente al premio obtenido.
4. Procese normalmente los campos que faltan o se han censurado y las listas vacías; inspeccionar errores de carga parcial.
5. Actualice solo las preferencias de alumno admitidas mediante el PATCH /users/{id} con el ID propio del autor de la llamada; volver a leer valores afectados por el procesamiento de campos asíncronos o configurados.

**Dependencias:** alumno autenticado con licencia, funciones de cuenta, intereses, grupos o contenido configurado. **Evita:** credenciales de administrador en el código del navegador, selectores de usuarios arbitrarios, un esquema de paginación copiado en todas partes y campos de actividad/logro fabricados.

### Aprovisionamiento controlado de usuarios internos

1. Determine el origen de la identidad autorizada y una asignación de persona estable del lado de la integración.
2. Cree POST/usuarios sin data.id y los valores necesarios INTERNAL/name/email más los campos admitidos requeridos por la cuenta.
3. Si se realiza correctamente, persista el ID de ALM devuelto. Realice actualizaciones de administrador/campo/perfil compatibles por separado solo cuando estén autorizadas y sean propiedad de esta integración.
4. Después de agotar el tiempo de espera, determine si el registro ya existe antes de volver a intentarlo. No cambie el correo electrónico/UUID de forma ocasional para &quot;hacer que la creación funcione&quot;.
5. Verificar el registro/inicio de sesión/derecho por separado; un recurso de usuario devuelto no completa todas las tareas de incorporación.

**Dependencias:** directiva de campo activo/ID único, administrador válido, propiedad del conector de identidad, permisos de OAuth. **Evite:** tratar al POST como una API de registro externa o de adición o actualización.

### Lista administrativa y auditoría de grupo

1. Usar lecturas de usuario administrador y miembro de grupo; mantenga separadas las solicitudes de filtros de directorios y de interacción.
2. Recorre las páginas con los límites reales de continuación/desplazamiento admitidos y la ordenación actual de ID.
3. Compara la pertenencia a grupos y el estado de los usuarios sin sumar duplicados como personas distintas.
4. Controlar los cambios del ciclo de vida y los registros eliminados u ocultos de forma deliberada; no llame a la exploración de lectura fuente de eliminación duradera.
5. Censurar campos personales o personalizados en registros/exportaciones y acceso a informes de ámbito.

**Dependencias:** identificadores de grupo, permisos de cuenta y directiva de retención/privacidad válidos. **Evita:** una exportación de directorio de alumno, suposiciones de ordenación de nombres obsoletas y el tratamiento de grupos de solo lectura como editables directamente.

### Asignar un curso y verificar la inscripción de instancias real

1. Descubre el curso previsto y sus instancias mediante las API de contenido.
2. Validar el usuario/cuenta de destino y la directiva de asignación; elija explícitamente el comportamiento allowMultiEnrollment. Utilice `true` solo para agregar una inscripción en una segunda instancia para un alumno que ya tiene una inscripción principal activa en el curso.
3. POST los parámetros de consulta de inscripción de administrador.
4. Conserve el ID de inscripción devuelto, léalo de nuevo con learningObject/loInstance includes e inspeccione su estado real.
5. Compruebe la inscripción actual antes de volver a enviar una asignación ambigua. Haz que los cambios en la fecha límite de finalización/calificaciones y acceso al contenido sean independientes de la asignación.

**Dependencias:** publicación, configuración de instancia, validez de usuario, licencias/fechas límite/directiva, configuración de inscripción múltiple. **Evita:** identificadores de instancia calculados y tratando 200 como prueba de una nueva inscripción completada.

### Cambiar la ventana de acceso a un curso

1. Lea la inscripción del usuario correcto y confirme que el destino es una inscripción de curso.
2. Obtener aprobación para la fecha de finalización de acceso al contenido prevista.
3. LastAccessDate del PATCH con el ID de URL/cuerpo coincidente y una marca de tiempo ISO válida dentro del límite máximo de 2038.
4. Vuelva a leer la fecha; no infiera un cambio en la fecha límite de finalización o en la última actividad vista.

**Dependencias:** autorización de cuenta y directiva de acceso prevista. **Evite:** campos de progreso o finalización arbitrarios y destinos que no son de curso.

### Ingesta de grado de módulo externo

1. Asigne el alumno externo, el curso, la instancia del curso y el módulo a las identidades exactas de recursos de grado admitidas.
2. Leer/construir el indicador/puntuación/estado de marca de tiempo completo previsto; no emita cargas parciales de solo puntuación.
3. Proporcione las relaciones de alumno/módulo/curso y la instancia necesaria para la inscripción de varias instancias.
4. Publicar con atribución de origen autorizada solo cuando se necesiten ambos parámetros de origen admitidos.
5. Comprobar la inscripción/calificación/informes después del procesamiento; el identificador/carga útil de la respuesta no es una transcripción recalculada autorizada.

**Dependencias: inscripción**, versión de contenido correcta, reglas de finalización/libro de calificaciones, autoridad de escritura. **Evita:** reintentos a ciegas, instancias incorrectas y el tratamiento de la ingesta de grados como método abreviado de emisión de insignias.

### Flujo de trabajo de soporte de restablecimiento seguro

1. Compruebe el alumno/inscripción, la versión del módulo/recurso del curso, el intento actual y la política de restablecimiento permitida.
2. Distingue los controles de intento de cierre/nuevo del alumno del restablecimiento administrativo.
3. Para el flujo de alumnos, proporcione segundos de la época real y valores booleanos explícitos; entienda la prioridad estrecha.
4. En el flujo de administración, compruebe la restricción del curso de certificación/programa de aprendizaje y la configuración de intentos (varios intentos deshabilitados o agotados).
5. Confirmar el progreso o el resultado del intento antes de cualquier repetición; conservar una pista de auditoría censurada de intención de restablecimiento aprobada.

**Dependencias:** destino de solo curso, registro válido, configuración de cuenta/restablecimiento de contenido/intento. **Evite:** tratar el restablecimiento como de solo lectura debido a sus ámbitos de lectura y marcas de tiempo fabricadas.

### Puente de eventos de interacción externa

1. Valide eventos externos de confianza mediante un ID de evento externo estable en su propio sistema.
2. Mantener un registro de desduplicación/procesamiento duradero; registra el alumno, el tiempo, los puntos y el origen exactos.
3. Envíe JSON sin formato con los cuatro campos, puntos enteros 1.100000, origen &lt;=128 caracteres y una marca de tiempo de evento válida que haya validado usted mismo (la API acepta una hora no analizable).
4. Marque los resultados inciertos para las comprobaciones de resultados en lugar de reproducirlos inmediatamente.
5. Mantenga los premios por puntos separados de la canje, la puntuación de tareas nativas, las habilidades, las insignias y la finalización del aprendizaje.

**Dependencias:** autorización de recompensa, configuración de interacción de cuenta, alumno de destino válido. **Evite:** suponiendo que source+timestamp es una clave de prevención de duplicados admitida por el servidor.

### Canje de recompensa autorizado

1. Autenticar/autorizar la selección del solicitante y recompensar en un motor de confianza.
2. Compruebe la política de cuentas/saldos admitida y cree su propio registro de intención de canje.
3. Envíe el campo pointsToBeReamed requerido en admin:write.
4. Aceptar una respuesta vacía correcta; compruebe el cumplimiento y señale los resultados a través del flujo de trabajo compatible.
5. No canjear nunca dos veces después de agotar el tiempo de espera sin comprobar si se ha aplicado la acción anterior.

**Dependencias:** política de recompensas/equilibrio, administración segura, mantenimiento de registros y requisitos de privacidad. **Evite:** identificadores de usuario arbitrarios proporcionados por el cliente, trucos con puntos negativos o una expectativa total devuelta que no está en la referencia de API.

### Uso compartido de credenciales sin exponer el directorio de usuario

1. Utilice lecturas autorizadas de autoadministración para resolver la insignia y la definición de usuario reales.
2. Añada include=learner solo cuando se requiera y se permita un nombre consentido.
3. Vincula una referencia de uso compartido a un alumno/premio autorizado; publicar sólo los campos de presentación aprobados.
4. Soporte de caducidad/revocación y verificación del emisor/proveedor de uso para la validez.
5. No exponga un proxy de token de administrador anónimo ni una fuente de alumno genérica; confirme que se admite el uso compartido externo previsto.

**Dependencias:** consentimiento, adjudicación legítima, controles de privacidad, verificación de proveedores. **Evita:** divulgación completa de usuario incluido, suposiciones de aserción como PDF e ID de adjudicación pública sin restricciones.

### Consultar las notificaciones de un alumno

1. Enumere las notificaciones del alumno que ha iniciado sesión (extremo 22), por ejemplo, con `read=false`, y mantenga los identificadores devueltos.
2. Abra una notificación por su ID (extremo 29) cuando la aplicación necesite el mensaje completo y sus referencias.
3. Cuando el alumno lo lea o actúe en él, envíe `PATCH` (extremo 30) con `read` y, si corresponde, `actionTaken`. Para borrar un lote, envíe un `PUT` (extremo 31) con una matriz JSON de identificadores.
4. Vuelva a mostrar las notificaciones con `read=false` para confirmar el resultado. Considere HTTP 204 como correcto y no analice un cuerpo.

**Dependencias:** un token de alumno con `learner:read` y `learner:write`, y el ID de alumno que inició sesión de `GET /user`. **Evita:** un token de administrador, un ID de usuario en la ruta de detalle de la notificación y una solicitud de marcado-lectura por notificación.

## Resolver problemas y prepararse para el inicio

### Tabla de solución de problemas

| Síntoma | Explicación/acción probable |
| --- | --- |
| La solicitud de inscripción de alumnos falla incluso con su propio ID | Estas cinco rutas de inscripción de usuarios son solo para administradores |
| Fallo de notificaciones del administrador para otro usuario | La comprobación de sólo lectura se aplica a ambas funciones |
| /users devuelve una lista de alumnos vacía | La visibilidad puede depender de la interacción/población social y de usuarios; error de token no automático |
| Falta otro correo electrónico/funciones/responsable de usuario | censura de campos de compañeros del alumno; la lista de campos compartidos no garantiza esos valores |
| error de consulta de usuario ids | Lote > 10 o combinado con filter/userId; separar la búsqueda directa de las vistas de interacción. Cada valor debe ser un ID de usuario, correo electrónico:<address> o uuid:<unique ID>, con : codificado como %3A en la dirección URL |
| gamificationAll falla como administrador | Solo está disponible en el contexto del alumno, a pesar de aparecer en la lista de campos de administrador |
| La ordenación de nombres falla | Rechazado de forma predeterminada; usar id/-id donde se publique |
| Fallo de desplazamiento grande | /users límite de desplazamiento (500 de forma predeterminada, puede variar según la cuenta); usar la paginación del cursor con sort=id para administradores |
| Error al crear el usuario con EXTERNAL | operación sólo INTERNA; utilizar incorporación externa compatible |
| La creación de usuario mínima sigue fallando | Campos activos, UUID, colisión de identidades, responsable o directiva ascendente requeridos por la cuenta |
| Los cambios de perfil desaparecen más tarde | Otro origen de HR/directorio/conector puede poseer y sobrescribir campos |
| El PATCH del alumno ignora los campos de administrador copiados | Subconjunto editable estrecho; el modelo legible no es una lista de campos aprobados de escritura |
| El PATCH no ha cambiado el estado del usuario | El PATCH ignora el estado; el estado no se puede cambiar con esta operación |
| Los campos activos actualizados no se reflejan inmediatamente | Procesamiento/caché asíncrono condicional; releer sin suponer un retraso fijo |
| El usuario de DELETE se ha realizado correctamente pero el análisis de JSON falla | Contenido explícito 204/no en la API |
| El usuario de DELETE devuelve 400 &quot;No se ha encontrado el usuario.&quot; | Id. de usuario desconocido; la condición no es temporal, por lo que debe corregir el ID |
| La anulación de la inscripción no devuelve datos | El cuerpo vacío exitoso puede ser normal; no requieren datos JSON:API |
| falla la desinscripción de jobAid | Esta API no admite explícitamente |
| Faltan cursos en la lista de inscripción de administradores | De forma predeterminada, oculta los cursos realizados mediante inscripciones en programas de aprendizaje o certificaciones, y los programas de aprendizaje anidados en otro; también pueden faltar inscripciones adicionales creadas con allowMultiEnrollment=true |
| El PATCH de inscripción de la puntuación/progreso no hace nada | El cambio admitido es sólo lastAccessDate del curso |
| lastAccessDate tiene un aspecto diferente al de la última actividad de IU | Significa la fecha de finalización del acceso al contenido, no la última vez que se visualiza |
| Fecha de PATCH de inscripción rechazada | Formato ISO obligatorio/límite superior 2038-01-19T03:14:07.000Z |
| El restablecimiento falla sin booleanos de alumno/tiempo | La referencia de API los marca como opcionales, pero las solicitudes de los alumnos los requieren |
| Restablecer rechaza un curso visible | Restricción de registro/módulo/versión, objetivo no del curso o programa de aprendizaje/certificación |
| Tiempo de intento incorrecto tras el restablecimiento | Milisegundos de época enviados en lugar de segundos, tiempo fabricado o prioridad de cierre incomprendidos |
| La lista de aptitudes e intereses falla | Falta el filtro ADMIN\_DEFINED/INDUSTRY\_ALIGNED o la función está deshabilitada |
| Existen intereses, pero no fecha de logro de aptitudes | El interés no se logra con la habilidad; inspeccionar aptitudes de usuario por separado |
| La paginación de la lista de insignias difiere por token | Desplazamiento del alumno frente al cursor del administrador |
| La llamada de insignia por objeto devuelve 400 &quot;No existe ninguna insignia de usuario...&quot; | El usuario no tiene ninguna asignación para ese objeto de aprendizaje o loId carece de su prefijo de tipo (por ejemplo, course:77341). |
| Descargas de aserción de insignia JSON | Previsto; no es una imagen/PDF hecha un bake |
| Aptitud de usuario/ID de insignia rechazada en Admin Console | El registro debe seguir perteneciendo al usuario o cuenta de destino |
| Repetición de la primera página de notificación | Un cursor no numérico se restablece en cero; validar y detectar la repetición |
| La solicitud de calendario devuelve 400 | `year` necesita `month`; `currentMonthOnly` no se combina con `month`, `year` o `quarter`; `month` no está combinado con `quarter`; se rechaza una ventana con más de dos años de antelación |
| La lista de calendarios está vacía | Una lista vacía no es prueba de que no haya sesiones: compruebe la ventana, `filter.catalogIds`, `filter.allSessions` y las inscripciones del alumno |
| La carga de avatar devuelve 400 con `Missing attribute imageUrl in the request body` | Enviar un objeto JSON plano con un objeto `imageUrl` no vacío |
| El PATCH de notificaciones o la marca de lectura no devuelve ningún cuerpo | HTTP 204 es la respuesta de éxito; no analizar JSON |
| Se rechazó la actualización de lectura o configuración con discrepancia del usuario | Utilice el ID del alumno que ha iniciado sesión; para la configuración, `data.id` es `<userId>_setting` |
| No se crea la inscripción adicional | El POST administrador necesita `allowMultiEnrollment=true`, una inscripción principal activa en otra instancia, un curso que permita la inscripción múltiple y una instancia que active la inscripción inmediatamente |
| No hay ningún evento de notificación | El canal/configuración/generación/filtro/historial no es una garantía completa del historial de aprendizaje |
| La escritura de calificación restablece inesperadamente los indicadores/puntuaciones | Campos omitidos asignados a false/zero; construcción del estado previsto completo |
| El grado devolvió un ID, pero la finalización descendente difiere | La respuesta se hace eco de la solicitud; comprobar la inscripción/grado/informe procesados reales |
| Grado de varias instancias aplicado a un contexto incorrecto | Falta la identidad del módulo o la instancia del curso o es incorrecta |
| Puntos canjeados/externos duplicados | Se reprodujo una solicitud ambigua sin comprobaciones de resultados; no se ha establecido ninguna prevención de duplicados en la referencia de API |
| Los puntos externos muestran una fecha de 1970 | La API acepta un eventTime no analizable y lo registra en 1970-01-01; forzar validación de entrada local estricta |
| Rechazo del cuerpo de puntos externos | Forma plana, los cuatro campos, entero 1.100000, origen &lt;=128, cadena userId y origen |
| Error en el éxito vacío | Variable sin cuerpo de respuesta; descodificar cuerpo sólo cuando no esté vacío |
| 400 usados en lugar de 404/409 esperado | Asignación de errores de aplicación; inspeccionar código/título/origen/meta disponible |
| Cliente de bloqueos de error de puerta de enlace no JSON | Conservar el diagnóstico de estado/censurado antes de analizar las hipótesis |
| El administrador exporta las limitaciones rápidamente | Comprobar la velocidad frente a las rpm y las cuotas compartidas; solicitudes de ritmo |

### Antes de publicar

Utilice la siguiente lista de comprobación en una cuenta de prueba que represente los flujos de trabajo de alumno y administrador previstos.

- [ ] Corrija la cuenta regional, los permisos de OAuth/las funciones efectivas y el uso del alumno con licencia.
- [ ] Alumnos internos y externos independientes, incluidos diferentes perfiles externos, además de ejemplos de autores/instructores cuando sea relevante para la visibilidad.
- [ ] Perfil propio, perfil de igual a igual permitido, igual oculto, perfil de administrador y comprobaciones de censura de campos confidenciales.
- [ ] grupos válidos o no válidos, grupos derivados de reglas o de solo lectura, grupos de anuncios específicos y al menos dos páginas de usuarios o miembros.
- [ ] Búsqueda de usuario con identificadores por id. de usuario, correo electrónico:<address> y uuid:<unique ID>, incluida una lista mixta y un valor desconocido.
- [ ] Usuario creado con campos/identificador activos obligatorios, identidad duplicada, correo electrónico no válido, id. proporcionado prohibido y rechazo EXTERNO.
- [ La lista de campos aprobados por el administrador y el PATCH del alumno de ], la ruta o el ID del cuerpo no coinciden, la confirmación de que el PATCH no cambia el estado, la propiedad de la sincronización anterior y el comportamiento de lectura y vuelta.
- [ El usuario DELETE de ] en una instalación desechable, se esperaba un control de 204 y se separó explícitamente la directiva de purga/retención.
- [ La inscripción de ] Course/learningProgram/certification/jobAid se lee con tipos de objeto de aprendizaje explícitos; comportamiento del curso predeterminado verificado.
- [ ] Id. de objeto de aprendizaje/instancia válidos y no coincidentes; propiedad exacta del usuario/inscripción; selección de inscripción de varias instancias.
- [ Curso de DELETE de inscripción de ] frente a jobAid no compatible; manejo de respuestas sin éxito.
- [ Actualización de lastAccessDate del curso ], formato no válido, límite superior a 2038, validación de igualdad de cuerpo/URL y rechazo de destinos que no son del curso.
- [ ] restablecimiento del alumno con booleanos/segundos requeridos, prioridad de cierre, registro no válido, módulo/versión correcto y restricciones de certificación/programa de aprendizaje de administración.
- [ ] ADMIN\_DEFINED y enabled/disabled INDUSTRY\_ALIGNED consultas de interés, autorestricciones y distinción entre interés y aptitud conseguida.
- [ ] cursor de insignia de administrador y desplazamiento de insignia de alumno; lotes de aptitudes o asignaciones de propietario válidos e incorrectos; llamada de insignia por objeto de aprendizaje con un identificador de objeto de aprendizaje con prefijo, con y sin premio.
- [ ] El comportamiento de notificación frente a otro usuario en ambas funciones, filtros de canal, localización, cursores no válidos o repetidos y página de terminal vacía.
- [ Operaciones de autoservicio de ] alumnos: carga y eliminación de avatares, ventanas de calendario y el caso de la lista vacía, detalles de notificación, actualización y lectura de marca (204, cuerpo de matriz simple), actualización parcial de la configuración de DND y una calificación de recursos para el autor de la llamada y para otro usuario.
- [ ] Múltiples inscripciones: el administrador `allowMultiEnrollment=true` y `false`, una inscripción existente en la instancia solicitada, la eliminación de una inscripción adicional y de la inscripción principal, y la nueva enumeración de los ID posteriormente.
- [ ] Tipos de recursos/relaciones de grado de módulo, instancia necesaria, indicadores/puntuaciones completos, atribución de origen emparejado y comprobaciones de resultados descendentes.
- [ ] Puntos externos 1 y límites 100000; cero/negativo/cadena/float/puntos sobredimensionados, un tiempo no analizable (registrado en 1970-01-01), fuente no disponible, >128 origen y recuperación de eventos duplicados.
- [ ] Flujo de trabajo de validación/equilibrio de canje de puntos, prevención de duplicados, respuesta vacía y comprobaciones de resultados de tiempo de espera ambiguo.
- [ ] Incluir/profundidad/límites de página, modo no incluido más grande opcional, validación estricta de filtros locales y diagnósticos de carga parcial.
- [ ] Ritmo de cuotas, Reintentar-Después, errores de red, éxito vacío, errores que no son JSON y no repetición automática de escritura.
- [ ] No hay tokens de portador/secretos de cliente/objetos personales completos en paquetes de clientes, registros, direcciones URL, análisis o recursos compartidos públicos.

## Preguntas más frecuentes

**¿Puede un administrador llamar a cada extremo para cada usuario?**
No. La lista de notificaciones es de solo lectura, incluso con admin:read; la propiedad del registro/cuenta y otras comprobaciones de punto final siguen siendo aplicables. La detección de cuentas se describe como no requiere una comprobación de autenticación; esta no es una función de administración general.

**¿Cómo inscribo a un alumno en una segunda instancia del mismo curso?**
Use la operación de inscripción de administrador (extremo 10) con el identificador de la otra instancia y `allowMultiEnrollment=true`. El curso debe permitir varias inscripciones y la inscripción principal del alumno debe estar activa. La lista predeterminada no devuelve la inscripción adicional, por lo que debe mantener el ID que devuelve la solicitud.

**¿Puede mi aplicación cambiar la configuración de avatar o notificación de un alumno?**
Sí, solo en un token de alumno. Use `POST /avatar` con `imageUrl`, `DELETE /avatar` y `PATCH /userSettings` para la configuración de correo electrónico de no molestar. Estos tokens de administrador no se aceptan en estas operaciones.

**¿La operación de calendario devuelve cada sesión en la que se inscribe el alumno?**
No de forma predeterminada. Devuelve la primera sesión de cada curso en la ventana elegida a menos que establezca `filter.allSessions=true`. Elija un mes, trimestre, año con mes o el mes actual, porque la operación no tiene paginación.

**¿Puede un alumno usar las rutas de inscripción aquí para la inscripción automática?**
No. Las operaciones /users/{id}/enrollments son de solo administración. Utilice en su lugar el flujo de trabajo de inscripción de alumnos documentado por separado.

**¿Significa /users/{id} siempre el usuario actual?**
No. /user resuelve el llamador actual. /users/{id} identifica un sujeto de destino explícito para la visibilidad, y el PATCH /users/{id} tiene permisos específicos de función.

**¿Puedo buscar usuarios por dirección de correo electrónico o ID exclusivo en lugar de ID de usuario?**
Sí. En GET/usuarios, cada valor de `ids` puede ser un identificador de usuario, `email:<email address>` o `uuid:<unique ID>`, y los formularios se pueden mezclar en una solicitud de hasta 10 valores. Codifique `:` como `%3A`, `,` como `%2C` y `@` como `%40` en la dirección URL (consulte los ejemplos del Extremo 3).

**¿Por qué un alumno puede ver el nombre de un compañero, pero no el correo electrónico o el responsable?**
Algunos campos de perfil personal no están disponibles en la vista de alumno de otro usuario. Muestra los campos permitidos devueltos por la API y mantiene la información privada fuera de las páginas públicas.

**¿Pueden los POST/usuarios crear alumnos externos?**
No esta operación. Requiere userType=INTERNAL. El registro/aprovisionamiento externo utiliza la configuración/flujo de trabajo independiente admitida.

**¿Es suficiente el ejemplo de creación de tres campos para cada cuenta?**
Proporcione `name`, `email` y `userType=INTERNAL`, además de los valores de perfil adicionales necesarios para su cuenta. Pida al administrador que confirme los campos activos obligatorios, los identificadores exclusivos y la información del responsable.

**¿El PATCH de perfil es una matriz de parches JSON o una edición arbitraria de usuario devuelto?**
Ninguno. Utilice una carga de datos/ID/tipo/atributos de usuario, haga coincidir el ID de ruta y respete los campos editables de la función. Los campos y valores nulos desconocidos o de solo lectura no tienen garantizados los comandos &quot;establecer/borrar&quot;.

**¿Puede el PATCH cambiar el estado de un usuario?**
No. Se omite un valor `state` en el cuerpo, por lo que no es posible activar, suspender o desactivar un usuario mediante esta operación.

**¿Puede el PATCH de inscripción marcar un curso completado?**
No se establece aquí ninguna escritura de finalización general. La API solo cambia el campo lastAccessDate (fecha de finalización de acceso al contenido) del curso, con el límite superior documentado.

**¿Por qué algunas escrituras correctas no tienen ningún objeto de datos?**
Varias operaciones no devuelven ningún cuerpo ni un cuerpo de servicio sin formato en lugar de un recurso JSON:API, y el usuario DELETE devuelve explícitamente 204. Un requisito de respuesta JSON:API genérico es incorrecto para esas operaciones.

**¿Por qué la lista moduleResetPost lee los permisos?**
La operación sigue cambiando el progreso. Utilice un flujo de trabajo de restablecimiento aprobado y solicite al administrador de integración que confirme los permisos de la aplicación antes de habilitarla en la aplicación.

**¿Los valores booleanos de restablecimiento del alumno son opcionales?**
La referencia de API las marca como opcionales, pero las solicitudes de alumno requieren i\_qp\_reset, i\_qp\_started\_time y cerrar. El tiempo es segundos de época y el cierre tiene prioridad sobre el inicio de un nuevo intento.

**¿UserModuleGrade conserva los valores omitidos?**
No a salvo. La API establece de forma predeterminada los indicadores omitidos en false y las puntuaciones omitidas en cero. No es un PATCH de grado parcial; preparar y verificar el estado completo previsto.

**¿Qué formato de solicitud debo usar para un grado de módulo?**
Utilice `type=userModuleGrade` con las relaciones de alumno, curso y módulo en el ejemplo. Incluir `courseInstance` para la inscripción de varias instancias.

**¿En qué se diferencian skillInterests y userSkills?**
Uno expresa interés; el otro realiza un seguimiento del progreso o el logro de aptitudes específicas del usuario. Un interés no necesita tener un historial o fecha de aptitud conseguida.

**¿Puedo reutilizar el cursor de anoche para obtener solo registros nuevos?**
Inicie un nuevo análisis para una nueva ejecución de sincronización o utilice un flujo de trabajo de cambio/sincronización compatible por separado. Utilice los cursores devueltos para continuar con la secuencia de solicitud actual, no como punto de partida guardado garantizado para una ejecución posterior.

**¿AssertionUrl descarga un PDF o prueba que una credencial es válida actualmente?**
No. Identifica el JSON de aserción. Utilizar flujos de trabajo de descarga y verificación de emisor/proveedor compatibles; el uso compartido público necesita consentimiento y autorización.

**¿Impide el servidor puntos externos duplicados con el mismo origen y eventTime?**
No asumas que sí. Mantenga su propio ID de evento estable / diario y compruebe el resultado de resultados inciertos; la carga útil no tiene una clave de prevención de duplicados establecida.

**¿Significa un 400 que mi JSON siempre está mal formado?**
No. Esto puede significar validación de entrada, discrepancia de usuario/registro, datos no disponibles/ocultos, operación no admitida o error genérico. Estado y campos de diagnóstico reales de Inspect.

**¿Es el usuario DELETE la API de purga del RGPD?**
No se ha establecido tal garantía. DELETE es un borrado suave. Utilice el flujo de trabajo de purga y retención de usuarios/cuenta compatible para los requisitos de borrado irreversibles.

**¿La búsqueda de la cuenta de correo electrónico autentica a una persona?**
No. Devuelve las asociaciones de cuentas, no la prueba de identidad ni la autorización, al perfil de otro usuario.

## Recursos adicionales

Sigue desarrollando tu integración con estos recursos de Adobe Learning Manager:

- [Manual del desarrollador: autenticación, modelos de API, parámetros y ejemplos](https://experienceleague.adobe.com/es/docs/learning-manager/using/integration/developer-manual).
- [Referencia de la API Swagger por región](#test-in-the-swagger-api-reference). Seleccione el rol que coincida con su aplicación.
- [Agregar y administrar usuarios](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/user-management/add-users-user-groups).
- [Configurar catálogos y uso compartido](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/catalogs).
- [Crear cursos y configurar instancias](https://experienceleague.adobe.com/es/docs/learning-manager/using/authors/courses).
- [Configurar interacción](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/gamification).

Para un error persistente, póngase en contacto con el servicio de asistencia de Adobe Learning Manager e indique el punto final, los ID de cuenta o registro afectados, el estado de la respuesta y los detalles del error censurado. No incluya nunca tokens de acceso ni secretos de cliente.
