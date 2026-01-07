# ChallengeAlluraTelecomX
Challenge 2 Python Alura, análisis Telecom X 
📊 Análisis de Retención de Clientes - TelecomX

Este proyecto consiste en un análisis de datos profundo para entender y mitigar la evasión de clientes (Churn) de la empresa de telecomunicaciones "TelecomX". Se Utilizan técnicas de normalización de datos anidados, análisis exploratorio (EDA) y correlaciones estadísticas, se identifican los factores críticos que influyen en la salida de clientes.


🎯 Objetivo del Proyecto

El objetivo principal es transformar datos de un JSON en un DataFrame y generar gráficos dinámicos que permitan a la dirección estratégica de TelecomX tomar decisiones basadas en datos para reducir la tasa de cancelación y aumentar el Valor de Vida del Cliente.


🛠️ Tecnologías Utilizadas

   - Python 3.13.1
   - Pandas: Para la manipulación, limpieza y normalización de datos JSON.
   - Plotly Express: Para la creación de visualizaciones interactivas y dinámicas.


📂 Estructura de los Datos

El dataset original (TelecomX_Data.json) contenía información compleja con diccionarios anidados. El proceso de normalización permitió extraer las siguientes dimensiones clave:

    - Cliente: Género, antigüedad (tenure), ciudadanos senior, socios y dependientes.
    - Servicios: Telefonía, múltiples líneas, internet (DSL/Fibra), seguridad, respaldo, protección y soporte técnico.
    - Cuenta: Tipo de contrato, facturación electrónica, método de pago y cargos financieros.


🔍 Hallazgos Principales

1. El Factor Contrato
Los clientes con contratos "Month-to-month" (mes a mes) presentan el mayor riesgo. La falta de un compromiso a largo plazo facilita la fuga hacia competidores.

2. El Ecosistema de Servicios
Existe una correlación inversa entre la cantidad de servicios contratados y la probabilidad de abandono. Los clientes con más servicios adicionales (como seguridad y soporte) son significativamente más leales.

3. Sensibilidad al Precio y Antigüedad
    - Churn Temprano: El periodo de mayor riesgo son los primeros 6-12 meses.
    - Costo: Los clientes que cancelan suelen tener cargos mensuales por encima del promedio, lo que sugiere que el precio es un detonante directo si no se percibe un valor añadido claro.


🚀 Recomendaciones Estratégicas

    - Incentivar la permanencia: Campañas para convertir clientes mensuales a contratos anuales mediante beneficios exclusivos.
    - Paquetes de Valor (Bundling): Ofrecer servicios de seguridad o respaldo gratuitos por tiempo limitado para "anclar" al cliente al ecosistema.
    - Monitoreo de Pagos: Simplificar y automatizar los métodos de pago para reducir la fricción en clientes que usan "Cheque Electrónico".
    - Enfoque en Nuevos Clientes: Implementar un programa de fidelización intensivo durante el primer año de contrato.


💻 Cómo ejecutar el proyecto:

    - Exporta el notebook de Python en Google Colab.
    - Dale play para validar cada línea de código o al código completo.
