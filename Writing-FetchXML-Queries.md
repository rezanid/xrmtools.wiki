With XRM Tools writing FetchXML queries is very easy. You can just create .fetch queries in Visual Studio with live preview and call them directly from your code - no more shuffling external tools and string manipulations anymore.

Think of .fetch files as strongly-integrated, executable FetchXML assets—edited, previewed, and consumed directly from your code.

## Prefer a Video?
If you prefer you can watch the following walkthrough video in YouTube: [How to Build FetchXML Queries in Visual Studio (With Live Preview)](https://youtu.be/FHKNbbjpJcs). The video walks through creating a query, using live preview, and calling it from code.

## Writing a FetchXML Query
1. Right-click in Solution Explorer and select Add > New FetchXml file in the context menu.
2. Write your FetchXML query in the editor. Each time you save your query, it will be executed and the result will be displayed side-by-side with your query. Saving your query will also generate the necessary code to run your query.
3. Call your query from anywhere in your code using the extension method generate for you. For example:

```csharp
var result = MyOrganizationService.ExecuteMyQuery();
```

## Parametric Queries
Sometimes you need to build parametric queries that can be passed values at runtime. There are two ways you can build parametric queries.
1. Parametric attribute values
2. Parametric query parts

Use parametric attribute values when only values change; use parametric query parts when structure needs to change.

### Parametric attribute values
If you only need to make an attribute value in your query parametric, you just need to replace the value with `{{parameter:default-value}}` syntax.

You don't need to define a default value for your parameter, but having one will let you test your query in the live preview smoothly.

In the following example, the aggregate attribute is parametric and it has a default value "count". 

```xml
<fetch aggregate="true" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="../.xrmtools/schemas/Fetch.xsd">
  <entity name="account">
    <attribute name="accountid" aggregate="{{aggregate:count}}" alias="account_aggregate"/>
  </entity>
</fetch>
```

### Parametric query parts
If you need to make a part of your query parametric, you will need to use `<param name="parameter-name">` element.

In the following example, the entire filter part is parametric and can be replaced at runtime.

```xml
<fetch distinct="false" aggregate="true" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="../.xrmtools/schemas/Fetch.xsd">
  <entity name="account">
    <attribute name="accountid" aggregate="count" alias="account_count"/>
    <param name="filterXml"/>
  </entity>
</fetch>
```

If you prefer to provide a default value, you'll just need to add the default value as the content of `<param>` element - like the following example:

```xml
<fetch distinct="false" aggregate="true" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="../.xrmtools/schemas/Fetch.xsd">
  <entity name="account">
    <attribute name="accountid" aggregate="count" alias="account_count"/>
    <param name="filterXml"/>
      <filter type="and">
        <condition attribute="name" operator="like" value="a%" />
      </filter>
    </param>
  </entity>
</fetch>
```

## Customizing FetchXML Editor

You can customize the editor from the menu Tools > Options > Xrm Tools. For example you can split the editor/preview horizontally or set the preview to run your query as you type.

## Customizing Code Generation

Just like plugin code generation or entity code generation, FetchXML also uses Scriban templates for code generation. The name of the template file is "FetchXml.sbncs".

## Providing Configuration in Queries

If you want your custom code generation to work differently based on configuration passed from your queries you can send configuration values in key-value pairs to your code generation template. Your configurations should be written as XML comments, using the following format:

```xml
<!--fx.key : value-->
```

Configurations should be written at the top of your queries. In your templates these configurations can be accessed from `settings.key`.

## Read Next:

* [Plugin Code Generation](Plugin-Code-Generation)