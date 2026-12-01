# koboterm facts

- Tracker: none found (no Linear project, backlog folder or issue workflow in the repo). Unknown if one exists.
- Release flow: main only. Work goes straight to `main` on `origin` (git@github.com:usehomemade/koboterm.git). No CI workflows, no deploy; the device binary is built and pushed by hand with `tools/kobo-push`.
- Toolchain: Rust stable via `rustup` (Homebrew, `cargo` lives in `/opt/homebrew/opt/rustup/bin`; add that to PATH), `zig` + `cargo-zigbuild` for cross-compiling.

## Dev device facts (Kobo Clara BW, model 395)

Verified 2026-09-15 by running `koboterm probe` on the device:

- Kernel 4.9.77, `armv7l`, 32-bit userland, glibc 2.11.1 (ancient: static musl is the right call). MediaTek MT8110 "TPV board". 448 MB RAM. Root fs 1 GB with 720 MB free; `/mnt/onboard` is the 12 GB FAT user partition.
- Framebuffer `/dev/fb0`: driver `hwtcon` (MediaTek, not mxcfb), 1072x1448, 32 bpp, rotate=3, line_length 4288. FBInk knows this driver; do not hand-roll its ioctls.
- Input: `event0` gpio-keys, `event1` cyttsp5_mt (touch), `event2` power key. No keyboard devices until OTG/Bluetooth work.
- Present: busybox, wpa_supplicant, dhcpcd, hciconfig, OpenSSH 8.9 sshd. Missing: ssh client, scp, sftp-server, tmux, bluetoothd.
- Running: `nickel` (the reader UI), `hindenburg`, `sickel`, `fontickel`, `strickel`, `wmt_launcher` (MediaTek Wi-Fi/BT combo driver daemon), `mdpd`.

## Dev device access

Stock Kobo firmware ships `.kobo/ssh-disabled`; renaming it to `ssh-enabled` and rebooting gives `ssh root@<ip>` (first login asks to set a password; then add a key to `/.ssh/authorized_keys`, root's home is `/`). The device's sshd ignores non-interactive commands and has no scp/sftp, hence `tools/kobo-sh` and `tools/kobo-push`. The Kobo drops Wi-Fi when it sleeps; wake it before connecting.
