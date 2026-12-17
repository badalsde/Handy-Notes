# Sources

Sources declare raw tables that were loaded by other tools. This gives you lineage, testing, documentation and freshness checks, and keeps table names in one place.

## Declare
```yaml
# models/staging/_sources.yml
sources:
  - name: shop                # logical name used in source()
    database: raw_db          # optional
    schema: raw               # defaults to the source name
    config:
      loaded_at_field: _loaded_at
      freshness:
        warn_after: {count: 12, period: hour}
        error_after: {count: 24, period: hour}
    tables:
      - name: customers
        config:
          freshness: null     # skip the check for this table
        columns:
          - name: id
            data_tests: [unique, not_null]
      - name: orders
        identifier: tbl_orders_v2   # real table name, if different
        description: One row per order
        columns:
          - name: customer_id
            data_tests:
              - relationships:
                  arguments:
                    to: source('shop', 'customers')
                    field: id
```
In dbt versions before 1.10, put `loaded_at_field` and `freshness` directly on the source or table, without `config`.

## Use
```sql
select * from {{ source('shop', 'orders') }}
-- compiles to: raw_db.raw.tbl_orders_v2
```

## Freshness
```bash
dbt source freshness
dbt test --select source:shop
dbt build --select source:shop.orders+
```
`period` can be `minute`, `hour` or `day`. If `_loaded_at` is older than the limit, dbt warns or errors.

## ref() vs source()
| | `source()` | `ref()` |
|---|---|---|
| Points to | Raw data dbt does not build | Models, seeds, snapshots |
| Arguments | source name, table name | resource name |
| Typical place | Staging models | Everywhere after staging |
