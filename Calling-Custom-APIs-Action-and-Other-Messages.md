## Traditional Way

You can always use the OrganizationService to call PowerPlatform's API, Custom APIs and Actions using a code like the following that I have taken from Microsoft Learn [Use messages with the SDK for .NET](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/org-service/use-messages?tabs=sdk)

```csharp
public static Guid OrganizationRequestExample(IOrganizationService service) {

   // Instantiate an Entity instance of type 'account'
    var account = new Entity("account");
    account["name"] = "Test account";

   // Instantiate a collection of parameters with one item 'Target',
   // set to the account entity instance
    ParameterCollection parameters = new ParameterCollection
    {
        { "Target", account }
    };

   // Instantiate an OrganizationRequest instance setting the
   // RequestName and Parameters
    OrganizationRequest request = new OrganizationRequest()
    {
        RequestName = "Create",
        Parameters = parameters
    };

   // Send the request using the IOrganizationService.Execute method
    OrganizationResponse response = service.Execute(request);

   // Parse the output parameter 'id' from the Results
    return (Guid)response.Results["id"];
}
```

For a complex request with several parameters it can get complicated. If the request and response types are among the supported ones, you can easily construct a request and execute it, but if they are not (like the above) or it's your API, it can get long and error prone. You will have to carefully craft the request and response or create classes for the request and response to be able to reuse it with east. There is also [pac modelbuilder](https://learn.microsoft.com/en-us/power-platform/developer/cli/reference/modelbuilder) that can generate these classes for you, but it is tedious to manage with all those parameters and configurations lying around.

## Modern Way

Xrm Tools makes it a lot easier to call Custom APIs, Actions and other requests. 

### Creating Request Types

1. Create a class and decorate it with `[RequestProxy("MyCustomAPI")]`.

   ```csharp
   [RequestProxy("my_customapi")]
   public partial class MyCustomApiRequest { }
   ```

> [!Tip]
>
> As you start typing the request name, auto-completion will help you find the correct request.

2. Use the Visual Studio ***\*light bulb\**** (Ctrl + .) to generate the strongly-typed OrganizationRequest.
3. For your own Custom APIs and actions, you can keep the classes up-to-date as your API evolves – just run the refactoring again. It is smart enough not to override your changes and keep the modifications you might have done manually.

![Writing a typed request for an SDK Message using lightbulb action](.media/screenshots/write-typed-request.gif)

> [!Note]
>
> Your request class will be created based the C# version and the editing context being used. In the above video, I'm using C# 12.0 and have disabled nullable reference types. If you enable nullable reference types and a request parameter is optional, it will be annotated with null-forgiving character `?` and if not, it will be marked as `required`.

### Creating Response Types

Similar to requests, you need to create a class and annotate it with `[ResponseProxy("my_customapi")]` and generate the rest of the code using the lightbulb action.

![Writing a typed request for an SDK Message using lightbulb action](.media/screenshots/write-typed-response.gif)

### Sending and receiving messages

Now calling Custom API, Actions and other kinds of requests is just a call to IOrganizationService.Execute like below.

```csharp
var response = (MyCustomApiResponse)service.Execute(new MyCustomApiRequest
{
    BooleanParameter = true,
    StringParameter = "Hello, World!",
});
```

![Calling IOrganizationService.Execute to send requests and receive responses](.media/screenshots/call-request-response.gif)
