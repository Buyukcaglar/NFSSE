# NFSSE v1.6.0 — PlayStation extras

v1.6.0 updates the native ports of The Need for Speed: Special Edition for
**Windows, macOS, PlayStation 3 and PS Vita**. Everything else
is as in [v1.5.2](RELEASE_NOTES_v1.5.2.md), and network play works between
v1.5.0 and later.

**Updated 2026-12-02:** the macOS file was added
(`NFSSE-v1.6.0-macOS-universal.zip`, 5,955,777 bytes, SHA-256
`761fd3db4e32db22d8131ea2f40574d1f5ed455a4bac1827cb5d3c5f5331b333`): one
universal application for Apple silicon and Intel Macs (macOS 11 or later),
signed and notarized by Apple. It has open all, Lunar Springs and Arcade Mode
(Game menu); the PlayStation's own movies are not yet in the macOS version,
which has no player for MP4 movies yet. `SHA256SUMS.txt` was replaced to
match; the other files are unchanged.

**The downloads contain no game data. You need your own copy of the game**
(the CD, or a full copy of it): `NFS_WIN.EXE` (1,069,056 bytes) with the
`FRONTEND`, `GAMEDATA` and `SIMDATA` folders. The English files are used.

## New: PlayStation extras ([#13](https://github.com/Buyukcaglar/NFSSE/issues/13))

The 1996 PlayStation version has a few things the Windows game hides or lacks.
The ports now have them, made from the Special Edition's own files; nothing is
taken from the PlayStation disc.

- **Open all tracks, modes and cars:** the mirrored and rally versions of every
  track, Lost Vegas and the Warrior, without the tournament or codes. Your
  saved progress is not changed; switched off, the game is as before. Rally
  Rusty Springs is the PlayStation's Oasis Springs.
- **Lunar Springs:** Rusty Springs on the Moon, as on the PlayStation, with
  pink lights along its road edges. In Control Central it comes after the
  rally version of Rusty Springs, once rally is open (on Windows and macOS, typing
  LUNAR in Control Central opens it as well). Not in the tournament or in network
  play.
- **Arcade Mode:** every race runs 12.5 % faster, as in the PlayStation's
  Arcade Mode (the code TURBO is faster still). Not in network play.
- **The PlayStation's own movies (optional):** with `ZCREDITS.mp4`,
  `ZREPLAY1.mp4` or `ZREPLAY2.mp4` in the `VIDEO` folder, the credits start
  with the PlayStation's credits movie, and every second demo the game shows
  when left alone is one of its replay movies. They are not in the download:
  make them from your own PlayStation disc (see the README). Not yet on macOS.

Where to switch them:

| | Open all | Arcade Mode |
|---|---|---|
| Windows | window's system menu (Alt+Space) | window's system menu |
| macOS | Game menu | Game menu |
| PS3 | hold L1 + R1, press Square | hold L1 + R1, press Circle |
| PS Vita | Select + Square | Select + Circle |

Every choice is remembered; on the consoles a note on screen confirms each
switch. In RecompLauncher both are settings on the game's page (Windows).

## Changed

- **PS3, Enhanced 3D: pictures between the game's own again.** A picture takes
  the PS3 about 17 ms, so there was never time for one before the game's next
  step, and since v1.1 the PS3 showed the game's own 33 a second. Now an
  in-between picture may hold that step up by a few milliseconds: about 45
  pictures a second, with the game running at its usual pace.
- **Windows: movies with B-frames** (as ffmpeg makes them by default) no longer
  stop on their last picture, and their picture no longer runs two frames
  behind the sound. The 4K movie pack was not affected.

## Files

- `NFSSE-v1.6.0-Windows-x64.zip`: `NFSSE.exe`, `README.txt`, `LICENSE.txt`,
  `recomplauncher.json`. Replace the old `NFSSE.exe`; settings and saves stay.
- `NFSSE-v1.6.0-macOS-universal.zip`: `NFSSE.app`, `README.txt`,
  `LICENSE.txt`, `recomplauncher.json`. Replace the old `NFSSE.app`; settings
  and saves stay (in `~/Library/Application Support/NFSSE`).
- `NFSSE-v1.6.0-PS3-NFSSE0001-nodata.pkg` and `README-PS3.txt`: install over
  the old version; the game files and settings stay.
- `NFSSE-v1.6.0-PSVita-nodata.vpk` and `README-PSVita.txt`: install over the
  old version with VitaShell; the game files in `ux0:data/NFSSE/GAME` stay.
- `SHA256SUMS.txt`: checksums of all files.

By Onur BUYUKCAGLAR, with Anthropic Claude AI assistance.
