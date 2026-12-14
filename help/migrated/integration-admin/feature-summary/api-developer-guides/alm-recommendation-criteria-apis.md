---
title: 'API de criterios de recomendación de Adobe Learning Manager: Guía del desarrollador'
description: Conecta las preferencias de productos, funciones y niveles con experiencias de aprendizaje personalizadas.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: recommendation criteria
guide_version: v3
endpoint_count: 8
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '13761'
ht-degree: 1%
---

# API de criterios de recomendación de Adobe Learning Manager

**URL de solicitud regional:** Los ejemplos de solicitud de esta guía utilizan la región de EE. UU. Confirme la región de su cuenta y utilice las direcciones URL de solicitud regional correspondientes. Los ejemplos se probaron en una cuenta regional de los Estados Unidos y no se probaron por separado en las demás regiones.

**Respuestas y límites aplicables a cada operación de esta guía**

- **Formato de error.** Una respuesta de error de API contiene el estado HTTP, un `title` en inglés y un mensaje `source.info` con los detalles. Se devuelve un campo `code` solo para errores del tipo &quot;el objeto no existe&quot;. Coincidir en el estado y `title`.
- **Errores inesperados.** Un error inesperado del lado del servidor devuelve HTTP 400 con el título `Generic Error. Check your input.`
- **Token de acceso rechazado.** El servicio de autorización rechaza una solicitud con un token de acceso no válido, caducado o de ámbito insuficiente con HTTP 401 y el título `Execution Error` antes de que llegue a la API.
- **Demasiadas solicitudes.** Las tasas de solicitud que se muestran en la referencia de API son etiquetas informativas. Adobe Learning Manager configura la tasa de cumplimiento y puede variar según la cuenta, la aplicación o el usuario. Las operaciones que no tienen una tasa propia pueden compartir un presupuesto de solicitud para cada usuario y método HTTP. Una solicitud que supere el límite se rechaza con HTTP 429 y el cuerpo `{"message":"429 Too many requests"}`, que no sigue el formato de error anterior. La respuesta incluye `Retry-After` (el número de segundos de espera), `x-rate-limit` (la velocidad configurada) y `x-burst` (la ráfaga configurada). Espere `Retry-After` y vuelva a intentarlo más despacio y con una concurrencia menor.

Incorpora las preferencias de productos, funciones y niveles a tu experiencia de alumno. Utilice las API de criterios de recomendación para cargar los criterios disponibles, administrar las preferencias de un alumno que ha iniciado sesión y añadir o eliminar cursos de formación de la lista de recomendaciones de ignorados de ese alumno.

Esta guía cubre ocho operaciones. Los ocho requieren acceso de alumno. Los administradores configuran los criterios de recomendación en la aplicación de administración; estas API no crean ni eliminan definiciones de funciones o productos de toda la cuenta.

**Antes de comenzar:** Registre la aplicación, obtenga los permisos de alumno necesarios y use una cuenta de prueba para los cambios de preferencias e ignorar listas. POST reemplaza las preferencias de producto y función existentes; PATCH actualiza las opciones suministradas; El DELETE elimina las opciones seleccionadas.

