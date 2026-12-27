# Ariya OBD reference

Every value decoded so far, how to ask for it and how to turn the reply into a number. Confirmed on a 2024 Ariya
Evolve+, front-wheel drive, 91 kWh, US. Other versions are untested: see `CONTRIBUTING.md`.

## Talking to the car

- **Bus:** ISO 15765-4 CAN on OBD pins 6 / 14, 500 kbps. The 29-bit modules use `18DAxxF1` requests and
  `18DAF1xx` replies (ELM327: `ATSP7`, `ATCP18`, `ATSHDAxxF1`, `ATCRA18DAF1xx`). The 11-bit modules reply on the request
  address + 0x20 unless noted.
- **Service:** UDS service 22 (read data by identifier): send `22 hh ll`, the reply is `62 hh ll` then the data.
- **Decode column:** `x` is the data bytes read as one unsigned big-endian number; `A` is the first data byte;
  "signed" means two's complement over the same bytes.
- **Several IDs per request:** most modules accept more than one ID in one request (`22 9002 9006 9284`); DB and DD
  take 8, DA 16 or more, most others 5, and 743, 745, 799 and D4 only one. A module silently leaves out an ID it
  can't answer, so check the reply length.
- **ID maps:** on most modules (not DA, DB or DC), ID `DFDF` lists which `DFxx` maps exist, and each `DFxx` is a
  256-bit map of the supported IDs in block `xx00`–`xxFF`.
- **Standard OBD:** mode 01 PIDs are answered by two modules (DB and an engine-style responder at 10), so address
  them to one module. The battery controller gives speed (`010D`) and module voltage (`0142` on 10).
- **Trouble codes:** `19 02 FF` on any module.

## How the car behaves

- **The OBD port is silent.** The gateway passes no live traffic to it: everything must be asked for. The only
  unprompted frame is the gateway's wake frame, `1B83C000` (data `83 C0`), once per wake.
- **Sleep:** about 3 min 15 s after Ready off, or about 45 s after diagnostic traffic stops with the car off.
  Continuous polling keeps it awake.
- **Any diagnostic request wakes a sleeping car.** The car also wakes by itself every 4 hours to check the 12 V
  battery, and tops it up when needed.
- **The first reply after a wake is unreliable:** zeros, stale values, or a fixed false pattern (state of charge
  about 47 %, energy about 78 kWh, odometer 0). Discard it.
- **Car state** is DA `3315`: 5 Ready, 4 off but awake (also plugged in and not charging, waiting for a charge timer,
  running remote climate, or powered on without Ready), 1 charging. Powertrain modules answer in every state, so poll
  it first, and check for 5 before reading a body module: the dash can look ready when the car isn't.
- **12 V:** the DC/DC converter floats at 13.03–13.11 V, charges at 14.0 / 14.6 V and is off at 12.95 V or below.
  A 12 V reading above 13 V means the DC/DC is running, not that the car is on. From power on to Ready the DC/DC is
  off and the 12 V sits at 12.05–12.4 V (about 35 s); under a heavy 12 V load (seat and wheel heat in the cold) the
  float can read 12.97–12.99 V at the port.

## Rules for reading

- **Read-only.** Send only service 22 reads (`22 xx xx`), trouble-code reads (`19 02 FF`) and mode 01 / 09
  requests. No code clearing, diagnostic sessions, security access, active tests or other write-side services.
- **Read the trouble codes of the BCM (745) and of the module you're reading, before and after.** If a new code
  appears, stop.
- **One thing talks to the car at a time.** Pause any polling (an always-in adapter, Home Assistant, an app) before
  reading by hand.
- **Powertrain modules** (DA, DB, DC, DD, DE, DF) and the heat pump (98) can be read in any state. The AWD rear
  inverter (E5) has only been read in Ready.
- **Body modules only in Ready:** meter 743, climate 744, BCM 745, key unit 799, IPDM 74D, shift 79D, chassis 70C,
  TCU 7CA, AV unit 747, HUD 60, gateway D4, back door 713 and the others not listed above. Reads while charging
  were followed by communication trouble codes in the BCM.
- **Never read the BCM or another body module with the car locked.** One read on an armed car sets off the theft
  alarm. Powertrain reads of a locked, awake car have been safe.
- **No data reads on the safety modules:** brake booster E2, ABS 2D, steering 742, radar 723, 73D, sonar 74E, air bag
  752, and the camera and driver-assistance units (7DC, 7C3, 7B7, 7D4). Their trouble codes can be read. The one
  exception tried is the seat belts (752 `2004`, see its table).
- **Use only OBD pins 6 / 14.** Don't let an adapter probe other pins or channels: on this car pin 7 is the occupant
  detection unit's line, and pins 3 / 11 and 12 / 13 are Ethernet. On a WiCAN Pro (version 6 firmware) that means
  setting the OBD protocol to 7 instead of Automatic, not running "Detect my vehicle" or Quick Setup's vehicle step (when the
  car doesn't answer on CAN, the search goes on to K-line on pin 7), and never enabling the MS CAN or CH CAN channels.
- Confidence: **strong** = checked against the dash, another module or a recorded event many times; **medium** =
  fits every reading so far, fewer of them; **lead** = a candidate not yet confirmed. Leads stay out of the tables
  until they are confirmed.

## Modules that answer

DB, DC battery controller (main, sub CPU); DA vehicle control module; DD DC/DC converter; DE on-board charger; DF
inverter; 98 heat pump; 10 standard OBD responder; 743 meter; 744 climate computer; 745 BCM; 747 AV unit; 70C chassis
control module; 79D electric shift; 799 Intelligent Key; 74D IPDM E/R; 713 automatic back door; D4 gateway; 60 HUD;
7CA TCU (reply 7DA); 7D8 charge-port PLC unit (reply 7C8); 7DC front camera (reply 7DD); 7B7 around view monitor
(reply 7BA); 7C3 ADAS unit (reply 7C9); 7D4 rear side radar (reply 7D5); E2, 2D, 742, 723, 73D, 74E, 752 safety
modules; 74F seat memory; 7AA wireless charger; 73F (no service 22). 35 in all on the front-wheel-drive car.

