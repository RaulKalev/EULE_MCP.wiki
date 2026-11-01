# Safety and Approvals

Safety is part of the execution architecture, not a convention left to individual tools.

## Revit API lane

- All Autodesk API tools enter through `ExternalEventHandler`.
- The waiting queue holds at most 64 requests.
- One external-event callback processes at most eight items before yielding to Revit.
- Revit API tools must complete synchronously on the API thread.
- Timed-out or client-cancelled queued items are marked cancelled and skipped.
- Long batch tools must check cancellation before starting a transaction and between items.

## Write operations

Every model mutation must run inside a Revit `Transaction`. `TransactionCommitGuard` converts any non-committed result into a structured `transaction_failed` error so a failed commit cannot be reported as success.

The WPF UI never writes directly to `Document`.

## Approval modes

With **Approval Required** enabled, write requests appear in the connector's **Pending** tab. The Revit user can approve, reject, reject all, or undo a completed approved operation when supported.

Direct Edit can reduce approval friction for eligible operations, but:

- destructive view and sheet deletion always requires manual approval;
- approval state and context are checked at execution time;
- Direct Edit is intentionally not a blanket bypass of tool-specific policy.

## Context binding

A model-related approval captures:

- the exact in-process Revit `Document` instance;
- a document change stamp maintained from `DocumentChanged` events;
- selected element IDs when the request uses `useSelection=true`.

Execution is rejected if the document, change stamp, or captured selection no longer matches. Pending approvals are capped at 64 and expire after ten minutes. A read-only tool's temporary setup, always rolled back, does not count as a change.

Deletes (`revit_delete` of elements, views and sheets, and `revit_delete_view_filters`) are meant to wait for the user. They read their targets by id again when they run and skip what is gone, so:

- other changes to the model do not invalidate them, and the result warns that the model changed in between;
- they stay valid for 24 hours;
- without a `document` argument they stay on the document active at the request, also if the user has since switched projects; a closed document still rejects them.

Direct Edit does not bypass them.

## Background lane

Filesystem, standalone Excel, configuration, standards, and report operations may run without a Revit document when implemented as audited background tools. The lane is serialized so file and configuration mutations cannot race.

Never add `IBackgroundMcpTool` to a class that reads, writes, retains, or indirectly accesses `UIApplication`, `Document`, elements, or another Autodesk API object.

## Tool-author checklist

- Use an `ExternalEvent` handler for Revit work.
- Open the smallest practical transaction around each model mutation.
- Check cancellation before the transaction and during batches.
- Treat commit status as data that must be validated.
- Keep all plugin windows modeless; never use `ShowDialog()`.
- Make destructive behavior explicit and approval-gated.
- Return structured errors; do not hide partial failure.

The detailed source of truth is [docs/execution-safety.md](https://github.com/RaulKalev/EULE_MCP/blob/main/docs/execution-safety.md).

