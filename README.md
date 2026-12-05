# Zortrax M200 Plus: mainboard swap to BTT Manta M4P + Klipper

A guide to bring a Zortrax M200 Plus back to life after a dead mainboard, by replacing
the original electronics with a **BigTreeTech Manta M4P** and a **CB1** compute module
running Klipper. Almost everything else is reused: motors, optical endstops, heated bed,
print head and even the bed contact pads, which become a nozzle-contact probe.

The result is an open printer that takes standard G-code from any slicer (OrcaSlicer
here) instead of Z-SUITE.

The M300 Plus uses the same electronics (per the zmxxxp-re reverse engineering), so this
should transfer with a bigger build volume, but it has only been done on an M200 Plus.

> **Work with the printer unplugged.** The bed heater draws about 6.5 A at 24 V, and the
> print head ribbon carries 24 V right next to 3.3 V sensor lines.

---

## What you need

**To buy**
- BTT Manta M4P (built on a V2.2; V2.1 pinout is the published reference, and the pins
  used here are the same on both)
- BTT CB1 (or CM4) plus a microSD card for the OS
- 4x TMC2209 stepsticks (UART mode)
- A 20-pin (2x10, 2.54 mm) IDC breakout board for the print head ribbon
- Connectors and wire: JST-XH / Dupont as needed, ferrules (twin ferrules for the bed)
- Multimeter (needed to verify voltages and the ribbon orientation)

**Reused from the Zortrax**
- 24 V / 320 W PSU, X / Y / Z motors, extruder motor
- Optical endstops (X, Y, Z) and the filament runout sensor
- Heated bed (heater + thermistor) and the perforated plate with its contact pads
- Print head: heater, thermocouple with its AD8495 amplifier board, fans
- Chassis fan

**Not reusable:** Android board, touchscreen, camera, WiFi module, buzzer, the two
piggyback boards (endstop buffer and "WiFi" expansion), the LM2596S 5 V converter.

---

## Wiring

![Wiring diagram](docs/wiring.svg)

### Power
- PSU 24 V to the M4P **POWER** input. Leave the driver power jumpers on the main POWER
  side.
- **Fan voltage jumper:** FAN0/1/2 share one jumper (24 V DCIN or 5 V). Set it to match
  your fans (24 V on this build). 1 A max per fan port.

### Motors
| Axis | Coil (measured) | Port pins (step / dir / enable / UART) |
|---|---|---|
| X | 9.2 ohm | PC6 / PA14 / !PC7 / PB12 |
| Y | 9.2 ohm | PB10 / !PB2 / !PB11 / PC10 |
| Z | 28.5 ohm | PB0 / PC5 / !PB1 / PC9 |
| E | 28.7 ohm | PB3 / PB4 / !PD5 / PA13 |

The Zortrax motor connectors plug straight in (same pitch, coils on pins 1-2 and 3-4).
Note `dir_pin: PC5` on Z, **not** the `!PC5` from Klipper's generic M4P config.

### Endstops (optical, 3.3 V only)
All Zortrax endstops are 3-wire optical interrupters: VCC / signal / GND, an LED with a
110 ohm resistor and a phototransistor with a 10k pull-up to VCC. They are **3.3 V parts**.

- **Do not use the 5 V pin of the M4P endstop headers.** At 5 V the signal swings to 5 V
  (not safe for the MCU pins) and the LED current nearly doubles.
- Take 3.3 V from the **3V3 pin of the SPI1 header** and split it to each sensor (about
  19 mA each, about 80 mA for all four).
- Signal and GND go to each sensor's STOP header.

| Sensor | Colour | Position | Pin |
|---|---|---|---|
| X | yellow | X min | `^PC0` |
| Y | blue | Y min | `^PC1` |
| Z | red | **Z max** (bed at the bottom) | `^PC2` |
| Runout (optional) | red | filament path | `PC15` (E0-STOP) |

Triggered = beam blocked = HIGH, so no `!` is needed. The endstop boards are silkscreened
`Y/Z_MAX` on all of them; that's a shared part number, not the mounting position.
Insulate every 3.3 V splice: a short on this rail takes the MCU down with it.

### Heated bed
- **Heater:** 3.7 ohm, 4 conductors (2 per polarity), about 6.5 A / 156 W at 24 V. Twin
  ferrules per polarity into the **BED** port (10 A). Polarity doesn't matter.
- **Thermistor:** Vishay NTCS0603E3104FXT, 100k, **beta 4100**, to **THB (PC4)**.
  Don't use `Generic 3950`: it reads about 3.6 °C high at 100 °C.
