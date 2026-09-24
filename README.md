# Sinilink XY-WFUSB (ESPHome)

[![ci](https://github.com/maximunited/sinilink-xy-wfusb/actions/workflows/ci.yml/badge.svg)](https://github.com/maximunited/sinilink-xy-wfusb/actions/workflows/ci.yml)

ESPHome firmware for **Sinilink XY-WFUSB** USB-A male→female Wi-Fi power switches (AliExpress `4000791220450`). Switches 5V on the USB-out port from Home Assistant.

## Documentation

| Guide | Description |
| ----- | ----------- |
| [Architecture](docs/ARCHITECTURE.md) | Pins, entities, HA pairing |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | Flash pads, blue LED, DHCP |

## Hardware

| Item | Notes |
| ---- | ----- |
| Sinilink XY-WFUSB | ESP8285; USB-in = power, USB-out = switched 5V |
| Flash | 3.3V USB-TTL + 1.27mm pogo on internal pads (GPIO0→GND for flash mode) |
| Wi-Fi | **2.4 GHz only** |

## Prerequisites

1. Home Assistant with the ESPHome integration (native API + encryption key).
2. ESPHome CLI (`pip install esphome`).
3. Shared secrets with other house ESPHome devices (`api_encryption_key`).

## Quick start

```bash
git clone https://github.com/maximunited/sinilink-xy-wfusb.git
cd sinilink-xy-wfusb
cp esphome/secrets.yaml.sample esphome/secrets.yaml
# edit Wi-Fi, api_encryption_key, ota_password, ap_password
```

```bash
openssl rand -base64 32   # api_encryption_key (once; keep stable)
openssl rand -hex 16      # ota_password
```

### USB flash (first time)

Hold GPIO0 to GND, power-cycle, then:

```bash
cd esphome
esphome run usb-switch-1.yaml --device /dev/ttyUSB0
esphome run usb-switch-2.yaml --device /dev/ttyUSB0
```

### Pair in Home Assistant

**Settings → Devices & services → ESPHome**

| Device | Host (example) | MAC |
| ------ | -------------- | --- |
| USB Switch 1 | `192.168.1.158` / `usb-switch-1.local` | `78:ee:4c:83:41:94` |
| USB Switch 2 | `192.168.1.159` / `usb-switch-2.local` | `78:ee:4c:83:41:9f` |

Encryption key: `api_encryption_key` from `esphome/secrets.yaml` (same as M5Stick / D1 Mini in this house).

Blue status LED blinking = Wi-Fi up, HA API not connected yet.

### OTA

```bash
esphome run usb-switch-1.yaml --device usb-switch-1.local
esphome run usb-switch-2.yaml --device usb-switch-2.local
```

## Layout

| Path | Role |
| ---- | ---- |
| `esphome/usb-switch-1.yaml` | Device 1 |
| `esphome/usb-switch-2.yaml` | Device 2 |
| `esphome/usb-switch.yaml` | Alias → device 1 |
| `esphome/packages/usb_switch.yaml` | Shared firmware |
| `esphome/secrets.yaml` | Gitignored; copy from sample |

Live dashboard deploy path on hassvm: `/home/maxim/docker/esphome/` (keep in sync with this repo).
