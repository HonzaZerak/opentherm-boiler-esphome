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

## Wiring
| D1 mini | Shield |
|---|---|
| D2 (GPIO4) | OpenTherm IN |
| D1 (GPIO5) | OpenTherm OUT |
| D5 (GPIO14) | DS18B20 bus (flow + return), 4k7 pull-up |

Put the addresses of **your** DS18B20 probes into the YAML (see the ESPHome log).
Entity names are in Czech – rename them as you like.

## ⚠️ Disclaimer
Gas appliance – connect only to the boiler's OpenTherm terminals (low voltage), never to mains. At your own risk.

## Author

**ZetorX** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).

---
### 🇨🇿 Česky
Řízení a sledování plynového kotle přes OpenTherm (D1 mini + DIYLESS shield): teploty, modulace, plamen, chyby s popisem.
