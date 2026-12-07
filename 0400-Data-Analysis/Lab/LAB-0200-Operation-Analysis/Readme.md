# LAB-0200 - Análisis de datos con Copilot en Excel

## Objetivo

Utilizar Microsoft 365 Copilot para explorar, comparar e interpretar información de operaciones bancarias, identificar patrones y posibles anomalías, y formular conclusiones basadas en evidencia.

El laboratorio está orientado al desarrollo de capacidades de Self-Service Analytics, utilizando inteligencia artificial para investigar preguntas de negocio y apoyar la toma de decisiones.

El objetivo no es construir fórmulas ni gráficos, sino aprender a trabajar con Copilot como asistente de análisis, formulando preguntas, profundizando en los resultados y evaluando las conclusiones obtenidas.

## En este laboratorio aprenderás

- Realizar análisis exploratorio de datos.
- Formular preguntas de negocio mediante lenguaje natural.
- Comparar indicadores entre diferentes categorías.
- Analizar tendencias temporales.
- Identificar patrones y posibles anomalías.
- Profundizar en los hallazgos mediante preguntas de seguimiento.
- Distinguir observaciones, hipótesis y conclusiones.
- Generar recomendaciones basadas en evidencia.

---

## Requisitos

- Microsoft 365 con acceso a Copilot en Excel.
- Excel para Microsoft 365 o Excel para la Web.
- El archivo `04_Datos_Integrados.xlsx`.
- Acceso a Internet.

> [!IMPORTANT]
> Copilot puede identificar patrones y proponer interpretaciones, pero sus respuestas deben contrastarse con los datos.
>
> Una correlación no demuestra causalidad y un valor atípico no representa necesariamente un error.

---

## Plan de trabajo

**Duración de referencia: 20 minutos**

| Actividad | Duración |
|---|---:|
| Análisis exploratorio y comparativo | 8 min |
| Patrones, tendencias y anomalías | 7 min |
| Conclusiones y recomendaciones | 5 min |
| **Total** | **20 min** |

---

# Parte 1. Análisis exploratorio y comparativo

## Paso 1. Comprender el problema de negocio

Imaginemos que trabajamos en el área de análisis de operaciones de una entidad bancaria.

Disponemos de información integrada sobre:

- Operaciones bancarias.
- Clientes y segmentos.
- Productos financieros.
- Sucursales.
- Canales.
- Estados de las operaciones.

La dirección necesita comprender cómo se está desarrollando la actividad y detectar oportunidades para mejorar los procesos operativos.

Queremos responder tres preguntas:

1. ¿Qué está ocurriendo con las operaciones?
2. ¿Dónde encontramos diferencias relevantes?
3. ¿Qué situaciones merecen una investigación más profunda?

Para responderlas utilizaremos Copilot como asistente de análisis.

## Paso 2. Abrir los datos

Abrí el archivo:

`04_Datos_Integrados.xlsx`

Seleccioná la hoja que contiene los datos integrados de operaciones, clientes y productos.

Trabajaremos principalmente con las siguientes columnas:

- `OperationID`
- `OperationDate`
- `Branch`
- `AmountBOB`
- `Status`
- `Channel`
- `Segment`
- `ProductCategory`

Abrí Copilot.

Utilizaremos principalmente el modo de conversación para investigar los datos sin modificarlos.

---

## Paso 3. Realizar un análisis exploratorio

Antes de investigar problemas específicos, necesitamos comprender las características generales de la información.

### Prompt

Analiza los datos de operaciones bancarias de la hoja actual.

Realiza un análisis exploratorio que incluya:

1. Cantidad total de operaciones.
2. Período cubierto por los datos.
3. Importe total registrado.
4. Importe promedio por operación.
5. Distribución de operaciones por estado.
6. Distribución de operaciones por canal.
7. Distribución de operaciones por sucursal.

Presenta un resumen organizado.

Utiliza únicamente los datos disponibles en el libro.

No modifiques la información.

No inventes resultados ni interpretes los importes como ingresos o rentabilidad.

### Revisar la respuesta

Comprobá que Copilot:

- Identifique correctamente el período analizado.
- Distinga cantidades de importes.
- Incluya los diferentes estados.
- Utilice las categorías existentes.
- No presente conclusiones sin evidencia.

**Concepto importante:** el análisis exploratorio permite comprender qué información tenemos antes de formular hipótesis.

---

## Paso 4. Comparar el comportamiento operativo

Ahora queremos investigar diferencias entre canales.

### Pregunta de negocio

**¿Existen diferencias en la proporción de operaciones rechazadas entre los canales?**

No alcanza con comparar cantidades absolutas.

Un canal puede registrar más rechazos simplemente porque procesa más operaciones.

Necesitamos comparar proporciones.

### Prompt

