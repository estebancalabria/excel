# LAB-0500 - Integración de datos con Copilot y Power Query

## Objetivo

Integrar información procedente de tres libros de Excel utilizando Copilot y Power Query, para construir un conjunto de datos consolidado que pueda reutilizarse en actividades posteriores de fórmulas, visualización y análisis.

El ejercicio está diseñado para mostrar una nueva manera de trabajar con información: en lugar de realizar manualmente todas las operaciones de importación, limpieza y combinación, describimos el resultado que necesitamos y utilizamos inteligencia artificial para ayudarnos a construir el proceso.

## 1. Escenario de negocio

Un banco recibe información de diferentes áreas de la organización.

Cada área administra sus propios archivos:

- Operaciones: registra las transacciones realizadas.
- Clientes: contiene información sobre los clientes y sus segmentos.
- Productos: contiene el catálogo de productos y servicios financieros.

El equipo de análisis necesita reunir esta información para comprender mejor la actividad del banco.

Actualmente, para obtener una visión integral, un analista podría tener que abrir los tres archivos, copiar y pegar información, buscar coincidencias entre identificadores, corregir inconsistencias y construir una tabla consolidada.

Este procedimiento puede funcionar una vez, pero se vuelve repetitivo cuando los archivos se actualizan.

### El desafío

¿Cómo podemos integrar la información de los tres archivos y construir un conjunto de datos reutilizable sin realizar manualmente todo el proceso?

La solución que vamos a explorar utiliza Excel, Copilot y Power Query.

## 2. Archivos de origen

Trabajaremos con tres libros de Excel independientes.

| Archivo | Contenido | Registros |
|---|---|---:|
| 01_Operaciones.xlsx | Operaciones bancarias | 800 |
| 02_Clientes.xlsx | Información de clientes | 100 |
| 03_Productos.xlsx | Catálogo de productos | 8 |

Los tres archivos contienen información ficticia. No se utilizarán datos personales ni información real del banco.

### 2.1. Operaciones

Contiene el registro de las operaciones realizadas.

Cada operación tiene un identificador propio y referencias a un cliente y un producto.

Columnas:

- OperationID
- OperationDate
- ClientID
- ProductID
- Branch
- OperationType
- AmountBOB
- Status
- Channel

### 2.2. Clientes

Contiene información complementaria sobre los clientes.

Columnas:

- ClientID
- CustomerName
- Segment
- Region
- CustomerSince

### 2.3. Productos

Contiene el catálogo de productos financieros.

Columnas:

- ProductID
- ProductName
- ProductCategory

## 3. Comprender cómo se relacionan los archivos

Antes de integrar información, necesitamos identificar qué columnas permiten relacionar las tablas.

En nuestro caso:

- ClientID identifica al cliente.
- ProductID identifica al producto.
- OperationID identifica la operación.

La tabla de operaciones contiene las referencias a los clientes y productos, pero no toda su información descriptiva.

Por eso necesitamos incorporar los datos de las otras dos tablas.

La relación será:

**Operaciones → Clientes**

Utilizaremos ClientID para incorporar el nombre, segmento, región y fecha de alta del cliente.

**Operaciones → Productos**

Utilizaremos ProductID para incorporar el nombre y la categoría del producto.

El resultado será una tabla que contenga la información de las operaciones junto con los datos descriptivos de clientes y productos.

Esta operación se conoce como combinar consultas (*Merge*). No debemos confundirla con anexar consultas (*Append*), que se utiliza para agregar filas de diferentes tablas.

## 4. Preparación del entorno

Vamos a trabajar en Excel para la Web con Microsoft 365.

### Paso 1. Guardar los archivos

1. Descargá los tres libros de práctica.
2. Abrí OneDrive empresarial.
3. Creá una carpeta llamada `0500-Data-Integration`.
4. Subí los tres archivos a esa carpeta.

La estructura debería quedar así:

```text
0500-Data-Integration/
├── 01_Operaciones.xlsx
├── 02_Clientes.xlsx
└── 03_Productos.xlsx
```

### Paso 2. Verificar las fuentes

Abrí cada archivo y comprobá que contiene los datos esperados.

Verificá especialmente:

- Que las columnas tengan encabezados.
- Que las fechas sean fechas.
- Que los importes sean numéricos.
- Que los identificadores estén presentes.
- Que las tablas tengan nombres definidos.

Los nombres esperados de las tablas son:

| Archivo | Nombre de tabla |
|---|---|
| 01_Operaciones.xlsx | tblOperaciones |
| 02_Clientes.xlsx | tblClientes |
| 03_Productos.xlsx | tblProductos |

### Paso 3. Crear el libro de destino

En Excel para la Web, creá un libro nuevo llamado:

`04_Datos_Integrados.xlsx`

Guardalo en la misma carpeta de OneDrive.

