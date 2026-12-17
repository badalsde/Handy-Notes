# dbt Packages

Packages are reusable dbt projects (macros, tests, models) that you add to yours.

## Install
```yaml
# packages.yml (same level as dbt_project.yml)
packages:
  - package: dbt-labs/dbt_utils
    version: [">=1.3.0", "<2.0.0"]
  - package: dbt-labs/codegen
    version: [">=0.13.0", "<1.0.0"]
  - package: metaplane/dbt_expectations
    version: [">=0.10.0", "<0.11.0"]
  # other sources:
  # - git: "https://github.com/org/repo.git"
  #   revision: v1.0.0
  # - local: ../shared_macros
```
```bash
dbt deps             # installs into dbt_packages/
dbt deps --upgrade   # move to newer allowed versions
```
Commit `package-lock.yml`, and add `dbt_packages/` to `.gitignore`. Check hub.getdbt.com for current versions.

## Surrogate keys
A surrogate key is a generated ID, usually a hash of the columns that make a row unique.

```sql
select
    {{ dbt_utils.generate_surrogate_key(['order_id', 'order_date']) }} as order_sk,
    order_id,
    order_date
from {{ ref('stg_orders') }}
```
Compiles to roughly:
```sql
md5(cast(
    coalesce(cast(order_id as TEXT), '_dbt_utils_surrogate_key_null_') || '-' ||
    coalesce(cast(order_date as TEXT), '_dbt_utils_surrogate_key_null_')
as TEXT))
```
- The argument is a **list** (square brackets).
- It replaced the old `surrogate_key()` macro, and handles NULLs differently.
- Always test the result with `unique` and `not_null`.

### SCD2 dimension key
One key per **version** of a customer:
```sql
select
    {{ dbt_utils.generate_surrogate_key(['id', 'dbt_valid_from']) }} as customer_sk,
    id as customer_id,
    city,
    dbt_valid_from,
    dbt_valid_to
from {{ ref('customers_snapshot') }}
```

## Other useful dbt_utils methods

### date_spine: one row per date
```sql
{{ dbt_utils.date_spine(
    datepart="day",
    start_date="cast('2026-01-01' as date)",
    end_date="cast('2027-01-01' as date)"   
) }}
```
The end date is excluded.

### star: all columns except some
```sql
select {{ dbt_utils.star(from=ref('stg_orders'), except=['updated_at']) }}
from {{ ref('stg_orders') }}
```

### union_relations: stack similar tables
```sql
{{ dbt_utils.union_relations(relations=[ref('orders_india'), ref('orders_us')]) }}
```

### deduplicate: keep the latest row per key
```sql
{{ dbt_utils.deduplicate(
    relation=source('shop', 'orders'),
    partition_by='id',
    order_by='updated_at desc'
) }}
```

### pivot and get_column_values
```sql
select
    customer_id,
    {{ dbt_utils.pivot('status', dbt_utils.get_column_values(ref('stg_orders'), 'status')) }}
from {{ ref('stg_orders') }}
group by customer_id
```

### Generic tests
```yaml
models:
  - name: fct_orders
    data_tests:
      - dbt_utils.unique_combination_of_columns:
          arguments:
            combination_of_columns: [order_id, order_date]
    columns:
      - name: amount_cents
        data_tests:
          - dbt_utils.accepted_range:
              arguments:
                min_value: 0
          - dbt_expectations.expect_column_values_to_be_between:
              arguments:
                min_value: 0
                max_value: 10000000
```

## codegen: generate boilerplate
```bash
dbt run-operation generate_source --args '{schema_name: raw}'
dbt run-operation generate_base_model --args '{source_name: shop, table_name: orders}'
dbt run-operation generate_model_yaml --args '{model_names: [fct_orders]}'
```

## Other popular packages
| Package | Purpose |
|---|---|
| `dbt-labs/audit_helper` | Compare old and new versions of a model |
| `godatadriven/dbt_date` | Date logic and calendar dimensions |
| `elementary-data/elementary` | Data observability and test reporting |
