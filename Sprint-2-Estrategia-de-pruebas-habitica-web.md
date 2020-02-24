# Estrategias de pruebas Habitica Web Sprint 2

Para esta primera parte del Sprint se definio realizar pruebas E2E sobre 5 funcionalidades de la aplicación web utilizando Cypress. Esto se realiza con el objetivo de que estos Scripts sirvan de guia y ejemplo para utilizarlos en la aplicación final que se va a realizar a medida que transcurre el tiempo de trabajo. 

A continuación se muestran las resultados de las pruebas realizadas. El repositorio con estas pruebas es el siguiente: https://github.com/NATHA1096/testing-scripts .

## Login

Para probar el login se realizan los siguientes escenarios.

1. Ingresar un usuario y contraseña incorrectos.

![alt-text](https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/loginGenericError.png)

2. Intentar ingresar sin usuario.

![alt-text](https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/loginUsernameMissing.png)

3. Intentar ingresar sin contraseña.

![alt-text](https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/loginPasswordMissing.png)

4. Login con cuenta valida.

![alt-text](https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/loginSuccess.png)

[Click aqui para ver test.](https://uniandes-my.sharepoint.com/:v:/g/personal/na_alvarezc_uniandes_edu_co/Ef_slZW9hgdLu8_iyRKDpXYBrpwV-1paDKkG9x95lp4b0w?e=aDSc7v)

[](https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Videos/login-habitica-web.spec.js.mp4)


A partir de estos escenarios fue posible identificar que primero aparece el mensaje de error en donde se indica que el usuario y la contraseña no son validos. Sin embargo al borrar el usuario y la contraseña e intentar volver a ingresar sigue apareciendo el primer mensaje de error y no se van borrando según el escenario. Estos mensajes solo desaparece si uno da click sobre estos o vuelve a recargar la página actual.

## Registro
Se realizaron pruebas E2E usando la herramienta Cypress para el flujo de las siguientes funcionalidades:
<ul>
<li>Registrar un usuario</li>
<li>Crear un avatar</li>
<li>Añadir intereses</li>
</ul>

[Click aqui para ver test.](https://uniandes-my.sharepoint.com/:v:/g/personal/na_alvarezc_uniandes_edu_co/EeIybuj6Gc9EuBEo6c7jV2sBRmNYq4FQex83WIIS66ONuA?e=0ghBHy)


## Añadir tareas - Búsqueda de tareas. 

Prueba de visualizacion de tareas, añadir tareas (Habito, tarea pendiente, tarea diaria, recompensa) y busqueda de tareas.
[Click aqui para ver test.](https://uniandes-my.sharepoint.com/:v:/g/personal/jm_prieto_uniandes_edu_co/EQedyp3lN1RLtDg0atvZpLQBeDx8xBhuL2F--gOWVhUhog?e=SxauEy)