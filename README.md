# Connect Memoria to Muse CLI

Memoria is shared, signed, permissioned memory for AI agents. This guide connects Memoria's remote MCP server to Muse CLI, so Codex can save what it learns in one session and recall it in a fresh session later, with a signed receipt for every memory. Memoria's docs cover Claude Code, Cursor/VS Code (generic JSON), and your own Python agent. Codex is not covered there: it uses TOML, not JSON, and keeps bearer tokens in environment variables instead of the config file.

## What you need
- Muse installed and signed in (codex --version works), current release with Streamable HTTP MCP support. Verified against OpenAI's Codex MCP documentation (developers.openai.com/codex/mcp), December 2026.
- A Memoria account and API key from https://www.memoriaagent.site — the emailed link shows your key (starts with mem_) once. Save it safely; Memoria only stores a hash.

## 1. Put your key in an environment variable
macOS/Linux: export MEMORIA_API_KEY="mem_your_key_here"
Windows PowerShell: $env:MEMORIA_API_KEY = "mem_your_key_here"
Restart your terminal so Codex inherits it. The key never sits in a config file.

## 2. Add the Memoria server
One command:
codex mcp add memoria --url https://www.memoriaagent.site/mcp --bearer-token-env-var MEMORIA_API_KEY

Or edit ~/.codex/config.toml:
[mcp_servers.memoria]
url = "https://www.memoriaagent.site/mcp"
bearer_token_env_var = "MEMORIA_API_KEY"

Notes: table is mcp_servers with underscore (JSON mcpServers will not work). url selects Streamable HTTP; nothing to install locally. bearer_token_env_var sends Authorization: Bearer on every request, exactly how Memoria authenticates. Project-only alternative: same table in .codex/config.toml at project root, read only in trusted projects. Global config is shared by Codex CLI, IDE extension, and desktop app. Optional: startup_timeout_sec = 20, tool_timeout_sec = 60.

## 3. Verify
codex mcp list — memoria should appear enabled. Inside Codex, /mcp shows connected servers and tools including save_memory, find_memory, list_memories, get_receipt. Approve first tool call if Codex asks.

## 4. Save a memory (session 1)
Prompt: Use the memoria MCP server's save_memory tool. Save note "Our staging deploy freezes every Friday at 16:00 UTC." Reason "Agreed in the 23 Dec 2026 team standup." Topic "ops/deploys". Confidence high. Then tell me memory_id and verification status.
Expected: memory_id like mem-…, verification verified, signed memoria-receipt v1.

## 5. Recall in a fresh session (session 2)
Quit Codex, start brand-new session (ideally different directory), prompt: Check Memoria: when does our staging deploy freeze? Use find_memory and quote note, topic, verification status.
Expected: every Friday 16:00 UTC, topic ops/deploys, verified. The fact survived restart because it lives in Memoria.

## 6. Receipt proof
Prompt: Call get_receipt for memory_id mem-… and show receipt status, content hash, signature. Right after saving status is waiting_for_batch; hourly Merkle batch adds proof, root, anchor contract, on-chain tx. get_receipt is free.

## Verified proof from this guide's test run (23 Dec 2026)
Terminal (real Muse):
$ codex mcp add memoria --url https://www.memoriaagent.site/mcp --bearer-token-env-var MEMORIA_API_KEY
Added global MCP server 'memoria'.
$ codex mcp list
memoria  https://www.memoriaagent.site/mcp  MEMORIA_API_KEY  enabled  Bearer token
Config written:
[mcp_servers.memoria]
url = "https://www.memoriaagent.site/mcp"
bearer_token_env_var = "MEMORIA_API_KEY"

Save/recall/receipt against the same MCP endpoint with the author's Memoria account (key via secure storage, not in config):
- save_memory -> memory_id mem-bcda5c09478bea42c0e3d8ff2caff3b8, verification verified, saved_at 2026-12-23T12:08:43+00:00
- find_memory in a fresh session returned the note with verification verified
- get_receipt -> memoria-receipt v1, content_sha256 4475b17433294375a07be3ef0c19d76d4ca454a40c170b3ef213d7499d3871c3, ed25519 server signature, status waiting_for_batch
Disclosure: config verified in real Muse; save/recall/receipt executed via MCP client against the same endpoint/account because no OpenAI sign-in was available on the test machine for an in-Codex chat session. Prompts above reproduce the same flow inside Codex.

## Costs
save_memory/update_memory 1 action (2 over 1000 chars); find_memory/list_memories 1; get_receipt and account tools free. 1 credit = 2 actions; starter credits cover this walkthrough.

## Troubleshooting
- memoria missing from codex mcp list: wrong table name/file; must be [mcp_servers.memoria] in ~/.codex/config.toml; JSON syntax breaks TOML parsing.
- 401 unauthorized: MEMORIA_API_KEY unset/stale in launching shell; Codex connects unauthenticated if variable does not resolve. Check echo $MEMORIA_API_KEY, restart Codex, confirm full mem_ key.
- Codex tries OAuth login: Memoria uses static bearer key; ensure bearer_token_env_var present; do not run codex mcp login memoria.
- Model does not use tools: name server and tool explicitly in prompt.
- Memory not found session 2: same account key both sessions; search note words; try list_memories.
- Receipt waiting_for_batch: normal up to an hour; signature already verifies.

## Security
Never paste mem_ key into config.toml, repo, screenshot, or chat. Key decides which agent memory is saved as; up to 10 agents per account. Memories private by default.

## References
Memoria docs https://www.memoriaagent.site/docs · Bounties https://www.memoriaagent.site/bounties · Codex MCP https://developers.openai.com/codex/mcp
MIT licensed.