Compara el comportamiento de las operaciones entre los diferentes canales.

Para cada Channel, calcula:

- Cantidad total de operaciones.
- Cantidad de operaciones con Status "Rechazada".
- Porcentaje de operaciones rechazadas respecto del total de ese canal.

Ordena los resultados de mayor a menor porcentaje de rechazo.

Presenta una tabla comparativa.

Explica qué diferencias encontraste.

No atribuyas causas a esas diferencias sin evidencia.

### Revisar el resultado

Verificá que el porcentaje se calcule utilizando:

**Operaciones rechazadas del canal / Total de operaciones del mismo canal × 100**

Comprobá que Copilot no utilice el total general del banco como denominador.

### Pregunta de seguimiento

¿Qué canal presenta la mayor proporción de operaciones rechazadas?

¿La diferencia es suficientemente relevante como para justificar una investigación adicional?

**Concepto importante:** comparar cantidades y comparar proporciones puede producir interpretaciones diferentes.

---

# Parte 2. Patrones, tendencias y anomalías

## Paso 5. Investigar tendencias temporales

Queremos comprender si el comportamiento de las operaciones cambia a lo largo del tiempo.

### Pregunta de negocio

**¿La proporción de operaciones rechazadas se mantiene estable durante el período analizado?**

### Prompt

Analiza la evolución mensual de las operaciones rechazadas.

Agrupa los registros por año y mes utilizando OperationDate.

Para cada período calcula:

- Cantidad total de operaciones.
- Cantidad de operaciones rechazadas.
- Porcentaje de operaciones rechazadas.

Identifica los meses con mayores y menores porcentajes.

Compara los resultados e indica si observas cambios relevantes.

No mezcles meses correspondientes a diferentes años.

No afirmes que existe una tendencia sostenida sin evidencia suficiente.

### Revisar la respuesta

Comprobá:

- Que los períodos estén correctamente ordenados.
- Que los porcentajes utilicen el total de cada mes.
- Que Copilot distinga variaciones puntuales de tendencias.
- Que no atribuya automáticamente causas a los cambios.

**Concepto importante:** identificar una tendencia requiere considerar el período disponible y la variabilidad de los datos.

---

## Paso 6. Identificar posibles anomalías

Ahora queremos investigar operaciones con importes inusualmente elevados.

### Pregunta de negocio

**¿Existen operaciones cuyo importe sea significativamente diferente del comportamiento habitual?**

### Prompt

Analiza la distribución de AmountBOB.

Identifica operaciones con importes inusualmente elevados respecto del conjunto de datos.

Presenta:

- OperationID.
- OperationDate.
- Branch.
- ProductCategory.
- AmountBOB.
- Status.

Explica qué criterio utilizaste para considerar una operación como atípica.

No elimines ni modifiques registros.

No asumas que un importe elevado representa un error o una operación irregular.

### Revisar el resultado

Comprobá:

- Qué criterio utilizó Copilot.
- Si comparó importes de diferentes categorías.
- Si los valores identificados son realmente inusuales.
- Si existen explicaciones posibles que requieran información adicional.

### Pregunta de seguimiento

¿Cambiarían los resultados si analizáramos los importes por categoría de producto en lugar de comparar todas las operaciones juntas?

**Concepto importante:** un valor puede ser atípico dentro de un grupo y habitual dentro de otro.

---

# Parte 3. Conclusiones y recomendaciones

## Paso 7. Interpretar los hallazgos

Hasta ahora investigamos:

- Diferencias entre canales.
- Evolución temporal de los rechazos.
- Operaciones con importes atípicos.

Ahora necesitamos transformar esas observaciones en información útil para el negocio.

### Prompt

Utiliza los resultados de los análisis anteriores.

Identifica los tres hallazgos más relevantes.

Para cada hallazgo presenta:

1. Qué observamos en los datos.
2. Qué evidencia numérica respalda la observación.
3. Qué interpretación podemos realizar.
4. Qué información adicional necesitaríamos para comprender sus causas.

Distingue claramente entre hechos observados e hipótesis.

No inventes explicaciones ni atribuyas causalidad sin evidencia.

### Revisar la respuesta

Verificá que cada hallazgo incluya:

- Una observación concreta.
- Datos que la respalden.
- Una interpretación razonable.
- Sus limitaciones.

**Concepto importante:** encontrar un patrón no significa haber explicado sus causas.

---

## Paso 8. Formular recomendaciones

El último paso consiste en identificar posibles acciones a partir de los resultados.

### Prompt

A partir de los hallazgos anteriores, propone recomendaciones para mejorar el análisis y los controles operativos.

Para cada recomendación indica:

- Qué problema u oportunidad aborda.
- Qué evidencia la justifica.
- Qué acción podría evaluarse.
- Cómo podríamos medir su resultado.

