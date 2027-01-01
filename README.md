# SolarEdge PV + SolarEdge Home EV Charger (KEBA P30), fully local in Home Assistant

Solar-surplus EV charging with a **SolarEdge Home EV Charger** (`SE-EVK22C00-01`, a rebranded
KEBA KeContact P30 x-series) and a **SolarEdge inverter with DC-coupled battery**, without the
SolarEdge cloud.

> **Check your charger model first.** This guide is for the KEBA-based charger: it has a web
> interface with an OCPP page, and its UDP `report 1` shows a `Product` starting with `KC-P30`.
> The newer *SolarEdge ONE EV Charger* (`Product` `ONE_EV`, firmware 04.00.xx) is different
> hardware without a web interface, so step 6 is not possible on it
> ([details](https://github.com/mousehome-net/keba_one_ev/issues/12)).

| Role | Component | Link |
| --- | --- | --- |
| Inverter, meter, battery (read) | SolarEdge Modbus, official HA integration, Modbus TCP | HA core |
| Charger measurements (read) | `keba_one_ev`, local UDP | [mousehome-net/keba_one_ev](https://github.com/mousehome-net/keba_one_ev) |
| Charger control (start/stop, current) | Local OCPP 1.6 server in HA | [lbbrhzn/ocpp](https://github.com/lbbrhzn/ocpp) |
| Charging logic | evcc, as a Home Assistant app, **no sponsor token** | [evcc.io](https://evcc.io) |
| Helper sensors | One HA package (this repo) | [`solaredge_keba.yaml`](homeassistant/packages/solaredge_keba.yaml) |
| Dashboard (optional) | Native cards + power-flow-card-plus | [`energy.yaml`](homeassistant/dashboards/energy.yaml) |
| Wall tablet dashboard (optional) | Kiosk, Helios 3D flow, SolarEdge-style chart, effective price, daily totals, evcc control | [`tablet.yaml`](homeassistant/dashboards/tablet.yaml) |

```
 SolarEdge Home EV     --OCPP 1.6 :9000--> [ OCPP server        ]
 (KEBA P30 x-series)   --UDP 7090-------> [ keba_one_ev        ]  Home Assistant  <--entities-->  evcc
 SE10K inverter        --Modbus TCP-----> [ SolarEdge Modbus   ]  + package                       (surplus logic)
 (meter + battery)
```

Result on the reference installation: the car charges on solar surplus with adjustable
thresholds, the home battery is never drained into the car, everything works without Internet.
The charger leaves the SolarEdge cloud: to keep it visible in the SolarEdge app, add the
[ha-solaredge-ocpp-client](https://github.com/nfaa183/ha-solaredge-ocpp-client) app (an OCPP 1.6J
client that reports the charger to SolarEdge from the Home Assistant data).

> Personal setup, shared as-is, tested in November and December 2026. Not affiliated with
> SolarEdge, KEBA, evcc or Home Assistant. Each step below ends with a check: do not go further
> until it passes.

## Reference installation

| Item | Version |
| --- | --- |
| Inverter | SolarEdge SE10K (SetApp), three-phase |
| Battery | 2 x SolarEdge 48 V, 4.6 kWh each (9.2 kWh), DC-coupled |
| Charger | SolarEdge Home EV Charger 22 kW, 6 m Type 2 cable (`SE-EVK22C00-01`) = KEBA KC-P30 x-series, firmware 2.1.1, three-phase |
| Home Assistant | HAOS 2026.12.0 |
| keba_one_ev | v1.9.0 |
| OCPP integration | v0.13.0 |
| evcc | 0.320.0 (Home Assistant app) |
| power-flow-card-plus | v0.6.1 |
| Tablet dashboard only | Helios v2026.9.6, Helios Forecast v2026.9.6, apexcharts-card v3.2.0, card-mod v4.2.1, kiosk-mode v16.1.0, ha-evcc 2026.12.2 |

Since HA 2026.11, HACS is built in as **Settings -> Marketplace**. "Marketplace" below means that.

## Step 1. Inverter: Modbus TCP

1. Enable Modbus TCP on the inverter with SetApp (inverter Wi-Fi, then *Site Communication*).
2. In HA, add the **SolarEdge Modbus** integration with the inverter IP and the Modbus port.
3. Use **one** Modbus client only on the inverter (do not run a second Modbus integration).

**Check:** the inverter, meter and battery devices show live values: inverter DC power,
meter power, battery DC power, battery state of energy.

## Step 2. Charger measurements: keba_one_ev

1. Inside the charger, set **DIP switch 1.3 to ON** (enables the local UDP interface, port 7090).
2. Marketplace -> `keba_one_ev` -> install, then add the integration with the charger IP.

**Check:** with a car plugged in, *Vehicle Connected* is `on` and *Charging Power* follows the
car's charging power.

keba_one_ev v1.9.0 only offers the current setpoint as a control. Start/stop and the energy target
were removed in v1.7.0 because the SolarEdge ONE ignores them; v1.10.0-beta.1 brings them back for
`KC-P30` chargers. On this charger, UDP `ena 0` does stop the charge, but the Tesla used for the
test did not resume after `ena 1`. That is why step 6 uses OCPP for control.

## Step 3. Rename the source entities

The package uses fixed entity ids. Default ids depend on device names and on the HA language
(`sensor.meter_1_power` in English, `sensor.meter_1_puissance` in French...), so rename these
entities once: open the entity, gear icon, field *Entity ID*.

| Source (integration, device, entity name) | New entity id | Example of default id |
| --- | --- | --- |
| SolarEdge Modbus, inverter, *DC power* | `sensor.solaredge_inverter_dc_power` | `sensor.solaredge_se10k_dc_power` |
| SolarEdge Modbus, battery, *DC power* | `sensor.solaredge_battery_dc_power` | `sensor.battery_1_dc_power` |
| SolarEdge Modbus, battery, *State of energy* | `sensor.solaredge_battery_soe` | `sensor.battery_1_state_of_energy` |
| SolarEdge Modbus, meter, *Power* | `sensor.solaredge_meter_power` | `sensor.meter_1_power` |
| keba_one_ev, *Charging* | `binary_sensor.keba_charging` | `binary_sensor.se_one_ev_charger_<ip>_charging` |
| keba_one_ev, *Vehicle Connected* | `binary_sensor.keba_vehicle_connected` | `binary_sensor.se_one_ev_charger_<ip>_vehicle_connected` |
| keba_one_ev, *Charging Power* | `sensor.keba_charging_power` | `sensor.se_one_ev_charger_<ip>_charging_power` |
| keba_one_ev, *Charging State* | `sensor.keba_charging_state` | `sensor.se_one_ev_charger_<ip>_charging_state` |
| keba_one_ev, *Session Energy* | `sensor.keba_session_energy` | `sensor.se_one_ev_charger_<ip>_session_energy` |
| keba_one_ev, *Total Energy* | `sensor.keba_total_energy` | `sensor.se_one_ev_charger_<ip>_total_energy` |
| keba_one_ev, *Current L1 / L2 / L3* | `sensor.keba_current_l1` / `_l2` / `_l3` | `sensor.se_one_ev_charger_<ip>_current_l1` |

Renaming keeps the history. Anything already using the old ids (dashboards, automations) must
be updated.

## Step 4. Helper sensors: the package

1. Copy [`homeassistant/packages/solaredge_keba.yaml`](homeassistant/packages/solaredge_keba.yaml)
   to `/config/packages/` (File editor or Studio Code Server app).
2. In `configuration.yaml`, add (or merge into an existing `homeassistant:` block):
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. Developer tools -> YAML -> *Check configuration*, then restart Home Assistant.

It creates:

| Entity | Meaning |
| --- | --- |
| `sensor.pv_power` | PV production = inverter DC power + battery DC power, floor 0 |
| `sensor.grid_power` | Grid power, + import / - export |
| `sensor.battery_power` | Battery power, + discharge / - charge |
| `sensor.battery_charge_power`, `sensor.battery_discharge_power` | Battery power split in two |
| `sensor.house_power` | House consumption (car included) = PV + grid + battery |
| `sensor.house_power_without_charger`, `sensor.house_energy_without_charger` | House consumption minus the charger, power and kWh (tablet dashboard) |
| `sensor.self_supplied_power` | Consumption covered by PV and battery (tablet dashboard) |
| `sensor.charger_status_evcc` | `A` no car, `B` car connected, `C` charging |
| `sensor.pv_energy`, `sensor.battery_energy_charged`, `sensor.battery_energy_discharged` | kWh counters rebuilt from power |
| `input_boolean.tablet_kiosk` | Kiosk mode of the tablet dashboard (step 9) |
| `input_number.battery_stock_cost` + automation *Battery stock cost (update)* | Average cost of the energy stored in the battery (step 9) |
| `sensor.effective_price`, `sensor.spending` | Effective price (CHF/kWh) and spending (CHF/h) of the energy used by the house (step 9, needs the evcc tariffs of ha-evcc) |

**Check:**
- At night: `pv_power` = 0, and `house_power` = `grid_power` + `battery_power`.
- Car plugged in and not charging: `charger_status_evcc` = `B`.
- Every template of the package was rendered against the live entities of the reference
  installation and gave the same values as the sensors running there.

## Step 5. Energy dashboard

Settings -> Dashboards -> Energy:

| Field | Entity |
| --- | --- |
| Grid consumption / Return to grid | Meter *Energy imported* / *Energy exported* (SolarEdge Modbus) |
| Grid power | `sensor.grid_power` |
| Solar production | `sensor.pv_energy`, power `sensor.pv_power` |
| Battery: energy going in / out | `sensor.battery_energy_charged` / `sensor.battery_energy_discharged` |
| Battery power / state of charge | `sensor.battery_power` / `sensor.solaredge_battery_soe` |
| Individual devices | `sensor.keba_total_energy` named *Charger*, power `sensor.keba_charging_power`; `sensor.house_energy_without_charger` named *Rest of house* (optional, used by the tablet Sankey) |

**Check:** the next day, compare with the SolarEdge app (day view). On the reference
installation: production 14.0 / 14.00 kWh, grid import 58.5 / 58.82 kWh, export 167 / 168 Wh.

## Step 6. Charger control: local OCPP server

1. Marketplace -> **Open Charge Point Protocol (OCPP)** (lbbrhzn / drc38) -> install.
2. Add the integration: host `0.0.0.0`, port `9000`, secure connection off.
3. Charger web interface, OCPP page. **Write down the current SolarEdge values first** (rollback):

   | Field | Value |
   | --- | --- |
   | OCPP Communication Type | OCPP 1.6 JSON |
   | Central System Address | IP address of Home Assistant |
   | Central System Port | 9000 |
   | Central System Path | empty |
   | Secure Central System Connection | OFF |
   | Central System Authentication Method | BasicAuthentication, unchanged (keeps the SolarEdge key) |
   | Chargepoint Identity, Predefined Token | unchanged |

4. Restart the charger (allow several minutes). HA discovers it; configure it with:

   | Option | Value |
   | --- | --- |
   | Charge point identity | `charger` (entity prefix used by evcc and the dashboard) |
   | Maximum charging current | rating of your charger |
   | Charging sample interval | 10 |
   | Automatic detection of OCPP Measurands | on |
   | Force Smart Charging feature profile | **on** |
   | Send the station charging limit as an absolute schedule | **on** |

**Check:**
- Set `number.charger_maximum_current` to 10 A: *Current Offered* goes to 10 A within a minute.
  Without the "absolute schedule" option the charger answers `ChargePointMaxProfile: Rejected`.
- Start a new session (unplug / replug), then turn `switch.charger_charge_control` off: charging
  stops; back on: it restarts.

Pitfalls:
- *Charge Control* cannot stop a session that started before the charger connected to the
  server: the switch flips back to on. Unplug and replug once.
- Changing an option reloads the integration; the charger reconnects by itself after about 30 s.
- *Availability* may show off without blocking charging.
- With `ws://` the charger sends its BasicAuth credentials unencrypted on the LAN.

## Step 7. evcc

1. Settings -> Apps -> Install app -> menu -> Repositories: add
   `https://github.com/evcc-io/hassio-addon`, install **evcc** (not nightly), enable Watchdog
   and *Show in sidebar*, set `sqlite_file: /data/evcc.db`, start.
2. Configure the devices, either:
   - in the evcc web UI: manufacturer **Home Assistant**, instance `http://supervisor/core`
     (no login needed when evcc runs as an HA app), with the entities of
     [`evcc/evcc.yaml`](evcc/evcc.yaml); or
   - with that file (see its header).
3. Settings used on the reference installation (evcc web UI):

   | Setting | Value | Why |
   | --- | --- | --- |
   | Mode | Smart (solar) | Charge on surplus |
   | Phases | 3-phase | No 1P/3P switching without the SolarEdge cloud |
   | Min / max current | 6 A / 16 A | Max limited by the grid connection |
   | Solar share | 100 % in winter, 40 to 50 % mid-season | 100 % = start only if the surplus covers about 4.1 kW |
   | Battery: surplus priority | 0 % (car first) | The battery is topped up from the grid off-peak by a SolarEdge schedule in winter |
   | Battery: buffer for charging | 100 % (never) | The home battery never charges the car |

**Check:** on the evcc home page, grid, PV and battery power match the HA Energy dashboard,
and the charger shows the car as connected. With enough surplus in Smart mode, charging starts by
itself after about 1 minute and stops about 3 minutes after the surplus disappears.

## Step 8. Dashboard (optional)

1. Marketplace -> **power-flow-card-plus** -> install.
2. Settings -> Dashboards -> add dashboard -> open it -> edit -> menu -> *Raw configuration editor*
   -> paste [`homeassistant/dashboards/energy.yaml`](homeassistant/dashboards/energy.yaml).

## Step 9. Wall tablet dashboard (optional)

One screen without scrolling for a tablet in landscape (tuned for 1280 x 800 CSS pixels):
live 3D flow of the house (Helios), today's energy as a Sankey diagram plus daily totals, a 12 h chart in the style of the
SolarEdge app with the **spending in CHF/h** and the battery state of charge, and the charger
controlled through evcc.

<img width="1597" height="718" alt="Wall tablet dashboard: live 3D flow (Helios), today's Sankey and daily totals, 12 h chart with spending and battery SOC, evcc charger control" src="https://github.com/user-attachments/assets/1264ae36-e586-4b0c-938a-b40fe62e5ca3" />

```
 [ Right now (Helios)  ][ Date                    ][ Power, last 12 h    ]
 [                     ][ Sankey (today)          ][ consumption,        ]
 [ Charging mode       ][ PV forecast | Eff. price][ production,         ]
 [ 6 charger tiles     ][ Daily totals (kWh) x 6  ][ from PV and battery ]
 [                     ][                         ][ + CHF/h, battery SOC]
```

1. Marketplace -> install **Helios** (ReikanYsora/Helios), **Helios Forecast**
   (ReikanYsora/Helios-Forecast), **apexcharts-card**, **card-mod**, **kiosk-mode** and **evcc Solar
   Charging** (marq24/ha-evcc). Add the ha-evcc integration: host `http://127.0.0.1:7070` when
   evcc runs as an HA app (host network), websocket on.
   The setup form must be submitted with **every field**, including the two "extended ...
   interval" fields, otherwise it fails with an error 500.
2. ha-evcc entity ids contain the evcc loadpoint title. The dashboard assumes a loadpoint called
   "Charger" (`select.evcc_charger_mode`...). Adapt the ids if yours differs.
3. Energy dashboard: add the *Rest of house* device (step 5), otherwise the Sankey shows
   "Untracked consumption" for the house. Grid source: set *Use an entity with current price* to
   `sensor.evcc_tariff_grid` (import) and `sensor.evcc_tariff_feed_in` (export). The Helios card
   reads its sources from the Energy settings.
4. Optional entity settings, for nicer tiles: `binary_sensor.evcc_charger_connected` -> *Show as*
   **Plug** ("Plugged in" instead of "On"); `sensor.evcc_charger_charge_duration` -> unit **h**;
   display precision **1 decimal** on the six energy counters of the daily totals.
5. Add the **Helios Forecast** integration for the PV forecast tile
   (`sensor.helios_forecast_energy_day_1`, today). Enter **one line per roof plane** (tilt,
   azimuth with 180 = south, kWp; tick *add another* to add the next plane), the inverter AC limit,
   your PV energy counter (`sensor.pv_energy`, used to learn) and optionally the battery (capacity,
   `sensor.solaredge_battery_soe`, charge / discharge limits). The plane data is in the installer's
   3D model: SolarEdge monitoring -> site -> Digital Twin; the API behind it
   (`/services/layout/physical/site/<id>`, then the JSON model it links to,
   `moduleGroupDetails`) gives azimuth and tilt **in radians** and the optimizers of each group.
   Reference installation: 217 deg / 9 deg / 4.68 kWp, 217 deg / 17 deg / 2.34 kWp,
   37 deg / 17 deg / 3.90 kWp (28 x 390 W). Or use Forecast.Solar (`sensor.energy_production_today`),
   or remove that tile.
6. In the package, set the usable battery capacity in the *Battery stock cost* automation
   (9.2 kWh on the reference installation). Optionally set `input_number.battery_stock_cost` once
   by hand (for instance to your grid tariff if the battery was just charged from the grid);
   otherwise it becomes right after the first full charge.
7. Add a dashboard, raw configuration editor, paste
   [`homeassistant/dashboards/tablet.yaml`](homeassistant/dashboards/tablet.yaml). Adapt the meter
   energy ids of the daily totals and the axis bounds (see the comments in the file).
8. On the tablet (Home Assistant Companion app): Profile -> *Dashboard* -> this dashboard
   (per device). App settings -> *Keep screen on*. Android: screen lock *None*, developer option
   *Stay awake* (screen on while charging), battery protection 80 %, HA app battery *Unrestricted*.

How it works:
- **Layout:** one section spanning 3 columns = a 36-column grid. Cards have a fixed size and CSS
  grid auto-placement fills the gaps in card order, so the order of the cards in the file matters.
  The Sankey card has a fixed height (4 rows); in vertical layout it keeps an empty band at the
  bottom, hence the horizontal layout.
- **12 h chart:** overlapping areas (not stacked) like the SolarEdge app: consumption (car
  included), production, and the part of the consumption covered by PV and battery, plus the
  spending in CHF/h (numerator of the effective price, negative when selling the solar surplus) and
  the battery state of charge (dashed, hidden axis). 15-min averages, `monotoneCubic` curves (no
  overshoot). All axes have the same min/max ratio (-5 / 15 kW, -2 / 6 CHF/h, -33.33 / 100 %), so
  the zeros are on the same line one quarter from the bottom; the band below zero only serves
  negative spending. A dynamic scale would move the zero. With `energy_date_selection:
  {today: graph_span}` (apexcharts-card 3.1 or later) the chart shows the last 12 h when the date
  selector is on today, and the selected day otherwise. `fill: {type: solid}` is needed, otherwise the areas are not filled.
- **Effective price:** solar costs 0, grid import costs the grid tariff, the battery costs what
  its content cost, and export earns the feed-in tariff:
  `(grid import not going into the battery x grid tariff + battery discharge x stock cost
  - export x feed-in tariff) / (house + solar export)`, with solar export = min(export,
  max(PV - house, 0)). Selling the solar surplus brings the price down to minus the feed-in
  tariff at most; energy the battery pushes to the grid is credited at the feed-in tariff but is
  not added to the denominator, so it shows as a loss. The **stock cost** is a weighted average
  updated every minute while charging (solar surplus = 0, grid share = min(grid import, charge
  power) at the grid tariff), unchanged while discharging, reset to 0 at SOC <= 1 %. This
  handles several charge / discharge cycles a day.
  Why not `sensor.evcc_tariff_price_home`: evcc values self-consumed solar at the feed-in tariff
  (so it never goes below it) and it dropped at night when the empty battery reported small
  discharges. Round-trip battery losses (about 10 %) are ignored.
- **Helios card:** live 3D view of the house with animated flows between solar, grid, battery,
  house and devices, from the Energy settings. It replaces the classic power flow card
  (`power-flow-card-plus`, still used by the step 8 dashboard). `camera-locked` keeps the view
  fixed on a wall tablet, `auto-hide-ui` hides its controls after `no-ui-delay` seconds. The basemap
  around the house needs Internet access. Devices of the Energy settings (the charger) are only
  drawn once assigned to a monitoring group (`monitoring-groups`, keyed by their energy sensor).
  Its cost chip is turned off (`show-cost: false`): it only multiplies the live grid import by the
  tariff, so it shows about 0 while the battery supplies the house, unlike `sensor.spending`.
- **PV forecast:** Forecast.Solar assumes a flat horizon, so it ignores the shade of surrounding
  hills or mountains. Helios Forecast learns from the real production and should correct for
  it over time (its *Forecast reliability* sensor shows how far it got).
- **Effective price tile:** the tile next to the forecast shows `sensor.effective_price`.
- **Daily totals:** native `statistic` cards (change over the calendar day) in a 3-column grid
  card; they follow the date selector like the Sankey. card-mod lowers the font (the selectors
  need the `ha-card` prefix; reload the page after installing card-mod).
- **Kiosk toggle:** kiosk mode is on only while `input_boolean.tablet_kiosk` is on. Switch it off
  from a phone to reach the app settings on the tablet; the tablet can use a read-only user.
  `entity_settings` does nothing in kiosk-mode v16, hence the JavaScript template.

**Check:** the whole dashboard fits on the tablet screen without scrolling; changing the charging
mode on the tablet changes it in evcc; at night from the grid only, the effective price equals
the grid tariff.
After editing the dashboard, if the tablet still shows the old version: Android settings ->
Apps -> Home Assistant -> *Force stop*, then Storage -> *Clear cache*.

## Known issues and limits

- **Battery energy counters over Modbus are not reliable.** On the reference installation they
  did not move for a whole day (0 kWh instead of about 2 kWh charge and 2 kWh discharge). The
  SolarEdge 48 V battery is known for counters that are not always increasing. The battery
  **power** is reliable, so the package rebuilds both counters from it.
- **Occasional wrong Modbus readings**: one battery power sample multiplied by 10 was seen.
  Negligible on the counters so far. The Modbus values are not read at the same instant, so
  ratios computed from several of them (effective price) have short spikes; the 15-min averages
  of the chart smooth them out.
- **The SolarEdge battery sometimes pushes energy to the grid**: on the reference installation,
  bursts of 0.5 to 1 kW to the grid while discharging in the evening (control oscillation).
- **Three-phase only**: charging cannot go below 6 A x 3 x 230 V, about 4.1 kW.
- **evcc only reads the SolarEdge battery.** If a car charges while the battery discharges, the
  inverter feeds the car from the battery (for instance in *Fast* mode in the evening).
- **No vehicle identification**: the charger sends its predefined token, or the random tag
  generated by the OCPP integration for remote starts. Use the car maker's app for per-car stats.
- **The charger leaves the SolarEdge cloud**: without
  [ha-solaredge-ocpp-client](https://github.com/nfaa183/ha-solaredge-ocpp-client) it disappears from
  the SolarEdge app. With it, the charger shows again, but commands from SolarEdge still do not
  reach it (the app speaks to SolarEdge in its place).

## Rollback to SolarEdge

Charger OCPP page: address `csms.solaredge.com`, port 443, path `gw`, Secure ON,
BasicAuthentication, OCPP 1.6 JSON. Identity and key are still stored in the charger if you left
them untouched; it reconnects by itself.

## License

MIT
