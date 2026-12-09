# Changelog

---

## [1.2.1]

### Added
- Now works on Minecraft 26.4

---

## [1.2.0]

### Added
- Treasure chests in the desert, mesa, jungle, dark oak, mushroom and snowy mineshafts can hold a map to another kind of mineshaft
  - Rare chests in the regular mineshaft can hold a map to the desert, mesa, jungle, dark oak, deep dark or snowy mineshaft
- On Minecraft 26.3, buried mineshaft maps can also lead to this mod's regular mineshaft
- The dark oak mineshaft can now have a mess hall, a prison and a library
- The mushroom mineshaft has a new large dead end with a jail cell
- The chest in the warden's cell in the deep dark mineshaft now holds loot worth the fight

### Fixed
- Chests on Minecraft 26.3 now give full stacks and enchanted items, the same as on older versions
- The pots in the dark oak, deep dark and mushroom mineshafts now hold loot, including pottery sherds
- The desert, jungle, mesa, snowy, nether and regular mineshafts now generate on Forge for Minecraft 1.21 and on early Forge builds for 1.21.1
- Villagers in mineshafts are no longer all masters: they now come at every level, with trades to match
- Chests in the mineshafts that couldn't be opened because of a block above them now open

### Changed
- Now requires Moog's Structure Lib 4.1.0 or newer
- Some of the quartz and gold ore in the Nether mineshaft is now ancient debris
- The Nether mineshaft now generates lower and mostly buried in netherrack, so it no longer breaks through the Nether roof
- Mineshaft advancements now have their own tab, the snowy mineshaft one is renamed "Snow way down", and a new "Jailbreak" advancement rewards looting the warden's prison in a Deep Dark Mineshaft

---

## [1.1.0] - 2026-10-01

### Added
- Three new mineshafts: the dark oak mineshaft, the mushroom mineshaft and the deep dark mineshaft
- Added Minecraft 26.3 support
- Villagers now have a mix of jobs, including unemployed villagers, nitwits and children, and new trades every time
- Armour stands in the regular mineshaft now wear random armour
- Structure preview links in Moog's Structure Lib's config screen
- Mineshafts now sometimes generate entirely underground, with no entrance on the surface
- The mesa mineshaft now sometimes has a surface entrance, with a trial room, a trapped chest and armour stands in gold armour
- An option in Moog's Structure Lib's config screen that replaces vanilla mineshafts with Moog's
  - With it on, some chests hold vanilla mineshaft loot, so loot added by other mods shows up there too
- Advancements for discovering each kind of mineshaft, and a challenge for finding them all

### Changed
- Horses, donkeys, parrots and villagers look different every time a mineshaft generates
- Mineshafts have fewer mobs standing around in them
- The regular mineshaft's bogged spawners are now skeleton spawners
- Every structure has been rebuilt for each Minecraft version it supports, fixing a range of small visual and loading problems
- Mineshaft tunnels no longer adapt the surface terrain. This fixes the large flat areas by mineshaft entrances
- Underground tunnels are now wrapped in stone instead of breaking into caves
- The regular underground mineshaft can now appear in most overworld biomes
- Mineshafts now spread out about as far as vanilla mineshafts, with more tunnels and branches
- Special rooms turn up much more often, but never more than once or twice in the same mineshaft. This includes the warden prison and sculk pit in the deep dark mineshaft, the big rooms in the regular mineshaft, the special crossings in the desert, jungle and Nether mineshafts, the dog room in the snowy mineshaft and the large dead ends in the mushroom mineshaft
- Mineshafts no longer generate on top of vanilla mineshafts
- The regular and mesa mineshafts have fewer tunnel junctions, so they're less of a maze

### Fixed
- Parrots are back in the desert mineshaft room
- Item frames and paintings now appear correctly on every version
- Two rooms in the Nether mineshaft had empty spawners; they now spawn piglin brutes, wither skeletons and blazes
- The minecart chest in the jungle mineshaft now has treasure in it
- Cacti, carts and gold piles now appear beside the desert mineshaft's paths
- The suspicious sand in the desert mineshaft now has loot
- The Nether mineshaft's mess hall can now generate
- A few jungle and Nether tunnels that could never generate now do, including the jungle drop shaft

![dark oak mineshaft](https://i.moogsmods.com/images/6f4c3584293d4be886fee57b70f4385f.png)
![deep dark mineshaft](https://i.moogsmods.com/images/9607415efe5c46c0ac3ee565ffc56a20.png)
![mushroom mineshaft](https://i.moogsmods.com/images/33d6390f8e3c476d94ce8835d9175b6c.png)
![underground view of 3 mineshafts](https://i.moogsmods.com/images/92bdc2bed6884456b0d2de4321215ac0.png)
![configuration settings for mmr](https://i.moogsmods.com/images/842f6eb882e9486ea5292d52b66d3cc0.png)

---

## [1.0.3] - 2026-06-22

### Added
- Minecraft 26.2 support (validator and pack format range extended to 1.21–26.2).

### Changed
- Tuned overworld mineshaft spacing for mansion-tier rarity (mineshaft, mesa_mineshaft, nether_mineshaft) based on /locate grid measurements against woodland mansion spacing.

### Fixed
- Restored compatibility with Minecraft 1.21–1.21.4 by fixing item-component shape mismatches the pre-1.21.5 codec rejected:
  - `minecraft:dyed_color` in `snowy_mineshaft` loot now uses the integer form instead of `{"rgb": N}`.
  - `minecraft:written_book_content` page text in `jungle_mineshaft` special crossings is now JSON-encoded so the strict Component codec accepts it.
  - `minecraft:enchantments` in `mineshaft/intersection_8` and `_9` now uses the flat enchant-ID map instead of the post-1.21.5 `levels` wrapper.
  - Sign messages across 28 NBTs are now JSON-encoded `""` so the `FilteredText<Component>` codec accepts them.
- `pack.mcmeta` now declares `supported_formats: [48, 107]` so MC 1.21.9+ doesn't reject the pack range.
- Removed a stray evoker spawn egg left in a dispenser in `mineshaft/intersection_8`.

---

## [1.0.2] - 2026-06-19

### Changed
- Surface mineshaft entrances now spawn on flatter ground and blend cleanly into it, so no more thin shelves or slope overhangs.
- Nether mineshafts now blend into the netherrack, with only their entrance carved open.
- Tuned mineshaft spacing to keep generation frequency consistent.

### Fixed
- Fixed a bunch of small bugs.

---

## [1.0.1] - 2026-06-10

### Added
- Snowy mineshafts now generate a surface entrance building that descends into the tunnels, with its own entrance loot including dyed and enchanted leather boots for crossing the mineshaft's powdered snow.

### Changed
- Snowy mineshafts now spawn on relatively flat terrain so the surface entrance sits cleanly, and their underground pieces are buried rather than carved into the ground.

---

## [1.0.0] - 2026-06-10

First alpha release of Moog's Mineshafts Reimagined.

### Added
- Six biome-specific reimagined mineshafts: base (taiga and similar overworld biomes), desert, jungle, mesa, snowy, and nether.
- Hand-built jigsaw tunnels and rooms made from vanilla blocks and entities, with loot, mob spawners, and feature rooms.
- Themed loot variants for supply barrels, miner chests, and treasure so containers vary between rooms, plus vaults and trial spawners.

---
