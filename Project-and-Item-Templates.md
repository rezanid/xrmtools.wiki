# Project and item templates

Xrm Tools includes Visual Studio templates that create the required project metadata and code-generation settings for common Power Platform tasks.

## Plugin project template

Use the Xrm Tools Power Platform plugin project template when starting a plugin assembly. The project includes:

- Dataverse SDK and Power Apps plugin build packages.
- `XrmTools.Meta.Attributes` as a private development dependency.
- A signed, plugin-compatible project structure.
- A sample plugin with registration attributes.
- Plugin code generation already enabled for the sample file.

After creating the project, select an environment from the Xrm Tools toolbar, edit the sample registration, and save the file to regenerate its code-behind.

## Plugin item template

Add a plugin item when an existing plugin project needs another plugin class. The template demonstrates:

- `[Plugin]` and `[Step]`.
- Generated `Target` access.
- `CreateScope` and common Dataverse dependencies.
- Named organization-service providers.
- Unsecure and secure plugin configuration properties.

Replace the sample message, table, columns, and business logic before registration.

## Custom API item template

The Custom API template creates:

- A plugin class with `[Plugin]` and `[CustomApi]`.
- Nested `[CustomApiRequest]` and `[CustomApiResponse]` types.
- Examples of supported primitive and Dataverse parameter types.
- Generated request/response helper usage.

Use your solution publisher prefix in the API unique name.

## FetchXML item template

Choose **Power Platform FetchXML Query** to create a `.fetch` file with the **XrmTools FetchXML Generator** custom tool. Use **Execute query** or **Ctrl+Shift+E** to preview the current text. Save to generate its C# method.

## Add an item

1. Right-click the target project or folder.
2. Select **Add > New Item…**.
3. Search for `Xrm Tools`, `plugin`, `Custom API`, or `FetchXML`.
4. Choose the template and give the item a meaningful name.

<!-- VIDEO PLACEHOLDER
Title: Create a plugin from an Xrm Tools template
Suggested length: 60–90 seconds
Show: create the project, select an environment, rename and edit the sample plugin, save to generate .g.cs, and build.
-->

> [!TIP]
> **Video placeholder — Create a plugin from a template.** Show the shortest path from New Project to a successful generated build.

## Next steps

- [Write a plugin](Writing-a-Plugin)
- [Write a Custom API](Writing-a-Custom-API)
- [Write FetchXML queries](Writing-FetchXML-Queries)
