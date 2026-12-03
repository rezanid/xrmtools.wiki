# Connect to Dataverse

For everyday development, open **Manage environments** in the **Xrm Tools** toolbar and enter an **Environment URL** such as `https://contoso-dev.crm4.dynamics.com`. Select **Interactive** and sign in with the account you use for Dataverse. You can leave the tenant and application IDs blank to use the defaults.

## Choose a sign-in method

| Method in Visual Studio | When to use it |
| --- | --- |
| Interactive | Sign in as yourself. Use the browser or enable **Use Windows Account Manager (preview)** under **Tools > Options > Xrm Tools > General** for the Windows account picker. Xrm Tools can fall back to the browser if the picker is unavailable. |
| Client secret | Connect using a Microsoft Entra application. Enter its application ID and a reference to the secret. |
| Certificate | Connect using a Microsoft Entra application. Enter its application ID and the thumbprint of the certificate installed in a Windows personal certificate store that Xrm Tools can access. |

For client-secret and certificate authentication, add the app as an application user in Dataverse and give it the security roles it needs. See [Protect credentials](Connection-String-Secrets) for secret references.

## Use your own app for interactive sign-in

If your organization requires its own app registration, enter its **Application (client) ID** in the environment profile. Add the Dynamics CRM delegated permission `user_impersonation` and grant consent as required by your tenant. Under **Mobile and desktop applications**, register `http://localhost` for browser sign-in. If you also use Windows Account Manager, register `ms-appx-web://Microsoft.AAD.BrokerPlugin/<client-id>` with the app’s actual client ID.

## Bring over an existing connection string

The **Connection string** section in **Manage environments** accepts compatible connection strings and converts them into local profiles. For example, an interactive connection can be entered as:

```text
Url=https://contoso-dev.crm4.dynamics.com
```

The editor accepts the organization URL, tenant and client IDs, client-secret references, and a Windows certificate thumbprint. Use the built-in browser or Windows sign-in flow for interactive profiles. Custom authority, scope, or redirect settings outside the supported defaults cannot be imported. Device-code login is available through the standalone CLI.

## See also

- [Manage environments](Environment-Management)
- [Protect credentials](Connection-String-Secrets)
- [Troubleshooting authentication](Troubleshooting#authentication-and-environments)
