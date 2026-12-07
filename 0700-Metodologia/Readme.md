# Metodología de trabajo con Microsoft 365 Copilot

## Introducción

La inteligencia artificial está transformando nuestra manera de interactuar con las herramientas tecnológicas.

Tradicionalmente, para resolver un problema necesitábamos conocer los procedimientos, comandos y funciones que permitían construir una solución.

Con Microsoft 365 Copilot podemos comenzar desde otro lugar: describir qué queremos conseguir, proporcionar el contexto necesario y utilizar inteligencia artificial para ayudarnos a construir la solución.

Este cambio no elimina la importancia del conocimiento técnico. Por el contrario, conocer las herramientas nos permite comprender sus posibilidades, formular mejores instrucciones y evaluar los resultados.

**El objetivo no es aprender a pedirle a Copilot que ejecute procedimientos por nosotros, sino desarrollar una metodología para resolver problemas utilizando inteligencia artificial.**

---

## 1. Del procedimiento al objetivo

> **"Antes necesitábamos saber cómo construir una solución. Ahora podemos comenzar explicando qué queremos conseguir."**

El primer paso consiste en definir el problema que necesitamos resolver.

En lugar de comenzar preguntándonos qué función, comando o procedimiento debemos utilizar, podemos comenzar describiendo el resultado esperado.

### Enfoque tradicional

Para integrar información de diferentes archivos de Excel, necesitamos conocer cómo:

- Conectarnos a las fuentes.
- Importar información.
- Transformar los datos.
- Relacionar tablas.
- Cargar los resultados.

### Enfoque asistido por IA

Podemos comenzar expresando nuestro objetivo:

**"Necesito integrar información de operaciones, clientes y productos para construir un conjunto de datos consolidado que pueda actualizarse cuando cambien los archivos originales."**

A partir de ese objetivo, Copilot puede ayudarnos a planificar y construir una solución utilizando las capacidades disponibles.

El conocimiento de Excel y Power Query sigue siendo importante para comprender qué estamos solicitando y evaluar cómo se implementa.

**Idea fundamental:** comenzar por el problema de negocio, no por el procedimiento técnico.

---

## 2. El contexto determina la calidad de las respuestas

> **"Una buena instrucción no comienza explicando qué debe hacer la IA, sino ayudándola a comprender el problema."**

Para trabajar correctamente, Copilot necesita información relevante sobre la tarea.

No alcanza con pedir:

**"Integrá estos archivos."**

Necesitamos proporcionar contexto.

### Elementos fundamentales

- **Objetivo:** qué queremos conseguir.
- **Datos:** con qué información trabajamos.
- **Contexto:** qué representa esa información.
- **Reglas:** qué condiciones deben respetarse.
- **Resultado esperado:** cómo necesitamos recibir la solución.

### Ejemplo

Supongamos que tenemos tres archivos:

- Operaciones bancarias.
- Clientes.
- Productos financieros.

Queremos integrar esa información.

Una instrucción más completa podría ser:

**"Necesito integrar tres archivos de operaciones bancarias, clientes y productos. Las operaciones contienen identificadores de clientes y productos que permiten relacionar las tablas. Quiero conservar todas las operaciones originales, incorporar la información descriptiva correspondiente y construir un conjunto de datos reutilizable mediante Power Query."**

Esta instrucción proporciona información sobre:

- Las fuentes.
- Las relaciones.
- Las condiciones.
- La herramienta.
- El resultado esperado.

### Context Engineering

Context Engineering consiste en seleccionar, organizar y proporcionar el contexto necesario para que un sistema de IA pueda realizar una tarea de manera adecuada.

No se limita a escribir instrucciones más extensas.

Se trata de proporcionar **la información correcta, en el momento adecuado y con el nivel de detalle necesario**.

### Relación conceptual con RAG

Retrieval-Augmented Generation (RAG) es una técnica que permite fundamentar respuestas de modelos de lenguaje utilizando información recuperada de fuentes externas.

Existe una relación conceptual entre RAG y el trabajo con información empresarial: ambos destacan la importancia de utilizar datos relevantes para contextualizar las respuestas.

Sin embargo, no toda interacción de Copilot con Excel utiliza técnicamente una arquitectura RAG.

**Idea fundamental:** cuanto mejor definimos el contexto, mayores posibilidades tenemos de obtener resultados relevantes.

