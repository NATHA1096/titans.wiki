Para este sprint se hicieron mas scripts E2E-Cypress sobre la aplicación para detectar más defectos en otras funcionalidades de la app con ayuda de la herramienta VRT.

Las funcionalidades que se han probado en los Sprints pasados estan en el siguiente [LINK](https://github.com/NATHA1096/titans/wiki/Habitica-Web-E2E) y los respectivos scripts se encuentran en el siguiente [repositorio](https://github.com/NATHA1096/testing-scripts).

Aca vamos a hacer nuevos scripts para las siguientes funcionalidades faltantes:

  * crear equipo
  * invitar amigos a un equipo
  * editar equipo
  * Invitar a una misión
  * Abandonar una misión
  * visualizar miembros del equipo
  * enviar mensajes a miembros del equipo
  * eliminar equipo

A continuación se muestra el detalle de los escenarios positivos y negativos que se ejecutaron para cada una de las funcionalidades mencionadas anteriormente:

## Crear equipo - Editar equipo- Eliminar equipo

1. Crear equipo(Party).
2. Editar equipo dejando el nombre vacio.
3. Editar equipo satisfactoriamente.
4. Invitar a una misión.
5. Abandonar una misión.
6. Eliminar equipo.

![](https://j.gifs.com/Jy96nJ.gif)

[Click aqui para ver directamente el video.](https://j.gifs.com/Jy96nJ.gif)

[Click aqui para ver los screenshots de Chrome](https://github.com/NATHA1096/titans/tree/master/images/habitica/E2E%20Screenshots/crear_editar_eliminar_equipo)

## Invitar amigos a un equipo - Ver miembros del equipo- Enviar mensajes a miembros del equipo - Invitar amigos a un equipo

1. Crear equipo(Party).
2. Ver los miembros de un equipo.
3. Enviar un mensaje vacio a los miembros del equipo.
4. Enviar un mensaje a los miembros del equipo satisfactoriamente.
5. Invitar amigos a un equipo (Usuario no existente).
6. Invitar amigos a un equipo (Parámetro inválido).
7. Invitar amigos a un equipo satisfactoriamente.

![gif1](https://github.com/NATHA1096/titans/blob/master/images/habitica/E2E%20Videos/invitar_visualizar_escribir_miembros_equipo_1.gif)

![gif2](https://j.gifs.com/nx951R.gif)

[Click aqui para ver directamente el video parte 1.](https://j.gifs.com/r8lkx4.gif)
<br>
[Click aqui para ver directamente el video parte 2.](https://j.gifs.com/nx951R.gif)

[Click aqui para ver los screenshots de Chrome](https://github.com/NATHA1096/titans/tree/master/images/habitica/E2E%20Screenshots/invitar_visualizar_escribir_miembros_equipo)