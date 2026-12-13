---
title: How Does SpeechAnalyzer Transcribe Audio?
description: The Speech framework's on-device SpeechAnalyzer, SpeechTranscriber, asset downloads, and the speech detector that can gate transcription.
category: Apple Audio AI
tags:
  - On-Device
  - Speech
  - Logic Pro
date: 2026-12-13
updated: 2026-12-13
course: Apple Audio AI
lesson: 4
---

`SpeechAnalyzer` is the Speech framework's session object for modular, asynchronous speech analysis. Apple introduced this API at WWDC 2025, in session 277, "Bring advanced speech-to-text to your app with SpeechAnalyzer." It is not a WWDC 2026 framework. The usual module is `SpeechTranscriber`, a general-purpose speech-to-text engine. You install its language assets, feed audio as an async sequence, and read results as another async sequence.

Spoken notes in a recording session are a transcription problem. Musical key and tempo are not. Send the music to [Music Understanding](music-understanding.md), and the words to this API.

!!! note
    Checked on 13 December 2026 against the SpeechAnalyzer and SpeechTranscriber documentation and WWDC25 session 277. No recording has been transcribed with it in this studio.

## What the session does

The documentation assigns roles this way. The analyzer holds modules, accepts one input sequence at a time, and controls the session. Each module describes the audio it can accept and publishes its own results. Input, results, and session control are separate tasks. Results use the audio timeline, down to a sample, so a phrase can be stored against the moment it was spoken.

`SpeechTranscriber` is available on iOS 26.0, iPadOS 26.0, Mac Catalyst 26.0, macOS 26.0, tvOS 26.0, and visionOS 26.0. The class page does not list watchOS. Session 277 says the new model is available for all platforms except watchOS, with hardware requirements, and that `isAvailable` and `supportedLocales` report whether this device can run it. If it cannot, the documentation says to consider `DictationTranscriber` instead. This lesson does not list a chip matrix, because the pages used here do not publish one. Check `isAvailable`.

Assets are managed by `AssetInventory`. They are models Apple downloads and keeps, shared with other apps, and updated by the system. The documentation says your app does not handle the asset files. You configure modules, ask `assetInstallationRequest(supporting:)` for what those modules need, and call `downloadAndInstall()` if a request comes back. There is a limit to how many locale reservations an app can hold.

Session 277 describes an optional volatile mode: early text that later results replace, then one finalized result for that range. The default path delivers finalized results only. The session also says the model was built for long-form and conversational audio, including speakers who are not close to the microphone, and for live transcription. Those are the session's claims about the model, not extra API names.

`SpeechDetector` is a voice-activity module on the same OS versions as the transcriber. The documentation says it only works together with a `SpeechTranscriber` or a `DictationTranscriber`. Its job is to avoid spending the transcriber on silence. `SpeechDetector.SensitivityLevel.medium` is what the page recommends as a start. The page also says a detector that drops real speech trades accuracy for power, so leaving it on for every recording is a product choice.

Helper types named on the analyzer page are `AssetInputSequenceProvider` and `CaptureInputSequenceProvider` for file and capture input, and `AnalyzerInputConverter` for turning buffers into analyzer input. `SpeechAnalyzer.bestAvailableAudioFormat(compatibleWith:)` picks a format the modules accept.

## Custom words were not found on SpeechTranscriber

The older `SFSpeechRecognizer` API documents custom language data through `SFSpeechLanguageModel` and related types. The `SpeechTranscriber` page used here lists presets, transcription options, reporting options, and result attribute options. It does not list a custom musical vocabulary. This lesson does not claim that "dotted eighth" or a product name can be added to the new transcriber. Read the option enums before assuming a per-word confidence value either. The page confirms that those option sets exist. It does not, in the overview fetched for this lesson, name a confidence property.

## The documentation's setup, shortened

The analyzer page's example is the source of this sequence. The audio-pump loop is omitted. The page fills it with a buffer source and `AnalyzerInputConverter`.

