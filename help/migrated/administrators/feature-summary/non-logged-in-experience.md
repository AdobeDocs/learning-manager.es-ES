---
description: Explica cómo los administradores pueden publicar páginas de aprendizaje y catálogos orientados al público para visitantes anónimos, incluidas las funciones clave, los widgets admitidos, los requisitos previos (conector de acceso a datos de formación), las limitaciones y las directrices para la configuración, la escalabilidad y la migración desde la página principal antigua no conectada.
jcr-language: en_us
title: Configurar y administrar páginas que no han iniciado sesión
exl-id: e4685cab-08ca-4b6b-93f4-a9eecf382dc4
source-git-commit: 08bee52ef36e08ec7c1d5904b422a5e13a246037
workflow-type: tm+mt
source-wordcount: '2946'
ht-degree: 4%
---

# Aprendizaje no conectado en Adobe Learning Manager

La experiencia de no inicio de sesión en Adobe Learning Manager permite a las organizaciones hacer que el contenido de aprendizaje y las páginas del portal sean accesibles para los visitantes sin que tengan que iniciar sesión. Esto ayuda a las organizaciones a llegar a audiencias externas, promover programas de formación y proporcionar a los posibles alumnos, clientes y socios acceso a recursos de formación disponibles públicamente.

Los administradores pueden crear y personalizar páginas públicas mediante una interfaz de arrastrar y soltar. Pueden mostrar cursos, rutas de aprendizaje, categorías y contenido promocional mediante widgets compatibles. Las opciones de marca y localización ayudan a las organizaciones a adaptar la experiencia de aprendizaje a sus necesidades de identidad de marca y audiencia.

Los visitantes pueden examinar catálogos públicos, buscar y filtrar contenido de aprendizaje, y ver páginas de resumen de cursos, rutas de aprendizaje y certificaciones.

<!-- When Administrators enable content playback, visitors can also play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require visitors to sign in.-->

La página Catálogo público en Configuración permite a los administradores seleccionar los catálogos que son de acceso público y administrar cómo los motores de búsqueda y los asistentes de inteligencia artificial detectan las páginas de aprendizaje públicas. Los administradores también pueden configurar los metadatos de página y configurar la entrega de datos para experiencias de aprendizaje personalizadas o descentralizadas.

>[!NOTE]
>
> Las funciones del catálogo público en Configuración de administrador sustituyen al conector de Acceso a datos de formación (TDA), disponible anteriormente en Administración de integración. Para los clientes existentes, se conservan las configuraciones y los catálogos previamente activados se seleccionan automáticamente en la configuración de Catálogo público.

## Casos prácticos del mundo real de experiencias sin inicio de sesión

- **Marketing y divulgación**: Las organizaciones pueden promocionar sus programas de formación a audiencias externas, como clientes potenciales, socios o solicitantes de empleo, haciendo que los catálogos de cursos y los detalles del programa sean públicamente accesibles.
- **Portales de capacitación corporativa**: Las empresas pueden proporcionar un portal público con información sobre el cumplimiento o la incorporación, lo que permite a los nuevos empleados o contratistas ver qué formación está disponible antes de recibir las credenciales.
- **Páginas de destino de eventos o campañas**: Las organizaciones que ejecutan campañas o eventos de aprendizaje pueden crear páginas públicas dedicadas para resaltar los cursos, programas o recursos destacados, lo que aumenta la visibilidad y la participación.
- **Capacidad de detección de inteligencia artificial y búsqueda**: Haz que las páginas de aprendizaje públicas sean reconocibles por los motores de búsqueda compatibles y los asistentes de IA.
<!-- **Public learning**: Allow visitors to access eligible learning content without creating an account or signing in. -->

## Conceptos clave de la experiencia de inicio de sesión no registrado

La experiencia sin iniciar sesión le permite mostrar públicamente el contenido de aprendizaje y las páginas del portal, lo que permite a los visitantes explorar sin iniciar sesión.

