# Receipt evidence — Memoria Codex guide (thervee/memoria #8)

Distinct memory: `mem-57d20791d4e70141c06f0dc844f3d769`
(topic `memoria/codex-guide`, source https://github.com/creasylol/memoria-codex-guide,
saved 2026-12-25T08:16:32+00:00, verification verified, signed by nonso/main).

- `mem-57d20791d4e70141c06f0dc844f3d769-save.json` — full save_memory result incl. signed receipt.
- `mem-57d20791d4e70141c06f0dc844f3d769-receipt.json` — get_receipt result checked 25 Dec 2026:
  status `waiting_for_batch`, content_sha256
  `c871759de3cda65fb889fbb3a28a387cac73d594e8784e9189dd9fa6fb2d07e4`, ed25519 signature.
  Memoria anchors hourly (a few minutes past the hour, UTC), so this copy predates anchoring.

## Refresh to anchored

After the next hour, call `get_receipt` for the memory_id above (free, no billing
actions) and replace the receipt JSON — it will gain `status: anchored`, Merkle
proof, batch root, anchor contract and on-chain tx. Verify offline without
trusting Memoria: `memoria-agent receipt verify <file>` (checks content hash,
signatures, leaf, Merkle proof, root on chain).

AI-assisted disclosure: artifacts prepared with AI help, verified live 25 Dec 2026.
