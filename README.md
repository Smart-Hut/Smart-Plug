# Smart Hut Smart Plug ESPHome Firmware

This repository contains the ESPHome firmware configuration for Smart Hut power-monitoring smart plugs based on the ESP32-C3.

If you bought a pre-flashed plug from [Smart Hut](https://thesmarthut.com/), this is the firmware it is designed to run. If you are building your own setup or recovering a device, this repo also gives you the hardware reference you need.

## What This Firmware Gives You

Out of the box, the firmware is designed to be useful without needing to edit YAML.

Main features:
- Relay control from Home Assistant
- Power, voltage, current, and energy monitoring
- Daily and lifetime energy tracking
- Daily and lifetime cost estimates
- Configurable power-loss behavior after a reboot or outage
- Configurable power restore delay
- Local button controls with single, double, and long press actions
- Configurable LED behavior
- Auto-off timer
- Standby killer mode for low-power idle loads
- Appliance run and finish detection
- Calibration controls for voltage, current, and power readings
- Diagnostics including Wi-Fi signal, uptime, IP address, SSID, MAC address, and ESPHome version
- Web server support
- ESPHome OTA updates
- `esp32_improv` support for easier provisioning

## Getting Started

These instructions describe the **unreleased 2.2.0 candidate**. Plugs on the released **2.1.0** firmware still broadcast `Smart hut Plug`, offer BLE setup without the button authorization step, and do not have a physical factory reset.

### 1. Connect the Plug to Wi-Fi

1. Plug it in. A factory-fresh plug starts its setup Wi-Fi during boot; allow time for your phone or computer to scan. It stays available while waiting for setup, even without Home Assistant.
2. Join `smarthutplug-xxxxxx` in your Wi-Fi settings. The six hexadecimal characters are the last three bytes of the plug's Wi-Fi MAC address, without colons; the name stays the same after restart or reset. If you don't know the suffix, power one unconfigured plug at a time and note its network name. There's no setup network password. Stay connected when your device says the network has no internet.
3. Open the setup page when prompted, or enter **http://192.168.4.1/** in a browser. Select your home 2.4 GHz Wi-Fi and submit its credentials. The plug's setup network closes after it joins the home network; return your client to the home network.

### 2. Bluetooth Setup (Alternative)

On a device with Bluetooth LE enabled, open [Improv Wi-Fi](https://www.improv-wifi.com/) while you have internet access. Choose **Improv via BLE**, select your plug, then hold the plug button for **about 8 seconds (6–10 seconds)** and release when the tool asks you to authorize. Enter your home 2.4 GHz Wi-Fi credentials within a minute. Use the button again if authorization expires. The authorization gesture does not switch the relay. If the plug already has Wi-Fi credentials, use the recovery portal or factory-reset it before using BLE setup again.

| Platform | Official Improv web tool |
| --- | --- |
| Windows 10/11 | Current Chrome or Edge with a working BLE adapter; allow Bluetooth access when prompted. |
| macOS | Current Chrome with Bluetooth enabled; allow Bluetooth in macOS Privacy & Security if prompted. |
| Android | Current Chrome; allow Bluetooth/Nearby Devices access when prompted. |
| ChromeOS | Built-in Chrome with Bluetooth enabled. |
| iPhone/iPad, Safari and Firefox | The official Bluetooth web tool is unsupported; use the Wi-Fi portal. Chrome on iOS/iPadOS also does not support it. |
| Other platforms (including Linux) | Web Bluetooth support depends on browser and system configuration. Use the portal if the Improv button reports an unsupported browser. |

This procedure follows [Improv's web tool](https://www.improv-wifi.com/) and [Chrome's Web Bluetooth support](https://developer.chrome.com/docs/capabilities/bluetooth). The platform matrix still needs end-to-end testing on physical plugs. The serial option is for devices with an accessible serial interface.

### 3. Add It to Home Assistant

Once the device is online, Home Assistant should discover it through the ESPHome integration. After adding it, you will get a switch for the relay plus the monitoring, automation, and diagnostic entities exposed by the firmware.

ESPHome Device Builder is optional for onboarding. To build the currently **released** firmware yourself, the existing package import is `github://Smart-Hut/Smart-Plug/ESPC2-02.yaml@v2.1.0`.

### 4. Configure The Features You Want

Most of the behavior is controlled using Home Assistant entities created by the firmware.

Useful first settings to review:
- `Power loss behaviour`
- `Power Restore Delay`
- `LED Behaviour`
- `Auto Off Enabled`
- `Auto Off Minutes`
- `Electricity Rate`

## Everyday Use

### Button Actions

The physical button on the plug supports multiple actions:
- Single press: toggle the relay after a short wait for a possible second press.
- Double press: cycle `Power loss behaviour` without toggling the relay. Keep both presses short and less than half a second apart.
- Hold for 1–5 seconds and release: cycle `LED Behaviour`.
- Hold for 6–10 seconds and release on a fresh plug: authorize Bluetooth setup for one minute.
- Hold for **at least 15 seconds and release**: factory reset.

`Local Button Lock` blocks the relay and setting gestures; setup authorization and factory reset remain available.

### Factory Reset

Leave the plug powered, hold its button for at least 15 seconds, then **release**. The relay switches off, LED 2 flashes twice as the reset is accepted, and the plug restarts with its output off. Wait for the setup network, then set it up again. This works in normal firmware operation without Wi-Fi, Home Assistant or an API connection. If the button was already held when power was connected, release it before starting a new hold.

**Factory reset erases saved Wi-Fi and local preferences**, including button lock, power restore and LED settings, calibration adjustments, and on-device energy totals. It does not revert the installed firmware or erase history already recorded in Home Assistant. In a custom firmware build, Wi-Fi credentials built into YAML are still present after reset.

### Power Loss Behavior

The plug can be configured to do one of three things after power returns:
- `OFF`: always come back off
- `ON`: always come back on
- `Restore last state`: return to whatever state the relay had before power was lost

You can also set `Power Restore Delay` if you want the relay action to wait a few seconds after boot.

### LED Behavior

You can choose how the status LED behaves:
- `Relay state`: LED follows whether the plug is on or off
- `Always off`: LED stays off
- `Always on`: LED stays on

During boot or a connection problem, the GPIO6 status LED can temporarily show ESPHome's generic warning/error blink instead. Its blink is not confirmation that the setup network is joinable or that the portal is ready; check Wi-Fi settings on your client. GPIO1 (`LED 2`) is used for the reset acknowledgement. The existing LED GPIO assignments and normal preferences are retained.

## Troubleshooting Setup

1. **The setup network is missing, or you see “Failed to Join” before submitting any credentials.** Refresh your Wi-Fi list close to the plug, allow about 30 seconds for recovery if it was previously set up, and look for the correct suffix (or `Smart hut Plug` on 2.1.0). Power only one unconfigured plug at a time. If the network is visible, forget its old profile, try joining again, and try another client. A plug still connected to its saved network won't normally advertise the setup SSID. Try Bluetooth if available; on 2.2.0 you can also use the physical reset above.
2. **The client joins the setup network but the setup page does not open.** Check that it stayed connected to the plug and obtained an address in `192.168.4.x` via DHCP. Type **http://192.168.4.1/** directly instead of using HTTPS or waiting for the pop-up. If the client switches networks or routes requests elsewhere, disable automatic network switching, mobile data or a VPN temporarily. Disconnect and rejoin if DHCP did not assign an address. Try Bluetooth if the portal remains inaccessible.
3. **Setup accepts your details but the plug does not join home Wi-Fi.** Verify the 2.4 GHz network name, password and signal at the plug. Retry using the recovery portal; it should stay available or return while the plug cannot join. After replacing a router, the same SSID and credentials may reconnect automatically. If they changed, use the portal to update them without wiping other settings, or use physical reset to start fresh. For a failed BLE attempt, retry from the tool after the attempt times out; if the plug still has credentials, factory-reset it before BLE setup.

Problems at stages 1 and 2 occur before the plug uses your home Wi-Fi credentials. If the supported setup and recovery methods do not work, contact [The Smart Hut support](https://thesmarthut.com/pages/contact); include the order details, firmware version if known, client OS, setup network name and the stage that failed. Keep the sealed plug closed.
## Built-In Features

### Energy Monitoring

The firmware exposes these main measurements:
- `Voltage`
- `Current`
- `Power`
- `Energy`
- `Daily Energy`
- `Lifetime Energy`

This makes the plug suitable for both live monitoring and longer-term tracking in Home Assistant dashboards.

### Cost Tracking

The firmware can estimate running cost using the `Electricity Rate` helper.

Available cost sensors:
- `Today Cost`
- `Lifetime Cost`

Set `Electricity Rate` to your local price in `GBP/kWh`.

### Auto-Off Timer

If `Auto Off Enabled` is turned on, the relay will turn off automatically after the time set in `Auto Off Minutes`.

This is useful for heaters, chargers, and anything you do not want left on indefinitely.

### Standby Killer

`Standby Killer Enabled` watches the live power reading and can turn the plug off after a device has dropped into a low-power standby state.

Relevant controls:
- `Standby Threshold`
- `Standby Killer Delay`

This is useful for TVs, media devices, and chargers that sit idle drawing a small amount of power.

### Appliance Detection

`Appliance Detection Enabled` is intended for devices like washing machines, tumble dryers, or dishwashers where power usage shows a clear run cycle.

It exposes these status sensors:
- `Appliance Running`
- `Appliance Finished`

Relevant controls:
- `Appliance Running Threshold`
- `Appliance Finished Threshold`
- `Appliance Finished Delay`

Typical behavior:
1. The plug detects when power rises above the running threshold.
2. It marks the appliance as running.
3. When power later falls below the finished threshold for long enough, it marks the appliance as finished.

### Threshold And Detection Helpers

The firmware also provides these helper binary sensors:
- `Load Detected`
- `Standby Detected`
- `High Power`

These can be useful in Home Assistant automations even if you do not use the built-in standby or appliance features directly.

### Calibration

If your readings need fine tuning, you can adjust them in Home Assistant using:
- `Voltage Calibration Multiplier`
- `Current Calibration Multiplier`
- `Power Calibration Multiplier`

These are intended for final adjustment after comparing the plug against a trusted meter.

### Diagnostics

For troubleshooting and maintenance, the firmware exposes:
- `WiFi Signal`
- `Uptime`
- `IP Address`
- `Connected SSID`
- `MAC Address`
- `ESPHome Version`
- `Firmware Version` and `Reset Reason`
- `Wi-Fi State`, `Free Heap`, `Largest Free Heap Block`, `Minimum Free Heap` (disabled by default in Home Assistant; available on the local web interface)
- Restart button
- Factory reset restart button

## Advanced Notes

### OTA Updates

Use native ESPHome OTA while the plug is on your network. After an update, verify that it reconnects, check both version entities, and test relay and monitoring with a suitable load. If discovery fails, check the router for the plug's IP and use that IP for OTA. If it cannot reconnect after an update, follow the setup recovery steps for the firmware actually installed. Resetting is a recovery option and is not part of a normal update. The existing dashboard import still points to the published tag until the new firmware is released.

### Bluetooth Proxy Migration

Active Bluetooth proxy was included and marketed in 2.1.0. The 2.2.0 candidate makes it opt-in; BLE setup is still built in. If Home Assistant relies on your plug as a proxy, keep your current firmware until you have a replacement proxy or have validated a custom proxy-enabled build. To opt in with a local checkout of this candidate, create a new YAML file beside `ESPC2-02.yaml` with:

```yaml
packages:
  firmware: !include ESPC2-02.yaml
  proxy: !include packages/bluetooth-proxy.yaml
```

Preserve any existing device-specific overrides when migrating. Compile the wrapper YAML rather than the base file. Use the same firmware revision for both includes.

### API Compatibility

The stock native API, native OTA service and LAN web interface have no configured authentication. Keep them on a trusted network, without port forwarding. If you build a custom firmware, API encryption, OTA authentication and web authentication are separate settings. See the [engineering notes](docs/provisioning-review.md) for migration and manufacturing considerations.

### Building and Quality Control

See [build and validation](docs/provisioning-review.md) and the [dispatch and release checklists](docs/quality-control.md).

## Hardware Reference

These are the pinouts for the plug if you want to build your own config, inspect the hardware, or port it to another firmware.

### BL0937

Used for energy monitoring.

| Pin | Function |
| ---- | ---- |
| GPIO5 | SEL |
| GPIO7 | CF |
| GPIO3 | CF1 |

### Plug

| Pin | Function |
| ---- | ---- |
| GPIO20 | Button |
| GPIO6 | Status / relay preference LED (active low) |
| GPIO1 | LED 2 (active low, as defined in the firmware; verify visibility on production units) |
| GPIO4 | Relay |

## Tasmota Template

If you are experimenting with alternative firmware, the original Tasmota template is kept here for reference:

```json
{"NAME":"Smart Hut PM","GPIO":[0,0,0,2656,224,2624,320,2720,0,0,0,0,0,0,0,0,0,0,0,0,32,1],"FLAG":0,"BASE":1}
```
