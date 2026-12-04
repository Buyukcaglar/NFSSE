# NFSSE v1.6.2 — I-Force sticks without a helper

v1.6.2 updates the native port of The Need for Speed: Special Edition for
**Windows**. The PS3 version stays at [v1.6.1](RELEASE_NOTES_v1.6.1.md), the
macOS and PS Vita versions at [v1.6.0](RELEASE_NOTES_v1.6.0.md); their files
are attached here unchanged. Network play works between v1.5.0 and later.

**The downloads contain no game data. You need your own copy of the game**
(the CD, or a full copy of it): `NFS_WIN.EXE` (1,069,056 bytes) with the
`FRONTEND`, `GAMEDATA` and `SIMDATA` folders. The English files are used.

## Changed

- **Windows: the original I-Force sticks without a helper program.** In v1.6.1
  a small 32-bit helper, `NFSSE-iforce32.exe`, loaded the game's own
  `IFORCE.DLL`, and some virus scanners flagged that helper (falsely).
  `NFSSE.exe` now talks to the stick over the serial port itself, with the
  same protocol as the game's driver: start-up, forces, jolts, vibrations,
  and effects sent again when the stick reports them lost were compared byte
  for byte with the original driver. The helper is gone from the zip.
  Tried by a player with a CH Products I-Force stick.
- As before, `IFORCE.DLL` from your game disc next to `NFSSE.exe` (or in the
  game folder) tells the program you have such a stick, so it looks for it on
  the serial ports; the DLL itself is no longer loaded. `iforce_port=n` in
  `USER\nfsse.ini` does the same without the DLL, and `iforce_invert=1` still
  turns the forces round.

## Fixed

- **Windows: a stick or adapter that stops taking data no longer freezes the
  game.** Forces the port has no room for are left out; after 2 seconds of
  that, `nfsse.log` says the stick is stuck, and the forces start again as
  soon as it takes data.

## Files

- `NFSSE-v1.6.2-Windows-x64.zip`: `NFSSE.exe`, `README.txt`, `LICENSE.txt`,
  `recomplauncher.json`. Replace the old `NFSSE.exe`; settings and saves
  stay. `NFSSE-iforce32.exe` from v1.6.1 is no longer used and can be deleted.
- Unchanged from v1.6.1: `NFSSE-v1.6.1-PS3-NFSSE0001-nodata.pkg` and
  `README-PS3.txt`.
- Unchanged from v1.6.0: `NFSSE-v1.6.0-macOS-universal.zip`,
  `NFSSE-v1.6.0-PSVita-nodata.vpk` and `README-PSVita.txt`.
- `SHA256SUMS.txt`: checksums of all files.

By Onur BUYUKCAGLAR, with Anthropic Claude AI assistance.