AWD adds E5, the rear inverter.

The same car, a Platinum+, also answers at 0B (`18DA0BF1`): very likely the 12 V lithium sub battery that comes with ProPILOT
Assist 2.0. Its code P1A00-49 belongs to that battery in the service manual. Part number 244109093R, supplier 15N8000000. Its ID
maps are plain lists, one byte per entry, not 32-byte bit maps: `DFDF` lists the blocks and each `DFxx` the low bytes of its IDs.
They give 0100–0109, 0110–0115, 01F0–01F6, 0341, EF01, F010–F012, F0D0, F0D1, F182, F187, F188, F18A, F18C, F190, F191, F194,
F195, F1A0–F1A2 and FD00–FD02. `DFEC` and `DFED` are listed but refused. The values in 01xx and 0341 haven't been read yet.

## Decoded values

### DB: Battery controller, main CPU

Request `18DADBF1`, reply `18DAF1DB`. Any state. The main source for the pack.

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 010D | Vehicle speed (mode 01 PID 0D, from the battery controller) | A (mode 01 PID 0D) | km/h | strong |
| 9002 | State of charge as on the dash | x ÷ 100 | % | strong |
| 9003 | State of health; includes an age calculation | x ÷ 100 | % | strong |
| 9005 | Total battery voltage (= 9006, coarser) | x × 0.1 | V | strong |
| 9006 | Traction battery voltage | signed x ÷ 1024 | V | strong |
| 9007 | Highest cell voltage | x ÷ 1024 | V | strong |
| 9008 | Number (1-96) of the cell with the highest voltage | x + 1 (cell 1–96) |  | strong |
| 9009 | Lowest cell voltage | x ÷ 1024 | V | strong |
| 900A | Number (1-96) of the cell with the lowest voltage | x + 1 (cell 1–96) |  | strong |
| 9001 | The battery controller's own state of charge. Reads about 3.3 points above the dash up to 53 %, the gap closing in a straight line to 0 at about 97.5 %; at low charge the gap grows in the cold (3.0 points with the pack at 15 °C, 3.8 at 3 °C) | x ÷ 100 − 3 | % | strong |
| 900D | Battery current from the main CPU; + = charging (48002, not 48000, is the true zero: + 0.05 A) | (x − 48002) × 0.025 | A | strong |
| 900E | Maximum regeneration / chargeable power the pack accepts | x × 0.01 | kW | strong |
| 900F | Maximum discharge power available (207.96 kW cap, falling below about 30 % on the dash: 175 kW at 15 %) | x × 0.01 | kW | strong |
| 9012 | Pack average temperature | x ÷ 16 − 40 | °C | strong |
| 9013 | Pack minimum temperature | x ÷ 16 − 40 | °C | strong |
| 9014 | Pack maximum temperature | x ÷ 16 − 40 | °C | strong |
| 9018 | Maximum charge (regeneration) power: capped by pack temperature (147–148 kW from 14 °C), tapering once the highest cell reaches about 3.72 V, halved while AC charging | x × 0.01 | kW | strong |
| 9021–903F, 9041–905F, 9061–907F, 9081–9083 | Cell voltages 1–96 (no 9040, 9060, 9080) | x ÷ 1024 | V | strong |
| 9131–913F, 9141 | Battery module temperatures 1–16 (no 9140) | (x − 640) ÷ 16 | °C | strong |
| 91B9 / 91BA | Weakest / strongest cell's charge; 9001 lies between them. Compare them only after a rest (the gap is about 0.8–1.2 points at rest and grows to 3–5 under charge) | x ÷ 100 − 6 | % | medium-strong |
| 91C1 | Pack lifetime since first power-up, minutes (stands still in Ready and charging, then jumps) | x | min | medium |
| 91C6 | Pack DC resistance, charge direction | x × 0.25 | mΩ | medium |
| 91C7 | Pack DC resistance, discharge direction | x × 0.25 | mΩ | medium |
| 91C8 | Energy remaining in the pack | x ÷ 1000 (3 bytes) | kWh | strong |
| 91CD | Battery coolant temperature | x ÷ 16 − 40 | °C | strong |
| 9210 | Complete charges counter | x |  | medium-strong |
| 9215 | Partial charges counter | x |  | medium-strong |
| 924F | Total amp-hours moved by cell balancing | (x − 0x80000000) ÷ 1024 | Ah | medium |
| 924A | Energy health (SOH-E) model, current | x × 0.01 | % | medium |
| 924B | Energy health (SOH-E) model, previous | x × 0.01 | % | medium |
| 924C | Energy health (SOH-E) algorithm value | x × 0.01 | % | medium |
| 924E | Energy health algorithm weight (alpha) | x × 0.5 |  | medium |
| 925F | Odometer | x ÷ 100 | km | strong |
| 9261 | Battery controller clock: minutes since first activation (the clock used by the charge logs) | x | min | strong |
| 9267 | Energy health (SOH-E) resistance model | x × 0.01 | % | medium |
| 9270–9278 | Session log of the last 32 drives and charges: type (3 AC charge, 6 drive, 9 DC charge), start and end time, start and end distance (32 counts per km) |  |  | medium |
| 9284 | Traction battery current. The raw value is + while charging; the decode here flips it so + = discharging | −(signed x) ÷ 1000, + = discharge | A | strong |
| 92C1 | 9001 in whole percent, rounded down | x − 3 | % | medium |

