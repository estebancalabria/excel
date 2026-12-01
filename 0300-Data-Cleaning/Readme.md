# Limpieza de datos en Microsoft Excel (Data Cleaning)

## 1. ¿Por qué es importante limpiar los datos?

La limpieza de datos (*Data Cleaning*) consiste en identificar y tratar errores, valores faltantes, duplicados e inconsistencias en un conjunto de datos para prepararlo para su análisis.

Es una etapa fundamental porque los resultados de un análisis dependen de la calidad de la información utilizada.

Imaginemos un archivo de ventas que contiene las siguientes situaciones:

- Una misma transacción aparece dos veces.
- Un producto figura como `Laptop`, `LAPTOP` y `laptop`.
- Algunas fechas están almacenadas como texto.
- Los importes monetarios no son reconocidos como números.
- Hay registros sin información del cliente.
- Algunas categorías tienen nombres diferentes aunque representan el mismo concepto.

Si analizamos estos datos directamente, podemos obtener resultados incorrectos. Por ejemplo, las transacciones duplicadas pueden aumentar artificialmente los ingresos, mientras que las categorías inconsistentes pueden distribuir las ventas de un mismo producto entre varios grupos.

Este problema se resume en el principio:

**Garbage In, Garbage Out (GIGO):** la calidad de los resultados depende de la calidad de los datos de entrada.

La limpieza permite preparar información confiable para realizar cálculos, crear tablas dinámicas, generar gráficos, identificar tendencias y tomar decisiones.

### La limpieza dentro del proceso de análisis

Un proceso habitual de análisis de datos incluye:

1. Data Collection: recolección de datos.
2. Data Understanding: comprensión de los datos.
3. Data Cleaning: identificación y tratamiento de problemas.
4. Data Transformation: transformación y preparación.
5. Data Analysis: análisis de la información.
6. Data Visualization: representación de resultados.
7. Reporting: comunicación de conclusiones.

La limpieza es especialmente importante antes de realizar operaciones como SUM, AVERAGE, COUNT, análisis por categorías o comparaciones temporales.

---

## 2. Principios de calidad de datos (Data Quality)

Para determinar si un conjunto de datos está preparado para el análisis, debemos evaluar diferentes dimensiones de calidad.

| Principio | Significado | Ejemplo |
|---|---|---|
| Accuracy (Exactitud) | Los valores representan correctamente la realidad. | Un precio corresponde al producto correcto. |
| Completeness (Completitud) | La información requerida está disponible. | Los campos obligatorios contienen valores. |
| Consistency (Consistencia) | Los datos siguen convenciones uniformes. | Las categorías utilizan los mismos nombres. |
| Validity (Validez) | Los valores cumplen las reglas establecidas. | Una cantidad respeta los límites definidos. |
| Uniqueness (Unicidad) | No existen registros duplicados no deseados. | Cada transacción tiene un identificador único. |
| Timeliness (Actualidad) | La información está actualizada para el propósito del análisis. | Un informe utiliza el período correcto. |

Estas dimensiones nos ayudan a evaluar la calidad de un dataset y a determinar qué aspectos necesitan atención.

---

## 3. Metodología de limpieza de datos

Trabajaremos con un proceso de cinco etapas. El objetivo es evitar modificaciones arbitrarias y asegurar que cada transformación tenga una justificación.

### 3.1 Inspect – Comprender los datos

Antes de modificar el archivo, debemos entender qué representa cada fila y qué información contiene cada columna.

Preguntas iniciales:

- ¿Qué representa cada registro?
- ¿Qué significa cada columna?
- ¿Qué campos identifican de manera única un registro?
- ¿Qué columnas contienen texto, fechas o números?
- ¿Qué reglas de negocio determinan si un valor es válido?

En Excel podemos comenzar revisando los encabezados, seleccionando `Data > Filter` y examinando los registros.

**Copilot en esta etapa:** podemos pedirle que explique la estructura de la tabla, describa sus columnas e identifique posibles problemas iniciales.

### 3.2 Detect – Identificar problemas

Una vez comprendido el dataset, debemos investigar su calidad.

Algunas preguntas útiles:

