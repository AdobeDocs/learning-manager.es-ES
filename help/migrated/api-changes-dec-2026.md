---
description: Aprenda a utilizar la configuración de suscripción del tablero y las API de suscriptores para configurar los mensajes de correo electrónico de resumen y administrar suscriptores del tablero
jcr-language: en_us
title: Cambios en la API en noviembre de 2026
exl-id: 9b2d3856-810c-4352-bf18-667f698d4d70
source-git-commit: 030a9e5a75f26d10140d086ec7f00c293fe68641
workflow-type: tm+mt
source-wordcount: '9743'
ht-degree: 4%
---

# Cambios en la API en diciembre de 2026

## API para notificaciones del instructor del foro de debate {#api-discussion-board-instructors}

En este artículo se describen las nuevas API compatibles con las notificaciones del instructor del foro de debate. Utilícelos para suscribir instructores y responsables de cohorte a paneles de debate y para controlar qué actividad aparece en los mensajes de correo electrónico de resumen.

### Secuencia de API {#api-sequence}

Las API se dividen en dos grupos. La API `boardSubscriptionSettings` funciona en el nivel de cuenta. La API de suscriptores funciona a nivel de tablero. Utilice las API en esta secuencia:

| Paso | API | Propósito | Ámbito |
|---|---|---|---|
| 1 | [`POST /boardSubscriptionSettings`](#api-create-settings) | Establezca la configuración de nivel de cuenta. | `admin:write` |
| 2 | [`PATCH /boardSubscriptionSettings`](#api-update-settings) | Actualice la configuración de nivel de cuenta. | `admin:write` |
| 3 | [`GET /boardSubscriptionSettings`](#api-get-settings) | Recupere la configuración de nivel de cuenta. | `admin:read` |
| 4 | [`GET /boards/{id}/subscribers`](#api-get-subscribers) | Obtener la lista de usuarios suscritos a un tablero. | `admin:read` |
| 5 | [`POST /boards/{id}/subscribers`](#api-subscribe-users) | Suscribir usuarios a un tablero. | `admin:write` |
| 6 | [`DELETE /boards/{id}/subscribers/{userId}`](#api-unsubscribe-user) | Cancelar la suscripción de un usuario a un tablero. | `admin:write` |

### Autenticación y permisos

Cualquiera que se autentique con OAuth y tenga los ámbitos `admin:read` y `admin:write` puede llamar a estas API. Las API utilizan los siguientes ámbitos de OAuth:

* `admin:read`: Enumerar suscriptores y leer la configuración de notificaciones (`GET` solicitudes).
* `admin:write`: Cree o cambie la configuración de notificaciones y agregue o quite suscriptores (`POST`, `PATCH` y `DELETE` solicitudes).

>[!NOTE]
>
>El acceso al tablero se vuelve a comprobar cuando se envía una notificación. Si un suscriptor pierde el acceso a un tablero, se omite la entrega para ese tablero, pero se mantiene la suscripción. La entrega se reanuda si vuelve el acceso.

### Límites y consideraciones

* El número de suscriptores que se pueden añadir está limitado.
* El resumen se envía como un único correo electrónico sin paginación y el cuerpo del mensaje tiene un límite de tamaño. En el caso de los tableros con mucha actividad, elige una frecuencia de resumen que permita gestionar cada correo electrónico, como cada 6 horas.
* Los vínculos de resumen solo abren la publicación, el comentario o la respuesta para los usuarios que han iniciado sesión.

## API para crear configuraciones de nivel de cuenta {#api-create-settings}

### Propósito de la API {#purpose-create-settings}

Utilice esta API para establecer la configuración de nivel de cuenta para las notificaciones de suscripción de tablero por primera vez. La configuración controla cómo se generan los resúmenes de notificación en toda la cuenta:

* Qué eventos del panel de discusión generan notificaciones.
* Frecuencia con la que se envían los mensajes de resumen.
* Si se incluyen las publicaciones, los comentarios, las respuestas y los votos.

Para cambiar la configuración posteriormente, use [`PATCH /boardSubscriptionSettings`](#api-update-settings).

### Punto final {#endpoint-create-settings}

```http
POST /primeapi/v2/boardSubscriptionSettings
```

| Propiedad | Valor |
|---|---|
| Ámbito | `admin:write` |
| Formato de solicitud | `application/vnd.api+json;charset=UTF-8` |
| Formato de respuesta | `application/vnd.api+json;charset=UTF-8` |

### Cuerpo de la solicitud {#request-body-create-settings}

Enviar la configuración como atributos de un recurso `boardSubscriptionSettings`.

| Campo | Tipo | Descripción |
|---|---|---|
| `notifyNewPost` | booleano | Si se notifica a los suscriptores cuando se agrega una nueva publicación a un tablero. |
| `notifyComment` | booleano | Si se notifica a los suscriptores cuando se agrega un comentario a una publicación. |
| `notifyReply` | booleano | Si se notifica a los suscriptores cuando se agrega una respuesta a un comentario. |
| `digestFrequencyHours` | entero | Con qué frecuencia, en horas, se envía el correo electrónico de resumen. Los valores válidos están comprendidos entre 1 y 168 (una semana). Por ejemplo, 24 envía un resumen diario y 168 envía un resumen semanal. |

### Ejemplo de solicitud {#example-request-create-settings}

```bash
curl -X POST \
--header 'Content-Type: application/vnd.api+json;charset=UTF-8' \
--header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
-d '{
  "data": {
    "type": "boardSubscriptionSettings",
    "attributes": {
      "notifyNewPost": true,
      "notifyComment": true,
      "notifyReply": true,
      "digestFrequencyHours": 24
    }
  }
}' \
'https://learningmanager.adobe.com/primeapi/v2/boardSubscriptionSettings'
```

### Ejemplo de respuesta - 201 Creado {#example-response-create-settings}

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/boardSubscriptionSettings"
  },
  "data": {
    "id": "1010",
    "type": "boardSubscriptionSettings",
    "attributes": {
      "digestFrequencyHours": 24,
      "notifyComment": true,
      "notifyNewPost": true,
      "notifyReply": true
    }
  }
}
```

### Códigos de respuesta {#response-codes-create-settings}

| Estado | Significado |
|---|---|
| 201 | La solicitud se realizó correctamente. Se creó la configuración de nivel de cuenta. |
| 400 | Error de solicitud erróneo genérico. |
| 401 | A la solicitud le faltan credenciales válidas o el acceso se denegó debido a credenciales no válidas. |

## API para actualizar la configuración de nivel de cuenta {#api-update-settings}

### Propósito de la API {#purpose-update-settings}

Use esta API para actualizar la configuración de nivel de cuenta que creó con [`POST /boardSubscriptionSettings`](#api-create-settings). Por ejemplo, cambie la frecuencia de resumen o active o desactive un tipo de evento.

### Punto final {#endpoint-update-settings}

```http
PATCH /primeapi/v2/boardSubscriptionSettings
```

| Propiedad | Valor |
|---|---|
| Ámbito | `admin:write` |
| Formato de solicitud | `application/vnd.api+json;charset=UTF-8` |
| Formato de respuesta | `application/vnd.api+json;charset=UTF-8` |

### Cuerpo de la solicitud {#request-body-update-settings}

Envíe los atributos que desee cambiar, en el mismo formato que la API de creación: `notifyNewPost`, `notifyComment`, `notifyReply` y `digestFrequencyHours`. Los atributos que no se envían mantienen sus valores actuales. Para obtener la descripción de cada atributo, consulte [API para crear la configuración de nivel de cuenta](#api-create-settings).

### Ejemplo de solicitud {#example-request-update-settings}

```bash
curl -X PATCH \
--header 'Content-Type: application/vnd.api+json;charset=UTF-8' \
--header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
-d '{
  "data": {
    "type": "boardSubscriptionSettings",
    "attributes": {
      "notifyReply": true,
      "digestFrequencyHours": 12
    }
  }
}' \
'https://learningmanager.adobe.com/primeapi/v2/boardSubscriptionSettings'
```

### Ejemplo de respuesta - 200 OK {#example-response-update-settings}

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/boardSubscriptionSettings"
  },
  "data": {
    "id": "1010",
    "type": "boardSubscriptionSettings",
    "attributes": {
      "digestFrequencyHours": 12,
      "notifyComment": true,
      "notifyNewPost": true,
      "notifyReply": true
    }
  }
}
```

### Códigos de respuesta {#response-codes-update-settings}

| Estado | Significado |
|---|---|
| 200 | La solicitud se realizó correctamente. Se actualizó la configuración de nivel de cuenta y la respuesta contiene la configuración actual. |
| 400 | Error de solicitud erróneo genérico. |
| 401 | A la solicitud le faltan credenciales válidas o el acceso se denegó debido a credenciales no válidas. |

## API para recuperar la configuración de nivel de cuenta {#api-get-settings}

### Propósito de la API {#purpose-get-settings}

Cuando los usuarios se suscriben a un tablero, Adobe Learning Manager puede notificarles sobre la actividad en ese tablero mediante mensajes de correo electrónico de resumen. La configuración de nivel de cuenta determina qué tipos de actividad activan una notificación y con qué frecuencia se envía el resumen.

Esta API le permite recuperar dicha configuración. Utilícelo para mostrar la configuración de notificación actual en la aplicación o para comprobar la configuración antes de generar características que dependan de ella.

### Punto final {#endpoint-get-settings}

```http
GET /primeapi/v2/boardSubscriptionSettings
```

| Propiedad | Valor |
|---|---|
| Ámbito | `admin:read` |
| Formato de respuesta | `application/vnd.api+json;charset=UTF-8` |

### Ejemplo de solicitud {#example-request-get-settings}

```bash
curl -X GET \
--header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
'https://learningmanager.adobe.com/primeapi/v2/boardSubscriptionSettings'
```

### Ejemplo de respuesta - 200 OK {#example-response-get-settings}

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/boardSubscriptionSettings"
  },
  "data": {
    "id": "1010",
    "type": "boardSubscriptionSettings",
    "attributes": {
      "digestFrequencyHours": 24,
      "notifyComment": true,
      "notifyNewPost": true,
      "notifyReply": true
    }
  }
}
```

### Esquema de recursos {#resource-schema-get-settings}

**`boardSubscriptionSettings`atributos**

| Campo | Tipo | Descripción |
|---|---|---|
| `notifyNewPost` | booleano | Si se notifica a los suscriptores cuando se agrega una nueva publicación a un tablero. |
| `notifyComment` | booleano | Si se notifica a los suscriptores cuando se agrega un comentario a una publicación. |
| `notifyReply` | booleano | Si se notifica a los suscriptores cuando se agrega una respuesta a un comentario. |
| `digestFrequencyHours` | entero | Con qué frecuencia, en horas, se envía el correo electrónico de resumen. Los valores válidos están comprendidos entre 1 y 168 (una semana). Utilice este valor para indicar a los usuarios la frecuencia con la que deben recibir el correo electrónico de resumen. Por ejemplo, mostrar &quot;Daily&quot; cuando el valor es 24 y &quot;Weekly&quot; cuando el valor es 168. |

### Códigos de respuesta {#response-codes-get-settings}

| Estado | Significado |
|---|---|
| 200 | La solicitud se realizó correctamente. La respuesta contiene la configuración de suscripción de tablero a nivel de cuenta. |
| 400 | Error de solicitud erróneo genérico. |
| 401 | A la solicitud le faltan credenciales válidas o el acceso se denegó debido a credenciales no válidas. |

### Utilice esta API en su integración {#integration-get-settings}

Un caso de uso común es una pantalla de preferencias de notificación que muestra cómo se configuran los correos electrónicos de suscripción al tablero para la cuenta.

1. Cuando se cargue la pantalla de preferencias de notificación de la aplicación, llame a `GET /boardSubscriptionSettings`.
1. Muestra qué tipos de actividad activan una notificación y con qué frecuencia se envía el correo electrónico de resumen, utilizando los valores de la respuesta.

## API para recuperar suscriptores del tablero {#api-get-subscribers}

### Propósito de la API {#purpose-get-subscribers}

Recuperar la lista de usuarios que están suscritos a un tablero específico. A los usuarios que estén suscritos a un tablero se les notificará la nueva actividad en él. Esta API devuelve los usuarios que están actualmente suscritos a un tablero determinado, junto con detalles sobre cuándo y por quién se creó cada suscripción.

Utilice esta API para mostrar una lista de suscriptores en la aplicación, para auditar quién recibe las actualizaciones de una tarjeta o para sincronizar los datos de suscripción de la tarjeta con un sistema externo.

La respuesta está paginada. Use los parámetros de consulta `page[offset]` y `page[limit]` para desplazarse por las listas de suscriptores grandes. Los datos devueltos están sujetos a los permisos del usuario que realiza la llamada en el tablero solicitado.

### Punto final {#endpoint-get-subscribers}

```http
GET /primeapi/v2/boards/{id}/subscribers
```

| Propiedad | Valor |
|---|---|
| Ámbito | `admin:read` |
| Formato de respuesta | `application/vnd.api+json;charset=UTF-8` |

### Parámetros {#parameters-get-subscribers}

| Parámetro | En | Obligatorio | Predeterminado | Descripción |
|---|---|---|---|---|
| `id` | path | Sí | N/D | El ID del tablero cuyos suscriptores desea recuperar. El acceso está sujeto a los permisos del autor de la llamada en el tablero. |
| `page[offset]` | consulta | No | 0 | Posición inicial de los registros que se van a devolver. |
| `page[limit]` | consulta | No | 10 | Número de suscriptores que se van a devolver por página. El valor máximo permitido es 200. |

### Ejemplo de solicitud {#example-request-get-subscribers}

```bash
curl -X GET \
--header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
'https://learningmanager.adobe.com/primeapi/v2/boards/1234/subscribers?page[offset]=0&page[limit]=50'
```

### Ejemplo de respuesta - 200 OK {#example-response-get-subscribers}

```json
{
  "data": [
    {
      "id": "1234:5678",
      "type": "boardSubscriber",
      "attributes": {
        "boardId": 1234,
        "dateSubscribed": 1757000000000,
        "subscribedByUserId": 5678,
        "user": {
          "id": "5678",
          "name": "Jane Doe",
          "email": "jane.doe@example.com",
          "avatarUrl": "https://example.com/avatars/5678.png",
          "bio": "Learning enthusiast",
          "contentLocale": "en-US",
          "uiLocale": "en-US",
          "timeZoneCode": "PST",
          "userType": "INTERNAL",
          "state": "ACTIVE",
          "profile": "Learner",
          "roles": ["Learner"],
          "gamificationEnabled": true,
          "pointsEarned": 120,
          "pointsRedeemed": 20,
          "enrollOnClick": true,
          "preferredResolution": "720p",
          "lastLoginDate": "2026-09-23T18:12:04.000Z"
        }
      }
    }
  ]
}
```

### Esquema de recursos {#resource-schema-get-subscribers}

La respuesta incluye un nuevo recurso, `boardSubscriber`. Sus atributos incluyen `boardId`, `dateSubscribed`, `subscribedByUserId` y `user`. El objeto de usuario incrustado tiene información del suscriptor, como el ID de usuario, el nombre, el correo electrónico, el perfil, las funciones y otros metadatos de usuario.

**`boardSubscriber`atributos**

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | cadena | ID de suscripción opaco. |
| `type` | cadena | Tipo de recurso. |
| `boardId` | Días | ID del tablero al que está suscrito el usuario. |
| `dateSubscribed` | Días | Marca de tiempo del momento en que el usuario se suscribió al tablero. |
| `subscribedByUserId` | Días | ID del usuario que creó la suscripción. |
| `user` | objeto | Detalles del usuario suscrito (incrustado, consulte a continuación). |

**`user`(incrustado, dentro de un suscriptor)**

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | cadena | ID de usuario opaco. |
| `name` | cadena | Nombre para mostrar del usuario. |
| `email` | cadena | Dirección de correo electrónico del usuario. |
| `avatarUrl` | cadena | URL de la imagen de perfil del usuario. |
| `bio` | cadena | Breve biografía del usuario. |
| `binUserId` | cadena | Identificador interno del usuario. |
| `userUniqueId` | cadena | Identificador único del usuario en la cuenta. |
| `userType` | cadena | Tipo de usuario, por ejemplo, interno o externo. |
| `state` | cadena | Estado actual de la cuenta de usuario. |
| `profile` | cadena | Perfil asignado al usuario. |
| `roles` | conjunto de cadenas | Funciones desempeñadas por el usuario. |
| `contentLocale` | cadena | Configuración regional en la que el usuario prefiere ver el contenido. |
| `uiLocale` | cadena | Configuración regional utilizada para la interfaz de usuario. |
| `timeZoneCode` | cadena | Zona horaria configurada para el usuario. |
| `preferredResolution` | cadena | Resolución de vídeo preferida del usuario. |
| `enrollOnClick` | booleano | Si el usuario se inscribe automáticamente al seleccionar un objeto de aprendizaje. |
| `gamificationEnabled` | booleano | Si la interacción está activada para el usuario. |
| `pointsEarned` | Días | Total de puntos de interacción obtenidos por el usuario. |
| `pointsRedeemed` | Días | Puntos de interacción totales canjeados por el usuario. |
| `lastLoginDate` | cadena | Fecha y hora del inicio de sesión más reciente del usuario. |
| `fields` | objeto | Campos de usuario personalizados y sus valores. |
| `metadata` | objeto | Metadatos adicionales asociados al usuario. |

### Códigos de respuesta {#response-codes-get-subscribers}

| Estado | Significado |
|---|---|
| 200 | La solicitud se realizó correctamente. La respuesta contiene los suscriptores de la junta. |
| 400 | Error de solicitud erróneo genérico. Por ejemplo, el ID del tablero o un valor de paginación no están bien formados. |
| 401 | A la solicitud le faltan credenciales válidas o el acceso se denegó debido a credenciales no válidas. |

### Utilice esta API en su integración {#integration-get-subscribers}

Un caso de uso común es una vista de administrador o moderador que muestra a todos los usuarios que reciben actualizaciones de un tablero.

1. Cuando se cargue la vista, llame a este extremo con el Id. de placa y un valor `page[limit]` adecuado para su diseño (hasta 200).
1. Mostrar los valores `user.name`, `user.email` y `dateSubscribed` de cada suscriptor.
1. Si el número de registros devuelto es igual a `page[limit]`, puede haber más suscriptores. Vuelva a llamar al extremo, aumentando `page[offset]` por el tamaño de página, hasta que una página devuelva menos registros de los solicitados.

## API para suscribir usuarios a un tablero {#api-subscribe-users}

### Propósito de la API {#purpose-subscribe-users}

Suscribir uno o más usuarios a un panel de discusión para que reciban mensajes de correo electrónico de resumen sobre él. Identifique a los usuarios por ID de usuario, por dirección de correo electrónico (se resuelven en ID de usuario dentro de la cuenta), o por ambos conceptos. Puede añadir varios usuarios en una sola solicitud. Consulte [Suscripciones en bloque](#bulk-subscriptions).

### Punto final {#endpoint-subscribe-users}

```http
POST /primeapi/v2/boards/{id}/subscribers
```

| Propiedad | Valor |
|---|---|
| Ámbito | `admin:write` |
| Formato de solicitud | `application/vnd.api+json;charset=UTF-8` |
| Formato de respuesta | `application/vnd.api+json;charset=UTF-8` |

### Parámetros {#parameters-subscribe-users}

| Parámetro | En | Obligatorio | Descripción |
|---|---|---|---|
| `id` | path | Sí | El ID del tablero al que suscribir usuarios. |

### Cuerpo de la solicitud {#request-body-subscribe-users}

Enviar los usuarios como atributos de un recurso `boardSubscriberBulkRequest`. Se requiere al menos uno de `userIds` o `emails`.

| Campo | Tipo | Descripción |
|---|---|---|
| `data.attributes.userIds` | conjunto de números | Los ID de los usuarios que se van a suscribir. |
| `data.attributes.emails` | conjunto de cadenas | Las direcciones de correo electrónico de los usuarios que se van a suscribir. Cada dirección se resuelve en un ID de usuario dentro de la cuenta. |

### Ejemplo de solicitud {#example-request-subscribe-users}

```bash
curl -X POST \
--header 'Content-Type: application/vnd.api+json;charset=UTF-8' \
--header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
-d '{
  "data": {
    "type": "boardSubscriberBulkRequest",
    "attributes": {
      "userIds": [
        1234,
        5678
      ],
      "emails": [
        "abc@xyz.com"
      ]
    }
  }
}' \
'https://learningmanager.adobe.com/primeapi/v2/boards/1010/subscribers'
```

### Ejemplo de respuesta - 207 Multi-Status {#example-response-subscribe-users}

```json
{
  "added": [
    {
      "userId": "12345",
      "status": "SUCCESS"
    }
  ],
  "failed": [
    {
      "userId": "78910",
      "errorCode": "NO_BOARD_ACCESS"
    }
  ]
}
```

**Atributos de respuesta**

| Campo | Tipo | Descripción |
|---|---|---|
| `added` | matriz | Los usuarios que estaban suscritos. Cada entrada tiene `userId` y `status`. Los usuarios que ya estaban suscritos también se notifican aquí como exitosos. |
| `failed` | matriz | Los usuarios que no se pudieron suscribir. Cada entrada tiene `userId` y `errorCode`, por ejemplo `NO_BOARD_ACCESS`. |

### Códigos de respuesta {#response-codes-subscribe-users}

| Estado | Significado |
|---|---|
| 207 | Multi-Status. Se procesó la solicitud y la respuesta muestra el resultado de cada usuario en `added` y `failed`. |
| 400 | Error de solicitud erróneo genérico. |
| 401 | A la solicitud le faltan credenciales válidas o el acceso se denegó debido a credenciales no válidas. |
| 404 | No se encontró el recurso solicitado, como el tablero. |
| 409 | El tablero está inactivo, eliminado o retirado, por lo que se rechaza toda la solicitud. |

### Suscripciones en bloque {#bulk-subscriptions}

Utilizar la suscripción en bloque para agregar varios usuarios a un panel de discusión en una sola solicitud. La suscripción en bloque ayuda a reducir el número de llamadas de API que necesita para administrar suscriptores. Resulta útil cuando:

* Un instructor gestiona varias cohortes.
* Un administrador de cohorte necesita tener acceso a muchos paneles de discusión.
* Un sistema externo sincroniza las suscripciones de placa en lote.
* Es necesario suscribirse a varios instructores durante la creación de la cohorte.

#### Añadir comportamiento en bloque

Una solicitud en bloque puede contener identificadores de usuario, direcciones de correo electrónico o una combinación de ambos. Cada usuario se procesa de forma independiente.

#### Comportamiento idempotente

La adición en bloque es idempotente. Si un usuario ya está suscrito al tablero, la solicitud se realiza correctamente, no se crea ninguna suscripción duplicada y la suscripción existente permanece sin cambios. Esto permite a los clientes reintentar las solicitudes de forma segura.

#### Éxito parcial

Algunos usuarios pueden suscribirse, mientras que otros no superan la validación. La operación no falla porque uno o más usuarios no son válidos.

| Caso | Resultado |
|---|---|
| El usuario existe y tiene acceso al tablero | Correcto |
| El usuario ya está suscrito | Correcto |
| El usuario no tiene acceso al tablero | Error (`NO_BOARD_ACCESS`) |
| El usuario no existe | Fracaso |
| El usuario está inactivo | Fracaso |
| El usuario se ha eliminado | Fracaso |

#### Formato de respuesta

La suscripción en bloque devuelve HTTP 207 Multi-Status con un resultado `added` y un resultado `failed` para cada usuario, como en el [ejemplo de respuesta](#example-response-subscribe-users).

#### Errores de validación comunes

* **El usuario no tiene acceso al tablero.** Si un usuario no tiene visibilidad del tablero, se devuelve `NO_BOARD_ACCESS` para ese usuario. Los demás usuarios se seguirán procesando normalmente.
* **El tablero está inactivo, eliminado o retirado.** Si el tablero no cumple los requisitos para suscripciones, la solicitud se rechaza con Conflicto HTTP 409.
* **El usuario no es válido.** Si una cuenta de usuario no existe, está inactiva o se eliminó, la operación devuelve una entrada de error para ese usuario.

## API para cancelar la suscripción de un usuario de un tablero {#api-unsubscribe-user}

### Propósito de la API {#purpose-unsubscribe-user}

Cancelar la suscripción de un usuario de un panel de discusión. Una vez eliminada la suscripción, el usuario ya no recibirá notificaciones ni mensajes de correo electrónico de resumen para ese tablero.

### Punto final {#endpoint-unsubscribe-user}

```http
DELETE /primeapi/v2/boards/{id}/subscribers/{userId}
```

| Propiedad | Valor |
|---|---|
| Ámbito | `admin:write` |
| Formato de respuesta | `application/vnd.api+json;charset=UTF-8` |

### Parámetros {#parameters-unsubscribe-user}

| Parámetro | En | Obligatorio | Descripción |
|---|---|---|---|
| `id` | path | Sí | El ID del tablero. |
| `userId` | path | Sí | El ID del usuario al que se va a cancelar la suscripción. |

### Ejemplo de solicitud {#example-request-unsubscribe-user}

```bash
curl -X DELETE \
--header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
'https://learningmanager.adobe.com/primeapi/v2/boards/1234/subscribers/5678'
```

### Ejemplo de respuesta - 204 Sin contenido {#example-response-unsubscribe-user}

La respuesta no tiene cuerpo.

### Códigos de respuesta {#response-codes-unsubscribe-user}

| Estado | Significado |
|---|---|
| 204 | La solicitud se realizó correctamente. Se canceló la suscripción del usuario al tablero. |
| 400 | Error de solicitud erróneo genérico. |
| 401 | A la solicitud le faltan credenciales válidas o el acceso se denegó debido a credenciales no válidas. |
| 404 | No se encontró el recurso solicitado, como el tablero o la suscripción. |

## Ordenación de API de marcadores y gestión de contenido retirado {#bookmark-api-ordering-retired-content}

### Propósito de la API

Los alumnos marcan los cursos de formación que desean volver a consultar. Antes de este cambio, las API de marcadores no devolvían marcadores en ningún orden concreto. Las integraciones, especialmente las implementaciones descentralizadas, no podían mostrar primero los marcadores guardados más recientemente. Los alumnos con muchos marcadores tuvieron que desplazarse por los elementos más antiguos para buscar los más recientes.

Los marcadores de objetos de aprendizaje retirados también permanecían en la lista. Al seleccionar uno, aparece el error &quot;Página no encontrada&quot;.

Este cambio mejora las API de marcadores de dos formas:

* Los marcadores se devuelven en orden cronológico, primero el más reciente.
* Los marcadores de objetos de aprendizaje retirados ya no se devuelven.

No se introducen nuevos puntos finales, parámetros ni atributos de respuesta. Las integraciones existentes siguen funcionando sin cambios.

### URL base y convenciones

Las API de marcadores utilizan la siguiente ruta de base y convenciones:

| Elemento | Valor |
|---|---|
| Ruta base | `/primeapi/v2` |
| Tipo de contenido | `application/vnd.api+json` |
| Autenticación | Token de OAuth con acceso de lectura del alumno |
| Orden predeterminado | Marcador más reciente primero |
| Nuevos parámetros | Ninguno |
| Estructura de respuesta | Inalterado |

### Puntos finales

#### Puntos finales que devuelven marcadores

Los siguientes puntos finales devuelven marcadores en el nuevo orden:

| Punto final | Devoluciones |
|---|---|
| `GET /primeapi/v2/learningObjects?filter.bookmarks=true` | Objetos de aprendizaje que el alumno tiene marcados |
| `GET /primeapi/v2/bookmarks` | Marcadores del alumno |

#### Ordene los objetos de aprendizaje marcados

`GET /primeapi/v2/learningObjects?filter.bookmarks=true`

<!-- Content Review by Claude: Please confirm the endpoint list. The dev-to-QE hand-off confirms ordering for GET /learningObjects?filter.bookmarks=true. The PRD (ALMER-442) also lists GET /primeapi/v2/bookmarks. Please also confirm the OAuth scope. -->

Devuelve los objetos de aprendizaje marcados por el alumno que realiza la llamada. El elemento marcado más recientemente es el primero y el más antiguo es el último.

**Ámbito:** acceso de lectura del alumno

El extremo acepta el siguiente parámetro de consulta:

| Parámetro | En | Obligatorio | Descripción |
|---|---|---|---|
| `filter.bookmarks` | consulta | Sí | Se establece en `true` para devolver solo los objetos de aprendizaje marcados por el alumno |

**Ejemplo de solicitud**

```http
GET /primeapi/v2/learningObjects?filter.bookmarks=true
Accept: application/vnd.api+json
Authorization: oauth <access-token>
```

**Ejemplo 200 Respuesta correcta**

El alumno marcó en primer lugar la Introducción a Adobe Analytics, en segundo lugar la Creación de proyectos de espacio de trabajo y en último lugar la Segmentación avanzada en Adobe Analytics. La respuesta los enumera de más recientes a más antiguos. Se omiten otros atributos por brevedad.

```json
{
  "data": [
    {
      "id": "course:2400162",
      "type": "learningObject",
      "attributes": {
        "name": "Advanced Segmentation in Adobe Analytics"
      }
    },
    {
      "id": "course:2400160",
      "type": "learningObject",
      "attributes": {
        "name": "Building Workspace Projects"
      }
    },
    {
      "id": "course:2400159",
      "type": "learningObject",
      "attributes": {
        "name": "Getting Started with Adobe Analytics"
      }
    }
  ]
}
```

>[!NOTE]
>
>El nuevo orden es el comportamiento predeterminado y se aplica a todas las cuentas.

### Ordenación de marcadores

#### Cómo se ordenan los marcadores

Los marcadores se ordenan por la fecha en que el alumno los guardó, de más recientes a más antiguos. Por ejemplo, si un alumno marca el curso A, luego el curso B y, por último, el curso C, la respuesta muestra el curso C en primer lugar, el curso B en segundo y el curso A en último lugar.

Si un objeto de aprendizaje con marcador que aparece en la décima posición, por ejemplo, &quot;no se guarda&quot; y se vuelve a marcar posteriormente, aparecerá como reciente con marcador y al principio en la lista.

Las integraciones que anteriormente ordenaban los marcadores en el cliente pueden eliminar esa lógica y mostrar los resultados en el orden devuelto.

### Gestión de contenido retirado

#### Cómo se gestionan los objetos de aprendizaje retirados

Los marcadores de objetos de aprendizaje retirados no se devuelven en la respuesta, independientemente de si el alumno está inscrito en el objeto de aprendizaje.

Los objetos de aprendizaje retirados marcados no aparecerán a menos que el alumno se haya inscrito en ellos.

Los alumnos ya no ven marcadores que provocan el error &quot;Página no encontrada&quot;. El marcador se oculta en los resultados, no se elimina.

### Compatibilidad

Este cambio no afecta a los consumidores de API existentes:

* Los puntos finales y sus parámetros no cambian.
* La estructura de respuesta no se modifica y no se agregan ni eliminan atributos.
* Solo el orden de los resultados y la exclusión de los objetos de aprendizaje retirados difieren del comportamiento anterior.

### Utilice esta API en su integración

Un caso de uso común es una lista &quot;Guardados para más tarde&quot; en una experiencia de alumno sin encabezado. Desea que los alumnos vean primero sus marcadores más recientes, sin vínculos a contenido retirado.

1. Llame a `GET /primeapi/v2/learningObjects?filter.bookmarks=true` cuando el alumno abra la lista.
2. Muestre los objetos de aprendizaje en el orden devuelto. El primer elemento es el marcador más reciente.
3. Elimine cualquier ordenación del lado del cliente o filtrado de contenido retirado que haya agregado como solución alternativa.
4. Mostrar un recuento de marcadores usando el número de elementos de la respuesta. Los marcadores de objetos de aprendizaje retirados ya no se incluyen.

### Compatibilidad de API con instancias de inscripción múltiple en el widget de cumplimiento del alumno en la aplicación del alumno {#api-multienrolled-instances-lc-widget}

La API pública admite este comportamiento a través de un parámetro de consulta opcional en el extremo de inscripciones existente. Si se omite el parámetro, la API devolverá los mismos resultados que antes, por lo que las integraciones existentes, incluidas las implementaciones descentralizadas, seguirán funcionando sin cambios.

**Punto final**

GET /primeapi/v2/enrollments

**Parámetro de consulta**

includeMultiInstanceEnrollments (opcional)

**Consulta**

https://learningmanagerstage1.adobe.com/primeapi/v2/enrollments?page\[limit\]=10&filter.loTypes=course&includeHierarchicalEnrollments=false&includeMultiInstanceEnrollments=true&sort=dateEnrolled

**Valor**

es cierto. False de forma predeterminada.

**Cuerpo de respuesta**

&lbrace;

&quot;links&quot;: &lbrace;

&quot;yo&quot;: &quot;[https://learningmanagerstage1.adobe.com/primeapi/v2/enrollments?page\[limit\]=10&amp;filter.loTypes=course&amp;sort=dateEnrolled&amp;includeHierarchicalEnrollments=false&amp;includeMultiInstanceEnrollments=true](https://learningmanagerstage1.adobe.com/primeapi/v2/enrollments?page%5blimit%5d=10&filter.loTypes=course&sort=dateEnrolled&includeHierarchicalEnrollments=false&includeMultiInstanceEnrollments=true)&quot;,

&quot;siguiente&quot;: &quot;[https://learningmanagerstage1.adobe.com/primeapi/v2/enrollments?page\[limit\]=10&amp;filter.loTypes=course&amp;sort=dateEnrolled&amp;includeHierarchicalEnrollments=false&amp;includeMultiInstanceEnrollments=true&amp;page\[cursor\]=eyJjb3Vyc2VNdWx0aSI6MCwiam9iQWlkIjowLCJjb3Vyc2UiOjEwLCJsZWFybmluZ1dyYW0iOjAsImNlcnRpZmljYXRpb24iOjB9](https://learningmanagerstage1.adobe.com/primeapi/v2/enrollments?page%5blimit%5d=10&filter.loTypes=course&sort=dateEnrolled&includeHierarchicalEnrollments=false&includeMultiInstanceEnrollments=true&page%5bcursor%5d=eyJjb3Vyc2VNdWx0aSI6MCwiam9iQWlkIjowLCJjb3Vyc2UiOjEwLCJsZWFybmluZ1Byb2dyYW0iOjAsImNlcnRpZmljYXRpb24iOjB9)&quot;

&rbrace;,

&quot;datos&quot;: \&lbrack;

&lbrace;

&quot;id&quot;: &quot;course:15067_30122_3400468&quot;,

&quot;tipo&quot;: &quot;learningObjectInstanceEnrollment&quot;,

&quot;atributos&quot;: &lbrace;

&quot;completedDeadline&quot;: &quot;2026-02-24T10:50:45.000Z&quot;,

&quot;enrollmentSource&quot;: &quot;MGR_APPROVAL&quot;,

&quot;hasPassed&quot;: false,

&quot;progressPercent&quot;: 0,

&quot;puntuación&quot;: 0,

&quot;estado&quot;: &quot;PENDING_APPROVAL&quot;

&rbrace;,

&quot;relaciones&quot;: &lbrace;

&quot;alumno&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;3400468&quot;

&quot;tipo&quot;: &quot;usuario&quot;

&rbrace;

&rbrace;,

&quot;learningObject&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:15067&quot;,

&quot;tipo&quot;: &quot;learningObject&quot;

&rbrace;

&rbrace;,

&quot;loInstance&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:15067_30122&quot;,

&quot;tipo&quot;: &quot;learningObjectInstance&quot;

&rbrace;

&rbrace;,

&quot;loResourceGrades&quot;: &lbrace;

&quot;datos&quot;: \&lbrack;

&lbrace;

&quot;id&quot;: &quot;course:15067_3012_41715_1_3400468&quot;,

&quot;tipo&quot;: &quot;learningObjectResourceGrade&quot;

&rbrace;

\&rbrack;

&rbrace;

&rbrace;

&rbrace;,

&lbrace;

&quot;id&quot;: &quot;course:1108800_1997400_3400468&quot;,

&quot;tipo&quot;: &quot;learningObjectInstanceEnrollment&quot;,

&quot;atributos&quot;: &lbrace;

&quot;enrollmentSource&quot;: &quot;SELF_ENROLL&quot;,

&quot;hasPassed&quot;: false,

&quot;progressPercent&quot;: 0,

&quot;puntuación&quot;: 0,

&quot;estado&quot;: &quot;PENDING_APPROVAL&quot;

&rbrace;,

&quot;relaciones&quot;: &lbrace;

&quot;alumno&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;3400468&quot;

&quot;tipo&quot;: &quot;usuario&quot;

&rbrace;

&rbrace;,

&quot;learningObject&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:108800&quot;,

&quot;tipo&quot;: &quot;learningObject&quot;

&rbrace;

&rbrace;,

&quot;loInstance&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:1108800_1997400&quot;,

&quot;tipo&quot;: &quot;learningObjectInstance&quot;

&rbrace;

&rbrace;,

&quot;loResourceGrades&quot;: &lbrace;

&quot;datos&quot;: \&lbrack;

&lbrace;

&quot;id&quot;: &quot;course:108800_1997400_2174574_0_3400468&quot;,

&quot;tipo&quot;: &quot;learningObjectResourceGrade&quot;

&rbrace;

\&rbrack;

&rbrace;

&rbrace;

&rbrace;,

&lbrace;

&quot;id&quot;: &quot;course:2027668_3707328_3400468&quot;,

&quot;tipo&quot;: &quot;learningObjectInstanceEnrollment&quot;,

&quot;atributos&quot;: &lbrace;

&quot;enrollmentSource&quot;: &quot;MGR_APPROVAL&quot;,

&quot;hasPassed&quot;: false,

&quot;progressPercent&quot;: 0,

&quot;puntuación&quot;: 0,

&quot;estado&quot;: &quot;PENDING_APPROVAL&quot;

&rbrace;,

&quot;relaciones&quot;: &lbrace;

&quot;alumno&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;3400468&quot;

&quot;tipo&quot;: &quot;usuario&quot;

&rbrace;

&rbrace;,

&quot;learningObject&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:2027668&quot;,

&quot;tipo&quot;: &quot;learningObject&quot;

&rbrace;

&rbrace;,

&quot;loInstance&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:202768_3707328&quot;,

&quot;tipo&quot;: &quot;learningObjectInstance&quot;

&rbrace;

&rbrace;,

&quot;loResourceGrades&quot;: &lbrace;

&quot;datos&quot;: \&lbrack;

&lbrace;

&quot;id&quot;: &quot;course:2027668_3707328_2665897_0_340468&quot;,

&quot;tipo&quot;: &quot;learningObjectResourceGrade&quot;

&rbrace;

\&rbrack;

&rbrace;

&rbrace;

&rbrace;,

&lbrace;

&quot;id&quot;: &quot;course:2030067_3709862_3400468&quot;,

&quot;tipo&quot;: &quot;learningObjectInstanceEnrollment&quot;,

&quot;atributos&quot;: &lbrace;

&quot;enrollmentSource&quot;: &quot;MGR_APPROVAL&quot;,

&quot;hasPassed&quot;: false,

&quot;progressPercent&quot;: 0,

&quot;puntuación&quot;: 0,

&quot;estado&quot;: &quot;PENDING_APPROVAL&quot;

&rbrace;,

&quot;relaciones&quot;: &lbrace;

&quot;alumno&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;3400468&quot;

&quot;tipo&quot;: &quot;usuario&quot;

&rbrace;

&rbrace;,

&quot;learningObject&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:2030067&quot;,

&quot;tipo&quot;: &quot;learningObject&quot;

&rbrace;

&rbrace;,

&quot;loInstance&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:2030067_3709862&quot;,

&quot;tipo&quot;: &quot;learningObjectInstance&quot;

&rbrace;

&rbrace;,

&quot;loResourceGrades&quot;: &lbrace;

&quot;datos&quot;: \&lbrack;

&lbrace;

&quot;id&quot;: &quot;course:2030067_3709862_2668467_0_340468&quot;,

&quot;tipo&quot;: &quot;learningObjectResourceGrade&quot;

&rbrace;

\&rbrack;

&rbrace;

&rbrace;

&rbrace;,

&lbrace;

&quot;id&quot;: &quot;course:3081896_574915_3400468&quot;,

&quot;tipo&quot;: &quot;learningObjectInstanceEnrollment&quot;,

&quot;atributos&quot;: &lbrace;

&quot;enrollmentSource&quot;: &quot;MGR_APPROVAL&quot;,

&quot;hasPassed&quot;: false,

&quot;progressPercent&quot;: 0,

&quot;puntuación&quot;: 0,

&quot;estado&quot;: &quot;PENDING_APPROVAL&quot;

&rbrace;,

&quot;relaciones&quot;: &lbrace;

&quot;alumno&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;3400468&quot;

&quot;tipo&quot;: &quot;usuario&quot;

&rbrace;

&rbrace;,

&quot;learningObject&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:3081896&quot;,

&quot;tipo&quot;: &quot;learningObject&quot;

&rbrace;

&rbrace;,

&quot;loInstance&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:3081896_5749155&quot;,

&quot;tipo&quot;: &quot;learningObjectInstance&quot;

&rbrace;

&rbrace;,

&quot;loResourceGrades&quot;: &lbrace;

&quot;datos&quot;: \&lbrack;

&lbrace;

&quot;id&quot;: &quot;course:3081896_5749155_3737554_0_340468&quot;,

&quot;tipo&quot;: &quot;learningObjectResourceGrade&quot;

&rbrace;,

&lbrace;

&quot;id&quot;: &quot;course:3081896_5749155_373755_0_340468&quot;,

&quot;tipo&quot;: &quot;learningObjectResourceGrade&quot;

&rbrace;

\&rbrack;

&rbrace;

&rbrace;

&rbrace;,

&lbrace;

&quot;id&quot;: &quot;course:2037893_3717940_340468&quot;,

&quot;tipo&quot;: &quot;learningObjectInstanceEnrollment&quot;,

&quot;atributos&quot;: &lbrace;

&quot;enrollmentSource&quot;: &quot;MGR_APPROVAL&quot;,

&quot;hasPassed&quot;: false,

&quot;progressPercent&quot;: 0,

&quot;puntuación&quot;: 0,

&quot;estado&quot;: &quot;PENDING_APPROVAL&quot;

&rbrace;,

&quot;relaciones&quot;: &lbrace;

&quot;alumno&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;3400468&quot;

&quot;tipo&quot;: &quot;usuario&quot;

&rbrace;

&rbrace;,

&quot;learningObject&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:2037893&quot;,

&quot;tipo&quot;: &quot;learningObject&quot;

&rbrace;

&rbrace;,

&quot;loInstance&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:2037893_3717940&quot;,

&quot;tipo&quot;: &quot;learningObjectInstance&quot;

&rbrace;

&rbrace;,

&quot;loResourceGrades&quot;: &lbrace;

&quot;datos&quot;: \&lbrack;

&lbrace;

&quot;id&quot;: &quot;course:2037893_3717940_3676856_0_340468&quot;,

&quot;tipo&quot;: &quot;learningObjectResourceGrade&quot;

&rbrace;

\&rbrack;

&rbrace;

&rbrace;

&rbrace;,

&lbrace;

&quot;id&quot;: &quot;course:3049434_5713130_3400468&quot;,

&quot;tipo&quot;: &quot;learningObjectInstanceEnrollment&quot;,

&quot;atributos&quot;: &lbrace;

&quot;completedDeadline&quot;: &quot;2020-05-05T18:29:59.000Z&quot;,

&quot;enrollmentSource&quot;: &quot;MGR_APPROVAL&quot;,

&quot;hasPassed&quot;: false,

&quot;progressPercent&quot;: 0,

&quot;puntuación&quot;: 0,

&quot;estado&quot;: &quot;PENDING_APPROVAL&quot;

&rbrace;,

&quot;relaciones&quot;: &lbrace;

&quot;alumno&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;3400468&quot;

&quot;tipo&quot;: &quot;usuario&quot;

&rbrace;

&rbrace;,

&quot;learningObject&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:3049434&quot;,

&quot;tipo&quot;: &quot;learningObject&quot;

&rbrace;

&rbrace;,

&quot;loInstance&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:3049434_5713130&quot;,

&quot;tipo&quot;: &quot;learningObjectInstance&quot;

&rbrace;

&rbrace;,

&quot;loResourceGrades&quot;: &lbrace;

&quot;datos&quot;: \&lbrack;

&lbrace;

&quot;id&quot;: &quot;course:3049434_5713130_3693595_0_340468&quot;,

&quot;tipo&quot;: &quot;learningObjectResourceGrade&quot;

&rbrace;

\&rbrack;

&rbrace;

&rbrace;

&rbrace;,

&lbrace;

&quot;id&quot;: &quot;course:2001397_3679403_340468&quot;,

&quot;tipo&quot;: &quot;learningObjectInstanceEnrollment&quot;,

&quot;atributos&quot;: &lbrace;

&quot;enrollmentSource&quot;: &quot;MGR_APPROVAL&quot;,

&quot;hasPassed&quot;: false,

&quot;progressPercent&quot;: 0,

&quot;puntuación&quot;: 0,

&quot;estado&quot;: &quot;PENDING_APPROVAL&quot;

&rbrace;,

&quot;relaciones&quot;: &lbrace;

&quot;alumno&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;3400468&quot;

&quot;tipo&quot;: &quot;usuario&quot;

&rbrace;

&rbrace;,

&quot;learningObject&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:2001397&quot;,

&quot;tipo&quot;: &quot;learningObject&quot;

&rbrace;

&rbrace;,

&quot;loInstance&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:2001397_3679403&quot;,

&quot;tipo&quot;: &quot;learningObjectInstance&quot;

&rbrace;

&rbrace;,

&quot;loResourceGrades&quot;: &lbrace;

&quot;datos&quot;: \&lbrack;

&lbrace;

&quot;id&quot;: &quot;course:2001397_3679403_2635974_0_340468&quot;,

&quot;tipo&quot;: &quot;learningObjectResourceGrade&quot;

&rbrace;

\&rbrack;

&rbrace;

&rbrace;

&rbrace;,

&lbrace;

&quot;id&quot;: &quot;course:2037862_371790_3400468&quot;,

&quot;tipo&quot;: &quot;learningObjectInstanceEnrollment&quot;,

&quot;atributos&quot;: &lbrace;

&quot;enrollmentSource&quot;: &quot;MGR_APPROVAL&quot;,

&quot;hasPassed&quot;: false,

&quot;progressPercent&quot;: 0,

&quot;puntuación&quot;: 0,

&quot;estado&quot;: &quot;PENDING_APPROVAL&quot;

&rbrace;,

&quot;relaciones&quot;: &lbrace;

&quot;alumno&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;3400468&quot;

&quot;tipo&quot;: &quot;usuario&quot;

&rbrace;

&rbrace;,

&quot;learningObject&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:2037862&quot;,

&quot;tipo&quot;: &quot;learningObject&quot;

&rbrace;

&rbrace;,

&quot;loInstance&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:2037862_3717900&quot;,

&quot;tipo&quot;: &quot;learningObjectInstance&quot;

&rbrace;

&rbrace;,

&quot;loResourceGrades&quot;: &lbrace;

&quot;datos&quot;: \&lbrack;

&lbrace;

&quot;id&quot;: &quot;course:2037862_3717900_3676816_0_340468&quot;,

&quot;tipo&quot;: &quot;learningObjectResourceGrade&quot;

&rbrace;

\&rbrack;

&rbrace;

&rbrace;

&rbrace;,

&lbrace;

&quot;id&quot;: &quot;course:2037837_3717863_3400468&quot;,

&quot;tipo&quot;: &quot;learningObjectInstanceEnrollment&quot;,

&quot;atributos&quot;: &lbrace;

&quot;completedDeadline&quot;: &quot;2020-02-29T18:29:59.000Z&quot;,

&quot;enrollmentSource&quot;: &quot;SELF_ENROLL&quot;,

&quot;hasPassed&quot;: false,

&quot;progressPercent&quot;: 0,

&quot;puntuación&quot;: 0,

&quot;estado&quot;: &quot;OTROS&quot;

&rbrace;,

&quot;relaciones&quot;: &lbrace;

&quot;alumno&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;3400468&quot;

&quot;tipo&quot;: &quot;usuario&quot;

&rbrace;

&rbrace;,

&quot;learningObject&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:2037837&quot;,

&quot;tipo&quot;: &quot;learningObject&quot;

&rbrace;

&rbrace;,

&quot;loInstance&quot;: &lbrace;

&quot;datos&quot;: &lbrace;

&quot;id&quot;: &quot;course:2037837_3717863&quot;,

&quot;tipo&quot;: &quot;learningObjectInstance&quot;

&rbrace;

&rbrace;,

&quot;loResourceGrades&quot;: &lbrace;

&quot;datos&quot;: \&lbrack;

&lbrace;

&quot;id&quot;: &quot;course:2037837_3717863_3597363_0_340468&quot;,

&quot;tipo&quot;: &quot;learningObjectResourceGrade&quot;

&rbrace;

\&rbrack;

&rbrace;

&rbrace;

&rbrace;

\&rbrack;

&rbrace;

## Fecha del último acceso para la inscripción en la ruta de aprendizaje {#api-last-access-date-lp-enrollment}

Adobe Learning Manager le permite almacenar metadatos personalizados, como la fecha del último acceso, en una inscripción de ruta de aprendizaje. Puede definir y leer los metadatos a través de la API. Esto le ayuda a realizar un seguimiento del acceso con plazos determinados a las rutas de aprendizaje que asigne.

## Acerca de los metadatos de inscripción de ruta de aprendizaje

Ya puede establecer una fecha de último acceso para la inscripción de un curso mediante la API. Esa fecha controla el tiempo que un alumno puede acceder al curso. Las inscripciones de rutas de aprendizaje ahora admiten un campo de metadatos genérico, por lo que puede almacenar una fecha de último acceso o cualquier otro valor del que desee realizar un seguimiento.

No es necesario activar el campo ni enviar un encabezado especial. El campo está vacío hasta que lo establezca.

>[!NOTE]
>
>Los metadatos son para su propio seguimiento. Adobe Learning Manager no la actualiza cuando los alumnos abren una ruta de aprendizaje o sus cursos, ni controla el acceso a la misma. Tampoco se propaga a los cursos de la ruta. Cada curso mantiene su propia fecha de último acceso, por lo que los cursos de la misma ruta pueden tener fechas diferentes. Continúe administrando la caducidad de acceso a nivel de curso por separado.

### Reglas de metadatos {#metadata-rules}

* El valor debe ser un objeto JSON. Una cadena, número, booleano o matriz devuelve un error 400 con el mensaje `metadata must be a JSON object`.
* Puede utilizar cualquier tecla. Adobe Learning Manager no valida claves o valores y no exige un formato de fecha. Los ejemplos de este artículo utilizan milisegundos de época, el mismo formato que las fechas de los cursos.
* Una solicitud de PATCH reemplaza todo el objeto de metadatos. No se combina con los valores existentes, por lo que las teclas que no se incluyen se eliminan.
* Al establecer `"metadata": null`, se borran todos los metadatos y se devuelven 200.
* Una solicitud con un objeto `attributes` vacío, o sin una clave `metadata`, no cambia los metadatos almacenados.
* Cuando no se establece ningún metadato, o después de borrarlo, la clave `metadata` no está en la respuesta.

## Definir metadatos en una inscripción existente

Utilice un token de administrador.

Envíe una solicitud de PATCH al siguiente extremo, donde `{enrollmentId}` es el Id. de inscripción de ruta de aprendizaje con el formato `learningProgram:<lpId><instanceId><userId>`:

```
PATCH /primeapi/v2/users/{userId}/enrollments/{enrollmentId}
```

Utilice este cuerpo de la solicitud:

```json
{
  "data": {
    "id": "<enrollmentId>",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "metadata": {
        "lastAccessDate": 1745337600000
      }
    }
  }
}
```

### Definir metadatos al inscribir a un alumno

Utilice un token de administrador.

Envía una solicitud de POST con la ruta de aprendizaje y los ID de instancia. Incluya un objeto `metadata` opcional en el cuerpo de la solicitud.

```
POST /primeapi/v2/users/{userId}/enrollments?loId=<lpId>&loInstanceId=<instanceId>
```

* Si `metadata` no es un objeto JSON, la solicitud devuelve 400 y el usuario no está inscrito.
* Si el usuario ya está inscrito, la solicitud devuelve 200 y no cambia nada. Para cambiar los metadatos de una inscripción existente, utilice la solicitud de PATCH.
* La respuesta no incluye los metadatos. Envíe una solicitud de GET para leerla.

### Recuperar metadatos

Puede recuperar metadatos con un token de administrador o de alumno. Las solicitudes difieren según el tipo de token.

| Token | Obtener una inscripción | Enumerar inscripciones de rutas de aprendizaje |
|---|---|---|
| Administrador | `GET /primeapi/v2/users/{userId}/enrollments/{enrollmentId}` | `GET /primeapi/v2/users/{userId}/enrollments?filter.loTypes=learningProgram` |
| Administración | `GET /primeapi/v2/enrollments/{enrollmentId}`<br>`GET /primeapi/v2/learningObjects/{id}?include=enrollment` | `GET /primeapi/v2/enrollments?filter.loTypes=learningProgram` |

>[!NOTE]
>
>El parámetro `include=enrollment` solo funciona con un token de alumno. No se admite para la función de administrador.

La respuesta devuelve el objeto `metadata` con la inscripción de la ruta de aprendizaje.

### Uso de metadatos en portales externos y descentralizados

Los portales externos y las integraciones utilizan las mismas llamadas de API. Utilice la solicitud que coincida con el distintivo que utiliza el portal.

* **Mostrar el valor en el portal:** Envíe la solicitud de GET para su tipo de token de la tabla anterior y lea el objeto `metadata` de la respuesta.
* **Actualice el valor desde un sistema externo, como una plataforma comercial:** Envíe la solicitud del PATCH con un token de administrador.

## API de trabajos: Exportar informes del Report Builder con generateCustomReport {#api-job-report-builder-exports}

La versión de diciembre de 2026 de Adobe Learning Manager agrega un nuevo tipo de trabajo, `generateCustomReport`, a la API de trabajos. Utilícelo para exportar cualquier informe que haya creado en Report Builder, de forma automatizada, pasando el ID del informe.

Combinado con el nuevo conjunto de datos de pruebas de L2 en Report Builder, ahora puede:

* Exporta datos de cuestionarios de nivel de pregunta (L2) en varios cursos y módulos en un solo informe, en lugar de ejecutar `generateQuizReport` una vez por cada curso.
* Automatiza las exportaciones recurrentes, por ejemplo, una exportación incremental diaria a tu almacén de datos o herramienta de BI.

Los tipos de trabajo existentes, incluido `generateQuizReport`, no se modifican.

### Antes de comenzar

* Debe ser administrador. El tipo de trabajo `generateCustomReport` no está disponible para otras funciones.
* Cree y guarde primero el informe en Report Builder. Para los datos de prueba de L2, cree el informe a partir del conjunto de datos de prueba de L2 e incluya los campos de nivel de pregunta que necesite, como el texto de la pregunta, la respuesta del alumno, la puntuación, el número de intento y la fecha de respuesta.
* Anote el ID del informe. Se pasa en la solicitud como `reportId`.

### Crear un trabajo

**Punto final**

```
POST /primeapi/v2/jobs
```

**Cuerpo de solicitud**

```json
{
  "data": {
    "type": "job",
    "attributes": {
      "description": "Daily L2 quiz export",
      "jobType": "generateCustomReport",
      "payload": {
        "reportId": "1478"
      }
    }
  }
}
```

**Atributos**

| Atributo | Obligatorio | Descripción |
|---|---|---|
| `jobType` | Sí | Debe ser `generateCustomReport`. |
| `payload.reportId` | Sí | El identificador del informe del Report Builder guardado, como una cadena. Debe ser un entero positivo, pasado como una cadena, por ejemplo `"1478"`. Enviar un número, 0, un negativo, un decimal o un valor vacío devuelve un error. |
| `description` | No | Una descripción de su elección para el trabajo. |
| `callbackUrl` | No | Dirección URL a la que se llamará cuando finalice el trabajo. Funciona igual que para otros tipos de trabajos. |
| `payload.filters` | No | Consulte la sección siguiente. |

### Anular el filtro de fecha (opcional) {#override-date-filter}

```json
"payload": {
  "reportId": "1478",
  "filters": [
    { "columnName": "L2 Quiz - Response - Timestamp", "operator": "gte", "val": "2026-11-15T00:00:00.000Z" }
  ]
}
```

* Reemplaza el filtro de fecha guardado del informe sólo para esta ejecución. La exportación abarca `val` (inclusive) hasta el momento en que se ejecuta el trabajo.
* `columnName` usa el formato `<Dataset name> - <Field name>`. Debe coincidir con un filtro de fecha que ya existe en el informe. No distingue entre mayúsculas y minúsculas, pero el espaciado y los guiones deben coincidir exactamente.
* `operator` es opcional y solo se permite `gte`.
* `val` es una hora UTC ISO 8601 en los últimos 7 días. Los tiempos se truncan al segundo.
* Puede modificar varias columnas. Una lista vacía significa que se utilizan los filtros guardados.
* Caso práctico: una exportación incremental diaria que comienza donde finalizó la anterior.

### Errores devueltos al crear un trabajo

| Causa | Mensaje |
|---|---|
| Falta `reportId` | `reportId is required` |
| `reportId` no es una cadena entera positiva | `reportId must be a positive integer string` |
| Fecha que no está en formato ISO | `filters.val must be in ISO format, e.g. 2020-01-01T18:30:00.000Z` |
| Fecha anterior a 7 días o futura | `filters.val must be within the last 7 days` |
| Operador distinto de `gte` | `filters.operator must be gte` |
| La misma columna dada dos veces | `Duplicate filter column: <column>` |
| La columna no es un filtro en el informe | `Unsupported custom report filter column: <column>` |
| Se sigue ejecutando un trabajo para el mismo informe | `There exists an similar job with id = <jobId> which has not finished yet` |

Sólo se detectan problemas con la definición de informe guardada cuando se ejecuta el trabajo. En ese caso, el estado del trabajo se convierte en `Failed` y no se devuelve ningún motivo.

### Requisitos de informes

El trabajo falla con un mensaje de error si el informe no cumple estas condiciones:

* La definición del informe incluye un filtro de fecha relativa, por ejemplo, los últimos 7 días.
* Cada filtro de fecha del informe debe abarcar 7 días o menos, no solo uno.
* No se admiten los intervalos de fechas fijos, con una fecha de inicio y una fecha de finalización establecidas, y el trabajo falla.
* Un informe sin filtro de fecha genera un error. Esto incluye los informes generados en conjuntos de datos que no tienen campos de fecha.

>[!NOTE]
>
>La solicitud del POST se valida inmediatamente. Una solicitud no válida se rechaza con HTTP 400 y el motivo está en `source.info`.

### Comprobar el estado del trabajo y descargar el informe

**Punto final**

```
GET /primeapi/v2/jobs/{jobId}
```

La respuesta utiliza la misma estructura que otros tipos de trabajo. Cuando se complete el trabajo, `status.code` es `Completed` y `status.data.s3Url` contiene el vínculo de descarga.

```json
{
  "data": {
    "type": "job",
    "id": "12345",
    "attributes": {
      "jobType": "generateCustomReport",
      "payload": {
        "reportId": "1478"
      },
      "status": {
        "code": "Completed",
        "data": {
          "s3Url": "valid for 7 days"
        }
      }
    }
  }
}
```

La API devuelve `Submitted`, `Completed` y `Failed`. El archivo es un único archivo CSV denominado `report.csv`.

>[!NOTE]
>
>La URL de descarga es válida durante siete días. Descargue el archivo en cuanto finalice el trabajo.

>[!IMPORTANT]
>
>Cualquier persona que disponga del vínculo puede descargar el archivo sin iniciar sesión. Controle el vínculo como lo haría con los datos que contiene.

**Ejemplo de trabajo erróneo**

```json
"status": { "code": "Failed" }
```

### Límites

Solo se puede ejecutar un trabajo de `generateCustomReport` para un informe a la vez. Se rechaza una segunda solicitud hasta que finalice la primera.

### Salida del informe de pruebas de L2

Cuando se genera un informe a partir del conjunto de datos de pruebas L2 en Report Builder y se exporta con `generateCustomReport`, el resultado tiene las siguientes características:

* El resultado es un único archivo CSV denominado `report.csv`. El módulo es una columna del archivo. Si selecciona un curso, el informe devuelve solo sus módulos de prueba.
* Cada fila representa la respuesta de un alumno a una pregunta en un intento.
* Los datos se actualizan en el intervalo estándar del Report Builder (aproximadamente cada 15 minutos).
* Los valores de fecha y hora se encuentran en la zona horaria de su cuenta. El encabezado de columna muestra la zona horaria, por ejemplo, `L2 Quiz - Response - Timestamp (America/Argentina/Salta)`.

### Campos del conjunto de datos de pruebas L2

| Categoría | Campos |
|---|---|
| Administración | ID de usuario |
| Curso | ID del curso, ID de instancia del curso, nombre del curso |
| Módulo | ID de módulo, nombre de módulo, versión de módulo |
| Pregunta | ID de pregunta, texto de pregunta, respuesta correcta, tipo de interacción |
| Respuesta | Respuesta La Respuesta, Puntuación Alcanzada, Puntuación Máxima Posible, Es Correcta, Marca De Tiempo De Respuesta |
| Intentar | Número de intentos |

>[!NOTE]
>
>El conjunto de datos de pruebas L2 no está vinculado a otros conjuntos de datos de Report Builder. Los atributos de nombre, correo electrónico, responsable y personalizados del alumno no están disponibles en este informe. Para hacer coincidir una fila con un alumno, utilice el ID de usuario.

También puede exportar informes generados en otros conjuntos de datos de Report Builder con `generateCustomReport`. Los campos disponibles en el resultado dependen del conjunto de datos.

## API para crear y administrar el conector de Zoom

Utilice estas API para administrar las conexiones de Zoom en Adobe Learning Manager. Puede recuperar conexiones existentes, guardar credenciales de Zoom, crear o actualizar conexiones, configurar permisos de acceso para grupos de usuarios y funciones personalizadas, y habilitar o deshabilitar una conexión.

### Configurar las API del conector de Zoom

La configuración y administración de un conector de Zoom requiere cuatro llamadas a la API. Hazlas en este orden:

| Paso | API | Qué hace |
|---|---|---|
| 1 | `POST /ctr/authcred/uuid/20012` | Guarda las credenciales de Zoom. |
| 2 | `POST /ctr/app/esconnect` | Crea la conexión de Zoom o actualiza una existente. |
| 3 | `PUT /ctr/xtsa/{connectionId}/access` | Establece los grupos de usuarios y las funciones personalizadas que pueden utilizar la conexión. |
| 4 | `POST /ctr/xtsas/{connectionId}/enable` | Habilita o deshabilita la conexión. |

>[!NOTE]
>
>Estas API utilizan la sesión del administrador de integración que ha iniciado sesión. No utilizan una clave de API ni un token de OAuth.

### URL base y convenciones

Las API del conector de Zoom utilizan las siguientes convenciones:

| Elemento | Valor |
|---|---|
| URL básica | `https://learningmanagerstage1.adobe.com` |
| Tipo de contenido | `application/json` |
| Autenticación | Sesión de un administrador de integración que ha iniciado sesión |
| Encabezados requeridos | `content-type`, `accept`, `x-acap-caller-role: ROLE_INTEGRATIONADMIN`, `x-csrf-token` y `Cookie` |
| UUID del catálogo de integración para Zoom | `20012` |
| Límite de conexiones | 50 Conexiones de zoom |

