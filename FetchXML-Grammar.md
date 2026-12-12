# Dataverse FetchXML grammar

This is the grammar for Dataverse retrieval queries reconstructed from Microsoft Learn. It covers the query XML sent to the Web API or SDK, including syntax documented only in task articles and examples. Model-driven view and report definitions are outside this scope. Xrm Tools supports its own parameter and schema annotations in `.fetch` files. [Microsoft Learn FetchXML reference][reference] · [Writing FetchXML queries](Writing-FetchXML-Queries)

## XML structure

FetchXML uses unqualified XML element names. Apply standard XML quoting, escaping, and well-formedness rules. The notation below uses `?` for zero or one, `*` for zero or more, and `&` for children that may be interleaved while retaining their individual cardinalities. Preserve the order of repeated `order` elements and of operands in a `condition`.

```text
document       = fetch
fetch          = element "fetch" { entity }
entity         = element "entity" { table-children }
join           = element "link-entity" { table-children }
filter-link    = element "link-entity" { table-children }
table-children = all-attributes? & attribute* & order* & join* & filter?
filter         = element "filter" { condition{0..500} & filter* & filter-link* }
condition      = element "condition" { value* }
value          = element "value" { XML text }
all-attributes = empty element "all-attributes"
attribute      = empty element "attribute"
order          = empty element "order"
```

`join` and `filter-link` share the same XML name and element shape. Their parent determines the available link types. The projection and operand rules below further constrain the tree. [Entity][entity] · [Link entity][link] · [Filter][filter] · [Condition][condition] · [Value][value] · [Ordering][ordering]

The production above follows the documented child counts. Dataverse v9.2 accepted two direct `filter` children of `entity` in both sibling orders. Both returned zero rows for contradictory predicates, matching the single-filter `and` control. Preserve the siblings and avoid a cardinality error for this tested case. [Entity][entity]

## Element attributes

Attributes are optional unless marked **required**. `bool` uses `true` or `false` in generated queries. Recognize `1` and `0` for compatibility with the published Boolean types and Quick Find examples. `logical name` refers to Dataverse metadata for the table or column in scope. `text` is an XML attribute string.

| Element | Attributes and domains |
| --- | --- |
| [`fetch`][fetch] | `aggregate`, `distinct`, `latematerialize`, `no-lock` (legacy), `returntotalrecordcount`, `useraworderby` (bool). `count`, `page`, `top` (positive integers). `aggregatelimit` (integer lower than 50,000). `paging-cookie` (opaque text). `datasource` (`retained` or `bin`, omit for ordinary queries). `options` (comma-separated hints listed below). |
| [`entity`][entity] | `name` **required** (table logical name). |
| [`link-entity`][link] | `name` **required** (linked table logical name). `from` (column on the linked table), `to` (column on its immediate parent table), `alias` (text), `link-type` (see below), `intersect` (bool). |
| [`attribute`][attribute] | `name` **required** (column logical name), `alias` (unique output name), `aggregate` (`avg`, `count`, `countcolumn`, `max`, `min`, `sum`), `groupby`, `distinct`, `usertimezone` (bool), `dategrouping` (`day`, `week`, `month`, `quarter`, `year`, `fiscal-period`, `fiscal-year`), `rowaggregate` (`CountChildren`). |
| [`order`][order] | `attribute` (column logical name) or `alias` (projected column alias). Supply a sort key. `descending` (bool, defaults to `false`), `entityname` (link alias on a root-entity order). |
| [`filter`][filter] | `type` (`and` by default, or `or`), `hint` (`union`), `isquickfindfields`, `overridequickfindrecordlimitenabled`, `overridequickfindrecordlimitdisabled` (bool flags, Quick Find examples use `1`). |
| [`condition`][condition] | `operator` **required** (see operator table), `attribute` **required for ordinary column predicates** (column logical name), `entityname` (link alias or table name for a post-join predicate), `value` (typed literal), `valueof` (column logical name, `linkAlias.columnLogicalName`, or `rootLogicalName.columnLogicalName` in the nested filter case verified below). |
| [`all-attributes`][all-attributes], [`value`][value] | No attributes in the current query reference. |

### Joins and filters

