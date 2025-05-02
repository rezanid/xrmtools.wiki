# Dependency Injection

XrmTools VSIX offers a simple, fast, and reflection-free **dependency injection (DI)** system for Power Platform plugin development.
It is powered by attributes and code generation — optimized for plugin performance and debugging.

## Why this DI model?

- ✅ **No Reflection**
- ✅ **Fast**: Uses direct property and constructor access.
- ✅ **Explicit**: Dependencies are declared via attributes.
- ✅ **Optional**: You can call `InjectDependencies(IServiceProvider)` manually if needed.

## How It Works

You define your plugin classes normally, using attributes to mark properties that require injection. These properties can exist in your plugin class or in its dependencies.

When a dependency is instantiated, its own [Dependency] properties will also be resolved. If the dependency has a constructor with parameters, those parameters are also treated as injectable dependencies.

If there are multiple constructors, you can mark the one to use with [DependencyConstructor].

The code generator analyzes all required dependencies and emits an InjectDependencies(IServiceProvider) method that wires everything for you — fast and reflection-free.

## Attributes

### `DependencyAttribute`

Marks a property as a dependency to be injected.

```csharp
[Dependency]
public IAccountService AccountService { get; set; }
```

>  [!NOTE] 
>
> Properties must be `settable` and cannot be `private`.



### `DependencyConstructorAttribtue`

(Optional) Marks which constructor should be used for injection when multiple exist.

```csharp
[DependencyConstructor]
public MyPlugin(ITracingService tracer, IAccountService accountService)
{
  ...
}
```

If not specified, the first `public` constructor is used.



### `[DependencyProvider]`

Marks a property on the **root plugin class or its base class** as a pre-existing provider of a dependency.  
This prevents the code generator from trying to resolve it via `IServiceProvider`.

```csharp
[DependencyProvider]
public IAccountService AccountService { get; set; } = new MyAccountService();
```



## 🧪 Example Plugin

```csharp
public partial class PluginBase : IPlugin
{
  [DependencyProvider]
  public IAccountBusinessLogicService AccountBusinessLogic { get; private set; } = new MyAccountBusinessLogic();
  
  public Execute(IServiceProvider provider)
  {
    ExecuteInternal(LocalExecutionContext.Create(IServiceProvider));
  }
  
  protected internal virtual ExecuteInternal(ILocalContext context) { }
}

public class ContactPlugin : PluginBase
{
  [Dependency]
  public ITracingService Tracing { get; set; }

  [Dependency]
  public IAccountPersistenceService AccountPersistence { get; set; }

  protected internal override ExecuteInternal(ILocalExecutionContext content) 
  {
    InjectDependencies(context.ServiceProvider);
    ...
  }
}
```

Generated `InjectDependencies(IServiceProvider)`:

```csharp
protected void InjectDependencies(IServiceProvider serviceProvider)
{
  var tracingService = new TracingService(IServiceProvider);
  this.Tracer = tracingService;
  this.AccountPersistence = new AccountPersistenceService(tracingService, this.AccountBusinessLogic);
  //                                                                      ^ provided by base class
}
```



## 📌 Notes

- Only properties on the **plugin class or its base class** marked with `[DependencyProvider]` are reused.
- The generated code is fully static — no reflection or dynamic type lookups.
- You can safely combine **property and constructor injection**.



## 🛠 Advanced Tips

- You can share common services across plugins using a shared base class marked with `[DependencyProvider]`.
- You can extend the generator with custom logic for special types by customizing "DependencyInjection.sbncs" file that you will find under CodeGenTemplates directory in your project.



## Read Next

- [Write a Plugin](./write-a-plugin)
- [Write a Custom API](./write-a-custom-api)
- [Metadata Attributes](./metadata-attributes)
