# 1. Introducción 
El presente trabajo académico, contiene una aplicación de IA que utiliza librerías de software libre a través de herramientas colaborativas, utiliza técnicas para la recolección, depuración, análisis y visualización de datos.  

El desarrollo del trabajo se centra en el consumo de dos datasets de orígenes distintos: el primero es un archivo en formato CSV con información de mediciones climáticas y la otra fuente es una base de datos SQLITE que contiene mediciones del suelo. La lectura y manejo inicial de estos conjuntos de datos se hará a través de la librería Pandas, ideal por su eficiencia en la estructuración y manipulación de datos. Cabe mencionar que los datasets son tratados para fines educativos y pertenecen a tres regiones, costa, sierra y oriente.  

La fase de análisis culminará en la generación de varios gráficos para visualizar resultados como soporte para la toma de decisiones en el tema central, los mismos serán creados utilizando librerías especializadas como Matplotlib, Bokeh y PyWalker. Todo el desarrollo del trabajo, desde la ingesta hasta la visualización, se llevará a cabo dentro de la plataforma JupyterLab (entorno local), facilitando un entorno interactivo para la exploración y desarrollo. 
   
---

# 2. Marco teórico de las tecnologías
## Librerías usadas
### Pandas
Es una librería de código abierto que proporciona estructuras de datos y herramientas de análisis de datos de alto rendimiento
#### Características principales:
- Posee una sintaxis intuitiva y fácil de aprender, lo que permite a los usuarios manipular y analizar datos rápidamente.
- Está optimizado para manejar grandes volúmenes de datos de manera eficiente, lo que lo hace ideal para proyectos de análisis de datos a gran escala.
- Cuenta con documentación detallada y una gran comunidad de usuarios, lo que proporciona abundantes recursos y soporte para resolver problemas y aprender nuevas técnicas.
- GitHub - Pandas: El repositorio oficial de Pandas en GitHub es donde se desarrolla la librería. Aquí puedes encontrar el código fuente, reportar problemas y contribuir al desarrollo.
#### Usos comunes:
-	Limpieza y transformación de datos para análisis.
-	Estadísticas descriptivas y visualización de datos.
---
### SQLITE
Es una biblioteca de base de datos SQL embebida, ligera y autónoma que permite almacenar y gestionar datos de manera eficiente sin necesidad de un servidor externo. Es muy popular en aplicaciones de escritorio, móviles (Android/iOS) y sistemas embebidos debido a su bajo consumo de recursos.
#### Características principales:
- Sin servidor: Los datos se guardan en un solo archivo (.db o .sqlite).
- Multiplataforma: Compatible con Windows, Linux, macOS, Android, iOS, etc.
- Soporte SQL completo: Incluye transacciones, triggers, vistas y JOINS.
- Lenguajes soportados: Python, C/C++, Java, JavaScript (Node.js), PHP, etc.
- Licencia pública: Libre de uso incluso en proyectos comerciales.
---
### Matplotlib
Es una biblioteca de visualización de datos en Python, diseñada para crear gráficos estáticos, animados e interactivos de alta calidad.
#### Características principales:
- Matplotlib está diseñado para ser intuitivo y flexible, lo que lo hace ideal tanto para principiantes como para usuarios avanzados.
- Sintaxis clara y minimalista.
- No requiere configuración compleja para gráficos básicos.
- Ideal para prototipado rápido.
- Matplotlib cuenta con una documentación detallada y bien organizada, que incluye tutoriales, ejemplos y referencias de API.
- Tiene una gran comunidad de usuarios y contribuidores, lo que facilita encontrar soluciones a problemas comunes.
- Stack Overflow: Más de 300,000 preguntas etiquetadas con matplotlib.
- GitHub: Repositorio oficial con issues y discusiones: matplotlib/matplotlib.
- Foros y Redes: Subreddits como r/Python y grupos de Discord
---
### Bokeh
Es una biblioteca de visualización interactiva en Python diseñada para crear gráficos atractivos y altamente interactivos que pueden ser mostrados en los navegadores web.
#### Características principales:
- Es una de las bibliotecas más potentes para visualización interactiva en Python, especialmente diseñada para la web
- Permite crear gráficos interactivos con pocas líneas de código.
- Se pueden añadir sliders, botones y menús desplegables con facilidad. 
- Funciona directamente con DataFrames
- Tiene una documentación clara y bien organizada, con ejemplos prácticos y tutoriales paso a paso.
- En Stack Overflow más de 15,000 preguntas etiquetadas con bokeh.
- En GitHub cuenta con repositorio oficial con contribuciones activas (bokeh/bokeh).
- Comunidades dedicadas a visualización en Python.
#### Usos comunes:
-	Dashboards Web: Monitoreo de datos en tiempo real
-	Exploración de Datos: Filtrado interactivo con widgets 
-	Aplicaciones Científicas: Visualización de simulaciones o modelos 3D.
-	Informes Empresariales: Gráficos incrustados en páginas web o aplicaciones internas.
---
### PyWalker
Es una biblioteca de Python diseñada para simplificar el análisis exploratorio de datos (EDA) mediante una interfaz interactiva similar a Tableau. Se integra con populares herramientas como Pandas y Jupyter Notebook, permitiendo la generación de visualizaciones dinámicas (gráficos, tablas, dashboards) con arrastrar y soltar (drag-and-drop), sin la necesidad de escribir código complejo.
#### Características principales:
-	Interfaz intuitiva: Panel lateral interactivo para seleccionar variables, tipos de gráficos y filtros.
-	Soporte para DataFrames: Funciona directamente con Pandas, Polars o conexiones a bases de datos (SQL).
-	Visualizaciones personalizables: Histogramas, dispersión, mapas de calor, opciones muy variadas.
-	Integración con Jupyter: Ideal para entornos de notebooks (Colab, Jupyter Lab).
---
# 3. Descripción del dataset usado
El dataset utilizado se obtuvo de la siguiente API: https://open-meteo.com/en/docs, esta URI nos permite consultar información meteorológica de cualquier parte del mundo indicando las coordenadas, dicha consulta se exportó como un archivo .csv “DS_Mediciones_Clima.csv”, el sitio Open-Meteo ofrece acceso a una gran cantidad de información, basándose en conjuntos de datos de reanálisis. Este análisis combina observaciones de diferentes fuentes como estaciones meteorológicas, aviones, boyas, radares, satélites y utilizan modelos matemáticos para estimar valores donde faltan datos, permitiendo así obtener información detallada incluso en lugares sin estaciones cercanas, como áreas rurales o el océano.  

