# Write a Custom API

Writing a Custom API is just writing a plugin. Only this time you are writing a plugin that has `CustomApiAttribute` instead of `StepAttribute`s and `ImageAttribute`s. Make sure you have already read the [Write a Plugin](write-a-plugin.md) page. Let's start with an example. Just skim through  it and I will break it down later.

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

* **PluginAttribute** indicates our class is a plugin. We are just setting the Description from a constant and the name of the plugin will be the name of the class.
* **CustomApiAttributes** indicates it is also a custom API. Like the previous attribute, the Description comes from the same constant.
* We have a partial class called `AssignPlugin` that inherits from a base class `PluginBase`.
* Inside the plugin class, there are two other classes:
  * **AssignRequest** is marked with `CustomApiRequestAttribute` which makes all its properties request parameters. If you check carefully, the first property has null annotation which means it's nullable. Nullable properties become optional parameters in the API.
  * **AssignResponse** is marked with `CustomApiResponseAttribute` which makes all its properties response properties. Nothing special here.
* The `PartyPersistenceService` property is marked with `DependencyAttribute` which means its value will be injected automatically. Any property maked as dependency can be injected by Dependency Injection if it follows the following simple rules:
  * It has a parameterless constructor or the constructors parameters are either:
    * other dependencies
    * or of type IServiceProvider.
  * Each depdendent type could also have dependent properties. 
* The plugin class is inheriting from `PluginBase` and overriding `ExecuteCdsPlugin` method which is called by the real `Execute` method in the base class.
* When you save this plugin, the generated code will also add at least the following three methods:
  * `InjectDependency` method inject all the required dependencies to the properties marked with `DependencyAttribute`. By calling this method you basically opt-in to dependency injection.
  *  `GetRequest` and `SetReponse` methods set request parameters and response properties. you can see how they are used in the beggining and at the end of the ExecuteCdsPlugin method.



## Suggested Next Reading

* [Metadata Attributes](metadata-attributes.md)