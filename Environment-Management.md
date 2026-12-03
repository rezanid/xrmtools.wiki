# Manage Dataverse environments

Use the **Xrm Tools** toolbar to add a Dataverse environment or switch to another one. The extension includes the connection tools it needs.

## Add an environment

1. Open the environment dropdown in the **Xrm Tools** toolbar and select **Manage environments...**. If the toolbar is hidden, right-click the Visual Studio toolbar area and enable **Xrm Tools**.
2. Add an environment. Enter a recognizable **Name** and the **Environment URL**, such as `https://contoso-dev.crm4.dynamics.com`. Use the organization’s HTTPS root URL.
3. For personal sign-in, choose **Interactive**. Leave **Tenant ID** and **Application (client) ID** blank to use tenant discovery and the built-in application.
4. Choose **Test connection** to check your sign-in and access to Dataverse. Choose **Save** to keep the profile.
5. Select the profile in the toolbar before running requests, generating code, or deploying components.

For another sign-in method or app registration, see [Connect to Dataverse](Connection-Strings).

## Switch or disconnect

Select another profile in the toolbar to change the Dataverse environment Xrm Tools uses. Switching keeps cached sign-ins available for later use.

Choose **Disconnect** in **Manage environments** to clear the saved sign-in for a profile. The next operation that needs it can prompt you to sign in again. Your Windows account and browser sign-in remain available.

## Choose where Xrm Tools remembers the selection

**Tools > Options > Xrm Tools > General > Current Environment Scope** controls where the active selection is remembered.

| Scope | What it stores |
| --- | --- |
| Visual Studio options | The current named profile in the local Xrm Tools profile store. The manager shows this scope as **Global**. |
| Solution | The URL in shared solution settings. |
| Solution user | The URL in your local settings for that solution. |
| Project | The URL in the project file. |
| Project user | The URL in your user settings for that project. |

Profiles are stored locally under `%LOCALAPPDATA%\XrmTools\Cli\profiles` by default. A solution or project can share the environment URL. Each developer saves their own matching profile and signs in with their own account. When several profiles have the same URL, Xrm Tools uses the first match for a solution or project selection.

If Visual Studio shows an information bar for an unfamiliar URL, choose **Add Environment**. The manager opens with that URL filled in. Enter a name, test the connection if needed, and save it.

## Upgrade from an earlier version

Xrm Tools imports compatible profiles from the old Visual Studio settings once per Visual Studio settings instance. A notification lists profiles that were renamed to avoid a name conflict or that could not be imported. Review those names in **Manage environments** and recreate any missing profile you still use.

## See also

- [Connect to Dataverse](Connection-Strings)
- [Protect credentials](Connection-String-Secrets)
- [Troubleshooting](Troubleshooting)
