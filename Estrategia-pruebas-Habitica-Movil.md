# Estrategia de pruebas
## Descripción de la aplicación
Habitica es un gestor de tareas que nos permite cumplir nuestros objetivos diarios como si fuera un juego de rol. la idea es subir de nivel al cumplir tareas, tendremos nuestro propio avatar personalizado. Al cumplir con las tareas pendientes de nuestra vida real conseguiremos mejoras en la armadura, mascotas, habilidades e incluso misiones. La aplicación se divide cuatro secciones. Hábitos para aquellas tareas del día a día como hacer deporte. Diarias es la zona al estilo diario de nuestras acciones. To-do, son las tareas pendientes. Y recompensa es el lugar donde nos darán incentivos por haber cumplir las tareas. 
La **arquitectura **de esta aplicación es Kotlin que corre sobre la máquina virtual de JAVA, el proyecto está construido con Gradle como administrador de paquetes incluyendo Android-tools.

## Contexto de ejecución del proceso de pruebas
Para nuestro primer sprint llamado fase de exploración de pruebas se cuenta con 3 Ingenieros y 12 horas semanales cada uno, los recursos a nivel general son equipos Android, con 4 GB y 8G de RAM conectados a red 4G. Por otro lado se cuenta con El recurso para las pruebas es una maquina Asus, con 8 GB de RAM, procesador core i5.


## Objetivos del proceso de pruebas
Entender el funcionamiento y servicios de la aplicación.
Identificar los puntos sensibles en sus funcionalidades.
Conocer la aplicación.
## Funcionalidades a probar
Las funcionalidades que se identificaron fueron:

Registro
Autenticación
Administración tareas y hábitos.
Seguimiento del proceso.
Alertas.
## Tipos y niveles de pruebas.
Las pruebas iniciales que se realizaron fueron exploratorias, de nivel aceptación en condiciones reales y celulares personales, se uso android Huawei P9 PLUS, memoria de 32GB y 4GB de ram. Se realizara pruebas de caja blanca: unidad e integración para validar los componentes de la aplicación. Pruebas E2E con Espresso, teniendo en cuenta que está aplicación está desarrollada en Android

## Contexto de ejecución del proceso de pruebas
Contamos con 1,5 horas máquina y persona para ejecutar las pruebas, lo cual creemos es más que suficiente. Para esta aplicación, no contaremos con presupuesto monetario. Las pruebas se correrán en un Windows 10 con 4gb de RAM y un procesador intel core i5 @ 2.30GHz, y se harán sobre la aplicación que está en producción. Utilizaremos el framework de Cypress para escribir las pruebas.

## Objetivos del proceso de pruebas
Nuestro principal objetivo en esta prueba es encontrar defectos funcionales que puedan ocurrir al seguir flujos poco comunes. No nos interesa la cobertura ni que sea rápido.
