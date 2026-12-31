# GlowFlora Hardware

<StatusBadge type="hardware" /> <StatusBadge type="wip" />

*Names on this page: Hyphi Stem (was GlowFlora Clip), Hyphi Planter (was GlowFlora Home).*

GlowFlora is Hyphi's line of glowing flowers. Some clip onto you, and some sit on a shelf.

## Product Line

| Product | MCU | Power | Status |
|---------|-----|-------|--------|
| [Hyphi Stem](./clip) | — | Coin cell (CR2032) | ✅ Available |
| [Hyphi Planter](./home) | ESP32 (Xiao S3) | 18650 × 1 | V1.0, coming soon |
| [GlowFlora Go](./go) | ESP32 | Battery pack | Early prototype, custom firmware |

## Shared Architecture

Planter and Go share:
- **ESP32** as the main MCU (Wi-Fi + BLE, Arduino-compatible)
- **WLED** firmware out of the box
- **WS2812B** addressable LEDs
- **OWLS** BLE protocol for app control
- **JLCPCB** manufactured PCBs

## Key Design Decisions

### Xiao vs Embedded Module
Planter and Go use ready-made Seeed Xiao ESP32 boards because they're quick to prototype with. For production we may put the ESP32 straight on our own board. It makes the USB part cleaner and costs less in larger numbers.

### Current Limiting
All products implement hardware current limiting to protect LEDs and battery. See the [Current Limit Config](../diy/current-limit) page for resistor calculations and configuration.

## Links

- [Hyphi Stem →](./clip)
- [Hyphi Planter →](./home)
- [GlowFlora Go →](./go)