El valor `x-csrf-token` está incrustado en el HTML de la página Administrador de integración como `csrfToken`. El encabezado `Cookie` contiene las cookies de sesión del administrador que ha iniciado sesión.

### Antes de comenzar

- Inicie sesión como administrador de integración.
- Cree una aplicación OAuth de servidor a servidor de Zoom. Anote el ID de cliente, el secreto de cliente y el ID de cuenta. También necesita la dirección de correo electrónico del superadministrador de Zoom.
- Llamar a `GET /ctr/xtsas/canCreateAccount/25`. Devuelve `true` si puede crear otra conexión de Zoom.

### Paso 1: Guarde las credenciales de Zoom {#save-credentials}

Llame a esta API antes de crear o actualizar una conexión. Almacena las credenciales que utiliza el conector para conectarse a Zoom.

```
POST /ctr/authcred/uuid/20012
```

Para actualizar una conexión existente, agregue el parámetro de consulta `connectionId`:

```
POST /ctr/authcred/uuid/20012?connectionId={connectionId}
```

El cuerpo de la solicitud son las credenciales como texto JSON. Es una cadena JSON que contiene JSON, no un objeto anidado. Incluya las comillas exteriores.

| Clave | Descripción |
|---|---|
| `clientId` | El ID de cliente de la aplicación Zoom. |
| `clientSecret` | El secreto de cliente de la aplicación Zoom. Este valor es confidencial. |
| `accountId` | El ID de cuenta de Zoom. |
| `superAdmin` | La dirección de correo electrónico del superadministrador de Zoom. |

