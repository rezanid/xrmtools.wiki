# Register and unregister plugins

Xrm Tools can reconcile one plugin file or an entire plugin project with the active Dataverse environment.

## Before registering

1. Check the active environment in the Xrm Tools toolbar.
2. Build the project, or let Xrm Tools build it when Visual Studio reports it is out of date.
3. Review `[Plugin]`, `[Step]`, `[Image]`, `[CustomApi]`, and `[Solution]` declarations.
4. Save generated-code-enabled files so committed `.g.cs` output matches the definitions.

## Register plugins from one file

Right-click a plugin C# file and select **Register Plugin(s)**.

Xrm Tools processes the plugin types defined in that file. It can:

- Create or update the plugin assembly.
- Create or update the selected plugin types.
- Create, update, or remove their steps and images to match the attributes.
- Create or update a Custom API and its parameters.

File-level registration is ideal for the edit-save-deploy loop. It does not treat plugin types elsewhere in the project as removed.

## Register the entire project

Right-click the plugin project and select **Register Plugin(s)**.

Project-level registration reconciles the complete compiled assembly. In addition to creating and updating components, it identifies registered plugin types that no longer exist in code—for example after a class is renamed or deleted.

By default, Xrm Tools prompts before deleting those stale registrations. Review the listed plugin types, step counts, and API counts carefully:

- Choose **Delete** to make Dataverse match the compiled project.
- Choose **Cancel** if the removal is accidental or the project is incomplete.

The prompt can be configured under **Tools > Options > Xrm Tools > General > Plugin Registration**. Keeping it enabled is recommended.

> [!IMPORTANT]
> Project registration treats the compiled assembly as the intended complete state. Use file-level registration when working with only part of a legacy or shared registration set.

## Registration consistency

For classical plugin assemblies, Xrm Tools submits the assembly and registration changes as one Dataverse transaction. A failure rolls back the transaction rather than leaving half-applied steps and images.

## Packaged plugins and dependencies

If the plugin project is configured to generate a NuGet package, Xrm Tools can register it as a plugin package. This supports dependent assemblies packaged with the plugin. When a target `[Solution]` is declared, Xrm Tools can use that solution’s publisher prefix for the package name.

Package deployment may require more than one Dataverse transaction because package and assembly operations have different lifecycles.

## Unregister an assembly or package

Right-click the plugin project and select **Unregister from Dataverse**. Xrm Tools asks for confirmation, then removes the matching plugin assembly or plugin package and its registrations from the active environment.

> [!CAUTION]
> Unregistration is destructive. Confirm both the selected project and toolbar environment before continuing.

## Use a specific solution

Without `[Solution]`, new registration components use the environment’s preferred solution behavior. To select an existing unmanaged solution explicitly:

```csharp
[assembly: Solution("contoso_core")]
```

See [Solution-aware plugin registration](Solution-Aware-Plugins).

## Monitor progress

Registration status appears in the Visual Studio status bar and Xrm Tools Output pane. Increase **Logging Level** under **Tools > Options > Xrm Tools > General** when diagnosing failures. Return the level from `Trace` after troubleshooting because trace logging can generate extra model files and affect save performance.

<!-- VIDEO PLACEHOLDER
Title: File registration versus project reconciliation
Suggested length: 90–120 seconds
Show: register one plugin file, then rename a second plugin and run project registration to demonstrate the removed-plugin confirmation dialog.
-->

> [!TIP]
> **Video placeholder — File versus project registration.** Emphasize the safety implications of project-level reconciliation.

## Next steps

- [Write a plugin](Writing-a-Plugin)
- [Write a Custom API](Writing-a-Custom-API)
- [Solution-aware plugin registration](Solution-Aware-Plugins)
- [Troubleshooting registration](Troubleshooting#plugin-registration)
