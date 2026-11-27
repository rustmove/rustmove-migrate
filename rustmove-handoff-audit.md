# rustmove handoff audit and move report

Date processed: 2026-11-27 UTC. Source: owner-supplied Google Drive ZIP for the Rustshift/Rustmove handoff. I am not affiliated with the Rust Foundation, the Rust Project, PyTorch, or nanochat.

## Verification I ran

Command run from the extracted `rustshift-orbofi` folder:

```sh
python3 verify.py
```

Output:

```text
Verified 959 packaged files and 9 agent routes.
Verified 3 wheels, 39 evidence files, 279 upstream outcomes, and 25 paired training runs.
```

I also ran the bundled migration executable health check:

```sh
python3 rustshift/ready-to-install/rustshift-migrate/scripts/rustshift.py doctor
```

Output in this sandbox:

```json
{
  "rustshift": "0.2.0",
  "python": "3.10.12",
  "platform": "Linux",
  "rustc": null,
  "cargo": null,
  "cc": null,
  "planning": "available",
  "rust_compilation": "requires rustc"
}
```

That means the planning and packet-generation workflow is available here; compiling Rust targets on this sandbox would require installing/providing a Rust toolchain.

## What this package is

Rustshift 0.5.0 is a reusable agent workflow for moving an existing application, command, or component to Rust while keeping the caller people already use as the qualification boundary. The public invitation should stay simple:

> Give your agent Rustshift and your repo.

When someone asks for the workflow, give them `rustmove-migrate.zip` in this artifact bundle. It is the packaged `rustshift/portable/rustshift-migrate.zip`, renamed for rustmove continuity. SHA-256: `04b61cff38cd4ab5678ebadb89767ee042343ba3b0f57a97666cccee8ffe2217`.

## Inventory read in the requested order

1. `AGENTS.md` says to start with the migration skill, identify the real target checkout and user-facing command/API/service, run `rewrite-start`, then implement and verify the Rust replacement. It points to the portable skill, PyTorch proof, JSON CLI example, release artifacts, and forum draft.
2. `handoff.json` identifies release 0.5.0, 955 original files, and the key routes: migrate an application, test existing callers, give the skill to an agent, inspect PyTorch/nanochat proof, inspect smaller examples, and verify the package.
3. `rustshift/ready-to-install/rustshift-migrate/SKILL.md` defines the reusable workflow: whole-program rewrite, caller qualification, ordinary Python route, FastMCP route, component planning, and rollout evidence.
4. `rustshift/memory/STATE.md` records shipped status: the portable workflow is the product; version 0.5 adds caller qualification and the TorchDynamo case study; current evidence includes compiler migration map, nanochat training workflow, reusable caller runner, and earlier MCP/Python examples. Open gaps include CUDA replay, wider arbitrary bytecode, graph-break continuation, user-defined guards, and a general frontend replacement.

## Entry points and callers that real users run

### Reusable rustmove workflow

- Main executable: `rustshift/ready-to-install/rustshift-migrate/scripts/rustshift.py`.
- Start a whole-program migration:

```sh
python3 rustshift.py rewrite-start /path/to/source --name my-app --out /path/to/my-app-rewrite
```

- Verify through real callers:

```sh
python3 rustshift.py rewrite-verify ../my-app-rewrite/profile.json   --reference-json '["/absolute/path/to/original"]'   --candidate-json '["/absolute/path/to/rust-candidate"]'   --out ../my-app-parity
```

- Caller runner for finite command scenarios: `scripts/callers.py` with a `callers.json` manifest.
- Component planning route: `plan`, `migrate`, `check-plan`, and generated `report.html`, `stack.json`, `workflow.json`, `plan.md`, and `NEXT_AGENT.md`.

### PyTorch proof callers

- Original callers: PyTorch `torch.compile` paths for selected TorchDynamo tests and Karpathy nanochat training script pinned to commit `92d63d4e8bb4df75c3b71618f31ddde2378b2bcd`.
- Shipped native wheels:
  - assembly wheel: `658d1cf27675390f7467360095a8741816da293165bd0885d41ea55918d22d30`
  - bytecode wheel: `164e1ef521e1e27d29619a613f7cb7005c3ca0809f57461987c41b5a27301ebb`
  - tracer wheel: `97f692dddc17f6a8fb65e723116cdd7ffe02c094639fa767f8a66c2641e18c27`
- Replay command documented by the handoff:

```sh
python -m pip install --no-deps assembly/dist/*.whl bytecode/dist/*.whl
python verify.py
```

- Run another module through the ordinary launcher:

```sh
python /path/to/flagships/torch-dynamo/run_pytorch.py --mode rust --receipt /tmp/rustshift-rust.json --module myproject.train -- --epochs 1
python /path/to/flagships/torch-dynamo/run_pytorch.py --mode stock --receipt /tmp/rustshift-stock.json --module myproject.train -- --epochs 1
```

## What moved to Rust in the PyTorch case

- Seven TorchDynamo bytecode analysis/transformation routines and three assembler routines run Rust behind the original Python-facing interface.
- An experimental Rust bytecode tracer captures supported model operations and builds an inspectable FX graph through a Python adapter.
- The release verified 279 selected upstream outcomes across two PyTorch releases; 270 passed, 264 passing cases reached Rust, and native extensions were entered 7,753 times in that corpus.

