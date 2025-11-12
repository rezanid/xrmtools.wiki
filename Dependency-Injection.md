**Xrm Tools provides a simple, fast, and reflection-free Dependency Injection (DI)** for Dataverse plugins. It achieves this via code generation and attributes, ensuring that no reflection is needed at runtime and keeping plugin execution efficient.

**Why use Xrm Tools’ DI model?** Some key advantages include:
- **No Reflection** – The injected assignments are done via generated code, so there are no runtime Type lookups or Invoke calls.
- **High Performance** – Dependencies are provided through direct property setters or via constructor calls, making it as fast as hand-written wiring.
- **Explicit and Design-Time** – You declare dependencies with attributes, and the wiring is generated at design time. This makes it clear which services are needed and avoids hidden magic.
- **Opt-in** – Dependency scope creation is optional. If you want to use it, you call the scope creation method in your code. You can still choose not to use DI for certain plugins or parts of code.

## Prefer Video?
If you prefer you can watch the following walkthrough video in YouTube:
[How to Use Dependency Injection in Power Platform Plugins](https://youtu.be/lceVNZ6MDzI)

## How to use Dependency Injection

1. Enable Plugin Code Generation.
2. Declare a dependency property (getter-only).
3. Create a dependency scope in `Execute`.

### 1) Enable Plugin Code Generation
If you haven't already, you need to right-click on your plugin file in the Solution Explorer and "Enable Plugin Code Generation".

### 2) Declare a dependency property (getter‑only)
In your plugin, create a get-only property and in the `get` method, call either of `Require<T>()` or `TryGet<T>(out var instance)`. Both of these methods get the desired type from the current dependency scope. The only difference is that `Require` will throw an exception if it 
doesn't find the requested type, but `TryGet` will return `false`.

```csharp
[Dependency]
public ITracingService Tracing
{
    get => Require<ITracingService>();
}

[Dependency]
public IMyCustomService MyService
{
    get => Require<IMyCustomService>();
}
```


> [!Note]
> You can ask for any native service of Power Platform available to plugins or your own custom types in dependency properties.

### 3) Create a dependency scope in Execute

Call `CreateScope(serviceProvider)` at the start of `Execute` and wrap the logic that needs any dependency in a `using` block. This creates a **per‑execution scope** and disposes it at the end of the pipeline run.

### Example 1:

In the following example `MyPlugin` is asking for `ITracingService` and `IPluginExecutionContext` dependencies.

```csharp
[Plugin]
[Step(...)]
public sealed class MyPlugin : IPlugin
{
    [Dependency]
    public ITracingService Trace
    { 
      	get => Require<ITracingService>(); 
    }

    [Dependency]
    public IPluginExecutionContext Context
    { 
      	get => Require<IPluginExecutionContext>();
    }

    public void Execute(IServiceProvider serviceProvider)
    {
        using (CreateScope(serviceProvider))
        {
            // Safe to use dependency properties here
            Trace.Trace("Hello from MyPlugin");
            // ...
        }
    }
}
```

## Custom Instantiation

Some times you need to provide dependencies using your own custom logic. For example, if you have a dependency on IOrganizationService, to obtain it, you should call `Create` method of `IOrganizationServiceFactory`. For these scenarios you should apply `[DependencyProvider]` instead of `[Dependency]` on your properties.

### Example 2:

In the following example `MyPlugin` is providing an `IOrganizationService` that impersonates the SYSTEM user.

```csharp
[Plugin]
[Step(...)]
public sealed class MyPlugin : IPlugin
{
    [Dependency]
    public IOrganizationServiceFactory OrganizationServiceFactory
    { 
      	get => Require<IOrganizationServiceFactory>(); 
    }

    [DependencyProvider]
    public IOrganizationService SystemOrganizationService
    { 
      	get => TryGet<IOrganizationService>(out var instance)
            ? instance
            : Set<IOrganizationService>(OrganizationServiceFactory.Create(null));
    }

    public void Execute(IServiceProvider serviceProvider)
    {
        using (CreateScope(serviceProvider))
        {
            // Safe to use dependency properties here
            // ...
        }
    }
}

```

## Named Dependencies

Some times you need to provide different instances for the same type of dependency. For example you might need an `IOrganizationService` that impersonates the SYSTEM user and another that impersonates the current user. For these scenarios you will need to assign a name to the dependency provider and refer to the same name in your dependency.

### Example 3:

In the following example `MyPlugin` is providing an `IOrganizationService` that impersonates the SYSTEM user and another instance of `IOrganizationService` that impersonates the current user.

```csharp
[Plugin]
[Step(...)]
public sealed class MyPlugin : IPlugin
{
    [Dependency]
    public IPluginExecutionContext ExecutionContext
    {
        get => Require<IOrganizationServiceFactory>();
    }

    [Dependency]
    public IOrganizationServiceFactory OrganizationServiceFactory
    { 
      	get => Require<IOrganizationServiceFactory>(); 
    }

    [DependencyProvider]
    public IOrganizationService SystemOrganizationService
    { 
      	get => TryGet<IOrganizationService>(out var instance)
            ? instance
            : Set<IOrganizationService>(OrganizationServiceFactory.Create(null));
    }

    [DependencyProvider("User")]
    public IOrganizationService CurrentOrganizationService
    { 
      	get => TryGet<IOrganizationService>(out var instance)
            ? instance
            : Set<IOrganizationService>(OrganizationServiceFactory.Create(ExecutionContext.CurrentUserId));
    }

    public void Execute(IServiceProvider serviceProvider)
    {
        using (CreateScope(serviceProvider))
        {
            // Safe to use dependency properties here
            // ...
        }
    }
}

```

## Custom Services as Dependencies

Xrm Tools can create instances of your custom services as well and it will hold on to them until the dependency scope is active. If you service needs other services in its constructor, those dependencies will be passed to it when a new instance is being created.

## Example 4:

In the following example `MyPlugin` is asking for a custom dependency of type `ICustomService`.

```csharp
[Plugin]
[Step(...)]
public sealed class MyPlugin : IPlugin
{
    [Dependency]
    public ICustomService MyCustomService
    {
        get => Require<ICustomService>();
    }

    public void Execute(IServiceProvider serviceProvider)
    {
        using (CreateScope(serviceProvider))
        {
            // Safe to use dependency properties here
            // ...
            MyCustomService.DoWork();
        }
    }
}

public interface ICustomService
{
    void DoWork();
}

public MyFancyService : ICustomService
{
    private readonly ITracingService tracing;

    MyFancyService(ITracingService tracingService)
    {
        tracing = tracingService;
    }
    
    public void DoWork()
    {
        tracing.Trace("Worked!");
    }
}

```

## Disambiguating Constructors

When a dependency has more than one constructor, Dependency Injection will use the constructor with least number of parameters. To make sure 
the Dependency Injection uses the constructor that you want it to use, always apply `[DependencyConstructor]` to your constructor.



## Some notes and best practices for the DI system:

- One advantage of design-time dependency injection is that you can see how your dependency graph will be built before the run-time. Make sure you always check the code-behind of your plugin to ensure the dependency graph is built how you want it.

- The generated scope creation code uses **only static, compile-time knowledge**. There is no runtime scanning of types; this makes it very fast.
- The code generated by dependency injection is standard C# code and follows the best practices. It does not need any external assemblies to run and will continue to work even if you uninstall Xrm Tools extension from Visual Studio.
- You can also receive Config and SecureConfig in the constructor of your services are dependencies. To know more, read [Using Config and SecureConfig in Dependencies](Using-Config-and-SecureConfig-in-Dependencies).
- Constructor scope creation is not supported in the Plugin class or its base class. The reason this is not supported is to keep the plugins stateless. It is not guaranteed in Power Platform to instantiate plugins in every request and they might get cached and reused for multiple requests even between multiple users. To read more about best practices make you sure you have read [Best practices and guidance regarding plug-in and workflow development for Microsoft Dataverse](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/best-practices/business-logic/)

## DI Attributes List

### `DependencyAttribute`

- **[Dependency]** – Mark a **getter‑only** property that represents a service you want to consume. The getter should call `Require<T>()` (or `TryGet<T>(out var _)` if optional).

### `DependencyConstructorAttribute`

- **[DependencyConstructor]** – (Optional) Mark a constructor of your own classes to prefer it during graph building (when a type has multiple constructors with different dependencies). If not used, the first public constructor with the least arguments is assumed.

### `DependencyProviderAttribute`

- **[DependencyProvider]** – Mark a **getter‑only** property that exposes an externally provided instance to the graph. Apply this attribute on a property when you need your own custom logic to provide a dependency.

## Examples

Let's assume we have a business logic service like the following.

```csharp
public interface IBusinessService
{
  void DoWork(Entity entity);
}

public sealed class MyBusinessService : IBusinessService
{
  private readonly ITracingService _tracing;
  private readonly IOrganizationService _orgService

  MyBusinessService(ITracingService tracing, IOrganizationService orgService)
  {
    _tracing = tracing;
    _orgService = orgService;
  }
    
  public DoWork(Entity entity)
  {
    // Business logic.
  }
}
```

### Example - using [DependencyProvider] and helper methods

```csharp
using Microsoft.Xrm.Sdk;

[Plugin]
[Step(...)]
public sealed class SamplePlugin : IPlugin
{
    [Dependency]
    public IOrganizationServiceFactory OrganizationServiceFactory { get => Require<IOrganizationServiceFactory>(); }
    
    [DependencyProvider]
    public IOrganizationService OrganizationService
    {
        get => TryGet<IOrganizationService>(out var service)
            ? service
            : Set(OrganizationServiceFactory.CreateOrganizationService(null));
    }

    [Dependency]
    protected IContactBusinessService MyBusinessService
    {
        get => Require<IContactBusinessService>();
    }

    public void Execute(IServiceProvider serviceProvider)
    {
        using (CreateScope(serviceProvider))
        {
            // Use dependency properties inside the scope
            MyBusinessService.DoWork(Target);
        }
    }
}
```

## Named Dependencies

Dependencies can be named as well. This can be useful when you need different flavors of the same type. For example two instances of IOrganizationService, one representing current user and the other the system user. `Set` and `Require` methods and `[Dependency]` and `[DependencyProvider]` can all accept names for this purpose.

### Example - named dependencies

```csharp
[Plugin]
[Step(...)]
public sealed class SamplePlugin : IPlugin
{
    [Dependency]
    public IOrganizationServiceFactory OrganizationServiceFactory { get => Require<IOrganizationServiceFactory>(); }
    
    [DependencyProvider]
    public IOrganizationService OrganizationService
    {
        get => TryGet<IOrganizationService>(out var service)
            ? service
            : Set(OrganizationServiceFactory.CreateOrganizationService(null));
    }

    [DependencyProvider("User")]
    public IOrganizationService UserOrganizationService
    {
      get => TryGet<IOrganizationService>(out var service)
        ? service
        : Set(OrganizationServiceFactory.CreateOrganizationService(Context.UserId));
    }
      
    [Dependency]
    protected IContactBusinessService MyBusinessService
    {
        get => Require<IContactBusinessService>();
    }

    public void Execute(IServiceProvider serviceProvider)
    {
        using (CreateScope(serviceProvider))
        {
            // Use dependency properties inside the scope
            MyBusinessService.DoWork(Target);
        }
    }
}
```

## Example - using base classes

It is common to abstract common functionality into a base class and let the plugin types inherit the base class. All inherited plugins can benefit from the dependencies and dependency providers in the base class.

```csharp
public class PluginBase<TPlugin> : IPlugin where TPlugin : PluginBase<TPlugin>
{
    [Dependency]
    ITracingService Tracing { get => Require<ITracingService>(); }

    [Dependency]
    public IOrganizationServiceFactory OrganizationServiceFactory 
    {
        get => Require<IOrganizationServiceFactory>();
    }
    
    [DependencyProvider]
    public IOrganizationService OrganizationService
    {
        get => TryGet<IOrganizationService>(out var service)
            ? service
            : Set(OrganizationServiceFactory.CreateOrganizationService(null));
    }

    [DependencyProvider("User")]
    public IOrganizationService UserOrganizationService
    {
      get => TryGet<IOrganizationService>(out var service)
        ? service
        : Set(OrganizationServiceFactory.CreateOrganizationService(Context.UserId));
    }

    public void Execute(IServiceProvider serviceProvider)
    {
        try
        {
            InternalExecute(serviceProvider);
        }
        catch (InvalidPluginExecutionException)
        {
            throw;
        }
        catch (Exception ex)
        {
             Tracing.Trace("Unhandled Exception: " + ex.ToString());
             throw new InvalidPluginExecutionException(
                 "Something went wrong! " + ex.ToString(), ex);
    }
  }
  
  protected virtual void InternalExecute(IServiceProvider serviceProvider)
  {
    // This method must be overridden in derived plugins 
    // to implement specific business logic.
  }

  // When you add these utility methods here in the base class,
  // they will not be generated in the code-behind of your plugins
  // hence keeping them less cluttered.
  protected static T Require<T>()
    => DependencyScope<TPlugin>.Current.Require<T>();
  protected static T Require<T>(string name)
    => DependencyScope<TPlugin>.Current.Require<T>(name);

  protected static bool TryGet<T>(out T instance)
    => DependencyScope<TPlugin>.Current.TryGet(out instance);
  protected static bool TryGet<T>(string name, out T instance)
    => DependencyScope<TPlugin>.Current.TryGet(name, out instance);

  protected static T Set<T>(T instance)
    => DependencyScope<CleanAccountPostOperation>.Current.Set(instance);
  protected static T Set<T>(string name, T instance)
    => DependencyScope<CleanAccountPostOperation>.Current.Set(name, instance);
  protected static T SetAndTrack<T>(T instance) where T : IDisposable
    => DependencyScope<CleanAccountPostOperation>.Current.SetAndTrack(instance);
  protected static T SetAndTrack<T>(string name, T instance) where T : IDisposable
    => DependencyScope<CleanAccountPostOperation>.Current.SetAndTrack(name, instance);

}
```

The SamplePlugin can inherit from the base class to becomes more readable

```csharp
[Plugin]
[Step(...)]
public sealed class SamplePlugin : PluginBase<SamplePlugin>, IPlugin
{
    [Dependency]
    protected IBusinessService MyBusinessService
    {
        get => Require<IBusinessService>();
    }

    override protected void InternalExecute(IServiceProvider serviceProvider)
    {
        using (CreateScope(serviceProvider))
        {
            // Use dependency properties inside the scope
            MyBusinessService.DoWork(Target);
            Tracing.Trace("Work has been done successfully.")
        }
    }
}
```

## Best Practices

- **Always call `CreateScope` at the start of `Execute`.** Use the `using` pattern.
- **Only access `[Dependency]` properties inside the `using (CreateScope(...)) { ... }` block.**
- **Do not add setters or instance fields** for dependencies; let the generator wire everything into the per-execution dependency scope.
- **Keep plugins lean.** Put business logic in separate handler or service classes that receive their dependencies through constructors. This makes them fully unit-testable.
- **Use `[DependencyProvider]`** only for advanced overrides; otherwise rely on generated resolution.

## Read Next

- [User Config and SecureConfig in Dependencies](User-Config-and-SecureConfig-in-Dependencies)
- [Writing a Plugin](writing-a-plugin)
- [Writing a Custom API](writing-a-custom-api)
- [Metadata Attributes](metadata-attributes)
