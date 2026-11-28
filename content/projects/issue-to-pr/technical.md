## A run, step by step

1. **Trigger.** Someone adds the label `agent:fix` to an issue, or someone with write access comments `/agent fix`. The webhook checks GitHub's signature, queues the work and answers at once. A run can also start from the web app or the command line.
2. **Duplicate check.** If an open pull request already references the issue, or it is assigned to someone else, the run does not start and the issue gets a comment saying why.
3. **Prepare the sandbox.** The runner clones the default branch and builds or reuses an image: the code as one fresh commit with no history, and its dependencies installed while the network is on. It then starts a container with no network, an unprivileged user, every capability dropped, a read-only root, and limits on CPU, memory and processes.
4. **Baseline.** The suite runs once before the agent starts, and so do the repository's own lint and type checks, if it names any. What already fails is recorded and left out of the verdict.
5. **Locate, reproduce, fix.** The agent reads the issue, searches the code, and adds a test that fails for the reason in the issue. It runs its test and the suite, then calls `submit` with its plan and the name of the reproducing test. If it cannot reproduce the problem, it calls `give_up` and says so.
6. **Verdict, outside the sandbox.** The runner takes the patch out, checks it against the diff rules, and replays it in a fresh container. With only the test part applied, the reproducing test must fail on an assertion or the reported exception, not an import or syntax error. With the whole patch it must pass, and the suite must have no new failures. Every changed source file must compile and import, no added line may use a name or module attribute that does not exist, and the repository's own checks that passed before must still pass.
7. **Retry.** A failed check goes back to the agent as the result of its `submit` call. There are three attempts.
8. **Draft pull request.** The runner commits the verified patch with a message it writes itself, pushes a branch named `agent/issue-N`, and opens a draft. The body gives the reason, the reproducing test and how it failed before, the files changed, how the fix was verified, and the limits used. The agent's plan comes last, as plain text in a code block.
9. **Or stop.** With no verified fix, the runner comments on the issue with the status, the reason and what the agent last tried. Either way it removes the label.

Steps 1, 2, 8 and 9 have run against a fake GitHub API and a local bare repository only, not yet on a real repository.

## The tools

| Server | Tool        | What it does                                                        |
| ------ | ----------- | ------------------------------------------------------------------- |
| repo   | search_code | Text or regex search across the repository                          |
| repo   | read_file   | A file, or a range of lines                                         |
| repo   | list_dir    | Names in a directory                                                |
| repo   | apply_patch | Applies a unified diff after a dry run                              |
| repo   | diff        | The change so far                                                   |
| shell  | run         | One command, with a time limit and trimmed output                   |
| tests  | list_tests  | The tests the project has                                           |
| tests  | run_tests   | Runs a selection and returns passed, failed and each failure's tail |

Every tool declares whether it only reads, as an MCP annotation. The servers speak MCP over standard input and output inside the container. `submit` and `give_up` are not MCP. They are signals to the runner, which decides the outcome.

## Rules the diff must pass

- No change to CI files, lock files, anything under `.github`, test configuration such as `conftest.py`, or the configuration of the repository's own checks
- No dependency change
- No existing test deleted or skipped, and no net drop in assertion lines
- At most 300 changed lines

A diff that breaks a rule is refused. The agent is told which rule and tries again. Any other edit to an existing test is not refused but **held for review**: the draft opens with a warning that names the test and shows the changed lines, and the runner runs the test's original version against the patched code.

The rules do not read what the code does. A patch that passes them and the tests can still be wrong.

## What it keeps

Two SQLite tables. `runs` keeps the repository, issue, base commit, model, status, attempts, tool calls, tokens, cost, duration and pull request link. `steps` keeps every model call and tool call with its full arguments and result, its time, tokens and cost. A run is stored from its first second, and its steps can be exported as JSON Lines.

## The web app

A New run form takes a repository from an allowlist and an issue typed or pasted in. The run page follows the run live, can stop it, and leads with the verdict, the test evidence, the diff and the pull-request draft. A register lists every run. For machines without Docker it also offers a local sandbox, labelled as isolating nothing.

## Decisions, and what I turned down

- **MCP for the sandbox tools.** I could call Python functions directly. Going through MCP puts one clear boundary between the agent and the sandbox.
- **Reproduce first.** Without a failing test, passing tests prove nothing about the bug.
- **The verdict is computed outside.** The agent's shell can edit anything in its own container, including the test configuration, so nothing it reports is trusted. No model judges the fix: the verdict comes from running tests.
- **Tests as the judge, a person as the merger.** The agent never merges, and every pull request is a draft.
- **The token stays outside.** The runner pushes, so the container never holds a token.
- **No network in the Docker sandbox.** The agent cannot look things up. In return, text in an issue cannot make it send anything anywhere.
- **Trusted comments only.** The model sees comments from the repository's owner, members and collaborators, and the issue author's comments up to the moment the run was asked for. The title and body are the ones from that moment. Hidden text is stripped, and the run log names every comment left out.

## When things go wrong

| What happens                                 | What the run does                                            |
| -------------------------------------------- | ------------------------------------------------------------ |
| Dependencies fail to install                 | Stops before the agent starts and comments with the error    |
| The suite is already red                     | Records the failing tests and leaves them out of the verdict |
| The reproducing test passes only on a re-run | Marks it flaky and fails that attempt                        |
| An attempt uses all its tool calls           | The next attempt starts. On the last attempt the run ends    |
| The agent misreads the issue                 | Not caught: its own test encodes the misreading              |
| The time, cost or token limit is reached     | Ends the run and records the work so far                     |

## Limits per run

Defaults: three attempts, 120 tool calls per attempt, 20 minutes, $5 and 6,000,000 tokens. Dollars and wall time are the main caps. Attempts, minutes and dollars can be set for each run.
