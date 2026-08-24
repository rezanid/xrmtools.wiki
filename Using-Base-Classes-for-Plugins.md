# Use plugin base classes

Xrm Tools does not require a base class. If your project already centralizes tracing, exception handling, or service providers in one, generated code can reuse inherited members instead of duplicating them.

## Keep registration on the concrete type

Put `[Plugin]`, `[Step]`, `[Image]`, and `[CustomApi]` on the concrete plugin:

```csharp
public abstract class PluginBase : IPlugin
{
    public void Execute(IServiceProvider serviceProvider)
    {
        try
        {
            ExecuteCore(serviceProvider);
        }
        catch (InvalidPluginExecutionException)
        {
            throw;
        }
        catch (Exception exception)
        {
            throw new InvalidPluginExecutionException(
                "The plugin could not complete.", exception);
        }
    }

    protected abstract void ExecuteCore(IServiceProvider serviceProvider);
}

[Plugin]
[Step("Update", "account", "name", Stages.PreOperation,
    ExecutionMode.Synchronous)]
public partial class NormalizeAccountName : PluginBase
{
    protected override void ExecuteCore(IServiceProvider serviceProvider)
    {
        using (CreateScope(serviceProvider))
        {
            Target.Name = Target.Name?.Trim();
        }
    }
}
```

## Reuse dependency helpers

If a base class already defines compatible `Require`, `TryGet`, `Set`, `SetAndTrack`, entity-conversion helpers, or `CreateScope`, the default template detects those methods and avoids generating duplicates.

For per-concrete-plugin dependency scopes, a generic base class can expose helpers using its plugin type parameter. Compare generated output after changing signatures; the generator matches known method names and inheritance metadata.

## Provide inherited dependencies

Mark a base-class property with `[DependencyProvider]` when derived plugins should use the instance created by the base:

```csharp
public abstract class PluginBase : IPlugin
{
    [DependencyProvider]
    protected ITracingService Tracing =>
        TryGet<ITracingService>(out var existing)
            ? existing
            : throw new InvalidOperationException(
                "The tracing service has not been initialized.");

    // ...
}
```

Provider properties can be inherited. Dependencies and constructors declared on the concrete plugin and its relevant base types are included in analysis.

## Override scope creation intentionally

When the base class has a virtual `CreateScope(IServiceProvider)` with a compatible return value, generated code can override it, call the base implementation, and add the concrete plugin’s registrations.

Keep scope creation per execution and avoid storing services on a reused plugin instance. Dataverse may cache plugin instances and execute them concurrently.

## Next steps

- [Dependency injection](Dependency-Injection)
- [Plugin code generation](Plugin-Code-Generation)
- [Customize code-generation templates](Customizing-Code-Generation-Templates)