El dataset generado posee 11794 registros por 12 columnas de datos que contienen 2 mediciones diarias (00:00 & 12:00) entre el 1 de enero del 2021 hasta el 19 de mayo de 2025, que se detalla a continuación:

**<center>DICCIONARIO DE DATOS DEL ARCHIVO “DS_Mediciones_Clima.csv” </center>**

|    Nombre Columna    | Tipo de dato |                                               Descripción                                               |
|----------------------|:------------:|---------------------------------------------------------------------------------------------------------|
| id                   |      int     | Número secuencial.                                                                                      |
| region               |     text     | Identificación de las tres regiones usadas                                                              |
| fecha                |     date     | Fecha de la medición.                                                                                   |
| hora                 |     date     | Hora de la medición.                                                                                    |
| es_dia               |      int     | Indicador si es de día o noche.                                                                         |
| temperatura_2m       |     float    | Medición en grados celsius del aire a 2 metros de altura.                                               |
| lluvia_mm            |     float    | Medición en milimetros                                                                                  |
| humedad_relativa_2m  |     float    | Porcentaje de vapor de agua en el aire                                                                  |
| temperatura_aparente |     float    | Temperatura que el cuerpo humano percibe combinando la temperatura real del aire y la humedad relativa. |
| radiacion_directa    |     float    | Vatios por metro cuadrado (W/m²)                                                                        |
| cod_clima            |      int     | Código normalizado de diferentes estados del clima                                                      |
| presion_msl          |     float    | Presión a nivel del mar en hectopascales                                                                |

  
  
