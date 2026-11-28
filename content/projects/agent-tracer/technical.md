## A traced run, step by step

1. **Start.** The code enters a run block with a budget, and can name the customer and user. A root span opens.
2. **Guard.** Before the model function runs, the guard reserves the most the call could cost: its input at the dearest price class, plus every output token it allows. If the cost so far plus that reservation would cross the dollar limit, the guard acts before the call is sent. It checks tokens, steps and time too.
3. **Model call.** A span opens, the call is made, and on return the span records the model, tokens in and out, cache reads and writes, and the cost. Async functions and streams are traced the same way.
4. **Tool call.** The tool runs inside its own span, with the tool name and call id, and no tokens or cost. Arguments, results, prompts and replies are recorded only with capture on, and the default setup masks them first.
5. **State.** When the agent reports its state with `run.state(...)`, what changed goes on the next model span.
6. **Loops.** Before each tool call the guard checks whether the same tool, with the same arguments, has returned the same result several times in a row. It first refuses that call with an error the model can read. A repeat after that counts as a limit.
7. **At a limit.** The guard does what the budget says: raise a stop that the agent loop turns into a final answer, move the rest of the run to a cheaper model once, or call a function that asks a person. Only a dollar limit can be answered with a cheaper model.
8. **Export.** Under `at.run`, each span is appended to a local run file as it ends. With a backend set, it is also written to a disk spool on the calling thread, and a background thread sends from disk in batches.
9. **End.** The root span closes with the totals and the reason the run ended.

## How it looks in code

```python
import agent_tracer as at

@at.traced_model(provider="anthropic")
def ask(messages, model="claude-opus-5-5", max_tokens=1024):
    return client.messages.create(model=model, messages=messages, max_tokens=max_tokens)

@at.traced_tool
def lookup_order(order_id: int): ...

budget = at.Budget(usd=2.00, steps=30, seconds=300,
                   on_limit="downgrade", downgrade_to="anthropic:claude-haiku-5-5")
with at.run("support-agent", budget=budget, customer="acme", user="u-1042"):
    answer = agent.handle(question)
```

## What a span carries

| Span           | Fields                                                                                          |
| -------------- | ----------------------------------------------------------------------------------------------- |
| The run        | agent name, run id, total tokens, total cost, steps, how it ended                               |
| A model call   | operation `chat` (`generate_content` for Gemini), model, tokens by class, cost, the reservation |
| A tool call    | operation `execute_tool`, tool name, call id                                                    |
| A guard action | which limit, the value that triggered it, the action taken                                      |

Every span also carries the run's customer, user and tags. The names follow [OpenTelemetry's conventions for generative AI](https://github.com/open-telemetry/semantic-conventions-genai), such as `gen_ai.usage.input_tokens`. Those are still marked as in development, so every name lives in one module. Cost and budget have no name there, so they sit under `agent_tracer.*`.

## Where cost comes from

A price table in the repository holds dated rows per model and token class, for Anthropic, OpenAI, Gemini and OpenRouter models, each with its source and the day it was read. A model or class with no price makes the cost unknown, never a guess. When a provider's total is larger than the parts it itemises, the cost is shown as a lower bound.

## Decisions, and what I turned down

- **OpenTelemetry, not a private format.** The same spans can go to more than one backend.
- **The guard sits in the loop, not in a dashboard.** A dashboard finds a runaway run tomorrow.
- **Reserve the worst case.** The output size is not known before a call. The price is that a run about to finish just under its limit can be refused its last call.
- **Every span goes to disk first.** A queue in memory is lost when the process dies. Delivery is at least once.
- **Shared limits live in SQLite.** Every process on the machine opens the same file. Each call's worst case is held under the write lock and settled on return, so two processes cannot both pass a check only one fits.
- **I turned down patching model libraries automatically.** It breaks whenever a library changes. Two explicit decorators are easier to trust.

## When things go wrong

| What happens                                    | What the library does                                                              |
| ----------------------------------------------- | ---------------------------------------------------------------------------------- |
| The backend is unreachable, or the process dies | Finished spans are on disk, and are sent when the backend or a new process is back |
| A model is missing from the price table         | Records tokens and marks the cost unknown. Under a dollar limit, the run stops     |
| A field holds private data                      | Content is off by default. When on, the default setup masks it                     |
| The guard stops a run                           | The stop is itself a span, so the trace shows why the run ended                    |

## Overhead

Opening and closing a span is in-memory work, and the spool then writes the span to disk on the calling thread. On 2026-11-27, on a Linux server with nothing else running, spans, the guard and the disk spool added 81 µs to a model call at the median and 104 µs at p99, over 50,000 calls to a stub model. With fsync on every span it was 1,257 µs at the median there, over 5,000 calls, so fsync is off by default. Shared budgets are not in these figures.
