# TrackCleaner — releases

Download builds of **TrackCleaner**, a Mac app that makes radio-clean versions of songs:
it separates the vocal from the music, finds the profanity, and ducks *only the vocal*
over each word while the music keeps playing — then hands you a waveform and a transcript
so you can check every censor by ear.

### ⭢ [Download the latest release](https://github.com/elDoof/trackcleaner-releases/releases/latest)

A nicer download page lives at
**<https://eldoof.github.io/trackcleaner-releases/>**.

## You need an activation key

TrackCleaner is licensed software and stays locked until a key is entered. Keys are issued
to individual users — **ask whoever sent you the link** if you have not been sent one.

## Installing

1. Download the `.dmg` from the latest release.
2. Open it and drag **TrackCleaner** to your Applications folder.
3. Launch it and paste in your activation key.

The app and disk image are signed and notarized. If macOS warns you about
the download, stop and check with your team lead.

The first launch needs an internet connection and a few minutes to download
the audio models. Afterward you can process audio offline. Lyrics lookup,
update checks and optional AI review use an internet connection.

## Requirements

- An **Apple Silicon** Mac (M1 or newer). Intel Macs are not supported.
- **macOS 26.2** or later.
- About **5 GB** free disk space for the audio models.

## Using it

See the **[user guide](USER-GUIDE.md)** — adding songs, reviewing on the waveform and
transcript, keyboard shortcuts, and exporting.

## About this repository

This repo holds **published builds and the download page only**. TrackCleaner's source is
private. Audio stays on your Mac. If you enable AI review, TrackCleaner sends text to
Anthropic using your own API key. See the [user guide](USER-GUIDE.md) for details.

---

© 2026 TrackCleaner. All rights reserved.
