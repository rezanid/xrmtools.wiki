[[_TOC_]]

# Write a Plugin

Before starting to write a plugin, make sure your have done the [Initial Setup](Initial-Setup.md); as a reminder: 

1. You need to set your current environment.
2. There are two NuGet packages that you need in your project before writing a plugin.

   * [XrmTools.Meta.Attribute](https://www.nuget.org/packages/XrmTools.Meta.Attributes) (Mandatory)

   * [PolySharp](https://www.nuget.org/packages/PolySharp) (Recommended)


## How to write a Plugin

Writing a plugin with Xrm Tools is easiler and requires less work than the traditional approach and it brings much more possibilities. Xrm Tools enables you to define and write a plugins purely in code. There is no going back and forth between Makers portal, Plugin Registration Tool or XRM Toolbox or the terminal when writing plugins. Lets write a simple plugin together so you learn the ropes.

1. In the Solution Explorer, right-click on the project and select "Manage NuGet Packages...".

3. Again in Solution Explorer, right-click on the project or any folder under it and select Add > New > Class (or simply <kbd>Shift</kbd> + <kbd>Alt</kbd> + <kbd>C</kbd>). I recommend naming your class something that includes "Plugin" in the name.

5. Make your class `partial` and add `Plugin` attribute to your class. This attribute informs Xrm Tools that this is a plugin and must be above all the other registration attributes.

   ```csharp
   [Plugin]
   public partial class ContactCreatePlugin
   {
   }
   ```

6. Next, we will add the `[Step]` attribute and that is where the magic starts happening! Try to add a Step attribute similar to the one below.

   ```csharp
   [Plugin]
   [Step("Create", "contact", "firstname,lastname,description", Stages.PreOperation, ExecutionMode.Synchronous)]
   public partial class ContactCreatePlugin
   {
   }
   ```

> [!NOTE]
>
> Noticed how the Intellisense helps you pick the right message or when you set the message, only the entities that support the message are displayed?

<div style="overflow-x: auto; white-space: nowrap;">
  <img src=".media/screenshots/plugin-intellisense-messages.png" alt="attribute auto-completion screenshot" style="display: inline-block; width: 500px; height: auto;" />
  <img src=".media/screenshots/plugin-intellisense-entities.png" alt="attribute auto-completion screenshot" style="display: inline-block; width: 500px; height: auto;" />
</div>



> [!NOTE]
>
> Did you notice those buttons at the bottom of the auto-completion for entities? You can use them to filter table types. ***S**tandard*, ***A**ctivity*, ***V**irtual*, and ***E**lastic* tables are available for filtering. You can also use shortcuts to apply them. 
>
> * <kbd>Alt</kbd> +  <kbd>S</kbd> for Standard
> * <kbd>Alt</kbd> +  <kbd>A</kbd> for Activity
> * <kbd>Alt</kbd> +  <kbd>V</kbd> for Virtual
> * <kbd>Alt</kbd> +  <kbd>E</kbd> for Elastic

You will get a similar experience when entering filtering attributes. Look how those names are colored differently so you can distinguish them easily.

<img src="/Volumes/[C] Windows 11/Users/reza/source/repos/rezanid/xrmtools/.media/screenshots/plugin-intellisense-attributes.png" alt="Screenshot of Intellisense in Visual Studio for filtering attributes" width=600 />

7. At this point your plugin code should look like the following.

   ```csharp
   using Microsoft.Xrm.Sdk;
   using System;
   using XrmTools.Meta.Attributes;
   
   namespace XrmGenTest;
   
   [Plugin]
   [Step("Create", "contact", "firstname,lastname,description", Stages.PreOperation, ExecutionMode.Synchronous)]
   public partial class ContactCreatePlugin : IPlugin
   {
       public void Execute(IServiceProvider serviceProvider)
       {
           throw new NotImplementedException();
       }
   }
   
   ```

In the above code I also implemented the IPlugin interface to make this a real plugin, but we will implement the actual code in the next section.

## Code generation in a Plugin

Once you add attributes to a plugin class, Xrm Tools knows more about your intentions so it can help you even more. For example it can generate the boiler-plate code you need in your plugin with features like typed Target and Dependency Injection if you need it. To enable code generation for your plugin follow the instructions below.

1. Make sure the name of your plugin file has the word "Plugin" in it. The casing doesn't matter.

2. Make sure that your plugin class is a `partial` class. Just like the one we created in [How to write a Plugin](#how-to-write-a-Plugin).

3. Right-click on your plugin file in the Solution Explorer and select "Set as plugin definition".

   <img src="/Volumes/[C] Windows 11/Users/reza/source/repos/rezanid/xrmtools/.media/screenshots/plugin-setdefinition.png" alt="Screenshot of context menu in Visual Studio showing Set as definition... highlighted in the list." width=400 />

4. Now you just need to save your code. Just press <kbd>Ctrl</kbd> + <kbd>S</kbd> to save the file that contains your plugin class.

Every time you save the plugin file, XRM Tools reads the attributes and the name of your class, retrieves all the necessary metadata from the environment, finds the best matching template and finally sends everything to the code generator. The generated code for your plugin will be nested under the plugin so you can always find it.

<img src="/Volumes/[C] Windows 11/Users/reza/source/repos/rezanid/xrmtools/.media/screenshots/plugin-code-generation.png" alt="screenshot of code, generated by XRM Tools" width=800 />

The first time you set a C# file as plugin definition, XRM Tools will generate code generation templates in CodeGenTemplates folder under your project. You can easily customize these files to your liking. The language used in these templates is called Scriban, a modern, fast and safe templating language which is more capable than Liquid that you might be familiar with. It will take a couple hours to learn this simple language. You can read more about it here: [Scriban Language](https://github.com/scriban/scriban/blob/master/doc/language.md)

Let's write some code for our code generated plugin. You just need to add one line to the plugin that we built in [Write a Plugin](#write-a-plugin)

```csharp
using Microsoft.Xrm.Sdk;
using System;
using XrmTools.Meta.Attributes;

namespace XrmGenTest;

[Plugin]
[Step("Create", "contact", "firstname,lastname,description", Stages.PreOperation, ExecutionMode.Synchronous)]
public partial class ContactCreatePlugin : IPlugin
{
    public void Execute(IServiceProvider serviceProvider)
    {
        Target.Description = $"Hello {Target.FirstName} {Target.LastName}!";
    }
}
```

You will notice that your plugin has a Target property which is a typed entity with all the filtering attributes you defined in your StepAttribute. There is a lot more to it. I let you read and discover for your self. You can even add an ImageAttribute to receive for example a PreImage property whith all the attributes you define, but read-only so you don't change their values by mistake.

You will find the generated code, nested under your plugin file. If you plugin file is called "Plugin.cs", the generated code will be in a file called "Plugin.Generated.cs".

## Suggested Next Reading

* [Metadata Attributes](metadata-attributes.md)
* [Write a Custom API](write-a-custom-api.md)