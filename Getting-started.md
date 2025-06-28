Xrm Tools is very easy to setup. You will be able to install and set it up in about a minute.

1. **Install the Xrm Tools extension**: In Visual Studio, open the **Extensions** > **Manage Extensions** menu. Search for “Xrm Tools” and install the extension (you may need to restart Visual Studio after installation).

   ![](./.media/screenshots/xrmtools-extensions.png)

2. **Open Xrm Tools Options**: After installing, go to **Tools** > **Options** in Visual Studio. Scroll down to find **Xrm Tools** in the left-hand tree and select it. This is where you will configure the extension.

   <img src="./.media/screenshots/xrmtools-options-empty.png" width=650/>

3. **Add an environment connection**: In the Xrm Tools Options page, find the **Environments** list setting (it may be a collection or a button with “…”). Click the “…” button to add a new environment. Provide a **Connection String** or at minimum the environment URL and a name. In most cases (if using Single Sign-On with your Microsoft account), you can **just enter the environment’s URL** (e.g. https://test-environment.crm.dynamics.com) as the connection string and give it a friendly name. You do *not* need to include username/password – Xrm Tools will use your current login credentials by default. (Read more about connection string [**Connection Strings**](connection-strings).

4. **Choose scope for Current Environment**: Decide how Xrm Tools should store the reference to your “Current Environment”. By default, the Current Environment is stored in your user profile (Visual Studio settings), but you can also set it at the solution or project level:

   - **Global (Visual Studio options)** – The environment selection is kept per user on that machine. This is not shared with others.
   - **Solution (.sln) file** – The environment URL is saved in the solution, which can be checked into source control so the team uses the same environment.
   - **Project (.csproj) file** – The environment URL is saved in a specific project file (useful if each project targets a different environment).
   - **Solution User Options (.suo) file** – The selection is private to you (not shared, used for personal overrides).

   Choose the option that fits your scenario (for team projects, storing in the solution or project is common so everyone works against the same dev environment). Set the **Current Environment** option accordingly in the Xrm Tools settings, then click **OK** to close the Options dialog.

>  [!Note]
>
> If you chose to keep the environment in the solution or project, only the environment’s URL is stored in those files (not any credentials). In future versions, Xrm Tools may allow storing the full connection string in the file, but currently you will manage sensitive details separately.

5. **Set environment in Solution/Project (if applicable)**: If you configured the Current Environment to be stored in the solution or project, you need to initialize that setting in the context of the solution/project. **Right-click** on the solution (or project) in Solution Explorer and select **Set environment…** from the context menu.

   <img src="./.media/screenshots/contextmenu-project-setenvironment.png" alt="Screenshot of Project context menu showing Set environment... highlighted in it." width=450 />

   This will link the chosen environment to that solution/project (writing the environment’s URL into the .sln or .csproj). Other developers who open the solution (or other projects in the solution) will now have that environment available. A globally set environment (Visual Studio Options scope) would not require this step, since it’s already stored in your profile.

6. **Install required NuGet packages**: In your plugin project, add the NuGet package **XrmTools.Meta.Attributes**. This is a source-only package that contains the custom attributes (like [Plugin], [Step], etc.) used by Xrm Tools. Because it’s a source-only (development) package, it won’t add any assembly references to your project, but it will make the attributes available in your code. *(In Visual Studio, right-click your project, choose Manage NuGet Packages, and search for “XrmTools.Meta.Attributes” to install.)*

7. **(Optional) Install PolySharp NuGet package**: To use modern C# language features in these projects, you can install **PolySharp** (a NuGet package that enables newer C# syntax on older target frameworks via polyfills). This step is not mandatory, but it allows you to use C# 9/10/11+ features in your plugin code even if the project targets .NET Framework 4.6.2. If you do use PolySharp, ensure your .csproj has the <LangVersion> set appropriately (e.g. 12.0 for C# 12) to enable the latest syntax.

   ```xml
   <PropertyGroup>
     <LangVersion>12.0</LangVersion>
   </PropertyGroup>
   ```

   *(After installing PolySharp, you might need to upgrade the project’s package management format from* *packages.config* *to PackageReference if prompted).* If you see any packages.json in your project, you can right-click on it and choose "Migrate packages.config to PackageReference...".

At this point, Xrm Tools is installed and configured with your environment. The extension will remember the Current Environment you set. Next, you can start creating plugins or custom APIs within this Visual Studio solution.

## Read Next

* [Writing a Plugin](writing-a-plugin)
* [Writing a Custom API](writing-a-custom-api)
* [Connection Strings](connection-strings)