- ¿Existen registros duplicados?
- ¿Hay celdas vacías?
- ¿Los textos siguen formatos consistentes?
- ¿Las fechas son reconocidas por Excel?
- ¿Los valores numéricos están almacenados correctamente?
- ¿Existen valores fuera de los rangos esperados?

Excel ofrece filtros, formato condicional, fórmulas y tablas dinámicas para realizar estas comprobaciones.

**Copilot en esta etapa:** puede analizar la información, identificar anomalías y sugerir posibles problemas de calidad.

### 3.3 Decide – Definir las reglas de limpieza

Detectar un problema no significa que debamos modificarlo automáticamente.

Antes de actuar, debemos decidir qué resultado esperamos y qué información debemos preservar.

Por ejemplo:

- Conservar un registro por transacción, según su identificador.
- Unificar categorías equivalentes.
- Convertir valores numéricos almacenados como texto.
- Mantener los emails faltantes si no existe una fuente confiable para recuperarlos.
- Separar registros sospechosos para revisarlos.

**Copilot en esta etapa:** puede proponer alternativas y explicar sus consecuencias. La decisión final debe respetar el significado de los datos y las reglas del negocio.

### 3.4 Clean – Aplicar las transformaciones

Ejecutamos las operaciones necesarias utilizando las herramientas de Excel, fórmulas o asistencia de Copilot.

Entre las herramientas disponibles se encuentran:

- Remove Duplicates.
- Find and Replace.
- Text to Columns.
- Flash Fill.
- TRIM, CLEAN, PROPER, UPPER y LOWER.
- VALUE y NUMBERVALUE.
- XLOOKUP.
- Data Validation.
- Conditional Formatting.
- Number Format y Date Format.

**Copilot en esta etapa:** puede generar fórmulas, explicar procedimientos y, según las capacidades disponibles en la versión de Excel, ayudar a aplicar transformaciones sobre los datos.

### 3.5 Validate – Comprobar los resultados

Después de realizar las transformaciones debemos comprobar que los datos cumplen las reglas definidas.

Por ejemplo:

- Los identificadores no tienen duplicados no deseados.
- Las fechas son fechas reales de Excel.
- Los importes son valores numéricos.
- Las categorías utilizan nombres consistentes.
- Los valores faltantes están identificados.
- Los registros sospechosos fueron revisados.

**Copilot en esta etapa:** puede ayudar a revisar los resultados y detectar problemas que todavía no fueron resueltos.

---

## 4. Operaciones de limpieza de datos en Excel

A continuación se presentan los problemas más habituales y las herramientas que podemos utilizar para resolverlos.

### 4.1 Duplicate Records – Registros duplicados

**Problema**

Un mismo registro aparece más de una vez en el dataset.

| Order ID | Customer | Amount |
|---|---|---:|
| 1001 | John Smith | 250 |
| 1002 | Mary Jones | 180 |
| 1001 | John Smith | 250 |

**Solución en Excel**

Utilizar `Data > Remove Duplicates`.

1. Seleccionar la tabla.
2. Abrir Remove Duplicates.
3. Elegir las columnas que determinan si un registro es duplicado.
4. Confirmar la operación.

**Copilot:** podemos pedirle que identifique posibles duplicados y explique qué columnas conviene utilizar para detectarlos.

**Validación:** volver a comprobar los identificadores y verificar que no se hayan eliminado registros legítimos.

### 4.2 Extra Whitespace – Espacios adicionales

**Problema**

Los textos contienen espacios innecesarios al principio, al final o entre palabras.

| Original | Expected Result |
|---|---|
| ` John Smith ` | `John Smith` |
| `Mary  Jones` | `Mary Jones` |

**Solución en Excel**

Utilizar `TRIM()`:

`=TRIM(A2)`

Para eliminar caracteres no imprimibles, podemos combinarla con `CLEAN()`:

`=TRIM(CLEAN(A2))`

**Copilot:** puede generar una fórmula para limpiar una columna completa e indicar qué función corresponde utilizar.

**Validación:** comparar los textos originales y los resultados para verificar que se eliminaron los espacios innecesarios.

### 4.3 Inconsistent Capitalization – Mayúsculas y minúsculas inconsistentes

**Problema**

