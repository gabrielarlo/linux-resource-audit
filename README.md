# pop-os-system / resource-audit

Read-only Pop_OS resource audit and unresponsiveness (OOM) debrief for pop-os.
Never kills or restarts anything.

## Usage

```sh
./resource-audit                    # one-shot audit + debrief report
./resource-audit --watch 10         # live monitor, warns on low RAM / high load
./resource-audit --debrief          # focus on the most recent OOM event
./resource-audit --llm              # optional LLM debrief via local Ollama (falls back to rule-based)
./resource-audit --no-llm           # force rule-based recommendations
./resource-audit --model NAME       # override the Ollama model (default llama3.2:3b)
./resource-audit --days 14         # widen the OOM scan window
./resource-audit --report-dir DIR  # custom report location
```

## What it does

- Snapshots current CPU, memory, swap, disk, thermal, top processes.
- Reconstructs recent unresponsiveness events from the Linux kernel (OOM killer, hung tasks, softlockups).
- Traces kernel panics, sudden failures, and frozen UIs across reboots (prior boots, pstore, /var/crash, D-state processes, iowait, segfaults).
- Lists recurring OOM victims with peak anon-rss MB and kill counts.
- Emits prevention guidance (rule-based by default; `--llm` adds per-process actions).

## Prerequisites

- Pop_OS / Ubuntu (target: pop-os)
- Bash, Python 3 (standard library only)
- Optional: lm-sensors (for thermal), Ollama running locally with `llama3.2:3b` (or set `RESOURCE_AUDIT_MODEL`)
- Optional: run as root (or with sudo) to read `/sys/fs/pstore` crash artifacts; otherwise that section reports "not readable".

## Output

Reports are written to `~/.local/share/pop-os-system/reports/audit-<timestamp>.md` (last 10 kept).
Watch mode prints to stdout only.

## Footprint

Tiny: uses only `ps`, `free`, `/proc`, `journalctl`/logs, `df`, `sensors`. No network calls unless `--llm`.
Watch mode does not write files. No background service is installed.
No sudo required (reads kernel journal as user where permitted).

## Install

The script lives in `/opt/pop-os-system/resource-audit/`. Add that directory to your shell PATH (done in `~/.bashrc` / `~/.zshrc`):

```sh
export PATH="/opt/pop-os-system/resource-audit:$PATH"
```

Then invoke from anywhere:

```sh
resource-audit
resource-audit --watch 10
```

No background service is installed; run on demand.