Cuerpo de solicitud de muestra:

```
"{\"clientId\":\"<ZOOM_CLIENT_ID>\", \"clientSecret\":\"<ZOOM_CLIENT_SECRET>\", \"accountId\":\"<ZOOM_ACCOUNT_ID>\", \"superAdmin\":\"<ADMIN_EMAIL>\"}"
```

Ejemplo de respuesta `200 OK`:

```json
{
  "code": 0,
  "description": "Success"
}
```

`code: 0` significa que se guardaron las credenciales.

### Paso 2: Crear o actualizar la conexión de Zoom {#create-connection}

Esta API crea una conexión de Zoom. El mismo extremo también actualiza una conexión existente.

```
POST /ctr/app/esconnect
```

El cuerpo de la solicitud tiene los siguientes campos:

| Campo | Obligatorio | Descripción |
|---|---|---|
| `UUID` | Sí | El UUID del catálogo de integración. Usar `20012` para Zoom. |
| `listOfConnections` | Sí | Conexiones que se van a crear. Enviar un elemento. |
| `listOfConnections[].name` | Sí | El nombre para mostrar del conector, por ejemplo `Zoom_Partner_X`. |
| `listOfConnections[].tag` | Sí | Enviar una cadena vacía (`""`) al crear un conector. Omítala cuando actualices una. |
| `listOfConnections[].credentialsJson` | Sí | Las credenciales son texto JSON. Utilice la misma cadena que envió en el paso 1. |
| `listOfConnections[].schedules` | Sí | Programación de la sincronización. Enviar `objectUUID` 10002, `priority` 1 y `type` 1. |
| `listOfConnections[].id` | Actualizar solo | Id. de la conexión que se va a actualizar, por ejemplo `3474737`. |

