# Dataflow Gen2 Recipes — Common Alteryx Patterns

Each recipe shows the Alteryx workflow shape and the equivalent Power Query (M) for Dataflow Gen2.

---

## Recipe 1 — Periodic refresh: file drop → cleansed table

**Alteryx shape:** Input Data (CSV) → Auto Field → Filter → Formula → Output (to SQL table).

**Dataflow Gen2 equivalent:**

```m
let
    Source = AzureStorage.Blobs("https://mystorage.blob.core.windows.net"),
    Files  = Source{[Name = "drops"]}[Data],
    Csv    = Csv.Document(Files{[Name = "orders.csv"]}[Content], [Delimiter = ",", Columns = 7, Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    Promoted = Table.PromoteHeaders(Csv, [PromoteAllScalars = true]),
    Typed    = Table.TransformColumnTypes(Promoted, {
        {"order_id", Int64.Type},
        {"order_date", type date},
        {"amount", type number},
        {"status", type text}
    }),
    Cleaned  = Table.SelectRows(Typed, each [amount] >= 0 and [status] <> null),
    Margin   = Table.AddColumn(Cleaned, "margin_pct", each [amount] * 0.18, type number)
in
    Margin
```

**Output destination:** Lakehouse table `silver_lh.orders` — overwrite mode.

**Schedule:** Pipeline orchestrator runs this Dataflow at 04:00 daily.

---

## Recipe 2 — Join two sources, summarise

**Alteryx shape:** Two Input Data → Join (on customer_id) → Summarize (group by region, sum amount) → Output.

**Dataflow Gen2 equivalent:**

```m
let
    Orders    = #"silver_lh.orders",
    Customers = #"silver_lh.customers",
    Joined    = Table.NestedJoin(Orders, {"customer_id"}, Customers, {"customer_id"}, "Cust", JoinKind.Inner),
    Expanded  = Table.ExpandTableColumn(Joined, "Cust", {"region"}, {"region"}),
    Grouped   = Table.Group(Expanded, {"region"}, {{"total_amount", each List.Sum([amount]), type nullable number}})
in
    Grouped
```

**Output:** `gold_lh.region_revenue`.

---

## Recipe 3 — Pivot a transaction log to a monthly summary

**Alteryx shape:** Input → Date split (year, month) → Cross Tab → Output.

**Dataflow Gen2 equivalent:**

```m
let
    Source   = #"silver_lh.transactions",
    Dated    = Table.AddColumn(Source, "yyyymm", each Date.ToText([txn_date], "yyyy-MM"), type text),
    Pivoted  = Table.Pivot(Dated, List.Distinct(Dated[txn_type]), "txn_type", "amount", List.Sum)
in
    Pivoted
```

---

## Recipe 4 — Type-1 SCD (overwrite dimension)

**Alteryx shape:** Input (latest customers) → Output replace.

**Dataflow Gen2 equivalent:** simple — just an overwrite write to the destination Lakehouse table. The dimension always reflects the latest source.

> For type-2 SCD with history tracking, use a PySpark notebook + `MERGE`. See `pyspark_recipes.md` recipe 4.

---

## Recipe 5 — Filter + de-duplicate

**Alteryx shape:** Input → Filter → Unique → Output.

```m
let
    Source = #"bronze_lh.events",
    Filt   = Table.SelectRows(Source, each [event_type] = "ORDER_PLACED"),
    Dedup  = Table.Distinct(Filt, {"event_id"})
in
    Dedup
```

---

## When NOT to use Dataflow Gen2

- Row volume > 5M and join with another large dataset → PySpark notebook.
- Need window functions / running totals / sessionisation → PySpark notebook.
- Need MERGE / CDC handling → PySpark notebook.
- Need schema evolution control → PySpark notebook.

Rule of thumb: if the workflow takes Alteryx > 5 minutes to run, the Dataflow Gen2 equivalent will start to struggle too — move it to PySpark.
