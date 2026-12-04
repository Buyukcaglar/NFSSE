# NFSSE v1.6.1 — Wheels and I-Force sticks

v1.6.1 updates the native ports of The Need for Speed: Special Edition for
**Windows and PlayStation 3**. The macOS and PS Vita versions stay at
[v1.6.0](RELEASE_NOTES_v1.6.0.md); their files are attached here unchanged.
Network play works between v1.5.0 and later.

**The downloads contain no game data. You need your own copy of the game**
(the CD, or a full copy of it): `NFS_WIN.EXE` (1,069,056 bytes) with the
`FRONTEND`, `GAMEDATA` and `SIMDATA` folders. The English files are used.

## New

- **PS3: Logitech steering wheels with force feedback.** Driving Force EX,
  Driving Force Pro, G25, Driving Force GT, G27, and a G29 with its switch on
  PS3, connected by USB before the game starts. The wheel steers, the pedals
  accelerate and brake, the paddles change gear, the buttons are those of the
  controller. A G25, DFGT, G27 or G29 is switched into its full mode (fine
  steering, separate pedals) and back when you quit. In a race the game's
  force feedback effects become forces on the wheel: the weight of the
  steering in bends, jolts in collisions, the shaking of rough ground. 5 %
  either side of the middle counts as straight ahead. Tried by a player on
  RPCS3 with a Driving Force EX-class wheel. Files in `USER` turn the forces
  round (`wheel_invert`), set the rotation (`wheel_range`) or leave the wheel
  alone (`no_wheel`); see `README-PS3.txt`.
- **Windows: original I-Force force feedback sticks.** The sticks the game was
  made for (Immersion I-Force, 1996: forces over a serial port) are driven by
  the game's own driver again. Copy `IFORCE.DLL` from your game disc next to
  `NFSSE.exe`; a small 32-bit helper, `NFSSE-iforce32.exe` (in the zip, keep it
  next to `NFSSE.exe`), loads it, as this 64-bit program cannot. Tried by a
  player with a CH Products I-Force stick. `iforce_invert=1` in
  `USER\nfsse.ini` turns the forces round for a stick that pushes away from the
  middle in bends. Should the stick or its adapter stop taking data, its input
  is left out until it answers again, so the car does not drive on by itself.

## Changed

- **Windows: joysticks accelerate and brake with their forward / back axis**
  whatever other axes they report. A stick whose unused axes rest at one end
  had them taken for pedals before, and only steered. `wheel_gas` and
  `wheel_brake` naming the same axis in `USER\nfsse.ini` now make it a
  forward / back lever too.

## Files

- `NFSSE-v1.6.1-Windows-x64.zip`: `NFSSE.exe`, `NFSSE-iforce32.exe`,
  `README.txt`, `LICENSE.txt`, `recomplauncher.json`. Replace the old
  `NFSSE.exe` and add `NFSSE-iforce32.exe`; settings and saves stay.
- `NFSSE-v1.6.1-PS3-NFSSE0001-nodata.pkg` and `README-PS3.txt`: install over
  the old version; the game files and settings stay.
- Unchanged from v1.6.0: `NFSSE-v1.6.0-macOS-universal.zip`,
  `NFSSE-v1.6.0-PSVita-nodata.vpk` and `README-PSVita.txt`.
- `SHA256SUMS.txt`: checksums of all files.

By Onur BUYUKCAGLAR, with Anthropic Claude AI assistance.
