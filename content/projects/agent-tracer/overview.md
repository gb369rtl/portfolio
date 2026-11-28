## What it is

A Python library that traces an agent and keeps it inside a budget. Every model call and tool call becomes a span, and each model call carries its tokens and cost. A guard inside the run checks the budget before each call, and stops the run or moves it to a cheaper model when the next call's worst case would cross the limit.

## The problem

When an agent gives a bad answer, the question is which of its steps went wrong, and logs do not say. When an agent gets stuck in a loop, the first sign is usually the bill the next morning.

## How it works, in short

Two decorators, one for model calls and one for tools, and a block that marks where a run starts and ends. Inside it every call opens a span, named by OpenTelemetry's conventions for generative AI.

## What it covers

- Limits on cost, tokens, steps and time, and detection of repeated calls
- Three actions at a limit: stop, switch to a cheaper model, or ask a person
- Cost and dollar limits per customer, user and day
- Export to any OpenTelemetry backend through a disk spool
- Content capture off by default, with masking for when it is on
- A live viewer for a folder of runs, with a timeline for each run

## At a glance

|           |                                                                       |
| --------- | --------------------------------------------------------------------- |
| Input     | A Python agent that calls Anthropic, OpenAI, Gemini or OpenRouter     |
| Output    | A trace per run, and a guard that checks the budget before every call |
| Stack     | Python, OpenTelemetry, SQLite, FastAPI                                |
| Judged by | Overhead per call, runaway runs stopped, spans lost                   |

## Measured

- **Overhead.** Spans, the guard and the disk spool added 81 µs to a model call at the median and 104 µs at p99 on a Linux server with nothing else running (2026-11-27), and 96 µs and 257 µs on a laptop with other programs open (2026-11-20). Each was 50,000 calls to a stub model, with fsync off, its default, and no shared budget.
- **Runaway runs.** 10 of 10 scripted runaway runs were stopped within their limit, none past its dollar limit (2026-11-20 and 2026-11-27). The model was scripted, not real. Of 11 healthy scripted runs, 2 were also stopped.
- **Lost spans.** Through two outages and a killed process the disk spool lost 0 of 1,001, 5,001 and 599 spans, where the SDK's batch processor lost 243, 2,441 and 87 (laptop, 2026-11-20). The backend was a stand-in, and delivery is at least once.

Not measured yet: cost against a provider's invoice, the guard against a real model, the overhead of shared budgets, and export to Langfuse itself.

## Where it stands

Built and measured. The suite has 155 tests. The code is public on GitHub, and a replay of recorded runs is online. It generalizes the tracing and the cost ledger I run for the approvals system at work.
