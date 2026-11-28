## What it is

A browser agent that works inside limits set for each task. It finishes the task in a real browser when there is no API, or when the API fails. It does not report success until a separate check has seen evidence.

## The problem

A lot of everyday work sits behind a web page with no API: an invoice in a supplier's portal, a delivery address, a report. An agent can do the work, but it can report success after failing, and text on a page can steer it.

## How it works, in short

A task names its goal, its evidence and its envelope: the sites it may load, the values it may type, the buttons it may press. A router tries the API first. In the browser the agent sees the page as a short list, picks one action, and a gate checks it before the browser performs it. At the end a checker tests the evidence.

## What it covers

- An API-first router that reads the state before it falls back
- Pages read from their structure, as text
- Twelve fixed actions, each checked against the envelope
- A network guard that refuses sites off the task's list
- A stop, and a hand-off, at logins, bot checks and payments
- A completion check that is separate from the agent

## At a glance

|           |                                                           |
| --------- | --------------------------------------------------------- |
| Input     | A task, with its goal, its evidence and its envelope      |
| Output    | The result, the checker's verdict and a log of every step |
| Stack     | Python, Playwright, FastAPI, SQLite                       |
| Judged by | Runs that ended correctly, and wrong completions          |

## Measured

On 2026-11-27, on the project's own three demo sites and 18 tasks. Live sites have not been run.

- Claude Opus 5.5 and Claude Haiku 5.5 each ran the 18 tasks three times: 54 of 54 runs ended correctly for each, with 0 wrong completions (95% Wilson interval 93.4-100%). Opus was 51 of 54 as first scored, before a checker fix.
- A careless script, not a model, made 1 wrong claim on the three trap tasks. The checker caught it.
- A gullible script, not a model, on one injected page: 0 requests reached the outside site with the gate on, 1 with it off. Both models ignored that page with the gate off, so what the gate adds against a model is not shown.
- The address change through the API under four injected faults: applied twice 0 of 4.

Not measured yet: live sites, other providers' models, an injected page that fools a model, time per task with a model.

## Where it stands

Built and measured. The suite has 92 tests. The code is public on GitHub, and a replay of recorded runs is online.
