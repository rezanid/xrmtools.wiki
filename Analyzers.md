# XrmTools analyzers and code fixes

This document describes the Roslyn analyzers and code fixes shipped in `XrmTools.Analyzers`. They focus on plugin dependency properties (`Require<T>()` facades), plugin type attributes, and dependency scope usage.

## Analyzer summary

| ID | Title | Trigger | Code fix |
| --- | --- | --- | --- |
| `XrmTools001` | Dependency property doesn't have `[Dependency]` attribute | A plugin property calls `Require<T>()` in its getter but is missing `[Dependency]`. | Adds `[XrmTools.Meta.Attributes.Dependency]` to the property. |
| `XrmTools002` | Dependency property should not have a setter | A dependency property declares a `set` or `init` accessor. | Removes `set`/`init` accessors, keeps `get`. |
| `XrmTools003` | Plugin type has invalid attribute combination | A plugin type has `[Plugin]` but has neither (or both) `[Step]` and `[CustomApi]`. | None. |
| `XrmTools004` | Plugin attribute order is invalid | `[Plugin]` appears after `[Step]`/`[CustomApi]`, or `[Image]` appears before the first `[Step]`. | None. |
| `XrmTools005` | Dependency property accessed outside `CreateScope` | A dependency property is read outside a `CreateScope(serviceProvider)` scope that is reachable from `Execute`. | None. |
| `XrmTools006` | Step attribute has invalid stage and mode combination | A `[Step]` uses `ExecutionMode.Asynchronous` together with `Stages.PreValidation` or `Stages.PreOperation`. | None. |
| `XrmTools010` | Assembly missing ProxyTypesAssemblyAttribute | An assembly contains classes that derive from `Microsoft.Xrm.Sdk.Entity` but is missing `[assembly: ProxyTypesAssemblyAttribute]`. | None. |

## `XrmTools001` - Missing `[Dependency]`

**Trigger**: A plugin dependency property is detected when its getter invokes `Require<T>()` (no arguments). The property must be annotated with `[Dependency]`.

**Noncompliant**

```csharp
public sealed class MyPlugin : PluginBase
{
    public string Foo => Require<string>();
}
```

**Compliant**

```csharp
public sealed class MyPlugin : PluginBase
{
    [XrmTools.Meta.Attributes.Dependency]
    public string Foo => Require<string>();
}
```

**Code fix**: Adds `[XrmTools.Meta.Attributes.Dependency]` to the property.

## `XrmTools002` - Setter/init on dependency property

**Trigger**: A dependency property declares a `set` or `init` accessor.

**Noncompliant**

```csharp
public sealed class MyPlugin : PluginBase
{
    [XrmTools.Meta.Attributes.Dependency]
    public string Foo
    {
        get => Require<string>();
        set { }
    }
}
```

**Compliant**

```csharp
public sealed class MyPlugin : PluginBase
{
    [XrmTools.Meta.Attributes.Dependency]
    public string Foo
    {
        get => Require<string>();
    }
}
```

**Code fix**: Removes `set`/`init`, keeping only `get`.

## `XrmTools003` - Invalid plugin attribute combination

**Trigger**: A plugin type has `[Plugin]` but has neither (or both) `[Step]` and `[CustomApi]`.

**Noncompliant**

```csharp
[XrmTools.Meta.Attributes.Plugin]
public sealed class MyPlugin : PluginBase
{
}
```

```csharp
[XrmTools.Meta.Attributes.Plugin]
[XrmTools.Meta.Attributes.Step]
[XrmTools.Meta.Attributes.CustomApi]
public sealed class MyPlugin : PluginBase
{
}
```

**Compliant**

```csharp
[XrmTools.Meta.Attributes.Plugin]
[XrmTools.Meta.Attributes.Step]
public sealed class MyPlugin : PluginBase
{
}
```

```csharp
[XrmTools.Meta.Attributes.Plugin]
[XrmTools.Meta.Attributes.CustomApi]
public sealed class MyPlugin : PluginBase
{
}
```

## `XrmTools004` - Invalid plugin attribute order

**Trigger**: `[Plugin]` must appear before `[Step]`/`[CustomApi]`. For step plugins, `[Image]` must come after the first `[Step]`.

**Noncompliant**

```csharp
[XrmTools.Meta.Attributes.Step]
[XrmTools.Meta.Attributes.Plugin]
public sealed class MyPlugin : PluginBase
{
}
```

```csharp
[XrmTools.Meta.Attributes.Plugin]
[XrmTools.Meta.Attributes.Image]
[XrmTools.Meta.Attributes.Step]
public sealed class MyPlugin : PluginBase
{
}
```

