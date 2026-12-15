# powerbi_electronic_sales_bitacora (Wor in Progress)

* **Archivo fuente:** `powerbi/electronic_sales_24_26.pbix`
* **Referencia metodológica:** ETL / Data Preparation, query folding / filtrado temprano (para mejorar el rendimiento antes de modelar).
* **Propósito:** Documentar las decisiones de ingestión, modelado relacional, transformación (Power Query vs. DAX), diseño de reporte y resolución de problemas técnicos.

---
<img width="1165" height="543" alt="Cleaning process" src="https://github.com/user-attachments/assets/15a202da-e270-4d96-bb54-29763dee1be0" />


## 1. Ingestión y Modelado de Datos (Model View)

* **Origen de datos:** Conexión mediante conector CSV (`Get Data > Text/CSV`) con detección automática de tipos basada en las primeras 200 filas [00:06:49].
* **Tablas principales:** `customers` (dimensión de clientes) y `orders` (tabla de hechos de órdenes/ventas) [00:07:57].
* **Cardinalidad y relación:** Relación **uno a muchos (`1:*`)** desde `customers[customer_id]` hacia `orders[customer_id]`, permitiendo que un cliente tenga múltiples órdenes registradas [00:08:46].
* **Formato en Vista de Tabla (Table View):**
  * Estandarización de formato corto para la fecha de orden (`order_date`) desde *Column Tools* para mejorar la legibilidad [00:13:13].
  * Activación de separador de miles en la columna numérica `sales` [00:14:18].

---

## 2. Decisiones de Transformación: Power Query vs. DAX

Para mantener una arquitectura limpia, se separaron las transformaciones estructurales previas a la carga de los cálculos analíticos dentro del modelo [00:18:36]:

### A. Limpieza previa en Power Query (Lenguaje M)
* **Unificación de nombre completo:** Selección múltiple de `first_name` y `last_name` > *Merge Columns* con separador de espacio para generar `customer_name` [00:19:13].
* **Trazabilidad en *Applied Steps*:** Validación de los pasos automáticos (*Source*, *Promoted Headers*, *Changed Type*) y aplicación mediante *Close & Apply* para propagar los cambios a la vista de modelo y reporte [00:20:03].

### B. Fórmulas y Columnas en DAX
* **Tratamiento de valores nulos en `score`:** Creación de columna calculada `clean_score` en la tabla `customers` para reemplazar valores vacíos (`BLANK` / `null`) por `0` y evitar distorsiones en agregaciones:
  ```dax
  clean_score = COALESCE(customers[score], 0)
```
<img width="900" alt="image" src="https://github.com/user-attachments/assets/92ccd3af-9fa1-4126-9a00-737852fe7fc1" />

### Bibliografía para saber más:
* Kimball Group – The Data Warehouse Toolkit / ETL Subsystems (diagramas del mapeo de información nivel ingeniería)
`https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/etl-architecture/`
* dbt Labs – Analytics Engineering & Modular Data Transformations `https://docs.getdbt.com/best-practices/how-we-structure/1-guide-overview`
* Microsoft Learn – Best practices when working with Power Query `https://learn.microsoft.com/en-us/power-query/best-practices`
* Microsoft Learn – Query folding guidance in Power BI Desktop `https://learn.microsoft.com/en-us/power-bi/guidance/power-query-folding`
