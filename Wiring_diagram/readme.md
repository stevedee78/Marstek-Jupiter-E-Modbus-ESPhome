# Wiring diagram

Verdrahtungsbilder zum ESP8266/MAX485-Aufbau.

- [Schaltplan](shematic.jpg)
- [Breadboard-Aufbau](breadboard.jpg)

Pinbelegung des Modbus-Steckers am Jupiter E:

| Pin | Signal |
|---:|---|
| 1 | A |
| 2 | B |
| 3 | n. c. |
| 4 | n. c. |

ESPHome-Standardpins der Datei [`../ESPhome/Modbus.yaml`](../ESPhome/Modbus.yaml): UART RX GPIO5, UART TX GPIO2, RS485 Flow Control GPIO4.
