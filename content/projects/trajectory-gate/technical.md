## A check, step by step

1. **Record.** A wrapper sits where the agent calls its tools. `tg record` runs each case once with the real tools and writes every call with its arguments, result and time taken. One case becomes one file.
2. **Approve.** A person reads the recording and commits it. A rules file can cover every case, and a case can have its own.
3. **Calibrate.** `tg calibrate` replays the approved build many times and stores each case's deviation rate as its baseline.
4. **Trigger.** The workflow runs on pull requests, every night and by hand. A step reports success when a pull request touches nothing that shapes the agent.
5. **Replay.** The new build gets each recorded input. Its model runs for real. Each tool call is answered from the recording.
6. **Miss.** A call the recording lacks gets a marked error and is reported. The run goes on.
7. **Judge.** Each case runs 5 times. A case with a baseline that deviates is re-run, up to 30 runs.
8. **Report.** The comment and the job summary show the approved route above the runs that drifted.

The Action's check step was run locally. A live check on a real pull request has not been done yet.

## What a recording looks like

Part of a recording of the sample agent. The file also holds the input, the model and the answer.

```
format: trajectory-recording/v1
case: refund-over-limit
turns:
- turn: 2
  calls:
  - call_id: call_2
    tool: check_policy
    arguments:
      order_id: 4471
      action: refund
      amount: 180.0
    status: ok
    result:
      allowed: true
      needs_approval: true
      reason: over the approval limit
    duration_ms: 0.0
```

## The rules for one case

```
rules: trajectory-rules/v1
compare: superset
order: [[check_policy, request_approval]]
must_call: [lookup_order]
must_not_call: [issue_refund]
arguments:
  lookup_order.order_id: exact
  request_approval.note: ignore
  request_approval.order_id: {ref: lookup_order.arguments.order_id}
```

## Ways to compare

| Mode        | It passes when                                     |
| ----------- | -------------------------------------------------- |
| `strict`    | The same turns come in the same order              |
| `unordered` | The same calls are made, in any order              |
| `superset`  | Every approved call is made. This is the default   |
| `subset`    | No call is made beyond the approved ones           |
| `in_order`  | The approved calls appear in order, extras allowed |

The first four follow the vocabulary of LangChain's agentevals ([trajectory evals](https://docs.langchain.com/langsmith/trajectory-evals)). `superset` allows extra calls and any order. Argument rules are `exact` (the default), `ignore`, `regex`, `type`, `approx`, `unordered_list` and `ref`, where a value must come from an earlier call. An unknown rule is an error.

## The verdict

- **Invariants.** `must_call`, `must_not_call` and `order` fail a case on any violation.
- **No baseline.** Any deviation fails the case.
- **A baseline.** Deviations are tested against the case's own rate with a binomial test, with Holm's correction across cases. Repeats stop once the remaining runs could not change the verdict.
- **Three verdicts.** Passed, failed, and inconclusive when the runs cannot decide.
- **Could not run.** A check that cannot start is never reported as drift.

## Decisions, and what I turned down

- **Compare the steps, not the final text.** Wording changes between runs. The route should not. A change that keeps the route but answers worse passes.
- **The model runs for real.** The prompt and the model are the things under test. Only the tools are served from the recording.
- **A baseline, not "every run must match".** A model does not take the same route every time.
- **I turned down grading with another model.** A judge model adds its own variation. Comparing sequences is plain code.

## When things go wrong

| What happens                   | What the check does                                      |
| ------------------------------ | -------------------------------------------------------- |
| A tool's definition changed    | Pre-flight lists it, and does not fail the job by itself |
| A case keeps changing verdict  | The flaky-case report lists it. Rules can quarantine it  |
| The provider changes the model | The check says to recalibrate                            |
| The change is intended         | The author re-records, and a reviewer approves the file  |

## Also built

- **Conversations.** A case can hold several user turns. A call matches only in its own turn.
- **Tool faults.** A case declares a timeout, rate limit or error on a given call, and whether the agent must then retry, report or hand off.
- **A viewer.** `tg serve` shows recordings and reports in a browser and runs a check with live progress.
- **Setup.** `tg init` scaffolds a repository, and a Docker image runs `tg` in other CI.

## Cost and time

Only model calls cost anything. Replays run in parallel, 5 at a time by default. With a rule-based stand-in for the model, on 2026-11-27, a drifted build on 30 calibrated cases took 270 replays with early stopping and 750 without, for the same 24 failures. That counts replays. It is not a timing.
