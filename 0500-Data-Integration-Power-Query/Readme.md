# 0500 - Integración de datos con Power Query

## Introducción

En las organizaciones, la información suele encontrarse distribuida en diferentes archivos, aplicaciones y sistemas. Los datos de clientes pueden estar en una fuente, las operaciones en otra y los productos en una tercera.

Aunque cada fuente contiene información relevante, analizarlas de manera independiente puede dificultar la obtención de una visión integral del negocio.

Para aprovechar esa información es necesario poder conectarla, organizarla, transformarla y prepararla para su posterior análisis.

En este módulo vamos a conocer los fundamentos de la integración y preparación de datos utilizando **Microsoft Power Query**, una tecnología de Microsoft que permite conectar con diferentes orígenes de información y construir procesos de transformación reutilizables.

El objetivo es pasar de manipular archivos individualmente a construir procesos organizados y repetibles de preparación de datos.

---

## 1. ¿Qué es la integración de datos?

La integración de datos es el proceso de reunir información procedente de diferentes fuentes y relacionarla para construir una visión unificada.

En una organización, las fuentes pueden ser:

- Libros de Microsoft Excel.
- Archivos CSV y archivos de texto.
- Bases de datos relacionales.
- Aplicaciones empresariales.
- Servicios y plataformas en la nube.
- Sistemas de gestión y aplicaciones de negocio.

Por ejemplo, un banco puede administrar información en diferentes sistemas:

| Fuente | Información |
|---|---|
| Operaciones | Transacciones realizadas por los clientes. |
| Clientes | Identificación, segmento y características de los clientes. |
| Productos | Catálogo de productos y servicios bancarios. |
| Sucursales | Identificación, ubicación y región de cada sucursal. |

Cada conjunto de datos responde a una necesidad particular. Sin embargo, para responder preguntas de negocio necesitamos relacionarlos.

Al integrar estas fuentes podemos construir una tabla que permita analizar, por ejemplo:

- El volumen de operaciones por cliente.
- La distribución de operaciones por producto.
- El comportamiento de los distintos segmentos.
- El volumen de operaciones por sucursal y región.
- La evolución de la actividad a lo largo del tiempo.

La integración transforma información dispersa en un conjunto de datos preparado para responder preguntas.

### 1.1. El problema de los procesos manuales

Cuando no existen procesos de integración, es habitual que los analistas deban:

1. Abrir diferentes archivos.
2. Copiar y pegar información.
3. Buscar datos relacionados entre distintas tablas.
4. Corregir inconsistencias.
5. Eliminar registros duplicados.
6. Consolidar los resultados.
7. Repetir todo el procedimiento cuando reciben nuevos archivos.

Este enfoque presenta varios inconvenientes:

- **Tiempo:** las mismas operaciones deben repetirse periódicamente.
- **Errores:** la manipulación manual puede introducir inconsistencias.
- **Trazabilidad:** resulta difícil identificar qué modificaciones se realizaron.
- **Reutilización:** el trabajo realizado no siempre puede aplicarse fácilmente a nuevos conjuntos de datos.
- **Escalabilidad:** a medida que aumentan las fuentes y los registros, el proceso se vuelve más complejo.

La integración de datos busca reducir estas tareas manuales y establecer procesos que puedan ejecutarse nuevamente cuando cambie la información de origen.

---

## 2. ¿Qué es Microsoft Power Query?

Según la documentación oficial de Microsoft, Power Query es una tecnología de conectividad y preparación de datos que permite importar información desde diferentes fuentes y transformarla antes de utilizarla.

Incluye una interfaz gráfica para conectarse a los orígenes de datos y un editor que permite aplicar transformaciones.

Power Query está disponible en diferentes productos del ecosistema Microsoft, entre ellos:

- Microsoft Excel.
- Power BI.
- Microsoft Fabric.
- Power Platform, en determinadas experiencias y servicios.

Su propósito principal es facilitar la adquisición y transformación de datos, independientemente de que el usuario necesite escribir código para realizar estas operaciones.

### 2.1. ¿Qué podemos hacer con Power Query?

Power Query permite realizar numerosas operaciones de preparación de datos:

**Conectar e importar**

- Obtener datos desde archivos Excel.
- Importar archivos CSV y de texto.
- Conectarse a bases de datos.
- Obtener información desde SharePoint y otros servicios.
- Utilizar los conectores disponibles para diferentes plataformas.

**Limpiar y transformar**

