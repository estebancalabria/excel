# Análisis de datos con Copilot en Microsoft Excel

## Introducción

El análisis de datos permite transformar registros operativos en información útil para comprender procesos, identificar problemas y fundamentar decisiones. En un banco, por ejemplo, los datos de transacciones pueden ayudar a estudiar el volumen de operaciones, comparar canales de atención, investigar demoras y reconocer comportamientos inusuales.

Microsoft 365 Copilot en Excel permite formular preguntas en lenguaje natural sobre los datos de un libro y obtener análisis, explicaciones y, según la experiencia disponible, tablas o visualizaciones. El objetivo de este módulo no es reemplazar el criterio del analista, sino utilizar Copilot para explorar información con mayor autonomía y dedicar más tiempo a interpretar y verificar resultados.

## Objetivos del módulo

Al finalizar, los participantes podrán:

- Formular preguntas de negocio que puedan responderse con los datos disponibles.
- Utilizar Copilot para realizar análisis exploratorios, comparativos y temporales.
- Investigar anomalías y evaluar escenarios hipotéticos.
- Profundizar un análisis mediante preguntas sucesivas.
- Validar los cálculos, los supuestos y las conclusiones de Copilot.
- Comunicar hallazgos útiles sin confundir correlación con causalidad.

## Del dato a la decisión: el proceso analítico

Un análisis útil comienza con una pregunta, no con una herramienta. Un flujo de trabajo habitual comprende:

1. **Definir la pregunta:** qué queremos entender o decidir.
2. **Comprender los datos:** qué representa cada registro y cada variable.
3. **Establecer métricas:** cómo mediremos volumen, desempeño o variación.
4. **Explorar y contrastar:** investigar patrones y posibles explicaciones.
5. **Validar:** comprobar cálculos, filtros, supuestos y calidad de la evidencia.
6. **Comunicar:** distinguir hechos, interpretaciones y recomendaciones.

Copilot acompaña estas etapas, pero no conoce automáticamente todas las reglas de negocio ni garantiza que una interpretación sea correcta.

## 1. Exploratory Data Analysis (EDA)

El análisis exploratorio busca comprender la estructura y el comportamiento general de un conjunto de datos antes de formular conclusiones.

Conceptos principales:

- **Volumen y frecuencia:** cantidad de operaciones y distribución entre categorías.
- **Tendencia central:** media y mediana.
- **Dispersión:** rango, cuartiles, percentiles y desviación estándar.
- **Distribución:** concentración, asimetría y valores extremos.
- **Segmentación descriptiva:** diferencias por canal, región o tipo de operación.

En operaciones bancarias, un promedio general puede ocultar diferencias importantes entre canales. Por eso conviene combinar estadísticas globales con análisis por segmentos y revisar siempre el tamaño de cada grupo.

## 2. Comparative & Diagnostic Analysis

El análisis comparativo estudia diferencias entre grupos o períodos. El diagnóstico intenta investigar qué factores podrían estar asociados con esas diferencias.

Conceptos principales:

- **Indicadores comparables:** tasas y proporciones, además de cantidades absolutas.
- **Denominadores:** una tasa solo tiene sentido si sabemos sobre qué población se calculó.
- **Composición de grupos:** los canales pueden procesar operaciones de complejidad distinta.
- **Desagregación:** comparar resultados dentro de tipos de transacción o regiones similares.
- **Hipótesis alternativas:** un indicador desfavorable no demuestra por sí solo la causa del problema.

Por ejemplo, el canal con más transacciones fallidas no necesariamente tiene la mayor *tasa* de fallos. Y el canal con mayor tasa puede atender operaciones diferentes a las de otros canales.

## 3. Trend Analysis

El análisis temporal estudia cómo cambian las métricas y si los cambios representan fluctuaciones aisladas o patrones persistentes.

Conceptos principales:

- **Agregación temporal:** análisis diario, semanal o mensual.
- **Variación absoluta y porcentual:** cuánto cambió una métrica respecto de otro período.
- **Tendencia:** dirección general de una serie.
- **Estacionalidad:** patrones que se repiten en determinados períodos.
- **Períodos incompletos:** riesgo de comparar intervalos con distinta cobertura.

Copilot puede ayudar a resumir cambios y plantear preguntas de seguimiento, pero una serie corta no permite sostener conclusiones sobre estacionalidad o pronósticos confiables.

