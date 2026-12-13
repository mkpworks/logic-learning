---
title: How Do You Ship Your Own Audio Model?
description: Create ML trains a sound classifier, Core ML runs many model types, and Core AI loads a .aimodel on Apple silicon. None of them ship a stem splitter.
category: Apple Audio AI
tags:
  - On-Device
  - Core ML
  - Create ML
date: 2026-12-13
updated: 2026-12-13
course: Apple Audio AI
lesson: 7
---

Three Apple stacks show up when the built-in classifiers are not enough. Create ML trains a model, including a sound classifier, on your examples. Core ML runs a model in your app and can target the CPU, the GPU, or the Neural Engine. Core AI, new at WWDC 2026, loads a `.aimodel` and runs it on Apple silicon. They overlap on purpose. Core AI's own overview says that models which are not neural networks, such as decision trees, stay with Core ML.

None of the three includes Logic Pro's Stem Splitter, a chord recognizer, or a finished guitar-amp model. Those are products or research projects. If you want one, you train or convert it, then you measure it.

!!! note
    Checked on 13 December 2026 against the Create ML, Core ML, and Core AI documentation and WWDC26 sessions 324 and 325. No model has been converted or loaded in this studio.

## Create ML sound classifiers

`MLSoundClassifier` trains a classifier from audio you label. The Sound Analysis overview sends you here when the built-in 300-class model is the wrong label set. Create ML Components, including [AudioFeaturePrint](audio-feature-print.md), is the lower-level pipeline when you want to choose the classifier head and reuse extracted features.

The training choices that matter are ordinary and not specific to Apple: a held-out test set, negative examples of sounds you must reject, and enough variety that the model is not memorizing one room. Create ML's sound-classifier documentation is the place for the actual training parameters. This lesson does not invent a layer count or a sample-rate requirement.

A trained Create ML sound model is what `SNClassifySoundRequest(mlModel:)` accepts. That is the runtime path in [Sound Analysis](sound-analysis.md).

## Core ML

Core ML's `MLModel` is the general runtime. `MLModelConfiguration` selects compute units through `MLComputeUnits`: CPU only, CPU and GPU, all available units, or the Neural Engine when you ask for it. The documentation for the enum is the list to trust, because the cases have grown with the OS and a remembered list goes stale.

Core ML Tools is the Python project Apple documents for converting models, including from PyTorch, and for compression and quantization workflows. The Core ML documentation links that toolchain. Conversion succeeds only for ops the converter supports. A notebook that trains an audio network is not, by itself, an iOS or macOS model.

Profiling belongs in Xcode's Core ML instrument and in the model's prediction APIs, on the target device. A Mac Studio result does not tell you what an older phone will do.

## Core AI

Core AI is available on iOS 27.0, iPadOS 27.0, Mac Catalyst 27.0, macOS 27.0, tvOS 27.0, visionOS 27.0, and watchOS 27.0. The overview describes a Swift API for inference on the CPU, GPU, and Neural Engine, plus a preparation path: Core AI Optimization, conversion to `.aimodel` with Core AI PyTorch Extensions, the Evaluations framework for quality, and the Core AI Debugger. Language models can also be run through Foundation Models. The `coreai-build` tool compiles models ahead of time. An entitlement named Background Inference lets a background task use the Neural Engine.

Session 324, "Meet Core AI," names the runtime types. `AIModel` loads a `.aimodel` URL. An `InferenceFunction` is one loaded graph. `NDArray` holds inputs and outputs. `run` executes the function. The session's listing uses a function named `"main"` as the common single-function case. Models can expose more than one function. The same session shows state buffers for a key-value cache, passed into `run`, so a long context does not recompute from the start. That example is a game model, not an audio model. The types are the same.

Session 325 covers authoring, custom Metal kernels inside the converted program, and compression. `pip install coreai-torch` is the session's install line for the Python packages.

The Evaluations framework is named on the Core AI overview as the way to measure quality. A separate framework page was not part of the sources that resolved for this lesson, so the overview is the citation.

```swift
import CoreAI

let model = try await AIModel(contentsOf: modelURL)
let mainFunction = try model.loadFunction(named: "main")
let outputs = try await mainFunction?.run(inputs: ["input": inputNDArray])
```

