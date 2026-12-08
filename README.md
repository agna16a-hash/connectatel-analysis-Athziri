# connectatel-analysis-Athziri
Análisis de llamadas y mensajes de 4,000 clientes de ConnectaTel con Python y pandas. Incluye limpieza de datos, visualización y segmentación de clientes por edad y nivel de uso.
# Análisis de clientes de ConnectaTel

## Objetivo

Analizar el uso de llamadas y mensajes de los clientes de ConnectaTel
para identificar segmentos y proponer mejoras en la oferta de planes.

## Herramientas

Python, pandas, seaborn, Matplotlib y Jupyter Notebook.

## Qué incluye el análisis

- Exploración y limpieza de los datos de clientes, planes y uso.
- Resumen de mensajes, llamadas y minutos acumulados por cliente.
- Comparación de distribuciones entre los planes Básico y Premium.
- Identificación de valores atípicos y segmentación por edad y nivel de uso.
- Recomendaciones comerciales a partir de los hallazgos.

## Hallazgos principales

De los 4,000 clientes, el 73.6 % quedó en el segmento de uso medio,
el 19.5 % en bajo uso y el 7.0 % en alto uso. El uso medio predominó
en todos los grupos de edad. El segmento de alto uso es candidato
para evaluar paquetes adicionales si su consumo mensual supera
de forma recurrente los beneficios del plan.

## Cómo ejecutar el notebook

Abre `ConnectaTel.ipynb` en Jupyter. Se necesitan los archivos
`plans.csv`, `users_latam.csv` y `usage.csv` proporcionados por el bootcamp.
Ajusta las rutas de `pd.read_csv()` a la carpeta donde estén guardados
los archivos y ejecuta las celdas de arriba hacia abajo.
