# Migration Checklist — Alteryx → Microsoft Fabric

Tick each item before moving to the next phase. Don't skip; it always bites later.

## Phase 0 — Discovery (1–2 weeks)

- [ ] List every Alteryx workflow in the estate (`.yxmd`, `.yxwz`, `.yxzp`).
- [ ] For each: owner, last-modified, schedule, source systems, downstream consumers, business criticality (H/M/L).
- [ ] Identify duplicates (workflows producing same outputs).
- [ ] Identify "shadow" workflows running on someone's laptop only.
- [ ] Map source systems → which can talk to Fabric natively (Synapse, Lakehouse SQL endpoint, OData, on-prem gateway, etc.).
- [ ] Estimate row volumes per source (drives Dataflow Gen2 vs PySpark Notebook decision).

## Phase 1 — Foundation (1 week)

- [ ] Provision Fabric workspace + capacity (F-SKU sized for peak load).
- [ ] Create three Lakehouses: `bronze_lh`, `silver_lh`, `gold_lh`.
- [ ] Document naming convention (table, column, file path).
- [ ] Set up Azure DevOps / GitHub repo + Fabric Git integration.
- [ ] Define RLS strategy (workspace, Lakehouse SQL endpoint, Power BI semantic model).
- [ ] Capacity-unit (CU) baseline measurement before anything is migrated.

## Phase 2 — Migration (per workflow)

- [ ] Categorise: Dataflow Gen2 / PySpark Notebook / kill it.
- [ ] Re-implement in target tool.
- [ ] Add to orchestration Pipeline (don't schedule standalone).
- [ ] Build automated data-quality check (row counts, null %, value ranges).
- [ ] Side-by-side parity test — run Alteryx + Fabric for 1–2 weeks, compare outputs.
- [ ] Cut over downstream consumers.
- [ ] Document the cutover date.
- [ ] **Only after parity confirmed** — decommission Alteryx workflow.

## Phase 3 — Operate (continuous)

- [ ] Monitor pipeline cycle time (Fabric Monitor Hub).
- [ ] Monitor CU consumption per pipeline.
- [ ] On-failure alerts via Outlook / Teams activity.
- [ ] Quarterly review — kill stale workflows again. Estate grows back if you don't.

## Phase 4 — Decommission Alteryx (after 3 months parity)

- [ ] All workflows cut over for ≥3 months.
- [ ] No usage on Alteryx server for ≥4 weeks (check audit logs).
- [ ] Stakeholder sign-off.
- [ ] Cancel licences. Document the saving — get credit for it.

## Anti-patterns

- ❌ Migrating Alteryx tool 1:1 to PySpark. Map by intent, not by node.
- ❌ Scheduling each notebook individually instead of using a Data Pipeline.
- ❌ Skipping the parity-test phase. You will regret this.
- ❌ Decommissioning Alteryx before stakeholders ratify cutover.
- ❌ Forgetting CU governance. One bad notebook can throttle everyone.
