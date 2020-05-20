# Estrategia de pruebas
## Descripción de la aplicación
Habitica es un gestor de tareas que nos permite cumplir nuestros objetivos diarios posteando actividades, utilizando un sistema de premios o recompensa y posteando habitos que interfieran en nuestra forma de vivir.

La **arquitectura** de esta aplicación es toma como base el lenguaje Kotlin, el cual se ejecuta sobre la máquina virtual de JAVA, el proyecto está construido con Gradle como administrador de paquetes incluyendo Android-tools. La aplicación sigue la arquitectura de cliente-servidor, donde el servidor utiliza el framework Express.js corriendo en Node.js y el cliente es la aplicación nativa.

## Contexto de ejecución del proceso de pruebas
Para nuestro segundo sprint se cuenta con 3 Ingenieros y 4 horas semanales cada uno, los recursos a nivel general son simuladores Android del sitio web Genymotion de los cuales hemos tomado 3 para hacer una matriz de dispositivos, en el anterior sprint tuvimos un inconveniente con uno de los simuladores por la versión de android, por lo cual hemos decidido utilizar un simulador con versión de android mas reciente.
 
Las maquinas disponibles para las pruebas son:
| Especificaciones |
|----|
| Dell Intel Core i7, RAM 16GB, 64 bit, Windows |
| MACBook Intel Core i9, RAM 16GB, macOS Catalina |
| Asus Intel Core i7, RAM 8GB, 64 bit, Windows |

| Matriz de dispositivos |
|----|
| Google Nexus 6, Android 8.0 API 26, 64 bit, 1440*2560 |
| Huawei P30 Pro, Android 9.0 API 28, 1080*2340 |
| Samsung A10, Android 9.0 API 28, 720*1520 |


## Objetivos del proceso de pruebas

  * Generar scripts para nuevas funcionalidades.
  * Detectar nuevos defectos de la aplicación a través de pruebas BDT.
  * Ejecutar pruebas utilizando una matriz de dispositivos.
  * Insertar mutantes utilizando la herramienta mutAPK.
  * Generación de reportes sobre las pruebas realizadas.

## Funcionalidades a probar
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
  * Editar tareas
  * Eliminar tareas
  * Crear equipo
  * Invitar amigos a un equipo
  * Editar equipo
  * Invitar a una mision
  * Visualizar miembros del equipo
  * Enviar mensajes a miembros del equipo
  * Crear un desafío
  * Unirse a un desafío
  * Editar un desafío
  * Elegir un ganador para un desafío
  * Terminar un desafío

## Tipos y niveles de pruebas


## Resultados




### MutAPK

La implementación de las mutaciones con esta herramienta en teoría es mucho mas sencilla, pero lamentablemente tuvimos de principio problemas para ejecutarla ya que el `.jar version 1.0.0` tiene problemas, se logro ejecutar con el `.jar versión 0.0.1` en el cual logro levantar la herramienta correctamente, pero para habitica Móvil los mutantes no se crearon, los carpetas salieron vacías, finalmente se decidió llevar un ejercicio de mutación con la aplicación My expenses el cual relacionaremos a continuación, finalmente cabe acotar que no levantamos scripts de pruebas para my expenses ya que nuestro grupo ha trabajado con habitica Movil y web por ser solo de 3 integrantes y nos ha parecido mas eficaz invertir el tiempo en mejorar y hacer crecer lo que tenemos tanto en scripts como en desarrollo de la herramienta de pruebas.

![png-mutapk](https://github.com/NATHA1096/titans/blob/master/images/habiticaAndroid/errorMutAPK.png)

### Mutación con My expenses
 
Para el desarrollo del ejercicio se generaron 50 mutantes por medio de la siguiente instrucción:
`java -jar .\target\MutAPK-0.0.1.jar .\my-expenses-3-0-3-1.apk org.totschnig.myexpenses .\mutants\ .\extra\ .\ true 50`, en la siguiente imagen se aprecian los resultados del ejercicio:

![png-myexpenses](https://github.com/NATHA1096/titans/blob/master/images/habiticaAndroid/MyExpenses.jpeg)

Utilizamos los siguientes 5 operadores de mutación:

| Operadores de mutación |
|----|
| 1	=	ActivityNotDefined |
| 2	=	DifferentActivityIntentDefinition |
| 3	=	InvalidActivityName |
| 4	=	InvalidKeyIntentPutExtra |
| 5	=	InvalidLabel |

Los 50 mutantes fueron generados correctamente y se compilaron bien debido ya que generó el apk firmado y sin firmar para cada mutante.

No logramos subir los mutantes al repositorio por el peso del material generado, sin embargo si en las entregas posteriores es requerida, podemos seleccionar la información mas indispensable para compartirla.

## Resultados experiencia de usuario

Durante nuestra experiencia vimos ausencia de simplicidad en la aplicación, aunque con bastante creatividad y diversidad, con mucho colorido pero da la impresión que no fuera un diseño tan profesional. 

Su navegabilidad y facilidad para encontrar contenido no es tan sencilla como para lo que sirve realmente la aplicación. Lo que se quiere decir, es que la aplicación no hace un gran aporte a la persona que la usa como para ser tan compleja en su navegabilidad.

No es tan fácil aprender a usar el software, porque su usabilidad requiere un contexto de uso y un objetivo que el usuario quiere alcanzar, y en nuestro caso no le vemos el 100% de utilidad. En este sentido, si es para llevar solo un esquema de tareas pudiera ser facil de principio, si fuera solo eso, pero cuenta con demasiadas caraterísticas adicionales que es muy probable que más del 70% de los usuarios no utilice.

Nuestra sesión de pruebas fue corta, podria decirse que remota y sin moderador por lo que se pudo obtener 
información cuantitativa de tiempos de uso (tiempo por tarea, porcentaje de terminación de tareas), y alineamiento de reacciones (faciales, corporalez, voz) con tareas, funcionalidades y pantallas específicas.

A continuación esta el material recolectado, el video toma aproximadamente 7 minutos y nos da una gran impresión de la usabilidad de la aplicación.

![gif-UX-habiticamovil](https://github.com/NATHA1096/titans/blob/master/images/habiticaAndroid/uxHabitica.gif)

[Click aquí para descargar todo el video.](https://drive.google.com/file/d/1VtV7u8xz7ngV6PL4bmf7n680SH0UOIvO/view?usp=sharing)

# Repositorio con scripts

https://github.com/NATHA1096/testing-scripts. 

* <a href="https://github.com/NATHA1096/testing-scripts/tree/master/HabiticaMovil/Calabash">BDT</a>