### DC: Battery controller, sub CPU

Request `18DADCF1`, reply `18DAF1DC`. Any state. A second opinion on the main CPU's readings.

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 9009 | Lowest cell voltage (within 3 mV of DB 9009) | x ÷ 1024 | V | strong |
| 9013 | Lowest module temperature (within 0.6 °C of DB 9013) | x ÷ 16 − 40 | °C | strong |

### DA: Vehicle control module (VCM)

Request `18DADAF1`, reply `18DAF1DA`. Any state. Car state, charging, climate power, 12 V system.

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 120D | Accelerator pedal sensor 1: 0.75 V released, 4.61 V floored | x × 0.005 | V | strong |
| 2005 | 12 V supply at the VCM | x × 0.01 | V | strong |
| 202E | Accelerator pedal position: 0 released, 100 floored | x × 0.125 | % | strong |
| 20B7 | DC/DC output current (12 V side) | x | A | strong |
| 20BE | State of charge as on the dash (= DB 9002) | x × 0.02 | % | strong |
| 20DE | Outside air temperature | x ÷ 10 − 273.15 | °C | medium-strong |
| 20FE | Traction battery voltage (= DB 9006) | x × 0.1 | V | strong |
| 21CC | Pack current as the VCM sees it; + = charging (opposite sign to DB 9284) | signed x × 0.25 | A | strong |
| 21CD | State of charge as on the dash, whole percent | x | % | strong |
| 21CE | DC/DC state: 0 init, 1 standby, 2 running, 3 fail | x |  | medium |
| 21D0 | DC/DC converter temperature | x − 40 | °C | medium |
| 21D1 / 21D5 | Lowest / highest cell voltage (= DB 9009 / 9007) | x × 0.01 | V | strong |
| 21D6 | Motor torque (+ drive, - regen) | (x − 32768) ÷ 32 | N·m | strong |
| 21D7 / 21D8 | Pack maximum / minimum temperature | x − 40 | °C | strong |
| 21DE | Water pump state: 0 OK, 1 stall, 2 over-temperature, 3 over-temperature warning, 4 voltage error, 5 dry run, 6 no feed | x |  | medium |
| 2219 | Discharge power available (= DB 900F) | x × 0.25 | kW | medium |
| 221C | Cooling pump set point | x × 0.1 | % | medium |
| 221F | Chargeable power (= DB 900E) | x × 0.05 | kW | strong |
| 222A | A/C refrigerant pressure (relative) | x × 0.1 | bar | medium |
| 25B1 | Minutes since the car was first switched on | x | min | medium |
| 28C7 | Front air flap (shutter) PWM command | x × 0.392157 | % | medium |
| 2947 | Hood: 0 shut, 1 open. Reads open until fully latched (on the safety catch alone it still reads open). Any state | x |  | medium-strong |
| 2A7F | 12 V producer voltage set point | x × 0.01 | V | medium |
| 2A87 | DC/DC voltage set point (13.00 float, 14.50 charging the 12 V battery) | x × 0.01 | V | strong |
| 2AB4 | Battery-loop pump PWM (10 % = stopped) | x × 0.1 | % | medium |
| 2ACA | Radiator fan PWM command | x × 0.392157 | % | medium |
| 2B6D | Charge display state: 3 charging, 6 car off with the DC/DC running (12 V top-ups included), 0 otherwise | x |  | strong |
| 2B6E | Plugged in and not charging ("show charging information") flag | x |  | medium |
| 2B6F | Presoak (pre-conditioning) status: 0 not allowed (in Ready), 1 none, 2 running | x |  | medium |
| 2B77 | Battery conditioning mode: 0 blowing, 1 cooling, 2 heating, 3 none | x |  | medium |
| 2B79 | Total climate power = compressor + PTC heater | x | W | strong |
| 2B7A | Charge type: 0 none, 1 AC non-isolated, 2 AC isolated, 3 DC CHAdeMO, 4 DC CCS | x |  | medium |
| 2B81 | Refuse-to-sleep request (1 through every charge and for minutes after Ready off or an unplug) | x |  | medium |
| 2B82 | Waiting for the charge timer (charge-point wake inhibited) flag | x |  | medium |
| 2B83 | Charge connector unlock request: 1 / 2 | x |  | medium |
| 2B84 | High voltage available for climate (1 / 0). Reads 1 in Ready but also with the car powered on and not Ready: use 3315 for Ready | x |  | medium |
| 2B85 | Charge cable plugged in: 1 plugged, 0 unplugged | x |  | strong |
| 2B88 | HV present at the DC fast-charge port: 0 / 1 | x |  | medium |
| 2B8A | AC supply voltage | x × 0.5 | V | strong |
| 2B95 | CCS: maximum voltage the car allows (412 V) | x × 0.1 | V | medium |
| 2B96 | CCS: maximum current the car allows (350 A) | x × 0.1 | A | medium |
| 2B97 | CCS: target voltage told to the charger | x × 0.1 | V | medium |
| 2B9A | S2' relay command: 0 open, 1 close | x |  | medium |
| 2B9C | S2 relay command: 0 open, 1 close | x |  | medium |
| 2B9D | High voltage request for charging: 0 / 1 | x |  | medium |
| 3002 | Plug status: 0 absent, 4 locked | x |  | medium |
| 300D | AC input current from the wall | x × 0.1 | A | strong |
| 300E | AC charge power available. Not a measurement: it stays at 7.41 through a Level 2 charge. For wall power use DE 1101 and 1110 | x ÷ 64 | kW | strong |
| 300F | AC charge power limit (7.40 at rest, 7.05 at Level 2, 1.20 at Level 1) | x × 0.025 | kW | medium |
| 303E | Energy in 1 % of SOC (follows pack temperature) | x × 0.00005 | kWh | medium |
| 3042, 3046 | High voltage | x × 0.1 | V | strong |
| 3044 | Maximum charge (regeneration) power (= DB 9018 ÷ 10) | x × 0.1 | kW | strong |
| 3045 | Battery coolant temperature | x − 40 | °C | strong |
| 3063 | Motor temperature as % of a limit (follows inverter DF 7266) | x × 0.02 | % | medium |
| 3064 | Motor speed, signed, in 10 rpm steps (= DF 2001 ÷ 2) | signed x | rpm | strong |
| 306C | Power electronics coolant (inverter water) temperature | x − 40 | °C | medium-strong |
| 3081–3086, 3150, 2B90, 307C | The last 10 charges, newest first: start (3081, 9261 clock), temperature (3082, − 40 °C), start SOC (3083, × 0.02 %), type (3084, 2 = AC), odometer km (3085), minutes (3086), end SOC (3150, × 0.02 %), end time (2B90), mean charge-point power (307C, × 0.025 kW; the newest is the dash's "at 7.2 kW") |  |  | strong |
| 3087 | J1772 pilot frequency (1,000 Hz charging, 500 otherwise) | x × 0.5 | Hz | medium |
| 3088 | J1772 pilot duty cycle(80 % = a 48 A supply, 100 % plugged idle) | x × 0.5 | % | medium-strong |
| 3089 | J1772 pilot voltage (about 5.5 V charging, 9 V plugged not charging) | x × 0.25 | V | medium |
| 308A | J1772 proximity voltage: about 1.55 plugged, 4.44 unplugged | x × 0.01 | V | medium-strong |
| 30B8 | Wake counter (+1 per wake; a WiCAN boot counts) | x |  | strong |
| 30BB | Charge sequence start counter (+1 each start, aborted starts included) | x |  | strong |
| 314F | Cabin PTC (resistive) heater power | x × 250 | W | strong |
| 3242 | Ready start counter (+1 per Ready) | x |  | strong |
| 3282 | Ready flag: 1 exactly while 3315 = 5 | x |  | medium |
| 327A | A/C compressor power | x ÷ 256 × 50 | W | strong |
| 327C | Compressor running flag (1 while DA 327A is non-zero) | x |  | medium |
| 330A | Pack charge current worked out by the car (331A ÷ pack voltage), not measured; use DB 9284 for the real current | x × 0.1 | A | strong |
| 3315 | Car state: 5 Ready, 4 off but awake (also plugged and not charging, waiting for a charge timer, and powered on without Ready), 1 charging, 6 car off with the DC/DC running (seen once between wake and Ready) | x |  | strong |
| 3317 | Energy remaining | x × 0.05 | kWh | strong |
| 331A | Charging power set for the on-board charger. Not a measurement: a constant 7,050 W through a Level 2 charge, 1,200 W at Level 1. For the charger's real output use DE 1111 and 1112 | x × 10 | W | strong |
| 3324 | Power state: 3 Ready, 1 charging, 0 off | x |  | medium |

### DD: DC/DC converter

Request `18DADDF1`, reply `18DAF1DD`. Any state.

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 0100 | DC/DC converter high-voltage input | x ÷ 32 | V | strong |
| 010B | DC/DC 12 V output voltage | x ÷ 512 | V | strong |
| 0122 | DC/DC output voltage set point (= DA 2A87) | x ÷ 32 | V | strong |
| 0131 | Odometer (0 when idle) | x × 0.01 | km | strong |

### DE: On-board charger

Request `18DADEF1`, reply `18DAF1DE`. Any state; most values only while charging.

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 1101 | AC supply voltage at the charger | x + 70 | V | strong |
| 1110 | AC input current at the charger | x × 0.2 | A | strong |
| 1111 | Charger DC output voltage | x × 2 | V | strong |
| 1112 | Charger DC output current | x × 0.2 | A | strong |
| 1165 | Charger state: 1 charging, 4 not charging | x |  | strong |
| 1431 | DC charge current command (follows the pack current) | x | A | medium |

### DF: Inverter

Request `18DADFF1`, reply `18DAF1DF`. Any state; live values in Ready.

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 2001 | Motor speed (signed) | signed x ÷ 2 | rpm | strong |
| 2002 | Motor torque (+ drive, - regen) | signed x ÷ 64 | N·m | strong |
| 7039 | Combined inverter temperature index (excitation, board, driver), % | x × 0.015625 | % | medium |
| 7097 | Inverter driver-board temperature, normalised % | x × 0.015625 | % | medium |
| 711B | Second motor temperature (oil or rotor likely), slower than 7265 | x ÷ 512 | °C | medium |
| 720F | Inverter state: 0 off, 1 awake, 3 Ready | x |  | strong |
| 7212 | Odometer | x × 0.01 | km | strong |
| 7206 | Vehicle speed worked out by the inverter; no sign in reverse, 65535 when not valid | x × 0.01 | km/h | medium |
| 7213 | Minute (on the battery controller's 9261 clock) of the last wake from sleep | x | min | medium |
| 7233 | Motor stator temperature (follows 7265, within a few degrees) | x − 40 | °C | medium |
| 7234 | Estimated motor (rotor) temperature, a model rather than a sensor. After a sleep it usually starts at 19 °C whatever the motor's real temperature, so ignore it until the car has driven. Not valid while charging: it runs down to −40 and stays there | x − 40 | °C | medium |
| 7241 | Motor power maximum torque: 300 in Ready, 0 otherwise (seen parked only) | (x − 600) ÷ 2 | N·m | medium |
| 724B | Inverter coolant temperature | x − 40 | °C | medium |
| 7265 | Motor temperature (likely; = 700F / 512) | x − 40 | °C | medium |
| 7266 | Motor temperature (follows VCM DA 3063) | x − 40 | °C | medium |
| 7269 | Inverter temperature labelled "motor" (self-heats with the inverter on and no torque: likely inverter electronics) | x − 40 | °C | medium |
| 726A | Second inverter temperature labelled "motor" (as 7269) | x − 40 | °C | medium |
| 726B | Power module (phase) temperature 1 of 6 | x − 40 | °C | strong |
| 726C | Power module (phase) temperature 2 of 6 | x − 40 | °C | strong |
| 726D | Power module (phase) temperature 3 of 6 | x − 40 | °C | strong |
| 726E | Power module (phase) temperature 4 of 6 | x − 40 | °C | strong |
| 726F | Power module (phase) temperature 5 of 6 | x − 40 | °C | strong |
| 7270 | Power module (phase) temperature 6 of 6 | x − 40 | °C | strong |

### E5: Rear inverter (AWD only)

Request `18DAE5F1`, reply `18DAF1E5`. Read in Ready only so far. From one 2023 Platinum+ e-4ORCE, 91 kWh, US
([#4](https://github.com/natwilson/open-ariya/issues/4)), not from the car the rest of this file comes from. It uses
the front inverter's (DF) IDs and decodes.

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 2001 | Rear motor speed (signed) | signed x ÷ 2 | rpm | strong |
| 2002 | Rear motor torque (+ drive, - regen) | signed x ÷ 64 | N·m | medium-strong |
| 720F | Inverter state: 3 Ready (the only state read so far) | x |  | medium |
| 724C | High voltage at the rear inverter (likely, as DF 7238) | x × 0.1 | V | medium |
| 724E | Power / regeneration status: 1 power (also at rest), 2 regeneration | x |  | medium |
| 724F | Rear motor maximum power at the present speed (= 7261 torque × 7260 speed) | x ÷ 4 | kW | medium-strong |
| 725B | Oil pump speed, commanded (constant 500 so far) | x | rpm | medium |
| 725C | Oil pump speed, actual (497–501 so far) | x | rpm | medium |
| 725D | Estimated rear rotor temperature (likely; starts at 19 °C after a sleep, like DF 7234) | x − 40 | °C | medium |
| 725E | Rear stator temperature (likely; follows 7265, usually 4–6 °C above it) | x − 40 | °C | medium |
| 725F | Rear motor estimated torque (+ drive, - regen) | (x − 600) ÷ 2 | N·m | medium |
| 7260 | Rear motor speed, coarse; below 2000 in reverse | (x − 2000) × 10 | rpm | medium-strong |
| 7261 | Rear motor power maximum torque: 300 at rest, lower near 6,000 rpm | (x − 600) ÷ 2 | N·m | medium-strong |
| 7262 | Rear motor regeneration maximum torque (same limit as 7261 so far) | x ÷ 2 | N·m | medium |
| 7264 | Inverter coolant temperature (0–1 °C above DF 724B in every pair) | x − 40 | °C | medium |
| 7265 | Rear motor temperature (likely, as on DF) | x − 40 | °C | medium |
| 7269 | Rear inverter temperature (likely, as on DF) | x − 40 | °C | medium |
| 726B–7270 | Rear power module (phase) temperatures 1–6 | x − 40 | °C | strong |

- The rear motor turns at 0.86 × the front motor's speed (median of 42 pairs on one drive, most within 0.854–0.868).
  That is the difference in gearing: 7.679 rear and 8.896 front on AWD give 0.863.
- **The rear motor often rests.** On that drive its torque was 0 in about half the reads above 1,000 rpm while the front motor
  drove on, and its power modules then settled at about 15–20 °C against mostly 25–48 °C at the front. Its peak was 303 N·m, pulling away.
- **Power modules:** they jump within seconds of a hard pull (peak 95 °C at 189 N·m) and are back near 20 °C seconds later.
- **`7265` front and rear** both read 13 °C on a cold start; after 12 minutes, 5 of them moving, 27 °C front and 20 °C rear.
- E5 refuses `7234` (`7F 22 31`), DF's estimated rotor temperature.
- **ID maps:** E5 lists 303 IDs and DF 304, and 272 are the same. Every difference is in block 72xx:
  - Only on DF: `7207`, `7208`, `720C`, `7215`, `722F`, `7231`–`724B`. That includes DF's stator (`7233`), rotor (`7234`) and
    inverter coolant (`724B`) temperatures.
  - Only on E5: `7209`–`720B`, `7219`, `722A`, `722B`, `724C`–`7264`. `724C`–`7264` starts right where DF's own run ends and holds
    rear versions of the same kind of values, in another order. The decoded ones are in the table.
- **How `724E`–`7262` were named:** @Saturn49 matched them to the diagnostic tool's item names and checked them on the same drive.
  `724F` ÷ 4 equals torque limit × speed (median ratio 1.00 over about 90 reads). The front inverter agrees: `7241` reads 1200 in
  Ready and 600 when not in Ready, which is 300 and 0 N·m, and `723A` reads 1100 with the car charging and the motor still.
- **Still open in `724C`–`7264`:** `7250` is likely the inverter's estimated DC current, (x − 1100) ÷ 2 A, with the ÷ 2 unproven.
  `7252` and `7253` may be the motor's and inverter's normalised temperatures in %. `7259` − 40 may be the motor oil temperature or a
  coolant: DF `7239`, its likely front twin, follows the battery coolant. Constant: `724D` 4, `7256` 1. Always 0: `7251`,
  `7254`, `7255`, `7257`, `7258`, `725A`, `7263`.
- **Stored codes:** `19 04 <code> FF` returns snapshots, two records of 150 IDs per code. `F0D0` in them is the odometer in km. `19 06` is
  refused (`7F 19 12`).

### 98: Heat pump control unit

Request `18DA98F1`, reply `18DAF198`. Any state; real values in Ready, defaults while charging.

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 3003 | High-pressure refrigerant switching valve (0 / 1) | x |  | medium |
| 3004 | Low-pressure refrigerant switching valve (0 / 1) | x |  | medium |
| 3005 | Refrigerant temperature after the inner condenser (hot side) | x − 50 | °C | strong |
| 3006 | Refrigerant temperature (discharge side) | x − 30 | °C | medium |
| 3007 | Refrigerant temperature | x − 50 | °C | medium |
| 3008 | Refrigerant temperature (cold side) | x − 40 | °C | medium |
| 3009 | Refrigerant temperature | x − 40 | °C | medium |
| 300A | Refrigerant temperature | x − 40 | °C | medium |
| 300E | Inner condenser target temperature (50 = 0 °C at rest, capped at 70 °C) | x − 50 | °C | strong |
| 300F | Battery chiller coolant target temperature | x ÷ 2 − 40 | °C | medium-strong |
| 3010 | Battery coolant temperature (= DB 91CD) | x ÷ 2 − 40 | °C | strong |
| 3011 | Cooler (cooling or dehumidifying) request | x |  | medium-strong |
| 3012 | Heater request | x |  | medium-strong |
| 301F | Grille shutter request: 0 none, 1 open, 2 close | x |  | medium |
| 3023 | Radiator fan request | x | % | strong |
| 3024 | Heat pump mode: 1 cooling, 2 dehumidify + heat (series), 3 dehumidify + heat (parallel), 4 heating, 5 de-ice, 6 standby | x |  | strong |
| 3027 | A/C compressor speed (request; real speed differs little) | x | rpm | strong |

### 743: Meter (instrument cluster)

Request `743`, reply `763`. **Ready only.**

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 0E07 | Flag bytes: any side door open (byte 0 = 04 with the driver's door open), back door, headlights, Ready, parking brake. Byte 2 bit 0x10 follows the headlights. Not the hood | bits |  | medium |
| 0E09 | Outside temperature as on the dash | A − 40 | °F | strong |
| 0E25 | Tire pressure front right (meter) | A ÷ 4 | psi | strong |
| 0E26 | Tire pressure front left (meter) | A ÷ 4 | psi | strong |
| 0E27 | Tire pressure rear right (meter) | A ÷ 4 | psi | strong |
| 0E28 | Tire pressure rear left (meter) | A ÷ 4 | psi | strong |

### 744: Climate computer

Request `744`, reply `764`. **Ready only.**

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 4004 | Climate set temperature (0 with climate off or fan only) | x | °F | strong |
| 4005 | Outlet mode bits: 1 foot, 2 face, 8 windshield (0 off, 3 bi-level, 9 defrost + foot) | x |  | medium-strong |
| 4006 | Fan step 1-7; 15 = off | x |  | strong |
| 4007 | Climate bits (4 bytes): auto = bit 31, front defrost pressed = bit 29, recirculation = bit 22 | x |  | strong |
| 4008 | Ambient temperature (from the meter) | x − 40 | °C | strong |
| 4009 | Cabin temperature sensor, fine | x ÷ 10 − 40 | °C | strong |
| 400A | Evaporator fin temperature, fine | x ÷ 10 − 40 | °C | strong |
| 400B | Sun load sensor (about 4.1-5 W/m² per count) | x |  | medium |
| 400C | Ambient temperature, filtered | x − 40 | °C | strong |
| 400D | Cabin temperature | x − 40 | °C | strong |
| 400F | Evaporator fin temperature | x − 40 | °C | strong |
| 4010 | Sun load, calculated | x |  | medium |
| 4012 | Target outlet air temperature, driver | x − 100 | °C | strong |
| 4060 | Target outlet air temperature, passenger | x − 100 | °C | strong |
| 4100 | PTC heater outlet air temperature | x × 0.1 | °C | strong |
| 4103 | A/C power permitted, sent to the heat pump unit (9,000 W with climate on) | x × 50 | W | strong |
| 4104 | Inner condenser target temperature | x − 50 | °C | strong |
| 4105 | Battery coolant target temperature (= 98 300F) | x ÷ 2 − 40 | °C | medium-strong |
| 4106 | Battery coolant temperature | x ÷ 2 − 40 | °C | strong |
| 4107 | Cooler (cooling or dehumidifying) request to the heat pump; same as 98 3011 | x ≥ 128 → 1, else 0 |  | medium-strong |
| 4108 | Heater request to the heat pump; same as 98 3012 | x ≥ 128 → 1, else 0 |  | medium-strong |
| 4115 | Inner condenser temperature | x − 50 | °C | strong |
| 4116 | Grille shutter request from the heat pump: 0 none, 1 open, 2 close | x |  | medium-strong |
| 411A | Compressor speed request | x | rpm | strong |
| 411C | Cooling fan request | x | % | medium-strong |
| 411D | Heat pump mode: 1 cooling, 2 dehumidify + heat (series), 3 dehumidify + heat (parallel), 4 heating, 5 de-ice, 6 standby | x |  | strong |
| 4127 | Steering wheel heater flag: 1 off, 2 on | x |  | medium |
| 4128 | Intake request: 1 fresh air, 2 recirculation | x |  | strong |
| 412B | Passenger seat heater flag: level + 1 (1 off, 4 high) | x |  | medium |
| 412F | Steering wheel heater mode: 2 auto, 1 manual | x |  | medium |
| 4131 | Climate off flag: 1 off, 0 on | x |  | medium |
| 4133 | Auto: 1 auto, 2 not auto | x |  | medium |
| 4137 | Intake door state: 2 fresh, 1 recirculation | x |  | medium |
| 4139 | Rear left seat heater flag: level + 1 | x |  | medium |
| 413A | Rear right seat heater flag: level + 1 | x |  | medium |
| 413C | Fan-only flag: 1 fan only, 2 normal | x |  | medium-strong |
| 413D | A/C power permitted by the VCM (9,000 W with climate on) | x × 10 | W | strong |
| 4143 | Evaporator target temperature | x ÷ 4 − 50 | °C | medium-strong |
| 4144 | Evaporator temperature sent to the VCM | x ÷ 4 − 50 | °C | strong |
| 4145 | Grille shutter open request to the VCM | x ≥ 128 → 1, else 0 |  | medium-strong |
| 4146 | Grille shutter close request to the VCM | x ≥ 128 → 1, else 0 |  | medium-strong |
| 4148 | Compressor power in use (= first byte of DA 327A) | x × 50 | W | strong |
| 4159 | Blower on: 1 on, 0 off | x |  | medium |
| 422F | Cabin blower duty | x | % | strong |
| 4230 / 4235 | Intake door position / target: 100 fresh air, 1 recirculation | x |  | strong |
| 4258 | Cooling fan request (copy of 411C) | x | % | medium-strong |
| 426C | A/C refrigerant pressure (= DA 222A) | x × 0.01 | MPa | medium |
| 433B | Heated steering wheel: 0x80 heating, 0 off (on auto, whether auto has switched it on) | x ≥ 128 → 1, else 0 |  | strong |
| 4347 | Outside temperature, fine | x ÷ 4 − 50 | °C | strong |
| 435A | Battery cooling loop temperature | x − 50 | °C | medium |
| 442A | Battery temperature (mean) | x − 40 | °C | medium |
| 444E | Driver seat heater level in use: 0 off, 1 low, 2 medium, 3 high (on auto, the level auto chose) | A |  | strong |
| 4450 | Passenger seat heater level in use: 0–3, as 444E (auto steps it down too) | A |  | medium-strong |
| 4451 | Rear left seat heater level: 0–3 (fixed levels, no auto) | A |  | medium-strong |
| 4452 | Rear right seat heater level: 0–3 (fixed levels, no auto) | A |  | medium-strong |

### 745: Body control module (BCM)

Request `745`, reply `765`. **Ready only, and never with the car locked** (one read on an armed car sets off the alarm).

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 400C–400E | Log of the last 21 wakes with cause (09 / 0B / 0C doors, 15 the 4-hourly 12 V check, 17 CAN, 1A charge schedule) |  |  | medium |
| 4026 | Odometer | x × 0.01 | km | strong |
| 4027, 402A, 402C, 402F, 4032, 4034, 4191 | Lock state | 00 unlocked, 80 locked |  | strong |
| 4128–412E | Charge timer weekday flags |  |  | medium |
| 414C / 414B / 414D | Charge timer: start hour, start minute, duration in minutes (schedules 2–5 in 412F–4159) | x |  | medium |
| 608C / 608D / 60FE | Event log of the last 120 door, lock and unlock events, newest first, each with a 0.1 s time stamp and cause. 608C: 10–13 a side door opened, 14 back door opened, 17–1A a side door closed, 1B back door closed, 01 lock, 06 / 07 unlock. 60FE: 1D app, 15 auto unlock at power off, 12 speed lock, 08 hands-free, 06 fob, 01 from inside |  |  | medium-strong |
| 6012 | Front wiper switch: 0 off, 1 AUTO (other positions not read) | x |  | medium |
| 6015 | Light switch: 0 off, 3 AUTO (other positions not read) | x |  | medium-strong |
| 605B | Wiping mode: 0 off, 2 AUTO | x |  | medium |
| 60B8 | Driver seat belt: 0 buckled, 1 unbuckled | x ≥ 128 → 1, else 0 |  | strong |
| 60FA | Passenger front door: 1 shut, 2 open | x |  | strong |
| 60FB | Driver door: 1 shut, 2 open | x |  | strong |
| 60FC | Rear left door: 1 shut, 2 open | x |  | strong |
| 60FD | Rear right door: 1 shut, 2 open | x |  | strong |
| 618D | Window front left: 1 closed, 5 partly open (from 1/4 inch), 7 fully down | x |  | strong |
| 6194 | Window front right: 1 closed, 5 partly open, 7 fully down | x |  | strong |
| 619D | Window rear right: 1 closed, 5 partly open, 7 fully down | x |  | strong |
| 619E | Window rear left: 1 closed, 5 partly open, 7 fully down | x |  | strong |
| 61AD | Sunroof glass position: 1 shut; odd values are positions, even values between two (12 with the glass open a little) | x |  | medium-strong |
| 61AE | Sunshade position: 1 shut, 2 just open, 5 half, 7 three-quarters, 9 fully open | x |  | medium-strong |
| 6300–6303 | Tire pressures | x × 7.5 | mbar | strong |
| 6310 | Tire temperature, wheel 1 (live, BCM) | x − 30 | °C | strong |
| 6311 | Tire temperature, wheel 2 | x − 30 | °C | strong |
| 6312 | Tire temperature, wheel 3 | x − 30 | °C | strong |
| 6313 | Tire temperature, wheel 4 | x − 30 | °C | strong |
| DA80 | Tire history: 7 daily and 12 weekly snapshots of pressure (× 0.435 psi) and temperature (− 40 °C) |  |  | medium |

### 752: Air bag unit

Request `752`, reply `772`. **Safety module:** see the note below the table.

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 2004 | All five seat belts: 2 bits per seat in data bytes 3–5, 01 unbuckled, 10 buckled |  |  | strong |

The air bag unit is a safety module. 2004 was read one-off in Ready with its trouble codes watched and nothing changed; continuous polling has not been tested. The driver's belt alone is BCM 60B8.

### 799: Intelligent Key unit

Request `799`, reply `7B9`. **Ready only.**

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 4002 | Odometer at each of the last Ready starts, newest first | 4-byte entries, x | km | strong |
| 4085 / 4086 | Wake-cause log: 06 any CAN wake, 0C driver's door, 0E / 0F rear doors, 05 fob, 01 power switch |  |  | medium |
| 60A9 | Last key detected: 1 or 2 | x |  | medium |
| 60E4 | Key outside at the back door | x ≥ 128 → 1, else 0 |  | medium-strong |
| 6156 | Key in the cabin: 1 yes (either fob), 0 none. Holds the result of the car's last key search (see below) | x ≥ 128 → 1, else 0 |  | strong |
| 6181 / 6182 | Key outside on the left (driver's) side / right side | x ≥ 128 → 1, else 0 |  | medium-strong |
| 6198 / 6199 / 619A | Power-state log: 01 / 00 awake / asleep, 21 / 20 Ready on / off, 11 / 10 lock / unlock through the key unit |  |  | medium |

The key flags aren't live tracking. The key unit searches when something triggers it (a door closing in Ready, a door
handle, the back door switch) and holds that result until the next search.

### 74D: IPDM E/R (12 V power distribution)

Request `74D`, reply `76D`. **Ready only.**

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 01AB / 01AC | Headlights on: 250 on, 0 off (likely left / right level) | x |  | medium |
| 6005 | 12 V battery voltage at the IPDM | x ÷ 1000 | V | medium-strong |
| 601A | Hood: 2 shut, 1 open, 0 unavailable (open until fully latched) | x |  | medium-strong |
| 601C / 601D | Extra Feeding (12 V top-up) duration and request | x |  | medium |
| 6046 | 12 V battery current, + = charging | signed 32-bit x × 0.02 | A | medium |
| 6048 | 12 V battery temperature, estimated | x − 40 | °C | medium |
| 604F | 12 V load current (auxiliaries) | x × 0.1 | A | medium |
| 6055 | 12 V battery charge gauge | x × 0.01 | % | medium |
| 605C | Minutes since the 12 V producer (DC/DC) last stopped; keeps counting into the next Ready | x | min | medium |
| 6079 | 12 V producer (DC/DC) current, estimated | x × 0.1 | A | medium |

### 79D: Electric shift

Request `79D`, reply `7BD`. **Ready only.**

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| A817 | Gear: 0 P, 1 R, 2 N, 3 D, 8 B | x |  | strong |
| A822 | Park lock (1 engaged in P) | x |  | medium |

### 70C: Chassis control module

Request `70C`, reply `700`. **Ready only.**

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 0426 | e-Step (e-Pedal): byte 0 bit 0x20 set = on. 0611 byte 0 bit 0x40 follows it | bits |  | strong |
| 0500 | Drive mode: 0 Standard, 1 Eco, 2 Sport | x |  | strong |

### 7CA: Telematics unit (TCU)

Request `7CA`, reply `7DA`. **Ready only.** Its full read holds SIM and network identifiers: share single IDs only.

| ID | Value | Decode | Unit | Confidence |
|---|---|---|---|---|
| 0109 | GPS fix: latitude degrees, minutes, seconds (bytes 1–3), N / S as ASCII, longitude the same with E / W, GPS week (2 bytes), seconds of the week (4 bytes) |  | ° | strong |
| 0121 | Heading in degrees from true north, clockwise; held while stopped, so the parked value is the direction the car faces | x (2 bytes) | ° | strong |

## Still to find

Cabin temperature against a thermometer, battery heating and cooling in action, the remaining light and wiper switch
positions, and everything during a DC fast charge (none captured yet). The center storage drawer is wired to its own switches and
isn't on any bus, so it can't be read.

## Not available over OBD

These live in CAN signals between modules, not in anything the port can ask for:

- **Range shown on the dash.** It follows energy left (DB `91C8`): 151 mi at 41.6 kWh and 12 °C is 3.63 mi per kWh,
  and 199 mi at 56.5 kWh and 17 °C is 3.52, so the factor isn't fixed. Real driving from charge to charge has given about 3.25 mi
  per kWh of 91C8, so the dash's figure runs optimistic.
- **Time to full.** Rule of thumb at Level 2 (about 7 kW), from 12 charges: (99.5 − state of charge) ÷ 8 % per hour
  + 0.65 h, give or take 0.35 h. To a target below 99.5 %, leave out the 0.65 h. At Level 1 (12 A, 120 V): about
  1.25 % per hour.
- **Drive computer averages** (mi/kWh, trip).
- **Charge limit:** no setting found; probably none on this car.
- **Remote climate and lock commands:** they don't cross to the OBD bus; only the wake frame appears.

## Ruled out

Tempting candidates that proved wrong, so nobody repeats them: DA `32EA` is not plug state or charge level; DA `308A`
is the proximity voltage and TCU `0121` the heading, neither is range; DB `900E` is power, not capacity; DA `3222` /
`3223`, DF `727A` and DB `91D1` / `91D2` are not charge counts (91D1 / 91D2 are time-in-bin histories); 70C `0404` /
`0406` are not e-Step (both 0 with it on), and neither is 70C `011D`, listed here as e-Step until December 2026 (a signed
value that moves while driving, probably yaw rate); DD `010C` is the DC/DC's input current (signed x ÷ 512 A), but its
zero drifts while the converter runs, so don't use it for power or efficiency; DF `7087` is a model value that resets at
every wake, not a temperature reading; DA `2191` and climate 744 `4148` / `4179` are not the cabin heater (744
`4148` is compressor power; the heater is DA `314F`); DA `29FA` is DC/DC load, not power; DF `7277`–`7279` are not
time to full.