Cuerpo de solicitud de muestra:

```json
{
  "UUID": 20012,
  "listOfConnections": [
    {
      "name": "Zoom_Example",
      "tag": "",
      "credentialsJson": "{\"clientId\":\"<ZOOM_CLIENT_ID>\", \"clientSecret\":\"<ZOOM_CLIENT_SECRET>\", \"accountId\":\"<ZOOM_ACCOUNT_ID>\", \"superAdmin\":\"<ADMIN_EMAIL>\"}",
      "schedules": [
        { "objectUUID": 10002, "priority": 1, "type": 1 }
      ]
    }
  ]
}
```

Ejemplo de respuesta `200 OK`:

```json
[3474737]
```

La respuesta es una matriz JSON que contiene el identificador de la nueva conexión. Utilice este ID en los pasos 3 y 4, así como en cualquier llamada de seguimiento.

### Comparación de creación y actualización

| Diferencia | Crear | Actualización |
|---|---|---|
| `listOfConnections[].id` | No enviado | El ID de conexión |
| `listOfConnections[].tag` | `""` | No enviado |
| Llamada de credenciales en el paso 1 | `POST /ctr/authcred/uuid/20012` | `POST /ctr/authcred/uuid/20012?connectionId={id}` |

### Paso 3: Establecer quién puede utilizar la conexión {#set-access}

