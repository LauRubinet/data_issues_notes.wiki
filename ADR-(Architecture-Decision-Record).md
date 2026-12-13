Aunque podría hacerce un .md por cada cambio importante como se muestra aquí:
```
docs/adr/001-imputar-nulos-score-con-coalesce.md
```
---
# ADR-001: Imputación de valores nulos en `score` mediante `COALESCE`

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
