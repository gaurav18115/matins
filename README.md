# Matins

Matins is one markdown file, `MATINS.md`, that holds your project's tasks, decisions and lessons. A coding agent (such as Claude Code) reads it each cycle, does the next task, updates the file, and commits.

## Setup

```bash
curl -fsSL https://raw.githubusercontent.com/gaurav18115/matins/main/bin/matins \
  -o /usr/local/bin/matins && chmod +x /usr/local/bin/matins
```

Requires `bash` and `curl`.

## Usage

In your project directory:

```bash
matins init    # creates MATINS.md and .continuity/ (optional signal scripts)
```

1. Open `MATINS.md` and fill in `## Identity` (project, repo, stack, goal).
2. Start your agent in the project and tell it to run matins. In Claude Code:

   ```
   /loop run matins
   ```

   Each cycle it picks a task from `MATINS.md`, does it, records the outcome, and commits.
3. Check the file is well-formed at any time:

   ```bash
   matins lint
   ```

Optional: the scripts in `.continuity/observe/` pull metrics (Sentry, GA4, Stripe, …) so the agent can create tasks from real signals. Set the env vars named at the top of each script and delete the ones you don't use.

More: [protocol](docs/PROTOCOL.md) · [other agents](docs/ADAPTERS.md) · [security](SECURITY.md) · [examples](examples/).

## License

[MIT](LICENSE)
