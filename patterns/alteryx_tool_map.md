# Alteryx Tool → Microsoft Fabric Equivalent

Quick lookup for the common Alteryx tools and how they map. Two columns: Dataflow Gen2 (Power Query) and PySpark Notebook.

| Alteryx Tool | Dataflow Gen2 / Power Query | PySpark Notebook |
|---|---|---|
| **Input Data** | Source connector (SQL, OData, Blob, ADLS, etc.) | `spark.read.format(...)...load()` |
| **Output Data** | "Add data destination" (Lakehouse, Warehouse, SQL) | `df.write.format("delta").saveAsTable(...)` |
| **Select** | Choose Columns | `df.select(...)` |
| **Filter** | Filter rows | `df.filter(F.col(...) == ...)` |
| **Sort** | Sort rows | `df.orderBy(...)` |
| **Formula** | Custom column / `=` formula | `df.withColumn("new", F.expr("..."))` |
| **Join** | Merge queries | `df1.join(df2, "key", "inner")` |
| **Union** | Append queries | `df1.unionByName(df2)` |
| **Summarize** | Group by | `df.groupBy(...).agg(...)` |
| **Unique** | Remove duplicates | `df.dropDuplicates([...])` |
| **Sample** | Keep first N rows | `df.limit(N)` |
| **Transpose** | Unpivot columns | `stack` SQL or `selectExpr("stack(...)")` |
| **Cross Tab** | Pivot column | `df.groupBy(...).pivot(...).agg(...)` |
| **Multi-Row Formula** | (limited) | Window functions — `F.lag/lead/sum().over(Window...)` |
| **Find Replace** | Replace values | `df.withColumn("c", F.regexp_replace("c", "old", "new"))` |
| **Auto Field** | (Power Query auto-detect) | `df.cast()` per column, or `inferSchema=true` on read |
| **RegEx** | Replace values + regex | `F.regexp_extract(...)` / `F.regexp_replace(...)` |
| **Text To Columns** | Split column | `F.split(F.col("c"), ",").getItem(i)` |
| **Date Time** | Date column transforms | `F.to_date`, `F.date_add`, `F.datediff`, etc. |
| **Browse** | Preview step | `df.show()` / `display(df)` |
| **Run Command** | (none — use Pipeline activity) | shell magics; rarely needed |
| **In-Database** | Native query / fold-down | `spark.sql(...)` + `df.explain()` to check pushdown |
| **Scheduler (server)** | Schedule on the Dataflow / Pipeline | Wire into Fabric Data Pipeline + Schedule trigger |

## When in doubt

- **Volume < 1M rows + simple transforms** → Dataflow Gen2.
- **Volume ≥ 1M rows OR window functions OR schema evolution OR upserts** → PySpark Notebook.
- **One-off cleanup of historical data** → Notebook. Don't pollute the production Dataflow.

## What Alteryx does that's *harder* in Fabric

- **Spatial tools** — no direct equivalent in Fabric notebooks; consider Synapse + spatial SQL, or external library (`geopandas` in Python).
- **Predictive tools** — replace with Synapse ML or `pyspark.ml`. More setup, more capable.
- **Macro / Apps** — Fabric doesn't have a direct "wizard" equivalent. Use parameterised Pipelines or Power Apps in front.
