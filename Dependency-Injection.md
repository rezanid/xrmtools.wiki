**Xrm Tools provides a simple, fast, and reflection-free Dependency Injection (DI) system** for Dataverse plugins. It achieves this via code generation and attributes, ensuring that no reflection is needed at runtime and keeping plugin execution efficient.

**Why use Xrm Tools’ DI model?** Some key advantages include:
- **No Reflection** – The injected assignments are done via generated code, so there are no runtime Type lookups or Invoke calls.
- **High Performance** – Dependencies are provided through direct property setters or via constructor calls, making it as fast as hand-written wiring.
- **Explicit and Design-Time** – You declare dependencies with attributes, and the wiring is generated at design time. This makes it clear which services are needed and avoids hidden magic.
- **Opt-in** – Dependency scope creation is optional. If you want to use it, you call the scope creation method in your code. You can still choose not to use DI for certain plugins or parts of code.

## How It Works

**TL;DR:** Declare *getter‑only* properties with `[Dependency]` / `[Singleton]` that read from the per‑execution scope, then call `using (CreateScope(serviceProvider)) { … }` at the top of `Execute` and use your properties inside the block.

### 1) Declare dependency properties (getter‑only)
Properties are **non‑private, getter‑only**. The getter should call `Di<YourPlugin>.Require<T>()` (or `Di<YourPlugin>.TryGet<T>(out var _)`) to read from the current per‑execution scope.

```csharp
[Plugin]
[Step(...)]
public sealed class MyPlugin : IPlugin
{
    [Dependency]
    protected ITracingService Trace
    { 
      	get => DependencyScope<MyPlugin>.Current.Require<ITracingService>(); 
    }

    [Dependency]
    protected IPluginExecutionContext Context
    { 
      	get => DependencyScope<MyPlugin>.Current.Require<IPluginExecutionContext>();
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

- **[Dependency]** – Mark a **getter‑only** property that represents a service you want to consume. The getter should call `Di<YourPlugin>.Require<TService>()` (or `TryGet<TService>(out var)` if optional).

### `DependencyConstructorAttribute`

- **[DependencyConstructor]** – (Optional) Mark a constructor of your own classes to prefer it during graph building (when a type has multiple constructors with different dependencies). If not used, the first public constructor with the least arguments is assumed.

### `DependencyProviderAttribute`

- **[DependencyProvider]** – Mark a **getter‑only** property that exposes an externally provided instance to the graph (advanced override). The getter should return a value from `Di<YourPlugin>.TryGet<T>(out var value)`; if no override is provided in the scope it returns `null` and the generator falls back to the default resolution.

### `SingletonAttribute` Not Supported Yet

- **[Singleton]** – (Optional) Place alongside `[Dependency]` to indicate that the dependency is a long‑lived singleton (thread‑safe/immutable). The generator will resolve it from the singleton cache and still place it into the per‑execution scope for easy access.

## Example - using [DependencyProvider] and helper methods

```csharp
using Microsoft.Xrm.Sdk;

[Plugin]
[Step(...)]
public sealed class SamplePlugin : IPlugin
{
  	private static T Require<T>() 
      => DependencyScope<TPlugin>.Current.Require<T>();
  	private static bool TryGet<T>(out T value) 
      => DependencyScope<TPlugin>.Current.TryGet(out value);
  	private static T Set<T>(T instance) 
      => DependencyScope<TPlugin>.Current.Set(instance);
  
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



## Example - using base classes

It is common to abstract common functionality into a base class and let the plugin types inherit the base class. By adding a few helper methods and your common dependency providers to the base class you can make your plugin types cleaner.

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

    protected static T Require<T>()
      	=> DependencyScope<TPlugin>.Current.Require<T>();
    protected static bool TryGet<T>(out T value)
      	=> DependencyScope<TPlugin>.Current.TryGet(out value);
    protected static T Set<T>(T instance)
      	=> DependencyScope<TPlugin>.Current.Set(instance);
}
```

The SamplePlugin can inherit from the base class to becomes more readable

```csharp
using Microsoft.Xrm.Sdk;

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

The MyBusinessService can look like the following.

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



## Best Practices

- **Always call `CreateScope` at the start of `Execute`.** Use the `using` pattern to ensure everything is disposed at the end of execution.
- **Only access `[Dependency]` properties inside the `using (CreateScope(...)) { ... }` block.**
- **Do not add setters or instance fields** for dependencies; let the generator wire everything into the per-execution scope.
- **Keep plugins lean.** Put business logic into separate handler or service classes that receive their dependencies through constructors. This makes them fully unit-testable.
- **Use `[DependencyProvider]`** only for advanced overrides; otherwise rely on generated resolution.
- **Use `[Singleton]`** sparingly, only for immutable or thread-safe components like caches.

## Read Next

- [Writing a Plugin](writing-a-plugin)
- [Writing a Custom API](writing-a-custom-api)
- [Metadata Attributes](metadata-attributes)
