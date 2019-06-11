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

### Agradecimientos
El propietario de los datos es kaggle. Agradecemos el compromiso por animar a los novatos en la introducción de la mimeria de datos.

Un especial agradecimiento a [Megan Risdal](https://www.kaggle.com/mrisdal), su tutorial en R [Exploring Survival on the Titanic](https://www.kaggle.com/mrisdal/exploring-survival-on-the-titanic) ha servido de inspiración para poder llevar a cabo este trabajo práctico.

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
1. [Titanic: Machine Learning from Disaster: overview](https://www.kaggle.com/c/titanic/overview)
2. [Titanic: Machine Learning from Disaster: Tutorials](https://www.kaggle.com/c/titanic/overview/tutorials)
3. [Exploring Survival on the Titanic](https://www.kaggle.com/mrisdal/exploring-survival-on-the-titanic)
4. [Megan Risdal](https://www.kaggle.com/mrisdal)
5. [Titanic Data Science Solutions](https://www.kaggle.com/startupsci/titanic-data-science-solutions)
6. [An Interactive Data Science Tutorial](https://www.kaggle.com/helgejo/an-interactive-data-science-tutorial)
7. [An Interactive Data Science Tutorial](https://www.kaggle.com/helgejo/an-interactive-data-science-tutorial)
8. [Large families not good for Survival](https://www.kaggle.com/jasonm/large-families-not-good-for-survival)