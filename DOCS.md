# koboterm docs

- `README.md`: user-facing summary, install route and pairing.
- Below: the idea, the architecture, the crates, and how to verify.

## How to verify

- `cargo test` (host-side tests: terminal model, renderer, scheduler), or one test by name in one crate: `cargo test -p render streaming`.
- `cargo run -p koboterm -- probe`: host prints uname; on the device also fb and input info.
- Device build: `cargo zigbuild --release --target armv7-unknown-linux-musleabihf` (static, about 750 KB; builds FBInk via make). Deploy and look with the tools in TOOLS.md.
- Visual checks without tapping: `KOBOTERM_CONNECT=<machine> KOBOTERM_OSK=0 KOBOTERM_POPUP=brightness|text ./koboterm app --nickel leave`.

## The idea

A Kobo is a Linux ARM box with Wi-Fi and an e-ink framebuffer. koboterm turns it into a dedicated remote terminal: one tap opens a session to a configured host, a keyboard types into it, and the screen shows a terminal that stays readable despite e-ink's refresh behaviour. It is a native app on the device, not a plugin inside another reader.

## Architecture

Five layers, each behind a small interface so they can be developed and tested independently on a laptop before touching the device.

1. **Transport** — opens and keeps a session to the remote host. Must survive Wi-Fi sleep and reconnect without losing the session; this is a hard requirement, since Kobos drop Wi-Fi aggressively. Design the interface so a reconnecting transport (mosh-style) and a plain ssh transport are interchangeable.
2. **Terminal model** — parses the byte stream from the transport into a cell grid: characters, attributes, cursor, scrollback. Pure and host-testable. Emits *dirty regions*, not "redraw everything".
3. **Renderer** — turns dirty regions into e-ink framebuffer updates. This is where the project earns its keep (see constraints below). Owns the refresh scheduler.
4. **Input** — collects keystrokes from whichever sources are available and feeds them to the transport. Sources, in priority order: Bluetooth keyboard, on-screen keyboard, USB OTG serial. Each source is a separate module behind one interface.
5. **Shell** — launcher, host config, session lifecycle, and the device integration needed to start from the Kobo home screen and hand the screen back cleanly on exit.

Host-side simulator: the terminal model and renderer should run on a laptop against a fake framebuffer so rendering and refresh-scheduling logic can be iterated without a device in hand.

## Crates

- `crates/panel` — `Panel` trait (cell-addressed draw + refresh with a `Waveform`), `FakePanel` that logs refreshes for tests.
- `crates/term` — terminal model over `vt100`; `Terminal::snapshot()` returns a `Grid` of reduced cells.
- `crates/render` — the refresh scheduler. Diffs wanted grid vs shadow grid on every tick; debounce with a latency cap; row-band coalescing; ghost budget. Tests here are the "refreshes per second" metric.
- `crates/font` — BDF parser; ships Spleen 16x32 and 12x24 (BSD-2-Clause). Glyphs the font lacks render as a hollow box.
- `crates/fbink-sys` — raw FFI to FBInk. `build.rs` copies `third_party/FBInk` (git submodule, pinned) into `OUT_DIR` and runs its Makefile (`staticlib KOBO=true MINIMAL=true DRAW=1`) with the compiler cargo resolved. Bindings are pre-generated with bindgen for the ARM target and committed. Empty crate on non-Linux hosts.
- `crates/panel-fbink` — `FbinkPanel: Panel`. Writes glyphs straight into FBInk's mapped framebuffer, maps `Waveform` to DU / GL16 / GC16, refreshes via `fbink_refresh`. Linux only.
- `crates/transport` — `Transport` trait; `PtyTransport` (forkpty, host-tested) and `SshTransport` (russh in-process, pubkey auth, pty + shell/exec, resize; tokio runtime on a background thread so the main loop stays synchronous). `keygen` writes an OpenSSH ed25519 key pair. Host keys are not verified yet.
- `crates/px` — pixel canvas trait (fills, lines, antialiased circles, TrueType text via fontdue) + `FakeCanvas`; `FbinkPanel` implements it.
- `crates/pxui` — the reader-style chrome: `TopBar` (clock, battery, back arrow, sun / Aa / keyboard / gear / dots icons) and `Popup` (serif titles, double-ring draggable sliders, segmented choices). Fonts are Nickel's own Rakuten Sans UI / Rakuten Serif, loaded at runtime from `/usr/local/Trolltech/QtEmbedded-4.6.2-arm/lib/fonts`.
- `crates/input` — evdev touch parser (tested against recorded taps) and the grabbing `TouchDevice`.
- `crates/ui` — cell-grid widgets: on-screen keyboard, home screen (machines + tmux sessions), add-machine form.
- `crates/koboterm` — the binary: `probe`, `demo`, `keygen`, `run -- CMD` and `ssh user@host[:port] [--key PATH] [--cmd COMMAND]`. `--type TEXT` injects keystrokes 1 s apart, `--hold SECS` keeps the last screen after exit. The session loop in `main.rs` (`session::run`) is the shape of the real app: read transport, feed terminal, tick renderer every 10 ms.

Rebuilding the bindings after an FBInk bump: preprocess with `zig cc -target arm-linux-musleabihf -DFBINK_FOR_KOBO -DFBINK_MINIMAL -DFBINK_WITH_DRAW -E -P third_party/FBInk/fbink.h`, run `bindgen` on the result with `-- -target arm-linux-musleabihf` (needs `LIBCLANG_PATH=/Library/Developer/CommandLineTools/usr/lib`), allowlist `fbink_.*` functions and `FBInk.*`/`*_INDEX_[TE]` types, `--no-layout-tests --use-core`.
