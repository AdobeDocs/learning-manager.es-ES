---
description: Busque ejemplos de mensajes que los alumnos pueden solicitar en Claude o ChatGPT Enterprise para buscar cursos, comprobar inscripciones y crear rutas de aprendizaje
jcr-language: en_us
title: Mensajes de ejemplo para alumnos de Adobe Learning Manager
exl-id: e5d64ac4-03e9-49bc-95d0-bb074d55987f
source-git-commit: 4dd14225ae90a344f9090e7a415077c3b449240b
workflow-type: tm+mt
source-wordcount: '260'
ht-degree: 1%
---

# Mensajes de ejemplo para alumnos de Adobe Learning Manager

## Información general

Utilice estos mensajes en Claude o ChatGPT Enterprise para buscar cursos, comprobar inscripciones y crear rutas de aprendizaje.

Conecta tu cliente de IA primero. Ver [conecta tu cliente de inteligencia artificial a Adobe Learning Manager](/help/migrated/learners/feature-summary/connect-ai-client-to-alm-learner.md). Cada mensaje se asigna a una herramienta en la [referencia de herramientas del alumno](/help/migrated/learners/feature-summary/learner-tools-reference.md).

>[!TIP]
>
>Define el nombre que necesitas, como un tema, un estado del curso o una fecha límite. Las solicitudes específicas ayudan al cliente de inteligencia artificial a seleccionar la herramienta adecuada. Para preguntas sobre el contenido de aprendizaje, también puede solicitar un formato de respuesta o nivel de detalle, como un resumen breve o una explicación paso a paso. El cliente de IA determina la presentación final, por lo que el resultado puede diferir del Asistente de aprendizaje de Adobe Learning Manager.

## Inscripciones

| **Mensaje** | **Herramienta** |
|------------------------------------------|------------------------------|
| ¿En qué cursos estoy inscrito? | list_my_learning_enrollments |
| ¿Cuáles de mis cursos están a punto de caducar? | list_my_learning_enrollments |

## Buscar

| **Mensaje** | **Herramienta** |
|-----------------------------------------|-----------------------|
| ¿Qué cursos de liderazgo hay disponibles? | search_learning_items |
| Mostrar la formación en seguridad disponible para mí. | search_learning_items |

## Conocimiento

| **Mensaje** | **Herramienta** |
|----|----|
| ¿Qué significa la gestión de riesgos de la cadena de suministro en FedRAMP? | answer_learning_content_question |
| Explique los requisitos en mi curso de cumplimiento. | answer_learning_content_question |
| Explique los requisitos de mi curso de cumplimiento en tres puntos de enumeración concisos e incluya las referencias de origen. | answer_learning_content_question |
| Explique los requisitos en mi curso de cumplimiento paso a paso e incluya las referencias de origen. | answer_learning_content_question |

## Rutas de aprendizaje

| **Mensaje** | **Herramienta** |
|----|----|
| Ayúdame a encontrar un conjunto de cursos para mejorar las habilidades en la administración de proyectos. | personalized_learning_path |
| Guarda esta ruta de aprendizaje. | personalized_learning_path |