- Eliminar filas y columnas innecesarias.
- Cambiar nombres de columnas.
- Corregir tipos de datos.
- Eliminar espacios adicionales.
- Normalizar textos.
- Reemplazar valores.
- Filtrar registros.
- Quitar duplicados.
- Dividir y combinar columnas.
- Agrupar y resumir información.

**Integrar información**

- Combinar tablas mediante columnas relacionadas.
- Anexar registros de diferentes tablas.
- Combinar archivos que comparten una estructura.
- Expandir información procedente de otras consultas.

**Preparar datos para el análisis**

- Crear columnas calculadas.
- Agrupar registros.
- Transformar la estructura de las tablas.
- Preparar conjuntos de datos para Excel o Power BI.

La principal ventaja es que estas operaciones pueden organizarse en un proceso reutilizable.

---

## 3. ¿Cómo funciona Power Query?

Power Query funciona mediante un flujo de trabajo que podemos dividir en tres etapas:

### 3.1. Conectar y extraer (Extract)

El primer paso consiste en conectarse a una fuente de información.

Por ejemplo, podemos importar un archivo Excel que contiene operaciones bancarias o conectarnos a una base de datos que almacena información de clientes.

Power Query permite acceder a los datos sin necesidad de modificar directamente el archivo o sistema de origen.

### 3.2. Transformar (Transform)

Una vez obtenidos los datos, podemos aplicar las transformaciones necesarias para prepararlos.

Por ejemplo:

- Corregir nombres de sucursales.
- Convertir fechas al tipo de dato adecuado.
- Eliminar filas vacías.
- Identificar registros duplicados.
- Seleccionar las columnas necesarias.
- Relacionar las operaciones con los datos de clientes.

Cada operación queda registrada como un paso de la consulta.

### 3.3. Cargar (Load)

Finalmente, los datos transformados pueden cargarse en el destino que proporciona el producto donde estamos utilizando Power Query.

En Excel, podemos cargar los resultados en una hoja de cálculo o, cuando la experiencia lo permite, en el Modelo de datos.

En Power BI, los datos pueden utilizarse para construir modelos y reportes.

Es importante comprender que Power Query es un motor de preparación y transformación: el destino de los resultados depende del producto que lo hospeda.

### El proceso ETL

Estas tres etapas corresponden al concepto de ETL (*Extract, Transform, Load*):

| Etapa | Operación | Objetivo |
|---|---|---|
| Extract | Extraer | Obtener información desde diferentes fuentes. |
| Transform | Transformar | Limpiar, organizar y relacionar los datos. |
| Load | Cargar | Almacenar o entregar los datos preparados al destino. |

ETL es un enfoque ampliamente utilizado en procesos de integración y preparación de datos.

---

## 4. El Editor de Power Query

El Editor de Power Query es el entorno en el que trabajamos con las consultas y sus transformaciones.

Su interfaz permite realizar operaciones mediante menús, botones y opciones gráficas, sin necesidad de escribir código.

Entre sus componentes principales encontramos:

### 4.1. Vista previa de los datos

Muestra una representación de los datos que estamos transformando.

Permite inspeccionar las columnas, sus valores y los resultados de las operaciones realizadas.

### 4.2. Cinta de opciones

Contiene las herramientas para realizar transformaciones.

Algunas de las operaciones disponibles son:

- Elegir y quitar columnas.
- Filtrar filas.
- Cambiar tipos de datos.
- Reemplazar valores.
- Dividir columnas.
- Agrupar registros.
- Combinar consultas.

### 4.3. Panel de consultas

Permite visualizar y administrar las consultas que forman parte del proceso.

Podemos crear diferentes consultas para trabajar con distintas fuentes de información y organizarlas según nuestras necesidades.

### 4.4. Configuración de consulta y pasos aplicados

Uno de los elementos más importantes es el historial de transformaciones.

Cada vez que realizamos una operación, Power Query registra un nuevo paso.

Por ejemplo:

1. Origen.
2. Encabezados promovidos.
3. Tipo de datos cambiado.
4. Filas vacías eliminadas.
5. Texto normalizado.
6. Columnas innecesarias quitadas.

Podemos seleccionar un paso anterior para inspeccionar el resultado, modificar configuraciones o reorganizar el proceso cuando corresponda.

Esto permite comprender cómo se obtuvo el resultado final y facilita el mantenimiento de las consultas.

---

## 5. Consultas y transformaciones reutilizables

En Power Query, una consulta representa una definición de cómo obtener y transformar información.

