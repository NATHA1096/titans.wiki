Se definio realizar pruebas de tipo VRT usando la herramienta ResembleJS para  analizar y comparar los screenshots tomados en las pruebas E2E para ambos navegadores (Chrome y Firefox) y ver visualmente las comparaciones entre ambos. También usamosos VRT para comparar los screens de cada ejecución de los scripts E2E y BDT

## VRT - Chrome vs Firefox - Resultados obtenidos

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


## VRT - V1 vs V2 - Defectos encontrados

Ahora vamos a hacer comparaciones con ejecuciones 1 y 2 de las pruebas, y asi poder detectar algunos defectos:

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

<br>
<br>

## VRT - V2 vs V3 - Nuevos defectos encontrados

Ahora vamos a hacer comparaciones con ejecuciones 2 y 3 de las pruebas, y asi poder detectar nuevos defectos:

### 1. Login

* Se evidencia cambio en el color del boton Login en la pantalla para iniciar sesión

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-2/loginUsernameMissing.png">Ejecución 2</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-3/loginUsernameMissing.png">Ejecución 3</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-login(v2-v3)/loginUsernameMissing.png">VRT</a>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-2/loginUsernameMissing.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-3/loginUsernameMissing.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-login(v2-v3)/loginUsernameMissing.png" width="30%" />

<br>
<br>

* En la ejecución 3 aparece un cono de helado junto al avatar al iniciar sesión, y tambien se evidencian cambios en el avatar.

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-2/loginSuccess.png">Ejecución 2</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-3/loginSuccess.png">Ejecución 3</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-login(v2-v3)/loginSuccess.png">VRT</a>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-2/loginSuccess.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-3/loginSuccess.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-login(v2-v3)/loginSuccess.png" width="30%" />

<br>
<br>

### 2. Registro - Crear avatar - Añadir intereses

* Se ve nuevamente evidencia de que parece haber un cambio en el avatar en la ejecución 3, pero no se han hecho cambios sobre este

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/register_avatar_interest_2/checks.png">Ejecución 2</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/register_avatar_interest_3/checks.png">Ejecución 3</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-register_avatar_interest(v2-v3)/checks.png">VRT</a>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/register_avatar_interest_2/checks.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/register_avatar_interest_3/checks.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-register_avatar_interest(v2-v3)/checks.png" width="30%" />

<br>
<br>

## VRT - V3 vs V4 - Nuevos defectos encontrados

Ahora vamos a hacer comparaciones con ejecuciones 3 y 4 de las pruebas, y asi poder detectar nuevos defectos:

### 1. Login

* Para la 4 ejecución corrigieron el defecto del cono de helado que estaba apareciendo al lado del avatar.

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-3/loginSuccess.png">Ejecución 3</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-4/loginSuccess.png">Ejecución 4</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-login(v3-v4)/loginSuccess.png">VRT</a>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-3/loginSuccess.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-4/loginSuccess.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/VRT-login(v3-v4)/loginSuccess.png" width="30%" />

<br>
<br>

## VRT - BDT - Defectos encontrados

Ahora vamos a hacer comparaciones con ejecuciones de las pruebas BDT-Cucumber, y asi poder detectar algunos defectos:

### 1. Crear un equipo y editarlo

* Después de crear un equipo, en el modal para editarlo ya no aparecen dos textos como obligatorios (*) (Privacy Settings y Description)

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/BDT-Cucumber%20Screenshots/crear-editar-equipo/editDescription.png">Ejecución 1</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/BDT-Cucumber%20Screenshots/crear-editar-equipo_2/editDescription.png">Ejecución 2</a>

<a href="https://github.com/NATHA1096/titans/blob/master/images/habitica/BDT-Cucumber%20Screenshots/VRT/editDescription.png">VRT</a>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/BDT-Cucumber%20Screenshots/crear-editar-equipo/editDescription.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/BDT-Cucumber%20Screenshots/crear-editar-equipo_2/editDescription.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/BDT-Cucumber%20Screenshots/VRT/editDescription.png" width="30%" />

<br>
<br>