- **Configurar catálogo público:** Active el catálogo público desde **Configuración > Catálogo público** y seleccione los catálogos que desee que sean de acceso público.
- **Personalizar páginas públicas:** Crear páginas y menús, agregar widgets compatibles, configurar la marca y la localización, y obtener una vista previa de las experiencias de inicio de sesión y las que no lo son. La visibilidad de los widgets se adapta en función del estado de inicio de sesión del visitante.
- **Habilitar detección de contenido de aprendizaje:** Permite a los visitantes explorar catálogos públicos, buscar y filtrar contenido de aprendizaje, y ver páginas de información general de cursos, rutas de aprendizaje y certificaciones sin iniciar sesión.
- **Configurar la capacidad de búsqueda y detección de IA:** Controlar la forma en que los motores de búsqueda y los asistentes de IA descubren las páginas de aprendizaje público. Configure los metadatos de objetos de aprendizaje individuales y predeterminados para permitir su detección.
- **Configurar la entrega de datos:** Administrar dominios de la lista de permitidos y puntos finales de servicio para experiencias de aprendizaje personalizadas o descentralizadas. <!-- Use Public Catalog reports to monitor anonymous content consumption and monthly active visitors.-->
<!-- **Enable content playback:** Allow visitors to play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require authentication. -->

## Experiencia no registrada en ALM nativo

### Requisitos previos para la experiencia sin sesión iniciada

Antes de configurar la experiencia de no inicio de sesión en Adobe Learning Manager, asegúrese de lo siguiente:

- Tiene acceso de administrador a Adobe Learning Manager.
- Los catálogos que desea hacer accesibles a los visitantes que no han iniciado sesión se configuran como catálogos públicos.
- Su cuenta de Adobe Learning Manager se configura con un dominio personalizado si desea permitir la detección pública a través de motores de búsqueda y asistentes de inteligencia artificial.

### Qué pueden hacer los visitantes sin iniciar sesión

Según la configuración del Catálogo público, los visitantes pueden:

- Examine catálogos públicos y filtre los objetos de aprendizaje disponibles.
- Busque contenido de aprendizaje disponible públicamente.
- Consulte las páginas de información general de cursos, rutas de aprendizaje y certificaciones.
- Explora contenido promocional, banners y widgets admitidos en páginas públicas.
<!-- Play eligible self-paced learning modules when content playback is enabled and the modules are marked for public consumption by the author. -->
- Los visitantes deben iniciar sesión para inscribirse en objetos de aprendizaje o acceder a funciones que requieren un usuario autenticado.

### Lo que no está disponible sin iniciar sesión

En un sitio sin sesión iniciada, los visitantes no pueden tener acceso a características o contenido que requieran autenticación del usuario. No pueden inscribirse en cursos de formación, iniciar o consumir cursos, ni acceder a widgets personalizados como Mi aprendizaje, Calendario, Cumplimiento, Tabla de posiciones o Aprendizaje social. Estos widgets dependen de los datos específicos del usuario y solo están disponibles después de iniciar sesión.

### Widgets admitidos en modo sin inicio de sesión

En el modo sin conexión, solo se admiten los widgets que no requieren datos específicos del usuario. Estos incluyen:

- Widget de categorías, que muestra las categorías de formación disponibles.
- Widget de cursos y rutas, que muestra los cursos y las rutas de aprendizaje del catálogo público.
- Cuadro de contenido, para agregar texto estático, imágenes o contenido promocional.
- widget de HTML, para incrustar contenido de HTML personalizado.
- Widget de Iframe, para mostrar sitios, vídeos o herramientas externos en la página.
- Los widgets que requieren contexto de usuario, como Mi aprendizaje, Calendario, Cumplimiento, Tabla de posiciones y Aprendizaje social, no están disponibles en el modo sin conexión.

Los widgets que requieren contexto de usuario, como Mi aprendizaje, Calendario, Cumplimiento, Tabla de posiciones y Aprendizaje social, no están disponibles en el modo sin conexión.

### Iniciar las opciones de la página de inicio

En la página principal de Adobe Learning Manager, seleccione **Marca**. A continuación, en el panel izquierdo, seleccione No registrado en la página de inicio.

![opciones de la página principal](assets/non-logged-in-homepage.png)

*Seleccione la opción No registrado en la página de inicio*

### Añadir un banner

Añada un banner para incluir un anuncio de marketing o uno de los temas más popular del día. Seleccione **Agregar banner**.

![banner](assets/add-banner-image.png)

*Agregar un banner*

Busque la ubicación de la imagen que se utilizará como banner. A continuación, proporcione un vínculo como botón de acción en la imagen del banner.

### Añadir categorías

Este componente se puede utilizar para filtrar catálogos por etiquetas, aptitudes y catálogos. Esta sección contiene un encabezado y una descripción para cada categoría. Al hacer clic, se redirige al usuario a la página del catálogo con los filtros aplicados.

Seleccione **[!UICONTROL Agregar categoría]**. A continuación, introduzca los detalles de la categoría.

![agregar categoría](assets/add-category.png)