Este será nuestro espacio de trabajo. Los archivos originales permanecerán separados.

## 5. Comprender el procedimiento tradicional

Antes de utilizar Copilot, vamos a mostrar brevemente cómo se resolvería este problema utilizando directamente Power Query.

No vamos a realizar todo el procedimiento manualmente. El objetivo es reconocer la herramienta y comprender qué operaciones necesitamos.

### Paso 1. Abrir Power Query

En Excel:

1. Entrá en la pestaña Datos.
2. Seleccioná Obtener datos.
3. Explorá las opciones de importación.
4. Identificá la posibilidad de importar desde un libro de Excel.
5. Identificá la opción para iniciar el Editor de Power Query.

### Paso 2. Importar las fuentes

Tradicionalmente, tendríamos que conectarnos con cada uno de los tres archivos.

Después seleccionaríamos las tablas que contienen la información.

### Paso 3. Transformar y combinar

Dentro del Editor de Power Query podríamos:

- Revisar los tipos de datos.
- Corregir inconsistencias.
- Eliminar duplicados con un criterio definido.
- Combinar las operaciones con los clientes.
- Combinar el resultado con los productos.

### Paso 4. Cargar el resultado

Finalmente, cargaríamos la consulta en Excel para utilizarla en nuestros análisis.

**La idea importante:** todas estas operaciones pueden realizarse desde la interfaz gráfica, pero necesitamos conocer los pasos y ejecutarlos.

Ahora vamos a explorar una alternativa: pedirle a Copilot que construya el proceso.

## 6. Resolver el problema con Copilot

Vamos a utilizar Copilot en Excel para la Web y su habilidad Get Data.

Esta funcionalidad permite describir los datos que necesitamos y solicitar que Copilot conecte y transforme las fuentes mediante Power Query.

El resultado es una consulta que podemos inspeccionar, modificar y actualizar.

### Paso 1. Abrir Copilot

En el libro `04_Datos_Integrados.xlsx`:

1. Abrí Copilot.
2. Buscá la opción de habilidades (*Skills*).
3. Identificá la habilidad **Get Data**.
4. Si está disponible, seleccionála.

Si no aparece en el menú, probá describir directamente la tarea en el panel de Copilot. La disponibilidad de las experiencias puede depender de la cuenta y de la implementación de Microsoft 365.

### Paso 2. Describir el resultado esperado

Nuestro objetivo no es copiar los datos de tres archivos en una misma hoja.

Queremos construir un proceso de integración utilizando Power Query.

Pegá este prompt:

```text
Necesito integrar información procedente de tres libros de Excel
almacenados en mi OneDrive.

Los archivos son:

- 01_Operaciones.xlsx
- 02_Clientes.xlsx
- 03_Productos.xlsx

Quiero construir una consulta de Power Query que genere una
tabla consolidada de operaciones bancarias.

La tabla principal es tblOperaciones.

Necesito incorporar la información de clientes utilizando
ClientID y la información de productos utilizando ProductID.

El resultado debe contener los datos originales de las
operaciones y los siguientes datos adicionales:

- CustomerName
- Segment
- Region
- ProductName
- ProductCategory

Utilizá combinaciones externas izquierdas (Left Outer),
de manera que se conserven todas las operaciones originales.

Quiero que el proceso sea reutilizable y que las consultas
puedan actualizarse cuando cambien los archivos de origen.

Antes de ejecutar las transformaciones, identificá las
fuentes y explicame el plan de integración.

No inventes datos ni completes identificadores faltantes.
Si no podés acceder a alguno de los archivos, indicame cuál.
```

Si Copilot solicita seleccionar archivos, elegí los tres libros de la carpeta de OneDrive.

Revisá el plan propuesto antes de permitir que continúe.

> [!NOTE]
> Nota: La posibilidad de actualizar automáticamente los datos desde los archivos originales depende de cómo Copilot resuelva la conexión. Si utiliza tablas intermedias dentro del libro de destino, será necesario actualizar esas tablas para reflejar los cambios de los archivos originales.

### Paso 3. Solicitar la limpieza de los datos

Los archivos de práctica contienen algunas inconsistencias intencionales.

Queremos que el proceso las identifique y proponga una solución.

Una vez que las fuentes estén disponibles, utilizá este segundo prompt:

```text
Ahora revisá la calidad de los datos antes de finalizar
la integración.

Buscá:

- Identificadores de operaciones duplicados.
- Nombres de sucursales con diferencias de escritura.
- Espacios adicionales en segmentos y regiones.
- Estados de operación vacíos.
- Diferencias en los tipos de datos.

Aplicá las siguientes reglas:

1. Eliminá únicamente registros que sean duplicados exactos
   de una misma operación, verificando OperationID y el resto
   de los campos.

2. Normalizá los nombres de sucursales, segmentos y regiones,
   conservando su significado.

3. Reemplazá los estados vacíos por "Sin informar".
   No intentes inferir cuál debería ser el estado.

4. Verificá que los importes sean numéricos y las fechas
   tengan el tipo de dato correcto.

Antes de aplicar los cambios, explicame qué inconsistencias
encontraste y qué transformaciones proponés.
```

