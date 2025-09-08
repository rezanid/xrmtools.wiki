**Xrm Tools provides a simple, fast, and reflection-free Dependency Injection (DI) system** for Dataverse plugins. It achieves this via code generation and attributes, ensuring that no reflection is needed at runtime and keeping plugin execution efficient. Make sure you have read [Dependency Injection](Dependency-Injection) to understand how the mechanism works.

As you may already know, configuration and secure configuration is passed to plugins through constructor methods by Power Platform. To receive them you will need a constructor in your plugin to receive two string parameters.

```csharp
public class MyPlugin : IPlugin
{
  public string Config { get; set; }
  public string SecureConfig { get; set; }
  public MyPlugin(string cofig, string secureConfig)
  {
    Config = config;
    SecureConfig = secureConfig;
  }
}
```

If you assign them to properties to string properties with the names `Config` and `SecureConfig` they will receive special treatment from Dependency Injection - just like the following example.

```csharp
public class MyPlugin : IPlugin
{
  public string Config { get; set; }
  public string SecureConfig { get; set; }
  
  [Dependency]
  public IBusinessService { get => Require<IBusinessService>(); }
  
  public MyPlugin(string cofig, string secureConfig)
  {
    Config = config;
    SecureConfig = secureConfig;
  }
}

public class MyBusinessService : IBusinessService
{
  public MyBusinessService(string config)
}
```

If you need to name your constructor parameter differently, just add a [Dependency("Config")] to inform the DI, which config should be passed to its constructor.

```csharp
public class MyPlugin : IPlugin
{
  public string Config { get; set; }
  public string SecureConfig { get; set; }
  
  [Dependency]
  public IBusinessService { get => Require<IBusinessService>(); }
  
  public MyPlugin(string cofig, string secureConfig)
  {
    Config = config;
    SecureConfig = secureConfig;
  }
}

public class MyBusinessService : IBusinessService
{
  public MyBusinessService(
    [Dependency("Config")]string foo, 
    [Dependency("SecureConfig")]string bar)
}
```



## Read Next

- [Dependency Injection](Dependency-Injection)
- Metadata Attributes](metadata-attributes)
