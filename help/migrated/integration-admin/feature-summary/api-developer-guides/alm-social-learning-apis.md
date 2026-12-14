---
title: 'Adobe Learning Manager Social Learning API: Guía del desarrollador'
description: Crea experiencias de aprendizaje social con sesión iniciada mediante perfiles, tableros, publicaciones, comentarios y respuestas.
product: Adobe Learning Manager
api_version: primeapi/v2
guide_version: v4
endpoint_count: 46
api_tags:
  - social profile
  - board
  - post
  - comment
  - reply
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '28038'
ht-degree: 5%
---

# API de Adobe Learning Manager Social Learning

**URL de solicitud regional:** Los ejemplos de solicitud de esta guía utilizan la región de EE. UU. Confirme la región de su cuenta y utilice las direcciones URL de solicitud regional correspondientes. Los ejemplos se probaron en una cuenta regional de los Estados Unidos y no se probaron por separado en las demás regiones.

**Respuestas y límites aplicables a cada operación de esta guía**

- **Formato de error.** Una respuesta de error de API contiene el estado HTTP, un `title` en inglés y un mensaje `source.info` con los detalles. Se devuelve un campo `code` solo para errores del tipo &quot;el objeto no existe&quot;. Coincidir en el estado y `title`.
- **Errores inesperados.** Un error inesperado del lado del servidor devuelve HTTP 400 con el título `Generic Error. Check your input.`
- **Token de acceso rechazado.** El servicio de autorización rechaza una solicitud con un token de acceso no válido, caducado o de ámbito insuficiente con HTTP 401 y el título `Execution Error` antes de que llegue a la API.
- **Demasiadas solicitudes.** Las tasas de solicitud que se muestran en la referencia de API son etiquetas informativas. Adobe Learning Manager configura la tasa de cumplimiento y puede variar según la cuenta, la aplicación o el usuario. Las operaciones que no tienen una tasa propia pueden compartir un presupuesto de solicitud para cada usuario y método HTTP. Una solicitud que supere el límite se rechaza con HTTP 429 y el cuerpo `{"message":"429 Too many requests"}`, que no sigue el formato de error anterior. La respuesta incluye `Retry-After` (el número de segundos de espera), `x-rate-limit` (la velocidad configurada) y `x-burst` (la ráfaga configurada). Espere `Retry-After` y vuelva a intentarlo más despacio y con una concurrencia menor.

Conecta a los alumnos y los debates con las API de Adobe Learning Manager Social Learning. Usa perfiles sociales, tableros, publicaciones, comentarios y respuestas para crear una experiencia autorizada de inicio de sesión.

Esta guía cubre 46 operaciones. Los valores e ID de solicitud son ilustrativos: sustitúyalos por los registros de una cuenta de prueba antes de enviar una escritura. El JSON de respuesta se abrevia para mostrar las claves relevantes y no es una garantía de que se devuelvan todos los atributos para cada llamador.

## Índice

