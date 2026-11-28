## What each part does

- **Router.** Calls the API adapter when the task has one. After a 5xx or a timeout it reads the state before it falls back.
- **Agent loop.** A model, or a rule-based stand-in, picks one action per turn.
- **Action gate.** Plain code that checks each action against the task's envelope.
- **Browser.** Playwright with a fresh profile for each task.
- **Network guard.** Checks every request against the task's sites. The browser's only way out is a proxy that reaches those sites.
- **Page reader.** A script in the page that lists what can be acted on, each item with a reference.
- **Completion check.** Plain code that tests the evidence the task named.

## What crosses each arrow

- **Router to agent.** The task, when there is no API, or the call failed and the change is not there.
- **Gate to person.** A login, a bot check, a payment or a step that cannot be undone.
- **Agent to check.** A claim that the task is done, and where the evidence is.