---

## 3. De una instrucción a una conversación

> **"El primer prompt no tiene que ser perfecto. Tiene que permitirnos comenzar a trabajar."**

Trabajar con Copilot no consiste necesariamente en escribir una única instrucción y aceptar su primera respuesta.

La interacción puede desarrollarse mediante un proceso iterativo.

### Metodología

1. Formular una instrucción inicial.
2. Revisar la respuesta.
3. Identificar información faltante.
4. Refinar las instrucciones.
5. Comprobar el resultado.

### Ejemplo

**Primera instrucción:**

"Integrá los archivos de operaciones, clientes y productos."

**Segunda instrucción:**

"Utilizá los identificadores de cliente y producto para relacionar las tablas."

**Tercera instrucción:**

"Conservá todas las operaciones originales utilizando combinaciones externas izquierdas."

**Cuarta instrucción:**

"Explicame las transformaciones realizadas y verificá que no se hayan perdido operaciones."

Cada interacción incorpora nuevas condiciones o permite revisar decisiones anteriores.

### Una distinción importante

Iterar no significa repetir indefinidamente el mismo prompt.

Significa utilizar los resultados obtenidos para mejorar progresivamente la solución.

**Idea fundamental:** la interacción con Copilot es un proceso de colaboración, no una única pregunta.

---

## 4. De respuestas aisladas a procesos reutilizables

> **"El verdadero valor no está en resolver una tarea una vez, sino en construir una solución que podamos volver a utilizar."**

Una de las oportunidades más importantes de la inteligencia artificial es ayudarnos a construir procesos que reduzcan tareas manuales y repetitivas.

### Resolver una tarea

Por ejemplo:

- Abrir tres archivos.
- Copiar información.
- Buscar coincidencias.
- Consolidar los registros.
- Preparar un reporte.

Este procedimiento puede funcionar una vez.

Sin embargo, cuando recibimos nuevos archivos, posiblemente necesitemos repetir buena parte del trabajo.

### Construir un proceso

Podemos utilizar Power Query para:

- Conectar fuentes.
- Registrar transformaciones.
- Combinar información.
- Conservar consultas reutilizables.
- Actualizar los resultados.

Copilot puede ayudarnos a construir ese proceso mediante instrucciones en lenguaje natural, cuando las capacidades disponibles lo permiten.

### La diferencia fundamental

**Una respuesta resuelve una necesidad puntual. Un proceso reutilizable permite resolver necesidades recurrentes.**

Esto es especialmente importante para desarrollar capacidades de Self-Service Analytics.

Los analistas pueden construir soluciones que reduzcan la dependencia de procedimientos manuales y faciliten la actualización de información.

**Idea fundamental:** no solamente queremos automatizar tareas; queremos mejorar nuestra manera de trabajar.

---

## 5. La IA ejecuta, el analista supervisa

> **"Podemos delegar la ejecución de una tarea, pero no la responsabilidad sobre sus resultados."**

La inteligencia artificial puede ayudarnos a generar fórmulas, transformar datos, construir consultas y realizar análisis.

Sin embargo, sus resultados no deben aceptarse automáticamente como correctos.

Una solución puede parecer convincente y contener errores.

### ¿Qué necesitamos comprobar?

- **Fuentes:** ¿utilizó los datos correctos?
- **Relaciones:** ¿combinó adecuadamente las tablas?
- **Transformaciones:** ¿qué modificaciones realizó?
- **Condiciones:** ¿respetó las reglas solicitadas?
- **Resultados:** ¿los valores obtenidos son correctos?
- **Supuestos:** ¿introdujo decisiones que no habíamos autorizado?

### Ejemplo

Solicitamos integrar operaciones bancarias con información de clientes y productos.

Copilot genera una consulta y presenta una tabla consolidada.

Antes de aceptar el resultado, necesitamos comprobar:

- Que se hayan utilizado las claves correctas.
- Que las combinaciones respeten las condiciones solicitadas.
- Que no se hayan perdido operaciones inesperadamente.
- Que no se hayan inventado valores faltantes.
- Que los datos resultantes sean consistentes.

### El rol del analista

El conocimiento técnico y el criterio profesional permiten comprender cómo se construyó la solución y determinar si responde correctamente al problema.

