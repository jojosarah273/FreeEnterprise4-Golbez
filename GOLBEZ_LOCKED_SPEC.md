# Golbez Locked Specification

**Status: locked.** This is the authoritative specification for the Golbez replacement. Do not change these regions casually.

## Version label

In-game title/ending text displays **`4.6.0-Golbez`** via
`version.DISPLAY_VERSION_STR`. The internal `version.VERSION_STR` remains
`4.6.0.open` so seed derivation, binary flag compatibility, and metadata
remain stable.

## Canonical build

| Item | Value |
|---|---|
| ROM | `golbez_exact_playable.sfc` |
| SHA-1 | `66b892db70fbdb1b2368921c825821639e89f32e` |
| SHA-256 | `3ab8a0807dd389d88cb47b151b5700373e5e33fd0fb1763ea2f6e76ffa5b9288` |
| Flags | `Onone Kmain Pnone Crelaxed/only:cecil,golbez/Cstart:golbez Tvanilla Svanilla Bvanilla Evanilla Gnone/-vanilla:fashion` |
| Quickstart | yes |
| Verifier | `python3 verify_golbez_lock.py` |

## Non-negotiable rules

1. Battle sheet at `0x0D6800` must be exactly `golbez_reference/battle_sheet_G.bin`.
2. Battle palette at `0x0E7EA0` must be exactly `golbez_reference/battle_pal_G.bin`.
3. `CharTileTbl` at `0x6F961` and `CharAnimPoseTbl` at `0x9FB81` must remain vanilla.
4. Do not re-enable `$f077`, special-pose, or idle-timer hacks. They break the battle sprite.
5. Field/map sprite and portrait must use the locked field/portrait blobs. Do not replace them with the battle-reference map/portrait data.
6. `0x0AB307` must be `0x03`.
7. Stats/items/names/spells must use the locked blobs.
8. Do not recolor, "improve", or regenerate a locked blob without a new verified capture.
9. Job `0x0D` must have no White links (`0x09FE04 = FF`, `0x0A7FC9 = FF`) and actor `0x13` must map to job `0x0D` (`0x1089A4 = 0D FF`).
10. Every slot assigned Golbez must use fashion code `0` (normal CHR bank + normal job palette). Never give Golbez an alternate palette.
11. Golbez must be able to equip all rings and the Zeus Gauntlet. The shared equip chart for `Strength`/`Zeus` (`0x7A556`) must keep job `0x0D` enabled.
12. Paladin Cecil must use `pc0` (`0x0AB303 = 00`). This is an approximation using the closest existing character palette; all eight map palettes remain vanilla except `pc3` (Golbez).
13. Golbez’s level-up pointer must point at `levelup_G.bin` (`0x7B524 = 6F C3`), not FuSoYa’s level-50 pointer. The custom table must keep Cecil’s EXP thresholds at matching levels.
14. White Robe must use the dedicated chart at `0x7A56A` (`2C 03`); Golbez must not be able to equip it. Staves that share the old chart must remain unaffected.
15. Golbez equipment policy: swords (including dark swords), axes, dark heavy armor/helm/gauntlets/shield, rings, and Zeus Gauntlet are allowed. Rods, staves, bows, arrows, hammers, spears, and daggers are denied. Do not restore those equip-chart bits.

## Locked data regions

All addresses are ROM offsets in the generated 2 MB ROM.

| File | Address | Size | Purpose |
|---|---:|---:|---|
| `battle_sheet_G.bin` | `0x0D6800` | `0x800` | Golbez battle sheet, normal 4bpp |
| `battle_pal_G.bin` | `0x0E7EA0` | `0x20` | Golbez battle palette |
| `working_map_sheet.bin` | `0x0DA700` | `0x300` | Golbez field sprite |
| `working_portrait.bin` | `0x0EE740` | `0x180` | Golbez portrait |
| `working_portrait_pal.bin` | `0x0687A0` | `0x30` | Portrait palette bank |
| `working_map_pal.bin` | `0x068030` | `0x10` | Map sprite palette |
| `working_map_pal_dup.bin` | `0x0680E0` | `0x10` | Duplicate map palette slot |
| `levelptr_G.bin` | `0x07B524` | `0x02` | Level-up pointer to custom Golbez table (`6F C3`) |
| `charitem_G.bin` | `0x079070` | `0x1B90` | Items, equipment, names, char props |
| `item_name_G.bin` | `0x078276` | `0x09` | Abyss/custom item name text |
| `spells_G.bin` | `0x07C700` | `0x220` | Learned/initial spell lists |
| `levelup_G.bin` | `0x07C400` | `0x100` | Custom Golbez level table, levels 30–69 |
| `stats_G.bin` | `0x07AA80` | `0x20` | Golbez stats |

