# Buildroot patch: Biometric Attendance & Access Control System

`attendd-buildroot.patch` has all the Buildroot changes of the final project.
The code of the project: https://github.com/dororiya/Biometric-Attendance-Access-Control-System

**Source of the patch:** the Buildroot package `rpi-buildroot-2026.08.tar.gz` from Logtel (edited by Allon).

## How to use it

```
tar xzf rpi-buildroot-2026.08.tar.gz
cd rpi-buildroot-2026.08
git apply <this folder>/attendd-buildroot.patch
make trn_raspberrypi5_defconfig
make
```

For Wi-Fi, write your network name and password in
`board/raspberrypi/logtel-overlay/etc/wpa_supplicant.conf` before `make`. Ours are not in the patch.

## What changed

`board/raspberrypi5` is a link to `board/raspberrypi`. The overlay is `board/raspberrypi/logtel-overlay`:
Buildroot copies its files into the image.

| File | New or changed | What it does |
|---|---|---|
| `configs/trn_raspberrypi5_defconfig` | changed | adds our packages and the time zone Asia/Jerusalem |
| `board/raspberrypi/config_5.txt` | changed | turns on UART2 for the fingerprint sensor |
| `board/raspberrypi/post-build.sh` | changed | makes `/var/log` a real folder, so the logs stay after a reboot |
| `package/civetweb/civetweb.mk` | changed | builds CivetWeb with WebSocket, for the live feed |
| overlay `etc/init.d/S99attendd` | new | starts attendd at boot |
| overlay `etc/rsyslog.d/attendd.conf` | new | writes the log of attendd to `/var/log/attendd.log` |
| overlay `etc/avahi/avahi-daemon.conf` | new | the default avahi file plus `host-name=attendance`, for `attendance.local` |

## Packages we added

| Package | Why |
|---|---|
| sqlite | the database: users, events, sign-ins |
| civetweb (library) | the web server inside attendd |
| avahi (daemon) | the name `attendance.local` |
| ntp | the correct time from the internet |
| rsyslog | the log file of attendd |
| dropbear | SSH, to copy files and work on the Pi |

libgpiod (the relay) was already in the package we got.
