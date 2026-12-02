# DFD уровня 0. Потоки данных через три месяца

```mermaid
flowchart LR
    subgraph FU["FinUnion"]
        FU_CRM["CRM<br/>Create, Update"]
        FU_CORE["Core Banking"]
        FU_CARDS["Card Processing"]
        FU_LOANS["Loan System"]
    end

    subgraph RB["RetailBank"]
        RB_CRM["CRM<br/>Create, Update"]
        RB_CORE["Core Banking"]
        RB_CARDS["Card Processing"]
        RB_LOANS["Loan System"]
    end

    Integration["Integration Layer<br/>Validate, Enrich"]
    Hub["MDM Customer Hub<br/>Create, Update, Validate"]
    DWH[("Общий DWH<br/>Create, Update, Aggregate<br/>Delete временных копий")]
    BI["BI<br/>Read"]
    Finance["Финансовый департамент<br/>Контроль рег. отчётности"]
    Catalog[("Каталог данных")]

    FU_CRM -->|"1, 2<br/>Клиенты, обращения, коды"| Integration
    FU_CORE -->|"3<br/>Счета, договоры, платежи, движения"| Integration
    FU_CARDS -->|"4<br/>Карты, карточные данные"| Integration
    FU_LOANS -->|"5<br/>Кредиты и договорные ссылки"| Integration

    RB_CRM -->|"1, 2<br/>Клиенты, обращения, коды"| Integration
    RB_CORE -->|"3<br/>Счета, договоры, платежи, движения"| Integration
    RB_CARDS -->|"4<br/>Карты, карточные данные"| Integration
    RB_LOANS -->|"5<br/>Кредиты и договорные ссылки"| Integration

    Integration -->|"6, 7<br/>Клиенты и локальные коды"| Hub
    Hub -->|"8<br/>Подтверждённые ID и общие коды"| Integration
    Integration -->|"9<br/>Единый ID"| FU_CRM
    Integration -->|"9<br/>Единый ID"| RB_CRM

    Integration -->|"10<br/>Срезы и контрольные итоги"| DWH
    DWH -->|"11<br/>Управленческие витрины"| BI
    DWH -->|"12<br/>Контрольная выгрузка"| Finance
    DWH -->|"13<br/>Метаданные и lineage"| Catalog
```
