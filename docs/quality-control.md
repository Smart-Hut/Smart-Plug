# ESPHome plug quality control

## Individual plug: manufacturing to dispatch

Record a result for each plug. Use the approved factory image on an isolated manufacturing network, a suitable metered test load, and a separate Wi-Fi/BLE client. Keep the enclosure sealed during customer-readiness checks.

- Unit / MAC: __________________  Lot: __________________
- Firmware version / revision: __________________  ESPHome / ESP-IDF build versions: __________________
- Test date / operator: __________________  Result / observations: __________________

1. [ ] Confirm successful flashing and correct version/build from the manufacturing record and the device.
2. [ ] Check relay on/off and physical button behavior with the test load.
3. [ ] Verify voltage, current, power and energy against appropriate reference equipment.
4. [ ] Provision to the test network and verify connection.
5. [ ] Open the LAN web interface and confirm readings and controls.
6. [ ] While powered, hold the physical button for at least 15 seconds and release. Check acknowledgement and verify the relay goes off.
7. [ ] Disconnect and reconnect power. Verify the relay stays off.
8. [ ] Check that the expected MAC-suffixed setup AP appears.
9. [ ] From a separate client, join that AP; record the client and successful association.
10. [ ] Verify it receives a DHCP address in `192.168.4.x`.
11. [ ] Open the captive portal directly at `http://192.168.4.1/`; do not enter credentials.
12. [ ] Check that Improv BLE is discoverable; optionally verify local authorization without submitting credentials.
13. [ ] Verify the old manufacturing network is available but the plug does not reconnect; check the router/AP association records. Verify there are no manufacturing credentials baked into the dispatch image.
14. [ ] Leave the unit factory-fresh. If any final check submitted credentials or changed configuration, repeat the reset and readiness checks.
15. [ ] Disconnect power, record the pass and prepare for dispatch. Hold any unit that fails a readiness check.

## Firmware release: representative sample

Record a separate result per unit/configuration (standard and optional proxy build if supported). Attach timestamps, client OS/browser, router channel/security mode, firmware logs and any failure-stage details. Use actual shipped firmware/partitions for upgrade tests. A result marked pending is not a pass.

- Unit / lot / build profile: __________________
- From firmware / to firmware / git revision: __________________
- ESPHome / ESP-IDF versions: __________________  Test date / operator: __________________
- Result / evidence location: __________________

| Test | Expected result | Result / notes |
| --- | --- | --- |
| Fresh setup, idle for at least 60 minutes | Check AP visibility at boot and at intervals (e.g. 5, 15, 30, 60 min); repeatedly associate/disassociate, verify DHCP and HTTP separately, and provision successfully after the idle period. Confirm no unexplained resets. | |
| Client matrix | Test Wi-Fi setup on iPhone and iPad, Windows 11, macOS and Android. Record raw association, lease, portal popup/direct IP and station join separately. | |
| Improv setup and access control | From a fresh plug, test official BLE tool on Windows, macOS, Android and ChromeOS; verify unauthorized/expired requests are refused, button authorizes, station join works, advertising stops on success, and an outage does not authorize reconfiguration. Confirm iOS path via Wi-Fi. Repeat after factory reset. | |
| Wrong Wi-Fi credentials | Submit wrong credentials through both provisioning paths. Retry via the portal or local reset as appropriate, then verify the correct credentials work. | |
| Power interrupted during provisioning | Interrupt during both portal and BLE setup attempts, power on, and recover externally without damaging settings or energizing the load unexpectedly. | |
| Router replacement, extended outage and recovery | Test same and changed SSIDs/passwords and different channels, keeping the old SSID unavailable. Try portal recovery without erasing settings, station auto-reconnect when the original network returns, and physical reset if required. Include a restart while the router is unavailable. | |
| Home Assistant unavailable / API client disconnected | Run provisioned and unprovisioned tests longer than the old 15-minute timeout. Verify local controls, AP/portal where appropriate, LAN web and no periodic reboot or relay drop. | |
| Reset thresholds and bounce | Check a tap, two short presses, a 1–5s hold, holds just below/above 15s, a long hold immediately after a tap, holding well beyond 15s before release, and holding across power-on. Verify debounce, one reset only after release, and no relay toggle as part of a double press or reset. | |
| Reset independent of connectivity and lock | Enable lock, disconnect Wi-Fi/HA/API, then reset. Verify LED acknowledgement, saved Wi-Fi and representative persisted settings cleared, local button usable again, and power remains off after boot. | |
| Relay safety and restore | Monitor the load electrically at fresh boot and during reset, including with `ON`/`Restore last state` saved and with a delayed restoration pending. Check OFF, ON and last-state restore (both outcomes), delays, and local/web/API control after normal boot. Record any transient energization. | |
| Nearby unconfigured plugs | Verify distinct/stable MAC suffixes, correct plug selection, successful Wi-Fi/BLE setup and reliable association with multiple APs nearby. Confirm activity on other units does not provision the wrong one. | |
| Extended normal operation | Run at least 24 h with relay cycles, representative Wi-Fi signal and web/API clients. Log free/minimum/largest heap, uptime, reset reason and any drops; compare with the baseline at similar load. If testing optional proxy, repeat while scanning and making active GATT connections. | |
| Product regression | Exercise relay/LED/lock, power/voltage/current, daily and lifetime energy, cost, power restore/delay, auto-off, standby killer, appliance detection, calibration, web and HA controls. | |
| OTA and recovery | Upgrade over native OTA from a production unit with its real partition table. Check retained settings and Wi-Fi, versions, control and readings; verify post-update reset and setup. Exercise safe-mode OTA on a service unit where feasible. | |

Release sign-off / date: __________________

Confirm that manufacturing overlays, tested client matrix, any proxy migration, and customer support/packaging instructions match the approved image.
