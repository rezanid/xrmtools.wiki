# Dependency injection

Xrm Tools generates explicit dependency construction code for each plugin. Resolution uses direct C# calls rather than runtime reflection, and each execution owns an isolated dependency scope.

## Enable dependency generation

1. Make the plugin class `partial`.
2. Enable **Plugin code generation** on its file.
3. Declare dependency properties.
4. Save and inspect the generated `.g.cs` file.
5. Create a scope in `Execute` before reading any dependency property.

## Use Dataverse services

Declare getter-only properties with `[Dependency]`:

```csharp
[Dependency]
IPluginExecutionContext Context => Require<IPluginExecutionContext>();

[Dependency]
IOrganizationServiceFactory ServiceFactory =>
    Require<IOrganizationServiceFactory>();

[Dependency]
ITracingService Tracing => Require<ITracingService>();
```

Use them inside `CreateScope`:

```csharp
public void Execute(IServiceProvider serviceProvider)
{
    using (CreateScope(serviceProvider))
    {
        Tracing.Trace("Execution started for {0}.", Context.MessageName);
    }
}
```

`Require<T>()` throws when a dependency cannot be resolved. `TryGet<T>(out var value)` returns `false` instead.

## Provide a customized instance

Use `[DependencyProvider]` when creation requires plugin-specific logic:

```csharp
[DependencyProvider]
IOrganizationService OrganizationService =>
    TryGet<IOrganizationService>(out var existing)
        ? existing
        : Set(ServiceFactory.CreateOrganizationService(null));
```

The provider caches the created service in the current scope. Use `SetAndTrack` instead of `Set` for a custom disposable dependency that should be disposed with the scope.

## Use named dependencies

Names distinguish several instances of the same type:

```csharp
[DependencyProvider("CallingUser")]
IOrganizationService CallingUserService =>
    TryGet<IOrganizationService>("CallingUser", out var existing)
        ? existing
        : Set(
            "CallingUser",
            ServiceFactory.CreateOrganizationService(Context.UserId));
```

A consumer requests that instance through an attributed constructor parameter:

```csharp
public sealed class AccountWriter
{
    private readonly IOrganizationService service;

    public AccountWriter(
        [Dependency("CallingUser")] IOrganizationService service)
    {
        this.service = service;
    }
}
```

## Resolve custom services

Declare an interface dependency on the plugin:

```csharp
[Dependency]
IAccountWriter AccountWriter => Require<IAccountWriter>();
```

When the concrete service can be identified, Xrm Tools generates constructor calls and recursively resolves its constructor parameters. Review the generated dependency graph in `.g.cs`; generation failures are easier to diagnose there than at plugin runtime.

## Select a constructor

If a service has several constructors, mark the intended one:

```csharp
public sealed class AccountWriter : IAccountWriter
{
    [DependencyConstructor]
    public AccountWriter(
        ITracingService tracing,
        IOrganizationService service)
    {
        // ...
    }

    public AccountWriter()
    {
    }
}
```

Without `[DependencyConstructor]`, generation chooses an eligible constructor using its built-in selection rules. Marking one explicitly makes the dependency graph stable and reviewable.

## Scope rules

- Create one scope for each plugin execution.
- Access dependencies, `Target`, and generated images only inside the scope.
- Do not add setters to dependency properties.
- Do not store scope-resolved instances in static state.
- Keep plugin classes thin and put testable business logic in ordinary services.

The analyzers report missing `[Dependency]`, setters, and access outside a reachable `CreateScope`. See [Analyzers and code fixes](Analyzers).

<!-- VIDEO PLACEHOLDER
Title: Generated dependency injection for a plugin
Suggested length: 120–180 seconds
Show: add SDK dependencies, create a custom service with constructor dependencies, inspect generated construction code, and use it inside CreateScope.
-->

> [!TIP]
> **Video placeholder — Follow the generated dependency graph.** Emphasize that the wiring is explicit C# and scoped per execution.

## Next steps

- [Use plugin configuration](Plugin-Configuration)
- [Use plugin base classes](Using-Base-Classes-for-Plugins)
- [Generated code reference](Generated-Code-Reference)
