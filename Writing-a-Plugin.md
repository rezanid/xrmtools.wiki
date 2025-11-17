Creating a new plugin with Xrm Tools is straightforward and requires minimal work to setup. Xrm Tools lets you define your entire plugin — including when it should run and what data it needs — directly in code, so you avoid switching between the code editor, Plugin Registration Tool, and web UI.

> [!NOTE]
> If you haven't already, please read the [Getting Started](Getting-Started) first. TL;DR:
>
> 1. Set the **Current Environment** in Visual Studio.
> 3. Make sure `XrmTools.Meta.Attribute` NuGet package is installed.

## Prefer a Video?
If you prefer you can watch the following walkthrough video in YouTube: [How to register Power Platform plugin from Visual Studio](https://youtu.be/6E2AE8vrEbI)

## Creating the Plugin Class

With Xrm Tools, you are still creating a standard Power Platform plugin. The only difference is you add the registration steps as attributes to your plugin. In other words, to create a plugin:
1. [Define the Plugin and its Steps](#1-define-the-plugin-and-its-steps)
2. [Optionally add Images](#2-optionally-add-images)
3. [Implement Execute](#3-implement-execute)

### 1. Define the Plugin and its Steps

To write a plugin, you will first define a class, make it partial, implement `IPlugin` interface, add `[Plugin]` on it. Then add a `[Step]` attribute **right after the `[Plugin]`**. For example:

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
- `[Plugin]` has no parameters, so the plugin will have the name "ContactUpdatePlugin".
- `[Step]` has the following arguments:  
  - Message: "Update" operation
  - PrimayEntity: "contact" which will be the `Target` of the plugin.
  - FilteringAttributes: "firstname,lastname,description"
  - Stage: will be `PreOperation`.
  - ExecutionMode:  will be Synchronous (vs Asynchronous).
- The plugin class is `partial` which allows the [code generation](Plugin-Code-Generation) to be enabled later on.

There are many other parameters you can set in the registration attributes. They mirror what is available in Microsoft's Plugin Registration Tool.

### 2. Optionally add Images
Add `[Image]` immediately after `[Step]` to declare Pre/Post Images for that step:

```csharp
[Plugin]
[Step("Update", "contact", "firstname,lastname,description", Stages.PreOperation, ExecutionMode.Synchronous)]
[Image(ImageTypes.PostImage, "firstname,lastname,description")]
public partial class ContactUpdatePlugin : IPlugin { ... }
```

### 3. Implement Execute

You can implement the logic of your plugin like before. Either implement the `IPlugin` directly or [using a base class](Using-Base-Classes-for-Plugins).

## Registering Plugins
When you are ready to register your plugins, you can right-click on your project and select "Register Plugins(s)" in one go. This will connect to your environment and check if the plugins in your project exist and reviews the current state of their registrations. Then it will create a single transaction to deploy your assembly and plugins. In case of dependent assemblies, there will be more than one transaction.

> [!NOTE]
> You can check the Output window to see the important logs. You can also increase the level of logging in the Tools -> Options.

## Enabling Code Generation

You can also enable code generation for your plugins. Enabling code generation enables features like dependency injection. It has the side effect of letting you register a single plugin as well. Learn how to [enable plugin code generation](Plugin-Code-Generation) next.

## Enhanced IntelliSense

While you have been typing in the editor of Visual Studio, you might have noticed that, Xrm Tools enhances IntelliSense:

- Suggests valid message/entity names.
- Lists fields for filtering attributes clearly along with helpful metadata.

<div style="overflow-x: auto; white-space: nowrap;">
  <img src=".media/screenshots/plugin-intellisense-messages.png" alt="attribute auto-completion screenshot" width=440 />
  <img src=".media/screenshots/plugin-intellisense-entities.png" alt="attribute auto-completion screenshot" width=440 />
</div>

_Visual Studio IntelliSense showing Xrm Tools helping with Step attribute parameters. In this example, after selecting the  **Create**  message, IntelliSense suggests entity names like **contact** and others, filtered to those relevant to a Create. Notice the icons at the bottom for filtering entity types (Standard, Activity, Virtual, Elastic); you can toggle these or use keyboard shortcuts* (<kbd>Alt</kbd> +  <kbd>S</kbd>, <kbd>Alt</kbd> +  <kbd>A</kbd>, <kbd>Alt</kbd> +  <kbd>V</kbd>, <kbd>Alt</kbd> +  <kbd>E</kbd>) to narrow the suggestions. Similarly, when adding filtering attributes, the suggested attribute names will be listed and visually distinguished, making it easy to pick the right ones. Keep in mind adding filtering attributes to a Create message is not useful._

<img src=".media/screenshots/plugin-intellisense-attributes.png" alt="Screenshot of Intellisense in Visual Studio for filtering attributes" width=600 />

## Include your Plugins in a Power Platform Solution
If you need your plugin registrations to be in a specific solution other than the preferred solution of the environment, you can add a `[assembly: Solution("Your-Solution-Unique-Name")]` to your `AssemblyInfo.cs` or any other `.cs` so all your plugins are assigned to your solution. Read more about it in [Solution Aware Plugins](solution‐aware-plugins).

## Read Next:

* [Plugin Code Generation](Plugin-Code-Generation)
* [Dependency Injection](Dependency-Injection)
* [Writing a Custom API](writing-a-custom-api)
* [Enabling Xrm Tools for Old Plugins](enabling-xrm-tools-for-old-plugins)
* [Registration Attributes](registration-attributes)
* [Solution Aware Plugins](solution‐aware-plugins)