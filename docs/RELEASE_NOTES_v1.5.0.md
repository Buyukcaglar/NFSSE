# NFSSE v1.5.0 — network play, first gear at the green light

v1.5.0 is an update of the native ports of The Need for Speed: Special
Edition for **Windows, macOS, PlayStation 3 and PS Vita**.

**Updated 2026-11-30:** the macOS file was added
(`NFSSE-v1.5.0-macOS-universal.zip`, 5,940,412 bytes, SHA-256
`9a7653668ecffa21a63705b00f8a0befbe15c5153e9da51ab6e68a320741d630`): one
universal application for Apple silicon and Intel Macs (macOS 11 or later),
signed and notarized by Apple, with all the changes below and the Windows
changes of v1.4.2 and v1.4.3 (see "New on macOS"). `SHA256SUMS.txt` was
replaced to match; the other files are unchanged. Replaced later that day
with the F2 fix below (5,940,945 bytes, SHA-256
`a439c78737c3ac1d66013ec09e4250e3a4fef682c5ea727e433e55d145502262`).

**Updated again 2026-11-30 (same version, files replaced):**

- **PS Vita: the upscaled car movies play.** The cars' showroom movies and the
  attract movies closed at once on a black screen; only the movies at
  start-up played ([#14](https://github.com/Buyukcaglar/NFSSE/issues/14)).
  The movie player now gets its memory as physically contiguous memory,
  which the Vita's video decoder needs; before, it came from graphics memory,
  which is contiguous only until it fills up in pieces. The movie pack is
  unchanged. New `NFSSE-v1.5.0-PSVita-nodata.vpk` and `README-PSVita.txt`.
  The home screen (LiveArea) also has a new background picture.
- **Windows and macOS: F2's lower detail settings work again.** In a race they showed a
  broken picture: the view cut off on the right, the rest of the rows taken
  from the wrong place (reported by a player on Telegram). Fixed, with
  widescreen too; with Enhanced 3D on, the picture stays at full detail, as it
  is drawn at the screen's resolution anyway. New
  `NFSSE-v1.5.0-Windows-x64.zip` and `NFSSE-v1.5.0-macOS-universal.zip`; the
  consoles have no F2 key.
- The PS3 file is unchanged. `SHA256SUMS.txt` was replaced to
  match. Install the new file over the old one; settings and saves stay.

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

## New on macOS

The macOS file is the first since v1.4.1, so it also brings what v1.4.2 and
v1.4.3 changed on Windows:

- **The game copy is checked for damage** at the first start with a copy
  (CRC-32 of every file, once; remembered in `gamecopy.chk` in
  `~/Library/Application Support/NFSSE`). A damaged file is named at the start
  instead of hanging the game later in a race; such a copy can still be
  started on your word.
- **The left stick's widescreen hold can be turned off:** View menu, "Left
  Stick Held Switches Widescreen" (`stick_widescreen` in `nfsse.ini`, a
  RecompLauncher setting too). The left stick is the horn as well.
- **Quit in the game** ends the program from its main thread, in order (as on
  Windows and the PS Vita).
- In a **network game** the game keeps running while its window is not in
  front or is in the Dock: the other players wait for every machine.

## Console buttons

![PlayStation 3 button map](images/controls-ps3.jpg)

![PS Vita button map](images/controls-psvita.jpg)

## Tested

- Windows: regression tests (attract mode, a race, the 3D picture) pass.
- Network: two Windows copies raced for 1 h 34 min with every check line equal
  (1,702 of 1,702); Windows against the PlayStation 3 with every check line
  equal (49 of 49); PlayStation 3 against PS Vita played on the consoles.
- First gear at the green light: measured on Windows for every way of holding
  the buttons, and on a PlayStation 3 (accelerator held, gear up held).
- PlayStation 3: Select in a race switched widescreen on, off and on again.
- PS Vita: the sound fix was confirmed on a PS Vita. The movie fix: the 912x544
  car movies (512TR, 911, Diablo, NSX) and test files played to the end in the
  showroom on a PS Vita, all their memory given back each time.
- F2 detail settings: every setting checked on Windows with Enhanced 3D off and
  on, widescreen off and on; regression tests pass. On macOS every setting was
  checked in a race with widescreen on, Original and Enhanced 3D; regression
  tests pass on both halves.
- macOS: regression tests (attract mode, a race, the 3D picture) pass on the
  Apple silicon and the Intel half (the latter under Rosetta); the application
  started and checked a game copy in both halves. Network play on the Mac was
  not raced against another machine yet.

## Installation and controls

As before: see the [v1.0 notes](https://github.com/Buyukcaglar/NFSSE/blob/main/docs/RELEASE_NOTES_v1.0.md)
and the README file of each download (`README.txt` in the Windows and macOS
zips, `README-PS3.txt`, `README-PSVita.txt`). To update on Windows, unpack the
zip over the old one; on the Mac, replace `NFSSE.app` with the new one; on the
consoles, install the new package over the old one.
The settings, saves and game files stay.

## Files

| File | For |
| --- | --- |
| `NFSSE-v1.5.0-Windows-x64.zip` | Windows 10 / 11, 64-bit |
| `NFSSE-v1.5.0-macOS-universal.zip` | macOS 11 or later, Apple silicon and Intel |
| `NFSSE-v1.5.0-PS3-NFSSE0001-nodata.pkg` | PlayStation 3 with custom firmware or HEN |
| `NFSSE-v1.5.0-PSVita-nodata.vpk` | PS Vita / PlayStation TV with HENkaku / Enso |
| `README-PS3.txt`, `README-PSVita.txt` | installation and buttons of the console versions |
| `SHA256SUMS.txt` | checksums of the files above |

The separate launcher installer (`NFSSE-Installer-windows-x64.exe`) of the
last releases is no longer made. RecompLauncher and sp00nznet's
recomp-launcher work as before.

The Need for Speed is a trademark of Electronic Arts. This is a fan project,
not affiliated with or endorsed by Electronic Arts.
