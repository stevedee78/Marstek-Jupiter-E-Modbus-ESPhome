# Fehlerbehebung

## Keine Modbus-Antwort oder sporadische Timeouts

Symptome: Home Assistant zeigt keine neuen Werte, im ESPHome-Log erscheint sinngemäß „keine Antwort“ vom Modbus-Controller, oder die Konfiguration meldet `Marstek Modbus offline (no response)`.

Prüfliste:

1. **Versorgung:** ESP und RS485-Modul stabil versorgen. Ein separates USB-Netzteil hat in Issue #8 die Aussetzer verringert, aber nicht vollständig beseitigt.
2. **Gemeinsame Masse:** GND von ESP, RS485-Modul und ggf. weiterer Sensorik verbinden.
3. **A/B nicht vertauscht:** Pin 1 = A, Pin 2 = B am Jupiter-Stecker. Bei vertauschten Leitungen kommen typischerweise gar keine Antworten.
4. **Flow Control (DE/RE):** Der `flow_control_pin` muss zum RS485-Modul passen. Falsches DE/RE-Timing kann sporadische Timeouts verursachen.
5. **UART-Pins:** Hardware-UART verwenden, keine Pins mit Boot-/Strapping-Konflikten. Die Standarddatei nutzt am ESP8266 RX GPIO5, TX GPIO2, Flow Control GPIO4.
6. **Parameter:** Slave-Adresse `1`, `115200` Baud, 8N1.
7. **Nur ein Master:** Nicht gleichzeitig mit einem zweiten RS485-Master/Gateway auf denselben Bus schreiben/lesen.
8. **Kabel und Terminierung:** Kurze, verdrillte Leitungen bevorzugen. Bei längeren Strecken Terminierung/Bias des RS485-Busses prüfen.
9. **Zusatzlast auf dem ESP:** BLE-Proxy, I2C-Sensoren und viele Entitäten können Timing-Probleme verstärken, besonders auf dem ESP32. Siehe [ESP32-Hinweise](ESP32.md).
10. **Update-Intervall:** Das Standardintervall ist `15s`. Sehr kurze Intervalle erhöhen die Buslast und können Timeouts provozieren.

Hilfreiche Angaben für ein Issue: ESPHome-Log rund um den Aussetzer, Boardtyp, Pins, RS485-Modul, Versorgung, Kabellänge, Firmware-Versionen des Speichers und ob ein ESP8266-Parallelaufbau stabil läuft.

## BMS-Temperatur bleibt um 25 °C

Register `0x000E` liefert am Jupiter C plausible BMS-Temperaturen. Am Jupiter E wurde mehrfach ein nahezu konstanter Wert um 25 °C beobachtet, während externe Sensoren an den Kühlrippen deutlich andere Werte zeigten.

Das spricht für einen internen Sensorwert mit anderer Messstelle oder eine firmwareabhängige Darstellung. Der Wert ist in der ESPHome-Konfiguration als `BMS Temperature` enthalten, sollte am Jupiter E aber nicht ungeprüft als Gehäuse- oder Zelltemperatur interpretiert werden.

## Akku schaltet nachts ab

Ein Abschalten trotz hohem SOC oder ein Einbruch auf 0 % ist kein ESPHome-/Modbus-Fehler dieses Projekts. In Issue #10 wurden Firmware-Versionen BMS 213 / EMS 138 / INV 108 / MPPT 214 genannt; der Support hielt den Akku zunächst für in Ordnung, er schaltete nachts bei 80 % jedoch ab.

Sinnvolle Dokumentation für Support/Garantie:

- Zeitpunkte der Abschaltungen
- SOC, Batteriespannung und Grid Power vor/nach dem Ereignis aus Home Assistant
- Firmware-Versionen EMS/INV/MPPT/BMS/Screen
- Umgebungstemperatur und Lastprofil in der Nacht
- Screenshots/Exporte aus der Marstek-App

Ein bestätigtes Modbus-Register für eine aktive Batterieheizung ist derzeit nicht bekannt. Falls ein Scan ein solches Register findet, bitte mit Rohwerten und App-/Cloud-Vergleich in Issue #9 ergänzen.

## Schreibzugriff: EMS-Modus / Einspeiseleistung

Die Register `0x4002` (EMS-Modus) und `0x4003` (Netzeinspeiseleistung) stehen in der Registerliste. Bisher ist aber kein erfolgreicher Schreibweg bestätigt. In Issue #9 wurde berichtet, dass Schreibversuche per FC06/FC16 über ein LAN-RS485-Gateway ignoriert wurden.

Die ESPHome-Konfiguration bleibt deshalb read-only. Für neue Erkenntnisse bitte angeben:

- Gerätetyp und Firmware-Versionen
- direkter RS485-Anschluss oder Modbus-TCP-Gateway
- Function Code, Adresse, Wert und gesendete Rohbytes
- Antwort oder Modbus-Exception des Geräts
- ob vorher ein Moduswechsel in der App nötig war
- beobachtete Änderung in App/Home Assistant

## Werte wirken falsch oder springen

- Skalierung in [`../ModbusAdressen/Register.md`](../ModbusAdressen/Register.md) prüfen.
- Bei PV-Leistungen kann ein Filter helfen, sollte aber nicht die Ursache von Timeouts verdecken.
- Energiezähler sind Tages-/Monatswerte und setzen zurück; sie nutzen deshalb `state_class: total_increasing`.
- Scan-Register `0x0020`/`0x0021` sind diagnostisch und standardmäßig deaktiviert, weil ihre genaue Bedeutung noch offen ist.
