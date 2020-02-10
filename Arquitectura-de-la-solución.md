## Modelo de despliegue
![](https://github.com/NATHA1096/titans/blob/master/images/arquitectura/diagrama-despliegue.jpeg)

<table>
<tbody>
<tr>
<td>User</td>
<td>Usuario que va elegir las aplicaciones a probar y el tipo de pruebas que se van a realizar sobre las mismas</td>
</tr>
<tr>
<td>Web app</td>
<td>Instancia EC2 desplegada en AWS donde va estar la aplicacion web que interactua con el usuario, ahí se puede escoger la aplicación y que tipo de pruebas se van a realizar</td>
</tr>
<tr>
<td>SQS</td>
<td>Se encarga de recibir las peticiones provenientes del web app y organizarlas en colas</td>
</tr>
<tr>
<td>Dispatcher</td>
<td>Se encarga de recibir las ordenes de los procesos a ejecutar provenientes de la SQS y levantar el worker indicado para realizar el proceso</td>
</tr>
<tr>
<td>Workers</td>
<td>Instancias EC2 desplegadas en AWS que se encargan de ejecutar el proceso de pruebas del frameWork especifico que se requiere probar</td>
</tr>
<tr>
<td>MongoDB</td>
<td>Es una base de datos no relacional que permite guardar las parametrizaciones de las apps y de los tipos de pruebas a realizar sobre ellas</td>
</tr>
<tr>
<td>S3</td>
<td>Sistema de almacenamiento que se utilizara para guardar los reportes de los resultados generados por los procesos de pruebas</td>
</tr>
<tr>
<td>Aplicaciones a probar</td>
<td>Habitica Web, MyExpenses, Habitica Móvil</td>
</tr>
</tbody>
</table>

<br>
<br>
## Modelo de componentes

![](https://github.com/NATHA1096/titans/blob/master/images/arquitectura/diagrama-componentes.jpeg)

## Modelo de datos

![](https://github.com/NATHA1096/titans/blob/master/images/arquitectura/diagrama-datos.jpeg)

