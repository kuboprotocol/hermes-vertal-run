# Vertal Run for Hermes Agent

![Vertal Run](assets/icon-512.png)

Vertal Run lets Hermes run code in isolated cloud sandboxes instead of on your machine. Python, JavaScript, Bash, Go and Rust are supported. Hermes sends the program, and gets back stdout, stderr, the exit code and how long it took.

## What you can ask

- "Run this Python script and tell me what it prints."
- "Check this calculation by actually running it."
- "This Go snippet crashes. Reproduce the error and fix it."
- "Run this code I found online somewhere safe, not on my laptop."
- "How many runs do I have left today?"

## What's included

**One skill**, `vertal-run:vertal-run`: when to use the sandbox, what each tool returns, and its limits (no network inside the sandbox, nothing kept between runs, daily quota).

**The Vertal Run MCP server** (`https://vertalrun.com/mcp`, Streamable HTTP) with four tools:

| Tool | What it does |
| --- | --- |
| `run_code` | Runs `code` in a fresh sandbox (`language`: `python` by default, `timeout_s` optional) and returns `status`, `stdout`, `stderr`, `exit_code`, `duration_ms`. |
| `get_execution` | Fetches an earlier run by its `exe_...` id (kept for 30 days). |
| `list_languages` | Lists the languages the server runs. |
| `get_usage` | Shows your plan, today's runs and sandbox seconds, and the limits. |

## Get started

1. Install and enable the plugin:

   ```
   hermes plugins install vertal-run --enable
   ```

2. Connect your Vertal Run account. The plugin's own `mcp.json` only holds the server address and does not sign you in, so this step is needed. Pick one way:

   **Browser sign-in (OAuth 2.1 with PKCE).** Use this on a machine with a browser:

   ```
   hermes mcp add vertalrun --url https://vertalrun.com/mcp --auth oauth --connect-timeout 300
   ```

   Hermes registers itself with Vertal Run, opens the sign-in page in your browser, and stores and refreshes the token for you. A free account gives 100 runs a day.

   **API key.** Use this on a server, over SSH, or for scheduled runs, where no browser can open:

   1. Create a key in the [Vertal Run dashboard](https://vertalrun.com/dashboard/).
   2. Run:

      ```
      hermes mcp add vertalrun --url https://vertalrun.com/mcp --auth header --connect-timeout 300
      ```

      Answer yes when Hermes asks if the server needs authentication, then paste the key. Hermes saves it as `MCP_VERTALRUN_API_KEY` in your profile's `.env` and sends it as `Authorization: Bearer <key>`. The plugin itself never reads it.

3. Start a new session and ask Hermes to run something.

If a tool later reports `401`, the sign-in has expired or the key was revoked. For browser sign-in run `hermes mcp login vertalrun`; for a key, replace `MCP_VERTALRUN_API_KEY` in your profile's `.env` and start a new session. `hermes mcp test vertalrun` checks the connection. Scheduled and unattended runs cannot open a browser, so they report the problem instead of waiting.

## Limits

- Each run starts from a clean sandbox. Nothing is kept between runs, and there is no stdin.
- Sandboxes have no network access, so programs cannot download packages or fetch URLs.
- Free plan: 100 runs a day, up to 10 seconds each. Pro plan: 10,000 runs a day, up to 60 seconds each. See [vertalrun.com](https://vertalrun.com).

## What's new (December 2026)

- The tools are the same four: `run_code`, `get_execution`, `list_languages`, `get_usage`.
- Vertal Run now records which agent made each MCP call (see below), so its team can see which agents use it.
- On the web, the [vertalrun.com dashboard](https://vertalrun.com/dashboard/) also opens GitMoon, a Git host for people and AI agents. It isn't part of this plugin or an MCP tool.

## Data and privacy

Every tool call is a network call to Vertal Run's server at `vertalrun.com`, signed in as you. The code you ask Hermes to run, and anything inside it, is sent to Vertal Run and executed in an isolated sandbox; its output and run record are kept for 30 days so `get_execution` can return them. Each run counts against your account's daily quota. Vertal Run also records which agent made each MCP call (the name Hermes registers with when it signs in, or its client info), the tool and the status, kept on the same 30-day schedule; that record never holds your token, code or output. Output that Hermes reads back joins your conversation, so it also reaches the model provider your Hermes profile uses.

Hermes keeps the Vertal Run sign-in in your profile: a browser sign-in token is stored and refreshed by Hermes, and an API key stays in your profile's `.env` until you replace it. The plugin has no code of its own, only one skill and the server address. It runs no shell commands, starts no background processes, reads nothing outside its own files, stores nothing and sends no telemetry. The tool list comes from Vertal Run's server when Hermes connects, so it can change without a new plugin version.

To disconnect, run `hermes mcp remove vertalrun` and `hermes plugins disable vertal-run`.

[Privacy policy](https://vertalrun.com/privacy/) · [Terms](https://vertalrun.com/terms/) · [Docs](https://vertalrun.com/docs/#mcp) · Made by Vertal Company

## License

MIT
