# Laboratorio: Analizar datos de ventas con Copilot Chat en Excel

## 1. Objetivo

En este laboratorio trabajaremos con un conjunto de datos de ventas de una empresa para aprender a utilizar Copilot Chat en Microsoft Excel. Partiremos de un libro vacío, cargaremos información, generaremos fórmulas mediante instrucciones en lenguaje natural y utilizaremos Copilot para crear tablas dinámicas, gráficos y resúmenes. Al finalizar, tendremos un pequeño informe de ventas que nos permitirá identificar los productos con mayores ingresos, comparar resultados entre trimestres y comunicar los principales hallazgos.

## 2. En este laboratorio aprenderás

- Crear un libro de Excel y organizar información en una tabla.
- Utilizar Copilot Chat para generar fórmulas a partir de instrucciones en lenguaje natural.
- Calcular ingresos automáticamente para múltiples registros.
- Crear tablas dinámicas para resumir información.
- Generar gráficos y modificarlos mediante prompts.
- Identificar los productos y períodos con mejores resultados.
- Solicitar a Copilot un resumen ejecutivo de los datos.
- Revisar y validar los resultados generados por inteligencia artificial.

---

## 3. Pasos detallados

### Paso 1. Abrir Microsoft Excel y crear un libro

Primero vamos a crear el archivo donde realizaremos nuestro análisis.

1. Abrí Microsoft Excel desde el menú Inicio de Windows. También podés utilizar Excel desde el navegador ingresando a https://www.microsoft365.com.
2. Iniciá sesión con tu cuenta de Microsoft.
3. En la pantalla inicial, seleccioná **Libro en blanco (Blank workbook)**.
4. Se abrirá una nueva planilla. Verás una cuadrícula formada por columnas identificadas con letras (A, B, C...) y filas identificadas con números (1, 2, 3...).
5. En la parte superior, buscá la opción para guardar el archivo. Guardalo con el nombre:

   `Analisis_Ventas_Copilot.xlsx`

   Si utilizás Excel de escritorio, guardalo en OneDrive. Si utilizás Excel web, el archivo normalmente se guardará automáticamente en OneDrive.

**¿Qué acabamos de hacer?**

Creamos un libro de Excel. Cada archivo de Excel se denomina libro (*workbook*) y puede contener una o varias hojas de cálculo (*worksheets*). Cada hoja está formada por celdas identificadas mediante una columna y una fila. Por ejemplo, A1 representa la primera celda de la primera columna.

### Paso 2. Cargar los datos de ventas

Ahora vamos a incorporar la información que utilizaremos durante el laboratorio.

Imaginemos que una empresa quiere analizar las ventas de diferentes productos en distintas regiones y períodos del año.

1. Seleccioná la primera celda de la planilla, identificada como **A1**.
2. Copiá el siguiente conjunto de datos completo:

```text
Product	Region	Quarter	Quantity	Unit Price
Alpha	North	Q1	10	25
Beta	South	Q1	8	40
Gamma	East	Q1	15	12
Delta	West	Q1	5	100
Epsilon	North	Q2	20	8
Zeta	South	Q2	12	18
Eta	East	Q2	7	50
Theta	West	Q2	25	6
Iota	North	Q3	30	4
Kappa	South	Q3	14	22
Lambda	East	Q3	9	35
Mu	West	Q3	18	15
```

3. Volvé a Excel.
4. Hacé clic en la celda A1.
5. Pegá los datos utilizando Ctrl + V.

Excel distribuirá automáticamente la información en diferentes columnas.

**¿Qué información tenemos?**

| Columna | Descripción |
|---|---|
| Product | Nombre del producto vendido. |
| Region | Región geográfica donde se realizó la venta. |
| Quarter | Trimestre en el que se realizó la operación. |
| Quantity | Cantidad de unidades vendidas. |
| Unit Price | Precio unitario del producto. |

Tenemos 12 operaciones de venta distribuidas en tres trimestres y cuatro regiones.

**Importante:** cada columna representa una variable y cada fila representa una operación de venta. Esta organización es fundamental para que Excel y Copilot puedan interpretar correctamente los datos.

### Paso 3. Preparar los datos como una tabla de Excel

Antes de utilizar Copilot, vamos a convertir el conjunto de datos en una tabla.

