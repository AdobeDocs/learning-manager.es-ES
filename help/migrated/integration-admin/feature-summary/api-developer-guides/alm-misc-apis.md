---
title: 'Adobe Learning Manager Misc API: Guía del desarrollador'
description: Conecta las herramientas de búsqueda, anuncios, filtros de datos, informes de ayudas de trabajo e importación masiva a tus aplicaciones.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: misc
endpoint_count: 18
http_methods:
  - GET
  - POST
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '11455'
ht-degree: 3%
---

# Adobe Learning Manager Misc API: Guía del desarrollador

**URL de solicitud regional:** Los ejemplos de solicitud de esta guía utilizan la región de EE. UU. Confirme la región de su cuenta y utilice las direcciones URL de solicitud regional correspondientes. Los ejemplos se probaron en una cuenta regional de los Estados Unidos y no se probaron por separado en las demás regiones.

**Respuestas y límites aplicables a cada operación de esta guía**

- **Formato de error.** Una respuesta de error de API contiene el estado HTTP, un `title` en inglés y un mensaje `source.info` con los detalles. Se devuelve un campo `code` solo para errores del tipo &quot;el objeto no existe&quot;. Coincidir en el estado y `title`.
- **Errores inesperados.** Un error inesperado del lado del servidor devuelve HTTP 400 con el título `Generic Error. Check your input.`
- **Token de acceso rechazado.** El servicio de autorización rechaza una solicitud con un token de acceso no válido, caducado o de ámbito insuficiente con HTTP 401 y el título `Execution Error` antes de que llegue a la API.
- **Demasiadas solicitudes.** Las tasas de solicitud que se muestran en la referencia de API son etiquetas informativas. Adobe Learning Manager configura la tasa de cumplimiento y puede variar según la cuenta, la aplicación o el usuario. Las operaciones que no tienen una tasa propia pueden compartir un presupuesto de solicitud para cada usuario y método HTTP. Una solicitud que supere el límite se rechaza con HTTP 429 y el cuerpo `{"message":"429 Too many requests"}`, que no sigue el formato de error anterior. La respuesta incluye `Retry-After` (el número de segundos de espera), `x-rate-limit` (la velocidad configurada) y `x-burst` (la ráfaga configurada). Espere `Retry-After` y vuelva a intentarlo más despacio y con una concurrencia menor.

Incorpora el descubrimiento de aprendizaje y herramientas de flujo de trabajo útiles a tus aplicaciones con las diversas API de Adobe Learning Manager. Ayuda a los alumnos a encontrar el contenido adecuado con búsquedas y sugerencias, muestra anuncios puntuales, crea menús de filtros, registra descargas de ayudas de trabajo y ejecuta tareas de importación masiva compatibles.