## 4. Anomaly Detection

Una anomalía es una observación que se aparta de un comportamiento de referencia. Puede revelar un problema, un caso excepcional legítimo o una diferencia de contexto.

Conceptos principales:

- **Outliers:** valores extremos en importes o tiempos de procesamiento.
- **IQR:** método basado en cuartiles para señalar observaciones alejadas de la distribución central.
- **Anomalías por segmento:** un valor puede ser habitual en un canal y excepcional en otro.
- **Falsos positivos:** observaciones marcadas como inusuales que no representan errores.
- **Revisión contextual:** un valor atípico requiere interpretación antes de actuar.

En un entorno bancario, **una operación inusual no equivale a fraude**. La detección estadística identifica casos para investigar, no determina intenciones ni responsabilidades.

## 5. What-if Analysis

El análisis de escenarios permite explorar cómo cambiaría un resultado si modificáramos ciertos supuestos.

Conceptos principales:

- **Línea de base:** situación observada en los datos.
- **Variables de entrada:** factores que se modifican en una simulación.
- **Escenarios:** alternativas conservadoras, intermedias o ambiciosas.
- **Sensibilidad:** cuánto cambia el resultado al modificar un supuesto.
- **Limitaciones:** una simulación no es una predicción ni prueba que una mejora sea realizable.

Por ejemplo, reducir hipotéticamente los tiempos de procesamiento permite estimar minutos acumulados, pero no calcular ahorros económicos sin información adicional sobre costos, capacidad y recursos.

## 6. Business Insights & Recommendations

El valor del análisis aparece cuando los resultados ayudan a decidir qué investigar, mejorar o priorizar.

Una conclusión sólida debería incluir:

- **Hallazgo:** qué muestran los datos.
- **Evidencia:** métrica, período, segmento y magnitud del resultado.
- **Interpretación:** qué podría significar el hallazgo.
- **Limitaciones:** qué información falta o qué supuestos podrían alterar la conclusión.
- **Siguiente acción:** qué conviene revisar o medir antes de tomar una decisión.

Es importante distinguir **descripción, asociación y causalidad**. Copilot puede redactar una recomendación convincente aunque la evidencia disponible no alcance para respaldarla.

## Cómo trabajar con Copilot durante el análisis

La calidad de las respuestas mejora cuando las solicitudes especifican:

- **Objetivo:** qué pregunta se intenta responder.
- **Datos:** qué tabla y columnas utilizar.
- **Métrica:** qué calcular y cómo definirla.
- **Segmentación:** por qué categorías o períodos comparar.
- **Restricciones:** filtros, exclusiones y tratamiento de valores faltantes.
- **Presentación:** qué resultado se espera recibir.
- **Verificación:** pedir el método de cálculo y explicitar supuestos.

El análisis debe ser iterativo: una primera respuesta sirve para formular preguntas más precisas, buscar explicaciones alternativas y comprobar si la conclusión se sostiene.

## Validación y pensamiento crítico

Antes de utilizar un resultado generado por Copilot, conviene revisar:

- Que las columnas y los tipos de datos sean correctos.
- Que los filtros y períodos sean los solicitados.
- Que los porcentajes utilicen denominadores apropiados.
- Que los duplicados y valores faltantes reciban un tratamiento explícito.
- Que los grupos comparados tengan suficiente información.
- Que los resultados numéricos puedan comprobarse en Excel.
- Que las recomendaciones no atribuyan causas no demostradas.

Copilot puede utilizar análisis basado en Python para responder preguntas sobre datos estructurados en Excel. Eso no obliga al usuario a programar: la competencia central sigue siendo **saber preguntar, interpretar y validar**.

## Alcance del módulo

Este módulo se centra en **Data Analytics con Copilot en Excel**. La generación de fórmulas, la limpieza detallada y la construcción de visualizaciones se desarrollan en los otros módulos del Track 1. Aquí utilizaremos esos conocimientos como base para investigar preguntas de negocio.

Los ejercicios prácticos, el dataset y los prompts específicos se documentan en un **laboratorio independiente**.

## Referencia

- [Microsoft Support: Get direct answers to your data analysis questions](https://support.microsoft.com/en-us/excel/get-direct-answers-to-your-data-analysis-questions)
