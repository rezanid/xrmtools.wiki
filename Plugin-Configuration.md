# Use plugin configuration in dependencies

Dataverse passes unsecure and secure step configuration to a plugin constructor. Xrm Tools can make those values available to generated dependency wiring.

## Capture configuration in the plugin

Use the standard two-string plugin constructor and expose getter-only properties named `Config` and `SecureConfig`:

```csharp
[Plugin]
[Step("Update", "account", "name", Stages.PreOperation,
    ExecutionMode.Synchronous)]
public partial class ConfigureAccount : IPlugin
{
    private readonly string config;
    private readonly string secureConfig;

    public ConfigureAccount(string config, string secureConfig)
    {
        this.config = config;
        this.secureConfig = secureConfig;
    }

    string Config => config;
    string SecureConfig => secureConfig;

    [Dependency]
    IAccountPolicy Policy => Require<IAccountPolicy>();

    public void Execute(IServiceProvider serviceProvider)
    {
        using (CreateScope(serviceProvider))
        {
            Policy.Apply(Target);
        }
    }
}
```

## Receive configuration in a service

Constructor parameters named `config` and `secureConfig` receive the corresponding values:

```csharp
public sealed class AccountPolicy : IAccountPolicy
{
    private readonly string config;
    private readonly string secureConfig;

    public AccountPolicy(string config, string secureConfig)
    {
        this.config = config;
        this.secureConfig = secureConfig;
    }

    // ...
}
```

Use an explicit name when the parameter uses different terminology:

```csharp
public AccountPolicy(
    [Dependency("Config")] string policyJson,
    [Dependency("SecureConfig")] string signingKey)
{
    // ...
}
```

## Security guidance

- Treat secure configuration as sensitive even though the plugin receives it as a string.
- Do not trace configuration values or include them in exception messages.
- Keep parsing and validation deterministic so configuration errors fail with a useful non-secret message.
- Prefer structured configuration with a small, documented schema.

## Next steps

- [Dependency injection](Dependency-Injection)
- [Registration attributes](Registration-Attributes)
