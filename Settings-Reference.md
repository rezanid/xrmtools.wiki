# Settings reference

Xrm Tools settings are under **Tools > Options > Xrm Tools**. Day-to-day environment management should use the toolbar dropdown; the settings page controls scope and less frequent behavior.

## General settings

| Category | Setting | Default | Effect |
| --- | --- | --- | --- |
| Logging | Logging Level | `Information` | Controls Xrm Tools Output detail. `Trace` also emits generation models and can reduce save performance. |
| Power Platform Environments | Environments | Empty | Alternate, older editor for the environment collection. Prefer toolbar **Manage Environments…**. |
| Power Platform Environments | Current Environment Scope | Visual Studio options | Chooses where the active environment URL is remembered. |
| Power Platform Environments | Current Environment | None | Active environment only when scope is Visual Studio options. Prefer the toolbar selector. |
| Dataverse Solution Projects | Project SDK | `AlbanianXrm.CDSProj.Sdk` | Project format used for newly created `.cdsproj` projects. |
| Dataverse Explorer | Synchronize with Solution Explorer | On | Attempts to select source for assemblies, plugins, and Custom APIs. |
| Dataverse Explorer | Open selected item in preview tab | Off | Opens matched source as a preview document when synchronization is enabled. |
| Plugin Registration | Prompt before deleting removed plugins | On | Confirms stale type deletion during project-level registration. |
| Advanced | Proxy | Empty | Routes Power Platform communications through a proxy after Visual Studio restarts. |

## FetchXML settings

| Setting | Default | Effect |
| --- | --- | --- |
| Enable FetchXML preview | On | Shows the query-result margin. |
| Preview location | On the side | Places preview beside or below the document. |
| Query execution mode | When saved | Executes manually, on save, or whenever the query changes. |
| Run query when document opens | Off | Executes the query when a `.fetch` document opens. |

## Recommended team defaults

- Use a shared solution or project environment scope only for development URLs.
- Keep the removed-plugin prompt enabled.
- Keep logging at `Information` except during diagnosis.
- Use on-save FetchXML execution to avoid repeatedly running incomplete queries while typing.
- Use toolbar **Manage Environments…** for all routine connection changes.

## Next steps

- [Manage environments](Environment-Management)
- [Write FetchXML queries](Writing-FetchXML-Queries)
- [Troubleshooting](Troubleshooting)
