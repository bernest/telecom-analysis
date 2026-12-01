🎯 Objetivo del proyecto

Analizar el perfil demográfico y el comportamiento histórico de consumo de los usuarios de ConnectaTel para identificar segmentos clave, detectar patrones de uso extremo (heavy users) y generar recomendaciones accionables que optimicen la oferta de planes (Básico y Premium).

📂 Datasets utilizados

users.csv: Información de los 4,000 clientes registrados (user_id, age, city, plan, reg_date).

usage.csv: Historial de actividad por usuario con registros de llamadas y mensajes (type, duration, length).

🔄 Etapas del análisis

Exploración inicial: Revisión estadística de variables numéricas y frecuencias de variables categóricas.

Limpieza de datos: Imputación de valores sentinela (-999 en age) con la mediana, marcado de fechas futuras (2026 en reg_date) como NaT y validación de nulos estructurales (MAR) en usage.

Agregación y unión: Creación de métricas por usuario (cant_mensajes, cant_llamadas, cant_minutos_llamada) y cruce con users para construir user_profile.

Visualización y outliers: Análisis de distribuciones por plan (histogramas) y evaluación de valores extremos mediante boxplots y el método IQR.

Segmentación: Clasificación de clientes por nivel de uso (Bajo uso, Uso medio, Alto uso) y por edad (Joven, Adulto, Adulto Mayor).

Insights ejecutivos: Traducción de hallazgos en oportunidades de upselling, retención y mejora de planes.
