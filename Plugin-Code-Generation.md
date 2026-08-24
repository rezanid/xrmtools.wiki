# Plugin code generation

Plugin code generation turns registration metadata into a `.g.cs` code-behind file with typed inputs, images, Custom API helpers, and dependency wiring.

## Enable generation

1. In Solution Explorer, right-click the C# file containing the plugin.
2. Select **Plugin code generation**.
3. Save the file.

![Enable plugin code generation](.media/screenshots/plugin-codegen-enable.png)

Visual Studio associates the file with the **XrmTools Plugin Code Generator** and creates a nested file:

```text
ContactUpdatePlugin.cs
└── ContactUpdatePlugin.g.cs
```

![Generated plugin code-behind](.media/screenshots/plugin-code-generated.png)

> [!WARNING]
> Do not edit `.g.cs` files. They are replaced when their definition is regenerated.

## Generated typed inputs

For a step registered on a table message, the default template can generate a typed `Target` based on Dataverse metadata:

```csharp
public void Execute(IServiceProvider serviceProvider)
{
    using (CreateScope(serviceProvider))
    {
        Target.Description = $"Hello {Target.FirstName} {Target.LastName}";
    }
}
```

For supported non-CRUD messages, step input parameters can also be exposed as typed properties. For example, an input entity reference or scalar request value can be generated from the message metadata rather than read manually from `InputParameters`.

## Generated images

Each `[Image]` can produce a typed property using its entity alias and requested columns. Image properties are intended for reading. Modify `Target` during supported pre-operation scenarios rather than mutating an image.

## Generated dependency scope

The default plugin template produces `CreateScope`, `Require`, `TryGet`, `Set`, and related helpers when they are not already provided by a base class. Access generated `Target`, image, and dependency properties inside the active scope.

See [Dependency injection](Dependency-Injection).

## Generated Custom API helpers

For a plugin with nested request and response definitions, code-behind includes helpers such as:

```csharp
var request = GetRequest(context);
SetResponse(context, new Response { Result = "Done" });
```

The generated mapping handles the supported Dataverse parameter types and typed entity conversions.

## Regeneration

Save the definition file after changing:

- Registration attributes.
- Request or response types.
- Dependency declarations or constructors.
- Base classes that influence generated members.
- The active environment metadata.
- A selected Scriban template.

If output appears stale, use **Run Custom Tool** on the input file or follow [Troubleshooting](Troubleshooting#generated-code).

## Generated files and source control

Code-behind generation runs in Visual Studio, not during the build. This mean you should commit `.g.cs` files just like other files. This also means that what you see is what will be built and deployed.

Regenerate (by saving the plugin code) and commit code-behind whenever its definition or relevant environment metadata changes.

## Customize the output

The default output is produced by Scriban templates. You can override a single input file, a project, or a solution. See [Customize code-generation templates](Customizing-Code-Generation-Templates).

<video controls><source src=".media/screenshots/xrmtools-plugin-codegen.mp4" type="video/mp4">Your browser does not support the video tag.</video>

<!-- VIDEO PLACEHOLDER
Title: Read a plugin code-behind file
Suggested length: 60–90 seconds
Show: enable generation, expand .g.cs, locate CreateScope, Target, an image, and a dependency factory, then change an attribute and regenerate.
-->

> [!TIP]
> **Video placeholder — Read a generated plugin file.** Explain where typed inputs and dependency wiring come from and demonstrate regeneration.

## Next steps

- [Generated code reference](Generated-Code-Reference)
- [Dependency injection](Dependency-Injection)
- [Customize code-generation templates](Customizing-Code-Generation-Templates)
