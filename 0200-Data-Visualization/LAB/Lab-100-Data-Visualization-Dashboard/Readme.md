# LAB-0100 - Visualización de datos y construcción de dashboards con Copilot en Excel

## Objetivo

Utilizar Microsoft 365 Copilot para transformar preguntas de negocio en indicadores y visualizaciones, construyendo un dashboard interactivo que permita explorar la actividad operativa de una entidad bancaria.

El laboratorio está orientado al desarrollo de capacidades de Self-Service Analytics, reduciendo tareas manuales y facilitando la creación de herramientas de análisis reutilizables.

El objetivo no es aprender a crear gráficos mediante una secuencia de menús, sino comprender cómo podemos describir qué información necesitamos visualizar y utilizar Copilot para ayudarnos a construir una solución.

## En este laboratorio aprenderás

- Formular preguntas de negocio que requieran visualizaciones.
- Seleccionar gráficos adecuados según el objetivo del análisis.
- Utilizar Copilot para generar indicadores.
- Crear tablas dinámicas y gráficos mediante lenguaje natural.
- Organizar visualizaciones en un dashboard.
- Incorporar filtros y segmentaciones.
- Verificar la consistencia de los resultados.

---

## Requisitos

- Microsoft 365 con acceso a Copilot en Excel.
- Excel para Microsoft 365 o Excel para la Web.
- El archivo `04_Datos_Integrados.xlsx`.
- Acceso a Internet.

> [!IMPORTANT]
> Copilot puede proponer o realizar modificaciones en el libro.
>
> Revisá las propuestas antes de aceptarlas.
>
> Algunas operaciones pueden requerir intervención desde la interfaz de Excel según las capacidades disponibles.

---

## Plan de trabajo

**Duración de referencia: 45 minutos**

| Actividad | Duración |
|---|---:|
| Preguntas de negocio e indicadores | 5 min |
| Generación de gráficos con Copilot | 20 min |
| Construcción del dashboard | 10 min |
| Interactividad y validación | 10 min |
| **Total** | **45 min** |

---

# Parte 1. Preguntas de negocio e indicadores

## Paso 1. Comprender el escenario

Imaginemos que trabajamos en el área de análisis de operaciones de una entidad bancaria.

Disponemos de información integrada de:

- Operaciones bancarias.
- Clientes.
- Productos financieros.

La dirección del área necesita comprender qué está ocurriendo con la actividad operativa.

Nos solicita responder las siguientes preguntas:

1. ¿Cuántas operaciones se realizaron?
2. ¿Qué importe total representan?
3. ¿Cómo evolucionó la actividad durante el año?
4. ¿Qué sucursales concentran mayor cantidad de operaciones?
5. ¿Cómo se distribuyen las operaciones según su estado?

Queremos construir una herramienta que permita explorar estas preguntas de manera integrada.

## Paso 2. Preparar el entorno

Abrí el archivo:

`04_Datos_Integrados.xlsx`

Guardá una copia de trabajo llamada:

`06_Dashboard_Copilot.xlsx`

Identificá la hoja que contiene los datos integrados.

Trabajaremos principalmente con las columnas:

- `OperationID`
- `OperationDate`
- `Branch`
- `AmountBOB`
- `Status`

Creá una hoja llamada:

`Dashboard`

Esta hoja reunirá los indicadores, gráficos y filtros.

## Paso 3. Definir los indicadores

Nuestro dashboard tendrá tres indicadores principales:

- **Total de operaciones:** cantidad de registros de operaciones.
- **Importe total registrado:** suma de AmountBOB.
- **Operaciones completadas:** cantidad de operaciones cuyo Status sea "Completada".

> [!NOTE]
> El importe total registrado no representa necesariamente ingresos, rentabilidad ni dinero efectivamente procesado.

## Paso 4. Solicitar los indicadores a Copilot

Abrí Copilot y enviá el siguiente prompt:

### Prompt

Analiza los datos de operaciones bancarias de la hoja actual.

Necesito construir tres indicadores para un dashboard:

1. Cantidad total de operaciones, contando OperationID.
2. Importe total registrado, sumando AmountBOB.
3. Cantidad de operaciones cuyo Status sea "Completada".

