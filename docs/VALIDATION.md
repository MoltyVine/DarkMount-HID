# Validation

## Test setup, 2026-11-30

| Item | Value |
| --- | --- |
| Keyboard | Dark Mount, ANSI (US), Media Dock on the left |
| Main firmware | 1.32.0 |
| QLink version | 1.0.1 |
| IO Center | 1.4.1 |
| Host | Windows 11 |

Media Dock and Numpad firmware versions were not recorded.

## Observed in IO Center's traffic

Taken from IO Center's own debug log while a browser played music.

- `SetPlaybackInfo` layout, including the artist, album, title order.
- Artwork header and the 41-request upload, 9809 bytes.
- The captured pixels, decoded as 70×70 little-endian RGB565, produced a correct,
  readable cover image.
- Notification IDs `03`, `04` and `06`.
- `KeepAlive` about every 0.8 s.
- Rejection of the all-zero artwork header with status `05`.

## Replayed from a standalone sender

IO Center was closed. "Passed" means the keyboard returned status `00` and, where
a read command exists, returned the same data.

| Check | Result |
| --- | --- |
| Open session with client type 2 | passed, active immediately |
| Playing, paused and stopped records | passed |
| Non-ASCII UTF-8 including an emoji | stored unchanged |
| Strings up to 248 and 253 data bytes | passed |
| Strings totalling 368 data bytes | failed: no response to `GetPlaybackInfo` until a short record was written |
| Artwork upload, three chunking variants | passed, byte-identical readback |
| Artwork after track change, stop, session reopen | unchanged |
| Playback record after session close and reopen | unchanged |
| Same session after 6 s of silence | still accepted reads and writes |
| Position in readback while playing | did not advance, including near the end, with client type 1 or 2 |

## Watched on screen

Same day, with a person watching the dock. The standalone sender used client
type 2 unless noted.

| Check | Result |
| --- | --- |
| Text and cover with the media view open | shown without touching the dock |
| Test cover colours and orientation | correct |
| Fields shown | title and artist, not album |
| Progress after a single update | bar did not move |
| Progress with an update every second | bar moved |
| Progress after a single update, client type 1 | bar did not move |
| Progress after two updates 10 s apart, client type 1 | jumped once, then still |
| Progress under IO Center, without logging | bar moved smoothly |
| Progress under IO Center, while logging | bar stood still |
| Long title, with and without repeated updates | scrolled |
| Accented Latin | drawn |
| Cyrillic, Greek, Japanese, Korean, emoji samples | not drawn |
| Cover upload without a text update | changed at once |
| Playing, single update, about a minute | media view stayed |
| Paused | title stopped scrolling, then screensaver |
| Playing sent while on the screensaver | stayed on the screensaver |
| Waking by hand | needed the dock menu to return to the media view |
| Stopped with empty strings | `Song Name` / `ARTIST` placeholders, old cover |
| Media view reopened after the sender quit | last track still there |

## IO Center traffic, second capture

About 70 s with music playing. IO Center opened its session with client type 1
(`34 12 00 00 01`) and sent four `SetPlaybackInfo` requests: stopped; playing at
position 3; position 63 about 5 s later; position 123 a minute after that. The
smooth bar under IO Center was watched in a separate run, without logging.

## IO Center traffic, watched capture

With music playing, IO Center sent position 3 of a 205 s track, then nothing until
position 63 exactly a minute later. The person watching during this run reported
that the bar stood still.

## Not verified

- Why the bar once appeared to move smoothly under IO Center.
- Whether text and cover appear if IO Center has not run since power-on.
- Behaviour when the position reaches the duration.
- Whether updates can switch to the media view from the dock menu.
- Screensaver and screen-off behaviour with other timeout settings.
- macOS and Linux transport.
- Behaviour after unplugging: whether text or artwork survive.
- Whether artwork writes touch flash.
- Image sizes other than 70×70 and formats other than RGB565.
- The exact maximum length of a playback record.
- Running alongside IO Center or the web app.
- Other firmware versions, layouts and hardware revisions.
