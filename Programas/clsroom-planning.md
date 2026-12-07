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

## 1. Introducción y metodología con IA | 00:00–00:40

- **00:00–00:05** Conexión con la audiencia.
- **00:05–00:10** Importancia y vigencia de Excel.
- **00:10–00:18** Cambio de paradigma: procedimientos → objetivos; ejecución → supervisión; productividad → capacidad analítica.
- **00:18–00:25** Metodología con IA: **objetivo → contexto → instrucciones → iteración → validación**.
- **00:25–00:30** Context Engineering. Relación conceptual con RAG, **sin afirmar que todo uso de Copilot en Excel sea RAG**.
- **00:30–00:35** Objetivos del curso: Self-Service Analytics, autonomía, reutilización, controles y decisiones.
- **00:35–00:40** Problema bancario: datos inconsistentes en Operaciones, tres archivos separados y necesidad de analizarlos conjuntamente.

## 2. Limpieza de Operaciones con Copilot | 00:40–01:10

- **00:40–00:45** Abrir `01_Operaciones_Sucias.xlsx`. Mostrar estructura y problemas visibles.
- **00:45–00:52** Diagnóstico con Copilot: duplicados, faltantes, sucursales, estados, importes y fechas.
- **00:52–01:02** Definir reglas y aplicar transformaciones seguras con Copilot. **No inventar datos ni eliminar registros sin criterio.**
- **01:02–01:08** Comparar antes/después; validar correcciones y registrar excepciones pendientes.
- **01:08–01:10** Guardar `01_Operaciones_Limpias.xlsx` para la integración.

**Punto de control:** tabla `tblOperaciones` preparada, claves conservadas y problemas no resueltos identificados.

## 3. Integración con Copilot y Power Query | 01:10–02:05

- **01:10–01:15** Presentar tres fuentes: **Operaciones limpias, Clientes y Productos**. Identificar `ClientID` y `ProductID`.
- **01:15–01:20** Ubicar brevemente Power Query en Excel, **sin enseñar toda la secuencia de menús**.
- **01:20–01:45** Ejecutar el laboratorio ya probado, adaptando **solo la fuente de Operaciones** a la versión limpia. Copilot, consultas, combinaciones Left Outer y carga.
- **01:45–01:55** Inspeccionar pasos, claves, tipos y relaciones. Validar filas y correspondencias; aclarar que las demás fuentes también requieren controles de calidad.
- **01:55–02:05** Mostrar actualización y reutilización. Guardar la tabla consolidada para los siguientes bloques.

**Punto de control:** tabla integrada disponible; se entiende qué hizo Copilot y cómo se verificó.

## ☕ Break | 02:05–02:15

**10 minutos.** Anunciar hora exacta de regreso.

## 4. Fórmulas con Copilot | 02:15–02:45

- **02:15–02:20** Plantear preguntas de negocio que requieran cálculos.
- **02:20–02:35** Pedir fórmulas en lenguaje natural: indicadores, condiciones y búsquedas/relaciones cuando correspondan.
- **02:35–02:45** Explicar fórmulas, detectar errores y contrastar resultados.

**Punto de control:** cálculos útiles, explicados y validados.

## 5. Visualización y dashboard | 02:45–03:30

- **02:45–02:55** Definir indicadores: cantidad, importe, evolución, productos, sucursales y estados.
- **02:55–03:10** Crear resúmenes, tablas dinámicas y gráficos con ayuda de Copilot.
- **03:10–03:25** Construir dashboard; agregar filtros o segmentaciones cuando el entorno lo permita.
- **03:25–03:30** Comprobar que filtros y gráficos respondan correctamente.

**Punto de control:** dashboard navegable con indicadores consistentes.

## 6. Análisis de datos con Copilot | 03:30–03:50

- **03:30–03:38** Preguntas exploratorias y comparativas por período, sucursal, producto y estado.
- **03:38–03:45** Investigar patrones y posibles anomalías; revisar filtros, denominadores y supuestos.
- **03:45–03:50** Formular conclusiones y recomendaciones basadas en evidencia.

**Punto de control:** al menos una conclusión sustentada en datos verificados.

## 7. Cierre | 03:50–04:00

- Recapitular: **limpiar → integrar → calcular → visualizar → analizar**.
- Volver al objetivo: menos tareas manuales, datos reutilizables, controles y autonomía analítica.
- Aplicaciones al trabajo cotidiano, preguntas finales y materiales de GitHub.

---

## Recordatorios para el instructor

- **Es un curso de IA:** primero expresar el objetivo a Copilot; mostrar menús solo para dar contexto o inspeccionar resultados.
- **Metodología transversal:** aprovechar tiempos de procesamiento de Copilot para explicar contexto, instrucciones, iteración y validación, sin distraer durante pasos que requieren atención.
- **No convertirlo en un curso de Power Query:** aprovechar el laboratorio ya probado y preservar tiempo para fórmulas, dashboard y análisis.
- **Mismo caso:** limpiar Operaciones primero, luego integrar esa versión con Clientes y Productos.
- **Validar siempre:** distinguir lo que Copilot propone de lo que Excel realmente ejecutó.
- **No prometer funciones no verificadas:** adaptar la demostración al entorno y las licencias disponibles.
- **Control del tiempo:** si hay demoras, reducir ejemplos adicionales, no omitir la validación ni el cierre.

*Los tiempos son orientativos y se cuentan desde el inicio de la sesión.*
