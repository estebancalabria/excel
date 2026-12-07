# Resumen del repositorio: Excel y Copilot

## 1. Descripción general

Este repositorio reúne materiales de capacitación para analistas y usuarios de negocio que trabajan con datos en Microsoft Excel. El foco es combinar las funciones de Excel con Microsoft 365 Copilot para preparar, limpiar, explorar, analizar, visualizar e integrar datos.

No es una aplicación ni un proyecto de software ejecutable: el contenido consiste principalmente en guías en Markdown, laboratorios, datasets para ejercicios, presentaciones y archivos de Excel. Los participantes trabajan sobre todo en Excel para Microsoft 365 o Excel para la Web; Power Query se utiliza para preparar y relacionar fuentes de datos.

El recorrido didáctico va desde tareas individuales de análisis con Copilot hasta la preparación e integración repetible de varias tablas. El material también enfatiza que las respuestas de la IA deben revisarse: hay que comprobar los datos utilizados, los filtros, los cálculos, las suposiciones y las conclusiones antes de tomar decisiones.

## 2. Objetivos generales

Los objetivos están enumerados en `Objetivos.md`:

- Promover el análisis de datos con mayor autonomía (*Self-Service Analytics*).
- Reducir tareas manuales repetitivas, como filtrar, copiar y pegar o construir tablas dinámicas.
- Preparar datasets reutilizables para distintos análisis.
- Avanzar hacia reportes y dashboards que puedan generarse y actualizarse.
- Introducir fundamentos de ingeniería de datos, preparación y transformación.
- Fortalecer la calidad de los datos y la confiabilidad de los controles operativos.
- Encontrar oportunidades para optimizar procesos de negocio y reducir tareas repetitivas que afectan a los clientes.

El programa `Programas/Copilot-data-analys-la-paz.md` complementa esos objetivos con un temario fundacional: capacidades y limitaciones de Copilot, fórmulas, resúmenes, tablas dinámicas, gráficos, limpieza de datos, prompts y validación de resultados.

## 3. Estructura del repositorio

```text
.
├── README.md
├── RESUMEN-DEL-REPOSITORIO.md
├── Objetivos.md
├── Programas/
│   └── Copilot-data-analys-la-paz.md
├── 0100-Copilot-Formula-Visualization/
│   ├── Readme.md
│   └── Labs/
│       └── LAB-0100-Copilot-Formula-Visualization.md
├── 0200-Data-Visualization/
│   ├── Readme.md
│   ├── Links.md
│   ├── Excel-Data-Visualization.pdf
│   └── Excel-Data-Visualization.pptx
├── 0300-Data-Cleaning/
│   ├── Readme.md
│   ├── Links.md
│   ├── Excel-Data-Clieaning.pdf
│   ├── Excel-Data-Clieaning.pptx
│   ├── Data/
│   │   ├── Readme.md
│   │   ├── messy-customers-1000.csv
│   │   ├── messy-customers-1000.json
│   │   ├── messy-customers-1000.sql
│   │   └── messy-customers-1000.xlsx
│   └── Labs/
│       └── LAB-0100-Clean-Data.md
├── 0400-Data-Analysis/
│   ├── Readme.md
│   ├── Excel-Data-Analytics.pdf
│   ├── Excel-Data-Analytics.pptx
│   ├── data/
│   │   └── sample_transactions.csv
│   └── Lab/
│       └── LAB-0100-Data-Analysis.md
└── 0500-Data-Integration-Power-Query/
    ├── Readme.md
    ├── Data/
    │   ├── 01_Operaciones.xlsx
    │   ├── 01_Operaciones.xlsx.prompt
    │   ├── 02_Clientes.xlsx
    │   ├── 02_Clientes.xlsx.prompt
    │   ├── 03_Productos.xlsx
    │   ├── 03_Productos.xlsx.prompt
    │   └── 04_Datos_Integrados.xlsx
    └── Labs/
        └── LAB-100-Copilot-Power-Query/
            ├── Readme.md
            └── Trobleshoot-Solution.md
```