En esta guía se explican las 18 operaciones de la API Misc, incluido el acceso de alumnos y administradores, ejemplos de solicitudes, paginación, includes, requisitos de configuración y solución de problemas. Use la matriz de roles en la sección [Referencia rápida y matriz de roles](#quick-reference-and-role-matrix) para elegir el acceso que necesita cada tarea.

**Antes de comenzar:** Registre la aplicación y obtenga un token de acceso con los ámbitos enumerados para cada operación. Actualizaciones de finalización de pruebas, informes de descarga de ayudas de trabajo e importaciones en bloque en una cuenta de prueba antes de utilizarlos con datos de cuentas o alumnos en vivo.

[Abra la referencia de la API Swagger de la región de su cuenta](#test-in-the-swagger-api-reference).

## Índice

1. [Ámbito y asignación de recursos](#scope-and-resource-map)
2. [Referencia rápida y matriz de funciones](#quick-reference-and-role-matrix)
3. [Dependencias de configuración de integración, autor y administrador](#admin-author-and-integration-setup-dependencies)
4. [Autenticación, regiones y seguridad de escritura](#authentication-regions-and-write-safety)
5. [Convenciones, paginación, ordenación y límites](#conventions-pagination-sorting-and-limits)
6. [Campo de recurso y referencia de relación](#resource-field-and-relationship-reference)
7. [Extremo 1: GET/cuenta](#endpoint-1)
8. [Extremo 2: GET /go](#endpoint-2)
9. [Extremo 3: POST /jobAid/{jobAidId}/jobAidDownloaded](#endpoint-3)
10. [Extremo 4: POST /learningObjects/{loId}/instance/{loInstanceId}/refreshCompletion](#endpoint-4)
11. [Extremo 5: GET/anuncios](#endpoint-5)
12. [Extremo 6: GET /anuncios/{id}](#endpoint-6)
13. [Extremo 7: GET /data](#endpoint-7)
14. [Extremo 8: GET /data/filters](#endpoint-8)
15. [Extremo 9: GET /search](#endpoint-9)
16. [Extremo 10: POST /search/query](#endpoint-10)
17. [Extremo 11: GET /búsqueda/sugerencias](#endpoint-11)
18. [Extremo 12: GET /social/search](#endpoint-12)
19. [Extremo 13: GET /uploadInfo](#endpoint-13)
20. [Extremo 14: GET /uploadSignature](#endpoint-14)
21. [Extremo 15: GET /elthor/check](#endpoint-15)
22. [Extremo 16: GET /bulkimport/cansync](#endpoint-16)
23. [Extremo 17: GET /bulkimport/runStatus](#endpoint-17)
24. [Extremo 18: POST /bulkimport/startrun](#endpoint-18)
25. [Solucionar errores](#troubleshoot-errors)
26. [Notas importantes de uso](#important-usage-notes)
27. [Crear flujos de trabajo comunes](#build-common-workflows)
28. [Resolver problemas y prepararse para el inicio](#resolve-issues-and-prepare-for-launch)
29. [Preguntas más frecuentes](#faq)
30. [Recursos adicionales](#additional-resources)

Para obtener detalles de paginación, inclusión y estructura de respuesta, vea [Convenciones, paginación, ordenación y límites](#conventions-pagination-sorting-and-limits).

## Ámbito y asignación de recursos

La etiqueta **misc** agrupa operaciones que no pertenecen a una familia de recursos. Abarcan el contexto de la cuenta, un ayudante de vínculo que no necesita iniciar sesión, la búsqueda de alumnos, anuncios, listas de filtros, informes de ayudas de trabajo, ayudantes de carga de contenido, una comprobación de la aplicación de escritorio y tareas de importación masiva de administradores. Las operaciones no comparten un límite de autorización, por lo que debe comprobar la matriz de funciones para cada tarea.

| Área | Operaciones | Principal preocupación |
| --- | --- | --- |
| Cuenta y vínculos | `GET /account`; `GET /go` | Contexto de la cuenta para su token; un vínculo a páginas de ALM que no necesitan iniciar sesión |
| Actividad de aprendizaje | `POST /jobAid/{jobAidId}/jobAidDownloaded`; `POST refreshCompletion` | Registra una descarga de ayuda de trabajo o actualiza el estado de finalización de un alumno |
| Anuncios | `GET /announcements`; `GET /announcements/{id}` | Anuncios asignados al alumno |
| Filtrar listas | `GET /data`; `GET /data/filters` | Valores para selectores de edificios y menús de filtros |
| Buscar | `GET /search`; `POST /search/query`; `GET /search/suggestions`; `GET /social/search` | Descubrimiento de alumnos en contenido de aprendizaje, tableros sociales y publicaciones |
| Ayudantes de carga de contenido | `GET /uploadInfo`; `GET /uploadSignature` | Información de actualización de contenido y una firma para una herramienta de carga |
| Aplicación de escritorio | `GET /elthor/check` | Comprobación de la compatibilidad de versiones para la aplicación de escritorio |
| Importación en bloque | `GET /bulkimport/cansync`; `GET /bulkimport/runStatus`; `POST /bulkimport/startrun` | El administrador comprueba, inicia y ejecuta el estado |

### Terminología importante

- **Id. público**: un identificador con prefijo, como course:77341 o jobAid:12345. Utilice el valor exacto que devuelve ALM y no agregue ni quite prefijos.
- **Objeto de aprendizaje (LO)**: un curso, un programa de aprendizaje (también denominado ruta de aprendizaje), una certificación o una ayuda de trabajo.
- **Instancia**: una entrega específica de un objeto de aprendizaje. Obtenga los ID de instancia de la documentación de las API de contenido.
- **Anuncio**: un mensaje de cabecera que un administrador asigna a los alumnos.
- **Filtro**: un valor que limita una búsqueda o una lista de datos. Los alumnos solo ven los valores permitidos por la configuración de su cuenta.
- **Resultado de la búsqueda**: un objeto de aprendizaje, una aptitud, una insignia, un catálogo, un tablero, una publicación o un usuario que coincida con una búsqueda. Sus relaciones apuntan al recurso relacionado.
- **Proyecto de migración y ejecución**: el proyecto de importación en bloque configurado para su cuenta y una importación se ejecuta dentro de ese proyecto.

## Referencia rápida y matriz de funciones

Todas las rutas son relativas al host regional seguido de **/primeapi/v2**. En los trazados y nombres de parámetros se distingue entre mayúsculas y minúsculas. &quot;No compatible&quot; significa que la operación no aparece en la referencia de API para esa función. Las tasas son los valores de solicitudes por minuto que se muestran en la referencia de API.

| # | Operación | Contexto del alumno | Contexto de administrador | Restricción principal |
| --- | --- | --- | --- | --- |
| 1 | `GET /account` | alumno :read (15 por minuto) | administrador:read | Devuelve la cuenta vinculada al token |
| 2 | `GET /go` | No se muestra el inicio de sesión (15 por minuto) | No aparece ningún inicio de sesión | Abre una página de ALM; la respuesta es una redirección |
| 3 | `POST /jobAid/{jobAidId}/jobAidDownloaded` | alumno :read (15 por minuto) | administrador:read | Registra una descarga aunque el ámbito sea de lectura |
| 4 | `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` | alumno :write (10 por minuto) | No admitido | Inscripción propia del alumno en un curso o una instancia de programa de aprendizaje |
| 5 | `GET /announcements` | alumno :read (15 por minuto) | No admitido | Anuncios asignados al alumno |
| 6 | `GET /announcements/{id}` | alumno :read (15 por minuto) | No admitido | Misma regla de asignación que la lista |
| 7 | `GET /data` | alumno :read (12 por minuto) | No admitido | Un parámetro de filtro por solicitud |
| 8 | `GET /data/filters` | alumno :read (15 por minuto) | No admitido | se requiere el tipo; los resultados dependen de la configuración de la cuenta |
| 9 | `GET /search` | alumno :read (10 por minuto) | No admitido | Parámetros de consulta; paginación del cursor |
| 10 | `POST /search/query` | alumno :read (20 por minuto) | No admitido | Filtros en el cuerpo de JSON; paginación y ordenación en la dirección URL |
| 11 | `GET /search/suggestions` | alumno :read (20 por minuto) | No admitido | learnerHistory o accountHistory |
| 12 | `GET /social/search` | alumno :read (15 por minuto) | No admitido | Un tipo social por solicitud |
| 13 | `GET /uploadInfo` | alumno :read (15 por minuto) | No admitido | Información de actualización de contenido |
| 14 | `GET /uploadSignature` | alumno :read (15 por minuto) | No admitido | Requiere to_sign y datetime |
| 15 | `GET /elthor/check` | No admitido | administrador:read | La versión debe ser de cuatro números separados por puntos |
| 16 | `GET /bulkimport/cansync` | No admitido | administrador:write | Comprobar antes de copiar archivos para sincronizarlos |
| 17 | `GET /bulkimport/runStatus` | No admitido | administrador:write | Se requieren tres identificadores enteros |
| 18 | `POST /bulkimport/startrun` | No admitido | administrador:write | Sólo parámetros de consulta; sin cuerpo de solicitud |

### Reglas de autorización no obvias

- Las operaciones de comprobación y estado de importación en bloque (`GET /bulkimport/cansync` y `GET /bulkimport/runStatus`) requieren admin:write, no admin:read. Proporciónelas sólo a aplicaciones que ya ejecuten importaciones.
- El informe de descarga de la ayuda de trabajo es un POST que utiliza ámbitos de lectura (alumno:read o administrador:read). Llámalo solo cuando se produzca una descarga.
- La actualización completada requiere el alumno :write. Un token con solo el alumno :read no puede llamarlo.
- Las consultas de búsqueda utilizan el POST pero solo leen datos, por lo que `POST /search/query` requiere el alumno :read, no un ámbito de escritura.
- La búsqueda, los anuncios, los datos y las búsquedas sociales se muestran solo en el contexto del alumno. Un token de administrador no los convierte en listas de administradores.
- `GET /account` devuelve solo la cuenta a la que pertenece el token. No acepta un ID de cuenta.

## Dependencias de configuración de integración, autor y administrador

### Configurar lista de comprobación

1. Registre la integración solo con los ámbitos enumerados para cada operación. Mantén los tokens de administrador en un backend de confianza.
2. Confirme la cuenta regional a la que llama la aplicación (EE. UU., UE o APAC) y use ese host regional para cada solicitud.
3. Pida a un administrador que confirme la configuración de la cuenta en la sección [Mapa de dependencias de configuración a API](#configuration-to-api-dependency-map) que afecta a las funciones que muestra la aplicación.
4. Pida a un autor que publique el contenido de aprendizaje que los alumnos deben encontrar. El contenido no publicado u oculto no aparece en los resultados del alumno.
5. Pruebe los tokens de alumno y administrador por separado, con una cuenta de alumno y una cuenta de administrador.

### Mapa de dependencias de configuración a API

| Propietario y configuración | Impacto de API | Regla de integración |
| --- | --- | --- |
| Administrador: asignación de anuncios y fechas de lanzamiento | Los alumnos solo ven anuncios asignados que están activos | Una lista de anuncios vacía es un resultado válido |
| Administrador: visibilidad de etiquetas de catálogo para alumnos | catalogLabel genera `GET /data/filters` | Si los alumnos no pueden ver las etiquetas de catálogo, la lista de filtros está vacía |
| Administrador: ubicaciones estructuradas configurar | StructuredLocations genera `GET /data/filters` y filtros de ubicación en la búsqueda | Sin esta configuración, la solicitud devuelve un error 400 |
| Administrador: funciones de recomendación | recommendationCriteria genera `GET /data` | Los criterios de producto, función y nivel necesitan activar la función de coincidencia |
| Administrador: aprendizaje social y pertenencia al consejo | Resultados de `GET /social/search` | Los alumnos solo ven los tableros y publicaciones a los que pueden acceder |
| Administrador: visibilidad del alumno y grupos de usuarios | Resultados de búsquedas, sugerencias y anuncios | Los resultados siguen las reglas de visibilidad, por lo que la búsqueda no es una herramienta de exportación |
| Autor: publicación de contenido y configuración de instancias | Resultados de búsqueda, descargas de ayudas de trabajo y actualización de finalización | El contenido debe publicarse y la instancia debe estar activa para el alumno |
| Administrador: política de inscripción y finalización | Resultados de actualización de finalización | El alumno debe estar inscrito y el elemento debe cumplir las reglas de finalización |
| Administrador: proyectos de migración | Operaciones de importación en bloque | El proyecto debe existir y estar listo. Proporcione migrationProjectId cuando su cuenta tenga más de un proyecto |
| Propietario de versión de aplicación de escritorio | `GET /elthor/check` | Utilice la cadena de versión de la compilación que instaló el alumno. |

### Requisitos previos de contenido, inscripción e importación

- Antes de realizar una actualización de finalización, confirme que el alumno está inscrito en la instancia, que la instancia es la actual y que el autor ha publicado el curso o el programa de aprendizaje.
- Antes de informar de una descarga de ayuda de trabajo, confirme que la ayuda de trabajo está publicada y disponible para el alumno.
- Antes de iniciar una ejecución de importación en bloque, confirme el proyecto de migración y cualquier catálogo de destino con su administrador. Ejecute primero la operación de comprobación.

### Límites de IU y API

La IU del administrador y la IU del autor administran anuncios, configuración de cuenta, publicación de contenido, políticas de inscripción y proyectos de migración. Las diversas API leen datos o activan los flujos de trabajo admitidos en esta guía. No crean anuncios, no cambian la configuración de la cuenta, no publican contenido ni crean proyectos de migración.

## Autenticación, regiones y seguridad de escritura

La mayoría de las operaciones usan tokens de portador de OAuth con learner:read, learner:write, admin:read o admin:write, como se muestra para cada extremo. `GET /go` no requiere un token. El selector de funciones de la referencia de API cambia las operaciones que se muestran. No cambia los permisos de su token.

### Prueba en la referencia de la API Swagger

| Región Cuenta | Referencia de API Swagger | Host de API |
| --- | --- | --- |
| US | [Referencia de la API Swagger de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Referencia de la API Swagger de la UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Referencia de API Swagger de APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Referencia de la API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Utilice la referencia de la región que aloja su cuenta y use el mismo host regional para solicitudes de autorización y API. Si no está seguro de la región que utiliza su cuenta, pregunte a su administrador.

1. En **Seleccionar rol**, elige **Alumno** o **Administrador** para la operación que deseas probar. Seleccione **Autorizar** e inicie sesión con la cuenta de prueba correspondiente.
2. Expanda el grupo **misc** y abra la operación. Introduzca la ruta de acceso y los valores de consulta necesarios. Para `POST /search/query`, pegue el cuerpo de la muestra del [extremo 10](#endpoint-10) después de reemplazar los valores de la muestra.
3. Seleccione **Probar!** para enviar la solicitud. En la misma página, comprueba la **URL de solicitud**, el valor **Curl** y el estado y el cuerpo de la respuesta. Confirme que la URL de solicitud utiliza el host regional de su cuenta.
4. Elimine los tokens de acceso y los datos personales de la URL de solicitud, el valor de Curl y la respuesta antes de compartirlos.

**Importante:** Utilice una cuenta de prueba para las ejecuciones de importación en bloque, las actualizaciones de finalización y los informes de ayuda de trabajo. **Pruébelo** envía una solicitud real.

### Encabezados

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para `POST /search/query`, enviar también:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

POST no siempre significa un cuerpo de solicitud. `POST /jobAid/{jobAidId}/jobAidDownloaded`, `POST refreshCompletion` y `POST /bulkimport/startrun` solo usan la ruta de acceso o los valores de consulta.

### Privacidad y privilegios mínimos

- Llamar a operaciones del alumno con el propio token de cada alumno. No comparta un token de alumno entre varios alumnos.
- Exija la autorización en el back-end antes de reenviar una solicitud. No acepte un ID de usuario del navegador y envíelo con un token de administrador.
- El texto de búsqueda y los resultados de búsqueda pueden incluir información personal o confidencial. Limitar el registro del texto de la consulta y el contenido de los resultados.
- El estado de importación en bloque puede incluir vínculos a archivos de error. Trate estos vínculos como confidenciales y no los publique en canales compartidos.
- No publique tokens de acceso, secretos de cliente ni cuerpos de respuesta de administrador completos.

### Tratamiento seguro de los cambios

- Las actualizaciones de finalización, los informes de descarga de ayudas de trabajo y la importación masiva comienzan a cambiar registros o a iniciar el procesamiento. Registre la hora de la solicitud, los ID que ha enviado y el resultado en la aplicación.
- La referencia de API no describe una clave de prevención de duplicados para estas operaciones. Después de agotar el tiempo de espera, compruebe el resultado en ALM antes de volver a enviar la solicitud.
- Un inicio de importación masiva inicia una ejecución. Compruebe `GET /bulkimport/cansync` y `GET /bulkimport/runStatus` antes de iniciar otra ejecución.
- Una respuesta HTTP 400 significa que la solicitud debe corregirse. Corrija la solicitud antes de volver a enviarla.

## Convenciones, paginación, ordenación y límites

### Identificadores y estructura de respuesta

- Utilice los ID exactamente como se devuelven. Los ID públicos llevan un prefijo, como course:, learningProgram:, certification: o jobAid:.
- Codifique los valores de ruta y consulta. Los corchetes de nombres como page[limit] se pueden enviar como %5B y %5D.
- En los ejemplos se utiliza el host de EE. UU., learningmanager.adobe.com. Sustitúyala por el host regional de su cuenta en cada solicitud.
- La mayoría de las respuestas utilizan el formato JSON:API, con un objeto de datos o una matriz de datos. Cada recurso tiene un identificador y un tipo. Los atributos y las relaciones aparecen donde los incluye el recurso. Algunas operaciones devuelven otros formatos, como se indica en cada sección.
- Los recursos relacionados aparecen en una matriz incluida sólo cuando se solicitan con el parámetro include.

```json
{
  "data": {
    "id": "course:77341",
    "type": "searchResult",
    "attributes": {
      "modelType": "learningObject",
      "modelSubType": "course",
      "name": "Example course name"
    },
    "relationships": {
      "model": {
        "data": {"id": "course:77341", "type": "learningObject"}
      }
    }
  }
}
```

Los valores anteriores son ejemplos. Los ID y nombres de su cuenta de prueba serán diferentes.

- Los atributos describen el propio recurso, como un nombre o una fecha. Las relaciones se vinculan a otro recurso por tipo e id.
- Una relación que falta no prueba que el objeto relacionado no existe. Esto puede significar que la relación no es visible para su función o no se ha solicitado.

### Paginación

| Operación | Estilo de paginación | Parámetros | Cómo obtener la siguiente página |
| --- | --- | --- | --- |
| `GET /announcements` | Desplazamiento | page[offset] (valor predeterminado 0); page[limit] (valor predeterminado de 10) | Agregar página[límite] a la página[desplazamiento]. Por ejemplo, desplazamiento 0, luego 10 y, a continuación, 20 |
| `GET /search`, `POST /search/query`, `GET /social/search` | Cursor | page[cursor]; page[limit] (valor predeterminado de 10) | Envíe el valor de la página[cursor] desde el siguiente vínculo en la respuesta |
| `GET /search/suggestions` | Solo límite | límite (predeterminado 10) | No paginado; cambiar el límite en su lugar |
| Otras operaciones | No paginado | Ninguno | No aplicable |

Los cursores le permiten desplazarse por un conjunto de resultados. No almacene un cursor como punto de control a largo plazo para la sincronización. Los resultados pueden cambiar entre llamadas y no se garantiza que los cursores sean duraderos.

El objeto links de cada respuesta contiene self y, cuando puede existir otra página, next. Una página completa puede devolver un vínculo siguiente incluso cuando no queden resultados. Detener cuando la respuesta no tiene el siguiente vínculo o la lista de datos está vacía.

### Límites de página

- El tamaño de página predeterminado es 10.
- La referencia de API establece un máximo de 10 para anuncios, búsquedas y búsquedas sociales.
- La referencia de API establece un máximo de 10 para las sugerencias accountHistory y 200 para las sugerencias learnerHistory.
- Mantenga la página[límite] en 10 o menos en la aplicación para estas operaciones.

### Includes

- Compatible: `GET /search`, `POST /search/query` y `GET /social/search`.
- No admitido: todas las demás operaciones Misc, que no tienen parámetro include en la referencia de API.
- Iniciar cada llamada sin incluir. A continuación, agregue una inclusión cada vez y compruebe cada adición.
- Separe varios valores de inclusión con comas.

### Ordenación

- Anuncios: `liveDate` (ascendente) o `-liveDate` (descendente, el valor predeterminado). La referencia de API solo enumera estos dos valores.
- Buscar (GET y POST): relevancia (predeterminado), nombre, -nombre, -fecha, clasificación, -rating, efectividad, dateCreated y -dateCreated.
- Búsqueda social: solo relevante.

### Límites de velocidad

- En cada sección de operaciones se muestra el valor de solicitudes por minuto de la referencia de API. Estos valores son etiquetas informativas, no los límites aplicados, que pueden diferir según la cuenta, la aplicación o el usuario (consulte la nota sobre límites de solicitudes en la parte superior de esta guía).
- Si se excede el límite impuesto, el servicio devuelve HTTP 429 con el cuerpo `{"message":"429 Too many requests"}` y los encabezados `Retry-After`, `x-rate-limit` y `x-burst`. Espere `Retry-After` y vuelva a intentarlo más despacio.

## Campo de recurso y referencia de relación

### Resultado de la búsqueda (escriba searchResult)

| Nombre | Tipo | Notas |
| --- | --- | --- |
| id | Identificador de recursos | Id. público del recurso coincidente. Utilice el valor devuelto |
| attributes.modelType | Atributo | Tipo del recurso coincidente. Para cursos, programas de aprendizaje, certificaciones y ayudas de trabajo, el valor es learningObject. Otros resultados utilizan su propio tipo, como catálogo, aptitud, insignia, tablero, publicación o usuario |
| attributes.modelSubType | Atributo | Para un objeto de aprendizaje, el tipo específico: curso, aprendizaje, programa, certificación o ayuda de trabajo. Para otros tipos de resultados tiene el mismo valor que modelType |
| attributes.name | Atributo | Nombre para mostrar |
| attributes.description | Atributo | Texto de descripción, cuando se proporciona |
| attributes.state | Atributo | Valor de estado que ALM proporciona para el recurso |
| attributes.skillType | Atributo | Tipo de aptitud del resultado de búsqueda |
| attributes.completedDeadline | Atributo | La fecha límite de finalización de la inscripción del alumno, si la hay |
| attributes.progressPercent | Atributo | Porcentaje de progreso de la inscripción del alumno, si lo hay |
| attributes.imageUrl | Atributo | URL de miniatura del modelo de búsqueda, si la hay |
| attributes.actionUrl | Atributo | Vínculo de acción para el modelo de búsqueda, si lo hay |
| attributes.effectivenessIndex | Atributo | Índice de eficacia de un objeto de aprendizaje, si está disponible |
| attributes.retireOn | Atributo | Fecha en la que se retiró el objeto de aprendizaje, cuando se configuró, en formato ISO 8601 |
| attributes.snippets | Atributo incrustado | Hacer coincidir fragmentos de texto cuando el resaltado está activado |
| attributes.email | Atributo | Dirección de correo electrónico del usuario. La referencia de API no indica qué contextos lo devuelven |
| relations.model | Relación | Recurso vinculado. Su tipo sigue a modelType, por ejemplo learningObject para un curso. Esta es la única relación de un resultado de búsqueda, y cada ruta de inclusión debe comenzar con el modelo |

Cuando el servicio devuelve recuentos, el objeto meta de nivel superior incluye formalCount e informalCount.

### Datos (datos de tipo)

- **id**: un identificador para esta respuesta de datos. La referencia de la API no describe cómo se genera, por lo que utilícela como devuelta.
- **attributes.names**: una lista de valores de texto para este conjunto de datos. La referencia de API no describe el orden, por lo que no debe basarse en el orden de las listas de aptitudes o etiquetas.

### Filtro de datos (tipo dataFilter)

- **id**: un identificador para esta respuesta de filtrado.
- **attributes.filters**: una lista de objetos de filtro. Cada filtro tiene un identificador y un nombre. Los filtros de etiqueta de catálogo devuelven un valor de texto único en valor. Los filtros de ubicación estructurados devuelven una lista de objetos de ubicación en valor.
- El filtro de ubicaciones estructuradas utiliza el id locationId. En la búsqueda, envíelo como filter.lo.locationId con una ruta de ubicación en el formulario country, country|state o country|state|city. En la URL, codifique el | como %7C.

### Otros tipos de respuesta

- **Anuncios** usa el nombre de tipo adminAnnouncing en la referencia de API. La referencia no muestra los nombres de los atributos de anuncio en esta vista, por lo que debe asignar campos de una respuesta en la cuenta de prueba.
- **La cuenta** usa el tipo de cuenta. El ID de datos es el ID de su cuenta. La referencia no muestra los nombres de los atributos de cuenta en esta vista.
- **Sugerencias de búsqueda** usa el tipo searchSuggestion. La referencia no muestra sus nombres de atributo en esta vista.
- Las respuestas **Cargar información** pueden ser un objeto vacío o detalles de carga. La referencia no define los campos, así que no los incluya en el código.
- Las respuestas de **Cargar firma** incluyen un campo de firma de nivel superior que contiene el valor de firma.

### Recursos incluidos

- Los recursos incluidos sólo aparecen cuando se solicitan con include. Cada elemento incluido tiene un tipo y un identificador.
- Hacer coincidir un elemento incluido con una relación por tipo e id. No coincide por posición en el conjunto.

## Extremo 1

**GET /cuenta**

**Propósito.** Devuelve la cuenta vinculada al token de acceso, incluido el recurso de cuenta y su Id. Utilícelo para confirmar a qué cuenta y región pertenece su token antes de llamar a otras operaciones.

**Acceso.** Contexto del alumno: alumno:read. Contexto del administrador: administrador:read.

**Velocidad.** Contexto del alumno: 15 solicitudes por minuto. Contexto del administrador: ninguno en la lista.

**Incluir.** No admitido.

**Parámetros.** No hay parámetros de consulta.

**Ejemplo de solicitud.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/account HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Reemplace el host por el host regional de su cuenta.

**Respuesta.**

```json
{
  "data": {
    "id": "<your-account-id>",
    "type": "account",
    "attributes": {}
  }
}
```

La referencia de API no muestra los nombres de los atributos de cuenta en esta vista. Lea los campos de su respuesta de prueba.

**Solucionar problemas de esta operación.**

1. **401 No Autorizado** (Propietario: Desarrollador y, a continuación, Administrador de integración): confirme que el token es actual y se emitió para el mismo host regional que su solicitud. Confirme que la aplicación tiene llamadas de alumno :read o de administrador :read para llamadas de administrador. Pida al administrador de integración que compruebe los permisos concedidos a la aplicación. Un autor no puede invalidar esos permisos.
2. **400 Solicitud incorrecta** (Propietario: Desarrollador): quite los parámetros de consulta que la referencia de API no enumere para esta operación.
3. **Se devolvió una cuenta incorrecta** (Propietario: Desarrollador): confirme la región y la cuenta del token, y utilice el host regional que coincida con su cuenta.

## Extremo 2

**GET /go**

**Propósito.** Abre una página de ALM desde un vínculo. Utilícelo en correos electrónicos, notificaciones o botones de su aplicación para enviar a los alumnos a un curso, programa de aprendizaje, certificación, ayuda de trabajo o página del alumno. La respuesta es una redirección a la página solicitada, no a JSON.

**Acceso.** Un alumno que ha iniciado sesión abre esta operación en un navegador. Utiliza la sesión del explorador ALM del alumno, no un token de acceso de OAuth, y no utiliza ámbitos de API. La referencia de API muestra que no hay inicio de sesión para el contexto del alumno o del administrador.

**Velocidad.** La referencia de API muestra 15 solicitudes por minuto. Trata esto como una etiqueta informativa.

**Incluir.** No aplicable.

**Parámetros.**

| Nombre | Obligatorio | Tipo | Predeterminado | Descripción |
| --- | --- | --- | --- | --- |
| objectType | No | cadena | curso | Tipo de objeto, como curso, certificación, ayuda de trabajo o programa de aprendizaje |
| objectId | No | cadena | Ninguno | Id. del objeto denominado por objectType. Utilice la ID. que ALM devuelve para ese objeto |
| deepLink | No | booleano | Ninguno | Válido solo para certificaciones. Cuando es True, abre la versión de certificación que se aplica al alumno. La referencia de API no describe completamente otros valores |
| resumeContent | No | booleano | falso | Reanuda el objeto de aprendizaje. Requiere objectType y objectId |
| showEnrollmentPage | No | booleano | Ninguno | Muestra la página de inscripción del objeto. Requiere objectType. objectId es opcional |
| showLearnerCatalog | No | booleano | Ninguno | Muestra el catálogo de alumnos. objectType es opcional |
| showLearnerBadges | No | booleano | Ninguno | Muestra la página de insignias del alumno |
| showLearnerGamification | No | booleano | Ninguno | Muestra la página de interacción del alumno |
| showLearnerSkills | No | booleano | Ninguno | Muestra la página de aptitudes del alumno |
| showLearnerNotifications | No | booleano | Ninguno | Muestra la página de notificaciones del alumno |
| showLearnerPage | No | booleano | Ninguno | Muestra la página del alumno |

**Ejemplos de solicitud.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/go?objectType=course&objectId=<course-id>&resumeContent=true HTTP/1.1
Host: learningmanager.adobe.com
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/go?showLearnerGamification=true HTTP/1.1
Host: learningmanager.adobe.com
```

**Respuesta.** La operación responde con una redirección HTTP 302 a la página solicitada. No devuelve JSON. Una solicitud con parámetros que no se pueden combinar devuelve HTTP 400. Abra la solicitud en un navegador que tenga una sesión de alumno iniciada para probarla, utilizando una cuenta de alumno de prueba.

**Solucionar problemas de esta operación.**

1. **La página pide iniciar sesión** (Propietario: Alumno): el alumno inicia sesión en la cuenta de ALM de esa región. Si el vínculo se abre en un host regional diferente, utilice el host para la cuenta del alumno (Propietario: Desarrollador).
2. **Se abre un objeto incorrecto** (Propietario: Desarrollador): compruebe objectType y objectId, y utilice el ID que ALM devuelve para ese objeto.
3. **Una certificación abre una versión inesperada** (Propietario: Autor): confirme las versiones de certificación en su cuenta de prueba y, a continuación, pruebe deepLink con un alumno de la prueba.
4. **400 Solicitud incorrecta** (Propietario: Desarrollador): quitar parámetros conflictivos, como resumeContent sin objectId.
5. **401 aparece** aunque no se muestra ningún inicio de sesión (Propietario: Desarrollador): quite cualquier encabezado de autorización inesperado y vuelva a intentarlo. Si el error continúa, póngase en contacto con el equipo de soporte de ALM.

## Extremo 3

**POST /jobAid/{jobAidId}/jobAidDownloaded**

**Propósito.** Registra un informe de descarga de una ayuda de trabajo. Llámelo cuando un alumno o administrador descargue la ayuda de trabajo, de modo que la descarga aparezca en el informe de ayudas de trabajo.

**Acceso.** Contexto del alumno: alumno:read. Contexto del administrador: administrador:read. Esta operación registra la actividad, pero utiliza un ámbito de lectura en la referencia de API.

**Velocidad.** Contexto del alumno: 15 solicitudes por minuto. Contexto del administrador: ninguno en la lista.

**Incluir.** No aplicable.

**Parámetros.**

| Nombre | En | Obligatorio | Tipo | Descripción |
| --- | --- | --- | --- | --- |
| jobAidId | Trazado | Sí | cadena | ID público de la ayuda de trabajo, incluido el prefijo jobAid, como jobAid:12345 |

**Cuerpo de solicitud.** Ninguno. Esta operación sólo utiliza la ruta de acceso.

**Ejemplo de solicitud.**

```http
POST https://learningmanager.adobe.com/primeapi/v2/jobAid/jobAid:<job-aid-id>/jobAidDownloaded HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta.** La referencia de API describe una respuesta correcta con un objeto vacío. Considere HTTP 200 como un éxito.

**Confirmar el resultado.** Pida a su administrador que compruebe el informe de ayudas de trabajo en su cuenta de prueba. La nueva descarga debe aparecer después de la llamada.

**Solucionar problemas de esta operación.**

1. **400 Solicitud incorrecta o se rechaza el ID** (Propietario: Desarrollador): envíe el ID público con el prefijo jobAid. Un valor sin el prefijo puede fallar.
2. **El alumno no puede acceder a la ayuda de trabajo** (Propietario: Autor y, a continuación, administrador): confirme que la ayuda de trabajo se publica y se asigna a la audiencia del alumno.
3. **El informe no muestra la descarga** (Propietario: Administrador): confirme que la llamada se realizó correctamente y que la descarga de la prueba se realizó después de la llamada.
4. **401 No Autorizado** (Propietario: Desarrollador y, a continuación, Administrador de integración): siga los pasos sobre token y permisos del [extremo 1](#endpoint-1).

## Extremo 4

**POST /learningObjects/{loId}/instance/{loInstanceId}/refreshCompletion**

**Propósito.** Revierte la finalización del alumno que ha iniciado sesión para un curso adaptable o una instancia de programa de aprendizaje adaptable. Borra el resultado de finalización y aprobación de esa instancia, que es un cambio en el registro del alumno, no una actualización de solo lectura. Para un curso, también devuelve las inscripciones de módulos inactivos del alumno a un estado activo o en espera, envía una notificación de progreso y activa la recuperación de cualquier finalización alternativa que dependa de ella. Utilícelo únicamente cuando la aplicación tenga la intención de restablecer la finalización.

**Acceso.** Contexto del alumno: alumno:write. Contexto del administrador: No admitido.

**Velocidad.** 10 solicitudes por minuto.

**Incluir.** No aplicable.

**Parámetros.**

| Nombre | En | Obligatorio | Tipo | Descripción |
| --- | --- | --- | --- | --- |
| loId | Trazado | Sí | cadena | ID público del curso o programa de aprendizaje, como curso:77341 o programa de aprendizaje:9102 |
| loInstanceId | Trazado | Sí | cadena | ID público de una instancia de ese curso o programa de aprendizaje. Consíguelo en la documentación de las API de contenido |

**Reglas.** loId y loInstanceId deben ser del mismo tipo. Solo se admiten cursos adaptativos y programas de aprendizaje adaptativos. Un curso o programa de aprendizaje que no es adaptable se rechaza con HTTP 400 y el título `An internal error occurred`.

**Cuerpo de solicitud.** Ninguno. Esta operación sólo utiliza la ruta de acceso.

**Ejemplo de solicitud.**

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:<course-id>/instances/<instance-id>/refreshCompletion HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta.** La referencia de API describe una respuesta de 200 OK con un cuerpo vacío cuando se realiza correctamente.

**Errores enumerados en la referencia de API.** Todos devuelven 400: ERROR_NOT_ENROLLED, ERROR_NOT_COMPLETED, ERROR_NOT_ELIGIBLE_FOR_ROLLBACK, ERROR_NOT_FOUND y ERROR_BAD_REQUEST. Estos nombres proceden de la referencia de API. En la respuesta, puede aparecer una solicitud rechazada con el título `An internal error occurred`, por lo que debe coincidir con el estado HTTP y los `title` y `source.info` que reciba, no con el nombre en mayúsculas.

**Confirmar el resultado.** Después de la llamada, compruebe el estado de finalización del alumno para el curso o programa de aprendizaje en su cuenta de prueba.

**Solucionar problemas de esta operación.**

1. **ERROR_NOT_ENROLLED** (Propietario: Administrador): confirme que el alumno está inscrito en esta instancia. Esta operación no inscribe al alumno.
2. **ERROR_NOT_COMPLETED** (Propietario: Autor): confirme los requisitos de finalización del curso o programa de aprendizaje y confirme que el alumno los ha cumplido antes de volver a llamar.
3. **ERROR_NOT_ELIGIBLE_FOR_ROLLBACK** (Propietario: Administrador o autor): la directiva de instancias no permite esta actualización. No trates de forzarlo. Pida al propietario que confirme la política.
4. **ERROR_NOT_FOUND** (Propietario: Desarrollador y después Autor): compruebe ambos ID, confirme que la instancia pertenece al curso o programa de aprendizaje y confirme que la instancia está activa.
5. **ERROR_BAD_REQUEST** (Propietario: Desarrollador): confirme que loId y loInstanceId son del mismo tipo y que el objeto es un curso adaptable o un programa de aprendizaje adaptable.
6. **401 No autorizado con token de alumno** (Propietario: Administrador de integración): confirme que la aplicación tiene el alumno :write. Un token con solo el alumno :read no puede llamar a esta operación.
7. **429 Demasiadas solicitudes** (Propietario: Desarrollador): espere antes de volver a intentarlo. El límite es de 10 solicitudes por minuto.

## Extremo 5

**GET /anuncios**

**Propósito.** Enumera los anuncios de cabecera asignados al alumno para que la aplicación pueda mostrar los mensajes actuales.

**Acceso.** Contexto del alumno: alumno:read. Contexto del administrador: No admitido.

**Velocidad.** 15 solicitudes por minuto.

**Incluir.** No admitido.

**Parámetros.**

| Nombre | Obligatorio | Tipo | Predeterminado | Valores permitidos | Descripción |
| --- | --- | --- | --- | --- | --- |
| page[offset] | No | entero | 0 | Número entero, 0 o superior | Posición del primer registro que se devuelve |
| page[limit] | No | entero | 10 | Hasta 10 | Número de registros por página |
| sort | No | cadena | -liveDate | liveDate, -liveDate | Ordenar por fecha de lanzamiento. liveDate es ascendente y -liveDate es descendente |

**Ejemplo de solicitud.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/announcements?page[offset]=0&page[limit]=10&sort=-liveDate HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta.** La matriz de datos contiene recursos de anuncio. La referencia de API no muestra los nombres de los atributos de anuncio en esta vista, por lo que debe asignar los campos de la respuesta de prueba.

**Paginación.** Desplazarse por los resultados añadiendo el límite de página al desplazamiento. Por ejemplo, solicite el desplazamiento 0 con el límite 10 y, a continuación, el desplazamiento 10 con el límite 10.

**Solucionar problemas de esta operación.**

1. **La lista está vacía** (Propietario: Administrador): confirme que el anuncio está asignado a un grupo al que pertenece el alumno y que la fecha de publicación ha pasado.
2. **400 Solicitud incorrecta para la página[límite]** (Propietario: Desarrollador): use 10 o menos.
3. **400 Solicitud incorrecta para ordenación** (Propietario: Desarrollador): utilice solo liveDate o -liveDate, los valores que enumera la referencia de API.
4. **Los anuncios se repiten en todas las páginas** (Propietario: Desarrollador): confirme que el desplazamiento aumenta en el límite de páginas cada vez.

## Extremo 6

**GET /anuncios/{id}**

**Propósito.** Devuelve un anuncio asignado al alumno. Utilícelo para ver los detalles después de que el alumno seleccione un elemento de la lista.

**Acceso.** Contexto del alumno: alumno:read. Contexto del administrador: No admitido.

**Velocidad.** 15 solicitudes por minuto.

**Incluir.** No admitido.

**Parámetros.**

| Nombre | En | Obligatorio | Tipo | Descripción |
| --- | --- | --- | --- | --- |
| id | Trazado | Sí | cadena | ID del anuncio, tomado de la respuesta de la lista. El anuncio debe asignarse al alumno |

**Ejemplo de solicitud.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/announcements/<announcement-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta.** El objeto de datos contiene un recurso de anuncio. La referencia de API no muestra los nombres de atributos de anuncio en esta vista.

**Solucionar problemas de esta operación.**

1. **Solicitud incorrecta 400 con el código OBJECT_DOESNT_EXIST** (Propietario: Desarrollador y, a continuación, administrador): confirme que el ID procede de la lista del mismo alumno y la misma región. Pida al administrador que confirme que el anuncio existe y se ha asignado al grupo del alumno.
2. **400 Solicitud incorrecta sin código** (Propietario: Desarrollador): compruebe el trazado. No agregue parámetros de consulta que la referencia de API no enumere.
3. **401 No Autorizado** (Propietario: Desarrollador y, a continuación, Administrador de integración): siga los pasos sobre token y permisos del [extremo 1](#endpoint-1).

## Extremo 7

**GET /data**

**Propósito.** Devuelve una lista de valores para un filtro o selector, como nombres de aptitudes, nombres de etiquetas, nombres de ciudades o criterios de recomendación. Cada solicitud devuelve una lista.

**Acceso.** Contexto del alumno: alumno:read. Contexto del administrador: No admitido.

**Velocidad.** 12 solicitudes por minuto.

**Incluir.** No admitido.

**Parámetros.**

| Nombre | Obligatorio | Tipo | Predeterminado | Valores permitidos | Descripción |
| --- | --- | --- | --- | --- | --- |
| filter.skillName | No | booleano | Ninguno | verdadero o falso | Devuelve nombres de aptitudes. La referencia de API limita esta lista a 100 nombres de aptitud |
| filter.enrolled.skillName | No | booleano | Ninguno | verdadero o falso | Devuelve los nombres de las aptitudes en las que se inscribe el alumno. La referencia de API limita esta lista a 100 nombres de aptitud |
| filter.tagName | No | booleano | Ninguno | verdadero o falso | Devuelve los nombres de etiqueta |
| filter.cityName | No | booleano | Ninguno | verdadero o falso | Devuelve nombres de ciudades |
| filter.recommendationCriteria | No | cadena | Ninguno | producto, función, nivel | Devuelve los nombres de los criterios de recomendación para el tipo elegido |
| filter.showAllRecommendationsCriteria | No | booleano | falso | verdadero o falso | Muestra todos los criterios de recomendación, independientemente de la visibilidad del alumno. Utilícelo sólo con filter.recommendationCriteria |

**Reglas.**

- Envíe exactamente un selector por solicitud. Para un selector booleano, establézcalo en `true` y omita los demás parámetros del selector en lugar de establecerlos en `false`. `filter.showAllRecommendationCriteria` es una opción para `filter.recommendationCriteria`, no un segundo selector.
- Un filtro booleano seleccionado combinado con otro selector puede devolver HTTP 400 &quot;Filtro incorrecto&quot;, incluido un segundo selector booleano establecido en `false`. No suponga que se rechazan todos los pares de parámetros: `filter.tagName=false&filter.cityName=false` puede devolver HTTP 200 con una lista de `names` vacía.
- Para un solo selector booleano, use `true` para obtener su lista; `false` puede devolver una lista vacía. Una solicitud sin ninguna cadena de consulta puede devolver HTTP 400 con &quot;Error genérico&quot;. Compruebe sus datos.&quot;. Una consulta no relacionada y no vacía puede devolver HTTP 200 con una lista vacía, por lo que ni una respuesta vacía ni HTTP 200 establecen que se haya utilizado un selector admitido.
- filter.showAllRecommendationsCriteria no tiene efecto cuando se envían otros filtros.

**Ejemplo de solicitud.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/data?filter.tagName=true HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta.**

```json
{
  "data": {
    "id": "<identifier-for-this-query>",
    "type": "data",
    "attributes": {
      "names": ["Example tag one", "Example tag two"]
    }
  }
}
```

**Solucionar problemas de esta operación.**

1. **Solicitud incorrecta 400 con &quot;filtro incorrecto&quot;** (Propietario: Desarrollador): quite todos los demás parámetros de selector, incluidos los selectores booleanos establecidos en `false`. Envíe un selector compatible, como `filter.tagName=true`, y compruebe la URL de solicitud exacta antes de volver a intentarlo.
2. **400 con &quot;Error genérico. Comprueba tus comentarios&quot;. en una solicitud sin consultas** (propietario: Desarrollador): compruebe si la dirección URL de la solicitud no tiene una cadena de consulta. Añada un selector compatible y envíelo solo. No generalice este error en todas las consultas no vacías no reconocidas; en su lugar, estos pueden devolver una respuesta HTTP 200 vacía. Ningún cambio de configuración de administrador o autor es una solución para un selector que falta.
3. **400 Solicitud incorrecta para recommendationCriteria** (Propietario: Administrador): confirme que las funciones de recomendación están habilitadas para la cuenta y que el tipo de criterio solicitado está activado.
4. **Solicitud incorrecta 400 para el nivel** (Propietario: Administrador): confirme que los criterios de nivel están activados para la cuenta.
5. **Nombres vacíos** (Propietario: Desarrollador y, a continuación, administrador): confirme que hay un selector admitido y que su valor booleano es `true`, si corresponde. A continuación, solicite al administrador que confirme que la cuenta tiene datos para ese selector, como aptitudes o etiquetas publicadas.
6. **Faltan nombres de aptitud esperados** (Propietario: Autor): confirme que las aptitudes se adjuntan al contenido de aprendizaje publicado que el alumno puede ver.

## Extremo 8

**GET /data/filters**

**Propósito.** Devuelve valores de filtro para etiquetas de catálogo o ubicaciones estructuradas. Utilice los valores para crear menús de filtro para la búsqueda.

**Acceso.** Contexto del alumno: alumno:read. Contexto del administrador: No admitido.

**Velocidad.** 15 solicitudes por minuto.

**Incluir.** No admitido.

**Parámetros.**

| Nombre | Obligatorio | Tipo | Valores permitidos | Descripción |
| --- | --- | --- | --- | --- |
| tipo | Sí | cadena | catalogLabel, structuresLocations | El tipo de filtro que se va a devolver |
| configuración regional | No | cadena | Un código de configuración regional que admita su cuenta | Lenguaje para nombres de ubicaciones estructuradas. Si lo omite, se utilizará la configuración regional predeterminada. No cambia los resultados de las etiquetas de catálogo |

**Reglas.**

- catalogLabel devuelve las etiquetas que pueden ver los alumnos. Si la cuenta no permite a los alumnos ver etiquetas de catálogo, la lista de filtros estará vacía.
- structuresLocations requiere la configuración de ubicaciones estructuradas para la cuenta. Sin ella, la solicitud devuelve un error 400.

**Ejemplo de solicitud.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/data/filters?type=structuredLocations&locale=<locale-code> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta.**

```json
{
  "data": {
    "id": "<identifier-for-this-response>",
    "type": "dataFilter",
    "attributes": {
      "filters": [
        {
          "id": "locationId",
          "name": "Locations",
          "value": [
            {
              "id": "<location-id>",
              "countryId": "<country-id>",
              "countryStateId": "<country-state-id>",
              "countryStateCityId": "<country-state-city-id>",
              "country": "<country-name>",
              "state": "<state-name>",
              "city": "<city-name>"
            }
          ]
        }
      ]
    }
  }
}
```

Los filtros de etiqueta de catálogo devuelven un valor de texto único en valor. Los filtros de ubicación estructurados devuelven una lista de objetos de ubicación en valor. Para ubicaciones estructuradas, el ID de filtro es locationId. Utilícelo en la búsqueda como filter.lo.locationId. Los campos countryId, countryStateId y countryStateCityId siguen siendo los mismos en todas las configuraciones regionales. Los campos país, estado y ciudad utilizan la configuración regional solicitada, o bien la configuración regional predeterminada, si se omite dicha configuración.

**Solucionar problemas de esta operación.**

1. **400 Solicitud incorrecta para el tipo** (Propietario: Desarrollador): utilice catalogLabel o structureLocations exactamente como se ha escrito.
2. **Solicitud incorrecta de 400 ubicaciones estructuradas** (Propietario: Administrador): Pida a un administrador que confirme que las ubicaciones estructuradas están habilitadas para la cuenta. Las operaciones de esta guía no cambian la configuración de la cuenta.
3. **Filtros vacíos para catalogLabel** (Propietario: Administrador): confirme que las etiquetas de catálogo existen y son visibles para los alumnos en la configuración de la cuenta.
4. **Los nombres de ubicación no están en el idioma esperado** (Propietario: Desarrollador y, a continuación, administrador): pruebe un código de configuración regional diferente. Confirme que los nombres de ubicación están disponibles en ese idioma para la cuenta.

## Extremo 9

**GET /search**

**Propósito.** Busca el contenido de aprendizaje, las aptitudes, las insignias, los catálogos y las etiquetas del alumno que ha iniciado sesión mediante parámetros de consulta. Utilícelo para páginas de búsqueda simples. Para conjuntos de filtros grandes, use el [Extremo 10](#endpoint-10).

**Acceso.** Contexto del alumno: alumno:read. Contexto del administrador: No admitido.

**Velocidad.** La referencia de API muestra 10 solicitudes por minuto. Trata esto como una etiqueta informativa.

**Incluir.** Compatible. La única relación de un resultado de búsqueda es `model`, por lo que cada ruta de acceso de inclusión debe comenzar con `model`. Separe varios trazados con comas.

**Parámetros.** Para los parámetros de matriz, separe varios valores mediante comas.

| Nombre | Obligatorio | Tipo | Predeterminado | Valores o formato permitidos | Descripción |
| --- | --- | --- | --- | --- | --- |
| incluir | No | cadena | Ninguno | `model` o una ruta de acceso que empiece por `model` | Agrega el recurso coincidente a la matriz incluida. Un valor que no comienza por `model`, como `course`, devuelve HTTP 400 con el título `Model path doesn't exist` |
| page[cursor] | No | cadena | Ninguno | Cursor de un vínculo siguiente anterior | Obtiene la siguiente página de resultados |
| page[limit] | No | entero | 10 | Hasta 10 | Registros por página |
| consulta | No | cadena | Ninguno | Cualquier texto de búsqueda | Buscar texto |
| filter.loTypes | No | matriz | curso | curso, aprendizaje, programa, ayuda de trabajo, certificación, insignia, aptitud, catálogo, etiqueta | Tipos de resultados que se van a devolver |
| filter.catalogIds | No | matriz | Ninguno | ID de catálogo | Limita los resultados a los catálogos enumerados |
| filter.learnerState | No | matriz | Ninguno | inscrito, completado, iniciado, no inscrito | Estados del alumno que devolver |
| filter.snippetTypes | No | matriz | Ninguno | Uno o varios de los siguientes elementos: catalogName, catalogDescription, courseName, courseDescription, courseOverview, courseTag, badgeName, skillName, skillDescription, moduleName, moduleDescription, moduleTag, moduleTag, lpName, lpDescription, lpOverview, jobAidName, jobAidDescription, jobAidTag, certificationName, certificationDescription, certificationOverview, note, discussion, embedLpTag, embedLpDesc, embedLpName, embedLpOverview, certificationTag, lpTag recProductName, recRoleName, loMetadata | Campos en los que buscar |
| sort | No | cadena | relevancia | relevancia, nombre, -nombre, -fecha, clasificación, -rating, efectividad, dateCreated, -dateCreated | Orden de clasificación |
| filter.skillName | No | matriz | Ninguno | Nombres exactos de aptitudes | Limita los resultados a las aptitudes enumeradas |
| filter.skill.level | No | matriz | Ninguno | Nombres de nivel de aptitud exactos | Limita los resultados a los niveles de aptitud enumerados |
| filter.tagName | No | matriz | Ninguno | Nombres de etiquetas exactos | Limita los resultados a las etiquetas enumeradas |
| lenguaje | No | matriz | Ninguno | Códigos de idioma, como en, fr o ja | Idiomas que incluir |
| filter.skill.type | No | cadena | Ninguno | Tipo de aptitud | Limita los resultados de aptitudes a un tipo de aptitud |
| filter.skill.external.all | No | booleano | Ninguno | verdadero o falso | Cuando es verdadero, incluye todas las aptitudes externas |
| filter.duration.range | No | matriz | Ninguno | Rangos como 0-200,300-1200 | Intervalos de duración que incluir |
| filter.loFormat | No | matriz | Ninguno | Actividad, Combinado, Clase, Personalizado, Clase virtual | Formatos de entrega que se deben incluir |
| filter.ignoreHigherOrderLOEnrollment | No | booleano | falso | verdadero o falso | Cuando es True, muestra los cursos que pertenecen a un objeto de aprendizaje de orden superior cuando el alumno se inscribe en ellos |
| filter.ignoreEnhancedLP | No | booleano | verdadero | verdadero o falso | Cuando es false, incluye programas de aprendizaje mejorados |
| filter.priceRange | No | matriz | Ninguno | Rangos como 0-200,300-1200 | Rangos de precios a incluir |
| filter.cityName | No | matriz | Ninguno | Nombres de ciudades exactos | Limita los resultados a las ciudades enumeradas |
| filter.lo.locationId | No | matriz | Ninguno | Una ruta de ubicación con uno, dos o tres niveles: país, país y estado, o país, estado y ciudad | Filtra los objetos de aprendizaje por ubicación. Obtenga los ID de GET /data/filters con el tipo StructuredLocations. Separe los niveles con el carácter de barra vertical. En la dirección URL, codifique la barra vertical como %7C |
| filter.annunciedGroups | No | matriz | Ninguno | ID de grupo de anuncios | Limita los resultados a los grupos enumerados |
| filter.price | No | cadena | Ninguno | gratuito o de pago | Objetos de aprendizaje gratuitos o de pago |
| matchType | No | cadena | frases | phrase_and_match, phrase, match, bool | Coincidencia de las palabras de la consulta. Cuando el modo es advancedSearch, solo se acepta phrase_and_match |
| modo | No | cadena | classicSearch | advancedSearch, classicSearch | Modo de búsqueda. advancedSearch necesita matchType=phrase_and_match. Con el valor matchType predeterminado (frase), la solicitud devuelve HTTP 400 y el mensaje &quot;La búsqueda avanzada no admite el tipo de coincidencia de frase&quot;. Otro valor devuelve HTTP 400 con el título `Field Type incorrect` |
| autoCompleteMode | No | booleano | verdadero | verdadero o falso | Conmutador de modo de autocompletar. En el modo de búsqueda avanzada, el servicio siempre lo establece en true |
| persistSearchHistory | No | booleano | verdadero | verdadero o falso | Guarda la consulta para que pueda proporcionar sugerencias de búsqueda |
| tallo | No | booleano | falso | verdadero o falso | Utiliza derivación de palabras al hacer coincidir |
| highlightResults | No | booleano | verdadero | verdadero o falso | Resalta el texto coincidente en fragmentos |
| sortLanguage | No | matriz | Ninguno | Hasta 4 códigos de idioma | Orden de idioma que se va a usar con la ordenación de nombres |
| filter.creationDate.range | No | matriz | Ninguno | Un rango con un inicio y un final en formato ISO 8601 | Intervalo de fecha de creación |
| filter.excludeAdaptiveLps | No | booleano | Ninguno | verdadero o falso | Cuando es True, excluye los programas de aprendizaje adaptables |
| filter.alternativeCompleteLo.mode | No | cadena | Ninguno | unión, intersección | unión incluye elementos de finalización alternativa con resultados normales. intersección devuelve sólo los elementos de finalización alternativos |
| filter.alternativeCompleteLo.exclude | No | cadena | Ninguno | completado | Estado del alumno que se va a excluir de los resultados de finalización alternativa |

**Ejemplo de solicitud.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/search?query=data%20privacy&filter.loTypes=course,learningProgram&filter.learnerState=notenrolled&sort=name&page[limit]=10 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta.**

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "searchResult",
      "attributes": {
        "modelType": "learningObject",
        "modelSubType": "course",
        "name": "Example course name",
        "description": "Example description",
        "state": "<state>",
        "snippets": []
      },
      "relationships": {
        "model": {
          "data": {"id": "course:77341", "type": "learningObject"}
        }
      }
    }
  ],
  "meta": {
    "formalCount": 1,
    "informalCount": 0
  },
  "links": {
    "self": "<current-request-link>",
    "next": "<next-link-with-page-cursor>"
  }
}
```

El objeto meta incluye formalCount e informalCount cuando el servicio los devuelve. El objeto links contiene self y, cuando puede existir otra página, next. Use el valor de página[cursor] en el siguiente vínculo para cargar la siguiente página. Una página completa puede devolver un vínculo siguiente incluso cuando no queden resultados, así que detenerse cuando una página devuelve una lista de datos vacía o no tiene un vínculo siguiente.

**Solucionar problemas de esta operación.**

1. **Pocos resultados o ninguno** (Propietario: Autor): confirme que el contenido esté publicado y visible para los alumnos. (Propietario: Administrador): confirme el catálogo y la configuración de visibilidad del alumno. (Propietario: Desarrollador): eliminar un filtro cada vez para encontrar el filtro que limita demasiado los resultados.
2. **Solicitud incorrecta de 400 para un valor** (Propietario: Desarrollador): utilice los valores permitidos exactamente como se escribieron, incluidas las mayúsculas y minúsculas, como notenrolled.
3. **La siguiente página se repite o se detiene antes de tiempo** (Propietario: Desarrollador): utilice el vínculo siguiente más reciente. No reutilice un cursor antiguo con una consulta diferente.
4. **Incluir no agrega nada** (Propietario: Desarrollador y, a continuación, administrador): comience sin incluir y, a continuación, agregue una inclusión cada vez. Pida al administrador que confirme que el recurso relacionado está visible para el alumno.
5. **400 con el título La ruta del modelo no existe** (Propietario: Desarrollador): la ruta de acceso include debe comenzar con `model`. Use `include=model`, no un nombre de tipo como `course`.
6. **400 cuando el modo es advancedSearch** (Propietario: Desarrollador): enviar `matchType=phrase_and_match` con `mode=advanceSearch`. El tipo de coincidencia predeterminado se rechaza en este modo.
7. **429 Demasiadas solicitudes** (Propietario: Desarrollador): espere al valor `Retry-After` antes de volver a intentarlo. La velocidad que se muestra en la referencia de API es de 10 solicitudes por minuto y el límite aplicado puede diferir.

## Extremo 10

**POST /search/query**

**Propósito.** Ejecuta la misma búsqueda que [Endpoint 9](#endpoint-9), con el texto y los filtros de búsqueda en un cuerpo JSON. Utilícelo cuando tenga muchos valores de filtro o desee enviar listas de filtros estructuradas.

**Acceso.** Contexto del alumno: alumno:read. Contexto del administrador: No admitido.

**Velocidad.** 20 solicitudes por minuto.

**Incluir.** Compatible. Establezca incluir en la URL.

**Adónde va cada configuración.** Establece include, page[cursor], page[limit] y ordena solo en la URL. El servicio reemplaza los valores de estas cuatro configuraciones del cuerpo por los valores de URL (o los valores predeterminados), por lo que los valores del cuerpo para ellas no tienen efecto. Establezca el texto y los filtros de búsqueda en el cuerpo.

**Parámetros de URL.**

| Nombre | Obligatorio | Tipo | Predeterminado | Descripción |
| --- | --- | --- | --- | --- |
| incluir | No | cadena | Ninguno | Modelos relacionados separados por comas |
| page[cursor] | No | cadena | Ninguno | Cursor de un vínculo siguiente anterior |
| page[limit] | No | entero | 10 | Registros por página. Hasta 10 |
| sort | No | cadena | relevancia | Mismos valores permitidos que en la operación de búsqueda de GET |

**Cuerpo de solicitud (listo para pegar).** El cuerpo es opcional. Es un objeto JSON plano. Reemplace los valores de ejemplo antes de enviar la solicitud.

```json
{
  "query": "data privacy",
  "filter.loTypes": ["course", "learningProgram"],
  "filter.learnerState": ["notenrolled"],
  "filter.loFormat": ["Self Paced", "Virtual Classroom"],
  "language": ["en"],
  "matchType": "phrase_and_match",
  "highlightResults": true
}
```

**Campos de cuerpo.** El cuerpo contiene el texto y los filtros de búsqueda. Coloque cada campo en el nivel superior del objeto JSON, como en el ejemplo. No ajuste los campos de un objeto de datos o atributos, aunque el modelo searchQuery de la referencia de API muestre esa estructura. Los nombres de campo coinciden con los nombres de parámetro del [Extremo 9](#endpoint-9), excepto por las cuatro configuraciones de solo URL anteriores. La referencia de API enumera los filtros de recomendación, disponibilidad y sesión en el modelo de cuerpo sin descripciones, por lo que esta guía no los documenta. Pruebe cada campo que utilice en su cuenta de prueba antes de confiar en él en la producción.

- Buscar texto: consulta
- Tipos y catálogos: filter.loTypes, filter.catalogIds
- Estados del alumno: filter.learnerState
- Campos de búsqueda: filter.snippetTypes
- Aptitudes y etiquetas: filter.skillName, filter.skill.level, filter.skill.type, filter.skill.external.all, filter.tagName
- Idiomas: idioma, sortLanguage
- Duración y precio: filter.duration.range, filter.priceRange, filter.price
- Entrega e inscripción: filter.loFormat, filter.ignoreHigherOrderLOEnrollment, filter.ignoreEnhancedLP, filter.excludeAdaptiveLps
- Ubicación y grupos: filter.cityName, filter.lo.locationId, filter.annunciedGroups
- Fecha de creación: filter.creationDate.range
- Finalización alternativa: filter.alternativeCompleteLo.mode, filter.alternativeCompleteLo.exclude
- Coincidencia y visualización: matchType, stemmed, highlightResults, persistSearchHistory

**Ejemplo de solicitud (URL).**

```http
POST https://learningmanager.adobe.com/primeapi/v2/search/query?page[limit]=10&sort=name HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

A continuación, envíe el cuerpo listo para pegar que se muestra arriba.

**Respuesta.** La respuesta coincide con el [extremo 9](#endpoint-9): un conjunto de datos de resultados de búsqueda, con meta cuentas y un siguiente vínculo cuando haya más resultados.

**Confirmar el resultado.** Compruebe que los resultados coinciden con la consulta y los filtros que ha enviado. En su cuenta de prueba, compare un resultado con la misma búsqueda en la experiencia del alumno.

**Solucionar problemas de esta operación.**

1. **400 Solicitud incorrecta para un valor de cuerpo** (Propietario: Desarrollador): compruebe los valores permitidos para filter.loTypes, filter.learnerState, filter.loFormat y matchType. Corrija el valor antes de volver a enviar la solicitud.
2. **El tamaño de página o la ordenación del cuerpo no se aplica** (Propietario: Desarrollador): mover página[límite], página[cursor], incluir y ordenar a la dirección URL.
3. **Los resultados no reflejan tus filtros** (Propietario: Desarrollador): confirme que el cuerpo es un JSON válido, que los nombres de campo coinciden con la lista anterior y que las matrices utilizan la sintaxis de matrices JSON.
4. **Resultados vacíos** (Propietario: Autor y, a continuación, administrador): siga las mismas comprobaciones que [Endpoint 9](#endpoint-9).
5. **429 Demasiadas solicitudes** (Propietario: Desarrollador): espere antes de volver a intentarlo. El límite es de 20 solicitudes por minuto.

## Extremo 11

**GET /búsqueda/sugerencias**

**Propósito.** Devuelve sugerencias de búsqueda para un cuadro de búsqueda. Utilice learnerHistory para obtener sugerencias basadas en las propias búsquedas del alumno y accountHistory para realizar búsquedas populares en toda la cuenta.

**Acceso.** Contexto del alumno: alumno:read. Contexto del administrador: No admitido.

**Velocidad.** 20 solicitudes por minuto.

**Incluir.** No admitido.

**Parámetros.**

| Nombre | Obligatorio | Tipo | Predeterminado | Valores permitidos | Descripción |
| --- | --- | --- | --- | --- | --- |
| límite | No | entero | 10 | Hasta 10 para accountHistory. La referencia de API muestra hasta 200 recursos para learnerHistory | Número de sugerencias para devolver |
| sugerenciaType | No | cadena | learnerHistory | learnerHistory, accountHistory | Fuente de las sugerencias |
| consulta | No | cadena | Ninguno | Cualquier texto de búsqueda | Texto que coincide. La referencia de la API indica que esto solo funciona con accountHistory |
| lenguaje | No | matriz | Ninguno | Códigos de idioma, como en, fr o ja. Separar varios valores con comas | Idiomas a tener en cuenta |

**Ejemplo de solicitud.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/search/suggestions?suggestionType=accountHistory&query=data%20privacy&limit=10&language=en HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta.** La matriz de datos contiene recursos searchSuggestion. La referencia de API no enumera los nombres de atributo, por lo que debe confirmar los campos en la respuesta de prueba.

**Solucionar problemas de esta operación.**

1. **learnerHistory no devuelve ninguna sugerencia** (Propietario: Desarrollador): compruebe que las llamadas de búsqueda guardan la consulta. Use persistSearchHistory=true, que es el valor predeterminado, en el [extremo 9](#endpoint-9) o el [extremo 10](#endpoint-10). A continuación, realice pruebas con un alumno que haya realizado búsquedas.
2. **accountHistory no devuelve ninguna sugerencia** (Propietario: Administrador): accountHistory utiliza búsquedas populares en toda la cuenta. Confirme que la cuenta tiene actividad de búsqueda y, a continuación, intente una consulta más corta.
3. **400 Solicitud incorrecta para el límite** (Propietario: Desarrollador): use 10 o menos para accountHistory. Utilice 200 o menos para learnerHistory.
4. **El texto de la consulta no tiene efecto** (Propietario: Desarrollador): envíe la sugerenciaType=accountHistory con query. La referencia de API indica que la consulta solo funciona con accountHistory.
5. **401 No Autorizado** (Propietario: Desarrollador y, a continuación, Administrador de integración): siga los pasos sobre token y permisos del [extremo 1](#endpoint-1).
6. **429 Demasiadas solicitudes** (Propietario: Desarrollador): espere antes de volver a intentarlo. El límite es de 20 solicitudes por minuto. Retirar la escritura para que cada pulsación de tecla no envíe una solicitud.

## Extremo 12

**GET /social/search**

**Propósito.** Busca publicaciones y tableros de aprendizaje social del alumno que ha iniciado sesión. Úselo para una página de búsqueda de la comunidad.

**Acceso.** Contexto del alumno: alumno:read. Contexto del administrador: No admitido.

**Velocidad.** 15 solicitudes por minuto.

**Incluir.** Compatible. Separe los valores con comas.

**Parámetros.**

| Nombre | Obligatorio | Tipo | Predeterminado | Valores permitidos | Descripción |
| --- | --- | --- | --- | --- | --- |
| incluir | No | cadena | Ninguno | Nombres de modelos separados por comas | Agrega recursos relacionados a la matriz incluida |
| page[cursor] | No | cadena | Ninguno | Cursor de un vínculo siguiente anterior | Obtiene la siguiente página de resultados |
| page[limit] | No | entero | 10 | Hasta 10 | Registros por página |
| consulta | No | cadena | Ninguno | Cualquier texto de búsqueda | Buscar texto |
| filter.socialTypes | No | matriz | tablero | tablero, publicación | Tipo de resultado social. Enviar un valor por solicitud |
| filter.snippetTypes | No | matriz | Ninguno | La referencia de API no muestra los valores permitidos para esta operación | Campos en los que buscar |
| sort | No | cadena | relevancia | relevancia | Solo está disponible la ordenación de relevancia |
| lenguaje | No | matriz | Ninguno | Códigos de idioma, como en | Idiomas a tener en cuenta |
| restrictedScopeWrite | No | booleano | falso | verdadero o falso | Aplica la búsqueda a los tableros en los que el alumno tiene permiso de escritura, como se describe en la referencia de API |
| boardId | No | cadena | Ninguno | ID de tablero | Limita la búsqueda a un tablero. Solo funciona cuando filter.socialTypes es post |

**Ejemplo de solicitud.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/search?query=onboarding&filter.socialTypes=post&boardId=<board-id>&page[limit]=10 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta.** Los resultados utilizan el tipo searchResult, como en el [extremo 9](#endpoint-9). La referencia de la API no indica qué atributos incluyen los resultados sociales, por lo que debe comprobar los campos de la respuesta de la prueba.

```json
{
  "data": [
    {
      "id": "<board-or-post-id>",
      "type": "searchResult",
      "attributes": {
        "modelType": "board",
        "name": "<board-name>"
      },
      "relationships": {
        "model": {
          "data": {"id": "<board-or-post-id>", "type": "board"}
        }
      }
    }
  ]
}
```

Los valores anteriores son ejemplos.

**Solucionar problemas de esta operación.**

1. **Las publicaciones no aparecen** (Propietario: Desarrollador): confirme que filter.socialTypes es post. Envíe un valor filter.socialTypes por solicitud.
2. **boardId se omite** (Propietario: Desarrollador): boardId solo funciona cuando filter.socialTypes se publica. Quítalo para las búsquedas de tablero.
3. **Falta un tablero o una publicación** (Propietario: Administrador): Compruebe que el alumno tenga acceso al tablero en la configuración de administrador. La referencia de API no describe las reglas de acceso para los tableros.
4. **Resultados inesperados con restrictScopeWrite** (propietario: Administrador): confirme para qué tableros tiene permiso de escritura el alumno. A continuación, pruebe con y sin el parámetro.
5. **Resultados vacíos para una consulta válida** (Propietario: Desarrollador y, a continuación, administrador): quite los filtros de idioma y de fragmento de código y vuelva a agregarlos de uno en uno. Confirme que el contenido del tablero o la publicación esté publicado y visible para el alumno.
6. **401 No Autorizado** (Propietario: Desarrollador y, a continuación, Administrador de integración): siga los pasos sobre token y permisos del [extremo 1](#endpoint-1).
7. **429 Demasiadas solicitudes** (Propietario: Desarrollador): espere antes de volver a intentarlo. El límite es de 15 solicitudes por minuto.

## Extremo 13

**GET /uploadInfo**

**Propósito.** Devuelve información de actualización de contenido. La referencia de la API no define los campos de respuesta, por lo que debe confirmarlos en su cuenta de prueba antes de compilarlos.

**Acceso.** Contexto del alumno: alumno:read. Contexto del administrador: No admitido.

**Velocidad.** 15 solicitudes por minuto.

**Incluir.** No admitido.

**Parámetros.** No hay parámetros de consulta.

**Ejemplo de solicitud.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/uploadInfo HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta.** La respuesta es un objeto vacío o un conjunto de detalles de carga. La referencia de API no define los campos de detalles de carga, por lo que no debe codificarlos de forma rígida.

**Solucionar problemas de esta operación.**

1. **Objeto vacío devuelto** (Propietario: Desarrollador): un objeto vacío es una respuesta válida en la referencia de API. No lo trates como un error por sí mismo. Confirme el comportamiento esperado en su cuenta de prueba antes de confiar en ella.
2. **401 No Autorizado** (Propietario: Desarrollador y, a continuación, Administrador de integración): siga los pasos sobre token y permisos del [extremo 1](#endpoint-1).
3. **429 Demasiadas solicitudes** (Propietario: Desarrollador): espere antes de volver a intentarlo. El límite es de 15 solicitudes por minuto.

## Extremo 14

**GET /uploadSignature**

**Propósito.** Devuelve una firma para el valor to_sign que se envía. Utilícelo cuando su flujo de carga de contenido necesite un valor firmado.

**Acceso.** Contexto del alumno: alumno:read. Contexto del administrador: No admitido.

**Velocidad.** 15 solicitudes por minuto.

**Incluir.** No admitido.

**Parámetros.**

| Nombre | Obligatorio | Tipo | Valores permitidos | Descripción |
| --- | --- | --- | --- | --- |
| to_sign | Sí | cadena | Cualquier cadena | Valor de to_sign que se va a firmar. La referencia de API no describe su formato |
| datetime | Sí | cadena | Cualquier cadena | El valor de fecha y hora de la solicitud. La referencia de API no describe su formato |

**Ejemplo de solicitud.** Codifica ambos valores mediante URL.

```http
GET https://learningmanager.adobe.com/primeapi/v2/uploadSignature?to_sign=<url-encoded-to-sign-value>&datetime=<url-encoded-datetime-value> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta.** El campo Firma se encuentra en el nivel superior de la respuesta. La respuesta no está envuelta en un objeto de datos.

```json
{
  "Signature": "<signature-value>"
}
```

**Solucionar problemas de esta operación.**

1. **400 Solicitud incorrecta** (Propietario: Desarrollador): tanto to_sign como datetime son obligatorios. Compruebe los nombres de los parámetros y codifique ambos valores mediante URL.
2. **Falta la firma en la respuesta** (Propietario: Desarrollador): confirme que la respuesta es el objeto Signature que aparece arriba y que está llamando a la ruta uploadSignature en lugar de uploadInfo.
3. **La carga se rechaza después de usar la firma** (Propietario: Desarrollador): la referencia de API no describe el tiempo que una firma sigue siendo válida ni cómo la comprueba el destino de carga. Solicita una nueva firma para cada intento de carga en lugar de reutilizar uno antiguo.
4. **401 No Autorizado** (Propietario: Desarrollador y, a continuación, Administrador de integración): siga los pasos sobre token y permisos del [extremo 1](#endpoint-1).
5. **429 Demasiadas solicitudes** (Propietario: Desarrollador): espere antes de volver a intentarlo. El límite es de 15 solicitudes por minuto.

## Extremo 15

**GET /elthor/check**

**Propósito.** Comprueba si una versión de la aplicación de escritorio (elthor) es compatible. La respuesta devuelve un valor ok de true o false.

**Acceso.** Contexto del alumno: No admitido. Contexto del administrador: administrador:read.

**Velocidad.** La referencia de API no muestra un límite de velocidad para esta operación.

**Incluir.** No admitido.

**Parámetros.**

| Nombre | Obligatorio | Tipo | Valores permitidos | Descripción |
| --- | --- | --- | --- | --- |
| versión | Sí | cadena | Cuatro números enteros separados por puntos, como 1.0.1.325 | La versión de la aplicación de escritorio que comprobar |

**Ejemplo de solicitud.** Esta operación no tiene cuerpo de solicitud.

```http
GET https://learningmanager.adobe.com/primeapi/v2/elthor/check?version=1.0.1.325 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta.** La respuesta es un objeto plano. No está envuelto en un objeto de datos.

```json
{
  "ok": true
}
```

**Qué significa el resultado.** La referencia de API no define la regla detrás del valor ok. No utilice este resultado como única comprobación de la versión. Confirme el comportamiento esperado con su contacto de ALM antes de confiar en él.

**Solucionar problemas de esta operación.**

1. **400 Solicitud incorrecta** (Propietario: Desarrollador): la versión debe tener exactamente cuatro números enteros separados por puntos, como 1.0.1.325. Quite letras, espacios y prefijos como v.
2. **ok es false para una versión que espera pasar** (Propietario: Desarrollador): confirme que la cadena de versión coincide con la versión de los informes de la aplicación de escritorio. A continuación, confirme el comportamiento esperado con su contacto de ALM, como se describe anteriormente.
3. **401 No Autorizado** (Propietario: Desarrollador y, a continuación, Administrador de integración): esta operación necesita un token de contexto de administrador con admin:read. Siga los pasos sobre token y permisos del [extremo 1](#endpoint-1). Un autor no puede conceder este ámbito.

## Extremo 16

**GET /bulkimport/cansync**

**Propósito.** Comprueba si la ejecución de importación masiva puede aceptar archivos de contenido o metadatos ahora. Llame a esta operación antes de copiar archivos a la carpeta FTP. La referencia de API indica que se copien estos archivos solo después del resultado de éxito.

**Acceso.** Contexto del alumno: No admitido. Contexto del administrador: administrador:write. Esta operación usa una solicitud de GET, pero requiere el ámbito admin:write.

**Velocidad.** La referencia de API no muestra un límite de velocidad para esta operación.

**Incluir.** No admitido.

**Parámetros.**

| Nombre | Obligatorio | Tipo | Valores permitidos | Descripción |
| --- | --- | --- | --- | --- |
| migrationProjectId | No | entero | El ID de su proyecto de migración | Obligatorio cuando hay más de un proyecto de migración de API habilitado en la cuenta o cuando se desea enfocar un proyecto específico |

**Ejemplo de solicitud.** Esta operación no tiene cuerpo de solicitud.

```http
GET https://learningmanager.adobe.com/primeapi/v2/bulkimport/cansync?migrationProjectId=<migration-project-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta.** El resultado lleva un código de resultado y ambos resultados utilizan el formato de error descrito en [Solucionar errores](#troubleshoot-errors).

- **Correcto:** HTTP 200 con el código BULKIMPORT_CAN_SYNC_NOW. Copie los archivos solo después de obtener este resultado.
- **No está listo:** un error con el código BULKIMPORT_ERROR_CANNOT_SYNC y un mensaje detallado que explica la razón.

Lea el código, no solo el estado HTTP. La referencia de API enumera la respuesta correcta como un objeto vacío, por lo que debe utilizar el código para diferenciar los resultados.

**Solucionar problemas de esta operación.**

1. **BULKIMPORT_ERROR_CANNOT_SYNC se devuelve** (Propietario: Desarrollador): lea el mensaje de detalle del motivo. A continuación, solicite a un administrador que confirme que la configuración de la importación en bloque para la cuenta es correcta (Propietario: Administrador). Inténtelo de nuevo cuando el administrador lo confirme.
2. **Se habilitaron varios proyectos de migración de API** (Propietario: Desarrollador): añada migrationProjectId a la solicitud.
3. **Los archivos se copiaron antes del resultado de éxito** (Propietario: Desarrollador): quite los archivos copiados de la carpeta FTP, vuelva a llamar a esta operación y copie los archivos solo después de BULKIMPORT_CAN_SYNC_NOW.
4. **401 No Autorizado** (Propietario: Desarrollador y, a continuación, Administrador de integración): el token necesita el ámbito admin:write. Un token de alumno no funciona en esta operación. Siga los pasos sobre token y permisos del [extremo 1](#endpoint-1).

## Extremo 17

**GET /bulkimport/runStatus**

**Propósito.** Devuelve el estado de una ejecución de importación masiva. Cuando un trabajo tiene un archivo de error, la respuesta incluye un vínculo de descarga temporal.

**Acceso.** Contexto del alumno: No admitido. Contexto del administrador: administrador:write.

**Velocidad.** La referencia de API no muestra un límite de velocidad para esta operación.

**Incluir.** No admitido.

**Parámetros.**

| Nombre | Obligatorio | Tipo | Valores permitidos | Descripción |
| --- | --- | --- | --- | --- |
| migrationProjectId | Sí | entero | El ID de su proyecto de migración | El proyecto de migración de API propietario de la ejecución |
| sprintId | Sí | entero | El ID de sprint para el proyecto de migración | El sprint que contiene la ejecución |
| sprintRunId | Sí | entero | El ID de ejecución del sprint para ese sprint | La ejecución para comprobar |

**Ejemplo de solicitud.** Esta operación no tiene cuerpo de solicitud.

```http
GET https://learningmanager.adobe.com/primeapi/v2/bulkimport/runStatus?migrationProjectId=<migration-project-id>&sprintId=<sprint-id>&sprintRunId=<sprint-run-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta.** Una respuesta correcta tiene el título MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY y un objeto migrationStatusResponse. La referencia de API no define los campos dentro de migrationStatusResponse.

```json
{
  "status": "<status-value>",
  "title": "MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY",
  "migrationStatusResponse": {
    "jobList": [
      {
        "errorCsvLink": "<temporary-download-link>",
        "errorLogLink": "<temporary-download-link>"
      }
    ]
  }
}
```

**Vínculos de descarga.** Los valores errorCsvLink y errorLogLink son vínculos temporales. Expiran 7 días después de generarse la respuesta. Si falta un campo de vínculo o está vacío para un trabajo, la respuesta no tiene ningún vínculo de descarga para ese trabajo.

**Solucionar problemas de esta operación.**

1. **400 Solicitud incorrecta** (Propietario: Desarrollador): se requieren los tres ID. Utilice los ID de proyecto de migración, sprint y sprint que pertenecen a la misma ejecución.
2. **El vínculo de descarga ha caducado o se ha denegado el acceso** (Propietario: Desarrollador): vuelva a llamar a esta operación para obtener un nuevo vínculo. Descargue el archivo rápidamente, ya que los vínculos caducan pasados 7 días.
3. **No hay vínculo de descarga para un trabajo** (Propietario: Desarrollador): compruebe la entrada jobList del trabajo que espera. Un campo de vínculo vacío o que falta significa que la respuesta no tiene ningún vínculo para ese trabajo.
4. **401 No Autorizado** (Propietario: Desarrollador y, a continuación, Administrador de integración): el token necesita el ámbito admin:write. Siga los pasos sobre token y permisos del [extremo 1](#endpoint-1).

## Extremo 18

**POST /bulkimport/startrun**

**Propósito.** Inicia una ejecución de importación masiva. Un orden típico es comprobar los archivos con el [Extremo 16](#endpoint-16), copiar los archivos en la carpeta FTP, iniciar la ejecución aquí y, a continuación, comprobar el progreso con el [Extremo 17](#endpoint-17).

**Acceso.** Contexto del alumno: No admitido. Contexto del administrador: administrador:write.

**Velocidad.** La referencia de API no muestra un límite de velocidad para esta operación.

**Incluir.** No admitido.

**Parámetros.** Todos los parámetros son parámetros de consulta. Esta operación no tiene cuerpo de solicitud.

| Nombre | Obligatorio | Tipo | Predeterminado | Valores permitidos | Descripción |
| --- | --- | --- | --- | --- | --- |
| cuenta bloqueada | No | booleano | falso | verdadero o falso | Se establece en true para bloquear la cuenta cuando se inicia la ejecución. El valor false predeterminado no bloquea la cuenta |
| catalogida | No | entero | -1 | Un ID de catálogo | El catálogo de destino para esta ejecución. El valor predeterminado -1 aparece en la referencia de API |
| migrationProjectId | No | entero | Ninguno | El ID de su proyecto de migración | Obligatorio cuando hay más de un proyecto de migración de API habilitado en la cuenta o cuando se desea iniciar un proyecto específico |

**Ejemplo de solicitud.** Esta operación no tiene cuerpo de solicitud.

```http
POST https://learningmanager.adobe.com/primeapi/v2/bulkimport/startrun?lockaccount=false&migrationProjectId=<migration-project-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Respuesta.** Una respuesta correcta tiene el título BULKIMPORT_RUN_INITIATED_SUCCESSFULLY y un objeto de origen. El objeto migrationInfo contiene detalles de ejecución. La referencia de API no define sus campos.

```json
{
  "status": "<status-value>",
  "title": "BULKIMPORT_RUN_INITIATED_SUCCESSFULLY",
  "source": {
    "info": "Success",
    "migrationInfo": {}
  }
}
```

**Usar una cuenta de prueba.** Iniciar una ejecución cambia el contenido. Si se establece lockaccount en true, también se bloquea la cuenta cuando se inicia la ejecución. Pruebe primero ambas configuraciones en una cuenta de prueba.

**Solucionar problemas de esta operación.**

1. **La ejecución no se inicia** (Propietario: Desarrollador): lea el mensaje de detalle del error. A continuación, llama al [Extremo 16](#endpoint-16) para confirmar que los archivos se pueden sincronizar e inténtalo de nuevo.
2. **Se habilitaron varios proyectos de migración de API** (Propietario: Desarrollador): añada migrationProjectId a la solicitud.
3. **La cuenta se bloquea después de que se inicie la ejecución** (Propietario: Administrador): lockaccount=true bloquea la cuenta cuando se inicia la ejecución. Utilice false a menos que necesite el bloqueo. Pida a un administrador que confirme el estado de bloqueo de la cuenta en la IU de administrador antes de cambiarla.
4. **No se puede ver el progreso de la ejecución** (Propietario: Desarrollador): llame al [extremo 17](#endpoint-17) con los identificadores de ejecución de sprint y sprint para la ejecución. La referencia de API no indica dónde encontrar esos ID, por lo que debe confirmarlos con su administrador (propietario: Administrador).
5. **401 No Autorizado** (Propietario: Desarrollador y, a continuación, Administrador de integración): el token necesita el ámbito admin:write. Siga los pasos sobre token y permisos del [extremo 1](#endpoint-1).

## Solucionar errores

Cada respuesta de error incluye un código de estado HTTP. El cuerpo también puede incluir un nombre de error, un título o un mensaje de detalle. El formato del cuerpo puede variar según la operación, por lo que debe leer todo el cuerpo antes de cambiar la solicitud.

Algunas respuestas correctas también devuelven un código de resultado, como los resultados de importación masiva en el [Extremo 16](#endpoint-16), el [Extremo 17](#endpoint-17) y el [Extremo 18](#endpoint-18). Lea el código junto con el estado.

### Códigos de estado HTTP

| Estado | Qué significa | Por dónde empezar | Propietario |
| --- | --- | --- | --- |
| 200 OK | La solicitud se realizó correctamente. Algunas operaciones también devuelven un título o código de resultado en el cuerpo. | Lea el cuerpo del título o código. | Desarrollador |
| 400 Solicitud incorrecta | Falta un parámetro, valor de ruta o valor de cuerpo, no es válido o no está permitido. Algunas operaciones también devuelven un error con nombre. | Siga los pasos para errores 400 en la sección [Pasos para cualquier solicitud errónea 400](#steps-for-any-400-bad-request). | Desarrollador, Autor o Administrador cuando el error nombre una condición de datos |
| 401 No autorizado | Falta el token, ha caducado o no coincide con la función o el ámbito que necesita la operación. | Siga los pasos para los errores 401 en la sección [Pasos para cualquier 401 no autorizado](#steps-for-any-401-unauthorized). | Desarrollador y, a continuación, Administrador de integración o Administrador |
| 429 Demasiadas solicitudes | Las solicitudes de la operación superan el límite de la referencia de API. | Espere y vuelva a intentarlo a una velocidad menor. | Desarrollador |
| 500 y superior | ALM no pudo completar la solicitud. | Vuelva a intentarlo más tarde. Si el error continúa, póngase en contacto con el soporte de ALM con la hora y el punto final. | Desarrollador y luego soporte de ALM |

### Errores con nombre

Busque el nombre en el cuerpo de la respuesta. Los propietarios de cada nombre se enumeran en los pasos de solución de problemas de la operación.

| Nombre | Estado | Dónde aparece |
| --- | --- | --- |
| INCORRECT_FILTER | 400 | [Extremo 7](#endpoint-7) |
| OBJECT_DOESNT_EXIST | 400 | [Extremo 6](#endpoint-6) |
| ERROR_NOT_ENROLLED | 400 | [Extremo 4](#endpoint-4) |
| ERROR_NOT_COMPLETED | 400 | [Extremo 4](#endpoint-4) |
| ERROR_NOT_ELIGIBLE_FOR_ROLLBACK | 400 | [Extremo 4](#endpoint-4) |
| ERROR_NOT_FOUND | 400 | [Extremo 4](#endpoint-4) |
| ERROR_BAD_REQUEST | 400 | [Extremo 4](#endpoint-4) |
| BULKIMPORT_ERROR_CANNOT_SYNC | Respuesta al error | [Extremo 16](#endpoint-16) |

Los resultados de éxito también utilizan códigos de resultados. Trate estos códigos como si fueran correctos, no como errores.

| Código | Dónde aparece | Significado |
| --- | --- | --- |
| BULKIMPORT_CAN_SYNC_NOW | [Extremo 16](#endpoint-16) | La comprobación se ha superado y la sincronización puede comenzar ahora. Devuelto con HTTP 200. |
| MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY | [Extremo 17](#endpoint-17) | Se devolvió el estado de ejecución. |
| BULKIMPORT_RUN_INITIATED_SUCCESSFULLY | [Extremo 18](#endpoint-18) | Se inició la ejecución. |

### Pasos para cualquier solicitud 400 errónea

1. Lea el nombre del error o el mensaje de detalle en el cuerpo de la respuesta. (Propietario: Desarrollador)
2. Compare la solicitud con la tabla Parámetros de la operación. Compruebe la ortografía de cada nombre, los valores necesarios, los valores permitidos y el tipo de cada valor. (Propietario: Desarrollador)
3. Compruebe los valores de ruta y los ID. Confirme que cada ID es del tipo correcto, que el objeto existe y que pertenece a la cuenta en la que ha iniciado sesión. Confirme que llama al host regional de la cuenta. (Propietario: Desarrollador)
4. Quite los parámetros opcionales y vuelva a llamar a la operación. A continuación, vuelva a añadirlas de una en una para localizar la causa del error. (Propietario: Desarrollador)
5. Si el error asigna un nombre a una condición de datos, como inscripción, finalización o configuración, compruebe dicha condición en la IU del administrador o autor. Utilice el propietario que aparece en los pasos de la operación. Un error de formato o tipo no tiene solución de IU, por lo que debe corregir la solicitud en su lugar. (Propietario: Administrador o autor)
6. Si la solicitud es válida y el error continúa, póngase en contacto con el servicio de asistencia de ALM. Incluya la hora, el punto final, los nombres de los parámetros y el nombre del error o el mensaje de detalle. Olvídate de los tokens y datos personales. (Propietario: Desarrollador)

### Pasos para cualquier 401 no autorizado

1. Confirme que la solicitud incluye un encabezado de autorización con un token de portador y que el token no ha caducado. Nunca pegue tokens en tickets, documentos o registros. (Propietario: Desarrollador)
2. Confirme el host regional. Utilice el host regional de la cuenta para Autorizar y para cada solicitud. (Propietario: Desarrollador)
3. Confirme el contexto de la función. Utilice un token de alumno para las operaciones de alumno y un token de administrador para las operaciones de administrador, como se muestra en la línea de acceso de cada sección. (Propietario: Desarrollador)
4. Confirme los ámbitos. El token debe incluir el ámbito que necesita la operación: alumno:read, alumno:write, administrador:read o administrador:write. Los ámbitos son concesiones de OAuth, no funciones de cuenta, por lo que un autor no puede agregarlos. Pida a un administrador de integración que confirme la subvención. Consulte [Dependencias de configuración de administrador, autor e integración](#admin-author-and-integration-setup-dependencies). (Propietario: Administrador de integración)
5. Confirme la función del usuario. Las operaciones de administración necesitan un usuario con la función de administrador. Un autor no puede invalidar permisos. Pida a un administrador que confirme la función en la IU del administrador. (Propietario: Administrador)
6. Autorice de nuevo con el rol y los ámbitos correctos, ya sea a través de Seleccionar rol y Autorizar en la referencia de la API Swagger o a través de su flujo de OAuth. A continuación, vuelva a llamar a la operación. (Propietario: Desarrollador)
7. Si el error continúa, póngase en contacto con el soporte de ALM con el tiempo, el punto final y el cuerpo de la respuesta. Olvídate de las fichas. (Propietario: Desarrollador, luego soporte de ALM)

## Notas importantes de uso

- **Realizar una prueba antes de cambiar los datos.** Use una cuenta de prueba para operaciones que cambien datos o registren actividad, como `refreshCompletion`, `jobAidDownloaded`, `startrun` y cualquier cambio de administrador.
- **Leer el código de resultado.** Las operaciones de importación en bloque pueden devolver un error o un error en el cuerpo. Lea el código junto con el estado HTTP. Consulte [Solución de errores](#troubleshoot-errors).
- **Comprobar el ámbito para operaciones de GET.** Algunas operaciones de GET necesitan ámbitos de escritura. `GET /bulkimport/cansync` y `GET /bulkimport/runStatus` usan admin:write. Compruebe la línea de acceso en cada sección.
- **Enviar varios valores como una lista separada por comas.** Por ejemplo: curso,aprendizajePrograma. La referencia de API no muestra un formato de parámetro repetido, por lo que debe probar cada filtro de matriz en su cuenta de prueba.
- **Usar el cursor del objeto de vínculos.** Los cursores le permiten desplazarse por un conjunto de resultados. No los almacene como puntos de control para la sincronización. Consulte [Convenciones, paginación, ordenación y límites](#conventions-pagination-sorting-and-limits).
- **Se espera que los vínculos de descarga caduquen.** Los vínculos de descarga devueltos por `GET /bulkimport/runStatus` caducan 7 días después de generarse la respuesta.
- **Mantener los tokens privados.** Envíe tokens solo en el encabezado de autorización. Manténgalos alejados de URL, registros, capturas de pantalla y tickets de asistencia técnica.
- **Respetar los valores de velocidad.** Cada sección de operaciones muestra su valor de solicitudes por minuto. La referencia de API no describe detalladamente cómo funciona la aplicación, por lo que debe añadir retrasos e intentos a la aplicación.
- **Se esperan algunas formas de respuesta diferentes.** La mayoría de las respuestas utilizan el formato JSON:API. La comprobación de la aplicación de escritorio, la firma de carga y las operaciones de importación en bloque devuelven objetos más sencillos y `GET /go` devuelve una redirección. Cada sección muestra los campos.
- **Usar ISO 8601 para las fechas.** Los filtros de fecha y los campos de fecha utilizan el formato ISO 8601 que se muestra en cada sección.
- **Datos de alumno de Protect.** Algunos resultados incluyen datos personales, como direcciones de correo electrónico. Almacena solo lo que tu aplicación necesita.

## Crear flujos de trabajo comunes

Los flujos de trabajo siguientes muestran cómo encajan las operaciones. Pruebe primero cada una de las cuentas de prueba.

### Página de búsqueda del alumno

1. Llama a `GET /search` con la consulta, los filtros, el límite de páginas y el orden que necesita tu página. Use `POST /search/query` si prefiere enviar la misma búsqueda que un cuerpo JSON.
2. Mientras el alumno escribe, llame a `GET /search/suggestions` con el texto escrito. Utilice el parámetro limit para controlar el número de sugerencias.
3. Mostrar la primera página. Para la página siguiente, envíe el valor de page[cursor] desde el objeto links. Detener cuando no se devuelve ningún vínculo siguiente o la lista de datos está vacía.
4. Cuando el alumno cambie la consulta o un filtro, vuelva a empezar sin cursor.
5. Para restaurar la última búsqueda del alumno, almacene los valores de consulta y filtro en la aplicación. No utilice un cursor como punto de restauración.

### Banner de anuncio

1. Llama a `GET /announcements` con la página[límite] en 10 o menos y ordénalo en `-liveDate` para mostrar primero los anuncios más recientes.
2. Muestra la lista en el banner o panel. Para cargar más, aumente la página[offset] por el límite de páginas cada vez.
3. Cuando el alumno seleccione un elemento, llame a `GET /announcements/{id}` con el identificador de la respuesta de la lista.

### Actualización de finalización

1. Inscriba primero al alumno en la instancia del curso o programa de aprendizaje. Esta operación no inscribe al alumno.
2. Llama a `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` con un token de alumno que tiene el ámbito de alumno :write.
3. Una respuesta de éxito tiene un cuerpo vacío. Si la respuesta da nombre a un error, siga los pasos del [Extremo 4](#endpoint-4).
4. Compruebe el estado de finalización del alumno en su cuenta de prueba.

### Descargas de ayudas de trabajo

1. Cuando el alumno descargue realmente una ayuda de trabajo, llama a `POST /jobAid/{jobAidId}/jobAidDownloaded` una vez para obtener dicha descarga. No lo llames para clics que no inicien una descarga.
2. Utilice el ID de ayuda de trabajo cuando ALM la devuelva, incluido el prefijo jobAid.
3. Pruebe la llamada en una cuenta de prueba antes de liberar el cambio.

### Secuencia de importación en bloque (administrador)

1. Llame a `GET /bulkimport/cansync` con un usuario que tenga la función de administrador y un token con el ámbito de administrador :write. Continuar sólo cuando el código de resultado sea BULKIMPORT_CAN_SYNC_NOW.
2. Prepare y copie los archivos de migración como se describe en el proceso de importación antes de iniciar la ejecución.
3. Llamar a `POST /bulkimport/startrun`. El código de resultado BULKIMPORT_RUN_INITIATED_SUCCESSFULLY indica que la ejecución se ha iniciado.
4. Llama a `GET /bulkimport/runStatus` para comprobar el progreso. Lea el estado en cada respuesta y vuelva a comprobarlo después de un retraso.
5. Si la respuesta incluye vínculos a archivos de error, descárguelos en un plazo de 7 días.

### Comprobación de versión de aplicación de escritorio

1. Llame a `GET /elthor/check` con la versión que notifique su aplicación, en el formato que describe el [extremo 15](#endpoint-15).
2. Lea el resultado correcto. La referencia de la API no describe la regla de decisión, por lo que debe confirmarla con la compatibilidad con ALM antes de utilizar el resultado para bloquear a los alumnos o mostrar mensajes.

## Resolver problemas y prepararse para el inicio

Utilice esta lista de comprobación antes de publicar. Cada elemento está vinculado a la sección que lo explica.

- [ ] Confirme que la aplicación utiliza el host regional de la cuenta para la autorización y cada solicitud. Consulte [Autenticación, regiones y seguridad de escritura](#authentication-regions-and-write-safety).
- [ ] Autoriza cada rol con los ámbitos que necesitan sus operaciones. Consulte [Dependencias de configuración de administrador, autor e integración](#admin-author-and-integration-setup-dependencies).
- [ ] Pruebe cada operación que utilice en una cuenta de prueba, incluidos los casos 400 y 401 en [Solucionar errores](#troubleshoot-errors).
- [ ] Probar filtros de búsqueda, opciones de ordenación y paginación con una cuenta de alumno de prueba. Confirme que el bucle del cursor se detiene cuando no se devuelve ningún vínculo siguiente.
- [ ] Pruebe la lista de anuncios y las llamadas de detalles. Confirme que el límite de páginas sea de 10 o menos.
- [ ] Inscribe a un alumno de prueba, llama a `refreshCompletion` y confirma el estado de finalización.
- [ ] Ejecute primero las comprobaciones de importación en bloque, `GET /bulkimport/cansync` y `GET /bulkimport/runStatus`, en una cuenta de prueba. Utilice lockaccount=true en la producción solo con la aprobación de un administrador.
- [ ] Almacena los tokens de forma segura y mantenlos alejados de registros, direcciones URL y tickets.
- [ ] Controle HTTP 429 con un retraso y vuelva a intentarlo. Mantenga cada llamada dentro del valor de solicitudes por minuto en su sección.
- [ ] Confirme que los vínculos de Swagger que utilice apuntan a la región que utiliza su cuenta.

## Preguntas más frecuentes

**¿Por qué no se aplica el límite de páginas en el cuerpo de mi solicitud?**
Los valores de URL reemplazan la página[limit], la página[cursor], incluyen y ordenan los valores en el cuerpo. Si la URL no los incluye, se aplicarán los valores predeterminados: 10 para el límite de páginas y la relevancia para la ordenación. Envíe los valores de la URL.

**¿Se inscribe un alumno en refreshCompletion?**
No. Inscriba primero al alumno. La operación devuelve ERROR_NOT_ENROLLED cuando el alumno no está inscrito.

**¿Por qué la comprobación de cansync devuelve HTTP 200 para el éxito?**
Success utiliza HTTP 200 con el código BULKIMPORT_CAN_SYNC_NOW. Lea el código para diferenciar entre el éxito y el fracaso.

**¿Por qué la referencia de API muestra un objeto vacío para el éxito de la importación en bloque?**
La referencia enumera la respuesta correcta como un objeto vacío. El código de resultado en el cuerpo sigue mostrando el resultado.

**¿Por qué mis vínculos de descarga runStatus dejan de funcionar?**
Los vínculos de descarga caducan 7 días después de generarse la respuesta. Vuelva a llamar a `GET /bulkimport/runStatus` para obtener nuevos vínculos.

**¿Puede un autor llamar a las operaciones del administrador?**
No. Las operaciones de administración necesitan un usuario con la función de administrador y un token con ámbitos de administración. Un autor no puede invalidar permisos.

**¿Por qué mi búsqueda devuelve un vínculo siguiente en una página sin más resultados?**
Una página completa puede incluir un vínculo siguiente aunque no queden resultados. Detener cuando la respuesta no tiene el siguiente vínculo o la lista de datos está vacía.

**¿Por qué el vínculo /go solicita al alumno que inicie sesión?**
El alumno inicia sesión en la cuenta de ALM de la región en la que se abre el vínculo. Si el vínculo se abre en un host regional diferente, utilice el host para la cuenta del alumno.

**¿Por qué la comprobación de la aplicación de escritorio no coincide con lo que esperaba?**
La referencia de API no describe la regla de decisión. Confirme la regla con la compatibilidad con ALM antes de confiar en ella.

## Recursos adicionales

- Referencia de la API Swagger, EE. UU.: [learningmanager.adobe.com](https://learningmanager.adobe.com/docs/primeapi/v2/)
- Referencia de la API Swagger, UE: [learningmanagereu.adobe.com](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- Referencia de la API Swagger, APAC: [learningmanagerapac.adobe.com](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- Referencia de la API Swagger, Francia: [learningmanager.adobe.com](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Manual del desarrollador de Learning Manager](https://experienceleague.adobe.com/es/docs/learning-manager/using/integration/developer-manual)
- Guías relacionadas: Guía del desarrollador de API de insignia de ALM, Guía del desarrollador de API de catálogo de ALM y Guía del desarrollador de API de usuario de ALM.
