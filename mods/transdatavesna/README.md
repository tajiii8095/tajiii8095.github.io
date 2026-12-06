# Coachline NAV panel

A line information panel for the **Scania Touring** in Euro Truck Simulator 2. On the navigation display it shows the line number, destination, delay, time to departure, remaining kilometres and a list of stops. The data comes from Coachline telemetry.

> **This is an add-on for the mod [Coachline: LED destination board](https://github.com/dima-au/ets2-coachline-led) by dima-au.**
> It is built on top of it and does not work without it: the telemetry shown on the panel comes from its plugin `coachline_telemetry.dll`. Install the original mod first (see Requirements).

The package consists of **1 plugin and 2 mods**:

| File | Type | Version | What it does |
|---|---|---|---|
| `coachline_nav.dll` | Plugin | 0.8.0 | Receives telemetry, calculates the delay and draws the panel into the display texture |
| `coachline_nav_display.scs` | Mod 1 | 0.1 | Changes the Scania Touring 2023 GPS display and adds the `coachline_nav` texture to it |
| `drvterm_mod_NEW.zip` | Mod 2 | 0.4 | Adds a 7" driver terminal that also shows the panel |

---

## What the panel shows

- line number (`Line …`) and destination stop,
- delay: **ahead**, **on time** or **delayed**, including the number of minutes,
- `Departs in … min`, i.e. how many minutes are left until departure,
- `… km left`, i.e. the remaining distance,
- list of stops with planned arrival and departure times,
- status icons,
- `No bus job` when you have no active bus job, and `Waiting for Coachline telemetry...` until the first packet arrives.

## Requirements

- Euro Truck Simulator 2 with the **Coaches** DLC, **Scania Touring** vehicle.
- The game must run on **DirectX 11**. With OpenGL the hooks are not installed and the panel is not shown.
- **Required: the original mod [dima-au/ets2-coachline-led](https://github.com/dima-au/ets2-coachline-led)** (ETS2 1.62, Coaches DLC), which contains:
  - the mod `coachline_led_panel.scs` (LED destination board),
  - the plugin `coachline_telemetry.dll`, which sends data about the current job. The `coachline_nav.dll` plugin reads the UDP port from `game.log.txt`.
  - Download it from [Releases](https://github.com/dima-au/ets2-coachline-led/releases/latest) or the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3842891585).

## Installation

0. First install the original mod [Coachline LED](https://github.com/dima-au/ets2-coachline-led) and its plugin `coachline_telemetry.dll` following its instructions (the plugin goes into `…\bin\win_x64\plugins\`).
1. **Plugin:** copy `coachline_nav.dll` into the game's `plugins` folder:
   `…\Euro Truck Simulator 2\bin\win_x64\plugins\`
   (create the `plugins` folder if it does not exist).
2. **Mod 1:** copy `coachline_nav_display.scs` into
   `Documents\Euro Truck Simulator 2\mod\`
3. **Mod 2:** copy `drvterm_mod_NEW.zip` into the same `mod` folder. It is a ready-made package, do not unpack it.
4. Enable both mods in the Mod Manager. Put `coachline_nav_display` **above** any other mods that change the Scania Touring display.
5. Start the game and confirm loading the plugin. If everything went well, the log `coachline_nav.log` is created (see Troubleshooting).

## Usage

1. Take a bus job and set the line (see Settings).
2. **Mod 2:** buy **Driver terminal (Coachline)** for 250 € in the accessory shop, into the *Hanging items (toyhang)* slot. It needs no separate slot.
3. The panel is shown on the navigation display and on the driver terminal.

## Settings

The file `coachline_nav.ini` is located in `Documents\Euro Truck Simulator 2\`. All entries are optional.

| Key | Meaning |
|---|---|
| `hooks` | `0` completely disables the D3D11 hooks (the panel is then not drawn) |
| `createtex`, `present`, `present1`, `mt` | enable or disable individual hooks and the multithread D3D11 protection (`mt`) |
| `show_delay` | shows or hides the delay information |
| `delay_nav` | the delay is calculated from navigation (driving time to the destination) instead of the timetable |
| `delay_offset` | delay offset in minutes |
| `speed_factor` | correction of the average speed used in the estimate |
| `later_km_adjust` | correction of the kilometres of the later parts of the route |
| `line` | manual override of the line number |

Otherwise the line number is looked up in these sources (in this order, according to the plugin log):
`Documents\Euro Truck Simulator 2\coachline\settings.txt` (`own_line=`, `line=`), `live_trace.txt` and `game.log.txt`.

## Troubleshooting

- **Logs:** `Documents\Euro Truck Simulator 2\coachline_nav.log`. It contains the plugin version, hook status, the telemetry port found and the number of received packets.
- **"Waiting for Coachline telemetry…"**: telemetry was not found. Check that the original Coachline LED mod and its plugin `coachline_telemetry.dll` are installed, and look for its port in `game.log.txt`.
- **The panel does not appear**: make sure the game runs on DirectX 11 and that the log contains `nav texture captured`. If not, try disabling individual hooks in `coachline_nav.ini`.
- **The display stays original**: another mod overrides `ui/dashboard/scania_touring_23_gps.sii`. Move `coachline_nav_display` higher in the load order.
- **The terminal is blank**: its screen uses the `coachline_nav` texture from mod 1, so both mods and the plugin must be enabled.

## Package contents

**`coachline_nav_display.scs`**
- `ui/dashboard/scania_touring_23_gps.sii`: display layout (map, speed limit, parking camera and the new `nav_panel` layer),
- `material/ui/dashboard/coachline_nav.(dds|tobj|mat)`: 1024×576 panel texture the plugin draws into,
- `manifest.sii`, `description.txt`.

**`drvterm_mod_NEW.zip`**
- `def/vehicle/bus/scania.touring_23/accessory/toyhang/drvterm.sii`: accessory definition (250 €, aftermarket),
- `vehicle/bus/scania_touring_23/accessory/drvterm/drvterm_int.(pmd|pmg)`: 3D model of the terminal,
- `automat/…`: materials (screen with the `coachline_nav` texture, metal, plastic),
- `manifest.sii`, `description.txt`.

## Notes

- The description of mod 1 also mentions `coachline_overlay.py --nav` (an external overlay). That file is not included in the package.
- Plugin version: 0.8.0 (built on 29 Nov 2026).

## Credits

- **dima-au**: author of the original mod and telemetry plugin [ets2-coachline-led](https://github.com/dima-au/ets2-coachline-led) this package is built on (Telegram: [t.me/Dima_au](https://t.me/Dima_au)).
- This package is not affiliated with SCS Software or FlixBus.
