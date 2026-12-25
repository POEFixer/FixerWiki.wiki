[← Home](Home)

---

# Plugin Development Guide

POEFixer plugins are native C++ DLLs loaded at runtime from `Plugins/<PluginName>/<PluginName>.dll`. They read live game state, draw ImGui overlays, persist their own settings, and subscribe to host events.

---

## 1. Overview

The plugin SDK has a three-layer architecture:

```
Plugin DLL  ───►  PluginSDK.h  (header-only C++ wrapper, owns std::string/vector/function)
                         │
                         ▼  inline function-pointer calls only
                  HostAbi  (pure-C ABI, POD structs only)
                         │
                         ▼  SEH-wrapped on the host side
   Host bridge: plugin_manager/bridge/Bridge_<Service>.cpp  (16 files)
                         │
                         ▼
                   GameClient + GameLibrary
```

- Plugin authors include exactly one header: `POEFixer/plugin_sdk/PluginSDK.h`.
- That header declares everything in the `PluginSDK::` namespace and pulls in the C ABI from `PluginAbi.h` underneath. You can mention the latter exists; you almost never look at it.
- All `std::*` containers live inside the plugin DLL. Only POD crosses the host boundary. This means a plugin built with one toolchain version can't get tangled up with the host's STL — the only shared types are integers, floats, pointers, and small structs.

Find the SDK headers at:

- `POEFixer/plugin_sdk/PluginSDK.h` — the C++ wrapper plugin authors use.
- `POEFixer/plugin_sdk/PluginAbi.h` — the pure-C ABI underneath.

