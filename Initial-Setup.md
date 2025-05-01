[[_TOC_]]

## Initial Setup

Xrm Tools is very easy to setup. You will be able to install and set it up in about a minute.

1. Like any other extension you can install Xrm Tools, right from the Extension Manager in Visual Studio.

   ![](./.media/screenshots/xrmtools-extensions.png)

2. The first thing you would want to do after installation, is to check the options. Open **Tools** menu, choose **Options**. Scroll all the way down to find **XRM Tools**. Your options will look like the following screenshot.

   <img src="./.media/screenshots/xrmtools-options-empty.png" width=650/>

3. You need to add the environment(s) that you would like to work with in the **Environments** list, by clicking on the three dots on the right. In most cases if your tenant is relying on SSO, you just need to enter the URL of your environment in the connection string and give your environment a name. Don't press OK, just yet.

3. Decide where you would like to keep your **Current Environment**. By default the current environment is set globally, in your **Options** by setting **Current Environment**, but you can set it per project file (.csproj) or solution file (.sln) so it will get checked into the repository and other developers can use it. You can also set it per solution user file (.suo), which is private to you. Pick your choice and press OK when ready.

>  [!NOTE] 
>
> Currently It's only the URL that will be stored in the solution / project files. In future it might be possible to store the full connection string, so you won't even need to manage environment centrally if you don't wish to.

The following is a comparison of possible options for "Current environment kept in".

| Current environment kept in | Roaming with your profile | Linked with solution | Linked with project | Private | Repository |
| --------------------------- | ------------------------- | -------------------- | ------------------- | ------- | ---------- |
| Visual Studio Options       | Yes                       | No                   | No                  | Yes     | No         |
| Solution                    | No                        | Yes                  | No                  | No      | Yes        |
| Solution (User)             | No                        | Yes                  | No                  | Yes     | No         |
| Project                     | No                        | No                   | Yes                 | No      | Yes        |

## Initial Setup in a Solution

1. If you decided to set the current environment at solution or project level, after closing the Options, you will need to right-click on the solution or project file and "Set environment...". 

   Personally, I selected the "Solution" so as you see in the screenshot below, I am setting the environment at solution level.
   
   <img src="./.media/screenshots/contextmenu-project-setenvironment.png" alt="Screenshot of Project context menu showing Set environment... highlighted in it." width=450 />

2. You also need to install "XrmTools.Meta.Attributes" NuGet package. This is a source-only (aka developer) package that adds a few attributes to do magical things. You can read more about them in [Metadata Attributes](metadata-attribtues.md).

3. (Optional) I recommend that you also install the amazing [PolySharp](https://www.nuget.org/packages/PolySharp) NuGet package. The package enables you to use several syntactic sugar from the latest versions of C# language. Just because you are developing with the old .Net Framework doesn't mean you have to write C# 7.3!

   1. You first need to install the [PolySharp](https://www.nuget.org/packages/PolySharp) NuGet package.

   2. If you have a package.json file in your project, you have to right-click on it and upgrade to project package management (seriously, you shouldn't be using the ancient package.json files anymore).

   3. Edit your .csproj file and add the following to it.

      ```xml
        <PropertyGroup>
          <LangVersion>12.0</LangVersion>
        </PropertyGroup>
      ```

      

> [!NOTE]
>
> In future, I will either automate most of the steps by making XRM Tools smart enough to know what to do when it's the first time you are using it or the first time in a project. Always keep your extension up to date to benefit from the latest features and improvements.

## Suggested Next Readings

* [Write a Plugin](write-a-plugin.md)
* [Write a Custom API](write-a-custom-api.md)
* [Connection Strings](connection-strings.md)