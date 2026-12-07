# LAB-0100 - Generación de fórmulas con Copilot en Excel

## Objetivo

Utilizar Microsoft 365 Copilot para generar, comprender y validar fórmulas de Excel mediante instrucciones en lenguaje natural, construyendo cálculos e indicadores que permitan analizar las operaciones de una entidad bancaria.

Este laboratorio continúa el trabajo realizado en los ejercicios de limpieza e integración de datos con Power Query.

El objetivo no es aprender a escribir manualmente cada fórmula, sino comprender cómo podemos describir una necesidad de negocio y utilizar Copilot para construir una solución.

## En este laboratorio aprenderás

- Generar fórmulas utilizando lenguaje natural.
- Crear columnas calculadas mediante condiciones.
- Calcular indicadores operativos.
- Utilizar fórmulas con múltiples criterios.
- Trabajar con fechas y períodos.
- Aplicar formato condicional mediante Copilot.
- Explicar y comprender fórmulas existentes.
- Verificar los resultados generados por inteligencia artificial.

---

## Requisitos

Para completar este laboratorio necesitarás:

- Una cuenta de Microsoft 365 con acceso a Copilot en Excel.
- Excel para Microsoft 365 o Excel para la Web.
- El archivo `04_Datos_Integrados.xlsx` generado en el laboratorio de Power Query.
- Acceso a Internet.

> [!IMPORTANT]
> Copilot puede proponer o realizar modificaciones en el libro.
> Revisá las fórmulas y los cambios antes de aceptarlos.
>
> Las funcionalidades disponibles pueden variar según la configuración de Microsoft 365.

---

# Parte 1. Preparar el entorno

## Paso 1. Abrir los datos integrados

Abrí el archivo:

`04_Datos_Integrados.xlsx`

Este libro contiene la información consolidada de:

- Operaciones bancarias.
- Clientes.
- Productos financieros.

La tabla que utilizaremos se llama:

`tblOperacionesConsolidadas`

Contiene las siguientes columnas:

| Columna | Descripción |
|---|---|
| OperationID | Identificador de la operación |
| OperationDate | Fecha de la operación |
| ClientID | Identificador del cliente |
| CustomerName | Nombre del cliente |
| Segment | Segmento del cliente |
| Region | Región |
| ProductID | Identificador del producto |
| ProductName | Nombre del producto |
| ProductCategory | Categoría del producto |
| Branch | Sucursal |
| OperationType | Tipo de operación |
| AmountBOB | Importe en bolivianos |
| Status | Estado de la operación |
| Channel | Canal utilizado |

No necesitamos volver a limpiar ni integrar los datos.

Vamos a utilizar esta información para construir nuevos cálculos con Copilot.

## Paso 2. Crear una copia de trabajo

Para conservar el resultado del laboratorio de Power Query, creá una copia del libro llamada:

`05_Formulas_Copilot.xlsx`

Trabajaremos sobre esta copia.

> [!NOTE]
> Las columnas agregadas directamente sobre una tabla cargada mediante Power Query pueden verse afectadas por una actualización.
>
> Para este laboratorio trabajaremos sobre una copia de la tabla consolidada, independiente de la consulta original.
>
> Copiá la tabla `tblOperacionesConsolidadas` a una nueva hoja llamada `Analisis_Formulas`, conservando los encabezados y los valores.
>
> Convertí el rango copiado en una tabla de Excel y asignale el nombre `tblAnalisisOperaciones`.
>
> Esta será nuestra tabla de trabajo para los siguientes ejercicios.

---

# Parte 2. Generar fórmulas condicionales

## Paso 3. Calcular el importe de las operaciones completadas

Queremos calcular el importe correspondiente a las operaciones que tienen estado `Completada`.

Para este ejercicio utilizaremos una regla sencilla:

- Si la operación está completada, conservar su importe.
- En cualquier otro caso, devolver cero.

El resultado se utilizará para calcular indicadores sobre las operaciones completadas.

### Abrir Copilot

Seleccioná una celda de la tabla `tblAnalisisOperaciones`.

Abrí Copilot en Excel.

Utilizá el modo que permita modificar el libro, si está disponible.

