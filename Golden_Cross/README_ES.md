# Detector de Golden Cross / Death Cross con Backtest

[English](README.md)

Notebook en Python que detecta señales de Golden Cross (alcista) y Death Cross (bajista) para cualquier ticker, usando dos medias móviles simples (SMA) definidas por el usuario, y prueba qué habría pasado al operar esas señales en comparación con comprar y mantener.

## Qué hace
- Descarga precios diarios con `yfinance` (2022-01-01 a 2026-01-01)
- Valida los inputs (ticker y valores de las SMA) y gestiona errores con `try/except`
- Calcula dos SMA y detecta los cruces
- Grafica el precio, ambas SMA y cada señal
- Hace un backtest de una estrategia simple y la compara con comprar y mantener

## Señales
- **Golden Cross:** la SMA corta cruza por encima de la SMA larga
- **Death Cross:** la SMA corta cruza por debajo de la SMA larga

## Método del backtest
- Solo posiciones largas: se compra en un Golden Cross y se vende en un Death Cross
- Antes del primer Golden Cross la estrategia se mantiene fuera del mercado
- La señal se confirma con el cierre del día, así que la posición empieza al **día siguiente** (`shift(1)`) para evitar el sesgo de anticipación (look-ahead)
- Los retornos diarios (`pct_change`) se multiplican por la posición y se acumulan (`cumprod`)
- La estrategia y comprar y mantener se comparan sobre el mismo período, desde el primer día en que existen ambas SMA

## Resultados
| Ticker | SMA | Estrategia | Comprar y mantener | Operaciones |
|---|---|---|---|---|
| KO | 20 / 50 | 13,1% | 31,1% | 11 |

En este ticker y período, la estrategia rindió menos que comprar y mantener. Es un resultado común en los cruces de medias móviles: reaccionan tarde y en mercados laterales pueden generar señales falsas.

## Limitaciones
- Un solo activo y un solo período: 11 operaciones no alcanzan para concluir si la estrategia funciona
- Sin comisiones, slippage ni impuestos. Con 11 operaciones completas, los costos reales bajarían todavía más el resultado de la estrategia
- Siempre totalmente invertido o totalmente afuera, sin manejo del tamaño de la posición
- Los rendimientos pasados no predicen resultados futuros
- Proyecto educativo, no es una recomendación de inversión

## Librerías
`yfinance`, `pandas`, `numpy`, `matplotlib`

## Cómo correrlo
1. Requiere Python 3.12 o superior
2. `pip install -r requirements.txt`
3. Abrir `Golden_Cross_ES.ipynb` en Jupyter (o `Golden_Cross.ipynb` para la versión en inglés)
4. Ejecutar todas las celdas y responder los prompts

## Inputs
| Input | Descripción |
|---|---|
| Ticker | Cualquier ticker válido (por ejemplo AAPL, AMZN) |
| SMA corta | Período de la media móvil corta (por ejemplo 20) |
| SMA larga | Período de la media móvil larga (por ejemplo 50) |
