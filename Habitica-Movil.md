Es una aplicación OpenSource que tiene versión web y móvil. Permite a los usuarios llevar control de sus hábitos a través de diferentes retos y que su avatar afronta. Al registrar las tareas las convierte en un desafío donde las personas van ganando poderes por cumplir con sus tareas.

https://github.com/HabitRPG/habitica

## Versión:
La ultima versión de la aplicación es 2.0.3 del 16 de Agosto de 2019, requiere android 5.0 o versiones posteriores

## Seguridad:
En cuanto a la seguridad la aplicación cuenta con autenticación por medio de usuario y contraseña, se integra con las API de Facebook y Google, cuenta con un API propio que permite interacturar con aplicaciones de terceros a través del No. de usuario y un Token

## Notificaciones
Permite personalizar la recepción de notificaciones con respecto a los mensajes privados, los desafios, las gemas, las invitaciones a las party, entre otras, así mismo, permite establecer un recordatorio diario para la realización de las tareas.

## Instalación:
Para la instalación se requiere tener el ANDROID SDK Android SDK Build-Tools 27.0.3 Ademas usar gradle para el manejo de dependencias. El proyecto ya cuenta con un wrapper instalado version 5.6.


## Caracteristicas

Para la instalación de esta aplicación web utilizamos docker y seguimos los pasos de instalación que se encuentran en el repositorio. Además pudimos observar que esta desarrollada con node JS y express en la parte del servidor. Y el cliente esta desarrollado en Vue.js. En ambos lados se realizan prueba unitarias sobre los diferentes módulos de la aplicación.

## Funcionalidades Core
* Login.
* Registro.
* Crear avatar
* Añadir intereses
* Visualizar tareas
* Añadir tarea. Se tienen cuatro tipos: Habito, tarea pendiente, tarea diaria y recompensa.
* Realizar búsqueda de tareas.
* Visualizar perfil.
* Crear equipo.
* Invitar amigos a un equipo.
* Editar equipo.
* Visualizar miembros del equipo.
* Invitar a una misión.
* Enviar mensajes a miembros del equipo.
* Crear un grupo. (Opción paga) Se pueden crear grupos para el manejo de tareas, de roles y obtener más beneficios.
* Obtener ayuda. (Sección de ayuda con preguntas frecuentes).
* Inventarios de los objetos obtenidos por medio de desafíos.
* Tiendas, las cuales se desbloquean cuando el jugador hace clic en su primer hábito positivo o completa su primera Diaria o Pendiente.
* Gremios, los cuales son grupos sociales que permiten a los jugadores de Habitica discutir acerca de intereses similares y participar en desafíos grupales.
* Los desafíos son retos de los cuales se puede hacer parte de manera individual o grupal por medio de los gremios.