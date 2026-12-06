---
title: Administrar metadatos de búsqueda para objetos de aprendizaje
description: Edita los meta títulos y las meta descripciones para controlar cómo aparecen los cursos, las rutas de aprendizaje y las certificaciones en los motores de búsqueda y los asistentes de IA en Adobe Learning Manager.
source-git-commit: d0e6ca1bc7e74c18b555ee253caae2ee4b7c8943
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 0%
---
<!--
# Create a course for non-logged-in Learners

Adobe Learning Manager allows Authors to make selected self-paced modules available to visitors without requiring them to sign in. This helps prospective learners preview course content before creating an account and allows organizations to make learning content accessible to a wider audience.

As an Author, you can control which supported course modules are publicly consumable, restrict public access when needed, and manage metadata for courses, learning paths and certifications to improve discoverability through search engines and AI assistants.
-->

# Administrar metadatos de búsqueda para objetos de aprendizaje

Adobe Learning Manager permite a los autores administrar metadatos de cursos, rutas de aprendizaje y certificaciones para mejorar su capacidad de detección mediante motores de búsqueda y asistentes de inteligencia artificial. Esto ayuda a los futuros alumnos a descubrir oportunidades de aprendizaje relevantes.

Como autor, puede administrar los meta títulos y las meta descripciones de los objetos de aprendizaje para controlar cómo aparece su información en los resultados de búsqueda.

>[!NOTE]
> 
> Los objetos de aprendizaje solo se pueden detectar públicamente cuando un administrador activa el catálogo público y hace públicos los catálogos asociados. La edición de metadatos personalizada requiere la configuración del administrador. La búsqueda y la detección de inteligencia artificial solo están disponibles para las cuentas con un dominio personalizado.

## Edición de metadatos de búsqueda e IA para objetos de aprendizaje

Cuando el administrador habilita la generación automática de metadatos, Adobe Learning Manager genera automáticamente metadatos para cursos, rutas de aprendizaje y certificaciones, incluidos el título meta, la descripción meta y los datos estructurados. Los motores de búsqueda y los asistentes de IA utilizan esta información para descubrir y mostrar detalles de objetos de aprendizaje. No reciben el contenido del módulo.

La página **Buscar y metadatos de inteligencia artificial** solo está disponible para cursos publicados, rutas de aprendizaje y certificaciones cuando un administrador habilita **Autores para cada objeto de aprendizaje** en la configuración del **Catálogo público**. Si esta opción no está activada, Adobe Learning Manager utiliza los metadatos generados automáticamente.

Los autores pueden proporcionar un meta título y una meta descripción para los cursos, las rutas de aprendizaje y las certificaciones. Estos son los valores predeterminados:

- **Meta title**: Utiliza el título del objeto de aprendizaje.

- **Meta description**: Utiliza la descripción breve del objeto de aprendizaje.

Para personalizar los metadatos de un curso publicado:

1. Vaya a la página **Catálogo de cursos**.

2. Abra el curso para el que desea editar los metadatos.

   ![Página de metadatos de búsqueda de cursos](./assets/course-search-metadata-page.png)

3. Seleccione **Buscar metadatos**.

   Se abre la página **Buscar metadatos** del curso con los siguientes detalles:

   1. **Meta title**: Muestra el título del objeto de aprendizaje.

   2. **Meta description**: Muestra la descripción breve del objeto de aprendizaje.

4. Seleccione **Editar**.

   ![Editar metadatos de búsqueda de cursos](./assets/edit-course-search-metadata.png)

5. Escriba **Meta Title** y **Meta description** para el curso.

6. Seleccione **Guardar**.

   Los motores de búsqueda y los asistentes de inteligencia artificial utilizan valores personalizados en lugar de valores generados automáticamente para los campos que edite. Si sólo personaliza el título meta o la metadescripción, el otro campo conservará su valor generado automáticamente.

### Preguntas frecuentes

<!--
+++ Why cannot an Author see the public consumption option?

The public consumption controls are available to Authors only after the Administrator enables public content playback in the Public Catalog settings. The Administrator must verify that public content playback is enabled in **Admin Settings** > **Public Catalog**.

+++
-->

+++ ¿Por qué un autor no puede añadir ni editar metadatos de búsqueda?

Las opciones para editar el título meta y la meta descripción solo estarán disponibles después de que se publique el objeto de aprendizaje. El autor debe publicar el objeto de aprendizaje antes de añadir o editar sus metadatos de búsqueda.

+++
