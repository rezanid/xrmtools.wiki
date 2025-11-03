You should always deploy your plugins in a solution to other environments. If you are not familiar with the concept of solutions in Power Platform, I strongly recommend reading [Solution Concepts](https://learn.microsoft.com/en-us/power-platform/alm/solution-concepts-alm). There are many videos on YouTube that elaborate on how to use them.

Xrm Tools makes it easy to work with Power Platform Solutions. To include all your plugins in a solution you just need to add the assembly-level `[Solution("name-of-the-solution")] attribute to a file in your solution. The common way to add assembly level attributes is to add them to the `AssemblyInfo.cs` file that can be found under `Properties` folder in your project.

Example - Adding the current assembly and its plugins to **Test** solution

```csharp
using XrmTools.Meta.Attributes;

[assembly: Solution("Test")]

```

## Read Next:

* [Writing a Plugin](Writing-a-Plugin)
* [Metadata Attributes](metadata-attributes)