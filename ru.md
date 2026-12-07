---
permalink: /ru/
---

# C# / .NET Backend Developer (Middle+)

<p class="lang-switch"><a href="/">English</a> | <a href="/ru/">Russian</a></p>

**Открыт к предложениям** — в Москве: удалённо / гибрид / офис / любой формат. Удалённо — открыт к предложениям из любого региона и страны. Также рассматриваю релокацию.

### Кратко

Middle+ Backend-разработчик с **9+ лет** опыта в IT и **5+ лет** коммерческой разработки на .NET. Специализируюсь на микросервисах: ASP.NET Core, GraphQL, RabbitMQ, PostgreSQL, Docker. На проекте для Билайна (Amdocs) реализовал интеграцию данных сетевой инфраструктуры из legacy-сервиса на Oracle в новую платформу и ускорил загрузку примерно в 2 раза.

Выпускник **МГТУ им. Баумана** (ИУ3). Английский — C1.

### Чем занимаюсь сейчас

С июня 2025 — независимая разработка: свои продукты и точечные задачи. Довёл до рабочей версии
Android-читалку **SonaLibris**: Kotlin, PDFium, офлайн-нейроголоса и 99 автотестов. Поддерживаю
расширение **User Secrets Manager** для Visual Studio (200+ скачиваний) и Telegram-бота учёта для
компьютерного клуба, который работает круглосуточно без присмотра.

Параллельно открыт к найму и проектной работе: backend на .NET, интеграции с API, автоматизация,
Telegram-боты. Беру задачи, где нужен результат в production, а не демо.

---

## Навыки

- **Языки и платформы:** C#, .NET 8, ASP.NET Core
- **Архитектура:** микросервисы, REST API, GraphQL (HotChocolate), CQRS, Event Sourcing, Clean Architecture, MediatR
- **Данные:** PostgreSQL, MS SQL, MongoDB, EF Core
- **Инфраструктура:** RabbitMQ, MassTransit, Quartz.NET, Docker, GitLab CI/CD
- **Тесты:** xUnit, unit / модульные тесты
- **Прочее:** Git, Scrum/Agile, PowerShell

---

## Опыт работы

### .NET-разработчик — независимая разработка
*Июнь 2025 — настоящее время*

