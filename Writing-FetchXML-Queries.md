# Write FetchXML queries

Xrm Tools treats a `.fetch` file as an executable project asset: Visual Studio supplies Dataverse-aware completion and validation, shows query results in a preview, and generates an `IOrganizationService` extension method when the file is saved.

## Create a query

Choose either route:

- Right-click the project and select **New FetchXML file…**.
- Use **Add > New Item…** and choose the Xrm Tools FetchXML item template.

Write a query using logical table and column names:

```xml
<fetch top="25"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:noNamespaceSchemaLocation="../.xrmtools/schemas/Fetch.xsd">
  <entity name="contact">
    <attribute name="contactid" />
    <attribute name="fullname" />
    <order attribute="fullname" />
  </entity>
</fetch>
```

Completion is based on the active environment. The schema installed by `XrmTools.Meta.Attributes` also validates Xrm Tools parameter elements.

## Preview results

By default, saving executes the query and refreshes the preview beside the editor. Preview behavior is configurable under **Tools > Options > Xrm Tools > FetchXML**:

- Enable or hide preview.
- Place it beside or below the editor.
- Execute manually, on save, or when the query changes.
- Execute when a document opens.

The preview always runs against the environment selected in the toolbar.

> [!CAUTION]
> Queries run with your active environment identity. Use sensible filters and limits while editing queries against large tables.

## Execute the generated query

Saving also runs the **XrmTools FetchXML Generator** and creates a nested `.g.cs` file. The default template generates an extension method for `IOrganizationService`:

```csharp
var contacts = organizationService.QueryActiveContacts();
```

The exact method name and return shape follow the filename, selected columns, aliases, aggregates, parameters, and Scriban template. Open the generated file to see the signature.

## Parameterize attribute values

Use `{{name:default-value}}` when only an XML attribute value changes:

```xml
<fetch>
  <entity name="account">
    <attribute name="accountid" aggregate="{{aggregate:count}}" alias="account_count" />
  </entity>
</fetch>
```

The default is used by the editor preview. Generated code exposes the value as a method parameter.

If no preview default is useful, omit the part after the colon:

```xml
<condition attribute="statecode" operator="eq" value="{{stateCode}}" />
```

## Parameterize an XML fragment

Use `<param>` when an entire query fragment changes:

```xml
<fetch>
  <entity name="account">
    <attribute name="accountid" />
    <param name="filterXml">
      <filter type="and">
        <condition attribute="statecode" operator="eq" value="0" />
      </filter>
    </param>
  </entity>
</fetch>
```

The content of `<param>` is the preview default. At runtime, the generated method can replace the complete parameter element with the supplied fragment.

Use value parameters whenever possible. Fragment parameters are intentionally more flexible, so callers are responsible for supplying valid FetchXML structure.

## Pass settings to a custom template

Put template settings near the top of the query as XML comments:

```xml
<!--fx.return_mode : single-->
```

The custom Scriban template reads this value through `settings.return_mode`.

## Customize generation

FetchXML uses `FetchXml.sbncs`. A file-specific template named after the query can override it, followed by project- and solution-level template locations.

See [Customize code-generation templates](Customizing-Code-Generation-Templates).

<!-- VIDEO PLACEHOLDER
Title: Author, preview, and execute a FetchXML query
Suggested length: 90–120 seconds
Show: create a .fetch item, use table/column completion, save for preview, add a value parameter, and call the generated extension method.
-->

> [!TIP]
> **Video placeholder — FetchXML from editor to C#.** Include both the live preview and the generated method signature.

## Next steps

- [Generated code reference](Generated-Code-Reference)
- [Customize code-generation templates](Customizing-Code-Generation-Templates)
- [Troubleshooting generated code](Troubleshooting#generated-code)
