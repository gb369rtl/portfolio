## The problem

A maintainer has a backlog of small issues: a wrong default, an off-by-one, a crash on empty input. Each needs locating, reproducing, fixing and writing up, and none is urgent, so they wait. Handing them to an agent adds risks of its own: a patch that passes the tests and is wrong, a test rewritten so a wrong fix passes, and issue text that tries to steer the agent.

## Who it is for

Maintainers and small teams who would rather review a pull request than write one.

## How someone uses it

They read an issue, decide it is clear enough, and add a label. Later there is a draft pull request. It names the test that failed before the change and says how the fix was verified. If the patch changed an existing test, a warning at the top says which one. They read the diff, then merge it, fix it by hand or close it. If the agent could not do it, a comment says what it tried. The same job also runs from a web app.

The GitHub side has run against a fake GitHub only, not yet on a real repository.

## In scope

- Issues with a clear expected behavior
- Python repositories with a pytest suite
- Changes of up to 300 lines

## Left out on purpose

- Merging. A person does that.
- Design decisions, new features and dependency changes
- Repositories with no tests, because there is nothing to judge a fix against
- Revising a pull request after review comments. A run is one-shot.

## How success is judged

- Issues resolved by hidden tests the agent never sees, on SWE-rebench tasks
- Cost per resolved issue
- Whether maintainers would merge the patches, on a blinded sample. Not measured yet.
- No pull request without a verified fix. True by construction, not yet a measured rate.

The measured results are on the Build tab.

## Risks

| Risk                                     | What stands in the way                                       |
| ---------------------------------------- | ------------------------------------------------------------ |
| A fix that passes the tests but is wrong | Reproduce-first, a fresh-container verdict, human review     |
| Issue text that tries to steer the agent | No network or token in the sandbox, trusted comments only    |
| Runaway cost                             | Limits on attempts, tool calls, time and money               |
| Weakening tests to get to green          | Deletes and skips refused, other test edits held for review  |
| Duplicate pull requests                  | No run if a pull request is open or someone else is assigned |

Two of these are not closed. The agent writes its own reproducing test, so a misread issue passes the verdict. The diff rules do not read what the code does.

## What already exists

GitHub's own coding agent, Devin, OpenHands and SWE-agent all work in this space. This build is small on purpose. Its point is the evidence: a verdict the agent cannot edit, and a score from tests it never sees.
