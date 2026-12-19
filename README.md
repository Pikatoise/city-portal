<p align="center"><strong>English</strong> | <a href="README.ru.md">Русский</a></p>

<h1 align="center">CityPortal</h1>
<p align="center">A local newsroom and classifieds board where residents can pitch stories and post listings.</p>

<p align="center">
  <a href="https://github.com/Pikatoise/city-portal/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Pikatoise/city-portal/ci.yml?style=flat-square&amp;label=CI" alt="CI status"></a>
  <a href="https://github.com/Pikatoise/city-portal/releases"><img src="https://img.shields.io/github/v/release/Pikatoise/city-portal?style=flat-square" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square" alt="MIT license"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/.NET-10-512BD4?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/Angular-22-DD0031?style=flat-square" alt="Angular 22">
</p>
<p align="center"><a href="#features">Features</a> · <a href="#screenshots">Screenshots</a> · <a href="#getting-started">Getting Started</a> · <a href="#documentation">Documentation</a></p>

![CityPortal home page with the latest local stories](docs/assets/preview.png)

## Overview

CityPortal is a .NET backend portfolio project set in a fictional city. Each installation serves one city. Residents can suggest a story, an author can turn it into an article, and an editor can send it back for changes or approve it for publication.

## Features

| Who | What they can do |
| --- | --- |
| Visitors | Search news by Russian word forms, filter by category, tag or date, browse classifieds, comment and report content without signing in. |
| Residents | Submit story ideas, manage listings and track decisions through notifications. |
| Authors and editors | Draft articles, review revisions, publish stories and curate the home page. |
| Moderators and administrators | Review reports, inspect decision history and manage accounts according to their permissions. |

The portal also offers RSS and authenticated MCP access to news. Optional integrations provide weather, Telegram announcements and OpenAI-assisted drafts for those announcements.

## Tech Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs,dotnet,postgres,rabbitmq,angular,ts,docker&amp;perline=4&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet,postgres,rabbitmq,angular,ts,docker&amp;perline=4&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,postgres,rabbitmq,angular,ts,docker&amp;perline=4&amp;theme=light" alt="C#, .NET, PostgreSQL, RabbitMQ, Angular, TypeScript, Docker">
</picture>

## Technical Highlights

### One HTTPS origin

Caddy routes page requests to Angular for server-side rendering and API calls to ASP.NET Core. Both share a single origin, so the browser can use the same session across public pages and staff tools.

### Background delivery

The modular monolith runs as an API and a separate .NET Worker. A transactional outbox stores pending messages alongside business changes in PostgreSQL. If RabbitMQ is unavailable, committed messages remain available for delivery after recovery.

## Screenshots

<details>
<summary>Explore the portal and staff workspaces</summary>

**News search and filters**

![News search and filters](docs/assets/screenshots/news.png)

**Article headline, summary and cover**

![Article headline, summary and cover](docs/assets/screenshots/article.png)

**Local classifieds**

![Local classifieds](docs/assets/screenshots/classifieds.png)

**Listing details**

![Listing details](docs/assets/screenshots/listing.png)

**Story suggestions**

![Story suggestions](docs/assets/screenshots/account-suggestions.png)

**My listings**

![My listings](docs/assets/screenshots/account-classifieds.png)

**Author’s drafts and publications**

![Author’s drafts and publications](docs/assets/screenshots/account-articles.png)

**Editorial review queue**

![Editorial review queue](docs/assets/screenshots/staff-reviews.png)

**Publication management**

![Publication management](docs/assets/screenshots/staff-publications.png)

**Listing review**

![Listing review](docs/assets/screenshots/staff-classifieds-review.png)

**News categories and tags**

![News categories and tags](docs/assets/screenshots/staff-taxonomy.png)

</details>

## Getting Started

<details>
<summary>Run the local demo with five accounts</summary>

Install Git, Python 3 and [Docker Desktop with Linux containers and Compose 2.24.4 or later](docs/guides/local/prerequisites.md). In PowerShell, run the following from the repository root.

```powershell
python scripts/start-stand.py
```

The [demo launcher](docs/guides/local/local-review-stand.md) builds the containers, applies migrations and prints credentials for five roles. Keep this output private. [Trust the local HTTPS certificate](docs/guides/local/local-https-certificate.md), then open `https://localhost:8443`.

To try the editorial workflow, sign in as **Author** at `/account/articles`, create an article and submit it. Switch to **Editor** and open `/staff/reviews`. The demo seeds categories and tags. The sample stories and listings in the screenshots were added separately.

</details>

<details>
<summary>Set up a fresh installation</summary>

Follow the [prerequisites](docs/guides/local/prerequisites.md), [configure local credentials](docs/guides/local/local-credentials.md), then [build, migrate and start the stack](docs/guides/local/compose-startup.md). [Trust the local certificate](docs/guides/local/local-https-certificate.md) and [complete first-run setup](docs/guides/deployment/first-run-setup.md) at `https://localhost:8443/setup`.

</details>

## Documentation

| Topic | Where to look |
| --- | --- |
| Product | [Behavior, roles and scope](docs/product.md) |
| Architecture | [System design and technical contracts](docs/architecture.md) |
| Operations and development | [Startup, deployment, recovery and verification](docs/guides/README.md) |
| Standards | [C#](docs/standards/csharp.md) and [UI](docs/standards/ui.md) |
| Delivery | [Stage plans, acceptance records and limitations](docs/delivery/README.md) |
| Engineering history | [Optimizations, refactors and measurements](docs/history/optimizations.md) |

## License

[MIT](LICENSE) © 2026 Pikatoise

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