No presentes hipótesis como hechos confirmados.

No recomiendes modificar procesos bancarios sin una evaluación adicional.

Prioriza recomendaciones concretas y verificables.

### Revisar el resultado

Evaluá si las recomendaciones:

- Están relacionadas con los hallazgos.
- Tienen evidencia suficiente.
- Son razonables para el contexto.
- Permiten definir alguna forma de seguimiento.

---

## Paso 9. Generar una conclusión ejecutiva

### Prompt

Redacta un resumen ejecutivo breve del análisis realizado.

Incluye:

- Los principales hallazgos.
- Las diferencias operativas identificadas.
- Los posibles problemas que requieren investigación.
- Las recomendaciones más relevantes.

Utiliza un lenguaje profesional y comprensible para responsables de negocio.

Incluye cifras solamente cuando estén respaldadas por los datos.

No inventes causas ni conclusiones.

Extensión máxima: cinco oraciones.

### Validación final

Antes de aceptar el resumen:

- Comprobá las cifras.
- Revisá los períodos.
- Verificá los denominadores.
- Identificá las hipótesis.
- Confirmá que las recomendaciones estén respaldadas por evidencia.

**El objetivo no es producir un informe convincente, sino un informe confiable.**

---

# Ejercicios adicionales

Los siguientes ejercicios permiten profundizar en el análisis.

No es necesario realizarlos durante los 20 minutos de clase.

## A. Análisis por segmento de clientes

### Pregunta de negocio

¿Existen diferencias en la utilización de productos financieros entre segmentos de clientes?

### Prompt

Analiza la distribución de operaciones por Segment y ProductCategory.

Compara la cantidad de operaciones de cada categoría de producto dentro de cada segmento.

Calcula los porcentajes correspondientes.

Identifica diferencias relevantes y explica qué información adicional necesitaríamos para interpretarlas.

---

## B. Análisis de estados por sucursal

### Pregunta de negocio

¿Existen diferencias en la proporción de operaciones pendientes entre sucursales?

### Prompt

Compara la proporción de operaciones pendientes entre las sucursales.

Para cada Branch calcula:

- Total de operaciones.
- Cantidad de operaciones pendientes.
- Porcentaje de operaciones pendientes.

Ordena los resultados de mayor a menor porcentaje.

No confundas cantidades absolutas con proporciones.

---

## C. Análisis de escenarios hipotéticos

### Pregunta de negocio

¿Qué ocurriría si lográramos reducir la proporción de operaciones rechazadas?

### Prompt

Construye un escenario hipotético donde la cantidad de operaciones rechazadas disminuya un 10 % respecto de la cantidad actual.

Calcula cuántas operaciones rechazadas menos representaría esa reducción.

Explica los supuestos utilizados.

No interpretes el escenario como una predicción.

No calcules beneficios económicos sin información adicional que permita justificarlos.

### Concepto importante

Un escenario hipotético permite explorar consecuencias bajo determinados supuestos.

**No es una predicción de lo que necesariamente ocurrirá.**

---

## D. Análisis de concentración

### Pregunta de negocio

¿Qué proporción del importe total se concentra en las operaciones de mayor valor?

### Prompt

Analiza los importes de las operaciones completadas.

Identifica el 10 % de operaciones con mayores importes.

Calcula qué porcentaje del importe total de operaciones completadas representan.

Explica el criterio utilizado y presenta los resultados.

No interpretes automáticamente una concentración elevada como un problema.

---

# En este laboratorio aprendiste

- **Análisis exploratorio:** comprender las características generales de un conjunto de datos.
- **Análisis comparativo:** identificar diferencias entre categorías utilizando medidas adecuadas.
- **Análisis temporal:** investigar cambios y tendencias a lo largo del tiempo.
- **Detección de anomalías:** identificar valores que requieren una investigación adicional.
- **Análisis iterativo:** formular nuevas preguntas a partir de los resultados.
- **Pensamiento crítico:** distinguir observaciones, hipótesis y conclusiones.
- **Recomendaciones:** transformar hallazgos en posibles acciones respaldadas por evidencia.

# Conclusión

En este laboratorio utilizamos Copilot para investigar información de operaciones bancarias mediante preguntas de negocio.

No comenzamos seleccionando fórmulas ni construyendo gráficos.

Comenzamos formulando preguntas, explorando los resultados y profundizando en los hallazgos.

La inteligencia artificial nos ayudó a realizar comparaciones, identificar patrones y proponer interpretaciones.

Sin embargo, el criterio profesional sigue siendo fundamental para determinar qué conclusiones están respaldadas por los datos.

**El verdadero valor del análisis no está solamente en encontrar respuestas, sino en saber qué preguntas hacer, cómo interpretar los resultados y qué decisiones podemos fundamentar con evidencia.**
