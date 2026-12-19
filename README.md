# CityPortal

CityPortal is a .NET backend portfolio project for a city news site and
classifieds. It covers the full workflow from resident submissions and
editorial review to publication and moderation.

## Features

- Public news, search, classifieds, and article comments.
- Resident accounts, story suggestions, and listing management.
- Editorial and moderation workspaces with decision history and notifications.
- Optional Telegram announcements, OpenAI drafting, weather, RSS, and authenticated MCP news access.

## Tech Stack

ASP.NET Core and a .NET worker run as separate processes in a modular
monolith. Angular renders public pages on the server. PostgreSQL stores
application data, RabbitMQ carries background messages, and Docker Compose
runs the stack.

## Getting Started

Install the [required tools](docs/guides/local/prerequisites.md) and
[configure local credentials](docs/guides/local/local-credentials.md). Then
[build, migrate, and start the stack](docs/guides/local/compose-startup.md),
[trust the local HTTPS certificate](docs/guides/local/local-https-certificate.md),
and [complete first-run setup](docs/guides/deployment/first-run-setup.md).

## Documentation

| Topic | Where to look |
| --- | --- |
| Product | [Behavior, roles, and scope](docs/product.md) |
| Architecture | [System design and technical contracts](docs/architecture.md) |
| Operations and development | [Local startup, deployment, recovery, and verification](docs/guides/README.md) |
| Standards | [C#](docs/standards/csharp.md) and [UI](docs/standards/ui.md) |
| Delivery | [Stage plans, acceptance records, and remaining limitations](docs/delivery/README.md) |
| Engineering history | [Optimizations, refactors, and measurements](docs/history/optimizations.md) |

## License

[MIT](LICENSE).
