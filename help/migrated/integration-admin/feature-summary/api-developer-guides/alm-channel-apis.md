---
title: 'Adobe Learning Manager Channel API: Guía del desarrollador'
description: Incorpora vídeos seleccionados, suscripciones a canales y debates con los alumnos a tus aplicaciones.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: channel
guide_version: v3
endpoint_count: 12
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: 84528e55d88f3f8f69b4aa1bfe46d792fb261a08
workflow-type: tm+mt
source-wordcount: '11693'
ht-degree: 2%
---

# API de canal de Adobe Learning Manager

**URL de solicitud regional:** Los ejemplos de solicitud de esta guía utilizan la región de EE. UU. Confirme la región de su cuenta y utilice las direcciones URL de solicitud regional correspondientes. Los ejemplos se probaron en una cuenta regional de los Estados Unidos y no se probaron por separado en las demás regiones.

**Respuestas y límites aplicables a cada operación de esta guía**

- **Formato de error.** Una respuesta de error de API contiene el estado HTTP, un `title` en inglés y un mensaje `source.info` con los detalles. Se devuelve un campo `code` solo para errores del tipo &quot;el objeto no existe&quot;. Coincidir en el estado y `title`.
- **Errores inesperados.** Un error inesperado del lado del servidor devuelve HTTP 400 con el título `Generic Error. Check your input.`
- **Token de acceso rechazado.** El servicio de autorización rechaza una solicitud con un token de acceso no válido, caducado o de ámbito insuficiente con HTTP 401 y el título `Execution Error` antes de que llegue a la API.
- **Demasiadas solicitudes.** Las tasas de solicitud que se muestran en la referencia de API son etiquetas informativas. Adobe Learning Manager configura la tasa de cumplimiento y puede variar según la cuenta, la aplicación o el usuario. Las operaciones que no tienen una tasa propia pueden compartir un presupuesto de solicitud para cada usuario y método HTTP. Una solicitud que supere el límite se rechaza con HTTP 429 y el cuerpo `{"message":"429 Too many requests"}`, que no sigue el formato de error anterior. La respuesta incluye `Retry-After` (el número de segundos de espera), `x-rate-limit` (la velocidad configurada) y `x-burst` (la ráfaga configurada). Espere `Retry-After` y vuelva a intentarlo más despacio y con una concurrencia menor.

Lleva el contenido de vídeo seleccionado de tu organización a una experiencia propia de los alumnos. Use las API de canal para ver los canales y grabaciones disponibles, administrar las suscripciones y los Me gusta del alumno que ha iniciado sesión, mostrar debates y grabar vistas de vídeo.

Esta guía abarca 12 operaciones de la API de canal. Todas son operaciones de alumnos. Los administradores configuran los canales en la interfaz de Adobe Learning Manager; un token de administrador no proporciona acceso a estos puntos finales.

**Antes de comenzar:** Registre la aplicación con los permisos de alumno necesarios. Reemplace todos los identificadores de muestra por valores de su cuenta, y pruebe las suscripciones, comentarios, Me gusta y seguimiento de vistas en una cuenta de prueba antes de utilizar los datos del alumno.

