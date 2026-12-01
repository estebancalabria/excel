# Laboratorio: Análisis de ventas con Copilot Chat en Microsoft Excel

## 1. Objetivo

En este laboratorio aprenderemos a utilizar Copilot Chat en Excel para cargar y analizar datos de ventas, generar fórmulas mediante lenguaje natural, crear tablas dinámicas y gráficos, e identificar los productos con mayores ingresos y el desempeño de la empresa por trimestre.

## 2. En este laboratorio aprenderás

- Crear un libro de Excel y organizar información en una tabla.
- Utilizar Copilot para generar fórmulas mediante instrucciones en lenguaje natural.
- Calcular automáticamente los ingresos de diferentes operaciones.
- Consultar información y obtener resúmenes de un conjunto de datos.
- Crear tablas dinámicas para agrupar y analizar información.
- Generar gráficos y modificarlos mediante instrucciones.
- Comparar resultados entre productos y períodos.
- Elaborar un resumen ejecutivo a partir de los datos.
- Verificar y validar los resultados generados por inteligencia artificial.

## 3. Pasos detallados

### Paso 1. Abrir Microsoft Excel y crear un libro

Primero vamos a crear el archivo donde realizaremos nuestro análisis.

1. Abrí Microsoft Excel desde el menú Inicio de Windows. También podés utilizar Excel desde el navegador ingresando a [Microsoft 365](https://www.microsoft365.com).
2. Iniciá sesión con tu cuenta de Microsoft.
3. En la pantalla inicial, seleccioná **Libro en blanco**.
4. Se abrirá una nueva planilla. Vas a encontrar una cuadrícula formada por columnas identificadas con letras (A, B, C...) y filas identificadas con números (1, 2, 3...).
5. Buscá la opción para guardar el archivo y asignale el siguiente nombre:

   `Analisis_de_ventas_Copilot.xlsx`

6. Guardalo en OneDrive. Si utilizás Excel web, el archivo normalmente se guarda automáticamente allí.

**¿Qué acabamos de hacer?**

Creamos un libro de Excel (*workbook*). Cada archivo puede contener una o varias hojas de cálculo (*worksheets*). Cada hoja está formada por celdas identificadas mediante una columna y una fila. Por ejemplo, A1 representa la primera celda de la primera columna.

### Paso 2. Cargar los datos de ventas

Ahora vamos a incorporar la información que utilizaremos durante el laboratorio.

Imaginemos que trabajamos para una empresa que comercializa cuatro productos en diferentes regiones. La dirección quiere conocer cuáles generan mayores ingresos y cómo evolucionan las ventas a lo largo del año.

1. Seleccioná la primera celda de la planilla, identificada como **A1**.
2. Copiá el siguiente conjunto de datos completo, incluyendo los encabezados:

```text
Producto	Región	Trimestre	Cantidad	Precio unitario
Alpha	Norte	T1	10	25
Beta	Sur	T1	8	40
Gamma	Este	T1	15	12
Delta	Oeste	T1	5	100
Alpha	Este	T2	20	25
Beta	Oeste	T2	12	40
Gamma	Norte	T2	7	12
Delta	Sur	T2	6	100
Alpha	Sur	T3	30	25
Beta	Norte	T3	14	40
Gamma	Oeste	T3	9	12
Delta	Este	T3	7	100
```

3. Volvé a Excel.
4. Hacé clic en la celda A1.
5. Pegá los datos utilizando **Ctrl + V**.

Excel distribuirá automáticamente la información en diferentes columnas.

**¿Qué información tenemos?**

| Columna | Descripción |
|---|---|
| Producto | Nombre del producto comercializado. |
| Región | Región geográfica donde se realizó la venta. |
| Trimestre | Período del año en el que se realizó la operación. |
| Cantidad | Unidades vendidas. |
| Precio unitario | Precio de venta de cada unidad. |

Tenemos 12 operaciones de venta, distribuidas entre cuatro productos, cuatro regiones y tres trimestres.

**Un concepto importante:** cada columna representa una variable y cada fila representa una operación de venta. Esta organización se conoce como formato tabular y facilita el análisis de la información.

### Paso 3. Convertir los datos en una tabla de Excel

Antes de utilizar Copilot, vamos a convertir nuestro conjunto de datos en una tabla.

Las tablas de Excel permiten organizar información, reconocer encabezados y extender automáticamente las fórmulas cuando agregamos nuevos registros.

1. Hacé clic en cualquier celda que contenga información.
2. Presioná **Ctrl + T**.
3. Aparecerá una ventana que muestra el rango de celdas seleccionado.
4. Comprobá que esté seleccionada la opción **La tabla tiene encabezados**.
5. Presioná **Aceptar**.

La información ahora tendrá formato de tabla. Vas a observar colores alternados y pequeños botones de filtro en los encabezados.

Nuestra información ya está preparada para trabajar con Copilot.

### Paso 4. Agregar una columna para calcular los ingresos

Ahora queremos calcular cuánto dinero generó cada operación de venta.

Para ello necesitamos multiplicar la cantidad de unidades vendidas por el precio unitario.

1. Ubicá la primera columna vacía a la derecha de la tabla.
2. En la celda F1 escribí:

   `Ingresos`

3. Presioná Enter.

Si Excel incorpora automáticamente esta columna a la tabla, ya está lista.

Si no lo hace:

1. Hacé clic en cualquier celda de la tabla.
2. Buscá la pestaña **Diseño de tabla**.
3. Seleccioná **Cambiar tamaño de tabla**.
4. Modificá el rango para incluir la columna F, es decir, desde A1 hasta F13.
5. Confirmá los cambios.

Ahora tenemos una nueva columna llamada Ingresos que utilizaremos para calcular el valor de cada operación.

### Paso 5. Abrir Copilot y generar una fórmula

Vamos a utilizar Copilot para realizar los cálculos sin tener que construir manualmente la fórmula.

1. Buscá el botón **Copilot** en Excel. Puede aparecer en la cinta de opciones o en la parte inferior derecha de la ventana.
2. Hacé clic para abrir el panel de Copilot.
3. Si aparece un selector de modos, elegí **Edición** para permitir que Copilot modifique directamente el libro.
4. En el cuadro de conversación, copiá y pegá el siguiente prompt:

**Prompt:**

```text
En la columna Ingresos, calcula los ingresos de cada operación multiplicando la Cantidad por el Precio unitario. Aplica la fórmula a todas las filas de la tabla. Utiliza referencias estructuradas si es posible.
```

5. Presioná Enter para enviar la instrucción.
6. Revisá la propuesta de Copilot.
7. Si solicita autorización para realizar los cambios, revisá la operación y aceptala.
8. Comprobá que la columna Ingresos tenga valores para todos los registros.

**¿Qué debería haber generado Copilot?**

Una fórmula equivalente a:

```excel
=[@Cantidad]*[@[Precio unitario]]
```

Esta fórmula utiliza referencias estructuradas. En lugar de utilizar posiciones como D2 y E2, identifica las columnas por sus nombres.

Como estamos trabajando con una tabla, Excel puede extender automáticamente la fórmula al resto de los registros.

**¿Qué pasa si Copilot solamente muestra la fórmula en el chat?**

En ese caso:

1. Copiá la fórmula que te proporcionó.
2. Hacé clic en la primera celda de datos de la columna Ingresos (F2).
3. Pegá la fórmula.
4. Presioná Enter.

Excel debería completar automáticamente las demás filas de la columna.

**Verificación**

Los valores esperados son:

| Producto | Trimestre | Ingresos |
|---|---|---:|
| Alpha | T1 | 250 |
| Beta | T1 | 320 |
| Gamma | T1 | 180 |
| Delta | T1 | 500 |
| Alpha | T2 | 500 |
| Beta | T2 | 480 |
| Gamma | T2 | 84 |
| Delta | T2 | 600 |
| Alpha | T3 | 750 |
| Beta | T3 | 560 |
| Gamma | T3 | 108 |
| Delta | T3 | 700 |

Si los resultados coinciden, tenemos correctamente calculados los ingresos de todas las operaciones.

### Paso 6. Consultar cuáles son los productos que generan mayores ingresos

Ya tenemos calculados los ingresos de cada operación. Ahora queremos identificar cuáles son los productos que generan más dinero para la empresa.

En lugar de ordenar manualmente la información, vamos a preguntárselo a Copilot.

1. Abrí el panel de Copilot.
2. Si querés obtener una respuesta sin modificar el libro, podés utilizar el modo Chat.
3. Ingresá el siguiente prompt:

**Prompt:**

```text
Identifica los tres productos con mayores ingresos totales. Agrupa los resultados por Producto, suma todos sus Ingresos y presenta una tabla ordenada de mayor a menor. Utiliza únicamente los datos de mi libro.
```

4. Presioná Enter.
5. Revisá la respuesta generada.

**Resultado esperado:**

| Producto | Ingresos totales |
|---|---:|
| Delta | 1.800 |
| Alpha | 1.500 |
| Beta | 1.360 |

Copilot identificó los tres productos con mayores ingresos.

**¿Qué aprendimos?**

Podemos utilizar Copilot para realizar consultas sobre nuestros datos sin necesidad de construir previamente una fórmula o una tabla dinámica. En este caso, transformamos una pregunta de negocio en una instrucción que produce un resultado organizado.

### Paso 7. Crear una tabla dinámica con Copilot

Ahora queremos analizar los ingresos de los diferentes productos y observar cómo se distribuyen entre los trimestres.

Para ello vamos a crear una **tabla dinámica** (*PivotTable*).

Una tabla dinámica permite agrupar información y realizar cálculos automáticamente. Por ejemplo, podemos sumar todos los ingresos correspondientes a un producto, una región o un trimestre.

1. Volvé a la hoja donde se encuentran los datos originales.
2. Hacé clic en cualquier celda de la tabla de ventas.
3. Abrí Copilot.
4. Seleccioná el modo **Edición**, si está disponible.
5. Copiá y pegá el siguiente prompt:

**Prompt:**

```text
Crea una tabla dinámica en una hoja nueva que muestre la suma de Ingresos por Producto y Trimestre. Coloca los productos en las filas y los trimestres en las columnas. Incluye los totales generales por fila y columna.
```

6. Presioná Enter.
7. Si Copilot presenta un plan de trabajo, revisalo y autorizá su ejecución.
8. Comprobá que se haya generado la tabla dinámica.

**¿Cómo interpretar la tabla dinámica?**

La tabla nos permitirá observar cuánto dinero generó cada producto en cada trimestre.

Por ejemplo, podremos identificar que:

- Alpha generó 250 en T1, 500 en T2 y 750 en T3.
- Beta generó 320 en T1, 480 en T2 y 560 en T3.
- Delta generó 500 en T1, 600 en T2 y 700 en T3.

**Resultado esperado:**

| Producto | T1 | T2 | T3 | Total general |
|---|---:|---:|---:|---:|
| Alpha | 250 | 500 | 750 | 1.500 |
| Beta | 320 | 480 | 560 | 1.360 |
| Gamma | 180 | 84 | 108 | 372 |
| Delta | 500 | 600 | 700 | 1.800 |
| **Total general** | **1.250** | **1.664** | **2.118** | **5.032** |

**Un concepto importante:** una tabla dinámica no modifica los registros originales. Genera una representación resumida de ellos, aplicando agrupaciones y operaciones como sumas, promedios y cantidades.

### Paso 8. Crear un gráfico a partir de la tabla dinámica

Ahora que tenemos los resultados agrupados, vamos a representarlos visualmente.

Los gráficos permiten identificar diferencias y comunicar resultados de forma más sencilla.

1. Seleccioná cualquier celda de la tabla dinámica que acabamos de crear.
2. Abrí Copilot.
3. Copiá y pegá el siguiente prompt:

**Prompt:**

```text
Crea un gráfico de columnas agrupadas que compare los Ingresos de cada Producto en los distintos Trimestres. Utiliza los trimestres como series y los productos como categorías. Agrega un título descriptivo.
```

4. Presioná Enter.
5. Revisá el gráfico generado.
6. Si Copilot solicita autorización para realizar cambios, aceptalos después de revisar la propuesta.

Ahora deberías tener un gráfico que permite comparar los ingresos de los cuatro productos durante los tres trimestres.

**¿Por qué utilizamos un gráfico de columnas?**

Porque queremos comparar valores entre diferentes categorías. En este caso, los productos son las categorías y los ingresos representan los valores que queremos comparar. Las distintas columnas permiten observar cómo evolucionó cada producto entre los trimestres.

### Paso 9. Mejorar y modificar el gráfico mediante prompts

Una de las ventajas de Copilot es que podemos seguir trabajando sobre un resultado sin tener que configurar manualmente todas las opciones del gráfico.

Vamos a realizar tres modificaciones.

**A. Agregar etiquetas de datos**

Las etiquetas permiten visualizar los valores directamente sobre las columnas.

Prompt:

```text
Agrega etiquetas de datos al gráfico para mostrar el valor de los Ingresos de cada columna.
```

**B. Modificar los colores**

Prompt:

```text
Cambia los colores del gráfico por una paleta profesional y consistente. Mantén colores diferentes para identificar cada trimestre.
```

**C. Mostrar solamente los tres productos con mayores ingresos**

Prompt:

```text
Filtra el gráfico para mostrar solamente los tres productos con mayores Ingresos totales. Mantén el orden de mayor a menor.
```

Después de cada instrucción, revisá los cambios realizados.

**¿Qué aprendimos?**

Podemos utilizar lenguaje natural no solamente para crear un gráfico, sino también para modificar sus características y adaptar su presentación al objetivo del análisis.

### Paso 10. Analizar los ingresos por trimestre

Hasta ahora comparamos productos. Ahora vamos a cambiar nuestra perspectiva y analizar el desempeño de la empresa a lo largo del tiempo.

Queremos responder una nueva pregunta:

**¿Qué trimestre tuvo mayores ingresos?**

Para ello, vamos a crear otra tabla dinámica.

1. Volvé a la hoja original de ventas.
2. Hacé clic en cualquier celda de la tabla.
3. Abrí Copilot en modo Edición.
4. Ingresá el siguiente prompt:

**Prompt:**

```text
Crea una tabla dinámica en una hoja nueva que muestre la suma de Ingresos agrupada por Trimestre. Ordena los trimestres cronológicamente y agrega el total general.
```

5. Presioná Enter.
6. Revisá y autorizá la operación si Copilot lo solicita.

**Resultados esperados:**

| Trimestre | Ingresos totales |
|---|---:|
| T1 | 1.250 |
| T2 | 1.664 |
| T3 | 2.118 |
| **Total general** | **5.032** |

Podemos observar que T3 fue el trimestre con mayores ingresos, seguido de T2 y T1.

### Paso 11. Crear un gráfico de evolución trimestral

Ahora queremos visualizar los cambios en los ingresos entre los tres trimestres.

1. Seleccioná la tabla dinámica de ingresos por trimestre.
2. Abrí Copilot.
3. Ingresá el siguiente prompt:

**Prompt:**

```text
Crea un gráfico de líneas que muestre la evolución de los Ingresos totales por Trimestre. Utiliza los trimestres en el eje horizontal y los Ingresos en el eje vertical. Agrega el título "Evolución de ingresos trimestrales".
```

4. Presioná Enter.
5. Revisá el gráfico generado.

El gráfico de líneas permite observar cómo cambian los ingresos a lo largo del tiempo.

En este caso, podemos observar un crecimiento de T1 a T2 y una nueva mejora de T2 a T3.

### Paso 12. Generar un resumen ejecutivo con Copilot

Ya tenemos fórmulas, tablas dinámicas y gráficos. El último paso consiste en transformar los resultados en una explicación que pueda incluirse en un informe.

Queremos que Copilot prepare un resumen de los principales hallazgos.

1. Abrí Copilot.
2. Seleccioná el modo Chat para obtener una respuesta textual.
3. Copiá y pegá el siguiente prompt:

**Prompt:**

```text
Analiza los datos de ventas de mi libro y redacta un resumen ejecutivo de entre 3 y 5 oraciones.

Incluye:
1. Los tres productos con mayores ingresos totales.
2. Los ingresos totales de cada trimestre.
3. Qué trimestre tuvo el mejor desempeño.
4. Las principales observaciones sobre la evolución de los ingresos.

Utiliza los valores reales del libro. No inventes información ni realices suposiciones que no estén respaldadas por los datos.
```

4. Presioná Enter.
5. Leé el resumen generado.
6. Comprobá que los números coincidan con los resultados de las tablas dinámicas.

El resumen debería identificar a Delta, Alpha y Beta como los tres productos con mayores ingresos, y a T3 como el trimestre de mejor desempeño.

**Una consideración sobre la calidad de los datos**

Nuestro conjunto de datos contiene tres trimestres y registra las ventas de los mismos cuatro productos en cada período. Esto permite comparar la evolución de los ingresos de cada producto y del negocio en su conjunto.

Sin embargo, solamente tenemos tres períodos de información. No sería suficiente para establecer conclusiones sólidas sobre tendencias de largo plazo o realizar pronósticos confiables.

Esta limitación es importante: Copilot puede generar gráficos y resúmenes, pero la calidad de las conclusiones depende de la cantidad, la estructura y la calidad de los datos disponibles.

### Paso 13. Guardar el trabajo

Antes de finalizar:

1. Volvé al libro original.
2. Presioná **Ctrl + S** para guardar los cambios.
3. Comprobá que el archivo `Analisis_de_ventas_Copilot.xlsx` esté guardado correctamente.
4. Verificá que se hayan conservado las hojas con los datos y los análisis realizados.

El laboratorio está completo.

---

## 4. Ejercicios adicionales para explorar

Una vez finalizados los pasos anteriores, podemos continuar experimentando con Copilot y el mismo conjunto de datos.

Los siguientes prompts son ejemplos de otras preguntas que podemos realizar:

**A. Analizar los ingresos por región**

```text
Crea una tabla dinámica que muestre los Ingresos totales por Región. Ordena las regiones de mayor a menor.
```

**B. Analizar las cantidades vendidas**

```text
Calcula la cantidad promedio de unidades vendidas por Producto. Presenta los resultados en una tabla ordenada de mayor a menor.
```

**C. Identificar operaciones importantes**

```text
Resalta las filas de la tabla donde los Ingresos sean superiores a 300.
```

**D. Visualizar la participación de cada producto**

```text
Crea un gráfico circular que muestre qué porcentaje de los Ingresos totales corresponde a cada Producto.
```

**E. Explorar la evolución de cada producto**

```text
Analiza la evolución de los Ingresos de cada Producto entre T1, T2 y T3. Identifica cuáles tuvieron crecimiento y cuáles tuvieron una disminución en algún período.
```

Estos ejercicios permiten explorar otras formas de resumir, filtrar y visualizar información. No es necesario realizarlos todos: el objetivo es experimentar con diferentes preguntas y observar cómo Copilot puede ayudarnos a resolverlas.

---

## 5. En este laboratorio aprendiste

- **Preparación de información:** cómo organizar un conjunto de datos para facilitar su procesamiento y análisis.
- **Fórmulas y cálculos:** cómo transformar una necesidad del negocio en una operación de Excel mediante instrucciones en lenguaje natural.
- **Análisis de desempeño:** cómo identificar los productos que generan mayores ingresos y comparar períodos.
- **Tablas dinámicas:** cómo resumir operaciones individuales para obtener indicadores agrupados.
- **Visualización de información:** cómo utilizar gráficos para comunicar comparaciones y tendencias.
- **Interacción con inteligencia artificial:** cómo refinar resultados y realizar nuevas consultas sobre la misma información.
- **Pensamiento crítico:** cómo comprobar que los resultados de Copilot sean correctos y reconocer las limitaciones de los datos.

### Conclusión

Copilot Chat permite utilizar Excel de una manera diferente. En lugar de depender exclusivamente del conocimiento de fórmulas, tablas dinámicas y gráficos, podemos describir lo que necesitamos mediante instrucciones en lenguaje natural.

Sin embargo, utilizar inteligencia artificial no elimina la necesidad de comprender los datos. Para obtener buenos resultados tenemos que saber qué queremos calcular, cómo está organizada la información y cómo validar las respuestas.

**El verdadero valor de Copilot no está solamente en automatizar tareas de Excel, sino en ayudarnos a explorar la información, responder preguntas de negocio y dedicar más tiempo a interpretar los resultados y tomar decisiones.**