No debemos confundir una consulta con una copia estática de los datos.

Una consulta contiene el origen y la secuencia de transformaciones necesarias para obtener un resultado.

Cuando actualizamos la consulta, Power Query vuelve a ejecutar el proceso sobre los datos disponibles en el origen.

Por ejemplo:

Supongamos que recibimos un archivo con las operaciones de enero.

Creamos una consulta que:

1. Importa el archivo.
2. Selecciona las columnas necesarias.
3. Corrige los formatos.
4. Elimina registros inválidos.
5. Carga los datos preparados en Excel.

En febrero recibimos un nuevo archivo con la misma estructura.

En lugar de repetir manualmente las transformaciones, podemos actualizar el proceso para obtener los datos nuevos.

La actualización depende de que el origen siga siendo accesible, de que las credenciales y permisos sean válidos y de que los cambios en la estructura de los datos no invaliden los pasos de la consulta.

**La idea central es definir una vez el proceso y reutilizarlo cuando cambian los datos.**

---

## 6. Operaciones fundamentales para integrar datos

Existen dos operaciones especialmente importantes cuando trabajamos con más de una tabla: combinar y anexar consultas.

Aunque sus nombres pueden parecer similares, resuelven problemas diferentes.

### 6.1. Combinar consultas (Merge)

Combinar consultas permite relacionar dos tablas utilizando una o varias columnas cuyos valores coinciden.

Es conceptualmente similar a una operación JOIN en SQL.

Por ejemplo, tenemos dos tablas:

**Tabla de operaciones**

| IdCliente | Importe |
|---|---:|
| 101 | 1500 |
| 102 | 2300 |
| 103 | 1800 |

**Tabla de clientes**

| IdCliente | Segmento |
|---|---|
| 101 | Premium |
| 102 | Empresas |
| 103 | Personas |

Podemos combinar ambas tablas utilizando la columna `IdCliente`.

El resultado será:

| IdCliente | Importe | Segmento |
|---|---:|---|
| 101 | 1500 | Premium |
| 102 | 2300 | Empresas |
| 103 | 1800 | Personas |

Ahora podemos analizar las operaciones según el segmento de cada cliente.

Power Query permite seleccionar diferentes tipos de combinación:

- Externa izquierda.
- Externa derecha.
- Externa completa.
- Interna.
- Anti izquierda.
- Anti derecha.

La elección depende de qué registros queremos conservar.

**Consideración importante:** las columnas utilizadas para relacionar las tablas deben tener tipos de datos compatibles. También debemos verificar la unicidad de las claves cuando corresponda, porque una relación con valores repetidos puede multiplicar registros en el resultado.

### 6.2. Anexar consultas (Append)

Anexar consultas permite agregar las filas de una tabla a otra.

Es conceptualmente similar a una operación UNION en SQL.

Por ejemplo, tenemos dos archivos:

**Operaciones de enero**

| Fecha | Importe |
|---|---:|
| 01/01 | 1500 |
| 02/01 | 2300 |

**Operaciones de febrero**

| Fecha | Importe |
|---|---:|
| 01/02 | 1800 |
| 02/02 | 2100 |

Podemos anexar ambas tablas para obtener:

| Fecha | Importe |
|---|---:|
| 01/01 | 1500 |
| 02/01 | 2300 |
| 01/02 | 1800 |
| 02/02 | 2100 |

La operación agrega los registros de las tablas.

Si los encabezados no coinciden, Power Query utiliza los nombres de las columnas para construir el resultado y puede generar valores nulos en las columnas que no existen en alguna de las fuentes.

### 6.3. Diferencia entre combinar y anexar

| Operación | ¿Qué hace? | Ejemplo |
|---|---|---|
| Combinar (Merge) | Agrega información de otra tabla utilizando claves relacionadas. | Incorporar el segmento del cliente a cada operación. |
| Anexar (Append) | Agrega registros de una tabla debajo de otra. | Consolidar operaciones de enero y febrero. |

Comprender esta diferencia es fundamental para diseñar correctamente un proceso de integración.

---

## 7. Power Query y el lenguaje M

Aunque Power Query puede utilizarse desde su interfaz gráfica, las transformaciones se representan internamente mediante un lenguaje denominado **Power Query M**.

M es un lenguaje de fórmulas y transformación de datos utilizado por el motor de Power Query.

Cuando realizamos una operación desde la interfaz gráfica, Power Query genera automáticamente el código M correspondiente.

