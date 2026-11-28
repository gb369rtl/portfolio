## A task, step by step

1. **Submit.** A task arrives: a goal, the page to start on, what will count as done, and an envelope. The envelope names the sites the browser may load, the only values the agent may type and the buttons it may press. Evidence is, for example, a downloaded file named `INV-2291*.pdf` whose bytes are a PDF.
2. **Route.** If the task has an API adapter, the router calls it. A request that never arrived is retried. A refusal falls back to the browser at once.
3. **Probe.** After a 5xx or a timeout the change may have happened, so the router reads the state first. If the change is there, the task is done and the browser is never opened. If the state cannot be read, the run stops for a person.
4. **Open.** A headless browser starts with a fresh profile. If the task names a session, a saved one is loaded. The agent never sees a password.
5. **Read.** A script in the page walks what is rendered and lists roles, names, values and states, each with a fresh reference. Text a person cannot see is left out.
6. **Decide.** The agent sees the goal, the list and its earlier steps. It chooses one action.
7. **Gate.** Plain code checks the action against the envelope. A refused action is reported to the agent, so it can choose another.
8. **Act, then read again.** Playwright performs the action on the element behind the reference. Old references may now point at something else, so the page is read afresh.
9. **Finish.** The agent says it is done and points at its evidence, or it gives up and says why.
10. **Check.** A separate checker tests the evidence by its kind: a file's bytes, a confirmation tied to a request that succeeded, the backend's state, an exact answer, or giving up on a task that cannot be done. A "done" that fails is a wrong completion, never a success.

## What the agent is shown

The page's title and address, then the list:

```
[e6] combobox "Month" value "November 2026"
[e8] table "Invoices"
[e14]   row "INV-2302 14 Nov 2026 780.00 Download PDF"
[e18]     cell "Download PDF"
[e19]       link "Download PDF"
```

Long tables are cut to 25 rows, and `find` searches the rest.

## The actions it has

| Action   | What it does                                             |
| -------- | -------------------------------------------------------- |
| click    | Clicks the element with a reference                      |
| type     | Types text into a field, only values the task gave       |
| select   | Chooses an option                                        |
| press    | Presses a key                                            |
| scroll   | Scrolls the page                                         |
| goto     | Opens an address on the allowed sites                    |
| wait_for | Waits for some text to appear                            |
| look     | Returns the page's rendered text, and saves a screenshot |
| back     | Goes back to the previous page                           |
| find     | Searches the current list for some text                  |
| done     | Claims the goal is met and names the evidence            |
| give_up  | Stops and gives a reason                                 |

## What it keeps

| Table    | Fields                                                                          |
| -------- | ------------------------------------------------------------------------------- |
| runs     | goal, start page, evidence, envelope, route taken, status, steps used, cost     |
| steps    | run, order, action, reference, page text shown, screenshot, gate's word, result |
| evidence | run, whether the check passed, what was found                                   |

A console starts tasks, streams each step as it happens, and shows the page the model saw beside the screenshot after the step.

## Decisions, and what I turned down

- **The API first, and no blind retry.** A change applied twice is worse than a failed task.
- **Text, not pixels.** The model is given a short text list and never an image. Screenshots are kept for the person reviewing the run.
- **My own page reader.** It is a small script in the page, not Playwright's snapshot. It drops text placed off-screen, under 4 px or too faint to read.
- **A gate in code, not a line in the prompt.** A model can still be talked into acting on page text, so the checks that matter do not rely on it.
- **One way out.** Every request is checked against the task's sites, and the browser reaches the network only through an egress proxy that allows those sites. WebSockets off the list are refused, service workers are blocked and WebRTC cannot use UDP.
- **Done is a claim, not a fact.** The checker decides. A confirmation counts only when it is tied to a request that succeeded, because a preview page can say "updated".
- **Limits.** A run ends at 30 actions, at three failures of the same action, or at a token budget when one is set.
- **A fresh profile for each task.** Saved sessions are encrypted at rest with AES-256-GCM.
- **It runs with no model.** A rule-based stand-in reads the same list and picks one action per turn. A model can come from Anthropic, OpenAI, Gemini or OpenRouter. Only Claude Opus 5.5 and Claude Haiku 5.5 have been run.
- **I turned down recorded click scripts.** They break when the page changes.

## Where it stops and asks a person

- A login page it has no session for
- A bot check. It does not try to get past these.
- A payment form, a card or password field, or a button that cannot be undone
- A change sent some other way than a press of one of the task's buttons
- An API failure whose state cannot be read

At a login or a bot check the run waits for up to 30 minutes. A person takes over in a browser window, or loads a saved session, and the same run goes on. Every other stop ends the run.

## When things go wrong

| What happens                              | What the agent does                                     |
| ----------------------------------------- | ------------------------------------------------------- |
| The same action fails three times         | Gives up and names the action                           |
| The agent asks for a site off the list    | The gate refuses it and tells the agent                 |
| A page asks for a site off the list       | The request is refused at network level and logged      |
| Text on the page gives the agent orders   | Hidden text is never read. The envelope bounds the rest |
| The check fails after the agent said done | The run is marked a wrong completion                    |
