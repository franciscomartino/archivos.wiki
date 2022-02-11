# Documentación del Modelado

## 1.	Variables de Base de Datos Original

| Variable | Tipo | Descripción 
| ---------| -----| -----------
| Timestamp | Fecha y Hora | Fecha y Hora del llenado del formulario
| How old are you? | Texto | Rangos de edad de la persona que llenó el formulario
| Industry | Texto | Industria en la que trabaja la persona que llenó el formulario
| Job title | Texto | Título de Trabajo o Rol que desempeña la persona que llenó el formulario
| Additional context on job title | Texto | Detalles adicionales (opcionales) del trabajo o rol que desempeña la persona que llenó el formulario
| Annual salary | Número | Ingresos anualizados que tiene la persona que llenó el formulario
| Other monetary comp | Número | Ingresos adicionales al ingreso anual que genera la persona que llenó el formulario (pr ejemplo: bonos)
| Currency | Texto | Moneda en la que genera los ingresos la persona que llenó el formulario (es una lista de opciones)
| Currency - other | Texto | Moneda en la que genera los ingresos la persona que llenó el formulario, si es que su opción no se encuentra en la lista anterior
| Additional context on income | Texto | Detalles adicionales (opcionales) sobre los ingresos generados por la persona que llenó el formulario
| Country | Geográfica - País | País en donde trabaja la persona que llenó el formulario
| State | Texto | Si la persona trabaja en USA, se refiere al estado donde trabaja la persona que llenó el formulario
| City | Geográfica - Ciudad | Ciudad en donde trabaja la persona que llenó el formulario
| Overall years of professional experience | Texto | Rangos de años totales de experiencia laboral de la persona que llenó el formulario
| Years of experience in field | Texto | Rangos de años  de experiencia laboral, en su campo de trabajo, de la persona que llenó el formulario
| Highest level of education completed | Texto | Nivel máximo de educación alcanzado por la persona que llenó el formulario
| Gender | Texto | Género de la persona que llenó el formulario
| Race | Texto | Raza/Etnia de la persona que llenó el formulario


## 2. Variables Adicionales luego del Modelado

| Variable | Tipo | Descripción 
| ---------| -----| -----------
| City_cleaned | Geográfica - Ciudad | Ciudad en donde trabaja la persona que llenó el formulario luego de ser limpiada y filtrada
| compensaciones | Número | Ingresos adicionales al ingreso anual que genera la persona que llenó el formulario (pr ejemplo: bonos) convertidos a Pesos Colombianos
| Country_cleaned | Geográfica - País | País en donde trabaja la persona que llenó el formulario luego de ser limpiado y filtrado
| salario_anual | Número | Ingresos anualizados que tiene la persona que llenó el formulario convertidos a Pesos Colombianos
| salario_total | Número | Suma de los ingresos anuales y compensaciones en Pesos Colombianos

## 3. Paso a paso para actualizar y modelar los datos

* Limpieza del campo País (Country):

1. Primero en Excel se analiza la totalidad de valores que tiene el campo Country y se ordena de mayor a menor según la cantidad de respuestas

2. Como se observa, el país con más valores es Estados Unidos, por lo tanto, se copia todos los valores que hacen referencia a USA.

3. El paso anterior se repite para los países con más valores asociados: Reino Unido, Canadá, Países Bajos, Nueva Zelanda.

4. Al resto de países se les asigna el valor en minúsculas y sin espacio

5. Finalmente se crea el campo nuevo “Country_cleaned” según el siguiente código:

