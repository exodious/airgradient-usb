# AirGradient over USB

Gets readings from an AirGradient air monitor into Home Assistant over a USB cable instead of Wi-Fi. It's for a unit with a D1 mini (ESP8266) that's plugged into the machine running Home Assistant.

- `esphome/airgradient.yaml`: ESPHome firmware that sends CO2, PM2.5, temperature and humidity over USB as JSON.
- `home-assistant/airgradient.yaml`: the Home Assistant sensors that read it.
- `home-assistant/configuration.yaml`: the lines that load those sensors.

## Setup

1. Flash the unit over USB: `esphome run esphome/airgradient.yaml`
2. Copy `home-assistant/airgradient.yaml` beside Home Assistant's `configuration.yaml`, and replace `PASTE_YOURS_HERE` with the unit's `/dev/serial/by-id/` name.
3. Add the lines in `home-assistant/configuration.yaml` to your own, and restart Home Assistant.