**Compliant**

```csharp
[XrmTools.Meta.Attributes.Plugin]
[XrmTools.Meta.Attributes.Step]
[XrmTools.Meta.Attributes.Image]
public sealed class MyPlugin : PluginBase
{
}
```

## `XrmTools005` - Dependency access outside `CreateScope`

**Trigger**: Dependency properties (properties that call `Require<T>()` in their getter) must only be read within a `CreateScope(serviceProvider)` scope that is reachable from `Execute`.

**Noncompliant**

```csharp
public sealed class MyPlugin : PluginBase
{
    [XrmTools.Meta.Attributes.Dependency]
    public string Dep => Require<string>();

    protected System.IDisposable CreateScope(System.IServiceProvider serviceProvider) => null;

    public override void Execute(System.IServiceProvider serviceProvider)
    {
        _ = Dep;
    }
}
```

**Compliant**

```csharp
public sealed class MyPlugin : PluginBase
{
    [XrmTools.Meta.Attributes.Dependency]
    public string Dep => Require<string>();

    protected System.IDisposable CreateScope(System.IServiceProvider serviceProvider) => null;

    public override void Execute(System.IServiceProvider serviceProvider)
    {
        using (CreateScope(serviceProvider))
        {
            _ = Dep;
        }
    }
}
```

If a helper method is reachable both inside and outside a scope, any dependency reads inside that helper will still be flagged because the access is not guaranteed to be scoped.

## `XrmTools006` - Invalid step stage and mode combination

**Trigger**: A `[XrmTools.Meta.Attributes.Step]` attribute uses `ExecutionMode.Asynchronous` with `Stages.PreValidation` or `Stages.PreOperation`. This is checked across all supported `StepAttribute` constructor overloads, and also when `Mode` is overridden as a named argument.

**Noncompliant**

```csharp
[XrmTools.Meta.Attributes.Plugin]
[XrmTools.Meta.Attributes.Step("Create", XrmTools.Meta.Attributes.Stages.PreValidation, XrmTools.Meta.Attributes.ExecutionMode.Asynchronous)]
public sealed class MyPlugin : PluginBase
{
}
```

```csharp
[XrmTools.Meta.Attributes.Plugin]
[XrmTools.Meta.Attributes.Step("Update", "account", XrmTools.Meta.Attributes.Stages.PreOperation, XrmTools.Meta.Attributes.ExecutionMode.Asynchronous)]
public sealed class MyPlugin : PluginBase
{
}
```

```csharp
[XrmTools.Meta.Attributes.Plugin]
[XrmTools.Meta.Attributes.Step("Update", XrmTools.Meta.Attributes.Stages.PreOperation, XrmTools.Meta.Attributes.ExecutionMode.Synchronous, Mode = XrmTools.Meta.Attributes.ExecutionMode.Asynchronous)]
public sealed class MyPlugin : PluginBase
{
}
```

**Compliant**

```csharp
[XrmTools.Meta.Attributes.Plugin]
[XrmTools.Meta.Attributes.Step("Create", XrmTools.Meta.Attributes.Stages.PreValidation, XrmTools.Meta.Attributes.ExecutionMode.Synchronous)]
public sealed class MyPlugin : PluginBase
{
}
```

```csharp
[XrmTools.Meta.Attributes.Plugin]
[XrmTools.Meta.Attributes.Step("Create", XrmTools.Meta.Attributes.Stages.PostOperation, XrmTools.Meta.Attributes.ExecutionMode.Asynchronous)]
public sealed class MyPlugin : PluginBase
{
}
```

## `XrmTools010` - Missing `[assembly: ProxyTypesAssemblyAttribute]`

**Trigger**: An assembly contains one or more classes that derive from `Microsoft.Xrm.Sdk.Entity` but does not declare the `[assembly: ProxyTypesAssemblyAttribute]` attribute.

**Noncompliant**

```csharp
// No [assembly: ProxyTypesAssemblyAttribute]

public class Account : Microsoft.Xrm.Sdk.Entity
{
    public Account() : base("account") { }
}
```

**Compliant**

```csharp
[assembly: Microsoft.Xrm.Sdk.Client.ProxyTypesAssemblyAttribute()]

public class Account : Microsoft.Xrm.Sdk.Entity
{
    public Account() : base("account") { }
}
```

**Note**: This analyzer runs at compilation end and reports the diagnostic on the first entity type found (by source location). Assemblies that define entity types (typically generated by CrmSvcUtil or similar tools) should declare this attribute to indicate they contain proxy types for the Dynamics 365 SDK.