Esto es importante porque las tablas permiten organizar la información, reconocer los encabezados y extender automáticamente las fórmulas cuando agregamos nuevos registros.

1. Hacé clic en cualquier celda que contenga información.
2. Presioná Ctrl + T.
3. Aparecerá una ventana que muestra el rango de celdas seleccionado.
4. Comprobá que esté seleccionada la opción **La tabla tiene encabezados (My table has headers)**.
5. Presioná Aceptar (OK).

La información ahora tendrá formato de tabla. Probablemente veas colores alternados y pequeños botones de filtro en los encabezados.

Nuestra tabla está preparada para trabajar con Copilot.

### Paso 4. Agregar una columna para calcular los ingresos

Ahora queremos calcular cuánto dinero generó cada operación.

Para ello necesitamos multiplicar la cantidad de unidades vendidas por el precio unitario.

Antes de escribir cualquier fórmula, vamos a permitir que Copilot nos ayude.

1. Ubicá la primera columna vacía a la derecha de la tabla.
2. En la celda F1 escribí:

   `Revenue`

3. Presioná Enter.

Acabamos de agregar una nueva columna que utilizaremos para almacenar los ingresos de cada operación.

### Paso 5. Abrir Copilot Chat y generar una fórmula

Vamos a utilizar Copilot para calcular los ingresos sin tener que construir manualmente la fórmula.

1. Buscá el botón **Copilot** en la cinta de opciones de Excel.
2. Hacé clic para abrir el panel de Copilot.
3. Si tu versión ofrece diferentes modos de trabajo, seleccioná **Edit** para permitir que Copilot realice modificaciones en el libro.
4. En el cuadro de conversación, copiá y pegá el siguiente prompt:

**Prompt:**

```text
In the Revenue column, calculate the revenue for each row by multiplying Quantity by Unit Price. Apply the formula to all rows in the table. Use structured references if possible.
```

5. Presioná Enter para enviar la instrucción.
6. Revisá la respuesta de Copilot. Si propone un plan de trabajo, revisalo y autorizá su ejecución.
7. Comprobá que la columna Revenue tenga valores para todas las operaciones.

**¿Qué debería haber generado Copilot?**

Una fórmula equivalente a:

```excel
=[@Quantity]*[@[Unit Price]]
```

Esta fórmula utiliza referencias estructuradas. En lugar de referirse a posiciones como D2 y E2, identifica las columnas por sus nombres.

Como estamos trabajando con una tabla, Excel puede extender automáticamente la fórmula al resto de los registros.

**¿Qué pasa si Copilot solamente muestra la fórmula en el chat?**

En ese caso:

1. Copiá la fórmula que te proporcionó.
2. Hacé clic en la primera celda de datos de Revenue (F2).
3. Pegá la fórmula.
4. Presioná Enter.

Excel debería completar automáticamente las demás filas de la columna.

**Verificación**

Los valores esperados en Revenue son:

| Product | Revenue |
|---|---:|
| Alpha | 250 |
| Beta | 320 |
| Gamma | 180 |
| Delta | 500 |
| Epsilon | 160 |
| Zeta | 216 |
| Eta | 350 |
| Theta | 150 |
| Iota | 120 |
| Kappa | 308 |
| Lambda | 315 |
| Mu | 270 |

Si los resultados coinciden, tenemos correctamente calculados los ingresos de todas las operaciones.

### Paso 6. Consultar a Copilot cuáles son los productos más vendidos

Ya tenemos una columna con los ingresos. Ahora queremos identificar cuáles son los productos que generan más dinero.

En lugar de ordenar manualmente la información, vamos a preguntárselo a Copilot.

1. Abrí el panel de Copilot.
2. Ingresá el siguiente prompt:

**Prompt:**

```text
Identify the top three products by total Revenue. Return a table with Product and Revenue, sorted from highest to lowest. Use only the data in my workbook.
```

3. Presioná Enter.
4. Revisá la tabla que genera Copilot.

**Resultado esperado:**

| Product | Revenue |
|---|---:|
| Delta | 500 |
| Eta | 350 |
| Beta | 320 |

Copilot identificó los tres productos que generaron mayores ingresos.

**¿Qué aprendimos?**

