# Descripción de la app bajo pruebas

Todoist es una aplicación multiplataforma que permite gestionar tareas de manera sencilla, ágil y visual. Una app que pese a llevar años en el mercado, sus últimas actualizaciones con mejoras en la gestión de proyectos en las cuentas Premium y Business la han convertido en un referente frente a sus competidores.

Todoist realiza un seguimiento de todas las tareas, proyectos y objetivos en un ambiente simple. Se sincroniza en todos los dispositivos y se integra con todas las aplicaciones favoritas. 

**Página web:** https://todoist.com/


# Contexto de ejecución del proceso de pruebas
## Presupuesto de pruebas
* **Recurso Humano:** 2 ingenieros de prueba.
* **Tiempo:** Los tiempos invertidos y el detalle de cada actividad fueron los siguientes:

| Actividad                                                                                         | Tiempo invertido (horas) |
|---------------------------------------------------------------------------------------------------|--------------------------|
| Probar todas las distintas características de la aplicación                                       | 1                        |
| Seleccionar características "core" que serán probadas                                             | 1                      |
| Documentación en la wiki de las características "core" que serán probadas                         | 3                        |


## Infraestructura disponible
Para las pruebas de esta aplicación se cuenta con un PC de las siguientes características:
* Operating System: Windows 10 Pro 64-bit
* Language: Español (Regional Setting: Español(Estados unidos))
* System Manufacturer: Dell
* System Model: Latitude 7490
* Processor: Intel(R) Core(TM) i7-8650U CPU @ 1.90GHz, ~2.11GHz
* Memory: 16 GB RAM
* Available OS Memory: 294 GB RAM

## Posibles herramientas a usar
* Cypress

# Objetivos del proceso de pruebas.
Se espera que haga una suite de pruebas que sirva para ser usada en un proceso de regresión.
Se realizarán pruebas funcionales con el fin de probar las diferentes características que nos brinda Todoist. 
Se realizarán pruebas E2E con Cypress

# Funcionalidades a probar
Para la aplicación web Todoist se identifican los siguientes grupos de características que deben ser probados:
### 1. Cuenta Usuario:


