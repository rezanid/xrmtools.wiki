# Write Dataverse SQL queries

Use the Xrm Tools SQL editor to read Dataverse data from Visual Studio. Write a `SELECT` query in an `.xsql` file, run it against a selected environment, and inspect or export the results. Xrm Tools translates supported SQL to FetchXML. This is a read-only SQL dialect for Dataverse.

## Write and run your first query

Create or open an `.xsql` file. You can also right-click **Contact** in [Dataverse Explorer](Dataverse-Explorer) and choose **Generate Dataverse SQL query**. Try this query to list up to 25 active contacts in name order.

```sql
SELECT TOP (25) c.contactid, c.fullname
FROM contact AS c
WHERE c.statecode = 0
ORDER BY c.fullname, c.contactid;
```

Select a [Dataverse environment](Environment-Management) in the Xrm Tools toolbar, then click **Execute Dataverse SQL** in the results pane or press **Ctrl+Shift+E** with the SQL editor focused. If you select query text, the editor runs that selection as a standalone query. Each run accepts one query.

Use Dataverse logical names such as `contact` and `fullname`. Write aliases with `AS`. Names and keywords are case-insensitive, and output aliases keep their spelling. You can quote a name with brackets, as in `[fullname]`, and use `dbo.contact` or just `contact`. Put text in single quotes and double an apostrophe inside a string, as in `'O''Brien'`. Use `--` for a line comment or `/* ... */` for a block comment.

- Completion suggests tables, columns, and Choice values from the selected environment. Choosing a Choice label inserts its stored number.
- Drag a column from a table in the query to add it to `SELECT`. Drop a related table over a table name or drag a relationship from **Relations** to add an inner join. Choose a relationship if several match.
- Use **Format Document** to lay out the clauses. Right-click the results pane to move it to the right or bottom.

## Filter rows and pass parameters

Use `@name` for a value you want to supply at run time. Enter it without the `@` in the parameter dialog when you execute a query, open **Explain**, or choose **View FetchXML**. Each parameter supplies one value, including in an `IN` list. A repeated parameter must have compatible types everywhere it is used.

Save this as `ContactsByCity.xsql` and enter a city such as `Ghent` and a state such as `0`.

```sql
SELECT TOP (25) c.contactid, c.fullname
FROM contact AS c
WHERE c.address1_city = @city AND c.statecode = @state
ORDER BY c.fullname, c.contactid;
```

Use `=`, `<>`, `!=`, `<`, `<=`, `>`, and `>=` where the column type allows them. `IN` takes a nonempty list, `BETWEEN` includes both endpoints for numbers and dates, and `LIKE` takes a pattern such as `'Test%'`. Use the corresponding `NOT IN`, `NOT BETWEEN`, or `NOT LIKE` to invert a test. Choice, State, and Status filters use stored numbers. Boolean comparisons use `0` and `1`, and Boolean parameters also accept `false` and `true`.

Use `IS NULL` or `IS NOT NULL` to check for a missing value. A comparison involving a null is unknown, even when you put `NOT` in front of it. Add a separate `OR column IS NULL` if you also want rows with an unset value. `NOT` binds before `AND`, and `AND` before `OR`. Use parentheses for clarity.

```sql
SELECT c.contactid, c.fullname
FROM contact AS c
WHERE NOT (c.statecode = 0 OR c.firstname LIKE 'Test%')
ORDER BY c.contactid;
```

The query above is equivalent to `c.statecode <> 0 AND c.firstname NOT LIKE 'Test%'`. Contacts with no first name are excluded. You can also compare compatible columns on the same row of the `FROM` table, for example `c.createdon <= c.modifiedon`.

### Dates and times

Use ISO 8601 literals or parameters. Match the value to the column's Dataverse date behavior.

| Column behavior | Example value | Generated C# parameter |
| --- | --- | --- |
| User Local | `'2026-03-01T01:00:00+01:00'` or `'2026-03-01T00:00:00Z'` | `DateTimeOffset` |
| Date Only | `'2026-03-01'` | `DateTime` at midnight with `Kind.Unspecified` |
| Time Zone Independent | `'2026-03-01T08:30:00'` | `DateTime` with `Kind.Unspecified` |