### Prompt

Genera una nueva columna llamada ImporteCompletado en la tabla tblAnalisisOperaciones.

Utiliza una fórmula de Excel que devuelva el valor de AmountBOB cuando Status sea "Completada".

En cualquier otro caso, devuelve cero.

Utiliza referencias estructuradas.

Explica la fórmula antes de aplicarla y completa la columna para todas las operaciones.

### Resultado esperado

Copilot debería generar una fórmula equivalente a:

`=SI([@Status]="Completada";[@AmountBOB];0)`

En Excel configurado en inglés:

`=IF([@Status]="Completada",[@AmountBOB],0)`

La fórmula utiliza la función condicional `SI` o `IF`.

### Validación

Revisá algunos registros:

| Status | AmountBOB | ImporteCompletado |
|---|---:|---:|
| Completada | 1.500 | 1.500 |
| Pendiente | 2.000 | 0 |
| Rechazada | 3.000 | 0 |
| Revertida | 1.000 | 0 |
| Sin informar | 500 | 0 |

Los valores son ejemplos ilustrativos.

> [!IMPORTANT]
> El cero representa el resultado de nuestra regla de cálculo.
> No significa que las operaciones pendientes o rechazadas tengan un importe original de cero.

**¿Qué aprendimos?**

Podemos transformar una condición de negocio en una fórmula de Excel utilizando lenguaje natural.

---

# Parte 3. Construir indicadores operativos

## Paso 4. Contar operaciones pendientes

Ahora queremos responder una pregunta:

**¿Cuántas operaciones se encuentran pendientes?**

En lugar de filtrar manualmente la tabla y contar los registros, vamos a pedirle a Copilot que genere una fórmula.

### Prompt

Genera una fórmula de Excel que cuente cuántas operaciones de la tabla tblAnalisisOperaciones tienen el estado "Pendiente".

Utiliza la columna Status.

Explica qué función utilizaste y cómo funciona.

### Resultado esperado

Una fórmula equivalente a:

`=CONTAR.SI(tblAnalisisOperaciones[Status];"Pendiente")`

En inglés:

`=COUNTIF(tblAnalisisOperaciones[Status],"Pendiente")`

### Validación

Comprobá el resultado utilizando un filtro sobre la columna `Status`.

La cantidad de registros pendientes debería coincidir con el resultado de la fórmula.

---

## Paso 5. Calcular el importe total de operaciones completadas

Ahora queremos conocer el importe total de las operaciones completadas.

### Prompt

Genera una fórmula que calcule el importe total de las operaciones cuyo Status sea "Completada".

Utiliza la columna AmountBOB de tblAnalisisOperaciones.

No incluyas operaciones pendientes, rechazadas, revertidas ni estados sin informar.

Explica la fórmula generada.

### Resultado esperado

Una fórmula equivalente a:

`=SUMAR.SI(tblAnalisisOperaciones[Status];"Completada";tblAnalisisOperaciones[AmountBOB])`

En inglés:

`=SUMIF(tblAnalisisOperaciones[Status],"Completada",tblAnalisisOperaciones[AmountBOB])`

### Validación

Compará el resultado con la suma de la columna `ImporteCompletado` que creamos anteriormente.

Ambos cálculos deberían coincidir si las fórmulas y los datos son correctos.

**¿Qué aprendimos?**

Podemos utilizar diferentes fórmulas para resolver un mismo problema y contrastar los resultados.

---

# Parte 4. Fórmulas con múltiples condiciones

## Paso 6. Calcular operaciones completadas por sucursal

Ahora queremos responder una pregunta más específica:

**¿Cuál es el importe total de las operaciones completadas en La Paz?**

Para responderla necesitamos combinar dos condiciones:

- La sucursal debe ser La Paz.
- El estado debe ser Completada.

### Prompt

Genera una fórmula de Excel que calcule el importe total de las operaciones completadas en la sucursal "La Paz".

Utiliza la tabla tblAnalisisOperaciones.

Considera las siguientes condiciones:

- Branch debe ser "La Paz".
- Status debe ser "Completada".

Suma los valores de AmountBOB que cumplan ambas condiciones.

Explica cómo funciona la fórmula.

