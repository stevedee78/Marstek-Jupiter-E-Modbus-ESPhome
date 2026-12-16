# Changelog

## Unreleased – 2026-12-16

Register-Auswertung nach vier Tagen Scan-Beobachtung (Issue #9):

- `0x000E` (BMS Temperature): 25-°C-Untergrenze durch Langzeitdaten zweier Jupiter E belegt – Status „Bestätigt mit Einschränkung“; Platzhalter-Deutung korrigiert
- `0x0023`: modusgekoppelter Temperatur-Kandidat (zwei Wertbänder 50–59 / 75–84, Sprünge an `0x1002`-Einbrüchen); Skalierung ×0,5/×1 offen, kontrollierter Lasttest steht aus
- `0x1002` als Modus-Übergangsmarker dokumentiert; Null-Register `0x0011`, `0x0012`, `0x0024`, `0x0026`–`0x002A` als unbelegt/reserviert bestätigt

## Unreleased – 2026-12-12

Repository-Aufräumung und Dokumentations-Update:

- README neu strukturiert: Schnellstart, Verdrahtung, Entitäten, Register, ESP32- und Troubleshooting-Links
- Registerliste in `ModbusAdressen/Register.md` neu formatiert und um Scan-Register aus Issue #9 ergänzt
- ESPHome: `BMS Temperature` (`0x000E`) aufgenommen
- ESPHome: diagnostische, standardmäßig deaktivierte Scan-Sensoren `Battery Voltage 0x0020` und `Battery Voltage 0x0021` aufgenommen
- ESPHome: Textsensoren `MAC Address`, `Communication Module` und `Device Type Name` aufgenommen
- ESPHome: Online-/Offline-Logging für den Modbus-Controller ergänzt
- ESPHome: doppelte interne Rohsensoren (`EMS Mode Raw`, `Charge Status Raw`) und redundantes `interval`-Update entfernt
- ESPHome: Energiezähler auf `state_class: total_increasing` umgestellt
- ESPHome: Konfiguration mit ESPHome 2026.11.3 validiert und für den D1 Mini vollständig kompiliert (RAM 42,8 %, Flash 43,8 %); veraltete `register_count`-Zeilen bei den ASCII-Textsensoren entfernt
- Gerätetest auf Jupiter E 800 W bestanden (12.12.2026, OTA-Flash mit ESPHome 2026.11.3): MAC Address (0x1100, MAC des Kommunikationsmoduls), Communication Module (0x1200), Device Type 3 = Jupiter E 800 W und die Scan-Register 0x0020/0x0021 als Batteriespannungen (×0,016, Abweichung ≤0,1 V) bestätigt; BMS Temperature am Jupiter E konstant 25,0 °C. Details in `ModbusAdressen/Register.md`
- Korrektur zu `0x000E` (BMS Temperature): 30-Tage-Verlauf am Jupiter E zeigt keinen einzigen Wert ≠ 25,0 °C, auch nicht bei 550 W Ladeleistung – Status in der Registerliste auf „Scan“ zurückgesetzt; am Jupiter C stimmt das Register mit hm2mqtt überein
- ESPHome: diagnostische Scan-Sensoren für die unzugeordneten Register `0x0011`, `0x0012`, `0x0023`, `0x0024`, `0x0026`–`0x002A`, `0x1000`–`0x1003` aufgenommen (Rohwerte, standardmäßig deaktiviert), um u. a. ein mögliches Temperatur-Register zu finden (`0x0023` schwankte im Scan ~61–82)
- Neue Dokumentation: `docs/TROUBLESHOOTING.md`, `docs/ESP32.md`, `ESPhome/README.md`, `CONTRIBUTING.md`
- Bild- und Wiring-Ordner mit Index-READMEs versehen

Kompatibilität: Bestehende Sensor-Namen bleiben unverändert. Der Anzeigename des ESPHome-Geräts wurde von `Marstek_ModBus` zu `Marstek Modbus` geglättet.
