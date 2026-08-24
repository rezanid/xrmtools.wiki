# Write a plugin

With Xrm Tools, the C# source describes both plugin behavior and its Dataverse registration. The `[Plugin]`, `[Step]`, and `[Image]` attributes become the source of truth for registration.

## Before you begin

- Complete [Getting started](Getting-started).
- Select the intended development environment in the Xrm Tools toolbar.
- Install `XrmTools.Meta.Attributes` in the plugin project.
- Reference `Microsoft.Xrm.Sdk` and implement `IPlugin`, directly or through a base class.

## 1. Define the plugin and step

Create a partial class and place `[Plugin]` before its step attributes:

```csharp
using Microsoft.Xrm.Sdk;
using System;
using XrmTools.Meta.Attributes;

[Plugin(Description = "Normalizes a contact name before update.")]
[Step(
    "Update",
    "contact",
    "firstname,lastname",
    Stages.PreOperation,
    ExecutionMode.Synchronous)]
public partial class NormalizeContactName : IPlugin
{
    public void Execute(IServiceProvider serviceProvider)
    {
        // Business logic is added after code generation is enabled.
    }
}
```

The step runs synchronously in `PreOperation` when `firstname` or `lastname` is included in an update to a contact.

As you type, Xrm Tools completion suggests valid messages, tables, and columns from the active environment.

> [!IMPORTANT]
> Attribute order is meaningful. `[Plugin]` comes first. Each `[Image]` belongs to the closest preceding `[Step]`.

## 2. Add images when required

Place image attributes immediately after their step:

```csharp
[Plugin]
[Step(
    "Update",
    "contact",
    "firstname,lastname",
    Stages.PreOperation,
    ExecutionMode.Synchronous)]
[Image(ImageTypes.PreImage, "firstname,lastname")]
public partial class NormalizeContactName : IPlugin
{
    // ...
}
```

Specify only the columns the plugin needs. This makes the registration intent clear and avoids unnecessary image data.

Multiple steps and images can be declared on the same plugin. Keep each image directly after the step it belongs to:

```csharp
[Plugin]
[Step("Create", "account", Stages.PreOperation, ExecutionMode.Synchronous)]
[Step("Update", "account", "name", Stages.PreOperation, ExecutionMode.Synchronous)]
[Image(ImageTypes.PreImage, "name")]
public partial class ValidateAccountName : IPlugin
{
    // ...
}
```

## 3. Enable code generation

Right-click the plugin file and select **Plugin code generation**. Save the file to create its nested `.g.cs` code-behind.

The default template can generate:

- A typed `Target` for supported step inputs.
- Typed pre- and post-image properties.
- `CreateScope` and dependency-resolution methods.
- Step-specific input properties for supported messages.

See [Plugin code generation](Plugin-Code-Generation) for details.

## 4. Implement the business logic

After generation, use generated members inside a dependency scope:

```csharp
public void Execute(IServiceProvider serviceProvider)
{
    using (CreateScope(serviceProvider))
    {
        var fullName = $"{Target.FirstName} {Target.LastName}".Trim();
        Target.Description = $"Normalized name: {fullName}";
    }
}
```

You can continue to read `IPluginExecutionContext` manually if you prefer. Code generation and dependency injection are opt-in productivity features, not a required runtime framework.

## 5. Register the plugin

Right-click either:

- The plugin file to register plugin types defined in that file.
- The project to reconcile every plugin type in the assembly.

Select **Register Plugin(s)**. Xrm Tools builds when needed, compares the attributes with Dataverse, and creates or updates the assembly, types, steps, and images.

See [Register and unregister plugins](Registering-Plugins) before using project-level reconciliation on an existing assembly.

<!-- VIDEO PLACEHOLDER
Title: Define, generate, and register a plugin
Suggested length: 90–150 seconds
Show: use completion to choose Update/contact/columns, enable code generation, implement logic with Target, register the file, and inspect Output.
-->

> [!TIP]
> **Video placeholder — Build a plugin end to end.** Show metadata completion, generated `Target`, and file-level registration in one short flow.

## Put registrations in a solution

Add a solution attribute at assembly level:

```csharp
using XrmTools.Meta.Attributes;

[assembly: Solution("contoso_core")]
```

Completion suggests unmanaged solutions from the active environment. See [Solution-aware plugin registration](Solution-Aware-Plugins).

## Next steps

- [Plugin code generation](Plugin-Code-Generation)
- [Dependency injection](Dependency-Injection)
- [Register and unregister plugins](Registering-Plugins)
- [Registration attributes](Registration-Attributes)
- [Use plugin base classes](Using-Base-Classes-for-Plugins)
