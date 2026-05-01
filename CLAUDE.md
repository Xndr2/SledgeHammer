# SledgeHammer — Modding Framework for *Sledding Game*

This repo is the design + implementation of a modding framework for the
Steam game **Sledding Game** (developer: *The Sledding Corporation*).
Inspiration: **Cyber Engine Tweaks** for Cyberpunk 2077.

The work was started in a sandboxed Claude Code session that had no
access to the game files. It is being continued in a local Claude Code
session on the user's own machine, where the game is installed at:

```
…/SteamLibrary/steamapps/common/Sledding Game/
```

This file captures everything decided so far so a fresh session can pick
up without re-asking.

---

## 1. Goal

Build an in-depth modding framework for *Sledding Game* that lets people
write mods in **C#** or **Lua**. Equivalent in ambition to CET: a full
modding platform, not just a loader.

## 2. Hard constraints (do not violate)

- **MelonLoader is the host.** We do not replace it; we sit on top of it
  as a MelonMod (or a small set of MelonMods).
- **Native game UI only.** Any UI the framework or its mods show must be
  built from the game's own UI elements (Buttons, Toggles, Sliders,
  TMP_Text, panels, etc.). **No ImGUI, no Dear ImGui, no custom Canvas
  with hand-drawn widgets.** The standard pattern is: instantiate copies
  of the game's existing UI prefabs and rewire their click handlers /
  text. Cloning prefabs is allowed; drawing pixels ourselves is not.