Expresa los importes en bolivianos (BOB).

Utiliza los datos del libro y no inventes valores.

Antes de realizar cambios, explica cómo calcularás cada indicador.

### Revisar el resultado

Comprobá que:

- Se utilicen las columnas correctas.
- Los importes se sumen.
- Los identificadores se cuenten.
- El estado "Completada" se utilice únicamente para el tercer indicador.

### Indicadores reutilizables

Para incorporar estos resultados al dashboard, solicitá:

### Prompt

Crea los indicadores utilizando cálculos basados en los datos del libro.

No escribas resultados como números fijos.

Organízalos en una hoja auxiliar llamada Indicadores.

Necesito que los cálculos puedan actualizarse cuando cambien los datos.

Explica qué indicadores podrían responder a una segmentación por sucursal y cuáles necesitarían una configuración adicional.

> [!IMPORTANT]
> Los indicadores calculados mediante fórmulas independientes no responden automáticamente a las segmentaciones de tablas dinámicas.
>
> Durante el laboratorio identificaremos cuáles pueden conectarse a los filtros.
>
> Los indicadores que no respondan a una segmentación deberán identificarse como totales generales.

---

# Parte 2. Generación de gráficos con Copilot

## Paso 5. Evolución mensual de operaciones

### Pregunta de negocio

**¿Cómo evolucionó la cantidad de operaciones durante el año?**

Queremos observar cambios en la actividad a lo largo del tiempo.

### Tipo de gráfico

**Gráfico de líneas.**

Permite representar la evolución de una medida a través de diferentes períodos.

### Prompt

Analiza los datos de operaciones de la hoja actual.

Quiero visualizar la evolución mensual de la cantidad de operaciones.

Utiliza:

- OperationDate para identificar los períodos.
- OperationID para contar las operaciones.

Agrupa los registros por año y mes.

Crea una tabla dinámica y un gráfico de líneas.

Ordena los períodos cronológicamente.

Utiliza el título:

"Evolución mensual de operaciones".

No mezcles meses correspondientes a diferentes años.

### Comprobación

- Los meses deben estar ordenados cronológicamente.
- El eje vertical debe representar cantidades.
- Los identificadores deben contarse, no sumarse.
- Las fechas deben corresponder a los datos disponibles.

> [!NOTE]
> Si Copilot no puede agrupar directamente las fechas, revisá las opciones de agrupación de la tabla dinámica.

---

## Paso 6. Comparación de operaciones por sucursal

### Pregunta de negocio

**¿Qué sucursales concentran mayor cantidad de operaciones?**

Queremos comparar categorías.

### Tipo de gráfico

**Gráfico de barras horizontales.**

Facilita la comparación entre diferentes sucursales.

### Prompt

Analiza los datos de operaciones bancarias.

Necesito comparar la cantidad de operaciones realizadas por sucursal.

Utiliza:

- Branch para agrupar las operaciones.
- OperationID para contar los registros.

Crea una tabla dinámica y un gráfico de barras horizontales.

Ordena las sucursales de mayor a menor cantidad de operaciones.

Utiliza el título:

"Operaciones por sucursal".

### Comprobación

- Cada sucursal debe aparecer una sola vez.
- Los registros deben contarse correctamente.
- Las barras deben estar ordenadas.
- El gráfico debe representar cantidades y no importes.

---

## Paso 7. Distribución de operaciones por estado

### Pregunta de negocio

**¿Cómo se distribuyen las operaciones según su estado en cada sucursal?**

Queremos comparar tanto el volumen como la composición de la actividad.

### Tipo de gráfico

**Gráfico de columnas apiladas.**

Permite representar diferentes estados dentro de cada sucursal.

### Prompt

Analiza los datos de operaciones bancarias.

Quiero comparar la distribución de operaciones por estado entre las sucursales.

Utiliza:

- Branch como categoría principal.
- Status como series.
- Cantidad de OperationID como medida.

Crea una tabla dinámica y un gráfico de columnas apiladas.

Utiliza colores diferentes para cada estado.

Conserva los estados "Sin informar" como una categoría independiente cuando existan.

Utiliza el título:

"Operaciones por estado y sucursal".

### Comprobación

