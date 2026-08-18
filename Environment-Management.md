# Manage Dataverse environments

The environment dropdown in the Xrm Tools toolbar is the main place to add, edit, remove, test, and switch Dataverse connections.

## Open the environment manager

1. Find the **Xrm Tools** toolbar.
2. Open its environment dropdown.
3. Select **Manage Environments…**.

If the toolbar is not visible, right-click the Visual Studio toolbar area and enable **Xrm Tools**.

In the manager you can:

- Add an environment.
- Change its friendly name or connection string.
- Test authentication and connectivity.
- Remove an environment you no longer use.
- Choose the active environment.

![Manage environments from the toolbar](.media/screenshots/xrmtools-environment-management.gif)

<!-- VIDEO PLACEHOLDER
Title: Manage several development environments
Suggested length: 75–120 seconds
Show: add Development and Test, edit one connection, test it, remove an unused environment, and explain which action changes the active environment.
-->

> [!TIP]
> **Video placeholder — Manage several environments.** Demonstrate add, edit, test, delete, and active-environment selection from the toolbar.

## Switch environments

Open the toolbar dropdown and select another environment. The new selection immediately becomes the metadata and deployment target used by Xrm Tools.

![Switch the active environment](.media/screenshots/xrmtools-environment-switch.gif)

> [!WARNING]
> Check the selected environment before generating metadata-dependent code, previewing FetchXML, registering plugins, or running Dataverse solution commands.

## Choose where the selection is remembered

The **Current Environment Scope** setting controls where Xrm Tools stores the URL of the active environment.

| Scope | Where the selection lives | Typical use |
| --- | --- | --- |
| Visual Studio options | Your Visual Studio profile | One private default across solutions |
| Solution | Shared solution settings | Everyone working in a solution uses the same development URL |
| Solution user | User-specific solution data | A private override for one solution |
| Project | The project file | Different projects target different development environments |
| Project user | User-specific project data | A private override for one project |

Only the environment URL is stored with a solution or project. Authentication credentials and tokens are not written there.

Configure the scope under **Tools > Options > Xrm Tools > General**, then choose the environment from the toolbar. For solution- or project-based scopes, **Set Dataverse Environment…** is also available from the relevant context menu.

## Open a solution that names an unknown environment

If a solution refers to an environment URL that is not in your local list, Xrm Tools displays an information bar. Select **Add Environment** to open the manager with the URL prefilled, then provide a friendly name and authenticate.

![Add an environment detected from a solution](.media/screenshots/xrmtools-environment-detection.gif)

## The Options-based editor

The environment collection is also available under **Tools > Options > Xrm Tools > General > Environments**. This is the older entry point. Use it when already changing general settings; otherwise the toolbar workflow is faster and clearer.

## Next steps

- [Connection strings](Connection-Strings)
- [Protect connection-string secrets](Connection-String-Secrets)
- [Troubleshooting](Troubleshooting)
