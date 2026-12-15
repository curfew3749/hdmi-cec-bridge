# HDMI-CEC Bridge for Home Assistant

Control your TV from Home Assistant over **HDMI-CEC** with an ESP32-C3 SuperMini and an HDMI plug, about $5 in parts.

The bridge plugs into a spare HDMI port and acts like any other CEC device, such as a game console or streaming box. It can switch the TV on and off, tell you whether the TV is on, and send volume and mute to your AV receiver or soundbar. There's no IR line of sight to worry about and no cloud.

[![Install firmware](https://img.shields.io/badge/Install-Web_installer-blue?logo=esphome)](https://curfew3749.github.io/hdmi-cec-bridge/)
[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fcurfew3749%2Fhdmi-cec-bridge%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftv_follows_device.yaml)

## Features

- **TV on/off switch** whose state comes from the TV itself (it polls `Give Device Power Status`), so it stays correct when someone uses the TV remote.
- **Volume up / down / mute** buttons, sent to your AV receiver or soundbar (or to the TV).
- Optional **"turn off all devices"** mode that broadcasts CEC Standby, so the TV, receiver and streaming box all go to sleep together.
- **HDMI input numbers set from Home Assistant**, so you can change ports without reflashing.
- **Home Assistant actions** for sending any CEC frame or remote key, plus optional **`esphome.hdmi_cec_message` events** for every message on the bus.
- A **blueprint** that makes the TV follow another device, such as your receiver, streaming box or a smart plug.
- One firmware for everyone. It installs from the browser, sets up Wi-Fi over USB or Bluetooth, and gets updates through Home Assistant.

Built on the native [`hdmi_cec`](https://esphome.io/components/hdmi_cec/) component that ships with ESPHome 2026.11 and later.

## Parts

| Part | Notes |
|---|---|
| ESP32-C3 SuperMini | The tiny 22.5 × 18 mm board. Get the version **without** pre-soldered headers if you want it to fit the case. Other ESP32 boards work too; change `cec_pin`. |
| HDMI male connector breakout | Plugs straight into the TV. A female breakout plus a short HDMI cable also works. |
| 3 short wires | |
| USB-C power supply | Use a wall adapter. Many TV USB ports switch off in standby, and then the bridge can't turn the TV back on. |
| Case (optional) | [ESP32-C3 HDMI case by DIYtechie on MakerWorld](https://makerworld.com/en/models/1488957-esp32-c3-hdmi-case) |

## Wiring

![Wiring diagram](docs/wiring.svg)

| HDMI pin | Signal | ESP32-C3 SuperMini |
|---|---|---|
| 13 | CEC | **GPIO10** |
| 17 | CEC / DDC ground | **GND** |
| 18 | +5V (optional) | **5V**: some TVs only list a device when this pin is powered |

CEC uses 3.3V logic, so it connects directly with no level shifter or resistor. The ESP32 enables its internal pull-up. Always power the board over USB. Pin 18 only signals that a device is present; it isn't a power source.

> **Tip:** If the bridge plugs into a receiver instead of the TV, CEC still reaches the TV. Set the receiver input number in Home Assistant (see below).

## Installation

### Option A: web installer (easiest)

1. Plug the ESP32-C3 into your computer.
2. Open the **[web installer](https://curfew3749.github.io/hdmi-cec-bridge/)** in Chrome or Edge, click **Install**, and enter your Wi-Fi details.
3. Home Assistant discovers it under **Settings → Devices & services**. Click **Configure**.

### Option B: ESPHome Device Builder

Create a new device, then add this package to its YAML:

```yaml
packages:
  hdmi_cec_bridge: github://curfew3749/hdmi-cec-bridge/hdmi-cec-bridge.yaml@main
```

You can override any setting with `substitutions:` in your file:

| Substitution | Default | Purpose |
|---|---|---|
| `cec_pin` | `GPIO10` | GPIO wired to HDMI pin 13 |
| `status_led_pin` | `GPIO8` | On-board LED |
| `cec_address` | `0xE` | Logical address the bridge claims |
| `cec_device_type` | `0x04` | Device type it announces (playback) |
| `osd_name` | `HA CEC Bridge` | Name shown in the TV's device list |
| `volume_target` | `0x5` | Where volume keys go: `0x5` is the receiver or soundbar, `0x0` is the TV |
| `power_poll_interval` | `30s` | How often it asks the TV for its power state |

## Setup in Home Assistant

1. On the device page, set **TV HDMI input** to the TV port the bridge, or your receiver, is plugged into.
2. If the bridge is plugged into a receiver, set **Receiver HDMI input** to that port. Otherwise leave it at `0`.
3. Turn on CEC in the TV's settings. It's often called **Anynet+** (Samsung), **SimpLink** (LG), **Bravia Sync** (Sony), **CEC** (Vizio, Hisense, TCL) or **EasyLink** (Philips).

### Entities

| Entity | Type | |
|---|---|---|
| TV | switch | On/off, with state reported by the TV |
| Volume up / Volume down / Mute | button | Sent to `volume_target` |
| TV HDMI input / Receiver HDMI input | number (config) | Builds the bridge's CEC physical address |
| Turn off all devices with TV | switch (config) | Off: sends Standby to the TV only. On: broadcasts it to every device. |
| Send CEC events to Home Assistant | switch (config) | Fires `esphome.hdmi_cec_message` events |
| TV power state | text sensor | `on`, `standby`, `turning on`, `turning off` or `unknown` |
| Last CEC message | text sensor | For example `0>F 36` (TV broadcast Standby) |
| CEC physical address | text sensor | For example `2.0.0.0` |

### Actions

To send a raw CEC frame (opcode first):

```yaml
action: esphome.hdmi_cec_bridge_a1b2c3_send_command
data:
  destination: 0      # 0 = TV, 5 = audio system, 15 = broadcast
  data: [0x36]        # Standby
```

To press a remote key ([UI command codes](https://www.cec-o-matic.com/)):

```yaml
action: esphome.hdmi_cec_bridge_a1b2c3_send_key
data:
  destination: 5
  key_code: 0x41      # Volume up
```

> Actions and events need **"Allow the device to perform Home Assistant actions"** turned on in the ESPHome integration's device options.

### Events

Turn on **Send CEC events to Home Assistant** to get an event for every CEC message the bridge sees: broadcasts and anything addressed to it. For example, here's an automation for when someone turns everything off with the TV remote:

```yaml
triggers:
  - trigger: event
    event_type: esphome.hdmi_cec_message
    event_data:
      opcode: 54          # 0x36 Standby
actions:
  - action: light.turn_on
    target:
      entity_id: light.living_room
```

Event data: `device`, `source`, `destination`, `opcode` (decimal, or `-1` for a poll) and `data` (hex string, for example `36` or `90:01`).

## Blueprint: TV follows another device

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fcurfew3749%2Fhdmi-cec-bridge%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftv_follows_device.yaml)

Pick a media player, switch, light, binary sensor or input boolean, and the TV turns on and off with it. There's an optional delay before switching off. A typical use is a TV that can't be controlled over the network, following an AV receiver that can.

## Troubleshooting

- **The TV doesn't react.** Check that CEC is on in the TV's menu. Try a different HDMI port; some TVs only have CEC on certain ports. Connect pin 18 to 5V.
- **TV state stays "unknown".** Some TVs don't answer power queries. The switch still works; it just assumes the result.
- **The TV turns off but won't turn on.** Some TVs cut CEC in deep standby. Look for a setting such as "Quick start", "Instant on" or "Wake on CEC", and make sure the bridge is powered from a wall adapter.
- **To see what's on the bus,** watch **Last CEC message** or the ESPHome logs while you press buttons on the TV remote. [CEC-O-Matic](https://www.cec-o-matic.com/) decodes the frames.

## Useful CEC codes

| Opcode | Meaning |
|---|---|
| `0x04` | Image View On (turn TV on) |
| `0x0D` | Text View On (turn TV on, fallback) |
| `0x36` | Standby |
| `0x82` | Active Source |
| `0x8F` / `0x90` | Give / Report Power Status |
| `0x44` + key / `0x45` | User Control Pressed / Released (`0x41` vol+, `0x42` vol−, `0x43` mute) |

## Credits

- [ESPHome `hdmi_cec`](https://esphome.io/components/hdmi_cec/) by @JosVanEijndhoven, based on [Palakis' esphome-native-hdmi-cec](https://github.com/Palakis/esphome-native-hdmi-cec)
- [ESP32-C3 HDMI case](https://makerworld.com/en/models/1488957-esp32-c3-hdmi-case) by DIYtechie

## License

MIT
