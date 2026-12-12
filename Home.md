# Xrm Tools documentation

Xrm Tools makes Power Platform development feel native in Visual Studio. It keeps plugin and Custom API registration beside the code, adds Dataverse-aware IntelliSense, generates repetitive C# for you, and brings common deployment and solution tasks into the IDE.

Use this documentation if you build plugins, Custom APIs, FetchXML queries, early-bound entities, or Dataverse solutions with Xrm Tools. It describes the developer experience; it does not cover building the extension itself.

## Choose where to start

| I want to… | Start here |
| --- | --- |
| Install Xrm Tools and connect Visual Studio | [Getting started](Getting-Started) |
| Create and deploy my first plugin | [Write a plugin](Writing-a-Plugin) |
| Add Xrm Tools to existing plugins | [Migrate existing plugins](Migrate-plugins-to-Xrm-Tools) |
| Build a Custom API in C# | [Write a Custom API](Writing-a-Custom-API) |
| Document Custom API HTTP contracts | [Generate OpenAPI specifications](Generating-OpenAPI-Specifications) |
| Write, run, and export FetchXML queries | [Write FetchXML queries](Writing-FetchXML-Queries) |
| Inspect plug-in executions and exceptions | [Plugin Trace Explorer](Plugin-Trace-Explorer) |
| Generate early-bound table classes | [Generate typed entities](Typed-Entities) |
| Work with a Dataverse solution project | [Dataverse solution projects](Dataverse-Solution-Projects) |
| Build TypeScript or JavaScript web resources | [Build web resources](Building-Web-Resources) |
| Understand generated files and dependencies | [How Xrm Tools works](How-Xrm-Tools-Works) |

## What Xrm Tools adds to Visual Studio

- Registration-as-code for plugins, steps, images, and Custom APIs.
- Environment-aware completion for messages, tables, columns, solutions, and APIs.
- Developer-visible `.g.cs` code-behind files for plugins, APIs, FetchXML, and early-bound entities.
- Reflection-free, generated dependency wiring for plugins.
- File- or project-level plugin registration and project-level unregistration.
- A FetchXML editor with offline validation, Dataverse completion, query preview, and export. Use the same query files from the CLI or generate C# execution methods.
- Project and item templates for common Power Platform development tasks.
- Dataverse Explorer for browsing plugin registrations and table metadata.
- Plugin Trace Explorer for filtering, inspecting, and navigating plug-in trace logs.
- `.cdsproj` creation and lifecycle commands backed by the Power Platform CLI.
- MSBuild integration for npm-based TypeScript and JavaScript web resources.
- Roslyn analyzers, code fixes, and refactorings for common mistakes and migration tasks.

## A good Visual Studio citizen

Xrm Tools is a development-time tool:

- It does not require administrator privileges or send telemetry.
- It does not require a particular plugin base class or framework.
- Generated code is visible in your project and can be reviewed in source control.
- The attribute package contributes source to your compilation rather than a runtime assembly dependency.
- Your compiled plugins continue to work if another developer does not have the extension installed.

> [!NOTE]
> Developers without the extension can build the project and use another deployment tool. They will not receive Xrm Tools IntelliSense, on-save code generation, or Visual Studio registration commands.

## Learn the model

Xrm Tools treats source code as the intended state of plugin registration. The extension reads the attributes in your project, compares them with the selected Dataverse environment, and applies the required changes. See [How Xrm Tools works](How-Xrm-Tools-Works) before adopting Xrm Tools across an existing codebase.

## Get help

If a command or generated file does not behave as expected, start with [Troubleshooting](Troubleshooting). For defects and feature requests, [open an issue](https://github.com/rezanid/xrmtools/issues).
