# OData Editor

Use a `.odata` file to read and change Dataverse data from Visual Studio. Save requests alongside your code so you can rerun them, share them with your team, or turn them into a repeatable check.

## Run your first request

1. Select an environment in the **Xrm Tools** toolbar. See [Manage environments](Environment-Management) if you need to add one.
2. Create a file named `try-dataverse.odata` and open it in Visual Studio.
3. Paste the request below. Click **Send Request**, press **Ctrl+Shift+E** with the caret in the request, or use the play button in the response pane.

```http
GET /WhoAmI
```

Open **Body** in the response pane. `UserId` identifies the Dataverse user who ran the request. Xrm Tools uses the selected environment for the Web API address and authentication.

## Read and format queries

Use a table's Web API **entity set name** in the URL. The Account table uses `accounts`. This request reads up to five accounts with “Contoso” in the name and returns the two columns listed in `$select`.

```http
GET /accounts
    ?$select=accountid,name
    &$filter=contains(name,'Contoso')
    &$orderby=name
    &$top=5
```

Keep a URL on one line or split a `GET` URL into indented lines. Start the first query option with `?` and subsequent top-level options with `&`. Visual Studio's smart indent uses your tab and indent settings when you press **Enter** in a query. Use **Format Document** to tidy up existing queries.

Use **Ctrl+J** to request IntelliSense where you're typing. Suggestions depend on the selected environment and the position in the request. They include entity sets, alternate key columns, navigation properties, columns inside query options and nested expansions, actions and functions, and operation parameters where supported. Hover over a name or variable for details. Diagnostics flag issues such as malformed expressions and duplicate request names. Fold request sections using the editor margin.

Use `$expand` to include related rows. Here each Account can include up to three related Contacts, with only their full names selected. Use semicolons between options inside an expansion.

```http
GET /accounts
    ?$select=name
    &$expand=contact_customer_accounts($select=fullname;$top=3)
    &$top=5
```

### Copy a URL on one line

Place the caret inside a request or select text belonging to a single request. Right-click in the editor and use one of the commands just below **Copy**.

| Command | Example with `GET /accounts?$select=name` |
| --- | --- |
| **Copy relative URL** | `/accounts?$select=name` |
| **Copy absolute URL** | `https://contoso.crm.dynamics.com/api/data/v9.2/accounts?$select=name` |

Both commands copy the URL without the HTTP method, headers, body, or continuation line breaks. Spaces used in expressions and string literals are URL-encoded. The absolute command uses the selected environment for a relative request target. Copying a URL leaves the request unsent.

## Build requests from Dataverse Explorer

Open [Dataverse Explorer](Dataverse-Explorer) to find entity sets, columns, relationships, and alternate keys in the active environment.

Right-click a table and choose **Generate OData request**, then choose **GET**, **POST**, **PATCH**, or **DELETE**. The generated document includes a status assertion. Fill in the JSON body for **POST** or **PATCH** and the record ID for **PATCH** or **DELETE** before sending. For Custom APIs, use **Generate client code > OData** on the Custom API node.

### Drag items into a request

Start with `GET /accounts` or drag the **Account** table onto a blank line to create that request.

| Drag from Explorer | Drop in the editor | Result |
| --- | --- | --- |
| A column | The table's `GET` URL, or the matching `$expand` | Adds it to `$select` and creates `$select` if needed. An existing item stays in place. |
| A column | A `$orderby` list or a `$filter` position expecting a column | Inserts the property where it belongs. Finish the filter expression or add a sort direction as needed. |
| A related table | A `GET` URL or an existing `$expand` | Adds an expansion to the query at the drop point. If several navigation properties lead to the table, choose the one you want. |
| A relationship | The query or a nested expansion | Adds that relationship to `$expand`. Dropping an already expanded relationship moves the caret to the existing expansion. |
| A relationship while holding **Shift** | The URL path of a keyed row on either side of the relationship | Appends the navigation property to the path. For example, dropping the primary contact relation on `/accounts({{accountId}})` can produce `/accounts({{accountId}})/primarycontactid`. |
| An alternate key under **Keys** | A blank line or a matching table path without a key | Creates a `GET` request or adds a key predicate with placeholders. Fill in each key value before sending. |

Try dropping **Account Name** onto `GET /accounts` to get `GET /accounts?$select=name`. For a nested example, start with the request below and drop the **Full Name** column onto `primarycontactid`. The expansion becomes `primarycontactid($select=fullname)`.

```http
GET /accounts
    ?$select=name
    &$expand=primarycontactid
```

An alternate key defined on `accountnumber` yields a request like this. The example requires that the key exists in your environment and a row has the specified account number.

