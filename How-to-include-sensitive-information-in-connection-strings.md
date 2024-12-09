# Secret Management for Connection Strings
Connection Strings in Xrm Tools are stored without encryption. In typical scenarios this is not an issue. In fact you can even opt to store them in the project file and check-in to your source repository. This way other developers or your CI/CD pipeline can benefit from them. But, you might need to rely on client secrets in circumstances that Single-Sign-On is not an option. For those scenarios, Xrm Tools supports reading values from environment variables and Windows Credential Manager.

## Using Environment Variables
To use the value of an environment variable in your connection string just refer to its name by using `{env:variable-name}`. For example:
```
Url=https://myenvironment.crm4.dynamics.com;clientid=12345-12345-12345;clientsecret={env:CLIENT_ID_1}
```


## Using Credentials from Windows Credentials Manager
Each entry in Windows Credentials Manager can have a username and a password value. You can use the following syntax to use either of them.

| Token | Description |
| --- | --- |
| {cred:credential-entry-name:username} | Reads the username part of the credential from Windows Credential Manager. |
| {cred:credential—entry-name:password} | Reads the password part of the credential from Windows Credential Manager. |

To add an entry to Windows Credential Manager, just search for “credential manager” from the start menu and in the Windows Credentials tab, add a new entry. Then provide a password and optionally a username.

Example:
```
Url=https://myenvironment.crm4.dynamics.com;clientid=12345-12345-12345;clientsecret={cred:Env1Secret:password}
```
The above example reads the password part of a credential called Env1Secret.