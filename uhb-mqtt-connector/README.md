# Home Assistant App: Uni Bremen MQTT Connector

This Home Assistant App sends specified states collected by Home Assistant to a configured MQTT Broker. It is intended to collect data from demonstrators in research projects by the [working groug Optimization and Optimal Control](https://www.math.uni-bremen.de/zetem/cms/detail.php?id=4381&language=en). 

---

## Configuration

The App reads the configuration from the file `ha_exporter.json5` in the App 
configuration directory. An example configuration is provided below. The 
`logging` section is optional. It takes a Python
[`logging.config.dictConfig`](https://docs.python.org/3/library/logging.config.html#logging-config-dictschema)
dictionary. Without it, messages of level INFO and above (connections, lost
connections, reconnects, dropped messages) are written to the app log. Set the
level of the `uhb.ha-mqtt-connector` logger to `DEBUG` to also log every sent
message (topic only).

```
{
   "mqtt": {
      "host": "localhost",
      "port": 1883,
      "demonstrator_id": "HA_00000000",
      "api_key": "0123456789abcdef0123456789abcdef"
   },
   "devices": [
      {
         "type": "power_meter",
         "name": "main_power_meter",
         "value_mappings": [
            { "entity": "sensor.power_meter_consumption", "unit": "kWh", "mqtt_name": "total_imported" },
            { "entity": "sensor.power_meter_exported", "unit": "kWh", "mqtt_name": "total_exported" },
            { "entity": "sensor.power_meter_active_power", "unit": "W", "mqtt_name": "power" }
         ]
      },
   ],
   "logging": {
      "version": 1,
      "formatters": {
         "simple_formatter": {"format": "[{asctime}] [{name} {funcName}] [{levelname}]: {message}", "style": "{"}
      },
      "handlers": {
         "simple_handler": { "class":"logging.StreamHandler", "formatter": "simple_formatter", "level": "DEBUG" },
      },
      "loggers": {
         "" : { "handlers": ["simple_handler"], "level": "INFO" },
         "uhb.ha-mqtt-connector": { "level": "DEBUG"},
      }

   }
}

```

---

## License

```
Uni Bremen MQTT Connector Home Assistant App
Copyright (C) 2026  Kevin Holm

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as
published by the Free Software Foundation, either version 3 of the
License.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```
