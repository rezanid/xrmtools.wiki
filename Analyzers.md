# Analyzers and code fixes

`XrmTools.Meta.Attributes` includes Roslyn analyzers that catch registration, dependency-scope, and early-bound entity problems during development.

## Diagnostic summary

| ID | Problem | Fix available |
| --- | --- | --- |
| `XrmTools001` | A property calls `Require<T>()` but is missing `[Dependency]`. | Adds `[Dependency]`. |
| `XrmTools002` | A dependency property has a `set` or `init` accessor. | Removes the setter or initializer. |
| `XrmTools003` | A `[Plugin]` class has neither or both `[Step]` and `[CustomApi]`. | Manual correction. |
| `XrmTools004` | Registration attributes are in an invalid order. | Manual correction. |
| `XrmTools005` | A dependency property is accessed outside a reachable `CreateScope`. | Move access into a guaranteed scope. |
| `XrmTools006` | An asynchronous step uses `PreValidation` or `PreOperation`. | Change stage or execution mode. |
| `XrmTools010` | An assembly with `Entity`-derived types lacks `[assembly: ProxyTypesAssembly]`. | Add the assembly attribute; batch fix is supported where offered. |

## Dependency property rules

Compliant dependency properties are getter-only and marked explicitly:

```csharp
[Dependency]
ITracingService Tracing => Require<ITracingService>();
```

Read them only within an execution path guaranteed to have an active scope:

```csharp
public void Execute(IServiceProvider serviceProvider)
{
    using (CreateScope(serviceProvider))
    {
        Tracing.Trace("Started.");
    }
}
```

If a helper can be called both inside and outside a scope, dependencies read by that helper may still be reported because safe access is not guaranteed.

## Plugin declaration rules

A plugin type represents one of two registration shapes:

```csharp
[Plugin]
[Step("Create", "account", Stages.PreOperation,
    ExecutionMode.Synchronous)]
public partial class AccountCreate : IPlugin
{
}
```

```csharp
[Plugin]
[CustomApi("contoso_DoSomething")]
public partial class DoSomethingApi : IPlugin
{
}
```

Do not combine `[Step]` and `[CustomApi]` on the same plugin type. Keep `[Plugin]` first and each `[Image]` after its owning step.

## Async stage rule

Dataverse supports asynchronous registered steps in `PostOperation`. Use synchronous mode for `PreValidation` and `PreOperation`.

## Proxy types rule

When a project declares classes derived from `Microsoft.Xrm.Sdk.Entity`, add:

```csharp
using Microsoft.Xrm.Sdk.Client;

[assembly: ProxyTypesAssembly]
```

This tells the SDK that the assembly contains early-bound proxy types.

## Configure analyzer severity

Use normal Roslyn configuration in `.editorconfig` when a team needs a different severity:

```ini
[*.cs]
dotnet_diagnostic.XrmTools005.severity = error
```

Suppress a diagnostic only after confirming the code intentionally follows a safe alternative pattern.

## Next steps

- [Dependency injection](Dependency-Injection)
- [Registration attributes](Registration-Attributes)
- [Generate typed entities](Typed-Entities)
