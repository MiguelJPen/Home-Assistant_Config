# ESPHome configuration

This directory contains the firmware configuration for ten ESP32 nodes. The nodes handle local inputs, relays, sensors, and schedules. They exchange entity states, time, and actions with Home Assistant over the native API. See the [Home Assistant configuration](../README.md) for the automations and history that consume those entities. [ESPHome component index](https://esphome.io/components/) · [Home Assistant ESPHome integration](https://www.home-assistant.io/integrations/esphome/)

## Devices

Each active node below has a top-level firmware entry point. The device base selects the ESP32 board and Arduino framework. Network packages supply the LAN8720 Ethernet settings or Wi-Fi and fallback access point. [Ethernet](https://esphome.io/components/ethernet/) · [Wi-Fi](https://esphome.io/components/wifi/)

### alarm

The interior alarm node reads GPIO motion and tamper inputs and exposes switches for the interior and exterior sirens. Home Assistant uses its single- and double-beep API actions for alarm feedback. The node also exposes a path-gate button that pulses its output for one second.

It runs on a `nodemcu-32s` over Wi-Fi. [Node configuration](alarm.yaml)

### exterior-alarm

The exterior alarm node reads analog inputs for the perimeter barriers and the living-room window. Each zone publishes a pair of binary sensors for the alarm and tamper states. The shared zone package filters transitions before reporting them to Home Assistant.

It runs on a `nodemcu-32s` over Wi-Fi. [Node configuration](exterior-alarm.yaml) · [Analog zone package](alarm/sensor_pair.yaml)

### fence-gate

The fence-gate node exposes a button for the wicket door and a cover entity for the main gate. A contact sensor supplies the main gate's open or closed state. Its open, close, and stop commands all pulse the same gate-controller output.

It uses the `esp-wrover-kit` board configuration on WT32-ETH01 Ethernet. [Node configuration](fence-gate.yaml)

### heater

The main house thermostat reads `sensor.house_temperature` from Home Assistant and switches an internal relay between heating and idle. It exposes the relay state as a binary sensor, applies a startup delay and minimum run and off times, and provides `home`, `eco`, and `away` presets.

It uses the `esp-wrover-kit` board configuration on WT32-ETH01 Ethernet. [Node configuration](heater.yaml) · [ESPHome thermostat](https://esphome.io/components/climate/thermostat/)

### madrid-heater

The Madrid thermostat uses `sensor.min_room_temperature` from the Madrid Home Assistant instance. It switches the local heating relay, reports when it is on, and applies a startup delay and minimum run and off times. Its presets are `sleep`, `home`, `eco`, and `away`.

It runs on an `esp32dev` over the Madrid Wi-Fi network. [Node configuration](madrid-heater.yaml)

### murcia-heater

The Murcia thermostat controls and reports the local heating relay using `sensor.min_room_temperature` from the Murcia Home Assistant instance. It uses the same cycling safeguards and `sleep`, `home`, `eco`, and `away` presets as the Madrid node.

It runs on an `esp32dev` over the Murcia Wi-Fi network. [Node configuration](murcia-heater.yaml)

### irrigation

The irrigation node controls the north and south watering valves, the shared master valve, the pool-fill valve, and the valve power supply. It also controls the garage light. It uses the `esp-wrover-kit` board configuration on WT32-ETH01 Ethernet. [Node configuration](irrigation.yaml)

It imports `sensor.exterior_temperature`, the 48-hour mean temperature and mean and minimum humidity, and yesterday's rainfall from the `last_period` attribute of `sensor.precipitation`. [Home Assistant weather statistics](../irrigation.yaml) · [Imported inputs](irrigation/ha_parameters.yaml)

The north and south zones each have manual duration and automatic scheduling controls. The automatic schedule uses the selected plant type, temperature, humidity, and yesterday's rainfall to decide when and how long to water. The configured water window is 08:00–16:00 in odd-numbered months and 16:00–midnight in even-numbered months. When the availability flag turns off, the controller closes the valves. The exterior temperature input also triggers a freeze-protection routine below 0 °C. [Availability and valve transitions](irrigation/irrigation_control.yaml) · [Schedule calculations](irrigation.hpp)

### pool

The pool node controls the circulation pump and pool lights, reads independent pump-running feedback, and counts rain gauge pulses. A physical switch also controls the lights locally. It runs on an Olimex `esp32-poe` over Ethernet. [Node configuration](pool.yaml) · [Pool light controls](pool/pool_lights.yaml)

It imports the 48-hour mean exterior temperature for pump scheduling and `switch.pool_automatic_mode` from Home Assistant to coordinate automatic filling. [Imported inputs](pool/ha_parameters.yaml)

#### Pump

The pump has four modes. `Manual` uses the exposed pump switch. `Automatic` runs temperature-dependent cycles during daylight. `Full-time` runs from sunrise to sunset. `Winter` schedules a 30-minute run at 13:00. [Pump mode logic](pool/pump/pump_logic.yaml) · [Pump schedule functions](pool.hpp)

#### Pool filling

Pool filling crosses two controllers through Home Assistant. The action names are part of the device interface. [Pool-side filling logic](pool/pool_filling.yaml) · [Irrigation-side filling logic](irrigation/pool_filling.yaml)

1. With automatic filling enabled, the pool node sends `esphome.irrigation_request_pool_water`. The irrigation node schedules a fill in its configured water window and acknowledges it with `esphome.pool_filling_requested`.
2. At the scheduled start, irrigation calls `esphome.pool_filling_start`. The pool node stops the pump, waits two seconds, and calls `esphome.irrigation_filling_start` to begin the valve transition. The manual filling switch invokes `esphome.pool_manual_filling_start` and supplies its own duration.
3. On a normal valve stop, irrigation calls `esphome.pool_filling_completed`. The pool clears its filling state and can resume a scheduled pump run.

Scheduled fills get a two-minute slot. The irrigation API has a `request_more_pool_water` action, while the pool-side extension loop is currently a stub. The local high- and low-level float inputs in [`pool/pool_level.yaml`](pool/pool_level.yaml) are commented out, and the pump code sets `secure_pumping` on API connection. The separate [pool-sensor](#pool-sensor) node reports distance to the water for Home Assistant.

#### Rain gauge

[`pool/pluviometer.yaml`](pool/pluviometer.yaml) counts tipping-bucket pulses with a 1 ms pulse filter. `Rain flips` reports tips per minute. `Pluviometer` reports cumulative rainfall at `0.269574 mm` per tip, with one decimal place configured. The `esphome.pool_set_total` action takes an integer `new_total` in raw tips. Changing the raw total changes the millimetre reading sent to Home Assistant. [Pulse meter](https://esphome.io/components/sensor/pulse_meter/)

### pool-sensor

The pool sensor node measures water temperature once a minute with a Dallas sensor on 1-Wire. An A02YYUW ultrasonic sensor measures the distance to the water over UART. The distance reading passes through median and moving-average filters before publication to Home Assistant.

It runs on an Olimex `esp32-poe` over Ethernet. [Node configuration](pool-sensor.yaml) · [Dallas temperature](https://esphome.io/components/sensor/dallas_temp/) · [A02YYUW](https://esphome.io/components/sensor/a02yyuw/)

### outdoor-monitor

The outdoor monitor uses a SEN66 over I²C to measure PM1, PM2.5, PM10, temperature, humidity, CO₂, and VOC and NOx indices. It samples every ten seconds, smooths selected readings, derives absolute humidity and dew point, and exposes sensor diagnostics. It uses Home Assistant's 24-hour means from `sensor.outdoor_pm2_5_24h_mean` and `sensor.outdoor_pm10_24h_mean` to calculate a five-level air-quality index and label.

It runs on an Olimex `esp32-poe` over Ethernet. [Node configuration](outdoor-monitor.yaml) · [SEN6x](https://esphome.io/components/sensor/sen6x/) · [Sensor filters](https://esphome.io/components/sensor/#sensor-filters)

### madrid-proxy (archived)

The Madrid Bluetooth proxy listens for nearby BLE advertisements and relays them to Home Assistant. It uses passive scanning and runs on an `esp32dev` over Wi-Fi. Its `common/` include paths assume the ESPHome root, so place the node YAML there to reactivate it. [Archived node configuration](archive/madrid-proxy.yaml) · [Bluetooth proxy](https://esphome.io/components/bluetooth_proxy/)

## Packages and C++ helpers

- [`common/`](common/) contains the per-device board, API, OTA, and logger declarations along with shared network profiles, status and restart buttons, and time and sun components. [`common/time_controlled_entity/`](common/time_controlled_entity/) provides reusable manual duration, automatic mode, countdown, and next-run entities for pool and irrigation controls. The reusable [`common/debug.yaml`](common/debug.yaml) exposes firmware diagnostics when included. The pool has its own [`pool/debug.yaml`](pool/debug.yaml) for filling and pumping flags.
- [`alarm/`](alarm/) contains the exterior alarm's ADC setup and reusable zone definitions. [`BarrierSensor.h`](BarrierSensor.h) is an earlier implementation retained for reference.
- [`irrigation/`](irrigation/) and [`pool/`](pool/) hold the domain packages. Device YAML supplies pin assignments, entity labels, and schedule settings through substitutions and `!include` variables.
- [`time_control.hpp`](time_control.hpp) parses and formats schedules, maintains timestamp lists, and checks due times. [`irrigation.hpp`](irrigation.hpp) calculates irrigation windows and weather-based schedules. [`pool.hpp`](pool.hpp) calculates pumping schedules from local time, sun times, and mean temperature. The two controllers load their C++ helpers with `esphome.includes`. [Packages](https://esphome.io/components/packages/) · [Substitutions](https://esphome.io/components/substitutions/) · [ESPHome core configuration](https://esphome.io/components/esphome/#includes)

The pool and irrigation packages use `api.services`, and the interior alarm uses `api.actions`. ESPHome merges the packages before validating the API block. If changing the spelling, update the node's included action definitions together because those keys are mutually exclusive. [Native API configuration](https://esphome.io/components/api/#user-defined-actions) · [ESPHome API schema](https://github.com/esphome/esphome/blob/2026.11.1/esphome/components/api/__init__.py)

## Home Assistant inputs and outputs

Register each node with the Home Assistant instance that provides its inputs. In **Settings → Devices & services → ESPHome**, add the discovered node or enter its host and the encryption key from its device base if configured. Enable **Allow the device to perform Home Assistant actions** for the `pool` and `irrigation` nodes so their filling calls can reach each other. [Integration setup](https://www.home-assistant.io/integrations/esphome/#configuration) · [Native API actions](https://esphome.io/components/api/#actions)

Restore the source entities and helpers when moving the nodes to a new Home Assistant installation. The irrigation and pool clocks use Home Assistant time in `Europe/Madrid`. The ID `time_sntp` refers to the shared Home Assistant clock. Missing time or weather data can delay schedule calculation. [Home Assistant sensor imports](https://esphome.io/components/sensor/homeassistant/) · [Home Assistant time](https://esphome.io/components/time/homeassistant/)

Home Assistant [automations](../automations.yaml) call the alarm beep actions and monitor node status. Gate entities such as `button.path_gate`, `button.wicket_door`, and `cover.main_gate` are also used by automations or [scripts](../scripts.yaml). [Pool](../pool.yaml) and [irrigation](../irrigation.yaml) history sensors consume the pump-running binary sensor and manual control switches, so check the registered entity IDs before renaming a node or exposed entity. [Entity naming](https://www.home-assistant.io/integrations/esphome/#entity-naming-and-ids)

## Validate, build, and deploy

Use this directory as the ESPHome configuration root. Restore the ignored `secrets.yaml` and `common/secrets.yaml` files alongside the YAML that references them. The top-level Wi-Fi nodes reference their network credentials directly. Shared packages reference their node-specific `ota_*` passwords and `api_*` encryption keys where configured, `fallback_password` for Wi-Fi, the remote heaters' `*_heater_address` settings, and `latitude` and `longitude` for the pool's sun calculations. ESPHome first loads the secrets file next to the YAML that declares `!secret` and falls back to the device configuration directory if it cannot load that file. [YAML and secrets](https://esphome.io/guides/yaml/#secrets-and-the-secretsyaml-file) · [Secret lookup](https://github.com/esphome/esphome/blob/2026.11.1/esphome/yaml_util.py#L884-L906)

Use ESPHome Device Builder or the CLI version you deploy with. Validate every top-level YAML that consumes a changed shared package or header. From this directory, use these commands to validate and compile the pool node. [ESPHome CLI](https://esphome.io/guides/cli/)

```sh
esphome version
esphome config pool.yaml
esphome compile pool.yaml
```

Once the build passes, use Device Builder's **Install** option or run `esphome run pool.yaml --device OTA` to compile and upload to a reachable node. OTA uses the configured device credentials. Use the serial install option for first provisioning or recovery when the network is unavailable. [OTA updates](https://esphome.io/components/ota/esphome/) · [Safe mode](https://esphome.io/components/safe_mode/)

After the node reconnects, check its Device Builder logs or run `esphome logs pool.yaml`. In Home Assistant, confirm that its expected entities and actions are available and that imported measurements populate. For schedule changes, verify the node's clock and next-run entities. For changes to the filling sequence, check the pump and valve states at start and completion and confirm the completion action reaches the pool node.
