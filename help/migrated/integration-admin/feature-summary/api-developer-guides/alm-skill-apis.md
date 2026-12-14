---
title: 'API de Adobe Learning Manager Skill: Guía del desarrollador'
description: Lee las definiciones y los niveles de habilidades, realiza un seguimiento del progreso de las habilidades de los alumnos y gestiona los intereses de las habilidades de los alumnos en tus aplicaciones.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: skill
endpoint_count: 8
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '10727'
ht-degree: 1%
---

# API de Adobe Learning Manager Skill: Guía del desarrollador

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

Incorpora las habilidades de Adobe Learning Manager a tus propias aplicaciones. Con las API de aptitudes, puede mostrar las aptitudes que ha definido su organización, mostrar el progreso de cada alumno hacia los niveles de aptitudes y dejar que los alumnos registren las aptitudes que desean desarrollar para que su experiencia pueda sugerir un aprendizaje relevante.

En esta guía se explican las ocho operaciones del grupo **skill** de la referencia de API, tanto para acceso de alumno como de administrador. Para cada operación encontrará los permisos, parámetros, ejemplos de solicitudes y respuestas, información relacionada que puede solicitar con `include`, requisitos de configuración y pasos de solución de problemas.

**Antes de comenzar:** Registre la aplicación y obtenga un token de acceso con los permisos necesarios. Solicitudes de prueba que añaden o eliminan intereses de aptitudes en una cuenta de prueba antes de utilizarlas con datos de alumnos.

