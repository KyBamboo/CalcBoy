# 🧮 CalcBoy

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Every engineering calculator in one file.**
123 calculators for RF, telemetry, antennas, transmission lines, power, digital and flight work, from a voltage divider to a Smith chart, a C-band slant path and a KiCad connector builder. Every field takes any unit, and every answer shows its formulas.

![CalcBoy on a desktop: the category menu open on the left and the Smith chart with a matching network and its readout](docs/hero.png)

## Quick start

1. Download **`calcboy.html`**.
2. Open it in Chrome, Edge, Firefox or Safari, on a computer or a phone.
3. Tap the menu button, pick a category, then a calculator. Or press **/** and type what you need.

Or open it online: **[kybamboo.github.io/CalcBoy/calcboy.html](https://kybamboo.github.io/CalcBoy/calcboy.html)**

You don't install anything. It's one self-contained file, so it works offline and on locked-down machines.

## How it works

Type your numbers on the left and the answers update on the right as you type. Pages marked "type any two" solve for whichever value you leave out.

- **Units everywhere.** Every field has a unit menu: V, mV or dBµV, W or dBm, MHz or GHz, ft or m. Switching the unit converts the number you typed, so 5 V becomes 133.9794 dBµV. If you'd rather type a number and then pick its unit, turn that off in **Settings** (the gear, top right).
- **Formulas & notes** under each calculator show the equations and where they come from.
- **Plots and tables** where they help: gas and rain loss against elevation, G/T against elevation, the MPE limits against frequency, vibration profiles. Tables export as CSV.
- **Undo, Redo and History** on every page. Reset puts the page back to its defaults.
- **Every calculator has its own link**, such as `calcboy.html#smith`, so you can bookmark the ones you use.

![CalcBoy on a phone: the category list, and C-band slant path loss with free-space, gas and rain attenuation](docs/phone.png)

## What's inside

| Category | Calculators | Some of them |
|---|---:|---|
| DC & Power | 24 | Dividers, E-series values, color code, trace width (IPC-2221), wire drop, buck and boost, heatsink, wire and bundle derating (EEE-INST-002, MIL-STD-975) |
| AC & Analog | 11 | Peak/RMS, power factor, reactance, LC resonance, RLC Q, op-amp gain, 555 timer |
| RF | 24 | dBm ↔ W ↔ V, VSWR and return loss, noise floor, cascade NF/IP3, mixer spurs, pads, L-network, Smith chart, amplifier stability and match from .s2p, LC filters, corona, multipaction |
| Antennas & Propagation | 22 | Path loss, link budget, EIRP, dish gain, antenna factor, Fresnel zone, two-ray over water, helix, ground station G/T, FCC RF exposure check, RF unit checker |
| Transmission Lines | 10 | Microstrip, stripline, grounded CPW, coax, waveguide, stubs, quarter-wave, cable loss |
| Telemetry & Comms | 12 | PCM frame rates, bit-rate budget, occupied bandwidth, BER, Eb/N₀, frame sync, word decoder, counts → EU, Audio Waterfall |
| Digital & Data | 10 | Base converter, ADC SNR and jitter, aliasing, PLL/MMCM, timing slack, JESD204B/C, CRC and checksums with C code |
| Connectors & Harness | 1 | ConnectorForge |
| Mechanical & Environment | 3 | Random vibration (GEVS, MIL-STD-810, Miles), sine vibration, PCB fatigue (Steinberg) |
| Flight & Range | 4 | Flight link margin with sea multipath, C-band slant path (ITU-R P.676/P.838/P.618), time converter (UTC, DOY, GPS, IRIG-B), Sounding Rocket Analyzer |
| Conversions | 2 | Unit converter (including dBµV ↔ dBm at any impedance and V/m ↔ W/m²), temperature |

### ConnectorForge

Build a connector's pin table, then paste the symbol straight into KiCad as one unit or several. Set each pin's side, KiCad pin type and harness class. Drag pins around the preview to reorder them, leave blank rows, or split them into groups. One part number can hold several connectors. ConnectorForge also builds a harness from-to wirelist from shared signal names, a tester-neutral continuity and hipot test plan, and a grouped BOM from a `.kicad_sch`. Your connectors are kept in a catalog you can export and import as JSON.

![ConnectorForge: a 15-pin table with sides, pin types and classes, and the KiCad symbol preview](docs/connectorforge.png)

### Audio Waterfall

Open a WAV (I/Q recordings too), MP3, OGG, FLAC or M4A file, a vibrometer or accelerometer CSV export, or the live line-in, and see it as a waterfall. Put the cursor on a signal to read its power and SNR, listen to it, or demodulate it.

### Sounding Rocket Analyzer

Stack motor stages and payload sections, set the launch site, elevation, azimuth and wind, and fly it. You get apogee, staging checks, the flight profile and where every separated piece lands, on a map that works offline. One click sends the trajectory to Flight Link Margin.

## Controls

| Key | Does |
|---|---|
| / | Open the menu and search calculators |
| Esc | Close the menu or a dialog |
| Ctrl+Z / Ctrl+Y (⌘ on a Mac) | Undo / redo on the current page. Ctrl+Shift+Z also redoes |
| Alt+↑ / Alt+↓ | ConnectorForge: move the focused preview pin |
| Alt+Shift+↓ / Alt+Shift+↑ | ConnectorForge: add or remove a blank row above it |

On a phone or tablet, tap, and press and hold to drag.

## Good to know

- **Your work** is saved in the browser on your device. Open the same copy in the same browser and every page is where you left it. Clearing your browser data or using a private window erases it. Some embedded preview windows block saving, so open the file directly.
- **Offline,** everything works. When you're online it also loads two fonts (Fredoka and Nunito); without them it uses your system font. The Rocket Analyzer's street-map view loads OpenStreetMap only when you pick it. The offline map is built in.
- **Leap seconds** are current to IERS Bulletin C 72, which says there's no leap second at the end of 2026 (TAI − UTC = 37 s, GPS − UTC = 18 s). If the IERS announces a new one, grab the newest `calcboy.html` from this page.

## Accuracy

CalcBoy is an engineering aid, not a qualification tool. It's checked against published tables and worked examples, but check anything critical against the source before you rely on it. The main sources are:

- ITU-R P.676-10, P.838-3, P.618-13, P.837-7 and P.839-4 for gas and rain attenuation
- 47 CFR 1.1310 for RF exposure limits
- NASA EEE-INST-002 and MIL-STD-975 for wire derating
- IPC-2221 for trace width
- IRIG 106 for telemetry
- IERS Bulletin C for leap seconds
- GEVS (GSFC-STD-7000) and MIL-STD-810 for vibration profiles
- Coilcraft Document 158 for inductor models

## Credits and license

Created by **Kyle Tucker**.

Released under the [MIT License](LICENSE). You're free to use, copy, change and share it, as long as the copyright notice stays with it. The offline map uses Natural Earth and US Census Bureau boundaries (both public domain). The street map is © OpenStreetMap contributors, shown with Leaflet. The fonts are Fredoka and Nunito from Google Fonts (SIL Open Font License).
