# TG Outreach — схема меню

```mermaid
flowchart TD
  Start(["Старт"])
  subgraph Main["Главное меню"]
    direction TB
    Search["Искать"]
  end
  subgraph SearchMenu["Поиск"]
    direction LR
    Channels["Искать каналы<br/>⚡ Запуск поиска каналов"]
    Accounts["Искать аккаунты<br/>⚡ Запуск поиска аккаунтов"]
  end
  Start --> Search
  Search --> Channels
  Search --> Accounts
  classDef trigger fill:#e1f4e7,stroke:#27824b,color:#173e25
  class Channels,Accounts trigger
```
