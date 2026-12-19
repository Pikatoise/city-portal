<p align="center"><a href="README.md">English</a> | <strong>Русский</strong></p>

<h1 align="center">CityPortal</h1>
<p align="center">Городской портал, где жители предлагают темы редакции и размещают объявления.</p>

<p align="center">
  <a href="https://github.com/Pikatoise/city-portal/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Pikatoise/city-portal/ci.yml?style=flat-square&amp;label=CI" alt="Статус CI"></a>
  <a href="https://github.com/Pikatoise/city-portal/releases"><img src="https://img.shields.io/github/v/release/Pikatoise/city-portal?style=flat-square" alt="Последний релиз"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square" alt="Лицензия MIT"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/.NET-10-512BD4?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/Angular-22-DD0031?style=flat-square" alt="Angular 22">
</p>
<p align="center"><a href="#возможности">Возможности</a> · <a href="#скриншоты">Скриншоты</a> · <a href="#быстрый-старт">Быстрый старт</a> · <a href="#документация">Документация</a></p>

![Главная страница CityPortal с последними новостями города](docs/assets/preview.png)

## О проекте

CityPortal — учебный проект для портфолио .NET-разработчика. Каждая установка обслуживает один город, а для демонстрации используется вымышленный. Житель предлагает тему, автор готовит статью, а редактор возвращает её на доработку или одобряет для публикации.

## Возможности

| Роль | Возможности |
| --- | --- |
| Посетители | Ищут новости с учётом русской морфологии, фильтруют их по рубрике, тегу и дате, читают объявления, комментируют и отправляют жалобы без входа. |
| Жители | Предлагают темы, управляют объявлениями и получают уведомления о решениях. |
| Авторы и редакторы | Готовят статьи, проверяют правки, публикуют новости и выбирают материалы для главной страницы. |
| Модераторы и администраторы | Рассматривают жалобы, изучают историю решений и управляют учётными записями в пределах своих прав. |

Новости доступны через RSS и по MCP с аутентификацией. Дополнительно можно подключить погоду, анонсы в Telegram и подготовку черновиков анонсов через OpenAI.

## Технологии

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs,dotnet,postgres,rabbitmq,angular,ts,docker&amp;perline=4&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet,postgres,rabbitmq,angular,ts,docker&amp;perline=4&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,postgres,rabbitmq,angular,ts,docker&amp;perline=4&amp;theme=light" alt="C#, .NET, PostgreSQL, RabbitMQ, Angular, TypeScript, Docker">
</picture>

## Технические решения

### Единая точка входа по HTTPS

Caddy направляет запросы страниц в Angular для серверного рендеринга, а вызовы API — в ASP.NET Core. Общий адрес позволяет браузеру использовать одну сессию на публичных страницах и в кабинете сотрудников.

### Фоновая доставка сообщений

Модульный монолит работает в двух процессах — API и .NET Worker. По шаблону Transactional Outbox приложение сохраняет сообщения и изменения данных в одной транзакции PostgreSQL. Если RabbitMQ недоступен, сообщения остаются в базе до восстановления связи.

## Скриншоты

<details>
<summary>Посмотреть страницы портала и кабинеты сотрудников</summary>

**Поиск новостей и фильтры**

![Поиск новостей и фильтры](docs/assets/screenshots/news.png)

**Заголовок, краткое описание и обложка статьи**

![Заголовок, краткое описание и обложка статьи](docs/assets/screenshots/article.png)

**Городские объявления**

![Городские объявления](docs/assets/screenshots/classifieds.png)

**Карточка объявления**

![Карточка объявления](docs/assets/screenshots/listing.png)

**Предложения для редакции**

![Предложения для редакции](docs/assets/screenshots/account-suggestions.png)

**Мои объявления**

![Мои объявления](docs/assets/screenshots/account-classifieds.png)

**Черновики и публикации автора**

![Черновики и публикации автора](docs/assets/screenshots/account-articles.png)

**Очередь статей на проверку**

![Очередь статей на проверку](docs/assets/screenshots/staff-reviews.png)

**Управление публикациями**

![Управление публикациями](docs/assets/screenshots/staff-publications.png)

**Проверка объявлений**

![Проверка объявлений](docs/assets/screenshots/staff-classifieds-review.png)

**Рубрики и теги новостей**

![Рубрики и теги новостей](docs/assets/screenshots/staff-taxonomy.png)

</details>

## Быстрый старт

<details>
<summary>Запустить локальный стенд с пятью учётными записями</summary>

Установите Git, Python 3 и [Docker Desktop с Linux-контейнерами и Compose 2.24.4 или новее](docs/guides/local/prerequisites.md). В PowerShell из корня репозитория выполните команду запуска.

```powershell
python scripts/start-stand.py
```

[Скрипт стенда](docs/guides/local/local-review-stand.md) собирает контейнеры, применяет миграции и выводит данные для входа под пятью ролями. Не публикуйте вывод скрипта. [Добавьте локальный HTTPS-сертификат в доверенные](docs/guides/local/local-https-certificate.md) и откройте `https://localhost:8443`.

Чтобы проверить редакционный процесс, войдите под ролью **Author**, создайте статью на странице `/account/articles` и отправьте её на проверку. Войдите под ролью **Editor** и откройте `/staff/reviews`. Скрипт создаёт рубрики и теги. Новости и объявления на скриншотах добавлены отдельно.

</details>

<details>
<summary>Развернуть портал с нуля</summary>

Проверьте [требования](docs/guides/local/prerequisites.md), [настройте локальные учётные данные](docs/guides/local/local-credentials.md), затем [соберите контейнеры, примените миграции и запустите сервисы](docs/guides/local/compose-startup.md). [Добавьте сертификат в доверенные](docs/guides/local/local-https-certificate.md) и [завершите настройку](docs/guides/deployment/first-run-setup.md) на странице `https://localhost:8443/setup`.

</details>

## Документация

| Тема | Материалы на английском |
| --- | --- |
| Продукт | [Сценарии, роли и границы проекта](docs/product.md) |
| Архитектура | [Устройство системы и технические контракты](docs/architecture.md) |
| Эксплуатация и разработка | [Запуск, развёртывание, восстановление и проверки](docs/guides/README.md) |
| Стандарты | [C#](docs/standards/csharp.md) и [UI](docs/standards/ui.md) |
| Этапы разработки | [Планы, результаты приёмки и ограничения](docs/delivery/README.md) |
| История изменений | [Оптимизации, рефакторинг и замеры](docs/history/optimizations.md) |

## Лицензия

[MIT](LICENSE) © 2026 Pikatoise

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
