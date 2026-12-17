# Seeds

Seeds are small CSV files in `seeds/` that dbt loads into the warehouse as tables. They are version-controlled with the project.

**Good for:** country codes, status mappings, test account lists.
**Avoid for:** large files, raw data loads, secrets or personal data.

## Example
```csv
status,status_label,is_revenue
placed,Order Placed,false
paid,Payment Received,true
cancelled,Cancelled,false
```
Save as `seeds/order_status_map.csv`.

```bash
dbt seed
dbt seed --select order_status_map
dbt seed --full-refresh        # needed when columns change
```

## Use it with ref()
```sql
select o.order_id, o.status, m.status_label, m.is_revenue
from {{ ref('stg_orders') }} o
left join {{ ref('order_status_map') }} m
    on o.status = m.status
```

## Configuration
```yaml
# dbt_project.yml
seeds:
  my_project:
    +schema: reference        # becomes <target_schema>_reference by default
    order_status_map:
      +column_types:
        status: varchar(20)
        is_revenue: boolean
```

Other options: `+delimiter: ";"` for non-comma files and `+quote_columns: true`.

## Document and test a seed
```yaml
# seeds/schema.yml
seeds:
  - name: order_status_map
    description: Maps status codes to labels
    columns:
      - name: status
        data_tests:
          - unique
          - not_null
```
