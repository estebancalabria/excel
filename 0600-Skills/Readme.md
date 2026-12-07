# Skills en Microsoft Copilot para Excel

## ¿Qué son las Skills?

Las **Skills** son conjuntos de instrucciones reutilizables que amplían las capacidades de Copilot para realizar tareas específicas. Permiten definir **cómo debe abordar una tarea**, qué pasos seguir, qué criterios aplicar y qué resultado producir.

En lugar de repetir un prompt extenso cada vez, podemos invocar una Skill para aplicar un procedimiento consistente sobre diferentes libros de Excel.

> **Idea clave:** un prompt describe lo que queremos hacer en una interacción; una Skill permite reutilizar una forma de trabajar.

## ¿Para qué sirven?

- **Estandarizar procesos:** aplicar los mismos criterios en tareas recurrentes.
- **Reducir instrucciones repetitivas:** reutilizar procedimientos sin volver a redactarlos.
- **Guiar tareas complejas:** dividir el trabajo en pasos y definir verificaciones.
- **Compartir conocimiento:** documentar buenas prácticas para que otros puedan reutilizarlas.
- **Adaptar Copilot:** incorporar instrucciones específicas de un equipo o proceso.

## Tipos de Skills en Copilot para Excel

| Tipo | Descripción |
| --- | --- |
| **Integradas de Microsoft** | Skills administradas por Microsoft para tareas comunes, como limpieza de datos, diseño de gráficos y formato. |
| **Personalizadas** | Skills creadas por el usuario o la organización, con instrucciones propias y almacenadas en OneDrive. |
| **De complementos** | Capacidades proporcionadas por complementos de Microsoft, de una organización o de terceros. Su disponibilidad puede variar. |

Entre las Skills integradas documentadas se encuentran `@clean-data`, `@chart-design`, `@brandkit`, `@theme-design` y `@skill-builder`. La lista visible depende de las funcionalidades disponibles en el entorno.

## ¿Cómo se utilizan?

1. Abrí un libro en Excel y el panel de **Copilot**.
2. En el cuadro del prompt, elegí **Agregar > Elegir complementos y Skills** para explorar las disponibles.
3. Seleccioná una Skill o invocala directamente mediante `@nombre-de-la-skill`.
4. Describí la tarea y revisá el resultado en el libro.

**Ejemplo de prompt:**

> `@clean-data Revisá los datos de esta hoja e identificá valores faltantes, duplicados y formatos inconsistentes. Explicá los problemas detectados antes de aplicar cambios.`

El nombre exacto y la disponibilidad de una Skill deben comprobarse en la interfaz de cada entorno.

## ¿Se puede ver el contenido de las Skills?

- **Skills personalizadas:** sí. Sus instrucciones están definidas en archivos que podés consultar y editar.
- **Skills integradas de Microsoft:** Microsoft documenta su propósito y uso, pero eso no implica que publique el contenido interno completo de cada Skill. No debe asumirse que su `SKILL.md` está disponible para inspección.

## Crear una Skill personalizada

Las Skills personalizadas siguen un formato basado en carpetas, con un archivo obligatorio llamado `SKILL.md`. Este archivo describe cuándo usar la Skill y cómo ejecutar el procedimiento.

Estructura conceptual:

    analisis-exploratorio/
    ├── SKILL.md
    ├── references/       # Opcional: documentación de apoyo
    └── scripts/          # Opcional: scripts de automatización

### Ejemplo didáctico de `SKILL.md`

    ---
    name: analisis-exploratorio
    description: Guía para explorar datos tabulares en Excel, identificar problemas de calidad y resumir hallazgos.
    ---

    # Análisis exploratorio de datos

    ## Cuándo utilizar esta Skill
    Cuando el usuario necesite comprender un conjunto de datos antes de analizarlo.

    ## Procedimiento
    1. Identificar las columnas y sus tipos de datos.
    2. Revisar valores faltantes, duplicados e inconsistencias.
    3. Examinar distribuciones y valores atípicos.
    4. Proponer visualizaciones relevantes para las preguntas de negocio.
    5. Resumir hallazgos y limitaciones.

    ## Criterios
    - No inventar valores ni conclusiones.
    - No modificar datos originales sin indicarlo.
    - Diferenciar observaciones de interpretaciones.

    ## Resultado esperado
    Entregar un resumen claro de los hallazgos y sugerir próximos análisis.

Este ejemplo ilustra el formato y el enfoque; no garantiza que cada paso se ejecute automáticamente en todos los entornos.

## Cargar una Skill propia en Excel

Según la documentación de Microsoft:

1. Abrí **Copilot** en Excel.
2. En el menú de configuración (`...`), ingresá a **Manage plugins & skills**.
3. Abrí **Custom skills**.
4. Seleccioná **Create OneDrive folder** para crear la carpeta destinada a Skills.
5. Abrí esa carpeta y agregá una subcarpeta para tu Skill, con su archivo `SKILL.md`.
6. Volvé a Copilot y comprobá que la Skill aparezca entre las disponibles.

También existe `@skill-builder`, que permite crear Skills a partir de instrucciones y flujos de trabajo, aunque su disponibilidad está sujeta al despliegue de la funcionalidad.

## Skills y automatización avanzada

Una Skill puede contener instrucciones y materiales de referencia. Para escenarios más avanzados, Microsoft documenta la integración con **Office.js** y scripts de JavaScript capaces de interactuar con el libro de Excel.

**Atención:** la documentación de desarrollo de Skills de Excel con Office.js indica que esta capacidad está en **versión preliminar**. Conviene distinguirla de las Skills personalizadas basadas principalmente en instrucciones.

## Ejemplo de aplicación: análisis de datos

Una Skill podría estandarizar el siguiente proceso:

1. **Comprender los datos:** identificar estructura, columnas y contexto.
2. **Evaluar calidad:** detectar faltantes, duplicados y errores de formato.
3. **Preparar datos:** proponer transformaciones justificadas.
4. **Explorar patrones:** analizar distribuciones, tendencias y anomalías.
5. **Visualizar:** elegir gráficos adecuados para responder preguntas de negocio.
6. **Comunicar resultados:** presentar hallazgos, limitaciones y recomendaciones.

La Skill guía el procedimiento; **no reemplaza la revisión humana ni garantiza la calidad de los resultados**.

## Conceptos clave

- **Prompt:** instrucción para una interacción concreta.
- **Skill:** procedimiento reutilizable que orienta a Copilot en tareas específicas.
- **`SKILL.md`:** archivo que define las instrucciones de una Skill personalizada.
- **Invocación con `@`:** forma de solicitar una Skill concreta desde Copilot.
- **OneDrive:** ubicación donde se almacenan las Skills personalizadas de Excel.

## Documentación oficial

- [Microsoft Support: Skills en Copilot para Excel](https://support.microsoft.com/es-es/excel/copilot/copilot-in-excel-skills)
- [Microsoft Learn: Skills de Copilot para Excel con Office.js (versión preliminar)](https://learn.microsoft.com/es-es/office/dev/add-ins/excel/excel-skills)

> **Nota:** las opciones, nombres y funcionalidades pueden cambiar según la versión de Excel, el despliegue y la configuración de Microsoft 365.
