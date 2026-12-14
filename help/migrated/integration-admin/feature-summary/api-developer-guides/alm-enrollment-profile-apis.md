---
title: 'API de perfil de inscripción de Adobe Learning Manager: Guía del desarrollador'
description: Cree perfiles de registro externos, incorpore alumnos externos y mueva alumnos de un perfil a otro.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: enrollment profile
guide_version: v3
endpoint_count: 7
http_methods:
  - GET
  - POST
  - PATCH
source-git-commit: 3c82d70e8e5056291636b22f0f03fc926236caca
workflow-type: tm+mt
source-wordcount: '12353'
ht-degree: 4%
---

# API de perfil de inscripción de Adobe Learning Manager

**URL de solicitud regional:** Los ejemplos de solicitud de esta guía utilizan la región de EE. UU. Confirme la región de su cuenta y utilice las direcciones URL de solicitud regional correspondientes. Los ejemplos se probaron en una cuenta regional de los Estados Unidos y no se probaron por separado en las demás regiones.

**Respuestas y límites aplicables a cada operación de esta guía**

- **Formato de error.** Una respuesta de error de API contiene el estado HTTP, un `title` en inglés y un mensaje `source.info` con los detalles. Se devuelve un campo `code` solo para errores del tipo &quot;el objeto no existe&quot;. Coincidir en el estado y `title`.
- **Errores inesperados.** Un error inesperado del lado del servidor devuelve HTTP 400 con el título `Generic Error. Check your input.`
- **Token de acceso rechazado.** El servicio de autorización rechaza una solicitud con un token de acceso no válido, caducado o de ámbito insuficiente con HTTP 401 y el título `Execution Error` antes de que llegue a la API.
- **Demasiadas solicitudes.** Las tasas de solicitud que se muestran en la referencia de API son etiquetas informativas. Adobe Learning Manager configura la tasa de cumplimiento y puede variar según la cuenta, la aplicación o el usuario. Las operaciones que no tienen una tasa propia pueden compartir un presupuesto de solicitud para cada usuario y método HTTP. Una solicitud que supere el límite se rechaza con HTTP 429 y el cuerpo `{"message":"429 Too many requests"}`, que no sigue el formato de error anterior. La respuesta incluye `Retry-After` (el número de segundos de espera), `x-rate-limit` (la velocidad configurada) y `x-burst` (la ráfaga configurada). Espere `Retry-After` y vuelva a intentarlo más despacio y con una concurrencia menor.

Conecta a clientes, partners, proveedores y otros alumnos externos con Adobe Learning Manager. Las API de perfil de inscripción le ayudan a crear perfiles de registro externos, administrar su configuración, añadir alumnos y mover alumnos entre perfiles.

Esta guía abarca siete operaciones de la familia de API **enrollment profile**. Los siete requieren un token de OAuth de contexto de administrador. Gestionan el registro externo, no la inscripción en cursos o rutas de aprendizaje.

**Antes de comenzar:** Use una cuenta de prueba e identidades de prueba aprobadas para los cambios. La configuración de perfil puede afectar al registro, el estado del alumno, las asignaciones del responsable y las notificaciones. Lea la configuración actual antes del PATCH y lea de nuevo el resultado después de cada cambio.

