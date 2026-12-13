---
title: How Does BNNS Graph Run Inside an Audio Unit?
description: BNNS Graph can execute a compiled model on the CPU during real-time audio rendering, if allocation and extra threads are kept out of the callback.
category: Apple Audio AI
tags:
  - Audio Unit
  - Accelerate
  - Core ML
date: 2026-12-13
updated: 2026-12-13
course: Apple Audio AI
lesson: 8
---

BNNS is the Basic Neural Network Subroutines library in Accelerate. BNNS Graph compiles a model into kernels the CPU can run, and it lets you decide threading and memory. WWDC24 session 10211, "Support real-time ML inference on the CPU," uses that control to put inference inside an Audio Unit. The session names Logic Pro and GarageBand as hosts that load Audio Units, and it demonstrates a bitcrusher: a small model that quantizes audio.

The session is explicit about the real-time rule. During execute, do not allocate and do not start other threads. Either one can switch into the kernel and miss the render deadline. Compilation, context setup, and the workspace allocation happen before audio starts.

![The render callback only executes a prepared BNNS graph. Analysis frameworks stay on background work.](bnns-graph/images/off-the-render-thread.svg)

*Music Understanding, speech, and language models stay off the callback. BNNS execute is the path the session puts on it. Original diagram.*

!!! note
    Checked on 13 December 2026 against WWDC24 session 10211, WWDC25 session 276, and Apple's Audio Unit extension sample. The bitcrusher has not been built in this studio.

## What the session sets up

The sample is an Audio Unit project. Xcode's template uses Swift and SwiftUI for the interface and C++ for the render kernel, with an Objective-C++ adapter between them. That matches Apple's "Creating an Audio Unit extension" article. The DSP kernel is where the BNNS calls go.

The session's compile step, in the published C listing, is:

```c
bnns_graph_compile_options_t options = BNNSGraphCompileOptionsMakeDefault();
BNNSGraphCompileOptionsSetTargetSingleThread(options, true);
bnns_graph_t graph = BNNSGraphCompileFromFile(path, NULL, options);
BNNSGraphCompileOptionsDestroy(options);
bnns_graph_context_t context = BNNSGraphContextMake(graph);
```

`BNNSGraphCompileOptionsSetTargetSingleThread` is there because the default is multi-threaded execution. A render callback wants the single thread it is already on. `NULL` as the function argument compiles every function in the `.mlmodelc`. The context is mutable. The graph is not. Dynamic shapes and a pointer argument type are set on the context. `BNNSGraphContextGetWorkspaceSize` reports the workspace, which the session allocates with `aligned_alloc` at page size, once, during initialization. Execute then uses that workspace.

Argument names in the bitcrusher listing, `src`, `dst`, and `resolution`, belong to that model. Another network publishes other names. `BNNSGraphGetArgumentPosition` looks them up.

WWDC25 session 276, "What's new in BNNS Graph," returns to the same bitcrusher and adds a Swift path used for a waveform drawing, not as a replacement for the C++ render kernel.

The session also names the kinds of audio models this pattern can host: source separation, segmenting audio, timbre transfer. Those are examples of models you could run this way. The session does not include the trained networks. You still bring a Core ML model that compiles.

## The rest of an AUv3 plug-in

Apple's custom-effect sample says an AUv3 plug-in is an app extension, shipped inside an app. Out of process is the default, which keeps a plug-in crash from taking the host with it and adds interprocess overhead on each render. On macOS, in-process loading requires the host to request it and requires your executable code to live in a framework, because the extension binary itself cannot be loaded into another app.

The same sample states the render rule in one sentence: do not allocate memory, perform file I/O, take locks, or interact with the Swift or Objective-C runtimes when rendering. The C++ kernel and the preallocated BNNS workspace are how the 2024 session stays inside that sentence.

`AUAudioUnit.maximumFramesToRender` is the bound the session uses when it sets dynamic shapes. If the host asks for more frames than you compiled for, the graph is not prepared for that buffer. Set the maximum from the host's value before you allocate the workspace.

## What does not go on this thread

[Music Understanding](music-understanding.md), [Sound Analysis](sound-analysis.md), [ShazamKit](shazamkit.md), [SpeechAnalyzer](speech-analyzer.md), and [Foundation Models](foundation-models-and-search.md) allocate, await, throw, and sometimes download. Call them on a copy of the audio. A meter or a transcript in the plug-in UI can update from those results. The callback should only read a finished, lock-free value if you need one there, and even that hand-off has to be a real-time queue you designed. This lesson does not invent that queue.

[Core AI](custom-audio-models.md) `InferenceFunction.run` is an async Swift call. The 2024 session's real-time path is BNNS Graph from a compiled Core ML model, not Core AI.

## Limits

- Single-threaded execution is a compile option. Forgetting it leaves the default, which may spawn work.
- The workspace must be large enough for the maximum frame count, and it must be allocated before render.
- Not every Core ML model compiles to BNNS Graph. The session starts from an `.mlmodelc` that the compiler accepts.
- Latency is the model plus the frame size. A large network can meet the "no allocation" rule and still be too slow for live monitoring.
- The bitcrusher is a distortion demo. It is not a mastering chain and not a stem splitter.

## Further study

- [Support real-time ML inference on the CPU](https://developer.apple.com/videos/play/wwdc2024/10211/)
- [What's new in BNNS Graph](https://developer.apple.com/videos/play/wwdc2025/276/)
- [BNNSGraph.Context](https://developer.apple.com/documentation/accelerate/bnnsgraph/context)
- [Creating an Audio Unit extension](https://developer.apple.com/documentation/avfaudio/creating-an-audio-unit-extension)
- [Creating custom audio effects](https://developer.apple.com/documentation/avfaudio/creating-custom-audio-effects)
- [Migrating your audio unit host to the AUv3 API](https://developer.apple.com/documentation/audiotoolbox/migrating-your-audio-unit-host-to-the-auv3-api)

## Sources

- [Support real-time ML inference on the CPU](https://developer.apple.com/videos/play/wwdc2024/10211/)
- [What's new in BNNS Graph](https://developer.apple.com/videos/play/wwdc2025/276/)
- [BNNSGraph.Context](https://developer.apple.com/documentation/accelerate/bnnsgraph/context)
- [Creating an Audio Unit extension](https://developer.apple.com/documentation/avfaudio/creating-an-audio-unit-extension)
- [Creating custom audio effects](https://developer.apple.com/documentation/avfaudio/creating-custom-audio-effects)
- [Migrating your audio unit host to the AUv3 API](https://developer.apple.com/documentation/audiotoolbox/migrating-your-audio-unit-host-to-the-auv3-api)
- [Work with Audio Units in Logic Pro for Mac](https://support.apple.com/guide/logicpro/work-with-audio-units-in-logic-pro-for-mac-lgcp22a0dab0/mac)
