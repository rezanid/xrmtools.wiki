# Generate OpenAPI specifications

Generate an OpenAPI description of a Dataverse Custom API from its deployed definition or its Xrm Tools C# class. Use the result to document requests and responses, preview interactive API documentation, or provide an API contract to other development tools.

Xrm Tools supports actions (POST) and functions (GET), including global, row-bound, and collection-bound APIs. Generate one API or select several APIs to produce a shared specification. The result opens as an **unsaved document**. Save it wherever you maintain API contracts; it is not automatically added to your project.

## Generate one API from Dataverse Explorer

1. Select the environment in the Xrm Tools toolbar.
2. Open **Xrm Tools > Dataverse Explorer**.
3. Expand the assembly and plugin type to locate the Custom API.
4. Right-click the API and choose **Generate OpenAPI specification**.
5. Review and save the resulting `.openapi.json` or `.openapi.yaml` document.

This command reads the deployed API definition. When the matching plugin assembly and class are available in the open Visual Studio solution, Xrm Tools enriches the specification with source information. You do not need to run a different command to obtain richer schemas.

The deployed definition remains authoritative for API names, parameter types, and optionality. Source enrichment adds details compatible with that definition. If matching source is unavailable, generation uses Dataverse metadata.

<!-- SCREENSHOT PLACEHOLDER: openapi-explorer
Suggested file: .media/screenshots/openapi-explorer.png
Show: a Custom API's context menu in Dataverse Explorer with Generate OpenAPI specification, and the resulting unsaved document tab.
-->

## Generate several APIs in one specification

1. Select the environment in the Xrm Tools toolbar and open **Dataverse Explorer**.
2. Right-click **Plugin Packages**, **Plugin Assemblies**, an individual package, or an individual assembly.
3. Choose **Generate OpenAPI specification…** to enter selection mode.
4. Search for API or assembly names, then check the APIs you want to include. An assembly checkbox selects its matching APIs.
5. Optionally enable **Generate Scalar HTML documentation** in the Explorer toolbar.
6. Select **Generate** in the toolbar. Review and save `custom-apis.openapi.json` or `custom-apis.openapi.yaml`, and the companion HTML if enabled.

Selection mode discovers eligible APIs in the chosen scope even when you have not expanded their browsing nodes. **Plugin Packages** includes packaged assemblies; **Plugin Assemblies** includes standalone assemblies. APIs without an associated plugin assembly are outside these scopes.

Search sits below the toolbar. Its dropdown provides **Match case** and **Updated in last 3 hours**. Filtering preserves checked APIs hidden by the current search; the selection count includes them, while the matching count describes the current results.

| Toolbar action | What it does |
| --- | --- |
| Generate | Generates the specification for all checked APIs. Enabled when at least one API is selected. |
| Cancel collection operation | Returns to browsing. Escape also cancels. |
| Select matching items | Adds all currently matching APIs to the selection. |
| Clear selection | Unchecks all APIs, including those hidden by the search. |
| Refresh | Reloads candidates and keeps selections for APIs still available. |
| Generate Scalar HTML documentation | Toggles companion HTML generation. The Web icon appears checked when enabled; it starts off for every new selection session. |

Use **Ctrl+F** to focus search. Arrow keys navigate the selection tree, and **Space** toggles an API or assembly checkbox. Cancelling restores the browsing workspace and its search. If generation fails, the selection remains available so you can correct the issue and retry. Changing environments cancels the selection operation.

The combined document shares its server URL, authentication settings, and error schema. Operations are grouped by plugin assembly in documentation viewers by default; turn off **Group APIs by Assembly** in General Options to omit these tags. This setting affects the generated document, not the assembly groups used to select APIs.

Shared model definitions are reused. Models use short names without a `Source_` prefix or nullable suffix. Namespace qualification is retained when distinct types have the same short name; conflicting definitions and their dependent models are qualified by API unique name. References are updated consistently.

<!-- SCREENSHOT PLACEHOLDER: openapi-collection-selection
Suggested file: .media/screenshots/openapi-collection-selection.png
Show: selection mode with APIs checked in two assembly groups, search on its own row, selection counts, and the toolbar. Annotate Generate, Select matching, Clear selection, Cancel, and the Web icon.
-->

## Generate Scalar HTML documentation

The HTML option is available when generating a collection from Dataverse Explorer:

1. Enter selection mode and choose your APIs.
2. Enable **Generate Scalar HTML documentation** using the Web icon in the Explorer toolbar.
3. Select **Generate**. Both the specification and `custom-apis.openapi.html` open as unsaved documents.
4. Save the documents. How you view the HTML depends on **HTML Documentation Mode** in General Options.

| HTML mode | How to view it | When the specification changes |
| --- | --- | --- |
| Embedded specification (default) | Save the HTML and open it directly in a browser. It contains the generated JSON/YAML snapshot, so reading a neighboring file is unnecessary. | Regenerate the HTML to include the new contract. |
| Linked specification (requires HTTP) | Save the HTML and specification in the same folder using their generated filenames. Serve the folder over HTTP and open the HTML through the server's URL. | Reload the page to read the saved specification again; regenerating the HTML is unnecessary if its filename stays the same. |

