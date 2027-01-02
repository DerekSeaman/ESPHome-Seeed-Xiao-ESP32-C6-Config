# v1.6.1 Release Notes

This release only updates the documentation and removes one example file. The device configurations are the same as in v1.6, so you don't need to rebuild.

## What changed

- **Copy/paste `packages:` section:** the README now includes the YAML to paste into your device configuration. It replaces `examples/Seeed XIAO ESP32-c6 remote.yaml`, which has been removed.
- **OTA encryption:** a new setup step covers adding `encryption:` under `ota:`, which replaces the `password:` line. If your device is already running ESPHome, read [Enabling Encryption on an Existing Device](https://esphome.io/components/ota/esphome/#enabling-encryption-on-an-existing-device) first.
- **Adding the device to Home Assistant:** a new final setup step covers this.
- **New screenshots:** the example configuration now shows `ref: main` and OTA encryption, and the device page is up to date.

The v1.6 notes below still apply if you are upgrading from v1.5 or older.

## Built-in Wi-Fi Channel sensor

ESPHome 2026.12 can report the Wi-Fi channel itself, so the **base** and **proxy** configurations now use its `wifi_info` channel sensor instead of custom code. The entity is still called **Wi-Fi Channel**.

- **It updates when the device connects or roams** to another access point, instead of every 60 seconds. If your access point changes channel without dropping the connection, the sensor keeps the old channel until the next connect or roam.
- **IRK configuration:** the Wi-Fi Channel sensor is removed here because it is moving into my [IRK Capture package](https://github.com/DerekSeaman/irk-capture). The sensor is missing from IRK builds until the IRK Capture release that includes it.
- The `<esp_wifi.h>` include and the `on_connect` automation that the old sensor needed are gone from all three configurations.

## Before you upgrade

- **ESPHome 2026.12.0 or newer is required** for the base and proxy configurations. Older versions stop with a configuration error. If you can't upgrade yet, set `ref: v1.5` in your device YAML's `packages:` block.
- **Update Home Assistant to 2026.9.0 or newer first.** With an older version, Home Assistant removes and recreates all of the device's entities after the update. This comes from ESPHome 2026.12, not from this package.
- **ESPHome 2026.12 builds with ESP-IDF 6.1.1 by default.** These configurations don't pin a version, so your next build moves to it.
- **Custom automations:** `component.update: wifi_channel_sensor` no longer works, because the new sensor isn't polled. Remove that action if you added it to your own device YAML.

## Upgrading

No YAML changes are needed if your `packages:` block uses `ref: main`. Rebuild and install as usual.
