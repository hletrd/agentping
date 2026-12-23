# Set up agentping with a coding agent

```sh
claude "Set up https://github.com/hletrd/agentping by following its docs/agent-quickstart.md"
```

Start it in an empty folder. Codex and other coding agents take the same text.

## For the agent

- Check that `git` and at least one of the four tools exist. If none does, stop and tell the user.
- Ask the user which tool the ping is for (`claude`, `codex`, `opencode` or `gemini`), if more than one is installed. It must be logged in already; do not log in for the user.
- One ping uses a little of the user's quota. The daily job uses it every day, so ask before you run `install.sh`.
- If the first ping fails, do not wait for all 10 attempts. Stop it and show the user the error in the log.
- Follow [Steps](#steps) and stop there. The last line should look like this, with the answer of the model after `OK:`

  ```text
  [2026-03-14 07:00:05 KST] OK: Pong!
  ```

- Show the user the real output, say whether it matches, and list what you installed and where.

## What to ask for next

- "Run the ping every day at 08:30." The agent edits `config.sh` and runs `./install.sh`, which registers a `launchd` job on macOS or a `systemd` user timer on Linux.
- "Use Codex instead of Claude."
- "Remove the daily job." The commands are in the [README](../README.md#uninstall).

## Steps

```bash
git clone https://github.com/hletrd/agentping.git
cd agentping
grep -E '^(CLI|MODEL)=' config.sh    # change both here if the tool is not claude
./agentping.sh
```

On macOS the daily job starts at the Mac's local time, on Linux at the time in `SCHEDULE_TZ`. The `launchd` job looks for the tool only in `/usr/local/bin`, `/usr/bin`, `/bin` and `/opt/homebrew/bin`, the `systemd` one only in the first three. If `command -v claude` (or the other tool) prints another folder, add it to `PATH` in `install.sh` before you install the job, and tell the user.
