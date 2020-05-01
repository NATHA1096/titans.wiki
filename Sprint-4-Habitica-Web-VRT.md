Para este sprint se realizaron más pruebas de tipo VRT usando la herramienta ResembleJS para  analizar y comparar los nuevos screenshots que se tomaron en este Sprint y poder detectar más defectos.

Los defectos que se reportaron el Sprint pasado están en el siguiente [LINK](https://github.com/NATHA1096/titans/wiki/Habitica-Web-VRT), los cuales tenemos registrados en la siguiente [herramienta de Backlog](https://grupo5.backlog.com/projects/HABITICAERRORES)

A continuación dejamos registro de los nuevos defectos encontrados:

## VRT - V4 vs V5 - Nuevos defectos encontrados

Ahora vamos a hacer comparaciones con ejecuciones 4 y 5 de las pruebas, y asi poder detectar algunos defectos:

### 1. Login

* Se evidencia cambios en el diseño de la página de inicio de sesión, y una opcion diferente en la última ejecución que dice "Log in with Apple"

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-4/LoginPasswordMissing.png">Ejecución 4</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-5/LoginPasswordMissing.png">Ejecución 5</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-login(v4-v5)/LoginPasswordMissing.png">VRT</a>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-4/LoginPasswordMissing.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-5/LoginPasswordMissing.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-login(v4-v5)/LoginPasswordMissing.png" width="30%" />

<br>
<br>

### 2. Registro - Crear avatar - Añadir intereses

* Se evidencia cambios en el diseño de la página de Registro, y una opcion diferente en la última ejecución que dice "Sign up with Apple"

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/register_avatar_interest_4/errorPassword.png">Ejecución 4</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/register_avatar_interest_5/errorPassword.png">Ejecución 5</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-register_avatar_interest(v4-v5)/errorPassword.png">VRT</a>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/register_avatar_interest_4/errorPassword.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/register_avatar_interest_5/errorPassword.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-register_avatar_interest(v4-v5)/errorPassword.png" width="30%" />

<br>
<br>

### 3. Añadir tareas (Hábito, Tarea diaria, Tarea por hacer, Recompensa) - Búsqueda de tareas - Eliminar tareas

* Cuando se tienen varias tareas de tipo "Habito" agregadas, en las pasadas ejecuciones no aparecía la descripción de "These are your Habits..." y en la 5 ejecución si está apareciendo. Otro diferencia es que al final de la página en la sección de "Company" ya no aparece la opción "Merchandise"

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_4/agregarDiaria.png">Ejecución 4</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_5/agregarDiaria.png">Ejecución 5</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-adicion_busqueda_tareas(v4-v5)/agregarDiaria.png">VRT</a>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_4/agregarDiaria.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_5/agregarDiaria.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-adicion_busqueda_tareas(v4-v5)/agregarDiaria.png" width="30%" />

<br>
<br>