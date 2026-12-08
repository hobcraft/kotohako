---
layout: default
title: Support
description: "Support and frequently asked questions for Kotohako, the on-device transcription app for Mac."
lang: en_US
permalink: /en/support/
---

# Kotohako Support

Questions, bug reports and requests are all welcome. Please email us.

## Getting in touch

**Email: hobcraft.apps@icloud.com**

We reply within a few days. For a bug report, it helps a lot to include:

- which Mac you are using (which generation of Apple silicon)
- your macOS version
- which file format it happened with

If you prefer GitHub, you can also [open an issue](https://github.com/hobcraft/kotohako/issues).

## Requirements

- macOS 26 or later
- A Mac with Apple silicon (M1 or later)

It does not run on Intel Macs, because the speech recognition it relies on is Apple silicon only.
Choose Apple menu → About This Mac and look at the “Chip” entry.

## Frequently asked

### Is my audio ever sent over the internet?

No. Transcription uses the speech recognition built into macOS and happens entirely on your Mac.
The app does not hold the network permission, so it is technically incapable of connecting
to the internet on its own. See the [privacy policy]({{ site.baseurl }}/en/privacy/).

### I get no text, or text that makes no sense

Check that **Audio language** at the top matches the language actually spoken in the file.
If the wrong language is selected, you get plausible-looking text in that other language instead.
The app warns you when it detects a mismatch, but it cannot always detect one.

### The language I want isn’t in the list

Add it from **Add a Language…** at the end of the language menu.
The first download takes about fifteen seconds. Ten languages are supported.

Once added, a language can be hidden from the list with the eye icon in settings.
Because of how Apple’s system works, language data cannot be removed from the Mac once installed.

### Proper nouns and company names come out wrong

Speech recognition is weak on proper nouns, company names and technical terms.
However, **the same speaker gets misheard the same way every time**, so teaching the app
a correction once with **Fix Words** means it is applied automatically from then on.

### Can it tell who is speaking?

No. Apple’s speech recognition has no speaker separation.
The app is strong on single-speaker audio — lectures, podcasts, recorded explanations —
and weak on multi-person meeting minutes.

### How long a file can it handle?

A 12-hour recording has been tested. Memory use does not grow with length.
As a rough guide, a 30-minute video takes about 12 seconds.

### The transcript differs slightly each time

Exact reproducibility cannot be guaranteed. In measurements, the difference in character count
for the same file is under 0.3% (and often zero).
That is fine as the raw material for a summary, but not for a use that needs word-for-word repeatability.

### What formats can I save?

Plain text, text with timestamps, Markdown, a Markdown file with the AI instruction included,
SRT subtitles and WebVTT subtitles. Several files can be saved together, including as a ZIP.

## Privacy

[Privacy Policy]({{ site.baseurl }}/en/privacy/)
