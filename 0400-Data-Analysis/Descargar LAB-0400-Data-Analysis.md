# Laboratorio 0400: análisis de operaciones bancarias con Copilot en Excel

**Track 1 — Copilot for Data Analysts**  
**Duración sugerida:** 90–120 minutos  
**Nivel de instrucciones:** inicial; no requiere saber Python ni escribir fórmulas.

## Objetivo

Vas a utilizar Copilot en Excel para investigar un conjunto de transacciones bancarias ficticias. Al terminar, habrás explorado operaciones, comparado canales, estudiado tendencias, detectado valores inusuales y evaluado una mejora hipotética. No se trata de aceptar cualquier respuesta de la IA: también vas a verificar cómo llegó a sus conclusiones.

## Antes de empezar

Necesitás:

- Una cuenta de Microsoft 365 con Copilot habilitado en Excel.
- Excel de Microsoft 365 (preferentemente con acceso a OneDrive).
- Conexión a Internet.
- El archivo CSV del ejercicio: [sample_transactions.csv](https://github.com/akshu-69/bank-transaction-ops-analytics/blob/main/data/sample_transactions.csv).

> **Importante:** el dataset es sintético y no contiene operaciones reales de Oriental Bank. La apariencia y disponibilidad de las funciones de Copilot pueden variar según la versión, licencia y configuración de la organización.

## Paso 1. Descargar los datos

1. Abrí el enlace al archivo CSV.
2. En GitHub, buscá el botón **Raw** o **Download raw file**.
3. Guardá el archivo en tu computadora con el nombre `sample_transactions.csv`.
4. Localizá el archivo en la carpeta Descargas.

**¿Qué es un CSV?** Es un archivo de texto que almacena datos en filas y columnas, separados habitualmente por comas.

## Paso 2. Importar el CSV en Excel

1. Abrí Excel y creá un **Libro en blanco**.
2. Elegí **Datos > Obtener datos > Desde archivo > Desde texto/CSV** (los nombres pueden variar ligeramente).
3. Seleccioná `sample_transactions.csv` y hacé clic en **Importar**.
4. En la vista previa, verificá que el delimitador sea **Coma** y que cada campo aparezca en una columna distinta.
5. Elegí **Cargar**. Si se abre el editor de Power Query, utilizá **Cerrar y cargar** sin modificar los datos.
6. Comprobá que la primera fila contenga los encabezados, no todos juntos en una celda.

Las columnas esperadas son:

| Columna | Qué representa |
|---|---|
| `transaction_id` | Identificador de transacción. |
| `date` | Fecha de la operación. |
| `account_id` | Identificador de cuenta. |
| `transaction_type` | Tipo de operación. |
| `channel` | Canal de atención. |
| `amount` | Importe de la operación. |
| `status` | Estado registrado. |
| `exception_reason` | Motivo de excepción, cuando corresponda. |
| `region` | Región. |
| `processing_time_mins` | Tiempo de procesamiento, en minutos. |

> Si los encabezados aparecen pegados o separados de forma incorrecta, volvé a importar y verificá el delimitador. No continúes hasta ver diez columnas.

## Paso 3. Guardar y preparar el libro

1. Seleccioná **Archivo > Guardar como**.
2. Elegí OneDrive y guardá como `Banking_Operations_Copilot.xlsx`.
3. Hacé clic dentro de los datos. Si Excel ya los importó como **Tabla**, vas a ver filtros en los encabezados y la pestaña **Diseño de tabla**. Si no, seleccioná el rango y presioná **Ctrl + T**; marcá **La tabla tiene encabezados**.
4. Revisá visualmente que `date` sea una fecha y que `amount` y `processing_time_mins` sean numéricos.
5. No elimines duplicados ni cambies valores: en este laboratorio vamos a investigar primero qué hay en el archivo.

## Paso 4. Abrir Copilot

1. En Excel, buscá **Copilot** en la cinta de opciones.
2. Hacé clic para abrir el panel lateral.
3. Verificá que estás trabajando sobre el libro que acabás de guardar.
4. En el cuadro de conversación, escribí una pregunta y presioná **Enter** o el botón de enviar.
5. Si Copilot ofrece un modo de análisis o respuestas sobre los datos, utilizalo. Para estos ejercicios **no necesitás autorizar cambios al libro**.

**Si Copilot no aparece:** verificá que hayas iniciado sesión con la cuenta corporativa correcta, que el libro esté guardado y que la organización tenga habilitada la función. Avisá al instructor antes de continuar.

**Cómo interpretar la respuesta:** Copilot puede devolver texto, una tabla, un gráfico o código de análisis. No es obligatorio comprender Python. Lo importante es comprobar las cifras, el método y los filtros. Algunas tablas o gráficos que ofrece pueden ser estáticos, no actualizables.

---

# Parte A. Exploratory Data Analysis

## Paso 5. Entender el contenido del dataset

**Pregunta:** ¿qué información tenemos y cuántas operaciones hay?

1. Copiá el siguiente texto en Copilot:

> Analizá la tabla de transacciones de este libro. Decime cuántas filas hay, cuántos `transaction_id` diferentes existen, cuál es el rango de fechas y cuáles son los valores distintos de `channel`, `transaction_type` y `status`. No modifiques los datos. Mostrá una tabla breve con los resultados.

2. Leé la respuesta. Buscá el número de filas, el número de IDs únicos y las categorías.
3. Si ambos conteos son distintos, preguntá:

> ¿Cuántos identificadores de transacción están repetidos? Mostrame algunos ejemplos y explicá cómo pueden afectar el análisis.

4. Anotá qué descubriste.

**Verificación:** en Excel podés revisar el total de filas de la tabla y utilizar los filtros de los encabezados para observar categorías. No supongas que un ID repetido siempre debe eliminarse sin entender el origen.

## Paso 6. Describir la actividad bancaria

1. Escribí:

> Calculá cantidad de transacciones, importe total, importe promedio e importe mediano por canal. Indicá si incluís todos los estados o solo operaciones exitosas. Ordená por cantidad de transacciones y mostrámelo en una tabla.

2. Observá qué canal tiene más operaciones.
3. Compará **cantidad** con **importe total**: ¿el canal con más operaciones también mueve el mayor importe?
4. Preguntá:

> Repetí el análisis solo para las operaciones exitosas según los valores reales de `status`. ¿Qué conclusiones cambian?

**Para registrar:** una diferencia entre el análisis de todas las operaciones y el de operaciones exitosas.

---

# Parte B. Comparative & Diagnostic Analysis

## Paso 7. Comparar el desempeño de los canales

**Pregunta:** ¿qué canal presenta más problemas operativos?

1. Escribí:

> Mostrá todos los valores que existen en `status` y explicá cuáles considerarías fallidos. Antes de calcular tasas, indicá tu criterio.

2. Revisá la clasificación propuesta. Si no estás seguro, consultá al instructor; no aceptes categorías inventadas.
3. Luego escribí:

> Con ese criterio, calculá por `channel` la cantidad total de transacciones, la cantidad fallida, la tasa de fallos en porcentaje, la mediana de `processing_time_mins` y el percentil 90 de ese tiempo. Mostrá numerador y denominador de la tasa.

4. Identificá el canal con mayor **cantidad** de fallos y el de mayor **porcentaje**.
5. Preguntá:

> ¿El canal con mayor tasa de fallos sigue siendo el peor si comparamos por separado cada `transaction_type`? Mostrá los tamaños de muestra y explicá cualquier cambio.

**Reflexión:** ¿por qué comparar porcentajes puede ser más justo que comparar cantidades? ¿Qué otras diferencias entre canales podrían influir?

---

# Parte C. Trend Analysis

## Paso 8. Analizar la evolución de las operaciones

**Pregunta:** ¿la actividad y los problemas operativos cambian con el tiempo?

1. Escribí:

> Revisá el rango de fechas disponible. Elegí una agrupación diaria o semanal que sea adecuada para la duración del dataset. Mostrá por período la cantidad de transacciones, la tasa de fallos y la mediana del tiempo de procesamiento. Explicá por qué elegiste esa agrupación.

2. Identificá períodos con cambios relevantes.
3. Profundizá:

> ¿Los cambios de volumen o de fallos ocurren en todos los canales o se concentran en alguno? Compará los períodos más diferentes y aclarame si hay períodos incompletos.

4. Registrá un cambio observado y una posible explicación **que todavía necesitaría comprobarse**.

**Atención:** no afirmes que existe estacionalidad o una tendencia de largo plazo si el archivo cubre poco tiempo.

---

# Parte D. Anomaly Detection

## Paso 9. Detectar operaciones inusuales

**Pregunta:** ¿qué transacciones merecen una revisión adicional?

1. Escribí:

> Detectá valores atípicos en `processing_time_mins` utilizando el método IQR: límite inferior Q1 - 1,5 × IQR y límite superior Q3 + 1,5 × IQR. Mostrá Q1, Q3, IQR, los límites y cuántas transacciones quedan fuera. Incluí algunos `transaction_id` como ejemplos.

2. Revisá los umbrales y la cantidad de casos.
3. Preguntá:

> Repetí la detección por canal. ¿Qué operaciones eran atípicas globalmente pero no dentro de su canal, o viceversa? Explicá la diferencia.

4. Si hay tiempo, repetí el análisis con `amount`.

**Reflexión:** ¿un tiempo inusual significa necesariamente un error? ¿Qué información adicional necesitarías para decidirlo?

> **Importante:** detectar un importe inusual no equivale a identificar fraude.

---

# Parte E. What-if Analysis

## Paso 10. Simular una mejora operativa

**Pregunta:** ¿qué pasaría si pudiéramos reducir los tiempos de procesamiento?

1. Escribí:

> Usando los tiempos reales de `processing_time_mins`, calculá los minutos acumulados de procesamiento por canal. Simulá tres escenarios donde cada tiempo se reduce 10 %, 20 % y 30 %. Compará la situación actual y cada escenario, e indicá cuántos minutos se reducirían. No modifiques los registros originales.

2. Comprobá que el escenario del 20 % reduce los minutos acumulados un 20 % cuando se aplica uniformemente.
3. Pedí una comparación más interesante:

> Compará la reducción uniforme del 20 % con un escenario donde se reducen 30 % los tiempos únicamente en los dos canales que acumulan más minutos. ¿Cuál escenario reduce más minutos? Explicá tus supuestos.

4. Anotá cuál escenario produce mayor reducción de minutos y por qué.

**Límite del análisis:** estos minutos son una suma de tiempos registrados. No prueban una reducción equivalente de tiempo de espera, personal o costos, porque pueden existir operaciones simultáneas y otras restricciones.

---

# Parte F. Business Insights

## Paso 11. Preparar una conclusión ejecutiva

1. Escribí:

> Basándote únicamente en los análisis anteriores, redactá un resumen ejecutivo con tres hallazgos cuantificados, dos limitaciones del dataset y una recomendación operativa priorizada. Para cada hallazgo indicá la métrica, el segmento y el período. Diferenciá hechos comprobados de hipótesis.

2. Leé la respuesta y comprobá que los números coincidan con las tablas previas.
3. Hacé una última pregunta crítica:

> Revisá tu propia recomendación. ¿Qué datos faltan o qué comparaciones adicionales podrían hacer que cambie? Señalá cualquier afirmación que no esté suficientemente respaldada.

4. Ajustá tu conclusión si Copilot detecta una debilidad real.

## Paso 12. Guardar y entregar

1. Volvé al libro y presioná **Ctrl + S**.
2. Guardá tus conclusiones en una hoja nueva llamada `Conclusiones` o en un documento breve.
3. Incluí:
   - Tres hallazgos con sus cifras.
   - Una comparación que haya cambiado al aplicar un filtro o una segmentación.
   - Una anomalía investigada y por qué no necesariamente es un error.
   - El resultado de un escenario What-if.
   - Una recomendación y dos limitaciones.
4. Guardá el archivo final en OneDrive.

## Lista de comprobación

- [ ] Importé el CSV en diez columnas.
- [ ] Guardé el archivo como `.xlsx` en OneDrive.
- [ ] Pude consultar los datos con Copilot.
- [ ] Revisé los identificadores duplicados y los estados.
- [ ] Comparé canales con tasas y tamaños de muestra.
- [ ] Analicé cambios a lo largo del tiempo.
- [ ] Detecté anomalías con un método explícito.
- [ ] Simulé al menos dos escenarios.
- [ ] Validé cifras y distinguí evidencia de hipótesis.
- [ ] Guardé mis conclusiones.

## Si algo no funciona

- **Todo el CSV quedó en una columna:** reimportá con delimitador coma.
- **Copilot no encuentra la tabla:** verificá que estés en el libro correcto, que los datos estén en una tabla y que el archivo esté guardado.
- **Las fechas o importes no se reconocen:** revisá los tipos de datos; avisá al instructor antes de transformar registros.
- **Copilot no genera un gráfico o no edita el libro:** continuá con la respuesta analítica en el chat; esas capacidades pueden variar y no son necesarias para completar este laboratorio.
- **Copilot devuelve cifras distintas en dos respuestas:** pedile que explicite filtros, estados, agrupaciones y método; verificá el cálculo en Excel antes de continuar.

## Fuente del dataset

[Bank Transaction Operations Analytics: sample_transactions.csv](https://github.com/akshu-69/bank-transaction-ops-analytics/blob/main/data/sample_transactions.csv)
