Proyecto Data Science - Análisis de Ventas
 Descripción
Este proyecto consiste en el análisis de un dataset de ventas de supermercado, con el objetivo de comprender el comportamiento de las ventas y desarrollar un modelo predictivo.
Se aplicaron técnicas de análisis exploratorio de datos (EDA), visualización y modelado mediante regresión lineal.

Objetivos
-Analizar el comportamiento de las ventas
- Identificar variables relevantes
- Validar hipótesis sobre los datos
- Construir un modelo predictivo del total de ventas

Dataset
El dataset contiene información sobre transacciones de un supermercado, incluyendo:
- Precio unitario
- Cantidad de productos
- Costo (cogs)
- Total de la compra
- Tipo de producto
- Método de pago
- Calificación del cliente

Análisis Exploratorio

Se realizaron visualizaciones univariadas, bivariadas y multivariadas para identificar patrones en los datos.

Principales hallazgos:
- El total de ventas depende directamente del precio y la cantidad
- Existen diferencias entre líneas de productos
- Algunas variables no influyen significativamente en el total

Modelo Predictivo

Se utilizó un modelo de **Regresión Lineal** para predecir el total de ventas.

Variables utilizadas:
- Unit price
- Quantity
- cogs

Variable objetivo:
- Total (Sales)

 Resultados
- R²: 1.0
- MSE: cercano a 0
El modelo logra una predicción perfecta debido a la relación directa entre las variables utilizadas.
El alto rendimiento del modelo se debe a que las variables seleccionadas están directamente relacionadas con el cálculo del total, por lo que el modelo replica una relación matemática existente.
El análisis permitió confirmar las hipótesis planteadas, demostrando que el total de ventas depende principalmente del precio y la cantidad.

Como mejora futura, se podrían incorporar nuevas variables o modelos más complejos para obtener un modelo más generalizable.

Tecnologías utilizadas
- Python
- Pandas
- Seaborn
- Matplotlib
- Scikit-learn
