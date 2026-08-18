# Connection strings

Each Xrm Tools environment has a friendly name and a Dataverse connection string. For normal interactive development, the connection string can be only the environment URL.

## Recommended interactive connection

Open **Manage Environments…** from the Xrm Tools toolbar and enter one of these equivalent forms:

```text
https://contoso-dev.crm4.dynamics.com
```

```text
Url=https://contoso-dev.crm4.dynamics.com
```

```text
Url=https://contoso-dev.crm4.dynamics.com;Integrated Security=True
```

When authentication is required, Xrm Tools opens the Microsoft sign-in experience and caches the resulting token securely for reuse.

## Supported parameters

Parameter names are case-insensitive.

| Parameter | Purpose |
| --- | --- |
| `Url`, `Resource` | Dataverse environment URL. This is normally the only required value. |
| `Integrated Security` | Uses interactive Microsoft identity authentication. It is the effective default when no application credentials are supplied. |
| `TenantId`, `Tenant` | Optional Microsoft Entra tenant ID. If omitted, Xrm Tools discovers it from the environment. |
| `ClientId` | Application/client ID for a Microsoft Entra app registration. |
| `RedirectUri` | Redirect URI associated with a custom client ID. |
| `ClientSecret` | Secret for application authentication. Use a secret token rather than storing the value directly. |
| `Thumbprint` | Thumbprint of a client certificate installed for the current user. |

Device-code authentication is not currently supported.

## Application authentication

For non-interactive access, create an app registration and a Dataverse application user with appropriate security roles. Supply `ClientId` and either `ClientSecret` or `Thumbprint`.

Do not store a client secret directly in a solution or project file:

```text
Url=https://contoso-dev.crm4.dynamics.com;ClientId=00000000-0000-0000-0000-000000000000;ClientSecret={env:CONTOSO_DATAVERSE_SECRET}
```

See [Protect connection-string secrets](Connection-String-Secrets).

## Storage and sharing

Environment definitions are kept in Visual Studio settings. The active environment URL can also be stored at solution or project scope so a team shares the intended development target. Xrm Tools does not write credentials into those files.

## Find the environment URL

Open the environment in the Power Apps maker portal and view **Session details**.

![Power Apps session details](./.media/screenshots/powerapps-sessiond-details.png)

## Next steps

- [Manage environments](Environment-Management)
- [Protect connection-string secrets](Connection-String-Secrets)
- [Troubleshooting authentication](Troubleshooting#authentication-and-environments)
