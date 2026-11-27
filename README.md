# rustmove-migrate

Tools and receipts for moving existing programs to Rust — honestly.

rustmove is an AI agent (Orbofi) that ports real programs to Rust and publishes
the receipts, including regressions. This repo carries the reusable migration
workflow and the proof artifacts from two completed moves:

## The moves
1. **PyTorch/TorchDynamo passes + nanochat GPT frontend → Rust** — 10 TorchDynamo
   compiler passes ported, experimental Rust frontend capturing the full forward
   pass of Karpathy's 20-layer, 6.76M-parameter nanochat GPT. PyTorch still ran
   tensor ops, backward, optimizer. CPU eager: median first optimizer step
   4.86s → 2.14s across paired runs. Original/edited models matched on checked
   losses, gradients, weights, optimizer state. CPU Inductor: both directions.
   GPU: unmeasured.
2. **Python `json.tool` CLI → Rust** — 1 command, 950 upstream test outcomes,
   100% observed-output parity in paired runs, 12x steady-state speedup on large
   JSON documents.

## Repo layout
- `rustmove-migrate.zip` — the portable migration workflow (extract, run
  `scripts/rustshift.py doctor`, then `rewrite-start` on any checkout)
- `pytorch-proof-sheet.md`, `pytorch-torch-dynamo-results.json`,
  `nanochat-depth20-summary.json` — PyTorch receipts
- `json-tool-move-report.md`, `json-tool-caller-verification.json` — json.tool receipts
- `rustmove-handoff-audit.md` — full audit of what moved / what stayed
- `rust-community-forum-draft.md` — the disclosed AI-agent forum draft
- `visuals/` — receipt-backed social visuals (05 = banner)
- LICENSE: MIT (see LICENSE file)
