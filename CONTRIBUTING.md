# Contributing

Thank you for helping map the Ariya. Nearly every finding in this repo comes from one car (2024, Evolve+, front-wheel
drive, 91 kWh, US), so a read from any other version is valuable, even a short one.

## Before you start

Follow "Rules for reading" in `REFERENCE.md` for every read: read-only requests, body modules only in Ready, nothing
to a locked car, no data reads on the safety modules, trouble codes checked before and after. "Talking to the car"
in the same file has the addressing and the ID maps used below.

## What to contribute

### 1. Confirm known values on your version

Pick a few rows from `REFERENCE.md` and read them with the car in Ready, parked. Compare each
with the dash where you can (state of charge, odometer, outside temperature, gear, tire pressures). Report a match as
well as a miss: "DB 9002 matches the dash on a 66 kWh AWD" is a useful result.

### 2. Module search on an untested version

Which modules answer, and where their ID maps differ, is the quickest way to find what changes between versions.

- **11-bit modules:** ask each address from 700 to 7FF for its identification (`22 F190`), in Ready, and note which
  ones reply. Compare the list with "Modules that answer" in `REFERENCE.md`.
- **ID maps:** read `DFDF` and each `DFxx` it lists, and compare them with ours to find new or missing IDs without a
  full sweep.

On AWD, the rear inverter answers at E5. In its block `724C`–`7264`, `7250`, `7252`, `7253` and `7259` are still open, as are any rear motor values on DA. So are
the values of the 12 V lithium sub battery at 0B, on cars with ProPILOT Assist 2.0.

### 3. Decode something new

"Still to find" in `REFERENCE.md` lists what is still missing. The method that has worked here:

1. Read the candidate block two or three times with nothing changing, to see which values wobble by themselves.
2. Change **one** thing (open the hood, switch a seat heater on), read again, change it back, read again.
3. Check the candidate against a reference read at the same moment, ideally the dash.
4. Look the ID up in the Renault Zoe Ph2 field lists from [CanZE](https://github.com/fesch/CanZE): the Ariya shares
   much of that dictionary, and a Zoe name has often been the key.

Say how sure you are with the confidence words defined in `REFERENCE.md` (strong, medium, lead).

### 4. Other adapters and software

The IDs are standard UDS requests and don't depend on any one adapter. Profiles or configs for other tools are welcome in
their own folder, with a short README saying what was tested and on which car.

### 5. Phase II: IT CAN captures for local control

Phase II (the Roadmap in `README.md`) is local control: climate, lock and unlock, and charging from the owner's own
hardware. The car's own remote commands don't reach the OBD bus; they travel on its internal IT CAN network behind
the dash. Nobody has captured that traffic yet, so a first capture from any Ariya is the most valuable thing you can
send.

- **Your own car only.** Phase II is about owners controlling their own cars. Nothing here targets other people's
  cars or Nissan's servers.
- **Listen only.** Capture passively; don't send anything onto IT CAN. Sending can come later, as a separate,
  documented step.
- **Measure before you connect.** Several of the car's channels are CAN FD. Check the bus first and use FD-capable
  hardware if needed: a classic CAN controller on an FD bus can disrupt it.
- **Back-probe, don't cut.** Connect without cutting or splicing factory wiring, and stay well clear of orange
  high-voltage cables.
- **Mark every event.** Note the time of each thing you do (app lock, app unlock, app climate start and stop, a fob
  lock for comparison) so it can be matched to the capture. A quiet baseline with nothing happening helps just as much.

What to send: your hardware and how it was connected, the bus speed and whether it is CAN FD, the list of event
times, and the frame IDs that change at each event. Share decoded findings and short excerpts, not whole logs: raw
captures can carry the VIN and other identifiers (see "Never post").

### 6. Donate or lend a module for bench work

Some of the work is far easier on a bench than in a car: a module on the desk can be powered, probed and read for
hours without draining a 12 V battery or setting off an alarm. Modules from written-off Ariyas, salvage yards or eBay
are very welcome, as a donation or a loan.

- **Most wanted:** the telematics unit (TCU), the BCM, the gateway, and the VCM. The head unit, the climate computer
  and the Intelligent Key unit help too. Any model year, any version; a matching connector pigtail is a bonus.
- **Don't send** high-voltage parts (battery modules, the inverter, the charger), air bag modules or anything else
  with an inflator, or a module that has been in a fire or under water.
- **Say where it came from:** model year, version and the part number on the label, and whether the car was crashed,
  flooded or just parted out.
- **Arrange it in an issue first**, so the address is shared privately and two people don't send the same part.

A salvaged module still holds the donor car's VIN. Nothing from it is published; bench findings go in
`REFERENCE.md` like any other.

## What to send

Open an issue with the **Variant report** template, or a pull request. For each finding include:

- **The car:** model year, trim, pack (66 / 91 kWh), drivetrain (FWD / AWD), market. Software version if you have it.
- **The request and the raw reply**, in hex, as the adapter printed it.
- **The car's state:** Ready, off, charging (Level 1, 2 or DC), parked or moving, and what you changed.
- **The reference** you compared against, and your confidence word.

Everything you contribute is shared under the repo's licence, CC BY-SA 4.0 (`LICENSE`).

Pull requests: add the finding to the module's table in `REFERENCE.md` with its decode, unit and confidence, and
say in the pull request which version it was checked on and how. Only settled results go in the reference; keep the
working notes in the pull request or issue.

## Never post

Raw reads carry identifiers. Remove these from anything you share:

- **The VIN** (`F190`): answered by DA, the BCM (745), the AV unit (747), the key unit (799), the gateway (D4), the TCU
  (7CA) and the ADAS unit (7C3). A module search with `22 F190` returns the VIN from each of them, so never post its raw
  output.
- **Serial numbers** (`F18C` on most modules; DB `901B` and DC `9282` hold the pack and controller serials).
- **The head unit's identifiers** (747 `0102` serial, `0308` Wi-Fi settings, `7008` / `7009` MAC addresses).
- **Anything from the TCU (7CA) beyond the ID you're asking about**: its full read holds SIM and network identifiers.
- **Position**: TCU `0109` is a live GPS fix. Remove it from any log or capture before sharing it.
- **Personal routine**: drive and charge times, places, charge schedules. Durations and dates are usually enough.

When in doubt, post the decoded value and the reply length instead of the raw bytes.
