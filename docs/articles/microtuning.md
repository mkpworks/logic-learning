---
title: Microtuning in Logic Pro
description: What Logic's project tuning can and cannot do, and how to load a quarter-tone or Partch scale into an instrument that actually reads it.
category: Logic Pro
tags:
  - Tuning
  - Microtonality
  - Scala
  - Software Instruments
date: 2026-12-12
updated: 2026-12-12
---

Logic can retune the twelve notes of an octave. It cannot, by itself, hold a scale that has twenty-four or forty-three notes in that octave. Quarter tones and Harry Partch's 43-tone scale need an instrument, or a tuning plug-in, that reads a scale file and maps those extra pitches onto MIDI keys.

The project tuning page is still the right place for a global concert pitch, a historic twelve-note temperament, a few cents of stretch, or Hermode's moving just thirds and fifths. For anything that does not fit in twelve pitch classes, leave that table on equal temperament and tune the instrument instead.

!!! note
    Checked on 12 December 2026 against Apple's Logic Pro User Guide for Mac, the Logic Pro for Mac release notes, and the instrument manuals named below. The notes published 8 December 2026 list Logic Pro for Mac 13.0.1 as the current version and still refer to User Tuning. Nothing here has been loaded or played in this studio.

## What Logic's tuning page can do

Choose File > Project Settings > Tuning. Apple describes these settings as the real-time tuning system used with the included software instruments.

**Concert pitch.** The Tune slider sets the global pitch of all software instruments. The default is A at 440 Hz. The steps are cents, and a cent is one hundredth of a semitone. This slider moves every included software instrument together. It does not put one of them a quarter tone away from another.

**A twelve-note table.** Software Instrument Tuning Table has three modes.

- Equal Tempered is the ordinary scale. Apple's wording is that this turns any other tuning off.
- Fixed offers historic tuning scales and a root key from C to B. The page describes these as scaled tunings with a key character, suited to Baroque and medieval music, not as scales with more than twelve notes. It does not list the menu entries in the text, so this article does not invent them.
- User is twelve boxes, one per semitone. Drag or type a cent offset in each box. The root box is dimmed and stays at zero. Reset returns every box to 0.000. Export writes the table into the Music > Audio Music Apps > Tuning Tables folder, and that file then shows up in the Type menu under User.

Copy to User copies the selected fixed table into those twelve boxes, which is the way to start from a historic scale and then nudge it.

Stretch Upper and Stretch Lower pull the top and bottom of the range away from equal temperament. Zero is no stretch. This is piano-style stretch, not a new scale.