Un mismo nombre o categoría aparece con diferentes convenciones de capitalización.

| Original | Expected Result |
|---|---|
| `john` | `John` |
| `JOHN` | `John` |
| `Mary JONES` | `Mary Jones` |

**Solución en Excel**

Utilizar:

- `PROPER(A2)`: primera letra de cada palabra en mayúscula.
- `UPPER(A2)`: convierte todo a mayúsculas.
- `LOWER(A2)`: convierte todo a minúsculas.

Ejemplo:

`=PROPER(A2)`

**Copilot:** puede sugerir la función adecuada según el tipo de información y generar la fórmula correspondiente.

**Validación:** revisar que los nombres y categorías tengan una presentación uniforme. Tener en cuenta que PROPER no es adecuado para todas las convenciones de nombres, siglas o códigos.

### 4.4 Missing Values – Valores faltantes

**Problema**

Existen celdas vacías en columnas importantes.

| Customer | Email |
|---|---|
| John Smith | john@email.com |
| Mary Jones | |
| Peter Brown | peter@email.com |

**Solución en Excel**

- `Home > Find & Select > Go To Special > Blanks`.
- Utilizar filtros para mostrar celdas vacías.
- Aplicar `COUNTBLANK()`.

Ejemplo:

`=COUNTBLANK(B2:B100)`

**Copilot:** puede identificar columnas con valores faltantes, contar registros incompletos y sugerir estrategias para tratarlos.

**Validación:** comprobar cuántos valores faltantes permanecen y documentar cómo fueron tratados.

No debemos completar información inventando valores. Si no existe una fuente confiable, el dato debe permanecer vacío o identificarse para revisión.

### 4.5 Inconsistent Phone Formats – Formatos inconsistentes de teléfonos

**Problema**

Los teléfonos aparecen con diferentes formatos.

| Original | Expected Result |
|---|---|
| `(212) 555-0190` | `2125550190` |
| `212-555-0190` | `2125550190` |
| `2125550190` | `2125550190` |

**Solución en Excel**

Podemos utilizar `SUBSTITUTE()` para eliminar caracteres específicos.

Ejemplo:

`=SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(A2,"(",""),")",""),"-","")`

**Copilot:** puede generar fórmulas para eliminar separadores y estandarizar los valores.

**Validación:** comprobar que los teléfonos mantienen todos sus dígitos, códigos de país y ceros iniciales.

Los teléfonos deben almacenarse como texto porque no representan cantidades numéricas.

### 4.6 Inconsistent Categories – Categorías inconsistentes

**Problema**

Una misma categoría aparece escrita de diferentes maneras.

| Original | Expected Result |
|---|---|
| `consumer` | `Consumer` |
| `Consumer` | `Consumer` |
| `CONSUMER` | `Consumer` |
| `Corporate` | `Corporate` |

**Solución en Excel**

- Utilizar `PROPER()`, `UPPER()` o `LOWER()`.
- Aplicar Find and Replace.
- Crear una tabla de equivalencias.
- Utilizar Data Validation para restringir futuras entradas.

**Copilot:** puede analizar los valores únicos de una columna y proponer categorías estandarizadas.

**Validación:** utilizar filtros o una tabla dinámica para comprobar que las categorías equivalentes quedaron agrupadas.

La normalización de mayúsculas no resuelve diferencias de significado. Por ejemplo, `Consumer` e `Individual` podrían ser equivalentes o representar segmentos diferentes según el negocio.

### 4.7 Inconsistent Geographical Values – Valores geográficos inconsistentes

**Problema**

Una misma ubicación aparece con nombres completos, abreviaturas o variantes.

| Original | Expected Result |
|---|---|
| `California` | `CA` |
| `CA` | `CA` |
| `Calif.` | `CA` |
| `New York` | `NY` |

**Solución en Excel**

Crear una tabla de equivalencias (*Mapping Table*) y utilizar `XLOOKUP()`.

Ejemplo:

`=XLOOKUP(A2,Mapping[Original],Mapping[Standardized],"Review")`

**Copilot:** puede identificar variantes y ayudar a generar una tabla de equivalencias.

**Validación:** revisar los valores que devuelven `Review` y comprobar las equivalencias utilizando una referencia confiable.

