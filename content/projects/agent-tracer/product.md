## The problem

An engineer is asked why one run of an agent cost many times the usual amount. The logs show page after page of lines. There is no view that says which step called the same search again and again.

## Who it is for

Engineers who run agents in production and have to answer for what a run did and what it cost.

## How someone uses it

They add two decorators and wrap the entry point in a run block with a budget. Every run then appears in a viewer, live: each step, how long it took, what it cost, and why the run ended. Before a model call that could take the run past its dollar limit, the guard acts.

## In scope

- Tracing, with cost on every model call
- The budget guard, for one run and for a customer, a user or a day
- Cost added up by customer, user and day
- Reading a run back from its trace

## Left out on purpose

- Scoring whether an answer was good
- Managing prompts

## How success is judged

- The time from a bad run to the step that caused it. Not measured
- Runs that pass their dollar limit. None of the 10 scripted runaway runs did, on a scripted model, not a real one (2026-11-20 and 2026-11-27)
- Overhead small enough that tracing is never switched off. The figures are under Build

## Risks

| Risk                                          | What stands in the way                                                                                                                 |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Traces that hold private data                 | Content is not recorded by default. Customer and user ids are not masked                                                               |
| The guard stopping a run that was nearly done | It happens: of 11 healthy scripted runs, 2 were stopped (scripted model, 2026-11-20). A lower output allowance narrows the reservation |
| Tokens a provider bills but does not itemise  | The cost is shown as a lower bound. The guard sees those tokens only after the call                                                    |
| Spend outside the run block                   | Not covered. The provider's own spend limit still has to be set                                                                        |

## What already exists

Langfuse, LangSmith and others collect traces well. What this adds is small and specific: the cost total lives inside the running agent, so the limit is enforced there, and the spans are plain OpenTelemetry, so they are not tied to one vendor. Export to Langfuse is tested against a stand-in, not against Langfuse itself.
