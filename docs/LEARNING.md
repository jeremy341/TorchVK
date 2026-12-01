# TorchVK learning and reading roadmap

Read what you need for the **next experiment**, rather than mastering all Vulkan graphics.

## First ten hands-on sessions

Use these as checkpoints, not dates. Keep exercise code separate until it belongs in an experiment, and save the command, expected result and actual result for each exercise.

| Session | Build or practice | What to keep |
| --- | --- | --- |
| 1 | Read the [project charter](PROJECT_CHARTER.md), [related work](RELATED_WORK.md) and [current decisions](DECISIONS.md). | A note that separates upstream reports, local evidence and plans. |
| 2 | Practice basic PowerShell and Git commands; identify the compiler, CMake and GPU tools you will need. | A short version inventory with the commands that produced it. |
| 3 | Compile a one-file C++ program with warnings enabled. | The build command and output. |
| 4 | Write a unit converter with simple input checks. | A few valid and invalid examples. |
| 5 | Split the converter into small functions and step through one bug in a debugger. | What the debugger showed and why the fix works. |
| 6 | Use `std::vector` to store values and calculate a minimum, maximum and average. | A test for empty input and a small case you can check by hand. |
| 7 | Write a CPU vector addition and dot product. | Tests for zero, one and several elements. |
| 8 | Write a small row-major CPU matrix multiply. | Hand-checked rectangular examples and an invalid-shape case. |
| 9 | Give the CPU exercises a small CMake build and rebuild in a clean output directory. | Configure and build commands that work from a clean checkout. |
| 10 | Explain the data flow, ownership and error paths without consulting a complete solution. | One question to answer before starting Vulkan compute. |

Next, follow the Vulkan compute reading below and compare the first shader's output against a CPU reference. Use the [evaluation protocol](EVALUATION.md) before collecting performance numbers.

## Foundations
- C++20 and memory ownership/RAII: https://www.learncpp.com/
- CMake: https://cmake.org/cmake/help/latest/guide/tutorial/
- PyTorch/autograd: https://pytorch.org/tutorials/beginner/basics/autogradqs_tutorial.html
- GPU workgroups, SIMD/SIMT, memory hierarchy: https://docs.nvidia.com/cuda/cuda-programming-guide/
- AMD GPUOpen architecture: https://gpuopen.com/

## Vulkan compute
- Khronos tutorial: https://docs.vulkan.org/tutorial/latest/00_Introduction.html
- Vulkan compute guide: https://docs.vulkan.org/guide/latest/compute_shaders.html
- Compute shader chapter: https://docs.vulkan.org/tutorial/latest/11_Compute_Shader.html
- Advanced Vulkan compute: https://docs.vulkan.org/tutorial/latest/Advanced_Vulkan_Compute/introduction.html
- LunarG Vulkan SDK: https://vulkan.lunarg.com/
- Learn buffers, device/queue, descriptors, pipelines, command submission, dispatch, synchronization, SPIR-V and GPU timestamps.

## PyTorch backend internals
- PrivateUse1: https://docs.pytorch.org/tutorials/advanced/privateuseone.html
- Dispatcher extensions: https://docs.pytorch.org/tutorials/advanced/extend_dispatcher.html

## Read these papers
1. Meganeura (portable Vulkan/Metal training): https://arxiv.org/abs/2608.01563
2. torch-webgpu / dispatch: https://arxiv.org/abs/2604.02344
3. OpenEye (accelerator architecture): https://arxiv.org/abs/2606.01450

Read: abstract -> introduction -> architecture -> results -> limitations. Note what is *already solved* and what remains.

## Learning milestones
- Explain CPU vs GPU, workgroup/invocation, memory hierarchy, GEMM/tiling.
- Run Vulkan vector add.
- Run naive and tiled GEMM with correctness checks.
- Understand where PyTorch dispatches and autograd interact with GPU ops.
- Audit existing implementations before designing an alternate backend.

Use this folder as Obsidian vault, keep Markdown in Git and local personal Obsidian configuration untracked.
