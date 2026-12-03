# Generate typed entities

Typed, or early-bound, entities expose Dataverse columns as C# properties. Xrm Tools generates them from assembly-level `[Entity]` declarations and metadata from the active environment.

## 1. Declare the tables

Create a file such as `Entities.cs`:

```csharp
using Microsoft.Xrm.Sdk.Client;
using XrmTools.Meta.Attributes;

[assembly: ProxyTypesAssembly]
[assembly: Entity("account", AttributeNames = "name,accountnumber")]
[assembly: Entity("contact", AttributeNames = "firstname,lastname,emailaddress1")]
```

As you type, Xrm Tools suggests logical table and column names.

Omit `AttributeNames` to request all supported columns, but selecting the columns your code actually uses produces smaller, easier-to-review output.

## 2. Enable entity generation

1. Right-click the definition file.
2. Select **Entity code generation**.
3. Save the file.

Xrm Tools retrieves metadata from the active environment and generates a nested `.g.cs` file with typed entity classes and column properties.

The `XrmTools010` analyzer reports a missing `[assembly: ProxyTypesAssembly]` when the project contains `Entity`-derived types.

## Use a generated type

```csharp
var contact = organizationService.Retrieve(
    Contact.EntityLogicalName,
    contactId,
    new ColumnSet(Contact.Fields.FirstName, Contact.Fields.LastName))
    .ToEntity<Contact>();

string displayName = $"{contact.FirstName} {contact.LastName}";
```

The exact members depend on the default or customized template.

## Party-list columns

Party-list columns, such as an appointment's `organizer` or an email's `to`, expose a sequence of activity-party records.

Declare `activityparty` alongside the activity table in the same entity definition file to generate a strongly typed property:

```csharp
[assembly: Entity("appointment", AttributeNames = "organizer")]
[assembly: Entity("activityparty", AttributeNames = "partyid,addressused")]
```

With the default templates, `Appointment.Organizer` is `IEnumerable<ActivityParty>`. The template uses the generated activity-party class name, including any configured name changes. An activity-party class generated separately in another file or assembly is not detected.

```csharp
var appointment = new Appointment
{
    Organizer = new[]
    {
        new ActivityParty
        {
            PartyId = new EntityReference("systemuser", organizerId)
        }
    }
};
```

If `activityparty` is not declared in the same generation model, the property is `IEnumerable<Microsoft.Xrm.Sdk.Entity>`. Its elements are activity-party records, rather than the referenced users or contacts:

```csharp
var party = new Entity("activityparty");
party["partyid"] = new EntityReference("systemuser", organizerId);
var appointment = new Appointment { Organizer = new[] { party } };
```

The getter reads the underlying SDK `EntityCollection` and converts its entities to the selected type. The setter wraps the supplied sequence in an `EntityCollection`; assigning `null` stores `null`, and an empty sequence stores an empty collection. A missing or null column returns `null`. Getters and setters follow the column's metadata permissions, and generated image properties remain read-only.

This behavior is provided by `PartyList.sbncs`. If your project uses a local copy of the templates, update that file to use this behavior.

## Inherit from a custom base class

Set `BaseType` for an entity that should inherit from your own generic or non-generic entity base:

```csharp
[assembly: Entity(
    "account",
    AttributeNames = "name,accountnumber",
    BaseType = typeof(BaseEntity<Account>))]
```

The base type must be available to the project and compatible with the generated constructors and template. Review the generated result before applying this pattern broadly.

## Replace publisher prefixes

Remove one or more prefixes from generated C# names:

```csharp
[assembly: CodeGenReplacePrefixes("contoso_,legacy_")]
```

Or replace them:

```csharp
[assembly: CodeGenReplacePrefixes("legacy_", "contoso_")]
```

This changes generated C# identifiers, not Dataverse logical names used for serialization.

## Generate global option sets

By default, global option-set enums are nested in entity classes. Generate shared enums in `GlobalOptionSets.cs` instead:

```csharp
[assembly: CodeGenGlobalOptionSet(
    GlobalOptionSetGenerationMode.GlobalOptionSetFile)]
```

## Generate an organization context

Request an `OrganizationServiceContext`-derived context with:

```csharp
[assembly: CodeGenOrganizationContext("ContosoContext")]
```

The generated context exposes typed query sets for the declared entities.

## Resolve member-name collisions

When a table and one of its columns generate the same C# name, Xrm Tools appends `Value` to the property by default. Choose another suffix:

```csharp
[assembly: CodeGenNameCollisionSuffix("Attribute")]
```

## Make generated metadata attributes public

The types supplied by `XrmTools.Meta.Attributes` are internal by default. To make those top-level types public:

```xml
<PropertyGroup>
  <XrmToolsMetaAttributesUsePublicAccessibility>true</XrmToolsMetaAttributesUsePublicAccessibility>
</PropertyGroup>
```

This setting affects the attribute package’s source-generated types, not the accessibility selected by your entity Scriban template.

<!-- VIDEO PLACEHOLDER
Title: Generate early-bound entities in Visual Studio
Suggested length: 90–120 seconds
Show: add Entity declarations with completion, enable generation, inspect properties and option sets, then add a custom BaseType.
-->

> [!TIP]
> **Video placeholder — Generate and customize early-bound entities.** Include prefix replacement and a custom base type as the advanced portion.

## Next steps

- [Code-generation settings](Code-Generation-Settings)
- [Customize code-generation templates](Customizing-Code-Generation-Templates)
- [Analyzers and code fixes](Analyzers)
