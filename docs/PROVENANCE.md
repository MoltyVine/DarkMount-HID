# Provenance

## Method

1. IO Center was started with its built-in Qt debug logging
   (`QT_LOGGING_RULES=qlink*.debug=true;bq_hid*.debug=true`) while music played.
   Only Media Dock and session traffic was kept.
2. A small standalone sender then replayed the Media Dock commands with IO Center
   closed and compared what the keyboard returned.

No firmware was modified. No vendor code, firmware, capture logs or cover images
are included here. The example frames are individual reports with test strings or
fixed protocol content.

**If you repeat the capture:** the unfiltered debug log records keyboard input
events, so it can contain everything you type. Filter it, delete it afterwards
and never publish it. The log files also rotate quickly and older ones are
removed.

## Earlier work

These projects were read before testing. Credit for first publishing much of this
belongs to them.

| Project | License | Used for |
| --- | --- | --- |
| [Moepchi/OnyxIO](https://github.com/Moepchi/OnyxIO) | MIT | First public description found of `SetPlaybackInfo` and the artwork upload (`PROTOCOL.md`, in German), and the debug-logging method |
| [kosherplay-betatester/overmount](https://github.com/kosherplay-betatester/overmount) | MIT | Framing, session and image format analysis |
| [JimStroomberg/Dorkmount-patcher](https://github.com/JimStroomberg/Dorkmount-patcher) | GPL-3.0 | Structure and style of this guide; its transport description |
| [re133/iocenter-linux](https://github.com/re133/iocenter-linux) | GPL-3.0 | QLink transport and image readback |
| [RJCogburn/darkmount-linux-oss](https://github.com/RJCogburn/darkmount-linux-oss) | see repository | Cross-check of framing and sessions |

The text here is newly written. No source code from these projects is included.

## Where this differs

- Media Dock `ImageChanged` was observed as notification `04` and
  `PlaybackInfoChanged` as `06`. The overmount analysis lists `ImageChanged` as
  `02`.
- A playback record of 368 bytes did not work, so capping each string at 120
  bytes, as OnyxIO's code does, is not enough when all three are long.
- OnyxIO reports that the dock advances the position by itself. That was not
  reproduced here: it did not with client type 1 or 2, or in a logged and watched
  IO Center run.

Manufacturer names identify compatibility and do not imply endorsement.