For a time window with an exclusive end, use `createdon >= @start AND createdon < @end`. For an inclusive range of birthdays, use `birthdate BETWEEN '2000-01-01' AND '2000-12-31'`.

## Join related tables and check for child rows

This query shows each contact's account name when an account matches. The contact stays in the results if the join finds no account.

```sql
SELECT TOP (25) c.fullname, a.name AS account_name
FROM contact AS c
LEFT JOIN account AS a ON c.parentcustomerid = a.accountid
ORDER BY c.fullname, c.contactid;
```

Use `JOIN` or `INNER JOIN` to keep only matching rows. Use `LEFT JOIN` or `LEFT OUTER JOIN` to keep rows from the left side. Qualify columns when joining and select at least one column from the `FROM` table. Give duplicate result names distinct aliases, such as `c.fullname AS contact_name` and `a.name AS account_name`. Each `ON` clause must compare the columns of a direct Dataverse lookup relationship. You can join up to 15 sources, with each new source linked to the `FROM` table or an earlier inner-joined source.

`WHERE` filters the joined result. To find contacts without a matching account, add `WHERE a.accountid IS NULL`. A filter such as `a.name LIKE 'A%'` otherwise drops rows with no account.

Use `EXISTS` or `NOT EXISTS` to test for related rows while returning each contact at most once. This example finds contacts with no open tasks.

```sql
SELECT c.contactid, c.fullname
FROM contact AS c
WHERE NOT EXISTS (
    SELECT 1
    FROM task AS t
    WHERE t.regardingobjectid = c.contactid
      AND t.statecode = 0
)
ORDER BY c.contactid;
```

Give the child table its own alias. Put one direct lookup comparison to the outer `FROM` table at the top level, and combine it with any child filters using `AND`. This form supports one child table and works in ordinary queries.

## Choose the columns to return

### Wildcards

In a single-table query, `*`, `contact.*`, and `c.*` (with `FROM contact AS c`) select the same eligible columns. Xrm Tools expands the wildcard in logical-name order. Use **Explain** to see included and excluded columns and **View FetchXML** to inspect the generated list. The expansion uses readable, supported columns. It skips derived attributes, types such as File and Image, and columns with incomplete metadata.

You can mix a wildcard with explicit columns. In a join, qualify each wildcard with its table alias or unaliased table name.

```sql
SELECT TOP (10) c.*, a.name AS account_name
FROM contact AS c
LEFT JOIN account AS a ON c.parentcustomerid = a.accountid
ORDER BY c.contactid;
```

An expanded contact ID is named `c.contactid` in the grid and exports. The explicit alias remains `account_name`. Use `c.*, a.*` to expand both tables. An unmatched account yields null for every `a.*` column. Each wildcard expands where it appears in the `SELECT` list. Use explicit columns when you only need a few values.

### Lookup and multi-select Choice columns

Select a lookup to see the referenced record's name. If Dataverse omits the name, the grid shows its GUID. Filter Lookup, Customer, and Owner columns with `IS NULL`, `IS NOT NULL`, GUID equality or inequality, or `IN` and `NOT IN`. Use quoted GUIDs or parameters. For Customer and Owner, the filter compares record IDs and the returned value identifies the target table when Dataverse supplies it.

```sql
SELECT TOP (10) c.contactid, c.fullname, c.parentcustomerid AS customer
FROM contact AS c
WHERE c.parentcustomerid = @customerId
ORDER BY c.contactid;
```

Supply the existing account or contact GUID you want to find. To find contacts with no parent customer, use `WHERE c.parentcustomerid IS NULL`.

For multi-select Choice columns, the grid shows labels separated by semicolons and uses numeric IDs where a label is unavailable. The example uses a sample column and option IDs. Replace them with values from your environment.

```sql
SELECT c.fullname, c.new_interests AS interests
FROM contact AS c
WHERE CONTAINS_CHOICES(c.new_interests, @interest, 100000002)
ORDER BY c.fullname, c.contactid;
```

`CONTAINS_CHOICES` matches if a row has any of the listed choices. `NOT_CONTAINS_CHOICES` includes rows with none of the listed choices, including rows where the column is unset. Dataverse indexing can delay matches after a write.

Missing values appear as `<NULL>` in the grid and as `null` in JSON. A populated lookup and a multi-select Choice value can look like this in JSON. The GUID is illustrative.

