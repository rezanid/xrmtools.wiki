Xrm Tools uses **Scriban** templates (a powerful templating language) to generate code. Scriban is a fast, powerful, safe and lightweight language that is very easy to learn. Scriban is also compatible with `liquid`, but it's richer and more powerful. To learn more about Scriban, please visit [Scriban GitHub Repo](https://github.com/scriban/scriban?tab=readme-ov-file#documentation).

## How does code generation work in Xrm Tools

Code generation is an opt-in feature in Xrm Tools. You can enable code generation for your plugins and entities in Visual Studio. After installing Xrm Tools, if you right click on any C# file in the Solution Explorer, you will notice the following two new commands in the context menu.

* Enable Xrm Plugin Code Generation
* Enable Xrm Entity Code Generation

<img src=".media/screenshots/plugin-codegen-enable.png" alt="Screenshot of context menu in Visual Studio showing Set as definition... highlighted in the list." width=350 />

Depending on whether your file contains a plugin or entities, you would choose one.

> [!NOTE]
>
> Enabling code generation for a plugin will also give you the ability to register that plugin individually. This can be very usefull when you are focused on a single plugin and want to quickly deploy only assembly and register just that plugin.

After you enable code generation for a C# file, each time you save the file, it will go through three stages:

1. Analysis
2. Augmentation
3. Code Generation

### Analysis

Xrm Tools will analyze your file to know the plugins or entities defined in that file and to discover the intention of your plugin based on the registration attributes, the type information, what are its dependencies (for potential dependency injection) and more. You can even inject some configuration to be used later on for code generation. All the information collected at this stage will create a meta model in memory.

### Augmentation

After knowing all about your plugin or entities, Xrm Tools will query the current environment to augment the information about your plugin with the metadata that can be usefull later for code generation. For example if your plugin is supposed to register on `Update` of `Account` and needs a `PreImage` with specific  attributes. All the metadata of Account and its attributes will be added to the meta model.

### Code Generation

At this stage, XrmTools will look for the most relevant plugin generation for your plugin or entity in the following order:

1. A template file with the exact name of your file, but with ".sbncs" extension.
2. A template file with the name "Plugin.sbncs" or "Entity.sbncs" under "CodeGenTemplates" folder in the project that your file belongs to.
3. A template file with the name "Plugin.sbncs" or "Entity.sbncs" under "CodeGenTemplates" folder in your solution.
4. The default template that comes with the current version of your Xrm Tools.

>  [!NOTE]
>
> The template matching process will give you the chance to customize the code generation plugin at any level and override it at a lower level. For example your can use the default template for all the projects, but customize it for a particular project.

When the template is foud the in-memory model that was built during analysis and augmentation will be injected into the template to generate a C# file.

<img src="./.media/diagrams/xrmtools-codegen-process.png" />

The result file will be nested under the input file with the same name as the input file but with ".Generated" suffix to make it easily noticable.

<img src="./.media/screenshots/xrmtools-codegen-codebehinds.png" alt="Screenshot of Solution Explorer showing two plugin files with their code-behind files" width=300/>

## Customizing Templates

If you need to customize code generation templates at your project or solution level, you can just right-click on the solution or project and select "Customize code generation templates" command. This will create the "CodeGenTemplates" at your desired level and all the templates under it.

## Resetting Templates

If you ever change your mind about customizing templates and wanted to go back, you can just delete the "CodeGenTemplates" folder.

If you just want to reset the templates at project or solution level, just to customize them again, you can right click on the project or solution and select "Reset code generation templates" command. This will just reset the file to their default in the current version of Xrm Tools.

> [!NOTE]
>
> When you customize the templates, you will not benefir from the future versions of the template that might come in later versions of Xrm Tools. Each time you update Xrm Tools, by resetting the templates you can update your templates you can get the latest files and use GIT to compare the changes and update your customized templates manually.

## Troubleshooting Templates

By reviewing the default templates you can learn a lot about the available values in the input model that's injected to them and this model is used to generate code. I recommend the following guidelines to keep your templates healthy and upgradable.

* Keep in mind that every time you save a file, your template code will be executed. When customizing templates be vary of the performance and Save different plugins to verify the impact.
* When customizing templates try to isolate your customizations so if you later want to upgrade them according to the latest versions of Xrm Tools, it is easy to do so by a simple GIT compare.

## Analyzing the Input Model

You might want to know what data is available for your template to generate code. You can easily ask Xrm Tools to store the input model as a JSON file beside your input file. To do so:

1. Go to Tools menu and select ":gear: Options..."
2. Scroll all the way down to the bottom and find Xrm Tools (or your could just type).
3. Increase the logging level to "Trace".

By increasing the logging level to Trace, each time you save a plugin or entities file, a JSON file will be generated that represent the in-memory model injected to your plugin.

> [!WARNING]
>
> Do not leave the logigging level at Trace. This will reduce the performance by generating more logs and also because of the expensive serialization the input model each time you save.

## Analyzing the Queries

In the same options you will notice another setting "Proxy" that forces Xrm Tools to use a proxy for all its communications without changing the proxy settings of your Visual Studio. You enter the address of Fiddler or any other HTTP debugging tool to review and intercept all the queries Xrm Tools does to discover more about it. 

## Read Next

- [Metadata Attributes](metadata-attributes)