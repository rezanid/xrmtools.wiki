**Xrm Tools provides a simple, fast, and reflection-free Dependency Injection (DI) system** for Dataverse plugins. It achieves this via code generation and attributes, ensuring that no reflection is needed at runtime and keeping plugin execution efficient.

**Why use Xrm Tools’ DI model?** Some key advantages include:
- **No Reflection** – The injected assignments are done via generated code, so there are no runtime Type lookups or Invoke calls.
- **High Performance** – Dependencies are provided through direct property setters or via constructor calls, making it as fast as hand-written wiring.
- **Explicit and Design-Time** – You declare dependencies with attributes, and the wiring is generated at design time. This makes it clear which services are needed and avoids hidden magic.
- **Opt-in** – Dependency scope creation is optional. If you want to use it, you call the scope creation method in your code. You can still choose not to use DI for certain plugins or parts of code.

## How It Works

**TL;DR:** Declare *getter‑only* properties with `[Dependency]` that read from the per‑execution scope, then call `using (CreateScope(serviceProvider)) { … }` at the top of `Execute` and use your properties inside the block.

### 1) Declare dependency properties (getter‑only)
Properties are **non‑private, getter‑only**. The getter should call `Require<T>()` (or `TryGet<T>(out var _)`) to read from the current per‑execution scope.

```csharp
[Plugin]
[Step(...)]
public sealed class MyPlugin : IPlugin
{
    [Dependency]
    protected ITracingService Trace
    { 
      	get => Require<ITracingService>(); 
    }

    [Dependency]
    protected IPluginExecutionContext Context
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

### 2) Start a scope in `Execute`

Call `CreateScope(serviceProvider)` at the very start of `Execute` and wrap the rest of your logic in a `using` block. This creates a **per‑execution scope** and disposes it at the end of the pipeline run.

### 3) No setters, no instance fields
Do **not** add setters or write to fields for dependency values. The generator does **not** assign into your plugin instance. All values live in the per‑execution scope and are read via the getters above.

## Some notes and best practices for the DI system:

- The generated scope creation code uses **only static, compile-time knowledge**. There is no runtime scanning of types; this makes it very fast.
- Currently you can't mix property scope creation and constructor scope creation, but your dependencies can require other types in their constructor that will be passed to them. For instance, a dependency class might require an IServiceProvider in its constructor (which Xrm Tools will pass) and also another argument of type ITracingService.
- Marking a base class property with `[DependencyProvider]` is a convenient way to supply common services (like a cached HttpClient or a pre-initialized BusinessLogicService) to all derived plugins.
- If you need special logic for resolving a particular type, you can customize the DI code generation template (this is an advanced scenario covered in **Extensibility** under Advanced Topics).
- Constructor scope creation is not supported in the Plugin class or its base class. The reason this is not supported is to keep the plugins stateless. It is not guaranteed in Power Platform to instantiate plugins in every request and they might get cached and reused for multiple requests even between multiple users. To read more about best practices make you sure you have read [Best practices and guidance regarding plug-in and workflow development for Microsoft Dataverse](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/best-practices/business-logic/)

## DI Attributes Summary

### `DependencyAttribute`

- **[Dependency]** – Mark a **getter‑only** property that represents a service you want to consume. The getter should call `Require<T>()` (or `TryGet<T>(out var _)` if optional).

### `DependencyConstructorAttribute`

- **[DependencyConstructor]** – (Optional) Mark a constructor of your own classes to prefer it during graph building (when a type has multiple constructors with different dependencies). If not used, the first public constructor with the least arguments is assumed.

### `DependencyProviderAttribute`

- **[DependencyProvider]** – Mark a **getter‑only** property that exposes an externally provided instance to the graph. Apply this attribute on a property when you need your own custom logic to provide a dependency. Example:
```csharp
[Dependency]
IOrganizationServiceFactory { get => Requrie<IOrganizationServiceFactory>(); }

