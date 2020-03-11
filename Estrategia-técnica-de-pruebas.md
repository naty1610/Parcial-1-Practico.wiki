
Para realizar las pruebas a la aplicación se usarán dos enfoques:
### 1. Comparar los dos archivos .apk
Usando la característica que nos brinda Andoird Studio llamada [apk-analyzer](https://developer.android.com/studio/build/apk-analyzer) es posible comparar dos archivos .apk y lograr determinar algunas diferencias entre los dos archivos y así poder comprender donde pueden haber cambios significativos entre dos versiones diferentes de una apliación, el resultado de este ejercicio usando la aplicación RedReader puede verse a continucación:

Al abrir los dos archivos puede verse el contenido de cada apk 
[[imagenes/herramientas/apk_analizer.png]]

A simple vista parece que los dos archivos son iguales, pero usando la característica de "compare with previous app" se pueden encontrar algunas diferencias:

[[imagenes/herramientas/apk_analizer_01.png]]

Se pueden observar grandes diferencias de tamaño en los archivos classes.dex y resources.arsc y en el archivo res/xml/prefs_about.xml

[[imagenes/herramientas/apk_analizer_02.png]]

Primero analizamos que a nivel visual, la pantalla de preferencias/about tiene una diferencia de tamaño de 44 Bytes y al analizarla encontramos lo siguiente:
Parecieran ser iguales salvo por el orden de los botones "License" y "Novedades":

[[imagenes/herramientas/apk_analizer_03.png]]

Pero al presionar clic sobre los botones, nos pudimos dar cuenta que en la versión modificada el botón "Novedades" arroja una excepción:

[[imagenes/herramientas/apk_analizer_04.png]]

Este es el primer defecto encontrado analizando y comparando de manera estática los dos archivos .apk

De los demás archivos que estaban diferentes, pudimos observar lo siguiente:

[[imagenes/herramientas/apk_analizer_05.png]]

Se puede ver que la diferencia radica en que en la versión modificada tiene menos métodos y como de antemano sabemos que son defectos inyectados es posible que sean debido a fragmentos de código que faltan por lo que al ejecutar las pruebas con monkeys esperamos encontrar excepciones relacionadas con esa carencia de código.

### 2. Ejecución de pruebas aleatorias usando monkeys

