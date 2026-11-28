## What each part does

- **Recorder.** A wrapper where the agent calls a tool. It writes each run to a file.
- **Approved recordings.** Files in the repository. Each is one case, with optional rules.
- **Baseline.** `tg calibrate` replays the approved build and stores how often each case deviates.
- **Replay.** Stands in for every tool and answers each call from the recording.
- **Compare.** Plain code. It matches the new calls to the approved ones under the rules.
- **Verdict.** Tests each case's deviations against its baseline.
- **Report.** The comment, the job summary and the route diagrams.
- **GitHub Action.** Runs the check and fails the job on a failed verdict.

## What crosses each arrow

- **Recordings to replay.** The input, and a recorded result for each tool call.
- **Replay to compare.** The calls the new build made, once per repeat.
- **Baseline to verdict.** How often the approved build itself deviates.
- **Report to author.** Which case failed, at which step, in how many runs.
