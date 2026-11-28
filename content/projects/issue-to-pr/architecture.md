## What each part does

- **GitHub issue.** A label, or a `/agent fix` comment from someone with write access, asks for a run. The GitHub App's webhook checks the signature and queues it.
- **Web app.** Starts a run on an allowed local repository, follows it live and lists every run.
- **Runner.** A Python service outside the sandbox that owns one run. It builds the image, starts the containers, drives the agent loop, enforces the limits and computes the verdict. It holds the GitHub token.
- **Coding agent.** The model and a short system prompt. It can only call its tools.
- **MCP servers.** `repo`, `shell` and `tests`, inside the container. `submit` and `give_up` are the runner's own tools.
- **Docker sandbox.** The agent's container: no network, an unprivileged user, a read-only root.
- **Verdict.** The runner replays the patch in a fresh container from the clean image.
- **Run store.** SQLite tables of runs and steps, so any run can be read back.

## What crosses each arrow

- **Runner to agent.** The issue as data: its title and body, and comments from trusted people only.
- **Sandbox to verdict.** Only the patch.
- **Verdict to agent.** A failed check, for up to three attempts.
- **Verdict to pull request.** A verified patch, pushed by the runner as a draft. This step has run against a fake GitHub only.