Reference plugins (read these as documentation): `Plugins/ExamplePlugin/`, `Plugins/Radar/`, `Plugins/FarmCounter/`, `Plugins/NinjaPricer/` (§25). Each one is a public repository under [github.com/POEFixer](https://github.com/POEFixer).

---

## 2. Hello-world plugin

Minimal plugin that loads and prints a message in the host log:

```cpp
#define PLUGIN_EXPORTS
#include "../../POEFixer/plugin_sdk/PluginSDK.h"
#include "../../POEFixer/imgui/imgui.h"

class HelloPlugin : public PluginSDK::Plugin {
public:
    const char* GetName() const override { return "Hello"; }
    void OnEnable(bool) override { ctx()->Log.Info("Hello, world"); }
};

extern "C" PLUGIN_API PluginSDK::Plugin* CreatePlugin()  { return new HelloPlugin(); }
extern "C" PLUGIN_API void               DestroyPlugin(PluginSDK::Plugin* p) { delete p; }

POEFIXER_PLUGIN_INFO(
    "Hello",
    "Hello",
    "1.0.0",
    "Your Name",
    "Writes a greeting to the POEFixer log.")
```

Build as `Plugins/Hello/Hello.dll`, restart the host, then turn it on with **Enabled** in its tab under **Plugins**. `POEFIXER_PLUGIN_INFO` is required: without it POEFixer refuses the DLL (§26).

---

## 3. Project setup

Use [`Plugins/ExamplePlugin/ExamplePlugin.vcxproj`](https://github.com/POEFixer/ExamplePlugin/blob/master/ExamplePlugin.vcxproj) as the canonical template. The essential settings:

- **Configuration type:** DynamicLibrary
- **Platform toolset:** v143 (Visual Studio 2022)
- **Character set:** Unicode
- **Language standard:** `stdcpp20`
- **Runtime library:** `MultiThreadedDLL` (Release) / `MultiThreadedDebugDLL` (Debug). MUST match the host.
- **Preprocessor definitions:** `PLUGIN_EXPORTS;NDEBUG;_WINDOWS;_USRDLL;_CRT_SECURE_NO_WARNINGS`
- **Additional include directories:** `$(SolutionDir)POEFixer`
- **Output directory:** `$(SolutionDir)x64\Release\Plugins\<YourPlugin>\`
- **Target name:** must match the folder name (`Plugins/MyPlugin/` → `MyPlugin.dll`)

The host scans each subfolder in `Plugins/` and looks for `<FolderName>.dll`. The DLL must export four symbols:

- `CreatePlugin` — factory; returns `PluginSDK::Plugin*`.
- `DestroyPlugin` — destructor; takes `PluginSDK::Plugin*`.
- `PluginSDK_AttachHost` — wires up the `Context`. Defined for you inside `PluginSDK.h` and emitted automatically when `PLUGIN_EXPORTS` is set.
- `PluginSDK_GetInfo` — the plugin's id, display name, version and the ImGui version it was built with. Emitted by `POEFIXER_PLUGIN_INFO(...)` (§26).

Recommended source layout:

```
Plugins/YourPlugin/
  YourPlugin.vcxproj
  YourPlugin.vcxproj.filters
  src/
    YourPlugin.cpp        // class YourPlugin : public PluginSDK::Plugin
    YourPluginSettings.h  // Save()/Load() POCO
  config/                 // runtime-created by SaveSettings()
    settings.json
```

`Directory()` returns an absolute, UTF-8 path rooted at the host EXE directory — don't prepend the EXE path yourself. The directory string is owned by value inside `PluginSDK::Plugin`, so it survives the host's container reallocations and reload cycles without lifetime concerns.

For filesystem operations, prefer **`DirectoryPath()`** over `Directory()`. `DirectoryPath()` returns a `std::filesystem::path` built through an explicit UTF-8→wide conversion. Passing the raw `Directory()` string into `std::filesystem::path` or `std::ifstream` lets the system ANSI codepage reinterpret the bytes, so a host installed under a Cyrillic/CJK user folder produces a mangled path and your config writes land outside the plugin folder. Use `Directory()` for display and logging; use `DirectoryPath()` whenever you build a path or open a file.

Every plugin includes `POEFixer/imgui/imgui.h` before `POEFIXER_PLUGIN_INFO`, which records its version. The SDK ships Dear ImGui **1.93.0** in `POEFixer/imgui/`; compile exactly that copy, never another ImGui copy or version, because the host refuses a plugin built with a different ImGui version (§26). To draw, add these to `<ClCompile>` (the host links them too, but plugin-side ImGui is per-DLL):

```
..\..\POEFixer\imgui\imgui.cpp
..\..\POEFixer\imgui\imgui_draw.cpp
..\..\POEFixer\imgui\imgui_tables.cpp
..\..\POEFixer\imgui\imgui_widgets.cpp
```

In `OnEnable`, `DrawUI` and `DrawSettings`, attach to the host's ImGui context (it can differ between `DrawUI` and `DrawSettings`, see pitfall 7 in §22):

```cpp
if (ctx()->ImGuiContext)
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
```

---

## 4. Lifecycle hooks

`PluginSDK::Plugin` is a virtual base class. Override these in your plugin (in approximate call order):

| Method | Called when | Typical use |
|---|---|---|
| `const char* GetName() const` | Once, right after construction | Return your plugin's display name |
| `void OnEnable(bool isGameAttached)` | When the user enables the plugin (or at startup if persisted) | Load settings, subscribe to events, attach ImGui context |
| `void DrawSettings()` | Every frame while the plugin's settings panel is open | ImGui controls for your config |
| `void DrawUI()` | Every frame while the plugin is enabled | ImGui overlay drawing (use `ImGui::GetBackgroundDrawList()` for game overlay) |
| `bool WantsOverlay() const` | Polled every frame | Return `true` if you want the host in overlay (click-through) mode |
| `void SaveSettings()` | Every 60 s (host autosave), on disable and at host shutdown | Persist config to disk |
| `void OnDisable()` | When the user disables, or on host shutdown | Free resources, unsubscribe events |

Only `GetName` is mandatory; the rest have safe defaults.

Before `CreatePlugin`, the host reads the plugin's info block (§26) and refuses a DLL without one, or one built for another SDK or ImGui version. Right after `CreatePlugin` the host reads what `GetName()` returns as untrusted data: anything but a readable text of at most 256 bytes without control characters refuses the plugin (§26).

---

## 5. The Context

`ctx()` returns `const PluginSDK::Context*`, an aggregate of 18 services:

```cpp
struct Context {
    GameService       Game;        // snapshot, state flags, screen size
    EntitiesService   Entities;    // enumerate, find-by-id, watch
    ComponentsService Components;  // 21 component readers + collection enumerators
    InventoryService  Inventory;   // scan + iterate + per-item helpers
    UiService         Ui;          // tree walk, FindPanelByStringId, screen-rect
    RenderService     Render;      // WorldToScreen + isometric map projection
    TerrainService    Terrain;     // walkable grid (RAII), height, TGT locations
    MemoryService     Memory;      // direct memory primitives (last resort)
    LogService        Log;         // Debug/Info/Warn/Error
    EventsService     Events;      // Subscribe / Unsubscribe / On<X>
    OverlayService    Overlay;     // SetIncludeSleepingEntities / SetWantsOverlayInput / info windows
    FlasksService     Flasks;       // life/mana flasks + charms: charges, usable, active
    PricesService     Prices;       // item prices from the host (one database, shared)
    RuneshapeService  Runeshape;    // Expedition2Encounter devices + per-device rewards
    AtlasService      Atlas;        // endgame-atlas nodes / adjacency / Rite selection / weights
    SekhemaService    Sekhema;      // Trial-of-the-Sekhemas floor graph / choices / content FKs
    GamepadService    Gamepad;      // press buttons on the game's controller (desktop 366+)
    LanguageService   Lang;         // program and game language, kit texts, game-data revisions (desktop 371+)
    void* ImGuiContext;            // pass to ImGui::SetCurrentContext
    void* D3DDevice;               // ID3D11Device* for texture loading
};
```

At a glance — what each service is for:

| Service | What you reach for it |
|---|---|
| `GameService`       | Snapshot, state flags, screen + window info |
| `EntitiesService`   | Enumerate, find-by-id, watch lifecycle |
| `ComponentsService` | 21 readers + 4 enumerators + ~10 convenience helpers |
| `InventoryService`  | Scan, enumerate, per-item mod reads |
| `UiService`         | Tree walk, `FindPanelByStringId`, `ComputeScreenRect` |
| `RenderService`     | `WorldToScreen`, `GridTo{Large,Mini}Map`, transforms |
| `TerrainService`    | Walkable + height grids (RAII), TGT locations |
| `MemoryService`     | RPM primitives — only when no higher-level call fits |
| `LogService`        | `Debug` / `Info` / `Warn` / `Error` |
| `EventsService`     | `Subscribe` / `Unsubscribe` / `On{Area,Frame,Attach,Detach}` |
| `OverlayService`    | `SetIncludeSleepingEntities` / `SetWantsOverlayInput` — map-picker friendly |
| `FlasksService`     | Life/mana flasks + charms — charges, `Usable`, `Active`, per-use, mod count |
| `PricesService`     | `LookupPrice` / `GetRates` / `GetStatus` — host-loaded item prices, shared by all plugins |
| `RuneshapeService`  | `Runeshapes` / `Rewards` — resolved Expedition2Encounter devices + per-device rewards |
| `AtlasService`      | `GetPanel` / `Nodes` / `Connections` / `Selection` / `GetLineSeed` / `Weights` — live endgame-atlas panel data |
| `SekhemaService`    | `GetPanel` / `GetFloor` / `Rooms` / `Content` / room-flag reads — Trial-of-the-Sekhemas floor-map data |
| `GamepadService`    | `RequestOutput` / `Pulse` / `Cancel` / `GetState` — press buttons on the controller the game reads (desktop 366+, §13) |
| `LanguageService`   | `UiLanguage` / `GameLanguage` / `GameString` / `GameDataRevision` — the program's and the game's language (desktop 371+, below) |

`ctx()` is valid from the moment the host calls `OnEnable` until `OnDisable` returns. Do not cache `ctx()` across hot-reloads or DLL unload boundaries.

### Program and game language (`ctx()->Lang`)

POEFixer works with two languages (desktop 371+), and a plugin follows each one where it belongs:

- The **program language** (**Configuration → Settings → Language**) is the language of POEFixer's menus. Your plugin's own texts (labels, tooltips, messages) follow it, and `PluginI18n.h` does that for you (next subsection).
- The **game language** (**Game language** on the same page; detected from the game unless the player picks one) is the language the Path of Exile 2 client runs in. Game text you show or match (item names, mod lines, texts read from the UI tree) is in this language. It can differ from the program language: a player may run POEFixer in English and the game in Russian.

```cpp
const PluginSDK::GameLanguageInfo game = ctx()->Lang.GameLanguage();
// game.gameCode "ru", game.csdName "Russian"; English with game.known == false on an older host
std::string line = ctx()->Inventory.FormatStatLocalized(statKey, value, 0.0f, game.csdName.c_str());
std::string ok   = ctx()->Lang.GameString("OK");   // the game's own "OK" text, in the game language
```

| Call | Gives |
|---|---|
| `UiLanguage(&revision)` | The program language as a program code: `en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW`. `revision` moves every time the host loads a language. `PluginI18n.h` reads it for you |
| `GameLanguage()` | `GameLanguageInfo`: `gameCode` (the game's own code: `en`, `fr`, `de`, `pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko-KR`, `ja-JP`), `csdName` (`English`, `Russian`, `Simplified Chinese`, ...: the `language` argument of `FormatStatLocalized`, §8), `revision` (moves only when the game language changes) and `known` |
| `GameString(id, gameCode)` | The game's own UI text (ClientStrings) for `id` (`"OK"`, `"ItemPopupCorrupted"`, ...) as the game shows it, in the language of `gameCode` (`nullptr` = the current game language); `""` when the id or the language is unknown |
| `GameDataRevision(group)` | The generation of game data the host installs and updates while it runs: `PSDK_GAMEDATA_GROUP_RADAR_ICONS` (`Resources/radar/icons.png`) and `PSDK_GAMEDATA_GROUP_DAT_SCHEMA` (`Resources/dat-schema/schema.min.json`). When it moves, read the file again and rebuild what you made from it. `0` means no data yet (on a first run the file can arrive after your plugin started: keep checking) or an unknown group |
| `HostText(key)` | The host's text for a `plugin_kit_*` key in the program language: the labels `PluginUi.h` draws itself (next subsection). `""` for any other key |
| `IsSupported()` | The host answers the program and game language, the kit texts and the game-data revisions |

Rules:

- **Never compare game text with an English literal.** A Russian client shows Russian names and buttons. Recognise things by what does not change with the language: entity and item paths, ids, control names (`GetControlName`, §9), or the game's own text in the current language (`GameString`). Price items by their identity (`LookupPriceByItem`, §14), not by the name you read.
- **Older hosts.** These calls and `LookupPriceByItem` (§14) use the six functions appended to `HostAbi` after `gamepad_get_status` (desktop 371): `get_ui_language`, `get_game_language`, `get_host_text`, `get_game_data_revision`, `lookup_price_by_item` and `get_game_string`. Every SDK call checks that the host's `size_bytes` covers its function and that the pointer is set before it calls, so nothing faults on an older host: `UiLanguage` answers `"en"`, `GameLanguage` English with `known == false`, `GameString` and `HostText` `""`, `GameDataRevision` `0`. Keep an English path for those hosts; you need no `min_host_version` 371. Code that calls the raw ABI makes the same check: `size_bytes >= offsetof(HostAbi, <field>) + sizeof(<field>)`.
- **Threads.** Every call is thread-safe. If you derive data from the game language, rebuild it when `GameLanguage().revision` moves.

### Localization (`PluginI18n.h`)

Your plugin's own texts follow the program language through `PluginI18n.h`, which `PluginSDK.h` includes. Keep one flat JSON file per program language next to your DLL and draw every user-visible text through `I18n::Tr`.

**Files.** `Plugins/<Name>/lang/` holds one file per program language, ten in all: `en.json`, `pt_BR.json`, `ru.json`, `th.json`, `de.json`, `fr.json`, `es.json`, `ja.json`, `ko.json` and `zh_TW.json` (Traditional Chinese). Each file is one JSON object whose values are all strings, in UTF-8 (a byte order mark is tolerated), at most 1 MiB, with the same keys in every file:

```json
{
  "settings_show_monsters": "Show monsters",
  "status_found": "{count} items found"
}
```

Name the keys in snake_case after where the text appears (`settings_show_monsters`). Ship `lang/` in your release zip next to the DLL (`Plugins/<Name>/lang/*.json`, §28).

**The embedded English.** `en.json` is compiled into the DLL, so English never depends on a file. `python tools/plugin_i18n/gen.py Plugins/<Name>` writes it as `src/lang_en.generated.h` (as `lang_en.generated.h` next to the project when the plugin has no `src/` folder). Include that header once, in one `.cpp`, after `PluginSDK.h`, and run the tool again whenever `en.json` changes. The header holds two declarations, sorted by key:

```cpp
inline constexpr PluginSDK::I18n::Entry kPluginLangEn[] = {
    { "settings_show_monsters", "Show monsters" },
    { "status_found", "{count} items found" },
};
inline const PluginSDK::I18n::EmbeddedEnglish g_pluginLangEn{ kPluginLangEn, std::size(kPluginLangEn) };
```

**Drawing texts.**

```cpp
using namespace PluginSDK;

ImGui::TextUnformatted(I18n::Tr("status_ready"));                         // a text
ImGui::Checkbox(I18n::TrId("settings_show_monsters"), &m_show);           // a label that is its ImGui id
const std::string count = std::to_string(n);
ImGui::TextUnformatted(I18n::TrF("status_found", { { "count", count } }).c_str());   // "{count} items found"
// The kit's Check takes its own id, so its label takes Tr:
PluginUi::Check(I18n::Tr("settings_show_monsters"), "showMonsters", &m_show, I18n::Tr("settings_show_monsters_tip"));
```

| Call | Gives |
|---|---|
| `I18n::Tr(key)` | The key's text in the program language: that language's file, else the embedded English, else the key itself. The pointer stays valid for the DLL's lifetime, also after a language switch |
| `I18n::TrF(key, { { "name", value }, ... })` | `Tr(key)` with its `{name}` placeholders filled, as a `std::string`. An argument the text does not name is ignored; a placeholder without an argument stays `{name}` |
| `I18n::TrId(key)` | `"<text>###<key>"`: the label of a widget whose ImGui id must not change with the language |
| `I18n::Language()` | The language `Tr` serves: a program code, or `"en"` when your plugin has no file for the program language |
| `I18n::Revision()` | A number that moves whenever the host loads a program language: rebuild what you cached from `Tr` when it moves |

Rules (the translation gate below checks the files):

- **Ids that never change.** Every widget whose label is its ImGui id takes `TrId`: `Checkbox`, `Button`, `TreeNode`, `BeginTabItem`, `Selectable`, `CollapsingHeader`, `MenuItem`, `Combo`. The id stays the key's in every language, so open and closed state, the selected tab and saved layouts survive a language switch. Kit helpers that take a separate id (`Check(label, id, ...)`, `Combo(id, value, items)`, `Disclosure(label, id)`) take `Tr` for their texts.
- **No printf formats.** A text is never a format: no `%d` or `%s` in a value, and pass texts to `TextUnformatted`, not `Text`. Format numbers in your code and pass them to `TrF` as named placeholders (`{count}`); a translation may move a placeholder but keeps the same names. No `###` in a value either: `TrId` adds the id.
- **Nothing translated in a `static`.** A `static` initialised from `Tr` keeps the first language for good. Call `Tr` where you draw, or rebuild cached label arrays (combo items, column headers) when `I18n::Revision()` moves.
- **Literal keys.** Write `Tr("settings_show_monsters")`, never a key built at run time: the gate finds every `Tr`, `TrF` and `TrId` key in your sources and requires it in `en.json`.
- **Longer texts.** Translations often run longer than English. Lay out with measured widths (`LabelColumn`, §27), never fixed ones, and check your tab in a long language such as German.
- **What stays English:** your log lines (`ctx()->Log`), file names, settings keys and ids. Game names (items, areas, mods) are not yours to translate: show the game's own text (previous subsection).

**The translation gate.** `python tools/plugin_i18n/gen.py --gate Plugins/<Name>` fails, one line per problem, on: a program language without its `lang/<code>.json`, an extra file in `lang/`, a file the SDK would refuse, a key missing from or extra in a language, a `{name}` set other than English's, a printf conversion or `###` in a value, and a `Tr` / `TrF` / `TrId` key in your sources that `en.json` lacks. `--check` reports an embedded English header that no longer matches `en.json`. An official plugin is published only when both pass.

**How the language reaches your plugin.** The SDK asks the host for the program language whenever the host binds your ImGui context (before `DrawUI` and `DrawSettings`) and, at most every 250 ms, from the calls above, so `Tr` follows a language switch without any code of yours. A language's file is read once, the first time your plugin meets that language, and every table read stays loaded for the DLL's lifetime (ten at most). A file the SDK refuses (not one flat object of strings, larger than 1 MiB) is logged once in the POEFixer log, and your plugin stays English in that language. A key missing from a language shows its English text. Every call works from any thread.

**Older hosts.** On a host older than 371, which cannot tell its language, `Tr` answers English and `Revision()` stays `0`. The same DLL runs there in English: localization needs no higher `min_host_version`.

**Kit texts.** `PluginUi.h` draws a few labels of its own: **Diagnostics**, `ConfirmPopup`'s default **Yes** / **Cancel**, the hotkey button's "Press a key..." prompt, **Clear** and its tooltip, and in `KeyName` the mouse buttons, the modifier keys, **None** and "Key {code}". They come from the host in the program language (`ctx()->Lang.HostText`), in English on an older host; keyboard key names stay English. Translate only the texts you pass to the kit.

**Worked example.** [`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) is localized this way: its `lang/` folder holds all ten languages, and every text of its tabs goes through `Tr`, `TrF` or `TrId`.

---

## 6. Reading game state

`ctx()->Game.GetSnapshot()` returns a value-typed `Snapshot` — a full immutable view of the current frame. `GetSnapshot()` walks `abi->entities.enumerate` and populates `snap.Entities` before returning, so the cost scales with nearby-entity count. Call it once per frame and reuse.

If you only need one entity type, pass an `EntityType` filter:

```cpp
auto monsters = ctx()->Game.GetSnapshot(PluginSDK::EntityType::Monster);
```

Only monsters enter `monsters.Entities`; `Player`, area data, maps and vitals are still populated. The SDK still visits the host's ABI entries, but skips other entity types before conversion, avoiding their string allocations and copies. Calling `GetSnapshot()` without an argument keeps all entities. Rebuild your plugin with the updated SDK to use the filter; existing compatible v6 hosts need no update, and the ABI layout and version are unchanged.

```cpp
PluginSDK::Snapshot snap = ctx()->Game.GetSnapshot();
if (snap.State != PluginSDK::GameState::InGame) return;

ctx()->Log.Info(snap.CurrentAreaName.c_str());
if (snap.IsTown || snap.IsHideout) return;  // safe area

// snap.Vitals.HPPercent, snap.Vitals.MaxES, snap.Vitals.IsPaused
// snap.Player.GridPositionX, snap.Player.Path (wstring), snap.Player.Components
// snap.Entities is a std::vector<Entity> — every nearby entity, fully populated
// snap.LargeMap / snap.MiniMap — visibility + projection inputs
// snap.AreaChangeCounter — increments each portal transition
```

What the snapshot carries directly (no further service calls needed):
- State + flags: `State`, `IsAttached`, `IsWindowValid`, `GameWindowForeground`, `IsTown`, `IsHideout`, `IsPaused`, `IsSkillTreeVisible`.
- Area: `CurrentAreaName`, `CurrentAreaHash`, `CurrentAreaLevel`, `AreaChangeCounter`.
- World: `Player` (full `Entity`), `Entities` (full `std::vector<Entity>`), `Vitals`, `LargeMap`, `MiniMap`, `WorldToScreenMatrix[16]`.
- Window: `ScreenWidth`, `ScreenHeight`, `ProcessId`, `GameWindow`, `LastUpdateTime`, `WorldToGridConvertor`.

What's **not** on the snapshot — fetch via services: inventory contents (`InventoryService`), buffs (`ComponentsService::EnumerateBuffs`), per-item mod lists (`InventoryService::ReadItemMods`), UI panels (`UiService`).

Cheap helpers when you don't need a full snapshot:

```cpp
if (ctx()->Game.IsInGame())       { ... }
if (ctx()->Game.IsForeground())   { ... }   // the game OR the POEFixer overlay window has focus
if (ctx()->Game.IsOverlayMode())  { ... }   // host is in overlay (click-through)
if (ctx()->Game.IsMenuVisible())  { ... }   // POEFixer's own menu is shown (not a game panel)
auto sz = ctx()->Game.GetScreenSize();       // ScreenSize { Width, Height } floats
HWND hw = ctx()->Game.GetGameWindow();
DWORD pid = ctx()->Game.GetProcessId();
PluginSDK::GameState st = ctx()->Game.GetState();
```

`IsForeground()` is also true while the POEFixer overlay itself has focus. A plugin that sends input to the game should also require `GetForegroundWindow() == ctx()->Game.GetGameWindow()`. The game's escape menu is `snap.IsPaused` / `GameState::Escape`.

`GetHiveblood` reads the Genesis-tree (Hiveblood) resource counter — a host-tail read routed through `GameService` (same family as `GetGold` / `GetAreaId`):

```cpp
int32_t hiveblood = 0;
if (ctx()->Game.GetHiveblood(hiveblood)) {
    // in a Genesis map: hiveblood holds the current resource count
}
// Returns false (leaving the out param untouched) when not in game, the chain
// is broken, or the host predates the tail function — always gate on the return.
```

### Area modifiers (`GetAreaMods`)

`GetAreaMods()` returns the lines of the current map's area-info panel, in panel order; it is empty outside a map. Match a modifier on `statId`, its Stats.dat Id: that string stays the same from patch to patch, while `statRowIndex` (the game's runtime stat key, Stats.dat row + 1, the numbering `EnumerateSkillStats` uses) moves whenever a game patch inserts Stats.dat rows.

```cpp
for (const auto& mod : ctx()->Game.GetAreaMods()) {
    // mod.text   "27% increased Rarity of Items found in this Area"
    // mod.statId "map_item_drop_rarity_+%"  (empty on an older host)
    // mod.value  27 (raw final value)
    if (mod.statId == "map_item_drop_rarity_+%") { /* ... */ }
}
```

A modifier whose description has two lines arrives as two entries with the same `statId`. The text and the Id come from the same row of the host's map-modifier table, so they always agree; after a game patch that inserts Stats.dat rows, both are right once the host is updated for that patch.

### Host automation lock (`IsHostAutomationActive`)

`IsHostAutomationActive()` is `true` while host automation is driving the game's input: the crafting automation, memory-mode trade and Manual Buy, the auto-stash trip (walk, dump, refill), trade recovery and the lobby auto-login. A plugin that sends input of its own (clicks, keys) should hold still while it is `true`. During crafting the host also skips plugin inventory scans (`Inventory.Scan`). `HasHostAutomationFlag()` is `false` on a host older than desktop 365, where `IsHostAutomationActive()` always answers `false`.

```cpp
if (ctx()->Game.IsHostAutomationActive()) return;   // let the host finish first
```

### Stash objects (`EnumerateStashObjects`)

Stash and guild-stash objects are often missing from `Snapshot.Entities`: the game marks many of them invalid, and the entity list drops those. The host keeps a separate stash-object list for its own stash walk and serves it to plugins while one of them asks for it with `ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects)` (§13):

```cpp
ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects);   // e.g. on entering a town / hideout
// ... a host tick later:
if (auto objects = ctx()->Game.EnumerateStashObjects()) {
    for (const auto& o : *objects) {
        // o.Domain (StashDomain::Own / Guild), o.Rank (2 = the unskinned Stash / GuildStash,
        // 1 = a skin, an affinity or a pet stash), o.GridX / o.GridY, o.WorldX/Y/Z,
        // o.EntityId, o.EntityAddress, o.Path
    }
}
ctx()->Overlay.SetEntityScanFlags(0);   // when you no longer need it
```

Objects arrive rank 2 first, so the first object of a domain is the one the host's own stash walk would pick. `std::nullopt` means "not available": nobody requests the list, the host has not built it yet (the first host tick after the request, loading, not in game) or the host predates desktop 365 (`HasStashObjects()` false). An empty vector is a real answer: this area has no stash object. Objects without a known position are left out.

### Stash tabs (`EnumerateStashTabs`)

`EnumerateStashTabs(domain)` lists the tabs of the OPEN stash panel of a domain (`StashDomain::Own` or `StashDomain::Guild`), in tab-list order, with the user's tab names and click rects in client pixels (the coordinates `ComputeScreenRect` uses):

```cpp
auto list = ctx()->Game.EnumerateStashTabs(PluginSDK::StashDomain::Own);
if (list.IsOpen()) {
    for (const auto& tab : list.Tabs) {
        if (tab.Name == "Dump" && tab.OnScreen) {
            // click (tab.CenterX(), tab.CenterY()), converted with ClientToScreen
        }
        // tab.IsActive: 1 selected, 0 not, -1 the host cannot tell
    }
}
```

- `Status`: `>= 0` the panel is open (the tab count); `-1` that panel is not open (or not in game); `-2` the domain is not supported (also on a host older than desktop 365, where `Supported` is false).
- `OnScreen` means the rect is shown and its centre lies on the screen. The tab list comes from the panel's tab dropdown when the host can read it, else from the button strip. A tab whose list entry is hidden (a collapsed list) takes the rect of its visible strip button when there is one (a button scrolled past the edge of the strip is not visible); tabs that nobody can see report `OnScreen == false` with whatever rect the host computed.
- `Toggle` is the control that opens a collapsed tab list; `Toggle.OnScreen` is true only while the list is collapsed and that control is shown (desktop 365 to 383 never name it). `IsActive` comes from the shown tab's content and from the tab strip's selected button; when the host cannot tell (or the two disagree) every tab reports -1.
- The own stash and the guild stash are told apart by whose tab grid is materialized (a player inventory or not), never by the localized header.

---

## 7. Reading components

Entities expose their components via `entity.Components` — a `ComponentAddresses` struct of `uintptr_t` addresses. Pass each address to the matching `ComponentsService::Read*` to get a value-typed snapshot.

```cpp
for (const auto& e : snap.Entities) {
    if (!e.Components.HasLife()) continue;
    PluginSDK::Life life = ctx()->Components.ReadLife(e.Components.Life);
    if (life.Valid && life.Health.Current > 0) {
        ctx()->Log.Info("alive monster");
    }
}
```

There are **21 component readers**: `ReadLife`, `ReadRender`, `ReadPositioned`, `ReadTargetable`, `ReadChest`, `ReadShrine`, `ReadStack`, `ReadCharges`, `ReadPlayer`, `ReadAnimated`, `ReadTransitionable`, `ReadTriggerableBlockage`, `ReadMinimapIcon`, `ReadStateMachine`, `ReadBase`, `ReadMods`, `ReadStats`, `ReadBuffs`, `ReadActor`, `ReadNpc`, `ReadDiesAfterTime`.

`ComponentAddresses` itself holds 24 slots: the 21 above plus three markers (`Buffs`, `WorldItem`, `AreaTransition`) and `OMP` (host-internal). `Buffs` is a presence marker — the actual buff list comes from `EnumerateBuffs`. `WorldItem` / `AreaTransition` are entity-type markers rather than real components. All slots have matching `HasX()` predicates on `ComponentAddresses`.

Collection-style readers for components with variable-size data:

```cpp
auto buffs  = ctx()->Components.EnumerateBuffs(e.Components.Buffs);            // std::vector<Buff>
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);     // std::vector<ActiveSkill>
auto stats  = ctx()->Components.EnumerateStats(e.Components.Stats);            // std::vector<StatEntry>
auto mods   = ctx()->Components.EnumerateItemMods(e.Components.Mods);          // std::vector<Mod>
auto mmods  = ctx()->Components.EnumerateMonsterMods(e.Components.OMP);        // std::vector<MonsterMod>
```

Convenience helpers (one-shot — they internally call `Read*` for you):

```cpp
float hpPct  = ctx()->Components.GetHealthPercent(e.Components.Life);
bool  alive  = ctx()->Components.IsAlive(e.Components.Life);
float esPct  = ctx()->Components.GetEsPercent(e.Components.Life);
float mpPct  = ctx()->Components.GetManaPercent(e.Components.Life);
int   rarity = ctx()->Components.GetItemRarity(e.Components.Mods);
bool  ident  = ctx()->Components.IsItemIdentified(e.Components.Mods);
int   stack  = ctx()->Components.GetStackCount(e.Components.Stack);
bool  open   = ctx()->Components.IsChestOpened(e.Components.Chest);
std::string name = ctx()->Components.GetPlayerName(e.Components.Player);
float wx, wy, wz;
if (ctx()->Components.GetWorldPosition(e.Components.Render, wx, wy, wz)) { ... }
```

**Detecting a monster's modifiers at spawn** — `EnumerateMonsterMods` reads a monster's rolled mods straight from its `ObjectMagicProperties` component (`Components.OMP`), so you can identify it the instant it appears, *before* any related buff (e.g. `abyss_lightless_well_immune_XX`) is applied. Each `MonsterMod` exposes `Id` / `Name` / `Metadata` (the Mods.dat columns) plus `Hash16` / `Hash32`:

```cpp
bool HasAmanamuMod(const PluginSDK::Entity& e) {
    if (!e.Components.HasOMP()) return false;
    for (const auto& mod : ctx()->Components.EnumerateMonsterMods(e.Components.OMP)) {
        if (mod.Id == "MonsterAbyssLightlessFaction1") return true;   // most stable key
        if (mod.Hash32 == 0xBFDA2A36) return true;
        if (mod.Metadata == "Metadata/Monsters/MonsterMods/LeagueAbyss/LightlessWells") return true;
    }
    return false;
}
```

A `Valid` flag on every returned struct lets you handle "component address was 0 / read failed" without exceptions. If you already have the parent struct (`Life`, `Mods`, …), access its fields directly rather than calling the helper again — the helper re-reads the component each time.

**Distinguishing ground effects** — many ground effects share the single entity path `Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect`, so the path alone can't tell Shocked Ground from Burning Ground. `ReadGroundEffect` resolves the entity's `GroundEffect` component and its `groundeffects.datc64` row. Pass the **entity address** (the `GroundEffect` component isn't in `Components`, so the host resolves it for you — same convention as `ReadPathfinding`), then match on `TypeId`, the stable, patch-independent key:

```cpp
for (const auto& e : snap.Entities) {
    if (e.Path != L"Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect") continue;
    PluginSDK::GroundEffect ge = ctx()->Components.ReadGroundEffect(e.Address);
    if (!ge.Valid) continue;
    // ge.TypeId -> "ShockedGround" / "IgnitedGround" / "CausticCloud" / "ChilledGround" / ...
    // ge.Radius -> world units; draw a circle at (e.WorldX, e.WorldY, e.WorldZ) of this radius
    if (ge.TypeId == "ShockedGround") {
        // highlight per your config (color/alpha keyed by ge.TypeId)
    }
}
```

The `GroundEffect` struct:

| Field | Meaning |
|---|---|
| `Valid` | `false` if the entity has no `GroundEffect` component or the read failed |
| `TypeId` | `groundeffecttypes` Id — the stable key to match on (e.g. `ShockedGround`) |
| `Radius` | Effect radius in world units; `0` when the variant leaves it unset |
| `EndEffect` | End behaviour: `fadeout` / `close` / `end` |
| `BuffVisual1` | `buffvisuals` Id (e.g. `ground_fire_burn_white`); empty if unset |
| `BuffVisual2` | `buffdefinitions` Name (e.g. `ground_tar_gold`); empty if unset |
| `AoFile` | First `.ao`/`.aoc` visual path; empty if none |
| `GroundEffectsRowAddr` / `GroundEffectTypesRowAddr` | Raw dat-row pointers (session-stable) for advanced cross-referencing |

The effect's world position comes from the entity itself (`Entity.WorldX/Y/Z`, or the `Render`/`Positioned` components), so it isn't duplicated on the struct. `ReadGroundEffect` re-reads on each call, so cache the result per scan interval. It returns an invalid `GroundEffect` on hosts built before this API (it lives on the SDK v6 append-only tail and is null-checked).

### ActiveSkill fields

`EnumerateActiveSkills(actorAddr)` returns one `ActiveSkill` per granted/socketed skill on the entity's `Actor`. Beyond `Name`, the struct carries cooldown state and a decoded gem-socket descriptor:

| Field | Meaning |
|---|---|
| `Name` | Skill internal name |
| `CurrentSize` / `TotalUses` / `UseStage` | Stage / use counters (raw) |
| `CastType` | Raw cast-type id |
| `TotalCooldownMs` | Full cooldown duration, milliseconds |
| `CanBeUsed` | Host "usable right now" flag |
| `MaxUses` | Cooldown charges the skill has (`0` = not cooldown-bound) |
| `TotalActiveCooldowns` | Charges currently on cooldown. **Remaining uses = `MaxUses - TotalActiveCooldowns`** when `MaxUses > 0`. |
| `GrantedEffectsPerLevelAddr`, `ActiveSkillsDatAddr`, `GrantedEffectStatSetsPerLevelAddr`, `SkillDetailsAddr` | Raw DAT-row addresses — pass to `ctx()->Memory.Read*` for deeper skill data. |
| `EquipmentInfoPacked` | Raw packed gem/socket word (decoded into `Equipment`, below). |

The packed word is decoded for you into `skill.Equipment`:

| `Equipment` field | Meaning |
|---|---|
| `GemNameHash` | Upper 16 bits — gem identity hash |
| `InventorySlot` | 1-based equipment slot the gem sits in |
| `LinkIndex` | Link-group index within the item |
| `SocketIndex` | Socket index within the link group |
| `UnknownFlag` / `CanBeOnPlayerItem` | Residual flags (bit layout in `PluginSDK.h`) |

```cpp
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);
for (const auto& s : skills) {
    if (s.MaxUses > 0) {
        int remaining = s.MaxUses - s.TotalActiveCooldowns;
        ctx()->Log.Info((s.Name + ": " + std::to_string(remaining) +
                         "/" + std::to_string(s.MaxUses) + " charges").c_str());
    }
    // s.Equipment.LinkIndex / s.Equipment.SocketIndex — where the gem sits
}
```

### Per-skill evaluated stats & DPS (`EnumerateSkillStats`)

`EnumerateSkillStats(skillDetailsAddr)` exposes the game's own evaluated stat containers for one skill — including the DPS family the in-game skills panel shows. Pass `ActiveSkill::SkillDetailsAddr` from an `EnumerateActiveSkills` result of the **same frame** (skill addresses go stale across frames/area changes; a stale address safely returns an empty vector, as does a host built before this API).

Each returned `SkillStatEntry` is `{SetIndex, StatId, Value}`:

- **`SetIndex 0` is the skill's current-context stat set** — present on every skill, persistent (survives closed panels), and the exact source of the skills-panel DPS line.
- Later sets are the skill's per-part stat sets — for summon/command skills the minion-side stats live there.
- `StatId` is the **Stats.dat row index + 1** (the engine's runtime stat key; `0` is the game's "no stat" sentinel). Resolve names by dumping `Stats.dat`.
- `Value` is a raw `int32`; many DPS-family stats are ×100 fixed-point.

Useful runtime ids:

| StatId (PoE2 1.0.1) | Stat (Stats.dat row + 1) | Scaling |
|---|---|---|
| 690 | `hundred_times_attacks_per_second` | ×100 |
| 691 | `hundred_times_damage_per_second` | ×100 |
| 694 | `hundred_times_casts_per_second` | ×100 |
| 1965 / 1966 | `hundred_times_average_damage_per_hit` / `..._per_skill_use` | ×100 |
| 693 | `base_spell_cast_time_ms` | ms |
| 2063 | `skill_show_average_damage_instead_of_dps` | flag |

```cpp
auto skills = ctx()->Components.EnumerateActiveSkills(snap.Player.Components.Actor);
for (const auto& s : skills) {
    for (const auto& st : ctx()->Components.EnumerateSkillStats(s.SkillDetailsAddr)) {
        if (st.StatId == 691) {  // hundred_times_damage_per_second
            ctx()->Log.Info((s.Name + " DPS: " +
                             std::to_string(st.Value / 100.0)).c_str());
        }
    }
}
```

Caveats worth knowing:

- **The DPS family is virtual.** The engine computes those stats via callbacks (`DPS = rate/100 × avg damage`) and stores the result only for contexts it displayed. The current-context set carries the last value the game itself evaluated; alt contexts (infusion tooltip tabs, weapon-swap previews) are evaluated transiently on hover and are not persistently readable. Values can therefore lag the live tooltip by a few percent on monsters with dynamic damage buffs — the game's own skill list and tooltip disagree the same way.
- **Minion DPS lives on the minion.** A summon skill's own sets only describe the summon; the "Basic Attack" numbers of the tooltip come from the minion entity's Actor — enumerate entities, find the friendly monster, then `EnumerateActiveSkills(minion.Components.Actor)` → `EnumerateSkillStats(...)` on its attack skill.
- `EnumerateActiveSkills` returns **two entries per skill name** (different evaluation contexts, e.g. weapon sets) — query both if you're hunting a specific stat.

### Entity fields

Every `Entity` (including `snap.Player` and members of `snap.Entities`) carries the same set of fields:

| Group | Fields |
|---|---|
| Identity | `Id`, `Address`, `EntityDetailsAddress`, `RenderComponentAddress`, `IsValid` |
| Classification | `EntityType`, `EntitySubtype`, `EntityState`, `Rarity`, `Reaction`, `Zone` (`NearbyZone`: InnerCircle≈60 / OuterCircle≈120 / Far) |
| Position | `GridPositionX`, `GridPositionY`, `TerrainHeight`, `WorldX/Y/Z`, `ModelBoundsZ` |
| Quick vitals | `CurrentHP`, `MaxHP`, `CurrentES`, `MaxES` (avoids a `ReadLife` if you only need the totals) |
| Strings | `Path` (`std::wstring`, `Metadata/...`), `PlayerName` (`std::wstring`), `TgtPath` (`std::string`, reserved, always empty) |
| State | `IsSleeping`, `IsChestOpened` |
| Components | `Components` (`ComponentAddresses` sub-struct) |

### Watching a specific entity

To track one entity across frames (e.g. a chest the player is opening) without scanning the full entity list each frame, ask for it by id: `GetWatchedComponents(id)` answers for every entity in the host's current list, watched or not, and returns `std::nullopt` when the entity is not in it. Nothing keeps an entity readable after it has left the list, so ask again on every frame and never keep the addresses. `Watch(id)` pins nothing: it only marks the id, and `IsWatched(id)` then tells whether the host has seen that entity awake. That answer stays `true` after the entity has left, until `Unwatch(id)` or until the game detaches, and the marks are shared by all plugins.

```cpp
// On every frame:
if (auto opt = ctx()->Entities.GetWatchedComponents(entityId)) {
    PluginSDK::ComponentAddresses comps = *opt;
    PluginSDK::Life l = ctx()->Components.ReadLife(comps.Life);
}

