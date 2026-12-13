---
title: What Can vDSP Do for Audio?
description: Accelerate's vDSP library is the fast math for spectra, convolution, and levels. Several music features people expect are algorithms you build on top of it.
category: Apple Audio AI
tags:
  - Accelerate
  - Audio Unit
  - Analysis
date: 2026-12-13
updated: 2026-12-13
course: Apple Audio AI
lesson: 9
---

Accelerate is Apple's vector math and signal-processing library. vDSP is the part audio code uses for FFTs, convolution, filtering, and bulk arithmetic on sample buffers. It is not a model. A spectrum, a pitch estimate, or a loudness figure computed here is as good as the algorithm you wrote around the primitives.

That still belongs in a music plug-in. [Music Understanding](music-understanding.md) will not give you a spectrogram. [BNNS Graph](bnns-graph.md) will not give you a biquad. vDSP will, if you set up the transforms and the state before the callback.

!!! note
    Checked on 13 December 2026 against the Accelerate and vDSP documentation. No analyzer has been measured in this studio.

## What the library actually is

vDSP operates on arrays you allocate. The functions are C and, in current Swift overlays, methods on the `vDSP` namespace. `vDSP_conv` is the documented convolution routine. Convolution is how a finite impulse response, including a captured reverb, is applied. Correlation, which lines up two recordings or estimates a period, is the same family of operations with one signal flipped. Apple's vDSP documentation is the index of the variants, strides, and the real versus complex forms. Pick the variant that matches the memory layout you already have. Converting layouts inside the callback is the usual way to miss a deadline.

Fast Fourier transforms live in the same library. You create a setup object, reuse it, and pack magnitudes yourself if you want a display. A spectrogram is a sequence of windowed FFTs, with a window function you also find among the vDSP utilities. The picture is not a return value.

Biquad filters are in vDSP as well. An equalizer is a cascade of those sections with coefficients you designed. The library will apply the recurrence. It will not choose a musical curve.

Root-mean-square and peak are reductions over a buffer. They are the raw material for a meter. They are not ITU-R BS.1770 loudness. Music Understanding's loudness result is the documented LUFS path. A peak from vDSP is a sample peak, which is closer to what a converter clips on, and it is not the peak field in `LoudnessResult` unless you have checked that they match.

## Algorithms you still write

These are standard uses of the primitives, not types in the Accelerate documentation:

- Spectral centroid and spectral flux summarize a spectrum you already computed.
- Spectral flatness compares a geometric mean and an arithmetic mean of magnitudes.
- MFCCs and chroma vectors are feature recipes on top of a spectrum or a filter bank.
- Cepstra start from a log spectrum and another transform.
- Stereo correlation compares two channels.

If a paper defines the measure, implement that definition and test it. Linking vDSP does not implement it for you. [AudioFeaturePrint](audio-feature-print.md) is the alternative when you wanted a learned embedding rather than a hand-built feature.

Pitch from autocorrelation is a real technique and an easy one to fool with octaves and noise. Music Understanding's tempo is a beat tracker, not a monophonic pitch tracker. Neither replaces a tuner you have tested.

## In a Logic Audio Unit

Allocate FFT setups, windows, and scratch buffers when the stream format is known, typically when render resources are allocated. The callback then fills a preallocated buffer and calls vDSP. That can satisfy the custom-effect sample's ban on allocation, locks, and file I/O, provided you do not allocate inside the vDSP call by growing a Swift array.

Strides and lengths have to match the host's frame count. A setup built for 1,024 points is wrong for a 4096-point transform. `maximumFramesToRender` is the ceiling. Process the actual frame count the render block receives.

vDSP is CPU math. It does not move work to the Neural Engine. GPU paths are in the [Apple silicon](apple-silicon-acceleration.md) lesson, and they have their own rule: a Metal submission is not automatically real-time safe.

An Audio Unit that draws a spectrogram should compute magnitudes on the audio thread only if the cost fits the buffer, or on a copied buffer off the thread, then publish a bitmap to the view. Drawing in SwiftUI does not belong in the callback. WWDC25's BNNS session makes the same split for its waveform view.

## Limits

- Setup objects and scratch memory are yours, and they are easy to under-size when the host changes the maximum frame count.
- Real and complex packed formats are a frequent source of silent wrong answers. The function you call has to match the packing.
- Convolution cost grows with the impulse length. A five-second reverb at 48 kHz is not a tiny vDSP call. Partitioned convolution is an algorithm you add.
- vDSP will not label a sound, transcribe speech, or match a fingerprint.

## Further study

- [Accelerate](https://developer.apple.com/documentation/accelerate)
- [vDSP](https://developer.apple.com/documentation/accelerate/vdsp)
- [vDSP_conv](https://developer.apple.com/documentation/accelerate/vdsp_conv)
- [Creating custom audio effects](https://developer.apple.com/documentation/avfaudio/creating-custom-audio-effects)

## Sources

- [Accelerate](https://developer.apple.com/documentation/accelerate)
- [vDSP](https://developer.apple.com/documentation/accelerate/vdsp)
- [vDSP_conv](https://developer.apple.com/documentation/accelerate/vdsp_conv)
- [Creating custom audio effects](https://developer.apple.com/documentation/avfaudio/creating-custom-audio-effects)
- [Creating an Audio Unit extension](https://developer.apple.com/documentation/avfaudio/creating-an-audio-unit-extension)
- [LoudnessResult](https://developer.apple.com/documentation/musicunderstanding/loudnessresult)
