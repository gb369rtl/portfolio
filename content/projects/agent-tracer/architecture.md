## What each part does

- **Tracing wrapper.** The two decorators and the run block. It opens and closes spans, prices each model call and keeps the totals.
- **Budget guard.** Holds the limits and the action. It is asked before every model and tool call.
- **Shared budgets.** A SQLite file of dollar limits per customer, user and day, shared by the processes on one machine.
- **Run files and disk spool.** Each span is appended to a local run file as it ends. With a backend set, it also goes to the spool and is sent from disk in the background.
- **Trace backend.** Anything that accepts OpenTelemetry. Not yet checked with Langfuse itself.
- **Viewer and CLI.** They read the run files, not the backend.

## What crosses each arrow

- **Wrapper to guard.** The cost so far and the worst case of the next call.
- **Guard to run.** Carry on, stop, or switch model.
- **Guard to shared budgets.** A hold for the worst case, settled to the real cost.
