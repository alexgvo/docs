# TG Outreach — схема меню

```mermaid
flowchart TD
  Start(["Старт"])
  subgraph Main["Главное меню"]
    direction LR
    Search["Искать"]
    Sources["Источники"]
    Settings["Настройки"]
  end
  subgraph SearchMenu["Экран поиска"]
    direction TB
    FilterForm["Фильтры<br/>Ключевые слова<br/>Другие поля — уточним"]
    Channels["Искать каналы<br/>⚡ Запуск поиска каналов"]
    Accounts["Искать аккаунты<br/>⚡ Запуск поиска аккаунтов"]
    FilterForm --> Channels
    FilterForm --> Accounts
  end
  subgraph SourceMenu["Редактирование источников"]
    SourceList["Список ссылок<br/>Одна ссылка на строку<br/>Можно вставить много ссылок"]
    SaveSources["Сохранить"]
    SourceList --> SaveSources
  end
  subgraph SettingsMenu["Настройки"]
    direction TB
    FilterMode["Обработка фильтров<br/>◉ Простой текст / ◉ AI"]
    Gemini["Подключить Gemini"]
    GeminiKey["Ввести API-ключ в защищённой форме"]
    Gemini --> GeminiKey
  end
  Start --> Main
  Search --> FilterForm
  Sources --> SourceList
  Settings --> FilterMode
  Settings --> Gemini
  classDef trigger fill:#e1f4e7,stroke:#27824b,color:#173e25
  class Channels,Accounts trigger
```
