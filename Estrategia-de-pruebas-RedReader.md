# Descripción de la app bajo pruebas: RedReader

RedReader es una aplicación móvil que funciona como un cliente no oficial de reddit. Es una aplicación de código abierto y el repositorio oficial se puede encontrar en esta [ruta](https://github.com/QuantumBadger/RedReader). Para esta estrategia de pruebas se probará su versión para el sistema operativo Android.
Algunas de las características mencionadas en su [página](https://play.google.com/store/apps/details?id=org.quantumbadger.redreader) de playstore son:
- Gratis y de código abierto - (sin anuncios / seguimiento)
- Deslice las publicaciones y comentarios hacia la izquierda y hacia la derecha para realizar acciones personalizables, como votar, guardar o esconder.
- Administración avanzada de caché: almacena automáticamente versiones anteriores de publicaciones y comentarios
- Soporte para múltiples cuentas
- Modo tableta de dos columnas (se puede usar en su teléfono, si es lo suficientemente grande)
- Preinstalación de imagen (opcional: siempre, nunca o solo Wi-Fi)
- Construido en el visor de imágenes y reproductor de GIF.
- Soporte para álbumes imgur y archivos gifv.
- Compresión.
- Modo nocturno (es decir, un tema oscuro)
- Traducciones para algunos idiomas.

# Contexto de ejecución del proceso de pruebas
## Presupuesto de pruebas
* **Recurso Humano:** 2 ingenieros de prueba.
* **Tiempo:** Los tiempos invertidos y el detalle de cada actividad fueron los siguientes:

| Actividad                                                                                         | Tiempo invertido (horas) |
|---------------------------------------------------------------------------------------------------|--------------------------|
|Pruebas exploratorias de la aplicación para entender funcionamiento |0.5
| Montaje de la aplicaciones en los emuladores de Android Studio                                       | 0.5                        |
| Configuraciones de Monkeys en Android Studio para ejecutar las pruebas                                           | 1                      |
| Ejecución paralela de Monkeys sobre la aplicación modificada                         | 5                        
| Documentación de escenarios con los que se encontraron fallos|1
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
Dado que la aplicación es de tipo Android y se cuenta con el archivo .apk tanto de su versión estable como de la versión modificada con errores, se usará la herramienta Android Studio en su versión:

![Android Studio](https://github.com/naty1610/Parcial-1-Practico/wiki/imagenes/herramientas/android_studio.png)

Para ejecutar la aplicación se usarán dos emuladores Android con las siguientes referencias:
1. Pixel 2 API 29
1. Nexus 5 API 29

# Objetivos del proceso de pruebas.
Dado que el objetivo de la actividad es encontrar defectos inyectados en una versión de la aplicación, el enfoque de las pruebas será funcional y en detección de defectos.


# Funcionalidades a probar
No se conoce de antemano las funcionalidades que fueron modificadas y haciendo un primer vistazo de pruebas exploratorias se detecta que la aplicación es bastante grande, por lo que se opta por realizar dos caminos:
1. Dado que se tienen los dos archivos .apk se usará una característica de Android Studio que permite comparar dos de estos archivos y hacer una diferencia entre ambos, esto con el objetivo de detectar cambios en las dos versiones.
2. Dado que de antemano no se conocen las funcionalidades que fueron modificadas, se opta para ejecutar las pruebas mediante monkeys crash-based y encontrar la mayor cantidad de defectos posibles lanzando los monkeys sobre el sistema completo.

# Niveles y tipos de pruebas
Como lo mencionamos anteriormente se realizarán **pruebas de sistema** de **tipo aleatorias** usando la herramienta monkeys integrada en Android Studio, aunque también se realizará un análisis y comparación estático a los dos archivos .apk para tratar de encontrar diferencias que puedan dar con pasos concretos para encontrar algún defecto. Un plan más detallado puede ser visto en la página [plan de pruebas](https://github.com/naty1610/Parcial-1-Practico/wiki/Estrategia-t%C3%A9cnica-de-pruebas) 


