# LAB-0300 - Limpieza de operaciones bancarias con Copilot en Excel

## Objetivo

Utilizar Copilot en Excel para **detectar, corregir y validar** problemas de calidad de datos en el archivo de operaciones que después integraremos con Clientes y Productos mediante Power Query.

**Duración de referencia:** 25-30 minutos. Este laboratorio es una práctica guiada: no se espera resolver manualmente cada excepción durante la clase.

## Escenario de negocio

Antes de integrar tres fuentes bancarias, el equipo recibe un archivo de operaciones con datos inconsistentes. Si los usamos sin revisarlos, podríamos duplicar importes, separar artificialmente sucursales o calcular indicadores incorrectos.

**Desafío:** preparar una versión confiable de Operaciones, **sin modificar las claves necesarias para la integración**.

## Archivos

- **Entrada:** `01_Operaciones_Sucias.xlsx` (archivo ficticio preparado para este laboratorio).
- **Salida:** `01_Operaciones_Limpias.xlsx` (copia de trabajo para integrar con Clientes y Productos).
- **Referencia:** `01_Operaciones.xlsx.xlsx` (archivo original del escenario; conservar sin cambios).

El libro de práctica contiene la hoja **Operaciones**, la tabla **tblOperaciones** y 800 filas de datos con nueve columnas:

`OperationID`, `OperationDate`, `ClientID`, `ProductID`, `Branch`, `OperationType`, `AmountBOB`, `Status`, `Channel`.

### Problemas de calidad preparados

- Un `OperationID` duplicado: `OP-0250`.
- **50** estados vacíos, más una categoría de estado no reconocida.
- Sucursales con espacios y diferencias de mayúsculas/minúsculas.
- Variantes de escritura en `OperationType` y `Channel`.
- Algunos importes como texto (`BOB 1.448,21`, `N/A`), y un importe negativo sospechoso.
- Fechas escritas como texto, incluida una fecha imposible (`31/09/2025`).

> **Importante:** un dato sospechoso no es necesariamente incorrecto. No inventar valores ni eliminar operaciones por intuición.

---

## Parte 1. Preparar el libro (3 min)

1. Descargá `01_Operaciones_Sucias.xlsx` y subilo a OneDrive empresarial.
2. Abrilo en Excel para la Web y guardá una **copia** como `01_Operaciones_Limpias.xlsx`.
3. Verificá que la hoja sea **Operaciones** y que la tabla se llame **tblOperaciones**.
4. Observá las columnas y algunos registros. **No corrijas todavía nada.**

## Parte 2. Diagnóstico con Copilot (5 min)

Abrí Copilot y enviá:

```text
Analizá la calidad de la tabla. Revisá:
OperationID duplicados, fechas inválidas o almacenadas como texto,
ClientID y ProductID faltantes, sucursales inconsistentes,
variantes de OperationType, importes no numéricos o negativos,
estados vacíos o desconocidos y diferencias de escritura en Channel.

No modifiques todavía ningún dato. Presentá los problemas
por columna, con ejemplos y cantidades verificables.
Separá lo que se puede normalizar de lo que requiere revisión humana.
```

**Comprobación:** contrastá los ejemplos de Copilot con las celdas originales. No des por válida una cantidad sin verificarla.

* Posible Respuesta

