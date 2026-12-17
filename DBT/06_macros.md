# Jinja and Macros

Macros are reusable SQL snippets (like functions) stored in `macros/`.

## Jinja syntax
| Syntax | Use |
|---|---|
| `{{ ... }}` | Output a value |
| `{% ... %}` | Logic: if, for, set |
| `{# ... #}` | Comment |
| `{%- ... -%}` | Trim whitespace |

## Basic macro
```sql
-- macros/paise_to_rupees.sql
{% macro paise_to_rupees(column_name, decimals=2) %}
    round( ({{ column_name }} / 100.0)::numeric, {{ decimals }} )
{% endmacro %}
```
```sql
select order_id, {{ paise_to_rupees('amount_cents') }} as amount_inr
from {{ ref('stg_orders') }}
```
Here `amount_cents` is treated as paise. The `::numeric` cast is Postgres/Snowflake style.

## Loops
```sql
{% set statuses = ['placed', 'paid', 'cancelled'] %}

select
    customer_id,
    {% for s in statuses %}
    sum(case when status = '{{ s }}' then 1 else 0 end) as {{ s }}_count
    {%- if not loop.last %},{% endif %}
    {% endfor %}
from {{ ref('stg_orders') }}
group by customer_id
```

## Variables and environment
```sql
where order_date >= '{{ var("start_date", "2026-01-01") }}'
{% if target.name == 'dev' %}
  and order_date >= current_date - 30
{% endif %}
```
```bash
dbt run --vars '{"start_date": "2026-06-01"}'
```
`env_var('DBT_PASSWORD')` reads environment variables, for example in `profiles.yml`.

## Query the warehouse from a macro
```sql
{% macro get_statuses() %}
    {% set query %}
        select distinct status from {{ ref('stg_orders') }}
    {% endset %}
    {% if execute %}
        {{ return(run_query(query).columns[0].values()) }}
    {% else %}
        {{ return([]) }}
    {% endif %}
{% endmacro %}
```
`execute` is false while dbt is only parsing the project. In a model that calls this, add `-- depends_on: {{ ref('stg_orders') }}` so dbt knows the dependency.

## Run a macro directly
```sql
{% macro grant_select(role) %}
    {% set sql %}
        grant usage on schema {{ target.schema }} to {{ role }};
        grant select on all tables in schema {{ target.schema }} to {{ role }};
    {% endset %}
    {% do run_query(sql) %}
    {{ log("Granted select to " ~ role, info=true) }}
{% endmacro %}
```
```bash
dbt run-operation grant_select --args '{role: reporter}'
```

## Hooks
```sql
{{ config(post_hook="grant select on {{ this }} to reporter") }}
```
Also available: `pre-hook` in `dbt_project.yml`, and `on-run-start` / `on-run-end`.

## Override a built-in macro: schema names
By default a custom schema becomes `<target>_<custom>`. To use clean names in prod:
```sql
-- macros/generate_schema_name.sql
{% macro generate_schema_name(custom_schema_name, node) -%}
    {%- if custom_schema_name is none -%}
        {{ target.schema }}
    {%- elif target.name == 'prod' -%}
        {{ custom_schema_name | trim }}
    {%- else -%}
        {{ target.schema }}_{{ custom_schema_name | trim }}
    {%- endif -%}
{%- endmacro %}
```

## Tips
- Use `dbt compile` and read `target/compiled/` to debug.
- Don't over-use macros; readable SQL matters more than short SQL.