La mayor parte de los nombres de módulos y conceptos están en inglés; las explicaciones y los pasos de los laboratorios están principalmente en español. Algunos laboratorios usan voseo, por ejemplo, “seleccioná” y “hacé”.

## 4. Contenido por módulo

### 0100 — Copilot, fórmulas y visualización

**Guía:** `0100-Copilot-Formula-Visualization/Readme.md`
**Laboratorio:** `0100-Copilot-Formula-Visualization/Labs/LAB-0100-Copilot-Formula-Visualization.md`

La guía presenta Copilot Chat como asistente para convertir instrucciones en lenguaje natural en fórmulas, resúmenes y visualizaciones. Revisa fórmulas condicionales (`IF`, `SUMIF`, `AVERAGEIF`), funciones de texto (`CONCAT`, `LEFT`, `RIGHT`, `TRIM`) y funciones relacionadas con fechas (`DATEDIF`, `YEAR`, `WORKDAY`). También explica por qué conviene estructurar los datos en una tabla de Excel y comprobar las referencias y cálculos propuestos.

El laboratorio de ventas conduce al participante por la creación de un libro, la carga de 12 operaciones para cuatro productos, cuatro regiones y tres trimestres, la conversión del rango en tabla y el cálculo de ingresos. Luego pide consultar los productos con mayores ingresos, crear una tabla dinámica y gráficos, comparar los trimestres, redactar un resumen ejecutivo y verificar los resultados.

### 0200 — Visualización de datos

**Guía:** `0200-Data-Visualization/Readme.md`
**Referencia:** `0200-Data-Visualization/Links.md`
**Presentaciones:** `Excel-Data-Visualization.pdf` y `Excel-Data-Visualization.pptx`

La presentación de 50 diapositivas trata 20 tipos de gráficos de Excel, cómo elegirlos según la pregunta analítica, qué estructura de datos requieren y cómo pedirlos o ajustarlos con Copilot. Incluye ejemplos de prompts y una demostración práctica con un prompt principal y ajustes posteriores. `Links.md` remite a la documentación de Microsoft sobre tipos de gráficos en Office.

El README de este módulo actualmente solo contiene el título; la presentación es el material más desarrollado de la sección.

### 0300 — Limpieza de datos

**Guía:** `0300-Data-Cleaning/Readme.md`
**Laboratorio:** `0300-Data-Cleaning/Labs/LAB-0100-Clean-Data.md`
**Datos:** `0300-Data-Cleaning/Data/`

La guía define la limpieza de datos y desarrolla seis dimensiones de calidad: exactitud, completitud, consistencia, validez, unicidad y actualidad. Propone una metodología de cinco fases —inspeccionar, detectar, decidir, limpiar y validar— y recorre problemas comunes: duplicados, espacios sobrantes, capitalización, campos vacíos, teléfonos, categorías y ubicaciones inconsistentes, fechas o números guardados como texto y valores sospechosos.

Entre las herramientas y técnicas de Excel que menciona están Remove Duplicates, Find and Replace, Text to Columns, Flash Fill, `TRIM`, `CLEAN`, `PROPER`, `UPPER`, `LOWER`, `VALUE`, `NUMBERVALUE`, `XLOOKUP`, validación de datos, formato condicional y formatos de fecha y número. La guía también trata decisiones de negocio: cuándo normalizar, cuándo corregir desde una fuente confiable, cuándo conservar un faltante y cuándo derivar un caso para revisión.

El laboratorio usa una tabla de 1.000 clientes con las columnas `customer_id`, `first_name`, `last_name`, `email`, `phone`, `city`, `state`, `signup_date`, `segment`, `total_orders`, `total_spent` y `notes`. Enseña a crear una copia de trabajo, convertir el rango en tabla, pedir un diagnóstico a Copilot, normalizar campos y comprobar reglas de validez. Indica expresamente no inventar información personal, no completar faltantes sin una fuente confiable ni reemplazar automáticamente un valor desconocido por cero.

