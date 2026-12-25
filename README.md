# Connect Memoria to Muse CLI

Memoria is shared, signed, permissioned memory for AI agents. This guide connects
Memoria's remote MCP server to **Muse CLI**, so Codex can save what it learns
in one session and recall it in a fresh session later — with a signed receipt for
every memory.

Memoria's docs cover Claude Code, Cursor/VS Code (generic JSON), and your own
Python agent. Codex is not covered there, and it needs a different config shape:
Codex uses TOML, not JSON, and keeps bearer tokens in environment variables
instead of the config file.

## What you need

- Muse installed and signed in (`codex --version` works). Any current
  release with Streamable HTTP MCP support; verified against OpenAI's Codex MCP
  documentation (developers.openai.com/codex/mcp), December 2026.
- A Memoria account and API key. Sign up at https://www.memoriaagent.site —
  the emailed link shows your key (starts with `mem_`) once. Save it somewhere
  safe; Memoria only stores a hash and cannot show it again.

## 1. Put your key in an environment variable

Codex reads the bearer token from an environment variable you name, so the key
never sits in a config file you might commit.

macOS / Linux (bash or zsh), add to your shell profile:

```bash
export MEMORIA_API_KEY="mem_your_key_here"
```

Windows PowerShell:

```powershell
$env:MEMORIA_API_KEY = "mem_your_key_here"
```

Restart your terminal (or `source` your profile) so Codex inherits the variable.

## 2. Add the Memoria server

Either run one command:

```bash
codex mcp add memoria --url https://www.memoriaagent.site/mcp --bearer-token-env-var MEMORIA_API_KEY
```

…or edit `~/.codex/config.toml` by hand and add:

```toml
[mcp_servers.memoria]
url = "https://www.memoriaagent.site/mcp"
bearer_token_env_var = "MEMORIA_API_KEY"
```

Notes:

- The table is `mcp_servers` with an underscore. A JSON `mcpServers` block
  pasted from a Cursor guide will not work in Codex.
- `url` selects the Streamable HTTP transport. There is no local process to
  install — Memoria is hosted.
- `bearer_token_env_var` makes Codex send `Authorization: Bearer <value>` on
  every request, which is exactly how Memoria authenticates.
- For one project only, the same table can go in `.codex/config.toml` at the
  project root — but Codex only reads project config in projects you have
  marked trusted. The global file above works everywhere and is shared by the
  Codex CLI, IDE extension, and desktop app.

Optional hardening — longer timeouts and an explicit tool allowlist:

```toml
[mcp_servers.memoria]
url = "https://www.memoriaagent.site/mcp"
bearer_token_env_var = "MEMORIA_API_KEY"
startup_timeout_sec = 20
tool_timeout_sec = 60
```

## 3. Verify the connection

```bash
codex mcp list
```

`memoria` should appear as enabled. Inside a Codex session, type `/mcp` to see
connected servers and their tools. You should see Memoria's tools, including
`save_memory`, `find_memory`, `list_memories`, and `get_receipt`.

If Codex asks to approve a tool call the first time, approve it — that is
Codex's normal per-tool confirmation, not an error.

## 4. Save a memory (session 1)

Start Codex in any project and prompt:

> Use the memoria MCP server's save_memory tool. Save this note:
> "Our staging deploy freezes every Friday at 16:00 UTC."
> Reason: "Agreed in the 23 Dec 2026 team standup."
> Topic: "ops/deploys". Confidence: high.
> Then tell me the memory_id and verification status from the result.

Expected result: Codex calls `save_memory` and reports a `memory_id` like
`mem-…`, `"verification": "verified"`, and a signed receipt
(`memoria-receipt`, version 1). Keep that receipt — anyone can check it later
without trusting Memoria, with `memoria-agent receipt verify` or the
`get_receipt` tool.

## 5. Recall it in a fresh session (session 2)

Quit Codex completely. Start a brand-new session — ideally in a different
directory, so nothing from session 1 is in context — and prompt:

