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

## Parte3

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
