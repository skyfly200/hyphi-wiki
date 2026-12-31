# Firmware Overview

*Names on this page: Hyphi Stem (was GlowFlora Clip), Hyphi Planter (was GlowFlora Home).*

Hyphi devices use different firmware depending on the product line.

| Product Line | Firmware | Controlled By |
|---|---|---|
| Home (Hyphi Planter, Stem) | WLED | WLED app / web UI |
| Wearable & Flow | Custom BLE firmware | Hyphi Hub PWA |

---

## WLED for home devices

[WLED](https://wled.me) is open source LED effects firmware for ESP32. Hyphi home devices ship with WLED pre-flashed.

- [WLED Setup →](./wled-setup): First flash and network config
- [WLED Custom Config →](./wled-config): LED count, current limit, presets
- [Flashing Guide →](./flashing): esptool, Arduino IDE, web flasher
- [OTA Updates →](./ota): Over-the-air firmware updates

## Wearable and flow devices

Wearable and flow-line devices run custom BLE firmware implementing the OWLS protocol. They connect straight to the Hyphi Hub app on your phone, so they work without Wi-Fi.

- [BLE Device Firmware →](./owls-fw): Build, flash, and service status
