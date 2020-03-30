Se definio realizar pruebas de tipo VRT usando la herramienta ResembleJS para  analizar y comparar los screenshots tomados en las pruebas E2E para ambos navegadores (Chrome y Firefox) y ver visualmente las comparaciones entre ambos.

## Resultados obtenidos

### 1. Login

**Chrome - Firefox - Resultado VRT**

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Chrome/loginGenericError.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Firefox/loginGenericError.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/tree/master/images/habitica/E2E%20Screenshots/VRT-resultados-login-Chrome-Firefox/loginGenericError.png" width="30%" />

<br>
<br>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Chrome/loginUsernameMissing.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Firefox/loginUsernameMissing.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/tree/master/images/habitica/E2E%20Screenshots/VRT-resultados-login-Chrome-Firefox/loginUsernameMissing.png" width="30%" />

<br>
<br>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Chrome/LoginPasswordMissing.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Firefox/LoginPasswordMissing.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/tree/master/images/habitica/E2E%20Screenshots/VRT-resultados-login-Chrome-Firefox/LoginPasswordMissing.png" width="30%" />

<br>
<br>

<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Chrome/loginSuccess.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Screenshots/login-Firefox/loginSuccess.png" width="30%" />
<img src="https://github.com/NATHA1096/titans/tree/master/images/habitica/E2E%20Screenshots/VRT-resultados-login-Chrome-Firefox/loginSuccess.png" width="30%" />

Para este caso pudimos notar que las dimensiones de la imágenes del navegador de Chrome son diferentes a las de Firefox, por tanto podemos evidenciar que en las imágenes resultado de las comparaciones se ven corridos todos los elementos que componen cada página.

Ahora vamos a hacer comparaciones con ejecuciones pasadas de las pruebas, y asi poder detectar algún defecto:
