# PyTorch proof sheet: what Rustmove can honestly show

**Case:** Rustshift/Rustmove applied to PyTorch TorchDynamo compiler paths and an experimental frontend for Karpathy nanochat training.

**Verified in package:** `python3 verify.py` reported 959 packaged files, 9 agent routes, 3 wheels, 39 evidence files, 279 upstream outcomes, and 25 paired training runs.

## What moved to Rust

- 7 bytecode analysis/transformation routines.
- 3 assembler routines.
- Experimental Rust bytecode tracer for supported model operations.

## What stayed in PyTorch

- Tensor operations.
- Backward pass.
- Optimizer.
- Major backend behavior such as AOTAutograd/Inductor depending on route.

## nanochat result

- Model: 20-layer, 6,759,066-parameter GPT.
- Captured: full training forward pass as one PyTorch FX graph.
- Trace: 315 Python frames, 1,966 graph nodes.
- Compatibility checks: losses, gradients, model weights, optimizer state.
- CPU eager first optimizer step median across 3 paired original-model runs: stock **4.86s**, Rust frontend **2.14s**.
- Median peak parent RSS: stock **665.2 MiB**, Rust frontend **655.3 MiB**.

## Caveats

- This is a CPU startup measurement in the original training program, not a general training-speed claim.
- CPU Inductor results went both directions; one held-out causal-attention block was slower with the Rust frontend.
- GPU performance is unmeasured in this handoff.
- PyTorch was not rewritten wholesale.

## Public one-liner

Give your agent Rustshift and your repo. It starts from the command/API your users already run, builds the Rust replacement, and publishes the evidence—including fallbacks and regressions.
