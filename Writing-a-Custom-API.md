# Write a Custom API

Xrm Tools lets you define a Dataverse Custom API, its request parameters, its response properties, and the implementing plugin in one C# file.

## Before you begin

- Complete [Getting started](Getting-started).
- Select the target development environment from the Xrm Tools toolbar.
- Choose an API unique name that starts with the publisher prefix of your solution.
- Decide whether the API is global, bound to one row, or bound to a collection.

## 1. Define the API plugin

Add `[Plugin]` followed by `[CustomApi]`:

```csharp
using Microsoft.Xrm.Sdk;
using System;
using XrmTools.Meta.Attributes;

[Plugin(Description = "Calculates a delivery quote.")]
[CustomApi(
    "contoso_CalculateDeliveryQuote",
    DisplayName = "Calculate delivery quote",
    Description = "Returns a delivery quote for a destination.",
    BindingType = BindingTypes.Global,
    IsFunction = false,
    IsPrivate = false)]
public partial class CalculateDeliveryQuote : IPlugin
{
    public void Execute(IServiceProvider serviceProvider)
    {
        // Implemented after request and response types are defined.
    }
}
```

Important settings include:

| Setting | Meaning |
| --- | --- |
| `BindingType` | `Global`, `Entity`, or `EntityCollection` |
| `BoundEntityLogicalName` | Required logical table name for a bound API |
| `IsFunction` | `true` for a function invoked with GET; otherwise an action invoked with POST |
| `IsPrivate` | Hides the API from service metadata when `true` |
| `ExecutePrivilegeName` | Optional privilege required to execute the API |
| `StepType` | Allowed custom processing-step behavior |

## 2. Define the request

Add one public nested class with `[CustomApiRequest]`. Each public property becomes an input parameter:

```csharp
[CustomApiRequest]
public class Request
{
    public EntityReference Destination { get; set; } = null!;
    public decimal Weight { get; set; }
    public string? ServiceLevel { get; set; }
}
```

With nullable reference types enabled, `ServiceLevel` is optional because it is nullable. For projects where nullable annotations do not express the intent, use:

```csharp
[CustomApiRequestParameter(
    IsOptional = true,
    DisplayName = "Service level",
    Description = "Optional carrier service level.")]
public string ServiceLevel { get; set; }
```

`CustomApiRequestParameter` can also override `UniqueName`, `DisplayName`, `Description`, and `LogicalEntityName`.

## 3. Define the response

Add one public nested class with `[CustomApiResponse]`:

```csharp
[CustomApiResponse]
public class Response
{
    public Money Price { get; set; } = null!;
    public DateTime EstimatedArrival { get; set; }
}
```

Use `[CustomApiResponseProperty]` when the Dataverse unique name, display name, description, or logical entity name should differ from the C# property.

## 4. Enable code generation

Right-click the file, select **Plugin code generation**, and save. The generated `.g.cs` file adds typed request and response helpers.

Implement the plugin:

```csharp
public void Execute(IServiceProvider serviceProvider)
{
    var context = (IPluginExecutionContext)serviceProvider.GetService(
        typeof(IPluginExecutionContext));

    var request = GetRequest(context);

    var quote = new Response
    {
        Price = new Money(request.Weight * 2.5m),
        EstimatedArrival = DateTime.UtcNow.AddDays(2)
    };

    SetResponse(context, quote);
}
```

The implementation can also use [dependency injection](Dependency-Injection).

## Supported parameter types

| C# type | Dataverse Custom API type |
| --- | --- |
| `bool` | Boolean |
| `DateTime` | DateTime |
| `decimal` | Decimal |
| `double` | Float |
| `int` | Integer |
| `Guid` | Guid |
| `string` | String |
| `string[]` | StringArray |
| `Money` | Money |
| `OptionSetValue` or an enum | Picklist |
| `Entity` or a derived early-bound type | Entity |
| `EntityReference` | EntityReference |
| `EntityCollection` | EntityCollection |
| A supported collection of early-bound entities | EntityCollection |

Nullable value and reference types indicate optional request parameters. Response properties do not have an optional flag.

## 5. Register the API

Right-click the file or project and select **Register Plugin(s)**. Xrm Tools creates or updates the plugin type, Custom API, request parameters, and response properties.

To put these components in a specific solution:

```csharp
[assembly: Solution("contoso_core")]
```

<!-- VIDEO PLACEHOLDER
Title: Create and deploy a Custom API from C#
Suggested length: 120–180 seconds
Show: add the item template, change the unique name, define request and response, generate code, implement GetRequest/SetResponse, register, and invoke the API.
-->

> [!TIP]
> **Video placeholder — Create a Custom API end to end.** Include the generated request/response helpers and resulting Dataverse definition.

## Import an existing API

Add `[Plugin]` and a minimal `[CustomApi("unique_name")]`, then use <kbd>Ctrl</kbd>+<kbd>.</kbd> on `[CustomApi]`. Xrm Tools can expand the settings and create missing nested request and response classes from the active environment.

## Generate an OpenAPI contract

Use the class light bulb or the Custom API context menu in Dataverse Explorer to generate an unsaved JSON or YAML specification. Source enrichment documents supported entity classes, collections, enums, and attribute metadata. See [Generate OpenAPI specifications](Generating-OpenAPI-Specifications) for version choices, connectivity, and documentation tooling.

## Next steps

- [Call Custom APIs and Dataverse messages](Calling-Custom-APIs-and-Dataverse-Messages)
- [Register and unregister plugins](Registering-Plugins)
- [Registration attributes](Registration-Attributes)