1. [Ámbito y asignación de recursos](#scope)
2. [Matriz de operaciones y funciones](#matrix)
3. [Configuración de cuenta e integración](#setup)
4. [Referencia de API regional y autenticación](#authentication)
5. [ID, cargas, paginación y límites](#conventions)
6. [Referencia de campo de recurso](#fields)
7. [Incluir tutoriales](#includes)
- [Perfil social](#social-profile)
- [Tablero](#board)
- [Publicar](#post)
- [Comentario](#comment)
- [Responder](#reply)
- [Solucionar errores](#errors)
- [Flujos de trabajo y preguntas frecuentes](#workflows)

<a id="scope"></a>

## Ámbito y asignación de recursos

Utilice estas API para conectar perfiles de alumnos y debates en una experiencia de Aprendizaje social con sesión iniciada. La guía sigue este orden: **Perfil social, tablero, publicación, comentario, respuesta**. Una publicación pertenece a un tablero, un comentario pertenece a una publicación y una respuesta pertenece a un comentario. La lectura de un perfil social es útil para presentar a un alumno, pero no es una primera llamada obligatoria por cada escritura.

| Grupo de API | Operaciones | Recurso principal | Tarea típica |
| --- | --- | --- | --- |
| perfil social | 6 | perfilSocial | Lee las estadísticas de actividad y sigue a las personas. |
| tablero | 14 | tablero, usuario, resultadoDeBúsqueda | Descubra tableros, administre detalles de los tableros compatibles y busque personas en un contexto de tablero. |
| publicar | 10 | publicar | Contenido de discusión, preguntas y encuestas de Publish. |
| comentario | 8 | comentario | Discuta una publicación y marque una respuesta a la pregunta donde se permita. |
| contestar | 8 | contestar | Continuar un hilo de comentarios. |

Las 46 operaciones son API de contexto de alumno. Las capacidades de la interfaz de usuario administrativa no las convierten en API de contexto de administrador. Los tipos de recursos y los nombres de parámetros distinguen mayúsculas de minúsculas.

<a id="matrix"></a>

## Matriz de operaciones y funciones

Todas las filas siguientes no están disponibles en el contexto de administración. Las tarifas son solicitudes por minuto. Las subvenciones de OAuth enumeradas conjuntamente se declaran juntas para la operación.

| # | Operación | Subvenciones de OAuth para alumnos | Contexto de administrador | Tasa |
| --- | --- | --- | --- | --- |
| 1 | [GET /socialProfiles](#endpoint-1) | `learner:read` | No disponible | 15 |
| 2 | [GET /socialProfiles/{id}](#endpoint-2) | `learner:read` | No disponible | 15 |
| 3 | [GET /socialProfiles/{id}/watched](#endpoint-3) | `learner:read` | No disponible | 15 |
| 4 | [GET /socialProfiles/{id}/seguidores](#endpoint-4) | `learner:read` | No disponible | 15 |
| 5 | [POST /socialProfiles/{id}/seguidores](#endpoint-5) | `learner:write` | No disponible | 15 |
| 6 | [DELETE /socialProfiles/{id}/seguidores](#endpoint-6) | `learner:write` | No disponible | 15 |
| 7 | [GET /boards](#endpoint-7) | `learner:read` | No disponible | 10 |
| 8 | [GET /boards/{id}](#endpoint-8) | `learner:read` | No disponible | 15 |
| 9 | [POST /boards](#endpoint-9) | `learner:read`, `learner:write` | No disponible | 15 |
| 10 | [PATCH /boards/{id}](#endpoint-10) | `learner:read`, `learner:write` | No disponible | 15 |
| 11 | [DELETE /boards/{id}](#endpoint-11) | `learner:write` | No disponible | 15 |
| 12 | [POST /boards/{id}/favorito](#endpoint-12) | `learner:write` | No disponible | 15 |
| 13 | [DELETE /boards/{id}/favorito](#endpoint-13) | `learner:write` | No disponible | 15 |
| 14 | [GET /boards/{id}/moderators](#endpoint-14) | `learner:read` | No disponible | 15 |
| 15 | [POST /boards/{id}/moderators](#endpoint-15) | `learner:write` | No disponible | 15 |
| 16 | [GET /boards/{id}/users](#endpoint-16) | `learner:read` | No disponible | 15 |
| 17 | [POST /boards/{id}/users](#endpoint-17) | `learner:write` | No disponible | 15 |
| 18 | [POST /boards/{id}/reportAbuse](#endpoint-18) | `learner:write` | No disponible | 15 |
| 19 | [POST /boards/{id}/views](#endpoint-19) | `learner:write` | No disponible | 15 |
| 20 | [GET /social/board/{boardId}/user/search](#endpoint-20) | `learner:read` | No disponible | 15 |
| 21 | [GET /boards/{id}/posts](#endpoint-21) | `learner:read` | No disponible | 15 |
| 22 | [POST /boards/{id}/posts](#endpoint-22) | `learner:read`, `learner:write` | No disponible | 15 |
| 23 | [GET /posts](#endpoint-23) | `learner:read` | No disponible | 15 |
| 24 | [GET /posts/{id}](#endpoint-24) | `learner:read` | No disponible | 15 |
| 25 | [PATCH /posts/{id}](#endpoint-25) | `learner:read`, `learner:write` | No disponible | 15 |
| 26 | [DELETE /posts/{id}](#endpoint-26) | `learner:read`, `learner:write` | No disponible | 15 |
| 27 | [POST /posts/{id}/pollvote](#endpoint-27) | `learner:write` | No disponible | 15 |
| 28 | [POST /posts/{id}/reportAbuse](#endpoint-28) | `learner:read`, `learner:write` | No disponible | 15 |
| 29 | [POST /posts/{id}/vote](#endpoint-29) | `learner:read`, `learner:write` | No disponible | 15 |
| 30 | [DELETE /posts/{id}/vote](#endpoint-30) | `learner:read`, `learner:write` | No disponible | 15 |
| 31 | [GET /posts/{id}/comments](#endpoint-31) | `learner:read` | No disponible | 15 |
| 32 | [POST /posts/{id}/comments](#endpoint-32) | `learner:read`, `learner:write` | No disponible | 15 |
| 33 | [GET /comentarios/{id}](#endpoint-33) | `learner:read` | No disponible | 15 |
| 34 | [PATCH /comentarios/{id}](#endpoint-34) | `learner:read`, `learner:write` | No disponible | 15 |
| 35 | [DELETE /comentarios/{id}](#endpoint-35) | `learner:read`, `learner:write` | No disponible | 15 |
| 36 | [POST /comments/{id}/reportAbuse](#endpoint-36) | `learner:read`, `learner:write` | No disponible | 15 |
| 37 | [POST /comentarios/{id}/voto](#endpoint-37) | `learner:read`, `learner:write` | No disponible | 15 |
| 38 | [DELETE /comentarios/{id}/voto](#endpoint-38) | `learner:read`, `learner:write` | No disponible | 15 |
| 39 | [GET /comentarios/{id}/respuestas](#endpoint-39) | `learner:read` | No disponible | 15 |
| 40 | [POST /comentarios/{id}/respuestas](#endpoint-40) | `learner:read`, `learner:write` | No disponible | 15 |
| 41 | [GET /replies/{id}](#endpoint-41) | `learner:read` | No disponible | 15 |
| 42 | [PATCH /replies/{id}](#endpoint-42) | `learner:read`, `learner:write` | No disponible | 15 |
| 43 | [DELETE /replies/{id}](#endpoint-43) | `learner:read`, `learner:write` | No disponible | 15 |
| 44 | [POST /replies/{id}/reportAbuse](#endpoint-44) | `learner:read`, `learner:write` | No disponible | 15 |
| 45 | [POST /replies/{id}/vote](#endpoint-45) | `learner:read`, `learner:write` | No disponible | 15 |
| 46 | [DELETE /replies/{id}/vote](#endpoint-46) | `learner:read`, `learner:write` | No disponible | 15 |

### Permisos a nivel de objeto

Los permisos de OAuth de la tabla anterior deciden si la aplicación puede llamar a una operación. A continuación, Aprendizaje social compara al alumno que ha iniciado sesión con el tablero, la publicación, el comentario o la respuesta que la solicitud asigna. Un alumno cuyo token tenga el permiso de derechos puede rechazarse.

Un tablero es visible para un alumno cuando está activo y el alumno pertenece a su audiencia o es miembro del tablero privado. La configuración de usuario especial no concede la pertenencia a un tablero privado.

| Objeto | Acción y funcionamiento | ¿A quién se permite? | Notas |
| --- | --- | --- | --- |
| Tablero | Crear: [POST /boards](#endpoint-9) | Un alumno con permiso de creación de tableros | La cuenta establece esto en **Permisos de creación del tablero**: todos los alumnos o un grupo de alumnos aprobado. El creador es quien llama. |
| Tablero | Lea: [GET /boards](#endpoint-7), [GET /boards/{id}](#endpoint-8) | Un alumno que puede ver el tablero | Muestra sólo los tableros devueltos que puede ver el alumno. |
| Tablero | Editar o eliminar: [PATCH /boards/{id}](#endpoint-10), [DELETE /boards/{id}](#endpoint-11) | Un moderador del tablero | Se rechaza un miembro o visualizador ordinario. |
| Tablero | Añadir moderadores: [POST /boards/{id}/moderators](#endpoint-15) | Un moderador del tablero | |
| Tablero | Añadir usuarios: [POST /boards/{id}/users](#endpoint-17) | Un moderador del tablero, en un tablero PRIVADO | Los tableros públicos y restringidos devuelven HTTP 400. |
| Tablero | Favorito, ver e informar: [POST /boards/{id}/favorita](#endpoint-12), [DELETE /boards/{id}/favorita](#endpoint-13), [POST /boards/{id}/views](#endpoint-19), [POST /boards/{id}/reportAbuse](#endpoint-18) | Un alumno que puede ver el tablero | |
| Publicar | Lea: [GET /boards/{id}/posts](#endpoint-21), [GET /posts](#endpoint-23), [GET /posts/{id}](#endpoint-24) | Un alumno que puede ver el tablero | Una única lectura puede devolver una publicación activa, borrador o retirada a cualquiera de estos alumnos. Una publicación eliminada devuelve HTTP 400. |
| Publicar | Crear: [POST /boards/{id}/posts](#endpoint-22) | Un alumno que puede publicar en el tablero | El atributo `postingAllowed` del recurso de la placa proporciona una indicación de contexto del llamador. El propietario siempre es quien llama. |
| Publicar | Editar contenido: [PATCH /posts/{id}](#endpoint-25) | Solo el propietario de la publicación | Se rechaza un moderador del tablero o un administrador. |
| Publicar | Cambiar el pin: [PATCH /posts/{id}](#endpoint-25) con un valor de `isPinned` diferente | El propietario de la publicación que también es moderador del tablero o administrador | Solo el pin cambia en esa solicitud. |
| Publicar | Eliminar: [DELETE /posts/{id}](#endpoint-26) | El propietario de la publicación o un moderador del tablero | |
| Publicar | Voto, informe y votación: [POST /posts/{id}/vote](#endpoint-29), [DELETE /posts/{id}/vote](#endpoint-30), [POST /posts/{id}/reportAbuse](#endpoint-28), [POST /posts/{id}/pollvote](#endpoint-27) | Un alumno que puede ver el tablero | Una votación o un informe necesita un puesto activo en un tablero activo. Un voto de encuesta necesita un `optionId` que pertenezca a la encuesta. |
| Comentario | Lea: [GET /posts/{id}/comments](#endpoint-31), [GET /comments/{id}](#endpoint-33) | Un alumno que puede ver el tablero | |
| Comentario | Crear: [POST /posts/{id}/comments](#endpoint-32) | Un alumno que puede ver el tablero | La publicación debe estar activa. |
| Comentario | Editar texto: [PATCH /comentarios/{id}](#endpoint-34) | Solo el propietario del comentario | Un moderador, un administrador y el propietario de la publicación son rechazados para una edición de texto. |
| Comentario | Marcar o desmarcar una respuesta correcta: [PATCH /comentarios/{id}](#endpoint-34) con `isCorrectAnswer` | El propietario de la publicación de PREGUNTA solo | Un comentarista que no sea propietario de la publicación es rechazado. Una publicación de otro tipo devuelve HTTP 400 `Post is not of type QUESTION`. |
| Comentario | Eliminar: [DELETE /comentarios/{id}](#endpoint-35) | El propietario del comentario o un moderador del tablero | |
| Comentario | Votar e informar: [POST /comentarios/{id}/voto](#endpoint-37), [DELETE /comentarios/{id}/voto](#endpoint-38), [POST /comentarios/{id}/reportAbuse](#endpoint-36) | Un alumno que puede ver el tablero | El comentario, su publicación y el tablero deben estar activos. |
| Responder | Lea: [GET /comentarios/{id}/respuestas](#endpoint-39), [GET /respuestas/{id}](#endpoint-41) | Un alumno que puede ver el tablero | |
| Responder | Crear: [POST /comentarios/{id}/respuestas](#endpoint-40) | Un alumno que puede ver el tablero | El comentario debe estar activo. |
| Responder | Editar: [PATCH /replies/{id}](#endpoint-42) | Solo el propietario de la respuesta | Se rechazan el propietario de la publicación, el propietario del comentario, un moderador y un administrador. |
| Responder | Eliminar: [DELETE /replies/{id}](#endpoint-43) | El propietario de la respuesta o un moderador del tablero | |
| Responder | Votar e informar: [POST /replies/{id}/vote](#endpoint-45), [DELETE /replies/{id}/vote](#endpoint-46), [POST /replies/{id}/reportAbuse](#endpoint-44) | Un alumno que puede ver el tablero | La respuesta, su puesto y el tablero deben estar activos. |

Una comprobación de propiedad, moderador o visibilidad errónea devuelve HTTP 401 con el título `Unauthorized Access` y sin `source.info`. Un objeto ausente o inactivo devuelve HTTP 400 con un título y `source.info`; consulte [Solución de errores](#errors). Las ediciones son solo para el propietario, por lo que una edición de contenido que falla con 401 no se corrige mediante un token de moderador o administrador.

<a id="setup"></a>

## Configuración de cuenta e integración

### Administrador de integración

1. En la aplicación del administrador de integración, registre una aplicación con los permisos de OAuth del alumno que requieran sus operaciones.
2. Obtenga un token de acceso de contexto de alumno individual para el usuario que ha iniciado sesión. Use `learner:read` para las lecturas y los permisos de escritura enumerados en cada operación.
3. Guarde los secretos de la aplicación y las credenciales administrativas en un servidor de confianza. Una operación de `learner:write` puede necesitar `learner:read` también si la aplicación realiza una GET de confirmación.
4. Confirme la región de la cuenta y la audiencia aprobada antes de presentar los datos del perfil, tablero o usuario.

### Administrador

1. Abra **Aprendizaje social > Configuración** y habilite el Aprendizaje social para la población deseada. Para la configuración por primera vez, el control Enable también está disponible en la página Actividad.
2. Configure el ámbito interno del alumno mediante la característica de usuario o el campo activo aplicables. Configure el ámbito de alumno externo utilizando el perfil externo deseado.
3. Compruebe **Permisos de creación del tablero** antes de que un alumno cree un tablero. Elija todos los alumnos o un grupo de alumnos aprobado según la política de cuentas.
4. Elija el modo de selección de contenido aplicable y configure los expertos en habilidades y expertos en la materia para el flujo de trabajo de revisión compatible.
5. Configure los grupos de usuarios especiales solo cuando se pretenda la participación entre ámbitos. La configuración de usuario especial no son subvenciones de OAuth y no concede la pertenencia a un tablero privado.
6. Confirme que las aptitudes utilizadas por los tableros están activas y pertenecen a la cuenta.

La ayuda del administrador describe un período de propagación de hasta 60 minutos para los cambios relevantes de ámbito, creación de tableros y configuración de usuarios especiales. No utilice esa guía de interfaz de usuario como tiempo de procesamiento o respuesta garantizado para una solicitud de API individual.

Las llamadas a la API de Aprendizaje social comprueban que el aprendizaje social esté habilitado para la cuenta y el llamador antes de validar los parámetros de la solicitud. Si no está habilitada, la llamada se rechaza con HTTP 401 y el título `Unauthorized Access`, sin `source.info`. La API mantiene un resultado habilitado hasta 30 minutos por usuario, por lo que las llamadas pueden seguir funcionando hasta 30 minutos después de desactivar el Aprendizaje social.

### Participantes y autores del Consejo

Utilice la interfaz de usuario de aprendizaje social para comprobar el tablero seleccionado y su audiencia actual antes de cambiarlo. El uso compartido de grupos de usuarios en un tablero privado es un flujo de trabajo de IU administrativa independiente; los órganos de los miembros de esta guía identifican a los usuarios individuales. Una función de autor por sí misma no concede un token de alumno, permiso de administración de tablero ni permiso para editar la publicación de otra persona.

Para obtener respuestas a la pregunta, distingue el **propietario de la publicación** del **propietario del comentario**. El propietario del mensaje controla el marcador de respuesta correcta; el propietario del comentario controla el contenido de los comentarios. Un moderador del tablero o un administrador no puede sustituir esas comprobaciones de propiedad en las operaciones del PATCH de contenido.

<a id="authentication"></a>

## Autenticación, regiones y seguridad de escritura

Estas operaciones requieren un alumno que haya iniciado sesión y un token de OAuth de contexto de alumno. **Los ámbitos son concesiones de OAuth, no funciones de cuenta.** Una concesión de `admin:read` o `admin:write` no es un superconjunto de acceso de alumno. Al seleccionar una función en la referencia de API, se cambian las operaciones mostradas, no los permisos de un token existente.

<a id="api-reference"></a>

### Prueba en la referencia de API

| Región Cuenta | Referencia de API Swagger | Host de API |
| --- | --- | --- |
| US | [Abrir referencia de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| UE | [Abrir referencia de la UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [Abrir referencia de APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| Francia | [Referencia de Open France](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. Abra la referencia de la región asignada a la cuenta. Utilice ese mismo host para la autorización y las solicitudes.
2. En **Seleccionar rol**, elija **Alumno**. Si se elige **Administrador**, no se proporcionarán las operaciones de Aprendizaje social que se tratan aquí.
3. Seleccione **Autorizar** y autorice la aplicación para el alumno y la cuenta correctos.
4. Expanda el grupo y la operación de API. Reemplace ID de ruta de acceso de ejemplo y valores de consulta por ID de la cuenta de prueba. Para una escritura de cuerpo de JSON, pegue su ejemplo de JSON independiente en el campo de cuerpo.
5. Seleccione **Probar!**. Compruebe la **URL de solicitud**, el valor **Curl** generado y el estado y el cuerpo de la respuesta.
6. Censurar tokens de acceso, datos personales, URL de medios firmados y secretos de la aplicación antes de compartir cualquier salida.

**Pruébalo! envía una solicitud real.** Use una cuenta de prueba para la creación del tablero, los cambios de pertenencia, las publicaciones, los comentarios, las respuestas, los votos y la eliminación. No pruebe cambios destructivos con el contenido de producción del alumno.

### Encabezados de solicitud

```http
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para una solicitud con un cuerpo JSON, envíe también:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Todas las rutas de solicitud siguientes comienzan con /primeapi/v2. Anteponga el host de API asignado a la cuenta. Las acciones de POST y DELETE que no sean de cuerpo no se deben volver a escribir como solicitudes de cuerpo JSON no documentadas.

### Privacidad y recuperación

Utilice un contexto de alumno autorizado por cada usuario que haya iniciado sesión. Estas API no son una fuente de datos anónima o de usuario compartido. Minimiza los datos de perfiles y menciones que se muestran en la aplicación y no conviertas las clasificaciones sociales de toda la cuenta en un directorio de usuarios sin restricciones.

Mantenga la operación prevista y el destino antes de escribir. Después de agotarse el tiempo de espera o producirse un error, compruebe el objeto o la lista actuales antes de volver a intentarlo. En concreto, una solicitud de creación de tablero errónea puede dejar un tablero sin la asociación de aptitudes prevista. No asuma la reversión, la prevención de duplicados o un resultado de exactamente una vez.

<a id="conventions"></a>

## ID, cargas, paginación y límites

<a id="ids"></a>

### Obtener los ID correctos

| ID o valor | Consíguelo a partir de | Utilícelo para |
| --- | --- | --- |
| ID de usuario actual | `GET /user`: `data.id` | Llamadas de perfil social de solo uso e identificación de llamadas. |
| Otro ID de usuario | `GET /users` o `GET /users/{id}`: usuario devuelto `data.id` | Siga los filtros de destinos, pertenencia a tableros, moderadores y usuarios compatibles. La detección de alumnos sigue estando sujeta a su propia visibilidad. |
| ID de perfil social | `GET /socialProfiles`: `data[].id`; es igual al ID de usuario | `GET /socialProfiles/{id}` y rutas de acceso de lista de seguimiento. Un usuario de cuenta no tiene necesariamente un registro de estadísticas sociales. |
| ID de tablero | `GET /boards`: `data[].id` o `POST /boards`: `data.id` | Detalles del tablero, abono, publicaciones, favoritos, informes, vistas y búsqueda de usuarios del tablero. |
| ID de publicación | `GET /boards/{id}/posts` o `GET /posts`: `data[].id`; respuesta de creación `data.id` | Publique detalles, comentarios, votación de encuestas, votos y reportes. |
| ID de comentario | `GET /posts/{id}/comments`: `data[].id`; respuesta de creación `data.id` | Comentar detalles, respuestas, votos y comentarios de informes. |
| ID de respuesta | `GET /comments/{id}/replies`: `data[].id`; respuesta de creación `data.id` | Detalle de respuesta, votos de respuesta e informes de respuesta. No sustituya un ID de comentario. |
| ID de definición de aptitud | `GET /skills` o `GET /skills/{id}`: aptitud devuelta `data.id` | Asociaciones de aptitudes del tablero y filter.board.skills. Utilice identificadores de aptitudes numéricas activas, no identificadores de nivel de aptitud ni identificadores de ejemplo compuestos. |
| OptionId de sondeo | `GET /posts/{id}`: en la cadena JSON en `data.attributes.otherData` | `POST /posts/{id}/pollvote`. Utilice una opción devuelta realmente para esa encuesta. |

`GET /user`, /users y /skills son API de detección de ID fuera de estos cinco grupos. Su permiso de lectura es `learner:read` en el contexto de alumno o `admin:read` en el contexto de administrador. Una llamada de detección de administradores no autoriza la escritura en Aprendizaje social. Utilice la misma cuenta y región para la detección y la operación posterior.

Mantenga los ID como cadenas exactamente como se devuelven. Los ID de usuario, tablero, publicación, comentario y respuesta identifican recursos diferentes incluso cuando los valores son similares. No divida un identificador, pluralice un tipo para inventar un extremo ni sustituya un UUID por un identificador numérico. En los ejemplos se utilizan identificadores y nombres ficticios; es necesario reemplazarlos, y ningún ID de ejemplo garantiza el éxito.

### Familias de carga

Las escrituras de recursos ordinarios utilizan un objeto de datos con tipo, atributos y cualquier relación admitida. Las incorporaciones de miembros del tablero y moderadores utilizan en su lugar una matriz de datos de identificadores de usuario. Los campos legibles de un recurso no se pueden escribir automáticamente.

Usa cuerpos mínimos. Los recuentos, las marcas de tiempo, el estado de voto calculado y otros campos de respuesta no se pueden editar. Los tipos correctos siguen importando incluso cuando se omite un campo. Se omite un identificador de cuerpo al crearlo y debe coincidir con la ruta del PATCH. El URI determina el tablero principal, la publicación o el comentario para una creación secundaria.

### Paginación

Las listas de desplazamiento de páginas comienzan en la página[offset]=0 y normalmente usan la página[limit]=10. El máximo normal es 10 tanto con como sin inclusión. Utilice un tamaño de página positivo; una página de tamaño cero puede producir una continuación que no avanza.

Solo la búsqueda de usuarios del tablero usa la página[cursor] en esta guía. Utilice la continuación de links.next devuelta para la misma cuenta, alumno, filtros, inclusiones y pedidos. Un cursor no es un punto de comprobación de sincronización duradero, una instantánea estable o una fuente de una sola vez. Inicie una nueva exploración para una ejecución de sincronización posterior y evite continuaciones repetidas.

El cambio de listas puede producir duplicados, omisiones o datos relacionados parcialmente disponibles. Realizar un seguimiento de los recursos por tipo e id, no por posición de matriz. Una página corta o una relación que falta no es una señal de eliminación universal.

### Lotes y tasas de ID de consulta

La consulta de id. se publicó en `GET /boards`, `GET /boards/{id}/posts`, `GET /posts/{id}/comments` y `GET /comments/{id}/replies`. Enviar una lista separada por comas con un máximo de 10 ID. El modo ID puede omitir el control de tamaño de página normal, pero no las restricciones de cuenta o de ruta principal. El límite de consulta de 10 ID no define un límite de pertenencia a JSON.

`GET /boards` publica 10 solicitudes por minuto. Cada operación publica aquí 15 solicitudes por minuto. Haz llamadas y evita explosiones. Utilice la tasa indicada para la operación en lugar de copiar un límite de otra familia de API.

### Ejemplos de solicitud y respuesta de paginación

#### Ejemplo de desplazamiento

Utilice un tamaño de página deliberadamente pequeño de 2. Estos registros ficticios muestran cómo funciona una continuación de desplazamiento cuando se devuelve una página completa.

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=2&sort=name&filter.state=ACTIVE
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=2&sort=name&filter.state=ACTIVE",
    "next": "https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=2&page[limit]=2&sort=name&filter.state=ACTIVE"
  },
  "data": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "state": "ACTIVE"
      }
    },
    {
      "id": "72102",
      "type": "board",
      "attributes": {
        "name": "Partner API Practice",
        "state": "ACTIVE"
      }
    }
  ]
}
```

Siga links.next sin cambiar la ordenación, el filtro, el tamaño de página, la cuenta o el contexto del alumno. La URL que se muestra es para una cuenta de EE. UU.; utilice el host asignado a la cuenta real. Evite una continuación repetida y no reutilice una lista de desplazamiento como punto de control incremental duradero.

#### Ejemplo de cursor

Para la búsqueda de usuarios de tablero, comience sin cursor. Si la respuesta proporciona links.next, siga la URL devuelta o reutilice su valor de página[cursor] para el mismo contexto de consulta.

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10",
    "next": "https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&page[cursor]=example-returned-cursor"
  },
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

example-return-cursor es un sustituto ficticio para una continuación opaca devuelta por el servicio, no un cursor válido para pegar en una solicitud activa. No derive un cursor de un ID de usuario ni lo descodifique para crear un punto de comprobación de sincronización. Inicie una nueva secuencia de búsqueda cuando cambie el contexto de consulta, inclusión o alumno.

<a id="fields"></a>

## Campo de recurso y referencia de relación

Las listas utilizan datos como una matriz; los detalles utilizan un objeto de datos. Cada recurso de nivel superior tiene tipo e id. Leer valores ordinarios de atributos. La vinculación de relaciones contiene sólo el tipo y el identificador vinculados; utilizar una inclusión o una lectura de detalles autorizados para el objeto relacionado completo. La presencia de atributos puede diferir con el contexto del llamador y la disponibilidad de los datos.

### Perfil social

| Clave JSON exacta | Tipo | Usar / Escribir límite |
| --- | --- | --- |
| `data.id` | Cadena | El ID de usuario. Use `GET /user`, `GET /users` o `GET /socialProfiles` para el id. adecuado. |
| `data.type` | Cadena | perfilSocial. |
| `data.attributes.postCount` | Entero | Recuento de puestos devueltos; no se puede escribir en estas operaciones. |
| `data.attributes.commentCount` | Entero | Recuento de comentarios devueltos; no se puede escribir. |
| `data.attributes.followerCount` | Entero | Recuento de seguidores devueltos; seguir/dejar de seguir son acciones separadas. |
| `data.attributes.socialPoints` | Entero | Puntos sociales devueltos; filter.window no convierte esto en un total de solo ventana. |
| `data.attributes.windowedStats.postCount` | Entero | Cuenta de publicación incrustada para la ventana allTime/7/14/30 seleccionada de la lista. |
| `data.attributes.user` | Objeto | Atributos de usuario incrustados, no `relationships.user`. El objeto incrustado omite id; usar `data.id`. |

### Tablero

| Clave JSON exacta | Tipo | Usar / Escribir límite |
| --- | --- | --- |
| `data.attributes.name` | Cadena | Nombre no vacío obligatorio al crear y PATCH. |
| `data.attributes.description` | Cadena | descripción sencilla; un campo de escritura compatible. |
| `data.attributes.richTextdescription` | Cadena | Ortografía publicada exacta. El texto enriquecido no vacío tiene prioridad para la escritura de una descripción. |
| `data.attributes.visibility` | Cadena | PUBLIC, PRIVATE o RESTRICTED; necesario para crear y PATCH. |
| `data.attributes.state` | Cadena | Leer el estado del ciclo de vida. Utilice ACTIVE en ejemplos y DELETE para la eliminación; no PATCH DELETED/RETIRED. |
| `data.attributes.url` | Cadena | URL del tablero devuelta; no lo utilice como un extremo de ID o OAuth. |
| `data.attributes.activityLevel` | Cadena | Clasificación de actividad devuelta, no una puntuación de actividad modificable. |
| `data.attributes.dateCreated / dateUpdated` | Cadena | Información de fecha devuelta; no marcas de tiempo grabables. |
| `data.attributes.postCount / viewsCount / userCount` | Entero | Contadores devueltos; no ediciones directas. Ver registro es una acción independiente. |
| `data.attributes.isFavorite` | Booleano | Marcador favorito del llamador; utilizar POST/DELETE favorito en lugar de PATCH. |
| `data.attributes.postingAllowed` | Booleano | Indicación del contexto del llamador devuelto, no una concesión de OAuth ni un permiso de propietario del contenido. |
| `data.relationships.createdBy.data` | Identificador | type=id de usuario y creador. Creation utiliza el llamador; no se trata de un control de creación como usuario. |
| `data.relationships.skills.data[]` | matriz de identificadores | type=skill con identificadores de definición de aptitud de `GET /skills`. Vinculación de asociación de aptitudes no vacía admitida. |

### Publicar

| Clave JSON exacta | Tipo | Usar / Escribir límite |
| --- | --- | --- |
| `data.attributes.text / richText` | Cadena | Contenido. El texto enriquecido no vacío tiene prioridad; el PATCH de publicaciones con texto omitido puede borrarlo. |
| `data.attributes.postingType` | Cadena | PREDETERMINADO, PREGUNTA o SONDEO para las escrituras de publicación suministradas. |
| `data.attributes.state` | Cadena | Leer el estado del ciclo de vida; el estado de postescritura proporcionado acepta ACTIVE. Usar DELETE para eliminación. |
| `data.attributes.otherData` | Cadena | Para POLL, una cadena JSON que contiene su matriz options. No es una matriz de atributos JSON directos. |
| `data.attributes.thumbnailUrl` | Cadena | Valor de miniatura mecanografiado opcional cuando se utiliza. |
| `data.attributes.isPinned` | Cadena | Forma de cadena como &quot;true&quot; o &quot;false&quot;, no un booleano JSON. |
| `data.attributes.isAnswered` | Booleano | Marcador de respuesta devuelto. false puede borrarlo en el PATCH propietario; true no selecciona un comentario de respuesta. |
| `data.attributes.isCurated` | Booleano | Información de revisión devuelta, si existe; no una edición directa. |
| `data.attributes.dateCreated / dateUpdated` | Cadena | Fechas de devolución; dateUpdated puede incluir actividad. No marcas de tiempo grabables. |
| `data.attributes.upVote / downVote / commentCount / viewsCount` | Entero | Contadores devueltos; utilice las distintas acciones admitidas. |
| `data.attributes.myVoteStatus` | Cadena | Información de voto del llamador devuelto; no es un valor de consulta de voto ni un comando de voto grabable. |
| `data.attributes.pollStats` | Cadena | Estadísticas de sondeo devueltas cuando las hay; no se puede escribir. |
| `data.attributes.myPoll.optionId` | Entero | Selección del llamador incrustado cuando esté presente; use pollvote para enviar un ID de opción real. |
| `data.attributes.myPoll.dateCreated` | Cadena | Marca de tiempo de selección devuelta; aquí no se muestra ningún ID de selección de encuesta independiente. |
| `data.attributes.resource` | Objeto | Atributos de recursos incrustados. No es un vínculo `relationships.resource`. |
| `data.relationships.createdBy.data` | Identificador | Propietario de la publicación: type=user e id. El PATCH de contenido utiliza el contexto de alumno de ese propietario. |
| `data.relationships.parent.data` | Identificador | type=board y el ID de la placa principal real. |
| `data.relationships.userMentions.data[]` | matriz de identificadores | Se devolvió la vinculación de usuario para menciones. No se remite como mención garantizada de creación/edición por estos organismos. |

### Comentario

| Clave JSON exacta | Tipo | Usar / Escribir límite |
| --- | --- | --- |
| `data.attributes.text / richText` | Cadena | Comentar contenido; El texto enriquecido no vacío tiene prioridad. La edición de contenido requiere el propietario del comentario. |
| `data.attributes.otherData` | Cadena | Datos adicionales opcionales cuando se utilizan. |
| `data.attributes.commentMarker` | Cadena | Marcador de posición de contenido cuando se utilice; no es un ID de publicación/comentario. |
| `data.attributes.isPinned` | Cadena | Valor de pin de cadena, no booleano JSON. |
| `data.attributes.isCorrectAnswer` | Booleano | El cambio requiere el propietario de la publicación PREGUNTA principal. |
| `data.attributes.state` | Cadena | Estado del ciclo de vida devuelto; no se reenvía como una transición de escritura de contenido. |
| `data.attributes.dateCreated / dateUpdated` | Cadena | Marcas de tiempo devueltas; no se puede escribir. |
| `data.attributes.upVote / downVote / replyCount` | Entero | Contadores devueltos; no ediciones directas. |
| `data.attributes.myVoteStatus` | Cadena | Información de voto del llamador devuelto; no es un atributo de voto escribible. |
| `data.attributes.resource` | Objeto | Atributos de recursos incrustados cuando están presentes. |
| `data.relationships.createdBy.data` | Identificador | type=user e ID del propietario del comentario. |
| `data.relationships.parent.data` | Identificador | type=post y el ID de publicación principal. |
| `data.relationships.userMentions.data[]` | matriz de identificadores | Vinculación de mención de usuario devuelta; no concede por sí mismo permiso de escritura/etiqueta. |

### Responder

| Clave JSON exacta | Tipo | Usar / Escribir límite |
| --- | --- | --- |
| `data.attributes.text / richText` | Cadena | Contenido de la respuesta; El texto enriquecido no vacío tiene prioridad. El PATCH de contenido requiere el propietario de la respuesta. |
| `data.attributes.otherData` | Cadena | Datos adicionales opcionales cuando se utilizan. |
| `data.attributes.isPinned` | Cadena | Valor de pin de cadena, no booleano JSON. |
| `data.attributes.state` | Cadena | Estado del ciclo de vida devuelto; no se reenvía como una transición de escritura de contenido. |
| `data.attributes.dateCreated / dateUpdated` | Cadena | Marcas de tiempo devueltas; no se puede escribir. |
| `data.attributes.upVote / downVote` | Entero | Contadores devueltos; use acciones de voto en lugar de escribir contadores. |
| `data.attributes.myVoteStatus` | Cadena | Información de voto del llamador devuelto; no es un comando de entrada. |
| `data.attributes.resource` | Objeto | Atributos de recursos incrustados cuando están presentes. |
| `data.relationships.createdBy.data` | Identificador | type=user e ID del propietario de la respuesta. |
| `data.relationships.parent.data` | Identificador | type=comment y el ID del comentario principal. |
| `data.relationships.userMentions.data[]` | matriz de identificadores | Vinculación de mención de usuario devuelta; no es una acción de escritura/etiqueta garantizada. |

### Datos de encuestas y recursos sociales incrustados

| Clave JSON exacta | Tipo | Usar / Escribir límite |
| --- | --- | --- |
| `attributes.resource.contentType` | Cadena | Tipo de contenido de recurso devuelto. Utilice el flujo de trabajo de carga/contenido compatible con la cuenta para una escritura de recurso. |
| `attributes.resource.data` | Cadena | Datos de recurso o URL. Un recurso de creación de comentarios/respuestas proporcionado necesita datos no vacíos. |
| `attributes.resource.sourceUrl` | Cadena | Dirección URL de origen devuelta donde está presente; no se reenvía como una edición de creación de recursos ordinaria en estos cuerpos de contenido. |
| `attributes.resource.state` | Cadena | El estado devuelto puede describir el procesamiento, el éxito o el error. No es una garantía de tiempo de procesamiento. |
| `attributes.resource.duration` | Entero | Duración devuelta en segundos; no se reenvía como edición de duración del cuerpo del contenido. |
| `attributes.resource.id` | No presente | Estas respuestas incrustadas no proporcionan un identificador de recurso. No invente un filtro de Id. de recurso a partir de este objeto. |
| `attributes.myPoll` | Objeto | OptionId incrustado y dateCreated. No se requiere ningún contenedor de tipo o id. o vinculación de `relationships.myPoll`. |

### Expansiones de nivel de usuario, aptitud y aptitud

Un usuario incluido es un recurso type=user de nivel superior con su propio id, atributos y relaciones permitidas. `attributes.user` de un perfil social es un objeto de atributos incrustados, no ese mismo contenedor de nivel superior. Los campos de igual y propio pueden diferir. Utilice los campos de nombre/avatar necesarios para la aplicación y no revele detalles de usuarios privados simplemente porque aparezcan en una lista de campos compartidos.

| Recurso relacionado | Teclas de campo para leer | Claves de relación |
| --- | --- | --- |
| interfaz | `attributes.name`, avatarUrl, bio, contentLocale, email, enrollOnClick, fields, gamificationEnabled, lastLoginDate, metadata, pointsEarned, pointsReamed, preferredResolution, profile, roles, state, timeZoneCode, uiLocale, userType, userUniqueId; Campo de UUID binUserId donde se devuelve | `relationships.account.data` y `relationships.manager.data` donde se permite. No todos los campos del mismo nivel o vínculos del administrador están disponibles. |
| skill | `attributes.name`, descripción, estado | `relationships.levels.data[]` con type=skillLevel y sus propios identificadores. |
| skillLevel | `attributes.name`, nivel (cadena), maxCredits (número), tipo donde esté presente | `relationships.skill.data`; `relationships.badge.data` opcional cuando se devuelve. |

Obtener un id. de administrador de `relationships.manager.data` o `GET /user?include=manager` de un usuario devuelto donde se permita y, a continuación, usar un `GET /users/{id}` autorizado por separado. Obtener un id. de cuenta de `GET /user?include=account` o devolvió `relationships.account.data`; no sustituye al host regional ni a un campo de un organismo en estas operaciones. Obtener identificadores de nivel de aptitud de `GET /skills/{skillId}?include=levels` o la vinculación de niveles devueltos por la aptitud. Si se utiliza una vinculación de insignia opcional para la presentación, obtenga su identificador de insignia del nivel de aptitud devuelto `relationships.badge.data` (por ejemplo, hasta `GET /skills/{skillId}?include=levels`) y, a continuación, utilice un `GET /badges/{id}` autorizado por separado. No sustituya un identificador de insignia por un identificador de definición de aptitud del tablero.

### Resultado de búsqueda de usuario de tablero

| Clave exacta | Significado |
| --- | --- |
| `data[].type` / id | Identidad de recurso searchResult principal. |
| `data[].attributes.name`, modelType, modelSubType, state, description | Se ha rellenado la información de búsqueda/visualización devuelta. Esta búsqueda de usuario del tablero no es una búsqueda de catálogo o curso. |
| `data[].attributes.snippets[].snippet` / snippetType | Texto de fragmento incrustado e indicación de campo coincidente. El texto de fragmento puede incluir marcas de resaltado. |
| `data[].attributes.email` | No se ha rellenado como atributo de resultado de búsqueda de alumno de nivel superior en esta operación. Un fragmento no es una exportación de correo electrónico sin restricciones. |
| `data[].relationships.model.data` | El tipo/id relacionado real. La relación compartida es polimórfica; la expansión admitida de esta operación está dirigida a los usuarios. |
| incluido[] | Recursos completos conexos cuando se soliciten y estén disponibles; unirse por tipo e id, no por posición de resultado de búsqueda. |

### Cuerpo del informe e información de error

Los cuerpos de informe para publicaciones, comentarios y respuestas utilizan `data.type`=reportAbuse y `data.attributes.reason` como una cadena. Los informes correctos no devuelven ningún recurso de informe. La presentación de informes por parte de la Junta no es una acción de un órgano. Para los errores de solicitudes controladas, lea la información de estado/título/origen plana descrita en [Solucionar errores](#errors) e inspeccione el código/errorId solo cuando esté presente.

Los atributos desconocidos se pueden omitir, mientras que los tipos incorrectos en campos reconocidos pueden seguir fallando. Utilice los cuerpos mínimos de los puntos finales y confirme los valores previstos después de cada escritura; no pegue una respuesta completa en el PATCH.

<a id="includes"></a>

## Utilizar include para recuperar información relacionada

### Leer la vinculación y los atributos incrustados de forma diferente

Utilice include sólo cuando la operación lo publique y lo consuma. Una solicitud limpia es aquella que no tiene una consulta de inclusión. Una respuesta limpia puede seguir conteniendo vinculación de relación, objetos incrustados o usuarios de mención incluidos automáticamente. Los ejemplos abreviados que se muestran a continuación muestran las teclas para desplazarse; no garantizan que se devuelvan todos los objetos vinculados o atributos del mismo nivel.

| Ubicación de respuesta | Cómo se usa |
| --- | --- |
| datos o datos[] | Recurso(s) primario(es); mantenga el tipo y el id. |
| `data.attributes` | Atributos legibles ordinarios y objetos incrustados. |
| `data.relationships.<name>.data` | Tipo relacionado/varillaje ID. Un identificador de vinculación no es el objeto relacionado completo. |
| incluido[] | Recursos relacionados completos cuando estén disponibles; coincidencia por el par (tipo, id). |
| `attributes.user` / windowsStats en un perfil social | Atributos incrustados, no `relationships.user` ni un contenedor de usuario incluido. Use el perfil `data.id` para el ID de usuario. |
| `attributes.resource` / myPoll en el contenido | Valores incrustados, no vinculación de ID a un recurso incluido independiente. |
| `meta.errors[]` donde esté presente | Una respuesta HTTP correcta puede contener información de carga parcial. La vinculación relacionada también se puede omitir cuando no se puede resolver. |

En cada paso, relaciona el **tipo e id. vinculados** con un objeto incluido. No coincidan sólo en el identificador o en la posición de matriz. No derive un identificador URI de seguimiento pluralizando un tipo de recurso. Utilice los puntos finales de detección de ID o detalles admitidos que se describen en esta guía.

La coma normalmente solicita rutas de relación del mismo nivel, como createdBy,skills en una lectura de tablero. Punto sigue una cadena, como skills.levels. La búsqueda de **usuarios del tablero es una excepción:** usa una ruta separada por puntos por solicitud; no combine sus expansiones de modelo con comas.

| Ejemplo incluye | Significado |
| --- | --- |
| createdBy,aptitudes | Creador del tablero y habilidades asociadas. |
| skills.levels | Aptitudes del tablero y, a continuación, los niveles de aptitud vinculados. |
| parent.parent | Para un comentario: su puesto, luego el tablero del puesto. Para obtener una respuesta: su comentario, luego el post del comentario. |
| parent.parent.parent | Para obtener una respuesta: comentar, publicar y, a continuación, abordar. |
| model.manager | Para la búsqueda de usuarios del tablero: el usuario vinculado y, a continuación, el responsable de ese usuario cuando se permita. |
| `data.relationships.parent` | Incorrecto: las claves de contenedor de respuesta no son segmentos include-path. |
| `attributes.resource` | Sintaxis de inclusión incorrecta: resource es un atributo incrustado para leer, no una expresión de ruta de respuesta para enviar. |

Mantenga los filtros originales, el orden y el tamaño de página al agregar un archivo include. Comience en la primera página cuando cambie el contexto de inclusión y conserve el mismo contexto mientras sigue las continuaciones. El máximo de páginas normal sigue siendo 10. Para la búsqueda de usuarios del tablero, cada ruta de inclusión tiene un máximo de siete segmentos separados por puntos.

### Incluir soporte por operación y rol

| # | Operación | Inclusión de alumnos | Admin Include | Expansión / Alternativa | Clave de Inspect |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /socialProfiles` | No publicado/consumido | No disponible | Lea las estadísticas de usuario y windows directamente desde los atributos donde aparecen. | `data[].attributes.user` / windowsStats |
| 2 | `GET /socialProfiles/{id}` | No publicado/consumido | No disponible | Lea las estadísticas de usuario y windows directamente desde los atributos donde aparecen. | `data.attributes.user` / windowsStats |
| 3 | `GET /socialProfiles/{id}/followed` | No publicado/consumido | No disponible | Lea las estadísticas de usuario y windows directamente desde los atributos donde aparecen. | `data[].attributes.user` / windowsStats |
| 4 | `GET /socialProfiles/{id}/followers` | No publicado/consumido | No disponible | Lea las estadísticas de usuario y windows directamente desde los atributos donde aparecen. | `data[].attributes.user` / windowsStats |
| 5 | `POST /socialProfiles/{id}/followers` | No publicado/consumido | No disponible | Lea las estadísticas de usuario y windows directamente desde los atributos donde aparecen. | No se devolvió el cuerpo del recurso. |
| 6 | `DELETE /socialProfiles/{id}/followers` | No publicado/consumido | No disponible | Lea las estadísticas de usuario y windows directamente desde los atributos donde aparecen. | No se devolvió el cuerpo del recurso. |
| 7 | `GET /boards` | Publicado | No disponible | createdBy; las cualificaciones; luego habilidades.niveles | `data[].relationships.createdBy.data` / `relationships.skills.data[]` |
| 8 | `GET /boards/{id}` | Publicado | No disponible | createdBy; las cualificaciones; luego habilidades.niveles | `data.relationships.createdBy.data` / `relationships.skills.data[]` |
| 9 | `POST /boards` | No publicado/consumido | No disponible | No incluir en esta escritura; utilizar su GET de confirmación cuando proceda. | La vinculación de recursos devuelta no agrega una consulta de inclusión a esta escritura. |
| 10 | `PATCH /boards/{id}` | No publicado/consumido | No disponible | No incluir en esta escritura; utilizar su GET de confirmación cuando proceda. | La vinculación de recursos devuelta no agrega una consulta de inclusión a esta escritura. |
| 11 | `DELETE /boards/{id}` | No publicado/consumido | No disponible | Utilizar la operación de limpieza; no se proporciona ninguna expansión de recursos relacionados. | No se promete respuesta de inclusión. |
| 12 | `POST /boards/{id}/favorite` | No publicado/consumido | No disponible | Utilizar la operación de limpieza; no se proporciona ninguna expansión de recursos relacionados. | No se promete respuesta de inclusión. |
| 13 | `DELETE /boards/{id}/favorite` | No publicado/consumido | No disponible | Utilizar la operación de limpieza; no se proporciona ninguna expansión de recursos relacionados. | No se promete respuesta de inclusión. |
| 14 | `GET /boards/{id}/moderators` | Publicado | No disponible | cuenta; administrador o administrador permitido.administrador | `data[].relationships.account.data` / manager.data |
| 15 | `POST /boards/{id}/moderators` | No publicado/consumido | No disponible | No incluir en esta escritura; utilizar su GET de confirmación cuando proceda. | No se devolvió el cuerpo del recurso. |
| 16 | `GET /boards/{id}/users` | Publicado | No disponible | cuenta; administrador o administrador permitido.administrador | `data[].relationships.account.data` / manager.data |
| 17 | `POST /boards/{id}/users` | No publicado/consumido | No disponible | No incluir en esta escritura; utilizar su GET de confirmación cuando proceda. | No se devolvió el cuerpo del recurso. |
| 18 | `POST /boards/{id}/reportAbuse` | No publicado/consumido | No disponible | Utilizar la operación de limpieza; no se proporciona ninguna expansión de recursos relacionados. | No se promete respuesta de inclusión. |
| 19 | `POST /boards/{id}/views` | Publicado pero ignorado | No disponible | Use `GET /boards/{id}` por separado para los datos de tablero relacionados. | No se devuelve ningún cuerpo. |
| 20 | `GET /social/board/{boardId}/user/search` | Publicado | No disponible | Una ruta por llamada: modelo y, a continuación, model.manager donde se permita | `data[].relationships.model.data` |
| 21 | `GET /boards/{id}/posts` | Publicado | No disponible | principal; createdBy; luego parent.skills o parent.createdBy | `data[].relationships.parent.data` / createdBy.data |
| 22 | `POST /boards/{id}/posts` | No publicado/consumido | No disponible | No incluir en esta escritura; utilizar su GET de confirmación cuando proceda. | La vinculación de recursos devuelta no agrega una consulta de inclusión a esta escritura. |
| 23 | `GET /posts` | Publicado | No disponible | principal; createdBy; luego parent.skills o parent.createdBy | `data[].relationships.parent.data` / createdBy.data |
| 24 | `GET /posts/{id}` | Publicado | No disponible | principal; createdBy; luego parent.skills o parent.createdBy | `data.relationships.parent.data` / createdBy.data |
| 25 | `PATCH /posts/{id}` | No publicado/consumido | No disponible | No incluir en esta escritura; utilizar su GET de confirmación cuando proceda. | La vinculación de recursos devuelta no agrega una consulta de inclusión a esta escritura. |
| 26 | `DELETE /posts/{id}` | No publicado/consumido | No disponible | Utilizar la operación de limpieza; no se proporciona ninguna expansión de recursos relacionados. | No se promete respuesta de inclusión. |
| 27 | `POST /posts/{id}/pollvote` | No publicado/consumido | No disponible | Utilizar la operación de limpieza; no se proporciona ninguna expansión de recursos relacionados. | No se promete respuesta de inclusión. |
| 28 | `POST /posts/{id}/reportAbuse` | No publicado/consumido | No disponible | No incluir en esta escritura; utilizar su GET de confirmación cuando proceda. | No se devolvió el cuerpo del recurso. |
| 29 | `POST /posts/{id}/vote` | No publicado/consumido | No disponible | Utilizar la operación de limpieza; no se proporciona ninguna expansión de recursos relacionados. | No se promete respuesta de inclusión. |
| 30 | `DELETE /posts/{id}/vote` | No publicado/consumido | No disponible | Utilizar la operación de limpieza; no se proporciona ninguna expansión de recursos relacionados. | No se promete respuesta de inclusión. |
| 31 | `GET /posts/{id}/comments` | Publicado | No disponible | principal; createdBy; luego parent.parent | `data[].relationships.parent.data` / createdBy.data |
| 32 | `POST /posts/{id}/comments` | No publicado/consumido | No disponible | No incluir en esta escritura; utilizar su GET de confirmación cuando proceda. | La vinculación de recursos devuelta no agrega una consulta de inclusión a esta escritura. |
| 33 | `GET /comments/{id}` | Publicado | No disponible | principal; createdBy; luego parent.parent | `data.relationships.parent.data` / createdBy.data |
| 34 | `PATCH /comments/{id}` | No publicado/consumido | No disponible | No incluir en esta escritura; utilizar su GET de confirmación cuando proceda. | La vinculación de recursos devuelta no agrega una consulta de inclusión a esta escritura. |
| 35 | `DELETE /comments/{id}` | No publicado/consumido | No disponible | Utilizar la operación de limpieza; no se proporciona ninguna expansión de recursos relacionados. | No se promete respuesta de inclusión. |
| 36 | `POST /comments/{id}/reportAbuse` | No publicado/consumido | No disponible | No incluir en esta escritura; utilizar su GET de confirmación cuando proceda. | No se devolvió el cuerpo del recurso. |
| 37 | `POST /comments/{id}/vote` | No publicado/consumido | No disponible | Utilizar la operación de limpieza; no se proporciona ninguna expansión de recursos relacionados. | No se promete respuesta de inclusión. |
| 38 | `DELETE /comments/{id}/vote` | No publicado/consumido | No disponible | Utilizar la operación de limpieza; no se proporciona ninguna expansión de recursos relacionados. | No se promete respuesta de inclusión. |
| 39 | `GET /comments/{id}/replies` | Publicado | No disponible | principal; createdBy; luego parent.parent.parent | `data[].relationships.parent.data` / createdBy.data |
| 40 | `POST /comments/{id}/replies` | No publicado/consumido | No disponible | No incluir en esta escritura; utilizar su GET de confirmación cuando proceda. | La vinculación de recursos devuelta no agrega una consulta de inclusión a esta escritura. |
| 41 | `GET /replies/{id}` | Publicado | No disponible | principal; createdBy; luego parent.parent.parent | `data.relationships.parent.data` / createdBy.data |
| 42 | `PATCH /replies/{id}` | No publicado/consumido | No disponible | No incluir en esta escritura; utilizar su GET de confirmación cuando proceda. | La vinculación de recursos devuelta no agrega una consulta de inclusión a esta escritura. |
| 43 | `DELETE /replies/{id}` | No publicado/consumido | No disponible | Utilizar la operación de limpieza; no se proporciona ninguna expansión de recursos relacionados. | No se promete respuesta de inclusión. |
| 44 | `POST /replies/{id}/reportAbuse` | No publicado/consumido | No disponible | No incluir en esta escritura; utilizar su GET de confirmación cuando proceda. | No se devolvió el cuerpo del recurso. |
| 45 | `POST /replies/{id}/vote` | No publicado/consumido | No disponible | Utilizar la operación de limpieza; no se proporciona ninguna expansión de recursos relacionados. | No se promete respuesta de inclusión. |
| 46 | `DELETE /replies/{id}/vote` | No publicado/consumido | No disponible | Utilizar la operación de limpieza; no se proporciona ninguna expansión de recursos relacionados. | No se promete respuesta de inclusión. |

### Tablero: creador, aptitudes y niveles de aptitudes

Use `learner:read` y un id. de tablero devuelto por `GET /boards`. Los mismos campos aparecen bajo los datos [] para la lista de tableros. Reemplace cada ID de ejemplo por valores de la cuenta de prueba.

#### Empieza con una llamada de tabla limpia

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

Lea `data.attributes.name` y el vínculo disponible. `data.relationships.createdBy.data` es un identificador de usuario; `data.relationships.skills.data[]` contiene identificadores de aptitudes. El ejemplo es solo de vinculación, no es una garantía de que las respuestas limpias nunca contengan objetos incluidos.

#### Añadir el creador

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    }
  ]
}
```

Siga createdBy.data con type=user/id=48213, busque ese par en included y lea el `attributes.name` del usuario coincidente. No leer un usuario completo en `relationships.createdBy.data.attributes`.

#### Añada las aptitudes junto al creador

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy,skills
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    }
  ]
}
```

Siga cada identificador skills.data[] con type=skill. Lea la vinculación `attributes.name`/estado de la aptitud coincidente y sus niveles. Los identificadores de definición de aptitudes proceden de `GET /skills`; los identificadores de nivel de aptitud proceden de la vinculación de niveles devuelta o `GET /skills/{skillId}?include=levels`.

#### Continuar de aptitudes a niveles

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy,skills.levels
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    },
    {
      "id": "5107_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Foundation",
        "level": "1",
        "maxCredits": 10
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "5107",
            "type": "skill"
          }
        }
      }
    }
  ]
}
```

Primer tablero de correspondencia -> aptitud por tipo/id, luego siga el `relationships.levels.data[]` de esa aptitud para type=skillLevel/id=5107_1. Nivel de lectura.`attributes.level` como cadena y maxCredits como número. El identificador de nivel de ejemplo es un valor devuelto ilustrativo; no lo cree a partir del ID de aptitud.

### Publicación: habilidades de tablero principal y tablero

Usar un id. de publicación de `GET /boards/{id}/posts` o `GET /posts`. Mantenga el filtro explícito de ordenación y estado de la lista al expandir una respuesta de lista.

#### Leer una publicación sin incluir

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

Lea `data.type`=post y `data.relationships.parent.data`. El elemento primario tiene type=board, no type=post. Este vínculo proporciona el ID del tablero para lecturas de tablero posteriores.

#### Resolver el tablero principal

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101?include=parent
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  },
  "included": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

Coincidir con parent.data type=board/id=72101 en incluido. Lea la vinculación de `attributes.name` de ese tablero y su propio creador/aptitud.

#### Ampliar a las aptitudes del tablero

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101?include=parent,parent.skills
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  },
  "included": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    }
  ]
}
```

La segunda ruta continúa desde los `relationships.skills.data[]` del tablero, no desde los atributos del mensaje. Haga coincidir type=skill/id=5107 y lea su nombre. parent.skills.levels puede continuar con la misma relación de nivel de aptitud devuelta donde esté disponible.

### Comentario: publicación y, a continuación, tablero

#### Comenzar con un comentario limpio

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

La vinculación principal del comentario es type=post/id=93101. Su vínculo createdBy identifica al propietario del comentario, no al propietario del mensaje de pregunta.

#### Resolver la publicación

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101?include=parent
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  },
  "included": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

Buscar type=post/id=93101 en incluido. Lea el valor de postedType y el propio creador y vínculo principal de la publicación. Estas claves son útiles para el flujo de trabajo de pregunta-respuesta autorizado por separado.

#### Continuar con el tablero

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101?include=parent,parent.parent
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  },
  "included": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    },
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

Siga el `relationships.parent.data` de la publicación incluida para type=board/id=72101. Coincidir con ese par en incluido y leer su nombre. No trate parent.parent como un segundo atributo principal en el comentario principal.

### Responder: comentar, publicar y tablero

#### Comenzar con una respuesta limpia

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

La vinculación principal de la respuesta es type=comment/id=112101. No es un identificador de correo o tablero.

#### Resolver el comentario

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    }
  ]
}
```

Coincidir con el comentario principal en incluido. Lea su texto y su propia vinculación post. No reutilice el ID de respuesta principal como ID de comentario.

#### Agregar la publicación principal

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent,parent.parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    },
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

Siga el archivo parent.data del comentario incluido para type=post/id=93101. Lea el texto de la publicación, el tipo de publicación y la vinculación del tablero.

#### Continuar con el tablero

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent,parent.parent,parent.parent.parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    },
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    },
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

Respuesta inversa -> comentario -> publicación -> tablero, tipo coincidente e id en cada paso. Los recursos coincidentes pueden aparecer en cualquier orden en incluido. La ruta de acceso consta de tres segmentos de relación, no de tres nombres de contenedor JSON.

### Listas de usuarios y moderadores del tablero

Ambas lecturas de la lista devuelven recursos de usuario, pero representan diferentes funciones de pertenencia. Utilizar las relaciones permitidas del usuario para una inclusión; no solicitar include=board. El mismo patrón de expansión se aplica a /moderators.

#### Leer una lista de usuarios limpia

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

Lea cada usuario `data[].id` y los atributos de visualización necesarios. Una lista vacía no valida por sí misma la existencia de la junta ni demuestra que no existen otras funciones de los participantes.

#### Agregar una relación de cuenta permitida

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10&include=account
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      },
      "relationships": {
        "account": {
          "data": {
            "id": "9011",
            "type": "account"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "9011",
      "type": "account",
      "attributes": {
        "name": "Example Learning Account"
      }
    }
  ]
}
```

Cuando la relación de cuenta está disponible, se incluye el tipo de coincidencia=account/id=9011. Obtenga los Id. de cuenta de la vinculación de cuenta de usuario devuelta o `GET /user?include=account`, no de un objeto de usuario incrustado de perfil social. Una expansión permitida del administrador sigue el mismo patrón de vinculación de usuarios; puede que falte una cadena privada de gestores de pares.

### Búsqueda tablero-usuario y modelo polimórfico

El recurso searchResult compartido tiene una relación de modelo polimórfica. Lea el `relationships.model.data.type`/id real antes de elegir cómo navegar por el objeto incluido. Esta operación de tablero-usuario amplía usuarios; cambiar include no es una forma de buscar un curso, catálogo u otra familia de modelos.

#### Comenzar con una búsqueda limpia de usuarios del tablero

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

El tipo principal es searchResult, mientras que la vinculación del modelo tiene type=user. La coincidencia se realiza mediante la vinculación del modelo, no suponiendo que todos los identificadores principales pertenezcan a un tipo arbitrario de usuario/recurso.

#### Solicitar el usuario vinculado

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&include=model
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

Haga coincidir model.data type=user/id=48214 y lea el `attributes.name` del usuario incluido. Esta operación no rellena un atributo de correo electrónico de resultados de búsqueda de alumno de nivel superior.

#### Extender con una ruta de administrador, donde se permita

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&include=model.manager
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      },
      "relationships": {
        "manager": {
          "data": {
            "id": "48216",
            "type": "user"
          }
        }
      }
    },
    {
      "id": "48216",
      "type": "user",
      "attributes": {
        "name": "Taylor Morgan",
        "avatarUrl": "https://example.com/avatars/48216.png"
      }
    }
  ]
}
```

Si se devuelve la vinculación permitida, primero debe coincidir con el usuario del modelo y, a continuación, `relationships.manager.data` de ese usuario a type=user/id=48216. El ID del responsable procede del vínculo devuelto o de una lectura de usuario autorizada por separado. Este es un ejemplo de forma condicional; no se fabrica ningún administrador cuando no hay ningún vínculo. Utilice una ruta, model.manager, en lugar de include=model,model.manager.

### Leer contenido incrustado sin inventar una relación

```json
{
  "data": {
    "id": "93102",
    "type": "post",
    "attributes": {
      "postingType": "POLL",
      "text": "Which check should be completed first?",
      "otherData": "[{\"id\":1,\"text\":\"Check board visibility\",\"resourceId\":null},{\"id\":2,\"text\":\"Check caller access\",\"resourceId\":null}]",
      "myPoll": {
        "optionId": 2,
        "dateCreated": "2026-10-21T11:00:00.000Z"
      },
      "resource": {
        "contentType": "FILE",
        "data": "https://example.com/social/test-file.pdf",
        "sourceUrl": "https://example.com/social/test-file.pdf",
        "state": "SUCCESS",
        "duration": 0
      }
    }
  }
}
```

En esta forma abreviada, myPoll y resource son atributos incrustados. Lea myPoll.optionId como selección devuelta y resource.data como valor/URL del recurso. Ninguno de los objetos proporciona un identificador para utilizarlo como filtro de recursos independiente en estos cinco grupos. Los identificadores de opción proceden de las opciones representadas por la cadena otherData de la publicación; use uno de esos identificadores de opción reales en votación de encuesta. Las direcciones URL de ejemplo son valores ficticios, no activos cargados listos para usar.

### Controlar datos relacionados parciales y que faltan

1. Distinguir una clave de relación que falta, una vinculación explícita nula o vacía, un identificador sin su objeto completo y un objeto incluido disponible. No invente los atributos que faltan.
2. Si existe un vínculo, cotejar por tipo e id; si no hay ninguna coincidencia disponible, mantenga la relación sin resolver en lugar de reclamar que el objeto vinculado no existe.
3. Inspect `meta.errors` cuando se devuelva y recuerde que también se puede omitir la vinculación no resuelta. Una respuesta de 200 no es prueba de que todas las ampliaciones solicitadas se hayan completado.
4. Utilice el punto final de detalle autorizado correcto para resolver los datos necesarios por separado. Mantenga la misma cuenta o región y no envíe un token de portador a un origen devuelto no aprobado.
5. Administrador o participante del tablero: compruebe el objeto y la audiencia subyacentes en la interfaz de usuario para ver si existe un problema de acceso/datos genuino. La integración corrige una ruta de acceso no válida; un autor no puede invalidar la visibilidad del mismo nivel ni el ámbito del token.

<a id="social-profile"></a>

## API de perfil social

Lee estadísticas sociales y sigue a las personas. Un ID de perfil social es igual al ID de usuario, pero el resultado de un perfil social depende de las estadísticas sociales disponibles.

<a id="endpoint-1"></a>

### Extremo 1

**GET /socialProfiles**

Lee los perfiles sociales ordenados por puntos sociales o recuento de publicaciones, con una ventana opcional de tiempo posterior al recuento.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Utilice un token de alumno para la cuenta deseada. Trata esta clasificación como una vista de actividad social para toda la cuenta, no como una réplica de la tabla de posiciones del ámbito de la interfaz de usuario ni como un directorio sin restricciones.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| page[offset] | Consulta | No | Entero; predeterminado 0 | Número de registros que se van a omitir. Utilice un valor no negativo. |
| page[limit] | Consulta | No | Entero; predeterminado 10 | Máximo normal 10, con o sin inclusión. Usa un tamaño de página positivo. |
| sort | Consulta | No | Cadena; default -socialPoints | Valores permitidos: socialPoints, -socialPoints, postCount, -postCount. |
| filter.window | Consulta | No | Cadena; default allTime | Valores permitidos: AllTime, 7, 14, 30. Se aplica al recuento de publicaciones en ventanas, no a los SocialPoints de duración. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles?page[offset]=0&page[limit]=10&sort=-socialPoints&filter.window=7
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK. Respuesta abreviada; los atributos visibles dependen del registro devuelto.

```json
{
  "data": [
    {
      "id": "48213",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 3,
        "postCount": 9,
        "socialPoints": 120,
        "user": {
          "name": "Jordan Lee",
          "avatarUrl": "https://example.com/avatars/48213.png"
        },
        "windowedStats": {
          "postCount": 3
        }
      }
    }
  ]
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | Desplazamiento; desplazamiento predeterminado 0 y límite 10; normal máximo 10. |
| Ordenación | Utilice los cuatro valores de ordenación permitidos. Un signo menos inicial selecciona el orden descendente correspondiente. |
| El alumno incluye | No publicado ni consumido. Los detalles de usuario y los windowedStats son atributos incrustados, no una expansión de inclusión. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Límite de páginas excedido | El máximo normal de páginas es 10. | [Pasos ordenados](#error-page) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Corregir valores de página negativos y valores de consulta no válidos. | [Pasos ordenados](#error-format) |
| 400 | Tipo de campo incorrecto | Utilice un valor de sort y filter.window compatible. | [Pasos ordenados](#error-query-values) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Lea `data[].id` y `data[].attributes`. El nombre de usuario está en `attributes.user.name`. Lea `attributes.windowedStats.postCount` para la ventana solicitada y `attributes.socialPoints` para los puntos de redes sociales devueltos.

**Notas de uso**

- No leer `attributes.user.id`: el objeto de usuario incrustado omite su identificador. El perfil `data.id` es el id. de usuario.
- La ventana cambia las estadísticas posteriores al recuento, no el total de puntos sociales de duración. Iniciar una nueva secuencia de páginas si cambia la ordenación o la ventana.

<a id="endpoint-2"></a>

### Extremo 2

**GET /socialProfiles/{id}**

Lea las estadísticas sociales y los detalles de usuarios incrustados de un usuario.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Obtener el id. de usuario de `GET /user`, `GET /users` o de la lista de perfiles. Un registro de usuario de cuenta por sí solo no garantiza un registro de estadísticas sociales.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de usuario de `GET /user`, `GET /users` o `GET /socialProfiles`. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48213
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK con un recurso de perfil social. Forma abreviada de éxito:

```json
{
  "data": {
    "id": "48213",
    "type": "socialProfile",
    "attributes": {
      "commentCount": 7,
      "followerCount": 3,
      "postCount": 9,
      "socialPoints": 120,
      "user": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      },
      "windowedStats": {
        "postCount": 9
      }
    }
  }
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido. Los detalles de usuario y los windowedStats son atributos incrustados, no una expansión de inclusión. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | El objeto no existe | El resultado del perfil social solicitado no está disponible. | [Pasos ordenados](#error-object) |
| 400 | Error genérico. Compruebe sus datos. | Corrija un identificador de usuario numérico mal formado. | [Pasos ordenados](#error-format) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Lea `data.id` como identificador de usuario. Lea las estadísticas en `data.attributes` y los detalles del usuario en `data.attributes.user`. No se requiere ninguna vinculación `data.relationships.user` para leer el usuario incrustado.

**Notas de uso**

- No se ha publicado ningún parámetro filter.window aquí; utilice el punto final de la lista para una ventana de recuento posterior seleccionada.
- Esta no es una API para editar el nombre, correo electrónico o biografía de un usuario de cuenta.

<a id="endpoint-3"></a>

### Extremo 3

**GET /socialProfiles/{id}/watched**

Enumere las personas seguidas por el alumno autenticado.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Llame a `GET /user` con el mismo token de alumno y use su `data.id` en la ruta de acceso. Esta operación es de solo lectura.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Identificador de usuario actual requerido de `GET /user` con este mismo distintivo. |
| page[offset] | Consulta | No | Entero; predeterminado 0 | Número de registros que se van a omitir. Utilice un valor no negativo. |
| page[limit] | Consulta | No | Entero; predeterminado 10 | Máximo normal 10, con o sin inclusión. Usa un tamaño de página positivo. |
| sort | Consulta | No | Cadena; fecha predeterminadaCreado | Valores permitidos: dateCreated, -dateCreated. Ordena la fecha de creación de la siguiente relación. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48213/followed?page[offset]=0&page[limit]=10&sort=dateCreated
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK con una lista de perfil social. Una matriz de datos vacía puede significar que el alumno no sigue a ninguna persona que coincida.

```json
{
  "data": [
    {
      "id": "48214",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 5,
        "postCount": 18,
        "socialPoints": 150,
        "user": {
          "name": "Casey Chen",
          "avatarUrl": "https://example.com/avatars/48214.png"
        },
        "windowedStats": {
          "postCount": 18
        }
      }
    }
  ]
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | Desplazamiento; valor predeterminado 0/10; normal máximo 10. |
| Ordenación | dateCreated o -dateCreated; fecha predeterminadaCreado. |
| El alumno incluye | No publicado ni consumido. Los detalles de usuario y los windowedStats son atributos incrustados, no una expansión de inclusión. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Límite de páginas excedido | El máximo normal de páginas es 10. | [Pasos ordenados](#error-page) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Corregir valores de página negativos y valores de consulta no válidos. | [Pasos ordenados](#error-format) |
| 400 | Discrepancia de usuario | El usuario de la variable path no coincide con el usuario actual | [Pasos ordenados](#error-self) |
| 400 | Tipo de campo incorrecto | Utilice un valor de ordenación admitido. | [Pasos ordenados](#error-query-values) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Cada `data[].id` es un usuario al que sigue el llamador. Utilice ese ID para su perfil social o una lectura de usuario autorizada por separado.

**Notas de uso**

- La descripción de la referencia de API puede indicar la dirección opuesta. Esta ruta devuelve las personas que sigue el llamador.
- No sustituya el ID de otra persona, incluso cuando esa persona esté visible en la interfaz de usuario.

<a id="endpoint-4"></a>

### Extremo 4

**GET /socialProfiles/{id}/seguidores**

Enumere las personas que siguen al usuario identificado en la ruta.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Use el id. de usuario de destino devuelto por `GET /users`, `GET /user` o `GET /socialProfiles` en la misma cuenta.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de usuario de `GET /user`, `GET /users` o `GET /socialProfiles`. |
| page[offset] | Consulta | No | Entero; predeterminado 0 | Número de registros que se van a omitir. Utilice un valor no negativo. |
| page[limit] | Consulta | No | Entero; predeterminado 10 | Máximo normal 10, con o sin inclusión. Usa un tamaño de página positivo. |
| sort | Consulta | No | Cadena; fecha predeterminadaCreado | Valores permitidos: dateCreated, -dateCreated. Ordena la fecha de creación de la siguiente relación. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers?page[offset]=0&page[limit]=10&sort=dateCreated
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK con una lista de perfil social. Forma abreviada:

```json
{
  "data": [
    {
      "id": "48213",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 3,
        "postCount": 9,
        "socialPoints": 120,
        "user": {
          "name": "Jordan Lee",
          "avatarUrl": "https://example.com/avatars/48213.png"
        },
        "windowedStats": {
          "postCount": 3
        }
      }
    }
  ]
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | Desplazamiento; valor predeterminado 0/10; normal máximo 10. |
| Ordenación | dateCreated o -dateCreated; fecha predeterminadaCreado. |
| El alumno incluye | No publicado ni consumido. Los detalles de usuario y los windowedStats son atributos incrustados, no una expansión de inclusión. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Límite de páginas excedido | El máximo normal de páginas es 10. | [Pasos ordenados](#error-page) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Corregir valores de página negativos y valores de consulta no válidos. | [Pasos ordenados](#error-format) |
| 400 | Tipo de campo incorrecto | Utilice un valor de ordenación admitido. | [Pasos ordenados](#error-query-values) |
| 400 | Error genérico. Compruebe sus datos. | Corrija un identificador de usuario numérico mal formado. | [Pasos ordenados](#error-format) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Cada `data[].id` identifica a un seguidor del usuario de la ruta de acceso. Una lista vacía no establece que el usuario de la cuenta no existe.

**Notas de uso**

- La descripción de la referencia de API puede indicar la dirección opuesta. Esta ruta devuelve los seguidores del destino, no la lista siguiente del destino.

<a id="endpoint-5"></a>

### Extremo 5

**POST /socialProfiles/{id}/seguidores**

Seguir a un usuario activo de la cuenta actual como alumno autenticado.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Elija otro usuario de prueba. Obtenga el id. de destino de `GET /users` o `GET /users/{id}` y compruebe la cuenta deseada y el usuario activo. Una GET de confirmación también requiere `learner:read`.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de usuario de destino a seguir, de `GET /users` o `GET /users/{id}`. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

201 Creado sin cuerpo de respuesta. No espere un ID de perfil o de registro de seguimiento devuelto.

```http
HTTP/1.1 201 Created
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido. Los detalles de usuario y los windowedStats son atributos incrustados, no una expansión de inclusión. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | El objeto no existe | El destino no es un usuario activo disponible en esta cuenta. | [Pasos ordenados](#error-object) |
| 400 | Error genérico. Compruebe sus datos. | Corrija un identificador de usuario de destino incorrecto. | [Pasos ordenados](#error-format) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Con `learner:read`, llame a `GET /socialProfiles/48213/followed` usando el identificador de llamada de `GET /user`. Busque el destino seguido por su perfil `data.id`, siguiendo las páginas de desplazamiento según sea necesario.

**Notas de uso**

- La respuesta de éxito es 201, no la declaración genérica 200 de la referencia de API.
- No agregue un cuerpo de solicitud no documentado ni asuma que repetir un seguimiento es un reintento idempotente. Lea primero la siguiente lista después de un resultado incierto.

<a id="endpoint-6"></a>

### Extremo 6

**DELETE /socialProfiles/{id}/seguidores**

Deje de seguir al usuario de destino como alumno autenticado.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Utilice el identificador de usuario de destino, no el identificador de autor de la llamada ni un identificador de seguimiento de registro creado. Lea primero la siguiente lista del llamador cuando concilie una solicitud anterior incierta.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de usuario de destino que se va a dejar de seguir, de `GET /users` o de la lista `GET /socialProfiles/{id}/followed` del llamador. |

**Solicitud**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

204 Sin contenido. No hay un cuerpo de respuesta JSON.

```http
HTTP/1.1 204 No Content
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido. Los detalles de usuario y los windowedStats son atributos incrustados, no una expansión de inclusión. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | El objeto no existe | El usuario de destino no está disponible en la cuenta actual. | [Pasos ordenados](#error-object) |
| 400 | Error genérico. Compruebe sus datos. | Corrija el ID de usuario de destino o la solicitud incorrecta. | [Pasos ordenados](#error-format) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Con `learner:read`, llame al `GET /socialProfiles/{id}/followed` del llamador y compruebe que el destino ya no se encuentra en la secuencia devuelta a continuación.

**Notas de uso**

- La respuesta de éxito es 204, no el 200 genérico que se muestra en la referencia de API.
- No use `DELETE /socialProfiles/{id}`; eso no es una operación en esta familia.

<a id="board"></a>

## API de tablero

Descubra tableros y utilice detalles de tableros admitidos, favoritos, abono de usuarios, moderadores, vistas y búsqueda de usuarios de tableros. Las listas de usuarios y moderadores representan diferentes funciones de pertenencia, no una lista completa de participantes.

<a id="endpoint-7"></a>

### Extremo 7

**GET /boards**

Tableros de lista visibles en el contexto de la cuenta actual y del llamador, utilizando filtros y ordenación admitidos.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 10 solicitudes por minuto |

**Antes De Llamar**

Utilice el contexto de alumno deseado. Obtenga los identificadores de creador de `GET /user` o `GET /users` y los identificadores de definición de aptitud de `GET /skills` antes de aplicar esos filtros.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| incluir | Consulta | No | Cadena | Rutas relacionadas como createdBy y skills. |
| page[offset] | Consulta | No | Entero; predeterminado 0 | Número de registros que se van a omitir. Utilice un valor no negativo. |
| page[limit] | Consulta | No | Entero; predeterminado 10 | Máximo normal 10, con o sin inclusión. Usa un tamaño de página positivo. |
| sort | Consulta | No | Cadena; nombre predeterminado | Permitido: nombre, -nombre, dateCreated, dateUpdated, relevancia, -relevancia, -dateCreated, -dateUpdated, activityDate, -activityDate. |
| filter.boardType | Consulta | No | Cadena | Permitido: MyBoards, FavoriteBoards. Omitir para la lista normal de tableros visibles. |
| ids | Consulta | No | ID separados por comas; máx. 10 | Id. de placa devueltos por `GET /boards`; se siguen aplicando restricciones de cuenta y visibilidad. |
| filter.createdBy | Consulta | No | Cadena de ID de usuario | Id. de creador de `GET /user` o `GET /users`. |
| filter.state | Consulta | No | Cadena | Permitido: ACTIVO, ELIMINADO. Active ACTIVE deliberadamente para la vista de tablero activo. |
| filter.board.skills | Consulta | No | ID de aptitudes separados por comas | Id. de definición de aptitud activos de `GET /skills`. Validarlos antes de filtrar. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=10&sort=name&filter.state=ACTIVE
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK con una lista de la junta. Forma abreviada:

```json
{
  "data": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "description": "Share practical API integration questions.",
        "richTextdescription": "Share practical API integration questions.",
        "visibility": "PUBLIC",
        "state": "ACTIVE",
        "postingAllowed": true,
        "isFavorite": false,
        "postCount": 4,
        "viewsCount": 12,
        "userCount": 3
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | Desplazamiento; valor predeterminado 0/10; normal cap 10. Los lotes de ID publicados contienen como máximo 10 ID y pueden omitir la paginación normal. |
| Ordenación | Utilice los valores de ordenación enumerados; nombre predeterminado. Seleccione activityDate o -activityDate para el orden de actividades. |
| El alumno incluye | Publicado. Comience por createdBy o skills; combine rutas del mismo nivel en estas lecturas y amplíe skills.levels donde se devuelven los niveles de aptitud relacionados. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Límite de páginas excedido | El máximo normal de páginas es 10. | [Pasos ordenados](#error-page) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Corregir valores de página negativos y valores de consulta no válidos. | [Pasos ordenados](#error-format) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Más de 10 entradas de consulta de id. | [Pasos ordenados](#error-ids) |
| 400 | Tipo de campo incorrecto | Filtro o valor de ordenación no admitidos. | [Pasos ordenados](#error-query-values) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Ruta de inclusión no válida. | [Pasos ordenados](#error-include) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Lea `data[].id` para operaciones posteriores del tablero. Compruebe la visibilidad, el estado, la publicación, los objetos permitidos y las relaciones devueltas antes de presentar acciones.

**Notas de uso**

- MyBoards abarca los tableros en los que el alumno ha creado o participado, así como los abonos privados pertinentes; FavoriteBoards es la vista método abreviado/favorito. Tampoco es una exportación de cuenta sin restricciones.
- MyBoards y FavoriteBoards seleccionan los tableros activos. La combinación de cualquiera de las categorías con filter.state=DELETED produce un resultado vacío.
- Si no existen todos los ID de filtro de aptitudes del tablero, el filtro puede resultar ineficaz y devolver tableros sin filtrar. Verifica tus ID de aptitud antes de usarlos como filtro de contenido o audiencia.

<a id="endpoint-8"></a>

### Extremo 8

**GET /boards/{id}**

Lea el tablero seleccionado y su vinculación de creador y aptitud relacionada.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Utilice un ID de tablero devuelto, no un ID de publicación ni un ID de método abreviado favorito. Utilice el contexto del alumno para ver este tablero.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de tablero de `GET /boards` o una respuesta de creación de tablero `data.id`. |
| incluir | Consulta | No | Cadena | Comience por createdBy o skills; a continuación, utilice una relación anidada compatible. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK con un recurso de la junta. Forma abreviada:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "richTextdescription": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | Publicado. Comience por createdBy o skills; combine rutas del mismo nivel en estas lecturas y amplíe skills.levels donde se devuelven los niveles de aptitud relacionados. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 401 | Acceso no autorizado | El tablero no está disponible para esta persona que llama o la búsqueda de tablero visible no coincide. | [Pasos ordenados](#error-board-missing) |
| 400 | El objeto no existe | No se pudo devolver un resultado del tablero solicitado o un objeto relacionado. | [Pasos ordenados](#error-object) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Ruta de inclusión no válida. | [Pasos ordenados](#error-include) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Lea `data.id` como el Id. de la placa. Use `relationships.createdBy.data` para la vinculación de creador y `relationships.skills.data[]` para la vinculación de definición de aptitud. Se incluyen todos los objetos relacionados cuando se solicitan y están disponibles.

**Notas de uso**

- No considere la publicación con permiso como una concesión de OAuth ni como permiso para editar el contenido de otra persona.
- El acceso al tablero privado no se crea al dar preferencia al tablero.

<a id="endpoint-9"></a>

### Extremo 9

**POST /boards**

Cree un tablero con un nombre, visibilidad de la audiencia y asociación de habilidades.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Administrador: habilite Aprendizaje social, confirme el permiso de creación de tableros para el autor de la llamada y confirme las aptitudes activas. Desarrollador: reemplace el id. de aptitud 5107 por un id. de definición de aptitud numérico activo de `GET /skills`. Utilice una cuenta de prueba y no proporcione un ID de creación.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| carrocería | Cuerpo | Sí | objeto de datos JSON | type=board; vínculo de nombre, visibilidad y aptitudes no vacío requerido. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards
```

**Cuerpo de solicitud**

Reemplace los valores de ejemplo por valores de cuenta de prueba. Pegue este JSON como el cuerpo de la solicitud independiente:

```json
{
  "data": {
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE"
    },
    "relationships": {
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

| Campo de cuerpo | Requisito |
| --- | --- |
| `data.type` | tablero. |
| `data.id` | Omitir al crear. |
| `data.attributes.name` | Obligatorio; no vacío después del recorte. |
| `data.attributes.visibility` | Obligatorio: PÚBLICO, PRIVADO o RESTRINGIDO. |
| `data.relationships.skills.data[]` | Vinculación de aptitudes necesaria no vacía; Id. de `GET /skills`, con tipo=aptitud. |
| `data.attributes.description` / richTextDescription | Descripción opcional. La descripción de texto enriquecido no vacía tiene prioridad; conservar el id en minúscula en su nombre publicado. |
| `data.attributes.state` | El ejemplo envía deliberadamente ACTIVE. No enviar DELETED o RETIRED. |
| campos createdBy / owner | El llamador se utiliza para la creación. No utilice estos campos para crear un tablero como otro usuario. |

**Respuesta**

200 OK con el tablero creado. Forma abreviada de éxito:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "richTextdescription": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Falta el campo / Valor de campo incorrecto / Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Corrija el nombre, la visibilidad, el ID del cuerpo y los campos escritos. | [Pasos ordenados](#error-board-body) |
| 400 | Tipo de campo incorrecto | Utilice los tipos de campo publicados y los tipos de relación. | [Pasos ordenados](#error-body) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | ID de creación o ID de aptitud que faltan, están mal formados o no están disponibles. | [Pasos ordenados](#error-board-create) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |
| 400 | Formato no válido proporcionado para atributos/cuerpo; compruebe su carga útil de entrada | JSON mal formado o cuerpo de solicitud ilegible. | [Pasos ordenados](#error-json-format) |

**Confirmar el resultado**

Read devolvió `data.id` y después `GET /boards/{id}`. Compruebe el nombre, la visibilidad, el estado y `relationships.skills`. Si el POST ha fallado o ha agotado el tiempo de espera, compruebe los tableros creados por llamadas recientes antes de volver a intentarlo.

**Notas de uso**

- Se necesita un nombre, visibilidad y una asociación de aptitudes válida; el texto de la referencia de sólo nombre está incompleto.
- Una solicitud errónea puede abandonar un tablero sin la asociación de aptitudes prevista. Compruebe los resultados existentes y utilice un PATCH autorizado cuando corresponda en lugar de repetir el POST a ciegas.
- No utilice ID de ejemplo compuestos de nivel de aptitud en esta vinculación de definición de aptitud.

<a id="endpoint-10"></a>

### Extremo 10

**PATCH /boards/{id}**

Actualice los detalles admitidos y, cuando se proporcione, sustituya la lista de asociaciones de aptitudes del tablero.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Lea primero el tablero actual. Use su `data.id` tanto en la ruta de acceso como en el cuerpo; conservar un nombre no vacío y la visibilidad prevista. Recuperar todos los identificadores de aptitud de reemplazo de `GET /skills`.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de tablero de `GET /boards` o una respuesta de creación de tablero `data.id`. |
| carrocería | Cuerpo | Sí | objeto de datos JSON | type=board; coincidente `data.id`; el nombre y la visibilidad son necesarios para este PATCH. |

**Solicitud**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**Cuerpo de solicitud**

Reemplace los valores de ejemplo por valores de cuenta de prueba. Pegue este JSON como el cuerpo de la solicitud independiente:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice Updated",
      "visibility": "PUBLIC",
      "description": "Discuss API integration examples and questions."
    },
    "relationships": {
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          },
          {
            "id": "5108",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

| Campo de cuerpo | Requisito |
| --- | --- |
| `data.id` | Obligatorio y debe ser igual a la ID de la placa en la ruta. |
| `data.type` | tablero. |
| `data.attributes.name` | Nombre no vacío requerido; este PATCH no es una edición sin nombre. |
| `data.attributes.visibility` | PÚBLICO, PRIVADO o RESTRINGIDO obligatorio. |
| `data.relationships.skills.data[]` | Lista de sustitución opcional no vacía de identificadores de definición de aptitud válidos. Omitir la relación para no modificar las asociaciones de aptitudes. |
| descripción / richTextdescription | Opcional; la descripción de texto enriquecido no vacía tiene prioridad. |
| state | No escriba DELETED o RETIRED. Usar DELETE para eliminación. |

**Respuesta**

200 OK con el tablero resultante. Forma abreviada:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice Updated",
      "description": "Discuss API integration examples and questions.",
      "richTextdescription": "Discuss API integration examples and questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          },
          {
            "id": "5108",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Falta el campo / Valor de campo incorrecto / Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Corrija el nombre, la visibilidad, el ID del cuerpo y los campos escritos. | [Pasos ordenados](#error-board-body) |
| 400 | Tipo de campo incorrecto | Utilice los tipos de campo publicados y los tipos de relación. | [Pasos ordenados](#error-body) |
| 400 | El objeto no existe | El ID de aptitud numérica está ausente, inactivo o no disponible. | [Pasos ordenados](#error-object) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | El tablero no es un tablero activo para esta edición. | [Pasos ordenados](#error-board-missing) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |
| 400 | Formato no válido proporcionado para atributos/cuerpo; compruebe su carga útil de entrada | JSON mal formado o cuerpo de solicitud ilegible. | [Pasos ordenados](#error-json-format) |

**Confirmar el resultado**

`GET /boards/72101` y compare los atributos y la vinculación de aptitudes previstos por tipo e id. Volver a leer cada cambio solicitado; una respuesta 200 por sí sola no es prueba de que todos los campos suministrados hayan cambiado.

**Notas de uso**

- Si se proporciona una vinculación de aptitud válida, se reemplaza el conjunto de asociaciones en lugar de simplemente añadir una aptitud. Se rechaza una matriz de datos de aptitudes vacía; La omisión conserva el conjunto actual.
- Los ID de aptitud no numéricos pueden omitir las actualizaciones de asociación de forma silenciosa. Valide todos los ID de aptitud y verifique las asociaciones devueltas.
- Los contadores legibles, las fechas, isFavorite y la publicaciónAllowed no se editan mediante este PATCH.

<a id="endpoint-11"></a>

### Extremo 11

**DELETE /boards/{id}**

Elimine el tablero seleccionado mediante la operación de eliminación admitida.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Lea y confirme el tablero de destino y la acción destructiva prevista en una cuenta de prueba. Conserve el ID y el nombre del tablero devueltos antes de eliminarlos.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de tablero de `GET /boards` o una respuesta de creación de tablero `data.id`. |

**Solicitud**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

204 Sin contenido, sin cuerpo JSON del tablero.

```http
HTTP/1.1 204 No Content
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | El objeto no existe | El ID del tablero no está presente en la cuenta actual. | [Pasos ordenados](#error-object) |
| 400 | Error de eliminación. Compruebe las entradas. | Tablero no encontrado :: `<boardId>`, incluido un tablero ya eliminado. | [Pasos ordenados](#error-delete) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Utilice un detalle de tablero autorizado por separado o una lista de tableros leída para reconciliar su estado. Si se devuelve un tablero eliminado donde está visible, inspeccione `attributes.state`. No utilice un código 400 o 401 no relacionado como prueba de la eliminación correcta.

**Notas de uso**

- No espere el modelo de respuesta de placa que se muestra en la respuesta genérica 200 de la referencia de API.
- Eliminar un favorito es una acción diferente y no elimina un tablero.

<a id="endpoint-12"></a>

### Extremo 12

**POST /boards/{id}/favorito**

Agregue el tablero seleccionado a los métodos abreviados favoritos del llamador.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Obtener un id. de placa activo de `GET /boards` y usarlo en la ruta de acceso. Una GET de confirmación necesita `learner:read`.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de tablero de `GET /boards` o una respuesta de creación de tablero `data.id`. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/favorite
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

201 Creado sin cuerpo de respuesta.

```http
HTTP/1.1 201 Created
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | No se encuentra el tablero:`<boardId>`; elija una placa activa. | [Pasos ordenados](#error-board-missing) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Lea `GET /boards?filter.boardType=FavoriteBoards` o `GET /boards/{id}` con `learner:read` y compruebe la vista favorita de `attributes.isFavorite`.

**Notas de uso**

- Esto crea un favorito/método abreviado, no un acceso de tablero privado o un cuerpo de suscripción posterior.
- Esta acción no devuelve ningún ID de método abreviado y no se necesita ninguno para la ruta de eliminación.

<a id="endpoint-13"></a>

### Extremo 13

**DELETE /boards/{id}/favorito**

Quite el tablero seleccionado de los métodos abreviados favoritos del llamador.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Use el id. de tablero devuelto por `GET /boards` o su vista de FavoriteBoards. No cree ni pase un identificador de método abreviado.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de tablero de `GET /boards` o `GET /boards?filter.boardType=FavoriteBoards`; no es un identificador de método abreviado. |

**Solicitud**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/boards/72101/favorite
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

201 Creado sin cuerpo de respuesta. Esta operación utiliza realmente 201 para una eliminación correcta.

```http
HTTP/1.1 201 Created
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | No se encuentra el tablero:`<boardId>`; la acción comprueba un tablero activo. | [Pasos ordenados](#error-board-missing) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Lea los detalles de la vista o tablero FavoriteBoards con `learner:read` y compruebe el estado favorito resultante.

**Notas de uso**

- La descripción del parámetro en la referencia de API menciona un ID de método abreviado; esta ruta consume el ID del tablero.
- No normalice este éxito a 204 o espere un recurso devuelto.

<a id="endpoint-14"></a>

### Extremo 14

**GET /boards/{id}/moderators**

Mostrar los usuarios registrados como moderadores para el tablero seleccionado.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Usar un id. de tablero de `GET /boards`. Compruebe el tablero por separado cuando un resultado de moderador vacío necesite interpretación.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de tablero de `GET /boards` o una respuesta de creación de tablero `data.id`. |
| incluir | Consulta | No | Cadena | Relaciones de usuario como administrador de cuentas o de permisos. |
| page[offset] | Consulta | No | Entero; predeterminado 0 | Número de registros que se van a omitir. Utilice un valor no negativo. |
| page[limit] | Consulta | No | Entero; predeterminado 10 | Máximo normal 10, con o sin inclusión. Usa un tamaño de página positivo. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101/moderators?page[offset]=0&page[limit]=10
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 Acepta con una lista de usuarios, no con recursos del tablero. Forma abreviada:

```json
{
  "data": [
    {
      "id": "48215",
      "type": "user",
      "attributes": {
        "name": "Morgan Rivera",
        "avatarUrl": "https://example.com/avatars/48215.png"
      }
    }
  ]
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | Desplazamiento; valor predeterminado 0/10; normal cap 10. |
| Ordenación | No aplicable. |
| El alumno incluye | Publicado en esta lista de usuarios leído. Utilizar relaciones de cuenta o administrador y relaciones de usuario anidadas permitidas. Esto no es include=board. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Límite de páginas excedido | El máximo normal de páginas es 10. | [Pasos ordenados](#error-page) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Corregir valores de página negativos y valores de consulta no válidos. | [Pasos ordenados](#error-format) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Lea a cada usuario `data.id`. Esta lista es la lista de moderadores; utilice la lista de usuarios por separado para la suscripción USER y la vinculación createdBy para el creador.

**Notas de uso**

- Se puede producir una lista 200 vacía para un ID de tablero sin filas coincidentes, incluida una tablero que no existe. No valida la existencia del tablero.
- No se ha publicado ningún parámetro de ordenación en esta operación de lista.
- Un valor `include` no válido no devuelve un error en esta operación. La llamada devuelve 200 con una matriz `data` vacía, la misma respuesta que una lista sin usuarios coincidentes. Si una solicitud que usa `include` devuelve una lista vacía, repítala sin `include` antes de concluir que la lista está vacía.

<a id="endpoint-15"></a>

### Extremo 15

**POST /boards/{id}/moderators**

Enviar identificadores de usuario individuales para una adición de moderador al tablero seleccionado.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Usar un tablero que el llamador puede administrar. Obtener el id. de tablero de `GET /boards` y los id. de moderador propuestos de `GET /users`. Confirme las personas y el tablero deseados en Aprendizaje social antes de que se escriba una cuenta de prueba.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de tablero de `GET /boards` o una respuesta de creación de tablero `data.id`. |
| carrocería | Cuerpo | Sí | matriz de datos JSON | Cada identificador utiliza type=user y una cadena user ID. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/moderators
```

**Cuerpo de solicitud**

Reemplace los valores de ejemplo por valores de cuenta de prueba. Pegue este JSON como el cuerpo de la solicitud independiente:

```json
{
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

| Campo de cuerpo | Requisito |
| --- | --- |
| datos | Conjunto de identificadores de usuario individuales, no un objeto de tablero. |
| `data[].type` | usuario. |
| `data[].id` | Identificador de usuario de cadena requerido de `GET /users` o `GET /users/{id}`. |

**Respuesta**

Contenido sin cuerpo de respuesta.

```http
HTTP/1.1 204 No Content
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Falta el objeto de datos / Tipo de campo incorrecto / Falta el tipo o el identificador. Compruebe sus datos. | Cuerpo de matriz de identificadores incorrecto. | [Pasos ordenados](#error-members) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |
| 400 | Formato no válido proporcionado para atributos/cuerpo; compruebe su carga útil de entrada | JSON mal formado o cuerpo de solicitud ilegible. | [Pasos ordenados](#error-json-format) |

**Confirmar el resultado**

Con `learner:read`, `GET /boards/72101/moderators` y busca los ID de usuario enviados en la lista de moderadores, siguiendo las páginas de desplazamiento según sea necesario.

**Notas de uso**

- La referencia de API muestra un esquema corporal con forma de tablero y una respuesta genérica 200; esta operación utiliza una matriz de identificador de usuario y devuelve 204.
- Una matriz de datos vacía no es operativa y no prueba que la placa se haya validado. Utilice la lista de moderadores reales para la confirmación.

<a id="endpoint-16"></a>

### Extremo 16

**GET /boards/{id}/users**

Enumere los usuarios registrados en la función de abono USUARIO del tablero.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Use el id. de placa de `GET /boards`. Para un flujo de trabajo de tablero privado, lea y confirme el tablero deseado por separado.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de tablero de `GET /boards` o una respuesta de creación de tablero `data.id`. |
| incluir | Consulta | No | Cadena | Relaciones de usuario como administrador de cuentas o de permisos. |
| page[offset] | Consulta | No | Entero; predeterminado 0 | Número de registros que se van a omitir. Utilice un valor no negativo. |
| page[limit] | Consulta | No | Entero; predeterminado 10 | Máximo normal 10, con o sin inclusión. Usa un tamaño de página positivo. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK con una lista de usuarios. Forma abreviada:

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | Desplazamiento; valor predeterminado 0/10; normal cap 10. |
| Ordenación | No aplicable. |
| El alumno incluye | Publicado en esta lista de usuarios leído. Utilizar relaciones de cuenta o administrador y relaciones de usuario anidadas permitidas. Esto no es include=board. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Límite de páginas excedido | El máximo normal de páginas es 10. | [Pasos ordenados](#error-page) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Corregir valores de página negativos y valores de consulta no válidos. | [Pasos ordenados](#error-format) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Leer `data[].id` como identificadores de usuario. Marque `GET /boards/{id}/moderators` por separado al confirmar a alguien que ya sea un moderador; las dos listas no son listas de participantes intercambiables. La ausencia de la lista de USUARIOS por sí sola no establece que la persona no tenga ninguna función en el tablero. Utilice las páginas correspondientes de ambas listas y confirme el tablero por separado.

**Notas de uso**

- Esta operación no publica la ordenación.
- Un valor `include` no válido no devuelve un error en esta operación. La llamada devuelve 200 con una matriz `data` vacía, la misma respuesta que una lista sin usuarios coincidentes. Si una solicitud que usa `include` devuelve una lista vacía, repítala sin `include` antes de concluir que la lista está vacía.
- Un resultado 200 vacío no es prueba de que el tablero exista, esté accesible o no tenga otras funciones de participante.

<a id="endpoint-17"></a>

### Extremo 17

**POST /boards/{id}/users**

Enviar usuarios individuales para su suscripción a un tablero privado.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Leer un tablero PRIVADO que la persona que llama puede administrar. Reemplace 72102 por su id. y 48214 por un id. de usuario de cuenta de `GET /users`. Utilice una cuenta de prueba y confirme el público de destino. Antes de añadir un usuario, compruebe las listas USUARIO y MODERADOR existentes para ese tablero y registre cualquier función existente; la solicitud no es una operación de conversión de funciones garantizada.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de tablero de `GET /boards` o una respuesta de creación de tablero `data.id`. |
| carrocería | Cuerpo | Sí | matriz de datos JSON | Identificadores de usuario individuales, cada uno con type=user y un identificador de cadena. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72102/users
```

**Cuerpo de solicitud**

Reemplace los valores de ejemplo por valores de cuenta de prueba. Pegue este JSON como el cuerpo de la solicitud independiente:

```json
{
  "data": [
    {
      "type": "user",
      "id": "48214"
    }
  ]
}
```

| Campo de cuerpo | Requisito |
| --- | --- |
| datos | Conjunto de identificadores de usuario. |
| `data[].type` | usuario, no userGroup ni board. |
| `data[].id` | Id. de usuario requerido de `GET /users` o `GET /users/{id}`. |

**Respuesta**

Contenido sin cuerpo de respuesta.

```http
HTTP/1.1 204 No Content
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Falta el objeto de datos / Tipo de campo incorrecto / Falta el tipo o el identificador. Compruebe sus datos. | Cuerpo de identificador incorrecto. | [Pasos ordenados](#error-members) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | La visibilidad del tablero público o restringido impide esta ruta de adición de usuarios. | [Pasos ordenados](#error-member-visibility) |
| 400 | El objeto no existe | No se encontró la placa seleccionada para esta operación. | [Pasos ordenados](#error-board-missing) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |
| 400 | Formato no válido proporcionado para atributos/cuerpo; compruebe su carga útil de entrada | JSON mal formado o cuerpo de solicitud ilegible. | [Pasos ordenados](#error-json-format) |

**Confirmar el resultado**

1. Con `learner:read`, lee `GET /boards/72102/users` y compara los ID de usuario enviados con `data[].id` en las páginas relevantes. Esta lista contiene filas de membrecía USER.
2. Si falta un ID o la persona ya puede ser un moderador, lea también `GET /boards/72102/moderators` y busque el mismo ID de usuario. Un moderador existente solo puede aparecer en esta lista incluso después de que la solicitud de ruta de acceso del usuario devuelva HTTP 204.
3. Registre si la persona está confirmada como miembro USUARIO o MODERADOR. HTTP 204 no es la prueba de que se haya creado una nueva fila USER o de que un moderador existente se haya convertido en un miembro normal.
4. Confirme el tablero privado seleccionado y las personas a las que va destinado con el propietario o moderador del tablero autorizado en la interfaz de usuario. No devuelva a un moderador ni cambie la visibilidad del tablero simplemente para que aparezca un ID en la lista USUARIO.

**Notas de uso**

- El cuerpo es una matriz de identificador de usuario, a pesar del esquema de referencia en forma de placa.
- Este no es el flujo de trabajo de interfaz de usuario de uso compartido de grupo de usuarios del tablero privado y no acepta identificadores de grupo de usuarios.
- Una matriz de datos vacía es una validación 204 no-op antes de la placa; no lo utilice como prueba de acceso o existencia.

<a id="endpoint-18"></a>

### Extremo 18

**POST /boards/{id}/reportAbuse**

Informar del tablero seleccionado para el flujo de trabajo de moderación compatible.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Use un id. de tablero activo de `GET /boards` y compruebe que es el tablero sobre el que el alumno pretende informar. No envíe una publicación, un comentario ni un ID de respuesta.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de tablero de `GET /boards` o una respuesta de creación de tablero `data.id`. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/reportAbuse
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

201 Creado sin cuerpo de respuesta.

```http
HTTP/1.1 201 Created
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | No se encuentra el tablero:`<boardId>`; el tablero debe estar activo para esta acción. | [Pasos ordenados](#error-board-missing) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Compruebe el resultado de 201 para la acción de tablero prevista. Esta operación no devuelve un identificador de informe ni proporciona un punto final de lectura de estado de informe en estos cinco grupos.

**Notas de uso**

- No se publica ningún cuerpo de motivo JSON para los informes del tablero. Los informes de publicación de contenido/comentario/respuesta utilizan diferentes operaciones del cuerpo de JSON.
- No agregue un cuerpo de informe indocumentado ni prometa la finalización de la moderación solo a partir de esta respuesta.

<a id="endpoint-19"></a>

### Extremo 19

**POST /boards/{id}/views**

Registrar una acción de visualización para el tablero seleccionado.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Utilice el ID del tablero devuelto y el contexto del alumno que tiene permiso para verlo. Se necesita `learner:read` para leer un detalle de confirmación.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de tablero de `GET /boards` o una respuesta de creación de tablero `data.id`. |
| incluir | Consulta | No | Cadena | Publicada pero ignorada por esta operación de respuesta sin cuerpo. Omítelo. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/views
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK sin cuerpo de respuesta.

```http
HTTP/1.1 200 OK
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | La referencia publica include, pero esta operación lo omite y no devuelve ningún cuerpo de recurso relacionado. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 401 | Acceso no autorizado | El tablero no está visible para el autor de la llamada para esta acción. | [Pasos ordenados](#error-board-missing) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Lea `GET /boards/72101` con `learner:read` e inspeccione `attributes.viewsCount` donde se devolvió. Otra actividad también puede cambiar contadores; el contador no es un identificador de escritura de transacciones.

**Notas de uso**

- Un valor de 200 sin cuerpo es un éxito, no un error de análisis de JSON.
- No utilice llamadas repetidas como estrategia de reintento de escritura incierta o suponga que una placa devuelta se expandirá con include.

<a id="endpoint-20"></a>

### Extremo 20

**GET /social/board/{boardId}/user/search**

Buscar resultados de usuario en un contexto de tablero, incluida la coincidencia de nombre/fragmento de correo electrónico.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Use un id. de tablero de `GET /boards` y un término de búsqueda para los usuarios de la cuenta prevista. Para obtener una expansión admitida, solicite una ruta de modelo cada vez.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| boardId | Trazado | Sí | Cadena | Id. de tablero de `GET /boards` o una respuesta de creación de tablero. |
| consulta | Consulta | Sí | Cadena | Término de búsqueda. Esta tabla de parámetros no especifica una longitud mínima de caracteres. |
| incluir | Consulta | No | Cadena | Una ruta como model o model.manager; no más de siete segmentos separados por puntos. |
| page[limit] | Consulta | No | Entero; predeterminado 10 | Máximo normal 10, con o sin inclusión. |
| page[cursor] | Consulta | No | Cadena | Utilice la continuación devuelta en links.next, sin cambios dentro de la misma secuencia de solicitud. |
| filter.snippetTypes | Consulta | No | Cadena; nombre predeterminado,correo electrónico | Campos utilizados para los fragmentos de búsqueda. Utilice el valor predeterminado publicado a menos que el flujo de trabajo de la cuenta necesite otra solicitud admitida. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK con los recursos searchResult. Forma abreviada:

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "snippets": [
          {
            "snippet": "<span>Casey</span> Chen",
            "snippetType": "name"
          }
        ]
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | Cursor; límite predeterminado/límite máximo 10. Siga links.next y no cree un cursor a partir de un ID de usuario. |
| Ordenación | No se ha publicado ningún parámetro de ordenación en esta operación. |
| El alumno incluye | Publicado. Utilice una ruta como modelo y, a continuación, una solicitud independiente para model.manager donde se permita. Las expansiones combinadas por comas no se tratan aquí como una consulta general de varias rutas. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Límite de páginas excedido | Utilice un límite de páginas no superior a 10. | [Pasos ordenados](#error-page) |
| 400 | La ruta del modelo no existe / La ruta del modelo es demasiado larga | Se incluyen trazados incorrectos o más de siete segmentos de trazado. | [Pasos ordenados](#error-include) |
| 400 | Falta parámetro | Falta la consulta necesaria. | [Pasos ordenados](#error-format) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Leer `data[].relationships.model.data.type` e id. Para esta búsqueda de usuario de tablero, resuelva la vinculación de usuario en lugar de tratar el ID de resultado de búsqueda como un formato de ID de usuario universal. Con include=model, match type=user y el ID vinculado en included.

**Notas de uso**

- El modelo searchResult compartido tiene una relación de modelo polimórfico; la expansión de esta operación está dirigida a usuarios, no a un curso o catálogo arbitrario de otra familia de búsqueda.
- Los fragmentos pueden contener marcas de resaltado. Renderiza solo el contenido de visualización seguro deseado.
- Esta lectura no crea una mención de usuario ni garantiza una notificación.

<a id="post"></a>

## API de correos

Crea y lee contenido del tablero, actualiza publicaciones activas propias, envía selecciones de encuesta y usa las acciones de voto e informes por separado. Un ID de publicación no es su ID de tablero y sus contadores legibles no son campos de progreso grabables.

<a id="endpoint-21"></a>

### Extremo 21

**GET /boards/{id}/posts**

Enumere las publicaciones en el tablero seleccionado, con el estado explícito y la fecha de ordenación donde sea necesario.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Obtener el id. de placa de `GET /boards` o `GET /boards/{id}`. Utilice el contexto del alumno con permiso para leer ese tablero.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de placa primaria de `GET /boards`; no es un identificador de publicación. |
| incluir | Consulta | No | Cadena | Rutas de publicación relacionadas como parent y createdBy. |
| page[offset] | Consulta | No | Entero; predeterminado 0 | Número de registros que se van a omitir. Utilice un valor no negativo. |
| page[limit] | Consulta | No | Entero; predeterminado 10 | Máximo normal 10, con o sin inclusión. Usa un tamaño de página positivo. |
| sort | Consulta | No | Cadena | Permitido: dateCreated, dateUpdated, -dateCreated, -dateUpdated. Enviar un valor explícito; consulte la nota de pedido predeterminado. |
| ids | Consulta | No | ID de publicación separados por comas; máx. 10 | Publique ID de la lista de publicaciones de este tablero o una respuesta detallada de la publicación; la restricción padre permanece. |
| filter.state | Consulta | No | Cadena | Valores de filtro permitidos: ACTIVO, ELIMINADO. Establezca ACTIVE de forma explícita para la vista de publicación activa. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts?page[offset]=0&page[limit]=10&sort=-dateCreated&filter.state=ACTIVE
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK con recursos de correos. Forma abreviada:

```json
{
  "data": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "richText": "Which checks help before posting to a private board?",
        "postingType": "QUESTION",
        "state": "ACTIVE",
        "dateCreated": "2026-10-20T10:00:00.000Z",
        "dateUpdated": "2026-10-21T10:00:00.000Z",
        "commentCount": 2,
        "upVote": 3,
        "downVote": 0,
        "viewsCount": 9,
        "isAnswered": false,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | Desplazamiento; valor predeterminado 0/10, extremo normal 10. Como máximo 10 entradas de consulta de identificadores. |
| Ordenación | Envíe una de las cuatro ordenaciones de fechas admitidas de forma explícita. dateUpdated hace referencia a la última información de actividad/actualización. |
| El alumno incluye | Publicado. Comenzar con parent o createdBy; amplía parent.createdBy o parent.skills para el contexto del tablero. userMentions se devuelve como vínculo de usuario y puede tener usuarios asociados incluidos. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Límite de páginas excedido | El máximo normal de páginas es 10. | [Pasos ordenados](#error-page) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Corregir valores de página negativos y valores de consulta no válidos. | [Pasos ordenados](#error-format) |
| 401 | Acceso no autorizado | La tarjeta primaria no está disponible para el llamador. | [Pasos ordenados](#error-post-access) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Más de 10 entradas de identificador de consulta. | [Pasos ordenados](#error-ids) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Ruta de inclusión no válida. | [Pasos ordenados](#error-include) |
| 400 | Tipo de campo incorrecto | Estado no admitido o valor de consulta de ordenación. | [Pasos ordenados](#error-query-values) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Leer `data[].id` como ID de publicación. Utilice el `relationships.parent.data` de cada publicación para conservar el contexto del tablero; no reconstruya el ID del tablero a partir del ID de publicación.

**Notas de uso**

- Cuando se omite la ordenación, la selección de página utiliza el orden de la última actualización de la actividad, mientras que la página devuelta se organiza por la fecha de creación. Utilice una ordenación explícita como -dateCreated para evitar confiar en ese valor predeterminado mixto.
- Utilice filter.state=ACTIVE para la fuente activa prevista. El filtrado de estados que faltan no es una promesa de una colección de solo activo.
- Una publicación de otro tablero no se puede leer aquí simplemente porque aparece en un lote de ID.

<a id="endpoint-22"></a>

### Extremo 22

**POST /boards/{id}/posts**

Cree una publicación en un tablero como contenido ordinario, pregunta o encuesta.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Leer un tablero que el llamador puede usar y reemplazar 72101 con su ID devuelto. Compruebe la habilitación del aprendizaje social, la visibilidad del tablero, el permiso de publicación y el flujo de trabajo de revisión previsto en la cuenta de prueba.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de placa primaria de `GET /boards` o `GET /boards/{id}`. |
| carrocería | Cuerpo | Sí | objeto de datos JSON | type=post; texto deseado o texto enriquecido, y el tipo/estado de envío admitido. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts
```

**Cuerpo de solicitud**

Reemplace los valores de ejemplo por valores de cuenta de prueba. Pegue este JSON como el cuerpo de la solicitud independiente:

```json
{
  "data": {
    "type": "post",
    "attributes": {
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "text": "Which checks help before posting to a private board?"
    }
  }
}
```

| Campo de cuerpo | Requisito |
| --- | --- |
| `data.type` | publicación. |
| `data.id` | Omitir al crear. |
| `data.attributes.text` / texto enriquecido | Envía el contenido deseado. El texto enriquecido no vacío tiene prioridad sobre el texto. |
| `data.attributes.postingType` | PREDETERMINADO, PREGUNTA O ENCUESTA. El ejemplo elige deliberadamente PREGUNTA. |
| `data.attributes.state` | Utilice ACTIVE si se suministra. DRAFT, RETIRED y DELETED no se aceptan como valores de escritura aquí. |
| `data.attributes.otherData` | Requerido para POLL; una cadena JSON que contenga opciones, no una matriz de atributos. |
| parent / createdBy | El identificador URI selecciona el tablero y el llamador proporciona el contexto de creación. No utilice estos campos para publicar como otro alumno o en otro alumno principal. |
| userMentions, contadores, fechas, myPoll, pollStats, myVoteStatus, isCurated | No utilice campos legibles como ediciones. Esta escritura no reenvía la vinculación userMentions. |

**Respuesta**

200 OK con el post resultante. Forma abreviada:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "richText": "Which checks help before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 401 | Acceso no autorizado | El autor de la llamada no puede usar el tablero seleccionado. | [Pasos ordenados](#error-post-access) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Se proporcionó un ID de creación. | [Pasos ordenados](#error-content-id) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Estado proporcionado o postType no válidos. | [Pasos ordenados](#error-post-state) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | ENCUESTA sin otros datos. | [Pasos ordenados](#error-poll-body) |
| 400 | Tipo de campo incorrecto | Campo de cuerpo o tipo de relación incorrecto. | [Pasos ordenados](#error-body) |
| 403 | BAD_WORD_FOUND | Palabra no aceptable proporcionada en la solicitud. | [Pasos ordenados](#error-profanity) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |
| 400 | Formato no válido proporcionado para atributos/cuerpo; compruebe su carga útil de entrada | JSON mal formado o cuerpo de solicitud ilegible. | [Pasos ordenados](#error-json-format) |

**Confirmar el resultado**

Read devolvió `data.id` y después `GET /posts/{id}`. Compruebe el texto, el tipo de registro, el estado, la vinculación principal y cualquier recurso adjunto devuelto. Una solicitud de ACTIVE no reemplaza la configuración de la cuenta y el contenido del tablero.

**Notas de uso**

- La creación devuelve 200 con una publicación, no un 201 vacío.
- Para texto normal, utilice postearType=DEFAULT con la misma forma de solicitud. Para una pregunta, use PREGUNTA. Para una encuesta, use el siguiente ejemplo por separado.
- No se comprometa a que al establecer la vinculación userMentions se creen etiquetas o notificaciones; esa vinculación no se envía como parte de este cuerpo de escritura.

#### Crear una encuesta con la misma operación

Use las mismas asignaciones de `learner:read` y `learner:write` y un Id. de tablero devuelto. Este órgano alternativo reemplaza al órgano de pregunta anterior. Los identificadores de opción mostrados son identificadores de ejemplo en las nuevas opciones de encuesta; después de la creación, lea la publicación devuelta y use sus ID de opción reales para votación por sondeo.

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts
```

```json
{
  "data": {
    "type": "post",
    "attributes": {
      "postingType": "POLL",
      "state": "ACTIVE",
      "text": "Which check should be completed first?",
      "otherData": "[{\"id\":1,\"text\":\"Check board visibility\",\"resourceId\":null},{\"id\":2,\"text\":\"Check caller access\",\"resourceId\":null},{\"id\":3,\"text\":\"Check the returned parent ID\",\"resourceId\":null}]"
    }
  }
}
```

En el ejemplo, se deja resourceId nulo y no se adjunta un recurso a una opción. No proporcione myPoll para crear un voto. Lea `GET /posts/{returnedPostId}` y confirme el valor de postType y el valor de otherData devuelto antes de votar.

<a id="endpoint-23"></a>

### Extremo 23

**GET /posts**

Leer una fuente de publicación mediante la categoría de tablero, el estado del tablero y los filtros de publicación seleccionados.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Utilice el contexto de cuenta o alumno deseado. Para una fuente en varios tableros visibles, seleccione filter.board.category=allBoards de forma explícita. Obtener un id. de creador excluido de `GET /users` o `GET /user`.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| incluir | Consulta | No | Cadena | Rutas de publicación relacionadas como parent y createdBy. |
| page[offset] | Consulta | No | Entero; predeterminado 0 | Número de registros que se van a omitir. Utilice un valor no negativo. |
| page[limit] | Consulta | No | Entero; predeterminado 10 | Máximo normal 10, con o sin inclusión. Usa un tamaño de página positivo. |
| sort | Consulta | No | Cadena; default -dateCreated | Permitido: dateCreated, dateUpdated, -dateCreated, -dateUpdated, relevancia, -relevancia. |
| filter.state | Consulta | No | Cadena | Valores de filtro permitidos: ACTIVO, ELIMINADO. Establezca ACTIVE de forma explícita para la vista de publicación activa. |
| filter.board.state | Consulta | No | Cadena; ACTIVE predeterminado | Permitido: ACTIVO, ELIMINADO. |
| filter.board.category | Consulta | No | Cadena | Permitido: allBoards, myBoards. Omisión selecciona la rama MyBoards. |
| excludePostBy | Consulta | No | Cadena de ID de usuario | Id. de creador de `GET /users` o `GET /user` cuyas publicaciones se deben excluir. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts?page[offset]=0&page[limit]=10&sort=-dateCreated&filter.board.state=ACTIVE&filter.board.category=allBoards&filter.state=ACTIVE
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK con una lista de correos. Forma abreviada:

```json
{
  "data": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "richText": "Which checks help before posting to a private board?",
        "postingType": "QUESTION",
        "state": "ACTIVE",
        "dateCreated": "2026-10-20T10:00:00.000Z",
        "dateUpdated": "2026-10-21T10:00:00.000Z",
        "commentCount": 2,
        "upVote": 3,
        "downVote": 0,
        "viewsCount": 9,
        "isAnswered": false,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | Desplazamiento; valor predeterminado 0/10; normal cap 10. No se ha publicado una consulta de id. en esta operación de suministro. |
| Ordenación | Ordenaciones de fecha admitidas más relevancia y -relevancia; fecha de creación predeterminada descendente. |
| El alumno incluye | Publicado. Comenzar con parent o createdBy; amplía parent.createdBy o parent.skills para el contexto del tablero. userMentions se devuelve como vínculo de usuario y puede tener usuarios asociados incluidos. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Límite de páginas excedido | El máximo normal de páginas es 10. | [Pasos ordenados](#error-page) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Corregir valores de página negativos y valores de consulta no válidos. | [Pasos ordenados](#error-format) |
| 400 | Tipo de campo incorrecto | Filtro o valor de ordenación no admitidos. | [Pasos ordenados](#error-query-values) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Ruta de inclusión no válida. | [Pasos ordenados](#error-include) |
| 400 | Error genérico. Compruebe sus datos. | ID de creador excluido y mal formado. | [Pasos ordenados](#error-format) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Lea `data[].id` y cada vinculación de placa primaria. Utilice los ID de publicación devueltos para obtener detalles, comentarios, votos e informes en el mismo contexto de cuenta.

**Notas de uso**

- Si se omite filter.board.category, no se solicitará la fuente allBoards. Utilice la categoría explícitamente.
- allBoards sigue respetando el contexto de la persona que llama o cuenta del pienso; no es una exportación anónima.
- dateUpdated puede reflejar actividad de publicación, no solo una edición de texto.

<a id="endpoint-24"></a>

### Extremo 24

**GET /posts/{id}**

Leer una publicación seleccionada, sus atributos de contenido e información relacionada del padre o creador.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Obtener el id. de publicación de `GET /boards/{id}/posts`, `GET /posts` o su respuesta de creación. Conserve su vinculación de placa principal real para acciones posteriores.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de publicación de `GET /boards/{id}/posts`, `GET /posts` o una respuesta de creación posterior `data.id`. |
| incluir | Consulta | No | Cadena | Comience con parent o createdBy y, a continuación, añada rutas anidadas compatibles. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK con un recurso de puesto. Forma abreviada:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "richText": "Which checks help before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | Publicado. Comenzar con parent o createdBy; amplía parent.createdBy o parent.skills para el contexto del tablero. userMentions se devuelve como vínculo de usuario y puede tener usuarios asociados incluidos. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | No se encontró la publicación para el recurso especificado. | [Pasos ordenados](#error-post-access) |
| 400 | El objeto no existe | El tablero principal de la publicación no está disponible. | [Pasos ordenados](#error-post-access) |
| 401 | Acceso no autorizado | El autor de la llamada no puede acceder al tablero. | [Pasos ordenados](#error-post-access) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Ruta de inclusión no válida. | [Pasos ordenados](#error-include) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Lea `attributes.text`/richText, posteoType, estado y vinculación primaria. Para una encuesta, lea la cadena JSON en `attributes.otherData` para obtener los identificadores de opción reales antes de usar pollvote.

**Notas de uso**

- Cuando sea accesible, esta ruta de acceso detallada puede leer publicaciones activas, de borrador o retiradas. No es la ruta de lista de mensajes eliminados.
- resource y myPoll se incrustan en atributos; no son vínculos `relationships.resource` o `relationships.myPoll`.
- Los usuarios mencionados pueden aparecer en incluido sin una consulta de inclusión explícita. Coincidencia por tipo e ID.

<a id="endpoint-25"></a>

### Extremo 25

**PATCH /posts/{id}**

Actualizar una publicación activa propiedad del alumno autenticado.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

GET la publicación actual y confirme que el autor de la llamada es el propietario del contenido. Use su `data.id` tanto en la ruta de acceso como en el cuerpo. Envíe el valor de texto completo deseado incluso al cambiar otro atributo admitido.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de publicación de `GET /boards/{id}/posts`, `GET /posts` o una respuesta de creación posterior `data.id`. |
| carrocería | Cuerpo | Sí | objeto de datos JSON | type=post con un id coincidente y el contenido deseado. |

**Solicitud**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**Cuerpo de solicitud**

Reemplace los valores de ejemplo por valores de cuenta de prueba. Pegue este JSON como el cuerpo de la solicitud independiente:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "state": "ACTIVE",
      "text": "Which checks should be completed before posting to a private board?"
    }
  }
}
```

| Campo de cuerpo | Requisito |
| --- | --- |
| `data.id` | Obligatorio, que coincida con el Id. de publicación de la ruta. |
| `data.type` | publicación. |
| `data.attributes.text` / texto enriquecido | Envía siempre el contenido deseado. El texto omitido se convierte en una cadena vacía; El texto enriquecido no vacío tiene prioridad. |
| posteoTipo / estado | Si se proporciona, utilice PREDETERMINADO, PREGUNTA o SONDEO y ACTIVO. POLL requiere otros datos. |
| isPinned | Cadena como &quot;true&quot; o &quot;false&quot;, no un booleano JSON. Para cambiar de pin se requiere un permiso especial; consulte las reglas del pin en las notas de uso que aparecen a continuación. |
| isAnswered | false puede borrar un marcador de respuesta. Al establecer true, no se selecciona un comentario como respuesta; utilice el PATCH de comentarios isCorrectAnswer. |
| myPoll | Se omite; utilice la operación votación por sondeo independiente. |
| userMentions, fechas, contadores, pollStats, myVoteStatus, isCurated | No ediciones normales a través de este PATCH. |

**Respuesta**

200 OK con el post resultante. Forma abreviada:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks should be completed before posting to a private board?",
      "richText": "Which checks should be completed before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 401 | Acceso no autorizado | El autor de la llamada no es el propietario del contenido o no puede acceder al tablero. | [Pasos ordenados](#error-auth) |
| 400 | Falta el campo / Valor de campo incorrecto | Falta el ID de cuerpo o el ID en la carga de la solicitud. | [Pasos ordenados](#error-content-id) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Mensaje inactivo/no disponible o estado/tipo de mensaje proporcionado no válido. | [Pasos ordenados](#error-post-state) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | ENCUESTA sin otros datos. | [Pasos ordenados](#error-poll-body) |
| 400 | Tipo de campo incorrecto | Tipo de campo incorrecto, incluido un valor booleano isPinned. | [Pasos ordenados](#error-body) |
| 403 | BAD_WORD_FOUND | Palabra no aceptable proporcionada en la solicitud. | [Pasos ordenados](#error-profanity) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |
| 400 | Formato no válido proporcionado para atributos/cuerpo; compruebe su carga útil de entrada | JSON mal formado o cuerpo de solicitud ilegible. | [Pasos ordenados](#error-json-format) |

**Confirmar el resultado**

`GET /posts/93101` y compare el texto deseado, el valor de postType, el estado, el marcador del pin, el marcador de respuesta y cualquier cambio de recurso solicitado. Comprueba los valores devueltos en lugar de suponer que todos los campos aceptados han cambiado.

**Notas de uso**

- Omitir texto no es una actualización de conservar texto. Lea y envíe el contenido deseado ante este PATCH.
- Un moderador del tablero o un administrador no reemplazan el requisito de poseedor para esta edición de contenido.
- **reglas de Pin.** Esta operación requiere que el autor de la llamada sea el propietario del mensaje. Para cambiar el pin (enviar un valor `isPinned` que difiera del valor almacenado), el autor de la llamada también debe ser un moderador del tablero o un administrador. Cuando el pin cambia, la solicitud cambia solo el pin: los demás atributos de la misma solicitud, incluido `text`, no se aplican y se conservan los valores almacenados. Cambie el pin en una solicitud independiente desde cualquier edición de contenido. Enviar el valor del pin sin modificar u omitir `isPinned` se trata como una edición de contenido normal. Al fijar una publicación, se liberan las demás posiciones fijadas del tablero.
- Una edición de contenido en una publicación de encuesta que ya tiene votos se rechaza con un error. Lea la respuesta `title` y `source.info`.
- No edite una selección de opción a través de myPoll; El voto de POST utiliza el ID de opción de encuesta real.

<a id="endpoint-26"></a>

### Extremo 26

**DELETE /posts/{id}**

Eliminar una publicación mediante la acción de eliminación admitida.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Lea la publicación de destino y conserve su ID, nombre/contenido e ID de tablero de `relationships.parent.data`. Confirme la acción destructiva permitida en una cuenta de prueba.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de publicación de `GET /boards/{id}/posts`, `GET /posts` o una respuesta de creación posterior `data.id`. |

**Solicitud**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

204 Sin contenido sin cuerpo JSON de la publicación.

```http
HTTP/1.1 204 No Content
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | El objeto no existe | El ID de publicación no existe en esta cuenta. | [Pasos ordenados](#error-object) |
| 400 | Error de eliminación. Compruebe las entradas. | publicación no encontrada :: `<postId>`, incluido un destino ya eliminado. | [Pasos ordenados](#error-delete) |
| 401 | Acceso no autorizado | La acción o el tablero principal seleccionado no está disponible para el llamador. | [Pasos ordenados](#error-post-access) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Reconciliar a través de la lista de mensajes de la junta principal retenida, por ejemplo `GET /boards/72101/posts?ids=93101&filter.state=DELETED` donde se permita. Inspect devolvió el estado si un registro eliminado está visible. Un detalle con error leído por separado no es prueba de eliminación.

**Notas de uso**

- La respuesta de éxito real es 204, no el modelo genérico de referencia de 200 puestos.
- Eliminar una publicación no es lo mismo que eliminar el voto del autor de la llamada o informar de la publicación.

<a id="endpoint-27"></a>

### Extremo 27

**POST /posts/{id}/pollvote**

Enviar la opción seleccionada por el autor de la llamada para una publicación de encuesta.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Con `learner:read`, GET la publicación de destino, compruebe el valor de postedType=POLL y lea sus opciones de `attributes.otherData`. Reemplace los ID de publicación y de opción por los valores devueltos realmente para esa encuesta.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de publicación de `GET /boards/{id}/posts`, `GET /posts` o una respuesta de creación posterior `data.id`. |
| optionId | Consulta | Sí | Cadena | Id. de una opción devuelta en la matriz de opciones `attributes.otherData` de esta encuesta. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93102/pollvote?optionId=2
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK sin cuerpo de respuesta.

```http
HTTP/1.1 200 OK
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | El objeto no existe | no se encuentra la opción seleccionada; vuelva a comprobar la publicación, el tipo de encuesta y la opción. | [Pasos ordenados](#error-poll-option) |
| 400 | Falta parámetro | Falta optionId obligatorio. | [Pasos ordenados](#error-format) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | El autor de la llamada ya ha votado esta encuesta. No se devolvió `source.info`. | [Pasos ordenados](#error-format) |
| 401 | Acceso no autorizado | La tarjeta primaria no está disponible para el llamador. | [Pasos ordenados](#error-post-access) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Con `learner:read`, `GET /posts/93102` e inspeccionar `attributes.myPoll.optionId` cuando se devuelva. La selección de opciones de sondeo y los votos ARRIBA/ABAJO son acciones diferentes.

**Notas de uso**

- No hay cuerpo. No envíe myPoll JSON ni use un ID de publicación como optionId.
- Utilice una opción de la encuesta devuelta, no una opción de ejemplo de una publicación diferente.
- Compruebe `attributes.myPoll.optionId` antes de enviar. Una persona que llama y ya ha votado en la encuesta recibe un 400 con el título genérico y ningún detalle, no un mensaje &quot;ya votado&quot;.
- La respuesta no devuelve un identificador de recurso de selección de sondeo.

<a id="endpoint-28"></a>

### Extremo 28

**POST /posts/{id}/reportAbuse**

Informar de la publicación seleccionada con un motivo explicativo.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

GET la publicación y confirma que el alumno tiene intención de informar de ese contenido específico. Utilice el ID de publicación devuelto y un motivo claro de la cuenta de prueba.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de publicación de `GET /boards/{id}/posts`, `GET /posts` o una respuesta de creación posterior `data.id`. |
| carrocería | Cuerpo | Sí | objeto de datos JSON | type=reportAbuse; proporcione el motivo en atributos. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/reportAbuse
```

**Cuerpo de solicitud**

Reemplace los valores de ejemplo por valores de cuenta de prueba. Pegue este JSON como el cuerpo de la solicitud independiente:

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The content is not relevant to this discussion."
    }
  }
}
```

| Campo de cuerpo | Requisito |
| --- | --- |
| `data.type` | reportAbuse. |
| `data.attributes.reason` | Una cadena explicativa para el informe deseado. |
| `data.id` | No invente un identificador de informe; la acción selecciona su destino del trazado. |

**Respuesta**

201 Creado sin cuerpo de respuesta. No se devuelve ningún recurso reportAbuse ni Id. de informe.

```http
HTTP/1.1 201 Created
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | La publicación o el tablero principal no están disponibles. | [Pasos ordenados](#error-post-access) |
| 401 | Acceso no autorizado | La tarjeta primaria no está disponible para el llamador. | [Pasos ordenados](#error-post-access) |
| 400 | Falta el objeto de datos / Tipo de campo incorrecto / Error genérico. Compruebe sus datos. | Cuerpo de informe mal formado. | [Pasos ordenados](#error-body) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |
| 400 | Formato no válido proporcionado para atributos/cuerpo; compruebe su carga útil de entrada | JSON mal formado o cuerpo de solicitud ilegible. | [Pasos ordenados](#error-json-format) |

**Confirmar el resultado**

Compruebe la respuesta 201 para el destino seleccionado. Los cinco grupos de API no proporcionan una GET de informe de estado para esta acción; utiliza el flujo de trabajo de moderación de Aprendizaje social adecuado para el seguimiento.

**Notas de uso**

- A diferencia de los informes del tablero, este informe de contenido acepta un cuerpo JSON independiente.
- La respuesta positiva es 201 sin el cuerpo de recursos del informe que se muestra en la declaración genérica 200 de la referencia.

<a id="endpoint-29"></a>

### Extremo 29

**POST /posts/{id}/vote**

Enviar una votación ARRIBA o ABAJO sobre la publicación activa seleccionada como alumno autenticado.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

GET la publicación y utilice el ID devuelto. Envíe la dirección de forma explícita en lugar de depender de una etiqueta de interfaz de usuario o de un marcador de estado devuelto.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de publicación de `GET /boards/{id}/posts`, `GET /posts` o una respuesta de creación posterior `data.id`. |
| acción | Consulta | No; enviar explícitamente | Cadena; UP predeterminada | Permitido: ARRIBA, ABAJO. Las marcas de referencia son necesarias, pero la omisión aplica UP. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/vote?action=UP
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 Aceptable sin cuerpo de respuesta, no como recurso de publicación.

```http
HTTP/1.1 200 OK
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Tipo de campo incorrecto | Un valor de acción no admitido. | [Pasos ordenados](#error-query-values) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | La publicación activa o el tablero principal no están disponibles. | [Pasos ordenados](#error-post-access) |
| 401 | Acceso no autorizado | El tablero principal no está disponible para este llamador. | [Pasos ordenados](#error-post-access) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

`GET /posts/93101` e inspeccionar la información y los contadores de votos devueltos. La actividad de otros alumnos también puede afectar a los contadores, por lo que no son un ID de transacción de solicitud.

**Notas de uso**

- No hay cuerpo. Escribir los atributos upVote, downVote o myVoteStatus no es esta acción.
- Un voto de subir/bajar es diferente de una selección de opción de encuesta.
- Use action=UP o action=DOWN de forma explícita.

<a id="endpoint-30"></a>

### Extremo 30

**DELETE /posts/{id}/vote**

Quite la acción de voto ARRIBA o ABAJO seleccionada por el autor de la llamada en la publicación.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Utilice el identificador de publicación de destino y la dirección que el autor de la llamada desea quitar. Compruebe primero el estado actual al reconciliar una solicitud anterior incierta.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de publicación de `GET /boards/{id}/posts`, `GET /posts` o una respuesta de creación posterior `data.id`. |
| acción | Consulta | No; enviar explícitamente | Cadena; UP predeterminada | Permitido: ARRIBA, ABAJO. Utilice la dirección prevista para el desmontaje. |

**Solicitud**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/posts/93101/vote?action=UP
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK sin cuerpo de respuesta.

```http
HTTP/1.1 200 OK
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Error de eliminación. Compruebe las entradas. | La publicación aún no se ha votado cuando no se ha encontrado ninguna votación registrada en la comprobación de retirada. | [Pasos ordenados](#error-no-vote) |
| 400 | Tipo de campo incorrecto | Un valor de acción no admitido. | [Pasos ordenados](#error-query-values) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | Publicación activa no disponible o tablero principal. | [Pasos ordenados](#error-post-access) |
| 401 | Acceso no autorizado | El tablero o la eliminación no están disponibles para esta persona que llama. | [Pasos ordenados](#error-post-access) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

`GET /posts/93101` con el mismo contexto de alumno y concilia la información de votos devuelta. No suponga que el autor de la llamada puede eliminar un voto simplemente porque otro alumno haya votado.

**Notas de uso**

- Esto elimina una acción de voto, no la publicación.
- No se devuelve ningún cuerpo. No analice la respuesta de publicación anunciada de referencia para esta acción.
- La acción omitida se aplica a UP; enviar la dirección deseada de forma explícita.

<a id="comment"></a>

## API de comentarios

Lea y cree comentarios en una publicación, actualice el contenido propio y utilice el contexto del propietario de la pregunta y la publicación para crear un marcador de respuesta correcta. Un ID de comentario proviene de la lista de comentarios de la publicación, no de su lista de respuestas.

<a id="endpoint-31"></a>

### Extremo 31

**GET /posts/{id}/comments**

Mostrar comentarios debajo de la publicación seleccionada con filtros de fecha y estado admitidos.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Obtener el id. de publicación de `GET /posts` o `GET /boards/{id}/posts`. Utiliza el contexto de alumno deseado y conserva la vinculación del tablero de la publicación.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de publicación principal de `GET /posts` o `GET /boards/{id}/posts`. |
| incluir | Consulta | No | Cadena | Rutas de comentarios relacionados como parent y createdBy. |
| page[offset] | Consulta | No | Entero; predeterminado 0 | Número de registros que se van a omitir. Utilice un valor no negativo. |
| page[limit] | Consulta | No | Entero; predeterminado 10 | Máximo normal 10, con o sin inclusión. Usa un tamaño de página positivo. |
| sort | Consulta | No | Cadena; default -dateUpdated | Permitido: dateCreated, dateUpdated, -dateCreated, -dateUpdated. |
| ids | Consulta | No | ID de comentario separados por comas; máx. 10 | Id. de comentario devueltos para esta publicación; las restricciones de cuenta y principal permanecen. |
| filter.state | Consulta | No | Cadena | Permitido: ACTIVO, ELIMINADO. Enviar ACTIVE explícitamente para una vista de comentario activo. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101/comments?page[offset]=0&page[limit]=10&sort=-dateUpdated&filter.state=ACTIVE
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK con recursos de comentarios. Forma abreviada:

```json
{
  "data": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and the learner's permitted access.",
        "richText": "Check the board audience and the learner's permitted access.",
        "state": "ACTIVE",
        "dateCreated": "2026-10-21T10:15:00.000Z",
        "dateUpdated": "2026-10-21T10:15:00.000Z",
        "replyCount": 1,
        "upVote": 2,
        "downVote": 0,
        "isPinned": "false",
        "isCorrectAnswer": false
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    }
  ]
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | Desplazamiento; valor predeterminado 0/10; normal cap 10. Como máximo 10 entradas de consulta de identificadores. |
| Ordenación | Cuatro ordenaciones de fecha admitidas; default -dateUpdated. |
| El alumno incluye | Publicado. Comience con parent o createdBy. Amplíe parent.parent para el tablero de la publicación o parent.parent.createdBy para su creador cuando se devuelva. userMentions es una vinculación de usuario, no una instrucción de edición. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Límite de páginas excedido | El máximo normal de páginas es 10. | [Pasos ordenados](#error-page) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Corregir valores de página negativos y valores de consulta no válidos. | [Pasos ordenados](#error-format) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | La publicación o el tablero principal no están disponibles. | [Pasos ordenados](#error-comment-access) |
| 401 | Acceso no autorizado | El usuario no puede acceder al PostId especificado. | [Pasos ordenados](#error-comment-access) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Más de 10 entradas de identificador de consulta. | [Pasos ordenados](#error-ids) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Ruta de inclusión no válida. | [Pasos ordenados](#error-include) |
| 400 | Tipo de campo incorrecto | Estado no admitido o valor de ordenación. | [Pasos ordenados](#error-query-values) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Leer `data[].id` como identificadores de comentario. Vínculo primario de lectura para la publicación y vínculo creado por para el propietario del comentario. Siga las páginas de desplazamiento según sea necesario.

**Notas de uso**

- Esta lista devuelve recursos de comentario, no respuestas. Usar `GET /comments/{id}/replies` para respuestas.
- Los usuarios mencionados se pueden añadir a incluido incluso cuando no se incluye.
- Los datos de comentario que faltan o están vacíos no son una señal sin restricciones para eliminar el contenido principal almacenado en caché.

<a id="endpoint-32"></a>

### Extremo 32

**POST /posts/{id}/comments**

Cree un comentario debajo de la publicación activa seleccionada.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Utilice un ID de publicación activa devuelto en un tablero accesible. El token de alumno identifica al creador del comentario; sustituya el ID de publicación de ejemplo por el destino real.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de publicación principal de `GET /posts` o `GET /boards/{id}/posts`. |
| carrocería | Cuerpo | Sí | objeto de datos JSON | type=comment con el texto deseado o richText. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/comments
```

**Cuerpo de solicitud**

Reemplace los valores de ejemplo por valores de cuenta de prueba. Pegue este JSON como el cuerpo de la solicitud independiente:

```json
{
  "data": {
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access."
    }
  }
}
```

| Campo de cuerpo | Requisito |
| --- | --- |
| `data.type` | comentario. |
| `data.id` | Omitir al crear. |
| texto / texto enriquecido | Enviar el contenido deseado; El texto enriquecido no vacío tiene prioridad. |
| otherData / isPinned / commentMarker | Campos con tipo opcionales. isPinned es una cadena; commentMarker es un marcador de posición de cadena específico del contexto, no un identificador primario. |
| resource | Objeto `attributes.resource` plano opcional. Si se proporciona durante la creación, resource.data no debe estar vacío. |
| estado, fechas, recuentos, createdBy, userMentions | Estos valores legibles no se reenvían como ediciones normales de creación de contenido. Utilice el identificador URI del elemento principal. |

**Respuesta**

200 OK con el comentario resultante. Forma abreviada:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access.",
      "richText": "Check the board audience and the learner's permitted access.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | La publicación activa o el contexto principal no están disponibles. | [Pasos ordenados](#error-comment-access) |
| 401 | Acceso no autorizado | El tablero principal no está disponible para el alumno. | [Pasos ordenados](#error-comment-access) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Se proporcionó un ID de creación. | [Pasos ordenados](#error-content-id) |
| 400 | Tipo de campo incorrecto / Falta el objeto de datos / Error genérico. Compruebe sus datos. | Forma del cuerpo o campos escritos incorrectos. | [Pasos ordenados](#error-body) |
| 400 | Falta el campo | el campo de datos está vacío en el recurso cuando se proporciona un recurso. | [Pasos ordenados](#error-resource-data) |
| 403 | BAD_WORD_FOUND | Palabra no aceptable proporcionada en la solicitud. | [Pasos ordenados](#error-profanity) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |
| 400 | Formato no válido proporcionado para atributos/cuerpo; compruebe su carga útil de entrada | JSON mal formado o cuerpo de solicitud ilegible. | [Pasos ordenados](#error-json-format) |

**Confirmar el resultado**

Read devolvió `data.id` y después `GET /comments/{id}`. Compruebe el texto, la vinculación de publicación principal, la vinculación de creador y el recurso deseado, si existe.

**Notas de uso**

- No agregue un ID de creación ni intente seleccionar otro creador con createdBy.
- El campo de estado legible no es un control de transición de estado publicado para este cuerpo del comentario.
- Esta operación no convierte la vinculación userMentions en una acción de notificación o etiqueta garantizada.

<a id="endpoint-33"></a>

### Extremo 33

**GET /comentarios/{id}**

Lea un comentario e información relacionada con la publicación o el creador de la publicación relacionada admitida.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Use un id. de comentario de `GET /posts/{id}/comments` o una respuesta de creación de comentario. Utilice el token de alumno del llamador deseado.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de comentario de `GET /posts/{id}/comments` o su respuesta de creación `data.id`. |
| incluir | Consulta | No | Cadena | Comience con principal o creadoPor y extienda las relaciones admitidas. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 Aceptable con un recurso de comentario. Forma abreviada:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access.",
      "richText": "Check the board audience and the learner's permitted access.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | Publicado. Comience con parent o createdBy. Amplíe parent.parent para el tablero de la publicación o parent.parent.createdBy para su creador cuando se devuelva. userMentions es una vinculación de usuario, no una instrucción de edición. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 401 | Acceso no autorizado | El usuario no puede acceder al CommentId especificado. | [Pasos ordenados](#error-comment-access) |
| 400 | El objeto no existe | Un resultado de comentario o un resultado relacionado solicitado no está disponible. | [Pasos ordenados](#error-object) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Ruta de inclusión no válida. | [Pasos ordenados](#error-include) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Lea `data.id`, `attributes.text`/richText, isCorrectAnswer y la vinculación posterior principal. Leer campos de recursos incrustados en `attributes.resource`, no en `relationships.resource`.

**Notas de uso**

- El propietario de un comentario es el usuario &quot;createdBy&quot; vinculado. El propietario del mensaje de pregunta es una comprobación de propiedad diferente para el marcador de respuesta.
- Los usuarios mencionados pueden ser devueltos en incluido incluso en una llamada de limpieza de detalles.

<a id="endpoint-34"></a>

### Extremo 34

**PATCH /comentarios/{id}**

Edite el contenido de los comentarios como propietario o cambie un marcador de respuesta correcta como propietario de la pregunta y la publicación.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Para el ejemplo de contenido principal, utilice el token de alumno del propietario del comentario. Lea el comentario y use su `data.id` tanto en la ruta de acceso como en el cuerpo. Para el marcador de respuesta, utilice el ejemplo de pregunta-propietario independiente que aparece a continuación.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de comentario de `GET /posts/{id}/comments` o su respuesta de creación `data.id`. |
| carrocería | Cuerpo | Sí | objeto de datos JSON | type=comment; id. coincidente; campos de contenido admitidos o un cambio de marcador de respuesta. |

**Solicitud**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**Cuerpo de solicitud**

Reemplace los valores de ejemplo por valores de cuenta de prueba. Pegue este JSON como el cuerpo de la solicitud independiente:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience, caller access, and the actual parent ID."
    }
  }
}
```

| Campo de cuerpo | Requisito |
| --- | --- |
| `data.id` / `data.type` | Id. de comentario coincidente y type=comment. |
| texto / texto enriquecido | Las ediciones de contenido requieren el propietario del comentario. El texto enriquecido no vacío tiene prioridad. |
| isCorrectAnswer | Booleano. Para cambiarlo, es necesario que el propietario de una publicación de PREGUNTA principal. |
| isPinned / otherData / commentMarker | Se utilizaron campos de contenido mecanografiado opcionales; isPinned es una cadena. |
| resource | Utilice sólo el reemplazo de recursos previsto. Leer primero el contenido actual; no se debe enviar un reemplazo vacío accidentalmente. |
| estado, cuentas, fechas, createdBy, userMentions | No se reenvían como ediciones normales. Un propietario de una publicación que no sea el propietario del comentario no adquiere el permiso de edición de contenido mediante el marcado de respuesta. |

**Respuesta**

200 OK con el comentario resultante. Forma de edición de contenido abreviada:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience, caller access, and the actual parent ID.",
      "richText": "Check the board audience, caller access, and the actual parent ID.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Falta el campo / Valor de campo incorrecto | Falta el ID de cuerpo o el ID en la carga de la solicitud. | [Pasos ordenados](#error-content-id) |
| 401 | Acceso no autorizado | El llamador carece de contenido o de propiedad de marcador de respuesta. | [Pasos ordenados](#error-answer) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | La publicación no es de tipo PREGUNTA para una solicitud de marcador de respuesta. | [Pasos ordenados](#error-answer) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | El comentario activo o el contexto principal no están disponibles. | [Pasos ordenados](#error-comment-access) |
| 400 | Tipo de campo incorrecto | Campo de cuerpo con tipo incorrecto. | [Pasos ordenados](#error-body) |
| 403 | BAD_WORD_FOUND | Palabra no aceptable proporcionada en la solicitud. | [Pasos ordenados](#error-profanity) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |
| 400 | Formato no válido proporcionado para atributos/cuerpo; compruebe su carga útil de entrada | JSON mal formado o cuerpo de solicitud ilegible. | [Pasos ordenados](#error-json-format) |

**Confirmar el resultado**

`GET /comments/112101` y compare el contenido solicitado o isCorrectAnswer. Para los cambios de respuesta, también GET la publicación principal e inspeccionar isAnswered. Confirme el atributo que pertenece realmente a la operación permitida de este llamador.

**Notas de uso**

- Un propietario de pregunta y publicación que no sea el propietario del comentario puede cambiar el marcador de respuesta, pero otros atributos de comentario no son ediciones de contenido en ese contexto.
- Cambiar el estado a DELETED a través de este cuerpo no es eliminación; usar `DELETE /comments/{id}`.
- Una sustitución de recursos puede afectar al archivo adjunto anterior. Envía valores deliberados y vuelve a leer el resultado.

#### Marcar una respuesta a la pregunta

Este cuerpo independiente utiliza el token de alumno **question-post owner** con `learner:read` y `learner:write`. La publicación debe tener postType=QUESTION y 112101 debe ser un comentario devuelto por `GET /posts/93101/comments`. El propietario del comentario puede ser otro alumno.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "isCorrectAnswer": true
    }
  }
}
```

Utilice false en lugar de true para desmarcar la respuesta. Si el propietario de la publicación no es el propietario del comentario, los demás campos de comentario no se convierten en ediciones de contenido. Confirme que el comentario devuelto es CorrectAnswer y que la publicación se responde a través de los GET admitidos.

<a id="endpoint-35"></a>

### Extremo 35

**DELETE /comentarios/{id}**

Elimine el comentario seleccionado mediante la acción de eliminación admitida.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Lea el comentario y conserve el ID de comentario devuelto, el ID de publicación principal y el contenido deseado antes de permitir la eliminación de la cuenta de prueba.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de comentario de `GET /posts/{id}/comments` o su respuesta de creación `data.id`. |

**Solicitud**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

204 Sin contenido sin comentario JSON body.

```http
HTTP/1.1 204 No Content
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | El objeto no existe | El ID de comentario no está disponible en este contexto de cuenta/tipo. | [Pasos ordenados](#error-object) |
| 400 | Error de eliminación. Compruebe las entradas. | comentario no encontrado :: `<commentId>`, incluido un destino ya eliminado. | [Pasos ordenados](#error-delete) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | El comentario, publicación o contexto del tablero activo no está disponible. | [Pasos ordenados](#error-comment-access) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Utilice un detalle de comentario autorizado por separado o una lista de comentarios principal para reconciliar el estado. Por ejemplo, use `GET /posts/93101/comments?ids=112101&filter.state=DELETED` donde se permita e inspeccione `attributes.state` devuelto.

**Notas de uso**

- La respuesta de éxito real es 204, no la respuesta genérica 200 de la referencia.
- No inferir la eliminación de un error de rol/acceso solamente. La eliminación y la eliminación de votos son acciones separadas.

<a id="endpoint-36"></a>

### Extremo 36

**POST /comments/{id}/reportAbuse**

Informar del comentario seleccionado con un motivo explicativo.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Utilice un ID de comentario devuelto por la lista de comentarios de la publicación seleccionada. Confirme el comentario deseado y el contexto principal activo antes de informar.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de comentario de `GET /posts/{id}/comments` o su respuesta de creación `data.id`. |
| carrocería | Cuerpo | Sí | objeto de datos JSON | type=reportAbuse con una cadena de motivo explicativo. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/reportAbuse
```

**Cuerpo de solicitud**

Reemplace los valores de ejemplo por valores de cuenta de prueba. Pegue este JSON como el cuerpo de la solicitud independiente:

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The comment is not relevant to the question."
    }
  }
}
```

| Campo de cuerpo | Requisito |
| --- | --- |
| `data.type` | reportAbuse. |
| `data.attributes.reason` | El motivo del informe previsto es una cadena. |
| `data.id` | No cree un identificador de informe; el identificador URI identifica el destino. |

**Respuesta**

201 Creado sin cuerpo de respuesta. No se devuelve ningún identificador de recurso de informe.

```http
HTTP/1.1 201 Created
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | El comentario o el contexto principal activo no están disponibles. | [Pasos ordenados](#error-comment-access) |
| 400 | Falta el objeto de datos / Tipo de campo incorrecto / Error genérico. Compruebe sus datos. | Cuerpo de informe mal formado. | [Pasos ordenados](#error-body) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |
| 400 | Formato no válido proporcionado para atributos/cuerpo; compruebe su carga útil de entrada | JSON mal formado o cuerpo de solicitud ilegible. | [Pasos ordenados](#error-json-format) |

**Confirmar el resultado**

Compruebe la respuesta 201 para el objetivo previsto. Utilizar el flujo de trabajo de moderación de Aprendizaje social adecuado para el seguimiento; este grupo no proporciona una GET informe-estado.

**Notas de uso**

- La respuesta correcta es 201 sin un recurso de informe JSON, no el modelo genérico 200 que se muestra en la referencia de API.
- Utilice el ID de comentario, no el ID de publicación principal ni un ID de respuesta.

<a id="endpoint-37"></a>

### Extremo 37

**POST /comentarios/{id}/voto**

Enviar la votación ARRIBA o ABAJO del alumno sobre un comentario activo.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Lea el comentario de destino y confirme el contexto de publicación/tablero activo previsto. Utilice su ID de comentario y envíe la dirección de voto explícitamente.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de comentario de `GET /posts/{id}/comments` o su respuesta de creación `data.id`. |
| acción | Consulta | No; enviar explícitamente | Cadena; UP predeterminada | Valores permitidos: ARRIBA, ABAJO. La omisión se aplica ARRIBA. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/vote?action=UP
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 Aceptable sin cuerpo de respuesta, no un recurso de comentario devuelto.

```http
HTTP/1.1 200 OK
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Tipo de campo incorrecto | Valor de acción no admitido. | [Pasos ordenados](#error-query-values) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | Comentario activo no disponible o contexto principal. | [Pasos ordenados](#error-comment-access) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

`GET /comments/112101` con el mismo contexto de alumno y reconcilia la información de votos devuelta y los contadores. No utilice los contadores como identificador de solicitud.

**Notas de uso**

- No hay cuerpo. Los campos de respuesta upVote, downVote y myVoteStatus no son comandos de voto de entrada.
- Enviar la acción prevista explícitamente; no dependen de la combinación requerida/predeterminada de la referencia.

<a id="endpoint-38"></a>

### Extremo 38

**DELETE /comentarios/{id}/voto**

Elimine la acción de voto ARRIBA o ABAJO pretendida por el autor de la llamada del comentario.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Lea el comentario de destino y concilie la dirección que este alumno pretende eliminar. No infiera la acción del llamador del voto de otro alumno.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de comentario de `GET /posts/{id}/comments` o su respuesta de creación `data.id`. |
| acción | Consulta | No; enviar explícitamente | Cadena; UP predeterminada | Valores permitidos: ARRIBA, ABAJO. Coincida con la dirección de eliminación deseada. |

**Solicitud**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/comments/112101/vote?action=UP
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK sin cuerpo de respuesta.

```http
HTTP/1.1 200 OK
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Error de eliminación. Compruebe las entradas. | el comentario aún no se ha votado cuando no se ha encontrado ninguna votación registrada en la comprobación de retirada. | [Pasos ordenados](#error-no-vote) |
| 400 | Tipo de campo incorrecto | Valor de acción no admitido. | [Pasos ordenados](#error-query-values) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | Comentario activo no disponible o contexto principal. | [Pasos ordenados](#error-comment-access) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

`GET /comments/112101` con el mismo contexto de alumno y concilia la información de votos devuelta. Mantener el comentario en sí; esta acción no la elimina.

**Notas de uso**

- La acción omitida se aplica a UP; enviar la dirección deseada de forma explícita.
- No espere un cuerpo JSON de comentario a pesar del modelo de respuesta de referencia anunciado.

<a id="reply"></a>

## API de respuesta

Continuar un hilo de comentarios utilizando los ID de respuesta devueltos por la lista de respuestas de ese comentario. Las ediciones de contenido de respuesta requieren el propietario de la respuesta; el propietario de un comentario o publicación no es automáticamente el propietario de la respuesta.

<a id="endpoint-39"></a>

### Extremo 39

**GET /comentarios/{id}/respuestas**

Enumere las respuestas bajo el comentario seleccionado con filtros de fecha y estado admitidos.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Obtenga el id. de comentario de `GET /posts/{id}/comments` y use el contexto de alumno para leer el subproceso.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de comentario primario de `GET /posts/{id}/comments`; no es un identificador de respuesta. |
| incluir | Consulta | No | Cadena | Rutas relacionadas como parent y createdBy. |
| page[offset] | Consulta | No | Entero; predeterminado 0 | Número de registros que se van a omitir. Utilice un valor no negativo. |
| page[limit] | Consulta | No | Entero; predeterminado 10 | Máximo normal 10, con o sin inclusión. Usa un tamaño de página positivo. |
| sort | Consulta | No | Cadena; default -dateUpdated | Permitido: dateCreated, dateUpdated, -dateCreated, -dateUpdated. |
| ids | Consulta | No | ID de respuesta separados por comas; máx. 10 | Id. de respuesta devueltos para este comentario; las restricciones de cuenta y principal permanecen. |
| filter.state | Consulta | No | Cadena | Permitido: ACTIVO, ELIMINADO. Utilice ACTIVE para la vista de respuesta activa deseada. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101/replies?page[offset]=0&page[limit]=10&sort=-dateUpdated&filter.state=ACTIVE
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK con recursos de respuesta. Forma abreviada:

```json
{
  "data": [
    {
      "id": "121101",
      "type": "reply",
      "attributes": {
        "text": "Use the returned board ID and the intended learner context.",
        "richText": "Use the returned board ID and the intended learner context.",
        "state": "ACTIVE",
        "dateCreated": "2026-10-21T10:30:00.000Z",
        "dateUpdated": "2026-10-21T10:30:00.000Z",
        "upVote": 1,
        "downVote": 0,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48215",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "112101",
            "type": "comment"
          }
        }
      }
    }
  ]
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | Desplazamiento; valor predeterminado 0/10; normal cap 10. Como máximo 10 entradas de consulta de identificadores. |
| Ordenación | Cuatro ordenaciones de fecha admitidas; default -dateUpdated. |
| El alumno incluye | Publicado. Comience con parent o createdBy. Amplíe parent.parent para la publicación y, a continuación, parent.parent.parent para la placa. Resuelva cada relación devuelta por su tipo e id. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Límite de páginas excedido | El máximo normal de páginas es 10. | [Pasos ordenados](#error-page) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Corregir valores de página negativos y valores de consulta no válidos. | [Pasos ordenados](#error-format) |
| 401 | Acceso no autorizado | El autor de la llamada no puede acceder al contexto del comentario/tablero. | [Pasos ordenados](#error-reply-access) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Más de 10 entradas de identificador de consulta. | [Pasos ordenados](#error-ids) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Ruta de inclusión no válida. | [Pasos ordenados](#error-include) |
| 400 | Tipo de campo incorrecto | Estado no admitido o valor de ordenación. | [Pasos ordenados](#error-query-values) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Leer `data[].id` como identificadores de respuesta. Lea el `relationships.parent.data` de cada respuesta para su comentario principal y, a continuación, utilice la vinculación principal de ese comentario para la publicación.

**Notas de uso**

- Esta lista devuelve respuestas, no los comentarios de nivel superior de la publicación seleccionada.
- Los usuarios mencionados pueden aparecer en incluido sin una consulta de inclusión explícita.
- Una página vacía no es una señal de eliminación primaria universal.

<a id="endpoint-40"></a>

### Extremo 40

**POST /comentarios/{id}/respuestas**

Crear una respuesta al comentario activo seleccionado.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Utilice un ID de comentario de la lista de comentarios de la publicación seleccionada. Compruebe el comentario activo y el contexto de publicación/tablero disponible. El token de alumno identifica al creador de la respuesta.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de comentario primario de `GET /posts/{id}/comments`. |
| carrocería | Cuerpo | Sí | objeto de datos JSON | type=reply con el texto deseado o richText. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/replies
```

**Cuerpo de solicitud**

Reemplace los valores de ejemplo por valores de cuenta de prueba. Pegue este JSON como el cuerpo de la solicitud independiente:

```json
{
  "data": {
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context."
    }
  }
}
```

| Campo de cuerpo | Requisito |
| --- | --- |
| `data.type` | respuesta. |
| `data.id` | Omitir al crear. |
| texto / texto enriquecido | Enviar el contenido de respuesta deseado; El texto enriquecido no vacío tiene prioridad. |
| otherData / isPinned | Campos con tipo opcionales. isPinned es una cadena, no un booleano JSON. |
| resource | Objeto `attributes.resource` plano opcional; resource.data no debe estar vacío cuando se proporciona durante la creación. |
| estado, cuentas, fechas, createdBy, userMentions | Los valores legibles no se reenvían como ediciones normales de creación de respuestas. El URI selecciona el comentario principal. |

**Respuesta**

200 OK con la respuesta resultante. Forma abreviada:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context.",
      "richText": "Use the returned board ID and the intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | El comentario activo o el contexto principal no están disponibles. | [Pasos ordenados](#error-reply-access) |
| 401 | Acceso no autorizado | La tarjeta primaria no está disponible para el llamador. | [Pasos ordenados](#error-reply-access) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Se proporcionó un ID de creación. | [Pasos ordenados](#error-content-id) |
| 400 | Tipo de campo incorrecto / Falta el objeto de datos / Error genérico. Compruebe sus datos. | Forma del cuerpo o campos escritos incorrectos. | [Pasos ordenados](#error-body) |
| 400 | Falta el campo | el campo de datos está vacío en el recurso cuando se proporciona un recurso. | [Pasos ordenados](#error-resource-data) |
| 403 | BAD_WORD_FOUND | Palabra no aceptable proporcionada en la solicitud. | [Pasos ordenados](#error-profanity) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |
| 400 | Formato no válido proporcionado para atributos/cuerpo; compruebe su carga útil de entrada | JSON mal formado o cuerpo de solicitud ilegible. | [Pasos ordenados](#error-json-format) |

**Confirmar el resultado**

Read devolvió `data.id` y después `GET /replies/{id}`. Compruebe el texto, el creador, la vinculación de comentarios primarios y cualquier recurso previsto.

**Notas de uso**

- No proporcione un ID de respuesta al crearlo ni use createdBy para elegir otro creador.
- Utilice la forma de solicitud public type=reply. El estado legible, los contadores y las menciones de usuario no son controles de creación.

<a id="endpoint-41"></a>

### Extremo 41

**GET /replies/{id}**

Lea una respuesta y su comentario relacionado compatible o contexto de creador.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Use un identificador de respuesta de `GET /comments/{id}/replies` o su respuesta de creación, no un identificador de comentario de nivel superior.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de respuesta de `GET /comments/{id}/replies` o respuesta de creación de respuesta `data.id`. |
| incluir | Consulta | No | Cadena | Comience con parent o createdBy y, a continuación, amplíe las relaciones admitidas. |

**Solicitud**

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK con un recurso de respuesta. Forma abreviada:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context.",
      "richText": "Use the returned board ID and the intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | Publicado. Comience con parent o createdBy. Amplíe parent.parent para la publicación y, a continuación, parent.parent.parent para la placa. Resuelva cada relación devuelta por su tipo e id. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 401 | Acceso no autorizado | El usuario no puede obtener acceso a CommentId dado para este contexto de respuesta. | [Pasos ordenados](#error-reply-access) |
| 400 | El objeto no existe | Un resultado de respuesta o resultado relacionado no está disponible. | [Pasos ordenados](#error-object) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados | Ruta de inclusión no válida. | [Pasos ordenados](#error-include) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Lea `data.id` como identificador de respuesta y `relationships.parent.data` como comentario principal. Leer `attributes.resource` directamente si está presente; es un objeto incrustado, no un identificador de relación.

**Notas de uso**

- El propietario de la respuesta es el usuario creado por el vínculo, no necesariamente el propietario de la publicación o del comentario.
- Los usuarios mencionados pueden aparecer incluidos en una lectura limpia.

<a id="endpoint-42"></a>

### Extremo 42

**PATCH /replies/{id}**

Editar el contenido de la respuesta como propietario de la respuesta autenticada.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

GET la respuesta actual y utilice el token de alumno del propietario de la respuesta. Copie su `data.id` en la ruta de acceso y en el cuerpo, y envíe los cambios de contenido deseados.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de respuesta de `GET /comments/{id}/replies` o respuesta de creación de respuesta `data.id`. |
| carrocería | Cuerpo | Sí | objeto de datos JSON | type=reply con campos de contenido compatibles e id coincidentes. |

**Solicitud**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**Cuerpo de solicitud**

Reemplace los valores de ejemplo por valores de cuenta de prueba. Pegue este JSON como el cuerpo de la solicitud independiente:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID, parent comment ID, and intended learner context."
    }
  }
}
```

| Campo de cuerpo | Requisito |
| --- | --- |
| `data.id` / `data.type` | Id. de respuesta coincidente y tipo público=respuesta. |
| texto / texto enriquecido | Las ediciones de contenido requieren el propietario de la respuesta. El texto enriquecido no vacío tiene prioridad. |
| otherData / isPinned | Campos de contenido con tipo opcionales; isPinned es una cadena. |
| resource | Sólo un reemplazo deliberado de recursos. Lea el contenido o los datos adjuntos actuales antes de cambiarlos. |
| estado, cuentas, fechas, createdBy, userMentions | No se reenvían como ediciones normales. No utilice este cuerpo para una transición del ciclo de vida o una acción de mención garantizada. |

**Respuesta**

200 OK con la respuesta resultante. Forma abreviada:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID, parent comment ID, and intended learner context.",
      "richText": "Use the returned board ID, parent comment ID, and intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Falta el campo / Valor de campo incorrecto | Falta el ID de cuerpo o el ID en la carga de la solicitud. | [Pasos ordenados](#error-content-id) |
| 401 | Acceso no autorizado | El autor de la llamada no es el propietario de la respuesta. | [Pasos ordenados](#error-reply-access) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | La respuesta activa o el contexto principal no están disponibles. | [Pasos ordenados](#error-reply-access) |
| 400 | Tipo de campo incorrecto | Campo escrito incorrecto. | [Pasos ordenados](#error-body) |
| 403 | BAD_WORD_FOUND | Palabra no aceptable proporcionada en la solicitud. | [Pasos ordenados](#error-profanity) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |
| 400 | Formato no válido proporcionado para atributos/cuerpo; compruebe su carga útil de entrada | JSON mal formado o cuerpo de solicitud ilegible. | [Pasos ordenados](#error-json-format) |

**Confirmar el resultado**

`GET /replies/121101` con el contexto de alumno deseado y compare el contenido real, el pin y los campos de recursos solicitados. Vuelva a leer los valores en lugar de suponer que todos los campos aceptados han cambiado.

**Notas de uso**

- El propietario de una publicación, un comentario, un moderador del tablero o un administrador no pueden sustituir al propietario de la respuesta en este PATCH de contenido.
- Usar `DELETE /replies/{id}` para la eliminación; el estado de este cuerpo de contenido no se reenvía como edición del ciclo de vida.
- Un reemplazo de recursos vacíos puede afectar al archivo adjunto anterior. Enviar valores deliberados y verificar el resultado.

<a id="endpoint-43"></a>

### Extremo 43

**DELETE /replies/{id}**

Elimine la respuesta seleccionada mediante la acción de eliminación admitida.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Lea y confirme la respuesta y conserve el ID del comentario principal real de su vinculación antes de permitir la eliminación de la cuenta de prueba.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de respuesta de `GET /comments/{id}/replies` o respuesta de creación de respuesta `data.id`. |

**Solicitud**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

204 Sin contenido sin respuesta JSON cuerpo.

```http
HTTP/1.1 204 No Content
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | El objeto no existe | El ID de respuesta no está disponible en este contexto de cuenta o tipo. | [Pasos ordenados](#error-object) |
| 400 | Error de eliminación. Compruebe las entradas. | respuesta no encontrada :: `<replyId>`, incluido un destino ya eliminado. | [Pasos ordenados](#error-delete) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | La respuesta activa o el contexto principal no están disponibles. | [Pasos ordenados](#error-reply-access) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

Utilice un detalle de respuesta autorizado por separado o una lista de respuestas principal leída para reconciliar el estado. Por ejemplo, use `GET /comments/112101/replies?ids=121101&filter.state=DELETED` donde se permita e inspeccione `attributes.state` devuelto.

**Notas de uso**

- La respuesta real es 204, no el modelo de respuesta genérico 200 de la referencia.
- No sustituya el ID del comentario principal ni infiera la eliminación de un error de acceso por sí sola.

<a id="endpoint-44"></a>

### Extremo 44

**POST /replies/{id}/reportAbuse**

Informar de la respuesta seleccionada con un motivo explicativo.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Utilice un identificador de respuesta devuelto por la lista de respuestas del comentario seleccionado. Confirme el contexto padre de destino y el activo antes de informar sobre él.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de respuesta de `GET /comments/{id}/replies` o respuesta de creación de respuesta `data.id`. |
| carrocería | Cuerpo | Sí | objeto de datos JSON | type=reportAbuse con una cadena de motivo explicativo. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/replies/121101/reportAbuse
```

**Cuerpo de solicitud**

Reemplace los valores de ejemplo por valores de cuenta de prueba. Pegue este JSON como el cuerpo de la solicitud independiente:

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The reply is not relevant to this discussion."
    }
  }
}
```

| Campo de cuerpo | Requisito |
| --- | --- |
| `data.type` | reportAbuse. |
| `data.attributes.reason` | El motivo previsto es una cadena. |
| `data.id` | No cree un identificador de informe; la ruta selecciona la respuesta de destino. |

**Respuesta**

201 Creado sin cuerpo de respuesta. No se devuelve ningún identificador de recurso de informe.

```http
HTTP/1.1 201 Created
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | La respuesta o el contexto principal activo no están disponibles. | [Pasos ordenados](#error-reply-access) |
| 400 | Falta el objeto de datos / Tipo de campo incorrecto / Error genérico. Compruebe sus datos. | Cuerpo de informe mal formado. | [Pasos ordenados](#error-body) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |
| 400 | Formato no válido proporcionado para atributos/cuerpo; compruebe su carga útil de entrada | JSON mal formado o cuerpo de solicitud ilegible. | [Pasos ordenados](#error-json-format) |

**Confirmar el resultado**

Compruebe el resultado de 2010 para el objetivo previsto. Utilizar el flujo de trabajo de moderación de Aprendizaje social para el seguimiento; estos grupos no exponen una GET informe-estado para esta acción.

**Notas de uso**

- Esta operación de cuerpo de JSON informa de una respuesta, no del comentario principal.
- No espere el cuerpo del recurso del informe anunciado por la respuesta genérica 200 de la referencia.

<a id="endpoint-45"></a>

### Extremo 45

**POST /replies/{id}/vote**

Enviar la acción de voto ARRIBA o ABAJO del alumno en la respuesta activa seleccionada.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Obtenga el ID de respuesta de la lista de respuestas del comentario principal y compruebe el contexto activo previsto. Envíe la dirección explícitamente.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de respuesta de `GET /comments/{id}/replies` o respuesta de creación de respuesta `data.id`. |
| acción | Consulta | No; enviar explícitamente | Cadena; UP predeterminada | Valores permitidos: ARRIBA, ABAJO. La omisión se aplica ARRIBA. |

**Solicitud**

```http
POST https://learningmanager.adobe.com/primeapi/v2/replies/121101/vote?action=UP
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 Aceptable sin cuerpo de respuesta, no un recurso de respuesta.

```http
HTTP/1.1 200 OK
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Tipo de campo incorrecto | Valor de acción no admitido. | [Pasos ordenados](#error-query-values) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | Respuesta activa no disponible o contexto principal. | [Pasos ordenados](#error-reply-access) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

`GET /replies/121101` con el mismo contexto de alumno y reconcilia la información de votos devuelta y los contadores. Los contadores devueltos no son un identificador de transacción de solicitud.

**Notas de uso**

- No hay cuerpo. No envíe los atributos upVote, downVote o myVoteStatus como un voto.
- Enviar acción de forma explícita en lugar de basarse en la combinación obligatoria/predeterminada de la referencia.

<a id="endpoint-46"></a>

### Extremo 46

**DELETE /replies/{id}/vote**

Elimine de la respuesta la acción de voto ARRIBA o ABAJO prevista por el llamador.

**Acceso y velocidad**

| Elemento | Requisito |
| --- | --- |
| Contexto del alumno | Disponible con `learner:read`, `learner:write` |
| Contexto de administrador | No disponible. Las concesiones de OAuth del administrador no autorizan esta operación. |
| Tarifa publicada | 15 solicitudes por minuto |

**Antes De Llamar**

Utiliza el ID de respuesta y la dirección que el alumno pretende eliminar. Comprobar el estado actual al reconciliar una solicitud incierta anterior.

**Parámetros**

| Nombre | Ubicación | Obligatorio | Tipo/Predeterminado | Origen de uso e ID |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Cadena | Id. de respuesta de `GET /comments/{id}/replies` o respuesta de creación de respuesta `data.id`. |
| acción | Consulta | No; enviar explícitamente | Cadena; UP predeterminada | Valores permitidos: ARRIBA, ABAJO. Utilice la dirección de extracción prevista. |

**Solicitud**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/replies/121101/vote?action=UP
```

**Cuerpo de solicitud**

**Ningún cuerpo.** Utilice la ruta de acceso y los parámetros de consulta mostrados.

**Respuesta**

200 OK sin cuerpo de respuesta.

```http
HTTP/1.1 200 OK
```

**Paginación, ordenación e inclusión**

| Función | Asistencia |
| --- | --- |
| Paginación | No aplicable. |
| Ordenación | No aplicable. |
| El alumno incluye | No publicado ni consumido para esta operación. |
| El administrador incluye | No disponible; la operación no está disponible en el contexto de administrador. |

**Errores y pasos siguientes**

| HTTP | Título de respuesta | Condición / Detalle | Resolución de problemas |
| --- | --- | --- | --- |
| 401 | Acceso no autorizado | Compruebe la autorización del alumno y el acceso permitido. | [Pasos ordenados](#error-auth) |
| 400 | Error de eliminación. Compruebe las entradas. | la respuesta aún no se ha votado cuando no se ha encontrado ninguna votación registrada en la comprobación de retirada. | [Pasos ordenados](#error-no-vote) |
| 400 | Tipo de campo incorrecto | Valor de acción no admitido. | [Pasos ordenados](#error-query-values) |
| 400 | Solicitud incorrecta. Comprobar URL, parámetros y encabezados / El objeto no existe | Respuesta activa no disponible o contexto principal. | [Pasos ordenados](#error-reply-access) |
| 400 | Tipos de medios no compatibles | Corregir Aceptar y, para las escrituras JSON, Tipo de contenido. | [Pasos ordenados](#error-media) |

**Confirmar el resultado**

`GET /replies/121101` con el mismo contexto de alumno y concilia la información de votos devuelta. La respuesta se mantiene; esta no es su operación de eliminación.

**Notas de uso**

- La acción omitida se aplica UP. Utilice la dirección realmente prevista para el desmontaje.
- No espere un comentario o respuesta de recurso JSON a pesar del modelo anunciado de la referencia.

<a id="errors"></a>

## Solucionar errores

Lea el estado HTTP, el título y `source.info` cuando esté presente. Los errores de solicitud controlados pueden utilizar un objeto de error plano en lugar de la forma compacta de metaerror que se muestra en la referencia de API. Utilice code o errorId solo cuando se devuelvan; no todos los errores los proporcionan. Las respuestas correctas también pueden contener `meta.errors` u omitir datos relacionados que no se pudieron resolver. Siga el procedimiento numerado vinculado desde la tabla de errores de la operación.

<a id="error-auth"></a>

### 401: Acceso no autorizado

**Información devuelta:** El contexto del alumno o el acceso permitido no son suficientes, o el Aprendizaje social no está habilitado para la cuenta o el llamador. Todas estas opciones devuelven el título `Unauthorized Access` sin `source.info`, así que usa los pasos siguientes para distinguirlas.

1. Administrador de integración: compruebe las asignaciones de OAuth del alumno de la aplicación y la región o cuenta utilizada para la autorización. Obtenga un token de contexto de alumno en lugar de un token de contexto de administrador.
2. Desarrollador: confirme que el encabezado Autorización está presente y utiliza el token de alumno previsto. No registre el token.
3. Administrador o participante del tablero: para ver un error de acceso a objetos, compruebe la habilitación de Aprendizaje social, la audiencia del tablero, el abono a tablero privado y el propietario real del contenido en la interfaz de usuario.
4. Si el error es un problema de formato de token o de token caducado, corrija la autorización en la integración. Un autor o un moderador del tablero no pueden reparar un token ni anular la propiedad del contenido.

<a id="error-page"></a>

### 400: Límite de páginas excedido

**Información devuelta:** `source.info` puede contener 10.

1. Desarrollador: establezca page[limit] en un valor positivo no superior a 10 e inicie de nuevo la secuencia de páginas deseada.
2. Mantenga los mismos filtros, ordenación e inclusión mientras sigue la secuencia. No cambie una lista de desplazamiento a paginación del cursor.
3. La configuración de IU sin administrador o autor cambia un valor de página con formato incorrecto; la integración es propietaria de esta corrección.

<a id="error-format"></a>

### 400: Solicitud incorrecta. Comprobar URL, parámetros y encabezados

**Información devuelta:** La solicitud puede tener un valor de página, un valor de consulta, un formato de identificador o una combinación no válidos.

1. Desarrollador: compruebe el método exacto, la ruta de acceso /primeapi/v2, la ortografía de los parámetros y los valores permitidos en la tabla de operaciones. Utilice los identificadores de cadena devueltos por el extremo de detección adecuado.
2. Elimine los parámetros de consulta no admitidos y corrija los valores negativos de página. Mantenga el padre de la ruta de acceso y los filtros necesarios sin cambios.
3. Para un problema de registro de destino, pida al administrador o al participante del tablero que compruebe el tablero/contenido en Aprendizaje social. Para un problema de formato, no hay ninguna corrección de IU de administrador o autor; la integración debe corregir la solicitud.

<a id="error-self"></a>

### 400: Discrepancia de usuario

**Información devuelta:** El usuario de la variable de ruta de acceso no coincide con el usuario actual

1. Desarrollador: llame a `GET /user` con el mismo token de alumno y copie `data.id`.
2. Use ese id. en `GET /socialProfiles/{id}/followed`. No utilice el ID de otra persona o un ID obtenido de una cuenta o token diferente.
3. Administrador de integración: corrija el contexto de autorización si la aplicación actúa como alumno incorrecto. Una función de IU de administrador o autor no anula la regla de solo uso.

<a id="error-object"></a>

### 400: El objeto no existe

**La información devuelta: el código** puede ser OBJECT_DOESNT_EXIST; `source.info` identifica el objeto o valor no disponible.

1. Desarrollador: recupere de nuevo el identificador del extremo de detección de ese tipo de recurso, en la misma cuenta y región.
2. Administrador o participante del tablero: compruebe que el tablero, el contenido, la aptitud o el usuario previstos estén presentes y sean accesibles en la interfaz de usuario aplicable. En el caso de las aptitudes, el administrador comprueba la definición de aptitud activa.
3. Para un perfil social, distinga el usuario de la cuenta de un usuario con estadísticas sociales. Compruebe el perfil de aprendizaje social del alumno en lugar de suponer que cada registro de `GET /users` garantiza una respuesta de perfil social.
4. No cree o elimine un usuario para corregir un ID incorrecto y no considere cada 400 o 401 como prueba de que se ha eliminado un objeto.

<a id="error-body"></a>

### 400: Falta el objeto de datos / falta el campo / tipo de campo incorrecto

**Información devuelta:** El título de la respuesta identifica un contenedor de datos, campo o tipo incorrecto que falta. Algunos cuerpos mal formados producen un error genérico. Compruebe sus datos.

1. Desarrollador: empiece con el ejemplo JSON independiente de la operación. Las escrituras de recursos utilizan un objeto de datos; las escrituras de pertenencia utilizan una matriz de datos de identificadores de usuario.
2. Utilice cadenas JSON para los ID y el tipo especificado. Conserva los atributos necesarios y haz que un ID de cuerpo de PATCH coincida con su ruta. Utilice booleanos JSON solo para campos booleanos; isPinned es una cadena.
3. No pegue un objeto de respuesta que contenga contadores y fechas como cuerpo de escritura. Corrija la sintaxis JSON y el tipo de contenido.
4. Ninguna acción de IU de administrador o autor repara un JSON mal formado o una discrepancia de tipo; la integración es propietaria de la corrección.

<a id="error-query-values"></a>

### 400: Tipo de campo incorrecto

**Información devuelta:** `source.info` puede asignar un nombre a un parámetro de consulta y sus valores permitidos.

1. Desarrollador: utilice uno de los valores permitidos exactos en la tabla de parámetros, incluido case.
2. Para los votos, envíe action=UP o action=DOWN de forma explícita. Para las estadísticas sociales, use allTime, 7, 14 o 30 para filter.window.
3. La configuración de IU sin administrador o autor cambia un error de formato de consulta; corríjalo en la integración.

<a id="error-ids"></a>

### 400: Solicitud incorrecta. Comprobar URL, parámetros y encabezados

**Información devuelta:** El número máximo de identificadores que se pueden pasar a la vez es 10

1. Desarrollador: divida la consulta de identificadores en listas de un máximo de 10 identificadores separados por comas. Utilice la lista de recursos admitidos bajo el padre correcto.
2. Conserve los ID como cadenas devueltas y conserve la cuenta, región, filtros y permisos. No suponga que una página no incluida más grande aumenta el límite del ID.
3. Ninguna acción de IU de administrador o autor cambia una consulta de gran tamaño. La integración debe reducir el lote.

<a id="error-board-body"></a>

### 400: Campos de solicitud de tablero

**Información devuelta:** Los títulos incluyen una solicitud incorrecta. Compruebe la URL, los parámetros y los encabezados, el valor de campo incorrecto y el campo que falta. Ejemplos de `source.info`: tipo de visibilidad no reconocido; el nombre no puede dejarse vacío; no coincide la id. del tablero.

1. Desarrollador: incluir un nombre no vacío y una visibilidad reconocida (PUBLIC, PRIVATE o RESTRICTED). En el PATCH, incluya `data.id` que coincida con la ruta de acceso.
2. Para la creación, omita `data.id` y proporcione una lista de vinculación de aptitudes no vacía mediante los identificadores de aptitudes numéricas activos de `GET /skills`.
3. Administrador: Compruebe las aptitudes seleccionadas y los permisos de creación del tablero en la configuración de Aprendizaje social. Un organismo válido no concede permiso de administración del consejo.
4. No envíes state=DELETED o state=RETIRED como edición del tablero. Utilice la operación de DELETE documentada para su eliminación; un autor no puede invalidar un error de propiedad o acceso.

<a id="error-board-create"></a>

### 400: Creación de tableros y asociación de aptitudes

**Información devuelta:** Los ejemplos incluyen Aptitud que debe asociarse al tablero, identificadores de aptitud no válidos y un objeto de aptitud no disponible no existe respuesta.

1. Desarrollador: leer `GET /boards` con filter.createdBy establecido en el identificador de llamada de `GET /user` y sort=-dateCreated. Compruebe si hay una placa que coincida con la creación prevista antes de volver a intentarlo.
2. Administrador o participante del tablero: compruebe los tableros recientes en Aprendizaje social y confirme si se ha creado un tablero sin la asociación de aptitudes prevista.
3. Desarrollador y administrador: recuperar los identificadores de definición de aptitud activos de `GET /skills` y corregir la vinculación de aptitudes. No utilice identificadores compuestos de nivel de aptitud.
4. Si existe el tablero deseado, utilice el ID devuelto en un PATCH permitido con nombre, visibilidad y la lista de aptitudes válidas deseadas. No envíe a otro POST a ciegas.

<a id="error-board-missing"></a>

### 400 / 401: Tablero no disponible

**Información devuelta:** No se encuentra una acción de tablero activo que pueda devolver el tablero::<id>; una comprobación de detalles/acceso puede devolver Acceso no autorizado.

1. Desarrollador: recuperar de nuevo el id. de tablero de `GET /boards` en la misma cuenta y contexto de alumno. No utilice un ID de método abreviado ni un ID de publicación.
2. Administrador o participante del tablero: comprueba el estado actual y la audiencia del tablero en Aprendizaje social. En el caso de un tablero privado, compruebe el abono real del autor de la llamada.
3. Utilice la operación correspondiente a ese estado y permiso. Una entrada de lista que falta o un error de autorización por sí solo no es prueba de eliminación.
4. Una función de autor o un token de contexto de administrador no omiten estas operaciones de contexto de alumno.

<a id="error-members"></a>

### 400: Cuerpo del identificador del usuario del tablero

**Información devuelta:** Algunos ejemplos son: Falta un objeto de datos, Se espera una lista de datos y Falta el tipo o el identificador. Compruebe sus datos.

1. Desarrollador: proporciona una matriz de datos cuyas entradas contienen cada una type=user y un id de cadena. No pegue un recurso de tablero o identificadores userGroup.
2. Obtener los identificadores de usuario de `GET /users` o `GET /users/{id}` en la cuenta deseada y corregir los tipos de identificador que faltan o que son incorrectos.
3. Administrador o participante del tablero: comprobar el tablero y las personas seleccionados en Aprendizaje social. Para las adiciones de usuarios, elija el tablero PRIVATE deseado, no un tablero público o restringido.
4. La integración posee el formato JSON. Los cambios de la IU de administrador o autor no pueden reparar una matriz de datos mal formada.

<a id="error-member-visibility"></a>

### 400: No se pueden agregar usuarios a este tipo de tablero

**Información devuelta:** usuarios no se pueden agregar porque la visibilidad del tablero es pública; o no se pueden añadir usuarios porque la visibilidad del tablero está restringida

1. Desarrollador: leer `GET /boards/{id}` y comprobar `data.attributes.visibility`. `POST /boards/{id}/users` es para el abono de usuario de tablero privado.
2. Administrador o participante del tablero: confirma que el límite de audiencia previsto es un tablero privado. No cambie la visibilidad simplemente para evitar un error sin aprobación.
3. Usar `POST /boards/{id}/moderators` para una adición de moderador permitida o el flujo de trabajo de interfaz de usuario administrativa para grupos de usuarios de tablero privado; no invente un cuerpo de pertenencia a grupos para esta API.

<a id="error-delete"></a>

### 400: Error de eliminación. Compruebe las entradas.

**Información devuelta:** Un destino ya eliminado o un estado de eliminación no válido puede producir un detalle no encontrado específico del objeto.

1. Desarrollador: lea el objeto o su lista principal admitida antes de otro intento de eliminación o eliminación. Utilice el identificador devuelto para ese tipo de recurso exacto.
2. Administrador o participante de contenido: comprueba el objetivo en Aprendizaje social y confirma su estado actual y su propiedad.
3. Si la acción deseada ya se ha completado, reconcilie el estado de la aplicación en lugar de eliminarla repetidamente. Si la autorización falla, use el propietario del contenido autorizado o el flujo de trabajo del tablero; un autor no puede anularlo.

<a id="error-include"></a>

### 400: Ruta de inclusión no válida

**Información devuelta:** Título de lectura nativo: Solicitud incorrecta. Comprobar URL, parámetros y encabezados; `source.info`: Ruta de acceso de modelo no válida:`<path>`. Títulos de búsqueda de usuarios de tablero: La ruta del modelo no existe o es demasiado larga. Las listas de la placa `moderators` y `users` son una excepción: un `include` no válido en esas dos operaciones devuelve 200 con una matriz `data` vacía en lugar de este error.

1. Desarrollador: vuelva a la solicitud de limpieza de la operación y, a continuación, agregue una relación de la lista como createdBy, skills, parent o model. No coloque datos, relaciones, elementos incluidos, atributos o un ID en una ruta de inclusión.
2. Para la búsqueda de usuarios de tablero, utilice una ruta separada por puntos por solicitud y no más de siete segmentos. No combine sus expansiones con comas.
3. Mantén el límite [page] en 10 o menos y conserva los mismos filtros, ordenación y contexto de cuenta mientras lees las páginas.
4. Administrador o participante de contenido: si una relación válida se resuelve sin un objeto completo, compruebe el acceso y el objeto subyacente en la interfaz de usuario. Los permisos no hacen válida una ruta de acceso no válida y no hay ninguna corrección de IU de administrador o autor para una inclusión mal escrita.

<a id="error-post-access"></a>

### 400 / 401: La publicación o el tablero principal no están disponibles

**Información devuelta:** Entre los ejemplos se incluyen Publicación no encontrada para el recurso especificado, Tablero no encontrado para el recurso especificado y Acceso no autorizado.

1. Desarrollador: obtener el id. de publicación de `GET /boards/{id}/posts` o `GET /posts` en el mismo contexto de alumno/cuenta. Conserve el id. de placa de `relationships.parent.data` en lugar de dividir el id. de publicación.
2. Administrador o participante de contenido: consulta la publicación y el tablero de padres en Aprendizaje social. Compruebe su estado actual y la audiencia del tablero de la persona que llama o el abono privado.
3. Utilice una publicación activa para los flujos de trabajo de PATCH de contenido, creación de comentarios, informes y votos. Una única lectura posterior a los detalles puede devolver contenido activo, borrador o retirado donde sea accesible, pero no es la operación de listado posterior a la eliminación.
4. Si el problema es el acceso o la propiedad del contenido, utilice el flujo de trabajo de participantes autorizados. Un token de autor o de contexto de administrador no puede invalidar la propiedad de contenido del contexto de alumno.

<a id="error-content-id"></a>

### 400: ID de escritura de contenido

**Información devuelta:** Título de creación: Solicitud incorrecta. Compruebe que la URL, los parámetros y los encabezados, con el ID, no se rellenen al crear el recurso. Títulos de PATCH: Falta el valor del campo o es incorrecto, con el identificador no encontrado en la carga de la solicitud o el identificador no coincide en la carga de la solicitud.

1. Desarrollador: omita `data.id` al crear una publicación, comentario o respuesta. Utilice el identificador primario en el identificador URI.
2. Para PATCH, copie el `data.id` devuelto del destino en la ruta de acceso y en el cuerpo, conservando type=post, comentario o respuesta según corresponda.
3. No sustituya un identificador primario, otro tipo de recurso o un identificador de una cuenta diferente. Un padre de cuerpo no reemplaza al padre de trazado.
4. Ninguna acción de IU de administrador o autor corrige un error de coincidencia de ID de ruta/cuerpo; corrija la solicitud de integración.

<a id="error-post-state"></a>

### 400: Estado de publicación o tipo de registro

**Información devuelta:** Título: Solicitud incorrecta. Comprobar URL, parámetros y encabezados. Ejemplos de `source.info`: Los estados permitidos son::ACTIVE o el detalle allowed-postTypes.

1. Desarrollador: utilice ACTIVE al proporcionar el estado para una escritura posterior. Utilice posteoEscriba DEFAULT, QUESTION o POLL.
2. No utilice el PATCH state=DELETED como una solicitud de eliminación; usar `DELETE /posts/{id}`.
3. Para una encuesta, incluya la cadena JSON requerida otherData con opciones. Para el texto normal o una pregunta, utilice explícitamente el valor de posteoType deseado.
4. Administrador o participante de contenido: compruebe la configuración del tablero y la revisión para ver las preocupaciones de publicación. La integración debe corregir los valores de tipo o estado no válidos; una función de autor no puede invalidar un error de validación del cuerpo.

<a id="error-poll-body"></a>

### 400: Cuerpo de opciones de encuesta

**Información devuelta:** otherData es necesario cuando el tipo de mensaje es POLL

1. Desarrollador: proporcione otherData como una cadena JSON que contenga la matriz de opciones de sondeo, no como una matriz JSON sin comillas en los atributos.
2. Utilice el ejemplo de creación de sondeo y conserve los identificadores de opciones numéricas en la representación de opciones. Después de crear la publicación, léala de nuevo y usa las opciones que realmente se devuelven para votar.
3. El propietario del contenido comprueba la pregunta y las opciones deseadas en la IU de Aprendizaje social. Ni un cambio de IU de administrador ni de autor repara una carga de JSON escrita incorrectamente.

<a id="error-poll-option"></a>

### 400: El objeto no existe

No se encuentra la opción **Returned information:** seleccionada

1. Desarrollador: `GET /posts/{id}` y compruebe el valor de postType=POLL y las opciones codificadas en `attributes.otherData`.
2. Utilice el ID de una opción devuelta para ese sondeo exacto en la consulta optionId. No utilice un ID de publicación, un ID de voto ni una opción de otra encuesta.
3. Propietario del contenido o participante del tablero: compruebe que la encuesta prevista esté presente y sea accesible en Aprendizaje social. El mismo error puede ocurrir cuando el destino no es una encuesta utilizable, por lo que vuelva a comprobar la publicación en lugar de suponer que solo la opción es incorrecta.
4. No intente votar a través de un PATCH myPoll body. Utilice la operación de votación sin cuerpo.

<a id="error-no-vote"></a>

### 400: Error de eliminación. Compruebe las entradas.

**Información devuelta:** Ejemplos: post no se ha votado aún, comentario no se ha votado aún, respuesta no se ha votado todavía.

1. Desarrollador: lea el destino deseado con el mismo token de alumno y concilie la acción de voto registrada por ese alumno.
2. Envíe action=UP o action=DOWN de forma explícita para la votación que desea eliminar. No copie ciegamente un marcador de estado de voto devuelto en la consulta de acción.
3. Alumno o participante de contenido: comprueba el destino seleccionado y la dirección de los votos en la interfaz de usuario de Aprendizaje social. El voto de otro usuario no establece que este alumno pueda eliminar un voto.
4. Si no es necesario quitar nada, actualice el estado de la aplicación en lugar de volver a intentar el DELETE. Los privilegios de la interfaz de usuario de administrador o autor no reemplazan la acción de voto del autor de la llamada.

<a id="error-profanity"></a>

### 403: BAD_WORD_FOUND

**Información devuelta:** Palabra no aceptable proporcionada en la solicitud

1. Propietario del contenido: compruebe el texto presentado o el texto enriquecido y sustituya las palabras inaceptables. Mantener el contexto de discusión previsto.
2. Desarrollador: envíe el cuerpo del contenido corregido con el ID de destino y el tipo correctos. No vuelva a intentar el cuerpo sin cambios ni intente evitar la comprobación con una función diferente.
3. Administrador o participante de contenido: consulte la política de contenido de aprendizaje social aplicable en el flujo de trabajo de la interfaz de usuario. Un autor no puede anular este rechazo ni editar el contenido de otra persona mediante un PATCH del alumno.

<a id="error-comment-access"></a>

### 400 / 401: El comentario o el contexto principal no están disponibles

**Información devuelta:** Los ejemplos incluyen El usuario no puede acceder al CommentId especificado, el usuario no puede acceder al PostId especificado, el commentId no es válido y los detalles del objeto principal no se encuentran.

1. Desarrollador: recuperar un id. de comentario de `GET /posts/{id}/comments` y conservar el id. de publicación de su vinculación primaria. No utilice un identificador de respuesta como identificador de comentario.
2. Administrador o participante de contenido: consulte la publicación, el comentario y el tablero principal en Aprendizaje social. Compruebe el estado actual y el acceso al tablero del alumno deseado.
3. Utilice un comentario activo en un contexto de publicación/tablero activo para acciones de comentario y creación de respuestas. Para el PATCH de contenido, utilice el token de alumno del propietario del comentario; para obtener un cambio en el marcador de respuesta, utilice el token de alumno del propietario de la pregunta publicada.
4. Un error de objeto ausente o inaccesible no se soluciona cambiando a un token de contexto de administrador. Los autores no pueden invalidar la propiedad de contenido de otro alumno.

<a id="error-answer"></a>

### 400 / 401: Marcador de respuesta a pregunta

**Información devuelta:** Título: Solicitud incorrecta. Comprobar URL, parámetros y encabezados, con Post no es del tipo PREGUNTA (400); Acceso no autorizado (401) por propiedad insuficiente.

1. Desarrollador: GET la publicación principal y confirme `attributes.postingType`=PREGUNTA. Obtenga el ID de comentario de la lista de comentarios de esa publicación.
2. Propietario de la publicación: utilice el token de alumno para el propietario real del mensaje de pregunta, identificado por `relationships.createdBy.data` en la publicación leída. No sustituya el propietario por un moderador o administrador del tablero.
3. Envíe un PATCH de comentarios con `data.id` coincidente, type=comment y el valor booleano isCorrectAnswer. Si el autor de la llamada no es el propietario del comentario, envíe solo el cambio de marcador de respuesta deseado en lugar de las ediciones de contenido.
4. Confirme que el comentario devuelto esCorrectAnswer y que el comentario devuelto esAnswered. Una función de IU de autor no puede invalidar estas comprobaciones de propiedad/tipo.

<a id="error-resource-data"></a>

### 400: Falta el campo

**Información devuelta: el campo de datos** está vacío en el recurso

1. Desarrollador: cuando la creación de un comentario o respuesta incluya `attributes.resource`, proporcione una cadena resource.data no vacía y los campos de recursos con tipo previstos. No envíe un objeto vacío como datos adjuntos.
2. Utilice un valor de recurso válido para la cuenta de prueba y el flujo de trabajo de carga/contenido compatible. Evita que las direcciones URL ficticias se escriban en tiempo real.
3. Propietario del contenido o participante del tablero: asegúrese de que el contenido o el archivo adjunto deseados estén disponibles en la interfaz de usuario de Aprendizaje social.
4. La integración debe corregir el valor de datos que faltan. Un cambio de IU de administrador o autor no repara el cuerpo de JSON.

<a id="error-json-format"></a>

### 400: Formato no válido proporcionado para atributos/cuerpo; compruebe su carga útil de entrada

**Información devuelta:** JSON mal formado, un cuerpo ilegible o formato de campo incorrecto.

1. Desarrollador: comience con la muestra de JSON independiente de la operación y compruebe comillas, comas, llaves y tipos de campos.
2. Envíe el tipo de medio JSON documentado. Conserve los identificadores como cadenas, los booleanos como booleanos sólo donde se especifique y isPinned como una cadena.
3. Confirme que el PATCH `data.id` coincide con la ruta de acceso y que el tipo de recurso es correcto.
4. Ninguna operación de IU de administrador o autor corrige JSON mal formado; la integración es propietaria de esta corrección.

<a id="error-reply-access"></a>

### 400 / 401: Contexto de respuesta o principal no disponible

**Información devuelta:** Entre los ejemplos se incluyen El usuario no puede acceder a CommentId especificado, el commentId no es válido y los detalles de objeto principal no encontrado en un contexto de respuesta.

1. Desarrollador: obtener el id. de respuesta de `GET /comments/{id}/replies`. Obtenga el ID del comentario principal de la vinculación principal de la respuesta o de la lista de comentarios de la publicación seleccionada. No utilice un ID de comentario como ID de respuesta.
2. Administrador o participante de contenido: compruebe la respuesta, el comentario principal, la publicación y el tablero en Aprendizaje social. Confirme el acceso del alumno deseado y el contexto principal actual.
3. Para el PATCH de contenido de respuestas, utilice el token de alumno del propietario de la respuesta. Para la creación, utilice un comentario principal activo en un contexto de publicación/tablero disponible.
4. Un mensaje de error puede mencionar CommentId para una ruta de respuesta; vuelva a comprobar el tipo de recurso exacto y los identificadores primarios. Los autores y los tokens de contexto de administrador no anulan la comprobación del propietario de la respuesta.

<a id="error-media"></a>

### 400: Tipos de medios no compatibles

**Información devuelta:** El tipo de medio de solicitud/respuesta admitido no coincide con los encabezados de la solicitud.

1. Desarrollador: enviar Aceptar: application/vnd.api+json;charset=UTF-8 para estas operaciones.
2. Para una escritura de cuerpo de JSON, también envíe Content-Type: application/vnd.api+json;charset=UTF-8 y JSON válido. No agregue un cuerpo indocumentado a una acción sin cuerpo.
3. Confirme el método y el punto final regional /primeapi/v2. Inspect muestra la respuesta real en lugar de suponer que cada problema de tipo de medio tiene un estado 406.
4. Ninguna configuración de IU de administrador o autor corrige un error de encabezado de solicitud; la integración es propietaria de esta corrección.

<a id="workflows"></a>

## Flujos de trabajo y preguntas frecuentes

### Crear un subproceso social con sesión iniciada

1. Obtenga el token de contexto de alumno deseado y llame a `GET /user` para confirmar el identificador de llamada.
2. Lea el perfil social o la lista siguiente del alumno cuando la aplicación necesite esas vistas. Estas lecturas no son un requisito previo obligatorio para cada acción de la junta.
3. Descubre los tableros activos con `GET /boards` mediante un estado explícito y una ordenación. Compruebe la visibilidad y la publicación del tablero seleccionadoPermitido antes de presentar acciones de escritura.
4. Lea `GET /boards/{id}/posts` con sort=-dateCreated explícito y filter.state=ACTIVE. Utilice los ID de publicación devueltos.
5. Lea `GET /posts/{id}/comments` y, a continuación, `GET /comments/{id}/replies` con los identificadores de comentario devueltos. Utilice la vinculación principal para retener toda la rosca.
6. Crea contenido con el cuerpo mínimo del POST para el nivel elegido. Lea el objeto resultante con su ID devuelto.
7. Mantén la edición de contenido, el marcado de preguntas y respuestas, las votaciones, la selección de encuestas, los favoritos y la creación de informes como sus operaciones distintivas con sus propias subvenciones y propietarios.

### Crear y recuperar un tablero

1. Administrador: confirma el aprendizaje social, los permisos de creación de tableros, la configuración de audiencia y las aptitudes activas.
2. Desarrollador: obtener el identificador de llamador de `GET /user` y los identificadores de definición de aptitud de `GET /skills`. Usar nombre, visibilidad y una vinculación de aptitud válida no vacía en `POST /boards`; omita `data.id`.
3. Si se aprueba, conserve el ID del tablero devuelto y léalo de nuevo para comprobar atributos y aptitudes.
4. Después de un error o tiempo de espera, compruebe los tableros recientes creados por el llamador antes de repetir el POST. Un tablero puede existir sin la asociación de aptitudes prevista.
5. Si existe el tablero deseado, utilice un PATCH permitido con el ID, el nombre, la visibilidad y la lista de aptitudes corregidas. Léalo de nuevo y confirme el conjunto de asociaciones.
6. No cambie la audiencia ni elimine un tablero creado parcialmente sin el flujo de trabajo administrativo/propietario del tablero aprobado.

### Mantener una audiencia privada

1. Seleccione un tablero PRIVATE y confirme que el alumno puede administrar el abono deseado.
2. Obtener identificadores de usuario individuales de `GET /users` o `GET /users/{id}`; no pase las identificadores userGroup.
3. Envíe la matriz de datos a `POST /boards/{id}/users` y espere un 204 sin cuerpo.
4. Con `learner:read`, confirme la pertenencia de USUARIO a través de `GET /boards/{id}/users`. Compruebe la lista de moderadores por separado.
5. Utilice el flujo de trabajo de la interfaz de usuario administrativa para el uso compartido de grupos de usuarios en tablero privado. Una matriz de datos de pertenencia vacía no es una prueba de existencia o de permiso.

### Marcar y desmarcar una respuesta a una pregunta

1. Lea una publicación de PREGUNTA y conserve el ID de usuario posterior al propietario de la vinculación createdBy.
2. Lea los comentarios de esa publicación y seleccione el ID del comentario devuelto.
3. Utilice el contexto `learner:read` y `learner:write` del propietario del mensaje de pregunta para un PATCH de comentarios con isCorrectAnswer=true o false.
4. Si el propietario de la publicación no es el propietario del comentario, guarde la solicitud para el cambio del marcador de respuesta; otros campos de contenido no se editan en ese contexto.
5. Lea el comentario isCorrectAnswer y la publicación isAnswered. No sustituya el estado de moderador o administrador del tablero por la propiedad posterior.

### Enviar una selección de sondeo

1. Cree la publicación de SONDEO con una matriz de opciones otherData con valores de cadena o lea una encuesta accesible existente.
2. `GET /posts/{id}` y usar una opción devuelta realmente para esa encuesta.
3. Enviar `POST /posts/{id}/pollvote?optionId=<actual-option-id>` sin cuerpo y `learner:write`.
4. Con `learner:read`, vuelva a leer myPoll.optionId donde se devolvió. Los votos ARRIBA/ABAJO son independientes de las selecciones de sondeo; El PATCH myPoll no es la operación de selección.

### Solución de problemas de una vista en blanco o parcial

1. Administrador de integración: confirme la autorización del alumno, las asignaciones, la región de cuenta y el ID real del autor de la llamada.
2. Desarrollador: comprobar el tipo de recurso exacto y el extremo de detección de ID; no mezcle los identificadores de tablero, publicación, comentario y respuesta.
3. Administrador o participante del tablero: Compruebe la habilitación del aprendizaje social, el ámbito/audiencia, el estado del tablero y el abono privado en la interfaz de usuario.
4. Desarrollador: utilice un estado explícito, una ordenación y una categoría de fuente. MyBoards/FavoriteBoards son vistas de tablero activas; omitir /posts board.category selecciona la rama MyBoards.
5. Vínculo de Inspect e incluido por separado. Una relación que falta o una expansión parcial no es prueba de que se haya eliminado un objeto.
6. Utilice el procedimiento de error ordenado vinculado. Corregir formatos de solicitud en la integración; no intente corregir errores de token o JSON mediante una función de IU de autor.

### Preguntas más frecuentes

**¿Puede un token de administrador llamar a estas operaciones de Aprendizaje social?**
No. Las 46 son operaciones en contexto de alumno. Las becas de administrador no son un superconjunto de becas de alumno. Los poderes de la interfaz de usuario administrativa y el contexto de OAuth de la aplicación son controles diferentes.

**¿Se siguen y los seguidores son intercambiables?**
No. /follow enumera las personas a las que sigue el usuario autenticado y es de sólo lectura. /seguidores enumera las personas que siguen la ruta de acceso de usuario. Utilice estas indicaciones incluso cuando una descripción breve de referencia se lea de forma diferente.

**¿Puedo usar un tamaño de página de 100 sin incluir?**
No. El máximo de páginas normal para estas operaciones es de 10, con o sin inclusión. No transfiera los límites de página de otra familia de API.

**¿Todos los POST toman un cuerpo?**
No. Seguir, favorito del tablero, informes del tablero, vistas del tablero, selección de encuestas y votos ARRIBA/ABAJO son acciones de POST sin cuerpo. Las operaciones de creación de recursos, informe de contenido, pertenencia y PATCH tienen los cuerpos separados que se muestran en sus secciones.

**¿Devuelven JSON todas las escrituras correctas?**
No. La eliminación y las adiciones de pertenencia o moderador pueden devolver 204 sin cuerpo. Los votos devuelven 200 sin cuerpo. Los informes de contenido y los siguientes devuelven 201 sin cuerpo. La eliminación de favoritos también utiliza 201. Compruebe el estado específico de la operación.

**¿Puedo PATCH un tablero sin su nombre y visibilidad?**
No. Envíe un nombre no vacío, visibilidad reconocida y un ID de cuerpo que coincida con la ruta. Si se omite una relación de aptitudes, se conservan las asociaciones de aptitudes actuales; una lista válida proporcionada reemplaza al conjunto.

**¿Por qué un PATCH de publicación quitó el texto?**
El texto omitido de la publicación puede convertirse en una cadena vacía. Lea la publicación actual y envíe el texto o texto enriquecido deseado antes de cambiar otro atributo admitido.

**¿Puedo eliminar un comentario o respuesta estableciendo el estado en el PATCH?**
No. Sus asignaciones de escritura de contenido no aplican el estado como una edición del ciclo de vida. Utilice la operación de DELETE documentada con el ID de recurso correcto y el contexto permitido.

**¿Por qué se incluye un usuario mencionado en una respuesta limpia?**
Los usuarios de menciones se pueden añadir automáticamente. Tratar los contenidos incluidos como recursos relacionados y relacionarlos por tipo e ID; no suponga que una solicitud limpia siempre carece de datos incluidos. El vínculo Solicitar menciones de usuario por sí solo no establece una escritura garantizada de menciones/notificaciones.

**¿Valida el tablero una lista de usuarios o moderadores vacía?**
No. Estas lecturas de la lista pueden devolver un 200 vacío cuando no se encuentran filas de pertenencia coincidentes, incluida una tabla que no existe. Lea y compruebe el tablero por separado.

**es un resultado de perfil social que sustituye a`GET /users?`**
No. Un usuario puede no tener un registro de estadísticas sociales y la ruta de clasificación social difiere de la tabla de posiciones del ámbito de la interfaz de usuario. Utilice las API de usuario para la detección de usuarios y el perfil social para la vista de estadísticas sociales adecuada.

**¿Puedo almacenar un cursor como punto de comprobación de sincronización permanente?**
No. Utilícelo solo como continuación para el mismo contexto de solicitud. No es un punto de control duradero o una fuente exactamente una vez.

**¿Por qué un error no contiene el nombre simbólico que esperaba?**
Los errores administrados pueden proporcionar un título legible por los seres humanos y `source.info`; El código y errorId no se devuelven de manera uniforme. Utilice el estado HTTP y los campos disponibles. Los errores de objeto no encontrado pueden ser 400 y los errores de acceso pueden ser 401; no se supone que todos los casos de objetos que faltan sean 404.

**¿Quién corrige un problema de token, cuerpo mal formado o propiedad?**
El administrador de integración administra los permisos y la autorización de las aplicaciones, y el desarrollador corrige los encabezados/JSON/ID. El propietario del contenido real realiza una edición solo para el propietario. Una función de autor no repara un token ni anula la propiedad.

<a id="resources"></a>

## Recursos adicionales

- [Manual del desarrollador](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)
- [Configuración y moderación de Admin Social Learning](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/social-learning-configurations-as-an-admin)
- [Experiencia de aprendizaje social](https://experienceleague.adobe.com/en/docs/learning-manager/using/learner/social-learning-web-user)
- [Elija la referencia de API de la región de cuenta](#api-reference)
