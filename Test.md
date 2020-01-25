# Test automaticos creados utilizando la libreria JUnit
Test automáticos creados utilizando la librería JUnit y Coverage
## Paquetes en src/test/java: 
com.detector.controller: contiene la clase DetectorRestControllerTest.java que implementa los test. Intentando de que se abarque todo el código se implementaron en el nivel más bajo, es decir por cada petición se realiza un test, además de que para el servicio post /mutant se debe comprender los 2 posibles responses (mutante y no mutante).
## Paquete src/test/resouces:
**	db:** contiene un script para levantar la base de datos h2 y los datos en memoria 
**	static/request:** contiene los archivos .json que se consumen para simular los inputs
**	static/response:** contiene el json que representa la respuesta del servicio /stats 