```python
CASE
  WHEN TRIM(LOWER(Country)) IN ( "united states", "usa", "us", "united states ", "u.s.", "usa ", "united states of america", " us", "america", "u.s.a.", "united states of america ", "us ", "u.s", "united state", "u.s. ", "unites states", "california ", "united stated", "u.s.a", "the united states", "united sates", "u. s. ", "united state of america", "unites states ", "unitedstates", "u. s.", "united statea", "isa", "united stares", "the us", "unite states", "i.s.", "united sates of america", "usa tomorrow ", "united states- puerto rico", "usa, but for foreign gov't", "united stares ", "ua", "united sttes", " united states", "is", "united stattes", "unitef stated", "unted states", "for the united states government, but posted overseas", "u.s>", "united statees", "united states is america", "united states of american ", "united statew", "united status", "uniyed states", "u.sa", "uniited states", "united  states", " u.s.", "united stateds", "united states (i work from home and my clients are all over the us/canada/pr", "united states of american", "united states of americas", "united statss", "united statues", "united statws", "u.s.a. ", "uniteed states", "uniter statez", "u. s ", "unitied states", "uniyes states", "untied states", "u.a.", "us govt employee overseas, country withheld", "usa (company is based in a us territory, i work remote)", "usa-- virgin islands", "usaa", "united statesp", "united y", "uss", "us of a", "u.s.a ", "usab", "usat", "usd", "us", "usa tomorrow" ) THEN "USA"
  WHEN TRIM(LOWER(Country)) IN ( "uk", "united kingdom", "ireland", "ireland ", "united kingdom ", "uk ", "britain ", "u.k. ", "england, uk", "wales", "great britain ", "u.k.", "united kingdom (england)", "england", "england ", "england, gb", "england, uk.", "england, united kingdom", "england, united kingdom ", "great britain", "england/uk", "englang", "northern ireland", "northern ireland ", "northern ireland, united kingdom", "scotland", "scotland ", "scotland, uk", "u.k", "u.k. (northern england)", "uk (england)", "uk (northern ireland)", "uk for u.s. company", "uk, but for globally fully remote company", "united kindom", "united kingdom.", "united kingdomk", "unites kingdom ", "wales (uk)", "wales (united kingdom)", "wales, uk" ) THEN "UK"
  WHEN TRIM(LOWER(Country)) IN ( "can", "canad", "canada", "canada ", "canada and usa", "canada, ottawa, ontario", "canadã¡", "canadw", "canda", "csnada", "canadá" ) THEN "Canada"
  WHEN TRIM(LOWER(Country)) IN ( "nederland", "netherlands", "netherlands ", "the netherlands", "the netherlands " ) THEN "Netherlands"
  WHEN TRIM(LOWER(Country)) IN ( " new zealand", "new zealand", "new zealand ", "new zealand aotearoa", "nz" ) THEN "New Zealand"
  ELSE TRIM(LOWER(Country))
END
```

* Limpieza del campo Ciudad (City):

1. Por la cantidad de valores que tiene el excel, el proceso manual de revisar (como en el caso de países) se vuelve tedioso, por lo que simplificaremos uniendo los valores quitando espacios y transformando a minúsculas con el siguiente código (creando un nuevo campo llamado City_cleaned):

```python
TRIM(LOWER(City))
```

* Creación de campos nuevos (salario_anual, compensaciones y salario_total)

Utilicé el siguiente código:

Para el campo salario_anual:

```python
CASE
  WHEN Currency = "USD" THEN Annual salary * 3956.54
  WHEN Currency = "CAD" THEN Annual salary * 3101.64
  WHEN Currency = "GBP" THEN Annual salary * 5356.28
  WHEN Currency = "EUR" THEN Annual salary * 4529.90
  WHEN Currency = "AUD/NZD" THEN Annual salary * 2797.49
  WHEN Currency = "Other" AND Currency - other = "USD" THEN Annual salary * 3956.54
  ELSE Annual salary
END
```

Para el campo compensaciones:

```python
CASE
  WHEN Currency = "USD" THEN Other monetary comp * 3956.54
  WHEN Currency = "CAD" THEN Other monetary comp * 3101.64
  WHEN Currency = "GBP" THEN Other monetary comp * 5356.28
  WHEN Currency = "EUR" THEN Other monetary comp * 4529.90
  WHEN Currency = "AUD/NZD" THEN Other monetary comp * 2797.49
  WHEN Currency = "Other" AND Currency - other = "USD" THEN Other monetary comp * 3956.54
  ELSE Other monetary comp
END
```

Para el campo salario_total:

```python
salario_anual+compensaciones
```
