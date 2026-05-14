# PySpark Recipes — Heavier Alteryx Patterns

Each recipe = an Alteryx workflow that doesn't fit Dataflow Gen2 (volume, window logic, upserts).

---

## Recipe 1 — Big-volume cleansing (10M+ rows)

**Alteryx shape:** Input (5 CSV files, ~3M rows each) → Filter → Formula → Unique → Output.

```python
from pyspark.sql import functions as F

raw = spark.read.option("header", True).csv("Files/raw/orders/*.csv")

cleaned = (
    raw.filter("amount >= 0 AND order_date IS NOT NULL")
       .withColumn("amount", F.col("amount").cast("double"))
       .withColumn("margin", F.col("amount") * 0.18)
       .dropDuplicates(["order_id"])
)

(
    cleaned.write
        .format("delta").mode("overwrite")
        .partitionBy("order_date")
        .saveAsTable("silver_lh.orders")
)
```

---

## Recipe 2 — Sessionisation (running gap > N minutes = new session)

**Alteryx shape:** Multi-Row Formula with conditional reset.

```python
from pyspark.sql.window import Window

events = spark.table("silver_lh.events")
w = Window.partitionBy("user_id").orderBy("event_ts")

sessions = (
    events
        .withColumn("prev_ts", F.lag("event_ts").over(w))
        .withColumn("gap_min",
            (F.unix_timestamp("event_ts") - F.unix_timestamp("prev_ts")) / 60.0)
        .withColumn("new_session",
            F.when(F.col("gap_min").isNull() | (F.col("gap_min") > 30), 1).otherwise(0))
        .withColumn("session_id", F.sum("new_session").over(w))
)
```

---

## Recipe 3 — Incremental load with upsert

**Alteryx shape:** Input (new data) → Join (with existing target) → Update Else Insert.

```python
from delta.tables import DeltaTable

new = spark.read.parquet("Files/raw/customers_delta.parquet")
tgt = DeltaTable.forName(spark, "silver_lh.customers")

(
    tgt.alias("t").merge(
        new.alias("s"),
        "t.customer_id = s.customer_id"
    )
    .whenMatchedUpdateAll()
    .whenNotMatchedInsertAll()
    .execute()
)
```

---

## Recipe 4 — Type-2 SCD with history

See `pyspark-patterns/notebooks/01_merge_scd2.py` for the full pattern.

In short: every customer change adds a row, old row gets `is_current = false` and `effective_to = now()`. Auditable, no rows lost.

---

## Recipe 5 — Reconciliation between two systems

**Alteryx shape:** Two Inputs → Join (Full Outer) → Filter (mismatches) → Output.

```python
from pyspark.sql import functions as F

system_a = spark.table("silver_lh.balances_a").select("account_id", F.col("balance").alias("bal_a"))
system_b = spark.table("silver_lh.balances_b").select("account_id", F.col("balance").alias("bal_b"))

joined = system_a.join(system_b, "account_id", "full_outer")

mismatches = joined.filter(
    F.col("bal_a").isNull() |
    F.col("bal_b").isNull() |
    (F.abs(F.col("bal_a") - F.col("bal_b")) > 0.01)
)

(
    mismatches.write
        .format("delta").mode("overwrite")
        .saveAsTable("gold_lh.daily_recon_breaks")
)
```

---

## Recipe 6 — Slowly-arriving late events (process by event time, not arrival time)

```python
from pyspark.sql import functions as F

events = spark.read.json("Files/raw/events/*.json")

# Window by event time, allow 1 day of late arrivals
windowed = (
    events
        .withWatermark("event_ts", "1 day")
        .groupBy(F.window("event_ts", "1 hour"), "event_type")
        .agg(F.count("*").alias("n"))
)
```

---

## Decision matrix — Dataflow Gen2 vs PySpark Notebook

| Question | Dataflow Gen2 | PySpark Notebook |
|---|---|---|
| Volume < 1M rows | ✅ | ✅ |
| Volume 1–10M rows | OK | ✅ (often faster) |
| Volume > 10M rows | ❌ | ✅ |
| Window functions / sessionisation | ❌ | ✅ |
| MERGE / upsert / SCD-2 | ❌ | ✅ |
| Schema evolution control | ❌ | ✅ |
| Business analyst can maintain | ✅ | ❌ |
| Self-service refresh | ✅ | OK (with Pipeline) |
| Streaming source | ❌ | ✅ |
| Authoring time (simple workflow) | 1 hour | 3 hours |
