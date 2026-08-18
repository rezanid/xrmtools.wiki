# Call Custom APIs and Dataverse messages

Xrm Tools can generate strongly typed `OrganizationRequest` and `OrganizationResponse` classes from message metadata, including Custom APIs and actions that do not already have SDK request types.

## Why generate message types

An untyped call relies on string keys and casts:

```csharp
var request = new OrganizationRequest("contoso_CalculateDeliveryQuote");
request["Weight"] = 12.5m;

var response = service.Execute(request);
var price = (Money)response["Price"];
```

Generated request and response classes make parameters discoverable, reusable, and refactor-friendly.

## Generate a request type

1. Create a partial class that derives from `OrganizationRequest`.
2. Add `[RequestProxy("message_unique_name")]`.
3. Put the caret on the attribute and press <kbd>Ctrl</kbd>+<kbd>.</kbd>.
4. Select **Fix request based on Dataverse metadata**.
5. Review the generated properties and data-contract metadata.

```csharp
using Microsoft.Xrm.Sdk;
using Microsoft.Xrm.Sdk.Client;

[RequestProxy("contoso_CalculateDeliveryQuote")]
public partial class CalculateDeliveryQuoteRequest : OrganizationRequest
{
}
```

Completion suggests visible messages from the active environment while you type the proxy name.

## Generate a response type

Create a class with `[ResponseProxy]` and apply **Fix response based on Dataverse metadata**:

```csharp
[ResponseProxy("contoso_CalculateDeliveryQuote")]
public partial class CalculateDeliveryQuoteResponse : OrganizationResponse
{
}
```

Run the refactoring again when the message changes. It adds or updates metadata-backed members without intentionally overwriting unrelated custom members.

## Execute the typed request

```csharp
var response = (CalculateDeliveryQuoteResponse)service.Execute(
    new CalculateDeliveryQuoteRequest
    {
        Destination = destinationReference,
        Weight = 12.5m,
        ServiceLevel = "Express"
    });

Money price = response.Price;
```

<!-- VIDEO PLACEHOLDER
Title: Generate and execute typed Dataverse message classes
Suggested length: 90–120 seconds
Show: use message-name completion, apply request and response refactorings, execute the typed request, then re-run after adding an API parameter.
-->

> [!TIP]
> **Video placeholder — Generate a typed message client.** Demonstrate both IntelliSense and safe regeneration after the API evolves.

## Next steps

- [Write a Custom API](Writing-a-Custom-API)
- [IntelliSense and refactorings](IntelliSense-and-Refactorings)
