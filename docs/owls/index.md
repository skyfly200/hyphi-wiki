# OWLS Protocol

<StatusBadge type="wip" /> <StatusBadge type="hardware" label="BLE" />

**Open Wireless Lighting Standard.** An open standard for lights that work together. The goal is that any light can find the others nearby and stay in sync with them, with no central hub. Today it covers how an app controls one light, and the mesh part is a draft.

## Goals

- **Device-agnostic:** any MCU with BLE (ESP32, Nordic nRF52xx, etc.) can implement OWLS
- **Hub-free:** the lights pass messages to each other, so one failing doesn't stop the rest
- **Open:** fully documented, free to implement
- **Composable:** each light tells the app what it can do, and the app uses the parts it knows

## Status

| Component | Status |
|-----------|--------|
| BLE service UUIDs | Documented |
| Characteristic UUIDs | Documented |
| Characteristic formats | Documented |
| Metadata service | Documented |
| Device discovery (NFC/QR) | See [Hyphi Hub](../hub/discovery) |
| Mesh topology spec | Draft |
| Reference firmware | In progress |
| Companion app SDK | Planned |

## Services quick reference

<UuidTable :rows="[
  { name: 'LED Control',     uuid: 'f82d2279-9f54-4851-8394-377d54fb99bb', desc: 'Power, mode, brightness, color, speed, cycle' },
  { name: 'Metadata',        uuid: 'ff391b43-ea80-456a-add4-eb9091a69163', desc: 'Device name, version, capabilities' },
  { name: 'Battery',         uuid: '0x180F', desc: 'Standard BLE battery service' },
  { name: 'Device Info',     uuid: '0x180A', desc: 'Standard device information service' },
  { name: 'Current Time',    uuid: '0x1805', desc: 'Time sync for scheduled effects' },
  { name: 'Env Sensing',     uuid: '0x181A', desc: 'Temperature, audio reactive data' },
]" />

## Next Steps

- [Architecture →](./architecture)
- [Full BLE Services & UUIDs →](./ble-services)
- [Characteristic Formats →](./wire-formats)
- [Mesh Topology →](./mesh)
- [Device Discovery →](../hub/discovery) *(handled by Hyphi Hub)*
