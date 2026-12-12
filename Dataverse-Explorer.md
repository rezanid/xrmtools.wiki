# Dataverse Explorer

Dataverse Explorer brings frequently used environment metadata into a Visual Studio tool window. Use it to inspect deployed plugin registrations and table metadata without leaving the IDE.

## Open the explorer

Select **Xrm Tools > Dataverse Explorer** or use the **Dataverse Explorer** button in the Xrm Tools toolbar.

The explorer loads data from the environment currently selected in the toolbar. Changing environments refreshes its context automatically; use **Refresh** when server-side metadata changes while the environment remains selected.

## Browse plugin registrations

Expand **Plugin Packages** to browse assemblies inside packages, or **Plugin Assemblies** to browse standalone assemblies. Continue expanding nodes to inspect:

- Plugin types.
- Processing steps.
- Pre- and post-images.
- Custom APIs.
- Custom API input parameters and output properties.

Selecting a node exposes details in Visual Studio’s Properties window, including version, stage, execution mode, filtering columns, parameter type, and modification time where available.

When synchronization with Solution Explorer is enabled, selecting a deployed assembly, plugin type, or Custom API attempts to select the corresponding project or C# type. The file can optionally open in a preview tab.

## Generate Custom API specifications

Right-click a Custom API and select **Generate OpenAPI specification**. Xrm Tools reads its deployed definition and enriches it with matching source from the open solution when available. The JSON or YAML result opens as an unsaved document.

To generate one contract for several APIs, right-click **Plugin Packages**, **Plugin Assemblies**, a package, or an assembly and choose **Generate OpenAPI specification…**. Search and check APIs in selection mode, then use the toolbar's **Generate** action. **Select matching items**, **Clear selection**, and assembly checkboxes help with larger selections. Checked APIs remain selected when hidden by a filter.

Enable the Web-icon **Generate Scalar HTML documentation** toggle to also produce an HTML page. It starts off for every new selection session. Embedded HTML is the default and can be opened directly after saving; linked HTML reads a separate specification and requires HTTP hosting.

**Cancel** or Escape returns to browsing and restores its search. Selection discovery reads the chosen scope independently of which browsing nodes are expanded.

See [Generate OpenAPI specifications](Generating-OpenAPI-Specifications) for selection controls, settings, HTML modes, source generation, and function serialization.

## Browse table metadata

Expand **Tables**, then a table, to inspect:

- Columns and their logical/schema names and types.
- One-to-many, many-to-one, and many-to-many relationships.
- Alternate keys.
- Forms.
- System views.

The selected node’s metadata appears in the Properties window.

## Search and filter

Press **Ctrl+F** to focus the Explorer search box. Plain text matches the name or description of loaded nodes. The search dropdown also offers **Match case** and **Updated in last 3 hours**.

Use qualifiers to search by component type or keep a matching table or package available for browsing.

| Search | Results |
| --- | --- |
| `table: Question` or `entity: ber_question` | Matching tables and their children. Expand a table to browse its full column list. |
| `column: Created On` or `field: createdon` | Matching columns in tables whose metadata is already loaded. Their parent tables stay visible. |
| `table: Question column: Created On` | Matching columns within the matching tables. |
| `pluginpackage: Questionnaire` | Matching packages and their children. Expand a package to browse its assemblies. |
| `pluginassembly: Plugins` | Matching standalone assemblies and matching assemblies in packages you have already expanded. |
| `pluginpackage: Questionnaire pluginassembly: Plugins` | Matching assemblies within the matching packages. |

Table and column qualifiers match display and logical names. Use quotes for a multiword name if you want to separate it from other search text, for example `table:"Question Templates"`. To search columns in a table you have not opened yet, find and expand the table first. Clearing the search keeps the current result selected and scrolls it into view.

In OpenAPI selection mode, search filters the discovered APIs and their assembly names. See [Generate OpenAPI specifications](Generating-OpenAPI-Specifications) for that workflow.

## Build OData requests

Right-click a table and choose **Generate OData request**, or drag a table, column, relationship, or alternate key into a `.odata` file. See [Build requests from Dataverse Explorer](OData-Editor#build-requests-from-dataverse-explorer) for drop locations and examples.

## Build FetchXML queries

Right-click a table and choose **Generate FetchXML query** to get a starter query. Drop a column onto its table in the editor to select it, or onto a filter to add a condition. Drop a related table onto an entity to add a link. If several relationships are available, choose one from the menu. See [Build queries from Dataverse Explorer](Writing-FetchXML-Queries#build-queries-from-dataverse-explorer).

## Configure Solution Explorer synchronization

Under **Tools > Options > Xrm Tools > General > Dataverse Explorer**:

- **Synchronize with Solution Explorer** controls source navigation.
- **Open the selected item in preview tab** controls whether matched files open as preview documents.

<video controls><source src=".media/screenshots/xrmtools-dataverse-explorer.mp4" type="video/mp4">Your browser does not support the video tag.</video>

## Next steps

- [Register and unregister plugins](Registering-Plugins)
- [IntelliSense and refactorings](IntelliSense-and-Refactorings)
- [Manage environments](Environment-Management)
