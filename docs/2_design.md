# РОЗДІЛ 2. АРХІТЕКТУРНЕ ПРОЄКТУВАННЯ СИСТЕМИ

## 2.1. Контекстне та контейнерне моделювання системи (C4 Model: Levels 1–2)

### Рівень 1. System Context Diagram (Контекстна діаграма)

Діаграма визначає межі розроблюваної платформи, ключових акторів та зовнішні інтеграційні вузли.

```mermaid
flowchart TB
    Payer["<b>Клієнт / FinTech API</b><br/>[Person / External System]<br/>Ініціює фінансові транзакції та перевіряє їх статуси"]
    Admin["<b>Фінансовий аудитор / Адміністратор</b><br/>[Person]<br/>Контролює метрики, черги та підозрілі транзакції"]

    System["<b>Financial Transaction Processing Platform</b><br/>[Software System]<br/>Розподілена платформа асинхронної обробки, антифрод-моніторингу та аудиту транзакцій"]

    Prometheus["<b>Prometheus & Grafana</b><br/>[External System]<br/>Збір та візуалізація технічних метрик продуктивності"]

    Payer -->|"Ініціює платежі та запитує статус<br/>[REST API / HTTPS (JSON)]"| System
    Admin -->|"Переглядає дашборд та аудит<br/>[HTTPS / Web Browser]"| System
    System -->|"Експортує метрики TPS, Latency, RAM/CPU<br/>[HTTP / Pull Metrics (/metrics)]"| Prometheus
```

**Технічний опис контекстної діаграми:**

- **Клієнт / FinTech API** взаємодіє із системою виключно через захищений протокол `HTTPS` (формат `JSON`), передаючи заголовок `Idempotency-Key` та JWT-токен авторизації відповідно до вимог [SRS-FUN-01](./srs.md) та [SRS-FUN-02](./srs.md).
- **Фінансовий аудитор / Адміністратор** отримує доступ до аналітичної панелі через веббраузер по протоколу `HTTPS` ([SRS-FUN-09](./srs.md)).
- **Prometheus & Grafana** опитують HTTP-ендпоінти сервісів для моніторингу навантажувальних тестів ([SRS-NFR-OBS-01](./srs.md)).

---

### Рівень 2. Container Diagram (Контейнерна діаграма) <a id="diagram-level2"></a>

Діаграма відображає декомпозицію платформи на ізольовані контейнери, що розгортаються у Docker Compose.

```mermaid
flowchart TB
    Payer["<b>Клієнт / FinTech API</b><br/>[External Client]"]
    Admin["<b>Адміністратор / Аудитор</b><br/>[Person]"]

    subgraph Platform ["Financial Transaction Platform (Docker Compose Environment)"]
        WebUI["<b>Admin Dashboard SPA</b><br/>[Container: Next.js / React / TypeScript]<br/>Інтерфейс аналітики та моніторингу"]

        Gateway["<b>API Gateway Service</b><br/>[Container: Node.js / NestJS]<br/>Маршрутизація, JWT Auth, Rate Limiting, Idempotency Check"]

        Processor["<b>Transaction Processor Service</b><br/>[Container: Node.js / NestJS]<br/>Транзакційне ядро, FSM, Saga, блокування балансів"]

        FraudService["<b>Fraud Detection & Audit Worker</b><br/>[Container: Node.js / NestJS]<br/>Асинхронний антифрод-аналіз та запис у Audit Log"]

        Redis[("<b>Redis Cache & Locks</b><br/>[Container: Redis 7]<br/>Зберігання Idempotency-Key та Distributed Locks")]

        RabbitMQ{{"<b>Message Broker</b><br/>[Container: RabbitMQ]<br/>Черги подій, Retry та Dead Letter Queue (DLQ)"}}

        Postgres[("<b>Primary Database</b><br/>[Container: PostgreSQL 16]<br/>Таблиці рахунків, транзакцій та незмінний журнал аудиту")]
    end

    Payer -->|"POST /transactions, GET /status<br/>[REST / HTTPS]"| Gateway
    Admin -->|"Перегляд аналітики<br/>[HTTPS]"| WebUI
    WebUI -->|"Запит агрегованих метрик та логів<br/>[REST / HTTPS]"| Gateway

    Gateway -->|"Перевірка/запис Idempotency-Key та Rate Limit<br/>[RESP / TCP]"| Redis
    Gateway -->|"Публікація події transaction.created<br/>[AMQP 0-9-1 / TCP]"| RabbitMQ

    RabbitMQ -->|"Споживання подій на проведення платежу<br/>[AMQP 0-9-1 / TCP]"| Processor
    RabbitMQ -->|"Споживання подій для антифрод-перевірки та аудиту<br/>[AMQP 0-9-1 / TCP]"| FraudService

    Processor -->|"Отримання Distributed Lock на рахунок<br/>[RESP / TCP]"| Redis
    Processor -->|"ACID транзакції (SELECT FOR UPDATE)<br/>[SQL / TCP]"| Postgres
    Processor -->|"Публікація результату transaction.processed / failed<br/>[AMQP 0-9-1 / TCP]"| RabbitMQ

    FraudService -->|"Запис аудит-логів та оновлення статусу FLAGGED<br/>[SQL / TCP]"| Postgres
```