- **Probe lead (2 wires):** one wire joins all 5 contact pads, the other is tied to the
  thermistor signal side. The **pads wire goes to the BLTouch probe input (PC14)**.

### Print head (20-pin IDC ribbon)
Use an IDC breakout; don't splice the ribbon.

| Ribbon pins | Function | M4P |
|---|---|---|
| 1-6 | Extruder motor | E driver |
| 7-10 | 24 V for the fans | FAN0 + / FAN1 + |
| 11-14 | Nozzle heater (4 conductors, about 1.7 A) | HE0 (PC8) |
| 15, 16 | GND | TH0 GND |
| 17 | 3.3 V for the AD8495 | 3V3 (SPI1 header) |
| 18 | Hotend temperature (AD8495 analog out) | TH0 signal (PA0) |
| 19 | Part cooling fans return | FAN0 - (PD2) |
| 20 | Hotend fan return | FAN1 - (PD3) |

> **Check orientation before powering up.** The original pinout drawing is "male, from
> back". Reading the connector from the wrong side mirrors the map and puts **24 V on
> the temperature line**. Find pin 1 from the polarising notch and confirm every
> function with a continuity test.

The hotend sensor is a K-type thermocouple read by an **AD8495 on the head board**, so
Klipper sees an analog voltage: `sensor_type: AD8495`, `adc_voltage: 3.3` (the default
5.0 would scale readings by 1.5x). The fan returns on pins 19 and 20 are switched grounds,
which matches the M4P's low-side fan outputs.

### Fans
| Port | Fan | Klipper |
|---|---|---|
| FAN0 (PD2) | part cooling | `[fan]` |
| FAN1 (PD3) | hotend | `[heater_fan]`, on above 50 °C |
| FAN2 (PD4) | chassis | `[controller_fan]` |

Optional: the chamber LED strip is RGB with a 24 V common, each colour switched to
ground. To control it from Klipper, put the chassis fan on fixed 24 V (as on the stock
machine) and drive the strip (R+G+B tied) from FAN2 as an `[output_pin]`.

---

## Software

1. **CB1:** flash BTT's CB1 Klipper image to the microSD card and boot. Klipper,
   Moonraker and Mainsail are preinstalled.
2. **MCU:** the Manta M4P ships with Klipper firmware already flashed. Find its serial
   ID with `ls /dev/serial/by-id/` and put it in `config/mcu.cfg`.
3. **Config:** copy `printer.cfg`, `config/` and `Macros/` from this repo into
   `~/printer_data/config/` on the CB1, then `FIRMWARE_RESTART`.

> **Keep host and MCU versions matched.** Updating Klipper on the CB1 may require
> reflashing the M4P. On this build the usual USB update route didn't work; the fallback
> is the STM32 ROM bootloader (hold BOOT, press RESET). Test that path before updating,
> put Moonraker's `update_manager` on `channel: stable`, and don't use "Update all".

### Config files
```
printer.cfg              loader: mainsail.cfg, config/*.cfg, Macros/*.cfg
config/mcu.cfg           MCU serial
config/motion.cfg        kinematics and limits (cartesian, 200 mm/s, 1500 mm/s²)
config/steppers.cfg      X / Y / Z steppers and endstops
config/drivers.cfg       TMC2209 settings X / Y / Z
config/extruder.cfg      extruder, AD8495 hotend sensor, PID
config/heater_bed.cfg    custom bed thermistor, PID
config/fans.cfg          hotend, part and chassis fans
config/probe.cfg         probe + PAD_PROBE / PROBE_Z0 macros
config/bed_mesh.cfg      intentionally empty (see probing)
config/temperature.cfg   CB1 and MCU temperatures
config/force_move.cfg    bring-up helper
Macros/start_end.cfg     START_PRINT / END_PRINT
Macros/client_variables.cfg  longer idle timeout while paused
```

### Motor currents
| Axis | run_current | hold_current | Mode |
|---|---|---|---|
| X / Y | 0.800 | 0.400 | stealthChop below 5 mm/s, spreadCycle above |
| Z | 0.400 | 0.200 | stealthChop |
| E | 0.250 | default | spreadCycle |

The original LV8729 Vref settings suggest roughly 0.6 / 0.35 A. At lower values X/Y
moved roughly (cogging); these values run smoothly and the motors stay cool. These are
low-current motors: don't go toward generic NEMA17 values (1.2-2 A).

---

## Bring-up checklist
1. **Power on with nothing but the board.** Check the CB1 boots and Mainsail connects to
   the MCU.
