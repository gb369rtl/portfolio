## Build order

1. The two decorators and the run block
2. The span fields and the price table
3. Export over OpenTelemetry
4. The budget guard
5. Masking and the disk spool
6. The command-line view and the timeline page
7. The measurements

Added after that: the viewer for a folder of runs, cost by customer, user and day, shared budgets, and prices for three more providers.

## How it is tested

The suite has 155 tests, all offline. They include usage read from the four providers' real response objects, the guard's limits and loops, two processes against one shared limit, and the spool through an outage and a killed process. A CI workflow is set up to run them and to build the viewer's image.

## Measured

| Test                            | Result                                                                        | How it was run                                                                              |
| ------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Overhead per model call         | 81 µs median, 104 µs p99                                                      | 50,000 calls, stub model, Linux server with nothing else running, 2026-11-27                |
| The same on a laptop            | 96 µs median, 257 µs p99                                                      | 50,000 calls, stub model, other programs open, 2026-11-20                                   |
| Runaway runs                    | 10 of 10 stopped within their limit, none past its dollar limit               | Scripted model, no real model, 2026-11-20 and 2026-11-27                                    |
| Healthy runs                    | 9 of 11 left alone                                                            | The same                                                                                    |
| Spans lost, disk spool          | 0 of 1,001, 5,001 and 599                                                     | Two outages and a killed process, stand-in backend, laptop 2026-11-20 and server 2026-11-27 |
| Spans lost, SDK batch processor | 243, 2,441 and 87 on the laptop, 248, 2,441 and 87 on the server              | The same runs                                                                               |
| Cost of real calls              | $0.009602 for 2 calls to Claude Opus 5.5, $0.000311 for 3 to Claude Haiku 5.5 | 2026-11-27. Equal to an independent calculation from list prices, not the invoice           |
| One $0.30 limit, two processes  | $0.219496 spent over 117 calls                                                | Scripted model, once by hand, 2026-11-27                                                    |

Overhead is spans, the guard and the disk spool, with fsync off as it is by default and no shared budget. Delivery from the spool is at least once.

## Not measured yet

- Cost against a provider's invoice
- The guard against a real model
- The overhead of shared budgets
- Export to Langfuse itself. A local Jaeger read back 4 of 4 spans on 2026-11-20

## Not built

- Resuming a paused run later. Asking a person is a function the run waits on
- Limits across machines. A shared budget covers one machine
- OpenTelemetry metrics beside the spans
- Automatic capture of the agent's state. The agent reports it