**Технічний опис контейнерів та наскрізне трасування вимог:**

1. **API Gateway Service (`NestJS`):** вхідна точка системи, яка реалізує вимоги [SRS-FUN-01](./srs.md), [SRS-FUN-02](./srs.md) та захист [SRS-NFR-SEC-01](./srs.md) (JWT, Rate Limiting). Виконує перевірку дублікатів ([SRS-FUN-03](./srs.md)) через **Redis** по протоколу `RESP / TCP` та публікує події у **RabbitMQ** по `AMQP 0-9-1 / TCP` відповідно до архітектурного рішення [ADR-0001](./adr/0001-choice-of-technology.md).
2. **Transaction Processor Service (`NestJS`):** фоновий мікросервіс-консюмер, що реалізує транзакційне ядро ([SRS-FUN-05](./srs.md)) та скінченний автомат станів ([SRS-FUN-06](./srs.md)). Взаємодіє з **PostgreSQL** (`SQL / TCP`) та **Redis** (`RESP / TCP`) для гарантії відсутності Double Spending ([SRS-NFR-REL-01](./srs.md)).
3. **Fraud Detection & Audit Worker (`NestJS`):** ізольований обробник подій, що реалізує евристичний антифрод-моніторинг ([SRS-FUN-07](./srs.md)) та ведення незмінного журналу аудиту ([SRS-FUN-08](./srs.md)) у **PostgreSQL** (`SQL / TCP`).
4. **Admin Dashboard SPA (`Next.js / TypeScript`):** клієнтський вебзастосунок адміністративної аналітики, що реалізує вимогу [SRS-FUN-09](./srs.md) через `REST / HTTPS`.

---

## 2.2. Компонентне моделювання критичного сервісу (C4 Model: Level 3)

Для детальної декомпозиції обрано критичний контейнер **Transaction Processor Service** (`NestJS / TypeScript`), який несе основне транзакційне навантаження та відповідає за цілісність фінансових балансів. Архітектура побудована за принципами **Clean Architecture** та **Dependency Inversion (SOLID)**.