ctx()->Entities.Watch(entityId);
// ...later:
bool seen = ctx()->Entities.IsWatched(entityId);
ctx()->Entities.Unwatch(entityId);
```

`FindById(id)` returns `std::optional<Entity>` for one-shot lookups, and `GetPlayer()` always returns the local player.

### Ground items (WorldItem containers)

Items dropped on the ground appear in `snap.Entities` as `EntityType::Item` entities at path `Metadata/MiscellaneousObjects/WorldItem`. These are **container entities** — they don't carry `Mods` / `Base` / `Stack` / `Sockets` directly. The real item entity lives one indirection away.

To get the inner item entity as a regular `Entity` snapshot, use `Entities.GetWorldItemInner`:

```cpp
for (const auto& e : snap.Entities) {
    if (e.EntityType != PluginSDK::EntityType::Item) continue;
    auto inner = ctx()->Entities.GetWorldItemInner(e.Address);
    if (!inner) continue;  // mid-spawn, retry next frame
    // inner->Path        — "Metadata/Items/Armours/Gloves/..."
    // inner->Components  — Mods / Base / Stack / Sockets / etc.
    PluginSDK::Mods mods = ctx()->Components.ReadMods(inner->Components.Mods);
    int iLvl   = mods.ItemLevel;
    int rarity = mods.Rarity;
}
```

`GetWorldItemInner` only succeeds on real WorldItem containers — calling it with an inventory item address returns `std::nullopt`. If you want the same data shape as for inventory items (without manually walking components), the `Inventory.ReadItem*` family in the next section auto-resolves WorldItem containers transparently.

---

## 8. Inventory

`ctx()->Inventory.Scan(inventoryId)` triggers a host-side rescan. Use `-1` to scan all inventories.

```cpp
ctx()->Inventory.Scan(-1);
std::vector<PluginSDK::Inventory> all = ctx()->Inventory.GetAll();

for (const auto& inv : all) {
    const char* name = ctx()->Inventory.GetName(inv.InventoryId);
    ctx()->Log.Info(name);
    for (const auto& item : inv.Items) {
        ctx()->Log.Info(item.BaseTypeName.c_str());
        // item.SlotX, item.SlotY, item.Width, item.Height (grid metrics)
        // item.StackCount, item.IsCurrency
        // item.Path (Metadata/Items/...), item.BaseTypeName, item.UniqueName
        // item.Address — entity address for direct lookups below
        // item.Rarity, ItemLevel, RequiredLevel, IsIdentified, IsCorrupted and
        // CraftedModCount are always 0 in listings: read them per item with
        // ReadItemRarity(item.Address) / ReadItemMods(item.Address).
    }
}
```

Each `Inventory` also exposes a `Grid` struct describing where the inventory is drawn on screen:

```cpp
if (inv.Grid.Valid) {
    float originX = inv.Grid.GridScreenX;
    float originY = inv.Grid.GridScreenY;
    float cell    = inv.Grid.CellSize;
    // Slot (x, y) screen-space top-left = (originX + x*cell, originY + y*cell)
}
```

To grab a single inventory by id (returns the same struct with `Items` already populated):

```cpp
PluginSDK::Inventory backpack = ctx()->Inventory.Get(/*inventoryId=*/1);   // 1 = MainInventory1, the 12x5 backpack
```

Or if you only want the item vector without the wrapping struct:

```cpp
std::vector<PluginSDK::InventoryItem> items = ctx()->Inventory.GetItems(1);
```

Common ids: `1` the backpack (`MainInventory1`, 12x5), `12` the flask belt, `13` the item on the cursor (`Cursor1`), `10001` the open Ritual shop (the "Favours" window, `"RitualShop"`), `10002` the open guild stash tab (below), `10003` the open tab of an NPC shop (below; by id only, never in `GetAll()`), `10004` the open item window of a chest (below; by id only, never in `GetAll()`), `10100` to `10163` the tabs of the player's own merchant shop (below; by id only, never in `GetAll()`). Own stash tabs appear as further ids while their panel is visible. Listings refresh only after `Scan`: read them a frame or two (≥ 60 ms) later, and expect plugin scans to be skipped while the host's crafting automation runs (it raises `ctx()->Game.IsHostAutomationActive()`, §6).

`PluginAbi.h` names the reserved ids: `PSDK_INVENTORY_ID_RITUAL_SHOP` (`10001`), `PSDK_INVENTORY_ID_GUILD_STASH` (`10002`), `PSDK_INVENTORY_ID_NPC_SHOP` (`10003`), and `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST` (`10100`) with `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT` (`64`). Use the names rather than the numbers. The item container `10004` (below) has no name there yet: use the number.

### Guild stash — the reserved id `10002`

The currently open **Guild Stash tab** is published as its own synthesized inventory under the reserved id `PSDK_INVENTORY_ID_GUILD_STASH` (`10002`), with `GetName()` returning `"GuildStash1"`. The guild tab does not exist in the game's own player-inventory list, so this is the only way to reach it — and the way to tell guild storage apart from the player's personal stash tabs before depositing or withdrawing:

```cpp
for (const auto& inv : ctx()->Inventory.GetAll()) {
    if (PluginSDK::IsGuildStashInventory(inv)) {
        // The OPEN guild tab: full grid + items, same layout as any other inventory.
    }
}
```

Contract details:

- **One id covers the whole guild stash.** The game materializes only the *selected* guild tab, so switching tabs republishes id `10002` with the new tab's grid and items, and closing the panel removes it from `GetAll()`/`Get()` entirely.
- Grid geometry, per-item screen rects (including guild special tabs like Currency/Waystone) and all per-item helpers work exactly as for personal tabs.
- This is a data-level contract (no ABI change, SDK stays v6): on hosts that predate the guild publisher the id simply never appears. Prefer `PluginSDK::IsGuildStashInventoryId(id)` / the `"GuildStash"` name prefix over hardcoding the number.

### NPC shop — the reserved id `10003` (desktop 392+)

The open tab of an NPC shop, the game's **"Buy or Sell"** window (a town vendor, a gambler, a player merchant's shop), is published as its own synthesized inventory under the reserved id `10003`, with `GetName()` returning `"NpcShop"`. The shop's stock is not in the game's player-inventory list, so this is the way to read it without hovering any item: every item comes with its `Address` and its rectangle on screen.

```cpp
constexpr int kNpcShopInventoryId = PSDK_INVENTORY_ID_NPC_SHOP;   // 10003

// Ask again every few hundred ms while you need the shop, not every frame: every scan walks
// the game's UI, and on hosts before desktop 426 a request replaces another plugin's pending one.
if (now - lastShopScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kNpcShopInventoryId);   // asynchronous: the reading arrives a frame or two later
    lastShopScan = now;
}
PluginSDK::InventorySnapshot shop = ctx()->Inventory.ReadSnapshot(kNpcShopInventoryId);
if (shop.Ready && shop.Value.Grid.Valid) {
    for (const auto& item : shop.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: the item's rectangle on screen
        // item.SlotX / SlotY / Width / Height: its cells in the tab's grid
        // ctx()->Inventory.ReadItemMods(item.Address): its mods (cache them, see below)
    }
}
```

Contract details:

- **By id only, on demand.** `Get(10003)`, `GetItems(10003)` and `ReadSnapshot(10003)` answer it; `GetAll()` never lists it (plugins that walk `GetAll()` take any grid that is not a player inventory for an open stash, and a Ctrl+click on a vendor's stock buys it). The host reads the shop on your `Scan(10003)`, on every full scan for 5 seconds after your last one (the host's own and other plugins'), and in that time on scans of other inventories too while `10003` is already published; once nobody has asked for 5 seconds the next full scan removes it. So keep calling `Scan(10003)` (every 250–1000 ms) while you draw.
- **Only the open tab.** The game keeps every tab of the window in memory, and the host publishes the one on screen. Switching tabs republishes `10003` with the new tab's items.
- **Closing the window.** Only a scan changes the reading. After the window closes, `Scan(10003)` or a full `Scan(-1)` removes `10003`; a scan of another inventory keeps the last reading for `Get` / `GetItems` with `Grid.Valid == false`, every `ScreenValid == false` and the inventory's own `Address` 0, and `ReadSnapshot(10003)` is then not `Ready`. Until some scan runs, the last reading stays exactly as it was, still `Grid.Valid`: that is why you keep scanning while you draw. While the window is open but shows no tab grid (a deal on screen, a tab switch caught mid-way), the last reading is kept the same way, off screen.
- **Every item has its rectangle.** The shop grid is uniform, and the host does the grid math for you: `ScreenValid` is `true` on every item of a reading whose `Grid.Valid` is `true` (for other uniform grids it stays `false` and you use `Grid`, above).
- **Mods.** `item.Address` works with every `ReadItem*` call and with `ReadItemMods`. A vendor's ordinary stock carries its mods; a gambler's stock carries none (the game does not know them before the purchase), so `ReadItemMods` returns empty lists there. Read an item's mods once rather than every frame, and keep them by `item.Address` together with `item.Path`, `SlotX` and `SlotY`; forget them when `10003` disappears or the area changes, because the game reuses item addresses after a restock.
- This is a data-level contract (no ABI change, SDK stays v6). An older host never publishes the id, and its `GetName(10003)` returns `"Inventory_10003"`, which tells a plugin which host it runs on.

### Item container — the reserved id `10004` (desktop 415+)

The open item window of a chest (the game's `GenericItemContainer`; for example the **"War Spoils"** reward chest, which says **"Take 1 item"**) is published as its own synthesized inventory under the reserved id `10004`, with `GetName()` returning `"ItemContainer"`. The chest's items are not in the game's player-inventory list, so this is the way to read them without hovering any item: every item comes with its `Address` and its rectangle on screen.

```cpp
constexpr int kItemContainerInventoryId = 10004;   // no PSDK_INVENTORY_ID_* name yet

