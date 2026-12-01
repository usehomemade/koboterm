# koboterm tools

The scripts in `tools/`. The device's sshd ignores non-interactive commands, so these wrap it.

```sh
tools/kobo-push target/armv7-unknown-linux-musleabihf/release/koboterm /tmp/koboterm   # deploy (about 1 min)
echo "/tmp/koboterm probe" | tools/kobo-sh                                              # run on device
echo "/tmp/koboterm demo" | tools/kobo-sh                                               # scripted session on the e-ink screen
tools/kobo-shot shot.png                                                                 # screenshot of the device (half size PNG)
echo "/tmp/koboterm keygen" | tools/kobo-sh                                             # device key -> /mnt/onboard/.adds/koboterm/id_ed25519
printf '/tmp/koboterm ssh tunc@192.168.0.199 --type "uname -a\\n" --type "exit\\n"\n' | tools/kobo-sh   # remote session (Mac with Remote Login on)
```
