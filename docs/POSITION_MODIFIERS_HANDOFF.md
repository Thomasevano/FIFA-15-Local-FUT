# FIFA 15 Local FUT — Position modifiers handoff

Implementation handoff for the position-modifier pack fix completed on 18 August 2026.

## Problem and scope

The full retail consumable catalogue already contained FIFA 15 position-conversion cards in `payload/localfut15/consumable_catalog.json`. The pack-opening path, however, used the smaller in-code `CONSUMABLE_CATALOG`, so those definitions were not eligible for normal pack emission. Copying all rare rows into that compact pool would also make the 20 position definitions disproportionately common.

This fix keeps the full catalogue as the source of truth, adds only pack-eligible position rows to the pack pool, and gives the position family an explicit per-slot chance.

## Position definitions included

All 20 definitions below are Gold/Rare (`quality=gold`, `rareFlag=1`), `packEligible=true`, `applicationSupported=true`, `cardassetid=34`, and `weightrare=20`.

| Conversion | Resource ID | Card subtype | Rating |
|---|---:|---:|---:|
| `LWB → LB` | 5003059 | 91 | 95 |
| `LB → LWB` | 5003060 | 92 | 90 |
| `RWB → RB` | 5003061 | 93 | 95 |
| `RB → RWB` | 5003062 | 94 | 90 |
| `LM → LW` | 5003063 | 95 | 95 |
| `RM → RW` | 5003064 | 96 | 95 |
| `LW → LM` | 5003065 | 97 | 95 |
| `RW → RM` | 5003066 | 98 | 95 |
| `LW → LF` | 5003067 | 99 | 90 |
| `RW → RF` | 5003068 | 100 | 95 |
| `LF → LW` | 5003069 | 101 | 90 |
| `RF → RW` | 5003070 | 102 | 95 |
| `CM → CAM` | 5003071 | 103 | 90 |
| `CAM → CM` | 5003072 | 104 | 95 |
| `CDM → CM` | 5003073 | 105 | 95 |
| `CM → CDM` | 5003074 | 106 | 90 |
| `CAM → CF` | 5003075 | 107 | 95 |
| `CF → CAM` | 5003076 | 108 | 95 |
| `CF → ST` | 5003077 | 109 | 95 |
| `ST → CF` | 5003078 | 110 | 95 |

The catalogue's legacy `sourceMember` value is not used as the semantic family. The server classifies `category=Positioning` as `position`; the native item serializer then emits `consumablesPosition=1` so the PC client can recognize the card as a position consumable.

## Server changes

`payload/localfut15/server.py` now:

1. Builds `POSITION_MODIFIERS_CATALOG` from `FULL_CONSUMABLE_CATALOG`, selecting only `packEligible` rows whose family is `position`.
2. Appends only resource IDs not already present in the compact pack catalogue. This avoids duplicate definitions while leaving the full catalogue available for club filtering and application.
3. Assigns a default `position_modifier_chance` of `0.05`. The value is parsed per pack and clamped to the inclusive range `0.0`–`1.0`; invalid values fall back to the 5% default.
4. Applies that probability independently to each eligible rare consumable slot, not once per whole pack. A generic pack first gives the position family its explicit chance, then prefers a non-position rare definition when the position roll does not succeed.
5. Leaves dedicated `misc_family` packs on their family filter. Their selection is not rerouted through the generic position roll.
6. Uses per-definition `packWeight`/`weightrare` values when present, with family-level fallback weights for older compact rows. The position fallback is `20.0`, matching the source catalogue.
7. Preserves the selected definition's pack weight in the generated item's `weightrare` field.

The selection is soft-unique within a pack: unused resource IDs are preferred, while the picker can fall back to eligible definitions when a pool cannot satisfy another unique choice.

## Configuration

`payload/localfut15/pack_settings.json` explicitly sets:

```json
"position_modifier_chance": 0.05
```

for pack IDs `23` (Consumables Pack) and `24` (Rare Consumables Pack). Other packs inherit the server default unless they provide their own override. A value such as `0.02` or `0.10` changes the chance for each eligible rare consumable slot after restarting the local server.

## Verification and follow-up

The source catalogue was checked for 20 position rows, all 20 pack-eligible, with unique resource IDs and the conversions listed above. The server should also be syntax-checked after any future edits.

The remaining client smoke test is to open packs 23 and 24 in FIFA 15, confirm that a returned position card renders with `consumablesPosition=1`, and apply it to a compatible player. Sampling many packs is required to evaluate the 5% rate; a single pack is not a deterministic guarantee.

Restart the local server after changing `server.py`, `consumable_catalog.json`, or `pack_settings.json`.
