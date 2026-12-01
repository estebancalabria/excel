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

Ahora queremos
