# Viessmann Vitodens 111-W (OpenTherm boiler) → Home Assistant (ESPHome + DIYLESS Master OpenTherm Shield)

Full OpenTherm control and monitoring of my **Viessmann Vitodens 111-W** gas boiler with a **D1 mini** and the **DIYLESS Master OpenTherm Shield**
(ESPHome `opentherm` component) plus two DS18B20 probes on the flow/return pipes.
It works with **any OpenTherm boiler** – only the fault-code texts in the YAML are Vitodens-specific.

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

## Features
* Heating / DHW enable, **flow setpoint**, **DHW setpoint**, **max. modulation** (numbers in HA)
* Boiler temperature, DHW temperature, outdoor temperature (OT), modulation, flame, heating/DHW active, fault flags
* Boiler limits (DHW / CH min–max, OTC limits), OpenTherm version, device type/ID
* **Fault code with human-readable description and "what to do"** (texts for the Viessmann Vitodens 111-W – adapt the table in the YAML to your boiler)
* DS18B20 flow & return temperature (independent of the boiler sensors) on D5
* Wi-Fi tuned for stability (no power save), reset-reason diagnostics

![Viessmann Vitodens boiler with OpenTherm](docs/boiler.jpg)
*My boiler – Viessmann Vitodens 111-W (OpenTherm).*

![Entities in Home Assistant](docs/ha-entities.png)
*What you get in Home Assistant – real entities and values from my installation.*

