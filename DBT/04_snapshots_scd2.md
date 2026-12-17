# Snapshots and SCD Type 2

A source table usually keeps only the current value. A snapshot records how rows change over time.

**SCD Type 2:** every change adds a new row with a validity period. Old rows are kept.

## Result example
Customer 1 moves from Pune to Mumbai:

| customer_id | city | dbt_valid_from | dbt_valid_to |
|---|---|---|---|
| 1 | Pune | 2026-01-10 | 2026-06-05 |
| 1 | Mumbai | 2026-06-05 | NULL |

## Columns dbt adds
| Column | Meaning |
|---|---|
| `dbt_scd_id` | Unique key of each version |
| `dbt_updated_at` | Timestamp used to build the version |
| `dbt_valid_from` | When the version started |
| `dbt_valid_to` | When it ended (NULL = current) |
| `dbt_is_deleted` | Only with `hard_deletes: new_record` |

## Strategy 1: timestamp (recommended)
Detects changes using a reliable "last updated" column.

```yaml
# snapshots/customers_snapshot.yml   (dbt 1.9+)
snapshots:
  - name: customers_snapshot
    relation: source('shop', 'customers')
    config:
      schema: snapshots
      unique_key: id
      strategy: timestamp
      updated_at: updated_at
      dbt_valid_to_current: "cast('9999-12-31' as timestamp)"
      hard_deletes: invalidate
```

## Strategy 2: check
Compares column values. Use when there is no trustworthy `updated_at`.

```yaml
snapshots:
  - name: customers_check_snapshot
    relation: source('shop', 'customers')
    config:
      schema: snapshots
      unique_key: id
      strategy: check
      check_cols: ['city', 'email']   # or: all
```

| | timestamp | check |
|---|---|---|
| Needs `updated_at` | Yes | No |
| Change detection | Newer timestamp | Values differ |
| Performance | Better | Slower with many columns |
| New source columns | Handled easily | May need config update |

## hard_deletes (rows removed from the source)
| Value | Behaviour |
|---|---|
| `ignore` (default) | Row stays current |
| `invalidate` | `dbt_valid_to` is closed |
| `new_record` | Adds a row with `dbt_is_deleted` = True |

This is not a third strategy; it works with either one.

## Legacy SQL syntax (before 1.9, still seen in projects)
```sql
-- snapshots/customers_snapshot.sql
{% snapshot customers_snapshot %}
{{ config(
    target_schema='snapshots',
    unique_key='id',
    strategy='timestamp',
    updated_at='updated_at'
) }}
select * from {{ source('shop', 'customers') }}
{% endsnapshot %}
```

## Run
```bash
dbt snapshot
dbt snapshot --select customers_snapshot
```

## Query it
```sql
-- current rows (with dbt_valid_to_current set as above)
select * from {{ ref('customers_snapshot') }}
where dbt_valid_to = cast('9999-12-31' as timestamp)

-- point-in-time join: customer's city when the order was placed
select o.order_id, o.order_date, c.city
from {{ ref('stg_orders') }} o
left join {{ ref('customers_snapshot') }} c
    on  o.customer_id = c.id
    and o.order_date >= c.dbt_valid_from
    and o.order_date <  c.dbt_valid_to
```
Without `dbt_valid_to_current`, use `coalesce(c.dbt_valid_to, '9999-12-31')`.

## Best practices
- Make sure `unique_key` is truly unique in the source, and test it.
- Snapshot raw sources, and transform afterwards.
- Schedule it often enough: changes between two runs are lost.
- Never drop or full-refresh a snapshot table; the history can't be rebuilt from the source.
- Orders placed before the first snapshot run will not match a version in the join above.
