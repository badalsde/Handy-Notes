# Models and Materializations

## Model
A model is one `.sql` file holding one `SELECT`. The file name becomes the object name.

```sql
-- models/staging/stg_orders.sql
select
    id           as order_id,
    customer_id,
    lower(status) as status,
    amount_cents,
    order_date,
    updated_at
from {{ source('shop', 'orders') }}
```

`ref()` points to another model, seed or snapshot. It resolves the schema per environment and creates the dependency.

```sql
select * from {{ ref('stg_orders') }}
```

## Materialization: how a model is built in the warehouse

### Where to configure
Priority: **in-file `config()`** beats **properties YAML**, which beats **`dbt_project.yml`**.

```yaml
# dbt_project.yml
models:
  my_project:
    staging:
      +materialized: view
    marts:
      +materialized: table
```

## 1. view (default)
dbt runs `create view ... as select`. No data is stored.

```sql
{{ config(materialized='view') }}
select customer_id, first_name, last_name
from {{ source('shop', 'customers') }}
```
- **Pros:** fast to build, always shows current data, no storage.
- **Cons:** slow to query if the logic is heavy or views are stacked.
- **Use for:** staging models and light transformations.

## 2. table
The table is rebuilt in full on every run.

```sql
{{ config(materialized='table') }}
select
    customer_id,
    count(*)          as order_count,
    sum(amount_cents) as lifetime_cents
from {{ ref('stg_orders') }}
group by customer_id
```
- **Pros:** fast queries.
- **Cons:** slower builds, data is only as fresh as the last run.
- **Use for:** marts and anything BI tools query often.

## 3. incremental
The first run builds the whole table. Later runs process only new or changed rows.

```sql
{{ config(
    materialized='incremental',
    unique_key='order_id',
    incremental_strategy='merge',
    on_schema_change='append_new_columns'
) }}

select order_id, customer_id, status, amount_cents, updated_at
from {{ ref('stg_orders') }}

{% if is_incremental() %}
  -- {{ this }} is the existing target table
  where updated_at >= (select coalesce(max(updated_at), '1900-01-01') from {{ this }})
{% endif %}
```

`is_incremental()` is true only when the target table already exists, the model is incremental, and `--full-refresh` is not used.

```bash
dbt run --select fct_orders
dbt run --select fct_orders --full-refresh   # rebuild from scratch
```

### Incremental strategies (support varies by adapter)
| Strategy | What it does | Good for |
|---|---|---|
| `append` | Inserts new rows only; can duplicate | Immutable event logs |
| `merge` | Updates matches on `unique_key`, inserts the rest | Changing records |
| `delete+insert` | Deletes matching keys, then inserts | Where merge is unavailable or slow |
| `insert_overwrite` | Replaces whole partitions | Large partitioned tables |
| `microbatch` | Processes time-based batches (dbt 1.9+) | Very large time series |

### on_schema_change
| Value | Behaviour |
|---|---|
| `ignore` (default) | New columns are not added |
| `append_new_columns` | Adds new columns, keeps removed ones |
| `sync_all_columns` | Adds and removes columns to match |
| `fail` | Stops with an error |

Old rows are not backfilled for new columns. Use `--full-refresh` for that.

### Microbatch example
```sql
{{ config(
    materialized='incremental',
    incremental_strategy='microbatch',
    event_time='order_date',
    batch_size='day',
    begin='2026-01-01',
    lookback=3
) }}
select * from {{ ref('stg_orders') }}
```
No `is_incremental()` block is needed. Set `event_time` on the upstream model too, so dbt can filter it per batch. Some adapters need extra config such as `unique_key` or `partition_by`.

```bash
dbt run --select fct_orders_mb --event-time-start "2026-11-01" --event-time-end "2026-12-01"
```

## 4. ephemeral
Nothing is created in the warehouse. dbt inlines the SQL as a CTE in downstream models.

```sql
-- models/intermediate/int_paid_orders.sql
{{ config(materialized='ephemeral') }}
select * from {{ ref('stg_orders') }} where status = 'paid'
```
A model that does `ref('int_paid_orders')` compiles to roughly:
```sql
with __dbt__cte__int_paid_orders as (
    select * from analytics.stg_orders where status = 'paid'
)
select * from __dbt__cte__int_paid_orders
```
- **Pros:** reusable logic, no clutter.
- **Cons:** can't query it directly, harder to debug.
- **Use for:** light logic used by one or two models.

## 5. materialized_view
A database object that stores results and is refreshed by the database. Supported on Postgres, Redshift, BigQuery and Databricks, among others. On Snowflake use `dynamic_table` instead.

```sql
{{ config(
    materialized='materialized_view',
    on_configuration_change='apply'   -- apply | continue | fail
) }}
select order_date, sum(amount_cents) as revenue_cents
from {{ ref('stg_orders') }}
group by order_date
```
Refresh behaviour is adapter-specific. On Postgres, `dbt run` refreshes it.

## Comparison
| Type | Stored data | Build time | Query speed | Freshness |
|---|---|---|---|---|
| view | No | Very fast | Depends on logic | Live |
| table | Yes | Slow for big data | Fast | Last run |
| incremental | Yes | Fast after first run | Fast | Last run |
| ephemeral | No object | None | Part of parent | Parent's |
| materialized_view | Yes | Database managed | Fast | Last refresh |

**Rule of thumb:** start with a view, move to a table when queries are slow, move to incremental when the table build is slow.
