**Integrantes:** 
* Francisco Martino Gonzalez
* David Romero Acosta
* Edgar Sneyder García Morantes

# Entregable1. Nuevas fuentes de datos

## Parte1

| #| Fuente | Descripción | Proveedor | Potencial | Volumen | Frecuencia de generación | Confiabilidad
| -| ------ | ----------- | --------- | --------- | ------- | ------------------------ | -------------
| 1| Demografía y Población (DNP)| Datos Demográficos por departamento y provincia de Colombia | DNP (Departamento Nacional de Planeación) https://terridata.dnp.gov.co/index-app.html#/descargas | Datos de la evolución de la población por variables socio-demográficas como género y edad a nivel de Municipio y departamento de manera evolutiva desde el 2010 | 800 mil registros y 13 columnas | Anual | Datos oficiales DANE
| 2| Economía (DNP)| Datos Macro económicos por departamento y provincia de Colombia | DNP (Departamento Nacional de Planeación) https://terridata.dnp.gov.co/index-app.html#/descargas | Datos evolutivos macroeconómicos como PBI, PBI per cápita, producción, entre otros a nivel de Municipio y departamento de manera evolutiva desde el 2000 hasta el 2019 | 400 mil registros y 13 columnas | Anual | Datos oficiales DANE
| 3| Pobreza (DNP)| Datos relacionados a los índices de pobreza por departamento y provincia de Colombia  | DNP (Departamento Nacional de Planeación) https://terridata.dnp.gov.co/index-app.html#/descargas | Datos evolutivos relacionados a los índices de pobreza a nivel de Municipio y departamento de manera evolutiva desde el 2002 hasta el 2018 | 18 mil registros y 13 columnas | Anual | Datos oficiales DANE

## Parte2

# Perfilamiento Fuente Externa Entregable 1 Parte 2

Este ejercicio se realizó mediante el apoyo del software Python. Con uso de las librerías `pandas` y `seaborn` para la graficación de los elementos. El paquete `missingno` se utilizará como apoyo para la verificación de los contenidos de los datos de los archivos.

## Inspección de datos

Como fuente externa se usaron datos del DANE con respecto a los indicadores de pobreza por departamento y municipio, los cuales se encuentran resumidos en el archivo `TerriData_Dim14.xlsx`.

