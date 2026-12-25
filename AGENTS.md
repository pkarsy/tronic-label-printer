# AGENTS.md

## Project

`label` is a single-binary, Linux-only command-line tool that prints text labels
on a Tronic Thermal Label Printer (IAN 517574_2510, Model 6326 / DP-L13) over
Bluetooth Classic SPP/RFCOMM, with no phone app.

Two docs are the specification and user manual; keep them in sync with behavior
changes:

- `README.md` — user-facing usage, options, platform requirements, troubleshooting.
- `PROTOCOL.md` — reverse-engineered printer command set and raster format
  (only commands the driver actually sends).

## Build and run

- Requires Go 1.26+ on Linux. Module name is `label`, so `go build` produces
  `./label` (already in `.gitignore`).
- Debug build: `go build` (keeps panic line numbers and symbols).
- Release build: `./build.sh` runs
  `CGO_ENABLED=0 go build -ldflags="-s -w" -trimpath`. Pure Go, no cgo/C
  toolchain. A stripped binary loses line numbers in panic traces.
- No test files, linter config, or CI exist in this repository.
- Rendering changes can be checked without a printer or tape:
  `./label -save-image [-border] [-scale N] "TEXT"` writes `<text>.png` in the
  current directory and never touches Bluetooth. The PNG is rotated back so text
  reads horizontally; the printed raster is not.
- Bluetooth, `bluetoothctl`, `fc-match`, and real printing cannot be verified
  without the hardware. Be conservative with changes to socket, protocol, or
  terminal handling.

## Architecture

Everything lives in `package main`, split across two files:

- `main.go`
  - CLI flag parsing and mode dispatch (`main`, `runOnce`, `runSession`,
    `runStatus`, `runSetAutoOff`, `runSaveImage`).
  - Bluetooth device discovery/cache lookup (`resolveAddr`, `scanFor`,
    `lookupCached`, `runBluetoothctl`) and RFCOMM socket I/O (`connect`,
    `dialSPP*`, `sppConn`, `parseBDAddr`).
  - Printer queries, job framing, and print sequencing (`printText`, `buildJob`,
    `query`, `waitDone`, `batteryPercent`, `autoOffMinutes`, `setAutoOff`).
  - Font discovery/parsing (`findFont`, `resolveFont`, `parseFontFile`,
    `fontFace`, `fontMetrics`).
  - Text layout and rendering (`splitExplicit`, `splitTwo`, `fitFont`,
    `renderImage`, `renderLabel`, rotation/centering, raster conversion,
    PNG preview).
  - Interactive readline/terminal handling (`lineReader`, `historyFile`).
- `cache.go`
  - Name → MAC address cache at `$XDG_CACHE_HOME/label/addr` (default
    `~/.cache/label/addr`), lines of `name<TAB>address`, written atomically and
    sorted. Cache failures are deliberately ignored.

Control/data flow:

1. `main` validates flags before Bluetooth work where possible (bad `-auto-off`,
   too many explicit lines, negative `-autosplit`, bad `-fontfile`), then
   dispatches:
   - `-save-image` render-only path, no printer lookup.
   - Otherwise `resolveAddr` (`-addr`; BlueZ paired list; BlueZ all devices;
     local cache; 8-second discovery burst via `bluetoothctl`).
   - `-auto-off` and `-status` connect, act, and exit.
   - No TEXT → session mode. With TEXT → one shot if `-once` or stdin is not a
     terminal; otherwise print first label then stay in session mode.
2. `printText` reads status first (retrying up to 3 times), refuses if NO PAPER
   or no answer, renders the label, writes the full job, then waits for the
   printer's **second** `"OK"` (it sends one on acceptance and another on
   completion) with a 10-second timeout.
3. `renderImage` resolves/parses the font, handles `\n` or automatic two-line
   splitting, auto-fits the font (90% of head width and label length), lays out
   centered text at DPI 72, rotates 90° clockwise (`rasterRotateDeg`), centers
   across the 96-dot head and along the `-len` label, then `imageToRaster`
   converts to 1-bit MSB-first with black=1. `buildJob` wraps it in the exact
   byte sequence documented in `PROTOCOL.md`.

