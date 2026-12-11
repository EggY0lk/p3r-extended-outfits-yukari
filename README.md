# p3r-extended-outfits-yukari

![Persona 3 Reload](https://img.shields.io/badge/persona_3_reload-f7768e?style=flat-square&labelColor=1a1b26&logo=playstation&logoColor=white)
![Reloaded-II](https://img.shields.io/badge/reloaded_ii-7aa2f7?style=flat-square&labelColor=1a1b26&logo=github&logoColor=white)
![Costume Framework](https://img.shields.io/badge/costume_framework-7dcfff?style=flat-square&labelColor=1a1b26&logo=unrealengine&logoColor=white)
![YAML](https://img.shields.io/badge/yaml-CB171E?style=flat-square&labelColor=1a1b26&logo=yaml&logoColor=white)
![License](https://img.shields.io/badge/license-CC_BY--NC--ND_4.0-f7768e?style=flat-square&labelColor=1a1b26)

Config.yaml overlay for **P3R.CostumeFramework** that re-registers working Yukari outfits from Extended Outfits after the Episode Aigis update.

## Credits

**Original mod:** Extended Outfits is developed by Saitsu, Tekka, DniweTamp. Source: <https://gamebanana.com/mods/497730>, licensed CC BY-NC-ND 4.0. This repo contains none of that mod's files — no `.utoc`, `.ucas`, `.pak`, `.uasset`, `.uexp`, or `.ubulk` files are included. This repo is not affiliated with or endorsed by Saitsu, Tekka, DniweTamp.

**Overlay config:** Config.yaml files for Costume Framework overlay implemented with AI-assisted development (Hermes Agent, Nous Research).

**Asset reference:** Outfit names and mesh paths verified using the [Amicitia Wiki — P3R/Player/PC0002](https://amicitia.miraheze.org/wiki/Persona_3_Reload/Player/PC0002).

## What it is

Extended Outfits for Persona 3 Reload (Episode Aigis patch) stopped loading its Yukari outfits after the game was updated to Episode Aigis. This repo provides `config.yaml` files for Costume Framework that re-register the working Yukari outfits with their correct mesh paths, without modifying the original mod archives.

## How it works

This is a **workaround**, not a replacement. Costume Framework registers new costume entries through its `config.yaml` system — it cannot override or replace Saitsu's original mod entries directly due to technical limitations. Both the original mod and this overlay register their costumes independently, which is why duplicates may appear for costumes that exist in both. The overlay **adds** Extended Outfits costumes via Costume Framework rather than replacing them.

## Requirements

- The original **Extended Outfits** mod by Saitsu, Tekka, DniweTamp, installed unmodified from GameBanana (https://gamebanana.com/mods/497730)
- **Costume Framework** by RyoTune (https://github.com/RyoTune/P3R.CostumeFramework, tested with v1.12.1) — includes UTOC Stream Emulator
- **Unreal Essentials**
- **p3rpc.essentials**
- **FileEmulationFramework**

## Tested Environment

- **Game:** Persona 3 Reload: Episode Aigis patch (Steam version)
- **Costume Framework:** v1.12.1 (unpatched)
- **Unreal Essentials:** latest (includes UTOC Stream Emulator)
- **p3rpc.essentials:** latest
- **FileEmulationFramework:** latest

## Install steps

1. **Install the original Extended Outfits mod**

   Download and install **Extended Outfits by Saitsu, Tekka, DniweTamp** from GameBanana: https://gamebanana.com/mods/497730

   Install it to `Mods\p3r.skins.extendedoutfits\`. Keep it unmodified.

2. **Install required dependencies**

   Install these via Reloaded-II:
   - **P3R.CostumeFramework** by RyoTune (v1.12.1, unpatched)
   - **Unreal Essentials** (includes UTOC Stream Emulator)
   - **p3rpc.essentials**
   - **FileEmulationFramework**

3. **Copy config.yaml files and ModConfig.json into the original mod**

   Copy the config.yaml files and ModConfig.json from this repo's `ModFolder/p3r.skins.extendedoutfits/` into your installed original mod at:

   `Mods\p3r.skins.extendedoutfits\UnrealEssentials\P3R\Content\Costumes\`

   Copy these folders:
   - `Yukari/EO_Apron/config.yaml` → `Mods\p3r.skins.extendedoutfits\UnrealEssentials\P3R\Content\Costumes\Yukari\EO_Apron\config.yaml`
   - `Yukari/EO_355/config.yaml` → `Mods\p3r.skins.extendedoutfits\UnrealEssentials\P3R\Content\Costumes\Yukari\EO_355\config.yaml`
   - `Yukari/EO_356/config.yaml` → `Mods\p3r.skins.extendedoutfits\UnrealEssentials\P3R\Content\Costumes\Yukari\EO_356\config.yaml`

   Also copy the top-level `ModConfig.json`:
   - `ModConfig.json` → `Mods\p3r.skins.extendedoutfits\ModConfig.json`

   Keep Saitsu, Tekka, DniweTamp's original `.utoc`/.ucas/.pak archive files unchanged — do not delete, rename, or modify them. The `config.yaml` files only reference mesh paths; they don't replace the archives.

4. **Enable the mod**

   In Reloaded-II, enable `p3r.skins.extendedoutfits`.

5. **Load order**

   `p3r.skins.extendedoutfits` must load after `P3R.CostumeFramework` and `UnrealEssentials`:

   ```
   p3rpc.essentials
   → UnrealEssentials (includes UTOC Stream Emulator)
   → FileEmulationFramework
   → P3R.CostumeFramework
   → p3r.skins.extendedoutfits
   ```

## Verified costumes

| Costume | Folder | Mesh path |
|---------|--------|-----------|
| Yukari — Dorm Kitchen Apron | `Yukari/EO_Apron` | `/Game/Xrd777/Characters/Player/PC0002/Models/SK_PC0002_C159.uasset` |
| Yukari — Hotel Yukata | `Yukari/EO_355` | `/Game/Xrd777/Characters/Player/PC0002/Models/SK_PC0002_C355.uasset` |
| Yukari — Summer Festival Yukata | `Yukari/EO_356` | `/Game/Xrd777/Characters/Player/PC0002/Models/SK_PC0002_C356.uasset` |

## In-game screenshots

### Yukari Dorm Kitchen Apron

![Yukari Dorm Kitchen Apron](screenshots/yukari-dorm-kitchen-apron.png)

### Yukari Hotel Yukata

![Yukari Hotel Yukata](screenshots/yukari-hotel-yukata.png)

### Yukari Summer Festival Yukata

![Yukari Summer Festival Yukata](screenshots/yukari-summer-festival-yukata.jpg)

### Full costume menu

![Full costume menu screenshot](https://raw.githubusercontent.com/EggY0lk/p3r-extended-outfits-yukari/master/screenshots/yukari-costume-menu.png)

**Note:** Summer Festival Yukata (C356) appears visually identical to Shrine Festival Yukata (C156) for the author — both show the same mesh in-game. This may indicate C356 shares the same visual as C156 or they overlap. (C156 is Shrine Festival Yukata; C159 is Dorm Apron.)

## ModConfig.json Changes

The `ModConfig.json` in this repo differs from Saitsu's original `p3r.skins.extendedoutfits` archive version in three ways:

1. **`ModDependencies`** — Added `P3R.CostumeFramework`:
   - Original: `["p3rpc.essentials"]`
   - Repo: `["p3rpc.essentials", "P3R.CostumeFramework"]`
   - This is the critical change. Costume Framework only scans `<mod>\UnrealEssentials\P3R\Content\Costumes\<Character>\<Name>\config.yaml` from mods that list `P3R.CostumeFramework` as a dependency. Without this dependency, CF never scans this mod's costume folder, so no costumes are registered.

2. **`ModDependencies` entries** — Added `p3rpc.skins.universalskeletonfix`, `BGME.BattleThemes`, `BGME.Framework.API`, `BGME.Framework.P3R`, `p3rpc.asyncassetloader`, `p3rpc.nativetypes`, `Ryo.Reloaded`, `Unreal.UE4SS.Reloaded`, `Unreal.AtlusScript.Reloaded`, `Unreal.ObjectsEmitter.Reloaded`, `UE.Toolkit.Reloaded`, `SharedScans.Reloaded`, `P3R.UEToolkit` — listed for completeness/mod compatibility.

3. **`IgnoreRegexes` and `IncludeRegexes`** — Added to control which files are loaded:
   - `IgnoreRegexes: [".*\.json"]` — ignores all JSON files by default
   - `IncludeRegexes: ["\.deps\.json", "\.runtimeconfig\.json", "ModConfig\.json"]` — explicitly allows these JSON files through

All other fields (ModId, ModName, ModAuthor, ModVersion, ModDescription, ModIcon, Tags, CanUnload, HasExports, IsLibrary, ReleaseMetadataFileName, PluginData.GameBanana, SupportedAppId, ProjectUrl) remain unchanged from Saitsu's original.

## Known Issues and Tasks

See [`KNOWN_BUGS_AND_TODO.md`](KNOWN_BUGS_AND_TODO.md) for known bugs (duplicate entries, C159 skeleton/materials missing, C356 appearing identical to C156) and planned additions (Player, Stupei, Mitsuru, Akihiko, Aigis, Ken/Koromaru/Metis costumes).

## License notice

This repo contains **none** of Saitsu, Tekka, DniweTamp's Extended Outfits mod files (CC BY-NC-ND 4.0). The `config.yaml` files are original works that reference game mesh paths — they do not include, modify, or distribute any of Saitsu, Tekka, DniweTamp's assets. This repo is not affiliated with or endorsed by Saitsu, Tekka, DniweTamp. **No derivative works of Saitsu, Tekka, DniweTamp's mod are created or distributed.**

## Disclaimer

This software is free to use. No paid access. This repository is not affiliated with or endorsed by Saitsu, Tekka, DniweTamp.
