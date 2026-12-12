# ESPHome-Konfiguration

Die Datei [`Modbus.yaml`](Modbus.yaml) ist eine read-only ESPHome-Konfiguration für Marstek Jupiter C/E über RS485/Modbus.

## Vor dem Flashen anpassen

In `secrets.yaml`:

```yaml
wifi_ssid: "DEIN_WLAN"
wifi_password: "DEIN_WLAN_PASSWORT"
```

In [`Modbus.yaml`](Modbus.yaml) ersetzen:

- `api.encryption.key`
- `ota.password`
- `wifi.ap.password`

Die `x`-Platzhalter sind keine gültigen Zugangsdaten und müssen ersetzt werden.

## Standard-Setup

Die Datei ist für einen Wemos D1 Mini (ESP8266) mit MAX485 eingerichtet:

| Funktion | Pin |
|---|---:|
| UART RX | GPIO5 |
| UART TX | GPIO2 |
| RS485 Flow Control (DE/RE) | GPIO4 |

Modbus-Parameter:

- Slave-Adresse: `1`
- Baudrate: `115200`
- Datenformat: 8N1 (`stop_bits: 1`)
- Update-Intervall: `15s`

## Hinweise zu den Entitäten

- Bestehende Sensor-Namen bleiben stabil, damit Home-Assistant-Entitäten nicht unnötig wechseln.
- `BMS Temperature` (`0x000E`) ist neu aufgenommen. Am Jupiter C liefert das Register plausible Werte; am Jupiter E wurde mehrfach ein nahezu konstanter Wert um 25 °C beobachtet.
- `Battery Voltage 0x0020` und `Battery Voltage 0x0021` sind diagnostisch und standardmäßig deaktiviert. Per Gerätetest am Jupiter E (12.12.2026) sind sie als weitere Batteriespannungs-Messungen mit Skalierung ×0,016 bestätigt (Abweichung ≤0,1 V zur Batteriespannung). In Home Assistant können sie bei Bedarf aktiviert werden.
- `MAC Address` und `Communication Module` sind diagnostische Textsensoren aus den ASCII-Registerblöcken `0x1100`–`0x1105` und `0x1200`–`0x1205`.
- Energiezähler nutzen `state_class: total_increasing`, weil Tages-/Monatswerte zurückgesetzt werden.
- Die Konfiguration loggt `Marstek Modbus online/offline`, startet den ESP aber nicht automatisch neu. Ein optionales Watchdog-Beispiel für ESP32 steht in [`../docs/ESP32.md`](../docs/ESP32.md).

## ESP32

Für ESP32 den `esp8266:`-Block durch einen `esp32:`-Block ersetzen und die UART-/Flow-Control-Pins anpassen. Beispiel und Timeout-Checkliste: [`../docs/ESP32.md`](../docs/ESP32.md).