```http
@accountnumber = ACCT-001

GET /accounts(accountnumber='{{accountnumber}}')?$select=name
```

## Organize requests and variables

Start a new section with `###`. You can add a heading after the separator, such as `### Check the current user`. Use `#` or `//` for comments. Write headers directly below the request URL and leave a blank line before a JSON body. Relative URLs start at the Dataverse Web API root. Absolute request URLs must target the selected environment's Web API root.

Declare a variable with `@name = value` and reference it with double braces. Variable names are case-sensitive. You can reuse variables in URLs, headers, and request bodies.

```http
@rowLimit = 5

GET /contacts?$select=fullname&$top={{rowLimit}}
```

Hover over a reference to inspect its value or source. Use **Go To Definition** on a document variable or named-response reference to jump to its declaration. Use **Rename** to update a document variable or request name and its references together. Use `{{$guid}}` to generate a GUID per use. To reuse a single generated record ID in several steps, capture it in a response and reference that response.

### Set values per environment

Save the `.odata` file and place an `odata-client.env.json` file beside it or in a parent folder. Xrm Tools uses the nearest file and matches the selected environment by name. Use JSON strings for values.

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

Replace the names with your environment names. Remove the sample `@rowLimit` declaration to use the profile value. Document variables take priority over environment variables. For a saved file, the **Move to Environment Variables** quick action can move a declaration into the selected environment's profile. Keep credentials out of shared request and environment files.

## Chain requests and test responses

Give a request a unique, case-sensitive name with `# @name`. Later requests can read values from its response. Run the named request first when sending requests individually, or choose **Run Document** to send them in order.

This read-only scenario finds the signed-in user and checks that the user record has a full name. Set `includeContacts` to `true` to run the optional third step.

```http
@includeContacts = false

### Find the current user
# @name currentUser
# @assert status == 200
GET /WhoAmI

### Check the user record
# @assert status == 200
# @assert body.$.fullname != null
GET /systemusers({{currentUser.response.body.$.UserId}})?$select=fullname

### Optionally sample contacts
# @if {{includeContacts}} == true
# @assert status == 200
GET /contacts?$select=contactid,fullname&$top=5
```

| Syntax | Meaning |
| --- | --- |
| `{{currentUser.response.body.$.UserId}}` | Reads the `UserId` property at the root of the named JSON response. |
| `{{accounts.response.body.$.value[0].accountid}}` | Reads the first row's ID from a named list response. The response needs at least one row. |
| `{{createdAccount.response.headers.OData-EntityId}}` | Reads a response header from a named request if the server returned it. |
| `# @if {{includeContacts}} == true` | Evaluates a condition before sending. A false condition skips the request. |
| `# @assert body.$.fullname != null` | Checks a scalar value in the response. `status` checks the HTTP status code. |

Conditions and assertions support `==` and `!=`. Use JSON values such as `true`, `null`, `200`, or `"Contoso"` on the right, or use a variable or response reference. A missing JSON property causes an assertion evaluation error. For property names that contain special characters, use bracket notation such as `body.$["@odata.context"]`.

**Run Document** shows the target environment, request count, and any write methods before you confirm. It stops on a failed request or assertion. Skipped requests allow later steps to continue. Earlier requests may already have completed when a later one fails, and cancellation can leave work that Dataverse already received running on the server.

### Write and remove a test row

Use a development environment where you have permission to create and delete accounts. The first request asks Dataverse for the created row and captures its ID. The second uses that ID to delete the same row. If execution stops after creation, use the captured ID from the first response to clean up.

```http
### Create a test account
# @name createdAccount
# @assert status == 201
# @assert body.$.accountid != null
POST /accounts?$select=accountid,name
Content-Type: application/json
Prefer: return=representation

{
  "name": "Xrm Tools OData example {{$guid}}"
}

### Delete the test account
# @assert status == 204
DELETE /accounts({{createdAccount.response.body.$.accountid}})
```

## Inspect and export results

- **Body** shows the response content. **Headers** shows the HTTP response headers. **Raw** shows the request and response together with credential headers redacted.
- **Assertions** shows which checks passed, failed, or could not be evaluated.
- After **Run Document**, select a request in the results list to inspect its response. Use the copy or save icon to export the current tab. **Save all available response bodies as ZIP** collects response bodies from the run.
- Right-click the response pane and choose **Move to right** or **Move to bottom**. See [Settings](Settings-Reference) for the default preview location on newly opened documents.

## See also

- [Manage environments](Environment-Management)
- [Dataverse Explorer](Dataverse-Explorer)
- [Call Dataverse messages](Calling-Custom-APIs-and-Dataverse-Messages)
