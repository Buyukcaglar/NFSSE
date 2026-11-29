# NFSSE v1.5.0 — network play, first gear at the green light

v1.5.0 is an update of the native ports of The Need for Speed: Special
Edition for **Windows, PlayStation 3 and PS Vita**. The **macOS** file with
the same changes follows shortly; until then the macOS version is
[v1.4.1](https://github.com/Buyukcaglar/NFSSE/releases/tag/v1.4.1).

**The downloads contain no game data. You need your own copy of the game**
(the CD, or a full copy of it): `NFS_WIN.EXE` (1,069,056 bytes) with the
`FRONTEND`, `GAMEDATA` and `SIMDATA` folders. The English files are used.

## New in v1.5.0 (all platforms)

- **Network play.** The game's own network races now work between all the
  ports on one local network: Windows, macOS, PlayStation 3 and PS Vita, in
  any mix. In the game choose Game Mode, Network, type your name, then Select
  game: one player makes a "New game", the others pick it from the list, and
  its maker starts the race from Control Central. The game's IPX network is
  carried in UDP broadcasts on ports 25310-25313, so all machines must be on
  the same local network (there is no internet play) and run v1.5.0 or later.
  Every machine computes the whole race from all the players' inputs, so the
  race is the same on every screen. On Windows, allow `NFSSE.exe` on private
  networks when Windows asks.
- **First gear at the green light.** The original game ignores a gear change
  during the countdown, so a player who held gear up or the accelerator
  before the start, as experienced players do, sat in neutral at the green
  light and fell behind. Now gear up held or pressed during the countdown, or
  the accelerator held at the green light, puts the car in first gear at
  once; later in a race, accelerating in neutral shifts up as well. This
  works for every input: keyboard (the game's own keys, A and the Up arrow),
  controllers and wheels.
- **The European release of the Special Edition is accepted.** Its
  `NFS_WIN.EXE` is a rebuild of the USA program (two constants, one German
  text, code moved by a few bytes); it is converted to the USA program when it
  is loaded, and its slightly different data files are accepted. The 1995
  discs of The Need for Speed are a different (DOS) program and are not
  supported; the check says so.

## New on the consoles

- **PlayStation 3:** the widescreen race switch moves from L3 held for a
  second to **Select in a race**, so a long horn no longer switches it. Select
  is still Tab in the menus; L3 is only the horn.
- **PS Vita:** the **crackling sound** is gone
  ([#14](https://github.com/Buyukcaglar/NFSSE/issues/14)): the sound is now
  mixed in smaller parts, in step with the system's audio output. The home
  screen (LiveArea) shows the game's full name and version.

## Console buttons

![PlayStation 3 button map](images/controls-ps3.svg)

![PS Vita button map](images/controls-psvita.svg)

## Tested

- Windows: regression tests (attract mode, a race, the 3D picture) pass.
- Network: two Windows copies raced for 1 h 34 min with every check line equal
  (1,702 of 1,702); Windows against the PlayStation 3 with every check line
  equal (49 of 49); PlayStation 3 against PS Vita played on the consoles.
- First gear at the green light: measured on Windows for every way of holding
  the buttons, and on a PlayStation 3 (accelerator held, gear up held).
- PlayStation 3: Select in a race switched widescreen on, off and on again.
- PS Vita: the sound fix was confirmed on a PS Vita.

## Installation and controls

As before: see the [v1.0 notes](https://github.com/Buyukcaglar/NFSSE/blob/main/docs/RELEASE_NOTES_v1.0.md)
and the README file of each download (`README.txt` in the Windows zip,
`README-PS3.txt`, `README-PSVita.txt`). To update on Windows, unpack the zip
over the old one; on the consoles, install the new package over the old one.
The settings, saves and game files stay.

## Files

| File | For |
| --- | --- |
| `NFSSE-v1.5.0-Windows-x64.zip` | Windows 10 / 11, 64-bit |
| `NFSSE-v1.5.0-PS3-NFSSE0001-nodata.pkg` | PlayStation 3 with custom firmware or HEN |
| `NFSSE-v1.5.0-PSVita-nodata.vpk` | PS Vita / PlayStation TV with HENkaku / Enso |
| `README-PS3.txt`, `README-PSVita.txt` | installation and buttons of the console versions |
| `SHA256SUMS.txt` | checksums of the files above |

The separate launcher installer (`NFSSE-Installer-windows-x64.exe`) of the
last releases is no longer made. RecompLauncher and sp00nznet's
recomp-launcher work as before.

The Need for Speed is a trademark of Electronic Arts. This is a fan project,
not affiliated with or endorsed by Electronic Arts.
