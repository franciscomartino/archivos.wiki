**Integrantes:** 
* Francisco Martino Gonzalez
* David Romero Acosta
* Edgar Sneyder García Morantes

# Entregable1. Nueva versión de los análisis realizados previamente (análisis OLAP y tableros de control), para que consuman los datos de la última versión de la base de datos creada

**Parte1. Imágenes del tablero de control y análisis OLAP adaptados, indicando los cambios realizados**

A continuación, se muestran las imágenes de los tableros construidos con la base de datos suministrados. En estas se pueden realizar varios análisis sobre los datos, entre ellos, los siguientes:
Cantidad de vuelos a través del tiempo, en este se colocó los meses en las columnas para determinar algún efecto de la estacionalidad. También se le agregó un filtro por el tipo de uso que se le da al aeropuerto

![imagen1](https://github.com/franciscomartino/archivos/blob/main/OLAP_imagen1.png)

Adicionalmente, se calculó el porcentaje de ocupación de los vuelos dependiendo del tipo de uso que se le da al aeropuerto en el tiempo, para ello se dividió la cantidad de la cantidad de pasajeros sobre la cantidad de sillas disponibles

![imagen2](https://github.com/franciscomartino/archivos/blob/main/OLAP_imagen2.png)

Por otro lado, se calculó el porcentaje de ocupación de carga dependiendo del tipo de uso que se le da al aeropuerto en el tiempo, para ello se dividió la cantidad de la cantidad de carga a bordo sobre la cantidad de carga ofrecida

![imagen3](https://github.com/franciscomartino/archivos/blob/main/OLAP_imagen3.png)

También se modificó el tablero de control en Power BI, este tablero consta de 7 análisis entre los que se encuentran:
•	Llenado de pasajeros vs capacidad ofrecida y su comportamiento en el tiempo
•	Ocupación de carga vs la carga ofrecida y su comportamiento en el tiempo
•	La cantidad de vuelos realizados y su comportamiento en el tiempo
•	La cantidad de vuelos por departamento
•	La distribución de vuelos por tipo de uso que se le da al aeropuerto
•	La cantidad de vuelos por tipo de vuelo (Chárter, Regular, Taxi o Adicionales)
•	Y la cantidad de vuelos por mes en el tiempo

![imagen pbi](https://github.com/franciscomartino/archivos/blob/main/imagenpbi.png)

**Parte2. Publicación de los análisis para poder manipularlos y subir el código fuente asociado a los mismos**

Se adjunta el Excel donde se realizó el análisis OLAP

[Análisis OLAP](https://github.com/franciscomartino/archivos/blob/main/An%C3%A1lisis%20OLAP.xlsx)

Se adjunta el archivo de Power BI

[Tablero de control](https://github.com/franciscomartino/archivos/blob/main/W6_Entregable1.pbix)

## Entregable 2. Análisis OLAP con nuevas dimensiones

### Proceso de construcción

El primer paso incluye la definición de los niveles de aprovechamiento como métricas a tener en cuenta en la tabla de hechos:
* Desaprovechamiento Pasajeros = Sillas - Pasajeros, indica en unidades la cantidad de sillas vacías en los distintos vuelos que hubo.
* Desaprovechamiento Carga = Carga Ofrecida - Carga Abordo, indica en kilogramos la cantidad de peso que no se ocupó del disponible en los vuelos.

En el segundo paso se seleccionan las dimensiones de interés, que En este caso incluyen la dimensión de tiempo (Fecha) y la dimensión aeropuerto principalmente, las cuáles junto a la tabla de hechos permiten identificar la cantidad de vuelos, los pasajeros, el origen y destino de los vuelos, la capacidad de carga y el peso transportado, entre otros. Para finalizar se utiliza la integración de la base de datos poblada en SQL Server y Visual Studio 2017.

![Gráfico Visual Studio](https://github.com/franciscomartino/archivos/blob/main/Visual_OLAP_Historia.png)

### Resultados Obtenidos

![Gráfica OLAP 1](https://github.com/franciscomartino/archivos/blob/main/OLAP_Historia_1.png)

EN este gráfico se construyeron los análisis de desaprovechamiento de tanto de carga como de pasajeros, donde es posible realizar filtros por origen, destino, tipo de vuelo, empresa transportadora y categoría de viaje. De este modo un analista puede obtener información relevante de forma mucho más simple que realizando consultas ('querys') en el entorno de SQL.

![Gráfica OLAP 2](https://github.com/franciscomartino/archivos/blob/main/OLAP_Historia_2.png)

La segunda gráfica dinámica que se muestra permite analizar la tendencia año a año de las métricas de desaprovechamiento, de este modo un analista puede diseñar estrategias que permitan mitigar las razones causantes de las diferencias, así mismo identificar otros patrones de relevancia para el cliente.

### Decisiones que se pueden tomar a partir del análisis OLAP

Basados en el análisis construido, es posible determinar tendencias en el uso de las las sillas para pasajeros y en el volumen de carga que se mueve en los distintos vuelos, desde diversos orígenes nacionales; esto le permitiría a un analista identificar patrones y tendencias para establecer nuevas rutas de transporte, proponer a un equipo comercial el fortalecimiento de las campañas publicitarias para motivar el uso del transporte aéreo. Así mismo permitiría identificar si es necesario mejorar la infraestructura aeroportuaria para determinados municipios o centros poblados en función del desaprovechamiento o sobrecarga de recursos disponibles.

El aporte más relevante de los cubos OLAP integrados a Excel es la practicidad para los usuarios finales que no tienen experiencia en el uso de SQL y que podrían potencialmente obtener resultados erróneos y con mucho esfuerzo.

### Publicación del análisis OLAP en Excel

[OLAP Historia](https://github.com/franciscomartino/archivos/blob/main/OLAP_Historia.xlsx)

Los archivos de soporte se encuentran cargados en el Github de este Wiki.

## Publicación en Padlet

El video ha sido cargado a la plataforma de Github y al Padlet.

https://uniandes.padlet.org/miadvirtualmde/tk6fqm9rfqrygqu7


# Entregable3. Evaluación de pares

**Parte1. Evaluación cualitativa del nuevo análisis propuesto por otro estudiante, teniendo en cuenta los siguientes criterios:
(40%) Claridad de los análisis realizados
(30%) Relevancia de los actores beneficiados con los análisis
(30%) Claridad y utilidad de las acciones o decisiones que pueden tomar esos actores con el análisis propuesto**

[Evaluación por Pares al Grupo 3](https://github.com/franciscomartino/archivos/blob/main/Evaluaci%C3%B3n%20Cualitativa%20de%20Pares%20(Grupo2).pdf)


**Parte2. Evidencia de la evaluación a otro estudiante, dejada en el padlet "Resultados de análisis Grupo X" respectivo para esta actividad. La evaluación debe incluir comentarios y una valoración cualitativa del trabajo en términos de regular, bueno, excelente utilizando como base los criterios descritos en el parte anterior**

![Evidencia Padlet](https://github.com/franciscomartino/archivos/blob/main/evaluacion2.JPG)

![](https://github.com/franciscomartino/archivos/blob/main/evaluacion3.JPG)

![](https://github.com/franciscomartino/archivos/blob/main/evaluacion1.JPG)

