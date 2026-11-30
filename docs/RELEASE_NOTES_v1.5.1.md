# NFSSE v1.5.1 — Enhanced 3D shadow fix

v1.5.1 is a small update of the native ports of The Need for Speed: Special
Edition for **Windows, PlayStation 3 and PS Vita**; the macOS file follows.
Everything else is as in [v1.5.0](RELEASE_NOTES_v1.5.0.md), and network play
works between v1.5.0 and v1.5.1.

**The downloads contain no game data. You need your own copy of the game**
(the CD, or a full copy of it): `NFS_WIN.EXE` (1,069,056 bytes) with the
`FRONTEND`, `GAMEDATA` and `SIMDATA` folders. The English files are used.

## Fixed

- **Giant shadow with Enhanced 3D**
  ([#15](https://github.com/Buyukcaglar/NFSSE/issues/15)). When an opponent,
  traffic or the police came up right behind the player's car, its shadow
  could stretch from the middle of the screen to the top-left corner. Part of
  such a shadow lies behind the camera: the game marks those corners, and its
  own renderer leaves the whole shadow out. Enhanced 3D took the marked
  corner as a real position, billions of pixels up and to the left. It now
  applies the game's own test and leaves out the same shadows. Original 3D
  was never affected.

## Files

- `NFSSE-v1.5.1-Windows-x64.zip`: `NFSSE.exe`, `README.txt`, `LICENSE.txt`,
  `recomplauncher.json`. Replace the old `NFSSE.exe`; settings and saves stay.
- `NFSSE-v1.5.1-PS3-NFSSE0001-nodata.pkg` and `README-PS3.txt`: install over
  the old version; the game files and settings stay.
- `NFSSE-v1.5.1-PSVita-nodata.vpk` and `README-PSVita.txt`: install over the
  old version with VitaShell; the game files in `ux0:data/NFSSE/GAME` stay.
- `SHA256SUMS.txt`: checksums of all files.

By Onur BUYUKCAGLAR, with Anthropic Claude AI assistance.
