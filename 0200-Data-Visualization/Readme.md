# Visualización de datos con Microsoft Excel y Copilot

## Introducción

La visualización de datos permite transformar información en representaciones gráficas que facilitan su comprensión, exploración y comunicación.

Microsoft Excel ofrece diferentes herramientas para visualizar información, incluyendo gráficos, tablas dinámicas, segmentaciones y dashboards interactivos.

La incorporación de Microsoft 365 Copilot transforma nuestra manera de utilizar estas capacidades.

Tradicionalmente, necesitábamos conocer los procedimientos para seleccionar datos, configurar gráficos y construir visualizaciones.

Ahora podemos comenzar describiendo qué queremos comprender y utilizar Copilot para ayudarnos a seleccionar y construir una representación adecuada.

**El objetivo no es simplemente crear gráficos más rápido, sino desarrollar nuestra capacidad para explorar información y comunicar resultados.**

---

## 1. De los datos a las preguntas de negocio

Antes de seleccionar un gráfico, necesitamos definir qué queremos comprender.

Por ejemplo:

- ¿Cómo evoluciona una variable a lo largo del tiempo?
- ¿Qué categorías presentan mayores valores?
- ¿Cómo se distribuye una medida entre diferentes grupos?
- ¿Qué diferencias existen entre regiones o sucursales?
- ¿Dónde aparecen comportamientos inusuales?
- ¿Cómo cambian los resultados al aplicar diferentes filtros?

Cada pregunta puede requerir una representación diferente.

La selección del gráfico debe depender del objetivo del análisis, no solamente de su apariencia.

> **"El mejor gráfico no es el más atractivo. Es el que permite comprender mejor la información."**

---

## 2. Tipos de visualizaciones

Excel dispone de diferentes tipos de gráficos.

Los más utilizados para el análisis de datos incluyen:

### Gráficos de columnas

Permiten comparar valores entre diferentes categorías.

**Ejemplos:**
- Operaciones por producto.
- Ventas por región.
- Importes por sucursal.

### Gráficos de barras

Permiten comparar categorías utilizando barras horizontales.

Son especialmente útiles cuando existen varias categorías o sus nombres son extensos.

**Ejemplos:**
- Ranking de sucursales.
- Productos con mayor actividad.
- Comparación entre segmentos de clientes.

### Gráficos de líneas

Permiten representar la evolución de una variable a lo largo del tiempo.

**Ejemplos:**
- Evolución mensual de operaciones.
- Tendencias de ventas.
- Variación de indicadores operativos.

### Gráficos circulares

Permiten representar la participación de diferentes categorías dentro de un total.

Son más adecuados cuando existen pocas categorías y las diferencias son fáciles de interpretar.

**Ejemplos:**
- Participación por canal.
- Distribución porcentual por categoría.

### Gráficos de columnas apiladas

Permiten comparar valores y observar su composición.

**Ejemplos:**
- Operaciones por estado y sucursal.
- Ventas por región y categoría.
- Distribución de operaciones por canal.

### Histogramas

Permiten observar cómo se distribuyen los valores numéricos.

**Ejemplos:**
- Distribución de importes.
- Frecuencia de operaciones por rango de valor.
- Distribución de tiempos de procesamiento.

### Gráficos de dispersión

Permiten explorar relaciones entre dos variables numéricas.

**Ejemplos:**
- Cantidad de operaciones e importe total.
- Volumen de transacciones y tiempo de procesamiento.

> [!NOTE]
> No todos los gráficos son adecuados para cualquier conjunto de datos.
>
> Una visualización incorrecta puede dificultar la interpretación o transmitir una conclusión equivocada.

**Documentación oficial:**

