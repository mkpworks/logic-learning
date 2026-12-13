---
title: Apple AI for Audio Plug-ins
description: What Apple's on-device audio tools actually return, and the order to study them for a recording library or a Logic Pro Audio Unit.
category: Apple Audio AI
tags:
  - On-Device
  - Audio Unit
  - Logic Pro
date: 2026-12-13
updated: 2026-12-13
course: Apple Audio AI
lesson: 0
---

Apple's audio stack is several tools that answer different questions. One measures key, tempo, and loudness. One applies sound labels. One matches a recording against signatures. One turns buffers into numbers you can compare yourself. Others run a model you trained, transcribe speech, or do ordinary DSP very quickly. Treating them as one "music AI" produces the wrong design.

This course walks through the public frameworks in the order that helps a recording library first, and a real-time Logic Pro Audio Unit after that. Each lesson names the APIs that the current documentation and the cited sessions actually show. A claim that could not be checked is marked in that lesson, and left out of the steps.

!!! note
    Checked on 13 December 2026 against Apple's developer documentation, the WWDC sessions linked below, and the Logic Pro pages named in the later lessons. Nothing here has been loaded in Logic Pro or run inside an Audio Unit in this studio.

## Four results from one recording

![Four columns showing Music Understanding measurements, Sound Analysis labels, a ShazamKit match, and an AudioFeaturePrint vector](apple-audio-ai/images/what-each-tool-returns.svg)

*The same file can feed four frameworks. Each one returns a different kind of result. Original diagram.*

A recording library can store all four. A plug-in that needs a new sample every few milliseconds can use almost none of them on the audio thread. That split is the practical rule for Logic Pro, and the [BNNS Graph](bnns-graph.md) lesson is where the real-time path is documented.

## Study order

The order follows what you can call without training a model, then the pieces you add when those results need words, then the pieces you train yourself, then the real-time path.

**Phase 1. Ready-made audio analysis**

1. [Music Understanding](music-understanding.md) measures key, rhythm, structure, pace, instrument activity, and loudness on device. It was introduced at WWDC 2026.
2. [Sound Analysis](sound-analysis.md) labels windows of audio with a built-in classifier of more than 300 sounds, or with your own Core ML sound model.
3. [ShazamKit](shazamkit.md) matches a recording to Apple's catalog or to signatures you store.
4. [SpeechAnalyzer](speech-analyzer.md) transcribes speech on device, including long recordings, and can gate that work with a speech detector.
5. [Audio feature prints](audio-feature-print.md) turn buffers into features. Similarity search is code you write on top of those features.

**Phase 2. Words, search, and metadata**

6. [Foundation Models and Natural Language](foundation-models-and-search.md) summarize, tag, and turn a sentence into a structured query. They do not hear the audio.

**Phase 3. Models you supply**

7. [Create ML, Core ML, and Core AI](custom-audio-models.md) train a sound classifier, run a converted model, or load a Core AI `.aimodel`. Core AI is the WWDC 2026 inference framework. It does not include a finished stem splitter or a transcription model.

**Phase 4. The plug-in**

8. [BNNS Graph](bnns-graph.md) is the documented way to run a small model inside an Audio Unit render callback.
9. [Accelerate and vDSP](accelerate-vdsp.md) are the fast math under spectra, convolution, and level measurement.
10. [Voice processing](voice-processing.md) is a voice-I/O path, with its own limits.
11. [Apple silicon, Metal, and MLX](apple-silicon-acceleration.md) is where CPU, GPU, and Neural Engine work is assigned, and where MLX fits as a research stack.

**Phase 5. What you still build**

12. [Which Logic features are not a public API](logic-features-and-public-apis.md) separates Stem Splitter, the Browser's music-understanding search, and the intelligent assistant from the frameworks above.

Source separation, polyphonic transcription, chord names, timbre transfer, and generative audio are not analyses that Music Understanding returns. They are things you would train or convert yourself, then run through Core ML, Core AI, or BNNS Graph. The lessons say so when a guide-style wish list goes past the documented API.

## Where a Logic Audio Unit may do the work

An AUv3 plug-in is an app extension. Apple's custom-effect sample puts the DSP in C++ and says the render path must not allocate memory, perform file I/O, take locks, or call into the Swift or Objective-C runtimes. The same sample says extensions run out of process by default. On macOS, in-process loading is a separate agreement: the host asks for it, and the executable code has to live in a framework rather than in the extension's main binary.

Music Understanding, Sound Analysis, speech, ShazamKit, and Foundation Models are asynchronous and can throw, download assets, or read files. Call them from ordinary work that holds a copy or a file URL. Pass a finished result to the interface. The render callback is the BNNS Graph lesson, and the vDSP lesson for math that you have already prepared.

Logic Pro for Mac hosts Audio Units. That hosting page does not grant the plug-in access to Logic's Stem Splitter, Flex Pitch, or the Browser index.

## Further study

Start with the framework page and the session that introduced the two newest pieces:

- [Music Understanding](https://developer.apple.com/documentation/musicunderstanding)
- [Meet the Music Understanding framework](https://developer.apple.com/videos/play/wwdc2026/253/)
- [Core AI](https://developer.apple.com/documentation/coreai)
- [Meet Core AI](https://developer.apple.com/videos/play/wwdc2026/324/)
- [Creating custom audio effects](https://developer.apple.com/documentation/avfaudio/creating-custom-audio-effects)

The later lessons link the documentation for their own types.

## Sources

- [Music Understanding](https://developer.apple.com/documentation/musicunderstanding)
- [Meet the Music Understanding framework](https://developer.apple.com/videos/play/wwdc2026/253/)
- [Core AI](https://developer.apple.com/documentation/coreai)
- [Meet Core AI](https://developer.apple.com/videos/play/wwdc2026/324/)
- [Creating custom audio effects](https://developer.apple.com/documentation/avfaudio/creating-custom-audio-effects)
- [Creating an Audio Unit extension](https://developer.apple.com/documentation/avfaudio/creating-an-audio-unit-extension)
- [Work with Audio Units in Logic Pro for Mac](https://support.apple.com/guide/logicpro/work-with-audio-units-in-logic-pro-for-mac-lgcp22a0dab0/mac)
