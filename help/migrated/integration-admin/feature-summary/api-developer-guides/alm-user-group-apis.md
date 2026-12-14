---
title: 'API de grupo de usuarios de Adobe Learning Manager: Guía del desarrollador'
description: Organizar audiencias de alumnos y administrar flujos de trabajo de pertenencia a grupos de usuarios admitidos.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: user group
guide_version: v3
endpoint_count: 12
http_methods:
  - GET
  - POST
  - PUT
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '15326'
ht-degree: 3%
---

# API de grupos de usuarios de Adobe Learning Manager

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
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |

Organiza audiencias de alumnos y mantén los abonos de grupo admitidos alineados con tus aplicaciones mediante las API de grupos de usuarios de Adobe Learning Manager. Recupere grupos, cree grupos personalizados con un conjunto inicial de usuarios, actualice los detalles del grupo y agregue o quite miembros directos mediante solicitudes sincrónicas o asincrónicas.

Esta guía trata las 12 operaciones de **grupo de usuarios** en la referencia de API. En él se explica el acceso de alumnos y administradores por separado, los formatos de solicitud, los límites de información relacionada, la configuración de la cuenta y la resolución de problemas.

**Antes de comenzar:** Registre la aplicación con los permisos de OAuth necesarios. Utilice una cuenta de prueba y grupos de prueba para la creación, las actualizaciones, los cambios de pertenencia y la eliminación. Todos los ID y UUID de ejemplo son valores ficticios; sustitúyalos por valores autorizados de su cuenta. Los ejemplos ilustran las formas de solicitud y respuesta, no la promesa de que una solicitud se realizará correctamente con los valores de ejemplo.

## Índice

