# Protect connection-string secrets

Use environment-variable or Windows Credential Manager tokens when a Dataverse connection requires a client secret. Xrm Tools expands these tokens at connection time, so the secret does not need to appear in the stored connection string.

## Environment variables

Reference an environment variable with `{env:VARIABLE_NAME}`:

```text
Url=https://contoso-dev.crm4.dynamics.com;ClientId=00000000-0000-0000-0000-000000000000;ClientSecret={env:CONTOSO_DATAVERSE_SECRET}
```

The environment variable must be available to the Visual Studio process. Restart Visual Studio after creating or changing a user-level variable.

## Windows Credential Manager

Reference the username or password of a Windows Credential Manager entry:

| Token | Value read |
| --- | --- |
| `{cred:entry-name:username}` | Username field |
| `{cred:entry-name:password}` | Password field |

Example:

```text
Url=https://contoso-dev.crm4.dynamics.com;ClientId=00000000-0000-0000-0000-000000000000;ClientSecret={cred:ContosoDataverse:password}
```

To create the entry:

1. Open **Credential Manager** from Windows.
2. Select **Windows Credentials**.
3. Add a generic credential.
4. Use the credential name in the token.

## Safe team workflow

- Store only the tokenized connection string in shared configuration.
- Give each developer the variable or credential entry through an approved secure channel.
- Use different secrets for development automation and personal interactive access.
- Never commit the resolved secret or paste it into build logs.

## Next steps

- [Connection strings](Connection-Strings)
- [Manage environments](Environment-Management)
