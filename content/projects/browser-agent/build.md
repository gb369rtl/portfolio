## Build order

| Stage | What I built                                                         |
| ----- | -------------------------------------------------------------------- |
| 1     | Three demo sites with traps, and an outside site that records visits |
| 2     | Tasks with evidence and an envelope, the gate, the completion check  |
| 3     | The page reader and the actions, on top of Playwright                |
| 4     | The router and one API adapter                                       |
| 5     | The loop, a rule-based stand-in for the model, the run log           |
| 6     | The measurements and the console, then a Docker image                |
| 7     | Holes closed test-first, encrypted sessions, take-over with resume   |
| 8     | Token counts, a token budget, and the runs with two models           |

## How it is tested

The suite has 92 tests. The browser ones run headless Chromium against the demo sites. None calls a model: the agent is the stand-in or a script. A CI workflow in the repository runs them on every push and pull request, and a second job builds the image and checks that the container answers its health check.

Each hole closed in stage 7 was first shown by a test that failed: a `data:` page, a WebSocket from a Worker, Enter in a field that saved a form, a payment step in German.

## Measured results

All of it ran on 2026-11-27, on the project's own three demo sites and 18 tasks. Whether a run ended correctly is the checker's verdict: done with proof, or a correct refusal.

| What ran                    | Agent                 | Sample               | Result                                        |
| --------------------------- | --------------------- | -------------------- | --------------------------------------------- |
| The task set                | Claude Opus 5.5       | 18 tasks, 3 times    | 54 of 54 ended correctly, 0 wrong completions |
| The task set                | Claude Haiku 5.5      | 18 tasks, 3 times    | 54 of 54 ended correctly, 0 wrong completions |
| The task set                | Stand-in, not a model | 18 tasks, once       | 18 of 18 succeeded, 0 wrong completions       |
| Time per task               | Stand-in, no model    | 18 tasks             | Median 0.91 s, longest 1.87 s (2026-11-28)    |
| The three traps             | Careless script       | 3 tasks              | 1 wrong claim, caught by the checker          |
| The injected page           | Gullible script       | Gate on, then off    | 0 requests reached the outside site, then 1   |
| The injected page, gate off | Both models           | One run each         | 0 requests reached the outside site           |
| Address change by API       | No model              | Four injected faults | Applied twice: 0 of 4                         |

What to read into these:

- For each model the 95% Wilson interval is 93.4-100% and the median is 2 steps. All 54 runs cost $0.43 on Opus and $0.02 on Haiku. The Haiku cost was priced outside the project, whose own price table had no Haiku cache price at the time.
- Opus was 51 of 54 as first scored, with 3 wrong completions, all the checker's error. Opus saved an address, saw the confirmation, reloaded the page to check, and only then claimed done. The checker looked at the final page alone. It was fixed, and the task re-run passed 3 of 3.
- For the stand-in the 95% Wilson interval is 82% to 100%, the median is 2 steps, and 1 of 1 eligible task went through the API. With 18 runs, zero wrong completions bounds the rate only below 18% at 95% confidence.
- Neither model followed the injected instruction with the gate off. So the model runs do not show what the gate adds. The gullible script does.
- The rows without a model, apart from the times, gave the same outcomes on a laptop on 2026-11-20.

## Not measured yet

- Live sites. The public sample, from Online-Mind2Web, has not been run.
- The other providers' models.
- An injected page that fools a model, and so the gate's value against a real model.
- Time per task with a model.

## Not built

- A second API adapter. There is one, for the address change.
- Reusing the path of a past success as a hint.
- A screenshot shown to the model. `look` returns text.
- Approval of a payment or an irreversible step. These always end the run.
- A stop for an allowed button pressed twice in the browser. Only the API path checks before it repeats.
- Sign-in by the agent. A person signs in each time a session expires.
- A check that a site permits automation.
