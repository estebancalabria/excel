# Copilot Chat en Microsoft Excel: fórmulas, análisis y visualización de datos

## Introducción

Microsoft Excel es una de las herramientas más utilizadas para organizar información, realizar cálculos y analizar datos. Sin embargo, trabajar eficientemente con grandes conjuntos de información requiere conocer distintas funciones, fórmulas y herramientas.

Por ejemplo, imaginemos que somos analistas financieros y tenemos que preparar un informe trimestral para la dirección de una empresa. Recibimos datos de diferentes departamentos y necesitamos calcular indicadores, identificar los productos más rentables, comparar los resultados entre regiones y presentar conclusiones mediante gráficos.

Tradicionalmente, tendríamos que conocer las funciones de Excel, construir fórmulas, configurar tablas dinámicas y seleccionar los gráficos adecuados. Este proceso puede consumir bastante tiempo y aumenta las posibilidades de cometer errores.

**Copilot Chat en Excel permite realizar muchas de estas tareas mediante instrucciones en lenguaje natural.** En lugar de recordar la sintaxis de una fórmula o buscar cómo configurar una herramienta, podemos describir qué queremos conseguir y pedirle a Copilot que nos ayude.

Por ejemplo:

- "Calculate the year-over-year growth rate."
- "Create a chart comparing revenue by product."
- "Summarize the top five customers by sales volume."

Copilot interpreta nuestra solicitud y puede generar fórmulas, tablas, resúmenes y visualizaciones. Además, podemos continuar conversando para modificar los resultados o pedir explicaciones sobre cómo se realizaron los cálculos.

En este material vamos a trabajar con tres capacidades principales:

1. Generar fórmulas mediante lenguaje natural.
2. Resumir y analizar información.
3. Crear visualizaciones para comunicar resultados.

---

## 1. Generar fórmulas con Copilot Chat

### ¿Por qué utilizar Copilot para crear fórmulas?

Las fórmulas son la base de muchos análisis en Excel. Nos permiten realizar operaciones matemáticas, comparar valores, aplicar condiciones y extraer información de nuestros datos.

El problema es que Excel dispone de cientos de funciones. Cada una tiene una sintaxis particular, argumentos y comportamientos que debemos conocer.

Copilot Chat nos permite describir el cálculo que necesitamos sin tener que recordar necesariamente el nombre de la función o su sintaxis.

Por ejemplo, imaginemos que tenemos una tabla de ventas con las siguientes columnas:

| Product | Quantity | Unit Price | Revenue |
|---|---:|---:|---:|
| Alpha | 10 | 25 | |
| Beta | 8 | 40 | |
| Gamma | 15 | 12 | |
| Delta | 5 | 100 | |

Necesitamos calcular los ingresos de cada operación. Sabemos que debemos multiplicar la cantidad vendida por el precio unitario, pero no queremos escribir manualmente la fórmula y copiarla en todas las filas.

Podemos pedirle a Copilot:

**Prompt:**

"Calculate total revenue for each row by multiplying quantity by unit price."

Copilot puede generar la fórmula correspondiente:

`=[@Quantity]*[@[Unit Price]]`

Al trabajar con una tabla de Excel, podemos utilizar referencias estructuradas, que hacen referencia a los nombres de las columnas en lugar de depender de direcciones como B2 y C2.

El resultado será el siguiente:

| Product | Quantity | Unit Price | Revenue |
|---|---:|---:|---:|
| Alpha | 10 | 25 | 250 |
| Beta | 8 | 40 | 320 |
| Gamma | 15 | 12 | 180 |
| Delta | 5 | 100 | 500 |

Este ejemplo muestra cómo podemos pasar de describir un cálculo a obtener una fórmula que lo implemente.

### Tipos de fórmulas que podemos generar

Copilot no está limitado a operaciones matemáticas simples. También puede ayudarnos a construir fórmulas condicionales, manipular textos y trabajar con fechas.

**A. Cálculos condicionales**

