---
description: Consulte lo que los alumnos pueden hacer con el servidor de Adobe Learning Manager Model Context Protocol y las herramientas que admiten cada función.
jcr-language: en_us
title: Herramientas del alumno para el servidor de Protocolo de contexto de modelo
exl-id: 4509b984-d0ba-4b7e-a0bb-803aa235fd1e
source-git-commit: 4dd14225ae90a344f9090e7a415077c3b449240b
workflow-type: tm+mt
source-wordcount: '469'
ht-degree: 0%
---

# Herramientas del alumno para el servidor de Protocolo de contexto de modelo

## Información general

Cada capacidad se ejecuta como alumno que ha iniciado sesión después de que el alumno se conecte. Una solicitud devuelve solo lo que el alumno puede acceder en Adobe Learning Manager. Consulta [Conectar tu cliente de IA](/help/migrated/learners/feature-summary/connect-ai-client-to-alm-learner.md) para obtener más información.

## Capacidades del alumno

| **Capacidad** | **Qué pueden hacer los alumnos** | **Ejemplo de solicitud** |
|----|----|----|
| Buscar contenido de aprendizaje | Buscar cursos, certificaciones y rutas de aprendizaje | ¿Qué cursos de liderazgo hay disponibles? |
| Ver inscripciones | Comprobar las inscripciones y el aprendizaje debido | ¿Cuáles de mis cursos están a punto de caducar? |
| Haz preguntas de aprendizaje | Obtén respuestas del contenido de aprendizaje | ¿Qué significa la gestión de riesgos de la cadena de suministro en FedRAMP? |
| Generación de rutas de aprendizaje | Crear rutas de aprendizaje personalizadas | Ayúdame a encontrar cursos para mejorar las habilidades en la administración de proyectos. |
| Guardado de rutas de aprendizaje | Guardar rutas de aprendizaje generadas | Guarda esta ruta de aprendizaje. |

## Herramientas de MCP compatibles

El servidor Adobe Learning Manager MCP expone las siguientes herramientas de aprendizaje.

<table>
<colgroup>
<col style="width: 15%" />
<col style="width: 84%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><p><strong>Nombre de herramienta</strong></p></th>
<th style="text-align: center;"><p><strong>Descripción</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>search_learning_items</p></td>
<td><p>Busque en el catálogo cursos, rutas de aprendizaje, certificaciones, ayudas de trabajo, insignias, aptitudes, catálogos y etiquetas. Filtra por estado del alumno, aptitud, etiqueta, catálogo, formato de entrega, precio e idioma. Para preguntas de materia, use answer_learning_content_question. Ejemplo: "Cursos de Python para principiantes".</p></td>
</tr>
<tr>
<td><p>list_my_learning_enrollments</p></td>
<td><p>Enumere los cursos inscritos, en curso y completados del alumno, las rutas de aprendizaje, las certificaciones y las ayudas de trabajo, con el estado, el progreso y la fecha límite. Filtrar por tipo de objeto de aprendizaje o estado de finalización. Los resultados muestran las inscripciones más recientes en primer lugar. Ejemplo: "¿Qué hay que hacer pronto?"</p></td>
</tr>
<tr>
<td><p>get_learning_object</p></td>
<td><p>Obtén todos los detalles de un curso, una ruta de aprendizaje, una certificación o una ayuda de trabajo por ID, opcionalmente con instancias, habilidades y objetos de subaprendizaje. Obtenga el ID de search_learning_items o list_my_learning_enrollments.</p></td>
</tr>
<tr>
<td><p>get_my_learning_profile</p></td>
<td><p>Obtenga el perfil del alumno, incluidos los detalles de la cuenta y del responsable. Para las inscripciones y el progreso, utilice list_my_learning_enrollments.</p></td>
</tr>
<tr>
<td><p>answer_learning_content_question</p></td>
<td><p>Responda preguntas sobre el contenido de aprendizaje, basado en el material de aprendizaje y citado en los objetos de aprendizaje de origen. Resume un objeto de aprendizaje o compara dos en paralelo para la cobertura, la profundidad, los requisitos previos y la audiencia. Para buscar o enumerar contenido, utilice search_learning_items o list_my_learning_enrollments. Ejemplo: "Explique TCP frente a UDP como se describe en mi curso de redes".</p>
<p>El cliente de inteligencia artificial compone la respuesta mostrada de la respuesta de la herramienta. Su modelo de lenguaje, sus preferencias, las instrucciones del proyecto y el texto de la pregunta pueden cambiar el texto, el formato y el nivel de detalle de la respuesta. Por lo tanto, una respuesta en Claude o ChatGPT puede diferir en la presentación de una respuesta a la misma pregunta en Adobe Learning Manager Learning Assistant. Se trata de un comportamiento esperado; Adobe Learning Manager no controla la presentación final del cliente de inteligencia artificial.</p></td>
</tr>
<tr>
<td><p>personalized_learning_path</p></td>
<td><p>Recomienda cursos que coincidan con los objetivos, temas y necesidades de un alumno. Guarde una ruta aprobada en la cuenta del alumno. Enumere las rutas guardadas u obtenga los detalles y los cursos de una ruta por ID.</p></td>
</tr>
</tbody>
</table>

>[!IMPORTANT]
>
>Los nombres de las herramientas se muestran como referencia y pueden variar dependiendo de la implementación del cliente.
