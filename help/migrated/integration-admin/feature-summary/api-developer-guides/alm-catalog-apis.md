---
title: 'API de Adobe Learning Manager Catalog: Guía del desarrollador'
description: Ayuda a los alumnos a descubrir un aprendizaje relevante y a conectar tus aplicaciones con catálogos y contenido de ALM.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: catalog
endpoint_count: 7
http_methods:
  - GET
  - POST
source-git-commit: 1d7ceca0f955199c48a1511f3cf96b0f8c34d916
workflow-type: tm+mt
source-wordcount: '17049'
ht-degree: 1%
---

# API del catálogo de Adobe Learning Manager

**URL de solicitud regional:** Los ejemplos de solicitud de esta guía utilizan la región de EE. UU. Confirme la región de su cuenta y utilice las direcciones URL de solicitud regional correspondientes. Los ejemplos se probaron en una cuenta regional de los Estados Unidos y no se probaron por separado en las demás regiones.

**Respuestas y límites aplicables a cada operación de esta guía**

* **Formato de error.** Una respuesta de error de API contiene el estado HTTP, un `title` en inglés y un mensaje `source.info` con los detalles. Se devuelve un campo `code` solo para errores del tipo &quot;el objeto no existe&quot;. Coincidir en el estado y `title`.
* **Errores inesperados.** Un error inesperado del lado del servidor devuelve HTTP 400 con el título `Generic Error. Check your input.`
* **Token de acceso rechazado.** El servicio de autorización rechaza una solicitud con un token de acceso no válido, caducado o de ámbito insuficiente con HTTP 401 y el título `Execution Error` antes de que llegue a la API.
* **Demasiadas solicitudes.** Las tasas de solicitud que se muestran en la referencia de API son etiquetas informativas. Adobe Learning Manager configura la tasa de cumplimiento y puede variar según la cuenta, la aplicación o el usuario. Las operaciones que no tienen una tasa propia pueden compartir un presupuesto de solicitud para cada usuario y método HTTP. Una solicitud que supere el límite se rechaza con HTTP 429 y el cuerpo `{"message":"429 Too many requests"}`, que no sigue el formato de error anterior. La respuesta incluye `Retry-After` (el número de segundos de espera), `x-rate-limit` (la velocidad configurada) y `x-burst` (la ráfaga configurada). Espere `Retry-After` y vuelva a intentarlo más despacio y con una concurrencia menor.

**Nombres de error usados en esta guía.** Si esta guía usa un nombre de error en mayúsculas, busque el `title` coincidente en la respuesta. Algunos errores no tienen texto en inglés y devuelven el nombre en mayúsculas como título (por ejemplo, `FORBIDDEN`).

| Nombre utilizado en esta guía | `title` en la respuesta |
| --- | --- |
| `UNAUTHORIZED_ACCESS` | `Unauthorized Access` (HTTP 401) |
| `OBJECT_DOESNT_EXIST` | `Object doesn't exist` (también devuelto como `code`) |
| `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` |
| `INCORRECT_FIELD_VALUE` | `Incorrect field value` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Ayuda a los alumnos a encontrar el aprendizaje adecuado en las aplicaciones que usan a diario. Las API del catálogo de Adobe Learning Manager le permiten mostrar catálogos, explorar los cursos y programas de aprendizaje disponibles y conectar el contenido de aprendizaje con su portal o aplicaciones empresariales.

Utilice esta guía para preparar catálogos y contenido, elegir acceso de alumno o administrador, recuperar información relacionada con `include` y solucionar problemas de solicitudes. Abarca siete operaciones de catálogo y objeto de aprendizaje, incluida la consulta de objeto de aprendizaje de solo lectura.

**Antes de comenzar:** Confirme que el contenido está publicado, que el catálogo está habilitado y compartido con la audiencia prevista y que la aplicación tiene los permisos requeridos por el extremo.

