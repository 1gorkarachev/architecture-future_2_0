
# 1. Технический радар (Tech Radar)

Формат классического **ThoughtWorks Tech Radar**: 4 квадранта (Techniques, Tools, Platforms, Languages & Frameworks) и 4 зоны (Adopt, Trial, Assess, Hold).

Для удобства оформлю в виде таблицы.

---

### 🔵 Adopt (использовать сейчас)

|Квадрант|Технологии / Методологии|Комментарий|
|---|---|---|
|Techniques|Domain-Driven Design (DDD), Data Mesh, Data Contracts|Разделение на домены, независимое развитие|
|Tools|Power BI (Embedded), dbt, Airflow/Prefect|Уже внедряем для витрин и трансформаций|
|Platforms|Data Lakehouse (Delta/Iceberg), Kafka, API Gateway|Новая архитектурная основа|
|Languages/Frameworks|Python, Java/Golang|Сохраняем для ИИ и финтех-домена|

---

### 🟢 Trial (пробуем)

|Квадрант|Технологии / Методологии|Комментарий|
|---|---|---|
|Techniques|Data Observability (DQ-тесты, lineage), Event Storming|Для повышения доверия и скорости интеграций|
|Tools|OpenMetadata / DataHub, Great Expectations|Каталог и тесты качества данных|
|Platforms|Cloud Object Storage (S3/Blob/GCS)|Хранение lakehouse|
|Languages/Frameworks|dbt semantic layer|Упрощение семантики метрик|

---

### 🟡 Assess (оценить/тестировать на пилотах)

|Квадрант|Технологии / Методологии|Комментарий|
|---|---|---|
|Techniques|Data Mesh Governance, Data Product Ownership|Нужно закрепить владельцев за доменами|
|Tools|Superset, Looker, Metabase (альтернатива BI)|Тестируем для открытых команд|
|Platforms|Streaming OLAP (Druid, ClickHouse, Pinot)|Для real-time витрин|
|Languages/Frameworks|Rust (ML/streaming), Kotlin (fintech)|Пока точечно|

---

### 🔴 Hold (сдерживать/выводить)

|Квадрант|Технологии / Методологии|Комментарий|
|---|---|---|
|Techniques|ETL в монолитный DWH|Замедляет time-to-market|
|Tools|Power Builder, кастомные скрипты ETL|Легаси|
|Platforms|SQL Server 2008 как DWH|Депрецируем, оставляем только как временный источник|
|Languages/Frameworks|VBA/Excel-макросы для отчётов|Убираем в пользу портала|

---

# 2. Роадмап (12 месяцев)

![Roadmap](roadmap.png)

---

### 📌 Q1 (месяцы 1–3)

**Этап:** Запуск Data Platform (MVP)

- Результат: Lakehouse (raw/curated), Kafka, API Gateway, каталог (MVP)
- Ответственные: Data Platform team, DevOps
- Ресурсы: облачное хранилище, Kafka cluster, 2 инженера под каталог
- Обоснование: без платформы нельзя строить витрины

---

### 📌 Q2 (месяцы 4–6)

**Этап:** Первые доменные продукты

- Результат: события из Финтех и EHR поступают в платформу. Запуск MDM (MVP). BI-отчёты строятся напрямую из Lakehouse
- Ответственные: команды Fintech, EHR, Data Platform
- Ресурсы: Kafka connectors, dbt-пайплайны, MDM-решение
- Обоснование: видимость cross-domain метрик (доходы, визиты, платежи)

---

### 📌 Q3 (месяцы 7–9)

**Этап:** Governance и Observability

- Результат: политики RLS/CLS, маскирование PHI/банковских данных, DQ-тесты
- Ответственные: Data Governance, Security, Compliance
- Ресурсы: внедрение OpenMetadata + Great Expectations, IAM-интеграция
- Обоснование: регуляторные риски и доверие к данным

---

### 📌 Q4 (месяцы 10–12)

**Этап:** Портал самообслуживания + Real-time витрины

- Результат: сотрудники строят отчёты через портал, доступ через каталог. Финтех-данные (платежи, кредиты) в реальном времени доступны в BI
- Ответственные: Data Platform, Fintech, BI-team
- Ресурсы: Power BI Embedded лицензии, real-time OLAP (ClickHouse/Druid)
- Обоснование: ускорение time-to-market для бизнеса, повышение прозрачности

---

# 3. Обоснование изменений

1. **Lakehouse и Kafka (Q1)**

    - Основа новой архитектуры. Без этого мы останемся в монолите.
    - Даёт масштабирование и гибкость.

2. **Доменные события + MDM (Q2)**

    - Каждая команда может публиковать данные независимо.
    - MDM устраняет дубли клиентов, KPI становятся консистентными.

3. **Governance + Observability (Q3)**

    - Банковская и медицинская тайна требуют строгих политик доступа.
    - Качество данных и аудит повышают доверие к отчётам.
    
4. **Портал самообслуживания (Q4)**

    - Снимаем нагрузку с аналитиков: каждый сотрудник может сам собрать нужный отчёт.
    - Поддержка real-time аналитики открывает новые продукты (финтех-фрод, мониторинг загрузки клиник).