[Abra la referencia de API de la región de su cuenta](#test-in-the-swagger-api-reference).

## Índice

1. [Ámbito y asignación de recursos](#scope-and-resource-map)
2. [Referencia rápida y matriz de funciones](#quick-reference-and-role-matrix)
3. [Dependencias de configuración de integración, autor y administrador](#admin-author-and-integration-setup-dependencies)
4. [Autenticación, regiones, privacidad y seguridad de escritura](#authentication-regions-privacy-and-write-safety)
5. [Convenciones, cargas útiles, paginación e información relacionada](#conventions-payloads-pagination-and-related-information)
6. [Campo de recurso y referencia de relación](#resource-field-and-relationship-reference)
7. [Extremo 1: GET /recommendationProducts](#endpoint-1)
8. [Extremo 2: GET /recommendationRoles](#endpoint-2)
9. [Extremo 3: GET /users/{userId}/recommendationPreferences](#endpoint-3)
10. [Extremo 4: POST /users/{userId}/recommendationPreferences](#endpoint-4)
11. [Extremo 5: PATCH /users/{userId}/recommendationPreferences](#endpoint-5)
12. [Extremo 6: DELETE /users/{userId}/recommendationPreferences](#endpoint-6)
13. [Extremo 7: POST /recommendationPreferences/learningObjects/{loId}/ignore](#endpoint-7)
14. [Extremo 8: DELETE /recommendationPreferences/learningObjects/{loId}/ignore](#endpoint-8)
15. [Solucionar errores](#troubleshoot-errors)
16. [Notas importantes de uso](#important-usage-notes)
17. [Crear flujos de trabajo comunes](#build-common-workflows)
18. [Prepararse para el inicio](#prepare-for-launch)
19. [Preguntas más frecuentes](#faq)
20. [Recursos adicionales](#additional-resources)

Para llamadas limpias y claves de respuesta exactas, consulte [Incluir soporte e información relacionada](#include-support-and-related-information).

## Ámbito y asignación de recursos

| Área | Operaciones | Lo que puedes hacer |
| --- | --- | --- |
| Criterios de producto | GET/recommendationProducts | Leer los criterios de producto activo o tema disponibles en la cuenta |
| Criterios de función | GET/recommendationRoles | Leer los criterios activos de la función empresarial; estos no son roles de permisos de cuenta |
| Preferencias del alumno | GET, POST, PATCH, DELETE /users/{userId}/recommendationPreferences | Leer, reemplazar, actualizar o eliminar las selecciones de producto y función del alumno que ha iniciado sesión |
| Recomendación ignorar lista | POST, DELETE /recommendationPreferences/learningObjects/{loId}/ignore | Añadir o eliminar un curso, ruta de aprendizaje o certificación para el alumno que ha iniciado sesión |

### Terminología importante

- **Criterio de producto:** Producto o tema configurado por un administrador. Se puede cambiar el nombre de la etiqueta UI; la API sigue usando `products` y `recommendationProduct`.
- **Criterio de rol:** Un rol de negocio u otra categoría de interés configurada. No concede permisos de alumno, administrador, autor ni administrador de integración.
- **Nivel:** Uno de `BEGINNER`, `INTERMEDIATE` o `ADVANCED`. La configuración de cuenta asocia niveles con productos o roles.
- **Preferencias del alumno:** Los criterios seleccionados del alumno que ha iniciado sesión y los niveles asociados. Este recurso no contiene la lista de elementos ignorados del alumno.
- **Objeto de aprendizaje:** Curso, ruta de aprendizaje o certificación que utilizan las operaciones de omitir. Las rutas de aprendizaje conservan el nombre de API `learningProgram`. Estas operaciones de omitir no admiten ayudas de trabajo.
- **Ignorar lista:** Una exclusión de recomendación específica del alumno. No se trata de una eliminación de formación, una acción de darse de baja ni una restricción de contenido en toda la cuenta.

### Encuentra los ID que necesitas

Todos los ID de los ejemplos son ficticios. Sustitúyalos por los ID devueltos para su cuenta. Mantenga los identificadores como cadenas y conserve sus prefijos completos.

| Identificador | Ejemplo | Dónde obtenerlo. | Dónde se utiliza |
| --- | --- | --- | --- |
| Seudónimo del alumno que ha iniciado sesión | 89701 | GET/usuario: data.id, con learner:read | Parámetro de ruta de userId en las cuatro operaciones de preferencias |
| ID de recurso de preferencias del alumno | userRecommendationsPreferences:89701 | GET /users/89701/recommendationPreferences: data.id | data.id en los órganos de POST y PATCH |
| ID de criterio de producto | recommendationProducto:2101 | GET /recommendationProducts: data[].id | Id. de búsqueda de productos, atributos de cuerpo.products[].id e id. de DELETE de preferencias |
| ID de criterio de rol | recommendationRole:3101 | GET /recommendationRoles: data[].id | Id. de búsqueda de roles, atributos de cuerpo.roles[].id e id. de DELETE de preferencias |
| ID de objeto de aprendizaje del curso | curso:4101 | GET /learningObjects?filter.loTypes=course: data[].id | loId en las dos operaciones de omitir |
| ID de objeto de aprendizaje de ruta de aprendizaje | learningProgram:4201 | GET /learningObjects?filter.loTypes=learningProgram&amp;filter.ignoreEnhancedLP=false: data[].id | loId en las dos operaciones de omitir |
| ID de objeto de aprendizaje de certificación | certificación:4301 | GET /learningObjects?filter.loTypes=certification: data[].id | loId en las dos operaciones de omitir |
| Id. de relación de página opcional | Usar el identificador devuelto | GET /recommendationProducts o GET /recommendationRoles: data[].relations.pages.data[].id, cuando esté presente | Vinculación de páginas relacionadas en una respuesta de búsqueda; no es una preferencia o ignora la entrada |

los extremos de detección de GET/usuario y de objetos de aprendizaje también tienen versiones de administrador :read. Sin embargo, una llamada de detección de contexto de administrador no autoriza una operación Criterios de recomendación. Para un flujo de trabajo de alumno, obtenga el ID de usuario y el ID de preferencia del llamador con el token de ese alumno.

Utilice GET /learningObjects/{id} para inspeccionar un objeto de aprendizaje seleccionado en la lista de detección. De forma predeterminada, la lista incluye los cursos, por lo que debe seleccionar explícitamente los tipos de objetos de aprendizaje necesarios:

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course,learningProgram,certification&filter.ignoreEnhancedLP=false
```

No cree puntos finales de seguimiento pluralizando un tipo de recurso ni acortando un identificador a su sufijo numérico. Obtenga el ID de recurso de preferencia de su respuesta de GET, incluso antes de la primera escritura de preferencia.

## Referencia rápida y matriz de funciones

Todas las rutas son relativas al host regional de su cuenta seguido de `/primeapi/v2`. Las rutas de acceso, los nombres de consulta, los tipos de recursos y los valores permitidos distinguen entre mayúsculas y minúsculas.

| # | Operación | Beca OAuth para alumnos | Contexto de administrador | Respuesta correcta | Cuerpo de la solicitud |
| --- | --- | --- | --- | --- | --- |
| 1 | GET/recommendationProducts | alumno:read | No admitido | 200, matriz de recursos | No hay cuerpo |
| 2 | GET/recommendationRoles | alumno:read | No admitido | 200, matriz de recursos | No hay cuerpo |
| 3 | GET /users/{userId}/recommendationPreferences | alumno:read; solo uno mismo | No admitido | 200, un recurso de preferencias | No hay cuerpo |
| 4 | POST /users/{userId}/recommendationPreferences | alumno:write; solo uno mismo | No admitido | 202 Aceptado, sin cuerpo | JSON |
| 5 | PATCH /users/{userId}/recommendationPreferences | alumno:write; solo uno mismo | No admitido | 202 Aceptado, sin cuerpo | JSON |
| 6 | DELETE /users/{userId}/recommendationPreferences | alumno:write; solo uno mismo | No admitido | 204 Sin contenido | Ningún cuerpo; consulta de id obligatoria |
| 7 | POST /recommendationPreferences/learningObjects/{loId}/ignore | alumno:write; lista de omisión del llamador | No admitido | 202 Aceptado, sin cuerpo | No hay cuerpo |
| 8 | DELETE /recommendationPreferences/learningObjects/{loId}/ignore | alumno:write; lista de omisión del llamador | No admitido | 202 Aceptado, sin cuerpo | No hay cuerpo |

**El administrador no es un superconjunto de acceso de alumno.** Una persona con varias funciones de cuenta debe seguir utilizando el token de contexto de alumno adecuado para estas operaciones. Al cambiar el selector de funciones en la referencia de la API no se cambian los permisos de un token.

Cada operación publica una velocidad admitida de **15 solicitudes por minuto**. Las operaciones de escritura necesitan el alumno :write; Además, la detección de ID y la lectura de preferencias necesitan el alumno:read. No considere una etiqueta de permiso como una concesión incluida automáticamente en otro permiso.

## Dependencias de configuración de integración, autor y administrador

### Configurar la experiencia de recomendación

Sigue a [Recommendations en Adobe Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/introduction/recommendations-adobe-learning-manager) para el flujo de trabajo de configuración de la cuenta.

1. **Administrador:** Abra Recommendations en la aplicación de administrador. Utilice el flujo de trabajo Actualizar y Continuar cuando corresponda y, a continuación, configure el producto, la función y los criterios de nivel necesarios para la cuenta.
2. **Administrador:** Agregue los valores de criterios deseados y revise su estado activo. La configuración de productos documentada comienza con al menos dos productos. Esto es diferente del requisito de POST del alumno de al menos una opción por familia habilitada; siga el flujo de trabajo de configuración de criterios de función de la cuenta para los valores de función.
3. **Administrador y éxito del cliente:** Prepare datos de formación y de usuarios de recomendaciones mediante el flujo de trabajo de CSV documentado y coordine las cargas necesarias.
4. **Autor:** Asigne productos, funciones y el nivel aplicable en la configuración del curso de formación. Consulte la publicación de la formación y las asignaciones de recomendaciones previstas.
5. **Administrador:** Revise la configuración y los datos preparados antes de elegir Activar.
6. **Administrador de integración:** Registre la aplicación con los permisos de alumno necesarios. Confirmar que el alumno previsto autoriza la aplicación.
7. **Desarrollador:** Empieza con llamadas de GET de productos, funciones y preferencias personales limpias antes de enviar los cambios.

>[!IMPORTANT]
>
>La operación del DELETE de preferencias no revierte la configuración de recomendación de la cuenta. Utilice un proceso de configuración de cuenta aprobado y una cuenta de prueba para los cambios de integración.

La función de recomendación de producto, función y nivel no está disponible en entornos autorizados por FedRAMP.

### Mapa de dependencias de configuración a API

| Comprobación del propietario y la interfaz | Efecto API | Qué comprobar |
| --- | --- | --- |
| Administrador: Configuración de Recommendations y puesta en marcha | Disponibilidad de operaciones de recomendación vigiladas | La configuración por sí sola no es lo mismo que activar la función |
| Administrador: Familias de productos y funciones habilitadas | Qué listas y familias de cargas se aplican | POST requiere una selección no vacía para cada familia habilitada; no enviar una familia con discapacidad |
| Administrador: Asociación de niveles | Si los niveles pertenecen a productos o funciones | Enviar niveles solo para la familia asociada, con un valor permitido como máximo por opción |
| Administrador: Valores activos de producto y función | Los criterios que aparecen en las lecturas de la API y que se pueden seleccionar | Un valor puede existir en la interfaz de usuario sin estar activo; valores recién añadidos tras el inicio activo inactivo |
| Administrador: Acceso al catálogo y configuración de criterios visibles para el alumno | Resultados predeterminados de búsquedas de productos y funciones | Compruebe los catálogos disponibles del alumno y la visibilidad de los criterios prevista |
| Autor: Configuración de formación y asignaciones de recomendaciones | Los productos, funciones y niveles que describen la formación | Confirme la asignación prevista en lugar de cambiar las preferencias del alumno para compensar la configuración de formación incorrecta |
| Administrador de integración: Aplicaciones y permisos de OAuth | Autorización de lectura y escritura | Seleccione los permisos del alumno; una concesión de administrador no autoriza estos puntos finales |
| Alumno: Configuración de Recommendations | Los productos, funciones y niveles seleccionados del alumno. | Las selecciones personales son independientes de las definiciones de criterios de toda la cuenta |
| Alumno: No se recomienda esto | Exclusión de formación específica del alumno | Guardar un curso de formación e ignorar una recomendación son acciones diferentes |

### Límites de IU y API

Los administradores gestionan la configuración global de recomendaciones y los valores de criterios. Los autores gestionan las asignaciones de formación. Los alumnos eligen sus propias preferencias y exclusiones de recomendaciones.

Estas ocho API no crean criterios globales, ni cambian el nombre de los criterios, ni tampoco la asociación a nivel de cuenta, ni publican formación, ni otorgan funciones de cuenta, ni exponen la interfaz de edición de preferencias en bloque de un administrador. La detección de objetos de aprendizaje administrativo de solo lectura sigue siendo una función de API independiente.

## Autenticación, regiones, privacidad y seguridad de escritura

### Prueba en la referencia de la API Swagger

Abra la referencia correspondiente a la región en la que se encuentre su cuenta. Utilice el mismo host regional para las solicitudes de autorización y API de OAuth.

| Región | Referencia de API Swagger | Host de API |
| --- | --- | --- |
| US | [Abrir la referencia de la API de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| UE | [Abrir la referencia de la API de la UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [Abrir la referencia de API de APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| Francia | [Abrir la referencia de la API de Francia](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. En **Seleccionar rol**, elija **Alumno**. El grupo de criterios de recomendación no está disponible en Administración.
2. Seleccione **Autorizar** y autorice la aplicación para el alumno y la cuenta previstos. Los ámbitos de OAuth son concesiones de aplicaciones, no simplemente las funciones visibles en el perfil de un usuario.
3. Expanda **criterios de recomendación** y seleccione una operación. Introduzca la ruta de acceso y los valores de consulta necesarios. En las preferencias de POST o PATCH, sustituya los ID de muestra y pegue el cuerpo de JSON en el campo del cuerpo.
4. Seleccione **Probar!**. Esto envía una petición real. Utilice una cuenta de prueba para los cambios de preferencias y de lista de omisión.
5. Inspect **Request URL**, el valor **Curl** generado, el estado HTTP y la respuesta. Compruebe el host regional y la ruta completa antes de diagnosticar un problema de carga útil.
6. Elimine los tokens, los datos personales y las direcciones URL devueltas confidenciales de los detalles de URL de solicitud, Curl y respuesta antes de compartirlos. Un cuerpo vacío es normal para las escrituras exitosas enumeradas en esta guía.

El valor de Curl generado es útil para inspeccionar lo que ha enviado la referencia. Esta guía utiliza ejemplos de HTTP y JSON en lugar de ejemplos de línea de comandos.

### Encabezados

Utilice un token de acceso de alumno válido con los permisos necesarios. Los valores de encabezado siguientes son marcadores de posición:

```http
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para solicitudes de POST de preferencias y PATCH, utilice también:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

El POST de omisiones y ambas operaciones del DELETE tienen **ningún cuerpo de solicitud**. No convierta sus entradas de ruta o consulta en una carga JSON.

### Privacidad y privilegios mínimos

- Utilice un token individual para un alumno totalmente registrado e iniciado sesión. No utilice un token de alumno compartido para atender a usuarios anónimos.
- Mantener las comprobaciones de autorización en la aplicación. Un ID de usuario proporcionado por el llamador no permite editar las preferencias de otro alumno.
- Recupere únicamente la información necesaria para el flujo de trabajo. Las opciones de preferencias pueden revelar los intereses o el contexto empresarial de una persona.
- No exponga tokens de portador, secretos de aplicación, perfiles de usuario completos ni diagnósticos de respuestas confidenciales en registros o ejemplos de soporte.
- Trate las URL de recursos relacionados y de imágenes devueltas según la política de origen aprobado de la aplicación. No adjunte credenciales de alumno a direcciones URL devueltas arbitrariamente.

### Seguridad de escritura

Registre el alumno deseado, los ID seleccionados y la operación antes de enviar un cambio. Lea las preferencias actuales antes de un POST de reemplazo. Guarde las opciones que el alumno tenga intención de conservar en el cuerpo de sustitución.

Después de escribir una preferencia, use GET /users/{userId}/recommendationPreferences con learner:read para comparar los ID y niveles devueltos con el resultado deseado. Una respuesta 202 no es un cuerpo de recurso actualizado. Antes de repetir una escritura después de un resultado de red incierto, inspeccione el estado actual relevante y evite repetir una acción ciegamente.

Distinguir la eliminación de una preferencia personal, la eliminación de la lista personal de omisiones y los cambios en los criterios globales de cuenta. Son diferentes flujos de trabajo con diferentes propietarios.

## Convenciones, cargas útiles, paginación e información relacionada

### Identificadores y envolventes de recursos

Las búsquedas de productos y funciones devuelven una matriz en `data`. Una lectura de preferencia devuelve un objeto en `data`. Lea `type` y `id` antes de interpretar los atributos.

| Recurso | Tipo de recurso | ejemplo de identificador | Valores ordinarios |
| --- | --- | --- | --- |
| Criterio de producto | recommendationProduct | recommendationProducto:2101 | data[index].attributes.name, descripción, imageUrl |
| Criterio de función | recommendationRole | recommendationRole:3101 | data[index].attributes.name, descripción, imageUrl |
| Preferencias del alumno | userRecommendationsPreferences | userRecommendationsPreferences:89701 | data.attributes.products y data.attributes.roles |

Un Id. de recurso de preferencias no es el mismo que el Id. de usuario de su ruta. Copie el ID de usuario de GET/usuario y el ID de preferencia de las preferencias del usuario GET. Utilice los identificadores de criterio devueltos por la lista de productos o funciones adecuada.

Los ejemplos usan ID ficticios y respuestas abreviadas. Reemplace los valores por las identificadores devueltas y la configuración de su cuenta antes de enviar una solicitud.

### Sustitución, actualización y eliminación de preferencias

| Acción | Operación | Cómo conservar otras opciones |
| --- | --- | --- |
| Sustituir las selecciones de producto y función del alumno | Preferencias de POST | Incluye todas las opciones que el alumno tenga intención de conservar para cada familia habilitada |
| Añadir o actualizar selecciones concretas | Preferencias de PATCH | Proporcione las opciones para agregar o actualizar; las matrices de familia omitidas o vacías no cambian otras selecciones |
| Eliminar los criterios seleccionados | Preferencias del DELETE con id | Especifique el producto o ID de función que desea quitar; las selecciones restantes permanecen en su lugar |
| Excluir un curso de formación de este alumno (&quot;No recomendar esto&quot;) | POST ignorar | Cambiar sólo la exclusión del llamador para ese objeto de aprendizaje; aplicado por `POST /learningObjects/query` con `filter.excludeIgnoredRecommendations=true` |
| Eliminar esa exclusión | DELETE ignorar | Utilizar el mismo ID de objeto de aprendizaje completo |

El POST y el PATCH aceptan un cuerpo JSON. Las dos operaciones de omitir y el DELETE de preferencias no lo hacen.

Cuando un criterio proporcionado admita niveles, incluya el nivel deliberadamente. Al omitir o vaciar su matriz `levels` en el PATCH no se conserva un nivel anterior: el nivel almacenado se borra y la preferencia leer usa `ADVANCED` cuando los niveles están habilitados para esa familia.

### Paginación y ordenación

Estas ocho operaciones no admiten `page[limit]`, `page[offset]`, `page[cursor]` o `sort`. Las búsquedas de producto y función devuelven la colección aplicable; use `ids` para lotes específicos de criterios conocidos, no como cursor de página.

No agregue parámetros de paginación de otra familia de API. Un parámetro de página no admitido puede desencadenar la validación de solicitudes sin limitar esta colección. No hay ningún valor predeterminado de tamaño de página, techo de desplazamiento admitido ni cursor de continuación que implementar para esta familia.

Para la detección de ID a través de una API diferente, siga las instrucciones de paginación del punto final. Un cursor de otra API es un valor de continuación para su secuencia de lectura, no un punto de control de sincronización duradero.

### Límites y tasas de lotes

- La búsqueda de productos, la búsqueda de funciones y el DELETE de preferencias aceptan como máximo **10 identificadores de consulta separados por comas** por llamada. Los identificadores repetidos siguen contando en el límite de la consulta.
- La búsqueda de productos solo acepta identificadores de productos; la búsqueda de funciones sólo acepta identificadores de funciones. El DELETE de preferencias puede combinar los ID de producto y de función en la misma consulta.
- El límite de 10 ID no es una solicitud para los primeros diez criterios de cuenta y no es una configuración de página más grande. No aplique los límites de una familia de API no relacionada a estas llamadas.
- Cada operación publica **15 solicitudes por minuto**. Incluya la detección de ID, lecturas de preferencias y confirmación de escritura deliberada en el presupuesto de la solicitud.

### Selección de campo

Las tres operaciones de GET admiten la selección de campos hasta `fields[resourceType]`. Este parámetro no aparece en las tablas de parámetros de operación en la referencia de API. Los nombres de campo son los nombres de API del modelo, no las etiquetas de interfaz de usuario con nombre cambiado.

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?fields[recommendationProduct]=name,description,imageUrl
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?fields[recommendationRole]=name,description,imageUrl
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences?fields[userRecommendationPreferences]=products,roles
```

Utilice los nombres de campo del modelo enumerados, no las rutas de acceso de contenedor JSON como data.attributes.name. La selección de campos no agrega un campo que falta, expande un recurso relacionado ni concede permisos adicionales. Comience sin él cuando diagnostique valores ausentes. Si selecciona campos en un modelo de criterio incrustado, conserve su `id` para la coincidencia posterior.

### Incluir asistencia e información relacionada

**Ninguna de estas ocho operaciones admite la expansión.** Un modelo que enumera una relación no hace que `include` esté disponible en su extremo. Los productos y roles de preferencias son atributos incrustados, no un gráfico de relaciones incluido.

| # | Operación | El alumno incluye | Operación de administrador e incluir | Forma compatible de leer información relacionada |
| --- | --- | --- | --- | --- |
| 1 | GET/recommendationProducts | No admitido | No admitido | Leer atributos de búsqueda y cualquier vinculación de página devuelta; no hay expansión de páginas mediante esta operación |
| 2 | GET/recommendationRoles | No admitido | No admitido | Leer atributos de búsqueda y cualquier vinculación de página devuelta; no hay expansión de páginas mediante esta operación |
| 3 | GET /users/{userId}/recommendationPreferences | No admitido | No admitido | Lea los productos/funciones incrustados y, a continuación, utilice sus ID en los puntos finales de búsqueda independientes |
| 4 | POST /users/{userId}/recommendationPreferences | No admitido | No admitido | Lea con las preferencias de sí mismo del GET; a continuación, realizar búsquedas específicas de producto/función |
| 5 | PATCH /users/{userId}/recommendationPreferences | No admitido | No admitido | Lea con las preferencias de sí mismo del GET; a continuación, realizar búsquedas específicas de producto/función |
| 6 | DELETE /users/{userId}/recommendationPreferences | No admitido | No admitido | Leer las opciones restantes con las preferencias del usuario GET |
| 7 | POST /recommendationPreferences/learningObjects/{loId}/ignore | No admitido | No admitido | Inspect la formación con la GET de objetos de aprendizaje independientes y revise la experiencia de recomendación del alumno |
| 8 | DELETE /recommendationPreferences/learningObjects/{loId}/ignore | No admitido | No admitido | Utilice el ID de objeto de aprendizaje capturado anteriormente; no se devuelve ningún recurso de lista de omisión |

No envíes `include=products`, `include=roles` ni `include=pages` esperando expansión. No hay rutas de inclusión anidadas compatibles en esta familia. Agregar una consulta no admitida no es una forma de autorizar la información relacionada.

#### Paso A: comenzar con una preferencia de lectura limpia

En este ejemplo se supone que los productos y roles están habilitados y que los niveles están asociados a roles.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        },
        {
          "id": "recommendationProduct:2102",
          "name": "Workflow Tools"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

Lea las claves exactas:

| Información | Ruta JSON | Significado |
| --- | --- | --- |
| Identidad de preferencia | data.type y data.id | userRecommendationsPreferences y su identificador devuelto completo |
| Productos seleccionados | data.attributes.products | Objetos de elección de producto incrustados |
| Identificador del producto | data.attributes.products[index].id | Un ID para una búsqueda de producto posterior |
| Nombre para mostrar del producto | data.attributes.products[index].name | El nombre asociado a esa opción |
| Roles seleccionados | data.attributes.roles | Objetos de elección de función incrustados |
| Identificador de roles | data.attributes.roles[index].id | Un Id. para una búsqueda de función posterior |
| Nivel de rol seleccionado | data.attributes.roles[index].levels[0] | El único nivel de preferencia efectivo, cuando se habilitan los niveles de función |

No hay ninguna matriz `included` de nivel superior en este ejemplo y no hay `data.relationships.products` ni `data.relationships.roles` que recorrer. No mueva los objetos incrustados a la vinculación de relaciones en un cuerpo de solicitud.

#### Paso B: leer los productos seleccionados en una llamada independiente

Copie los Id. de producto de `data.attributes.products` y consulte el extremo del producto, usando como máximo diez Id.:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102"
  },
  "data": [
    {
      "id": "recommendationProduct:2101",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Data Platform",
        "description": "Data preparation and analytics",
        "imageUrl": "https://example.com/images/data-platform.png"
      }
    },
    {
      "id": "recommendationProduct:2102",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Workflow Tools",
        "description": "Process design and automation"
      }
    }
  ]
}
```

Para cada producto seleccionado, haga coincidir su identificador exacto con un objeto de búsqueda cuyo `type` sea `recommendationProduct`. Por ejemplo, la opción con el identificador `recommendationProduct:2102` coincide con el recurso del producto con el mismo identificador y tipo. Lea el `attributes.description` o `attributes.imageUrl` del objeto coincidente cuando esté presente.

El par es **(tipo, id)**. Una opción de producto incrustado no necesita su propia propiedad de tipo: el campo `products` identifica el tipo de búsqueda esperado. No trate `data[0]` como cada opción ni use el sufijo numérico como identidad.

#### Paso C: leer los roles seleccionados por separado

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101"
  },
  "data": [
    {
      "id": "recommendationRole:3101",
      "type": "recommendationRole",
      "attributes": {
        "name": "Data Analyst",
        "description": "Business analysis and reporting"
      }
    }
  ]
}
```

Use el tipo esperado `recommendationRole` y el identificador de opción exacto para encontrar el recurso de rol. Su descripción pertenece a `data[index].attributes.description`. El nivel seleccionado por el alumno pertenece a la opción de preferencias incrustadas; no lo reemplace por un nivel supuesto de la búsqueda de roles.

#### Claves anidadas, vinculación de página y valores ausentes

- `data.attributes.roles[index].levels[0]` es una ruta de acceso de respuesta JSON para leer, no un valor de inclusión.
- Si una búsqueda de producto o función contiene `data[index].relationships.pages.data`, lea cada una de las `type` y `id` devueltas como vinculación de página. Esos identificadores provienen de esa respuesta de búsqueda. No son contenido de página completa y esta familia no los expande con include.
- Ninguna vinculación de página en una respuesta no es prueba de que no existe ninguna página. Sin URL de imagen no es una instrucción para inventar una.
- Si un criterio seleccionado no aparece en su búsqueda de criterios activos, manténgalo sin resolver y revise los criterios activos con el administrador. No fabrique atributos ni los una a un ID diferente.
- Un alumno sin opciones devueltas puede seguir teniendo un recurso de preferencias con atributos vacíos. Falta `products` o `roles`, no significa que falte el recurso de preferencias.

#### Tipos de objetos de aprendizaje

Las respuestas de preferencias y criterios tienen tipos de recursos primarios fijos. Para la detección de objetos de aprendizaje, el tipo principal es `learningObject`, mientras que `attributes.loType` distingue un curso, una ruta de aprendizaje o una certificación:

```json
{
  "data": [
    {
      "id": "course:4101",
      "type": "learningObject",
      "attributes": {
        "loType": "course"
      }
    },
    {
      "id": "learningProgram:4201",
      "type": "learningObject",
      "attributes": {
        "loType": "learningProgram"
      }
    },
    {
      "id": "certification:4301",
      "type": "learningObject",
      "attributes": {
        "loType": "certification"
      }
    }
  ]
}
```

Para una llamada de omitir, copie el `id` devuelto completo, como `learningProgram:4201`. No sustituya `learningObject` como prefijo de identificador. Las operaciones de ignorar aceptan los tres tipos de formación que se muestran aquí, no las ayudas de trabajo.

## Campo de recurso y referencia de relación

### Campos de búsqueda de producto y función

| Clave o campo JSON | Tipo | Descripción y uso |
| --- | --- | --- |
| data[].id | Cadena | ID de criterio completo; obtenerlo del producto o función coincidente GET |
| data[].type | Cadena | recommendationProduct o recommendationRole; úsalo junto con id |
| data[].attributes.name | Cadena | Nombre para mostrar del criterio |
| data[].attributes.description | Cadena, cuando esté presente | Descripción del criterio |
| data[].attributes.imageUrl | Cadena, cuando esté presente | URL de imagen devuelta; una example.com URL en esta guía es ilustrativa |
| niveles | Campo de matriz que se muestra en la referencia de API | Las respuestas de búsqueda de producto/función no proporcionan el nivel seleccionado por el alumno; leer el recurso de preferencias para esa información |
| data[].relations.pages.data | matriz de identificadores, cuando esté presente | Vinculación de página con tipo e id devueltos; no se admite incluir expansión en estas operaciones |
| links.self | Cadena | La dirección URL de solicitud de recurso actual |

No cree un selector de nivel suponiendo que `levels` lo devolverá una búsqueda de producto o función. Utilice los nombres de nivel permitidos y la asociación de nivel de la cuenta. Estas operaciones de búsqueda no configuran esa asociación.

### Campos de lectura de preferencias

| Clave JSON | Tipo | Descripción y uso |
| --- | --- | --- |
| data.id | Cadena | Complete userRecommendationsPreferences ID; copiarlo en los órganos de POST/PATCH de preferencias |
| data.type | Cadena | userRecommendationsPreferences |
| data.attributes.products | Matriz de objetos incrustados, cuando está presente | Selecciones de productos activas para el alumno |
| data.attributes.products[].id | Cadena | ID de producto de GET /recommendationProducts |
| data.attributes.products[].name | Cadena, cuando esté presente | Mostrar el nombre del producto seleccionado |
| data.attributes.products[].levels | Matriz de cadenas, cuando corresponda | Un nivel de preferencia efectivo si los niveles de producto están activados |
| data.attributes.roles | Matriz de objetos incrustados, cuando está presente | Selecciones de funciones activas para el alumno |
| data.attributes.roles[].id | Cadena | Id. de rol de GET /recommendationRoles |
| data.attributes.roles[].name | Cadena, cuando esté presente | Nombre para mostrar del rol seleccionado |
| data.attributes.roles[].levels | Matriz de cadenas, cuando corresponda | Un nivel de preferencia efectivo si los niveles de función están activados |

Solo la familia asociada utiliza niveles. Si esa familia tiene una selección sin un nivel almacenado, su preferencia de lectura utiliza `ADVANCED`. Una selección no es una prueba de que el alumno pueda acceder a todos los cursos de formación asociados a ese criterio.

### Campos de solicitud de preferencias

| Clave JSON | Tipo | requisito del POST | uso del PATCH |
| --- | --- | --- | --- |
| datos | Objeto | Obligatorio | Obligatorio |
| data.id | Cadena | Obligatorio; utilice la preferencia propia data.id de GET | Obligatorio; usar el mismo ID de preferencia del alumno |
| data.type | Cadena | Obligatorio; userRecommendationsPreferences | Obligatorio; userRecommendationsPreferences |
| data.attributes | Objeto | Proporcionar las familias de criterios activadas | Proporcione las opciones para agregar o actualizar |
| data.attributes.products | Matriz de objetos | No vacío cuando los criterios de producto están activados | Omitido/vacío deja sin cambios las opciones de productos |
| data.attributes.products[].id | Cadena | Obligatorio en cada elección de producto; copia de búsqueda de producto | Obligatorio en cada elección de producto suministrada |
| data.attributes.products[].levels | Matriz de cadenas | Opcional sólo cuando los niveles pertenezcan a productos; como máximo un valor | La opción suministrada sin un nivel borra su nivel almacenado |
| data.attributes.roles | Matriz de objetos | No está vacío cuando los criterios de función están habilitados | Omitido/vacío deja sin cambios las opciones de rol |
| data.attributes.roles[].id | Cadena | Obligatorio en cada elección de función; copiar de búsqueda de roles | Obligatorio en cada opción de rol proporcionada |
| data.attributes.roles[].levels | Matriz de cadenas | Opcional sólo cuando los niveles pertenecen a roles; como máximo un valor | La opción suministrada sin un nivel borra su nivel almacenado |

No envíe nombres de criterios globales, descripciones, imágenes o relaciones de página para cambiar sus definiciones mediante una escritura de preferencias. Utilice únicamente los campos de selección que se muestran aquí. Estas escrituras no actualizan las calificaciones de habilidades o recomendaciones.

## Extremo 1

**GET /recommendationProducts**

Cargue los criterios de producto o tema de la selección de preferencias de un alumno. Utilice las búsquedas de ID centrados para leer los metadatos de los criterios ya seleccionados por el alumno.

**Alumno:** alumno:read. **Administrador:** No Compatible. **Velocidad admitida:** 15 solicitudes por minuto. **Cuerpo de la solicitud:** No hay cuerpo.

### Requisitos previos y parámetros

Para una lista limpia, la experiencia de recomendación debe estar activa y los criterios de producto deben estar activados. El administrador es propietario de la configuración de recomendación y los valores activos; los resultados predeterminados del alumno también dependen de la visibilidad configurada, el acceso al catálogo y las asignaciones de formación.

| Parámetro | Ubicación y tipo | Obligatorio | Valores predeterminados o permitidos | Uso |
| --- | --- | --- | --- | --- |
| ids | Consulta; ID de cadena separados por comas | No | Omitido; máximo 10 | Use ID de producto de recomendación completa de los datos de este extremo[].id; Los identificadores de función no se aceptan aquí |
| filter.showAllRecommendationsCriteria | Consulta; Booleano | No | false; verdadero o falso | Sin ID, true lee todos los criterios de producto activos para la cuenta en lugar de aplicar el filtrado del catálogo de alumnos |
| fields[recommendationProduct] | Consulta; nombres de campo separados por comas | No | Omitido; id, nombre, descripción, imageUrl, páginas, niveles | Selección de campo opcional; no aparece en la tabla de parámetros de referencia de API de esta operación |

Cuando el id está presente, elige directamente los criterios solicitados; se omite el parámetro show-all. Una búsqueda de ID explícita permanece restringida a los criterios del producto activo en la cuenta, pero no ejecuta el paso de detección de ID visible predeterminado. Comience con la llamada de limpieza para comprobar la disponibilidad del producto en lugar de usar los ID como comprobación de la configuración de las funciones.

### Solicitud y respuesta limpias

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts
```

**200 OK**, respuesta abreviada:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationProducts"
  },
  "data": [
    {
      "id": "recommendationProduct:2101",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Data Platform",
        "description": "Data preparation and analytics",
        "imageUrl": "https://example.com/images/data-platform.png"
      }
    },
    {
      "id": "recommendationProduct:2102",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Workflow Tools",
        "description": "Process design and automation"
      }
    }
  ]
}
```

Lea cada objeto `data[index].id` y confirme `data[index].type = recommendationProduct`. Utilice ese ID completo en una selección de productos o en una búsqueda posterior. Los valores descriptivos están por debajo de `attributes`.

### Búsqueda centrada y búsqueda todo activo

Copiar ID de la lista de productos:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102
```

Para recuperar los criterios de producto de la cuenta activa sin filtrar el catálogo de alumnos, omita los ID y utilice el parámetro de consulta pública:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?filter.showAllRecommendationCriteria=true
```

La descripción de la referencia de API menciona un filtro recommendationCriteria. Esta operación no requiere dicho parámetro adicional; utilice showAllrecommendationCriteria directamente como se muestra arriba. No incluye valores inactivos o retirados y no concede acceso a la formación.

### Paginación, ordenación, inclusiones y advertencias

- No se admite la paginación, ordenación ni expansión de inclusión. El límite de 10 ID es un límite de lote de consulta, no el tamaño máximo de colección sin filtrar.
- Se rechazan los identificadores mal formados. Los identificadores con el formato correcto que faltan, están inactivos o pertenecen a otra cuenta se omiten del resultado; una búsqueda puede devolver `data: []` con 200.
- No suponga que el campo del modelo de niveles anunciado está relleno por esta búsqueda. Lea los niveles seleccionados de las preferencias del alumno y utilice la asociación de niveles de la cuenta.
- Las definiciones de productos globales se administran en la aplicación de administración. Preference escribe determinados productos; no los cambian de nombre ni los editan.
- Lea la vinculación de página opcional solo cuando esté presente. Una relación de páginas no agrega un parámetro include.

### Errores y solución de problemas

| resultado HTTP | Condición | Resolución de problemas |
| --- | --- | --- |
| 401 | Credenciales o contexto de administrador no válidos | [Credenciales y rol efectivo](#credentials-and-effective-role) |
| 400 | Criterios de producto no disponibles en una lista limpia | [Familia de criterios de búsqueda deshabilitada](#disabled-lookup-criterion-family) |
| 400 | ID de producto mal formados | [Id. de criterio de búsqueda incorrectos](#malformed-lookup-criterion-ids) |
| 400 | Más de 10 identificadores de consulta | [Límite de ID de consulta](#query-id-limit) |
| 400 | Selector de campo no válido | [Clave de selector de campo incorrecta](#incorrect-field-selector-key) y [valor](#incorrect-field-selector-value) |
| 200 con datos vacíos | No hay criterios activos coincidentes en este resultado | [Búsqueda de criterio vacía](#empty-criterion-lookup) |

Para ver los errores de encabezado, consulte [Tipos de medios no compatibles](#unsupported-media-types).

## Extremo 2

**GET /recommendationRoles**

Cargar criterios de función de negocio para la selección de preferencias del alumno. Se puede cambiar el nombre de una función de recomendación en la interfaz de usuario y no es una función de permisos de cuenta de ALM.

**Alumno:** alumno:read. **Administrador:** No Compatible. **Velocidad admitida:** 15 solicitudes por minuto. **Cuerpo de la solicitud:** No hay cuerpo.

### Requisitos previos y parámetros

Para una lista limpia, la experiencia de recomendación debe estar activa y los criterios de función deben estar activados. El administrador controla la familia activada, los valores activos y la visibilidad del alumno. Los autores mantienen las asignaciones de formación pertinentes.

| Parámetro | Ubicación y tipo | Obligatorio | Valores predeterminados o permitidos | Uso |
| --- | --- | --- | --- | --- |
| ids | Consulta; ID de cadena separados por comas | No | Omitido; máximo 10 | Use identificadores de función de recomendación completos de los datos de este extremo[].id; No se aceptan ID de producto aquí |
| filter.showAllRecommendationsCriteria | Consulta; Booleano | No | false; verdadero o falso | Sin ID, true lee todos los criterios de función activos para la cuenta en lugar de aplicar el filtrado del catálogo de alumnos |
| fields[recommendationRole] | Consulta; nombres de campo separados por comas | No | Omitido; id, nombre, descripción, imageUrl, páginas, niveles | Selección de campo opcional; no aparece en la tabla de parámetros de referencia de API de esta operación |

Cuando id está presente, se omite el parámetro show-all. Las búsquedas explícitas siguen restringiendo los resultados a los criterios de función activos en la cuenta, pero omiten el paso predeterminado de detección de ID visible y su comprobación de habilitación de función. Utilizar una llamada de lista limpia al comprobar la configuración.

### Solicitud y respuesta limpias

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles
```

**200 OK**, respuesta abreviada:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationRoles"
  },
  "data": [
    {
      "id": "recommendationRole:3101",
      "type": "recommendationRole",
      "attributes": {
        "name": "Data Analyst",
        "description": "Business analysis and reporting"
      }
    },
    {
      "id": "recommendationRole:3102",
      "type": "recommendationRole",
      "attributes": {
        "name": "Integration Specialist",
        "description": "Connecting business applications"
      }
    }
  ]
}
```

Lea `data[index].id` y `data[index].type = recommendationRole`. Use estos identificadores en `attributes.roles` para las escrituras de preferencias, no como asignaciones de funciones de cuenta de usuario.

### Búsqueda centrada y búsqueda todo activo

Copie los ID de función de la lista de funciones:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101,recommendationRole:3102
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?filter.showAllRecommendationCriteria=true
```

Utilícelos como alternativas independientes. La segunda llamada omite los ID y recupera los criterios de la función de cuenta activa sin filtrar el catálogo de alumnos. No se necesita ningún filtro recommendationCriteria adicional, aunque la descripción de la referencia de API mencione uno.

### Paginación, ordenación, inclusiones y advertencias

- No se admite la paginación, ordenación ni expansión de inclusión. Una colección sin filtrar no es una página de diez registros.
- Los identificadores de función mal formados no superan la validación. Se omiten los identificadores de cuentas faltantes, inactivas o cruzadas con el formato correcto, lo que puede dar como resultado una matriz 200 vacía.
- Las búsquedas no proporcionan el nivel de función seleccionado del alumno. Las lecturas de preferencias llevan el nivel seleccionado cuando los niveles están asociados a roles.
- Si los niveles pertenecen a productos, no adjunte niveles a las opciones de funciones de POST o PATCH.
- Una función seleccionada no concede acceso a la formación ni permiso para actuar como administrador, autor u otro usuario.

### Errores y solución de problemas

| resultado HTTP | Condición | Resolución de problemas |
| --- | --- | --- |
| 401 | Credenciales o contexto de administrador no válidos | [Credenciales y rol efectivo](#credentials-and-effective-role) |
| 400 | Criterios de función no disponibles en una lista limpia | [Familia de criterios de búsqueda deshabilitada](#disabled-lookup-criterion-family) |
| 400 | ID de función mal formados | [Id. de criterio de búsqueda incorrectos](#malformed-lookup-criterion-ids) |
| 400 | Más de 10 identificadores de consulta | [Límite de ID de consulta](#query-id-limit) |
| 400 | Selector de campo no válido | [Clave de selector de campo incorrecta](#incorrect-field-selector-key) y [valor](#incorrect-field-selector-value) |
| 200 con datos vacíos | No hay criterios activos coincidentes en este resultado | [Búsqueda de criterio vacía](#empty-criterion-lookup) |

Para ver los errores de encabezado, consulte [Tipos de medios no compatibles](#unsupported-media-types).

## Extremo 3

**GET /users/{userId}/recommendationPreferences**

Lea las preferencias de funciones y productos actuales del alumno que ha iniciado sesión. Utilice esta llamada antes de un POST de sustitución y para confirmar los cambios de preferencias admitidos.

**Alumno:** alumno:read; solo uno mismo. **Administrador:** No Compatible. **Velocidad admitida:** 15 solicitudes por minuto. **Cuerpo de la solicitud:** No hay cuerpo.

### Requisitos previos y parámetros

La experiencia de recomendación debe estar activa. Obtenga el ID de usuario del autor de la llamada con el mismo token de alumno:

```http
GET https://learningmanager.adobe.com/primeapi/v2/user
```

Respuesta de identidad abreviada:

```json
{
  "data": {
    "id": "89701",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    }
  }
}
```

| Parámetro | Ubicación y tipo | Obligatorio | Origen o valores permitidos | Uso |
| --- | --- | --- | --- | --- |
| userId | Ruta; cadena | Sí | GET/usuario: data.id | Debe identificar al propio alumno del token |
| fields[userrecommendationPreferences] | Consulta; nombres de campo separados por comas | No | id, productos, funciones | Selección de campo opcional; omitir para la respuesta limpia |

No hay ningún permiso de lectura de usuario arbitrario en este extremo. Un token de administrador no puede leer las preferencias de otra persona a través de esta ruta.

### Solicitud y respuesta limpias

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
```

**200 Aceptable**, respuesta abreviada para una cuenta con niveles asociados a roles:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        },
        {
          "id": "recommendationProduct:2102",
          "name": "Workflow Tools"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

Copie `data.id` para el cuerpo del POST o PATCH del mismo alumno. La ruta de acceso usa `89701`, mientras que el cuerpo usa el identificador `userRecommendationPreferences:89701` devuelto.

Si no se devuelve ninguna opción, el recurso de preferencias puede seguir estando presente:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {}
  }
}
```

Utilice esta GET para obtener el ID de recurso de preferencia antes de que el alumno escriba por primera vez. No considere los atributos vacíos como un usuario que falta o como un recurso de preferencias que falta.

### Paginación, ordenación, inclusiones y advertencias

- Se trata de una lectura de un solo recurso, sin paginación ni parámetros de ordenación.
- No se admite la expansión de inclusión. Los productos y funciones se incrustan en `data.attributes.products` y `data.attributes.roles`.
- Para descripciones o imágenes, use sus identificadores completos en llamadas de producto o función independientes, como se explica en [el tutorial de información relacionada](#include-support-and-related-information).
- Solo se devuelven los criterios activos como opciones de producto y rol. No equipare una opción ausente con una definición global que falta.
- Una selección almacenada sin un nivel se lee como `ADVANCED` cuando esa familia tiene niveles habilitados. Los niveles se omiten para una familia sin asociación de niveles.
- Esta respuesta no enumera los cursos de formación omitidos y no es una fuente de resultados de recomendaciones.

### Errores y solución de problemas

| resultado HTTP | Condición | Resolución de problemas |
| --- | --- | --- |
| 401 | Credenciales o contexto de administrador no válidos | [Credenciales y rol efectivo](#credentials-and-effective-role) |
| 400 | El ID de usuario difiere del alumno del token | [Id. de usuario y preferencia de solo uso](#self-only-user-and-preference-ids) |
| 400 | La experiencia de recomendación no está activa | [La característica de recomendación no está activa](#recommendation-feature-not-live) |
| 400 | Selección de campo no válida | [Clave de selector de campo incorrecta](#incorrect-field-selector-key) y [valor](#incorrect-field-selector-value) |
| 400 | Encabezado de aceptación incorrecto | [Tipos de medios no compatibles](#unsupported-media-types) |

Un recurso de autopreferencia existente con atributos vacíos es una lectura correcta, no un error que reparar en la IU del administrador o autor.

## Extremo 4

**POST /users/{userId}/recommendationPreferences**

Cree o vuelva a crear las preferencias de funciones y productos del alumno. **Esta es una operación de reemplazo:** las selecciones de funciones y productos anteriores se quitan y se reemplazan por el conjunto proporcionado.

**Alumno:** alumno:write; solo uno mismo. **Administrador:** No Compatible. **Velocidad admitida:** 15 solicitudes por minuto. **Cuerpo de la solicitud:** JSON requerido. Use también el alumno :read para la detección de ID y la lectura.

### Requisitos previos e ID que se van a reemplazar

1. **Desarrollador:** Utilice GET/usuario con el token del alumno para obtener userId. Lea GET /users/{userId}/recommendationPreferences y copie su data.id para el cuerpo.
2. **Administrador:** Confirme que la experiencia de recomendación está activa e identifique todas las familias de criterios habilitadas.
3. **Administrador:** Para el ejemplo principal siguiente, los productos y las funciones deben estar habilitados, con niveles asociados a las funciones.
4. **Desarrollador:** Obtenga los identificadores de producto activos de GET /recommendationProducts y los identificadores de rol activos de GET /recommendationRoles. Reemplace todos los ID de muestra por esos valores de cuenta.
5. **Alumno y desarrollador:** Revise las selecciones existentes y la sustitución propuesta. Incluir todas las opciones de producto y función que el alumno tenga intención de conservar; cada familia habilitada necesita al menos una opción.

| Valor de muestra | Reemplazar por |
| --- | --- |
| Id. de usuario de ruta 89701 | GET/usuario: data.id para el alumno que ha iniciado sesión |
| Cuerpo usuarioRecomendaciónPreferencias:89701 | Preferencias de la propia GET: data.id para ese mismo alumno |
| recommendationProducto:2101 | Id. de producto devuelto por GET /recommendationProducts |
| recommendationRole:3101 | Identificador de función devuelto por GET /recommendationRoles |
| INTERMEDIO | El nivel de función permitido previsto del alumno para una cuenta en la que los niveles de función están habilitados |

Las escrituras de preferencias comprueban los ID de producto y función proporcionados con respecto a los criterios de cuenta activos. No crean nuevas definiciones a partir de nombres o ID y no conceden acceso a la formación relacionada.

### Parámetros

| Parámetro | Ubicación y tipo | Obligatorio | Uso |
| --- | --- | --- | --- |
| userId | Ruta; cadena | Sí | El ID de usuario propio del alumno de GET/usuario |
| carrocería | Cuerpo; objeto JSON | Sí | contenedor de datos con el id. de preferencia devuelto, type=userRecommendationsPreferences y atributos de elección de producto/función |

Utilice la [referencia de campo de solicitud](#preference-request-fields) detallada. El modelo de resumen de referencia de API no muestra todos los atributos de preferencias; mantenga el contenedor de datos completo y las matrices de atributos que se muestran a continuación.

### Método, trazado y cuerpo listo para pegar

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

Reemplace los ID de muestra y confirme los requisitos previos antes de pegar este JSON en el campo del cuerpo de la solicitud:

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

En este ejemplo se reemplazan las selecciones por un producto y una función en el nivel INTERMEDIATE. No es una instrucción anexar estas opciones al conjunto existente.

### Respuesta y confirmación correctas

```http
HTTP/1.1 202 Accepted
```

No hay **cuerpo de respuesta**. La referencia de API enumera 200 para esta operación; la respuesta correcta es 202 Aceptado. No analice un recurso de preferencias actualizado a partir de esta respuesta.

1. Llame a GET/users/89701/recommendationPreferences con learner:read.
2. Comparar los ID de producto y función devueltos con el reemplazo previsto. Las opciones omitidas en el reemplazo no se conservan.
3. Compruebe el nivel devuelto en la familia asociada. Utilice búsquedas independientes de productos o funciones para descripciones e imágenes.

Ejemplo de forma de selección después de la sustitución, abreviada:

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

### Organismos para otras configuraciones de cuenta

Utilice únicamente la variante que coincida con las familias habilitadas de la cuenta y la asociación de nivel. Cada objeto JSON siguiente es un **cuerpo de reemplazo**, no una actualización incremental. El método, los permisos de solo lectura, la ruta de acceso, los pasos de reemplazo del identificador y el procedimiento de lectura anterior se aplican a todas las variantes.

#### Productos solo con niveles de producto

**Requisitos previos:** Criterios de producto habilitados, criterios de función deshabilitados y niveles asociados con productos. Obtenga el ID del producto de GET /recommendationProducts.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "levels": [
            "BEGINNER"
          ]
        }
      ]
    }
  }
}
```

#### Roles sólo con niveles de rol

**Requisitos previos:** Criterios de rol habilitados, criterios de producto deshabilitados y niveles asociados con roles. Obtenga el identificador de función de GET /recommendationRoles.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

#### Productos y funciones sin niveles

**Requisitos previos:** Ambas familias habilitadas; ninguna familia usa niveles. Obtenga ambos ID de sus respectivos puntos finales de búsqueda.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

#### Productos y funciones con niveles de producto

**Requisitos previos:** Ambas familias habilitadas; niveles asociados a productos, no roles. Obtenga ambos ID de sus respectivos puntos finales de búsqueda.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "levels": [
            "ADVANCED"
          ]
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

En el caso de una sola familia habilitada sin niveles, omita el miembro levels del objeto choice de esa familia. No envíe una familia deshabilitada para satisfacer una muestra escrita para una configuración diferente.

### Paginación, ordenación, inclusiones y advertencias

- No se admite la paginación, ordenación ni inclusión de parámetros en esta escritura. La devolución de lectura y la búsqueda de metadatos son solicitudes independientes.
- Cada familia habilitada debe tener al menos una opción en POST. Una matriz vacía no es una forma de omitir una familia habilitada.
- Utilice una sola entrada por ID de criterio. Como máximo se acepta un nivel, y solo en la familia asociada.
- Mantenga los nombres, descripciones, direcciones URL de imágenes y vínculos de página fuera del cuerpo de escritura. No son actualizaciones de definiciones globales.
- Al reemplazar las preferencias, no se borra la recomendación del alumno de ignorar lista ni cambiar la configuración de recomendación de cuenta.

### Errores y solución de problemas

| resultado HTTP | Condición | Resolución de problemas |
| --- | --- | --- |
| 401 | Credenciales o función efectiva incorrectas | [Credenciales y rol efectivo](#credentials-and-effective-role) |
| 400 | La ruta o el ID de cuerpo de la preferencia no es del llamador | [Id. de usuario y preferencia de solo uso](#self-only-user-and-preference-ids) |
| 400 | La experiencia de recomendación no está activa | [La característica de recomendación no está activa](#recommendation-feature-not-live) |
| 400 | Falta una familia habilitada en POST | [Selecciones de POST necesarias](#required-post-selections) |
| 400 | Una familia suministrada está deshabilitada | [Familia de criterios de carga deshabilitada](#disabled-payload-criterion-family) |
| 400 | Niveles asignados a la familia incorrecta | [Niveles en la familia incorrecta](#levels-on-the-wrong-family) |
| 400 | ID seleccionados no válidos | [Id. de producto o función seleccionados no válidos](#invalid-selected-product-or-role-ids) |
| 400 | Valores de nivel múltiples o no válidos | [Varios niveles](#multiple-levels-for-one-choice) y [valor de nivel no válido](#invalid-level-value) |
| 400 | Entradas conflictivas para un ID | [Opciones duplicadas en conflicto](#conflicting-duplicate-choices) |
| 400 | Envolvente de cuerpo, tipos o JSON no válidos | [Falta objeto de datos](#missing-data-object), [tipo de atributo](#incorrect-attribute-type) y [cuerpo de JSON](#invalid-json-body) |

Para ver los errores de tipo de recurso y tipo de contenido, consulte [Tipos de medios no compatibles](#unsupported-media-types) y [Tipo de recurso de preferencia no reconocido](#unrecognized-preference-resource-type).

## Extremo 5

**PATCH /users/{userId}/recommendationPreferences**

Añada o actualice las opciones de producto o función seleccionadas sin reemplazar las demás selecciones del alumno. Se actualizan las entradas existentes con los ID proporcionados; se pueden agregar nuevos criterios activos.

**Alumno:** alumno:write; solo uno mismo. **Administrador:** No Compatible. **Velocidad admitida:** 15 solicitudes por minuto. **Cuerpo de la solicitud:** JSON requerido. Utilizar el alumno :read para la detección y la confirmación.

### Requisitos previos y parámetros

1. **Desarrollador:** Obtenga el userId del llamador del GET/usuario y el Id. de preferencia del cuerpo de las preferencias del usuario de la GET.
2. **Administrador:** Confirme que la experiencia de recomendación está activa y que la familia que se va a cambiar está habilitada.
3. **Administrador:** El ejemplo principal requiere niveles asociados con funciones.
4. **Desarrollador:** Copie recommendationRole:3101 de GET /recommendationRoles, reemplazándolo por el Id. de rol de cuenta activo previsto. Utilice la identificación de preferencia personal real devuelta en el cuerpo.
5. **Alumno y desarrollador:** Revise el cambio previsto. Incluir un nivel explícito al conservar o cambiar un nivel seleccionado anteriormente.

| Parámetro | Ubicación y tipo | Obligatorio | Uso |
| --- | --- | --- | --- |
| userId | Ruta; cadena | Sí | Identidad del autor de la llamada del GET/usuario |
| carrocería | Cuerpo; objeto JSON | Sí | contenedor de datos con el Id. de preferencia del llamador, type=userRecommendationsPreferences y las opciones proporcionadas |

El PATCH no requiere que se proporcionen todas las familias habilitadas. Una matriz de productos o funciones omitida o vacía no cambia las opciones existentes de esa familia.

### Método, trazado y cuerpo listo para pegar

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Configuración necesaria:** roles habilitados; niveles asociados a roles. Reemplace userId, el ID de preferencia y el ID de función mediante los puntos finales de detección anteriores.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "ADVANCED"
          ]
        }
      ]
    }
  }
}
```

Esto cambia la opción de función proporcionada a AVANZADA. Otras funciones y productos no se eliminan por omisión.

### Respuesta y confirmación correctas

```http
HTTP/1.1 202 Accepted
```

No hay **cuerpo de respuesta**. La referencia de API enumera 200; la respuesta correcta es 202 Aceptado.

1. Lea GET /users/89701/recommendationPreferences con learner:read.
2. Busque la función actualizada por su ID completo en data.attributes.roles.
3. Confirme que su nivel es AVANZADO y compare las otras selecciones con las preferencias de cambio previo.

Reducción de la función de la respuesta de lectura; no se muestran otras selecciones:

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "ADVANCED"
          ]
        }
      ]
    }
  }
}
```

### Ejemplo de actualización de producto

**Configuración necesaria:** Productos habilitados y niveles asociados con productos. Ésta es una configuración alternativa al ejemplo principal de nivel de función. Obtener recomendaciónProducto:2102 de GET /recommendationProducts; conservar el mismo llamador y la misma identidad de preferencia personal.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2102",
          "levels": [
            "BEGINNER"
          ]
        }
      ]
    }
  }
}
```

Confirme el nivel del producto seleccionado a través de las preferencias del GET. Se conservan otras opciones de producto y función, a menos que se eliminen explícitamente mediante DELETE.

### Predeterminado del nivel de un rol proporcionado

**Configuración necesaria:** Roles habilitados y niveles asociados con roles. Utilice este cuerpo solo cuando el alumno desee el nivel predeterminado en lugar de conservar un nivel anterior. Obtenga el ID de función de GET /recommendationRoles y el ID de preferencia de las preferencias de la propia GET.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

Para esta opción suministrada, la omisión de niveles borra el nivel almacenado; una preferencia utiliza AVANZADO mientras los niveles de función están activados. Esto no elimina la opción de rol. Para conservar un nivel anterior, envíe explícitamente ese valor permitido.

### Paginación, ordenación, inclusiones y advertencias

- El PATCH no admite la paginación, ordenación ni expansión de inclusión.
- Las matrices de familia vacías no eliminan opciones. Utilice el DELETE con los ID de criterio seleccionados para la eliminación.
- El nivel de una opción proporcionada no es una actualización parcial de subcampos: La omisión de niveles no conserva un nivel almacenado.
- Se acepta como máximo un nivel permitido por criterio proporcionado. Los niveles deben coincidir con la asociación familiar de la cuenta.
- Utilice ID de criterio únicos en el cuerpo y envíe solo los campos de selección, no los metadatos globales.

### Errores y solución de problemas

| resultado HTTP | Condición | Resolución de problemas |
| --- | --- | --- |
| 401 | Credenciales o función efectiva incorrectas | [Credenciales y rol efectivo](#credentials-and-effective-role) |
| 400 | El Id. de preferencia de ruta o cuerpo no es del llamador | [Id. de usuario y preferencia de solo uso](#self-only-user-and-preference-ids) |
| 400 | La experiencia de recomendación no está activa | [La característica de recomendación no está activa](#recommendation-feature-not-live) |
| 400 | Una familia suministrada está deshabilitada | [Familia de criterios de carga deshabilitada](#disabled-payload-criterion-family) |
| 400 | Niveles asignados a la familia incorrecta | [Niveles en la familia incorrecta](#levels-on-the-wrong-family) |
| 400 | ID seleccionados no válidos | [Id. de producto o función seleccionados no válidos](#invalid-selected-product-or-role-ids) |
| 400 | Varios niveles o niveles no válidos | [Varios niveles](#multiple-levels-for-one-choice) y [valor de nivel no válido](#invalid-level-value) |
| 400 | Opciones duplicadas conflictivas | [Opciones duplicadas en conflicto](#conflicting-duplicate-choices) |
| 400 | Envolvente de cuerpo, tipo de atributo o JSON no válidos | [Faltan datos](#missing-data-object), [tipo de atributo](#incorrect-attribute-type) y [cuerpo de JSON](#invalid-json-body) |

La regla de POST missing-enabled-family no se aplica al PATCH. Para ver los errores de encabezado o tipo de recurso, consulte [Tipos de medios no compatibles](#unsupported-media-types) y [Tipo de recurso de preferencia no reconocido](#unrecognized-preference-resource-type).

## Extremo 6

**DELETE /users/{userId}/recommendationPreferences**

Eliminar las preferencias de producto o función seleccionadas del alumno que ha iniciado sesión. Esta operación elimina las selecciones personales, no las definiciones de criterios globales de la cuenta.

**Alumno:** alumno:write; solo uno mismo. **Administrador:** No Compatible. **Velocidad admitida:** 15 solicitudes por minuto. **Cuerpo de la solicitud:** No hay cuerpo. La consulta de identificadores es obligatoria.

### Requisitos previos y parámetros

1. Obtenga el ID de usuario del alumno en GET/usuario con el mismo token de alumno.
2. Lea GET /users/{userId}/recommendationPreferences para identificar el producto seleccionado y los ID de función que se van a quitar. Los ID de producto también proceden de GET /recommendationProducts; los identificadores de función proceden de GET /recommendationRoles.
3. Confirme que la eliminación es la acción deseada por el alumno. La experiencia de recomendación debe estar activa.
4. Prepare un máximo de diez ID de criterio completos por solicitud. Use el alumno :read para inspeccionar el resultado posteriormente.

| Parámetro | Ubicación y tipo | Obligatorio | Uso |
| --- | --- | --- | --- |
| userId | Ruta; cadena | Sí | Id. de usuario propio del autor de la llamada de GET/usuario |
| ids | Consulta; ID de cadena separados por comas | Sí | Id. de producto o función de las opciones de preferencias o de búsqueda de criterios coincidentes; máximo 10; ambos tipos se pueden combinar |

Utilice las cadenas completas, incluidos los prefijos recommendationProduct o recommendationRole. Proporcionar nombres, sufijos numéricos o el Id. de recurso de preferencias no sustituye a los Id. de criterio.

### Solicitud y respuesta

Reemplace los ID de usuario y los ID de criterio de muestra antes de utilizar esta solicitud sin cuerpo:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences?ids=recommendationProduct:2101,recommendationRole:3101
```

```http
HTTP/1.1 204 No Content
```

No hay **cuerpo de solicitud ni cuerpo de respuesta**. La referencia de API enumera 200 para esta operación; la eliminación correcta devuelve 204 Sin contenido.

### Confirme el resultado

1. Lea GET /users/89701/recommendationPreferences con learner:read.
2. Compruebe que los identificadores de criterio deseados ya no se encuentran entre las selecciones devueltas.
3. Confirme que las demás opciones que el alumno pretende conservar siguen presentes.

Si no se devuelve ninguna opción activa, una respuesta abreviada puede ser:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {}
  }
}
```

El recurso de preferencias puede permanecer presente con atributos vacíos. No espere que el DELETE quite el usuario o el producto global o recurso de función.

### Paginación, ordenación, inclusiones y advertencias

- No se admite la paginación, ordenación ni expansión de inclusión.
- La consulta de identificadores necesaria es una lista de eliminación seleccionada, no una página ni un filtro para una colección devuelta.
- Al eliminar una preferencia de criterio, también se elimina su selección de nivel; no hay ningún parámetro de DELETE específico de nivel aquí.
- La eliminación de una opción ya eliminada todavía puede tener éxito con 2014. Este estado no prueba que se haya eliminado un criterio global.
- No utilice un valor de id. vacío para borrar todo el recurso de preferencias. Obtenga los identificadores de criterio deseados y envíe lotes explícitos.
- Esta llamada no borra la formación omitida ni cambia la configuración de recomendación global.

### Errores y solución de problemas

| resultado HTTP | Condición | Resolución de problemas |
| --- | --- | --- |
| 401 | Credenciales o función efectiva incorrectas | [Credenciales y rol efectivo](#credentials-and-effective-role) |
| 400 | El userId no es el alumno del llamador | [Id. de usuario y preferencia de solo uso](#self-only-user-and-preference-ids) |
| 400 | La experiencia de recomendación no está activa | [La característica de recomendación no está activa](#recommendation-feature-not-live) |
| 400 | consulta ids omitida | [Faltan identificadores de DELETE](#missing-delete-ids) |
| 400 | ids no contiene valores utilizables | [Id. de DELETE en blanco](#blank-delete-ids) |
| 400 | Formato de ID de producto o función no válido | [Id. de criterio de DELETE mal formados](#malformed-delete-criterion-ids) |
| 400 | Más de 10 identificadores de consulta | [Límite de ID de consulta](#query-id-limit) |

## Extremo 7

**POST /recommendationPreferences/learningObjects/{loId}/ignore**

Añada un objeto de aprendizaje a la lista de recomendaciones ignoradas del alumno que ha iniciado sesión. Utilice esta opción para los comentarios personales de un alumno No recomiende este flujo de trabajo, no para eliminar formación de la cuenta.

**Alumno:** alumno:write; la propia lista de ignorados del llamador. **Administrador:** No Compatible. **Velocidad admitida:** 15 solicitudes por minuto. **Cuerpo de la solicitud:** No hay cuerpo.

### Requisitos previos y parámetros

1. Utilice el token del alumno deseado y una cuenta en la que esté activa la experiencia de recomendación.
2. Elija un curso de formación de prueba existente cuya exclusión tenga intención de cambiar el alumno.
3. Obtenga su ID completo de GET /learningObjects con el valor filter.loTypes adecuado. Utilice GET /learningObjects/{id} para inspeccionar el curso de formación elegido. La sección [Buscar los ID que necesitas](#find-the-ids-you-need) muestra la llamada de detección para cada tipo aceptado.
4. Los tipos aceptados son curso, aprendizaje, programa y certificación. No envíe una ayuda de trabajo ni cambie el nombre del prefijo de ID de API de una ruta de aprendizaje.

| Parámetro | Ubicación y tipo | Obligatorio | Origen y formulario aceptado |
| --- | --- | --- | --- |
| loId | Ruta; cadena | Sí | ID completo de detección/detalle de objetos de aprendizaje: curso:4101, aprendizajePrograma:4201, o certificación:4301 |

La operación no tiene ningún parámetro userId. El token de acceso determina la lista de elementos ignorados que se cambia.

### Solicitud y respuesta sin cuerpo

Reemplazar curso:4101 por el ID devuelto completo del curso seleccionado:

```http
POST https://learningmanager.adobe.com/primeapi/v2/recommendationPreferences/learningObjects/course:4101/ignore
```

```http
HTTP/1.1 202 Accepted
```

No envíe un cuerpo JSON. La referencia de API enumera 200 para esta operación; la respuesta correcta es **202 Aceptado sin cuerpo**.

La solicitud comprueba únicamente que el ID está bien formado, que el tipo es un curso, una ruta de aprendizaje o una certificación (no una ayuda de trabajo) y que los criterios de recomendación están habilitados para la cuenta; en caso contrario, devuelve HTTP 400. **no** comprueba que el curso de formación existe. Un identificador bien formado pero desconocido también devuelve 202, por lo que HTTP 202 confirma que se aceptó la solicitud, no que se encontró el curso de formación.

Para una ruta de aprendizaje o certificación, utilice su propio identificador completo en la misma ruta, por ejemplo, learningProgram:4201 o certification:4301. Obtenga esos ID de las llamadas de detección de objetos de aprendizaje correspondientes, no cambiando el prefijo de un ID de curso.

### Confirmar la aceptación y revisar la experiencia del alumno

1. Compruebe la respuesta 202 y conserve el ID de objeto de aprendizaje completo en el registro de la acción de la aplicación.
2. Para comprobar la exclusión, consulte los objetos de aprendizaje del mismo alumno con `POST /learningObjects/query` y `filter.excludeIgnoredRecommendations=true` (consulte la guía de API de catálogo). La lista de elementos omitidos sólo se aplica a esa consulta y sólo cuando el filtro es `true`; el valor predeterminado es `false`. Se aplica a los tipos de objetos de aprendizaje de `filter.loTypes` (valor predeterminado de `course`) y se omite cuando se proporciona `ids`. `GET /learningObjects` no aplica la lista de omisión, así que no la use para confirmar el cambio. Esta guía no documenta ningún efecto de la lista de omisión en `GET /recommendations`.
3. Si más adelante el alumno decide eliminar la exclusión, utilice DELETE en esta misma ruta de acceso e ID de omitir.

No hay ninguna operación de lista de omisión en esta familia de ocho operaciones. Las preferencias de usuario de GET contienen opciones de producto y función, no objetos de aprendizaje ignorados.

### Paginación, ordenación, inclusiones y advertencias

- Se direcciona un objeto de aprendizaje por llamada. No hay consultas, paginación, ordenación o expansión de inclusión de ID de lote.
- La operación sólo cambia la exclusión personal del llamador. No elimina ni retira un curso, ni elimina una inscripción, ni modifica el acceso al catálogo.
- La adición de una entrada existente de omitir no crea una segunda exclusión para el mismo alumno y el mismo objeto de aprendizaje.
- Utilice un ID de objeto de aprendizaje devuelto para la cuenta prevista y el flujo de trabajo del alumno. Lea la formación antes de cambiar su exclusión.
- La configuración de criterios globales y las asignaciones de formación siguen siendo propiedad del administrador y el autor.

### Errores y solución de problemas

| resultado HTTP | Condición | Resolución de problemas |
| --- | --- | --- |
| 401 | Credenciales o función efectiva incorrectas | [Credenciales y rol efectivo](#credentials-and-effective-role) |
| 400 | ID de objeto de aprendizaje incorrecto | [Formato de id. de objeto de aprendizaje no válido](#invalid-learning-object-id-format) |
| 400 | Tipo no admitido, incluida jobAid | [Tipo de objeto de aprendizaje no compatible](#unsupported-learning-object-type) |
| 400 | La experiencia de recomendación no está activa | [La característica de recomendación no está activa](#recommendation-feature-not-live) |

Ninguna configuración de administrador o autor convierte la ayuda de trabajo en un tipo aceptado para estas operaciones de omisión.

## Extremo 8

**DELETE /recommendationPreferences/learningObjects/{loId}/ignore**

Elimine un objeto de aprendizaje de la lista de recomendaciones ignoradas del alumno que ha iniciado sesión. Esto elimina la exclusión personal; no es una publicación de formación, inscripción ni operación de recomendación forzada.

**Alumno:** alumno:write; la propia lista de ignorados del llamador. **Administrador:** No Compatible. **Velocidad admitida:** 15 solicitudes por minuto. **Cuerpo de la solicitud:** No hay cuerpo.

### Requisitos previos y parámetros

1. Utilice el token del alumno deseado en una cuenta en la que la experiencia de recomendación esté activa.
2. Vuelva a utilizar el ID de objeto de aprendizaje completo capturado para la acción de ignorar anterior. Su origen original es GET /learningObjects o GET /learningObjects/{id}; la sección [Buscar los ID que necesitas](#find-the-ids-you-need) proporciona llamadas de detección específicas del tipo.
3. Confirme que el alumno tiene intención de eliminar la exclusión. Los tipos aceptados siguen siendo curso, aprendizaje, programa y certificación.

| Parámetro | Ubicación y tipo | Obligatorio | Uso |
| --- | --- | --- | --- |
| loId | Ruta; cadena | Sí | Complete el curso, la ruta de aprendizaje o el ID de certificación obtenidos de la detección/detalle de objetos de aprendizaje y conservados para la acción de omitir |

No hay ningún parámetro de usuario arbitrario ni ningún cuerpo de solicitud.

### Solicitud y respuesta sin cuerpo

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/recommendationPreferences/learningObjects/course:4101/ignore
```

```http
HTTP/1.1 202 Accepted
```

La referencia de API enumera 200; la respuesta correcta es **202 Aceptado sin cuerpo**. No confunda esta respuesta con el 204 devuelto por el DELETE de preferencias.

### Confirmar la aceptación y revisar la experiencia del alumno

1. Compruebe la respuesta 202 para la solicitud utilizando el ID de objeto de aprendizaje completo previsto.
2. Actualice el registro de la aplicación de la acción de exclusión de ese alumno.
3. Para comprobar el resultado, consulte los objetos de aprendizaje del mismo alumno con `POST /learningObjects/query` y `filter.excludeIgnoredRecommendations=true`. Se siguen aplicando otros filtros de consulta y la visibilidad del alumno; eliminar una exclusión no obliga a la formación a incluir los resultados.

No hay ningún recurso de lista de omisión devuelto para analizar. GET /users/{userId}/recommendationPreferences no expone este estado de exclusión.

### Paginación, ordenación, inclusiones y advertencias

- No se admite ningún parámetro de paginación, ordenación, inclusión de expansión o ID de lote.
- Si se elimina una entrada de omitir que ya se ha eliminado, se puede devolver 202 Aceptado. Si se quita un ID que no existe, también se devuelve 202.
- La solicitud no cambia las opciones de producto o función del alumno, los criterios globales, la publicación de formación ni las inscripciones.
- Utilice el mismo identificador completo que identificó el curso de formación omitido. No sustituya un título o un sufijo numérico.

### Errores y solución de problemas

| resultado HTTP | Condición | Resolución de problemas |
| --- | --- | --- |
| 401 | Credenciales o función efectiva incorrectas | [Credenciales y rol efectivo](#credentials-and-effective-role) |
| 400 | ID de objeto de aprendizaje incorrecto | [Formato de id. de objeto de aprendizaje no válido](#invalid-learning-object-id-format) |
| 400 | Tipo no admitido, incluida jobAid | [Tipo de objeto de aprendizaje no compatible](#unsupported-learning-object-type) |
| 400 | La experiencia de recomendación no está activa | [La característica de recomendación no está activa](#recommendation-feature-not-live) |

## Solucionar errores

Use primero el estado HTTP y, a continuación, lea los `title` y `source.info` devueltos cuando estén presentes. El modelo de error genérico en la referencia de API muestra `meta.error` y `meta.detail`; las respuestas de validación para estas operaciones utilizan campos como `status`, `title` y `source`. No necesita un recurso `data` o un contenedor de error universal para leer el diagnóstico.

El siguiente es un **fragmento de respuesta**, no un sobre de error completo:

```json
{
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "User different from requested user Id"
  }
}
```

Aplique los pasos ordenados para la condición coincidente. Corregir problemas de formato de solicitud en la aplicación. La IU de administrador de uso, autor o administrador de integración solo comprueba la configuración que posee esa función. Un autor no puede invalidar permisos de token, acceso de solo uso o un tipo de identificador no admitido.

Los mensajes con `[...]` indican una lista variable de valores en el diagnóstico. Conservar el texto devuelto real al solucionar problemas; la ortografía inusual de un mensaje entre comillas no es un nombre de campo de carga.

### Credenciales y función efectiva

**HTTP:** 401. **Título del error:** `Unauthorized Access` por una discrepancia en la función.

**Se aplica a:** Las ocho operaciones.

1. Desarrollador: Compruebe que la autorización contiene un token de acceso de alumno válido y que la solicitud utiliza el host regional asignado a la cuenta.
2. Administrador de integración: En Aplicaciones, compruebe los permisos de lectura o escritura del alumno de la aplicación para esta operación. Una beca de administrador no sustituye al acceso de alumno.
3. Desarrollador y administrador de integración: Autorizar para el alumno previsto con las subvenciones necesarias. Si se selecciona Alumno en la referencia de API, se cambia la vista de documentación, no el token.

**Propietario de la interfaz de usuario y marca:** Administrador de integración > Aplicaciones posee permisos de aplicación. La configuración de la cuenta de administrador o autor no repara un token no válido ni anula las reglas de solo uso.

### ID de usuario y preferencias de solo uso

**HTTP:** 400. **Título del error:** `Bad request. Check url, params and headers`.

**Texto o valor de diagnóstico:**

- `User different from requested user Id`

**Se aplica a:** Las cuatro operaciones de preferencias; El POST o el PATCH también deben comprobar el ID de preferencia del cuerpo.

1. Desarrollador: Llame al GET/usuario con el mismo token de alumno y use su data.id como userId en la ruta.
2. Desarrollador: Llame a Preferencias del propio GET y copie su data.id en un cuerpo de POST/PATCH. No utilice el ID de otro usuario ni el ID de usuario sin formato como ID de recurso de preferencias.
3. Administrador de integración: Confirme que el alumno previsto ha autorizado la aplicación. Corrija el contexto del llamador en lugar de reenviar un destino arbitrario bajo un token de administrador.

**Propietario de la interfaz de usuario y comprobación:** Administrador de integración > Aplicaciones es la comprobación de autorización aplicable. El administrador o el autor no pueden autorizar la edición de otro alumno a través de estos puntos finales.

### Función de recomendación no activa

**HTTP:** 400. **Título del error:** `Bad request. Check url, params and headers`.

**Texto o valor de diagnóstico:**

- `Recommendation Criteria not enabled for the account`
- `Recommendation Criteria not enabled for the account!`

**Se aplica a:** las preferencias de GET/DELETE usan el primer mensaje; Las preferencias de POST/PATCH y las operaciones de ignorar utilizan la segunda opción.

1. Administrador: En Recommendations, distinga la configuración completada de la activación. Revise la configuración de la cuenta y los datos antes de tomar cualquier decisión de activación permanente.
2. Administrador y éxito del cliente: Complete el flujo de trabajo documentado de preparación de datos de recomendaciones y configuración de cuentas cuando sea necesario. No pida a un autor que cambie el estado de activación de la cuenta.
3. Desarrollador: Vuelva a intentar la GET de alumno limpia adecuada una vez que la cuenta esté lista y, a continuación, prepare la escritura con los ID actuales y las familias configuradas.

**Propietario de la interfaz de usuario y marca:** Administrador > Recommendations es propietario de Go Live. La activación es permanente; no hay reversión de API a través del DELETE de preferencias.

### Familia de criterios de búsqueda deshabilitada

**HTTP:** 400. **Título del error:** `Bad request. Check url, params and headers`.

**Texto o valor de diagnóstico:**

- `Product criteria is not enabled for account!`
- `Role criteria is not enabled for account!`

**Se aplica a:** Búsqueda de producto o rol sin identificadores explícitos.

1. Administrador: Busque en Recommendations la función activa y el producto o la familia de funciones activados correspondientes al punto final que falla.
2. Desarrollador: Utilice la búsqueda de una familia habilitada. No agregue ID ni filtros no documentados simplemente para que la comprobación de configuración limpia se realice correctamente.
3. Administrador: Si la familia está pensada para la experiencia del alumno, revise sus valores activos y su configuración antes de repetir la llamada de limpieza.

**Propietario de IU y marca:** Administrador > Recommendations controla las familias habilitadas y los criterios activos. Las asignaciones de formación de autor no habilitan una familia de cuentas deshabilitada.

### Id. de criterio de búsqueda incorrectos

**HTTP:** 400. **Título del error:** `Incorrect field value`.

**Texto o valor de diagnóstico:**

- `Invalid product ids: [...]`
- `Invalid role ids: [...]`

**Se aplica a:** GET /recommendationProducts y GET /recommendationRoles con identificadores.

1. Desarrollador: Leer los ID de los datos[].id del extremo de búsqueda coincidente. Mantenga cada identificador de recommendationProduct o recommendationRole completo como una cadena.
2. Desarrollador: No mezcle los ID de función en una búsqueda de producto ni los ID de producto en una búsqueda de función. Quite nombres, sufijos numéricos y valores mal formados.
3. Administrador: Si no se puede volver a detectar un valor esperado, compruebe su estado activo en Recommendations. Esto es independiente de la corrección del formato de ID.

**Propietario de la interfaz de usuario y comprobación:** El desarrollador corrige la entrada incorrecta. Admin > Recommendations solo es relevante para determinar si el criterio deseado está activo; si no hay ninguna configuración de IU, se cambia el formato de identificador aceptado.

### Límite de ID de consulta

**HTTP:** 400. **Título del error:** `Bad request. Check url, params and headers`.

**Texto o valor de diagnóstico:**

- `Max number of ids that can be passed at a time is 10`

**Se aplica a:** consultas de búsquedas de productos, búsquedas de funciones e identificadores de DELETE de preferencias.

1. Desarrollador: Divida los ID en lotes de un máximo de diez valores separados por comas.
2. Desarrollador: Eliminar valores en blanco o duplicados antes de enviar; los valores repetidos todavía cuentan para el límite de consultas enviadas.
3. Desarrollador: Procese el siguiente lote como una solicitud independiente y permanezca dentro del ratio de solicitudes publicadas. No agregue un parámetro de página para aumentar el límite de ID.

**Propietario de la interfaz de usuario y comprobación:** La configuración de IU de administrador o autor no eleva este límite de consulta. Esta es una corrección de solicitud propiedad del desarrollador.

### Selecciones de POST necesarias

**HTTP:** 400. **Título del error:** `Bad request. Check url, params and headers`.

**Texto o valor de diagnóstico:**

- `Product criterias missing in payload, but is enabled in account!`
- `Role criterias missing in payload, but is enabled in account!`

**Solo se aplica a:** POST de preferencias. El texto anterior es el texto de diagnóstico.

1. Administrador: Confirme qué familias de criterios están activadas en Recommendations.
2. Desarrollador y alumno: Incluya al menos una opción activa prevista para cada familia habilitada en el POST de reemplazo. Obtenga los ID de producto de GET /recommendationProducts y los ID de función de GET /recommendationRoles.
3. Desarrollador: Utilice PATCH en su lugar cuando la acción prevista sea actualizar las opciones seleccionadas sin reemplazar el conjunto completo. No considere una matriz de familia habilitada vacía en POST como opcional.

**Propietario de la IU y marca:** Administrador > Recommendations establece familias habilitadas. El promotor corrige el organismo de sustitución; el mínimo de configuración global de productos de la cuenta no es un requisito para dos opciones de alumno.

### Familia de criterios de carga útil deshabilitada

**HTTP:** 400. **Título del error:** `Bad request. Check url, params and headers`.

**Texto o valor de diagnóstico:**

- `Product criteria not enabled for account`
- `Role criteria not enabled for account`

**Se aplica a:** POST o PATCH de preferencias cuando se proporciona esa familia deshabilitada.

1. Administrador: Identifique la configuración de producto/función habilitada en Recommendations.
2. Desarrollador: Quite la familia deshabilitada del cuerpo y use el ejemplo específico de configuración correspondiente. Mantenga las selecciones requeridas de POST para las familias habilitadas.
3. Administrador: Si se pretende utilizar una configuración diferente, revise primero la configuración de la cuenta compatible. No pida al autor que habilite una familia mediante una asignación de formación.

**Propietario de la interfaz de usuario y marca:** Administrador > Recommendations posee la configuración de la familia. El desarrollador no debe enviar una familia deshabilitada simplemente porque aparezca en un ejemplo de otra configuración.

### Niveles en la familia equivocada

**HTTP:** 400. **Título del error:** `Bad request. Check url, params and headers`.

**Texto o valor de diagnóstico:**

- `Levels must not be mapped to products!`
- `Levels must not be mapped to roles!`

**Se aplica a:** POST/PATCH de preferencias cuando se proporcionan niveles en una familia que no tiene una asociación de niveles.

1. Administrador: Compruebe si los niveles están asociados con productos, funciones o ninguno en Recommendations.
2. Desarrollador: Eliminar niveles de la familia no asociada. Cuando los niveles estén activados, envíe como máximo uno de PRINCIPIANTE, INTERMEDIO o AVANZADO para cada opción proporcionada.
3. Autor: Revise las asignaciones de recomendaciones de formación para la configuración deseada después de que el administrador confirme la asociación. Esto no autoriza una asociación de carga diferente.

**Propietario de la interfaz de usuario y marca:** Administrador > Recommendations posee una asociación de nivel; La configuración de formación del autor posee asignaciones de formación. No enviar niveles en ambas familias.

### Id. de producto o función seleccionados no válidos

**HTTP:** 400. **Título del error:** `Bad request. Check url, params and headers`.

**Texto o valor de diagnóstico:**

- `Invalid product id(s) supplied : [...]`
- `Invalid role id(s) supplied : [...]`

**Se aplica a:** POST/PATCH de preferencias cuando las selecciones proporcionadas no se encuentran entre los criterios de cuenta activos.

1. Desarrollador: Vuelva a descubrir los ID a través del producto o la GET de función coincidente con el contexto de la cuenta del alumno. Cuando utilice la opción all-active, omita los identificadores y use filter.showAllrecommendationCriteria=true.
2. Administrador: En Recommendations, compruebe que cada criterio previsto esté activo y no se presente simplemente como un valor inactivo o retirado. Nuevos valores añadidos tras el inicio activo inactivo.
3. Desarrollador: Reemplace los ID de cuenta obsoletos o incorrectos, mantenga el ID de autopreferencia alejado de su GET y envíe solo las selecciones activas deseadas. No cree un ID a partir de un nombre de criterio.

**Propietario de la interfaz de usuario y marca:** Administrador > Recommendations posee valores globales activos. Las asignaciones de formación de autores no hacen que esta escritura pueda seleccionar un criterio global inactivo.

### Varios niveles para una opción

**HTTP:** 400. **Título del error:** `Bad request. Check url, params and headers`.

**Texto o valor de diagnóstico:**

- `More than one levels supplied : [...]`

**Se aplica a:** POST/PATCH de preferencias cuando una opción proporcionada tiene más de un nivel.

1. Desarrollador y alumno: Elija un nivel deseado para el criterio y envíe una matriz de niveles de un elemento.
2. Administrador: Confirme que los niveles están asociados con la familia que se va a cambiar. Esta configuración no aumenta el número de niveles por opción de preferencia.
3. Desarrollador: Vuelva a leer la preferencia después de la escritura corregida para comprobar el ID de criterio y el nivel seleccionados.

**Propietario de la interfaz de usuario y marca:** Administrador > Recommendations es la marca de comprobación de asociación de niveles. Ninguna configuración de IU de administrador/autor hace que una matriz de preferencias de varios niveles sea válida aquí.

### Valor de nivel no válido

**HTTP:** 400. **Título del error:** `Bad request. Check url, params and headers`.

**Texto o valor de diagnóstico:**

- `Invalid level supplied : [...]`

**Se aplica a:** POST/PATCH de preferencias cuando un valor de nivel proporcionado no es válido.

1. Desarrollador: Utilice el valor exacto que distingue mayúsculas de minúsculas BEGINNER, INTERMEDIATE o ADVANCED en una matriz de niveles, no una etiqueta de visualización traducida o una etiqueta personalizada.
2. Administrador: Comprobar que la familia tiene nivel de asociación; eliminar niveles cuando no estén configurados para esa familia.
3. Desarrollador: Envíe el cuerpo corregido y confirme el nivel efectivo a través de las preferencias de la propia GET.

**Propietario de la interfaz de usuario y marca:** Administrador > Recommendations posee asociación. Ni el administrador ni el autor pueden añadir un nuevo literal de nivel de API arbitrario mediante una etiqueta de IU con el nombre cambiado.

### Opciones duplicadas conflictivas

**HTTP:** 400. **Título del error:** `Bad request. Check url, params and headers`.

**Texto o valor de diagnóstico:**

- `Conflicting product preferences supplied [...]`
- `Conflicting role preferences supplied [...]`

**Se aplica a:** POST/PATCH de preferencias con entradas en conflicto para el mismo criterio.

1. Desarrollador: Compare todos los ID de criterio suministrados y conserve un objeto de opción por ID.
2. Desarrollador y alumno: Resuelve diferentes niveles para el mismo ID antes de enviar. Quitar metadatos descriptivos de la escritura; envíe solo el ID de selección y el nivel aplicable.
3. Desarrollador: Vuelva a generar el reemplazo o el cuerpo de actualización deseado y, a continuación, utilice un GET de preferencias para confirmar el resultado.

**Propietario de IU y comprobación:** No se necesita ningún cambio de IU de administrador/autor para entradas de solicitud duplicadas. El desarrollador y el alumno resuelven la selección prevista.

### Falta objeto de datos

**HTTP:** 400. **Título del error:** `Data object missing`.

**Se aplica a:** POST/PATCH de preferencias cuando falta el contenedor de datos necesario.

1. Desarrollador: Utilice el ejemplo de JSON independiente completo con un objeto de datos de nivel superior, no sólo productos/roles o sólo atributos.
2. Desarrollador: Coloque el identificador, el tipo y los atributos dentro de los datos. Obtenga el ID de preferencia de las preferencias del propio GET y utilice type=userrecommendationPreferences.
3. Desarrollador: Confirme que la solicitud se envía como JSON con el tipo de contenido documentado y vuelva a intentar el cuerpo corregido.

**Propietario de la interfaz de usuario y comprobación:** La configuración de IU Sin administrador/autor repara un contenedor JSON que falta. Esta es una corrección de carga propiedad del desarrollador.

### Tipo de atributo incorrecto

**HTTP:** 400. **Título del error:** `Field Type incorrect`.

**Se aplica a:** POST/PATCH de preferencias cuando un atributo analizado tiene un tipo incorrecto.

1. Desarrollador: Mantenga los ID de usuario y de criterio como cadenas. Envíe productos/roles como matrices de objetos y niveles de opción como una matriz de cadena, no como una cadena de nivel escalar.
2. Desarrollador: Compare el cuerpo con la sección [Campos de solicitud de preferencia](#preference-request-fields) y quite los metadatos de solo respuesta. Otras formas de cuerpo mal formadas pueden producir un error de entrada genérico, por lo que no se debe diagnosticar sólo con un nombre de campo.
3. Desarrollador: Vuelva a intentar el cuerpo del JSON corregido e inspeccione la información de diagnóstico y el estado HTTP devueltos.

**Propietario de IU y comprobación:** La configuración de IU sin administrador/autor cambia los tipos de campos JSON. El desarrollador corrige el formato de solicitud.

### Cuerpo de JSON no válido

**HTTP:** 400. **Título del error:** `Invalid format supplied for attributes/body, please check your input payload`.

**Se aplica a:** JSON ilegible o con formato incorrecto para el POST o PATCH de preferencias.

1. Desarrollador: Utilice un cuerpo completo listo para pegar. Compruebe los nombres y cadenas de las propiedades entre comillas dobles, las llaves y corchetes equilibrados y la ausencia de comas finales.
2. Desarrollador: Compruebe Content-Type y que el cuerpo es JSON, no un documento JSON entre comillas ni un campo de formulario.
3. Desarrollador: Reemplace los ID de muestra por los ID de cadena devueltos por la cuenta y envíe la solicitud corregida.

**Propietario de IU y comprobación:** Ningún cambio de IU de administrador/autor corrige la sintaxis JSON. La participación del administrador de integración solo es necesaria para un problema de credenciales o permisos independiente.

### Faltan ID de DELETE

**HTTP:** 400. **Título del error:** `Missing Parameter`.

**Texto o valor de diagnóstico:**

- `ids`

**Se aplica a:** DELETE de preferencias cuando no se encuentra la consulta de identificadores necesarios.

1. Desarrollador: Lea las preferencias actuales e identifique los ID de producto/función seleccionados que desea eliminar.
2. Desarrollador: Agregue una consulta de identificadores no vacía con un máximo de diez identificadores de criterio separados por comas.
3. Desarrollador: No envíe ningún cuerpo de JSON y confirme las opciones restantes con las preferencias del usuario GET.

**Propietario de la interfaz de usuario y comprobación:** La configuración de IU Sin administrador/autor reemplaza un parámetro de solicitud que falta. El desarrollador proporciona la consulta.

### ID de DELETE en blanco

**HTTP:** 400. **Título del error:** `Bad request. Check url, params and headers`.

**Texto o valor de diagnóstico:**

- `No valid criteria Ids supplied!`

**Se aplica a:** DELETE de preferencias cuando la consulta no contiene identificadores de criterio no vacíos.

1. Desarrollador: No envíe un valor de ID vacío como método abreviado para borrar las preferencias.
2. Desarrollador y alumno: Seleccione las opciones existentes previstas en las preferencias de GET; si no hay opciones que quitar, no se necesita ninguna solicitud de eliminación.
3. Desarrollador: Envíe ID explícitos que no estén en blanco en lotes de un máximo de diez y vuelva a leer las preferencias.

**Propietario de IU y comprobación:** No se necesita ningún cambio de IU de administrador/autor para los valores de consulta en blanco. El desarrollador prepara una solicitud real de eliminación seleccionada.

### ID de criterio de DELETE mal formados

**HTTP:** 400. **Título del error:** `Bad request. Check url, params and headers`.

**Texto o valor de diagnóstico:**

- `Invalid criteria Ids supplied : [...]`

**Se aplica a:** DELETE de preferencias cuando un identificador no es un identificador de producto o de criterio de función.

1. Desarrollador: Copiar la recomendación completaId. de producto o recomendaciónFunción de las preferencias propias o de la búsqueda coincidente.
2. Desarrollador: No incluya en esta consulta un ID de usuario, un ID de recurso de preferencias, un ID de objeto de aprendizaje o un nombre de criterio.
3. Desarrollador: Envíe los ID separados por comas corregidos sin un cuerpo de solicitud e inspeccione las opciones restantes después.

**Propietario de la interfaz de usuario y comprobación:** La configuración de la interfaz de usuario sin administrador o autor cambia la gramática del identificador de criterio. Utilice Administrador > Recommendations solo si no se puede redescubrir un valor global previsto.

### Formato de ID de objeto de aprendizaje no válido

**HTTP:** 400. **Título del error:** `Bad request. Check url, params and headers`.

**Texto o valor de diagnóstico:**

- `Either LO id is blank or not as per public api specification`

**Se aplica a:** Ambas operaciones omiten.

1. Desarrollador: Obtenga el ID de objeto de aprendizaje completo de GET /learningObjects mediante el filtro de tipo adecuado y, a continuación, inspecciónelo con GET /learningObjects/{id}.
2. Desarrollador: Utilice el ID del curso, programa de aprendizaje o certificación devuelto en loId. No utilice un título, número desnudo ni prefijo cambiado.
3. Administrador y autor: Si no se encuentra el curso de formación previsto durante la detección, revise su publicación de acceso al catálogo y de formación. Estas comprobaciones no reparan una cadena mal formada; el desarrollador sigue proporcionando el ID devuelto correcto.

**Propietario de la interfaz de usuario y comprobación:** El desarrollador corrige el formato del identificador. El administrador posee acceso al catálogo; El autor es el propietario del curso de formación y la publicación previstos, sin ninguna anulación de permisos.

### Tipo de objeto de aprendizaje no compatible

**HTTP:** 400. **Título del error:** `Bad request. Check url, params and headers`.

**Texto o valor de diagnóstico:**

- `Lo type supplied is not valid`

**Se aplica a:** Ambas operaciones omiten, incluidas las solicitudes que usan jobAid.

1. Desarrollador: Elija un curso, una ruta de aprendizaje o una certificación para este flujo de trabajo de omitir admitido.
2. Desarrollador: Descubra el ID adecuado mediante GET /learningObjects con su valor explícito filter.loTypes y conserve el prefijo real devuelto.
3. Administrador y autor: Mantener las ayudas de trabajo fuera de este flujo de trabajo de ignorar. No cambie el nombre de sus ID ni cambie los permisos de la cuenta para intentar que este extremo los acepte.

**Propietario de IU y comprobación:** No hay ninguna configuración de IU de administrador/autor que habilite jobAid para estas dos operaciones.

### Tecla de selector de campo incorrecta

**HTTP:** 400. **Título del error:** `Incorrect field key`.

**Se aplica a:** Las tres operaciones de GET cuando un selector de campos usa una clave de recurso no válida.

1. Desarrollador: Utilice los campos[recommendationProduct], fields[recommendationRole] o fields[userrecommendationPreferences] para la lectura adecuada.
2. Desarrollador: Mantenga la ortografía del tipo de recurso exacto en lugar de un nombre cambiado para la categoría de interfaz de usuario o un nombre de punto final pluralizado.
3. Desarrollador: Quite el selector y realice una GET limpia si no necesita seleccionar campos.

**Propietario de la interfaz de usuario y comprobación:** Ningún cambio en la interfaz de usuario de administrador/autor corrige una clave de recurso de la API. Esta es una corrección de consulta propiedad del desarrollador.

### Valor incorrecto del selector de campo

**HTTP:** 400. **Título del error:** `Incorrect field value`.

**Se aplica a:** Las tres operaciones de GET cuando un nombre de campo solicitado no es válido.

1. Desarrollador: Utilice los nombres de campo que aparecen para ese modelo en la tabla de parámetros del punto final. No utilice una ruta completa data.attributes como nombre de campo.
2. Desarrollador: Conserve el id. de criterio incrustado cuando realice una coincidencia de tipo e ID posterior.
3. Desarrollador: Omitir selección de campo para una respuesta limpia al diagnosticar valores ausentes.

**El propietario de la interfaz de usuario y marca:** Al cambiar el nombre de los criterios de la interfaz de usuario no se agrega un nuevo campo de API. La opción Sin administrador/autor repara un nombre de campo no válido.

### Tipos de medios no compatibles

**HTTP:** 400. **Título del error:** `Unsupported Media Types`.

**Se aplica a:** solicitudes cuyos encabezados de medios no se aceptan para la operación.

1. Desarrollador: Usar Aceptar: application/vnd.api+json;charset=UTF-8 para la respuesta.
2. Desarrollador: Para el POST/PATCH de preferencias, envíe el cuerpo del JSON con Tipo de contenido: application/vnd.api+json;charset=UTF-8. No agregue un cuerpo de JSON al DELETE de preferencias o llamadas de omisión de solo ruta.
3. Desarrollador: URL de solicitud de Inspect, método, encabezados y el cuerpo real en la referencia de API, con secretos censurados.

**Propietario de la interfaz de usuario y comprobación:** La configuración de IU de administrador/autor no corrige los encabezados de medios. El desarrollador corrige la solicitud HTTP; El administrador de integración solo comprueba los permisos en busca de un error de autorización independiente.

### Validación de página en paginación no admitida

**HTTP:** 400. **Títulos de error:** `Page limit exceeded` por un límite proporcionado excesivo; `Bad request. Check url, params and headers` para valores de página negativos.

**Texto o valor de diagnóstico:**

- `10` para un límite de páginas proporcionado excesivo.

**Se aplica a:** Un parámetro de página no admitido puede dar error a la validación; estas operaciones no implementan la paginación.

1. Desarrollador: Quite la página[limit], la página[offset], la página[cursor] y ordene estas ocho operaciones en lugar de reducir el tamaño de una página y asumir que la respuesta está paginada.
2. Desarrollador: Utilice un máximo de diez identificadores para búsquedas de criterios específicas o eliminaciones de preferencias. Para obtener una lista de detección de API diferente, siga sus propias reglas de paginación.
3. Desarrollador: Realice una solicitud limpia e inspeccione el resultado utilizando la lista correcta o el sobre de un solo recurso.

**Propietario de la interfaz de usuario y comprobación:** La configuración de IU de administrador o autor no habilita la paginación en esta familia o hace válidos los valores negativos de página.

### Tipo de recurso de preferencia no reconocido

**HTTP:** 400. **Título del error:** `Model path doesn't exist`.

**Se aplica a:** Un data.type no reconocido en un cuerpo de preferencia. En su lugar, un tipo de recurso registrado diferente puede producir un error de entrada genérico.

1. Desarrollador: Utilice data.type=userRecommendationsPreferences exactamente con esa ortografía.
2. Desarrollador: Copie el mismo ID de preferencia del alumno de las preferencias del usuario GET y mantenga los productos y funciones dentro de los datos.atributos.
3. Desarrollador: Reemplace un cuerpo preparado para otra familia de API por el ejemplo de preferencia independiente y vuelva a intentarlo con el permiso de alumno correcto.

**Propietario de la interfaz de usuario y marca de verificación:** La configuración de la interfaz de usuario sin administrador/autor agrega un nuevo tipo de recurso de preferencias. El desarrollador corrige el cuerpo.

### Error de entrada genérico

**HTTP:** 400. **Título del error:** `Generic Error. Check your input.`.

**Se aplica a:** Otras formas de entrada o conversiones no válidas que no proporcionan un diagnóstico más específico.

1. Desarrollador: Compruebe el método, el host regional, los identificadores de ruta de acceso, los nombres de consulta y la estructura de datos, identificador y tipo JSON requerida en el ejemplo de esta operación.
2. Desarrollador: Elimine los parámetros no admitidos y los campos de cuerpo de solo respuesta. Vuelva a crear el cuerpo con los identificadores de cadena y las matrices documentadas.
3. Desarrollador: Haga el GET limpio pertinente para comprobar el llamador y los criterios. Si se necesita ayuda, comparta el método/ruta, el estado y el diagnóstico censurado en lugar de las credenciales o una respuesta completa del usuario.

**Propietario de IU y comprobación:** El desarrollador corrige la forma de la solicitud. Administrador > Recommendations es relevante para la configuración de la cuenta; El administrador de integración > Aplicaciones es relevante para un problema de autorización independiente. Ninguno de los dos es un sustituto de una entrada válida.

### Búsqueda de criterio vacía

**HTTP:** 200. **Resultado:** Una colección correcta vacía; no se espera ningún título de error.

**Forma de respuesta:** `data` es una matriz vacía.

**Se aplica a:** Búsqueda de producto o rol sin criterios devueltos.

1. Desarrollador: Elimine los ID y la selección de campos para intentar una lista limpia. Confirme el mismo contexto de alumno/cuenta en lugar de interpretar una búsqueda de ID vacía como un inventario global.
2. Administrador: Revise la función en vivo, la familia habilitada y los valores activos en Recommendations. Para el filtrado de alumnos predeterminado, compruebe también el acceso al catálogo del alumno.
3. Autor: Compruebe las asignaciones de funciones o productos de la formación prevista en las que se esperan criterios vinculados al catálogo.
4. Desarrollador: Utilice filter.showAllrecommendationCriteria=true sin identificadores cuando el flujo de trabajo necesite criterios de cuenta activos en lugar del conjunto predeterminado filtrado por el alumno. No resuelva una coincidencia que falte en lugar de inventar metadatos.

**Propietario de la interfaz de usuario y comprobación:** El administrador posee la configuración de recomendaciones, los valores activos y los catálogos; El autor posee asignaciones de formación. Una matriz vacía 200 no es un problema de formato de token y no prueba que no exista ningún criterio global.

## Notas importantes de uso

| Tema | Qué debe recordar |
| --- | --- |
| Datos personales frente a globales | Las escrituras de preferencias cambian las selecciones del alumno. El administrador administra los valores globales de producto/función y la configuración de cuenta |
| Funciones y permisos de OAuth | Una función de recomendación es una categoría de interés, no una función de cuenta o un permiso de OAuth |
| seguridad del POST | POST reemplaza el producto y el conjunto de funciones; incluir todas las opciones destinadas a permanecer |
| seguridad del PATCH | Las matrices de familia omitidas o vacías no eliminan las opciones. Un nivel omitido en una opción proporcionada borra el nivel almacenado |
| Niveles efectivos | La preferencia leída utiliza AVANZADO para una selección sin un nivel almacenado cuando esa familia tiene niveles habilitados |
| Eliminación | El DELETE de preferencias necesita identificadores de criterio explícitos. Omitir el DELETE necesita un ID de objeto de aprendizaje. Tampoco elimina la formación global ni los criterios de cuenta |
| Valores activos | criterios recién añadidos tras el inicio activo inactivo; La existencia en la IU del administrador por sí sola no es suficiente |
| Lecturas vacías | Los identificadores de búsqueda que faltan, están inactivos o están fuera del ámbito se pueden omitir. No utilice un resultado vacío como prueba de la eliminación global |
| Información relacionada | Los productos/roles son atributos de preferencias incrustados. Leer descripciones e imágenes mediante búsquedas independientes, no incluir |
| Continuación | Estas ocho operaciones no tienen paginación ni interfaz de cursor. Los cursores utilizados por otra API no son puntos de control de sincronización duraderos |
| Cuerpos de éxito | El POST/PATCH de preferencias y ambas acciones de omitir devuelven 202 vacío; el DELETE de preferencias devuelve 204 vacío |

Antes de repetir un cambio después de un resultado de red incierto, compruebe el estado relevante y el alumno deseado. Mantenga una distinción clara entre reemplazar opciones, eliminar opciones y eliminar una exclusión de formación.

## Crear flujos de trabajo comunes

### Configurar una pantalla de preferencias de alumno

1. **Administrador y autor:** Complete la configuración de la recomendación en vivo, los valores de los criterios activos y las asignaciones de formación previstas.
2. **Administrador de integración:** Registre una aplicación con los permisos de lectura y escritura del alumno necesarios para este flujo de trabajo.
3. **Desarrollador:** Llama al GET/usuario y conserva el data.id del alumno que ha iniciado sesión para el userId.
4. **Desarrollador:** Llame a las preferencias de sí mismo del GET y conserve su data.id para el cuerpo del POST, incluso si los atributos actuales están vacíos.
5. **Desarrollador:** Cargue las listas de funciones y productos de las familias habilitadas. Utilice las listas visibles para el alumno por defecto o la opción documentada todo activo correspondiente a la pantalla de preferencias.
6. **Alumno:** Elige productos, funciones y un nivel permitido para la familia asociada.
7. **Desarrollador:** Envíe el cuerpo de reemplazo aplicable desde el Extremo 4 y compare las opciones devueltas a través de las preferencias del usuario del GET.

No cambie las claves de API ni los tipos de recursos si la interfaz de usuario utiliza etiquetas como Topics o Regions. Obtener ID de criterio de sus respuestas de lista; no los derivan de nombres para mostrar.

### Cambiar una preferencia sin perder otras opciones

1. Lea el recurso de autopreferencia actual e identifique la opción que desea cambiar por su ID completo.
2. Obtenga ese ID de criterio de la lista de funciones o productos coincidentes si es necesario redescubrirlo.
3. Utilice el ejemplo de PATCH correspondiente. Omitir opciones no relacionadas en lugar de enviar un POST de sustitución.
4. Incluya el nivel efectivo previsto de forma explícita en una opción proporcionada habilitada para el nivel.
5. Vuelva a leer el recurso de preferencias y compare tanto la opción modificada como las opciones que desea conservar.

Una matriz de familia vacía en PATCH no es un comando de eliminación. Utilice en su lugar el flujo de trabajo de eliminación seleccionado.

### Quitar las opciones seleccionadas en lotes

1. Lea las preferencias del usuario del GET e identifique los ID de producto/función que el alumno desea eliminar.
2. Utilice el DELETE de preferencias con un máximo de diez ID separados por comas, mezclando ID de producto y de función solo donde desee.
3. Compruebe si la operación 204 está vacía y vuelva a leer el recurso de preferencias.
4. Para eliminaciones adicionales, forme el siguiente lote explícito a partir de los restantes ID previstos.
5. Deténgase cuando se hayan completado las eliminaciones previstas. No envíe una consulta de ID vacíos ni implemente un bucle de cursor para esta familia.

Este flujo de trabajo elimina opciones personales. Las definiciones de los criterios del Administrador siguen siendo independientes.

### Omitir una recomendación y eliminar la exclusión más adelante

1. Elija el curso de formación existente previsto para el flujo de trabajo del alumno y obtenga su ID de la llamada de detección de objetos de aprendizaje correspondiente en la sección [Buscar los ID que necesita](#find-the-ids-you-need).
2. Inspect selecciona el curso de formación elegido con GET /learningObjects/{id} y conserva el ID devuelto exacto y el contexto de tipo.
3. Añada la exclusión con el POST /recommendationPreferences/learningObjects/{loId}/ignore mediante el token del alumno y sin cuerpo de la solicitud.
4. Compruebe la respuesta 202 vacía. Para confirmar la exclusión, ejecute `POST /learningObjects/query` para el mismo alumno con `filter.excludeIgnoredRecommendations=true`.
5. Si el alumno elimina la exclusión, utilice DELETE en la misma ruta e ID completo, de nuevo sin cuerpo.

El registro de acciones de la aplicación y la interfaz de usuario del alumno son independientes de la GET de preferencias. Esta GET no muestra una lista de formación ignorada. Eliminar una exclusión no es un comando para publicar, inscribirse o recomendar por la fuerza el curso de formación.

### Leer metadatos de preferencias más enriquecidos

1. Comience con las preferencias del usuario GET sin seleccionar campos ni incluirlos.
2. Lea los ID de producto y función incrustados en data.attributes.
3. Agrupe los ID de producto y los ID de función por separado en lotes de un máximo de diez.
4. Utilice GET /recommendationProducts?ids=... y GET /recommendationRoles?ids=... con identificadores copiados reales.
5. Haga coincidir cada opción por el tipo de recurso esperado y su ID completo. Lea los atributos del objeto de búsqueda coincidente para su descripción o URL de imagen.
6. Mantenga una coincidencia no resuelta y compruebe los criterios activos con el administrador en lugar de adjuntar los metadatos de otro recurso por posición de matriz.

Consulte [Incluir asistencia e información relacionada](#include-support-and-related-information) para obtener ejemplos completos de solicitudes y JSON. Se trata de llamadas de lectura independientes, no de expansión include anidada.

### Conservar el nivel deseado durante una edición

1. Lea la preferencia actual y su nivel efectivo para la familia asociada de la cuenta.
2. Confirme el nivel deseado del alumno antes de cambiar esa opción.
3. Envíe el nivel explícitamente con la opción suministrada cuando se pretenda su conservación.
4. Utilice la variante del PATCH de solo ID solo cuando el alumno tenga previsto el nivel predeterminado.
5. Vuelva a leer la selección y compare su nivel. No confunda borrar un nivel con eliminar la opción de criterio.

## Prepararse para el inicio

- **Administrador:** Confirme la experiencia de recomendación en vivo y el entorno de cuenta compatible. Tratar La activación como una decisión de cuenta permanente.
- **Administrador:** Confirme las familias habilitadas, los valores activos y la asociación de nivel de producto/función. Revise los valores inactivos recién añadidos antes de exponerlos en el flujo de selección de alumno.
- **Autor:** Compruebe las asignaciones de formación y la publicación previstas; **El administrador** comprueba el acceso al catálogo correspondiente.
- **Administrador de integración:** Compruebe los permisos de lectura y escritura del alumno de la aplicación y la autorización del alumno o cuenta previstos.
- **Desarrollador:** Mantén distintos los ID de usuario, los ID de preferencias, los ID de producto, los ID de función y los ID de objeto de aprendizaje. Consíguelas desde los puntos finales de detección que aparecen en la sección [Buscar los ID que necesitas](#find-the-ids-you-need).
- **Desarrollador:** Haga que un POST de reemplazo sea deliberado; utilizar PATCH para los cambios seleccionados y DELETE para las eliminaciones seleccionadas.
- **Desarrollador:** Conserve explícitamente el nivel efectivo deseado al actualizar una opción habilitada para el nivel.
- **Desarrollador:** Controle las respuestas correctas 202 y 204 vacías sin esperar recursos JSON. Utilice la función de lectura de preferencias separada cuando corresponda.
- **Desarrollador:** Usa un máximo de diez identificadores de consulta y permanece dentro de la tasa publicada. No agregue parámetros de paginación, ordenación ni inclusión no admitidos.
- **Desarrollador:** Coincide con los metadatos relacionados por tipo e identificador, no con el índice de matriz, el nombre o el sufijo numérico. Controlar los campos opcionales ausentes sin crear valores.
- **Administrador de desarrollador e integración:** Mantén los tokens y los datos personales fuera de los registros, la salida de Curl compartida, las capturas de pantalla y los ejemplos de soporte. Utilice el host regional asignado a la cuenta.
- **Alumno y desarrollador:** Antes de usarlos con datos de alumno, realice el reemplazo, la actualización, la eliminación y el omitir flujos de trabajo con datos de prueba.

## Preguntas más frecuentes

**¿Puede un token de administrador leer o cambiar las preferencias de recomendación de un alumno?**
No. Las ocho operaciones de esta familia son solo para alumnos. Las lecturas y escrituras preferentes son de sólo lectura; las operaciones ignore utilizan el propio alumno del token. El acceso del administrador a otras familias de API no autoriza estas llamadas.

**¿Es un rol de recomendación el mismo que un rol de cuenta de ALM?**
No. Una función de recomendación es una categoría de interés configurada, como Analista de datos. No asigna permisos de alumno, administrador, autor o administrador de integración y no es una concesión de OAuth.

**¿Dónde puedo obtener el ID de preferencia del primer POST?**
Obtenga el userId del llamador de GET /user y, a continuación, llame a GET /users/{userId}/recommendationPreferences. Copie data.id de esa respuesta. El recurso de preferencias puede devolverse incluso cuando no hay ninguna opción presente.

**¿Debo usar POST o PATCH?**
Utilizar POST para una sustitución deliberada y completa de las opciones de producto y función. Utilice PATCH para agregar o actualizar las opciones proporcionadas y conservar las opciones no mencionadas. Utilice DELETE con ID de criterio para quitar las opciones seleccionadas.

**¿Por qué una matriz de roles o productos vacía no elimina las opciones de PATCH?**
Una matriz de familias omitida o vacía no cambia las selecciones existentes de esa familia. La eliminación se realiza con el DELETE de preferencias y los identificadores de criterios explícitos. En su lugar, una familia habilitada vacía en POST no supera la comprobación de selección obligatoria.

**¿Por qué cambió un nivel a AVANZADO?**
Una opción suministrada sin un nivel en el PATCH borra el nivel almacenado. Cuando esa familia tiene niveles habilitados, la preferencia leída utiliza AVANZADO para una selección sin un nivel almacenado. Envíe el nivel deseado de forma explícita para conservarlo.

**¿Puede un criterio seleccionado tener varios niveles?**
No. Como máximo se acepta un nivel por criterio proporcionado. Los valores permitidos son BEGINNER, INTERMEDIATE y ADVANCED, con el caso exacto que se muestra aquí.

**¿Pueden los productos y las funciones tener niveles en la misma carga?**
No. La cuenta asocia niveles con productos o roles. Enviar niveles solo para la familia asociada; utilice la configuración del administrador para elegir la variante de cuerpo correcta.

**¿Por qué falta un criterio en una búsqueda?**
La lista devuelta depende de los valores activos y, para la detección predeterminada, del filtrado del alumno y el contexto del catálogo. Una búsqueda de ID centrada omite los ID que faltan, los inactivos o los de cuentas cruzadas. El administrador comprueba Recommendations y los valores activos; el autor comprueba las asignaciones de formación pertinentes.

**¿Por qué una búsqueda de Id. explícito difiere de una lista limpia?**
Los ID explícitos seleccionan directamente los criterios de cuenta activa solicitados en lugar de utilizar la detección de ID visible predeterminada. El parámetro show-all se omite con identificadores. Utilice una lista limpia para comprobar la familia habilitada y sus resultados visibles para el alumno predeterminados.

**¿Puede un alumno seleccionar criterios fuera de la lista filtrada predeterminada?**
Las escrituras de preferencias utilizan criterios de cuenta activos. La opción documentada de mostrar todo sin ID puede recuperar los criterios de cuenta activos en lugar del conjunto predeterminado filtrado por catálogo. La selección de criterios no concede acceso a todos los cursos de formación relacionados.

**Existe un valor en la IU del administrador. ¿Por qué no está disponible para la selección?**
Comprobar su estado activo, no solo su existencia. Nuevos valores de criterio añadidos tras el inicio activo inactivo. El administrador gestiona su disponibilidad; un POST de preferencias no crea ni activa valores globales.

**¿Por qué no se admite la inclusión cuando el modelo muestra relaciones?**
Include es una capacidad de extremo, no una consecuencia automática de un modelo que tiene relaciones. Ninguna de estas ocho operaciones se expande e incluye rutas. Los productos y funciones son atributos incrustados en las preferencias; las páginas opcionales son la vinculación en las respuestas de búsqueda. Utilice lecturas de criterio independientes para metadatos adicionales.

**¿Puedo paginar un producto o una lista de funciones?**
En estas operaciones no se admite ningún parámetro de paginación u ordenación. El límite de diez ID se aplica a los lotes de consulta específicos, no a una página de la colección sin filtrar. No importe el comportamiento de la página desde otra familia de API.

**¿Las preferencias de GET muestran resultados de formación o recomendación omitidos?**
No. Devuelve las selecciones de productos y funciones con los niveles aplicables. Las operaciones de omitir no devuelven un recurso de lista de omisión. Revise la experiencia de recomendación del alumno por separado al evaluar ese flujo de trabajo.

**¿Puedo ignorar una ayuda de trabajo con estos puntos finales?**
No. Aceptan ID de curso, programa de aprendizaje y certificación. Las ayudas de trabajo se rechazan y ninguna configuración de administrador o autor convierte la ayuda de trabajo en un tipo aceptado aquí.

**¿Puedo cambiar el nombre de los productos a temas de mi IU?**
Sí, se puede cambiar el nombre de las etiquetas de los criterios de la cuenta en la IU del administrador. No modifique las claves de API productos/roles, los tipos de recursos recomendaciónProducto/recomendaciónRole ni las cadenas de ID devueltos.

**¿Puede el DELETE de preferencias deshacer activarse?**
No. La transmisión es permanente. El DELETE de preferencias elimina las opciones de alumno seleccionadas; no revierte la configuración de recomendación de cuenta.

**¿Por qué la lista de referencia de API 200 mientras una escritura devuelve 202 o 204?**
Controle el estado correcto indicado para la operación en esta guía: POST/PATCH de preferencias y ambas acciones de ignorar devuelven vacío 202 Aceptado; el DELETE de preferencias devuelve 204 Sin contenido vacío. Lea las preferencias a través de GET en lugar de esperar un recurso JSON en la respuesta de escritura.

## Recursos adicionales

| Recurso | ¿Qué cubre? |
| --- | --- |
| [Manual del desarrollador de Adobe Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual) | Registro de aplicaciones, permisos de OAuth, convenciones de API y flujos de trabajo generales de desarrollador |
| [Recommendations en Adobe Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/introduction/recommendations-adobe-learning-manager) | Configuración del administrador, preparación de datos, activación, asignaciones de autores y flujos de trabajo de recomendaciones de alumnos |
| [Introducción a la recomendación basada en Inteligencia artificial](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/ai-based-recommendations) | Antecedentes sobre la experiencia de recomendación de la IA; utilice la configuración de cuenta adecuada para los flujos de trabajo basados en criterios de esta guía |
| [Referencia de la API Swagger de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) | Elija Alumno para estas ocho operaciones; utilizar el host de EE.UU. sólo para una cuenta asignada a esa región |
| [Referencia de la API Swagger de la UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | Selector de función regional y referencia de punto final para una cuenta de la UE |
| [Referencia de API Swagger de APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | Selector de rol regional y referencia de punto final para una cuenta APAC |
| [Referencia de la API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | Selector de función regional y referencia de punto final para una cuenta de Francia |

Utilice siempre el host regional asignado a la cuenta para la autorización y las solicitudes. Revise los requisitos previos para las familias habilitadas antes de utilizar un cuerpo JSON de otra configuración de cuenta.
