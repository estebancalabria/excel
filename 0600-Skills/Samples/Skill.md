---
name: data-quality-check
description: analiza la calidad de los datos en una hoja de excel. utiliza esta skill cuando el usuario necesite identificar problemas de calidad antes de limpiar, transformar o analizar datos.
---

# Data Quality Check

## Objetivo

Evaluar la calidad de los datos de la hoja activa de Excel e identificar problemas que puedan afectar su análisis.

## Procedimiento

1. Examinar la estructura de los datos e identificar las columnas.

2. Detectar los siguientes problemas:
   - Valores faltantes o celdas vacías.
   - Registros duplicados.
   - Tipos de datos incorrectos.
   - Formatos inconsistentes.
   - Valores atípicos o sospechosos.

3. Para cada problema identificado:
   - Indicar la columna afectada.
   - Describir el problema.
   - Mostrar ejemplos concretos.
   - Recomendar una posible corrección.

## Reglas

- No modificar los datos originales.
- No eliminar registros automáticamente.
- No inventar problemas que no hayan sido detectados.
- No considerar automáticamente un valor atípico como un error.
- Informar cuando no sea posible verificar alguna condición.

## Resultado esperado

Presentar un informe con:

1. Resumen general de la calidad de los datos.
2. Problemas identificados.
3. Columnas afectadas.
4. Recomendaciones de limpieza.
5. Prioridades sugeridas para corregir los problemas.