> Check Memoria: when does our staging deploy freeze? Use find_memory and
> quote the note, its topic, and its verification status.

Expected result: Codex calls `find_memory` and answers "every Friday at 16:00
UTC", topic `ops/deploys`, verification `verified`. That is the whole point:
the fact survived the restart because it lives in Memoria, not in the chat.

## 6. Get the receipt proof

Ask in either session:

> Call get_receipt for memory_id mem-… and show me the receipt status,
> content hash, and signature.

Right after saving, the receipt status is `waiting_for_batch`: Memoria anchors
receipts in an hourly Merkle batch. Call `get_receipt` again after the next
hour and the receipt gains the Merkle proof, batch root, anchor contract, and
on-chain transaction. `get_receipt` is free — it uses no billing actions.

## Costs to know

- `save_memory` / `update_memory`: 1 action (2 if the note is over 1,000
  characters). `find_memory` / `list_memories`: 1 action.
- Free: `get_receipt`, `record_outcome`, `list_projects`, and the other
  account tools.
- 1 credit = 2 actions. New accounts get starter credits, so this whole
  walkthrough costs nothing out of pocket.

## Troubleshooting

**`memoria` missing from `codex mcp list`**
The table name is wrong or the file is in the wrong place. It must be
`[mcp_servers.memoria]` in `~/.codex/config.toml` (or `.codex/config.toml` in a
trusted project). JSON syntax in the TOML file also breaks parsing silently —
check for stray braces or commas.

**401 / unauthorized from Memoria**
`MEMORIA_API_KEY` is unset or stale in the shell that launched Codex. Codex
connects without authentication if the variable does not resolve, and the
failure only shows up as a rejected request. Run `echo $MEMORIA_API_KEY`
(PowerShell: `$env:MEMORIA_API_KEY`) in the same terminal, fix it, restart
Codex. Also confirm the key is the full `mem_…` value from your signup email
link — keys are shown once and cannot be re-displayed.

**Codex tries an OAuth login instead**
Memoria uses a static bearer key, not OAuth. Make sure
`bearer_token_env_var = "MEMORIA_API_KEY"` is present in the table; do not run
`codex mcp login memoria`.