Por ejemplo, al seleccionar una columna y quitar los espacios adicionales, la interfaz genera la expresión necesaria para realizar esa transformación.

No es necesario conocer M para comenzar a trabajar con Power Query.

Sin embargo, conocer sus fundamentos permite:

- Comprender mejor cómo se ejecutan las transformaciones.
- Modificar consultas desde el Editor avanzado.
- Implementar operaciones que no están disponibles directamente en la interfaz.
- Reutilizar y compartir definiciones de consultas.
- Construir transformaciones más complejas.

En este módulo vamos a priorizar el uso de la interfaz gráfica. El lenguaje M se puede incorporar progresivamente cuando necesitemos mayor control sobre las transformaciones.

Documentación oficial: [Referencia del lenguaje Power Query M](https://learn.microsoft.com/es-es/powerquery-m/).

---

## 8. Calidad de datos: una responsabilidad fundamental

Integrar información no significa simplemente unir archivos.

Antes de utilizar los datos en un análisis, debemos verificar que sean consistentes y representen correctamente la realidad del negocio.

Algunos problemas frecuentes son:

- Registros duplicados.
- Valores faltantes.
- Diferencias en la escritura de categorías.
- Fechas almacenadas como texto.
- Identificadores inconsistentes.
- Valores fuera de los rangos esperados.
- Relaciones entre tablas que no encuentran coincidencias.

Por ejemplo, estas tres denominaciones podrían representar la misma sucursal:

- Buenos Aires
- buenos aires
- BUENOS AIRES

Si no normalizamos los valores, los análisis podrían considerar que se trata de tres sucursales diferentes.

También debemos tener cuidado al eliminar duplicados: dos registros con los mismos valores no necesariamente representan la misma operación. Es necesario comprender las reglas del negocio y determinar qué columnas identifican un registro de manera única.

Power Query facilita las tareas de limpieza, pero no decide por nosotros qué datos son correctos.

La validación de los resultados sigue siendo una responsabilidad del analista.

---

## 9. Power Query en Excel y Power BI

Power Query está integrado en diferentes productos de Microsoft, pero su experiencia y sus capacidades dependen del producto que lo hospeda.

| Característica | Excel | Power BI |
|---|---|---|
| Conexión a fuentes de datos | Sí | Sí |
| Transformación de datos | Sí | Sí |
| Editor de Power Query | Sí | Sí |
| Consultas reutilizables | Sí | Sí |
| Preparación para análisis | Hojas y Modelo de datos | Modelo semántico y reportes |
| Visualización | Gráficos y tablas dinámicas | Informes interactivos |

En Excel, Power Query permite preparar información para trabajar con tablas, fórmulas, tablas dinámicas y el Modelo de datos.

En Power BI, permite preparar los datos que posteriormente se utilizarán en el modelo semántico y los informes.

Los conceptos fundamentales de las consultas y transformaciones son compartidos, aunque no todas las funciones y conectores están disponibles en todas las experiencias.

### Excel para la Web y Excel de escritorio

Power Query también dispone de una experiencia en Excel para la Web.

Microsoft documenta la posibilidad de importar y transformar datos, cargar resultados en la cuadrícula y actualizar consultas desde el navegador.

Sin embargo, la disponibilidad de conectores, operaciones y funcionalidades puede variar según el entorno y la experiencia disponible.

Para este módulo utilizaremos la experiencia que tengamos habilitada en Excel. Si alguna operación no está disponible en la versión web, podremos recurrir a Excel de escritorio.

Documentación: [Usar Power Query en Excel para la Web](https://support.microsoft.com/es-es/office/usar-power-query-en-excel-para-la-web).

---

## 10. Power Query e inteligencia artificial

La inteligencia artificial puede asistirnos durante las tareas de preparación e integración de datos.

Por ejemplo, podemos utilizar Copilot para:

- Comprender la estructura de un conjunto de datos.
- Identificar posibles problemas de calidad.
- Proponer reglas para normalizar información.
- Explicar transformaciones y fórmulas.
- Sugerir criterios para relacionar diferentes tablas.
- Ayudarnos a interpretar resultados.

Sin embargo, es importante diferenciar las responsabilidades de cada tecnología.

**Power Query** proporciona el motor y las herramientas para conectar, transformar y preparar los datos.

**Copilot** puede actuar como asistente para ayudarnos a comprender problemas, explorar alternativas y desarrollar soluciones, según las capacidades habilitadas en nuestro entorno.

La inteligencia artificial no reemplaza la necesidad de comprender los datos, conocer las operaciones disponibles y validar los resultados.

Tampoco debemos asumir que Copilot puede ejecutar o modificar cualquier consulta de Power Query en todas las versiones de Excel.

---

## 11. Buenas prácticas al trabajar con Power Query

Para construir procesos de integración confiables, conviene considerar las siguientes recomendaciones:

1. **Conocer las fuentes:** identificar el origen, la estructura y el significado de los datos.
2. **Definir el resultado esperado:** determinar qué información necesitamos obtener antes de comenzar a transformar.
3. **Revisar los tipos de datos:** verificar que fechas, números, textos e identificadores estén correctamente interpretados.
4. **Comprender las claves:** identificar las columnas que permiten relacionar las tablas.
5. **Evitar eliminar información sin criterio:** cada limpieza debe responder a una regla justificada.
6. **Organizar las consultas:** utilizar nombres descriptivos y separar las consultas de origen de las transformaciones finales cuando resulte conveniente.
7. **Validar los resultados:** comparar cantidades de registros, totales y valores relevantes con las fuentes originales.
8. **Probar la actualización:** comprobar que el proceso funciona cuando cambian los datos.
9. **Documentar las reglas:** registrar las decisiones importantes de limpieza y transformación.
10. **Controlar el acceso:** verificar permisos, credenciales y disponibilidad de las fuentes.

---

## 12. Objetivo del laboratorio

En este laboratorio vamos a aplicar los conceptos de integración de datos a un escenario bancario.

Partiremos de diferentes archivos Excel que contienen información de operaciones, clientes y productos.

El objetivo será construir un proceso de preparación e integración que permita obtener un conjunto de datos consolidado para su posterior análisis.

### Actividades previstas

1. Identificar las fuentes de información.
2. Importar los archivos utilizando Power Query.
3. Explorar su estructura y tipos de datos.
4. Aplicar transformaciones de limpieza.
5. Identificar las claves que permiten relacionar las tablas.
6. Combinar las fuentes mediante las operaciones correspondientes.
7. Validar el resultado de la integración.
8. Cargar los datos preparados en Excel.
9. Actualizar el proceso y comprobar su reutilización.

### Resultado esperado

Al finalizar, tendremos un conjunto de datos integrado y preparado para trabajar con:

- Fórmulas de Excel.
- Tablas dinámicas.
- Gráficos y visualizaciones.
- Indicadores de negocio.
- Análisis por cliente, producto, sucursal y período.

La integración será el punto de partida para los siguientes módulos de visualización y análisis.

---

## 13. Documentación oficial de Microsoft

Los siguientes recursos permiten profundizar en los conceptos y las funcionalidades presentadas en este documento.

| Recurso | Contenido |
|---|---|
| [¿Qué es Power Query?](https://learn.microsoft.com/es-es/power-query/power-query-what-is-power-query) | Conceptos, arquitectura, ETL y experiencias disponibles. |
| [Documentación de Power Query](https://learn.microsoft.com/es-es/power-query/) | Guías, conceptos y procedimientos. |
| [Interfaz de usuario de Power Query](https://learn.microsoft.com/es-es/power-query/power-query-ui) | Editor y operaciones de transformación. |
| [Combinar consultas](https://learn.microsoft.com/es-es/power-query/merge-queries-overview) | Relaciones entre tablas y tipos de combinación. |
| [Anexar consultas](https://learn.microsoft.com/es-es/power-query/append-queries) | Consolidación de registros de diferentes tablas. |
| [Combinar archivos](https://learn.microsoft.com/es-es/power-query/combine-files-overview) | Integración de archivos con una estructura común. |
| [Lenguaje Power Query M](https://learn.microsoft.com/es-es/powerquery-m/) | Referencia técnica del lenguaje de transformación. |
| [Power Query en Excel para la Web](https://support.microsoft.com/es-es/office/usar-power-query-en-excel-para-la-web) | Uso de Power Query desde el navegador. |

---

## Conclusión

La integración de datos es una capacidad fundamental para aprovechar la información disponible en una organización.

Power Query permite transformar tareas de preparación que tradicionalmente se realizan de manera manual en procesos estructurados, documentados y reutilizables.

El valor no está solamente en combinar archivos, sino en construir una forma consistente de obtener información preparada para analizar y utilizar en la toma de decisiones.

**El objetivo es dejar de trabajar archivo por archivo y comenzar a construir procesos de datos.**
