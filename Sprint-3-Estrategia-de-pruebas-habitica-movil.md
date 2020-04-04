# Estrategia de pruebas
## Descripción de la aplicación
Habitica es un gestor de tareas que nos permite cumplir nuestros objetivos diarios como si fuera un juego de rol. la idea es subir de nivel al cumplir tareas.

La **arquitectura** de esta aplicación es Kotlin que corre sobre la máquina virtual de JAVA, el proyecto está construido con Gradle como administrador de paquetes incluyendo Android-tools. La aplicación sigue la arquitectura de cliente-servidor, donde el servidor utiliza el framework Express.js corriendo en Node.js y el cliente es la aplicación nativa.

## Contexto de ejecución del proceso de pruebas
Para nuestro segundo sprint se cuenta con 3 Ingenieros y 4 horas semanales cada uno, los recursos a nivel general son equipos Android, con 4 GB y 8G de RAM conectados a red 4G. 
Las maquinas disponibles para las pruebas son:
| Especificaciones |
|----|
| Dell Intel Core i7, RAM 16GB, 64 bit, Windows |
| Asus Intel Core i5, RAM 8GB, 64 bit, Windows |
| Asus Intel Core i7, RAM 8GB, 64 bit, Windows |

* ## Objetivos del proceso de pruebas

  * Detectar defectos de la aplicación a través de la realización de pruebas E2E.
  * Detectar defectos de la aplicación a través de la realización de pruebas BDT.
  * Ejecutar VRT usando la herramienta ResembleJS para comparar los screenshots de las pruebas obtenidas 
anteriormente.
  * Ejecutar pruebas monkey con generación de datos.

* ## Funcionalidades a probar
  * Login
  * Registro
  * Editar avatar
  * Cambio de lenguaje de la aplicación
  * Visualizar tarea
  * Habitos
  * Tareas pendientes
  * Tarea diarias
  * Recompensas
  * Realizar busqueda de tareas
  * Crear equipo
  * Invitar amigos a un equipo
  * eEditar equipo
  * Invitar a una mision
  * Visualizar miembros del equipo
  * Enviar mensajes a miembros del equipo

* ## Tipos y niveles de pruebas
se definio realizar pruebas a nivel sistema de tipo E2E y BDT sobre 15 funcionalidades de la aplicación web utilizando las herramientas Cypress y Cucumber respectivamente. Esto se realiza con el objetivo de detectar defectos en la aplicación. 

A continuación se muestran las resultados de las pruebas realizadas. El repositorio con estas pruebas es el siguiente: https://github.com/NATHA1096/testing-scripts . Con respecto a la generación de datos, se adopto el evento que escribe texto en el monkey para consumir un API de mockaroo y que ingrese el texto generado, en estas pruebas no hubo hallazgos tal cual ha sucedido en los anteriores sprints.

* <a href="https://github.com/NATHA1096/titans/wiki/Habitica-Web-E2E">E2E</a>
* <a href="https://github.com/NATHA1096/titans/wiki/Habitica-Web-BDT">BDT</a>
* <a href="https://github.com/NATHA1096/titans/wiki/Habitica-Web-VRT">VRT</a>

https://titans.mantishub.io/login_page.php

[Click aqui para descargar directamente el video.](https://github.com/NATHA1096/titans/blob/master/images/habiticaAndroid/LoginHabitica.mp4)

![gif-Login-habiticamovil](https://github.com/NATHA1096/titans/blob/master/images/habiticaAndroid/LoginHabitica.gif)