*Agregar las categorías*

Guarde la categoría. La categoría se añade a la sección.

### Añadir un catálogo

Añada un catálogo para los usuarios que no hayan iniciado sesión, de modo que puedan examinar toda la formación en la plataforma.

![agregar catálogo](assets/add-catalog.png)

*Agregar un catálogo*

Estarán presentes todos los cursos de formación exportados.

## Activar catálogo público en Adobe Learning Manager {#activate-public-catalog}

La configuración del **Catálogo público** reemplaza el conector TDA que estaba disponible en **Integration Admin**, que era necesario para que el contenido de aprendizaje estuviera accesible para los visitantes que no hubieran iniciado sesión. Ahora puede administrar el acceso público al contenido de aprendizaje directamente desde **Configuración** > **Catálogo público** sin configurar un conector independiente.

>[!NOTE]
>
> A partir de la versión de diciembre de 2026, el conector de TDA ya no está disponible en **Administrador de integración**. Para los clientes existentes, se conservan las configuraciones y los catálogos habilitados anteriormente se seleccionan automáticamente en la configuración de **Catálogo público**.

Antes de la activación, la página **Public Catalog** muestra un banner con el botón **Activar catálogo público**. La configuración debajo del banner no estará disponible hasta que active el catálogo público. Una vez activado, puede configurar el acceso al catálogo, la búsqueda de <!--content playback --> y la capacidad de detección de IA, los metadatos de la página de información general y la entrega de datos.

Para activar el **Catálogo público**:

1. Inicie sesión en Adobe Learning Manager como **administrador**.

2. Seleccione **Configuración** en el panel de navegación izquierdo.

   ![Navegación de configuración del administrador](./assets/administrator-settings-navigation.png)

3. Seleccione **Catálogo público**.

   Se abre la página **Catálogo público**.

   ![Página de configuración del catálogo público](./assets/public-catalog-settings-page.png)

4. Seleccione **Activar catálogo público**.

   Aparece la ventana emergente **Activar catálogo público**.

   >[!NOTE]
   > 
   > La activación del catálogo público para una cuenta no se puede revertir.

   ![Activar confirmación de catálogo público](./assets/activate-public-catalog-confirmation.png)

5. Seleccione **Continuar**.

   Aparece un mensaje de confirmación que indica que se ha activado el **Catálogo público**. Ahora puede configurar la configuración de **Catálogo público**.

   ![Activación correcta del catálogo público](./assets/public-catalog-activation-success.png)

