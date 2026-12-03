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

Use the tool-window search to find loaded nodes by name or description. The **Updated in last 3 hours** filter helps locate recently changed components.

Browsing search works over loaded tree data. Expand relevant nodes or refresh before assuming a component is absent. In OpenAPI selection mode, search instead filters the discovered APIs and their assembly names. Use its dropdown for Match case and Updated in last 3 hours, or press Ctrl+F to focus the search box.

## Configure Solution Explorer synchronization

Under **Tools > Options > Xrm Tools > General > Dataverse Explorer**:

- **Synchronize with Solution Explorer** controls source navigation.
- **Open the selected item in preview tab** controls whether matched files open as preview documents.

<video controls><source src=".media/screenshots/xrmtools-dataverse-explorer.mp4" type="video/mp4">Your browser does not support the video tag.</video>

## Next steps

- [Register and unregister plugins](Registering-Plugins)
- [IntelliSense and refactorings](IntelliSense-and-Refactorings)
- [Manage environments](Environment-Management)