### 4.8 Inconsistent Date Formats – Formatos inconsistentes de fechas

**Problema**

Las fechas aparecen con diferentes formatos o almacenadas como texto.

| Original | Expected Result |
|---|---|
| `2026-11-30` | `30/11/2026` |
| `11/30/2026` | `30/11/2026` |
| `30-Nov-2026` | `30/11/2026` |

**Solución en Excel**

Podemos utilizar:

- `Data > Text to Columns`, configurando correctamente el formato de origen.
- `DATEVALUE()` cuando Excel puede interpretar el texto.
- `DATE()` para construir fechas a partir de año, mes y día.

Una vez realizada la conversión:

`Home > Number Format > Short Date`

**Copilot:** puede identificar posibles fechas almacenadas como texto, generar fórmulas de conversión y explicar problemas de interpretación regional.

**Validación:** comprobar que Excel reconoce el contenido como una fecha real y no simplemente como texto con apariencia de fecha.

Cambiar el formato visual de una celda no convierte automáticamente un texto en fecha. También debemos tener cuidado con fechas ambiguas como `03/04/2026`, que pueden representar el 3 de abril o el 4 de marzo.

### 4.9 Numbers Stored as Text – Números almacenados como texto

**Problema**

Excel puede mostrar valores que parecen números, pero que están almacenados como texto.

| Original | Expected Result |
|---|---:|
| `'1500` | 1500 |
| `'2500` | 2500 |
| `'3200` | 3200 |

También pueden aparecer valores como:

- `$1,500`
- `1.500,00`
- `1,500.00`
- `N/A`

**Solución en Excel**

Podemos utilizar:

- `Convert to Number`, cuando Excel identifica números almacenados como texto.
- `Data > Text to Columns`.
- `VALUE()`.
- `NUMBERVALUE()` para controlar separadores decimales y de miles.

Ejemplo:

`=VALUE(A2)`

Después de convertir los valores, podemos aplicar:

`Home > Number Format > Number`

Para importes monetarios, seleccionar el formato Currency o Accounting cuando corresponda.

**Copilot:** puede identificar columnas con números almacenados como texto, generar fórmulas de conversión y ayudar a interpretar separadores decimales y de miles.

**Validación:** comprobar que los valores se pueden utilizar correctamente en operaciones como SUM y AVERAGE.

**Importante:** aplicar `Home > Number Format > Number` solamente modifica la presentación de una celda. No garantiza que un texto se haya convertido en un número. Primero debemos realizar la conversión y después establecer el formato visual.

Los valores como `N/A` requieren un tratamiento separado.

### 4.10 Invalid or Suspicious Values – Valores inválidos o sospechosos

**Problema**

Existen valores que no cumplen las reglas esperadas o que requieren revisión.

Ejemplos:

- Cantidades negativas cuando no están permitidas.
- Precios iguales a cero cuando deberían ser positivos.
- Fechas futuras en registros históricos.
- Códigos postales con longitudes incorrectas.

**Solución en Excel**

Podemos utilizar fórmulas como:

`=IF(OR(A2<0,A2>100),"Review","Valid")`

También podemos aplicar:

- Conditional Formatting.
- Filters.
- Data Validation.
- Reglas de negocio.

**Copilot:** puede proponer condiciones para detectar valores fuera de rango y generar fórmulas que identifiquen registros sospechosos.

**Validación:** revisar los registros marcados antes de corregirlos o eliminarlos.

Un valor inusual no necesariamente es incorrecto. Debemos evaluar su significado antes de modificarlo.

### 4.11 Data Validation – Validación de datos

**Problema**

Los datos ingresados no cumplen los criterios establecidos para una columna.

Por ejemplo:

- Cantidades fuera de un rango permitido.
- Fechas fuera del período esperado.
- Categorías que no pertenecen a una lista autorizada.

**Solución en Excel**

Utilizar:

`Data > Data Validation`

Podemos configurar:

- Whole Number: permitir números enteros dentro de un rango.
- Decimal: establecer límites para valores decimales.
- Date: restringir fechas.
- List: crear listas desplegables.
- Text Length: controlar la longitud de los textos.

