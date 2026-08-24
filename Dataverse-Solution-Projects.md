# Dataverse solution projects

Xrm Tools adds first-class Visual Studio support for `.cdsproj` projects. The context-menu commands use the Power Platform CLI (`pac`) behind the scenes and stream progress to a dedicated Output pane.

## Prerequisites

- Install the current Power Platform CLI and make `pac` available to Visual Studio.
- Select a Dataverse development environment in the Xrm Tools toolbar.
- Save the Visual Studio solution before adding a solution project.
- For clone and synchronization operations, sign in with an identity that can read and update solutions.

Xrm Tools finds or creates a PAC authentication profile for the active environment as needed.

## Choose the project SDK

Under **Tools > Options > Xrm Tools > General > Dataverse Solution Projects**, choose:

| SDK | Use |
| --- | --- |
| `AlbanianXrm.CDSProj.Sdk` | Recommended Xrm Tools default with a minimal `.cdsproj`. |
| `Microsoft.PowerApps.MSBuild.Solution` | PAC CLI’s generated project format. |

Choose the SDK before creating a project. Changing it later requires editing or recreating the `.cdsproj` intentionally.

## Add a solution project

Right-click the Visual Studio solution or a solution folder and select **Add > Dataverse Solution Project…**.

Choose one of two modes:

### Clone an unmanaged solution

1. Select **Clone an unmanaged solution from the active Dataverse environment**.
2. Choose an unmanaged solution from the list.
3. Confirm the destination and create the project.

Xrm Tools runs `pac solution clone`, finalizes the project format, and adds the resulting `.cdsproj` to the Visual Studio solution.

### Create an empty project

1. Select **Create an empty Dataverse solution project**.
2. Enter the project name.
3. Enter the publisher name and customization prefix.
4. Create the project.

Xrm Tools runs `pac solution init` and adds the project.

## Project commands

Right-click a `.cdsproj` project or an item inside it:

| Command | What it does |
| --- | --- |
| **Synchronize with Dataverse** | Runs solution synchronization against the active environment. A configured map file is passed when present. |
| **Import to Dataverse** | Builds the project if required and imports the generated solution into the active environment. |
| **Import and Open** | Builds and imports the Debug output, then opens the active environment in the browser. |
| **Pack** | Builds the project to create the solution package. |
| **Unpack** | Unpacks the evaluated solution zip into the project’s solution root, building first if the zip does not exist. |
| **Re-clone from Dataverse…** | Replaces the local solution content with a fresh clone of the same Dataverse solution. |

## Re-clone safely

**Re-clone from Dataverse…** replaces the contents of the evaluated solution root. Xrm Tools asks for confirmation and stages the clone before replacing the local content, but uncommitted local solution changes can still be lost.

> [!WARNING]
> Commit or stash local solution changes before re-cloning. Verify the active environment and solution unique name in the confirmation dialog.

The project file and files outside the evaluated solution root are left in place.

## Map files and evaluated paths

Xrm Tools evaluates these `.cdsproj` properties when running commands:

- `SolutionRootPath`
- `SolutionPackageZipFilePath`
- `SolutionPackageMapFilePath`

Relative values are resolved from the project directory. When a map file exists, clone, synchronization, pack, or unpack operations that support it use the evaluated path.

## Monitor PAC output

Open the Xrm Tools Dataverse solution Output pane to see the redacted command, environment, PAC output, and completion state. Sensitive PAC authentication values are not written to the displayed command.

<!-- VIDEO PLACEHOLDER
Title: Clone and synchronize a Dataverse solution project
Suggested length: 120–180 seconds
Show: select environment, add a .cdsproj by cloning an unmanaged solution, change a component file, synchronize, pack, and import.
-->

> [!TIP]
> **Video placeholder — Dataverse solution project lifecycle.** Use one small unmanaged solution to demonstrate clone, synchronize, pack, and import.

## Next steps

- [Manage environments](Environment-Management)
- [Solution-aware plugin registration](Solution-Aware-Plugins)
- [Build TypeScript and JavaScript web resources](Building-Web-Resources)
- [Troubleshooting solution projects](Troubleshooting#dataverse-solution-projects)
