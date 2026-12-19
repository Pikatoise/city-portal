# CityPortal

CityPortal is a portfolio and learning project for professional .NET backend development.

## Sources of Truth

Use the [documentation index](README.md#documentation) to find project references. Read [product requirements](docs/product.md) for behavior, scope, permissions, and lifecycles. Read [architecture](docs/architecture.md) for technical decisions. Follow the [operating guides](docs/guides/README.md) for startup, verification, deployment, and recovery. Use the [C# coding standards](docs/standards/csharp.md) and [.editorconfig](.editorconfig) for C# work, and the [UI standards](docs/standards/ui.md) for interface work.

## Stage Workflow

1. Before working on a stage, open its specification from the [delivery order](docs/delivery/README.md#delivery-order). Specify the current stage's goal, scope, tools, implementation order, workflows, permissions, contracts, acceptance criteria, open decisions, and status.
2. The owner defines scenarios and key decisions. Agree on the workflow and acceptance criteria before coding. Resolve open decisions and obtain owner approval for new business rules and features before implementing them.
3. Implement the agreed behavior. In the learning review, trace the data flow, explain decisions, and walk through a failure or changed requirement. Include security, tests, observability, and deployment checks as relevant. Complete and review each workflow before moving to the next module. Record progress and verification in the stage specification and track work in GitHub Issues and Projects.
4. In the same session as a requirement, contract, or technical decision changes, update every affected specification. Update [product requirements](docs/product.md) for product changes, [architecture](docs/architecture.md) for technical decisions, and the [delivery index](docs/delivery/README.md) for changes to the stage order.
5. Close the stage after its acceptance criteria pass and the owner reviews the result. Record the review outcome and remaining limitations, and update GitHub Issues and Projects.
6. Immediately after closing a numbered stage, start a new agent session to review all of `docs/` without waiting for a request. Fix stale and conflicting text, consolidate duplicate rules in their owning documents, and move reusable procedures to the development guides. Preserve approved requirements, acceptance evidence, and limitations. Verify local links and anchors before specifying the next stage.

## Optimization and Refactoring

Read the [optimization history](docs/history/optimizations.md) before revisiting an optimization or refactor. In the same session as implementation, record its date, scope, reason, change, and verification there. Include before-and-after measurements and their conditions when measured. Keep current contracts and procedures in their owning documents and link to the log for history and evidence.

## Workspace Cleanup

Before finishing, stop task-owned processes and remove temporary files, test fixtures, disposable databases, broker vhosts, and object buckets. Keep diagnostic artifacts while investigating an unresolved failure. Preserve active stand data, credentials, required SDKs, and dependencies.

Record durable verification results in the existing project documentation, then remove completed task specs from `docs/temp_tasks/`.

## Communication

Respond to the owner in Russian, briefly and directly. Write code, comments, and documentation in English.
