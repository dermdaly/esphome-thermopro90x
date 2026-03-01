# esphome-thermopro90x
ESPHome configuration to Integrate with Thermo Pro 90x Series Cooking Thermometers

## Introduction

This project provides an ESPHome BLE bridge for ThermoPro TP90x thermometers.  This code was tested against a TP904 device.  Investigations suggest that this should work with
- TP902 - Similar to the TP904, perhaps only regional differences
- TP901 - A single probe editions.

It scans for a TP90x device, connects as a BLE client, decodes notify frames,
and exposes temperatures, alarm state, and control functions to Home Assistant.

The default configuration targets `TP904` naming in BLE advertisements and is
configured for 2 probes (`tp90x_probe_count: 2`). For TP901, set probe count to 1.
If using another Thermo Pro device, you'll need to see what it advertises as and set this accordingly.

## Operation
This supports all of the functionality of the actual device:
1. Read temperature probe values.
2. Read alarm values if set.
3. Turn on backlight (for 10 seconds).
4. Toggle audible alarm.
5. Set alarm: Off, Target, or Range.
6. Toggle on-screen units from ℃ to ℉.
7. When alarming, snooze alarm.
8. Read firmware versions.
9. Read battery level.

*Note:* Internally, the device works completely in Celsius; all data broadcast is in Celsius.  For Home Assistant, the Probe Temperatures are defined as temperature types, so HA honours the user's preferred units.  However, if you wish to set the alarms, the data sent to the device must be celsius.

*Alarms:* Alarms are either Off, Target or Range.
- Off means there is no alarm in place
- Target means the device will alarm when the probe reaches the target
- Range means the device will alarm when the probe temperature falls outside of the temperature.

If using the exposed controls directly, it can act a little undefined if you are changing one or other of the alarm values.  The easiest way I've found to set a range is:
1. Toggle alarm off
2. Set low value
3. Set high value
4. Toggle alarm on.

## Exposed Sensors

The YAML exposes these main entities:

- `sensor.probe_1_temperature`
- `sensor.probe_2_temperature` (only when `tp90x_probe_count >= 2`)
- `sensor.battery`
- `sensor.alarm_1_low`
- `sensor.alarm_2_low` (only when `tp90x_probe_count >= 2`)
- `binary_sensor.probe_1_alarming`
- `binary_sensor.probe_2_alarming` (only when `tp90x_probe_count >= 2`)
- `text_sensor.display_units`
- `text_sensor.firmware_version`
- `text_sensor.alarm_1_mode_state`
- `text_sensor.alarm_1_high`
- `text_sensor.alarm_2_mode_state` (only when `tp90x_probe_count >= 2`)
- `text_sensor.alarm_2_high` (only when `tp90x_probe_count >= 2`)

Notes:
- Temperature and alarm values are parsed from TP90x BCD payload data.
- YAML sensor units are `°C`; the device display unit can still be toggled C/F.

## Exposed Controls

The following controls are exposed:

- `select.display_units_control` (`℃` / `℉`)
- `switch.audible_alarm_enabled`
- `switch.alarm_1_enabled`
- `switch.alarm_2_enabled` (only when `tp90x_probe_count >= 2`)
- `number.alarm_1_1_low_setpoint`
- `number.alarm_1_2_high_setpoint`
- `number.alarm_2_1_low_setpoint` (only when `tp90x_probe_count >= 2`)
- `number.alarm_2_2_high_setpoint` (only when `tp90x_probe_count >= 2`)
- `button.backlight_on`
- `button.snooze_alarm`

Alarm behavior:
- If only a low alarm value is present, alarm mode is sent as `Target`.
- If low and high are set and `high > low`, mode is sent as `Range`.

## Building and Running

1. Install ESPHome (CLI or Home Assistant ESPHome add-on).
2. Edit [`esphome/esp32home_tp90x.yaml`](./esphome/esp32home_tp90x.yaml):
- Set "YOUR_WIFI_SSID" to match your network SSID.
- Set "YOUR_WIFI_PASSWORD" to match your network Wifi. This will allow the device to join your network
- Optionally change `substitutions.devicename`.
- For TP901 set `globals.tp90x_probe_count` to `1` (default is `2`).
3. Compile:

```bash
esphome compile esphome/esp32home_tp90x.yaml
```

4. Flash:

```bash
esphome run esphome/esp32home_tp90x.yaml
```

5. Add the ESPHome node to Home Assistant (if not auto-discovered).

Optional:
- Add API encryption under `api:` for production deployments.
- Reduce logger verbosity from `DEBUG` once validated.

## TP90x Range

This config is intended for:

- ThermoPro TP904 (default discovery path in this YAML)
- ThermoPro TP902
- ThermoPro TP901 (set probe count to `1`)

Current implementation details:

- BLE advertisement auto-discovery currently filters for device name `TP904`.
- TP90x command/response handling includes status, firmware, alarm read/write,
  display units, beeper control, backlight, and snooze.

If your device uses a different advertisement name, update the filter in:
- [`esphome/esp32home_tp90x.yaml`](./esphome/esp32home_tp90x.yaml) (`esp32_ble_tracker.on_ble_advertise`).

## 3d Model
![image of case from fusion](./3dmodel/ESP32-S3-Devkit%20Enclosure.jpg)
When developing, a [ESP32 S3 N16R8 DevKitC-1 Module](https://www.amazon.ie/dp/B0FKFXC6F8?ref=ppx_yo2ov_dt_b_fed_asin_title) (Amazon link, no affiliate) was used.  This model comes with an external antenna. 
The [3dmodel](./3dmodel) directory contains the STL files for an enclosure designed for this dev kit. It provides space for the antenna and includes a press-fit lid with an antenna opening.

## Acknowledgements
This work was built from information garnered elsewhere:

[Petr Kracik](https://github.com/petrkr)  produced a full reverse engineering of the protocol, and produced a [Full python implementation](https://github.com/petrkr/thermopro-tp902)
[BergCyrill](https://community.home-assistant.io/u/BergCyrill/summary) posted a minimal tp904 implementation to the [Home Assistant Forums](https://community.home-assistant.io/t/thermopro-meat-thermometer-tp904-gateway/979618)

## Tested Environments

The current repository configuration specifies:

- ESP32 board: `esp32-s3-devkitc-1`
- Framework: `esp-idf`
- ESPHome via native API + OTA

If you validate other boards/framework combinations, please add your results.

## PRs Welcome

Contributions are welcome, especially for:

- Additional TP90x variant validation
- Multi-device support and flexible discovery filters
