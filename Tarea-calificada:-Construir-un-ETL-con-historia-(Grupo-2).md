**Integrantes:** 
* Francisco Martino Gonzalez
* David Romero Acosta
* Edgar Sneyder García Morantes

# Entregable1. La nueva versión del modelo dimensional propuesto

**Parte1. Diagrama del modelo multidimensional**
![Modelo Dimensional](https://github.com/franciscomartino/archivos/blob/main/ModeloDimensional.jpeg)

**Parte2. La descripción del modelo propuesto. Que incluye la justificación de los ajustes que consideró necesarios al modelo multidimensional propuesto originalmente**

Hemos planteado un Modelo que presenta dos Tablas de Hechos:
- HechoVuelo: que describe el proceso de los vuelos mensuales que se dan entre dos aeropuertos conectados (uno origen y uno destino).
- HechoCobertura: que describe la relación de cobertura entre el aeropuerto más cercano con cada Centro Poblado de Colombia, así como también categoriza al aeropuerto según el tipo de cobertura que tiene.

Además se han considerado 6 dimensiones:
- Geografía: que contiene la información de Departamento y Municipio al que pertenecerán los Aeropuertos
- Fecha: para manejar el año y mes en que se realizan los vuelos 
- Características: datos relacionados a los vuelos: tipo vuelo, tipo equipo, empresa, tráfico
- Categoría: describe la categoría de la dimensión Aeropuerto y también la categoría del centro poblado según su cobertura
- Centro Poblado: describe a los centros poblados de Colombia
- Aeropuerto: lista de aeropuertos de Colombia. En esta dimensión hicimos una modificación para poder incluir la historia de los cambios en infraestructura de los aeropuertos. Hemos tomado una solución de Modelado de tipo 2, en la que incluimos un año de inicio, un año de fin, y un indicador de si el registro del aeropuerto es actual, que nos permitirá diferenciar los datos actuales del aeropuerto. Asimismo estamos usando una llave subrogada correlativa para diferenciar los registros de la tabla.


**Parte3. Los scripts de creación de tablas**

[Script de Creación de Tablas](https://github.com/franciscomartino/archivos/blob/main/Script%20Creacion%20Final.sql)


# Entregable2. Proceso ETL

**Parte1. Descripción y justificación del proceso de ETL propuesto para cargar la información al modelo propuesto**
![ETL con Historia](https://github.com/franciscomartino/archivos/blob/main/etl%20historia.jpg)

**Parte2. Mostrar el estado final de la base de datos, con estadísticas sobre filas y columnas de las dimensiones y tablas de hecho y, con ejemplos de los registros insertados en cada una de ellas**

![](https://github.com/franciscomartino/archivos/blob/main/Imagen2.PNG)

![](https://github.com/franciscomartino/archivos/blob/main/Imagen3.PNG)

![](https://github.com/franciscomartino/archivos/blob/main/Imagen4.PNG)

![](https://github.com/franciscomartino/archivos/blob/main/Imagen5.PNG)

![](https://github.com/franciscomartino/archivos/blob/main/Imagen6.PNG)

![](https://github.com/franciscomartino/archivos/blob/main/Imagen7.PNG)

**Parte3. Código asociado al proceso ETL**

[Proceso ETL](https://github.com/franciscomartino/archivos/blob/main/Proceso_ETL_Historia.ipynb)