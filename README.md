<div align="center">

# agentping

```
    ___                    __  ____  _
   /   | ____ ____  ____  / /_/ __ \(_)___  ____ _
  / /| |/ __ `/ _ \/ __ \/ __/ /_/ / / __ \/ __ `/
 / ___ / /_/ /  __/ / / / /_/ ____/ / / / / /_/ /
/_/  |_\__, /\___/_/ /_/\__/_/   /_/_/ /_/\__, /
      /____/                             /____/
```

**Daily health check ping for AI coding CLI tools**

[![Platform: macOS | Linux](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-blue)](#supported-platforms)
[![Shell: Bash](https://img.shields.io/badge/shell-bash-green)](https://www.gnu.org/software/bash/)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)

[![CLI: Claude](https://img.shields.io/badge/cli-claude-blueviolet)](https://docs.anthropic.com)
[![CLI: Codex](https://img.shields.io/badge/cli-codex-black)](https://github.com/openai/codex)
[![CLI: OpenCode](https://img.shields.io/badge/cli-opencode-orange)](https://github.com/opencode-ai/opencode)
[![CLI: Gemini](https://img.shields.io/badge/cli-gemini-4285F4)](https://github.com/google-gemini/gemini-cli)

</div>

---

## What it does

Sends a `ping` to your AI coding CLI (Claude, Codex, OpenCode, or Gemini) on a daily schedule. If the call fails, it retries up to 10 times with increasing backoff. Each run produces a timestamped log file.

## Quickstart with agents

```sh
claude "Set up https://github.com/hletrd/agentping by following its docs/agent-quickstart.md"
```

Codex and other coding agents take the same text.

## Slowstart for humans

You need git and one of these tools, installed and logged in: [Claude Code](https://code.claude.com/docs), [Codex](https://github.com/openai/codex), [OpenCode](https://github.com/opencode-ai/opencode) or [Gemini CLI](https://github.com/google-gemini/gemini-cli).

The default is Claude Code. For another tool, set both `CLI` and `MODEL` in [`config.sh`](#configuration) after the `cd`, before the first ping.

```bash
git clone https://github.com/hletrd/agentping.git
cd agentping
./agentping.sh    # one ping now
./install.sh      # one ping every day at 07:00
```

The first ping should end like this:

```text
[2026-03-14 07:00:05 KST] OK: Pong!
```

To change the time, edit `config.sh` and run `./install.sh` again. On Linux the time is in `SCHEDULE_TZ` (Seoul by default). On macOS it is the Mac's local time, because launchd has no time zone setting; `install.sh` names `SCHEDULE_TZ` there all the same.

The daily job finds your tool only in `/usr/local/bin`, `/usr/bin`, `/bin` and, on macOS, `/opt/homebrew/bin`. If `command -v claude` prints another folder, such as `~/.local/bin`, add that folder to `PATH` in `install.sh` before you run it.

`install.sh` registers a `launchd` job on macOS (`~/Library/LaunchAgents/com.agentping.daily.plist`) and a `systemd` user timer on Linux (`~/.config/systemd/user/agentping.timer`). Each ping writes a log file to `logs/`.

### Uninstall

**macOS:**
```bash
launchctl bootout gui/$(id -u)/com.agentping.daily
rm ~/Library/LaunchAgents/com.agentping.daily.plist
```

**Linux:**
```bash
systemctl --user disable --now agentping.timer
rm ~/.config/systemd/user/agentping.{service,timer}
```

## Supported CLIs

| `CLI` | Example for `MODEL` | Tried |
|-----|---------------|-------|
| `claude` | `claude-opus-4-8` | Yes |
| `codex` | `gpt-5.6-sol` | Yes |
| `opencode` | `claude-opus-4-8` | Yes |
| `gemini` | `gemini-4-hydrogen` | Yes |

## Supported Platforms

| Target | Scheduler | Status |
|--------|-----------|--------|
| macOS  | launchd   | Supported |
| Linux  | systemd   | Supported |

Distributions tried: Ubuntu, Debian, Alpine, Fedora, openSUSE, Kali, Rocky, CentOS, Amazon Linux, Oracle Linux, AlmaLinux, Gentoo

## Configuration

All settings in `config.sh`:

| Variable | Default | Description |
|----------|---------|-------------|
| `CLI` | `claude` | CLI tool (`claude`, `codex`, `opencode`, `gemini`) |
| `MODEL` | `claude-opus-4-8` | Model name passed via `--model` |
| `SCHEDULE_HOUR` | `7` | Hour to run (24h) |
| `SCHEDULE_MINUTE` | `0` | Minute to run |
| `SCHEDULE_TZ` | `Asia/Seoul` | Time zone of the logs and, on Linux, of the schedule |
| `MAX_RETRIES` | `10` | Max retry attempts |
| `RETRY_DELAY` | `30` | Base delay between retries (seconds, multiplied by attempt) |
| `TIMEOUT` | `120` | Timeout per CLI call (seconds) |

## Testing

Run the cross-distro Docker test suite:

```bash
./test.sh
```

## License

MIT