[Abra la referencia de la API Swagger de la región de su cuenta](#test-in-the-swagger-api-reference).

## Índice

1. [Ámbito y asignación de recursos](#scope-and-resource-map)
2. [Referencia rápida y matriz de funciones](#quick-reference-and-role-matrix)
3. [Dependencias de configuración de integración, autor y administrador](#admin-author-and-integration-setup-dependencies)
4. [Autenticación, regiones, privacidad y seguridad de escritura](#authentication-regions-privacy-and-write-safety)
5. [Convenciones, familias de cargas útiles, paginación y límites](#conventions-payload-families-pagination-and-limits)
6. [Campo de recurso y referencia de relación](#resource-field-and-relationship-reference)
7. [Extremo 1: GET/canales](#endpoint-1)
8. [Extremo 2: GET/canales/favoritos](#endpoint-2)
9. [Extremo 3: GET /canales/visualizados](#endpoint-3)
10. [Extremo 4: GET /canales/{id}/comentarios](#endpoint-4)
11. [Extremo 5: POST /channels/{id}/comments](#endpoint-5)
12. [Extremo 6: GET /channels/{id}/postStats](#endpoint-6)
13. [Extremo 7: GET /channels/{id}/recordings](#endpoint-7)
14. [Extremo 8: POST /channels/{id}/subscription](#endpoint-8)
15. [Extremo 9: DELETE /channels/{id}/subscription](#endpoint-9)
16. [Extremo 10: POST /channels/{id}/upvote](#endpoint-10)
17. [Extremo 11: DELETE /channels/{id}/upvote](#endpoint-11)
18. [Extremo 12: POST /channels/{id}/view](#endpoint-12)
19. [Solucionar errores](#troubleshoot-errors)
20. [Notas importantes de uso](#important-usage-notes)
21. [Crear flujos de trabajo comunes](#build-common-workflows)
22. [Resolver problemas y prepararse para el inicio](#resolve-issues-and-prepare-for-launch)
23. [Preguntas más frecuentes](#faq)
24. [Recursos adicionales](#additional-resources)

Para llamadas limpias, claves JSON exactas y lecturas sucesivas de recursos relacionados, vea [Leer información relacionada sin incluir](#read-related-information-without-include).

## Ámbito y asignación de recursos

Los canales llevan a Adobe Learning Manager contenido de aprendizaje informal basado en vídeo desde páginas web empresariales y páginas de Confluence Cloud. Estas API sirven para la experiencia de navegación y participación del alumno que ha iniciado sesión. No crean, editan, sincronizan, ocultan ni eliminan definiciones de canal.

| Recurso o flujo de trabajo | Operaciones | Qué recibe o cambia la aplicación |
| --- | --- | --- |
| Canales disponibles | GET/canales | Metadatos de canal, estado de suscripción, recuentos de actividad y recursos de grabación suministrados automáticamente |
| Grabaciones de canal | GET /channels/{id}/recordings | Una página de metadatos de vídeo y direcciones URL de reproducción |
| Me gusta el alumno | GET /canales/me gusta; POST/DELETE /channels/{id}/upvote | ID de publicación vinculados por el autor de la llamada; agregar o quitar el Me gusta del llamador |
| Vistas de alumno | GET/canales/visualizados; POST /channels/{id}/view | Registrar marcas de tiempo de vista para el llamador; enviar un evento de vista |
| Debates en vídeo | GET/POST /channels/{id}/comments | Leer una primera página de comentarios o agregar un comentario |
| Estadísticas de vídeo | GET /channels/{id}/postStats | Cuentas de Me gusta, Ver y Comentario, además del estado de Me gusta específico del llamador |
| Suscripciones de canales | POST/DELETE /channels/{id}/subscription | Suscribir o cancelar la suscripción del llamador |

### Terminología importante

- **Canal:** una colección de vídeos configurada por el administrador. Su tipo de recurso público es `channel`.
- **Grabando:** los metadatos de un vídeo, representados como `channelRecording`. El ID del recurso de registro, el ID del registro de origen y el ID de publicación de redes sociales son identificadores diferentes.
- **Tablero y publicación:** los identificadores de discusión asociados con un vídeo de canal. Utilice el tablero y la publicación devuelta para esa grabación cuando solicite comentarios, estadísticas, Me gusta o vistas.
- **Comentario:** una entrada de discusión representada como `channelComment`. Un ID de comentario no es un ID de publicación.
- **Suscripción:** la opción del llamador para seguir un canal. No se trata de una inscripción ni de un cambio de configuración de canal.
- **Contexto del alumno:** contexto efectivo del token de acceso. Mantener las funciones de administrador o autor en la interfaz no convierte un token de administrador en un token de alumno.

## Referencia rápida y matriz de funciones

Todas las rutas siguientes son relativas al host regional de su cuenta seguido de `/primeapi/v2`. Los nombres y las rutas distinguen mayúsculas de minúsculas. Los ámbitos de OAuth son concesiones de aplicaciones, no funciones de cuentas.

| # | Operación | Ámbito del alumno | Disponibilidad del administrador | Correcto | Cuerpo de la solicitud |
| --- | --- | --- | --- | --- | --- |
| 1 | GET/canales | alumno:read | No admitido | 200 | No hay cuerpo |
| 2 | GET/canales/favoritos | alumno:read | No admitido | 200 | No hay cuerpo |
| 3 | GET /canales/visualizados | alumno:read | No admitido | 200 | No hay cuerpo |
| 4 | GET /canales/{id}/comentarios | alumno:read | No admitido | 200 | No hay cuerpo |
| 5 | POST /channels/{id}/comments | alumno:write | No admitido | 201 | JSON plano con texto de nivel superior |
| 6 | GET /channels/{id}/postStats | alumno:read | No admitido | 200 | No hay cuerpo |
| 7 | GET /channels/{id}/recordings | alumno:read | No admitido | 200 | No hay cuerpo |
| 8 | POST /channels/{id}/subscription | alumno:write | No admitido | 200 | No hay cuerpo |
| 9 | DELETE /channels/{id}/subscription | alumno:write | No admitido | 200 | No hay cuerpo |
| 10 | POST /channels/{id}/upvote | alumno:write | No admitido | 200 | No hay cuerpo |
| 11 | DELETE /channels/{id}/upvote | alumno:write | No admitido | 200 | No hay cuerpo |
| 12 | POST /channels/{id}/view | alumno:write | No admitido | 200 | No hay cuerpo |

La referencia de API muestra una tasa de **15 solicitudes por minuto** para cada operación del alumno. Ese valor es una etiqueta informativa, no el límite aplicado (consulte la nota sobre límites de solicitudes en la parte superior de esta guía). No hay ninguna tasa de administración aplicable para estas operaciones de administración no admitidas.

### Reglas de acceso a tener en cuenta

- Use `learner:read` para las seis operaciones de GET y `learner:write` para las seis operaciones que cambian la participación. Un flujo de trabajo de escritura y confirmación también necesita acceso de lectura para su solicitud de confirmación.
- Las suscripciones, los Me gusta y las listas de publicaciones visualizadas hacen referencia al autor de la llamada actual. Ningún parámetro de destino `userId` permite que estas operaciones actúen para otro alumno.
- Un token de administrador no es un superconjunto de un token de alumno. Utilice la interfaz de administrador para la administración de canales y un token de contexto de alumno para estas API.
- Un Id. de ruta de acceso de canal no reemplaza los valores `boardId` y `postId` coincidentes de un vídeo. Obtenga los tres del mismo flujo de trabajo de canal/grabación.
- No hay ninguna operación de PATCH en esta familia. Solo la creación de comentarios acepta un cuerpo JSON.

## Dependencias de configuración de integración, autor y administrador

### Habilitar y preparar canales

El **Administrador** posee la configuración del canal.

1. En la interfaz del administrador, seleccione **Configuración de canales** y habilite la función de canal.
2. En la ficha **Canales**, seleccione **Agregar canal**. Especifique el nombre y la descripción del canal, elija **página web** o **página de confluencia**, e indique la dirección URL de origen.
3. Para el contenido de Confluence Cloud, complete la configuración de autenticación de origen descrita en [Crear canales](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/create-channels). Mantenga los detalles de la autenticación de origen fuera de los ejemplos de API y los registros compartidos.
4. Establezca **Visible para los alumnos** para el canal deseado. Configurar **Sincronizar automáticamente** por separado; la visibilidad del alumno y la sincronización automática son configuraciones diferentes.
5. Use **Probar ahora** para confirmar que el origen configurado produce vídeos y, a continuación, cree o guarde el canal.
6. Si es necesario, configure el color del tema del canal, la frecuencia de rastreo y la profundidad de rastreo en **Mostrar configuración avanzada**. La interfaz de usuario admite una profundidad de rastreo máxima de 2; se trata de una configuración de rastreo de código fuente, no de una profundidad de inclusión de API.
7. Abra la experiencia del alumno con un alumno de prueba adecuado y confirme que el canal y sus vídeos están disponibles.

Los formatos de vídeo de origen admitidos son MP4 y WebM. La navegación de los canales del alumno depende de un canal visible que contenga al menos un vídeo. La lista de canales de la API todavía puede contener un canal activo sin una lista de grabación rellenada.

### Mapa de dependencias de configuración a API

| Propietario / configuración | Impacto de API | Qué comprobar |
| --- | --- | --- |
| Administrador: Función de canal | Disponibilidad de la experiencia de canales | Configuración de canales; confirmar que la función está activada |
| Administrador: Visible para los alumnos | Si un canal se expone a los alumnos | Abrir el canal e inspeccionar su visibilidad; márquelo como el alumno previsto |
| Administrador: origen y Probar ahora | Grabación de metadatos y URL de reproducción | Confirme que el origen produce los vídeos deseados y guarde los cambios |
| Administrador: Sincronización automática y frecuencia de rastreo | Cómo llegan al canal los cambios en la fuente | Comprobar la configuración de sincronización por separado de la visibilidad |
| Administrador: contenido de origen | ¿Qué vídeos siguen disponibles? | Inspect muestra el origen cuando desaparece un vídeo o no tiene una dirección URL de reproducción |
| Administrador de integración: registro de solicitud | Subvenciones de lectura/escritura de alumnos | Aplicaciones; registrar o inspeccionar la aplicación y sus ámbitos seleccionados |
| Alumno: suscripciones, favoritos y discusión | Interacción específica del llamador | Abrir todos los canales, Suscrito o Marcado como favoritos y el debate del vídeo |
| Autor: contenido de aprendizaje formal | Flujos de trabajo de creación independientes | La administración de canales es una tarea del administrador; Los permisos de autor no autorizan estas API |

### Límites de IU y API

La interfaz de administración permite crear, editar, ocultar, deshabilitar, eliminar y configurar canales. Estas 12 API admiten el acceso y la participación de los alumnos, no esas tareas de administración.

La interfaz de alumno proporciona las pestañas **Todo**, **Suscrito** y **Vinculado**, **Ver todo**, **Ver vídeo** y la sección **Iniciar discusión** de un vídeo. Utilícelo para confirmar una suscripción, marcar un Me gusta o comentar con el mismo alumno utilizado para la solicitud de la API.

Un evento de la vista de canal graba interacciones de vídeo informales. No lo interprete como una actualización de grado, resultado de finalización o asistencia de aprendizaje formal.

## Autenticación, regiones, privacidad y seguridad de escritura

Registre la aplicación y obtenga un token de acceso de OAuth con las becas de alumno necesarias. Utilice el host asignado a su cuenta para solicitudes de autorización y de API.

### Prueba en la referencia de la API Swagger

| Región Cuenta | Referencia de API Swagger | Host de API |
| --- | --- | --- |
| US | [Abrir la referencia de la API Swagger de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| UE | [Abrir la referencia de la API Swagger de la UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [Abrir la referencia de API Swagger de APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| Francia | [Abrir la referencia de la API de France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. Abra la referencia de la región de su cuenta. En **Seleccionar rol**, elija **Alumno** para las operaciones del canal. Al seleccionar **Admin**, no se concede acceso a estas operaciones ni se cambian los privilegios de un token existente.
2. Seleccione **Autorizar** e inicie sesión en la cuenta de prueba coincidente con las concesiones de aplicación requeridas.
3. Expanda **channel** y seleccione la operación. Introduzca la ruta de acceso y los valores de consulta. Para crear comentarios, pegue el cuerpo JSON independiente después de reemplazar los identificadores y el texto de ejemplo.
4. Seleccione **Probar!**. Envía una petición real. Utilice una cuenta de prueba para obtener comentarios, suscripciones, Me gusta y seguimiento de vistas.
5. Inspect **URL de solicitud**, el valor **Curl** generado y el estado y el cuerpo de la respuesta. Confirme el host regional, los nombres de paginación normales y los identificadores de tablero/publicación independientes.
6. Censurar tokens, información personal y direcciones URL de vídeo restringidas antes de compartir los detalles de URL de solicitud, Curl o respuesta. El valor generado de Curl es útil para la inspección; esta guía no proporciona ejemplos de línea de comandos.

### Encabezados

Utilice los siguientes encabezados para las solicitudes de API:

```http
Authorization: Bearer <access-token
Accept: application/vnd.api+json;charset=UTF-8
```

Para **POST /channels/{id}/comments**, use también:

```http
Content-Type: application/json
```

Los ejemplos HTTP muestran direcciones URL de solicitud completas. Las solicitudes de suscripción, voto favorable y vista no tienen **cuerpo**. No les agregue un sobre JSON:API.

### Privacidad y privilegios mínimos

- Mantenga el acceso de cada alumno individual. No utilice un token de alumno compartido para exponer contenido de canal privado a usuarios anónimos.
- Devuelve solo el contenido y la información de participación adecuados para el alumno que ha iniciado sesión. Los ID de publicación y las direcciones URL de vídeo no son concesiones de permisos ni vínculos de uso compartido público.
- El texto de los comentarios, los nombres para mostrar, los ID de usuario, los Me gusta y las marcas de tiempo de las vistas pueden ser personales o sensibles a la organización. Minimiza los registros y los datos almacenados en caché.
- Nunca comparta tokens de acceso, secretos de aplicación, detalles de autenticación de origen o diagnósticos de respuesta que contengan información personal.
- Los permisos de autor y el acceso a la interfaz de usuario del administrador no reemplazan las becas de alumno requeridas por esta familia de API.

### Tratamiento seguro de los cambios

Graba el canal, tablero, publicación, alumno y acción previstos antes de un cambio. Después de agotarse el tiempo de espera o producirse un error, compruebe el resultado antes de volver a enviar el mismo cambio, especialmente para la creación de comentarios.

Validar selectores de campos de respuesta opcionales antes de escribir. Se puede producir un error de formato de respuesta después de aplicar un cambio. Una respuesta 200 o 201 con `data: null` no es un error de análisis de JSON y el seguimiento de vistas requiere una comprobación de resultados independiente.

## Convenciones, familias de cargas útiles, paginación y límites

### Obtener y utilizar los identificadores adecuados

Todos los identificadores de muestra de esta guía son ficticios. Reemplácelos por identificadores devueltos para su cuenta. Conservar los Id. de recurso como devueltos; no derivar un ID de publicación dividiendo un ID de grabación.

| Identificador | Dónde obtenerlo. | Dónde se usa |
| --- | --- | --- |
| ID del canal | GET/canales: data[].id | Reemplazar {id} en rutas de acceso de canal |
| ID de tablero | GET/canales: data[].attributes.boardId; o GET /canales/{id}/grabaciones: data[].attributes.boardId | parámetro de consulta boardId para comentarios, estadísticas, votos a favor y vistas |
| ID de publicación | GET /channels/{id}/recordings: data[].attributes.postId | parámetro de consulta postId para comentarios, estadísticas, votos a favor y vistas; comparar con ID de publicaciones con Me gusta/visualizadas |
| Clave de origen | GET /channels/{id}/recordings: data[].attributes.sourceKey | sourceKey en GET /channels/{id}/postStats cuando es necesario resolver el ID de publicación |
| Id. de recurso de registro | GET /channels/{id}/recordings: data[].id; o GET/canales: included[].id where type=channelRecording | Coincidencia de recursos y almacenamiento en caché de aplicaciones; no es una entrada de ruta de canal o postId |
| ID de grabación de origen | Registrar attributes.recordingId | Identificar metadatos de vídeo de origen; no es un postId o ID de canal |
| ID de comentario | GET /canales/{id}/comentarios: data[].id | Identificar un comentario devuelto; esta familia no tiene ninguna operación de actualización/eliminación de comentarios |
| ID de usuario de autor | GET/usuario: data.id | Identifique el llamador actual en la aplicación; no hay entrada de usuario de destino en las operaciones del canal |
| ID de usuario del comentarista | GET /canales/{id}/comentarios: data[].attributes.userId | Búsqueda de perfil autorizada /users/{id}, cuando sea necesario y se permita |

Si `postId` está vacío pero `boardId` y `sourceKey` están disponibles, llama a [postStats](#endpoint-6) y usa su `meta.postId` solo cuando se devuelva. No envíes comentarios o reacciones con un ID de publicación inventado.

En los ejemplos se utiliza de forma coherente el canal `410`, la placa `720` y la publicación `93001`. Estos números no son registros de su cuenta.

### Envolventes de recursos y metadatos

Las listas de recursos usan `data` como matriz. Los recursos tienen `id`, `type` y `attributes`. Los objetos de canal, grabación y comentario no proporcionan un objeto `relationships`.

Varias operaciones devuelven `data: null` con información útil en `meta`:

| Operación | Leer estas claves exactas |
| --- | --- |
| GET/canales | datos[], incluidos[], meta.total, meta.count, meta.limit, meta.offset |
| GET /channels/{id}/recordings | data[], meta.total, meta.limit, meta.offset |
| GET /canales/{id}/comentarios | datos[] |
| GET/canales/favoritos | meta.likePostIds[], meta.total |
| GET /canales/visualizados | meta.viewsPosts[].postId, meta.viewPosts[].viewAtMs, meta.total |
| GET /channels/{id}/postStats | meta.likeCount, meta.viewCount, meta.commentCount, meta.isLiked, meta.postId opcional |
| POST/DELETE /channels/{id}/subscription | meta.channel_id |
| POST /channels/{id}/comments; POST/DELETE /channels/{id}/upvote; POST /channels/{id}/view | links.self y data:null; no se proporciona ningún recurso creado |

Se omiten los atributos de recurso con valores nulos. Controle los campos ausentes por separado de un valor cero, falso o de cadena vacía. Los recursos de grabación automática aparecen en `included` cuando se proporcionan, no en `data` en la lista de canales.

### Los organismos de solicitud no son uniformes

| Operación | Formato de solicitud | Regla importante |
| --- | --- | --- |
| POST /channels/{id}/comments | Objeto JSON plano con texto de nivel superior | Tipo de contenido: aplicación/json; utilice una cadena que no esté en blanco; sin contenedor de datos/tipo/atributos |
| POST/DELETE /channels/{id}/subscription | Solo camino, sin cuerpo | Cambia la suscripción del llamador |
| POST/DELETE /channels/{id}/upvote | Valores de consulta Path y boardId/postId, sin cuerpo | Ambos parámetros de consulta son obligatorios |
| POST /channels/{id}/view | Valores de consulta Path y boardId/postId, sin cuerpo | Enviar ambos valores al seguimiento de solicitudes |

Para los comentarios, se recortan los espacios en blanco circundantes. Solo se usa el valor de nivel superior `text`; otros campos de cuerpo no seleccionan un usuario, canal o publicación diferente. Proporcione una cadena JSON aunque otros valores JSON se puedan convertir en texto. Un valor JSON nulo explícito no es un comentario adecuado.

### Paginación y límites

| Operación | Límite predeterminado | Desplazamiento predeterminado | Límite aplicado | Información de paginación |
| --- | --- | --- | --- | --- |
| GET/canales | 100 | 0 | 1-500 | meta.total/count/limit/offset |
| GET/canales/favoritos | 200 | 0 | 1-500 | meta.total; desplazamiento administrado por llamador |
| GET /canales/visualizados | 200 | 0 | 1-500 | meta.total; desplazamiento administrado por llamador |
| GET /channels/{id}/recordings | 20 | 0 | 1-500 | meta.total/límite/desplazamiento |
| GET /canales/{id}/comentarios | Fijo los primeros 20 | Fijo 0 | No seleccionable por el llamador | Sin parámetros de paginación ni vínculo siguiente |

Las cuatro operaciones paginadas aplican valores predeterminados cuando se omite `limit` o `offset`. Los límites inferiores a 1 se convierten en 1; los límites superiores a 500 pasan a ser 500; los desplazamientos negativos se convierten en 0. Envía límites positivos prácticos y desplazamientos no negativos en lugar de depender de la corrección.

Use **plain** `limit` y `offset`, no `page[limit]`, `page[offset]` o `page[cursor]`. La página [...] nombres no controlan estas páginas. Si se proporciona el límite [page] por encima de 10, se puede producir un error de límite excedido de página aunque el límite normal correcto admita hasta 500; elimine el parámetro incorrecto en lugar de reducir el límite de canales a 10.

Ninguna operación de canal genera `links.next`. Después de procesar una página, avance el desplazamiento normal por el límite aplicado. Usar `meta.limit` cuando esté presente; de lo contrario, utilice el límite solicitado después de la corrección 1-500. Detener cuando la página solicitada esté vacía. No utilice una grabación alternativa `meta.total` como prueba de que se han recuperado todos los vídeos.

Los valores deben ser números enteros que se ajusten a la entrada de enteros de la solicitud. Los desplazamientos muy grandes pueden provocar errores aritméticos de desplazamiento. Las posiciones de paginación no son puntos de control de sincronización duraderos; Los cursores de otras familias de API no se pueden utilizar aquí.

### Ordenación, filtros y campos dispersos

No se admite `sort`, `ids`, filtro de nombre de canal, filtro de solo suscripción o filtro de fecha en estas operaciones. Al añadirlos no se obtienen esos comportamientos de selección.

Utilice `isSubscribed` de la lista de canales para crear una vista Suscrita. Intersectar ID de publicación vinculados con valores de registro `postId` disponibles para crear una vista Vinculada. No suponga que la lista de favoritos solo contiene grabaciones de canales o que cada publicación de la lista sigue estando disponible.

Las grabaciones suministradas automáticamente con la lista de canales se agrupan en grupos de actividad ordenados por marca de tiempo publicada descendente. No se trata de un pedido global en todos los canales. El punto final de grabación dedicado conserva el orden devuelto; las otras listas no establecen un orden seleccionable por el cliente.

Las respuestas de lectura pueden utilizar selectores de campos dispersos como `fields[channel]`, `fields[channelRecording]` y `fields[channelComment]`. Seleccione los nombres de las tablas de campos de la Sección 6. Los recursos `id` y `type` permanecen fuera de los atributos y la selección de campos no filtra `meta`.

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0&fields[channel]=name,state,boardId,isSubscribed&fields[channelRecording]=title,url,channelId,boardId,postId,sourceKey
```

Conserve los atributos de identificador necesarios para la siguiente operación. Pruebe los selectores de campos en una solicitud de lectura antes de usarlos en una solicitud de escritura.

### Leer información relacionada sin incluir

La expansión `include` solicitada **no es compatible** con ninguna operación de canal. Esto se aplica a ambos roles: las operaciones del alumno no expanden las rutas solicitadas y las propias operaciones no están disponibles en el contexto del administrador. No hay rutas de inclusión anidadas o polimórficas en esta familia.

Las grabaciones automáticas de `included` en GET/canales no significan que se admita un parámetro `include=recordings`. En primer lugar, realice la llamada de limpieza y, a continuación, recupere información adicional con el punto final adecuado.

**Paso 1: Canales de lectura sin incluir.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0
```

Este ejemplo abreviado muestra la asociación entre un canal y una grabación suministrada automáticamente:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0"
  },
  "data": [
    {
      "id": "410",
      "type": "channel",
      "attributes": {
        "name": "Product briefings",
        "boardId": 720,
        "state": "ACTIVE",
        "isSubscribed": false
      }
    }
  ],
  "included": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "url": "https://video.example.com/briefings/product-001.mp4",
        "channelId": 410,
        "boardId": 720,
        "postId": "93001",
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1"
      }
    }
  ],
  "meta": {
    "total": 1,
    "count": 1,
    "limit": 20,
    "offset": 0
  }
}
```

**Paso 2: Hacer coincidir recursos y campos de asociación.**

Buscar el canal en `data[]` por su `(type,id)`: `(channel,410)`. Buscar objetos de grabación en `included[]` por su propio `(type,id)`. Compare el valor numérico de la grabación `attributes.channelId` con el identificador de canal expresado como el mismo texto de identificador. No coincide por posición de matriz, sólo por `boardId` o por `id` sin `type`.

`boardId`, `postId`, `sourceKey` y `channelId` son atributos, no vinculación de relación. Un objeto `relationships` ausente no establece que el canal, la placa o la publicación correspondientes no existan.

**Paso 3: Recuperar una página de grabación dedicada.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
```

Lea los `data[].attributes.boardId`, `postId` y `sourceKey` de la grabación. Para ver más vídeos, avanza `offset`. Las grabaciones automáticas de la lista de canales no son una exportación de grabación completa.

**Paso 4: Recuperar estadísticas y discusión para esa publicación.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

Las estadísticas están en `meta`. Los comentarios están en `data[]`, cada uno con `type=channelComment`. Si es necesario resolver el ID de publicación, envíe la clave de origen de la grabación:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&sourceKey=d02b6598-349a-4d2f-a0c1-1953d8e4a0e1
```

Use `meta.postId` solo si se devuelve. Los recuentos cero sin un ID de publicación no son prueba de que una publicación real no tenga actividad.

**Paso 5: Recuperar un perfil de usuario solo cuando sea necesario y permitido.**

Los comentarios ya proporcionan `attributes.userName`, `initials` y `userId`. Si se necesita una búsqueda de perfil autorizada, use el id. de usuario devuelto con GET /users/{id}; use GET /user para el llamador. La adición de `include=user` a una llamada de canal no realiza esa búsqueda.

Todas las actividades de grabación mantienen el tipo de recurso `channelRecording`. `activityType` no es un tipo de recurso polimórfico ni un reemplazo para `type` en la coincidencia de recursos.

## Campo de recurso y referencia de relación

### Atributos de canal

La raíz `id` es una cadena y `type` es `channel`. Los siguientes nombres pertenecen a `attributes`.

| Campo | Valor JSON | Significado y manipulación |
| --- | --- | --- |
| name | Cadena | Nombre para mostrar del canal |
| descripción | Cadena | Descripción del canal; puede estar vacía |
| isSubscribed | Booleano | Si el llamador actual se suscribe |
| enabled | Booleano | Estado de configuración del canal asociado a la sincronización automática; no una prueba de visibilidad por sí misma |
| state | Cadena | Los canales enumerados tienen el estado ACTIVO |
| boardId | Entero | ID de tablero para discusión de vídeo; usar como boardId, no como ID de canal |
| recordingCount | Entero | Recuento que acompaña al conjunto de grabación recuperado; no utilizar como total garantizado de vídeo activo completo |
| newCount | Entero | Recuento de las nuevas actividades de registro suministradas; puede ser cero |
| deleteCount | Entero | Recuento de actividades de registro eliminadas suministradas; puede ser cero |
| summaryLabel | Cadena cuando está presente | No suministradas por estas respuestas; no lo requieren para la visualización |
| color | Cadena | Color del tema del canal, como un color hexadecimal |

### Registro de atributos

La raíz `id` es un identificador de recurso de grabación opaco, como `rec-410-a1111111-2222-4333-8444-555555555555`. `type` es `channelRecording`.

| Campo | Valor JSON | Significado y manipulación |
| --- | --- | --- |
| título | Cadena | Título del vídeo; se puede proporcionar un título alternativo |
| altavoz | Cadena | Texto de visualización del altavoz; puede estar vacía |
| etiqueta | Cadena | Texto de la categoría de vídeo; puede estar vacía |
| durationSeconds | Entero | Duración en segundos cuando se proporciona |
| url | Cadena | URL de reproducción; vacío para una grabación eliminada |
| el estado del objeto | Cadena | Estado del registro; el estado ausente se establece de forma predeterminada en ACTIVO; DELETED identifica la eliminación |
| isDeleted | Booleano | Si la grabación está marcada como eliminada |
| isNew | Booleano | Marcador de actividad; las páginas de grabación dedicadas utilizan false |
| activityType | Cadena | categoría de actividad ACTIVA, NUEVA o ELIMINADA; las páginas de grabación dedicadas utilizan ACTIVE |
| publishDateMs | Entero | Época milisegundos; puede volver a createdDateMs |
| createdDateMs | Entero | Epoch milisegundos cuando se suministra |
| channelId | Entero | ID del canal principal; asociar con el id. de cadena del recurso de canal |
| channelName | Cadena | Nombre para mostrar del canal principal |
| boardId | Entero | ID del foro de debate |
| sourceKey | Cadena | Clave de búsqueda de origen; utilizar con postStats si es necesario resolver un ID de publicación |
| postId | Cadena | ID de publicación para comentarios, estadísticas, Me gusta y vistas; puede estar vacía |
| recordingId | Cadena | Identificador de registro de origen; no intercambiable con el ID raíz o el postId |

Utilice el control numérico de 64 bits para milisegundos de época e ID de canal o placa numéricos. No los limite a una representación de marca de tiempo de 32 bits. Pueden omitirse las marcas de tiempo cero o no válidas; no traten la omisión como la época de Unix.

El conjunto de grabación automática puede contener listas de actividad superpuestas. Los recursos que comparten el mismo `(type,id)` mantienen su primera repetición proporcionada, por lo que `isNew` y `activityType` no son marcadores duraderos de entrada de cambios o de estado no leído. Inspect `isDeleted` y `url` antes de ofrecer reproducción.

### Atributos de comentario

`type` es `channelComment` y la raíz `id` es el identificador del comentario.

| Campo | Valor JSON | Significado y manipulación |
| --- | --- | --- |
| texto | Cadena | Texto del comentario; puede estar vacía |
| userId | Cadena | Id. de usuario del comentarista cuando se proporciona |
| userName | Cadena | Nombre para mostrar; se puede proporcionar una reserva genérica |
| iniciales | Cadena | Mostrar las iniciales; se puede proporcionar una reserva |
| dateCreated | Cadena | Fecha de creación del comentario cuando se proporciona |

### Relaciones y metadatos

Estos tres modelos de recursos no tienen campos de relación. No genere rutas de acceso `relationships.board`, `relationships.post` o `relationships.user` a partir de nombres de atributo.

`meta.viewedPosts` contiene objetos ordinarios con `postId` y `viewedAtMs`; no son recursos JSON:API con sus propios `type`/`id`. `meta.likedPostIds` es una lista de cadenas post-ID. Conserva esa distinción al hacer coincidir los atributos de grabación.

## Extremo 1

**GET /canales**

### Propósito

Lea los metadatos del canal y el estado de suscripción del alumno que ha iniciado sesión. La respuesta también puede contener recursos de grabación y recuentos de actividad suministrados automáticamente.

| Función | Disponibilidad | Ámbito de OAuth | Velocidad admitida | Incluir soporte |
| --- | --- | --- | --- | --- |
| Administración | Admitido | alumno:read | 15 solicitudes/minuto | Sin ampliación solicitada; los recursos de grabación se suministran automáticamente |
| Administrador | No admitido | No aplicable | No aplicable | Operación no disponible |

### Parámetros

| Parámetro | Ubicación | Obligatorio | Predeterminado | Valores y manipulación |
| --- | --- | --- | --- | --- |
| límite | Consulta | No | 100 | Número entero; corregido a 1-500 |
| offset | Consulta | No | 0 | Número entero; los valores negativos se convierten en 0 |
| fields[channel] | Consulta | No | Todos los atributos proporcionados | Nombres de campo de canal separados por comas de la Sección 6 |
| fields[channelRecording] | Consulta | No | Todos los atributos proporcionados | Nombres de campos de grabación separados por comas de la sección 6 |

### Solicitud y respuesta

Empieza con una llamada limpia. La segunda solicitud selecciona explícitamente la primera página.

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0
```

Respuesta 200 ilustrativa para la solicitud de paginación explícita:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0"
  },
  "data": [
    {
      "id": "410",
      "type": "channel",
      "attributes": {
        "name": "Product briefings",
        "description": "Recorded product briefings and knowledge-sharing sessions.",
        "isSubscribed": false,
        "enabled": true,
        "state": "ACTIVE",
        "boardId": 720,
        "recordingCount": 1,
        "newCount": 0,
        "deletedCount": 0,
        "color": "#1F7A69"
      }
    }
  ],
  "included": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "speaker": "Jordan Lee",
        "tag": "Product",
        "durationSeconds": 900,
        "url": "https://video.example.com/briefings/product-001.mp4",
        "status": "ACTIVE",
        "isDeleted": false,
        "isNew": false,
        "activityType": "ACTIVE",
        "publishedDateMs": 1767225600000,
        "createdDateMs": 1767139200000,
        "channelId": 410,
        "channelName": "Product briefings",
        "boardId": 720,
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1",
        "postId": "93001",
        "recordingId": "a1111111-2222-4333-8444-555555555555"
      }
    }
  ],
  "meta": {
    "total": 1,
    "count": 1,
    "limit": 20,
    "offset": 0
  }
}
```

Leer los Id. de canal de `data[].id`. Lea `boardId` del canal o sus atributos de grabación. Los valores de grabación `postId`, no sus ID de grabación raíz, son entradas para las operaciones de interacción de vídeo.

### Paginación, ordenación e información relacionada

Avanzar el plano `offset` por `meta.limit`; no hay ningún vínculo o cursor siguiente. Por ejemplo, después del desplazamiento 0 con el límite 20, solicite el desplazamiento 20. `meta.count` describe la página de ID de canal seleccionada y `meta.total` describe la lista de ID de canal activa.

No se admite ningún parámetro de ordenación o filtro. Use `isSubscribed` para generar una vista Suscrita a partir de los canales devueltos. La expansión de inclusión solicitada no es compatible con alumnos; el contexto del administrador no puede llamar a la operación. Consulte [el tutorial de llamada limpia](#read-related-information-without-include) para obtener una coincidencia automática de recursos incluidos.

### Errores y advertencias

| Condición | HTTP / mensaje | Recuperación |
| --- | --- | --- |
| Contexto de token incorrecto | 401; Acceso no autorizado | [Autenticación y función](#authentication-and-role) |
| Entrada numérica o de paginación no válida | 400 | [Paginación y entrada numérica](#paging-and-numeric-input) |
| Selección de campo no válida | 400; Clave/valor de campo incorrecto | [Selección de campos](#field-selection) |
| No se puede recuperar la información del canal | 503; Servicio no disponible | [Servicio no disponible](#service-unavailable) |

Una página de canal vacía tiene `data: []`. Se puede devolver un canal activo con `enabled: false`; ese campo no es una prueba de visibilidad independiente.

El juego de grabación automática se solicita como una página inicial de 100 grabaciones ordinarias por canal, más las listas de actividades suministradas. La información de grabación/actividad puede estar incompleta mientras la solicitud del canal se realiza correctamente. Use el extremo de grabación dedicado para páginas de vídeo sucesivas y no interprete `recordingCount` como un total garantizado de vídeo activo completo.

## Extremo 2

**GET /canales/me gusta**

### Propósito

Recupere los ID de publicación aprobados por el alumno que ha iniciado sesión. Utilice estos ID con los metadatos de grabación disponibles para crear una vista Vinculada.

| Función | Disponibilidad | Ámbito de OAuth | Velocidad admitida | Incluir soporte |
| --- | --- | --- | --- | --- |
| Administración | Admitido | alumno:read | 15 solicitudes/minuto | No admitido |
| Administrador | No admitido | No aplicable | No aplicable | Operación no disponible |

### Parámetros

| Parámetro | Ubicación | Obligatorio | Predeterminado | Valores y manipulación |
| --- | --- | --- | --- | --- |
| límite | Consulta | No | 200 | Número entero; corregido a 1-500 |
| offset | Consulta | No | 0 | Número entero; los valores negativos se convierten en 0 |

### Solicitud y respuesta

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/liked?limit=20&offset=0
```

Respuesta ilustrativa 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/liked?limit=20&offset=0"
  },
  "meta": {
    "likedPostIds": ["93001"],
    "total": 1
  }
}
```

Lea `meta.likedPostIds`, no `data[].id`. Haga coincidir esas cadenas con `attributes.postId` en los recursos de grabación obtenidos de GET /channels/{id}/recordings o suministrados automáticamente con GET /channels.

### Paginación, ordenación e información relacionada

Avanzar el desplazamiento sin formato por el límite de solicitudes aplicado. No hay `meta.limit` o vínculo siguiente en esta respuesta. `meta.total` describe la lista completa de Id. de publicación de vínculos antes de seleccionar esta página.

No se admite la ordenación, el filtro de ID ni la expansión de inclusión. La respuesta no contiene títulos de vídeo, direcciones URL ni una relación de publicación JSON:API. Recupere las grabaciones disponibles por separado y compare sus ID de publicación.

### Errores y advertencias

| Condición | HTTP / mensaje | Recuperación |
| --- | --- | --- |
| Contexto de token incorrecto | 401; Acceso no autorizado | [Autenticación y función](#authentication-and-role) |
| Entrada numérica o de paginación no válida | 400 | [Paginación y entrada numérica](#paging-and-numeric-input) |
| Selección de campo no válida | 400; Clave/valor de campo incorrecto | [Selección de campos](#field-selection) |
| La solicitud no se puede completar | 400; Error genérico. Compruebe sus datos. | [Errores de solicitud genéricos](#generic-request-errors) |

La lista de ID de publicación de favoritos no está restringida a las publicaciones de grabación de canal. No es una comprobación de eliminación o visibilidad, y un ID de la lista no autoriza el acceso a su publicación. Mostrar solo las grabaciones coincidentes disponibles en el flujo de trabajo de canal del alumno. Una lista vacía está representada por `meta.likedPostIds: []` y `meta.total: 0`, mientras que `data` sigue siendo NULL.

## Extremo 3

**GET /canales/vistos**

### Propósito

Recupere las marcas de tiempo de vista de registro y publicación asociadas al alumno que ha iniciado sesión. Asocie cada ID de publicación a los metadatos de grabación disponibles para presentar la interacción de vídeo anterior.

| Función | Disponibilidad | Ámbito de OAuth | Velocidad admitida | Incluir soporte |
| --- | --- | --- | --- | --- |
| Administración | Admitido | alumno:read | 15 solicitudes/minuto | No admitido |
| Administrador | No admitido | No aplicable | No aplicable | Operación no disponible |

### Parámetros

| Parámetro | Ubicación | Obligatorio | Predeterminado | Valores y manipulación |
| --- | --- | --- | --- | --- |
| límite | Consulta | No | 200 | Número entero; corregido a 1-500 |
| offset | Consulta | No | 0 | Número entero; los valores negativos se convierten en 0 |

### Solicitud y respuesta

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/viewed?limit=20&offset=0
```

Respuesta ilustrativa 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/viewed?limit=20&offset=0"
  },
  "meta": {
    "viewedPosts": [
      {
        "postId": "93001",
        "viewedAtMs": 1767867300000
      }
    ],
    "total": 1
  }
}
```

`meta.viewedPosts` contiene objetos ordinarios, no recursos JSON:API. Lea cada `postId` y `viewedAtMs`; la marca de tiempo es de época en milisegundos. Obtenga los metadatos del vídeo coincidente de GET /channels/{id}/recordings y compare `attributes.postId`.

### Paginación, ordenación e información relacionada

Avanzar el desplazamiento sin formato por el límite de solicitudes aplicado. No hay ningún orden seleccionado por el siguiente vínculo, cursor o llamador. No se admite la expansión de inclusión en el contexto del alumno; el contexto del administrador no puede llamar a la operación. La lista de vistas no expande el perfil de publicación, canal o alumno.

### Errores y advertencias

| Condición | HTTP / mensaje | Recuperación |
| --- | --- | --- |
| Contexto de token incorrecto | 401; Acceso no autorizado | [Autenticación y función](#authentication-and-role) |
| Entrada numérica o de paginación no válida | 400 | [Paginación y entrada numérica](#paging-and-numeric-input) |
| Selección de campo no válida | 400; Clave/valor de campo incorrecto | [Selección de campos](#field-selection) |
| No se puede recuperar la información de la vista | 400; Error genérico. Compruebe sus datos. | [Errores de solicitud genéricos](#generic-request-errors) |

Una marca de tiempo de publicación visualizada no es una duración de inspección, un porcentaje de finalización o un grado. Manténgalo separado de los informes de progreso formales. Después de POST /channels/{id}/view, lea esta lista para confirmar la información de vista de la publicación de destino; no confíe únicamente en el estado de POST.

## Extremo 4

**GET /canales/{id}/comentarios**

### Propósito

Recupere los primeros 20 comentarios de una publicación de grabación, con información de presentación del comentarista cuando esté disponible.

| Función | Disponibilidad | Ámbito de OAuth | Velocidad admitida | Incluir soporte |
| --- | --- | --- | --- | --- |
| Administración | Admitido | alumno:read | 15 solicitudes/minuto | No admitido |
| Administrador | No admitido | No aplicable | No aplicable | Operación no disponible |

### Parámetros

| Parámetro | Ubicación | Obligatorio | Predeterminado | Valores y manipulación |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Ninguno | Id. de canal de los datos de GET /canales[].id. No se utiliza para seleccionar el vídeo: `boardId` y `postId` hacen eso, y la API no comprueba que pertenecen a este canal |
| boardId | Consulta | No; enviar para la publicación de destino | Cadena vacía | Atributos de grabación coincidentes.boardId |
| postId | Consulta | No; enviar para la publicación de destino | Cadena vacía | Atributos de grabación coincidentes.postId; no registrar datos.id |
| fields[channelComment] | Consulta | No | Todos los atributos proporcionados | Comentar los nombres de campo de la Sección 6 |

Obtenga el par placa/publicación de GET /channels/{id}/recordings para el canal seleccionado. Aunque los parámetros de la consulta tienen valores predeterminados vacíos, estos valores predeterminados no identifican la discusión en vídeo que desea mostrar.

### Solicitud y respuesta

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

Respuesta ilustrativa 200:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001"
  },
  "data": [
    {
      "id": "61001",
      "type": "channelComment",
      "attributes": {
        "text": "The rollout checklist was useful. Thank you.",
        "userId": "48213",
        "userName": "Jordan Lee",
        "initials": "JL",
        "dateCreated": "2026-01-08T10:15:00.000Z"
      }
    }
  ]
}
```

Lea `data[].attributes.text` para mostrar y `data[].id` para identificar el comentario. El comentarista `userId` se puede usar con una búsqueda autorizada /users/{id} si se necesita más información de perfil; prefiera los campos de visualización proporcionados cuando sean suficientes.

### Paginación, ordenación e información relacionada

Esta operación recupera una primera página fija de 20 comentarios en el desplazamiento 0. No tiene compatibilidad con límite expuesto, desplazamiento, ordenación, vínculo siguiente o cursor. Al agregar un desplazamiento o límite sin formato no se recuperan páginas de comentarios posteriores.

No hay relaciones de comentarios ni rutas de inclusión admitidas. Un Id. de usuario dentro de atributos no es `relationships.user.data` y al agregar include=user no se recupera un perfil de usuario.

### Errores y advertencias

| Condición | HTTP / mensaje | Recuperación |
| --- | --- | --- |
| Contexto de token incorrecto | 401; Acceso no autorizado | [Autenticación y función](#authentication-and-role) |
| Selección de campo no válida | 400; Clave/valor de campo incorrecto | [Selección de campos](#field-selection) |
| La solicitud no se puede completar | 400; Error genérico. Compruebe sus datos. | [Errores de solicitud genéricos](#generic-request-errors) |

Los nombres para mostrar y las iniciales pueden utilizar suplencias genéricas. También se puede producir una matriz de comentarios vacía cuando la información de comentarios no se puede interpretar. Compruebe el debate del mismo vídeo en la interfaz del alumno antes de concluir que no tiene comentarios.

El ID de ruta de canal no sustituye al par placa/publicación del vídeo. Mantenga todos los identificadores asociados con la misma grabación devuelta y no considere un ID de ruta como permiso para acceder a una publicación arbitraria.

## Extremo 5

**POST /channels/{id}/comments**

### Propósito

Añada un comentario a una publicación de grabación como alumno que ha iniciado sesión. Esta es la única operación de cuerpo JSON de la familia.

| Función | Disponibilidad | Ámbito de OAuth | Velocidad admitida | Incluir soporte |
| --- | --- | --- | --- | --- |
| Administración | Admitido | alumno:write | 15 solicitudes/minuto | No admitido |
| Administrador | No admitido | No aplicable | No aplicable | Operación no disponible |

Las solicitudes de confirmación de lectura también requieren el alumno :read. Una creación correcta devuelve **201 Created**, sin un recurso de comentario recién creado en la respuesta.

### Antes de enviar

1. **Administrador de integración:** confirma que la aplicación tiene alumno:write, más alumno:read para las llamadas de detección y confirmación.
2. **Administrador:** asegúrese de que el canal deseado esté visible, de que su origen supere **Prueba ahora** y de que el vídeo esté disponible para el alumno que realiza la prueba.
3. **Alumno:** abre el vídeo deseado y su sección **Iniciar discusión** para confirmar el contexto de discusión adecuado.
4. Recupere el ID de canal de GET /channels y su par de placa/publicación coincidente de GET /channels/{id}/recordings.
5. Reemplace el canal de muestra 410, tablero 720, post 93001 y el texto de ejemplo. Los identificadores de muestra no identifican los registros de su cuenta.

### Parámetros y cuerpo

| Parámetro o campo | Ubicación | Obligatorio | Predeterminado | Valores y manipulación |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Ninguno | ID de canal de GET/canales. No se utiliza para seleccionar la publicación: `boardId` y `postId` hacen eso, y la API no comprueba que pertenecen a este canal |
| boardId | Consulta | No; enviar para la publicación de destino | Cadena vacía | Atributos de grabación coincidentes.boardId |
| postId | Consulta | No; enviar para la publicación de destino | Cadena vacía | Atributos de grabación coincidentes.postId |
| texto | Cuerpo JSON, nivel superior | Sí para un comentario válido | Ninguno | Cadena de comentario no en blanco; espacio en blanco circundante se recorta |

No coloque texto bajo `data.attributes`. Los demás campos del cuerpo se omiten y no se selecciona un alumno o publicación diferente. Enviar una cadena JSON, no un valor nulo, un número, un valor booleano, una matriz o un objeto: los valores se pueden convertir en texto en lugar de rechazarlos por su tipo JSON.

### Método y trazado

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
Content-Type: application/json
Accept: application/vnd.api+json;charset=UTF-8
```

### Cuerpo de JSON listo para pegar

```json
{
  "text": "The rollout checklist was useful. Thank you."
}
```

Este objeto JSON plano es el organismo de solicitud pública completo. No necesita un contenedor de tipo, ID o relaciones.

### Respuesta y confirmación

Respuesta ilustrativa **201 Created**:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001"
  }
}
```

1. Solicita GET/canales/410/comentarios con el mismo boardId y postId, utilizando el mismo alumno.
2. Busque el nuevo texto y su información de comentario. Los identificadores de comentarios proceden de `data[].id` en esa lectura, no de la respuesta del POST.
3. Si el comentario no está en las primeras 20 entradas, inspeccione la sección **Iniciar discusión** del vídeo en la interfaz del alumno. No publique un duplicado simplemente porque la primera página de API fija no lo mostrara.
4. Después de un error de tiempo de espera o respuesta, compruebe la discusión antes de volver a intentarlo.

### Paginación, ordenación, errores y advertencias

La creación no tiene paginación, ordenación ni expansión de inclusión. La operación no está disponible en el contexto del administrador.

| Condición | HTTP / mensaje | Recuperación |
| --- | --- | --- |
| Falta texto o solo espacio en blanco | 400; Solicitud incorrecta. Comprobar URL, parámetros y encabezados; source.info: Se requiere texto de comentario | [Texto de comentario](#comment-text) |
| Cuerpo JSON mal formado | 400; Formato no válido proporcionado para atributos/cuerpo; compruebe su carga útil de entrada | [cuerpo de JSON](#json-body) |
| Tipo de contenido incorrecto | 400; Tipos de medios no compatibles | [Tipos de medios](#media-types) |
| Contexto de token incorrecto | 401; Acceso no autorizado | [Autenticación y función](#authentication-and-role) |
| Selección de campo de respuesta no válida | 400; Clave/valor de campo incorrecto | [Selección de campos](#field-selection) |
| No se puede completar la solicitud de comentario | 400; Error genérico. Compruebe sus datos. | [Errores de solicitud genéricos](#generic-request-errors) |

Un cuerpo que falta o un cuerpo sin texto de nivel superior no pueden crear un comentario válido. Los errores opcionales de los campos de respuesta pueden producirse después de enviar un comentario, por lo que debe realizar siempre una comprobación de resultados antes de realizar otro intento.

## Extremo 6

**GET /channels/{id}/postStats**

### Propósito

Recupere el Me gusta de una publicación de grabación, la vista y los comentarios cuentan, además de si al alumno actual le ha gustado. También puede utilizar una clave de origen para obtener un identificador de publicación que falta.

| Función | Disponibilidad | Ámbito de OAuth | Velocidad admitida | Incluir soporte |
| --- | --- | --- | --- | --- |
| Administración | Admitido | alumno:read | 15 solicitudes/minuto | No admitido |
| Administrador | No admitido | No aplicable | No aplicable | Operación no disponible |

### Parámetros

| Parámetro | Ubicación | Obligatorio | Predeterminado | Valores y manipulación |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Ninguno | ID de canal de GET/canales. No se utiliza para seleccionar la publicación: `boardId` y `postId` (o `sourceKey`) hacen eso, y la API no comprueba que pertenecen a este canal |
| boardId | Consulta | No; enviar para una búsqueda útil | Cadena vacía | Atributos de grabación coincidentes.boardId |
| postId | Consulta | No | Cadena vacía | Atributos de grabación coincidentes.postId; tiene prioridad sobre sourceKey |
| sourceKey | Consulta | No | Cadena vacía | Atributos de grabación coincidentes.sourceKey; se utiliza con boardId cuando postId está ausente o vacío |

Envíe boardId con el ID de publicación o la clave de origen de la grabación seleccionada. Si se proporciona postId, sourceKey no lo reemplaza.

### Solicitudes y respuesta

Utilice el ID de publicación cuando esté disponible:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
```

Utilice la clave de origen cuando deba resolverse un ID de publicación:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&sourceKey=d02b6598-349a-4d2f-a0c1-1953d8e4a0e1
```

Respuesta ilustrativa 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001"
  },
  "meta": {
    "likeCount": 3,
    "viewCount": 12,
    "commentCount": 1,
    "isLiked": false,
    "postId": "93001"
  }
}
```

Leer estadísticas de `meta`, no de atributos de recurso. La respuesta de búsqueda de clave de origen puede contener `meta.postId`; use ese ID devuelto con el tablero para obtener comentarios y reacciones.

### Falta información de búsqueda

Cuando no hay ningún id. de publicación disponible o la búsqueda de clave de origen no resuelve uno, la respuesta puede ser 200 con recuentos cero e isLiked=false, sin `meta.postId`. Este resultado abreviado muestra este caso:

```json
{
  "data": null,
  "meta": {
    "likeCount": 0,
    "viewCount": 0,
    "commentCount": 0,
    "isLiked": false
  }
}
```

No infiera de este resultado que una publicación real y accesible no tiene actividad. Recupere de nuevo los identificadores de la grabación y confirme el vídeo deseado en la interfaz del alumno antes de enviar una grabación.

### Paginación, ordenación, información relacionada y errores

Las estadísticas son un único resultado de metadatos, sin paginación, ordenación o expansión de inclusión. No hay ningún recurso de publicación relacionado en la ruta de acceso de relación polimórfica incluida.

| Condición | HTTP / mensaje | Recuperación |
| --- | --- | --- |
| Contexto de token incorrecto | 401; Acceso no autorizado | [Autenticación y función](#authentication-and-role) |
| Selección de campo no válida | 400; Clave/valor de campo incorrecto | [Selección de campos](#field-selection) |
| No se pueden recuperar estadísticas | 503; Servicio no disponible | [Servicio no disponible](#service-unavailable) |

Un Id. de ruta de acceso de canal no realiza la búsqueda de publicaciones por sí mismo. Mantenga el par tablero/publicación coincidente y use `meta.isLiked` con el mismo alumno al confirmar una votación favorable o su eliminación.

## Extremo 7

GET /channels/{id}/recordings

### Propósito

Recuperar una página de metadatos de grabación para el canal seleccionado. Utilice este punto final para páginas de vídeo sucesivas en lugar de tratar las grabaciones automáticas de listas de canales como una exportación completa.

| Función | Disponibilidad | Ámbito de OAuth | Velocidad admitida | Incluir soporte |
| --- | --- | --- | --- | --- |
| Administración | Admitido | alumno:read | 15 solicitudes/minuto | No admitido |
| Administrador | No admitido | No aplicable | No aplicable | Operación no disponible |

### Parámetros

| Parámetro | Ubicación | Obligatorio | Predeterminado | Valores y manipulación |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Ninguno | ID de canal de los datos de GET/canales[].id |
| límite | Consulta | No | 20 | Número entero; corregido a 1-500 |
| offset | Consulta | No | 0 | Número entero; los valores negativos se convierten en 0 |
| fields[channelRecording] | Consulta | No | Todos los atributos proporcionados | registrar los nombres de campo de la sección 6; conservar los ID necesarios para la interacción |

### Solicitud y respuesta

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
```

Respuesta ilustrativa 200:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0"
  },
  "data": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "speaker": "Jordan Lee",
        "tag": "Product",
        "durationSeconds": 900,
        "url": "https://video.example.com/briefings/product-001.mp4",
        "status": "ACTIVE",
        "isDeleted": false,
        "isNew": false,
        "activityType": "ACTIVE",
        "publishedDateMs": 1767225600000,
        "createdDateMs": 1767139200000,
        "channelId": 410,
        "channelName": "Product briefings",
        "boardId": 720,
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1",
        "postId": "93001",
        "recordingId": "a1111111-2222-4333-8444-555555555555"
      }
    }
  ],
  "meta": {
    "total": 1,
    "limit": 20,
    "offset": 0
  }
}
```

Use `attributes.postId` y `boardId` para la discusión y las reacciones del vídeo. Use `sourceKey` con postStats si el id. de publicación está vacío. No utilice el ID de grabación raíz como ID de publicación o ID de canal.

### Paginación, ordenación e información relacionada

Avanzar el desplazamiento sin formato en `meta.limit`. No hay ningún vínculo o cursor siguiente. El `meta.total` notificado puede recuperar el tamaño de la página de grabación actual, por lo que no utilice ese valor de reserva como recuento de vídeo completo.

No se ha solicitado ninguna ordenación ni expansión de inclusión. El extremo conserva el orden de grabación devuelto y proporciona recursos de registro en `data[]`, no en relaciones de tablero, publicación o usuario expandidas. Utilice los puntos finales de estadísticas/comentarios independientes con los identificadores de la grabación.

### Errores y advertencias

| Condición | HTTP / mensaje | Recuperación |
| --- | --- | --- |
| Contexto de token incorrecto | 401; Acceso no autorizado | [Autenticación y función](#authentication-and-role) |
| Entrada numérica o de paginación no válida | 400 | [Paginación y entrada numérica](#paging-and-numeric-input) |
| Selección de campo no válida | 400; Clave/valor de campo incorrecto | [Selección de campos](#field-selection) |
| No se puede recuperar información de canal o grabación | 503; Servicio no disponible | [Servicio no disponible](#service-unavailable) |

Una página vacía devuelve `data: []`. Un 503 no es prueba de que no exista un canal; vuelva a obtener el ID de canal e inspeccione su configuración antes de llegar a esa conclusión.

Las páginas de grabación dedicadas usan `isNew=false` y `activityType=ACTIVE`. Inspect `status`, `isDeleted` y la URL de reproducción por separado. Las grabaciones eliminadas tienen una dirección URL vacía; no ofrecen reproducción para ellos. Las marcas de tiempo de milisegundos requieren un control numérico de 64 bits.

## Extremo 8

**POST /canales/{id}/suscripción**

### Propósito

Suscribir al alumno que ha iniciado sesión a un canal. Esto no cambia la definición del canal ni la suscripción de otro alumno.

| Función | Disponibilidad | Ámbito de OAuth | Velocidad admitida | Incluir soporte |
| --- | --- | --- | --- | --- |
| Administración | Admitido | alumno:write | 15 solicitudes/minuto | No admitido |
| Administrador | No admitido | No aplicable | No aplicable | Operación no disponible |

### Antes de enviar

1. **Administrador de integración:** confirma al alumno:write; las solicitudes de detección y de devolución de lectura también necesitan el alumno :read.
2. **Administrador:** prepare un canal visible y confirme su disponibilidad de origen/vídeo en la interfaz Channels.
3. **Alumno:** selecciona el canal deseado entre GET y canales. Reemplace el ejemplo 410 por su `data[].id` y use el mismo alumno para la escritura y la confirmación.

### Parámetros y solicitud

| Parámetro | Ubicación | Obligatorio | Predeterminado | Valores y manipulación |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Ninguno | ID de canal de los datos de GET/canales[].id |

**Ningún cuerpo.** No se requieren parámetros de consulta.

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription
```

Respuesta ilustrativa 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription"
  },
  "meta": {
    "channel_id": "410"
  }
}
```

La clave devuelta es `meta.channel_id`, con un carácter de subrayado. Identifica el canal de destino, no un recurso de suscripción o un nuevo ID de usuario.

### Confirme el resultado

1. Vuelva a leer GET/canales con el mismo alumno, paginando según sea necesario para localizar el destino `data[].id`.
2. Confirme `attributes.isSubscribed=true` en ese canal.
3. En la interfaz del alumno, compruebe **Canales suscritos** para el canal.
4. Después de agotarse el tiempo de espera o producirse un error, realice esta lectura de vuelta antes de realizar otra solicitud de suscripción.

### Paginación, ordenación, información relacionada y errores

La escritura no tiene paginación, ordenación ni expansión de inclusión. La respuesta proporciona `data:null` y metadatos, no un objeto de suscripción relacionado. El acceso de administrador no es compatible.

| Condición | HTTP / mensaje | Recuperación |
| --- | --- | --- |
| Contexto de token incorrecto o acceso denegado | 401; Acceso no autorizado | [Autenticación y función](#authentication-and-role) |
| Selección de campo de respuesta no válida | 400; Clave/valor de campo incorrecto | [Selección de campos](#field-selection) |
| Solicitud rechazada | 400; usar el título y la información devueltos | [Errores de solicitud genéricos](#generic-request-errors) |
| Error de procesamiento de solicitud | 500; Error interno | [Errores de solicitud genéricos](#generic-request-errors) |
| Servicio no disponible | 503; Servicio no disponible | [Servicio no disponible](#service-unavailable) |

No añada un ID de usuario de destino o un cuerpo de JSON para suscribirse a otra persona. Una confirmación de metadatos no es el campo de estado de suscripción actual; confirme el estado a través del canal leído.

## Extremo 9

**DELETE /canales/{id}/suscripción**

### Propósito

Eliminar la suscripción del alumno que ha iniciado sesión a un canal. Se trata de una acción de cancelación de suscripción, no de eliminación del canal.

| Función | Disponibilidad | Ámbito de OAuth | Velocidad admitida | Incluir soporte |
| --- | --- | --- | --- | --- |
| Administración | Admitido | alumno:write | 15 solicitudes/minuto | No admitido |
| Administrador | No admitido | No aplicable | No aplicable | Operación no disponible |

### Antes de enviar

1. **Administrador de integración:** confirma al alumno:write y al alumno:read para el flujo de trabajo de lectura revertida.
2. **Alumno:** busca el canal deseado en GET/canales e inspecciona `isSubscribed`. Reemplace la muestra 410 por el ID de canal devuelto.
3. Utiliza el mismo alumno para la cancelación de la suscripción y la confirmación. Los controles de administración de canales del administrador son independientes de esta acción de suscripción personal.

### Parámetros y solicitud

| Parámetro | Ubicación | Obligatorio | Predeterminado | Valores y manipulación |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Ninguno | ID de canal de los datos de GET/canales[].id |

**Ningún cuerpo.** No se requieren parámetros de consulta.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription
```

Respuesta ilustrativa **200**, no 204:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription"
  },
  "meta": {
    "channel_id": "410"
  }
}
```

### Confirme el resultado

1. Vuelva a leer los GET/canales y localice el mismo canal, paginando si es necesario.
2. Confirmar `attributes.isSubscribed=false`.
3. En la interfaz del alumno, confirme que el canal ya no aparece en **Suscrito**; la exploración de canales disponibles es independiente de la suscripción.
4. Si la solicitud ha agotado el tiempo de espera o ha devuelto un error, compruebe el estado antes de volver a enviarlo.

### Paginación, ordenación, información relacionada y errores

No hay paginación, ordenación ni expansión de inclusión. La operación no está disponible en el contexto del administrador. El resultado son metadatos en lugar de un recurso de canal eliminado.

| Condición | HTTP / mensaje | Recuperación |
| --- | --- | --- |
| Contexto de token incorrecto o acceso denegado | 401; Acceso no autorizado | [Autenticación y función](#authentication-and-role) |
| Selección de campo de respuesta no válida | 400; Clave/valor de campo incorrecto | [Selección de campos](#field-selection) |
| Solicitud rechazada | 400; usar el título y la información devueltos | [Errores de solicitud genéricos](#generic-request-errors) |
| Error de procesamiento de solicitud | 500; Error interno | [Errores de solicitud genéricos](#generic-request-errors) |
| Servicio no disponible | 503; Servicio no disponible | [Servicio no disponible](#service-unavailable) |

No interprete la cancelación de la suscripción como un cambio de configuración de canal o suponga que su respuesta contiene un atributo `isSubscribed` actualizado.

## Extremo 10

**POST /channels/{id}/upvote**

### Propósito

Añada los elementos del alumno que ha iniciado sesión como a la publicación de grabación seleccionada.

| Función | Disponibilidad | Ámbito de OAuth | Velocidad admitida | Incluir soporte |
| --- | --- | --- | --- | --- |
| Administración | Admitido | alumno:write | 15 solicitudes/minuto | No admitido |
| Administrador | No admitido | No aplicable | No aplicable | Operación no disponible |

### Antes de enviar

1. **Administrador de integración:** confirma al alumno:write; las llamadas de detección y confirmación necesitan un alumno:read.
2. **El administrador:** confirma que el canal deseado está visible y que su origen de vídeo está disponible.
3. **Alumno:** selecciona un vídeo que se pueda abrir en la experiencia de canales. Obtenga su ID de canal de GET /channels y su par placa/publicación de GET /channels/{id}/recordings.
4. Reemplace el canal 410, la placa 720 y el post 93001 por los valores coincidentes de su cuenta de prueba. No utilice el ID de recurso de registro en postId.

### Parámetros y solicitud

| Parámetro | Ubicación | Obligatorio | Predeterminado | Valores y manipulación |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Ninguno | ID de canal de GET/canales. No se utiliza para seleccionar la publicación: `boardId` y `postId` hacen eso, y la API no comprueba que pertenecen a este canal |
| boardId | Consulta | Sí | Ninguno | Atributos de grabación coincidentes.boardId |
| postId | Consulta | Sí | Ninguno | Atributos de grabación coincidentes.postId; resolver mediante postStats si es necesario |

**Ningún cuerpo.** Envía ambos parámetros de consulta con identificadores reales.

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001
```

Respuesta ilustrativa 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001"
  }
}
```

### Confirme el resultado

1. Solicita GET /channels/410/postStats con boardId=720 y postId=93001, utilizando tus identificadores de sustitución y el mismo alumno.
2. Confirmar `meta.isLiked=true`. La respuesta del POST no contiene por sí misma ese estado.
3. Si lo desea, lea GET /canales/favoritos, realice la paginación si es necesario y busque el id. de publicación en `meta.likedPostIds`.
4. En la interfaz del alumno, compruebe el control **Me gusta** del vídeo o la entrada correspondiente en **Me gusta**.
5. Después de un error o tiempo de espera, confirme el estado actual antes de volver a intentar lo mismo.

### Paginación, ordenación, información relacionada y errores

La escritura no tiene paginación, ordenación ni expansión de inclusión. Ni una publicación ni una grabación se expanden en la respuesta. El contexto de administrador no es compatible.

| Condición | HTTP / mensaje | Recuperación |
| --- | --- | --- |
| Falta un parámetro de consulta obligatorio | 400; Falta parámetro; source.info nombres boardId o postId | [Faltan parámetros de consulta](#missing-query-parameters) |
| Contexto de token incorrecto | 401; Acceso no autorizado | [Autenticación y función](#authentication-and-role) |
| Selección de campo de respuesta no válida | 400; Clave/valor de campo incorrecto | [Selección de campos](#field-selection) |
| La solicitud de voto favorable no se puede completar | 400; Error genérico. Compruebe sus datos. | [Errores de solicitud genéricos](#generic-request-errors) |

La publicación de destino la selecciona el par tablero/publicación, no solo la ruta del canal. Un ID de publicación enumerado no es una concesión de acceso. No utilice un cambio global de recuento similar solo para confirmar el estado del llamador; usar `isLiked` con el mismo alumno.

## Extremo 11

**DELETE /channels/{id}/upvote**

### Propósito

Eliminar el inicio de sesión del alumno de una publicación de grabación. Esto no elimina la publicación, grabación ni canal.

| Función | Disponibilidad | Ámbito de OAuth | Velocidad admitida | Incluir soporte |
| --- | --- | --- | --- | --- |
| Administración | Admitido | alumno:write | 15 solicitudes/minuto | No admitido |
| Administrador | No admitido | No aplicable | No aplicable | Operación no disponible |

### Antes de enviar

1. **Administrador de integración:** confirma al alumno:write y al alumno:read para el flujo de trabajo de detección y confirmación.
2. **Alumno:** identifica el canal y la grabación seleccionados. Obtenga el ID de canal, boardId y postId coincidentes de las lecturas de canal/grabación; inspeccione postStats si se necesita el estado similar actual.
3. Reemplace el canal de muestra 410, tablero 720 y post 93001. Utilice el mismo alumno para la eliminación y la lectura.

### Parámetros y solicitud

| Parámetro | Ubicación | Obligatorio | Predeterminado | Valores y manipulación |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Ninguno | ID de canal de GET/canales. No se utiliza para seleccionar la publicación: `boardId` y `postId` hacen eso, y la API no comprueba que pertenecen a este canal |
| boardId | Consulta | Sí | Ninguno | Atributos de grabación coincidentes.boardId |
| postId | Consulta | Sí | Ninguno | Atributos de grabación coincidentes.postId |

**Ningún cuerpo.** Ambos parámetros de consulta son obligatorios.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001
```

Respuesta ilustrativa **200**, no 204:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001"
  }
}
```

### Confirme el resultado

1. Lea postStats para el mismo par tablero/post y alumno; confirmar `meta.isLiked=false`.
2. Si utiliza la lista de publicaciones vinculadas, haga clic en la página GET/canales/favoritos y confirme que la publicación de destino ya no está en `meta.likedPostIds`.
3. Compruebe el control **Like** del vídeo en la interfaz del alumno. No inferir el éxito únicamente de los cambios en el recuento global como.
4. Después de un error o tiempo de espera, compruebe el estado antes de volver a intentarlo.

### Paginación, ordenación, información relacionada y errores

No hay paginación, ordenación ni expansión de inclusión. La respuesta no proporciona ningún recurso eliminado ni actualizado con el estado. El acceso de administrador no es compatible.

| Condición | HTTP / mensaje | Recuperación |
| --- | --- | --- |
| Falta un parámetro de consulta obligatorio | 400; Falta parámetro; source.info nombres boardId o postId | [Faltan parámetros de consulta](#missing-query-parameters) |
| Contexto de token incorrecto | 401; Acceso no autorizado | [Autenticación y función](#authentication-and-role) |
| Selección de campo de respuesta no válida | 400; Clave/valor de campo incorrecto | [Selección de campos](#field-selection) |
| No se puede completar la eliminación del voto favorable | 400; Error genérico. Compruebe sus datos. | [Errores de solicitud genéricos](#generic-request-errors) |

Un ID de ruta de canal no reemplaza el par de tablero/postes coincidente. Conserve esos identificadores de la grabación seleccionada y no envíe un cuerpo de JSON para elegir otro alumno de destino.

## Extremo 12

**POST /channels/{id}/view**

### Propósito

Envíe una vista de publicación de grabación para el alumno que ha iniciado sesión. El evento utiliza la hora actual del alumno y del servidor; no acepta una marca de tiempo o una calificación de vista seleccionada por el cliente.

| Función | Disponibilidad | Ámbito de OAuth | Velocidad admitida | Incluir soporte |
| --- | --- | --- | --- | --- |
| Administración | Admitido | alumno:write | 15 solicitudes/minuto | No admitido |
| Administrador | No admitido | No aplicable | No aplicable | Operación no disponible |

### Antes de enviar

1. **Administrador de integración:** confirma al alumno:write y al alumno:read para la detección de identificadores y la devolución de lectura.
2. **Administrador:** confirma la visibilidad del canal, el origen y el vídeo deseado a través de la interfaz de canales y **Prueba ahora**.
3. **Alumno:** obtiene el ID de canal de GET /channels y el boardId y postId de la grabación seleccionada de GET /channels/{id}/recordings. Reemplace la muestra 410, 720 y 93001.
4. Envíe una vista para obtener una interacción de vista de vídeo real en el flujo de trabajo de alumno aprobado, en lugar de para cada solicitud de lista de canales. Si necesita una comparación de antes/después, lea primero la entrada visualizada/posterior existente del alumno.

### Parámetros y solicitud

| Parámetro | Ubicación | Obligatorio | Predeterminado | Valores y manipulación |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | Ninguno | ID de canal de GET/canales. No se utiliza para seleccionar la publicación: `boardId` y `postId` hacen eso, y la API no comprueba que pertenecen a este canal |
| boardId | Consulta | No; necesario para solicitar el seguimiento | Cadena vacía | Atributos de grabación coincidentes.boardId |
| postId | Consulta | No; necesario para solicitar el seguimiento | Cadena vacía | Atributos de grabación coincidentes.postId |

**Ningún cuerpo. Enviar boardId y postId.** Una solicitud sin ningún valor puede devolver 200 sin grabar una vista.

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/view?boardId=720&postId=93001
```

Respuesta ilustrativa 200:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/view?boardId=720&postId=93001"
  }
}
```

### Confirme el resultado

1. Lee los GET/canales/visualizados con el mismo alumno y recorre las páginas de resultados si es necesario.
2. Busque `meta.viewedPosts[].postId` para la publicación de destino e inspeccione `viewedAtMs`. Si ha registrado una entrada anterior, compare la marca de tiempo devuelta.
3. Si la entrada no existe o no se ha modificado, compruebe los identificadores de consulta y el vídeo deseado en la interfaz del alumno. No considere la respuesta 200 de POST como confirmación de que se ha almacenado una vista.

Entrada de lectura de respuesta ilustrativa dentro de una respuesta de publicación vista:

```json
{
  "data": null,
  "meta": {
    "viewedPosts": [
      {
        "postId": "93001",
        "viewedAtMs": 1795348800000
      }
    ],
    "total": 1
  }
}
```

### Paginación, ordenación, información relacionada y errores

La escritura no tiene paginación, ordenación ni expansión de inclusión. La respuesta no contiene un recurso de evento de vista, marca de tiempo o indicador de persistencia. El contexto de administrador no puede llamar a la operación.

| Condición | HTTP / mensaje | Recuperación |
| --- | --- | --- |
| Contexto de token incorrecto | 401; Acceso no autorizado | [Autenticación y función](#authentication-and-role) |
| Selección de campo de respuesta no válida | 400; Clave/valor de campo incorrecto | [Selección de campos](#field-selection) |
| Respuesta 200 pero sin entrada de vista confirmada | Comprobación de resultados obligatoria, no garantía de éxito | [Ver resultado de seguimiento](#view-tracking-result) |

Los errores de seguimiento se pueden suprimir mientras la solicitud sigue devolviendo 200. Los valores de boardId/postId que faltan no son una señal de error fiable, ya que pueden omitir el seguimiento. No envíe campos userId, nowMs, duración de inspección, estado de finalización ni clasificación como cuerpo de la solicitud; esta operación no los acepta.

Un `viewedAtMs` almacenado es una marca de tiempo de vista, no una prueba de reproducción completa o finalización formal.

## Solucionar errores

Lea el **estado HTTP**, `title` y cualquier `source.info` a la vez. Los cuerpos de error pueden usar `status`, `title`, `source` de nivel superior y otros detalles opcionales. No es necesario que todas las respuestas contengan `code`, ni suponer que todos los errores son menores de `meta.error`.

Un token que no sea válido, caducado o al que le falte el ámbito requerido se rechaza primero, con HTTP 401 y el título `Execution Error`, antes de que se ejecute cualquier comprobación de cuerpo, parámetro o paginación. Una vez que se acepta el token, los cuerpos mal formados, los parámetros de consulta necesarios que faltan y los errores de paginación se notifican como errores de solicitud. El texto del comentario se comprueba antes del envío del comentario, mientras que la selección del campo de respuesta puede fallar después de una escritura. Compruebe el resultado de una escritura antes de volver a intentarlo cuando la finalización es incierta.

### Autenticación y función

**HTTP 401; título: Acceso no autorizado.**

1. **Desarrollador:** compruebe el host regional y el encabezado de autorización. Utilice un token de acceso para la cuenta deseada y el alumno que ha iniciado sesión, no un token de contexto de administrador.
2. **Administrador de integración:** abre **Aplicaciones**, inspecciona los ámbitos seleccionados de la aplicación y confirma al alumno:read o al alumno:write para la operación prevista. Un flujo de trabajo de escritura y confirmación necesita las dos concesiones correspondientes.
3. **Desarrollador:** obtenga o autorice el token de contexto de alumno correcto a través del flujo de trabajo normal de OAuth; a continuación, intente de nuevo la solicitud correspondiente. Al cambiar el selector de funciones en la referencia de la API no se cambian los privilegios de un token.
4. **El administrador, cuando también es necesario comprobar el acceso al contenido:** inspecciona **Configuración de canales**, la configuración de **Visible para los alumnos** del canal y el vídeo de destino con el alumno deseado.

Las comprobaciones de contenido del administrador no reparan un token de contexto incorrecto, caducado o con formato incorrecto. Un autor no puede invalidar las concesiones de OAuth ni permitir el acceso de administrador para estos puntos finales.

### Texto del comentario

**HTTP 400; título: Solicitud incorrecta. Comprobar URL, parámetros y encabezados; source.info: Se requiere texto de comentario.**

Cuerpo del error abreviado:

```json
{
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "Comment text is required"
  }
}
```

1. **Desarrollador:** usa el tipo de contenido: aplicación/json y un objeto JSON con texto de nivel superior.
2. **Desarrollador:** proporciona una cadena JSON no en blanco. Quite el contenedor de datos/tipo/atributos si oculta el valor de texto.
3. **Desarrollador:** compruebe que el texto no es solo un espacio en blanco. No utilice null u otro tipo de JSON como sustituto del texto del comentario.
4. **Desarrollador:** Vuelva a enviar la solicitud corregida con el par de tablero/publicación de cuenta de prueba previsto y, a continuación, confírmela en la lectura del comentario o en la discusión del alumno.

La opción Sin administrador, autor o administrador de integración corrige el texto de la solicitud que falta o que está en blanco. La sección **Iniciar discusión** del alumno puede confirmar el vídeo de destino, pero no corrige el cuerpo de la API.

### Cuerpo JSON

**HTTP 400; título: Se proporcionó un formato no válido para atributos/cuerpo. Compruebe su carga útil de entrada.**

1. **Desarrollador:** confirma que el cuerpo es un JSON válido, con nombres de propiedad y valores de cadena entre comillas, sin comas finales y sin comentarios de lenguaje de programación.
2. **Desarrollador:** usa el objeto plano listo para pegar en [creación de comentarios](#endpoint-5), no una matriz JSON o un sobre JSON:API.
3. **Desarrollador:** establecer tipo de contenido: aplicación/json. Mantenga los identificadores de ruta/consulta fuera del cuerpo del texto.
4. **Desarrollador:** corrija la carga y vuelva a realizar la prueba. Si se agotó el tiempo de espera de un intento anterior independiente, inspeccione primero la discusión para evitar un comentario duplicado.

Ningún cambio de IU de administrador o autor repara JSON no válido. Los ámbitos de aplicación no corrigen la sintaxis del cuerpo; el desarrollador es el propietario de esta solución.

### Tipos de medios

**HTTP 400; título: Tipos de medios no compatibles.**

1. **Desarrollador:** solicita el tipo de respuesta documentada con Aceptar: application/vnd.api+json;charset=UTF-8.
2. **Desarrollador:** para POST /channels/{id}/comments, enviar tipo de contenido: aplicación/json.
3. **Desarrollador:** mantén las cinco operaciones de participación sin cuerpo libres de un cuerpo de solicitud JSON inventado.
4. **Desarrollador:** repita la solicitud con el formato correcto en una cuenta de prueba; realice la comprobación de lectura de escritura cuando sea necesario.

La configuración de cuenta Sin administrador, Autor o Administrador de integración cambia el tipo de medio necesario. Corrija los encabezados de la solicitud en lugar de cambiar los permisos de contenido.

### Paginación y entrada numérica

**HTTP 400; un error de formato numérico puede utilizar Error genérico. Compruebe sus datos. Una página incorrecta[límite] puede usar el límite de páginas excedido.**

1. **Desarrollador:** usa el límite y desplazamiento sin formato en las cuatro operaciones paginadas. Elimine la página[limit], la página[offset] y la página[cursor]. No seleccionan estas páginas.
2. **Desarrollador:** envía números enteros, usando el límite 1-500 y un desplazamiento práctico no negativo. El texto entero que no es entero o que está fuera del intervalo no es un valor de solicitud válido.
3. **Desarrollador:** inspeccione meta.limit y meta.offset donde se proporcionan, o realice un seguimiento del límite de solicitudes aplicado para listas vinculadas o vistas. Un desplazamiento negativo simple se convierte en 0; no solicita una página antes de la primera página.
4. **Desarrollador:** compensa por adelantado los pequeños pasos de la página y se detiene cuando se devuelve una página vacía. Evite los desplazamientos extremos que puedan desbordarse mediante la aritmética de desvío.

No hay ningún control de IU de administrador o autor que corrija los nombres de parámetros de solicitud o aumente el límite de paginación del canal. En concreto, un error de página superada por el límite de páginas de la página[limit]=20 no significa que el límite normal correcto esté limitado a 10.

### Selección de campo

**HTTP 400; título: Clave de campo incorrecta o valor de campo incorrecto.**

1. **Desarrollador:** usa el modelo de selector correcto, como los campos[channel], los campos[channelRecording] o los campos[channelComment].
2. **Desarrollador:** seleccione los nombres de campo exactos de la Sección 6. No convierta los identificadores de atributo en rutas de relación y no espere que los campos filtren listas de metadatos.
3. **Desarrollador:** pruebe el selector en una GET antes de adjuntarlo a una escritura. Conserve boardId, postId y sourceKey cuando la siguiente acción los necesite.
4. **Desarrollador:** si una escritura devolvió un error de selección de campos, compruebe la suscripción resultante, como, comentario o vista antes de volver a intentarlo. Es posible que el cambio ya se haya producido.

Si no hay ninguna configuración de administrador o autor, se crea un campo de respuesta no documentado. El desarrollador es propietario del selector y la navegación de respuesta; los permisos de OAuth adicionales no corrigen un campo mal escrito.

### Servicio no disponible

**HTTP 503; título: Servicio no disponible.**

1. **Desarrollador:** confirme el host regional y el extremo deseado. Pausar antes de repetir una lectura; no interpreten 503 como prueba de que un objeto no existe.
2. **Desarrollador:** vuelva a obtener el ID de canal a través de GET/canales y sus identificadores de grabación a través de GET/canales/{id}/grabaciones cuando esas lecturas estén disponibles.
3. **Administrador:** inspecciona **Configuración de canales**, la visibilidad del canal de destino, la dirección URL de origen y la configuración de sincronización. Use **Probar ahora** y confirme que el vídeo de origen previsto sigue estando disponible.
4. **Alumno y administrador:** compruebe el mismo vídeo en la interfaz Canales del alumno. Restaurar la configuración de origen prevista cuando sea necesario; no amplíe el acceso simplemente para suprimir un error.
5. **Desarrollador:** si el error persiste, póngase en contacto con el soporte técnico con los detalles de la solicitud redactada, el estado o título de la respuesta y un identificador de solicitud disponible. Para una escritura fallida, compruebe su resultado antes de otro intento.

Un administrador de integración puede confirmar la configuración de la aplicación/token cuando sea necesario, pero las comprobaciones de origen/vídeo no reparan un token no válido. Los autores no administran los orígenes de canal ni anulan los permisos de la aplicación.

### Errores de solicitud genéricos

**Una solicitud puede devolver HTTP 400 con error genérico. Compruebe sus datos. o Error interno. Las solicitudes de suscripción también pueden devolver HTTP 500 con un error interno. Usar el estado HTTP devuelto real.**

1. **Desarrollador:** compruebe el método, la ruta de acceso regional, los nombres de parámetros compatibles y el formato de solicitud. Utilice un cuerpo de texto plano solo para los comentarios y ningún cuerpo para las otras escrituras de participación.
2. **Desarrollador:** consigue nuevos identificadores de canal y grabación. Confirme que el boardId y el postId pertenecen a la grabación seleccionada para este flujo de trabajo; no sustituya un identificador de recurso de registro generado.
3. **Alumno:** abre el canal o vídeo deseado e inspecciona la suscripción correspondiente, el control Como o el resultado de Iniciar discusión antes de volver a intentar escribir.
4. **El administrador, cuando el contenido de destino no está disponible:** inspecciona **canales**, visibilidad, configuración de origen y **Prueba ahora**. La función de autor no corrige la disponibilidad de los canales ni autoriza la operación de la API.
5. **El administrador de integración, cuando es necesario comprobar el contexto del token o los permisos:**, inspecciona **Aplicaciones** y la autorización efectiva del alumno. No suponga que un error genérico significa que se necesitan más permisos.
6. **Desarrollador:** si la solicitud y el destino admitidos son correctos, pero el error persiste, comparta los detalles censurados con asistencia técnica. Evite las repetidas escrituras mientras el resultado sea incierto.

Un título genérico no identifica una causa específica. Un error en un campo de respuesta después de una escritura es otra razón para comprobar primero el resultado.

### Faltan parámetros de consulta

**HTTP 400; título: Falta parámetro; source.info identifica boardId o postId.**

Ejemplo abreviado de falta boardId:

```json
{
  "title": "Missing Parameter",
  "source": {
    "info": "boardId"
  }
}
```

1. **Desarrollador:** lee el nombre del parámetro notificado y, a continuación, envía boardId y postId para POST/DELETE /channels/{id}/upvote.
2. **Desarrollador:** obtenga boardId del canal seleccionado o los atributos de grabación y postId de GET /channels/{id}/recordings. Si postId está vacío, utilice el boardId/sourceKey coincidente con postStats y use meta.postId solo cuando se devuelva.
3. **Desarrollador:** coloca los identificadores en la consulta, no un cuerpo JSON, y mantiene el ID de ruta de acceso del canal de GET/canales.
4. **Desarrollador:** pruebe la solicitud corregida y confirme isLiked mediante postStats con el mismo alumno.

Ninguna configuración de IU de administrador, autor o administrador de integración proporciona un parámetro de consulta que falta. Si el propio vídeo no está disponible, el administrador puede comprobar el origen de su canal con **Probar ahora**, pero eso es independiente de corregir la solicitud.

### Lecturas vacías o incompletas

**Una respuesta de 200 puede requerir una comprobación de contenido o de exploración de respuestas.**

1. **Desarrollador:** leer el sobre correcto: datos[] para recursos, incluidos[] para recursos de grabación automática y metadatos para ID vinculados o visualizados y estadísticas. No interprete los datos :null como un error de objeto no disponible.
2. **Desarrollador:** usa una llamada limpia o valores de paginación sin formato compatibles. Confirme el ID de canal seleccionado y sus identificadores de mesa de grabación/publicación coincidentes.
3. **Administrador:** compruebe la característica de canal, **visible para los alumnos**, el contenido de origen y **Prueba ahora**. Puede existir un canal activo en la API sin un conjunto de grabaciones lleno.
4. **Alumno:** inspecciona el mismo vídeo y su discusión. Un resultado fijo del comentario first-20 no es una exportación de discusión completa.
5. **Desarrollador:** no distingue entre ninguna información devuelta y ninguna actividad. Las estadísticas sin meta.postId pueden no resolverse, los totales de registro solo pueden describir una página actual y la información de actividad automática puede estar incompleta.

No ofrezca escrituras de compromiso con identificadores fabricados ni considere la vinculación ausente como prueba de que los objetos relacionados no existen.

### Ver resultado de seguimiento

**POST /channels/{id}/view puede devolver 200 sin una vista almacenada.**

1. **Desarrollador:** envía boardId y postId no vacíos desde la grabación seleccionada. Un ID de canal por sí solo, un valor de consulta que falta o un cuerpo inventado no solicitan el seguimiento deseado.
2. **Desarrollador:** leyó GET/canales/vistos con el mismo alumno. Examine los resultados y localice el postId de destino y su viewAtMs.
3. **El alumno y el administrador:** confirman que el vídeo deseado se puede abrir en Canales. El administrador comprueba la visibilidad/configuración de origen y **Prueba ahora** si el contenido no está disponible.
4. **Desarrollador:** si la entrada permanece ausente o sin cambios, investigue con detalles de solicitud censurados antes de volver a intentarlo. La respuesta del POST no tiene indicador de persistencia y se pueden suprimir los errores de seguimiento.
5. **Desarrollador:** no proporciona un valor nowMs, userId, resultado de finalización o grado seleccionado por el cliente como cuerpo. El seguimiento de vistas utiliza la hora actual del alumno y del servidor.

Una marca de tiempo de vista confirmada no es una prueba de reproducción completa ni de un resultado de finalización formal.

## Notas importantes de uso

- **Solo alumno:** las 12 operaciones requieren contexto de alumno. Los administradores gestionan los canales a través de la interfaz, no de estos puntos finales.
- **Una escritura de cuerpo de JSON:** la creación de comentarios usa un objeto de texto plano y devuelve 201. Las otras cinco escrituras de compromiso no tienen cuerpo y devuelven 200, incluyendo ambas operaciones del DELETE.
- **Familia de ID correctos:** ID de canal, ID de recurso de registro, ID de registro de origen, ID de publicación, ID de tablero, ID de comentario e ID de usuario no son intercambiables. Utilice el mapa de detección de la sección 5.
- **No se solicitó incluir:** las grabaciones automáticas incluidas no establecen una ruta de acceso de inclusión. No hay expansiones de relaciones anidadas o polimórficas para estos modelos.
- **Paginación simple:** usa límite/desplazamiento. No se genera ningún link.next o cursor, y ninguna posición de página es un punto de comprobación de sincronización duradero.
- **Conjunto de grabación automática incompleto:** usa páginas de grabación dedicadas cuando se necesiten más vídeos. Los contadores y los indicadores de actividad no son una fuente de exportación completa o de estado no leído.
- **Página de comentarios corregida:** solo se recuperan los primeros 20 comentarios a través de este extremo. Busque en la discusión del alumno un comentario publicado fuera de la primera página.
- **Me gusta y vista específica del llamador:** estas operaciones no aceptan un identificador de usuario de destino. La lista de publicaciones vinculadas es más amplia que las grabaciones de canales y no es una prueba de acceso.
- **No hay estado actual en las confirmaciones de escritura:** vuelva a leer el recurso o los metadatos relevantes. Las respuestas de suscripción identifican meta.channel_id; Las respuestas de voto a favor/comentario/visualización deben confirmarse por separado.
- **Reintentos en los que se da prioridad al resultado:** los errores de selección de respuesta pueden producirse tras una escritura aplicada y los errores de vista pueden ocultarse con una respuesta 200. Comprobar el estado antes de otro intento.
- **Control de tiempo de 64 bits:** trata los milisegundos de época como milisegundos, no como segundos o enteros de 32 bits. Controlar los atributos de marca de tiempo omitidos sin reemplazarlos por cero.

## Crear flujos de trabajo comunes

### Crear todas las vistas, suscribirse y tener Me gusta

1. Lea los GET/canales con paginación simple y conserve los datos de cada canal[].id, name, boardId e isSubscribed.
2. Asocie automáticamente los objetos channelRecording proporcionados a través de attributes.channelId, conservando la identidad de tipo/ID de cada recurso. Recupere páginas de grabación dedicadas cuando se necesiten vídeos adicionales.
3. Generar **Suscrito** desde canales con isSubscribed=true; no hay ningún filtro de solo suscripción compatible en la solicitud de lista.
4. Lea los GET /channels/likes, localice su lista de metadatos y compare los Me gustaPostId con los valores disponibles de attribute.postId de grabación.
5. Generar **Me gustó** solo a partir de grabaciones de canal disponibles coincidentes. La lista de ID vinculados por sí sola no proporciona metadatos de vídeo ni prueba el acceso actual.
6. Si se necesita una participación previa, lea GET /channels/viewy establezca la correspondencia de viewPosts[].postId con esos atributos de grabación.

No se requiere ninguna ruta de inclusión ni ningún parámetro de destino de usuario para estas vistas específicas del llamador.

### Creación de un vídeo detallado y una vista de discusión

1. Seleccione un ID de canal de GET/canales y un vídeo de GET/canales/{id}/grabaciones.
2. Conserve el boardId, postId, sourceKey, URL de reproducción y estado de eliminación de la grabación. Si postId está vacío, resuelva el problema mediante postStats utilizando el mismo boardId/sourceKey; no habilite una escritura con un identificador de publicación supuesto.
3. Lea postStats para el par tablero/post y muestre los recuentos suministrados y el estado isLiked de meta.
4. Lea los comentarios de ese par. Mostrar el texto, el nombre de usuario, las iniciales y la fecha de creación proporcionados; cuenta para las reservas de nombres genéricos y el límite first-20.
5. Utilice la dirección URL de reproducción devuelta solo para una grabación disponible y no eliminada con una dirección URL no vacía, respetando los controles de acceso del origen.
6. Para el compromiso de vista real, envíe la solicitud de vista sin cuerpo y confirme el artículo visualizado en Ms por separado.
7. Envíe un comentario JSON plano cuando el alumno decida publicarlo y, a continuación, confírmelo en el comentario leído o Iniciar discusión.

El ejemplo se lee con identificadores ficticios:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

### Confirmar todos los cambios de participación

| Cambiar | Solicitud de lectura posterior | Qué confirmar | Comprobación de IU del alumno |
| --- | --- | --- | --- |
| Suscribirse | GET/canales; buscar el id de destino | attributes.isSubscribed=true | Canales suscritos |
| Darse de baja | GET/canales; buscar el id de destino | attributes.isSubscribed=false | Canal eliminado de Suscrito |
| Como | GET /channels/{id}/postStats con boardId/postId coincidente | meta.isLiked=true; comprobación opcional de likesPostIds | Control Vídeo como o ficha Vinculado |
| Quitar como | GET /channels/{id}/postStats con boardId/postId coincidente | meta.isLiked=false; comprobación opcional de likesPostIds | Control de tipo vídeo |
| Añadir comentario | GET /channels/{id}/comments con boardId/postId coincidentes | Nuevo texto de comentario y comentador; solo las primeras 20 entradas | Discusión de inicio de vídeo |
| Vista de pista | GET /canales/visualizados | Correspondencia postId y viewsAtMs | Confirme que se puede abrir el vídeo deseado; La persistencia de la API aún necesita la lectura de vuelta |

Todas las solicitudes de confirmación necesitan el alumno :read y el mismo alumno utilizado para la escritura. La lista aparece en la página cuando el destino no se encuentra en la primera página. El acceso al administrador o al autor de la interfaz de usuario no reemplaza ese contexto de alumno.

### Actualizar metadatos de grabación

1. Lea la lista de canales actual y obtenga sus ID de canal.
2. Para cada canal seleccionado, recupere las páginas de grabación dedicadas sucesivas mediante el desplazamiento/límite simple.
3. Conserve el registro de los ID de recurso como devueltos y compare los recursos por tipo o ID en los resultados. No genere ID dividiendo otros identificadores.
4. Cuenta para cambiar páginas, campos omitidos, grabaciones eliminadas y recursos de actividad automática superpuestos. No considere recordingCount, isNew, activityType o un desplazamiento como un punto de control de entrada de cambio.
5. Actualice la suscripción específica del alumno, como y los metadatos visualizados por separado de la información de visualización del vídeo compartido. No se filtra el estado de participación de otro alumno a través del almacenamiento en caché.

## Resolver problemas y prepararse para el inicio

### Lista de comprobación de configuración y solicitud

| Propietario | Verificar | Listo cuando |
| --- | --- | --- |
| Administrador de integración | Inscripción de solicitudes y subvenciones | Se seleccionan las becas de lectura/escritura requeridas por el alumno; Los tokens de administrador no se utilizan para operaciones de canal |
| Desarrollador | Solicitudes regionales | La autorización y las solicitudes utilizan el host asignado a la cuenta |
| Administrador | Configuración del canal | Función habilitada, conjunto de visibilidad previsto, el origen pasa Prueba ahora y los vídeos están disponibles |
| Alumno y administrador | Experiencia del alumno | El alumno que quiere realizar la prueba puede encontrar el canal y abrir el vídeo |
| Desarrollador | detección de identificadores | Los ID de canal, placa, publicación, grabación y usuario proceden de las ubicaciones de respuesta documentadas |
| Desarrollador | Navegación de recursos | los datos, atributos, incluidos y meta se manejan por separado; coincidencia de tipo/id se utiliza |
| Desarrollador | Paginación | Se utilizan el desplazamiento/límite simple; se respetan los límites devueltos; no se supone ningún vínculo o cursor siguiente |
| Desarrollador | Solicitud de comentario | Gestión correcta de JSON, aplicación/json y 2010 de texto plano no en blanco |
| Desarrollador | Escrituras sin cuerpo | Las suscripciones, las votaciones a favor y el seguimiento de vistas utilizan rutas o consultas documentadas sin cuerpos JSON |
| Desarrollador | Confirmación de escritura | Los resultados de la suscripción/Me gusta/Comentario/Vista se comprueban con el mismo alumno antes de los reintentos |
| Desarrollador | Gestión de errores | El estado HTTP, el título y la información opcional se leen sin necesidad de un sobre de error fijo |
| Desarrollador | Manejo numérico | Los milisegundos de época y los ID de canal o placa numéricos no se fuerzan en los campos de marca de tiempo de 32 bits |
| Desarrollador | Privacidad | Los tokens, los detalles de la autenticación de origen, la información personal y las direcciones URL restringidas se censuran en los registros compartidos |

### Resuelva los síntomas comunes

| Síntoma | Primera solicitud de comprobación | Propietario/comprobación de IU aplicable |
| --- | --- | --- |
| Falta el canal en la navegación del alumno | Leer los canales disponibles; confirmar contexto de alumno regional | Administrador: Función de canal, visible para los alumnos y al menos un vídeo disponible |
| Canal devuelto, pero no se muestran vídeos | Inspect incluido por separado y solicitar la página de grabaciones dedicada | Administrador: URL de origen, Probar ahora, configuración de sincronización |
| El identificador de favoritos no coincide con un vídeo | Compare postId, no registre data.id; utilizar metadatos de grabación disponibles | Alumno: Ficha Vinculado; Administrador: disponibilidad de vídeo prevista |
| El comentario no está en el resultado de la API | Confirmar el par tablero/post y recordar el primer límite de 20 | Alumno: Iniciar discusión; no volver a publicar un duplicado |
| Las estadísticas son cero sin identificador de publicación | Volver a obtener los identificadores de grabación y utilizar la resolución de clave de origen si es necesario | Alumno: vídeo previsto; Administrador: disponibilidad de origen/vídeo |
| La respuesta de suscripción no muestra el estado | Leer isSubscribed de la lista de canales | Alumno: Pestaña Suscritos |
| El POST de vistas devuelve 200, pero no se ha confirmado ninguna vista | Envíe tanto boardId como postId; leer vistasPublicaciones del mismo alumno | Alumno/administrador: acceso a vídeo; investigar la persistencia por separado |
| JSON, encabezados o nombres de consulta no válidos | Corregir el formato de solicitud | No hay ninguna corrección de IU de administrador o autor; El desarrollador es el propietario de la solicitud |

## Preguntas más frecuentes

**¿Puede un administrador llamar a las API de canal con admin:read o admin:write?**
No. Las 12 operaciones son solo para alumnos. Los administradores utilizan la interfaz Canales para administrar las definiciones y la configuración de los canales. La función de administrador de un usuario en la interfaz de usuario no cambia un token de contexto de alumno, y un token de administrador no es un superconjunto de token de alumno.

**¿Puede un autor crear o configurar un canal a través de estos puntos finales?**
No. La creación de canales, los orígenes, la visibilidad y la sincronización son tareas de la interfaz del administrador. Estas API no proporcionan esas escrituras y los permisos de autor no las autorizan.

**¿Dónde puedo obtener los ID de canal, tablero y publicación?**
Utilice datos de GET/canales[].id para el canal y el atributo de canal/grabación seleccionado.boardId para la placa. Utilice GET /channels/{id}/recordings attributes.postId para la publicación. Si postId está vacío, pero se proporciona un sourceKey, utilice postStats con ese boardId/sourceKey y lea meta.postId cuando se devuelva. El mapa completo se encuentra en la Sección 5.

**¿Necesito incluir=grabaciones para recuperar vídeos?**
No. GET/channels proporciona automáticamente los recursos de grabación incluidos cuando están disponibles. No se admite la expansión de inclusión solicitada. Utilice el punto final de grabaciones dedicadas para páginas sucesivas; no hay rutas de acceso include de tablero, publicación, usuario, anidadas o polimórficas para estas operaciones.

**¿Por qué una respuesta correcta tiene datos:null?**
Algunas operaciones devuelven información en meta en lugar de un recurso: ID vinculados, entradas vistas, estadísticas y confirmaciones de suscripción. Las escrituras de comentarios, votos a favor y vistas pueden devolver datos:null con links.self y sin recursos creados. Lea la ubicación de respuesta correcta y use la GET de confirmación adecuada.

**¿Puedo usar un cuerpo de datos/tipo/atributos de JSON:API para un comentario?**
No. Envíe un objeto JSON plano con texto de nivel superior mediante Tipo de contenido: aplicación/json. La creación correcta de comentarios devuelve 201. Las otras cinco escrituras de compromiso no tienen cuerpo.

**¿Puedo solicitar un comentario en la página 2 o cambiar el límite de comentarios?**
No con esta operación de canal. Recupera los primeros 20 comentarios fijos en el desplazamiento 0 y no muestra ningún parámetro de paginación u ordenación. Utilice la sección Iniciar discusión del vídeo del alumno para confirmar un comentario fuera de ese primer resultado; no inferir que no se publicó.

**Por qué la página[limit]=20 falla cuando el límite del canal admite 500?**
Estos extremos utilizan el límite simple, no el límite de página[1&rbrace;. ]La página [...El nombre ] no controla la página y puede desencadenar un error de superación del límite de páginas independiente. Elimínelo y envíe limit=20 u otro valor normal admitido.

**¿Puedo solicitar solo canales suscritos o grabaciones con un filtro que solo tengan Me gusta?**
No se admite ningún filtro para esas vistas. Generar Suscrito desde el canal es Valores suscritos y Se le da el &quot;Me gusta&quot; comparando los metadatos.me gustaPostId con los valores de attribute.postId de grabación disponibles. La lista de ID vinculados es más amplia que las grabaciones de canal y no es una comprobación de permisos.

**¿Enabled=false significa que el canal es invisible?**
No por sí mismo. Los canales activos se pueden devolver con enabled=false. La sincronización automática y la visibilidad del alumno son configuraciones independientes; el administrador comprueba Visible para los alumnos y la configuración de origen prevista.

**¿Los recuentos cero demuestran que una publicación no tiene actividad?**
No. postStats puede devolver valores predeterminados de cero sin meta.postId cuando no se ha resuelto ninguna publicación. Vuelva a obtener los identificadores y confirme el vídeo deseado, en lugar de tratar ese resultado como prueba de que no hay actividad.

**¿Una respuesta de 200 vistas prueba la reproducción o finalización completa?**
No. El seguimiento se puede omitir o producir un error sin cambiar la respuesta 200. Confirme la marca de tiempo de publicación visualizada de destino a través de GET/canales/visualizados. Una marca de tiempo de vista no establece la duración de la inspección, un grado o una finalización formal.

**¿Puedo usar newCount, isNew o un desplazamiento de página como punto de comprobación de sincronización?**
No. La información de grabación/actividad automática puede estar incompleta, los recursos superpuestos mantienen su primera aparición y las páginas pueden cambiar. Utilice lecturas actuales y actualizaciones deliberadas en lugar de tratar estos valores o cursores de otras familias de API como puntos de control duraderos.

**¿Por qué está ausente summaryLabel?**
Estas respuestas no proporcionan un valor summaryLabel. Cree la pantalla a partir del nombre proporcionado, grabe metadatos y cuente sin necesidad de ese campo. Controle otros atributos omitidos por separado de los valores explícitos cero, falso o de cadena vacía.

## Recursos adicionales

- [Adobe Learning Manager Developer Manual](https://experienceleague.adobe.com/es/docs/learning-manager/using/integration/developer-manual)
- [Crear canales como administrador](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/create-channels)
- [Descubre canales e interactúa con ellos como alumno](https://experienceleague.adobe.com/es/docs/learning-manager/using/learner/discover-and-engage-with-channels)
- [Referencia de la API US Swagger](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [Referencia de la API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [Referencia de API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [Referencia de la API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)

Utilice la referencia de API para la región de su cuenta, seleccione la función adecuada y mantenga la autorización y las solicitudes en el host regional asignado.
