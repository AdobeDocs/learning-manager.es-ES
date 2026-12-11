---
jcr-language: en_us
title: Descargar, compartir y suscribirse a un informe mediante Report Builder
description: Genere, comparta con otros administradores y programe la entrega de informes en Adobe Learning Manager Report Builder.
contentowner: mmanuel
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: 95c2bacbc78fa155a28c6ef69aa7e82db86a6f18
workflow-type: tm+mt
source-wordcount: '733'
ht-degree: 2%
---

# Descargar, compartir y suscribirse a un informe

## Información general

Descargue informes, compártalos con otros administradores y programe la entrega de informes a los usuarios de su cuenta de Adobe Learning Manager, independientemente de las funciones que tengan asignadas.

Después de guardar un informe en Report Builder, puede descargarlo a petición, compartirlo con otros administradores de su cuenta o programar la entrega periódica por correo electrónico a usuarios y grupos de usuarios de su cuenta de Adobe Learning Manager. Los destinatarios de la suscripción pueden recibir y descargar informes independientemente de las funciones que tengan asignadas.

## Descargar un informe

1. En la pestaña **Informes**, busca el informe que deseas descargar.
2. Seleccione **Descargar**.
3. Seleccione **Aceptar**.

   ![](assets/report-builder-0048.png)

   La generación de informes se ejecuta de forma asincrónica. Recibirá una notificación en la aplicación cuando el archivo esté listo.

4. Abra la notificación y descargue el archivo.

>[!NOTE]
>
>Si el informe no tiene datos coincidentes, por ejemplo, porque los filtros no devuelven resultados, se sigue generando un archivo vacío. No recibirá ningún error; el archivo descargado tendrá encabezados pero no filas.

## Compartir un informe y suscribirse a él en Report Builder

Comparta informes guardados con otros administradores y configure la entrega programada de correo electrónico a usuarios y grupos de usuarios en Adobe Learning Manager.

El cuadro de diálogo **Compartir y suscribirse** tiene dos funciones independientes:

* Compartir: Conceder acceso a otros administradores a un informe guardado en Report Builder.
* Suscribirse: Programe la entrega de informes a los usuarios de su cuenta de Adobe Learning Manager, independientemente de las funciones que tengan asignadas.

Puede configurar el uso compartido y las suscripciones de forma independiente.

## Permisos de suscripción y uso compartido de informes

| Capacidad | Compartir | Suscribirse |
|---|---|---|
| Propósito | Proporcionar acceso a un informe guardado | Programar entrega de informes |
| Destinatarios elegibles | Administradores | Cualquier usuario de la cuenta de ALM |
| Grupos de usuarios | Sujeto a restricción de uso compartido solo por administrador | Todos los abonados reciben el correo electrónico de suscripción |
| Acceso a informes | Mediante Report Builder | A través del correo electrónico de suscripción |
| Descargar | Mediante Report Builder | Desde el correo electrónico de suscripción |
| Entrega periódica | No | Diaria, semanal o mensual |


## Compartir un informe con otros administradores

Los administradores compartidos pueden ver, duplicar y editar el informe.

1. Abra el informe que desee compartir.
2. Seleccione **Acción** > **Compartir y suscribirse**.

   ![](assets/report-builder-0049.png)

3. En **Administradores con acceso compartido**, seleccione **Editar**. A continuación, seleccione el campo **Seleccionar usuarios / grupos de usuarios**.
4. Busque y seleccione los administradores o grupos de usuarios con los que desee compartir.
5. Seleccione **Guardar**.

>[!NOTE]
>
>Compartir y suscribirse a informes son funciones independientes. El uso compartido de un informe está restringido a los administradores. Los usuarios que reciben un informe a través de una suscripción pueden acceder al informe y descargarlo desde el correo electrónico de suscripción, pero la suscripción no les concede acceso compartido al informe en Report Builder. Esto evita que los usuarios confundan el acceso a informes basados en correo electrónico con los permisos de uso compartido del Report Builder.


Los administradores seleccionados ahora pueden acceder al informe en su vista de Report Builder.

Cree un informe una vez y compártalo con todos los administradores que necesiten los mismos datos para sus tareas habituales. Esto evita los informes duplicados en los que los distintos administradores crean de forma independiente variaciones del mismo informe, lo que dificulta el mantenimiento de la coherencia y el seguimiento de la versión autorizada. Al compartir un informe, los destinatarios pueden verlo, duplicarlo y editarlo, de modo que un informe bien configurado pueda servir como base para cualquier variación específica del equipo.

>[!NOTE]
>
>Los administradores con acceso compartido pueden ver, duplicar y editar el informe. Para quitar el acceso, vuelva a **Compartir y suscribirse** y anule la selección del usuario o grupo de usuarios.

## Suscribir usuarios a un informe

Configure la entrega periódica por correo electrónico de un informe a usuarios o grupos de usuarios en su cuenta de Adobe Learning Manager. Los destinatarios de la suscripción pueden recibir y descargar informes independientemente de las funciones que tengan asignadas.

1. Abra el informe al que desee suscribir administradores.
2. Seleccione **Acciones** **Compartir y suscribirse**.
3. En **Administradores con suscripción**, seleccione Editar.
4. Seleccione el menú desplegable **Frecuencia de correo electrónico**.
5. Elija una frecuencia:

   * **Enviar a diario**

   * **Enviar semanalmente**

   * **Enviar mensualmente**

6. En el campo **Seleccionar usuarios / grupos de usuarios**, busque y seleccione los administradores o grupos de usuarios a los que suscribirse.
7. Seleccione **Guardar**.

Los destinatarios reciben el correo electrónico de suscripción al informe según la frecuencia seleccionada.

>[!TIP]
>
>Aplique al menos una ordenación al informe antes de configurar una suscripción. Esto garantiza que el pedido de fila sea coherente en todas las entregas programadas.

>[!NOTE]
>
>Las suscripciones a informes no están restringidas a los administradores.


* Cualquier usuario que pertenezca a la cuenta de Adobe Learning Manager puede recibir un correo electrónico de suscripción, independientemente de la función que tenga asignada.
* Cuando selecciona un grupo de usuarios, todos los miembros de ese grupo reciben el correo electrónico de suscripción.
* Los destinatarios de la suscripción pueden acceder al informe y descargarlo del correo electrónico.
* Al recibir un correo electrónico de suscripción, no se concede al administrador de destinatarios acceso a Report Builder.
