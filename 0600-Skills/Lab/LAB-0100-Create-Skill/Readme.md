# Laboratorio: crear y utilizar una Skill personalizada en Copilot para Excel

## Objetivo

Crear una Skill llamada `data-quality-check`, cargarla en Copilot para Excel y utilizarla para identificar problemas de calidad de datos **sin modificar la información original**.

Al finalizar, vas a poder:

- Reconocer la estructura básica de una Skill.
- Crear un archivo `SKILL.md` con instrucciones reutilizables.
- Incorporar una Skill personalizada desde OneDrive.
- Invocarla desde Copilot en Excel y evaluar sus resultados.

## Requisitos

- Excel con Copilot y acceso a **Custom skills**. La disponibilidad puede variar según el entorno y el despliegue de Microsoft 365.
- Acceso a OneDrive con permisos para crear carpetas y cargar archivos.
- Un editor de texto que permita guardar archivos con extensión `.md`.
- Un libro de Excel con datos para analizar. Podés utilizar el archivo de datos integrados de los laboratorios anteriores, sin asumir nombres de hojas o tablas.

> **Importante:** este laboratorio utiliza una Skill basada en instrucciones. No requiere Office.js, JavaScript ni Copilot Studio.

## Parte 1. Preparar el libro de Excel

1. Abrí Excel y el libro con el que vas a trabajar.
2. Identificá la hoja que contiene los datos que querés evaluar.
3. Comprobá que haya encabezados y registros debajo de ellos.
4. Guardá una copia del libro para trabajar en el laboratorio.
5. Revisá visualmente si hay valores faltantes, duplicados o formatos inconsistentes que puedas usar después para contrastar el informe de Copilot.

**Resultado esperado:** tenés un libro disponible para analizar y una referencia inicial sobre sus datos.

## Parte 2. Crear el archivo `SKILL.md`

1. En tu equipo, creá una carpeta llamada `data-quality-check`.
2. Abrí un editor de texto.
3. Copiá el siguiente contenido:

```markdown
---
name: data-quality-check
description: analiza la calidad de los datos en hojas de excel e identifica valores faltantes, duplicados, tipos incorrectos, formatos inconsistentes y valores sospechosos. usar antes de limpiar, transformar o analizar datos.
---

# Data Quality Check

## Objetivo

Evaluar la calidad de los datos de la hoja indicada por el usuario sin modificar los valores originales.

## Procedimiento

1. Identificar las columnas y los tipos de datos aparentes.
2. Buscar valores faltantes o celdas vacías.
3. Identificar posibles registros duplicados y explicar el criterio utilizado.
4. Detectar tipos de datos y formatos inconsistentes.
5. Señalar valores atípicos o sospechosos, sin asumir que son errores.
6. Para cada hallazgo, indicar la columna, describir el problema y mostrar ejemplos verificables.
7. Recomendar posibles correcciones y ordenarlas por prioridad.

## Reglas

- No modificar ni eliminar datos.
- No inventar problemas ni ejemplos.
- Distinguir los problemas confirmados de los posibles problemas.
- No tratar automáticamente los valores atípicos como errores.
- Si no se puede comprobar algo, indicarlo explícitamente.
- Si no está claro qué hoja analizar, preguntar al usuario.

## Resultado esperado

Presentar un informe con:

1. Resumen de calidad de datos.
2. Problemas encontrados y evidencia.
3. Columnas afectadas.
4. Recomendaciones de limpieza.
5. Prioridades sugeridas.
```

4. Guardá el archivo como **`SKILL.md`**, dentro de `data-quality-check`.
5. Comprobá que el archivo no se haya guardado como `SKILL.md.txt`.

La estructura local debe ser:

```text
data-quality-check/
└── SKILL.md
```

**Resultado esperado:** tenés una Skill definida en un archivo Markdown, con nombre, descripción, procedimiento, reglas y formato de salida.

## Parte 3. Cargar la Skill en OneDrive

