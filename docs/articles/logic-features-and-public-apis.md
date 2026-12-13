---
title: Which Logic Features Are Not a Public API?
description: Stem Splitter, the Browser's music-understanding search, and Logic's assistant are product features. Apple has not documented them as frameworks a plug-in can call.
category: Apple Audio AI
tags:
  - Logic Pro
  - On-Device
  - Audio Unit
date: 2026-12-13
updated: 2026-12-13
course: Apple Audio AI
lesson: 12
---

A feature inside Logic Pro or Final Cut Pro is evidence that Apple has a model or a heuristic. It is not evidence that the model is in the SDK. This lesson lists the product behaviors the current Logic notes and Newsroom stories actually describe, and the public framework that is the closest documented substitute. Where there is no substitute, the honest plan is a model you train.

!!! note
    Checked on 13 December 2026 against the Logic Pro for Mac 13.0.1 release notes, the Browser user guide, two Creator Studio Newsroom stories, and WWDC26 session 253. None of these product features have been called from a plug-in here, because no such call is documented.

## The Browser's music understanding

The user guide's section "Search using music understanding" describes natural-language search. You type a phrase, choose "Sounds like," and get up to 1,000 results ordered by relevance. Find Similar uses a selected sound or a region. The guide says both are unavailable for plug-in presets and require Apple silicon.

The 8 December 2026 release notes, for Logic Pro for Mac 13.0.1, call this "music understanding, built on Apple Intelligence." Loops and one-shots you add are analyzed so later searches can find them. Locations you add are analyzed for tempo, key, and tags. The January 2026 Newsroom story describes the same search on Logic Pro for iPad. The October 2026 story describes the Mac Browser as an on-device analysis tool that classifies and tags sounds you add.

That is a Logic feature. The developer framework [Music Understanding](music-understanding.md) is a different document set. Session 253 says Final Cut Pro uses the framework for beat detection and for the iPad montage. It does not say Logic's Browser calls `MusicUnderstandingSession`. The January 2026 story, written before that session, says Final Cut's Beat Detection uses "an AI model from Logic Pro." Those two sentences are both from Apple, six months apart, and this lesson does not merge them into one architecture.

A plug-in cannot send a query to the Browser. If your app needs key, tempo, and loudness for files the user opened, call the framework on systems that have it. If you need Logic's natural-language library search, the user is in Logic's Browser, on Apple silicon.

## Stem Splitter

The same release notes describe Stem Splitter as a Logic feature, including drum presets that split a kit into kick, snare, hi-hat, toms, cymbals, and other pieces. No Stem Splitter type appears in the Music Understanding, Sound Analysis, Core ML, or Core AI pages used for this course.

The public route to something like it is a separation model you convert and run, with the latency and the licensing of that model. [BNNS Graph](bnns-graph.md) is how a small enough network can run on the CPU in real time. A full stem split of a song is often too heavy for a live callback even when the runtime allows it. Measure the model. Do not cite Stem Splitter as the implementation.

## Logic's assistant

The 13.0.1 notes describe an intelligent assistant that can answer questions and set up tracks. The footnote requires an Apple Creator Studio subscription, Apple silicon, macOS 27 or later, an Apple Account, and English, and it mentions usage limits. Projects and prompts are not used to train models, according to those notes.

That assistant is not `LanguageModelSession` handed to an Audio Unit. An app that wants its own on-device language model uses [Foundation Models](foundation-models-and-search.md), checks `SystemLanguageModel` availability, and lives with that framework's rules. Logic's subscription, language, and UI are Logic's.

## Final Cut, briefly

Session 253 is the citation for Final Cut Pro calling the Music Understanding framework. The January Newsroom story is the citation for Beat Detection as a product feature that shows beats, bars, and song parts. Use the session when you are writing an app that needs the six analyses. Use the product story when you are explaining what Final Cut's timeline does. They are not a Logic API.

## Features this course did not verify as APIs

Study lists often add Flex Pitch, Flex Time, Smart Tempo, Mastering Assistant, Session Players, Chord ID, Apple Music Sing, and Personal Voice, and then name a public framework beside each one. This course did not find an SDK entry point for those product names in the pages it checked, so it does not assign them a framework. Smart Tempo in particular is not documented as a wrapper around `MusicUnderstandingSession`. Chord ID and Synth Player appear as product features in the January 2026 Creator Studio story. They are not types in the frameworks above.

MusicKit is a public framework for Apple Music catalog and playback. It is not ShazamKit and not Music Understanding. Core MIDI, AVFoundation, Vision, and App Intents are public and ordinary. They belong in an app that talks to hardware, reads video, or handles a shortcut. They do not analyze harmony because you imported them.

## In a Logic Audio Unit

Assume the plug-in sees buffers, parameters, MIDI, and the view controller Logic asks for. Assume it does not see the arrange page's Stem Splitter, the Browser index, the assistant transcript, or the chord track. Hosting Audio Units is documented. Sharing those features is not.

When a design needs a capability Logic already has, write down the public API that actually returns it, or write down that you will train a model. The rest of this course is that list.

## Further study

- [Search for sounds in the Browser](https://support.apple.com/guide/logicpro/search-for-sounds-in-the-browser-lgcp2f2c0c15/mac)
- [Logic Pro for Mac release notes](https://support.apple.com/en-us/109503)
- [Meet the Music Understanding framework](https://developer.apple.com/videos/play/wwdc2026/253/)
- [Work with Audio Units in Logic Pro for Mac](https://support.apple.com/guide/logicpro/work-with-audio-units-in-logic-pro-for-mac-lgcp22a0dab0/mac)
- [MusicKit](https://developer.apple.com/documentation/musickit)

## Sources

- [Search for sounds in the Browser](https://support.apple.com/guide/logicpro/search-for-sounds-in-the-browser-lgcp2f2c0c15/mac)
- [Logic Pro for Mac release notes](https://support.apple.com/en-us/109503)
- [Introducing Apple Creator Studio](https://www.apple.com/newsroom/2026/01/introducing-apple-creator-studio-an-inspiring-collection-of-creative-apps/)
- [Apple Creator Studio adds powerful new AI features](https://www.apple.com/newsroom/2026/10/apple-creator-studio-adds-powerful-new-ai-features-and-even-more-creative-tools/)
- [WWDC26: Apple unveils next generation of Apple Intelligence, Siri AI, and more](https://www.apple.com/newsroom/2026/06/apple-unveils-next-generation-of-apple-intelligence-siri-ai-and-more/)
- [Meet the Music Understanding framework](https://developer.apple.com/videos/play/wwdc2026/253/)
- [Work with Audio Units in Logic Pro for Mac](https://support.apple.com/guide/logicpro/work-with-audio-units-in-logic-pro-for-mac-lgcp22a0dab0/mac)
- [MusicKit](https://developer.apple.com/documentation/musickit)
- [Core MIDI](https://developer.apple.com/documentation/coremidi)
- [AVFoundation](https://developer.apple.com/documentation/avfoundation)
- [Vision](https://developer.apple.com/documentation/vision)
- [App Intents](https://developer.apple.com/documentation/appintents)
