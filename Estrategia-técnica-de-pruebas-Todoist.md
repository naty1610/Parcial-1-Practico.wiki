Para realizar las pruebas a la aplicación se usará el enfoque:

**1.  Ejecución de pruebas E2E usando Cypress**

Con el fin de poder hacer proceso de regresión a la aplicación se tomarán screenshots a cada escenario propuesto para realizar las pruebas. 

En la siguiente imagen se puede observar el comando utilizado en uno de los escenarios para obtener el screenshot: 
[[imagenes/todoist/screenshot.jpg]]

Las pruebas de regresión se deben realizar tras la implementación de un cambio en el sistema, ya que en algunos casos, el software falla en uno o más componentes, que previo al cambio, funcionaban correctamente. Es por lo que al realizar las pruebas de regresión se puede verificar que todo sigue funcionando bien.
Si las pruebas de regresión no se llevan a cabo, es probable que la aplicación contenga defectos, deje de ser confiable y, en última instancia el sistema falle. 
Por este motivo la selección de una regresión en la estrategia de pruebas, no debe de minimizarse sino que debe plantearse con un análisis previo las funcionalidades que se deberán incluir.