[[_TOC_]]

# Registering Plugins

Developing a plugin doesn’t end with writing code – you must register the plugin in the Dataverse environment so that it actually executes. With Xrm Tools, the registration process is integrated into Visual Studio, meaning you can register or update plugins with a right-click, without using the separate Plugin Registration Tool.

## Registering a single plugin

If you have just created or modified one plugin class and want to register it:

1. **Right-click** on the C# file containing the plugin class in **Solution Explorer**.
2. Choose **Register Plugin(s)** from the context menu.

<img src="https://github.com/user-attachments/assets/20bd65f7-2bbf-4598-8381-c27548225a8b" alt="Screenshot of context menu of CS file in Visual Studio Solution Explorer" width=450 />

This command will build the project (if it’s not up to date) and then connect to the Current Environment. Xrm Tools will compare the plugin(s) defined in that file with what’s already registered in the environment. For example for classical plugins:

* If the assembly is not yet registered, it will create a new assembly record.
* It will register the plugin type(s) (the classes with `[Plugin]`) in that file.
* It will create or update the steps and images as defined by your attributes.
* It will delete steps and images of the plugin type if they don't exit anymore.
* All these operations happen **in a single transaction**. If any step fails (for example, a security role issue or a missing dependency in Dataverse), the entire operation rolls back, leaving the environment unchanged (still in its last known good state).

After the operation, a Visual Studio Output pane will typically show what actions were taken (e.g., “Assembly updated, Step X created/updated”). If your .cs file contained multiple plugin classes, all of them are processed by that one “Register Plugin(s)” action on the file.

>  [!NOTE]
>
> If the file contains more than one plugin class, the context menu action will register *all* of them. This is usually convenient – e.g., if you have a plugin file with a base class and a nested plugin class or multiple related plugins, you can register them together.

## Registering all plugins in a project

If you want to register every plugin in the project (for example, on initial deployment of a new plugin library or after making changes across multiple plugin classes), you can:

1. **Right-click** on the **project** in Solution Explorer (the project that contains your plugins).
2. Select **Register Plugin(s)** from the context menu.

<img src="https://github.com/user-attachments/assets/5c67ee94-cc77-43e2-abb0-4d4c82a6eebb" alt="Screenshot of context menu of project in Visual Studio Solution Explorer" width=500 />

When you run the register command at the project level, Xrm Tools will:

- Build the project if needed.
- Go through all plugin classes in the project (all classes with the `[Plugin]` attribute) and ensure they are registered in the Current Environment. This includes creating the assembly if not present, and creating/updating all plugin types, steps, and images as necessary.
- Just like the single plugin case, everything is done in one transaction for classical plugins. If something fails, none of the changes are applied (so you won’t end up with a partially registered assembly or half-created steps).

**What Xrm Tools handles automatically during registration:**

- It checks if the assembly in the environment needs to be updated (e.g., if you changed the version number or added new plugins). It will upload the new assembly if required.
- It adds any new plugin types (classes) that aren’t registered yet, and updates existing ones if needed.
- It adds new steps or updates existing steps (for example, if you changed a step’s filtering attributes or stage, Xrm Tools will apply those changes).
- If you removed a `[Step]` attribute from code, Xrm Tools will detect that and can remove the corresponding registration from the server.
- All operations occur within one Dataverse transaction for consistency.

Using these integrated registration features means you can write code, hit save (to generate code), build, and deploy to Dataverse all from Visual Studio. This tight loop can greatly speed up development and testing of plugins.

> [!NOTE]
>
> If you need your plugin registrations to be in a specific solution other thant the preferred solution of the environment, you can add a `[Solution("Your-Solution-Unique-Name")]`. Read more about it in [Assigning a Solution to Registrations](assigning-a-solution-to-registrations).