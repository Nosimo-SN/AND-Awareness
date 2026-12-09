# A.N.D. Awareness

A [SkyrimNet](https://fateless.ai) add-on that makes characters aware of what
[Advanced Nudity Detection (A.N.D.)](https://www.nexusmods.com/skyrimspecialedition/mods/165289) knows about clothing:
who is showing what, which garments are sheer or cover nothing, and when a curtain or sheer garment
"flashes" for a moment.

It has two parts that work together:

| Part | What it does |
|---|---|
| **Clothing Coverage prompt** (`0413_clothingcoverage.prompt`) | Injects a *Clothing Coverage* section into the character information SkyrimNet sends to the AI, right after the worn-equipment list: revealing garments, what is visible right now, which garment is responsible, and an overall clothing-quality note. It is not shown on the dashboard's character bio page; to see it, look at the prompt payloads in SkyrimNet's logs. |
| **AND_Awareness SKSE plugin** (`AND_Awareness.dll`) | Watches A.N.D.'s flash states on the player and nearby NPCs and posts a short narration line when a flash starts, so nearby characters can react. Fully adjustable from SkyrimNet's settings page. No Papyrus scripts. |

> **Adult content.** This mod describes nudity and exposure states reported by A.N.D. It is intended for
> adult players only.

## Requirements

- Skyrim SE / AE (1.5.97 and 1.6.x) with [SKSE](https://skse.silverlock.org/), **or** Skyrim VR with SKSEVR.
  One DLL covers all three.
- Address Library: [Address Library for SKSE Plugins](https://www.nexusmods.com/skyrimspecialedition/mods/32444)
  on SE/AE, or [VR Address Library for SKSEVR](https://www.nexusmods.com/skyrimspecialedition/mods/58101) on VR
- Advanced Nudity Detection 4.x
- SkyrimNet 1.4.2 or later (1.2.1 uses its outfit capture state; for older SkyrimNet use A.N.D. Awareness 1.2.0)
- **Keyword Item Distributor (KID) files that tag your clothing with A.N.D. keywords.** The mod only knows
  what A.N.D. knows: the better your clothing is tagged, the richer the descriptions.
- Optional: Outfit Recognition Framework and/or SexLab Aroused keywords on your clothing, for garment descriptions.

## Installation

Install with your mod manager. The archive layout is:

```
SKSE/Plugins/AND_Awareness.dll
SKSE/Plugins/AND_Awareness.pdb                      (optional, makes crash logs readable)
SKSE/Plugins/SkyrimNet/external/nosimo.and_awareness/
    manifest.json
    prompts/submodules/character_bio/0413_clothingcoverage.prompt
    settings/AND_Awareness.yaml
```

## How it works

**Children are always excluded.** Whatever their clothing is tagged with, child characters get no Clothing
Coverage section, are never tracked for flashes, and never produce a narration or an `SN_ANDFlash` event.
The SKSE plugin checks the race's child flag and, for custom child races that omit it, a "child" race
EditorID; the prompt uses SkyrimNet's `isChild`.

**Animals and creatures are excluded by default**: no Clothing Coverage section and no flash tracking. The
SKSE plugin reads the race keywords (`ActorTypeAnimal` / `ActorTypeCreature`, or no `ActorTypeNPC`) and serves
the result to the prompt as the decorator `and_awareness_skip_creature`. Turn on **Describe Animals And
Creatures** (Clothing Descriptions) to give them a Clothing Coverage section again, e.g. a dog in tagged barding;
they still never trigger flash narration.

### Clothing Coverage prompt

- **Exposure states come from A.N.D.** Every Chest, Groin, Rear and underclothes line is A.N.D.'s own verdict
  (its exposure factions).
- **Keywords add detail:** the prompt reads A.N.D. keywords on worn items to name the garment involved and
  to list sheer (`T`, `T_Low`, `T_High`) and cover-nothing (`_NoCover`) garments. Male actors use the
  `_Male` keyword set, as A.N.D. does.
- **Sheer and cover-nothing garments say what is beneath them**, per area (chest, genitals, buttocks):
  `sheer over the chest, worn over her Lace Bra`, or with no A.N.D.-tagged layer beneath,
  `sheer over her buttocks and genitals` / `provides no coverage over the chest, her breasts are exposed`.
  A thong or C-string leaves the rear with nothing beneath. This line is read from keywords alone.
- **Only what can be seen is listed.** A.N.D. tagging is taken as complete on any item that carries it:
  underwear under an opaque layer, and anything under an `AND_CoversAll` item (a closed coat), is left out of
  the garment lines, the sheer list, the outfit impression and the quality note until A.N.D. reports it
  showing. Items with no A.N.D. keywords are never hidden.
- **Flashes are described as coverage, not movement.** A.N.D.'s flash is a logical "not covering right now"
  roll, so the prompt says "the dress isn't covering this" rather than inventing motion.
- **Conflicting tags:** when one garment carries several A.N.D. keywords for the same layer (common when
  several KID files overlap), the least revealing one wins, matching A.N.D.'s "modesty overrules skimpy"
  behaviour (verified in game).
- **Clothing quality:** vanilla `ClothingRich` / `ClothingPoor` keywords (and ORF's `Classy` / `Scruffy`) give
  an overall quality note.
- **Garment descriptions (optional):** [Outfit Recognition Framework](https://www.nexusmods.com/skyrimspecialedition/mods/163502)
  (`ORF_*`) and SexLab Aroused (`SLA_*`) keywords give one line per tagged garment, e.g.
  `Thieves Guild Armor: brown leather armor, low-cut, with a miniskirt.` Armor is told apart from clothing by
  the vanilla `ArmorLight` / `ArmorHeavy` keywords ("armored dress"). Outfit impressions (intimidating, out of
  place, ...) go on the quality note. These keywords never create exposure. `ORF_Transparent` /
  `SLA_ArmorTransparent` mark a garment sheer only when it has no A.N.D. keyword. Piercings and toys are not
  described. While SkyrimNet's appearance text is a capture of the outfit worn now (OmniSight, Outfit
  Wardrobe), the outfit's pieces get no garment line by default (setting below); bras and underwear that can
  be seen keep theirs, and so do items in the hand, shield, neck and finger slots.

### AND_Awareness SKSE plugin

- Every 2 seconds it reads A.N.D.'s ten flashing factions on the player and on NPCs loaded near the player.
- When a flash **starts** and passes your settings, it posts one narration line to SkyrimNet with that
  character as the originator, so a nearby NPC may react. Flash endings are left to A.N.D., which plays
  its own covering animations.
- No narration on loading a save: flashes already in progress are only recorded.
- Every flash start and end also raises the SKSE mod event **`SN_ANDFlash`** for other mods:
  `strArg` = flash type (`ChestCurtain`, `PelvicCurtain`, `AssCurtain`, `Top`, `Bra`, `Bottom`,
  `Underwear`, `Hotpants`, `Skirt`, `CString`), `numArg` = `1` start / `0` end, sender = the actor.
- All SkyrimNet calls happen off the game thread, so the game never waits on SkyrimNet.

## Settings

In SkyrimNet: **Settings > Plugins > AND_Awareness**. Changes apply within about 10 seconds.

| Setting | Default | |
|---|---|---|
| Enable Flash Reactions | on | Master switch (the `SN_ANDFlash` mod event still fires) |
| React To Player / NPC Flashes | on / on | Which characters can trigger a reaction |
| NPCs: Followers Only | off | Only your followers' flashes |
| NPCs: Max Distance | 1500 | Game units (about 70 per metre); 0 = no limit |
| Reaction Chance (%) | 25 | Lower it if most of your clothing is tagged |
| Global Cooldown (seconds) | 180 | Quiet time after any reaction |
| Per-Actor Cooldown (seconds) | 600 | Quiet time per character |
| Force A Reaction | on | On = an NPC reacts right away; off = a quiet scene event NPCs may bring up later |
| Flash Types | all on | One toggle per flash type |
| Narration Text | | One editable line per flash type; placeholders `{name}`, `{their}`, `{chest}`, `{band}` |
| Skip Garments With Vision Descriptions | on | No ORF / SLA garment line for outfit pieces while SkyrimNet has a capture of the outfit worn now; visible bras and underwear keep theirs |
| Log Every Flash | off | Writes every flash to `AND_Awareness.log` in the SKSE log folder |

### Restoring the defaults

SkyrimNet's settings pages have no "restore defaults" button yet, so a reset is done by hand. Your choices
are saved in a separate file, never inside the mod:

```
Data/SKSE/Plugins/SkyrimNet/config/plugins/AND_Awareness/settings.yaml
```

With the game closed, delete that file; the next time SkyrimNet loads, every setting is back to the defaults
in the table above. Under Mod Organizer 2 the file is not in the real `Data` folder but in whichever mod or
output folder receives SkyrimNet's config (often `overwrite`, or a dedicated SKSE output mod); search your
mods folder for `AND_Awareness/settings.yaml` if you are unsure. Deleting it only resets this mod's settings,
nothing else in SkyrimNet.

## Building from source

Needs Visual Studio 2022 Build Tools (MSVC, C++23), CMake 3.21+, Ninja (included with the Build Tools),
Git and [vcpkg](https://github.com/microsoft/vcpkg).

```powershell
git clone --recurse-submodules https://github.com/Nosimo-SN/AND-Awareness.git
cd AND-Awareness
```

**SkyrimNet API headers:** copy `PublicAPI.h`, `PublicAPIMemoryQuery.h` and `PublicAPIDiaryQuery.h` from
the SkyrimNet developer kit's `CppAPI/` folder into `include/SkyrimNet/`. They are SkyrimNet's files and
are not redistributed here.

Then, from a VS Developer PowerShell (`Launch-VsDevShell.ps1 -Arch amd64 -HostArch amd64`):

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo `
  -DCMAKE_TOOLCHAIN_FILE=<vcpkg>\scripts\buildsystems\vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows-static-md
cmake --build build --target AND_Awareness
```

The first build compiles CommonLibSSE-NG (about 15 minutes); later builds take seconds. Built against
[CommonLibSSE-NG](https://github.com/alandtse/CommonLibVR/tree/ng) (alandtse `ng` branch, 13.1.0).

| Path | What |
|---|---|
| `src/plugin.cpp` | the whole SKSE plugin |
| `src/PCH.h` | precompiled header |
| `skyrimnet/nosimo.and_awareness/` | the SkyrimNet plugin: manifest, prompt, settings page |
| `lib/commonlibsse-ng/` | CommonLibSSE-NG (git submodule) |
| `include/SkyrimNet/` | SkyrimNet API headers (not included, see above) |

## Known limits

- **Only as good as A.N.D.'s state.** A.N.D. updates on equip changes and on a timer (every 15 in-game
  minutes by default), not on save load, so a character can briefly show an old state, e.g. right after
  a mod re-dresses them.
- **NPC detection covers characters loaded near the player** (the engine's high-process actor list).
- Tested on Skyrim 1.6.1170. Skyrim 1.7.x should work through Address Library but is not yet verified.
- Skyrim VR support was added in 1.0.2 and is awaiting confirmation from VR players. On VR, logs are in
  `Documents\My Games\Skyrim VR\SKSE\` (`sksevr.log`, `AND_Awareness.log`). The first line of
  `AND_Awareness.log` names the runtime the plugin detected.

## License

A.N.D. Awareness is free software, licensed under the
[GNU General Public License v3.0 or later](LICENSE). You may use, modify and share it; if you distribute a
modified version, it must stay under the GPL and come with its source.

The DLL statically links CommonLibSSE-NG, which is itself GPL-3.0-or-later (with a modding exception), so
the GPL applies to the plugin as a whole. Third-party components and their licenses are listed in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Credits

- **Advanced Nudity Detection** and its keyword/faction design, by its author.
- **SkyrimNet** and its developer kit, by the SkyrimNet team.
- **CommonLibSSE-NG** (alandtse `ng`).
