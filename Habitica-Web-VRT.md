Se definio realizar pruebas de tipo VRT usando la herramienta ResembleJS para  analizar y comparar los screenshots tomados en las pruebas E2E para ambos navegadores (Chrome y Firefox) y ver visualmente las comparaciones entre ambos.

## Resultados obtenidos

### 1. Login

**Chrome - Firefox - Resultado VRT**

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Chrome/loginGenericError.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Firefox/loginGenericError.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-resultados-login-Chrome-Firefox/loginGenericError.png" width="30%" />

<br>
<br>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Chrome/loginUsernameMissing.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Firefox/loginUsernameMissing.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-resultados-login-Chrome-Firefox/loginUsernameMissing.png" width="30%" />

<br>
<br>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Chrome/LoginPasswordMissing.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Firefox/LoginPasswordMissing.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-resultados-login-Chrome-Firefox/LoginPasswordMissing.png" width="30%" />

<br>
<br>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Chrome/loginSuccess.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Firefox/loginSuccess.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-resultados-login-Chrome-Firefox/loginSuccess.png" width="30%" />

Para este caso pudimos notar que las dimensiones de la imágenes del navegador de Chrome son diferentes a las de Firefox, por tanto podemos evidenciar que en las imágenes resultado de las comparaciones se ven corridos todos los elementos que componen cada página.


## VRT - Ejecuciones pasadas - Defectos encontrados

Ahora vamos a hacer comparaciones con ejecuciones pasadas de las pruebas, y asi poder detectar algún defecto:

### 1. Login

* Se evidencia cambios en las posiciones de los textos, debido a que todos aparecen resaltados pero no por la escritura si no parece ser su posicion

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Chrome/loginSuccess.png">Ejecución 1</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-2/loginSuccess.png">Ejecución 2</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-login(v1-v2)/loginSuccess.png">VRT</a>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Chrome/loginSuccess.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-2/loginSuccess.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-login(v1-v2)/loginSuccess.png" width="30%" />

<br>
<br>

### 2. Registro - Crear avatar - Añadir intereses

* El texto "Get started!" de la página principan cambio de color a un blanco más opaco

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/register_avatar_interest_Chrome/errorPassword.png">Ejecución 1</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/register_avatar_interest_2/errorPassword.png">Ejecución 2</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-register_avatar_interest(v1-v2)/errorPassword.png">VRT</a>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/register_avatar_interest_Chrome/errorPassword.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/register_avatar_interest_2/errorPassword.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-register_avatar_interest(v1-v2)/errorPassword.png" width="30%" />

<br>
<br>

### 3. Añadir tareas (Hábito, Tarea diaria, Tarea por hacer, Recompensa) - Búsqueda de tareas - Eliminar tareas

* Al intentar buscar una tarea la caja de búsqueda es de un color diferente, en la primera ejecución es morada y en la segunda ejecución es gris.

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_Chrome/buscarLeer%2030%20min.png">Ejecución 1</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_2/buscarLeer%2030%20min.png">Ejecución 2</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-adicion_busqueda_tareas(v1-v2)/buscarLeer%2030%20min.png">VRT</a>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_Chrome/buscarLeer%2030%20min.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_2/buscarLeer%2030%20min.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-adicion_busqueda_tareas(v1-v2)/buscarLeer%2030%20min.png" width="30%" />

<br>
<br>

* Al intentar editar una tarea, cuando se edita el nombre la caja donde esta el texto del nuevo nombre es de un color diferente y el color de la letra de este nuevo texto también es diferente.

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_Chrome/editarLeer%2060%20min.png">Ejecución 1</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_2/editarLeer%2060%20min.png">Ejecución 2</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-adicion_busqueda_tareas(v1-v2)/editarLeer%2060%20min.png">VRT</a>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_Chrome/editarLeer%2060%20min.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_2/editarLeer%2060%20min.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-adicion_busqueda_tareas(v1-v2)/editarLeer%2060%20min.png" width="30%" />

<br>
<br>

* Cuando se quiere editar una tarea Diaria, aparece una marca roja debajo del nombre.

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_Chrome/modalDesayunar%207AM.png">Ejecución 1</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_2/modalDesayunar%207AM.png">Ejecución 2</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-adicion_busqueda_tareas(v1-v2)/modalDesayunar%207AM.png">VRT</a>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_Chrome/modalDesayunar%207AM.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/adicion_busqueda_tareas_2/modalDesayunar%207AM.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-adicion_busqueda_tareas(v1-v2)/modalDesayunar%207AM.png" width="30%" />