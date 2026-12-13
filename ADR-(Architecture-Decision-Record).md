Aunque podría hacerce un .md por cada cambio importante como se muestra aquí:
```
docs/adr/001-imputar-nulos-score-con-coalesce.md
```
---
# ADR-001-Esp: Imputación de valores nulos en `score` mediante `COALESCE`

* **Estado:** Aceptada
* **Contexto:** En la tabla `customers`, la columna `score` presenta registros vacíos (`null` / `BLANK`) en el origen de datos[cite: 3, 4]. Al realizar agregaciones en el reporte (como sumas, promedios o visualizaciones), los valores ausentes pueden generar resultados ambiguos o comportamientos inconsistentes si no se definen explícitamente[cite: 3, 4].
* **Decisión:** Crear la columna calculada `clean_score` en la tabla `customers` utilizando `COALESCE(customers[score], 0)` para reemplazar valores nulos por `0` en la capa de modelo/análisis, manteniendo intactos los datos crudos del archivo original[cite: 3, 4].
* **Alternativas consideradas:**
  * *Dejar los nulos sin tratar:* Descartada porque dificulta interpretar la ausencia de puntuación en agregaciones y segmentaciones[cite: 3, 4].
  * *Imputar con promedio o mediana:* Descartada en esta etapa inicial para evitar introducir valores sintéticos que alteren la distribución real antes de auditar los datos[cite: 3, 4].
* **Consecuencias:**
  * *Positivas:* Elimina vacíos en `clean_score` para cálculos consistentes y deja trazabilidad explícita de la regla aplicada[cite: 3, 4].
  * *A vigilar:* Al interpretar `clean_score = 0`, hay que distinguir en el análisis entre un puntaje real de cero y un dato originalmente ausente (por lo que conviene documentarlo en el diccionario de datos)[cite: 3, 4].
---
# ADR-001-Eng: Imputing Null Values in `score` Using `COALESCE`

* **Status:** Accepted
* **Context:** In the `customers` table, the `score` column contains empty records (`null` / `BLANK`) in the source data. When running aggregations in the report (such as sums, averages, or visuals), missing values can produce ambiguous results or inconsistent behavior if not handled explicitly.
* **Decision:** Create a calculated column named `clean_score` on the `customers` table using `COALESCE(customers[score], 0)` to replace null values with `0` in the semantic/data model layer, while keeping raw source data intact.
* **Alternatives Considered:**
  * *Leave nulls unhandled:* Rejected because it makes interpreting missing scores harder across aggregations and filters.
  * *Impute with mean or median:* Rejected at this initial stage to avoid introducing synthetic values that could distort distribution before auditing the data.
* **Consequences:**
  * *Positive:* Eliminates blanks in `clean_score` for consistent calculations and preserves clear traceability of the rule applied.
  * *Watch-outs:* When analyzing `clean_score = 0`, analysts must distinguish between an actual zero score and an originally missing value (this should be documented in the data dictionary).