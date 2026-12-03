# Protect Dataverse credentials

When a profile uses a client secret, enter a reference in the **Client secret** field in **Manage environments**. Xrm Tools saves the reference with the profile and reads the secret when it connects. The project or solution can share the Dataverse URL, and each developer keeps their profile and credential reference locally.

## Use an environment variable

Enter a reference such as:

```text
{env:CONTOSO_DATAVERSE_SECRET}
```

Set `CONTOSO_DATAVERSE_SECRET` to the secret value in the environment available to Visual Studio. Restart Visual Studio after creating or changing a user-level variable.

## Use Windows Credential Manager

1. Open **Credential Manager** in Windows.
2. Choose **Windows Credentials** and add a generic credential.
3. Store the client secret in its password field.
4. Enter a reference such as `{cred:ContosoDataverse:password}` in **Client secret**. Use the exact name you gave the credential.

A compatible older profile with a literal client secret is converted to a Windows Credential Manager reference when imported into the new profile store. Keep real secret values out of source control and build logs.

## See also

- [Connect to Dataverse](Connection-Strings)
- [Manage environments](Environment-Management)
