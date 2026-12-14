---
title: 'API de Adobe Learning Manager Managed Office: Guía del desarrollador'
description: Configura un campo de tienda, descubre oficinas administradas y mantén asignaciones de gerente a oficina.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: managed office
document_version: v3
endpoint_count: 6
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '9040'
ht-degree: 1%
---

# API de Adobe Learning Manager Managed Office

**URL de solicitud regional:** Los ejemplos de solicitud de esta guía utilizan la región de EE. UU. Confirme la región de su cuenta y utilice las direcciones URL de solicitud regional correspondientes. Los ejemplos se probaron en una cuenta regional de los Estados Unidos y no se probaron por separado en las demás regiones.

**Respuestas y límites aplicables a cada operación de esta guía**

- **Formato de error.** Una respuesta de error de API contiene el estado HTTP, un `title` en inglés y un mensaje `source.info` con los detalles. Se devuelve un campo `code` solo para errores del tipo &quot;el objeto no existe&quot;. Coincidir en el estado y `title`.
- **Errores inesperados.** Un error inesperado del lado del servidor devuelve HTTP 400 con el título `Generic Error. Check your input.`
- **Token de acceso rechazado.** El servicio de autorización rechaza una solicitud con un token de acceso no válido, caducado o de ámbito insuficiente con HTTP 401 y el título `Execution Error` antes de que llegue a la API.
- **Demasiadas solicitudes.** Las tasas de solicitud que se muestran en la referencia de API son etiquetas informativas. Adobe Learning Manager configura la tasa de cumplimiento y puede variar según la cuenta, la aplicación o el usuario. Las operaciones que no tienen una tasa propia pueden compartir un presupuesto de solicitud para cada usuario y método HTTP. Una solicitud que supere el límite se rechaza con HTTP 429 y el cuerpo `{"message":"429 Too many requests"}`, que no sigue el formato de error anterior. La respuesta incluye `Retry-After` (el número de segundos de espera), `x-rate-limit` (la velocidad configurada) y `x-burst` (la ráfaga configurada). Espere `Retry-After` y vuelva a intentarlo más despacio y con una concurrencia menor.

Conecta la gestión de la oficina y la tienda con tus flujos de trabajo de Adobe Learning Manager. Utilice las API de Office administradas para configurar el campo de almacén de la cuenta, enumerar las oficinas y sus usuarios, y agregar o quitar las asignaciones de administración de oficina de un usuario.

Esta guía abarca seis operaciones, sus permisos de administrador, formatos de solicitud, respuestas, paginación y solución de problemas. Estas operaciones no están disponibles en el contexto del alumno. Las lecturas compatibles de la API de usuario se identifican por separado, donde le ayudan a descubrir los ID o a confirmar un cambio.

**Antes de comenzar:** Registre la aplicación con las concesiones OAuth necesarias. Utilice una cuenta de prueba para los cambios de configuración y asignación. Una asignación de oficina puede cambiar la función de responsable del usuario de destino; confirme las oficinas y funciones resultantes después de cada cambio.

