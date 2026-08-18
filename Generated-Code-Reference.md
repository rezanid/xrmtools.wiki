# Generated code reference

This page summarizes members produced by the default Xrm Tools Scriban templates. Customized templates can add, remove, rename, or change any of these members; the generated `.g.cs` file is always the definitive reference for a project.

## Plugin code-behind

Depending on the plugin definition, generated partial classes can contain:

| Member | Purpose |
| --- | --- |
| `CreateScope(IServiceProvider)` | Creates and populates the per-execution dependency scope. |
| `Require<T>()` / `Require<T>(name)` | Retrieves a required scoped dependency. |
| `TryGet<T>(...)` | Attempts to retrieve a scoped dependency. |
| `Set<T>(...)` | Stores an instance in the current scope. |
| `SetAndTrack<T>(...)` | Stores a disposable instance and disposes it with the scope. |
| `Target` | Typed primary message input when the step metadata exposes a target. |
| Step input properties | Typed values from `IPluginExecutionContext.InputParameters` for supported messages. |
| Image properties | Typed entities from `PreEntityImages` or `PostEntityImages`. |
| `GetRequest` | Converts Custom API inputs into the nested request type. |
| `SetResponse` | Writes the nested response type into output parameters. |
| Entity conversion helpers | Convert generic `Entity` and `EntityCollection` values into generated types. |

The template avoids generating several helpers when a compatible method is already inherited from a base class.

## Step-specific entity types

Typed targets and images include only the columns required by the registration and message metadata. Their generated classes can include:

- Dataverse entity logical-name metadata.
- Logical-name constants and field maps.
- Typed column properties.
- Lookup target metadata.
- Option-set enums.

This narrow type is local to the plugin code-behind. It is separate from project-wide early-bound entities generated from `[Entity]`.

## Custom API conversion

`GetRequest` validates required parameters and maps supported Dataverse values to the nested C# request type. `SetResponse` maps C# values back to output parameters. Early-bound `Entity` subclasses and supported collections are converted without requiring the caller to work with untyped property bags.

## FetchXML output

The default `FetchXml.sbncs` template creates an internal static partial `FetchQueries` class:

```csharp
EntityCollection results = service.QueryActiveContacts();
```

For a query named `ActiveContacts.fetch`, the default method name is `QueryActiveContacts`. Queries without parameters also expose the raw FetchXML as a constant. Parameterized queries receive string method parameters, including default values supplied for preview.

## Early-bound entity output

The default entity template can generate:

- `Entity`-derived classes with logical-name metadata.
- Constructors expected by Dataverse proxy types.
- Typed column properties and field constants.
- Local or shared option-set enums.
- Relationship and context members when available and enabled.
- A generated organization context when requested.

## File lifecycle

- Generation runs when the input’s Visual Studio custom tool runs, normally on save.
- `.g.cs` files are ordinary source files included in the project.
- Normal builds do not contact Dataverse or regenerate them.
- Commit them when builds must work without Xrm Tools installed.
- Never place hand-written code in a `.g.cs` file.

## Next steps

- [Plugin code generation](Plugin-Code-Generation)
- [Generate typed entities](Typed-Entities)
- [Write FetchXML queries](Writing-FetchXML-Queries)
- [Customize code-generation templates](Customizing-Code-Generation-Templates)
