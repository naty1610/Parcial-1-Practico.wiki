# Descripción de la app bajo pruebas

Todoist es una aplicación multiplataforma que permite gestionar tareas de manera sencilla, ágil y visual. Una app que pese a llevar años en el mercado, sus últimas actualizaciones con mejoras en la gestión de proyectos en las cuentas Premium y Business la han convertido en un referente frente a sus competidores.

Todoist realiza un seguimiento de todas las tareas, proyectos y objetivos en un ambiente simple. Se sincroniza en todos los dispositivos y se integra con todas las aplicaciones favoritas. 



# Contexto de ejecución del proceso de pruebas
## Presupuesto de pruebas
* **Recurso Humano:** 2 ingenieros de prueba.
* **Tiempo:** Los tiempos invertidos y el detalle de cada actividad fueron los siguientes:

| Actividad                                                                                         | Tiempo invertido (horas) |
|---------------------------------------------------------------------------------------------------|--------------------------|
| Probar todas las distintas características de la aplicación                                       | 0.5                        |
| Seleccionar características "core" que serán probadas                                             | 0.5                      |
| Documentación en la wiki de las características "core" que serán probadas                         | 3                        |

| Actividad                                                                                         | Tiempo invertido (horas) |
|---------------------------------------------------------------------------------------------------|--------------------------|
|Pruebas exploratorias de la aplicación para entender funcionamiento |0.5
| Probar todas las distintas características de la aplicación                                      | 0.5                        |
| Desarrollo de los escenarios de pruebas en Cypress                        | 6                        
| Documentación de escenarios que se desarrollaron|1
|**Total** | **8**


## Infraestructura disponible
Para las pruebas de esta aplicación se cuenta con dos PCs con las siguientes características:
**PC 1**
| Característica      | Descripción                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| Operating System    |  Windows  10 Pro 64-bit (10.0, Build 17763) (17763.rs5_release.180914-1434) |
| System Model        |  Latitude 7490                                                              |
| BIOS                |  1.5.1 (type  UEFI)                                                         |
| Processor           |  Intel(R) Core(TM) i7-8650U CPU @ 1.90GHz (8 CPUs), ~2.1GHz                 |
| Memory              |  16384MB RAM                                                                |
| Available OS Memory |  16264MB RAM                                                                |


**PC 2**

| Característica      | Descripción                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| Operating System    | Windows 10 Home 64-bit (10.0, Build 18363) (18362.19h1_release.190318-1202) |
| System Model        | Predator PH315-51                                                           |
| BIOS                | V1.19 (type: UEFI)                                                          |
| Processor           | Intel(R) Core(TM) i7-8750H CPU @ 2.20GHz (12 CPUs), ~2.2GHz                 |
| Memory              | 16384MB RAM                                                                 |
| Available OS Memory | 16226MB RAM                                                                 |

## Posibles herramientas a usar
* Cypress
* Google Chrome versión 80

# Objetivos del proceso de pruebas.
Se espera hacer una suite de pruebas que sirva para ser usada en un proceso de regresión.
Se realizarán pruebas exploratorias con el fin de encontrar las características cores de Todoist.
Se realizarán pruebas funcionales con el fin de probar las diferentes características que nos brinda Todoist. 
Se realizarán pruebas E2E con Cypress

# Funcionalidades a probar
Para la aplicación web Todoist se identifican los siguientes grupos de características que deben ser probados:
### 1. Cuenta Usuario:

* Login

[[imagenes/todoist/login.jpg]]

* Logout

[[imagenes/todoist/logout.jpg]]

* Registro

[[imagenes/todoist/register.jpg]]

### 2. Tareas:
* Crear una tarea

[[imagenes/todoist/add_task.jpg]]

* Buscar tareas

[[imagenes/todoist/search_task.png]]

* Editar una tarea

[[imagenes/todoist/edit_task.jpg]]

* Colocar una tarea en estado Done

[[imagenes/todoist/done_task.jpg]]

### 3. Proyectos:
* Crear un proyecto

[[imagenes/todoist/add_project.jpg]]

* Ordenar tareas en un proyecto

[[imagenes/todoist/sort_task.jpg]]

### 4. Inbox:

* Ir a Inbox

[[imagenes/todoist/inbox.jpg]]

### 5. Próximos 7 días:

* Ir a Próximos 7 días

[[imagenes/todoist/next_7.jpg]]

# Niveles y tipos de pruebas
Como lo mencionamos anteriormente se realizarán pruebas de sistema de tipo E2E usando la herramienta cypress.