1. Volvé al libro de Excel y abrí el panel de **Copilot**.
2. En el menú `...` del panel, seleccioná **Manage plugins & skills** (Administrar complementos y Skills).
3. Abrí la sección **Custom skills**.
4. Si es la primera vez, seleccioná **Create OneDrive folder** para crear la carpeta de Skills personalizada.
5. Seleccioná **Open skills folder** para abrir la ubicación correspondiente en OneDrive.
6. Dentro de esa ubicación, cargá la carpeta `data-quality-check` con su archivo `SKILL.md`. Si OneDrive no permite cargar la carpeta completa desde tu interfaz, creá allí la subcarpeta y cargá el archivo dentro.
7. Regresá a Excel y abrí nuevamente el selector de complementos y Skills.
8. Comprobá si aparece `data-quality-check`. Si no aparece, actualizá el panel o volvé a abrir Copilot y revisá la ubicación y el nombre del archivo.

**Resultado esperado:** Copilot reconoce la Skill personalizada.

> Si no aparece la sección **Custom skills**, no des por completado este paso: la funcionalidad puede no estar habilitada en tu entorno. Consultá la documentación oficial y verificá la disponibilidad antes de continuar.

## Parte 4. Ejecutar la Skill

1. En Excel, seleccioná la hoja que querés analizar.
2. Abrí el panel de Copilot.
3. En el cuadro del prompt, seleccioná la Skill desde **Agregar > Elegir complementos y Skills**, o invocala con `@data-quality-check` si aparece disponible.
4. Enviá este prompt:

> Analizá la calidad de los datos de la hoja activa. Identificá problemas concretos, mostrá ejemplos y recomendá correcciones. No modifiques el libro.

5. Leé el informe generado por Copilot.
6. Comprobá que no se hayan modificado los datos originales.

**Resultado esperado:** obtenés un diagnóstico de calidad con ejemplos y recomendaciones, sin cambios en los datos.

## Parte 5. Verificar los resultados

Contrastá el informe de Copilot con la hoja de Excel:

- **Valores faltantes:** ¿los ejemplos señalados corresponden a celdas vacías reales?
- **Duplicados:** ¿se explica si son filas idénticas o coincidencias según determinadas columnas?
- **Formatos:** ¿las inconsistencias indicadas se observan en los datos?
- **Valores sospechosos:** ¿se presentan como posibles anomalías y no como errores confirmados?
- **Trazabilidad del diagnóstico:** ¿cada problema tiene evidencia suficiente para localizarlo?
- **Integridad:** ¿el libro conserva sus datos originales?

Si Copilot menciona un problema que no podés encontrar, pedile que precise la columna, el valor y la evidencia. No consideres validado un hallazgo solo porque aparece en el informe.

## Parte 6. Comprobar la reutilización

1. Abrí otro libro de Excel que contenga datos diferentes.
2. Seleccioná la hoja que querés evaluar.
3. Volvé a invocar `@data-quality-check` con el mismo pedido.
4. Compará ambos informes.

**Pregunta de reflexión:** ¿qué parte del procedimiento se mantuvo igual y qué resultados cambiaron según los datos?

**Resultado esperado:** utilizaste una misma Skill para aplicar criterios de evaluación consistentes a dos conjuntos de datos diferentes.

## Cierre

En este laboratorio creaste una Skill personalizada, la cargaste desde OneDrive y la utilizaste en Copilot para Excel. La Skill permite **reutilizar un procedimiento de diagnóstico**, mientras que los resultados dependen de los datos de cada libro y deben verificarse.

## Documentación oficial

- [Skills en Copilot para Excel (Microsoft Support)](https://support.microsoft.com/en-au/excel/copilot/copilot-in-excel-skills)
- [Skills de Excel con Office.js, versión preliminar (Microsoft Learn)](https://learn.microsoft.com/es-es/office/dev/add-ins/excel/excel-skills)
