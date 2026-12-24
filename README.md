# OpenTherm gas boiler → Home Assistant (ESPHome + DIYLESS Master OpenTherm Shield)

Full OpenTherm control and monitoring of a gas boiler with a **D1 mini** and the **DIYLESS Master OpenTherm Shield**
(ESPHome `opentherm` component) plus two DS18B20 probes on the flow/return pipes.

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

## Features
* Heating / DHW enable, **flow setpoint**, **DHW setpoint**, **max. modulation** (numbers in HA)
* Boiler temperature, DHW temperature, outdoor temperature (OT), modulation, flame, heating/DHW active, fault flags
* Boiler limits (DHW / CH min–max, OTC limits), OpenTherm version, device type/ID
* **Fault code with human-readable description and "what to do"** (Czech texts in the YAML)
* DS18B20 flow & return temperature (independent of the boiler sensors) on D5
* Wi-Fi tuned for stability (no power save), reset-reason diagnostics

![Entities in Home Assistant](docs/ha-entities.png)
*What you get in Home Assistant – real entities from my installation (entity names in Czech).*

## Hardware used
* **Wemos D1 mini** (ESP8266)
* **[DIYLESS Master OpenTherm Shield](https://diyless.com/product/master-opentherm-shield)** – plugs directly onto the
  D1 mini; the two-wire OpenTherm cable from the boiler goes into its green screw terminal.
  Power the shield / D1 mini as described on the DIYLESS product page.
* 2× DS18B20 probes (optional) + 4k7 pull-up resistor

<p>
<img src="https://diyless.com/products/master-opentherm-shield/carousel/master-opentherm-shield-2.png" width="230" alt="DIYLESS Master OpenTherm Shield – bottom side with pin labels">
<img src="https://diyless.com/products/master-opentherm-shield/carousel/master-opentherm-shield-4.png" width="230" alt="DIYLESS Master OpenTherm Shield stacked on a D1 mini, OpenTherm cable in the terminal">
</p>

*The shield (pin labels on the bottom) and stacked on a D1 mini with the OpenTherm cable in the green terminal.
Images © [DIYLESS](https://diyless.com/product/master-opentherm-shield), shown from their product page.*

## Wiring
The shield is stacked on the D1 mini, so the OpenTherm pins are fixed by the shield:
| D1 mini | Shield |
|---|---|
| D2 (GPIO4) | OpenTherm IN |
| D1 (GPIO5) | OpenTherm OUT |
| D5 (GPIO14) | DS18B20 bus (flow + return), 4k7 pull-up |

Put the addresses of **your** DS18B20 probes into the YAML (see the ESPHome log).
Entity names are in Czech – rename them as you like.

## Code
The complete ESPHome firmware is in **[`opentherm-boiler.yaml`](opentherm-boiler.yaml)**.

1. In the ESPHome Device Builder (Home Assistant add-on) create a new device and replace its YAML with the content of `opentherm-boiler.yaml`
   (or copy the file into your `esphome/` folder).
2. Add these keys to your ESPHome `secrets.yaml`: `wifi_ssid`, `wifi_password`, `api_encryption_key`, `ota_password`, `ap_password`
   (only the ones the YAML uses – look for `!secret`).
3. Adjust the pins / sensor addresses marked in the comments, then **Install** (first time over USB, later over Wi-Fi).
4. Home Assistant discovers the device automatically (ESPHome integration).

## ⚠️ Disclaimer
Gas appliance – connect only to the boiler's OpenTherm terminals (low voltage), never to mains. At your own risk.

## More projects by ZetorX

* [bosch-oven-dbus-esphome](https://github.com/HonzaZerak/bosch-oven-dbus-esphome) – Bosch Serie 8 oven without Home Connect – BSH D-Bus 2 decoded
* [samsung-washer-ww90ta-esphome](https://github.com/HonzaZerak/samsung-washer-ww90ta-esphome) – Samsung WW90TA washer – panel line sniffer
* [aeg-dryer-macs-esphome](https://github.com/HonzaZerak/aeg-dryer-macs-esphome) – AEG/Electrolux condenser dryer – MACS bus
* [acer-projector-rs232-esphome](https://github.com/HonzaZerak/acer-projector-rs232-esphome) – Acer projector – RS232 control & lamp hours
* [gas-meter-pulse-counter-esphome](https://github.com/HonzaZerak/gas-meter-pulse-counter-esphome) – Gas meter pulse counter, reading stored in flash
* [grundfos-upm3-pwm-monitor-esphome](https://github.com/HonzaZerak/grundfos-upm3-pwm-monitor-esphome) – Grundfos UPM3 circulation pump monitor (PWM feedback)
* [tigo-taptap-usr-dr134-home-assistant](https://github.com/HonzaZerak/tigo-taptap-usr-dr134-home-assistant) – Tigo optimizers without cloud – USR-DR134 + TapTap
* [wattrouter-eco-usb-reader](https://github.com/HonzaZerak/wattrouter-eco-usb-reader) – WATTrouter ECO – USB read-only reader
* [electricity-meter-dlms-esphome](https://github.com/HonzaZerak/electricity-meter-dlms-esphome) – Smart electricity meter EG.D (DLMS RS485, RJ-12)

## Author

**ZetorX** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).

---
### 🇨🇿 Česky
Řízení a sledování plynového kotle přes OpenTherm (D1 mini + DIYLESS shield): teploty, modulace, plamen, chyby s popisem.
