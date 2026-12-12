# Mitwirken

Register-Scans, Logs, Korrekturen und ESPHome-Verbesserungen sind willkommen.

## Issues

Bitte möglichst angeben:

- Gerät: Jupiter C, Jupiter C Plus oder Jupiter E, inkl. Leistungsvariante
- Firmware-Versionen: EMS, INV, MPPT, BMS, Screen (Register `0x001C`–`0x001F`, `0x0022` oder App)
- Aufbau: ESP8266/ESP32/Modbus-TCP-Gateway, RS485-Modul, Pins, Versorgung
- ESPHome-Version und relevante YAML-Ausschnitte ohne Zugangsdaten
- Logs rund um den Fehler, bei Register-Scans Rohwerte (dezimal und hexadezimal)

## Register-Scans

Neue Register bitte in diesem Format melden:

```text
Adresse | Rohwert dez | Rohwert hex | vermutete Bedeutung | Skalierung | Vergleichswert (App/Cloud/Messung)
0x000E  | 300         | 0x012C      | BMS Temperature    | 0,1 °C    | App: 30 °C
```

Unbekannte Register werden in [`ModbusAdressen/Register.md`](ModbusAdressen/Register.md) als „Unbekannt“ geführt, bis Bedeutung und Skalierung durch Vergleichswerte gestützt sind.

## Schreibzugriffe

Schreibregister sind nicht bestätigt. Bitte keine Steuerungs-Entitäten (Number/Switch) einbauen, solange ein Schreibweg nicht reproduzierbar dokumentiert ist. Für Schreibversuche Function Code, gesendete Bytes/Werte, Antwort/Exception und beobachtete Wirkung angeben.

## Sicherheit

Arbeiten an Speicher, PV und Netzanschluss nur spannungsfrei und nach Herstelleranleitung durchführen. Dieses Projekt ist ein Community-Projekt und ersetzt keine Hersteller-Dokumentation oder Support-Auskunft.
