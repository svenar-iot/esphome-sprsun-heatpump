# ESPHome SPRSUN heat pump controller

## WARNING
**UNTESTED AND EXPERIMENTAL**

Use extreme caution when using this project. It may not function as expected and could cause unintended behavior. Proceed at your own risk.

## Building with ESPHome CLI

1. Install [ESPHome](https://esphome.io/guides/getting_started_command_line) CLI:
    ```sh
    pip install esphome
    ```

2. Build the firmware:
    `esphome compile heatpump_a.yaml` or `esphome compile heatpump_b.yaml`

3. Upload to your device:
    `esphome upload heatpump_a.yaml` or `esphome upload heatpump_b.yaml`