# Peregrine 0.2.0

The first public release. Windows 10 and 11 (64-bit), a zip with no installer.

## New

- **Games**: fixes made for one game each. *Sheepy: A Short Adventure* is the first:
  it draws a smaller picture and scales it up sharp, so pixel art stays crisp and a
  weak laptop has far less work. Pick Balanced, Performance or Quality, click "Make
  Sheepy run better", and "Put it back" returns the game file exactly as it was
  installed (checked by its checksum). Peregrine finds the game through Steam, and
  changes nothing while the game runs or Steam is updating it. Saves are never touched.
- **PC tips**: Windows settings that can help games (Game Mode, background recording,
  power mode and more), each explained in one line, with one-click apply and undo.
- **Updates**: Peregrine checks a signed update list when it opens and updates itself
  with one click: it downloads, checks the signature and checksum, swaps itself in
  without an administrator and keeps the previous version as `peregrine.old.exe`.
- **Boost**: a windowed game shown full screen and sharper by Peregrine's own
  upscaler, Glide's generated in-between frames (2x, 3x, 4x), and the delay and
  graphics cost it adds, shown live.

## Measured

- Sheepy fix (Balanced), our lab test on a laptop with Intel Iris Xe graphics at 1080p
  (the game's own files run in Chrome on the laptop's graphics, frames uncapped): the
  heaviest level from about 94 to about 200 frames a second.
- Glide 2x on an RTX 3060 PC with a 60 Hz screen, Peregrine's own test game:
  29.6 frames a second shown as 59.5, with about 55 ms of added delay (about 27 ms with
  upscaling alone). Cutting this delay is being worked on.

## Known limits

- Not code-signed yet: Windows SmartScreen asks once ("More info", "Run anyway").
- Not yet tested on Windows 10 or on laptops with two graphics chips.
- How much each PC tip helps is not measured yet; each tip says so.
- If Steam updates Sheepy or verifies its files, the fix is gone; click the button
  again.

## Files

- `Peregrine-0.2.0-windows.zip`: the download (peregrine.exe, WebView2Loader.dll and
  "How to use Peregrine.txt").
- `peregrine-0.2.0-windows-x86_64.exe`: the same peregrine.exe, for in-app updates.
- `feed.json` + `feed.json.sig`: the signed update list.
- `SHA256SUMS` + `SHA256SUMS.sig`: checksums, signed with Peregrine's release key
  (see the README for how to check them).

SHA-256:
    ff6064988732b86ae066873de454f62b30302ef6694e2971d7861ad1d4e62f69  Peregrine-0.2.0-windows.zip
    5a759891b4dc54eae0c9e5a9b5d081571be4bceb6e036f8173b012e110b72698  peregrine-0.2.0-windows-x86_64.exe
