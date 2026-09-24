# Architecture

## Device

Sinilink XY-WFUSB: ESP8285 USB power switch.

| Signal | GPIO | Notes |
| ------ | ---- | ----- |
| Relay | GPIO5 | Switched USB-out 5V |
| Green LED | GPIO14 | Inverted; on with relay |
| Status LED (blue) | GPIO16 | ESPHome `status_led` |
| Button | GPIO4 | Pull-up, inverted; toggles relay |

## Firmware layout

- Per-device YAML sets `name` / `friendly_name` only.
- `packages/usb_switch.yaml` holds board, Wi-Fi, API, OTA, switch, button, sensors.

## Home Assistant

Native ESPHome API (port 6053) with Noise encryption. HA entities (example names):

- `switch.usb_switch_N_usb_switch_N` — USB power
- `binary_sensor.usb_switch_N_usb_switch_N_button` — physical button
- `sensor.usb_switch_N_usb_switch_N_wifi` — RSSI
- `button.usb_switch_N_usb_switch_N_restart`

Blue blink = Wi-Fi OK, no encrypted API client yet. Stops when HA is paired.

## House inventory (2026-09)

| Name | MAC | Typical IP |
| ---- | --- | ---------- |
| usb-switch-1 | `78:ee:4c:83:41:94` | `192.168.1.158` |
| usb-switch-2 | `78:ee:4c:83:41:9f` | `192.168.1.159` |

DHCP can move; prefer MAC / mDNS. ESPHome dashboard on hassvm uses compose `extra_hosts` for OTA hostnames.
