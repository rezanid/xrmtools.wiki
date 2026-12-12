# Settings reference

Xrm Tools settings are under **Tools > Options > Xrm Tools**. Day-to-day environment management should use the toolbar dropdown; the settings page controls scope and less frequent behavior.

## General settings

| Category | Setting | Default | Effect |
| --- | --- | --- | --- |
| OpenAPI Generation | Output Format | OpenAPI v3 JSON | Chooses JSON or YAML for specifications generated from Explorer or source. |
| OpenAPI Generation | Specification Version | OpenAPI 3.0.4 (compatibility) | Selects 3.0.4 for older tooling or 3.2.1 for modern schemas and native serialized examples. See [Generate OpenAPI specifications](Generating-OpenAPI-Specifications). |
| OpenAPI Generation | Group APIs by Assembly | On | Adds assembly tags to collection specifications so documentation viewers group operations by assembly. Does not change the selection tree. |
| OpenAPI Generation | HTML Documentation Mode | Embedded specification | Embeds a JSON/YAML snapshot for direct browser opening, or links to the separate specification for HTTP hosting. Applies when the collection toolbar's Generate Scalar HTML documentation toggle is enabled; the toggle starts off for each new session. |
| Logging | Logging Level | `Information` | Controls Xrm Tools Output detail. `Trace` also emits generation models and can reduce save performance. |
| Power Platform Environments | Environments | Empty | Alternate, older editor for the environment collection. Prefer toolbar **Manage Environments…**. |
| Power Platform Environments | Current Environment Scope | Visual Studio options | Chooses where the active selection is remembered. The default uses the current local profile. Solution and project scopes remember the environment URL. |
| Authentication | Use Windows Account Manager (preview) | Off | Uses the Windows account picker for interactive sign-in when available. |
| OData Editor | Preview location | Below | Chooses the default response pane position for newly opened OData documents. |
| Dataverse Solution Projects | Project SDK | `AlbanianXrm.CDSProj.Sdk` | Project format used for newly created `.cdsproj` projects. |
| Dataverse Explorer | Synchronize with Solution Explorer | On | Attempts to select source for assemblies, plugins, and Custom APIs. |
| Dataverse Explorer | Open selected item in preview tab | Off | Opens matched source as a preview document when synchronization is enabled. |
| Plugin Registration | Prompt before deleting removed plugins | On | Confirms stale type deletion during project-level registration. |
| Advanced | Proxy | Empty | Routes Power Platform communications through a proxy after Visual Studio restarts. |

## FetchXML settings

| Setting | Default | Effect |
| --- | --- | --- |
| Enable FetchXML preview | On | Shows the query-result margin. |
| Preview location | On the side | Places preview beside or below the document. Right-click the results pane to move it in the current tab. |
| Query execution mode | When saved | Executes manually, on save, or whenever the query changes. |
| Run query when document opens | Off | Executes the query when a FetchXML document opens. |
| Default page size | 500 | Sets rows per page when the query runs. A query’s explicit `count` takes precedence. |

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
