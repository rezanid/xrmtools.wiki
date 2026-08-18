# Getting started

This guide installs Xrm Tools, connects Visual Studio to a development environment, and prepares a C# project for Xrm Tools metadata.

## Prerequisites

- Visual Studio 2022 version 17.14 or later.
- A Dataverse development environment and permission to read metadata.
- A C# plugin project that references the Microsoft Dataverse SDK, or permission to create one from the Xrm Tools project template.

> [!WARNING]
> Select a development environment. Xrm Tools can register and remove Dataverse components, so it should not be pointed casually at production.

## 1. Install the extension

1. In Visual Studio, select **Extensions > Manage Extensions**.
2. Search for **Xrm Tools**.
3. Install the extension and restart Visual Studio when prompted.

![Xrm Tools in Manage Extensions](./.media/screenshots/xrmtools-extensions.png)

After the first solution opens, Visual Studio displays the **Xrm Tools** toolbar. If it is hidden, right-click the toolbar area and enable **Xrm Tools**.

## 2. Add an environment from the toolbar

The toolbar is the recommended way to manage environments.

1. Open the environment dropdown in the **Xrm Tools** toolbar.
2. Select **Manage Environments…**.
3. Add an environment.
4. Give it a recognizable name, such as `Contoso Development`.
5. Enter the environment URL as the connection string, for example:

   ```text
   https://contoso-dev.crm4.dynamics.com
   ```

6. Test or save the connection, the environment will be marked as active as it's your only environment at this point.

Xrm Tools uses Microsoft authentication and prompts you to sign in when interaction is required.

<video controls><source src="path/to/video.mp4" type="video/mp4">Your browser does not support the video tag.</video>

<!-- VIDEO PLACEHOLDER
Title: Add and select a Dataverse environment
Suggested length: 60–90 seconds
Show: reveal the Xrm Tools toolbar, choose Manage Environments, add a URL-only connection, test it, save it, and switch to it from the dropdown.
-->

> [!TIP]
> **Video placeholder — Add and select an environment.** Show the toolbar-first workflow from an empty environment list through a successful switch.

The older **Tools > Options > Xrm Tools > General** page also exposes the environment collection. It remains available, but the toolbar dropdown and **Manage Environments…** provide the primary workflow.

For multiple environments, connection-string options, and storage scopes, see [Manage environments](Environment-Management) and [Connection strings](Connection-Strings).

## 3. Prepare a project

Choose one of these paths.

### Create a new plugin project

Use the Xrm Tools Power Platform plugin project template. It creates a project with the required SDK packages, the Xrm Tools attribute package, and a generated-code-enabled sample plugin.

See [Project and item templates](Project-and-Item-Templates).

### Add Xrm Tools to an existing project

Install the NuGet package:

```text
XrmTools.Meta.Attributes
```

Use `PrivateAssets="all"` so it remains a development dependency. The package supplies attributes, dependency-scope support, analyzers, and FetchXML schema assets through source generation and build assets.

```xml
<PackageReference Include="XrmTools.Meta.Attributes" Version="1.2.0">
  <PrivateAssets>all</PrivateAssets>
  <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
</PackageReference>
```

The exact current version can be selected through NuGet rather than copied from this example.

## 4. Confirm the setup

Create a C# file and enter:

```csharp
using XrmTools.Meta.Attributes;

[Plugin]
```

The attribute should resolve. With an active environment, typing a `[Step("` argument should offer Dataverse message names.

If the attributes do not resolve, restore and rebuild the project. If metadata completion is empty, verify the environment in the toolbar and review [Troubleshooting](Troubleshooting).

## Next steps

- [Write a plugin](Writing-a-Plugin)
- [How Xrm Tools works](How-Xrm-Tools-Works)
- [Manage environments](Environment-Management)
- [Project and item templates](Project-and-Item-Templates)
