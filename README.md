# TorchVK

Can a Radeon RX 5600 XT with 6 GB of VRAM run a useful PyTorch training step through Vulkan on Windows, and can we show which operations really ran on the GPU?

This repository contains research notes and a test plan. There is no TorchVK backend to install, no reproduced training run on the target GPU, and no published performance or compatibility result.

## Why start with an existing backend?

[torchvulkan](https://github.com/zainsharief/torchvulkan) already documents PyTorch training through Vulkan, including MNIST with Adam and a small Transformer. Those are upstream reports, not results reproduced here. The first experiment is to see what works on the RX 5600 XT, what falls back to CPU, and what fails when fallback is forbidden. A successful forward pass is not enough: check the loss, backward pass and optimizer step too.

## First milestone: reproduce and measure

1. Record the Windows build, AMD driver, Vulkan capabilities and exact dependency revisions.
2. Try the upstream examples with strict fallback checks. Save the commands, operator traces and errors, including runs that fail.
3. Compare against optimized PyTorch on the Ryzen 5 5600 CPU and against DirectML where supported. Use the same model, input, batch and precision for a fair backend comparison; record transfers separately from GPU execution.
4. Use the results to choose an upstream fix, a standalone measurement tool or, only if both miss a concrete need, a new backend.

If a separate implementation is justified, [the architecture notes](docs/ARCHITECTURE.md) sketch a possible path from PyTorch’s PrivateUse1 dispatcher to a Vulkan runtime and SPIR-V compute shaders. That is an option, not a design already in code.

## Research notes

- [Project charter and acceptance gates](docs/PROJECT_CHARTER.md)
- [Related work and prior-art notes](docs/RELATED_WORK.md)
- [Milestones and roadmap](docs/ROADMAP.md)
- [First hands-on learning sessions](docs/LEARNING.md#first-ten-hands-on-sessions)
- [Benchmark protocol](docs/EVALUATION.md) and [experiment template](docs/EXPERIMENT_TEMPLATE.md)
- [Decision log](docs/DECISIONS.md)
- [Full documentation index](docs/INDEX.md) and [contributor instructions](AGENTS.md)

[License](LICENSE)
