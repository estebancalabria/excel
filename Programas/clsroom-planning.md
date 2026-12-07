# Copilot for Data Analysts (Foundational) | Classroom Planning

**Duración:** 4 horas (240 min) · **Modalidad:** Teams · **Guía del instructor: segundo monitor**

**Hilo conductor:** de datos con inconsistencias a información confiable, integrada, reutilizable y útil para tomar decisiones. Un mismo caso bancario acompaña las prácticas.

## Cronograma de referencia

| Tiempo transcurrido | Duración | Etapa |
|---|---:|---|
| 00:00–00:40 | 40 min | 1. Introducción y metodología con IA |
| 00:40–01:10 | 30 min | 2. Limpieza de Operaciones con Copilot |
| 01:10–02:05 | 55 min | 3. Integración: Copilot + Power Query |
| 02:05–02:15 | 10 min | **Break** |
| 02:15–02:45 | 30 min | 4. Fórmulas con Copilot |
| 02:45–03:30 | 45 min | 5. Visualización y dashboard |
| 03:30–03:50 | 20 min | 6. Análisis de datos |
| 03:50–04:00 | 10 min | 7. Cierre |

## 1. Introducción y metodología con IA | 40 min

- **Conexión con la audiencia (5 min):** presentación y apertura.
- **Importancia de Excel (5 min):** vigencia y relevancia en el análisis de datos.
- **Cambio de paradigma (8 min):** procedimientos → objetivos; ejecución → supervisión; productividad → capacidad analítica.
- **Metodología con IA (7 min):** objetivo → contexto → instrucciones → iteración → validación.
- **Context Engineering y RAG (5 min):** importancia del contexto y relación conceptual con RAG, sin afirmar que todo uso de Copilot en Excel sea RAG.
- **Objetivos del curso (5 min):** Self-Service Analytics, autonomía, reutilización, controles y decisiones.
- **Problema de negocio (5 min):** datos inconsistentes en Operaciones, tres archivos separados y necesidad de analizarlos conjuntamente.

## 2. Limpieza de Operaciones con Copilot | 30 min

- **Introducción a Data Cleaning (3 min):** importancia de la calidad de datos para obtener resultados confiables.
- **Dimensiones de calidad (2 min):** exactitud, completitud, consistencia, validez y unicidad.
- **Problemas habituales (3 min):** duplicados, valores faltantes, formatos inconsistentes, fechas, importes y categorías.
- **Metodología (2 min):** inspeccionar → detectar → definir reglas → corregir → validar.
- **Laboratorio (15 min):** limpieza de `01_Operaciones_Sucias.xlsx` utilizando Copilot.
- **Validación (3 min):** comparar antes/después e identificar excepciones que requieren revisión humana.
- **Resultado (2 min):** guardar `01_Operaciones_Limpias.xlsx` para utilizarlo en Power Query.

**Punto de control:** tabla `tblOperaciones` preparada, claves conservadas y problemas pendientes identificados.

## 3. Integración con Copilot y Power Query | 55 min

- **Presentación de las fuentes (5 min):** Operaciones limpias, Clientes y Productos. Identificar `ClientID` y `ProductID`.
- **Introducción a Power Query (5 min):** mostrar dónde se encuentra y explicar su función, sin desarrollar toda la secuencia de menús.
- **Laboratorio de integración (25 min):** ejecutar el laboratorio ya probado utilizando Copilot, consultas de Power Query, combinaciones Left Outer y carga del resultado.
- **Inspección y validación (10 min):** revisar pasos, claves, tipos de datos y relaciones. Comprobar filas y correspondencias. Aclarar que las demás fuentes también requieren controles de calidad.
- **Reutilización y actualización (10 min):** explicar las consultas reutilizables, mostrar la actualización y guardar la tabla consolidada.

**Punto de control:** tabla integrada disponible; se entiende qué hizo Copilot y cómo se verificó.

## ☕ Break | 10 min

- Anunciar la hora exacta de regreso.

## 4. Fórmulas con Copilot | 30 min

- **Problemas de negocio (5 min):** plantear preguntas que requieran cálculos e indicadores.
- **Generación de fórmulas (15 min):** utilizar lenguaje natural para crear indicadores, operaciones condicionales y búsquedas o relaciones cuando correspondan.
- **Explicación y validación (10 min):** comprender las fórmulas generadas, detectar errores y contrastar resultados.

**Punto de control:** cálculos útiles, explicados y validados.

## 5. Visualización y dashboard | 45 min

- **Definición de indicadores (10 min):** cantidad de operaciones, importes, evolución temporal, productos, sucursales y estados.
- **Visualización con Copilot (15 min):** generar resúmenes, tablas dinámicas y gráficos.
- **Construcción del dashboard (15 min):** organizar indicadores y visualizaciones. Incorporar filtros y segmentaciones cuando el entorno lo permita.
- **Validación (5 min):** comprobar que los filtros, indicadores y gráficos respondan correctamente.

**Punto de control:** dashboard navegable con indicadores consistentes.

## 6. Análisis de datos con Copilot | 20 min

- **Análisis exploratorio y comparativo (8 min):** formular preguntas por período, sucursal, producto y estado.
- **Patrones y anomalías (7 min):** investigar tendencias, valores atípicos y posibles problemas. Revisar filtros, denominadores y supuestos.
- **Conclusiones y recomendaciones (5 min):** interpretar resultados y formular recomendaciones basadas en evidencia.

**Punto de control:** al menos una conclusión sustentada en datos verificados.

## 7. Cierre | 10 min

- **Recapitulación (3 min):** limpiar → integrar → calcular → visualizar → analizar.
- **Aplicación al negocio (4 min):** menos tareas manuales, datos reutilizables, controles operativos y autonomía analítica.
- **Preguntas y materiales (3 min):** consultas finales y referencia a los recursos disponibles en GitHub.

---

## Recordatorios para el instructor

- **Es un curso de IA:** primero expresar el objetivo a Copilot; mostrar menús solo para dar contexto o inspeccionar resultados.
- **Metodología transversal:** aprovechar tiempos de procesamiento de Copilot para explicar contexto, instrucciones, iteración y validación, sin distraer durante pasos que requieren atención.
- **No convertirlo en un curso de Power Query:** aprovechar el laboratorio ya probado y preservar tiempo para fórmulas, 
