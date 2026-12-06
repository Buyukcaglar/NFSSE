# NFSSE v1.6.4 — Steady cars in Enhanced 3D, straight road lines

v1.6.4 updates the native port of The Need for Speed: Special Edition for
**Windows**. The PS3 version stays at [v1.6.1](RELEASE_NOTES_v1.6.1.md), the
macOS and PS Vita versions at [v1.6.0](RELEASE_NOTES_v1.6.0.md); their files
are attached here unchanged. Network play works between v1.5.0 and later.

**The downloads contain no game data. You need your own copy of the game**
(the CD, or a full copy of it): `NFS_WIN.EXE` (1,069,056 bytes) with the
`FRONTEND`, `GAMEDATA` and `SIMDATA` folders. The English files are used.

## Fixed

- **Windows, Enhanced 3D: cars no longer jump in the chase view**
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
- **Windows, Enhanced 3D: straight road lines**. The guide lines along the road
  (Burnt Sienna's tunnel) broke into offset pieces where one road piece meets
  the next. Each piece's perspective is now taken from the real depth of its
  corners, so neighbouring pieces agree and the lines run straight.

The race itself (physics, opponents, timing) is unchanged.

## Files

- `NFSSE-v1.6.4-Windows-x64.zip`: `NFSSE.exe`, `README.txt`, `LICENSE.txt`,
  `recomplauncher.json`. Replace the old `NFSSE.exe`; settings and saves stay.
- Unchanged from v1.6.1: `NFSSE-v1.6.1-PS3-NFSSE0001-nodata.pkg` and
  `README-PS3.txt`.
- Unchanged from v1.6.0: `NFSSE-v1.6.0-macOS-universal.zip`,
  `NFSSE-v1.6.0-PSVita-nodata.vpk` and `README-PSVita.txt`.
- `SHA256SUMS.txt`: checksums of all files.

By Onur BUYUKCAGLAR, with Anthropic Claude AI assistance.
