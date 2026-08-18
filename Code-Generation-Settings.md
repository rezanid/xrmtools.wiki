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

## FetchXML schema location

The attribute package copies FetchXML schemas to `.xrmtools/schemas/` by default. Override or disable that build behavior:

```xml
<PropertyGroup>
  <XrmToolsSchemasDir>$(MSBuildProjectDirectory)\Build\XrmSchemas\</XrmToolsSchemasDir>
  <XrmToolsCopySchemas>true</XrmToolsCopySchemas>
</PropertyGroup>
```

Set `XrmToolsCopySchemas` to `false` only if the project maintains schema files another way. Update `xsi:noNamespaceSchemaLocation` in `.fetch` files when the location changes.

## Project detection

Installing `XrmTools.Meta.Attributes` sets `IsXrmToolsPlugin` to `true`, which helps Visual Studio show plugin-related Xrm Tools commands for the project.

## Template settings

File-, project-, and solution-level `.sbncs` overrides control output beyond these attributes and MSBuild properties. See [Customize code-generation templates](Customizing-Code-Generation-Templates).

## Next steps

- [Registration attributes](Registration-Attributes)
- [Generate typed entities](Typed-Entities)
- [Generated code reference](Generated-Code-Reference)
