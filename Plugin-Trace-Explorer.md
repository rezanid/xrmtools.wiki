# Plugin Trace Explorer

Plugin Trace Explorer is a Visual Studio tool window for inspecting Dataverse plug-in trace logs. It keeps the trace list, exception details, full record, and source navigation in the IDE while you diagnose a plug-in execution.

## Open the explorer

Select **Window > Other Windows > Plugin Trace Explorer**.

The explorer uses the environment selected in the Xrm Tools toolbar. Its **Trace logging** selector refreshes when the window opens and whenever the selected environment changes, so it does not require loading traces first.

<!-- SCREENSHOT PLACEHOLDER: Add an annotated Plugin Trace Explorer screenshot showing the filter bar, results grid, and open detail pane. -->

## Find traces

Choose a time window, such as **Last 30 minutes** or **Last hour**. The primary action reads **Apply** while filter edits are pending, **Refresh** once they are applied, and **Cancel** during a request. Add any of these filters before applying:

- **Type contains** filters by the full or partial plug-in type name. Suggestions are populated from loaded traces.
- **Errors only** limits results to failed executions.
- **Advanced OData filter** adds an OData condition to the quick filters. Select **Edit entire $filter** when the custom expression should control the complete filter.

Results are newest first by default. Select any column header to sort by that column; the selected sort and the visible position stay stable when background refreshes find changes.

## Save a view

Open **Saved views** to select, save, rename, or delete a filter. A selected view is applied immediately.

**Save** updates the selected view when its name is unchanged. Change the name and select **Save** to rename it. Saved views are stored in your Visual Studio user settings; relative durations remain relative when the view is used later.

## Inspect a trace

Select a row to open its details pane. It includes the execution summary, exception, trace message, and a syntax-highlighted JSON **Full record** view. The detail pane can be closed at any time without clearing the result selection.

Use **Find in current tab** to search the current detail content. Right-click a trace row and select **Go To Definition** (or press **F12**) to open the plug-in type when Xrm Tools can find it in the current solution.

## Refresh safely

Enable **Auto-refresh** and choose its interval to check for new traces in the background. Existing results and the current detail view are left in place until you select **Show updates**. Turn auto-refresh off at any time. When no results match, use **Last 24 hours** or **Clear filters** from the empty state; clearing keeps the current time window.

## Change Dataverse trace logging

Use **Trace logging** in the explorer toolbar to change the environment setting:

| Setting | Effect |
| --- | --- |
| **Off** | No plug-in trace log records are created. |
| **Exceptions** | Records traces when custom code returns an exception to Dataverse. |
| **All** | Records traces after successful and failed plug-in executions. |

Use **All** while actively diagnosing an issue, then switch to **Exceptions** or **Off** afterwards. Trace logs consume Dataverse storage and can contain execution data that should not be retained unnecessarily.

The selector is disabled when Xrm Tools cannot read the organization setting or the current identity cannot update it. Loading existing trace records can also require privileges; Dataverse restricts sensitive trace columns, including the trace message and configuration, to System Administrators.

## Next steps

- [Manage environments](Environment-Management)
- [Register and unregister plugins](Registering-Plugins)
- [Dataverse Explorer](Dataverse-Explorer)
- [Troubleshooting](Troubleshooting)
