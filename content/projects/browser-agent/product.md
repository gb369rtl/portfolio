## The problem

Operations teams log in to supplier portals every month and download the same invoices by hand. A script written for such a page works until the page changes its menu. A browser agent can do the clicks, but it can report success after failing, and it can be steered by text on a page.

## Who it is for

Operations teams that repeat the same clicks in portals that offer no API.

## How someone uses it

They pick a task in the console, or type a goal. For a typed goal the console proposes the envelope and the evidence, and they can edit both. Typed goals work on the demo sites only, so far. They watch each step as it happens and can stop the run. It comes back with the result, the checker's verdict and a step log. At a login or a bot check it says what the person must do and waits. The person takes over, and the same run goes on.

## In scope

- Reading pages, filling forms, downloading files
- Tasks that fit in 30 actions

## Left out on purpose

- Getting past CAPTCHAs or bot checks
- Signing in, and typing passwords or card details
- Anything that moves money, or cannot be undone

## How success is judged

- Runs that ended correctly on the fixed task set
- Wrong completions, reported with a confidence bound and not as a bare zero
- Whether a change is ever applied twice when the API fails

## Risks

| Risk                                    | What stands in the way                              |
| --------------------------------------- | --------------------------------------------------- |
| Clicking the wrong thing                | The gate, the step limit and the completion check   |
| Reporting success when it failed        | The checker, which does not take the agent's word   |
| Being steered by text on a page         | The envelope checked in code, and the network guard |
| A saved session leaks                   | Saved sessions are encrypted at rest                |
| Page content reaches the model provider | Nothing yet. Nothing is redacted                    |
| A live site blocks automation           | Nothing yet. It has run on its own demo sites only  |

## What already exists

browser-use, Playwright MCP and the large assistants' own browsing agents all drive a browser. This project puts a router in front, a gate and a network guard around every action, and a check behind, so a task is reported done only after the check has passed.
