# Análisis de abandono de clientes bancarios

[English](README.md)

> **Estado: en desarrollo.**

Notebook en Python que analiza qué segmentos de clientes concentran la mayor pérdida de saldo por abandono, para decidir dónde enfocar los esfuerzos de retención.

## Pregunta
¿Qué segmentos de clientes concentran la mayor pérdida de saldo por abandono y dónde conviene enfocar la retención?

## Qué hace
- Carga el dataset y descarta las columnas identificadoras (`RowNumber`, `CustomerId`, `Surname`)
- Cuenta los clientes activos, inactivos y los que se fueron
- Segmentar a los clientes por grupo de edad y por grupo de salario estimado

## Planificado
- Comparar tasa de abandono, clientes perdidos y saldo perdido por segmento, mostrando siempre el tamaño del segmento
- Documentar que `Complain` es casi idéntica a `Exited` y excluirla del análisis

## Dataset
`Customer-Churn-Records.csv` de Kaggle (10.000 clientes). Los datos parecen sintéticos, así que las conclusiones no se generalizan a un banco real. El archivo no está incluido en este repo: hay que descargarlo y ponerlo en una carpeta `data/`.

## Librerías
`pandas`

## Cómo correrlo
1. Requiere Python 3.12 o superior
2. `pip install -r requirements.txt`
3. Descargar el dataset y guardarlo como `data/Customer-Churn-Records.csv`
4. Abrir `Bank_Churn.ipynb` en Jupyter
5. Ejecutar todas las celdas