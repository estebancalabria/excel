# Laboratorio: Limpieza de datos con Copilot en Excel

## Objetivo

Utilizar Copilot en Excel para identificar, corregir y validar problemas comunes de calidad de datos en un conjunto de clientes.

## En este laboratorio verás

- Cómo descargar y abrir un archivo de Excel desde GitHub.
- Cómo preparar los datos para trabajar con Copilot en Excel.
- Cómo pedirle a Copilot que analice la calidad de los datos.
- Cómo identificar y tratar registros duplicados.
- Cómo eliminar espacios innecesarios.
- Cómo normalizar nombres, apellidos y direcciones de correo electrónico.
- Cómo detectar valores faltantes.
- Cómo unificar formatos de teléfonos.
- Cómo normalizar categorías y valores geográficos.
- Cómo convertir textos en fechas y números reales de Excel.
- Cómo identificar registros inválidos o sospechosos.
- Cómo realizar una comprobación final de calidad.

---

## Requisitos

Para completar este laboratorio necesitarás:

- Una cuenta de Microsoft 365 con acceso a Copilot en Excel.
- Excel para Microsoft 365 o Excel para la Web.
- Acceso a Internet.
- El archivo `messy-customers-1000.xlsx`.

> [!IMPORTANT]
> Copilot puede proponer o realizar cambios en el libro. Antes de aceptar una modificación, revisá siempre la explicación y la vista previa.
>
> Los resultados pueden variar ligeramente según la versión de Excel, la configuración de Microsoft 365 y las funcionalidades de Copilot disponibles en tu organización.

---

## Descripción del conjunto de datos

El archivo contiene aproximadamente 1.000 registros de clientes con las siguientes columnas:

- `customer_id`: identificador del cliente.
- `first_name`: nombre.
- `last_name`: apellido.
- `email`: dirección de correo electrónico.
- `phone`: número de teléfono.
- `city`: ciudad.
- `state`: estado.
- `signup_date`: fecha de registro.
- `segment`: segmento del cliente.
- `total_orders`: cantidad total de pedidos.
- `total_spent`: importe total gastado.
- `notes`: observaciones adicionales.

Los datos contienen problemas introducidos intencionalmente, como registros duplicados, espacios innecesarios, diferencias entre mayúsculas y minúsculas, valores faltantes, fechas con distintos formatos e importes almacenados como texto.

---

# Parte 1: Descargar y abrir el archivo

## Paso 1: Descargar el archivo desde GitHub