// Ask every few hundred ms while you draw, not every frame; a full Scan(-1) you run anyway reads it too.
if (now - lastChestScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kItemContainerInventoryId);   // asynchronous: the reading arrives a frame or two later
    lastChestScan = now;
}
PluginSDK::InventorySnapshot chest = ctx()->Inventory.ReadSnapshot(kItemContainerInventoryId);
if (chest.Ready && chest.Value.Grid.Valid) {
    for (const auto& item : chest.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: the item's rectangle on screen
    }
}
```

Contract details:

- **By id only.** `Get(10004)`, `GetItems(10004)` and `ReadSnapshot(10004)` answer it; `GetAll()` never lists it (plugins that walk `GetAll()` take any grid that is not a player inventory for an open stash, and a Ctrl+click in the chest's window takes the item). The host reads the window on your `Scan(10004)` and, unlike the NPC shop, on every full scan while the window is open, whoever asked for that scan (the host itself or any plugin); while `10004` is published, scans of other inventories read it again too. If you do not run full scans yourself, keep calling `Scan(10004)` (every 250–1000 ms) while you draw.
- **Closing the window.** Only a scan changes the reading. After the window closes, `Scan(10004)` or a full `Scan(-1)` removes `10004`; a scan of another inventory keeps the last reading for `Get` / `GetItems` with `Grid.Valid == false`, every `ScreenValid == false` and the inventory's own `Address` 0, and `ReadSnapshot(10004)` is then not `Ready`. Until some scan runs, the last reading stays exactly as it was, still `Grid.Valid`.
- **Every item has its rectangle.** The chest's grid is uniform (12x12 for War Spoils), so `ScreenValid` is `true` on every item of a reading whose `Grid.Valid` is `true`.
- **Mods.** `item.Address` works with every `ReadItem*` call and with `ReadItemMods`. Forget what you keep by `item.Address` when `10004` disappears or the area changes: the game reuses item addresses.
- This is a data-level contract (no ABI change, SDK stays v6). An older host never publishes the id, and its `GetName(10004)` returns `"Inventory_10004"`, which tells a plugin which host it runs on.

### Merchant tabs — the reserved ids `10100+` (desktop 395+)

The tabs of the player's own merchant shop, the **"Manage Shop"** window of Ange, the merchant in the player's hideout, are published as synthesized inventories under the reserved ids `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k` (`10100 + k`, k from 0 to `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT - 1` = 63), every one with `GetName()` returning `"MerchantTab"`. A loaded tab stays readable after the window closes, so a plugin can show the player's listings, with their prices and locks (`ReadItemListing`, below), without hovering any item.

```cpp
// Ask every 250-1000 ms while you show the tabs, not every frame.
if (now - lastMerchantScan >= std::chrono::milliseconds(500)) {
    ctx()->Inventory.ScanMerchantTabs();   // asynchronous: the readings arrive a frame or two later
    lastMerchantScan = now;
}
for (int k = 0; k < PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT; ++k) {
    const int id = PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k;   // k is not the tab's number on screen
    PluginSDK::InventorySnapshot tab = ctx()->Inventory.ReadSnapshot(id);
    if (!tab.Ready) continue;                      // not loaded, or not asked for in the last 5 s
    if (tab.ScanStamp == lastStamp[k]) continue;   // nothing new since you last read this tab
    lastStamp[k] = tab.ScanStamp;
    for (const auto& item : tab.Value.Items) {
        // Read now, with this scan's address: the game replaces a listed item's entity
        // whenever its listing changes.
        PluginSDK::ItemListing listing = ctx()->Inventory.ReadItemListing(item.Address);
        // Keep the result by (id, item.SlotX, item.SlotY, item.Path), never by item.Address.
        // item.ScreenValid: item.ScreenX / ScreenY / ScreenW / ScreenH while this tab is on screen
    }
}
```

Contract details:

- **By id only, on demand.** `Scan(id)`, `Get`, `GetItems` and `ReadSnapshot` take the merchant ids; `GetAll()` never lists them. A Ctrl+click on a listed item takes it out of the shop, so never treat a merchant tab as a stash. `PluginSDK::IsMerchantTabInventoryId(id)` tells the range.
- **Only in your own hideout, only tabs the player has shown.** The game loads a tab's items when the player first shows that tab in the Manage Shop window after entering the hideout; until then the tab is absent, not empty. Ask the player to open Manage Shop and click each tab once. Leaving the hideout drops every tab, and after coming back each one has to be shown again. A loaded tab stays readable with the window closed.
- **The number k is not the tab's number on screen**, and the ids say nothing about the order of the tabs there. Probe the whole range, as above.
- **Keep asking.** A tab is published only while a plugin has asked for merchant tabs in the last 5 seconds, and every publication reads the tab again: the game can replace a listed item's entity even while the window is closed. A reading older than 5 seconds is absent to `Get`, `GetItems` and `ReadSnapshot`, also when no scan runs any more. So keep asking every 250–1000 ms while you show them.
- **Several tabs: `ScanMerchantTabs()`.** `ScanMerchantTabs()` is the only way to keep several tabs published: it asks for the first id, which tells the host that a plugin wants the merchant tabs, and then for a full scan, which reads every loaded tab. A `Scan(id)` of one merchant id reads only that tab, and the other tabs drop out within 5 seconds; use it only in a plugin that shows a single tab it has already seen `Ready`. Two `Scan(id)` requests in the same frame replace each other (hosts before desktop 426 keep one pending request), so `Scan(10100); Scan(10101);` reads only `10101`. Do not probe the 64 ids with `Scan(id)`, one per frame, to find the loaded tabs: every scan walks the game's whole UI tree.
- **Item addresses change.** The game replaces a listed item's entity whenever it updates the listing (the item listed, its short grace over, its lock over). Key what you keep by tab id + `SlotX` / `SlotY` + `Path`, never by `Address`, and pass `ReadItemListing`, `ReadItemGrantedSkills` and the other `ReadItem*` calls only an `Address` from a scan of the last second.
- **Rectangles only on screen.** `Grid.Valid` and every item's `ScreenValid` with `ScreenX` / `ScreenY` / `ScreenW` / `ScreenH` are set only while that tab's grid is on screen. The cells of this grid need not be square: use the item's own rectangle, not `Grid.CellSize`.
- This is a data-level contract for the ids (no ABI change, SDK stays v6). An older host never publishes them, and its `GetName(10100)` returns `"Inventory_10100"`. Hosts before these ids listed the loaded tabs in `GetAll()` under negative ids: do not rely on those.

### Reading a listing (`ReadItemListing`) (desktop 395+)

`ReadItemListing(item)` reads one item's listing from the game: the note on it, the price in that note and the item's lock state. Each call reads the game anew (nothing is cached), from any thread. `item` is an inventory item's `Address` from a scan of the last second, or a WorldItem on the ground.

```cpp
PluginSDK::ItemListing l = ctx()->Inventory.ReadItemListing(item.Address);
if (!l.Supported) {
    // An older host: the call is not there.
} else if (l.Status == 1) {
    if (l.HasPrice) {
        // "~b/o 75 divine": l.PriceKind == PSDK_LISTING_PRICE_BO, l.Amount == 75.0, l.Currency == "divine"
    }
    if (l.Locked) {
        // The game shows the padlock. l.LockUntilUnix estimates when it goes away.
    }
} else if (l.Status == -2) {
    // The host cannot read game memory now: ask again later.
}
```

| `ItemListing` field | Meaning |
|---|---|
| `Supported` | `false` on a host older than this call (`HasItemListing()` tells it up front) |
| `Status` | `1` read (an item without a note too); `-1` unreadable (no item at the address any more, or a value the host does not trust); `-2` the host cannot read game memory now (no game, or no game data for this game version yet): ask again later. The other fields are filled only with `1` |
| `HasNote` / `Note` | The item carries a note; `Note` is the whole note, UTF-8 |
| `PriceKind` | The note's leading word, compared case-insensitively: `PSDK_LISTING_PRICE_BO` (`~b/o`), `PSDK_LISTING_PRICE_PRICE` (`~price`), `PSDK_LISTING_PRICE_ABO` (`~a/b/o`), `PSDK_LISTING_PRICE_EABO` (`=a/b/o`), `PSDK_LISTING_PRICE_SKIP` (`~skip`, never a price), `PSDK_LISTING_PRICE_NONE` (no note, or another word) |
| `HasPrice` / `Amount` / `Currency` | The note holds a price: `Amount` is greater than 0 and not always whole (`5.5`, `1/2` = 0.5); `Currency` is the currency code as the note writes it (below) |
| `Locked` / `LockUntilUnix` | The game shows the padlock on the item; `LockUntilUnix` is when the lock ends, in unix seconds (0 = none), an estimate (below) |
| `EditGrace` | The game marks the listing as being in its short grace after a price change, before the lock begins |
| `Secured` | The game marks the listing as secured by a buyer |
| `CannotRemove` | The game marks the listing as one the seller cannot take out now |

- **The lock end is an estimate.** `Locked` mirrors the game's padlock. The game's server lifts the lock with an update, sometimes earlier than `LockUntilUnix`; `Locked` with an end already in the past means that update has not arrived yet. Read the listing again after the next scan rather than counting down to the second.
- **`EditGrace`, `Secured` and `CannotRemove`** mirror marks the game keeps on the listing. Show them as the game's hints: whether the game lets the player reprice or remove an item is decided by the game.
- **Currency codes.** `Currency` is the code as the note writes it, for example `"divine"`: match strings, there is no numeric currency id. A note typed by hand may name any word of 1 to 31 ASCII characters, so treat a code you do not know as unknown. The codes of the game's own price list at the time of writing, in its order:

| Code | Currency |
|---|---|
| `exalted` | Exalted Orb |
| `greater-exalted-orb` | Greater Exalted Orb |
| `perfect-exalted-orb` | Perfect Exalted Orb |
| `divine` | Divine Orb |
| `chaos` | Chaos Orb |
| `greater-chaos-orb` | Greater Chaos Orb |
| `perfect-chaos-orb` | Perfect Chaos Orb |
| `alch` | Orb of Alchemy |
| `annul` | Orb of Annulment |
| `regal` | Regal Orb |
| `greater-regal-orb` | Greater Regal Orb |
| `perfect-regal-orb` | Perfect Regal Orb |
| `transmute` | Orb of Transmutation |
| `greater-orb-of-transmutation` | Greater Orb of Transmutation |
| `perfect-orb-of-transmutation` | Perfect Orb of Transmutation |
| `aug` | Orb of Augmentation |
| `greater-orb-of-augmentation` | Greater Orb of Augmentation |
| `perfect-orb-of-augmentation` | Perfect Orb of Augmentation |
| `chance` | Orb of Chance |
| `vaal` | Vaal Orb |
| `artificers` | Artificer's Orb |
| `fracturing-orb` | Fracturing Orb |
| `mirror` | Mirror of Kalandra |
| `wisdom` | Scroll of Wisdom |

- **The raw call.** `HostAbi::read_item_listing(item, &abi, note, note_size)`: set `abi.size_bytes = sizeof(ItemListingAbi)` first; the host fills at most that many bytes, writes the number it filled back into `size_bytes` and leaves the bytes after them untouched. The note comes NUL-terminated and cut on a character boundary to fit; a NULL `note` or a `note_size` of 0 asks only for `abi.note_bytes`, the note's full length. It returns `Status` as above, and `0` when `abi` is NULL or its `size_bytes` does not cover `flags`. `ReadItemListing` does all of this for you and asks again when a note does not fit in 1 KiB.

### Skills an item grants (`ReadItemGrantedSkills`) (desktop 395+)

Some items grant a skill: an amulet that rolled one of several skills, a staff, a sceptre. `ReadItemMods` shows the mod behind it, not the skill. `ReadItemGrantedSkills(item)` lists the skills themselves, each with its gem's level, for any item: equipped, in the backpack or a stash tab, in a merchant tab, or on the ground (a WorldItem).

```cpp
PluginSDK::GrantedSkillList g = ctx()->Inventory.ReadItemGrantedSkills(item.Address);
if (g.Supported && g.Status > 0) {
    for (const PluginSDK::GrantedSkill& s : g.Skills) {
        // s.Name:  the gem's name in the game's language, UTF-8 (usually the skill's name)
        // s.Path:  its metadata path, "Metadata/Items/Gems/SkillGem..." (compare case-insensitively)
        // s.Level: 1-40, or -1 when unreadable
    }
}
```

- `Status`: the number of skills (`Skills` holds them, in the item's order); `0` the item grants none (a belt, most items); `-1` unreadable; `-2` the host cannot read game memory now: ask again later. `Supported` is `false` on a host older than this call (`HasGrantedSkills()` tells it up front).
- `Name` is the gem's name, usually the skill's; it can be shorter than the skill's own name (for example a sceptre's "Skeletal Warrior" for the skill "Skeletal Warrior Minion"). It comes in the game's language (see "Localized item text" below); for a key that does not change with the language use `Path`, compared case-insensitively (the game writes some paths with a lower-case `items`).
- `Level` is -1 when the host cannot read it; the rest of the entry still holds.
- `GemEntity`, the gem's entity, changes whenever the game re-sends the item, like `item.Address`: do not keep it.
- Each call reads the game anew: read an item's skills once (for a merchant tab, once per new scan), not every frame.
- **The raw call.** `HostAbi::enumerate_item_granted_skills(item, cb, userdata)` visits one `GrantedSkillAbi` per skill (its strings are valid only during the callback; `cb` returns 0 to stop; a NULL `cb` only counts) and returns the number visited, or -1 / -2 as above.

### The Well of Souls (`ReadUnveilOptions`) (desktop 396+)

The Well of Souls is the window where an item's unrevealed modifier is revealed: the player puts the item in the well's slot and presses Reveal, the game offers three modifiers, and the player clicks one and presses Confirm. The text on screen carries no tier. `ReadUnveilOptions()` lists the offers on screen, each with its Mods.dat row, its rolled values and its tier for the item in the slot, numbered as the game's advanced tooltip numbers it. Each call reads the game anew (nothing is cached), from any thread.

```cpp
// While the window is open: a few times a second, not every frame.
if (now - lastWellRead >= std::chrono::milliseconds(250)) {
    lastWellRead = now;
    PluginSDK::UnveilOptionList offers = ctx()->Inventory.ReadUnveilOptions();
    if (offers.Supported && offers.Status > 0) {
        for (const PluginSDK::UnveilOption& o : offers.Options) {
            // o.Index: the game's option number (0, 1, 2 in display order); o.Selected: the one clicked
            // o.Id / o.Hash32 / o.Level / o.GenerationType (1 prefix, 2 suffix): its Mods.dat row
            // o.Tier of o.TierCount: 1 = best for the class of the item in the slot; 0 = no tier
            // o.ItemEntity: the item in the slot
            std::string line = std::to_string(o.Index) + " " + o.Id + " T" + std::to_string(o.Tier);
            for (int32_t v : o.Values) line += " " + std::to_string(v);   // the raw rolled values
            ctx()->Log.Info(line.c_str());   // "0 LocalAddedLightningDamageTwoHand6 T5 3 97" on a crossbow
        }
    }
}
```

Contract details:

- **Only the offers on screen.** `Status`: the number of offers (`Options` holds them in the game's option order); `0` none on screen (the window is closed, open but not revealed yet, or not found); `-1` unreadable (a value the host does not trust; never a partial list); `-2` the host cannot read game memory now (no game, or no game data for this game version yet): ask again later. A `-1` can be momentary (a read that races Reveal, a reroll or a click): keep the last good list and ask again on the next poll. `Supported` is `false` on a host older than this call (`HasUnveilOptions()` tells it up front). The game keeps the last offers in memory after the window closes and before the next Reveal; the call never reports them.
- **Poll while the window is open**, a few times a second at most (every 250–500 ms), not every frame. During the reveal animation the offers appear one by one, so the count can grow from 1 to 3 over a few calls. Each call searches the game's UI from its root, as `FindElements` from the root does, so poll only where the well can be open, and preferably not from `DrawUI` on every frame.
- **Key an offer by `Index`** (and `Hash32`), never by an address: the game builds new offer elements at each Reveal, and the same item is offered the same modifiers again. `Selected` is `true` on the offer the player clicked (Confirm not pressed yet); at most one offer is selected.
- **The modifier.** `Id`, `Hash32` and `Level` are its Mods.dat row's `Id` (ASCII), `HASH32` and `Level`: match by `Hash32` or `Id`, never by the text on screen. `GenerationType` is 1 for a prefix, 2 for a suffix or 3 (Mods.dat GenerationType 3); a modifier of any other type makes the whole call `-1`. `AffixName` is the affix name in the game's language, UTF-8 (see "Localized item text" below).
- **`Tier`** is the number the game's advanced item tooltip (Alt) shows for that modifier on that item, 1 = best, from POEFixer's per-class mod catalog for the class of the item in the slot; `TierCount` is how many tiers the modifier has in that class. `0` (with `TierCount` 0) means no tier: a modifier without tiers (the lich modifiers of Amanamu, Ulaman and Kurgal have a single row per stat), one the catalog does not list for this class, or no item read in the slot. After a game patch the tier is as current as the host's mod catalog.
- **`Values`** are the modifier's rolled raw stat values in its stat order (at most 8), as `ReadItemMods` gives an item's mods: "Adds 3 to 97 Lightning Damage" is `{3, 97}`; a few stats are scaled on screen, for example +1.56% critical hit chance is `156`.
- **The item in the slot.** `ItemEntity` (the same on every offer) is the item in the well's slot, or 0 when the host could not read it (every `Tier` is then 0). Pass it to `ReadItemMods`, `ReadItemPath` or any other `ReadItem*` call; the game re-sends the item while the window is open, so take it from the latest call and do not keep it. The slot is also an inventory, the one named `Unveiling1`: find its id in `GetAll()` by `GetName(inv.InventoryId)` (34 on the current game; game inventory ids can change with a patch, so look it up by name), then `Scan(id)`, and a frame or two later `GetItems(id)` / `ReadSnapshot(id)` (keep calling `Scan(id)` while you read it). That works before Reveal too, and after the window closes: the item stays in the slot. The item's unrevealed modifier reads through `ReadItemMods` as the Mods.dat row `VeiledPrefix` or `VeiledSuffix`.
- **The raw call.** `HostAbi::enumerate_unveil_options(cb, userdata)` visits one `UnveilOptionAbi` per offer, in the game's option order (its strings are valid only during the callback; `cb` returns 0 to stop; a NULL `cb` only counts), and returns the number visited, or 0 / -1 / -2 as above. Unlike the other visitor structs, `UnveilOptionAbi` may grow at its end: its first field, `size_bytes`, is the size of the host's struct, and a field is there only when it lies wholly within `size_bytes`. `ReadUnveilOptions` does this for you: on an older host the fields past its struct keep their defaults.

### Item mods: two APIs, two scopes

`ComponentsService::ReadMods(addr)` returns only summary flags (`IsCorrupted`, `IsRelic`, `IsSplit`, `IsMirrored`, `IsSynthesised`, `IsIdentified`, `Rarity`, `ItemLevel`, `RequiredLevel`, `CraftedModCount`). It does **not** carry the per-kind mod lists.

For the full picture (summary + mod lists), use `InventoryService::ReadItemMods(entityAddr)`:

```cpp
PluginSDK::ItemMods im = ctx()->Inventory.ReadItemMods(item.Address);
if (!im.Valid) return;
// Same summary fields as the Mods component, plus:
for (const auto& m : im.ImplicitMods)  { ... }   // std::vector<Mod>
for (const auto& m : im.ExplicitMods)  { ... }
for (const auto& m : im.EnchantMods)   { ... }
for (const auto& m : im.HellscapeMods) { ... }
for (const auto& m : im.CrucibleMods)  { ... }
```

Other direct per-entity reads (cheaper than rescanning when you already hold an item address):

```cpp
int          rarity = ctx()->Inventory.ReadItemRarity(item.Address);
int          stack  = ctx()->Inventory.ReadItemStackCount(item.Address);
std::string  base   = ctx()->Inventory.ReadItemBaseTypeName(item.Address);
std::string  uniq   = ctx()->Inventory.ReadItemUniqueName(item.Address);
std::string  path   = ctx()->Inventory.ReadItemPath(item.Address);
```

**Ground items via the inventory API.** All five `Inventory.ReadItem*` reads above (and `ReadItemMods`) accept BOTH inventory-item addresses AND WorldItem container addresses. Container addresses are auto-resolved to the inner item before reading, so the same plugin code path works for items in bags and items on the ground:

```cpp
// `addr` may be either an inventory item address or a WorldItem container.
PluginSDK::ItemMods im = ctx()->Inventory.ReadItemMods(addr);
int          rarity   = ctx()->Inventory.ReadItemRarity(addr);
std::string  baseName = ctx()->Inventory.ReadItemBaseTypeName(addr);
```

If you need the inner item's component addresses directly (e.g. to call `ctx()->Components.ReadStack(...)` or walk sockets), use `Entities.GetWorldItemInner` from section 7 instead.

**In-game-style mod text + base / aggregated stats (v6, 2026-06-24).** Format any stat key into the same text the in-game tooltip shows, and read an item's base defensive values and aggregated map/waystone properties:

```cpp
// Render a mod the way the game does ("19% increased Monster Damage").
for (const auto& m : im.ExplicitMods) {
    std::string text = ctx()->Inventory.FormatStat(m.StatKey, m.Value0, m.Value1);
    if (!text.empty()) { /* draw `text` */ }
}

// Item base defensive values. EnergyShield is the in-game (computed) value;
// Ward/Armour/Evasion are the item's base values. Valid == false when the item
// has no Armour component (currency, gems, jewellery, waystones, ...).
PluginSDK::ItemBaseStats bs = ctx()->Inventory.ReadItemBaseStats(item.Address);
if (bs.Valid) { /* bs.EnergyShield, bs.Ward, bs.Armour, bs.Evasion */ }

// Aggregated stats keyed by stat id — e.g. a waystone's Item Rarity (8103),
// Pack Size (8104), Monster Rarity (8105), Monster Effectiveness (8106),
// Waystone Drop Chance (8107).
for (const auto& [statId, value] : ctx()->Inventory.ReadItemAggregatedStats(item.Address)) {
    // map statId -> label yourself; values are signed percentages
}
```

`FormatStat` uses the host's `.csd` stat-description set (downloaded on first use), so it returns an empty string until that data is ready — fall back to the raw `Mod` fields. `ReadItemBaseStats` / `ReadItemAggregatedStats` both accept inventory-item OR WorldItem container addresses. Pass the values as `Mod` has them: the text shows each number in the unit the game shows (1746 of `base_life_regeneration_rate_per_minute` reads `29.1 Life Regeneration per second`).

**Localized item text (host 347+).** Base type and mod names come in the game client's language as UTF-8: `InventoryItem.BaseTypeName`, `ReadItemBaseTypeName`, `Mod.AffixName`, `Base.BaseTypeName`, `Flask.BaseType`, `Charm.BaseType` and `MonsterMod.Name`; `Player.Name` is UTF-8 too. On a Korean client a Seal Relic reads `인장 유물`, not `Seal Relic`. Hosts before 347 turned every non-ASCII character into `?` (`?? ??`). `InventoryItem.UniqueName` and `ReadItemUniqueName` are English in every game language: a unique's own name (an unidentified one is named from its art) or the random name of an identified rare, so a name there does not prove a unique. `Flask.Name` and `Charm.Name` hold that name when the item has one, else the localized base type. `Path`, `Mod.Name`, `Mod.StatKey` and `Mod.Id` stay ASCII identifiers. Compare these strings byte for byte or with an ASCII-only case fold: `std::tolower` on a plain `char` does not handle UTF-8. `Ui.FindPanelByStringId` compares a UTF-8 id too, the same form `Ui.GetText` / `Ui.GetStringId` return.

`FormatStat` always returns English. `FormatStatLocalized` returns the same text in a game language of your choice, so a plugin can match what the player sees in game:

```cpp
// "Korean", "Russian", "Simplified Chinese", ... or "ko", "ru", "zh-CN", ...
bool pending = false;
std::string ko = ctx()->Inventory.FormatStatLocalized(m.StatKey, m.Value0, m.Value1, "Korean", &pending);
if (pending) {
    // The host is still loading this language: ask again on a later frame, do not cache the empty result.
} else if (ko.empty()) {
    // No text: unknown language or stat, a host whose .csd set failed to load, or a host before 347.
}
```

Languages: `English`, `French`, `German`, `Portuguese`, `Russian`, `Thai`, `Traditional Chinese`, `Simplified Chinese`, `Spanish`, `Korean`, `Japanese` (any letter case), or the short codes `en`, `fr`, `de`, `pt`/`pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko`, `ja`. `nullptr`, `""` and `"English"` return `FormatStat`'s text. The first request for a language, once the host's `.csd` set has loaded, parses that language in the background in well under a second; until then the call returns an empty string with `pending` set. The host takes the text from the `.csd` files it already downloads, which contain every language, so nothing extra is downloaded. A stat the game never translated keeps its English text, as it does in game; a host that cannot read its `stat_descriptions.csd` answers every stat in English. From desktop 371 the client's language is `ctx()->Lang.GameLanguage().csdName` (§5, "Program and game language"). An older host does not detect it: pass the one you need. For example, a plugin that already recognises the Highlight Items label knows which language the client uses.

### Flasks & charms

`ctx()->Flasks` is a convenience view over the utility belt (`Inventory[12]`) — it bundles each flask/charm's charges, active state, and per-use cost so you don't have to stitch together the Charges component, the player's Buffs, and the inventory grid yourself.

```cpp
// Life flask = slot 0, mana flask = slot 1.
if (auto f = ctx()->Flasks.GetFlask(0); f && f->Valid) {
    ctx()->Log.Info((f->Name + " " +
        std::to_string(f->ChargesCurrent) + "/" +
        std::to_string(f->PerUseEffective) +
        (f->Usable ? " [usable]" : " [empty]") +
        (f->Active ? " [active]" : "")).c_str());
}

// Charms = slots 0..2.
for (const auto& c : ctx()->Flasks.AllCharms()) {
    if (!c.Valid) continue;            // empty belt slot
    // c.Name, c.ChargesCurrent, c.Active, ...
}
```

`GetFlask(slot)` / `GetCharm(slot)` return `std::nullopt` when out of range or not in game; an equipped-but-empty slot returns a value with `Valid == false`. `AllFlasks()` / `AllCharms()` always return `FlaskSlotCount()` / `CharmSlotCount()` entries (2 / 3 on POE2), including the empty ones, so you can index by belt position.

| `Flask` field | Meaning |
|---|---|
| `ChargesCurrent`  | Charges currently stored |
| `PerUseBase`      | Charges a single use costs (raw) |
| `PerUseEffective` | `PerUseBase` after the flask's own "increased charges used" mods |
| `Usable`          | `PerUseBase > 0 && ChargesCurrent >= PerUseEffective` |
| `Active`          | The flask's buff is currently up (from the player's Buffs) |
| `IsLife` / `IsMana` | Flask type (both false = a future utility flask) |
| `Name` / `BaseType` / `Path` | Display name (unique → base fallback), base type, metadata path |
| `EntityAddress`   | Item entity — pass to `ReadItemMods` for the mod list |
| `ModCount`        | Hint for how many mods the item carries |

`Charm` has the same fields minus `PerUseEffective`, `Usable`, `IsLife`, `IsMana`.

**Reading the mod list.** Flask/charm mods are not inlined — `ModCount` is just a hint. For the actual affixes, pass `EntityAddress` to the inventory mod reader from the previous subsection:

```cpp
if (auto f = ctx()->Flasks.GetFlask(0); f && f->Valid) {
    PluginSDK::ItemMods mods = ctx()->Inventory.ReadItemMods(f->EntityAddress);
    for (const auto& m : mods.ExplicitMods) { /* m.AffixName, m.StatKey, m.Value0 */ }
}
```

**Limitation.** `PerUseEffective` applies only the flask's *own* "increased charges used" mods. The player-wide passive stat `flask_charges_used_positive_percentage` is not folded in yet, so `PerUseEffective` can under-count when a passive boosts charges used. `ChargesCurrent`, `Active`, and the mod list are exact.

---

## 9. UI tree

The game's UI tree is exposed as `uintptr_t` element addresses. Start from a root, walk children, read element fields.

The clean way to find a known panel is its control name (below), the same in every client language. `FindPanelByStringId` compares the localized text instead, and only of the parent's direct children:

```cpp
uintptr_t gameUiRoot = ctx()->Ui.GetGameUiRoot();
auto shops = ctx()->Ui.FindElements(gameUiRoot, "NPCBuyWindow", PluginSDK::UiMatchKind::ControlName,
                                    /*maxDepth*/ 2, /*visibleOnly*/ true, /*maxResults*/ 1);
uintptr_t shopPanel = shops.empty() ? 0 : shops[0];
if (shopPanel) {
    // panel is on-screen
}
```

Manual tree walking when you don't know the name:

```cpp
uintptr_t root = ctx()->Ui.GetUiRoot();
PluginSDK::UiElement e = ctx()->Ui.Read(root);
ctx()->Log.Info(("children=" + std::to_string(e.ChildCount)).c_str());

for (uintptr_t child : ctx()->Ui.GetChildren(root)) {
    std::string name = ctx()->Ui.GetControlName(child);   // "" when the element has none
    if (name == "NPCBuyWindow") { /* found it */ }
}

// Or use a known index path:
int path[] = { 5, 1, 2, 0 };
uintptr_t logInButton = ctx()->Ui.FollowPath(root, path, 4);

// Compute screen-space rect (post-scale, post-transform):
float x, y, w, h;
if (ctx()->Ui.ComputeScreenRect(shopPanel, x, y, w, h)) {
    // draw an overlay box at (x,y,w,h)
}

// Get displayed text:
std::string label = ctx()->Ui.GetText(logInButton);

int cull = ctx()->Ui.GetCullValue();  // host's UI cull threshold
```

`GetStringId` and `GetText` read the same field: the element's displayed text, as UTF-8 in the client's language (`Highlight Items` on an English client, `아이템 강조하기` on a Korean one). It is not a language-independent identifier, so an id you match against must be known for every client language: match the element's control name instead (below), or find it by structure.

> `ctx()->Sekhema.GetUiStringId()` reads that field too, cut at 255 bytes: `SekhemaHelper` reads the numbers of the trial HUD with it. In a new plugin use `GetText()`.

### Control names and search (`GetControlName`, `FindElements`)

Many UI elements also carry a **control name**: the engine's internal name for the element (`death_screen`, `respawn_button`, `NPCBuyWindow`), the same in every client language. A button usually has a control name and no text; its child label has the text and no control name. Elements without one return `""`.

```cpp
std::string name = ctx()->Ui.GetControlName(element);   // "" when the element has none
```

`FindElements` searches below a root breadth-first (shallowest first) for elements whose control name equals the text (`UiMatchKind::ControlName`), whose control name starts with it (`UiMatchKind::ControlNamePrefix`) or whose localized text equals it (`UiMatchKind::StringId`):

```cpp
using PluginSDK::UiMatchKind;
// root 0 = GetGameUiRoot(); visibleOnly: the element and every ancestor up to the root must be visible
auto screens = ctx()->Ui.FindElements(0, "death_screen", UiMatchKind::ControlName, /*maxDepth*/ 12,
                                      /*visibleOnly*/ true, /*maxResults*/ 1);
