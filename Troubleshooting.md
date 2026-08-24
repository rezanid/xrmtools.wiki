# Troubleshooting

Start by checking the active environment in the Xrm Tools toolbar and the **Xrm Tools** pane in **View > Output**. Most failures come from environment selection, authentication, project detection, compilation, or stale generated output.

## Installation and command visibility

### The Xrm Tools toolbar is missing

Right-click the Visual Studio toolbar area and enable **Xrm Tools**. If it is not listed:

1. Open **Extensions > Manage Extensions > Installed**.
2. Confirm Xrm Tools is enabled.
3. Restart Visual Studio.
4. Confirm Visual Studio 2022 is version 17.14 or later.

### Plugin commands are missing

Xrm Tools shows plugin commands for projects marked as Xrm Tools plugin projects or files that look like plugin definitions.

1. Confirm `XrmTools.Meta.Attributes` is installed and restored.
2. Rebuild the project so its `IsXrmToolsPlugin` build property is available.
3. Confirm the selected file contains a plugin type or has plugin code generation enabled.
4. Reload the project if the package was installed while the solution was open.

## Authentication and environments

### No environment is selected

Open the toolbar dropdown and select an environment. If none exist, choose **Manage Environments…** and add the development URL.

### Authentication repeatedly prompts or fails

1. Open **Manage Environments…** from the toolbar.
2. Test the environment.
3. Confirm the URL, tenant, client ID, and redirect URI when explicitly configured.
4. Confirm an application user and security roles exist for client-secret or certificate authentication.
5. Restart Visual Studio after changing an environment variable used by `{env:...}`.
6. Confirm the Windows Credential Manager entry and token spelling for `{cred:...}`.

Use a URL-only connection for interactive development unless the organization requires application authentication.

### A shared solution URL is unfamiliar

Use the **Add Environment** action in the information bar. It opens the manager with the detected URL prefilled. Environment names and authentication remain local to the developer.

## IntelliSense and refactorings

### Dataverse suggestions are empty

1. Confirm the active environment.
2. Ensure the attribute resolves to the type from `XrmTools.Meta.Attributes`.
3. Place the cursor inside a supported string argument.
4. Refresh Dataverse Explorer or switch environments to refresh metadata context.
5. Review Output for Web API or authentication errors.

### A new table, column, solution, or API is missing

Refresh the environment metadata context after publishing the Dataverse change. Completion reflects published metadata visible to the signed-in user.

### A migration refactoring is not offered

Confirm that:

- The caret is on `[Plugin]`, `[CustomApi]`, `[RequestProxy]`, or `[ResponseProxy]` as appropriate.
- The type resolves semantically and the project builds.
- The matching deployed type or message exists in the active environment.
- The registered plugin type’s full name matches the C# type.

## Generated code

### No `.g.cs` file appears

1. Right-click the input and enable **Plugin code generation** or **Entity code generation**, or confirm the `.fetch` file uses the Xrm Tools generator.
2. Save the input.
3. Right-click it and run **Run Custom Tool** if Visual Studio exposes the command.
4. Fix compilation or attribute-analysis errors shown in Output.
5. Confirm the active environment can read the required metadata.

### Generated code is stale

Save the definition after changing attributes or nested types. If the change is in a base class or another file, run the custom tool on each affected definition explicitly.

### Generated code does not compile

- Read the first compiler error in the `.g.cs` file, then fix the definition or template rather than editing generated output.
- Confirm registration attributes use logical Dataverse names.
- Confirm nullable annotations and project language version support the definition.
- Add `[assembly: ProxyTypesAssembly]` for early-bound entity projects.
- Check for name collisions and configure `[CodeGenNameCollisionSuffix]`.
- If templates are customized, temporarily move the override or reset templates and regenerate.

### Inspect the generation model

Temporarily set **Logging Level** to `Trace`, save the input, and inspect the generated `.model.json` beside it. Return logging to `Information` afterward.

## Plugin registration

### The project does not build

Xrm Tools stops before registration when the Visual Studio build fails. Fix build errors and retry.

### Registration targets the wrong environment

Stop and inspect the toolbar. Environment selection is the deployment target for registration, FetchXML preview, metadata generation, and solution commands.

### Project registration proposes unexpected deletions

Cancel the dialog. Check that:

- Every expected plugin source file is included in the project.
- Conditional compilation has not removed types.
- The correct configuration was built.
- The Dataverse assembly is not intentionally shared by another project.

Use file-level registration while migrating a partial registration set.

### Registration is rejected by Dataverse

Review the detailed Output entry for missing privileges, invalid step combinations, duplicate API names, package requirements, or solution membership errors. Xrm Tools rolls back a failed classical registration transaction.

### Unregister is unavailable for a file

Unregistration is a project-level assembly or package operation. Select the plugin project and use **Unregister from Dataverse**.

## FetchXML

### Preview does not run

Check **Tools > Options > Xrm Tools > FetchXML**:

- Preview must be enabled.
- Manual mode requires the preview’s execute action.
- On-save mode requires saving the document.
- The active environment must be authenticated.

### XSD validation is missing

Restore `XrmTools.Meta.Attributes` and build once so the package copies `.xrmtools/schemas/Fetch.xsd`. Confirm the query’s `xsi:noNamespaceSchemaLocation` points to the correct relative path.

### Parameter preview fails

Give value parameters and `<param>` fragments valid defaults for preview, or use manual execution only after supplying a testable query shape.

## Dataverse Explorer

### The tree is empty or outdated

Confirm the active environment, then use **Refresh**. Expand an assembly or table before searching its children because some data loads on demand.

### Selecting a plugin does not find source

Enable **Synchronize with Solution Explorer** in General settings. The deployed assembly name and plugin type’s fully qualified name must match an open project and source type.

## Dataverse solution projects

### PAC CLI is not found

Install or update the Power Platform CLI and confirm `pac help` works in a normal developer terminal. Restart Visual Studio so it receives the updated executable path.

### PAC authentication uses the wrong profile

Confirm the toolbar environment. Xrm Tools selects or creates a PAC profile for that URL before environment-dependent commands.

### A `.cdsproj` command cannot resolve paths

Build or evaluate the project and inspect:

- `SolutionRootPath`
- `SolutionPackageZipFilePath`
- `SolutionPackageMapFilePath`

Paths may be relative to the `.cdsproj` directory. Confirm the selected project SDK supplies the expected properties.

### Re-clone would remove local changes

Cancel, commit or stash local changes, then retry. Re-clone intentionally replaces the evaluated solution root with a fresh Dataverse clone.

## Collect useful diagnostics

When reporting an issue, include:

- Xrm Tools version and Visual Studio version.
- Project style and target framework.
- Whether the problem affects one file or every project.
- The command or editor action used.
- Relevant Output text with URLs, tenant data, tokens, and secrets removed.
- A minimal attribute or FetchXML example when possible.

Do not attach connection strings containing resolved secrets or trace models containing sensitive environment metadata.