El dataset se distribuye en cuatro formatos: CSV, JSON, SQL y XLSX. Los archivos tabulares CSV y JSON contienen 1.000 registros; el README de la carpeta de datos solo incluye un título. `Links.md` incluye referencias externas relacionadas con datasets.

La presentación `Excel-Data-Clieaning.pdf/.pptx` contiene 21 diapositivas sobre la importancia de la limpieza, calidad de datos, metodología, problemas frecuentes, operaciones de Excel y buenas prácticas. El nombre `Clieaning` aparece con esa ortografía en los archivos existentes.

### 0400 — Análisis de datos

**Guía:** `0400-Data-Analysis/Readme.md`
**Laboratorio:** `0400-Data-Analysis/Lab/LAB-0100-Data-Analysis.md`
**Datos:** `0400-Data-Analysis/data/sample_transactions.csv`

La guía aborda análisis exploratorio (EDA), análisis comparativo y diagnóstico, tendencias, detección de anomalías y análisis de escenarios hipotéticos (*what-if*). Para comunicar conclusiones, diferencia hallazgo, evidencia, interpretación, limitaciones y siguiente acción. Advierte que una anomalía requiere contexto, que las tasas necesitan denominadores apropiados y que una asociación no demuestra causalidad.

El laboratorio analiza operaciones bancarias y guía al participante para importar el CSV, preparar el libro y trabajar con Copilot. Las actividades abarcan entender el dataset, comparar canales, estudiar tendencias, detectar operaciones inusuales, simular una mejora operativa y preparar una conclusión ejecutiva. La lista de comprobación final pide validar identificadores y estados, tamaños de muestra y tasas, períodos, método de detección de anomalías, escenarios y cifras.

El CSV local contiene 2.000 filas de datos y estas diez columnas: `transaction_id`, `date`, `account_id`, `transaction_type`, `channel`, `amount`, `status`, `exception_reason`, `region` y `processing_time_mins`. El laboratorio también incluye una referencia a un CSV publicado en otro repositorio para descargar el ejercicio; conviene distinguir esa fuente enlazada del archivo local que se encuentra en este repositorio.

La presentación `Excel-Data-Analytics.pdf/.pptx` tiene 18 diapositivas y resume el proceso desde la pregunta de negocio hasta la decisión, con foco en explorar, validar e interpretar datos con criterio analítico.

### 0500 — Integración de datos con Power Query

**Guía:** `0500-Data-Integration-Power-Query/Readme.md`
**Laboratorio:** `0500-Data-Integration-Power-Query/Labs/LAB-100-Copilot-Power-Query/Readme.md`
**Notas de resolución:** `0500-Data-Integration-Power-Query/Labs/LAB-100-Copilot-Power-Query/Trobleshoot-Solution.md`
**Fuentes:** `0500-Data-Integration-Power-Query/Data/`

La guía explica la integración de fuentes, el proceso ETL (extraer, transformar y cargar), el Editor de Power Query, las consultas y los pasos aplicados. Describe limpieza, tipos de datos, filtros, agrupación, columnas calculadas, combinación de consultas (*merge*), anexado (*append*), combinación de archivos y una introducción al lenguaje M. Incluye buenas prácticas de trazabilidad y calidad, referencias oficiales y una sección sobre el uso de IA como apoyo para comprender y proponer transformaciones.

El laboratorio plantea un banco ficticio con tres fuentes:

- **Operaciones (`01_Operaciones.xlsx`):** hoja `Operaciones`, tabla `tblOperaciones`, 800 filas de datos y nueve columnas: `OperationID`, `OperationDate`, `ClientID`, `ProductID`, `Branch`, `OperationType`, `AmountBOB`, `Status` y `Channel`.
- **Clientes (`02_Clientes.xlsx`):** hoja `Clientes`, tabla `tblClientes`, 100 registros y cinco columnas: `ClientID`, `CustomerName`, `Segment`, `Region` y `CustomerSince`.
- **Productos (`03_Productos.xlsx`):** hoja `Productos`, tabla `tblProductos`, ocho registros y tres columnas: `ProductID`, `ProductName` y `ProductCategory`.

