Custom APIs allow you to create your own APIs in Dataverse. You can call them from almost everywhere inside and outside of Power Platform.  Read more about them in [the official documentation](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/custom-api).

Traditionally, setting up a Custom API involves using the Maker portal or the Plugin Registration Tool to define the messages and parameters, then writing a plugin to handle the logic. With Xrm Tools, you can define the Custom API entirely in code, and the extension will register everything (the message, request parameters, response, and the plugin that implements it) in one go.

With Xrm Tools Writing a Custom API is very similar to writing any other plugin, with a few differences in the attributes used:

1. **Define the plugin class with [Plugin] and [CustomApi]**: Start a class as you would for a plugin: make it partial, implement `IPlugin`, add `[Plugin]` on it. Then add a `[CustomApi(...)]` attribute to the class. The CustomApi attribute requires parameters to define the API, for example:

   ```csharp
   [Plugin]
   [CustomApi("new_MyCustomAPI", DisplayName = "My Custom API", BindingType = BindingTypes.Global, 
             IsFunction = false, IsPrivate = false, Description = "My Custom API")]
   public partial class MyCustomApiPlugin : IPlugin { ... }
   ```

   In this example:

   - Custom API has the unique name `new_MyCustomAPI` (use the publisher prefix of your solution).
   - DisplayName is set to a friendly name.
   - BindingType is set to `Global` (not bound to a specific table). It could be set to `Entity` if we wanted to bind the API to a particular table (meaning it acts on a particular record, like an action on an Account record).
   - IsFunction is set to false (POST should be used to call it instead of GET).
   - IsPrivate is set to false. This makes the API discoverable.
   - Description is set to "My Custom API". Use Description as small documentation to explain the purpose of API.

2. **Define a Request class**: Inside your plugin class, create a public nested class to represent the request, and mark it with `[CustomApiRequest]`. For example:

   ```csharp
   public const string Description = "Assigns a party and returns an ID.";
   
   [CustomApiRequest]
   public class AssignRequest
   {
       public string? Origin { get; set; }  // optional parameter (nullable)
       public Entity ExternalIds { get; set; } 
   }
   ```

   The above example defines two input parameters for the API: an optional string “Origin” and a required Entity “ExternalIds”. When Xrm Tools registers the Custom API, it will create corresponding request Parameter records:

   - `Origin` (Type: String, IsOptional: true)
   - `ExternalIds` (Type: Entity)

   You can use many Dataverse-supported types for parameters: primitive types (string, int, bool, etc.), Entity, EntityReference, EntityCollection, Money, OptionSetValue, etc. Use nullable (Type?) to indicate optional.

> [!NOTE]
> You need to set the <LangVersion> of your project to 8.0 or higher to be able to use nullable annotation (question mark) for reference types like `string` or `EntityReference` otherwise you can make a request parameter optional by adding a `[RequestInputParameter]` on it.

3. **Define a Response class** (if your API returns data): Similarly, define a nested class with `[CustomApiResponse]`:

   ```csharp
   [CustomApiResponse]
   public class AssignResponse
   {
       public string PartyId { get; set; }
       public Entity ExternalIds { get; set; }
   }
   ```

   This means the Custom API will return two values: `PartyId` (string) and `ExternalIds` (Entity).

   Just like other plugins, you can use depdendency injection attributes here as well.

4. **Generate code and register**: As with other plugins, you can enable "Plugin code generation" for yourCustom API and save to generate code. The codegen will also create the `GetRequest` and `SetResponse` methods, so you can easily read request parameters and set output parameters. Once generated, you can build and use **Register Plugin(s)** to deploy the Custom API. Xrm Tools will create the Custom API entry and hook up your plugin to it automatically.

### Example

Let's look at a more advanced example with dependency injection as well.

```csharp
[Plugin(Description = Description)]
[CustomApi("test_AssignParty", DisplayName = "Assign a Party", BindingType = BindingTypes.Global, StepType = ProcessingStepTypes.None, Description = Description)]
public partial class AssignPlugin : PluginBase
{
    public const string Description = "Creates a new Party record in the system and assigns external identifiers and a UUIDv5.";

    [CustomApiRequest]
	  public class AssignRequest
	  {
        public string? Origin { get; set; }
        public required Entity ExternalIds { get; set; }
    }

	  [CustomApiResponse]
  	public class AssignResponse
	  {
        public required string PartyId { get; set; }
        public required Entity ExternalIds { get; set; }
    }

    [Dependency]
    IPartyPersistenceService PartyPersistenceService { get; set; } = null!;

    public AssignPlugin() : base(nameof(AssignPlugin)) { }

    internal override void ExecuteCdsPlugin(ILocalPluginContext context)
    {
        InjectDependencies(context.ServiceProvider);
        var request = GetRequest(context.PluginExecutionContext);
        var service = context.GetOrganizationServiceAsSystemUser();

        var party = PartyBuilder
            .FromEntityAttributesAsExternalIDs(request.ExternalIds, request.Origin)
            .Build();

        PartyPersistenceService.Save(party);

        SetResponse(context.PluginExecutionContext, new AssignResponse
        {
            PartyId = party.Id.ToString(),
            ExternalIds = request.ExternalIds
        });
    }
}
```

In the above example,

- **[Plugin] attribute** – indicates the class is a plugin (just like any other plugin).
- **[CustomApi] attribute** – indicates this plugin should be registered as a Custom API. We provided a unique name and other details in it.
- **Nested AssignRequest class with [CustomApiRequest]** – defines two input parameters (Origin and ExternalIds), one optional and one required.
- **Nested AssignResponse class with [CustomApiResponse]** – defines the output of the API (PartyId and ExternalIds, both required in the response).
- **[Dependency] IPartyPersistenceService** – we declared a dependency on a service for saving data; Xrm Tools will inject this for us at runtime.
- **Constructor** – (In the code, we had public AssignPlugin() : base(nameof(AssignPlugin)) { } – often you might inherit a base plugin class for shared logic, but that’s optional.)
- **Execute implementation** – calls InjectDependencies, uses GetRequest to retrieve parameters into a custom object, does the core work (creating/saving a Party), and calls SetResponse with the result.

When you save this file, Xrm Tools will generate:

- `InjectDependencies` (if needed for the dependency),
- `GetRequest` and `SetResponse` methods inside the generated partial class.

Then, registering this via right-click will not only add the plugin assembly and type but also define the Custom API in Dataverse (creating the Custom API record, request parameters, response properties, etc., under the covers). The result is that your Custom API can immediately be called (for example via a client application or cloud flow) as “test_AssignParty”.

>  [!NOTE] 
>
> Custom APIs in Dataverse have many possible settings (like bound/unbound, privilege requirements, etc.). Xrm Tools’ `[CustomApi]` attribute exposes many of these as properties you can set (e.g., `BoundEntityLogicalName` if BindingType is Entity, `ExecutePrivilegeName`, etc.). Set them as needed for your scenario. If you don’t specify, it uses defaults (e.g., no special privileges required beyond standard, etc.).

> [!NOTE]
>
> If you need your plugin registrations to be in a specific solution other than the preferred solution of the environment, you can add a `assembly: [Solution("Your-Solution-Unique-Name")]` to your `AssemblyInfo.cs` or any other `.cs` so all your plugins are assigned to any solution you like. Read more about it in [Solution Aware Plugins](solution‐aware-plugins).

## Read Next

* [Dependency Injection](Dependency-Injection)
* [Registration Attributes](registration-attributes)
* [Solution Aware Plugins](solution‐aware-plugins)