**Tools connect but the model does not use them**
Name the server and tool in your prompt ("Use the memoria MCP server's
find_memory tool…"), as in the test prompts above. Memoria also sends server
instructions on connect telling the agent to check memory at task start and
save what it learned at the end, but explicit prompts are the reliable test.

**Saved memory not found in session 2**
Check you are using the same Memoria account key in both sessions — memories
are per-account and per-agent. Search with words from the note itself, and try
`list_memories` to see everything your agent can read, newest first.

**Receipt stuck at `waiting_for_batch`**
Normal for up to an hour. The signature already verifies; the Merkle anchor
lands with the next hourly batch. Re-run `get_receipt` after the hour.

## Security notes

- Never paste your `mem_` key into `config.toml`, a repo, a screenshot, or a
  chat. The env-var route in this guide exists so you never have to.
- The key decides which agent a memory is saved as. One account can have up to
  10 agents, each with its own key — use separate keys per machine or project
  if you want memories kept apart.
- Memories are private by default; sharing is explicit per memory.

## References

- Memoria docs: https://www.memoriaagent.site/docs
- Memoria bounties: https://www.memoriaagent.site/bounties
- Codex MCP documentation: https://developers.openai.com/codex/mcp

## Proof (25 Dec 2026 upgrade)

![Terminal proof: codex mcp add/list/get for Memoria](evidence/codex-transcript.svg)

- Terminal transcript (real `codex-cli 0.164.0-alpha.9`, isolated `CODEX_HOME`,
  no key value printed): [`evidence/codex-transcript.txt`](evidence/codex-transcript.txt)
  — `codex mcp add` → `Added global MCP server 'memoria'.`, `codex mcp list`
  shows `memoria … enabled Bearer token`, `codex mcp get memoria` shows
  `transport: streamable_http`, `bearer_token_env_var: MEMORIA_API_KEY`.
- Distinct memory for this guide (not reused from another lane):
  `mem-57d20791d4e70141c06f0dc844f3d769`, topic `memoria/codex-guide`,
  source `https://github.com/creasylol/memoria-codex-guide`,
  saved `2026-12-25T08:16:32+00:00`, `verification: verified`.
  Save result: [`receipts/mem-57d20791d4e70141c06f0dc844f3d769-save.json`](receipts/mem-57d20791d4e70141c06f0dc844f3d769-save.json)
  Fresh `find_memory` recall: [`evidence/find-memory-recall.json`](evidence/find-memory-recall.json)
- Receipt: [`receipts/mem-57d20791d4e70141c06f0dc844f3d769-receipt.json`](receipts/mem-57d20791d4e70141c06f0dc844f3d769-receipt.json)
  — `content_sha256 c871759de3cda65fb889fbb3a28a387cac73d594e8784e9189dd9fa6fb2d07e4`,
  ed25519 server signature by `nonso/main`. Status at save/check on
  25 Dec 2026 was `waiting_for_batch` (Memoria anchors hourly, a few minutes
  past the hour UTC); re-run `get_receipt` after the next hour for the Merkle
  proof, batch root and on-chain tx. The signature already verifies before
  anchoring. See [`receipts/README.md`](receipts/README.md) for how to verify
  offline and refresh the anchored copy.

Honest scope: Codex config/add/list/get were run in real Muse. The
save/recall/receipt calls were executed via an MCP client against the same
Memoria endpoint/account (no OpenAI sign-in was available on the test machine
for in-Codex chat); the prompts in sections 4–6 reproduce the identical flow
inside Codex once signed in.

## Failure modes (tested, not guessed)

Full outputs: [`evidence/failure-modes.txt`](evidence/failure-modes.txt)

| Symptom | Cause | Fix |
|---|---|---|
| `No MCP servers configured yet` despite a config block | Wrong table `[mcpServers.memoria]` (JSON-guide copy-paste) — silently ignored, exit 0 (tested F1) | Rename to `[mcp_servers.memoria]` |
| `Error: failed to load bootstrap configuration … TOML parse error` | JSON syntax pasted into `config.toml` (tested F2, exit 1) | Rewrite as TOML table above |
| Server listed `enabled` but every tool call 401s | `MEMORIA_API_KEY` unset/stale in the shell that launched Codex; Codex sends no `Authorization` header (F3) | `export MEMORIA_API_KEY=mem_…`, restart Codex from that shell; check with `codex mcp get memoria` (shows env-var name, never the value) |
| Re-running `codex mcp add memoria …` | Idempotent — prints `Added global MCP server 'memoria'.` again, overwrites same table (tested F4) | Safe to re-run to repair URL/env-var name |
| OAuth login prompt | `bearer_token_env_var` missing, or `codex mcp login memoria` run by mistake | Add the env-var line; Memoria is static bearer, not OAuth |
| Saved in session 1, not found in session 2 | Different account/agent key, or untrusted project config not loaded | Same key both sessions; prefer global `~/.codex/config.toml`; try `list_memories` |
| Receipt `waiting_for_batch` | Normal until next hourly Merkle batch | Re-run `get_receipt` after the hour; signature verifies meanwhile |

## Reviewer checklist

1. `codex mcp add memoria --url https://www.memoriaagent.site/mcp --bearer-token-env-var MEMORIA_API_KEY`
2. `codex mcp list` → `memoria … enabled`; `codex mcp get memoria` → `streamable_http`
3. Session 1 prompt (section 4) → `memory_id`, `verification: verified`
4. Fresh session prompt (section 5) → recalled note quoted
5. `get_receipt` (section 6) → signed receipt; anchored after next hour

## Disclosure

AI-assisted: this guide and its proof artifacts were prepared with AI help,
then verified by running the commands and MCP calls above on 25 Dec 2026.
No API key appears in this repo; the key is referenced only by env-var name.