2. **Directions:** with the head mid-travel, jog each axis a few mm. Positive X = right,
   positive Y = back, positive **Z = bed down**. Fix direction in config only
   (`dir_pin`), never by rewiring.
3. **Endstops:** `QUERY_ENDSTOPS` with each beam open and blocked.
4. **Homing:** X, then Y, then Z (Z homes **down**, to max). Set `position_endstop` for Z
   so the nozzle just touches the pads at Z = 0 (this build: 186.35).
5. **Heaters:** check both temperatures read room temperature, then
   `PID_CALIBRATE HEATER=heater_bed TARGET=60` and `PID_CALIBRATE HEATER=extruder TARGET=210`,
   then `SAVE_CONFIG`.
6. **Extruder:** extrude 100 mm, measure, correct `rotation_distance`.
7. **Probe:** with a clean nozzle over the center pad, lower Z slowly and check
   `QUERY_PROBE` changes when the nozzle touches the pad. Then try `PROBE`.
8. **Z steps:** command a 50 mm Z move and measure it. Correct `rotation_distance`
   (starting value 8) as `8 x 50 / measured`.
9. **Level the bed:** `PAD_PROBE` at print temperature, adjust the screws it reports.
10. **First print.**

---

## Probing and levelling
The nozzle is the probe: touching any of the 5 pads closes the circuit on PC14.

- **Probing only works on a pad.** There is no bed mesh: a mesh would probe between
  pads, where nothing triggers and the nozzle would drive into the plate.
- **The nozzle tip must be clean metal.** Plastic on the tip insulates it. Probing is
  done at 150 °C so any residue is soft.
- **`PAD_PROBE`** probes 5 points on each pad (median per pad), fits a plane, reports
  how much the center bulges, and which of the 3 bed screws to raise and by how much.
  Set `variable_screw_pitch` to your screw's pitch.
- **`PROBE_Z0`** first dabs the center pad once off-center (the first touch can read low
  if ooze is on the tip), then probes the center and sets Z0 with `SET_GCODE_OFFSET`
  (contact height + 0.035 mm). `START_PRINT` runs it before every print.

Measured pad layout: corner pads 15 x 15 mm centred at X/Y 18.5 and 185, center pad
30 x 30 mm at 100, 100.

## Print start / end
- Slicer start G-code: `START_PRINT BED=[bed_temperature_initial_layer_single] HOTEND=[nozzle_temperature_initial_layer]`
- Slicer end G-code: `END_PRINT`
- `START_PRINT`: home, heat the bed, nozzle to 150 °C, `PROBE_Z0`, heat to print
  temperature, purge line along the front edge.
- `END_PRINT`: heaters off, lower the bed 10 mm, park at X0 Y0, then lower the bed to
  the bottom under power before switching the motors off (otherwise it drops on its own).
- Pause / resume / cancel come from Mainsail's `mainsail.cfg`. While paused, the idle
  timeout is raised to 1 h, because **the Z screw backdrives**: if the motors switch off,
  the bed drops and the print is lost. For the same reason Z must be rehomed after any
  motor-off.

## Slicer (OrcaSlicer)
- Printer: generic Klipper, 200 x 200 x 180 mm, 0.4 mm nozzle, direct drive, relative E.
- Machine limits to match Klipper: 200 mm/s, 1500 mm/s², jerk 5, Z 15 mm/s.
- Retraction about 0.8 mm (direct drive).
- PLA starting point: 205 °C (210 °C first layer), bed 60 °C, fan 100 %, max volumetric
  speed 12 mm³/s (stock V3 hotend). Stock Zortrax spec: 100 mm/s print, 200 mm/s travel.
- Then calibrate per filament: temperature, flow, pressure advance, and input shaper
  (ringing tower, or an ADXL345 on the M4P's SPI header).

---

## Notes and gotchas
- Standstill squeal from the motors is normal chopper noise on these high-inductance
  windings.
- The M4P endstop headers supply 5 V. Everything Zortrax on the sensor side is 3.3 V.
- The original bed probe conditioning circuit lived on the Zortrax mainboard; the pads
  wire works directly on the M4P's probe input with a pull-up (`^!PC14`).
- Keep the hotend fan running on a Klipper shutdown (default `shutdown_speed`) to avoid
  heat creep.
- Don't enable stealthChop on the extruder if you use pressure advance.

## References
- Zortrax M200 / M300 reverse engineering (schematics, connectors):
  https://github.com/zharijs/zmxxxp-re
- Another M200 Klipper conversion (SKR 1.3, config layout):
  https://github.com/rpanfili/sk200
- Klipper documentation: https://www.klipper3d.org/
