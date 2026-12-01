# koboterm

koboterm: an SSH terminal client for Kobo e-readers. Sit with a Kobo, connect to a remote machine, and work in a terminal (the primary use case is running Claude Code over SSH). A Rust workspace (crates under `crates/`, FBInk as a pinned git submodule) cross-compiled with zig to a static ARMv7 binary that runs on the device, launched from NickelMenu. Status: usable by its author. Missing: packaged installer (KoboRoot.tgz), host key verification, idle sleep, physical keyboards. License is GPL-3.0-or-later because FBInk is linked in. `README.md` is the user-facing summary.

The instructions for agents are split into:

- RULES.md: what to always or never do in this repo (the design constraints).
- FACTS.md: branches, tracker, the dev device, accounts.
- DOCS.md: the idea, architecture, crates, and how to verify.
- TOOLS.md: koboterm-only command-line tools (`tools/`).

@RULES.md
@FACTS.md
@DOCS.md
@TOOLS.md