Самостоятельные продукты на C# / .NET и точечные задачи по сопровождению. Основные проекты —
User Secrets Manager, BuzzMini, SonaLibris и Telegram-бот клуба — описаны в
[разделе «Проекты»](#проекты).

---

### Software Development Specialist — Amdocs / Билайн  
*Ноябрь 2023 — Июнь 2025 · 1 год 8 месяцев*

- Backend системы учёта сетевой инфраструктуры, оборудования и связей для Билайна: доработка функциональности, PostgreSQL, GraphQL API (HotChocolate) и EF Core, MediatR, Docker, GitLab CI/CD, unit- и интеграционные тесты (xUnit).
- Реализовал интеграцию данных из legacy-сервиса на Oracle в микросервисную платформу на .NET и PostgreSQL. В каждой интеграции данные попадали в staging-таблицы: в части сценариев загружал их сам через HttpClient по Swagger-контракту пакетами около 10 000 записей, в других работал с данными, которые в те же таблицы уже загружала сторона Beeline. Обработчик на Quartz.NET и CQRS сверял staging с предыдущим снимком, собирал внутренние сущности (в том числе когда одна сущность источника раскладывалась на несколько) и публиковал изменения в RabbitMQ / MassTransit.
- Доработал уже работавшую в production интеграцию: инкрементальная выборка по дате изменения, пакеты с размерами из конфигурации (чтение по 10 000, дальнейшая обработка по 1 000), оптимизация запросов и согласование индексов со специалистами Beeline. Время загрузки данных для смежных интеграций сократилось примерно в 2 раза — с 30–60 до 15–30 минут.
- Дорабатывал консьюмеры в смежных микросервисах, включая обработку через DLX.
- Доработал выделение IP-адресов (в том числе Loopback и P2P между устройствами) при незаконченном и противоречивом ТЗ: собрал старые и новые требования, сверил документацию внешнего API с реальным поведением, добавил эндпоинты под сценарии и довёл функционал до production, в том числе добиваясь исправления ошибок на стороне API заказчика.

**Стек:** .NET 6 / ASP.NET Core 8, GraphQL, EF Core, MediatR, RabbitMQ, MassTransit, Quartz.NET, PostgreSQL, Docker, xUnit, GitLab

---

### Разработчик — Столото  
*Август 2020 — Январь 2021 · 6 месяцев*

Backend нового веб-сервиса лотерей на ASP.NET Core.

- CQRS + Event Sourcing, MediatR
- REST API, пагинация, фильтрация, интеграции
- Unit- и модульные тесты, рефакторинг legacy
- Валидация JSON Schema (Newtonsoft.Json.Schema), генерация документации
- Доработки WPF-клиента терминалов (MVVM)

**Стек:** ASP.NET Core, WPF, MediatR, CQRS, Event Sourcing, EF Core, GitLab, Jira, Confluence

---

### Back-end программист — Школа дизайна НИУ ВШЭ  
*Ноябрь 2019 — Август 2020 · 10 месяцев*

Проектирование и разработка микросервисов продукта.

- Сервисы на .NET Core 3.1 и Node.js (Express) для генерации PDF
- Структура БД MongoDB, Docker-скрипты деплоя
- REST API для внутренних проектов, миграция с Web Forms на API
- Самостоятельное проектирование архитектуры сервисов

**Стек:** .NET Core, ASP.NET Core, JavaScript, MongoDB, Docker

---

### Ранний IT-опыт — Softline, EY, Hostline, Типография Акура и др.  
*2013 — 2019*

Системный инженер / Helpdesk / младший программист: поддержка инфраструктуры, автоматизация, начало коммерческой разработки на C# / .NET (Windows Forms, Clean Architecture, PostgreSQL).

<details class="chronology">
<summary>Вся хронология — остальные места работы</summary>
<div class="chronology-body">
<p class="chronology-note" hidden>Без повтора блоков выше (Amdocs, Столото, ВШЭ). По убыванию дат.</p>

<div class="job">
<strong>Разработчик C# — Айтик</strong><br>
<em>Октябрь 2022 — Май 2023 · 8 месяцев</em>
<p>Backend сервиса акций по продуктам компании (WCF).</p>
</div>

<div class="job">
<strong>Разработчик систем предоставления ИТ-сервисов — ВТБ Капитал</strong><br>
<em>Декабрь 2021 — Январь 2022 · 2 месяца</em>
<p>Портал самообслуживания, автоматизация ИТ-сервисов и первой линии поддержки.</p>
<p><strong>Стек:</strong> C#, PowerShell, System Center Service Manager / Orchestrator</p>
</div>

<div class="job">
<strong>Младший программист — Типография Акура</strong><br>
<em>Ноябрь 2018 — Август 2019 · 10 месяцев</em>
<p>Корпоративное решение для производства: новый функционал, рефакторинг, SQL/триггеры, документация в Confluence, задачи в Jira.</p>
<p><strong>Стек:</strong> C#, Windows Forms, Clean Architecture, PostgreSQL</p>
</div>

<div class="job">
<strong>Инженер-программист C# WPF — Caspel</strong><br>
<em>Октябрь 2018 — Ноябрь 2018 · 2 месяца</em>
<p>Доработка функционала, исправление ошибок, настройка MS SQL и модулей ERP под клиентов.</p>
</div>

<div class="job">
<strong>Системный инженер — Softline</strong><br>
<em>Июнь 2016 — Август 2017 · 1 год 3 месяца</em>
<p>Аутсорс у заказчика (Herbalife): IT-проекты, сети, безопасность (SEP, PGP), поддержка пользователей, обучение, внедрение ПО и онлайн-касс.</p>
</div>

<div class="job">
<strong>Специалист IT help desk — EY Russia</strong><br>
<em>Сентябрь 2014 — Май 2016 · 1 год 9 месяцев</em>
<p>Поддержка IT-инфраструктуры офиса (~3000 сотрудников): ServiceNow, оборудование, сети, учётные записи.</p>
</div>

<div class="job">
<strong>Специалист техподдержки — Hostline</strong><br>
<em>Январь 2013 — Июнь 2013 · 6 месяцев</em>
<p>Поддержка клиентов хостинга: сайты, CMS, домены, серверы, биллинг.</p>
</div>
</div>
</details>

---

## Проекты

### [User Secrets Manager](https://github.com/kurskiev-t/UserSecretsManager)  
Расширение для Visual Studio: удобное переключение секций user secrets (LOCAL / DEV / PROD) между проектами решения.

- В [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=kurskiev-t.userSecretsManager) · **200+ скачиваний**
- Backup / Restore, мультиязычные секции, открытие secrets-файла из IDE

### [BuzzMini](https://github.com/kurskiev-t/BuzzMini)  
Локальная offline push-to-talk диктовка на faster-whisper (Windows, NVIDIA CUDA, PyQt6). Без отправки аудио в облако.

### [SonaLibris](https://kurskiev-t.github.io/sonalibris/)  
Читалка PDF для Android: только страница книги на весь экран, листание свайпом, пинч-зум и
чтение вслух офлайн-нейроголосами.

- Kotlin, PdfRenderer (PDFium), PDFBox, sherpa-onnx, ONNX Runtime; 99 unit-тестов
- Офлайн-голоса Supertonic 3 и Silero v5, ударения и омографы на устройстве
- Фоновое чтение, медиауведомление, экран блокировки; проверено на Xiaomi 12T (Android 15)
- Бесплатный APK: [kurskiev-t.github.io/sonalibris](https://kurskiev-t.github.io/sonalibris/)

### Telegram-бот для компьютерного клуба  
Учёт смен и выдачи клавиатур, журнал чисток, отчёты, SQLite с бэкапами и автозапуск на Windows.

- Python, SQLite (WAL), ежедневные бэкапы, работа круглосуточно без присмотра
- Сделан за первый день стажировки; использовался администратором клуба в ежедневной работе
- Исходники и данные клуба не публикуются

---

## Образование

**Бакалавр** — МГТУ им. Н.Э. Баумана, Москва (2014)  
Факультет информатики и систем управления · Информационные системы и телекоммуникации (**ИУ3**)

---

## Контакты

| | |
| --- | --- |
| **Телефон** | [+7 (903) 500-57-67](tel:+79035005767) |
| **Telegram** | [@timur_kurskiev](https://t.me/timur_kurskiev) |
| **Email** | [kurskievtr@gmail.com](mailto:kurskievtr@gmail.com) |
| **GitHub** | [github.com/kurskiev-t](https://github.com/kurskiev-t) |
| **Город** | Москва |

---

*PDF-резюме можно запросить по контактам выше.*
