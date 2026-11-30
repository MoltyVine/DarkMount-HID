# Dark Mount now-playing protocol

Show the current song, artist, album art and progress on the **be quiet! Dark
Mount** Media Dock from your own software, without IO Center.

This repository is a protocol specification. It contains no application.

## What you can send

| Item | How |
| --- | --- |
| Playback state | stopped, playing or paused |
| Position and duration | whole seconds, shown as a progress bar |
| Artist, album, title | UTF-8 strings (the album is not shown) |
| Cover art | 70×70 pixels, RGB565 |

It works on stock firmware over the keyboard's vendor HID interface.

## Read this

- [Developer guide](docs/DEVELOPERS.md): the protocol, from USB identity to
  example frames.
- [Validation](docs/VALIDATION.md): what was tested on hardware and what is still
  open.
- [Provenance](docs/PROVENANCE.md): how this was learned and which projects came
  first.

## Status

Captured from IO Center 1.4.1 and replayed from a standalone sender on Windows
with main firmware 1.32.0. The text, cover and progress bar were confirmed on the
screen.

Two limits to know about: the sender has to update the position every second, and
it cannot wake the dock from the screensaver.

**Not yet confirmed:** anything on macOS. The byte protocol does not depend on the
operating system, but the transport notes for macOS are untested.

Independent community project, not affiliated with or supported by be quiet!.
Use at your own risk.
