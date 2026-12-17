# Analyses

`.sql` files in `analyses/` that dbt **compiles but never runs** against the warehouse as models. No table or view is created.

**Use for:** ad-hoc reports, audit queries, one-off investigations, or SQL you want version-controlled with `ref()` support.

## Example
```sql
-- analyses/top_customers.sql
select
    customer_id,
    {{ paise_to_rupees('sum(amount_cents)') }} as revenue_inr
from {{ ref('stg_orders') }}
where status = 'paid'
group by customer_id
order by revenue_inr desc
limit 10
```

```bash
dbt compile --select top_customers
```
Copy the SQL from `target/compiled/my_project/analyses/top_customers.sql` and run it in your query editor.

```yaml
# analyses/schema.yml
analyses:
  - name: top_customers
    description: Top 10 customers by paid revenue
```

| | Model | Analysis |
|---|---|---|
| Creates an object | Yes (except ephemeral) | No |
| `ref()` and macros | Yes | Yes |
| Data tests | Yes | No |
| Can be `ref`'d | Yes | No |
