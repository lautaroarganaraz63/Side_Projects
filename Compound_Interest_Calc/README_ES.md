# Calculadora de interés compuesto

[English](README.md)

Notebook en Python que proyecta cómo crece una inversión con interés compuesto y la compara con el mismo dinero ahorrado sin interés.

## Qué hace
- Pide un monto inicial, una tasa de interés anual, un plazo y un aporte anual
- Valida los inputs
- Arma una proyección año por año, empezando en el año 0
- Exporta la tabla a `output.csv`
- Grafica ambos escenarios (con y sin interés)

## Modelo
- El interés se capitaliza anualmente; la tasa se ingresa como porcentaje
- El aporte se suma al **final** de cada año, por lo que recién empieza a ganar interés el año siguiente
- "Sin interés" es el monto inicial más la suma de los aportes
- La diferencia entre ambos es el interés ganado

## Resultados
Ejemplo: monto inicial 200, tasa anual del 5%, 10 años y 40 aportados por año.

| | Monto |
|---|---|
| Con interés | 828,89 |
| Sin interés | 600,00 |
| Interés ganado | 228,89 |

El interés explica alrededor del 28% del monto final, y la brecha se ensancha cada año porque el interés se gana sobre un saldo cada vez mayor.

## Limitaciones
- Tasa de interés constante y solo aportes anuales (sin aportes mensuales)
- Sin inflación, comisiones ni impuestos
- Proyecto educativo, no es una recomendación financiera

## Mejoras planificadas
- Interfaz interactiva con Streamlit
- Opción para elegir cuándo se hacen los aportes (inicio o fin de año)

## Librerías
`pandas`, `matplotlib`

## Cómo correrlo
1. Requiere Python 3.12 o superior
2. `pip install -r requirements.txt`
3. Abrir `Compound_Interest_Calc_ES.ipynb` en Jupyter (o `Compound_Interest_Calc.ipynb` para la versión en inglés)
4. Ejecutar todas las celdas y responder los prompts

## Inputs
| Input | Descripción |
|---|---|
| Monto inicial | Capital de partida (0 o más) |
| Tasa de interés | Tasa anual esperada en % (0 o más) |
| Tiempo | Años a proyectar (número entero, mayor que 0) |
| Aporte anual | Monto que se suma cada año (0 o más) |