- Cada columna debe representar una sucursal.
- Los colores deben representar los estados.
- La altura total debe corresponder a la cantidad de operaciones.
- No deben omitirse categorías existentes.

---

# Parte 3. Construcción del dashboard

## Paso 8. Organizar los indicadores y gráficos

Ya tenemos:

### Indicadores

- Total de operaciones.
- Importe total registrado.
- Operaciones completadas.

### Gráficos

- Evolución mensual.
- Operaciones por sucursal.
- Operaciones por estado y sucursal.

Ahora queremos reunirlos en una única interfaz.

### Prompt

Quiero construir un dashboard de operaciones bancarias en la hoja Dashboard.

Utiliza los indicadores y gráficos que generamos anteriormente.

Organiza los elementos de la siguiente manera:

En la parte superior:

- Total de operaciones.
- Importe total registrado en BOB.
- Operaciones completadas.

Debajo:

- Evolución mensual de operaciones.
- Operaciones por sucursal.
- Operaciones por estado y sucursal.

Utiliza una distribución clara, profesional y fácil de interpretar.

Agrega el título:

"Dashboard de Operaciones Bancarias".

No modifiques los datos originales.

Si no podés organizar automáticamente alguno de los elementos, indicame qué operación requiere intervención manual.

### Comprobación

- Los indicadores deben ser legibles.
- Los gráficos deben tener títulos descriptivos.
- No debe haber elementos superpuestos.
- Los importes deben expresarse en BOB.
- Cada gráfico debe responder una pregunta diferente.

> [!NOTE]
> Si Copilot no puede mover u organizar los gráficos, utilizá las herramientas de Excel para ubicarlos en la hoja Dashboard.
>
> Conservá las tablas dinámicas auxiliares que alimentan las visualizaciones.

---

# Parte 4. Interactividad

## Paso 9. Incorporar una segmentación por sucursal

Queremos que el usuario pueda seleccionar una sucursal y explorar la información correspondiente.

Utilizaremos el campo:

`Branch`

### Prompt

Quiero incorporar una segmentación por sucursal al dashboard.

Utiliza el campo Branch.

Revisa las tablas dinámicas que creamos y determina cuáles pueden compartir una misma segmentación.

Necesito que el filtro controle al menos dos visualizaciones, si sus conexiones son compatibles.

Antes de realizar cambios, explica qué tablas dinámicas pueden conectarse.

No modifiques los datos originales.

### Revisar el resultado

Comprobá que:

- La segmentación se haya creado.
- Muestre las sucursales disponibles.
- Esté vinculada a una tabla dinámica.
- Existan conexiones compatibles con otras visualizaciones.

## Paso 10. Conectar las visualizaciones

Si Copilot no puede establecer las conexiones automáticamente, utilizá las herramientas de Excel.

1. Seleccioná la segmentación.
2. Buscá la opción de conexiones de informe.
3. Revisá las tablas dinámicas disponibles.
4. Seleccioná las tablas dinámicas compatibles.
5. Confirmá los cambios.

> [!IMPORTANT]
> Las segmentaciones pueden controlar varias tablas dinámicas cuando comparten un origen o una caché compatible.
>
> No todas las tablas dinámicas independientes pueden compartir una misma segmentación.
>
> Si alguna tabla dinámica no aparece entre las conexiones disponibles, no debemos asumir que puede conectarse.

### Alternativa

Si no es posible conectar varias visualizaciones:

- Conservá la segmentación sobre una tabla dinámica compatible.
- Identificá qué gráficos responden al filtro.
- Mantené las demás visualizaciones como vistas generales.

No presentes el dashboard como completamente interactivo si solamente algunos elementos responden a los filtros.

---

# Parte 5. Validación del dashboard

## Paso 11. Probar la interactividad

Seleccioná una sucursal mediante la segmentación.

Observá qué elementos cambian.

Después seleccioná otra sucursal.

Comprobá nuevamente los resultados.

### Checklist

- [ ] Los indicadores muestran valores correctos.
- [ ] Los gráficos utilizan las columnas adecuadas.
- [ ] Los períodos están ordenados cronológicamente.
- [ ] Las sucursales aparecen correctamente agrupadas.
- [ ] Los estados están representados sin omisiones.
- [ ] La segmentación permite seleccionar sucursales.
- [ ] Las visualizaciones conectadas responden correctamente.
- [ ] Los elementos no conectados están identificados como vistas generales.

