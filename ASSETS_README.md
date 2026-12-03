# Game asset pack: guide for the AI developer (Gemini)

This pack holds the art and content data for the Hebrew open-world Action-RPG. Every file has a clear English name, so you can match images to game entities automatically.

All PNGs are pixel art. Draw them with `image-rendering: pixelated` (CSS) or with smoothing turned off on the canvas, so they stay sharp when scaled.

> In this repository: images are in `src/assets/game/` (paths in the JSON already start with `/src/assets/game/`), the database is `src/data/game_database.json`, and the raw data is in `src/assets/game/data/`. Below, `assets/` means `src/assets/game/`.

## Folder map
| Folder | What's inside | Naming pattern |
|---|---|---|
| `assets/characters/` | The 3 player classes, 192px | `warrior.png`, `mage.png`, `guardian.png` (32px originals in `32px/`) |
| `assets/characters/` (skins) | 30 player looks: 3 classes × 5 races (human, elf, dwarf, orc, draconian) × 2 genders, 192px | `<class>_<race>_<gender>.png`, e.g. `warrior_elf_female.png` |
| `assets/npcs/` | 16 town NPCs (shopkeepers, guards, villagers), 128px | `npc_blacksmith.png`, `npc_alchemist.png`, `npc_teleport_keeper.png` … |
| `assets/monsters/` | One image per monster (765), 128px | `<monster_id>.png`, e.g. `goblin.png`, `adult_red_dragon.png` |
| `assets/bosses/` | The 10 zone bosses, 192px | `boss_zone01_worg.png` … `boss_zone10_ancient_gold_dragon.png` |
| `assets/pets/` | 30 companion pets, 128px | `pet_wolf.png`, `pet_golden_dragon.png` … |
| `assets/equipment/` | 6 slots × 10 material tiers, 128px | `<slot>_<material>.png`, e.g. `sword_iron.png`, `helmet_dragon.png` |
| `assets/equipment/` (weapons) | 6 more weapon types × 10 materials: axe, mace, spear, staff, dagger, bow | `<type>_<material>.png`, e.g. `axe_steel.png`, `staff_celestial.png` |
| `assets/bosses/` (extra) | 20 mini-bosses (2 per zone), 192px, and 5 world bosses, 256px | `miniboss_zone03_slime_queen.png`, `worldboss_shadow_lord.png` |
| `assets/animations/walk|attack|hurt/` | A 4-frame strip for every character, NPC, pet, boss and monster (frames side by side) | `<sprite_name>_walk.png`, e.g. `goblin_attack.png` |
| `assets/animations/effects/` | 10 spell and hit effects, 8 frames of 96px | `fx_slash.png`, `fx_fireball.png`, `fx_lightning.png`, `fx_heal.png`, `fx_teleport.png` … |
| `assets/animations/animations.css` | Ready CSS animations: idle, walk, attack, hit, death, elite glow, boss pulse, pet hop, loot shine, sprite-sheet player | classes `.anim-idle`, `.anim-attack`, `.fx` … |
| `assets/icons_svg/<slot>/` | Colored SVG UI icons, one per rarity | `<slot>_<name>_<rarity>.svg`, e.g. `sword_broadsword_epic.svg` |
| `assets/library/` | Extra raw 32px tiles: more monsters, all weapons, potions, gold, rings, world-map tiles (floor, walls, trees, water, doors, shops), spell effects, character paperdoll layers | descriptive English names |
| `game_database.json` | All the game data, linked to the images | see below |
| `data/` | The full raw SRD data plus CSV tables | |

Slots: `sword, shield, helmet, armor, gloves, boots`.
Materials (tier 1→10): `wood, iron, bronze, steel, silver, mithril, adamantine, obsidian, dragon, celestial`.
Rarities (tier 1→6): `common, uncommon, rare, epic, legendary, mythic` (Hebrew: רגיל, משופר, נדיר, אפי, אגדי, מיתולוגי).

## game_database.json
- `zones[10]`: `name_he`, `levels` [min,max], `boss` (monster id), `monsters[]`
  - each monster has: `id`, `name_en`, `type`, `level`, `hp`, `armor_class`, `str/dex/con/int/wis/cha`, `xp`, `attacks`, `is_elite`, `is_boss`, `image` (path to the PNG)
  - `image_match`: `exact` means the art shows that creature. `approx` means a close relative. `type_placeholder` means a creature of the same kind (swap it later if you like).
- `pets[30]`: `name_he`, `rarity_he`, `image`
- `classes[3]`: `class`, `name_he`, `image`
- `player_skins[30]`: `class`, `race`, `gender` (+ Hebrew names), `image`
- `races[5]`: `name_he`, `bonus`
- `npcs[16]`: `id`, `name_he`, `image`
- `zones[].monsters` now hold 765 monsters (334 from the SRD + 431 extras with `source: "extra"`, whose stats are generated from their level)
- `mini_bosses[20]`, `world_bosses[5]`: `name_he`, `zone`/`level`, `hp`, `attack`, `image`
- `weapon_types.<axe|mace|spear|staff|dagger|bow>.by_material[10]`
- `animations`: paths to the CSS file, the strips and the effects
- `equipment_slots.<slot>.by_material[10]`: `material`, `material_tier`, `image`
- `materials[10]`, `rarities[6]` (with `stat_multiplier`)
- `srd_base_items`, `srd_magic_items`: names and stats you can use as inspiration for item generation

Elite monsters (`is_elite: true`) use the same image as the normal version. Show them as stronger and glowing with a CSS filter, such as `drop-shadow(0 0 6px gold) saturate(1.4)`, and scale them ×1.2.

Credits: see `LICENSES.md`. A credits screen with that text is required.

## Animated characters and monsters (`src/assets/game/animated/`)

Real frame-by-frame sprite sheets (walk, attack, hurt/death in 4 directions) plus a ready canvas engine in `src/game/anim/`.
- `characters/<warrior|mage|guardian>/{idle,walk,attack,hurt}.png` + `characters.json`
- `monsters/<id>/{walk,attack,death}.png` + `monsters.json` (21 monsters, Hebrew names inside)
- Every sheet is a grid: columns = frames, rows = directions (up, left, down, right). Draw ONE frame at a time, never the whole image.
- Playable demo: open `/demo.html` in the dev preview. Engine usage: `src/game/anim/README.md`.