The session force-unwraps `loadFunction`. The optional form above keeps the failure visible. Input names and shapes come from the model you converted, not from this example. The session's snake model uses `"input"` in one listing and `"features"` in another. Read the function descriptor.

## What people hope is included

Source separation, neural noise suppression, polyphonic pitch, chord names, emotion, timbre transfer, speaker diarization, and generative audio are all things a model can be trained to do. Apple's public frameworks give you a place to run that model. They do not document these as built-in Music Understanding analyses or as Core AI model files you can download as part of the SDK. The [Logic features](logic-features-and-public-apis.md) lesson lists the product features that stay inside Apple's apps.

If you only need labels for common sounds, stop at Sound Analysis. If you need key and tempo, stop at Music Understanding. Custom training starts when those results are the wrong question.

## In a Logic Audio Unit

Loading a Core ML or Core AI model allocates memory and can compile for the device. Do that when the plug-in starts or when the user enables the feature, off the render callback. Running a general `MLModel` prediction or `InferenceFunction.run` is also the wrong shape for a callback that cannot allocate or take locks. The documented real-time CPU path for a prepared graph is [BNNS Graph](bnns-graph.md).

Core AI's Background Inference entitlement is for background tasks, not for the audio render thread. An Audio Unit extension is sandboxed with the extension model described in Apple's custom-effect sample. A `.aimodel` or `.mlmodelc` you ship has to be in the extension or framework bundle the host is allowed to load. A path into the user's home directory is not a plan.

## Limits

- Create ML sound classification learns the classes you recorded. It does not inherit Logic's Stem Splitter.
- Core ML compute-unit choices are requests. The OS can still fall back. Read the configuration docs for the OS you target.
- Core AI specializes a model for the current hardware and can cache that specialization. The first load is not free. Ahead-of-time compilation is the documented way to move that cost to build time.
- A converted model that expects a fixed sample rate will mis-hear audio at another rate. The framework will not resample unless you do, or unless the model contains that step.
- Evaluations, the debugger, and Instruments are how you find a bad model. A single impressive clip is not a test set.

## Further study

- [Create ML](https://developer.apple.com/documentation/createml)
- [MLSoundClassifier](https://developer.apple.com/documentation/createml/mlsoundclassifier)
- [Create ML Components](https://developer.apple.com/documentation/createmlcomponents)
- [Core ML](https://developer.apple.com/documentation/coreml)
- [MLComputeUnits](https://developer.apple.com/documentation/coreml/mlcomputeunits)
- [Core ML Tools](https://apple.github.io/coremltools/)
- [Core AI](https://developer.apple.com/documentation/coreai)
- [AIModel](https://developer.apple.com/documentation/coreai/aimodel)
- [Meet Core AI](https://developer.apple.com/videos/play/wwdc2026/324/)
- [Dive into Core AI model authoring and optimization](https://developer.apple.com/videos/play/wwdc2026/325/)

## Sources

- [Create ML](https://developer.apple.com/documentation/createml)
- [MLSoundClassifier](https://developer.apple.com/documentation/createml/mlsoundclassifier)
- [Create ML Components](https://developer.apple.com/documentation/createmlcomponents)
- [Core ML](https://developer.apple.com/documentation/coreml)
- [MLModel](https://developer.apple.com/documentation/coreml/mlmodel)
- [MLComputeUnits](https://developer.apple.com/documentation/coreml/mlcomputeunits)
- [Core ML Tools](https://apple.github.io/coremltools/)
- [Core AI](https://developer.apple.com/documentation/coreai)
- [AIModel](https://developer.apple.com/documentation/coreai/aimodel)
- [Meet Core AI](https://developer.apple.com/videos/play/wwdc2026/324/)
- [Dive into Core AI model authoring and optimization](https://developer.apple.com/videos/play/wwdc2026/325/)
- [Sound Analysis](https://developer.apple.com/documentation/soundanalysis)
- [Creating custom audio effects](https://developer.apple.com/documentation/avfaudio/creating-custom-audio-effects)
