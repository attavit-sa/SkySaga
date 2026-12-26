# SkySaga Alpha 10 · Build 36731

**[Download SkySaga Alpha 10 for Windows x64 (ZIP)](https://drive.google.com/file/d/1tUg3jtK4JMShnsBnslgt7_X1B2iDqOQc/view?usp=sharing)** · Google Drive · [Login and hosting](#login-and-hosting)

Extract the entire ZIP into a new folder. Keep your existing saves separate. If you see `Installer.exe`, open it and follow `GUIDE.txt`. Otherwise, use `SkySaga Server.exe` to host or `SkySaga Client.exe` to join a friend.

**[Download Creator Tools for build 36731 (ZIP)](https://github.com/attavit-sa/SkySaga/raw/refs/heads/main/SkySaga-Creator-Tools-36731.zip)** · [How to use all three tools with AI](CREATOR-TOOLS.md) · [SHA-256](SkySaga-Creator-Tools-36731.zip.sha256)

Extract `SkySaga-Creator-Tools` next to `SkySaga Server.exe` in a test copy of the game. The tools use the included Windows runtime. If you want a new server with Builder Hub templates, run `BuildTemplates.cmd install` **before the first server start**. It refuses to overwrite existing saves.

This is my unofficial server and client build for SkySaga: Infinite Isles. I’ve stopped maintaining it. If you’d like to pick up where I left off, the four areas below are where I’d start.

**Known limitations.** The UI is incomplete. I haven’t finished fixing the Friends or Guild systems. Their menus may appear even when the underlying features don’t work.

[Debug menu and ranks](#debug-menu-and-player-ranks) · [Build Contest](#build-contest-and-the-builder-hub) · [Game modes](#game-modes) · [Settings](#settings) · [Development issues](#problems-i-ran-into-during-development) · [Discord](#contact)

## What still needs testing

**I haven’t verified drop rates, combat stats or world generation against the original Alpha 10. I also haven’t tested the new tools in-game.**

| Area | What to check |
| --- | --- |
| Drop rates | Record how often enemies and chests give each item, how many drop and how often rare rewards appear. Keep results separate by enemy, chest type and difficulty. |
| Combat stats | Compare damage, enemy health, armor, stamina costs and hits to defeat an enemy using the same gear and target. |
| World generation | Compare fresh islands with original Alpha 10 footage or maps. Check terrain, biome boundaries, caves, roads, settlements, dungeon layouts and spawn locations. Some layouts were reconstructed. |
| Added tools | Test each tool on a disposable world. Check permissions, targeting and whether edits survive a save and reload. |

## Login and hosting

**There’s no separate sign-up page. Each server has its own accounts and character saves.** The first person to sign in successfully with an available User ID sets its password on that server. For example, claiming `River` on one server still leaves it available on another.

If the client opens directly to **Multiplayer**, select **localhost** for your own server or add the host’s room code for a friend’s server. Choose **Join Server** and enter your login.

If you see **Join & Play**, follow these steps.

1. **Hosting on your PC?** Start `SkySaga Server.exe` and choose **Join Local Host** in the server panel. The first local owner login sets the Owner ID and password. Joining first as a guest doesn’t make you the owner.
2. **Joining someone else?** Open `SkySaga Client.exe`. If prompted, enter a User ID and password and choose **Save account**. This stores a default login on your PC. The server only reserves the name when you connect.
3. Choose **Add Server**, enter the host’s current room code or address, check the login and select **Join & Play**. Use the same ID and password when you return. A new room code after a restart doesn’t create a new account.

For account changes or a forgotten password, contact **that server’s admin**. There’s no self-service password reset. **Delete account erases the character save and releases the name.** It won’t recover progress. Back up the server before making account changes.

## Debug menu and player ranks

Once you’re in a world, press `\` (backslash) to toggle the **Debug Tool**. Try it on a test world first. The server checks your rank for each action.

| Goal | Where to go |
| --- | --- |
| Check permissions | Open **Ranks** to see what each rank can do. |
| Promote a player | In **Players**, select the player, choose a rank and click **Set rank**. Both the player’s current rank and the new rank must be below yours. |
| Give items | In **Cheats**, choose an item and quantity, check the recipient, then click **Give items**. Choose yourself or an online player below your rank. |
| Test progression | Use **Wallet** to adjust currency, **Recipes** to test unlocks and **Time** to change the world clock. |
| Get unstuck | Open **Tools** and try **Unstuck** or return to the island spawn. |

Ranks run from **Guest → Citizen → Member → VIP → Mod → Admin → Super Admin → Owner**. Giving items and assigning ranks require Admin or higher. For example, an Owner can make a player an Admin. An Admin can promote a Member to Mod.

## Build Contest and the Builder Hub

I repurposed **Build Contest** as a shared workspace for making maps. The idea is to open a common base map, use it as a **Builder Hub**, and ask an external AI assistant to help lay out a new island or town.

1. Press **N** to open the Atlas, choose **Build Contest / Builder**, then select **Visit** on an available island or community template.
2. **Mod and higher** enter shared templates in Creative and can edit them. Lower ranks can visit in Survival. If the list is empty, ask the host to prepare a template. A fresh server may have none.
3. Work on a separate copy. Check paths, spawn points and doors, then save and reopen the map before using it as the starting point for another world.

### Creator Tools and AI

| Tool | First thing to try |
| --- | --- |
| PCG Studio | Open a Verdant Cloister room, click **AI** and copy the selected room's brief into your coding assistant. |
| WorldEdit AI | Run `.\WorldEdit.cmd -List` on the host PC. Verify the world ID before asking for a preview. |
| BuildTemplates | Run `.\BuildTemplates.cmd generate` to preview 16 islands and a Community Hub without installing them. |

**Example prompt for a local AI assistant**

> Read the Creator Tools guide. On the test world I identify, inspect the spawn and portal routes. Suggest a market layout and show the proposed coordinates and block count. Wait for approval before applying any edits.

The assistant runs outside the game. See the [step-by-step guide and example prompts](CREATOR-TOOLS.md) for setup, commands and test coverage. In-game behavior still needs testing.

## Game modes

Press `\` (backslash) and open **Tools → Game mode**. The server shows the modes available for your rank and current map. Press **I** to open the active mode’s inventory.

| Mode | When to use it | Access and limits |
| --- | --- | --- |
| **Survival** | Explore, fight, craft, collect loot and complete quests. | The default for normal play. You use the items you own. |
| **Builder** | Fly while building with materials you already have. | Member or higher on personal islands, subject to edit permissions. On guild islands, Shipwright or higher is also required and materials come from guild storage. |
| **Creative** | Fly and design with an unlimited building palette. | Mod or higher on shared Build Contest maps. Blueprint Studio requires Citizen or higher and uses Creative automatically. You can’t drop items or collect loot. |
| **God** | Inspect a world or test combat with flight, invulnerability and unlimited stamina. | Admin or higher on maps that allow it. Hits still use normal damage. You can’t damage players or collect loot. |

On a **Build Contest** map, look for **Creative** in the mode picker. **Builder** is for personal and eligible guild islands.

## Settings

- **In-game Options → Graphics** includes resolution, Windowed / Borderless / Fullscreen, quality, VSync, frame lock, UI scale and render scale. UI scale changes the size of menus. Render scale changes the resolution of the 3D scene.
- **Server setup** controls the server name, player limit (2–16), guest building at Home, RAM and CPU limits, and process priority. Save and restart the server to apply these changes. Leave enough RAM for all active worlds.
- **Saves** includes automatic backups. Set how often to take a backup and how many to keep.

## What I worked on

- **Multiplayer and saves.** Separate server and client launchers, local hosting, room codes, player accounts, island permissions and backups.
- **Islands and exploration.** Home islands, the Community Hub, generated Explore maps, caves, roads, encounters, island re-entry and lost loot recovery.
- **Items and combat.** Mining, crafting materials, inventory sorting, hand and loadout controls, armor, stamina and creature behavior.
- **Quests and progression.** Quest tracking and turn-ins, daily activities, Mastery paths, Expert quests and Atlas access to reconstructed Arctic, Desert, Forest and Jungle endgame dungeons with bosses and Master chests.
- **In-game tools.** Edit Wand, Voxel Brush, Inspector Lens, Command Slate, Teleport, Summoner, Fork Rod and Gimbal Orb.

## Problems I ran into during development

These issues surfaced in development tests. The fixes passed targeted checks. Each one still needs an in-game check.

| Problem | What changed | How to check it in-game |
| --- | --- | --- |
| Moving a stack between bag types could leave the displayed slot out of sync with the save. | Cross-bag moves now use the Survival transfer rules. | Move loot, sort the bag, reconnect and check the item’s location and count. |
| Removing armor that raised maximum HP could leave the health display out of date. | The server now adjusts HP and sends updated health and equipment data. | Remove a health-boosting piece while at full HP and compare the health bar before and after reconnecting. |
| A quest could be turned in without talking to the intended NPC. | The server now checks the active conversation, NPC and distance. | Try turning in a quest away from the NPC, then talk to the right NPC and try again. |

## What was checked

The original portable build passed a local extraction test. All 1,452 files matched their checksums. In a local test, the server created a new world, a test client registered an owner account over localhost, and the server saved and shut down normally. This test stopped before launching the game and did not cover online multiplayer.

Separate server tests covered selected quest, boss and reward flows. A successful reward claim tells us the item can be awarded. It tells us nothing about how often it should drop.

## Contact

If you’re working on SkySaga or want to ask about this build, you can reach me on Discord at [**`nladant`** (NlaDant)](https://discord.com/users/234727696096034816). My Discord user ID is `234727696096034816`.

## Credits and license

This project builds on [EDITz’s SkySaga emulator](https://github.com/EDITzDev/SkySaga) (copyright © 2024 EDITz). My original code contributions are available under the [MIT License](LICENSE). The original SkySaga client, game data, artwork, audio and other third-party materials remain subject to their respective owners’ terms.
