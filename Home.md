# 1. Descripción del Dataset

El conjunto de datos objeto de análisis se ha obtenido a partir [Titanic](https://www.kaggle.com/c/titanic) que contiene datos sobre la supervivencia de pasajeros abordo del Titanic. Los datos se han dividido en dos grupos:

1. El conjunto de datos de entrenamiento (train.csv). Está constituido por 891 características (columnas) que presentan 12 pasajeros (filas o registros).
3. El conjunto de datos de pruebas (test.csv). Está constituido por 418 características (columnas) que presentan 11 pasajeros (filas o registros).

También se incluye un conjunto de predicciones (gender_submission.csv) que asumen que todos y solo las pasajeras mujeres sobreviven.

Los campos de este conjunto de datos son los siguientes:


Nombre de la Variable | Descripción                           | Valores
----------------------|---------------------------------------|------------------------------------------------
Survived              | Survived (1) or died (0)              | Survived (1) or died (0)
Pclass                | Clase del Pasajero                    | 1 = 1st, 2 = 2nd, 3 = 3rd
Name                  | Nombre del Pasajero                   | Caracteres
Sex                   | Sexo del Pasajero                     | female or male
Age                   | Edad del Pasajero                     | Numérico
SibSp                 | Número de hermanos / cónyuges a bordo | Numérico
Parch                 | Número de padres / hijos a bordo      | Numérico
Ticket                | Número del Ticket                     | Caracteres
Fare                  | Tarifa                                | Caracteres
Cabin                 | Cabina                                | Caracteres
Embarked              | Puerto de embarque                    | C = Cherbourg, Q = Queenstown, S = Southampton

Para este trabajo se utilizan los conjunto de datos entrenamiento y conjunto de datos pruebas como un solo conjunto de datos. Por tanto, este conjunto de datos contiene 1309 registros y 12 características

Del análisis de los ficheros train.csv y test.csv podemos extraer la siguiente información:

Las columnas tienen nombres (nombres de las variables).
El separador de columnas es el carácter coma (,).
Las cadenas de caracteres están delimitadas por el carácter comilla doble (").
Algunas cadenas de caracteres tienen espacios en blanco al inicio y/o al final.
Los valores decimales tienen el separador decimal punto (.).
El resto de las columnas parecen ser números

## 1.2 Importancia y objetivos de los análisis.
A partir de este conjunto de datos se plantea la problemática de determinar qué variables influyeron más sobre la supervivencia de los pasajeros abordo del Titanic. Además, se podrá proceder a crear modelos de aprendizaje automático que permitan predecir la supervivencia de una persona en función de sus características y contrastes de hipótesis que ayuden a identificar propiedades interesantes en las muestras que puedan ser inferidas con respecto a la población.

# 2. Integración y selección de los datos de interés a analizar.
<p>En primer lugar, inspeccionamos el conjunto de datos sin ningún tipo de pre-procesamiento, para ello se utiliza la función <strong><code>sr()</code></strong>.</p>

<pre><code>## &#39;data.frame&#39;:    1309 obs. of  12 variables:
##  $ PassengerId: int  1 2 3 4 5 6 7 8 9 10 ...
##  $ Survived   : int  0 1 1 1 0 0 0 0 1 1 ...
##  $ Pclass     : int  3 1 3 1 3 3 1 3 3 2 ...
##  $ Name       : chr  &quot;Braund, Mr. Owen Harris&quot; &quot;Cumings, Mrs. John Bradley (Florence Briggs Thayer)&quot; &quot;Heikkinen, Miss. Laina&quot; &quot;Futrelle, Mrs. Jacques Heath (Lily May Peel)&quot; ...
##  $ Sex        : chr  &quot;male&quot; &quot;female&quot; &quot;female&quot; &quot;female&quot; ...
##  $ Age        : num  22 38 26 35 35 NA 54 2 27 14 ...
##  $ SibSp      : int  1 1 0 1 0 0 0 3 0 1 ...
##  $ Parch      : int  0 0 0 0 0 0 0 1 2 0 ...
##  $ Ticket     : chr  &quot;A/5 21171&quot; &quot;PC 17599&quot; &quot;STON/O2. 3101282&quot; &quot;113803&quot; ...
##  $ Fare       : num  7.25 71.28 7.92 53.1 8.05 ...
##  $ Cabin      : chr  &quot;&quot; &quot;C85&quot; &quot;&quot; &quot;C123&quot; ...
##  $ Embarked   : chr  &quot;S&quot; &quot;C&quot; &quot;S&quot; &quot;S&quot; ...</code></pre>

De este conjunto de datos extraemos las siguientes conclusiones:

1. La característica PassengerId se puede eliminar del conjunto de datos ya que no contribuye a la supervivencia.
2. La característica Ticket también se puede eliminar del conjunto de datos ya que no parece contribuir a la supervivencia.
3. De la característica Name se puede extraer el título (por ejemplo, ‘Miss’, ‘Mrs’, etc) y el apellido de la familia y pueden aportar información adicional para determinar la supervivencia.
4. De la característica Cabina se pueden crear grupos según la letra inicial de la cabina y pueden aportar información adicional para determinar la supervivencia. En los casos que un valor tenga múltiples cabinas a proiri parecen compartir la misma letra y solo cambia el número de cambina, así que también nos quedamos con la primera letra.
5. De las características SibSp y Parch se puede combinar para obtener el tamaño de la familia y puede aportar información adicional para determinar la supervivencia.
6. El resto de características (Pclass,Sex,Age,SibSp,Parch,Fare y Embarked) del conjunto de datos serán considerados durante la realización de los análisis .



### Licencia
Publicado bajo licencia **CC BY-NC_SA 4.0** por los siguientes motivos:
1. Se debe reconocer y citar la obra del autor, reconociendo el trabajo y las aportaciones originales.
2. Solo para fines no comerciales, ya que las enfermedades raras carecen de recursos suficientes para realizar investigación y desarrollo.
3. La publicación de obras se hará bajo una licencia idéntica a la licencia que regula la obra original, por lo que se perpetua la filosofía del autor.

| Contribuciones              | Firma                      |
|-----------------------------|----------------------------|
| Investigaciones previas     | Edison Muzo                |
| Redacción de las respuestas | Edison Muzo                |
| Desarrollo código           | Edison Muzo                |
<p align="center">
   <b>Tabla 2.</b> Grupo de Práctica.
</p>

### Recursos
1. [Portal Web "Orphanet"](https://www.orpha.net)
2. [Códificación ICD10](https://www.cms.gov/Medicare/Coding/ICD9ProviderDiagnosticCodes/index.html?redirect=/ICD9ProviderDiagnosticCodes/08_ICD10.asp)
3. [Herencia Mendeliana en el Hombre (OMIM)](https://es.wikipedia.org/wiki/Herencia_Mendeliana_en_el_Hombre)
4. [Motor de Búsqueda "PubMed"](https://www.ncbi.nlm.nih.gov/pubmed/)
5. [Dictionario Médico para Actividaes Regularias (MeDRA)](https://www.meddra.org/)
6. [Sistema de Lenguaje Médico Unificado (UMLS)](https://www.nlm.nih.gov/research/umls/)
7. [Encabezados de Temas Médicos (MeSH)](https://www.ncbi.nlm.nih.gov/mesh)
