Creating a new plugin with Xrm Tools is straightforward and unlinke the traditional approach requires almost no manual manual work. The Xrm Tools extension allows you to define the entire plugin in code – including when it should run and what data it needs – so you don’t have to jump between the code editor, Plugin Registration Tool, and web UI.

Before writing a plugin, make sure you’ve followed the [Initial Setup](Initial-Setup); as a reminder: 

1. Current environment is set.
3. Make sure you are using the modern PackageReference for NuGet packages and not packages.config file. To upgrade, right-click on your packages.config file and select **Migrate packages.config to PackageReference...**.
2. The following NuGet packages are installed.

   * [XrmTools.Meta.Attribute](https://www.nuget.org/packages/XrmTools.Meta.Attributes) (Mandatory)
   * [PolySharp](https://www.nuget.org/packages/PolySharp) (Recommended)

> [!Note]
>
> To know more about upgrading from packages.config to PackageReference, please refer to [Migrate from packages.config to PackageReference]( )https://learn.microsoft.com/en-us/nuget/consume-packages/migrate-packages-config-to-package-reference)


## Creating a plugin

1. **Add a new class** to your plugin project: In Solution Explorer, right-click your project (or a folder within it) and choose **Add > Class…**. Give it a meaningful name that includes “Plugin” (this is recommended for clarity – e.g., *AccountUpdatePlugin.cs* or *ContactCreatePlugin.cs*).

2. Open the new class file. Make the class **partial** (this allows Xrm Tools to generate another part of the class in a separate file). Also, inherit from `IPlugin` (the interface from Microsoft.Xrm.Sdk). Then add the `[Plugin]` attribute above the class declaration. Your class might start like:

   ```csharp
   using Microsoft.Xrm.Sdk;
   using XrmTools.Meta.Attributes;
   
   [Plugin]
   public partial class ContactCreatePlugin : IPlugin
   {
       public void Execute(IServiceProvider serviceProvider)
       {
           // To be implemented
           throw new InvalidPluginExecutionException("Execute not implemented");
       }
   }
   ```

   The [Plugin] attribute with no parameters is fine – it will use the class name as the name of the plugin when registering. (You can optionally specify properties like **Description** in `[Plugin]` if you want a more detailed description in the registration.)

3. Next, add at least one `[Step]` attribute to the class to define when this plugin should run. For example, if this plugin should run on the **Create** of a Contact (before the operation, synchronously), you might add:

   ```csharp
   [Plugin]
   [Step("Create", "contact", "firstname,lastname,description", Stages.PreOperation, ExecutionMode.Synchronous)]
   public partial class ContactCreatePlugin : IPlugin { ... }
   ```

Here we’ve specified:

- Message: `"Create"`
- Entity: `"contact"`
- Filtering Attributes: `"firstname,lastname,description"` (the plugin will only fire if at least one of these fields is in the input; this is optional – you could pass an empty string or null to not filter by attributes). These attributes will also be available in Target as typed properties when you save.
- Stage: `Stages.PreOperation` (runs before the main operation is committed, inside the transaction)
- ExecutionMode: `ExecutionMode.Synchronous` (runs in real-time as part of the transaction; could also be Asynchronous for background operations)

You can add multiple `[Step]` attributes if the plugin should handle multiple events. For example, you might handle both Create and Update with one plugin class by adding two Step attributes.

4. If your plugin needs a Pre-Image or Post-Image, add an `[Image]` attribute *immediately after the Step it corresponds to*. For instance, continuing the example, if on Create we want a Post-Image of the contact’s firstname, lastname, and description fields, we could do:

   ```csharp
   [Plugin]
   [Step("Create", "contact", "firstname,lastname,description", Stages.PreOperation, ExecutionMode.Synchronous)]
   [Image(ImageTypes.PostImage, "firstname,lastname,description")]
   public partial class ContactCreatePlugin : IPlugin { ... }
   ```

   You can specify **ImageTypes.PreImage** or **PostImage** depending on your needs. Ensure the image attribute comes after the step it relates to (if you have multiple steps, images will attach to the last step defined above them).

5. Implement the plugin’s Execute method (from IPlugin). At minimum, put in a basic implementation so the project compiles. If you plan to use code generation for typed entities and DI, you can just throw an exception or leave it empty for now. For example, as above, we threw an `InvalidPluginExecutionException` to indicate it’s not yet implemented. After we generate code, we will fill this in.

At this point, your plugin class is defined with the necessary attributes. It should resemble:

```csharp
using Microsoft.Xrm.Sdk;
using XrmTools.Meta.Attributes;

namespace MyPlugins
{
    [Plugin]
    [Step("Create", "contact", "firstname,lastname,description", Stages.PreOperation, ExecutionMode.Synchronous)]
    [Image(ImageTypes.PostImage, "firstname,lastname,description")]
    public partial class ContactCreatePlugin : IPlugin
    {
        public void Execute(IServiceProvider serviceProvider)
        {
            throw new InvalidPluginExecutionException("Execute not implemented");
        }
    }
}
```

Notice how little we had to do manually: we didn’t have to look up any message names or entity logical names outside of Visual Studio.

**Xrm Tools IntelliSense:** While typing the [Step] attribute, you’ll notice that Xrm Tools enhances IntelliSense:

* When typing the message name (the first argument, e.g., `"Create"`), IntelliSense shows a list of valid messages (Create, Update, Delete, etc.) so you can pick one instead of remembering the exact string.
* After the message, when typing the entity name, IntelliSense lists entity logical names available in the environment *that support that message*. For example, if you chose “Create”, it will list all entities (tables) where a Create message is applicable. You can start typing “cont…” and it will suggest “contact”. It even provides filters for Standard vs. Activity vs. Virtual entities via quick shortcuts.
* For filtering attributes, IntelliSense will list the fields of the entity you specified. Additionally, different kinds of suggestions might be color-coded for clarity (for instance, attribute names might appear in a different color or italics to distinguish them from other text).

<div style="overflow-x: auto; white-space: nowrap;">
  <img src=".media/screenshots/plugin-intellisense-messages.png" alt="attribute auto-completion screenshot" width=450 />
  <img src=".media/screenshots/plugin-intellisense-entities.png" alt="attribute auto-completion screenshot" width=450 />
</div>

*Visual Studio IntelliSense showing Xrm Tools helping with Step attribute parameters. In this example, after selecting the* **Create** *message, IntelliSense suggests entity names like* **contact** *and others, filtered to those relevant to a Create. Notice the icons at the bottom for filtering entity types (Standard, Activity, Virtual, Elastic); you can toggle these or use keyboard shortcuts* (<kbd>Alt</kbd> +  <kbd>S</kbd>, <kbd>Alt</kbd> +  <kbd>A</kbd>, <kbd>Alt</kbd> +  <kbd>V</kbd>, <kbd>Alt</kbd> +  <kbd>E</kbd>) *to narrow the suggestions. Similarly, when adding filtering attributes, the suggested attribute names will be listed and visually distinguished, making it easy to pick the right ones.*

<img src=".media/screenshots/plugin-intellisense-attributes.png" alt="Screenshot of Intellisense in Visual Studio for filtering attributes" width=600 />

By taking advantage of these IntelliSense enhancements you will avoid typos in message/entity names and they let you discover metadata directly while coding.

## Enabling Code Generation in a Plugin

So far, we’ve written the basic plugin class with attributes. Xrm Tools can now use those attributes to **generate boilerplate code** that saves you time. This includes code for:

- Strongly-typed **Target** and **Image** properties (based on the entity and attributes in the Step/Image definitions).
- Wiring for **dependency injection** (the `InjectDependencies` method).
- Utility methods for **Custom APIs** (if `[CustomApiRequest]`/`[CustomApiResponse]` are present, it generates methods to get the request data and set the response).
- The code generation is entirely based on Scriban templates that your can easily customize in your projects.

To trigger code generation for a plugin class, do the following:

1. **Enable plugin code generation**: In Solution Explorer, right-click the C# file that contains your plugin class, and select **Plugin code generation**. This tells Xrm Tools that this file should undergo code generation according to the plugin template. You’ll notice the plugin icon in the menu gets highlighted indicating code generation is enabled.

   <img src=".media/screenshots/plugin-codegen-enable.png" alt="Screenshot of context menu in Visual Studio showing Set as definition... highlighted in the list." width=350 />

2. **Save the file** (Ctrl+S). On saving, Xrm Tools will:

   - Read the attributes in your class (e.g., `[Step]`, `[Image]`).
   - Connect to the Current Environment to fetch any needed metadata (like the definition of the Contact entity and the schema names for `firstname`, `lastname`, etc.).
   - Use its Scriban templates to generate a partial class with additional code.
   - Add this generated code as a new file nested under your plugin file in Solution Explorer. For example, you’ll see **ContactCreatePlugin.Generated.cs** appear underneath *ContactCreatePlugin.cs*.

   <img src=".media/screenshots/plugin-code-generated.png" alt="screenshot of code, generated by XRM Tools" width=800 />

   *Example of generated code (partial) for a plugin. The \*.Generated.cs file contains code that Xrm Tools creates – you typically should not edit this file, as it will be regenerated whenever you save the main plugin file.*

The first time you do this in a project, Xrm Tools will also create a **CodeGenTemplates** folder in your project, populated with default templates (files ending in .sbncs). These are the templates used to generate code. They are customizable – we’ll discuss that in Advanced Topics – but you don’t need to touch them for now.

3. **Implement your plugin logic using generated code**: Now that code is generated, you can open the *.Generated.cs file to see what’s been added. You should see, for example, inside ContactCreatePlugin.Generated.cs:

- A property like `public Contact Target { get; }` – this is your typed target entity.
- A property like `public Contact PostImage { get; } `– this is your post-image.
- The `InjectDependencies(IServiceProvider)` method (if any [Dependency] attributes were present; in our current example, we didn’t have one yet).
- The `Initialize(IServiceProvider)` or similar setup code that populates Target and PostImage from the context. You will need to call this method before using any of the properties in the partial classes generated.

The fact that you get two method, one for initialization and another for depdendency injection is intentional. This is to let you opt-in to depdency injection if you like. You can of course modify the code generation template "Plugin.sbncs" to call `InjectDependencies` from `Initialize`.

Now replace the placeholder logic in your Execute method with actual business logic. For example:

```csharp
public void Execute(IServiceProvider serviceProvider)
{
    // This call was generated to initialize Target and images
    Initialize(serviceProvider);

    // Use the generated Target property (which is a Contact with specified attributes)
    Target.Description = $"Hello {Target.FirstName} {Target.LastName}!";

    // For example, setting a description on create
    // If there was a PreImage, we could access it via PreImage property (read-only)
}
```

In the above snippet, `Target` is a strongly-typed Contact entity. We set its Description based on the FirstName and LastName. This is much cleaner than how you would do it without Xrm Tools (which would involve casting the context InputParameters[“Target”] to Entity, then to contact, etc.).

4. **Save the file again**. Every time you save the plugin file, Xrm Tools will regenerate the .Generated.cs to reflect any changes in your attributes or method signatures. You’ll notice that your manual changes in the Execute method remain intact (since that’s in your partial part), and the generated part updates separately. **Do not edit** the .Generated.cs file directly – treat it as a build artifact (like a designer file). If you need to change something about the generated code, either adjust your attributes or, for advanced scenarios, customize the template.

After writing your plugin code, you can build and use **[Register Plugin(s)](registering-plugins)** to deploy it to your environment for testing.

**Summary of code generation benefits:** By using Xrm Tools code generation, you got a Target typed as Contact and a PostImage typed as Contact without writing any extra code. You also got a robust dependency injection mechanism set up if you needed it, and if this were a Custom API, you’d have methods to get request data easily. This saves time and reduces errors, letting you focus on business logic.

> [!NOTE]
>
> If you need your plugin registrations to be in a specific solution other thant the preferred solution of the environment, you can add a [Solution("Your-Solution-Unique-Name")]. Read more about it in [Assigning a Solution to Registrations](assigning-a-solution-to-registrations).

## Read Next:

* [Dependency Injection](Dependency-Injection)
* [Writing a Custom API](writing-a-custom-api)
* [Metadata Attributes](metadata-attributes)