[Tipos de gráficos disponibles en Microsoft Office](https://support.microsoft.com/en-gb/excel/available-chart-types-in-office)

---

## 3. Visualización de datos con Copilot

Microsoft 365 Copilot permite utilizar instrucciones en lenguaje natural para trabajar con información y solicitar visualizaciones.

En lugar de comenzar seleccionando manualmente un gráfico, podemos describir la pregunta que queremos responder.

Por ejemplo:

**Pregunta de negocio:**

¿Cómo evolucionó la cantidad de operaciones bancarias durante el año?

**Prompt:**

Analiza los datos de operaciones bancarias.

Agrupa las operaciones por año y mes utilizando OperationDate.

Cuenta las operaciones mediante OperationID.

Crea un gráfico de líneas que muestre la evolución mensual.

Ordena los períodos cronológicamente y utiliza un título descriptivo.

### Elementos de una buena instrucción

Una instrucción para generar visualizaciones debería especificar:

1. **Objetivo:** qué queremos comprender.
2. **Datos:** qué información debe utilizar.
3. **Medida:** qué queremos calcular.
4. **Agrupación:** cómo organizar los resultados.
5. **Visualización:** qué tipo de gráfico necesitamos.
6. **Presentación:** títulos, orden y formato esperado.

Copilot puede ayudarnos a construir la visualización, pero necesitamos comprobar que utiliza las columnas, medidas y agrupaciones correctas.

---

## 4. Tablas dinámicas como herramienta de análisis

Las tablas dinámicas permiten resumir grandes conjuntos de datos mediante agrupaciones y cálculos.

Podemos utilizarlas para:

- Contar registros.
- Sumar importes.
- Calcular promedios.
- Agrupar información por categorías.
- Comparar períodos.
- Aplicar filtros.

Por ejemplo, una tabla dinámica puede mostrar la cantidad de operaciones por sucursal y estado.

A partir de esa información podemos construir gráficos que representen los resultados.

### Copilot y las tablas dinámicas

Podemos describir la estructura que necesitamos mediante lenguaje natural.

**Ejemplo:**

Crea una tabla dinámica que muestre la cantidad de operaciones por sucursal.

Utiliza Branch como categoría y cuenta los registros mediante OperationID.

Ordena los resultados de mayor a menor.

Las tablas dinámicas también pueden utilizarse como origen de gráficos y dashboards.

---

## 5. Indicadores de negocio

Un indicador representa una medida que permite comprender algún aspecto de una actividad o proceso.

En un escenario bancario podemos utilizar:

- Cantidad total de operaciones.
- Importe total registrado.
- Cantidad de operaciones completadas.
- Cantidad de operaciones pendientes.
- Importe promedio por operación.
- Distribución de operaciones por canal.

### Una distinción importante

No todos los indicadores representan lo mismo.

Por ejemplo:

**Cantidad de operaciones**

Mide el volumen de actividad.

**Importe total**

Mide el volumen monetario registrado.

**Cantidad de operaciones completadas**

Mide cuántas operaciones cumplen una condición determinada.

Una sucursal puede tener muchas operaciones de bajo importe, mientras otra puede tener menos operaciones de mayor valor.

Por eso es fundamental comprender qué representa cada indicador.

> **"Un número no se convierte en un indicador útil hasta que comprendemos qué está midiendo."**

---

## 6. Construcción de dashboards

Un dashboard reúne indicadores y visualizaciones en una interfaz que permite explorar información.

Su objetivo es facilitar la comprensión de un proceso, actividad o situación de negocio.

Un dashboard puede incluir:

- Indicadores principales.
- Gráficos de evolución.
- Comparaciones entre categorías.
- Distribuciones.
- Filtros y segmentaciones.

### ¿Qué diferencia existe entre un gráfico y un dashboard?

**Un gráfico** representa una perspectiva de los datos.

**Un dashboard** integra diferentes perspectivas para responder un conjunto de preguntas relacionadas.

Por ejemplo, un dashboard bancario podría permitir conocer:

- Cuántas operaciones se realizaron.
- Cómo evolucionó la actividad.
- Qué sucursales presentan mayor volumen.
- Cómo se distribuyen los estados.
- Cómo cambian los resultados al seleccionar una sucursal.

> **"Un dashboard no es una colección de gráficos. Es una herramienta para explorar información y apoyar la toma de decisiones."**

---

## 7. Interactividad mediante filtros y segmentaciones

Los filtros permiten explorar diferentes subconjuntos de información.

Las segmentaciones (*Slicers*) proporcionan controles visuales para seleccionar categorías.

Por ejemplo:

- Sucursal.
- Producto.
- Segmento de cliente.
- Estado de operación.
- Canal.

Las escalas de tiempo permiten filtrar información temporal cuando las características del origen y del entorno lo permiten.

### Consideraciones importantes

Una segmentación puede controlar una o varias tablas dinámicas compatibles.

Sin embargo:

- No todas las tablas dinámicas pueden compartir una misma segmentación.
- Las conexiones dependen de cómo se hayan construido los orígenes.
- Las fórmulas independientes no responden automáticamente a los filtros de tablas dinámicas.
- Un gráfico no debe considerarse interactivo solamente porque exista una segmentación en la hoja.

Es necesario comprobar qué elementos responden a cada filtro.

---

## 8. Dashboards reutilizables y actualizables

Un dashboard debería poder utilizarse nuevamente cuando cambia la información.

Esto requiere comprender las relaciones entre:

- Fuentes de datos.
- Consultas y transformaciones.
- Tablas de Excel.
- Tablas dinámicas.
- Indicadores.
- Gráficos.

Power Query permite construir procesos de integración y transformación que pueden actualizarse.

Las tablas dinámicas y los gráficos pueden utilizar los resultados de esos procesos.

Sin embargo, la actualización depende de las conexiones existentes y de cómo se hayan construido los elementos.

**El objetivo es evitar reconstruir manualmente los mismos reportes cada vez que recibimos nuevos datos.**

---

## 9. Buenas prácticas de visualización

### Elegir el gráfico adecuado

Utilizar visualizaciones que respondan a preguntas concretas.

### Definir correctamente las medidas

Distinguir entre cantidades, sumas, promedios y porcentajes.

### Mantener escalas consistentes

Evitar representaciones que exageren o minimicen diferencias.

### Utilizar títulos descriptivos

El título debe explicar qué información representa el gráfico.

### Evitar elementos innecesarios

Priorizar claridad y legibilidad sobre efectos visuales.

### Mantener coherencia visual

Utilizar colores, formatos y convenciones consistentes.

### Verificar filtros y agrupaciones

Comprobar que los resultados representen correctamente los datos seleccionados.

### Validar los resultados de Copilot

No asumir que una visualización es correcta solamente porque se haya generado correctamente.

---

## 10. El nuevo paradigma de visualización con IA

La inteligencia artificial modifica la manera en que interactuamos con las herramientas de visualización.

**Enfoque tradicional**

1. Seleccionar los datos.
2. Elegir una herramienta.
3. Configurar agrupaciones.
4. Crear el gráfico.
5. Ajustar su presentación.

**Enfoque asistido por IA**

1. Formular una pregunta de negocio.
2. Proporcionar contexto.
3. Describir la visualización esperada.
4. Utilizar Copilot para construirla.
5. Revisar y validar el resultado.

El conocimiento de Excel sigue siendo importante.

Necesitamos conocer las posibilidades de las herramientas para saber qué solicitar y cómo evaluar las soluciones generadas.

> **"La inteligencia artificial nos permite comenzar por la pregunta que queremos responder, no por el gráfico que sabemos construir."**


## Conclusión

La visualización de datos no consiste simplemente en transformar números en gráficos.

Consiste en seleccionar representaciones que permitan comprender información, identificar patrones y comunicar resultados.

Microsoft 365 Copilot nos ayuda a construir estas visualizaciones utilizando lenguaje natural, reduciendo parte del trabajo técnico necesario.

Sin embargo, la elección de las medidas, la interpretación de los resultados y la validación siguen requiriendo conocimiento y criterio profesional.

**El objetivo no es crear más gráficos. Es construir mejores herramientas para comprender los datos y tomar decisiones.**
