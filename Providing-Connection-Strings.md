When creating a new environment, you need to provide a connection string so that Xrm Tools can connect to the environment and enhance your development with information that it gets from that environment behind the scene. In its simplest form a connection string can be just the URL of your environment like the following:
```
https://myenvironment1.crm4.dynamics.com
```
The above connection string is the same as:
```
Url=https://myenvironment1.crm4.dynamics.com
```
Which is the same as:
```
Url=https://myenvironment1.crm4.dynamics.com;Integrated Security=True
```
When you leave out a parameter we try to guess the best possible value. The authentication is always based on Azure Entra (formerly Azure Active Directory). `Integrated Security` means that we try to use your currently logged in account and if required you will see the familiar Microsoft's login page in a popup where your can securely provide your credentials.

You can easily find the URL and your tenant ID from the Session Info link in https://make.powerapps.com.
![image](https://github.com/user-attachments/assets/132ff744-30d4-4057-87f5-035255b44941)

The following table, lists all the supported parameters you can use when building a connection string.
| Parameter | Description |
|---|---|
|Url, Resource | The URL of the Power Platform environment. Please always use a development environment for your development to make sure you are developing based on the latest version of your solution in development.
