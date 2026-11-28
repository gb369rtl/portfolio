## The problem

Agent changes are reviewed by reading a prompt diff and trying two or three examples by hand. That shows whether the answer reads well. It does not show whether the agent still does the steps it is supposed to do.

## Who it is for

Teams that ship agents and review changes through pull requests.

## How someone uses it

They run `tg init`, record their cases and commit them. Later a pull request changes a prompt. The check comes back passed, failed or inconclusive. A failed case opens at the step, with a sentence such as "left the approved route at step 2: check_policy was skipped". They fix the prompt, or record the new behavior and ask a reviewer to approve the file.

The Action's check step has been run locally. A live check on a real pull request has not been done.

## In scope

- Recording, calibration, replay and comparison
- Rules per case and per argument
- Conversations and injected tool faults
- A flaky-case report and quarantine

## Left out on purpose

- Judging whether an answer is good. Other tools do that kind of eval.
- Load and latency testing

## How success is judged

By regressions caught, false alarms, and minutes added to CI.

One study ran, on 2026-11-27, with Claude Haiku 5.5 on the sample agent. The gate failed 7 of 10 harmful changes, but only 1 of the 7 on a case the change broke, and raised false alarms on 3 of 10 harmless changes and on 0 of 5 runs of the unchanged agent (A/A). It is smaller than designed, so the intervals are wide. "Harmful" and "harmless" are by the change's intent, because the unchanged agent already left some cases wrong. Minutes added to CI are not measured yet.

## Risks

| Risk                                    | Where it stands                                |
| --------------------------------------- | ---------------------------------------------- |
| A gate so strict that people disable it | Baselines, an inconclusive verdict. Still open |
| Recordings that go stale                | Not solved. Re-recording is one command        |
| Cases that only cover the easy paths    | Imports one trace. Nothing samples production  |

## What already exists

Eval libraries can compare trajectories inside a test. What this adds is the loop around that comparison: recording, calibration, replay, reviewed files, and a check for the pull request.
