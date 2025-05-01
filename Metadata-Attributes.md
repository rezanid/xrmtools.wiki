# Metadata Attributes

[[_TOC_]]

## Purpose

Xrm Tools extension expects you to install [`XrmTools.Meta.Attributes`](https://www.nuget.org/packages/XrmTools.Meta.Attributes) NuGet package that contains some attributes that help you define your intentions. This package is a source only or developer package, so it doesn't add any assembly to your plugin. 

Let's look at an example.

```csharp
[Plugin]
[Step("Create", "contact", "firstname,lastname", Stages.PostOperation, ExecutionMode.Synchronous)]
[Image(ImageTypes.PostImage, "firstname,lastname")]
public partial class ContactCreatePlugin : IPlugin { }
```

The above code shows that you have a plugin, with a step that registers it on `Create` message of `contact` entity with filtering attributes `firstname` and `lastname`. The plugin will be triggered aftter the operation, synchronously. It's shorter when it's written C# and it's more clear, right? 😝

With those attributes, Xrm Tools can understand your intention, so it can register your plugin with a single click or generate part of your plugins code. For example your plugin will get a `Target` property which is a `Contact` with two columns `FirstName` and `LastName` and a `PostImage` property that is a read-only `Contact`.

## Registration Attributes

Registration attributes guide Xrm Tools to know what is required for registering plugins and Custom APIs. They are also used for code generation.

- `PluginAttribute`: Identifies a class as a plugin. This attribute should be the first registration attribute on the class.
- `StepAttribute`: Defines a registration step for the plugin. This attribute must always come after the `PluginAttribute` and can be used multiple times to register multiple steps for the same plugin.
- `ImageAttribute`: Defines an image for a registration step. This attribute must come after the `StepAttribute` and can be used multiple times to register multiple images for the same step.
- `CustomApiAttribute`: Identifies a class as a Custom API. When creating a Custom API, you need to decorate your class with both [CustomApi] and [Plugin] attributes.
- `CustomApiRequestAttribute`: Indentifies a class, **inside the plugin calss** as custom API's request parameters. By applying this attribute to a class **inside the plugin class**, all properties of the class will become request parameters for your custom API. This attribute can only be applied to a single class within the plugin class.

> [!NOTE]
>
> By adding null annotation to a property in the request class, you can make that property an optional request parameter. For example the following request class defines two request parameters that are both optional.
>
> ```csharp
> //...
> [CustomApiRequest]
> public class Request
> {
>   int? Age
>   string? Name
> }
> //...
> ```

* `CustomApiResponseAttribute`: Indentifies a class, **inside the plugin calss** as Custom API's response properties. By applying this attribute to a class **inside the plugin class**, all properties of the class will become response properties for your custom API. This attribute can only be applied to a single class within the plugin class.

Let's look at some examples:

### Example 1: Plugin Registration
```csharp
using Microsoft.Xrm.Sdk;
using System;
using XrmTools.Meta.Attributes;
using XrmTools.Meta.Model;

namespace XrmGenTest;

[Plugin]
[Step("Create", "contact", "firstname,lastname", Stages.PostOperation, ExecutionMode.Synchronous)]
[Image(ImageTypes.PostImage, "firstname,lastname")]
public partial class ContactCreatePlugin : IPlugin
{
    public void Execute(IServiceProvider serviceProvider)
    {
        if (serviceProvider == null)
        {
            throw new InvalidPluginExecutionException(nameof(serviceProvider));
        }
        Initialize(serviceProvider);
    }
}
```

### Example 2: Plugin Registration with a PluginBase class
```csharp
using Microsoft.Xrm.Sdk;
using Microsoft.Xrm.Sdk.Extensions;
using System;
using XrmTools.Meta.Attributes;
using XrmTools.Meta.Model;

namespace XrmGenTest;

public abstract class PluginBase : IPlugin
{
    public void Execute(IServiceProvider serviceProvider)
    {
        if (serviceProvider == null)
        {
            throw new InvalidPluginExecutionException(nameof(serviceProvider));
        }
        var executionContext = serviceProvider.Get<IPluginExecutionContext7>();
        var organizationService = serviceProvider.GetOrganizationService(executionContext.UserId);
        var tracing = serviceProvider.Get<ITracingService>();
        Initialize(serviceProvider);
    }

    internal virtual void Initialize(IServiceProvider serviceProvider) { }
}

[Plugin]
[Step("Create", "account", "accountnumber,accountcategorycode,accountclassificationcode", Stages.PostOperation, ExecutionMode.Synchronous)]
[Image(ImageTypes.PostImage, "accountnumber")]
public partial class AccountCreatePlugin : PluginBase, IPlugin
{
    public void ExecuteLocal(IServiceProvider serviceProvider)
    {
        // It's just business logic!
    }
}
```

### Example 3: Custom API Registration
```csharp
using Microsoft.Xrm.Sdk;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using XrmTools.Meta.Attributes;

namespace XrmGenTest;

[Plugin]
[CustomApi("test_MyCustomApi", "My Custom API", "MyCustomApi")]
public partial class MyCustomApiPlugin : IPlugin
{
    public void Execute(IServiceProvider serviceProvider)
    {
        throw new InvalidPluginExecutionException("Test", PluginHttpStatusCode.ExpectationFailed);
    }

    [CustomApiRequest]
    public class Request
    {
        public bool BooleanParameter { get; set; }
        public DateTime DateTimeParameter { get; set; }
        // Marking the type as nullable will make the parameter optional in the Custom API.
        public decimal? DecimalParameter { get; set; }
        public Entity EntityParameter { get; set; }
        public EntityCollection EntityCollectionParameter { get; set; }
        public EntityReference EntityReferenceParameter { get; set; }
        public float FloatParameter { get; set; }
        public int IntegerParameter { get; set; }
        public Money MoneyParameter { get; set; }
        public OptionSetValue PicklistParameter { get; set; }
        public XrmTools.Meta.Model.BindingTypes EnumParameter { get; set; }
        public string StringParameter { get; set; }
        public string[] StringArrayParameter { get; set; }
        public Guid GuidParameter { get; set; }
    }

    [CustomApiResponse]
    public class Response
    {
        public bool BooleanParameter { get; set; }
        public DateTime DateTimeParameter { get; set; }
        public decimal DecimalParameter { get; set; }
        public Entity EntityParameter { get; set; }
        public EntityCollection EntityCollectionParameter { get; set; }
        public EntityReference EntityReferenceParameter { get; set; }
        public float FloatParameter { get; set; }
        public int IntegerParameter { get; set; }
        public Money MoneyParameter { get; set; }
        public OptionSetValue PicklistParameter { get; set; }
        public XrmTools.Meta.Model.BindingTypes EnumParameter { get; set; }
        public string StringParameter { get; set; }
        public string[] StringArrayParameter { get; set; }
        public Guid GuidParameter { get; set; }
    }
}
```

## Dependency Injection Attributes

Dependency injection attributes define what are the dependencies of your plugins so that Xrm Tools can generate dependency injection code at development time.

- `DependencyAttribute`: Indicates that a property in your plugin or its dependencies is a dependency that requires its value to be injected.
- `DependencyConstructor`: Indicates that a constructor of a dependency class needs its parameters to be passed by dependency injection. If a class has multiple constructor, the one that is marked with this attribute will be used by dependency injection to create a new instance of the class.
- `DependencyProviderAttribute`: Indicates that a property in your plugin class or its base class can be used as value of a dependency.

Let's look at some examples.

### Example 1 - Dependency Injection

In the following example there are three depdencies `LocalTracingService`, `ContractBuilder` and `RandomIdGenerator` that are built by the developer.

* `LocalTracingService` depends only on IServiceProvider in its constructor. The value of IServiceProvider is sent to dependency injection when calling `InjectDependencies`.
* `RandomIdGenerator` has no dependency - not even IServiceProvider.
* `ContactBuilder` has two dependencies in its constructor and one as a property.

```csharp
public interface ILocalTracingService { /* code has been removed for brevity */ }

public class LocalTracingService : ILocalTracingService 
{
  /* code has been removed for brevity */ 

  public LocalTracingService(IServiceProvider provider)
  {
    // When there is only one constructor, you don't need to mark it by [DependencyConstructor].
  }
}

public interface IRandomIdGenerator { /* code has been removed for brevity */ }

public class RandomIdGenerator : IRandomIdGenerator { /* code has been removed for brevity */ }

public interface IContactBuilder { /* code has been removed for brevity */ }

public class ContactBuilder : IContactBuilder
{
  /* code has been removed for brevity */
  
  [Dependency]
  IRandomIdGenerator RandomId { get; set; }
  
  public ContactBuilder(ILocalTracingService tracing, IServiceProvider provider)
}

public class PluginBase : IPlugin
{
  [DependencyProvider]
  public ILocalTracingService Tracing { get; set; }
  
  public void Execute(IServiceProvider provider) 
  {
    LocalTracing = new LocalTracingService(provider);
    /* code has been removed for brevity */
  }
}
[Plugin]
[Step(/* code has been removed for brevity */)]
[Image(/* code has been removed for brevity */)]
public partial class MyPlugin : IPlugin
{
  [Dependency]
  IContactBuilder ContactBuilder { get; set;}
  
  [Dependency]
  IServiceProvider Provider { get; set; }
  
  protected override InternalExecute(Context context)
  {
    // You need to call `InjectDependencies` method as the first line 
    // in your Execute method. This method is generated for you each
    // time you save.
    InjectDependencies(Provider);
    
    /* code has been removed for brevity */
  }
}
```

> [!Note]
>
> Did you notice that dependency injection needs to be explicitly called by the developer? This allows developers to opt-in to dependency injection if they choose to do so.