Also:

```text
0x0AB307 = 0x03
```

## Base equipment

When Golbez is recruited, both the `actor(#Fusoya)` block and the actor-0x13
initial-equipment row give him a deliberately incomplete base kit:

- right hand: Darkness Sword
- head: Darkness Helm
- body: Darkness Armor
- arms: empty
- left hand: empty

The initial-equipment row at `0x7AB00 + 18*7` is `6F 83 00 17 00 00 00`.
Do not restore the old Wizard Hat / Sorcerer Robe / Diamond Ring / Abyss
starter set. Also audit the other initial-equipment rows: none may reference
the repurposed Void/Abyss item IDs, or a character can spawn with gear they
cannot equip.

## Void and Abyss equipment

The following equipment replaces the listed old item IDs. All entries are
rewritten names/attributes, not aliases.

### Void set

| Item | ID | Tier | Price | DEF | MDEF | MEVA | Bonus |
|---|---:|---:|---:|---:|---:|---:|---|
| Void Helm | `0x71` | 4 | 10,000 | 9 | 4 | 2 | +WIS |
| Void Armor | `0x8E` | 4 | 25,000 | 16 | 6 | 2 | +STR |
| Void Gauntlet | `0xA1` | 4 | 8,000 | 7 | 3 | 2 | +WIS |
| Void Sword | `0x3D` | 6 | 80,000 | ATK 110 | HIT 95 | — | — |

### Abyss set

| Item | ID | Tier | Price | DEF | MDEF | MEVA | Bonus |
|---|---:|---:|---:|---:|---:|---:|---|
| Abyss Helm | `0x6D` | 5 | 35,000 | 12 | 8 | 5 | +WIS |
| Abyss Armor | `0x8F` | 5 | 65,000 | 25 | 10 | 6 | +STR |
| Abyss Gauntlet | `0xA9` | 5 | 25,000 | 10 | 7 | 4 | +WIS |
| Abyss Sword | `0x20` | 8 | 190,000 | ATK 160 | HIT 99 | — | +STR |

All eight items are dark-element equipment, use the shared dark-knight equip
chart, and are equippable by DK Cecil and Golbez. Old item IDs replaced:
Paladin Helm, Iron Helm, Leather Armor, Gaea Robe, Silver Gauntlet, Silver
Ring, Silver Sword, Ancient Sword.

## Non-blob Golbez patches

These tables are outside the locked blobs, but are required for Golbez to
behave correctly. They are applied from `LOCKED_MANIFEST.json` by
`FreeEnt/golbez_lock.py` and checked by `verify_golbez_lock.py`.

| Name | Address | Data | Purpose |
|---|---:|---|---|
| `job_0d_spellset_white` | `0x09FE04` | `FF` | Remove White from playable job `0x0D` |
| `job_0d_menu_white` | `0x0A7FC9` | `FF` | Remove the menu's White magic entry |
| `actor_family_golbez` | `0x1089A4` | `0D FF` | Actor `0x13` dynamic field sprite -> job `0x0D` (locked Golbez map sheet) |
| `player_palette_pcecil` | `0x0AB303` | `00` | Paladin Cecil uses existing character palette `pc0` (closest available approximation) |

## Locked vanilla regions

These must match vanilla FF2 US. The generator verifies them after applying Golbez data.

| File | Address | Size | Meaning |
|---|---:|---:|---|
| `locked_tiletable.bin` | `0x06F961` | `0x100` | `CharTileTbl` |
| `locked_animtable.bin` | `0x09FB81` | `0x100` | `CharAnimPoseTbl` |
| `locked_f077.bin` | `0x016064` | `0x02` | `$f077` threshold (`0F 90`) |
| `locked_phase_gate.bin` | `0x01636A` | `0x02` | Idle phase gate |
| `locked_phase_timer.bin` | `0x01636F` | `0x03` | Idle phase timer |

## Exact stats

`stats_G.bin` / `0x7AA80`:

```text
93 0D 1E 00 00 00 00 9B 0B 9B 0B E6 00 E6 00
1E 14 21 1E 19 00 00 00 1A DF 01 00 10 00 1A DF 01
```

Decoded:

