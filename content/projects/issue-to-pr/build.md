## Build order

1. The three MCP servers, tested through MCP alone.
2. The loop for one issue, from the command line. A scripted model fixes a seeded bug in a demo repository.
3. The sandbox: image build, network off, limits. A model obeying a hostile issue reaches nothing.
4. The baseline, reproduce-first, the diff rules and the outside verdict. A run with no failing test opens no pull request.
5. The GitHub App, end to end against a fake GitHub. Not yet on a real repository.
6. The scoring harness, run on the five tasks below.
7. The run viewer and the web app. A demo run goes from the form to its verdict, patch and draft.
8. Test edits held for review, trusted comments, the duplicate check, the repository's own checks and the import check. A scripted wrong fix that rewrites expected values is held.

## How it is tested

The suite has 167 tests, some of them run in Docker. All 167 passed on 2026-11-28. No test calls a real model, so the suite says nothing about how well an agent does. A CI workflow is set to run the suite and build the app's image on every push.

## Measured

One run on 2026-11-27: five SWE-rebench tasks, each from a different repository, with Claude Opus 5.5 at low effort in the Docker sandbox, graded by the benchmark's own harness with hidden tests the agent never saw.

| Number                                 | Result                                                                                                              |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Verified by the runner's own verdict   | 5 of 5                                                                                                              |
| Resolved by the hidden tests           | 2 of 5 (40%; 95% interval 12-77%)                                                                                   |
| Verified, but failing the hidden tests | 3                                                                                                                   |
| Held for review for a changed test     | 1 (it passed the hidden tests)                                                                                      |
| Edited a file the real fix edited      | 5 of 5                                                                                                              |
| Cost in all                            | $1.38 ($0.09 to $0.38 a run)                                                                                        |
| Cost per issue                         | $0.28 per attempted issue, $0.69 per resolved one                                                                   |
| Median time per run                    | 8.3 minutes of the agent's own time, from its first step to the runner's verdict; 13.6 minutes from start to finish |

Five tasks are a first measurement, not a resolve rate to quote. They are not comparable with published leaderboards: low effort instead of the default, a $0.65 cap per task, and tasks from April and May 2026, before the model's training cut-off (June 2026), so contamination is not ruled out. The first task drawn is not among the five: it ran twice with other settings and ran out of budget both times before a verified patch.

The runner's own verdict passed all five patches and the hidden tests passed two, so that verdict is a floor, not a guarantee. That is why every pull request opens as a draft.

## Not measured yet

- A sample of 50 tasks
- The control: mini-SWE-agent on the same tasks with the same model and budget
- The run without the reproducing-test gate
- Whether people would merge the patches, on a blinded sample, and the minutes a review takes
- The GitHub path on a real repository. It has run against a fake GitHub only.
- Pull requests opened with a failing suite: none by construction, not yet a measured rate

## Not built

- Revising a pull request after review comments. A run is one-shot.
- A cheaper model for locating and a stronger one for fixing. One model does the whole run.
- Languages beyond Python with pytest

## Reading behind it

- [SWE-rebench](https://swe-rebench.com/): the benchmark and its harness
- [Model Context Protocol](https://modelcontextprotocol.io): the tool protocol
