# ESP32-Hinweise

Die Standardkonfiguration in [`../ESPhome/Modbus.yaml`](../ESPhome/Modbus.yaml) ist für einen Wemos D1 Mini (ESP8266) eingerichtet. Ein ESP32-Aufbau wurde in Issue #8 beschrieben und lief grundsätzlich, zeigte aber sporadische Modbus-Timeouts in Kombination mit BLE und einem BME280/BMP280-Sensor.

## Pin-Beispiel aus Issue #8

| Funktion | ESP32-Pin |
|---|---:|
| I2C SDA (BME280) | GPIO21 |
| I2C SCL (BME280) | GPIO22 |
| Modbus RX | GPIO18 |
| Modbus TX | GPIO19 |
| RS485 Flow Control | GPIO26 |

In ESPHome dafür den `esp8266:`-Block durch einen `esp32:`-Block ersetzen und UART/Flow-Control anpassen, z. B.:

```yaml
esp32:
  board: esp32dev
  framework:
    type: arduino

uart:
  id: uart_marstek
  rx_pin: GPIO18
  tx_pin: GPIO19
  baud_rate: 115200
  stop_bits: 1

modbus:
  id: modbus1
  uart_id: uart_marstek
  flow_control_pin: GPIO26
```

## Timeout-Checkliste für ESP32

- Stabile Versorgung verwenden; USB-Versorgung testweise gegen ein separates Netzteil tauschen.
- Gemeinsame Masse zwischen ESP32, RS485-Modul und I2C-Sensor sicherstellen.
- DE/RE-Timing des RS485-Moduls prüfen; manche Module brauchen den Flow-Control-Pin, andere schalten automatisch um.
- BLE-Proxy und Modbus testweise getrennt betreiben, um Funk-/Timing-Einflüsse einzugrenzen.
- I2C-Sensor testweise deaktivieren oder auf einen anderen I2C-Bus legen.
- Update-Intervall nicht unnötig verkürzen; Standard ist `15s`.
- Logs auf `Marstek Modbus offline (no response)` und die Zeitpunkte der Aussetzer prüfen.

Weitere Punkte stehen in [`TROUBLESHOOTING.md`](TROUBLESHOOTING.md).

## Optionaler Watchdog (Neustart bei Modbus-Offline)

Die Standardkonfiguration loggt nur online/offline und startet nicht automatisch neu. Wer wie in Issue #8 einen Neustart bei ausbleibender Modbus-Antwort möchte, kann einen Restart-Button ergänzen und `on_offline` erweitern:

```yaml
button:
  - platform: restart
    id: restart_button
    name: "Marstek Modbus Restart"
    entity_category: diagnostic

modbus_controller:
  - id: marstek
    address: 1
    modbus_id: modbus1
    setup_priority: -10
    update_interval: 15s
    on_online:
      then:
        - logger.log: "Marstek Modbus online"
    on_offline:
      then:
        - logger.log:
            level: WARN
            format: "Marstek Modbus offline (no response) - restarting"
        - delay: 1s
        - button.press: restart_button
```

Achtung: Ein automatischer Neustart kann eine instabile Verdrahtung oder Versorgung verdecken und bei dauerhaftem Busfehler zu Neustart-Schleifen führen. Erst die Checkliste oben abarbeiten.
