## What it is

A coding agent that takes a GitHub issue and returns a draft pull request with its evidence, or a comment saying why it could not. It reproduces the problem with a failing test and fixes the code in a locked-down container. The fix counts only once the runner has checked it in a fresh container. A person reviews and merges.

## The problem

Small, well-described bugs sit in a backlog, each waiting for someone to find the code, reproduce it, fix it and write it up. An agent can do that work, but a patch can pass its own tests and still be wrong. So the output has to be a pull request a person can check, backed by a check the agent cannot edit.

## How it works, in short

A run starts from a label or a `/agent fix` comment on the issue, from the web app, or from the command line. It gets a Docker container with the repository inside and no network, and three MCP servers as tools: repository, shell and tests. The agent must first write a test that fails for the reason the issue describes, then make it pass without breaking the others. The runner then takes the patch out and replays it in a fresh container. A failed check goes back to the agent, which gets three attempts. A verified patch becomes a draft pull request. Otherwise the issue gets a comment that says what was tried. The GitHub side has run against a fake GitHub only.

## What it covers

- A Docker sandbox with no network and no credentials
- A verdict from the runner, not the agent
- Diff rules, and edits to existing tests held for review
- Hard limits on attempts, tool calls, time and cost

## At a glance

|           |                                                            |
| --------- | ---------------------------------------------------------- |
| Input     | One issue, from GitHub or typed into the web app           |
| Output    | A draft pull request, or a comment explaining why not      |
| Stack     | Python, MCP, Docker, FastAPI, SQLite, a GitHub App, pytest |
| Judged by | Hidden tests on SWE-rebench issues                         |

## Measured

One run on 2026-11-27: five SWE-rebench tasks, Claude Opus 5.5 at low effort, graded by hidden tests the agent never saw.

- The runner's own verdict passed 5 of 5 patches. The hidden tests resolved 2 of 5 (40%; 95% interval 12-77%). So the runner's verdict is a floor, not a guarantee.
- Cost was $1.38 in all: $0.28 per attempted issue, $0.69 per resolved one.
- Median time per run was 8.3 minutes of the agent's own time, from its first step to the runner's verdict, and 13.6 minutes from start to finish.

This is a first measurement, not a resolve rate to quote. The tasks are from before the model's training cut-off, so contamination is not ruled out.

Not measured yet: a sample of 50, a control agent, whether people would merge the patches, and the GitHub path on a real repository.

## Where it stands

Built and measured. The suite has 167 tests. The code is public on GitHub, and a replay of recorded runs is online.
