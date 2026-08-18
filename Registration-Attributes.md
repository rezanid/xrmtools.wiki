# Registration attribute reference

The `XrmTools.Meta.Attributes` package source-generates these attributes into the consuming project. Xrm Tools reads them in Visual Studio; they do not execute registration logic inside the deployed plugin.

## Attribute order

For a standard plugin:

```csharp
[Plugin]
[Step(/* first step */)]
[Image(/* belongs to first step */)]
[Step(/* second step */)]
[Image(/* belongs to second step */)]
public partial class MyPlugin : IPlugin
{
}
```

For a Custom API:

```csharp
[Plugin]
[CustomApi("publisher_UniqueName")]
public partial class MyApi : IPlugin
{
}
```

The analyzers validate important combinations and ordering rules.

## `[Plugin]`

Marks a class as a plugin type.

| Property | Default | Purpose |
| --- | --- | --- |
| `Id` | Empty | Existing Dataverse component ID when an explicit identity is required. |
| `Name` | Inferred | Registered plugin type name. |
| `FriendlyName` | Empty | Optional friendly name. |
| `Description` | Empty | Registration description. |
| `WorkflowActivityGroupName` | Empty | Workflow activity grouping metadata. |

`[Plugin]` allows one instance per class and can be inherited.

## `[PluginAssembly]`

Optionally controls assembly registration metadata. Apply it at assembly level.

| Property | Default | Purpose |
| --- | --- | --- |
| `Id` | Empty | Existing component ID when explicitly supplied. |
| `SourceType` | `Database` | Plugin assembly source type. |
| `IsolationMode` | `Sandbox` | Dataverse isolation mode. |

The default sandbox/database values suit normal online Dataverse plugins.

## `[Step]`

Declares an SDK message processing step. It is repeatable and belongs after `[Plugin]`.

Constructor forms:

```csharp
[Step(messageName, stage, mode)]
[Step(messageName, primaryEntityName, stage, mode)]
[Step(messageName, primaryEntityName, filteringAttributes, stage, mode)]
```

| Property | Default | Purpose |
| --- | --- | --- |
| `MessageName` | Constructor value | Dataverse message name. |
| `PrimaryEntityName` | Empty | Logical table name; empty for messages without a primary table. |
| `FilteringAttributes` | Empty | Comma-separated logical column names. |
| `Stage` | Constructor value | `PreValidation`, `PreOperation`, `MainOperation`, or `PostOperation`. |
| `Mode` | Constructor value | `Synchronous` or `Asynchronous`. |
| `ExecutionOrder` | `1` | Rank among steps at the same stage. |
| `ImpersonatingUserFullname` | Empty | User whose context the step uses. |
| `SupportedDeployment` | `Server` | `Server`, `Client`, or `Both`. |
| `State` | Unspecified | Active or inactive step state. |
| `Name` | Inferred | Registered step name. |
| `Description` | Empty | Registration description. |
| `Configuration` | Empty | Unsecure step configuration. |
| `CanBeBypassed` | `false` | Whether callers can request bypass when authorized. |
| `AsyncAutoDelete` | `false` | Automatically deletes completed asynchronous system jobs. |
| `Id` | Empty | Existing component ID when explicitly supplied. |

Asynchronous execution is valid only for `PostOperation`. `XrmTools006` reports asynchronous pre-validation or pre-operation steps.

## `[Image]`

Declares an image for the nearest preceding `[Step]`.

```csharp
[Image(ImageTypes.PreImage, "name,accountnumber")]
```

| Property | Default | Purpose |
| --- | --- | --- |
| `ImageType` | Constructor value | `PreImage`, `PostImage`, or `Both`. |
| `Attributes` | Empty | Comma-separated logical column names. |
| `Name` | Image type | Registered image name. |
| `EntityAlias` | Image type | Key used in the execution context image collection. |
| `MessagePropertyName` | Empty | Request property associated with the image, commonly `Target`. |
| `Description` | Empty | Registration description. |
| `Id` | Empty | Existing component ID when explicitly supplied. |

## `[CustomApi]`

Declares a Dataverse Custom API implemented by the plugin.

```csharp
[CustomApi(
    "contoso_CalculateQuote",
    DisplayName = "Calculate quote",
    BindingType = BindingTypes.Global)]
```

| Property | Default | Purpose |
| --- | --- | --- |
| `UniqueName` | Required | Publisher-prefixed API name used by callers. |
| `DisplayName` | Empty | Localized-friendly display text used at registration. |
| `Name` | Empty | Component name. |
| `Description` | Empty | API description. |
| `StepType` | `None` | `None`, `AsyncOnly`, or `SyncAndAsync` custom processing steps. |
| `BindingType` | `Global` | `Global`, `Entity`, or `EntityCollection`. |
| `BoundEntityLogicalName` | Empty | Logical table name for a bound API. |
| `ExecutePrivilegeName` | Empty | Optional privilege required to execute. |
| `IsFunction` | `false` | Registers a function rather than an action. |
| `IsPrivate` | `false` | Hides the API from public service metadata. |

## `[CustomApiRequest]` and `[CustomApiResponse]`

Apply each to at most one public nested class inside the Custom API plugin. Public properties become Dataverse request parameters or response properties.

```csharp
[CustomApiRequest]
public class Request
{
    public EntityReference Target { get; set; } = null!;
    public string? Comment { get; set; }
}

[CustomApiResponse]
public class Response
{
    public string Result { get; set; } = string.Empty;
}
```

For request types, nullable annotations help Xrm Tools determine optionality.

## `[CustomApiRequestParameter]`

Overrides metadata for one request property.

| Property | Default | Purpose |
| --- | --- | --- |
| `UniqueName` | Inferred | Name used by API callers. |
| `DisplayName` | Empty | Display name. |
| `Description` | Empty | Parameter description. |
| `IsOptional` | `true` | Whether callers may omit the parameter. |
| `LogicalEntityName` | Empty | Restricts an entity-like parameter to a table logical name. |

## `[CustomApiResponseProperty]`

Overrides `UniqueName`, `DisplayName`, `Description`, or `LogicalEntityName` for one response property.

## `[Solution]`

Selects an existing Dataverse solution by unique name. Apply it to the assembly or an individual plugin class.

```csharp
[assembly: Solution("contoso_core")]
```

Optional properties are `FriendlyName` and `Description`.

## Dependency attributes

| Attribute | Target | Purpose |
| --- | --- | --- |
| `[Dependency]` | Property, field, or constructor parameter | Marks a required generated dependency; optional `Name` selects a named instance. |
| `[DependencyProvider]` | Property | Supplies an instance using custom creation logic; an optional constructor name identifies a named instance. |
| `[DependencyConstructor]` | Constructor | Selects the constructor used for generated dependency creation. |

See [Dependency injection](Dependency-Injection).

## Entity code-generation attributes

| Attribute | Purpose |
| --- | --- |
| `[Entity]` | Selects a Dataverse table, optional columns, and optional generated base type. |
| `[CodeGenReplacePrefixes]` | Removes or replaces publisher prefixes in C# identifiers. |
| `[CodeGenGlobalOptionSet]` | Chooses nested or shared-file global option-set generation. |
| `[CodeGenOrganizationContext]` | Requests a named organization context. |
| `[CodeGenNameCollisionSuffix]` | Chooses the suffix used for a property/type name collision. |

See [Code-generation settings](Code-Generation-Settings).

## Next steps

- [Write a plugin](Writing-a-Plugin)
- [Write a Custom API](Writing-a-Custom-API)
- [Analyzers and code fixes](Analyzers)
