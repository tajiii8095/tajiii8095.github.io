# Volvo FH456 Compatibility layer

**Game version:** Euro Truck Simulator 2 – 1.62.x
**Author:** tajiii8095 (Claude help)

A compatibility patch that makes these Volvo FH4 / FH5 / FH6 mods work together without editing any of them:

- **Low deck chassis addon for SCS Volvo FH4/5/6** by Sogard3 (required)
- **Volvo FH4 LNG + 6x2 Midlift Pack (1.62)** by tajiii8095
- **Low deck FH4/5/6 – raised 5th wheel (+11 cm) addon** by tajiii8095 (optional)
- **VOLVO 56A ADDONS** by Umri20 (optional)

The original mods stay untouched. The patch contains merged versions of the files that two or more of these mods define, so nothing gets lost no matter which mod would normally win.

---

## Files in the download

| File | Who needs it |
|---|---|
| `volvo_fh456_compatibility_layer` | **Everyone.** Works with or without VOLVO 56A ADDONS. |
| `volvo_fh456_compatibility_layer_56a_addon` | **Only if you use VOLVO 56A ADDONS.** Do not enable it without 56A. |

Why two files? ETS2 can't load part of a mod only when another mod is active. To unlock 56A parts on the Low deck chassis, their files have to be overwritten, and without 56A those parts would show up in the shop without models. So that part is in a separate addon.

---

## Load order

Top = highest priority.

1. Volvo FH456 Compatibility layer – VOLVO 56A addon *(only with 56A)*
2. Volvo FH456 Compatibility layer
3. Low deck FH4/5/6 – raised 5th wheel (+11 cm) addon *(optional)*
4. Volvo FH4 LNG + 6x2 Midlift Pack (1.62)
5. VOLVO 56A ADDONS *(optional)*
6. Low deck chassis addon for SCS Volvo FH4/5/6 by Sogard3

Only the compatibility layer (and the 56A addon above it) must be at the top. The order of the other mods doesn't matter.

---

## What the Compatibility layer does

- Cabins l2h1 / l2h2 / l2h3 available on the LNG, 6x2 midlift, Low deck and raised 5th wheel chassis
- Diesel engines on Low deck and raised chassis, default engine D13C460 (fixes the "Engine accessory is missing!" crash on FH4 Low deck)
- Low deck tanks, rear fenders, side skirts, air tanks, rear chassis covers and mudflaps also on the raised 5th wheel chassis
- Low deck FH4 / FH5: stock trailer cables now have a name and icon, so they can be selected next to other cables
- With VOLVO 56A:
  - FH6 Aero front intakes and chassis lights keep both the 56A bumpers and the Low deck aero bumpers
  - FH5 stock rear chassis cover keeps the Low deck and raised chassis
  - FH4 stock trailer cables keep the 1.62 chassis (6x2, 6x2/4, 6x4 …)

## What the 56A addon does

VOLVO 56A ADDONS parts on Low deck and raised 5th wheel chassis:

- **FH6 Aero:** all 56A front intakes / grilles, chassis lights and lower grilles also with the Low deck aero bumpers (Stock Ld / Plastic Ld)
- **FH5:** UM Kelsa and Custom air bars on all Low deck chassis
- **FH4 / FH5 / FH6:** UM rear bumpers (+Cover, Custom v1–v3) on X-Low and X-Low 3.7
- **FH5 / FH6:** rear chassis covers Thor / Centurion / Diva on X-Low and X-Low 3.7
- **FH5 / FH6:** UM fuel tanks 600+340 and 520+315 on X-Low, X-Low v2 and X-Low v2 3.7

---

## Known limitations

- 56A side skirts and side exhausts are not available on Low deck – the Low deck frame is lower and would need its own lowered models.
- 56A fuel tanks are not available on X-Low 3.7 (not enough space on the short wheelbase).
- The UM interiors for FH6 from VOLVO 56A ADDONS are broken in 1.62 even without this patch – this is a problem of the 56A mod itself.

---

## Credits

- **Sogard3** – Low deck chassis addon for SCS Volvo FH4/5/6
- **Umri20** – VOLVO 56A ADDONS (3 UI icons included in the compatibility layer so it also works without 56A)
- **SCS Software** – Volvo FH4 / FH5 / FH6
- **tajiii8095** – LNG pack, raised 5th wheel addon, this compatibility patch

Please do not reupload. Share the original download link.