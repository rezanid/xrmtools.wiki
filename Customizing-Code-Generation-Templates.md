# Customize code-generation templates

Xrm Tools generates plugin, entity, global option-set, and FetchXML code with Scriban templates. Override templates when your team needs different base classes, naming, helper methods, output shapes, or conventions.

## Before customizing

Open the generated `.g.cs` file and confirm the desired result cannot be achieved with an attribute or project setting. Template overrides become code your team must review and update when Xrm Tools changes its default templates.

## Template selection order

For plugin, entity, and FetchXML generation, Xrm Tools selects the first available template:

1. A file-specific `.sbncs` beside the input file.
2. The relevant template in the project’s `CodeGenTemplates` folder.
3. The relevant template in the solution’s `CodeGenTemplates` folder.
4. The default template installed with Xrm Tools.

The main defaults are:

| Output | Main template |
| --- | --- |
| Plugin and Custom API code-behind | `Plugin.sbncs` |
| Early-bound entity definitions | `Entity.sbncs` |
| Shared global option sets | `GlobalOptionSets.sbncs` |
| FetchXML execution code | `FetchXml.sbncs` |

Main templates include smaller templates for individual column types, targets, images, step inputs, and dependency injection.

## Customize a project or solution

Right-click the project or solution and use the Xrm Tools template commands to create its `CodeGenTemplates` folder. Xrm Tools copies the current defaults into that scope.

Edit only the templates required by your convention. Keeping unrelated defaults unchanged makes later comparison easier.

## Override one definition file

Place a template beside the input with the same base name and the `.sbncs` extension:

```text
NormalizeAccountName.cs
NormalizeAccountName.sbncs
```

This is useful for an exceptional plugin without changing generation across a project.

## Inspect the input model

Set **Tools > Options > Xrm Tools > General > Logging Level** to `Trace`, then save a generated-code-enabled input. Xrm Tools writes the analysis model as JSON beside the input so you can inspect the values available to Scriban.

> [!WARNING]
> Return logging to `Information` after inspecting the model. Trace-level serialization and extra files can slow repeated saves and expose metadata that should not be committed unintentionally.

The high-level model combines:

- C# syntax and symbols discovered during analysis.
- Registration attributes and code-generation settings.
- Dataverse metadata retrieved from the active environment.
- Input-file and project configuration.

## Reset templates

Use **Reset code generation templates** on the project or solution to replace customized copies with defaults from the installed Xrm Tools version. Compare changes in Git and reapply intentional customizations.

Deleting an override makes Xrm Tools fall back to the next template scope.

## Maintainable customization practices

- Keep changes small and comment the reason, not the Scriban syntax.
- Test a representative synchronous plugin, asynchronous plugin, Custom API, entity file, and FetchXML query.
- Include nullable-enabled and older-language projects if your repository supports both.
- Compare regenerated output before committing a new Xrm Tools version.
- Avoid expensive template loops or repeated transformations because generation runs on save.

<!-- VIDEO PLACEHOLDER
Title: Override a Scriban template safely
Suggested length: 120–180 seconds
Show: create project templates, inspect a trace model, make one naming change, regenerate two files, and compare the diff before resetting.
-->

> [!TIP]
> **Video placeholder — Customize and upgrade a template.** Include the Git comparison workflow that keeps overrides maintainable.

## Next steps

- [Generated code reference](Generated-Code-Reference)
- [Code-generation settings](Code-Generation-Settings)
- [Troubleshooting generated code](Troubleshooting#generated-code)
