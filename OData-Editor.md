# OData Editor

Use a `.odata` file to read or change Dataverse data from Visual Studio. Write a request, run it against the environment selected in Xrm Tools, and inspect the response next to your code. Save useful requests so you can run them again or share them with your team.

## Run your first request

1. Select an environment in the **Xrm Tools** toolbar. If you haven’t added one yet, see [Manage environments](Environment-Management).
2. Create a text file named `try-dataverse.odata` and open it in Visual Studio.
3. Add the request below. Click **Send Request** above it, or put the caret on the request and press **Ctrl+Shift+E**. The play button in the response pane runs the request at the caret too.

```http
GET /WhoAmI
```

Open **Body** in the response pane. The response includes `UserId`, which identifies the Dataverse user who ran the request. Xrm Tools uses the selected environment for the Web API address and sign-in, so the file can start with just `/WhoAmI`.

## Read rows from a table

Use the table’s **Web API collection name** (called its *entity set name*). For example, the Account table uses `accounts`. The request below returns up to five accounts whose names contain “Contoso” and asks for just the columns shown in `$select`.

```http
GET /accounts
    ?$select=accountid,name
    &$filter=contains(name,'Contoso')
    &$orderby=name
    &$top=5
```

You can put all the options on one line or split them as shown. Use **Ctrl+J** to ask for suggestions where you’re typing. Suggestions use metadata from the selected environment, so you can discover custom tables, columns, relationships, and Dataverse actions and functions. Hover over a name for more details, or choose **Format Document** to tidy up a long query.

Add `$expand` to include related rows. For example, this request asks for the first three contacts for each of up to five accounts.

```http
GET /accounts
    ?$select=name
    &$expand=contact_customer_accounts($select=fullname;$top=3)
    &$top=5
```

## Keep several requests in one file

Start a new section with `###`. Use `#` or `//` for comments. Write headers directly below the request line and leave a blank line before a request body.

Give a request a name with `# @name` when you want to use its response later. In this example, the first request finds your user ID and the second uses it to read your user record.

```http
# @name currentUser
# @assert status == 200
GET /WhoAmI

###

# @assert status == 200
# @assert body.$.fullname != null
GET /systemusers({{currentUser.response.body.$.UserId}})?$select=fullname
```

Run the first request before trying the second. Or choose **Run Document** to run both in order. The editor keeps the named response available while you work in the document. In a response reference, `body.$` starts at the top of the JSON body. For a list of rows, `body.$.value[0]` selects the first row.

An assertion checks the response after the request finishes. In the example, `status == 200` checks the HTTP status, and `body.$.fullname != null` checks the JSON response. Open **Assertions** in the response pane to see what passed or failed. A failed request or assertion stops **Run Document** before it sends the remaining requests.

## Reuse values across requests and environments

Define a variable with `@name = value` and use it with double braces. Variable names are case-sensitive.

```http
@rowLimit = 5

GET /contacts?$select=fullname&$top={{rowLimit}}
```

To use different values in development and test, put an `odata-client.env.json` file beside a saved `.odata` file or in a parent folder. Xrm Tools uses the nearest file and looks up the name of the selected environment. Use JSON strings for the values, including numbers such as `"5"`.

```json
{
  "Development": {
    "rowLimit": "5"
  },
  "Test": {
    "rowLimit": "10"
  }
}
```

Replace the profile names with the ones from your Xrm Tools toolbar. Remove `@rowLimit = 5` from the document to use the selected profile’s value, because a variable defined in the document takes priority.

You can also use `{{$guid}}` to generate a fresh GUID when a request runs. To run a request only when a value matches, put a condition above it. For example, this request is skipped when `includeContacts` is set to `false`.

```http
@includeContacts = true

# @if {{includeContacts}} == true
GET /contacts?$select=fullname&$top=5
```

## Start from Dataverse Explorer

Right-click a table in **Dataverse Explorer** and choose **Generate OData request**. Pick **GET**, **POST**, **PATCH**, or **DELETE** to open an unsaved `.odata` document. The generated request includes a status assertion. Add the JSON columns for **POST** or **PATCH**, and fill in the row ID for **PATCH** or **DELETE**.

You can also right-click a Custom API and choose **Generate client code > OData**. That gives you a starting request for calling the API. For an example that creates a row, here’s a **POST** you can run in a development environment where you have permission to create accounts.

```http
# @assert status == 204
POST /accounts
Content-Type: application/json

{
  "name": "Contoso OData example"
}
```

## Inspect and save results

- Use **Body** to read the response, **Headers** to inspect HTTP headers, and **Raw** to see the request and response together.
- After **Run Document**, select a request in the results list to inspect its response.
- Use the save icon beside the response tabs to save the selected tab. When there are multiple response bodies, use **Save all available response bodies as ZIP**.
- Right-click the response pane and choose **Move to right** or **Move to bottom** to change where it opens.

## See also

- [Manage environments](Environment-Management)
- [Dataverse Explorer](Dataverse-Explorer)
- [Call Dataverse messages](Calling-Custom-APIs-and-Dataverse-Messages)
