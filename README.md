# Análisis Discriminante con LDA y QDA

## Descripción

Este tarea implementa los modelos de Análisis Discriminante Lineal (LDA) y Análisis Discriminante Cuadrático (QDA) utilizando el Wine Dataset proporcionado por la biblioteca `scikit-learn`. El objetivo es comparar el desempeño de ambos modelos en un problema de clasificación supervisada.

## Contenido del repositorio

* `LDA_QDA (1).ipynb`: notebook con el desarrollo completo del proyecto.
* `README.md`: instrucciones para ejecutar el proyecto y resumen de los principales hallazgos.

## Obtención del conjunto de datos

El proyecto utiliza el Wine Dataset incluido en `scikit-learn`, por lo que no es necesario descargar ningún archivo adicional. El conjunto de datos se carga directamente con el siguiente código:

```python
from sklearn.datasets import load_wine
import pandas as pd

wine = load_wine()
df = pd.DataFrame(wine.data, columns=wine.feature_names)
df['target'] = wine.target
```

## Requisitos

Para ejecutar el proyecto es necesario tener instalado Python 3 y las siguientes bibliotecas:

- numpy
- pandas
- matplotlib
- seaborn
- scikit-learn

Puedes instalarlas con el siguiente comando:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

## Cómo ejecutar el proyecto

1. Descargar o clonar este repositorio.
2. Instalar las bibliotecas necesarias.
3. Abrir el archivo `LDA_QDA (1).ipynb` en Google Colab.
4. Ejecutar las celdas en el orden en que aparecen.

## Principales hallazgos

- LDA obtuvo un Accuracy de 1.0, clasificando correctamente todas las muestras del conjunto de prueba.
- QDA también obtuvo un buen desempeño, con un Accuracy aproximado de 0.9815.
- En este caso, LDA tuvo un rendimiento ligeramente superior a QDA.
- Las fronteras de decisión muestran que LDA genera separaciones lineales, mientras que QDA genera fronteras curvas.

## Autor

Juan Pablo Domenech Verdesoto