**Copilot:** puede ayudar a definir reglas de validación, generar fórmulas y explicar qué restricciones conviene aplicar.

**Validación:** probar las reglas ingresando valores válidos e inválidos y comprobar que Excel responda correctamente.

Data Validation ayuda principalmente a controlar nuevas entradas. No corrige automáticamente los errores que ya existen en el dataset.

### 4.12 Final Quality Check – Control final de calidad

**Problema**

Después de realizar las transformaciones todavía pueden quedar problemas sin resolver.

**Solución en Excel**

Realizar una revisión general utilizando:

- `COUNTBLANK()` para valores faltantes.
- `COUNTIF()` para comprobar frecuencias.
- Remove Duplicates para verificar duplicados según las reglas definidas.
- Filters para revisar excepciones.
- PivotTables para comparar cantidades y categorías.
- Conditional Formatting para identificar anomalías.

**Copilot:** puede analizar nuevamente la tabla, resumir los problemas pendientes y ayudar a comparar el estado inicial con el resultado final.

**Validación:** confirmar que las reglas de calidad se cumplen y que no se perdieron registros legítimos durante las transformaciones.

---

## 5. Decisiones importantes durante la limpieza

No todos los problemas de datos requieren el mismo tipo de operación. Debemos distinguir entre normalizar, convertir, corregir y gestionar información faltante.

### Normalización (Normalization)

Consiste en unificar la representación de los datos sin cambiar su significado.

Ejemplos:

- `consumer`, `Consumer` y `CONSUMER` → `Consumer`.
- ` John Smith ` → `John Smith`.
- Diferentes representaciones de un teléfono → un formato uniforme.

### Conversión de tipos (Data Type Conversion)

Consiste en transformar un valor para que Excel lo reconozca con el tipo de dato correcto.

Ejemplos:

- `"1500"` como texto → `1500` como número.
- `"2026-11-30"` como texto → fecha real de Excel.
- Importes almacenados como texto → valores numéricos.

Recordemos que el tipo de dato y el formato visual son conceptos diferentes.

Por ejemplo, una celda puede tener formato Number y continuar conteniendo texto.

### Corrección de datos (Data Correction)

Consiste en modificar un valor incorrecto para que represente la información correcta.

Ejemplos:

- Corregir un código postal utilizando una fuente confiable.
- Corregir una categoría asignada equivocadamente.
- Resolver un identificador mal registrado.

### Gestión de valores faltantes (Missing Data Management)

Consiste en determinar cómo tratar la información que no está disponible.

Posibles decisiones:

- Mantener la celda vacía.
- Recuperar el valor desde una fuente confiable.
- Marcar el registro para revisión.
- Excluirlo de un análisis cuando exista una justificación.

### Eliminación de duplicados (Deduplication)

Consiste en identificar registros repetidos y decidir cuáles deben conservarse.

Antes de utilizar `Data > Remove Duplicates`, debemos definir qué columnas determinan que dos filas representan el mismo registro.

**Principio fundamental:** no debemos modificar, completar o eliminar información solamente para que el archivo se vea más ordenado. Cada transformación debe tener una justificación.

---

## 6. Buenas prácticas

Durante cualquier proceso de limpieza en Excel, debemos seguir estas recomendaciones:

1. **Conservar el archivo original:** trabajar sobre una copia del dataset.
2. **Comprender antes de modificar:** no aplicar transformaciones sin conocer el significado de los datos.
3. **Definir reglas:** establecer criterios consistentes para resolver cada problema.
4. **Evitar suposiciones:** no inventar valores ni asumir que un dato inusual es incorrecto.
5. **Preservar la información:** no eliminar registros sin una justificación.
6. **Utilizar Copilot con criterio:** revisar las fórmulas, sugerencias y transformaciones generadas por la IA.
7. **Validar los resultados:** comprobar que Excel reconoce correctamente los tipos de datos y que las operaciones produjeron los resultados esperados.
8. **Documentar los cambios:** mantener un registro de las transformaciones realizadas.

Una limpieza bien realizada no consiste simplemente en obtener una tabla visualmente ordenada. Consiste en preparar información consistente, válida y confiable para realizar análisis de datos.