Las funciones condicionales permiten realizar cálculos solamente cuando se cumplen determinados criterios.

Algunas funciones habituales son:

- `IF`: ejecuta una operación según se cumpla o no una condición.
- `SUMIF`: suma valores que cumplen un criterio.
- `AVERAGEIF`: calcula promedios considerando una condición.

Ejemplo: queremos calcular las ventas correspondientes únicamente al producto Alpha.

Prompt:

"Calculate the total revenue only for Product Alpha."

Copilot puede proponer una fórmula utilizando `SUMIF`.

**B. Manipulación de texto**

Excel también permite combinar, extraer y limpiar información textual.

Algunas funciones habituales son:

- `CONCAT`: combina diferentes cadenas de texto.
- `LEFT`: extrae caracteres desde el comienzo de un texto.
- `RIGHT`: extrae caracteres desde el final.
- `TRIM`: elimina espacios innecesarios.

Ejemplo: tenemos dos columnas, First Name y Last Name, y queremos construir una columna Full Name.

Prompt:

"Combine the first name and last name columns into a new column called Full Name."

**C. Cálculos con fechas**

Las fechas son fundamentales para analizar ventas, entregas, vencimientos y períodos de actividad.

Algunas funciones útiles son:

- `DATEDIF`: calcula diferencias entre fechas.
- `YEAR`: obtiene el año de una fecha.
- `WORKDAY`: calcula fechas considerando días laborables.

Ejemplo: queremos conocer cuántos días hábiles transcurren entre la fecha de una orden y su entrega.

Prompt:

"Calculate the number of business days between order date and delivery date."

Copilot puede sugerir una fórmula utilizando `NETWORKDAYS`, que permite calcular la cantidad de días laborables entre dos fechas.

### Buenas prácticas al generar fórmulas

Para obtener mejores resultados, debemos considerar tres aspectos:

1. **Describir claramente el cálculo:** indicar qué valores queremos utilizar y qué resultado esperamos obtener.
2. **Revisar la fórmula generada:** comprobar que la lógica y los argumentos coincidan con el cálculo que necesitamos.
3. **Refinar mediante preguntas:** podemos solicitar modificaciones, como ignorar celdas vacías o contemplar situaciones particulares.

Por ejemplo, después de generar una fórmula podemos preguntar:

"Modify the formula to ignore blank cells."

Es importante recordar que Copilot puede interpretar incorrectamente una solicitud o proponer una fórmula que no representa exactamente nuestra lógica de negocio. Por eso, siempre debemos validar el resultado.

### Un requisito importante: preparar los datos

Para que Copilot pueda interpretar correctamente la información, debemos organizarla en una **Tabla de Excel** o en un rango compatible.

Esto significa que conviene utilizar encabezados claros, mantener una estructura consistente y evitar mezclar títulos, subtotales o información ajena al conjunto de datos.

Una buena organización de los datos facilita tanto el trabajo de Copilot como el análisis tradicional en Excel.

---

## 2. Resumir y visualizar datos con Copilot Chat

Generar cálculos es solamente una parte del análisis. Una vez que tenemos los resultados, necesitamos interpretarlos y comunicarlos.

Supongamos que tenemos información de ventas de diferentes productos, regiones y trimestres. Podemos calcular los ingresos de cada operación, pero todavía necesitamos responder preguntas como:

- ¿Qué productos generan mayores ingresos?
- ¿Qué región tiene mejor desempeño?
- ¿Cómo evolucionaron las ventas entre los distintos trimestres?
- ¿Qué productos muestran una tendencia de crecimiento?
- ¿Existen diferencias importantes entre regiones?

Para responder estas preguntas, Excel ofrece herramientas como las tablas dinámicas y los gráficos. Copilot Chat puede ayudarnos a utilizarlas sin tener que configurar manualmente cada componente.

### A. Crear tablas dinámicas

Una tabla dinámica permite resumir grandes conjuntos de datos agrupándolos por diferentes categorías y aplicando cálculos como sumas, promedios y cantidades.

