# HDMI-CEC Bridge

Turn your TV on and off, and change your receiver's volume, from Home Assistant.
The bridge is an ESP32-C3 SuperMini on an HDMI plug that sits in a spare HDMI port
and talks HDMI-CEC, the same protocol your TV remote uses to control other devices.

No IR line of sight and no cloud. It works with any TV that supports HDMI-CEC
(Anynet+, SimpLink, Bravia Sync, CEC, ...).

## Install

1. Build the bridge (see the [wiring guide](https://github.com/curfew3749/hdmi-cec-bridge#wiring)).
2. Plug the ESP32-C3 into this computer with a USB-C cable.
3. Click **Install** below (Chrome or Edge on desktop), then enter your Wi-Fi details.

<esp-web-install-button manifest="firmware/hdmi-cec-bridge.manifest.json"></esp-web-install-button>

<script type="module" src="https://unpkg.com/esp-web-tools@10/dist/web/install-button.js?module"></script>

Home Assistant will discover the bridge automatically. Click **Configure** on the
notification, then set **TV HDMI input** on the device page to the port you used.

## Already flashed with ESPHome?

Add this to your device's YAML in the ESPHome Device Builder instead:

```yaml
packages:
  hdmi_cec_bridge: github://curfew3749/hdmi-cec-bridge/hdmi-cec-bridge.yaml@main
```

[Source code, wiring and documentation on GitHub](https://github.com/curfew3749/hdmi-cec-bridge)
