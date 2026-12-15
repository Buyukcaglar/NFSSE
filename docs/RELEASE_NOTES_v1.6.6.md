# NFSSE v1.6.6 — Hide the rev counter and map, louder race music

v1.6.6 adds two options to the native port of The Need for Speed: Special
Edition for **Windows, PS3 and PS Vita**. Both are off at first, can be
switched at any time, also during a race, and are remembered. The macOS file
is still v1.6.5, without them.
Network play works between v1.5.0 and later.

**The downloads contain no game data. You need your own copy of the game**
(the CD, or a full copy of it): `NFS_WIN.EXE` (1,069,056 bytes) with the
`FRONTEND`, `GAMEDATA` and `SIMDATA` folders. The English files are used.

## New

- **Hide the rev counter and map**
  ([#25](https://github.com/Buyukcaglar/NFSSE/issues/25)). One switch hides
  both in the bumper and chase views. The bar at the top and the cockpit view
  stay as they are.
- **Louder race music**
  ([#26](https://github.com/Buyukcaglar/NFSSE/issues/26)). Lowers the engine,
  tyre and other effects during a race, so the race's music is easier to hear.
  The race as a whole becomes quieter, so you may want to turn your speakers
  up. The game's own volume sliders still count.

| | Rev counter and map | Louder race music |
|---|---|---|
| Windows | "Hide rev counter and map" in the window's system menu (Alt+Space) | "Louder race music" in the same menu |
| PS3 | hold L1 + R1, press D-pad down | hold L1 + R1, press D-pad up |
| PS Vita | Select + D-pad down | Select + D-pad up |

In `nfsse.ini` on Windows: `hide_gauges` and `loud_music` (0 or 1); both are
also in RecompLauncher's settings.

The options were tested on Windows. The PS3 and PS Vita files are built from
the same game code, but the new button combinations have not been confirmed on
a console yet. Please open an issue if one doesn't work.

## Files

- `NFSSE-v1.6.6-Windows-x64.zip`: `NFSSE.exe`, `README.txt`, `LICENSE.txt`,
  `recomplauncher.json`. Replace the old `NFSSE.exe`; settings and saves stay.
- `NFSSE-v1.6.6-PS3-NFSSE0001-nodata.pkg` and `README-PS3.txt`: install the
  package over the old one; settings and saves stay.
- `NFSSE-v1.6.6-PSVita-nodata.vpk` and `README-PSVita.txt`: install with
  VitaShell over the old one; settings and saves stay.
- `NFSSE-v1.6.5-macOS-universal.zip`: unchanged from v1.6.5.
- `SHA256SUMS.txt`: checksums of all files.

By Onur BUYUKCAGLAR, with Anthropic Claude AI assistance.