if (!screens.empty()) {
    auto buttons = ctx()->Ui.FindElements(screens[0], "respawn_at_checkpoint_button",
                                          UiMatchKind::ControlName, 8, true, 1);
    float x, y, w, h;
    if (!buttons.empty() && ctx()->Ui.ComputeScreenRect(buttons[0], x, y, w, h)) { /* click its centre */ }
}
```

The host bounds every call: `maxDepth` is clamped to 32, at most 4000 elements are read, at most 2048 children are looked at per element. `IsVisible()` checks only the element's own flag; `FindElements(..., visibleOnly = true)` checks the whole ancestor chain. Search from the smallest root you know (a panel you found once) and do not search every frame: a whole-tree search costs one memory read per element. Control names are learned live (a UI dump of `GetControlName` per element); that a name equals the element id in the game's `.ui` files is a good first guess, not a rule. `HasControlNames()` / `HasFindElements()` are false on a host older than desktop 365, where both calls return empty results.

---

## 10. Render & projection

Three projection helpers, two coordinate systems.

**Perspective (3D world → screen)** — same projection the game uses to draw things in the world. Good for nameplates, debug markers, target indicators:

```cpp
float sx, sy;
if (ctx()->Render.WorldToScreen(e.WorldX, e.WorldY, e.WorldZ, sx, sy)) {
    ImGui::GetBackgroundDrawList()->AddCircleFilled({sx, sy}, 4.f, IM_COL32(255,0,0,255));
}
```

**Isometric (grid → minimap)** — for radar-style overlays drawn on the large or mini map. These respect the visible map's zoom, pan, and rotation:

```cpp
if (!snap.LargeMap.IsVisible) return;
for (const auto& e : snap.Entities) {
    float sx, sy;
    if (ctx()->Render.GridToLargeMap(e.GridPositionX, e.GridPositionY,
                                    e.TerrainHeight - snap.Player.TerrainHeight, sx, sy)) {
        ImGui::GetBackgroundDrawList()->AddCircleFilled({sx, sy}, 4.f, color);
    }
}
// Mirror: ctx()->Render.GridToMiniMap(gx, gy, z - snap.Player.TerrainHeight, sx, sy)
```

For batched math (skip per-entity function calls), grab the transform once and do the projection inline:

```cpp
PluginSDK::MapTransform t = ctx()->Render.GetLargeMapTransform();
if (t.IsVisible) {
    // dx = gx - t.PlayerGridX; dy = gy - t.PlayerGridY;
    // sx = t.CenterX + (dx - dy) * t.ScaleX;
    // sy = t.CenterY + ((z - snap.Player.TerrainHeight) * worldToGrid - (dx + dy)) * t.ScaleY;
}
// And ctx()->Render.GetMiniMapTransform() for the minimap.
```

See `Plugins/Radar/src/Radar.cpp` for a working radar built entirely on these calls.

---

## 11. Terrain & walkable grid

The walkable grid is a 4-bit-per-tile bitmap of which terrain cells the player can step on. The host updates it on each area change; plugins receive a stable handle that survives until the plugin releases it (via RAII).

```cpp
PluginSDK::WalkableGridHandle h = ctx()->Terrain.GetWalkableGrid();
if (h.Valid()) {
    const uint8_t* data       = h.Data();
    const int      w          = h.Width();
    const int      height     = h.Height();
    const size_t   sizeBytes  = h.SizeBytes();   // (w * height) / 2
    // POE2 packs two cells per byte:
    //   gx & 1 == 0  →  low nibble  (data[gy * (w/2) + gx/2] & 0x0F)
    //   gx & 1 == 1  →  high nibble ((data[gy * (w/2) + gx/2] >> 4) & 0x0F)
    // Non-zero nibble = walkable.
    //
    // Always bound your byte index against sizeBytes — the host enforces an
    // atomic snapshot, but defense-in-depth has caught at least one real bug.
}
// h is RAII — destructor releases the host reference automatically.
```

`Width()` counts cells, two per byte, so a row is `Width() / 2` bytes. `HeightGridHandle` mirrors the same shape but holds one `float` per tile (`Data()` is `const float*`, plus `ElementCount()` and `SizeBytes()`).

**Don't subscribe to `OnAreaChange` to refresh the handle.** The event fires when the host worker detects an area change, but the new walkable grid may not have been parsed yet — you'd hold a stale pointer for one or two frames. Instead, poll per frame in `DrawUI`:

```cpp
auto current = ctx()->Terrain.GetWalkableGrid();
if (current.Data() != m_walkable.Data()) {
    m_walkable = std::move(current);   // swap when the host re-parses
}
```

This is cheap (one ABI call + one pointer compare). See `Plugins/Radar/src/Radar.cpp` for the production version.

Other terrain accessors:

```cpp
bool  ok        = ctx()->Terrain.IsWalkable(gx, gy);
float worldZ    = ctx()->Terrain.GetTerrainHeight(gx, gy);
float worldToG  = ctx()->Terrain.GetWorldToGridConvertor();

ctx()->Terrain.EnumerateTgtLocations([](const PluginSDK::TgtLocation& loc) {
    // loc.Path, loc.TileX, loc.TileY, loc.X, loc.Y
    return true;  // continue
});
```

### Generated rooms (`GetAreaRooms`)

An area is assembled from rooms (`.arm` files). `GetAreaRooms()` lists the current area's named rooms: the same list the host Radar matches its room targets (`RoomPattern` in `Resources/radar/room_targets.json`) against, with each room's bounds and centre.

```cpp
auto rooms = ctx()->Terrain.GetAreaRooms();
if (rooms.Ready) {
    for (const auto& room : rooms.Rooms) {
        // room.Name   "Metadata/Terrain/Gallows/Act1/1_11/Rooms/Ritual_02.arm"
        // room.GridX, room.GridY      centre in grid cells
        // room.MinTileX .. MaxTileX,  bounds in tiles; one tile = 23 grid cells,
        // room.MinTileY .. MaxTileY   so the room covers MinTile * 23 .. MaxTile * 23
        // room.GraphIndex, room.RoomIndex
        if (room.Matches("*Ritual*")) { /* the Radar's pattern rule */ }
    }
}
```

- Grid cells are the units of `IsWalkable`, the walkable grid and entity grid positions.
- `GridX` / `GridY` is the point the Radar's room targets start from. The Radar snaps it to a walkable cell before it draws a path; the centre itself can be unwalkable, so snap it the same way before you path to it.
- `IsWalkable(gx, gy)` reads the packed walkable grid correctly on hosts that have `GetAreaRooms` (`Supported == true`). Older hosts read the wrong byte there; if you must support them, decode `GetWalkableGrid()` as shown above.
- `Matches(pattern)` applies the Radar's `RoomPattern` rule: the whole name must match, ASCII case is ignored, `*` matches any run of characters, and there is no other wildcard. `"*Ritual*"` matches `.../Rooms/Ritual_02.arm`; `"Ritual_02.arm"` does not. An empty pattern matches nothing.
- `Ready == false` while not in game, during loading and while the host is still reading a new area: the rooms of this area are not known yet. Do not reuse the previous area's list; ask again on a later frame. A ready list can be empty. `Supported == false` on an older host.
- Rooms without a resource path are not listed. Not every league mechanic is a room of its own on every map.

`GetAreaRooms()` copies every room (about 2 µs for a typical area of 40 rooms, about 10 µs for 200). To copy only when the list changes, keep the last result and compare its `Revision` with `GetAreaRoomsRevision()`. A nonzero revision names one published list and never comes back for another list while the program runs; the revision is 0 whenever the list is not ready.

```cpp
// PluginSDK::AreaRooms m_rooms;  (a plugin member)
if (!m_rooms.Supported || ctx()->Terrain.GetAreaRoomsRevision() != m_rooms.Revision)
    m_rooms = ctx()->Terrain.GetAreaRooms();   // Ready, Revision, Rooms
```

---

## 12. Events

Subscribe to host-emitted events. Each `Subscribe` returns a `Token` you can later pass to `Unsubscribe`. While your plugin is off, the host calls none of its callbacks but keeps its subscriptions: once your next `OnEnable` has returned, their events come again. So unsubscribe in `OnDisable` what you subscribe in `OnEnable`. For an event kind you never unsubscribe (the two attach events below), the host ends the earlier subscription when your next `OnEnable` subscribes to that kind again, so no callback is doubled. Unloading the plugin ends everything still outstanding.

```cpp
class MyPlugin : public PluginSDK::Plugin {
    PluginSDK::EventsService::Token m_areaTok{};
    PluginSDK::EventsService::Token m_frameTok{};

public:
    void OnEnable(bool) override {
        auto& ev = const_cast<PluginSDK::EventsService&>(ctx()->Events);

        m_areaTok = ev.OnAreaChange([this]{
            ctx()->Log.Info("area changed");
        });

        m_frameTok = ev.OnFrame([this]{
            // called every frame; keep work cheap
        });

        ev.OnGameAttached([this]{ ctx()->Log.Info("game attached"); });
        ev.OnGameDetached([this]{ ctx()->Log.Info("game detached"); });
    }

    void OnDisable() override {
        auto& ev = const_cast<PluginSDK::EventsService&>(ctx()->Events);
        ev.Unsubscribe(m_areaTok);
        ev.Unsubscribe(m_frameTok);
    }
};
```

The four event kinds are `AreaChange`, `Frame`, `GameAttached`, `GameDetached`. There's also a generic `Subscribe(EventKind, callback)` if you'd rather build a dispatch table.

The `const_cast` is required because `Events` mutates its internal token map. The base class returns `const Context*` to discourage mutating other services accidentally.

### Grouping subscriptions

If your plugin owns several subscriptions, the `ExamplePlugin` pattern is a clean way to keep enable/disable symmetric — bundle tokens and counters into a single state struct and route everything through one `SubscribeAll/UnsubscribeAll` pair:

```cpp
struct EventsDemoState {
    std::atomic<int> frameCount{0}, areaChangeCount{0};
    PluginSDK::EventsService::Token frameTok{}, areaTok{};
    bool subscribed = false;
};

void SubscribeAll(const PluginSDK::Context* ctx, EventsDemoState& s) {
    auto& ev = const_cast<PluginSDK::EventsService&>(ctx->Events);
    s.frameTok = ev.OnFrame      ([&s]{ s.frameCount.fetch_add(1); });
    s.areaTok  = ev.OnAreaChange ([&s]{ s.areaChangeCount.fetch_add(1); });
    s.subscribed = true;
}

void UnsubscribeAll(const PluginSDK::Context* ctx, EventsDemoState& s) {
    auto& ev = const_cast<PluginSDK::EventsService&>(ctx->Events);
    ev.Unsubscribe(s.frameTok);
    ev.Unsubscribe(s.areaTok);
    s.frameTok = {}; s.areaTok = {};
    s.subscribed = false;
}
```

See `Plugins/ExamplePlugin/examples/ExampleEvents.h` for the full pattern.

---

## 13. OverlayService — input capture, Useless entities and the wider entity scan

`ctx()->Overlay` exposes three per-plugin requests that change host-wide behavior. The host stores per-plugin state keyed by your `this` pointer and OR-aggregates it with the host's own built-in flags (main menu visibility, AutoCraft lock, host's built-in Add-Entity-from-Map picker, every other plugin's request). Auto-cleared on plugin disable/unload — a crashed or buggy plugin cannot permanently stick the overlay in a weird state.

### SetIncludeSleepingEntities

By default, `EntitiesService.Enumerate` and `Snapshot.Entities` hide entities with `EntityState::Useless` (the host's "sleeping" filter that drops far-away dormant monsters / NPCs / chests). This keeps the per-frame snapshot cost bounded — typical area has hundreds of Useless entities the plugin doesn't care about.

For map-picker UIs and debug viewers that need the full entity pool of the area (so the user can click on an entity that isn't yet active), turn the filter off:

```cpp
ctx()->Overlay.SetIncludeSleepingEntities(true);
// Now ctx()->Entities.Enumerate sees Useless entities too (dead monsters,
// opened chests, ...). It does NOT make the host read far-away entities:
// that is SetEntityScanFlags(EntityScan::IncludeSleeping) below.
```

Despite its name, this request only re-admits entities in the `EntityState::Useless` state; it does not widen what the host reads. **Cost:** roughly +5–15% snapshot CPU per frame while enabled. Leave OFF unless you need it.

### SetEntityScanFlags

By default the host's entity list holds the entities of the game's awake map (roughly the network bubble around the player) without decoration ids (`>= 0x40000000`). `SetEntityScanFlags` widens what the host reads for every plugin while any plugin asks (desktop 365+; `HasEntityScanFlags()` false and the call a no-op on older hosts):

```cpp
using PluginSDK::EntityScan;
ctx()->Overlay.SetEntityScanFlags(EntityScan::IncludeSleeping);  // + sleeping map, decoration ids
ctx()->Overlay.SetEntityScanFlags(EntityScan::StashObjects);     // keep the stash-object list (§6); implies IncludeSleeping
ctx()->Overlay.SetEntityScanFlags(0);                            // drop the request
```

- `IncludeSleeping`: the entity list also carries the game's sleeping-entity map (`Entity::IsSleeping == true`) and the awake map's decoration ids. Useless entities still need `SetIncludeSleepingEntities(true)`.
- `StashObjects`: `GameService::EnumerateStashObjects` answers (it returns `std::nullopt` otherwise).
- Unknown bits are ignored. Each call replaces this plugin's previous flags.

**Cost:** reading the sleeping map is the most expensive part of the host's entity walk in dense areas, and every plugin's snapshot grows with it. Hold the flags only while you need them (e.g. `StashObjects` in towns and hideouts) and drop them with `SetEntityScanFlags(0)`.

### SetWantsOverlayInput

The overlay window is normally **click-through** (`WS_EX_TRANSPARENT`): every mouse click passes straight to the game underneath. This is the right default for read-only overlays (radar, health bars, DPS readouts) — the player keeps playing without noticing the overlay.

The moment your plugin wants the user to **click on something inside the overlay** — confirm a popup, pick an entity on the map, drag a marker — that default breaks. `SetWantsOverlayInput(true)` asks the host to start consuming mouse clicks where your ImGui windows cover them:

```cpp
ctx()->Overlay.SetWantsOverlayInput(true);
// ...
// When done (user picked, closed popup, pressed Escape):
ctx()->Overlay.SetWantsOverlayInput(false);
```

The host's per-frame logic claims clicks ONLY where the cursor is over a visible ImGui window — anywhere else, click-through is preserved so the player can still move/attack/loot around your popup.

**Which windows count for the hit test:** any of your ImGui windows *except* those that refuse mouse input (`ImGuiWindowFlags_NoMouseInputs`, alone or via the full `NoInputs` combo). Flag your display-only overlay windows with `NoInputs` so clicks keep passing through to the game; a window with only `NoNav` **is** hit-testable and will claim clicks whenever overlay input is active. (Hosts before 2026-08-23 had this inverted — a `NoNav`-only window was never clickable there.)

**Scope (important):**

- **Mouse buttons (LMB/RMB):** YES — gated by this flag.
- **Mouse position / hover:** ALWAYS works regardless. Hover tooltips don't need this flag.
- **Keyboard:** ALWAYS reaches the plugin via the host's WindowProc, independent of this flag. `ImGui::IsKeyPressed(ImGuiKey_Escape)` works either way.

### Background-draw-list caveat — READ THIS for map-picker plugins

If you draw clickable markers via `ImGui::GetBackgroundDrawList()` (typical for radar / large-map overlays), the background draw list has no ImGui window backing it. The host's hit-test walks `ctx->Windows`, finds nothing under the cursor, and re-enables click-through — your markers are visible but unclickable.

The fix: open a real ImGui window covering your picker area and put an `ImGui::InvisibleButton` inside it. The window is what the host hit-tests; the InvisibleButton gives you `ImGui::IsItemClicked()` for click detection. Sketch:

```cpp
auto snap = ctx()->Game.GetSnapshot();
ImVec2 screenSize{(float)snap.ScreenWidth, (float)snap.ScreenHeight};

ImGui::SetNextWindowPos({0, 0});
ImGui::SetNextWindowSize(screenSize);
ImGui::Begin("##picker", nullptr,
    ImGuiWindowFlags_NoBackground | ImGuiWindowFlags_NoTitleBar |
    ImGuiWindowFlags_NoMove       | ImGuiWindowFlags_NoResize    |
    ImGuiWindowFlags_NoScrollbar);

ImGui::InvisibleButton("##picker_hit", screenSize);
bool clickedThisFrame = ImGui::IsItemClicked();

// Draw markers via ImGui::GetForegroundDrawList() (or GetWindowDrawList()):
ImDrawList* dl = ImGui::GetForegroundDrawList();
ctx()->Terrain.EnumerateTgtLocations([&](const auto& tgt) {
    float sx, sy;
    if (ctx()->Render.GridToLargeMap(tgt.X, tgt.Y, 0.f, sx, sy)) {
        ImVec2 mp = ImGui::GetMousePos();
        bool hovered = std::hypot(mp.x - sx, mp.y - sy) < 12.f;
        dl->AddCircleFilled({sx, sy}, 8.f, hovered ? 0xFF00FFFF : 0xFFFFFF00);
        if (clickedThisFrame && hovered) {
            // user picked this POI
        }
    }
    return true;
});
ImGui::End();
```

Smaller windows covering just the picker region work the same way — the host doesn't care about size, only that some window is under the cursor.

### Worked example — Add POI from Map

```cpp
class RadarPlugin : public PluginSDK::Plugin {
    bool m_pickerMode = false;

    void DrawUI() override {
        if (!ctx()->Game.IsInGame()) return;
        ImGui::SetCurrentContext((ImGuiContext*)ctx()->ImGuiContext);

        // Hotkey toggle. Keyboard reaches the plugin regardless of capture
        // state, so this works even when overlay is click-through.
        if (ImGui::IsKeyPressed(ImGuiKey_F8, /*repeat=*/false)) {
            m_pickerMode = !m_pickerMode;
            ctx()->Overlay.SetIncludeSleepingEntities(m_pickerMode);
            ctx()->Overlay.SetWantsOverlayInput     (m_pickerMode);
        }
        if (m_pickerMode && ImGui::IsKeyPressed(ImGuiKey_Escape, false)) {
            m_pickerMode = false;
            ctx()->Overlay.SetIncludeSleepingEntities(false);
            ctx()->Overlay.SetWantsOverlayInput     (false);
        }

        if (!m_pickerMode) return;
        // ... picker UI (see Background-draw-list caveat above for the
        //     ImGui::Begin + InvisibleButton pattern).
    }

    void OnDisable() override {
        // Belt-and-braces. The host also clears flags on disable, but
        // explicit cleanup keeps state consistent if any synchronous frame
        // fires between OnDisable and the PluginManager bookkeeping.
        ctx()->Overlay.SetIncludeSleepingEntities(false);
        ctx()->Overlay.SetWantsOverlayInput     (false);
    }
};
```

### Informational windows: `PluginSDK::InfoWindow` (`PluginInfoWindow.h`)

Draw a window that shows information (a counter, a list, a timer) through `PluginSDK::InfoWindow` instead of `ImGui::Begin` (desktop 366+). The host then gives it the same gear button as its own windows: **Lock window**, **Game overlay mode** (off: the window leaves the game and can be placed anywhere on the user's screens), **Reset position** and **Close**. The host remembers the window's position and size separately in and out of the game, and whether it is collapsed, in its own file keyed by your plugin id and the window id, so your plugin stores no position for it. Plugins that use it need desktop 366 (`min_host_version` 366 in `tools/plugin_publish/plugins.json`).

```cpp
#include "../../POEFixer/plugin_sdk/PluginInfoWindow.h"

