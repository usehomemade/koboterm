# koboterm rules

## Design constraints

These drive every rendering and networking decision.

- **E-ink refresh is the whole problem.** Full refreshes are slow and flash; partial refreshes ghost. Streaming output and spinners (Claude Code does both constantly) will hammer a naive implementation. The renderer must batch and debounce redraws, refresh only dirty regions, coalesce rapid updates to the same region, and schedule periodic full refreshes to clear ghosting. Treat "refreshes caused per second of output" as a first-class metric with a test.
- **Sessions must outlive Wi-Fi.** Reconnect transparently; never make the user re-login after the device naps.
- **Input is scarce and slow.** Bluetooth keyboard is the target experience. The on-screen keyboard is a fallback, not the plan.
- **One tap to a prompt.** Launch, connect to the default host, show a shell. Configuration lives in a file, not a settings UI, at least initially.
- **Readability over fidelity.** Prefer a large, clear monospace font and a conservative colour-to-grey mapping over exact terminal colours.

## Building

- Target is `armv7-unknown-linux-musleabihf`, fully static, so the Kobo's old glibc is irrelevant.
- FBInk knows the device's framebuffer driver; do not hand-roll its ioctls.
- End-user install must be a `KoboRoot.tgz` dropped into `.kobo/` over USB (the same route NickelMenu and KOReader use), with zero manual steps. The dev SSH route is a development convenience only.
- Edit `AGENTS.md`; `CLAUDE.md` is a symlink to it.
