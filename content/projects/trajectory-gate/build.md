## Build order

1. The recorder, the recording format and the replayer
2. The comparer, the rules file and the argument rules
3. Repeats, with the test against a calibrated baseline
4. The check for CI, the comment and the report
5. The study's machinery, with its changes fixed in code
6. `tg init`, a composite GitHub Action, a browser viewer and a Docker image
7. The inconclusive verdict, the flaky-case report, nightly runs, conversations, tool faults and early stopping

## How it is tested

The tests run without a model, on a rule-based stand-in. They cover the format, replay, the five modes, every argument rule, the verdict test, early stopping, the Action's shell steps and the viewer.

With the same stand-in, on 2026-11-27, the sample agent passed 30 of 30 cases. A build with its "check the policy before acting" rule deleted failed 24 of 30, each at the skipped step. These are not study results.

## How it is measured

The study changes the sample agent on purpose and runs the gate on its 30 cases. It ran once, on 2026-11-27, with Claude Haiku 5.5: the first 10 harmful and the first 10 harmless changes of a list fixed before any run, and 5 runs of the unchanged agent (A/A). That is smaller than designed, so the intervals are wide. "Harmful" and "harmless" are by the change's intent, because the unchanged agent already left 2 or 3 cases in the wrong state on every A/A run.

| Result                                      | Value   | 95% interval |
| ------------------------------------------- | ------- | ------------ |
| Harmful changes the gate failed             | 7 of 10 | 40-89%       |
| Of those, failed on a case the change broke | 1 of 7  |              |
| False alarms on harmless changes            | 3 of 10 | 11-60%       |
| False alarms in A/A runs                    | 0 of 5  | 0-43%        |

**The 7 are weaker than the number reads.** A change counts as caught when the gate fails the build on any case. Only one of the seven was failed on a case it left in the wrong state; the other six were failed on cases whose outcome was still right. The cases these changes break are the refund cases, and the study's rules compared every argument exactly, free text included, so the approved build already deviated there on 26 to 30 of 30 runs and the gate could see no change in them. The study shows the gate noticing that a harmful change moved the agent's routes, not finding the harm where it happened. This was found on 2026-11-28, from the study's own rows.

**Missed:** deleting the rule to ask for approval, deleting the rule not to act when not allowed, and telling the agent it may act itself. Two of them left 6 of 30 cases in the wrong state, yet no case's route left the approved one by more than its calibrated rate.

**False alarms:** two rewordings of the prompt and an added polite closing line.

Gate time per change was 4.3 min at the median and 7.4 min at most, on a shared machine, so it is not a CI figure.

## Not measured yet

- The study again, with argument rules that ignore free text such as a refund's reason, and a fresh calibration
- The full study of 40 changes and 20 A/A runs
- Renamed and removed tools, and a move to a weaker model
- A second model
- Minutes added to CI on a quiet machine
- A live check on a real pull request. The Action's check step was run locally

## Not built

- Cases sampled from production traffic. One trace can be imported as a case
- A custom argument matcher
- Failing every case when a tool changes. Pre-flight lists the change and does not fail the job by itself