Esta API define qué grupos de usuarios y funciones personalizadas pueden utilizar la conexión.

```
PUT /ctr/xtsa/{connectionId}/access
```

La ruta de acceso usa el singular `xtsa` para una conexión. El plural `xtsas` es la colección de conexiones.

El cuerpo de la solicitud es una matriz JSON. Cada elemento concede acceso a un grupo de usuarios o función personalizada.

| Campo | Obligatorio | Descripción |
|---|---|---|
| `accessType` | Sí | `USER_GROUP` o `CUSTOM_ROLE`. |
| `accessId` | Sí | El ID del grupo de usuarios o función personalizada, como una cadena. |

Cuerpo de solicitud de muestra:

```json
[
  { "accessType": "USER_GROUP", "accessId": "<groupId>" },
  { "accessType": "CUSTOM_ROLE", "accessId": "<roleId>" }
]
```

La API devuelve `204 No Content` sin cuerpo cuando se guarda la lista de acceso.

>[!NOTE]
>
>La solicitud reemplaza toda la lista de acceso. No se adjunta a ella. Cualquier cosa que no esté en el cuerpo pierde el acceso. Para quitar todo el acceso, envíe una matriz vacía (`[]`).

### Paso 4: Habilitar o deshabilitar la conexión {#enable-disable}

Esta API activa o desactiva una conexión. Utilícelo después de crear la conexión, siempre que necesite cambiar su estado.

```
POST /ctr/xtsas/{connectionId}/enable
```

La ruta de acceso usa el plural `xtsas`, como las llamadas de lista y eliminación. La llamada de acceso del paso 3 utiliza el singular `xtsa`.

| Parámetro de ruta | Tipo | Descripción |
|---|---|---|
| `connectionId` | Número | Id. de la conexión. Es el `id` devuelto por `GET /ctr/xtsas` y el ID devuelto en el paso 2. |

El cuerpo de la solicitud tiene los siguientes campos:

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `objectUUID` | Número | Sí | Objeto de sincronización de la conexión. Use `10002`, el mismo valor que envió en `schedules[].objectUUID` en el paso 2. |
| `operation` | Número | Sí | Enviar `1`. |
| `val` | Booleano | Sí | El nuevo estado de la conexión. Envíe `false` para deshabilitar la conexión. Enviar `true` para habilitarlo. |

Cuerpo de solicitud de muestra para deshabilitar una conexión:

```json
{
  "objectUUID": 10002,
  "operation": 1,
  "val": false
}
```

Cuerpo de solicitud de muestra para habilitar una conexión:

```json
{
  "objectUUID": 10002,
  "operation": 1,
  "val": true
}
```

Ejemplo de solicitud para deshabilitar una conexión:

```bash
curl -X POST 'https://learningmanagerstage1.adobe.com/ctr/xtsas/<connectionId>/enable' \
  -H 'accept: application/json' \
  -H 'content-type: application/json' \
  -H 'x-acap-caller-role: ROLE_INTEGRATIONADMIN' \
  -H 'x-csrf-token: <CSRF_TOKEN>' \
  -H 'Cookie: <SESSION_COOKIES>' \
  --data '{"objectUUID":10002,"operation":1,"val":false}'
```

Para confirmar el nuevo estado, llame a `GET /ctr/xtsas`, busque la conexión por `id` y compruebe su indicador `enabled`.

>[!NOTE]
>
>El encabezado `x-acap-caller-role` debe coincidir con la función del perfil activo. Para estas API, use `ROLE_INTEGRATIONADMIN`.

