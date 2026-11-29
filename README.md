# Home Assistant configuration

I'm **MiguelJPen**, and this is my Home Assistant configuration. I'm sharing it in case you find it useful for your own setup.

This repository contains the configuration for a Home Assistant installation that manages energy, climate, security, lighting, and outdoor equipment. [`configuration.yaml`](configuration.yaml) loads the main configuration. The [ESPHome README](esphome/README.md) covers the firmware for the devices that connect to Home Assistant. [Home Assistant documentation](https://www.home-assistant.io/docs/)

## Configuration layout

| File | Role |
| --- | --- |
| [`configuration.yaml`](configuration.yaml) | Enables the default integrations, loads packages and YAML includes, and configures logging, local themes, Google Maps presence, and the open-windows template. |
| [`automations.yaml`](automations.yaml) | Coordinates Home Assistant entities and events across security, energy, lighting, access, and equipment. |
| [`scripts.yaml`](scripts.yaml) and [`scenes.yaml`](scenes.yaml) | Define reusable sequences for presence lighting, arrival, and the awning. The scene list is currently empty. |
| [`customize.yaml`](customize.yaml) | Sets display names for selected pressure and energy sensors. |
| [`blueprints/`](blueprints/) | Provides reusable motion lighting, zone departure notifications, confirmable mobile notifications, and binary-sensor inversion. |
| [`addons_config/omada/config.yaml`](addons_config/omada/config.yaml) | Contains a commented example for the Omada app's environment injector. |

Each package is included explicitly under `homeassistant.packages`. Place related integration settings in their package and keep automation and script changes in their dedicated files. Home Assistant merges package contents into the corresponding integration configuration. [YAML includes](https://www.home-assistant.io/docs/configuration/splitting_configuration/), [configuration packages](https://www.home-assistant.io/docs/configuration/packages/).

| Package | Role |
| --- | --- |
| [`climate.yaml`](climate.yaml) | Combines AEMET conditions and forecasts with local temperature, humidity, and averaged pressure for El Niño and Madrid. |
| [`energy.yaml`](energy.yaml) | Splits signed inverter CT power by direction, meters grid imports, and calculates tariff costs. |
| [`ios.yaml`](ios.yaml) | Defines Companion App actions for gates, lights, and arrival. The matching automation checks the source device against local helpers. |
| [`irrigation.yaml`](irrigation.yaml) | Calculates 48-hour exterior temperature and humidity statistics, and tracks daily runtime of the north and south irrigation switches. |
| [`pool.yaml`](pool.yaml) | Tracks daily pool filling and pump runtime from entity history. |
| [`recorder.yaml`](recorder.yaml) | Uses MariaDB with a six-day history retention setting, a 60-second commit interval, and domain, glob, and entity filters. |
| [`security.yaml`](security.yaml) | Configures the manual alarm panel and randomized timestamp sensors used for simulated presence. |
| [`thermostat.yaml`](thermostat.yaml) | Exposes room temperature readings when the corresponding room is marked occupied and its sensor is available. |

## Installation and restore

The YAML goes in the Home Assistant configuration directory, typically `/config` inside Home Assistant OS. The installation also uses integrations and helpers configured in the UI, entity and device registries, app data, and local credentials. When restoring this installation, start from a Home Assistant backup so the registry identities and configuration entries are available, then review the checkout against the restored YAML. Include the database app in the backup if MariaDB runs as an app, or back up an external MariaDB instance separately. Keep the backup emergency kit with your recovery material. [Configuration directory](https://www.home-assistant.io/docs/configuration/), [backups and restore](https://www.home-assistant.io/common-tasks/general/backups/).

- **Secrets.** Supply `alarm_control_panel_code` and `mariadb_url` in the local `secrets.yaml`. Restore the local Google Maps location-sharing cookie if you use that tracker. ESPHome has its own secret references and setup in the [firmware README](esphome/README.md). [Storing secrets](https://www.home-assistant.io/docs/configuration/secrets/), [Google Maps integration](https://www.home-assistant.io/integrations/google_maps/).
- **Files and mounts.** `homeassistant.allowlist_external_dirs` expects `/config/collected_data` and `/media/securityCameras` to exist inside Home Assistant. Restore the File notifier `notify.collected_energy_data_file`, the camera media mount and Folder watcher entry, and local `themes/` used by the frontend include. [File integration](https://www.home-assistant.io/integrations/file/#notifications), [Folder watcher](https://www.home-assistant.io/integrations/folder_watcher/).
- **Devices and helpers.** Check entity IDs and device targets against the backup before enabling automations on a replacement instance. The YAML references local thermostat and occupancy helpers, tariff and price helpers, camera and inverter integrations, Zigbee2MQTT devices, presence zones, and mobile devices. Telegram text goes through per-chat `notify` entities, while media and interactive messages use `telegram_bot.*` actions. Host power and WireGuard app actions require Supervisor. [Helpers](https://www.home-assistant.io/docs/configuration/helpers/), [Telegram bot](https://www.home-assistant.io/integrations/telegram_bot/), [Supervisor integration](https://www.home-assistant.io/integrations/hassio/).
- **ESPHome.** Reconnect nodes through **Settings → Devices & services** with the matching native API encryption keys where configured. For the pool and irrigation nodes, enable **Allow the device to perform Home Assistant actions** in their integration options so they can call each other's actions through Home Assistant. Check the entity IDs and action names before running the filling sequence. [Home Assistant ESPHome integration](https://www.home-assistant.io/integrations/esphome/#options).

## Energy metering and costs

### Grid import and export

An external current transformer on the house feed is read by the inverter and appears as signed power in `sensor.inverter_external_ct_l1_power`. The inverter supplies watts for that channel, so Home Assistant calculates the corresponding energy totals by integrating power over time.

| Direction | Power template in `energy.yaml` | Cumulative energy entity expected by the configuration |
| --- | --- | --- |
| Grid → home | `sensor.total_power_from_grid_to_home` uses the positive part of the CT reading. | `sensor.total_energy_from_grid_to_home` |
| Home → grid | `sensor.total_power_from_home_to_grid` uses the magnitude of the negative part. | `sensor.total_energy_from_home_to_grid` |

Both power templates report W and mark their output unavailable when the inverter reading is nonnumeric. The kWh totals are defined outside the tracked YAML. Restore the corresponding helpers, or create an **Integral** helper for each power template in **Settings → Devices & services → Helpers**. Set the metric prefix to **kilo** and integration time to **hours**, then verify that the helpers have the entity IDs above. Use the restored helper settings for the integration method and maximum sub-interval when available. [Integral helper](https://www.home-assistant.io/integrations/integration/).

### Hourly, daily, and monthly meters

The utility meters use increments in `sensor.total_energy_from_grid_to_home` to track grid import during each period. The hourly meter resets every hour. The daily and monthly meters each have counters for `valle`, `llana`, and `punta`. The day and month display sensors sum the three counters for their respective periods.

At midnight, **Save daily energy consumption at the end of the day** reads the daily counters' `last_period` attributes and saves their sum in `input_number.yesterday_kwh`, which is exposed as `sensor.yesterday_kwh`. At minute 59, second 50 of each hour, **Send energy data to a local file hourly** records the timestamp, current hour's kWh, tariff, daily kWh, and taxed monthly cost through `notify.collected_energy_data_file`. [Meter definitions](energy.yaml) · [Energy automations](automations.yaml#L502) · [Utility Meter](https://www.home-assistant.io/integrations/utility_meter/)

### Tariffs and costs

**Change energy tariff** watches the `period` attribute of `sensor.pvpc` and sets all four daily and monthly energy and cost selectors. It maps `P3` to `valle`, `P2` to `llana`, and `P1` to `punta`, with `valle` as the selector fallback. The price template uses the matching `input_number.coste_energia_*` value in €/kWh, with `sensor.coste_energia` as its fallback.

`sensor.hourly_energy_cost` multiplies the current hour's imported kWh by the current price. The daily and monthly cost meters use that hourly cost sensor as their source. The monthly cost template sums the monthly tariff buckets. `sensor.monthly_energy_cost_imp` applies the electricity tax and VAT helpers to that sum. When restoring the energy setup, check the price and tax helpers, tariff selectors, and **Tools → Statistics** for the import and export totals used by the Energy dashboard. [Cost templates](energy.yaml) · [Energy sensor requirements](https://www.home-assistant.io/docs/energy/faq/#troubleshooting)

## EV charging

**EV Charging** can turn on `switch.electric_vehicle_plug` when the tariff enters `P3` or the house exports above 1,600 W for five minutes, provided the alarm is disarmed. When the alarm is disarmed, the automation also checks the current tariff and instantaneous export power. Leaving `P3` or arming away turns the plug off. Import above 200 W for ten minutes also turns it off outside `P3`. The grid-outage automation can separately stop charging while the battery is supplying power. [EV automation](automations.yaml#L2923) · [Grid-outage automation](automations.yaml#L340)

## Weather and forecasts

[The climate package](climate.yaml) creates weather entities for El Niño and Madrid by combining local temperature, humidity, and averaged pressure with AEMET condition and wind data. Each pressure template averages the available nonzero local readings for its site.

Separate trigger-based templates call `weather.get_forecasts` for `weather.aemet` and `weather.aemet_madrid`. They store the returned forecasts in sensor attributes used by the template weather entities. Either AEMET source updating can refresh the cache. Daily forecasts also refresh every three hours, and hourly forecasts every hour. On restore, verify both source weather IDs and the cached forecast sensor IDs referenced in `climate.yaml`, since saved registry IDs can differ from the display names. [Weather forecast actions](https://www.home-assistant.io/integrations/weather/#examples)

## Heating and room occupancy

[The thermostat package](thermostat.yaml) publishes filtered room temperatures for the bedrooms, guest room, and corridor. Each sensor becomes available when its occupancy helper is on and its physical sensor has a usable reading. After 24 hours continuously armed away, **Reset room occupation switches** clears the three room flags and enables the corridor flag. The [ESPHome thermostats](esphome/README.md#heater) use the aggregate temperature entities supplied by their Home Assistant instances.

**Radiator with solar surplus** uses the `input_boolean.solar_radiator` enable switch and sustained surplus to turn on the two radiator switches. Sustained battery draw turns both off, and a prolonged armed state disables the feature. A separate vacancy automation turns off the Madrid air conditioners after the Madrid home zone has been empty for just over five minutes. [Occupancy and heating automations](automations.yaml#L2303) · [Madrid vacancy](automations.yaml#L2117)

## Blinds and yard awning

- **Blinds.** While the alarm is disarmed, **Blind control** uses sun azimuth and elevation to adjust selected covers. A morning elevation crossing raises the bathroom and living-room blinds to 20% and 27% respectively when they are below those positions. The hot-season branch closes selected blinds when the exterior temperature exceeds 30 °C and the sun reaches the configured azimuth. Arming can also close blinds when the automatic-close helper is enabled. [Blind automation](automations.yaml#L2210)
- **Yard awning.** **Awning control** uses sun elevation, forecast and house temperature, and precipitation to choose cover positions. Increasing precipitation requests `cover.open_cover` when the position is below 100%. The one-hour precipitation hold reevaluates the position using sun and temperature conditions. The rain triggers and the sun branches that check elapsed time since the last precipitation update all use `sensor.weather_station_precipitation`. The awning scripts issue open, close, and stop commands through the underlying switches. [Awning automation](automations.yaml#L2662) · [Awning scripts](scripts.yaml#L199)

## Alarm and property monitoring

[The security package](security.yaml) defines the manual alarm panel and the arming and trigger delays for home and away modes. The main sensor group is used while armed away, and the exterior sensor group while armed home. For each mode, the first qualifying detection sends a Telegram notification and enables the corresponding second-detection automation. A qualifying second detection requests an alarm trigger and sends another notification.

Alarm state transitions coordinate the sirens, security lights, camera-related switches, and confirmation beeps on the ESPHome alarm node. The pantry leak sensor has its own Telegram alert. After a restore, check the panel and referenced sensors in States and inspect the relevant automation traces. [Alarm automations](automations.yaml#L1) · [ESPHome alarm node](esphome/README.md#alarm) · [Manual alarm panel](https://www.home-assistant.io/integrations/manual/)

## Cameras and recordings

**Send files from security cameras** listens for Folder watcher events with `event_type: closed`, routes recordings by their folder, and sends matching files through Telegram. The branches use video or document actions according to the room and file type. Restore the `/media/securityCameras` mount and Folder watcher configuration together, since the automation matches paths under that mount. A separate availability automation reports cameras that become unavailable. [Camera file automation](automations.yaml#L607) · [Folder watcher](https://www.home-assistant.io/integrations/folder_watcher/)

## Lighting and simulated presence

[The security package](security.yaml) publishes randomized sunrise, sunset, and guest-room timestamps. **House modes** uses those times and the dining, TV, and open-windows modes to coordinate the lights and the [presence scripts](scripts.yaml). Those scripts choose which room light runs next. A separate guest-room automation runs its lighting and bathroom sequence on its own schedule, with the occupancy helper used in its logic.

Open-windows mode is active when the living-room contact is open or `input_boolean.open_windows_mode_manual` is on. **Light control** includes a garage-light timeout and pantry-light shutoff after inactivity. The turtle light follows sunrise and sunset. [House mode logic](automations.yaml#L1554) · [Guest room lighting](automations.yaml#L1460) · [Light control](automations.yaml#L2146) · [Turtle light](automations.yaml#L2331)

## Gates and iOS actions

[The iOS package](ios.yaml) defines Companion App controls for the wicket door, main gate, path gate, garage light, porch light, and arrival sequence. **iOS actions** matches the action ID on `ios.action_fired` and checks the sending device against the configured input-text helpers.

The arrival script presses the path-gate button, waits five seconds, and toggles the main gate. During its after-dark window it also lights the garage and porch for two minutes and thirty seconds. Restore the sending-device helpers and check the gate entity IDs against the ESPHome integration when setting up a replacement phone or instance. [iOS automation](automations.yaml#L2568) · [Arrival script](scripts.yaml#L157) · [iOS integration](https://www.home-assistant.io/integrations/ios/)

## Irrigation

[The irrigation package](irrigation.yaml) calculates 48-hour exterior temperature and humidity statistics, including mean temperature and both mean and minimum humidity. The ESPHome irrigation controller uses those statistics and the `last_period` attribute of `sensor.precipitation` to inform scheduling. Its local firmware handles the physical valves. Home Assistant tracks the time `switch.north_manual` and `switch.south_manual` have been on since midnight. Those History Stats sensors depend on Recorder history for both source switches. [Irrigation controller](esphome/README.md#irrigation) · [History Stats](https://www.home-assistant.io/integrations/history_stats/)

## Pool

[The pool package](pool.yaml) uses History Stats to report daily time spent filling and circulating water. Its sources are `switch.pool_filling_manual` and `binary_sensor.pool_pump_running`. **Notify if the pool has been filling for too long** sends a Telegram alert after the filling switch stays on for 40 minutes.

Home Assistant relays the ESPHome actions between the pool and irrigation controllers. The pump and valve sequence runs in the firmware. If the handoff fails, verify that both devices are connected and allowed to perform Home Assistant actions, then check the filling switch and pump-running sensor. [Pool filling automation](automations.yaml#L2095) · [Firmware filling sequence](esphome/README.md#pool-filling)

## Zigbee switches and pairing

**Zigbee wireless switch actions** translates selected Zigbee2MQTT MQTT messages into local helper, switch, and button actions. **Control Zigbee joining time** starts `timer.zigbee_permit_join` when joining is enabled, cancels it when joining is switched off, and turns off permit-join when the timer expires.

**Recover Zigbee switches that must always be on** watches the `switch.zigbee_always_on_switches` group. Each member's state change starts its own recovery run. If a switch stays off, the automation tries to turn it back on after 10 seconds, then retries at one and three minutes while it remains off. A member that stays unavailable or unknown for two minutes gets its own Telegram alert. A run stops when that member changes state or leaves the group. Check the MQTT topics, the bridge permit-join entity, and group membership when migrating the coordinator or renaming devices. [Zigbee automations](automations.yaml#L1913) · [Switch recovery](automations.yaml#L2495)

## Connectivity and power outages

Availability monitoring covers remote routers, remote Home Assistant connections, Zigbee2MQTT bridges, ESPHome status entities, and cameras. A sustained loss of pool or irrigation node connectivity can trigger a host reboot when the router is down or both nodes are offline. When the local router is online and a remote router remains unreachable, the WireGuard automation can restart the client app and retry. [Network recovery](automations.yaml#L936) · [Availability notifications](automations.yaml#L1957)

**Notify home and grid electricity status** distinguishes low grid voltage from several local devices becoming unavailable together. The grid branch reports battery charge and can stop EV charging while it waits for grid voltage to recover. The suspected house outage branch checks inverter load voltage and waits for local devices to return. If the wait times out, it attempts to disarm the alarm and shut down the host. The reboot, shutdown, and WireGuard restart actions require Supervisor. [Power outage logic](automations.yaml#L340) · [Supervisor integration](https://www.home-assistant.io/integrations/hassio/)

## Telegram reminders and balance tracking

**Send payment reminders** checks due dates and payment flags before sending text and inline buttons. **Change variable values with telegram events** handles the button callbacks and updates the matching flags. **Money control** handles the configured commands for viewing the balance and adding or subtracting amounts from its Home Assistant number helper. Restore the bot's allowed chats, notification targets, and input helpers together so the reminder and callback paths resolve to the correct destinations. [Payment reminders and callbacks](automations.yaml#L1035) · [Balance automation](automations.yaml#L1819) · [Telegram bot](https://www.home-assistant.io/integrations/telegram_bot/)

## History and Recorder

[Recorder](recorder.yaml) uses the MariaDB URL in `mariadb_url`, a six-day history retention setting, and a 60-second commit interval. Its domain, glob, and explicit entity filters cover the switches and sensor histories used by the irrigation and pool runtime totals, along with inverter, weather, air-quality, and selected energy readings. Recorder explicitly includes the CT import and export totals and `sensor.calculated_energy_from_home_to_grid`. Confirm the active export ID in the Energy dashboard after restoring.

When troubleshooting missing history, check the source entity against both Recorder's include and exclude rules. For energy sensor changes, also check the unit, device class, state class, and any issues in **Tools → Statistics**. [Recorder filters](https://www.home-assistant.io/integrations/recorder/#configure-filter) · [Grid energy setup](https://www.home-assistant.io/docs/energy/electricity-grid/)

## Editing and validation

1. Edit the relevant package, automation, or script. Preserve automation IDs for UI editing and traces, and keep script keys stable when other YAML calls `script.<key>`. The UI can save changes to the same automation and script files, so check the diff after editing from either place. [Automations in YAML](https://www.home-assistant.io/docs/automation/yaml/), [scripts](https://www.home-assistant.io/integrations/script/).
2. Run **Settings → Tools → YAML → Check configuration**, or run the command below from the Home Assistant OS CLI. If validation reports that an allowlisted path is missing, restore its directory or mount inside Home Assistant and run the check again. [Configuration check](https://www.home-assistant.io/common-tasks/os/#configuration-check).

   ```sh
   ha core check
   ```

3. Once the check passes, use the relevant reload in the **YAML** tab or **Settings → System → Quick reload** for supported changes. Restart Home Assistant when the integration requires it. A Core restart interrupts active scripts and automations. [Reloading and restarting](https://www.home-assistant.io/common-tasks/general/restarting/).
4. Verify the affected entity states, templates, or events in **Tools**, and check the automation trace after an appropriate trigger. **Run actions** skips the trigger and top-level conditions, so use a real trigger when validating trigger-dependent branches. Check **Statistics** after changes to energy entities or Recorder. [Tools](https://www.home-assistant.io/docs/tools/dev-tools/), [testing automations](https://www.home-assistant.io/docs/automation/testing/).