```
Revisé las 800 filas de `tblOperaciones` (A2:A801) y no modifiqué ningún dato. Hay 5 grupos de problemas que se pueden normalizar y 8 registros que necesitan revisión humana.

### Problemas por columna

| Columna | Problema | Cantidad | Ejemplos |
|---|---|---|---|
| **OperationID** | ID duplicado (registro idéntico en todas las columnas) | 1 ID, 2 filas | `OP-0250` en las filas 251 y 801 |
| **OperationDate** | Fecha almacenada como texto | 2 | Fila 226: `2025/04/01`. Fila 586: `31/09/2025` |
| | Fecha fuera de 2025 | 0 | Las 798 fechas numéricas están dentro del año |
| **ClientID** | Faltantes o con formato inválido | 0 | Los 100 valores distintos cumplen el patrón `C####` |
| **ProductID** | Faltantes o con formato inválido | 0 | 8 valores distintos, de `P001` a `P008` |
| **Branch** | Variantes de mayúsculas y minúsculas, y espacios | 196 de 800 | ` Sucre`, `sucre`, `SUCRE`, `LA PAZ`, `la paz`, `Cochabamba ` y `La Paz` (doble espacio) |
| **OperationType** | Variantes de escritura | 2 | `transferencia` (1) y `PAGO` (1) |
| **AmountBOB** | Importes guardados como texto | 3 | Fila 11: `BOB 1.448,21`. Fila 36: `N/A`. Fila 286: `-150.00` |
| | Negativos numéricos | 0 | El único negativo es el texto de la fila 286 |
| | Rango de los 797 importes numéricos | 66,64 a 41.950,28 | El máximo es atípico frente al resto, pero no es un error comprobable |
| **Status** | Vacío | 50 | Filas 5 y 801 |
| | Desconocido | 1 | `Desconocido` |
| | Diferencia de mayúsculas | 1 | `completada` |
| **Channel** | Diferencia de mayúsculas | 1 | `digital` |

Las sucursales canónicas son Santa Cruz, La Paz, Cochabamba, Sucre y Tarija. Suman 604 filas, y las otras 196 son variantes.

### Qué se puede normalizar

- **Branch:** `ESPACIOS` más `NOMPROPIO`, con colapso de espacios dobles. Cubre las 196 filas y no hay ambigüedad.
- **OperationType:** `transferencia` pasa a `Transferencia` y `PAGO` a `Pago`.
- **Channel:** `digital` pasa a `Digital`.
- **Status:** `completada` pasa a `Completada`.
- **OperationDate (fila 226):** `2025/04/01` tiene formato año/mes/día y se convierte a una fecha real. Conviene confirmarla contra las fechas de las operaciones vecinas.
- **AmountBOB (fila 11):** `BOB 1.448,21` se convierte a 1448,21. Es un formato regional sin ambigüedad.

### Qué requiere revisión humana

- **OperationID `OP-0250` duplicado:** las dos filas son idénticas, por lo que probablemente se pueda eliminar la fila 801. Un humano debe confirmarlo, porque también rompe la secuencia: la fila 801 queda fuera de orden después de `OP-0799`.
- **Fecha `31/09/2025` (fila 586):** septiembre no tiene día 31, así que la fecha no existe. Hay que determinar la fecha real con la fuente original.
- **Importe `N/A` (fila 36):** no hay valor que recuperar.
- **Importe `-150.00` (fila 286):** el signo negativo es sospechoso en una columna sin otros negativos. Hay que confirmar si es un error de signo o una reversión.
- **Status vacío (50 filas):** no se puede inferir el estado. Hay que decidir entre una etiqueta como "Sin estado" o consultar el origen. Se puede orientar con la columna OperationType, pero no es una regla segura.
- **Status `Desconocido` (1 fila):** equivale a un valor no informado. Hay que decidir si se trata igual que los vacíos.

