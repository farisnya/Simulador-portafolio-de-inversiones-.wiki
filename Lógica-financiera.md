# Lógica financiera

El sistema implementa principios básicos del análisis financiero aplicados a la gestión de portafolios.

## Cálculo de rentabilidad

La rentabilidad del portafolio se calcula considerando:

* Ganancias o pérdidas por variación en los precios
* Dividendos generados por acciones
* Intereses acumulados en activos de renta fija
* Costos asociados a comisiones

## Validaciones

Antes de ejecutar una operación de compra, el sistema verifica la disponibilidad de capital.

## Datos de mercado

Los precios de los activos se obtienen mediante la librería `yfinance`, lo que garantiza el uso de información real.

## Renta fija

El valor de los instrumentos de renta fija se calcula mediante la acumulación de interés en función del tiempo.

## Importancia del modelo

Este enfoque permite analizar el comportamiento de un portafolio bajo condiciones cercanas a la realidad, facilitando la toma de decisiones financieras.
