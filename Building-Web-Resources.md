# Build TypeScript and JavaScript web resources

`XrmTools.WebResources.Sdk` makes an npm-based Dataverse web-resource project participate in normal Visual Studio and MSBuild restore, build, rebuild, and clean operations. It also works as a project reference from Dataverse solution projects that use Solution Packager mapping.

## Create the project file

In the directory that contains `package.json`, create a project such as `WebResources.esproj`:

```xml
<Project Sdk="XrmTools.WebResources.Sdk/1.0.0">
</Project>
```

Use the current package version available to the project rather than assuming the example remains latest. The directory must contain a `package.json`.

## Define npm scripts

The default SDK mapping is:

| MSBuild operation | npm command |
| --- | --- |
| Restore on a developer machine | `npm install` |
| Restore in CI with `package-lock.json` | `npm ci` |
| Debug build | `npm run build:debug` |
| Release build | `npm run build:release` |
| Clean | `npm run clean` |

Example:

```json
{
  "scripts": {
    "build:debug": "vite build --mode development",
    "build:release": "vite build --mode production",
    "clean": "rimraf dist"
  }
}
```

Add the web-resource project to the Visual Studio solution and build it like any other project.

## Customize commands and output

Override SDK defaults in the project:

```xml
<Project Sdk="XrmTools.WebResources.Sdk/1.0.0">
  <PropertyGroup>
    <NpmRestoreCommand>npm ci</NpmRestoreCommand>
    <NpmBuildCommand>npm run build</NpmBuildCommand>
    <NpmCleanCommand>npm run clean</NpmCleanCommand>
    <BuildOutputFolder>$(MSBuildProjectDirectory)\dist</BuildOutputFolder>
  </PropertyGroup>
</Project>
```

`NpmBuildCommand` can also be conditioned on `$(Configuration)` when Debug and Release need different bundler settings.

## CI behavior

The SDK detects common CI indicators, including `ContinuousIntegrationBuild`, `CI`, `TF_BUILD`, and `GITHUB_ACTIONS`. In CI it uses `npm ci` when a lock file exists; otherwise it falls back to `npm install`.

Commit `package-lock.json` for reproducible CI restores.

## Use with a Dataverse solution project

Add a project reference from the `.cdsproj` and map files from the web resource output folder into the solution with your Solution Packager map. The SDK implements the MSBuild target expected by `Microsoft.PowerApps.MSBuild.Solution`; web-resource files themselves remain controlled by the mapping file.

Build ordering then becomes:

1. Restore and build the npm project through MSBuild.
2. Produce files in `BuildOutputFolder`.
3. Pack the Dataverse solution with mapped web-resource output.

## Troubleshooting

- Install Node.js and npm so they are visible to the Visual Studio build process.
- Ensure every default or overridden command exists in `package.json`.
- Confirm `BuildOutputFolder` matches the source path in the Solution Packager map.
- Use a committed lock file when CI should run `npm ci`.

## Next steps

- [Dataverse solution projects](Dataverse-Solution-Projects)
- [Settings reference](Settings-Reference)
