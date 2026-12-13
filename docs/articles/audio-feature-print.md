---
title: What Does an Audio Feature Print Give You?
description: AudioFeaturePrint turns audio buffers into features for a classifier or for a comparison you write. It does not return a similarity percentage.
category: Apple Audio AI
tags:
  - On-Device
  - Analysis
  - Create ML
date: 2026-12-13
updated: 2026-12-13
course: Apple Audio AI
lesson: 5
---

`AudioFeaturePrint` is a Create ML Components transformer. It windows an async sequence of audio buffers and emits audio features. Apple's documentation does not describe it as a search engine, and it does not return a percentage such as "87% similar." Those numbers, when a study list shows them, are illustrations. A nearest-neighbor search, a cosine comparison, or a clustering step is code you write and test on your own library.

The useful split is this. [ShazamKit](shazamkit.md) matches one recording to a signature. A feature print is a numeric description of how a window sounds, which is the sort of input a classifier or a homemade similarity index can use. [Sound Analysis](sound-analysis.md) already does the labeling if the built-in classes are enough.

!!! note
    Checked on 13 December 2026 against the Create ML Components documentation and WWDC22 session 10020. No feature vectors have been compared in this studio.

## The type

`AudioFeaturePrint` is available on iOS 16.0, iPadOS 16.0, Mac Catalyst 16.0, macOS 13.0, tvOS 16.0, and visionOS 1.0. You create it with a window duration and an overlap factor. `applied(to:eventHandler:)` takes a sequence of audio buffers and returns a `FeatureSequence`.

Create ML Components also documents `AudioReader` for reading audio, and `AudioConvertingTransformer`, which converts a buffer to a target `AVAudioFormat` whose common format is PCM. A pipeline that starts from a file typically reads, converts into the format the extractor expects, then extracts. The component pages do not publish a required sample rate on the feature-print page itself. Follow the format your extractor and model were trained with.

WWDC22 session 10020, "Compose advanced models with Create ML Components," builds a sound classifier as an `AudioFeaturePrint` plus a classifier, and shows a logistic regression classifier as the example. The session's point is that you can extract features once, save them, and fit the classifier again when new examples arrive, without repeating the extraction for the old examples. `MLSoundClassifier` remains the shorter path when you do not need that control. Its feature-extractor type includes `audioFeaturePrint(type:revision:)`.

WWDC21 session 10036 describes the same split inside the built-in sound classifier: a feature extractor, then a classifier head. Custom models can reuse that idea. The session is about Sound Analysis and Create ML. It is not a promise that two feature vectors with a small distance are the same instrument.

## What you still have to write

A feature sequence is not a ranking. If you want "find takes that sound like this one," you choose a distance, you decide whether you compare one window or a summary of the whole file, and you evaluate false neighbors on your own material. Euclidean distance and cosine similarity are ordinary math, not Create ML APIs. An index for a large library is also yours.

That search will confuse a clean guitar and a distorted guitar when the features say they are close, and it will miss a match when they are far. ShazamKit will refuse both unless the waveform fingerprints as the same recording. Use the tool that matches the question.

## In a Logic Audio Unit

Extraction walks buffers asynchronously and is part of a training or indexing pipeline. Do it when the recording is saved, or on a background copy. The render callback is the wrong place to construct a Create ML transformer. A plug-in that wants live class labels should look at [Sound Analysis](sound-analysis.md) stream analysis, still off the callback, or at [BNNS Graph](bnns-graph.md) if the model must run on the audio thread.

Create ML Components runs in your process. An Audio Unit extension's memory limit and its ability to read the user's sample folder are host and sandbox questions. The component pages do not grant a special entitlement for indexing arbitrary disks.

## Limits

- The result is features, not a similarity score and not a label.
- Window duration and overlap change the sequence. A comparison is only meaningful when both sides used the same settings and format.
- The WWDC22 composition is a training pipeline. Shipping the trained model is a Core ML or Sound Analysis problem, covered in the [custom models](custom-audio-models.md) lesson.
- No page used here says the feature print understands pitch class, key, or lyrics.

## Further study

- [AudioFeaturePrint](https://developer.apple.com/documentation/createmlcomponents/audiofeatureprint)
- [AudioReader](https://developer.apple.com/documentation/createmlcomponents/audioreader)
- [AudioConvertingTransformer](https://developer.apple.com/documentation/createmlcomponents/audioconvertingtransformer)
- [Create ML Components](https://developer.apple.com/documentation/createmlcomponents)
- [Compose advanced models with Create ML Components](https://developer.apple.com/videos/play/wwdc2022/10020/)
- [audioFeaturePrint(type:revision:)](https://developer.apple.com/documentation/createml/mlsoundclassifier/modelparameters-swift.struct/featureextractortype/audiofeatureprint(type:revision:))

## Sources

- [AudioFeaturePrint](https://developer.apple.com/documentation/createmlcomponents/audiofeatureprint)
- [AudioReader](https://developer.apple.com/documentation/createmlcomponents/audioreader)
- [AudioConvertingTransformer](https://developer.apple.com/documentation/createmlcomponents/audioconvertingtransformer)
- [Create ML Components](https://developer.apple.com/documentation/createmlcomponents)
- [Compose advanced models with Create ML Components](https://developer.apple.com/videos/play/wwdc2022/10020/)
- [MLSoundClassifier.ModelParameters.FeatureExtractorType.audioFeaturePrint(type:revision:)](https://developer.apple.com/documentation/createml/mlsoundclassifier/modelparameters-swift.struct/featureextractortype/audiofeatureprint(type:revision:))
- [Discover built-in sound classification in SoundAnalysis](https://developer.apple.com/videos/play/wwdc2021/10036/)