void DrawUI() override {
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
    if (!m_showList) return;
    PluginSDK::InfoWindowOptions o;
    o.id = "list";                            // stable: 1-48 characters of [A-Za-z0-9_.-]
    o.title = "Skill DPS";                    // nullptr for a window with ImGuiWindowFlags_NoTitleBar
    o.flags = ImGuiWindowFlags_AlwaysAutoResize;
    o.defaultPos = ImVec2(40, 200);
    o.legacyPos = ImVec2(m_oldX, m_oldY);     // a position you saved before: seeds the host's store once
    ImGui::SetNextWindowBgAlpha(0.8f);        // window-level style goes before the window...
    {
        PluginSDK::InfoWindow window(ctx()->Overlay, o, &m_showList);   // Close clears m_showList
        if (window) ImGui::Text("...");
    }                                         // ...the window ends here: pop styles after this point
    if (!m_showList) SaveSettings();
}
```

Rules:

- Call it from `DrawUI` only. It draws nothing when the window is closed, collapsed or not shown this frame.
- Never `SetNextWindowPos` or `SetNextWindowCollapsed` for it, and `SetNextWindowSize` only for an `AlwaysAutoResize` / `NoResize` window: the host owns the rest.
- Push window-level style (`PushStyleVar`, `PushStyleColor`, `SetNextWindowBgAlpha`, `SetNextWindowSizeConstraints`) before the window and pop it after the window ends, never in between. Out of the game the window is drawn in another ImGui context: the host binds your plugin to it while the window is open (`ctx()->ImGuiContext` follows) and binds it back at the end.
- Inside the window draw only into the window (no `GetForegroundDrawList()`), and compare `ImGui::GetIO().MousePos` with positions on the game screen only while `window.Detached()` is false.
- Keep your in-game click-through flags (`NoInputs`, or `NoMove` while your settings are closed): the host lifts them only while the window is out of the game.
- On a host older than 366 the same code draws a plain ImGui window at `legacyPos` / `defaultPos`, without the gear.

### Lifecycle and aggregation

- All requests are **idempotent** — calling `Set(true)` twice in a row is a no-op the second time, counter not double-incremented.
- All are **OR-aggregated** with the host's own state and every other plugin's request. Multiple plugins in picker mode simultaneously coexist fine.
- The host **auto-clears** all of a plugin's flags when the plugin is disabled (via Plugins tab, crash-disable, or shutdown). A crash mid-frame won't permanently stick the overlay in capture mode — but well-behaved plugins still pair their on/off calls so other plugins and the game stay responsive in between.
- **Latency:** a Set call updates the flag synchronously, but the effective behavior change manifests on the next host frame (overlay input) or next GameClient worker tick (entity filters, entity scan, stash-object list). Sub-frame, unobservable.
- All methods are **safe to call from any thread**.

### Controller output (`ctx()->Gamepad`)

A plugin can press buttons on the game's own controller (desktop 366+), the way the host's AutoPot and Hotkeys do. The host adds the press to what the player presses on the controller the game has selected (XInput or supported native input). It installs no virtual controller or driver, and a press reaches the game only while the game is in controller mode and the game's own window is in front.

```cpp
void OnEnable(bool) override {
    if (ctx()->Gamepad.IsSupported()) ctx()->Gamepad.RequestOutput(true);   // while the feature is on
}

// On your own worker thread, never in DrawUI: Pulse can block for a few hundred milliseconds.
void Press() {
    if (ctx()->Game.IsHostAutomationActive()) return;
    if (!ctx()->Gamepad.GetState().Ready()) return;   // e.g. KeyboardMode, or NotInFront: another window has the focus
    switch (ctx()->Gamepad.Pulse(PluginSDK::GamepadButton::X, 120)) {
    case PluginSDK::GamepadPulseResult::Admitted: break;   // on its way to the game
    case PluginSDK::GamepadPulseResult::Refused:  break;   // not now, nothing was pressed: try again later
    default: break;                                        // NotRequested, HostAutomation, NotEnabled, ...
    }
}

void OnDisable() override {
    ctx()->Gamepad.Cancel();                 // release whatever is still held
    ctx()->Gamepad.RequestOutput(false);
}
```

Rules:

- **Ask first.** Call `RequestOutput(true)` while the feature that presses is on, not around each press: the host attaches to the game's controller only while something asks for it (your plugin, AutoPot or Hotkeys) and detaches when the last one stops. Without a request `Pulse` answers `NotRequested`. `RequestOutput(false)` withdraws and releases the buttons your plugin still holds. The host drops your request when the plugin is disabled, unloaded or crashes. The first request gives your plugin one of 16 output slots, which stays yours until the plugin is disabled or unloaded, also after a withdrawal; when no slot is free, `RequestOutput(true)` returns `false` (try again later).
- **A press ends by itself.** `Pulse(button, holdMs, holdLeftTrigger)` holds the button for `holdMs` (100–9950 ms) and then releases it. `holdLeftTrigger` holds LT for the same time (LT + button combinations). `Cancel()` releases every button your plugin's presses still hold, and never another plugin's or the host's presses.
- **Repeat gap.** The same button can be pressed again from its hold time plus about 100 ms after it was admitted, so one button repeats at most every 200 ms. An earlier press answers `Refused` while `GetState().Status` is `Ready`. These gaps are your plugin's own.
- **Held buttons merge.** A button your plugin holds merges with the same button pressed by the player, AutoPot, Hotkeys or another plugin: while it is held, their presses of that button make no new press in the game. Hold a button only as long as the game needs it.
- **`Refused` is safe to retry**: nothing was pressed. `Admitted` means the press was handed to the game, not that the game has read it.
- **Not during host automation.** While host automation drives the game's input (`ctx()->Game.IsHostAutomationActive()`), `Pulse` answers `HostAutomation`, and a press your plugin still holds when it begins is released.
- **Threads.** Every call is thread-safe. Call `Pulse` and `Cancel` from your own worker thread, never from `DrawUI`.
- **The game's input mode.** `GetState().ControllerUi` is `1` while the game shows its controller UI, `0` for its mouse and keyboard UI and `-1` out of the game. In mouse and keyboard mode the status is `KeyboardMode` and presses are refused: send your own keys and clicks then.
- **Status values**: `Idle` (nothing asks for output), `WaitingForGame`, `NoController` (the game has no controller selected), `KeyboardMode`, `Ready` (a press can reach the game now), `NotInFront` (another window has the focus, POEFixer's own menu window included: presses are refused), `UnsupportedBuild`, `Busy` (temporarily busy, it ends by itself: the host is still checking the game or finishing a change of the controller output, or another POEFixer owns the game's controller output), `Error` (it recovers by itself), `UnsupportedController` (only a host before 374: the selected controller was not XInput), `ForeignHook` (another tool modifies controller input), `IncompatibleBridge` (restart the game), `Unsupported` (a host older than 366). `GetState().Port` is the XInput user index the game reads while `Ready` or `NotInFront`, else `-1`. `ctx()->Game.IsForeground()` also counts POEFixer's own windows as the game; for controller presses go by `GetState().Ready()`.

A native controller has no XInput index: `GetState().Port` remains `-1` even when output is ready. Check `GetState().Ready()` or `Status`, not `Port`, for readiness. Native controller availability depends on the host and game build.
- **Buttons**: `A`, `B`, `X`, `Y`, `Start`, `Back`, `DPadUp`, `DPadDown`, `DPadLeft`, `DPadRight`, `LB`, `RB`, `LS`, `RS` (stick clicks), `LT`, `RT` (triggers, fully pressed). The Guide button cannot be sent and the sticks are never moved.
- On a host older than 366, `IsSupported()` is false, `RequestOutput` returns false, `Pulse` answers `Unsupported` and `GetState().Status` is `Unsupported`. A plugin that presses needs `min_host_version` 366 (`tools/plugin_publish/plugins.json`).

---

## 14. Prices — host-loaded item pricing

The host loads market prices on a background thread and exposes them to every plugin through `ctx()->Prices`. Plugins do **not** fetch prices themselves — there is a single shared price database behind the built-in radar, the host overlays, and all plugins.

- The **price source** (poe.ninja by default, or poe2scout) and the **league** are the user's choice in **Configuration → Settings → Prices**. Plugins always read that selection; they don't make one.
- Prices are **refreshed while the program runs**: about once an hour, after a failed load, and at once when the user selects another source or league. Drop every price you kept when `ctx()->Prices.GetRevision()` changes (§23); never keep prices for the whole session.
- Every price is **Chaos-denominated**. `GetRates()` gives the Divine / Exalted conversion if you want to display in those units.

### Looking up a price

```cpp
PluginSDK::PriceResult p = ctx()->Prices.LookupPrice("Divine Orb");
if (p.found) {
    ctx()->Log.Info(("Divine Orb = " + std::to_string(p.chaos) + "c").c_str());
    // p.category — which category matched (currency, fragments, runes,
    // …, or a unique-item category). Handy to branch currency vs. unique.
}
```

`LookupPrice` takes an item's **display name** (currency name, unique name, or base type) and does fuzzy host-side matching across every loaded category. A miss returns `found == false` with all prices zero.

| `PriceResult` field | Type | Meaning |
|---|---|---|
| `found`    | `bool`        | A price was matched |
| `chaos`    | `float`       | Price in Chaos Orbs (the canonical unit) |
| `divine`   | `float`       | Same price expressed in Divine Orbs |
| `exalt`    | `float`       | Same price expressed in Exalted Orbs |
| `category` | `std::string` | Category that matched (currency / fragments / runes / … / a unique category) |

### Looking up an item (`LookupPriceByItem`)

`LookupPrice` matches a name, so its answer depends on the name you pass: English names always work, but the base type names you read from the game come in the game language (§8). `LookupPriceByItem` (desktop 371+) prices the item itself, by its identity (rarity, unique name, base item path), so it gives the same price in every game language. An unidentified unique is priced from its art.

```cpp
for (const PluginSDK::InventoryItem& item : ctx()->Inventory.GetItems(1)) {   // backpack
    PluginSDK::PriceResult p;
    std::string english;
    if (ctx()->Prices.CanLookupByItem())
        p = ctx()->Prices.LookupPriceByItem(item.Address, &english);   // english: "Chaos Orb", ...
    else
        p = ctx()->Prices.LookupPrice(item.UniqueName.empty() ? item.BaseTypeName : item.UniqueName);   // older host
    if (p.found) {
        // p.chaos, p.divine, p.exalt, p.category as with LookupPrice
    }
}
```

- `item` is an item entity address: an inventory item's `Address`, or the `Address` of a WorldItem entity on the ground (the host reads the item inside it).
- `englishName` (optional) receives the English name the price was looked up by, also when the item has no price. Use it to match your own English item lists, or as a cache key that does not change with the game language.
- Each call reads the item from game memory again, on your thread: call it once per item and cache the English name per entity id instead of calling it on every frame.
- `found == false` with an English name: the item is known but has no price. `found == false` with `""`: the item could not be read (for example, it is no longer there).
- On a host older than 371, `CanLookupByItem()` is `false` and `LookupPriceByItem` answers `found == false` and `""`: look the price up by name there.

### Rates and load status

```cpp
PluginSDK::PriceRates  r = ctx()->Prices.GetRates();   // divineInChaos, exaltedInChaos
PluginSDK::PriceStatus s = ctx()->Prices.GetStatus();
if (!s.loaded) {
    // Not ready yet (still loading, or every category failed).
    // s.catsOk / s.catsPending / s.catsFailed show how far the loader got.
}
```

`GetStatus().loaded` is the gate to check before displaying prices — it flips true only once the conversion rates plus at least the first category have arrived. Until then, render a "loading prices…" state rather than zeros.

---

## 15. Runeshape devices

`ctx()->Runeshape` exposes the **Expedition2Encounter** ("Runeshape") devices the host has resolved in the current area, together with the reward each recipe would grant. The host does the device-chain walk and the offline recipe match; your plugin just reads the result. This is what powers the built-in radar's reward tag and NinjaPricer's Runeshape window — a third-party plugin can render the same data.

```cpp
for (const PluginSDK::Runeshape& rs : ctx()->Runeshape.Runeshapes()) {
    // rs.color gives each device a distinct color (use it to group/tint).
    // rs.bestIndex is the index of the highest-priced reward (or -1).
    for (const PluginSDK::RuneshapeReward& rw : ctx()->Runeshape.Rewards(rs.entityId)) {
        if (rw.priced)
            ctx()->Log.Info((rw.name + " x" + std::to_string(rw.count) +
                             " = " + std::to_string(rw.totalChaos) + "c").c_str());
        if (rw.propagatingCount > 0)   // 0.5.4: rune(s) that carry over to the next remnant
            ctx()->Log.Info(("  propagates: " + rw.propagatingRunes).c_str());
    }
}
```

| `Runeshape` field | Type | Meaning |
|---|---|---|
| `entityId`    | `uint64_t`    | Device entity id — pass to `Rewards()` |
| `color`       | `uint32_t`    | Packed RGBA, stable per device (for grouping / tinting) |
| `isUnique`    | `bool`        | Device offers a unique-item recipe |
| `holeCount`   | `int`         | Number of rune holes on the anchor |
| `anchorName`  | `std::string` | Anchor rune name |
| `rewardCount` | `int`         | Number of reward slots |
| `bestIndex`   | `int`         | Index of the highest-`totalChaos` reward, or `-1` |
| `propagatingSlots` | `std::vector<int>` | Rune-hole slot index(es) whose rune **propagates** to the next remnant (0.5.4 carryover); usually 1, sometimes 2 |

| `RuneshapeReward` field | Type | Meaning |
|---|---|---|
| `name`       | `std::string` | Reward item name |
| `count`      | `int`         | Quantity granted |
| `unitChaos`  | `float`       | Per-unit Chaos price (from the Prices service) |
| `totalChaos` | `float`       | `unitChaos × count` |
| `priced`     | `bool`        | A price was found for this reward |
| `propagatingRunes`   | `std::string` | Rune(s) at this recipe's propagating slot(s) — what carries over if you complete this recipe; e.g. `"Power"` or `"Cold, Time"`; empty if the recipe doesn't cover the slot |
| `propagatingCount`   | `int`         | Number of propagating runes for this reward |
| `propagatingHasRare` | `bool`        | Any propagating rune is rare ("purple"/valuable) |

Reward prices come from the same `ctx()->Prices` database, so an unpriced reward (`priced == false`) usually just means prices haven't loaded yet, or the price source doesn't list the item.

**Rune propagation (0.5.4).** Each remnant randomly picks one rune *slot* whose rune **carries over** to the next remnant (in-game: the gold-crowned highlight in the Runeshape Recipes list). `Runeshape::propagatingSlots` is the raw slot list; because it is a slot *position*, the rune that propagates differs per recipe, so `RuneshapeReward::propagatingRunes` resolves it per reward. This is what powers NinjaPricer's yellow slot-dot and per-reward marker.

---

## 16. Atlas panel data

`ctx()->Atlas` exposes the live **endgame-atlas** panel — the map nodes, their per-anchor adjacency, the current Rite selection, and the raw eligibility weights — read host-side through the GameLibrary atlas offsets. This is what powers the built-in atlas overlay and the **ForetoldRewards** reference plugin. Everything keys off `GetPanel()`: `0` means the atlas UI isn't built (not in game / panel closed).

```cpp
if (!ctx()->Atlas.GetPanel()) return;                     // atlas UI absent
for (const PluginSDK::AtlasNode& n : ctx()->Atlas.Nodes()) {
    // n.gridX / n.gridY are stable per map; n.marker / n.mapState carry UI state.
    std::string name = ctx()->Atlas.GetNodeName(n.uiAddress);  // resolve lazily
}
uint32_t seed = ctx()->Atlas.GetLineSeed();               // 0 = no Rite line
```

| Method | Returns | Purpose |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Atlas panel address; `0` = panel absent |
| `Nodes(detail)` | `std::vector<AtlasNode>` | All atlas nodes (`gridX/Y`, `uiAddress`, `marker`, `flags`, `biome`, `mapState`); default `detail` skips names — resolve via `GetNodeName()` |
| `Connections()` | `std::vector<AtlasConnection>` | Per-anchor adjacency (`x/y` + up to 5 `neighbors`); viewport-dependent |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `which=0` revealed Rite-line maps, `which=1` picked anchors (in pick order) |
| `GetLineSeed()` | `uint32_t` | Rite reward-selection seed; `0` = no Rite line / panel absent |
| `Weights()` | `std::vector<AtlasWeight>` | Raw eligibility-weight rows (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | Display name for a node's `uiAddress` (`""` when unresolved) |

The by-value `AtlasServiceAbi` is frozen (another HostAbi member was appended after it), so any future atlas read must land as a new HostAbi tail function — never a new `AtlasServiceAbi` member.

---

## 17. Sekhema trial data

`ctx()->Sekhema` exposes **Trial of the Sekhemas** floor-map data — the static room graph, the per-run choices, and each room's content FK rows — plus the StateMachine flag reads trial rooms need. The graph calls take the trial panel UI address explicitly: start from `GetPanel()` (the host finds the panel itself, wherever the game puts it among its windows) or run your own UI-tree BFS pre-filtered with the cheap `ProbeFloor()`. This is what powers the **SekhemaHelper** reference plugin.

```cpp
uintptr_t panel = ctx()->Sekhema.GetPanel();
if (!panel) return;                                       // not on a trial floor
PluginSDK::SekhemaFloor floor = ctx()->Sekhema.GetFloor(panel);
for (const PluginSDK::SekhemaRoom& r : ctx()->Sekhema.Rooms(panel)) {
    bool chosen = r.layer < (int)floor.choices.size() && floor.choices[r.layer] == r.index;
    // r.connections lists the room indices in the NEXT layer
}
```

| Method | Returns | Purpose |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Host-resolved trial panel; `0` = absent / controller mode / not in game |
| `ProbeFloor(uiAddress)` | `int` | Layer count of the FloorData at `uiAddress`, `0` = not a trial floor (cheap BFS pre-filter) |
| `GetFloor(panel)` | `SekhemaFloor` | Floor header: `layerCount`, `roomCounts`, `choices` (per-layer chosen index, `0xFF`=none), `counter` |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | Static room graph in `(layer, index)` order; each has `connections` into the next layer |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | Per-room content FK rows resolved to `rowId` / `rowName` (dispatch on `tablePath`) |
| `GetRoomUsedFlag(sm)` | `int` | StateMachine used/closed flag: `1`=used, `0`=active, `-1`=unreadable |
| `GetStateMachineValue(sm, i, out)` | `bool` | One shared-state value (8B per `define_shared_state` entry, in define order) |
| `GetUiStringId(uiAddress)` | `std::string` | The element's displayed text, the same field as `Ui.GetText`, cut at 255 bytes; the numbers of the trial HUD are such texts |

---

## 18. Settings persistence

Convention: `<plugin directory>/config/settings.json`. `Directory()` returns the absolute UTF-8 path to your plugin folder; for file operations use `DirectoryPath()` (a UTF-8-safe `std::filesystem::path` — see §3).

For trivial settings, a hand-rolled JSON writer works fine and keeps the DLL self-contained. See `Plugins/Radar/src/RadarSettings.h` for a working example. The skeleton:

```cpp
#include "SettingsFile.h"   // copy it from Plugins/Radar/src; it needs POEFixer/core/FileIO.h,
                            // which the published plugin repositories carry

struct MySettings {
    bool  DrawEnabled = true;
    float Opacity     = 0.9f;

    std::string ToText() const;               // the JSON text
    bool FromText(const std::string& text);   // an absent or malformed key keeps its default;
                                              // false: the text is damaged
};

// SettingsFile writes only a text that changed, atomically, and never replaces a file it could
// not read (damaged, or held by another program) with the defaults.
MySettings   m_settings;
SettingsFile m_file;

// In your plugin — pass DirectoryPath() (UTF-8-safe fs::path), NOT Directory():
void LoadSettings() {
    m_file.Load(DirectoryPath() / "config" / "settings.json",
                [this](const std::string& text) { return m_settings.FromText(text); },
                [this] { return m_settings.ToText(); });
    if (const std::string problem = m_file.TakeProblem(); !problem.empty())
        ctx()->Log.Warn(("[MyPlugin] " + problem).c_str());
}
void OnEnable(bool) override { LoadSettings(); }
void SaveSettings() override {
    const std::string text = m_settings.ToText();
    if (m_file.ShouldReadAgain(text)) LoadSettings();   // another program held the file before
    else m_file.Save(text);
}
```

For structured data (nested objects, arrays), vendor a real JSON library in your plugin folder. The host doesn't impose a choice.

`SaveSettings` is called periodically (~60s) and on disable; you don't need to call it yourself.

---

## 19. Logging

```cpp
ctx()->Log.Debug("verbose detail");
ctx()->Log.Info ("normal status");
ctx()->Log.Warn ("something unexpected");
ctx()->Log.Error("operation failed");
ctx()->Log.Log  ("custom-level", "message");
```

All four levels route to the host's central logger. Messages appear in the host's Logs tab and in the on-disk log file. Format yourself before calling; the host doesn't accept printf-style varargs.

Internally the convenience methods emit the strings `"Debug"`, `"Info"`, `"Warning"`, and `"Error"` (`Warn` maps to `"Warning"`). The host bridge does a case-insensitive match, so a plugin calling `Log("warn", "msg")` still routes correctly — but the convenience methods are clearer.

---

## 20. Memory (power user)

Direct memory primitives. **Prefer the high-level services** wherever possible — they understand offsets, handle ABI changes, and are SEH-safe. Direct memory reads are appropriate only when no higher-level call exists for what you need.

```cpp
// Read a fixed-size value:
uint64_t value = 0;
ctx()->Memory.Read(addr, &value, sizeof(value));

// Read game strings (null-terminated, narrow or wide):
std::string  s  = ctx()->Memory.ReadString (strAddr);
std::wstring ws = ctx()->Memory.ReadWString(wstrAddr);