```mermaid
flowchart TB
    RabbitMQ{{"<b>RabbitMQ Broker</b><br/>[External Container]"}}
    Redis[("<b>Redis Store</b><br/>[External Container]")]
    Postgres[("<b>PostgreSQL DB</b><br/>[External Container]")]

    subgraph ProcessorContainer ["Container: Transaction Processor Service (NestJS / TypeScript)"]
        Consumer["<b>TransactionEventConsumer</b><br/>[Inbound Adapter / Controller]<br/>Прийом AMQP-повідомлень, ACK/NACK"]
        ValidationPipe["<b>PayloadValidationPipe & Guard</b><br/>[Middleware / Filter]<br/>Валідація DTO схеми події та підпису"]
        ExceptionFilter["<b>GlobalRpcExceptionFilter</b><br/>[Error Handler]<br/>Перехоплення помилок, Retry та маршрутизація в DLQ"]

        Orchestrator["<b>TransactionSagaOrchestrator</b><br/>[Application Service]<br/>Координація етапів проведення та компенсацій Saga"]
        StateMachine["<b>TransactionStateMachine</b><br/>[Domain Component]<br/>Валідація переходів станів (FSM)"]
        LockManager["<b>DistributedLockService</b><br/>[Infrastructure Service]<br/>Керування блокуваннями рахунків у Redis"]

        AccountRepo["<b>IAccountRepository / PrismaAdapter</b><br/>[Outbound Repository]<br/>Атомарні SQL-транзакції (SELECT FOR UPDATE)"]
        EventPublisher["<b>DomainEventPublisher</b><br/>[Outbound Client]<br/>Публікація подій результату у RabbitMQ"]
    end

    RabbitMQ -->|"Доставка повідомлення<br/>[AMQP 0-9-1]"| Consumer
    Consumer -->|"Передача сирого payload<br/>[Method Call]"| ValidationPipe
    ValidationPipe -->|"Валідований об'єкт команди<br/>[Dependency Injection]"| Orchestrator
    Consumer -.->|"Обробка винятків<br/>[Exception Catch]"| ExceptionFilter
    ExceptionFilter -->|"Відправка у DLQ при збої<br/>[AMQP 0-9-1]"| RabbitMQ

    Orchestrator -->|"Перевірка допустимості зміни статусу<br/>[Interface Call]"| StateMachine
    Orchestrator -->|"Запит на блокування ID рахунків<br/>[Interface Call]"| LockManager
    Orchestrator -->|"Виконання списання/зарахування<br/>[Dependency Inversion (Interface)]"| AccountRepo
    Orchestrator -->|"Генерація доменної події<br/>[Observer / DI]"| EventPublisher

    LockManager -->|"SET NX PX (Redlock)<br/>[RESP / TCP]"| Redis
    AccountRepo -->|"BEGIN / SELECT FOR UPDATE / COMMIT<br/>[SQL / TCP]"| Postgres
    EventPublisher -->|"Publish transaction.completed<br/>[AMQP 0-9-1]"| RabbitMQ
```

**Опис внутрішніх компонентів та шарів Clean Architecture:**

1. **Вхідний шар (Inbound Layer):**
   - `TransactionEventConsumer` — слухає чергу `transactions.process` у RabbitMQ, керує ручним підтвердженням повідомлень (`Manual ACK`).
   - `PayloadValidationPipe & Guard` — перевіряє цілісність структури вхідної події та її автентичність перед передачею в доменний шар.
   - `GlobalRpcExceptionFilter` — перехоплює бізнес- та інфраструктурні винятки, ініціює повторні спроби (Retry) або відправляє повідомлення у Dead Letter Queue ([SRS-FUN-04](./srs.md)).
2. **Шар бізнес-логіки та домену (Application & Domain Layer):**
   - `TransactionSagaOrchestrator` — центральний сервіс-координатор, який керує виконанням транзакції та запускає компенсуючі дії при помилках ([SRS-FUN-05](./srs.md)).
   - `TransactionStateMachine` — доменний компонент без зовнішніх залежностей, що перевіряє валідність переходів між статусами платежу ([SRS-FUN-06](./srs.md)).
3. **Інфраструктурний шар (Outbound Layer):**
   - `DistributedLockService` — реалізує розподілене блокування рахунків через **Redis** для виключення конкурентного доступу з різних воркерів ([SRS-NFR-SCAL-01](./srs.md)).
   - `IAccountRepository / PrismaAdapter` — реалізує доступ до **PostgreSQL** через інверсію залежностей (Dependency Inversion) із використанням блокування рядків `SELECT FOR UPDATE`.
   - `DomainEventPublisher` — публікує фінальні події (`transaction.completed` / `transaction.failed`) назад у **RabbitMQ** для подальшого антифрод-аналізу та запису в аудит ([SRS-FUN-07](./srs.md), [SRS-FUN-08](./srs.md)).

---

## 2.3. Документування архітектурних рішень (Architecture Decision Records)

Детальне обґрунтування вибору інфраструктурного стеку обміну повідомленнями та кешування зафіксовано у стандарті ADR:
