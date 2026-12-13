---
title: How Do Foundation Models Search a Recording Library?
description: The on-device language model behind Apple Intelligence can summarize notes and fill a Swift type. It does not analyze the audio.
category: Apple Audio AI
tags:
  - On-Device
  - Search
  - Apple Intelligence
date: 2026-12-13
updated: 2026-12-13
course: Apple Audio AI
lesson: 6
---

The Foundation Models framework gives your app the on-device language model that powers Apple Intelligence. You use it on text you already have: a transcript, a filename, the key and tempo you stored from [Music Understanding](music-understanding.md). The framework's documented job is text generation, including structured values and tool calls. It is not a raw-audio model. Image understanding, when a session demonstrates it, is a separate input from the waveform.

Natural Language, Translation, and Core Spotlight sit beside it. They embed, translate, or index text without asking the generative model to do everything.

!!! note
    Checked on 13 December 2026 against the Foundation Models and Natural Language documentation and WWDC25 session 286. No prompt has been run against a recording library in this studio.

## The language model

`SystemLanguageModel` is available on iOS 26.0, iPadOS 26.0, Mac Catalyst 26.0, macOS 26.0, and visionOS 26.0. `LanguageModelSession` adds tvOS 27.0 and watchOS 27.0 on its own page. The model page says availability depends on whether the device and region support Apple Intelligence, and it points to Apple's Apple Intelligence page for the device list. Check `availability` before showing the feature. The documented cases include `.available`, `.unavailable(.deviceNotEligible)`, and `.unavailable(.modelNotReady)`.

`SystemLanguageModel.default` is the general model. A use case such as `.contentTagging` selects a specialized one. The page also says Apple updates the model in OS releases, and it lists three variant ranges: 26.0 through 26.3, 26.4, and 27.0. Prompts that were tuned for one variant can need another look. The context size is the `contextSize` property, in tokens. Exceeding it throws a context-window error. Supported languages are `supportedLanguages`.

A `LanguageModelSession` holds the transcript of the conversation. Instructions tell the model its role. Prompts are the request, and the session 286 guidance is that instructions should come from you, while prompts can come from the user, because the model is trained to prefer instructions. The session says that is not a complete defense against prompt injection. Do not paste an untrusted search string into the instructions.

`respond(to:)` returns text. An overload that takes a generable type returns an instance of that type. Session 286 introduces the `@Generable` and `@Guide` macros for this. `@Guide` can constrain a property, including a count. Expanding `@Generable` also produces a `PartiallyGenerated` type for streaming. Tools conform to `Tool`, are passed in when the session is created, and stay for the life of that session. The model can call them while answering. A tool's output is a `ToolOutput`. That is the documented way to let a prompt such as "minor key, under 90 beats per minute" become a query against your own database: the tool runs your search, and the model sees the tool's result. The model does not gain a hidden index of the user's recordings.

`isResponding` is true while a response is in flight. Session 286 says not to send another prompt until it finishes.

## Natural Language, without a generative call

The Natural Language framework is the older, narrower text stack.

`NLEmbedding` is what the contextual-embedding page recommends for semantic similarity. `NLContextualEmbedding`, from iOS 17 and macOS 14, produces a vector per token that depends on the surrounding words. You request its assets, then load them. The page says some models cover more than one language and some do not. It also points Create ML text classifiers at a BERT embedding feature extractor. Contextual embeddings are a poor default for "find notes that mean the same thing." The page sends that job to `NLEmbedding`.

`NLTagger`, `NLTokenizer`, and `NLLanguageRecognizer` are the tokenization, tagging, and language-identification tools. `NLModel` is a custom text classifier you train. Sentiment and named-entity tags exist as tag schemes on `NLTagger`. Use the scheme list on that type rather than assuming every scheme is present for every language.

Translation and Core Spotlight are the neighboring frameworks when a library is multilingual or needs to appear in system search. They do not analyze audio either. A transcript you already stored can be translated or indexed. The audio frameworks stay in front of that step.

## A session that fills a type

The pattern in session 286 is a generable struct, guides on the properties, and `respond` asked for that type. A recording library can define the query it actually supports, for example a key, a tempo bound, and a date range, and refuse to invent fields the model was not guided to fill. This sketch follows that pattern. It is not a copy of Apple's sample, and the property names are the app's.

```swift
import FoundationModels

@Generable
struct TakeQuery {
    @Guide(description: "Major or minor, if the person named one")
    var mode: String?
    @Guide(description: "Upper tempo bound in beats per minute, if named")
    var maximumTempo: Int?
}

let model = SystemLanguageModel.default
guard case .available = model.availability else { return }
let session = LanguageModelSession(model: model)
let response = try await session.respond(to: prompt, generating: TakeQuery.self)
```

The search itself is still your code, or a `Tool` that calls your code. Passing the sentence straight to a file system search will miss "slower than 90" unless something structured it first.

## In a Logic Audio Unit

A language-model call is a network-free but still heavy on-device task, with a context window and a session transcript. It does not belong in the render callback. A plug-in can send a prompt when the user asks for a name or a summary, then display `response.content` or the generable value.

Apple Intelligence has to be available on that Mac. The Logic Pro release notes, for the separate intelligent assistant inside Logic, require Apple silicon, macOS 27, an Apple Account, and English, plus a subscription. That assistant is Logic's feature. It is not `SystemLanguageModel` exposed to Audio Units. Your plug-in uses the framework under your own UI, on systems where `availability` is `.available`.

Do not send the samples to the language model and expect a transcription or a key. Transcribe with [SpeechAnalyzer](speech-analyzer.md). Measure the music with Music Understanding. Then, if you want a paragraph, send the text.

## Limits

- The model is unavailable on devices and in regions without Apple Intelligence, and while the model is still downloading.
- Context is finite. Long transcripts have to be cut or summarized in stages.
- Instructions are not a security boundary against prompt injection.
- `@Generable` output follows the guides you wrote. It can still be wrong. Check it before you query a library.
- Image input, mentioned in session material around the framework, is not audio input.
- Natural Language embeddings are text embeddings. They will not rank two guitar tones unless you already described them in words.

## Further study

- [Foundation Models](https://developer.apple.com/documentation/foundationmodels)
- [SystemLanguageModel](https://developer.apple.com/documentation/foundationmodels/systemlanguagemodel)
- [LanguageModelSession](https://developer.apple.com/documentation/foundationmodels/languagemodelsession)
- [Meet the Foundation Models framework](https://developer.apple.com/videos/play/wwdc2025/286/)
- [Natural Language](https://developer.apple.com/documentation/naturallanguage)
- [NLEmbedding](https://developer.apple.com/documentation/naturallanguage/nlembedding)
- [NLContextualEmbedding](https://developer.apple.com/documentation/naturallanguage/nlcontextualembedding)
- [Translation](https://developer.apple.com/documentation/translation)
- [Core Spotlight](https://developer.apple.com/documentation/corespotlight)

## Sources

- [Foundation Models](https://developer.apple.com/documentation/foundationmodels)
- [SystemLanguageModel](https://developer.apple.com/documentation/foundationmodels/systemlanguagemodel)
- [LanguageModelSession](https://developer.apple.com/documentation/foundationmodels/languagemodelsession)
- [Meet the Foundation Models framework](https://developer.apple.com/videos/play/wwdc2025/286/)
- [Natural Language](https://developer.apple.com/documentation/naturallanguage)
- [NLEmbedding](https://developer.apple.com/documentation/naturallanguage/nlembedding)
- [NLContextualEmbedding](https://developer.apple.com/documentation/naturallanguage/nlcontextualembedding)
- [NLTagger](https://developer.apple.com/documentation/naturallanguage/nltagger)
- [Translation](https://developer.apple.com/documentation/translation)
- [Core Spotlight](https://developer.apple.com/documentation/corespotlight)
- [Logic Pro for Mac release notes](https://support.apple.com/en-us/109503)