// Read a std::wstring container in the game's memory (handles SSO):
std::wstring inner = ctx()->Memory.ReadStdWString(containerAddr);

// Read a std::vector<T>; returns raw bytes you reinterpret_cast:
std::vector<uint8_t> raw = ctx()->Memory.ReadStdVector(vecAddr, sizeof(MyT), /*maxElems=*/1024);
const MyT* items = reinterpret_cast<const MyT*>(raw.data());
size_t count = raw.size() / sizeof(MyT);

// Module info:
uintptr_t base = ctx()->Memory.GetBaseAddress();
uintptr_t sz   = ctx()->Memory.GetModuleSize();
uintptr_t pat  = ctx()->Memory.GetPatternAddress("GameStates");  // resolves a named pattern
```

If you find yourself reaching for these often, ask whether the data you need belongs in the higher-level services.

---

## 21. Bridge / SEH safety

Every cross-DLL call between the host and a plugin runs inside an `__try / __except` block on the host side. A misbehaving plugin that dereferences a stale pointer, divides by zero, or otherwise faults inside an SDK call gets a logged error — the host process does **not** crash, the game keeps running, and the user can keep using other plugins.

That doesn't mean plugins can be sloppy. SEH catches the symptom, not the cause. If your plugin throws faults on every frame the user sees a flood of error logs and your data is effectively unavailable. Handle null returns from SDK calls, check `Valid` flags on component data, and don't dereference `uintptr_t` addresses directly — pass them through the `ComponentsService` / `Ui` / `Memory` calls that already wrap RPM properly.

The host can deal with a buggy plugin. It can't deal with a hung plugin DLL — a `DrawSettings` that takes 100ms blocks the entire UI thread. Keep per-frame work cheap.

---

## 22. Common pitfalls

A short list of things plugin authors hit when first integrating. Most of these are documented inline above; collected here as a checklist.

1. **`OnAreaChange` fires before the walkable grid is re-parsed.** Don't refresh `WalkableGridHandle` from the event — poll per frame in `DrawUI` and swap when `Data()` changes. (§11)
2. **`Entity::Zone` is always `None` for the local player.** It's a distance-from-player classification, so the player is by definition at distance zero. Don't show it in player-info displays.
3. **`Components.ReadMods()` returns only summary flags — no mod lists.** For per-kind mod lists, call `Inventory.ReadItemMods(entityAddr)`. (§8)
4. **Items dropped on the ground can lack `EntitySubtype`.** If you're filtering for items in the world, prefer `EntityType == Item || EntityType == Chest` over a narrower subtype check.
5. **`Directory()` returns an absolute path.** Don't prepend the EXE directory yourself — you'll get `EXEDIR\EXEDIR\Plugins\X` and your config writes will land outside the plugin folder.
6. **`ctx()` returns `const Context*`.** Mutating methods like `EventsService::Subscribe` require `const_cast`. This is intentional — services that don't mutate should be impossible to mutate by accident.
7. **`ImGui::SetCurrentContext` is per-DLL.** Call it at every entry point that draws (`OnEnable`, `DrawUI`, `DrawSettings`) because the plugin DLL has its own ImGui state by default. Since POEFixer 366 the host also binds it for you right before each `DrawUI` and `DrawSettings` (the `PluginSDK_BindImGui` export that `POEFIXER_PLUGIN_INFO` emits; rebuild against the current SDK to get it). With **Separate menu window** on, `DrawUI` (the in-game overlay) and `DrawSettings` (the menu window) run in **two different ImGui contexts**, each once per host frame: never compare `ImGui::GetFrameCount()` / `GetTime()` values or keep `ImGuiID` / window pointers between the two, and never use `io.DisplaySize` inside `DrawSettings` as the game's size — use `ctx()->Game.GetScreenSize()`. A plugin built before 366 is never re-bound: with **Separate menu window** on, its `DrawUI` is not called while the in-game overlay runs (its tab says so), so rebuild it against the current SDK.
8. **The convenience helpers re-read the component each call.** `GetHealthPercent(addr)` does a fresh `ReadLife(addr)` internally. If you already have the `Life` struct from a prior call, access its fields directly instead.

---

## 23. Service quick reference

One-line summary of every public method on every service. Use the prose sections above for the full type signatures and usage notes.

### GameService
| Method | Returns | Purpose |
|---|---|---|
| `GetSnapshot()` | `Snapshot` | Full per-frame view, including `Entities` |
| `GetSnapshot(entityType)` | `Snapshot` | Filter `Entities` by `EntityType` before conversion; other snapshot fields remain populated |
| `GetState()` | `GameState` | Enum: `InGame`, `Login`, `Loading`, … |
| `IsAttached()` | `bool` | Game process attached |
| `IsInGame()` | `bool` | State == InGame |
| `IsForeground()` | `bool` | The game or the POEFixer overlay window has focus |
| `IsMenuVisible()` | `bool` | POEFixer's own menu is shown |
| `IsOverlayMode()` | `bool` | Host is in overlay (click-through) |
| `GetProcessId()` | `DWORD` | Game PID |
| `GetGameWindow()` | `HWND` | Game window handle |
| `GetScreenSize()` | `ScreenSize` | `{Width, Height}` floats |
| `GetGold()` | `int` | Character gold counter (`0` when not in game) |
| `GetAreaId()` | `std::string` | Raw WorldArea id of the current zone (carries the Sekhemas floor number) |
| `GetHiveblood(out)` | `bool` | Genesis-tree (Hiveblood) resource → `out`; `false` on older hosts / not in game |
| `GetAreaMods()` | `std::vector<AreaMod>` | Area-info panel lines of the current map, `{statRowIndex, value, text, statId}`; match on `statId` (Stats.dat Id, empty on older hosts); see §6 |
| `IsHostAutomationActive()` / `HasHostAutomationFlag()` | `bool` | Host automation drives the game's input: hold your own input (desktop 365+); see §6 |
| `EnumerateStashObjects()` / `HasStashObjects()` | `std::optional<std::vector<StashObject>>` | Stash and guild-stash objects of the area, rank 2 first; needs `EntityScan::StashObjects`; see §6 |
| `EnumerateStashTabs(domain)` / `HasStashTabs()` | `StashTabList` | Tabs of the open own / guild stash panel: names, rects, selected tab; see §6 |

### EntitiesService
| Method | Returns | Purpose |
|---|---|---|
| `Enumerate(cb)` | — | Visit every nearby entity (return `false` to stop) |
| `GetPlayer()` | `Entity` | The local player entity |
| `FindById(id)` | `std::optional<Entity>` | Lookup by entity id |
| `GetWorldItemInner(addr)` | `std::optional<Entity>` | Inner item entity for a WorldItem container (ground items) |
| `Watch(id)` | — | Mark an entity id for `IsWatched`; pins nothing (§7) |
| `Unwatch(id)` | — | Drop the mark |
| `IsWatched(id)` | `bool` | The host has seen the marked entity awake; stays `true` after it has left |
| `GetWatchedComponents(id)` | `std::optional<ComponentAddresses>` | Component addresses of any entity in the current list, watched or not; `nullopt` when it is not there |

### ComponentsService
| Method | Returns | Purpose |
|---|---|---|
| `ReadLife / ReadRender / ReadPositioned / ReadTargetable / ReadChest / ReadShrine / ReadStack / ReadCharges / ReadPlayer / ReadAnimated / ReadTransitionable / ReadTriggerableBlockage / ReadMinimapIcon / ReadStateMachine / ReadBase / ReadMods / ReadStats / ReadBuffs / ReadActor / ReadNpc / ReadDiesAfterTime` | Component struct | 21 readers, one per component type |
| `EnumerateBuffs(addr)` | `std::vector<Buff>` | Active buffs on the entity |
| `EnumerateActiveSkills(addr)` | `std::vector<ActiveSkill>` | Skills from an `Actor` component (see §7 for the ActiveSkill field table) |
| `EnumerateSkillStats(skillDetailsAddr)` | `std::vector<SkillStatEntry>` | Evaluated stat sets of ONE skill (`{SetIndex, StatId, Value}`, `StatId` = Stats.dat row + 1) — set 0 is the current context incl. the skills-panel DPS (691, ×100); see §7 |
| `EnumerateStats(addr)` | `std::vector<StatEntry>` | Items + buffs sourced stats |
| `EnumerateItemMods(addr)` | `std::vector<Mod>` | Mods reachable from a `Mods` component |
| `EnumerateMonsterMods(ompAddr)` | `std::vector<MonsterMod>` | Monster mods from an `ObjectMagicProperties` component (`Components.OMP`) — `Id` / `Name` / `Metadata` + `Hash16` / `Hash32`; detect at spawn before any buff |
| `ReadGroundEffect(entityAddr)` | `GroundEffect` | Ground-effect type + radius from a `VisibleServerGroundEffect` entity — pass the ENTITY address; match on `TypeId` (`ShockedGround`/`IgnitedGround`/…). Distinguishes effects that share one entity path |
| `GetHealthPercent / GetEsPercent / GetManaPercent` | `float` | Convenience % helpers |
| `IsAlive(addr)` | `bool` | Health > 0 |
| `GetItemRarity(addr)` | `int` | Rarity from a `Mods` component |
| `IsItemIdentified(addr)` | `bool` | Identified flag |
| `GetStackCount(addr)` | `int` | Current stack count |
| `IsChestOpened(addr)` | `bool` | Chest open flag |
| `GetPlayerName(addr)` | `std::string` | Player name from a `Player` component |
| `GetWorldPosition(renderAddr, x, y, z)` | `bool` | Convenience accessor for world coords |

### InventoryService
| Method | Returns | Purpose |
|---|---|---|
| `Scan(inventoryId)` | — | Trigger a host-side rescan (`-1` = all) |
| `Get(inventoryId)` | `Inventory` | One inventory, items already populated |
| `GetItems(inventoryId)` | `std::vector<InventoryItem>` | Items only |
| `GetAll()` | `std::vector<Inventory>` | All scanned inventories |
| `GetName(inventoryId)` | `const char*` | Inventory name (`"MainInventory1"`, `"Cursor1"`, …); `"Inventory_<id>"` for an id without a name of its own, such as a stash tab |
| `ReadItemRarity(addr)` | `int` | Per-entity rarity (auto-resolves WorldItem containers) |
| `ReadItemStackCount(addr)` | `int` | Per-entity stack (auto-resolves WorldItem containers) |
| `ReadItemBaseTypeName(addr)` | `std::string` | Base type (localized UTF-8), auto-resolves WorldItem containers |
| `ReadItemUniqueName(addr)` | `std::string` | Unique name, English in every game language (also an identified rare's random name), auto-resolves WorldItem containers |
| `ReadItemPath(addr)` | `std::string` | `Metadata/Items/...` path, auto-resolves WorldItem containers |
| `ReadItemMods(addr)` | `ItemMods` | Summary flags + 5 per-kind mod vectors, auto-resolves WorldItem containers |
| `FormatStat(statKey, v0, v1)` | `std::string` | In-game-style text for a stat key + value(s) via the host `.csd` formatter; empty until descriptions load |
| `FormatStatLocalized(statKey, v0, v1, language)` | `std::string` | The same text in a game language (`"Korean"`, `"ru"`, ...), UTF-8; optional 5th argument `bool* pending` is set while that language loads (ask again later); empty for an unknown language or on a host before 347 |
| `ReadItemBaseStats(addr)` | `ItemBaseStats` | Base defensive values (computed Energy Shield; base Ward/Armour/Evasion); `Valid` false without an Armour component; auto-resolves WorldItem containers |
| `ReadItemAggregatedStats(addr)` | `std::vector<std::pair<int,int>>` | Aggregated `{statId, value}` (waystone Item Rarity 8103 / Pack Size 8104 / Monster Rarity 8105 / Monster Effectiveness 8106 / Waystone Drop Chance 8107); auto-resolves WorldItem containers |
| `ScanMerchantTabs()` | — | Keep every loaded merchant tab (`10100+`) published: `Scan(PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST)` then `Scan(-1)`; every 250–1000 ms while you show them (desktop 395+, §8) |
| `HasItemListing()` / `ReadItemListing(addr)` | `bool` / `ItemListing` | An item's listing: its note, the price in it (kind, amount, currency code) and its lock state; `Status` 1 / -1 / -2 (desktop 395+, §8) |
| `HasGrantedSkills()` / `ReadItemGrantedSkills(addr)` | `bool` / `GrantedSkillList` | The skills an item grants: each gem's path, name in the game's language and level; `Status` = the count, -1 or -2 (desktop 395+, §8) |
| `HasUnveilOptions()` / `ReadUnveilOptions()` | `bool` / `UnveilOptionList` | The Well of Souls offers on screen: each offer's Mods.dat Id, HASH32 and level, rolled values, tier for the item in the slot and that item; `Status` = the count (0 = none on screen), -1 or -2 (desktop 396+, §8) |

### UiService
| Method | Returns | Purpose |
|---|---|---|
| `Read(addr)` | `UiElement` | Element fields (rect, flags, children count) |
| `GetChildren(addr)` | `std::vector<uintptr_t>` | Child element addresses |
| `GetChildAt(addr, index)` | `uintptr_t` | Single child by index |
| `FollowPath(root, indices, count)` | `uintptr_t` | Walk a known index path |
| `IsVisible(addr)` | `bool` | The element's own visible flag, not its ancestors' (§9) |
| `GetStringId(addr)` | `std::string` | The element's displayed text, localized UTF-8 (the same field as `GetText`) |
| `GetText(addr)` | `std::string` | The element's displayed text, localized UTF-8 |
| `ComputeScreenRect(addr, x, y, w, h)` | `bool` | Final screen-space rect |
| `GetGameUiRoot()` | `uintptr_t` | Root of the in-game UI |
| `GetUiRoot()` | `uintptr_t` | Top-level UI root |
| `GetCullValue()` | `int` | Host's UI cull threshold |
| `FindPanelByStringId(parent, stringId)` | `uintptr_t` | The first direct child of `parent` whose displayed text equals `stringId` |
| `GetControlName(addr)` / `HasControlNames()` | `std::string` | Locale-independent control name, `""` if none (desktop 365+); see §9 |
| `FindElements(root, text, match, maxDepth, visibleOnly, maxResults)` / `HasFindElements()` | `std::vector<uintptr_t>` | Bounded breadth-first search by control name, prefix or localized text; see §9 |

### RenderService
| Method | Returns | Purpose |
|---|---|---|
| `WorldToScreen(wx, wy, wz, sx, sy)` | `bool` | Perspective projection |
| `GridToLargeMap(gx, gy, worldZ, sx, sy)` | `bool` | Project to the large map overlay |
| `GridToMiniMap(gx, gy, worldZ, sx, sy)` | `bool` | Project to the minimap |
| `GetLargeMapTransform()` | `MapTransform` | Pre-multiplied transform for batched math |
| `GetMiniMapTransform()` | `MapTransform` | Same, for the minimap |

### TerrainService
| Method | Returns | Purpose |
|---|---|---|
| `GetWalkableGrid()` | `WalkableGridHandle` | RAII handle to the 4-bit-per-tile walkable bitmap |
| `GetHeightGrid()` | `HeightGridHandle` | RAII handle to the per-tile terrain heights |
| `IsWalkable(gx, gy)` | `bool` | One cell of the packed walkable grid; hosts without `GetAreaRooms` read the wrong byte (decode `GetWalkableGrid()` there) |
| `GetTerrainHeight(gx, gy)` | `float` | World-space Z |
| `GetWorldToGridConvertor()` | `float` | World → grid conversion factor |
| `EnumerateTgtLocations(cb)` | — | Visit every TGT instance in the current area |
| `GetAreaRooms()` | `AreaRooms` | The area's generated rooms as the Radar matches them: `.arm` path, tile bounds, grid centre; `{Supported, Ready, Revision, Rooms}`; see §11 |
| `GetAreaRoomsRevision(&ready)` | `uint64_t` | Revision of the current room list, `0` while not ready; a nonzero value is never reused for another list; cheap check before `GetAreaRooms()` |
| `AreaRoom::Matches(pattern)` | `bool` | The Radar's `RoomPattern` rule: whole name, ASCII case ignored, `*` only |

### MemoryService
| Method | Returns | Purpose |
|---|---|---|
| `Read(addr, buf, size)` | `bool` | Raw RPM |
| `ReadString(addr)` | `std::string` | Null-terminated narrow string |
| `ReadWString(addr)` | `std::wstring` | Null-terminated wide string |
| `ReadStdWString(addr)` | `std::wstring` | Reads a game-side `std::wstring` container (handles SSO) |
| `ReadStdVector(addr, elemSize, maxElems)` | `std::vector<uint8_t>` | Raw bytes; reinterpret as your type |
| `GetBaseAddress()` | `uintptr_t` | Game module base |
| `GetModuleSize()` | `uintptr_t` | Game module size |
| `GetPatternAddress(name)` | `uintptr_t` | Named pattern lookup |

### LogService
| Method | Purpose |
|---|---|
| `Debug / Info / Warn / Error(msg)` | Emit at the corresponding level |
| `Log(level, msg)` | Custom level string |

### EventsService
| Method | Returns | Purpose |
|---|---|---|
| `Subscribe(kind, cb)` | `Token` | Generic dispatch |
| `OnAreaChange / OnFrame / OnGameAttached / OnGameDetached(cb)` | `Token` | One-line subscribe helpers |
| `Unsubscribe(token)` | — | End one subscription; turning the plugin off only silences it, unloading ends it (§12) |

### OverlayService
| Method | Returns | Purpose |
|---|---|---|
| `SetIncludeSleepingEntities(enable)` | — | Opt into receiving `EntityState::Useless` entities in `EntitiesService.Enumerate` |
| `SetWantsOverlayInput(enable)` | — | Ask the overlay to capture mouse clicks instead of being click-through |
| `SetEntityScanFlags(flags)` / `HasEntityScanFlags()` | — | Widen the host's entity scan (`EntityScan::IncludeSleeping`, `EntityScan::StashObjects`); desktop 365+ |
| `HasInfoWindows()`; `PluginSDK::InfoWindow` (`PluginInfoWindow.h`) | — | An informational window with the host's gear menu (lock, out of the game, reset position, close) and positions the host remembers; desktop 366+ |

All are idempotent, per-plugin, OR-aggregated with host + other plugins, auto-cleared on Disable/Unload. See section 13 for the full pattern (including the background-draw-list caveat for map-picker plugins).

### FlasksService
| Method | Returns | Purpose |
|---|---|---|
| `GetFlask(slot)` | `std::optional<Flask>` | Life/mana flask by belt slot (0=life, 1=mana); `nullopt` out of range or not in game |
| `GetCharm(slot)` | `std::optional<Charm>` | Charm by belt slot (0..2); `nullopt` out of range or not in game |
| `AllFlasks()` | `std::vector<Flask>` | Every flask slot incl. empty (`FlaskSlotCount()` entries) |
| `AllCharms()` | `std::vector<Charm>` | Every charm slot incl. empty (`CharmSlotCount()` entries) |
| `FlaskSlotCount()` | `int32_t` | Number of flask slots (2 on POE2) |
| `CharmSlotCount()` | `int32_t` | Number of charm slots (3 on POE2) |

See section 8 ("Flasks & charms") for the `Flask` / `Charm` field tables and the `PerUseEffective` limitation.

### PricesService
| Method | Returns | Purpose |
|---|---|---|
| `LookupPrice(name)` | `PriceResult` | Fuzzy host-side price lookup by display name (`found`, `chaos`, `divine`, `exalt`, `category`) |
| `LookupPriceByItem(item, &englishName)` | `PriceResult` | Price by item identity (rarity, unique name, base path), the same in every game language; `englishName` (optional) receives the English name it was looked up by; `found == false` and `""` on a host older than 371; see §14 |
| `CanLookupByItem()` | `bool` | The host prices items by identity (desktop 371+) |
| `GetRates()` | `PriceRates` | Divine / Exalted → Chaos conversion rates |
| `GetStatus()` | `PriceStatus` | `loaded` gate + category status counts (`catsOk` / `catsPending` / `catsFailed`) |
| `GetRevision()` | `uint64_t` | Price snapshot/selection/override revision; invalidate price and rendered-tag caches when a nonzero revision changes, even if conversion rates are unchanged. Returns `0` when an older host does not provide the optional callback. |

### RuneshapeService
| Method | Returns | Purpose |
|---|---|---|
| `Runeshapes()` | `std::vector<Runeshape>` | All resolved Expedition2Encounter devices (id, color, anchor, `bestIndex`) |
| `Rewards(entityId)` | `std::vector<RuneshapeReward>` | Per-device reward slots, each priced via the Prices service |

### AtlasService
| Method | Returns | Purpose |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Atlas panel address; `0` = absent |
| `Nodes(detail)` | `std::vector<AtlasNode>` | All atlas nodes (grid coords, `marker`, `mapState`) |
| `Connections()` | `std::vector<AtlasConnection>` | Per-anchor adjacency (viewport-dependent) |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `0` = revealed Rite-line maps, `1` = picked anchors |
| `GetLineSeed()` | `uint32_t` | Rite reward-selection seed (`0` = none) |
| `Weights()` | `std::vector<AtlasWeight>` | Raw eligibility-weight rows (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | Node display name (`""` when unresolved) |

### SekhemaService
| Method | Returns | Purpose |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Host-resolved trial panel; `0` = absent |
| `ProbeFloor(uiAddress)` | `int` | FloorData layer count (`0` = not a trial floor); cheap pre-filter |
| `GetFloor(panel)` | `SekhemaFloor` | Floor header (`layerCount`, `roomCounts`, `choices`, `counter`) |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | Static room graph in `(layer, index)` order |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | Per-room content FK rows (`rowId` / `rowName`) |
| `GetRoomUsedFlag(sm)` | `int` | `1`=used, `0`=active, `-1`=unreadable |
| `GetStateMachineValue(sm, i, out)` | `bool` | One shared-state value (define order) |
| `GetUiStringId(uiAddress)` | `std::string` | The element's displayed text, as `Ui.GetText`, cut at 255 bytes |

### GamepadService
| Method | Returns | Purpose |
|---|---|---|
| `IsSupported()` | `bool` | The host has controller output for plugins (desktop 366+) |
| `RequestOutput(enable)` | `bool` | Ask for or withdraw controller output (a withdrawal releases what this plugin holds); `false` on an older host, for a plugin that is not enabled, or when none of the 16 output slots is free |
| `Pulse(button, holdMs = 100, holdLeftTrigger = false)` | `GamepadPulseResult` | Press a button for 100–9950 ms: `Admitted`, `Refused`, `NotRequested`, `HostAutomation`, `NotEnabled`, `BadArgument`, `Unsupported` |
| `Cancel()` | — | Release every button this plugin's presses still hold (never anyone else's) |
| `GetState()` | `GamepadState` | `Status`, `Port`, `ControllerUi`, `Requested`, `Ready()` |

The request is per plugin and dropped on Disable/Unload. See section 13 ("Controller output") for the rules.

### LanguageService
| Method | Returns | Purpose |
|---|---|---|
| `IsSupported()` | `bool` | The host answers the program and game language, the kit texts and the game-data revisions (desktop 371+) |
| `UiLanguage(&revision)` | `std::string` | The program language as a program code (`en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW`); `revision` (optional) moves every time the host loads a language; `"en"` and `0` on an older host |
| `GameLanguage()` | `GameLanguageInfo` | The game client's language: `gameCode` (`en`, `ru`, `pt-BR`, `zh-TW`, `ko-KR`, ...), `csdName` (`English`, `Russian`, ...: the language argument of `FormatStatLocalized`), `revision` (moves only when it changes), `known` (`false` and English on an older host) |
| `GameString(id, gameCode = nullptr)` | `std::string` | The game's own UI text (ClientStrings) for `id` in a game language (`nullptr` = the current one); `""` when unknown or on an older host |
| `GameDataRevision(group)` | `uint64_t` | Generation of an installed game-data group (`PSDK_GAMEDATA_GROUP_RADAR_ICONS`, `PSDK_GAMEDATA_GROUP_DAT_SCHEMA`): reload what you derived from it when it moves; `0` = no data yet, an unknown group or an older host |
| `HostText(key)` | `std::string` | The host's text for a `plugin_kit_*` key in the program language (the labels `PluginUi.h` draws itself); `""` for any other key or on an older host |

Your plugin's own texts go through `PluginSDK::I18n::Tr` / `TrF` / `TrId` / `Language()` / `Revision()` (`PluginI18n.h`). See section 5 ("Program and game language", "Localization").

---

## 24. Versioning

`PluginAbi.h` defines:

```cpp
constexpr int PLUGIN_SDK_VERSION = 6;
```

The host compares the `sdk_version` of your info block (`PluginSDK_GetInfo`, §26) with its own `PLUGIN_SDK_VERSION` before `CreatePlugin`; a mismatch refuses the plugin. `GetSDKVersion()` is a helper on the base class that the host does not call.

The SDK version is not your plugin's version. Your plugin's own `X.Y.Z` version lives in `POEFIXER_PLUGIN_INFO` and drives updates (§26, §28); `PluginSDK_GetInfo` also reports the SDK and ImGui versions the DLL was built with, and the host checks both before `CreatePlugin`.

The SDK checks `HostAbi::version` and the required `HostAbi::size_bytes` prefix inside `PluginSDK_AttachHost` (defined inline by `PluginSDK.h` when `PLUGIN_EXPORTS` is set). Optional tail callbacks such as the price revision are checked separately by byte extent before access. If the version or required prefix is incompatible, `ctx()` is non-functional. The base class accessor `HostCompatible()` reports false in that case, and plugins should refuse to act:

```cpp
void OnEnable(bool) override {
    if (!HostCompatible()) {
        ctx()->Log.Error("Host ABI mismatch — disable plugin");
        return;
    }
    // ...
}
```

---

## 25. Sample plugins

Four plugins are designed to be read as documentation:

- **[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)** — broad-surface showcase. One plugin that touches almost every service, organized as one `examples/*.h` per SDK area (Buffs, Entities, Inventory, Flasks, Memory, UI Explorer, Component Reader, Render, Terrain, Events, Log, Skills, and Prices) plus a coverage summary banner. Read this when you want to see how a service is *used*, in context — e.g. the **Prices** tab is the canonical price-fetching demo (§14).

- **[`Plugins/Radar/`](https://github.com/POEFixer/Radar)** — focused real-world example. ~200 lines. A radar overlay built entirely on the public SDK — no offsets, no raw memory reads. Renders the walkable map plus per-entity dots via `Render.GridToLargeMap`. Read this when you want to see the *minimum* code for a particular outcome.

- **[`Plugins/FarmCounter/`](https://github.com/POEFixer/FarmCounter)** — farm-session tracker. Map runs, loot value through `ctx()->Prices`, area modifiers through `ctx()->Game.GetAreaMods`, inventory snapshots, a vendored SQLite history and an overlay. Shows how to ship persistence and an overlay in one DLL.

- **[`Plugins/NinjaPricer/`](https://github.com/POEFixer/NinjaPricer)** — item price overlay. Prices inventory + ground items through the shared host price service (`ctx()->Prices`, §14) — no network code of its own — plus a per-Runeshape rewards window (`ctx()->Runeshape`, §15). Shows real-world inventory iteration and pricing built on host data services.

Every official plugin is a public repository under [github.com/POEFixer](https://github.com/POEFixer); the current list is in the plugin catalog ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)).

---

## 26. Plugin information and versions (required)

Every plugin describes itself once with `POEFIXER_PLUGIN_INFO`. The macro emits the exported function `PluginSDK_GetInfo`, which POEFixer calls **before** `CreatePlugin`. A DLL without it is not loaded.

```cpp
#define PLUGIN_EXPORTS
#include "../../POEFixer/plugin_sdk/PluginSDK.h"
#include "../../POEFixer/imgui/imgui.h"   // before the macro: it records IMGUI_VERSION_NUM

// ... your plugin class, CreatePlugin, DestroyPlugin ...

POEFIXER_PLUGIN_INFO(
    "FarmCounter",
    "Farm Counter",
    "1.0.0",
    "POEFixer",
    "Records your map runs: loot value, map time, kills, gold and XP per hour.")
```

Write it exactly once per plugin, at global scope in one `.cpp`, after including `PluginSDK.h` and `imgui.h`. Use string literals only, one argument per line: the publishing tools read the macro from the source.

| Field | Meaning |
|---|---|
| id | Folder name = DLL name (`Plugins/FarmCounter/FarmCounter.dll`). 1-64 characters of `A-Z a-z 0-9 _`. An id that differs from the folder name still loads, with a warning. |
| display name | UTF-8. Shown as the title of the plugin's tab, in the Plugin Manager and in the plugin catalog. Use normal words with spaces (`"Farm Counter"`); `GetName()` stays the internal name. |
| version | `X.Y.Z`: X is 1-3 digits without a leading zero, Y and Z are exactly one digit each. No prefix, no suffix (`1.0.0`, not `v1.0.0` or `1.0.0-beta`). |
| author | UTF-8, shown in the Plugin Manager. |
| description | One short sentence (at most 200 bytes) telling a player what the plugin gives them. Shown in the Plugin Manager and the catalog. |

**Version numbers.** Every release raises the last digit by one, and a 9 carries over: `1.0.8` → `1.0.9` → `1.1.0`, `1.9.9` → `2.0.0`. POEFixer offers an update only when the released version is higher than the installed one, so every release needs a new number.

The macro checks the id, the version format and the description length at compile time (`static_assert`), so a wrong value fails the build with a readable message. The plugin can read its own block, for example to show its version: `PluginSDK_GetInfo()->version`.

**What POEFixer refuses.** The host reads the block before `CreatePlugin` and does not load the DLL when:

- the DLL has no `PluginSDK_GetInfo` (it was built for a POEFixer older than 364);
- the block is damaged, or reading it crashes;
- `sdk_version` differs from the host's `PLUGIN_SDK_VERSION`;
- `imgui_version_num` differs from the host's `IMGUI_VERSION_NUM`;
- the version or the id breaks the rules above.

A refused plugin stays in the list with the reason, and its tab and the Plugin Manager offer the update. The ImGui check exists because a plugin compiles its own copy of Dear ImGui (§3) but draws into the host's ImGui context. The context's structures change between ImGui versions, so a plugin built with another version would corrupt the host's interface state or crash the overlay.

**After `CreatePlugin`** the host refuses a plugin whose answers cannot come from this SDK: `CreatePlugin` returns no usable object, `PluginSDK_AttachHost` or `GetName()` crashes, or `GetName()` returns something other than a readable text of at most 256 bytes without control characters (a null pointer is allowed: the folder name is used). This is what a DLL built with a compiler whose C++ ABI differs from Visual C++ (MinGW / GCC, clang in GNU mode) or with an edited `PluginSDK.h` does. The host does not call into such a plugin again and keeps its DLL loaded until the program ends, so an update of it takes effect at the next start. Build with Visual C++ (v143, x64) and the SDK headers unchanged.

**A plugin that ends the program while it loads** (a crash no exception handler catches, such as a corrupted heap, or an exit from plugin code during `DllMain`, `CreatePlugin` or the `OnEnable` of a start) is skipped at the next start. The user sees why in its tab and can load it again; a new build of the DLL is loaded again by itself.

**A plugin that crashes or freezes the running program** is named and remembered (POEFixer 415+). When the first frame of a crash after the code of Windows and of the C++ runtime lies in your DLL (on any thread, your own included: for example an exception that leaves one of your callbacks or threads), or the program stops responding inside your frame callback (`Events.Subscribe` with `Frame`) or your `DrawUI`, the next start counts it against your plugin. The first time in 7 days the user is told once. The second time within 7 days the program starts without your plugin (the user's choice to use it is kept) until the user clicks **Turn on again** in its tab; after that only a new crash or freeze stops it at a later start. A new build of your DLL (an update) starts the count again, and a week without one clears it. The program's own catalog plugins follow the same rule. So catch every exception in your own threads and callbacks, never let one leave a thread or a Windows callback, and keep frame callbacks and `DrawUI` short.

---

## 27. Plugin UI kit (`PluginUi.h`)

`POEFixer/plugin_sdk/PluginUi.h` gives plugin settings the same look as POEFixer's own tabs (Health Bars, Atlas). It is header-only and depends only on `imgui.h` and `PluginI18n.h`. Colours come from the live ImGui style, which the host fills from the user's theme, so a plugin follows every theme without naming one. Pass your own texts through `I18n::Tr` (§5, "Localization"); the kit's own few labels already follow the program language.

| Helper | What it gives |
|---|---|
| `BeginCard(id)` / `EndCard()` | One bordered card per section, padded inside so nothing touches an edge |
| `Heading(icon, title, help)` | Accent-coloured section title over a separator (`icon` may be `nullptr`); the optional `help` puts a `?` with the longer explanation right after the title, in a gap before the line |
| `Hint(text)` | A wrapped line of secondary explanation |
| `Tip(text)`, `HelpMarker(text)` | Wrapped multi-line tooltip for the last item (also when it is disabled); a `?` marker beside a control with the longer explanation (for a section title use `Heading`'s `help`) |
| `Check(label, id, &value, tip)` | Checkbox with a stable `###id` and a tooltip |
| `LabelColumn`, `Row(label)`, `RowNoWidth(label)` | One measured label column per block of label-left rows; `Row` also sets a sensible control width |
| `SliderIntRow`, `SliderFloatRow` | Label, clamped slider and tooltip in one call |
| `SubtleButton`, `ButtonWidth`, `AlignRight` | Quiet secondary button, measured button width, right alignment |
| `Swatch`, `Combo`, `InputString`, `InputStringMultiline` | Colour swatch, combo with stable item ids, `std::string` text fields |
| `ConfirmPopup(id, text)` | Small non-modal confirmation (open it with `ImGui::OpenPopup(id)`) |
| `StatusPill(text, color)` | Small rounded status chip ("Live", "Off") |
| `HotkeyCapture(id, &vk, tip)`, `KeyName(vk)` | Key binding button: click it, then press a key or a mouse button (right, middle, 4, 5); Esc cancels, **Clear** unbinds. Stores a Windows virtual-key code |
| `Disclosure(label, id, open)` | Quiet expandable row that stays inside a card (call no `TreePop`) |
| `BeginDiagnostics(tip, id)` / `EndDiagnostics()` | The plugin's Diagnostics section: a card of its own whose single row (bug icon, **Diagnostics**) opens it. Draw the content and call `EndDiagnostics()` only when it returned `true`; on `false` the card is already closed |
| `IsCapturingHotkey()`, `IsWaitingForKey()` | `IsCapturingHotkey()` is true while a key is being bound and until the bound key is released: pause your own hotkeys meanwhile. `IsWaitingForKey()` is true only while the button waits for a key |
| `WideEnoughForTwoColumns()` | Whether two columns still fit |
| `TextOutlined`, `Panel`, `PanelPadding`, `SnapPx` | In-game overlay drawing: pixel-snapped text with a dark outline, the standard translucent panel |

A settings card:

```cpp
#include "../../POEFixer/imgui/IconsFontAwesome6.h"
#include "../../POEFixer/plugin_sdk/PluginUi.h"

void DrawSettings() override {
    using namespace PluginUi;
    BeginCard("##display");
    Heading(ICON_FA_EYE, "Display", "What the plugin draws on screen and where.");
    Check("Show window", "showWindow", &m_show, "Opens the plugin window.\nIt remembers its position.");
    const LabelColumn col({ "Opacity", "Hotkey" });
    col.Row("Opacity");
    ImGui::SliderFloat("##opacity", &m_alpha, 0.3f, 1.0f, "%.1f");
    Tip("How see-through the window is.");
    col.Row("Hotkey");
    HotkeyCapture("##hotkey", &m_hotkeyVk, "Click, then press a key or mouse button.");
    EndCard();
}
```

Layout rules:

1. **Cards.** One card per section, `ImGui::Spacing()` between cards. No text, field or button touches the edge of the tab, a window or a card.
2. **Label column.** Label-left rows in a block share one `LabelColumn` built from all of the block's labels. Never hard-code positions or widths such as `SameLine(120)` or `PushItemWidth(80)`.
3. **Tooltips.** Every control whose effect is not obvious gets a `Tip(...)`. Tooltips are wrapped (about 30 em) or split with `\n`. Longer details go behind a `?`, not into the label: a section's in `Heading(icon, title, help)`, a control's in `HelpMarker` (a `HelpMarker` after a heading would land on its line).
4. **Dependent controls** are dimmed with `ImGui::BeginDisabled()` / `EndDisabled()`, never hidden.
5. **Stable ids.** Use `Check(label, id, ...)` or `"Text###id"`, so changing a label never resets the control.
6. **Two columns** only when `WideEnoughForTwoColumns()`; otherwise stack the cards.
7. **Hotkeys** use `HotkeyCapture`, which stores a virtual-key code you can pass to `GetAsyncKeyState`.
8. **Overlay text** uses `TextOutlined` (readable on any ground) and `Panel` for backgrounds.
9. **No `ImGui::BeginPopupModal`:** the overlay cannot hit-test a modal's backdrop. Use `ConfirmPopup` or `ImGui::BeginPopup`.
10. **Check narrow and large.** Make the POEFixer window narrow and try Font Scale 0.8 to 1.5: nothing may overlap or be cut off.
11. **Diagnostics** (dry runs, scan state, what the plugin sees) go last, inside `BeginDiagnostics` / `EndDiagnostics`, so they look the same in every plugin.

[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) uses the kit for its settings tab and is the reference layout.

---

## 28. Distribution and updates

**Build.** Compile the SDK's own Dear ImGui 1.93.0 from `POEFixer/imgui/` (§3), never another ImGui copy or version: the host refuses a plugin built with a different `IMGUI_VERSION_NUM` (§26). Build Release x64 without debug information, so the DLL carries no PDB reference and no local folder paths.

**Release.** Publish each version as a GitHub release:

- tag `v<version>`, the same number as in `POEFIXER_PLUGIN_INFO` (`v1.2.3` for `"1.2.3"`);
- one asset `<Name>.zip` containing `Plugins/<Name>/<Name>.dll`, plus any runtime files your plugin needs under `Plugins/<Name>/` (for example `Plugins/SekhemaHelper/resources/`). Nothing else may be in the zip: an entry outside `Plugins/<Name>/` rejects the whole package;
- no PDB files and no files with your local paths;
- release notes as `- ` bullet lines; POEFixer shows them under "What's new".

An update replaces only the files in the zip and keeps every other file in the plugin folder. Do not ship files your users change (settings, history): create them at run time, so an update never overwrites them.

**How players install it.**

- **Official plugins** are listed in the POEFixer plugin catalog ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)). Players install them from **Plugins → Plugin Manager → Available**; the download is checked against the catalog's SHA-256.
- **Your own plugin** can be installed with **Plugins → Plugin Manager → Add from GitHub** and your repository address. For that, the repository name must equal the plugin id, the latest release must be tagged `vX.Y.Z`, and its asset must be `<Repo>.zip` (at most 64 MiB). An id that is already in the official catalog cannot be added this way. Ask players to add only plugins from authors they trust.

POEFixer checks the catalog and the added repositories on startup and at the interval the player chooses. It offers an update when the latest release's version is higher than the installed one; the update is downloaded, checked, and the plugin is reloaded in place with its settings and on/off state kept. A plugin installed from the Plugin Manager is turned on right away; a plugin copied into `Plugins/` by hand starts turned off.

---

## Inventory snapshots (SDK v6, 2026-09-13)

`ctx()->Inventory.ReadSnapshot(inventoryId)` returns one coherent
`PluginSDK::InventorySnapshot`:

| Field | Meaning |
| --- | --- |
| `Supported` | The host provides this optional SDK v6 callback. |
| `Ready` | The requested inventory has a real item scan belonging to the retained publication's current area. |
| `ScanStamp` | Opaque token identifying that inventory's completed scan; zero when unavailable. Compare equality only. |
| `AreaChangeCounter` | Area token of that retained publication; compare with the game snapshot used by your consumer. |
| `Value` | Inventory metadata and owned item/string copies from the same publication; empty when not ready. |

A ready result with `Value.Items.empty()` proves an empty inventory. An unread,
missing, detached, stale-area, or incomplete result has `Ready == false`; do
not treat it as empty. The call reads a cache: `Scan(id)` remains an asynchronous
request, and repeated reads of the same completed scan return the same
`ScanStamp`. Consumers requiring two agreeing scans must wait for two different
nonzero stamps. Do not interpret the stamp as a clock or apply an age conversion.

The inventory publication can be newer than a separately acquired game snapshot.
Before attributing a scan to a map or session, require its `AreaChangeCounter` to
match that game snapshot. Reject a mismatch without consuming its `ScanStamp`.
This check also applies to session-reset peeks performed before the next game frame.

```cpp
const auto frame = ctx()->Game.GetSnapshot();
auto snapshot = ctx()->Inventory.ReadSnapshot(1); // backpack
if (!snapshot.Supported) {
    // Older host: use an explicitly conservative fallback or disable the feature.
    // Legacy empty vectors cannot prove that the inventory was actually scanned.
    return;
}
if (!snapshot.Ready || snapshot.AreaChangeCounter != frame.AreaChangeCounter ||
    snapshot.ScanStamp == lastProcessedInventoryScan) return;
lastProcessedInventoryScan = snapshot.ScanStamp;
for (const auto& item : snapshot.Value.Items) {
    // Item strings are copied during the synchronous host callback and can be kept.
}
```

The ABI adds only `HostAbi::read_inventory_snapshot` at the tail; the SDK checks
the complete `size_bytes` extent before reading its pointer. SDK version remains
6. `InventoryAbi`, `InventoryServiceAbi`, and existing `Get`, `GetAll`,
`GetItems`, and `Scan` behavior remain unchanged. No caller should combine a
separate readiness check with legacy enumeration to reconstruct this guarantee.


---

[← Home](Home)