### Administrar la conexión después de crearla

Puede utilizar las siguientes llamadas con el identificador de conexión:

| Propósito | Llamar |
|---|---|
| Habilitar o deshabilitar una conexión | `POST /ctr/xtsas/{connectionId}/enable` |
| Leer la lista de acceso de una conexión | `GET /ctr/xtsa/{connectionId}/access` |
| Acceso de lectura para todas las conexiones de Zoom | `GET /ctr/xtsas/access?UUID=20012` |
| Enumerar todas las conexiones. Las conexiones de zoom tienen `extsysRefId` 25. | `GET /ctr/xtsas` |
| Ver una conexión | `GET /ctr/app/connection/{id}/object/10002` |
| Eliminar una conexión de forma permanente | `DELETE /ctr/xtsas/{id}` |

>[!NOTE]
>
>La llamada a view devuelve el secreto de cliente en texto no cifrado. Trate el secreto de cliente como confidencial y gírelo si se muestra. No confirme ni comparta cookies de sesión, tokens CSRF ni credenciales, incluidos los archivos HAR y los comandos cURL copiados.

### Utilice estas API en su integración

Un caso de uso común es la configuración automatizada de un conector de Zoom para una nueva cuenta o socio.

1. Llame a `GET /ctr/xtsas/canCreateAccount/25` para confirmar que puede crear otra conexión.
2. Llame a `POST /ctr/authcred/uuid/20012` con las credenciales de Zoom.
3. Llame a `POST /ctr/app/esconnect` con el nombre del conector, la misma cadena de credenciales y la programación de sincronización. Lea el ID de conexión de la respuesta.
4. Llame a `PUT /ctr/xtsa/{connectionId}/access` con los grupos de usuarios y las funciones personalizadas que pueden usar la conexión.
5. Llame a `POST /ctr/xtsas/{connectionId}/enable` con `val` establecido en `true` o `false` para habilitar o deshabilitar la conexión. A continuación, llame a `GET /ctr/xtsas` y compruebe el indicador `enabled` para confirmar el estado.
6. Para cambiar las credenciales más adelante, repita los pasos 2 y 3 con el ID de conexión.

## Referencia de API de búsqueda de catálogo público

Utilice la API de búsqueda de catálogo público para buscar, mostrar y filtrar los objetos de aprendizaje que haga públicos con el catálogo público en Adobe Learning Manager. Llama a la API desde tu interfaz de usuario personalizada o descentralizada para crear páginas de catálogo, cuadros de búsqueda, filtros y visualizaciones de disponibilidad de cursos para los visitantes que no hayan iniciado sesión.

La API solo devuelve los objetos de aprendizaje que están disponibles a través del catálogo público.

### Antes de comenzar

1. Un administrador activa el catálogo público y selecciona los catálogos que se van a mostrar.
2. Copie la **URL del servicio de búsqueda** de **Configuración** > **Catálogo público** > **Entrega de datos**. Incluye su entorno, ID de cuenta y UUID.
3. Agregue los dominios de su cliente a **Permitir dominios enumerados**. Esto es necesario si distribuyes contenido a través de tu propia interfaz de usuario personalizada o descentralizada.

#### URL base y puntos finales

Cada punto final utiliza la siguiente URL base. Copie desde el campo **URL del servicio de búsqueda**. No lo construyas a mano.

