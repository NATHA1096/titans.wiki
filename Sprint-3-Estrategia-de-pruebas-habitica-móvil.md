# Estrategia de pruebas
## Descripción de la aplicación
Habitica es un gestor de tareas que nos permite cumplir nuestros objetivos diarios como si fuera un juego de roes, lo ideal es ir incrementando las habilidades de nuestro avatar cuando a medida que se van cumpliendo retos y distintas tareas.

La **arquitectura** de esta aplicación es Kotlin que corre sobre la máquina virtual de JAVA, el proyecto está construido con Gradle como administrador de paquetes incluyendo Android-tools. La aplicación sigue la arquitectura de cliente-servidor, donde el servidor utiliza el framework Express.js corriendo en Node.js y el cliente es la aplicación nativa.

## Contexto de ejecución del proceso de pruebas
Para nuestro segundo sprint se cuenta con 3 Ingenieros y 4 horas semanales cada uno, los recursos a nivel general son simuladores Android de Genymotion con las características que se describen en la matriz de dispositivos. 
Las PC disponibles para las pruebas son:
| Especificaciones |
|----|
| Dell Intel Core i7, RAM 16GB, 64 bit, Windows |
| Asus Intel Core i5, RAM 8GB, 64 bit, Windows |
| Asus Intel Core i7, RAM 8GB, 64 bit, Windows |

## Objetivos del proceso de pruebas
* Ejecutar pruebas pruebas E2E en la aplicación para encontrar errores los cuales serán reportados en la plataforma mantis.
* Detectar defectos de la aplicación a través de la realización de pruebas BDT.

## Funcionalidades a probar
* Login.
* Registro
* Editar avatar
* Visualizar tarea
* Hábitos
* Tareas pendientes
* Tarea diarias
* Recompensas
* Realizar busqueda de tareas
* Crear equipo
* Invitar amigos a un equipo
* Editar equipo
* Invitar a una misión
* Enviar mensajes a miembros del equipo
* Cambiar de lenguaje la aplicación

## Tipos y niveles de pruebas
se definió realizar pruebas a nivel sistema de tipo BDT sobre 15 funcionalidades de la aplicación móvil utilizando la herramienta Calabash. Esto se realiza con el objetivo de detectar defectos en la aplicación.

## Resultados de las pruebas

A continuación se muestran las resultados de las pruebas realizadas. El repositorio con estas pruebas es el siguiente: https://github.com/NATHA1096/testing-scripts .

HabiticaApp

Para este sprint hemos aprendido a utilizar el monkey de android para realizar un par de pruebas, aunque no se evidencian inconsistencias si es necesario ajustar mas las pruebas para que sean mas acertadas acorde a lo que se desea dentro de la aplicación. Para lo anterior hemos encontrado información acerca del -s (seed) el cual es el valor de origen para el generador de números pseudoaleatorios, lo que indica que si se vuelve a ejecutar el Monkey con el mismo valor inicial, generará la misma secuencia de eventos.

[Click aqui para descargar directamente el video.](https://github.com/NATHA1096/titans/blob/master/images/habiticaAndroid/monkeytest-habiticaMovil.mp4)

![gif-randomtest-habiticamovil](https://github.com/NATHA1096/titans/blob/master/images/habiticaAndroid/monkeyTest-habiticaMovil.gif)