[DependencyProvider]
IOrganizationService OrganizationService
{
    get => TryGet<IOrganizationService>(out var service)
        ? service
        : Set(OrgServiceFactory.Create(null));
}
```

### `SingletonAttribute` Not Supported Yet

- **[Singleton]** – (Optional) Place alongside `[Dependency]` to indicate that the dependency is a long‑lived singleton (thread‑safe/immutable). The generator will resolve it from the singleton cache and still place it into the per‑execution scope for easy access.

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
  private readonly IOrganizationServiceFactory _orgFactory
  MyBusinessService(ITracingService tracing, IOrganizationServiceFactory orgFactory)
  {
    _tracing = tracing;
    _orgFactory = orgFactory;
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
		[DependencyProvider]
    public IOrganizationServiceFactory OrganizationServiceFactory
    {
        get => TryGet<IOrganizationServiceFactory>(out var organizationService)
            ? organizationService
            : Set(Require<IServiceProvider>().GetService(
              	typeof(IOrganizationServiceFactory)) as IOrganizationServiceFactory);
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

Dependencies can be named as well. This can be useful when you need two or more different flavors of the same time. For example two instances of IOrganizationService, one representing current user and the other the system user. `Set` and `Require` methods and `[Dependency]` and `[DependencyProvider]` can all accept names for this purpose.

### Example - named dependencies

```csharp
[Plugin]
[Step(...)]
public sealed class SamplePlugin : IPlugin
{
    public IOrganizationServiceFactory OrgServiceFactory
    {
        get => TryGet<IOrganizationServiceFactory>(out var organizationService)
            ? organizationService
            : Set(Require<IServiceProvider>().GetService(
              	typeof(IOrganizationServiceFactory)) as IOrganizationServiceFactory);
    }
  
		[DependencyProvider("User")]
    public IOrganizationService UserOrgService
    {
      get => TryGet<IOrganizationService>(out var service)
        ? service
        : Set(OrgServiceFactory.CreateOrganizationService(Context.UserId));
    }
      
    [DependencyProvider("System")]
    public IOrganizationService SysOrgService
    {
      get => TryGet<IOrganizationService>(out var service)
        ? service
        : Set(OrgServiceFactory.CreateOrganizationService());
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

It is common to abstract common functionality into a base class and let the plugin types inherit the base class. All inherited plugins will have to the dependency providers in the base class. 

> [!Note]
>
> By addinng a few helper methods and your common dependency providers to the base class you can make your plugin types cleaner.

```csharp
public class PluginBase<TPlugin> : IPlugin where TPlugin : PluginBase<TPlugin>
{
  
  [DependencyProvider]
  public ITracingService TracingService
  {
    get => TryGet<ITracingService>(out var tracingService)
        ? tracingService
        : Set(Require<IServiceProvider>().GetService(
            typeof(ITracingService)) as ITracingService);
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
      TracingService.Trace("Unhandled Exception: " + ex.ToString());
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
    => DependencyScope<CleanAccountPostOperation>.Current.Require<T>();
  protected static T Require<T>(string name)
    => DependencyScope<CleanAccountPostOperation>.Current.Require<T>(name);

  protected static bool TryGet<T>(out T instance)
    => DependencyScope<CleanAccountPostOperation>.Current.TryGet(out instance);
  protected static bool TryGet<T>(string name, out T instance)
    => DependencyScope<CleanAccountPostOperation>.Current.TryGet(name, out instance);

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
            TracingService.Trace("Work has been done successfully.")
        }
    }
}
```

## Best Practices

- **Always call `CreateScope` at the start of `Execute`.** Use the `using` pattern to ensure everything is disposed at the end of execution.
- **Only access `[Dependency]` properties inside the `using (CreateScope(...)) { ... }` block.**
- **Do not add setters or instance fields** for dependencies; let the generator wire everything into the per-execution scope.
- **Keep plugins lean.** Put business logic into separate handler or service classes that receive their dependencies through constructors. This makes them fully unit-testable.
- **Use `[DependencyProvider]`** only for advanced overrides; otherwise rely on generated resolution.
- **Use `[Singleton]`** sparingly, only for immutable or thread-safe components like caches.

## Read Next

- [User Config and SecureConfig in Dependencies](User-Config-and-SecureConfig-in-Dependencies)
- [Writing a Plugin](writing-a-plugin)
- [Writing a Custom API](writing-a-custom-api)
- [Metadata Attributes](metadata-attributes)
