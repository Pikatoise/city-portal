# Delivery

All six planned stages have been accepted by the owner. Each stage record documents its scope, decisions, acceptance criteria, verification, and remaining limitations.

## Delivery order

| Stage | Scope | Owner acceptance |
| --- | --- | --- |
| [1](stage-1.md) | Accounts, roles, Email, installation and the Identity/Notifications foundation. | 2026-11-13 |
| [2](stage-2.md) | News, Media, editorial history, public SSR and basic search. | 2026-11-17 |
| [3](stage-3.md) | Citizen suggestions, assignment, article conversion and expiry. | 2026-11-19 |
| [4](stage-4.md) | Classifieds, moderation, reports, blocking and lifecycle management. | 2026-11-25 |
| [5](stage-5.md) | Comments and moderation. | 2026-11-26 |
| [6](stage-6.md) | Telegram, weather, RSS, MCP and AI integrations. | 2026-11-27 |

Each stage includes its relevant workspaces, notifications and audit history.
See the [stage workflow](../../AGENTS.md#stage-workflow) for planning, owner review, and GitHub tracking. The [Stage 6 acceptance record](stage-6.md#owner-acceptance-and-limitations) lists the outstanding live-provider checks.

## CityPortal 1.0.0

On 2026-12-20 (Yekaterinburg), [CI on 84f624b](https://github.com/Pikatoise/city-portal/actions/runs/50537282399) passed all three jobs. The release includes the six accepted stages above.

- All 242 backend tests and 115 frontend tests passed. Formatting, production builds, generated client verification and live OpenAPI comparison passed.
- Compose built the images, applied migrations and verified API and Worker readiness, HTTPS, first-run setup and accounts through SMTP. A local disposable stack also passed password recovery, profile edits, session revocation and logout.
- After updating .NET, Angular and transitive dependencies, npm audit and the NuGet vulnerability check including transitive packages reported no known vulnerable packages at verification time.

Use the [installation guides](../guides/README.md#installation-and-deployment) for deployment. The optional live-provider checks listed in the Stage 6 acceptance record remain unverified.