Session mode (`runSession`) connects once. A reader goroutine handles input and
printing; the main goroutine runs three tickers: idle timeout, keep-alive battery
query (half the printer's auto-off interval, clamped 30s–5min) that prevents the
printer sleeping, and a 1-second `linkAlive` peek (`MSG_PEEK|MSG_DONTWAIT`) to
detect the printer switching off. `printing` atomic guards keep-alive replies
from interfering with `waitDone`.

## Non-obvious constraints and gotchas

- **Classic SPP only**, never BLE (`ML Printer_BLE`). BLE answers commands but
  drives the tape backwards/drops characters. Default lookup name is
  `ML Printer`; channel is RFCOMM 1 (Serial Port profile `0x1101`).
- **RFCOMM framing is done by the kernel.** Write bare command bytes; do not
  add RFCOMM headers. `SockaddrRFCOMM.Addr` expects the MAC in little-endian
  byte order, which `parseBDAddr` handles.
- **Job command order is critical.** Wake bytes (`00` ×12) must precede enable.
  Swapping them makes the printer reverse into its mechanical stop. Enable/stop
  commands (`10 FF F1 03` / `10 FF F1 45`) are model-family-specific (Lujiang);
  wrong pair prints nothing silently.
- **Printer status bits are mostly dead on this model.** Only `statusNoPaper`
  (`0x04`) is reliable; cover/head bits never change. `statusLowBatt` (`0x08`)
  is unverified. Battery has no charging flag and readings on charge can be 100%
  or true level; do not infer charging state. The charger does not keep the
  printer awake; auto-off still runs.
- **Printer auto-off timer counts Bluetooth silence, not link presence.** A
  session can be killed mid-idle unless it queries periodically. `-auto-off 0`
  is not "never"; code rejects values < 1.
- **A job's `"OK"` (and `"O"` = `0x4F`) can look like status bits**, so
  `query()` drains pending input before sending a query. `waitDone` counts two
  `"OK"` occurrences and treats timeout as failure.
- **Cache invalidation is intentionally narrow:** only `EINVAL`/`ENODEV` mean the
  remembered address is bad; `EBUSY` and `EHOSTDOWN` leave the cache intact so
  an off/busy printer does not trigger rescans. `-addr` is never cached.
- **Font parsing:** use `golang.org/x/image/font/sfnt` (not freetype; freetype
  rejects `.ttc` and some valid `.ttf` kern tables). Fonts are cached process-wide
  via `sync.Once`; `.ttc` collections use their first face. Font size/DPI is 72
  so points equal pixels. Width comes from `gg.MeasureString`, but line height
  must come from `fontMetrics` because gg's reported height clips descenders.
- **Text splitting:** `\n` in the text is the two characters backslash+n (as
  passed by a shell), not a newline byte. Explicit breaks allow at most 2 lines.
  Automatic splitting happens only if the two-line font is > `-autosplit` times
  the single-line font (default 1.3); no automatic hyphen is inserted.
- **Rotate direction matters:** rendered text is rotated 90° clockwise so it
  reads along the tape; `-save-image` rotates by `-90` only for the PNG. Using
  another angle puts the raster sideways or exceeds the 96-dot head.
- **Terminal restoration on hard exit:** on idle timeout the session calls
  `RestoreTerminal()` then `os.Exit(0)` because `lr.Close()` blocks on pending
  readline input and a lingering process would hold the RFCOMM port, making the
  printer appear busy. Use `isTerminal` (termios ioctl, not file mode) to decide
  interactive behavior; `/dev/null` is also a char device.
- **`-save-image` must never touch Bluetooth** and refuses to overwrite without
  a clear `y`/`yes`; non-filesystem-safe characters in text are sanitized for
  the output filename.
- **Go binary output:** plain `go build` is the intended workflow; `build.sh` is
  for distributing a smaller static stripped binary. Do not commit `label`.

## Style conventions

- Comment-heavy code: comments explain *why* (hardware measurements, protocol
  quirks, failure modes) rather than restating what the code does. Preserve and
  extend this rationale style when changing hardware/protocol behavior.
- User-visible messages and errors are plain sentences, often with actionable
  guidance. Usage/validation errors exit with code 2; runtime failures exit 1.
- Keep behavior changes reflected in `README.md` (including the full Options
  list and text rules) and, for protocol/job changes, in `PROTOCOL.md`.
- Commits in this repo are small, focused, and descriptive of behavior changes.
