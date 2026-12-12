# Code-generation settings

Use assembly attributes and MSBuild properties to control generation before reaching for a custom Scriban template.

## Entity-generation attributes

| Setting | Scope | Effect |
| --- | --- | --- |
| `[Entity("logical_name")]` | Assembly, repeatable | Selects a table and optional columns; `BaseType` selects a custom generated base class. |
| `[CodeGenReplacePrefixes(...)]` | Assembly, repeatable | Removes or replaces prefixes in generated C# identifiers. |
| `[CodeGenGlobalOptionSet(...)]` | Assembly | Generates global option sets inside entities or in `GlobalOptionSets.cs`. |
| `[CodeGenOrganizationContext("Name")]` | Assembly | Requests a typed organization context. |
| `[CodeGenNameCollisionSuffix("Suffix")]` | Assembly | Changes the suffix used when a generated member would have the same name as its containing type. |

See [Generate typed entities](Typed-Entities) for examples.

## Attribute accessibility

The `XrmTools.Meta.Attributes` source generator emits top-level types as `internal` by default. Make them public with:

```xml
<PropertyGroup>
  <XrmToolsMetaAttributesUsePublicAccessibility>true</XrmToolsMetaAttributesUsePublicAccessibility>
</PropertyGroup>
```

Use this only when another project must reference the generated attribute or support types. It does not change plugin or entity code-behind accessibility.

## Legacy FetchXML schema location

The FetchXML editor and CLI validate queries without an XSD. The attribute package still copies `Fetch.xsd` to `.xrmtools/schemas/` for projects that use the legacy XML editor or reference the schema directly. The following settings control that build behavior.

```xml
<PropertyGroup>
  <XrmToolsSchemasDir>$(MSBuildProjectDirectory)\Build\XrmSchemas\</XrmToolsSchemasDir>
  <XrmToolsCopySchemas>true</XrmToolsCopySchemas>
</PropertyGroup>
```

Set `XrmToolsCopySchemas` to `false` if your project no longer uses the copied schema. If a legacy tool still reads the schema hint, update its relative path when you move the schema.

## Project detection

Installing `XrmTools.Meta.Attributes` sets `IsXrmToolsPlugin` to `true`, which helps Visual Studio show plugin-related Xrm Tools commands for the project.

## Template settings

File-, project-, and solution-level `.sbncs` overrides control output beyond these attributes and MSBuild properties. See [Customize code-generation templates](Customizing-Code-Generation-Templates).

## Next steps

- [Registration attributes](Registration-Attributes)
- [Generate typed entities](Typed-Entities)
- [Generated code reference](Generated-Code-Reference)
