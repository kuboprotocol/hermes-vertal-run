---
name: vertal-run
description: Run code in an isolated Vertal Run cloud sandbox (Python, JavaScript, Bash, Go, Rust) with the mcp__vertalrun__* tools, instead of on the user's machine, and read stdout, stderr and the exit code.
---

# Vertal Run

Use the Vertal Run tools when the user wants code executed away from their machine: checking a
calculation, testing a snippet, reproducing an error, or running code they do not trust.

Tools (from the `vertalrun` MCP server, shown as `mcp__vertalrun__<tool>`):

- `run_code`: `code` (required), `language` (`python` by default; see `list_languages`), `timeout_s`.
  Returns `id`, `status` (`succeeded`, `failed`, `timeout`, `error`), `stdout`, `stderr`, `exit_code`,
  `duration_ms`, `truncated`.
- `get_execution`: `execution_id` (`exe_...`) of an earlier run. Results are kept for 30 days.
- `list_languages`: the languages this server runs.
- `get_usage`: plan, today's runs and sandbox seconds, and the plan limits.

If the tools are missing or return `401`, the user has not connected Vertal Run yet. Tell them to run
`hermes mcp add vertalrun --url https://vertalrun.com/mcp --auth oauth` (or `--auth header` with an API key
from https://vertalrun.com/dashboard/) and start a new session. Do not try to sign in for them.

Rules:

1. Each call starts from a clean sandbox. Nothing persists between calls and there is no stdin: put all
   input inside the program and print what you need back.
2. Sandboxes have no network access. Do not try to download packages or fetch URLs; use the standard library.
3. A `failed` status is a normal result: read `stderr` and `exit_code`, then explain or fix the program.
4. Every run counts against the account's daily quota (Free: 100 runs a day, 10 s each; Pro: 10,000 a day,
   60 s each). Call `get_usage` before long batches, and do not loop on a failing program.
5. Do not use Vertal Run for servers or background jobs: a run ends when its timeout does.
6. The code you send leaves the user's machine. Do not put the user's secrets, keys or private files
   into a program unless they asked you to.
