📘 README – Análisis de Evasión de Clientes (Churn)
🔹 1. Objetivo

Analizar el comportamiento de los clientes para identificar los factores asociados a la evasión (Churn) en una empresa de telecomunicaciones. El proyecto incluye limpieza de datos, análisis exploratorio y visualizaciones clave.

🔹 2. Limpieza y Preparación de Datos

Se realizaron los siguientes pasos:

Carga del JSON y conversión a DataFrame

Normalización de texto (minúsculas, espacios)

Unificación de categorías (no internet service → no)

Conversión de columnas numéricas con pd.to_numeric

Conversión de "yes" / "no" a 1 / 0

Renombrado de columnas para mayor claridad

Creación de la métrica FacturacionDiaria

Los datos quedaron listos para análisis sin inconsistencias.

🔹 3. Análisis Exploratorio (EDA)
✔ Distribución de Churn

Se visualiza cuántos clientes cancelaron y cuántos permanecen.

✔ Churn por variables categóricas

Se analizaron género, tipo de contrato, método de pago y servicios adicionales.
Hallazgos principales:

Churn más alto en contratos mensuales

Churn elevado en electronic check

Servicios adicionales reducen churn

✔ Churn por variables numéricas

Gráficos de histograma y boxplot para:

MesesEnLaEmpresa

FacturacionMensual

FacturacionTotal

FacturacionDiaria

Clientes nuevos y con facturación mensual alta tienden a churnear más.

🔹 4. Conclusiones

El tipo de contrato es el factor más asociado al churn.

La antigüedad baja aumenta la probabilidad de cancelación.

El método de pago influye significativamente.

Los clientes con servicios adicionales muestran menos evasión.

🔹 5. Recomendaciones

Incentivar contratos de mayor duración.

Mejorar la experiencia del cliente durante los primeros meses.

Ofrecer planes o descuentos a clientes con alta facturación.

Promover métodos de pago más estables.

Fomentar paquetes con servicios adicionales.