Scalar handles rendering, themes, search, and request examples. Both modes load Scalar from its CDN and need an internet connection; embedded mode removes the local-file fetch, not this dependency. Generated HTML is documentation for the API, not a deployment of the API itself.

> [!NOTE]
> Browsers block a linked HTML page opened through `file://` from fetching its neighboring JSON/YAML file. Use embedded mode for direct opening, or serve linked documentation over HTTP. Xrm Tools does not start a server or install external tools.

For linked mode, you can use a static HTTP server you already have available. The [Scalar CLI preview](#scalar) below is another way to view the saved specification directly without using the companion HTML.

<!-- SCREENSHOT PLACEHOLDER: openapi-scalar-documentation
Suggested file: .media/screenshots/openapi-scalar-documentation.png
Show: generated embedded HTML in a browser, with assembly groups, an API's request/response documentation, and models visible.
-->

## Generate from a C# class

Place the caret on the Custom API plugin class name or its `[CustomApi]` attribute. Press **Ctrl+.** and choose **Generate OpenAPI specification from source**.

The class must have the Xrm Tools `[Plugin]` and `[CustomApi]` attributes. Request and response definitions use the same attributes described in [Write a Custom API](Writing-a-Custom-API).

This command describes the source definition, including undeployed changes. The API does not need to exist in Dataverse.

| Situation | Environment needed? |
| --- | --- |
| Global API generated from source | No. Without a selected environment, the server URL uses an organization placeholder. |
| Row-bound or collection-bound API generated from source | Yes. Xrm Tools resolves the table's actual entity set name from Dataverse. Logical names do not reliably determine entity set names. |
| Function with entity-related input parameters | A selected environment supplies table metadata for entity examples. Without one, global source generation can use entity set placeholders; replace those before using the examples. |
| API generated from Dataverse Explorer | Yes. The command reads the deployed definition from the selected environment. |

<!-- SCREENSHOT PLACEHOLDER: openapi-source-action
Suggested file: .media/screenshots/openapi-source-action.png
Show: Ctrl+. on a Custom API class or attribute, with Generate OpenAPI specification from source selected.
-->

## Choose format and specification version

Open **Tools > Options > Xrm Tools > General > OpenAPI Generation**. Single-API, collection, and source generation use the format and version settings. Assembly grouping applies to collection output; HTML mode applies when the collection toolbar toggle is enabled.

| Setting | Choices | Default |
| --- | --- | --- |
| Output Format | OpenAPI v3 JSON; OpenAPI v3 YAML | JSON |
| Specification Version | OpenAPI 3.0.4 (compatibility); OpenAPI 3.2.1 | 3.0.4 |
| Group APIs by Assembly | On; Off | On |
| HTML Documentation Mode | Embedded specification; Linked specification (requires HTTP) | Embedded specification |

JSON and YAML represent the same contract. Choose the format preferred by your team and downstream tooling.

**3.0.4** is the compatibility default for older OpenAPI tools and documentation renderers. **3.2.1** adds native schema reference siblings, annotated enum branches, modern schema examples, and separate data and serialized function examples. Use a renderer that supports these features, such as a recent Scalar release.

A specification can pass validation even when a renderer does not display every feature. In our testing, Redocly CLI using Redoc 2 validated 3.2.1 descriptions but displayed empty parameter examples for the new example fields. Choose 3.0.4 for that renderer or use tooling with native 3.2 example support.

<!-- SCREENSHOT PLACEHOLDER: openapi-options
Suggested file: .media/screenshots/openapi-options.png
Show: General Options, OpenAPI Generation, with Output Format, Specification Version, Group APIs by Assembly, and HTML Documentation Mode visible.
-->

## What source enrichment adds

Dataverse metadata describes inputs such as Entity and EntityCollection broadly. Source code can provide a more specific contract:

- Schemas for supported classes derived from `Entity`, including their members, inheritance, nested collections, and recursive references.
- Numeric enum values and their names; documentation for values when available.
- Display names, descriptions, wire-name overrides, logical table names, and request optionality from `CustomApi*` attributes.
- XML documentation summaries where supported.

SDK attribute names and entity accessor names determine the documented wire names where available. The JSON contract describes Dataverse values rather than the complete CLR object graph.

Review any `x-xrmtools-diagnostics` entries in the generated document. These identify source-enrichment limitations or differences that deserve attention. Generation describes a contract; it does not inspect plugin execution to prove every runtime response conforms to that contract.

## Function parameters and OData literals

A function's path contains its parameter signature, for example:

```text
/contoso_Find(Name=@Name)
```

The alias assignment appears in the query string. Its schema is a string containing an **OData literal**, and `x-odata-value-schema` records the underlying logical value schema.

| Value | Alias value before URL encoding |
| --- | --- |
| String containing an apostrophe | `'O''Brien'` |
| Empty string | `''` |
| Null | `null` |
| Boolean | `true` or `false` |
| Number | An unquoted, culture-independent number |
| Supported array or entity value | Compact JSON, without surrounding single quotes |

Encode the literal once when constructing the URL. For example:

```http
GET https://YOUR-ORGANIZATION.crm.dynamics.com/api/data/v9.2/contoso_Find(Name=@Name)?@Name=%27O%27%27Brien%27
```

An optional parameter remains in the function signature. Omitting its query alias assignment supplies null; explicit `null` and `''` are different values. The generated parameter descriptions and HTTP code sample explain this serialization.

In 3.2.1 output, function examples use `dataValue` for the unencoded OData literal string and `serializedValue` for the encoded query assignment. These fields do not mean that the unencoded value is an ordinary unquoted string.

Functions must have a response property. Open entity and entity-collection request parameters without a logical entity name are not supported for functions; use a supported closed type or an action.

## Error responses

Generated operations document `4XX` and `5XX` response ranges using a shared `DataverseError` schema:

```json
{
  "error": {
    "code": "0x80040265",
    "message": "An error describing why the operation failed."
  }
}
```

The error code is a string and is distinct from the HTTP status code. The schema permits additional properties so Dataverse error annotations can be represented. A renderer may show an "additional property" entry; this is a schema rule, not a literal property in every response.

The response ranges describe possible platform or plugin failures, not a promise that every status within either range will occur. Xrm Tools does not infer every exception or business rule from the plugin implementation.

The generator does not invent a license for your API. Add `info.license` yourself when you know the appropriate license. Redocly's missing-license warning is expected until then.

## Validate and preview with external tools

Run these commands in the directory where you saved the specification. Node.js and npm are needed for the CLI examples; use a Node.js version supported by the selected CLI. Check the linked CLI documentation for the Node.js version required by the release you use. These tools are optional and are not installed by Xrm Tools.

### Redocly

```powershell
npx @redocly/cli@latest lint ".\contoso_Find.openapi.json"
npx @redocly/cli@latest build-docs ".\contoso_Find.openapi.json" --output ".\contoso_Find.html"
```

For CLI versions using the Redoc 2 renderer, select OpenAPI 3.0.4 when generating the specification if you need the function examples to display.

### Scalar

```powershell
npx @scalar/cli@latest document validate ".\contoso_Find.openapi.json"
npx @scalar/cli@latest document serve ".\contoso_Find.openapi.json" --watch
```

Open the local URL printed by the command. `--watch` refreshes documentation after file changes. Press **Ctrl+C** to stop the preview server. You can substitute a YAML filename in either workflow.

See the [Scalar CLI guide](https://scalar.com/tools/cli/getting-started) and [Redocly CLI documentation](https://redocly.com/docs/cli) for current commands and requirements.

## Combine previously saved specifications

For APIs available in one Dataverse environment, prefer [collection generation](#generate-several-apis-in-one-specification): Xrm Tools produces one document and resolves shared models during generation.

If you need to combine independently saved contracts, external tools such as [Scalar document join](https://scalar.com/tools/cli/commands/document) or [Redocly join](https://redocly.com/docs/cli/commands/join) can help. Use the same specification version across inputs, resolve naming conflicts, and validate the merged document. Review its title, server URLs, paths, and security settings before sharing it.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Source action is missing | Put the caret on the class name or CustomApi attribute and confirm the class has both Xrm Tools attributes. |
| Bound source generation requests an environment | Select the intended environment so Xrm Tools can resolve the entity set name. API deployment is not required. |
| Complex schemas are absent in Explorer output | Open the matching source project and confirm its assembly name and plugin type match the deployed registration. Review generated diagnostics. |
| Examples validate but do not display | Check the renderer's support for 3.2 example fields; use 3.0.4 or a supporting renderer. |
| Collection command is missing | Right-click Plugin Packages, Plugin Assemblies, a package, or an assembly. The individual API command generates one API. |
| A checked API disappears after filtering | Selection is retained. Clear the search to see it, or use Clear selection to uncheck every API. |
| Generate is disabled | Wait for discovery to finish and check at least one API. |
| Assembly grouping is unwanted | Turn off Group APIs by Assembly in General Options and regenerate. |
| No HTML document is generated | Enable the Web-icon toolbar toggle before Generate. HTML mode alone does not enable HTML generation. |
| HTML reports that the document could not be loaded | For linked mode, serve both files over HTTP and keep the referenced filename. For direct opening, select embedded mode and regenerate. |
| Embedded HTML shows an older contract | It is a snapshot. Regenerate HTML after changing the specification. |
| Scalar does not load | Confirm the browser can reach Scalar's CDN; both HTML modes require that connection. |
| URLs contain placeholders | Replace the organization or entity set placeholder, or regenerate with the appropriate environment selected. |

## Next steps

- [Write a Custom API](Writing-a-Custom-API)
- [Dataverse Explorer](Dataverse-Explorer)
- [Registration attributes](Registration-Attributes)
- [Settings reference](Settings-Reference)
