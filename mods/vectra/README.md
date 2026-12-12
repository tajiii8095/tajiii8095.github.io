---
layout: default
title: VECTRA Systems
description: Passenger information system for Euro Truck Simulator 2
---

# VECTRA Systems

VECTRA Systems is an all-in-one passenger information system for coaches in Euro Truck Simulator 2. It adds working LED destination signs, a driver terminal and a navigation display. All of them show live data from your current bus job. It was made mainly for the **Iveco Evadys** mod, and it also works with the coaches from the **Coaches DLC**.

### Features

**LED destination signs**
- **Iveco Evadys:** the destination is on the top line and the upcoming stops scroll on the bottom line.
- **Scania Touring, MAN Lion's Coach and Volvo 9700 (Coaches DLC):** VECTRA LED automatically replaces the stock LED destination sign while the mod is active. You don't need to buy anything in the service. The sign is brighter than on the Evadys so it stays readable in daylight.
- Iveco Evadys panel text options: **DLC text** or **VECTRA LED**.

**Driver terminal**
- **Iveco Evadys:** a terminal with a ticket validator, in the *Dashboard Sets* slot.
- **Coaches DLC buses:** a display-only terminal (about 10″) on a short mount on the dashboard, in the *Dashboard Sets* slot. It sits next to the driver and faces the driver.
- The terminal shows the line, destination, stop list with planned times, passengers getting off and the remaining distance.

**Navigation display**
- On the Scania, MAN and Volvo, the second page of the built-in GPS screen shows the VECTRA line overview. The Volvo mph dashboard is supported too.

**In-game menu (Ctrl + Alt + F10)**
- Live preview of the LED sign.
- Line number setting, either automatic from `linky.txt` or your own.
- Text shown on the sign when you have no job.
- **Test line** button: runs a sample line 745 Bratislava AS – Žilina AS without a job, so you can check the signs and terminal without starting a bus job. **Next stop >** steps through the line.

### Requirements

- Euro Truck Simulator 2 (tested with 1.62)
- **Coaches DLC**, for the Scania, MAN and Volvo parts
- **Iveco Evadys** mod, for the Evadys parts
- Windows 64-bit (the plugin is a DirectX 11 DLL)

### Installation

1. Copy `vectra_systems.scs` to `Documents\Euro Truck Simulator 2\mod` and enable it in the Mod Manager. Place it above other bus and dashboard mods.
2. Copy `vectra_led_v1.1.dll` to `<ETS2 folder>\bin\win_x64\plugins` and create the `plugins` folder if it doesn't exist.
3. Delete any older `vectra_led_*.dll` from that folder. Keep only one version.
4. When the game starts it shows the advanced SDK features dialog. Confirm it.

### Replaces these older mods

`vectra_led`, `drvterm_mod`, `drvterm_mod_NEW`, `coachline_nav_display`.

Disable or remove them.

### Compatibility notes

- The mod overrides the Coaches DLC destination sign definitions and the GPS dashboard UI files for the Scania, MAN and Volvo. Other mods that change the same files will conflict, and the one higher in the mod list wins.
- The terminal uses the *Dashboard Sets* slot, so you can have either the terminal or the stock dashboard set installed.
- If a saved bus used an item from an older version, the game may remove it when loading. Just pick it again in the service.

### Credits

- **Mod, models and plugin:** Matej
- **Plugin libraries:** Dear ImGui and MinHook (see `THIRD_PARTY.txt`)
- **SCS Software:** Telemetry SDK and Coaches DLC
