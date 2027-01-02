# Seeed Studio XIAO ESP32‑C6 ESPHome Device Builder Package

[![Professional Linting](https://img.shields.io/github/actions/workflow/status/DerekSeaman/ESPHome-Seeed-Xiao-ESP32-C6-Config/lint.yml?branch=main&label=Professional%20Linting&logo=github)](https://github.com/DerekSeaman/ESPHome-Seeed-Xiao-ESP32-C6-Config/actions/workflows/lint.yml)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-donate-yellow?logo=buy-me-a-coffee&logoColor=white)](https://buymeacoffee.com/vdereks)

This repository contains a reusable **ESPHome Device Builder package** for the [Seeed Studio XIAO ESP32‑C6](https://www.seeedstudio.com/Seeed-Studio-XIAO-ESP32C6-p-5884.html) (esp32c6) boards. Several configurations are provided for you to choose from. Each configuration is covered below. The base and proxy configurations require ESPHome 2026.12.0 or newer.

Quick overview

- Layout:

  - `examples/Seeed XIAO ESP32-c6 base.yaml` — C6 base configuration (board, wifi, sensors, antenna control, etc.), no Bluetooth proxy

  - `examples/Seeed XIAO ESP32-c6 IRK.yaml` — C6 board specifics designed to be used with my IRK Capture package (see below)

  - `examples/Seeed XIAO ESP32-c6 proxy.yaml` — C6 base configuration with customizable Bluetooth proxy functionality

![Seeed XIAO ESP32-C6 PCB](docs/seeed%20c6%20pcb.jpg)

**Key feature:** The XIAO ESP32-C6 supports Wi-Fi 6 (802.11ax) at 2.4 GHz and includes a **software-controlled external antenna switch** (FM8625H RF switch), letting you choose between the onboard ceramic antenna and an external U.FL antenna at runtime.

## Using with ESPHome Device Builder

This is an **ESPHome Device Builder package** designed to work seamlessly with the ESPHome Device Builder tool in Home Assistant. All configurations have been build-tested with ESPHome 2026.12.1. If you use Home Assistant, update it to 2026.9.0 or newer before you install firmware built with ESPHome 2026.12; an older version removes and recreates all of the device's entities. Follow these steps to create a new device with the custom Seeed Studio XIAO ESP32-C6 configuration:

1. Install the **ESPHome Device Builder** add-on from the Home Assistant Add-on Store
2. Go into the **ESPHome Device Builder** and in the upper right click on **+ Create device**
3. Select **Create new project**
4. Click on **ESP32-C6**, then type **Seeed** in the search boards field
5. Click **+ Select** on the **Seeed Studio XIAO ESP32C6** card
6. Enter a device name, click **Finish Setup**
7. Copy the `packages:` section shown below the example image and paste it at the bottom of your ESPHome Device Builder configuration. The example uses the **proxy** configuration; change `proxy` to `IRK` or `base` in the `file:` line, as needed.
8. Under `ota:`, add `encryption:` below `- platform: esphome`, and delete the `password:` line if there is one (ESPHome doesn't allow both). This encrypts OTA updates using your API encryption key. If the device is already running ESPHome, follow [Enabling Encryption on an Existing Device](https://esphome.io/components/ota/esphome/#enabling-encryption-on-an-existing-device) first, or the OTA install may be refused.
9. Modify any other settings as needed, then install to your Seeed Studio XIAO ESP32-C6 device.
10. After the firmware install has completed and the device has booted, go to **Settings → Devices & services** in Home Assistant, look for the discovered ESPHome device, and add it.

Your configuration should look something like this:

![YAML Example](docs/YAML-config.jpg)

Copy and paste this `packages:` section:

```yaml
packages:
  c6_device:
    url: https://github.com/DerekSeaman/ESPHome-Seeed-Xiao-ESP32-C6-Config
    ref: main
    file: "examples/Seeed XIAO ESP32-c6 proxy.yaml"
    refresh: always
```

## IRK Configuration Details

I built a special C6 IRK configuration that is designed to be used with my IRK Capture package for ESPHome. It can be found at: [DerekSeaman/irk-capture](https://github.com/DerekSeaman/irk-capture). This eliminates some of the duplicate settings already built into my IRK Capture package and only adds the unique settings needed for the Seeed Studio XIAO ESP32-C6.

## External Antenna

The Seeed Studio XIAO ESP32-C6 has an onboard ceramic antenna and a U.FL connector for an external antenna, switched in software via an FM8625H RF switch. Both `base.yaml` and `proxy.yaml` default to the external antenna on boot and expose an **External Antenna** toggle switch so you can switch to the onboard antenna instead. The `IRK.yaml` configuration also defaults to the external antenna on boot and exposes the same toggle switch. If you don't have an external antenna connected, turn this switch off to use the onboard antenna.

## Bluetooth Proxy

If you use the **proxy** configuration, your C6 will act as a Bluetooth proxy with three selectable BLE scan profiles:

- **Low**: 200ms interval, 18.75ms window (9% duty cycle) — minimal power consumption
- **Medium** (default): 200ms interval, 56.25ms window (28% duty cycle) — balanced performance
- **High**: 200ms interval, 100ms window (50% duty cycle) — maximum presence detection accuracy

Profile selection persists across reboots. If you are using the proxy with room-level presence detection, medium or high is recommended. Otherwise, low should be sufficient and will use less Wi-Fi bandwidth.

![BLE Scanner Profiles](docs/BLE-proxy.jpg)

## Status LED Patterns

The onboard LED (GPIO15, yellow USER LED) provides visual feedback about the device state:

| Pattern | Meaning |
|---------|---------|
| Solid ON | Everything OK - WiFi connected, API connected with active client |
| Slow blink (~1Hz) | Warning - WiFi connected but API client not connected/subscribed |
| Fast blink (~2-3Hz) | Error - No WiFi connection |
| Very fast blink (~10Hz) | Critical error during boot or OTA in progress |

## ESPHome Device Page

Here's what the proxy device looks like in Home Assistant's ESPHome integration:

![ESPHome Device Page](docs/screenshot-1.jpg)

The device page shows:

- **Device info**: Board type, firmware version, and MAC address
- **Controls**: BLE Scan Profile selector (Low/Medium/High) and External Antenna toggle
- **Configuration**: Firmware management and OTA updates
- **Diagnostic**: BSSID, internal temperature, IP address, MAC address, SSID, uptime, Wi-Fi Channel, Wi-Fi disconnects (since boot), and Wi-Fi RSSI