Podemos utilizar Copilot para hacer preguntas sobre nuestros datos sin tener que construir previamente una fórmula o una tabla dinámica. En este caso, transformamos una pregunta de negocio en una consulta que produce un resultado organizado.

### Paso 7. Crear una tabla dinámica con Copilot

Ahora queremos analizar los ingresos de los productos y observar cómo se distribuyen entre los diferentes trimestres.

Para ello vamos a crear una tabla dinámica (*PivotTable*).

Una tabla dinámica permite agrupar información y realizar cálculos automáticamente. Por ejemplo, podemos sumar todos los ingresos correspondientes a un producto, a una región o a un trimestre.

1. Volvé al libro de Excel.
2. Hacé clic en cualquier celda de la tabla de ventas.
3. Abrí Copilot.
4. Asegurate de utilizar un modo que permita modificar el libro, como Edit, si está disponible.
5. Copiá y pegá el siguiente prompt:

**Prompt:**

```text
Create a PivotTable showing the sum of Revenue by Product and Quarter. Place Product in rows and Quarter in columns.
```

6. Presioná Enter.
7. Si Copilot solicita confirmar la operación, revisá la propuesta y autorizala.
8. Esperá a que genere la tabla dinámica.
9. Comprobá que aparezcan los productos, los trimestres y los ingresos correspondientes.

**¿Cómo interpretar la tabla dinámica?**

La tabla permite observar los ingresos agrupados por producto y trimestre.

Por ejemplo, podemos identificar que:

- Delta generó 500 en Q1.
- Eta generó 350 en Q2.
- Beta generó 320 en Q1.
- Lambda generó 315 en Q3.

La tabla dinámica transforma las operaciones individuales en información resumida que resulta mucho más sencilla de analizar.

**Un concepto importante:** una tabla dinámica no modifica los registros originales. Genera una representación resumida de ellos, aplicando agrupaciones y operaciones como sumas, promedios y cantidades.

### Paso 8. Crear un gráfico a partir de la tabla dinámica

Ahora que tenemos los resultados agrupados, vamos a representarlos visualmente.

Los gráficos permiten identificar diferencias y comunicar resultados de forma más sencilla.

1. Seleccioná cualquier celda de la tabla dinámica que acabamos de crear.
2. Abrí Copilot.
3. Copiá y pegá el siguiente prompt:

**Prompt:**

```text
Create a clustered column chart comparing total Revenue for each Product across all Quarters. Add a descriptive chart title.
```

4. Presioná Enter.
5. Revisá el gráfico generado.
6. Si Copilot solicita autorización para realizar cambios, aceptalos después de revisar la propuesta.

Ahora deberías tener un gráfico de columnas que representa los ingresos de los diferentes productos.

**¿Por qué utilizamos un gráfico de columnas?**

Porque queremos comparar valores entre distintas categorías. En este caso, los productos son las categorías y los ingresos representan los valores que queremos comparar.

### Paso 9. Mejorar y modificar el gráfico mediante prompts

Una de las ventajas de Copilot es que podemos seguir trabajando sobre el resultado sin tener que configurar manualmente todas las opciones del gráfico.

Vamos a realizar tres modificaciones.

**A. Agregar etiquetas de datos**

Las etiquetas permiten visualizar los valores directamente sobre las columnas.

Prompt:

```text
Add data labels to the chart so that each column displays its Revenue value.
```

**B. Modificar los colores**

Prompt:

```text
Change the chart colors to use a professional and consistent color theme.
```

**C. Mostrar solamente los cinco productos principales**

Prompt:

```text
Filter the chart to display only the top five products by total Revenue.
```

Después de cada instrucción, revisá los cambios realizados.

**¿Qué aprendimos?**

Podemos utilizar lenguaje natural no solamente para crear un gráfico, sino también para modificar sus características y adaptar la presentación al objetivo del análisis.

### Paso 10. Analizar los ingresos por trimestre

Hasta ahora comparamos productos. Ahora vamos a cambiar nuestra perspectiva y analizar el desempeño de la empresa a lo largo del tiempo.

Queremos responder una pregunta diferente:

**¿Qué trimestre tuvo mayores ingresos?**

Para ello, vamos a pedir otra tabla dinámica.

1. Abrí Copilot.
2. Ingresá el siguiente prompt:

**Prompt:**

