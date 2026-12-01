# NFSSE v1.5.2 — Full detail ahead

v1.5.2 updates the native ports of The Need for Speed: Special Edition for
**Windows, PlayStation 3 and PS Vita**; the macOS file follows. Everything else
is as in [v1.5.1](RELEASE_NOTES_v1.5.1.md), and network play works between
v1.5.0, v1.5.1 and v1.5.2.

**The downloads contain no game data. You need your own copy of the game**
(the CD, or a full copy of it): `NFS_WIN.EXE` (1,069,056 bytes) with the
`FRONTEND`, `GAMEDATA` and `SIMDATA` folders. The English files are used.

## Changed

- **Scenery no longer builds up as you approach it.** The game draws the
  track pieces right in front of the car in full detail and the rest with
  fewer parts; walls, cliffs and Rusty Springs' rock arch grew together as the
  car came near. The full-detail stretch is now ten track pieces long instead
  of three. Past it the game's own far drawing stays: the game paints without
  a depth buffer, and full detail all the way showed roads through hills.
- **Gaps in the far road closed.** Far road pieces only a fraction of a pixel
  high were left out, and the ground colour showed through as thin stripes.
  They are drawn now.
- **Silence while the game is paused** (Windows: its window in the background
  or minimized; PS Vita: a system screen in front, such as the PS button or
  the lock screen). Before, the last fraction of a second of sound played over
  and over until the game went on.
- **PS Vita home screen:** the full name under the icon, and on the game's
  card the name "Need for Speed" in full (it was cut short) with the photo
  behind the Start button.

## Files

- `NFSSE-v1.5.2-Windows-x64.zip`: `NFSSE.exe`, `README.txt`, `LICENSE.txt`,
  `recomplauncher.json`. Replace the old `NFSSE.exe`; settings and saves stay.
- `NFSSE-v1.5.2-PS3-NFSSE0001-nodata.pkg` and `README-PS3.txt`: install over
  the old version; the game files and settings stay.
- `NFSSE-v1.5.2-PSVita-nodata.vpk` and `README-PSVita.txt`: install over the
  old version with VitaShell; the game files in `ux0:data/NFSSE/GAME` stay.
- `SHA256SUMS.txt`: checksums of all files.

By Onur BUYUKCAGLAR, with Anthropic Claude AI assistance.
