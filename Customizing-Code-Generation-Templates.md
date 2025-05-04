Xrm Tools uses **Scriban** templates (a powerful templating language) to generate code. If you navigate to the CodeGenTemplates folder in your project (after generating code once), you’ll see files like:

- **Plugin.sbncs** – template for standard plugins
- **CustomApi.sbncs** – template for custom API plugins
- **DependencyInjection.sbncs** – template snippet for how dependencies are injected
- etc.

These templates are copied into your project so that you can modify them to suit your needs. For example:

- You might want every plugin to include some custom logging at the start of Execute. You could edit the Plugin template to insert a logging call.
- If you have certain dependency types that need special handling (say, a custom interface that isn’t resolved simply by new or by serviceProvider), you could tweak the DependencyInjection template to handle that differently.
- If you prefer different naming conventions for generated classes or members, you can adjust the templates.

The Scriban language is similar to other templating languages like Liquid. It supports loops, conditionals, etc., and Xrm Tools passes the environment metadata and your code’s metadata into it. Learning Scriban is beyond the scope of this guide, but you can refer to the [Scriban language documentation](https://github.com/scriban/scriban) for guidance. The templates provided are a great starting point – you can usually make small edits to achieve what you want.

When you save changes to templates, those changes will be used the next time you save a plugin file to regenerate code. This feature essentially allows you to extend Xrm Tools’ codegen to fit your project’s architecture or coding standards.