Por ejemplo, imaginemos que tenemos una tabla de transacciones con estas columnas:

- Product
- Region
- Quarter
- Quantity
- Revenue

Queremos conocer los ingresos totales de cada producto en cada trimestre.

Podemos pedir:

**Prompt:**

"Create a pivot table showing total revenue by product and quarter."

Copilot puede generar una tabla dinámica que agrupe los productos y los trimestres, mostrando la suma de ingresos correspondiente a cada combinación.

Esto nos permite pasar de una lista de transacciones individuales a una vista resumida de los resultados.

La ventaja de una tabla dinámica es que podemos cambiar los criterios de agrupación. Por ejemplo, podríamos analizar los ingresos por región y trimestre, o comparar las cantidades vendidas por producto.

### B. Crear gráficos

Una vez que tenemos los datos organizados, podemos utilizar gráficos para identificar tendencias y comunicar resultados.

Excel ofrece diferentes tipos de gráficos, y la elección depende de qué queremos analizar:

- **Gráfico de columnas o barras:** permite comparar valores entre productos, regiones o categorías.
- **Gráfico de líneas:** resulta útil para observar la evolución de una métrica a lo largo del tiempo.
- **Gráfico circular:** permite mostrar la participación de diferentes categorías sobre un total.
- **Gráfico de dispersión:** permite analizar relaciones entre dos variables numéricas.

Por ejemplo, si tenemos una tabla dinámica con los ingresos por producto y trimestre, podemos pedir:

**Prompt:**

"Create a column chart comparing total revenue for each product across all quarters."

Copilot puede generar un gráfico de columnas que permita comparar los ingresos de los diferentes productos.

También podemos pedir modificaciones:

- "Add data labels to the chart."
- "Change the chart colors to match my theme."
- "Filter the chart to show only the top five products."

De esta manera, podemos mejorar progresivamente la visualización mediante instrucciones en lenguaje natural.

### C. Generar resúmenes de información

No todos los análisis necesitan terminar en un gráfico o una tabla dinámica. En muchas ocasiones, necesitamos una explicación textual que destaque los resultados más importantes.

Por ejemplo, podemos pedir:

**Prompt:**

"Summarize the top three products by total sales and highlight any trends."

Copilot puede identificar los productos con mayores ventas y generar un resumen escrito que podemos utilizar como punto de partida para un informe.

Esto resulta especialmente útil cuando tenemos que presentar conclusiones a personas que no necesitan examinar todos los datos originales.

### Buenas prácticas al resumir y visualizar

Para obtener resultados útiles, es importante definir qué queremos descubrir.

No es lo mismo pedir "Analyze my sales data" que solicitar "Compare total revenue by region and identify which region had the highest revenue in each quarter".

Cuanto más clara sea nuestra pregunta, más fácil será obtener un resultado relevante.

También debemos revisar:

- Que se hayan utilizado las columnas correctas.
- Que los cálculos sean sumas, promedios o cantidades según corresponda.
- Que el gráfico represente adecuadamente la información.
- Que los filtros no estén excluyendo datos importantes.

Copilot acelera la construcción del análisis, pero la interpretación de los resultados y su validación siguen siendo nuestra responsabilidad.

---

## 3. Ejercicio práctico: analizar información de ventas

En esta práctica vamos a utilizar Copilot Chat para transformar un conjunto de transacciones en información que podamos presentar en un informe.

### Dataset de ejemplo

Abrimos un libro de Excel y cargamos la siguiente información:

| Product | Region | Quarter | Quantity | Unit Price | Revenue |
|---|---|---|---:|---:|---:|
| Alpha | North | Q1 | 10 | 25 | 250 |
| Beta | South | Q1 | 8 | 40 | 320 |
| Gamma | East | Q1 | 15 | 12 | 180 |
| Delta | West | Q1 | 5 | 100 | 500 |
| Epsilon | North | Q2 | 20 | 8 | 160 |
| Zeta | South | Q2 | 12 | 18 | 216 |
| Eta | East | Q2 | 7 | 50 | 350 |
| Theta | West | Q2 | 25 | 6 | 150 |
| Iota | North | Q3 | 30 | 4 | 120 |
| Kappa | South | Q3 | 14 | 22 | 308 |
| Lambda | East | Q3 | 9 | 35 | 315 |
| Mu | West | Q3 | 18 | 15 | 270 |

