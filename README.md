# alteryx-to-fabric-migration-template

A playbook + tool-by-tool mapping for migrating Alteryx workflows to Microsoft Fabric. Based on real migration work for a global banking and asset management client — ~£70,000 annual savings, 10+ workflows migrated, pipeline cycle from 3+ days to under 6 hours.

> ⚠ **No real client code.** Everything here is a synthesised pattern using public data. Use it as a starting point for your own migration.

## What's inside

| File | Purpose |
|---|---|
| [`checklist.md`](./checklist.md) | Pre-/during-/post-migration checklist |
| [`patterns/alteryx_tool_map.md`](./patterns/alteryx_tool_map.md) | Alteryx tool → Fabric equivalent, side-by-side |
| [`patterns/dataflow_gen2_recipes.md`](./patterns/dataflow_gen2_recipes.md) | Common Alteryx workflows recreated in Dataflow Gen2 |
| [`patterns/pyspark_recipes.md`](./patterns/pyspark_recipes.md) | Same recipes in PySpark for heavy-lifting cases |

## The migration mental model

1. **Inventory** — list every Alteryx workflow, who runs it, what feeds it, what it feeds. Expect 25–35% to be redundant or replaceable by something already in Power BI.
2. **Rationalise** — kill the redundant ones first. Free move.
3. **Categorise** — every surviving workflow lands in one of three buckets:
   - **Periodic refresh of a BI dataset** → Dataflow Gen2 + schedule.
   - **Operational reconciliation between systems** → PySpark Notebook with MERGE.
   - **Ad-hoc cleaning that became permanent** → Silver-layer transformation.
4. **Set up Medallion first** — Bronze/Silver/Gold Lakehouses live before you migrate any workflow.
5. **Migrate intent, not nodes** — don't recreate Alteryx tools 1:1. Solve the underlying problem.
6. **Orchestrate** — one Fabric Data Pipeline per logical workload. Never schedule individual notebooks/dataflows.
7. **Measure** — pipeline cycle time + capacity-unit cost, from day one.

## What I learned the hard way

- Don't migrate the workflow nobody uses just because it exists. Audit first.
- Power Query (Dataflow Gen2) is your friend for the boring 80%. Save Spark for what earns it.
- Fabric Git integration is *much* better than it was 6 months ago, but Dataflows Gen2 metadata is still painful — version your transformations as much as the structure.
- Capacity-unit governance matters from day one. One runaway notebook can throttle every other workload.

## Licence

MIT — see [LICENSE](./LICENSE).
