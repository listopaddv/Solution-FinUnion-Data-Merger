# Этапы миграции FinUnion и RetailBank

```mermaid
flowchart LR
    Inventory["1. Инвентаризация<br/>Месяц 1"]
    Mapping["2. Сопоставление данных<br/>Месяцы 1-2"]
    Management["3. Общая отчётность<br/>Месяцы 2-3"]
    Customer["4. Клиентский контур и каталог<br/>Месяцы 4-6"]
    History["5. История и события<br/>Месяцы 4-7"]
    Portfolios["6. Банковские портфели<br/>Месяцы 7-10"]
    Regulatory["7. Регламентированная отчётность<br/>Месяцы 10-11"]
    Retirement["8. Вывод старых систем<br/>Месяц 12"]

    Inventory --> Mapping --> Management
    Management --> Customer
    Management --> History
    Customer --> Portfolios
    History --> Portfolios
    Portfolios --> Regulatory --> Retirement
```

Клиентский контур и Lakehouse разворачиваются параллельно. Перед переносом портфелей проверяем общие ID, согласованные коды и возможность восстановить историю.
