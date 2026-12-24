# TG Outreach — схема меню

```mermaid
flowchart TD
  Start(["Старт"])
  subgraph Main["Главное меню"]
    direction LR
    Search["Искать"]
    Filters["Фильтры"]
  end
  subgraph SearchMenu["Поиск"]
    direction LR
    Channels["Искать каналы<br/>⚡ Запуск поиска каналов"]
    Accounts["Искать аккаунты<br/>⚡ Запуск поиска аккаунтов"]
  end
  FilterForm["Форма фильтров<br/>Ключевые слова<br/>Другие фильтры — уточним"]
  Start --> Main
  Search --> Channels
  Search --> Accounts
  Filters --> FilterForm
  classDef trigger fill:#e1f4e7,stroke:#27824b,color:#173e25
  class Channels,Accounts trigger
```
