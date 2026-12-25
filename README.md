# Open Ariya

**Your Nissan Ariya knows far more than its app tells you. This repo is the map.**

All 96 battery cells. Every charge the car remembers. Every door, lock and wake, with the reason. The heater's power
draw to the quarter-kilowatt. All of it read straight from the OBD port with a cheap adapter: no NissanConnect, no
cloud, no subscription, no lag.

Not affiliated with or endorsed by Nissan. A hobby project, read-only by design: use it at your own risk.

## By the numbers

| | |
|---|---|
| **35** | modules found answering on the OBD port |
| **11,000+** | diagnostic IDs mapped across them |
| **9** | modules swept end to end: every one of their 65,536 possible IDs read |
| **70** | groups of values decoded, most checked against the dash, another module or a recorded event |
| **47,000+** | saved replies behind the findings, from drives, charges, cold starts and parked nights |

All of it from one car in about six weeks, and every finding comes with its formula and its evidence.

## What you can read

| Area | Highlights |
|---|---|
| **Battery** | State of charge as on the dash, health, energy left, pack voltage and current, **all 96 cell voltages**, highest and lowest cell, pack and coolant temperatures, maximum charge and regeneration power, complete and partial charge counts |
| **Charging** | Plugged in, charging, waiting for the timer; AC voltage, current and power; charger output; the J1772 pilot duty and voltage (what the charge point offers); **the last 10 charges** with start, duration, start and end charge and mean power; the charge timer settings |
| **Driving** | Speed, gear, drive mode, e-Step on or off, motor speed and torque, power-module temperatures, odometer, **GPS position (every 10 s) and compass heading** in degrees from true north, held while stopped |
| **Climate** | **Heater power, compressor power and total climate power**, compressor speed, heat pump valves, set temperature, fan, outside temperature, **all four seat heaters** and the steering wheel heater |
| **Body** | Each door, each window, **sunroof and sunshade position**, hood, locks, **seat belts (all five seats)**, key in the cabin, tire pressures and live tire temperatures |
| **The car's own memory** | A **120-event log of every door, lock and unlock with its cause** (app, fob, hands-free, auto relock), the last 21 wakes and why, power-state history, the last 32 drives and charges, 12 V battery current and the DC/DC converter's state |

Every value with its ID, formula and confidence: `REFERENCE.md`.

## What it looks like

The project's own car in Home Assistant, every value read locally from the OBD port:

**All 96 cells**, each shown against the pack average, with pack balance and health:

