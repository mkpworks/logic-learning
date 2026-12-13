---
title: What Is Apple's Music Understanding Framework?
description: The on-device MusicUnderstanding framework from WWDC 2026, the six analyses it returns, and how that differs from Logic Pro's Browser search.
category: Apple Audio AI
tags:
  - On-Device
  - Analysis
  - Logic Pro
date: 2026-12-13
updated: 2026-12-13
course: Apple Audio AI
lesson: 1
---

Music Understanding is a developer framework, module `MusicUnderstanding`, announced at WWDC 2026 in session 253, "Meet the Music Understanding framework." It analyzes audio you can decode and returns musical measurements. The session's presenter, Conner from Apple's Computational Music Team, describes it as on-device, private, and offline: the framework does the signal processing and model inference, and the audio stays on the device.

The name in that session is Music Understanding. It is not a rename you have to discover. Logic Pro uses the same words for a different, older product feature. That split is [below](#logic-pro-uses-the-same-words).

!!! note
    Checked on 13 December 2026 against the Music Understanding documentation, session 253, the Music Understanding Lab sample page, and the Logic Pro Browser pages linked below. This studio has not run the framework.

## What it returns

The documentation lists six analyses. `SessionResult` holds one optional property for each. The property names in the session's code listing are `key`, `rhythm`, `structure`, `pace`, `instrumentActivity`, and `loudness`. A field you did not request is nil.

| Analysis | Documented result |
| --- | --- |
| Key | Time ranges of a tonic and a mode |
| Rhythm | Beat times, bar times, and tempo in beats per minute |
| Structure | Time ranges for sections, segments, and phrases |
| Pace | An events-per-minute rate over time ranges, separate from tempo |
| Instrument activity | When vocal, drum, bass, and other activity is present, and how strong it is |
| Loudness | Integrated, momentary, and short-term loudness in LUFS, plus a peak in dB |

![Audio enters one MusicUnderstandingSession, analyze runs once, and SessionResult holds six optional fields](music-understanding/images/session-flow.svg)

*File audio and streamed buffers share one session type. A second analysis needs a new session. Original diagram.*

**Key.** `KeyResult` carries ranges. Each value is a `KeySignature` with a `tonic` and a `mode`. The session's code lists the tonic cases `aFlat`, `aSharp`, `a`, `bFlat`, `b`, `c`, `cSharp`, `d`, `dFlat`, `dSharp`, `eFlat`, `e`, `f`, `fSharp`, `g`, `gFlat`, and `gSharp`. Mode is `major` or `minor`. That is a twelve-note major or minor label. It is not a custom scale. Logic's own limits on scales outside twelve notes are in [Microtuning in Logic Pro](microtuning.md).

**Rhythm.** `RhythmResult` has `beats` and `bars` as arrays of `CMTime`, and `beatsPerMinute` as an optional `Float`. The session says the tempo stays nil until the framework has found at least two beats.

**Structure.** `StructureResult` has `sections`, `segments`, and `phrases`, each an array of `CMTimeRange`. The documentation says a section corresponds to a part such as an intro, verse, or chorus, and that a section is made of segments, which are made of phrases. The properties themselves are time ranges. They do not include the string "chorus" or "verse."

**Pace.** `PaceResult.ranges` holds `Double` values over time ranges. The documentation calls them a perceptual events-per-minute rate, independent of the fixed tempo. The session's montage example divides a pace value by 60 to get a clip duration: `let timePerClip = 60 / paceValue`. A sparse breakdown can have a high tempo and a low pace.

**Instrument activity.** `InstrumentActivityResult` maps an instrument key to time ranges and to activity samples from 0.0 to 1.0. The documented keys are `vocal`, `drum`, `bass`, and `other`. `other` is everything that is not the first three. The session's lab draws both the ranges and the activity graph.

**Loudness.** Measurements follow ITU-R BS.1770, in LUFS. `LoudnessResult` has one integrated value, arrays of momentary and short-term values, and a peak in decibels. The session says momentary and short-term values arrive every 100 milliseconds, over windows of 400 milliseconds and 3 seconds. The loudness documentation adds a streaming detail: on `loudnessResults`, each yielded result's momentary and short-term arrays contain one measurement. On the finished `SessionResult`, those arrays hold the whole piece.

Times are the two shared wrappers from the session listing. `TimedValue` pairs a `CMTime` with a value. `RangedValue` pairs a `CMTimeRange` with a value.

## Versions and devices

The documentation marks the framework, the session, the analysis types, and the result types as available on iOS 27.0, iPadOS 27.0, Mac Catalyst 27.0, macOS 27.0, tvOS 27.0, visionOS 27.0, and watchOS 27.0.

The Music Understanding Lab sample is associated with session 253. Its page says the sample builds for macOS, iOS, and iPadOS with Xcode 27.0 or later, using SwiftUI and Swift Charts. The sample page does not list tvOS or watchOS.

No page used here states an Apple-silicon requirement for the framework. Logic Pro's Browser search, described below, does require Apple silicon. Those are different requirements.

The 8 June 2026 Newsroom story about the WWDC26 keynote does not name this framework. The public introduction in the sources below is the developer session and the documentation.

## The session API

`MusicUnderstandingSession` is an actor. The documentation lists two initializers: `init(asset:) throws` for an `AVAsset`, and `init(audioProvider:)` for an async sequence whose element is `AVReadOnlyAudioPCMBuffer`. The session says the provider's `next()` returns nil when the buffers are finished, which is how an async sequence ends.

`analyze()` runs every analysis. `analyze(for:)` takes a set of `AnalysisType` values. The documented static members are `key`, `instrumentActivity`, `loudness`, `pace`, `rhythm`, and `structure`. Both methods are async, throw, and return a `SessionResult`. The documentation says each method can be called once on a session. An empty set throws. A call while analysis is already running throws. Create another session to analyze again. `cancel()` stops work in progress.

`MusicUnderstandingError` covers an empty analysis set, an invalid asset, a session already in progress, an internal failure, and an `AVAsset` whose content is protected by DRM and cannot be decoded. The protected-content case means a file you cannot decode is not an input. This lesson does not claim that Apple Music catalog tracks can be analyzed.

`loudnessResults` is an async sequence of `LoudnessResult` values delivered while analysis runs. The session shows a task group that reads that sequence while `analyze(for: [.loudness])` runs. The pasted sample in the transcript calls `group.addTask` after naming the parameter `taskGroup`, and it reads `result.momentary.value` even though `momentary` is an array. The documentation's description of streaming, one value in that array per result, is the shape to follow. This lesson does not treat the pasted sample as copy-ready.

Results are `Codable`. The session encodes a `SessionResult` with `JSONEncoder`.

## A file analysis, as the documentation and the session describe it

The session builds an asset from a SwiftUI `fileImporter` URL and sets precise duration and timing. The documentation lists the asset initializer as `init(asset:) throws`. The session's listing writes `try await` on that same initializer. The calls below follow the documented signature, and use the targeted analyze from the `analyze(for:)` page.

```swift
import AVFoundation
import MusicUnderstanding

let asset = AVURLAsset(
    url: url,
    options: [AVURLAssetPreferPreciseDurationAndTimingKey: true]
)
let session = try MusicUnderstandingSession(asset: asset)
let result = try await session.analyze(for: [.rhythm, .structure, .pace])
```

`result.rhythm`, `result.structure`, and `result.pace` are the fields that request asks for. The other three are nil. The lab's video tile, described in the session, uses section ranges and the pace inside each section to decide how many clips fit. That is an application of the numbers, not an extra API.

Final Cut Pro is the Apple app the session credits. Beat detection uses rhythm and structure to show a beat grid. The iPad montage uses rhythm, pace, and structure to place clips. The session does not mention Logic Pro.

## Logic Pro uses the same words

Logic Pro's Browser has a feature the user guide titles "Search using music understanding." You type a phrase, choose "Sounds like," and Logic returns up to 1,000 sounds by relevance. Find Similar takes a result, or a region dropped on the search field. The guide says this search is unavailable for plug-in presets and requires a Mac with Apple silicon.

The Logic Pro for Mac release notes published 8 December 2026, for version 13.0.1, describe the unified Browser as having "music understanding, built on Apple Intelligence," and say that loops or one-shots you add are analyzed with music understanding. The 13 January 2026 Newsroom story describes Music Understanding search in Logic Pro for iPad's Sound Browser. The 27 October 2026 story calls the Mac Browser's music understanding "an on-device audio analysis tool" that analyzes, classifies, and tags sounds you add.

None of those Logic pages name `MusicUnderstanding`, `MusicUnderstandingSession`, or session 253. The framework's session names Final Cut Pro. This lesson does not say that the Browser is implemented with the developer framework. A plug-in also cannot call the Browser's index. If you want the six measurements inside your own app, you call the framework on audio you can decode, on a system where the framework exists.

## In a Logic Audio Unit

`analyze()` is async and throws, and it reads an asset or a buffer sequence. That belongs on ordinary work, after you have a file URL or a copy of the samples. Apple's custom-effect guidance says the render callback must not allocate, take locks, do file I/O, or use the Swift or Objective-C runtimes. Starting a session from that callback fights every one of those rules.

A protected asset fails at initialization. An empty analysis set fails at `analyze(for:)`. Plan on one finished result per session, then a new session if the recording continues.

## Limits

- One `analyze` or `analyze(for:)` call per session.
- Structure ranges are not labeled chorus, verse, intro, or bridge.
- Instrument activity has four keys, not a full orchestra list.
- Key is major or minor with a chromatic tonic, not a microtonal scale.
- Tempo is nil until two beats exist.
- DRM-protected assets that cannot be decoded are refused.
- The framework documentation used here does not list a chip requirement. The Logic Browser feature does.
- Apple has not published a Logic Pro API that returns a `SessionResult`.

## Further study

- [Music Understanding](https://developer.apple.com/documentation/musicunderstanding)
- [MusicUnderstandingSession](https://developer.apple.com/documentation/musicunderstanding/musicunderstandingsession)
- [analyze()](https://developer.apple.com/documentation/musicunderstanding/musicunderstandingsession/analyze())
- [analyze(for:)](https://developer.apple.com/documentation/musicunderstanding/musicunderstandingsession/analyze(for:))
- [SessionResult](https://developer.apple.com/documentation/musicunderstanding/musicunderstandingsession/sessionresult)
- [AnalysisType](https://developer.apple.com/documentation/musicunderstanding/analysistype)
- [Creating visuals with Music Understanding analysis results](https://developer.apple.com/documentation/musicunderstanding/create-visuals-using-musicunderstanding-analysis-results)
- [Meet the Music Understanding framework](https://developer.apple.com/videos/play/wwdc2026/253/)

The next lesson, [Sound Analysis](sound-analysis.md), is the one that returns labels such as laughter or a musical instrument, rather than key and tempo.

## Sources

- [Music Understanding](https://developer.apple.com/documentation/musicunderstanding)
- [MusicUnderstandingSession](https://developer.apple.com/documentation/musicunderstanding/musicunderstandingsession)
- [analyze()](https://developer.apple.com/documentation/musicunderstanding/musicunderstandingsession/analyze())
- [analyze(for:)](https://developer.apple.com/documentation/musicunderstanding/musicunderstandingsession/analyze(for:))
- [SessionResult](https://developer.apple.com/documentation/musicunderstanding/musicunderstandingsession/sessionresult)
- [AnalysisType](https://developer.apple.com/documentation/musicunderstanding/analysistype)
- [MusicUnderstandingError](https://developer.apple.com/documentation/musicunderstanding/musicunderstandingerror)
- [RhythmResult](https://developer.apple.com/documentation/musicunderstanding/rhythmresult)
- [StructureResult](https://developer.apple.com/documentation/musicunderstanding/structureresult)
- [PaceResult](https://developer.apple.com/documentation/musicunderstanding/paceresult)
- [LoudnessResult](https://developer.apple.com/documentation/musicunderstanding/loudnessresult)
- [InstrumentActivityResult](https://developer.apple.com/documentation/musicunderstanding/instrumentactivityresult)
- [InstrumentActivityResult.Instrument](https://developer.apple.com/documentation/musicunderstanding/instrumentactivityresult/instrument)
- [Creating visuals with Music Understanding analysis results](https://developer.apple.com/documentation/musicunderstanding/create-visuals-using-musicunderstanding-analysis-results)
- [Meet the Music Understanding framework](https://developer.apple.com/videos/play/wwdc2026/253/)
- [WWDC26: Apple unveils next generation of Apple Intelligence, Siri AI, and more](https://www.apple.com/newsroom/2026/06/apple-unveils-next-generation-of-apple-intelligence-siri-ai-and-more/)
- [Search for sounds in the Browser](https://support.apple.com/guide/logicpro/search-for-sounds-in-the-browser-lgcp2f2c0c15/mac)
- [Logic Pro for Mac release notes](https://support.apple.com/en-us/109503)
- [Introducing Apple Creator Studio](https://www.apple.com/newsroom/2026/01/introducing-apple-creator-studio-an-inspiring-collection-of-creative-apps/)
- [Apple Creator Studio adds powerful new AI features](https://www.apple.com/newsroom/2026/10/apple-creator-studio-adds-powerful-new-ai-features-and-even-more-creative-tools/)
