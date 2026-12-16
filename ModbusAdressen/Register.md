# Modbus-Register – Marstek Jupiter C/E

Diese Liste führt die ursprünglich dokumentierten Register und die später per Scan gefundenen Register zusammen.

- Protokoll: Modbus RTU über RS485
- Slave-Adresse: `1`
- Baudrate: `115200`, 8N1
- Register-Typ der gelesenen Werte: Holding Register

## Status-Legende

| Status | Bedeutung |
|---|---|
| Bestätigt | In der ursprünglichen Register-Tabelle dokumentiert und in der ESPHome-Konfiguration verwendet |
| Bestätigt mit Einschränkung | Bedeutung durch Messdaten belegt, aber mit dokumentierter Einschränkung (z. B. Anzeigegrenze) |
| Scan | Per Register-Scan gefunden (Issue #9), Bedeutung/Skalierung teilweise noch zu bestätigen |
| Unbekannt | Register antwortet, Bedeutung noch nicht zugeordnet |
| Schreiben unbestätigt | Register ist als Schreibregister dokumentiert, ein funktionierender Schreibweg ist aber nicht bestätigt |

## PV, Netz und Akku

| Adresse | Name | Typ | Skalierung | Status | Hinweise |
|---:|---|---|---|---|---|
| `0x0001` | PV1 Voltage | u16 | 0,1 V | Bestätigt | Beispiel: Rohwert 450 → 45,0 V |
| `0x0002` | PV1 Current | u16 | 0,1 A | Bestätigt | Beispiel: Rohwert 150 → 15,0 A |
| `0x0003` | PV1 Power | u16 | 1 W | Bestätigt | |
| `0x0004` | PV2 Voltage | u16 | 0,1 V | Bestätigt | |
| `0x0005` | PV2 Current | u16 | 0,1 A | Bestätigt | |
| `0x0006` | PV2 Power | u16 | 1 W | Bestätigt | |
| `0x0007` | PV3 Voltage | u16 | 0,1 V | Bestätigt | |
| `0x0008` | PV3 Current | u16 | 0,1 A | Bestätigt | |
| `0x0009` | PV3 Power | u16 | 1 W | Bestätigt | |
| `0x000A` | PV4 Voltage | u16 | 0,1 V | Bestätigt | |
| `0x000B` | PV4 Current | u16 | 0,1 A | Bestätigt | |
| `0x000C` | PV4 Power | u16 | 1 W | Bestätigt | |
| `0x000D` | Grid Power / AC Output Power | u16 | 1 W | Bestätigt | Netz-/AC-Leistung |
| `0x000E` | BMS Temperature | u16 | 0,1 °C | Bestätigt mit Einschränkung | Reale Temperatur mit harter Untergrenze bei 25,0 °C (Werte darunter werden nie ausgegeben). Oberhalb der Grenze folgt der Wert der Gerätetemperatur: Langzeitdaten zweier Jupiter E (Issue #9) zeigen typisch ca. +6 °C über einem Sensor auf dem Gehäuse/am Akku (lastabhängig ca. +3 bis +8 °C), Maximum 46 °C im Sommer. Rohwechsel nur ganze Grade beobachtet (Skalierung ×0,1, Quantisierung 1 °C). Im Winter konstant 25,0 °C – als Messung dann unbrauchbar, als Thermal-Warnung im Sommer geeignet. Jupiter C: stimmt mit der BMS-Temperatur aus hm2mqtt überein |
| `0x000F` | Battery Voltage | u16 | 0,1 V | Bestätigt | Beispiel: Rohwert 550 → 55,0 V |
| `0x0010` | Battery SOC | u16 | 1 % | Bestätigt | Ladezustand |
| `0x0020` | Battery Voltage (Scan) | u16 | 0,016 V | Bestätigt | Gerätetest Jupiter E (12.12.2026): 52,40 V bei Batteriespannung (`0x000F`) 52,3 V – weitere Spannungsmessung, vermutlich BMS-/Pack-Spannung |
| `0x0021` | Battery Voltage (Scan) | u16 | 0,016 V | Bestätigt | Gerätetest Jupiter E (12.12.2026): 52,34 V bei Batteriespannung (`0x000F`) 52,3 V – weitere Spannungsmessung, vermutlich BMS-/Pack-Spannung |
| `0x0023` | Temperatur-Kandidat (modusgekoppelt) | u16 | ×0,5 oder ×1 °C (offen) | Scan | Vier-Tage-Verlauf Jupiter E (12.–16.12.2026, Issue #9): zwei Wertbänder 50–59 und 75–84 ohne Zwischenwerte; 10 Sprünge zwischen den Bändern fallen exakt auf Einbrüche von `0x1002` – Temperatur der selbstwärmenden Elektronik plus Modus-Offset ca. +25 roh im aktiven Modus. Nachtminima 50–51 bei −2,3 °C Außentemperatur schließen Zell-/Umgebungstemperatur aus; ganzzahlige Spannung und Fahrenheit sind widerlegt. Skalierung offen: ×0,5 Platinen-/Innentemperatur (Basis 25–29,5 °C, aktiv 37,5–42 °C; Juli-Scan 61–82 → 30,5–41 °C) oder ×1 MOS-/Wechselrichter-Temperatur (aktiv 75–84 °C, aber 50–59 °C bei 0 W im Dezember hoch). Kontrollierter Lasttest steht aus |

## Energiezähler

| Adresse | Name | Typ | Skalierung | Status | Hinweise |
|---:|---|---|---|---|---|
| `0x0013` | Daily Generation | u32 | 0,01 kWh | Bestätigt | Tageserzeugung, 2 Register |
| `0x0015` | Monthly Generation | u32 | 0,01 kWh | Bestätigt | Monatserzeugung, 2 Register |
| `0x0017` | Daily Grid Feed | u32 | 0,01 kWh | Bestätigt | Tägliche Netzeinspeisung, 2 Register |
| `0x0019` | Monthly Grid Feed | u32 | 0,01 kWh | Bestätigt | Monatliche Netzeinspeisung, 2 Register |

## Geräte- und Versionsinfo

| Adresse | Name | Typ | Skalierung | Status | Hinweise |
|---:|---|---|---|---|---|
| `0x001B` | Device ID | u16 | – | Bestätigt | |
| `0x001C` | EMS Version | u16 | – | Bestätigt | |
| `0x001D` | INV Version | u16 | – | Bestätigt | Wechselrichter-Version |
| `0x001E` | MPPT Version | u16 | – | Bestätigt | |
| `0x001F` | BMS Version | u16 | – | Bestätigt | |
| `0x0022` | Screen Version | u16 | – | Bestätigt | |
| `0x0025` | Device Type | u16 | – | Bestätigt | Zuordnung siehe unten |

Gerätetyp-Zuordnung aus Community-Registerlisten (Wert 3 am Jupiter E per Gerätetest am 12.12.2026 bestätigt):

| Wert | Gerät |
|---:|---|
| 0 | Jupiter C 800 W |
| 1 | Jupiter C 1000 W |
| 2 | Jupiter C 600 W |
| 3 | Jupiter E 800 W |
| 4 | Jupiter E 1000 W |
| 5 | Jupiter E 600 W |

## Statusregister

| Adresse | Name | Typ | Status | Hinweise |
|---:|---|---|---|---|
| `0x1000` | Unbekannt | u16 | Unbekannt | Vier-Tage-Verlauf Jupiter E (12.–16.12.2026): konstant 1 |
| `0x1001` | Unbekannt | u16 | Unbekannt | Werte 1–3; Wechsel 3→1 exakt beim `0x0023`-Abwärtssprung am 13.12.2026 14:55 Uhr, 1→2→3 am 16.12.2026 16:40 Uhr |
| `0x1002` | Modus-Übergangsmarker (Kandidat) | u16 | Scan | Normalwert 1 mit kurzen Einbrüchen auf 0 (4–75 s); alle 10 Bandwechsel von `0x0023` im Vier-Tage-Verlauf fallen auf einen solchen Einbruch |
| `0x1003` | Unbekannt | u16 | Unbekannt | Wechselt 0/1; Nullsegmente häufen sich in den Hochband-Zeiten von `0x0023` (14.12.2026: 58 Segmente) |
| `0x1004` | PV1 Working Status | u16 | Bestätigt | 0 = nicht aktiv, 1 = aktiv |
| `0x1005` | PV2 Working Status | u16 | Bestätigt | 0 = nicht aktiv, 1 = aktiv |
| `0x1006` | PV3 Working Status | u16 | Bestätigt | 0 = nicht aktiv, 1 = aktiv |
| `0x1007` | PV4 Working Status | u16 | Bestätigt | 0 = nicht aktiv, 1 = aktiv |
| `0x1008` | INV Working Status | u16 | Bestätigt | 0 = nicht aktiv, 1 = aktiv |
| `0x1009` | Charge/Discharge Marker | u16 | Bestätigt | Lade-/Entlade-Marker, genaue Wertezuordnung offen |
| `0x100A` | Allow Discharge Power | u16 | Bestätigt | Zulässige Entladeleistung in W |

## ASCII-Blöcke

Jedes Register enthält zwei ASCII-Zeichen (High Byte = erstes Zeichen, Low Byte = zweites Zeichen).

| Adresse | Name | Länge | Status | Beispiel |
|---:|---|---:|---|---|
| `0x1100`–`0x1105` | MAC Address | 6 Register / 12 Zeichen | Bestätigt | `4214e4db2236` → `42:14:e4:db:22:36`. Gerätetest Jupiter E (12.12.2026): MAC des Marstek-Kommunikationsmoduls (nicht die MAC des ESP8266/ESP32) |
| `0x1200`–`0x1205` | Communication Module | 6 Register / 12 Zeichen | Bestätigt | `202409090159`; Wert entspricht der Anzeige „Kommunikationsmodul“ in der Marstek-App, am Jupiter E per Gerätetest bestätigt |

## Gerätetest Jupiter E (12.12.2026)

Die bereinigte ESPHome-Konfiguration dieses Repositorys wurde auf einem Jupiter E 800 W (BMS 210, EMS 140, INV 108, MPPT 213, Screen 110) mit einem Wemos D1 Mini und ESPHome 2026.11.3 per OTA geflasht und getestet:

- Alle bisherigen Sensoren liefern unverändert Werte; Energiezähler (u. a. Monthly Generation) laufen weiter.
- `0x1100`–`0x1105` liefert die MAC-Adresse des Marstek-Kommunikationsmoduls im Format `xx:xx:xx:xx:xx:xx` (Gerätetest: `24:19:72:xx:xx:xx`, letzte Bytes maskiert). Sie unterscheidet sich von der MAC des ESP8266/ESP32.
- `0x1200`–`0x1205` liefert den Wert des Kommunikationsmoduls (`202409090159`).
- Device Type (`0x0025`) = 3 → „Jupiter E 800 W“.
- `0x0020` = 52,40 V und `0x0021` = 52,34 V (je ×0,016) bei Batteriespannung (`0x000F`) 52,3 V – beide Register sind weitere Spannungsmessungen.
- BMS Temperature (`0x000E`) bleibt am Jupiter E im Winter konstant bei 25,0 °C: In 30 Tagen Verlauf (12.11.–12.12.2026) kein einziger abweichender Wert, auch nicht an Tagen mit PV-Spitzen um 500–550 W und SOC-Hüben bis 74 %. Langzeitdaten zweier weiterer Jupiter E (Issue #9, Auswertung 13.–16.12.2026) zeigen: 25 °C ist eine harte Untergrenze des Registers, darüber folgt der Wert der Gerätetemperatur (typisch ca. +6 °C über einem Sensor auf dem Gehäuse/am Akku, Maximum 46 °C im Sommer). Die konstanten 25,0 °C im kalten Schuppen sind damit die erwartete Untergrenze, kein Platzhalter. Am Jupiter C stimmt der Wert mit hm2mqtt überein.
- Modbus-Zyklen alle 15 s ohne wiederkehrende Timeouts im Beobachtungsfenster.

## Weitere Scan-Register ohne Zuordnung

Diese Register antworteten im Scan mit 0 und blieben auch im Vier-Tage-Verlauf (12.–16.12.2026) durchgehend 0 – auch an der PV-Spitze (334 W) und bei Ladebeginn/-ende. Sie gelten auf der Jupiter-E-Firmware als unbelegt/reserviert:

`0x0011`, `0x0012`, `0x0024`, `0x0026`, `0x0027`, `0x0028`, `0x0029`, `0x002A`

## Schreibregister (Wirkung nicht bestätigt)

Die folgenden Register stehen in der ursprünglichen Register-Tabelle. Ein erfolgreicher Schreibzugriff ist bisher nicht bestätigt; in Issue #9 wurde berichtet, dass Schreibversuche auf `0x4002`/`0x4003` per Modbus TCP ignoriert wurden. Die ESPHome-Konfiguration in diesem Repository bleibt deshalb read-only.

| Adresse | Name | Typ | Skalierung | Status | Hinweise |
|---:|---|---|---|---|---|
| `0x4000` | Surplus Power Feed-in | u16 | – | Schreiben unbestätigt | Überschuss-Einspeisung |
| `0x4001` | Reset | u16 | – | Schreiben unbestätigt | In der Vorlage als „reset the jugter“ bezeichnet; Bedeutung unklar |
| `0x4002` | Select EMS Mode | u16 | – | Schreiben unbestätigt | EMS-Modus auswählen |
| `0x4003` | Set Grid-connected Power | u16 | 1 W | Schreiben unbestätigt | Netzeinspeiseleistung festlegen |
| `0x4004` | Set Device ID | u16 | – | Schreiben unbestätigt | Geräte-ID festlegen |

Bitte Schreibversuche nur mit vollständigen Angaben dokumentieren: Gerätetyp, Firmware-Versionen, RS485/TCP-Gateway, Function Code (FC06/FC16), gesendeter Wert, Modbus-Antwort/Exception und beobachtete Wirkung.

## Quellen und Hinweise

- Ursprüngliche Register-Tabelle dieses Repositorys
- Register-Scan und Diskussion in Issue #9
- Community-Registerlisten, u. a. [modbusconnect: Jupiter C Plus](https://modbusconnect.com/configurations/marstek-jupiter-c-plus)
- Vergleichswerte aus der Marstek-Cloud über [hm2mqtt](https://github.com/tomquist/hm2mqtt) (nur zum Abgleich, nicht Teil dieses Projekts)

![Register-Tabelle Jupiter](../Bilder/RegisterTabelleJupiter.jpeg)
