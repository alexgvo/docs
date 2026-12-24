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
    Channels["Искать каналы"]
    Accounts["Искать аккаунты"]
  end
  Start --> Search
  Search --> Channels
  Search --> Accounts
```