[Abra la referencia de la API Swagger de la región de su cuenta](#test-in-the-swagger-api-reference).

## Índice

1. [Referencia rápida y matriz de funciones](#quick-reference-and-role-matrix)
2. [Qué representan los catálogos y los objetos de aprendizaje](#what-catalogs-and-learning-objects-represent)
3. [Dependencias de configuración de administrador y autor](#admin-and-author-setup-dependencies)
4. [Autenticación, regiones y límites de uso público](#authentication-regions-and-public-use-boundaries)
5. [Solicitudes, respuestas, ID, paginación y límites](#requests-responses-ids-pagination-and-limits)
6. [Campos de recursos y relaciones](#resource-fields-and-relationships)
7. [Extremo 1: GET/catálogos](#endpoint-1-get-catalogs)
8. [Extremo 2: GET /catalogs/{id}](#endpoint-2-get-catalogsid)
9. [Extremo 3: GET /learningObjects](#endpoint-3-get-learningobjects)
10. [Extremo 4: GET /learningObjects/{id}](#endpoint-4-get-learningobjectsid)
11. [Extremo 5: GET /learningObjects/{id}/relatedLOs](#endpoint-5-get-learningobjectsidrelatedlos)
12. [Extremo 6: GET /learningObjects/isMemberOfVisibleCatalogs](#endpoint-6-get-learningobjectsismemberofvisiblecatalogs)
13. [Extremo 7: POST /learningObjects/query](#endpoint-7-post-learningobjectsquery)
14. [Solucionar errores](#troubleshoot-errors)
15. [Notas importantes de uso](#15-important-usage-notes)
16. [Crear flujos de trabajo comunes](#build-common-workflows)
17. [Resolver problemas y prepararse para el inicio](#resolve-issues-and-prepare-for-launch)
18. [Preguntas más frecuentes](#faq)
19. [Recursos adicionales](#additional-resources)

Para conocer las claves JSON exactas y los pasos de expansión de llamada limpia, consulte [Usar include para recuperar información relacionada](#use-include-to-retrieve-related-information).

## Referencia rápida y matriz de funciones

Todas las rutas siguientes son relativas al host regional seguido de **/primeapi/v2**. En los trazados y nombres de parámetros se distingue entre mayúsculas y minúsculas. Utilice **/catalogs**, no /Catalogs, y **/learningObjects/{id}**, incluida la barra diagonal delante del ID.

| # | Método y trazado | Ámbito del alumno | Ámbito de administración | Propósito | Paginación |
| --- | --- | --- | --- | --- | --- |
| 1 | GET/catálogos | alumno:read | administrador:read | Definiciones de catálogo disponibles en el contexto del llamador | Desplazamiento |
| 2 | GET /catalogs/{id} | alumno:read | administrador:read | Una definición de catálogo, sujeta a visibilidad | Ninguno |
| 3 | GET /learningObjects | alumno:read | administrador:read | Examinar/consultar objetos de aprendizaje; los filtros y los datos difieren según la función | Cursor |
| 4 | GET /learningObjects/{id} | alumno:read | administrador:read | Un objeto de aprendizaje; incluye campos permitidos específicos de la función | Ninguno |
| 5 | GET /learningObjects/{id}/relatedLOs | alumno:read | No admitido | Recommendations, programas de aprendizaje relacionados o alternativas de origen para el alumno actual | Límite superior N, sin paginación del cursor |
| 6 | GET /learningObjects/isMemberOfVisibleCatalogs | alumno:read | No admitido | Comprobación de pertenencia al catálogo por lotes de solo curso | Ninguno; hasta 10 ID solicitados |
| 7 | POST/learningObjects/query | alumno:read | No admitido | Consulta de alumno de solo lectura con filtros en un cuerpo JSON | Cursor |

### Qué diferencias hay entre el administrador y el alumno

| Preocupación | Contexto del alumno | Contexto de administrador |
| --- | --- | --- |
| ¿Perspectiva de quién? | El alumno autenticado; estas rutas no aceptan un userId de destino | Inventario de cuentas administrativas, no una Perspectiva de alumno arbitraria |
| Visibilidad del catálogo | Se aplican las reglas de uso compartido de catálogos y visibilidad del alumno | El acceso administrativo difiere; no se supone que el resultado reproduce la lista de catálogos de un alumno |
| lista LO | Contenido visible para el alumno, contexto de inscripción personal/marcadores y un conjunto más amplio de filtros | Lista administrativa; conjunto de filtros publicados más estrecho |
| Relación de inscripción personal | Presentar en el modelo de alumno cuando corresponda | No está en el modelo de objeto de aprendizaje del administrador |
| duration / creditDuration | Publicado en el modelo de alumno | No publicado en el modelo de objeto de aprendizaje del administrador |
| authorDetails / analysisLaunchUrl / isAlternateComplete | Campos de modelo de solo alumno en la referencia de la API Swagger | No publicado en el modelo de administración |
| adaptiveConfigs | No publicado en el modelo de alumno | Campo de modelo solo para administrador |
| Objetos de aprendizaje relacionados, pertenencia al catálogo visible, consulta de POST | Admitido | No admitido; utilizar el flujo de trabajo de alumno autorizado correctamente, no una supuesta anulación del administrador |

>[!IMPORTANT]
>
>Las funciones de interfaz de usuario de un usuario, los ámbitos concedidos de una aplicación OAuth y la función efectiva utilizada para una solicitud de API están relacionados pero son distintos. Un administrador que utilice un token de contexto de alumno seguirá obteniendo la semántica del alumno. No infiera el contexto de API efectivo únicamente de quién posee la cuenta.

## Qué representan los catálogos y los objetos de aprendizaje

Un **catálogo** es una colección de contenido de aprendizaje administrada administrativamente que se comparte con una audiencia. No se trata de una inscripción de alumnos ni de un curso en sí mismo. Un objeto de aprendizaje puede pertenecer a varios catálogos.

**learningObject** es la representación de recursos públicos compartidos para:

| Public loType | Término típico de IU | Ejemplo de ID público |
| --- | --- | --- |
| curso | Curso | curso:77341 |
| learningProgram | Programa de aprendizaje (ruta de aprendizaje) | learningProgram:9102 |
| certificación | Certificación | certificación:2201 |
| jobAid | Ayuda de trabajo | jobAid:8801 |

La API utiliza el nombre **learningProgram** para programas de aprendizaje (también denominado rutas de aprendizaje en el texto de algunos productos). No lo reemplace por learningPath en ID o filtros. Esta guía utiliza &quot;Programa de aprendizaje&quot; para lo mismo.

### Cuatro cuestiones que no deben confundirse

1. **Abono a catálogo:** ¿hay un curso en un catálogo visible para este alumno?
2. **Visibilidad del objeto de aprendizaje:** ¿puede este llamador recuperar este objeto de aprendizaje?
3. **Requisitos de inscripción:** ¿Puede este alumno inscribirse ahora en una instancia concreta?
4. **Consumo/finalización:** ¿pueden los alumnos iniciar módulos y los han completado?

Una respuesta positiva a la primera cuestión no establece las otras tres. La política de publicación/retirada, los requisitos previos, el tipo de inscripción, los plazos, las licencias, la aprobación, el acceso de pago y la configuración de instancias pueden seguir siendo importantes.

### Estas siete operaciones no configuran catálogos

Utilice la aplicación de administrador o autor, o una API compatible por separado, para crear y configurar catálogos y contenido de aprendizaje. Las siete operaciones aquí leen información de catálogo/contenido; `POST /learningObjects/query` ejecuta una consulta y no crea un objeto de aprendizaje.

## Dependencias de configuración de administrador y autor

### Configuración mínima de un catálogo de alumnos autenticado

1. **Crea el contenido de aprendizaje.** En la aplicación de autor, cree el curso u otro objeto de aprendizaje; añada módulos, nombres/descripciones localizados, aptitudes, etiquetas y configuraciones relevantes.
2. **Publish it.** Guardar un borrador no es publicar. Una API de alumno no es una previsualización de creación ni una exportación de borrador de contenido.
3. **Configurar instancias utilizables.** Compruebe el estado de la instancia, las fechas, los plazos, los límites de licencias, los detalles de la sesión y la política de inscripción. Un curso publicado y una instancia abierta no son conceptos intercambiables.
4. **Cree o seleccione un catálogo.** En la aplicación de administración, abra **Catálogos** y seleccione o cree el catálogo correspondiente.
5. **Agregar el contenido.** En el área **Contenido** del catálogo, agregue los cursos, programas de aprendizaje, certificaciones o ayudas de trabajo relevantes y guárdelos.
6. **Habilitar el catálogo.** Crearlo y añadir contenido no lo habilita por sí solo para los alumnos.
7. **Compártelo con la audiencia prevista.** Use **Compartir internamente** y los grupos de usuarios correspondientes. Confirme la pertenencia real al grupo del alumno de prueba, incluidas las reglas de población de usuarios externos.
8. **Comprobar el catálogo predeterminado.** El catálogo predeterminado creado con la cuenta comparte contenido con los alumnos de forma predeterminada. Si el acceso debe ser selectivo, compruebe también esa vía; restringir solo un catálogo personalizado no es prueba suficiente de que se hayan eliminado todos los accesos alternativos.
9. **Prueba con el contexto autorizado del alumno deseado.** La comparación de una vista de IU de administración con una respuesta de API de alumno no es una prueba de permisos válida.

### Asignación de dependencia de configuración a API

| Propietario de la configuración / área | Qué comprobar | Efecto de API/consecuencia de integración |
| --- | --- | --- |
| Administrador: Catálogos | Abono de contenido, estado Habilitado/Deshabilitado, uso compartido | Cambia el catálogo o conjunto de contenido detectable; la existencia del catálogo por sí sola no es visibilidad |
| Administrador: grupos de usuarios y campos activos | Abono de audiencia actual del alumno | Un ID de catálogo correcto no concede acceso a un alumno fuera de la audiencia compartida |
| Administrador: catálogo predeterminado | Su política de visibilidad y la ruta de acceso alternativa que proporciona | Explica por qué un curso puede seguir estando accesible fuera del catálogo personalizado que ha cambiado |
| Administrador: presentación del catálogo | isListable, isInternallySearchable, imágenes, metadatos localizados | Los indicadores de presentación/listado/búsqueda no son sinónimos de la decisión de autorización completa |
| Autor: publicación/ciclo de vida | Borrador frente a publicado; retiro y reedición | Determina la disponibilidad del alumno y el estado o la actualización de los metadatos devueltos |
| Administrador: **Retirar** configuración | Si los alumnos inscritos conservan el acceso al contenido retirado | No incluya en el código que cada objeto de aprendizaje retirado sea visible para todos o invisible para todos |
| Autor/administrador: tipo de inscripción | Inscripción automática, aprobación del responsable, nominación del responsable, inscripción automática | La visibilidad no autoriza la inscripción automática directa |
| Autor/administrador: configuración de instancias | Fechas límite de inscripción/finalización, licencias, horas de sesión, estado de instancia | Un objeto de aprendizaje visible puede no tener ninguna instancia actualmente inscribible |
| Autor: requisitos previos y pedidos | OAs requisitos previos requeridos; orden de módulos/subobjetos de aprendizaje | Usar objetos de aprendizaje previos y los campos de aplicación; el procesamiento de contenido no renuncia a los requisitos |
| Autor: metadatos localizados | Traducciones auténticas | language y sortLanguage no traducen el contenido que falta |
| Autor: etiquetas, habilidades, créditos | Nombres de etiquetas y aptitudes exactos y asignaciones de nivel | Controla los filtros correspondientes y las relaciones de aptitudes; no se puede deducir una etiqueta ausente del título del curso |
| Administrador: etiquetas de catálogo | Si se muestran las etiquetas de catálogo (**Configuración > General > Mostrar etiquetas de catálogo**) y las etiquetas definidas en **Configuración > Etiquetas de catálogo** | Los filtros de etiquetas pueden fallar cuando la etiqueta no existe o no se utilizan |
| Administrador/autor: criterios de recomendación | Productos/funciones/niveles de recomendación configurados y contenido de aprendizaje adecuado | Los filtros de recomendación y la clasificación de puntuación de recomendación requieren la función o los datos relevantes |
| Administrador: configuración de comercio; Autor: precio | Conector/configuración de Commerce y contenido de pago/gratuito | Los filtros de precio sólo son útiles cuando se configura el contenido comercial; no inferir permisos de pago de la visibilidad |
| Administrador/autor: ubicaciones de clase | Jerarquía de ubicación de cuenta y asignaciones de sesión válidas | Utilizar valores válidos de filtro de ciudad/ubicación; Los identificadores de ubicación son valores jerárquicos, no texto arbitrario |
| Autor/administrador: Programas de aprendizaje | Configuración mejorada/adaptable y objetos de aprendizaje constituyentes | La configuración predeterminada ignoreEnhancedLP omite los programas mejorados; el contenido secundario puede necesitar un programa de aprendizaje principal o gestión de certificaciones |
| Administrador: uso compartido de catálogos externos | Uso compartido aceptado, caducidad, límite de inscripción, configuración de la cuenta de recepción | Un alumno de la cuenta de recepción no puede utilizar automáticamente un catálogo de la cuenta de origen |
| Autor/administrador: distintivos | Insignia adjunta a la instancia de objeto de aprendizaje o nivel de aptitud adecuado | instance.badge es la configuración; las insignias obtenidas son un problema de insignias de usuario independiente |

### El uso compartido externo no es un acceso anónimo

La documentación pública del producto describe el uso compartido de catálogos entre las cuentas de ALM: el administrador receptor acepta el uso compartido. Un catálogo se comparte interna o externamente, no ambos, y el catálogo predeterminado no se puede compartir externamente. El uso compartido puede tener límites de inscripción y una fecha de caducidad. La propiedad, las restricciones de edición y la propagación de actualizaciones difieren según el contenido adquirido. La caducidad o el uso compartido pueden retirar los objetos de aprendizaje adquiridos y bloquear nuevas inscripciones sin que esto implique el mismo comportamiento para los alumnos existentes.

Se devuelven ID de usuario en la cuenta cuyo token realiza la solicitud. En el caso de los catálogos adquiridos, solicite al administrador de la cuenta receptora que confirme el uso compartido, la aceptación y la disponibilidad de contenido. Repetir la lectura correspondiente después de un cambio de configuración; es posible que las cuentas conectadas no se actualicen exactamente al mismo tiempo.

### ¿Qué hace la interfaz de usuario de alumno integrada que estos puntos finales no

La interfaz de usuario de ALM combina catálogos con la configuración de la página de inicio, los datos de inscripción, las recomendaciones, la disponibilidad de instancias y sesiones, el comercio, la construcción de marca y otros servicios. Una lista de API no es una copia serializada de la página completa de la interfaz de usuario. Trate primero las discrepancias entre la interfaz de usuario y la API como una investigación de contexto o configuración, no como un error de registro que falta automáticamente.

## Autenticación, regiones y límites de uso público

Las siete operaciones requieren un token de portador de OAuth válido. Utilice el ámbito menos privilegiado admitido: **learner:read** para experiencias de alumnos y **admin:read** para lecturas administrativas admitidas. El token debe emitirse para la cuenta, el permiso de aplicación y la implementación regional correctos.

### Prueba en la referencia de la API Swagger

Abra la referencia correspondiente a la región que alberga su cuenta de Adobe Learning Manager. Utilice el mismo host regional para las solicitudes de autorización y de API. Si no sabe con seguridad qué región utilizar, pida al administrador que confirme la región de inicio de sesión de su cuenta.

| Región Cuenta | Referencia de API Swagger | Host de API |
| --- | --- | --- |
| US | [Abrir la referencia de la API Swagger de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir la referencia de la API Swagger de la UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir la referencia de API Swagger de APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Abrir la referencia de la API de France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. En **Seleccionar rol**, elija **Alumno** o **Administrador** como se especifica para el extremo. Seleccione **Autorizar** e inicie sesión en la cuenta correspondiente. Al seleccionar un rol en la referencia de API, se cambian los puntos finales mostrados; no concede a la aplicación permisos adicionales.
2. Expanda **catalog** y abra el extremo que desee probar. Introduzca la ruta de acceso y los valores de consulta necesarios. Para los puntos finales que aceptan un cuerpo JSON, pegue el cuerpo del ejemplo en el campo cuerpo de la solicitud después de reemplazar los valores de ejemplo con los detalles de la cuenta de prueba.
3. Seleccione **Probar!** para enviar la solicitud. Puede probar los puntos finales disponibles para su función y cuenta. Compruebe **URL de solicitud**, el valor **Curl** generado y el estado y el cuerpo de la respuesta en la misma página. Confirme que la URL de solicitud utiliza el host regional de su cuenta.
4. Elimine cualquier token de acceso y datos personales de la URL de solicitud, el valor de Curl o la respuesta antes de compartirlos.

`POST /learningObjects/query` recupera datos sin cambiarlos. Pegue el JSON de filtro en el campo de cuerpo e introduzca `include`, ordenando y paginando valores en los campos de consulta.

### Alumnos autenticados, no una fuente de catálogo anónima pública

La referencia limita explícitamente las API de alumno a los flujos de trabajo que implican a un alumno con licencia o registrado completa con un token de usuario válido. No se deben reutilizar tal cual para visitantes anónimos, usuarios sin sesión iniciada ni acceso de usuario compartido. Una guía del desarrollador legible públicamente **not** hace que la API sea legible públicamente sin autenticación.

Mantén los tokens de administración y los secretos de cliente de OAuth fuera del código del navegador, los paquetes de aplicaciones móviles, las URL, los análisis, las capturas de pantalla y los ejemplos. Un proxy back-end no autoriza por sí mismo la republicación de contenido restringido ni el uso de un token de alumno para visitantes no relacionados. Confirme la capacidad del producto compatible no registrado con el Adobe adecuado para ese caso de uso.

### Encabezados

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para la consulta del POST, envíe también:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Las solicitudes de GET no tienen cuerpo de solicitud. Utilice la configuración de OAuth adecuada para su aplicación; al seleccionar Administrador en el selector de funciones de la documentación, se cambia la referencia de la API mostrada, no los privilegios de un token existente.

## Solicitudes, respuestas, ID, paginación y límites

### Identificadores públicos

- Los ID de catálogo son cadenas, normalmente de aspecto numérico, como **123**. Utilice los ID devueltos por la API en lugar de sintetizar alias.
- Los ID de objeto de aprendizaje incluyen su prefijo de tipo público, como **course:77341** o **learningProgram:9102**. Un número de base de datos simple no es un ID de objeto de aprendizaje público.
- El tipo de recurso permanece **learningObject** en las respuestas JSON. No es el curso; el tipo específico está en **attributes.loType**.
- Las instancias de objetos de aprendizaje, la inscripción, el nivel de aptitud y los identificadores de recursos son identificadores independientes. No derive uno de otro ni pase un ID de instancia a un punto final de objeto de aprendizaje.
- Trate cada ID como una cadena y use un generador de URL para codificar los valores de ruta/consulta. Conserve el ID exacto devuelto por el servicio.

### Estructura de recursos JSON:API-style

Las respuestas de catálogo y de GET/consulta de objetos de aprendizaje colocan registros en **datos**. Los campos de negocio escalares están bajo **atributos** y la vinculación de recursos relacionados está bajo **relaciones**. Los recursos incluidos normalmente se colocan en una colección **included** de nivel superior.

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "state": "Published",
      "localizedMetadata": [
        {
          "locale": "en_US",
          "name": "Cloud Security Fundamentals",
          "description": "Core security practices"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_81401",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  }
}
```

Se trata de una respuesta ilustrativa y detallada deliberadamente abreviada, no de una garantía exhaustiva sobre el terreno. Las listas devuelven una matriz en los datos. Las lecturas de un solo registro devuelven un recurso cuando se realizan correctamente. Se deben controlar los atributos/relaciones opcionales que faltan y los valores nulos.

La **excepción:** isMemberOfVisibleCatalogs devuelve un **objeto JSON booleano a identificador directo**, no datos o recursos. No lo inserte en un descodificador de lista JSON:API genérico.

Resolver los registros incluidos por **(tipo, id)**, no solo por posición de matriz o id. Puede incluir recursos relacionados con solicitudes, no columnas escalares adicionales; localizedMetadata es un atributo, no una relación include.

### Paginación por punto final

| Punto final | Solicitud inicial | Continuar | No asuma |
| --- | --- | --- | --- |
| /catalogs | page\[offset]=0 y page\[limit]=10 | Siga el siguiente vínculo proporcionado si existe; de lo contrario, se adelanta el desplazamiento por el tamaño de página solicitado hasta que haya una página de terminal vacía. | Compatibilidad con el cursor; una página es todo el inventario del catálogo |
| GET /learningObjects | Omitir página\[cursor] en la primera solicitud | Utilice el siguiente cursor o vínculo devuelto con la misma función, filtros, inclusiones y ordenación | página\[desplazamiento], un cursor numérico, una instantánea estable o una posición guardada para una sincronización posterior |
| POST/learningObjects/query | Primer POST sin cursor | Repita el POST con las mismas opciones de cuerpo y consulta, agregando la página devuelta\[cursor] | Un vínculo devuelto se puede seguir de forma segura como GET; Los cuerpos del POST no se codifican en los vínculos siguientes |
| /relatedLOs | limit=5 de forma predeterminada | No hay cursor publicado/continuación de desplazamiento | Que meta.count implica que todos los resultados se pueden paginar a través de |
| Operaciones de registro único y suscripción | Sin paginación | No aplicable | Al añadir parámetros de página, se amplía su ámbito |

Una página corta no significa necesariamente que el análisis esté completo: la visibilidad o la carga de recursos pueden reducir los registros devueltos. Prefiera el siguiente cursor/vínculo real. Protéjase contra cursores repetidos, ID duplicados y bucles infinitos. Los cursores son específicos del contexto de la solicitud; no los divida, modifique ni reutilice en funciones ni en filtros modificados.

Para un inventario completo programado, inicie una nueva secuencia de solicitudes en cada ejecución y añada o actualice por (tipo, id). Estas siete operaciones no establecen una secuencia guardada de cambios o fuentes de eliminación. No guarde un cursor de fin de ejecución y describa la siguiente ejecución como una sincronización incremental garantizada.

### Tamaños de página y límites de solicitudes

| Límite | Configuración de referencia publicada / integración conservadora | Notas de uso |
| --- | --- | --- |
| Tamaño de página predeterminado | 10 | Se aplica cuando se omite page\[limit] |
| Tamaño de página con una inclusión no vacía | Usar como máximo 10 | Se rechaza un valor mayor con PAGE\_LIMIT\_OVER\_MAX |
| Tamaño de página sin incluir | El texto de referencia de la API describe un máximo de 10 | Las operaciones de lista y consulta también aceptan hasta 100 cuando include está ausente o vacío. Trate esto como una nota de uso, no como un límite portátil incondicional |
| Lote de ID de catálogo/objeto de aprendizaje | Como máximo 10 | Las lecturas de identificador explícito utilizan una ruta de búsqueda de identificador; la paginación de listas no es una forma de aumentar este límite |
| Lote de ID de abono | Obligatorio; como máximo 10 ID enviados | Las claves de salida se desduplican; el límite cuenta los ID separados por comas enviados, por lo que los duplicados no justifican el envío de una solicitud más grande |
| Cada trazado de inclusión punteado | Máximo de 7 segmentos | El punto máximo es el trazado separado por comas |
| sortLanguage | Como máximo 4 valores | Se rechazan los valores excedentes |
| Expresiones avanzadas de etiquetas y etiquetas | Consulte la consulta del POST | Como máximo 10 filas Y y como máximo 20 alternativas O por fila |
| Recomendaciones relacionadas / Programas de aprendizaje | limitar valores predeterminados a 5 | La API limita estos dos modos de resultados a 10 |

Para ejemplos portátiles, esta guía utiliza **page\[limit]=10**. Cuando una operación permite un tamaño de página de 100, ese tamaño sólo se aplica cuando la solicitud no tiene inclusión. Con include, el máximo es 10 y un valor mayor devuelve PAGE\_LIMIT\_OVER\_MAX (título `Page limit exceeded`). Esta regla está integrada en la API y no varía según la cuenta o la región. Por lo tanto, si se añade include a una solicitud de página grande que funcionaba anteriormente, no es válida. No infiera que una página de 100 registros permite 100 ID.

### Tarifas de solicitud anunciadas

Las velocidades que se indican a continuación son los valores que se muestran en la referencia de API para cada operación y función. Son etiquetas informativas, no los límites aplicados, que Adobe Learning Manager configura y que pueden diferir según la cuenta, la aplicación o el usuario (consulte la nota sobre límites de solicitudes en la parte superior de esta guía). **rpm** significa solicitudes por minuto; **rph** significa solicitudes por hora. Sitúe su integración de forma conservadora y respete HTTP 429.

| Operación | Referencia del alumno | Referencia del administrador |
| --- | --- | --- |
| GET/catálogos | 10 rpm | No se ha publicado ninguna tasa por operación en esta vista |
| GET /catalogs/{id} | 15 rpm | No se ha publicado ninguna tasa por operación en esta vista |
| GET /learningObjects | 70 rpm | 500 rph |
| GET /learningObjects/{id} | 15 rpm | 500 rph |
| GET /learningObjects/{id}/relatedLOs | 15 rpm | No admitido |
| GET /learningObjects/isMemberOfVisibleCatalogs | 15 rpm | No admitido |
| POST/learningObjects/query | 70 rpm | No admitido |

La ausencia de un número publicado no es acceso ilimitado. Las operaciones que no tienen límite propio comparten un presupuesto de solicitud para cada usuario y método HTTP, por lo que las llamadas a diferentes extremos que utilizan el mismo método se tienen en cuenta en el mismo límite. Respetar reintento: después de suministrarlo, y utilizar el retroceso limitado con vibración para la limitación. Evite una llamada de detalle por registro para cada tarjeta cuando los resultados de la lista y las inclusiones específicas sean suficientes.

### Incluir rutas y campos

Los extremos de objetos de aprendizaje aceptan relaciones como **instance**, **skills.skillLevel.skill**, **authors** y **prerrequisitoLO**. Una solicitud de detalles de alumno también puede usar **enrollment**. Valide rutas más profundas en el modelo de recursos relacionado y la función actual.

Ejemplos:

```text
include=instances,skills.skillLevel.skill
include=instances.badge
include=prerequisiteLOs,subLOs
include=enrollment
```

La ruta **loResources** está marcada como obsoleta/inaccesible para las operaciones **consulta de lista y POST** de objetos de aprendizaje; utilizarla, incluso como una ruta anidada como instance.loResources, puede rechazarse. En su lugar, busque el recurso de detalle/instancia adecuado y verifique que la referencia de API include del terminal. No se comprometa a admitir la lista de todos los módulos del curso simplemente porque exista una relación de módulo en otra parte del gráfico.

Las solicitudes de lista/detalle de catálogo publican **ningún parámetro de inclusión**, aunque la lista de campos de catálogo muestre una relación de páginas. No suponga que se acepta una inclusión simplemente porque aparece en el modelo de recursos.

Use `fields[learningObject]=loType,localizedMetadata` cuando necesite los campos seleccionados. Compruebe los nombres de campo en la referencia de la API Swagger y gestione de forma segura los valores adicionales o no disponibles. La selección de campos no cambia los permisos de acceso del llamador.

### Utilizar include para recuperar información relacionada

> **Nota:** Los ejemplos usan identificadores de ejemplo y respuestas abreviadas. Reemplace ID por valores de su cuenta. Los campos disponibles y la información relacionada dependen de los permisos del autor de la llamada y de la configuración de la cuenta.

#### Teclas JSON para leer antes de añadir un include

| Pregunta | Respuesta de un solo recurso | Respuesta de lista |
| --- | --- | --- |
| ¿Dónde está el recurso principal? | **datos** | Cada entrada en **data\[]**; data\[0] es sólo un ejemplo, no el resultado completo |
| ¿Qué clase de recurso es este? | **data.type** | **datos\[índice].tipo** |
| ¿Dónde está su identificación? | **data.id** | **datos\[índice].id** |
| ¿Dónde están los valores de campo ordinarios? | **data.attributes** | **datos\[índice].atributos** |
| ¿Dónde está la vinculación de una relación? | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| ¿Dónde se incluyen plenamente los recursos relacionados? | Nivel superior **incluido\[]** | El mismo nivel superior **incluido\[]**, compartido por todos los registros principales |
| ¿Dónde está el nombre para mostrar de un objeto de aprendizaje? | **data.attributes.localizedMetadata\[].name** | **datos\[índice].attributes.localizedMetadata\[].name** |

Los datos de una relación pueden ser un objeto **{type,id}**, una matriz de dichos objetos o NULL/vacío. Un objeto de vinculación de tipo/ID no es el objeto relacionado completo. Sus atributos completos, cuando se devuelven, se encuentran al hacer coincidir **el tipo y el identificador** incluidos, no al utilizar included\[0]. Un objeto de aprendizaje utiliza relaciones como aptitudes, instancias, autores y subobjetos; localizedMetadata es un atributo, por lo que no se puede expandir con `include`.

#### Empieza con una llamada limpia y luego amplía deliberadamente

1. Llame al extremo admitido **sin include** y confirme el rol/cuenta, el tipo de datos principal, los atributos necesarios y cualquier vinculación de relación devuelta.
2. Si la relación deseada está ausente, no concluya inmediatamente que no existe ningún registro relacionado. Algunas respuestas predeterminadas o parciales omiten la vinculación. Inspect muestra el modelo de recursos en la referencia bajo la **misma función** y confirma que el extremo publica include.
3. Solicite un nombre de relación válido; por ejemplo, include=instance en learningObject. No cambie los filtros, la ordenación, el tamaño de página y la función existentes. Usar **?include=...** cuando no hay parámetros de consulta; use **\&amp;include=...** cuando ya existe una cadena de consulta.
4. Lea el `relationships.<name>.data` del recurso principal. Resuelva cada vinculación en la matriz plana incluida mediante el par **(type,id)** y, a continuación, lea los atributos del recurso coincidente.
5. Inspect muestra las relaciones propias del recurso coincidente o su lista de campos. Extienda la ruta de acceso include original con un punto y el **nombre de relación siguiente**, no su tipo, id. o nombre de atributo.
6. Repite solo la información que realmente necesites. Incluir profundidad de trazado se limita a siete segmentos; una ruta válida sintácticamente sigue sin invalidar los permisos, los datos no disponibles, las restricciones de extremos o la configuración de funciones.

En los ejemplos se enumeran explícitamente las rutas principales junto a las más profundas para facilitar la lectura. No confíe en un supuesto pedido en incluido. Una respuesta compuesta más profunda permanece **plana en el nivel superior incluido**; ALM no tiene que anidar el objeto de aptitud completo dentro del objeto skillLevel completo.

#### Gramática del trazado: sólo nombres de relación

| Incluir valor | Interpretación |
| --- | --- |
| **instancias,autores** | Dos relaciones del mismo nivel desde el objeto de aprendizaje primario |
| **skills.skillLevel.skill** | Siga las aptitudes de objetos de aprendizaje, luego learningObjectSkill.skillLevel y, por último, skillLevel.skill |
| **instance.badge** | Siga las instancias de objeto de aprendizaje y, a continuación, la relación de insignia de cada instancia |
| **data.relations.instance** | Incorrecto: Las claves de contenedor de respuesta JSON no son segmentos de ruta de inclusión |
| **instance.attributes.state** | Incorrecto: state es un atributo para leer después de resolver el objeto relacionado |
| **included.instance** | Incorrecto: incluido es un contenedor de respuesta, no una relación |

Coma significa &quot;también incluir esta ruta separada&quot;. Punto significa &quot;continuar a lo largo de esta cadena de relaciones&quot;.

#### Añadir includes sin cambiar la solicitud

Mantenga los filtros originales, la ordenación y el tamaño de página al agregar `include`. Comience en la primera página cuando cambie las rutas de inclusión y mantenga las mismas rutas mientras lee las páginas restantes.

Para `POST /learningObjects/query`, agregue `include` a la dirección URL. No modifique el método del POST ni el cuerpo del filtro JSON.

#### Los datos que faltan y los no compatibles incluyen

- No se incluye clave en una respuesta limpia es normal. Ninguna vinculación de una respuesta limpia no es una garantía universal de &quot;ninguna relación&quot;.
- Si una relación es explícitamente nula o está vacía, puede que no haya ningún registro asociado en este contexto. Si hay un vínculo válido pero falta el objeto completo, manipularlo como no resuelto en lugar de fingir que existen sus atributos.
- Un modelo con relaciones no prueba por sí mismo **este extremo/rol** admite include. Compruebe primero la tabla de parámetros de punto final.
- No cree puntos finales de seguimiento pluralizando el tipo o dividiendo los identificadores. Utilice únicamente API detalladas documentadas por separado para la familia de recursos devuelta y la función permitida, o un vínculo relacionado compatible. Antes de enviar un token de portador a una dirección URL devuelta, aplique la política de origen y autorización aprobada.
- Los nombres de relación no válidos pueden producir MODEL\_PATH\_DOESNT\_EXIST; las rutas de acceso demasiado profundas pueden producir TOO\_LONG\_MODEL\_PATH. Otras restricciones de extremo pueden fallar como BAD\_REQUEST. Campos de error reales de Inspect en lugar de suponer que cada respuesta tiene una propiedad de error simple.
- Una inclusión puede reducir una página más grande permitida al límite normal de 10 registros. Comience con page\[limit]=10 y mantenga la paginación normal; incluir una colección relacionada no es una prueba de que cada registro relacionado se devuelve sin sus propios límites.
- Se trata de tutoriales con forma de lectura, que no son pruebas de un aprendizaje completado, una credencial ganada, la idoneidad actual o el permiso para exponer los datos públicamente.

#### Mapa de compatibilidad con inclusión de API de catálogo

| Operación | Incluir publicaciones para | Clean call / primera expansión | Ruta más profunda o alternativa útil |
| --- | --- | --- | --- |
| GET/catálogos | Ninguno de los roles | GET /catalogs?page\[limit]=10 | Leer atributos del catálogo; consultar learningObjects con filter.catalogIds para el contenido |
| GET /catalogs/{id} | Ninguno de los roles | GET /catálogos/123 | La relación de páginas de su lista de campos no crea un parámetro de inclusión |
| GET /learningObjects | Alumno y administrador | Añadir include=skills a una lista de permitidos | skills.skillLevel.skill; instance.badge; observar restricciones de lista |
| GET /learningObjects/{id} | Alumno y administrador | Añadir include=instance al detalle de objetos de aprendizaje | instance.badge; skills.skillLevel.skill |
| GET /learningObjects/{id}/relatedLOs | Solo alumno | Añadir include=skills a la lista relacionada | skills.skillLevel.skill, sujeto a visibilidad |
| GET /learningObjects/isMemberOfVisibleCatalogs | Ninguno de los roles | Consulta de ID de curso; mapa booleano directo | No es una lista de recursos JSON:API ni un parámetro de inclusión |
| POST/learningObjects/query | Solo alumno | Agregar inclusión a la dirección URL, no al cuerpo del filtro | skills.skillLevel.skill; mantener el método y filtrar el cuerpo en la continuación |

Los **catálogos** y **localizedMetadata** de un objeto de aprendizaje son atributos, no relaciones que se deben incluir. No envíe include=catalogs ni include=localizedMetadata para solicitar definiciones/traducciones de catálogos. Lea attributes.localizedMetadata y utilice el catálogo documentado por separado para leer cuando se necesiten definiciones de catálogo. El extremo debe admitir include incluso si su modelo contiene algunas relaciones.

#### Ejemplo de catálogo A: lista limpia de objetos de aprendizaje

Este ejemplo es una página de cursos visibles para la función autorizada. Todos los valores son ilustrativos; la salida predeterminada puede ser diferente. El tipo de recurso principal es learningObject, mientras que attributes.loType dice course.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name
```

```json
{
  "data": [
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
      }
    }
  ]
}
```

Lea **data\[index].attributes.localizedMetadata\[]** y seleccione la configuración regional deseada para obtener un nombre para mostrar. No se necesita incluir para leer un atributo que ya está presente. La respuesta abreviada intencionalmente no tiene ninguna vinculación de aptitudes. Compruebe el modelo de objetos de aprendizaje: su relación **skills** está orientada a learningObjectSkill, no a skill directamente.

#### Ejemplo de catálogo B: incluir los registros de etiqueta de aptitud

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=skills
```

```json
{
  "data": [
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
    }
  ],
  "included": [
    {
      "id": "course:77341_410",
      "type": "learningObjectSkill",
      "attributes": {
        "credits": 10
      }
    }
  ]
}
```

La ruta de acceso **data\[0].relations.skills.data\[0]** identifica un registro learningObjectSkill. Match type=learningObjectSkill e id=course:77341_410 in included. Sus **atributos.créditos** describen la contribución del objeto de aprendizaje; no es el nombre de la habilidad. Para encontrar el nivel y la definición de aptitud, siga la relación **skillLevel** de ese recurso y, a continuación, la relación **skill** de skillLevel.

#### Ejemplo de catálogo C: ampliar la definición de nivel y aptitud

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=skills,skills.skillLevel,skills.skillLevel.skill
```

```json
{
  "data": [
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
    }
  ],
  "included": [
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

| De | Vinculación de relaciones | Coincidir con objeto completo | Valor de lectura |
| --- | --- | --- | --- |
| Cada objeto de aprendizaje primario | relations.skills.data\[] | learningObjectSkill, id. coincidente | attributes.credit |
| Cada etiqueta de aptitud coincidente | relations.skillLevel.data | skillLevel, id coincidente | attributes.name / level |
| Cada nivel coincidente | relations.skill.data | aptitud, id coincidente | attributes.name |

No hay ningún objeto de aptitud completo anidado en data\[0].relations.skills.data\[0].skillLevel.skill. Esos elementos de datos son **identificadores** y los objetos completos permanecen planos incluidos.

Repita estos pasos para cada objeto de aprendizaje y cada etiqueta de aptitud vinculada. Si un elemento no está en `included`, mostrar sus detalles como no disponible. No considere un valor que falta como cero créditos o como una aptitud que falta.

#### Otra rama: insignias configuradas en instancias de objetos de aprendizaje

| Iniciar | Primera expansión | Expansión más profunda | Significado |
| --- | --- | --- | --- |
| detalle LO | include=instance | include=instance,instance.badge | Configuración de la instancia y su definición de insignia configurada |
| Detalles del objeto de aprendizaje | include=enrollment | Inspect usa el modelo de inscripción de solo alumno antes de la ampliación | Inscripción personal, no una lista para toda la cuenta |
| Lista/consulta de objetos de aprendizaje | include=skills | include=skills,skills.skillLevel,skills.skillLevel.skill | Etiqueta de aptitud de nivel a aptitud; aún se aplican restricciones de lista |

Las insignias de instancia configuradas no son prueba de que el alumno las haya obtenido. Utilice la insignia de usuario adecuada para los premios obtenidos. El modelo de objeto de aprendizaje de administración no publica la relación de inscripción de solo alumno; no copie la ruta del alumno en una inclusión de administrador simplemente porque la dirección URL tenga el mismo aspecto.

**Importante:** No use `loResources` o `instances.loResources` en la consulta de POST o lista de objetos de aprendizaje. Utilice una solicitud de instancia o detalle compatible cuando se necesite información del módulo y compruebe las relaciones permitidas en la referencia de la API Swagger.

#### Expandir una consulta de POST sin cambiar la forma del cuerpo

La consulta de sólo lectura limpia tiene filtros en un objeto JSON plano y la consulta expandida agrega elementos incluidos en la dirección URL. El siguiente es el formulario expandido; para limpiarlo, quite sólo el parámetro incluir consulta y deje el método o cuerpo sin modificar.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name&include=skills,skills.skillLevel,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "filter.loTypes": [
    "course"
  ],
  "filter.catalogIds": [
    "123"
  ]
}
```

No coloque include dentro de data.attributes ni convierta el cuerpo del filtro en una estructura de respuesta de recursos JSON:API. Mantenga el mismo cuerpo/método, función, ordenación e inclusión al seguir el cursor de consulta de POST devuelto.

## Campos de recursos y relaciones

Las tablas de campos siguientes son una instantánea de los dos modelos de función publicados. **Ambos** significa que el campo está publicado en ambos modelos, no que cada objeto de aprendizaje tenga un valor no nulo. Los valores dependientes de funciones, específicos del tipo de objeto de aprendizaje, ausentes y vacíos son normales.

### Widget

El recurso tiene id. de nivel superior (cadena), tipo (catálogo), atributos y cualquier vinculación de relación devuelta. El vocabulario del estado del catálogo es **Habilitado / Deshabilitado**, a diferencia del vocabulario **Publicado / Caducado** de un objeto de aprendizaje.

| Atributo | Tipo | Significado |
| --- | --- | --- |
| `contentImageUrl` | cadena | Dirección URL de la imagen de contenido del catálogo |
| `dateCreated` | cadena | Fecha de creación del catálogo. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateUpdated` | cadena | Fecha de modificación del catálogo. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `description` | cadena | Descripción del catálogo |
| `imageUrl` | cadena | Dirección URL de miniatura del catálogo |
| `isDefault` | booleano | ¿Es el catálogo predeterminado? |
| `isInternallySearchable` | booleano | ¿Se puede buscar internamente en el catálogo? |
| `isListable` | booleano | ¿Se puede enumerar con fines de visualización? |
| `name` | cadena | Nombre del catálogo |
| `state` | cadena | Estado actual del catálogo. Los valores posibles son Enabled y Disabled |
| `localizedMetadata` | matriz | Matriz de objetos localizationMetadata: metadatos localizados para el catálogo |

El modelo de catálogo también expone una relación de **páginas**. Ninguna de las operaciones de catálogo publica include. Un recurso de catálogo son metadatos, no una lista incrustada de todos los cursos que contiene. Para obtener contenido, consulte **/learningObjects?filter.catalogIds=...** y solicitar los tipos de objeto de aprendizaje deseados de forma explícita.

No trate isListable, isInternallySearchable, isDefault y state como intercambiable. Ninguno por sí solo establece la elegibilidad de inscripción. Prefiera los metadatos localizados que coincidan con su configuración regional de visualización y una reserva de aplicación documentada; el nombre y la descripción del catálogo también están presentes como atributos planos en el modelo publicado.

### Campos de objeto de aprendizaje

Id. de nivel superior es el ID de objeto de aprendizaje con prefijo público; type es learningObject. La tabla cubre la unión de atributos de alumno y administrador en la referencia de la API Swagger. Los objetos anidados tienen su propia lista de campos; los campos no se acoplan en el elemento principal.

| Atributo | Tipo | Función | Descripción |
| --- | --- | --- | --- |
| `adaptiveConfigs` | matriz | Administrador | \[forzado] Matriz de objetos adaptiveConfig: lista plana de reglas adaptables por-(módulo, grupo de usuarios) para el curso. Cada entrada enlaza loResource a un grupo de usuarios con un indicador obligatorio. Solo para administradores. |
| `analysisLaunchUrl` | cadena | Administración | Solo ayuda de trabajo y solo cuando loSubType es AI\_COACH: la URL de reinicio de LTI para ver un análisis de AI Coach generado anteriormente, o una cadena vacía si todavía no existe ninguno |
| `authorDetails` | matriz | Administración | Conjunto de objetos de autor: detalles de los autores del objeto de aprendizaje |
| `authorNames` | matriz | Ambos | Nombres de autor del objeto de aprendizaje. Incluye también autores heredados |
| `bannerUrl` | cadena | Ambos | URL del banner para el objeto de aprendizaje |
| `catalogLabels` | matriz | Ambos | \[forzado] Matriz de objetos catalogLabel: etiquetas de catálogo asociadas al objeto de aprendizaje determinado |
| `catalogs` | matriz | Ambos | \[forzado] Los catálogos a los que pertenece el objeto de aprendizaje |
| `completionDateSameAsApprovalDate` | booleano | Ambos | Si la fecha de finalización es la misma que la fecha de aprobación |
| `creditDuration` | Días | Administración | Duración de crédito del objeto de aprendizaje. Valor numérico sin formato cuya unidad se define en la nomenclatura de cuentas. |
| `dateCreated` | cadena | Ambos | Fecha de creación del objeto de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `datePublished` | cadena | Ambos | Fecha de publicación del objeto de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `dateUpdated` | cadena | Ambos | Fecha modificada del objeto de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `downloadable` | booleano | Ambos | Si el objeto de aprendizaje se puede descargar. |
| `duration` | entero | Administración | Duración del objeto de aprendizaje en segundos. Actualmente, este campo representa la duración total de todos los módulos con ritmo personalizado del curso. |
| `effectiveModifiedDate` | cadena | Ambos | Última fecha cuando se modifica el objeto de aprendizaje. |
| `effectivenessData` | cadena | Ambos | \[forzado] Datos de efectividad del objeto de aprendizaje |
| `effectivenessIndex` | entero | Ambos | Índice de eficacia de un objeto de aprendizaje |
| `enrollmentType` | cadena | Ambos | Tipo de inscripción de un objeto de aprendizaje. Inscripción automática, Nominación de responsable, Aprobación de responsable e Inscripción automática |
| `extensionOverrides` | matriz | Ambos | \[forzado] Matriz de objetos nativeExtension: anulaciones de extensión en el objeto de aprendizaje |
| `externalSkillNames` | matriz | Ambos | Nombres de aptitudes externas asociadas a un objeto de aprendizaje |
| `gracePeriod` | entero | Ambos | Período de gracia de una certificación |
| `gradebookAllModules` | booleano | Ambos | Si el libro de calificaciones se aplica a todos los módulos del curso |
| `gradebookEnabled` | booleano | Ambos | Si el libro de calificaciones está habilitado para el curso |
| `gradebookPassingScore` | entero | Ambos | Puntuación de aprobado configurada para el libro de calificaciones del curso |
| `gradebookVisibleLearner` | booleano | Ambos | Si el libro de calificaciones está visible para los alumnos del curso |
| `hasOptionalLoResources` | booleano | Ambos | Si loResource del objeto de aprendizaje dado tiene algún módulo opcional presente |
| `hasPreview` | booleano | Ambos | Si el objeto de aprendizaje contiene el módulo de vista previa |
| `imageUrl` | cadena | Ambos | URL de miniatura del objeto de aprendizaje |
| `instanceSwitchEnabled` | booleano | Ambos | Si el cambio de instancia está habilitado para la cuenta |
| `isAdaptive` | booleano | Ambos | Si el objeto de aprendizaje es adaptable |
| `isAlternateComplete` | booleano | Administración | Si el objeto de aprendizaje ha sido completado de forma alternativa por otro objeto de aprendizaje |
| `isBookmarked` | booleano | Ambos | Indica si el objeto de aprendizaje está marcado. |
| `isEnhancedLP` | booleano | Ambos | Si el programa de aprendizaje es un programa de aprendizaje mejorado |
| `isExternal` | booleano | Ambos | Si el objeto de aprendizaje es interno o externo |
| `isMqaEnabled` | booleano | Ambos | Si se activan varios intentos de prueba |
| `isPrerequisiteEnforced` | booleano | Ambos | Si el orden de los objetos de aprendizaje de requisitos previos se aplica en un objeto de aprendizaje |
| `isSubLoOrderEnforced` | booleano | Ambos | Si el orden de los subobjetos de aprendizaje se aplica en un objeto de aprendizaje |
| `localizedMetadata` | matriz | Ambos | Matriz de objetos localizationMetadata: todas las cadenas localizadas como nombre, descripción, descripción general |
| `loFormat` | cadena | Ambos | Tipo de entrega del objeto de aprendizaje, por ejemplo, ONLINE/BLENDED/F2F/ACTIVITY/VC |
| `loResourceCompletionCount` | entero | Ambos | Número mínimo de loResources a consumir para completar el curso |
| `loSubType` | cadena | Ambos | Tipo del objeto de aprendizaje, como ONLINE, F2F, BLENDED, VC o basado en ACTIVIDAD |
| `loType` | cadena | Ambos | Tipo del objeto de aprendizaje, como curso, aprendizaje, programa, certificación, ayuda de trabajo |
| `moduleResetEnabled` | booleano | Ambos | Habilitar restablecimiento del progreso del módulo para esta cuenta |
| `modulesMandatory` | booleano | Ambos | módulos obligatorios para una certificación |
| `multienrollmentEnabled` | booleano | Ambos | Si la inscripción múltiple está activada para la cuenta |
| `prequisiteConstraints` | matriz | Ambos | \[forzado] Matriz de objetos prerrequisitoConstraints: si los requisitos previos son opcionales u obligatorios. El nombre del campo de API se escribe prequisiteConstraints |
| `price` | Días | Ambos | Precio de los objetos de aprendizaje |
| `products` | matriz | Ambos | \[OBSOLETO] \[forzado] Matriz de objetos recommendationProduct: productos de recomendación para el objeto de |
| `rating` | objeto | Ambos | objeto de clasificación: clasificación de un objeto de aprendizaje |
| `recurred` | booleano | Ambos | Si una certificación se ha repetido |
| `recurringMonths` | entero | Ambos | Meses recurrentes de una certificación |
| `recurVersion` | entero | Ambos | Versión recurrente de una certificación |
| `retireOn` | cadena | Ambos | Fecha en la que se retiró el objeto de aprendizaje. La fecha está en formato ISO 8601 aaaa-MM-ddTHH:mm:ss.fffZ |
| `roles` | matriz | Ambos | \[OBSOLETO] \[forzado] Matriz de objetos recommendationRole: funciones de recomendación para el objeto de aprendizaje |
| `rootCertificationId` | cadena | Ambos | Este es el identificador de la certificación raíz de la cadena. Este atributo solo se aplica a loType de certificación |
| `sections` | matriz | Ambos | \[forzado] Conjunto de objetos de secciones: secciones de un programa de aprendizaje |
| `showAggregatedResources` | booleano | Ambos | Mostrar recursos de cursos constitutivos agregados al nivel del programa de aprendizaje |
| `state` | cadena | Ambos | Estado actual del objeto de aprendizaje. Los valores posibles son Publicado y Caducado |
| `tags` | matriz | Ambos | Etiquetas asociadas a un objeto de aprendizaje |
| `unenrollmentAllowed` | booleano | Ambos | Si el alumno puede darse de baja por sí mismo |
| `uniqueId` | cadena | Ambos | ID exclusivo asignado a un objeto de aprendizaje por el autor/administrador |
| `whoShouldTake` | matriz | Ambos | Descripción de a quién se aplica el objeto de aprendizaje. Actualmente está limitado a Solo curso |

### Relaciones de objetos de aprendizaje

| Relación | Función | Objetivo / significado publicado |
| --- | --- | --- |
| `alternateCompletions` | Administración | learningObject: OA mediante las cuales se completó alternativamente esta OA. Devuelve sólo el último objeto de aprendizaje de este tipo. |
| `authors` | Ambos | usuario: autores del objeto de aprendizaje |
| `enrollment` | Administración | learningObjectInstanceEnrollment: ID de inscripción principal de este objeto de aprendizaje para el usuario. |
| `instances` | Ambos | \[forzado] learningObjectInstance: instancias asociadas a un objeto de aprendizaje |
| `prerequisiteLOs` | Ambos | \[forzado] learningObject: requisitos previos de un objeto de aprendizaje |
| `recommendationProducts` | Ambos | recommendationProduct: productos de recomendación para el objeto de |
| `recommendationRoles` | Ambos | recommendationRole: funciones de recomendación para el objeto de aprendizaje |
| `skills` | Ambos | learningObjectSkill: aptitudes asociadas a un objeto de aprendizaje. Para un programa de aprendizaje o certificación, ofrece todas las aptitudes de subobjetos de aprendizaje. |
| `subLOs` | Ambos | \[forzado] learningObject: subobjetos de aprendizaje contenidos en este objeto de aprendizaje. |
| `supplementaryLOs` | Ambos | \[forzado] learningObject: contenido de ayuda de trabajo adicional para un objeto de aprendizaje |
| `supplementaryResources` | Ambos | \[forzado] recurso: contenido complementario para un objeto de aprendizaje |

**Notas de interpretación importantes:**

- No hay **atributo de nombre plano en learningObject**. Lea localizedMetadata\[].name. Seleccione la configuración regional deseada y, a continuación, una aplicación/cuenta de reserva; no asuma que la posición de matriz cero siempre coincida con el idioma del alumno.
- `catalogLabels` describe etiquetas, mientras que `catalogs` describe información de pertenencia al catálogo. Tampoco hay razón para agregar `include=catalogs`. Recupere definiciones de catálogo a través del extremo de catálogo compatible cuando necesite sus detalles.
- La duración es de segundos y se describe actualmente como la duración combinada del módulo con ritmo personalizado. No es una duración de reloj de pared garantizada para el aprendizaje en aula/mixto. creditDuration tiene una unidad de nomenclatura definida en la cuenta; no lo etiquete como segundos sin comprobar esa configuración.
- la inscripción es la relación de inscripción principal del alumno, no una lista que abarca toda la organización y no un historial de inscripción completo de varias instancias. Para los flujos de trabajo de inscripción múltiple, consulte las API de instancia/inscripción independientes.
- isExternal en un objeto de aprendizaje se refiere a la naturaleza externa del objeto de aprendizaje; no es la clasificación de usuario interno/externo del alumno.
- El nombre del campo publicado es **prequisiteConstraints**, que se escribe en la API. Manténgalo exactamente como se publicó y no cambie su nombre a RequirementsConstraints en su propio código.
- La referencia marca varios atributos/relaciones **\[forzado]**. Un campo obligatorio se deja fuera de la respuesta a menos que se solicite con el parámetro de consulta `enforcedFields`, por ejemplo `enforcedFields[learningObject]=catalogLabels` (una lista separada por comas de nombres de campo para un tipo de recurso). Algunos campos etiquetados se devuelven sin que se les solicite, por lo que debe tratarlos como opcionales. No se debe inferir que cada relación a la que se hace referencia tiene siempre incluido un objeto completo o que cada matriz está llena. Analiza defensivamente.
- los productos y funciones se marcan como obsoletos en la referencia. Elija las relaciones recommendationProducts y recommendationRoles para las nuevas integraciones.
- Los campos del libro de calificaciones describen la configuración del curso. Un campo habilitado de libro de calificaciones visible no es un informe de calificaciones de alumno; la visualización del alumno también depende de la configuración de visibilidad de cursos y cuentas.
- extensionLas anulaciones y las direcciones URL relacionadas con el inicio dependen de las funciones. No ejecute texto o HTML arbitrario devuelto como código ni considere una URL de inicio almacenada como una URL pública permanente.

### Recursos de apoyo utilizados en los ejemplos

| Recurso | Atributos/relaciones clave | Por qué es importante |
| --- | --- | --- |
| learningObjectInstance | startDate, enrollmentDeadline, completedDeadline, unenrollmentDeadline, seatLimit, state, timeZoneCode, locale, localizedMetadata; badge, learningObject, loResources, subLoInstances | Una definición de curso no contiene todos los detalles de sesión o instancia procesables |
| learningObjectSkill | créditos, learningObjectId, tipo; skillLevel | Vínculo entre un objeto de aprendizaje y su nivel de aptitud acreditado |
| skillLevel | nombre, nivel, maxCredits; habilidad, insignia | Permite resolver nombres/niveles de aptitudes e insignias de aptitudes configuradas |
| skill | Se ha alcanzado la definición de aptitud mediante skills.skillLevel.skill | El filtrado de aptitudes utiliza valores configurados, no palabras clave de título del curso inferidas |
| interfaz | Usuario de autor al que se ha llegado a través de autores | Los nombres de autor y los registros de usuario no tienen por qué ser idénticos a todas las representaciones de autor externas o heredadas |
| learningObjectInstanceEnrollment | Inscripción de alumnos/representación del progreso | Separar el recurso del objeto de aprendizaje; publicado aquí solo en el contexto de relación de objeto de aprendizaje |
| insignia | Definición de insignia configurada alcanzada a través de una instancia o un nivel de aptitud | La configuración no es la prueba de que el alumno actual la haya obtenido |
| catalogLabel | nombre, descripción, obligatorio, valores, catalogLabelValueIds | Las definiciones/valores de etiqueta son distintos de la pertenencia al catálogo |

## Extremo 1: GET/catálogos

**Propósito:** Enumerar definiciones de catálogo. **Funciones:** alumno:read y administrador:read. **Devuelve:** matriz de datos de recursos de catálogo. **include:** no publicado. **Cuerpo de solicitud:** ninguno.

### Parámetros

| Parámetro | Tipo | Obligatorio / predeterminado | Función | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `page[offset]` | entero | Opcional; `0` | Ambos | Índice inicial de los registros que se mostrarán en la página |
| `page[limit]` | entero | Opcional; `10` | Ambos | Número máximo de registros que se mostrarán por página. La referencia de API establece un máximo de 10; se pueden aceptar páginas más grandes (hasta 100) cuando no se usa `include` |
| `sort` | cadena | Opcional; `"name"` | Ambos | Tipo de ordenación que se aplicará a los resultados. Permitido: `name`, `-name`, `dateCreated`, `-dateCreated`, `dateUpdated`, `-dateUpdated` |
| `ids` | matriz | Opcional | Ambos | ID de los catálogos para los que se solicitan datos. Máximo de 10 ID |

La descripción de ordenación genérica menciona puntuaciones de recomendación, pero la ordenación de catálogos está restringida a los valores permitidos por el catálogo real anteriores. No envíe -recommendationScore aquí.

### Alumno frente a administrador

Las solicitudes de los alumnos se cruzan con catálogos visibles para ese alumno; ids no omitirá esta comprobación. Las solicitudes administrativas utilizan el contexto administrativo y pueden diferir de los resultados del alumno. No describa este extremo como una lista de catálogos de toda la cuenta sin restricciones para cada token. El estado Desactivado de un catálogo o los indicadores de presentación no se deben confundir con el resultado de permisos de un alumno.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme el estado del catálogo, el contenido y el uso compartido internamente para el grupo del alumno.
3. Pida al autor que compruebe la publicación solo cuando el problema se refiera al contenido del catálogo.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs?page[offset]=0&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs?ids=123,124&sort=-dateUpdated
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Respuesta ilustrativa

```json
{
  "data": [
    {
      "id": "123",
      "type": "catalog",
      "attributes": {
        "name": "Engineering Learning",
        "description": "Engineering courses and paths",
        "state": "Enabled",
        "isDefault": false,
        "isListable": true,
        "isInternallySearchable": true,
        "dateCreated": "2026-10-01T10:00:00.000Z",
        "dateUpdated": "2026-11-10T09:00:00.000Z"
      }
    }
  ]
}
```

Esta respuesta abreviada omite los campos opcionales y los metadatos de paginación. Un alumno que no tenga catálogos visibles coincidentes puede recibir una lista de resultados correcta vacía. Los filtros por lotes pueden devolver menos registros de los solicitados; compare los ID devueltos con los ID solicitados, en lugar de asumir la correspondencia posicional.

### Solicitudes y advertencias incorrectas

Utilice una ordenación admitida, valores de página no negativos y no más de 10 ID. Un valor `sort` fuera de la lista permitida devuelve `FIELD_TYPE_INCORRECT`. Comience con `page[limit]=10`, especialmente al agregar `include`. Siga las instrucciones de paginación del extremo para recuperar resultados adicionales.

## Extremo 2: Recuperar metadatos de un catálogo.

**GET /catálogos/{id}**

**Propósito:** Recuperar metadatos de un catálogo. **Funciones:** alumno:read y administrador:read. **Devuelve:** un recurso de catálogo en los datos. **include/pagination/sort/body:** no publicado para esta operación.

| Parámetro | Ubicación | Tipo | Obligatorio | Significado |
| --- | --- | --- | --- | --- |
| id | Trazado | Cadena | Sí | ID de catálogo obtenido de la API |

Tanto el alumno como el administrador pueden recuperar detalles del catálogo. El acceso de alumno sigue las reglas de uso compartido del catálogo. Conocer un ID de catálogo no concede acceso a dicho catálogo.

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs/123
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

La solicitud de administrador usa la misma ruta y un token de administrador :read. Correcto devuelve el mismo modelo de catálogo, pero el contexto de acceso puede ser diferente.

**Advertencia de error:** no promete un 404 uniforme para un catálogo desconocido o inaccesible. Para un alumno, un catálogo invisible o desconocido devuelve HTTP 400 con un error genérico como `ERROR_INTERNAL` o `ERROR_OTHER`. La condición no es temporal, por lo que debe corregir el ID o el uso compartido del catálogo en lugar de volver a intentar la misma solicitud. Una solicitud de detalle de administrador normal para un catálogo que falta devuelve HTTP 400 `OBJECT_DOESNT_EXIST` con el título `Object doesn't exist`. Un error de visibilidad del alumno utiliza HTTP 400 `ERROR_INTERNAL` con título `An internal error occurred`; se trata de condiciones diferentes. Manejar datos no autorizados (401), datos mal formados, datos inaccesibles/faltantes, y fallas genéricas claramente cuando la respuesta proporciona suficiente información. Prefiera la detección a través de la lista /catalogs del alumno en lugar de sondear los ID.

Para mostrar el contenido que pertenece a este catálogo, utilice /learningObjects con filter.catalogIds; esta llamada de detalle no incrusta todos los objetos de aprendizaje.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme el catálogo y su público previsto.
3. Utilice un identificador devuelto por la lista de catálogos de esa función; no amplíe el uso compartido para corregir un id. supuesto.

## Extremo 3: GET /learningObjects

**Propósito:** objetos de aprendizaje de lista/consulta. **Funciones:** alumno:read y administrador:read, con filtros y resultados materialmente diferentes. **Devuelve:** matriz de datos de recursos learningObject, recursos opcionales incluidos y paginación/meta donde se proporcionan. **Tipo de objeto de aprendizaje predeterminado:** solo curso. **Cuerpo:** ninguno.

### Matriz de parámetros de consulta publicada completa

| Parámetro | Tipo | Obligatorio / predeterminado | Función | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | cadena | Opcional | Ambos | Recursos relacionados adicionales para devolver con cada objeto de aprendizaje (consulte [Usar include para recuperar información relacionada](#use-include-to-retrieve-related-information)) |
| `page[cursor]` | cadena | Opcional | Ambos | Cursor devuelto por la página anterior, utilizado para continuar con la misma solicitud |
| `page[limit]` | entero | Opcional; `10` | Ambos | Número máximo de registros que se mostrarán por página. La referencia de API establece un máximo de 10; se pueden aceptar páginas más grandes (hasta 100) cuando no se usa `include` |
| `filter.loTypes` | matriz | Opcional; `"course"` | Ambos | Filtro basado en el tipo de objeto de aprendizaje. Permitido: `course`, `learningProgram`, `jobAid`, `certification` |
| `filter.catalogIds` | matriz | Opcional | Ambos | ID de catálogo para filtrar el resultado |
| `filter.learnerState` | matriz | Opcional | Administración | Filtra en función del estado del alumno. Permitido: `enrolled`, `completed`, `started`, `notenrolled` |
| `filter.bookmarks` | booleano | Opcional | Ambos | Si filtrar en función de marcadores. No hay ningún otro filtro o campo aplicable al elegir este, excepto `page[limit]`, `page[cursor]` y `include` |
| `sort` | cadena | Opcional; `"name"` | Ambos | Tipo de ordenación que se aplicará a los resultados. Alumno: `name`, `date`, `dateCreated`, `dateEnrolled`, `-name`, `-date`, `dueDate`, `-dateCreated`, `-dateEnrolled`, `effectiveness`, `rating`, `-rating`, `-recommendationScore`; Administrador: `name`, `date`, `-name`, `-date`, `dueDate`, `effectiveness`, `rating`, `-rating` |
| `filter.cityName` | matriz | Opcional | Administración | Nombre exacto de la ciudad para filtrar resultados |
| `filter.lo.locationId` | matriz | Opcional | Administración | Filtrar objetos de aprendizaje por id. de ubicación (configuración regional predeterminada de la cuenta). Acepta uno o más valores de ruta jerárquica: sólo país, país\|estado o país\|estado\|ciudad. Los identificadores son devueltos por /data/filters?type=structureLocations. |
| `filter.announcedGroups` | matriz | Opcional | Administración | ID de grupo de anuncios para filtrar resultados |
| `filter.skillName` | matriz | Opcional | Administración | Nombre exacto de la aptitud para filtrar resultados |
| `filter.skill.level` | matriz | Opcional | Administración | Niveles exactos de aptitudes para filtrar resultados |
| `filter.tagName` | matriz | Opcional | Administración | Nombre exacto de la etiqueta para filtrar resultados |
| `language` | matriz | Opcional | Administración | Idiomas a considerar, por ejemplo en, fr, ja |
| `ids` | matriz | Opcional | Ambos | ID de objeto de aprendizaje para los que se solicitan datos. `page[limit]` y `page[offset]` no se respetan cuando se proporciona este campo. Máximo de 10 ID |
| `filter.duration.range` | matriz | Opcional | Administración | Intervalos de duración separados por comas, por ejemplo `filter.duration.range=0-200,300-1200` |
| `filter.priceRange` | matriz | Opcional | Administración | Rangos de precios separados por comas, por ejemplo `filter.priceRange=0-200,300-1200` |
| `filter.price` | cadena | Opcional | Administración | Establece `filter.price=paid` para obtener solo objetos de aprendizaje de pago, o `filter.price=free` para obtener objetos de aprendizaje gratuitos. Permitido: `free`, `paid` |
| `filter.loFormat` | matriz | Opcional | Administración | Uno o varios tipos de entrega para aplicar como filtro. Permitido: `Activity`, `Blended`, `Classroom`, `Self Paced`, `Virtual Classroom` |
| `filter.jobAidType` | cadena | Opcional | Administración | Filtrar objetos de aprendizaje por tipo de ayuda de trabajo (solo se aplica al filtrar ayudas de trabajo). Permitido: `AI_COACH` |
| `filter.ignoreHigherOrderLOEnrollment` | booleano | Opcional | Administración | Establezca `filter.ignoreHigherOrderLOEnrollment=true` para mostrar los cursos que forman parte de un objeto de aprendizaje de orden superior en el que está inscrito el alumno. El valor predeterminado es false: Los cursos que forman parte de un objeto de aprendizaje de orden superior en los que el alumno no está inscrito no se muestran en la lista. |
| `filter.ignoreEnhancedLP` | booleano | Opcional; `true` | Ambos | Establecer `filter.ignoreEnhancedLP=false` para mostrar programas de aprendizaje mejorados; el valor predeterminado es true |
| `sortLanguage` | matriz | Opcional | Ambos | El orden en el que los resultados de la búsqueda deben ordenarse por idioma. Se utiliza con parámetros de ordenación como el nombre. Se pueden pasar un máximo de 4 valores |
| `filter.creationDate.range` | matriz | Opcional | Ambos | Filtro de intervalo de tiempo CreationDate. Solo se puede pasar un intervalo de tiempo, como una matriz [startTime, endTime]; tanto la hora de inicio como la de finalización deben estar en formato ISO 8601 |
| `filter.excludeAdaptiveLps` | booleano | Opcional | Ambos | Excluir programas de aprendizaje adaptables de los resultados de búsqueda |
| `filter.alternateCompleteLo.mode` | cadena | Opcional | Ambos | Filtre los objetos de aprendizaje en función del estado de finalización alternativo. Permitido: `union` (incluir objetos de aprendizaje completos alternativos junto con resultados normales), `intersection` (devolver solo objetos de aprendizaje completos alternativos) |
| `filter.alternateCompleteLo.exclude` | cadena | Opcional | Ambos | Excluir estados de alumno de resultados de finalización alternativos. Solo se aplica cuando `filter.alternateCompleteLo.mode` está establecido. Permitido: `completed` |

Los valores de consulta de matriz normalmente están separados por comas. Utilizar un codificador de URL; no envíe un literal de matriz JSON en id. La consulta de POST utiliza matrices JSON reales en su lugar.

### Elegir un orden de clasificación

| Ordenar | Administración | Administrador |
| --- | --- | --- |
| name / -name | Admitido; el comportamiento localized name puede utilizar sortLanguage | Publicado/admitido; no asuma el comportamiento de clasificación de idioma del alumno |
| date / -date | Alias de ordenación por fechas publicados | Ordena por fecha de última actualización; no sustituya el token de ordenación literal dateUpdated, que no está en los valores permitidos de la lista LO |
| dateCreated / -dateCreated | Publicado; se rechaza cuando jobAid se incluye en loTypes | No está en la ordenación de administración de valores permitidos |
| dueDate | Requiere un subconjunto explícito de estado de alumno de inscrito/iniciado/completado | Aparece en la referencia de API, pero no es compatible con administradores; la respuesta informa SORT\_FIELD\_NOT\_SUPPORTED en sus metadatos, por lo que no es un pedido de fecha de vencimiento de administrador utilizable |
| dateEnrolled / -dateEnrolled | Requiere un subconjunto explícito de estado de alumno de inscrito/iniciado/completado | No está en la ordenación de administración de valores permitidos |
| eficacia | Publicado | Publicado |
| rating / -rating | Publicado | Publicado |
| -recommendationScore | Solo el alumno; datos/características de recomendación pertinentes requeridos | No publicado |

No agregue un signo menos a cada ordenación por convención: **-dueDate** y **-effectiveness** no se muestran. Para las clasificaciones de fecha de vencimiento o fecha de inscripción, no es suficiente omitir learnerState; el conjunto de estados implícitos incluye notenrolled y puede activar INCORRECT\_FIELD\_VALUE. Utilice filter.learnerState=enrolled,started,completed. Un valor de ordenación fuera de la lista de permitidos devuelve FIELD\_TYPE\_INCORRECT.

### Advertencias de filtrado específicas de funciones

- La búsqueda de alumnos respeta la visibilidad del alumno. No expone todo el contenido de la cuenta simplemente porque se proporciona filter.catalogIds o ids.
- Los filtros orientados al alumno se **omiten, no se rechazan**, en las solicitudes de lista de objetos de aprendizaje del administrador. Para un token de administrador, `filter.tagName`, `filter.skillName`, `filter.learnerState`, `filter.cityName`, `filter.priceRange`, `filter.duration.range`, `filter.loFormat` y `language` no restringen el resultado, por lo que una exportación que depende de ellos vuelve sin filtrar con HTTP 200. Solo entran en vigor los parámetros de administrador de la tabla de funciones, como `filter.loTypes`, `filter.catalogIds`, `ids`, `sort` y paginación. Aplique los demás filtros a los registros devueltos en la aplicación. Algunos valores no válidos se siguen rechazando con HTTP 400 aunque el filtro no tenga ningún efecto: `filter.learnerState`, `filter.loFormat` o `filter.price` no válidos (título `Field Type incorrect`) y `filter.duration.range` con formato incorrecto (mensaje &quot;Intervalo no válido&quot;). Se acepta y se omite un valor `filter.tagName`, `filter.skillName`, `filter.cityName`, `filter.priceRange` o `language` mal formado.
- **Importante:** No confíes en `sortLanguage`, `filter.creationDate.range`, `filter.excludeAdaptiveLps` o `filter.alternateCompleteLo.mode` / `filter.alternateCompleteLo.exclude` para reducir los resultados de la lista de objetos de aprendizaje del administrador. Utilice los filtros de administrador compatibles o filtre los resultados autorizados en la aplicación. Quita estas opciones de las solicitudes de administrador cuando no son necesarias, porque los valores no válidos (por ejemplo, un `filter.creationDate.range` con formato incorrecto o más de cuatro valores `sortLanguage`) se siguen rechazando con HTTP 400 aunque la opción no tenga efecto.
- filter.ignoreEnhancedLP se establece de forma predeterminada en true y se aplica a ambas funciones. Para solicitar programas de aprendizaje mejorados, envíe filter.loTypes=learningProgram y filter.ignoreEnhancedLP=false. Esto sigue sin anular los permisos de la cuenta ni la disponibilidad de las funciones.
- filter.ignoreHigherOrderLOEnrollment es un control de búsqueda de alumnos para los cursos constituyentes. Si faltan cursos incrustados en un programa de aprendizaje principal o un objeto de aprendizaje de certificación, inspeccione la situación de inscripción principal y esta configuración; no lo trate como un permiso de acceso.
- filter.bookmarks=true selecciona una ruta de marcador personal independiente y no se limita a una función. No lo combine con otros filtros. La API rechaza combinaciones con catálogo, estado del alumno, aptitudes, etiquetas, idioma, ID, duración, precio, tipo de entrega, programa de aprendizaje principal o inscripción de certificación, y filtros de exclusión adaptativa (`INCORRECT_FIELD_VALUE`). Otros parámetros, como `filter.loTypes`, `sort` y `filter.ignoreEnhancedLP`, se omiten silenciosamente en lugar de rechazarse. El cursor de esta ruta es un número y una página puede ser corta o estar vacía, por lo que debe continuar hasta que no se devuelva ningún cursor. El texto page\_offset de la descripción pública es genérico; esta operación publica la página\[cursor].
- ids selecciona una ruta de búsqueda directa. No es una forma de pedir una intersección de búsqueda filtrada; se omiten varios filtros de búsqueda o rutas de ordenación. Obtenga un máximo de 10 ID conocidos y, a continuación, compruebe los ID y los errores devueltos. No suponga que el orden de respuesta es igual al orden de entrada. En el caso de un alumno, los ID desconocidos o con un formato incorrecto se omiten silenciosamente del resultado en lugar de notificarse. Para un administrador, los ID no se comprueban en relación con la visibilidad del alumno y no se devuelve ningún cursor.
- No hay ningún parámetro q/query de texto libre en esta operación. Utilice la API de búsqueda documentada por separado cuando necesite realizar búsquedas de texto completo; POST /learningObjects/query filtra por los campos documentados y no es una búsqueda de texto libre.

### Filtrar sintaxis y dependencias

| Familia de filtros | Interpretación correcta | Error común |
| --- | --- | --- |
| filter.loTypes | curso, aprendizaje, programa, certificación, jobAid; curso predeterminado | Suponiendo que los cuatro se devuelven de forma predeterminada o mediante learningPath |
| filter.learnerState | inscrito, iniciado, completado, no inscrito | Uso de texto de interfaz de usuario como En curso o No inscrito |
| filter.duration.range | Conjunto/lista de intervalos numéricos, por ejemplo, 0-200,300-1200; La duración del objeto de aprendizaje se describe en segundos. Un límite negativo se convierte en 0 y se intercambian los límites invertidos; un valor no numérico devuelve BAD\_REQUEST &quot;Intervalo no válido&quot; | Aprobar marcas de tiempo o tratar la longitud del reloj de pared de la sesión en directo como idéntica a la duración con ritmo personalizado |
| filter.priceRange | Ortografía exacta del parámetro; intervalos numéricos | Uso del formulario mal escrito filter.price.range |
| filter.price | gratuito o de pago | Tratar un artículo de pago visible como comprado o inscribible automáticamente |
| filter.loFormat | Actividad, Combinado, Clase, Personalizado, Clase virtual | Suponiendo que los valores loFormat de salida son los valores permitidos de entrada publicados |
| filter.skillName / filter.tagName | Nombres configurados exactos | Pasar ID de aptitud cuando se solicitan nombres |
| filter.skill.level | Valores de nivel configurados | Si se asume un número de nivel, se identifica un nivel de aptitud global |
| filter.cityName | Valores válidos de ciudad de cuenta | Inventar una ciudad; se rechazan los valores desconocidos |
| filter.lo.locationId | Valores de jerarquía de configuración regional predeterminada de la cuenta: país, país\|estado, país\|estado\|ciudad | Pasar un nombre de clase o inventar un identificador de ubicación numérico; detectar valores mediante /data/filters?type=structureLocations |
| filter.annunciedGroups | ID de grupo de anuncios disponibles para este alumno | Tratándolo como un filtro sobre cualquier grupo de usuarios de cuentas arbitrarias |
| lenguaje | Idiomas considerados por la búsqueda del alumno, p. ej. en, fr | Suponiendo que traduce los metadatos o cambia la autorización |
| sortLanguage | Preferencia de ordenación lingüística, como máximo 4; ejemplo fr-FR. Se rechaza un valor no admitido | Confundir esto con cadenas de configuración regional localizedMetadata como fr\_FR o suponiendo que crea traducciones |
| filter.creationDate.range | Exactamente dos marcas de tiempo ISO 8601 en un rango | Más de dos valores, marcas de tiempo no válidas, límites invertidos o su uso como filtro modificado desde |
| filter.jobAidType | AI\_COACH; significativo para las consultas de jobAid | Se espera que las consultas del curso se conviertan en ayudas de trabajo de AI Coach |
| filter.alternativeCompleteLo.mode | unión o intersección de resultados de finalización alternativa con resultados normales | Tratar esto como un cambio de finalización |
| filter.alternativeCompleteLo.exclude | Sólo se publica el texto completado; también se debe establecer el modo | Suministrando excluir sin modo |

Utilice límites de rango no negativos y bien formados y validarlos localmente. Se rechazan algunos valores mal formados, mientras que algunos valores de filtro pueden normalizarse o no aplicarse en función de la función o la ruta. HTTP 200 por sí solo no prueba que un filtro mal escrito o no admitido limitara los datos como se esperaba.

### Ejemplos de alumnos

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.catalogIds=123&filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&page[limit]=10&include=instances,skills.skillLevel.skill&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&filter.learnerState=enrolled,started,completed&sort=dueDate&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.bookmarks=true&page[limit]=10&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para leer la inscripción personal de un alumno en un curso de la lista, use `include=enrollment` en la solicitud de detalles del objeto de aprendizaje (extremo 4).

### Ejemplos de administrador

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.catalogIds=123&filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&sort=-date&page[limit]=10
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?ids=course:77341,learningProgram:9102&include=instances
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Una solicitud de administrador no es una auditoría de disponibilidad específica del alumno y no devuelve la relación de inscripción de solo alumno. Utilice el contexto de alumno correspondiente o una operación de informes/inscripción administrativa documentada por separado para esa pregunta.

### Respuesta y resultados vacíos

Cada elemento de la lista utiliza la estructura del objeto de aprendizaje de la sección 5. Los recursos incluidos se unen por tipo e id. Los resultados del alumno pueden incluir un recuento; no suponga que todas las listas administrativas incluyen un recuento idéntico o que siempre es igual a data.length. Una página correcta vacía puede significar que no hay contenido accesible coincidente, no un distintivo incorrecto.

### Errores típicos

Valores permitidos incorrectos, ID no válidos, demasiados ID, paginación no válida o negativa, errores de ruta de inclusión, rutas de loResources obsoletas o inaccesibles, filtros de ciudad o anuncio no válidos, marcadores incompatibles, más de cuatro idiomas de ordenación, intervalos de fechas no válidos, ordenación de fechas de vencimiento o inscripción sin un learnerState adecuado y ordenación de fechas de creación de ayudas de trabajo no admitida. Consulte la tabla de errores y los ejemplos de solicitudes erróneas en la sección 14.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que compruebe Catálogos > Contenido y uso compartido.
3. Pida al autor que confirme la publicación, la disponibilidad de la instancia, las etiquetas/aptitudes y las entradas de idioma solicitadas.

## Extremo 4: Obtener una definición de objeto de aprendizaje y recursos relacionados seleccionados

**GET /learningObjects/{id}**

**Propósito:** Una definición de objeto de aprendizaje y recursos relacionados seleccionados. **Funciones:** alumno:read y administrador:read. Esta guía trata estos dos permisos. Otros ámbitos de función que aparecen en la definición de API no se tratan aquí y no significan que esos roles puedan llamar a las otras seis operaciones.

| Parámetro | Ubicación | Obligatorio | Significado |
| --- | --- | --- | --- |
| id | Trazado | Sí | Id. de objeto de aprendizaje público, por ejemplo, curso:77341 |
| incluir | Consulta | No | Rutas de relación de objeto de aprendizaje válidas para el rol efectivo |

No se publican filtros de lista, ordenación ni paginación para esta operación. Una lectura detallada no se puede convertir en una lectura de administrador específica del alumno añadiendo userId.

### Ejemplo de alumno

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances,instances.badge,skills.skillLevel.skill,enrollment,prerequisiteLOs
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Ejemplo de administrador

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances,instances.badge,skills.skillLevel.skill,prerequisiteLOs
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Se comprueba la visibilidad del acceso del alumno. Un objeto de aprendizaje invisible se puede informar como OBJECT\_DOESNT\_EXIST en lugar de exponer si existe un registro oculto. Las lecturas de administrador aún funcionan en la cuenta autorizada, no entre cuentas, y no obtienen campos solo de alumno simplemente incluyéndolos.

Utilice esta operación para cargar una página de detalle seleccionada después de la lista, en lugar de emitir una llamada de detalle para cada tarjeta de lista. Para inspeccionar insignias configuradas, siga instance.badge; para inspeccionar insignias **ganadas**, use los puntos finales userBadge, que están fuera de esta familia.

### Errores típicos

Un ID numérico simple, prefijo/carcasa incorrecto, ID de objeto de aprendizaje mal formado, ruta de inclusión no válida, inclusión demasiado profunda, cuenta/región incorrecta, objeto de aprendizaje desconocido o inaccesible y rol/ámbito insuficiente. Los errores de objetos de aprendizaje que faltan o son invisibles suelen utilizar HTTP 400 con OBJECT\_DOESNT\_EXIST, no un 404 de estilo REST. Consulte la Sección 14 para conocer la advertencia sobre la estructura de respuesta a errores.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme el acceso del alumno al catálogo/contenido deseado.
3. Pida al autor que compruebe la publicación, el ciclo de vida y la instancia de curso o programa de aprendizaje seleccionada.

## Extremo 5: Recuperar objetos de aprendizaje relacionados para el alumno autenticado

**GET /learningObjects/{id}/relatedLO**

**Propósito:** Recuperar objetos de aprendizaje relacionados para el alumno autenticado. **Ámbito:** solo alumno:read. **Administrador:** no compatible con la referencia de la API Swagger. **Devuelve:** lista de objetos de aprendizaje, recursos incluidos opcionalmente y meta.count.

### Parámetros

| Parámetro | Tipo | Obligatorio / predeterminado | Función | Significado / valores permitidos |
| --- | --- | --- | --- | --- |
| `include` | cadena | Opcional | Administración | Recursos relacionados adicionales que se devuelven con cada objeto de aprendizaje |
| `limit` | entero | Opcional; `5` | Administración | Límite superior del número de objetos de aprendizaje relacionados que se devolverán |
| `id` | cadena | Obligatorio | Administración | El ID del objeto de aprendizaje para el que se solicitan los datos, sujeto a los permisos del alumno. |
| `type` | cadena | Opcional; `"recommendations"` | Administración | Tipo de objetos de aprendizaje relacionados que se van a obtener. `recommendations` devuelve objetos de aprendizaje recomendados, mientras que `learningPrograms` devuelve programas de aprendizaje relacionados. Permitido: `recommendations`, `learningPrograms`, `sourceAlternateLOs` |

### Modos de relación

| tipo | Significado | Dependencias / advertencias |
| --- | --- | --- |
| recomendaciones | Objetos de aprendizaje relacionados recomendados; defecto | Deben existir datos de recomendación. Los candidatos son objetos de aprendizaje que el alumno puede ver y que están abiertos para su inscripción; se eliminan los cursos que ya están contenidos en un programa de aprendizaje o certificación de origen, así como los programas de aprendizaje incrustados en otro |
| programas de aprendizaje | Programas de aprendizaje relacionados | Depende de las relaciones configuradas reales y de la visibilidad del alumno; no es un sinónimo de contenido recomendado |
| sourceAlternateLOs | Objetos de aprendizaje alternativos de origen visibles que pueden completar el objeto de aprendizaje de destino | Solo se aceptan los objetivos del curso y del programa de aprendizaje. Debe existir una configuración de finalización alternativa. Se consideran como máximo 50 alternativas visibles |

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme la visibilidad del alumno y la función de recomendación pertinente.
3. Pida al autor que compruebe los elementos publicados, las asignaciones de aptitudes/etiquetas, el programa de aprendizaje aplicable o la configuración de finalización alternativa.

### Ejemplos

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=learningPrograms&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=sourceAlternateLOs&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Recuentos, límites y resultados vacíos

- **limit**, not page\[limit], controla el resultado de la N superior. El valor predeterminado es 5.
- La API limita las recomendaciones y los resultados de los programas de aprendizaje a 10, incluso si se solicita un límite mayor. No hay una secuencia de solicitud de desplazamiento/cursor publicada para esta operación.
- sourceAlternateLOs tiene en cuenta un máximo de 50 alternativas visibles y no se rige por el mismo límite incondicional de 10 resultados. En esta guía no se establece un máximo mayor portátil; utilice un pequeño límite positivo y confirme la implementación de destino si se requiere una lista de alternativas más grande.
- meta.count se calcula antes de que el resultado se corte al límite; puede exceder data.length. Para las alternativas de origen no es prueba de un recuento exhaustivo en toda la cuenta.
- Ningún candidato relacionado o ningún candidato visible puede producir una lista vacía correcta con el recuento 0. Eso no es por sí solo un error de autenticación. `limit=0` devuelve una lista de datos vacía mientras que `meta.count` sigue informando del número de candidatos.
- Los elementos devueltos aún requieren sus propias comprobaciones de instancia/inscripción. Una recomendación no es un requisito previo de inscripción, completado o derecho de compra.
- Los objetos de aprendizaje alternativos de origen no son lo mismo que **alternativeCompltions**, que describe la relación real de finalización alternativa de un alumno en un objeto de aprendizaje.

### Solicitudes incorrectas

Los identificadores de objeto de aprendizaje mal formados, los valores de tipo desconocidos, un identificador de origen no válido, las rutas de inclusión no válidas y un destino de certificación/jobAid no admitido con type=sourceAlternateLO pueden producir errores. El error de destino alternativo utiliza BAD\_REQUEST y explica que las alternativas solo se admiten para cursos y programas de aprendizaje. Un identificador de objeto de aprendizaje de origen desconocido devuelve HTTP 400 &quot;Invalid LoId&quot; para type=recommendation. Utilizar límites enteros positivos; un límite negativo devuelve un código HTTP 400 genérico cuando existen candidatos y no es una forma compatible de solicitar todos los resultados. No se acepta un token de administrador simplemente porque su propietario también tiene una función de alumno en la interfaz de usuario.

## Extremo 6: GET /learningObjects/isMemberOfVisibleCatalogs

**Propósito:** para un lote de **identificadores de curso** públicos, informe de si cada curso es miembro de un catálogo visible para el alumno autenticado, directamente en un catálogo habilitado compartido o mediante el catálogo predeterminado de la cuenta.

**Ámbito:** solo alumno:read. **Administrador:** no compatible. **Solo es suscripción, no es una comprobación completa de registro o permiso de objeto de aprendizaje.**

| Parámetro | Ubicación | Tipo | Obligatorio | Reglas |
| --- | --- | --- | --- | --- |
| ids | Consulta | ID de curso público separados por comas | Sí | No vacío; como máximo 10 identificaciones presentadas; cada uno debe tener un formato válido de curso:`<id>` |

No se publica el ID de usuario de inclusión, ordenación, paginación, cuerpo ni destino.

### Solicitud

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/isMemberOfVisibleCatalogs?ids=course:77341,course:77342
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Respuesta: un mapa directo

```json
{
  "course:77341": true,
  "course:77342": false
}
```

No se trata de un recurso de catálogo, un recurso de objeto de aprendizaje o una matriz de datos. El orden de las llaves no tiene significado.

### Interpretación exacta

- Cada ID de curso solicitado único y bien formado se conserva como clave de resultado; los duplicados se contraen en una clave.
- Un identificador de formato válido que no sea miembro, no se encuentre o pertenezca a otra cuenta se asigna a **false**. La API devuelve false cuando no se encuentra ningún resultado de suscripción, en lugar de omitir la clave o devolver null.
- Esta ambigüedad deliberada significa que false es **no prueba de que el curso no existe globalmente**.
- true no es una prueba de que el curso esté publicado, actualmente se pueda inscribir, se pueda inscribir automáticamente, se haya pagado, tenga licencias, tenga un plazo de inscripción abierto, cumpla los requisitos previos o pueda iniciarlo este alumno.
- Esta no es una API de visibilidad de lotes general para learningProgram, certificación o jobAid. Estos prefijos se rechazan aunque otros extremos de objetos de aprendizaje los admitan.

### Orden de validación y solicitudes erróneas comunes

1. Los identificadores que faltan se rechazan como un error de parámetro obligatorio. ids= se rechaza explícitamente como entrada no válida o vacía.
2. La API elimina los valores duplicados antes de comprobar el formato y el tipo de cada ID. Los tokens con formato incorrecto o los prefijos que no sean de curso se rechazan antes de la validación del tamaño del lote.
3. La tapa de ID cuenta los ID separados por comas enviados. Mantener la **lista enviada** en 10 o menos, incluidos los duplicados; no confíe en la desduplicación para omitir el límite máximo.
4. Solo entonces se resuelve la pertenencia al catálogo en la cuenta del autor de la llamada y en el contexto del alumno.

| Solicitud incorrecta | Por qué está mal |
| --- | --- |
| ?ids=\[&quot;course:77341&quot;,&quot;course:77342&quot;] | La sintaxis de la matriz JSON no es el formato de lista de consultas; los corchetes/comillas se convierten en tokens mal formados |
| ?ids=77341 | Falta prefijo de curso público |
| ?ids=learningProgram:9102 | Familia de objetos de aprendizaje válida en otro lugar, pero no admitida por este extremo de solo curso |
| ?ids=course:77341,,course:77342 | Token vacío o con formato incorrecto; no generar comas dobles |
| Más de 10 valores enviados | Extremo del lote, incluso si hay duplicados |
| Añadir userId=someoneElse | No se publica ningún parámetro de usuario de destino; no cambia el alumno autenticado. |

Utiliza un creador de URL/consultas y une ID validados mediante comas. Tratar una solicitud completa 400 como un error de entrada, no como un mapa en el que todos los cursos deben marcarse como falsos. Nunca reemplace una llamada fallida con un falso mapa fabricado y exitoso.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que confirme la inscripción al catálogo, el estado habilitado, el uso compartido y la ruta de catálogo predeterminada del alumno.
3. Confirmar la identidad del curso; la membresía no es garantía de publicación o disponibilidad de inscripción.

## Extremo 7: POST /learningObjects/query

**Propósito:** ejecutar una consulta de objeto de aprendizaje de solo lectura con filtros en un cuerpo JSON. Resulta útil para filtros y cargas complejas que son incómodas o demasiado largas para una dirección URL de GET. Devuelve la misma familia de recursos de objeto de aprendizaje que la lista de GET del alumno, no un recurso recién creado.

**Ámbito:** solo alumno:read. **Administrador:** no compatible. Para las consultas de administración admitidas, utilice GET /learningObjects y el conjunto de parámetros del administrador. No envíe un token de administrador a esta operación y espere una exportación de administrador.

### Parámetros de URL frente a campos de cuerpo

| Donde | Nombres | Regla |
| --- | --- | --- |
| consulta de URL | include, page\[cursor], page\[límite], sort | Coloque estos controles en la dirección URL. Los valores de la dirección URL reemplazan los valores coincidentes del cuerpo |
| Cuerpo JSON | Teclas de filtro de puntos planos, identificadores, idioma, sortLanguage, filtros complejos admitidos | Utilice matrices/valores booleanos/objetos JSON reales, no cadenas separadas por comas a menos que el campo en sí sea una cadena |
| Encabezados | Autorización, aceptación, tipo de contenido | Utilice el tipo de medio de la Sección 4 |

**El cuerpo es un objeto JSON plano, no una estructura de respuesta de datos/tipo/atributos de JSON:API.** Una propiedad denominada filter.catalogIds es una clave literal; no lo convierta en un objeto de filtro anidado.

El cuerpo es opcional en la API; sin filtros significa valores predeterminados, incluido course como tipo de objeto de aprendizaje predeterminado. No dependa de que se rechacen las claves del cuerpo desconocidas. Un campo mal escrito o un cuerpo incorrectamente ajustado puede no aplicar silenciosamente los filtros deseados en algunas implementaciones.

Envíe la consulta de objeto de aprendizaje como un objeto JSON plano, como se muestra en el ejemplo. Coloque `include`, `sort`, `page[cursor]` y `page[limit]` en la dirección URL. No utilice un contenedor `data.attributes` ni un campo de cuerpo denominado `pageLimit` para controlar esta consulta.

### Campos de filtro principales

Los filtros de GET de alumnos compartidos conservan los significados y las limitaciones que se describen en la sección 9. Los formularios JSON principales son:

| Clave de cuerpo | Tipo JSON | Valores/reglas |
| --- | --- | --- |
| filter.loTypes | Conjunto de cadenas | curso, aprendizaje, programa, certificación, jobAid; el valor predeterminado es course |
| filter.catalogIds | Conjunto de cadenas | ID de catálogo en la cuenta o el contexto del alumno |
| filter.learnerState | Conjunto de cadenas | inscrito, iniciado, completado, no inscrito |
| filter.bookmarks | Booleano | true selecciona la ruta de los marcadores independientes; no combinar con otros filtros |
| filter.cityName | Conjunto de cadenas | Nombres de ciudad de cuenta válidos |
| filter.lo.locationId | Conjunto de cadenas | Valores de ubicación jerárquicos de StructuredLocations |
| filter.annunciedGroups | Conjunto de cadenas | ID de grupo de anuncios disponibles para este alumno |
| filter.skillName | Conjunto de cadenas | Nombres de aptitud configurados exactos |
| filter.skill.level | Conjunto de cadenas | Niveles de habilidades, p. ej. \[&quot;2&quot;] |
| filter.tagName | Conjunto de cadenas | Nombres de etiqueta configurados exactos |
| lenguaje | Conjunto de cadenas | Buscar valores de idioma, p. ej. \[&quot;en&quot;,&quot;fr&quot;] |
| ids | Conjunto de cadenas | Como máximo 10 OA públicas; búsqueda directa en lugar de una intersección de búsqueda arbitraria |
| filter.duration.range | Conjunto de cadenas | Rangos de duración numéricos, p. ej. \[&quot;0-200&quot;,&quot;300-1200&quot;] |
| filter.priceRange | Conjunto de cadenas | Rangos de precios numéricos, p. ej. \[&quot;0-200&quot;] |
| filter.price | Cadena | gratuito o de pago |
| filter.loFormat | Conjunto de cadenas | Actividad, Combinado, Clase, Personalizado, Clase virtual |
| filter.jobAidType | Cadena | AI\_COACH; significativo para jobAid |
| filter.ignoreHigherOrderLOEnrollment | Booleano | Controla si los cursos de un programa de aprendizaje o una certificación principal aparecen en la búsqueda del alumno |
| filter.ignoreEnhancedLP | Booleano | Valor predeterminado: true; false para incluir programas de aprendizaje mejorados |
| filter.excludeAdaptiveLps | Booleano | Excluir programas de aprendizaje adaptables en búsquedas de alumnos compatibles |
| filter.excludeIgnoredRecommendations | Booleano | Excluir objetos de aprendizaje de recomendación ignorados |
| filter.creationDate.range | Matriz de dos cadenas de marca de tiempo exactas | inicio/fin de ISO 8601; se trata de la hora de creación, no de un punto de control incremental con fecha modificada |
| sortLanguage | Conjunto de cadenas | Como máximo, cuatro valores de ordenación de idiomas |
| filter.alternativeCompleteLo.mode | Cadena | unión o intersección |
| filter.alternativeCompleteLo.exclude | Cadena | solo completado; requiere modo |

### Filtros complejos y dependencias

| Clave de cuerpo | Forma | Reglas/advertencias |
| --- | --- | --- |
| filter.authors | Conjunto de objetos con authorId y authorType | Utilice interno o externo. Envía objetos de autor, no una lista de cadenas. La API rechaza la mezcla de autores internos y externos en una solicitud (INCORRECT\_FILTER) |
| filter.recommendationProducts | Conjunto de objetos de producto | El ejemplo público utiliza el nombre y los niveles; requiere criterios configurados válidos |
| filter.recommendationRoles | Matriz de objetos de rol | El ejemplo público utiliza el nombre y los niveles; requiere criterios configurados válidos |
| filter.advanced.catalogLabel | Matriz de matrices de identificadores de valores de etiquetas de catálogo | O dentro de una fila, Y a través de filas; las etiquetas deben existir y estar en uso |
| filter.advanced.tagName | Conjunto de conjuntos de cadenas de etiquetas exactas | O dentro de una fila, Y entre filas |
| filter.Availability | Conjunto de cadenas | asientoDisponible y/o lista de esperaDisponible; como máximo dos valores. La disponibilidad no es una licencia reservada ni una transacción de inscripción |
| filter.session.range | Conjunto de cadenas | Cada valor une una hora de inicio y una hora de finalización con un carácter de subrayado (startTime_endTime), ambos en ISO 8601. El final debe ser después del inicio, el inicio no debe ser en el pasado, y los dos pueden ser como máximo 365 días de diferencia; de lo contrario, la solicitud devuelve BAD\_REQUEST. Confirme el formato de marca de tiempo exacto en una cuenta de prueba antes de confiar en él. |

La validación avanzada de etiquetas y etiquetas permite como máximo **10 filas AND** y **20 valores OR en cualquier fila**. Utilizar filas no vacías; la matriz externa agrupa condiciones, no catálogos. Por ejemplo, \[\[A,B],\[C,D]] significa **(A O B) Y (C O D)**.

No utilice `filter.effectiveModifiedDate.fromDate` ni `filter.effectiveModifiedDate.toDate` como método abreviado de sincronización de alumnos. Se aceptan, pero no se aplican a las consultas del alumno, por lo que no recuperan únicamente los registros modificados. Utilice una nueva digitalización o un flujo de trabajo de sincronización compatible por separado.

Utilice únicamente los parámetros descritos para el extremo y la función. Consulte la referencia de la API Swagger o póngase en contacto con el servicio de asistencia de Adobe Learning Manager antes de utilizar un filtro cuyo formato no se haya especificado.

### Buscar cursos

Comience con esta solicitud en la vista de **alumno** de la [referencia regional de la API Swagger](#test-in-the-swagger-api-reference). Autorizar como alumno registrado. Escriba `page[limit]` y `sort` en los campos de consulta y, a continuación, pegue solo el JSON en el campo de cuerpo. No se requiere ningún ID de catálogo, etiqueta u otro valor específico de la cuenta para esta primera consulta.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Cuerpo de solicitud de muestra (JSON)**

```json
{
  "filter.loTypes": [
    "course"
  ]
}
```

La respuesta enumera los cursos disponibles para ese alumno. Una lista vacía significa que no hay cursos coincidentes o que el alumno tenía disponibles. Para probar una consulta filtrada, agregue `"filter.catalogIds": ["123"]` al mismo objeto JSON y reemplace `123` por un identificador devuelto por `GET /catalogs` para el mismo alumno.

### Etiquetas Y/O avanzadas

Utilice el mismo punto final de POST y acceso de alumno para los ejemplos restantes. Pegar un cuerpo JSON cada vez. Reemplace las etiquetas de ejemplo, los identificadores de etiqueta y los identificadores de autor por valores de la misma cuenta.

```json
{
  "filter.loTypes": ["course"],
  "filter.advanced.tagName": [
    ["Security", "Privacy"],
    ["Foundation", "Intermediate"]
  ]
}
```

Se solicita una coincidencia de curso (Seguridad O Privacidad) Y (Fundación O Intermedio), sujeta a la visibilidad del alumno. No crea etiquetas ni modifica el curso.

### Etiquetas de catálogo avanzadas

```json
{
  "filter.loTypes": ["course", "learningProgram"],
  "filter.ignoreEnhancedLP": false,
  "filter.advanced.catalogLabel": [
    ["catalogLabel:1934_3990", "catalogLabel:1934_3991"],
    ["catalogLabel:1934_3992"]
  ]
}
```

Los identificadores de etiqueta anteriores ilustran el formato en el ejemplo público, no los ID existentes en su cuenta. Descubra valores válidos y asegúrese de que las etiquetas de catálogo estén configuradas y en uso. Una consulta de etiqueta puede generar un error incluso cuando el alumno puede recuperar el curso.

### Autor y ejemplos de disponibilidad

Para filtrar por autor, utilice los identificadores de autor reales y los `authorType` coincidentes. Mantenga a todos los autores en una solicitud del mismo tipo.

```json
{
  "filter.loTypes": ["course"],
  "filter.authors": [
    {"authorId": "123", "authorType": "Internal"},
    {"authorId": "124", "authorType": "Internal"}
  ]
}
```

```json
{
  "filter.loTypes": ["course"],
  "filter.loFormat": ["Classroom", "Virtual Classroom"],
  "filter.availability": ["seatAvailable", "waitlistAvailable"]
}
```

Utilice el ejemplo de disponibilidad por sí mismo. Pida al administrador o al autor que confirmen que el alumno puede acceder a un curso de clase o de clase virtual con puestos o una lista de espera. Una solicitud válida no puede devolver coincidencias.

### Paginación de una consulta de POST

Mantenga el cuerpo del filtro original para cada página y conserve la misma configuración de ordenación/inclusión. Extraiga el cursor del siguiente vínculo de la respuesta; vuelva a generar la dirección URL del POST con ese cursor. No siga un enlace como GET y pierda accidentalmente el cuerpo.

Al almacenar los resultados, haga coincidir los registros por tipo e ID, compruebe los errores de respuesta y evite almacenar el mismo registro dos veces. Volver a comprobar un conjunto de datos cambiante según sea necesario; la paginación no proporciona una instantánea permanente ni garantiza que cada registro aparezca exactamente una vez.

### Errores típicos

Rol/ámbito incorrecto, JSON mal formado, forma de cuerpo incorrecta, tipos de valor JSON incorrectos, valores permitidos de tipos/estados/precios/entrega de objetos de aprendizaje no válidos, lotes de ID excesivos, errores de ruta de acceso de inclusión, rutas de recursos obsoletas, filtros de ciudad/anuncio no válidos, tipos de autores mixtos, acceso a etiquetas no disponibles, expresiones AND/OR sobredimensionadas, demasiados idiomas de ordenación, intervalos de fecha/sesión no válidos, valores de disponibilidad no válidos y filtros de marcadores incompatibles.

### Resolver un error de solicitud

1. Compruebe el estado o el mensaje de la respuesta y siga los pasos correspondientes de [Solucionar errores](#troubleshoot-errors). Confirme los permisos del extremo y solicite el ejemplo antes de volver a intentarlo.
2. Pida al administrador que compruebe el acceso al catálogo, las etiquetas, las ubicaciones y los grupos de anuncios utilizados por la consulta.
3. Pida al autor que confirme las etiquetas, las aptitudes, la publicación y la configuración de idioma del contenido deseado.

## Solucionar errores

Compruebe el estado HTTP y la información de error devuelta con la solicitud. Una respuesta de error contiene el estado HTTP, un mensaje `title` y un mensaje `source.info` con los detalles. Se devuelve un campo `code` solo cuando el título es `Object doesn't exist` y algunas respuestas agregan detalles de `meta` o `errors`. Haga coincidir el estado y `title` con los pasos siguientes.

Los errores de validación de solicitudes suelen utilizar HTTP 400 y las comprobaciones de funciones de API utilizan HTTP 401. Los errores del servicio pueden devolver otros estados, incluido HTTP 503; no clasifique cada 5xx como una respuesta solo de puerta de enlace. Inspect muestra el estado HTTP real y los campos de error disponibles.

>[!IMPORTANT]
>
>Corrija los errores de validación identificables antes de volver a intentarlo. Un HTTP 400 genérico no identifica por sí mismo la causa; inspeccionar la configuración de mensajes y destinos en lugar de suponer que cada error de este tipo es permanente.

### Problema de token de acceso o inicio de sesión (HTTP 401; título `Unauthorized Access` o `Execution Error`)

1. Compruebe que la solicitud incluye `Authorization: Bearer <access-token>` y que el token pertenece a la cuenta regional correcta. Actualice un token caducado a través del flujo de OAuth compatible.
2. Pida al **Administrador de integración** que abra **Aplicaciones**, seleccione la aplicación y compruebe sus permisos de alumno o administrador. Pida al **administrador** que confirme que la persona que autoriza la aplicación tiene la función necesaria y una cuenta activa.
3. Llame a `GET /user` con el token para confirmar el usuario que ha iniciado sesión antes de repetir la solicitud original. Un autor no necesita cambiar el contenido de un curso para resolver un problema del token.

### La aplicación no puede utilizar esta operación (HTTP 401 o HTTP 403)

1. Compruebe la tabla de permisos del extremo. Un token de alumno no se convierte en un token de administrador al cambiar un ID de usuario en la dirección URL. Un token cuyos permisos no coinciden con la función que requiere el extremo se rechaza con HTTP 401.
2. Pida al **Administrador de integración** que compruebe los permisos de la aplicación en **Aplicaciones**. Pida al **Administrador** que confirme la función de usuario prevista en **Usuarios** y el acceso aprobado para esta integración.
3. Utilice una operación admitida para ese rol. No conceda un acceso más amplio al alumno ni cambie el uso compartido del catálogo simplemente para evitar una restricción del terminal.

### El registro no está disponible (HTTP 400; título `Object doesn't exist`)

1. Compruebe el host y la cuenta regionales y, a continuación, copie el ID de una respuesta de lista autorizada. Utilice el identificador completo y el tipo de recurso correcto. Un registro oculto o que falta devuelve HTTP 400 en lugar de HTTP 404.
2. Pida al **administrador** que confirme que el usuario o elemento existe en la cuenta y que el alumno tiene el acceso deseado. Para el contenido del catálogo, compruebe **Catálogos > Contenido**, el estado del catálogo y **Compartir internamente** con el grupo de usuarios correcto.
3. Pida al **autor** que confirme que el contenido está publicado y que la instancia deseada está disponible. Si el registro se elimina, se retira o no se comparte intencionadamente con ese alumno, utilice el registro disponible correspondiente en lugar de volver a intentar el mismo ID.

### Falta la información necesaria (títulos `Data object missing`, `Field Missing`, `Missing Param` o `Missing Parameter`)

1. Compare la solicitud con el ejemplo del punto final. Proporcione los valores de ruta de acceso/consulta necesarios y, para `POST /learningObjects/query`, un cuerpo JSON plano.
2. Si falta información sobre el curso o la instancia, pídele al **autor** o al **administrador** que confirme el contenido y la instancia previstos.
3. Envíe la solicitud corregida. No es necesario cambiar una configuración de la interfaz de usuario cuando el problema es simplemente un parámetro omitido o un campo de cuerpo.

### No se acepta un valor o tipo de datos (títulos `Field Type incorrect` o `Incorrect field value`, u otro HTTP 400)

1. Compruebe el nombre del campo, el uso de mayúsculas, los valores permitidos y el tipo JSON en la tabla de extremos. Enviar un número como número, un valor booleano como `true` o `false` e ID como cadenas.
2. Si el valor proviene de la configuración de la cuenta, pídale al **administrador** que confirme el nombre del campo y las opciones permitidas. Si se refiere a un curso, módulo, aptitud o instancia, pídale al **autor** que compruebe que el elemento está configurado según lo previsto.
3. Recupere nuevos ID a través de la API de lectura adecuada e inténtelo de nuevo una vez corregida la solicitud. No cambie la configuración de cuenta no relacionada para pasar un valor no válido.

### Una ruta de acceso de información relacionada no está disponible (título `Model path doesn't exist`)

1. Quite `include` y confirme que la llamada básica se realiza correctamente. Compruebe que el extremo y la función admiten `include`.
2. Utilice las relaciones de respuesta y el modelo de la referencia de la API Swagger para añadir una relación a la vez. Utilice sólo nombres de relación, no `data`, `included`, nombres de atributo o identificadores.
3. Si la ruta de acceso es válida pero hay un valor relacionado vacío, pídale al **autor** que compruebe la aptitud, insignia, instancia o asociación de contenido aplicables. Pida al **administrador** que compruebe el acceso. Un cambio de configuración no puede hacer válido un nombre de relación no admitido.

### Una ruta de acceso de inclusión es demasiado larga (título `Model path too long`)

1. Cuente los nombres de relación separados por puntos en cada ruta de inclusión separada por comas. Mantenga cada trazado dentro de siete segmentos.
2. Divide una solicitud larga en una inclusión más pequeña y una llamada de detalle admitida por separado. Conserve la misma cuenta y los mismos permisos de usuario.
3. No se necesita ningún cambio en la IU del administrador ni del autor para la longitud de la ruta. Confirme el acceso por separado si la solicitud más corta sigue sin poder recuperar el elemento relacionado.

### Se proporcionaron demasiados identificadores (título `Bad request. Check url, params and headers`; `source.info`: el número máximo de id que se pueden pasar a la vez es 10)

1. Cuente los ID enviados, incluidos los duplicados. Mantenga cada solicitud en un máximo de 10 ID y utilice el formato de lista exacto requerido por el punto final.
2. Quite las entradas vacías, corchetes o comillas de las listas de consultas separadas por comas. Conserve las matrices JSON reales únicamente donde las espera el cuerpo de la solicitud.
3. Divide búsquedas más grandes en lotes. Ninguna configuración de administrador o autor aumenta este límite de solicitudes.

### El tamaño de página solicitado es demasiado grande (título `Page limit exceeded`)

1. Establezca `page[limit]=10` e inténtelo de nuevo. Cualquier solicitud con `include` está limitada a 10 registros por página.
2. Mantenga la misma función, los mismos filtros y los mismos valores de continuación admitidos mientras lee las páginas posteriores. Compruebe la referencia de la API Swagger antes de usar una página más grande sin `include`.
3. Ningún administrador o autor debe cambiar ninguna configuración de contenido.

### No se reconoce un campo seleccionado (títulos `Incorrect field key` o `Incorrect field value`)

1. Compruebe `fields[resourceType]` y los nombres de campo seleccionados en la referencia de la API Swagger. Se lee un atributo de `attributes`; no es automáticamente una relación `include`.
2. Si falta contenido traducido, pídale al **autor** que compruebe la entrada de idioma del curso o programa de aprendizaje.
3. Corrija la selección o elimínela para inspeccionar la respuesta estándar. Se debe corregir un error ortográfico o de tipo de recurso en la solicitud, no cambiando los permisos de un alumno.

### No se admite el orden de clasificación seleccionado (títulos `Incorrect sort field`, `Sort field not supported`, `Incorrect field value` o `Field Type incorrect`)

1. Utilice uno de los valores de ordenación enumerados para el extremo y la función. Un valor de ordenación fuera de la lista de permitidos devuelve el título `Field Type incorrect`. No suponga que todas las ordenaciones admiten un signo menos principal ni funcionan con todos los tipos de objetos de aprendizaje.
2. `dueDate` o `dateEnrolled` sin un `filter.learnerState` inscrito/iniciado/completado devuelve el título `Incorrect field value`, y `dateCreated` junto con `jobAid` devuelve el título `Incorrect sort field`. Para una ordenación admitida de fecha de vencimiento o fecha de inscripción del alumno, utilice un filtro adecuado de inscripción/iniciado/completado. Pida al **administrador** que compruebe la inscripción del alumno y al **autor** que compruebe las fechas de instancias pertinentes cuando faltan fechas previstas.
3. Elija otra ordenación admitida para una combinación no admitida. Al cambiar la fecha límite de un curso, no se habilita una ordenación que no está disponible para ese extremo o función.

### Los filtros no se pueden combinar o se rechaza un valor de filtro (títulos `Incorrect filter`, `Field Unexpected`, `Incorrect field value` o `Bad request. Check url, params and headers`)

1. Empieza con la llamada básica y añade filtros de uno en uno. Siga las reglas de extremos para ID, marcadores, tipos de autor y estados de alumno. El título indica el área: los autores internos y externos mixtos devuelven `Incorrect filter`; `filter.availability` y más de cuatro valores `sortLanguage` devuelven `Incorrect field value`; una ciudad desconocida, grupo de anuncios, etiqueta, etiqueta, duración incorrecta, problema de Id., valor de paginación negativo o intervalo de fechas no válido devuelve `Bad request. Check url, params and headers`.
2. Pida al **administrador** que compruebe los valores de cuenta utilizados por el filtro, como grupos de usuarios, audiencias de anuncios o etiquetas. Pida al **autor** que confirme las etiquetas, las aptitudes o las asignaciones de autor relevantes.
3. Utilizar solicitudes independientes para selecciones incompatibles. Una configuración de interfaz de usuario no puede hacer válida una combinación de filtros no admitida.

### El cuerpo, método o encabezados de la solicitud son incorrectos (HTTP 400; otros estados HTTP también pueden ocurrir)

HTTP 400 puede usar `Method Not Supported`, `Unsupported Media Types`, `Missing Parameter` o `Invalid format supplied for attributes/body, please check your input payload`. Corrija la solicitud según el título y la información devueltos.

1. Compruebe el método HTTP, la dirección URL, el encabezado `Accept` y el ejemplo de solicitud del extremo. Para la consulta del POST, utilice el tipo de contenido necesario y un JSON válido.
2. No mueva parámetros de consulta a un cuerpo JSON ni agregue un contenedor `data` al cuerpo plano de la consulta del POST.
3. No se requiere ningún cambio de contenido de autor o administrador. Pida al **administrador de integración** que compruebe un proxy o middleware solo si está reescribiendo el método, los encabezados o el cuerpo.

### Las solicitudes se están limitando (HTTP 429)

1. Pausar solicitudes y seguir `Retry-After` (el número de segundos de espera) cuando se devuelva. Una solicitud limitada devuelve HTTP 429 con el cuerpo `{"message":"429 Too many requests"}` y los encabezados `Retry-After`, `x-rate-limit` y `x-burst`; no utiliza el formato de error estándar. Las tarifas de [tarifas de solicitud anunciadas](#advertised-request-rates) son etiquetas de referencia y el límite aplicado puede diferir.
2. Pida al **Administrador de integración** que compruebe los trabajos paralelos, las encuestas repetidas y otras aplicaciones que utilicen la misma cuenta. Reduzca las solicitudes paralelas y utilice la paginación o los lotes dentro de los límites admitidos.
3. Vuelva a intentarlo con un retardo limitado. Un autor no necesita cambiar el contenido de aprendizaje.

### No se pudo completar la solicitud (título `An internal error occurred` o HTTP 5xx)

1. Registre el estado de la respuesta, el mensaje de error y cualquier ID de solicitud. Elimine tokens, secretos, direcciones URL firmadas y datos personales antes de compartir diagnósticos.
2. Para obtener una respuesta HTTP 5xx, vuelva a intentarlo después de una espera breve y limitada. Para un HTTP 400 con el título `An internal error occurred` (por ejemplo, una solicitud de alumno para un catálogo que no sea visible o desconocido), corrija el ID o la configuración de uso compartido; repetir la solicitud sin cambios no ayuda. Un error inesperado también puede devolver HTTP 400 con el título `Generic Error. Check your input.`
3. Pida al **Administrador** que compruebe el registro de destino y al **Autor** que compruebe el contenido relacionado cuando el mensaje identifique un problema de contenido. Si el problema persiste, póngase en contacto con el servicio de asistencia de Adobe Learning Manager para proporcionarle la solicitud y la respuesta censuradas.

### Falta un catálogo o un curso en los resultados del alumno

1. Confirme el llamador con `GET /user`. Comience con una consulta simple, solicite el `filter.loTypes` deseado y use `filter.ignoreEnhancedLP=false` cuando se necesiten programas de aprendizaje mejorados.
2. Pida al **administrador** que compruebe **Catálogos > Contenido**, confirme que el catálogo está habilitado y compruebe **Compartir internamente** para el grupo real del alumno. Compruebe también el catálogo predeterminado y cualquier otro catálogo que proporcione acceso.
3. Pida al **autor** que confirme que el curso o programa de aprendizaje está publicado y que la instancia deseada está disponible. Repita la solicitud del alumno después de guardar la configuración deseada; un resultado de administrador no es una vista previa del alumno.

### No se puede inscribir en un curso visible

1. Lea el curso previsto y la instancia. Un resultado de pertenencia a catálogo de `true` no confirma que la inscripción esté disponible.
2. Pida al **administrador** que compruebe la inscripción existente del alumno, la disponibilidad de instancias, los límites de puestos, las fechas límite y cualquier flujo de trabajo de aprobación o acceso de pago.
3. Pida al **autor** que compruebe el tipo de inscripción y los requisitos previos necesarios en la configuración del curso. Utilice el flujo de inscripción admitido para esa configuración; no intente omitirlos con una llamada de catálogo o visibilidad.

### Se rechaza un filtro de etiqueta de catálogo, ubicación o anuncio

1. Utilice los valores disponibles en la cuenta. Compruebe el nombre exacto del filtro y elimine los filtros no relacionados durante la prueba. Para etiquetas/etiquetas avanzadas, manténgase dentro de 10 grupos Y y 20 opciones por grupo.
2. Pida al **administrador** que confirme las etiquetas de catálogo configuradas (**Configuración > Etiquetas de catálogo**) y si se muestran las etiquetas (**Configuración > General > Mostrar etiquetas de catálogo**), o las ubicaciones de clase y las audiencias de anuncios relevantes para la solicitud.
3. Para filtros de etiquetas o habilidades, pídele a **Author** que compruebe las etiquetas y habilidades asignadas al contenido. Corregir valores desconocidos en la solicitud; cambiar un curso no habilita un filtro no compatible.

### Ejemplos de respuesta

Utilice el estado HTTP y los detalles de la respuesta para elegir los pasos de solución de problemas adecuados. En el ejemplo siguiente se muestra una respuesta de error. Una respuesta correcta vacía no necesita ser analizada como JSON.

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "course:77341"}
}
```

## &#x200B;15. Notas importantes de uso

1. **Las operaciones de los grupos de etiquetas de catálogo no son un modelo de permisos uniforme.** Cuatro alumnos de apoyo y administrador; tres son solo para alumnos. Vuelva a comprobar la matriz de funciones al cambiar los tokens.
2. **La consulta de objeto de aprendizaje predeterminada devuelve sólo cursos.** Un catálogo aparentemente incompleto suele ser un valor de filter.loTypes que falta.
3. **Programa de aprendizaje es el nombre de API de la ruta de aprendizaje.** La nomenclatura de la interfaz de usuario no cambia el nombre de los identificadores, los valores permitidos de los parámetros ni el valor loType del recurso, que permanece learningProgram.
4. **Los identificadores conocidos no conceden acceso.** Las consultas de ID de alumno se filtran por la visibilidad y las lecturas de detalles pueden informar de objetos de aprendizaje ocultos como inexistentes.
5. **La pertenencia, la visibilidad, la elegibilidad y el consumo son comprobaciones independientes.** Nunca use membership=true como única razón para habilitar la inscripción o el inicio.
6. **La pertenencia es solo de curso y deliberadamente ambigua en cuanto a false.** Los ID desconocidos y de otras cuentas no revelan si existe un curso.
7. **Una respuesta del administrador no es una vista previa del alumno.** La inscripción personal y varios campos de alumno no se publican en el modelo de administrador.
8. **La publicación no está disponible para la instancia.** Siguen aplicándose los plazos de inscripción, la política de retirada, las licencias, la aprobación, el acceso de pago, los requisitos previos y el estado de la instancia del curso.
9. **La visibilidad del catálogo puede tener más de una ruta.** El catálogo predeterminado, otro catálogo compartido y la inscripción de alumnos existente pueden explicar las diferencias después de cambiar un catálogo personalizado.
10. **La jubilación es configurable.** La documentación de la interfaz de usuario pública describe la configuración de **Retirar** que controla si los alumnos inscritos conservan el acceso.
11. **Las marcas de catálogo no son intercambiables.** Habilitado, listable, internamente buscable, y por defecto cada describen cosas diferentes; no generar autorización desde un booleano.
12. **No se implica ninguna traducción.** Se deben crear metadatos para la configuración regional; el filtrado de idioma y sortLanguage no lo traducen.
13. **Los nombres de objetos de aprendizaje son atributos localizados.** Una búsqueda flat attributes.name es incorrecta para objetos de aprendizaje aunque el catálogo tenga un nombre plano.
14. **El texto del tamaño de página publicado y el comportamiento real difieren.** Utilizar 10 de forma portátil; las páginas no incluidas más grandes (hasta 100) necesitan validación en su cuenta y suplencia. Al agregar include, se puede producir un error en un tamaño de página válido anteriormente.
15. **Los ID de lote aún están limitados a 10.** Una página no incluida más grande no es una asignación de búsqueda por lotes más grande.
16. **Las búsquedas de identificador explícito no son equivalentes a la búsqueda filtrada.** No confíes en que se cumplan todos los filtros u ordenaciones de ese trazado.
17. **Los cursores son tokens de continuación, no suscripciones.** No establecen una sincronización incremental duradera, instantáneas estables o una fuente de eliminación para toda la cuenta.
18. **La paginación del POST debe conservar el cuerpo del POST.** El siguiente vínculo no sustituye a la carga útil del filtro original.
19. **Los objetos de aprendizaje relacionados son superiores a N, no un catálogo paginado.** Count puede superar la matriz devuelta; los resultados dependen de los datos relacionados y de la visibilidad.
20. **Los valores vacíos o que faltan son normales.** Compruebe si hay campos que faltan, nulos o vacíos y registros relacionados no resueltos, incluidos los campos marcados con **\[obligatorio]**.
21. **Los recursos de objeto de aprendizaje no se pueden incluir indiscriminadamente en las listas.** las rutas de loResources están obsoletas o no son accesibles allí; utilice operaciones específicas compatibles.
22. **Algunos parámetros de administración se anuncian, pero no se aplican como filtros.** Véase la sección 9.3 antes de utilizarlas para hacer valer un informe completo; los valores no válidos aún se rechazan.
23. **HTTP 200 no es el criterio de éxito completo.** Errores de recursos/metadatos de Inspect, vínculos siguientes e identificadores solicitados que faltan.
24. **HTTP 400 no sólo es una sintaxis mal formada.** Puede representar recursos ocultos/faltantes o un error genérico. Las formas de respuesta a errores no son uniformes.
25. **Los vínculos de inicio/imágenes se pueden proteger o temporalmente.** Se firman algunas direcciones URL de medios. No los conserve como activos públicos permanentes ni elimine las firmas de consulta.
26. **Las lecturas de lista y detalles pueden cambiar en momentos diferentes.** Las actualizaciones de contenido, los cambios de grupo, la indexación y el almacenamiento en caché pueden crear discrepancias temporales. Volver a leer los detalles y comparar los resultados; aquí no se publica ningún compromiso de frescura fijo.
27. **La API de solo lectura no significa la reutilización de datos sin restricciones.** Respeta las licencias de los alumnos, la visibilidad de la audiencia, la privacidad y los derechos de contenido al almacenar en caché o exportar.
28. **Una lectura de contenido no es una API de escritura.** La consulta del POST no crea, inscribe, publica, comparte, otorga ni completa nada.

### Comportamiento de IU frente a comportamiento de API

| Observación de IU | Interpretación de API | Respuesta de integración correcta |
| --- | --- | --- |
| El administrador ve un curso; la lista de alumnos no | Diferente contexto, publicación/uso compartido, política de instancia/jubilación, o búsqueda de frescura | Pruebe con el alumno deseado y, a continuación, inspeccione la configuración |
| Un curso aparece en un catálogo | La pertenencia se establece en ese punto de vista, no necesariamente el permiso de inscripción automática | Objeto de aprendizaje/instancia/política de inscripción de Inspect |
| Hay un programa de aprendizaje visible en la interfaz de usuario que falta en una consulta predeterminada | Default loTypes=course e ignoreEnhancedLP=true pueden ocultar el tipo o variante deseado | Establecer loTypes y el comportamiento del programa mejorado de forma explícita |
| La interfaz de usuario ofrece una insignia configurada en un curso | Existe una configuración de definición de insignia/instancia | Lea instance.badge para la configuración; insignias de usuario para el registro ganado |
| La IU se muestra en francés, pero la API muestra primero los metadatos en inglés | Los metadatos contienen entradas de configuración regional; el orden de matriz no es el selector de configuración regional | Seleccione la entrada localizedMetadata correcta y realice una reserva deliberada |
| La interfaz de usuario permite a un autor editar o previsualizar un borrador | El flujo de trabajo de creación no es detección de alumno | No utilice las API del catálogo de alumnos como vista previa o exportación de borrador |
| El curso tiene varias instancias/inscripciones | Una definición de objeto de aprendizaje y una inscripción de alumno principal no representan todos los intentos | Utilizar API de instancia/inscripción para todo el flujo de trabajo |
| Los alumnos no pueden ver un nuevo catálogo | El contenido existe, pero la habilitación/uso compartido/pertenencia a grupos puede estar incompleta | Compruebe todos los pasos de configuración en lugar de volver a intentar la misma solicitud indefinidamente |
| Un catálogo compartido externamente ha cambiado inesperadamente | Las actualizaciones del propietario, las ediciones locales, la aceptación o caducidad del uso compartido o las restricciones afectan al contenido adquirido | Comprobar la configuración de uso compartido de ambas cuentas y leer los ID de cuenta de recepción |
| La lista de catálogos y la lista relacionada discrepan | Diferentes propósitos: examinar el inventario frente a las relaciones visibles entre N y superiores | No espere una cobertura ni un pedido idénticos |

## Crear flujos de trabajo comunes

### Navegador del catálogo de alumnos

1. Autentique al alumno con licencia y llame a GET/catálogos.
2. Presentar sólo las entradas de catálogo adecuadas para la experiencia; no reinterprete una marca de presentación como una decisión de permiso.
3. En la selección de catálogos, llame a GET /learningObjects con filter.catalogIds y loTypes explícitos. Decidir si se deben incluir programas de aprendizaje mejorados.
4. Procese los metadatos localizados, las ilustraciones y los campos de resumen disponibles. Resolver las inclusiones de destino por tipo/ID.
5. Continúe utilizando el cursor devuelto hasta que no quede ninguna página siguiente, con los protectores de repetición de cursor y de duplicado de registro.
6. Al seleccionar un elemento, obtenga información detallada y la información de instancia/inscripción relevante antes de decidir qué acciones ofrecer.

**Dependencias:** catálogo habilitado/compartido; el alumno en la audiencia prevista; contenido publicado; instancias utilizables y funciones configuradas. **Evita:** un token de administrador detrás de una interfaz de usuario con aspecto de alumno, una solicitud de detalles por tarjeta y la presentación del abono como elegibilidad de inscripción.

### Inventario del catálogo administrativo

1. Use admin:read en el catálogo compatible y los puntos finales de objetos de aprendizaje.
2. Enumere los catálogos con paginación de desplazamiento y los objetos de aprendizaje con paginación de cursor, solicitando cada tipo de objeto de aprendizaje deseado.
3. Normalizar registros por (tipo, id); un objeto de aprendizaje puede aparecer en más de un catálogo, por lo que no sume los recuentos por catálogo como recuentos de objetos de aprendizaje distintos.
4. Conservar el estado del catálogo, el estado del objeto de aprendizaje, las entradas de configuración regional y las advertencias devueltas. No invente los campos que faltan solo para el alumno, como la duración.
5. Iniciar una nueva secuencia de solicitudes en ejecuciones posteriores y agregar o actualizar registros por (tipo, id); estos puntos finales por sí solos no garantizan los cambios o eliminaciones desde la ejecución anterior.

**Dependencias:** contexto de administrador compatible y acceso a la cuenta aplicable. **Evita:** la consulta del POST sobre administradores, filtros solo para alumnos y suponiendo que un registro de administrador pruebe que un alumno específico puede verlo.

### Comprobaciones de abono a cursos para un widget de alumno

1. Valide los ID de candidato localmente como ID de curso público.
2. Elimine los ID duplicados localmente y, a continuación, realice el lote como máximo 10 por solicitud.
3. Llame a isMemberOfVisibleCatalogs y asigne cada clave devuelta al candidato deseado.
4. Utilice estos resultados para comprobar solo el abono al catálogo. Utilice los flujos de trabajo de inscripción y detalles admitidos para comprobar la visibilidad, la inscripción o la disponibilidad de inicio.
5. En caso de error de solicitud, mostrar un estado de no disponible/error en lugar de tratar cada elemento como falso.

**Dependencias:** contexto de alumno autorizado válido. **Evite:** aplicar este extremo a certificaciones, ayudas de trabajo o programas de aprendizaje.

### Descubrimiento del aprendizaje orientado a las habilidades

1. Consulte los objetos de aprendizaje con nombres/niveles de aptitudes configurados exactos o filtros complejos de POST admitidos.
2. Incluya skills.skillLevel.skill para resolver el gráfico de aptitudes real.
3. En el caso de los programas de aprendizaje y las certificaciones, se documenta la relación de aptitudes de aprendizaje de aprendizaje para agregar aptitudes de nivel inferior; evite caminar ciegamente a cada niño únicamente para reconstruir el mismo conjunto.
4. Utilice las API dedicadas a las aptitudes de los usuarios, fuera de esta guía, cuando necesite créditos personales/progreso en lugar de etiquetas de aptitudes de contenido.

**Dependencias:** asociaciones de aptitudes creadas y niveles válidos. **Evite:** confundir una insignia de aptitud configurada con una insignia ganada.

### Descubrimiento mejorado del programa de aprendizaje

1. Request filter.loTypes=learningProgram.
2. Establezca filter.ignoreEnhancedLP=false cuando se diseñen programas mejorados.
3. Se leen los campos EnhancedLP, secciones, subobjetos y pedidos/requisitos previos cuando se devuelven.
4. Investigar por separado la visibilidad de los cursos constituyentes; el control de búsqueda de alumno del programa de aprendizaje principal o de la certificación puede afectar a si se muestran los cursos componentes.

**Dependencias:** características de cuenta, configuración de programa creado, publicación y uso compartido. **Evite:** reemplazar learningProgram por learningPath en la sintaxis de la API.

### Panel de contenido relacionado

1. Para el objeto de aprendizaje seleccionado, llame a objetos de aprendizaje relacionados con un tipo explícito y un límite modesto.
2. Procese un estado vacío normalmente cuando no hay resultados relacionados visibles.
3. Mantenga las recomendaciones, los programas de aprendizaje relacionados y los objetos de aprendizaje alternativos de origen separados en la lógica del producto.
4. Cuando muestre opciones de finalización alternativa, utilice los tipos de destino admitidos. La recuperación de alternativas no completa el objeto de aprendizaje de destino.

**Dependencias:** datos relacionados/recomendados/alternativos y visibilidad del alumno. **Evitar:** la creación de una exportación de catálogo en bloque desde un extremo de relación N superior.

### Búsqueda faceteada de etiquetas o etiquetas avanzada

1. Descubra valores configurados válidos y confirme que las etiquetas de catálogo están configuradas y en uso.
2. Cree el cuerpo del POST como claves de puntos literales con matrices anidadas para expresiones booleanas.
3. Mantener dentro de 10 filas AND y 20 alternativas OR por fila.
4. Enviar ordenación, inclusión y paginación en la dirección URL; mantenga el cuerpo del filtro para cada POST de continuación.
5. Confirmar que un elemento excluido/incluido conocido se comporta de la forma esperada; una respuesta 200 no es un sustituto de la comprobación de la semántica de filtros.

**Dependencias:** etiquetas/etiquetas creadas y acceso a las funciones relevantes del alumno. **Evita:** filas vacías, identificadores adivinados, tipos de autor mixtos y objetos de filtro anidados silenciosamente.

### Confirmación de credenciales de finalización y vista previa de la insignia de finalización previa

1. En Detalles del objeto de aprendizaje, lea instance.badge o la insignia de nivel de aptitud correspondiente para mostrar la recompensa configurada.
2. Una vez que el alumno haya finalizado, consulte sus insignias de usuario con los permisos de API de insignias documentados por separado.
3. Unir la insignia ganada a sus relaciones de definición/alumno/modelo; no analice los ID de insignia de usuario para los ID de objeto de aprendizaje.

**Dependencias:** una insignia configurada en el nivel de instancia/aptitud correcto y el logro subyacente realmente obtenido. **Evita:** tratar un archivo adjunto de insignia como prueba de la emisión, o tratar una URL de JSON de aserción como una descarga de imagen/PDF hecha un bake y lista para usar.

## Resolver problemas y prepararse para el inicio

### Tabla de solución de problemas

| Síntoma | Explicación probable | Qué comprobar |
| --- | --- | --- |
| Error del token de administrador en la consulta del POST | No hay ámbito de administrador en esta operación | Utilizar un GET de administrador compatible o el flujo de trabajo de alumno adecuado |
| El administrador ve más contenido o más diferente que el alumno | Semántica de función/visibilidad diferente | Audiencia del alumno, uso compartido del catálogo, publicación y token de alumno real |
| Faltan programas de aprendizaje/certificaciones/ayudas de trabajo | Default loTypes=course | Establezca los tipos deseados de forma explícita |
| Faltan programas mejorados | ignoreEnhancedLP establece valores predeterminados en true | Definir false y confirmar la función/visibilidad |
| El catálogo existe, pero el alumno no puede recuperarlo | Compartir/habilitar/agrupar reglas | Configuración de la lista de alumnos/catálogos y del catálogo de administración |
| El curso permanece visible después de cambiar un catálogo personalizado | Ruta de inscripción predeterminada u otra ruta de catálogo/existente | Todas las rutas de acceso y la política de retirada aplicables |
| El curso visible no se puede inscribir en | La visibilidad no es elegibilidad | Tipo de inscripción, aprobación/nominación del responsable, requisitos previos, fecha límite, licencias, precio/derecho, estado de la instancia |
| La suscripción devuelve false para un identificador conocido | No es un miembro del catálogo visible en esta cuenta/contexto, o falta/otra cuenta | El alumno, cuenta, región e ID de curso público correctos; no inferir la inexistencia global |
| La pertenencia da 400 | ID vacíos, mal formados, no compatibles o solicitudes de gran tamaño | Solo ID de curso separados por comas, como máximo 10 |
| La respuesta del abono no tiene ningún campo de datos | Respuesta de mapa directo esperada | Lea la respuesta como un mapa de ID a booleano |
| Solo aparece una página | Paginación no implementada por el cliente | Desplazamiento para catálogos; cursor para listas de objetos de aprendizaje |
| La página siguiente de POST no se filtra | El cliente siguió a continuación como GET o perdió el cuerpo | Repetir POST con el cuerpo original y el cursor extraído |
| La página grande falla después de añadir include | El límite de inclusión efectivo es 10 | Reducir el tamaño de página y mantener separados los ID de lote |
| El filtro parece ignorado | Función/ruta de acceso no admitida, tipo, rama de búsqueda de id., cuerpo ajustado o un parámetro de administrador anunciado pero no aplicado | Comparar la referencia exacta de la API de funciones y realizar la verificación con el contenido conocido |
| La solicitud de marcador falla con otros filtros | Ruta de API mutuamente incompatible | Ejecutar una consulta de marcadores independiente |
| La ordenación dueDate/dateEnrolled falla | notenrolled se incluyó implícita o explícitamente | Establezca el subconjunto learnerState en enrolled/started/completed |
| Admin dueDate devuelve una advertencia o un orden extraño | Publicidad pero sin significado en la ruta del administrador | Usar pedidos compatibles; inspeccionar metaadvertencias |
| La ordenación dateCreated falla para jobAid | Combinación de tipo y ordenación no compatible | Elegir otra ordenación publicada |
| Errores de inclusión | Atributo utilizado como relación, ruta/caso no válida, profundidad excesiva, inaccesible loResources | Comprobar cada cadena de relación y punto final/función |
| El administrador no tiene duración/inscripción | Campos de modelo de solo alumno | No asuma campos de respuesta idénticos por función |
| Aparece una vista previa de la insignia, pero no se obtiene ninguna insignia | Configuración frente a adjudicación | Comprobar los registros de finalización real y de insignia de usuario |
| Lenguaje incorrecto | Falta la traducción creada, selección de configuración regional incorrecta o confusión de ordenación/filtro | localizedMetadata locale selection and fallback |
| Error en la consulta de autor mixto | Los autores internos/externos no se pueden mezclar en la consulta del alumno | Dividir solicitudes por authorType |
| Las etiquetas avanzadas fallan | La etiqueta no existe, las etiquetas no se utilizan o la expresión es demasiado grande | Configuración de la cuenta, valores configurados, límites 10 por 20 |
| Desacuerdo de lista o detalle transitorio tras los cambios | Distinto tiempo de actualización de la búsqueda/caché | Volver a leer y comparar; no asuman una coherencia plena inmediata |
| Cuerpo del error que no es JSON | Gateway/autenticación/respuesta de infraestructura | Conservar el estado y el diagnóstico censurado; no suspenda el análisis JSON sin contexto |
| El contenido compartido externo está retirado o no disponible | Recurso compartido no aceptado, caducado, no compartido, limitado o modificado localmente | Configuración del catálogo de origen y de la cuenta de recepción |
| Solicitudes aceleradas inesperadamente | Cuota por hora o minuto o límites compartidos | Unidad anunciada exacta, cómo se comparten los límites, simultaneidad/retroceso |

### Antes de publicar

Utilice esta lista de comprobación en una cuenta de prueba antes de iniciar la integración. Incluya usuarios y contenido que representen los flujos de trabajo a los que piense prestar asistencia.

- [ ] Corregir el host regional, el permiso de la aplicación OAuth, el contexto efectivo de alumno/administrador y el uso de alumnos con licencia.
- [ ] Un alumno de una audiencia compartida ve el catálogo esperado; un segundo alumno ajeno a esa audiencia no obtiene acceso mediante un identificador adivinado.
- [ ] Las rutas de catálogo predeterminado y catálogo alternativo se tienen en cuenta al probar las restricciones.
- [ ] Se consultan todos los tipos de objetos de aprendizaje previstos; Los programas de aprendizaje mejorados se comportan según lo previsto.
- [ ] Se recorren al menos dos páginas de catálogo y dos páginas de objeto de aprendizaje sin omitir registros o repetirlos indefinidamente.
- [ La continuación del POST ] conserva el cuerpo, la función, la ordenación y la inclusión.
- [ ] El tamaño de página 10 funciona con las inclusiones previstas; se verifica cualquier modo de no inclusión más grande opcional y tiene un retroceso.
- [ ] Un lote de 11 ID falla de forma limpia; Los ID se procesan por lotes localmente a 10.
- [ La pertenencia a ] conserva cada clave de curso única y bien formada y distingue los resultados falsos de los errores de solicitud.
- [ Los objetos de aprendizaje ocultos o que faltan ], los identificadores mal formados, las llamadas con funciones incorrectas, las inclusiones no válidas y los tokens caducados generan los estados adecuados orientados al usuario.
- [ ] Las formas o tipos de filtro no válidos no pueden ampliar una exportación confidencial de forma silenciosa; se prueban ejemplos conocidos de inclusión/exclusión.
- [ Los campos de solo administrador y solo alumno de ] son opcionales en los modelos de respuesta compartida y no se fabrican.
- [ ] Los nombres localizados, las traducciones que faltan, las relaciones nulas o ausentes y las listas vacías se representan correctamente.
- [ Los controles de inscripción e inicio de ] usan el flujo de trabajo de elegibilidad compatible relevante, no solo la suscripción al catálogo.
- [ Las directivas de limitación y error transitorio de ] están limitadas; y las URL firmadas se censuran.
- [ ] La directiva de caché/exportación elegida respeta los cambios de visibilidad, privacidad y licencias de contenido.

## Preguntas más frecuentes

**¿Puede un administrador llamar a los siete puntos finales?**
No. Las referencias de la API de función pública admiten lecturas de administrador para la lista/detalle del catálogo y la lista/detalle de objetos de aprendizaje. Los objetos de aprendizaje relacionados, la inscripción a cursos por catálogo visible y la consulta del POST son solo para el alumno.

**¿La elección de administrador en la referencia de API autoriza mi token existente?**
No. Cambia la referencia de API mostrada. La función token/permiso/efectivo sigue controlando la solicitud real.

**¿Por qué se usa POST para una lectura?**
Para llevar filtros complejos en un cuerpo. Esta operación no crea un objeto de aprendizaje, no inscribe a un alumno ni conserva la consulta.

**¿Se ajustan los filtros de POST en data.attributes?**
No. Utilice un objeto JSON plano con claves de puntos literales, como se muestra en la sección 13. Coloque incluir, ordenar y paginar en la dirección URL.

**¿Puedo consultar el catálogo en nombre de cualquier alumno añadiendo un ID de usuario?**
No con estos caminos. La semántica del alumno se refiere al alumno autenticado. Una llamada al inventario de administradores no equivale a la vista de ese alumno.

**¿Cómo puedo obtener todos los cursos de un catálogo?**
Utilice /learningObjects con filter.catalogIds, filter.loTypes=course y la secuencia de solicitud del cursor. /catalogs/{id} son metadatos de catálogo, no una lista de contenido completo incrustada.

**¿Por qué faltan programas de aprendizaje?**
Solicite el programa de aprendizaje de forma explícita y compruebe filter.ignoreEnhancedLP, que establece el valor predeterminado en true. A continuación, compruebe la visibilidad de la publicación, el uso compartido y el alumno.

**¿El tamaño máximo de página es 10 o 100?**
Use 10 como tamaño de página estándar, especialmente con `include`. Algunas solicitudes de lista/consulta pueden permitir hasta 100 sin `include`. Compruebe el punto final en la referencia de la API Swagger y pruebe la solicitud más grande antes de utilizarla. Los lotes de ID siguen estando limitados a 10.

**¿Puedo guardar el cursor final para buscar únicamente los objetos nuevos del mañana?**
Inicie una nueva digitalización para cada ejecución programada o utilice un flujo de trabajo de cambio/sincronización compatible. Un filtro de fecha de creación no proporciona un registro completo de los cambios o eliminaciones posteriores.

**¿Membrecía=true significa que debo mostrar un botón Inscribirme?**
No por sí mismo. Solo indica que el curso pertenece a un catálogo visible para el alumno. Compruebe la disponibilidad de la instancia y el flujo de trabajo de inscripción/elegibilidad admitido.

**¿Por qué membership=false no devuelve un error de objeto que falta?**
El punto final asigna intencionadamente ID de curso que no son miembros, que faltan y de otras cuentas a false, conservando las claves solicitadas sin revelar si un curso existe en otro lugar.

**¿Puedo usar la operación de suscripción para un programa de aprendizaje?**
No. Solo acepta ID de curso públicos.

**¿En qué se diferencian los campos de administrador y de alumno?**
Los modelos publicados son específicos de cada función. Por ejemplo, la relación y duración de inscripción de objetos de aprendizaje son solo para alumnos; adaptiveConfigs es solo para el administrador en la referencia de la API Swagger.

**¿Por qué un objeto de aprendizaje desconocido devuelve 400?**
La API suele notificar objetos no disponibles o invisibles con HTTP 400. Inspect los detalles de la respuesta y cualquier código; no confíe sólo en el 404.

**¿Todos los errores son solo errores y detalles?**
No. Las formas de referencia y de error real difieren. Controle el estado real y el código de nivel superior disponible/título/origen o metadiagnósticos, y tolere los errores de gateway/no JSON.

**¿Puedo mostrar catálogos a los visitantes anónimos del sitio mediante un token de alumno?**
La referencia pública indica explícitamente que las API de alumno no se deben usar tal cual para el acceso de usuario compartido o sin sesión iniciada. Utilice un producto/flujo de trabajo compatible y confirme los requisitos de licencias/seguridad con Adobe.

**¿El idioma o sortLanguage traduce los nombres de los cursos?**
No. El flujo de trabajo de autor debe proporcionar las traducciones. La interfaz de usuario selecciona una entrada localizedMetadata y aplica un retroceso deliberado.

**¿Puedo descargar todo el contenido de una imagen devuelta o una URL de inicio?**
Una dirección URL devuelta no es un permiso general para redistribuir contenido, y algunas direcciones URL de medios/inicio pueden estar firmadas o ser temporales. Siga las reglas de licencia y la API de contenido/reproductor correspondientes.

**¿La obtención de objetos de aprendizaje alternativos de origen completa el objeto de aprendizaje de destino?**
No. Descubre alternativas configuradas; la finalización es un flujo de trabajo de logros de alumnos independiente.

**¿Es posible configurar el uso compartido del catálogo y la creación de cursos mediante estas siete operaciones?**
No. Leen los datos de detección/consulta. Utilice la interfaz de usuario del administrador o autor correspondiente o las API compatibles documentadas por separado para los cambios.

## Recursos adicionales

Sigue desarrollando tu integración con estos recursos de Adobe Learning Manager:

- [Manual del desarrollador: autenticación, modelos de API, parámetros y ejemplos](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual).
- [Referencia de la API Swagger por región](#test-in-the-swagger-api-reference). Seleccione el rol que coincida con su aplicación.
- [Agregar y administrar usuarios](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/user-management/add-users-user-groups).
- [Configurar catálogos y uso compartido](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/catalogs).
- [Crear cursos y configurar instancias](https://experienceleague.adobe.com/en/docs/learning-manager/using/authors/courses).
- [Configurar interacción](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/gamification).

Para un error persistente, póngase en contacto con el servicio de asistencia de Adobe Learning Manager e indique el punto final, los ID de cuenta o registro afectados, el estado de la respuesta y los detalles del error censurado. No incluya nunca tokens de acceso ni secretos de cliente.
