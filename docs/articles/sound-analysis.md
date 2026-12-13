---
title: How Does Sound Analysis Classify Audio?
description: The built-in Sound Analysis classifier, custom Core ML sound models, and what a confidence score does and does not mean.
category: Apple Audio AI
tags:
  - On-Device
  - Analysis
  - Core ML
date: 2026-12-13
updated: 2026-12-13
course: Apple Audio AI
lesson: 2
---

Sound Analysis classifies sounds in a file or a stream. The framework's overview says a request can identify over 300 sounds, such as laughter or applause, or you can hand it a Core ML model you trained. That is a label for a window of audio. It is not the key, the tempo, or a fingerprint of one recording. Those are [Music Understanding](music-understanding.md) and [ShazamKit](shazamkit.md).

!!! note
    Checked on 13 December 2026 against the Sound Analysis documentation and WWDC21 session 10036. The classifier has not been run on a studio recording here.

## What you can ask it

The built-in model is `SNClassifierIdentifier.version1`, passed to `SNClassifySoundRequest(classifierIdentifier:)`. A custom model uses `SNClassifySoundRequest(mlModel:)`. You add the request to an `SNAudioFileAnalyzer` or an `SNAudioStreamAnalyzer`.

The request's `knownClassifications` property is the list of labels that model can emit. The documentation's own sample prints that array. Read it at runtime. Do not hard-code a wish list of instrument names and assume the built-in model uses those strings.

WWDC21 session 10036, "Discover built-in sound classification in SoundAnalysis," says the built-in classifier covers human sounds, musical instruments, animals, and other categories, and that results include a time range for the window that was classified. It also says the built-in classifier accepts window durations from half a second to 15 seconds, and that a second or longer is a practical start. The current request type exposes `windowDuration`, `overlapFactor`, and `windowDurationConstraint`. Use the constraint for the limits of the model you actually loaded. The half-second and 15-second figures are the session's description of the built-in classifier in 2021.

The same session says that, unlike a custom Create ML model, the built-in label scores do not add up to one. The confidences are independent. A high score for speech and a high score for music can both be present. Do not treat them as a pie chart.

Apple's training path for your own labels is `MLSoundClassifier` in Create ML, covered again in [Create ML, Core ML, and Core AI](custom-audio-models.md). The framework overview points there for a custom set of sounds.

## Versions

The framework overview lists iOS 13.0, iPadOS 13.0, Mac Catalyst 13.1, macOS 10.15, tvOS 13.0, visionOS 1.0, and watchOS 9.0. `SNClassifySoundRequest` on its own page lists watchOS 6.0 rather than 9.0. Ship to the availability of the type you call, and of the system you require for the built-in model you select.

## A request, from the documentation

```swift
import SoundAnalysis

let version1 = SNClassifierIdentifier.version1
let request = try SNClassifySoundRequest(classifierIdentifier: version1)
print(request.knownClassifications)
```

A custom model replaces that initializer with `SNClassifySoundRequest(mlModel:)`. The file and stream articles linked below show how the analyzer delivers `SNClassificationResult` values for each window.

## In a Logic Audio Unit

Both analyzers consume a file or a stream of buffers and call back with results. That work does not belong in the render callback. Apple's Audio Unit sample forbids allocation, locks, file I/O, and Swift or Objective-C runtime calls while rendering. Tap or record a copy, analyze it on ordinary work, and show the labels in the interface.

A live input still needs whatever permission the capture API you use requires. Sound Analysis itself, on the pages used here, does not document a special entitlement.

Window length is a product choice. The 2021 session says a short window localizes a drum tap, and a longer window is what a siren needs because the pitch moves. A guitar amp's hiss and a vocal can occupy the same second. Independent scores will tell you both, or neither, depending on the model.

## Limits

- Labels come from `knownClassifications` or from your model. The overview's "over 300" is the size claim, not a promise that "Stratocaster" or "dotted-eighth delay" is a class.
- Built-in confidences, as described in the 2021 session, are not a probability distribution.
- The result is a class for a time range. It does not say which earlier take this audio came from.
- Custom categories require a model you train and ship. Create ML does not include a finished guitar-technique classifier.

## Further study

- [Sound Analysis](https://developer.apple.com/documentation/soundanalysis)
- [SNClassifySoundRequest](https://developer.apple.com/documentation/soundanalysis/snclassifysoundrequest)
- [Classifying sounds in an audio file](https://developer.apple.com/documentation/soundanalysis/classifying-sounds-in-an-audio-file)
- [Classifying sounds in an audio stream](https://developer.apple.com/documentation/soundanalysis/classifying-sounds-in-an-audio-stream)
- [Discover built-in sound classification in SoundAnalysis](https://developer.apple.com/videos/play/wwdc2021/10036/)
- [MLSoundClassifier](https://developer.apple.com/documentation/createml/mlsoundclassifier)

## Sources

- [Sound Analysis](https://developer.apple.com/documentation/soundanalysis)
- [SNClassifySoundRequest](https://developer.apple.com/documentation/soundanalysis/snclassifysoundrequest)
- [SNAudioFileAnalyzer](https://developer.apple.com/documentation/soundanalysis/snaudiofileanalyzer)
- [SNAudioStreamAnalyzer](https://developer.apple.com/documentation/soundanalysis/snaudiostreamanalyzer)
- [SNClassificationResult](https://developer.apple.com/documentation/soundanalysis/snclassificationresult)
- [Classifying sounds in an audio file](https://developer.apple.com/documentation/soundanalysis/classifying-sounds-in-an-audio-file)
- [Classifying sounds in an audio stream](https://developer.apple.com/documentation/soundanalysis/classifying-sounds-in-an-audio-stream)
- [Discover built-in sound classification in SoundAnalysis](https://developer.apple.com/videos/play/wwdc2021/10036/)
- [MLSoundClassifier](https://developer.apple.com/documentation/createml/mlsoundclassifier)
- [Creating custom audio effects](https://developer.apple.com/documentation/avfaudio/creating-custom-audio-effects)
