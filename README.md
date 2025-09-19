#  dbt Cheat Sheet by Samantha, Begton and Ndoli 

| Topic | Key Points | Commands / Notes |
|-------|------------|------------------|
| **Models** | Core building blocks of dbt. SQL files in `models/` folder. Materialized as tables or views. | `dbt run` |
| **Materializations** | - **View**: lightweight, good for quick queries <br> - **Table**: persistent, good for repeated use <br> - **Incremental**: appends new data, good for fact tables <br> - **Ephemeral**: temporary CTEs, not stored | Configure in SQL file: <br> `{{ config(materialized='table') }}` |
| **Sources & Seeds** | - **Sources**: abstraction over raw tables, freshness checks <br> - **Seeds**: CSV files uploaded to DB from dbt | `dbt seed` <br> Defined in `schema.yml` |
| **Snapshots** | Capture history of changes (Slowly Changing Dimensions - Type 2). Useful for audit trails. | `dbt snapshot` <br> Strategies: **timestamp**, **check** |
| **Tests** | - **Generic tests**: unique, not_null, accepted_values, relationships <br> - **Singular tests**: SQL queries that must return no rows | `dbt test` |
| **Macros** | Reusable Jinja templates/functions. Can be used in models, tests, hooks. | Stored in `macros/` <br> Example: `{{ my_macro() }}` |
| **Documentation** | Add descriptions in `schema.yml` or Markdown files. dbt provides a docs site. | `dbt docs generate` <br> `dbt docs serve` |
| **Hooks** | Run SQL automatically: <br> - `on_run_start` / `on_run_end` <br> - `pre-hook` / `post-hook` | Defined in `dbt_project.yml` or per model |
| **Project Layers** | - **Raw Layer**: raw ingested data <br> - **Staging Layer**: cleaned/renamed <br> - **Core Layer**: business logic <br> - **Presentation Layer**: reporting tables/marts | Follows ELT best practices |
| **Common Commands** | - Initialize project → `dbt init` <br> - Run models → `dbt run` <br> - Run tests → `dbt test` <br> - Load seeds → `dbt seed` <br> - Run snapshots → `dbt snapshot` <br> - Serve docs → `dbt docs serve` | Run from terminal inside project folder |

---

# ( dbt Quick Reference)

| Command | Purpose |
|---------|---------|
| `dbt init` | Create new dbt project |
| `dbt run` | Build all models |
| `dbt test` | Run tests |
| `dbt seed` | Load CSV seeds into warehouse |
| `dbt snapshot` | Run snapshots (track SCD changes) |
| `dbt docs generate` | Generate documentation site |
| `dbt docs serve` | Serve docs locally |

---

### Materializations
- **View** → lightweight, rebuilds each run  
- **Table** → persisted, good for reuse  
- **Incremental** → appends new data (fact tables)  
- **Ephemeral** → CTE only, not stored  

---

### Tests (built-in)
- `unique` → no duplicates  
- `not_null` → column must have values  
- `accepted_values` → restrict column values  
- `relationships` → foreign key check  

---

### Sources vs Seeds
- **Source** → abstraction over raw tables (`schema.yml`)  
- **Seed** → local CSV loaded into DB (`dbt seed`)  

---

### Snapshots
- Track **Slowly Changing Dimensions (SCD Type 2)**  
- Strategies:  
  - **timestamp** → detect change via `updated_at`  
  - **check** → detect change in specified columns  