### Resultado esperado

Una fórmula equivalente a:

`=SUMAR.SI.CONJUNTO(tblAnalisisOperaciones[AmountBOB];tblAnalisisOperaciones[Branch];"La Paz";tblAnalisisOperaciones[Status];"Completada")`

En inglés:

`=SUMIFS(tblAnalisisOperaciones[AmountBOB],tblAnalisisOperaciones[Branch],"La Paz",tblAnalisisOperaciones[Status],"Completada")`

### Validación

Aplicá filtros sobre las columnas:

- Branch = La Paz.
- Status = Completada.

Comprobá que la suma de los importes visibles coincida con el resultado de la fórmula.

**¿Qué aprendimos?**

Copilot puede ayudarnos a construir fórmulas con múltiples condiciones sin necesidad de recordar toda su sintaxis.

---

# Parte 5. Trabajar con fechas

## Paso 7. Obtener el mes de cada operación

Queremos preparar la información para analizar la evolución de las operaciones a lo largo del tiempo.

Para ello, necesitamos identificar el mes correspondiente a cada operación.

### Prompt

Crea una nueva columna llamada MesOperacion en tblAnalisisOperaciones.

Utiliza OperationDate para obtener el número de mes correspondiente a cada operación.

El resultado debe ser un número entre 1 y 12.

Genera una fórmula de Excel utilizando referencias estructuradas y explica cómo funciona.

### Resultado esperado

Una fórmula equivalente a:

`=MES([@OperationDate])`

En inglés:

`=MONTH([@OperationDate])`

### Validación

Comprobá algunos registros:

| OperationDate | MesOperacion |
|---|---:|
| 2025-01-15 | 1 |
| 2025-04-20 | 4 |
| 2025-08-10 | 8 |
| 2025-12-05 | 12 |

---

## Paso 8. Obtener el trimestre

Ahora queremos clasificar las operaciones según el trimestre del año.

### Prompt

Crea una nueva columna llamada Trimestre en tblAnalisisOperaciones.

Calcula el trimestre correspondiente a cada OperationDate.

El resultado debe mostrarse como:

T1, T2, T3 o T4.

Utiliza una fórmula de Excel y explica cómo obtiene el trimestre a partir de la fecha.

### Resultado esperado

Una fórmula equivalente a:

`="T"&ENTERO((MES([@OperationDate])-1)/3)+1`

La expresión debe agrupar el cálculo numérico antes de concatenarlo con el texto:

`="T"& (ENTERO((MES([@OperationDate])-1)/3)+1)`

En inglés:

`="T"&(INT((MONTH([@OperationDate])-1)/3)+1)`

### Validación

| Mes | Trimestre |
|---|---|
| Enero | T1 |
| Abril | T2 |
| Julio | T3 |
| Octubre | T4 |

**¿Qué aprendimos?**

Podemos crear nuevas variables mediante fórmulas para facilitar posteriores análisis temporales.

---

# Parte 6. Formato condicional con Copilot

## Paso 9. Destacar operaciones según su estado

Además de calcular indicadores, podemos utilizar Copilot para identificar visualmente registros que cumplen determinadas condiciones.

En este ejercicio queremos distinguir las operaciones según su estado.

Utilizaremos los siguientes colores:

- Pendiente: amarillo.
- Rechazada: rojo claro.
- Sin informar: naranja.

Estos colores son únicamente una convención visual del laboratorio.

### Prompt

Aplica formato condicional a las filas de tblAnalisisOperaciones según la columna Status.

Utiliza:

- Amarillo para las operaciones con Status "Pendiente".
- Rojo claro para las operaciones con Status "Rechazada".
- Naranja para las operaciones con Status "Sin informar".

No modifiques los valores de las celdas.

Aplica el formato únicamente a los registros que cumplan estas condiciones.

### Validación

Comprobá que:

- Las operaciones pendientes aparezcan en amarillo.
- Las rechazadas aparezcan en rojo claro.
- Las operaciones sin estado informado aparezcan en naranja.
- Los demás registros no reciban esos colores.

**¿Qué aprendimos?**

Podemos utilizar lenguaje natural para aplicar reglas visuales que faciliten la identificación de información relevante.