![Twelve user-tuning slots compared with the twenty-four pitches of quarter-tone equal temperament and the forty-three pitches of Partch's scale](microtuning/images/twelve-slots.svg)

*The user table has one offset per semitone. Quarter tones and Partch's scale need more pitches than that. Original diagram.*

**Hermode tuning** is a different thing. It keeps the twelve keys and moves individual notes while you play, so thirds and fifths can be closer to just ratios. Apple says it can use up to fifty finely graded frequencies per note and still stay inside a twelve-note octave. It is dynamic: the same key is not always the same pitch, because the chord changes. The modes are Classic (pure fifths and thirds), Pop/Jazz (fifths, thirds, and sevenths; Apple says to keep Depth at 90% or 100%), and Baroque (purer near a tonal center, less pure farther away). Depth runs from 0% to 100%.

When Hermode is on, each software-instrument track gets an HMT menu in the Track inspector:

- Off: the track is neither analyzed nor retuned.
- Analyze: the track's notes inform the analysis, but its plug-ins are not retuned.
- Apply: the plug-ins are retuned, but the track's notes are not part of the analysis.
- Analyze & Apply: both.

Apple does not publish a list of which included instruments follow the tuning table and which ignore it. The table is described as the system for the included software instruments. The Tune slider is described as global for all software instruments. Hermode information is sent to plug-ins on the track when the track menu says Apply. That is the whole compatibility statement in the pages checked. Pitch Correction can follow the same project tuning if its Global Tuning button is on. That corrects audio. It does not add pitches to a keyboard.

Logic Pro for iPad's tuning page, as published, offers equal temperament and Hermode only. It does not show the Mac user's twelve cent boxes or the fixed historic scales. This article is about Logic Pro for Mac.

## Importing a tuning file

The tuning page documents an export of Logic's own twelve-note table. It does not document opening a Scala scale (`.scl`), a Scala keyboard map (`.kbm`), or an AnaMark TUN file (`.tun`). There is no import button next to Export.

A `.scl` file, in the format published by the Huygens-Fokker Foundation, is a text file: a description, a count of notes, then one pitch per line as a ratio or as cents. The unison, 1/1 or 0 cents, is implied and is not in the file. A `.kbm` file is separate. It says which scale degree each MIDI key plays, which key is the center, and what frequency that reference key has. Without a keyboard map, an instrument is free to lay the scale out however it likes, and the Scala format note says that this limits what you can play.

The practical import path is an Audio Unit that reads those files. Logic uses Audio Units the same way it uses its own plug-ins. The project tuning table does not become a Scala file, and a Scala file does not become the project tuning table.

## Instruments that can actually play these scales

| Instrument | What it reads | In Logic |
| --- | --- | --- |
| Included software instruments | Project tuning table and, when Hermode is applied, HMT. Twelve pitch classes. | Already in Logic |
| Surge XT 1.3.4 | `.scl` and `.kbm`, an internal tuning editor, and MTS-ESP as client or source | macOS build includes an Audio Unit |
| MTS-ESP Mini 1.13 | `.scl`, `.kbm`, and `.tun`, and it retunes other MTS-ESP clients | Mac build includes an Audio Unit. The changelog records Logic-specific fixes |
| Vital | `.tun`, `.scl`, and `.kbd` | The author, on Vital's forum, says to load it in Logic as an Audio Unit. The product page itself does not say "Audio Unit" |
| u-he Zebra 2 | `.tun` files, and MTS-ESP. Its own `.tun` table overrides MTS-ESP | The manual's save options include Audio Units |
| u-he Zebra 3 | `.tun` files, and MTS-ESP, with the same override | Documented in the Zebra 3 guide. This check did not find an Audio Unit sentence in that guide |
| Pianoteq | Audio Units, on Modartt's product page | Scala loading is described on Modartt's forum, including a staff note, not in a manual section retrieved for this article |
| Absynth 6 | Import Tuning File from its Tuning folder, and MTS-ESP | Native Instruments documents VST3, Audio Units, and AAX |

A few names that often come up did not survive this check. No official Native Instruments page found here documents Scala or MTS-ESP inside Kontakt. A community script is not the same thing as a documented feature, so Kontakt is not treated as a compatible sampler below. Apple does not say that a third-party Audio Unit follows the project tuning table. Assume it does not, unless that instrument's own manual says it reads the host tuning.

**Surge XT.** The macOS installer includes an Audio Unit. The Tune menu loads a `.scl` file and a `.kbm` file, or you can drop the files on the window. One instance can also be the MTS-ESP source, so other MTS-ESP instruments follow it. Only one MTS-ESP source is allowed at a time. "Apply tuning at MIDI input" is the default: pitch bend stays in 12-tone cents. "Apply tuning after modulation" bends in scale steps instead. That choice is stored with the Surge patch.

**MTS-ESP Mini.** OddSound's free plug-in loads `.scl`, `.kbm`, or `.tun` and retunes every connected MTS-ESP client from one place. It also loads MIDI Tuning Standard SysEx. The Mac requirements list AU hosts. MIDI Tuning Standard, in the MIDI Association's description, is the SysEx way to share a microtuning and to change it while playing. Scale/octave tuning repeats one octave of offsets. A bulk dump can give each key its own frequency. Logic's user table is the first kind of idea, limited to twelve notes. It is not an MTS file.

**Vital.** The product page says it loads `.tun`, `.scl`, and `.kbd` so you can play microtonally. Matt Tytel, on the Vital forum, says that in Logic you load it as an Audio Unit, under AU Instruments. The product page does not spell out the menu. A forum reply says Advanced, then Tuning.

**u-he.** Zebra 2 and Zebra 3 read `.tun` tables from a Tunefiles folder and follow MTS-ESP unless their own table is switched on. Zebra 2's manual refers to Audio Units when it describes preset formats.

**Pianoteq.** Modartt's product page says Pianoteq runs in Audio Units hosts. On Modartt's forum, staff and the developer have described loading Scala files, including drag and drop, and later posts describe Temperament > Scala file and a separate keyboard-mapping load. That is forum documentation, not a section of the Pianoteq 9 manual opened for this article. Forum posts also say the import is a Standard or Pro feature, not Stage. Treat that limit as reported, not as a manual quote.

**Absynth 6.** The Assign page has Import Tuning File. Files have to sit in the Tuning folder inside the Absynth user folder. The same page says Absynth supports MTS-ESP. The installation page lists Audio Units. The manual does not say the imported file is specifically `.scl`.

## Quarter tones

A quarter tone, in the equal 24-tone system, is 50 cents. The Huygens-Fokker Foundation describes that system as the octave split into twenty-four equal intervals. The ordinary semitone is 100 cents, so the new pitches sit halfway between the twelve keys.

Logic's user table cannot store them as extra keys. You can type offsets for C, C#, D, and the rest, and those offsets repeat every octave. You still have twelve MIDI notes per octave. Detuning C# by 50 cents moves the black key. It does not create a key between C and C#.

Three documented ways to get the missing pitches, and what each costs:

**A 24-note scale file, mapped one step per key.** Write, or take from the Scala archive, a `.scl` whose pitches are 50 cents apart, up to the octave. The format's example is a twelve-note meantone: the count is 12, and the last line is the octave. A 24-tone equal file is the same shape with 24 lines, from 50 cents through 1200 cents (or `2/1`). Pair it with a `.kbm` whose map size is 24, so each next key is the next quarter tone. One musical octave then occupies twenty-four keys, which is two octaves of a normal keyboard. You give up the usual "twelve keys is an octave" feel. You gain every quarter tone, on an instrument that reads both files. Surge XT and MTS-ESP Mini document `.scl` and `.kbm`. Vital documents `.scl` and `.kbd`.

**MTS-ESP as the single source.** Load the same files in MTS-ESP Mini, or turn on "Act as MTS-ESP source" in one Surge XT. Clients follow. You do not load the file into each instrument. Surge's manual notes the limit: clients do not retune sample-accurately, and you can choose whether held notes glide to a new tuning or wait for the next note-on. OddSound's own description is that plug-ins which speak MTS-ESP need no extra setup once a master is in the session.

**Per-note pitch bend, which is MPE, not a scale.** Logic can put each note on its own MIDI channel so a pitch bend moves one note and leaves the others. The instruments that support MIDI Mono mode are Alchemy, EFM1, ES2, Quick Sampler, Retro Synth, Sampler, Sculpture, and Vintage Clav. Open the plug-in, show the extended parameters, set MIDI Mono Mode to On, and set Mono Mode Pitch Range to the same range as the controller. That is how an MPE keyboard bends one note by a quarter tone. It is not a stored 24-tone scale, and polyphony is at most fifteen notes. A controller that does not send per-note bend cannot use this path.

![How many keys one octave uses when a scale is mapped one degree per key](microtuning/images/keyboard-span.svg)

*Twelve, twenty-four, and forty-three keys for one octave, if each key is the next degree. Original diagram.*

## Partch's 43-tone scale

Partch's 43-tone scale, as described from *Genesis of a Music* by Robert Hasegawa and by Bob Gilmore's account of the same book, is one octave of just intervals. The pitches are frequency ratios, not equal steps. The primary ratios use the prime numbers up to 11, which Partch called an 11-limit. Fourteen further ratios fill wide gaps. Gilmore's point, which Hasegawa repeats, is that 43 was a choice. Partch also worked with 29, 37, and other counts, and some pieces use only part of the 43 or add pitches beyond it. In his theory the 1/1 is G, whatever the local tonic is.

The Scala scale archive, version 94 (March 2026), lists `partch_43.scl` as "Harry Partch's 43-tone pure scale." The archive is a zip of text files from the Huygens-Fokker Foundation. The contents listing is the index. On a Mac, the foundation says to unzip with `unzip -aa`, because a normal double-click leaves Windows line endings and Scala cannot open the files. Instruments that read `.scl` directly are less fussy about that, but the warning is on the download page.

A 43-note scale does not fit a keyboard that expects twelve notes per octave. The Scala keyboard-map format is the tool. The map size is how many keys the pattern repeats after. For a straight layout, that size is 43: key after key walks through the 43 degrees, and the next pattern starts one octave of the scale higher. A 61-key controller then covers about one and a half octaves of the scale. You can instead map a subset onto the white keys, or repeat a smaller selection. That is a musical choice, and it is what the `.kbm` is for. The Scala examples page shows the file: map size, first and last MIDI note, the middle note where the map starts, the reference note and its frequency, the degree that counts as the octave, then one scale degree per line.

Surge's "Set to standard mapping (Concert C)" puts the scale's 1/1 on middle C at 261.626 Hz and keeps the current `.scl`. Use that when you want the scale to start on C and you are willing to accept the instrument's default spacing. Load your own `.kbm` when 43 degrees must be explicit.

## A short example

This is a procedure taken from the manuals. It has not been run here.

**Quarter tones in Surge XT.**

1. Create a software instrument track and load Surge XT from the Audio Unit list.
2. Make a text file named something like `24-equal.scl`. Follow the published format. A description line, then `24`, then the cents `50.0`, `100.0`, `150.0`, and so on, through `1200.0`. The 0 cent unison is not written. Comments start with `!`.
3. If you want each next key to be the next quarter tone, make a `.kbm` with map size 24, MIDI range 0 to 127, middle note 60, reference note 60 at `261.6256`, formal octave degree 24, and the degrees 0 through 23. That shape is the one in the Scala examples. The numbers have not been auditioned here.
4. In Surge XT, open the Tune menu. Choose Load .scl tuning, then Load .kbm keyboard mapping. You can also drop the files on the plug-in.
5. Play. Twenty-four keys cover one octave. The usual C-to-C octave on the keyboard is only half of the scale.

**The same files for Partch.** Use `partch_43.scl` from the archive instead, and a map whose size is 43 if you want every degree on its own key. A five-octave, 61-key board then covers about one and a half octaves of the scale.

**One tuning for several instruments.** Load MTS-ESP Mini, import the same `.scl` and `.kbm`, and use clients that speak MTS-ESP, such as another Surge XT with MTS-ESP on, or Zebra with its own `.tun` table left off. Mini's manual describes the retune. It does not describe a Logic menu.

**Keep it.** Surge stores the choice between "tuning at MIDI input" and "tuning after modulation" in the patch. Logic stores the plug-in and its settings in the project, and you can save them apart from the project: the plug-in's Settings menu has Save Setting As, the channel strip's Setting menu has Save Channel Strip Setting as, and Control-clicking the track header offers Save as Patch. A patch or a channel strip setting is how you get the same instrument and the same loaded tuning in another project. Controller assignments, if you also map knobs onto that instrument, are a separate file. That is covered in [MIDI Mapping](midi-mapping.md).

## Limits

- Not played in this studio. Menu names are from the documents cited, and the Pianoteq click path is from Modartt's forum.
- The user table is twelve semitone offsets. It cannot store 24 or 43 degrees.
- The Tune slider moves all included software instruments by the same amount.
- Hermode keeps twelve keys. It will not produce a quarter-tone scale or Partch's ratios as a fixed keyboard.
- Apple does not list which included instruments obey the tuning table. Third-party Audio Units are outside that description.
- Logic does not document importing `.scl`, `.kbm`, or `.tun` into the project tuning page.
- A linear map of a large scale spends many keys on one octave. A 61-key board is about one and a half octaves of the 43-tone scale.
- MPE pitch bend is per note and needs a matching bend range. It is not a scale file, and MIDI Mono mode tops out at fifteen notes.
- MTS-ESP allows one source. A u-he `.tun` table, when switched on, overrides MTS-ESP. Surge can retune held notes late, not sample-accurately.
- Vital's product page does not itself say Audio Unit. The author's forum reply does.
- Kontakt is not documented here as a Scala or MTS-ESP sampler.
- The Scala archive's zip uses Windows line endings. The foundation's unzip warning applies if you open the files in Scala itself.

## Further questions

Not researched, and not answered here:

- Which included Logic instruments actually apply the user table, and which only follow the Tune slider or Hermode.
- The allowed numeric range of a user-tuning box. The page shows 0.000 and does not state a maximum.
- Whether any included instrument reads MTS SysEx on its own.
- The current Pianoteq 9 manual's exact tuning chapter, as distinct from the forum.
- Whether a saved Logic patch keeps a Surge or Vital tuning after the scale file is moved on disk.

## Sources

- [Tuning project settings in Logic Pro for Mac](https://support.apple.com/guide/logicpro/tuning-project-settings-lgcp452f2693/mac)
- [Overview of tuning in Logic Pro for Mac](https://support.apple.com/guide/logicpro/tuning-overview-lgcpf4cc0f87/mac)
- [Hermode Tuning in Logic Pro for Mac](https://support.apple.com/guide/logicpro/hermode-tuning-lgcpa88a63e7/mac)
- [Edit track parameters in Logic Pro for Mac](https://support.apple.com/guide/logicpro/edit-track-parameters-lgcpfe5986f5/mac)
- [Use Pitch Correction reference tuning in Logic Pro for Mac](https://support.apple.com/guide/logicpro/use-reference-tuning-lgcef28357b4/mac)
- [Tuning project settings in Logic Pro for iPad](https://support.apple.com/guide/logicpro-ipad/lpip67dc8147/ipados)
- [Use MPE with software instruments in Logic Pro for Mac](https://support.apple.com/guide/logicpro/use-mpe-with-software-instruments-lgcp8f599497/mac)
- [Work with Audio Units in Logic Pro for Mac](https://support.apple.com/guide/logicpro/work-with-audio-units-in-logic-pro-for-mac-lgcp22a0dab0/mac)
- [Work with plug-in settings in Logic Pro for Mac](https://support.apple.com/guide/logicpro/work-with-plug-in-settings-lgcp4dcb0092/mac)
- [Work with channel strip settings in Logic Pro for Mac](https://support.apple.com/guide/logicpro/work-with-channel-strip-settings-lgcp35966da6/mac)
- [Save and manage your sounds](https://support.apple.com/guide/logicpro/save-and-manage-your-sounds-lgcpfc33eb3c/mac)
- [Logic Pro for Mac release notes](https://support.apple.com/en-us/109503)
- [Scala scale file format](https://www.huygens-fokker.org/scala/scl_format.html)
- [Scala examples, including keyboard mappings](https://www.huygens-fokker.org/scala/examples.html)
- [Scala downloads and the scale archive](https://www.huygens-fokker.org/scala/downloads.html)
- [Scale archive contents listing](https://www.huygens-fokker.org/docs/scalesdir.txt)
- [Tuning systems, including the 24-tone system](https://huygens-fokker.org/en/tuningsystems/)
- [Parcours de l'oeuvre: Harry Partch](https://ressources.ircam.fr/en/composer/harry-partch/workcourse)
- [MTS-ESP Mini](https://www.oddsound.com/mtsespmini.php)
- [MIDI Tuning (Updated Specification)](https://midi.org/midi-tuning-updated-specification)
- [Microtuning and alternative intonation systems](https://midi.org/microtuning-and-alternative-intonation-systems)
- [Microtuning in the Surge XT manual](https://surge-synth-team.org/surge-xt/manual/microtuning/)
- [Surge XT downloads](https://surge-synth-team.org/surge-xt/downloads/)
- [Installing Surge XT](https://surge-synth-team.org/surge-xt/manual/installing-or-building/)
- [Vital](https://vital.audio/)
- [How do you import Vital plug-ins to Logic Pro](https://forum.vital.audio/t/how-do-you-import-vital-plugins-to-logic-pro-x/4522)
- [Zebra2 user guide](https://u-he.com/downloads/manuals/plugins/zebra2/Zebra2-user-guide.pdf)
- [Zebra 3 user guide](https://u-he.com/downloads/manuals/plugins/zebra3/Zebra3%20user%20guide.pdf)
- [Pianoteq product page](https://www.modartt.com/pianoteq)
- [Scala files on the Pianoteq forum, including Modartt's drag-and-drop reply](https://forum.modartt.com/viewtopic.php?id=1613)
- [Absynth 6 Assign page](https://docs.native-instruments.com/online-guides/absynth-6-user-guide/en/assign-page)
- [Absynth 6 installation and setup](https://docs.native-instruments.com/online-guides/absynth-6-user-guide/en/installation-and-setup)
