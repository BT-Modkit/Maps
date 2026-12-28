# Maps

Custom BATTLETECH maps, packed as mods.

## For BattleTech: Unofficial Community Update (UCU)

Five Solaris VII arenas, made for and tested on UCU 3.2.2-3B. They will not load in the original 1.9.1 game. The zips are too big for the repo's file list, so they are on the [Releases](https://github.com/BT-Modkit/Maps/releases) page.

| Download | What it is |
| --- | --- |
| [FactoryGrand-1.1.0.zip](https://github.com/BT-Modkit/Maps/releases/download/factory-grand-1.1.0/FactoryGrand-1.1.0.zip) (110 MB) | Marik: The Factory, Grand. A wrecked indoor plant with falling cranes, weak floors, jamming elevators, old ammunition, exploding tanks and magnetic zones. Includes the career contracts (FactoryRoyale). |
| [ColiseumGrand-1.0.0.zip](https://github.com/BT-Modkit/Maps/releases/download/coliseum-grand-1.0.0/ColiseumGrand-1.0.0.zip) (230 MB) | Steiner: Steiner Coliseum, Grand. A longer Coliseum with Roman stands, a crowd and a city skyline, with moving walls, hidden mines, artillery, floods and lightning. Includes the career contracts (ArenaMatches). |
| [IshiyamaGrand-1.1.0.zip](https://github.com/BT-Modkit/Maps/releases/download/ishiyama-grand-1.1.0/IshiyamaGrand-1.1.0.zip) (332 MB) | Kurita: Ishiyama, Grand. Four tunnel maps, one picked at random per match, with no sensors out of sight and traps run by the level bosses. Includes the career contracts. |
| [BorealReachGrand-1.1.0.zip](https://github.com/BT-Modkit/Maps/releases/download/boreal-reach-grand-1.1.0/BorealReachGrand-1.1.0.zip) (421 MB) | Davion: Boreal Reach, Grand. Tundra, forest, desert and swamp versions, one picked at random per match, with bridges that give way, projectors and weather. Includes the career contracts. |
| [JungleGrand-1.0.0.zip](https://github.com/BT-Modkit/Maps/releases/download/jungle-grand-1.0.0/JungleGrand-1.0.0.zip) (100 MB) | Liao: The Jungle, Grand. A jungle arena about 1.6 km across, without a hazards mod. Includes the career contracts. |
| [ArenaMatches-0.1.0.zip](https://github.com/BT-Modkit/Maps/releases/download/coliseum-grand-1.0.0/ArenaMatches-0.1.0.zip) (60 KB) | The career contracts for every arena but the Factory, on their own, for anyone who already has the maps. |

To install, unzip into the game's `Mods` folder and say yes to merging folders. Each arena's zip holds everything the arena needs, its hazards mod included. If you already have `MapKitLoader`, keep the newer one. Mines and old ammunition need UCU's UCP-Munitions mod.

Every arena has two career contracts on offer on every gameworld: a team match (your lance against a rival lance) and a battle royale (one of your 'Mechs against five rivals, who arrive one after another). FactoryRoyale holds the Factory's. ArenaMatches holds the other four arenas' and leaves out any arena you don't have. The contracts need Mission Control and UCP-Starmap, which both come with UCU. Finish or drop open arena contracts and save before removing either mod.

The Coliseum here replaces the shorter [Steiner Coliseum, Moving Walls](https://github.com/BT-Modkit/Maps/releases/tag/coliseum-moving-walls-1.0.0). Don't install the old zip on top of the new one, because it would put back an older ArenaHazards.

Not tested: how hard the contracts are, multiplayer (co-op), and the contracts beside a full list of other mods.

## For BattleTech Extended Tactics (BEX:T)

| File | What it is |
| --- | --- |
| [JungleDuels-1.0.1.zip](JungleDuels-1.0.1.zip) (35 MB) | The Jungle: Arena Duels, for BattleTech Extended Tactics (BEX:T). Solo, duo, lance and battle royale contracts in a Solaris-style jungle arena, on offer on every gameworld. Needs Mission Control (part of BEX:T) and the Flashpoint DLC. |
| [FactoryArena-BEXT-0.2.0.zip](https://github.com/BT-Modkit/Maps/releases/download/factory-arena-bext-0.2.0/FactoryArena-BEXT-0.2.0.zip) (33 MB) | The Factory, with its hazards, a team match and a battle royale on every gameworld. Needs Mission Control and Custom Ammo Categories (both part of BEX:T). |
| [SolarisArenas-BEXT-0.1.0.zip](https://github.com/BT-Modkit/Maps/releases/download/solaris-arenas-bext-0.1.0/SolarisArenas-BEXT-0.1.0.zip) (273 MB) | Steiner Coliseum, Ishiyama (four maps) and Boreal Reach (four settings), with their hazards, and a team match and a battle royale for each on every gameworld. Needs Mission Control and Custom Ammo Categories (both part of BEX:T). |

To install, unzip and put the folders in the game's `Mods` folder. The five SolarisArenas folders belong together. Each zip holds its own readme and credits.

JungleDuels 1.0.1 replaces [1.0.0](JungleDuels-1.0.0.zip), which is kept only for reference. It fixes two faults: you could choose to land anywhere in the arena instead of at your gate, and a contract could vanish from the list. To update, replace the `JungleDuels` folder.

SolarisArenas and FactoryArena work side by side. Both have been tested only with BEX:T on UCU's newer Unity 7 engine. Not tested: the original game's engine, how hard the contracts are, and multiplayer (co-op).

## Credits and licence

### The Jungle

The Jungle's layout started from the MegaMek team's board of the Solaris VII Jungle arena ([mm-data](https://github.com/MegaMek/mm-data), [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)). The map is an adaptation shared under the same licence, not for commercial use. The contract layouts are based on Mission Control's duels by CWolf and its battle royale by KOS.

### The other Solaris VII arenas

The Coliseum's fighting floor is adapted from the MegaMek team's board of the Solaris VII Coliseum ([mm-data](https://github.com/MegaMek/mm-data), [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)). The adapted layout is shared under the same licence, not for commercial use. Boreal Reach follows the arena map in FASA's Solaris VII box set. The Factory and Ishiyama layouts are original. The Coliseum's crowd pictures are AI-generated.

The UCU Jungle has the same source and licence as The Jungle above. The arena contracts are based on Mission Control's Duo Duel by CWolf and its Battle Royale by KOS.

Each UCU arena zip includes `MapKitLoader` by the UCU team (GPL-3.0, [source](https://github.com/BATTLETECH-Unofficial-Community-Update/Map-Editor)). The map files carry some BATTLETECH game art, which belongs to Harebrained Schemes and Paradox Interactive.

MechWarrior, BattleMech, 'Mech and BattleTech are trademarks of their owners. This is an unofficial fan work.
