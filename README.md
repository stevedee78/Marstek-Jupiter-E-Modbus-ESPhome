# Marstek Jupiter C/E – Modbus mit ESPHome

ESPHome-Konfiguration zum Auslesen eines Marstek Jupiter C/E über die RS485-/Modbus-Schnittstelle und zur Einbindung in Home Assistant.

> **Status:** Die Konfiguration in diesem Repository ist **read-only**. Sie liest Register aus, steuert den Speicher aber nicht. Schreibregister sind in der Registerliste dokumentiert, ihre Wirkung ist jedoch nicht bestätigt (siehe [Troubleshooting](docs/TROUBLESHOOTING.md#schreibzugriff-ems-modus--einspeiseleistung)).

## Inhalt

- [Hardware](#hardware)
- [Schnellstart](#schnellstart)
- [Verdrahtung](#verdrahtung)
- [ESPHome-Entitäten](#esphome-entitäten)
- [Register](#register)
- [ESP32 statt ESP8266](#esp32-statt-esp8266)
- [Fehlerbehebung](#fehlerbehebung)
- [Bekannte offene Punkte](#bekannte-offene-punkte)
- [Mitwirken](#mitwirken)

## Hardware

Verwendet wurde:

1. Wemos D1 Mini (ESP8266) mit USB-Netzteil
2. MAX485 TTL-zu-RS485-Schnittstellenmodul
3. Optional: SP1710/4P 15A Stecker (2 mm Pindurchmesser) oder der selbst modellierte/gedruckte Stecker aus [`3D_Model_Stecker/`](3D_Model_Stecker/readme.md)

Software:

- Home Assistant
- ESPHome
- Die angepasste YAML aus [`ESPhome/Modbus.yaml`](ESPhome/Modbus.yaml)

## Schnellstart

1. [`ESPhome/Modbus.yaml`](ESPhome/Modbus.yaml) in ESPHome übernehmen.
2. In `secrets.yaml` die Werte `wifi_ssid` und `wifi_password` setzen.
3. In der YAML die Platzhalter ersetzen:
   - `api.encryption.key`
   - `ota.password`
   - `wifi.ap.password`
4. Board und Pins prüfen. Die Standarddatei ist für einen Wemos D1 Mini eingerichtet:
   - UART RX: GPIO5
   - UART TX: GPIO2
   - RS485 Flow Control: GPIO4
5. Kompilieren, flashen und in Home Assistant einbinden.

Details stehen in [`ESPhome/README.md`](ESPhome/README.md).

## Verdrahtung

Pinbelegung des Modbus-Steckers am Jupiter E:

| Pin | Signal |
|---:|---|
| 1 | A |
| 2 | B |
| 3 | n. c. |
| 4 | n. c. |

Anders als beim Venus-Akku ist am Jupiter E eine 4-polige Buchse statt einer 5-poligen verbaut.

Hilfreiche Bilder:

- [RS485-Schnittstelle am Marstek](Bilder/RS485_Schnittstelle_Marstek.jpg)
- [Schaltplan](Wiring_diagram/shematic.jpg)
- [Breadboard-Aufbau](Wiring_diagram/breadboard.jpg)
- [ESP8266/RS485-Notizen](Bilder/WemosD1Mini-RS485notes.jpg)
- [Alle Bilder](Bilder/readme.md)

![RS485-Schnittstelle am Marstek](Bilder/RS485_Schnittstelle_Marstek.jpg)

## ESPHome-Entitäten

Die Konfiguration stellt u. a. bereit:

| Bereich | Entitäten |
|---|---|
| PV | PV1–PV4 Spannung, Strom, Leistung sowie `PV Gesamtleistung` |
| Netz/Akku | `Grid Power`, `Battery Voltage`, `Battery SOC`, `BMS Temperature` |
| Energie | Tages-/Monatserzeugung und Tages-/Monats-Netzeinspeisung |
| Diagnose | Geräte-ID, EMS/INV/MPPT/BMS/Screen-Version, Gerätetyp, PV-/INV-Status, MAC-Adresse, Kommunikationsmodul |
| Optional/diagnostisch | Scan-Register `0x0020`/`0x0021` (standardmäßig deaktiviert; per Gerätetest am Jupiter E als weitere Batteriespannungs-Messungen bestätigt) |

Bestehende Sensor-Namen wurden bei der Repo-Aufräumung nicht umbenannt, damit Home-Assistant-Entitäten stabil bleiben. Entfernt wurden nur zwei interne doppelte Rohsensoren ohne eigene Home-Assistant-Entität.

## Register

Die gepflegte Registerliste steht in [`ModbusAdressen/Register.md`](ModbusAdressen/Register.md). Sie unterscheidet:

- bestätigte Register aus der ursprünglichen Register-Tabelle,
- durch Scans gefundene Register aus Issue #9,
- unbekannte Scan-Register,
- Schreibregister, deren Wirkung noch nicht bestätigt ist.

## ESP32 statt ESP8266

Ein ESP32-Aufbau ist möglich, zeigte in Issue #8 aber sporadische Modbus-Timeouts in Kombination mit BLE und BME280. Pin-Beispiel, Checkliste und ein optionales Watchdog-Beispiel stehen in [`docs/ESP32.md`](docs/ESP32.md).

## Fehlerbehebung

Siehe [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md), u. a. zu:

- keine Modbus-Antwort / sporadische Timeouts,
- BMS-Temperatur bleibt am Jupiter E nahe 25 °C,
- Akku schaltet nachts ab,
- Schreibzugriff auf EMS-Modus/Einspeiseleistung wird ignoriert.

## Bekannte offene Punkte

- **Schreibzugriff:** Register `0x4002` (EMS-Modus) und `0x4003` (Netzeinspeiseleistung) werden in der Registerliste genannt, ein bestätigter Schreibweg ist aber nicht bekannt. Rückmeldungen mit Firmware-Versionen, Gateway/ESPHome-Setup und Modbus-Exception-Antworten helfen.
- **Unbekannte Register:** Mehrere Scan-Register sind noch nicht zugeordnet, z. B. `0x1000`–`0x1003` und `0x0023`.
- **Heizungsstatus:** Für die Frage, ob sich eine aktive Batterieheizung per Modbus erkennen lässt, ist noch kein Register bestätigt.

## Mitwirken

Register-Scans, Logs und Korrekturen sind willkommen. Bitte bei Issues Gerätetyp, Firmware-Versionen (EMS/INV/MPPT/BMS), ESPHome-/Gateway-Setup und relevante Logs angeben. Hinweise stehen in [`CONTRIBUTING.md`](CONTRIBUTING.md).

Die ursprüngliche Informationsquelle für dieses Projekt war die Facebook-Gruppe „Marstek Jupiter-C/E und Venus-C/E Speicher-Erfahrungen“.

![Projektfoto](https://github.com/user-attachments/assets/8a494c90-b655-4865-aa6c-1c927f2e4652)

![Projektfoto](https://github.com/user-attachments/assets/67881fd8-d277-4728-9f3f-f360f2400a92)
