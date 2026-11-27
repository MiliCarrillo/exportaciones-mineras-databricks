# Exportaciones mineras de Argentina (1994–2026) — Databricks + Apache Spark + Delta Lake

Trabajo Práctico Final — **Análisis de Datos en la Nube**

Pipeline ETL en Databricks que analiza las exportaciones mensuales de minerales de Argentina desde 1994 hasta octubre de 2026.

## Preguntas que responde
- ¿Cómo evolucionaron las exportaciones mineras en los últimos 30 años?
- ¿Qué minerales explican el crecimiento reciente?
- ¿Qué tan grande es el boom del litio y cuánto pesa en el total?
- ¿Qué tan concentradas están las exportaciones en pocos minerales?
- ¿Cómo viene el año en curso contra el mismo período del año anterior?

## Datos
| Fuente | Uso |
|---|---|
| Secretaría de Minería — *Comercio de Minerales de Argentina (SIACAM)*, recurso *Exportaciones de minerales de Argentina* (datos.gob.ar) | Dataset principal: año, mes, mineral, sector y valor FOB en USD |
| Clasificación propia de minerales (metales preciosos, transición energética, etc.) | Tabla de dimensión para el join |

## Arquitectura (medallón)
```
CSV (Volume) → BRONZE (crudo) → SILVER (limpio + enriquecido) → GOLD (agregados)
                                      ▲
                          dim_minerales (clasificación)
```

## Técnicas usadas
- Lectura de CSV con Spark y exploración con Spark SQL
- Perfilado de nulos, tipado seguro (`try_cast`), validación de rangos
- Normalización de nombres inconsistentes (95 → 91 minerales)
- Duplicados exactos, aparentes y consolidación de claves
- Marcado de valores atípicos respecto de la mediana (`percentile_approx`)
- Joins (`inner`, `left`, `left_anti`) y **self-join** para la variación interanual
- Funciones ventana (`ROW_NUMBER`, `SUM OVER`) para concentración y participación
- Detección de un probable cambio de clasificación en el litio
- Tablas Delta en Unity Catalog, 7 controles de integridad, `DESCRIBE HISTORY` y *time travel*
- Visualizaciones con `display()` y matplotlib

## Cómo ejecutarlo
1. Crear una cuenta en [Databricks Free Edition](https://www.databricks.com/learn/free-edition).
2. **Workspace → Import** → subir `mineria_exportaciones_databricks.ipynb`.
3. Conectar el notebook a **Serverless**.
4. Ejecutar la primera celda de configuración (crea el esquema `mineria_ar` y el volumen `datos`).
5. Subir `expominerales_siacam.csv` en **Catalog → workspace → mineria_ar → Volumes → datos**.
6. **Run all**.

## Tablas resultantes (`workspace.mineria_ar`)
`bronze_exportaciones` · `silver_exportaciones` · `dim_minerales` · `gold_anual_mineral` · `gold_mensual_total`
