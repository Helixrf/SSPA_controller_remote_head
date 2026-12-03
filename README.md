# HelixRF Remote Head V4 — Firmware

Firmware for the **HelixRF Remote Head**, a second touchscreen control panel for the
**HelixRF SSPA V4** solid-state amateur-radio power amplifier.

The Remote Head connects to the amplifier's main display over your Wi-Fi network. It
shows the same screens and controls as the main panel, so you can operate the amplifier
from your operating desk while the amplifier itself sits elsewhere: under the desk, in
another room, or in the shack.

> Developed by S21RC · [www.helixrf.com](https://www.helixrf.com) · license@helixrf.com

---

## Features

- **Full amplifier control from a second screen:** band, antenna, operate/standby,
  protection and calibration pages, the same as on the main display.
- **Live telemetry:** forward/peak power, SWR, supply voltage and current, temperatures
  and fan speed, updated in real time during transmission.
- **Wi-Fi link to the main display:** finds the amplifier automatically on the local
  network (mDNS), or connects to an IP address you enter by hand.
- **One-time secure pairing:** the head shows a four-digit code. You confirm it once on
  the main display, and the head reconnects by itself after that.
- **Antenna rotator control:** jog and go-to-azimuth from the home screen when a rotator is
  fitted to the amplifier's controller.
- **Browser service page:** check the unit's information, pairing state and network status,
  enter the activation code, and install firmware updates over Wi-Fi.
- **Safe over-the-air updates:** new firmware goes into a spare slot. The running version
  stays as a fallback until the new one has started.

## Hardware

| Item | Requirement |
|---|---|
| Display board | ESP32-P4, 7-inch 1024 × 600 MIPI-DSI touch display, 32 MB flash (same model as the SSPA V4 main display) |
| Chip revision | **ESP32-P4 v1.x** for release v101 (see *Chip revision* below) |
| Amplifier | HelixRF SSPA V4 with its main display on current `display4` firmware |
| Network | 2.4 GHz Wi-Fi shared by the main display and the Remote Head |

## Downloads

Every release on the [Releases](../../releases) page has these files:

| File | Use it for |
|---|---|
| `remote4-vNNN_full.zip` / `remote4-vNNN_full.bin` | **First install** on a new or blank board. Complete image: bootloader, partition table and application. Flash at address **0x0**. |
| `remote4-vNNN.bin` | **Updating** a board that already runs Remote Head firmware: use the browser service page, or flash at address **0x20000**. |
| `SHA256SUMS.txt` | Checksums for checking your download. |

### Chip revision

ESP32-P4 boards ship with two silicon revisions (v1.x and v3.x), and each needs its own
firmware build. Release **v101 supports v1.x only.** A v3.x build will come in a later
release. If you are not sure which revision you have, connect the board and run:

```
esptool.py --chip esp32p4 chip_id
```

or send us the first lines of its boot log. Flashing the wrong build does **not** damage the
board. It does not start, and you can reflash it with the correct file.

## Installing

### First install (blank board)

1. Connect the display board to your PC with a USB-C cable.
2. Flash `remote4-vNNN_full.bin` at address **0x0**. Use either:
   - the Espressif web flasher (<https://espressif.github.io/esptool-js/>) in Chrome or Edge:
     *Connect* → add the file at offset `0x0` → *Program*; or
   - esptool from the command line:
     ```
     esptool.py --chip esp32p4 -b 460800 write_flash 0x0 remote4-vNNN_full.bin
     ```
3. Reset the board. The HelixRF splash screen appears.

### Updating (board already running Remote Head firmware)

1. On the Remote Head, open **Settings → Wi-Fi** and note the IP address.
2. Browse to `http://<ip-address>/` on a phone or PC on the same network.
3. Under **Firmware update**, check that the application name reads
   **HelixRF_Remote_V4**, then choose `remote4-vNNN.bin` and press **Upload & install**.
4. Reboot when you are asked to. Your settings and pairing are kept.

Do not update while the amplifier is transmitting. The service page blocks the upload
until transmission stops.

## First-time setup

1. **Wi-Fi:** on the Remote Head, open **Settings → Wi-Fi** and join the same network as the
   amplifier's main display.
2. **Find the amplifier:** the head searches for the main display automatically. If your
   network blocks mDNS, enter the main display's IP address under **Settings → Remote**.
3. **Pair:** the head shows a four-digit code, and the main display asks you to confirm the
   same code. Confirm it once on the main display. Later connections need no action.

## Activation

The firmware is free to download and use. Every unit shows a reminder until it is activated
with a code bought from HelixRF. Activation removes the reminder and supports continued
development of the HelixRF platform.

1. Find your unit's **Head ID** (format `XXXX-XXXX`) on the **License** screen, or on the
   **License** section of the browser service page.
2. Buy an activation code at [www.helixrf.com](https://www.helixrf.com), giving your
   Head ID. You can also scan the QR code on the License screen or email the ID to
   **license@helixrf.com**.
3. Your 108-character activation code arrives by email. It is tied to your Head ID and works
   only on that unit.
4. Enter the code on the **License** screen, or paste it into the browser service page
   (easier), and press **Activate**.

The activation is stored on the unit and stays through firmware updates.

## Support

- Website, purchases and documentation: [www.helixrf.com](https://www.helixrf.com)
- Activation and licensing: license@helixrf.com
- Bug reports and questions: open an [issue](../../issues) in this repository. Please include
  the firmware version from the **Info** screen and the main display's version.

## License

The firmware binaries in this repository are proprietary software © HelixRF / S21RC. You may
download them and install them on HelixRF Remote Head hardware. See [LICENSE.md](LICENSE.md)
for the full terms.
