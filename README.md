<p align="center">
  <img src="docs/logo.png" alt="EV Charge Log" width="460">
</p>

# EV Charge Log (EV-Ladebuch) for Home Assistant

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz/docs/faq/custom_repositories)
[![Release](https://img.shields.io/github/v/release/Schmarni/Ha-ev-charge-log)](https://github.com/Schmarni/Ha-ev-charge-log/releases)
[![License](https://img.shields.io/github/license/Schmarni/Ha-ev-charge-log)](LICENSE)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2026.3%2B-18BCF2.svg)](https://www.home-assistant.io/)
[![evcc](https://img.shields.io/badge/evcc-supported-1fb57a.svg)](https://evcc.io/)
[![Blog](https://img.shields.io/badge/Blog-steve--schumann.de-0b7d8c.svg)](https://steve-schumann.de/blog/ev-ladebuch)

Note: This is an early test version – feedback welcome via Issues.

Combines the charging sessions **evcc** records at home with the sessions you charge
**elsewhere** (public chargers, supermarket, work …) and turns them into statistics:
cost, average price per kWh, consumption, and a comparison against a combustion car.

## Features

- Reads all sessions from the evcc REST API (`/api/sessions`): energy, price, odometer, solar share
- Takes the odometer from evcc (`/api/state`) – no car integration needed
- Action `ev_charge_log.add_session` to log public charging (location, kWh, price, date,
  odometer, charge time, waiting time, AC/DC, note); stored in Home Assistant
- Actions to update, delete and list sessions (`list_sessions` returns all sessions + monthly overview)
- 30 sensors, e.g.
  - energy total / at home / public / this month / this year
  - cost total / at home / public / this month / this year
  - average price per kWh (total / home / public)
  - distance, odometer, consumption kWh/100 km
  - cost of a comparable fuel car, savings (total / month / year), cost per 100 km
  - solar share at home, waiting and charging time on public chargers
  - last session (attribute `sessions`: last 25 sessions) and monthly overview (attribute `months`)
- Fuel price either fixed or from any sensor (e.g. Tankerkönig)

Sessions where evcc has no price are costed with the average home price.

## Installation

### HACS
1. HACS → ⋮ → Custom repositories → add this repository as type *Integration*
2. Install **EV Charge Log**, restart Home Assistant

### Manual
Copy `custom_components/ev_charge_log` into your `config/custom_components` folder and restart.

## Setup

Settings → Devices & services → Add integration → **EV Charge Log**

Setup has three steps:

1. **evcc** – URL of evcc (e.g. `http://49686a9f-evcc:7070` for the evcc app, or `http://<ip>:7070`), or switch evcc off to log every session manually.
2. **Vehicle** – name (prefilled from evcc, free to change), which evcc vehicle names belong to this car
   (evcc names can change over time – select all of them), usable battery capacity, WLTP consumption and an
   optional odometer sensor (needed without evcc).
3. **Comparison car** – diesel or petrol, l/100 km, fuel price (fixed or a sensor, e.g. Tankerkönig),
   start of tracking and the CO₂ value used for public charging (g/kWh).

**Start of tracking:** energy and distance must cover the same period.
- *Tracking starts on* empty = the complete evcc history is used. Set a date (e.g. today) if evcc ran long before and
  you don't want to back-fill public charging sessions – everything before is ignored.
- *Odometer at start of tracking* empty = odometer of the first recorded session. For a new car whose complete
  history is in evcc, enter the handover odometer instead.

Several cars? Add the integration once per car and pick the matching evcc vehicle. The form card then shows a vehicle selector.

New in 0.3: CO₂ of the EV and of the comparison car, CO₂ savings, deviation from WLTP, real range on a full battery.

## Ready-made dashboard

The integration ships a dashboard template that finds its own sensors – whatever language or vehicle name you use,
with one tab per car:

1. Settings → Dashboards → **Add dashboard** → choose **EV Charge Log**
2. Done.

If your Home Assistant does not list it, create an empty dashboard, open ⋮ → *Edit* → ⋮ → *Raw configuration editor* and enter:

```yaml
strategy:
  type: custom:ev-charge-log
```

To change the layout, use ⋮ → *Take control* – the dashboard then becomes a normal, editable dashboard.
A single tab can also be added to an existing dashboard as a view strategy:

```yaml
views:
  - strategy:
      type: custom:ev-charge-log
      config_entry_id: <optional, entry of the car>
```

## Form card

The integration ships a dashboard card and loads it automatically – no resource to add:

```yaml
type: custom:ev-charge-log-card
title: Ladevorgang unterwegs   # optional
show_list: true                # optional, list of logged sessions with edit/delete
list_limit: 10                 # optional
default_charge_type: DC        # optional
```

<img src="docs/card.png" width="360" alt="EV Charge Log card">

### Charging timer

Tap **Start charging** when you plug in at a public charger. The start time is stored in Home Assistant,
so the timer keeps running when you close the app or switch devices. **Stop** fills in date and charging
time – just add kWh and cost from the receipt and save. You can also skip **Stop** and press **Save** directly: a running timer is taken over and stopped automatically.

The timer is also available as `binary_sensor.<name>_public_charging_running` (attributes `start`, `location`)
and as actions `ev_charge_log.start_timer`, `stop_timer` (returns start and duration) and `cancel_timer` –
e.g. for a notification after 45 minutes at a fast charger.

## Logging a public charging session via action

```yaml
action: ev_charge_log.add_session
data:
  location: Lidl Pirna
  energy: 23.44
  cost: 10.32
  duration: 25
  waiting_time: 5
  charge_type: DC
```

Without `date` the session is logged *now* and gets the last odometer evcc reported.
Tip: wrap the action in a script with fields – the script's more-info dialog is then a
ready-made input form for your dashboard.
