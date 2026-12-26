# SkySaga Creator Tools · Alpha 10 build 36731

The three tools share one portable folder on Windows x64. Start with **PCG Studio** to design dungeon rooms, **BuildTemplates** to prepare a fresh Builder Hub, or **WorldEdit AI** to inspect a world already running on your PC.

## Set up once

1. Extract the Windows game package. For a package with an installer, locate the game folder it sets up. Use a writable test copy.
2. Extract the tools ZIP **once**. Put the whole `SkySaga-Creator-Tools` folder next to `SkySaga Server.exe`. Keep the folder structure below. If you want template installation, do that **before the first server start**.
3. Open the tools folder in File Explorer. Type `powershell` in its address bar and press Enter. Run the examples from that window. Studio can also be opened by double-clicking `PCG Studio.cmd`.

```text
Game folder/
  SkySaga Server.exe
  runtime/dotnet/dotnet.exe
  runtime/publish/server/SkySaga.Game/
  Workshop/CrashSite-ChatGPT-V3/
  SkySaga-Creator-Tools/
    PCG Studio.cmd
    pcg.cmd
    BuildTemplates.cmd
    WorldEdit.cmd
    Studio/
    BuildTemplates/
    WorldEdit/
```

Studio and the generator use the runtime shipped with this build. No SDK or separate tool installer is needed. WorldEdit uses Windows PowerShell. The tools have no built-in AI service. Give an external coding assistant access to a **working copy** of the tools folder. Keep account files, credentials, private saves and server logs out of prompts and uploads.

## 1. PCG Studio · design and check dungeon rooms

Open `PCG Studio.cmd`. The editor runs on [127.0.0.1:5180](http://127.0.0.1:5180/). Keep the console open. If that port is busy, run `& '.\PCG Studio.cmd' --port 5181`. Press Ctrl+C in its console to stop it.

Select **Entrance · verdant gate A** in the library, then click **AI** and copy the brief into your coding assistant. The brief includes the selected piece ID. The editor has Thai labels. The portable sample contains 11 manually authored Verdant Cloister pieces. It uses simplified block previews, without the full texture and model libraries. Saving edits updates the local Studio workspace. It does not publish a playable dungeon to the server.

```powershell
.\pcg.cmd list
.\pcg.cmd validate all
.\pcg.cmd assemble dungeon/forest/l1-2/entrance/verdant-gate-a --pool verdant-cloister --seed 42 --max 8
```

**Example prompt**

> Read the Verdant Cloister entrance and the rooms it can connect to. Run the validation and assembly commands above. Propose a side chamber with one entrance. Show me a plan first. After approval, work on a copy, preserve all existing connectors, then show the changed files and validation results.

## 2. BuildTemplates · prepare a Builder Hub

Use a fresh copy of build 36731. Keep the server stopped. Preview first.

```powershell
.\BuildTemplates.cmd generate
```

Each run writes a new folder under `work`. Open `previews/community-hub.png`, the island previews and `previews/audit.json`. See `templates/catalog.json` for the map list. The output includes 12 player islands, 4 guild islands and a Community Hub. The four biomes are Forest, Jungle, Desert and Mountain. The generator builds these templates locally. The layouts are experimental.

**Example prompt**

> Run generate only. Read the latest audit and inspect the hub preview and design plan. Propose a market near the workshop. Mark the spawn, entrances and portal routes to keep clear. List the coordinates you still need to confirm in the running world. Stop before installation.

To prepare a **new server** with these templates, run this command once before hosting.

```powershell
.\BuildTemplates.cmd install
```

Install generates and checks a **fresh set** with new world IDs. It does not import manual changes from a previous preview. Installation stops if `Workshop/CrashSite-ChatGPT-V3/saves` already exists. Keep existing saves intact and use another clean game copy. Leave the game in its final location once installed because registry paths point to that location.

Start the server. In the game, open **N → Build Contest / Builder → Visit**. Choose the template you intend to edit. Verify its identity before sending commands. The generator does not open the Atlas or control the client.

## 3. WorldEdit AI · inspect a live local world

Run the helper on the server PC under the same Windows account as the host. It speaks to local named pipes. A remote game connection alone does not give the helper access. Start with a disposable world and a backup.

```powershell
.\WorldEdit.cmd -List
$id = Read-Host 'Paste the intended world GUID'
.\WorldEdit.cmd -WorldId $id -Command "status"
.\WorldEdit.cmd -WorldId $id -Command "catalog"
.\WorldEdit.cmd -WorldId $id -Command "block 10 4 12"
```

The coordinates above are an example read. The list shows active pipe IDs, which may include more than one world. Match the GUID against the host's map registry or known world details. Stop if the intended map cannot be identified. Check the JSON `reply` for `ok` or `err` even when the command exits successfully.

**Example prompt**

> Use WorldEdit.cmd on the test world ID I provide. Start with status, catalog and block queries. Plan a small path from the market to the workshop. Preserve spawn, doors, water and portal access. Show the selection, material, revision and preview count, then wait for my approval. If the target is uncertain or a command times out, stop and inspect the state. Never retry a write automatically.

For a one-block preview, use a verified empty test position and keep the same actor throughout. These commands change the selection and prepare a preview only.

```powershell
$cell = Read-Host 'Enter verified X Y Z coordinates separated by spaces'
.\WorldEdit.cmd -WorldId $id -Command "pos1 $cell"
.\WorldEdit.cmd -WorldId $id -Command "pos2 $cell"
.\WorldEdit.cmd -WorldId $id -Command "preview set stone"
```

Only after approving the preview, use `request <new-guid> <preview-revision> apply` as the command text. Generate a unique request ID with `[guid]::NewGuid()`. Check the receipt, query the block again and verify the result after a normal server save and restart. If the revision changes, inspect and preview again. Never resend a timed-out edit blindly.

## Scope of testing

The local checks cover loading the Studio sample and AI dialog, validating and assembling pieces, generating and auditing templates, installing on a fresh server copy and querying the local WorldEdit bridge. In-game visuals, Atlas visits, live multiplayer edits and fidelity to the original game remain unverified.

The bundled Three.js license is in `Studio/wwwroot/vendor/three-0.160.0/LICENSE`. Original contributions follow the repository license. Third-party materials retain their own terms.
