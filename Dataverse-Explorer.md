# Dataverse Explorer

Dataverse Explorer brings frequently used environment metadata into a Visual Studio tool window. Use it to inspect deployed plugin registrations and table metadata without leaving the IDE.

## Open the explorer

Select **Xrm Tools > Dataverse Explorer** or use the **Dataverse Explorer** button in the Xrm Tools toolbar.

The explorer loads data from the environment currently selected in the toolbar. Changing environments refreshes its context automatically; use **Refresh** when server-side metadata changes while the environment remains selected.

## Browse plugin registrations

Expand **Assemblies** to inspect:

- Plugin assemblies and packages.
- Plugin types.
- Processing steps.
- Pre- and post-images.
- Custom APIs.
- Custom API input parameters and output properties.

Selecting a node exposes details in Visual Studio’s Properties window, including version, stage, execution mode, filtering columns, parameter type, and modification time where available.

When synchronization with Solution Explorer is enabled, selecting a deployed assembly, plugin type, or Custom API attempts to select the corresponding project or C# type. The file can optionally open in a preview tab.

## Browse table metadata

Expand **Tables**, then a table, to inspect:

- Columns and their logical/schema names and types.
- One-to-many, many-to-one, and many-to-many relationships.
- Alternate keys.
- Forms.
- System views.

The selected node’s metadata appears in the Properties window.

## Search and filter

Use the tool-window search to find loaded nodes by name or description. The **Updated in last 3 hours** filter helps locate recently changed components.

Search works over loaded tree data. Expand relevant nodes or refresh before assuming a component is absent.

## Configure Solution Explorer synchronization

Under **Tools > Options > Xrm Tools > General > Dataverse Explorer**:

- **Synchronize with Solution Explorer** controls source navigation.
- **Open the selected item in preview tab** controls whether matched files open as preview documents.

<!-- VIDEO PLACEHOLDER
Title: Inspect an environment with Dataverse Explorer
Suggested length: 90–120 seconds
Show: switch environment, inspect an assembly/step/image, jump to its source, inspect a table’s columns and relationships, and use search.
-->

> [!TIP]
> **Video placeholder — Dataverse Explorer tour.** Connect deployed registration details to the matching source and then inspect a table used by that plugin.

## Next steps

- [Register and unregister plugins](Registering-Plugins)
- [IntelliSense and refactorings](IntelliSense-and-Refactorings)
- [Manage environments](Environment-Management)
