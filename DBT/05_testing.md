# Testing

A data test is a query that returns **failing rows**. Zero rows means pass.

| Type | Defined in | Reusable |
|---|---|---|
| Generic | YAML, logic in a `test` block | Yes |
| Singular | `.sql` file in `tests/` | No |

## 1. Built-in generic tests in schema.yml
The file lives in the `models` folder. Any `.yml` name works.

```yaml
# models/marts/schema.yml
models:
  - name: fct_orders
    description: One row per order
    columns:
      - name: order_id
        data_tests:
          - unique
          - not_null
      - name: status
        data_tests:
          - accepted_values:
              arguments:
                values: ['placed', 'paid', 'cancelled']
      - name: customer_id
        data_tests:
          - not_null
          - relationships:
              arguments:
                to: ref('dim_customers')
                field: customer_id
```
- `data_tests:` replaced `tests:` (the old key still works).
- `arguments:` is for dbt 1.10.5+. In older versions put `values`, `to` and `field` directly under the test name.

## 2. Test configs
```yaml
      - name: amount_cents
        data_tests:
          - not_null:
              config:
                severity: error        # error | warn
                error_if: ">100"
                warn_if: ">0"
                where: "status = 'paid'"
                store_failures: true   # save failing rows to a table
                limit: 500
```

## 3. Custom generic test
```sql
-- tests/generic/test_is_positive.sql
{% test is_positive(model, column_name, allow_zero=false) %}
select {{ column_name }}
from {{ model }}
where {{ column_name }} < 0
{% if not allow_zero %} or {{ column_name }} = 0 {% endif %}
{% endtest %}
```
```yaml
      - name: amount_cents
        data_tests:
          - is_positive:
              arguments:
                allow_zero: true
```
`model` and `column_name` are passed in automatically.

## 4. Singular test
A one-off business rule. Do not list it under a model's columns.

```sql
-- tests/assert_no_future_orders.sql
select order_id, order_date
from {{ ref('fct_orders') }}
where order_date > current_date
```
```sql
-- tests/assert_customer_totals_match.sql
with a as (select sum(amount_cents) as t from {{ ref('fct_orders') }}),
     b as (select sum(lifetime_cents) as t from {{ ref('dim_customers') }})
select * from a cross join b
where a.t <> b.t
```

## 5. Unit tests (dbt 1.8+)
Data tests check real data. Unit tests check SQL **logic** with mock input. For this model:
```sql
-- models/marts/fct_order_flags.sql
select order_id, amount_cents >= 100000 as is_large
from {{ ref('stg_orders') }}
```
```yaml
unit_tests:
  - name: flags_large_orders
    model: fct_order_flags
    given:
      - input: ref('stg_orders')
        rows:
          - {order_id: 1, amount_cents: 500}
          - {order_id: 2, amount_cents: 200000}
    expect:
      rows:
        - {order_id: 1, is_large: false}
        - {order_id: 2, is_large: true}
```

## Commands
```bash
dbt test                              # all tests
dbt test --select fct_orders
dbt test --select test_type:generic
dbt test --select test_type:singular
dbt test --select test_type:unit
dbt test --store-failures
dbt build                             # skips downstream models if a test errors
```

## Minimum good practice
- `unique` and `not_null` on every primary key.
- `relationships` on important foreign keys.
- `accepted_values` on status columns.
- Singular tests for business rules, unit tests for tricky logic.
