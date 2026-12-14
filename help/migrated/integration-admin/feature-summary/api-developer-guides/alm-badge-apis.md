---
title: 'API de insignia de Adobe Learning Manager: Guía del desarrollador'
description: Muestra los logros de los alumnos y conecta las insignias obtenidas con tus experiencias de aprendizaje.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: badge
endpoint_count: 5
http_methods:
  - GET
source-git-commit: fd7dd17f95d1d3f3483c6d25455e1a6f60909474
workflow-type: tm+mt
source-wordcount: '11148'
ht-degree: 1%
---

# API de insignia de Adobe Learning Manager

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

Incorpora los logros de los alumnos a las experiencias que creas. Las API de insignia de Adobe Learning Manager le ayudan a mostrar colecciones de insignias, mostrar las credenciales obtenidas y conectar la información de logros con el portal de aprendizaje, la plataforma de talentos o las herramientas de creación de informes.

Utilice esta guía para comprender la configuración de la insignia, elegir la API de administrador o de alumno adecuada, leer información relacionada con `include` y resolver problemas comunes. Los cinco puntos finales de esta guía recuperan información de insignia; la creación y configuración de insignias se administran en Adobe Learning Manager.

**Antes de comenzar:** Registre la aplicación, obtenga un token de acceso con los permisos necesarios y use el host de API para la región de su cuenta.

