# Show music info on the Dark Mount screen

The Media Dock has a built-in now-playing view, which IO Center feeds with text,
timing and a small cover image. This guide covers how to send the same data from
your own application. Text, cover and progress sent this way were drawn on the
screen; see [validation](VALIDATION.md) for what was tested.

All integers are **little-endian**. Hex is written in transmission order.

## The short version

1. Open the vendor HID interface.
2. Open a session.
3. On each track change, send `SetPlaybackInfo`, then upload the cover with
   `SetImage`.
4. While playing, send `SetPlaybackInfo` **every second** to move the progress
   bar, and immediately on pause, resume or seek.
5. Send `KeepAlive` while idle. Close the session when you exit.

IO Center must not be running. Whether two clients can share the keyboard is
untested here. The media view must be open on the dock; your application
[cannot bring it back](#on-the-screen) from the screensaver.

## Safety

- Send only the commands in this guide. The same transport also carries firmware
  update (feature `02`) and factory reset commands.
- Only write image type **1** (artwork). Type 0 is the screensaver, which is kept
  in flash.
- Do not probe unknown command IDs or out-of-range values. Other projects report
  keyboards rebooting or going silent after malformed requests.
- Keep `SetPlaybackInfo` data at 253 bytes or less (see [limits](#string-limits)).
- You never need `Macros.StartRecording` for this. That command makes the
  keyboard report every keystroke to the host.

## Find the interface

| Property | Value |
| --- | --- |
| Vendor ID | `0x373F` |
| Product ID | `0x0001` (do not touch `0x0009`, the bootloader) |
| Interface | 2 |
| Usage page / usage | `0xFF00` / `0x0001` |
| Report size | 64 bytes in, 64 bytes out |
| Report ID | none |

Open only this interface, not the keyboard or consumer-control interfaces.

| Platform API | Write | Read |
| --- | --- | --- |
| HIDAPI | 65 bytes: `00` + frame | 64 bytes |
| Win32 `WriteFile` / `ReadFile` | 65 bytes: `00` + frame | 65 bytes: `00` + frame |
| Linux `hidraw` | 65 bytes: `00` + frame | 64 bytes |

On macOS, HIDAPI (IOKit) is the expected route. **Untested.**

## Frames

Every report is one 64-byte frame.

| Offset | Size | Field |
| ---: | ---: | --- |
| 0 | 1 | Length: `2 + n`, where `n` is the number of message bytes in this frame |
| 1 | 1 | Fragment: bit 7 = more frames follow, bits 0-6 = frame index from 0 |
| 2 | 1 | Session ID (`00` for `OpenSession`) |
| 3 | `n` ≤ 59 | Message bytes |
| 3 + `n` | | Zero padding up to offset 61 |
| 62 | 2 | CRC-16/MODBUS of bytes 0-61, little-endian |

### Messages

A message is split into 59-byte pieces, one per frame. Reassembled, it is:

| Offset | Field | Request | Response | Notification |
| ---: | --- | --- | --- | --- |
| 0 | Status | `00` | `00` = success | `00` |
| 1 | Request ID | 1-255 | copied from request | `00` |
| 2 | Feature | | copied | |
| 3 | Command | | copied | notification ID |
| 4 | Data | | | |

A single-frame message therefore has the feature at frame offset 5, the command
at offset 6 and up to **55 data bytes** from offset 7.

- Increment the request ID for each request and wrap from 255 to 1.
- Send all frames of a request back to back, then wait for the one response.
- Have one request outstanding at a time.
- A notification can arrive before or after the response it relates to. Route on
  request ID `00` and keep waiting for your response.
- Check the CRC of what you receive.

Observed status codes: `00` success, `05` invalid parameter. Public sources
disagree on the meaning of several higher codes, so treat any non-zero status as
failure.

### CRC

CRC-16/MODBUS: start `0xFFFF`, reflected polynomial `0xA001`, no final XOR. The
check value for ASCII `123456789` is `0x4B37`.

```python
def crc16(data: bytes) -> int:
    crc = 0xFFFF
    for byte in data:
        crc ^= byte
        for _ in range(8):
            crc = (crc >> 1) ^ 0xA001 if crc & 1 else crc >> 1
    return crc
```

## Session

Root commands use feature `01`.

| Command | Name | Request data | Response data |
| --- | --- | --- | --- |
| `01` | OpenSession | `nonce:u32, client_type:u8` | `nonce:u32, session:u8, state:u8, timeout:u8` |
| `02` | CloseSession | empty | empty |
| `03` | KeepAlive | empty | empty |
| `04` | GetSupportedFeatures | empty | `count:u8`, then `count` × (`feature:u8, version:u8`) |
| `05` | GetQLinkVersion | empty | `01 00 00 01` for version 1.0.1 |
| `06` | GetActiveSessionInfo | empty | `session:u8, timeout:u8, client_type:u8` |

To open:

1. Send `01/01` with session byte `00`, a random nonce and client type `02`.
   (`01` is IO Center's own client type.)
2. Check that the nonce matches, the session is non-zero and `state` is `01`
   (active). Put that session ID in byte 2 of every later frame.
3. If the state is not `01`, another client probably holds the keyboard. Close it
   and try again.

The reported timeout is 2 seconds. Send `KeepAlive` about once a second when you
have nothing else to send; IO Center sends one roughly every 0.8 s. In testing, a
single client could still use its session after 6 s of silence, but do not rely
on that. If a request fails or times out, open a new session.

### Check for the dock

Send `21/01` (GetState, empty). The response `01 01` means a dock is attached
(`01`) on the left (`01`). Media Dock is feature `21`, reported at version 1.

## Media Dock commands

All use feature `21`.

| Command | Name | Request data | Response data |
| --- | --- | --- | --- |
| `01` | GetState | empty | `connected:u8, position:u8` |
| `06` | GetImage | `type:u8, offset:u32, length:u32` | the bytes |
| `07` | SetImage | `type:u8, offset:u32, bytes` | empty |
| `0A` | GetPlaybackInfo | empty | playback record |
| `0B` | SetPlaybackInfo | playback record | empty |

## SetPlaybackInfo (`21/0B`)

| Offset | Size | Field |
| ---: | ---: | --- |
| 0 | 1 | State: `00` stopped, `01` playing, `02` paused |
| 1 | 2 | Position in seconds, u16 |
| 3 | 2 | Duration in seconds, u16 |
| 5 | 1 + a | Artist: byte length `a`, then UTF-8 |
| | 1 + b | Album: byte length `b`, then UTF-8 |
| | 1 + t | Title: byte length `t`, then UTF-8 |

The order is **artist, album, title**. Lengths count bytes, not characters. There
is no terminator. An empty string is a single `00`. To clear the text, send state
`00`, zero times and three empty strings (`00 00 00 00 00 00 00 00`). The dock
then shows its placeholders, `Song Name` and `ARTIST`. The cover stays.

Example: playing, 0:10 of 3:20, artist `Beyoncé`, album `日本語 album`, title
`Note 🎵 test`:

```text
01 0a00 c800
08 4265796f6e63c3a9
0f e697a5e69cace8aa9e20616c62756d
0e 4e6f746520f09f8eb52074657374
```

The keyboard stores these bytes unchanged, but its font cannot draw all of them
(see [characters](#characters)).

### Position updates

The view shows a progress bar. No elapsed or total time was visible as text.

With a client type `02` session, **the dock did not advance the bar by itself**.
After a single update it stayed still; with an update every second it moved. So
while playing, send `SetPlaybackInfo` once a second, and also immediately on every
track change, play/pause change and seek. Resending the same strings every second
did not disturb title scrolling. No `KeepAlive` is needed while you do this.

IO Center behaves differently. Its bar was seen moving smoothly, yet a 70 s
capture of its traffic held only four `SetPlaybackInfo` requests, the last two a
minute apart. It opens its session with client type `01`, which may be what lets
the dock count by itself; OnyxIO uses type `01` and reports that the dock does.
That explanation is **untested here**. `GetPlaybackInfo` returned the last value
set under both client types.

Both fields hold at most 65535 seconds. Clamp longer values.

### String limits

| Data sent | Result |
| --- | --- |
| Title of 120 bytes, others 1 byte | accepted, read back intact |
| 80 + 80 + 80 bytes (248 data bytes) | accepted, read back intact |
| 120 + 120 + 5 bytes (253 data bytes) | accepted, read back intact |
| 120 + 120 + 120 bytes (368 data bytes) | **failed:** `GetPlaybackInfo` then got no response |

After the oversized request, other dock commands still worked, and a short
`SetPlaybackInfo` restored readback. The exact limit is somewhere between 253 and
368 and was not narrowed down.

Recommended: truncate each string to **80 bytes** of UTF-8, cutting on a
character boundary.

## On the screen

Observed with a client type `02` sender and IO Center closed.

| Situation | What the dock did |
| --- | --- |
| Update while the media view is open | text and cover shown without touching the dock |
| Text fields | title and artist shown; **album not shown** |
| Long title | scrolls |
| New cover, no text update | changes at once |
| Playing, no further updates | media view still showing after about a minute |
| Paused | title stops scrolling; the dock later leaves for the screensaver |
| Stopped, empty strings | placeholders `Song Name` and `ARTIST`; previous cover remains |
| Updates while on the screensaver | **screen does not wake**, even for stop-then-play, a new cover or updates every second |
| Waking it | by hand, then navigating the dock menu to the media view |
| Reopening the view | shows the latest data sent, even if the sender has since disconnected |

The test unit's screensaver delay was set to 30 s. The `SetPlaybackInfo` data is
kept while the screen is elsewhere, so keep sending as usual.

### Characters

| Sample | Drawn |
| --- | --- |
| Accented Latin `Éñüß` | yes |
| Cyrillic `ЖИ`, Greek `Ω` | no |
| Japanese `日本`, Korean `한` | no |
| Emoji `🎵` | no |

Only these samples were tried. Consider transliterating or replacing other
characters before sending.

## Cover art

### Image format

The image is a 9-byte header followed by pixels, 9809 bytes in total.

| Offset | Size | Field | Value |
| ---: | ---: | --- | --- |
| 0 | 4 | Total size, header included | `9809` (`51 26 00 00`) |
| 4 | 2 | Width | `70` (`46 00`) |
| 6 | 2 | Height | `70` (`46 00`) |
| 8 | 1 | Pixel format | `01` = RGB565 |
| 9 | 9800 | Pixels | row-major from top left, 2 bytes each |

```python
value = ((red >> 3) << 11) | ((green >> 2) << 5) | (blue >> 3)
pixel = value.to_bytes(2, "little")
```

| Colour | Bytes |
| --- | --- |
| Red | `00 f8` |
| Green | `e0 07` |
| Blue | `1f 00` |
| White | `ff ff` |

No rotation or mirroring is applied. Scale non-square art yourself; centre-crop
to a square to avoid distortion. Only 70×70 RGB565 was tested.

### Upload (`21/07`)

Each request is `01` (artwork), the byte offset into the 9809-byte image, then
that piece of the image. Offsets include the header.

IO Center's sequence, **41 requests**:

| Request | Offset | Bytes of image |
| ---: | ---: | ---: |
| 1 | 0 | 9 (header only) |
| 2 | 9 | 248 |
| 3 | 257 | 248 |
| ... | | |
| 41 | 9681 | 128 |

Wait for each response before sending the next request. The image is complete
when the last byte arrives; there is no commit command. The keyboard then sends
`ImageChanged`.

These variants were also accepted and read back byte for byte:

| Variant | Requests | Measured time |
| --- | ---: | ---: |
| Header alone, then 248-byte pieces | 41 | about 0.35 s |
| First piece of 248 bytes including the header | 40 | about 0.34 s |
| Header alone, then 50-byte pieces (every request fits one frame) | 197 | about 0.49 s |

### Behaviour

- Artwork is independent of the text. It stayed unchanged after a new
  `SetPlaybackInfo`, after stop with empty strings, and after closing and
  reopening the session.
- A completed upload appears on screen at once.
- So send new art on **every track change**. For a track without art, or to clear
  the view, upload your own placeholder, or the previous cover remains.
- A header with total size, width, height and format all zero is **rejected** with
  status `05`. IO Center sends exactly this between tracks. It is not a working
  way to clear the image.
- If the track changes during an upload, stop and start again at offset 0. IO
  Center does this.
- Whether artwork is held in RAM or flash is unknown. Do not re-upload an
  unchanged image.

### Read it back (`21/06`)

Request `01`, `offset:u32`, `length:u32`. The response data is that byte range.
Reading 9 bytes at offset 0 returns the header. Lengths up to 248 were tested.

## Notifications

Sent with request ID `00`. The first data byte is the session that made the
change.

| Feature / ID | Name | Data |
| --- | --- | --- |
| `21/03` | DateTimeChanged | `session`, time |
| `21/04` | ImageChanged | `session, type` (`01` = artwork) |
| `21/06` | PlaybackInfoChanged | `session`, playback record |

A sender can ignore them. Notification IDs are not command IDs.

## Putting it together

```text
open vendor interface
open session, check dock

loop:
    track = read player
    if playing and 1 s since last update, or track, state or position jumped:
        SetPlaybackInfo(state, position, duration, artist, album, title)
    if cover changed:
        upload 70x70 cover (abandon if the track changes again)
    if nothing sent for 1 s:
        KeepAlive

on exit:
    upload a blank cover
    SetPlaybackInfo(stopped, 0, 0, "", "", "")
    CloseSession
```

After unplugging, sleep or any timeout: reopen the device and session, then resend
both text and cover.

### What IO Center does on a track change

Captured on Windows, all within about one second:

1. `SetPlaybackInfo` with empty strings (playing, then stopped), plus the all-zero
   artwork header, which fails.
2. `SetPlaybackInfo` with the new strings.
3. Artwork upload, restarted when the player revised its metadata.
4. Further `SetPlaybackInfo` calls as state and duration settled.

This mirrors how Windows reports media changes. Your sender does not need to copy
it: one text update and one upload are enough in principle.

## Example frames

Full 64-byte frames, without the leading report-ID byte. Session IDs differ on
every run.

**OpenSession** request, then response (session `e2`, active, timeout 2):

```text
0b0000000101018c8800000200000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000003776
0d0000000101018c880000e20102000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000b215
```

**SetPlaybackInfo** in one frame (playing, 0 of 180 s, `Other artist`,
`Other album`, `Other track`), then response and notification:

```text
3000e20099210b010000b4000c4f74686572206172746973740b4f7468657220616c62756d0b4f7468657220747261636b00000000000000000000000000201b
0600e20099210b00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000709f
3100e200002106e2010000b4000c4f74686572206172746973740b4f7468657220616c62756d0b4f7468657220747261636b0000000000000000000000005f38
```

**SetPlaybackInfo** in five frames (playing, 0 of 100 s, 80 × `a`, 80 × `b`,
80 × `c`), then response:

```text
3d80e20002210b010000640050616161616161616161616161616161616161616161616161616161616161616161616161616161616161616161616161618599
3d81e26161616161616161616161616161616161616161616161616161616161616150626262626262626262626262626262626262626262626262626262a8cf
3d82e26262626262626262626262626262626262626262626262626262626262626262626262626262626262626262626262626262626262506363636363c102
3d83e26363636363636363636363636363636363636363636363636363636363636363636363636363636363636363636363636363636363636363636363deb7
1204e26363636363636363636363636363636300000000000000000000000000000000000000000000000000000000000000000000000000000000000000904f
0600e20002210b00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000c0ee
```

**SetImage**, artwork header at offset 0:

```text
1400de00842107010000000051260000460046000100000000000000000000000000000000000000000000000000000000000000000000000000000000008a9c
```

**Error** response: the all-zero artwork header rejected with status `05`:

```text
0600de057f2107000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000005f6a
```
