# Make Mauser Mighty Again

A small STALKER GAMMA addon that rebalances armor penetration (AP) for several rifle rounds, mainly to bring the 7.92x57 Mauser rounds in line with other steel-core ammo.

## Installation

1. Download `Ammo_AP_Rebalance_v1.0.7.zip`.
2. Drag it into the left pane of Mod Organizer 2, or use "Install a new mod from an archive".
3. Enable it and move it to the bottom of the left pane so it overrides other ammo and ballistics mods.

## Changes (v1.0.7)

AP is `k_ap` × 1000 (for example, `k_ap = 0.080` is AP 80, as in GAMMA's own ammo files). Values are in the game's AP scale.

| Caliber | Ammo | Section | Old AP | New AP | Pack price |
|---|---|---|---|---|---|
| 7.62x51 | 7.62x51 NATO AP | `ammo_7.62x51_ap` | 62 | 80 | - |
| 7.62x54R | 7.62x54 AP | `ammo_7.62x54_ap` | 80 | 68 | - |
| 5.56x45 | 5.56x45 AP | `ammo_5.56x45_ap` | 52 | 65 | - |
| 7.62x54R | 7.62x54 7N14 | `ammo_7.62x54_7h14` | 45 | 64 | - |
| 7.92x57 | 7.92x57 AP | `ammo_7.92x33_ap` | 39 | 61 | - |
| 5.45x39 | 5.45x39 AP | `ammo_5.45x39_ap` | 47 | 55 | - |
| 7.62x39 | 7.62x39 M43 | `ammo_7.62x39_ap` | 55 | 42 | - |
| 7.62x54R | 7.62x54 7N1 | `ammo_7.62x54_7h1` | 30 | 40 | - |
| 7.92x57 | 7.92x57 FMJ | `ammo_7.92x33_fmj` | 27 | 37 | 1350 -> 1111 |
| 7.62x54R | 7.62x54 PP | `ammo_pkm_100` | 37 | 35 | - |
| 7.62x51 | 7.62x51 NATO ball (ref) | `ammo_7.62x51_fmj` | 34 | 34 | - |
| 5.56x45 | 5.56x45 FMJ | `ammo_5.56x45_fmj` | 29 | 34 | - |
| 5.45x39 | 5.45x39 FMJ | `ammo_5.45x39_fmj` | 27 | 30 | - |
| 7.62x39 | 7.62x39 FMJ | `ammo_7.62x39_fmj` | 30 | 29 | - |
| 7.62x25 | 7.62x25 Pst | `ammo_7.62x25_ps` | 25 | 27 | 975 -> 800 |
| 9x19 | 9x19 FMJ (ref) | `ammo_9x19_fmj` | 17 | 17 | - |
| 7.62x25 | 7.62x25 LRNPC | `ammo_7.62x25_p` | 8 | 8 | 875 -> 600 |

Sorted by new AP, highest first.

Notes:
- Rows marked (ref) are unchanged stock values, shown for comparison.
- The 7.92x57 rounds use the `7.92x33` section names in GAMMA.
- Only the tungsten-style NATO AP (80) beats the strongest Nosorog (BR class 76) on paper. Distance falloff, difficulty and the global 0.80 factor reduce effective AP further.
- Other pistol and SMG ammo is left untouched.

## Changelog

- v1.0.7: 7.62x25 Pst AP 30 -> 27. Mauser AP 61, Mauser FMJ 37 (pack price 1111). Rifle FMJ: 7.62x39 29, 5.45x39 30, 5.56x45 34. 7.62x54 PP 35.
- v1.0.6: cheaper packs: 7.62x25 Pst 800, 7.62x25 LRNPC 600, 7.92x57 FMJ 900.
- v1.0.5: 7.62x25 Pst AP 25 -> 30.
- v1.0.4: k_ap scale is AP / 1000 (matches GAMMA's `weapon_ammo.ltx`). Do not use v1.0.3, which used the wrong scale.
- v1.0.2: config file renamed to load last.
- v1.0.1: removed the 7.62x39 FMJ and 7.62x51 ball overrides (stock values kept), 7.62x54 PP set to 32.
- v1.0.0: initial release.

## Compatibility

Uses DLTX (`mod_system_*.ltx`), so it should work alongside other mods that don't edit the same ammo sections. Load it after them.

## Tuning

Edit `gamedata/configs/mod_system_zzz_ammo_ap_rebalance.ltx` and change the `k_ap` values.

## Note on the in-game description

The ammo description text in GAMMA is hard-coded (for example "BR4 (39)"), so the inventory still shows the old AP numbers. The real values are used by the damage script. Check them with the GAMMA Hit Analyzer.

## Status

Untested in-game. Feedback and fixes are welcome.