Revisá las propuestas. No aceptes automáticamente una limpieza que pueda eliminar información válida.

### Paso 4. Verificar el resultado de la integración

Cuando las transformaciones estén definidas, solicitá:

```text
Finalizá la integración y cargá el resultado en Excel como
una tabla llamada tblOperacionesConsolidadas.

La tabla debe contener:

- OperationID
- OperationDate
- ClientID
- CustomerName
- Segment
- Region
- ProductID
- ProductName
- ProductCategory
- Branch
- OperationType
- AmountBOB
- Status
- Channel

Conservá los tipos de datos adecuados.

Mantené las consultas de origen y las transformaciones
organizadas, para que podamos inspeccionarlas y actualizarlas.

Al finalizar, indicame:

- Cuántos registros se obtuvieron.
- Cuántos identificadores de operación únicos existen.
- Si quedaron operaciones sin correspondencia con clientes.
- Si quedaron operaciones sin correspondencia con productos.
- Qué transformaciones se aplicaron.
```

## 7. Inspeccionar el trabajo realizado por Copilot

Copilot construyó el proceso de integración, pero eso no significa que debamos aceptar el resultado sin revisarlo.

Vamos a inspeccionar brevemente cómo resolvió el problema.

### Paso 1. Revisar el proceso

Abrí el Editor de Power Query e identificá las fuentes de datos utilizadas, las consultas disponibles y los pasos de transformación.

La organización puede variar según cómo Copilot haya resuelto la conexión y la integración de los archivos.

### Paso 2. Comprender las transformaciones

Verificá que las operaciones se hayan relacionado con clientes mediante `ClientID` y con productos mediante `ProductID`, utilizando combinaciones externas izquierdas (*Left Outer*).

Identificá las principales transformaciones realizadas: limpieza de textos, eliminación de duplicados, tratamiento de valores faltantes y corrección de tipos de datos.

### Paso 3. Validar el resultado

Revisá que la tabla consolidada contenga las columnas solicitadas, que no haya operaciones sin correspondencia con clientes o productos y que los tipos de datos sean correctos.

**Idea clave:** Copilot nos ayuda a construir el proceso, pero necesitamos comprender qué hizo y validar que el resultado sea correcto.

## 8. Resultado del laboratorio

Al finalizar tendremos:

- Tres fuentes independientes.
- Consultas que permiten acceder a las fuentes.
- Transformaciones registradas.
- Una integración entre operaciones, clientes y productos.
- Una tabla consolidada lista para analizar.

El resultado será el conjunto de datos que utilizaremos en los siguientes laboratorios.

### ¿Qué podremos hacer con esta información?

**Fórmulas**

Agregar cálculos e indicadores utilizando Copilot y las funciones de Excel.

**Visualización**

Construir gráficos para comprender la evolución de las operaciones y comparar productos y sucursales.

**Análisis**

Investigar el comportamiento de los clientes, los segmentos, los productos y los estados de las operaciones.

**Dashboard**

Construir una vista consolidada que permita explorar la información utilizando filtros y segmentaciones.

## 9. Reflexión final

En este ejercicio resolvimos un problema que tradicionalmente requería conocer y ejecutar diferentes operaciones de Excel y Power Query.

La nueva experiencia consiste en describir el resultado esperado, utilizar Copilot para construir el proceso y revisar críticamente lo que produjo.

Esto no significa que ya no necesitemos conocer Excel o Power Query.

Al contrario: conocer las herramientas nos permite formular mejores pedidos, reconocer las posibilidades de la tecnología y validar los resultados.

**El cambio no consiste en dejar de utilizar Excel. Consiste en ampliar nuestra capacidad para trabajar con información utilizando Excel e inteligencia artificial.**

---

## Documentación oficial

- [Get Data skill en Excel para la Web – Microsoft Excel Blog](https://techcommunity.microsoft.com/blog/ExcelBlog/whats-new-in-excel-october-2026/4549758)
- [Introducción a Copilot en Excel](https://support.microsoft.com/en-us/excel/copilot/get-started-with-copilot-in-excel)
- [Importar datos de otro libro con Copilot](https://support.microsoft.com/es-es/excel/copilot/import-data-from-another-excel-file-with-copilot-in-excel)
- [Acerca de Power Query en Excel](https://support.microsoft.com/en-us/excel/about-power-query-in-excel)
- [Combinar consultas con Power Query](https://learn.microsoft.com/es-es/power-query/merge-queries-overview)