[Abra la referencia de la API Swagger de la región de su cuenta](#test-in-the-swagger-api-reference).

## Índice

1. [Ámbito y asignación de recursos](#scope-and-resource-map)
2. [Referencia rápida y matriz de funciones](#quick-reference-and-role-matrix)
3. [Dependencias de configuración de administración e integración](#admin-and-integration-setup-dependencies)
4. [Autenticación, regiones, privacidad y seguridad de escritura](#authentication-regions-privacy-and-write-safety)
5. [Solicitudes, paginación, ordenación y límites](#requests-pagination-sorting-and-limits)
6. [Campos de recursos y referencia de identificador](#resource-fields-and-identifier-reference)
7. [Extremo 1: GET /externalProfiles](#endpoint-1)
8. [Extremo 2: POST /externalProfiles](#endpoint-2)
9. [Extremo 3: GET /externalProfiles/{id}](#endpoint-3)
10. [Extremo 4: PATCH /externalProfiles/{id}](#endpoint-4)
11. [Extremo 5: GET /externalProfiles/{id}/users](#endpoint-5)
12. [Extremo 6: POST /externalProfiles/{id}/users](#endpoint-6)
13. [Extremo 7: POST /externalProfiles/{id}/users/{userId}](#endpoint-7)
14. [Recursos relacionados e incluir tutorial](#related-resources-and-include-walkthrough)
15. [Solucionar errores](#troubleshoot-errors)
16. [Notas importantes de uso](#important-usage-notes)
17. [Crear flujos de trabajo comunes](#build-common-workflows)
18. [Prepararse para el inicio](#prepare-for-launch)
19. [Preguntas más frecuentes](#faq)
20. [Recursos adicionales](#additional-resources)

## Ámbito y asignación de recursos

Un perfil de registro externo reúne un enlace de registro, un gestor de perfil, la asignación de licencias, la caducidad y la configuración de registro para una audiencia externa. Un perfil puede servir para muchos alumnos. La creación de un perfil no crea un alumno ni asigna contenido de aprendizaje.

| Recurso o concepto | Significado | Distinción importante |
| --- | --- | --- |
| Perfil de registro externo | El recurso `externalProfile` devuelto por esta familia | No es el atributo de puesto `profile` en un `user` |
| Alumno externo | Un ALM `user` asociado con un perfil de registro externo | No es un visitante anónimo ni un recurso de inscripción en cursos |
| Administrador de perfiles | El alumno identificado por el correo electrónico del administrador de perfiles cuando existe el usuario correspondiente. | No enviar una anulación del responsable al crear un usuario de perfil |
| URL de registro | `url` generado para un perfil | Material de registro sensible; no es un token de acceso de OAuth |
| Clave de acceso | El `accessKey` generado utilizado con la dirección URL de registro | No es el ID de perfil; no se puede rotar a través del PATCH de perfil |
| Límite de puestos | La asignación de perfil establecida por `seatLimit` | No es un límite de asientos de instancia de curso |
| Recuento de inscripciones | El número de usuarios activos asociados al perfil. | No es un recuento de inscripciones de cursos ni de todos los estados de usuario |
| Activado | Controla la disponibilidad del perfil y participa en la activación/suspensión de alumnos | Diferente de pausar el nuevo registro |
| En pausa | Detiene el nuevo registro en ese perfil | No realiza la acción de activación/suspensión de todo el perfil de `enabled` |
| Vencimiento | La fecha de caducidad del perfil | El procesamiento de perfiles caducados puede deshabilitar el perfil y suspender a sus usuarios |

### Límites de esta familia

Estas siete operaciones no proporcionan eliminación de perfiles, una GET de un solo miembro en la ruta de perfil, movimientos de usuarios en bloque, administración de contraseñas, una API de inicio de sesión, finalización de verificación por correo electrónico ni administración de inscripción en cursos. Utilice la interfaz de usuario de administrador compatible o la familia de API documentada por separado para esas tareas. No inferir puntos finales públicos de acciones de interfaz de usuario.

## Referencia rápida y matriz de funciones

Las rutas de acceso de esta guía son relativas al host regional seguido de `/primeapi/v2`. Los nombres y valores distinguen mayúsculas de minúsculas. Los ámbitos de OAuth son concesiones de aplicaciones, no simplemente las funciones que una persona puede seleccionar en la interfaz de ALM.

| # | Operación | Contexto del alumno | Subvención de OAuth para administradores | Respuesta correcta |
| --- | --- | --- | --- | --- |
| 1 | `GET /externalProfiles` | No admitido | `admin:read` | `200`; Matriz `data` de `externalProfile` |
| 2 | `POST /externalProfiles` | No admitido | `admin:write` | `200`; un `externalProfile` |
| 3 | `GET /externalProfiles/{id}` | No admitido | `admin:read` | `200`; un `externalProfile` |
| 4 | `PATCH /externalProfiles/{id}` | No admitido | `admin:write` | `200`; un `externalProfile` |
| 5 | `GET /externalProfiles/{id}/users` | No admitido | `admin:read` | `200`; Matriz `data` de `user` |
| 6 | `POST /externalProfiles/{id}/users` | No admitido | `admin:write` | `200`; un `user` |
| 7 | `POST /externalProfiles/{id}/users/{userId}` | No admitido | `admin:write` | `201`; sin cuerpo de respuesta |

La referencia de API de alumno puede mostrar el modelo `externalProfile` sin exponer estas operaciones. Una definición de modelo no es permiso para llamar a un extremo. El acceso a la interfaz de usuario del autor, el responsable o el administrador de integración por sí solo no sustituye al token de contexto de administrador y la concesión de OAuth necesarios. El acceso de administrador no es un superconjunto universal de API de alumno; Siga las reglas de permisos propias de cada familia de API.

No se muestra ninguna tasa de solicitudes de administración específica del punto final numérica para estas siete operaciones. No aplique una tasa de la familia de API de usuario ni de puntos finales de alumno. Mantenga limitada la simultaneidad de solicitudes y siga las instrucciones de control de respuestas de la sección [Solicitudes, paginación, ordenación y límites](#requests-pagination-sorting-and-limits).

## Dependencias de configuración de administración e integración

### Preparar la integración

1. El administrador de integración registra la aplicación en **Aplicaciones** y selecciona los permisos de lectura/escritura necesarios del administrador. Obtenga un token de contexto de administrador para la cuenta deseada.
2. El administrador confirma la región de la cuenta, la audiencia externa y el correo electrónico del administrador de perfiles deseado. Utilice las direcciones de correo electrónico de prueba aprobadas antes de enviar notificaciones al alumno.
3. En **Administrador > Usuarios > Externos**, inspeccione los perfiles existentes, su estado, caducidad, configuración de registro y **Puestos usados**. Reutilice un perfil adecuado existente en lugar de crear nombres duplicados.
4. Confirme si la cuenta requiere un identificador exclusivo del usuario. Indique qué sistema de identidad proporciona ese valor y qué campos activos de alumnos externos están activados.
5. Decida por separado si el perfil debe estar activado, si el registro debe pausarse, si se requiere la verificación por correo electrónico y qué dominios de correo electrónico pueden registrarse.
6. Registre la URL de la imagen actual y la configuración de inactividad antes que cualquier PATCH de perfil. Si se omiten estas opciones, se pueden borrar.

### Crear o inspeccionar un perfil en la IU del administrador

El administrador puede abrir **Usuarios > Externos > Agregar** para crear un perfil de registro externo. La configuración del perfil incluye **Nombre de perfil**, **Correo electrónico del administrador**, **Límite de puestos** y **Caducidad**. La opción image y **Configuración avanzada** proporcionan la imagen de perfil, el requisito de inicio de sesión, los dominios permitidos y la configuración de verificación por correo electrónico.

La página Usuarios externos también proporciona el control de estado, la dirección URL de registro y **Acciones > Pausar / Reanudar**. Seleccione **Puestos usados** para inspeccionar a los alumnos. Para mover un alumno seleccionado a la interfaz de usuario, use **Acciones > Cambiar perfil**.

### Mapa de dependencias de configuración a API

| Propietario y configuración | Impacto de API | Guía de integración |
| --- | --- | --- |
| Administrador de integración: token y permisos de aplicación | Controla el acceso autorizado a la API | Seleccione la concesión de OAuth requerida; cambiar un selector de funciones de referencia no cambia un token |
| Administrador: estado de perfil habilitado | La creación de usuarios rechaza perfiles deshabilitados; cambiar el estado puede activar o suspender usuarios de perfiles | Revisar el impacto del alumno antes de cambiar `enabled` |
| Administrador: pausar/reanudar | La creación de usuarios rechaza perfiles en pausa | Use `paused` para administrar nuevos registros, no como sustituto de una decisión de estado habilitado |
| Administrador: asignación de puestos | Afecta a los nuevos usuarios y pasa al perfil. | Inspect **Puestos usados** y conoce las diferentes reglas de recuento en la sección 5 |
| Administrador: caducidad del perfil | Afecta al registro y al procesamiento del ciclo de vida del perfil caducado | La ampliación de la fecha por sí sola no reactiva a los usuarios suspendidos |
| Administrador: correo electrónico y abono de responsable | Afecta a las relaciones de notificación; los cambios de responsable requieren un miembro de perfil existente elegible | Comprobar la lista de miembros antes de cambiar `managerEmail` |
| Administrador: dominios permitidos | Restringe los dominios de correo electrónico de nuevos usuarios | Usar valores de dominio aprobados exactos como `@example.com` |
| Administrador: verificación por correo electrónico | Afecta a los tokens de verificación y notificaciones de alumnos | Crear un usuario no es una prueba de que el alumno haya verificado la dirección de correo electrónico |
| Administrador: configuración de inactividad | Controla la eliminación automática de alumnos externos inactivos; véase la advertencia en la sección 6 | Conservar el valor actual de `loginRequired` al actualizar otra configuración. No establezca un valor a menos que se apruebe la eliminación de alumnos inactivos |
| Administrador: imagen de perfil | Un valor de imagen de PATCH omitido puede eliminar la imagen existente | Mantener el `imageUrl` actual cuando la imagen debe permanecer |
| Administrador: UUID de cuenta y configuración de campo activo | Afecta a los identificadores únicos obligatorios y a los campos de usuario externo aceptados | No suponga que la configuración de identidad de una cuenta se aplica a otra |
| Administrador: configuración de interacción | La participación en el perfil también depende de la configuración de la cuenta | `gamificationEnabled` en este recurso es una configuración de perfil, no una forma de omitir la configuración de la cuenta |

Un autor no posee una configuración de perfil externo y no puede corregir un error de concesión de OAuth, token o formato JSON mediante controles de creación. La administración de perfiles y la creación de contenido son tareas independientes.

## Autenticación, regiones, privacidad y seguridad de escritura

Utilice el host asignado a su cuenta de ALM para las solicitudes de autorización y API. No seleccione otra región para solucionar un problema de autorización o de visibilidad de los datos.

### Prueba en la referencia de la API Swagger

| Región Cuenta | Referencia de API Swagger | Host de API |
| --- | --- | --- |
| US | [Abrir la referencia de la API Swagger de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir la referencia de la API Swagger de la UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir la referencia de API Swagger de APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Abrir la referencia de la API de France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Abra la referencia de la región de su cuenta. En **Seleccionar rol**, elige **Administrador** para las siete operaciones de esta guía. Al seleccionar **Alumno**, las operaciones no están disponibles para un token de alumno.
2. Seleccione **Autorizar** y use la cuenta coincidente y los permisos de aplicación aprobados. Mantenga privados los tokens y los secretos de la aplicación.
3. Expanda **perfil de inscripción**, abra la operación e introduzca la ruta de acceso y los valores de consulta. Para una operación JSON-body, utilice el ejemplo del cuerpo de la solicitud independiente en la sección de extremos después de reemplazar los valores ficticios.
4. Seleccione **Probar!** para enviar la solicitud. Inspect **Request URL**, el valor **Curl** generado, el estado HTTP y el cuerpo de la respuesta. El valor de Curl se muestra mediante la referencia; esta guía no requiere copiarla ni ejecutarla.
5. Confirme el host regional y la cuenta prevista. Censurar tokens de acceso, información personal, claves de acceso de registro y direcciones URL de registro antes de compartir la solicitud o respuesta.

**Pruébalo! envía una solicitud real.** Utilice una cuenta de prueba para la creación, los cambios de perfil, la creación de usuarios y los movimientos. Los ejemplos siguientes utilizan ID ficticios, correos electrónicos y identificadores únicos. Reemplácelos con valores aprobados de su cuenta; los valores de ejemplo no establecen que una solicitud se realice correctamente. Los ejemplos de respuestas son ilustraciones abreviadas, no exportaciones de cuentas o una garantía de que aparecen todos los atributos opcionales.

### Encabezados

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para las tres escrituras de JSON-body, utilice también:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

El POST de movimiento de usuarios no tiene **cuerpo**. No reemplace su parámetro de consulta `targetEPId` requerido por un atributo JSON.

### Privacidad y privilegios mínimos

- Mantenga los tokens de administrador en un motor de confianza. No exponga un extremo de reenvío que permita a un navegador enviar perfiles o ID de usuario arbitrarios con sus credenciales de administrador.
- Los correos electrónicos del administrador de perfiles, las listas de miembros, los campos activos, los metadatos y las relaciones de informes pueden contener información personal u organizativa. Recupere y conserve sólo lo que necesita la aplicación.
- Tratar `accessKey` y el `url` generado como material de registro. Compartir una URL de registro válida solo con la audiencia prevista; no lo ponga en registros o análisis públicos.
- Una dirección URL de registro no tiene permiso para llamar a las API administrativas. No adjunte tokens de portador al compartir un vínculo de registro.
- Utilice el perfil y los ID de usuario devueltos para la cuenta deseada. No intente mover usuarios entre cuentas con este flujo de trabajo.

### Tratamiento seguro de las escrituras

Lea el destino antes de actualizarlo o moverlo. Mantenga los cambios deseados y la configuración original en el registro de operaciones de su integración. Estas solicitudes no proporcionan una clave de prevención de duplicados documentada.

Un cambio de administrador de perfiles puede completarse antes de que se rechace otro campo de PATCH proporcionado. La creación de usuarios externos también incluye actualizaciones de seguimiento. Después de un error, tiempo de espera o respuesta interrumpida, lea el perfil o el estado del usuario antes de decidir si desea volver a intentarlo. No suponga que una respuesta fallida significa que no se ha producido ningún cambio.

Para una respuesta de movimiento `201` sin cuerpo, no intente analizar una cadena vacía como JSON. Confirme el resultado con lecturas separadas.

## Solicitudes, paginación, ordenación y límites

### Formatos de solicitud

| Operación | Formato de solicitud | Regla importante |
| --- | --- | --- |
| `POST /externalProfiles` | `data.type` y `data.attributes` | Tipo `externalProfile`; cuatro atributos necesarios |
| `PATCH /externalProfiles/{id}` | `data.id`, `data.type` y `data.attributes` | El ID de cuerpo debe identificar el mismo perfil que la ruta; conservar la configuración que no se debe borrar |
| `POST /externalProfiles/{id}/users` | `data.type` y `data.attributes` | Tipo `user`; nombre y correo electrónico requeridos; no hay `data.id` o reemplazo del administrador |
| `POST /externalProfiles/{id}/users/{userId}` | Ruta de acceso y parámetros de consulta | Se requiere `targetEPId`; **ningún cuerpo** |
| Todas las operaciones de GET aquí | Ruta de acceso y parámetros de consulta admitidos | Sin cuerpo de solicitud |

Use el objeto `data` externo exactamente como se muestra en los ejemplos de escritura. Un inventario de campos de respuesta no es una lista de campos modificables. No copie una respuesta de GET completa, una URL de registro generada, una clave de acceso, un recuento o relaciones en una solicitud de creación.

### Paginación y ordenación

En esta familia solo se paginan la lista de perfiles y la lista de usuarios de perfiles.

| Parámetro o comportamiento | Lista de perfiles | Lista de usuarios del perfil |
| --- | --- | --- |
| `page[offset]` | Entero no negativo; predeterminado `0` | Entero no negativo; predeterminado `0` |
| `page[limit]` | Predeterminado `10`; hasta `100` sin `include` | Predeterminado `10`; hasta `100` sin `include` |
| `page[cursor]` | No admitido | No admitido |
| Filtro de lote de `ids` | No admitido | No admitido |
| `sort` controlado por solicitud | No admitido; los perfiles se muestran por nombre ascendente | No admitido; no dependen de un orden estable de miembros |
| `include` | Sin expansión de recursos relacionados | Sin expansión de recursos relacionados |

Comience con `page[limit]=10`. Utilice un tamaño de página positivo para la digitalización. Un valor `include` no vacío baja la validación del límite de páginas a `10`, pero no habilita la expansión en estos puntos finales; dejar `include` desactivado.

Para una página no incluida más grande:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=100
```

Para la siguiente página de desplazamiento, conserve la cuenta, la función, los filtros y el tamaño de página. Prefiera un `links.next` devuelto cuando esté presente. Si la aplicación avanza por sí misma, avance por el tamaño de página solicitado, protéjase contra las páginas repetidas y concilie los resultados por tipo de recurso e ID.

Las listas no son una fuente de cambios duraderos ni una instantánea estable. Los registros, movimientos, cambios de estado o exclusiones simultáneos pueden cambiar una digitalización. No almacene un desplazamiento como punto de comprobación de sincronización duradera. Los cursores de otros puntos finales de ALM tampoco son puntos de control de sincronización duraderos y no son entradas para estas listas.

### Estados de usuario y recuentos de puestos

| Valor o acción | Usuarios contados o devueltos |
| --- | --- |
| Perfil `enrollmentCount` | Usuarios de perfil activos |
| Lista de miembros sin `filter.userStates` | `ACTIVE`, `DELETED` y `SUSPENDED` |
| Lista de miembros con `filter.userStates=ACTIVE` | Solo usuarios activos |
| Comprobación de la capacidad del nuevo perfil de usuario | Recuento activo en comparación con el límite de puestos |
| Moverse a un perfil de destino | Los usuarios activos y suspendidos de destino consumen la capacidad comprobada por el movimiento |

Por lo tanto, la longitud predeterminada de la lista de miembros no es intercambiable con `enrollmentCount` o la capacidad de movimiento disponible. Los usuarios purgados se excluyen de los resultados de los miembros y las exclusiones pueden acortar una página. Una lista vacía no es prueba de que el perfil proporcionado exista.

### Manejo de límites y respuestas

| Entrada o comportamiento | Regla |
| --- | --- |
| Nombre de perfil | Máximo de `25` caracteres; utilizar un valor recortado significativo |
| `seatLimit` | Número JSON integral de `1` a `99998` |
| Vencimiento del perfil suministrado | Fecha futura estrictamente antes de `2032-12-31T18:29:59.999Z` |
| ID de perfil y de destino de movimiento | Cadenas numéricas obtenidas de lecturas o creación de perfiles |
| Movimiento de miembro | Un usuario de ruta por solicitud, no una matriz ni un lote |
| Tamaño de página sin `include` | Hasta `100`; predeterminado `10` |
| Incluye anidadas en esta familia | No admitido; no se aplica la asignación de profundidad de inclusión |
| Tasa de administración específica del terminal | No se muestra ninguna tasa numérica |

Envíe las fechas en el formulario de marca de hora de estilo UTC mostrado, por ejemplo `2028-12-31T18:29:59.000Z`. Elija un valor futuro dentro del límite permitido en lugar de reutilizar una fecha de ejemplo antigua. Enviar números y valores booleanos como números JSON y valores booleanos, no como cadenas entre comillas.

No trate la ausencia de una tasa de punto final numérico como uso ilimitado. Para una respuesta HTTP `429`, se debe respetar `Retry-After` cuando se proporcione y reducir la concurrencia. Reconciliar los resultados de escritura antes de reintentarlo; utilice reintentos limitados sólo cuando la operación y el error lo hagan apropiado. Corrija los errores de entrada antes de volver a enviarlos.

## Campos de recursos y referencia de identificador

### atributos externalProfile

Una respuesta de perfil coloca su identificador y tipo de recurso en `data.id` y `data.type`. Los campos siguientes están bajo `data.attributes`. Los valores opcionales pueden estar ausentes; las respuestas de creación no reemplazan una GET de seguimiento al confirmar los valores predeterminados almacenados.

| Atributo | Tipo JSON | Significado y guía de escritura |
| --- | --- | --- |
| `name` | Cadena | Obligatorio en el momento de su creación; máximo 25 caracteres; se puede actualizar |
| `managerEmail` | Cadena | Obligatorio en el momento de su creación; para cambiarlo más adelante, es necesario un miembro activo existente que cumpla los requisitos del perfil habilitado. |
| `seatLimit` | Entero | Obligatorio en el momento de su creación; valores permitidos de `1` a `99998`; se puede actualizar |
| `expiry` | Marca de tiempo de cadena | Obligatorio en el momento de su creación; un nuevo valor proporcionado debe estar fechado en el futuro y por debajo del límite superior |
| `enabled` | Booleano | El valor predeterminado es `true` para un nuevo perfil cuando se omite; cambiarlo puede afectar al estado miembro |
| `paused` | Booleano | Los nuevos perfiles comienzan sin pausar; cambiar a través del PATCH después de crearlo, no basándose en un valor de creación |
| `allowedDomains` | Conjunto de cadenas | Sufijos de correo electrónico aprobados, como `@example.com`. Se acepta una dirección de correo electrónico cuando termina con cualquier valor enumerado; la comparación distingue entre mayúsculas y minúsculas. Incluir siempre el `@` principal: un valor como `example.com` también acepta `user@notexample.com` y `@example.com` no acepta subdominios como `user@mail.example.com`. Una matriz vacía elimina la restricción de dominio |
| `verifyEmail` | Booleano | El valor predeterminado es `false` para un nuevo perfil; habilita el flujo de trabajo de verificación por correo electrónico cuando es verdadero |
| `gamificationEnabled` | Booleano | El valor predeterminado es `false` para un nuevo perfil; la participación en perfiles funciona con la configuración de cuentas |
| `loginRequired` | Entero | Período de eliminación automática en días; el intervalo almacenado está entre 0 y 65535. Sólo se aplica cuando es mayor que 0 y un valor omitido significa que no hay límite. Consulte la siguiente advertencia. Al omitirlo en PATCH, se borra la configuración actual |
| `imageUrl` | URL de cadena | Referencia de imagen de perfil; Si se omite en PATCH, se puede eliminar la imagen actual. |
| `enrollmentCount` | Entero | Recuento de usuarios activos; los valores proporcionados se omiten al crear perfiles y al crear el PATCH |
| `accessKey` | Cadena | Clave de acceso de registro generada; no se puede cambiar a través de PATCH |
| `url` | URL de cadena | URL de registro generada; utilizar el valor devuelto en lugar de construir uno |

>[!WARNING]
>
>`loginRequired` controla la eliminación automática.** Si un perfil está habilitado y `loginRequired` es mayor que 0, un proceso programado elimina a los alumnos externos activos del perfil que no tienen ninguna función adicional y cuyo último inicio de sesión registrado es anterior a esos muchos días. Establezca `loginRequired` solo cuando el administrador haya aprobado la eliminación de alumnos inactivos. Omítala cuando no desee eliminarla automáticamente y no copie un valor de un ejemplo o de otro perfil.

El recurso de perfil no tiene relaciones que expandir. Usar `data.type = externalProfile`; no agregue `attributes.type` como una configuración de registro o un discriminador de recursos alternativo.

### Reglas de conservación de PATCH de perfil

| Campo | Cuando se omite del PATCH | Cambio deliberado |
| --- | --- | --- |
| `name`, `managerEmail`, `expiry` | Valor actual retenido; las cadenas vacías también lo conservan | Proporcione el nuevo valor y cumpla sus reglas de validación |
| `seatLimit` | Valor actual retenido | Proporcione un entero permitido |
| `accessKey` | Valor actual retenido; una cadena vacía también la conserva | No se admite la rotación; se rechaza otra clave suministrada no vacía |
| `allowedDomains` | Se mantiene la lista actual | Suministre la lista de sustitución; `[]` quita la restricción |
| `enabled`, `paused`, `verifyEmail`, `gamificationEnabled` | Valor actual retenido | Proporcionar `true` o `false` deliberadamente |
| `imageUrl` | La imagen actual se puede eliminar | Copiar la dirección URL actual si la imagen debe permanecer |
| `loginRequired` | Se borra la configuración de inactividad actual | Copiar el valor del día actual si debe permanecer |
| `enrollmentCount` | No es una configuración de escritura | No lo envíes |

>[!IMPORTANT]
>
>Lea primero el perfil. Conserve la dirección URL de la imagen actual y el período de inactividad al actualizar un campo no relacionado. Mantener los mismos nombres de campo no hace que todos los campos omitidos se comporten como una actualización parcial normal.

### Campos de respuesta de usuario

Las listas de miembros y las respuestas de creación devuelven `user`, no `externalProfile` y no un recurso compuesto de usuario de perfil. `data` es una matriz para una lista de miembros y un objeto para la creación de usuarios.

| Atributo o relación | Tipo JSON | Significado |
| --- | --- | --- |
| `attributes.name`, `attributes.email` | Cadenas | Identidad del alumno y nombre para mostrar |
| `attributes.userUniqueId` | Cadena | Valor de identidad único definido por la cuenta; no `data.id` |
| `attributes.userType`, `attributes.state` | Cadenas | Población de usuarios y estado de usuario actual; crear entradas usar `EXTERNAL` y `ACTIVE` |
| `attributes.profile` | Cadena | Valor del perfil de usuario/cargo; no es un ID de perfil externo |
| `attributes.avatarUrl`, `attributes.bio` | Cadenas | Referencia y biografía del avatar |
| `attributes.uiLocale`, `attributes.contentLocale`, `attributes.timeZoneCode` | Cadenas | Preferencias de visualización del usuario, idioma del contenido y zona horaria |
| `attributes.fields`, `attributes.metadata` | Objetos | Campos activos y metadatos de usuario configurados |
| `attributes.roles` | Conjunto de cadenas | Etiquetas de funciones de usuario; no son subvenciones de OAuth |
| `attributes.lastLoginDate` | Cadena de marca de tiempo | Fecha de inicio de sesión registrada cuando se devuelve |
| `attributes.pointsEarned`, `attributes.pointsRedeemed` | Enteros | Valores de punto de interacción cuando se devuelven |
| `attributes.gamificationEnabled` | Booleano | Valor de interacción del usuario cuando se devuelve |
| `attributes.enrollOnClick` | Booleano | Preferencia de inscripción de usuarios |
| `attributes.preferredResolution` | Cadena | Preferencia de resolución de usuario |
| `attributes.binUserId` | Cadena | Identificador binario del usuario cuando se devuelve; no es el ID de usuario de ruta numérica |
| `relationships.account.data` | Objeto de identificador de recursos | Vinculación de cuenta con `type=account` y su `id` |
| `relationships.manager.data` | Objeto de identificador de recursos | Vinculación del administrador con `type=user` y su `id`, cuando se devuelve |

Este es un inventario de campos de respuesta, no un permiso para enviar todos estos valores durante la creación del usuario. Use las entradas de creación documentadas en el [Extremo 6](#endpoint-6) y las API de usuario documentadas por separado para otras tareas de administración de usuarios.

### Dónde obtener cada identificador

| Valor utilizado en esta guía | Dónde obtenerlo. | Cómo se usa |
| --- | --- | --- |
| Id. de perfil de origen, como `22001` | `GET /externalProfiles` -> cada `data[].id` o `POST /externalProfiles` -> `data.id` | Detalle del perfil/ruta del PATCH y perfil de origen para llamadas de miembros |
| Id. de perfil de destino, como `22002` | La misma lista de perfiles o la respuesta de creación del perfil de destino; confirmar con `GET /externalProfiles/{id}` | Valor de consulta `targetEPId` para un movimiento |
| Id. de usuario de miembro, como `74002` | `GET /externalProfiles/{id}/users` -> cada `data[].id` o creación de miembro -> `data.id` | La ruta de desplazamiento de `{userId}` y la búsqueda de `GET /users/{id}` |
| Id. de usuario de administrador de perfiles, como `74001` | La lista de usuarios del perfil o la respuesta de usuario autorizado `relationships.manager.data.id` | Búsqueda por separado del usuario; identificar el correo electrónico del responsable correcto, no una anulación de la creación |
| Id. de cuenta, como `1001` | Respuesta de usuario autorizado -> `relationships.account.data.id` | Coincidir con un recurso de cuenta incluido; no es un parámetro de entrada para estos siete puntos finales |
| `userUniqueId` existente | `GET /users/{id}` -> `data.attributes.userUniqueId` autorizados | Conciliación de identidades; nunca lo reemplace por `data.id` numérico |
| `userUniqueId` de nuevo alumno | El sistema de identidad responsable del valor único aprobado del nuevo alumno. | Suministrar cuando la cuenta objetivo lo requiera; un nuevo usuario no tiene ningún ID de usuario de ALM existente para buscar |
| Correo electrónico del responsable para obtener un cambio | El miembro activo existente devolvió `attributes.email`; usar un `GET /users/{id}` autorizado si es necesario | Proporcione `managerEmail` solo después de comprobar el estado de pertenencia y perfil |

Almacene los ID exactamente como se devuelven, como cadenas. No derive un ID de usuario de una URL de registro, cree un ID a partir de un correo electrónico, divida los ID de recurso no relacionados o confunda una clave de acceso con un ID de perfil. Estas operaciones no consumen ID de curso, ruta de aprendizaje, certificación, módulo o inscripción en cursos.

## Extremo 1

**GET /externalProfiles**

Enumere los perfiles de registro externos para la cuenta del administrador autenticado. Utilice esta operación para detectar ID de perfil e inspeccionar la configuración de registro antes de realizar un cambio.

| Acceso o comportamiento | Valor |
| --- | --- |
| Contexto del alumno | No admitido |
| Subvención de OAuth para administradores | `admin:read` |
| Velocidad específica del extremo | No se muestra ninguna tasa de administración numérica |
| Cuerpo de la solicitud | Ninguno |
| Correcto | `200`; Matriz de `data` de `externalProfile` recursos |
| Paginación | Desplazamiento; desplazamiento predeterminado `0`, límite `10` |
| Ordenación | Nombre de perfil ascendente; parámetro de consulta `sort` no admitido |
| Incluir | Sin expansión de recursos relacionados |

### Parámetros

| Parámetro | Ubicación | Obligatorio | Entrada predeterminada y aceptada |
| --- | --- | --- | --- |
| `page[offset]` | Consulta | No | `0`; entero no negativo |
| `page[limit]` | Consulta | No | `10`; usar un valor positivo de hasta `100` sin `include` |

No se requiere ningún parámetro de ID de cuenta: el contexto autenticado determina la cuenta. No se admite la entrada de ordenación `ids`, `page[cursor]`, de búsqueda de nombre o controlada por solicitud en esta operación.

### Solicitud sin incluir

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Respuesta abreviada

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "22001",
      "type": "externalProfile",
      "attributes": {
        "name": "Partner Academy",
        "managerEmail": "casey.chen@example.com",
        "seatLimit": 50,
        "enrollmentCount": 0,
        "expiry": "2028-12-31T18:29:59.000Z",
        "enabled": false,
        "paused": false,
        "allowedDomains": ["@example.com"],
        "verifyEmail": true,
        "gamificationEnabled": false
      }
    }
  ]
}
```

Copie `data[].id` para una lectura de perfil, PATCH, lista de miembros o movimiento de origen o destino posterior. Lea `enrollmentCount` como el recuento de usuarios activos, no como el tamaño de una exportación de miembros con todos los estados. Tratar cualquier clave de acceso devuelta y la dirección URL de registro como confidenciales, aunque se omitan en este ejemplo.

### Paginación, errores y advertencias

Siga a `links.next` cuando se devuelva, manteniendo el mismo contexto de solicitud. Una lista de perfiles de cuenta vacía es un resultado válido. No utilice el orden de páginas ni un desplazamiento como punto de comprobación de sincronización.

Las compensaciones negativas, los formatos de número no válidos y los límites excesivos de páginas producen errores de entrada; una página sobre el límite aceptado genera `400` con el título `Page limit exceeded`. Un rol no autorizado produce `401` con el título `Unauthorized Access`. Utilice la sección [Solucionar errores](#troubleshoot-errors) para obtener los pasos de resolución ordenados.

Si no hay perfiles esperados, confirme primero el contexto de la cuenta y el token y, a continuación, solicite al administrador que inspeccione **Usuarios > Externos**. Cambiar a un token de alumno o agregar `include=users` no hará que la lista de perfiles sea una API de alumno o de lista de miembros.

## Extremo 2

**POST /externalProfiles**

Cree un perfil de registro externo y obtenga su ID de perfil y la URL de registro generada. Esto no crea su responsable como usuario ni inscribe a nadie en el contenido de aprendizaje.

| Acceso o comportamiento | Valor |
| --- | --- |
| Contexto del alumno | No admitido |
| Subvención de OAuth para administradores | `admin:write` |
| Velocidad específica del extremo | No se muestra ninguna tasa de administración numérica |
| Cuerpo de la solicitud | Objeto JSON requerido con `data` externo |
| Correcto | `200`; un recurso `externalProfile` |
| Paginación, ordenación, incluir | No procede. sin expansión de recursos relacionados |

### Requisitos previos y valores que se van a reemplazar

1. El administrador de integración proporciona un token de contexto de administrador aprobado con `admin:write`.
2. El administrador comprueba **Usuarios > Externos** en busca de un perfil existente con el nombre deseado y revisa la asignación de puestos solicitada. Los nombres de perfil deben ser distintos dentro de la cuenta.
3. Elija un correo electrónico y una configuración de dominio aprobados para el responsable. El correo electrónico del responsable no tiene que identificar a un alumno ya creado en el momento de la creación del perfil; la creación de este perfil no crea ese alumno.
4. Reemplace el nombre de muestra, el correo electrónico, el dominio, la caducidad, el número de licencias y la configuración opcional por los valores de prueba previstos. El nombre debe caber dentro de los 25 caracteres y la fecha de caducidad debe ser futura dentro del límite admitido.
5. En este ejemplo se crea explícitamente un perfil **disabled** para que se pueda revisar su configuración antes de habilitarlo. Si se omite `enabled`, un nuevo perfil se establece de forma predeterminada en `true`.

### Campos de solicitud

| Campo | Obligatorio | Regla de entrada |
| --- | --- | --- |
| `data.type` | Sí | Literal `externalProfile` |
| `data.attributes.name` | Sí | Cadena no vacía, 25 caracteres como máximo |
| `data.attributes.managerEmail` | Sí | Cadena de correo electrónico válida |
| `data.attributes.expiry` | Sí | Marca de tiempo futura estrictamente antes de `2032-12-31T18:29:59.999Z` |
| `data.attributes.seatLimit` | Sí | Número JSON integral de `1` a `99998` |
| `data.attributes.enabled` | No | booleano; predeterminado `true` |
| `data.attributes.allowedDomains` | No | Conjunto de cadenas de sufijos de dominio aprobadas; ausente/vacío significa que no hay restricción de dominio |
| `data.attributes.verifyEmail` | No | booleano; predeterminado `false` |
| `data.attributes.gamificationEnabled` | No | booleano; predeterminado `false` |
| `data.attributes.loginRequired` | No | Período de eliminación automática en días; véase la advertencia en la sección 6. Omítelo a menos que pretenda eliminarlo automáticamente |
| `data.attributes.imageUrl` | No | Referencia de imagen de perfil aprobada existente, cuando se utilice; no es una carga de imagen |

No envíe `data.id`, `enrollmentCount`, `accessKey` ni `url` como configuración de creación. El perfil comienza sin pausar; aplique una pausa a través del PATCH después de crearlo si es necesario.

### Método y trazado

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### cuerpo de solicitud JSON

```json
{
  "data": {
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "expiry": "2028-12-31T18:29:59.000Z",
      "seatLimit": 50,
      "enabled": false,
      "allowedDomains": ["@example.com"],
      "verifyEmail": true,
      "gamificationEnabled": false
    }
  }
}
```

### Respuesta abreviada

La clave y la URL siguientes son valores de ejemplo deliberadamente inutilizables. Utilice los valores reales devueltos solo en el flujo de trabajo de registro aprobado.

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "expiry": "2028-12-31T18:29:59.000Z",
      "seatLimit": 50,
      "enabled": false,
      "accessKey": "example-access-key-not-valid",
      "url": "https://learningmanager.adobe.com/eplogin?groupid=22001&accesskey=example-access-key-not-valid"
    }
  }
}
```

### Confirme el resultado

1. Registre el `data.id` devuelto; no lo calcule a partir del nombre o la URL de registro.
2. Llama a `GET /externalProfiles/{id}` con ese identificador y un token de `admin:read`. Confirme el nombre, el correo electrónico del responsable, la caducidad, los puestos, el estado habilitado, la lista de dominios, la configuración de verificación y el período de inactividad.
3. En **Administrador > Usuarios > Externo**, inspeccione el nuevo perfil y su configuración. El ejemplo permanece deshabilitado hasta que se produzca un cambio intencionado de estado habilitado.
4. Actívelo a través de la IU de PATCH o administrador compatible solo cuando esté listo para registrarse. Compruebe la URL actual o devuelta antes de compartirla con el público aprobado.

### Errores y advertencias

Los atributos requeridos que faltan producen `400` con el título `Field Missing`; el detalle identifica un campo que falta. Los tipos de atributo no válidos producen `Field Type incorrect`. La validación de nombre/correo electrónico/fecha, los nombres de perfil duplicados y las comprobaciones de asignación de licencias de cuenta pueden rechazar la solicitud. El rango de número entero de asientos es más estrecho que el simple hecho de aceptar cualquier número positivo.

La validación de los cuatro valores suministrados se realiza mediante el nombre, el correo electrónico del responsable, la caducidad y el límite de puestos una vez analizados los campos de solicitud. Fijar todos los valores requeridos; no haga que una aplicación dependa del orden de varios errores de campos que faltan. Consulte la sección [Solucionar errores](#troubleshoot-errors).

La activación de un perfil puede activar notificaciones al administrador de perfiles. Si se interrumpe una respuesta, lea la lista de perfiles y busque el registro deseado antes de crear otro. No reproducir automáticamente la creación de perfiles después de agotarse el tiempo de espera.

## Extremo 3

**GET /externalProfiles/{id}**

Recupere la configuración de un perfil de registro externo. Utilice esta llamada antes del PATCH, antes de compartir una URL de registro y antes de seleccionar un destino de movimiento.

| Acceso o comportamiento | Valor |
| --- | --- |
| Contexto del alumno | No admitido |
| Subvención de OAuth para administradores | `admin:read` |
| Velocidad específica del extremo | No se muestra ninguna tasa de administración numérica |
| Cuerpo de la solicitud | Ninguno |
| Correcto | `200`; un recurso `externalProfile` |
| Paginación, ordenación, incluir | No procede. sin expansión de recursos relacionados |

### Parámetros

| Parámetro | Ubicación | Obligatorio | Entrada y origen |
| --- | --- | --- | --- |
| `id` | Trazado | Sí | Id. de perfil numérico de `GET /externalProfiles` -> `data[].id` o creación de perfil -> `data.id` |

### Solicitud sin incluir

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Respuesta abreviada

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "seatLimit": 50,
      "enrollmentCount": 0,
      "expiry": "2028-12-31T18:29:59.000Z",
      "enabled": false,
      "paused": false,
      "allowedDomains": ["@example.com"],
      "verifyEmail": true,
      "gamificationEnabled": false
    }
  }
}
```

### Cómo utilizar el resultado

Lea `data.attributes`, no `data.relationships.manager` o una clave `model` genérica. El administrador de perfiles se representa mediante el atributo de correo electrónico; la lista de miembros es un extremo independiente.

Conserve la dirección URL de la imagen actual, si existe, y el valor `loginRequired` actual antes del PATCH. Inspect `enabled`, `paused` y `expiry` por separado: un valor activado no cancela una pausa o una fecha de registro caducada.

### Errores y advertencias

Un Id. de perfil no numérico produce `400` con el título `Incorrect field value`. Un identificador numérico que no existe (por ejemplo, en `GET /externalProfiles/{id}`) produce HTTP `404` con el título genérico `An internal error occurred`; no hay ningún título dedicado no encontrado. Un rol no autorizado produce `401` con el título `Unauthorized Access`. Si no se puede recuperar un ID proporcionado, vuelva a descubrir el perfil con la lista de perfiles de la cuenta y haga que el administrador compruebe **Usuarios > Externos**.

Una respuesta vacía de `GET /externalProfiles/{id}/users` no reemplaza esta comprobación de existencia/configuración. Los atributos y vínculos opcionales se pueden omitir en las respuestas abreviadas; no infiera un ID de usuario de administrador de `managerEmail` ni una configuración de imagen de un avatar de usuario no relacionado.

## Extremo 4

**PATCH /externalProfiles/{id}**

Actualice la configuración de registro de un perfil, incluido su estado activado/pausado, puestos, caducidad, dominios permitidos, verificación, configuración de inactividad, referencia de imagen o administrador de perfil elegible.

| Acceso o comportamiento | Valor |
| --- | --- |
| Contexto del alumno | No admitido |
| Subvención de OAuth para administradores | `admin:write` |
| Velocidad específica del extremo | No se muestra ninguna tasa de administración numérica |
| Cuerpo de la solicitud | Objeto JSON requerido con `data.id`, `data.type` y atributos deseados |
| Correcto | `200`; un recurso `externalProfile` |
| Paginación, ordenación, incluir | No procede. sin expansión de recursos relacionados |

**Leer antes del PATCH:** Si se omite `imageUrl`, se puede quitar la imagen existente, incluido su recurso de imagen almacenado. Al omitir `loginRequired` se borra la configuración de inactividad. Copie sus valores actuales en la solicitud cuando deban permanecer. Otros campos tienen reglas de conservación independientes en la sección [Reglas de conservación del PATCH de perfil](#profile-patch-preservation-rules).

### Parámetros y identificadores del cuerpo

| Parámetro o campo | Ubicación | Obligatorio | Entrada y origen |
| --- | --- | --- | --- |
| `id` | Trazado | Sí | Id. de perfil numérico de la lista de perfiles o de la respuesta de creación |
| `data.id` | Cuerpo JSON | Sí | El mismo ID de perfil que la ruta, como una cadena |
| `data.type` | Cuerpo JSON | Sí | Literal `externalProfile` |
| `data.attributes` | Cuerpo JSON | Sí para un cambio de configuración | Configuración prevista, conservando los valores de imagen/inactividad cuando sea necesario |

No hay ningún reemplazo de sólo consulta para este cuerpo JSON. Utilice los atributos permitidos y las reglas específicas de campo de la sección 6, en lugar de copiar toda la respuesta de GET.

### Requisitos previos y valores que se van a reemplazar

1. Obtenga `admin:write` para el cambio y `admin:read` para las comprobaciones antes/después.
2. Lea `GET /externalProfiles/22001`, reemplazando `22001` por el identificador devuelto del perfil de prueba deseado. Mantenga la configuración actual y revise el impacto con el administrador.
3. Este primer cuerpo se dirige al perfil de prueba **sin imagen creado en el extremo 2**, que no tiene período de inactividad. Cambia el nombre y habilita ese perfil. El cuerpo omite `loginRequired`, por lo que la eliminación automática permanece desactivada para este perfil.
4. Para cualquier otro perfil, reemplace el nombre y la configuración deliberadamente. Si tiene una imagen, agregue `imageUrl` con la dirección URL devuelta exacta para conservarla. Si tiene un período de inactividad, agregue `loginRequired` con su valor actual exacto para mantenerlo; Al omitirlo, se aclara el punto.
5. La activación o desactivación de un perfil rellenado existente puede cambiar los estados del alumno. Pida al administrador que revise **Usuarios > Externos > Puestos usados** antes de cambiar `enabled`.

### Método y trazado

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### cuerpo de solicitud JSON

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy East",
      "enabled": true
    }
  }
}
```

### Respuesta abreviada

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy East",
      "managerEmail": "casey.chen@example.com",
      "seatLimit": 50,
      "expiry": "2028-12-31T18:29:59.000Z",
      "enabled": true
    }
  }
}
```

Una respuesta de actualización puede omitir los atributos que no se proporcionaron, incluso cuando la configuración almacenada no cambia. Vuelva a leer el perfil para confirmar toda la configuración, incluidas la imagen, la restricción de dominio, la verificación, el estado de pausa y el número actual de usuarios activos.

### Cambiar el administrador de perfiles

Se admite un cambio de correo electrónico del responsable cuando el perfil está activado y el responsable propuesto es un miembro activo existente del mismo perfil. Un nuevo correo electrónico arbitrario no es suficiente.

1. Use `GET /externalProfiles/22001/users?filter.userStates=ACTIVE` para identificar el administrador propuesto. Si es necesario, obtenga el correo electrónico de un `GET /users/{id}` autorizado mediante un identificador de usuario devuelto.
2. Confirme el perfil deseado y el alumno elegible con el administrador en **Usuarios > Externos > Puestos usados**. Utilice un cambio aprobado por la cuenta que no introduzca un ciclo de creación de informes.
3. El cuerpo siguiente asume de nuevo que el perfil de prueba no tiene imagen ni periodo de inactividad. Reemplace el correo electrónico ficticio por el correo electrónico real de ese miembro activo existente. Si el perfil tiene un período de inactividad, agregue `loginRequired` con su valor actual exacto; Al omitirlo, se aclara el punto.

Método y trazado: `PATCH https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001`. Subvención de OAuth necesaria: `admin:write`; conserve los encabezados JSON que se muestran arriba.

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "managerEmail": "morgan.patel@example.com"
    }
  }
}
```

Después, GET el perfil para confirmar `managerEmail`. Lea a los usuarios afectados a través de las búsquedas autorizadas de la API de usuario para confirmar las relaciones de informes y solicite al administrador que inspeccione los detalles de los miembros.

**Importante:** Un cambio de administrador puede surtir efecto antes de que falle una validación posterior de clave de acceso, nombre, caducidad o licencia. Mantenga los cambios del responsable separados de los cambios no relacionados cuando sea práctico. Después de cualquier actualización del administrador que haya fallado o se haya interrumpido, lea de nuevo el perfil antes de volver a intentarlo.

### Confirme el resultado

1. GET el mismo ID de perfil con `admin:read` y compare todas las configuraciones deseadas con el estado &quot;before&quot;.
2. Confirme que la configuración que desea conservar sigue presente, especialmente `imageUrl` y `loginRequired`.
3. Para los cambios de estado activado, haga que el administrador inspeccione los estados del alumno en el perfil. Para ver un cambio de responsable, inspeccione el correo electrónico del responsable y las relaciones de informes afectadas.
4. Revise la URL de registro actual y las notificaciones según corresponda antes de abrir el registro a la audiencia.

### Errores, orden de validación y advertencias

La ruta debe ser numérica, el ID de cuerpo debe identificar el mismo perfil y cualquier nombre, correo electrónico de responsable, caducidad o valor de puesto proporcionado debe cumplir sus reglas de validación. Un elemento no vacío proporcionado `accessKey` debe ser igual a la clave existente; un valor omitido o vacío lo conserva. Esta operación no puede girar la tecla. `enrollmentCount` se omite como configuración de escritura.

Después de analizar y hacer coincidir el perfil, la validación/cambio del administrador se produce antes de la validación de clave de acceso, nombre, caducidad y límite de puestos. Por esta razón, un error de entrada posterior no debe tratarse como una restauración del cambio de administrador.

Los detalles comunes de `400` incluyen `Incorrect id supplied in the body`, `accessKey can not be updated` y `Given Email does not belong to a valid user for the given external profile`. Un perfil deshabilitado, un abono de responsable no válido o una condición del ciclo de informes pueden rechazar un cambio de responsable. Utilice la sección [Solucionar errores](#troubleshoot-errors) para conocer los pasos y la propiedad específicos de los errores.

Use `paused` para la configuración de registro de pausa y reanudación. La ampliación de una caducidad no reactiva por sí misma a los alumnos suspendidos; revise por separado los resultados habilitados para estados y miembros. El cambio de nombre de un perfil rellenado también afecta a su información de perfil/grupo vinculado, por lo que debe coordinar el cambio con el administrador.

## Extremo 5

**GET /externalProfiles/{id}/users**

Enumere los usuarios asociados a un perfil de registro externo. Utilice los ID de usuario devueltos para lecturas de detalles de usuarios autorizados o para pasar a otro perfil. Este punto final muestra los usuarios de la plataforma, no las inscripciones a sus cursos.

| Acceso o comportamiento | Valor |
| --- | --- |
| Contexto del alumno | No admitido, incluido un alumno externo que solicita su propio perfil |
| Subvención de OAuth para administradores | `admin:read` |
| Velocidad específica del extremo | No se muestra ninguna tasa de administración numérica |
| Cuerpo de la solicitud | Ninguno |
| Correcto | `200`; Matriz de `data` de `user` recursos |
| Paginación | Desplazamiento; desplazamiento predeterminado `0`, límite `10` |
| Ordenación | No se admite el parámetro de consulta `sort`; no dependen del orden estable de los miembros |
| Incluir | Sin expansión de recursos relacionados |

### Parámetros

| Parámetro | Ubicación | Obligatorio | Valor predeterminado y entrada |
| --- | --- | --- | --- |
| `id` | Trazado | Sí | ID de perfil de la lista de perfiles o de la respuesta de creación |
| `page[offset]` | Consulta | No | `0`; entero no negativo |
| `page[limit]` | Consulta | No | `10`; usar un valor positivo de hasta `100` sin `include` |
| `filter.userStates` | Consulta | No | Separado por comas `ACTIVE`, `DELETED`, `SUSPENDED`; los tres se seleccionan cuando se omiten |

Utilice los valores exactos del estado en mayúsculas. No suponga que el valor predeterminado es solo usuarios activos. No se admite ningún filtro o entrada de cursor de `ids`.

### Limpiar solicitud sin incluir o filtro de estado

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Esta llamada puede devolver usuarios activos, eliminados y suspendidos.

### Solicitud de solo activo

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE&page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
```

### Usuarios activos y suspendidos

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE,SUSPENDED&page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
```

### Respuesta abreviada

La vinculación de administrador en este ejemplo supone que el usuario del administrador de perfiles correspondiente ya existe.

```json
{
  "data": [
    {
      "id": "74002",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "email": "jordan.lee@example.com",
        "userType": "External",
        "state": "ACTIVE"
      },
      "relationships": {
        "account": {
          "data": {"id": "1001", "type": "account"}
        },
        "manager": {
          "data": {"id": "74001", "type": "user"}
        }
      }
    }
  ]
}
```

Lea cada `data[].id` como un ID de usuario de ALM. `relationships.manager.data` es sólo vinculación, no el registro completo del administrador. Para recuperar información relacionada, utilice una búsqueda de API de usuario autorizada como se muestra en la sección [Recursos relacionados e incluya tutorial](#related-resources-and-include-walkthrough); al agregar `include=manager` a este extremo de miembro de perfil no se expande.

### Paginación, errores y advertencias

Conservar `filter.userStates` y el tamaño de página durante una digitalización. Siga los vínculos de continuación cuando los haya y evite que las páginas se repitan. Las exclusiones de usuario depurado pueden acortar una página y los cambios de pertenencia simultáneos pueden alterar los resultados. Concilie las comprobaciones de pertenencia importantes con nuevas lecturas de perfil/usuario en lugar de tratar una digitalización de desplazamiento como una instantánea inmutable.

Puede aparecer un ID de perfil numérico sin abono coincidente:

```json
{
  "data": []
}
```

Esto no prueba que el ID de perfil sea válido. Confirme el perfil por separado con `GET /externalProfiles/{id}`.

Los valores de estado incorrectos producen `400` con el título `Field Type incorrect`. Los desplazamientos negativos, los números mal formados y los límites excesivos de páginas también son errores de entrada. Un id. de perfil no numérico produce `Incorrect field value`; un rol no autorizado produce `401` con el título `Unauthorized Access`. Consulte la sección [Solucionar errores](#troubleshoot-errors).

Si un alumno se ausenta inesperadamente, compruebe los estados seleccionados, todas las páginas relevantes y el perfil deseado. El administrador debe inspeccionar **Usuarios > Externos > Puestos usados**. No trate el perfil de solo activo `enrollmentCount` como el tamaño esperado de una lista con todos los estados.

## Extremo 6

**POST /externalProfiles/{id}/users**

Cree un nuevo alumno externo en un perfil de registro externo existente. Este no es un punto final para adjuntar un usuario existente mediante ID o convertir un usuario interno. Un alumno externo existente se puede mover a través del terminal 7 cuando sea elegible.

| Acceso o comportamiento | Valor |
| --- | --- |
| Contexto del alumno | No admitido |
| Subvención de OAuth para administradores | `admin:write` |
| Velocidad específica del extremo | No se muestra ninguna tasa de administración numérica |
| Cuerpo de la solicitud | Objeto JSON requerido con `data` externo y tipo `user` |
| Correcto | `200`; un recurso `user` con su identificador |
| Paginación, ordenación, incluir | No procede. sin expansión de recursos relacionados |

### Requisitos previos y valores que se van a reemplazar

1. Obtenga `admin:write` para la creación y `admin:read` para las lecturas de confirmación.
2. Obtenga el ID de perfil de `GET /externalProfiles` o la creación de perfil y, a continuación, GET ese perfil. Debe estar activado, no pausado, no caducado y tener capacidad para un nuevo alumno activo.
3. El administrador comprueba **Usuarios > Externos**, **Puestos usados**, dominios permitidos y configuración de verificación. Confirme que la cuenta esté disponible para la creación de usuarios.
4. Utilice una nueva dirección de correo electrónico aprobada que aún no esté registrada en la cuenta. Compruebe los registros internos, externos y de usuario eliminado existentes antes de tratar un conflicto de correo electrónico como un nuevo problema de registro.
5. Confirme el identificador único de la cuenta. Use el cuerpo mínimo solo cuando la cuenta no requiera `userUniqueId`; de lo contrario, utilice la variante de identificador único que aparece a continuación.
6. Reemplace `22001`, el nombre de ejemplo, el correo electrónico y cualquier identificador único proporcionado con valores de prueba aprobados. El nombre se recorta y no puede estar vacío ni contener espacios.

El perfil determina el flujo de trabajo del responsable. La creación de un perfil con un correo electrónico de responsable no crea el registro de usuario de ese responsable. En el caso de una relación de administrador rellenada, asegúrese primero de que el usuario del administrador previsto exista en ese perfil.

### Parámetros y campos de cuerpo

| Parámetro o campo | Ubicación | Obligatorio | Regla de entrada |
| --- | --- | --- | --- |
| `id` | Trazado | Sí | Id. de perfil numérico existente de lecturas o creación de perfiles |
| `data.type` | Cuerpo JSON | Sí | Literal `user` |
| `data.attributes.name` | Cuerpo JSON | Sí | Nombre del alumno no vacío |
| `data.attributes.email` | Cuerpo JSON | Sí | Dirección de correo electrónico válida, no utilizada y aprobada |
| `data.attributes.userType` | Cuerpo JSON | No | Si se proporciona, `EXTERNAL` exacto; el valor predeterminado es `EXTERNAL` cuando se omite |
| `data.attributes.state` | Cuerpo JSON | No | Si se proporciona, `ACTIVE` exacto; el valor predeterminado es `ACTIVE` cuando se omite |
| `data.attributes.userUniqueId` | Cuerpo JSON | Condicional | Obligatorio cuando la cuenta lo requiera; utilizar un valor de identidad único aprobado |

No envíe `data.id`, `attributes.manager` ni una invalidación de la relación del administrador. No copie campos de rol, progreso, puntos u otros campos de respuesta en la solicitud como un conjunto modificable supuesto. En estos ejemplos se utilizan intencionadamente las entradas de registro documentadas.

### Método y trazado

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Cuerpo mínimo de JSON

Utilice este formulario cuando la cuenta no requiera un identificador único de usuario independiente.

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "EXTERNAL",
      "state": "ACTIVE"
    }
  }
}
```

### Cuerpo de JSON cuando se requiere un identificador único de usuario

El método y la ruta de acceso siguen siendo `POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users`, con `admin:write` y los mismos encabezados JSON. Reemplace el identificador ficticio por el valor único propiedad del sistema de identidad del alumno. Este es un cuerpo alternativo para la misma creación, no una segunda solicitud para enviar después del cuerpo mínimo.

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "EXTERNAL",
      "state": "ACTIVE",
      "userUniqueId": "11111111-2222-4333-8444-555555555555"
    }
  }
}
```

Si la característica de identificador único de la cuenta está desactivada, se omite un `userUniqueId` proporcionado como entrada de creación. No dependa de enviarla para habilitar esa función de cuenta. Cuando la función está activada, se debe corregir un valor que falta, que está en blanco o que está duplicado para que la creación se realice correctamente.

### Respuesta abreviada

En este ejemplo se supone que el usuario del administrador `74001` ya existe en el perfil. Lea los ID devueltos reales; no reutilice estos ID ficticios.

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "External",
      "state": "ACTIVE"
    },
    "relationships": {
      "account": {
        "data": {"id": "1001", "type": "account"}
      },
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  }
}
```

La solicitud usa `EXTERNAL` mayúsculas; un valor de presentación devuelto puede ser `External`. Utilice el valor de solicitud necesario en lugar de copiar el valor de visualización de nuevo en un cuerpo de creación.

### Confirme el resultado

1. Almacene el `data.id` devuelto como el nuevo ID de usuario de ALM. No lo reemplace por `userUniqueId`.
2. Lea la lista de miembros del perfil, seleccionando `filter.userStates=ACTIVE` al comprobar el nuevo abono activo, y localice el ID devuelto.
3. Use un `GET /users/{id}` autorizado para el identificador devuelto para inspeccionar la identidad, el estado y la vinculación de administrador. Si se ha proporcionado un identificador único requerido por la cuenta, confirme el valor devuelto.
4. El administrador comprueba **Usuarios > Externos > Puestos usados**. Revise el flujo de trabajo de verificación/notificación configurado; la creación no prueba la verificación por correo electrónico, el inicio de sesión o una interacción de registro completada por el alumno.

### Orden de validación y errores

Se comprueba si la solicitud tiene los campos obligatorios, el ID de usuario o la entrada del responsable prohibidos, la población o el estado permitidos, el nombre que no esté en blanco y el correo electrónico válido. A continuación, las comprobaciones de registro cubren la existencia del perfil, la disponibilidad de la cuenta, el estado habilitado, el estado de pausa, la capacidad, la caducidad, la validez/unicidad del correo electrónico, la unicidad del identificador único, los dominios permitidos y el identificador único requerido de la cuenta.

Algunos ejemplos de información de error devuelta son `UserID should not be populated while creating the object.`, `UserType should be EXTERNAL only.`, `UserState should be ACTIVE only.`, `UUID is missing` y `User with this email-id is already registered`. El mismo texto de `email-id provided is invalid` puede identificar un dominio no permitido, así como un problema de formato de correo electrónico. Utilice las comprobaciones ordenadas en la sección [Solucionar errores](#troubleshoot-errors).

La creación incluye actualizaciones de seguimiento de los usuarios. Un error durante esas actualizaciones puede dejar creado al alumno. Después de un error o tiempo de espera, inspeccione la lista de miembros y el usuario coincidente antes de volver a intentarlo. No cree una segunda identidad ni cambie el correo electrónico de una persona existente simplemente para suprimir una respuesta de correo electrónico duplicado.

## Extremo 7

**POST /externalProfiles/{id}/users/{userId}**

Mueva un alumno externo existente de un perfil de registro externo de origen a otro perfil en la cuenta deseada. No se trata de una solicitud para crear un usuario, transferir una identidad entre cuentas de ALM ni mover registros de inscripción en cursos.

| Acceso o comportamiento | Valor |
| --- | --- |
| Contexto del alumno | No admitido |
| Subvención de OAuth para administradores | `admin:write` |
| Velocidad específica del extremo | No se muestra ninguna tasa de administración numérica |
| Cuerpo de la solicitud | **Ningún cuerpo** |
| Correcto | `201 Created`; sin cuerpo de respuesta |
| Paginación, ordenación, incluir | No procede. sin expansión de recursos relacionados |

### Requisitos previos y valores que se van a reemplazar

1. Obtener los identificadores de perfil de origen y destino de `GET /externalProfiles`. Confirme cada uno hasta `GET /externalProfiles/{id}` en la cuenta deseada.
2. Obtenga el ID de usuario del alumno de la lista de miembros del perfil de origen, no de un ID adivinado, un correo electrónico o un valor de perfil/cargo de usuario.
3. Confirme que el alumno pertenece al perfil de origen y no es su administrador de perfiles. Los ID de perfil de origen y destino deben ser diferentes.
4. El administrador revisa la asignación de licencias y los usuarios activos o suspendidos del perfil de destino en **Usuarios > Externos > Puestos usados**. Los usuarios de destino activos y suspendidos cuentan para la capacidad comprobada por un movimiento.
5. Revise el estado de destino activado y los cambios esperados en el administrador/perfil. Si se pasa a un perfil deshabilitado, el alumno que se ha movido se establece en `SUSPENDED`; un destino habilitado establece el alumno en `ACTIVE`.
6. Reemplace el origen `22001`, el usuario `74002` y el destino `22002` por identificadores devueltos. Utiliza un alumno por solicitud.

### Parámetros

| Parámetro | Ubicación | Obligatorio | Entrada y origen |
| --- | --- | --- | --- |
| `id` | Trazado | Sí | Id. de perfil de origen de la lista de perfiles o la respuesta de creación |
| `userId` | Trazado | Sí | ID de usuario numérico de ALM de la lista de miembros de ese perfil de origen o la respuesta de creación del usuario |
| `targetEPId` | Consulta | Sí | Id. de perfil de destino diferente de la respuesta de la lista de perfiles o de la creación de destino |

### Solicitar: ningún cuerpo

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users/74002?targetEPId=22002
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

No envíe un cuerpo JSON, una matriz `userIds` o un atributo `targetEPId` de reemplazo. El destino pertenece a la cadena de consulta.

### Respuesta correcta

```http
HTTP/1.1 201 Created
```

No hay ningún recurso de respuesta para analizar. Un cliente debe gestionar este éxito vacío sin un error de análisis JSON.

### Confirme el resultado

1. Lea las listas de miembros de origen y destino utilizando los estados de usuario previstos y todas las páginas pertinentes. Confirme que el ID de usuario devuelto ya no sea miembro del origen y esté presente en el destino.
2. Use un `GET /users/74002` autorizado, reemplazando el ID ficticio, para inspeccionar el estado del alumno y la vinculación del responsable.
3. Pida al administrador que confirme el desplazamiento por **Usuarios > Externos > Puestos usados** para el perfil de destino.
4. Revisar las notificaciones y cualquier cambio de informe/perfil/grupo. El atributo `profile` del usuario no es un identificador de pertenencia y puede conservar un valor de cargo editado independientemente; no utilice esa cadena sola como prueba del movimiento.

### Errores y advertencias

Falta `targetEPId` y produce `400` con el título `Missing Parameter`. Los valores de origen/destino iguales producen `400` con el título `Incorrect field value` y el detalle `External profile ids can't be same.`. Los valores de origen/destino no numéricos producen un error de entrada; Los identificadores de usuario mal formados pueden generar la respuesta genérica de error de entrada.

Un usuario fuera del perfil de origen, un perfil que falta, el administrador del perfil de origen o una capacidad de destino insuficiente pueden rechazar el movimiento. Consulte la sección [Solución de errores](#troubleshoot-errors) para obtener información sobre comprobaciones y propietarios correspondientes.

Mover no es una actualización inofensiva de la etiqueta del directorio: el estado del alumno, las relaciones de informes, los valores predeterminados de perfil/grupo y las notificaciones pueden cambiar. Si la respuesta se interrumpe, compruebe tanto los abonos como el usuario antes de volver a enviar el movimiento.

## Recursos relacionados e incluir tutorial

### Incluir soporte por operación y rol

Las siete operaciones del perfil de inscripción no expanden `include`. Un perfil externo no tiene relaciones que expandir. Una respuesta de miembro con vinculación de usuario no agrega compatibilidad de inclusión al extremo de miembro ni a su operación de creación.

| Operación | Contexto del alumno | Compatibilidad con inclusión de administrador | Manera compatible de obtener información relacionada |
| --- | --- | --- | --- |
| `GET /externalProfiles` | No admitido | Sin expansión | Leer atributos de perfil; usar el extremo de miembro independiente para los usuarios |
| `POST /externalProfiles` | No admitido | Sin expansión | Lea el ID de perfil devuelto |
| `GET /externalProfiles/{id}` | No admitido | Sin expansión | Leer la configuración del perfil y utilizar lecturas de API de usuario/miembro independientes |
| `PATCH /externalProfiles/{id}` | No admitido | Sin expansión | GET por separado del perfil actualizado y los usuarios afectados |
| `GET /externalProfiles/{id}/users` | No admitido | Sin expansión | Usar cada ID de usuario devuelto en una solicitud de detalles de usuario autorizada |
| `POST /externalProfiles/{id}/users` | No admitido | Sin expansión | El usuario devolvió `data.id` en una solicitud de detalles de usuario autorizada |
| `POST /externalProfiles/{id}/users/{userId}` | No admitido | Sin expansión; éxito vacío | Lea ambos abonos y el usuario que se ha movido por separado |

No anexe `include=users`, `include=manager` ni una ruta de acceso de perfil anidada a estas operaciones como una forma de recuperar una respuesta compuesta. La presencia genérica de un modelo en la referencia de API no cambia la compatibilidad con puntos finales.

### Claves JSON exactas

| Información | Clave para inspeccionar |
| --- | --- |
| Perfil principal en una respuesta de detalle/creación/actualización | `data`, con `data.type = externalProfile` |
| Perfiles en una lista | Cada objeto de `data[]` |
| Configuración de perfil | `data.attributes` o `data[index].attributes` |
| Correo electrónico del administrador de perfiles | `data.attributes.managerEmail`; no es una relación de identificador de usuario |
| Usuarios en una lista de miembros de perfil | Cada objeto de `data[]`, con `type = user` |
| Alumno recién creado | `data`, con `data.type = user` |
| Identificador de Learner Manager | `data.relationships.manager.data`, o la ruta de acceso equivalente en cada elemento de lista |
| Identificador de cuentas de alumno | `data.relationships.account.data`, o la ruta de acceso equivalente en cada elemento de lista |
| Los recursos ampliados de una API de usuario compatible incluyen | Nivel superior `included[]`, coincidente tanto con `type` como con `id` |

Un objeto de vinculación como `{"type":"user","id":"74001"}` no es un registro de administrador completo. Una vinculación que falta no tiene permiso para inventarla, y una matriz `included` ausente es normal en estos extremos de familia.

### Comenzar con la llamada de miembro de perfil

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE&page[limit]=10
Authorization: Bearer <admin-read-token>
```

Lea el `id` de cada miembro. Cuando está presente, un vínculo de administrador está en `data[index].relationships.manager.data`, no en `attributes.manager` y no en un campo `model` genérico.

Los siguientes ejemplos de expansión utilizan la **API de usuario independiente**, no un extremo de perfil de inscripción. Utilizan un contexto `admin:read` autorizado. Los detalles de usuario también tienen una operación de lectura de alumno permitida por separado, pero sus reglas de visibilidad no hacen que los puntos finales de miembros de perfil sean accesibles para el alumno.

### Leer al usuario sin incluir

Utilice el ID de usuario devuelto por la creación o el listado de miembros:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {"name": "Jordan Lee"},
    "relationships": {
      "account": {
        "data": {"id": "1001", "type": "account"}
      },
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  }
}
```

Esta respuesta limpia proporciona una vinculación, no todos los atributos del administrador. Utilice el mismo contexto de usuario/cuenta para el siguiente paso.

### Añadir una relación de API de usuario admitida

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {"name": "Jordan Lee"},
    "relationships": {
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  },
  "included": [
    {
      "id": "74001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "email": "casey.chen@example.com"
      }
    }
  ]
}
```

1. Lea `data.relationships.manager.data.type` y `.id`.
2. Buscar el objeto en `included[]` con **tanto** como `type = user`. `id = 74001`La posición de la matriz no es la relación.
3. Lea el `attributes.name` del objeto coincidente y permita `attributes.email`. No busque atributos de administrador dentro del objeto de vinculación.
4. Si el objeto relacionado completo no está disponible, controle la vinculación como no resuelta. No fabrique su nombre, correo electrónico ni abono a cuenta.

### Añadir otra relación o una ruta de API de usuario anidada

Para solicitar también la cuenta del usuario a través de ese punto final auxiliar:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager,account
Authorization: Bearer <admin-read-token>
```

Resuelva el vínculo de la cuenta por separado: hacer coincidir `relationships.account.data.type = account` y su identificador devuelto, como `1001`, con un objeto `included[]` de tipo `account` con ese identificador. No coincida solo por ID. o espere el objeto de cuenta dentro del objeto de administrador.

Si el propio administrador devuelto tiene una relación de administrador autorizada, la ruta de la API de usuario se puede ampliar:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager,manager.manager
Authorization: Bearer <admin-read-token>
```

El segundo id. de administrador procede del propio `relationships.manager.data` del primer administrador; no se calcula a partir de `74001`. Todos los recursos expandidos permanecen en la matriz plana de nivel superior `included[]`. Detener cuando no se devuelve ningún administrador principal; una ruta de inclusión válida no crea una relación de subordinación ni anula los permisos.

Usar nombres de relación en rutas: coma significa otra ruta solicitada; punto significa seguir la siguiente relación. `data.relationships.manager`, `manager.attributes.name` y `included.manager` son expresiones de navegación JSON, no rutas de acceso incluidas.

### Tipos de recursos fijos y datos que faltan

Estas raíces de perfil/miembro no tienen una relación polimórfica `model`. `externalProfile` es el tipo de perfil; un miembro es `user`; la vinculación del administrador de un usuario es `user`; su vinculación de cuenta es `account`. No copie `include=model`, `modelType` ni una cadena de inclusión de objeto de aprendizaje de otra familia de API.

La ausencia, el valor nulo, la vinculación vacía, un recurso relacionado no resuelto y un objeto principal inexistente son casos diferentes. Los permisos de la API de usuario de apoyo y la visibilidad de los campos siguen siendo válidos. Solicitar datos relacionados no es autorización para exponer públicamente datos personales ni prueba de verificación por correo electrónico, inicio de sesión del alumno, finalización del curso ni logro obtenido.

## Solucionar errores

### Leer conjuntamente el estado HTTP y la información de error

Una respuesta de validación de entrada puede usar `status`, `title` y `source.info` de nivel superior, por ejemplo:

```json
{
  "status": "BAD_REQUEST",
  "title": "Incorrect field value",
  "source": {
    "info": "seatLimit must be greater than 0"
  }
}
```

El estado HTTP de este ejemplo es `400`. Un valor JSON `status` no puede sustituir la comprobación del estado HTTP. No todos los errores tienen un detalle rellenado, `code` o `errorId`; no requieren un sobre `meta.error` fijo ni usan nombres de error de estilo interno como códigos de respuesta universales. Mantenga los tokens, los datos personales, los vínculos de registro y los detalles de diagnóstico fuera de los registros compartidos.

En las tablas se distinguen los errores de entrada local, los errores de registro y otros errores de perfil o movimiento. Un rechazo de regla de negocio puede usar `500` o `412`, no solo `400`. No reproducir automáticamente una escritura porque el estado parece un error del servidor.

Para cualquier escritura fallida, primero establezca si el cambio previsto ya se ha producido. Esto es especialmente importante para la creación de usuarios, los cambios en el administrador de perfiles y los movimientos.

### Errores de solicitud y autorización

| HTTP y título | Detalle o condición | Se aplica a | Solución de problemas y propietario ordenados |
| --- | --- | --- | --- |
| `401` / `Unauthorized Access` | El autor de la llamada no tiene el contexto de administrador necesario | Las siete operaciones | &#x200B;1. Desarrollador: confirmar región de cuenta y contexto de token. 2. Administrador de integración: inspeccione **Aplicaciones** y la concesión de OAuth de administrador requerida; obtenga el token correcto. 3. No intente solucionar esto mediante una función de autor o cambiando **Seleccionar función** solo. |
| `400` / `Missing Parameter` | El parámetro de consulta necesario `targetEPId` no está disponible | Mover | &#x200B;1. Desarrollador: coloque `targetEPId` en la cadena de consulta mediante un identificador de destino de la lista de perfiles. 2. Elimine el intento de sustitución del cuerpo de JSON. 3. Ningún cambio en la IU de administrador/autor corrige un parámetro de consulta que falta. |
| `400` / `Data object missing` | El objeto `data` externo está ausente | JSON-body escribe | &#x200B;1. Desarrollador: utilice el contenedor `data` completo del extremo. 2. Mantenga los atributos correctos `data.type` y necesarios. 3. No se necesita ningún cambio de IU de administrador o autor para este error de formato. |
| `400` / `Field Missing` | Los detalles identifican un campo obligatorio que falta, como `name`, `email`, `expiry`, `seatLimit` o el PATCH `id` | JSON-body escribe | &#x200B;1. Desarrollador: utilice la tabla de campos obligatorios para esta operación específica. 2. Añada todos los campos obligatorios con el tipo de JSON correcto. 3. Ningún cambio en la IU de administrador o autor sustituye un campo de solicitud que falta. |
| `400` / `Field Type incorrect` | Un atributo tiene un tipo JSON incorrecto | JSON-body escribe | &#x200B;1. Desarrollador: utilice números para campos enteros y verdadero/falso para valores booleanos. 2. Utilice matrices/objetos sólo cuando la tabla de campos los especifique. 3. Ningún cambio en la IU de administrador o autor corrige un número citado o un tipo de campo con formato incorrecto. |
| `400` / `Field Type incorrect` | El detalle identifica `filter.userStates` y sus valores permitidos | Lista de miembros | &#x200B;1. Desarrollador: envíe solo `ACTIVE`, `DELETED` o `SUSPENDED` en mayúsculas, separados por comas según sea necesario. 2. Omita el filtro para solicitar los tres estados. 3. Administrador: use **Usuarios > Externos > Puestos usados** solo para confirmar el estado de alumno deseado, no para cambiar la sintaxis de la consulta. |
| `400` / `Bad request. Check url, params and headers` | Entrada de paginación negativa | Las dos listas | &#x200B;1. Desarrollador: establezca `page[offset]` en cero o en un entero positivo y use un tamaño de página de exploración positivo. 2. Mantenga los mismos filtros y el mismo tamaño de página mientras realiza la digitalización. 3. La configuración de IU sin administrador/autor anula la validación de entrada de paginación. |
| `400` / `Page limit exceeded` | Detalle es el límite aplicable, `100` sin `include` o `10` con `include` no vacío | Las dos listas | &#x200B;1. Desarrollador: comenzar con `page[limit]=10`. 2. Quite `include`, que no expande estos puntos finales. 3. Use como máximo `100` para una solicitud de lista no incluida; no se requiere ninguna modificación de la IU de administrador/autor. |
| `400` / `Incorrect field value` | Un ID de perfil/origen/destino proporcionado no supera la comprobación de ID numérico | Detalles del perfil/llamadas de PATCH/miembro y mover | &#x200B;1. Desarrollador: reemplace el valor con el perfil devuelto exacto `data.id`. 2. Administrador: confirme el perfil deseado en **Usuarios > Externos** si se seleccionó un ID incorrectamente. 3. No lo derive de un nombre, clave de acceso o ID de usuario. |
| `400` / `Invalid format supplied for attributes/body, please check your input payload` | No se puede leer el cuerpo de JSON | JSON-body escribe | &#x200B;1. Desarrollador: compruebe la sintaxis JSON válida, la estructura de objetos y el tipo de contenido requerido. 2. Utilice un ejemplo de cuerpo completo en lugar de concatenar alternativas. 3. Ningún cambio en la IU de administrador o autor corrige JSON no válido. |
| `400` / `Unsupported Media Types` | Error en la negociación de tipo de contenido de solicitud/respuesta | Solicitudes con encabezados incompatibles | &#x200B;1. Desarrollador: utilice el encabezado Aceptar de la sección 4. 2. Para las escrituras de cuerpo de JSON, utilice también el tipo de contenido mostrado. 3. No cambie la configuración de la cuenta o del autor para corregir encabezados. |
| `400` / `Method Not Supported` | No se admite el método para la ruta solicitada | Combinación de método y trazado incorrecta | &#x200B;1. Desarrollador: utilice una de las siete combinaciones exactas de método y trazado. 2. No inferir un DELETE público o un perfil de usuario detalle GET. 3. Administrador: utilice la tarea de interfaz de usuario admitida cuando dicha tarea esté fuera de esta familia de API. |
| `400` / `Generic Error. Check your input.` | Conversión de número no válida, forma de cuerpo incorrecta u otro error de solicitud genérica | Solicitudes con entrada incorrecta | &#x200B;1. Desarrollador: reduzca la solicitud a la forma ruta/consulta/cuerpo documentada y sustituya los ID por los valores devueltos. 2. Valide los tipos de número y `data.type`; lea el destino antes de volver a intentar una escritura. 3. No hay ningún conmutador de IU de administrador/autor general que repare la entrada mal formada. |

En el caso de un token que falta o que ha caducado, el administrador de integración debe utilizar el flujo de trabajo de aplicación/token compatible. No suponga que cada error de autenticación tiene el mismo cuerpo JSON que el ejemplo de comprobación de funciones anterior.

### Validación del valor de perfil

Estas filas cubren la creación de perfiles y los valores comprobados durante el PATCH de perfiles. En el PATCH, las cadenas omitidas o vacías de `name`, `managerEmail` y `expiry` conservan el valor actual; las filas de cadena vacía siguientes describen la creación, no una forma de borrar los campos de PATCH. Se mantiene el texto exacto del mensaje devuelto, incluida la ortografía del mensaje de asiento numérico.

| HTTP y título | Detalle o condición exactos | Solución de problemas y propietario ordenados |
| --- | --- | --- |
| `400` / `Bad request. Check url, params and headers` | `profile name can not be left empty` | &#x200B;1. Desarrollador: proporcione un nombre recortado significativo. 2. Administrador: confirme el nombre de perfil deseado en **Usuarios > Externos**. |
| `400` / `Bad request. Check url, params and headers` | `Maximum number of characters allowed in the profile name is 25` | &#x200B;1. Desarrollador: acorte el nombre proporcionado a un máximo de 25 caracteres. 2. Administrador: Apruebe el nombre y busque un duplicado en **Usuarios > Externos** antes de volver a enviarlo. |
| `400` / `Bad request. Check url, params and headers` | `manager email id can not be left empty` | &#x200B;1. Desarrollador: proporcione el correo electrónico no vacío deseado. 2. Administrador: compruebe el correo electrónico del administrador de perfiles en **Usuarios > Externos**; para obtener un cambio, seleccione un miembro activo existente que cumpla los requisitos. |
| `400` / `Bad request. Check url, params and headers` | `Email id provided is not correct` | &#x200B;1. Desarrollador: corrija la sintaxis del correo electrónico y elimine los espacios en blanco no deseados. 2. Administrador: confirme el correo electrónico del responsable previsto en la configuración del perfil; un autor no puede invalidar la sintaxis del correo electrónico. |
| `400` / `Incorrect field value` | `Only ISO-8601 date format is allowed e.g. (2032-12-31T18:29:59.999Z)` | &#x200B;1. Desarrollador: enviar una fecha real en el formulario de marca de tiempo mostrado, como `2028-12-31T18:29:59.000Z`. 2. Administrador: apruebe el vencimiento previsto en la configuración del perfil externo. |
| `400` / `Bad request. Check url, params and headers` | `Selected Date must be greater than the present date.` | &#x200B;1. Desarrollador: sustituir la caducidad suministrada por un valor futuro. 2. Administrador: revise la ventana de registro del perfil en **Usuarios > Externos**. |
| `400` / `Bad request. Check url, params and headers` | `Selected Date can not be greater than 2032-12-31T18:29:59.999Z` | &#x200B;1. Desarrollador: elegir un valor estrictamente anterior a esa marca de tiempo; también se rechaza la igualdad. 2. Administrador: apruebe una caducidad en la ventana compatible en la configuración del perfil. |
| `400` / `Incorrect field value` | `seatLimit must be a valid numeber` | &#x200B;1. Desarrollador: utilizar un número JSON integral dentro del intervalo permitido; los valores negativos también no superan esta comprobación. 2. Administrador: confirme la asignación prevista en **Usuarios > Externos**. |
| `400` / `Incorrect field value` | `seatLimit must be greater than 0` | &#x200B;1. Desarrollador: reemplace cero por un valor aprobado de `1` a `99998`. 2. Administrador: revise los puestos del perfil y **Puestos usados**. |
| `400` / `Incorrect field value` | `seatLimit must be less than 99999` | &#x200B;1. Desarrollador: usar como máximo `99998`. 2. Administrador: revise la asignación y cualquier restricción de capacidad en el nivel de cuenta antes de aprobar el cambio. |
| `400` / `Bad request. Check url, params and headers` | `id can not be left empty` | &#x200B;1. Desarrollador: utilice el identificador de perfil exacto no en blanco devuelto por list/create. 2. Administrador: confirme el registro deseado en **Usuarios > Externos**; no sustituya un nombre de perfil. |
| `400` / `Creation failed. Check inputs.` | La creación del perfil no devolvió el recurso creado esperado | &#x200B;1. Desarrollador: vuelva a leer la lista de perfiles de la cuenta para el nombre deseado antes de volver a reproducir. 2. Administrador: inspeccione **Usuarios > Externos** y la configuración de creación. 3. Escale un fallo repetido con la información de estado/solicitud censurada. |

Un valor JSON numérico mal formado se puede rechazar como `Field Type incorrect` antes de las comprobaciones numéricas específicas del asiento. Un valor de creación necesario que falta se puede rechazar como `Field Missing` antes de que se compruebe el valor. No dependa de un solo mensaje por cada entrada no válida.

### Errores de creación de usuarios externos

Los mensajes de registro siguientes se aplican a `POST /externalProfiles/{id}/users`. No aplique su asignación de estado/mensaje de forma indiscriminada al PATCH de perfil o a los movimientos.

| HTTP y título | Detalle o condición exactos | Solución de problemas y propietario ordenados |
| --- | --- | --- |
| `400` / `Field Unexpected` | `UserID should not be populated while creating the object.` | &#x200B;1. Desarrollador: quitar `data.id`; esta llamada crea un nuevo usuario. 2. Para un usuario externo existente, obtenga su ID de la lista de miembros de origen y utilice el flujo de trabajo de movimiento cuando corresponda. 3. Administrador: confirme la pertenencia de origen en **Usuarios > Externos > Puestos usados**. |
| `400` / `Field Unexpected` | `Manager details should not be populated while creating the object.` | &#x200B;1. Desarrollador: quite `attributes.manager` y no envíe una anulación de relación de administrador. 2. Administrador: inspeccionar el correo electrónico y el abono del responsable del perfil externo; utilice el flujo de trabajo de cambio de administrador de perfiles adecuado si es necesario. |
| `400` / `Incorrect field value` | `UserType should be EXTERNAL only.` | &#x200B;1. Desarrollador: use el valor exacto de `EXTERNAL` o omita el campo para usar su valor predeterminado. 2. Administrador: Confirme que se trata de una tarea de registro externa en **Usuarios > Externos**, no de creación de usuario interno. |
| `400` / `Incorrect field value` | `UserState should be ACTIVE only.` | &#x200B;1. Desarrollador: use `ACTIVE` u omita el estado. 2. Administrador: utilizar los controles del ciclo de vida del usuario admitidos para otros estados; este campo de creación no es una omisión de administración de estado. |
| `400` / `Incorrect field value` | `User name cannot be set to empty or only spaces.` | &#x200B;1. Desarrollador: proporcione el nombre del alumno aprobado que no esté en blanco. 2. Ningún cambio de permisos de la IU de administrador o autor corrige un valor de solicitud vacío. |
| `400` / `Incorrect field value` | `Email of the user is invalid.` | &#x200B;1. Desarrollador: corrija la sintaxis del correo electrónico y los espacios en blanco no deseados. 2. Administrador: confirmar la identidad prevista; una configuración de autor no puede invalidar la validación de correo electrónico. |
| `400` / `Incorrect field value` | `User uuid cannot be set to empty or only spaces.` | &#x200B;1. Desarrollador y propietario de la identidad: utilice el valor único que no esté en blanco. 2. Administrador: confirme el requisito de identidad de cuenta y el alumno/perfil deseado antes de volver a intentarlo. |
| `400` / `Bad request. Check url, params and headers` | `UUID is missing` | &#x200B;1. Desarrollador: utilice la variante body de identificador único y el valor aprobado del sistema identity. 2. Administrador: confirme el requisito de identificador único de la cuenta de destino y el perfil externo previsto. 3. No invente un ID de usuario numérico de ALM ni deshabilite los requisitos de identidad para reutilizar un cuerpo de muestra. |
| `400` / `Bad request. Check url, params and headers` | `User with this email-id is already registered` | &#x200B;1. Desarrollador: buscar la identidad existente en los resultados de usuario/miembro autorizados correspondientes. 2. Administrador: inspeccione **Usuarios > Externos**, **Usuarios > Internos** y **Usuarios > Limpieza de usuarios** según corresponda. 3. Utilizar el proceso aprobado de usuario existente, traslado o restauración; no cambie automáticamente el nombre del correo electrónico de una persona real. |
| `400` / `Bad request. Check url, params and headers` | `User is already registered` | &#x200B;1. Desarrollador y propietario de la identidad: compruebe si el identificador único proporcionado ya pertenece a un usuario. 2. Administrador: examine la cuenta y el alumno previstos en lugar de crear una segunda identidad. 3. Concilie una creación interrumpida anteriormente antes de volver a intentarlo. |
| `400` / `Bad request. Check url, params and headers` | `email-id provided is invalid` | &#x200B;1. Desarrollador: compruebe el formato del correo electrónico. 2. Administrador: Inspeccione **Usuarios > Externos > configuración de perfil > Configuración avanzada** y la lista de dominios permitidos. 3. Utilizar un dominio aprobado o corregir intencionalmente la restricción de perfil; el texto puede representar una sintaxis incorrecta o un dominio no permitido. |
| `400` / `Bad request. Check url, params and headers` | `External profile id is invalid` | &#x200B;1. Desarrollador: redescubra el perfil con `GET /externalProfiles` y GET el identificador devuelto. 2. Administrador: confirme ese perfil en **Usuarios > Externos** en la cuenta deseada. |
| `400` / `Bad request. Check url, params and headers` | `Given external profile is disabled` | &#x200B;1. Desarrollador: leer `enabled` antes de volver a enviar. 2. Administrador: Inspeccione el estado del perfil en **Usuarios > Externos** y habilite esta opción solo cuando se apruebe. 3. No sustituya `state=ACTIVE` en el cuerpo del usuario para invalidar un perfil deshabilitado. |
| `400` / `Bad request. Check url, params and headers` | `Given external profile is paused` | &#x200B;1. Desarrollador: lea el estado de pausa del perfil. 2. Administrador: Inspeccione **Usuarios > Externos > Acciones > Reanudar** y reanude el registro solo si lo desea. 3. Mantenga el estado activado y el estado de pausa como comprobaciones independientes. |
| `400` / `Bad request. Check url, params and headers` | `External profile is expired` | &#x200B;1. Desarrollador: GET el perfil e inspeccione la caducidad y el estado actual. 2. Administrador: Apruebe cualquier extensión en **Usuarios > Externos**. 3. Revisar los resultados inhabilitados/suspendidos por separado; ampliar la fecha por sí solo no reactiva a los usuarios. |
| `400` / `Bad request. Check url, params and headers` | `Seat limit for the given external profile is exceeded` | &#x200B;1. Desarrollador: compare el recuento activo con el límite de puestos del perfil. 2. Administrador: Inspeccione **Usuarios > Externos > Puestos usados** y apruebe la capacidad para un perfil de destino diferente. 3. No vuelva a intentar la creación repetidamente para competir por un puesto. |
| `400` / `Bad request. Check url, params and headers` | `Account is locked` | &#x200B;1. Desarrollador: confirme la cuenta deseada y deje de repetir la creación de usuarios. 2. Administrador: confirme la disponibilidad de la cuenta y coordine con el soporte de Adobe cuando el acceso a la cuenta necesite asistencia. 3. La cuenta no se desbloquea con la opción de autor ni con el campo JSON. |

La verificación por correo electrónico es un flujo de trabajo independiente, no un error que se debe omitir al volver a enviar la creación de usuarios. Cuando se requiera verificación, el administrador debe inspeccionar la configuración configurada y el alumno debe seguir la notificación de verificación aprobada.

### Errores de PATCH de perfil y movimiento

| HTTP y título | Detalle o condición | Se aplica a | Solución de problemas y propietario ordenados |
| --- | --- | --- | --- |
| `400` / `Bad request. Check url, params and headers` | `Incorrect id supplied in the body` | PATCH | &#x200B;1. Desarrollador: hacer que `data.id` sea igual al Id. de perfil de ruta de acceso, usando el resultado de GET actual. 2. Administrador: confirme el perfil deseado en **Usuarios > Externos** antes de una nueva escritura. |
| `400` / `Bad request. Check url, params and headers` | `accessKey can not be updated` | PATCH | &#x200B;1. Desarrollador: elimine la clave de acceso del cambio o conserve la clave actual exacta si se incluye. 2. Administrador: inspeccionar la URL de registro existente; esta operación no proporciona rotación de clave. |
| `400` / `Bad request. Check url, params and headers` | `Given Email does not belong to a valid user for the given external profile` | Cambio de responsable | &#x200B;1. Desarrollador: obtenga miembros activos del mismo perfil y use el correo electrónico del miembro deseado. 2. Administrador: confirme el estado del perfil y el abono mediante **Usuarios > Externos > Puestos usados**. 3. No utilice un nuevo correo electrónico arbitrario como cambio de responsable. |
| `400` / `Bad request. Check url, params and headers` | Un detalle notificado puede leer `User with email id morgan.patel@example.com has a cyclic dependency and hence managerEmail can not be updated`; el correo electrónico es ilustrativo | Cambio de responsable | &#x200B;1. Desarrollador: vuelva a leer el perfil para establecer el administrador actual después de la solicitud errónea. 2. Administrador: inspeccionar al gestor propuesto y las relaciones jerárquicas; seleccione una disposición válida sin un ciclo. 3. Conserve la configuración de imagen/inactividad en la solicitud corregida. |
| `400` / `An internal error occurred` | Cambio de responsable rechazado durante el procesamiento del responsable relacionado | Cambio de responsable | &#x200B;1. Desarrollador: Vuelva a GET el perfil antes de volver a intentarlo. 2. Administrador: confirmará que está habilitado y que el gestor propuesto es un miembro activo; inspeccione las relaciones de informes en los detalles del alumno. 3. Escale un error repetido con la información de operación censurada. |
| `400` / `Bad request. Check url, params and headers` | `Updation failed` | PATCH | &#x200B;1. Desarrollador: lea la configuración de perfil actual y compárela con el cambio deseado. 2. Administrador: Inspeccione el mismo perfil y los miembros afectados en **Usuarios > Externos**. 3. No asuma que el trabajo relacionado con el responsable se haya revertido. |
| `400` / `Incorrect field value` | `External profile ids can't be same.` | Mover | &#x200B;1. Desarrollador: utilice distintos ID de origen y destino de la lista de perfiles. 2. Administrador: confirme el perfil de destino deseado en **Usuarios > Externos**. |
| `400` / `Bad request. Check url, params and headers` | El usuario no pertenece al perfil de origen proporcionado | Mover | &#x200B;1. Desarrollador: inspeccionar las listas de miembros de origen y destino actuales mediante el identificador de usuario devuelto. 2. Administrador: confirme el perfil actual del alumno mediante **Usuarios > Externos > Puestos usados**. 3. Si se ha completado un movimiento anterior, no vuelva a reproducirlo en el origen antiguo. |
| `412` / `An internal error occurred` | El alumno seleccionado es el administrador del perfil de origen | Mover | &#x200B;1. Desarrollador: detenga el movimiento e identifique al responsable actual a partir de los datos del perfil/miembro. 2. Administrador: utilice primero un flujo de trabajo de reasignación de responsable aprobado si es necesario un movimiento posterior. 3. Vuelva a comprobar la pertenencia y la capacidad antes de realizar cualquier movimiento por separado. |
| `500` / `An internal error occurred` | Duplicar el nombre del perfil al crearlo o actualizarlo | Creación/PATCH de perfil | &#x200B;1. Desarrollador: vuelva a leer la lista de perfiles para conciliar cualquier intento anterior. 2. Administrador: Inspeccione nombres en **Usuarios > Externos** y seleccione un nombre distinto aprobado. 3. No reproduzca repetidamente la misma escritura que un reintento de error transitorio. |
| `500` / `An internal error occurred` | La creación de perfiles supera la comprobación de asignación de puestos de la cuenta | Creación de perfiles | &#x200B;1. Desarrollador: conservar la asignación prevista y detener los reintentos automáticos. 2. Administrador: revisar las asignaciones de perfiles existentes y la capacidad de la cuenta. 3. Ajuste solo con aprobación o busque soporte para la cuenta; no adivine un límite máximo de cuenta admitido más alto. |
| `500` / `An internal error occurred` | La actualización de estado habilitado del perfil se bloquea mientras hay otra actualización de perfil en curso | PATCH | &#x200B;1. Desarrollador: GET el perfil actual y concilia el estado solicitado. 2. Administrador: Inspeccione el perfil y la actividad en curso en **Usuarios > Externos**. 3. Vuelva a intentarlo solo después de resolver el cambio en curso y confirmar el estado deseado. |
| `500` / `An internal error occurred` | El perfil de destino no tiene capacidad suficiente para el traslado | Mover | &#x200B;1. Desarrollador: GET el destino y cuente sus usuarios activos más suspendidos a través de la lista de miembros. 2. Administrador: inspeccionar **asientos usados** de destino y la asignación de asientos. 3. Apruebe la capacidad o un destino diferente y vuelva a comprobar el abono de origen antes de volver a realizar el envío. |
| `500` / `An internal error occurred` | No se puede encontrar el perfil de destino durante el movimiento | Mover | &#x200B;1. Desarrollador: redescubra y GET ambos ID de perfil en la cuenta deseada. 2. Administrador: confirme el destino en **Usuarios > Externos**. 3. No sustituya el ID de perfil de otra cuenta ni vuelva a intentar a ciegas el antiguo destino. |

Un título genérico no identifica una causa única. Las filas anteriores proporcionan condiciones para comprobar la operación aplicable, no una forma de diagnosticar cada `500` únicamente a partir de su título. Conserve el estado HTTP real y la información de solicitud aprobada al ponerse en contacto con el servicio de asistencia. Un autor no puede invalidar la pertenencia a perfiles, las restricciones del administrador, la capacidad de la cuenta ni el acceso a OAuth.

### Comprobar el resultado después de un error

| Operación fallida o interrumpida | Recuperación ordenada |
| --- | --- |
| Creación de perfiles | &#x200B;1. Desarrollador: lea la lista de perfiles del registro deseado. 2. Administrador: confirme nombre/configuración en **Usuarios > Externos**. 3. Vuelva a crear solo después de determinar que el perfil deseado no se ha creado ya. |
| PATCH de perfil | &#x200B;1. Desarrollador: GET el perfil y compare los ajustes deseados y conservados. 2. Administrador: inspeccionar efectos de administrador y de estado de alumno. 3. Ejecute solo el cambio aprobado pendiente, conservando los valores de imagen/inactividad. |
| Creación de usuarios | &#x200B;1. Desarrollador: inspeccionar miembros del perfil y cualquier usuario existente coincidente. 2. Administrador: compruebe los registros de usuario externo/interno/eliminado según corresponda. 3. Continúe con el proceso de usuario existente aprobado en lugar de crear automáticamente otra identidad. |
| Movimiento de usuario | &#x200B;1. Desarrollador: lea los abonos y el usuario. 2. Administrador: confirme el perfil y el estado del alumno actuales. 3. Vuelva a intentarlo solo cuando el usuario permanezca en el origen y se sigan cumpliendo todas las condiciones de movimiento. |

## Notas importantes de uso

- **Un perfil no es un alumno.** Al crear uno, se prepara la configuración de registro y una dirección URL; no crea su responsable como usuario ni asigna contenido de aprendizaje.
- **Habilitado y pausado son independientes.** De forma predeterminada, un nuevo perfil se habilita cuando se omite `enabled`, pero se inicia sin pausar. Pause a través del PATCH después de crearlo cuando sea necesario.
- **El vencimiento puede afectar a los usuarios existentes.** El procesamiento de perfiles caducados puede deshabilitar perfiles y suspender a sus usuarios. No utilice la caducidad como promesa de impacto solo de registro.
- La extensión **Expiry no se reactiva.** El estado de Inspect habilitado y los estados de usuario afectados después de ampliar una fecha.
- **PATCH no conserva todos los campos omitidos.** Conserve `imageUrl` y `loginRequired` cuando deban permanecer.
- **Los cambios del administrador pueden preceder a un error posterior.** Volver a leer después de un PATCH fallido; un rechazo de validación posterior no establece una restauración.
- **Los recuentos tienen propósitos diferentes.** `enrollmentCount` es usuarios activos; la membresía por defecto incluye tres estados; mover cuentas de capacidad a usuarios activos y suspendidos.
- **Una lista de miembros vacía no es una comprobación de existencia.** Confirme el perfil a través de su punto final de detalle.
- **Usar identificadores devueltos.** La cadena de perfil/cargo de un usuario, UUID, clave de registro e ID de usuario numérico de ALM no son intercambiables.
- **No se proporciona ninguna expansión de inclusión aquí.** La información de usuario relacionada pertenece a lecturas de API de usuario autorizadas por separado.
- **Los permisos de lectura y escritura son concesiones separadas.** Pida al administrador de integración que proporcione los permisos de lectura necesarios para la confirmación, no solo la autorización de escritura utilizada para enviar un cambio.
- **El éxito no prueba la actividad del alumno.** La creación de usuarios no establece un correo electrónico verificado, un inicio de sesión correcto, la inscripción de cursos, el progreso del aprendizaje o la finalización.

## Crear flujos de trabajo comunes

### Preparar un nuevo perfil de registro de socio

1. El administrador aprueba la audiencia, el correo electrónico del responsable, la asignación de licencias, la ventana de registro, los dominios permitidos y la configuración de verificación.
2. La integración enumera los perfiles existentes y comprueba el nombre deseado.
3. Cree el perfil con el Extremo 2. Use `enabled=false` explícito cuando el flujo de trabajo aprobado llame a una fase de instalación deshabilitada.
4. Almacene `data.id` y GET el nuevo perfil. Confirmar valores predeterminados/valores reales; no dependen de un valor de pausa de solo creación.
5. Mantener la configuración actual de imagen/inactividad en el PATCH aprobado que habilite o actualice el perfil de otra forma.
6. El administrador confirma la configuración de **Usuarios > Externos** y solo comparte la dirección URL de registro devuelta con la audiencia prevista.

### Crear el administrador de perfiles y otros alumnos externos

1. Lea el perfil activado, sin pausar y sin caducar y su capacidad.
2. Si el correo electrónico del responsable aún no tiene ningún usuario en ese perfil, complete el flujo de trabajo de registro/creación de usuarios aprobado para esa identidad. La creación de un perfil por sí sola no creó el responsable.
3. Para cada nuevo alumno, obtenga los valores de identidad aprobados y el identificador único requerido por la cuenta.
4. Envíe una solicitud de creación de miembros con el tipo `user`, sin identificador de usuario y sin invalidación del administrador.
5. Almacene el ALM devuelto `data.id`, confirme el abono y el estado del usuario, e inspeccione la vinculación del administrador a través de lecturas autorizadas de la API de usuario.
6. Siga el flujo de trabajo de verificación y notificación configurado. No vuelva a enviar la creación para solucionar una interacción de verificación incompleta.

### Mover a un alumno a otro perfil de socio

1. Descubra los ID de origen y destino de la lista de perfiles de la cuenta. GET ambos perfiles.
2. Descubra el ID del alumno en la lista de miembros de origen. Confirme que el alumno no es su responsable.
3. Revisar la pertenencia activa y suspendida de destino en función de la capacidad de destino, junto con el efecto de estado habilitado esperado.
4. Envíe el POST de movimiento de solo consulta con `targetEPId`, sin cuerpo.
5. Acepte la respuesta vacía de `201` y compruebe tanto los abonos como los detalles del estado o informe actual del usuario.
6. Después de una respuesta interrumpida, realice las lecturas antes de cualquier reintento. El administrador confirma el perfil final mediante **Puestos usados**.

### Pausar el registro sin cambiar el estado habilitado en todo el perfil

1. GET el perfil y conservar su URL de imagen y el período de inactividad.
2. El administrador aprueba una pausa o reanudación en el flujo de trabajo de registro externo.
3. PATCH el valor `paused` deseado junto con la configuración conservada. Mantener `enabled` sin cambios a menos que se pretenda un cambio de estado independiente.
4. GET el perfil para confirmar la configuración de `paused`, `enabled`, imagen e inactividad.

Pausar el registro es diferente de deshabilitar un perfil rellenado, que puede suspender a los alumnos.

### Renovar un perfil caducado o que vaya a caducar

1. GET el perfil e inspeccione miembros que hayan caducado, estado activado, imagen, configuración de inactividad y miembros activos/suspendidos.
2. El administrador aprueba una caducidad futura estrictamente dentro del límite permitido.
3. PATCH la fecha de aprobación conservando la configuración que debe permanecer.
4. Vuelva a GET el perfil. Revisar el estado habilitado y los estados del alumno por separado; la extensión de fecha en sí no reactiva a los usuarios suspendidos.
5. Realice cualquier cambio de estado habilitado aprobado por separado de forma deliberada y, a continuación, inspeccione los resultados y las notificaciones de los miembros.

### Cambiar el administrador de perfiles

1. Confirme que el perfil está habilitado y descubra miembros activos a través de su lista de miembros.
2. Obtenga el correo electrónico del responsable propuesto del registro de usuario devuelto correspondiente.
3. El administrador revisa las relaciones entre los miembros y los informes.
4. Envía un PATCH de correo electrónico centrado en el responsable con la configuración de imagen/inactividad conservada.
5. GET el perfil y los usuarios afectados para confirmar el cambio. Realice las mismas lecturas después de un error, ya que el trabajo del administrador puede completarse antes de que se produzca otro error de validación.

### Reconciliar pertenencia a perfil externo

1. Inicie un nuevo análisis de la lista de perfiles para la cuenta deseada. No reanude un desplazamiento guardado como un punto de control duradero.
2. Para cada ID de perfil, analice los miembros con una selección de estado explícita que coincida con el propósito del informe.
3. Mantenga cada ID de perfil separado del ID de usuario de cada abonado. Haga coincidir los registros por tipo de recurso e Id., no por orden de matriz.
4. Mantenga los recuentos de solo activo separados de los cálculos de pertenencia a todos los estados y capacidad de movimiento.
5. Vuelva a comprobar los registros cambiados o excepcionales con lecturas nuevas y la vista del administrador **Puestos usados**. No interprete una página corta o vacía como prueba universal de eliminación.

## Prepararse para el inicio

Utilice esta lista de comprobación con el administrador y el administrador de integración antes de activar las escrituras de producción.

- [ ] La región asignada se usa para solicitudes de autorización, pruebas de referencia y API.
- [ Los permisos de OAuth de lectura y escritura del contexto de administrador de ] coinciden con las operaciones previstas.
- [ ] tokens de alumno no se utilizan para estos siete puntos finales administrativos.
- [ ] Cada ID de perfil o usuario proviene de una respuesta admitida para la cuenta deseada.
- [ ] Se han reemplazado los correos electrónicos de muestra, los identificadores únicos, los identificadores, las fechas y la configuración por valores aprobados.
- [ La creación del perfil ] tiene una configuración explícita habilitada/de verificación/dominio adecuada para el flujo de trabajo.
- [ ] Los nombres de perfil se ajustan al límite de 25 caracteres y evitan nombres duplicados.
- [ ] Los límites de puestos son enteros de `1` a `99998`, con las comprobaciones de capacidad adecuadas.
- [ El vencimiento de ] está fechado para el futuro y estrictamente antes del límite superior admitido.
- [ El PATCH ] conserva la configuración de imagen e inactividad cuando debe permanecer.
- [ Los cambios del administrador de ] usan un miembro de perfil activo existente elegible y tienen relaciones de informes aprobadas.
- [ ] La creación de usuarios usa los valores de identidad requeridos por la cuenta, sin el ID de usuario de ALM proporcionado ni la anulación del administrador.
- [ ] Mueve la pertenencia al origen de revisión, las restricciones del administrador, la capacidad de destino activa/suspendida y los efectos del estado del alumno.
- [ Los clientes ] controlan tanto las respuestas de recursos `200` como la respuesta vacía `201` del movimiento.
- [ La paginación de ] conserva el contexto y tiene salvaguardas de página repetida/terminación.
- [ ] Escrituras erróneas se reconcilian con lecturas antes de reintentos.
- [ ] Los tokens de administrador, los datos de administrador o miembro, las claves de acceso, las direcciones URL de registro y los detalles de diagnóstico están protegidos.
- [ ] Un flujo de trabajo de cuenta de prueba ha realizado la configuración deseada y los pasos de confirmación antes del uso de producción.

## Preguntas más frecuentes

**¿Puede un alumno externo llamar a estas API para su propio perfil?**
No. Las siete operaciones requieren la concesión de OAuth del contexto de administrador adecuado. La lista de modelos de alumno no concede acceso al extremo.

**¿Al crear un perfil se crea un alumno o se inscribe a alguien en un curso?**
No. Crea la configuración de registro y una dirección URL generada. Cree o registre alumnos por separado. La inscripción de contenido de aprendizaje es un flujo de trabajo de API diferente.

**¿Se debe proporcionar userType para la creación de usuarios externos?**
Si se omite en este extremo, el valor predeterminado es `EXTERNAL`. Si se proporciona, use el `EXTERNAL` exacto. La guía lo muestra explícitamente para aclarar la población deseada. `ACTIVE` es el único estado de creación proporcionado compatible.

**¿Puedo crear un usuario con un ID de usuario o correo electrónico existente?**
No proporcione un ID de usuario de ALM a esta operación de creación. Una identidad única o de correo electrónico existente debe conciliarse con el flujo de trabajo de usuario existente aprobado. Para un usuario externo elegible de otro perfil, utilice la operación de mover en lugar de crear una identidad duplicada.

**¿Se puede cambiar managerEmail?**
Sí, para un perfil habilitado y un miembro activo existente elegible de ese mismo perfil, sujeto a relaciones de informes válidas. Vuelva a leerlo después de un error porque los cambios relacionados con el administrador pueden preceder a un error de validación posterior.

**¿Por qué un PATCH pequeño ha eliminado un requisito de imagen o inactividad?**
Estos ajustes no se conservan automáticamente cuando se omiten. Lea primero el perfil y proporcione los valores `imageUrl` y `loginRequired` actuales cuando deban permanecer.

**¿La ampliación de la caducidad reactiva a los alumnos?**
No por sí mismo. Revise el estado activado y los estados del alumno por separado, y realice cualquier cambio aprobado relacionado con la reactivación de forma deliberada.

**¿Por qué enrollmentCount difiere de la lista de miembros o mueve la capacidad?**
El recuento de perfiles es de usuarios activos. La lista de miembros se establece de forma predeterminada en usuarios activos, eliminados y suspendidos. La comprobación de la capacidad de destino de un movimiento cuenta los usuarios activos más los suspendidos.

**¿Puedo usar include=users o include=manager en un extremo de perfil?**
En estas siete operaciones no se prevé ninguna ampliación de los recursos conexos. Enumere los miembros por separado y, a continuación, utilice una solicitud de detalles de usuario autorizada para la expansión admitida del administrador o la cuenta.

**¿Puedo usar un userUniqueId como userId en la ruta de desplazamiento?**
No. Utilice la cadena numérica ALM `data.id` devuelta para ese usuario. El valor de identidad único definido por la cuenta es un campo diferente.

**¿Es una respuesta de movimiento 201 vacía un problema de análisis?**
No. Es la forma de éxito esperada para esta operación de movimiento. No lo analice como JSON; confirme el resultado mediante lecturas de miembros de origen/destino y una búsqueda de usuario.

**¿Se puede rotar una clave de acceso de registro a través del PATCH?**
No. Se rechazó un `accessKey` proporcionado diferente. Utilizar la dirección URL de registro generada actualmente y el flujo de trabajo de registro administrativo compatible; no trate una clave de entrada como un nuevo valor generado.

**¿Prueba una lista de miembros vacía que el perfil es válido y está vacío?**
No. Un ID de perfil numérico sin pertenencia coincidente puede producir una lista vacía. Confirme la existencia y la configuración a través del extremo de detalle del perfil.

## Recursos adicionales

- [Adobe Learning Manager Developer Manual](https://experienceleague.adobe.com/es/docs/learning-manager/using/integration/developer-manual)
- [Añadir y gestionar usuarios, incluidos perfiles de registro externos](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/user-management/add-users-user-groups)
- [Resolver conflictos de registro de usuarios externos](https://experienceleague.adobe.com/es/docs/learning-manager/using/knowledge-base/register-issue-external-user)
- [Elija su referencia regional de la API Swagger y pruebe una operación](#test-in-the-swagger-api-reference)

Utilice la configuración de usuario externo del administrador para las tareas de perfil y abono, y la configuración de la aplicación del administrador de integración para concesiones y tokens de OAuth. Utilice la referencia de API de usuario independiente para operaciones de administración de usuarios adicionales; no suponga que estos puntos finales de perfil heredan sus parámetros o permisos.