1. Abrí el siguiente enlace:

   [Descargar el conjunto de datos](https://github.com/estebancalabria/excel/blob/main/0300-Data-Cleaning/Data/messy-customers-1000.xlsx)

2. En la página de GitHub, seleccioná **Download raw file** o el botón de descarga.

3. Guardá el archivo en una ubicación que puedas encontrar fácilmente, por ejemplo, la carpeta **Descargas**.

4. Verificá que el archivo descargado se llame:

   `messy-customers-1000.xlsx`

## Paso 2: Abrir el archivo en Excel

1. Abrí Microsoft Excel.

2. Seleccioná **Archivo > Abrir > Examinar**.

3. Buscá el archivo `messy-customers-1000.xlsx`.

4. Seleccioná el archivo y presioná **Abrir**.

También podés cargar el archivo en OneDrive y abrirlo con Excel para la Web.

## Paso 3: Crear una copia de trabajo

Antes de modificar los datos, creá una copia del archivo original.

1. Seleccioná **Archivo > Guardar una copia** o **Guardar como**.

2. Guardá el libro con el siguiente nombre:

   `messy-customers-1000-limpieza.xlsx`

3. Continuá trabajando sobre esta copia.

> [!TIP]
> Mantener el archivo original sin cambios permite comparar los datos antes y después de la limpieza.

---

# Parte 2: Preparar los datos

## Paso 4: Revisar la hoja de cálculo

1. Abrí la hoja **Messy Customers**.

2. Verificá que la primera fila contenga los encabezados.

3. Comprobá que existan registros debajo de los encabezados.

4. Desplazate horizontalmente para observar todas las columnas.

5. Revisá algunos registros y buscá problemas visibles, como:

   - Nombres escritos en minúsculas.
   - Apellidos con espacios adicionales.
   - Emails escritos en mayúsculas.
   - Teléfonos con diferentes formatos.
   - Fechas escritas de distintas maneras.
   - Valores como `$264.53` o `N/A`.
   - Estados representados mediante un código o un nombre completo.

No modifiques todavía los datos.

## Paso 5: Convertir el rango en una tabla

Copilot funciona mejor cuando los datos están organizados en una tabla de Excel.

1. Seleccioná cualquier celda que contenga datos.

2. En la cinta de opciones, seleccioná **Inicio > Dar formato como tabla**.

3. Elegí un estilo de tabla.

4. Verificá que Excel haya seleccionado todo el rango de datos.

5. Activá la opción **La tabla tiene encabezados**.

6. Seleccioná **Aceptar**.

7. Con una celda de la tabla seleccionada, abrí la pestaña **Diseño de tabla**.

8. En **Nombre de la tabla**, escribí:

   `Customers`

9. Presioná **Enter**.

> [!NOTE]
> Si los datos ya aparecen como una tabla, solo verificá que la tabla se llame `Customers`.

---

# Parte 3: Conocer Copilot en Excel

## Paso 6: Abrir Copilot

1. Seleccioná una celda dentro de la tabla `Customers`.

2. Abrí Copilot desde el botón **Copilot** disponible en Excel.

3. Si Copilot ofrece diferentes modos, utilizá el modo que permita editar el libro.

4. Esperá hasta que aparezca el cuadro donde podés escribir una instrucción.

A las instrucciones que escribimos para Copilot las llamamos **prompts**.

Un buen prompt debe indicar:

- Qué datos debe analizar.
- Qué problema debe buscar.
- Qué cambio debe realizar.
- Si debe modificar los datos o solo mostrar un informe.

---

# Parte 4: Analizar la calidad de los datos

## Paso 7: Solicitar un diagnóstico inicial

Antes de modificar los datos, pedile a Copilot que identifique los principales problemas.

Copiá y enviá el siguiente prompt:

> Analiza la tabla Customers e identifica posibles problemas de calidad de datos. Revisa duplicados, espacios adicionales, uso inconsistente de mayúsculas y minúsculas, valores faltantes, formatos de teléfonos, categorías, estados, fechas e importes. No modifiques todavía la tabla. Presenta un resumen de los problemas encontrados y menciona las columnas afectadas.

Revisá la respuesta de Copilot.

Comprobá si menciona problemas en columnas como:

- `customer_id`
- `first_name`
- `last_name`
- `email`
- `phone`
- `state`
- `signup_date`
- `segment`
- `total_orders`
- `total_spent`

> [!IMPORTANT]
> Copilot ayuda a encontrar patrones, pero su respuesta debe verificarse observando los datos.

---

# Parte 5: Limpiar los datos paso a paso

## Paso 8: Crear una hoja para los registros que requieren revisión

Algunos problemas pueden resolverse automáticamente. Otros necesitan una decisión humana.

Pedile a Copilot:

> Crea una nueva hoja llamada Revision. Agrega encabezados para customer_id, problema_detectado, columna_afectada, valor_original y accion_recomendada. No elimines ni muevas todavía ningún registro de la tabla Customers.

Verificá que se haya creado la hoja **Revision**.

Esta hoja se utilizará más adelante para separar los casos que no puedan corregirse con seguridad.

---

## Paso 9: Identificar registros duplicados

Un `customer_id` debería identificar a un único cliente. Si aparece más de una vez, existe un posible duplicado.

Pedile a Copilot:

> Revisa la columna customer_id de la tabla Customers e identifica todos los identificadores que aparecen más de una vez. No elimines ningún registro. Resalta las filas duplicadas y presenta un resumen con la cantidad de customer_id duplicados encontrados.

Revisá algunos de los registros resaltados.

Prestá atención a que dos registros con el mismo `customer_id` pueden tener diferencias en:

- Mayúsculas y minúsculas.
- Espacios.
- Teléfonos.
- Fechas.
- Cantidad de pedidos.
- Importe total.
- Notas.

Ahora pedile a Copilot que compare los registros:

> Compara las filas que tienen el mismo customer_id. Para cada grupo duplicado, indica si los registros son idénticos o si tienen valores diferentes. No elimines todavía ninguna fila.

### Eliminar duplicados de manera controlada

No le pidas a Copilot que elimine todos los duplicados sin indicar una regla.

Utilizá el siguiente criterio:

1. Conservar el registro con mayor cantidad de campos completos.
2. Si uno de los registros tiene un valor vacío y el otro tiene un valor válido, conservar el valor válido.
3. No combinar automáticamente valores contradictorios.
4. Enviar los conflictos a la hoja **Revision**.

Pedile a Copilot:

> Trata los registros que tienen el mismo customer_id como posibles duplicados. Conserva un solo registro cuando las diferencias sean únicamente de formato, espacios o mayúsculas y minúsculas. Cuando un registro tenga un campo vacío y el otro tenga un valor válido, conserva el valor válido. Si hay valores contradictorios que no puedan resolverse con seguridad, no elijas uno automáticamente: registra el caso en la hoja Revision. Antes de aplicar los cambios, muestra un resumen de las acciones propuestas.

Revisá el resumen.

Si la propuesta es correcta, pedile:

> Aplica las acciones propuestas para los duplicados y conserva un solo registro por customer_id, excepto en los casos enviados a la hoja Revision.

---

## Paso 10: Eliminar espacios innecesarios

Algunos nombres y apellidos contienen espacios al principio o al final.

Pedile a Copilot:

> Limpia las columnas first_name y last_name de la tabla Customers. Elimina los espacios al principio y al final y reemplaza secuencias de varios espacios internos por un solo espacio. No cambies el texto de las demás columnas. Antes de aplicar el cambio, muestra algunos ejemplos del valor original y el valor corregido.

Revisá los ejemplos.

Después, pedile:

> Aplica la limpieza de espacios en first_name y last_name.

Para comprobar el resultado, utilizá el siguiente prompt:

> Verifica si todavía existen valores con espacios iniciales, espacios finales o espacios internos repetidos en first_name y last_name. Indica cuántos encontraste.

El resultado esperado es que no queden nombres ni apellidos con espacios innecesarios.

---

## Paso 11: Normalizar nombres y apellidos

Los nombres aparecen con diferentes usos de mayúsculas y minúsculas, por ejemplo:

- `john`
- `JOHN`
- `John`

Pedile a Copilot:

> Normaliza las columnas first_name y last_name para que cada nombre y apellido comience con mayúscula y el resto de sus letras quede en minúscula. Mostrá algunos ejemplos antes de aplicar el cambio.

Revisá los ejemplos y luego pedile:

> Aplica la normalización de mayúsculas y minúsculas en first_name y last_name.

### Validación

Pedile a Copilot:

> Revisa first_name y last_name e identifica valores que continúen completamente en mayúsculas o completamente en minúsculas. No marques nombres de una sola letra.

---

## Paso 12: Normalizar direcciones de correo electrónico

Las direcciones de email no distinguen habitualmente entre mayúsculas y minúsculas, por lo que se pueden normalizar en minúsculas.

Pedile a Copilot:

> Convierte todos los valores no vacíos de la columna email a minúsculas y elimina espacios al principio y al final. No inventes direcciones para las celdas vacías. Muestra algunos ejemplos antes de aplicar el cambio.

Después de revisar los ejemplos, pedile:

> Aplica la normalización de la columna email.

Ahora verificá su estructura:

> Revisa los valores no vacíos de la columna email. Identifica aquellos que no tengan una estructura básica nombre@dominio. No intentes comprobar si las cuentas existen y no inventes direcciones. Registra en la hoja Revision cualquier email con formato sospechoso.

> [!NOTE]
> Copilot puede revisar el formato de una dirección, pero no puede asegurar que la cuenta exista o pertenezca realmente al cliente.

---

## Paso 13: Identificar valores faltantes

En este conjunto de datos puede haber valores vacíos en columnas como:

- `email`
- `total_orders`
- `total_spent`

Pedile a Copilot:

> Cuenta los valores vacíos de cada columna de la tabla Customers. Presenta un resumen ordenado desde la columna con mayor cantidad de valores vacíos hasta la columna con menor cantidad. No modifiques los datos.

Revisá el resumen.

A continuación, pedile:

> Resalta las celdas vacías de las columnas email, phone, signup_date, segment, total_orders y total_spent. No completes valores automáticamente.

### Tratar los faltantes

Usaremos las siguientes reglas:

- Los emails vacíos permanecen vacíos.
- Los teléfonos vacíos permanecen vacíos.
- No se inventan datos personales.
- Los valores faltantes en `total_orders` se envían a revisión.
- Los valores `N/A` de `total_spent` se consideran faltantes.
- No se reemplaza automáticamente un valor faltante por cero.

Pedile a Copilot:

> Aplica estas reglas a los valores faltantes: no inventes emails ni teléfonos; conserva vacíos los datos personales que falten; considera N/A en total_spent como un valor faltante; no reemplaces automáticamente valores faltantes por cero; registra en la hoja Revision los registros con total_orders o total_spent faltantes. Antes de aplicar cambios, muestra un resumen.

Revisá el resumen antes de aceptar los cambios.

---

## Paso 14: Normalizar números telefónicos

La columna `phone` contiene formatos como:

- `(212) 555-0190`
- `212-555-0190`
- `2125550190`

En este laboratorio utilizaremos el formato:

`(999) 999-9999`

Pedile a Copilot:

> Revisa la columna phone. Elimina espacios, paréntesis y guiones solamente para comprobar la cantidad de dígitos de cada teléfono. Clasifica como válido un teléfono que tenga exactamente 10 dígitos. No modifiques todavía los datos y presenta un resumen.

Luego pedile:

> Convierte los teléfonos válidos de 10 dígitos al formato (999) 999-9999. No inventes ni completes dígitos. Registra en la hoja Revision los teléfonos que no tengan exactamente 10 dígitos. Muestra ejemplos antes de aplicar los cambios.

Revisá los ejemplos y, si son correctos, pedile:

> Aplica la normalización de los teléfonos válidos.

> [!NOTE]
> Este ejercicio valida la estructura del teléfono. No confirma que el número exista, esté activo o pertenezca al cliente.

---

## Paso 15: Normalizar las categorías de clientes

La columna `segment` contiene diferencias como:

- `Consumer`
- `consumer`
- `Small Business`
- `small business`
- `Enterprise`
- `enterprise`

Los únicos valores permitidos serán:

- `Consumer`
- `Small Business`
- `Enterprise`

Pedile a Copilot:

> Analiza la columna segment y muestra todos los valores diferentes junto con la cantidad de veces que aparece cada uno. No modifiques los datos.

Después, pedile:

> Normaliza la columna segment para que solo contenga Consumer, Small Business o Enterprise. Corregí diferencias de mayúsculas, minúsculas y espacios. No reemplaces automáticamente categorías que no puedan asignarse con seguridad. Envía las categorías desconocidas a la hoja Revision.

Para comprobar el resultado, pedile:

> Verifica que la columna segment solo contenga Consumer, Small Business o Enterprise. Informa cualquier valor diferente.

---

## Paso 16: Normalizar los estados

La columna `state` mezcla códigos de dos letras y nombres completos. Por ejemplo:

- `CA` y `California`
- `FL` y `Florida`
- `NY` y `New York`
- `PA` y `Pennsylvania`
- `TX` y `Texas`

En este laboratorio todos los estados deben quedar representados mediante su código de dos letras.

Pedile a Copilot:

> Analiza la columna state y muestra los valores distintos. Identifica cuáles son códigos de dos letras y cuáles son nombres completos de estados de Estados Unidos. No modifiques todavía los datos.

A continuación, pedile:

> Convierte los nombres completos de estados de Estados Unidos a sus códigos postales de dos letras. Conserva los códigos válidos existentes y conviértelos a mayúsculas. No modifiques valores que no puedas reconocer con seguridad: regístralos en la hoja Revision. Muestra ejemplos antes de aplicar el cambio.

Revisá ejemplos como:

- `California` → `CA`
- `Florida` → `FL`
- `New York` → `NY`
- `Pennsylvania` → `PA`
- `Texas` → `TX`

Si son correctos, pedile:

> Aplica la normalización de la columna state.

### Comprobación

> Verifica que todos los valores no vacíos de state tengan exactamente dos letras mayúsculas. Registra en la hoja Revision cualquier excepción.

---

## Paso 17: Normalizar las fechas

La columna `signup_date` contiene diferentes representaciones, como:

- `2019-08-30`
- `05/21/2019`
- `3 Jul 2021`
- `26 Apr 2024`

El objetivo es convertirlas en fechas reales de Excel y mostrarlas con un único formato.

Utilizaremos:

`aaaa-mm-dd`

Pedile a Copilot:

> Analiza la columna signup_date e identifica los formatos de fecha utilizados. Determina qué valores son fechas reconocibles y cuáles requieren revisión. No modifiques todavía los datos.

Después, pedile:

> Convierte todos los valores reconocibles de signup_date en fechas reales de Excel. Aplica el formato aaaa-mm-dd. No conviertas fechas ambiguas o no reconocibles sin advertirlo. Registra esos casos en la hoja Revision y muestra ejemplos antes de aplicar los cambios.

Revisá especialmente las fechas numéricas, como `05/06/2023`, porque podrían interpretarse como:

- 6 de mayo de 2023.
- 5 de junio de 2023.

En este conjunto de datos utilizaremos la convención estadounidense:

`mm/dd/yyyy`

Indicáselo a Copilot:

> Para interpretar las fechas numéricas separadas por barras, utiliza la convención estadounidense mm/dd/yyyy. Aplica la conversión y conserva la visualización final con el formato aaaa-mm-dd.

### Verificación

> Comprueba que signup_date contiene fechas reales de Excel y que todas se muestran con el formato aaaa-mm-dd. Informa cualquier valor que continúe almacenado como texto.

---

## Paso 18: Convertir la cantidad de pedidos en números

La columna `total_orders` debe contener números enteros iguales o mayores que cero.

Pedile a Copilot:

> Revisa la columna total_orders. Identifica valores vacíos, valores almacenados como texto, números decimales y números negativos. No modifiques los datos. Presenta un resumen.

Luego pedile:

> Convierte a números enteros los valores válidos de total_orders que estén almacenados como texto. Conserva los valores vacíos y registra en la hoja Revision los valores negativos, decimales o no convertibles. No reemplaces valores faltantes por cero.

---

## Paso 19: Convertir importes en números

La columna `total_spent` contiene:

- Números.
- Importes con el símbolo `$`.
- Valores `N/A`.
- Valores almacenados como texto.

Pedile a Copilot:

> Analiza total_spent e identifica valores numéricos, importes con símbolo de moneda, valores N/A, valores vacíos y valores que no puedan convertirse a número. No modifiques todavía la columna.

Después, pedile:

> Limpia total_spent eliminando el símbolo $ y los espacios de los importes válidos. Convierte esos valores en números reales de Excel. Trata N/A como valor faltante, no como cero. Registra los valores no convertibles en la hoja Revision. Aplica formato de moneda con dos decimales a los valores numéricos.

### Comprobación

> Comprueba que los valores no vacíos de total_spent sean números reales de Excel y que no queden símbolos $ almacenados como parte del texto. Informa las excepciones.

---

# Parte 6: Detectar valores sospechosos

## Paso 20: Definir las reglas de validación

Antes de pedirle a Copilot que busque errores, debemos definir qué consideramos válido.

Utilizaremos las siguientes reglas:

### `customer_id`

- Es obligatorio.
- Debe ser único.
- Debe comenzar con `CU`.
- Después de `CU` debe contener cinco dígitos.

### `first_name` y `last_name`

- No deben estar vacíos.
- No deben tener espacios al principio ni al final.
- Deben estar escritos con mayúscula inicial.

### `email`

- Puede estar vacío.
- Si contiene un valor, debe tener una estructura básica de email.
- Debe estar escrito en minúsculas.

### `phone`

- Puede estar vacío.
- Si contiene un valor, debe tener diez dígitos.
- Debe mostrarse como `(999) 999-9999`.

### `state`

- Debe ser un código de dos letras mayúsculas.

### `signup_date`

- Debe ser una fecha válida de Excel.
- No debe ser posterior a la fecha actual.

### `segment`

- Solo puede contener `Consumer`, `Small Business` o `Enterprise`.

### `total_orders`

- Debe ser un número entero.
- Debe ser igual o mayor que cero.

### `total_spent`

- Debe ser un número.
- Debe ser igual o mayor que cero.
- Puede estar vacío si la información no está disponible.

---

## Paso 21: Buscar registros inválidos

Pedile a Copilot:

> Valida la tabla Customers usando estas reglas: customer_id debe ser único y tener el formato CU seguido de cinco dígitos; first_name y last_name no deben estar vacíos; email puede estar vacío, pero si tiene contenido debe tener una estructura básica válida y estar en minúsculas; phone puede estar vacío, pero si tiene contenido debe tener 10 dígitos; state debe contener dos letras mayúsculas; segment solo puede ser Consumer, Small Business o Enterprise; signup_date debe ser una fecha válida y no puede ser futura; total_orders debe ser un entero igual o mayor que cero; total_spent debe ser un número igual o mayor que cero o estar vacío. No corrijas automáticamente las excepciones. Regístralas en la hoja Revision indicando el problema y la columna afectada.

Revisá los registros enviados a la hoja **Revision**.

---

## Paso 22: Buscar combinaciones sospechosas

Un valor sospechoso no siempre es incorrecto. Solamente requiere revisión.

Pedile a Copilot:

> Identifica registros con combinaciones sospechosas: total_orders igual a 0 y total_spent mayor que 0; total_orders mayor que 0 y total_spent igual a 0; total_orders vacío con total_spent informado; total_spent muy alto en comparación con otros clientes del mismo segmento; o notas que contengan duplicate?. No los elimines ni los corrijas automáticamente. Regístralos en la hoja Revision e indica por qué requieren revisión.

> [!IMPORTANT]
> Un registro sospechoso no es necesariamente un error. Por ejemplo, un importe alto puede ser correcto. La decisión final necesita contexto de negocio.

---

# Parte 7: Comprobación final

## Paso 23: Solicitar una auditoría de calidad

Pedile a Copilot:

> Realiza una auditoría final de la tabla Customers. Comprueba duplicados en customer_id, valores faltantes, espacios innecesarios, capitalización, formato de emails, formato de teléfonos, categorías de segment, códigos de state, fechas, total_orders y total_spent. No realices nuevas correcciones. Presenta los resultados en un resumen con las columnas controladas, las reglas aplicadas y la cantidad de excepciones encontradas.

Revisá el informe.

El objetivo no es necesariamente que todas las excepciones sean cero. Algunos valores pueden permanecer pendientes de una decisión.

---

## Paso 24: Crear una hoja de resumen

Pedile a Copilot:

> Crea una hoja llamada Resumen de limpieza. Incluye una sección para cada problema trabajado: duplicados, espacios, capitalización, valores faltantes, teléfonos, categorías, estados, fechas, total_orders, total_spent y registros sospechosos. Para cada problema indica la acción realizada y la cantidad de casos que permanecen en la hoja Revision.

Revisá que la hoja contenga un resumen comprensible.

---

## Paso 25: Comparar el resultado con el archivo original

1. Abrí el archivo original `messy-customers-1000.xlsx`.

2. Comparalo con `messy-customers-1000-limpieza.xlsx`.

3. Revisá ejemplos de:

   - Duplicados eliminados o consolidados.
   - Nombres normalizados.
   - Espacios eliminados.
   - Emails convertidos a minúsculas.
   - Teléfonos con un formato uniforme.
   - Estados convertidos a códigos.
   - Fechas convertidas a fechas reales.
   - Importes convertidos en números.
   - Registros enviados a revisión.

4. Confirmá que no se hayan inventado datos para completar los valores faltantes.

---

## Paso 26: Guardar el resultado

1. Seleccioná **Archivo > Guardar**.

2. Verificá que el archivo conserve el nombre:

   `messy-customers-1000-limpieza.xlsx`

3. Confirmá que el libro contenga las siguientes hojas:

   - **Messy Customers**
   - **Revision**
   - **Resumen de limpieza**

---

# Ejercicio adicional: usar la aptitud de limpieza de datos

Según la versión de Copilot en Excel disponible en tu organización, es posible que tengas acceso a la aptitud integrada `@clean-data`.

1. Abrí Copilot en Excel.

2. Escribí `@` en el cuadro del prompt.

3. Buscá la aptitud `clean-data`.

4. Si aparece disponible, probá el siguiente prompt:

> @clean-data Analiza la tabla Customers y encuentra problemas de calidad relacionados con duplicados, espacios, valores faltantes, formatos inconsistentes, fechas, categorías e importes. No modifiques los datos sin mostrar primero un resumen de los cambios propuestos.

5. Compará los problemas encontrados con los que identificaste durante el laboratorio.

> [!NOTE]
> La disponibilidad de las aptitudes de Copilot puede variar según la versión de Excel, la licencia y la configuración de Microsoft 365 de la organización.

---

# Preguntas de revisión

Al finalizar el laboratorio, respondé las siguientes preguntas:

1. ¿Por qué no conviene eliminar todos los duplicados automáticamente?
2. ¿Cuál es la diferencia entre un valor faltante y el número cero?
3. ¿Por qué no debemos inventar emails o teléfonos?
4. ¿Qué problema puede producir una fecha como `05/06/2023`?
5. ¿Por qué es importante convertir los importes almacenados como texto en números?
6. ¿Qué diferencia existe entre un valor inválido y un valor sospechoso?
7. ¿Por qué debemos revisar los cambios propuestos por Copilot?
8. ¿Qué casos quedaron pendientes en la hoja **Revision**?

---

# Conclusiones

En este laboratorio utilizaste Copilot en Excel para limpiar y validar un conjunto de datos de clientes.

Aprendiste a:

- Analizar la calidad de un conjunto de datos antes de modificarlo.
- Detectar y tratar registros duplicados.
- Eliminar espacios innecesarios.
- Normalizar nombres, emails, teléfonos, categorías y estados.
- Convertir fechas e importes almacenados como texto.
- Identificar valores faltantes sin inventar información.
- Aplicar reglas para detectar registros inválidos o sospechosos.
- Separar las correcciones automáticas de los casos que requieren revisión humana.
- Comprobar la calidad de los datos después de la limpieza.

Copilot puede acelerar muchas tareas de limpieza, pero no reemplaza las reglas de negocio ni la revisión humana. Para obtener resultados confiables, las instrucciones deben ser específicas y los cambios deben verificarse antes de considerarlos definitivos.
