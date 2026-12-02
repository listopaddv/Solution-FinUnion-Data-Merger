# Схема «звезда» для движений по счетам

```mermaid
erDiagram
    dim_date ||--o{ fact_transactions : date_key
    dim_account ||--o{ fact_transactions : account_key
    dim_customer ||--o{ fact_transactions : customer_key
    dim_product ||--o{ fact_transactions : product_key
    dim_currency ||--o{ fact_transactions : currency_key
    dim_origin ||--o{ fact_transactions : origin_key
    dim_operation_type ||--o{ fact_transactions : operation_type_key
```

Одна строка факта соответствует одному проведённому движению по одному счёту.
