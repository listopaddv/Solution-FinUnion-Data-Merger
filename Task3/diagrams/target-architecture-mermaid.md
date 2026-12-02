# Целевая архитектура FinUnion через 12 месяцев

```mermaid
flowchart LR
    Channels["Веб, мобильный банк и офисы"]
    Archives["Архивы FinUnion и RetailBank"]

    subgraph Operations["Операционный контур"]
        Integration["Integration Layer"]
        Core["FU Core"]
        CRM["FU CRM"]
        Cards["FU Cards"]
        Loans["FU Loans"]
        ProductCatalog["Каталог продуктов"]
        MDM["MDM<br/>Клиенты и справочники"]
        Kafka["Kafka"]

        Integration <-->|API счетов и платежей| Core
        Integration <-->|API обслуживания| CRM
        Integration <-->|API карточных операций| Cards
        Integration <-->|API кредитов| Loans
        Integration <-->|Условия и тарифы| ProductCatalog
        Integration <-->|Профили и общие коды| MDM
        Integration <-->|Публикация и подписка| Kafka
    end

    subgraph Analytics["Аналитический контур"]
        Landing[("Приём файлов и архивы")]
        DWH[("DWH на PostgreSQL")]
        Spark["Spark<br/>Batch и Structured Streaming"]
        Lakehouse[("Lakehouse<br/>Iceberg, Parquet, объектное хранилище")]
        Trino["Trino"]
        BI["BI и аналитики"]

        Landing -->|Дневные пакеты| DWH
        Landing -->|Архивные пакеты| Spark
        Spark -->|Подготовленные таблицы| Lakehouse
        Lakehouse -->|История и события| Trino
        DWH -->|Сверенные витрины| BI
        Trino -->|Исторические выборки| BI
    end

    Airflow["Airflow"]
    DataHub["DataHub"]
    Finance["Финансовый департамент"]
    Regulator["Регулятор"]

    Channels -->|API и события каналов| Integration
    Integration -->|Подготовленные выгрузки| Landing
    Archives -->|Исторические выгрузки| Landing
    Kafka -->|События каналов| Spark
    DWH -->|Проверенный отчётный срез| Finance
    Finance -->|Утверждённая отчётность| Regulator

    Airflow -.->|Запуск загрузки и сверки| DWH
    Airflow -.->|Запуск пакетных заданий| Spark
    Airflow -.->|Метаданные запусков| DataHub
    DWH -.->|Схемы и источники| DataHub
    Lakehouse -.->|Схемы и источники| DataHub
    BI -.->|Метаданные витрин| DataHub
```

Сплошные линии показывают обмен данными. Пунктир показывает запуск заданий и передачу метаданных.
