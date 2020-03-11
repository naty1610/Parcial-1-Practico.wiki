
Para realizar las pruebas a la aplicación se usarán dos enfoques:
### 1. Comparar los dos archivos .apk
Usando la característica que nos brinda Andoird Studio llamada [apk-analyzer](https://developer.android.com/studio/build/apk-analyzer) es posible comparar dos archivos .apk y lograr determinar algunas diferencias entre los dos archivos y así poder comprender donde pueden haber cambios significativos entre dos versiones diferentes de una apliación, el resultado de este ejercicio usando la aplicación RedReader puede verse a continucación:

Al abrir los dos archivos puede verse el contenido de cada apk 
[[imagenes/herramientas/apk_analizer.png]]

A simple vista parece que los dos archivos son iguales, pero usando la característica de "compare with previous app" se pueden encontrar algunas diferencias:

[[imagenes/herramientas/apk_analizer_01.png]]

Se pueden observar grandes diferencias de tamaño en los archivos 
* classes.dex
* resources.arsc
* res/xml/prefs_about.xml

[[imagenes/herramientas/apk_analizer_02.png]]

Primero analizamos la pantalla de preferencias/about que tiene una diferencia de tamaño de 44 Bytes y al abrirla encontramos lo siguiente:
Parecieran ser iguales salvo por el orden de los botones "License" y "Novedades":

[[imagenes/herramientas/apk_analizer_03.png]]

Pero al presionar clic sobre los botones, nos pudimos dar cuenta que en la versión modificada el botón "Novedades" arroja una excepción:

[[imagenes/herramientas/apk_analizer_04.png]]

Este es el primer defecto encontrado analizando y comparando de manera estática los dos archivos .apk

De los demás archivos que estaban diferentes, pudimos observar lo siguiente:

[[imagenes/herramientas/apk_analizer_05.png]]

Se puede ver que la diferencia radica en que en la versión modificada tiene menos métodos y como de antemano sabemos que son defectos inyectados es posible que sean debido a fragmentos de código que faltan, por lo que al ejecutar las pruebas con monkeys esperamos encontrar excepciones relacionadas con esa carencia de código.

### 2. Ejecución de pruebas aleatorias usando monkeys

Para la ejecución de monkeys sobre la aplicación se tienen en cuenta las siguientes consideraciones

1. Con el fin de poder reportar los defectos encontrados de manera detallada, se configura el monkey para que cuando encuentre un error en la aplicación se detenga inmediatamente y así poder documentar mediante la semilla los pasos seguidos que dieron con el error encontrado.

2. Dado que con todos los eventos aleatorios que se ejecutan la aplicación queda completamente desconfigurada, esta será desinstalada y posteriormente instalada de nuevo con el fin de encontrar la aplicación en un mismo estado siempre que se inicien los monkeys.

3. Dado que los monkeys ejecutan eventos de todo tipo, incluso acciones que se escapan del alcance de la aplicación como bajar la barra de estado y activar/desactivar wifi o poner el modo ahorro energía, se configurará la aplicación en **modo anclaje** para que el monkey no pueda salirse de ella. La idea es encontrar la mayor cantidad de defectos en este modo que sean propios de la aplicación y luego quitar el modo anclaje y lanzar nuevamente monkeys para ver qué otros tipos de defectos se puedan encontrar.

4. Pasos para ejecutar los monkeys en la aplicación:

    * Si la aplicación se encuentra instalada, desinstalar con este comando:
    
        ` adb uninstall org.quantumbadger.redreader`

    * Instalar la aplicación con el siguiente comando:

        `adb install RedReader-modificada.apk`

    * Anclar la aplicación 

    * Ejecutar el comando:

         `adb shell monkey -p org.quantumbadger.redreader --pct-syskeys 0 -v 1000000`

    * Documentar debidamente el defecto encontrado

5. El reporte con los defectos encontrados puede ser visto en [esta página](https://github.com/naty1610/Parcial-1-Practico/wiki/Reporte-de-hallazgos-RedReader) 