[Data Externa Pobreza](https://github.com/franciscomartino/archivos/blob/main/TerriData_Dim14.xlsx)

### Datos Externos

El archivo de datos contiene 13 columnas y 18276 filas con datos. La salida del descriptor de pandas .info(), junto con la descripción de los datos brindada. Es importante mencionar aquí que las columnas cuyo tipo de dato es `object` hacen referencia a datos de tipo `String`, a excepción de las columnas 16 y 17, las cuales corresponden a datos que deberían contener fechas, pero que por sus formatos no han sido apropiadamente transformados en fecha. Esto deberá resolverse para poder analizarlos en futuro. Adicionalmente, de acuerdo con el diccionario que se provee en el ejercicio hace falta una variable de nombre `orientación` la cual no se encuentra registrada en el archivo que está disponible. Así mismo, se observa que hay una variable `Unnamed: 0`, la cuál aparentemente no hace referencia ningún elemento de análisis, y se sospecha constituye un `id` o llave primaria de la tabla de SQL de la que fué exportada; para el resto del análisis esta variable será descartada.

| #    | Column              | Non-Null Count  | Dtype   | Descripción                                                       |
| ---- | ------------------- | --------------- | ------- | ----------------------------------------------------------------- |
| 0    | Código Departamento | 18276 non-null  | float64 | Indicador de dos dígitos que hace referencia al departamento.     |
| 1    | Departamento        | 18276 non-null  | object  | Nombre del departamento.                                          |
| 2    | Código Entidad      | 18276 non-null  | float64 | Código identificador de la entidad departamental.                 |
| 3    | Entidad             | 18276 non-null  | object  | Nombre de la entidad departamental o municipio de referencia.     |
| 4    | Dimensión           | 18276 non-null  | object  | Dimensión de análisis de pobreza.                                 |
| 5    | Subcategoría        | 18276 non-null  | object  | División de análisis de pobreza.                                  |
| 6    | Indicador           | 18276 non-null  | object  | Tipo de indicador utilizado para medir la pobreza.                |
| 7    | Dato Numérico       | 16526 non-null  | object  | Valor en unidades porcentuales del indicador de pobreza.          |
| 8    | Dato Cualitativo    | 0 non-null      | float64 | Clasificación cualitativa del nivel de pobreza.                   |
| 9    | Año                 | 18276 non-null  | float64 | Año de la medición                                                |
| 10   | Mes                 | 18276 non-null  | float64 | Mes de la medición                                                |
| 11   | Fuente              | 18276 non-null  | object  | Origen de información incluido en la base de datos original.      |
| 12   | Unidad de Medida    | 18276 non-null  | object  | Alerta para informar que los valores deben ser divididos por 100. |                             |

Figura. Proporción de datos faltantes en la muestra de datos externos

![missingdatosexternos](https://github.com/franciscomartino/archivos/blob/main/missingdatosexternos.png)

De la primera inspección que reporta el software, es posible identificar también que dos de las columnas no tienen la totalidad de los datos dentro de sus registros, es decir contienen datos nulos. Las columnas 'Dato Numérico' y 'Dato Cualitativo' son aquellas afectadas. Puesto que no se disponen datos de 'Dato Cualitativo' no se habrá de tener en cuenta esta variable, y para aquellos registros que no tienen información en en 'Dato Cuantitativo' se procede a usar la funcion `fillna` para incorporar ceros en lugar de nulos. Con esta política, es posible obtener una completitud del 100% en la fuente de datos a trabajar.A sí mismo al inspeccionar con el comando `externa.duplicated().any()` se encuentra que la base de datos se encuentra libre de valores duplicados que puedan interferir en el análisis.

* Estadísticas descriptivas y gráficas

A continuación se muestran algunas estadísticas descriptivas de los datos de los que se dispone en el dataset de la fuente externa.

*Variables Categóricas*
| Medida | Departamento | Entidad | Dimensión | Subcategoría           | Indicador                                | Fuente | Unidad de Medida                                |
| ------ | ------------ | ------- | --------- | ---------------------- | ---------------------------------------- | ------ | ----------------------------------------------- |
| count  | 18276        | 18276   | 18276     | 18276                  | 18276                                    | 18276  | 18276                                           |
| unique | 34           | 1044    | 1         | 5                      | 19                                       | 3      | 3                                               |
| top    | Antioquia    | Arauca  | Pobreza   | Indicadores de pobreza | Índice de pobreza multidimensional - IPM | DANE   | Porcentaje (el valor está multiplicado por 100) |
| freq   | 1569         | 199     | 18276     | 15204                  | 2235                                     | 9534   | 11663                                           |

Las variables de tipo `String` reportan la cantidad de datos mostrada anteriormente en el análisis de completitud, así mismo muestran cuál es la Moda de los registros y la frecuencia de aparición.

*Variables Numéricas*

| Medida | Código Departamento | Código Entidad | Dato Numérico | Dato Cualitativo | Año      | Mes      |
| ------ | ------------------- | -------------- | ------------- | ---------------- | -------- | -------- |
| count  | 18276.00            | 18276.00       | 16526.00      | 0.0              | 18276.00 | 18276.00 |
| mean   | 42.06               | 42349.03       | 30.69         | NaN              | 2013.64  | 11.99    |
| std    | 28.40               | 28343.03       | 27.27         | NaN              | 5.41     | 0.09     |
| min    | 1.00                | 1001.00        | 0.00          | NaN              | 2002.00  | 11.00    |
| 25%    | 17.00               | 17000.75       | 6.38          | NaN              | 2010.00  | 12.00    |
| 50%    | 41.00               | 41026.00       | 23.50         | NaN              | 2017.00  | 12.00    |
| 75%    | 68.00               | 68324.00       | 49.57         | NaN              | 2018.00  | 12.00    |
| max    | 99.00               | 99773.00       | 100.00        | NaN              | 2018.00  | 12.00    |

Algunos histogramas y diagramas de correlación que permiten comparar los datos de las variables se muestran a continuación.
Figura. Pairplot de variables numéricas del set de datos externos

![pairplot](https://github.com/franciscomartino/archivos/blob/main/pairplot.png)

La mayoría de los datos son categóricos a excepción de la variable 'Dato Numérico' que es de interés para las dimensiones futuras del modelado de datos. En la gráfica es posible ver que la interacción entre los 'features' es independiente.

**Script asociado al Perfilamiento mostrado**

[Script Perfilamiento](https://github.com/franciscomartino/archivos/blob/main/Script_Perfilamiento.ipynb)

# Entregable2. Modelo dimensional y proceso ETL

## Parte1

**Modelo Dimensional incluyendo nueva fuente de datos**

![Diagrama Modelo Dimensional](https://github.com/franciscomartino/archivos/blob/main/Grupo2Final%20-%20Modelo%20Dimensional.jpeg)

**Descripción**
Hemos agregado 2 nuevas dimensiones y 1 tabla de hechos para modelar la información de los indicadores de pobreza:
1. Dimensión GeografiaFecha: que incluye los datos de cada municipio por cada mes, se compone de la relación de las dos dimensiones ya existentes: Geogragia y Fecha.
2. Indicador de Pobreza: contiene los datos de todos los indicadores relacionados a la Pobreza que nos proporciona DANE y DNP
3. Tabla de Hechos HechoIndicadorPobreza que se alimenta a partir de las 2 dimensiones nuevas y que contiene el valor del dato del indicador de pobreza asociado para el año mes y el municipio en cuestión.


**Script de Creación de Nuevas Tablas**

[Creación de Nuevas Tablas](https://github.com/franciscomartino/archivos/blob/main/Grupo2Final%20-%20Creacion%20de%20Tablas%20Nuevas%20Fuentes.sql)

## Parte2

**Código del Proceso ETL**

[Script ETL](https://github.com/franciscomartino/archivos/blob/main/Proceso_ETL_FuentesExternas.ipynb)

## Parte3

# Resultados Base de Datos Entregable 2 Parte 3

La base de datos creada se encuentra ubicada en el archivo `Grupo2.bak` con la cuál es posible replicarla en una instancia de MS SQL Server.

## Imágenes de datos cargados en las tablas

![Tabla Aeropuerto](https://github.com/franciscomartino/archivos/blob/main/Tabla_Aeropuerto.png)

![Tabla Caracteristicas](https://github.com/franciscomartino/archivos/blob/main/Tabla_Caracteristicas.png)

![Tabla Categoria](https://github.com/franciscomartino/archivos/blob/main/Tabla_Categoria.png)

![Tabla Geografia](https://github.com/franciscomartino/archivos/blob/main/Tabla_Geografia.png)

![Tabla Hecho Indicador Pobreza](https://github.com/franciscomartino/archivos/blob/main/Tabla_HechoIndicador_Pobreza.png)

![Tabla Hecho Vuelo](https://github.com/franciscomartino/archivos/blob/main/Tabla_HechoVuelo.png)

![Tabla Indicador Pobreza](https://github.com/franciscomartino/archivos/blob/main/Tabla_Indicador_Pobreza.png)


## Resumen de las tablas en el esquema de BD
| Tabla                 | Filas | Columnas | Tipo            |
| --------------------- | ----- | -------- | --------------- |
| Aeropuerto            | 863   | 23       | Dimensión       |
| Características       | 384   | 5        | Dimensión       |
| Categoria             | 4     | 2        | Dimensión       |
| CentroPoblado         | 7879  | 2        | Dimensión       |
| Fecha                 | 84    | 3        | Dimensión       |
| Geografía             | 145   | 5        | Dimensión       |
| GeografíaFecha        | 140   | 3        | Dimensión       |
| IndicadorPobreza      | 3     | 2        | Tabla de Hechos |
| HechoCobertura        | 7879  | 6        | Tabla de Hechos |
| HechoIndicadorPobreza | 420   | 4        | Tabla de Hechos |
| HechoVuelo            | 82559 | 10       | Tabla de Hechos |


# Entregable3. Documentación de nuevos análisis

## Parte1

**Documentación de los análisis propuestos**

[Análisis Propuestos](https://github.com/franciscomartino/archivos/blob/main/Grupo2Final%20-%20An%C3%A1lisis%20Propuestos%20a%20partir%20de%20las%20nuevas%20fuentes%20de%20datos.pdf)

**Desarrollo de Análisis en Cubos OLAP**

[Análisis OLAP](https://github.com/franciscomartino/archivos/blob/main/Grupo2Final%20-An%C3%A1lisis%20Nuevas%20Fuentes.xlsx)

## Parte2

**Publicación en Padlet (Propuestas de Proyecto Grupo C - Grupo 2)**

[Padlet](https://uniandes.padlet.org/miadvirtualmde/ra9u17mr6swgm3qv)

**Imagen de Publicación**

![Padlet](https://github.com/franciscomartino/archivos/blob/main/Grupo2Final%20-%20Padlet%20Tarea%201.JPG)