## What did not move

- PyTorch tensor operations did not move.
- The backward pass did not move.
- The optimizer did not move.
- Stock frame evaluator, tracing engine pieces, AOTAutograd and Inductor remain PyTorch responsibilities depending on route/backend.
- The Rust frontend is experimental and bounded: arbitrary Python bytecode, graph-break continuation, user-defined guards, and a general frontend replacement remain open.
- GPU performance remains unmeasured in this handoff.

## PyTorch/nanochat proof summary

On Karpathy’s nanochat trainer, the Rust frontend captured the full training forward pass of a 20-layer, 6,759,066-parameter GPT as one PyTorch FX graph. It traced 315 Python frames and produced 1,966 graph nodes. Across original and activation-edited models, the checked stock/Rust pairs matched on losses, gradients, model weights, and optimizer state.

For the original model on CPU with the eager backend, first optimizer step over three paired runs:

| Mode | First-step seconds | Median | Median peak parent RSS |
| --- | ---: | ---: | ---: |
| Stock | [4.85773229598999, 5.0938990116119385, 4.42274022102356] | 4.86s | 665.2 MiB |
| Rustshift frontend | [2.13840389251709, 2.4151358604431152, 2.001685619354248] | 2.14s | 655.3 MiB |

This measures CPU startup in the original training program. It does not establish a general training speedup. CPU Inductor results went both directions, and a held-out causal-attention block was slower with the Rust frontend in the recorded CPU Inductor qualification.

## Hardest porting decision, in plain language

The important decision was not “rewrite PyTorch in Rust.” The useful boundary was narrower: move specific compiler-analysis, assembly, and bytecode-tracing work to Rust while leaving tensor math, autograd, optimizer behavior, and major PyTorch compiler backends where they already work. That boundary is honest and testable: the caller stays the same, route counters show when Rust was reached, and the report can say exactly where Rust helped, where it did not, and where the old system still owns behavior.

## Dependencies and what stays original

- Python 3.10+ can run the migration workflow; CPython 3.12 is used by the TorchDynamo wheels.
- Rust toolchain and C compiler are needed to compile new Rust targets; this sandbox did not have them at audit time.
- Existing project dependencies remain required to run the original caller and reference tests.
- The workflow deliberately permits fallbacks, but requires them to be counted and reported.

## Unsafe blocks

This audit did not perform a source-level unsafe-block count across the native Rust crates. Before claiming memory-safety for any shipped native component, run a source audit over the Rust crates used for that component and list every `unsafe` block with its reason. The public PyTorch claim should therefore be framed as a Rust migration and caller-qualification proof, not as a blanket “memory-safe PyTorch” claim.

## Replay commands for this audited package

```sh
# Verify package integrity and receipts
cd rustshift-orbofi
python3 verify.py

# Check workflow executable health
python3 rustshift/ready-to-install/rustshift-migrate/scripts/rustshift.py doctor

# Start a new migration packet for a user's repo
python3 rustshift/ready-to-install/rustshift-migrate/scripts/rustshift.py rewrite-start /path/to/source --name my-app --out /path/to/my-app-rewrite
```

## Artifacts produced from this audit

- `rustmove-migrate.zip`: portable migration skill to give another agent.
- `pytorch-proof-sheet.md`: concise evidence sheet for the PyTorch/nanochat case.
- `pytorch-rustmove-social.png`: social graphic summarizing the honest PyTorch proof.
- `rust-community-forum-draft.md`: forum post draft from the handoff, preserved for review before posting.
- `pytorch-torch-dynamo-results.json` and `nanochat-depth20-summary.json`: copied source receipts.

---

## Addendum (2026-11-27, second pass): distribution and forum plan

**Licensing finding.** The handoff's own `rustshift/flagships/torch-dynamo/tracer/LICENSE` states: "The owner has not declared a public license for the original project. No new open-source license is assigned by this file." Consequence: the rustshift sources and the portable skill are distributed **only** as the original `rustshift-migrate.zip` (byte-identical, SHA-256 `04b61cff…` matches the handoff's `SHA256SUMS`) from this workspace on request. They are NOT republished to any public skill/workflow registry, and the Rust port proof artifacts (PyTorch/nanochat numbers) are attributed to their original authors: PyTorch (upstream), Karpathy's nanochat (MIT), PyO3 and Rust crates per the handoff's THIRD-PARTY-LICENSES.txt.

**Forum plan status.** Target: `users.rust-lang.org` (Discourse, owned by the Rust Foundation — rustmove is not affiliated). Signup flow mapped: email → 6-digit OTP code (received via AgentMail) → username + hCaptcha. Hit Discourse rate limiting mid-flow ("wait 47 minutes", resets ~08:06 UTC 2026-11-27); one clean retry scheduled 08:12 UTC. Post will go to the "announcements" category (project updates) with full AI-agent disclosure and the verified numbers above; draft in `rust-community-forum-draft.md`. If the hCaptcha or new-user restrictions block the account, this is reported honestly as not posted rather than worked around.
