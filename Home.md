# Welcome to the Wiki

En este repositorio se han almacenado scripts y ficheros para realizar la prágica 1 (web scrapping) de la asignatura Tipología y ciclo de vida de los datos de la Universitat Oberta de Catalunya (UOC).

El equipo que ha realizado el análisis y extracción de los datos está compuesto por:
- Aleix Cortina
- Kilian Cañizares

## Descripción de los ficheros

Los ficheros que contiene el directorio [data](https://github.com/shiny-data-scientist/webscrap_pract_1/tree/master/data) contiene los siguientes conjuntos de datos:

 - [air_contamination.csv](https://github.com/shiny-data-scientist/webscrap_pract_1/blob/master/data/air_contamination.csv)

    Este fichero contiene 9 atributos:
     - timestamp: Fecha en formato yyyy/mm/dd
     - ca: Comunidad autónoma
     - ciudad: Ciudad (la ciudad más poblada de la comunidad autónoma)
     - pm10: Valor AQI del material particulado menor de 10 micrómetros.
     - pm10_level: Valor categórico que indica cómo es la calidad del aire en referencia al valor de PM10 según AQI.
     - o3: Valor AQI del Ozono.
     - o3_level: Valor categórico que indica cómo es la calidad del aire en referencia al valor de O3 según AQI.
     - no2: Valor AQI del Dióxido de Nitrógeno.
     - no2_level: Valor categórico que indica cómo es la calidad del aire en referencia al valor de NO2según AQI.

    Para más información del cálculo de los datos extraídos y el criterio seguido para los niveles consultar la siguiente [página](https://waqi.info).

 - [casos_covid19.csv](https://github.com/shiny-data-scientist/webscrap_pract_1/blob/master/data/casos_covid19.csv)

    Este fichero contiene 4 atributos:
     - comunidad: Comunidad autónoma. 
     - casos: Casos notificados por las Comunidades Autónomas al Ministerio de Sanidad.
     - casos_notificados: Casos notificados a la RENAVE (Red Nacional de Vigilancia Epidemiológica) a través de la plataforma SiVIES.
     - datetime: Fecha en formato yyyy/mm/dd
   
    Para más información de estos datos consultar la [página](https://www.isciii.es/).

Puede encontrar los ficheros en [Zenodo](http://doi.org/10.5281/zenodo.3749290)

## Estructura del repositorio

El fichero con el PDF que contiene las respuestas se encuentra en el siguiente [directorio](https://github.com/shiny-data-scientist/webscrap_pract_1/tree/master/pdf_respuestas).

Para consultar la estructura del repositorio y cómo instalar el entorno requerido para ejecutar los scripts consulte el [README](https://github.com/shiny-data-scientist/webscrap_pract_1#readme).

 