```json
{
  "customer": {
    "id": "00000000-0000-0000-0000-000000000001",
    "logicalName": "account"
  },
  "interests": [100000001, 100000002]
}
```

If Dataverse supplies the lookup GUID without a target table name, `logicalName` is `null`. Lookup and multi-select Choice columns are available in ordinary projections and eligible wildcards. They cannot be used with `DISTINCT`, `GROUP BY`, aggregate arguments, or `ORDER BY`.

## Sort, page, and export results

`ORDER BY` defaults to ascending order. In an ordinary query, an unqualified sort name matches an explicit `SELECT` alias first, then a source column. Qualify the name, such as `c.fullname`, to refer directly to the source column. Choice columns sort by stored value. Memo columns cannot be sorted.

Use `TOP (n)` to cap an ordinary query at 1 to 5,000 rows. For an ordered slice of a single table, use `OFFSET … FETCH NEXT …` instead. This example returns the second row.

```sql
SELECT c.contactid, c.fullname AS contact_name
FROM contact AS c
ORDER BY contact_name, c.contactid
OFFSET 1 ROWS FETCH NEXT 1 ROW ONLY;
```

`ROW` and `ROWS` are interchangeable. The offset is a nonnegative integer literal and the fetch count is a positive integer literal. `ORDER BY` is required. Xrm Tools adds the primary key when needed to break ties. Use the window with ordinary single-table queries without `TOP`, `DISTINCT`, grouping, or aggregates.

Dataverse filters and orders the records. Xrm Tools reads and skips the preceding rows, then stops when the requested window is full. Deep offsets can be slow. If Dataverse does not provide a paging cookie, the simple-paging limit is 50,000 rows. The window can shift if records change between separate runs.

- Use the grid's paging controls when more results are available. Paging stays inside the window when you request one.
- **Copy** and **Save** export the current page as CSV by default. Use their menus for JSON or Markdown. Use **Save all results** to export from the beginning of the query's result, and cancel it from the progress area if needed.
- **Explain** shows the execution plan. **View FetchXML** shows the formatted request used for Dataverse and calls out client-side work such as applying a row window or a `HAVING` filter.

## Remove duplicates and summarize data

`DISTINCT` removes duplicate combinations of selected values. For example, return each city once.

```sql
SELECT DISTINCT c.address1_city AS city
FROM contact AS c
WHERE c.address1_city IS NOT NULL
ORDER BY city;
```

Use explicit projections and sort by selected columns. Select an ID explicitly if you need it in the results. Dataverse text fields that can exceed 2,000 characters, and text fields whose maximum length is unknown, are excluded from `DISTINCT` to avoid truncation. `DISTINCT` cannot be combined with grouping or aggregates.

Use aggregates on a single table. Give each aggregate an `AS` alias. With `GROUP BY`, include each grouped column in `SELECT` and group each nonaggregate item. For example, list cities with at least two contacts.

```sql
SELECT c.address1_city AS city, COUNT(*) AS contacts
FROM contact AS c
WHERE c.address1_city IS NOT NULL
GROUP BY c.address1_city
HAVING contacts >= 2
ORDER BY contacts DESC, city;
```

`COUNT(*)` counts rows, `COUNT(column)` counts non-null values, and `COUNT(DISTINCT column)` counts unique non-null values. `SUM` and `AVG` take numbers. `MIN` and `MAX` take numbers or date/time columns. Date/time and Memo columns cannot be grouped. Dataverse aggregates up to 50,000 input rows, so use a selective `WHERE` for large tables.

`HAVING` checks aggregates already in `SELECT` by alias or by repeating the expression. You can compare numeric aggregates, test for null and combine tests with `AND` or `OR`. Dataverse computes the aggregates first and Xrm Tools applies `HAVING` to those results. A grid page can therefore have zero matching rows even when another page is available.

## Use Dataverse-specific filters

These predicates run in Dataverse. For example, find active contacts owned by you or a team you belong to.

```sql
SELECT TOP (25) c.contactid, c.fullname
FROM contact AS c
WHERE IS_CURRENT_USER_OR_TEAM(c.ownerid) AND c.statecode = 0
ORDER BY c.fullname, c.contactid;
```