[Abra la referencia de la API Swagger de la región de su cuenta](#test-in-the-swagger-api-reference).

## Índice

1. [Qué es la función de insignias y quién la configura](#what-is-the-badges-feature-and-who-sets-it-up)
2. [Donde los alumnos ven insignias en la IU](#where-do-the-learners-see-badges-on-the-ui)
3. [La familia de API de insignias: visión general](#the-badge-api-family-overview)
4. [Convenciones comunes utilizadas por cada punto final](#common-conventions-used-by-every-endpoint)
5. [Referencia: tablas de campos de objeto](#reference-object-field-tables)
6. [Extremo 1: GET/insignias](#endpoint-1-get-badges)
7. [Extremo 2: GET /badges/{id}](#get-badges)
8. [Extremo 3: GET /users/{userId}/userBadges](#get-user-badges)
9. [Extremo 4: GET /users/{userId}/userBadges/{id}](#get-users-userbadges)
10. [Extremo 5: GET /users/{userId}/learningObjects/{loId}/userBadges](#get-users-learning-objects)
11. [Por qué no hay POST/PATCH para las insignias](#why-there-is-no-postpatch-for-badges)
12. [Ámbito del administrador frente a ámbito del alumno: ¿qué es realmente diferente?](#admin-scope-vs-learner-scope-whats-actually-different)
13. [Notas importantes de uso](#important-usage-notes)
14. [Comparar los resultados de la interfaz de usuario y la API](#compare-the-ui-and-api-results)
15. [Crea experiencias con insignias](#build-badge-experiences)
16. [Conectar insignias con datos de aprendizaje](#connect-badges-with-learning-data)
17. [Resolver problemas comunes](#resolve-common-issues)
18. [Preguntas más frecuentes](#faq)

Para conocer las claves JSON exactas y los pasos de expansión de llamada limpia, consulte [Usar include para recuperar información relacionada](#use-include-to-retrieve-related-information).

## Referencia rápida

| # | Método | Trazado | Recurso | Propósito | Token del alumno | Token de administrador | `include` | `ids` | Paginación |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | GET | `https://learningmanager.adobe.com/primeapi/v2/badges` | `badge` | Mostrar el catálogo de insignias | ✅ | ✅ | ❌ | ✅ (máximo 10) | offset |
| 2 | GET | `https://learningmanager.adobe.com/primeapi/v2/badges/{id}` | `badge` | Obtener una definición de insignia | ✅ | ✅ | ❌ | — | — |
| 3 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges` | `userBadge` | Mostrar registros de insignia de un usuario (obtenido cuando `dateAchieved` está presente) | Solo ✅ | ✅ cualquier usuario | ✅ | ✅ (máximo 10) | Alumno: offset; Administrador: cursor |
| 4 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges/{id}` | `userBadge` | Obtener un registro de insignia (obtenido cuando `dateAchieved` está presente) | Solo ✅ | ✅ cualquier usuario | ✅ | — | — |
| 5 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/learningObjects/{loId}/userBadges` | `userBadge` | Registros de insignia para un usuario y un objeto de aprendizaje (obtenidos cuando `dateAchieved` está presente) | ❌ | ✅ cualquier usuario | ✅ | ❌ | Administrador: cursor |

**Límites de claves:** tamaño de página predeterminado **10** (algunas listas aceptan hasta 100 cuando no se usa `include`; cualquier solicitud con `include` está limitada a 10) · `ids` máximo **10** · cada ruta de `include` máximo **7** segmentos separados por puntos · la validación y algunos errores de registro que faltan devuelven **HTTP 400**; Los errores de las funciones de API devuelven **HTTP 401** y pueden producirse otros estados; inspeccione el estado y los campos de error disponibles a la vez.

## ¿Qué es la función de insignias y quién la configura?

Una **insignia** en Adobe Learning Manager (ALM) es una credencial digital pequeña que se puede compartir (un icono más un nombre) que se concede a un alumno como reconocimiento por un logro. Las insignias son uno de los **logros** de ALM, junto con los certificados.

Las definiciones de insignia las configura un **administrador**, nunca los configuran los alumnos ni a través de esta API pública.

### Flujo de trabajo de administrador

1. **Cree la insignia.**
En la IU de administración, abre **Insignias** en el panel izquierdo y crea una insignia poniéndole un nombre y cargando una imagen. En este momento, la insignia existe como un objeto independiente en el catálogo de insignias de la cuenta; todavía no está asociada a nada. Consulte la ayuda de Adobe Learning Manager para ver los formatos y tamaños de imagen admitidos.

2. **Adjunte la insignia a algo que un alumno pueda lograr.** Una insignia solo adquiere sentido una vez vinculada a una de las siguientes categorías:

   | Adjuntar destino | Dónde está configurado. |
   | --- | --- |
   | **Curso** | La configuración de **insignia** en la instancia del curso (por ejemplo, la instancia predeterminada) |
   | **Programa de aprendizaje** | Configuración de insignia al editar la instancia del programa de aprendizaje |
   | **Certificación** | La configuración de logros de la certificación, junto con la configuración de certificados |
   | **Nivel de aptitud** | Por nivel dentro de una aptitud (consulte a continuación) |

   **Niveles de aptitudes:** La función Aptitudes de ALM permite a un administrador definir varios niveles de competencia dentro de una aptitud (por ejemplo, Nivel 1, Nivel 2 y Nivel 3, o sus propios nombres de nivel). Se puede adjuntar una insignia diferente a cada nivel para que los alumnos avancen visiblemente por una &quot;escala de insignias&quot; a medida que avanzan en una aptitud.

3. **Retirar (o restablecer) una insignia.**
El estado del ciclo de vida de una insignia es **Activo**, **Retirado** o **Eliminado**. Retirar una insignia:
   - **no** lo elimina;
   - tiene por objeto impedir que se adjunte a nuevos cursos, programas, certificaciones o niveles de cualificación;
   - Todavía se devuelve a los alumnos a través de la API (las llamadas de la API de alumno devuelven insignias Activas y Retiradas).

   Confirme en su propia cuenta cómo afecta la retirada a las insignias que los alumnos ya tienen antes de confiar en ella en un flujo de trabajo.

### Cómo se otorgan las insignias

Las insignias se otorgan **automáticamente**. Cuando un alumno satisface el logro subyacente (completa el curso, programa o certificación, o alcanza el nivel de aptitud), ALM crea un registro de **insignia de usuario** para ese alumno. Las notificaciones de alumnos dependen de la configuración de notificaciones de su cuenta. En esta guía no se describe una acción de la API para emitir una insignia manualmente.

### Insignias externas

El modelo de insignia incluye dos campos, `externalBadgeId` y `externalBadgeProvider`, que vinculan una insignia de ALM a una plantilla de insignia en un servicio de emisión de insignias externo. Se establecen cuando la insignia se conecta a ese servicio. En la implementación actual, este vínculo se realiza a través del conector de Credly. El uso compartido por parte del alumno de las insignias obtenidas en una mochila de Badgr es una función independiente que no define estos campos.

- **Uso compartido en Badgr (una característica independiente; no se refleja en estos campos).** Badgr es una plataforma de insignias abiertas de terceros que forma parte de Infrastructure. Un administrador habilita la integración en **Configuración > General > Integración de Badgr**. A continuación, los alumnos utilizan **Configurar Badgr** para vincular su perfil de ALM a una cuenta personal de Badgr. La integración de Badgr no está disponible en las cuentas FedRAMP.
- Las insignias de ALM ganadas se pueden compartir en esa &quot;mochila&quot; externa de Badgr para que se puedan mostrar y verificar fuera de ALM.
- Se trata de una capa opcional en la parte superior de la función principal. **no** cambia la forma en que se obtiene una insignia dentro de ALM, solo donde se puede mostrar.
- Esta guía no cubre una API para la propia conexión de Badgr; está configurado y se utiliza en las interfaces de usuario de ALM y Badgr.
- `externalBadgeId` y `externalBadgeProvider` pueden estar vacíos en las respuestas de la API, incluso cuando el uso compartido de Badgr está habilitado, porque el uso compartido de Badgr no los establece. Trátelas como opcionales.

### La interacción es independiente

Los puntos de interacción y las tablas de clasificación son una función relacionada pero independiente. El indicador `gamificationEnabled` de un usuario controla si se les muestran puntos o tablas de posiciones. No tiene **efecto** en las insignias; las insignias se siguen mostrando para los usuarios con la interacción (puntos) desactivada.

## ¿Dónde ven los alumnos las insignias en la interfaz de usuario?

### Vistas de insignia de alumno

Los alumnos ven sus insignias en el área **Mis logros** del portal del alumno. El diseño exacto (qué insignias se muestran y cómo se agrupan) puede variar según la cuenta y la versión de Adobe Learning Manager, por lo que compárese con su propio portal en lugar de confiar en un diseño fijo.

- Las insignias que el alumno aún no ha obtenido aparecen atenuadas, por lo que los alumnos pueden ver las que están disponibles para trabajar.
- Los alumnos pueden descargar insignias obtenidas: individualmente, todas a la vez como archivo zip (**Descargar todas las insignias**) o como PDF de registros de insignias (**Descargar todos los registros de insignias**).
- Las descargas de imágenes de insignias incluyen metadatos de insignias que siguen el estándar de insignias abiertas. La ayuda de Adobe Learning Manager indica que no admite insignias abiertas como una función, por lo que debe tratar la imagen descargada como una imagen compartible con metadatos en lugar de como una credencial de insignias abiertas verificada.

### Otras superficies

- **Perfil/banner de inicio:** iconos de insignia más pequeños pueden aparecer junto al total de puntos del alumno y los indicadores de nivel de aptitud. Estos se siguen mostrando incluso cuando la parte de puntos/tabla de posiciones de la interacción está desactivada.
- **Notificaciones:** se puede notificar a los alumnos cuando se emite o actualiza una insignia, según la configuración de notificaciones de la cuenta.

## La familia de API de insignias: visión general

Cinco extremos **de solo lectura** en dos tipos de recursos:

| # | Método y trazado | Recurso | Propósito | Quién puede llamarlo |
| --- | --- | --- | --- | --- |
| 1 | `GET /badges` | `badge` | Enumere cada insignia definida en el catálogo de insignias de la cuenta | Administrador y alumno |
| 2 | `GET /badges/{id}` | `badge` | Obtener todos los detalles de una definición de insignia específica | Administrador y alumno |
| 3 | `GET /users/{userId}/userBadges` | `userBadge` | Enumerar todas las insignias que un usuario específico ha obtenido realmente | Administrador (cualquier usuario) y alumno (solo él mismo) |
| 4 | `GET /users/{userId}/userBadges/{id}` | `userBadge` | Obtener los detalles de un registro específico de insignia ganada | Administrador (cualquier usuario) y alumno (solo él mismo) |
| 5 | `GET /users/{userId}/learningObjects/{loId}/userBadges` | `userBadge` | Enumere las insignias obtenidas por un usuario específico para un curso, programa de aprendizaje o certificación específicos | Solo para administradores |

### `badge` frente a `userBadge`

| | `badge` | `userBadge` |
| --- | --- | --- |
| **Representa** | La *definición* —nombre, ilustración, estado del ciclo de vida— es independiente de cualquier persona | El *hecho* de que un alumno específico haya obtenido una insignia en una fecha específica a través de un curso/programa/certificación/nivel de aptitud específico |
| **Forma** | Objeto plano (`id`, `name`, imagen, `state`, campos de proveedor externo) | Objeto con relaciones |
| **Relaciones** | Ninguno | `badge` (la definición), `learner` (el usuario), `model` (el curso/programa/certificación o nivel de aptitud con el que se ganó) |

### Prueba en la referencia de la API Swagger

Abra la referencia correspondiente a la región que alberga su cuenta de Adobe Learning Manager. Utilice el mismo host regional para las solicitudes de autorización y de API. Si no sabe con seguridad qué región utilizar, pida al administrador que confirme la región de inicio de sesión de su cuenta.

| Región Cuenta | Referencia de API Swagger | Host de API |
| --- | --- | --- |
| US | [Abrir la referencia de la API Swagger de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir la referencia de la API Swagger de la UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir la referencia de API Swagger de APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Abrir la referencia de la API de France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. En **Seleccionar rol**, elija **Alumno** o **Administrador** como se especifica para el extremo. Seleccione **Autorizar** e inicie sesión en la cuenta correspondiente. Al seleccionar un rol en la referencia de API, se cambian los puntos finales mostrados; no concede a la aplicación permisos adicionales.
2. Expanda **insignia** y abra el extremo que desea probar. Introduzca la ruta de acceso y los valores de consulta necesarios.
3. Seleccione **Probar!** para enviar la solicitud. Puede probar los puntos finales disponibles para su función y cuenta. Compruebe **URL de solicitud**, el valor **Curl** generado y el estado y el cuerpo de la respuesta en la misma página. Confirme que la URL de solicitud utiliza el host regional de su cuenta.
4. Elimine cualquier token de acceso y datos personales de la URL de solicitud, el valor de Curl o la respuesta antes de compartirlos.

Los cinco puntos finales de insignia de esta guía son `GET` solicitudes. Introduzca sólo la ruta de acceso y los valores de consulta; no enviar un cuerpo de solicitud.

## Convenciones comunes utilizadas por cada punto final

### Tipo de medio

Todas las solicitudes y respuestas utilizan el tipo de contenido JSON:API-style:

```text
application/vnd.api+json;charset=UTF-8
```

- Las respuestas &quot;Obtener una lista&quot; devuelven varios registros; las respuestas &quot;obtener uno&quot; devuelven un único registro.
- Con `include`, la respuesta también devuelve los registros relacionados que solicitó.

### Autenticación y ámbitos

- Cada llamada requiere un **token de portador de OAuth** válido.
- Los permisos de la aplicación y el usuario de inicio de sesión del token determinan qué operaciones están disponibles. Utilice los permisos de alumno o administrador que requiera el punto final.
- Los extremos 1-4 requieren `learner:read` en el contexto de alumno o `admin:read` en el contexto de administrador. **El extremo 5 requiere `admin:read` y no está disponible para los alumnos.**

### Límites de velocidad

Los valores que se indican a continuación son las velocidades que se muestran en la referencia de API. Son etiquetas informativas, no los límites impuestos; consulte la nota sobre límites de solicitudes en la parte superior de esta guía.

| Operación | Tasa de alumno que se muestra en la referencia de API | Tasa de administración indicada en la referencia de API |
| --- | --- | --- |
| `GET /badges` | 15 solicitudes por minuto | No publicado en la referencia de API |
| `GET /badges/{id}` | 20 solicitudes por minuto | No publicado en la referencia de API |
| `GET /users/{userId}/userBadges` | 21 solicitudes por minuto | No publicado en la referencia de API |
| `GET /users/{userId}/userBadges/{id}` | 15 solicitudes por minuto | No publicado en la referencia de API |
| `GET /users/{userId}/learningObjects/{loId}/userBadges` | No disponible | No publicado en la referencia de API |

Sitúe las solicitudes debajo de estos valores y controle HTTP 429 como se describe en la parte superior de esta guía.

### Paginación

| Parámetro | Predeterminado | Notas |
| --- | --- | --- |
| `page[offset]` | `0` | Listas de catálogos de insignias y listas de insignias de usuarios de alumnos. Las listas de insignias de usuario de administración lo omiten y usan `page[cursor]` |
| `page[limit]` | `10` | Use 10 para comportamiento portátil. Algunas listas aceptan hasta 100 cuando no se utiliza `include`; con `include` el máximo es 10. Prueba las páginas más grandes de tu cuenta antes de depender de ellas |
| `page[cursor]` | — | Puntos finales de la lista de insignias de usuario administrador (3 y 5). El extremo 3 del alumno utiliza desplazamiento. Continúe con el cursor devuelto y el mismo usuario, filtros y ordenación. Un cursor que no es un número se trata como el inicio de la lista |

Utilice un `page[cursor]` devuelto solo para continuar la secuencia de solicitud actual con el mismo contexto de solicitud. No es una instantánea estable garantizada, una posición guardada para una sincronización posterior ni un cambio de fuente. Los registros pueden cambiar mientras escribe la página, por lo que debe desduplicar y volver a comprobar los resultados; consulte [Advertencia 9](#important-usage-notes). La última página puede estar vacía incluso después de una página completa.

### Ordenación

| Recurso | Ordenar campo | Valores permitidos | Predeterminado |
| --- | --- | --- | --- |
| Listas de `badge` | `name` | `name`, `-name` | `name` (ascendente) |
| Listas de `userBadge` | `dateAchieved` | `dateAchieved`, `-dateAchieved` | `dateAchieved` (ascendente — **más antigua primero**) |

> La mayoría de las interfaces de usuario de &quot;logros recientes&quot; desean `sort=-dateAchieved`.

### Filtrando por id. (`ids`)

- Se admite en `GET /badges` y `GET /users/{userId}/userBadges`.
- Obtiene un lote conocido de registros en una llamada.
- **Máximo de 10 identificadores** por llamada, contados como valores separados por comas (un identificador repetido cuenta de nuevo). Se trata de un tapón de lote independiente: una página no incluida más grande no autoriza más ID en un lote.
- Cuando se proporciona `ids`, no se aplican los parámetros de paginación.
- En `GET /users/{userId}/userBadges`, use los ID de adjudicación devueltos para el usuario en la dirección URL. Las solicitudes de alumnos y las solicitudes de lotes de administradores normales rechazan los identificadores que pertenecen a otro usuario con `INCORRECT_FIELD_VALUE`; el acceso de administrador no es permiso para mezclar asignaciones de diferentes usuarios de destino.

### `include`: profundizar en relaciones

- **solo se admite** en los `userBadge` puntos finales (el recurso `badge` plano no tiene nada que incluir).
- Se pueden pasar varias rutas, separadas por comas: `include=badge,learner,model`
- **Cada ruta de acceso punteada individual** (por ejemplo, `model.skill.levels`) puede tener hasta **7 segmentos separados por puntos**. El límite se aplica por ruta de acceso, no al valor combinado `include`.
- Seleccione trazados en el gráfico de relaciones real. Las cadenas útiles pueden superar tres segmentos, por ejemplo `model.skill.levels.badge` o `model.skills.skillLevel.skill`; el límite de siete segmentos no es una promesa de que todas las cadenas posibles sean compatibles. Consulte [Usar include para recuperar información relacionada](#use-include-to-retrieve-related-information).
- Cualquier ruta de acceso que no coincida con una relación real se **rechaza directamente**. Comprueba la ortografía y el uso de mayúsculas y minúsculas.

### Utilizar include para recuperar información relacionada

>[!NOTE]
>
>En los ejemplos se usan identificadores de muestra y respuestas abreviadas. Reemplace ID por valores de su cuenta. Los campos disponibles y la información relacionada dependen de los permisos del autor de la llamada y de la configuración de la cuenta.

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

El modelo **no es una clave JSON universal.** En los puntos finales de insignia, es una relación solo en `userBadge`.

Los datos de una relación pueden ser un objeto **{type,id}**, una matriz de dichos objetos o NULL/vacío. Un objeto de vinculación de tipo/ID no es el objeto relacionado completo. Sus atributos completos, cuando se devuelven, se encuentran al hacer coincidir **el tipo y el identificador** incluidos, no al utilizar included\[0].

#### Empieza con una llamada limpia y luego amplía deliberadamente

1. Llame al extremo admitido **sin include** y confirme el rol/cuenta, el tipo de datos principal, los atributos necesarios y cualquier vinculación de relación devuelta.
2. Si la relación deseada está ausente, no concluya inmediatamente que no existe ningún registro relacionado. Algunas respuestas predeterminadas o parciales omiten la vinculación. Inspect muestra el modelo de recursos en la referencia bajo la **misma función** y confirma que el extremo publica include.
3. Solicite un nombre de relación válido, por ejemplo include=model en un userBadge. No cambie los filtros, la ordenación, el tamaño de página y la función existentes. Usar **?include=...** cuando no hay parámetros de consulta; use **\&amp;include=...** cuando ya existe una cadena de consulta.
4. Lea el `relationships.<name>.data` del recurso principal. Resuelva cada vinculación en la matriz plana incluida mediante el par **(type,id)** y, a continuación, lea los atributos del recurso coincidente.
5. Inspect muestra las relaciones propias del recurso coincidente o su lista de campos. Extienda la ruta de acceso include original con un punto y el **nombre de relación siguiente**, no su tipo, id. o nombre de atributo.
6. Repite solo la información que realmente necesites. Incluir profundidad de trazado se limita a siete segmentos; una ruta válida sintácticamente sigue sin invalidar los permisos, los datos no disponibles, las restricciones de extremos o la configuración de funciones.

En los ejemplos se enumeran explícitamente las rutas principales junto a las más profundas para facilitar la lectura. No confíe en un supuesto pedido en incluido. Una respuesta compuesta más profunda permanece **plana en el nivel superior incluido**; ALM no tiene que anidar el objeto de aptitud completo dentro del objeto skillLevel completo.

#### Gramática del trazado: sólo nombres de relación

| Incluir valor | Interpretación |
| --- | --- |
| **insignia,modelo** | Dos relaciones del mismo nivel desde la insignia de usuario principal |
| **model.skill** | Seguir el modelo y, a continuación, la relación de aptitudes del nivel de aptitud incluido |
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
- Un error al cargar un recurso incluido no siempre produce una respuesta de error; `included` puede ser parcial. Compare todas las vinculaciones de `data` con `included` antes de confiar en el resultado.
- Un modelo con relaciones no prueba por sí mismo **este extremo/rol** admite include. Compruebe primero la tabla de parámetros de punto final.
- No cree puntos finales de seguimiento pluralizando el tipo o dividiendo los identificadores. Utilice únicamente API detalladas documentadas por separado para la familia de recursos devuelta y la función permitida, o un vínculo relacionado compatible. Antes de enviar un token de portador a una dirección URL devuelta, aplique la política de origen y autorización aprobada.
- Los nombres de relación no válidos pueden producir MODEL\_PATH\_DOESNT\_EXIST; las rutas de acceso demasiado profundas pueden producir TOO\_LONG\_MODEL\_PATH. Otras restricciones de extremo pueden fallar como BAD\_REQUEST. Campos de error reales de Inspect en lugar de suponer que cada respuesta tiene una propiedad de error simple.
- Una inclusión reduce una página más grande permitida al límite normal de 10 registros. Comience con page\[limit]=10 y mantenga la paginación normal; incluir una colección relacionada no es una prueba de que cada registro relacionado se devuelve sin sus propios límites.
- Se trata de tutoriales con forma de lectura, que no son pruebas de un aprendizaje completado, una credencial ganada, la idoneidad actual o el permiso para exponer los datos públicamente.

#### Mapa de include-support del punto final de la insignia

| Operación | Incluir publicaciones para | Primera expansión/ruta más profunda | Leer el resultado |
| --- | --- | --- | --- |
| GET/insignias | Ninguno de los roles | Ninguno: las definiciones de insignia no tienen relaciones | data\[].attributes.name/imageUrl/state |
| GET /badges/{id} | Ninguno de los roles | Ninguno | data.attributes.name/imageUrl/state |
| GET /users/{userId}/userBadges | El propio alumno; Administrador | insignia, modelo; a continuación, una ruta de acceso apropiada para el tipo de modelo | Cada data\[].relations.model.data; resolver en incluido |
| GET /users/{userId}/userBadges/{id} | El propio alumno; Administrador | insignia, modelo; a continuación, una ruta de acceso apropiada para el tipo de modelo | data.relations.model.data; resolver en incluido |
| GET /users/{userId}/learningObjects/{loId}/userBadges | Solo para administradores | insignia, modelo; rutas del modelo de objetos de aprendizaje | Cada enlace modelo del premio; no solo la insignia configurada |

Una llamada limpia a /badges o /badges/{id} no se puede expandir para mostrar quién se ha ganado una insignia: no hay relación inversa ni parámetro include en esas operaciones. Utilice una operación de insignia de usuario por usuario permitida para los datos de adjudicación. No cree include=users ni include=userBadges en una llamada de definición de insignia.

#### Insignia de ejemplo A: llamada a clean detail, sin incluir

Utilice el ID de usuario y el ID de asignación devueltos para la cuenta autorizada. En el siguiente ejemplo, se muestra una insignia obtenida al alcanzar un nivel de aptitud. Algunas respuestas omiten los detalles de la relación hasta que se solicitan.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    }
  }
}
```

Lea **data.type = userBadge** y **data.attributes.modelType = skillLevel**. Esto indica la familia de modelos de aprendizaje esperada, pero la respuesta anterior contiene **ningún identificador de modelo**. No extraiga ninguno del ID de la adjudicación. La lista del campo userBadge indica que el modelo es una relación, por lo que el siguiente paso admitido es include=model.

#### Insignia de ejemplo B: preguntar por el modelo

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=model
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    },
    "relationships": {
      "model": {
        "data": {
          "id": "279445_1",
          "type": "skillLevel"
        }
      }
    }
  },
  "included": [
    {
      "id": "279445_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Beginner",
        "level": "1"
      }
    }
  ]
}
```

1. Lea **data.relations.model.data**: {tipo: skillLevel, id: 279445_1}
2. Busque la entrada en **included\[]** cuyo tipo es skillLevel y cuyo identificador es 279445_1.
3. Lea los **atributos.name** (principiante) y **attributes.level** (&quot;1&quot;) de esa entrada.
4. Un modelo skillLevel tiene una relación **skill**. Si esa vinculación no existe en esta respuesta abreviada, confírmela en la referencia de nivel de aptitud; no se debe concluir que la aptitud no tiene ningún elemento primario únicamente a partir de una vinculación omitida.

**no** lee data.attributes.model.name, included.model o data.relations.model.attributes.name. La vinculación y el recurso relacionado completo son estructuras JSON independientes.

#### Insignia de ejemplo C: profundizar en la aptitud principal y sus niveles

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=badge,model,model.skill,model.skill.levels
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    },
    "relationships": {
      "badge": {
        "data": {
          "id": "1065991",
          "type": "badge"
        }
      },
      "model": {
        "data": {
          "id": "279445_1",
          "type": "skillLevel"
        }
      }
    }
  },
  "included": [
    {
      "id": "1065991",
      "type": "badge",
      "attributes": {
        "name": "Cloud Security Fundamentals"
      }
    },
    {
      "id": "279445_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Beginner",
        "level": "1"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "279445",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "279445",
      "type": "skill",
      "attributes": {
        "name": "Cloud Security"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "279445_1",
              "type": "skillLevel"
            },
            {
              "id": "279445_2",
              "type": "skillLevel"
            }
          ]
        }
      }
    },
    {
      "id": "279445_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Advanced",
        "level": "2"
      }
    }
  ]
}
```

Todos los objetos completos son hermanos en **included[]**. Revíselas de la siguiente manera:

| Paso | Tecla de vinculación para leer | Coincidencia en datos/incluidos | Valor que puede leer |
| --- | --- | --- | --- |
| Asignación a insignia configurada | data.relations.badge.data | insignia, 1065991 | attributes.name |
| Premio al nivel alcanzado | data.relations.model.data | skillLevel, 279445_1 | attributes.name / level |
| Nivel alcanzado en la aptitud de los padres | skillLevel.relations.skill.data coincidente | habilidad, 279445 | attributes.name |
| Aptitud de los padres a sus niveles | skill.relations.levels.data[] coincidentes | cada nivel de aptitud por tipo/ID | atributos.nombre/nivel de cada nivel |

El mismo nivel de aptitud 279445_1 es el modelo principal y uno de los niveles de la aptitud. Aparece una vez en incluido en este ejemplo; nunca suponga que se incluye un objeto por aparición de relación o un orden de matriz específico.

Otra ruta de relación admitida es **model.skill.levels.badge** (cuatro segmentos) para solicitar insignias configuradas en los niveles de la aptitud. Algunos niveles no tienen una insignia configurada; esto no crea uno ni prueba de que se ganó. Conserve los trazados primarios necesarios para una respuesta compuesta clara.

#### Insignia de ejemplo D: cuando el modelo es un objeto de aprendizaje

Si **attributes.modelType = learningObject** y el tipo de la vinculación de modelo devuelto es learningObject, resuelve primero ese objeto e inspecciona **attributes.loType**. Los cursos, los programas de aprendizaje y las certificaciones comparten el tipo de recurso learningObject. No tienen una relación de habilidad singular de skillLevel.

| Modelo previsto | Rutas siguientes válidas | No es lo mismo |
| --- | --- | --- |
| skillLevel | model.skill; model.skill.levels; model.skill.levels.badge | modelType no es un segmento de relación |
| learningObject | model.skills; model.skills.skillLevel; model.skills.skillLevel.skill | model.skill no es la colección de etiquetas de aptitudes del objeto de aprendizaje |

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1067320_COURSE_3750881_4186917?include=badge,model
```

Utilice la primera solicitud para identificar el registro vinculado de la adjudicación. Para una insignia obtenida a través de un curso, un programa de aprendizaje o una certificación, utilice el ID devuelto de ese premio antes de solicitar las relaciones entre objetos de aprendizaje que se indican a continuación.

```text
include=badge,model,model.skills,model.skills.skillLevel,model.skills.skillLevel.skill
```

Para un objeto de aprendizaje incluido, el nombre para mostrar se encuentra en **attributes.localizedMetadata\[].name**, no en attribute.name plano. En el caso de una lista mixta de adjudicaciones, bifurcación en cada tipo/vinculación del modelo real; no asumas que un camino más profundo es significativo para cada premio. La validez gráfica de un trazado más profundo no garantiza un valor rellenado para cada registro, función o función.

### Relaciones/atributos &quot;forzados&quot;

- Un campo marcado con **\[forzado]** puede tener un valor vacío o señalar a información que no está disponible para el llamador. Compruebe la relación devuelta y el registro `included` coincidente antes de leer los atributos relacionados.
- **Ni `badge` ni `userBadge` tienen campos obligatorios.**
- Si `model` de `userBadge` se resuelve en un objeto de aprendizaje completo (curso/programa/certificación), se aplican varios de los *campos de ese objeto*; consulte la [tabla de objetos de aprendizaje](#learning-object-key-fields).

### Respuestas de error

Compruebe el estado de la respuesta y la información de error devuelta con la solicitud. Los detalles del error pueden aparecer en `code`, `title`, `source.info` o `meta`; no todas las respuestas contienen los mismos campos. Ajuste el mensaje a los pasos siguientes.

Los errores de validación de solicitudes suelen utilizar HTTP 400 y las comprobaciones de funciones de API utilizan HTTP 401. Los errores del servicio pueden devolver otros estados, incluido HTTP 503; no clasifique cada 5xx como una respuesta solo de puerta de enlace. Inspect muestra el estado HTTP real y los campos de error disponibles.

>[!IMPORTANT]
>
>Corrija los errores de validación identificables antes de volver a intentarlo. Un HTTP 400 genérico no identifica por sí mismo la causa; inspeccionar la configuración de mensajes y destinos en lugar de suponer que cada error de este tipo es permanente.

#### Referencia de código de error

Utilice los nombres de error siguientes cuando estén presentes en la respuesta. Los pasos también se aplican cuando el mismo problema se describe como un mensaje.

#### Problema de token de acceso o de inicio de sesión (`UNAUTHORIZED_ACCESS`, HTTP 401)

1. Compruebe que la solicitud incluye `Authorization: Bearer <access-token>` y que el token pertenece a la cuenta regional correcta. Actualice un token caducado a través del flujo de OAuth compatible.
2. Un token cuyos permisos concedidos no coinciden con la función que requiere el extremo también se rechaza con HTTP 401. Pida al **Administrador de integración** que abra **Aplicaciones**, seleccione la aplicación y compruebe sus permisos de alumno o administrador. Pida al **administrador** que confirme que la persona que autoriza la aplicación tiene la función necesaria y una cuenta activa.
3. Llame a `GET /user` con el token para confirmar el usuario que ha iniciado sesión antes de repetir la solicitud original. Un autor no necesita cambiar el contenido de un curso para resolver un problema del token.

#### El registro no está disponible (`OBJECT_DOESNT_EXIST`, HTTP 40)

1. Compruebe el host y la cuenta regionales y, a continuación, copie el ID de una respuesta de lista autorizada. Utilice el identificador completo y el tipo de recurso correcto. Un registro oculto o que falta devuelve HTTP 400 en lugar de HTTP 404.
2. Pida al **administrador** que confirme que el usuario o insignia existe en la cuenta y que el alumno tiene el acceso deseado.
3. Pida al **autor** que confirme que el contenido asociado a la insignia está publicado y que la instancia deseada está disponible. Si el registro se elimina o se retira intencionadamente, utilice el registro disponible correspondiente en lugar de volver a intentar el mismo ID.

#### El usuario y el registro no coinciden (`USER_MISMATCH`, `INCORRECT_FIELD_VALUE` o un mensaje de propiedad)

1. Use `GET /user` para identificar al llamador actual. Para el acceso propio solo de alumno, utilice ese ID de usuario. Para una solicitud de administrador, confirme que el registro de insignia pertenece al usuario en la URL.
2. Pida al **administrador** que confirme el alumno deseado en **Usuarios** y el logro de ese alumno. Copie los ID de registro de la API de lectura específica del usuario adecuada en lugar de crearlos.
3. Corrija el par usuario/registro e inténtelo de nuevo. Un cambio de función de autor o de interfaz de usuario no puede eliminar la restricción de solo uso para tokens de alumno.

#### No se acepta un valor o tipo de datos (`FIELD_TYPE_INCORRECT`, `INCORRECT_FIELD_VALUE` o HTTP 400)

1. Compruebe el nombre del parámetro, el uso de mayúsculas, los valores permitidos y el formato en la tabla de puntos finales. Enviar un número como número e ID como cadenas.
2. Si el valor proviene de la configuración de la cuenta, pídale al **administrador** que confirme las opciones permitidas. Si se refiere a un curso, módulo, aptitud o instancia, pídale al **autor** que compruebe que el elemento está configurado según lo previsto.
3. Recupere nuevos ID a través de la API de lectura adecuada e inténtelo de nuevo una vez corregida la solicitud. No cambie la configuración de cuenta no relacionada para pasar un valor no válido.

#### No hay disponible una ruta de acceso de información relacionada (`MODEL_PATH_DOESNT_EXIST`)

1. Quite `include` y confirme que la llamada básica se realiza correctamente. Compruebe que el extremo y la función admiten `include`.
2. Utilice las relaciones de respuesta y el modelo de la referencia de la API Swagger para añadir una relación a la vez. Utilice sólo nombres de relación, no `data`, `included`, nombres de atributo o identificadores.
3. Si la ruta de acceso es válida pero hay un valor relacionado vacío, pídale al **autor** que compruebe la aptitud, insignia, instancia o asociación de contenido aplicables. Pida al **administrador** que compruebe el acceso. Un cambio de configuración no puede hacer válido un nombre de relación no admitido.

#### Una ruta de acceso de inclusión es demasiado larga (`TOO_LONG_MODEL_PATH`)

1. Cuente los nombres de relación separados por puntos en cada ruta de inclusión separada por comas. Mantenga cada trazado dentro de siete segmentos.
2. Divide una solicitud larga en una inclusión más pequeña y una llamada de detalle admitida por separado. Conserve la misma cuenta y los mismos permisos de usuario.
3. No se necesita ningún cambio en la IU del administrador ni del autor para la longitud de la ruta. Confirme el acceso por separado si la solicitud más corta sigue sin poder recuperar el elemento relacionado.

#### Se proporcionaron demasiados identificadores (`BAD_REQUEST`; mensaje: el número máximo de id que se pueden pasar a la vez es 10)

1. Cuente los ID enviados, incluidos los duplicados. Mantenga cada solicitud en un máximo de 10 ID y utilice el formato exacto separado por comas requerido por el punto final.
2. Quite las entradas vacías, corchetes o comillas de las listas de consultas separadas por comas.
3. Divide búsquedas más grandes en lotes. Ninguna configuración de administrador o autor aumenta este límite de solicitudes.

#### El tamaño de página solicitado es demasiado grande (`PAGE_LIMIT_OVER_MAX`)

1. Establezca `page[limit]=10` e inténtelo de nuevo. Cualquier solicitud con `include` está limitada a 10 registros por página.
2. Mantenga la misma función, los mismos filtros y los mismos valores de continuación admitidos mientras lee las páginas posteriores. Compruebe la referencia de la API Swagger antes de usar una página más grande sin `include`.
3. Ningún administrador o autor debe cambiar ninguna configuración de contenido. Para limitaciones o límites persistentes, pregunta al **Administrador de integración** para comprobar el tráfico de la aplicación y ponte en contacto con el servicio de asistencia de Adobe Learning Manager cuando sea necesario.

#### No se aceptan el método o los encabezados (HTTP 400; otros estados HTTP también pueden ocurrir)

HTTP 400 puede usar los títulos exactos `Method Not Supported` o `Unsupported Media Types`. Un estado diferente no identifica por sí mismo qué servicio lo devolvió.

1. Compruebe que todas las solicitudes de insignia utilicen `GET` y que el encabezado `Accept` permita `application/vnd.api+json`. No enviar un cuerpo de solicitud.
2. Compruebe la dirección URL en la tabla de extremos, incluidos los ID de usuario y registro.
3. No se requiere ningún cambio de contenido de autor o administrador. Pida al **administrador de integración** que compruebe un proxy o middleware solo si está reescribiendo el método o los encabezados.

#### Las solicitudes se están limitando (HTTP 429)

1. Pausar solicitudes y seguir a `Retry-After` cuando se devuelva. Consulte [Límites de velocidad](#rate-limits) para ver los límites de alumno que se aplican a cada extremo.
2. Pida al **Administrador de integración** que compruebe los trabajos paralelos, las encuestas repetidas y otras aplicaciones que utilicen la misma cuenta. Reduzca las solicitudes paralelas y utilice la paginación o los lotes dentro de los límites admitidos.
3. Vuelva a intentarlo con un retardo limitado. Un autor no necesita cambiar el contenido de aprendizaje.

#### No se pudo completar la solicitud (`ERROR_OTHER`, `ERROR_INTERNAL` o HTTP 5xx)

1. Registre el estado de la respuesta, el mensaje de error y cualquier ID de solicitud. Elimine tokens, secretos, direcciones URL firmadas y datos personales antes de compartir diagnósticos.
2. Para obtener una respuesta HTTP 5xx, vuelva a intentarlo después de una espera breve y limitada. Para HTTP 400 con un título de error genérico, inspeccione el destino y la información disponible. Corregir errores de solicitud identificados; investigar un error inexplicable antes de repetirlo.
3. Pida al **Administrador** que compruebe el registro de destino y al **Autor** que compruebe el contenido relacionado cuando el mensaje identifique un problema de contenido. Si el problema persiste, póngase en contacto con el servicio de asistencia de Adobe Learning Manager para proporcionarle la solicitud y la respuesta censuradas.

#### El aprendizaje se ha completado, pero falta una insignia ganada

1. Confirme los ID de alumno y de objeto de aprendizaje y compruebe la lista de insignias de cuenta del alumno, en lugar de `userBadges`. En el punto final por objeto de aprendizaje (punto final 5), el ID de objeto de aprendizaje debe incluir su prefijo de tipo, y un alumno sin asignación para ese objeto de aprendizaje recibe un error HTTP 400, no una lista vacía. En los otros puntos finales, una lista de éxitos vacía significa que no se devolvió ninguna adjudicación coincidente.
2. Pida al **administrador** que abra **insignias**, confirme la insignia y, a continuación, compruebe el alumno y la instancia del curso o programa de aprendizaje previstos. Confirme que la insignia se ha configurado para la instancia correcta y cuándo se ha adjuntado.
3. Pida al **autor** que compruebe los requisitos de finalización del curso o el nivel de aptitud asociado al logro. Confirme la finalización real del alumno. El hecho de que se conceda a ese alumno una insignia adjunta después de que un alumno complete el curso depende del comportamiento de su cuenta; confirma con un alumno de prueba. No cree una adjudicación cambiando la solicitud de lectura.

#### Una URL de aserción devuelve JSON en lugar de una imagen de insignia o un PDF

1. Usar `assertionUrl` para la información de adjudicación. Utilice la insignia incluida `imageUrl` solo para su ilustración configurada; no es necesariamente una insignia descargable específica del alumno.
2. Pida al **administrador** que compruebe la insignia ganada del alumno en la experiencia del alumno y utilice el flujo de trabajo de descarga o exportación de insignias admitidas. Si se utiliza un proveedor externo, confirme que las opciones de conexión y uso compartido están disponibles.
3. No cambie la extensión de URL. No se requiere ningún cambio de contenido de autor para corregir una suposición de descarga de JSON frente a archivo.

### Ejemplos de respuesta

Utilice el estado HTTP y los detalles de la respuesta para elegir los pasos de solución de problemas adecuados. En el ejemplo siguiente se muestra una respuesta de error. Una respuesta correcta vacía no necesita ser analizada como JSON.

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "6210"}
}
```

## Referencia: tablas de campos de objeto

Glosario compartido para cada campo y relación entre los cinco puntos finales. Las secciones de extremos hacen referencia aquí.

### Insignia: campos

| Campo | Valor de ejemplo | Significado |
| --- | --- | --- |
| `id` | `6210` | Identificador único de esta definición de insignia |
| `type` | `badge` | Siempre `badge` |
| `name` | `Cloud Security Fundamentals` | Nombre para mostrar, mostrado a administradores y alumnos |
| `imageUrl` | `https://cdn.example.adobelearningmanager.com/badges/6210.png` | URL alojada de la ilustración de la insignia |
| `state` | `Active` | Estado del ciclo de vida: `Active` (aún adjuntable/ganable), `Retired` (ya no se puede adjuntar de nuevo) o `Deleted`. Las llamadas de alumno devuelven solo `Active` y `Retired` insignias; las llamadas de administrador pueden devolver todos los estados |
| `externalBadgeId` | *(vacío a menos que esté vinculado)* | El id. de plantilla de insignia en el servicio de insignia externo conectado; presente solo si la insignia está vinculada a ese servicio |
| `externalBadgeProvider` | *(vacío a menos que esté vinculado)* | Nombre del servicio de insignia externo al que está vinculada la insignia (por ejemplo, Credly); vacío si no está vinculado externamente. El uso compartido de Badgr no establece este campo |

Relaciones: **ninguno**. Campos obligatorios: **ninguno**.

### UserBadge: campos

| Campo | Valor de ejemplo | Significado |
| --- | --- | --- |
| `id` | `48213_1067320_COURSE_3750881_4186917` | Identificador único de este registro de insignia ganada. **Una cadena compuesta, no un número secuencial**; consulte la nota siguiente |
| `type` | `userBadge` | Siempre `userBadge` |
| `assertionUrl` | `https://cdn.example.adobelearningmanager.com/assertions/48213_1067320_COURSE_3750881_4186917.json` | URL del JSON de la aserción de insignias abiertas que describe el premio; no es una imagen de insignia hecha un bake o una URL de descarga del PDF. El acceso y la verificación independiente dependen del emisor/proveedor |
| `dateAchieved` | `2026-06-02T10:15:00.000Z` | Cuando el alumno obtuvo la insignia (ISO 8601, UTC). Un registro sin este valor representa una insignia que el alumno aún no ha obtenido |
| `expiryDate` | *(se omite cuando no se devuelve ningún valor)* | Fecha de expiración de la adjudicación cuando se suministre. no inferir una política de caducidad de un valor ausente |
| `modelType` | `learningObject` | Cómo se obtuvo la insignia: `learningObject` (curso, programa de aprendizaje o certificación) o `skillLevel` (alcanzar un nivel en una aptitud) |

Campos obligatorios: **ninguno**.

#### Acerca del formato de id. de `userBadge`

El identificador es varios segmentos unidos por guiones bajos. Dos ejemplos ilustrativos:

| ID de ejemplo | Ganado mediante |
| --- | --- |
| `48213_1067320_COURSE_3750881_4186917` | Un curso |
| `48213_1065991_COMPETENCY_279445_1` | Un nivel de aptitud |

- El **primer segmento** es el ID de usuario del alumno.
- La ruta de acceso parcial es un **marcador de tipo** — `COURSE`, `LP` (programa de aprendizaje), `CERTIFICATION` o `COMPETENCY` (nivel de aptitud) — más granular que `modelType`.
- Los segmentos restantes son números de referencia cuyo recuento y significado difieren según el tipo.

**Tratar todo el id. como una cadena.**

- Utilice el ID completo exactamente como se devuelve. Sus partes individuales no se admiten como forma de crear identificadores para otras solicitudes.
- No se garantiza que los números de referencia incrustados coincidan con los identificadores públicos utilizados en otros lugares (por ejemplo, en la relación `model`).
- El formato podría cambiar sin previo aviso.

Utilícelo solo para identificar y volver a solicitar el mismo registro (por ejemplo, en `GET /users/{userId}/userBadges/{id}`). No lo dividas para extraer un ID de curso, de aptitud o de insignia para otras llamadas a la API.

### UserBadge: relaciones

| Relación | Resuelve: | Significado |
| --- | --- | --- |
| `badge` | `badge` | A qué definición de insignia (nombre/ilustración) se refiere este premio |
| `learner` | `user` | El alumno que se lo ha ganado |
| `model` | `learningObject` **o** `skillLevel` | El curso, programa o certificación, o el nivel de aptitud, la insignia se obtuvo mediante. Compruebe el campo del mismo nivel `modelType` para saber qué forma esperar |

### Estudiante (usuario): campos clave devueltos con `include=learner`

| Campo | Valor de ejemplo | Significado |
| --- | --- | --- |
| `id` | `48213` | Identificador único del usuario |
| `type` | `user` | Siempre `user` |
| `name` | `Jordan Lee` | Nombre para mostrar |
| `email` | `jordan.lee@example.com` | Dirección de correo electrónico |
| `avatarUrl` | `https://.../avatar.png` | URL de imagen de perfil |
| `roles` | `["Learner"]` | Funciones desempeñadas: administrador, autor, responsable, alumno, administrador de integración (puede ser más de una) |
| `state` | `ACTIVE` | Valor del ciclo de vida del usuario devuelto; conservar su carcasa en lugar de copiar etiquetas de estado de definición de insignia |
| `userType` | `Internal` | `Internal` o `External` |
| `userUniqueId` | `E1234567` | El ID exclusivo de la organización para esta persona (p. ej., ID de empleado). |
| `pointsEarned` / `pointsRedeemed` | `1200` / `300` | Total de interacción devuelto; una configuración de visualización deshabilitada por sí sola no establece que los campos estén ausentes |
| `gamificationEnabled` | `true` | Si los puntos/la tabla de clasificación están activados para este usuario |
| `profile` | `Sales` | Perfil/segmento organizativo |
| `bio` | *(texto libre)* | Biografía autoescrita, si se define |
| `uiLocale` / `contentLocale` | `en_US` | Idioma preferido para la interfaz de ALM / para el contenido |
| `timeZoneCode` | *(código devuelto)* | Código de zona horaria ALM registrado de una respuesta de usuario autorizada; no inferir su valor de un nombre para mostrar |
| `lastLoginDate` | `2026-07-18T09:00:00.000Z` | Hora del último inicio de sesión |
| `preferredResolution` | `1080px` | Resolución de reproducción de vídeo preferida |
| `fields` / `metadata` | *(objeto)* | Campos/atributos de usuario personalizados definidos por cuenta |
| `manager` | *(relación)* → `user` | El gerente de esta persona, si está asignado |
| `account` | *(relación)* → `account` | La cuenta de ALM a la que pertenece este usuario |

Campos obligatorios: **ninguno**.

### Aptitud: campos

Relevante cuando la insignia `model` se resuelve en un nivel de aptitud.

| Campo | Valor de ejemplo | Significado |
| --- | --- | --- |
| `id` | `410` | Identificador único de la aptitud |
| `type` | `skill` | Siempre `skill` |
| `name` | `Spreadsheet Analysis` | Nombre para mostrar |
| `description` | *(texto libre)* | Descripción creada por el administrador |
| `state` | `Active` | `Active` o `Retired` |
| `levels` | *(relación)* → lista de `skillLevel` | Todos los niveles de competencia definidos en esta aptitud |

### Nivel de aptitud: campos

| Campo | Valor de ejemplo | Significado |
| --- | --- | --- |
| `id` | `410_2` | Identificador de recursos de nivel y aptitud; usar el valor devuelto por la API de aptitudes |
| `type` | `skillLevel` | Siempre `skillLevel` |
| `name` | `Advanced` | Nombre para mostrar |
| `level` | `"2"` | Identificador de nivel con valor de cadena en su aptitud |
| `maxCredits` | `30.0` | Créditos máximos concedidos para alcanzar este nivel |
| `skill` | *(relación)* → `skill` | Aptitud de padre |
| `badge` | *(relación)* → `badge` | La insignia (si la hay) adjunta a este nivel |

### Aptitud del objeto de aprendizaje: campos

El vínculo entre un curso/programa/certificación y una etiqueta de aptitud en él.

| Campo | Valor de ejemplo | Significado |
| --- | --- | --- |
| `id` | `course:77341_410` | Identificador aprendizaje-objeto-aptitud devuelto por la relación de aptitudes aprendizaje-objeto |
| `type` | `learningObjectSkill` | Siempre `learningObjectSkill` |
| `credits` | `10.0` | Créditos Este objeto de aprendizaje contribuye a la aptitud |
| `learningObjectId` | *(cadena cuando se proporciona)* | Identificador asociado de objeto de aprendizaje; usar valores devueltos en lugar de inventar un formato |
| `skillLevel` | *(relación)* → `skillLevel` | En qué nivel de aptitud cuenta la finalización de este objeto de aprendizaje |

### Objeto de aprendizaje: campos clave

Curso / programa de aprendizaje / certificación, relevante cuando la insignia `model` se resuelve en una. La lista completa de campos pertenece a la documentación de API de objeto de aprendizaje independiente de ALM; los campos más relevantes son:

| Campo/relación | Valor de ejemplo | Significado | ¿Forzado? |
| --- | --- | --- | --- |
| `id` | `course:77341` | Identificador de objeto de aprendizaje público con su prefijo de tipo | — |
| `type` | `learningObject` | Siempre `learningObject` (el tipo específico está en `loType`) | — |
| `loType` | `course` | `course`, `learningProgram`, `certification` o `jobAid` | — |
| `imageUrl` | *(URL)* | Imagen en miniatura | — |
| `state` | `Published` | `Published` o `Expired` | — |
| `dateCreated` / `datePublished` | *(fecha)* | Cuando se crea/publica | — |
| `duration` | `3600` | Duración total en segundos (actualmente la duración combinada de los módulos con ritmo personalizado) | — |
| `authorNames` | `["Jane Author"]` | Nombres de los autores | — |
| `uniqueId` | *(texto)* | El código de referencia de la organización para este elemento | — |
| `localizedMetadata` | *(matriz, una entrada por idioma)* | Donde se encuentran el nombre para mostrar, la descripción y la descripción general. **No hay ningún campo `name` plano**; lea la entrada que coincida con la configuración regional deseada (o la cuenta predeterminada) | — |
| `catalogs` | `["Onboarding"]` | Catálogos a los que pertenece este artículo | **Sí** |
| `catalogLabels` | *(matriz)* | Etiquetas/etiquetas de catálogo personalizadas | **Sí** |
| `sections` | *(matriz, solo programas de aprendizaje)* | Secciones ordenadas que componen un programa de aprendizaje | **Sí** |
| `authors` | *(relación)* → lista de `user` | Los autores | No |
| `skills` | *(relación)* → lista de `learningObjectSkill` | Aptitudes etiquetadas en este elemento. Para un programa de aprendizaje o una certificación, **ya agrega** las habilidades de cada subelemento, sin necesidad de recorrer cada subobjeto | No |
| `instances` | *(relación)* → lista de `learningObjectInstance` | Instancias de este artículo (p. ej., diferentes programas del mismo curso) | **Sí** |
| `subLOs` | *(relación)* → lista de `learningObject` | Elementos secundarios (por ejemplo, cursos dentro de un programa de aprendizaje) | **Sí** |

>[!NOTE]
>
>loType` can be `jobAid` elsewhere in the ALM API, but this guide covers badges earned through `course`, `learningProgram`, or `certification` only. The per-learning-object badge endpoint (Endpoint 5) rejects `jobAid&grave; ID.

## Extremo 1: GET/insignias

| | |
| --- | --- |
| **Propósito** | Enumere todas las insignias del catálogo de insignias de la cuenta (nombre, ilustración, estado del ciclo de vida; no quién las ganó) |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/badges` |
| **Quién puede llamarlo** | Tokens de alumno y administrador |
| **Devoluciones** | Lista de [registros de insignia](#badge-fields) |
| **`include`** | ❌ no compatible (el distintivo no tiene relaciones) |

### Parámetros de consulta

| Parámetro | Tipo | Obligatorio | Predeterminado | Notas |
| --- | --- | --- | --- | --- |
| `page[offset]` | entero | No | `0` | Índice inicial de la página |
| `page[limit]` | entero | No | `10` | Predeterminado 10. Pueden aceptarse en esta lista páginas más grandes (hasta 100); esta guía utiliza 10 para el comportamiento portátil |
| `sort` | cadena | No | `name` | `name`, `-name` |
| `ids` | matriz | No | — | Id. de insignia separados por comas; **máx. 10**. Los parámetros de paginación no se aplican cuando se proporciona `ids` |

### Ejemplo de solicitud

```http
GET https://learningmanager.adobe.com/primeapi/v2/badges?page[limit]=10&sort=-name
Authorization: Bearer <token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Respuesta

Una lista de registros de insignia con los campos: `id`, `type`, `name`, `imageUrl`, `state`, `externalBadgeId`, `externalBadgeProvider`.

### Administrador frente a alumno

- Los atributos devueltos son **idénticos** para ambas funciones.
- Las llamadas de **contexto de alumno** solo devuelven insignias cuyo `state` es `Active` o `Retired`.
- Las llamadas de **contexto de administrador** no están filtradas por estado **y también pueden devolver `Deleted` insignias.** Controle cada valor `state` de su integración (consulte [Advertencia 4](#important-usage-notes)).

### Resolver un error de solicitud

1. Compruebe los detalles del error y siga los pasos correspondientes en [Respuestas de error](#error-responses). Confirme el token, la región, el usuario y el ID de registro.
2. Pida al administrador que abra Insignias y confirme las definiciones de insignias y su estado actual.
3. No se requiere ningún cambio de autor para los errores de paginación, ordenación o formato de ID del catálogo.

### Posibles errores

`UNAUTHORIZED_ACCESS` (token incorrecto/no disponible); `BAD_REQUEST` (mensaje: El número máximo de identificadores que se pueden pasar a la vez es 10) (más de 10 valores en `ids`). Consulte [Referencia de código de error](#error-code-reference).

## Extremo 2: Obtener una insignia por ID {#get-badges}

**`GET /badges/{id}`**

| | |
| --- | --- |
| **Propósito** | Detalle completo de una sola insignia: nombre, URL de imagen, estado actual |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/badges/{id}` |
| **Quién puede llamarlo** | Tokens de alumno y administrador |
| **Devoluciones** | Un único registro de [insignia](#badge-fields) |
| **`include`** | ❌ no compatible |

### Parámetros de trazado

| Parámetro | Tipo | Obligatorio | Notas |
| --- | --- | --- | --- |
| `id` | cadena | Sí | El identificador de la insignia |

### Ejemplo de solicitud

```http
GET https://learningmanager.adobe.com/primeapi/v2/badges/6210
Authorization: Bearer <token>
```

### Filtrado de estado

La búsqueda de registro único sigue la misma regla de estado que el extremo de lista (consulte [Advertencia 4](#important-usage-notes)):

- **Token del alumno:** una definición eliminada no está disponible. A diferencia del extremo de la lista, esta búsqueda de identificador único devuelve HTTP 400 `OBJECT_DOESNT_EXIST` con título `Object doesn't exist` cuando falta la definición solicitada o está filtrada.
- **Token de administrador:** la insignia se devuelve en cualquier `state`.

### Resolver un error de solicitud

1. Compruebe los detalles del error y siga los pasos correspondientes en [Respuestas de error](#error-responses). Confirme el token, la región, el usuario y el ID de registro.
2. Pida al administrador que abra Insignias y confirme que el ID de insignia pertenece a esta cuenta.
3. Utilice un identificador de insignia de la lista de cuentas; un ID de asignación de insignia de usuario es un identificador diferente.

### Posibles errores

| Escenario | Código de error | Estado HTTP |
| --- | --- | --- |
| El ID de la ruta no existe | `OBJECT_DOESNT_EXIST` | **400** (no 404) |
| Falta el token o no es válido | `UNAUTHORIZED_ACCESS` | 401 |

## Extremo 3: Mostrar registros de insignia de un usuario {#get-user-badges}

| | |
| --- | --- |
| **Propósito** | Enumere los registros de insignia de un usuario en toda la cuenta (cursos, programas de aprendizaje, certificaciones y niveles de aptitud mezclados en una lista). Las insignias obtenidas tienen un valor de `dateAchieved`. La lista también puede contener insignias que el usuario aún no ha obtenido; consulte [Registros ganados y no ganados aún](#earned-and-not-yet-earned-records) |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges` |
| **Quién puede llamarlo** | Administrador (cualquier `userId`); Alumno (**solo posee `userId`**, se aplica estrictamente) |
| **Devoluciones** | Lista de registros [UserBadge](#userbadge-fields) |
| **`include`** | ✅ `badge`, `learner`, `model` (y rutas de acceso más profundas) |

### Parámetros de trazado

| Parámetro | Tipo | Obligatorio | Notas |
| --- | --- | --- | --- |
| `userId` | cadena | Sí | El usuario cuyo registro de insignia desea |

### Registros ganados y no ganados todavía

Tratar un registro `userBadge` como **obtenido sólo cuando `dateAchieved` tiene un valor**. Los extremos `userBadges` también devuelven registros para las insignias que el usuario aún no ha obtenido. Estos vuelven como registros normales sin un valor `dateAchieved`:

- una inscripción que aún está en curso en una instancia de curso o programa de aprendizaje que tiene una insignia adjunta;
- un nivel de aptitud que tiene una insignia adjunta.

Filtre por `dateAchieved` en su aplicación cuando necesite únicamente insignias ganadas. La misma regla se aplica a `GET /users/{userId}/userBadges/{id}` y a la lista de objetos de aprendizaje del Extremo 5.

### Parámetros de consulta

| Parámetro | Tipo | Obligatorio | Predeterminado | Notas |
| --- | --- | --- | --- | --- |
| `include` | cadena | No | — | Consulte el desglose de relaciones a continuación |
| `page[offset]` | entero | No | `0` | Solo función de alumno: índice de inicio. La función de administrador lo ignora |
| `page[limit]` | entero | No | `10` | Use 10 con `include` (el máximo cuando se usa `include`). Se pueden aceptar páginas más grandes sin `include` |
| `page[cursor]` | cadena | No | — | Solo función de administrador: cursor de continuación, no una posición guardada para una sincronización posterior |
| `sort` | cadena | No | `dateAchieved` | `dateAchieved`, `-dateAchieved` |
| `ids` | matriz | No | — | ID de userBadge específicos; **máx. 10**. Los parámetros de paginación no se aplican cuando se proporciona `ids` |

### Perforación de tres niveles de profundidad

`model` está **vinculado**, por lo que la ruta de inclusión útil depende de `modelType`.

**A. Obtenido mediante un nivel de aptitud (`modelType = "skillLevel"`)**

```text
include=badge,learner,model,model.skill,model.skill.levels
```

Resuelve: insignia → alumno → el nivel de aptitud alcanzado → la aptitud principal de ese nivel → cada nivel bajo esa aptitud (activa &quot;está en el nivel 2 de 4, aquí está lo siguiente&quot;).

**B. Se ha obtenido mediante un curso, un programa de aprendizaje o una certificación (`modelType = "learningObject"`)**

```text
include=badge,learner,model,model.skills,model.skills.skillLevel
```

Resuelve: insignia → alumno → el objeto de aprendizaje completado → las aptitudes etiquetadas en él → el nivel de aptitud acreditado por cada etiqueta de aptitud.

### Ejemplo de solicitud

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,learner,model&sort=-dateAchieved&page[limit]=10
Authorization: Bearer <token>
```

### Respuesta

Una lista de registros de UserBadge. Con `include=badge,learner,model`, la respuesta lleva además los registros completos de insignia, alumno (usuario) y modelo (cada uno de `learningObject` o `skillLevel`, por `modelType`), utilizando la [referencia: sección de tablas de campos de objeto](#reference-object-field-tables).

### Administrador frente a alumno

- Forma de atributo idéntica.
- **Token del alumno:** solo tiene su propio id. de usuario en la ruta. Cualquier otro id → error, incluso con un token válido.
- **Token de administrador:** solicita un usuario existente en la cuenta. Una lista de adjudicaciones vacía no establece que el usuario exista; confirme el usuario a través de `GET /users/{id}` antes de interpretar el resultado.
- Los lotes de alumnos y administradores normales requieren que cada ID de asignación proporcionado pertenezca al usuario en la URL; un lote no coincidente devuelve `INCORRECT_FIELD_VALUE`.

### Resolver un error de solicitud

1. Compruebe los detalles del error y siga los pasos correspondientes en [Respuestas de error](#error-responses). Confirme el token, la región, el usuario y el ID de registro.
2. Pida al administrador que confirme el alumno y la insignia.
3. Pida al autor que compruebe la instancia del curso prevista o el logro de nivel de aptitud y la finalización real cuando falte un premio.

### Posibles errores

`USER_MISMATCH` · `BAD_REQUEST` (mensaje: El número máximo de identificadores que se pueden pasar a la vez es 10) · `MODEL_PATH_DOESNT_EXIST` / `TOO_LONG_MODEL_PATH` (erróneo `include`) · `UNAUTHORIZED_ACCESS`. Consulte [Referencia de código de error](#error-code-reference).

## Extremo 4: Obtener un registro de insignia para un usuario {#get-users-userbadges}

| | |
| --- | --- |
| **Propósito** | Un registro específico de insignia ganada con todo detalle |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges/{id}` |
| **Quién puede llamarlo** | Administrador (cualquier usuario); Alumno (solo uno mismo, como extremo 3) |
| **Devoluciones** | Un único registro [UserBadge](#userbadge-fields) |
| **`include`** | ✅ `badge`, `learner`, `model`, además de rutas más profundas de `model` (p. ej., `model.skill`) |
| **Paginación/ordenación** | Ninguno (registro único) |

### Parámetros de trazado

| Parámetro | Tipo | Obligatorio | Notas |
| --- | --- | --- | --- |
| `userId` | cadena | Sí | El usuario propietario de este registro de insignia |
| `id` | cadena | Sí | El propio id del registro userBadge |

### Parámetros de consulta

| Parámetro | Tipo | Obligatorio | Notas |
| --- | --- | --- | --- |
| `include` | cadena | No | Las mismas tres relaciones que el extremo 3, además de rutas más profundas de `model` |

### Ejemplo de solicitud

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=badge,model,model.skill,model.skill.levels
Authorization: Bearer <token>
```

### Respuesta

Un único registro de insignia de usuario más (con la inclusión anterior) la insignia relacionada, el nivel de aptitud a través del cual se obtuvo, la aptitud principal de ese nivel y todos los niveles por debajo de esa aptitud.

### Resolver un error de solicitud

1. Compruebe los detalles del error y siga los pasos correspondientes en [Respuestas de error](#error-responses). Confirme el token, la región, el usuario y el ID de registro.
2. Pida al administrador que confirme que la asignación pertenece al alumno de destino.
3. Pregunte al autor sobre la finalización del aprendizaje solo si no se ha obtenido el premio esperado.

### Posibles errores

| Escenario | Código de error | Estado HTTP |
| --- | --- | --- |
| La combinación `userId`/`id` no existe | `OBJECT_DOESNT_EXIST` | 400 |
| El `id` existe pero no pertenece al `userId` en la ruta de acceso | `INCORRECT_FIELD_VALUE` o `USER_MISMATCH` | 400 |
| Token de alumno utilizado con `userId` de otra persona | `USER_MISMATCH` | 400 |
| Falta el token o no es válido | `UNAUTHORIZED_ACCESS` | 401 |

## Extremo 5: Obtener registros de insignia de un objeto de aprendizaje {#get-users-learning-objects}

| | |
| --- | --- |
| **Propósito** | Para un usuario y un objeto de aprendizaje (curso, programa de aprendizaje o certificación), los registros de insignia de ese objeto de aprendizaje. Se obtiene un registro cuando `dateAchieved` está presente |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/learningObjects/{loId}/userBadges` |
| **Quién puede llamarlo** | **Solo administrador**: sin ámbito de alumno; se rechaza un token de alumno independientemente de `userId` (incluido el suyo propio) |
| **Uso previsto** | Informes del administrador o el responsable (&quot;¿Esta persona ha ganado la insignia de este curso?&quot;), no de autoservicio del alumno |
| **Devoluciones** | Lista de registros [UserBadge](#userbadge-fields) cuando hay disponibles resultados coincidentes; ningún registro coincidente es un error |
| **`include`** | ✅ Mismas relaciones que los extremos 3 y 4 |
| **`ids`** | ❌ No compatible: esta es una lista de ámbito por usuario + objeto de aprendizaje, no un extremo de búsqueda por id. |

### Parámetros de trazado

| Parámetro | Tipo | Obligatorio | Notas |
| --- | --- | --- | --- |
| `userId` | cadena | Sí | El usuario cuyas insignias desee |
| `loId` | cadena | Sí | El id. de objeto de aprendizaje **con su prefijo de tipo**: `course:77341`, `learningProgram:<id>` o `certification:<id>`. Un id. sin el prefijo o un id. `jobAid:` se rechaza con HTTP 400 |

### Parámetros de consulta

| Parámetro | Tipo | Obligatorio | Predeterminado | Notas |
| --- | --- | --- | --- | --- |
| `include` | cadena | No | — | Las mismas relaciones que los puntos finales 3 y 4 |
| `page[limit]` | entero | No | `10` | Use 10 con `include` (el máximo cuando se usa `include`). Se pueden aceptar páginas más grandes sin `include` |
| `page[cursor]` | cadena | No | — | Cursor de continuación de la respuesta anterior |
| `sort` | cadena | No | `dateAchieved` | `dateAchieved`, `-dateAchieved` |

### Ejemplo de solicitud

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/learningObjects/course:77341/userBadges?include=badge
Authorization: Bearer <admin-token>
```

### Respuesta

Registros UserBadge que coinciden con el usuario y el objeto de aprendizaje especificados. No suponga un resultado de registro cero exitoso o un límite universal de una sola adjudicación.

**No hay registro coincidente → HTTP 400, no es una lista vacía.** Cuando el usuario existe y el ID de objeto de aprendizaje es válido, pero no hay ningún registro coincidente, la API devuelve HTTP 400 con el mensaje &quot;No existe ninguna insignia de usuario para la combinación de usuario y objeto de aprendizaje dada&quot;. Esto sucede cuando el usuario no está inscrito en el objeto de aprendizaje, cuando la instancia en la que se inscribe el usuario no tiene ninguna insignia adjunta o cuando el usuario completó el objeto de aprendizaje sin que se le concediera la insignia. Un ID de objeto de aprendizaje mal escrito tiene el mismo aspecto, así que compruebe primero el formato del ID.

**Una inscripción no finalizada devuelve HTTP 200.** Cuando el usuario está inscrito en una instancia que tiene una insignia pero no la ha finalizado, la API devuelve un registro sin un valor `dateAchieved`. Tratar un registro como ganado sólo cuando `dateAchieved` está presente.

### Resolver un error de solicitud

1. Compruebe los detalles del error y siga los pasos correspondientes en [Respuestas de error](#error-responses). Confirme el identificador de token, región, usuario y registro, y confirme que `loId` lleva su prefijo de tipo (por ejemplo, `course:77341`).
2. Pida al administrador de integración que confirme el acceso de lectura del administrador y al administrador que confirme el alumno y el objeto de aprendizaje.
3. Pida al autor que compruebe la insignia adjunta a la instancia deseada y los requisitos de finalización cuando no se devuelve ninguna adjudicación.

### Posibles errores

| Escenario | Resultado |
| --- | --- |
| Token del alumno o un token de administrador no válido o caducado | Se rechaza la solicitud. consulte [Problema de inicio de sesión o token de acceso](#access-token-or-sign-in-problem-unauthorized_access-http-401) |
| `loId` sin un prefijo de tipo o un identificador `jobAid:` | HTTP 400 &quot;No existe ninguna insignia de usuario para la combinación de usuario y objeto de aprendizaje dada&quot; |
| Objeto de aprendizaje válido, pero el usuario no tiene ninguna inscripción coincidente con una insignia (no inscrito, no hay insignia en la instancia o completado sin una asignación). | HTTP 400 con el mismo mensaje |
| Objeto de aprendizaje válido, usuario inscrito en una instancia con una insignia pero sin finalizar | HTTP 200 con un registro que no tiene `dateAchieved` |
| `userId` desconocido | HTTP 400 &quot;userId no válido&quot; |
| `userId` no coincide con el usuario propietario del registro de asignaciones | `INCORRECT_FIELD_VALUE` o `USER_MISMATCH`, HTTP 400 |

## Por qué no hay POST/PATCH para las insignias

Los cinco puntos finales son **de solo lectura (GET)**. No hay ninguna forma documentada públicamente, a través de esta API, de:

- crear una insignia;
- actualizar el nombre, la ilustración o el estado de una insignia;
- adjuntar una insignia a un curso/programa/certificación/nivel de aptitud;
- emitir manualmente una insignia a un alumno.

Administre las definiciones de insignia en **insignias** (panel izquierdo de la IU de administración) y adjunte la insignia en la configuración de nivel de aptitud, curso, programa de aprendizaje o certificación correspondiente. Utilice las cinco API de lectura para recuperar definiciones de insignia y premios obtenidos.

En consecuencia, no hay carga de solicitud, ni JSON de carga de muestra ni campos de carga obligatorios para documentar. Si su integración necesita una insignia para existir, adjuntarse y recibir una adjudicación, configúrela primero en la interfaz de usuario del administrador de ALM. El trabajo de la API consiste estrictamente en **leer** el catálogo de insignias y las insignias obtenidas de cada alumno para sistemas externos (integraciones de LMS, sistemas de RR. HH., portales personalizados, informes, etc.).

## Ámbito del administrador frente a ámbito del alumno: ¿qué es realmente diferente?

La familia de API de insignias **not** cambia los atributos por función: los tokens de alumno y administrador ven los mismos campos en `badge` y `userBadge`. Las diferencias son **cuyos datos** puede solicitar y **qué estados de insignia** se devuelven.

| Aspecto | Token del alumno | Token de administrador |
| --- | --- | --- |
| `GET /badges`, `GET /badges/{id}` | Solo insignias `Active` y `Retired` | Cada insignia, incluido `Deleted` |
| `GET /users/{userId}/userBadges(/{id})` | Sólo donde `userId` = identificador propio del llamador | Cualquier `userId` en la cuenta |
| `GET /users/{userId}/learningObjects/{loId}/userBadges` | No se puede acceder en absoluto | Acceso completo, cualquier usuario |
| Insignia de estados del ciclo de vida visibles en `/badges` | Limitado a `Active` / `Retired` | Sin filtrar por estado |

**En la práctica:**

- **Funciones para el alumno** (página personal &quot;Mis insignias&quot;, flujo &quot;compartir mis credenciales&quot;): Los extremos 1-4 con un token de alumno, `userId` = self.
- **Funciones orientadas al administrador/responsable** (auditorías de insignias en toda la organización, finalización del curso + informes de insignias, exportación en bloque para una migración de LMS): los cinco puntos finales con un token de administrador.

## Notas importantes de uso

1. **&quot;No encontrado&quot; vuelve como HTTP 400, no como 404.**
Los registros de insignia, usuario o insignia que faltan normalmente devuelven `400 Bad Request`, con `code: "OBJECT_DOESNT_EXIST"` cuando lo proporciona la API. Inspect muestra el estado real y los diagnósticos disponibles de `code`, `title`, `source.info` o metadatos en lugar de asumir un campo plano de `error`. Un `400` también puede significar una entrada con formato incorrecto o una discrepancia de acceso de alumno/usuario. `401` indica un error de autenticación o autorización, incluido un token que carece de los permisos necesarios; también pueden producirse otros estados, incluidas las respuestas a fallos del servicio; no inferir su origen únicamente a partir del estatus. Consulte [Respuestas de error](#error-responses).

2. **Retirar una insignia no la oculta a la API.**
Sigue apareciendo una insignia Retirado en `GET /badges` (tokens de administrador y alumno) con `state: "Retired"`. Para mostrar solo las insignias que se pueden asignar actualmente, filtre `state == "Active"` usted mismo.

3. **La insignia de un alumno que ya se ha ganado no se ve afectada por una retirada posterior.**
Si el distintivo X se retira después de que un alumno lo haya obtenido, su registro `userBadge` se sigue resolviendo normalmente: la misma dirección URL de aserción, la misma imagen. El retiro es sólo para el futuro; no elimina los premios obtenidos de la API.

4. **Estados de insignia y quién los ve.**
Una insignia es `Active`, `Retired` o `Deleted`. Para los tokens de **alumno**, `GET /badges`, el filtro `ids` y `GET /badges/{id}` solo devuelven insignias `Active` y `Retired`; se omite el distintivo `Deleted` en los resultados correctos de lista/lote, mientras que la búsqueda de un solo identificador devuelve HTTP 400 cuando su definición solicitada no está disponible. Los tokens de **Admin** no se filtran, así que controla `Deleted` en las integraciones de administración y no trata &quot;not `Retired`&quot; como &quot;safe to treatment as active&quot;.

5. **`modelType`solo tiene dos valores: `learningObject` o `skillLevel`.**
Nunca `course`, `certification` o `learningProgram` directamente; los tres se contraen en `learningObject`. Para saber cuál, `include=model` y leer el `loType` del objeto resuelto.

6. **Los tokens de alumno están bloqueados de forma rígida en sus propios `userId`.**
Se rechaza cualquier otro id. de usuario, incluso uno válido, normalmente con `USER_MISMATCH`. Se trata de una comprobación estricta por solicitud que impide que un alumno lea el historial de insignias de otro.

7. **`/badges`y `/badges/{id}` no tienen ningún parámetro `include`.**
Solo los tres puntos finales `userBadge` admiten `include`. Para obtener el nombre o la imagen de una insignia junto a `userBadge`, use `include=badge` en la llamada de `userBadge`.

8. **Cada ruta de acceso `include` está limitada a 7 segmentos separados por puntos.**
El límite se aplica por ruta separada por comas (p. ej., `model.skill.levels` = 3 segmentos), no a todo el valor `include`. El tutorial incluye cadenas útiles de cuatro segmentos. Validar cada segmento con respecto al modelo real y las restricciones de punto final; no inferir rutas válidas únicamente a partir de la profundidad máxima. Un problema al cargar un recurso incluido puede dejar `included` incompleto sin error, así que compare los vínculos con `included`.

9. **Empieza por `page[limit]=10`.**
Algunas solicitudes de listas de insignias de usuario pueden aceptar páginas más grandes cuando se omite `include`; agregar `include` limita la página a 10. Compruebe el punto final en la referencia de la API Swagger antes de aumentar el tamaño de la página. Mantenga los lotes de identificación en 10. Utilice la paginación de desplazamiento para listas de insignias de alumnos y cursores devueltos para listas de insignias de administrador; las listas del administrador omiten `page[offset]` y tratan un cursor que no es un número como el inicio de la lista. Una página completa puede ir seguida de una página final vacía. Para la sincronización programada, inicie una nueva exploración y actualice los registros con el identificador `userBadge`. Un cursor guardado no es un punto de partida garantizado para una sincronización posterior.

10. **`ids`sigue siendo un límite de lote independiente de 10.**
Se produce un error al pasar 25 identificadores en una llamada; lote en grupos de 10.

11. **`expiryDate`y `assertionUrl` son opcionales.**
Tratar `expiryDate` como opcional y no inferir una directiva de caducidad de un valor ausente. Compruebe que `assertionUrl` está presente antes de usarlo.

12. Se publican **límites de tasas de alumnos por operación.**
La referencia de API enumera 15, 20, 21 y 15 solicitudes por minuto para las cuatro operaciones accesibles para el alumno (consulte [Límites de velocidad](#rate-limits)); no publica un límite para la función de administrador. Para los trabajos de sincronización que se ejecutan en bucle sobre muchos usuarios, añada un ritmo deliberado y considere las respuestas de limitación como una señal para reducir la velocidad, no vuelva a intentarlo de inmediato. Confirme los límites de su cuenta con la ayuda de ALM: los umbrales pueden cambiar.

13. **Los nombres de insignia no se localizan.**
Se devuelve un único `name`, sin matriz por configuración regional, a diferencia de los cursos/programas/certificaciones (que exponen `localizedMetadata`). En organizaciones en varios idiomas, el nombre de la insignia vuelve a aparecer en un idioma (normalmente, el valor predeterminado de la cuenta), no en la configuración regional del alumno.

14. **Cada región de ALM es un sistema completamente separado.**
Los hosts comerciales/estadounidenses, de la UE y de APAC no comparten datos: un token, ID de usuario o ID de insignia de una región no significa nada en otra. Llame siempre al host regional en el que reside su cuenta.

15. **El extremo 5 informa de que no hay ningún registro coincidente como error.**
A diferencia de los puntos finales 3 y 4, un usuario sin registro de insignia coincidente para el objeto de aprendizaje solicitado obtiene HTTP 400, no una lista vacía. Un usuario con una inscripción no finalizada en una instancia que tiene una insignia obtiene HTTP 200 y un registro sin `dateAchieved` (consulte [Extremo 5](#get-users-learning-objects)).

## Comparar los resultados de la interfaz de usuario y la API

| comportamiento de IU | Comportamiento de API | Implicación |
| --- | --- | --- |
| La configuración de **insignia** en una instancia de curso o programa de aprendizaje | Ningún booleano equivalente. Una insignia configurada solo aparece como la presencia (o ausencia) de la relación `badge` en la instancia del objeto de aprendizaje | Para comprobar si &quot;esta instancia tiene una insignia&quot;, compruebe si la relación se resuelve, no para una marca |
| Las vistas de alumno muestran **insignias no obtenidas atenuadas** (descarga deshabilitada) | `userBadges` puede devolver registros de insignias que el alumno tiene **aún no obtenidas** (una inscripción en curso en una instancia que tiene una insignia o un nivel de aptitud que tiene una insignia). Estos registros no tienen ningún valor `dateAchieved` | Tratar un registro con `dateAchieved` como ganado. Para crear una cuadrícula bloqueada, determine qué insignias existen y se adjuntan al contenido en el que está inscrito el alumno o para el que tiene derecho, y compárelas con su cliente de `userBadges` |
| Los alumnos pueden **descargar en bloque** insignias obtenidas | Estos cinco puntos finales no documentan una operación de descarga masiva de imágenes hechas un bake o PDF. `assertionUrl` identifica el JSON de aserción; la insignia incluida `imageUrl` es una ilustración de definición, no necesariamente una imagen hecha un bake específica del alumno | Enumerar `userBadges` para recopilar metadatos/aserciones de adjudicación. Utilice el flujo de trabajo de descarga de interfaz de usuario compatible o una función de exportación documentada por separado para imágenes/PDF hechos un bake; recuperación de la aserción JSON no reproduce esas descargas |
| Imagen de insignia cargada en la IU del administrador | Solo se devuelve un `imageUrl` resuelto | No se puede inferir el tipo de archivo cargado originalmente |
| Un administrador configura una insignia de nivel de aptitud **por nivel** | `skillLevel` no dice explícitamente &quot;sin insignia&quot;: la relación de `badge` simplemente no se resolverá | No suponga que cada nivel de aptitud tiene una insignia solo porque Aptitudes está activada |

## Crea experiencias con insignias

1. **Sincronización nocturna de HRIS/LMS de la cartera de insignias completa de un alumno**
   - Extremo: `GET /users/{userId}/userBadges?include=badge&sort=-dateAchieved`
   - Inicie una nueva secuencia de solicitudes en cada ejecución programada. El extremo 3 del alumno utiliza la paginación de desplazamiento publicada; admin El Extremo 3 solo utiliza los cursores devueltos dentro de esa ejecución, conservando el mismo usuario, filtros y ordenación.
   - Agregue o actualice registros y quite duplicados mediante el id. `userBadge` y, a continuación, compruebe que el resultado contiene los registros que necesita la integración. El cursor de una ejecución anterior no es un punto de control incremental garantizado ni una fuente de cambio; no se comprometa a obtener únicamente premios nuevos o actualizados.
   - Escriba el nombre de la insignia + imagen + fecha de logro en el sistema externo de talento/recursos humanos sin una segunda búsqueda de detalles de la insignia.

2. **Página de &quot;muro de logros&quot; para toda la organización de un portal de intranet**
   - Extremo: `GET /badges?sort=name&page[limit]=10`, en bucle en todas las páginas.
   - Crea un catálogo estático y navegable de todas las insignias que se ofrecen, útil para una página de incorporación de &quot;Esto es lo que puedes ganar&quot;, actualizada según una programación.

3. **Auditoría de mantenimiento del catálogo de insignias**
   - Extremo: `GET /badges` (administrador), la lista completa se extrae periódicamente.
   - Marca las insignias en el estado `Retired` o `Deleted` para que L&amp;D tenga una lista en ejecución para comprobar si hay reincorporación o limpieza, comparada con la que aún tienen alumnos activos inscritos en su curso o programa vinculado.

4. **Informe de finalización por curso + administrador de insignias**
   - Extremo: `GET /users/{userId}/learningObjects/{loId}/userBadges` (administrador) por informe directo para un identificador de curso determinado con su prefijo de tipo (por ejemplo, `course:77341`).
   - Crea un curso completado frente a &quot;ha completado y obtenido la insignia&quot;. Trate la respuesta HTTP 400 &quot;sin insignia&quot; como &quot;sin registro de insignia coincidente&quot; y un registro sin `dateAchieved` como &quot;en curso, no ganado&quot;. El hecho de que se les asigne una insignia añadida después de que algunos alumnos la completen depende del comportamiento de su cuenta, por lo que debe confirmarla con un alumno de prueba.

5. **Página &quot;Verificar esta credencial&quot; basada en consentimiento**
   - Búsqueda autorizada en el servidor: `GET /users/{userId}/userBadges/{id}?include=badge,learner`. `include=learner` recupera el usuario relacionado cuando se necesita un nombre de alumno consentido; `include=badge` por sí solo no lo proporciona.
   - Cada llamada de ALM todavía requiere un token de OAuth válido: un token de alumno está restringido al propio alumno `userId`; cualquier búsqueda administrativa permitida utiliza un token con ámbito adecuado que se mantiene únicamente en un motor de confianza. Mantén los tokens de portador y los secretos de cliente fuera de las páginas públicas, el código del navegador, las direcciones URL y los registros.
   - Autentique a la persona que inició el uso compartido y compruebe su autoridad para compartir esa asignación específica. Vincule cada recurso compartido a un alumno o premio autorizado mediante una referencia de recurso compartido inconcebible; no exponga un proxy no restringido que acepte pares arbitrarios `userId`/badge-id bajo un token de administrador.
   - Obtener el consentimiento explícito del alumno para la información exacta revelada. Devolver solo una carga útil de visualización aprobada, como el nombre consentido, la ilustración de la insignia y la fecha de logro; no reenvíe nunca el objeto de alumno incluido completo ni publique de forma predeterminada correos electrónicos, campos personalizados, identificadores internos o una dirección URL de aserción que pueda identificarlo. Respaldar la caducidad/revocación del uso compartido y evitar conservar los datos públicos/almacenados en caché después de retirar el uso compartido.
   - Trate una página de verificación pública como un flujo de trabajo de aplicación autorizado por separado, no como un extremo de ALM anónimo. Las API de alumno no se deben reutilizar como fuente anónima/de usuario compartido; confirmar que el uso de verificación externa previsto cumple con los requisitos de uso y privacidad admitidos de ALM. Validar la validez del emisor y la credencial actual a través del proceso de verificación respaldado por el emisor/proveedor; la visualización de ilustraciones o una URL de aserción por sí sola no es una verificación independiente.

## Conectar insignias con datos de aprendizaje

1. **Página completa de dominio de habilidades**
   - Combine `GET /users/{userId}/userBadges?include=model,model.skill,model.skill.levels` (insignia en el nivel de aptitud actual, su aptitud, todos los niveles de esa aptitud) con `GET /users/{userId}/userSkills` (progreso/créditos actuales).
   - Potencia una página: &quot;tu nivel actual, la insignia que tienes para él y cómo se ve el siguiente nivel&quot;.

2. **Vista previa de la insignia del curso antes de la inscripción y confirmación después de**
   - **Antes de la inscripción:** usa la propia relación de `badge` de la instancia del curso (a través de los puntos finales de detalles del curso/programa, fuera del ámbito de esta guía) para mostrar &quot;Completa esto para obtener información: [imagen/nombre de insignia].&quot;
   - **Después de la finalización:** use `GET /users/{userId}/learningObjects/{loId}/userBadges` (administrador, panel del administrador; `loId` con su prefijo de tipo) o `GET /users/{userId}/userBadges` (página propia del alumno) para confirmar la asignación.
   - Este patrón de dos etapas (relación aprendizaje-objeto antes de la finalización, `userBadges` después de la finalización) es el flujo estándar &quot;ganarás esto&quot; → &quot;ganaste esto&quot;.

3. **Tabla de clasificación de los mejores ganadores de insignias en toda la organización**
   - Como administrador, recorre en bucle `GET /users/{userId}/userBadges` un grupo de usuarios y recopila todos los identificadores de insignia distintos.
   - Resuelva nombres e imágenes a través de `GET /badges?ids=<up to 10 ids>` en lotes en lugar de una búsqueda por insignia, lo que reduce un problema de llamada N a un puñado de llamadas.

4. **Exportación combinada de credenciales de certificado e insignia**
   - Para objetos de aprendizaje de tipo de certificación, empareje la insignia obtenida (`userBadges`, `modelType = learningObject`, `model` que resuelve la certificación) con los datos de finalización/inscripción propios de la certificación (fuera del ámbito de esta guía).
   - Produce un PDF o una página web que muestra tanto el certificado de finalización como la insignia, lo que resulta útil para los paquetes de cumplimiento/auditoría.

5. **Entrega de verificación externa**
   - Extraer `GET /users/{userId}/userBadges?include=badge`.
   - Para cualquier insignia incluida con un valor no nulo de `externalBadgeProvider`, ofrezca al alumno un vínculo a la credencial alojada externamente, utilizando el formato de dirección URL documentado por ese proveedor, junto con `assertionUrl` de `userBadge`. No cree una dirección URL de proveedor a partir de `externalBadgeId` a menos que el proveedor documente ese patrón.
   - Esta ruta se aplica a las insignias vinculadas a un servicio de insignias externo. Una insignia que un alumno comparte con una mochila de Badgr no tiene ningún valor `externalBadgeProvider`, por lo que no se espera ninguno.
   - Proporciona a los alumnos una ruta a la credencial de alojamiento externo y verificación independiente (p. ej., para LinkedIn).

## Resolver problemas comunes

| Síntoma | Causa probable / acción |
| --- | --- |
| Obteniendo **400** donde esperabas **404** | Común para esta familia de API ([Advertencia 1](#important-usage-notes)). Inspect muestra el estado real más los diagnósticos disponibles de `code`, `title`, `source.info` o metadatos; no se supone que todas las respuestas tienen campos planos `error`/`detail` |
| Se rechazó el token de alumno para un `userId` que está seguro de que es correcto | Es probable que esté pasando un ID de usuario diferente: los tokens de alumno están restringidos a su propio ID en cada extremo de `userBadges` |
| Error del token de alumno en `/users/{userId}/learningObjects/{loId}/userBadges` incluso con su propio id. | Esperado: este extremo no tiene ámbito de alumno; usar un token de administrador |
| El extremo 5 devuelve 400 &quot;No existe ninguna insignia de usuario...&quot; | Compruebe que `loId` tiene su prefijo de tipo (`course:`, `learningProgram:`, `certification:`). Si el formato es correcto, el usuario no tiene ningún registro coincidente: si no están inscritos en ese objeto de aprendizaje, la instancia inscrita no tiene insignia o la han completado sin que se les haya concedido la insignia |
| Error de solicitud de `ids` | Estás pasando más de 10 niños |
| Error de `include` con un error de ruta | Revisar la ortografía/mayúsculas de las relaciones; confirmar que ningún trazado de puntos supere los 7 segmentos |
| Una insignia retirada sigue apareciendo en todas partes | Se esperaba: al retirarse, no se quita de `/badges` ni de los alumnos que lo obtuvieron; filtrar en el lado cliente de `state` |
| Falta una insignia eliminada para un token de alumno | Se esperaba: las llamadas de alumno devuelven solo insignias de `Active` y `Retired` |
| Aparece una insignia que el alumno no ha obtenido en `userBadges` | Se espera para una inscripción en curso en una instancia que tiene una insignia y para un nivel de aptitud que tiene una insignia. El registro no tiene ningún valor `dateAchieved`. Filtrar por `dateAchieved` para mostrar solo las insignias obtenidas |
| El curso/programa/certificación completado no está generando un `userBadge` | Confirme en la IU del administrador que hay una insignia adjunta a esa instancia específica, y si se ha adjuntado antes o después de que el alumno la complete. La asignación a usuarios que hayan completado la cuenta con anterioridad depende del comportamiento de esta; confirmar con un alumno de prueba |
| Rendimiento lento / limitación de búsquedas de insignias en bucle | La referencia de API muestra de 15 a 21 solicitudes por minuto para operaciones del alumno y el límite aplicado puede diferir (consulte la nota sobre límites de solicitudes en la parte superior de esta guía). Respeta `Retry-After` en HTTP 429, añade retroceso y ritmo, y confirma los límites de tu cuenta con la compatibilidad con ALM |
| Nombre de la insignia en el idioma incorrecto (varias configuraciones regionales) | Se esperaba: el nombre de insignia es una única cadena no localizada. |
| La solicitud devuelve &quot;no encontrado&quot; o se vacía de forma inesperada | Confirme que el host (Sección 3) y el token coinciden con la región de su cuenta |

## Preguntas más frecuentes

**Q: ¿Puedo crear o actualizar una insignia a través de la API?**
No. La creación, edición, retirada y asociación a un curso/programa/certificación/nivel de aptitud son solo para IU de administrador. La API es de solo lectura; no hay formato de carga.

**Q: ¿Puede un alumno ver las insignias de otro alumno a través de esta API?**
No con un token con ámbito de alumno: está restringido a su propio ID de usuario en cada extremo por usuario. Las insignias de otro usuario requieren un token con ámbito de administración.

**Q: ¿Por qué `GET /badges/{id}` no admite `include`?**
El recurso de insignia no tiene relaciones: es un objeto de definición plana. Solo `userBadge` tiene relaciones (`badge`, `learner`, `model`).

**Q: ¿Devuelve `userBadges` solo las insignias que ha obtenido un alumno?**
No. También puede devolver registros de insignias que el alumno aún no ha obtenido: una inscripción en curso en una instancia que tiene una insignia o un nivel de aptitud que tiene una insignia. Esos registros no tienen valor `dateAchieved`. Tratar un registro como ganado sólo cuando `dateAchieved` está presente.

**Q: ¿Cómo sé si se ha obtenido un `userBadge` mediante un curso en lugar de un nivel de aptitud?**
Comprobar `modelType`: `"learningObject"` abarca cursos, programas de aprendizaje y certificaciones (use `include=model` y lea `loType` para saber cuáles); `"skillLevel"` significa que se obtuvo al alcanzar un nivel de competencia en una Habilidad.

**Q: ¿Retirar una insignia se la quita a la gente que ya la ganó?**
No. Retirarse solo afecta a si se puede adjuntar de nuevo. Los titulares existentes lo mantienen sin cambios.

**Q: ¿Qué significa &quot;insignia externa&quot; y necesito algo especial para leerla mediante API?**
Hace referencia a una insignia vinculada a un servicio externo de emisión de insignias (el conector de Credly en la implementación actual). No se necesita una llamada especial: si una insignia está vinculada externamente, `externalBadgeId` / `externalBadgeProvider` se rellenan en el mismo objeto de insignia. Compartir una insignia ganada en una mochila de Badgr es una función independiente y no la rellena.

**Q: ¿Cuál es el número máximo de insignias/insignias de usuario que puedo obtener en una llamada?**
Use un tamaño de página de 10 de forma portátil y como máximo 10 valores en un lote de `ids`. Algunas solicitudes de lista aceptan hasta 100 registros sin `include`; cualquier solicitud con `include` está limitada a 10. Verifique cualquier optimización de página más grande en el terminal de destino en lugar de suponer que se aplica a toda la familia.

**Q: Tengo un 401... ¿Qué significa eso aquí, contra un 400?**
401 indica un error de autenticación o autorización (tokens no disponibles, no válidos o con un ámbito insuficiente). Faltan registros y la entrada no es válida usa 400; los errores de coincidencia de alumno/usuario también utilizan 400, y los errores de puerta de enlace pueden utilizar otros estados. Inspect muestra el estado y los campos devueltos en lugar de suponer una estructura de respuesta plana de `{error, detail}` o un código en cada error; consulte [Respuestas de error](#error-responses).

**Q: ¿Puedo obtener una lista &quot;bloqueada&quot; de insignias que un alumno no ha obtenido todavía, directamente desde la API?**
No directamente. `userBadges` devuelve sólo las insignias obtenidas. Identifica qué insignias existen y se adjuntan al contenido con el que está interactuando el alumno y, a continuación, realiza una diferencia con su lista real de `userBadges`.

**Q: ¿Puedo probar estos puntos finales sin escribir primero código?**
Sí: cada punto final se encuentra bajo la etiqueta `badge` en las páginas de referencia de API interactivas de ALM (sección 3), una por región. Autentíquese allí y ejecute solicitudes en directo desde el navegador.

**Q: Mi cuenta está en la instancia de la UE o APAC. ¿Cambia algo?**
No. Los extremos, los parámetros, los campos y el comportamiento son idénticos en todas las regiones. Sólo cambian el host y la página de referencia regional. Las regiones son copias totalmente independientes del mismo sistema, por lo que los tokens y los identificadores de una no funcionarán en otra.
