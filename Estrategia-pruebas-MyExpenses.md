# Estrategias de pruebas My Expenses
* ## Descripción
Es una aplicación que permite el seguimiento de gastos e ingresos, directamente desde un teléfono móvil o tablet. Es totalmente nativa en Android escrita en Java y usando como base el Android SDK con su respectivas librerías que son open source, las cuales se mencionan a continuación: 
* StickyListHeaders
* Itext
* MPAndroidChart
* MaterialSeekBarPreference
* Picasso
* Caldroid
* Icepick
* Apache Commons Lang and CSV
* Guava
* dav4android

Tamaño: 10M
Version actual: 3.0.7.1
Requiere Android: 4.1 y versiones posteriores

* ## Contexto de ejecución
Contexto de ejecución del proceso de pruebas
Las pruebas en esta primera etapa son exploratorias con el fin de conocer lo que ofrece la aplicación. Es por esto que no se hace uso de herramientas automatizadas sino que se realiza un proceso manual de instalación y exploración. A continuación se listan los recursos destinadas para esto:

2 horas persona (instalación y exploración)
1 horas máquina (instalación y exploración)
La máquina que se utilizó para instalar la aplicación fue la siguiente:

Xiaomi Mi A1 con las siguientes especificaciones técnicas:
Android Oreo
Procesador: Qualcomm Snapdragon 625 2.0GHz octa-core Cortex A53 14nm FinFET
RAM: 4 GB
SSD: 64 GB
* ## Objetivos del proceso de pruebas
* Diseñar y desarrollar un sistema que permita ejecutar diferentes tipos de pruebas a las aplicaciones seleccionadas.
Objetivos del proceso de pruebas
El primer objetivo es reconocer la aplicación. Esto implica realizar pruebas exploratorias donde se pueda identificar mejor el funcionamiento de la aplicación.

Además de esto, se puede ver que al tratarse de una aplicación para el manejo de las finanzas personales, es importante asegurar la precisión de la información almacenada y calculada para el usuario.

Por último, se espera que el usuario tengo acceso de forma intuitiva a todas las funcionalidades que ofrece la aplicación. Así que poder probar la UI/UX de la aplicación ayudaría a los usuarios a sacar el mayor provecho de la aplicación sobre sus finanzas personales.

Presupuesto del proceso de pruebas

Hardware: 4 equipos portátiles.
Software: Máquina virtual de linux Ubuntu, con IDE de pruebas Cypress.
Recurso Humano: 4 ingenieros de pruebas.
Tiempo: 30 horas total equipo pruebas por semana
* ## Funcionalidades a probar
* Agregar una nueva cuenta
* Personalizar una cuenta existente
* Agregar una nueva transacción
* Agregar una nueva transferencia
* Editar una transacción existente
* Visualizar un histórico de las finanzas personales del usuario
* Ordenar las finanzas personales del usuario según un criterio
* Filtrar las finanzas personales del usuario según un criterio
* Exportar las finanzas personales del usuario
* ## Tipos y niveles de pruebas
N1: Pruebas manuales de instalación y despliegue, por cada una de las personas del equipo de pruebas.
N2: Pruebas de aceptación se iniciará con pruebas exploratorias manuales, y estarán a cargo de cada uno de los integrantes del equipo de pruebas con un navegador de internet diferente y sobre diferentes dispositivos móviles cada uno con sistema operativo Android.
N3: Pruebas de aceptación luego de instalar el ambiente, por medio de pruebas end-to-end automáticas en las herramientas cypress para ghost y otra herramienta (aún por definir) para MyExpenses y Calendula.