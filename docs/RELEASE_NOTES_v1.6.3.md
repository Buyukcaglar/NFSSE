# NFSSE v1.6.3 — Network frame rate, tournament saves, gauge needles

v1.6.3 updates the native port of The Need for Speed: Special Edition for
**Windows**. The PS3 version stays at [v1.6.1](RELEASE_NOTES_v1.6.1.md), the
macOS and PS Vita versions at [v1.6.0](RELEASE_NOTES_v1.6.0.md); their files
are attached here unchanged. Network play works between v1.5.0 and later.

**The downloads contain no game data. You need your own copy of the game**
(the CD, or a full copy of it): `NFS_WIN.EXE` (1,069,056 bytes) with the
`FRONTEND`, `GAMEDATA` and `SIMDATA` folders. The English files are used.

## Fixed

- **Windows: network races at full frame rate for the joined players**
  ([#19](https://github.com/Buyukcaglar/NFSSE/issues/19)). The host sends the
  players' inputs two steps at a time; a joined machine ran both steps and then
  drew one picture, so it showed half the host's frame rate. It now draws a
  picture after every step and spaces the steps a step apart: 33 frames a
  second, or 60 with Enhanced 3D, as on the host. The race is computed the same
  on every machine, as before, and versions since v1.5.0 still play together
  (a joined machine with an older version keeps the old frame rate).
- **Windows: saved tournaments are listed again**
  ([#20](https://github.com/Buyukcaglar/NFSSE/issues/20)). Saving worked, but
  Load showed an empty list: the game changes into its save folder before
  looking for saves, and the program ignored that change.
- **Windows: solid cockpit gauge needles**
  ([#22](https://github.com/Buyukcaglar/NFSSE/issues/22)). The speedometer and
  rev counter needles are drawn solid and equally thick at every angle and
  speed; the game's own drawing left a thin dotted line at most angles.

## Files

- `NFSSE-v1.6.3-Windows-x64.zip`: `NFSSE.exe`, `README.txt`, `LICENSE.txt`,
  `recomplauncher.json`. Replace the old `NFSSE.exe`; settings and saves stay.
- Unchanged from v1.6.1: `NFSSE-v1.6.1-PS3-NFSSE0001-nodata.pkg` and
  `README-PS3.txt`.
- Unchanged from v1.6.0: `NFSSE-v1.6.0-macOS-universal.zip`,
  `NFSSE-v1.6.0-PSVita-nodata.vpk` and `README-PSVita.txt`.
- `SHA256SUMS.txt`: checksums of all files.

By Onur BUYUKCAGLAR, with Anthropic Claude AI assistance.