La página **Catálogo público** también muestra la configuración del conector **Training Data Access (TDA)** disponible anteriormente en **Integration Admin**, incluidos los dominios permitidos y las direcciones URL de servicio en la sección **Entrega de datos**. Vea [Entrega de datos](#update-training-data-access-integrations-for-public-catalog) para obtener más información.

## Seleccionar catálogos para acceso público

Elija los catálogos que los visitantes pueden examinar. Solo los objetos de aprendizaje de estos catálogos aparecen de forma pública y están disponibles para los motores de búsqueda y los asistentes de inteligencia artificial. Solo los catálogos habilitados pueden optar a experiencias sin sesión iniciada.

Para activar el acceso al catálogo:

1. Seleccione **Editar catálogos** en **Acceso al catálogo**.

   Aparece el cuadro de diálogo **Seleccionar catálogos públicos**.

   ![Cuadro de diálogo Seleccionar catálogos públicos](./assets/select-public-catalogs-dialog.png)

2. Utilice las siguientes opciones para seleccionar los catálogos que desea convertir en públicos:

   | Opción | Descripción |
   | --- | --- |
   | Buscar catálogos | Buscar un catálogo específico por nombre. |
   | Hacer públicos todos los catálogos | Haga públicos todos los catálogos habilitados. Cualquier catálogo que se añada o active posteriormente se hará público automáticamente. |
   | Seleccionar todo | Seleccione todos los catálogos que aparecen actualmente en el cuadro de diálogo. |
   | Seleccionar catálogos individuales | Seleccione las casillas de verificación junto a los catálogos que desea hacer públicos. <br> **Nota**: Para las nuevas cuentas, todos los catálogos se deseleccionan de forma predeterminada. Para las cuentas existentes, los catálogos previamente activados se seleccionan automáticamente. |

3. Seleccione **Aplicar**.

   Los objetos de aprendizaje de los catálogos seleccionados aparecen en el sitio público.

   ![Resumen de selección de catálogo público](./assets/public-catalog-selection-summary.png)

4. Seleccione **Guardar**.

## Configurar la detección de cursos públicos

La configuración de búsqueda y descubrimiento de inteligencia artificial se aplica a las academias alojadas en Adobe Learning Manager, también conocidas como academias nativas, y requiere un dominio personalizado. Las academias descentralizadas gestionan el procesamiento y el rastreo en su propia interfaz de usuario y utilizan los metadatos que Adobe Learning Manager proporciona a través de la API pública.

Adobe Learning Manager puede hacer que los motores de búsqueda y los asistentes de inteligencia artificial puedan encontrar las páginas de sus cursos públicos, las rutas de aprendizaje y las certificaciones. Como administrador, puede elegir qué rastreadores pueden acceder a sus páginas públicas y qué títulos y descripciones muestran.

### Acerca del descubrimiento de cursos públicos

Los motores de búsqueda y los asistentes de inteligencia artificial utilizan programas automatizados, denominados rastreadores, para leer páginas web. Adobe Learning Manager permite o bloquea dos grupos de rastreadores para los catálogos que ha hecho públicos. Para cada curso público, Adobe Learning Manager genera un título meta a partir del título del curso, una descripción meta a partir de la descripción corta y datos estructurados.

Cuando visita un explorador, Adobe Learning Manager proporciona una versión preprocesada de la página que incluye el título, la descripción, los detalles del curso y la lista de módulos. Adobe Learning Manager también genera un mapa del sitio y un archivo robots.txt para cada academia, en función de su configuración. El mapa del sitio muestra solo los cursos de los catálogos seleccionados y utiliza direcciones URL legibles que incluyen el título del curso.

Los rastreadores solo ven lo que un visitante puede ver sin iniciar sesión. Permitir un rastreador no garantiza que un motor de búsqueda o un asistente de inteligencia artificial indexe, clasifique o cite sus páginas.

>[!NOTE]
> 
> Cuando **Detección pública** está habilitada, los rastreadores de IA pueden leer los metadatos del curso, como el título, la descripción, el identificador del curso, el tipo de aprendizaje, la duración, las aptitudes y la información de finalización. Los rastreadores no reciben el contenido del módulo.

Para habilitar la detección pública:

1. Habilite **Detección pública**.

   Aparecen las opciones **Rastreadores permitidos** y **Metadatos de página predeterminados**.

   >[!NOTE]
   > 
   > La visibilidad pública solo se puede activar en cuentas con un dominio personalizado.

   ![Configuración de descubribilidad pública](./assets/public-discoverability-settings.png)

2. Seleccione uno o ambos tipos de rastreador de **Rastreadores permitidos**:

   1. **Exploradores de búsqueda**: Permite que los motores de búsqueda, como Googlebot, Bingbot y otros rastreadores de búsqueda, descubran páginas de cursos públicos.

   2. **rastreadores de IA**: Permite a los asistentes de IA, como OAI-SearchBot, Claude-SearchBot, PerplexityBot y otros, descubrir y consultar cursos públicos.

   >[!NOTE]
   > 
   > Adobe Learning Manager actualiza el archivo **robots.txt** en función de tu selección de explorador. Cuando **Detección pública** está deshabilitada, se puede acceder a las páginas públicas a través de vínculos directos, pero los rastreadores que se rigen por esta configuración no pueden tener acceso a ellas.

3. Escriba lo siguiente en **Metadatos de página predeterminados**:

   1. **Meta Title**: Introduzca el título que aparece como titular en los resultados de búsqueda. Puede introducir hasta 60 caracteres.

   2. **Meta Description**: Introduzca la descripción que aparece debajo del título en los resultados de búsqueda. Puede introducir hasta 160 caracteres.

      Adobe Learning Manager utiliza estos metadatos para páginas de catálogo y de búsqueda y como reserva para objetos de aprendizaje sin metadatos generados o especificados por el autor.

4. Seleccione **Guardar**.

### Control de metadatos para objetos de aprendizaje individuales

La sección **Metadatos de la página de información general** le permite configurar metadatos, como meta títulos y meta descripciones, para objetos de aprendizaje individuales. Puede elegir que Adobe Learning Manager genere metadatos automáticamente o permitir que los autores proporcionen metadatos para cada curso, ruta de aprendizaje y certificación.

Para configurar los metadatos de la página Información general:

1. Si está habilitada la detección pública, habilite **Metadatos por objeto de aprendizaje** para usar metadatos individuales para cursos, rutas de aprendizaje y certificaciones. Si está desactivada, todas las páginas de información general utilizan los metadatos de página predeterminados.

   **Nota:** Adobe Learning Manager genera automáticamente datos estructurados (JSON-LD) independientemente de la configuración de metadatos. Los metadatos están disponibles a través de API públicas tanto para academias alojadas en Adobe como descentralizadas.

   ![Configuración de metadatos de página de información general](./assets/overview-page-metadata-settings.png)

2. Seleccione una de las opciones siguientes:

   | **Opción** | **Descripción** |
   |----|----|
   | **Generación automática para cada objeto de aprendizaje** | Learning Manager escribe los metadatos de cada curso, ruta de aprendizaje y certificación a partir de su contenido. |
   | **Los autores rellenan los campos para cada objeto de aprendizaje** | Los autores escriben el meta título y la meta descripción. |

   >[!NOTE]
   > 
   > Adobe Learning Manager genera automáticamente datos estructurados (JSON-LD), independientemente de si los metadatos de la página se generan automáticamente o los introduce el autor de forma manual. Añade el JSON-LD a la sección de cabecera de HTML de la página para ayudar a los motores de búsqueda y otros rastreadores a comprender el contenido y la estructura de las páginas de aprendizaje públicas.
   >
   > Los autores pueden proporcionar metadatos, como el título meta y la descripción, cuando el administrador habilita la opción, pero no necesitan crear JSON-LD manualmente.

3. Seleccione **Guardar**.

   >[!NOTE]
   > 
   > Los cambios en el título del curso, la descripción del curso, el meta título o la meta descripción aparecen en el sitio sin conexión en aproximadamente 10 a 15 minutos.

## Actualizar integraciones de Acceso a datos de formación para el catálogo público

La sección **Entrega de datos** le permite configurar los puntos finales del servicio y los dominios permitidos para distribuir y buscar contenido de aprendizaje público a través de una interfaz de usuario personalizada o descentralizada.

Si anteriormente utilizabas el conector de Acceso a datos de formación (TDA) para distribuir contenido de aprendizaje mediante un sitio descentralizado o una experiencia sin conexión, Adobe Learning Manager ahora determina qué catálogos mostrar en función de la configuración del **Catálogo público**. Compruebe los catálogos seleccionados, los dominios permitidos y los puntos finales de servicio para asegurarse de que la experiencia de aprendizaje público existente sigue funcionando.

### Comprobar catálogos para la integración

La sección **Entrega de datos** proporciona los puntos finales de recuperación y búsqueda necesarios para distribuir y buscar contenido de catálogos públicos en una interfaz de usuario personalizada o descentralizada. Adobe Learning Manager genera automáticamente estos puntos finales al activar **Public Catalog**. Utilice los puntos finales generados para configurar su integración.

Realice estos pasos para cada catálogo que utilice su experiencia pública:

1. Escriba los dominios en **Permitir dominios enumerados** en **Puntos finales**. **Permitir dominios enumerados** especifica los dominios permitidos para llamar a los puntos finales. Este campo es necesario para las interfaces de usuario personalizadas o descentralizadas. De lo contrario, es opcional.

   ![Configuración de puntos finales de entrega de datos](./assets/data-delivery-endpoints-settings.png)

2. Seleccione **Copiar** para copiar las direcciones URL de servicio que desea usar:

   1. **URL del servicio de recuperación de datos**: El punto final de CDN que ofrece contenidos y activos de formación a sus aplicaciones o servicios de interfaz de usuario.

   2. **Dirección URL del servicio de búsqueda**: Un punto final que permite realizar búsquedas y filtrar en el catálogo público.

3. Seleccione **Guardar**.

<!--
## Download Public Catalog Reports

Public Catalog Reports in Adobe Learning Manager allow Administrators to track learning content consumption by visitors who access public catalogs without signing in. These reports provide insights into the content accessed by visitors and the number of unique non-logged-in users who consume learning content each month.

The following reports are available:
- **Content consumption**: Provides details of the learning content accessed by non-logged-in visitors within a selected date range, including the visitor ID, access date and time, content type, and associated learning objects.
- **Monthly active users**: Provides a monthly count of unique non-logged-in visitors who consume learning content. Multiple content accesses by the same visitor within a month are counted as a single user.

Both reports are available for download in CSV format.

View [Download Public Catalog reports](../feature-summary/reports.md#public-catalog-reports) for more information.
-->

### Comprender cuándo aparecen cambios en el sitio público

Los cambios en los objetos de aprendizaje, los catálogos y la configuración del catálogo público de Adobe Learning Manager pueden tardar algún tiempo en aparecer en el sitio público. En la tabla siguiente se indica el tiempo previsto para que surta efecto cada cambio.

| **Acción** | **Cómo se procesan los cambios** | **Hora de aparición** |
|----|----|----|
| Crear, actualizar o eliminar un objeto de aprendizaje | La sincronización se ejecuta cada 15 minutos, seguida de 1 a 5 minutos de procesamiento. | De 15 a 20 minutos |
| Añadir o quitar un objeto de aprendizaje de un catálogo | La sincronización se ejecuta cada 15 minutos, seguida de 1 a 5 minutos de procesamiento. | De 15 a 20 minutos |
| Agregue o quite catálogos en **Configuración** > **Catálogo público** > **Editar catálogos** | La sincronización se ejecuta cada 30 minutos, seguida de 5 a 30 minutos de procesamiento. Espere hasta un día para que aparezcan los cambios. | Hasta 1 día |
| Habilitar o deshabilitar la detección pública | Los cambios se aplican una vez al día. | Hasta 1 día |

## Usar contenido de catálogo público en AEM sitios

Aprenda a hacer que los objetos de aprendizaje y los módulos del curso estén disponibles para visitantes anónimos en sitios de Adobe Experience Manager (AEM) mediante la función Catálogo público de Adobe Learning Manager.

Adobe Learning Manager amplía la funcionalidad del catálogo público a las experiencias de aprendizaje AEM compatibles. Los visitantes anónimos pueden descubrir objetos de aprendizaje asociados con catálogos públicos. <!-- and access eligible course modules that authors have enabled for public consumption. -->

### Visibilidad del catálogo público

AEM respeta la configuración del catálogo público en Adobe Learning Manager. En apoyo de AEM experiencias de aprendizaje:

- Solo los catálogos configurados como públicos están disponibles para los visitantes anónimos.
- Los visitantes anónimos solo pueden ver los cursos y las rutas de aprendizaje asociadas con catálogos públicos.
- Los objetos de aprendizaje que no están asociados a un catálogo público no se muestran a los visitantes que no han iniciado sesión.

Los administradores pueden administrar la visibilidad del catálogo público navegando a **Configuración** > **Catálogo público** en Adobe Learning Manager.

>[!NOTE]
>
> Solo los objetos de aprendizaje asociados con catálogos públicos están disponibles para los visitantes anónimos en experiencias de aprendizaje AEM compatibles.

### Acceder al contenido de aprendizaje en AEM sitios

Los visitantes anónimos pueden examinar catálogos públicos y ver los detalles de los objetos de aprendizaje asociados sin iniciar sesión en Adobe Learning Manager.

En la página del objeto de aprendizaje de AEM:

- Los visitantes pueden ver los detalles del objeto de aprendizaje y los módulos disponibles sin iniciar sesión.
- Los visitantes deben iniciar sesión para iniciar módulos y acceder al contenido de aprendizaje.

Las organizaciones pueden hacer que la información del objeto de aprendizaje esté disponible públicamente, al tiempo que restringen el acceso al contenido de aprendizaje a los alumnos que han iniciado sesión.

>[!NOTE]
>
> Hacer público un catálogo permite a los visitantes descubrir objetos de aprendizaje asociados, pero no concede acceso al contenido de aprendizaje subyacente.

## Preguntas frecuentes

+++ ¿Por qué los cambios en los objetos de aprendizaje no se reflejan inmediatamente en el sitio público?

Los cambios en los objetos de aprendizaje y sus metadatos asociados pueden tardar algún tiempo en aparecer en la experiencia sin conexión. Las actualizaciones se reflejan en aproximadamente 10 a 15 minutos, en comparación con el ciclo de exportación diario anterior.

Si los cambios recientes no están visibles en el sitio público, los administradores y los autores deben permitir que se complete el proceso de sincronización antes de volver a realizar la comprobación.

>[!NOTE]
>
>El intervalo de sincronización de 10 a 15 minutos se observó durante la demostración de la función. Consulte el Acuerdo de nivel de servicio (SLA) de sincronización de Adobe Learning Manager publicado para conocer el período de tiempo de producción compatible.

+++

+++ ¿Por qué un administrador no puede habilitar el acceso del rastreador?

El acceso del rastreador para permitir su detección pública requiere que la cuenta de Adobe Learning Manager utilice un dominio personalizado. El administrador debe comprobar que se ha configurado un dominio personalizado para la cuenta antes de habilitar el acceso del rastreador.

+++
