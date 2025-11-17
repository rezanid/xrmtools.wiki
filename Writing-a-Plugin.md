Creating a new plugin with Xrm Tools is straightforward and requires minimal work to setup. Xrm Tools lets you define your entire plugin — including when it should run and what data it needs — directly in code, so you avoid switching between the code editor, Plugin Registration Tool, and web UI.

## Prerequisites

Make sure you've completed the [Getting Started](Getting-Started); as a reminder: 

> [!NOTE]
> If you haven't already, please read the [Getting Started](Getting-Started) first. TL;DR:
> 1. Set the **Current Environment** in Visual Studio.
> 3. Make sure `XrmTools.Meta.Attribute` NuGet package is installed.

## Creating the Plugin Class

### 1. Add a Class and Annotate it

* **Create a new class** - right-click your project in Solution Explorer → **Add > Class…**
* Name it clearly (e.g., *ContactUpdatePlugin.cs*).
* Make the class **partial** and inherit from `IPlugin`.
* Add the `[Plugin]` attribute. You can optionally provide a description in the [Plugin] attribute if needed.
* Add the `[Step]` attribute to declare when and how your plugin is triggered.

```csharp
using Microsoft.Xrm.Sdk;
using XrmTools.Meta.Attributes;

[Plugin]
[Step("Update", "contact", "firstname,lastname,description", Stages.PreOperation, ExecutionMode.Synchronous)]
public partial class ContactUpdatePlugin : IPlugin
{
    public void Execute(IServiceProvider serviceProvider)
    {
        // To be implemented
        throw new InvalidPluginExecutionException("Execute not implemented");
    }
}
```
In the above example:
- Message: Operation (`"Update"`)
- Entity: Target entity (`"contact"`)
- Filtering Attributes: Optional, specifies fields triggering the plugin.
- Stage: At which stage in the execution pipeline your plugin executes (`Stages.PreOperation` )
- ExecutionMode: Synchronous vs Asynchronous.

### 2. Images (Optional)

Add `[Image]` immediately after `[Step]` to get Pre/Post Images for that step:

```csharp
[Plugin]
[Step("Update", "contact", "firstname,lastname,description", Stages.PreOperation, ExecutionMode.Synchronous)]
[Image(ImageTypes.PostImage, "firstname,lastname,description")]
public partial class ContactUpdatePlugin : IPlugin { ... }
```

#### 3. Implement Execute

You can implement the logic of your plugin like before. You can inherit from any base class of your own too. With the attribute that you have added to your plugin, you can now right-click on your project and register all your plugins that have these attributes in one go.

Xrm Tools can enhance your plugins development by enabling dependency injection and single plugin registration and more if you Enabling Code Generation for your plugin.

```csharp
public void Execute(IServiceProvider serviceProvider)
{
    throw new InvalidPluginExecutionException("Execute not implemented");
}
```

### Enhanced IntelliSense

While you have been typing in the editor of Visual Studio, you might have noticed that, Xrm Tools enhances IntelliSense:

- Suggests valid message/entity names.
- Lists fields for filtering attributes clearly along with helpful metadata.

<div style="overflow-x: auto; white-space: nowrap;">
  <img src=".media/screenshots/plugin-intellisense-messages.png" alt="attribute auto-completion screenshot" width=440 />
  <img src=".media/screenshots/plugin-intellisense-entities.png" alt="attribute auto-completion screenshot" width=440 />
</div>

_Visual Studio IntelliSense showing Xrm Tools helping with Step attribute parameters. In this example, after selecting the  **Create**  message, IntelliSense suggests entity names like **contact** and others, filtered to those relevant to a Create. Notice the icons at the bottom for filtering entity types (Standard, Activity, Virtual, Elastic); you can toggle these or use keyboard shortcuts* (<kbd>Alt</kbd> +  <kbd>S</kbd>, <kbd>Alt</kbd> +  <kbd>A</kbd>, <kbd>Alt</kbd> +  <kbd>V</kbd>, <kbd>Alt</kbd> +  <kbd>E</kbd>) to narrow the suggestions. Similarly, when adding filtering attributes, the suggested attribute names will be listed and visually distinguished, making it easy to pick the right ones. Keep in mind adding filtering attributes to a Create message is not useful._

<img src=".media/screenshots/plugin-intellisense-attributes.png" alt="Screenshot of Intellisense in Visual Studio for filtering attributes" width=600 />

### Enabling Code Generation

You can also enable code generation for your plugins, further enhancing plugin development experience and saving time. Learn how to [enable plugin code generation](Plugin-Code-Generation) next.

## Include your APIs in a Power Platform Solution
If you need your plugin registrations to be in a specific solution other than the preferred solution of the environment, you can add a `[assembly: Solution("Your-Solution-Unique-Name")]` to your `AssemblyInfo.cs` or any other `.cs` so all your plugins are assigned to your solution. Read more about it in [Solution Aware Plugins](solution‐aware-plugins).

## Read Next:

* [Plugin Code Generation](Plugin-Code-Generation)
* [Dependency Injection](Dependency-Injection)
* [Writing a Custom API](writing-a-custom-api)
* [Enabling Xrm Tools for Old Plugins](enabling-xrm-tools-for-old-plugins)
* [Registration Attributes](registration-attributes)
* [Solution Aware Plugins](solution‐aware-plugins)