## Paso 12. Comprobar un resultado con Copilot

### Prompt

Revisa el dashboard de operaciones bancarias.

Comprueba que:

- Los indicadores correspondan a las medidas solicitadas.
- Los gráficos utilicen las columnas correctas.
- Los períodos estén ordenados cronológicamente.
- Las categorías estén agrupadas correctamente.
- Los filtros funcionen sobre las visualizaciones conectadas.

No modifiques automáticamente el dashboard.

Presenta una lista breve de posibles problemas.

### Validación

Seleccioná al menos un indicador y contrastalo con una tabla dinámica o un cálculo independiente.

No consideres validado el resultado únicamente porque Copilot indique que es correcto.

---

# Ejercicios adicionales

Los siguientes ejercicios permiten ampliar el dashboard.

No es necesario realizarlos durante los 45 minutos de clase.

## A. Filtro temporal

### Pregunta de negocio

¿Cómo cambia la actividad cuando seleccionamos diferentes períodos?

### Prompt

Quiero incorporar un filtro temporal al dashboard.

Utiliza OperationDate para permitir seleccionar períodos.

Si es posible, crea una escala de tiempo vinculada a las tablas dinámicas compatibles.

Explica qué visualizaciones podrán responder al filtro.

No modifiques los datos originales.

---

## B. Importe por categoría de producto

### Pregunta de negocio

¿Qué categorías de productos concentran mayor importe de operaciones completadas?

### Prompt

Analiza los datos de operaciones bancarias.

Crea una tabla dinámica y un gráfico de columnas que comparen el importe total de operaciones completadas por ProductCategory.

Utiliza AmountBOB y considera únicamente los registros cuyo Status sea "Completada".

Ordena las categorías de mayor a menor importe.

Expresa los valores en BOB.

---

## C. Distribución de importes

### Pregunta de negocio

¿Cómo se distribuyen los importes de las operaciones completadas?

### Prompt

Crea un histograma que muestre la distribución de AmountBOB para las operaciones cuyo Status sea "Completada".

Utiliza intervalos adecuados para observar la distribución.

Explica cómo se definieron los intervalos.

---

## D. Operaciones por canal

### Pregunta de negocio

¿Qué canales concentran mayor cantidad de operaciones?

### Prompt

Crea una tabla dinámica y un gráfico de barras que comparen la cantidad de operaciones por Channel.

Cuenta OperationID y ordena los resultados de mayor a menor.

---

## E. Operaciones por segmento

### Pregunta de negocio

¿Qué segmentos de clientes registran mayor actividad?

### Prompt

Crea una tabla dinámica que muestre la cantidad de operaciones por Segment.

Genera un gráfico adecuado para comparar los resultados.

---

# En este laboratorio aprendiste

- **Preguntas de negocio:** cómo definir qué información necesitamos visualizar.
- **Selección de gráficos:** cómo elegir representaciones adecuadas para comparaciones, tendencias y composiciones.
- **Copilot:** cómo solicitar indicadores, tablas dinámicas y gráficos mediante lenguaje natural.
- **Dashboards:** cómo integrar información en una interfaz de análisis.
- **Interactividad:** cómo utilizar filtros y comprender sus conexiones.
- **Validación:** cómo comprobar la consistencia entre datos, indicadores y gráficos.

# Conclusión

En este laboratorio utilizamos Copilot para transformar preguntas de negocio en indicadores y visualizaciones.

Partimos de información integrada y construimos una interfaz para explorar la actividad operativa de una entidad bancaria.

El objetivo no fue aprender a crear gráficos de manera aislada.

Fue comprender cómo seleccionar, construir y combinar visualizaciones para responder preguntas relevantes.

**Un dashboard no es simplemente una colección de gráficos. Es una herramienta para explorar información y apoyar la toma de decisiones.**

La inteligencia artificial puede ayudarnos a construir esa herramienta, pero necesitamos comprender los datos, las medidas y las relaciones para garantizar que los resultados sean confiables.