---

# Parte 7. Comprender y validar las fórmulas

## Paso 10. Explicar una fórmula existente

Una de las ventajas de Copilot es que también puede ayudarnos a comprender fórmulas que no conocemos.

Seleccioná una fórmula generada durante el laboratorio.

### Prompt

Explica paso a paso esta fórmula de Excel.

Identifica:

- Las funciones utilizadas.
- Los argumentos.
- Las condiciones.
- El resultado esperado.

Explica también qué errores podrían afectar su funcionamiento.

### Verificación

Revisá si la explicación coincide con la fórmula que aparece en Excel.

No aceptes automáticamente una explicación que no corresponda con el cálculo realizado.

---

## Paso 11. Comprobación final

Vamos a pedirle a Copilot que revise las fórmulas creadas.

### Prompt

Revisa las fórmulas que generamos en tblAnalisisOperaciones.

Comprueba que:

- Las referencias correspondan a las columnas correctas.
- Las condiciones sean consistentes.
- Los importes se calculen sobre los registros correspondientes.
- Los cálculos temporales utilicen fechas válidas.

No modifiques las fórmulas sin explicar primero los problemas encontrados.

### Validación

Elegí al menos uno de los indicadores y comprobalo mediante un procedimiento independiente de Copilot.

> [!IMPORTANT]
> Una fórmula puede ser sintácticamente correcta y producir un resultado incorrecto si utiliza condiciones o referencias equivocadas.

---

# Parte 8. Guardar el trabajo

## Paso 12. Guardar el archivo

Guardá los cambios en:

`05_Formulas_Copilot.xlsx`

Verificá que el libro contenga:

- La tabla de operaciones integradas.
- La tabla `tblAnalisisOperaciones`.
- Las columnas calculadas.
- Los indicadores generados.
- El formato condicional aplicado.

Conservá el libro para utilizar los datos y los indicadores en los próximos laboratorios.

---

# Ejercicios adicionales

Los siguientes ejercicios permiten continuar explorando las capacidades de Copilot.

No es necesario realizarlos todos durante la capacitación.

## A. Contar operaciones rechazadas

Genera una fórmula que cuente cuántas operaciones tienen Status "Rechazada".

## B. Calcular el importe promedio de operaciones completadas

Genera una fórmula que calcule el promedio de AmountBOB únicamente para las operaciones con Status "Completada".

## C. Contar operaciones por canal

Genera una fórmula que cuente cuántas operaciones se realizaron mediante el canal "Digital".

## D. Calcular operaciones por segmento

Genera una fórmula que calcule el importe total de las operaciones completadas correspondientes al segmento "Pyme".

## E. Identificar operaciones de importe elevado

Crea una nueva columna llamada ImporteElevado.

Utiliza una fórmula que devuelva "Sí" cuando AmountBOB sea superior a 10000 y "No" en caso contrario.

El umbral de BOB 10.000 es ilustrativo y no representa una política operativa del banco.

---

# En este laboratorio aprendiste

- **Fórmulas condicionales:** cómo construir cálculos basados en reglas.
- **Indicadores operativos:** cómo contar operaciones y sumar importes.
- **Múltiples condiciones:** cómo combinar criterios para responder preguntas específicas.
- **Cálculos temporales:** cómo generar nuevas variables a partir de fechas.
- **Formato condicional:** cómo destacar información mediante reglas visuales.
- **Explicación de fórmulas:** cómo utilizar Copilot para comprender cálculos existentes.
- **Validación:** cómo comprobar que las fórmulas y los resultados sean correctos.

# Conclusión

En este laboratorio utilizamos Copilot para transformar necesidades del negocio en fórmulas de Excel.

En lugar de comenzar preguntándonos qué función necesitamos escribir, comenzamos describiendo qué queremos calcular.

Esto no elimina la importancia de conocer Excel.

Comprender las funciones, las referencias y las condiciones sigue siendo fundamental para evaluar los resultados.

**El verdadero valor de Copilot no está solamente en generar fórmulas más rápido, sino en ampliar nuestra capacidad para construir indicadores, explorar información y resolver problemas de negocio.**