```swift
import Speech

guard let locale = SpeechTranscriber.supportedLocale(equivalentTo: Locale.current) else {
    return
}
let transcriber = SpeechTranscriber(locale: locale, preset: .transcription)
if let request = try await AssetInventory.assetInstallationRequest(supporting: [transcriber]) {
    try await request.downloadAndInstall()
}
let analyzer = SpeechAnalyzer(modules: [transcriber])
```

Results arrive on `transcriber.results`. Each result's `text` is an `AttributedString`. The documentation finishes the session with `finalizeAndFinish(through:)` at the last sample time, or `cancelAndFinishNow()` if there was no audio.

To gate silence, the detector page constructs `SpeechDetector()` and passes `[speechDetector, transcriber]` as the modules. The important note on that page is that the detector does nothing useful alone.

## In a Logic Audio Unit

Transcription is a long task with asset downloads and async sequences. The render callback cannot download a model, allocate, or call Swift. Record or copy the spoken audio, run the analyzer off the callback, and store the attributed text with the sample times from the results.

An Audio Unit's sandbox and the host's file access decide whether a recording URL is readable. The Speech pages used here do not add a special plug-in entitlement. Microphone capture, if the plug-in records rather than receiving buffers from the host, needs the usage description the capture API requires.

A rehearsal tape that is mostly guitar will produce poor or empty text. Run [Sound Analysis](sound-analysis.md) or the speech detector if you need to know whether anyone talked. Do not send the guitar stem to the transcriber and expect musical notation.

## Limits

- One input sequence at a time on an analyzer.
- Language coverage is `supportedLocales` and `installedLocales`, not every language on the device.
- Assets download and occupy a reservation. They are not bundled inside your plug-in.
- watchOS is outside the transcriber's documented availability.
- Custom vocabulary on the new transcriber was not in the pages checked. The older speech recognizer is the API that documents custom language models.
- Volatile results are optional and are replaced. Store the finalized text if the note has to stay put.

## Further study

- [Speech framework](https://developer.apple.com/documentation/speech)
- [SpeechAnalyzer](https://developer.apple.com/documentation/speech/speechanalyzer)
- [SpeechTranscriber](https://developer.apple.com/documentation/speech/speechtranscriber)
- [SpeechDetector](https://developer.apple.com/documentation/speech/speechdetector)
- [AssetInventory](https://developer.apple.com/documentation/speech/assetinventory)
- [Bring advanced speech-to-text to your app with SpeechAnalyzer](https://developer.apple.com/videos/play/wwdc2025/277/)
- [Recognizing speech in live audio](https://developer.apple.com/documentation/speech/recognizing-speech-in-live-audio)
- [SFSpeechLanguageModel](https://developer.apple.com/documentation/speech/sfspeechlanguagemodel)

## Sources

- [Speech framework](https://developer.apple.com/documentation/speech)
- [SpeechAnalyzer](https://developer.apple.com/documentation/speech/speechanalyzer)
- [SpeechTranscriber](https://developer.apple.com/documentation/speech/speechtranscriber)
- [DictationTranscriber](https://developer.apple.com/documentation/speech/dictationtranscriber)
- [SpeechDetector](https://developer.apple.com/documentation/speech/speechdetector)
- [AssetInventory](https://developer.apple.com/documentation/speech/assetinventory)
- [SFSpeechRecognizer](https://developer.apple.com/documentation/speech/sfspeechrecognizer)
- [Bring advanced speech-to-text to your app with SpeechAnalyzer](https://developer.apple.com/videos/play/wwdc2025/277/)
- [Recognizing speech in live audio](https://developer.apple.com/documentation/speech/recognizing-speech-in-live-audio)
- [SFSpeechLanguageModel](https://developer.apple.com/documentation/speech/sfspeechlanguagemodel)
- [Creating custom audio effects](https://developer.apple.com/documentation/avfaudio/creating-custom-audio-effects)
