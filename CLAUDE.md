# sinilink-xy-wfusb

ESPHome firmware for Sinilink XY-WFUSB USB Wi-Fi power switches.

## Layout

- `esphome/` — flashable firmware (`usb-switch-1.yaml`, `usb-switch-2.yaml`); secrets gitignored
- `docs/` — architecture and troubleshooting

## Constraints

- ESP8285; **2.4 GHz** Wi-Fi only
- Flash via 3.3V USB-TTL + GPIO0; host USB is power only
- Shared `api_encryption_key` with other house ESPHome devices
- Blue status LED blinks until HA API is paired

## Validate

```bash
cp esphome/secrets.yaml.sample esphome/secrets.yaml
cd esphome && esphome config usb-switch-1.yaml && esphome config usb-switch-2.yaml
```