| Parent of `link-entity` | `link-type` values and behavior |
| --- | --- |
| `entity` or `link-entity` | `inner` (default), `outer` (left outer join), `exists` and `in` (semi-joins without linked column output), `matchfirstrowusingcrossapply` (one matching linked row, with linked column output available). |
| `filter` | `any` (exists a match), `not any` (no match), `all` (a key match exists and none of the key matches satisfy the link filter), `not all` (same behavior as `any`). These are predicates combined by the parent filter's `type` and produce no linked column output. The spaces in `not any` and `not all` are part of the tokens. |

- Select the link-type set from the immediate parent. An ordinary join can be nested inside a filter link to qualify the related records. The Web API probes below verify an `inner` join inside an `any` link. [FetchXML Builder issue #1095][fxb-nested-links]
- Resolve `from` against the linked table and `to` against its immediate parent. Prefer explicit, type-compatible keys. Dataverse can infer keys in documented relationship cases, including a system many-to-many relationship when both keys are omitted. An explicit `alias` allows references from elsewhere in the query. `intersect` declares a link used only for joining and has no execution effect by itself. [Link entity][link] · [Join tables][joining]
- File, Image, multi-select Choice, and PartyList columns are unsupported as join keys. With `matchfirstrowusingcrossapply`, linked result keys use column schema names without the link alias prefix. [Join tables][joining]
- A link-local filter normally applies during the join. For a predicate evaluated after an outer join, use `condition/@entityname` with the explicit link alias or the linked table name when no alias exists. With `valueof`, resolve an unqualified column in the same table and a link-qualified column through its explicit alias. In a nested linked-table filter, resolve a qualifier equal to the root table's logical name against the root table, even when the root has no explicit alias. Column comparisons require matching column types and one of `eq`, `ne`, `gt`, `ge`, `lt`, `le`. [Filter rows][filtering]
- The query-wide limits are 15 `link-entity` elements and 500 combined `condition` and `link-entity` elements. The `union` hint applies once per query to an `or` filter across tables. Dataverse lifts a nested hinted filter to the root and ignores the hint at more than three levels deep. Quick Find flags select Quick Find behavior or temporarily apply or bypass its record limit. [Join limits][joining] · [Condition limits][filtering] · [Union hint][optimizing] · [Quick Find][quick-find]

### Projection, ordering, and retrieval

- On the base table, omitting the projection or using `all-attributes` requests all columns. Select explicit columns when authoring queries. On a link, omitting the projection is also the documented way to use the link for joining alone. Aggregate queries set `fetch/@aggregate="true"` and use either an aggregate function or `groupby="true"` on each projected column. Give each projection a unique alias when generating queries. The fiscal-period example omits the group alias, so a missing group alias is suitable for a diagnostic suggestion. `attribute/@distinct` applies to `countcolumn`. `dategrouping` applies to grouped DateTime columns, with the user's time zone by default and UTC for `usertimezone="false"`. `rowaggregate="CountChildren"` is a separate projection for a table with a hierarchical relationship. [Select columns][selecting] · [Link entity][link] · [Aggregate data][aggregating]
- Use `order/@alias` for grouped projections. The [order reference][order] marks `attribute` as required, and the [aggregation examples][aggregating] show alias-only orders. Dataverse applies root orders before link-local orders. To give a linked column precedence, put its order on the root entity and set `entityname` to the link alias. Sorts on choice columns use labels by default and integer values with `useraworderby="true"`. [Order rows][ordering]
- Use `top` or pagination. `top` is incompatible with `count`, `page`, and `returntotalrecordcount`. Start paging at `page="1"`, use the requested page size in `count`, and carry forward the returned cookie when available. The documented default and maximum page sizes are 5,000 for standard tables and 500 for elastic tables. Choose a stable order for paging. When using `distinct`, supply an order for consistent paging because Dataverse cannot rely on its implicit primary-key order. `aggregatelimit` lowers the default aggregate input limit of 50,000 rows. [Fetch][fetch] · [Page results][paging] · [Count rows][counting] · [Order rows][ordering] · [Aggregate data][aggregating]
- The documented `options` tokens are `ForceOrder`, `DisableRowGoal`, `EnableOptimizerHotfixes`, `LoopJoin`, `MergeJoin`, `HashJoin`, `NO_PERFORMANCE_SPOOL`, and `ENABLE_HIST_AMENDMENT_FOR_ASC_KEYS`. Microsoft recommends SQL hints only when directed by support. [Fetch options][fetch] · [Optimize performance][optimizing]

## Condition operators

Each row gives the operand form and the documented column family. Use no operand for contextual operators, `value="…"` for one literal, and one `<value>…</value>` per list item or positional operand. Use `valueof` in place of a literal for the six column-comparison operators listed above. Apply datatype checks using metadata after parsing the XML string. Datetime operators involving hours or minutes are unavailable on date-only behavior. [Condition][condition] · [Operator reference][operators] · [Filter rows][filtering] · [Choices columns][choices]

| Operands | Column family | Operator values |
| --- | --- | --- |
| None | Choice, Datetime, Hierarchical, Number, Owner, String, Unique Identifier | `null`, `not-null` |
| None | Unique Identifier | `eq-businessid`, `ne-businessid`, `eq-userid`, `ne-userid` |
| None | Number | `eq-userlanguage` |
| None | Owner | `eq-userteams`, `eq-useroruserteams` |
| None | Hierarchical security | `eq-useroruserhierarchy`, `eq-useroruserhierarchyandteams` |
| None | Datetime | `yesterday`, `today`, `tomorrow`, `last-seven-days`, `next-seven-days`, `last-week`, `this-week`, `next-week`, `last-month`, `this-month`, `next-month`, `last-year`, `this-year`, `next-year`, `last-fiscal-period`, `this-fiscal-period`, `next-fiscal-period`, `last-fiscal-year`, `this-fiscal-year`, `next-fiscal-year` |
| One literal or column | Choice, Datetime, Hierarchical, Number, Owner, String, Unique Identifier | `eq`, `ne` |
| One literal or column | Number, Datetime, String | `gt`, `ge`, `lt`, `le` |
| One literal | Legacy spelling for `ne` | `neq` (deprecated) |
| One pattern | String | `like`, `not-like`, `begins-with`, `not-begin-with`, `ends-with`, `not-end-with` |
| One record ID | Hierarchical | `above`, `eq-or-above`, `under`, `eq-or-under`, `not-under` |
| One date | Datetime | `on`, `on-or-after`, `on-or-before` |
| One fiscal period or year number | Datetime | `in-fiscal-period`, `in-fiscal-year` |
| One count | Datetime | `last-x-hours`, `last-x-days`, `last-x-weeks`, `last-x-months`, `last-x-years`, `last-x-fiscal-periods`, `last-x-fiscal-years`, `next-x-hours`, `next-x-days`, `next-x-weeks`, `next-x-months`, `next-x-years`, `next-x-fiscal-periods`, `next-x-fiscal-years`, `olderthan-x-minutes`, `olderthan-x-hours`, `olderthan-x-days`, `olderthan-x-weeks`, `olderthan-x-months`, `olderthan-x-years` |
| Two children, lower then upper bound | Number, Datetime | `between`, `not-between` |
| Two children, fiscal period then fiscal year | Datetime | `in-fiscal-period-and-year`, `in-or-after-fiscal-period-and-year`, `in-or-before-fiscal-period-and-year` |
| One or more children | Choice, Number, Owner, String, Unique Identifier | `in` |
| One or more children | Number in the operator reference. A Dataverse v9.2 probe also verified a GUID primary-key column with two GUID operands. | `not-in` |
| One or more children | Multi-select Choice | `contain-values`, `not-contain-values` |

## Examples

Find active accounts in either city that have no primary contact or whose primary contact has no email. The link still returns accounts that have no match because the email predicate is evaluated after the outer join and is inside the root filter.

```xml
<fetch top="25">
  <entity name="account">
    <attribute name="name" />
    <order attribute="name" />
    <link-entity name="contact" from="contactid" to="primarycontactid"
                 alias="pc" link-type="outer" />
    <filter>
      <condition attribute="statecode" operator="eq" value="0" />
      <condition attribute="address1_city" operator="in">
        <value>Ghent</value>
        <value>Brussels</value>
      </condition>
      <condition entityname="pc" attribute="emailaddress1" operator="null" />
    </filter>
  </entity>
</fetch>
```

Find contacts who are a primary contact on at least one active account, or whose first and last names match. The related-record predicate contributes a branch of the `or`.

```xml
<fetch>
  <entity name="contact">
    <attribute name="fullname" />
    <filter type="or">
      <link-entity name="account" from="primarycontactid" to="contactid" link-type="any">
        <filter>
          <condition attribute="statecode" operator="eq" value="0" />
        </filter>
      </link-entity>
      <condition attribute="firstname" operator="eq" valueof="lastname" />
    </filter>
  </entity>
</fetch>
```

Group accounts by year of creation in UTC and count the rows. The order refers to the group alias.

```xml
<fetch aggregate="true">
  <entity name="account">
    <attribute name="createdon" alias="created_year" groupby="true"
               dategrouping="year" usertimezone="false" />
    <attribute name="accountid" alias="account_count" aggregate="count" />
    <order alias="created_year" />
  </entity>
</fetch>
```

## LSP interpretation

- Parse XML into a recoverable tree, then validate element placement, attribute domains, and operand shape. Use Dataverse metadata to resolve tables, columns, aliases, relationship keys, and operator compatibility. A missing metadata connection should leave the grammar available for completion.
- The [condition reference][condition] marks `attribute` optional. Report a missing `attribute` as an error on completed ordinary column predicates, including predicates that supply only `alias`. The [filter reference][filter] omits `filter` from its parent table, and the [filtering guide][filtering] explicitly permits nesting. Treat the two linked-table contexts and alias-only orders as described above.
- Use the current query articles for completions and retain unknown attributes and values in the tree. For older queries, recognize `fetch/@mapping="logical"`, which appears in a Microsoft request example. The older XSD also lists `version`, UI and report attributes, and lowercase `countchildren`. Preserve these on round-trip and prefer the current documented `CountChildren` spelling for completion. Allow for runtime differences where Learn gives no firm rule, such as combining `all-attributes` with explicit projections or using `not-in` outside its listed column family. [Choices example][choices] · [Legacy XSD][legacy-xsd] · [Attribute][attribute] · [Operators][operators]

### FetchXML Builder compatibility notes

The XrmToolBox plugin's bundled XSD has the same nine query elements and the same 83 operator tokens as the Microsoft Learn grammar above. Its completion and validation code provides additional evidence for existing queries. [FetchXML Builder XSD][fxb-schema]

| Syntax | Evidence and LSP handling |
| --- | --- |
| `condition/@alias` | FetchXML Builder completes projected column aliases here. Preserve the attribute on import. Dataverse rejected both alias-only predicates below even though the projection alias existed. When the probes supplied both attributes, the results followed the column named by `attribute`. [Alias completion][fxb-aliases] |
| `condition/@uiname`, `@uitype`, `@uihidden` and `value/@uiname`, `@uitype` | Lookup display metadata and a visibility flag from Advanced Find. The plugin and the legacy XSD recognize these. Preserve them on round-trip and keep them out of query-literal validation. [Plugin schema][fxb-condition-schema] · [Legacy XSD][legacy-xsd] |
| `entity` or `link-entity` with `enableprefiltering` and `prefilterparametername` | Microsoft documents these for Fetch-based SSRS reports. Preserve them when editing those queries. [Report prefiltering][report-prefiltering] · [Plugin schema][fxb-schema] |
| `operator="not-on"` | The graphical builder offers SDK `NotOn` on DateTime columns and its serializer maps the enum name to `not-on`. Microsoft marks `NotOn` for internal use, and both the current operator reference and the plugin's own XSD omit the token. Preserve existing text and leave it out of completion. [Operator mapping][fxb-operator-mapping] · [DateTime operator list][fxb-datetime-operators] · [SDK operator reference][sdk-operators] |
| `contains` and `does-not-contain` | The plugin flags these SDK-derived spellings as unsupported in FetchXML. For ordinary substring filters, complete `like` or `not-like` with wildcard patterns. Reserve `contain-values` and `not-contain-values` for multi-select Choice. [Condition validation][fxb-condition-validation] · [Operator reference][operators] |

### Dataverse Web API verification

These read-only probes ran against Dataverse Web API v9.2. The nested query starts at `account`, uses an `any` link to the creating `systemuser`, and joins `contact` by the same creator. The join keys guarantee that `contact.createdby` equals `account.createdby` for every candidate. The comparison runs inside the contact link's filter.

| Probe | Observed result |
| --- | --- |
| `attribute="accountid"` with `not-null` and `null` | One row and zero rows, respectively. |
| Flat `any` and `any` with a nested `inner` | Each returned the same account as the positive column control. |
| `attribute="createdby" valueof="account.createdby"` with `eq` and `ne` | `eq` returned the same account as the nested join control. `ne` returned zero rows. |
| `alias="probe_id"` with `not-null` and `null`, omitting `attribute` | Both failed with `0x8004111e` and `Attribute: attribute not found in XNode:`. The positive column control returned the projected `probe_id` alias. |

All nine follow-up probes executed successfully. The exported responses show the following behavior.

| Follow-up probe | Observed result |
| --- | --- |
| `siblingFiltersPresentFirst` and `siblingFiltersNullFirst` | Both returned zero rows, as did `singleFilterControl`. The two contradictory sibling filters behaved like a single `and` filter in either order. The `visibleAccount` control returned one row. |
| `guidNotIn` | `not-in` on `accountid` with two GUID `value` children returned the same account as `visibleAccount`. `guidInControl` returned zero rows. Avoid a datatype error for this tested GUID form. |
| `aliasWithAttributeNotNull` and `aliasWithAttributeNull` | The fixture returned one row with a null `parentaccountid`. Both predicates supplied `attribute="accountid"` and `alias="probe_parent"`, the projection alias for `parentaccountid`. `not-null` returned the fixture row and `null` returned zero rows, matching the nullability of `accountid`. |

[reference]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/reference/
[fetch]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/reference/fetch
[entity]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/reference/entity
[link]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/reference/link-entity
[filter]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/reference/filter
[condition]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/reference/condition
[attribute]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/reference/attribute
[order]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/reference/order
[all-attributes]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/reference/all-attributes
[value]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/reference/value
[operators]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/reference/operators
[joining]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/join-tables
[filtering]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/filter-rows
[ordering]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/order-rows
[selecting]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/select-columns
[aggregating]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/aggregate-data
[paging]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/page-results
[counting]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/count-rows
[optimizing]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/fetchxml/optimize-performance
[quick-find]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/quick-find
[choices]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/multi-select-picklist
[legacy-xsd]: https://learn.microsoft.com/fr-fr/power-apps/developer/data-platform/fetchxml-schema
[fxb-schema]: https://github.com/rappen/FetchXMLBuilder/blob/53a522d3d3020ec0a6befa3f075771e678e1028d/FetchXmlBuilder/Resources/fetch.xsd
[fxb-condition-schema]: https://github.com/rappen/FetchXMLBuilder/blob/53a522d3d3020ec0a6befa3f075771e678e1028d/FetchXmlBuilder/Resources/fetch.xsd#L13-L45
[fxb-aliases]: https://github.com/rappen/FetchXMLBuilder/blob/53a522d3d3020ec0a6befa3f075771e678e1028d/FetchXmlBuilder/DockControls/XmlContentControl.cs#L758-L769
[fxb-nested-links]: https://github.com/rappen/FetchXMLBuilder/issues/1095
[fxb-operator-mapping]: https://github.com/rappen/FetchXMLBuilder/blob/53a522d3d3020ec0a6befa3f075771e678e1028d/FetchXmlBuilder/ControlsClasses/OperatorItem.cs#L102-L120
[fxb-datetime-operators]: https://github.com/rappen/FetchXMLBuilder/blob/53a522d3d3020ec0a6befa3f075771e678e1028d/FetchXmlBuilder/ControlsClasses/OperatorItem.cs#L433-L446
[fxb-condition-validation]: https://github.com/rappen/FetchXMLBuilder/blob/53a522d3d3020ec0a6befa3f075771e678e1028d/FetchXmlBuilder/Controls/conditionControl.cs#L133-L142
[sdk-operators]: https://learn.microsoft.com/en-us/dotnet/api/microsoft.xrm.sdk.query.conditionoperator?view=dataverse-sdk-latest
[report-prefiltering]: https://learn.microsoft.com/en-us/dynamics365/customerengagement/on-premises/analytics/improve-report-performance-by-using-filters?view=op-9-1