**Idea fundamental:** la IA puede construir una solución, pero necesitamos evidencia para confiar en ella.

---

## 6. De productividad a nuevas capacidades

> **"La mayor oportunidad de la inteligencia artificial no es hacer más rápido lo que ya hacemos. Es ampliar lo que somos capaces de hacer."**

La inteligencia artificial puede mejorar nuestra productividad, pero su impacto potencial es más amplio.

Podemos distinguir tres niveles.

### Nivel 1. Productividad

Utilizar IA para realizar tareas conocidas con menor esfuerzo.

**Ejemplos:**

- Generar fórmulas.
- Resumir información.
- Crear gráficos.
- Explicar funciones existentes.

### Nivel 2. Nuevas capacidades

Utilizar IA para abordar problemas que anteriormente requerían conocimientos técnicos especializados o un esfuerzo considerable.

**Ejemplos:**

- Integrar diferentes fuentes de información.
- Construir transformaciones de datos.
- Explorar patrones y anomalías.
- Generar indicadores y visualizaciones.

### Nivel 3. Transformación del trabajo

Incorporar IA para desarrollar procesos más eficientes, reutilizables y orientados a resultados.

**Ejemplos:**

- Reducir procedimientos manuales recurrentes.
- Construir conjuntos de datos actualizables.
- Desarrollar dashboards reutilizables.
- Fortalecer controles operativos.
- Mejorar la autonomía de los analistas.

### Self-Service Analytics

Self-Service Analytics busca que los usuarios puedan preparar, explorar y analizar información con mayor autonomía, utilizando herramientas que faciliten el acceso a capacidades analíticas.

La inteligencia artificial puede contribuir a reducir barreras técnicas, pero no elimina la necesidad de comprender los datos ni de aplicar criterios de calidad.

**Idea fundamental:** el objetivo no es producir más resultados, sino desarrollar mejores capacidades para resolver problemas.

---

## 7. Metodología integrada de trabajo con Copilot

Los conceptos anteriores pueden resumirse en una metodología de cinco etapas.

### 1. Objetivo

**¿Qué problema necesitamos resolver?**

Definir el resultado esperado antes de seleccionar herramientas o procedimientos.

### 2. Contexto

**¿Qué información necesita Copilot?**

Proporcionar datos, relaciones, condiciones y reglas relevantes.

### 3. Instrucciones

**¿Qué esperamos que haga?**

Describir las operaciones necesarias y las restricciones que debe respetar.

### 4. Iteración

**¿Cómo mejoramos la solución?**

Revisar las respuestas, incorporar información y refinar las instrucciones.

### 5. Validación

**¿Cómo comprobamos que funciona?**

Inspeccionar las transformaciones y verificar los resultados contra los datos y las reglas del negocio.

### Resumen

**Objetivo → Contexto → Instrucciones → Iteración → Validación**

Esta metodología puede aplicarse a diferentes actividades:

- Limpieza de datos.
- Integración con Power Query.
- Generación de fórmulas.
- Construcción de visualizaciones.
- Análisis de datos.

No depende de una funcionalidad específica de Copilot.

Representa una manera estructurada de trabajar con inteligencia artificial.

---

## Buenas prácticas

- Comenzar por el problema que queremos resolver.
- Proporcionar contexto relevante.
- Expresar condiciones y restricciones explícitas.
- Solicitar explicaciones cuando sea necesario.
- Trabajar de manera iterativa.
- Inspeccionar las modificaciones realizadas.
- Validar resultados mediante evidencia.
- No inventar información faltante.
- Utilizar únicamente fuentes y entornos autorizados.
- Priorizar soluciones reutilizables cuando el problema sea recurrente.

---

## Conclusión

Microsoft 365 Copilot permite interactuar con las capacidades de Excel utilizando lenguaje natural.

Sin embargo, aprovechar la inteligencia artificial no consiste solamente en aprender a escribir prompts.

Necesitamos desarrollar una metodología que combine objetivos claros, contexto adecuado, instrucciones precisas, interacción iterativa y validación de resultados.

El conocimiento de las herramientas sigue siendo importante, pero cambia la manera en que lo utilizamos.

**No estamos aprendiendo a pedirle a Copilot que haga clics por nosotros. Estamos aprendiendo a dirigir procesos de análisis de datos mediante inteligencia artificial.**
