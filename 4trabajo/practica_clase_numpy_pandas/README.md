# Pandas Test

Repositorio de práctica para dar los primeros pasos con análisis de datos en Python usando `pandas` y `NumPy`.

El proyecto incluye notebooks introductorios y un archivo CSV pequeño con datos intencionalmente desordenados para practicar exploración, revisión de tipos, valores faltantes y duplicados.

## Contenido

- `main.ipynb`: introducción básica a `pandas` usando `datasets.csv`.
- `main_numpy.ipynb`: introducción a `NumPy` con ejemplos simples de arreglos, operaciones y slicing.
- `datasets.csv`: dataset de ejemplo con nombres, edades, emails, fechas, ingresos, género y comentarios.

## Qué se practica

### En `pandas`

- Carga de archivos CSV con `read_csv`
- Inspección inicial del DataFrame
- Revisión de estructura y tipos de datos
- Detección de valores faltantes
- Búsqueda de filas duplicadas
- Resúmenes estadísticos básicos
- Exploración de columnas categóricas

### En `NumPy`

- Creación de arreglos
- Propiedades básicas como `shape`, `ndim`, `size` y `dtype`
- Acceso a elementos y slicing
- Operaciones vectorizadas
- Filtros booleanos
- Resúmenes numéricos
- Reorganización con `reshape`

## Dataset de práctica

El archivo `datasets.csv` está pensado para ejercicios iniciales de limpieza y exploración. Incluye ejemplos de:

- valores faltantes
- registros duplicados
- formatos de fecha mezclados
- emails incompletos
- diferencias de escritura en categorías como género

## Cómo usarlo

1. Crear y activar un entorno virtual opcional.
2. Instalar dependencias:

```bash
pip install pandas numpy jupyter
```

3. Abrir Jupyter:

```bash
jupyter notebook
```

4. Ejecutar `main.ipynb` y/o `main_numpy.ipynb`.

## Requisitos

- Python 3
- Jupyter Notebook o JupyterLab

