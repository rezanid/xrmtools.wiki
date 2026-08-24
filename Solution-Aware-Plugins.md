# Solution-aware plugin registration

Use `[Solution]` to place plugin registration components in a specific existing Dataverse solution instead of relying on the environment’s preferred solution.

## Assign an assembly to a solution

Add an assembly-level attribute to `AssemblyInfo.cs` or another C# file:

```csharp
using XrmTools.Meta.Attributes;

[assembly: Solution("contoso_core")]
```

The value is the solution’s unique name, not its display name. As you type, Xrm Tools suggests solutions from the active environment.

The solution must already exist in that environment.

## Assign one plugin type

`[Solution]` can also be applied to a plugin class when a type requires a different target from the assembly default:

```csharp
[Plugin]
[Solution("contoso_specialized")]
[Step("Create", "account", Stages.PostOperation, ExecutionMode.Asynchronous)]
public partial class AccountProvisioning : IPlugin
{
    // ...
}
```

Use an assembly-level default for most projects and type-level overrides sparingly.

## Deployment guidance

- Keep registrations in an unmanaged solution in the development environment.
- Export managed or unmanaged artifacts through your established ALM process.
- Check the active environment before registration; solution unique names may differ or be absent elsewhere.
- Treat `[Solution]` as registration placement metadata, not a replacement for solution export and import.

<!-- VIDEO PLACEHOLDER
Title: Put plugin registrations in a Dataverse solution
Suggested length: 45–60 seconds
Show: use IntelliSense for the solution unique name, register the project, and locate the assembly and step in the solution.
-->

> [!TIP]
> **Video placeholder — Register into a solution.** Show the assembly-level attribute and the resulting solution components.

## Next steps

- [Register and unregister plugins](Registering-Plugins)
- [Dataverse solution projects](Dataverse-Solution-Projects)
- [Registration attributes](Registration-Attributes)
