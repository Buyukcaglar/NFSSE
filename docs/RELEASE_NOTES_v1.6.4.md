# NFSSE v1.6.4 — Steady cars in Enhanced 3D, straight road lines

v1.6.4 updates the native port of The Need for Speed: Special Edition for
**Windows, macOS, PS3 and PS Vita**. Network play works between v1.5.0 and
later.

**Updated 2026-12-06:** the macOS file was added
(`NFSSE-v1.6.4-macOS-universal.zip`, 5,959,000 bytes, SHA-256
`5cbb397e5088c1d7f7001f53850072034ef2804db56df33ca7a836f6535a66be`): one
universal application for Apple silicon and Intel Macs (macOS 11 or later),
signed and notarized by Apple. It has the two Enhanced 3D fixes below and the
Windows v1.6.3 fixes that apply to the Mac: network races at the host's frame
rate for the joined players ([#19](https://github.com/Buyukcaglar/NFSSE/issues/19)),
saved tournaments listed again ([#20](https://github.com/Buyukcaglar/NFSSE/issues/20))
and solid gauge needles ([#22](https://github.com/Buyukcaglar/NFSSE/issues/22)).
It replaces the v1.6.0 macOS file; `SHA256SUMS.txt` was replaced to match, the
other files are unchanged.

**Updated 2026-12-06 (evening):** the PS3 and PS Vita files were updated to
v1.6.4 (`NFSSE-v1.6.4-PS3-NFSSE0001-nodata.pkg`,
`NFSSE-v1.6.4-PSVita-nodata.vpk`, and their READMEs). Like the Mac, they have
the two Enhanced 3D fixes below and the Windows v1.6.3 fixes
([#19](https://github.com/Buyukcaglar/NFSSE/issues/19),
[#20](https://github.com/Buyukcaglar/NFSSE/issues/20),
[#22](https://github.com/Buyukcaglar/NFSSE/issues/22)). They replace the PS3
v1.6.1 and PS Vita v1.6.0 files; `SHA256SUMS.txt` was replaced to match, the
Windows and macOS files are unchanged.

**The downloads contain no game data. You need your own copy of the game**
(the CD, or a full copy of it): `NFS_WIN.EXE` (1,069,056 bytes) with the
`FRONTEND`, `GAMEDATA` and `SIMDATA` folders. The English files are used.

## Fixed

- **Enhanced 3D: cars no longer jump in the chase view**
  ([#16](https://github.com/Buyukcaglar/NFSSE/issues/16)). Enhanced 3D draws
  extra pictures between the game's own, with every car and the camera moved
  on by their last step. Three things put a car beside its place in those
  pictures:
  - a car's position on stretches of road where one of its coordinates looked
    like an address in the game program was left where it was, while the
    camera moved on: the car slid sideways on every other picture through
    whole corners;
  - after a hit, parts of a car's or the camera's position that changed
    suddenly were held for over a second;
  - values the game changes only every few steps (the car's place on the road
    piece, its turn after a hit) were moved a whole step too far.

  Measured on the screen in hit-and-steer test races, the extra pictures that
  put the player's car more than 5 pixels outside the game's own pictures
  around them fell from 2 % to under 0.25 %; what is left is the moment of a
  hard crash, which an extra picture cannot foresee.
- **Enhanced 3D: straight road lines**. The guide lines along the road
  (Burnt Sienna's tunnel) broke into offset pieces where one road piece meets
  the next. Each piece's perspective is now taken from the real depth of its
  corners, so neighbouring pieces agree and the lines run straight.

The race itself (physics, opponents, timing) is unchanged.

## Files

- `NFSSE-v1.6.4-Windows-x64.zip`: `NFSSE.exe`, `README.txt`, `LICENSE.txt`,
  `recomplauncher.json`. Replace the old `NFSSE.exe`; settings and saves stay.
- `NFSSE-v1.6.4-macOS-universal.zip`: `NFSSE.app`, `README.txt`,
  `LICENSE.txt`, `recomplauncher.json`. Replace the old `NFSSE.app`; settings
  and saves stay (in `~/Library/Application Support/NFSSE`).
- `NFSSE-v1.6.4-PS3-NFSSE0001-nodata.pkg` and `README-PS3.txt`: install the
  package over the old one; settings and saves stay.
- `NFSSE-v1.6.4-PSVita-nodata.vpk` and `README-PSVita.txt`: install with
  VitaShell over the old one; settings and saves stay.
- `SHA256SUMS.txt`: checksums of all files.

By Onur BUYUKCAGLAR, with Anthropic Claude AI assistance.
