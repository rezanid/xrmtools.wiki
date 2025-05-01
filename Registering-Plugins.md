[[_TOC_]]

# Registering Plugins

Developing a plugin doesn't end with writing code of course. Once your plugin is ready and it's passing all its unit tests you will need to register your plugin.With the attributes that you added to your plugin in [Write a Plugin](write-a-plugin.md) Xrm Tools can figure out what's needed and take care of the registration for you.

## Registering a single plugin

When you want to only register one plugin, for example when you have change the code that is affecting only one plugin and you need to test it in an environment, you just need to:

1. Right-click on the plugin file in the Solution Explorer.
2. From the context menu, select "Register Plugin(s)".

<img src="https://github.com/user-attachments/assets/20bd65f7-2bbf-4598-8381-c27548225a8b" alt="Screenshot of context menu of CS file in Visual Studio Solution Explorer" width=450 />

This will build the project only if needed, update the assembly and its types and finally register the plugins in the file you selected, all in one transaction. This means, should anything fail for any reason, all the changes will roll back to the previous stable state.

>  [!NOTE]
>
> If there are more than one plugin in the ".cs" file, all of them will be registered.

## Registering all plugins in a project

1. Right-click on the project that contains your plugin in the Solution Explorer.
2. From the context menu, select "Register Plugin(s)".

<img src="https://github.com/user-attachments/assets/5c67ee94-cc77-43e2-abb0-4d4c82a6eebb" alt="Screenshot of context menu of project in Visual Studio Solution Explorer" width=500 />

When running "Register plugin(s)" command either at project or file level, everything that's needed will be done automatically for you. For example:

* If you have not yet built the project or the build is not up to date with the latest changes, Xrm Tools will build your project.
* All the operations needed to register your plugin(s) in the current environment will be done for you, depending on the situation in the environment compared to your project, Xrm Tools will do the necessary.
* The entire registration will happen in one transaction meaning that if anything goes wrong you will not be left with a faulty registration and everything will be rolled back to previous stable state.