[https://{host}/almsearch/api/v1/{env}/{accountId}/{uuid}](https://{host}/almsearch/api/v1/{env}/{accountId}/{uuid})

| **Parámetro de ruta** | **Tipo** | **Descripción** |
|----|----|----|
| env | cadena | Segmento de entorno, por ejemplo stage1. |
| accountId | cadena | El ID de su cuenta de Adobe Learning Manager, un entero de 64 bits escrito como una cadena. |
| uuid | cadena | El identificador que autoriza las solicitudes a su cuenta. |

Los trazados distinguen mayúsculas de minúsculas. Por ejemplo, searchfilters es minúscula.

| **Método** | **Ruta** | **Propósito** |
|----|----|----|
| POST | /search | Buscar o enumerar objetos de aprendizaje. |
| GET | /filterableData | Obtenga los valores de filtro disponibles en su cuenta. |
| GET | /learningObjectIds | Enumere los ID de objetos de aprendizaje públicos. |
| GET | /loSummary | Obtenga datos de puestos y listas de espera para las instancias de un curso. |
| POST | /categories | Obtén catálogos, funciones de recomendación y productos de recomendación. |
| POST | /searchfilters | Sugerir nombres de catálogo, aptitud y etiqueta como tipos de visitante. |

Todas las respuestas correctas utilizan HTTP 200. Una solicitud de POST requiere un cuerpo JSON, aunque todos los campos sean opcionales. Enviar {} en lugar de ningún cuerpo. Las solicitudes de GET no tienen cuerpo.

### Autorización

La API no utiliza un token de portador. El ID de cuenta y el UUID de la URL autorizan cada solicitud. Si el UUID no coincide con la configuración de su cuenta, la mayoría de los puntos finales devuelven HTTP 401.

Tratar el UUID como un secreto:

* No confirme la dirección URL en repositorios públicos.
* Quite el UUID de los registros y ejemplos compartidos.
* Si llama a la API desde el código del navegador, cualquier persona que vea la página podrá ver la URL. Llame a la API desde su servidor cuando necesite mantener la URL privada.

La API no define una respuesta de límite de velocidad. Su implementación puede aplicar controles de acceso adicionales, como los dominios permitidos.

### Convenciones de solicitud y respuesta

| **Convención** | **Detalle** |
|----|----|
| Encabezado de solicitud | Tipo de contenido de envío: aplicación/json en solicitudes de POST. Enviar y aceptar: aplicación/json en todas las solicitudes. |
| Codificación de respuesta | JSON, UTF-8. |
| ID | Los ID son cadenas. |
| Matrices | Los conjuntos se devuelven como matrices de valores distintos, sin un orden garantizado. |
| Valores nulos | La mayoría de las respuestas omiten las propiedades que no tienen valor. Por lo general, no se omiten las matrices y objetos vacíos. |
| Campos de solicitud desconocidos | Se omiten los campos de nivel superior desconocidos. Las claves desconocidas dentro de filters.term, filters.terms y filters.range devuelven un error. |
| Ejemplos | Los ejemplos de esta referencia utilizan datos sintéticos. |

No todos los objetos de aprendizaje contienen todos los campos. Un campo de un ejemplo no garantiza que todas las respuestas lo incluyan.

### Objetos de aprendizaje que devuelve la API

`Search`, `learningObjectIds` y los datos de recomendación de `categories` devuelven un objeto de aprendizaje solo cuando se cumplen todas las condiciones siguientes:

* Es un curso, una ruta de aprendizaje, una certificación o una ayuda de trabajo.
* Está publicado y abierto para inscripción, o de lo contrario activo.
* Pertenece a un catálogo habilitado y público. Si el catálogo predeterminado está activado y es público, todos los objetos de aprendizaje de su cuenta cumplen esta condición.
* Está disponible en el **Catálogo público** de tu cuenta.

Las respuestas convierten los valores internos en valores públicos. Las rutas de aprendizaje aparecen como learningProgram y todos los estados que cumplen los requisitos aparecen como **Publicado**.

Otros extremos utilizan ámbitos diferentes, que se describen en sus secciones.

### POST /search

Busca objetos de aprendizaje públicos. Si la consulta es nula, se omite o está vacía, el extremo muestra en su lugar los objetos de aprendizaje.

```
POST {baseUrl}/search?page=0&size=10\
Content-Type: application/json
```

#### Parámetros de consulta

| **Nombre** | **Tipo** | **Predeterminado** | **Descripción** |
|----|----|----|----|
| página | entero | 0 | Número de página basado en cero. El desplazamiento es de página * tamaño. |
| talla | entero | 10 | Número de resultados por página. El máximo es 1000. |

Este extremo utiliza la paginación de desplazamiento. Las páginas muy profundas pueden fallar debido a los límites de la ventana de resultados de backend.

#### Cuerpo de la solicitud

| **Campo** | **Tipo** | **Obligatorio** | **Descripción** |
|----|----|----|----|
| consulta | cadena | No | Texto para buscar. Si está vacío o se omite, el punto final muestra los objetos de aprendizaje. |
| filtros | objeto | No | Filtros que aplicar. Enviar {} para que no haya filtros. Consulte [Filtros](https://word-edit.officeapps.live.com/we/wordeditorframe.aspx?new=1&ui=en-US&rs=en-US&mscc=1&hid=70F851A2-90AA-0001-383D-04A932A38E59&wopisrc=https%3A%2F%2Fadobe.sharepoint.com%2Fsites%2FD-ALP%2F_vti_bin%2Fwopi.ashx%2Ffiles%2Fbdc33f847de7467794be30f88524d995&wdenableroaming=1&jsapi=1&jsapiver=inline&corrid=4f2836e3-4a21-a03e-e084-535bf4331d78&usid=4f2836e3-4a21-a03e-e084-535bf4331d78&newsession=1&sftc=1&uih=sharepointcom&uihit=docaspx-inline&muv=1&ats=PairwiseBroker&cac=1&sams=1&mtf=1&sfp=1&sdp=1&hch=1&hwfh=1&dchat=1&afdflight=63&sc=%7B%22pmo%22%3A%22https%3A%2F%2Fadobe.sharepoint.com%22%2C%22pmshare%22%3Atrue%7D&wdlcid=en-US&ctp=LeastProtected&rct=Normal&csiro=1&wdredirectionreason=Unified_SingleFlush&wdorigin=Other#filters). |
| sort | objeto | No | Orden de clasificación. Consulte [Ordenar](https://word-edit.officeapps.live.com/we/wordeditorframe.aspx?new=1&ui=en-US&rs=en-US&mscc=1&hid=70F851A2-90AA-0001-383D-04A932A38E59&wopisrc=https%3A%2F%2Fadobe.sharepoint.com%2Fsites%2FD-ALP%2F_vti_bin%2Fwopi.ashx%2Ffiles%2Fbdc33f847de7467794be30f88524d995&wdenableroaming=1&jsapi=1&jsapiver=inline&corrid=4f2836e3-4a21-a03e-e084-535bf4331d78&usid=4f2836e3-4a21-a03e-e084-535bf4331d78&newsession=1&sftc=1&uih=sharepointcom&uihit=docaspx-inline&muv=1&ats=PairwiseBroker&cac=1&sams=1&mtf=1&sfp=1&sdp=1&hch=1&hwfh=1&dchat=1&afdflight=63&sc=%7B%22pmo%22%3A%22https%3A%2F%2Fadobe.sharepoint.com%22%2C%22pmshare%22%3Atrue%7D&wdlcid=en-US&ctp=LeastProtected&rct=Normal&csiro=1&wdredirectionreason=Unified_SingleFlush&wdorigin=Other#sort). |
| lang | conjunto de cadenas | No | Preferencias de configuración regional ordenadas para el texto de respuesta, por ejemplo [&quot;en_US&quot;,&quot;fr_FR&quot;]. |
| queryMatchType | cadena | No | Establezca phrase_prefix para que coincida con el inicio de las frases, lo que se adapta a typeahead. Cualquier otro valor, o ningún valor, utiliza la estrategia predeterminada. |
| includeOrQueryInSearch | booleano | No | Valor predeterminado: true. Amplía la coincidencia de texto predeterminada para que también aparezcan resultados que coincidan con algunas de las palabras. No tiene ningún efecto en el modo de lista o con phrase_prefix. |

**Búsqueda de texto.** Una consulta de texto busca nombres y descripciones traducidos en distintas configuraciones regionales, incluidos los nombres de aptitudes y catálogos. El nombre coincide con el rango superior al de la descripción.

**Localización.** lang selecciona el idioma del texto en la respuesta. No limita qué campos localizados pueden coincidir. La API compara las dos primeras letras de cada preferencia en orden y vuelve al primer valor no vacío disponible. Un campo localizado puede ser una cadena vacía. Para descripciones generales y largas, la configuración regional predeterminada es en_US.

#### Ordenar

| **Campo** | **Tipo** | **Descripción** |
|----|----|----|
| name | cadena | Campo por el que ordenar. dateCreated y publishDate son alias admitidos para las fechas de creación y publicación. |
| orden | cadena | asc o desc, sin distinción de mayúsculas y minúsculas. |

Si se omite la ordenación, las búsquedas de texto devuelven los resultados en orden de relevancia. Solo publishDate y dateCreated son campos de ordenación documentados. Otros campos no se validan y un campo no admitido o un orden no válido puede provocar un error en la solicitud.

#### Filtros

Todas las claves de filtro distinguen mayúsculas de minúsculas.

| **Campo** | **Tipo** | **Combinación** |
|----|----|----|
| términos | objeto: clave de filtro → conjunto de cadenas | O dentro de una clave. Y a través de teclas. |
| término | objeto: clave de filtro → cadena | Filtros de un solo valor. |
| rango | objeto: clave de filtro → conjunto de objetos de rango | O entre intervalos para la misma clave. Y a través de teclas. |

**filters.terms keys**

Todos los valores son matrices de cadenas, incluidos los identificadores numéricos y los niveles.

| **Clave** | **Valores y comportamiento** |
|----|----|
| loType | curso, aprendizaje, programa, certificación, jobAid. |
| loId | Hasta **25** identificadores escritos, por ejemplo course:101. Se aceptan ID vacíos, pero pueden coincidir con más de un tipo. Los ID desconocidos no devuelven un error. No coinciden con nada. |
| etiquetas | Cadenas de etiqueta exactas. |
| autores | El autor **ID** no muestra los nombres. |
| deliveryType | Clase, Clase virtual, Combinado, Ritmo personalizado, Actividad. |
| loSkillNames | Nombres de aptitudes exactos. |
| loSkillLevels | Cadenas de ID de nivel de aptitud. |
| catalogNames | Nombres de catálogos. Solo coinciden los catálogos habilitados. Los nombres desconocidos no coinciden. |
| ciudades | Nombres de ciudades exactos. El campo de respuesta se denomina ciudad. |
| disponibilidad | seatAvailable, waitlistAvailable. Varios valores se combinan con O. Las clases, las clases virtuales y los cursos combinados deben tener una instancia con el indicador. Otros objetos de aprendizaje pasan este filtro. |
| recommendationRoleNames | Nombres de roles de recomendación exactos. |
| recommendationProductNames | Nombres de productos de recomendación exactos. |
| recommendationRoleLevels | Cadenas de nivel de función de recomendación. |
| recommendationProductLevels | Cadenas de nivel de producto de recomendación. |

Los nombres y niveles de roles y productos se filtran de forma independiente. Filtrar por un nombre y un nivel no significa que el nivel pertenezca a ese nombre.

**filters.term keys**

| **Clave** | **Valor** | **Comportamiento** |
|----|----|----|
| enrollmentDeadlinePassed | Cadena &quot;true&quot; o &quot;false&quot; | A pesar del nombre, &quot;true&quot; mantiene los objetos de aprendizaje cuyo último plazo de inscripción no ha pasado o que no tienen plazo. &quot;false&quot; no añade ninguna restricción. Enviar una cadena, no un booleano JSON. |

**filters.range keys**

Cada objeto de rango tiene campos de cadena opcionales gt, gte, lt y lte. Se trata de límites inferiores y superiores exclusivos e inclusivos.

| **Clave** | **Formato enlazado** |
|----|----|
| duración | Cadena numérica, en la misma unidad que el campo de respuesta de duración. |
| publishDate | Cadena de fecha y hora. |
| dateCreated | Cadena de fecha y hora. |
| AverageRating | Cadena numérica en una escala de 0 a 5, por ejemplo &quot;4.5&quot;. |
| ratingCount | Cadena numérica. |
| price | Cadena numérica. La API no proporciona ninguna moneda ni convierte monedas. |
| sessionStartTime | Cadena de fecha y hora, coincidente con las horas de inicio de la sesión. |
| sessionEndTime | Cadena de fecha y hora, coincidente con las horas de fin de sesión. |

**Formato de fecha y hora:** aaaa-MM-dd&#39;T&#39;HH:mm:ss.SS&#39;Z&#39;, por ejemplo 2026-11-01T00:00:00.000Z. Utilice UTC.

**Reglas de intervalo**

* Utilice como máximo un límite inferior (gt o gte) y un límite superior (lt o lte) por rango. No combine gt con get, o lt con lte.
* Los intervalos de sesión requieren **sessionStartTime y sessionEndTime, con un objeto de intervalo no vacío cada uno.**
* Los límites de inicio de sesión no pueden ser anteriores al inicio del día actual (UTC).
* Cuando se proporciona un límite inferior de inicio, el intervalo hasta el límite final más reciente no puede ser negativo y no puede exceder de **366 días naturales**.

#### Ejemplo de solicitud

```
BASE_URL='https://search.example.com/almsearch/api/v1/stage1/950001/REPLACE_WITH_UUID'
curl --request POST "$BASE_URL/search?page=0&size=10" 
--header 'Content-Type: application/json' 
--header 'Accept: application/json' 
--data '{
"query": "leadership",
"lang": ["en_US"],
"queryMatchType": "phrase_and_match",
"includeOrQueryInSearch": true,
"filters": {
"terms": {
"loType": ["course"],
"deliveryType": ["Self Paced"]
},
"range": {
"averageRating": [{"gte": "4.0"}]
}
},
"sort": {"name": "publishDate", "order": "desc"}
}'
```

Para mostrar objetos de aprendizaje, envíe `{"filters":{},"lang":["en_US"]}` a la misma dirección URL.

#### Respuesta

| **Campo** | **Tipo** | **Descripción** |
|----|----|----|
| resultados | matriz de PublicSearchResponse | La página actual. [] si nada coincide. |
| solicitud | objeto | La solicitud tal como la interpretó el servicio, incluidos los valores predeterminados. No es necesariamente idéntico a lo que enviaste. |
| uno mismo | cadena | Dirección URL absoluta de la página actual. |
| siguiente | cadena | Dirección URL de la página siguiente. Se omite cuando la página contiene menos resultados que el tamaño. Una última página completa todavía puede incluir siguiente y, a continuación, no devuelve ningún resultado. |
| contar | entero | Número total de coincidencias, no la longitud de página. Para conjuntos de resultados muy grandes, el total puede ser aproximado. |

Para obtener la siguiente página, envía una **solicitud de POST con el mismo cuerpo** a la siguiente URL. No enviar una solicitud de GET. La siguiente dirección URL mantiene la página y el tamaño y no conserva otros parámetros de consulta.

```
{
"results": [
{
"loId": "course:101",
"loType": "course",
"status": "Published",
"name": "Leadership foundations",
"briefDescription": "Build leadership skills.",
"deliveryType": "Self Paced",
"duration": 3600,
"authors": ["Example Author"],
"tags": ["leadership"],
"catalogInfo": [{"id": "10", "name": "Default Catalog"}]
}
],
"request": {
"filters": {},
"lang": ["en_US"],
"includeOrQueryInSearch": true
},
"self": "<https://search.example.com/almsearch/api/v1/stage1/950001/REPLACE_WITH_UUID/search?page=0&size=10>",
"count": 1
}
```

### GET /filterableData

Devuelve los valores de filtro que existen en la cuenta. Utilícelo para crear controles de filtro. No está condicionado a una consulta de búsqueda. No toma parámetros y no está paginado.

`GET {baseUrl}/filterableData`

`curl "$BASE_URL/filterableData" --header 'Accept: application/json'`

#### Respuesta

| **Campo** | **Tipo** | **Descripción** |
|----|----|----|
| términos | objeto: clave de filtro → conjunto de cadenas | Filtros de varios valores disponibles. |
| rango | objeto: clave de filtro → conjunto de cadenas | Valores distintos que existen. No se trata de límites mínimos y máximos ni de depósitos predefinidos. |
| término | objeto: clave de filtro → conjunto de cadenas | Datos de filtro de un solo valor disponibles. |

Cada filtro devuelve hasta **1000** valores distintos. No hay filtros sin valores. terms.Availability contiene siempre seatAvailable y waitlistAvailable. range.AverageLos valores de clasificación utilizan una escala decimal 0-5.

```
{
"terms": {
"loType": ["course", "learningProgram"],
"deliveryType": ["Self Paced"],
"tags": ["leadership"],
"catalogNames": ["Default Catalog"],
"loId": ["course:101", "learningProgram:102"],
"availability": ["seatAvailable", "waitlistAvailable"]
},
"range": {
"duration": ["3600"],
"averageRating": ["4.5"],
"ratingsCount": ["12"]
},
"term": {}
}
```

**Importante:** No pases todos los valores de faceta devueltos directamente a los filtros /search. En concreto, los valores authors son nombres para mostrar, pero el filtro de búsqueda authors espera ID de autor. Los valores de fecha límite de inscripción son fechas límite, no las cadenas &quot;true&quot; y &quot;false&quot; que espera el filtro enrollmentDeadlinePassed.

Si el UUID no es válido, el extremo devuelve HTTP 401 con .

### GET /learningObjectIds

Enumera los identificadores escritos de objetos de aprendizaje públicos. No toma parámetros y no está paginado.

`GET {baseUrl}/learningObjectIds`

`bash`

`curl "\$BASE_URL/learningObjectIds" --header 'Accept: application/json'`

#### Respuesta

| **Campo** | **Tipo** | **Descripción** |
|----|----|----|
| loIds | conjunto de cadenas | Identificadores de tipo distintos, como course:101, learningProgram:102, certification:103 y jobAid:104. [] si no hay ninguno. |

El extremo devuelve un máximo de **10 000** ID, por lo que no se garantiza que sea una exportación completa. No se garantiza ningún pedido.

```
{
"loIds": ["course:101", "learningProgram:102", "jobAid:104"]
}
```

### GET /loSummary

Devuelve los datos de puestos y listas de espera de cada instancia de un curso.

`GET {baseUrl}/loSummary?loId=course%3A101`

| **Parámetro de consulta** | **Tipo** | **Obligatorio** | **Descripción** |
|----|----|----|----|
| loId | cadena | Sí | El identificador escrito de un curso, por ejemplo course:101. La API utiliza la parte situada después del último signo de dos puntos como ID del curso. |

```
curl --get "$BASE_URL/loSummary"
--data-urlencode 'loId=course:101'
--header 'Accept: application/json'
```

#### Respuesta

| **Campo** | **Tipo** | **Descripción** |
|----|----|----|
| resultados | matriz de LOSummaryResponseEntity | Hasta **1000** resúmenes de instancias. No paginado. |
| contar | entero | Coincidencias totales. Puede exceder el número de entradas devueltas. |

```
{
"results": [
{
"instanceId": "201",
"courseId": "101",
"accountId": "950001",
"seatConsumed": 15,
"seatLimit": 20,
"waitlistLimit": null,
"waitlistCount": 0,
"seatAvailable": true,
"waitlistAvailable": true
}
],
"count": 1
}
```

Si no coincide nada, la respuesta es `{"results":[],"count":0}`. Si se omite loId, el extremo devolverá HTTP 400. Si el UUID no es válido, devuelve HTTP 401 con `{"results":null,"count":0}`.

Este punto final comprueba el UUID, la cuenta y el curso. No comprueba si el curso está disponible a través del catálogo público. Use `search` para buscar cursos públicos.

Una respuesta HTTP 200 con un cuerpo vacío o parcial no siempre prueba que todas las búsquedas se han realizado correctamente.

### POST /categorías

Obtiene catálogos, funciones de recomendación y productos de recomendación.

```
POST {baseUrl}/categories
Content-Type: application/json
```

#### Cuerpo de la solicitud

| **Campo** | **Tipo** | **Predeterminado** | **Descripción** |
|----|----|----|----|
| includeCatalogInfo | booleano | falso | Incluir catálogos. |
| includeRecommendationsRoles | booleano | falso | Incluir funciones de recomendación. |
| includeRecommendationsProducts | booleano | falso | Incluir productos de recomendación. |
| catalogIds | conjunto de cadenas | Ninguno | Devolver sólo estos catálogos, por ejemplo [&quot;10&quot;,&quot;11&quot;]. |
| roleIds | conjunto de cadenas | Ninguno | Devolver sólo estos roles. Acepta &quot;923&quot; o &quot;recommendationRole:924&quot;. |
| productIds | conjunto de cadenas | Ninguno | Devolver solo estos productos. Acepta &quot;23&quot; o &quot;recommendationProduct:24&quot;. |
| lang | cadena | Ninguno | Aceptado, pero no cambia la respuesta actualmente. |
| página | entero | 0 | Página basada en cero, aplicada por separado a cada lista de categorías que no se filtra por Id. |
| talla | entero | 10 | Tamaño de página para cada lista de categorías, no para toda la respuesta. |

Comportamiento que debe conocer:

* {} devuelve {}. Una lista de ID no activa su indicador de inclusión. Establezca la bandera también.
* Una lista de Id. no vacía **omite la paginación** para su categoría, hasta 10 000 entradas. Una lista vacía significa que no hay ningún filtro de ID.
* Para los ID de función y de producto, la API utiliza la parte situada después de los dos últimos puntos y solo si es numérica. Descarta las entradas no válidas. Una lista no vacía que sólo contiene identificadores no válidos no devuelve ninguna entrada. No vuelve a ser una lista sin filtrar.
* El orden de respuesta no sigue el orden de solicitud.

#### Ejemplo de solicitud

```
{
"includeRecommendationRoles": true,
"includeRecommendationProducts": true,
"includeCatalogInfo": true,
"catalogIds": ["10"],
"roleIds": ["recommendationRole:923"],
"productIds": ["recommendationProduct:23"],
"lang": "en_US",
"page": 0,
"size": 10
}
```

#### Respuesta

| **Campo** | **Tipo** | **Descripción** |
|----|----|----|
| catalogInfo | matriz de CatalogInfo | Presente solo cuando se solicite y no vacío. Activado, solo catálogos públicos. |
| recommendationRoles | matriz de RecommendationsRoleInfo | Presente solo cuando se solicite y no vacío. |
| recommendationProducts | matriz de RecommendationsRoleInfo | Presente solo cuando se solicite y no vacío. Misma forma que las funciones. |

Las funciones y los productos proceden de los objetos de aprendizaje visibles a través del catálogo público. Sin un filtro de ID, las entradas tienen un nombre y niveles, y no tienen id. Con un filtro de Id., los Id. se devuelven como `recommendationRole`:<id> y `recommendationProduct`:<id>. Cada función recibe el mismo conjunto de niveles para toda la cuenta. Los niveles no se asignan por nombre de función. Lo mismo se aplica a los productos.

```
{
"catalogInfo": [
{"id": "10", "name": "Leadership", "description": "Leadership learning"}
],
"recommendationRoles": [
{"id": "recommendationRole:923", "name": "Manager", "levels": ["1", "2"]}
],
"recommendationProducts": [
{"id": "recommendationProduct:23", "name": "Example Product", "levels": ["1"]}
]
}
```

Si no hay entradas, la respuesta es {}. Si el UUID no es válido, el extremo devuelve HTTP 401. Un error inesperado devuelve HTTP 500 con .

```
curl --request POST "$BASE_URL/categories"
--header 'Content-Type: application/json'
--data '{"includeCatalogInfo":true,"page":0,"size":10}'
```

### POST /searchfilters

Sugiere nombres de catálogo, aptitud y etiqueta a medida que escribe un visitante. No busca objetos de aprendizaje.

```
POST {baseUrl}/searchfilters
Content-Type: application/json
```

#### Cuerpo de la solicitud

| **Campo** | **Tipo** | **Predeterminado** | **Descripción** |
|----|----|----|----|
| consulta | cadena | Ninguno | El texto escrito hasta ahora. Si es null o está vacío, el extremo devuelve HTTP 200 con . El servicio reduce las mayúsculas y recorta la consulta. |
| filterLoType | cadena | Ninguno | Obligatorio cuando la consulta tiene un valor. catálogo, aptitud, etiqueta o una combinación separada por comas. No distingue mayúsculas de minúsculas. |
| talla | entero | 10 | Máximo de coincidencias obtenidas **para cada tipo**, no la longitud total de la respuesta. |

Se quitan los tipos duplicados. Los tipos desconocidos se omiten cuando al menos un tipo válido permanece. Si no queda ningún tipo válido, el extremo devuelve HTTP 500 con . Si filterLoType falta o está vacío para una consulta no vacía, el extremo devuelve HTTP 400.

No confíe en que una consulta de solo espacio en blanco se comporte como una cadena vacía.

#### Respuesta

| **Campo** | **Tipo** | **Descripción** |
|----|----|----|
| catálogos | conjunto de cadenas | Nombres de catálogos. Presente solo si ha solicitado el catálogo. |
| aptitudes | conjunto de cadenas | Nombres de aptitudes. Presente solo si ha solicitado una aptitud. |
| etiquetas | conjunto de cadenas | Nombres de etiquetas. Presente solo si ha solicitado la etiqueta. |

Un tipo solicitado sin coincidencias devuelve []. Se omite el tipo que no solicitó. Los resultados son nombres, no ID. El servicio limita las coincidencias por tamaño antes de eliminar los nombres duplicados, por lo que puede obtener menos nombres distintos que el tamaño. No se proporciona ningún pedido, recuento ni paginación.

La coincidencia utiliza el inicio de la frase escrita. Los nombres de catálogo proceden de catálogos públicos habilitados. Las aptitudes y etiquetas no se limitan a los objetos de aprendizaje en una búsqueda actual.

```
curl --request POST "$BASE_URL/searchfilters"
--header 'Content-Type: application/json'
--data '{"query":"lead","filterLoType":"catalog,skill,tag","size":10}'
```

```
{
"catalogs": ["Leadership"],
"skills": ["Leadership fundamentals"],
"tags": ["leadership"]
}
```

### Esquemas de respuesta

#### PublicSearchResponse

Se omiten los campos sin valor. Los campos que aparecen dependen del tipo de objeto de aprendizaje y sus datos.

| **Campo** | **Tipo** | **Descripción** |
|----|----|----|
| loId | cadena | Id. escrito, \&lt;loType\>:\&lt;id\>. |
| loType | cadena | curso, aprendizaje, programa, certificación o ayuda de trabajo. |
| el estado del objeto | cadena | Publicado. |
| name | cadena | Nombre localizado. Puede ser una cadena vacía. |
| descripción | cadena | Información general localizada para cursos, rutas de aprendizaje y certificaciones. No rellenado para ayudas de trabajo. |
| shortDescription | cadena | Descripción corta localizada. Puede ser una cadena vacía. |
| deliveryType | cadena | Clase, Clase virtual, Combinado, Con ritmo personalizado o Actividad. Se devuelve un valor sin formato desconocido. |
| duración | entero | Duración, sin conversión de unidades. |
| publishDate | cadena | Fecha de publicación. |
| dateCreated | cadena | Fecha de creación. |
| autores | conjunto de cadenas | Nombres para mostrar del autor. [] si no hay ninguno. El filtro de autores utiliza ID. |
| etiquetas | conjunto de cadenas | Etiquetas, para cursos y ayudas de trabajo. |
| loSkillNames | conjunto de cadenas | Nombres de aptitudes. |
| loSkillLevels | conjunto de cadenas | ID de nivel de aptitud, no etiquetas de visualización. |
| AverageRating | Días | Valoración media de cursos y rutas de aprendizaje. Consulte [Notas de uso](https://word-edit.officeapps.live.com/we/wordeditorframe.aspx?new=1&ui=en-US&rs=en-US&mscc=1&hid=70F851A2-90AA-0001-383D-04A932A38E59&wopisrc=https%3A%2F%2Fadobe.sharepoint.com%2Fsites%2FD-ALP%2F_vti_bin%2Fwopi.ashx%2Ffiles%2Fbdc33f847de7467794be30f88524d995&wdenableroaming=1&jsapi=1&jsapiver=inline&corrid=4f2836e3-4a21-a03e-e084-535bf4331d78&usid=4f2836e3-4a21-a03e-e084-535bf4331d78&newsession=1&sftc=1&uih=sharepointcom&uihit=docaspx-inline&muv=1&ats=PairwiseBroker&cac=1&sams=1&mtf=1&sfp=1&sdp=1&hch=1&hwfh=1&dchat=1&afdflight=63&sc=%7B%22pmo%22%3A%22https%3A%2F%2Fadobe.sharepoint.com%22%2C%22pmshare%22%3Atrue%7D&wdlcid=en-US&ctp=LeastProtected&rct=Normal&csiro=1&wdredirectionreason=Unified_SingleFlush&wdorigin=Other#usage-notes). |
| ratingCount | entero | Número de valoraciones para cursos y rutas de aprendizaje. |
| thumbnailImageUrl | cadena | URL de miniatura. |
| loInstances | matriz de [LOInstance](https://word-edit.officeapps.live.com/we/wordeditorframe.aspx?new=1&ui=en-US&rs=en-US&mscc=1&hid=70F851A2-90AA-0001-383D-04A932A38E59&wopisrc=https%3A%2F%2Fadobe.sharepoint.com%2Fsites%2FD-ALP%2F_vti_bin%2Fwopi.ashx%2Ffiles%2Fbdc33f847de7467794be30f88524d995&wdenableroaming=1&jsapi=1&jsapiver=inline&corrid=4f2836e3-4a21-a03e-e084-535bf4331d78&usid=4f2836e3-4a21-a03e-e084-535bf4331d78&newsession=1&sftc=1&uih=sharepointcom&uihit=docaspx-inline&muv=1&ats=PairwiseBroker&cac=1&sams=1&mtf=1&sfp=1&sdp=1&hch=1&hwfh=1&dchat=1&afdflight=63&sc=%7B%22pmo%22%3A%22https%3A%2F%2Fadobe.sharepoint.com%22%2C%22pmshare%22%3Atrue%7D&wdlcid=en-US&ctp=LeastProtected&rct=Normal&csiro=1&wdredirectionreason=Unified_SingleFlush&wdorigin=Other#loinstance) | Instancias, para cursos, rutas de aprendizaje y certificaciones. Omitido por ayudas de trabajo. |
| catalogInfo | matriz de [CatalogInfo](https://word-edit.officeapps.live.com/we/wordeditorframe.aspx?new=1&ui=en-US&rs=en-US&mscc=1&hid=70F851A2-90AA-0001-383D-04A932A38E59&wopisrc=https%3A%2F%2Fadobe.sharepoint.com%2Fsites%2FD-ALP%2F_vti_bin%2Fwopi.ashx%2Ffiles%2Fbdc33f847de7467794be30f88524d995&wdenableroaming=1&jsapi=1&jsapiver=inline&corrid=4f2836e3-4a21-a03e-e084-535bf4331d78&usid=4f2836e3-4a21-a03e-e084-535bf4331d78&newsession=1&sftc=1&uih=sharepointcom&uihit=docaspx-inline&muv=1&ats=PairwiseBroker&cac=1&sams=1&mtf=1&sfp=1&sdp=1&hch=1&hwfh=1&dchat=1&afdflight=63&sc=%7B%22pmo%22%3A%22https%3A%2F%2Fadobe.sharepoint.com%22%2C%22pmshare%22%3Atrue%7D&wdlcid=en-US&ctp=LeastProtected&rct=Normal&csiro=1&wdredirectionreason=Unified_SingleFlush&wdorigin=Other#cataloginfo) | Catálogos que contienen el objeto de aprendizaje. |
| ciudad | conjunto de cadenas | Ciudades, por cursos. El nombre de la propiedad es singular. |
| recommendationRoles | conjunto de objetos | Funciones de recomendación: id, nombre, niveles. Se omite si está vacío. |
| recommendationProducts | conjunto de objetos | Productos de recomendación: id, nombre, niveles. Se omite si está vacío. |

En `recommendationRoles` y `recommendationProducts`, los nombres y los niveles no están emparejados. Cada nombre recibe el conjunto combinado de niveles para ese objeto de aprendizaje. No utilice un id. que contenga valores nulos, como `recommendationRole:null`.

#### LOInstance

| **Campo** | **Tipo** | **Descripción** |
|----|----|----|
| id | cadena | ID de instancia. |
| name | cadena | Nombre de instancia. |
| el estado del objeto | cadena | Activo, Retirado o Eliminado. |
| price | Días | El precio del objeto de aprendizaje, repetido en cada instancia. No es un precio aparte para cada caso. |

#### LOSummaryResponseEntity

| **Campo** | **Tipo** | **Descripción** |
|----|----|----|
| instanceId | cadena | ID de instancia. |
| courseId | cadena | ID del curso. |
| accountId | cadena | ID de cuenta. |
| seatConsumed | entero | Asientos en uso. 0 en caso de ausencia. |
| seatLimit | entero o nulo | Siempre regresaba. nulo significa ilimitado. |
| waitlistLimit | entero o nulo | Siempre regresaba. nulo significa ilimitado. |
| waitlistCount | entero | Número de alumnos en la lista de espera. 0 en caso de ausencia. |
| seatAvailable | booleano | Si hay asientos disponibles. Omitido si se desconoce. |
| waitlistAvailable | booleano | Si la lista de espera acepta alumnos. Omitido si se desconoce. |

#### CatalogInfo

| **Campo** | **Tipo** | **Descripción** |
|-------------|----------|----------------------------------------------------|
| id | cadena | ID de catálogo. |
| name | cadena | Nombre del catálogo. |
| descripción | cadena | Descripción del catálogo. Devuelto sólo por `categories`. |

#### RecommendationsRoleInfo y RecommendationsProductInfo

Ambos utilizan este esquema en `categories` respuestas.

| **Campo** | **Tipo** | **Descripción** |
|----|----|----|
| id | cadena | ID de prefijo. Se devuelve sólo cuando se filtra por Id. |
| name | cadena | Función o nombre del producto. |
| niveles | conjunto de cadenas | Niveles distintos para la categoría en toda la cuenta. Puede estar vacía. |

### Errores

La API no utiliza un formato de error por cada error. Algunos errores devuelven un objeto de error JSON, otros devuelven un objeto de respuesta vacío y otros devuelven una respuesta HTTP 401 sencilla cuyo cuerpo depende del servidor.

#### Objeto de error

| **Campo** | **Tipo** | **Descripción** |
|----|----|----|
| el estado del objeto | cadena | Nombre del estado, por ejemplo BAD_REQUEST o UNAUTHORIZED. El código de estado HTTP es el estado real. |
| código | cadena | Código de error opcional. |
| título | cadena | Resumen. |
| detalle | cadena | Detalle opcional. |
| origen | objeto | Opcional. {&quot;info&quot;:&quot;\&lt;parameterName\>&quot;}. |

```
{
"status": "BAD_REQUEST",
"code": "SIZE_ERROR",
"title": "Page size exceeded",
"detail": "The max supported value for the page size is 1000"
}
```

#### Errores

| **Causa** | **estado HTTP** | **Respuesta** |
|----|----|----|
| Falta el cuerpo, JSON mal formado o un campo de tipo incorrecto | 400 | Objeto de error, título Cuerpo de solicitud no válido. |
| loId falta en /loSummary | 400 | Objeto de error, título Falta parámetro, source.info establecido en loId. |
| tamaño superior a 1000 en /search | 400 | Objeto de error, código SIZE_ERROR, título Tamaño de página excedido. |
| Más de 25 valores en filters.terms.loId | 400 | Objeto Error, código SIZE_ERROR, título Demasiados IdLo. |
| Clave desconocida en filters.term, filters.terms o filters.range | 400 | Objeto de error, código UNSUPPORTED_FILTER. |
| Intervalo de sesión o fecha no válido | 400 | Objeto de error. Algunos errores definen el código RANGE_ERROR. |
| Otras entradas no válidas, como un parámetro de consulta no numérico o una ordenación no válida | 400 | Objeto Error, título Error genérico. Compruebe sus datos. |
| Consulta no vacía sin filterLoType en /searchfilters | 400 | Error simple. El cuerpo depende del servidor. |
| UUID no válido en /search, /categories o /searchfilters | 401 | Error simple. El cuerpo depende del servidor. |
| UUID no válido en /filterableData | 401 | {} |
| UUID no válido en /loSummary | 401 | {&quot;results&quot;:null,&quot;count&quot;:0} |
| solicitud /searchfilters sin tipo válido | 500 | {} |
| Error inesperado en /categories o /searchfilters | 500 | {} |
| Una búsqueda que falla dentro del servicio | A menudo 200 | Cuerpo vacío o parcial. |

El cliente no debería requerir que todos los cuerpos que no sean de 2xx coincidan con el objeto de error. Los errores que se producen antes de que la solicitud llegue a la API, como los errores de enrutamiento y negociación de contenido, pueden devolver otros cuerpos.

### Almacenamiento en caché

Las respuestas de todos los extremos excepto `learningObjectIds` se pueden almacenar en caché en el servidor. De forma predeterminada, las respuestas almacenadas en caché duran unos 15 minutos. Por lo tanto, los cambios que realice en Adobe Learning Manager pueden tardar en aparecer en las respuestas de la API.

| **Punto final** | **Las solicitudes comparten una respuesta en caché con el mismo** |
|-----------------|-----------------------------------------------------------|
| /search | Cuenta, cuerpo de la solicitud, página y tamaño. |
| /filterableData | Cuenta. |
| /loSummary | Account y loId. |
| /categories | UUID y cuerpo de la solicitud, **excepto la página**. |
| /searchfilters | UUID y cuerpo de la solicitud. |

### Límites de API

| **Elemento** | **Límite** |
|----|----|
| tamaño de búsqueda | 1000 |
| filters.terms.loId values | 25 |
| Intervalo de sesiones | 366 días naturales |
| filterableValores de datos por filtro | 1000 |
| learningObjectIds IDs | 10,000 |
| entradas loSummary | 1000 |
| categorías entradas para una categoría filtrada por ID o sin filtrar | 10,000 |
| searchfilters tamaño predeterminado | 10 por tipo |

Ningún extremo devuelve un cursor de exportación completa. No utilice estos puntos finales para exportar todos los objetos de aprendizaje.

### Recomendación de uso

* **Filtros no compatibles.** No utilice catalogLabelIds, andOfOrTerms o compositeMatch. No se admiten.
* Escala de **clasificaciones.** El filtro AverageRating y filterableData utilizan una escala de 0 a 5. Es posible que el valor promedio de clasificación de los resultados de búsqueda no utilice la misma escala.
* **Cuenta.** count puede ser mayor que el número de elementos que devuelve la respuesta. La API omite los elementos que no puede analizar.
* **Resultados vacíos.** Un resultado vacío no siempre es la prueba de que nada coincide. Un error de búsqueda puede producir un resultado vacío con HTTP 200.
* **Campos que no están rellenados.** Los campos como bannerImageUrl, catalogLabels y las fechas límite de inscripción y finalización de las instancias no se devuelven actualmente. No construyas a partir de ellos.
* **Segmento de entorno.** env forma parte de la ruta, pero no cambia los datos que devuelve la API.
* **Dominios y dirección URL del servicio.** Utilice la **dirección URL del servicio de búsqueda** de la sección **Entrega de datos**. Solo los dominios de **Permitir dominios enumerados** pueden llamar a los puntos finales desde la interfaz de usuario.
