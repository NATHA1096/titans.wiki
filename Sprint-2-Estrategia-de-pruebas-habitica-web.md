Para esta primera parte del Sprint se definio realizar pruebas E2E sobre 5 funcionalidades de la aplicación web utilizando Cypress. Esto se realiza con el objetivo de que estos Scripts sirvan de guia y ejemplo para utilizarlos en la aplicación final que se va a realizar a medida que transcurre el tiempo de trabajo. 

A continuación se muestran las resultados de las pruebas realizadas. El repositorio con estas pruebas es el siguiente: https://github.com/NATHA1096/testing-scripts .

## Login

Para probar el login se realizan los siguientes escenarios.

1. Ingresar un usuario y contraseña incorrectos.
2. Intentar ingresar sin usuario.
3. Intentar ingresar sin contraseña.
4. Login con cuenta valida.

![gif-login](https://j.gifs.com/Gv7Po5.gif)

[Click aqui para ver directamente el video.](https://j.gifs.com/Gv7Po5.gif)

A partir de estos escenarios fue posible identificar que primero aparece el mensaje de error en donde se indica que el usuario y la contraseña no son validos. Sin embargo al borrar el usuario y la contraseña e intentar volver a ingresar sigue apareciendo el primer mensaje de error y no se van borrando según el escenario. Estos mensajes solo desaparece si uno da click sobre estos o vuelve a recargar la página actual.

## Registro - Crear avatar - Añadir intereses
Se realizaron pruebas E2E usando la herramienta Cypress para probar los siguientes escenarios:

1. Registrarse con un usuario ya existente.
2. Registrarse con una contraseña menor de 8 digitos.
3. Registrarse con dos contraseñas que no coincidan.
4. Registrarse satisfactoriamente, crear un avatar y añadir intereses.

![gif-register1](https://j.gifs.com/XL0YNl.gif)
<br>
<br>
![gif-register2](https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Videos/register-habitica-web-2.gif)

[Click aqui para ver directamente el video parte 1.](https://j.gifs.com/XL0YNl.gif)
<br>
[Click aqui para ver directamente el video parte 2.](https://j.gifs.com/71wDQG.gif)


## Añadir tareas - Búsqueda de tareas. 

Prueba de visualizacion de tareas, añadir tareas (Habito, tarea pendiente, tarea diaria, recompensa) y busqueda de tareas.
[Click aqui para descargar directamente el video.](https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Videos/habitica-tasks.mp4)

![gif-addTasks](https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Videos/add-tasks.gif)
## Test randomda de tareas.
[Click aqui para descargar directamente el video.](https://github.com/NATHA1096/titans/blob/master/images/habitica/habitica-random.mp4)

![gif-randomTest](https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Videos/randomTesting-habitica.gif)