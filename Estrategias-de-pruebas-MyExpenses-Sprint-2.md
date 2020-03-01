# Estrategías de pruebas My Expenses

* ## Descripción
MyExpenses es una aplicación móvil que permite gestionar las finanzas de sus usuarios. Esta permite generar diferentes cuentas y presupuestos según la necesidades. Se pueden agregar gastos o ingresos en fechas especificas o programar según fechas preestablecidas. Además permite integrar estos eventos con el calendario personal para que el usuario obtenga recordatorios de estos.

Es totalmente nativa en Android escrita en Java y usando como base el Android SDK con su respectivas librerías que son open source.

Tamaño: 10M
Version actual: 3.0.7.1
Requiere Android: 4.1 y versiones posteriores

* ## Contexto de ejecución
A continuación se listan los recursos destinados:
* La móviles que tenemos para realizar nuestras pruebas son los siguientes
<table>
<tbody>
<tr>
<td>Simulador android</td>
</tr>
</tbody>
</table>


* Hardware:

| Especificaciones |
|----|
| Dell Intel Core i7, RAM 16GB, 64 bit, Windows |
| Asus Intel Core i5, RAM 8GB, 64 bit, Windows |
| Asus Intel Core i7, RAM 8GB, 64 bit, Windows |

* Recurso Humano: 3 ingenieros de pruebas.
* Tiempo: 12 horas total equipo pruebas por semana (4 horas por cada ingeniero).
* ## Objetivos del proceso de pruebas
* Realizar pruebas aleatorias por medio de la herramienta que hemos conocido hasta el momento de este sprint.
* ## Funcionalidades a probar
* Pruebas aleatorias
* ## Tipos y niveles de pruebas
Se van a realizar pruebas de sistema, se inició con pruebas exploratorias, nuestra idea es probar funcionalidades individuales, o combinadas con flujos completos de inicio a fin. Para las pruebas exploratorias, se uso android MotoE4 PLUS, memoria de 16GB y 4GB de ram. Los tipos de pruebas que estimamos son E2E por medio de Espresso, ya que es una herramienta ampliamente usada para Android, también queremos incursionar en pruebas de caja negra por unidad para validar componentes de la aplicación.

En principio se realizan pruebas monkey sobre MyExpenses utilizando ADB Tools de Android. A continuación se muestran gifs con la ejecución de la pruebas.

![alt-text](https://github.com/NATHA1096/titans/blob/master/images/myExpenses/myexpensesADB.gif)