1. [Ámbito y asignación de recursos](#scope-and-resource-map)
2. [Referencia rápida y matriz de funciones](#quick-reference-and-role-matrix)
3. [Configuración de administrador e integración](#administrator-and-integration-setup)
4. [Autenticación, regiones y seguridad de escritura](#authentication-regions-and-write-safety)
5. [Solicitudes, paginación, ordenación e incluye](#requests-pagination-sorting-and-includes)
6. [Referencia de campo de recurso](#resource-field-reference)
7. [Extremo 1: GET /userGroups](#endpoint-1)
8. [Extremo 2: POST /userGroups](#endpoint-2)
9. [Extremo 3: GET /userGroups/search](#endpoint-3)
10. [Extremo 4: GET /userGroups/{id}](#endpoint-4)
11. [Extremo 5: PUT /userGroups/{id}](#endpoint-5)
12. [Extremo 6: DELETE /userGroups/{id}](#endpoint-6)
13. [Extremo 7: POST /userGroups/{id}/users](#endpoint-7)
14. [Extremo 8: DELETE /userGroups/{id}/users](#endpoint-8)
15. [Extremo 9: POST /async/userGroups/{id}/users](#endpoint-9)
16. [Extremo 10: DELETE /async/userGroups/{id}/users](#endpoint-10)
17. [Extremo 11: GET /userGroups/{userGroupId}/userGroups](#endpoint-11)
18. [Extremo 12: GET /users/{userId}/userGroups](#endpoint-12)
19. [Seguimiento de finalización asincrónica](#track-asynchronous-completion)
20. [Solucionar errores](#troubleshoot-errors)
21. [Notas importantes de uso](#important-usage-notes)
22. [Crear flujos de trabajo comunes](#build-common-workflows)
23. [Prepararse para el inicio](#prepare-for-launch)
24. [Preguntas más frecuentes](#faq)
25. [Recursos adicionales](#additional-resources)

## Ámbito y asignación de recursos

Un grupo de usuarios organiza a los usuarios en una audiencia. Otros flujos de trabajo de ALM pueden utilizar un grupo, como el uso compartido de catálogos, las recomendaciones, los informes o las asignaciones de aprendizaje. La creación o la unión a un grupo no establece, por sí sola, que un alumno pueda acceder a un catálogo o esté inscrito en un curso de formación concreto.

| Recurso o concepto | Significado | Distinción importante |
| --- | --- | --- |
| `userGroup` | Grupo identificado por su ID de grupo específico de cuenta | Un grupo no es un perfil de usuario ni una inscripción |
| Grupo generado automáticamente | Un grupo mantenido desde roles del sistema o atributos de usuario | Estas API no proporcionan una forma de reescribir sus reglas ni de hacerlas editables |
| Grupo personalizado | Un grupo creado por el administrador | Las actualizaciones de metadatos compatibles y la eliminación de grupos requieren un grupo personalizado editable |
| Miembro directo | Un usuario incluido explícitamente en la lista de usuarios directos del grupo | La pertenencia directa difiere de la pertenencia heredada a través de los grupos incluidos |
| Grupo incluido | Grupo utilizado como parte de los criterios de pertenencia de otro grupo | El extremo del grupo secundario devuelve elementos secundarios inmediatos, no una jerarquía recursiva completa |
| Usuario o grupo excluidos | Excepción configurada en los criterios del grupo | Eliminar un usuario directo mediante estas API no crea una exclusión |
| `userGroupSearchResult` | Un resultado de búsqueda de grupo ligero | Leer los detalles del grupo para recuperar todos los atributos del grupo |
| Solicitud asíncrona | Un lote de cambios de pertenencia enviado | Un `event_id` inmediato reconoce el envío; la finalización se notifica por separado |

La IU de administración admite conjuntos de inclusión, conjuntos de exclusión y reglas de combinación de grupos más allá de los cuerpos de escritura de esta guía. No envíe criterios no documentados, ID de grupo en lugar de ID de usuario ni direcciones de correo electrónico en un campo de identificador de usuario.

**La API relacionada fuera de esta etiqueta:** `GET /userGroups/{userGroupId}/users` pertenece a la familia de API **user**. Es una membrecía de administrador leída y es útil para confirmar la membrecía efectiva. No es una operación adicional en esta guía de 12 operaciones. Sus permisos y la paginación deben comprobarse en la referencia de la API de usuario.

## Referencia rápida y matriz de funciones

Las rutas siguientes son relativas al host regional de la cuenta seguido de `/primeapi/v2`. Los nombres de clave de parámetros y JSON distinguen mayúsculas de minúsculas. No admitido significa que la operación no está publicada para esa función; al sustituir el ID propio del alumno, no está disponible una operación de administrador.

| # | Operación | Contexto del alumno | Contexto de administrador | Correcto |
| --- | --- | --- | --- | --- |
| 1 | `GET /userGroups` | No admitido | `admin:read` | 200, lista de grupos |
| 2 | `POST /userGroups` | No admitido | `admin:write` | 201, grupo creado |
| 3 | `GET /userGroups/search` | No admitido | `admin:read` | 200, lista de resultados de búsqueda |
| 4 | `GET /userGroups/{id}` | No admitido | `admin:read` | 200, grupo |
| 5 | `PUT /userGroups/{id}` | No admitido | `admin:write` | 200, grupo actualizado |
| 6 | `DELETE /userGroups/{id}` | No admitido | `admin:write` | 204, sin cuerpo de respuesta |
| 7 | `POST /userGroups/{id}/users` | No admitido | `admin:write` | 204, sin cuerpo de respuesta |
| 8 | `DELETE /userGroups/{id}/users` | No admitido | `admin:write` | 204, sin cuerpo de respuesta |
| 9 | `POST /async/userGroups/{id}/users` | No admitido | `admin:write` | 200, identificador de presentación |
| 10 | `DELETE /async/userGroups/{id}/users` | No admitido | `admin:write` | 200, identificador de presentación |
| 11 | `GET /userGroups/{userGroupId}/userGroups` | No admitido | `admin:read` | 200, grupos de niños inmediatos |
| 12 | `GET /users/{userId}/userGroups` | `learner:read`, solo uno mismo | `admin:read`, destino con ámbito de cuenta | 200, lista de grupos |

### Tasas y permisos

| Operación y función | Tarifa específica de operación publicada |
| --- | --- |
| Adición asíncrona, administrador | 500 solicitudes por hora |
| Eliminación asíncrona, administrador | 500 solicitudes por hora |
| Grupos de usuarios, alumno | 15 solicitudes por minuto |
| Todas las demás combinaciones de funciones y operaciones de esta guía | No publicado; esto no significa un uso ilimitado |

Los ámbitos de OAuth son concesiones de aplicaciones, no funciones de cuentas. Un administrador de integración registra la aplicación y selecciona sus ámbitos; las comprobaciones efectivas del usuario, la cuenta, la función y las operaciones específicas del token siguen siendo válidas. El acceso de administrador no es un superconjunto universal del comportamiento del alumno. En concreto, `filter.announcedGroupsOnly` solo se publica para la lectura de la suscripción del alumno.

## Configuración de administrador e integración

### Preparar grupos y usuarios

1. Como **administrador**, seleccione **Usuarios > Grupos de usuarios**. Identifique el grupo deseado y si se genera automáticamente o es personalizado.
2. Para crear un nuevo grupo en la interfaz de usuario, selecciona **Agregar**, escribe el nombre y la descripción, y configura **Incluir alumnos** y cualquier criterio de **Excluir alumnos**. Utilice la interfaz de usuario cuando necesite reglas de inclusión, exclusión o AND/OR basadas en grupos que no estén representadas por estos cuerpos de escritura públicos.
3. Confirme los usuarios de destino en **Usuarios** y la población interna o externa adecuada. Las solicitudes de API utilizan ID de usuario numéricos representados como cadenas, no direcciones de correo electrónico ni UUID definidos por el cliente.
4. Para la creación de API, elija entre 1 y 100 usuarios ACTIVOS distintos en la misma cuenta. Los grupos existentes pueden tener más miembros; 100 es el límite inicial de usuarios para esta solicitud de creación, no un tamaño de grupo máximo.
5. Antes de modificar un grupo existente, confirme su estado actual, editabilidad, inclusiones directas y pertenencia heredada. No es necesario incluir directamente a un usuario que aparezca en la lista de miembros efectiva.
6. Si un directorio, integración de HR, importación de CSV u otro proceso de administrador controla los atributos del usuario, coordine los cambios con ese propietario. Los cambios en los atributos pueden afectar a los grupos generados automáticamente y a los grupos que dependen de ellos.

Lee [Grupos de usuarios en Adobe Learning Manager](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/user-management/user-group) para ver los flujos de trabajo de inclusión y exclusión admitidos en la interfaz de usuario.

### Registrar la aplicación

1. Como **administrador de integración**, abre **Aplicaciones > Registrar**.
2. Registre la aplicación con los dominios de redirección y los permisos necesarios para las operaciones planificadas. Seleccione acceso de lectura/escritura de administrador solo para flujos de trabajo administrativos de confianza.
3. Guarde la aplicación y complete el flujo de autorización de OAuth para la cuenta deseada y el rol efectivo.
4. Mantén los tokens administrativos en un backend de confianza. No exponga un servicio de reenvío que permita a un llamador que no sea de confianza enviar identificadores de usuario o grupo arbitrarios bajo su token de administrador.

Un autor no obtiene permiso para modificar un grupo mediante un curso de formación que lo utilice. Involucrar a un autor solo para comprobar la publicación de formación, el contenido del catálogo u otros requisitos previos de contenido para el flujo de trabajo de aprendizaje descendente.

### Dependencias de configuración

| Comprobación del propietario y la interfaz | Por qué es importante | Qué no reemplazan estas API |
| --- | --- | --- |
| Administrador: Usuarios > Grupos de usuarios | Estado del grupo, estado personalizado frente a estado generado automáticamente, usuarios directos, reglas de inclusión y exclusión | El editor completo de reglas de grupo |
| Administrador: Usuarios | Corregir la cuenta, la identidad del usuario y el estado ACTIVO de los usuarios de creación inicial | Registro, activación o administración de identidades de usuarios |
| Administrador: Catálogos > catálogo seleccionado > Compartir internamente | El público con el que se comparte un catálogo | Creación, habilitación o publicación de contenido de catálogos |
| Administrador: Anuncios > Recomendación | Recomendaciones publicadas o programadas dirigidas al grupo | Publicación de todos los tipos de anuncios |
| Administrador de integración: Aplicaciones | Ámbito de aplicación de OAuth y autorización de cuenta | Otorgar funciones de cuenta simplemente cambiando una solicitud |
| Administrador de integración: Webhooks | URL de destino, autenticación, eventos de activación, activación y pruebas para obtener resultados asincrónicos | Tratar el envío como abono completado |
| Autor o administrador propietario del contenido: detalles de formación | Requisitos previos de contenido e instancia para una asignación o recomendación posterior | Permisos de grupos de usuarios o administración directa de suscripciones |

### Preparar el control de finalización asincrónico

Como **Administrador de integración**, seleccione **Webhooks > Agregar webhook**. Configure la dirección URL de destino, el método de autenticación compatible, los eventos desencadenantes relevantes y **Estado de activación**. Use **Probar webhooks** para probar la conectividad del listener y, a continuación, complete una solicitud de abono a cuenta de prueba real y compruebe su devolución de llamada.

Los eventos de finalización son:

- `RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED`
- `RESPONSE:ASYNCAPI_USERGROUP_USER_REMOVED`

Una prueba de conectividad de webhook correcta no es prueba de que un lote de suscripciones concreto haya finalizado. Consulte [Seguimiento de la finalización asincrónica](#track-asynchronous-completion).

## Autenticación, regiones y seguridad de escritura

### Prueba en la referencia de la API Swagger

Utilice la región asignada de su cuenta para las solicitudes de autorización y de API. Los vínculos que figuran a continuación proporcionan puntos de entrada regionales; no suponga que al seleccionar una región diferente se mueve su cuenta o que cada región tiene el mismo comportamiento.

| Región Cuenta | Referencia de API Swagger | Host de API |
| --- | --- | --- |
| US | [Abrir la referencia de la API de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Abrir la referencia de la API de la UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Abrir la referencia de API de APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Francia | [Abrir la referencia de la API de Francia](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Abra la referencia de la región de cuenta. En **Seleccionar rol**, elige **Alumno** o **Administrador** para la operación que desees usar.
2. Seleccione **Autorizar** y autorice la cuenta coincidente. El selector de funciones cambia la referencia mostrada; no cambia los permisos de un token existente.
3. Expanda **grupo de usuarios**, abra la operación e introduzca los valores necesarios. Para una solicitud body-bear, utilice su ejemplo JSON independiente después de reemplazar los ID ficticios y el texto.
4. Seleccione **Probar!**. Envía una solicitud real y puede cambiar o eliminar un grupo o cambiar su abono.
5. Inspect **Request URL**, el valor **Curl** generado, el estado HTTP y la respuesta. Confirme el host regional y el método/ruta exactos. Nunca comparta el valor o la respuesta de Curl generados sin eliminar tokens, información personal y datos de grupo confidenciales.

Utilice una cuenta de prueba para los cambios. Los ejemplos de solicitudes de EE. UU. de esta guía ilustran el trazado y la forma; reemplace el host cuando su cuenta utilice otra región y compruebe la referencia de esa región antes de utilizarla.

### Encabezados

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Para solicitudes con un cuerpo JSON, también envíe:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

La referencia de API publica este tipo de medios para las operaciones de esta guía. Utilice los encabezados y la forma del cuerpo de la operación en lugar de suponer que se aplica un ejemplo general de JSON de otra familia de API.

### Privacidad y cambios seguros

Los nombres de los grupos y los miembros pueden revelar la estructura de la organización o información personal. Restrinja las exportaciones y los registros a los fines aprobados. No exponga tokens de administrador, perfiles de miembro completos, credenciales de webhook ni detalles de solicitud de diagnóstico.

Antes de una escritura, registre el grupo, los usuarios y la acción deseados en la aplicación. Después de un tiempo de espera ambiguo, compruebe el resultado del envío o la pertenencia antes de volver a intentarlo. Un ID de correlación no es una promesa de prevención de solicitudes duplicadas. Evite las ediciones simultáneas en el mismo grupo cuando necesite resultados predecibles y vuelva a leer el estado final.

La eliminación de un grupo es diferente de la eliminación de usuarios. Cambiar la pertenencia a grupos es diferente de inscribirse o darse de baja. Compruebe las dependencias de catálogo, recomendación, asignación e informes descendentes antes de cambiar una audiencia de producción.

## Solicitudes, paginación, ordenación e incluye

### Formatos de cuerpo

| Operación | Formato de solicitud | Regla clave |
| --- | --- | --- |
| Crear grupo | JSON plano: `name`, `description` opcional, matriz `data` requerida | Cada identificador es `{"type":"user","id":"48213"}`; no hay envoltorio `attributes` |
| Actualizar grupo | JSON plano: `name` o `description` | No incluya `data`, ni siquiera como una matriz vacía |
| Agregar o quitar miembros directos | Objeto JSON con una matriz `data` | Esto incluye las solicitudes de abono de DELETE |
| Agregar o quitar miembros asincrónicos | Objeto JSON con `data` requerido y `metadata` opcional | El envío devuelve `event_id`; el estado final es independiente |
| operaciones de GET y grupo de DELETE | No hay cuerpo | Utilizar la ruta de acceso publicada y los parámetros de consulta |

No hay operaciones de escritura de sólo consulta ni operaciones de PATCH en esta etiqueta. Tanto el PUT como las operaciones de DELETE de los miembros merecen los mismos pasos de preparación y confirmación del órgano que el POST.

**Nota de referencia de la API:** El modelo de cuerpo generado puede mostrar campos de tipo de recurso `id/type/attributes` incluso cuando su ejemplo utilice un cuerpo plano. Utilice los cuerpos específicos de la operación de esta guía. Una respuesta `userGroup` no es una carga de creación o actualización.

### Paginación y ordenación

| Lista | Paginación | Predeterminado | Ordenar valores |
| --- | --- | --- | --- |
| Grupos de cuentas | Desplazamiento | `page[offset]=0`, `page[limit]=10` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| Búsqueda de grupos | Cursor | No hay cursor inicial; `page[limit]=10` | `name`, `-name` |
| Grupos secundarios inmediatos | Desplazamiento | `page[offset]=0`, `page[limit]=10` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| Grupos de usuarios, ambas funciones admitidas | Desplazamiento | `page[offset]=0`, `page[limit]=10` | `name`, `-name` |

La ordenación predeterminada es `name`. El signo menos inicial solicita el orden descendente. No sustituya las clasificaciones de ID de API de usuario ni las clasificaciones de puntuación de recomendación no admitidas.

Empieza con una llamada limpia y un tamaño de página de 10. Siga a `links.next` cuando se devuelva, conservando la cuenta, el usuario, la función, la ordenación y los filtros. Las listas de desplazamiento pueden devolver una página completa final seguida de una página vacía. Compruebe los metadatos de respuesta y protéjase contra los vínculos repetidos. Los cambios durante una digitalización pueden mover los resultados; reconciliar por tipo de recurso e ID en lugar de suponer una instantánea estable.

Para la búsqueda, pase el cursor devuelto dentro de la misma secuencia de solicitud. **Un cursor no es un punto de comprobación de sincronización duradero, fuente de eliminación o flujo de cambio de una sola vez.** Inicie una nueva secuencia para una digitalización posterior. No cree ni descodifique un cursor de búsqueda.

La ruta de acceso `filter.announcedGroupsOnly=true` del alumno omite `page[offset]` y `page[limit]`: devuelve todos los grupos calificados en una respuesta y los valores de paginación aparecen sólo en los vínculos de respuesta. No utilice esa respuesta filtrada como exportación paginable en toda la cuenta.

### Límites y valores permitidos

| Elemento | Límite o comportamiento | Guía de integración |
| --- | --- | --- |
| Tamaño de página predeterminado | 10 | Los ejemplos conservan este tamaño inicial portátil |
| Tamaño de página sin `include` | Hasta 100 para estas operaciones de lista | Las descripciones de referencia todavía pueden indicar 10; tramitar una solicitud mayor rechazada y reducir a 10 |
| Valor de consulta `include` no vacío | Tapón de página genérico de 10; no se admite la expansión en esta familia | Omitir `include` por completo |
| `ids` en la lista de grupos de cuentas | Como máximo, 10 ID separados por comas | La paginación se omite; no combinar ID con filtros para un comportamiento portátil |
| Usuarios iniciales al crear | 1-100 usuarios ACTIVOS distintos de la misma cuenta | No es el número máximo de miembros que puede contener un grupo |
| Lote de usuarios asíncronos | Hasta 20 identificadores de forma predeterminada | Mantener los lotes dentro del tamaño documentado de 20 usuarios |
| Metadatos asíncronos | Hasta 50 entradas y 1000 caracteres de clave/valor combinados de forma predeterminada | Utilice claves de cadena y valores de cadena no nulos, con espacio para datos de correlación |
| Grupos personalizados activos en una cuenta | La creación comprueba un límite de 15 000 | Pida al administrador que revise los grupos personalizados no utilizados antes de solicitar otro |
| `filter.readOnly` | `true` o `false` | Publicado en listas de cuentas y grupos secundarios |
| `filter.states` | `Active` o `Deleted` | Un valor de filtro de estado publicado; sensible a mayúsculas |
| `filter.announcedGroupsOnly` | Booleano, predeterminado `false` | Publicado solo en solicitudes de grupos de usuarios de alumnos |

Los valores de desplazamiento y límite no deben ser negativos; utilice un límite positivo en las solicitudes normales. No se publica aquí el desplazamiento máximo para toda la familia. No copie el límite de desplazamiento de la API de usuario ni considere la ausencia de un límite publicado como capacidad de exportación ilimitada. Una página grande no incluida no genera un límite de lotes de Id. explícito o cuerpo de escritura.

Los identificadores numéricos que faltan se pueden omitir en los resultados de la lista. Los identificadores mal formados, las consultas no válidas, los errores de permisos y los registros no disponibles no son intercambiables. Una respuesta 200 vacía no prueba que un catálogo, un usuario o todos los identificadores de grupo solicitados fueran válidos.

### Incluir soporte por operación y rol

Ninguna operación de esta etiqueta publica `include`. Los dos modelos de respuesta no tienen relaciones expandibles. En la tabla se distingue una operación no admitida de una operación admitida sin soporte de inclusión.

| Operación | Asistencia incluida del alumno | Compatibilidad con inclusión de administrador |
| --- | --- | --- |
| `GET /userGroups` | Operación no admitida | No admitido |
| `POST /userGroups` | Operación no admitida | No admitido |
| `GET /userGroups/search` | Operación no admitida | No admitido |
| `GET /userGroups/{id}` | Operación no admitida | No admitido |
| `PUT /userGroups/{id}` | Operación no admitida | No admitido |
| `DELETE /userGroups/{id}` | Operación no admitida | No admitido |
| `POST /userGroups/{id}/users` | Operación no admitida | No admitido |
| `DELETE /userGroups/{id}/users` | Operación no admitida | No admitido |
| `POST /async/userGroups/{id}/users` | Operación no admitida | No admitido |
| `DELETE /async/userGroups/{id}/users` | Operación no admitida | No admitido |
| `GET /userGroups/{userGroupId}/userGroups` | Operación no admitida | No admitido |
| `GET /users/{userId}/userGroups` | No admitido, solo uno mismo | No admitido |

Un valor `include` desconocido puede ser ineficaz en lugar de rechazarse sistemáticamente. No confíe en él, espere una matriz `included` o intente recuperar miembros del grupo mediante una ruta de acceso include inventada. El límite general de profundidad de inclusión de la API no crea ninguna ruta válida para estos recursos.

### Leer las claves de respuesta exactas

| Información | Un solo grupo | Lista de grupos o lista de búsqueda |
| --- | --- | --- |
| Recurso principal | Objeto `data` | Cada entrada de la matriz `data` |
| Identidad de recurso | `data.type` y `data.id` | `data[index].type` y `data[index].id` |
| Valores ordinarios | `data.attributes` | `data[index].attributes` |
| Continuación | No es una solicitud de detalle paginada | `links.next` cuando esté presente |
| Vinculación de recursos relacionados | No hay relaciones publicadas en estos modelos | No hay relaciones publicadas en estos modelos |
| Objetos relacionados expandidos | No se admite la expansión de `included` | No se admite la expansión de `included` |

`userCount` es un atributo, no una lista de usuarios. La matriz `data` de un cuerpo de creación es una entrada, no una relación de respuesta. La asincrónica `metadata` pertenece al lote enviado, no al recurso de grupo.

Hacer coincidir los recursos por **(tipo, id)** al mantener un almacén de recursos. Un resultado de búsqueda y un grupo completo pueden tener el mismo ID pero tipos diferentes: `userGroupSearchResult` frente a `userGroup`. No sobrescriba el grupo completo con el registro de búsqueda más pequeño simplemente porque coincidan los ID.

### Comience limpio, luego recupere más información deliberadamente

1. Recupere la lista compatible o la operación de detalle sin `include`. Confirme el llamador y lea los `type`, `id` y `attributes` principales.
2. Para obtener un resultado de búsqueda, utilice el ID de grupo devuelto en la operación de detalle de grupo del administrador. Se trata de una solicitud autorizada por separado, no de una ampliación incluida.
3. Para elementos secundarios inmediatos, utilice el extremo del grupo secundario. No suponga que devuelve todos los descendientes o crea una relación de grupo en JSON.
4. Para los miembros efectivos, utilice la API de usuario de administrador `GET /userGroups/{userGroupId}/users` documentada por separado. Un alumno no puede utilizar una inclusión para adquirir este acceso de solo administrador.
5. Si un atributo no existe, no cree un valor predeterminado ni concluya que el objeto subyacente no existe. Controle los valores opcionales y no disponibles y lea el recurso autorizado correspondiente.

No hay rutas de inclusión anidadas ni modelos de relación polimórficos en esta familia. La progresión correcta es una respuesta limpia seguida de la solicitud compatible adecuada, no una inclusión separada por puntos más profunda.

Llamada de administrador de limpieza:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Respuesta ilustrativa abreviada:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "readOnly": false,
      "state": "Active",
      "userCount": 2
    }
  }
}
```

Lea el nombre del grupo de `data.attributes.name`. Nada en esta respuesta es un vínculo `relationships.users` para expandir. Una clave `relationships` ausente no significa que el grupo no tenga miembros ni dependencias configuradas.

## Referencia de campo de recurso

### Grupo de usuarios

| Ubicación de JSON | Tipo | Significado y advertencia |
| --- | --- | --- |
| `id` | Cadena | Id. de grupo devuelto; no lo reemplace por un nombre, correo electrónico o UUID |
| `type` | Cadena | `userGroup` |
| `attributes.name` | Cadena | Nombre del grupo |
| `attributes.description` | Cadena | Descripción del grupo; puede estar ausente; la reserva de creación almacenada puede utilizar el nombre |
| `attributes.dateCreated` | Cadena | Marca de tiempo de creación en formato ISO 8601 cuando se devuelve |
| `attributes.readOnly` | Booleano | Si el grupo es de sólo lectura; `false` por sí solo no establece que se permita cada escritura |
| `attributes.state` | Cadena | Valores publicados `Active` y `Deleted` |
| `attributes.userCount` | Entero | Recuento de miembros del grupo cuando se suministre; no la lista de usuarios directos, una señal de finalización o un total de paginación |

Las dos referencias de función admitidas publican los mismos campos de grupo, pero el acceso del autor de la llamada, la selección y si los valores están disponibles siguen siendo importantes. No suponga que cada respuesta de escritura incluye el estado, la fecha de creación y el número de usuarios. Las etiquetas de referencia de API `userCount` se han aplicado; los clientes deben seguir gestionando su ausencia y no deben utilizarla para probar que se ha completado una solicitud asincrónica.

Solo se puede escribir en los campos de creación/actualización documentados y en las operaciones de suscripción. Los campos de respuesta como `state`, `readOnly`, `dateCreated` y `userCount` no son una interfaz de actualización general. La eliminación utiliza su propia operación.

### Resultado de búsqueda de grupo de usuarios

| Ubicación de JSON | Tipo | Significado y advertencia |
| --- | --- | --- |
| `id` | Cadena | Id. de grupo devuelto por la búsqueda; utilícelo para una solicitud de detalles autorizada |
| `type` | Cadena | `userGroupSearchResult`, no `userGroup` |
| `attributes.name` | Cadena | Nombre del resultado de búsqueda |
| `attributes.type` | Cadena | Se muestra en la referencia pero nunca se rellena en un resultado de búsqueda. No lo necesite ni deduzca permisos de él |

La búsqueda no devuelve la descripción, el estado, la editabilidad, el recuento de miembros o las relaciones del grupo completo como un registro garantizado. Lea los detalles del grupo antes de ofrecer una escritura.

### Identificadores asíncronos

La respuesta asincrónica inmediata es un objeto plano con `event_id`. No tiene envolvente de grupo `data`. El webhook utiliza `events[index].eventId` para la correlación de eventos y `events[index].data.status` para el resultado notificado. Consulte [Realizar un seguimiento de la finalización asincrónica](#track-asynchronous-completion) para ver el ejemplo de navegación completo.

## Extremo 1

**GET /userGroups**

`GET /userGroups` recupera los grupos para la cuenta. Utilícelo para seleccionar una audiencia, inspeccionar el estado y la editabilidad, o recuperar un pequeño conjunto de ID de grupo conocidos. No es un punto final de detección del alumno.

| Contexto | Permiso | Tarifa publicada | Disponibilidad |
| --- | --- | --- | --- |
| Administración | Ninguno para esta operación | No aplicable | No admitido |
| Administrador | `admin:read` | No publicado | Lectura de grupo con ámbito de cuenta |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Significado y valores permitidos |
| --- | --- | --- | --- |
| `page[offset]` | Consulta/entero | Opcional / 0 | Desplazamiento inicial; no negativo |
| `page[limit]` | Consulta/entero | Opcional / 10 | Tamaño de página; usar 10 inicialmente; consulte la nota límite no incluido |
| `ids` | ID de consulta/separados por comas | Opcional | Como máximo 10 ID de grupo; la paginación ordinaria no se respeta cuando se proporciona |
| `sort` | Consulta/cadena | Opcional / `name` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| `filter.readOnly` | Consulta/cadena | Opcional | `true` para grupos de solo lectura; `false` para grupos editables |
| `filter.states` | Consulta/cadena | Opcional | `Active` o `Deleted` |
| `catalogId` | Consulta/cadena | Opcional | Restringir la selección a los grupos asociados al catálogo |
| Cuerpo de la solicitud | Ninguno | No aplicable | No enviar JSON para este GET |

### Solicitud y respuesta limpias

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Respuesta ilustrativa abreviada de 200:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/userGroups?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "description": "Learners included in the safety onboarding cohort",
        "dateCreated": "2026-01-15T09:00:00.000Z",
        "readOnly": false,
        "state": "Active",
        "userCount": 2
      }
    }
  ]
}
```

Llamada filtrada para grupos editables activos:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?filter.readOnly=false&filter.states=Active&sort=name&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Llamada de ID conocido, separada del filtrado y la paginación:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?ids=73120,73121
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Paginación, ordenación e incluye

Use la paginación de desplazamiento para una lista normal y siga a `links.next` cuando esté presente. La ordenación predeterminada es el nombre ascendente; también se admiten ordenaciones de fecha de creación. Las solicitudes con `ids` omiten la paginación ordinaria. No se admite ninguna expansión de `include`.

**Nota de combinación de parámetros:** Los filtros se pueden omitir cuando se proporciona `ids`. No dependa de `ids` combinado con `catalogId`, `filter.readOnly` o `filter.states` para aplicar su selección. Utilice una búsqueda de solo ID e inspeccione los atributos devueltos, o realice una solicitud filtrada independiente. Los filtros no son un límite de autorización.

### Errores, advertencias y confirmación

- Si hay demasiados identificadores, un tamaño de página no válido, valores de paginación negativos y valores de ordenación/filtro no admitidos, se producirán errores de solicitud. Consulte [Errores de consulta y paginación](#query-and-pagination-errors).
- Un identificador numérico válido sin un grupo de cuentas coincidente se puede omitir en un resultado de ID. Comparar los ID solicitados con los ID devueltos; no trate una lista parcial como prueba de que se han encontrado todos.
- Una lista vacía filtrada por catálogo no es prueba de que el ID de catálogo sea válido. Confirme el catálogo por separado.
- Sin `filter.states`, la lista incluye grupos en estado Eliminado. Especifique `filter.states=Active` cuando el flujo de trabajo requiera grupos activos.
- Un recuento de grupos no es una lista de miembros directos. Utilice la API de usuario relacionada cuando necesite miembros efectivos.

1. **Desarrollador:** confirme los parámetros, valores, tamaño de página y función exactos; reintentar sólo después de corregir una solicitud no válida.
2. **Administrador:** compruebe **Usuarios > Grupos de usuarios** y compruebe la configuración **Compartir internamente** del catálogo seleccionado si se usa `catalogId`.
3. **Administrador de integración:** compruebe los permisos de la aplicación cuando la solicitud no esté autorizada. Un autor no puede conceder acceso de lectura de grupo.

## Extremo 2

**POST /userGroups**

`POST /userGroups` crea un grupo personalizado editable con una lista inicial de usuarios directos. No crea un grupo generado automáticamente ni acepta los criterios de regla completos de la interfaz de usuario.

| Contexto | Permiso | Tarifa publicada | Disponibilidad |
| --- | --- | --- | --- |
| Administración | Ninguno para esta operación | No aplicable | No admitido |
| Administrador | `admin:write` | No publicado | Crear un grupo personalizado de cuentas |

### Parámetros y campos de cuerpo

| Parámetro o campo | Ubicación/tipo | Obligatorio / predeterminado | Significado |
| --- | --- | --- | --- |
| Cuerpo de la solicitud | objeto JSON | Obligatorio | Objeto plano; no hay envoltorio `attributes` |
| `name` | Cuerpo/cadena | Obligatorio | Nombre de grupo no en blanco |
| `description` | Cuerpo/cadena | Opcional | Descripción; la descripción almacenada omitida o vacía puede volver al nombre |
| `data` | Cuerpo/conjunto | Obligatorio | De 1 a 100 identificadores de usuario distintos |
| `data[index].type` | Cuerpo/cadena | Obligatorio | Exactamente `user` |
| `data[index].id` | Cuerpo/cadena | Obligatorio | ID numérico de un usuario ACTIVO en la misma cuenta |
| Ruta de acceso o parámetros de consulta | Ninguno publicado | No aplicable | No agregue un ID de grupo, estado o definición de regla |

### Requisitos previos y valores que se van a reemplazar

1. **Administrador de integración:** confirme que la aplicación tiene permiso de escritura de administrador y un token autorizado para la cuenta deseada.
2. **Administrador:** confirma que los usuarios están ACTIVOS en la misma cuenta. Elija ID distintos y confirme que la cuenta tiene espacio para otro grupo personalizado activo.
3. Reemplace `48213` y `48214` por esos identificadores de usuario. Reemplace el nombre de muestra y la descripción por los detalles del grupo deseado.
4. Revise a la audiencia antes de enviar la solicitud. Esta operación crea un nuevo grupo; un nombre no es una clave de solicitud duplicada verificada.

Método y trazado:

```http
POST https://learningmanager.adobe.com/primeapi/v2/userGroups
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Cuerpo JSON independiente:

```json
{
  "name": "Safety cohort",
  "description": "Learners included in the safety onboarding cohort",
  "data": [
    {
      "type": "user",
      "id": "48213"
    },
    {
      "type": "user",
      "id": "48214"
    }
  ]
}
```

### Respuesta y confirmación

El éxito es **201 Created**, con un recurso `userGroup`. ALM devuelve el ID de grupo creado; no lo elija ni reutilice el ID de grupo de muestra siguiente.

Respuesta ilustrativa abreviada:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "description": "Learners included in the safety onboarding cohort",
      "readOnly": false
    }
  }
}
```

1. Registre el `data.id` devuelto y confirme `data.type=userGroup`.
2. Lea `GET /userGroups/{id}` con ese identificador devuelto y un token de lectura de administrador autorizado. Confirme el nombre almacenado, la descripción, el estado y la editabilidad.
3. Confirme los miembros efectivos mediante la API de usuario relacionada o **Administrador > Usuarios > Grupos de usuarios** y el número **No. de la entrada People**. Si no se ha actualizado una vista de abono independiente, vuelva a comprobarla antes de enviar solicitudes de creación duplicadas.

El límite de usuario inicial no es un límite de tamaño de grupo permanente. El grupo se crea como editable y personalizado; `state`, `readOnly`, `dateCreated`, `userCount`, los criterios de grupo y los grupos secundarios no son campos de creación controlados por el llamador. Una respuesta de escritura no necesita contener todos los campos que devuelve una lectura de detalle posterior.

### Paginación, ordenación e incluye

No aplicable a la creación. No hay un parámetro `include` o una variante de sólo consulta de esta solicitud.

### Errores y advertencias

La presencia de nombres y la lista inicial se comprueban antes de que los usuarios cumplan los requisitos. Las identificadores deben contener un tipo y un identificador, usar `type=user`, permanecer dentro de 100 entradas, usar identificadores de cadena numéricos y resolver el problema con el número solicitado de usuarios ACTIVOS de la misma cuenta. Por lo tanto, los identificadores duplicados pueden no pasar la comprobación del número de usuarios.

Consulte [Errores de creación](#creation-errors) y [Errores de cuerpo y identificador](#body-and-identifier-errors). Aquí no se especifican las longitudes máximas exactas de nombre/descripción ni una directiva de nombre duplicado; no cree una garantía de unicidad o desduplicación a su alrededor.

**Nota de referencia de API:** La referencia puede enumerar HTTP 200 y omitir la restricción de usuario inicial requerida. Prepárese para la respuesta de 2010 y utilice el cuerpo plano de arriba, incluyendo los usuarios requeridos.

## Extremo 3

**GET /userGroups/search**

`GET /userGroups/search` recupera resultados de búsqueda de nombre de grupo sencillos. Utilícelo para un flujo de selección de administrador y, a continuación, lea los detalles del grupo seleccionado antes de realizar una acción.

| Contexto | Permiso | Tarifa publicada | Disponibilidad |
| --- | --- | --- | --- |
| Administración | Ninguno para esta operación | No aplicable | No admitido |
| Administrador | `admin:read` | No publicado | Búsqueda de grupo de cuentas |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Significado y valores permitidos |
| --- | --- | --- | --- |
| `page[cursor]` | Consulta/cadena | Opcional | Cursor de continuación devuelto; omitir en la primera solicitud |
| `page[limit]` | Consulta/entero | Opcional / 10 | Tamaño de página; usar 10 inicialmente |
| `nameStartsWith` | Consulta/cadena | Opcional | Texto que buscar en los nombres de grupo |
| `sort` | Consulta/cadena | Opcional / `name` | `name` o `-name` |
| Cuerpo de la solicitud | Ninguno | No aplicable | Ningún cuerpo de JSON |

### Solicitud y respuesta limpias

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/search?nameStartsWith=Safety&page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Respuesta ilustrativa abreviada de 200:

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroupSearchResult",
      "attributes": {
        "name": "Safety cohort"
      }
    }
  ]
}
```

Una solicitud de detalle posterior utiliza el ID de grupo devuelto:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Paginación, ordenación e incluye

La búsqueda usa **paginación del cursor**, no `page[offset]`. Siga a `links.next` cuando esté presente o copie el cursor devuelto exactamente en la misma solicitud de búsqueda. Mantenga la consulta, la función, la cuenta, el tamaño de página y la ordenación sin cambios durante la continuación. No se admite la expansión de inclusión.

El parámetro se denomina `nameStartsWith`, mientras que la referencia describe la contención del nombre. No se debe dar por supuesto la coincidencia exacta de prefijos, mayúsculas y minúsculas, tokenización y subcadenas. Inspect devolvió nombres y probó los términos de búsqueda que necesita la aplicación en la cuenta de destino. Esta búsqueda no es una comprobación de unicidad de nombre exacto.

### Errores, advertencias y confirmación

- Controle los límites y valores de ordenación no válidos como se describe en [Errores de consulta y paginación](#query-and-pagination-errors).
- Mantenga intacto el cursor devuelto. El texto de error exacto de cursor caducado o con formato incorrecto no se especifica aquí; reinicie la búsqueda si ya no se puede continuar.
- No necesita `attributes.type` ni metadatos de grupo completos en un resultado de búsqueda. En su lugar, lea el grupo seleccionado.
- Un resultado de búsqueda no es prueba de que el grupo esté activo, editable, rellenado o permitido para la escritura propuesta.
- Los resultados de búsqueda y detalles de grupo no deben tratarse como una instantánea atómica.

1. **Desarrollador:** compruebe la consulta y los nombres devueltos, conserve el cursor correcto y lea el identificador de grupo seleccionado por separado.
2. **Administrador:** confirme el grupo en **Usuarios > Grupos de usuarios** si un resultado está ausente, obsoleto, eliminado o no es adecuado para el flujo de trabajo previsto.
3. **Administrador de integración:** compruebe la concesión de lectura del administrador de la aplicación en busca de solicitudes no autorizadas. No cambie las reglas de grupo para reparar un cursor mal formado.

## Extremo 4

**GET /userGroups/{id}**

`GET /userGroups/{id}` recupera un grupo en el contexto de cuenta del administrador. Utilícelo para confirmar los metadatos de grupo antes o después de una escritura.

| Contexto | Permiso | Tarifa publicada | Disponibilidad |
| --- | --- | --- | --- |
| Administración | Ninguno para esta operación | No aplicable | No admitido, incluidos los propios grupos de un alumno |
| Administrador | `admin:read` | No publicado | Detalle de grupo de cuentas |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Significado |
| --- | --- | --- | --- |
| `id` | Ruta / cadena | Obligatorio | ID de grupo devuelto por ALM para la cuenta |
| Cuerpo de la solicitud | Ninguno | No aplicable | Ningún cuerpo de JSON |
| Parámetros de consulta | Ninguno publicado para esta operación | No aplicable | Sin paginación, ordenación ni expansión de inclusión |

### Solicitud y respuesta limpias

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Respuesta ilustrativa abreviada de 200:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "description": "Learners included in the safety onboarding cohort",
      "dateCreated": "2026-01-15T09:00:00.000Z",
      "readOnly": false,
      "state": "Active",
      "userCount": 2
    }
  }
}
```

### Paginación, ordenación e incluye

No aplicable a esta lectura de un solo recurso. Un recuento no es una lista de miembros incrustada. Utilice el punto final del grupo secundario para elementos secundarios inmediatos y la API de usuario relacionada para miembros efectivos; no hay ninguna ruta include para ninguno de los dos.

### Errores, advertencias y confirmación

Un id. de grupo numérico de cuenta que falta o de otro tipo genera un error de objeto no encontrado, normalmente HTTP **400** con `code=OBJECT_DOESNT_EXIST` y título `Object doesn't exist`. No suponga HTTP 404. Consulte [Errores de estado y existencia de grupo](#group-existence-and-state-errors).

Un grupo legible puede seguir siendo Eliminado o de solo lectura. La legibilidad no autoriza cambios en los metadatos, eliminación de grupos ni cambios directos en los miembros. Confirme el destino exacto antes de escribir y vuelva a comprobar después de una respuesta ambigua.

1. **Desarrollador:** utiliza el identificador de grupo devuelto sin cambios y la cuenta regional correcta. Distinguir un objeto que falta del texto de identificador mal formado.
2. **Administrador:** busque el grupo en **Usuarios > Grupos de usuarios** y confirme su estado y su idoneidad para la operación.
3. **Administrador de integración:** corrija la autorización de la cuenta o el permiso de lectura de la aplicación cuando sea necesario. Un autor no puede invalidar el acceso al grupo.

## Extremo 5

**PUT /userGroups/{id}**

`PUT /userGroups/{id}` cambia el nombre o la descripción de un grupo personalizado editable. No reemplaza la pertenencia y no es una actualización general de todos los campos devueltos por un grupo leído.

| Contexto | Permiso | Tarifa publicada | Disponibilidad |
| --- | --- | --- | --- |
| Administración | Ninguno para esta operación | No aplicable | No admitido |
| Administrador | `admin:write` | No publicado | Grupos personalizados editables que no se eliminan |

### Parámetros y campos de cuerpo

| Parámetro o campo | Ubicación/tipo | Obligatorio / predeterminado | Significado |
| --- | --- | --- | --- |
| `id` | Ruta / cadena | Obligatorio | ID de grupo de destino |
| Cuerpo de la solicitud | objeto JSON | Obligatorio | Objeto plano que contiene los campos admitidos que se van a cambiar |
| `name` | Cuerpo/cadena | Opcional | Nuevo nombre que no está en blanco, cuando se proporciona |
| `description` | Cuerpo/cadena | Opcional | Nueva descripción; no se base en texto nulo o vacío para borrarlo |
| `data` | Cuerpo | No se permite cuando no es nulo | El abono debe utilizar las operaciones dedicadas de agregar o quitar |
| Parámetros de consulta | Ninguno publicado | No aplicable | Sin paginación, ordenación o expansión de inclusión |

### Requisitos previos y valores que se van a reemplazar

1. **Administrador:** lee el grupo y confirma que es un grupo personalizado editable en la cuenta correcta, no eliminado. Marque **Usuarios > Grupos de usuarios** cuando no esté seguro.
2. **Administrador de integración:** confirma el permiso de escritura del administrador de la aplicación. Una concesión de lectura no es suficiente para esta solicitud.
3. Reemplace `73120` por el identificador de grupo deseado. Reemplace el nombre/descripción de la muestra por valores aprobados. Envíe al menos un valor admitido que desee cambiar.
4. No incluya un contenedor `id` o `type`, datos de pertenencia, criterios, estado o recuentos en el cuerpo.

Método y trazado:

```http
PUT https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Cuerpo JSON independiente:

```json
{
  "name": "Safety cohort - West",
  "description": "Learners included in the western region safety cohort"
}
```

### Respuesta y confirmación

El éxito es **200 OK**, con un recurso de grupo. Respuesta ilustrativa abreviada:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort - West",
      "description": "Learners included in the western region safety cohort",
      "readOnly": false
    }
  }
}
```

1. Confirme que la respuesta `data.id` es igual al Id. de grupo de rutas de acceso.
2. Lea `GET /userGroups/73120` con permiso de lectura del administrador y confirme los valores almacenados.
3. Pida al administrador que compruebe el nombre y la descripción del grupo en **Usuarios > Grupos de usuarios** si el resultado mostrado difiere.

Los campos omitidos se dejan sin cambios. La descripción nula o vacía no es una operación de borrado fiable. Un objeto vacío no es una solicitud de cambio útil y puede dejar el grupo sin cambios. No utilice sólo una respuesta 200 como prueba de que se ha aplicado un campo no admitido.

### Paginación, ordenación e incluye

No aplicable. Esta operación no publica `include`. Realice un seguimiento con un GET de detalles autorizado para confirmar el resultado.

### Errores y advertencias

Se rechaza un campo `data` no nulo antes de que se compruebe el estado del grupo existente, incluso si `data` es `[]`. Se rechaza un nombre en blanco proporcionado. A continuación, las comprobaciones de grupo requieren un grupo existente, un estado no eliminado, editabilidad y un tipo de grupo personalizado.

Consulte [Errores de cuerpo y identificador](#body-and-identifier-errors) y [Errores de estado y existencia de grupo](#group-existence-and-state-errors). Si una respuesta menciona el tipo de grupo `HIGHER`, elija un grupo personalizado compatible; no se trata de un campo que enviar ni de una función que se pueda conceder.

La IU de administración puede admitir la edición de reglas más allá de esta operación. Utilice esa interfaz de usuario cuando necesite cambios en los criterios de inclusión o exclusión. No invente una ruta de PATCH ni convierta este cuerpo de PUT en una carga útil de estilo API de usuario.

## Extremo 6

**DELETE /userGroups/{id}**

`DELETE /userGroups/{id}` elimina un grupo personalizado editable cambiando su estado a Eliminado. Se trata de la administración del ciclo de vida del grupo, no de la eliminación de sus usuarios ni de una purga de datos de usuario.

| Contexto | Permiso | Tarifa publicada | Disponibilidad |
| --- | --- | --- | --- |
| Administración | Ninguno para esta operación | No aplicable | No admitido |
| Administrador | `admin:write` | No publicado | Grupos personalizados editables que aún no se han eliminado |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Significado |
| --- | --- | --- | --- |
| `id` | Ruta / cadena | Obligatorio | Grupo a eliminar |
| Cuerpo de la solicitud | Ninguno | No aplicable | **Ningún cuerpo** |
| Parámetros de consulta | Ninguno publicado | No aplicable | Sin paginación, ordenación ni inclusión |

### Requisitos previos y valores que se van a reemplazar

1. **Administrador:** confirma el propósito, el estado actual y la editabilidad del grupo en **Usuarios > Grupos de usuarios**. Antes de eliminar la audiencia, revise el uso compartido del catálogo dependiente, las recomendaciones, las asignaciones y los informes.
2. **Administrador de integración:** confirma el permiso de escritura del administrador y la autorización correcta de la cuenta.
3. Reemplace `73120` por el identificador de grupo y obtenga la aprobación de operador adecuada. No utilice esta solicitud para quitar los miembros seleccionados.

Solicitud, con **ningún cuerpo**:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Respuesta correcta:

```http
HTTP/1.1 204 No Content
```

### Confirmación

1. Tratar 204 sin cuerpo como un éxito; no intente analizar un objeto JSON de grupo a partir de él.
2. Lea los detalles del grupo o recupere los grupos eliminados con una solicitud de lectura autorizada por el administrador para confirmar su estado.
3. Pida al administrador que confirme el resultado deseado en **Usuarios > Grupos de usuarios** y revise la configuración descendente afectada. No suponga que la eliminación ha revertido cada inscripción o asignación anterior.

### Paginación, ordenación e incluye

No aplicable. No hay ningún recurso de respuesta que expandir ni compatibilidad con `include`.

### Errores y advertencias

El grupo debe existir en la cuenta, no estar ya eliminado, ser editable y ser un grupo personalizado compatible. La repetición de la eliminación puede devolver un error de grupo eliminado en lugar de otros 204. Compruebe el estado después de una respuesta incierta antes de volver a intentarlo.

Consulte [Errores de estado y existencia de grupo](#group-existence-and-state-errors). La referencia de API puede enumerar HTTP 200; controle la respuesta sin contenido 204 que se muestra aquí. No se publica ninguna operación de restauración en esta familia, así que no diseñe una restauración que simplemente escriba `state=Active`.

## Extremo 7

**POST /userGroups/{id}/users**

`POST /userGroups/{id}/users` agrega usuarios existentes a las inclusiones directas del grupo. Utilícelo para pequeños cambios en el abono administrativo interactivo. No añade otro grupo como secundario ni reemplaza las reglas de inclusión/exclusión.

| Contexto | Permiso | Tarifa publicada | Disponibilidad |
| --- | --- | --- | --- |
| Administración | Ninguno para esta operación | No aplicable | No admitido |
| Administrador | `admin:write` | No publicado | Grupos editables y no eliminados existentes |

### Parámetros y campos de cuerpo

| Parámetro o campo | Ubicación/tipo | Obligatorio / predeterminado | Significado |
| --- | --- | --- | --- |
| `id` | Ruta / cadena | Obligatorio | ID de grupo de destino |
| Cuerpo de la solicitud | objeto JSON | Obligatorio | Contiene una matriz `data` no vacía |
| `data` | Cuerpo/conjunto | Obligatorio | Identificadores de recursos de usuario; usar ID distintos |
| `data[index].type` | Cuerpo/cadena | Obligatorio | Exactamente `user` |
| `data[index].id` | Cuerpo/cadena | Obligatorio | Identificador numérico de un usuario válido de la cuenta |
| Parámetros de consulta | Ninguno publicado | No aplicable | Sin paginación, ordenación ni inclusión |

### Requisitos previos y valores que se van a reemplazar

1. **Administrador:** inspeccione las exclusiones e inclusiones directas del grupo de destino en **Usuarios > Grupos de usuarios**. El grupo debe poder editarse y no eliminarse.
2. Confirme que los registros de usuario son válidos y están disponibles en la cuenta. La adición rechaza usuarios eliminados. No utilice direcciones de correo electrónico ni UUID como ID.
3. **Administrador de integración:** confirma el permiso de escritura del administrador.
4. Reemplace `73120` por el identificador de grupo y `48215` por el usuario que se va a agregar. No envíe a un usuario ya incluido explícitamente como miembro directo a través de esta operación sincrónica.

Método y trazado:

```http
POST https://learningmanager.adobe.com/primeapi/v2/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Cuerpo JSON independiente:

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

Respuesta correcta:

```http
HTTP/1.1 204 No Content
```

### Confirmación

1. Acepte una respuesta 204 sin intentar el análisis JSON.
2. Lea a los miembros efectivos a través de la API de usuario relacionada `GET /userGroups/{userGroupId}/users` o abra **Usuarios > Grupos de usuarios** y seleccione el número **No. de la entrada People**.
3. Si el usuario no aparece, solicite al administrador que inspeccione las reglas de inclusión y exclusión del grupo. No se debe utilizar una inclusión directa para prometer que se ha invalidado una exclusión configurada.
4. Después de agotarse el tiempo de espera, inspeccione la pertenencia antes de repetir el POST; la API síncrona puede rechazar un usuario ya incluido directamente.

### Paginación, ordenación e incluye

No aplicable a la escritura. No se admite `include`. Una lectura utilizada para la confirmación tiene su propia paginación, que debe seguirse para localizar al usuario.

### Errores y advertencias

Las comprobaciones de estructura corporal y tipo de identificador pueden fallar antes de las comprobaciones de estado o existencia de grupo. El grupo y los usuarios deben ser válidos, la lista no debe estar vacía y todos los registros de usuario proporcionados deben poder resolverse. La adición sincrónica rechaza los identificadores ya incluidos directamente con `INVALID_EXISTENT_USERIDS` y los usuarios eliminados con `INVALID_UNPORCESSABLE_USER`. Conserve estos identificadores exactos cuando maneje un error.

Consulte [Errores de cuerpo y identificador](#body-and-identifier-errors), [Errores de estado y existencia de grupo](#group-existence-and-state-errors) y [Errores de pertenencia](#membership-errors).

No se especificó aquí un límite máximo de lote de suscripciones sincrónicas. No copie el límite de creación de 100 o el límite asíncrono de 20 como una asignación sincrónica garantizada. Utilice solicitudes probadas pequeñas para el flujo de trabajo por lotes asincrónico documentado. La referencia puede enumerar HTTP 200; la adición síncrona correcta devuelve sin contenido 204.

## Extremo 8

**DELETE /userGroups/{id}/users**

`DELETE /userGroups/{id}/users` quita usuarios de las inclusiones directas del grupo. No es una operación de eliminación de usuario y no crea una regla de exclusión para los usuarios heredados a través de los grupos incluidos.

| Contexto | Permiso | Tarifa publicada | Disponibilidad |
| --- | --- | --- | --- |
| Administración | Ninguno para esta operación | No aplicable | No admitido |
| Administrador | `admin:write` | No publicado | Grupos editables y no eliminados existentes con los usuarios directos especificados |

### Parámetros y campos de cuerpo

| Parámetro o campo | Ubicación/tipo | Obligatorio / predeterminado | Significado |
| --- | --- | --- | --- |
| `id` | Ruta / cadena | Obligatorio | ID de grupo de destino |
| Cuerpo de la solicitud | objeto JSON | Obligatorio | El DELETE **requiere un cuerpo** en esta operación de suscripción |
| `data` | Cuerpo/conjunto | Obligatorio | Lista no vacía de identificadores de usuario directo que quitar |
| `data[index].type` | Cuerpo/cadena | Obligatorio | Exactamente `user` |
| `data[index].id` | Cuerpo/cadena | Obligatorio | Id. de usuario numérico; debe resolverse y ser incluido directamente |
| Parámetros de consulta | Ninguno publicado | No aplicable | Sin paginación, ordenación ni inclusión |

### Requisitos previos y valores que se van a reemplazar

1. **Administrador:** compruebe el grupo en **Usuarios > Grupos de usuarios**. Confirme que cada usuario solicitado está incluido directamente, no simplemente un miembro efectivo a través de un hijo u otro grupo incluido.
2. Asegúrese de que la eliminación no deje un grupo sin usuarios directos ni grupos incluidos. Si ya no necesita a toda la audiencia, revise el flujo de trabajo de eliminación de grupos por separado en lugar de eliminar su último usuario directo.
3. **Administrador de integración:** confirma el permiso de escritura del administrador y garantiza que cualquier proxy o cliente conserve los cuerpos de solicitud del DELETE.
4. Reemplace `73120` por el identificador de grupo y `48215` por un usuario incluido directamente que quitar. Los usuarios/grupos restantes deben cumplir el requisito no vacío del grupo.

Método y trazado:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Cuerpo JSON independiente:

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

Respuesta correcta:

```http
HTTP/1.1 204 No Content
```

### Confirmación

1. Tratar 204 sin un cuerpo de respuesta como una actualización de inclusión directa exitosa.
2. Pida al administrador que inspeccione los usuarios directos y miembros efectivos del grupo o utilice la API de usuario relacionada para leer la suscripción efectiva.
3. Si el usuario sigue siendo un miembro efectivo, compruebe los grupos incluidos y otros criterios aplicables. No quite repetidamente el mismo identificador directo para intentar invalidar la pertenencia heredada.
4. Para una excepción necesaria, el administrador debe utilizar la interfaz de usuario de regla de grupo compatible y revisar las exclusiones. No cree una carga de exclusión para esta API.

### Paginación, ordenación e incluye

No aplicable a la escritura. No se admite ninguna expansión de `include`. Siga la paginación de la lectura de confirmación.

### Errores y advertencias

Los errores comunes incluyen una matriz de `data` vacía o mal formada, identificadores no válidos o no disponibles, un grupo que falta, eliminado o de solo lectura, usuarios que no están en la lista directa y la eliminación que haría que un grupo de solo lectura estuviera vacío. Consulte [Errores de suscripción](#membership-errors).

La operación sincrónica puede rechazar los identificadores ausentes de las inclusiones directas aunque aparezcan en la suscripción efectiva. También puede rechazar una eliminación repetida; no asumas que cada solicitud de DELETE es una impotente no-operación. La regla de usuario inicial de solo ACTIVO de la creación no es una declaración general de cada comprobación de eliminación.

No se especificó aquí un límite de lote sincrónico. Utilice solicitudes pequeñas que se hayan probado para su cuenta y utilice la operación asincrónica cuando su modelo de lote/resultado se ajuste a la integración. La referencia de API puede enumerar HTTP 200; la eliminación síncrona correcta devuelve 204 sin cuerpo.

## Extremo 9

**POST /async/userGroups/{id}/users**

`POST /async/userGroups/{id}/users` envía un lote que agrega usuarios a inclusiones directas de forma asincrónica. Utilícelo cuando su integración pueda realizar un seguimiento del envío y esperar a un resultado de finalización independiente.

| Contexto | Permiso | Tarifa publicada | Disponibilidad |
| --- | --- | --- | --- |
| Administración | Ninguno para esta operación | No aplicable | No admitido |
| Administrador | `admin:write` | 500 solicitudes por hora | Enviar las adiciones de pertenencia a un grupo editable y no eliminado |

### Parámetros y campos de cuerpo

| Parámetro o campo | Ubicación/tipo | Obligatorio / predeterminado | Significado |
| --- | --- | --- | --- |
| `id` | Ruta / cadena | Obligatorio | ID de grupo de destino |
| Cuerpo de la solicitud | objeto JSON | Obligatorio | `data` obligatorio y `metadata` opcional |
| `data` | Cuerpo/conjunto | Obligatorio | 1-20 identificadores de usuario; usar ID distintos |
| `data[index].type` | Cuerpo/cadena | Obligatorio | Exactamente `user` |
| `data[index].id` | Cuerpo/cadena | Obligatorio | ID numérico de un usuario de cuenta válido; adición rechaza usuarios eliminados |
| `metadata` | Cuerpo/objeto | Opcional | Información de correlación; hasta 50 entradas y 1000 caracteres de clave/valor combinados de forma predeterminada |
| `metadata.event_id` | Cuerpo / cadena no en blanco | UUID opcional/generado | Identificador de correlación del llamador cuando se proporciona como una cadena que no está en blanco |
| Parámetros de consulta | Ninguno publicado | No aplicable | Sin paginación, ordenación ni inclusión |

Utilice valores de metadatos de cadena no nulos. Los valores que no son de cadena se pueden convertir en cadenas y los metadatos no formados o no son objetos no son una forma compatible de conservar el estado de la aplicación. Los valores predeterminados de metadatos y lotes de usuarios pueden estar sujetos a la configuración del servicio de cuenta; no diseñe por encima del tamaño documentado de 20 usuarios.

### Requisitos previos y valores que se van a reemplazar

1. **Administrador:** confirme que el grupo de destino es editable y no eliminado, inspeccione sus criterios y confirme los identificadores de usuario en la cuenta.
2. **Administrador de integración:** confirma el permiso de escritura del administrador y configura el webhook de finalización de la adición antes de confiar en los resultados de la sincronización.
3. **Desarrollador:** conserva el grupo, la acción, los usuarios y el ID de correlación deseados antes de enviar la solicitud.
4. Reemplace `73120` y `48215` por los identificadores deseados. Reemplace el UUID ficticio y el valor `sourceSystem` con su propia información de correlación no confidencial, u omita `metadata` para permitir que ALM genere el identificador.

Método y trazado:

```http
POST https://learningmanager.adobe.com/primeapi/v2/async/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Cuerpo JSON independiente:

```json
{
  "metadata": {
    "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
    "sourceSystem": "Example HR"
  },
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

### Respuesta inmediata y confirmación

Una respuesta de envío ilustrativa de **200 OK**:

```json
{
  "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20"
}
```

1. Registre el `event_id` devuelto. No es un recurso `userGroup`, un Id. de API de trabajos ni una prueba de la suscripción completada.
2. Espere a `RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED` y correlacione su `eventId` con este envío.
3. Inspect muestra el estado notificado. Controlar un error sin marcar el lote completo.
4. Confirme el abono efectivo final a través de la API de usuario o la IU de administrador relacionadas cuando el flujo de trabajo lo requiera. Siga el [flujo de trabajo de finalización asincrónica](#track-asynchronous-completion).

### Paginación, ordenación e incluye

No aplicable. Divida los cambios previstos más grandes en lotes separados de hasta 20 usuarios y realice un seguimiento de cada lote individualmente. No hay ningún pedido de expansión o finalización de lote garantizado de `include` descrito aquí.

### Errores y advertencias

La estructura del cuerpo no válida, los usuarios no válidos y los errores de estado o editabilidad del grupo pueden rechazar una solicitud antes del envío. Las comprobaciones de tamaño de lote y metadatos pueden devolver HTTP 400 con `Model size exceeded`, `Metadata counts exceeded` o `Metadata size exceeded`. Consulte [Errores de validación de solicitudes asincrónicas](#async-request-validation-errors).

A diferencia de la adición sincrónica, la adición asincrónica no rechaza la solicitud simplemente porque un identificador ya está en inclusiones directas. Esta no es una garantía general de solicitud duplicada. La reutilización de `event_id` no es un mecanismo de impotencia documentado, y el envío de cambios superpuestos de agregar o quitar puede hacer que los resultados sean más difíciles de interpretar.

Después de la aceptación, el grupo puede cambiar antes de procesarse. Un resultado posterior Eliminado/de solo lectura/falta de grupo es un error de finalización, no una contradicción del envío correcto. No intente un envío incierto a ciegas.

## Extremo 10

**DELETE /async/userGroups/{id}/users**

`DELETE /async/userGroups/{id}/users` envía la eliminación de usuarios de inclusiones directas. La forma del cuerpo coincide con la adición asincrónica, pero la acción y el evento de finalización difieren.

| Contexto | Permiso | Tarifa publicada | Disponibilidad |
| --- | --- | --- | --- |
| Administración | Ninguno para esta operación | No aplicable | No admitido |
| Administrador | `admin:write` | 500 solicitudes por hora | Enviar eliminaciones de inclusión directa para un grupo editable no eliminado |

### Parámetros y campos de cuerpo

| Parámetro o campo | Ubicación/tipo | Obligatorio / predeterminado | Significado |
| --- | --- | --- | --- |
| `id` | Ruta / cadena | Obligatorio | ID de grupo de destino |
| Cuerpo de la solicitud | objeto JSON | Obligatorio | El DELETE **requiere un cuerpo** |
| `data` | Cuerpo/conjunto | Obligatorio | 1-20 identificadores de usuario; usar ID distintos |
| `data[index].type` | Cuerpo/cadena | Obligatorio | Exactamente `user` |
| `data[index].id` | Cuerpo/cadena | Obligatorio | Id. de usuario numérico que se resuelve en la cuenta |
| `metadata` | Cuerpo/objeto | Opcional | Hasta 50 entradas y 1.000 caracteres de clave/valor combinados de forma predeterminada; usar cadenas no nulas |
| `metadata.event_id` | Cuerpo / cadena no en blanco | UUID opcional/generado | Identificador de correlación del llamador |
| Parámetros de consulta | Ninguno publicado | No aplicable | Sin paginación, ordenación ni inclusión |

### Requisitos previos y valores que se van a reemplazar

1. **Administrador:** confirme las eliminaciones directas previstas y compruebe si los usuarios seguirán siendo miembros a través de los grupos incluidos. Asegúrese de que el grupo final deseado no sea un grupo vacío de solo acceso directo.
2. **Administrador de integración:** confirma el permiso de escritura del administrador, el evento de finalización de eliminación, la autenticación del listener y que el cliente/proxy HTTP conserva los cuerpos del DELETE.
3. **Desarrollador:** registra esta eliminación como su propio lote con un identificador de correlación distinto. No reutilice el Id. de muestra de adición para una acción diferente en el sistema de seguimiento.
4. Reemplace `73120`, `48215`, el UUID ficticio y la etiqueta del sistema de origen. Los ejemplos de solicitud no establecen que el usuario de muestra sea un miembro extraíble de cualquier grupo real.

Método y trazado:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/async/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Cuerpo JSON independiente:

```json
{
  "metadata": {
    "event_id": "ac62110b-9240-49e4-a27a-2b41e5100439",
    "sourceSystem": "Example HR"
  },
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

### Respuesta inmediata y confirmación

Respuesta ilustrativa de envío de **200 OK**:

```json
{
  "event_id": "ac62110b-9240-49e4-a27a-2b41e5100439"
}
```

1. Registro `event_id` enviado, no completado.
2. Espere a `RESPONSE:ASYNCAPI_USERGROUP_USER_REMOVED` y compruebe su Id. de correlación y estado coincidentes.
3. Confirme los resultados directos y efectivos del abono cuando sea necesario. Un usuario puede seguir siendo un miembro efectivo a través de otros grupos o criterios incluidos.
4. Si la eliminación dejara vacío un grupo de solo acceso directo, controle el error de finalización. No suponga que un lote aceptado ha eliminado las restricciones de estado final del grupo.

### Paginación, ordenación e incluye

No aplicable. Cada lote tiene su propio identificador y resultado. No se admite ninguna expansión de `include`.

### Errores y advertencias

Las comprobaciones de solicitudes compartidas y los límites de lotes/metadatos asincrónicos siguen siendo aplicables. El comportamiento actual de pertenencia directa y de grupo final vacío difiere de la eliminación sincrónica: se puede aceptar una eliminación sin la comprobación sincrónica `USERS_NOT_EXIST_IN_GROUP` y se puede informar de un problema final de grupo vacío durante el procesamiento.

Use [Errores de validación de solicitudes asincrónicas](#async-request-validation-errors) para obtener errores HTTP inmediatos y [Errores de finalización asincrónica](#async-completion-failures) para obtener resultados posteriores. No cree un éxito falso a partir de la ausencia de un error de suscripción sincrónica inmediato. Esta API no elimina el usuario ni crea una regla de exclusión.

## Extremo 11

**GET /userGroups/{userGroupId}/userGroups**

`GET /userGroups/{userGroupId}/userGroups` recupera los grupos secundarios inmediatos de un grupo. Utilícelo para inspeccionar un nivel de composición de grupo. No devuelve recursivamente todos los descendientes y no agrega ni quita un grupo secundario.

| Contexto | Permiso | Tarifa publicada | Disponibilidad |
| --- | --- | --- | --- |
| Administración | Ninguno para esta operación | No aplicable | No admitido |
| Administrador | `admin:read` | No publicado | Lectura de grupo principal y grupo secundario con ámbito de cuenta |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Significado y valores permitidos |
| --- | --- | --- | --- |
| `userGroupId` | Ruta / cadena | Obligatorio | ID de grupo principal |
| `page[offset]` | Consulta/entero | Opcional / 0 | Desplazamiento inicial; no negativo |
| `page[limit]` | Consulta/entero | Opcional / 10 | Tamaño de página; usar 10 inicialmente |
| `sort` | Consulta/cadena | Opcional / `name` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| `filter.readOnly` | Consulta/cadena | Opcional | `true` o `false` |
| `filter.states` | Consulta/cadena | Opcional | `Active` o `Deleted` |
| `catalogId` | Consulta/cadena | Opcional | Restringir la selección de grupos secundarios a la asociación de catálogo especificada |
| Cuerpo de la solicitud | Ninguno | No aplicable | Ningún cuerpo de JSON |

### Solicitud y respuesta limpias

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73130/userGroups?page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Respuesta ilustrativa abreviada de 200:

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "readOnly": false,
        "state": "Active"
      }
    }
  ]
}
```

Aquí `73130` es el elemento primario y `73120` es un elemento secundario devuelto. La lista no es un sobre de respuesta que contenga el padre seguido de todos los descendientes.

### Paginación, ordenación e incluye

Utilice la paginación de desplazamiento y los cuatro valores de ordenación publicados. No se ha publicado ningún parámetro `ids` o expansión `include` aquí. Filtrar un nivel cada vez; siga a cada hijo relevante por separado solo cuando su flujo de trabajo necesite otro nivel. Realice un seguimiento de los ID visitados y evite tratar varias referencias como grupos distintos.

### Errores, advertencias y confirmación

Un elemento primario numérico no válido o ausente produce HTTP 400 con `Bad request. Check url, params and headers` e información de origen `Invalid userGroupId`. Un padre existente sin hijos coincidentes puede producir una lista 200 vacía. Estos resultados tienen diferentes significados.

Consulte [Errores de consulta y paginación](#query-and-pagination-errors) y [Errores de estado y existencia de grupo](#group-existence-and-state-errors). Un resultado vacío filtrado por catálogo no valida el catálogo de forma independiente. No hay garantía implícita de que los niños sólo sean activos; proporcione el filtro de estado para ese fin.

1. **Desarrollador:** comprueba el ID. primario, los filtros y la paginación, y distingue un nivel del recorrido recursivo.
2. **Administrador:** inspecciona el principal y sus grupos incluidos en **Usuarios > Grupos de usuarios**. Compruebe el uso compartido del catálogo por separado al filtrar por catálogo.
3. **Administrador de integración:** compruebe el permiso de lectura del administrador para solicitudes no autorizadas. No intente reparar un elemento principal no válido proporcionando un ID de alumno.

## Extremo 12

**GET /users/{userId}/userGroups**

`GET /users/{userId}/userGroups` recupera los grupos para el usuario de la ruta de acceso. Esta es la única operación del alumno en esta etiqueta. Enumera los recursos del grupo, no las demás personas de esos grupos.

| Contexto | Permiso | Tarifa publicada | Disponibilidad |
| --- | --- | --- | --- |
| Administración | `learner:read` | 15 solicitudes por minuto | Solo el ID de usuario propio del alumno autenticado |
| Administrador | `admin:read` | No publicado | Usuario de destino en el contexto de la cuenta |

### Parámetros

| Parámetro | Ubicación/tipo | Obligatorio / predeterminado | Disponible para | Significado y valores permitidos |
| --- | --- | --- | --- | --- |
| `userId` | Ruta / cadena | Obligatorio | Alumno/administrador | El alumno debe utilizar el ID del usuario autenticado; El administrador selecciona el destino |
| `page[offset]` | Consulta/entero | Opcional / 0 | Alumno/administrador | Desplazamiento inicial de la lista de miembros ordinaria |
| `page[limit]` | Consulta/entero | Opcional / 10 | Alumno/administrador | Tamaño de página de la lista de miembros ordinaria |
| `sort` | Consulta/cadena | Opcional / `name` | Alumno/administrador | `name` o `-name` |
| `filter.announcedGroupsOnly` | Consulta/booleano | Opcional / `false` | Solo alumno | Seleccionar grupos de anuncio de recomendación válidos |
| Cuerpo de la solicitud | Ninguno | No aplicable | Alumno/administrador | Ningún cuerpo de JSON |

### Limpiar solicitud y respuesta de alumno

Utilice `48213` solo si se ha reemplazado por el propio ID del alumno autenticado.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[limit]=10&sort=name
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Respuesta ilustrativa abreviada de 200:

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "readOnly": false,
        "state": "Active",
        "userCount": 2
      }
    }
  ]
}
```

Solicitud del administrador para un usuario de destino autorizado:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Filtro Recomendación-anuncio del alumno

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?filter.announcedGroupsOnly=true&sort=name
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Este filtro es más estrecho que todas las audiencias de anuncios. Selecciona grupos asociados con anuncios de **recomendación** válidos para el alumno, con la visualización del nombre del grupo habilitada y una ventana de tiempo en vivo o programada aplicable. Una audiencia de notificación, cabecera o correo electrónico no es suficiente por sí misma.

El administrador debe inspeccionar **Anuncios** y los grupos de destino, la publicación/programación y la configuración de visibilidad de nombres de grupo de la recomendación disponibles en la cuenta. Las etiquetas de interfaz de usuario exactas para esa configuración de visibilidad pueden variar; no interprete este parámetro como una forma de anunciar un grupo.

### Paginación, ordenación e incluye

Las listas de pertenencia ordinarias utilizan la paginación de desplazamiento con `name` o `-name`. La ruta de acceso de solo anuncio del alumno (`filter.announcedGroupsOnly=true`) omite el desplazamiento y el límite aunque se muestren los parámetros de paginación en la operación. No pagine ese resultado especial aumentando repetidamente el desplazamiento o utilícelo como exportación completa.

No se admite la expansión de inclusión para ninguno de los roles. `filter.announcedGroupsOnly` no es un parámetro de administrador; no asuma que un token de administrador proporcione la vista filtrada por el alumno. La ruta del administrador debe omitirlo.

### Errores, advertencias y confirmación

Un alumno que se dirige a otro usuario recibe HTTP 400 `User mismatch`. Utilice la identidad autenticada real, no un token de administrador, para imitar el filtro de alumno. Consulte [Errores de contexto y autenticación](#authentication-and-context-errors).

Un destino de administrador numérico inexistente puede producir una lista vacía en lugar de un error de objeto no encontrado. Confirme la identidad del usuario por separado antes de concluir que un usuario real no tiene grupos. También es necesario inspeccionar el estado del grupo y la disponibilidad de los atributos; esta lista no es un mapa de edición de pertenencia directa.

1. **Desarrollador:** confirme el usuario, la cuenta y la función efectivos del token; utilice el ID del propio alumno para las solicitudes de los alumnos y las búsquedas admitidas para lecturas normales.
2. **Administrador:** confirma la pertenencia de usuarios y grupos en **Usuarios** y **Usuarios > Grupos de usuarios**. Para el filtro de alumno, compruebe la configuración de recomendación apta, la programación y la audiencia.
3. **Administrador de integración:** confirme la concesión de lectura adecuada. Un autor no puede conceder acceso a otros grupos de alumnos.

## Seguimiento de finalización asincrónica

### El envío y la finalización son independientes

Mantenga estos estados distintos en su aplicación: preparado, enviado, completado correctamente, con error y resultado desconocido. El tiempo de espera no es igual que una operación fallida y una respuesta inmediata de 200 `event_id` no es un cambio de pertenencia completado.

1. **Desarrollador:** registra el identificador de grupo deseado, la acción de agregar o quitar, los identificadores de usuario exactos, el identificador de correlación y la referencia de lote del sistema de origen antes de enviar.
2. Envíe el cuerpo del POST o DELETE compatible y registre el `event_id` devuelto. Se reutiliza una cadena que no está en blanco `metadata.event_id`; de lo contrario, ALM genera un UUID.
3. Reciba el webhook de finalización adecuado a través del listener configurado del administrador de integración. Autentique y valide la devolución de llamada mediante el método webhook configurado.
4. Hacer coincidir la devolución de llamada con el lote enviado mediante `events[index].eventId` o los metadatos de solicitud reflejados; compruebe también el nombre y la cuenta del evento de operación esperado.
5. Inspect muestra el estado notificado de cada evento de forma independiente. Conserve el resultado y cualquier detalle de error con la solicitud enviada.
6. Confirme el abono efectivo con una lectura autorizada paginada o la IU del administrador donde sea necesario. Un recuento por sí solo no establece que el usuario específico se haya agregado o eliminado.
7. Investigue un resultado desconocido o fallido antes de enviar cambios superpuestos o duplicados. No hay ninguna operación de sondeo de la API de trabajos documentada para estos ID de evento.

### Ejemplo de devolución de llamada correcta

El ejemplo es ilustrativo y abreviado. No trate el UUID de ejemplo o el ID de cuenta como un envío real. Un webhook puede incluir varios eventos.

```json
{
  "accountId": 24680,
  "events": [
    {
      "eventId": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
      "eventName": "RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED",
      "timestamp": "2026-01-15T09:05:00.000Z",
      "eventInfo": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
      "data": {
        "status": "SUCCESS",
        "request": {
          "metadata": {
            "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
            "sourceSystem": "Example HR"
          },
          "data": [
            {
              "type": "user",
              "id": "48215"
            }
          ]
        }
      }
    }
  ]
}
```

Una finalización fallida utiliza el mismo envolvente. `data.status` es `FAILURE` y el evento agrega `data.message` y un objeto `data.error` con `errorCode` y `description`:

```json
{
  "accountId": 24680,
  "events": [
    {
      "eventId": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
      "eventName": "RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED",
      "timestamp": "2026-01-15T09:07:00.000Z",
      "eventInfo": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
      "data": {
        "status": "FAILURE",
        "message": "User group is read only",
        "request": {
          "metadata": {
            "event_id": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
            "sourceSystem": "Example HR"
          },
          "data": [
            {
              "type": "user",
              "id": "48215"
            }
          ]
        },
        "error": {
          "errorCode": "USER_GROUP_READ_ONLY",
          "description": "User group is read only"
        }
      }
    }
  ]
}
```

### Teclas de devolución de llamada exactas

| Ruta JSON | Significado |
| --- | --- |
| `accountId` | Cuenta asociada a la devolución de llamada |
| `events` | Matriz; gestionar todos los eventos, no solo el primero |
| `events[index].eventId` | Correlación con el lote enviado `event_id` |
| `events[index].eventName` | Evento de finalización de adición o eliminación |
| `events[index].timestamp` | Hora del evento notificado; plazo de procesamiento no prometido |
| `events[index].eventInfo` | Información de correlación cuando se devuelve |
| `events[index].data.status` | Resultado notificado: `SUCCESS` o `FAILURE` |
| `events[index].data.message` | Mensaje de error; presente sólo cuando el estado es `FAILURE` |
| `events[index].data.error.errorCode` | Código de error, presente sólo en caso de error: `USER_GROUP_NOT_FOUND`, `USER_GROUP_DELETED`, `USER_GROUP_READ_ONLY`, `GROUP_CANNOT_BE_EMPTY`, `UPDATE_FAILED` o `INTERNAL_ERROR` |
| `events[index].data.error.description` | Texto de error, presente sólo en caso de error. Para `INTERNAL_ERROR` puede contener un mensaje técnico |
| `events[index].data.request.metadata.event_id` | Valor de correlación reflejado |
| `events[index].data.request.data` | Matriz de identificador de usuario enviada |

El caso de serpiente de la respuesta inmediata `event_id` difiere del caso de camello del sobre del evento `eventId`. El ID de grupo no sustituye a ninguno de los dos. Mantenga su propia asociación de grupo/acción con el lote enviado, porque el cuerpo del abono notificado no necesita identificar el grupo de ruta.

Utilice metadatos de cadena cuando los valores exactos de ida y vuelta sean importantes. Los valores de metadatos se pueden normalizar en cadenas y se puede agregar un identificador de correlación generado; no prometa metadatos JSON arbitrarios sin modificar byte a byte.

### Errores, reintentos y pertenencia final

Un grupo puede volverse ausente, eliminado o de solo lectura después del envío. Una eliminación también puede dar error porque el grupo final de solo acceso directo estaría vacío. Tratar un error de finalización notificado por separado de los errores de validación HTTP inmediatos. Si ALM no puede aplicar todo el lote, vuelve a intentar cada usuario individualmente e informa de esos resultados individuales, así que gestione cada evento y cada `data.status` por sí mismo.

Un evento repetido no debe hacer que el consumidor aplique el mismo efecto secundario externo dos veces. Mantener sus propios registros de procesamiento de eventos. Este control duplicado del lado del consumidor es independiente de volver a enviar una solicitud de API: `event_id` proporcionado por el llamador no establece la idempotencia del servidor.

No infiera una garantía de tiempo de finalización del límite de velocidad o de las marcas de tiempo de muestra. Si no se obtiene ningún resultado, el **Administrador de integración** comprueba la activación del webhook, la selección del desencadenador, la autenticación y la conectividad del listener. El **administrador** comprueba el estado actual del grupo y su pertenencia efectiva. El **desarrollador** relaciona la solicitud y la respuesta almacenadas antes de decidir si otra solicitud es apropiada.

## Solucionar errores

Utilice el estado HTTP, el título devuelto, el identificador de error opcional y la información de origen disponible de forma conjunta. No suponga que cada solicitud errónea devuelve HTTP 404, que cada título de error interno es HTTP 500 o que cada respuesta utiliza el mismo sobre JSON.

El modelo de error de la referencia de API puede mostrar `meta.error` y `meta.detail`. En su lugar, los errores de API pueden devolver `status`, `title`, `errorId`, `code` y `source.info` de nivel superior. No todos los campos están presentes. Las respuestas de la puerta de enlace y los errores descendentes pueden diferir aún más. Tratar un éxito de 2014 como ningún cuerpo, no como JSON inválido.

Los nombres de validación de las tablas ayudan a identificar las condiciones. **no es una promesa de que cada nombre aparezca en`code`**. Algunas condiciones devuelven un `errorId`, algunas sólo un título e información de origen. Mantener la ortografía exacta en los mensajes, incluido `INVALID_UNPORCESSABLE_USER`.

Error ilustrativo abreviado de objeto ausente:

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "73199"
  }
}
```

Error de grupo de solo lectura ilustrativo de una escritura:

```json
{
  "status": "BAD_REQUEST",
  "errorId": "READ_ONLY_USERGROUP",
  "title": "Error",
  "source": {
    "info": "UserGroup is read only"
  }
}
```

Una respuesta puede contener detalles de diagnóstico adicionales. Elimine los secretos, la información personal y el contexto de solicitud de diagnóstico antes de compartirlo. No publique respuestas de error completas que muestren direcciones URL de solicitud confidenciales o datos de cuenta.

Las comprobaciones de solicitudes no son una promesa de un pedido de error universal. Las comprobaciones genéricas pueden inspeccionar los identificadores y la paginación antes de los valores de rol o permitidos; el enlace de cuerpo puede fallar antes. El análisis del identificador de pertenencia puede fallar antes de que se notifique el error de estado o existencia del grupo. Corrija el error devuelto y vuelva a evaluar el siguiente resultado. Nunca deduzca la autorización de la que aparece primero el error.

### Errores de contexto y autenticación

| Condición | HTTP y IDENTIFICADOR | Título o mensaje | Solución de problemas y propietario ordenados |
| --- | --- | --- | --- |
| Falta el token de portador de región incorrecta, caducada o con formato incorrecto | Comúnmente 401; el cuerpo/estado de la puerta de enlace puede variar | Error de autenticación; no se ha solucionado aquí el sobre de puerta de enlace exacto | &#x200B;1. **Desarrollador:** compruebe el host regional y que el encabezado Authorization contiene el token de portador deseado, sin registrarlo. 2. **Administrador de integración:** compruebe la aplicación registrada y su autorización para la cuenta deseada; renueve la autorización a través del flujo de OAuth compatible cuando sea necesario. 3. **Desarrollador:** reintente una lectura permitida antes de escribir. No hay ningún cambio de IU de grupo o autor que repare un token incorrecto o caducado. |
| La función efectiva no admite la operación | 401; `UNAUTHORIZED_ACCESS` | `Unauthorized Access` | &#x200B;1. **Desarrollador:** compare la operación con la matriz de funciones; un token de alumno no habilita las operaciones de administrador. 2. **Administrador de integración:** compruebe **Aplicaciones**, los ámbitos solicitados y la cuenta o función autorizada. 3. **Desarrollador:** obtenga el token autorizado apropiado o seleccione una operación de alumno compatible; cambiar solo el selector de funciones Swagger no concede acceso. |
| El permiso de aplicación requerido no existe | Error de autorización; normalmente 401 o específico de gateway | Inspect la respuesta real; no todas las capas devuelven un código único que falta el ámbito | &#x200B;1. **Desarrollador:** confirma que la operación necesita `admin:read`, `admin:write` o `learner:read`. 2. **Administrador de integración:** inspeccione **Aplicaciones** y corrija la concesión/autorización a través del proceso aprobado. 3. **Desarrollador:** vuelva a realizar la prueba con los nuevos permisos efectivos; un autor o una edición de pertenencia a un grupo no pueden omitir la concesión. |
| El alumno se dirige a los grupos de otro usuario | 400; `USER_MISMATCH` | `User mismatch` | &#x200B;1. **Desarrollador:** compare el ID de ruta con el ID del propio alumno autenticado. 2. **Administrador de integración:** confirme la cuenta del token y el contexto de usuario si la identidad es inesperada. 3. **Desarrollador:** usa acceso propio o un flujo de trabajo de administrador aprobado; no pida a un administrador o autor que cambie las reglas de grupo para omitir el acceso de solo uso. |

### Errores de consulta y paginación

| Condición | HTTP y IDENTIFICADOR | Título o información de origen | Solución de problemas y propietario ordenados |
| --- | --- | --- | --- |
| Más de 10 `ids` en la lista de grupos de cuentas | 400; `BAD_REQUEST` | Título `Bad request. Check url, params and headers`; información `Max number of ids that can be passed at a time is 10` | &#x200B;1. **Desarrollador:** cuenta todas las entradas separadas por comas, incluidas las repeticiones, y las divide en lotes de un máximo de 10. 2. **Desarrollador:** quita la paginación y los filtros de la búsqueda de identificadores conocidos y concilia los identificadores devueltos. 3. Ninguna configuración de IU de administrador, autor o administrador de integración es una forma documentada de aumentar esta asignación de lote. |
| El límite de páginas supera el máximo aplicable | 400; `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded`; la información de origen puede contener el máximo aplicable, como `100` o `10` | &#x200B;1. **Desarrollador:** omite `include` no compatible y reduce `page[limit]` a 10. 2. **Desarrollador:** compruebe que un tamaño mayor no incluido es adecuado para esta lista y mantenga el mismo tamaño durante la continuación. 3. Ningún cambio de IU de grupo o autor repara la solicitud; pídale al **administrador de integración** que coordine la asistencia solo si la pequeña solicitud documentada sigue fallando. |
| Desplazamiento o límite negativo | 400; `BAD_REQUEST` | `Bad request. Check url, params and headers` | &#x200B;1. **Desarrollador:** usa el desplazamiento 0 o superior y un tamaño de página positivo. 2. **Desarrollador:** restablece la paginación de una consulta modificada en lugar de restarla de un cursor o identificador. 3. No se requiere ningún cambio en la IU del administrador, el autor o el administrador de integración para una corrección de formato numérico. |
| Valor de consulta no entero o con formato incorrecto | 400; la respuesta exacta de enlace/validación puede variar | Puede devolver `Generic Error. Check your input.` o un título con formato de solicitud | &#x200B;1. **Desarrollador:** envía valores de paginación de enteros y formularios de parámetros booleanos/de cadena válidos. 2. **Desarrollador:** compare la ortografía y la codificación con la tabla de la operación e inténtelo de nuevo con una solicitud de limpieza. 3. No hay corrección de IU de administración de grupos; involucre a **Integration Administrator** solo para un problema de autorización o cuenta identificado por separado. |
| Orden, estado o valor de solo lectura no admitidos | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect`; información identifica el parámetro y sus valores permitidos | &#x200B;1. **Desarrollador:** usa solo los valores permitidos exactos de la operación y el uso de mayúsculas y minúsculas. 2. **Administrador:** compruebe el estado o la editabilidad del grupo deseado en **Usuarios > Grupos de usuarios** al elegir un filtro, sin cambiar el grupo simplemente para satisfacer una sintaxis mal formada. 3. **Desarrollador:** envía un único valor compatible y vuelve a realizar la prueba; no copie las opciones de ordenación de la API de usuario. |
| El cursor de búsqueda no se puede continuar | La respuesta al error puede variar; La asignación exacta de cursores con formato incorrecto o caducados no se especifica aquí | Inspect muestra el estado y el mensaje reales | &#x200B;1. **Desarrollador:** usa el cursor devuelto exacto con la misma cuenta, función, consulta, ordenación y tamaño de página. 2. **Desarrollador:** reinicie en la primera página cuando esa secuencia ya no se pueda usar; no decodifique ni invente un cursor. 3. Ningún cambio de IU de administrador o autor repara un cursor mal formado; el **Administrador de integración** puede coordinar el soporte para un error reproducible con detalles de solicitud censurados. |
| `include` no compatible u otro parámetro de consulta adicional no tiene ningún efecto útil | Todavía puede devolver 200; no se promete un rechazo consistente | No se admite aquí ninguna expansión de recursos relacionados | &#x200B;1. **Desarrollador:** quita `include` y otros parámetros no publicados. 2. **Desarrollador:** usa el detalle del grupo autorizado, la lectura del grupo secundario o la API de usuario relacionada para obtener la información necesaria. 3. **Administrador:** inspecciona la composición del grupo solo si la lectura admitida sigue proporcionando datos inesperados; no busque un conmutador de interfaz de usuario que añada una ruta de inclusión de API. |

### Errores de cuerpo y identificador

| Condición | HTTP y IDENTIFICADOR | Título o información de origen | Solución de problemas y propietario ordenados |
| --- | --- | --- | --- |
| JSON no válido, cuerpo ilegible o formato de cuerpo incompatible | 400; error de formato de cuerpo de solicitud | `Invalid format supplied for attributes/body, please check your input payload` | &#x200B;1. **Desarrollador:** valida la sintaxis de JSON y usa el cuerpo independiente exacto para el método. 2. **Desarrollador:** asegúrese de que se envió el cuerpo, incluido el DELETE de pertenencia, y evite un contenedor de `attributes` de estilo de recurso en las solicitudes planas de creación/PUT. 3. Ningún cambio en la IU del administrador, el autor o el administrador de integración corrige la sintaxis JSON; corrija el cliente o el proxy. |
| Falta la pertenencia a `data` o es nula | 400; `DATA_OBJECT_MISSING` | `Data object missing` | &#x200B;1. **Desarrollador:** agregue la matriz `data` de nivel superior requerida a la solicitud de suscripción. 2. **Desarrollador:** inspecciona cualquier intermediario que retire el cuerpo de un DELETE. 3. El **Administrador de integración** comprueba la propiedad de la infraestructura solo si es necesario; La configuración de grupo o autor no proporciona un cuerpo que falta. |
| La pertenencia `data` no es una matriz | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect`; información `Expecting data list` | &#x200B;1. **Desarrollador:** hace de `data` una matriz de objetos de identificador, incluso para un usuario. 2. **Desarrollador:** compare el ejemplo de la operación y conserve los identificadores de cadena. 3. Ninguna acción de la interfaz de usuario del administrador, autor o administrador de integración cambia el tipo de JSON requerido. |
| Al identificador le falta `type` o `id` | 400; `INCORRECT_RESOURCE_IDENTIFIER` | `Either type or id is missing. Check your input` | &#x200B;1. **Desarrollador:** inspecciona todas las entradas de matriz y proporciona ambas claves con valores de cadena. 2. **Administrador:** usa **Usuarios** para confirmar el registro de usuario real deseado si el origen carece de un identificador. 3. **Desarrollador:** reemplaza los identificadores de marcador de posición antes de volver a intentarlo; las direcciones de correo electrónico no son sustitutos. |
| El tipo de identificador no es `user` | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect`; la información de origen puede mostrar el tipo proporcionado | &#x200B;1. **Desarrollador:** usa `type=user` para cada identificador de pertenencia o usuario inicial. 2. **Administrador:** usa la interfaz de usuario de regla de grupo admitida si la intención era incluir otro grupo. 3. **Desarrollador:** no vuelve a etiquetar un identificador de grupo como usuario para omitir la comprobación de tipo. |
| El seudónimo está vacío, no es numérico, es desconocido, pertenece a otra cuenta o no se puede resolver por completo | 400; `INVALID_USER_IDS` | `Invalid User IDs.`; la información de origen puede ser `Invalid userIds`, `Invalid User Ids` o una lista de identificadores | &#x200B;1. **Desarrollador:** usa cadenas numéricas, elimina entradas duplicadas y compara los ID con la cuenta correcta. 2. **Administrador:** confirme cada usuario en **Usuarios** y la población interna o externa deseada; la creación requiere, además, usuarios ACTIVOS. 3. **Administrador de integración:** compruebe la cuenta autorizada si todos los ID son incorrectos; no cree ni reactive usuarios sin el proceso de ciclo de vida aprobado por el administrador. |
| Id. de grupo mal formado o identificador numérico fuera de intervalo | Normalmente 400 o una búsqueda vacía o con errores; la respuesta exacta no es uniforme en todas las operaciones | Inspect muestra el título real y la información de origen | &#x200B;1. **Desarrollador:** usa un ID devuelto por ALM, no un nombre, tipo de búsqueda con prefijo, correo electrónico o UUID. 2. **Administrador:** busca el grupo deseado en **Usuarios > Grupos de usuarios**. 3. **Desarrollador:** vuelva a intentar la lectura compatible correcta; no trate un documento de identidad mal formado como una prueba de existencia fiable. |
| URL o método HTTP incorrecto | 400 en el controlador de solicitudes de la API o una respuesta específica de la puerta de enlace | Puede devolver `Method Not Supported` o `Invalid Url` | &#x200B;1. **Desarrollador:** compruebe el host regional, el prefijo `/primeapi/v2`, la ruta de acceso que distingue mayúsculas de minúsculas y el método exacto; la actualización de grupo es PUT, no PATCH. 2. **Desarrollador:** comparar con la referencia de la función coincidente. 3. Ningún cambio en la IU del administrador o el autor crea una ruta no publicada; el **Administrador de integración** comprueba la infraestructura de enrutamiento solo en busca de un problema de proxy configurado independiente. |
| Aceptación o tipo de contenido no compatible | 400 en el controlador de solicitudes de API; la respuesta de la puerta de enlace puede diferir | `Unsupported Media Types` | &#x200B;1. **Desarrollador:** usa los encabezados JSON de proveedor publicados de la operación. 2. **Desarrollador:** asegúrese de que se incluye el tipo de contenido para un DELETE independiente, así como para un POST o PUT. 3. Ningún cambio de contenido de IU de administrador o autor repara un encabezado de tipo de medio; involucre a **Integration Administrator** solo si una puerta de enlace la reescribe. |

### Errores de creación

| Condición | HTTP y IDENTIFICADOR | Título o información de origen exacta | Solución de problemas y propietario ordenados |
| --- | --- | --- | --- |
| Falta el nombre o está en blanco al crear | 400; `MISSING_PARAM` | `Missing Param`; `name is required to create a user group` | &#x200B;1. **Desarrollador:** proporciona un `name` de nivel superior que no está en blanco. 2. **El administrador:** aprueba el nombre del grupo y la audiencia en **Usuarios > Grupos de usuarios**. 3. **Desarrollador:** vuelva a enviar el cuerpo corregido; un cambio de función no proporciona un valor que falta. |
| Faltan usuarios iniciales o están vacíos | 400; `MISSING_PARAM` | `Missing Param`; `At least one user must be provided to create a user group` | &#x200B;1. **Desarrollador:** proporciona una lista de nivel superior `data` no vacía. 2. **Administrador:** elija al menos un usuario ACTIVO de la misma cuenta aprobado en **Usuarios**. 3. **Desarrollador:** envía el identificador numérico real y conserva los demás requisitos previos de creación. |
| Más de 100 usuarios iniciales | 400; `USERGROUP_USERS_MAX_LIMIT_EXCEEDED` | `Maximum 100 users can be added while creating a user group` | &#x200B;1. **Desarrollador:** crea con entre 1 y 100 usuarios iniciales elegibles distintos. 2. **Administrador:** revise la audiencia completa planeada y las reglas dependientes. 3. **Desarrollador:** agregue más usuarios a través de solicitudes de suscripción admitidas confirmadas por separado; no asuma una transacción atómica en los lotes create y posteriores. |
| Los usuarios iniciales no son todos ACTIVOS, con la misma cuenta y distintos | 400; `INVALID_USER_IDS` | `Invalid User IDs.`; `One or more user IDs do not belong to this account or not in an active state` | &#x200B;1. **Desarrollador:** quite los duplicados y confirme la cuenta asociada a cada ID. 2. **Administrador:** compruebe el estado y la identidad del usuario en **Usuarios**; resuelva los problemas legítimos del ciclo de vida mediante el proceso aprobado. 3. **Desarrollador:** vuelve a enviar solo los ID elegibles; no infiera que la misma regla de sólo ACTIVO se aplica a cada operación de eliminación. |
| La cuenta ha alcanzado el límite de creación de grupos personalizados activos | Error devuelto por la creación; el sobre o mensaje público exacto puede variar | Límite marcado: 15 000 grupos personalizados activos | &#x200B;1. **Administrador:** revisa los grupos personalizados en **Usuarios > Grupos de usuarios** y determina si se puede volver a usar una audiencia existente. 2. **Administrador:** revise las dependencias antes de eliminar un grupo no utilizado; no elimine grupos simplemente para volver a intentarlo sin aprobación. 3. **Administrador de integración:** compatibilidad de coordenadas si la cuenta requiere más capacidad o el recuento mostrado no está claro. |
| El grupo creado no se puede devolver correctamente | 400; `ERROR_GENERIC` para el error específico | `Error`; `Failed to create user group` | &#x200B;1. **Desarrollador:** conserva la respuesta e inspecciona si ya se ha producido la creación antes de volver a intentarlo. 2. **Administrador:** compruebe **Usuarios > Grupos de usuarios** y los usuarios iniciales previstos. 3. **Administrador de integración:** coordina la compatibilidad con los detalles de la solicitud censurada si el resultado sigue siendo desconocido; no asuma que este error demuestra que no se ha creado nada. |

### Existencia de grupo y errores de estado

| Condición | HTTP y IDENTIFICADOR | Título o información de origen exacta | Solución de problemas y propietario ordenados |
| --- | --- | --- | --- |
| Falta el grupo en la lectura de detalles | 400; `OBJECT_DOESNT_EXIST` | `Object doesn't exist`; La información de origen puede contener el ID solicitado | &#x200B;1. **Desarrollador:** compruebe el identificador exacto, el host regional y la cuenta. 2. **Administrador:** busque el grupo y su estado en **Usuarios > Grupos de usuarios**. 3. **Administrador de integración:** compruebe la autorización de la cuenta si el grupo existe en otro lugar; no reinterprete el ID de una cuenta diferente como accesible. |
| Falta el grupo en el PUT o en el DELETE de grupo | 400; `OBJECT_DOESNT_EXIST`, también se puede usar como Id. de error | `Object doesn't exist`; `UserGroup Id provided is invalid` | &#x200B;1. **Desarrollador:** compruebe el identificador del grupo de rutas con una lectura permitida. 2. **Administrador:** confirma el grupo en **Usuarios > Grupos de usuarios** y si se eliminó o reemplazó. 3. **Desarrollador:** usa el destino existente correcto; no vuelva a intentar las mutaciones con un ID no confirmado. |
| Falta un grupo en una escritura de pertenencia | 400; `OBJECT_DOESNT_EXIST`, también se puede usar como Id. de error | `Object doesn't exist`; `UserGroup id incorrect` | &#x200B;1. **Desarrollador:** confirme el identificador de grupo por separado y mantenga las identificadores de usuario distintas de él. 2. **Administrador:** inspeccione **Usuarios > Grupos de usuarios**. 3. **Administrador de integración:** confirme la cuenta deseada si el identificador es válido en otro contexto; un token de alumno no puede conceder acceso de abono de administrador. |
| Falta el principal o no es válido para la lista de grupos secundarios | 400; `BAD_REQUEST` | `Bad request. Check url, params and headers`; `Invalid userGroupId` | &#x200B;1. **Desarrollador:** proporciona el ID del grupo principal, no un ID de usuario. 2. **Administrador:** confirme la composición principal y prevista en **Usuarios > Grupos de usuarios**. 3. **Desarrollador:** vuelva a intentar leer un grupo secundario limpio; un padre existente sin hijos puede devolver legítimamente una lista vacía. |
| El grupo se elimina | 400; `ERROR_GENERIC` con `errorId=DELETED_USERGROUP` | `Error`; `UserGroup is in Deleted state` | &#x200B;1. **Desarrollador:** detenga la mutación y lea el estado actual del grupo. 2. **Administrador:** revise si el grupo se eliminó intencionadamente y elija una audiencia activa aprobada si es necesario. 3. **Desarrollador:** no repita el DELETE de grupo ni invente un cuerpo de restauración de `state=Active`; no se ha publicado ninguna API de restauración aquí. |
| El grupo es de solo lectura | 400; `ERROR_GENERIC` con `errorId=READ_ONLY_USERGROUP` | `Error`; `UserGroup is read only` | &#x200B;1. **Desarrollador:** confirma `readOnly` y detiene la mutación. 2. **Administrador:** inspecciona **Usuarios > Grupos de usuarios** y utiliza un grupo personalizado editable o el flujo de trabajo de atributos ascendentes compatible. 3. **Desarrollador:** no envía `readOnly=false` ni solicita a un autor que anule la propiedad del grupo. |
| El tipo de grupo no se admite para la actualización o eliminación de metadatos | 400; `BAD_REQUEST` | `Only user groups of type HIGHER can be updated or deleted` | &#x200B;1. **Desarrollador:** trata esto como la restricción de grupo personalizado compatible, no como un campo modificable. 2. **Administrador:** elija el grupo personalizado editable correcto en **Usuarios > Grupos de usuarios**. 3. **Desarrollador:** no envía un cambio de tipo o criterio no documentado para convertir el grupo. |
| El PUT contiene `data` no nulo, incluida una matriz vacía | 400; `BAD_REQUEST` | `User addition or removal is not allowed in update. Use the dedicated add/remove users endpoints.` | &#x200B;1. **Desarrollador:** quita `data` del cuerpo del PUT y conserva solo los campos de metadatos admitidos. 2. **Administrador:** confirma si la intención real es un cambio de nombre/descripción o un cambio directo de pertenencia. 3. **Desarrollador:** utiliza la correspondiente solicitud de suscripción dedicada con sus propias comprobaciones y confirmación. |
| PUT proporciona `name` en blanco | 400; `BAD_REQUEST` | `name cannot be blank when provided` | &#x200B;1. **Desarrollador:** proporciona un nombre que no esté en blanco u omítalo al cambiar solo la descripción. 2. **Administrador:** confirme el nombre del grupo aprobado en **Usuarios > Grupos de usuarios**. 3. **Desarrollador:** vuelve a leer el resultado almacenado después de la solicitud corregida. |
| El grupo actualizado no se puede devolver correctamente | 400; `ERROR_GENERIC` para el error específico | `Error`; `Failed to update user group` | &#x200B;1. **Desarrollador:** lee los detalles del grupo actual antes de volver a intentarlo. 2. **Administrador:** inspecciona el nombre, la descripción, el estado y los cambios que compitan con el grupo en ese momento. 3. **Administrador de integración:** coordina el soporte para una discrepancia no resuelta con una solicitud censurada; no asuma que un error devuelto ha deshecho cada cambio. |

### Errores de suscripción

| Condición | HTTP y IDENTIFICADOR | Título o información de origen exacta | Solución de problemas y propietario ordenados |
| --- | --- | --- | --- |
| La lista de miembros `data` está vacía | 400; `MISSING_PARAM` con `errorId=EMPTY_USER_IDS` | `Missing Param`; `UserIds empty` | &#x200B;1. **Desarrollador:** proporciona al menos un identificador de usuario válido. 2. **Administrador:** confirme la acción de pertenencia directa y usuarios previstos en **Usuarios > Grupos de usuarios**. 3. **Desarrollador:** no usa una matriz vacía como solicitud para borrar el grupo. |
| La adición sincrónica incluye un usuario ya incluido directamente | 400; `INVALID_EXISTENT_USERIDS` | `User Id already Exists`; La información de origen puede enumerar los ID | &#x200B;1. **Desarrollador:** busca una solicitud anterior completada, un lote duplicado o un tiempo de espera ambiguo. 2. **Administrador:** inspecciona inclusiones directas en **Usuarios > Grupos de usuarios**, no solo el recuento efectivo. 3. **Desarrollador:** concilia el resultado deseado y envía solo las nuevas adiciones necesarias. |
| La adición incluye un usuario eliminado | 400; `INVALID_UNPORCESSABLE_USER` | `Deleted Users can not be processed.`; La información de origen puede enumerar los ID | &#x200B;1. **Desarrollador:** quite los identificadores rechazados de la adición planeada. 2. **Administrador:** compruebe el estado de cada usuario en **Usuarios** y siga el proceso del ciclo de vida aprobado si es necesaria una reactivación legítima. 3. **Desarrollador:** vuelva a intentarlo solo después de que se confirme la elegibilidad; un autor no puede anular una comprobación de usuario eliminado. |
| La eliminación sincrónica está dirigida a un usuario ausente de las inclusiones directas | 400; `USERS_NOT_EXIST_IN_GROUP` | `Users do not belong to the Usergroup`; La información de origen puede enumerar los ID | &#x200B;1. **Desarrollador:** compare los identificadores solicitados con las eliminaciones directas previstas y cualquier solicitud anterior correcta. 2. **Administrador:** inspecciona los grupos y exclusiones incluidos en **Usuarios > Grupos de usuarios**; se puede heredar un miembro efectivo. 3. **Administrador o desarrollador:** usa el cambio de regla compatible correspondiente o la solicitud de eliminación directa corregida; no elimine la pertenencia heredada repetidamente. |
| La eliminación sincrónica dejaría vacío un grupo de solo dirección | 400; `PARAM_NOT_AS_EXPECTED` con `errorId=USERGROUP_CANNOT_BE_EMPTY` | `Param not as expected`; `Group should have atleast one user` | &#x200B;1. **Desarrollador:** detenga e inspeccione los grupos incluidos o los usuarios directos finales previstos. 2. **Administrador:** mantiene una audiencia aprobada que no está vacía o revisa el flujo de trabajo de eliminación de grupos independiente si el grupo ya no es necesario. 3. **Desarrollador:** no agregue un miembro de producción ficticio o suponga que la ruta asincrónica anula la restricción de estado final. |
| La membresía efectiva difiere de un cambio exitoso de inclusión directa | Puede ser un éxito 204/2020, no necesariamente un error de API | Las reglas de grupo incluido, las exclusiones o un resultado posterior no confirmado pueden explicar la diferencia | &#x200B;1. **Desarrollador:** compruebe el usuario exacto a través de una lectura de pertenencia completa admitida, no solo `userCount`. 2. **Administrador:** inspecciona inclusiones directas, grupos incluidos y exclusiones en **Usuarios > Grupos de usuarios**. 3. **Desarrollador:** concilia la audiencia basada en reglas prevista; no sobrescriba criterios no relacionados ni repita la escritura a ciegas. |

### Errores de validación de solicitudes asincrónicas

Los errores de validación inmediatos son diferentes de los resultados de webhook posteriores. Para un error de transporte o envío ambiguo, no suponga que no se puso nada en cola.

| Condición | HTTP y IDENTIFICADOR | Título o información de origen exacta | Solución de problemas y propietario ordenados |
| --- | --- | --- | --- |
| La matriz de identificadores asíncronos es demasiado grande | 400; `BAD_REQUEST`, potencialmente con `errorId=BAD_REQUEST` | `Bad request. Check url, params and headers`; `Model size exceeded` | &#x200B;1. **Desarrollador:** dividido en lotes de un máximo de 20 identificadores de usuario distintos. 2. **Desarrollador:** proporciona a cada lote planeado su propio registro de correlación y conserva el contexto de grupo/acción. 3. Ninguna configuración de grupo de administradores o autores aumenta el tamaño de la solicitud documentada; el **Administrador de integración** coordina las preguntas de límite de servicio. |
| Demasiadas entradas de metadatos | 400; `BAD_REQUEST`, potencialmente con `errorId=BAD_REQUEST` | `Metadata counts exceeded` | &#x200B;1. **Desarrollador:** reduce los metadatos a un máximo de 50 entradas, incluida la clave de correlación. 2. **Desarrollador:** mantiene solo las cadenas concisas no confidenciales necesarias para hacer coincidir la devolución de llamada. 3. No se requiere ningún cambio en la IU del grupo o autor; el **Administrador de integración** comprueba las preguntas del servicio específicas de la cuenta solo si falla una pequeña solicitud válida. |
| La longitud de clave/valor combinada de metadatos es demasiado grande | 400; `BAD_REQUEST`, potencialmente con `errorId=BAD_REQUEST` | `Metadata size exceeded` | &#x200B;1. **Desarrollador:** reduce la suma de todas las longitudes de clave y valor a un máximo de 1000 caracteres, con margen de ampliación. 2. **Desarrollador:** almacena grandes registros de origen en tu propio sistema y envía una breve referencia. 3. No incluya credenciales en los metadatos; ningún cambio de IU de administrador o autor repara una carga útil de gran tamaño. |
| Los metadatos tienen valores nulos o no admitidos, o no conservan los tipos deseados | Puede devolver 400, omitirse en formularios no compatibles o normalizarse | No se promete ningún identificador de error único para cada problema de forma de metadatos | &#x200B;1. **Desarrollador:** envía un objeto con valores de cadena no nulos y una cadena no en blanco `event_id` si lo proporciona. 2. **Desarrollador:** compare el ID devuelto inmediato y la solicitud reflejada en lugar de asumir la conservación de JSON byte a byte. 3. Ningún cambio de IU de grupo corrige la forma de los datos; el **administrador de integración** comprueba la configuración de devolución de llamada solo para un problema de entrega independiente. |
| El envío falla o se agota el tiempo | El error específico de la API puede ser 400; `ERROR_INTERNAL` | `An internal error occurred`; `Failed to call API` | &#x200B;1. **Desarrollador:** conserva el identificador de correlación deseado y comprueba si ya existe un cambio de resultado o de pertenencia. 2. **Administrador de integración:** compruebe la conectividad del servicio/agente de escucha y coordine la compatibilidad con los detalles censurados. 3. **Desarrollador:** decide un reintento solo después de reconciliar el resultado incierto; la palabra internal no significa HTTP 500 o repetición segura. |

Los errores de cuerpo compartido, ID de usuario y estado de grupo también se aplican a ambos métodos asincrónicos. Los nombres y errores de validación pueden aparecer antes de la comprobación de tamaño, por lo que no es necesario que un lote grande mal formado falle primero con un mensaje de tamaño.

### Errores de finalización asíncrona

Estos son los problemas de finalización notificados después de la aceptación. No son el estado HTTP de la solicitud original. Un error de finalización informa de `data.status` como `FAILURE`, con el identificador en `data.error.errorCode` y el texto en `data.error.description` (consulte [Claves de devolución de llamada exactas](#exact-callback-keys)). Procese el estado real y los detalles devueltos.

| Problema de finalización | Posible identificador / mensaje | Solución de problemas y propietario ordenados |
| --- | --- | --- |
| El grupo no está disponible durante el procesamiento | `USER_GROUP_NOT_FOUND` / `User group not found` | &#x200B;1. **Desarrollador:** coincide la finalización con el lote de grupo/acción almacenado. 2. **Administrador:** compruebe si se quitó el grupo o si el destino era incorrecto en **Usuarios > Grupos de usuarios**. 3. **Desarrollador:** elija un destino existente aprobado antes de volver a enviarlo; no sustituya un grupo diferente automáticamente. |
| El grupo se eliminó | `USER_GROUP_DELETED` / `User group is deleted` | &#x200B;1. **Desarrollador:** detenga las acciones dependientes del lote con error. 2. **Administrador:** confirma el ciclo de vida del grupo deseado y elige una audiencia activa aprobada si es necesario. 3. **Desarrollador:** no vuelva a intentar escribir en el grupo Eliminado ni invente un cuerpo de restauración. |
| El grupo es de solo lectura durante el procesamiento | `USER_GROUP_READ_ONLY` / `User group is read only` | &#x200B;1. **Desarrollador:** error de registro sin tratar el envío como correcto. 2. **Administrador:** inspeccione el grupo en **Usuarios > Grupos de usuarios** y seleccione una audiencia editable compatible. 3. **Desarrollador:** vuelva a enviar solo después de que el destino sea apropiado; un autor no puede conceder la editabilidad. |
| La eliminación dejaría un grupo vacío de solo acceso directo | `GROUP_CANNOT_BE_EMPTY` / `Group cannot be empty` | &#x200B;1. **Desarrollador:** concilia los usuarios finales previstos y los grupos incluidos. 2. **El administrador:** aprueba una audiencia no vacía o una decisión de eliminación de grupo independiente. 3. **Desarrollador:** revise la operación planeada; no se base en la aceptación para eludir la verificación de estado final. |
| La actualización no se completó | `UPDATE_FAILED` / `Update failed` | &#x200B;1. **Desarrollador:** conserva la solicitud y el resultado real, y comprueba el abono actual. 2. **Administrador:** compruebe el grupo y cualquier edición simultánea. 3. **Administrador de integración:** es compatible con las coordenadas si el resultado no está claro; reintentar sólo después de la reconciliación. |
| Error de procesamiento | `INTERNAL_ERROR`; los detalles pueden variar | &#x200B;1. **Desarrollador:** registra el estado o los detalles reales e inspecciona el abono actual antes de repetir la solicitud. 2. **Administrador de integración:** compruebe el problema de devolución de llamada y servicio con la compatibilidad al usar datos censurados. 3. **Administrador:** confirma el estado del grupo y la audiencia prevista; no cambie las reglas de grupo no relacionadas simplemente para suprimir un fallo técnico. |
| No se puede encontrar ninguna devolución de llamada de finalización o correlación | No se ha establecido ningún resultado completado | &#x200B;1. **Desarrollador:** compruebe los `event_id` inmediatos guardados, el nombre del evento, la cuenta y los registros de devolución de llamada para cada evento. 2. **Administrador de integración:** comprueba **Webhooks**, selección del desencadenador, estado de activación, autenticación, URL de destino y **Webhooks de prueba**. 3. **Administrador/desarrollador:** confirme la pertenencia y concilie el resultado desconocido antes de volver a intentarlo; una prueba de conectividad no es un resultado por lotes. |

### Errores de servicio, dirección descendente y puerta de enlace

| Condición | HTTP y manejo de mensajes | Solución de problemas y propietario ordenados |
| --- | --- | --- |
| Otro error de solicitud interno o descendente | Algunos errores de nivel de API `ERROR_INTERNAL` / `ERROR_OTHER` son 400 con `An internal error occurred`; la traducción descendente exacta puede variar | &#x200B;1. **Desarrollador:** inspecciona el estado o título real, conserva la operación deseada y lee el estado anterior antes de repetir una escritura. 2. **Administrador:** compruebe el estado del grupo o usuario correspondiente y si se está ejecutando otro proceso de cuenta aprobado. 3. **Administrador de integración:** admite coordenadas si una solicitud mínima válida continúa fallando; proporcionar detalles censurados, no tokens o diagnósticos que contengan información personal. |
| Limitación | Una puerta de enlace puede devolver 429; no se ha prometido el sobre de error específico de esta familia | &#x200B;1. **Desarrollador:** acepta Reintentar-Después cuando se proporciona, reduce la concurrencia y usa el retroceso limitado para los reintentos apropiados. 2. **Administrador de integración:** revisa el tráfico agregado de la aplicación y las tasas publicadas por operación. 3. **Desarrollador:** concilie una escritura incierta antes de volver a intentarlo; ninguna configuración de IU de grupo o autor elimina los límites de velocidad. |
| Estado de la puerta de enlace, método, tipo de medio o servicio ascendente fuera de los errores de API enumerados | Las puertas de enlace pueden devolver 403, 404, 405, 406, 415, 5xx o un cuerpo diferente | &#x200B;1. **Desarrollador:** comprueba el host, el método, la ruta de acceso, los encabezados y los identificadores de solicitud sin registrar secretos. 2. **Administrador de integración:** investiga la autorización, la directiva de puerta de enlace o la disponibilidad del servicio como indica la respuesta real. 3. **Administrador/autor:** comprueba la configuración de grupo o contenido solo cuando el error identifica ese recurso; no utilice las ediciones de la interfaz de usuario como reparación universal. |
| HTTP 200 con resultados o advertencias parciales o vacíos | Inspect `data`, identificadores solicitados frente a devueltos, continuación y `meta.errors` cuando están presentes | &#x200B;1. **Desarrollador:** no supone que se devolvieron todos los campos o identificadores solicitados; conciliar la respuesta completa. 2. **Administrador:** confirme el grupo, usuario o catálogo deseado de forma independiente en la interfaz de usuario correspondiente. 3. **Desarrollador:** repetir solo la lectura autorizada necesaria o elevar una discrepancia reproducible; una lista vacía no es prueba de una entrada válida o de que no hay datos de cuenta. |

## Notas importantes de uso

- **Elija deliberadamente el rol efectivo.** Un alumno solo puede enumerar sus propios grupos mediante la única operación de alumno admitida. El acceso de administrador no convierte el filtro de anuncio de solo alumno en un parámetro de administrador.
- **Tratar la suscripción directa y efectiva por separado.** Un usuario puede aparecer a través de un grupo incluido y una exclusión puede afectar a la audiencia final. Los cuerpos de adición y eliminación directa no son un editor de criterios completo.
- **No utilice modelos de respuesta como cuerpos de escritura.** La creación y el PUT utilizan campos de nombre/descripción planos; la suscripción utiliza un contenedor de matriz de identificador de usuario. Un ID de grupo no es un ID de usuario.
- **No inferir un tamaño máximo de grupo a partir de un límite de solicitudes.** El límite de creación de 100 usuarios, el tamaño de lote asincrónico de 20 usuarios, el límite de búsqueda de 10 ID y los tamaños de página de lectura sirven para diferentes propósitos.
- **Mantener las búsquedas de ID conocidos separadas de los filtros.** Los filtros se pueden omitir con `ids`; una combinación de solicitudes no es una regla de autorización o selección de datos fiable.
- **Compruebe la respuesta que realmente llegó.** Un grupo creado utiliza 201; las tres operaciones síncronas sin contenido utilizan 204; un envío asincrónico usa 200 con `event_id`. No necesita un recurso JSON en una respuesta sin contenido.
- **Un título de error no es una clase HTTP.** HTTP 400 es el código de error interno para varios errores de la capa de API. Algunos objetos que faltan también devuelven 400, no 404.
- **No existe ningún gráfico de inclusión aquí.** Las relaciones que faltan no prueban la ausencia de miembros. Utilice las lecturas independientes admitidas, no las rutas de inclusión inventadas o la pluralización de recursos genéricos.
- **No convertir la búsqueda en una garantía de unicidad.** Lea los detalles del grupo seleccionado y confirme su idoneidad. Esta guía no garantiza la semántica exacta de coincidencia de nombre ni la directiva de nombre duplicado.
- **Un cursor es un contexto de continuación temporal.** No lo retenga como un punto de comprobación de sincronización duradero. Las listas de grupos no son una fuente de eliminación/cambio ni una instantánea atómica.
- **Use la correlación asíncrona con cuidado.** Conserva `event_id` y correlaciona cada evento de devolución de llamada. No suponga que la reutilización de un valor del llamador impide el envío duplicado o que una marca de tiempo muestra una fecha límite de procesamiento.
- **Coordinar cambios en el mismo grupo.** Evite las escrituras superpuestas sin seguimiento o una mezcla de ediciones de interfaz de usuario y API que la aplicación no pueda reconciliar. Estas operaciones no documentan un token de concurrencia de cliente o una transacción de varias solicitudes.
- **Compruebe el acceso de aprendizaje descendente por separado.** Los abonos de grupo, el uso compartido de catálogos, la habilitación de catálogos, las recomendaciones, la publicación de formación y la inscripción son configuraciones distintas.
- **Conserva los límites de seguridad en tu integración.** ID de grupo de Protect, datos de miembros, tokens, autenticación de devolución de llamada y registros. Un campo o filtro de respuesta seleccionado no es un límite de permiso.

## Crear flujos de trabajo comunes

### Crea una audiencia personalizada y confírmalo

1. **Administrador:** aprueba al público y elige a los usuarios iniciales que cumplan los requisitos en la cuenta. Compruebe que no existe todavía un grupo personalizado adecuado.
2. **Desarrollador:** envíe el cuerpo de creación plano con entre 1 y 100 ID de usuario ACTIVE distintos, utilizando un token de `admin:write` autorizado.
3. Registre el identificador de grupo de la respuesta 201 y lea los detalles del grupo con `admin:read`.
4. Confirme los metadatos almacenados y los miembros efectivos. Si la descripción se ha omitido o está vacía, revise la reserva almacenada en lugar de suponer que sigue ausente.
5. Añada más usuarios directos a través del flujo de trabajo de la suscripción admitida, confirmando cada solicitud o lote. No suponga que el grupo inicial y las escrituras posteriores son una transacción.
6. **Administrador:** configure por separado cualquier uso compartido de catálogo, recomendación, asignación u otro flujo de trabajo dependiente.

### Reconciliar una audiencia externa

1. **Desarrollador:** define qué sistema posee la lista de usuarios directos prevista. No suponga que todos los miembros efectivos son miembros directos que su integración debe eliminar.
2. **Administrador:** inspecciona exclusiones e inclusiones basadas en grupos y acuerda cómo interactúan con la audiencia del sistema externo.
3. Lea los datos necesarios de cuenta/usuario/grupo con el permiso correspondiente, siguiendo todas las páginas. Asigne identidades externas a identificadores de usuario numéricos de ALM reales.
4. Separar las adiciones directas previstas de las absorciones directas. Antes de cambiar nada, debe comprobar si el usuario cumple los requisitos, si es editable en grupo y si es necesario.
5. Utilice pequeñas solicitudes síncronas para un flujo interactivo aprobado o envíe lotes asíncronos de un máximo de 20 usuarios con registros de correlación independientes.
6. Realiza el seguimiento de fallos independientemente. Confirmar el abono efectivo final después del procesamiento en lugar de deducirlo de un recuento enviado.
7. Investigar suscripciones heredadas o excluidas inesperadas con el administrador. No sobrescriba criterios no relacionados ni utilice un cursor de búsqueda guardado como siguiente punto de inicio de la sincronización.

### Cambiar el nombre de un grupo sin cambiar la pertenencia

1. **Administrador:** confirme el grupo personalizado editable exacto y el nuevo nombre o descripción aprobados.
2. **Desarrollador:** lee el grupo actual y, a continuación, envía al PUT solo los campos planos admitidos que se deseen. Omitir `data` por completo.
3. Compruebe el ID de grupo devuelto y vuelva a leer los detalles. Confirme los valores almacenados en lugar de depender únicamente de un estado 200.
4. Deja intactos los abonos directos, los grupos incluidos, las exclusiones y el ciclo de vida del grupo. Una descripción vacía no es una operación de borrado documentada.

### Investigar la ausencia de un catálogo o recomendación de un alumno

1. **Desarrollador:** confirme el token del alumno y use su propio ID para la lectura del abono. No utilice un token de alumno compartido para otra persona.
2. **Administrador:** compruebe el abono de alumno y efectivo en **Usuarios > Grupos de usuarios**, incluidas inclusiones y exclusiones.
3. Para acceder al catálogo, compruebe **Catálogos > catálogo seleccionado > Compartir internamente**, los grupos de destino y la habilitación del catálogo. Un resultado de grupo por sí solo no concede acceso al catálogo.
4. Para ver recomendaciones, compruebe **Anuncios**, la audiencia de recomendaciones, la publicación/programación y la configuración de visualización del nombre del grupo. El filtro Solo anuncios para alumnos no es una lista de todas las audiencias de anuncios.
5. **Administrador autor o propietario de contenido:** compruebe la publicación o disponibilidad del curso de formación solo cuando el problema descendente identifique contenido. La propiedad del contenido no concede permisos de edición de grupo.
6. Vuelva a probar la vista de alumno adecuada. No cambie la pertenencia al grupo simplemente para solucionar un token no válido, un ID de usuario incorrecto o una consulta no compatible.

### Retirar una audiencia gestionada por integración

1. **Desarrollador:** detiene las nuevas escrituras automatizadas en el grupo deseado y concilia los lotes asincrónicos pendientes antes de un cambio de ciclo de vida.
2. **Administrador:** revise el catálogo, la recomendación, la asignación y las dependencias de informes, y decida si se debe eliminar el grupo.
3. Lea los detalles del grupo para confirmar que el destino es un grupo personalizado editable y que aún no se ha eliminado.
4. Envíe el DELETE de grupo compatible sin cuerpo y considere un 204 como correcto sin el análisis JSON.
5. Confirme el estado del grupo mediante una lectura autorizada y actualice sus propios registros. No suponga que los registros de usuario se han eliminado, que las inscripciones anteriores se han revertido o que existe un punto final de restauración.
6. Si el resultado es incierto, revise el estado antes de volver a intentarlo. La eliminación repetida puede devolver un error de grupo eliminado.

## Prepararse para el inicio

Utilice una cuenta de prueba y un pequeño conjunto de registros de prueba aprobados. Los ID de ejemplo de esta guía no son pruebas reales.

| Verificar | Propietario | Criterio de finalización |
| --- | --- | --- |
| Región y autorización correctas | Administrador/desarrollador de integración | Los hosts de autorización y API coinciden con la cuenta; los tokens están protegidos |
| Separación del alumno y el administrador | Desarrollador | La lectura automática del alumno funciona para el usuario que ha iniciado sesión; no se ofrecen las operaciones de alumno no compatibles |
| Solicitudes de lectura | Desarrollador / Administrador | Las listas de cuentas, detalles, búsquedas, grupos secundarios y grupos de usuarios se interpretan como sus propias formas de recursos |
| Paginación y filtros | Desarrollador | Los flujos de desplazamiento ordinario y de cursor de búsqueda se controlan por separado; Las búsquedas de ID no dependen de filtros; se gestiona la excepción del anuncio del alumno |
| Cuerpo de creación plano | Desarrollador / Administrador | Se crea un grupo personalizado de prueba con los usuarios iniciales elegibles, el identificador devuelto se registra y los valores almacenados se confirman |
| comportamiento del PUT | Desarrollador / Administrador | El nombre y la descripción se leen de nuevo; no se envían datos de pertenencia; Los valores nulos o vacíos no se utilizan como garantía de borrado |
| Abono sincrónico | Desarrollador / Administrador | Se confirman los resultados de agregar o quitar, incluidos los casos ya directos, heredados, excluidos y de último usuario |
| Envío asíncrono | Desarrollador | Cada lote permanece dentro de los límites de usuario/metadatos y se almacena con su propio registro de grupo/acción/correlación |
| Finalización asíncrona | Administrador/desarrollador de integración | Las devoluciones de llamada de adición y eliminación reales coinciden, los estados se procesan y el abono previsto se confirma |
| Resultados y repeticiones desconocidos | Desarrollador | Los tiempos de espera, las devoluciones de llamada repetidas, los resultados que faltan y las escrituras ambiguas no producen una nueva presentación a ciegas |
| Presentación de errores | Desarrollador | La aplicación acepta varios sobres de error, conserva títulos e ID útiles y no expone datos personales o de diagnóstico |
| Eliminación de grupos | Administrador/desarrollador | La eliminación de pruebas aprobada no devuelve ningún contenido y se confirma por separado del ciclo de vida del usuario o la inscripción |
| Flujos de trabajo dependientes | Administrador/autor, si procede | El uso compartido de catálogos, los anuncios y los requisitos previos de contenido se comprueban de forma independiente |
| Control de tráfico | Administrador/desarrollador de integración | Las tasas de operación publicadas y las respuestas de servicio observadas se respetan sin asumir puntos finales ilimitados no listados |

Antes de que cambie la producción, indique quién es el propietario de las reglas de grupo, qué sistema tiene el abono directo, quién puede aprobar la eliminación y cómo resolverá el equipo un lote enviado con un resultado desconocido. Estas operaciones no establecen atomicidad de solicitudes múltiples, entrega exactamente una vez, garantía de tiempo de finalización o capacidad ilimitada de lote/exportación.

## Preguntas más frecuentes

**¿Puede un alumno crear o modificar su propio grupo?**
Ninguna operación en esta etiqueta proporciona esa capacidad. La operación del alumno es `GET /users/{userId}/userGroups` para el ID del propio alumno autenticado. La creación, las actualizaciones de metadatos, los cambios de pertenencia, la eliminación de grupos, el listado de cuentas, los detalles, la búsqueda y las lecturas de grupos secundarios son operaciones de administrador aquí.

**¿El acceso de administrador incluye el filtro de anuncio de alumno?**
No como parámetro de administrador publicado. `filter.announcedGroupsOnly` es solo para alumnos y su significado es específico para calificar anuncios de recomendación. No lo añada a una solicitud de administrador que espere la vista del alumno.

**¿Puedo crear un grupo vacío o crear uno usando solo un nombre?**
No mediante esta operación de creación. Enviar un nombre que no esté en blanco y 1-100 usuarios distintos de ACTIVE de la misma cuenta. El flujo de trabajo completo de creación basada en reglas de la IU de administración es diferente del organismo público limitado que se muestra aquí.

**¿Un grupo está limitado a 100 miembros?**
El límite de 100 usuarios se aplica a la solicitud de creación inicial. No establece un tamaño de grupo máximo permanente. El límite de solicitudes asincrónicas es de 20 usuarios por lote, por separado, y no se especifica aquí un límite de pertenencia sincrónica.

**¿Por qué la creación devuelve 201 cuando la referencia muestra 200?**
Creation utiliza 201 Created. Controle el recurso de grupo devuelto y registre el identificador de grupo real. La eliminación de grupos sincrónicos y la adición o eliminación de miembros directos utilizan 204 sin cuerpo, incluso cuando la entrada de éxito genérica de la referencia muestra 200.

**¿Debo colocar un cuerpo de creación o PUT dentro de data.attributes?**
No. Use la matriz de identificadores plana `name`, `description` y, para la creación, la matriz de  inicial `data` que se muestra en la sección correspondiente. El PUT rechaza `data` no nulo. Un modelo de recursos de respuesta no es una plantilla de solicitud.

**¿El DELETE siempre significa que no hay cuerpo?**
No. La eliminación de grupos no tiene cuerpo, pero las operaciones de DELETE de suscripciones sincrónicas y asincrónicas requieren su cuerpo de matriz `data`. Confirme que el cliente HTTP y los servidores proxy lo conservan.

**¿Puedo usar include para recuperar miembros de grupo o grupos secundarios?**
No existe ninguna ruta de inclusión admitida en esta familia. Utilice la lectura independiente del grupo secundario inmediato o la API de usuario de administrador relacionada para los miembros efectivos. Una inclusión omitida no se expande correctamente y todavía puede afectar a la validación genérica del tamaño de página.

**¿Por qué al quitar un usuario quedan en el grupo efectivo?**
La API elimina una inclusión directa, no una ruta basada en reglas a través de otro grupo incluido, y no crea una exclusión. El administrador debe inspeccionar las reglas de inclusión y exclusión. La eliminación directa repetida no sustituye a ese cambio de regla.

**¿Por qué se rechaza la eliminación del último usuario?**
La operación no puede dejar un grupo de solo acceso directo sin ningún usuario. Una eliminación asíncrona se puede aceptar primero y fallar esta condición de estado final más adelante. Pida al administrador que apruebe una audiencia adecuada que no esté vacía o una decisión de eliminación de grupo independiente.

**¿Prueba un event_id asincrónico que los usuarios han cambiado?**
No. Reconoce la presentación. Espere al evento de finalización de adición/eliminación coincidente, inspeccione su estado y confirme el abono deseado cuando sea necesario. No es un ID de API de trabajos ni una clave de impotencia documentada.

**¿Los metadatos proporcionados volverán sin cambios?**
Utilice valores de cadena concisos y no nulos. Otros valores se pueden normalizar en cadenas y ALM puede agregar o generar el ID de correlación. Compara el identificador devuelto y la solicitud con eco real en lugar de suponer una equivalencia de ida y vuelta de JSON arbitraria.

**¿Puedo guardar un cursor de búsqueda y usarlo para la siguiente sincronización diaria?**
No considere un cursor como un punto de comprobación de sincronización duradera. Pertenece a su secuencia de solicitud y no establece una fuente de cambio o eliminación completa. Inicie una nueva exploración y concilie los resultados por identidad de recurso para una sincronización posterior.

**¿Una lista vacía de 200 prueba que los identificadores de usuario, catálogo o grupo eran válidos?**
No. El comportamiento de lista vacía o parcial difiere del comportamiento de recurso único que falta. Confirme el recurso de destino por separado. Un detalle de grupo que falta puede devolver 400 `OBJECT_DOESNT_EXIST`, mientras que la solicitud de grupos de un usuario administrador para un usuario numérico desconocido puede devolver una lista vacía.

**¿Se garantiza que nameStartsWith realice una coincidencia exacta de prefijo?**
El nombre del parámetro y el texto de contención del nombre de la referencia no establecen una semántica coincidente exacta. Pruebe el comportamiento de búsqueda que necesita la aplicación, inspeccione los nombres devueltos y use el ID del grupo seleccionado para obtener detalles. No utilice la búsqueda como una comprobación exacta de exclusividad.

**¿Puede un autor reparar un error de grupo de solo lectura o de OAuth?**
Un autor no anula los permisos de grupo ni los permisos de OAuth. El administrador posee la configuración de grupo/usuario y el administrador de integración posee la autorización de la aplicación y la configuración de webhook. Involucrar a un autor para requisitos previos específicos de contenido solo cuando sean relevantes.

## Recursos adicionales

| Recurso | Utilícelo para |
| --- | --- |
| [Referencia de la API Swagger de EE. UU.](https://learningmanager.adobe.com/docs/primeapi/v2/) | Seleccione el rol e inspeccione la operación para una cuenta de EE.UU. |
| [Referencia de la API Swagger de la UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | Punto de entrada de referencia regional para una cuenta de la UE |
| [Referencia de API Swagger de APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | Punto de entrada de referencia regional para una cuenta APAC |
| [Referencia de la API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | Punto de entrada de referencia regional para una cuenta de Francia |
| [Manual del desarrollador de Adobe Learning Manager](https://experienceleague.adobe.com/es/docs/learning-manager/using/integration/developer-manual) | Conceptos generales de la API v2 y registro de aplicaciones de OAuth |
| [Grupos de usuarios en Adobe Learning Manager](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/user-management/user-group) | Configuración del grupo de administradores, reglas de inclusión/exclusión, edición, miembros y eliminación |
| [Catálogos](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/catalogs) | Configuración de catálogos, habilitación y uso compartido de grupos |
| [Anuncios](https://experienceleague.adobe.com/es/docs/learning-manager/using/admin/announcements) | Audiencias de recomendaciones y publicación/programación |
| [API públicas asincrónicas para la pertenencia a grupos de usuarios](https://experienceleague.adobe.com/es/docs/learning-manager/using/api-changes/api-changes-alm#asynchronous-public-apis-for-user-group-membership) | Solicitud de asincronía pública e instrucciones de correlación |
| [Vínculos web para agregar y quitar miembros de grupos de usuarios](https://experienceleague.adobe.com/es/docs/learning-manager/using/integration/webhooks/webhooks#webhooks-for-adding-and-removing-user-group-membership) | Eventos de finalización, ejemplos de devolución de llamada y configuración del administrador de integración |

Utilice el host regional asignado a la cuenta para las solicitudes de autorización y de API. Censurar tokens e información personal antes de compartir registros de URL de solicitud, Curl, respuestas o webhook. Cambios de prueba con registros de prueba aprobados antes del uso de producción.