```text
Create a PivotTable showing total Revenue grouped by Quarter. Sort the quarters in chronological order.
```

3. Presioná Enter.
4. Revisá el resultado.

Los ingresos esperados son:

| Quarter | Total Revenue |
|---|---:|
| Q1 | 1,250 |
| Q2 | 876 |
| Q3 | 1,013 |

Podemos observar que Q1 fue el trimestre con mayores ingresos, seguido de Q3 y Q2.

### Paso 11. Crear un gráfico de evolución trimestral

Ahora queremos visualizar las diferencias entre los tres trimestres.

1. Seleccioná la tabla dinámica de ingresos por trimestre.
2. Abrí Copilot.
3. Ingresá el siguiente prompt:

**Prompt:**

```text
Create a line chart showing total Revenue by Quarter. Use the quarters on the horizontal axis and Revenue on the vertical axis. Add the title "Quarterly Revenue Analysis".
```

4. Presioná Enter.
5. Revisá el gráfico generado.

El gráfico de líneas permite observar cómo cambian los ingresos entre los trimestres.

En este caso podemos observar una caída de Q1 a Q2 y una recuperación parcial en Q3.

### Paso 12. Generar un resumen ejecutivo con Copilot

Ya tenemos fórmulas, tablas dinámicas y gráficos. El último paso consiste en transformar los resultados en una explicación que pueda incluirse en un informe.

Queremos que Copilot prepare un resumen de los principales hallazgos.

1. Abrí Copilot.
2. Copiá y pegá el siguiente prompt:

**Prompt:**

```text
Analyze the sales data in my workbook and write an executive summary of 3 to 5 sentences.

Include:
1. The three products with the highest total Revenue.
2. The total Revenue for each Quarter.
3. Which Quarter had the highest Revenue.
4. The main observations about the quarterly performance.

Use actual values from the workbook. Do not invent information or make assumptions beyond the available data.
```

3. Presioná Enter.
4. Leé el resumen generado.
5. Comprobá que los números coincidan con los resultados de las tablas dinámicas.

El resumen debería identificar a Delta, Eta y Beta como los tres productos con mayores ingresos, y a Q1 como el trimestre de mejor desempeño.

**Una consideración sobre la calidad de los datos**

Nuestro dataset tiene solamente tres trimestres y cada producto aparece una única vez. Por lo tanto, podemos comparar los resultados de los productos y los ingresos trimestrales, pero no determinar cómo evolucionaron las ventas de un mismo producto a lo largo del tiempo.

Esta limitación es importante: Copilot puede generar gráficos y resúmenes, pero la utilidad de las conclusiones depende de la calidad y estructura de los datos disponibles.

### Paso 13. Guardar el trabajo

Antes de finalizar:

1. Volvé al libro original.
2. Presioná Ctrl + S para guardar los cambios.
3. Comprobá que el archivo `Analisis_Ventas_Copilot.xlsx` esté guardado correctamente.

El laboratorio está completo.

---

## 4. En este laboratorio aprendiste

- **Preparación de datos:** cómo organizar información tabular para que las herramientas de Excel y Copilot puedan trabajar correctamente.
- **Automatización de cálculos:** cómo convertir una necesidad de negocio en una fórmula utilizando lenguaje natural.
- **Análisis descriptivo:** cómo pasar de transacciones individuales a indicadores agrupados por producto y período.
- **Exploración de información:** cómo formular preguntas para descubrir cuáles son los productos y períodos de mejor desempeño.
- **Comunicación de resultados:** cómo transformar datos en gráficos y resúmenes que facilitan la comprensión de los resultados.
- **Trabajo iterativo con IA:** cómo mejorar progresivamente un resultado mediante instrucciones adicionales.
- **Validación:** por qué es necesario verificar las fórmulas, los cálculos y las conclusiones generadas por Copilot.

**Conclusión**

Copilot Chat permite utilizar Excel de una manera diferente: en lugar de depender exclusivamente del conocimiento de fórmulas, tablas dinámicas y gráficos, podemos describir lo que necesitamos mediante instrucciones en lenguaje natural.

Sin embargo, para obtener buenos resultados necesitamos comprender qué queremos calcular, cómo están organizados los datos y cómo validar las respuestas de la inteligencia artificial.

La combinación