[Abra la referencia de API de la región de su cuenta](#authentication-and-regions).

## Índice

1. [Ámbito y recursos](#scope-and-resources)
2. [Referencia rápida y permisos](#quick-reference-and-permissions)
3. [Configuración de administrador e integración](#administrator-and-integration-setup)
4. [Autenticación y regiones](#authentication-and-regions)
5. [Convenciones de solicitud y paginación](#request-and-pagination-conventions)
6. [Campos de recursos y identificadores](#resource-fields-and-identifiers)
7. [Incluir información relacionada](#include-and-related-information)
8. [Extremo 1: GET /managedOffices](#endpoint-1)
9. [Extremo 2: POST /managedOffices/configuration](#endpoint-2)
10. [Extremo 3: GET /managedOffices/{id}/users](#endpoint-3)
11. [Extremo 4: GET /users/{id}/managedOffices](#endpoint-4)
12. [Extremo 5: POST /users/{id}/managedOffices](#endpoint-5)
13. [Extremo 6: DELETE /users/{id}/managedOffices](#endpoint-6)
14. [Solucionar errores](#troubleshoot-errors)
15. [Crear flujos de trabajo comunes](#build-common-workflows)
16. [Preguntas frecuentes](#frequently-asked-questions)
17. [Recursos adicionales](#additional-resources)

## Ámbito y recursos

La etiqueta `managed office` agrupa operaciones para oficinas o tiendas administradas por usuarios de cuentas. No es una API de inscripción, contenido ni administración de usuarios general.

| Término | Significado | Distinción importante |
| --- | --- | --- |
| Oficina administrada | Una oficina o tienda asociada con el campo de tienda configurado de la cuenta | Su tipo de recurso público es `managedOffice`. Conserve su ID devuelto completo. |
| Campo de tienda | El campo activo seleccionado para la administración de la oficina o tienda | El nombre del campo es una cadena, no un Id. de oficina. La configuración del campo no crea cada oficina designada. |
| Usuario de Office | Un usuario asociado a una oficina | Enumerar a estos usuarios no asigna un administrador ni mueve usuarios entre oficinas. |
| Administrador de Office | Un usuario interno asignado para administrar una oficina | La asignación es diferente de la relación de administrador directo en el perfil de un usuario. |
| Director directo | El usuario identificado por `relationships.manager.data` en una respuesta de la API de usuario | Esta relación no enumera todos los administradores de oficina. |
| Subvención de OAuth | Un permiso de aplicación como `admin:read` o `admin:write` | Las concesiones no son roles de cuenta. Al seleccionar una función en la referencia no se conceden permisos a un token. |

### Límites de operaciones públicas

Esta familia admite la detección de oficinas, la detección de usuarios de oficina, la configuración de campos de tienda y los cambios de asignación de administrador individual a oficina. No publica el cambio de nombre de una oficina, la creación o eliminación de una oficina individual, un GET de detalle de una sola oficina, una operación de PATCH o una operación de asignación masiva.

El DELETE de asignaciones elimina la relación entre un usuario y una oficina. No elimina al usuario, ni elimina la oficina, ni elimina miembros de la oficina, ni borra la configuración de los campos de almacenamiento.

## Referencia rápida y permisos

Todas las rutas de acceso son relativas a su host regional seguido de `/primeapi/v2`. Los nombres de ruta y consulta distinguen mayúsculas de minúsculas. Elija la función efectiva del token y las concesiones de OAuth para la operación específica; El acceso de administrador no es un superconjunto general de acceso de alumno en la familia de API de ALM.

| # | Método y trazado | Propósito | Contexto del alumno | Contexto de administrador | Respuesta correcta |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /managedOffices` | Mostrar las oficinas administradas de la cuenta | No admitido | `admin:read` | 200; Matriz de `data` de oficinas administradas |
| 2 | `POST /managedOffices/configuration` | Configurar el campo de almacén de la cuenta | No admitido | `admin:write` | 204; sin cuerpo de respuesta |
| 3 | `GET /managedOffices/{id}/users` | Lista de usuarios asociados a una oficina | No admitido | `admin:read` | 200; Matriz de `data` usuarios |
| 4 | `GET /users/{id}/managedOffices` | Enumerar las asignaciones de administración de oficina de un usuario | No admitido | `admin:read` | 200; Matriz de `data` de oficinas administradas |
| 5 | `POST /users/{id}/managedOffices` | Asignar una oficina existente a un usuario | No admitido | `admin:write` | 201; sin cuerpo de respuesta |
| 6 | `DELETE /users/{id}/managedOffices` | Quitar una asignación de administración de oficina | No admitido | `admin:write` | 204; sin cuerpo de respuesta |

Un token de alumno no puede utilizar estas rutas sustituyendo el ID del propio alumno. Mantener la función de responsable no proporciona por sí mismo la concesión de API administrativa necesaria.

**Tasas:** La referencia de API no muestra una tasa de administración numérica específica de la operación para ninguna de estas seis operaciones. No interprete esto como acceso ilimitado. Compruebe los encabezados de respuesta relacionados con la velocidad, respete `Retry-After` cuando se suministre y utilice reintentos limitados para los errores de limitación o transitorios adecuados. Consulte [Errores de limitación de velocidad y transitorios](#rate-limiting-and-transient-failures).

## Configuración de administrador e integración

### Asignar propiedad clara

| Propietario | Configuración o comprobación | Impacto de API |
| --- | --- | --- |
| Administrador de integración | Registre la aplicación OAuth en **Aplicaciones** y conceda los permisos administrativos de lectura/escritura necesarios | La aplicación solo puede llamar a operaciones autorizadas para su token y cuenta. |
| Administrador | Compruebe **Usuarios > Campos activos**, el nombre del campo de almacén y su configuración de valor único o multivalor | La configuración debe utilizar un campo y un modo de valor compatibles. |
| Administrador | Comprobar los valores de los campos de almacenamiento y los usuarios asociados a esos valores | Las oficinas deben existir antes de que pueda recuperar sus ID y asignar responsables. |
| Administrador | Compruebe el destino en **Usuarios > Internos**, incluidas la cuenta, el estado y las funciones | La asignación requiere un usuario interno no eliminado en la misma cuenta. |
| Administrador y propietario de la integración | Acordar qué interfaz de usuario, importación de CSV o conector posee valores de almacén y datos de usuario | Una importación posterior puede afectar a los datos que lee la aplicación. Coordinar los cambios con ese propietario. |
| Autor | Sin configuración de Managed Office ni anulación de permisos | Los permisos de creación de contenido no autorizan estas operaciones. |

Para ver los pasos documentados de la interfaz de usuario, consulte [Campos activos](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/user-management/active-fields) y [Agregar usuarios en Adobe Learning Manager](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/user-management/add-users-user-groups).

### Planificar el campo de la tienda antes de habilitar la administración

1. Pida al administrador que confirme el nombre de campo activo deseado y si un usuario debe contener uno o varios valores de almacén.
2. En **Usuarios > Campos activos**, inspeccione el campo existente y su configuración **Agrupable** y **Multivalor**. Use **Ver valores** para inspeccionar o mantener los valores aprobados a través del flujo de trabajo de la interfaz de usuario compatible.
3. Compruebe si la cuenta ya utiliza un campo de almacén diferente. La operación de configuración habilita un campo seleccionado; no reemplaza un campo configurado existente con un nombre diferente.
4. Si el campo ya existe, utilice el mismo modo de un solo valor o de varios valores. No utilice esta operación como conversión de tipo de campo.
5. Coordinar los valores y la pertenencia de Office con el administrador y el propietario de la importación o el conector. Una vez establecidos los valores, descubra las oficinas reales con `GET /managedOffices`.

La configuración utiliza un campo activo de usuario interno. Esto no hace que los usuarios externos puedan optar a la asignación de Office Manager. Utilice un usuario de prueba interno activo para las pruebas iniciales, al tiempo que mantiene la regla de elegibilidad de la API diferente: el destino debe ser interno y no eliminado.

### Comprender los cambios de rol

Al asignar una oficina, se concede al usuario de destino la función de responsable, si aún no la tiene, y ALM pone en cola una notificación de nuevo responsable que se envía después de que se confirme el cambio. Al quitar una asignación, se quita esa función solo cuando el usuario no administra ninguna otra oficina ni tiene grupos de informes activos. Compruebe las funciones por separado hasta `GET /users/{id}` después de la lectura de la asignación de oficina.

Ninguna acción cambia `relationships.manager` en un perfil de alumno. La administración de la oficina y los informes directos son relaciones diferentes.

## Autenticación y regiones

Utilice el host regional asignado de su cuenta para las solicitudes de autorización y de API. Pida al administrador que confirme la región si no está seguro. Los vínculos regionales siguientes son puntos de entrada a la referencia de API, no un motivo para enviar el token de una cuenta a otra región.

| Región Cuenta | Referencia de API Swagger | Host de API |
| --- | --- | --- |
| US | [Abrir la referencia de la API de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir la referencia de la API de la UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir la referencia de API de APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Abrir la referencia de la API de Francia](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Las definiciones de funciones de EE. UU. también están disponibles como [JSON de Admin Swagger](https://learningmanager.adobe.com/docs/primeapi/v2/swagger.json?role=ROLE_ADMIN) y [JSON de Learner Swagger](https://learningmanager.adobe.com/docs/primeapi/v2/swagger.json?role=ROLE_LEARNER).

### Prueba en la referencia de la API Swagger

1. Abra la referencia de la región de su cuenta. En **Seleccionar rol**, seleccione **Administrador** para una operación de Managed Office. Al seleccionar **Alumno** no se habilitan estas operaciones.
2. Seleccione **Autorizar** y use la autorización para la cuenta de prueba deseada. El selector de funciones cambia la referencia mostrada, no los privilegios de un token existente.
3. Expanda **la oficina administrada** y elija la operación. Reemplace los Id. de ruta de acceso de ejemplo, los Id. de oficina y los nombres de campo por valores de su cuenta de prueba.
4. Para la configuración, rellene los parámetros de la consulta y envíe **no body**. Para el POST o DELETE de asignación, introduzca el cuerpo plano de JSON independiente que se muestra en la sección de puntos finales.
5. Seleccione **Probar!**. Inspect **Solicitar dirección URL** para confirmar el host regional, la ruta de acceso y los valores de consulta codificados. El valor **Curl** generado es una representación de la solicitud; inspecciónelo en busca de parámetros inesperados sin compartir el material de autenticación.
6. Inspect el estado y el cuerpo de la respuesta. Una respuesta de escritura exitosa de 201 o 204 en esta familia no tiene cuerpo de recursos. Siga los pasos de lectura del extremo para confirmar el resultado deseado.

**Importante:** Pruébelo. envía una solicitud real. Utilice una cuenta de prueba para la configuración, asignación y eliminación. Censurar tokens, datos personales y campos de respuesta confidenciales antes de compartir solicitudes o respuestas.

### Encabezados de solicitud

Para lecturas:

```http
Accept: application/vnd.api+json;charset=UTF-8
Authorization: Bearer <access-token>
```

Para el POST y el DELETE de asignación, envíe también:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Mantenga los tokens en un backend de confianza y conceda solo los permisos necesarios para el flujo de trabajo. Los resultados de los miembros de Office pueden contener datos personales, incluidas direcciones de correo electrónico, campos de perfil y relaciones de administrador. Limita la retención, el uso compartido de respuestas y el registro a los usuarios aprobados.

## Convenciones de solicitud y paginación

### Órganos de solicitud y formas de respuesta

| Operación | Cuerpo de la solicitud | Forma de respuesta |
| --- | --- | --- |
| Las tres operaciones de GET | No hay cuerpo | JSON con una matriz `data` |
| `POST /managedOffices/configuration` | Ningún cuerpo; sólo parámetros de consulta | 204 sin cuerpo |
| `POST /users/{id}/managedOffices` | JSON plano con `id` y `type` en el nivel superior | 201 sin cuerpo |
| `DELETE /users/{id}/managedOffices` | La misma forma plana de JSON | 204 sin cuerpo |

No aplique un contenedor `data` a los dos cuerpos de asignación. No pegue todo un objeto de respuesta de oficina administrada, incluido `attributes`, en la solicitud de asignación. El órgano selecciona una oficina existente; no es una actualización de office.

**Notas de referencia de API:** La referencia muestra 200 para las tres operaciones de escritura y describe las respuestas de recursos para la asignación y la eliminación. Utilice los códigos de estado y la manipulación de cuerpos vacíos que se muestran en esta guía. La referencia también marca `isMultiValued` como necesario; se aplica un valor omitido como `true`. Indíquelo explícitamente para dejar clara la intención de configuración.

### Tamaño de página y lotes de ID

| Configuración | Uso en esta familia |
| --- | --- |
| `page[offset]` | El valor predeterminado es 0. Utilice desplazamientos de enteros no negativos. |
| `page[limit]` | El valor predeterminado es 10. Use un valor positivo del 1 al 100 para una solicitud de lista limpia sin `include`. |
| Tamaño de página cero | Aceptado, pero evite porque no avanza en una exploración. |
| `ids` | Publicado sólo en las dos listas de oficinas. Pase como máximo 10 ID de oficina completos separados por comas. Los ID repetidos cuentan para el límite. |
| `include` | No publicado en estas operaciones. Un valor no vacío no declarado reduce el límite de validación de tamaño de página a 10; no establece la expansión admitida. |
| `page[cursor]` | No es un parámetro de paginación publicado para esta familia. |

Las descripciones de las páginas de referencia indican un máximo de 10. Se aceptan páginas limpias más grandes hasta 100. Empieza por 10, a menos que tu flujo de trabajo necesite una página más grande. Una página más grande no eleva el límite del lote de 10 ID.

Use `ids` para una búsqueda pequeña, no para una exportación paginada. Dejar `page[offset]` y `page[limit]` sin establecer al usar `ids`. No dependa del mismo comportamiento de paginación al combinar esos parámetros.

### Continuación y pedidos

Siga los pasos de paginación específicos del extremo que se indican a continuación. Las listas de Office pueden devolver un `links.next` basado en desplazamiento en una página completa sin filtrar. Las búsquedas de identificador explícito no proporcionan vínculos de continuación normales.

Para la operación office-member, avance `page[offset]` explícitamente: su primera respuesta puede omitir `links.next` aunque la página esté llena. Un vínculo siguiente que falta en esa respuesta no es una señal de finalización.

No suponga que los identificadores se ordenan como números. Mantén `sort=id` para análisis repetitivos de lista de oficina y no uses páginas descendentes de oficina por usuario como un análisis descendente global confiable. Las lecturas de miembros de Office no publican un parámetro de ordenación. Eliminar duplicados del par `(type, id)` y la cuenta para los cambios de pertenencia durante una digitalización.

Un valor de continuación devuelto por una API compatible no es un punto de control de sincronización duradero. Inicie una nueva digitalización para realizar una sincronización posterior, mantenga la coherencia de la configuración de la cuenta y la solicitud durante cada digitalización y protéjala contra vínculos repetidos o desplazamientos que no avancen. Estas operaciones de la lista no son una fuente de eliminación ni una instantánea estable.

### Confirmar cambios antes de volver a intentarlo

El POST y el DELETE de la asignación se procesan de forma asincrónica. Sólo se ejecutan las comprobaciones de validación antes de enviar la respuesta. Un error en el procesamiento posterior no se devuelve al llamador, por lo que un error 201 o 204 no prueba que se haya aplicado el cambio. Lea `GET /users/{id}/managedOffices` después de la solicitud y, a continuación, lea `GET /users/{id}` si la función de responsable es importante para el flujo de trabajo.

En una ejecución masiva, confirme cada escritura con `GET /users/{id}/managedOffices` y lea `GET /users/{id}` solo cuando necesite comprobar la función de responsable. Un número menor de llamadas reduce la posibilidad de una respuesta HTTP 429.

Después de agotar el tiempo de espera o de una respuesta inesperada, compruebe la relación actual antes de repetir una escritura. El POST de repetición después de que exista la asignación puede devolver `User already manages the office`. El DELETE que se repite después de quitar puede devolver `User does not manage the office`. Tampoco hay razón para volver a intentarlo indefinidamente.

## Campos de recursos y identificadores

En los ejemplos se usan identificadores ficticios, nombres y direcciones de correo electrónico. Sustitúyalos por los valores devueltos para su cuenta. Los ejemplos de respuestas abreviadas muestran la estructura, no todos los campos o un resultado en directo garantizado.

### Oficina administrada

| Clave JSON | Tipo | Significado |
| --- | --- | --- |
| `data[index].id` | Cadena | Id. completo de la oficina, como `managedOffice:41001` |
| `data[index].type` | Cadena | `managedOffice` |
| `data[index].attributes.name` | Cadena | El nombre de la oficina o tienda |

Un recurso de oficina administrada no tiene relaciones publicadas. Su nombre no es una entrada para las operaciones de asignación.

### Campos de usuario devueltos por la operación de miembro

La operación miembro devuelve `user` recursos. Los campos de solo lectura están realmente presentes y controlan los campos omitidos o nulos. Un campo de usuario legible no se puede escribir automáticamente mediante una operación de Managed Office.

| Clave JSON en `data[index]` | Tipo | Significado |
| --- | --- | --- |
| `id` | Cadena | ID de usuario de ALM |
| `type` | Cadena | `user` |
| `attributes.name` | Cadena | Nombre para mostrar |
| `attributes.email` | Cadena | Dirección de correo electrónico; datos personales |
| `attributes.userUniqueId` | Cadena | Identificador del usuario definido por el cliente; no es el ID de usuario de ruta |
| `attributes.binUserId` | Cadena | Identificador de usuario de forma binaria; no es un sustituto del ID de ruta |
| `attributes.userType` | Cadena | Clasificación de usuarios internos o externos |
| `attributes.state` | Cadena | Estado actual del usuario; no lo infiera del abono a office |
| `attributes.profile` | Cadena | Perfil o designación del puesto; no es un ID de perfil externo |
| `attributes.roles` | Conjunto de cadenas | Funciones de la cuenta del usuario |
| `attributes.fields` | Objeto | Nombres y valores de campos activos; los valores pueden ser cadenas o matrices |
| `attributes.metadata` | Objeto | Metadatos de usuario adicionales |
| `attributes.bio` | Cadena | Biografía del usuario |
| `attributes.avatarUrl` | Cadena | Ubicación del avatar |
| `attributes.uiLocale` | Cadena | Configuración regional de interfaz preferida |
| `attributes.contentLocale` | Cadena | Configuración regional de contenido preferido |
| `attributes.timeZoneCode` | Cadena | Código de zona horaria registrado |
| `attributes.lastLoginDate` | Cadena | Fecha del último inicio de sesión cuando se devuelve |
| `attributes.enrollOnClick` | Booleano | Preferencia de inicio/inscripción de usuarios |
| `attributes.preferredResolution` | Cadena | Preferencia de resolución de usuario |
| `attributes.gamificationEnabled` | Booleano | Configuración de interacción del usuario |
| `attributes.pointsEarned` | Entero | Puntos acumulados cuando se devuelven |
| `attributes.pointsRedeemed` | Entero | Puntos canjeados cuando se devuelven |
| `relationships.account.data` | Identificador de recursos | Vinculación de cuenta con `type=account` y un identificador |
| `relationships.manager.data` | Identificador de recursos | Vinculación de Direct Manager con `type=user` y un identificador |

`attributes.fields` son datos de campo normales, no una relación que expandir. En los vínculos entre cuentas y directores directos no se enumeran las tareas de la administración de la oficina.

### Dónde obtener cada ID

| ID o valor | Descúbrelo desde | Dónde se usa |
| --- | --- | --- |
| Managed-office ID | `GET /managedOffices` o `GET /users/{id}/managedOffices`, a las `data[index].id` | Ruta de acceso de usuario de Office, filtro de lista de Office `ids`, cuerpo de asignación o eliminación |
| ID de usuario del administrador de destino | `GET /users`, a las `data[index].id`; confirmar con `GET /users/{id}` | Rutas de GET, POST y DELETE de la oficina administrada por el usuario |
| Id. de usuario del miembro de Office | `GET /managedOffices/{id}/users`, a las `data[index].id` | Un `GET /users/{id}` de soporte autorizado |
| Id. de usuario de Direct Manager | `relationships.manager.data.id` en una respuesta de usuario autorizada | Información de apoyo al usuario leída, sujeta a permisos |
| Id. de usuario del llamador actual | `GET /user`, a las `data.id` | Identificación del llamador; no es automáticamente el destino de asignación previsto |
| ID de cuenta | `GET /account`, a las `data.id` o al usuario `relationships.account.data.id` | Confirmación de cuenta; estas seis operaciones no toman un parámetro de ID de cuenta |
| Nombre de campo de almacén | Configuración de **Usuarios > Campos activos** del administrador | Parámetro de consulta `storeAttributeName`, no parámetro de ID |

`GET /users`, `GET /users/{id}`, `GET /user` y `GET /account` usan `admin:read` en los flujos de trabajo administrativos aquí. Sus lecturas de alumno documentadas por separado utilizan `learner:read` y conservan sus propias reglas de visibilidad.

Los ID de curso, ruta de aprendizaje, certificación, módulo, inscripción y perfil externo no son entradas de esta familia de Office administrada. No las sustituya por un ID de usuario o de oficina.

## Incluir información relacionada

### Apoyo por operación y rol

Ninguna operación de Managed Office publica `include`. No agregue una inclusión basada únicamente en un modelo que aparece en la referencia. La ausencia de un parámetro publicado no significa que todos los valores no declarados produzcan el mismo rechazo.

| Operación | Asistencia incluida del alumno | Compatibilidad con inclusión de administrador | Siguiente paso compatible |
| --- | --- | --- | --- |
| `GET /managedOffices` | Operación no disponible | No publicado | Leer los atributos de office devueltos; utilice el extremo de usuario de office para los miembros. |
| `POST /managedOffices/configuration` | Operación no disponible | No publicado; respuesta vacía | Marque el campo en la IU de administración y, a continuación, lea la lista de oficinas. |
| `GET /managedOffices/{id}/users` | Operación no disponible | No publicado | Lea los detalles de un usuario seleccionado a través de la API de usuario compatible. |
| `GET /users/{id}/managedOffices` | Operación no disponible | No publicado | Lea los atributos de Office o busque los usuarios de una oficina por separado. |
| `POST /users/{id}/managedOffices` | Operación no disponible | No publicado; respuesta vacía | Lea las oficinas administradas y las funciones de usuario. |
| `DELETE /users/{id}/managedOffices` | Operación no disponible | No publicado; respuesta vacía | Lea las oficinas administradas y las funciones de usuario. |

No se admite la configuración de inclusión-profundidad ni la relación polimórfica de oficina para documentar estas seis operaciones. No invente `include=users`, `include=managedOffices` ni una relación `model` genérica.

### Empieza con una llamada familiar limpia

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    }
  ]
}
```

Lea `data[index].id`, `data[index].type` y `data[index].attributes.name`. Este recurso no tiene ninguna relación de administrador, usuario ni objeto de aprendizaje. Para obtener usuarios, envíe un `GET /managedOffices/managedOffice:41001/users` independiente utilizando el Id. de oficina real que descubrió.

### Enriquecer a un usuario mediante un terminal auxiliar

`GET /users/{id}` es una operación de API de usuario compatible, no una de las seis operaciones de Managed Office. Publica `include` para lecturas de alumno y administrador. El tutorial siguiente utiliza el acceso autorizado de `admin:read`. El acceso de alumno sigue sujeto a las reglas de visibilidad de la API de usuario y no autoriza una llamada de Managed Office.

Primero, descubra un ID de usuario mediante `GET /users` o la respuesta de miembro de la oficina. Lea los detalles de ese usuario sin incluir:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213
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
          "type": "user",
          "id": "48001"
        }
      },
      "account": {
        "data": {
          "type": "account",
          "id": "1010"
        }
      }
    }
  }
}
```

La vinculación identifica los recursos conexos; no es su contenido completo. Comience con una relación publicada:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager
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
          "type": "user",
          "id": "48001"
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

Coincidir `data.relationships.manager.data` con la entrada de `included` con `type=user` y `id=48001`. Lea el objeto coincidente `attributes.name`; no utilice la primera entrada incluida por posición.

Para solicitar una relación del mismo nivel, agregue `account`. Para continuar con la relación de administrador, agregue `manager.manager`:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account,manager.manager
```

Una respuesta abreviada a la solicitud anidada puede tener este aspecto cuando las relaciones están disponibles:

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
          "type": "user",
          "id": "48001"
        }
      },
      "account": {
        "data": {
          "type": "account",
          "id": "1010"
        }
      }
    }
  },
  "included": [
    {
      "id": "1010",
      "type": "account"
    },
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      },
      "relationships": {
        "manager": {
          "data": {
            "type": "user",
            "id": "47001"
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

Los dos objetos de administrador completos permanecen en la matriz plana de nivel superior `included`. La entrada de la cuenta se acorta aquí a su identidad. El segundo identificador de administrador procede del primer administrador coincidente `relationships.manager.data.id`, no de un identificador de oficina administrada.

### Leer claves exactas y tipos de relación

| Pregunta | Clave o regla JSON |
| --- | --- |
| ¿Dónde está un registro de lista principal? | `data[index]` |
| ¿Dónde está un registro principal de detalles de usuario? | `data` |
| ¿Dónde están los valores ordinarios? | `attributes` en el recurso seleccionado |
| ¿Dónde está la vinculación de relaciones? | `relationships.<name>.data` |
| ¿Dónde están los recursos ampliados? | Nivel superior `included[index]` |
| ¿Cómo se resuelve una vinculación? | Coincidir con `type` y `id`, nunca con el identificador solo ni con la posición de la matriz. |
| ¿Qué significa un punto en include? | Siga la siguiente relación, como `manager.manager`. |
| ¿Qué significa una coma? | Solicitar otra ruta de acceso, como `manager,account`. |
| ¿Estas relaciones son polimórficas? | No. El usuario `manager` señala a `user` y `account` a `account`. No introduzca una forma `model` genérica. |

Utilice nombres de relación, no claves de contenedor de respuesta ni atributos. `data.relationships.manager`, `included.manager` y `manager.attributes.name` no son rutas de acceso incluidas.

Una relación omitida no es una instrucción universal que no existe ningún registro relacionado. Una vinculación actual sin un objeto incluido coincidente no está resuelta; no fabricar sus atributos. Respetar datos nulos, omitidos o restringidos. La expansión de la API de usuario admitida no concede permiso para revelar la cadena del responsable de una persona ni para convertir esta familia en una API de alumno.

## Extremo 1

**GET /managedOffices**

### Propósito y acceso

`GET /managedOffices` muestra las oficinas administradas para el campo de almacén configurado de la cuenta. Utilícelo para descubrir los ID de Office antes de leer a los usuarios de Office o de asignar responsables.

| Elemento | Requisito o comportamiento |
| --- | --- |
| Disponibilidad del alumno | No admitido |
| Disponibilidad del administrador | Compatible con `admin:read` |
| Tasa | No se muestra ninguna tasa de administración numérica específica de la operación; límite observado de honor y `Retry-After`. |
| Cuerpo de la solicitud | No hay cuerpo |
| Correcto | 200 con una matriz `data` de `managedOffice` recursos |
| Incluir | No publicado; sin relaciones entre oficinas administradas |

### Parámetros

| Parámetro | Ubicación | Obligatorio | Predeterminado | Valores permitidos y uso |
| --- | --- | --- | --- | --- |
| `page[offset]` | Consulta | No | 0 | Entero no negativo para una página sin filtrar |
| `page[limit]` | Consulta | No | 10 | Use del 1 al 100 sin `include`; evite cero. |
| `sort` | Consulta | No | `id` | `id` o `-id`; no asuma el orden de los identificadores numéricos. |
| `ids` | Consulta | No | No establecida | Como máximo 10 identificadores de oficina separados por comas de una respuesta anterior de lista de oficinas |

`include` y `page[cursor]` no son parámetros publicados. Utilice solicitudes separadas para obtener información de usuario relacionada.

### Solicitud y respuesta limpias

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10&sort=id
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10&sort=id"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    },
    {
      "id": "managedOffice:41002",
      "type": "managedOffice",
      "attributes": {
        "name": "Office West"
      }
    }
  ]
}
```

Almacenar `data[index].id` exactamente como se devolvió. No se deriva un id. de `attributes.name`.

Una pequeña búsqueda con los ID ya detectados:

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?ids=managedOffice:41001,managedOffice:41002
```

No defina los parámetros de paginación para esta búsqueda. Los identificadores bien formados que no coinciden con las oficinas disponibles se pueden omitir en el resultado; una lista 200 vacía no es una comprobación de existencia de estilo 404.

### Paginación, ordenación y advertencias

Comienza con el desplazamiento 0. Para una lista sin filtrar, siga un `links.next` basado en desplazamiento cuando se devuelva; de lo contrario, avance por el tamaño de página solicitado cuando la respuesta llama a otra página. Utilice un protector de finalización y compruebe si hay registros repetidos si la lista cambia durante el análisis.

Mantener `sort=id` durante toda la exploración. La ordenación se realiza por ID, no por nombre de oficina, recomendación o secuencia empresarial. No dependa de un orden numérico idéntico en las lecturas de oficina. Las búsquedas de identificador explícito no son una secuencia de continuación.

Una lista vacía puede significar que ninguna oficina coincide con el filtro o que no hay ninguna configuración de almacén disponible. Pida al administrador que compruebe **Usuarios > Campos activos**, los valores de almacén aprobados y el flujo de trabajo de campos de almacén configurado. No infiera que se eliminaron todos los datos de la oficina.

### Errores

| Fracaso | Estado HTTP | Resolución de problemas |
| --- | --- | --- |
| Filtro Office-ID mal formado | 400 | [Id. de oficina no válidos](#invalid-office-ids) |
| Más de 10 ID suministrados | 400 | [Demasiados identificadores](#too-many-ids) |
| Valores de página no válidos o de gran tamaño | 400 | [Valores de página](#page-values) |
| Valor de ordenación no admitido | 400 | [Ordenar y seleccionar campos](#sort-and-field-selection) |
| Contexto de autorización incorrecto | 401 | [Autorización](#authorization) |

## Extremo 2

**POST /managedOffices/configuration**

### Propósito y acceso

`POST /managedOffices/configuration` configura el campo activo de la cuenta para la administración de la oficina o tienda. Se trata de una operación de configuración de cuentas, no de la creación de una oficina ni de la asignación de un responsable.

| Elemento | Requisito o comportamiento |
| --- | --- |
| Disponibilidad del alumno | No admitido |
| Disponibilidad del administrador | Compatible con `admin:write` |
| Tasa | No se muestra ninguna tasa de administración numérica específica de la operación; límite observado de honor y `Retry-After`. |
| Cuerpo de la solicitud | **Ningún cuerpo**; sólo parámetros de consulta |
| Correcto | 204 sin cuerpo de respuesta |
| Paginación y ordenación | No aplicable |
| Incluir | No publicado; no hay respuesta de recurso para expandir |

### Parámetros

| Parámetro | Ubicación | Obligatorio | Predeterminado | Valores permitidos y uso |
| --- | --- | --- | --- | --- |
| `storeAttributeName` | Consulta | Sí | Ninguno | Nombre de campo activo no vacío acordado con el administrador |
| `isMultiValued` | Consulta | No; suministro explícito | `true` | `true` para varios valores de almacén o `false` para un único valor |

Las marcas de referencia `isMultiValued` son obligatorias y se enumeran 200 correctas. Utilice el valor de consulta explícito y el control de cuerpo vacío 204 que se muestra aquí.

### Permisos, requisitos previos y valores que se van a reemplazar

- Usar un token de contexto de administrador con `admin:write`.
- Pida al administrador que compruebe **Usuarios > Campos activos**, el nombre de campo deseado y su modo de valor.
- Reemplace `Store` en el ejemplo por el nombre de campo deseado. Es un nombre de campo ficticio, no un ID de oficina.
- Si el campo existe, haga coincidir su modo de un solo valor o de varios valores. Si un campo de almacén ya está configurado, no intente reemplazarlo por un nombre de campo diferente.
- Revise la capacidad de la cuenta para obtener campos multivalor adicionales antes de crear uno. Mantenga coordinados los valores de campo autorizados y la propiedad de las importaciones.

### Método y trazado

```http
POST https://learningmanager.adobe.com/primeapi/v2/managedOffices/configuration?storeAttributeName=Store&isMultiValued=true
```

**Cuerpo de la solicitud: no hay cuerpo.** No envíe un objeto JSON vacío ni mueva estos valores a `attributes`. Codifique el valor de la consulta si el nombre del campo contiene espacios u otros caracteres reservados.

Para un campo de un solo valor acordado:

```http
POST https://learningmanager.adobe.com/primeapi/v2/managedOffices/configuration?storeAttributeName=Store&isMultiValued=false
```

### Respuesta

```http
HTTP/1.1 204 No Content
```

No hay ningún objeto de id. de oficina, recurso de campo o `data` devuelto para analizar. Si se vuelve a utilizar el mismo campo configurado y el modo de valor compatible, no se crea una segunda configuración de almacén.

### Confirme el resultado

1. Pida al administrador que inspeccione el campo en **Usuarios > Campos activos**, incluido su nombre, **Agrupable** y **multivalor**.
2. Confirme los valores de almacenamiento aprobados y los usuarios asociados a ellos a través de la interfaz de usuario propietaria o el flujo de trabajo de importación.
3. Envía `GET /managedOffices` y conserva los identificadores de oficina reales que devuelve.
4. Si la lista de la oficina está vacía, compruebe si se han establecido los valores de la tienda y la pertenencia a la oficina. La configuración de campo por sí sola no es prueba de que existan oficinas designadas.

### Errores y advertencias

| Fracaso | Estado HTTP | Resolución de problemas |
| --- | --- | --- |
| Falta el parámetro de consulta `storeAttributeName` | 400 | [Faltan parámetros](#missing-parameters) |
| Nombre de campo o modo de valor incompatible, capacidad de campo u otro error de configuración | 400 | [Error de configuración](#configuration-failure) |
| Valor de consulta o formato de solicitud incorrecto | 400 | [Formato de solicitud](#request-format) |
| Contexto de autorización incorrecto | 401 | [Autorización](#authorization) |

Los errores de configuración se pueden notificar como `Error` con `Unable to create store configuration`. No espere un mensaje de error público distinto para cada campo o configuración de cuenta incompatible. Un autor no puede resolver un problema de permisos de campo de almacén o de OAuth.

## Extremo 3

**GET /managedOffices/{id}/users**

### Propósito y acceso

`GET /managedOffices/{id}/users` enumera los usuarios asociados a una oficina administrada. Utilice el identificador de oficina devuelto por una operación de Office-List, no el nombre de una oficina o un identificador de usuario.

| Elemento | Requisito o comportamiento |
| --- | --- |
| Disponibilidad del alumno | No admitido |
| Disponibilidad del administrador | Compatible con `admin:read` |
| Tasa | No se muestra ninguna tasa de administración numérica específica de la operación; límite observado de honor y `Retry-After`. |
| Cuerpo de la solicitud | No hay cuerpo |
| Correcto | 200 con una matriz `data` de `user` recursos |
| Ordenación | No se ha publicado ningún parámetro de ordenación. No asuma un orden de miembro estable. |
| Incluir | No publicado; enriquece a los usuarios individuales mediante la API de usuario compatible. |

### Parámetros

| Parámetro | Ubicación | Obligatorio | Predeterminado | Valores permitidos y uso |
| --- | --- | --- | --- | --- |
| `id` | Trazado | Sí | Ninguno | Id. completo de la oficina administrada de `GET /managedOffices` o `GET /users/{id}/managedOffices` |
| `page[offset]` | Consulta | No | 0 | Entero no negativo |
| `page[limit]` | Consulta | No | 10 | Use del 1 al 100 sin `include`; evite cero. |

No se ha publicado ningún parámetro de `ids`, filtro de estado de usuario, `sort`, `include` o `page[cursor]` para esta operación. No copie esos parámetros de `GET /users` ni de una lista de Office.

### Solicitud y respuesta abreviada

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices/managedOffice:41001/users?page[offset]=0&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices/managedOffice:41001/users?page[limit]=10"
  },
  "data": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "email": "jordan.lee@example.com",
        "state": "ACTIVE",
        "userType": "Internal",
        "fields": {
          "Store": [
            "Office East"
          ]
        }
      },
      "relationships": {
        "account": {
          "data": {
            "type": "account",
            "id": "1010"
          }
        },
        "manager": {
          "data": {
            "type": "user",
            "id": "48001"
          }
        }
      }
    }
  ]
}
```

El ID principal es el ID de usuario del miembro. El campo `Store` es ilustrativo; utilice el nombre real del campo de cuenta. El ejemplo de usuario es abreviado y no garantiza que todas las respuestas contengan todos estos campos.

### Paginación y lecturas relacionadas

1. Comience con `page[offset]=0` y un tamaño de página positivo fijo, como 10.
2. Lea los usuarios devueltos y sus estados reales. Esta operación no publica un filtro de selección de estado.
3. Cuando se necesite otra página, avance el desplazamiento por el tamaño de página solicitado, como 0, 10 o 20. No espere a que una primera página `links.next` esté ausente.
4. Compara los ID de usuario para eliminar duplicados y detectar resultados no adelantados. Vuelva a comprobar una digitalización si cambia el abono de Office durante la paginación.
5. Si una lectura es parcial o incoherente, inspeccione los metadatos de respuesta y confirme los usuarios relevantes a través de `GET /users/{id}`. No considere una digitalización interrumpida como una exportación completada.

Para obtener más información sobre un usuario seleccionado, envíe primero el `GET /users/{id}` de soporte sin incluir. Agregue únicamente las relaciones publicadas de ese extremo, como se muestra en [Incluir e información relacionada](#include-and-related-information).

### Errores y advertencias

| Fracaso | Estado HTTP | Resolución de problemas |
| --- | --- | --- |
| Id. de oficina mal formado | 400 | [Id. de oficina no válidos](#invalid-office-ids) |
| Falta Office o no está disponible en las oficinas configuradas de la cuenta | 400 | [Office no disponible](#office-not-available) |
| Valores de página no válidos o de gran tamaño | 400 | [Valores de página](#page-values) |
| Contexto de autorización incorrecto | 401 | [Autorización](#authorization) |

Una asignación de gerente de oficina y membresía de oficina no son lo mismo. Esta lista no identifica a todos los usuarios que administran la oficina y la recuperación de un miembro no autoriza la asignación de ese miembro como administrador. Utilice los requisitos previos de asignación por separado.

## Extremo 4

**GET /users/{id}/managedOffices**

### Propósito y acceso

`GET /users/{id}/managedOffices` enumera las asignaciones de administración de oficina para un usuario seleccionado explícitamente. No es la lista de oficinas a las que el usuario pertenece como miembro.

| Elemento | Requisito o comportamiento |
| --- | --- |
| Disponibilidad del alumno | No admitido, incluidas las solicitudes para sí mismo |
| Disponibilidad del administrador | Compatible con `admin:read` |
| Tasa | No se muestra ninguna tasa de administración numérica específica de la operación; límite observado de honor y `Retry-After`. |
| Cuerpo de la solicitud | No hay cuerpo |
| Correcto | 200 con una matriz `data` de `managedOffice` recursos |
| Incluir | No publicado; sin relaciones entre oficinas administradas |

### Parámetros

| Parámetro | Ubicación | Obligatorio | Predeterminado | Valores permitidos y uso |
| --- | --- | --- | --- | --- |
| `id` | Trazado | Sí | Ninguno | Id. de usuario numérico de ALM de `GET /users`; confirmar hasta `GET /users/{id}` |
| `page[offset]` | Consulta | No | 0 | Entero no negativo para una página sin filtrar |
| `page[limit]` | Consulta | No | 10 | Use del 1 al 100 sin `include`; evite cero. |
| `sort` | Consulta | No | `id` | `id` o `-id`; usar `id` para una digitalización. |
| `ids` | Consulta | No | No establecida | Como máximo 10 identificadores de oficina de una respuesta de lista de oficina, no identificadores de usuario |

### Solicitud y respuesta

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?page[offset]=0&page[limit]=10&sort=id
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?page[offset]=0&page[limit]=10&sort=id"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    }
  ]
}
```

Para comprobar un pequeño conjunto de oficinas conocidas después de un cambio:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?ids=managedOffice:41001
```

Para obtener una confirmación completa de las tareas restantes, lea también la lista de oficinas sin filtrar. No combine `ids` con parámetros de página.

### Paginación, ordenación y comprobaciones de identidad

Para una digitalización sin filtrar, conserve `sort=id` y el mismo tamaño de página. Siga un vínculo siguiente basado en desplazamiento donde se devuelva y protéjalo contra las páginas repetidas. No utilice `sort=-id` con varias páginas como una secuencia descendente global confiable; el orden de páginas devuelto no garantiza el orden de análisis general.

Esta lista no es una comprobación de la existencia del usuario o del estado del usuario. Un identificador numérico sin asignaciones puede devolver 200 y una matriz vacía. Confirme el destino de forma independiente a través de `GET /users/{id}` y pida al administrador que compruebe **Usuarios > Internos** antes de escribir. No infiera que una asignación devuelta hace que un usuario eliminado o no adecuado pueda optar a una nueva asignación.

La lista de oficinas de cuentas es la fuente de las oficinas configuradas actualmente. Confirmar una oficina allí antes de asignarla o eliminarla; la lista de asignaciones de un usuario por sí sola no sustituye a esa comprobación.

### Errores

| Fracaso | Estado HTTP | Resolución de problemas |
| --- | --- | --- |
| ID de usuario de ruta no numérica | 400 | [Id. de usuario no válidos](#invalid-user-ids) |
| Filtro Office-ID mal formado | 400 | [Id. de oficina no válidos](#invalid-office-ids) |
| Más de 10 ID suministrados | 400 | [Demasiados identificadores](#too-many-ids) |
| Valor de página u ordenación no válido | 400 | [Valores de página](#page-values) y [Selección de orden y campo](#sort-and-field-selection) |
| Contexto de autorización incorrecto | 401 | [Autorización](#authorization) |

## Extremo 5

**POST /users/{id}/managedOffices**

### Propósito y acceso

`POST /users/{id}/managedOffices` agrega una oficina existente a las asignaciones de administración de oficina del usuario especificado. Otorga la función de responsable a un usuario interno elegible que aún no la tenga.

| Elemento | Requisito o comportamiento |
| --- | --- |
| Disponibilidad del alumno | No admitido |
| Disponibilidad del administrador | Compatible con `admin:write` |
| Tasa | No se muestra ninguna tasa de administración numérica específica de la operación; límite observado de honor y `Retry-After`. |
| Cuerpo de la solicitud | Obligatorio; JSON plano, no envuelto en `data` |
| Respuesta correcta | 201 sin cuerpo; confirme la asignación resultante por separado. |
| Paginación, ordenación e inclusión | No procede. no hay controles de consulta publicados para estas funciones |

### Parámetros y campos de cuerpo

| Nombre | Ubicación | Obligatorio | Valor y origen |
| --- | --- | --- | --- |
| `id` en la ruta de acceso | Trazado | Sí | Identificador numérico de ALM del usuario de destino de `GET /users` |
| `id` en el cuerpo | JSON, nivel superior | Sí | Id. de oficina existente de `GET /managedOffices` |
| `type` | JSON, nivel superior | Recomendado como se muestra | Use `managedOffice`, como se muestra en la referencia de API. |

Los dos identificadores identifican recursos diferentes. La ruta selecciona un usuario; el cuerpo selecciona una oficina. No se requieren puntuaciones, fechas, campos de perfil de usuario ni atributos de oficina. Proporcionar un nombre no cambia el nombre ni crea la oficina.

### Permisos y requisitos previos

1. Usar un token de contexto de administrador con `admin:write`. Use `admin:read` para las lecturas de confirmación complementarias.
2. Detectar y confirmar el usuario de destino a través de `GET /users` y `GET /users/{id}`. Pida al administrador que compruebe que el usuario pertenece a la misma cuenta, es interno y no se ha eliminado.
3. Descubrir la oficina mediante `GET /managedOffices`. La oficina debe estar activa y disponible en el campo de almacén configurado de la cuenta.
4. Lea `GET /users/{id}/managedOffices` y confirme que el usuario aún no administra la oficina.
5. Acepte el efecto de la función de responsable con el administrador. El estado de responsable existente no es un requisito previo; esta asignación puede concederla.

### Método y trazado

Reemplace `48213` por el Id. de usuario real detectado anteriormente.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Cuerpo de JSON listo para pegar

Reemplace `managedOffice:41001` por un Id. de oficina existente devuelto para la misma cuenta. Estos identificadores ficticios no prometen una solicitud correcta.

```json
{
  "id": "managedOffice:41001",
  "type": "managedOffice"
}
```

### Respuesta y confirmación

```http
HTTP/1.1 201 Created
```

No hay ningún objeto de oficina administrada o identificador de operación devuelto. No analice un cuerpo JSON a partir de esta respuesta ni lo trate solo como confirmación de que la relación ha persistido.

1. Lea `GET /users/48213/managedOffices?ids=managedOffice:41001` usando los identificadores reales y el acceso de `admin:read`.
2. Confirme que la oficina deseada aparece en `data`. Si no ha aparecido, utilice lecturas de seguimiento limitadas; no repita inmediatamente el POST.
3. Lea `GET /users/48213` e inspeccione `data.attributes.roles` si la función de responsable forma parte del resultado deseado. El administrador también puede inspeccionar las funciones del usuario en **Usuarios > Internos**.
4. Si la asignación sigue sin aparecer, confirme la cuenta, la disponibilidad de la oficina, la elegibilidad de destino y si otra integración cambió los datos. Provocar una discrepancia persistente con los detalles de solicitud y respuesta redactados.

### Errores

| Fracaso | Estado HTTP | Resolución de problemas |
| --- | --- | --- |
| Cuerpo ausente, ilegible o envuelto | 400 | [Cuerpo de la asignación](#assignment-body) |
| Formato de Office-ID no válido | 400 | [Id. de oficina no válidos](#invalid-office-ids) |
| Oficina no disponible para la cuenta | 400 | [Office no disponible](#office-not-available) |
| Elegibilidad de usuario de destino no válida o no disponible | 400 | [Elegibilidad del usuario](#user-eligibility) |
| El usuario ya administra la oficina | 400 | [La asignación ya existe](#assignment-already-exists) |
| Contexto de autorización incorrecto | 401 | [Autorización](#authorization) |

Una solicitud puede devolverse antes de que finalice el procesamiento posterior. La lectura de confirmación forma parte del flujo de trabajo, incluido el tiempo de espera transcurrido. No se trata de una operación en bloque ni de una actualización de perfil de administrador directo.

## Extremo 6

**DELETE /users/{id}/managedOffices**

### Propósito y acceso

`DELETE /users/{id}/managedOffices` quita una asignación de administración de oficina del usuario especificado. Se mantiene a la propia oficina y a sus miembros.

| Elemento | Requisito o comportamiento |
| --- | --- |
| Disponibilidad del alumno | No admitido |
| Disponibilidad del administrador | Compatible con `admin:write` |
| Tasa | No se muestra ninguna tasa de administración numérica específica de la operación; límite observado de honor y `Retry-After`. |
| Cuerpo de la solicitud | Obligatorio; JSON plano, no envuelto en `data` |
| Respuesta correcta | 204 sin cuerpo; confirme la asignación resultante por separado. |
| Paginación, ordenación e inclusión | No procede. no hay controles de consulta publicados para estas funciones |

### Parámetros y campos de cuerpo

| Nombre | Ubicación | Obligatorio | Valor y origen |
| --- | --- | --- | --- |
| `id` en la ruta de acceso | Trazado | Sí | Identificador numérico de ALM del usuario de destino de `GET /users` |
| `id` en el cuerpo | JSON, nivel superior | Sí | Id. de Office de `GET /managedOffices` y la lista de asignaciones del usuario |
| `type` | JSON, nivel superior | Recomendado como se muestra | Use `managedOffice`, como se muestra en la referencia de API. |

El DELETE necesita este cuerpo. No lo reemplace por un parámetro de consulta de oficina no documentado ni suponga que se quitan todas las asignaciones cuando no se proporciona ningún Id. de oficina.

### Permisos y requisitos previos

1. Use un token de contexto de administración con acceso de `admin:write` y `admin:read` para lecturas de confirmación.
2. Confirme el usuario a través de `GET /users/{id}` de soporte. El usuario debe ser interno, no eliminado y estar en la misma cuenta.
3. Confirme la oficina hasta `GET /managedOffices` y compruebe la asignación existente hasta `GET /users/{id}/managedOffices`.
4. Pida al administrador que evalúe el impacto de la función. Al quitar la oficina administrada final, se puede quitar la función de responsable si no quedan grupos de informes activos.
5. Confirme que la eliminación está prevista. Es independiente de eliminar una oficina o mover a sus usuarios.

### Método y trazado

Reemplace el ID de usuario de ruta de acceso ficticio por el ID de usuario detectado anteriormente.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Cuerpo de JSON listo para pegar

Reemplace el id. de oficina por la oficina real que desea quitar de la lista de asignaciones de este usuario. El ejemplo no promete éxito con los valores ficticios.

```json
{
  "id": "managedOffice:41001",
  "type": "managedOffice"
}
```

### Respuesta y confirmación

```http
HTTP/1.1 204 No Content
```

No hay cuerpo de recursos JSON. Una respuesta de cuerpo vacío es normal, pero el cambio de relación deseado todavía necesita confirmación.

1. Lea `GET /users/48213/managedOffices?ids=managedOffice:41001` con los identificadores reales y confirme que la oficina ya no aparece.
2. Lea la lista de asignaciones sin filtrar para confirmar las oficinas restantes. Si la oficina de destino sigue apareciendo, utilice lecturas de seguimiento limitadas antes de decidir si la eliminación ha fallado.
3. Lea `GET /users/48213` e inspeccione `data.attributes.roles`. Pida al administrador que compruebe las oficinas gestionadas restantes y las relaciones de informes activas si la función de responsable se mantiene.
4. Después de agotar el tiempo de espera, compruebe la asignación antes de repetir el DELETE. Si ya está ausente, concilie el flujo de trabajo en lugar de enviar repetidamente la eliminación.

### Errores y advertencias

| Fracaso | Estado HTTP | Resolución de problemas |
| --- | --- | --- |
| Falta el cuerpo, es ilegible o falta el identificador del cuerpo | 400 | [Cuerpo de la asignación](#assignment-body) |
| Id. de oficina no válido u oficina no disponible | 400 | [Id. de oficina no válidos](#invalid-office-ids) y [Office no disponible](#office-not-available) |
| Usuario de destino no válido o no elegible | 400 | [Elegibilidad del usuario](#user-eligibility) |
| El usuario no administra la oficina | 400 | [La asignación no existe](#assignment-does-not-exist) |
| Contexto de autorización incorrecto | 401 | [Autorización](#authorization) |

Al quitar una oficina, no se elimina necesariamente la función de responsable. No modifica la vinculación de direct-manager en el perfil de otro usuario y no elimina el abono de Office ni el campo de almacén.

## Solucionar errores

Lea el estado HTTP antes de interpretar el cuerpo. Una solicitud puede fallar antes de que la operación alcance sus comprobaciones profesionales, y la corrección de una entrada puede exponer el siguiente problema. No suponga que todos los errores utilizan la misma forma JSON o que todos los errores de validación se devuelven a la vez.

Una respuesta abreviada de 400 puede utilizar esta forma:

```json
{
  "status": "BAD_REQUEST",
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "Supplied managedOffice Id is invalid"
  }
}
```

Leer `title` y `source.info` cuando estén presentes. Otras respuestas pueden omitir `source` o utilizar un cuerpo diferente. El estado HTTP sigue siendo la indicación de estado principal. No publique tokens, datos personales ni material de diagnóstico a partir de respuestas de error.

### Referencia de error

| Estado HTTP | Título | Detalle o condición | Procedimiento |
| --- | --- | --- | --- |
| 401 | `Unauthorized Access` | No se acepta el contexto administrativo o la autorización | [Autorización](#authorization) |
| 400 | `Missing Parameter` | `storeAttributeName` | [Faltan parámetros](#missing-parameters) |
| 400 | `Invalid format supplied for attributes/body, please check your input payload` | Cuerpo de asignación ausente o ilegible | [Cuerpo de la asignación](#assignment-body) |
| 400 | `Bad request. Check url, params and headers` | `office id can not be null` | [Cuerpo de la asignación](#assignment-body) |
| 400 | `Bad request. Check url, params and headers` | `Supplied managedOffice Id is invalid` | [Id. de oficina no válidos](#invalid-office-ids) |
| 400 | `Bad request. Check url, params and headers` | `Some of managedOffice Ids supplied are invalid` | [Id. de oficina no válidos](#invalid-office-ids) |
| 400 | `Bad request. Check url, params and headers` | `Invalid office id supplied` | [Office no disponible](#office-not-available) |
| 400 | `Invalid User IDs.` | ID de usuario no numérico en la GET de la oficina del usuario | [Id. de usuario no válidos](#invalid-user-ids) |
| 400 | `Bad request. Check url, params and headers` | `Either user is not valid or User has no required privilege` | [Elegibilidad del usuario](#user-eligibility) |
| 400 | `Bad request. Check url, params and headers` | `User already manages the office` | [La asignación ya existe](#assignment-already-exists) |
| 400 | `Bad request. Check url, params and headers` | `User does not manage the office` | [La asignación no existe](#assignment-does-not-exist) |
| 400 | `Bad request. Check url, params and headers` | `Max number of ids that can be passed at a time is 10` | [Demasiados identificadores](#too-many-ids) |
| 400 | `Page limit exceeded` | El límite de tamaño de página aplicable, como `100` o `10` | [Valores de página](#page-values) |
| 400 | `Bad request. Check url, params and headers` | Valores negativos de página | [Valores de página](#page-values) |
| 400 | `Field Type incorrect` | Valor `sort` no admitido; detail identifica los valores permitidos | [Ordenar y seleccionar campos](#sort-and-field-selection) |
| 400 | `Incorrect field key` o `Incorrect field value` | Entrada de selección de campo adicional no válida | [Ordenar y seleccionar campos](#sort-and-field-selection) |
| 400 | `Error` | `Unable to create store configuration` | [Error de configuración](#configuration-failure) |
| 400 | `Unsupported Media Types` | Encabezados de medios no compatibles | [Formato de solicitud](#request-format) |
| 400 | `Generic Error. Check your input.` | Conversión de consulta, conversión de ID de usuario de asignación u otro error de solicitud no válidos | [Formato de solicitud](#request-format) |
| 400 | `Method Not Supported` o `Invalid Url` | Ruta de método o solicitud incorrecta | [Formato de solicitud](#request-format) |
| 429 | El cuerpo puede diferir de la forma de error del recurso | Se alcanzó el límite de velocidad; inspeccionar `Retry-After` | [Errores limitantes y transitorios de velocidad](#rate-limiting-and-transient-failures) |

El texto del mensaje y el uso de mayúsculas pueden variar en una respuesta. Utilizar la condición, el estado HTTP y los detalles disponibles de forma conjunta; no incluya en el código una envoltura de error universal. Las 200 listas vacías requieren una comprobación de resultados independiente, descrita en [Resultados vacíos o incompletos](#empty-or-incomplete-results).

### Autorización

**Propietario:** Administrador de integración para concesiones de aplicaciones y emisión de tokens; desarrollador de aplicaciones para encabezados de solicitud. Un autor no puede conceder acceso a la API administrativa.

1. Confirme el host regional correcto y la presencia del encabezado de autorización. No pegue un token en registros, direcciones URL de solicitudes compartidas ni capturas de pantalla.
2. Pida al administrador de integración que inspeccione la aplicación en **Aplicaciones**, sus permisos administrativos de lectura/escritura y la función efectiva del token. El selector de funciones de la referencia no cambia el token.
3. Confirme que el token pertenece a la cuenta deseada y no ha caducado ni se ha revocado. Obtenga un token válido a través del flujo de trabajo de OAuth aprobado cuando sea necesario.
4. Vuelva a intentar la solicitud autorizada correctamente. No sustituya un token de contexto de alumno o responsable por un token de contexto de administrador en estas seis operaciones.

No hay ninguna corrección de campos activos ni de la IU de autor para un token con formato incorrecto o caducado. Una concesión de aplicación es independiente de la función de responsable del usuario de destino.

### Faltan parámetros

**Propietario:** Desarrollador de aplicaciones. La confirmación del administrador solo es relevante para elegir el nombre del campo de almacenamiento, no para corregir una clave de consulta que falta.

1. Para la configuración, agregue `storeAttributeName` a la cadena de consulta con la ortografía exacta y un valor no vacío.
2. Pida al administrador que confirme ese valor en **Usuarios > Campos activos**. No lo reemplace por un ID de oficina o un nombre de perfil.
3. Proporcione `isMultiValued=true` o `isMultiValued=false` explícitamente para que coincida con el modo de campo deseado. La omisión se establece de forma predeterminada en true; no es un caso de parámetro ausente independiente.
4. Vuelva a enviar el POST de sólo consulta sin cuerpo y confirme el resultado de la configuración.

### Cuerpo de asignación

**Propietario:** Desarrollador de aplicaciones. Ninguna configuración de administrador o autor repara un JSON no válido o un ID de nivel superior que falta.

1. Para el POST o DELETE de asignaciones, envíe el ejemplo de JSON plano independiente desde la sección de extremos. Ambos métodos requieren un cuerpo.
2. Coloque el id. de oficina completo en el nivel superior `id`. Un cuerpo envuelto en `data`, o un identificador colocado solo en `attributes`, no proporciona ese valor de nivel superior.
3. Use `type=managedOffice` como se muestra, una cadena JSON para el ID y el `Content-Type` documentado. Elimine del cuerpo los campos de respuesta no relacionados.
4. Detectar el Id. real de la oficina mediante `GET /managedOffices`. El administrador puede confirmar la disponibilidad de Office después de corregir el formato, pero la comprobación de la interfaz de usuario no es una reparación de JSON.
5. Vuelva a intentarlo únicamente después de comprobar si una solicitud anterior ya ha creado o eliminado la asignación.

### Id. de oficina no válidos

**Propietario:** Desarrollador de aplicaciones para dar formato; Administrador para confirmar la oficina prevista.

1. Obtener identificadores de `GET /managedOffices` o `GET /users/{id}/managedOffices`. Mantenga el prefijo `managedOffice:` completo seguido de los dígitos devueltos.
2. No utilice un identificador numérico desnudo, un nombre de oficina, un identificador de usuario o un identificador de otro recurso. Elimine los espacios en blanco adicionales y mantenga las mayúsculas y minúsculas sin cambios.
3. Para `ids`, utilice identificadores de oficina separados por comas, sin entradas vacías o con formato incorrecto y con un máximo de 10 valores proporcionados.
4. Pida al administrador que confirme el campo de almacén y el valor previsto en **Usuarios > Campos activos** si no puede redescubrir la oficina.
5. Vuelva a enviar la solicitud corregida. Un Id. de oficina válido sintácticamente sigue necesitando la comprobación de disponibilidad de la cuenta que se muestra a continuación.

### Office no disponible

**Propietario:** Administrador para la configuración y los valores de los campos de almacenamiento; para seleccionar los ID de la misma cuenta. Los autores no pueden hacer que una oficina esté disponible.

1. Lea `GET /managedOffices` usando el mismo contexto de autorización y cuenta que la solicitud que no responde.
2. Confirme que se devuelve la oficina de destino. No confíe solo en un identificador guardado o en la lista de asignaciones histórica de un usuario.
3. Pida al administrador que compruebe **Usuarios > Campos activos**, el nombre del campo de almacén configurado, los valores aprobados y si la oficina relacionada sigue activa y disponible.
4. Coordine con el propietario de la importación o del conector si los valores de la tienda o las asociaciones de usuarios se administran en sentido ascendente. No cree una oficina parecida simplemente para reutilizar un ID antiguo.
5. Utilice un ID de oficina válido recién redescubierto o escale la discrepancia con los detalles de la solicitud censurada. Compruebe la asignación antes de volver a intentar una escritura.

### ID de usuario no válidos

**Propietario:** Desarrollador de aplicaciones para la selección de identificadores; Administrador para confirmar el usuario de destino deseado.

1. Detecte el destino hasta `GET /users` y use su cadena `data[index].id` en la ruta de acceso de la oficina de usuario.
2. No utilice una dirección de correo electrónico, `userUniqueId`, UUID binario, ID de oficina ni el ID ficticio de esta guía.
3. Lea `GET /users/{id}` para confirmar la persona y la cuenta previstas. Una lista de la oficina del usuario que devuelve una matriz vacía no es una comprobación de identidad.
4. Pida al administrador que inspeccione el destino en **Usuarios > Internos** antes de asignarlo o quitarlo. Siga el procedimiento de elegibilidad que se indica a continuación si el ID es válido pero se rechaza la escritura.
5. Reenviar con el ID numérico correcto de ALM. Los identificadores de ruta de acceso de asignación no válidos pueden aparecer como un error de solicitud genérico en lugar de `Invalid User IDs.`.

### Requisitos del usuario

**Propietario:** Administrador para el tipo de usuario, el estado y la cuenta; Administrador de integración para las subvenciones del autor de la llamada.

1. Confirme el destino a través de `GET /users/{id}` y compruebe que la solicitud utiliza la cuenta deseada.
2. Pida al administrador que inspeccione **Usuarios > Internos**. La asignación y eliminación requieren un usuario interno que no se elimine; no sustituir a un usuario externo.
3. Pida al administrador de integración que verifique el contexto de administración del llamador y la concesión de `admin:write` en **Aplicaciones**. La función de responsable del destino no es el permiso OAuth del llamador.
4. No asigne funciones adicionales como corrección especulativa. El estado del responsable existente no es necesario para una asignación elegible.
5. Compruebe la oficina y la asignación actual; a continuación, vuelva a intentarlo solo con un destino que cumpla los requisitos y una autorización correcta. Los autores no tienen ninguna modificación para estas comprobaciones.

### La asignación ya existe

**Propietario:** Desarrollador de aplicaciones para la reconciliación; Administrador para confirmar la relación de oficina-administración prevista.

1. Lea `GET /users/{id}/managedOffices` y localice la oficina mediante un identificador completo.
2. Si la asignación prevista está presente, trátela como el estado actual. No siga repitiendo el POST para obtener una respuesta diferente.
3. Pida al administrador que confirme el destino en **Usuarios > Internos** y la oficina deseada. Compruebe `GET /users/{id}` si el resultado de la función es importante.
4. Si se pretendía realizar una asignación diferente, corrija el ID de usuario o de oficina. No quite una asignación válida simplemente para volver a crearla.
5. Mantenga el resultado reconciliado con el registro de operaciones de la aplicación, especialmente después de que se agote el tiempo de espera o se vuelvan a intentar.

### La asignación no existe

**Propietario:** Desarrollador de aplicaciones para la reconciliación; Administrador para confirmar el destino de eliminación.

1. Lea `GET /users/{id}/managedOffices` con el mismo contexto de usuario y cuenta.
2. Si la oficina está ausente, es posible que la remoción ya se haya reflejado. No siga repitiendo el DELETE.
3. Redescubra la oficina y confirme el usuario de destino de forma independiente. Una oficina que falta y una asignación que falta son condiciones diferentes.
4. Pida al administrador que inspeccione **Usuarios > Internos** y las restantes responsabilidades de oficina/informes si la función de responsable sigue presente.
5. Reconciliar la asignación ausente o corregir los identificadores de destino. No agregue una asignación únicamente para que una solicitud de eliminación se realice correctamente.

### Demasiados identificadores

**Propietario:** Desarrollador de aplicaciones. Ninguna configuración de administrador o autor cambia el uso de lote publicado de esta solicitud.

1. Contar todos los valores separados por comas en `ids`. Los valores repetidos cuentan para el límite de 10 ID.
2. Divida la búsqueda en lotes de un máximo de 10 ID. Mantener sólo los identificadores de oficina completos descubiertos de las listas de oficina.
3. No defina los parámetros de paginación para estas pequeñas búsquedas. Una página de 100 registros no aumenta el límite del ID.
4. Si las oficinas seleccionadas no están claras, pida al administrador que confirme los valores deseados en **Usuarios > Campos activos**; no les pida que aumenten el límite de lotes.
5. Vuelva a intentar la búsqueda más pequeña y concilie los recursos devueltos por `(type, id)`.

### Valores de página

**Propietario:** Desarrollador de aplicaciones. Los errores de formato de página y tamaño de página no tienen corrección de campos activos ni de la interfaz de usuario del autor.

1. Envía desplazamientos de enteros no negativos y un tamaño de página positivo. Comience con `page[offset]=0` y `page[limit]=10`.
2. Para estas llamadas a listas limpias, utilice un tamaño de página no superior a 100. Evite cero, valores negativos, decimales y cadenas no numéricas.
3. Quitar parámetros `include` no declarados. Una inclusión no vacía reduce la validación del tamaño de página a 10 sin permitir la expansión.
4. No combine `ids` con parámetros de página. Para lecturas de miembros de oficina, avance desplazamiento explícitamente y no se basan en el siguiente enlace de la primera respuesta.
5. Vuelva a enviar la lectura corregida. Si los resultados siguen pareciendo incompletos, pida al administrador que compruebe la oficina o los datos del usuario; esa comprobación no repara valores de paginación no válidos.

### Ordenación y selección de campos

**Propietario:** Desarrollador de aplicaciones. La participación del administrador se limita a confirmar los datos o los nombres de los campos activos, no habilitando los valores de ordenación arbitrarios.

1. Para las dos listas de Office, use sólo `id` o `-id`. Mantener `sort=id` durante una digitalización.
2. Quitar un parámetro de ordenación de `GET /managedOffices/{id}/users`; no se publica allí.
3. No solicite la ordenación de nombre o puntuación de recomendación en estas operaciones. Las páginas descendentes de la oficina del usuario no son un escaneo descendente global confiable.
4. Elimine los datos adicionales de selección de campos de una solicitud de familia que haya fallado y repita el ejemplo limpio. Si una integración existente añade una selección de campo en otro lugar, compruebe que el punto final y el modelo compatibles no adivinen los nombres de campo.
5. Pida al administrador que confirme los valores reales en **Usuarios > Campos activos** solo si los datos necesitan aclaración. Los autores no pueden habilitar una ordenación no admitida ni corregir una clave de campo con formato incorrecto.

### Error de configuración

**Propietario:** Administrador para la configuración de campos y de almacenes existentes; Administrador de integración para las subvenciones del autor de la llamada; desarrollador de aplicaciones para valores de consulta explícitos.

1. Compruebe `storeAttributeName` y proporcione explícitamente el valor `isMultiValued` deseado. Mantener la consulta de llamada sólo sin cuerpo.
2. Pida al administrador que inspeccione **Usuarios > Campos activos** y compare el modo de valor único o de valor múltiple del campo existente. No intente realizar una conversión de modo mediante esta operación.
3. Confirme si ya hay configurado otro campo de almacén. Esta solicitud no reemplaza un nombre de campo configurado diferente; la reutilización de un campo existente compatible es un caso diferente.
4. Revise la capacidad de los campos multivalor adicionales y coordine con el propietario de importación o conector existente. No elimine campos o configuraciones como una acción de recuperación especulativa.
5. Pida al administrador de integración que confirme el contexto del administrador y `admin:write` en **Aplicaciones** si la autorización está en duda.
6. Vuelva a comprobar la configuración actual antes de volver a escribir. Si el error genérico persiste con una configuración compatible, póngase en contacto con el servicio de asistencia de Adobe Learning Manager para obtener detalles de la solicitud, el estado y la respuesta censurados.

Un error de configuración genérica no establece qué configuración falló. Un autor no puede reemplazar la configuración, convertir un campo ni proporcionar los permisos de OAuth que faltan.

### Formato de solicitud

**Propietario:** Desarrollador de aplicaciones. La participación del administrador de integración es adecuada para las comprobaciones de autorización, no como corrección de la interfaz de usuario para la sintaxis.

1. Compare el método y la ruta con la matriz de seis operaciones. Incluya la ruta de acceso base correcta de `/primeapi/v2` y el host regional de la cuenta deseada.
2. Envíe el encabezado `Accept` documentado. Para el POST y el DELETE de asignación, envíe el JSON `Content-Type` documentado y un cuerpo de JSON plano legible.
3. Para la configuración, envíe los parámetros de consulta con nombre y sin cuerpo. Use booleano `true` o `false` deliberadamente y use identificadores de usuario numéricos de ALM en las rutas de asignación.
4. Quite parámetros de consulta no declarados y campos JSON no relacionados. Corrija los problemas de formato antes de solicitar a un administrador que cambie la configuración de la cuenta.
5. Si la solicitud de limpieza sigue fallando, solicite al administrador de integración que confirme la función, los permisos y la cuenta de la aplicación. Pida al administrador que confirme los datos de destino solo cuando el error indique que el usuario cumple los requisitos de Office o Usuario. Conserva los detalles censurados para la asistencia técnica.

### Errores limitantes y transitorios de velocidad

**Propietario:** Desarrollador de aplicaciones para el espaciado de solicitudes; Administrador de integración para coordinar el tráfico de aplicaciones. No hay ninguna configuración de autor o campos activos que repare una solicitud limitada individual.

1. En HTTP 429, inspeccione `Retry-After` y ponga en pausa las solicitudes para el intervalo indicado cuando se proporcione. Las respuestas de límite de tasa pueden diferir del ejemplo de error del recurso.
2. Inspect `x-rate-limit` y `x-burst` cuando se devuelven. No copie una cuota de muestra de otra API ni interprete una declaración numérica ausente como uso ilimitado.
3. Reduzca la concurrencia y utilice reintentos limitados para obtener errores de lectura adecuados. Coordinar el tráfico compartido con el administrador de integración y otras aplicaciones.
4. Antes de volver a intentar una asignación o eliminación después de un error transitorio o tiempo de espera, lea la relación. El cambio previsto ya puede estar presente incluso cuando no se recibió la respuesta original.
5. Para los errores persistentes del servicio, detenga los reintentos automáticos y póngase en contacto con el soporte técnico con el método censurado, la ruta, el estado y los detalles de respuesta. No envíe tokens ni datos personales como material de solución de problemas.

### Resultados vacíos o incompletos

**Propietario:** Desarrollador de aplicaciones para validación de digitalizaciones; Administrador de configuración de oficina y datos de usuario; propietario de importación o conector para cambios ascendentes.

1. Repita el proceso de lectura limpia de la primera página con la misma cuenta, función y tamaño de página positivo. Quite filtros y parámetros no declarados al investigar una lista vacía inesperada.
2. Para obtener una lista de oficinas, pida al administrador que compruebe **Usuarios > Campos activos**, el campo de almacén configurado y los valores de oficina aprobados. Se puede configurar un campo antes de que estén disponibles las oficinas designadas.
3. Para una lista de oficina de usuario, confirme el usuario por separado a través de `GET /users/{id}` y **Usuarios > Internos**. Una lista de asignaciones vacía no es una prueba de que el usuario existe o es elegible.
4. Para los miembros de Office, no utilice una primera página que falta `links.next` como señal de finalización. Compruebe la progresión de desplazamiento explícita, los estados de usuario reales y cualquier metadato que indique una carga parcial.
5. Coordine los cambios de la suscripción con el propietario principal. Registre duplicados, digitalizaciones interrumpidas y recursos no resueltos en lugar de tratar de forma silenciosa los resultados parciales como una exportación completa.
6. Después de una escritura, utilice comprobaciones de lectura devuelta limitada antes de repetir la operación. Provocar una discrepancia persistente después de confirmar la cuenta, los ID, la configuración y la relación deseada.

## Crear flujos de trabajo comunes

### Configurar, descubrir y asignar

1. El administrador de integración registra la aplicación y organiza los permisos administrativos de lectura y escritura necesarios.
2. El administrador selecciona el modo de nombre y valor del campo de almacenamiento en **Usuarios > Campos activos** y confirma la propiedad de sus valores y asociaciones de usuarios.
3. Envíe el POST de configuración de solo consulta con el nombre de campo deseado y el modo de valor explícito. Controlar la respuesta 204 vacía.
4. Establece valores de almacenamiento y asociaciones de usuarios aprobados a través de la interfaz de usuario admitida o del flujo de trabajo de importación propietario. Lee `GET /managedOffices` para descubrir los ID de oficina reales.
5. Lea `GET /users` y `GET /users/{id}` para seleccionar un usuario interno elegible. Lea sus oficinas administradas actuales antes de asignar otra.
6. Envíe el POST de asignación con el ID de usuario de ruta y el ID de oficina de cuerpo plano. Controle la respuesta 201 vacía y, a continuación, confirme la asignación de Office y las funciones de usuario.

No cree un Id. de oficina combinando un nombre de campo y un nombre de oficina. Las respuestas de configuración y asignación no proporcionan un nuevo ID para extraer.

### Crear un informe de Office-Member

1. Descubre las oficinas a través de `GET /managedOffices` y conserva el ID y el nombre completos de cada recurso.
2. Lea `GET /managedOffices/{id}/users` para cada oficina seleccionada mediante desplazamientos explícitos y un tamaño de página positivo fijo.
3. Conservar los estados de usuario reales devueltos y aplicar las reglas de elegibilidad del informe fuera de la solicitud; esta operación no tiene ningún filtro de estado de usuario publicado.
4. Resuelva detalles de usuario adicionales a través de `GET /users/{id}` solo cuando sea necesario. Utilice sus relaciones publicadas y mantenga los datos personales con el propósito de generación de informes aprobado.
5. Elimine registros duplicados por identidad de recurso, tenga en cuenta los cambios de la suscripción y marque las digitalizaciones interrumpidas o parciales en el flujo de trabajo de informes de la aplicación.

Este flujo de trabajo no reemplaza una exportación de usuario de cuenta completa ni prueba que todos los usuarios de la lista cumplen los requisitos para la asignación de Office Manager.

### Eliminar o transferir una responsabilidad de gestión de la oficina

1. Lea las oficinas administradas del usuario actual y confirme la oficina que desea quitar.
2. Si otra persona debe asumir la responsabilidad, descubra y confirme el ID, la cuenta y la idoneidad de ese usuario por separado.
3. Pida al administrador que decida el orden de asignación deseado y evalúe los efectos de la función de responsable. Agregar a un usuario y quitar de otro son solicitudes independientes, no una transferencia atómica.
4. Realice cada tarea o eliminación aprobada con el cuerpo plano JSON adecuado. Confirme el resultado después de cada solicitud antes de continuar.
5. Lea las oficinas y funciones restantes de los usuarios. Reconciliar cualquier tiempo de espera o resultado parcial antes de reintentar.

Este flujo de trabajo no mueve el abono a Office ni los informes directos.

## Preguntas frecuentes

**¿Puede un alumno enumerar sus propias oficinas administradas?**
No mediante estas seis operaciones. Requieren contexto de administrador y la concesión administrativa de OAuth correspondiente, incluso cuando el Id. de ruta sea el Id. propio del llamador.

**¿Un token de administrador es intercambiable con un token de alumno?**
No. Los ámbitos son concesiones de OAuth, no funciones de cuenta, y el administrador no es un superconjunto universal de alumnos en las API de ALM. Utilice la función efectiva y las subvenciones publicadas para cada operación.

**¿La configuración crea cada oficina?**
No. Configura el campo de almacén de la cuenta. Establezca los valores aprobados y las asociaciones de usuarios a través del flujo de trabajo de configuración o importación compatible y, a continuación, descubra las oficinas resultantes a través de `GET /managedOffices`.

**¿Por qué un cuerpo de asignación es diferente de un cuerpo de API de usuario?**
El POST y el DELETE de la asignación utilizan `id` y `type` de nivel superior. No los ajuste en `data` ni copie el cuerpo de creación/actualización de una API de usuario.

**¿Elimina el DELETE todas las oficinas administradas?**
No. El órgano JSON requerido selecciona una tarea de administración de oficina. No elimina la oficina ni borra la configuración de la cuenta.

**¿Necesita el destino la función de administrador antes de la asignación?**
No se requiere ninguna función de responsable para un destino interno no eliminado elegible. La asignación puede conceder la función; compruébalo después. El llamador todavía necesita contexto de administrador y `admin:write`.

**¿Es suficiente una respuesta 201 o 204 para marcar el cambio como completado?**
No. Controle la respuesta vacía con normalidad y lea las oficinas administradas del usuario de destino posteriormente. Compruebe las funciones de usuario por separado cuando el efecto de función sea importante.

**¿Puedo usar un cursor guardado como mi siguiente punto de comprobación de sincronización?**
Esta familia no publica la paginación del cursor. Un cursor devuelto por una API compatible es una continuación de su secuencia de solicitudes, no un punto de comprobación de sincronización duradero ni una fuente de eliminación.

**¿Puedo ampliar usuarios o responsables de oficina con include?**
No se publica ningún parámetro de inclusión en estas seis operaciones. Use la lectura de usuario de oficina independiente para miembros y la lectura de detalles de API de usuario auxiliar para la expansión permitida de `manager` y `account`.

**¿Una lista 200 vacía prueba que la oficina o el usuario son válidos?**
No. Compruebe la oficina con `GET /managedOffices`, confirme el usuario con `GET /users/{id}` y compruebe la configuración pertinente de la IU de administración. Las listas filtradas vacías y las comprobaciones de identidad sirven para diferentes fines.

**¿Qué debo hacer si la referencia de API muestra un estado de éxito diferente?**
Manipular la configuración como 204, la asignación como 201 y la eliminación como 204, con cuerpos vacíos. No espere que se muestre el objeto de respuesta de la oficina administrada para esas escrituras en la referencia. Utilice los pasos de confirmación del punto final.

## Recursos adicionales

- [Adobe Learning Manager Developer Manual](https://experienceleague.adobe.com/es/docs/learning-manager/using/integration/developer-manual)
- [API de Office administradas en la referencia de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/#!/managed_office)
- [Referencia de la API US Swagger](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [Referencia de la API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [Referencia de API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [Referencia de la API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Configurar campos activos](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/user-management/active-fields)
- [Añadir usuarios y administrar funciones de usuario](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/user-management/add-users-user-groups)

Utilice la referencia de API para la región de su cuenta, pruebe los cambios con datos de prueba aprobados y confirme las oficinas y funciones resultantes antes de aplicar el flujo de trabajo a los usuarios de producción.