La columna Revenue representa los ingresos de cada operación y se calcula multiplicando Quantity por Unit Price.

### Paso 1. Preparar los datos

Abrimos el archivo en Excel y verificamos que los datos estén organizados como una tabla, con encabezados claros y sin filas vacías intermedias.

Accedemos a Copilot Chat desde la cinta de opciones de Excel o el panel correspondiente.

### Paso 2. Crear una tabla dinámica

Queremos entender qué productos generan más ingresos y cómo se distribuyen las ventas entre los trimestres.

En Copilot escribimos:

"Create a pivot table showing total revenue by product and quarter."

Copilot genera una tabla dinámica. Revisamos que los productos, los trimestres y los valores de ingresos estén correctamente representados.

### Paso 3. Crear un gráfico

Ahora queremos comparar visualmente los ingresos de los productos.

Seleccionamos la tabla dinámica y solicitamos:

"Create a column chart comparing total revenue for each product across all quarters."

Copilot genera un gráfico que podemos copiar y pegar en una hoja de Excel. Luego podemos moverlo, cambiar su tamaño y modificar su presentación.

### Paso 4. Mejorar el gráfico

Podemos continuar trabajando con Copilot para mejorar la visualización.

Por ejemplo:

- "Add data labels to the chart."
- "Change the chart colors to match my theme."
- "Filter the chart to show only the top five products."

La idea es experimentar con instrucciones adicionales hasta obtener una visualización clara y apropiada para nuestro informe.

### Paso 5. Generar un resumen ejecutivo

Por último, queremos comunicar los resultados principales sin obligar al lector a revisar toda la tabla.

Solicitamos:

"Summarize the top three products by total sales and highlight any trends."

Copilot genera un resumen textual que podemos utilizar como base para las conclusiones de nuestro informe.

---

## 4. Otras posibilidades para explorar

Una vez que conocemos el funcionamiento de Copilot, podemos experimentar con diferentes preguntas sobre el mismo conjunto de datos.

Por ejemplo, podemos investigar la evolución de los ingresos mediante un gráfico de líneas, comparar las cantidades promedio vendidas por producto o región, o analizar qué regiones generaron mayores ingresos durante cada trimestre.

También podemos utilizar instrucciones para identificar operaciones con ingresos superiores a 300, ordenar productos según sus ventas, filtrar una región específica o mostrar qué porcentaje de los ingresos totales corresponde a cada producto.

Otra posibilidad es solicitar un pronóstico de ingresos para los próximos trimestres. En este caso, debemos tener presente que una proyección depende de los datos históricos y de los supuestos utilizados. No debe interpretarse automáticamente como un resultado garantizado.

Estos ejemplos permiten descubrir diferentes formas de interactuar con los datos y entender que el valor de Copilot no está solamente en generar fórmulas o gráficos, sino también en ayudarnos a formular preguntas y explorar distintas perspectivas de un mismo problema.

---

## Conclusión

Copilot Chat amplía las posibilidades de análisis de Excel al permitirnos interactuar con los datos mediante lenguaje natural.

Podemos describir un cálculo y obtener una fórmula, solicitar un resumen y generar una tabla dinámica o construir un gráfico sin tener que configurar manualmente todos sus elementos.

Sin embargo, utilizar Copilot eficazmente requiere comprender qué queremos analizar y conocer los conceptos básicos de Excel para poder evaluar sus resultados.

**El objetivo no es reemplazar nuestro conocimiento de Excel, sino utilizar la inteligencia artificial para trabajar con mayor rapidez, explorar alternativas y dedicar más tiempo a interpretar la información y tomar decisiones.**