![Cell map: each of the 96 cells' millivolts above or below the pack average, by battery module](docs/images/cell-map.png)

**Doors, windows and tires**, with live tire temperatures:

![Doors and windows open or closed, key in the cabin, and the four tire pressures and temperatures](docs/images/doors-windows-tires.png)

**Charging**, live and from the car's own log of its last charges:

![Charge state, the last charge from the car's log (start and end charge, duration, mean power), and live AC charging values](docs/images/charging.png)

**Motor, inverter, climate and heat pump:**

![Gear, drive mode, motor and inverter temperatures, climate settings, and the heat pump's compressor, heater and refrigerant values](docs/images/motor-climate-heat-pump.png)

**12 V battery, DC/DC converter and car status**, with the car's own counters of Ready starts, charge starts and wakes:

![12 V battery voltage and current, DC/DC converter state, car state, and the Ready start, charge start and wake counters](docs/images/12v-car-status.png)

**A charge limiter** the car doesn't have, built with the car's state of charge and a ChargePoint Home Flex:

![Charge limiter set to stop at 90 %, beside the ChargePoint charger's status and amperage limit](docs/images/charge-limiter.png)

## What people could build with it

- **A Home Assistant dashboard that is actually live:** charge level, range estimate, plug state and charging power,
  updated every minute while the car is awake, with no app in between.
- **"The kids left the windows down."** Get a push notification on your phone the moment the car is switched off
  with any window still open, saying which one, and a second one if rain is forecast. No app to open and nothing
  to remember to check: each window reads closed, partly open or fully down, along with every door. (Windows and
  doors are read while the car is in Ready, so the alert uses the last reading before it was switched off.)
- **Vibe-coded apps of your own.** `REFERENCE.md` is written to be handed straight to an AI coding assistant: every
  value has its module, ID, formula and unit in one table. Ask for a battery health app that charts all 96 cells, a
  charging log, a winter energy tracker, a trip log or a dashboard for your phone, and it has everything it needs to
  talk to the car. No reverse engineering required: that part is done.
- **Battery health you can check yourself.** Cell spread, state of health, amp-hours per percent, charge counts.
  Useful for owners tracking ageing, and for anyone **checking a used Ariya before buying it**.
- **A charge limit the car doesn't have.** The Ariya offers no charge limit over OBD, so let the car tell Home
  Assistant its live state of charge and have a smart charger stop at your target: 80 % for daily driving, 100 %
  before a road trip. The ChargePoint Home Flex integration for Home Assistant already exposes **Stop Charging** and
  an amperage limit, so one automation does it: when the car's charge reaches the target, press Stop Charging. Any
  smart charger with an integration works the same way. (Every piece exists and is in use on this car; the
  automation itself hasn't been run yet.)
- **Automations that know where the car is and which way it's pointing.** Live GPS and heading, read locally from the
  car itself: open the garage when the car turns into your street heading home, start the house heating when it's
  pointed homeward and ten minutes out, log arrivals and departures, or check where it was parked, all without
  sharing your location with a cloud.
- **Seat-belt and occupancy logic.** Each seat's belt, buckled or not: know who rode along, alert when a rear
  passenger unbuckles on the move, or count trips with passengers. The driver's belt comes from the BCM; all five
  come from the air bag unit, a safety module: see its note in `REFERENCE.md` first.
- **Charging automations.** Know when the car is plugged in, when a timer is holding the charge, when a charge
  stopped early, and how efficient each charge was (about 93 % wall to pack at Level 2 on this car).
- **Winter energy insight.** See exactly what the cabin heater, the heat pump and the seat heaters cost in kW.
- **A private trip log.** GPS, distance, energy and climate use per drive, stored on your own hardware.
- **"What happened to my car?"** Read the car's own lock, door and wake history with times and causes.
- **Your own display or head-up gauges** fed from the adapter.
- **The groundwork for an OVMS-style module** for the Ariya: local monitoring today, local control in Phase II
  (Roadmap below).

## Connecting is easy

You need an OBD-II adapter and a phone, laptop or small computer. That's it.

- **Any decent ELM327-compatible adapter**, Bluetooth, Wi-Fi or USB. The first week of this project, the module
  search included, was done with an off-the-shelf VEEPEAK ELM327 on a laptop.
- **An always-in adapter** such as the WiCAN Pro if you want it automatic: it stays in the port, polls while the car
  is awake, logs to an SD card and pushes to Home Assistant over Wi-Fi. This project's own car runs that way.
- **Anything else that can send a custom request:** OBDLink, Car Scanner-style apps with custom PIDs, OVMS, or your own
  script.

The car speaks standard UDS diagnostics over CAN (ISO 15765-4, 29-bit, 500 kbps). Asking the battery controller for
the state of charge, on any ELM327:

```
ATSP7            CAN, 29-bit, 500 kbps
ATCP18           first byte of the 29-bit header
ATSHDADBF1       to the battery controller (DB)
ATCRA18DAF1DB    listen for its reply
229002           read ID 9002
→ 62 90 02 0D 8E 0x0D8E = 3470 → 34.70 %
```

Change `DB` to another module and `9002` to another ID from the tables, and you can read anything in this repo. An
ordinary OBD app also gets a few standard values (speed, 12 V) with no setup at all.

Tips: long replies need `ATS0` and flow control, and cheap clones can run out of buffer on them (the first scan here
hit `BUFFER FULL`); single values work everywhere. Tested profiles for other apps and adapters are very welcome.

## Which cars this covers

| Version | Status |
|---|---|
| 2024, Evolve+, front-wheel drive, 91 kWh (87 usable), US | **Confirmed**: every finding here except the E5 table |
| 66 kWh pack | Untested. Same 96 series cell groups, so the cell voltage IDs should carry over; 12 battery modules instead of 16, so fewer module temperatures |
| AWD (e-4ORCE) | **Started**: the rear inverter answers at E5, with rear motor speed, torque, motor and power-module temperatures (2023 Platinum+, 91 kWh, US, [#4](https://github.com/natwilson/open-ariya/issues/4)). The other modules are unconfirmed |
| Other trims (BOSE audio, other options) | Untested. The BOSE amplifier is a separate unit; this car has none |
| 2023 and 2025+ model years, other markets | Untested, apart from the 2023 AWD reads above. Software versions and module part numbers may differ |

**Own one of the untested versions? One short read session in your driveway could confirm dozens of values.**

## Roadmap

**Phase I: decode the car (well under way).** Read everything the car will say over the OBD port and write down
what it means. That is what this repo holds today: 35 modules, 70 groups of values, each with its formula and
evidence. It continues with every version that isn't confirmed yet (AWD, 66 kWh, other years and markets).

**Phase II: local control (just starting).** Let owners control their own car from their own hardware, without the
cloud: start the climate before a cold morning, lock and unlock, and act on charging, from a small local module on
a cheap cellular or home Wi-Fi link, the way OVMS does for the Leaf. What's known so far:

- The car's own remote commands (lock and remote climate from the app both work with the car off) don't cross to the
  OBD bus. Only the gateway's wake frame shows up there. They travel on the car's internal IT CAN network, between the
  telematics unit and the body controller, behind the dash.
- So the next step is **passive captures of IT CAN** while the app sends a command, to see what a lock or a climate
  start looks like on that network. Nothing has been captured yet.

**Phase II needs people who can tap IT CAN on their own Ariya.** If you have CAN tooling and are comfortable
back-probing a connector behind the dash, you can move the project forward more than anyone. Listen only to start
with: several of the car's channels are CAN FD, so measure the bus first and use FD-capable hardware, because a
classic CAN controller on an FD bus can disrupt it. Share decoded findings, not raw logs with identifiers in them
(`CONTRIBUTING.md`, "Never post"). Phase II is about owners controlling their own cars: nothing here targets other
people's cars or Nissan's servers.

## How to help

1. **Confirm known values on your version.** Read a handful of IDs and compare them with your dash.
2. **Run a module search on an untested version,** to see where AWD or the 66 kWh pack differ.
3. **Decode something still missing.** "Still to find" in `REFERENCE.md` has the list.
4. **Port it** to your favourite app or adapter, or package the Home Assistant side.
5. **Phase II: capture IT CAN** on your own car while the app locks it or starts the climate (Roadmap above).
6. **Send a module for bench work.** A TCU, BCM, gateway or VCM from a written-off car, a salvage yard or eBay
   can be studied on the desk for hours. Open an issue to arrange it (`CONTRIBUTING.md`, item 6).

How to read safely, what to send and what never to post: `CONTRIBUTING.md`. Results go in a **Variant report** issue.

## Before you send anything to a car

Read "Rules for reading" in `REFERENCE.md` first. They were learned the hard way: one wrong read on a locked Ariya
sets off its theft alarm.

## Repository

| Path | What |
|---|---|
| `REFERENCE.md` | Every decoded value: module, ID, formula, unit and confidence, plus how the car behaves and how to read it safely |
| `CONTRIBUTING.md` | How to read your own car safely and send results |

## Credits

- [WiCAN](https://github.com/meatpiHQ/wican-fw) by MeatPi, the adapter and firmware this project's car runs on.
- [CanZE](https://github.com/fesch/CanZE), whose Renault Zoe field lists named many IDs: the Ariya shares much of that
  dictionary.
- [OBDb](https://github.com/OBDb)'s Nissan Ariya definitions, an early starting point.
- [OVMS](https://www.openvehicles.com), the model for what a local vehicle module can be.

## License

Copyright (c) 2026 The Open Ariya contributors, licensed under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (`LICENSE`). Use it for anything, commercial
products included, as long as you credit Open Ariya and share any improved version of the reference under the same
licence. Nissan, Ariya and e-4ORCE are trademarks of Nissan; they are used here only to say which car this is about.
