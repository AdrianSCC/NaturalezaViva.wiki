# REQUISITOS

## FUNCIONALES

Un requisito funcional define  una función del sistema de software o sus componentes. Una función es descrita como un conjunto de entradas, comportamientos y salidas, los cuales pueden ser cálculos, detalles, manipulación de datos y otras funcionalidades que el sistema debe cumplir
Requisitos Funcionales

1.	El sistema debe iniciar sesión al usuario
2.	El sistema debe dejar registrarse al usuario
3.	El sistema debe de avisar si el usuario ya está registrado
4.	El sistema debe dejar registrarse al usuario mediante los sistemas de autorización de Google o Twitter
5.	El usuario podrá escanear el chip del animal y obtener su ficha
6.	El usuario podrá acceder a la localización en tiempo real de un animal
7.	El sistema debe recibir en todo momento notificaciones si las hubiera
8.	El sistema podrá comunicarse con la protectora, enviando y recibiendo mensajes
9.	El usuario podrá visualizar la agenda semanal
10.	El usuario podrá registrar una liberación
11.	El usuario podrá registrar una incidencia
12.	El sistema de la protectora podrá gestionar los datos de los animales
13.	El sistema de la protectora podrá gestionar la puesta en libertad de los animales
14.	El sistema de la protectora podrá realizar un seguimiento de en un mapa de un animal liberado
15.	El sistema de la protectora podrá recuperar el historial de seguimiento de un animal, así como sus anotaciones o su ficha.
16.	El sistema de la protectora podrá


## NO FUNCIONALESS

Estos requisitos complementan a los anteriores, ya que se enfocan en  el diseño o la implementación. Estos requisitos especifican criterios que pueden usarse para juzgar una operación de un sistema en lugar de sus comportamientos específicos. Por lo tanto se refieren a todos los requisitos que no describen información a guardar, ni funciones a realizar, sino características de funcionamiento.

### Requisitos no funcionales:

1.	La base de datos con la que se trabajará será PostgreSQL.
2.	En el servidor contaremos con un ApiRest desarrollado en SpringBoot.
3.	La aplicación móvil la llevaremos a cabo mediante ReactNative para así poder desarrollarla tanto para Android como iOS.
4.	La aplicación de la protectora la desarrollaremos con Java y JavaSwing.

### DE INFORMACION

Se trata de la información relevante del sistema con la que vamos a trabajar

1.	El sistema guardará información de los animales, en concreto:
* 	Un identificador de seguimiento
* 	Fotografías
* 	Nombre
* 	Raza
* 	Especie
* 	Peso
* 	Estado
* 	Dieta
* 	Historial
* 	Evolución
* 	Hábitat
* 	Seguimiento
* 	Anotaciones
* 	Chip
* 	QR


2.	El sistema guardará información de los usuario, en concreto:
* 	Correo
* 	Contraseña


3.	El sistema guardará información de las liberaciones, en concreto:
* 	Numero de incidencia
* 	Animal
* 	Usuario que libera
* 	Posición de la liberación


4.	El sistema guardara información de las incidencias, en concreto:
* 	Numero de incidencia
* 	Titulo de incidencia
* 	Incidencia
* 	Animal
* 	Usuario

# CASOS DE USO
![file:///Y:/1%20PROYECTO%20FINAL/Documentacion/ESCENARIOS/CASOS_DE_USO/CasosDeUsoGeneral_2.png](file:///Y:/1%20PROYECTO%20FINAL/Documentacion/ESCENARIOS/CASOS_DE_USO/CasosDeUsoGeneral_2.png)