**<center>COORDENADAS DE LAS MEDICIONES </center>**

|    Latitud         | Longitud           | Elevación (metros) |  Descripción  |
|:------------------:|:------------------:|:------------------:|---------------|
| -12.302.285        | -78.208.374        | 3050.0             |    Sierra     |
| -2.003.515         | -7.996.817         | 0.0                |    Costa      |
| -2.36              | -75.83             | 1119.0             |    Oriente    |

---
# 4. Descripción de los pasos realizados en el proyecto
## Creación de la tabla en SQLite
Dentro de un notebook de jupyter lab importamos el archivo csv de mediciones del suelo a una base de datos sqlite con el siguiente código:

```python
#Paso 1: Importar las librerías necesarias
import pandas as pd
import sqlite3
import os

# Paso 2: Ruta del archivo CSV
csv_file_path = 'DS_Mediciones_Suelo.csv'

# Paso 3: Cargar el CSV en un DataFrame
df = pd.read_csv(csv_file_path, sep=';')

# Paso 4: Para conectar o crear la base de datos SQLite
db_path = 'BD_Mediciones_suelo.sqlite'
conn = sqlite3.connect(db_path)
cursor = conn.cursor()

# Paso 5: Dar nombre a la tabla a crear
nombre_tabla = 'Mediciones_suelo'

# Paso 6: Migrar los datos del DataFrame a SQLite
df.to_sql(nombre_tabla, conn, if_exists='replace', index=False)

# Paso 7: Para verificar los datos de la table (solo los 5 primeros registros)
consulta = pd.read_sql_query(f"SELECT * FROM {nombre_tabla} LIMIT 5", conn)
display(consulta)

# Paso 8: Cerrar la conexión a la base
conn.close()

```
El archivo 'DS_Mediciones_Suelo.csv', támbien fue generado desde la API mencionada anteriormente, esta base de datos 'BD_Mediciones_suelo.sqlite' contiene una tabla  'Mediciones_suelo', con 11794 registros y 6 columnas que son, :

**<center>DICCIONARIO DE DATOS DE LA TABLA 'Mediciones_suelo' </center>**

|    Nombre Columna    | Tipo de dato |                    Descripción                     |
|----------------------|:------------:|----------------------------------------------------|
| id                   |      int     | Número secuencial.                                 |
| velocidad_viento_10m |     float    | Velocidad del viento a 10m de altura en Km/h       |
| presion_superficie   |     float    | Presion del aire en la superficie                  |
| temp_suelo_7cm       |     float    | Temperatura del suelo a 7cm de profundidad         |
| humedad_suelo_7cm    |     float    | Cantidad de agua en el suelo a 7cm de profundidad  |
| temp_suelo_250cm     |     float    | Temperatura del suelo a 250cm de profundidad       |

## Codificación del archivo MainNotebook.ipynb

- Importación de librerias

```python
import pandas as pd
import sqlite3
import pygwalker as pyg
import matplotlib.pyplot as plt
from bokeh.layouts import gridplot
from bokeh.plotting import figure, show, output_notebook
from bokeh.models import ColumnDataSource, DateRangeSlider, Select, HoverTool, Panel, Tabs, TabPanel, LinearColorMapper
from bokeh.layouts import column, row
from bokeh.palettes import Category10, Spectral4, Viridis256
from bokeh.transform import factor_cmap
```
- Lectura de datos desde un archivo csv hacia un dataframe 'mediciones'
```python
mediciones = pd.read_csv("Data/DS_Mediciones_Clima.csv", sep=";")
```
- Conexión a la base de datos una base de datos SQLite
```python
conn = sqlite3.connect("Base/BD_Mediciones_suelo.sqlite")
```
- Consulta sql a la tabla 'Mediciones_suelo' y el resultado se almacena en un dataframe 'suelo'
```python
suelo = pd.read_sql("SELECT * FROM Mediciones_suelo", con=conn)
```
- Unión de los dos Dataframes 'mediciones' y 'suelo', columna en común 'id'
```python
unificado = pd.merge(mediciones, suelo, on='id')
```
## 4.1 Descripción de las visualizaciones generadas
  
