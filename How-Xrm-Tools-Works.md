# How Xrm Tools works

Xrm Tools combines a source-only NuGet package with a Visual Studio extension. Understanding that division makes generated files, deployment, and team workflows much easier to reason about.

## The two parts

### `XrmTools.Meta.Attributes`

Install the `XrmTools.Meta.Attributes` NuGet package in projects that use Xrm Tools metadata. Its source generator contributes the following to the compilation:

- Registration and code-generation attributes such as `[Plugin]`, `[Step]`, `[Image]`, `[CustomApi]`, and `[Entity]`.
- Supporting enums used by those attributes.
- Dependency-scope types when the project references the Dataverse SDK.
- Roslyn analyzers and code fixes.

The generated attribute types are `internal` by default and do not add a runtime Xrm Tools assembly dependency. See [Code-generation settings](Code-Generation-Settings) if the types must be public.

### The Visual Studio extension

The extension includes the Xrm Tools CLI, which handles Dataverse sign-in and connections and powers the OData language server. You use the Visual Studio toolbar to choose an environment.

The extension provides:

- Metadata-aware IntelliSense and refactorings.
- Visual Studio commands, templates, and Dataverse Explorer.
- Plugin and Custom API registration.
- Design-time code generation from C#, FetchXML, and Dataverse metadata.
- Dataverse solution project operations.

## From attributes to registration

For a plugin, the normal flow is:

1. Add `[Plugin]`, followed by one or more `[Step]` and `[Image]` attributes.
2. Use the toolbar to select the target environment.
3. Save a code-generation-enabled file when you want updated code-behind.
4. Run **Register Plugin(s)** on the file or project.
5. Xrm Tools builds when necessary, compares code with Dataverse, and applies the required registration changes.

Project-level registration treats code as the intended state. If registered plugin types are no longer present in the compiled assembly, Xrm Tools can prompt before removing those registrations.

## Code-behind files

Xrm Tools uses Visual Studio single-file generators. Saving an enabled input file produces a sibling `.g.cs` file nested under it, such as:

```text
ContactUpdatePlugin.cs
└── ContactUpdatePlugin.g.cs
```

These files can contain typed target and image properties, request/response helpers, dependency-scope wiring, early-bound entities, or FetchXML execution methods.

> [!WARNING]
> Do not edit `.g.cs` files. Change the definition, metadata attributes, or Scriban template and regenerate instead.

Unlike the attribute source generator, code-behind generation happens in Visual Studio at development time. The generated `.g.cs` files are ordinary project files and may be committed so builds do not depend on the extension being installed.

## Metadata and the active environment

Completion, augmentation, preview, refactoring, and registration all use the environment selected in the Xrm Tools toolbar. Before saving generated code or registering anything, check the environment name in the dropdown.

Xrm Tools keeps profiles on your machine. Solution and project scopes can remember the environment URL in shared or user-specific settings. Credentials are not written into solution or project files. See [Manage environments](Environment-Management).

## Templates

Plugin, entity, and FetchXML code generation is based on Scriban templates. Xrm Tools chooses the most specific available template:

1. A `.sbncs` file beside the input with the same base filename.
2. The relevant template in a project-level `CodeGenTemplates` folder.
3. The relevant template in a solution-level `CodeGenTemplates` folder.
4. The template included with the installed extension.

See [Customize code-generation templates](Customizing-Code-Generation-Templates) for the complete workflow.

## Next steps

- [Getting started](Getting-Started)
- [Plugin code generation](Plugin-Code-Generation)
- [Register plugins](Registering-Plugins)
- [Registration attributes](Registration-Attributes)