- axtor `0x13` + flags
- job `0x0D`
- level 30
- HP / max HP: 2971
- MP / max MP: 230
- STR 30, SPD 20, STA 33, INT 30, SPR 25

Level-up:

- `0x7B524` = `6F C3` (points to the custom table at `0x7C400`)
- `0x7C400:0x7C500` is the custom Golbez table for levels 30–69.
- EXP thresholds match Paladin Cecil at the same level (so level 50→51 costs the same ~63,917 EXP).
- HP/MP/stat growth uses Cecil’s records for levels 30–49 and FuSoYa’s records for levels 50–69.

## Names, spells, equipment

These are contained in the locked blobs:

- `charitem_G.bin` (`0x79070:0x7AC00`) includes attack/item properties, item misc data, character/class names, character props, and equipment data.
- `spells_G.bin` (`0x7C700:0x7C920`) includes learned and initial spell lists.
- Golbez's starting black magic includes Fire 1-3, Ice 1-3, Lit 1-3, Venom, Virus, and Warp; learned spells are Psych 32, Drain 35, Quake 42, Meteo 55, Nuke 60.

Do not hand-edit individual values; replace the whole locked blob only through a verified manifest update.

## Build-time guard

`FreeEnt/golbez_lock.py` (called by `FreeEnt/generator.py` after all randomizer patches):

1. Verifies each reference file against its `LOCKED_MANIFEST.json` size and SHA-256.
2. Writes every locked blob and verifies each write.
3. Sets `0x0AB307 = 0x03`.
4. Verifies the locked vanilla tables/timer bytes.
5. Raises `RuntimeError` on any mismatch.

`golbez_reference/LOCKED_MANIFEST.json` is the single source of truth: no locked address is hardcoded anywhere else. `apply_golbez_reference.py` (ROM repair tool) reads the same manifest.

## Verification

```sh
python3 verify_golbez_lock.py
python3 verify_golbez_lock.py path/to/generated.sfc
```

Expected:

```text
PASS: reference blobs match LOCKED_MANIFEST.json
PASS: <rom> contains every locked Golbez region
PASS: exact reference build sha1 66b892db70fbdb1b2368921c825821639e89f32e
```

## Change protocol

Note: any change to the flag vocabulary (`FreeEnt/flagspec.txt`) changes the
binary flag layout embedded in every generated ROM, which re-flows the
shuffled patch area and re-baselines the canonical build hash — even when the
locked regions themselves are untouched. Text flag strings remain compatible.

If the locked result must change intentionally:

1. Produce a new verified reference capture.
2. Replace the relevant `golbez_reference/*.bin` files.
3. Recompute `LOCKED_MANIFEST.json` sizes and SHA-256 hashes.
4. Update `EXPECTED_BUILD_SHA1` in `verify_golbez_lock.py`.
5. Rebuild with the canonical flags.
6. Run the verifier and test battle/field/portrait/stats/spells.
7. Update this document.

## Regression symptoms

| Symptom | Likely cause |
|---|---|
| Battle sprite garbled | tile/animation table not vanilla, or wrong battle sheet/palette |
| Wrong pose layout | old `$f077`/Golbez-block hacks re-enabled |
| Field sprite wrong | wrong field blob, map palette, or `0x0AB307` |
| Portrait wrong | wrong portrait/portrait-palette blob |
| Only Cecil playable | wrong flags; use `only:cecil,golbez/Cstart:golbez` |
| Stats/spells/equipment wrong | locked data overridden after generation |
| Level-up behavior wrong | wrong level pointer/level-up blob; Golbez must read the custom table at `0x7C400` |
| Golbez appears as Mini out of party | actor `0x13` family row points at job `0x0E` (sprite `0x0E` = Mini) instead of `0x0D` |
| White magic entry remains in menu | job `0x0D` White links not cleared (`0x09FE04` / `0x0A7FC9`) |
| Golbez has different palettes in different slots | fashion code for actor `0x13` is not `0`; see `FIXED_FASHION_CODES` in `character_rando.py` |
| Golbez cannot equip Strength Ring or Zeus Gauntlet | shared equip chart `0x7A556` is missing the job `0x0D` bit |
| Paladin Cecil is black or Golbez-blue | `PlayerPalTbl` for job `0x09` is not `00` (`pc0`) |
| Golbez can equip White Robe | White Robe no longer points at chart 13 or chart 13 has the job `0x0D` bit set |
| Golbez can equip rods/staves/bows/arrows again | equip-chart bits in charts 2/10/11/12/19/22/29 were restored |
