## What it is

A check for pull requests that change an agent. It replays recorded runs against the new build and fails when the tool calls drift from the approved ones by more than the agent's normal variation.

## The problem

Someone rewords a prompt to make the agent more polite. The answers still look fine, so the tests pass. But on some runs the agent now skips the step where it looks the record up, and answers from what it assumes. Nothing catches that until a customer does.

## How it works, in short

A run is recorded as tool calls, and a person approves the file. A calibration step measures how often the approved build itself strays from each recording. On a pull request the new build gets the same inputs. Its model runs for real, but each tool call is answered from the recording. The new calls are compared with the approved ones under a rules file. Each case passes, fails or is inconclusive, and the report shows the step where a run left the approved route.

## What it covers

- Recordings and rules kept in the repository and reviewed like code
- Five ways to compare a sequence, and a rule for each argument
- A baseline for each case, tested over repeated runs
- Conversations of several user turns, and injected tool faults
- A GitHub Action, a comment for the pull request and a browser viewer

## At a glance

|           |                                                 |
| --------- | ----------------------------------------------- |
| Input     | A pull request that changes the agent           |
| Output    | A verdict per case, and the step that changed   |
| Stack     | Python, FastAPI, pytest, GitHub Actions, Docker |
| Judged by | Seeded changes caught, and false alarms raised  |

## Measured

One study, on 2026-11-27. Claude Haiku 5.5 drove the sample agent through 10 harmful changes, 10 harmless changes and 5 runs of the unchanged agent (A/A). That is smaller than designed, so the intervals are wide. "Harmful" and "harmless" are by the change's intent, because the unchanged agent already left some cases wrong.

- The gate failed 7 of 10 harmful changes (95% interval 40-89%), but only 1 of the 7 on a case the change broke. The other 6 were failed on cases whose outcome was still right, because the cases these changes break already deviated on 26 to 30 of 30 runs of the approved build. 3 were missed.
- False alarms on harmless changes: 3 of 10 (11-60%)
- False alarms in A/A runs: 0 of 5 (0-43%)

Not measured yet: the study again with argument rules that ignore free text, the full 40 changes and 20 A/A runs, a second model, and a live check on a real pull request.

## Where it stands

Built and measured. The suite has 202 tests. The code is public on GitHub, the GitHub Action is released as `v1`, and a replay of recorded runs is online. It grows out of the replay tests I built for the approvals system at work.
