# goodix-milan-driver (ASUS UX370UAR / Chip ID `0x2208xx`)

*[Italiano](README.it.md)*

Fork of [enBeg-Code/goodix-milan-driver](https://github.com/enBeg-Code/goodix-milan-driver)
adding support for the **Goodix GXFP3200** SPI fingerprint sensor with **Chip ID `0x2208xx`**
(tested with `0x002208a4`, **176 × 54 pixels**, Goodix Milan Type 2) found in the
**ASUS ZenBook Flip S UX370UAR / Q325UAR** (UX370 series), which previously only worked on Windows.

> **Supports both Milan variants automatically:**
> - **Chip ID `0x2202xx`** (108 × 88, e.g. ASUSPRO P5440FA / ExpertBook P5440)
> - **Chip ID `0x2208xx`** (176 × 54, e.g. ASUS ZenBook Flip S UX370UAR / Q325UAR)

It is a [libfprint](https://fprint.freedesktop.org/) driver, loaded as a TOD module by the
libfprint shipped with Ubuntu / Linux Mint, so the standard stack works unchanged: `fprintd`,
login screen (`lightdm` / GDM), lock screen (`cinnamon-screensaver` / GNOME), Polkit and
`sudo` through `pam_fprintd`.

> **Status: experimental.** Tested and working on **ASUS ZenBook Flip S UX370UAR** running
> **Linux Mint 22.3 (Ubuntu 24.04 base)** with kernel `7.0.0-44-generic` (HWE) and
> `libfprint-2-tod1`. Feedback from other UX370 / `0x2208xx` laptops is very welcome.

## Supported hardware

Check whether your laptop has the sensor:

```bash
ls /sys/bus/spi/devices/ | grep GXFP3200
```

This fork targets **Chip ID `0x2208xx` (`176 × 54`)** and handles the UX370UAR-specific
requirements:

- **ACPI modalias wildcard**: matches `acpi:GXFP3200:*` (UX370UAR exposes `acpi:GXFP3200:GXFP3200:`).
- **Hardware GPIO reset**: UX370UAR BIOS boots with the sensor reset pin (`GPP_F10`, line `130`
  on `INT344B:00`) held LOW; the driver pulses it at open time and installs a systemd drop-in
  (`/etc/systemd/system/fprintd.service.d/10-goodixmilan-gpio.conf`) granting `fprintd` access
  to `char-gpiochip`.
- **Milan Type 2 (`0x2208`) init & capture protocol**: post-reset enable sequence, 32-byte
  factory OTP calibration read (`0x005C`), `0x2208` init/capture register tables, and
  `176 × 102` (82 active bytes/row, 54 px/row) unpack + transpose to `176 × 54` with
  CRC-32/MPEG-2 verification.

## Install (Ubuntu / Linux Mint / Debian with TOD libfprint)

```bash
git clone https://github.com/filippobrundia/goodix-milan-driver.git
cd goodix-milan-driver
sudo ./install.sh --pam-retries
```

The script installs the build dependencies (`build-essential`, `pkg-config`,
`libfprint-2-tod-dev`, `fprintd`, `libpam-fprintd`), builds and installs the TOD module,
installs the `spidev` udev rule and the `fprintd` GPIO systemd drop-in, restarts `fprintd`,
and enables fingerprint authentication in PAM (with 3 attempts before password fallback when
using `--pam-retries`).

Then enroll one or more fingers (running with `sudo` avoids Polkit claim conflicts while PAM
fingerprint auth is active):

```bash
sudo fprintd-enroll -f right-index-finger "$USER"   # 12 touches, shift finger slightly each time
sudo fprintd-enroll -f left-index-finger "$USER"    # optional second finger
fprintd-verify
```

To reset all enrolled fingers and start fresh:

```bash
sudo fprintd-delete "$USER"
```

Distributions whose libfprint has no TOD support (e.g. Fedora, Arch) need the driver built
into libfprint itself; this is not packaged yet.

## Uninstall

```
sudo ./uninstall.sh
```

Enrolled prints stay in `/var/lib/fprint` until removed with `fprintd-delete <user>`.

## How it works

- **Protocol**: plain register reads/writes over SPI; an image is captured with a short
  command sequence and read from a FIFO in 4 KiB chunks (so the default `spidev` buffer
  size is enough). Full description in [docs/PROTOCOL.md](docs/PROTOCOL.md).
- **Images**: 176 × 54 pixels (on `0x2208xx`), 12 bit; the finger is the difference between a
  frame and an empty-sensor background, refreshed whenever the sensor is free.
- **Matching**: the sensor is too small for libfprint's minutiae matcher (NBIS finds 1-2
  minutiae per image), so the driver has its own matcher (`src/gm-match.c`, plain C):
  ORB-like keypoints with RANSAC geometric verification. A template is 12 images; a
  verification takes about 0.1 s.
- **Accuracy** (one person, 4 fingers, 50 images): no false accepts, about 7-12% false
  rejects per touch. More data is needed; see *Contributing*.

## Security notes

Fingerprint unlock is a convenience feature. This driver has no liveness or anti-spoofing
detection, and its accuracy has only been measured on a small dataset. Your password always
remains a valid alternative. Templates are stored by `fprintd` in `/var/lib/fprint`,
readable only by root.

## Troubleshooting

- `journalctl -u fprintd -b` shows the driver messages; for more detail run
  `sudo systemctl stop fprintd` and `sudo G_MESSAGES_DEBUG=all /usr/libexec/fprintd`.
- `ls /sys/bus/spi/devices/spi-GXFP3200:00/spidev` must list `spidev0.0` (or similar).
  If not, reload the rule: `sudo udevadm trigger --action=add /sys/bus/spi/devices/spi-GXFP3200:00`.
- Only one program at a time may talk to the sensor: stop `fprintd` before using the tools.

## Contributing

`tools/` contains Python scripts to test the sensor, collect images and evaluate the matcher
(`pip install numpy opencv-python-headless pillow`):

```
sudo systemctl stop fprintd
sudo python3 tools/gmsensor.py                 # chip ID and one frame
sudo python3 tools/collect.py right-index 20   # guided collection into ./dataset
make libgmmatch.so && python3 tools/eval_matcher.py dataset
```

Collected images are biometric data: keep them private, do not attach them to issues or pull
requests. Reports of accuracy numbers from `eval_matcher.py` are very useful.

Possible next steps: finger detection with the sensor's FDT interrupt mode instead of
polling, OTP calibration, support for other Milan chip IDs, upstreaming the driver into
libfprint.

## Related projects

Other community drivers for the same sensor, developed independently:

- [bchapoton/goodix-gxfp3200-linux](https://github.com/bchapoton/goodix-gxfp3200-linux):
  tested on the ASUSPRO P5440FA (Debian 13); libfprint rebuilt with the driver and
  installed in `/usr/local`, SIFT-based matcher, resets the sensor through its GPIO after
  suspend/resume.
- [guillermodoghel/goodix-gxfp3200-linux](https://github.com/guillermodoghel/goodix-gxfp3200-linux):
  tested on the ASUS ZenBook 13 UX331F (Arch); `goodixspi` driver with a correlation matcher,
  replaces the system libfprint.

This project differs mainly in being a TOD module for the stock Ubuntu libfprint, in having
a dependency-free C matcher and in reading the image FIFO in chunks, so the default `spidev`
buffer is enough. Pick the one that fits your system; joining efforts is welcome.

## Credits

- **Original driver & matcher**: developed by **enBeg** ([enBeg-Code/goodix-milan-driver](https://github.com/enBeg-Code/goodix-milan-driver))
  with the assistance of **[Claude](https://www.anthropic.com/claude)** (Anthropic).
- **ASUS UX370UAR / Chip ID `0x2208xx` (`176 × 54`) port**: hardware testing by **Filippo**
  (`filippobrundia`), with ACPI/protocol reverse-engineering and driver adaptation assisted by
  **Antigravity** (Google DeepMind). This is stated openly so that users and reviewers know
  how the code was produced; as with any driver, please review it before trusting it.

## Did it work on your laptop?

If this driver brought your fingerprint sensor back to life on Linux:

- Leave a **⭐ Star** on this repository so other ASUS ZenBook / Goodix `GXFP3200` users can find it more easily.
- Drop a quick comment in [Issues](https://github.com/filippobrundia/goodix-milan-driver/issues) or [Discussions](https://github.com/filippobrundia/goodix-milan-driver/discussions) with your laptop model, chip ID, and Linux distro — knowing it helped someone else is always great to hear!

## Support the upstream project

If this driver is useful to you, you can support the project with a donation:

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-blue.svg)](https://paypal.me/enbeg)

Donations are entirely voluntary and come with no obligation on either side: they do not buy
support, features or any guarantee. The driver is and will remain free.

## Legal

This project is not affiliated with, authorized or endorsed by Goodix or ASUS. "Goodix" is
used only to identify the hardware. The protocol was obtained by analysing the behaviour of
the device and of the Windows driver solely to achieve interoperability (EU Directive
2009/24/EC, art. 6). The repository contains no vendor code, firmware or binaries.

## License

[LGPL-2.1-or-later](LICENSE), the same license as libfprint.