| Predicate | Example and meaning |
| --- | --- |
| `IS_CURRENT_USER(column)` | `IS_CURRENT_USER(c.createdby)` finds records you created. Accepts GUID, Lookup, and Owner columns. |
| `IS_CURRENT_USER_OR_TEAM(column)` | `IS_CURRENT_USER_OR_TEAM(c.ownerid)` finds records owned by you or your teams. Requires an Owner column. |
| `IS_TODAY(column)`, `IS_YESTERDAY(column)` | `IS_TODAY(c.createdon)` finds records created today. |
| `IN_LAST_DAYS(column, count)`, `IN_NEXT_DAYS(column, count)` | `IN_LAST_DAYS(c.createdon, 7)` finds records created in the last seven days. |
| `IN_LAST_HOURS(column, count)`, `IN_NEXT_HOURS(column, count)` | `IN_NEXT_HOURS(t.scheduledend, 3)` finds tasks due in the next three hours. Use a date and time column for hours. |
| `IS_THIS_FISCAL_YEAR(column)`, `IS_THIS_FISCAL_PERIOD(column)` | `IS_THIS_FISCAL_PERIOD(o.estimatedclosedate)` uses the organization's current fiscal period. |
| `IN_FISCAL_PERIOD_AND_YEAR(column, period, year)` | `IN_FISCAL_PERIOD_AND_YEAR(o.estimatedclosedate, @period, @year)` takes the fiscal period first and the year second. |
| `IS_DESCENDANT_OF(column, root)`, `IS_SELF_OR_DESCENDANT_OF(column, root)` | `IS_SELF_OR_DESCENDANT_OF(a.accountid, @root)` finds the root account and its descendants. Use the first form to exclude the root. |
| `CONTAINS_CHOICES(column, value, ...)`, `NOT_CONTAINS_CHOICES(column, value, ...)` | Take a multi-select Choice column and one or more numeric option IDs. |

Use whole numbers or parameters for counts, fiscal values, and Choice IDs. Dataverse uses its own date boundaries and your organization's fiscal calendar. The hierarchy predicates require the main table's primary ID column, a root GUID, and a configured hierarchical relationship. User and team filters use the identity running the query. Use the named negative Choice predicate where needed. General `NOT` around these Dataverse-specific functions is outside the supported subset.

## Generate a C# query for a plugin

Add the `.xsql` file to a C# plugin project and select a Dataverse environment. In the SQL results toolbar, choose **Enable SQL code generation**. This sets the file's **Custom Tool** to `XrmTools SQL Generator`. You can also set and run the tool manually in the file properties.

For the `ContactsByCity.xsql` example, call the generated extension method with the existing `IOrganizationService` from your plugin:

```csharp
var contacts = service.QueryContactsByCity("Ghent", 0);
```

Check the generated signature for your file. Parameters are typed based on how the query uses them. The generated helper runs through the project's Dataverse SDK and needs no Xrm Tools runtime dependency in Dataverse. It returns SDK entities with SDK values such as `EntityReference` for lookups and `OptionSetValueCollection` for multi-select Choices. Joined and aliased values can be wrapped in `AliasedValue`.

See [Writing a plugin](Writing-a-Plugin) for the plugin workflow.

## Use the CLI when available

If you have the Xrm Tools CLI available in your shell, use the same `.xsql` file and a configured environment profile. Replace `dev` with your profile name. Repeat `--param` once for each value.

```powershell
xrmtools sql validate ContactsByCity.xsql --env dev
xrmtools sql explain ContactsByCity.xsql --env dev --param city=Ghent --param state=0
xrmtools sql translate ContactsByCity.xsql --to fetchxml --env dev --param city=Ghent --param state=0
xrmtools sql execute ContactsByCity.xsql --env dev --param city=Ghent --param state=0
```

`execute` writes a JSON array with the projected results. `validate` checks syntax and can also check Dataverse metadata when an environment is available. `explain` and `translate` can read metadata to prepare the query. They do not retrieve result rows. Use `explain` when a query has client-side work such as `HAVING` or `OFFSET/FETCH` so you can see the full plan.

## Where the SQL subset stops

Use one read-only `SELECT` per run. Writes, batches, set operations, general scalar expressions, and unrestricted subqueries are outside the supported subset. Wildcards are available in ordinary projections and must be qualified across joins. For other Dataverse query features, see [Writing FetchXML queries](Writing-FetchXML-Queries).