[Abra la referencia de la API Swagger de la región de su cuenta](#test-in-the-swagger-api-reference).

## Índice

1. [Ámbito y asignación de recursos](#scope-and-resource-map)
2. [Referencia rápida y matriz de funciones](#quick-reference-and-role-matrix)
3. [Dependencias de configuración de integración, autor y administrador](#admin-author-and-integration-setup-dependencies)
4. [Autenticación, regiones, privacidad y seguridad de escritura](#authentication-regions-privacy-and-write-safety)
5. [Convenciones, identificadores, paginación y límites](#conventions-identifiers-pagination-and-limits)
6. [Campo de recurso y referencia de relación](#resource-field-and-relationship-reference)
7. [Extremo 1: GET/aptitudes](#endpoint-1)
8. [Extremo 2: GET /skills/{id}](#endpoint-2)
9. [Extremo 3: GET /skillInterest/search](#endpoint-3)
10. [Extremo 4: GET /users/{userId}/skillInterests](#endpoint-4)
11. [Extremo 5: POST /users/{userId}/skillInterest/{id}](#endpoint-5)
12. [Extremo 6: DELETE /users/{userId}/skillInterest/{id}](#endpoint-6)
13. [Extremo 7: GET /users/{userId}/userSkills](#endpoint-7)
14. [Extremo 8: GET /users/{userId}/userSkills/{id}](#endpoint-8)
15. [Solucionar errores](#troubleshoot-errors)
16. [Notas importantes de uso](#important-usage-notes)
17. [Crear flujos de trabajo comunes](#build-common-workflows)
18. [Resolver problemas y prepararse para el inicio](#resolve-issues-and-prepare-for-launch)
19. [Preguntas más frecuentes](#faq)
20. [Recursos adicionales](#additional-resources)

Para obtener claves JSON exactas y una expansión paso a paso de información relacionada, vea [Usar include para recuperar información relacionada](#use-include-to-retrieve-related-information).

## Ámbito y asignación de recursos

El grupo **skill** de la referencia de API reúne tres tipos de información. Manténgalos separados en su aplicación, porque cada uno responde a una pregunta diferente.

| Área | Operaciones | Pregunta que responde |
| --- | --- | --- |
| Definiciones de aptitudes | `GET /skills`, `GET /skills/{id}` | ¿Qué habilidades y niveles ha definido la organización y qué requiere cada nivel? |
| Intereses de aptitudes | `GET /skillInterest/search`, `GET /users/{userId}/skillInterests`, `POST` y `DELETE /users/{userId}/skillInterest/{id}` | ¿Qué habilidades desea desarrollar un alumno? |
| Aptitudes del usuario | `GET /users/{userId}/userSkills`, `GET /users/{userId}/userSkills/{id}` | ¿Hasta dónde ha progresado un alumno hacia un nivel de aptitud y se ha alcanzado dicho nivel? |

### Terminología importante

- **Aptitud (`skill`)**: una definición de aptitud creada por un administrador, por ejemplo &quot;Visualización de datos&quot;. Tiene un nombre, una descripción opcional, un estado y uno o más niveles. Una definición de aptitud no es un registro del progreso de ningún alumno.
- **Nivel de aptitud (`skillLevel`)**: un nivel de una aptitud, con un nombre, un número de nivel, los créditos necesarios para conseguirlo (`maxCredits`) y una insignia opcional. En la aplicación de administración, una aptitud puede tener hasta tres niveles.
- **Aptitud de usuario (`userSkill`)**: un registro de alumno para un nivel de aptitud. Muestra los créditos que el alumno ha obtenido (`pointsEarned`), cuándo se creó el registro y cuándo se alcanzó el nivel. Los alumnos se asocian con aptitudes a través del aprendizaje en el que se inscriben o cuando un administrador asigna una aptitud.
- **Interés de aptitudes (`userSkillInterest`)**: una aptitud que un alumno ha dicho que desea desarrollar. Un interés no concede créditos, no inscribe al alumno en nada y no es la prueba de que se ha obtenido una aptitud.
- **Aptitud definida por el administrador (`ADMIN_DEFINED`)**: una aptitud definida en su cuenta de Adobe Learning Manager, incluidas las aptitudes importadas de un proveedor de contenido a la lista de aptitudes de la cuenta.
- **Aptitud alineada con el sector (`INDUSTRY_ALIGNED`)**: Una aptitud de la lista de aptitudes del sector que Adobe Learning Manager utiliza para los intereses y recomendaciones de aptitudes. No forma parte de las definiciones de aptitudes de la cuenta, por lo que nunca aparece en `GET /skills`. Las aptitudes alineadas con el sector deben estar habilitadas para la cuenta antes de que pueda usarlas.
- **Créditos**: los créditos de aptitudes que obtiene un alumno al completar un aprendizaje asignado a un nivel de aptitud. Los créditos de aptitudes no son puntos de interacción.

## Referencia rápida y matriz de funciones

Todas las rutas son relativas al host regional seguido de **/primeapi/v2**. En los trazados y nombres de parámetros se distingue entre mayúsculas y minúsculas. &quot;No publicado&quot; significa que la referencia de API no enumera una tasa para esa función. No significa que la operación sea ilimitada.

| # | Operación | Contexto del alumno | Contexto de administrador | Tasa de alumno | Restricción principal |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /skills` | alumno:read | administrador:read | 50 rpm | Devuelve definiciones, no las aptitudes de un alumno |
| 2 | `GET /skills/{id}` | alumno:read | administrador:read | 20 rpm | La aptitud debe existir en la cuenta y tener al menos un nivel |
| 3 | `GET /skillInterest/search` | alumno:read | administrador:read | 15 rpm | Tipo de interés requerido; solo aptitudes activas; paginación del cursor |
| 4 | `GET /users/{userId}/skillInterests` | alumno:read | administrador:read | 15 rpm | Tipo de interés requerido; los alumnos solo pueden leer sus propios |
| 5 | `POST /users/{userId}/skillInterest/{id}` | alumno:write | administrador:write | 15 rpm | Sólo parámetro de consulta, sin cuerpo; los alumnos solo pueden añadir sus propios |
| 6 | `DELETE /users/{userId}/skillInterest/{id}` | alumno:write | administrador:write | 15 rpm | Sólo parámetro de consulta, sin cuerpo; confirmar el resultado con una lectura |
| 7 | `GET /users/{userId}/userSkills` | alumno:read | administrador:read | 20 rpm | Los alumnos sólo pueden leer los suyos propios; Los ID deben pertenecer al usuario de la ruta |
| 8 | `GET /users/{userId}/userSkills/{id}` | alumno:read | administrador:read | 15 rpm | El ID de aptitud de usuario debe pertenecer al usuario de la ruta |

La referencia de API solo publica las tasas de alumno. No se ha publicado ninguna tasa de administrador para estas operaciones. Los límites de cuenta, aplicación y puerta de enlace pueden seguir aplicándose.

### Reglas de autorización no obvias

- **Ambas funciones se enumeran para cada operación, pero la función de administrador no es un superconjunto de la función de alumno.** Cada función se comprueba por separado. Un token de alumno no puede llamar a una operación mediante permisos de administrador y un token de administrador no desbloquea el comportamiento de solo alumno.
- **Las llamadas de alumnos son de solo lectura** para conocer los intereses de aptitudes y las aptitudes de los usuarios. El `userId` de la ruta debe ser el ID de usuario propio del alumno que ha iniciado sesión. Use `GET /user` para encontrarlo.
- **Las llamadas de administrador pueden dirigirse a cualquier usuario de la cuenta**, pero los identificadores de registro que pase deben seguir perteneciendo al usuario de la ruta.
- **`filter.excludeSkillInterest`en `GET /skills` siempre usa los propios intereses del llamador.** Con un token de administrador, se refiere a los intereses del administrador, no a los de un alumno en el que esté trabajando.
- **Los ámbitos son permisos de OAuth concedidos a la aplicación, no funciones de cuenta.** Una persona que tenga la función de administrador en la aplicación de administrador todavía necesita un token de acceso con los ámbitos de administrador para las llamadas de administrador.

## Dependencias de configuración de integración, autor y administrador

### Configuración de aptitudes

1. **Administrador:** En la aplicación de administración, seleccione **Aptitudes** en el panel izquierdo. Cree cada aptitud con **Agregar > Agregar aptitudes**, asígnele un nombre y una descripción, agregue hasta tres niveles, establezca los créditos para cada nivel y, opcionalmente, elija una insignia para cada nivel. Estas API no devuelven una aptitud sin niveles.
2. **Administrador:** Utilice las fichas **Activo** y **Retirado** de la página Aptitudes para administrar el ciclo de vida de la aptitud. Una aptitud que se ha retirado no se puede asociar a nuevos cursos o ayudas de trabajo, ni asignarse a alumnos, hasta que se vuelva a publicar. Las asociaciones existentes no se ven afectadas. Solo se puede eliminar una aptitud retirada sin alumnos, cursos ni ayudas de trabajo asociados.
3. **Autor:** Asigna niveles de aptitud y créditos a cursos y otros objetos de aprendizaje. En un curso, use **Configuración > Aptitudes del curso**. Los alumnos obtienen créditos de aptitudes al completar un aprendizaje asignado a un nivel de aptitud.
4. **Administrador:** Si lo desea, asigne una aptitud directamente a los alumnos o grupos de usuarios en la página Aptitudes.
5. **Administrador:** Si las aptitudes se importan de un proveedor de contenido (**Configuración > General > Importación de aptitudes**), las aptitudes importadas se agregan a las aptitudes definidas por el administrador de la cuenta. No son habilidades alineadas con la industria.
6. **Administrador:** Confirme si las aptitudes alineadas con el sector están habilitadas para la cuenta antes de que la aplicación ofrezca el tipo de interés `INDUSTRY_ALIGNED`. Si no está seguro, póngase en contacto con su representante de asistencia de Adobe Learning Manager.
7. **Administrador de integración:** Registre la aplicación solo con los ámbitos que necesita: alumno:read y alumno:write para una experiencia orientada al alumno, o administrador:read y administrador:write para un back-end administrativo de confianza.

### Mapa de dependencias de configuración a API

| Propietario / configuración | Impacto de API | Regla de integración |
| --- | --- | --- |
| Administrador: aptitudes y niveles | Qué aptitudes, niveles, créditos e insignias aparecen en `/skills` | Leer las definiciones de la API en lugar de codificarlas de forma rígida; las aptitudes sin niveles no se devuelven |
| Administrador: Estado Activo/Retirado | `GET /skills` devuelve las aptitudes retiradas a menos que envíe `filter.activeSkillsOnly=true` | Filtrar a aptitudes activas cuando ofrezca opciones a los alumnos |
| Administrador: insignia de nivel | `skillLevel.relationships.badge` y el alumno ha ganado `userBadge` | Una insignia configurada no es una asignación ganada |
| Autor: aptitudes y créditos del curso | Créditos que los alumnos ganan hacia `userSkill.pointsEarned` | Pida al autor que compruebe los créditos cuando un alumno no alcance un nivel |
| Administrador: asignación de aptitudes a alumnos | Qué registros de `userSkill` tiene un alumno | Una aptitud de usuario puede existir antes de que se obtengan los créditos |
| Administrador: capacitación de aptitudes adaptada al sector | Si `INDUSTRY_ALIGNED` solicitudes se realizaron correctamente | Cuando está deshabilitada, cada solicitud `INDUSTRY_ALIGNED` devuelve un error, incluidas lecturas |
| Administrador: importación de aptitudes desde un proveedor de contenido | Las aptitudes importadas se comportan como aptitudes definidas por el administrador | Usar `ADMIN_DEFINED` para estas aptitudes |
| Administrador de integración: ámbitos de aplicación | A qué operaciones de función puede llamar su token | Solicitar sólo los ámbitos que necesita la aplicación |

### Límites de IU y API

Estas API leen las definiciones de aptitudes y los registros de aptitudes de los alumnos, y gestionan los intereses de las aptitudes. No crean, editan, retiran ni eliminan aptitudes, ni cambian niveles o créditos, ni asignan aptitudes a alumnos, ni conceden créditos. Utilice la aplicación de administrador y la aplicación de autor para esas tareas.

## Autenticación, regiones, privacidad y seguridad de escritura

Cada operación de esta guía utiliza un token de portador de OAuth. Las operaciones de lectura necesitan el alumno:read o el administrador:read, y las operaciones de adición y eliminación de interés necesitan el alumno:write o el administrador:write, como se muestra para cada extremo. La función elegida en la referencia de API cambia las operaciones y descripciones mostradas; no cambia los permisos de un token existente.

### Prueba en la referencia de la API Swagger

Abra la referencia correspondiente a la región que alberga su cuenta de Adobe Learning Manager. Utilice el mismo host regional para la autorización y para las solicitudes de API. Si no está seguro de la región que desea utilizar, pida al administrador que confirme la región de inicio de sesión de su cuenta.

| Región Cuenta | Referencia de API Swagger | Host de API |
| --- | --- | --- |
| US | [Abrir la referencia de la API Swagger de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir la referencia de la API Swagger de la UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir la referencia de API Swagger de APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Abrir la referencia de la API de France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Las operaciones, los parámetros y los modelos de aptitudes son los mismos en las tres regiones.

1. En **Seleccionar rol**, elija **Alumno** o **Administrador**, según se especifique para el extremo. Seleccione **Autorizar** e inicie sesión en la cuenta correspondiente. Al seleccionar un rol en la referencia de API, se cambian los puntos finales mostrados; no concede a la aplicación permisos adicionales.
2. Expanda **aptitud** y abra el extremo que desee probar. Introduzca la ruta de acceso y los valores de consulta necesarios. Ninguna de las operaciones de aptitudes acepta un cuerpo de solicitud JSON.
3. Seleccione **Probar!** para enviar la solicitud. Compruebe la **URL de solicitud**, el valor **Curl** generado y el estado y el cuerpo de la respuesta en la misma página. Confirme que la URL de solicitud utiliza el host regional de su cuenta.
4. Elimine los tokens de acceso y los datos personales de la URL de solicitud, el valor de Curl o la respuesta antes de compartirlos.

**Importante:** Use una cuenta de prueba y un alumno de prueba para las operaciones de POST y DELETE. **Pruébelo** envía una solicitud real y cambia los intereses de aptitudes del alumno.

### Encabezados

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Ninguna operación de este grupo envía un cuerpo de solicitud, por lo que no necesita un encabezado `Content-Type`.

### Privacidad y privilegios mínimos

- Utilice tokens de alumno para alumnos que han iniciado sesión y mantenga el acceso de cada alumno individual. No utilice un token de alumno compartido para proporcionar datos de otras personas.
- Mantenga los tokens de administrador en un motor de confianza. No exponga un extremo que acepte cualquier ID de usuario y lo reenvíe con un token de administrador.
- Las habilidades, el progreso y los intereses de un alumno son información personal. Muéstraselas solo al alumno y a las personas que su organización haya autorizado, y mantén los registros al mínimo.
- Las respuestas de error pueden incluir la dirección URL de la solicitud en `source.debugInfo`. Elimine los ID de usuario y los tokens antes de compartir los diagnósticos.

### Tratamiento seguro de los cambios

Al añadir o eliminar una aptitud de interés, se cambia el perfil del alumno y se pueden cambiar sus recomendaciones.

- Ninguna de las solicitudes tiene una clave de prevención duplicada. Si se añade el mismo interés, se devuelve un error (&quot;Este interés de aptitud ya se ha añadido para el usuario&quot;) y si se elimina un interés que no está presente, también se devuelve un error.
- Después de agotar el tiempo de espera o de que no se conozca el resultado, lea los intereses del alumno con `GET /users/{userId}/skillInterests` antes de volver a enviar el cambio.
- Un DELETE correcto devuelve HTTP 200 con un cuerpo vacío, pero esa respuesta no prueba por sí sola que se haya eliminado el interés. Confirme siempre el resultado con una lectura.
- Una respuesta HTTP 400 describe un problema con la solicitud o los datos. Corríjala antes de volver a enviar la solicitud.

## Convenciones, identificadores, paginación y límites

### Identificadores y sobres de recursos

Utilice los ID de cadena exactamente como los devuelva la API. Los recursos de aptitudes utilizan estos formularios de ID:

| Recurso | Formulario de ID | Ejemplo |
| --- | --- | --- |
| `skill` (definido por el administrador) | Cadena numérica | `"41002"` |
| `skill` (alineado con el sector, dentro de una relación) | `external:` seguido de un número | `"external:903417"` |
| `skillLevel` | ID y nivel de aptitud, acompañados de un guion bajo | `"41002_1"` |
| `userSkill` | ID de usuario, ID de aptitud y nivel, acompañados de guiones bajos | `"10234567_41002_1"` |
| `userSkillInterest` | El ID de la aptitud, sin prefijo | `"41002"` o `"903417"` |
| `skillInterestSearchResult` | El ID de la aptitud lo devolvió la búsqueda | `"41002"` |
| `learningObject` (en una relación usuario-aptitud) | Escribir prefijo y número | `"course:5503321"`, `"learningProgram:88012"` |

Copie los ID de las respuestas en lugar de crearlos. En concreto, la ruta de acceso `{id}` para agregar o quitar un interés es el número de aptitud simple. No agregue el prefijo `external:`; la API la añade para las aptitudes alineadas con el sector.

Una respuesta típica de un solo recurso tiene este aspecto:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skills/41002"
  },
  "data": {
    "id": "41002",
    "type": "skill",
    "attributes": {
      "name": "Data Visualization",
      "description": "Present data clearly with charts and dashboards.",
      "state": "Active"
    },
    "relationships": {
      "levels": {
        "data": [
          {"id": "41002_1", "type": "skillLevel"},
          {"id": "41002_2", "type": "skillLevel"}
        ]
      }
    }
  }
}
```

Las respuestas de lista devuelven `data` como una matriz. Los atributos sin valor se dejan fuera de la respuesta en lugar de devolverse como `null`, por lo que debe tratar cada atributo como opcional.

### Órganos de solicitud

Ninguna de las ocho operaciones acepta un cuerpo de solicitud JSON.

| Operación | Formato de solicitud | Regla importante |
| --- | --- | --- |
| `POST /users/{userId}/skillInterest/{id}` | Valores de ruta y un parámetro de consulta; **ningún cuerpo** | Se requiere `filter.skillInterestTypes` |
| `DELETE /users/{userId}/skillInterest/{id}` | Valores de ruta y un parámetro de consulta; **ningún cuerpo** | Se requiere `filter.skillInterestTypes` |
| Todas las operaciones de GET | Valores de ruta y parámetros de consulta; **ningún cuerpo** | No mover parámetros de consulta a un cuerpo |

### Paginación

| Lista | Continuación | Orden predeterminado | Notas |
| --- | --- | --- | --- |
| `GET /skills` | `page[offset]` y `page[limit]` | `name` | `ids` devuelve las aptitudes solicitadas sin paginación |
| `GET /skillInterest/search` | `page[cursor]` y `page[limit]` | Establecido por el servicio de búsqueda (sin parámetro `sort`) | Devolver el cursor de `links.next` |
| `GET /users/{userId}/skillInterests` | `page[offset]` y `page[limit]` | `dateCreated` | Tipo de interés requerido |
| `GET /users/{userId}/userSkills` | `page[offset]` y `page[limit]` | `dateAchieved` | `ids` devuelve los registros solicitados sin paginación |

El esquema de paginación es el mismo para los tokens de alumno y administrador en todas las listas de este grupo.

- **Las listas de desplazamiento:** siguen a `links.next` cuando están presentes. Se devuelve un vínculo `next` cada vez que una página está llena, de modo que cuando el total es un múltiplo exacto del tamaño de página, el último vínculo `next` devuelve una página vacía. Tratar una matriz `data` vacía como el final. Cuando se envía `ids`, no se devuelve ningún vínculo `next`.
- **Lista de cursores (búsqueda):** sigue a `links.next` o devuelve su valor `page[cursor]` sin cambios. El cursor es opaco; no lo cree ni lo edite.
- Mantenga los mismos filtros, ordene, incluya rutas y tamaño de página mientras lee las páginas restantes, y comience de nuevo desde la primera página si cambia alguna de ellas.
- **Un cursor o desplazamiento no es una posición de sincronización guardada.** Iniciar una nueva secuencia para cada ejecución programada, quitar duplicados por tipo de recurso e Id. y no suponer que una lista cambiante devuelve cada registro exactamente una vez. Detener si el mismo cursor o el vínculo `next` se devuelve dos veces.

### Límites de páginas, límites de lotes y unidades de tasa

- La referencia de API establece un valor predeterminado y un máximo de 10 para `page[limit]`. Utiliza `page[limit]=10` como tamaño de página estándar.
- Las listas de desplazamiento de este grupo también aceptan hasta 100 registros por página cuando no se utiliza `include`. Cualquier solicitud con `include` está limitada a 10. Un valor mayor devuelve `PAGE_LIMIT_OVER_MAX` (&quot;Se ha excedido el límite de páginas&quot;). Para la operación de búsqueda, manténgase en 10, ya que las páginas más grandes no se han confirmado.
- `page[offset]` y `page[limit]` no deben ser negativos. No se publica ningún límite de desplazamiento fijo para estas listas, pero se mantienen limitadas las digitalizaciones.
- `ids` acepta como máximo 10 valores separados por comas en `GET /skills` y `GET /users/{userId}/userSkills`. Un valor repetido cuenta de nuevo. Los lotes más grandes devuelven &quot;El número máximo de identificadores que se pueden pasar a la vez es 10&quot;. Un tamaño de página mayor no eleva este límite.
- Cada ruta de acceso `include` puede tener como máximo siete segmentos separados por puntos.
- `restrictPageLimitIncludes` en `GET /users/{userId}/userSkills` no tiene ningún efecto. Déjalo sin ajustar.
- Los valores permitidos distinguen entre mayúsculas y minúsculas. `ADMIN_DEFINED` funciona; `admin_defined` se rechazó.

Cada sección de puntos finales muestra su tasa de alumno. **rpm** significa solicitudes por minuto. La ausencia de una tarifa de administrador publicada no significa un uso ilimitado. Respete `Retry-After` cuando se devuelva, reduzca la concurrencia y use la retroceso limitado para la limitación.

### Incluir información relacionada

Usar nombres de relación en `include`. Una aptitud tiene `levels`; un nivel de aptitud tiene `skill` y `badge`; una aptitud de usuario tiene `skill`, `skillLevel`, `learningObject`, `learnerBadge` y `user`; un interés de aptitud tiene `skill`, `user` y `userSkills`.

```text
/skills/41002?include=levels
/skills?page[limit]=10&include=levels,levels.badge
/users/10234567/userSkills?page[limit]=10&include=skill,skillLevel
/users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10&include=skill,userSkills
```

Cada línea muestra solo el cambio de URL. Cada solicitud sigue necesitando el encabezado de autorización y el contexto de alumno o administrador correcto.

### Utilizar include para recuperar información relacionada

**Nota:** Los ejemplos usan identificadores de ejemplo y respuestas abreviadas. Reemplace los ID por los valores de su cuenta. Los campos y la información relacionada que reciba dependen de los permisos del autor de la llamada y de la configuración de la cuenta.

#### Teclas JSON para leer antes de añadir un include

| Pregunta | Respuesta de un solo recurso | Respuesta de lista |
| --- | --- | --- |
| ¿Dónde está el recurso principal? | **datos** | Cada entrada en **data[]**; data[0] es solo un ejemplo, no el resultado completo |
| ¿Qué clase de recurso es este? | **data.type** | **datos[índice].tipo** |
| ¿Dónde está su identificación? | **data.id** | **data[index].id** |
| ¿Dónde están los valores de campo ordinarios? | **data.attributes** | **data[index].attributes** |
| ¿Dónde está la vinculación de una relación? | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| ¿Dónde están todos los recursos relacionados? | **incluido[]** de nivel superior | El mismo nivel superior **incluido[]**, compartido por todos los registros principales |
| ¿Dónde está la siguiente página? | No aplicable | **links.next**, si está presente |

El objeto `data` de una relación puede ser un objeto `{type, id}`, una matriz de dichos objetos o falta. Un objeto de vinculación no es el recurso relacionado completo. Para leer los campos del recurso relacionado, busque la entrada en `included` cuyo **tipo e id. coinciden** con la vinculación y, a continuación, lea su `attributes`. No confíe en la posición de las entradas en `included`.

#### Empieza con una llamada limpia y luego amplía deliberadamente

1. Llame al extremo **sin include** y confirme el rol, el `data.type` principal, los atributos que necesita y la vinculación de relación que se devuelve.
2. Compruebe la tabla de parámetros del extremo para confirmar que acepta `include` para su función.
3. Agregue **un** nombre de relación, por ejemplo `include=levels` en una aptitud. Conservar los filtros, la ordenación y el tamaño de página existentes. Utilice `?include=` cuando la dirección URL no tenga una cadena de consulta y `&include=` cuando ya tenga una.
4. Lea `relationships.<name>.data` en el recurso principal, haga coincidir cada vinculación con `included` por **(tipo, id.)** y lea el `attributes` del recurso coincidente.
5. Para ir un paso más allá, observe las propias relaciones del recurso coincidente y extienda la ruta de acceso con un punto y el **nombre de relación siguiente**, por ejemplo `levels.badge`. Utilice sólo nombres de relación, nunca tipos, identificadores o nombres de atributo.
6. Repita el proceso solo para obtener la información que necesite. Cada trazado puede tener un máximo de siete segmentos.

La respuesta se mantiene **plana**: una ruta más profunda agrega más entradas a la misma matriz `included` de nivel superior. Un nivel de aptitud no está anidado dentro de su aptitud.

#### Gramática del trazado: sólo nombres de relación

| Incluir valor | Significado |
| --- | --- |
| **niveles** | En una aptitud, devuelva sus niveles de aptitud |
| **levels,levels.badge** | Devuelve los niveles y la insignia configurada para cada nivel |
| **skill,skillLevel** | Dos relaciones del mismo nivel desde una aptitud de usuario |
| **skillLevel.badge** | En una aptitud de usuario, siga el nivel y, a continuación, la insignia configurada del nivel |
| **learnerBadge.badge** | En una aptitud de usuario, siga la insignia ganada del alumno y su definición de insignia |
| **userSkills.skillLevel** | En caso de interés de una aptitud, siga las aptitudes de usuario del alumno y, a continuación, siga cada nivel |
| **data.relations.levels** | Incorrecto: las claves de respuesta no incluyen segmentos |
| **levels.attributes.maxCredits** | Incorrecto: `maxCredits` es un atributo para leer después de resolver el nivel |
| **skillLevels** | Incorrecto: la relación en una aptitud se denomina `levels` |

Una coma significa &quot;también incluir este trazado separado&quot;. Un punto significa &quot;continuar a lo largo de esta relación&quot;.

#### Incluir soporte para las 8 operaciones de habilidades

| # | Operación | Incluir aceptado para | Primeras y más profundas expansiones | Varillaje JSON para inspeccionar |
| --- | --- | --- | --- | --- |
| 1 | GET/aptitudes | Alumno y administrador | `levels`; entonces `levels.badge` | data[].relations.levels.data[] |
| 2 | GET /skills/{id} | Alumno y administrador | `levels`; entonces `levels.badge` | data.relations.levels.data[] |
| 3 | GET /skillInterest/search | No se acepta para ninguna función | No incluir; cada resultado tiene sólo `id`, `type` y `name` | data[].attributes.name |
| 4 | GET /users/{userId}/skillInterests | Alumno (propio) y administrador | `skill`, `userSkills`; entonces `userSkills.skillLevel`, `skill.levels` | data[].relations.skill.data y userSkills.data[] |
| 5 | POST /users/{userId}/skillInterest/{id} | No aceptado | No incluir; la respuesta de éxito está vacía | Lea el resultado con la operación 4 |
| 6 | DELETE /users/{userId}/skillInterest/{id} | No aceptado | No incluir; la respuesta de éxito está vacía | Lea el resultado con la operación 4 |
| 7 | GET /users/{userId}/userSkills | Alumno (propio) y administrador | `skill`, `skillLevel`, `learningObject`, `learnerBadge`; entonces `skillLevel.badge`, `learnerBadge.badge` | data[].relations.skillLevel.data |
| 8 | GET /users/{userId}/userSkills/{id} | Alumno (propio) y administrador | Igual que la operación 7 | data.relations.skillLevel.data |

En la operación de búsqueda, se omite un valor `include` en lugar de rechazarlo. No confíes en ello.

#### Ejemplo de aptitud A: una lectura de aptitud limpia

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

La respuesta es la aptitud mostrada en [Identificadores y sobres de recursos](#identifiers-and-resource-envelopes). Lea **data.type = skill** y **data.attributes.name**. Los niveles solo se muestran como vinculación en **data.relations.levels.data[]**, por lo que aún no puede leer sus créditos.

#### Ejemplo de aptitud B: resolver los niveles

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "41002",
    "type": "skill",
    "attributes": {
      "name": "Data Visualization",
      "state": "Active"
    },
    "relationships": {
      "levels": {
        "data": [
          {"id": "41002_1", "type": "skillLevel"},
          {"id": "41002_2", "type": "skillLevel"}
        ]
      }
    }
  },
  "included": [
    {
      "id": "41002_1",
      "type": "skillLevel",
      "attributes": {
        "level": "1",
        "name": "Beginner",
        "maxCredits": 10
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "badge": {"data": {"id": "7701", "type": "badge"}}
      }
    },
    {
      "id": "41002_2",
      "type": "skillLevel",
      "attributes": {
        "level": "2",
        "name": "Proficient",
        "maxCredits": 25
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}}
      }
    }
  ]
}
```

Para cada entrada de **data.relations.levels.data[]**, busque la entrada `included` con **type = skillLevel** y el mismo **id**; a continuación, lea `attributes.name` y `attributes.maxCredits`. El nivel 2 no tiene ninguna relación `badge` porque no se ha configurado ninguna insignia para él.

#### Ejemplo de aptitud C: agregar las insignias configuradas

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels,levels.badge
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

La respuesta agrega una entrada con **type = badge** e **id = 7701** a `included`, con atributos como `name`, `imageUrl` y `state`. Siga la cadena **skill → levels → badge**, coincidente (type, id) en cada paso. Este distintivo es el distintivo configurado del nivel. No significa que ningún alumno lo haya obtenido; la insignia ganada de un alumno es la relación `learnerBadge` en una aptitud de usuario.

#### Ejemplo de aptitud de usuario: resuelva el nivel y el aprendizaje

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&include=skillLevel,skillLevel.skill,learningObject
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

1. Para cada entrada **data[]** (tipo `userSkill`), lea `attributes.pointsEarned` y `attributes.dateAchieved`.
2. Siga **relations.skillLevel.data** hasta `skillLevel` en `included` y lea `maxCredits` para comparar el progreso.
3. Desde ese nivel, siga **relations.skill.data** hasta `skill` y lea `name`.
4. **relations.learningObject.data** es una matriz de `learningObject` vínculos. Los diferentes tipos de aprendizaje comparten este tipo, por lo que el prefijo de ID (`course:` o `learningProgram:`) y el recurso incluido `attributes.loType` le indican qué tipo es cada uno.

#### Ejemplo de interés de aptitudes: dos formas de la misma relación de aptitudes

La relación `skill` de un interés apunta a un recurso `skill` en ambos tipos de interés, pero el recurso tiene un aspecto diferente:

| Tipo de interés | `relationships.skill.data.id` | Lo que `include=skill` devuelve |
| --- | --- | --- |
| `ADMIN_DEFINED` | `"41002"` | La aptitud de la cuenta, con `name`, `description`, `state` y `levels` |
| `INDUSTRY_ALIGNED` | `"external:903417"` | Una aptitud solo con `name`; no tiene niveles y no es una aptitud de cuenta |

Hacer coincidir la vinculación por (tipo, id) y comprobar qué atributos están presentes en lugar de asumir la forma definida por el administrador. `userSkills` se devuelve solo para intereses definidos por el administrador.

#### Los datos que faltan y los no compatibles incluyen

- Una respuesta limpia sin una clave `included` es normal.
- Un nombre de relación desconocido devuelve `MODEL_PATH_DOESNT_EXIST` (&quot;La ruta del modelo no existe&quot;). Una ruta con más de siete segmentos devuelve `TOO_LONG_MODEL_PATH` (&quot;Ruta de modelo demasiado larga&quot;).
- Cualquier solicitud con `include` está limitada a 10 registros por página.
- Si no se puede cargar un recurso relacionado, la respuesta puede continuar correctamente. Puede omitir esa vinculación o mantenerla sin una entrada `included` y agregar una entrada `meta.errors` (`FEW_RESOURCE_LOAD_FAILED`, &quot;Error al cargar algunos recursos&quot;). Compara todas las vinculaciones con `included` antes de confiar en él.
- Una ruta de inclusión válida no concede permisos adicionales. Por ejemplo, `include=user` sigue la función y las reglas de privacidad del llamador.

## Campo de recurso y referencia de relación

Los modelos de recursos son los mismos para los tokens de alumno y administrador. Un campo enumerado en el modelo puede seguir ausente de una respuesta concreta, por lo que debe tratar cada atributo como opcional. Ninguno de estos campos se puede cambiar a través de las API de aptitudes.

### Aptitud (`skill`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `name` | cadena | Ambos | Nombre de la aptitud |
| `description` | cadena | Ambos | Descripción de la aptitud; ausente cuando la aptitud no tiene descripción |
| `state` | cadena | Ambos | Estado actual de la aptitud, incluidas las definiciones Activas, Retiradas o Eliminadas para las definiciones conservadas. Compruebe el estado devuelto antes de ofrecer una aptitud para la selección |

| Relación | Destino / descripción |
| --- | --- |
| `levels` | skillLevel[]: los niveles definidos para la aptitud |

### Nivel de aptitud (`skillLevel`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `level` | cadena | Ambos | El número de nivel como una cadena, por ejemplo `"1"` |
| `name` | cadena | Ambos | Nombre del nivel de aptitud |
| `maxCredits` | Días | Ambos | Créditos necesarios para alcanzar el nivel. Puede ser un valor decimal |
| `type` | cadena | Ambos | Se muestra en la referencia de API, pero no se devuelve actualmente |

| Relación | Destino / descripción |
| --- | --- |
| `skill` | aptitud: la aptitud a la que pertenece este nivel |
| `badge` | insignia: la insignia configurada para este nivel, cuando hay una |

### Aptitud de usuario (`userSkill`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `pointsEarned` | Días | Ambos | Créditos de aptitudes que el usuario ha obtenido para este nivel. No puntos de interacción |
| `dateCreated` | cadena | Ambos | Cuando se creó el registro de aptitudes del usuario, en formato ISO 8601. La referencia de API la describe como una &quot;fecha de creación de interés de aptitud&quot;, pero pertenece a la aptitud del usuario |
| `dateAchieved` | cadena | Ambos | Cuando el usuario alcanzó el nivel, en formato ISO 8601. Ausente cuando no se ha alcanzado el nivel |

| Relación | Destino / descripción |
| --- | --- |
| `skill` | aptitud: la aptitud |
| `skillLevel` | skillLevel: el nivel que rastrea este registro |
| `user` | usuario: el usuario al que pertenece el registro |
| `learningObject` | learningObject[]: cursos y programas de aprendizaje asignados a este nivel de aptitud en el que se inscribe el usuario |
| `learnerBadge` | userBadge: la insignia que el usuario obtuvo para este nivel, cuando hay una |

### Interés de aptitudes (`userSkillInterest`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `dateCreated` | cadena | Ambos | Cuando se añadió el interés, en formato ISO 8601 |
| `externalSkillName` | cadena | Ambos | Nombre de la aptitud alineada con el sector. Se devuelve solo para intereses de `INDUSTRY_ALIGNED` y no siempre para tokens de administrador; usar `include=skill` como reserva |
| `source` | cadena | Ambos | Cómo se añadió el interés. Mostrarlo como devuelto; los valores permitidos no se publican |

| Relación | Destino / descripción |
| --- | --- |
| `skill` | aptitud: el prefijo de aptitud de interés (`external:` para aptitudes alineadas con el sector) |
| `user` | usuario: el alumno que tiene interés |
| `userSkills` | userSkill[]: las aptitudes de usuario del alumno para esta aptitud. Solo intereses definidos por el administrador; puede estar vacía |

### Resultado de búsqueda de interés de aptitudes (`skillInterestSearchResult`)

| Atributo | Tipo | Disponible para | Descripción |
| --- | --- | --- | --- |
| `name` | cadena | Ambos | Nombre de la aptitud coincidente |

Este recurso no tiene ninguna relación. Utilice su `id` como valor de ruta de acceso `{id}` cuando agregue el interés.

### Notas de interpretación

- **Una definición de aptitud no es un registro de alumno.** `GET /skills` enumera las aptitudes en la cuenta de cada persona que llama, incluidos los alumnos. No muestra las aptitudes que tiene un alumno. Use `userSkills` para eso.
- **Progreso frente a logro.** Compare `userSkill.pointsEarned` con el nivel `maxCredits` para mostrar el progreso. Un `dateAchieved` actual significa que se alcanzó el nivel.
- **Un interés no es un logro.** Un interés definido por el administrador puede tener una relación `userSkills` vacía y un interés alineado con el sector nunca tiene una.
- **Una insignia configurada no es una insignia ganada.** `skillLevel.badge` es la definición de insignia del nivel. `userSkill.learnerBadge` es el premio ganado por el alumno.
- **Las definiciones retiradas y eliminadas pueden permanecer visibles.** `GET /skills` no excluye estos estados de forma predeterminada. Usar `filter.activeSkillsOnly=true` para la selección; una definición legible no es necesariamente elegible para un nuevo interés.

## Extremo 1

**GET /skills**

Enumere las definiciones de aptitudes en la cuenta, con sus niveles a petición. Utilícelo para crear catálogos de aptitudes, filtros y selectores de intereses.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 50 rpm |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | consulta/cadena | Opcional | Ambos | Recursos relacionados para devolver, como `levels` y `levels.badge` |
| `page[offset]` | consulta / entero | Opcional; `0` | Ambos | Índice inicial de los registros que se van a devolver |
| `page[limit]` | consulta / entero | Opcional; `10` | Ambos | Registros por página. La referencia de API establece un máximo de 10; se aceptan hasta 100 sin `include` |
| `sort` | consulta/cadena | Opcional; `name` | Ambos | Permitido: `name`, `-name` |
| `ids` | consulta/matriz | Opcional | Ambos | Hasta 10 ID de aptitud. La paginación no se aplica cuando se envía `ids` |
| `filter.excludeSkillInterest` | query / boolean | Opcional | Ambos | `true` deja de lado las habilidades que el **llamador** ha marcado como intereses |
| `filter.activeSkillsOnly` | query / boolean | Opcional; `false` | Ambos | `true` devuelve solo las aptitudes activas, excluyendo las aptitudes retiradas y eliminadas |

### Comportamiento y dependencias

- Ambos roles reciben las mismas definiciones de aptitud de cuenta. Un token de alumno no se limita a sus propias aptitudes.
- **Las aptitudes retiradas y eliminadas se pueden incluir de forma predeterminada.** Enviar `filter.activeSkillsOnly=true` cuando ofrezca aptitudes para la selección. El filtro también se aplica al enviar `ids`. Utilice el `state` devuelto, no el nombre, para determinar si una aptitud está activa.
- **Solo se devuelven las aptitudes con al menos un nivel.**
- **No se devuelven las aptitudes alineadas con el sector.** Use `GET /skillInterest/search` con `INDUSTRY_ALIGNED` para encontrarlos.
- **`filter.excludeSkillInterest=true`usa los propios intereses del llamador.** Con un token de alumno, proporciona &quot;habilidades que aún no he elegido&quot;, lo que resulta útil para un selector de interés. Con un token de administrador se utilizan los intereses del administrador, por lo que para crear un selector para otro alumno, lea los intereses de ese alumno y filtre la lista en su aplicación. Este filtro no se aplica al enviar `ids`.
- **`ids`:** ID desconocidos, ID no numéricos, ID de otra cuenta y aptitudes sin niveles se dejan fuera del resultado sin error. La respuesta puede ser una matriz vacía. Los resultados se ordenan por nombre.
- La referencia de API menciona la ordenación por puntuación de recomendación para algunos objetos de aprendizaje. Esto no se aplica a las aptitudes; solo están disponibles `name` y `-name`.

**Correcto:** HTTP 200 con una matriz `skill`, `links.self` y `links.next` cuando la página está llena. **Errores típicos:** un tamaño de página superior al límite, más de 10 identificadores, un valor de ordenación no admitido, una ruta de acceso de inclusión no válida o un token sin el ámbito requerido.

### Resolver un error de solicitud

1. Compruebe el estado y el mensaje de la respuesta y siga los pasos correspondientes en [Solucionar errores](#troubleshoot-errors).
2. Si falta una aptitud esperada, pídale al **administrador** que compruebe la aptitud en la página **Aptitudes**: Confirme que existe en esta cuenta, que tiene al menos un nivel y si está en la pestaña **Retirado**.
3. No se necesita ningún cambio de autor para enumerar las definiciones de aptitudes.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=0&page[limit]=10&sort=name&filter.activeSkillsOnly=true&include=levels
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills?ids=41002,41017&filter.activeSkillsOnly=false
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Ejemplo de respuesta (abreviada)**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=0&page[limit]=2&sort=name",
    "next": "https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=2&page[limit]=2&sort=name"
  },
  "data": [
    {
      "id": "41002",
      "type": "skill",
      "attributes": {"name": "Data Visualization", "state": "Active"},
      "relationships": {"levels": {"data": [{"id": "41002_1", "type": "skillLevel"}]}}
    },
    {
      "id": "41017",
      "type": "skill",
      "attributes": {"name": "Negotiation", "state": "Retired"},
      "relationships": {"levels": {"data": [{"id": "41017_1", "type": "skillLevel"}]}}
    }
  ]
}
```

## Extremo 2

**GET /skills/{id}**

Leer una definición de aptitud. Agregue `include=levels` para leer los nombres de nivel, créditos e insignias configuradas.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 20 rpm |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `id` | ruta/cadena | Obligatorio | Ambos | El id. de aptitud, por ejemplo `41002` |
| `include` | consulta/cadena | Opcional | Ambos | Recursos relacionados para devolver, como `levels` y `levels.badge` |

### Comportamiento y dependencias

- Esta operación no tiene ningún filtro de sólo activo y puede devolver definiciones retiradas o eliminadas retenidas. Compruebe `state` antes de ofrecer una aptitud devuelta para la selección.
- Un identificador desconocido, un identificador de otra cuenta, un identificador no numérico o una aptitud sin niveles devuelve HTTP 400 con `code` `OBJECT_DOESNT_EXIST` (&quot;El objeto no existe&quot;). No devuelve 404 ni un `data` vacío.
- Utilice el identificador numérico desnudo. Las aptitudes alineadas con el sector (`external:` ID) no son aptitudes de cuenta y no se pueden leer con esta operación.

**Correcto:** HTTP 200 con un recurso `skill` y `included` cuando se solicita.

### Resolver un error de solicitud

1. Para `OBJECT_DOESNT_EXIST`, copie el Id. de una respuesta de `GET /skills` para la misma cuenta regional e inténtelo de nuevo.
2. Pida al **administrador** que confirme en la página **Aptitudes** que la aptitud existe, tiene al menos un nivel y no se ha eliminado.
3. Para otros errores, siga [Solucionar errores](#troubleshoot-errors).

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels,levels.badge
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Consulte [Ejemplo de aptitud B](#skill-example-b-resolve-the-levels) para obtener una respuesta de ejemplo.

## Extremo 3

**GET /skillInterest/search**

Busque aptitudes activas por nombre, de modo que un alumno pueda elegir aptitudes para añadir como intereses.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 15 rpm |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `filter.skillInterestTypes` | consulta/cadena | Obligatorio | Ambos | Permitido: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |
| `nameStartsWith` | consulta/cadena | Opcional | Ambos | Texto que buscar en los nombres de aptitudes |
| `page[cursor]` | consulta/cadena | Opcional | Ambos | Cursor de `links.next` de la página anterior |
| `page[limit]` | consulta / entero | Opcional; `10` | Ambos | Registros por página. Utilizar 10 o menos |

### Comportamiento y dependencias

- Solo se devuelven **aptitudes activas** para ambos tipos de interés. Las aptitudes retiradas no aparecen.
- `ADMIN_DEFINED` busca las aptitudes de la cuenta. `INDUSTRY_ALIGNED` busca en la lista de aptitudes del sector y requiere que las aptitudes alineadas con el sector estén habilitadas para la cuenta; de lo contrario, la solicitud devuelve HTTP 400 con el texto &quot;Las aptitudes alineadas con el sector no están habilitadas para esta cuenta. Póngase en contacto con su administrador&quot;. (escrito como devuelto).
- La referencia de API describe la coincidencia como nombres que contienen el texto, mientras que el parámetro se denomina `nameStartsWith`. La coincidencia la realiza el servicio de búsqueda, por lo que debe realizar pruebas con sus propios nombres de aptitudes y enviar siempre al menos algunos caracteres en lugar de basarse en los resultados de una búsqueda vacía.
- Los resultados sólo tienen `id`, `type` (`skillInterestSearchResult`) y `name`. No hay ningún parámetro `include`.
- Continuar con `links.next`. Se devuelve un vínculo `next` solo cuando el servicio de búsqueda informa de otra página. El cursor es opaco.
- Para `ADMIN_DEFINED` resultados, `id` es el identificador de aptitud de la cuenta. Para obtener `INDUSTRY_ALIGNED` resultados, pase el `id` devuelto a la operación de adición exactamente como se devolvió y confirme el formato en la cuenta de prueba antes de generar en ella.

**Correcto:** HTTP 200 con una matriz `skillInterestSearchResult`, que puede estar vacía. **Errores típicos:** tipo de interés que falta o está mal escrito, aptitudes alineadas con el sector no habilitadas o un token sin el ámbito requerido.

### Resolver un error de solicitud

1. Para &quot;Falta parámetro&quot; o `FIELD_TYPE_INCORRECT`, envíe `filter.skillInterestTypes=ADMIN_DEFINED` o `INDUSTRY_ALIGNED` en mayúsculas.
2. Para el mensaje alineado con el sector, pídale al **administrador** que confirme que las aptitudes alineadas con el sector están habilitadas para la cuenta. Use `ADMIN_DEFINED` hasta que estén disponibles.
3. Si no se encuentra una aptitud esperada definida por el administrador, pídale al **administrador** que compruebe que está activa en la página **Aptitudes**.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/skillInterest/search?filter.skillInterestTypes=ADMIN_DEFINED&nameStartsWith=Data&page[limit]=10
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Ejemplo de respuesta**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skillInterest/search?filter.skillInterestTypes=ADMIN_DEFINED&nameStartsWith=Data&page[limit]=10"
  },
  "data": [
    {"id": "41002", "type": "skillInterestSearchResult", "attributes": {"name": "Data Visualization"}},
    {"id": "41055", "type": "skillInterestSearchResult", "attributes": {"name": "Data Governance"}}
  ]
}
```

## Extremo 4

**GET /users/{userId}/skillInterests**

Enumere las aptitudes que un usuario ha elegido como intereses para un tipo de interés cada vez.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 15 rpm |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | ruta/cadena | Obligatorio | Ambos | El usuario cuyos intereses desea. Los alumnos deben utilizar su propio ID |
| `filter.skillInterestTypes` | consulta/cadena | Obligatorio | Ambos | Permitido: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |
| `include` | consulta/cadena | Opcional | Ambos | Recursos relacionados, como `skill`, `userSkills` y `userSkills.skillLevel` |
| `page[offset]` | consulta / entero | Opcional; `0` | Ambos | Índice inicial de los registros que se van a devolver |
| `page[limit]` | consulta / entero | Opcional; `10` | Ambos | Registros por página. La referencia de API establece un máximo de 10; se aceptan hasta 100 sin `include` |
| `sort` | consulta/cadena | Opcional; `dateCreated` | Ambos | Permitido: `dateCreated` (más antiguo primero), `-dateCreated` (más reciente primero) |

### Comportamiento y dependencias

- **Un tipo por solicitud.** Los intereses definidos por el administrador y alineados con el sector nunca se mezclan. Para mostrar ambos, envíe dos solicitudes.
- El tipo `INDUSTRY_ALIGNED` requiere que se habiliten aptitudes alineadas con el sector para la cuenta. Esta comprobación se produce antes de cualquier otra comprobación, por lo que la solicitud falla incluso para un alumno que lee sus propios intereses.
- **Los tokens de alumno son de solo lectura.** Otro ID de usuario devuelve `USER_MISMATCH` (&quot;No coincide el usuario&quot;).
- **tokens de administrador:** un ID de usuario desconocido o inactivo no se notifica como error; la respuesta es una matriz vacía. Confirme el usuario con las API de usuario cuando no se espere un resultado vacío.
- El registro `id` es el id. de aptitud. `relationships.skill.data.id` es el identificador de aptitud de cuenta para intereses definidos por el administrador y `external:<number>` para intereses alineados con el sector.
- Se siguen devolviendo los intereses en las aptitudes retiradas. Compruebe el `state` de la aptitud con `include=skill` si necesita ocultarlo.
- `userSkills` vincula las aptitudes de usuario del alumno para la misma aptitud. Solo se devuelve para intereses definidos por el administrador y puede estar vacío cuando el alumno aún no ha realizado ningún progreso.
- `externalSkillName` se devuelve para intereses alineados con el sector en las respuestas del alumno, pero puede faltar en las respuestas del administrador. Use `include=skill` y lea la aptitud incluida `name` como reserva.
- La referencia de API menciona la ordenación por puntuación de recomendación para algunos objetos de aprendizaje. Esto no se aplica aquí.

**Correcto:** HTTP 200 con una matriz `userSkillInterest`, que puede estar vacía. **Errores típicos:** falta el tipo de interés, las aptitudes alineadas con el sector no están habilitadas, otro identificador de usuario con un token de alumno, tamaño de página o errores de inclusión.

### Resolver un error de solicitud

1. Para &quot;Falta parámetro&quot; o `FIELD_TYPE_INCORRECT`, agregue `filter.skillInterestTypes=ADMIN_DEFINED` o `INDUSTRY_ALIGNED`.
2. Para `USER_MISMATCH`, llama a `GET /user` con el mismo token de alumno y usa ese ID.
3. Para el mensaje alineado con el sector, pídale al **administrador** que confirme que las aptitudes alineadas con el sector están habilitadas para la cuenta.
4. Para obtener un resultado de administrador vacío de forma inesperada, pídale al **administrador** que confirme al usuario en **Usuarios** y que el alumno haya añadido intereses de este tipo.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[offset]=0&page[limit]=10&sort=-dateCreated&include=skill,userSkills
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterests?filter.skillInterestTypes=INDUSTRY_ALIGNED&page[limit]=10&include=skill
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Ejemplo de respuesta (definida por el administrador, abreviada)**

```json
{
  "data": [
    {
      "id": "41002",
      "type": "userSkillInterest",
      "attributes": {
        "dateCreated": "2026-03-04T09:15:00.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "userSkills": {"data": [{"id": "10234567_41002_1", "type": "userSkill"}]}
      }
    }
  ],
  "included": [
    {
      "id": "41002",
      "type": "skill",
      "attributes": {"name": "Data Visualization", "state": "Active"}
    },
    {
      "id": "10234567_41002_1",
      "type": "userSkill",
      "attributes": {"pointsEarned": 4, "dateCreated": "2026-02-11T08:00:00.000Z"}
    }
  ]
}
```

**Respuesta de muestra (alineada con el sector, acortada)**

```json
{
  "data": [
    {
      "id": "903417",
      "type": "userSkillInterest",
      "attributes": {
        "dateCreated": "2026-05-20T14:02:11.000Z",
        "externalSkillName": "Cloud Security"
      },
      "relationships": {
        "skill": {"data": {"id": "external:903417", "type": "skill"}},
        "user": {"data": {"id": "10234567", "type": "user"}}
      }
    }
  ]
}
```

## Extremo 5

**POST /users/{userId}/skillInterest/{id}**

Añadir una aptitud a los intereses de un usuario. Los alumnos pueden agregar intereses para sí mismos; los administradores pueden agregarlos para un usuario en la cuenta.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:write | 15 rpm |
| Administrador | administrador:write | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | ruta/cadena | Obligatorio | Ambos | El usuario para el que desea agregar el interés. Los alumnos deben utilizar su propio ID |
| `id` | ruta/cadena | Obligatorio | Ambos | El id. de aptitud numérica simple, sin un prefijo `external:` |
| `filter.skillInterestTypes` | consulta/cadena | Obligatorio | Ambos | Permitido: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED`. Debe coincidir con el tipo de aptitud de `id` |

**Cuerpo de la solicitud: ninguno.** Este POST utiliza valores de ruta de acceso y un parámetro de consulta. No envíe un cuerpo JSON.

### Orden de validación

Las comprobaciones siguientes se ejecutan en este orden. El primero que falla determina el error.

1. **Parámetro de consulta necesario:** un elemento `filter.skillInterestTypes` que falta devuelve &quot;Falta parámetro&quot;.
2. **Permisos y valores permitidos:** un token sin el ámbito requerido devuelve `UNAUTHORIZED_ACCESS` (HTTP 401). Un tipo de interés que no es uno de los valores permitidos devuelve `FIELD_TYPE_INCORRECT`.
3. **Habilidades alineadas con el sector habilitadas:** solo para `INDUSTRY_ALIGNED`. Error: &quot;Las aptitudes alineadas con el sector no están habilitadas para esta cuenta. Póngase en contacto con su administrador&quot;.
4. **La comprobación automática del alumno:** un token de alumno con el identificador de otro usuario devuelve `USER_MISMATCH`.
5. **Ya se agregó:** &quot;Este interés de aptitud ya se agregó para el usuario&quot;.
6. **La aptitud existe:** &quot;Id. de aptitud no válido&quot; cuando el Id. no es una aptitud de la cuenta (definida por el administrador) o de la lista de aptitudes del sector (alineada con el sector).
7. **Procesamiento:** si no se puede guardar el interés, la respuesta es &quot;No se permite al usuario agregar intereses de aptitudes&quot;, &quot;Error interno al registrar los intereses de aptitudes para el usuario especificado&quot;, &quot;Este interés de aptitudes no se agrega para el usuario&quot; o HTTP 401 con &quot;El usuario no está autorizado para registrar los intereses de aptitudes&quot; (se escribe como devuelto).

Todos estos errores devuelven HTTP 400, excepto los errores de permisos que devuelven HTTP 401.

### Comportamiento y dependencias

- **Las aptitudes definidas por el administrador retiradas y eliminadas no se pueden agregar como nuevos intereses.** La solicitud se rechaza con HTTP 400. Elija ID activos de `GET /skillInterest/search` o `GET /skills?filter.activeSkillsOnly=true`.
- Utilice el mismo tipo de interés que utilizó para encontrar la aptitud. Un ID de aptitud definido por el administrador enviado con `INDUSTRY_ALIGNED` se compara en su lugar con la lista de aptitudes del sector y puede fallar o referirse a una aptitud diferente.
- La API no confirma por separado que el usuario de destino de un administrador exista y esté activo. Confirme el usuario con las API de usuario antes de añadir intereses para ellos.
- No hay una clave de prevención de duplicados y la solicitud no es idempotente: si se vuelve a enviar después de que success devuelva &quot;ya añadido&quot;.

**Correcto:** HTTP 200 con un **cuerpo vacío**. La respuesta no contiene el nuevo interés.

### Añadir un interés para un alumno de prueba

**Antes de realizar la prueba:**

- **Función y permiso:** selecciona **Alumno** con un token de alumno:write para el propio ID del alumno, o **Administrador** con un token de administrador:write.
- **ID que se van a reemplazar:** reemplaza `10234567` por el ID de usuario del alumno de prueba (de `GET /user` para un token de alumno) y `41002` por un ID de aptitud activo de `GET /skillInterest/search`.
- **Requisitos previos:** la aptitud está activa en la cuenta, el alumno aún no tiene este interés y, para `INDUSTRY_ALIGNED`, el administrador ha confirmado que las aptitudes alineadas con el sector están habilitadas.

Los ID de ejemplo son marcadores de posición y no funcionarán en su cuenta tal y como está escrita.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterest/41002?filter.skillInterestTypes=ADMIN_DEFINED
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

No hay cuerpo de solicitud.

**Confirme el resultado:** llame a `GET /users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&sort=-dateCreated&page[limit]=10` y busque una entrada cuyo `id` sea `41002`. Para un interés alineado con el sector, use `filter.skillInterestTypes=INDUSTRY_ALIGNED` y busque `relationships.skill.data.id` `external:<id>`.

### Resolver un error de solicitud

1. Para &quot;ya añadido&quot;, lea los intereses del alumno; el interés ya está presente y no es necesario ningún cambio.
2. Para &quot;Id. de aptitud no válido&quot;, copie el Id. de `GET /skillInterest/search` usando el mismo tipo de interés. Pida al **administrador** que confirme que la aptitud definida por el administrador existe en esta cuenta.
3. Para `USER_MISMATCH`, use el propio id. del alumno de `GET /user`.
4. Para el mensaje alineado con el sector, pídale al **administrador** que confirme que las aptitudes alineadas con el sector están habilitadas para la cuenta.
5. Para HTTP 400 con el título &quot;PROHIBIDO&quot; y `source.info` &quot;No se permite al usuario agregar intereses de aptitudes&quot;, pregunte al **administrador** si desea comprobar si Explorar aptitudes está habilitado para la selección de intereses de alumnos. Para el mensaje de procesamiento HTTP 401, solicite al **Administrador de integración** que compruebe los permisos de la aplicación.
6. Para HTTP 400 con el título &quot;Se ha producido un error interno&quot; y `source.info` &quot;Este interés en la aptitud no se agrega para el usuario&quot;, compruebe que la aptitud definida por el administrador seleccionada esté activa; no vuelva a intentar una aptitud no modificada, retirada o eliminada. Para otros errores de procesamiento, lea los intereses del alumno antes de decidir si desea volver a intentarlo.

## Extremo 6

**DELETE /users/{userId}/skillInterest/{id}**

Eliminar una aptitud de los intereses de un usuario.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:write | 15 rpm |
| Administrador | administrador:write | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | ruta/cadena | Obligatorio | Ambos | El usuario del que se va a quitar el interés. Los alumnos deben utilizar su propio ID |
| `id` | ruta/cadena | Obligatorio | Ambos | El id. de aptitud numérica simple, sin un prefijo `external:` |
| `filter.skillInterestTypes` | consulta/cadena | Obligatorio | Ambos | Permitido: `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |

**Cuerpo de la solicitud: ninguno.**

### Orden de validación

1. Falta `filter.skillInterestTypes`: &quot;Falta parámetro&quot;.
2. Permisos y valores permitidos: `UNAUTHORIZED_ACCESS` (HTTP 401) o `FIELD_TYPE_INCORRECT`.
3. Aptitudes alineadas con el sector habilitadas (`INDUSTRY_ALIGNED` solo).
4. Comprobación automática del alumno: `USER_MISMATCH`.
5. Interés presente: &quot;Este interés de aptitud no se añade para el usuario&quot; cuando el usuario no lo tiene.
6. La aptitud existe: &quot;Id. de aptitud no válido&quot;.

### Comportamiento y dependencias

- Eliminar un interés no cambia las aptitudes de usuario, los créditos, las insignias ni las inscripciones del alumno.
- **HTTP 200 con un cuerpo vacío se devuelve una vez que se superan las comprobaciones, incluso si la eliminación no se pudo completar posteriormente.** Confirme siempre el resultado con una lectura.
- Al volver a enviar la solicitud después de una eliminación correcta, se devuelve &quot;Este interés de aptitud no se añade para el usuario&quot;.

### Eliminar un interés de un alumno de prueba

**Antes de realizar la prueba:** usa las mismas reglas de rol, permisos e id. que en la operación de adición. Reemplace `10234567` por el identificador del alumno de prueba y `41002` por un identificador de interés de `GET /users/{userId}/skillInterests`.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterest/41002?filter.skillInterestTypes=ADMIN_DEFINED
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

No hay cuerpo de solicitud.

**Confirmar el resultado:** lee los intereses del alumno con el mismo tipo de interés y comprueba que `41002` ya no aparece en la lista. Si sigue apareciendo en la lista, espere un momento y vuelva a leerlo antes de repetir el DELETE.

### Resolver un error de solicitud

1. En la sección &quot;Este interés de aptitud no se añade para el usuario&quot;, lea los intereses del alumno. El interés no está presente, por lo que no se necesita ningún cambio; compruebe también que ha utilizado el tipo de interés adecuado.
2. En &quot;ID de aptitud no válido&quot;, copie el ID de la lista de intereses del alumno.
3. Para `USER_MISMATCH` o el mensaje alineado con el sector, siga los mismos pasos que para la operación de adición.

## Extremo 7

**GET /users/{userId}/userSkills**

Enumere los registros de aptitudes de un usuario, uno por nivel de aptitud, con los créditos obtenidos y las fechas de logro.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 20 rpm |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | ruta/cadena | Obligatorio | Ambos | El usuario cuyas aptitudes desea. Los alumnos deben utilizar su propio ID |
| `include` | consulta/cadena | Opcional | Ambos | Recursos relacionados, como `skill`, `skillLevel`, `learningObject` y `learnerBadge` |
| `page[offset]` | consulta / entero | Opcional; `0` | Ambos | Índice inicial de los registros que se van a devolver |
| `page[limit]` | consulta / entero | Opcional; `10` | Ambos | Registros por página. La referencia de API establece un máximo de 10; se aceptan hasta 100 sin `include` |
| `sort` | consulta/cadena | Opcional; `dateAchieved` | Ambos | Permitido: `dateAchieved` (más antiguo primero), `-dateAchieved` (más reciente primero) |
| `ids` | consulta/matriz | Opcional | Ambos | Hasta 10 ID de aptitudes de usuario que pertenecen al usuario de ruta. La paginación no se aplica cuando se envía `ids` |
| `restrictPageLimitIncludes` | query / boolean | Opcional; `false` | Ambos | No tiene efecto. Déjalo sin ajustar |

### Comportamiento y dependencias

- **Los tokens de alumno son de solo lectura.** Otro ID de usuario devuelve `USER_MISMATCH` (&quot;No coincide el usuario&quot;).
- **Todos los identificadores de `ids` deben comenzar con el identificador de usuario de ruta de acceso** para ambas funciones. De lo contrario, la solicitud devuelve `INCORRECT_FIELD_VALUE` con &quot;Algunos de los identificadores no pertenecen al usuario&quot;. Los ID que tienen el usuario correcto pero no existen se omiten sin errores.
- **Un registro por nivel de aptitud.** Un usuario puede tener un registro de un nivel sin ningún crédito o fecha de logro todavía. Los registros sin `dateAchieved` se muestran después de los registros fechados.
- **tokens de administrador:** una solicitud de lista de administrador para un usuario que no está en la cuenta puede devolver `OBJECT_DOESNT_EXIST`. Las solicitudes con `ids` no comprueban el usuario.
- La referencia de API menciona la ordenación por puntuación de recomendación para algunos objetos de aprendizaje. Esto no se aplica aquí.

**Correcto:** HTTP 200 con una matriz `userSkill`, que puede estar vacía para un usuario sin aptitudes. **Errores típicos:** otro ID de usuario con un token de alumno, ID que pertenecen a un usuario diferente, más de 10 ID, tamaño de página o errores de inclusión.

### Resolver un error de solicitud

1. Para `USER_MISMATCH`, llama a `GET /user` con el token de alumno y usa ese ID.
2. En &quot;Algunos de los identificadores no pertenecen al usuario&quot;, copie los identificadores de la respuesta de lista de este usuario.
3. Si faltan habilidades previstas, pregunta al **administrador** si la aptitud está asignada al alumno o al aprendizaje en el que está inscrito el alumno, y pregunta al **autor** si desea comprobar **Configuración > Aptitudes del curso** en el curso.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&sort=-dateAchieved&include=skill,skillLevel
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?ids=10234567_41002_1,10234567_41002_2
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Ejemplo de respuesta (abreviada)**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&sort=-dateAchieved&include=skill,skillLevel"
  },
  "data": [
    {
      "id": "10234567_41002_1",
      "type": "userSkill",
      "attributes": {
        "pointsEarned": 10,
        "dateCreated": "2026-02-11T08:00:00.000Z",
        "dateAchieved": "2026-04-02T16:45:10.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "skillLevel": {"data": {"id": "41002_1", "type": "skillLevel"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "learningObject": {"data": [{"id": "course:5503321", "type": "learningObject"}]}
      }
    },
    {
      "id": "10234567_41002_2",
      "type": "userSkill",
      "attributes": {
        "pointsEarned": 6.5,
        "dateCreated": "2026-04-02T16:45:10.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "skillLevel": {"data": {"id": "41002_2", "type": "skillLevel"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "learningObject": {"data": [{"id": "learningProgram:88012", "type": "learningObject"}]}
      }
    }
  ],
  "included": [
    {"id": "41002", "type": "skill", "attributes": {"name": "Data Visualization", "state": "Active"}},
    {"id": "41002_1", "type": "skillLevel", "attributes": {"level": "1", "name": "Beginner", "maxCredits": 10}},
    {"id": "41002_2", "type": "skillLevel", "attributes": {"level": "2", "name": "Proficient", "maxCredits": 25}}
  ]
}
```

El primer registro tiene un `dateAchieved`, por lo que se alcanza el nivel 1. El segundo ha obtenido 6,5 de los 25 créditos necesarios para el nivel 2 y no tiene `dateAchieved`, por lo que está en curso.

## Extremo 8

**GET /users/{userId}/userSkills/{id}**

Leer un registro de aptitudes de usuario.

| Contexto | Permisos | Tarifa anunciada |
| --- | --- | --- |
| Administración | alumno:read | 15 rpm |
| Administrador | administrador:read | No publicado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | ruta/cadena | Obligatorio | Ambos | El usuario al que pertenece el registro. Los alumnos deben utilizar su propio ID |
| `id` | ruta/cadena | Obligatorio | Ambos | El id. de aptitud de usuario, por ejemplo `10234567_41002_1` |
| `include` | consulta/cadena | Opcional | Ambos | Recursos relacionados, como `skill`, `skillLevel`, `learningObject` y `learnerBadge` |

### Comportamiento y dependencias

- La primera parte de `id` debe ser la ruta `userId`. De lo contrario, la solicitud devuelve `USER_MISMATCH`, también para los tokens de administrador.
- Los tokens de alumno solo pueden leer sus propios registros. El Id. de otro usuario devuelve `USER_MISMATCH`.
- Un identificador bien formado que no existe para este usuario devuelve HTTP 400 con `code` `OBJECT_DOESNT_EXIST`.
- Copie el ID de una respuesta de lista. No lo cree a partir de los ID de nivel y aptitud a menos que haya confirmado que el registro existe.

**Correcto:** HTTP 200 con un recurso `userSkill` y `included` cuando se solicita.

### Resolver un error de solicitud

1. Para `USER_MISMATCH`, compruebe que el identificador comienza con el mismo identificador de usuario que la ruta de acceso y, para un token de alumno, que es el identificador del autor de la llamada de `GET /user`.
2. Para `OBJECT_DOESNT_EXIST`, enumere las aptitudes del usuario y copie un identificador existente.
3. Si el alumno debe tener este nivel, pídele al **administrador** que compruebe la asignación de habilidades del alumno y al **autor** que compruebe los créditos asignados al aprendizaje relacionado.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills/10234567_41002_1?include=skillLevel,skillLevel.badge,learnerBadge
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Cuando el alumno ha obtenido la insignia del nivel, `data.relationships.learnerBadge.data` vincula un `userBadge`. Léalo a través de `included` y mantenga su Id. exactamente como se devolvió. `skillLevel.badge` devuelve la definición de insignia configurada, que existe tanto si el alumno la ha obtenido como si no.

## Solucionar errores

Compruebe el estado de la respuesta y los detalles del error. Los errores devuelven un objeto JSON con `status`, `title` y normalmente `source.info`. Solo `OBJECT_DOESNT_EXIST` también establece `code`. Las respuestas que provienen de una pasarela frente a la API pueden tener un cuerpo diferente o no tener ningún JSON en absoluto.

La API devuelve HTTP 400 para cada error, excepto para los problemas de permisos e inicio de sesión, que devuelven HTTP 401. Los estados como 403, 404, 405, 406, 415, 429 y 5xx provienen de la puerta de enlace.

**Importante:** Una respuesta 400 describe un problema con la solicitud o los datos. Si se vuelve a enviar sin modificar, se obtiene el mismo resultado. Corrija primero la solicitud y, en el caso de un POST o DELETE, lea los intereses del alumno antes de volver a intentarlo.

### Problema de token de acceso o permisos (`UNAUTHORIZED_ACCESS`, HTTP 401)

1. Compruebe que la solicitud envía `Authorization: Bearer <access-token>`, que el token no ha caducado y que se emitió para la cuenta y la región a las que llama.
2. Compruebe la tabla de permisos del extremo. Un token de alumno no puede llamar a una operación con permisos de administrador y un token de administrador no puede llamarla con permisos de alumno. Un token que sólo se concedió a ámbitos de lectura no puede agregar ni quitar intereses.
3. Pida al **Administrador de integración** que abra **Aplicaciones**, seleccione la aplicación y confirme los ámbitos de alumno o administrador. Pida al **administrador** que confirme que la persona que autorizó la aplicación tiene la función necesaria y una cuenta activa.
4. Llame a `GET /user` con el token para confirmar quién ha iniciado sesión. No se necesita ningún cambio de autor.

### Falta el tipo de interés requerido (falta el parámetro)

1. Agregue `filter.skillInterestTypes=ADMIN_DEFINED` o `filter.skillInterestTypes=INDUSTRY_ALIGNED`. Se requiere en las operaciones de búsqueda, lista de intereses, agregar y quitar. El nombre del parámetro aparece en `source.info`.
2. No es necesario realizar ningún cambio en la IU del administrador o el autor.

### Un valor no es uno de los valores permitidos (`FIELD_TYPE_INCORRECT`)

1. Lea `source.info`, que muestra el parámetro y los valores que se enviaron.
2. Utilice los valores permitidos de la tabla de puntos finales exactamente, en el mismo caso de letra: `ADMIN_DEFINED` y `INDUSTRY_ALIGNED` para tipos de interés, y `name`/`-name`, `dateCreated`/`-dateCreated` o `dateAchieved`/`-dateAchieved` para ordenar.
3. Ningún cambio en la interfaz de usuario puede habilitar un valor que no aparezca en la lista.

### Las aptitudes alineadas con el sector no están activadas (&quot;las aptitudes alineadas con el sector no están activadas para esta cuenta...&quot;)

1. Use `ADMIN_DEFINED` por ahora u oculte la opción alineada con el sector en la aplicación.
2. Pida al **administrador** que confirme si las aptitudes alineadas con el sector están habilitadas para la cuenta. Si es necesario, el administrador puede ponerse en contacto con el servicio de asistencia de Adobe Learning Manager.
3. Vuelva a intentar la solicitud cuando el administrador confirme el cambio. El modelo de cuenta de la referencia de API también muestra `enableExternalSkills`, lo que puede ayudar a la aplicación a decidir si muestra la opción.

### El usuario no coincide (`USER_MISMATCH`)

1. Para obtener un token de alumno, llame a `GET /user` y use ese ID en la ruta de acceso. Las solicitudes de intereses y aptitudes de usuario de los alumnos son de solo lectura.
2. Para `GET /users/{userId}/userSkills/{id}`, compruebe que el Id. comienza con el mismo Id. de usuario que la ruta de acceso, para ambas funciones.
3. Pida al **administrador** que confirme al alumno deseado en **Usuarios**. No se necesita ningún cambio de autor.

### Algunos ID no pertenecen al usuario (`INCORRECT_FIELD_VALUE`)

1. Copie los ID de aptitudes de usuario de la respuesta de lista del mismo usuario. Cada uno debe comenzar con el ID del usuario de la ruta.
2. Elimine los ID de otros usuarios y vuelva a enviar la solicitud. No es necesario cambiar la interfaz de usuario.

### El registro no está disponible (`OBJECT_DOESNT_EXIST`, HTTP 40)

1. Compruebe el host y la cuenta regionales y, a continuación, copie el ID de una respuesta de lista autorizada. Un registro que falta devuelve HTTP 400, no 404.
2. Para una aptitud, pídale al **administrador** que confirme en la página **Aptitudes** que existe en esta cuenta, que tiene al menos un nivel y que no se ha eliminado.
3. Para una aptitud de usuario, enumere las aptitudes del usuario y compruebe que el registro existe. Para una solicitud de lista de administradores, pídale al **Administrador** que confirme al usuario en **Usuarios**.

### La aptitud no es válida (&quot;id. de aptitud no válido&quot;)

1. Utilice el ID numérico desnudo y el mismo tipo de interés que utilizó para encontrar la aptitud. No envíe el prefijo `external:`.
2. Copie el ID de `GET /skillInterest/search` para una adición o de la lista de intereses del alumno para una eliminación.
3. Pida al **administrador** que confirme que existe una aptitud definida por el administrador en esta cuenta. Un ID no numérico también puede devolver el mensaje &quot;Error genérico&quot;. Compruebe sus datos.&quot;; corrija el ID en lugar de volver a intentarlo.

### El interés ya existe o no está presente

1. &quot;Este interés en la aptitud ya se ha añadido para el usuario&quot; significa que la adición no es necesaria. &quot;Este interés de aptitud no se añade para el usuario&quot; en una eliminación significa que el interés no existe o que ha utilizado un tipo de interés diferente.
2. Lea los intereses del alumno con cada tipo de interés para confirmar el estado actual.
3. No es necesario cambiar la interfaz de usuario.

### No se pudo guardar el interés (&quot;no se permite al usuario añadir intereses de aptitudes&quot;, &quot;existe un error interno al registrar los intereses de aptitudes para el usuario dado&quot; o &quot;el usuario no está autorizado a registrar los intereses de aptitudes&quot;)

1. Lea los intereses del alumno para comprobar si se han guardado.
2. Pida al **Administrador de integración** que confirme el ámbito de escritura de la aplicación y al **Administrador** que confirme que el usuario de destino está activo en la cuenta.
3. Si el mensaje de error interno continúa para un usuario y una aptitud válidos y activos, póngase en contacto con el servicio de asistencia de Adobe Learning Manager para obtener la solicitud y la respuesta censuradas.

### El tamaño de página es demasiado grande (`PAGE_LIMIT_OVER_MAX`)

1. Establezca `page[limit]=10` e inténtelo de nuevo. Las solicitudes con `include` están limitadas a 10; las solicitudes sin `include` aceptan hasta 100 en las listas de desplazamiento.
2. Ningún cambio de administrador o autor puede aumentar el límite.

### Demasiados identificadores (BAD_REQUEST, &quot;el número máximo de identificadores que se pueden pasar a la vez es 10&quot;)

1. Envía un máximo de 10 ID separados por comas por solicitud, contando los valores repetidos.
2. Divide búsquedas más grandes en lotes. Ninguna configuración de IU eleva este límite.

### Un valor de página negativo (BAD_REQUEST, &quot;solicitud errónea. comprobar url, parámetros y encabezados&quot;)

1. Use números enteros de cero o más para `page[offset]` y `page[limit]`.
2. Compruebe la codificación de direcciones URL de los corchetes de `page[offset]` y `page[limit]` si la herramienta los cambia.

### Una ruta de acceso de inclusión no es válida (`MODEL_PATH_DOESNT_EXIST` o `TOO_LONG_MODEL_PATH`)

1. Quite `include` y confirme que la llamada básica funciona.
2. Agregue un nombre de relación a la vez usando los nombres de [Incluir compatibilidad para las 8 operaciones de habilidades](#include-support-for-all-8-skill-operations). Usar `levels`, no `skillLevels`, en una aptitud.
3. Mantenga cada trazado en siete segmentos o menos. Si una ruta de acceso válida no devuelve datos relacionados, pídale al **administrador** que compruebe los niveles y las insignias de la aptitud.

### Las solicitudes se están limitando (HTTP 429, desde la puerta de enlace)

1. Haga una pausa y siga a `Retry-After` cuando se devuelva. Las tarifas de los alumnos son por minuto.
2. Pida al **Administrador de integración** que compruebe si hay trabajos paralelos y otras aplicaciones que utilicen la misma cuenta.
3. Vuelva a intentarlo con un retardo limitado. En el caso del POST y el DELETE, lea los intereses del alumno antes de volver a enviar el cambio.

### No se pudo completar la solicitud (HTTP 5xx, `ERROR_INTERNAL` o `ERROR_OTHER`)

1. Registre el estado, el mensaje y la hora de la solicitud. Quite tokens y datos personales antes de compartir diagnósticos.
2. En el caso del POST y el DELETE, lea los intereses del alumno para ver si el cambio surtió efecto antes de repetirlo.
3. Si el problema persiste, póngase en contacto con el servicio de asistencia de Adobe Learning Manager para proporcionarle la solicitud y la respuesta censuradas.

### Los resultados están vacíos o falta una aptitud

1. Para `GET /skills`, compruebe `filter.activeSkillsOnly` y `filter.excludeSkillInterest`. Las aptitudes y aptitudes alineadas con el sector sin niveles nunca se enumeran.
2. Para intereses, compruebe el tipo de interés; cada solicitud devuelve sólo un tipo. Para una solicitud de administrador, confirme el ID de usuario, ya que un usuario desconocido devuelve una lista vacía.
3. Para las aptitudes de usuario, pídele al **administrador** que compruebe la asignación de aptitudes del alumno y al **autor** que compruebe los créditos asignados en **Configuración > Aptitudes del curso**. Si un alumno ha completado un curso pero no ha alcanzado un nivel, compare los créditos obtenidos con los créditos necesarios del nivel, por ejemplo, en un informe de transcripciones de alumnos que incluya datos de aptitudes.

### Ejemplo de respuesta

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "41099",
    "debugInfo": "RequestId : <request-id> : RequestUrl : <request-url>"
  }
}
```

Las respuestas correctas del POST y el DELETE tienen un cuerpo vacío. No los analice como JSON.

## Notas importantes de uso

1. **Las definiciones, el progreso y los intereses son recursos diferentes.** Use `skills` para las definiciones, `userSkills` para el progreso y el logro, y `skillInterests` para lo que un alumno desea desarrollar.
2. **La función de administrador no es un superconjunto de la función de alumno.** Cada operación comprueba por separado la función del llamador y del usuario en la ruta de acceso.
3. **Las llamadas de alumnos son de solo lectura** para satisfacer intereses y habilidades de usuario. Use `GET /user` para obtener el identificador del llamador.
4. **Las aptitudes retiradas se devuelven de forma predeterminada** en `GET /skills` y `GET /skills/{id}`, y se pueden agregar como intereses. Filtre con `filter.activeSkillsOnly=true` o utilice la operación de búsqueda, que devuelve solo aptitudes activas.
5. Ninguna operación de aptitud devuelve **aptitudes sin niveles**.
6. **Las aptitudes alineadas con el sector no son aptitudes de cuenta.** Nunca aparecen en `/skills`, usan `external:` identificadores en las relaciones y necesitan la configuración de la cuenta.
7. **Las aptitudes importadas de un proveedor de contenido son aptitudes definidas por el administrador.**
8. **`filter.excludeSkillInterest`usa los intereses del llamador,** y se omite cuando se envía `ids`.
9. **Envía el identificador de aptitud** para agregar o quitar un interés. La API agrega el prefijo `external:`.
10. **Un DELETE correcto no es prueba de la eliminación.** Confirme con una lectura.
11. **Los intereses no tienen clave de prevención de duplicados.** Leer el estado actual tras un resultado poco claro.
12. **`pointsEarned`son créditos de habilidades,** no puntos de interacción del alumno.
13. **`dateAchieved`está ausente hasta que se alcance el nivel.**
14. **Una insignia de nivel no es una insignia ganada.** Utilice `learnerBadge` para el premio ganado.
15. **Tamaños de página:** usa 10. Hasta 100 funciona en las listas de desplazamiento sin `include`; cualquier include limita la página a 10.
16. **ID de lote:** como máximo 10 por solicitud.
17. **Los cursores y desplazamientos no son puntos de control de sincronización.**
18. **Los registros que faltan devuelven HTTP 400**, no 404, y los errores no siempre están en `meta`.
19. **El administrador lee para un usuario desconocido y puede devolver una lista vacía** en lugar de un error.

### Notas sobre la referencia de API

| Tema | Texto de referencia de API | Comportamiento real |
| --- | --- | --- |
| `page[limit]` máximo | 10 | 10 con `include`; hasta 100 sin `include` en las listas de desplazamiento |
| Buscar coincidencias | &quot;contiene el nombre de la consulta de entrada&quot; | El parámetro es `nameStartsWith`; la coincidencia la realiza el servicio de búsqueda |
| `filter.excludeSkillInterest` | Excluye el interés de aptitud | Excluye los propios intereses de la persona que llama; omitido con `ids` |
| Filtrado del estado de aptitudes | No descrito | Las aptitudes retiradas se devuelven a menos que `filter.activeSkillsOnly=true` |
| Habilidades sin niveles | No descrito | Nunca regresó |
| `restrictPageLimitIncludes` | Descripción del marcador | No tiene efecto |
| `userSkill.dateCreated` | &quot;Fecha de creación del interés de aptitudes&quot; | Fecha de creación del registro de aptitud de usuario |
| `externalSkillName` | &quot;asociado a un objeto de aprendizaje&quot; | Nombre de la aptitud alineada con el sector en cuestión |
| `skillLevel.type` | Enumerado | No devuelto |
| Ordenar descripciones | Puntuación de recomendación de mención | Solo se aplica la ordenación por fecha o nombre que aparece en la lista |
| Modelo de error | `meta.error` y `meta.detail` | De nivel superior `status`, `title`, `source` y, a veces, `code` |
| Éxito DELETE | 200 | 200 con un cuerpo vacío, también cuando la extracción no se pudo completar |

### Comportamiento de IU frente a comportamiento de API

| Observación de IU | Interpretación de API | Acción correcta |
| --- | --- | --- |
| La página Aptitudes tiene las fichas Activo y Retirado | `GET /skills` devuelve ambos de forma predeterminada | Usar `filter.activeSkillsOnly=true` para aptitudes activas |
| Un alumno ve &quot;En curso&quot; y &quot;2 de 10 obtenidos&quot; | `pointsEarned` comparado con `maxCredits`, sin `dateAchieved` | Calcular el progreso de estos dos valores |
| Un nivel muestra una imagen de insignia | `skillLevel.badge` es el distintivo configurado | Usar `userSkill.learnerBadge` para la insignia ganada |
| Las aptitudes de LinkedIn Learning o Go1 importadas aparecen en la página Aptitudes | Son habilidades definidas por el administrador | Usar `ADMIN_DEFINED` |
| La aplicación de administración puede crear, retirar y eliminar aptitudes | Las API de aptitudes son de solo lectura para las definiciones | Realizar cambios de definición en la aplicación de administración |

## Crear flujos de trabajo comunes

### Tablero de aptitudes del alumno

1. Llama a `GET /user` con el token del alumno y mantén el ID de usuario devuelto.
2. Llama a `GET /users/{userId}/userSkills?page[limit]=10&sort=-dateAchieved&include=skill,skillLevel` y sigue a `links.next` hasta que llegues a una página vacía.
3. Para cada registro, resuelva `skillLevel` y `skill` en `included` por (tipo, id.). Muestra el nombre de la aptitud, el nombre del nivel y `pointsEarned` en `maxCredits`.
4. Marcar un nivel como alcanzado solo cuando `dateAchieved` esté presente.
5. Para mostrar el aprendizaje relacionado, agregue `learningObject` al include y lea el nombre y tipo de cada objeto de aprendizaje de `included`.

**Dependencias:** aptitudes con niveles y créditos, aprendizaje asignado a niveles de aptitudes e inscripciones del alumno. **Evita:** tratar los puntos de interacción como créditos de habilidades o enumerar `GET /skills` como habilidades propias del alumno.

### Selector de interés del alumno

1. Lea los intereses actuales del alumno para cada tipo que admita: `ADMIN_DEFINED` y `INDUSTRY_ALIGNED` solo cuando está habilitado para la cuenta.
2. Cuando el alumno escriba, llame a `GET /skillInterest/search` con `nameStartsWith` y el tipo seleccionado. Oculta los resultados que el alumno ya tenga.
3. Cuando el alumno seleccione un resultado, llame a `POST /users/{userId}/skillInterest/{id}` con el resultado `id` y el mismo tipo. No se envía ningún cuerpo.
4. Vuelva a leer los intereses para confirmar el cambio y actualizar la pantalla.
5. Para quitar un interés, llame a `DELETE` con el tipo y el número `id` del interés y, a continuación, vuelva a leerlo para confirmar.

Para un selector simple definido por el administrador, un token de alumno también puede usar `GET /skills?filter.activeSkillsOnly=true&filter.excludeSkillInterest=true` para mostrar las aptitudes activas que el alumno no ha elegido todavía.

**Dependencias:** aptitudes activas y la configuración alineada con el sector para `INDUSTRY_ALIGNED`. **Evite:** enviar el prefijo `external:`, enviar un cuerpo o suponer que una respuesta del DELETE significa que se quitó el interés.

### Informe de aptitudes administrativas

1. Con un token de administrador en un motor de confianza, enumere las definiciones de aptitudes con `GET /skills?page[limit]=10&include=levels`.
2. Para cada usuario en el ámbito, enumere las aptitudes de usuario con `page[limit]=10` y una inclusión, o con hasta 100 por página sin una inclusión y una búsqueda de nivel independiente del paso 1.
3. Unir aptitudes de usuario a niveles por `relationships.skillLevel.data.id` y a aptitudes por `relationships.skill.data.id`.
4. Inicie un nuevo análisis para cada ejecución programada, elimine los duplicados por tipo e ID, y sitúe las solicitudes.
5. Restringir quién puede ver el informe y quitar datos personales de los registros.

**Dependencias:** admin:read, la lista de usuarios de las API de usuario. **Evita:** guardar desplazamientos como posiciones de sincronización y exponer el back-end a ID de usuario arbitrarios.

### Intereses iniciales de un alumno de un motor administrativo

1. Confirme el usuario de destino con las API de usuario y confirme la lista de aptitudes aprobadas.
2. Lea los intereses actuales del alumno para añadir solo los que faltan.
3. Llame a la operación del POST una vez por aptitud con admin:write. Tratar &quot;ya añadido&quot; como ningún cambio necesario.
4. Lee de nuevo los intereses y registra el resultado.

**Dependencias:** un motivo de negocio aprobado, administrador:write, aptitudes activas. **Evite:** agregar intereses en habilidades retiradas o reintentar después de agotar el tiempo de espera sin leer primero.

## Resolver problemas y prepararse para el inicio

### Tabla de solución de problemas

| Síntoma | Explicación/acción probable |
| --- | --- |
| Un alumno no puede leer las aptitudes de otro | Los intereses y las aptitudes de los usuarios son de solo uso para los tokens de alumno |
| Las aptitudes retiradas aparecen en un selector | Enviar `filter.activeSkillsOnly=true` o usar la operación de búsqueda |
| Existe una aptitud en la aplicación de administración, pero no se devuelve | No tiene niveles, se eliminó o es una aptitud alineada con el sector |
| `GET /skills/{id}` devuelve 400 para un identificador de aspecto válido | La aptitud no tiene niveles, pertenece a otra cuenta o no existe |
| `excludeSkillInterest` no oculta los intereses de un alumno para un administrador | Utiliza los intereses de quien llama; filtrar en la aplicación |
| `excludeSkillInterest` no tiene efecto con `ids` | Se omite cuando se envía `ids` |
| Cada solicitud alineada con el sector falla | Las aptitudes alineadas con el sector no están habilitadas para la cuenta |
| Al agregar un interés, se devuelve &quot;Id. de aptitud no válido&quot;. | Tipo de interés incorrecto, prefijo `external:` enviado o la aptitud no está en la lista de la cuenta o del sector |
| Al agregar un interés, se devuelve &quot;ya agregado&quot;. | El interés existe; no se necesita ningún cambio |
| El DELETE devolvió 200, pero el interés sigue apareciendo en la lista | No se pudo completar la eliminación; volver a leer e intentar una vez |
| Un interés alineado con el sector no tiene `externalSkillName` | Use `include=skill` y lea el nombre de la aptitud incluida |
| Un interés no tiene `userSkills` | El alumno aún no ha realizado ningún progreso en esa aptitud o el interés está alineado con el sector |
| Una aptitud de usuario tiene créditos pero no `dateAchieved` | El nivel está en curso |
| Un alumno ha completado un curso pero no ha alcanzado un nivel | Los créditos ganados están por debajo de los créditos requeridos del nivel |
| `PAGE_LIMIT_OVER_MAX` con `include` | Las solicitudes con `include` están limitadas a 10 |
| El último vínculo `next` devuelve una página vacía | Se espera cuando el total es un múltiplo del tamaño de página |
| Una lista de intereses del administrador está vacía | El seudónimo puede ser incorrecto; no se devuelve ningún error para un usuario desconocido |
| Una respuesta de POST o DELETE vacía interrumpe el análisis de JSON | Las respuestas de éxito no tienen cuerpo |

### Antes de publicar

Utilice la siguiente lista de comprobación en una cuenta de prueba que represente los flujos de trabajo de alumno y administrador.

- [ ] Corrija el host regional, los ámbitos de aplicación de cada función y un token de alumno de cada alumno de prueba.
- [ ] aptitudes con uno, dos y tres niveles; una aptitud jubilada; y una aptitud con una insignia de nivel.
- [ ] `GET /skills` con y sin `filter.activeSkillsOnly`, con `ids` (incluido un identificador desconocido) y con `include=levels,levels.badge`.
- [ ] `GET /skills/{id}` para una aptitud activa, una aptitud retirada y un identificador desconocido.
- [ ] Busca con ambos tipos de interés, texto corto y largo, y al menos dos páginas.
- [ ] Lista de intereses para cada tipo, con un identificador propio del alumno y otro identificador de usuario, y una solicitud de administrador para un usuario desconocido.
- [ ] Agregar y quitar un interés para ambos tipos; añadir dos veces; quitar dos veces; confirme cada cambio con una lectura.
- [ ] Solicitudes alineadas con el sector con la configuración habilitada y deshabilitada, si ambos estados están disponibles para usted.
- [ ] aptitudes de usuario con niveles alcanzados y en curso, `ids` lotes con el identificador de otro usuario y la operación detallada con un identificador no coincidente.
- [ ] Tamaño de página 10 con `include`, páginas más grandes sin `include`, últimas páginas vacías y detección de vínculos repetidos.
- [ ] Control de errores para cuerpos HTTP 400 y 401, errores de puerta de enlace sin JSON, cuerpos de éxito vacíos y `Retry-After`.
- [ ] No hay tokens, secretos de cliente ni datos de alumno en el código de cliente, registros, direcciones URL ni análisis.

## Preguntas más frecuentes

**¿Devuelve `GET /skills` las aptitudes asignadas a un alumno?**
No. Devuelve las definiciones de aptitudes de la cuenta para cualquier llamador. Usar `GET /users/{userId}/userSkills` para las aptitudes de un alumno.

**¿Por qué hay una aptitud retirada en mis resultados?**
Las aptitudes retiradas se devuelven de forma predeterminada. Envíe `filter.activeSkillsOnly=true` o utilice la operación de búsqueda, que devuelve solo aptitudes activas.

**¿Por qué falta una aptitud de la aplicación de administración?**
Las aptitudes sin niveles no se devuelven y las aptitudes alineadas con el sector nunca forman parte de `/skills`. Pida al administrador que compruebe los niveles y el estado de la aptitud.

**¿Cuál es la diferencia entre `ADMIN_DEFINED` y `INDUSTRY_ALIGNED`?**
Las aptitudes definidas por el administrador son las aptitudes de la cuenta, incluidas las importadas de un proveedor de contenido. Las aptitudes alineadas con el sector proceden de la lista de aptitudes del sector, necesitan la configuración de la cuenta y se identifican con un prefijo `external:` en las relaciones.

**¿Puedo añadir un interés con un cuerpo JSON o en bloque?**
No. Cada POST agrega un interés utilizando valores de ruta de acceso y el parámetro de consulta necesario, sin cuerpo.

**¿Al añadir un interés se otorgan créditos al alumno o se inscriben?**
No. Los intereses no cambian los créditos, las inscripciones, las aptitudes de los usuarios ni las insignias.

**¿Por qué el DELETE devolvió 200 pero el interés sigue ahí?**
La respuesta de éxito se devuelve una vez que se superan las comprobaciones, aunque no se haya podido completar la eliminación. Vuelva a leer los intereses y vuelva a intentarlo una vez si es necesario.

**¿Puede un administrador usar `filter.excludeSkillInterest` para un alumno?**
No. Siempre usa los propios intereses del que llama. Lea los intereses del alumno y filtre en su aplicación.

**¿Cómo muestro el progreso hacia un nivel?**
Compare `userSkill.pointsEarned` con el nivel `maxCredits`. El nivel se alcanza cuando `dateAchieved` está presente.

**¿Son `pointsEarned` los puntos de interacción del alumno?**
No. Son los créditos de aptitudes obtenidos para ese nivel.

**¿Cómo puedo encontrar la insignia que ha obtenido un alumno para un nivel?**
Incluya `learnerBadge` (y `learnerBadge.badge` para la definición) en la aptitud de usuario. `skillLevel.badge` solo es la insignia configurada.

**¿Puedo crear yo mismo un ID de aptitud de usuario?**
Copiar ID de respuestas. El ID combina el usuario, la aptitud y el nivel, pero solo existe un registro cuando el usuario tiene ese nivel.

**¿Puedo usar un cursor o desplazamiento para obtener solo los cambios desde mi última ejecución?**
No. Inicie un nuevo análisis para cada ejecución y elimine los duplicados por tipo e ID.

**¿Por qué obtengo HTTP 400 en lugar de 404 para un registro que falta?**
La API informa de que faltan registros como HTTP 400 con `code` `OBJECT_DOESNT_EXIST`.

## Recursos adicionales

Sigue desarrollando tu integración con estos recursos de Adobe Learning Manager:

- [Manual del desarrollador: autenticación, modelos de API, parámetros y ejemplos](https://experienceleague.adobe.com/es/docs/learning-manager/using/integration/developer-manual).
- [Referencia de la API Swagger por región](#test-in-the-swagger-api-reference). Seleccione el rol que coincida con su aplicación.
- [Crear y modificar aptitudes y niveles](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/skills-levels).
- [Aptitudes y niveles para alumnos](https://experienceleague.adobe.com/es/docs/learning-manager/using/learner/skills-levels).
- [Importar aptitudes desde orígenes externos](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/import-skills-external-sources).
- [No se puede obtener una aptitud después de completar un curso](https://experienceleague.adobe.com/es/docs/learning-manager/using/knowledge-base/skill-not-achieved).

Para un error persistente, póngase en contacto con el servicio de asistencia de Adobe Learning Manager e indique el punto final, los ID de cuenta y registro afectados, el estado de la respuesta y los detalles del error censurado. No incluya nunca tokens de acceso ni secretos de cliente.
