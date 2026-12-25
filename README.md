# SkySaga Alpha 10 · Build 36731

This is my unofficial server and client build for SkySaga: Infinite Isles. I’ve stopped maintaining it. If you’d like to pick up where I left off, the four areas below are where I’d start.

## What still needs testing

**I haven’t verified drop rates, combat stats or world generation against the original Alpha 10. I also haven’t tested the new tools in-game.**

| Area | What to check |
| --- | --- |
| Drop rates | Record how often enemies and chests give each item, how many drop and how often rare rewards appear. Keep results separate by enemy, chest type and difficulty. |
| Combat stats | Compare damage, enemy health, armor, stamina costs and hits to defeat an enemy using the same gear and target. |
| World generation | Compare fresh islands with original Alpha 10 footage or maps. Check terrain, biome boundaries, caves, roads, settlements, dungeon layouts and spawn locations. Some layouts were reconstructed. |
| Added tools | Test each tool on a disposable world. Check permissions, targeting and whether edits survive a save and reload. |

## What I worked on

- **Multiplayer and saves.** Separate server and client launchers, local hosting, room codes, player accounts, island permissions and backups.
- **Islands and exploration.** Home islands, the Community Hub, generated Explore maps, caves, roads, encounters, island re-entry and lost loot recovery.
- **Items and combat.** Mining, crafting materials, inventory sorting, hand and loadout controls, armor, stamina and creature behavior.
- **Quests and progression.** Quest tracking and turn-ins, daily activities, Mastery paths, Expert quests and Atlas access to reconstructed Arctic, Desert, Forest and Jungle endgame dungeons with bosses and Master chests.
- **In-game tools.** Edit Wand, Voxel Brush, Inspector Lens, Command Slate, Teleport, Summoner, Fork Rod and Gimbal Orb.

## What was checked

The clean ZIP was extracted and all 1,452 files matched their checksums. In a local test, the server created a new world, a test client registered an owner account over localhost, and the server saved and shut down normally. This test stopped before launching the game and did not cover online multiplayer.

Separate server tests covered selected quest, boss and reward flows. A successful reward claim tells us the item can be awarded. It tells us nothing about how often it should drop.

## Credits and license

This project builds on [EDITz’s SkySaga emulator](https://github.com/EDITzDev/SkySaga) (copyright © 2024 EDITz). My original code contributions are available under the [MIT License](LICENSE). The original SkySaga client, game data, artwork, audio and other third-party materials remain subject to their respective owners’ terms.
