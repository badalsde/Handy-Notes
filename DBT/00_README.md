# dbt Notes: Index

Written for dbt Core 1.10+ with a Postgres/Snowflake style warehouse. Some features depend on your version and adapter, and the newer dbt v2 (Fusion) engine differs in places.

| File | Topic |
|---|---|
| 01_models_materializations.md | Models and the 5 materializations |
| 02_seeds.md | Seeds |
| 03_sources.md | Sources and freshness |
| 04_snapshots_scd2.md | Snapshots, SCD Type 2, strategies |
| 05_testing.md | Generic, singular and unit tests, `schema.yml` |
| 06_macros.md | Jinja and macros |
| 07_documentation_lineage.md | Docs, lineage, exposures |
| 08_analyses.md | Analyses |
| 09_packages.md | Packages and surrogate keys |

## What dbt does
dbt handles the **T** in ELT. You write `SELECT` statements, and dbt turns them into tables and views, works out the run order, tests them and documents them.

## Example used in these notes
A small shop with raw tables `raw.customers` and `raw.orders`.

```text
my_project/
├── dbt_project.yml
├── packages.yml
├── models/
│   ├── staging/        # stg_*  : rename, cast, clean (1:1 with source)
│   │   ├── _sources.yml
│   │   ├── stg_customers.sql
│   │   └── stg_orders.sql
│   ├── intermediate/   # int_*  : reusable joins and logic
│   └── marts/          # dim_*, fct_* : business-ready
│       └── schema.yml
├── seeds/
├── snapshots/
├── tests/
│   └── generic/
├── macros/
└── analyses/
```

## Command cheat sheet
| Command | Purpose |
|---|---|
| `dbt debug` | Check connection and config |
| `dbt deps` | Install packages |
| `dbt seed` | Load CSVs |
| `dbt run` | Build models |
| `dbt snapshot` | Capture history |
| `dbt test` | Run tests |
| `dbt build` | Seeds, models, snapshots and tests in DAG order |
| `dbt compile` | Render Jinja to SQL without building |
| `dbt source freshness` | Check source data age |
| `dbt docs generate` / `dbt docs serve` | Build and view docs |

## Selection syntax
```bash
dbt run --select stg_orders          # one model
dbt run --select +fct_orders         # model and all parents
dbt run --select stg_orders+         # model and all children
dbt run --select 1+fct_orders        # one level of parents
dbt run --select staging             # a folder
dbt run --select tag:daily           # by tag
dbt build --exclude dim_customers
```