![](https://github.com/mrcueva7/Trabajo_Final_HIA/blob/main/img/pgwalker.png)  
Variación de la temperatura del suelo a una altura de 250 cm por región.  
  
![](https://github.com/mrcueva7/Trabajo_Final_HIA/blob/main/img/pgwalker2.png)  
Variación de la temperatura del suelo a una altura de 250 cm por región.  
  
![](https://github.com/mrcueva7/Trabajo_Final_HIA/blob/main/img/matplot.png)  
Relación entre la temperatura y la lluvia, a mayor temperatura, menos lluvia.  
  
![](https://github.com/mrcueva7/Trabajo_Final_HIA/blob/main/img/matplot2.png)  
Clasificación de la temperatura por región del país.  
  
![](https://github.com/mrcueva7/Trabajo_Final_HIA/blob/main/img/matplot3.png)  
En estos gráficos muestran un histograma por cada columna del dataframe para verificar el sesgo de información por cada dato.  
  
![](https://github.com/mrcueva7/Trabajo_Final_HIA/blob/main/img/Boken1.png)  
En este gráfico de dispersión muestra la relación entre la cantidad de lluvia y la temperatura a 2m.  
  
![](https://github.com/mrcueva7/Trabajo_Final_HIA/blob/main/img/Boken2.png)  
En este gráfico de dispersión visualiza ciertos rangos de temperatura en los que hay una mayor concentración de radiación  
  
![](https://github.com/mrcueva7/Trabajo_Final_HIA/blob/main/img/Boken3.png)  
De los 11K registros que existe, este grafico muestra el 20% de la data para ver la relación que tiene la humedad relativa vs la humedad del suelo.  
  
![](https://github.com/mrcueva7/Trabajo_Final_HIA/blob/main/img/Boken4.png)  
Tenemos un gráfico interactivo donde podemos apreciar la concentración de datos con las variables (Temperatura Suelo 7 cm, Humedad Suelo 7 cm, Velocidad Viento 10m, Presión Superficie). 
  
---
# 5. Conclusiones
Es indispensable partir de una dataset con información limpia para que no generen problemas al momento de tratar,  analizar y graficar la data.  
Al momento de experimentar con la librería de boken es importante tener en cuenta que trabaja con datos enteros o decimales no con cadenas de string y depende de varias librerías adicional para su correcto funcionamiento.  
La integración del SQLite con Python es bastante directa lo cual permite trabajar de manera mas sencilla con la base de datos.

---
# 6. Bibliografía

> Mucci, T., & Finio, M. (8 de abril de 2025). __*Casos de uso de la IA generativa. Casos de Uso Pandas.*__  
        https://www.ibm.com/mx-es/think/topics/generative-ai-use-cases  
 DataScientest. (30 de octubre de 2023). __*Pandas : La biblioteca de Python dedicada a la Data Science.*__  
 https://datascientest.com/es/pandas-python  
 EBIS Business Techschool. (12 de agosto de 2024). __*Pandas en Python: Qué es y Cómo Instalarlo (Guía 2025). EBIS Education.*__  
 https://www.ebiseducation.com/pandas-en-python-que-es-y-como-instalarlo-guiaScikit-learn  
 SQLite Home page, (s. f.), __*What Is SQLite?*__   
 https://www.sqlite.org/  
SQLite: Documentation. (s. f.), __*SQLite Source Repository*__  
https://www.sqlite.org/src/doc/trunk/README.md  
Anthony_Manotoa. (27 de febrero de 2025), __*Qué es y cómo usar Matplotlib: la guía definitiva (instalación y uso).*__  
https://platzi.com. https://platzi.com/blog/matplotlib/
