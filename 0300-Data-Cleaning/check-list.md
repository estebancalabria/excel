# Checklist | Limpieza de datos

- [ ] **Detectar y eliminar duplicados**
  - Ejemplo: dos registros con el mismo `OperationID`.

- [ ] **Identificar valores faltantes**
  - Ejemplo: una operación sin importe o sin estado.

- [ ] **Corregir tipos de datos**
  - Ejemplo: un importe almacenado como texto en lugar de número.

- [ ] **Normalizar formatos**
  - Ejemplo: fechas como `2025-04-01`, `01/04/2025` y `Apr 1, 2025`.

- [ ] **Eliminar espacios innecesarios**
  - Ejemplo: `" La Paz "` → `"La Paz"`.

- [ ] **Unificar mayúsculas y minúsculas**
  - Ejemplo: `"PAGO"`, `"pago"` y `"Pago"` → `"Pago"`.

- [ ] **Normalizar categorías**
  - Ejemplo: `"Santa Cruz"`, `"Sta. Cruz"` y `"SANTA CRUZ"` → `"Santa Cruz"`.

- [ ] **Detectar valores inválidos**
  - Ejemplo: `31/09/2025`, una fecha que no existe.

- [ ] **Identificar valores atípicos**
  - Ejemplo: una operación de BOB 500.000 cuando la mayoría son inferiores a BOB 10.000.

- [ ] **Verificar identificadores y relaciones**
  - Ejemplo: un `ClientID` que no existe en la tabla de clientes.
