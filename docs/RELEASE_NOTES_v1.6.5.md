# NFSSE v1.6.5 — DUALSHOCK 3 vibration, stronger rumble

v1.6.5 updates the native port of The Need for Speed: Special Edition for
**Windows, macOS, PS3 and PS Vita**.
Network play works between v1.5.0 and later.

**Updated 2026-12-07:** the PS3 file was replaced
(`NFSSE-v1.6.5-PS3-NFSSE0001-nodata.pkg`, 3,131,152 bytes, SHA-256
`f06b5693833631bcf31e3eca2829ffddecc4ace3b4d1719af46a1c12f13a417e`) with
stronger rumble for hits (below). Same version number.

**Updated 2026-12-07 (evening):** Windows and PS Vita 1.6.5 were added
(`NFSSE-v1.6.5-Windows-x64.zip`, 3,097,845 bytes, SHA-256
`e95a3b24bb6f5ff2be3b57acd80c8b48deaab896d067fa38601dcd22d9ecb34b`;
`NFSSE-v1.6.5-PSVita-nodata.vpk`, 3,935,278 bytes, SHA-256
`491810786f2c6ca7bc796341250c7139336eb44ebdedf499232e82695a5bbb2d`) with the
stronger rumble for hits. They replace the Windows and PS Vita v1.6.4 files;
`README-PSVita.txt` and `SHA256SUMS.txt` were replaced to match.

**Updated 2026-12-07 (late evening):** the macOS 1.6.5 file was added
(`NFSSE-v1.6.5-macOS-universal.zip`, 5,959,307 bytes, SHA-256
`daffd12f3ea9779c04a2c77d96eb767897eacea678ac953efe97594def7f96d7`), new in
its version number only. It replaced the v1.6.4 macOS file.

**Updated 2026-12-07 (night):** the macOS file was replaced
(`NFSSE-v1.6.5-macOS-universal.zip`, 5,971,514 bytes, SHA-256
`a4219ccbd3dda3da6bf53030d9b26b6e98eb1ef8dfd79a6a79a5a2968fa0a60c`) with
controller vibration, new on the Mac (below). Same version number; one
universal application for Apple silicon and Intel Macs (macOS 11 or later),
signed and notarized by Apple. `SHA256SUMS.txt` was replaced to match, the
other files are unchanged.

**The downloads contain no game data. You need your own copy of the game**
(the CD, or a full copy of it): `NFS_WIN.EXE` (1,069,056 bytes) with the
`FRONTEND`, `GAMEDATA` and `SIMDATA` folders. The English files are used.

## Fixed

- **PS3: the DUALSHOCK 3 vibrates**
  ([#23](https://github.com/Buyukcaglar/NFSSE/issues/23)). The program asks
  the system whether a pad has vibration motors, and since v1.2 it read the
  answer from the wrong bit: every pad counted as one without motors (the log
  said `pad: port 0 has no vibration motors`) and the motors were never
  started. It now reads the right bit, so collisions, walls, landings, rough
  surfaces and a tumbling car shake the pad again. An empty file
  `USER/no_rumble` still switches it off. The log now names the pad's
  capabilities and any refusal by the system.

- **macOS: controllers vibrate.** The Mac application had no vibration. It
  now plays the game's force feedback effects on the two motors of a
  controller that has them (Xbox, DUALSHOCK 4, DualSense): collisions, walls,
  landings, rough surfaces and a tumbling car, with the stronger hits
  described next. "Controller Vibration" in the Game menu switches it off and
  on; in `nfsse.ini`, `force_feedback` and `ff_strength` (percent) as on
  Windows. It stops while the game is paused. The log says for each
  controller whether it vibrates. Tried on a DUALSHOCK 4.

- **Windows, PS3, PS Vita: hits shake a rumble controller harder and longer**
  (Windows: XInput controllers; PS Vita: a DUALSHOCK on a PlayStation TV). The game's
  jolts were made for a force feedback joystick, which pushes at once: a car
  hit lasts a tenth of a second. A rumble motor needs about that long just to
  spin up, so hits felt faint. A hit now runs the large motor at full strength
  for at least 0.2 s, then fades out over up to 0.3 s more, with a short knock
  of the small motor; lighter bumps are stronger too. Wheels and force
  feedback joysticks are unchanged.

The game itself is unchanged.

## Files

- `NFSSE-v1.6.5-Windows-x64.zip`: `NFSSE.exe`, `README.txt`, `LICENSE.txt`,
  `recomplauncher.json`. Replace the old `NFSSE.exe`; settings and saves stay.
- `NFSSE-v1.6.5-PS3-NFSSE0001-nodata.pkg` and `README-PS3.txt`: install the
  package over the old one; settings and saves stay.
- `NFSSE-v1.6.5-PSVita-nodata.vpk` and `README-PSVita.txt`: install with
  VitaShell over the old one; settings and saves stay.
- `NFSSE-v1.6.5-macOS-universal.zip`: `NFSSE.app`, `README.txt`,
  `LICENSE.txt`, `recomplauncher.json`. Replace the old `NFSSE.app`; settings
  and saves stay (in `~/Library/Application Support/NFSSE`).
- `SHA256SUMS.txt`: checksums of all files.

By Onur BUYUKCAGLAR, with Anthropic Claude AI assistance.
