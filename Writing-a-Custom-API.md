Custom APIs allow you to create your own APIs in Dataverse. You can call them from almost everywhere inside and outside of Power Platform.  Read more about them in [the official documentation](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/custom-api).

Traditionally, setting up a Custom API involves using the Maker portal or the Plugin Registration Tool to define the messages and parameters, then writing a plugin to handle the logic. With Xrm Tools, you can define the Custom API entirely in code, and the extension will register everything (the message, request parameters, response, and the plugin that implements it) in one go.

> [!NOTE]
> If you haven't already, please read the [Getting Started](Getting-Started) first. TL;DR:
> 1. Set the **Current Environment** in Visual Studio.
> 3. Make sure `XrmTools.Meta.Attribute` NuGet package is installed.

## Prefer a Video

If you prefer you can watch the following walkthrough video in YouTube: [define, code and deploy Power Platform Custom API without leaving Visual Studio](https://youtu.be/VkbgbgRRD5I)

## Defining a Custom API

With Xrm Tools Writing a Custom API is very similar to [writing any other plugin](Writing-a-Plugin), with a few differences in the attributes used:

1. [Define the plugin](#1-define-the-plugin)
2. [Define a Request class](#2-define-a-request-class)
3. [Define a Response class](#3-define-a-response-class)

### 1. Define the Plugin

To write a Custom API, just other plugins, you will first define a class, make it partial, implement `IPlugin`, add `[Plugin]` on it. Then add a `[CustomApi(...)]` attribute to the class. The `CustomApi` attribute requires parameters to define the API, for example:

```csharp
using Microsoft.Xrm.Sdk;
using XrmTools.Meta.Attributes;

[Plugin]
[CustomApi("new_MyCustomAPI", DisplayName = "My Custom API", BindingType = BindingTypes.Global, 
    IsFunction = false, IsPrivate = false, Description = "My Custom API")]
public partial class MyCustomApiPlugin : IPlugin { ... }
```

In the above example:

- Custom API has the unique name `new_MyCustomAPI` (use the publisher prefix of your solution).
- DisplayName is set to a friendly name.
- BindingType is set to `Global` (not bound to a specific table). It could be set to `Entity` if we wanted to bind the API to a particular table (meaning it acts on a particular record, like an action on an Account record).
- IsFunction is set to false (POST should be used to call it instead of GET).
- IsPrivate is set to false. This makes the API discoverable.
- Description is set to "My Custom API". Use Description as small documentation to explain the purpose of API.

### 2. Define a Request class

To define the request parameters of your API, you will need to create a public class **inside your plugin class** and add `[CustomApiRequest]` attribute on it. All the properties of this class will become request parameters when you register your API. For example:

```csharp
[CustomApiRequest]
public class AssignLocationRequest
{
   // Latitude and Longitude are both optional, hence nullable.
   public double? Latitude { get; set; }
   public double? Longitude { get; set; }
   public Entity Address { get; set; }
   public EntityReference Target { get; set; } 
}
```

The above example translates to four input parameters for the API. When Xrm Tools registers the Custom API, it will create corresponding request Parameters:

 - `Latitude` (Type: Float, IsOptional: true)
 - `Longitude` (Type: Float, IsOptional: true)
 - `Address` (Type: Entity)
 - `Target` (Type: EntityReference)

You can use many Dataverse-supported types for parameters: primitive types (string, int, bool, etc.), Entity, EntityReference, EntityCollection, Money, OptionSetValue, etc. Use nullable (Type?) to indicate optional. To know the full list of types that you can use and their mapping read the table [C# Type Mapping to Custom API Parameters](#c-type-mapping-to-custom-api-parameters)

> [!NOTE]
> You need to set the <LangVersion> of your project to 8.0 or higher to be able to use nullable annotation (question mark) for reference types like `string` or `EntityReference` otherwise you can make a request parameter optional by adding a `[RequestInputParameter(IsOptional = true)]` on it.

### 3. Define a Response class
If your API returns data, to define the response properties of your API, you will need to create a public class **inside your plugin class** and add `[CustomApiResponse]` attribute on it. All the properties of this class will become response properties when you register your API. For example:

```csharp
[CustomApiResponse]
public class AssignLocationResponse
{
    public EntityReference Address { get; set; }
    public EntityReference Coordinate { get; set; }
}
```

The above example translates to two response properties for the API. When Xrm Tools registers the Custom API, it will create corresponding response properties:

 - `Address` (Type: EntityReference)
 - `Coordinate` (Type: EntityReference)

## Enabling Code Generation

You can also enable code generation for your Custom API just like other plugins. Learn how to [enable plugin code generation](Plugin-Code-Generation) next.

> [!NOTE]
>
> If you need your plugin registrations to be in a specific solution other than the preferred solution of the environment, you can add a `assembly: [Solution("Your-Solution-Unique-Name")]` to your `AssemblyInfo.cs` or any other `.cs` so all your plugins are assigned to any solution you like. Read more about it in [Solution Aware Plugins](solution‐aware-plugins).

## C# Type Mapping to Custom API Parameters

The following table is used for deciding the type of the parameter either for request or response of Custom APIs.

| .Net Type          | Custom API Request Parameter / Response Property |
|--------------------|--------------------------------------------------|
| bool               | Boolean                                          |
| DateTime           | DateTime                                         |
| decimal            | Decimal                                          |
| * Entity           | Entity                                           |
| * EntityCollection | EntityCollection                                 |
| double             | Float                                            |
| int                | Integer                                          |
| Money              | Money                                            |
| OptionSetValue     | PickList                                         |
| enum               | PickList                                         |
| string             | String                                           |
| string[]           | StringArray                                      |
| Guid               | Guid                                             |

(*) Any type that inherits from Entity will be mapped to Entity and any type that looks like an IEnumerable of any type that inherits from Entity will be mapped to entity and the code behind will take care of (de)serialization for you.

### Example

Let's look at a complete example that also uses dependency injection.

```csharp
[Plugin(Description = Description)]
[CustomApi("test_AssignLocation", DisplayName = "Assign a location to a target record", BindingType = BindingTypes.Global, StepType = ProcessingStepTypes.None, Description = Description)]
public partial class AssignPlugin : PluginBase<IAssignPlugin>, IPlugin
{
    public const string Description = "Assigns an address and optionally a coordinate to a target record.";

    [CustomApiRequest]
    public class Request
    {
        // Latitude and Longitude are both optional, hence nullable.
        public double? Latitude { get; set; }
        public double? Longitude { get; set; }
        public Entity Address { get; set; }
        public EntityReference Target { get; set; } 
    }

    [CustomApiResponse]
    public class Response
    {
        public EntityReference Address { get; set; }
        public EntityReference Coordinate { get; set; }
    }
    
    [Dependency]
    IPluginExecutionContext Context { get => Require<IPluginExecutionContext>(); }

    [Dependency]
    IValidationService ValidationService { get => Require<IValidationService>(); }
    
    [Dependency]
    IAddressService AddressService { get => Require<IAddressService>(); }

    internal override void ExecuteInternal(IServiceProvider serviceProvider)
    {
        using var scope = CreateScope();

        var request = GetRequest(Context);

        if (ValidationService.TryValidate(request, out var validationResult))
            throw new InvalidPluginExecutionContext(...);

        var addressResult = AddressService.AssignAddress(request);
       
        SetResponse(Context, new AssignResponse
        {
            Address = addressResult.Address,
            Coordinate = request.Coordinate
        });
    }
}
```

In the above example,

- **`[Plugin]` attribute** – indicates the class is a plugin (just like any other plugin).
- **`[CustomApi]` attribute** – indicates this plugin should be registered as a Custom API. We provided a unique name and other details in it.
- **Nested `Request` class with `[CustomApiRequest]`** – defines four request parameters.
- **Nested `Response` class with `[CustomApiResponse]`** – defines two response properties.
- **Context, ValidationService and AddressService** – are dependencies that will be injected by code-behind.

> [!NOTE]
> Code generation should be enabled for this example to work, because it is using Dependency Injection.


## Need More Settings?

Custom APIs have many possible settings (like bound/unbound, privilege requirements, etc.). `[CustomApi]` attribute exposes them as properties you can set (e.g., `BoundEntityLogicalName` if BindingType is Entity, `ExecutePrivilegeName`, etc.). Set them as needed for your APIs. If you don’t specify the settings, default values will be used (e.g., no special privileges required beyond standard, etc.).

There are two more settings your can do:
* Add `[CustomApiRequestParameter]` on properties in your request class to specify more settings. For example you can make a request parameter optional if the C# language your project is using is older than 8.0.
* Add `[CustomApiResponseProperty]` on properties in your response class to specify more settings.

## Include your APIs in a Power Platform Solution
If you need your plugin registrations to be in a specific solution other than the preferred solution of the environment, you can add a `[assembly: Solution("Your-Solution-Unique-Name")]` to your `AssemblyInfo.cs` or any other `.cs` so all your plugins are assigned to your solution. Read more about it in [Solution Aware Plugins](solution‐aware-plugins).

## Read Next

* [Dependency Injection](Dependency-Injection)
* [Registration Attributes](registration-attributes)
* [Solution Aware Plugins](solution‐aware-plugins)