## Hardware used
* **Wemos D1 mini** (ESP8266)
* **[DIYLESS Master OpenTherm Shield](https://diyless.com/product/master-opentherm-shield)** – plugs directly onto the
  D1 mini; the two-wire OpenTherm cable from the boiler goes into its green screw terminal.
  Power the shield / D1 mini as described on the DIYLESS product page.
* 2× DS18B20 probes (optional) – **no extra resistor needed**, the pull-up is already on the shield

<p>
<img src="https://diyless.com/products/master-opentherm-shield/carousel/master-opentherm-shield-2.png" width="230" alt="DIYLESS Master OpenTherm Shield – bottom side with pin labels">
<img src="https://diyless.com/products/master-opentherm-shield/carousel/master-opentherm-shield-4.png" width="230" alt="DIYLESS Master OpenTherm Shield stacked on a D1 mini, OpenTherm cable in the terminal">
</p>

*The shield (pin labels on the bottom) and stacked on a D1 mini with the OpenTherm cable in the green terminal.
Images © [DIYLESS](https://diyless.com/product/master-opentherm-shield), shown from their product page.*

**My installation:**

![Shield with D1 mini installed, OpenTherm cable and DS18B20 wires](docs/shield-installed.jpg)
*The shield stacked on the D1 mini; the white wires (with heat-shrink) are the DS18B20 probes soldered to the
D1 mini pins, the blue/brown cable is the OpenTherm line from the boiler, power over USB.*

## Wiring
![Wiring schematic](docs/wiring.png)

The shield is stacked on the D1 mini, so the OpenTherm pins are fixed by the shield:
| D1 mini | Shield |
|---|---|
| D2 (GPIO4) | OpenTherm IN |
| D1 (GPIO5) | OpenTherm OUT |
| D5 (GPIO14) | DS18B20 bus (flow + return) (pull-up on the shield) |


### DS18B20 probes (optional)
Two DS18B20 probes clamped on the **flow** and **return** pipes give temperatures independent of the boiler's own
sensors (handy to check the boiler, or the real ΔT of the heating circuit). Both probes share one bus on D5:
* connect the probes to the shield as shown in the DIYLESS schematic (DATA → **D5**, VDD → **3V3**, GND → **G**) – **the shield already has the pull-up resistor**, nothing else is needed
* insulate the probes against the pipe with a bit of thermal paste + insulation sleeve for correct readings

The code is already in [`opentherm-boiler.yaml`](opentherm-boiler.yaml):
```yaml
one_wire:
  - platform: gpio
    pin: GPIO14          # D5

sensor:
  - platform: dallas_temp
    address: 0x0000000000000000   # <-- your return probe
    name: "Return water (DS18B20)"
    accuracy_decimals: 1
    update_interval: 10s
  - platform: dallas_temp
    address: 0x0000000000000000   # <-- your flow probe
    name: "Flow water (DS18B20)"
    accuracy_decimals: 1
    update_interval: 10s
```
**Finding the addresses:** flash the firmware, open the ESPHome log – at boot it lists every probe found on the bus
(`Found devices:` followed by `0x…` addresses). Warm one pipe (or hold one probe in your hand) to see which address is which, and put
them into the YAML.

**Without probes:** delete the `one_wire:` block and the two `dallas_temp` sensors – everything else works the same.

## Code
The complete ESPHome firmware is in **[`opentherm-boiler.yaml`](opentherm-boiler.yaml)**.

1. In the ESPHome Device Builder (Home Assistant add-on) create a new device and replace its YAML with the content of `opentherm-boiler.yaml`
   (or copy the file into your `esphome/` folder).
2. Add these keys to your ESPHome `secrets.yaml`: `wifi_ssid`, `wifi_password`, `api_encryption_key`, `ota_password`, `ap_password`
   (only the ones the YAML uses – look for `!secret`).
3. Adjust the pins / sensor addresses marked in the comments, then **Install** (first time over USB, later over Wi-Fi).
4. Home Assistant discovers the device automatically (ESPHome integration).

## Home Assistant examples
Notify on a boiler fault with the description and what to do:
```yaml
automation:
  - alias: "Boiler fault"
    triggers:
      - trigger: state
        entity_id: binary_sensor.opentherm_boiler_fault
        to: "on"
    actions:
      - action: notify.mobile_app_your_phone
        data:
          title: "Boiler fault {{ states('sensor.opentherm_boiler_error_code') }}"
          message: >
            {{ states('sensor.opentherm_boiler_error_description') }} –
            {{ states('sensor.opentherm_boiler_what_to_do') }}
```
Dashboard card:
```yaml
type: entities
title: Boiler
entities:
  - switch.opentherm_boiler_heating_enabled
  - number.opentherm_boiler_flow_setpoint
  - number.opentherm_boiler_dhw_setpoint
  - sensor.opentherm_boiler_boiler_temperature
  - sensor.opentherm_boiler_dhw_temperature
  - sensor.opentherm_boiler_modulation
  - binary_sensor.opentherm_boiler_flame
  - sensor.opentherm_boiler_error_code
```

## Troubleshooting
* **All values unknown** – check the 2-wire OpenTherm cable and that the boiler is set to OpenTherm (not On/Off) mode.
* **Error code A9** – OpenTherm communication error: check the cable and the shield.
* **Error descriptions don't match your boiler** – the table in the YAML is for the Vitodens 111-W; edit it for your model.

## ⚠️ Disclaimer
Gas appliance – connect only to the boiler's OpenTherm terminals (low voltage), never to mains. At your own risk.

## More projects by OLAF

* [bosch-oven-dbus-esphome](https://github.com/Olaf-laboratory/bosch-oven-dbus-esphome) – Bosch Serie 8 oven without Home Connect – BSH D-Bus 2 decoded
* [samsung-washer-ww90ta-esphome](https://github.com/Olaf-laboratory/samsung-washer-ww90ta-esphome) – Samsung WW90TA washer – panel line sniffer
* [aeg-dryer-macs-esphome](https://github.com/Olaf-laboratory/aeg-dryer-macs-esphome) – AEG/Electrolux condenser dryer – MACS bus
* [acer-projector-rs232-esphome](https://github.com/Olaf-laboratory/acer-projector-rs232-esphome) – Acer projector – RS232 control & lamp hours
* [gas-meter-pulse-counter-esphome](https://github.com/Olaf-laboratory/gas-meter-pulse-counter-esphome) – Gas meter pulse counter, reading stored in flash
* [grundfos-upm3-pwm-monitor-esphome](https://github.com/Olaf-laboratory/grundfos-upm3-pwm-monitor-esphome) – Grundfos UPM3 circulation pump monitor (PWM feedback)
* [tigo-taptap-usr-dr134-home-assistant](https://github.com/Olaf-laboratory/tigo-taptap-usr-dr134-home-assistant) – Tigo optimizers without cloud – USR-DR134 + TapTap
* [wattrouter-eco-usb-reader](https://github.com/Olaf-laboratory/wattrouter-eco-usb-reader) – WATTrouter ECO – USB read-only reader
* [electricity-meter-dlms-esphome](https://github.com/Olaf-laboratory/electricity-meter-dlms-esphome) – Smart electricity meter EG.D (DLMS RS485, RJ-12)
* [tapo-c200-unbrick-uart-recovery](https://github.com/Olaf-laboratory/tapo-c200-unbrick-uart-recovery) – Tapo C200 v1 unbrick – UART console + hidden Ethernet recovery
* [solax-ev-charger-solar-home-assistant](https://github.com/Olaf-laboratory/solax-ev-charger-solar-home-assistant) – SolaX X3-HAC EV charger – smart solar & off-peak charging (blueprints)
* [home-assistant-voice-pe-custom-wake-word](https://github.com/Olaf-laboratory/home-assistant-voice-pe-custom-wake-word) – Voice PE – train your own wake word (Home Assistant add-on)

## Author

**OLAF** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).
