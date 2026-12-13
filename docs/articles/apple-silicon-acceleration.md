---
title: Where Does Apple Silicon Run a Model?
description: Core ML and Core AI can use the CPU, GPU, and Neural Engine. Metal is a graphics and compute API. MLX is Apple's open research stack, not an Audio Unit runtime.
category: Apple Audio AI
tags:
  - On-Device
  - Apple Silicon
  - Core ML
date: 2026-12-13
updated: 2026-12-13
course: Apple Audio AI
lesson: 11
---

Apple silicon runs machine learning on three kinds of hardware: the CPU, the GPU, and the Neural Engine. Which one you get depends on the framework. Core ML asks through `MLComputeUnits`. Core AI schedules inference across those units and can specialize a `.aimodel` for the machine it is loaded on. BNNS Graph, in the [previous real-time lesson](bnns-graph.md), stays on the CPU on purpose. Metal is how you write GPU work yourself. MLX is a separate open-source stack from Apple's machine-learning research group.

None of these assignments make a model real-time safe. A Neural Engine prediction can be fast and still allocate, block, or return on another queue.

!!! note
    Checked on 13 December 2026 against the Core AI, Core ML, and Metal documentation, WWDC26 session 324, and the MLX project pages. No model has been benchmarked on device here.

## Core ML and Core AI

`MLComputeUnits` is the Core ML switch. Read the current cases on that page before you copy an old configuration. "All" is a request to use whatever the OS will use, including the Neural Engine. CPU-only is the choice when you need to avoid GPU or Neural Engine residency, at the cost of speed.

Core AI's overview says the framework uses the CPU, GPU, and Neural Engine, and that models are specialized for the current hardware. Specialization can be cached. `AIModelCache` is the documented cache. Ahead-of-time compilation with `coreai-build` moves specialization off the user's first launch. Session 324 also describes a Core AI instrument in Xcode and a debugger that traces tensors back to Python. Use those before you believe a layer is on the Neural Engine.

The Core AI page lists a Background Inference entitlement for Neural Engine work started from a background task. That entitlement is not a render-thread permit. [BNNS Graph](bnns-graph.md) remains the session that talks about Audio Unit deadlines.

`ComputeUnitKind` on the Core AI side names the hardware kinds the framework can target. The precise policy for a given model is in the specialization and configuration articles linked from the Core AI overview. This lesson does not invent a per-layer placement API beyond what those pages describe.

## Metal and Metal Performance Shaders

Metal is the GPU API: command queues, shaders, and resources. A spectrum display or a custom audio kernel can be written as a compute shader. Metal Performance Shaders is a library of GPU image and math kernels. Both are documented as GPU frameworks. Submitting a command buffer and waiting for it is a trip through a queue. Apple's Audio Unit sample does not list Metal as a real-time render technique. If you use the GPU for audio, treat the completion as background work and have a CPU path that meets the callback, unless you have measured a design that does not glitch. This lesson has not measured one.

Custom Metal kernels can also be inlined into a Core AI model. Session 325, on Core AI authoring, says the PyTorch extension can inline Metal 4 kernels into the converted program. That is a model-conversion feature, not a shortcut around the Audio Unit render rules.

## MLX

MLX is an open-source array framework from Apple machine-learning research. The project repository is `ml-explore/mlx`. MLX Swift is `ml-explore/mlx-swift`. The projects are for training and experimenting, including on unified memory, which is the reason a research model can keep large activations on one Mac without a separate copy for the GPU.

MLX is not the Audio Unit hosting path, and it is not Core AI. A model that works in an MLX notebook still has to be converted with Core ML Tools or Core AI's PyTorch extensions before the deployment lessons in this course apply. Speech synthesis, music generation, and neural codecs are research topics you might try there. They are not frameworks the App Store SDK installs for you.

## In a Logic Audio Unit

Choose the runtime from the deadline:

| Need | Documented place |
| --- | --- |
| Every render callback, fixed latency | BNNS Graph, CPU, workspace already allocated |
| A finished file, best speed | Core ML or Core AI, with the compute units they select |
| A drawing of the spectrum | Metal or a CPU FFT published to the UI |
| Training and conversion experiments | MLX or PyTorch, then a converter |

An Audio Unit extension does not get a larger Neural Engine quota because the host is Logic Pro. Logic's own Stem Splitter and assistant do not lend their models to the plug-in. Availability of Apple Intelligence, which Foundation Models checks, is also separate from whether Core ML can run a bundled model. A bundled `.mlmodelc` can run on hardware where Apple Intelligence is off. Check both if the plug-in uses both.

## Limits

- Specialization and shader compile times show up on first launch unless you compile ahead of time.
- Unified memory is not infinite. A research model that fits in MLX on a high-memory Mac can fail in an extension with a smaller limit.
- GPU and Neural Engine scheduling is the OS's. CPU-only is the configuration that avoids that scheduling, not the fastest one.
- Metal 4 kernels inside Core AI follow session 325's conversion story. Confirm the OS and Xcode versions that session requires before you depend on them. The session is from WWDC 2026, alongside Core AI's OS 27 availability.

## Further study

- [Core AI](https://developer.apple.com/documentation/coreai)
- [Meet Core AI](https://developer.apple.com/videos/play/wwdc2026/324/)
- [Dive into Core AI model authoring and optimization](https://developer.apple.com/videos/play/wwdc2026/325/)
- [MLComputeUnits](https://developer.apple.com/documentation/coreml/mlcomputeunits)
- [Metal](https://developer.apple.com/documentation/metal)
- [Metal Performance Shaders](https://developer.apple.com/documentation/metalperformanceshaders)
- [MLX](https://github.com/ml-explore/mlx)
- [MLX Swift](https://github.com/ml-explore/mlx-swift)

## Sources

- [Core AI](https://developer.apple.com/documentation/coreai)
- [Meet Core AI](https://developer.apple.com/videos/play/wwdc2026/324/)
- [Dive into Core AI model authoring and optimization](https://developer.apple.com/videos/play/wwdc2026/325/)
- [MLComputeUnits](https://developer.apple.com/documentation/coreml/mlcomputeunits)
- [Core ML](https://developer.apple.com/documentation/coreml)
- [Metal](https://developer.apple.com/documentation/metal)
- [Metal Performance Shaders](https://developer.apple.com/documentation/metalperformanceshaders)
- [MLX](https://github.com/ml-explore/mlx)
- [MLX Swift](https://github.com/ml-explore/mlx-swift)
- [Creating custom audio effects](https://developer.apple.com/documentation/avfaudio/creating-custom-audio-effects)
