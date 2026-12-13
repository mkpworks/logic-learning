---
title: How Does ShazamKit Match a Recording?
description: Catalog matches and custom signature catalogs, including the match time inside a reference recording, and why a similar performance does not match.
category: Apple Audio AI
tags:
  - On-Device
  - Analysis
  - Audio Unit
date: 2026-12-13
updated: 2026-12-13
course: Apple Audio AI
lesson: 3
---

ShazamKit matches audio against signatures. A signature is a fingerprint of a particular recording. A match says this excerpt lines up with a reference you, or Apple's catalog, already stored. It does not say that two different guitar solos are the same melody. For "sounds like," see [audio feature prints](audio-feature-print.md) and Logic's Browser, which is a separate feature described in [Music Understanding](music-understanding.md).

!!! note
    Checked on 13 December 2026 against the ShazamKit documentation and WWDC23 session 10051. No custom catalog has been matched in this studio.

## Two sessions

`SHSession` accepts audio buffers or signatures you generate. `SHManagedSession`, available from iOS 17 and macOS 14 on the pages below, records and builds the signature itself. The managed-session overview lists two consequences: it performs the recording and the signature generation, and it will not accept audio or signatures it did not generate. If you already have a file or a signature in memory, use `SHSession`.

WWDC23 session 10051 says the managed session needs microphone permission, and that you put the microphone usage description in the app's Info.plist so the system can show it. The session also shows `prepare()`, which preallocates resources and starts pre-recording so a later match returns sooner, and a `state` that moves among idle, prerecording, and matching.

Catalog search against Shazam's music catalog is not a purely local operation. The managed-session page says matching songs in Shazam requires enabling ShazamKit for an App ID. A custom catalog is the path that stays with signatures and metadata you created.

## A custom catalog

`SHCustomCatalog` stores reference signatures and the `SHMediaItem` metadata you attach. `addReferenceSignature(_:representing:)` adds one signature and its items. `write(to:)` saves the catalog. `add(from:)` loads a saved one. There is also a data representation, so the catalog can be embedded rather than only written as a file.

A match comes back as an `SHMatch` whose media items are `SHMatchedMediaItem` values. Two documented times, in seconds, place the query inside the reference:

- `matchOffset` is the timecode in the reference that matches the start of the query.
- `predictedCurrentMatchOffset` is the timecode that matches the query's current playback position.

That is how an excerpt can point at a moment inside a longer take you indexed earlier. The metadata on the media item is whatever you stored: a take name, a project, a note. The framework does not invent musical tags.

`SHCustomCatalog` on its page is available from iOS 15, iPadOS 15, Mac Catalyst 15, macOS 12, tvOS 15, visionOS 1, and watchOS 8. The managed session's availability starts later, as listed above.

## A managed catalog match, from the documentation

```swift
import ShazamKit

let session = SHManagedSession()
let result = await session.result()
switch result {
case .match(let match):
    let item = match.mediaItems.first
    let start = item?.matchOffset
case .noMatch(let signature):
    _ = signature
case .error(let error, let signature):
    _ = (error, signature)
}
```

The documentation shows this shape for the Shazam catalog. A custom catalog uses the managed-session initializer that takes that catalog, or an `SHSession` when you already hold the audio. The no-match and error cases both hand back a signature in the documented switch.

## In a Logic Audio Unit

Generating a signature from a live input, or letting `SHManagedSession` record, is capture and matching work. It does not belong in the render callback. The custom-effect sample's real-time rules still apply: no allocation, locks, file I/O, or Swift and Objective-C calls while rendering.

A plug-in that only processes the host's buffers should use `SHSession` with those buffers, on a copy, off the callback. `SHManagedSession` will not take a signature you computed elsewhere, and it expects to own the recording. An Audio Unit extension also may not be the process that holds microphone permission. Test the host you care about. This lesson has not.

Catalog matching needs the App ID enablement the documentation points to. A custom catalog of your own takes does not use that catalog, and it still only matches audio that fingerprints as the same recording.

## Limits

- A similar performance of the same song is a different recording. Expect no match.
- Noisy audio can still match when the signature survives, but the documentation used here does not publish a noise threshold.
- Managed session will not match an arbitrary signature you loaded.
- Shazam catalog matching depends on Apple's service and on App ID enablement. Custom-catalog matching uses the signatures you stored.
- The frequency-difference property that appears beside the offsets on the matched-item page was not needed for this lesson and is easy to misread from the rendered name, so it is omitted here.

## Further study

- [ShazamKit](https://developer.apple.com/documentation/shazamkit)
- [SHManagedSession](https://developer.apple.com/documentation/shazamkit/shmanagedsession)
- [SHCustomCatalog](https://developer.apple.com/documentation/shazamkit/shcustomcatalog)
- [predictedCurrentMatchOffset](https://developer.apple.com/documentation/shazamkit/shmatchedmediaitem/predictedcurrentmatchoffset)
- [Create a great ShazamKit experience](https://developer.apple.com/videos/play/wwdc2023/10051/)

## Sources

- [ShazamKit](https://developer.apple.com/documentation/shazamkit)
- [SHSession](https://developer.apple.com/documentation/shazamkit/shsession)
- [SHManagedSession](https://developer.apple.com/documentation/shazamkit/shmanagedsession)
- [SHCustomCatalog](https://developer.apple.com/documentation/shazamkit/shcustomcatalog)
- [SHMatchedMediaItem](https://developer.apple.com/documentation/shazamkit/shmatchedmediaitem)
- [matchOffset](https://developer.apple.com/documentation/shazamkit/shmatchedmediaitem/matchoffset)
- [predictedCurrentMatchOffset](https://developer.apple.com/documentation/shazamkit/shmatchedmediaitem/predictedcurrentmatchoffset)
- [Create a great ShazamKit experience](https://developer.apple.com/videos/play/wwdc2023/10051/)
- [Creating custom audio effects](https://developer.apple.com/documentation/avfaudio/creating-custom-audio-effects)
