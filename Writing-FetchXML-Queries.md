# Write FetchXML queries

Use the FetchXML editor to write and test Dataverse queries in Visual Studio. Run the same file from the command line for scripts or CI, or use a `.fetch` item to generate a C# method.

## Create and run a query

- In a plugin project, use **Add > New FetchXML file…** to create a numbered `.fetch` file.
- Choose **Add > New Item > Power Platform FetchXML Query** to name the file and attach the C# generator.
- To edit an existing query, open its `.fetch` or `.fetchxml` file.

Try this query against the Contact table. It returns up to 25 active contacts, sorted by name.

```xml
<fetch top="25">
  <entity name="contact">
    <attribute name="contactid" />
    <attribute name="fullname" />
    <filter>
      <condition attribute="statecode" operator="eq" value="0" />
    </filter>
    <order attribute="fullname" />
  </entity>
</fetch>
```

Select a Dataverse environment in the Xrm Tools toolbar, then click **Execute query** above `<fetch>` or press **Ctrl+Shift+E**. The editor runs the current text, including unsaved edits. By default, saving also runs the query. Change that under **Tools > Options > Xrm Tools > FetchXML** if you prefer manual execution.

## Get help while editing

- XML and FetchXML diagnostics, grammar completion, formatting, and folding work offline. New queries can start with a plain `<fetch>` element. Existing files can keep their old schema reference when you open them in the FetchXML editor.
- With a Dataverse environment selected, completion suggests table and column logical names, join columns, and choice, state, and status values. For example, inside a condition on `statecode`, completion shows readable labels and inserts the stored value. Press **Ctrl+J** to request completion manually.
- Hover over an entity or its name for the table’s display name, type, and available description. Hover over a column or operator for more detail.
- Typing `=` after an attribute name adds quotes. Typing `</` offers the closest closing tag. Use **Format Document** or **Format Selection** to fix indentation.

See the [Dataverse FetchXML grammar](FetchXML-Grammar) for supported elements and operators.

## Build queries from Dataverse Explorer

Right-click **Contact** and choose **Generate FetchXML query** for a starter query with a row limit. You can also drag a table into an empty FetchXML file.

- Drop a column onto its table’s `<entity>` or `<link-entity>` to select it. Drop it onto that table’s `<filter>` to create a condition with the caret in the value.
- Drop a related table onto an existing `<entity>` or `<link-entity>`. Xrm Tools inserts the join when it finds one available relationship. When several are available, choose from the menu at the drop point.

## Page through and export results

Use **Previous page** and **Next page** in the results pane. The default page size is 500 rows. Set `count="100"` on `<fetch>` to request 100 rows per page, or use `top="25"` for a query capped at 25 rows without pagination. Paging uses the query, parameter values, and environment from the last successful run. Execute again to use your edits.

- **Copy** and **Save** export the current page as CSV. Use either button’s chevron to choose JSON or Markdown.
- In the **Save** menu, choose **Save all results** to export from page one. You can cancel from the progress area. The destination file is replaced after the export succeeds.

Right-click the pane and choose **Move to bottom** or **Move to right** to change its position.

## Use parameters

Use `{{name}}` for a value in an XML attribute and `{{name:default}}` to give it a starting value. Use `<param>` when you need to supply a whole XML fragment.

Save this example as `ContactsByCity.fetch`. It defaults to active contacts in Brussels. The optional fragment can add another condition.

```xml
<fetch>
  <entity name="contact">
    <attribute name="contactid" />
    <attribute name="fullname" />
    <filter>
      <condition attribute="address1_city" operator="eq" value="{{city:Brussels}}" />
      <condition attribute="statecode" operator="eq" value="{{stateCode:0}}" />
      <param name="extraFilter" />
    </filter>
    <order attribute="fullname" />
  </entity>
</fetch>
```

In Visual Studio, **Execute query** opens a parameter dialog. Enter `Ghent` for `city` to try another city. For `extraFilter`, enter this XML or leave it empty.

```xml
<condition attribute="emailaddress1" operator="not-null" />
```

Put XML inside `<param>…</param>` in the file to supply a default fragment. Preview runs triggered by saving or editing use the defaults in the file.

## Run from the CLI

Use the same `ContactsByCity.fetch` file with an environment profile you’ve already configured. Run `xrmtools env list` to find your profile name. The command uses the selected profile when you omit `--environment`.

```bash
xrmtools fetchxml run ContactsByCity.fetch --environment dev --param city=Ghent --param stateCode=0
```

Repeat `--param` for scalar values. Quote the whole argument if the value contains spaces. For XML fragments or reusable inputs, save a flat JSON object as `contacts.json`.

```json
{
  "city": "Brussels",
  "stateCode": 0,
  "extraFilter": "<condition attribute=\"emailaddress1\" operator=\"not-null\" />"
}
```

Use `--params-file` to load it. The query determines whether each value is a scalar or an XML fragment. A command-line scalar override takes precedence over the file value, which takes precedence over the query default. Parameter names are case-sensitive. The CLI reports a missing required scalar or an invalid fragment before sending the query.

```bash
xrmtools fetchxml run ContactsByCity.fetch --environment qa --params-file contacts.json --output csv --output-file contacts.csv
```

The CLI follows pages automatically and respects limits in the query. It writes JSON to stdout by default. Choose `--output csv` or `--output markdown` for another format. With `--output-file`, the destination is replaced after the run succeeds.

### Check results in CI

Use an explicit automation profile so the job targets the intended environment. For a profile created with `--credentials CI` and client-secret authentication, provide `CI_CLIENT_ID`, `CI_TENANT_ID`, and `CI_CLIENT_SECRET` through the job’s configuration. See the [CLI authentication guide](https://github.com/rezanid/xrmtools/blob/main/src/XrmTools.Cli/README.md#app-only-authentication-for-automation) for profile and application user setup, certificates, and workload identity.

If your test data contains exactly one active contact with an email address in Brussels, check it with the same query and parameter file.

```bash
xrmtools fetchxml run ContactsByCity.fetch --environment ci --params-file contacts.json --expect-rows 1
```

The command runs without prompting. It returns `0` on success, `3` when the row count differs, `1` for an execution error, `2` for invalid input or configuration, and `130` when canceled. Use `--expect-rows 0` to check that a query finds no violations. The assertion counts the rows returned by the query. A query limited to one row can check existence, while a uniqueness check needs a query without that limit.

## Call a query from C#

Use a project item with the **XrmTools FetchXML Generator** custom tool. For example, save the first query on this page as `ActiveContacts.fetch` and open the generated `.g.cs` file to see its signature.

```csharp
var contacts = organizationService.QueryActiveContacts();
```

Parameterized queries expose method arguments. The method name and return type depend on the filename and Scriban template.

To pass a setting to a custom template, put an XML comment above `<fetch>`. For example, `<!-- fx.return_mode: single -->` makes `settings.return_mode` available to the template. The template must use that setting for it to change the generated code. See [Customize code-generation templates](Customizing-Code-Generation-Templates).

## Next steps

- [Dataverse FetchXML grammar](FetchXML-Grammar)
- [Generated code reference](Generated-Code-Reference)
- [FetchXML settings](Settings-Reference#fetchxml-settings)
- [Troubleshooting FetchXML](Troubleshooting#fetchxml)
