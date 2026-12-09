# AirGradient over USB

Gets readings from an AirGradient air monitor into Home Assistant over a USB cable instead of Wi-Fi. It's for a unit with a D1 mini (ESP8266) that's plugged into the machine running Home Assistant.

- `esphome/airgradient.yaml`: ESPHome firmware that sends CO2, PM2.5, temperature and humidity over USB as JSON.
- `home-assistant/airgradient.yaml`: the Home Assistant sensors that read it.
- `home-assistant/configuration.yaml`: the lines that load those sensors.

## Hardware

Built for and tested on an **AirGradient DIY Pro kit**, bought around December 2022; AirGradient has probably replaced it with newer models since. The firmware expects that kit's parts:

| Part | What it reads |
|---|---|
| Wemos D1 mini (ESP8266) | The board. Its USB port (CH340 serial) carries the readings and powers the unit. |
| Senseair S8 | CO2 |
| Plantower PMS5003 | PM2.5 |
| Sensirion SHT3x | Temperature and humidity |
| SH1106 128x64 OLED | The unit's display |

Other AirGradient units with a D1 mini and the same sensors should work. A unit with different sensors needs those sensor blocks changed in `esphome/airgradient.yaml`.

## Setup

1. Flash the unit over USB: `esphome run esphome/airgradient.yaml`
2. Copy `home-assistant/airgradient.yaml` beside Home Assistant's `configuration.yaml`, and replace `PASTE_YOURS_HERE` with the unit's `/dev/serial/by-id/` name.
3. Add the lines in `home-assistant/configuration.yaml` to your own, and restart Home Assistant.

## Related

- [ha-radiant-heating](https://github.com/exodious/ha-radiant-heating): heating control for Home Assistant from the average of several room sensors.
- [ge-mini-split-esphome](https://github.com/exodious/ge-mini-split-esphome): local control of a GE ductless mini split from Home Assistant.
