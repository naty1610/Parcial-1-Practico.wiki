# Estrategia técnica de pruebas
Para realizar las pruebas a la aplicación se usarán dos enfoques:
### 1. Comparar los dos archivos .apk
Usando la característica que nos brinda Andoird Studio llamada [apk-analyzer](https://developer.android.com/studio/build/apk-analyzer) es posible comparar dos archivos .apk y lograr determinar algunas diferencias entre los dos archivos y así poder comprender donde pueden haber cambios significativos entre dos versiones diferentes de una apliación, el resultado de este ejercicio usando la aplicación RedReader puede verse a continucación:

Al abrir los dos archivos puede verse el contenido de cada apk 
[[imagenes/herramientas/apk_analizer.png]]

A simple vista parece que los dos archivos son iguales, pero usando la característica de "compare with previous app" se pueden encontrar algunas diferencias:

[[imagenes/herramientas/apk_analizer_01.png]]

### 2. Ejecución de pruebas aleatorias usando monkeys