Las relaciones se hacen por `ClientID` y `ProductID`; `OperationID` identifica una operación. Los archivos `.prompt` asociados registran instrucciones para generar o completar las fuentes: se especifican datos sintéticos, categorías permitidas y estructuras de las tablas. El prompt de operaciones describe una fila duplicada exacta (800 filas y 799 identificadores únicos), estados vacíos intencionales y variaciones controladas en los nombres de sucursales, sin referencias inválidas a clientes o productos.

El ejercicio propone importar las fuentes, revisar tipos y calidad, combinar las operaciones con clientes y productos mediante combinaciones Left Outer y cargar una tabla consolidada reutilizable. Se pide comprobar el número de registros, claves únicas, correspondencias y transformaciones, sin inventar datos ni completar identificadores faltantes.

`04_Datos_Integrados.xlsx` es un libro de resultado y trabajo con hojas llamadas `tblOperacionesConsolidadas`, `Hoja1`, `Stg_Operaciones`, `Stg_Clientes`, `Stg_Productos` y `Operaciones_Consolidadas`. Las notas de solución describen tablas de staging y una consulta consolidada basada en ellas. También registran limitaciones del ejercicio: las fuentes se copiaron al libro, por lo que no se actualizan automáticamente desde los archivos originales; algunas fechas quedaron como texto en esas copias; persistieron inconsistencias descriptivas y valores `Status` vacíos. Las notas mencionan además un `OperationID` duplicado y explican que no debe eliminarse sin una regla de negocio.

## 5. Inventario de materiales

El repositorio contiene principalmente:

- Archivos Markdown con objetivos, explicaciones, referencias, laboratorios y notas de resolución.
- Tres pares de presentaciones PDF/PPTX: visualización, limpieza y análisis.
- Cinco libros XLSX: cuatro vinculados a los ejercicios de limpieza e integración y un libro de clientes desordenados.
- Dos archivos CSV: clientes para limpieza y transacciones para análisis.
- Un archivo JSON y un archivo SQL del dataset de clientes.
- Tres archivos `.prompt` asociados a la generación de las fuentes de Power Query.

Los materiales no incluyen una aplicación, un paquete de software ni una suite de pruebas automatizadas; las tareas prácticas se realizan en Excel y Microsoft 365.

## 6. Principios que deben conservarse al ampliar el material

1. **Preparar antes de analizar:** explicar la estructura tabular, los encabezados, los tipos de datos y el propósito de cada campo.
2. **Hacer explícitas las reglas:** no eliminar duplicados, reemplazar faltantes ni normalizar categorías sin definir qué representa cada registro y qué regla de negocio corresponde.
3. **No inventar información:** conservar los valores desconocidos o derivarlos a revisión cuando no haya una fuente confiable.
4. **Validar lo generado por IA:** comprobar datos, filtros, métricas, supuestos, resultados numéricos y visualizaciones.
5. **Separar evidencia de interpretación:** las conclusiones y recomendaciones deben declarar sus limitaciones y no atribuir causalidad sin evidencia.
6. **Mantener reproducibilidad:** al usar Power Query, conservar transformaciones trazables y explicar las relaciones entre claves.
7. **Respetar el tono didáctico:** las guías están principalmente en español, usan encabezados numerados y, en varios laboratorios, voseo.

## 7. Observaciones sobre el estado de la documentación

- El `README.md` de la raíz funciona como punto de entrada y enlaza este resumen.
- `0200-Data-Visualization/Readme.md` y algunos README dentro de carpetas de datos contienen solo un título; para esos recursos, el contenido se encuentra principalmente en otros archivos del módulo.
- Los materiales alternan español e inglés en los títulos, términos técnicos, nombres de columnas y prompts.
- Algunos nombres de archivo contienen errores ortográficos históricos, como `Excel-Data-Clieaning` y `Trobleshoot-Solution`; se conservan aquí para reflejar las rutas reales.
- Los datasets de limpieza y análisis y los datos sintéticos del escenario bancario pertenecen a ejercicios distintos. No deben tratarse como una única fuente ni asumir que comparten entidades o reglas.
