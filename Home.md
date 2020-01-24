# Welcome to the **mutantdetector ** wiki!
API REST: (JAVA + Maven + IDE: Sprigboot)
### Estructura del proyecto:

**Clase: MutantdetectorApplication.java**
	Es la clase que arranca la aplicación springboot, dando click derecho sobre la clase y run as Spring Boot App

**Paquete entity**
	Contiene la clase Dna.java, sirve para relacionarla con la tabla dna de la base de datos

**Paquete DAO**
	La Clase interfaz DnaDao.java contiene los metodos que utilizara la clase DnaDaoImpl.java para conectarse a  la base de datos.
	En la clase DnaDaoImpl.java implemento los metodos declarados en el dao, creando la session y enviando las peticiones a la base de datos.

**Paquete service**
	DetectorService.java interfaz que hace de intermediario entre el dao y el controlador.
	DetectorServiceImpl.java es el servicio que será implementado por la interfaz anterior, contiene la lógica de los servicios, además, inyecta los dao y los utiliza.

**Paquete domain**
	Estadisticas.java clase creada para representar la respuesta del servicio /stats

**Paquete utils**
	ResourceReader.java clase abstracta creada para leer y poder utilizar los .json resources que necesitamos en los test

**Paquete controller**
	DetectorRestController.java se encarga de gestionar las peticiones a la API



