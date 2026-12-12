# IntelliSense and refactorings

Xrm Tools augments Visual Studio completion with metadata from the active Dataverse environment and adds refactorings that turn existing Dataverse definitions into C#.

## Registration-attribute completion

Completion is available for:

- Message names in `[Step]`.
- Tables supported by the selected message.
- Filtering and image column lists.
- Tables and columns in `[Entity]`.
- Custom API and SDK message names.
- Solution unique names in `[Solution]`.

![Message completion in a Step attribute](.media/screenshots/plugin-intellisense-messages.png)

![Table completion in a Step attribute](.media/screenshots/plugin-intellisense-entities.png)

Entity completion can distinguish standard, activity, virtual, and elastic tables. Use the completion filters or their displayed keyboard shortcuts to narrow a large environment.

Comma-separated column arguments remain metadata-aware as you add values:

![Column completion in a Step attribute](.media/screenshots/plugin-intellisense-attributes.png)

## FetchXML completion

The editor checks XML and FetchXML syntax in `.fetch` and `.fetchxml` files offline. Select a Dataverse environment to get suggestions for table and column names, relationships, and choice values. For example, completion in a state condition shows labels and inserts the stored value. See [Write FetchXML queries](Writing-FetchXML-Queries#get-help-while-editing).

## Import existing plugin metadata

Use the light bulb on a minimal `[Plugin]` or `[CustomApi]` attribute to read existing registration details from Dataverse and generate the missing attributes or nested request/response types.

See [Migrate existing plugins](Migrate-plugins-to-Xrm-Tools).

## Generate typed Dataverse messages

Use refactorings on `[RequestProxy]` and `[ResponseProxy]` classes to add request and response members from message metadata. Xrm Tools respects the project’s nullable context when choosing nullable or required reference members.

See [Call Custom APIs and Dataverse messages](Calling-Custom-APIs-and-Dataverse-Messages).

## Generate OpenAPI from a Custom API class

Place the caret on the class name or `[CustomApi]` attribute, press **Ctrl+.**, and choose **Generate OpenAPI specification from source**. The class must also have `[Plugin]`. The command describes source changes without requiring API deployment and opens an unsaved JSON or YAML document.

See [Generate OpenAPI specifications](Generating-OpenAPI-Specifications) for environment requirements and version choices.

## Keep metadata current

Completion and refactorings use the environment shown in the toolbar. If a newly created table, column, solution, or API is missing:

1. Confirm the correct environment.
2. Switch away from and back to the environment.
3. Reopen completion or the refactoring.
4. Review the Xrm Tools Output pane if retrieval fails.

<!-- VIDEO PLACEHOLDER
Title: Dataverse-aware IntelliSense in C# and FetchXML
Suggested length: 75–120 seconds
Show: Step message/table/column filters, Solution completion, Entity completion, and FetchXML element/attribute completion.
-->

> [!TIP]
> **Video placeholder — Metadata completion tour.** Use one development environment and demonstrate how each completion list reflects its metadata.

## Next steps

- [Write a plugin](Writing-a-Plugin)
- [Write FetchXML queries](Writing-FetchXML-Queries)
- [Analyzers and code fixes](Analyzers)
