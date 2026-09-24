# Troubleshooting

## No serial / flash fails

1. Use **3.3V** USB-TTL (not 5V logic).
2. Connect TX/RX/GND/3V3 to the internal pads (1.27mm pitch).
3. Tie **GPIO0 to GND**, then power-cycle into flash mode.
4. Board must be `esp8285` (not `esp01_1m`).

Host USB port on the switch is **power only** — it does not expose a CDC serial device.

## Blue LED blinks forever

Wi-Fi is up; Home Assistant is not connected on the API.

- Confirm port 6053 from hassvm.
- Encryption key must match `api_encryption_key` used when flashing.
- Add/re-add under **Settings → Devices & services → ESPHome**.

## Wrong IP after DHCP

Update the ESPHome config entry host, or rely on `usb-switch-N.local` / AdGuard rewrites. MAC is the stable unique_id.

## Physical button works, HA does not

Firmware and GPIO mapping are fine. Fix API pairing (key / host / firewall), not the YAML pins.
