**Integrantes:** 
* Francisco Martino Gonzalez
* David Romero Acosta
* Edgar Sneyder García Morantes

# Entregable 1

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



# Entregable 2

# Entregable 3

# Entregable 4

# Entregable 5