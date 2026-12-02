# Content catalogs

`content/` holds the item, species, background, class and spell definitions as JSON.
`registry.LoadDir` reads them into a registry set at startup. No Go file defines an
entry, so adding or correcting one needs no rebuild.

## Running with a content directory

`spsq` and `espsq` take `--content-dir`, which defaults to `content` relative to the
working directory. Nothing is embedded in the binaries: run them from the repository
root, or copy `content/` beside the binary, or pass the directory's path.

```
spsq --content-dir /path/to/content
```

Content loads before anything else is built, including when `--load` is given. If the
directory is missing or any file fails a check, the command prints every error and
exits with status 1.

An entry's `Key` must be one of the keys declared in `types`, and a feature it grants
must be registered in Go. New content can use any declared key; a new key or a new
mechanic still needs Go.

## Layout

Paths are relative to `content/`.

| Path | Shape | Shipped entries |
| --- | --- | --- |
| `items/*.json` | Array of `types.ItemTemplate` | 12 armors, 36 weapons including Unarmed Strike |
| `species/*.json` | Array of `species.SpeciesSpec` | Human, High Elf |
| `backgrounds.json` | Array of `background.BackgroundSpec` | Acolyte, Criminal, Sage, Soldier |
| `classes/*.json` | One `class.ClassSpec` per file | Barbarian, Fighter, Wizard |
| `spells/cantrip/*.json` | One `spell.SpellSpec` per file | Fire Bolt |
| `spells/level-1/*.json` to `level-9` | One `spell.SpellSpec` per file | Burning Hands, Magic Missile, Shield, Thunderwave |

Filenames only organize content; an entry's `Key` identifies it. A key defined twice
in a catalog is an error that names both files. `items/`, `species/`, `classes/`,
`backgrounds.json` and `spells/` must exist. Spell level directories can be absent,
but `spells/` may contain nothing else, and a spell's `Level` must match its directory.

## Format

The JSON keys are the Go field names of the spec being decoded, so the spec is the
reference for what a file may contain. A field the spec does not have is an error.
Shipped files write every field, including zero values and `null` pointers.

Values that are not plain JSON are written as strings. The names come from the
`ToString`/`XFromString` functions beside each type.

| Type | Written as | Example |
| --- | --- | --- |
| Keys, schools, effects, triggers, languages | Their string constant | `"spell.fire_bolt"` |
| `types.Stat` | Name | `"intelligence"` |
| `types.ActionCost` | Name | `"bonus_action"` |
| `types.Duration` | Name; `"none"` is the unset value | `"one_minute"` |
| `types.Rarity`, `types.Size`, `types.Alignment` | Name | `"very_rare"`, `"medium"`, `"chaotic_good"` |
| `types.SpellcastingProficiency` | `"none"`, `"half"`, `"full"` | `"full"` |
| `types.AreaShape`, `types.MoveDirection` | Name | `"cone"`, `"away"` |
| `targeting.TargetMode` | Name | `"multi_actor"` |
| `targeting.Filter` | Array of flag names | `["hostile", "self"]` |
| `dice.Die` | Die name | `"d6"` |
| `dice.Dice` | Array of die names, one per die | `["d8", "d8"]` |
| `types.Tags` | Array of tag keys | `["tag.damage.fire"]` |

Spell ranges, area sizes and move distances are in tiles (5 feet each), as the specs
hold them. Weapon ranges and species speed are in feet. Scaling tables are objects
keyed by level: `"DicePerSpellLevel": {"2": ["d6"]}`.

## What the loader checks

Decoding rejects malformed JSON, unknown fields, data after the value, and unknown
enum, die and tag names. The loader then checks that things exist:

- Entry keys, and the keys they reference, are declared in `types`.
- Feature grants name a feature registered in the feature registry.
- A class's eligible spells are in the loaded spell catalog, at the listed level.
- An item's `Category` agrees with its spec: `Weapon` is set only for the weapon
  category and `Armor` only for the armor category.

It does not check value ranges, other combinations of fields, or what a game needs
in order to start.

The loader does not stop at the first problem. It reads every file and returns all
errors together, one per line, each naming its file, entry key and field. A file
that cannot be decoded contributes one error, because nothing after the failure in
that file can be read. An entry that fails a check is not registered, so a class
listing a broken spell also reports that spell as missing. On any error it returns
no registry set.

`TestLoadDir_Shipped` loads the shipped directory and expects each key it lists to be
registered. `make content_check` runs it verbosely and prints a `not covered` line for
every loaded key missing from that list.

## Saves

A save stores keys, not definitions, except for weapon and armor items, which store
their whole template. Before `save.Reconstruct` restores or builds anything, it checks
that the loaded content and the registered features supply everything the save refers
to:

- each actor's classes, and its known and prepared spells;
- its species and background, unless empty or unknown (the demo Goblin's species is a
  label and is skipped);
- its inventory item keys and saved feature keys;
- for each effect, the feature its type spawns and the spell a concentration effect
  names.

Every unresolved reference is reported in one error with the actor's ID. Loading the
save needs a content directory that supplies those entries.

What a content change does to an existing save:

| Change | Effect on a saved actor |
| --- | --- |
| Add an entry | None |
| Remove an entry no saved actor uses | None |
| Remove an entry a saved actor uses | The save does not load |
| Correct a spell, class, species or background | Takes effect on load |
| Add a feature grant at or below the actor's level | The feature is added on load and saved from then on |
| Remove a feature grant | The saved feature stays |
| Correct a weapon or armor | Items already saved keep their saved template; new items use the correction |
| Change an item's `Category` | The save does not load: the saved template no longer matches the entry |

A saved template must also pass the loader's item-kind check. The save version is
still 1. Saves written before the catalogs existed do not load if they hold items,
because templates and effects now write names where they wrote numbers.

## Attribution

This work includes material from the System Reference Document 5.2.1 ("SRD 5.2.1")
by Wizards of the Coast LLC, available at https://www.dndbeyond.com/srd. The SRD
5.2.1 is licensed under the Creative Commons Attribution 4.0 International License,
available at https://creativecommons.org/licenses/by/4.0/legalcode.
