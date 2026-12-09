# Peregrine

A game booster for Windows, made by Open Zenith.

- **Game fixes**: fixes made for one game each, applied with one click and put back
  exactly as they were with another. The first is for *Sheepy: A Short Adventure*.
  Your saves are never touched.
- **PC tips**: Windows settings that can help games, each explained in one line,
  turned on and undone with one click. Ones that need an administrator only explain how.
- **Boost**: shows a windowed game full screen and sharper with its own upscaler,
  optionally adds generated in-between frames ("Glide", 2x, 3x or 4x), and shows the
  delay and graphics cost it adds, live.
- **Updates**: Peregrine checks for a new version when it opens. Every update is
  signed; Peregrine refuses one that does not match the signature, and keeps the
  previous version beside it.

Peregrine is **free to use**. Its source code is not published; this repository
holds only the downloads, release notes and screenshots.

## Download

[Peregrine 0.2.0 for Windows 10 and 11 (64-bit)](https://github.com/TANK-12/peregrine/releases/download/v0.2.0/Peregrine-0.2.0-windows.zip)
· [all releases](https://github.com/TANK-12/peregrine/releases)
· [openzenith.app/peregrine.html](https://openzenith.app/peregrine.html)

1. Right-click the zip and pick "Extract All...", into a folder of your own
   (for example Documents, not Program Files).
2. Open the Peregrine folder and double-click `peregrine.exe`. No installer and no
   administrator needed.
3. Peregrine is not code-signed yet, so Windows may say "Windows protected your PC"
   the first time. Click "More info", then "Run anyway".

It needs Microsoft Edge WebView2, which Windows 10 and 11 normally have. The zip also
holds "How to use Peregrine.txt".

## What we measured

Only measured numbers, with where they come from:

- **Sheepy fix** (Balanced): in our lab test on a laptop with Intel Iris Xe graphics at
  1080p (the game's own files run in Chrome on the laptop's graphics, frames uncapped), the
  game's heaviest level went from about 94 to about 200 frames a second. On a PC that already
  holds the screen's refresh rate the frame rate stays the same and the graphics card works
  less.
- **Glide 2x** on our test PC (RTX 3060, a 60 Hz screen, Windows 11), with Peregrine's
  own test game: 29.6 frames a second shown as 59.5, adding about 55 ms of delay
  (about 27 ms with upscaling alone). Cutting that delay is the next piece of work.

Not measured yet: Windows 10, laptops with two graphics chips, and how much each
PC tip helps (each tip says "not measured yet" until it is).

## Screenshots

| | |
|---|---|
| ![Games page](screenshots/games.png) | ![PC tips page](screenshots/pc-tips.png) |
| Games: the Sheepy fix with its Balanced, Performance and Quality choices. | PC tips: each setting explained in one line, with one-click undo. |
| ![Boost page](screenshots/boost.png) | ![Focus page](screenshots/focus.png) |
| Boost: Scaling, Glide and Focus with live numbers (demo numbers). | Focus: full detail where you look (demo numbers). |

The Games and PC tips shots were taken on Windows during our update test, so they show
a "New version 0.2.1" notice and a "Sheepy fix, newer profile (update test)" row from test
builds; 0.2.0 is the current release.

## Checking a download

Each release has `SHA256SUMS`, signed with Peregrine's release key (ed25519) in
`SHA256SUMS.sig` (hex). The public key is
`d4dc27072e08d1036d1fc89afafc87d0f50cfec26259cdd28f70eb9d8c5820d4`, also as
[`peregrine-release-key.pem`](peregrine-release-key.pem); it is the same key built into
Peregrine for its updates.

On Windows (PowerShell), compare with the line in `SHA256SUMS`:

```powershell
Get-FileHash .\Peregrine-0.2.0-windows.zip -Algorithm SHA256
```

On Linux, check the signature and the files:

```sh
tr a-f A-F < SHA256SUMS.sig | basenc --base16 -d > SHA256SUMS.sig.bin
openssl pkeyutl -verify -pubin -inkey peregrine-release-key.pem -rawin \
  -in SHA256SUMS -sigfile SHA256SUMS.sig.bin
sha256sum -c --ignore-missing SHA256SUMS
```

## Updates and privacy

When it opens, Peregrine reads its signed update list
(`https://openzenith-releases.pages.dev/peregrine/feed.json`, a copy of the
`feed.json` attached to each release). That is a plain download: it sends nothing
about you or your PC, and Peregrine has no account and no analytics. Game fixes and PC tips stay on your PC.

## Questions

Ask on [openzenith.app](https://openzenith.app/ask.html) or open an issue here.
