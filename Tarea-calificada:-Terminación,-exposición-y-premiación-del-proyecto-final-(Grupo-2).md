**Integrantes:** 
* Francisco Martino Gonzalez
* David Romero Acosta
* Edgar Sneyder García Morantes

# Entregable 1: Modelo Dimensional Definitivo

**Modelo Dimensional incluyendo nueva fuente de datos**

![Diagrama Modelo Dimensional](https://github.com/franciscomartino/archivos/blob/main/Grupo2Final%20-%20Modelo%20Dimensional.jpeg)

**Descripción**
Hemos agregado 2 nuevas dimensiones y 1 tabla de hechos para modelar la información de los indicadores de pobreza:
1. Dimensión GeografiaFecha: que incluye los datos de cada municipio por cada mes, se compone de la relación de las dos dimensiones ya existentes: Geogragia y Fecha.
2. Indicador de Pobreza: contiene los datos de todos los indicadores relacionados a la Pobreza que nos proporciona DANE y DNP
3. Tabla de Hechos HechoIndicadorPobreza que se alimenta a partir de las 2 dimensiones nuevas y que contiene el valor del dato del indicador de pobreza asociado para el año mes y el municipio en cuestión.


**Script de Creación de Tablas**

[Script Creación de Tablas ](https://github.com/franciscomartino/archivos/blob/main/Grupo2Final%20-%20Creacion%20de%20Tablas%20Final.sql)

**Código del Proceso ETL**

[Script ETL](https://github.com/franciscomartino/archivos/blob/main/Proceso_ETL_FuentesExternas.ipynb)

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



# Entregable 2: Análisis Desarrollados

**Matriz de Análisis Propuestos**

[Matriz de análisis propuestos](https://github.com/franciscomartino/archivos/blob/main/AnalisisFinal%20-%20Matriz.pdf)

**Análisis 1: Tablero de Control**

**Descripción**

Este tablero consta de 7 análisis entre los que se encuentran: • Llenado de pasajeros vs capacidad ofrecida y su comportamiento en el tiempo • Ocupación de carga vs la carga ofrecida y su comportamiento en el tiempo • La cantidad de vuelos realizados y su comportamiento en el tiempo • La cantidad de vuelos por departamento • La distribución de vuelos por tipo de uso que se le da al aeropuerto • La cantidad de vuelos por tipo de vuelo (Chárter, Regular, Taxi o Adicionales) • Y la cantidad de vuelos por mes en el tiempo


**Imagen del análisis**

![Tablero de Control](https://github.com/franciscomartino/archivos/blob/main/AnalisisFinal%20-%20Tablero%20de%20Control.JPG)

**Archivo del análisis**

[Tablero de Control](https://github.com/franciscomartino/archivos/blob/main/AnalisisFinal%20-%20Tablero%20de%20Control.pbix)

**Análisis 2: OLAP Historia**

**Descripción**

En este análisis se puede observar tanto el resumen como la evolución por año de las sillas ofrecidas, los pasajeros abordo, la carga ofrecida y la carga abordo para los vuelos entre los aeropuertos de Colombia. Asimismo, se puede analizar el nivel de desaprovechamiento que existe entre la oferta y la demanda de sillas. Todo lo anterior se puede filtrar por aeropuerto origen, destino, tipo de vuelo, tráfico, empresa.

**Imagen del análisis**

![OLAP Historia](https://github.com/franciscomartino/archivos/blob/main/AnalisisFinal%20-%20OLAP%20Historia.JPG)

**Creación del Cubo OLAP (Es válido también para el tercer análisis)**

[Cubo](https://github.com/franciscomartino/archivos/blob/main/AnalisisFinal%20-%20Cubo.pdf)

**Archivo del análisis**

[OLAP Historia](https://github.com/franciscomartino/archivos/blob/main/AnalisisFinal%20-%20OLAP%20Historia.xlsx)

**Análisis 3: OLAP Nueva Fuente**

**Descripción**

Este análisis nos ayuda a entender si existe cierta relación entre la evolución del indicador “Incidencia de la pobreza monetaria” vs la evolución del transporte de pasajeros a través de vuelos; ambas evoluciones expresadas en el CAGR desde el año 2010 hasta el año 2016 y comparada para cada departamento de Colombia.


**Imagen del análisis**

![OLAP Nueva Fuente](https://github.com/franciscomartino/archivos/blob/main/AnalisisFinal%20-%20OLAP%20Nuevas%20Fuentes.JPG)

**Archivo del análisis**

[OLAP Nueva Fuente](https://github.com/franciscomartino/archivos/blob/main/AnalisisFinal%20-%20OLAP%20Nuevas%20Fuentes.xlsx)


# Entregable 3: Arquitectura y Metodología Propuestas

**Arquitectura**

Para la realización del trabajo proponemos el siguiente diagrama de arquitectura de componentes:

![Arquitectura](https://github.com/franciscomartino/archivos/blob/main/TrabajoFinal%20-%20Arquitectura.jpg)

**Metodología**

Planteamos la siguiente metodología para las entregas del proyecto:

[Metodología](https://github.com/franciscomartino/archivos/blob/main/Metodolog%C3%ADa%20Propuesta.pdf)

# Entregable 4: Video a Junta Directiva

**Enlace del video**

[Video](https://youtu.be/--YfAuUfbZI)

**Publicación en Padlet**

[Padlet](https://uniandes.padlet.org/miadvirtualmde/ra9u17mr6swgm3qv)

**Imagen Padlet**

[Padlet Final](https://github.com/franciscomartino/archivos/blob/main/Padlet%20Final.JPG)

# Entregable 5: Evaluación del video de otro grupo

**Documento de Evaluación por Pares**

[Evaluación por Pares al Grupo 21](https://github.com/franciscomartino/archivos/blob/main/Evaluaci%C3%B3n%20por%20Pares%20-%20Trabajo%20Final.pdf)

**Evidencia en el Padlet**

[Link al Padlet](https://uniandes.padlet.org/miadvirtualmde/ra9u17mr6swgm3qv)

**Imagen del Padlet**

![Padlet](https://github.com/franciscomartino/archivos/blob/main/Evaluaci%C3%B3n%20por%20Pares%20-%20Padlet.JPG)