Cuando quieras, aplico las normalizaciones directamente. Las filas que requieren revisión las dejaría marcadas, no corregidas.
```

---

## Parte 3. Reglas de limpieza (3 min)

Antes de ejecutar, acordamos:

| Campo | Regla |
|---|---|
| `OperationID` | Debe identificar una operación única. Eliminar **solo duplicados exactos** tras comparar todas las columnas. |
| `ClientID`, `ProductID` | Conservar identificadores; no inventar ni reemplazar claves. |
| `Branch` | Quitar espacios sobrantes y unificar escritura de ciudades reconocibles. |
| `OperationType`, `Channel` | Normalizar mayúsculas, minúsculas y espacios sin cambiar el significado. |
| `Status` | Conservar vacíos como **Sin informar** para análisis, sin inferir estados. Categorías desconocidas: revisión. |
| `AmountBOB` | Convertir importes inequívocos a número. `N/A` es faltante, **no cero**. Negativos: revisión. |
| `OperationDate` | Convertir fechas inequívocas a fecha real. Fechas imposibles o ambiguas: revisión. |

## Parte 4. Limpiar con Copilot (10-12 min)

### Paso 1. Duplicados

```text
Identificá los OperationID repetidos.
Compará todas las columnas de cada par. Si son filas
exactamente iguales, proponé eliminar solo la copia extra.
Si existen diferencias, no elimines nada y explicá el conflicto.
Mostrá primero qué registros modificarías.
```

Revisá la propuesta y, si es correcta, pedile que la aplique.

### Paso 2. Categorías y textos

```text
Normalizá Branch, OperationType y Channel:
eliminá espacios iniciales y finales, espacios internos repetidos
y diferencias de mayúsculas/minúsculas. Unificá únicamente
variantes que representen claramente la misma categoría.
Mostrá ejemplos antes de aplicar cambios. No modifiques
OperationID, ClientID ni ProductID.
```

Revisá y aplicá únicamente los cambios justificados.

### Paso 3. Estados faltantes

```text
Revisá Status. Para los valores vacíos,
utilizá la etiqueta "Sin informar" sin inferir el estado real.
Normalizá diferencias de mayúsculas/minúsculas de estados
reconocidos. No conviertas estados desconocidos en estados válidos:
identificalos para revisión. Mostrá primero el resumen.
```

> [!NOTE]
> Responder : Aplicar los 50 cambios y ademas ponerme en otra hoja los registros que tengo que revisar manualmente

### Paso 4. Importes y fechas

```text
Revisá AmountBOB y OperationDate en.
Convertí importes inequívocos a números y fechas inequívocas
a fechas reales de Excel. Para importes con formato boliviano,
interpretá el punto como separador de miles y la coma como decimal.
Tratá N/A como faltante, nunca como cero. No inventes importes.
No corrijas automáticamente fechas imposibles ni importes negativos:
identificá esos registros para revisión.
Mostrá ejemplos y excepciones antes de aplicar cambios.
```

**Si Copilot no puede aplicar alguna transformación**, registrá cuál y conservá el dato sin inventar una corrección. No es necesario resolver todas las excepciones durante la clase.

## Parte 5. Validación final (5 min)

Enviá:

```text
Auditá después de la limpieza, sin hacer
nuevos cambios. Informá:
- total de filas y OperationID únicos;
- identificadores duplicados pendientes;
- ClientID o ProductID vacíos;
- categorías distintas de Branch, OperationType, Status y Channel;
- importes no numéricos, faltantes o negativos;
- fechas no válidas o almacenadas como texto.

Indicá qué se corrigió, qué quedó pendiente y qué evidencia
permite confiar en el resultado. No supongas que todo está limpio.
```

### Comprobaciones del instructor

- **Antes:** 800 filas, 799 `OperationID` únicos, 50 `Status` vacíos.
- **Después de eliminar únicamente la copia exacta de `OP-0250`:** 799 filas y 799 identificadores únicos.
- **Las claves `ClientID` y `ProductID` deben mantenerse** para poder combinar con las otras dos tablas.
- No se debe convertir un importe faltante en cero ni una fecha inválida en una fecha inventada.
- Si queda una excepción sin resolver, debe estar **identificada**, no ocultada.

## Parte 6. Guardar y continuar (2 min)

1. Guardá `01_Operaciones_Limpias.xlsx`.
2. Verificá que **tblOperaciones** conserve las nueve columnas originales y las claves.
3. Usá esta versión como fuente de Operaciones en el **LAB-0500 de integración con Copilot y Power Query**, junto con `02_Clientes.xlsx` y `03_Productos.xlsx`.

> **Idea central:** la IA ayuda a preparar los datos, pero las reglas de negocio y la validación determinan qué cambios son aceptables.

### Preguntas de revisión

- ¿Por qué un `OperationID` repetido no debe eliminarse sin comparar las filas?
- ¿Qué diferencia hay entre `N/A` y cero?
- ¿Por qué no debemos inventar un estado o una fecha?
- ¿Qué problemas de calidad podrían distorsionar el dashboard?

**Nota didáctica:** durante la integración también deben comprobarse las otras fuentes. En esta capacitación de cuatro horas, esa comprobación se explica brevemente y no se repite el laboratorio completo de limpieza.
