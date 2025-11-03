If you haven't already, please read the [Dependency Injection](Dependency-Injection) first. You can rely on dependency injection to inject the configuration (secure or unsecure) into your dependencies. You just need to:
1. Add a getter-only `string` property with the name `Config` or `SecureConfig` to your class and return the configuration from the constructor of your plugin.
2. In the constructor of your service, add a string argument with the name `config` or `secureConfig`.

Example:

## Plugin

```csharp
[Plugin]
[Step("Create", "account", "name, description", Stages.PreOperation, ExecutionMode.Synchronous)]
public partial class AccountGreetingPlugin : IPlugin
{
    string _config;
    string _secureConfig;

    public AccountGreetingPlugin(string config, string secureConfig)
    {
        _config = config;
        _secureConfig = secureConfig;
    }
        
    string Config { get => _config; }
    string SecureConfig { get => _secureConfig;  }

    // The rest of the code
}
```

## Business Service

```csharp

public interface IBusinessService
{
    void DoWork();
}

public class BusinessService : IBusinessService
{
    public void BusinessService(string config, string secureConfig)
    {
    }

    public void DoWork()
    {
        // Business Logic goes here.
    }
}
```

## Read Next

- [Dependencies Injection](Dependency-Injection)