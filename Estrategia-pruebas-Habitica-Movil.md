
1. Estrategia de pruebas
1.1 Descripción de la aplicación
Habitica es una aplicación de seguimiento a tareas diarias catalogado como una app de productividad por medio de juego de roles. La arquitectura de esta aplicación es Kotlin que corre sobre la máquina virtual de JAVA, el proyecto está construido con Gradle como manejador de paquetes y Android-tools. El proyecto cuenta con 67 contribuidores.

1.2 Contexto de ejecución del proceso de pruebas
Para esta fase de exploración de pruebas se cuenta con 4 Ingenieros y 12 horas semanales cada uno, los recursos a nivel de equipos son a nivel general celulares Android, con 4 GB de RAM conectados a red 4G.

1.3 Objetivos del proceso de pruebas
Entender el funcionamiento y servicios de la aplicación.
Identificar los puntos sensibles en sus funcionalidades.
Conocer la aplicación.
1.4 Funcionalidades a probar
Las funcionalidades que se identificaron fueron:

Registro
Autenticación
Administración tareas y hábitos.
Seguimiento del proceso.
Alertas.
1.5 Tipos y niveles de pruebas.
Las pruebas iniciales que se realizaron fueron exploratorias, de nivel aceptación en condiciones reales y celulares personales, se uso android Huawei P9 PLUS, memoria de 32GB y 4GB de ram. Se realizara pruebas de caja blanca: unidad e integración para validar los componentes de la aplicación. Pruebas E2E con Espresso, teniendo en cuenta que está aplicación está desarrollada en Android