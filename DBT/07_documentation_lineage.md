# Documentation and Lineage

## Descriptions in YAML
```yaml
models:
  - name: dim_customers
    description: One row per customer with lifetime metrics
    config:
      meta:
        owner: analytics-team
    columns:
      - name: customer_id
        description: Primary key
      - name: lifetime_cents
        description: '{{ doc("lifetime_value") }}'
```

## Doc blocks (long, reusable text)
```markdown
<!-- models/docs.md -->
{% docs lifetime_value %}
Total value of all orders for a customer, in paise.
Includes **all statuses**.
{% enddocs %}
```
A block named `__overview__` replaces the docs home page.

## Push descriptions into the warehouse
```yaml
# dbt_project.yml
models:
  my_project:
    +persist_docs:
      relation: true
      columns: true
```

## Generate the site
```bash
dbt docs generate     # creates manifest.json and catalog.json in target/
dbt docs serve        # local website, default port 8080
```
These are dbt Core 1.x commands. The dbt platform offers Catalog, and newer engines may differ.

## Lineage
dbt builds a DAG (directed acyclic graph) from `ref()` and `source()`. Hardcoded table names break lineage.

```mermaid
graph LR
  A[source: shop.customers] --> C[stg_customers]
  B[source: shop.orders] --> D[stg_orders]
  C --> E[dim_customers]
  D --> E
  D --> F[fct_orders]
  S[seed: order_status_map] --> F
  E --> G[exposure: sales dashboard]
  F --> G
```
In the docs site, click the lineage graph icon (bottom right). It helps with:
- **Impact analysis:** what breaks if I change this model?
- **Root cause:** where did bad data come from?

```bash
dbt ls --select +dim_customers    # everything upstream
dbt ls --select stg_orders+       # everything downstream
```

## Exposures: show who uses the data
```yaml
# models/marts/exposures.yml
exposures:
  - name: sales_dashboard
    type: dashboard        # dashboard | notebook | analysis | ml | application
    owner:
      name: Analytics Team
      email: analytics@example.com
    url: https://bi.example.com/sales
    depends_on:
      - ref('fct_orders')
      - ref('dim_customers')
```
```bash
dbt build --select +exposure:sales_dashboard
```
