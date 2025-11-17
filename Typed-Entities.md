**Typed Entities** refer to actual C# classes that represent Dataverse entities (tables) that expose attributes (columns) as properties. By default, the `Entity` class exposes the columns as a dictionary of strings and objects. Xrm Tools can **auto-generate these classes** for you based on your Dataverse environment’s metadata.

## Prefer a Video?
If you prefer you can watch the following walkthrough video in YouTube: [Generate Typed Entities (early-bound) for Power Platform Plugins in Visual Studio](https://youtu.be/suJ3au-EKOg)

## How to Add Typed Entities

1. [Add Entities using Entity Attribute](#1-add-entities-using-entity-attribute)
2. [Enable Entity Code Generation](#2-enable-entity-code-generation)

### 1. Add Entities using Entity Attribute
Simply add an **assembly-level attribute** to your project for each entity and declare the name of the entity and the attributes you are interested in. If you don't need a lot of entities, you can name the file "Entities.cs", but you are free to choose whatever name you prefere.

For example, the following line represents Contact entity that includes two properties: FirstName and LastName.

```csharp
[assembly: Entity("contact", AttributeNames = "firstname,lastname")]
```

If you have several entities, you can put entities that are relevant to each other in the same file.

## 2. Enable Entity Code Generation

Once you defined your desired entities, right-click on the file in the Solution Explorer and "Enable code generation for Entities". When you save this file, Xrm Tools will connect to your current environment, retrieve the metadata for the entities, and generate a C# class for each entity. By default, it will use the entity’s schema name to name the class. The class will include properties for all the attributes you listed. If you omit `AttributeNames`, Xrm Tools can generate the class with all attributes, but it’s usually better to specify the subset you actually use, for clarity and to reduce noise.

## Need More Settings?

In addition to the columns of each entity, you can control certain other aspects of entity code generation. These settings are project-wise and will affect all generated entities.

* `[assembly: CodeGenReplacePrefixes]` - Let's you remove one or more prefixes or replace them with your preferred prefix. Example:
  ```csharp
  // Remove "abc_" and "efg_" from entity and attribute names.
  [assembly: CodeGenReplacePrefixes("abc_,efg_")]
  ```
* `[assembly: CodeGenGlobalOptionSet]` - Let's you decide whether you want global option sets to be nested in each entity class, or shared at project level in "GlobalOptioSets.cs" file.

Example:

```csharp
// Entities.cs
[assembly: CodeGenReplacePrefixes("abc_")]
[assembly: CodeGenGlobalOptionSet(GlobalOptionSetGenerationMode.GlobalOptionSetFile)]
[assembly: Entity("account")]
[assembly: Entity("contact", AttributeNames = "firstname,lastname")]
[assembly: Entity("new_customentity", AttributeNames = "new_field1,new_field2")]
```
