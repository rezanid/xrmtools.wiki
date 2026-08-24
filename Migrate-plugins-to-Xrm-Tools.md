# Migrate existing plugins to Xrm Tools

Existing Dataverse plugins do not need to be rewritten or moved to a particular base class. Add Xrm Tools metadata, import existing registration details with a refactoring, and opt into code generation only where it helps.

## Before you begin

- Install `XrmTools.Meta.Attributes` in the existing plugin project.
- Select the environment where the current registrations exist.
- Ensure the compiled type name matches the registered plugin type.
- Commit or otherwise back up the project before applying bulk refactorings.

## Import a plugin registration

1. Add `[Plugin]` to an existing plugin class.
2. Put the caret on the attribute.
3. Press <kbd>Ctrl</kbd>+<kbd>.</kbd> or open the light bulb.
4. Select **Expand `[Plugin]` attribute and add `[Step]` and `[Image]` attributes**.
5. Review the preview and apply it.

Xrm Tools reads the selected environment and adds the plugin metadata, steps, and images it finds. Values that can be inferred safely may be omitted.

![Import plugin attributes with a refactoring](./.media/screenshots/xrmtools-refactoring-plugin-attributes.gif)

## Import a Custom API definition

1. Add `[Plugin]` and `[CustomApi("publisher_ApiName")]` to the implementing class.
2. Put the caret on `[CustomApi]`.
3. Press <kbd>Ctrl</kbd>+<kbd>.</kbd>.
4. Choose either:
   - **Expand `[CustomApi]` attribute**.
   - **Expand `[CustomApi]` and add Request/Response nested classes**.
5. Review names, optionality, logical entity names, and types before applying.

![Import Custom API metadata with a refactoring](./.media/screenshots/xrmtools-refactoring-customapi-attribute.png)

## Adopt code generation gradually

After registration attributes are correct:

1. Make the plugin class `partial`.
2. Right-click the file and select **Plugin code generation**.
3. Save and inspect the generated `.g.cs` file.
4. Replace manual parameter access with generated members only where useful.
5. Add generated dependency injection independently from registration.

You can keep an existing base class and execution pattern. See [Use plugin base classes](Using-Base-Classes-for-Plugins).

## First deployment after migration

Prefer file-level **Register Plugin(s)** while validating one migrated type at a time. Use project-level registration only after every type expected in that Dataverse assembly is represented by the compiled project.

<!-- VIDEO PLACEHOLDER
Title: Adopt Xrm Tools in an existing plugin project
Suggested length: 90–150 seconds
Show: add the package, import registration attributes, compare with Dataverse, enable code generation, and register only the migrated file.
-->

> [!TIP]
> **Video placeholder — Retrofit an existing plugin.** Focus on preserving the existing architecture while importing registration metadata safely.

## Next steps

- [Register and unregister plugins](Registering-Plugins)
- [Plugin code generation](Plugin-Code-Generation)
- [Registration attributes](Registration-Attributes)