- **IL2CPP-compatible.** Every dependency we pick must work under
  Il2CppInterop. This rules out NLua/KeraLua (native Lua bindings —
  Mono only). **Use MoonSharp** (pure C# Lua interpreter).
- **Both C# and Lua mods are first-class.** Lua exists so non-engineers
  can mod; C# exists so power users can do anything.

## 3. Known game facts (from MelonLoader log)

```
Game Type:       IL2CPP, x64
Runtime:         net6
Unity Version:   6000.3.12f1            (Unity 6.3 — very new)
Game Name:       Sledding Game
Developer:       The Sledding Corporation
Game Version:    UNKNOWN (not stamped)
MelonLoader:     0.7.2 Open-Beta — confirmed loading on the user's box
OS tested on:    Wine/Proton 10.0 (Linux)  — game must also work on
                 native Windows; framework should not assume Linux
```

IL2CPP class names are typically readable but method bodies / strings
are mangled. Treat the dummy DLLs that MelonLoader generates under
`MelonLoader/Il2CppAssemblies/` (or `Il2CppInterop`'s output) as the
canonical source of type signatures.

## 4. Why a framework instead of "just write a MelonMod"

IL2CPP makes ad-hoc modding painful: every modder has to set up
Il2CppInterop, deal with `Il2CppSystem.*` types, find the right
GameObjects, and reinvent UI plumbing. The framework absorbs all of
that and exposes a clean managed API plus a Lua surface so that a
typical mod is ~50 lines instead of ~500.

---

## 5. Open design questions (NOT yet answered by the user)

These were posed in the original session and explicitly deferred until
we have explored the game. Re-ask the user once recon dumps are in.

1. **Which UI system** does the game use — UGUI (Canvas/Button/Toggle)
   or UI Toolkit (UXML/USS)? Hijack strategy depends on this.
2. **Which existing in-game screen** should be repurposed as the mod
   menu host? (Pause menu? Main menu? Settings? A new tab in one of
   them by cloning its layout?)
3. **C# mod loading** — plain MelonMods that opt into our API, or must
   they inherit from a `SledgeHammerMod` base class loaded by *us*?
4. **Hot-reload Lua scripts** at runtime? (Strongly recommended.)
5. **Sandbox Lua** — block `os.execute`, `io.*`, raw filesystem? Or
   trust mod authors fully?
6. **Mod API scope** — which of these matter for v1?
   - Gameplay tweaks (gravity, friction, sled stats, time scale)
   - Object spawn/despawn, teleport
   - Custom tracks / level geometry (AssetBundles)
   - Texture / model replacement
   - Custom sleds / cosmetics
   - Hotkey registration
   - Save-file read/write
   - Multiplayer hooks (does the game even *have* MP?)
   - Lifecycle events: OnSledStart, OnCrash, OnFinish, OnSpeedChange…
7. **Mod package format** — folder per mod with `manifest.json`, or
   zipped `.shmod`?
8. **Per-mod config** — auto-generated settings UI from a schema?
9. **Inter-mod dependencies** — `requires: { "OtherMod": ">=1.2" }`?
10. **In-game console** with Lua REPL (built from native UI)?
11. **`gameVersion` declaration** + mismatch warning, or silent best-effort?
12. **Permissions prompt** for untrusted mods (CET-style), or trust all?

The user has already confirmed these are **out of scope for v1**:
- (assume no) Online mod browser inside the game
- (assume no) Multiplayer mod sync
- (assume no) Anti-cheat bypass / signed-mod system
- (assume no) Localization of the framework's own strings

---

## 6. Recon plan — DO THIS BEFORE WRITING THE DESIGN DOC

We refused to design on guesses. Two tracks:

### Track A — static dumps (one-time, from the user's machine)

1. `ls -R "Sledding Game_Data/Managed"` (probably empty on IL2CPP)
   and `ls "Sledding Game_Data/StreamingAssets"`.
2. Run **Il2CppDumper** OR use the dummy DLLs MelonLoader auto-generates
   under `MelonLoader/Il2CppAssemblies/`. We want:
   - The list of `.dll` filenames (tells us which studio assemblies
     exist beyond `Assembly-CSharp.dll`).
   - For `Assembly-CSharp` and any `Sucxess.*`/studio-named DLL: the
     top-level public types, especially anything ending in `Manager`,
     `Controller`, `Menu`, `UI`, `Save`.
3. Locate the save folder (likely
   `%USERPROFILE%/AppData/LocalLow/The Sledding Corporation/Sledding Game/`)
   and list the file extensions.

### Track B — `SledgeHammer.Recon` MelonMod (read-only probe)

A throwaway mod whose only job is to dump live runtime state. Writes
text files into `Mods/SledgeHammer/Recon/`.

What it must capture:
- All loaded assemblies + every public top-level type, grouped by namespace.
- For the active scene: full GameObject tree (depth-limited, e.g. 6).
- Every `Canvas` in the scene with its render mode and child count.
- Every `Selectable` (`Button`, `Toggle`, `Slider`, `Dropdown`,
  `InputField`, `TMP_InputField`) with its full hierarchy path,
  current label/value, and the prefab name if discoverable.
- Every `MonoBehaviour` type currently instantiated.
- Detect input system: `UnityEngine.InputSystem` present? legacy
  `Input`?
- Detect networking: Steamworks.NET? Mirror? FishNet? Photon? none?
- Hotkey **F8** = re-dump on demand (so we can capture main menu,
  gameplay, pause menu, settings as separate snapshots).
- Output filenames must include scene name + timestamp.

Walk-through the user does once the recon mod is built:
1. Launch game → wait at main menu → F8 → main_menu dump.
2. Start a run → F8 mid-gameplay → gameplay dump.
3. Open pause menu → F8 → pause dump.
4. Open settings → F8 → settings dump.
5. Send the four files back. From these we answer ~80 % of §5.

### Project layout once we start coding

Proposed (subject to change after recon):

```
SledgeHammer/
├── CLAUDE.md
├── README.md
├── SledgeHammer.sln
├── src/
│   ├── SledgeHammer.Core/        # the framework MelonMod
│   ├── SledgeHammer.Lua/         # MoonSharp host + Lua API bindings
│   ├── SledgeHammer.UI/          # native-UI hijack + mod menu builder
│   ├── SledgeHammer.Api/         # public API surface for C# mods
│   └── SledgeHammer.Recon/       # the recon probe (delete after use)
├── samples/
│   ├── HelloWorld.cs             # minimal C# mod
│   └── hello_world.lua           # minimal Lua mod
└── docs/
    ├── design.md                 # the actual design doc — write AFTER recon
    ├── modding-cs.md
    └── modding-lua.md
```

---

## 7. Where this session left off

- Repo created, branch `claude/sledding-modding-framework-AQjrS` exists.
- No code yet. This file is the first commit.
- User is switching from a sandboxed Claude session (no game access) to
  a **local Claude Code session** on the machine that has the game.
- **Next concrete step in the local session:** scaffold
  `src/SledgeHammer.Recon/` — a MelonMod targeting MelonLoader 0.7.2 /
  Unity 6000.3.12f1 / net6 / IL2CPP — that performs the Track B dumps
  described in §6. Build it, run it, walk the game, and feed the four
  dump files back to Claude.
- **Only after** dumps are reviewed do we write `docs/design.md` and
  begin building the framework proper.

## 8. Working agreements

- Don't write the design document until the recon dumps have been
  reviewed. Designing on assumptions is the failure mode we're avoiding.
- Don't add ImGUI, even temporarily. The native-UI-only rule applies
  from day one — including to the mod menu, the console, and the
  settings screens.
- Default Lua engine is **MoonSharp** unless a concrete blocker is
  found.
- C# mods should be loadable by SledgeHammer (not directly by
  MelonLoader) so we can apply our API contract / version checks /
  permission model uniformly. Final call deferred to the user (§5.3).
- Game updates will break Harmony patches. Plan for this from the
  start — every patch site should be defensive and log-on-miss rather
  than crash.
