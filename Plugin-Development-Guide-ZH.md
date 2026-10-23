[← Home](Home)

---

# 插件开发指南

POEFixer 插件是原生 C++ DLL，在运行时从 `Plugins/<PluginName>/<PluginName>.dll` 加载。它们读取实时游戏状态、绘制 ImGui 叠加层、持久化自身设置，并订阅宿主事件。

---

## 1. 概述

插件 SDK 采用三层架构：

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

- 插件作者只需包含一个头文件：`POEFixer/plugin_sdk/PluginSDK.h`。
- 该头文件声明 `PluginSDK::` 命名空间中的全部内容，并在底层引入 `PluginAbi.h` 中的 C ABI。你可以知道后者的存在，但几乎不需要去看它。
- 所有 `std::*` 容器都保留在插件 DLL 内部。只有 POD 类型可以跨越宿主边界。这意味着用某个工具链版本构建的插件不会与宿主的 STL 纠缠在一起——双方共享的类型只有整数、浮点数、指针和小型结构体。

可以在以下位置找到 SDK 头文件：

- `POEFixer/plugin_sdk/PluginSDK.h` —— 插件作者使用的 C++ 包装层。
- `POEFixer/plugin_sdk/PluginAbi.h` —— 底层的纯 C ABI。

仓库中附带的参考插件（可作为文档阅读）：`Plugins/ExamplePlugin/`、`Plugins/Radar/`、`Plugins/FarmCounter/`、`Plugins/NinjaPricer/`。它们都是 [github.com/POEFixer](https://github.com/POEFixer) 上的公开仓库。

---

## 2. Hello-world 插件

一个能够加载并在宿主日志中打印消息的最小插件：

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

构建为 `Plugins/Hello/Hello.dll`，重启宿主，然后在 **Plugins** 下该插件的选项卡中启用。`POEFIXER_PLUGIN_INFO` 是必需的：没有它，POEFixer 会拒绝该 DLL（§26）。

---

## 3. 项目设置

使用 [`Plugins/ExamplePlugin/ExamplePlugin.vcxproj`](https://github.com/POEFixer/ExamplePlugin/blob/master/ExamplePlugin.vcxproj) 作为标准模板。关键设置如下：

- **配置类型：** DynamicLibrary
- **平台工具集：** v143（Visual Studio 2022）
- **字符集：** Unicode
- **语言标准：** `stdcpp20`
- **运行库：** `MultiThreadedDLL`（Release）/ `MultiThreadedDebugDLL`（Debug）。必须与宿主一致。
- **预处理器定义：** `PLUGIN_EXPORTS;NDEBUG;_WINDOWS;_USRDLL;_CRT_SECURE_NO_WARNINGS`
- **附加包含目录：** `$(SolutionDir)POEFixer`
- **输出目录：** `$(SolutionDir)x64\Release\Plugins\<YourPlugin>\`
- **目标名称：** 必须与文件夹名一致（`Plugins/MyPlugin/` → `MyPlugin.dll`）

宿主会扫描 `Plugins/` 下的每个子文件夹，查找 `<FolderName>.dll`。该 DLL 必须导出四个符号：

- `CreatePlugin` —— 工厂函数；返回 `PluginSDK::Plugin*`。
- `DestroyPlugin` —— 析构函数；接受 `PluginSDK::Plugin*`。
- `PluginSDK_AttachHost` —— 装配 `Context`。在 `PluginSDK.h` 内为你定义好，并在设置 `PLUGIN_EXPORTS` 时自动发出。
- `PluginSDK_GetInfo` —— 插件的 id、显示名称、版本，以及构建时使用的 ImGui 版本。由 `POEFIXER_PLUGIN_INFO(...)` 生成（§26）。

推荐的源码布局：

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

`Directory()` 返回以宿主 EXE 目录为根的绝对 UTF-8 路径——不要自己再在前面拼接 EXE 路径。该目录字符串按值保存在 `PluginSDK::Plugin` 内部，因此可以在宿主容器重新分配和重新加载周期中存活，不存在生命周期问题。

每个插件都要在 `POEFIXER_PLUGIN_INFO` 之前包含 `POEFixer/imgui/imgui.h`，宏会记录其版本。SDK 在 `POEFixer/imgui/` 中自带 Dear ImGui **1.93.0**；请只编译这一份，不要使用其他 ImGui 副本或版本，因为宿主会拒绝用其他 ImGui 版本构建的插件（§26）。要绘制界面，请把以下文件加入 `<ClCompile>`（宿主也会链接它们，但插件侧的 ImGui 是每个 DLL 独立的）：

```
..\..\POEFixer\imgui\imgui.cpp
..\..\POEFixer\imgui\imgui_draw.cpp
..\..\POEFixer\imgui\imgui_tables.cpp
..\..\POEFixer\imgui\imgui_widgets.cpp
```

在 `OnEnable`、`DrawUI` 和 `DrawSettings` 中，连接到宿主的 ImGui 上下文（`DrawUI` 与 `DrawSettings` 之间它可能不同，参见 §22 中的陷阱 7）：

```cpp
if (ctx()->ImGuiContext)
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
```

---

## 4. 生命周期钩子

`PluginSDK::Plugin` 是一个虚基类。在你的插件中重写以下方法（按大致调用顺序排列）：

| 方法 | 调用时机 | 典型用途 |
|---|---|---|
| `const char* GetName() const` | 构造完成后调用一次 | 返回你的插件显示名称 |
| `void OnEnable(bool isGameAttached)` | 用户启用插件时（或启动时若已持久化） | 加载设置、订阅事件、连接 ImGui 上下文 |
| `void DrawSettings()` | 插件设置面板打开时的每一帧 | 配置项的 ImGui 控件 |
| `void DrawUI()` | 插件启用时的每一帧 | 绘制 ImGui 叠加层（游戏叠加层使用 `ImGui::GetBackgroundDrawList()`）|
| `bool WantsOverlay() const` | 每帧轮询 | 若需要宿主进入叠加（点击穿透）模式则返回 `true` |
| `void SaveSettings()` | 每 60 秒（宿主自动保存）、禁用时以及宿主关闭时 | 将配置持久化到磁盘 |
| `void OnDisable()` | 用户禁用时，或宿主关闭时 | 释放资源、取消订阅事件 |

只有 `GetName` 是必须实现的；其余都有安全的默认实现。

在 `CreatePlugin` 之前，宿主会读取插件的信息块（§26），并拒绝没有信息块、或为其他 SDK 或 ImGui 版本构建的 DLL。 宿主还会在 `CreatePlugin` 之后立即调用 `GetSDKVersion()`（在基类中定义，请勿重写），用以验证插件与宿主版本一致。不匹配 → 拒绝加载插件。

---

## 5. Context 上下文

`ctx()` 返回 `const PluginSDK::Context*`，这是 17 个服务的聚合体：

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
    PricesService     Prices;       // poe2scout item prices (host-loaded once, shared)
    RuneshapeService  Runeshape;    // Expedition2Encounter devices + per-device rewards
    AtlasService      Atlas;        // endgame-atlas nodes / adjacency / Rite selection / weights
    SekhemaService    Sekhema;      // Trial-of-the-Sekhemas floor graph / choices / content FKs
    GamepadService    Gamepad;      // press buttons on the game's controller (desktop 366+)
    void* ImGuiContext;            // pass to ImGui::SetCurrentContext
    void* D3DDevice;               // ID3D11Device* for texture loading
};
```

一眼看懂——每个服务的用途：

| 服务 | 用途 |
|---|---|
| `GameService`       | 快照、状态标志、屏幕与窗口信息 |
| `EntitiesService`   | 枚举、按 ID 查找、关注生命周期 |
| `ComponentsService` | 21 个读取器 + 4 个枚举器 + 约 10 个便捷辅助函数 |
| `InventoryService`  | 扫描、枚举、按物品读取词缀 |
| `UiService`         | 树遍历、`FindPanelByStringId`、`ComputeScreenRect` |
| `RenderService`     | `WorldToScreen`、`GridTo{Large,Mini}Map`、各种变换 |
| `TerrainService`    | 可行走网格 + 高度网格（RAII）、TGT 位置 |
| `MemoryService`     | RPM 原语——只在没有更高层调用时使用 |
| `LogService`        | `Debug` / `Info` / `Warn` / `Error` |
| `EventsService`     | `Subscribe` / `Unsubscribe` / `On{Area,Frame,Attach,Detach}` |
| `OverlayService`    | `SetIncludeSleepingEntities` / `SetWantsOverlayInput`——地图拾取器友好 |
| `FlasksService`     | 生命/魔力药瓶 + 护符——充能数、`Usable`、`Active`、每次使用量、词缀数量 |
| `PricesService`     | `LookupPrice` / `GetRates` / `GetStatus`——宿主加载的 poe2scout 价格，所有插件共享 |
| `RuneshapeService`  | `Runeshapes` / `Rewards`——已解析的 Expedition2Encounter 设备及每设备奖励 |
| `AtlasService`      | `GetPanel` / `Nodes` / `Connections` / `Selection` / `GetLineSeed` / `Weights`——终局 Atlas 面板的实时数据 |
| `SekhemaService`    | `GetPanel` / `GetFloor` / `Rooms` / `Content` / 房间标志读取——Trial of the Sekhemas 楼层地图数据 |
| `GamepadService`    | `RequestOutput` / `Pulse` / `Cancel` / `GetState`——在游戏读取的手柄上按下按钮（desktop 366+，§13） |

`ctx()` 从宿主调用 `OnEnable` 起到 `OnDisable` 返回之前一直有效。不要在热重载或 DLL 卸载边界之间缓存 `ctx()`。

---

## 6. 读取游戏状态

`ctx()->Game.GetSnapshot()` 返回按值传递的 `Snapshot`——当前帧的完整不可变视图。`GetSnapshot()` 会遍历 `abi->entities.enumerate` 并在返回前填充 `snap.Entities`，因此开销随附近实体数量而增长。每帧只调用一次并复用结果。

如果只需要一种实体类型，可以传入 `EntityType` 筛选条件：

```cpp
auto monsters = ctx()->Game.GetSnapshot(PluginSDK::EntityType::Monster);
```

`monsters.Entities` 中只包含怪物；`Player`、区域数据、地图和生命状态等信息仍会填充。SDK 仍然遍历主程序的 ABI 条目，但会在转换前跳过其他实体类型，从而避免为其字符串分配内存和进行复制。不传参数的 `GetSnapshot()` 仍然包含所有实体。要使用筛选功能，请用更新后的 SDK 重新构建插件；现有兼容的 v6 主程序无需更新，ABI 布局和版本也保持不变。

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

快照本身直接携带的内容（无需进一步调用服务）：
- 状态与标志：`State`、`IsAttached`、`IsWindowValid`、`GameWindowForeground`、`IsTown`、`IsHideout`、`IsPaused`、`IsSkillTreeVisible`。
- 区域：`CurrentAreaName`、`CurrentAreaHash`、`CurrentAreaLevel`、`AreaChangeCounter`。
- 世界：`Player`（完整 `Entity`）、`Entities`（完整 `std::vector<Entity>`）、`Vitals`、`LargeMap`、`MiniMap`、`WorldToScreenMatrix[16]`。
- 窗口：`ScreenWidth`、`ScreenHeight`、`ProcessId`、`GameWindow`、`LastUpdateTime`、`WorldToGridConvertor`。

快照中**不**包含的内容——需通过服务获取：背包内容（`InventoryService`）、增益（`ComponentsService::EnumerateBuffs`）、按物品的词缀列表（`InventoryService::ReadItemMods`）、UI 面板（`UiService`）。

当你不需要完整快照时可用的轻量辅助函数：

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

当 POEFixer 叠加层自身拥有焦点时，`IsForeground()` 同样为 true。向游戏发送输入的插件还应额外要求 `GetForegroundWindow() == ctx()->Game.GetGameWindow()`。游戏的 Esc 菜单对应 `snap.IsPaused` / `GameState::Escape`。

`GetHiveblood` 读取 Genesis 树（Hiveblood）资源计数器——这是一次经由 `GameService` 路由的 host-tail 读取（与 `GetGold` / `GetAreaId` 同族）：

```cpp
int32_t hiveblood = 0;
if (ctx()->Game.GetHiveblood(hiveblood)) {
    // in a Genesis map: hiveblood holds the current resource count
}
// Returns false (leaving the out param untouched) when not in game, the chain
// is broken, or the host predates the tail function — always gate on the return.
```

### 区域词缀（`GetAreaMods`）

`GetAreaMods()` 按面板顺序返回当前地图区域信息面板中的各行；在地图之外为空。请按 `statId`（即其 Stats.dat Id）匹配词缀：该字符串在各补丁之间保持不变，而 `statRowIndex`（游戏的运行时属性键，Stats.dat 行 + 1，与 `EnumerateSkillStats` 使用的编号相同）每当游戏补丁在 Stats.dat 中插入行时都会变化。

```cpp
for (const auto& mod : ctx()->Game.GetAreaMods()) {
    // mod.text   "27% increased Rarity of Items found in this Area"
    // mod.statId "map_item_drop_rarity_+%"  (empty on an older host)
    // mod.value  27 (raw final value)
    if (mod.statId == "map_item_drop_rarity_+%") { /* ... */ }
}
```

描述有两行的词缀会以两个 `statId` 相同的条目出现。文本与 Id 来自宿主地图词缀表的同一行，因此二者始终一致；在插入了 Stats.dat 行的游戏补丁之后，只要宿主已针对该补丁完成更新，二者就都是正确的。

### 宿主自动化锁（`IsHostAutomationActive`）

宿主持有自动化锁期间，`IsHostAutomationActive()` 为 `true`：宿主的自动化正在驱动游戏输入，期间宿主会跳过插件的背包扫描（`Inventory.Scan`）。自行发送输入（点击、按键）的插件应在其为 `true` 时保持不动。在早于 desktop 365 的宿主上，`HasHostAutomationFlag()` 为 `false`，此时 `IsHostAutomationActive()` 始终返回 `false`。目前持有该锁的是宿主的制作自动化。

```cpp
if (ctx()->Game.IsHostAutomationActive()) return;   // let the host finish first
```

### 仓库对象（`EnumerateStashObjects`）

仓库和公会仓库对象经常不在 `Snapshot.Entities` 中：游戏会把其中许多标记为无效，而实体列表会丢弃这些对象。宿主为自己走向仓库的流程单独维护一份仓库对象列表，并在任一插件通过 `ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects)`（§13）请求期间将其提供给插件：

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

对象按 rank 2 优先的顺序返回，因此某个域中的第一个对象就是宿主自己走向仓库时会选择的那个。`std::nullopt` 表示"不可用"：没有插件请求该列表、宿主尚未构建它（请求后的第一个宿主节拍、加载中、不在游戏中），或宿主早于 desktop 365（`HasStashObjects()` 为 false）。空 vector 是真实的答案：该区域没有仓库对象。位置未知的对象会被省略。

### 仓库标签页（`EnumerateStashTabs`）

`EnumerateStashTabs(domain)` 按标签列表顺序列出某个域（`StashDomain::Own` 或 `StashDomain::Guild`）**已打开**的仓库面板中的标签页，包括用户设置的标签页名称，以及以客户端像素表示的点击矩形（即 `ComputeScreenRect` 使用的坐标）：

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

- `Status`：`>= 0` 表示面板已打开（值为标签页数量）；`-1` 表示该面板未打开（或不在游戏中）；`-2` 表示不支持该域（在早于 desktop 365 的宿主上也是如此，此时 `Supported` 为 false）。
- `OnScreen` 表示该矩形正在显示且其中心位于屏幕上。宿主能读取时，标签列表来自面板的标签下拉列表，否则来自按钮条。列表项被隐藏的标签页（列表已折叠）如果有可见的按钮条按钮，就使用该按钮的矩形；没有人能看到的标签页会报告 `OnScreen == false`，矩形为宿主计算出的任意值。
- `Toggle` 是展开已折叠标签列表的控件；宿主无法识别它时（desktop 365 上即是如此），`Toggle.OnScreen` 为 false。
- 自己的仓库与公会仓库通过哪一方的标签网格被实例化（是否为玩家背包）来区分，绝不通过本地化的标题区分。

---

## 7. 读取组件

实体通过 `entity.Components` 暴露其组件——一个由 `uintptr_t` 地址构成的 `ComponentAddresses` 结构体。将每个地址传给对应的 `ComponentsService::Read*` 即可获得按值返回的快照。

```cpp
for (const auto& e : snap.Entities) {
    if (!e.Components.HasLife()) continue;
    PluginSDK::Life life = ctx()->Components.ReadLife(e.Components.Life);
    if (life.Valid && life.Health.Current > 0) {
        ctx()->Log.Info("alive monster");
    }
}
```

共有 **21 个组件读取器**：`ReadLife`、`ReadRender`、`ReadPositioned`、`ReadTargetable`、`ReadChest`、`ReadShrine`、`ReadStack`、`ReadCharges`、`ReadPlayer`、`ReadAnimated`、`ReadTransitionable`、`ReadTriggerableBlockage`、`ReadMinimapIcon`、`ReadStateMachine`、`ReadBase`、`ReadMods`、`ReadStats`、`ReadBuffs`、`ReadActor`、`ReadNpc`、`ReadDiesAfterTime`。

`ComponentAddresses` 本身包含 24 个槽位：上述 21 个加上三个标记位（`Buffs`、`WorldItem`、`AreaTransition`）以及 `OMP`（宿主内部使用）。`Buffs` 是一个存在性标记——实际的增益列表来自 `EnumerateBuffs`。`WorldItem` / `AreaTransition` 是实体类型标记，而非真正的组件。所有槽位都在 `ComponentAddresses` 上有对应的 `HasX()` 谓词。

针对变长数据组件的集合式读取器：

```cpp
auto buffs  = ctx()->Components.EnumerateBuffs(e.Components.Buffs);            // std::vector<Buff>
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);     // std::vector<ActiveSkill>
auto stats  = ctx()->Components.EnumerateStats(e.Components.Stats);            // std::vector<StatEntry>
auto mods   = ctx()->Components.EnumerateItemMods(e.Components.Mods);          // std::vector<Mod>
```

便捷辅助函数（一次性使用——内部会为你调用 `Read*`）：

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

每个返回结构体上的 `Valid` 标志让你无需异常即可处理"组件地址为 0 / 读取失败"的情况。如果你已经获得了父结构体（`Life`、`Mods` 等），请直接访问其字段，而不要再调用辅助函数——辅助函数每次都会重新读取组件。

**区分地面效果** —— 许多地面效果共用同一个实体路径 `Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect`，因此仅凭路径无法区分「感电地面」和「燃烧地面」。`ReadGroundEffect` 解析该实体的 `GroundEffect` 组件及其 `groundeffects.datc64` 行。传入**实体地址**（`GroundEffect` 组件不在 `Components` 中，宿主会替你解析——与 `ReadPathfinding` 的惯例相同），然后通过 `TypeId` 进行匹配，这是稳定的、与补丁无关的键：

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

`GroundEffect` 结构体：

| 字段 | 含义 |
|---|---|
| `Valid` | 若实体没有 `GroundEffect` 组件或读取失败则为 `false` |
| `TypeId` | `groundeffecttypes` Id —— 用于匹配的稳定键（如 `ShockedGround`） |
| `Radius` | 效果半径（世界单位）；变体未设置时为 `0` |
| `EndEffect` | 结束行为：`fadeout` / `close` / `end` |
| `BuffVisual1` | `buffvisuals` Id（如 `ground_fire_burn_white`）；未设置时为空 |
| `BuffVisual2` | `buffdefinitions` Name（如 `ground_tar_gold`）；未设置时为空 |
| `AoFile` | 首个 `.ao`/`.aoc` 视觉路径；无时为空 |
| `GroundEffectsRowAddr` / `GroundEffectTypesRowAddr` | 原始 dat 行指针（会话内稳定），用于高级交叉引用 |

效果的世界坐标来自实体本身（`Entity.WorldX/Y/Z`，或 `Render`/`Positioned` 组件），因此不在结构体中重复存储。`ReadGroundEffect` 每次调用都会重新读取，请按扫描间隔缓存结果。在此 API 加入之前构建的宿主上，该函数返回无效的 `GroundEffect`（它位于 SDK v6 只增尾部，已做空值检查）。

### ActiveSkill 字段

`EnumerateActiveSkills(actorAddr)` 为实体 `Actor` 上每个已授予/已镶嵌的技能各返回一个 `ActiveSkill`。除 `Name` 外，该结构体还携带冷却状态以及一个已解码的宝石/插槽描述符：

| 字段 | 含义 |
|---|---|
| `Name` | 技能内部名称 |
| `CurrentSize` / `TotalUses` / `UseStage` | 阶段/使用次数计数器（原始值） |
| `CastType` | 原始施法类型 id |
| `TotalCooldownMs` | 完整冷却时长，单位毫秒 |
| `CanBeUsed` | 宿主的"当前可用"标志 |
| `MaxUses` | 该技能拥有的冷却充能数（`0` = 不受冷却约束） |
| `TotalActiveCooldowns` | 当前处于冷却中的充能数。当 `MaxUses > 0` 时，**剩余可用次数 = `MaxUses - TotalActiveCooldowns`**。 |
| `GrantedEffectsPerLevelAddr`, `ActiveSkillsDatAddr`, `GrantedEffectStatSetsPerLevelAddr`, `SkillDetailsAddr` | 原始 DAT 行地址——传给 `ctx()->Memory.Read*` 以获取更深层的技能数据。 |
| `EquipmentInfoPacked` | 原始的宝石/插槽打包字（解码结果见下方 `Equipment`）。 |

该打包字已为你解码进 `skill.Equipment`：

| `Equipment` 字段 | 含义 |
|---|---|
| `GemNameHash` | 高 16 位——宝石身份哈希 |
| `InventorySlot` | 宝石所在的装备槽位（从 1 开始编号） |
| `LinkIndex` | 该物品内的连接组索引 |
| `SocketIndex` | 该连接组内的插槽索引 |
| `UnknownFlag` / `CanBeOnPlayerItem` | 剩余标志位（位布局见 `PluginSDK.h`） |

```cpp
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);
for (const auto& s : skills) {
    if (s.MaxUses > 0) {
        int remaining = s.MaxUses - s.TotalActiveCooldowns;
        ctx()->Log.Info((s.Name + ": " + std::to_string(remaining) +
                         "/" + std::to_string(s.MaxUses) + " charges").c_str());
    }
    // s.Equipment.LinkIndex / s.Equipment.SocketIndex —— 宝石所在的位置
}
```

### 单个技能的已评估属性与 DPS（`EnumerateSkillStats`）

`EnumerateSkillStats(skillDetailsAddr)` 暴露的是游戏引擎自身对单个技能的已评估属性容器——包括游戏内技能面板所显示的 DPS 系列属性。请传入**同一帧**内某次 `EnumerateActiveSkills` 结果中的 `ActiveSkill::SkillDetailsAddr`（技能地址会在跨帧/跨区域切换后过期；过期地址会安全地返回空向量，在此 API 加入之前构建的宿主上同样如此）。

每个返回的 `SkillStatEntry` 为 `{SetIndex, StatId, Value}`：

- **`SetIndex 0` 是该技能的当前上下文属性集**——每个技能都有，具有持久性（面板关闭后依旧保留），是技能面板 DPS 行数据的准确来源。
- 后续的集合是该技能按部分划分的属性集——对于召唤/指挥类技能，随从一侧的属性就存放在这里。
- `StatId` 是 **Stats.dat 行索引 + 1**（引擎运行时使用的属性键；`0` 是游戏用于表示"无属性"的哨兵值）。属性名称需要通过导出 `Stats.dat` 来解析。
- `Value` 是原始 `int32`；许多 DPS 系列属性采用 ×100 定点数表示。

常用的运行时 id：

| StatId | 属性（Stats.dat 行 + 1） | 缩放 |
|---|---|---|
| 691 | `hundred_times_attacks_per_second` | ×100 |
| 692 | `hundred_times_damage_per_second` | ×100 |
| 695 | `hundred_times_casts_per_second` | ×100 |
| 1982 / 1983 | `hundred_times_average_damage_per_hit` / `..._per_skill_use` | ×100 |
| 694 | `base_spell_cast_time_ms` | ms |
| 2079 | `skill_show_average_damage_instead_of_dps` | 标志 |

```cpp
auto skills = ctx()->Components.EnumerateActiveSkills(snap.Player.Components.Actor);
for (const auto& s : skills) {
    for (const auto& st : ctx()->Components.EnumerateSkillStats(s.SkillDetailsAddr)) {
        if (st.StatId == 692) {  // hundred_times_damage_per_second
            ctx()->Log.Info((s.Name + " DPS: " +
                             std::to_string(st.Value / 100.0)).c_str());
        }
    }
}
```

需要注意的几点：

- **DPS 系列属性是虚拟的。** 引擎通过回调计算这些属性（`DPS = rate/100 × avg damage`），并且只为它实际显示过的上下文保存结果。当前上下文属性集携带的是游戏本身最后一次评估出的数值；其他上下文（灌注提示页签、武器切换预览等）只在鼠标悬停时临时评估，无法持久读取。因此在拥有动态伤害增益的怪物身上，数值可能会比实时提示框滞后几个百分点——游戏自身的技能列表和提示框之间也是同样的不一致。
- **随从的 DPS 记录在随从自己身上。** 召唤类技能自身的属性集只描述召唤物本身；提示框中"Basic Attack"数值来自随从实体的 `Actor` 组件——需遍历实体列表找到友方怪物，再对其攻击技能调用 `EnumerateActiveSkills(minion.Components.Actor)` → `EnumerateSkillStats(...)`。
- `EnumerateActiveSkills` 对每个技能名都会返回**两条记录**（对应不同的评估上下文，例如武器组）——如果你要查找特定属性，两条都需要查询。

### 实体字段

每个 `Entity`（包括 `snap.Player` 以及 `snap.Entities` 中的成员）都携带相同的字段集合：

| 分组 | 字段 |
|---|---|
| Identity | `Id`、`Address`、`EntityDetailsAddress`、`RenderComponentAddress`、`IsValid` |
| Classification | `EntityType`、`EntitySubtype`、`EntityState`、`Rarity`、`Reaction`、`Zone`（`NearbyZone`：InnerCircle≈60 / OuterCircle≈120 / Far）|
| Position | `GridPositionX`、`GridPositionY`、`TerrainHeight`、`WorldX/Y/Z`、`ModelBoundsZ` |
| Quick vitals | `CurrentHP`、`MaxHP`、`CurrentES`、`MaxES`（当你只需要总量时，可避免一次 `ReadLife`）|
| Strings | `Path`（`std::wstring`，`Metadata/...`）、`PlayerName`（`std::wstring`）、`TgtPath`（`std::string`，资源路径）|
| State | `IsSleeping`、`IsChestOpened` |
| Components | `Components`（`ComponentAddresses` 子结构体）|

### 关注特定实体

如果你需要跨帧追踪某一个实体（例如玩家正在打开的箱子），并且不想每帧扫描完整的实体列表，可以注册一个关注：

```cpp
ctx()->Entities.Watch(entityId);
// ...later:
if (auto opt = ctx()->Entities.GetWatchedComponents(entityId)) {
    PluginSDK::ComponentAddresses comps = *opt;
    PluginSDK::Life l = ctx()->Components.ReadLife(comps.Life);
}
bool active = ctx()->Entities.IsWatched(entityId);
ctx()->Entities.Unwatch(entityId);
```

`FindById(id)` 用于一次性查找，返回 `std::optional<Entity>`；`GetPlayer()` 始终返回本地玩家。

### 地面物品（WorldItem 容器）

掉落在地面上的物品在 `snap.Entities` 中以路径 `Metadata/MiscellaneousObjects/WorldItem` 的 `EntityType::Item` 实体形式出现。它们是**容器实体** — 它们不直接携带 `Mods` / `Base` / `Stack` / `Sockets`。真实的物品实体位于一次间接引用之外。

要将内部物品实体作为常规 `Entity` 快照获取，请使用 `Entities.GetWorldItemInner`：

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

`GetWorldItemInner` 仅对真正的 WorldItem 容器成功 — 使用背包物品地址调用会返回 `std::nullopt`。如果您希望获得与背包物品相同的数据形态（无需手动遍历组件），下一节中的 `Inventory.ReadItem*` 系列会透明地自动解析 WorldItem 容器。

**游戏内风格的词缀文本 + 基础 / 聚合属性（v6，2026-06-24）。** 将任意属性键格式化为游戏内提示框中显示的相同文本，并读取物品的基础防御数值以及聚合的地图/路径石属性：

```cpp
// 以游戏呈现的方式渲染词缀（"19% increased Monster Damage"）。
for (const auto& m : im.ExplicitMods) {
    std::string text = ctx()->Inventory.FormatStat(m.StatKey, m.Value0, m.Value1);
    if (!text.empty()) { /* draw `text` */ }
}

// 物品基础防御数值。EnergyShield 是游戏内（计算后）的数值；
// Ward/Armour/Evasion 是物品的基础数值。当物品
// 没有 Armour 组件时（货币、宝石、珠宝、路径石等），Valid == false。
PluginSDK::ItemBaseStats bs = ctx()->Inventory.ReadItemBaseStats(item.Address);
if (bs.Valid) { /* bs.EnergyShield, bs.Ward, bs.Armour, bs.Evasion */ }

// 以属性 id 为键的聚合属性 —— 例如路径石的物品稀有度（8206）、
// 怪物包大小（8207）、怪物稀有度（8208）、怪物效力（8209）、
// 路径石掉落几率（8210）。
for (const auto& [statId, value] : ctx()->Inventory.ReadItemAggregatedStats(item.Address)) {
    // 自行将 statId 映射到标签；数值为带符号的百分比
}
```

`FormatStat` 使用宿主的 `.csd` 属性描述集（首次使用时下载），因此在该数据准备好之前会返回空字符串——此时可回退到原始 `Mod` 字段。`ReadItemBaseStats` / `ReadItemAggregatedStats` 均接受背包物品或 WorldItem 容器地址。

**本地化的物品文本（宿主 347+）。** 物品和词缀名称以游戏客户端的语言返回，编码为 UTF-8：`InventoryItem.BaseTypeName` / `UniqueName`、`ReadItemBaseTypeName` / `ReadItemUniqueName`、`Mod.AffixName`、`Base.BaseTypeName`、`Flask.Name` / `Flask.BaseType`、`Charm.Name` / `Charm.BaseType`、`Player.Name` 和 `MonsterMod.Name`。在韩语客户端上，Seal Relic 显示为 `인장 유물`，而不是 `Seal Relic`。347 之前的宿主会把每个非 ASCII 字符都变成 `?`（`?? ??`）。`Path`、`Mod.Name`、`Mod.StatKey` 和 `Mod.Id` 仍是 ASCII 标识符。未鉴定的传奇物品按其美术图命名，使用英文。请逐字节比较这些字符串，或只对 ASCII 字母做不区分大小写的比较：对普通 `char` 调用 `std::tolower` 无法处理 UTF-8。`Ui.FindPanelByStringId` 同样比较 UTF-8 形式的 id，与 `Ui.GetText` / `Ui.GetStringId` 返回的形式相同。

`FormatStat` 始终返回英文。`FormatStatLocalized` 以你选择的游戏语言返回同样的文本，这样插件就能与玩家在游戏中看到的内容对应：

```cpp
// "Korean", "Russian", "Simplified Chinese", ... 或 "ko", "ru", "zh-CN", ...
bool pending = false;
std::string ko = ctx()->Inventory.FormatStatLocalized(m.StatKey, m.Value0, m.Value1, "Korean", &pending);
if (pending) {
    // 宿主仍在加载该语言：请在之后的帧中再次请求，不要缓存空结果。
} else if (ko.empty()) {
    // 没有文本：语言或属性未知、宿主的 .csd 描述集加载失败，或宿主早于 347。
}
```

语言：`English`、`French`、`German`、`Portuguese`、`Russian`、`Thai`、`Traditional Chinese`、`Simplified Chinese`、`Spanish`、`Korean`、`Japanese`（不区分大小写），或短代码 `en`、`fr`、`de`、`pt`/`pt-BR`、`ru`、`th`、`zh-TW`、`zh-CN`、`es`、`ko`、`ja`。`nullptr`、`""` 和 `"English"` 返回 `FormatStat` 的文本。宿主的 `.csd` 描述集加载完成后，对某种语言的首次请求会在后台解析该语言，耗时远低于一秒；在此之前，调用返回空字符串并设置 `pending`。宿主从它已经下载的 `.csd` 文件中取文本，这些文件包含所有语言，因此不会额外下载任何内容。游戏从未翻译过的属性保留英文文本，与游戏内一致；无法读取其 `stat_descriptions.csd` 的宿主对所有属性都返回英文。宿主不会检测客户端的语言：请传入你需要的语言。例如，一个已经能识别 Highlight Items 标签的插件知道客户端使用哪种语言。

---

## 8. 背包

`ctx()->Inventory.Scan(inventoryId)` 触发宿主侧的重新扫描。使用 `-1` 扫描所有背包。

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

每个 `Inventory` 同时暴露一个 `Grid` 结构体，描述该背包在屏幕上的绘制位置：

```cpp
if (inv.Grid.Valid) {
    float originX = inv.Grid.GridScreenX;
    float originY = inv.Grid.GridScreenY;
    float cell    = inv.Grid.CellSize;
    // Slot (x, y) screen-space top-left = (originX + x*cell, originY + y*cell)
}
```

按 ID 获取单个背包（返回的结构体中 `Items` 已经填充好）：

```cpp
PluginSDK::Inventory backpack = ctx()->Inventory.Get(/*inventoryId=*/1);   // 1 = MainInventory1, the 12x5 backpack
```

如果只想要物品列表而不需要包装结构体：

```cpp
std::vector<PluginSDK::InventoryItem> items = ctx()->Inventory.GetItems(1);
```

常用 id：`1` 为主背包（`MainInventory1`，12x5），`12` 为药剂腰带，`13` 为光标上的物品（`Cursor1`），`10002` 为当前打开的公会仓库标签页（保留 id `PSDK_INVENTORY_ID_GUILD_STASH`）。自己的仓库标签页在其面板可见时会以额外的 id 出现。列表仅在 `Scan` 之后刷新：请在一到两帧（≥ 60 ms）之后读取，并预期在宿主持有自动化锁期间（`ctx()->Game.IsHostAutomationActive()`，§6）插件扫描会被跳过。

### 物品词缀：两套 API，两种范围

`ComponentsService::ReadMods(addr)` 仅返回汇总标志（`IsCorrupted`、`IsRelic`、`IsSplit`、`IsMirrored`、`IsSynthesised`、`IsIdentified`、`Rarity`、`ItemLevel`、`RequiredLevel`、`CraftedModCount`），**不**包含按类别的词缀列表。

要获取完整信息（汇总 + 词缀列表），请使用 `InventoryService::ReadItemMods(entityAddr)`：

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

其他按实体的直接读取（当你已经持有物品地址时，比重新扫描更省）：

```cpp
int          rarity = ctx()->Inventory.ReadItemRarity(item.Address);
int          stack  = ctx()->Inventory.ReadItemStackCount(item.Address);
std::string  base   = ctx()->Inventory.ReadItemBaseTypeName(item.Address);
std::string  uniq   = ctx()->Inventory.ReadItemUniqueName(item.Address);
std::string  path   = ctx()->Inventory.ReadItemPath(item.Address);
```

**通过背包 API 读取地面物品。** 以上所有七个 `Inventory.ReadItem*` 读取（以及 `ReadItemMods`）同时接受背包物品地址和 WorldItem 容器地址。容器地址在读取前会自动解析为内部物品，因此同一份插件代码路径既适用于背包中的物品也适用于地面上的物品：

```cpp
// `addr` may be either an inventory item address or a WorldItem container.
PluginSDK::ItemMods im = ctx()->Inventory.ReadItemMods(addr);
int          rarity   = ctx()->Inventory.ReadItemRarity(addr);
std::string  baseName = ctx()->Inventory.ReadItemBaseTypeName(addr);
```

如果您需要直接获取内部物品的组件地址（例如调用 `ctx()->Components.ReadStack(...)` 或遍历插槽），请改用第 7 节中的 `Entities.GetWorldItemInner`。

---

## 9. UI 树

游戏的 UI 树以 `uintptr_t` 元素地址的形式暴露。从一个根节点开始，遍历子节点，读取元素字段。

通过 `StringId` 查找已知面板的简洁方式：

```cpp
uintptr_t gameUiRoot = ctx()->Ui.GetGameUiRoot();
uintptr_t invPanel   = ctx()->Ui.FindPanelByStringId(gameUiRoot, "Inventory");
if (invPanel && ctx()->Ui.IsVisible(invPanel)) {
    // panel is on-screen
}
```

不知道 StringId 时的手动树遍历：

```cpp
uintptr_t root = ctx()->Ui.GetUiRoot();
PluginSDK::UiElement e = ctx()->Ui.Read(root);
ctx()->Log.Info(("children=" + std::to_string(e.ChildCount)).c_str());

for (uintptr_t child : ctx()->Ui.GetChildren(root)) {
    std::string sid = ctx()->Ui.GetStringId(child);
    if (sid == "InventoriesPanel") { /* found it */ }
}

// Or use a known index path:
int path[] = { 5, 1, 2, 0 };
uintptr_t logInButton = ctx()->Ui.FollowPath(root, path, 4);

// Compute screen-space rect (post-scale, post-transform):
float x, y, w, h;
if (ctx()->Ui.ComputeScreenRect(invPanel, x, y, w, h)) {
    // draw an overlay box at (x,y,w,h)
}

// Get displayed text:
std::string label = ctx()->Ui.GetText(child);

int cull = ctx()->Ui.GetCullValue();  // host's UI cull threshold
```

在 0.5.x 客户端上，`GetStringId` 和 `GetText` 读取同一个字段：元素显示的文本，以客户端语言的 UTF-8 表示（英文客户端上为 `Highlight Items`，韩文客户端上为 `아이템 강조하기`）。它不是与语言无关的标识符，因此你用来匹配的 id 必须对每种客户端语言都已知：请改为匹配元素的控件名（见下文），或按结构查找元素。

> **0.5.x 说明。** `Ui.GetStringId()` 会跟随游戏补丁更新，返回元素显示的文本，与 `GetText()` 是同一个字符串。（对于试炼 HUD 的字段叶子节点渲染其数值的那个*数字型* StringId——它与 `GetText()` 是不同的字段——`SekhemaHelper` 通过 `ctx()->Sekhema.GetUiStringId()` 读取。）

### 控件名与搜索（`GetControlName`、`FindElements`）

许多 UI 元素还带有一个**控件名**：引擎内部对该元素的命名（`death_screen`、`respawn_button`、`NPCBuyWindow`），在所有客户端语言中都相同。按钮通常有控件名但没有文本；其子标签有文本但没有控件名。没有控件名的元素返回 `""`。

```cpp
std::string name = ctx()->Ui.GetControlName(element);   // "" when the element has none
```

`FindElements` 在某个根节点之下按广度优先（由浅到深）搜索以下元素：控件名等于给定文本的（`UiMatchKind::ControlName`）、控件名以该文本开头的（`UiMatchKind::ControlNamePrefix`），或本地化文本等于该文本的（`UiMatchKind::StringId`）：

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

宿主为每次调用设置上限：`maxDepth` 被限制为 32，最多读取 4000 个元素，每个元素最多查看 2048 个子元素。`IsVisible()` 只检查元素自身的标志；`FindElements(..., visibleOnly = true)` 会检查整条祖先链。请从你所知的最小根节点（一个你已经找到过的面板）开始搜索，并且不要每帧都搜索：搜索整棵树的代价是每个元素一次内存读取。控件名需要在运行中的游戏里实际获取（对每个元素调用 `GetControlName` 做一次 UI 转储）；名称等于游戏 `.ui` 文件中的元素 id 是一个不错的初步猜测，但不是规则。在早于 desktop 365 的宿主上，`HasControlNames()` / `HasFindElements()` 为 false，两个调用都返回空结果。

---

## 10. 渲染与投影

三个投影辅助函数，两个坐标系统。

**透视（3D 世界 → 屏幕）** —— 与游戏在世界中绘制物体所用的投影一致。适合名牌、调试标记、目标指示器：

```cpp
float sx, sy;
if (ctx()->Render.WorldToScreen(e.WorldX, e.WorldY, e.WorldZ, sx, sy)) {
    ImGui::GetBackgroundDrawList()->AddCircleFilled({sx, sy}, 4.f, IM_COL32(255,0,0,255));
}
```

**等距投影（网格 → 小地图）** —— 用于绘制在大地图或小地图上的雷达式叠加层。这些投影会遵循当前可见地图的缩放、平移和旋转：

```cpp
if (!snap.LargeMap.IsVisible) return;
for (const auto& e : snap.Entities) {
    float sx, sy;
    if (ctx()->Render.GridToLargeMap(e.GridPositionX, e.GridPositionY, e.TerrainHeight, sx, sy)) {
        ImGui::GetBackgroundDrawList()->AddCircleFilled({sx, sy}, 4.f, color);
    }
}
// Mirror: ctx()->Render.GridToMiniMap(gx, gy, worldZ, sx, sy)
```

对于批量计算（避免按实体调用函数），一次性取得变换矩阵后内联投影：

```cpp
PluginSDK::MapTransform t = ctx()->Render.GetLargeMapTransform();
if (t.IsVisible) {
    // dx = gx - t.PlayerGridX; dy = gy - t.PlayerGridY;
    // sx = t.CenterX + (dx - dy) * t.ScaleX;
    // sy = t.CenterY + (worldZ * worldToGrid - (dx + dy)) * t.ScaleY;
}
// And ctx()->Render.GetMiniMapTransform() for the minimap.
```

参阅 `Plugins/Radar/src/Radar.cpp` 获取完全基于这些调用构建的雷达可运行示例。

---

## 11. 地形与可行走网格

可行走网格是每格 4 bit 的位图，标记玩家可踏入的地形单元。宿主在每次区域切换时更新它；插件接收一个稳定的句柄，该句柄会一直存在直到插件释放它（通过 RAII）。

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

`Width()` 以格为单位计数，每字节两格，因此一行为 `Width() / 2` 字节。`HeightGridHandle` 具有相同的形状，但每格保存一个 `float`（`Data()` 是 `const float*`，并提供 `ElementCount()` 与 `SizeBytes()`）。

**不要订阅 `OnAreaChange` 来刷新句柄。** 事件在宿主工作线程检测到区域变化时触发，但新的可行走网格可能还未被解析——你会持有过期指针一两帧。正确做法是在 `DrawUI` 中按帧轮询：

```cpp
auto current = ctx()->Terrain.GetWalkableGrid();
if (current.Data() != m_walkable.Data()) {
    m_walkable = std::move(current);   // swap when the host re-parses
}
```

这非常廉价（一次 ABI 调用 + 一次指针比较）。参阅 `Plugins/Radar/src/Radar.cpp` 获取生产版本。

其他地形访问器：

```cpp
bool  ok        = ctx()->Terrain.IsWalkable(gx, gy);
float worldZ    = ctx()->Terrain.GetTerrainHeight(gx, gy);
float worldToG  = ctx()->Terrain.GetWorldToGridConvertor();

ctx()->Terrain.EnumerateTgtLocations([](const PluginSDK::TgtLocation& loc) {
    // loc.Path, loc.TileX, loc.TileY, loc.X, loc.Y
    return true;  // continue
});
```

### 生成的房间（`GetAreaRooms`）

区域由房间（`.arm` 文件）拼装而成。`GetAreaRooms()` 列出当前区域中已命名的房间，并附带每个房间的边界和中心：这与宿主内置雷达用来匹配其房间目标（`Resources/radar/room_targets.json` 中的 `RoomPattern`）的列表相同。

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

- 网格单元是 `IsWalkable`、可行走网格以及实体网格位置所使用的单位。
- `GridX` / `GridY` 是雷达房间目标的起点。雷达在绘制路径之前会把它吸附到一个可行走的单元上；中心本身可能不可行走，因此在向它寻路之前，请以同样的方式进行吸附。
- `IsWalkable(gx, gy)` 在具有 `GetAreaRooms` 的宿主上（`Supported == true`）能正确读取打包的可行走网格。旧版宿主在这里读取的是错误的字节；如果必须支持它们，请按上文所示解码 `GetWalkableGrid()`。
- `Matches(pattern)` 应用雷达的 `RoomPattern` 规则：必须匹配整个名称，忽略 ASCII 大小写，`*` 匹配任意长度的字符序列，没有其他通配符。`"*Ritual*"` 匹配 `.../Rooms/Ritual_02.arm`；`"Ritual_02.arm"` 则不匹配。空模式不匹配任何内容。
- 不在游戏中、加载期间以及宿主仍在读取新区域时，`Ready == false`：此区域的房间尚不可知。不要复用上一个区域的列表；请在之后的帧中再次请求。已就绪的列表也可能为空。在旧版宿主上 `Supported == false`。
- 没有资源路径的房间不会被列出。并非每种联盟机制在每张地图上都是独立的房间。

`GetAreaRooms()` 会复制每个房间（40 个房间的典型区域约 2 µs，200 个房间约 10 µs）。若只想在列表变化时复制，请保留上一次的结果，并将其 `Revision` 与 `GetAreaRoomsRevision()` 进行比较。非零修订号对应一个已发布的列表，在程序运行期间绝不会再用于另一个列表；只要列表尚未就绪，修订号就为 0。

```cpp
// PluginSDK::AreaRooms m_rooms;  (a plugin member)
if (!m_rooms.Supported || ctx()->Terrain.GetAreaRoomsRevision() != m_rooms.Revision)
    m_rooms = ctx()->Terrain.GetAreaRooms();   // Ready, Revision, Rooms
```

---

## 12. 事件

订阅宿主发出的事件。每次 `Subscribe` 返回一个 `Token`，之后可以传给 `Unsubscribe`。`EventsService` 的析构函数（在插件禁用或卸载时触发）会自动释放所有未结清的订阅——因此你严格来说**不必**手动取消订阅，但这样做更礼貌。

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

四种事件类型为 `AreaChange`、`Frame`、`GameAttached`、`GameDetached`。如果你更愿意构建一张分发表，也可以使用通用的 `Subscribe(EventKind, callback)`。

需要 `const_cast` 是因为 `Events` 会改变其内部 token 映射。基类返回 `const Context*` 是为了防止意外修改其他服务。

### 分组管理订阅

如果你的插件拥有多个订阅，`ExamplePlugin` 模式是保持启用/禁用对称的一种简洁方式——将 token 和计数器打包成单个状态结构体，然后将所有操作集中到一对 `SubscribeAll/UnsubscribeAll` 中：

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

完整模式参阅 `Plugins/ExamplePlugin/examples/ExampleEvents.h`。

---

## 13. OverlayService — 输入捕获、Useless 实体与扩展实体扫描

`ctx()->Overlay` 公开三个逐插件的请求，用于改变整个宿主的行为。宿主以你的 `this` 指针为键存储每个插件的状态，并将其与宿主自身内置标志（主菜单可见性、AutoCraft 锁定、宿主内置的地图实体拾取器，以及所有其他插件的请求）进行 OR 聚合。这些标志在插件禁用/卸载时自动清除——崩溃或有缺陷的插件无法永久将叠加层卡在异常状态。

### SetIncludeSleepingEntities

默认情况下，`EntitiesService.Enumerate` 和 `Snapshot.Entities` 会隐藏具有 `EntityState::Useless` 状态的实体（宿主的"休眠"过滤器，用于丢弃远处的休眠怪物/NPC/箱子）。这可以将每帧快照的开销控制在合理范围内——通常一个区域内有数百个插件不关心的 Useless 实体。

对于需要完整实体池的地图拾取 UI 和调试查看器（以便用户能够点击尚未激活的实体），可以关闭此过滤器：

```cpp
ctx()->Overlay.SetIncludeSleepingEntities(true);
// 此时 ctx()->Entities.Enumerate 也能看到 Useless 实体（死亡的怪物、
// 已打开的箱子等）。它并不会让宿主读取远处的实体：
// 那是下文的 SetEntityScanFlags(EntityScan::IncludeSleeping)。
```

尽管名字如此，此请求只会重新纳入处于 `EntityState::Useless` 状态的实体，并不会扩大宿主读取的范围。**开销：** 启用期间每帧快照 CPU 约增加 5–15%。除非有需要，请保持关闭。

### SetEntityScanFlags

默认情况下，宿主的实体列表包含游戏清醒实体表（awake map，大致是玩家周围的网络气泡）中的实体，不含装饰 id（`>= 0x40000000`）。只要有任一插件请求，`SetEntityScanFlags` 就会为所有插件扩大宿主读取的范围（desktop 365+；在旧版宿主上 `HasEntityScanFlags()` 为 false，调用无效果）：

```cpp
using PluginSDK::EntityScan;
ctx()->Overlay.SetEntityScanFlags(EntityScan::IncludeSleeping);  // + sleeping map, decoration ids
ctx()->Overlay.SetEntityScanFlags(EntityScan::StashObjects);     // keep the stash-object list (§6); implies IncludeSleeping
ctx()->Overlay.SetEntityScanFlags(0);                            // drop the request
```

- `IncludeSleeping`：实体列表还会包含游戏的休眠实体表（`Entity::IsSleeping == true`）以及清醒实体表中的装饰 id。Useless 实体仍需要 `SetIncludeSleepingEntities(true)`。
- `StashObjects`：`GameService::EnumerateStashObjects` 会给出结果（否则返回 `std::nullopt`）。
- 未知位会被忽略。每次调用都会替换该插件之前的标志。

**开销：** 在密集区域，读取休眠实体表是宿主实体遍历中最昂贵的部分，并且每个插件的快照都会随之变大。只在需要时持有这些标志（例如在城镇和藏身处使用 `StashObjects`），并用 `SetEntityScanFlags(0)` 撤销。

### SetWantsOverlayInput

叠加层窗口默认是**穿透点击**（`WS_EX_TRANSPARENT`）的：所有鼠标点击都直接传递给下方的游戏。对于只读叠加层（雷达、血量条、DPS 显示）来说这是正确的默认行为——玩家可以正常操作游戏，感觉不到叠加层的存在。

一旦你的插件需要用户**在叠加层内点击某处**——确认弹窗、在地图上选择实体、拖动标记——默认行为就会出问题。`SetWantsOverlayInput(true)` 请求宿主开始拦截光标所在 ImGui 窗口上的鼠标点击：

```cpp
ctx()->Overlay.SetWantsOverlayInput(true);
// ...
// 完成后（用户已选择、关闭弹窗或按下 Escape）：
ctx()->Overlay.SetWantsOverlayInput(false);
```

宿主每帧逻辑**仅**在光标位于可见 ImGui 窗口上时才拦截点击——其他位置仍保持穿透，玩家依然可以在你的弹窗周围移动/攻击/拾取。

**作用范围（重要）：**

- **鼠标按键（LMB/RMB）：** 是——受此标志控制。
- **鼠标位置 / 悬停：** 始终有效，与此标志无关。悬停提示无需该标志。
- **键盘：** 始终通过宿主的 WindowProc 传达给插件，与此标志无关。`ImGui::IsKeyPressed(ImGuiKey_Escape)` 在任何情况下均可工作。

### 背景绘制列表注意事项——地图拾取插件请务必阅读

如果你通过 `ImGui::GetBackgroundDrawList()` 绘制可点击标记（雷达/大地图叠加层的常见做法），背景绘制列表没有 ImGui 窗口作为支撑。宿主的命中测试遍历 `ctx->Windows`，在光标下方找不到任何内容，从而重新启用穿透——你的标记可见但无法被点击。

解决方案：打开一个覆盖拾取区域的真实 ImGui 窗口，并在其中放置一个 `ImGui::InvisibleButton`。窗口是宿主命中测试的目标；InvisibleButton 为你提供用于检测点击的 `ImGui::IsItemClicked()`。示意代码：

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

// 通过 ImGui::GetForegroundDrawList()（或 GetWindowDrawList()）绘制标记：
ImDrawList* dl = ImGui::GetForegroundDrawList();
ctx()->Terrain.EnumerateTgtLocations([&](const auto& tgt) {
    float sx, sy;
    if (ctx()->Render.GridToLargeMap(tgt.X, tgt.Y, 0.f, sx, sy)) {
        ImVec2 mp = ImGui::GetMousePos();
        bool hovered = std::hypot(mp.x - sx, mp.y - sy) < 12.f;
        dl->AddCircleFilled({sx, sy}, 8.f, hovered ? 0xFF00FFFF : 0xFFFFFF00);
        if (clickedThisFrame && hovered) {
            // 用户选中了此 POI
        }
    }
    return true;
});
ImGui::End();
```

仅覆盖拾取区域的较小窗口同样有效——宿主不关心窗口大小，只要光标下方有窗口即可。

### 完整示例——从地图添加 POI

```cpp
class RadarPlugin : public PluginSDK::Plugin {
    bool m_pickerMode = false;

    void DrawUI() override {
        if (!ctx()->Game.IsInGame()) return;
        ImGui::SetCurrentContext((ImGuiContext*)ctx()->ImGuiContext);

        // 快捷键切换。键盘无论捕获状态如何都会传达给插件，
        // 因此即使叠加层是穿透状态，此处也能正常工作。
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
        // ... 拾取 UI（有关 ImGui::Begin + InvisibleButton 模式，
        //     请参阅上方"背景绘制列表注意事项"）
    }

    void OnDisable() override {
        // 双保险。宿主在禁用时也会清除标志，但显式清理可确保状态一致，
        // 即便在 OnDisable 与 PluginManager 内务处理之间有同步帧触发。
        ctx()->Overlay.SetIncludeSleepingEntities(false);
        ctx()->Overlay.SetWantsOverlayInput     (false);
    }
};
```

### 信息窗口：`PluginSDK::InfoWindow`（`PluginInfoWindow.h`）

显示信息的窗口（计数器、列表、计时器）请通过 `PluginSDK::InfoWindow` 绘制，而不是 `ImGui::Begin`（desktop 366+）。宿主会为它加上与宿主自身窗口相同的齿轮按钮：**锁定窗口**、**游戏覆盖层模式**（关闭后窗口离开游戏，可放在用户屏幕上的任意位置）、**重置位置**和**关闭**。宿主会在自己的文件中分别记住窗口在游戏内和游戏外的位置与大小，以及是否折叠，以你的插件 id 和窗口 id 为键，因此你的插件无需为它保存任何位置。使用它的插件需要 desktop 366（`tools/plugin_publish/plugins.json` 中的 `min_host_version` 366）。

```cpp
#include "../../POEFixer/plugin_sdk/PluginInfoWindow.h"

void DrawUI() override {
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
    if (!m_showList) return;
    PluginSDK::InfoWindowOptions o;
    o.id = "list";                            // 保持稳定：由 [A-Za-z0-9_.-] 组成的 1-48 个字符
    o.title = "Skill DPS";                    // 无标题栏窗口（ImGuiWindowFlags_NoTitleBar）时为 nullptr
    o.flags = ImGuiWindowFlags_AlwaysAutoResize;
    o.defaultPos = ImVec2(40, 200);
    o.legacyPos = ImVec2(m_oldX, m_oldY);     // 你之前保存的位置：仅一次性写入宿主的存储
    ImGui::SetNextWindowBgAlpha(0.8f);        // 窗口级样式放在窗口之前……
    {
        PluginSDK::InfoWindow window(ctx()->Overlay, o, &m_showList);   // 关闭按钮会清除 m_showList
        if (window) ImGui::Text("...");
    }                                         // ……窗口到此结束：此处之后再 pop 样式
    if (!m_showList) SaveSettings();
}
```

规则：

- 只在 `DrawUI` 中调用。窗口已关闭、已折叠或本帧不显示时，它不会绘制任何内容。
- 切勿对它调用 `SetNextWindowPos` 或 `SetNextWindowCollapsed`；`SetNextWindowSize` 只用于 `AlwaysAutoResize` / `NoResize` 窗口：其余均由宿主管理。
- 窗口级样式（`PushStyleVar`、`PushStyleColor`、`SetNextWindowBgAlpha`、`SetNextWindowSizeConstraints`）要在窗口之前压入，并在窗口结束之后弹出，不要夹在两者之间。在游戏之外，窗口绘制在另一个 ImGui 上下文中：窗口打开期间，宿主会把你的插件绑定到该上下文（`ctx()->ImGuiContext` 随之改变），结束时再绑定回来。
- 在窗口内只往窗口本身绘制（不要用 `GetForegroundDrawList()`），并且只有在 `window.Detached()` 为 false 时，才把 `ImGui::GetIO().MousePos` 与游戏屏幕上的位置比较。
- 保留你在游戏内使用的鼠标穿透标志（`NoInputs`，或设置关闭时的 `NoMove`）：宿主只在窗口处于游戏之外时才解除它们。
- 在早于 366 的宿主上，同样的代码会在 `legacyPos` / `defaultPos` 处绘制一个普通的 ImGui 窗口，没有齿轮按钮。

### 生命周期与聚合

- 所有请求都是**幂等的**——连续调用 `Set(true)` 两次，第二次是空操作，计数器不会重复递增。
- 所有请求都与宿主自身状态及所有其他插件的请求进行 **OR 聚合**。多个插件同时处于拾取模式可以正常共存。
- 宿主在插件被禁用时（通过 Plugins 选项卡、崩溃禁用或关闭）会**自动清除**该插件的所有标志。帧中途崩溃不会永久将叠加层卡在捕获模式——但行为良好的插件仍应配对开/关调用，以在期间保持其他插件和游戏的响应性。
- **延迟：** Set 调用会同步更新标志，但实际行为变化将在下一个宿主帧（叠加层输入）或下一个 GameClient 工作线程节拍（实体过滤、实体扫描、仓库对象列表）时生效。亚帧级别，不可感知。
- 所有方法均可**从任意线程安全调用**。

### 手柄输出（`ctx()->Gamepad`）

插件可以在游戏自己的手柄上按下按钮（desktop 366+），方式与宿主的 AutoPot 和 Hotkeys 相同。宿主把这次按键叠加到玩家在游戏所选手柄（XInput）上的按键之上。它不安装任何虚拟手柄或驱动；只有当游戏处于手柄模式且游戏自己的窗口位于前台时，按键才会到达游戏。

```cpp
void OnEnable(bool) override {
    if (ctx()->Gamepad.IsSupported()) ctx()->Gamepad.RequestOutput(true);   // 在该功能开启期间
}

// 在你自己的工作线程上调用，切勿在 DrawUI 中调用：Pulse 可能阻塞几百毫秒。
void Press() {
    if (ctx()->Game.IsHostAutomationActive()) return;
    if (!ctx()->Gamepad.GetState().Ready()) return;   // 例如 KeyboardMode，或 NotInFront：焦点在另一个窗口上
    switch (ctx()->Gamepad.Pulse(PluginSDK::GamepadButton::X, 120)) {
    case PluginSDK::GamepadPulseResult::Admitted: break;   // 正在送往游戏
    case PluginSDK::GamepadPulseResult::Refused:  break;   // 现在不行，没有按下任何按钮：稍后再试
    default: break;                                        // NotRequested、HostAutomation、NotEnabled……
    }
}

void OnDisable() override {
    ctx()->Gamepad.Cancel();                 // 松开仍按住的所有按钮
    ctx()->Gamepad.RequestOutput(false);
}
```

规则：

- **先请求。** 在负责按键的功能开启期间调用 `RequestOutput(true)`，而不是在每次按键前后调用：只有当有一方请求时（你的插件、AutoPot 或 Hotkeys），宿主才会附加到游戏的手柄，并在最后一个请求停止时分离。没有请求时，`Pulse` 返回 `NotRequested`。`RequestOutput(false)` 会撤回请求，并松开你的插件仍按住的按钮。插件被禁用、卸载或崩溃时，宿主会丢弃你的请求。第一次请求会为你的插件分配 16 个输出槽位中的一个，该槽位在插件被禁用或卸载之前一直归你的插件所有，撤回请求后也是如此；没有空闲槽位时，`RequestOutput(true)` 返回 `false`（请稍后重试）。
- **按键会自行结束。** `Pulse(button, holdMs, holdLeftTrigger)` 按住按钮 `holdMs`（100–9950 ms），然后松开。`holdLeftTrigger` 在同样的时间内按住 LT（LT + 按钮组合）。`Cancel()` 会松开你的插件的按键仍按住的所有按钮，且绝不会松开其他插件或宿主的按键。
- **重复间隔。** 同一个按钮被接纳后，要经过它的按住时间再加约 100 ms 才能再次按下，因此一个按钮最多每 200 ms 重复一次。在 `GetState().Status` 为 `Ready` 时，过早的按键会返回 `Refused`。这些间隔只属于你的插件。
- **按住的按钮会合并。** 你的插件按住的按钮会与玩家、AutoPot、Hotkeys 或其他插件按下的同一按钮合并：在它被按住期间，他们对该按钮的按键不会在游戏中产生新的按键。只在游戏需要的时间内按住按钮。
- **`Refused` 可以安全重试**：没有按下任何按钮。`Admitted` 表示按键已交给游戏，而不是游戏已经读取了它。
- **宿主自动化期间不可用。** 宿主的自动化驱动游戏输入期间（`ctx()->Game.IsHostAutomationActive()`），`Pulse` 返回 `HostAutomation`，并且在它开始时你的插件仍按住的按键会被松开。
- **线程。** 所有调用都是线程安全的。请从你自己的工作线程调用 `Pulse` 和 `Cancel`，切勿从 `DrawUI` 调用。
- **游戏的输入模式。** 游戏显示手柄界面时 `GetState().ControllerUi` 为 `1`，显示鼠标和键盘界面时为 `0`，不在游戏中时为 `-1`。在鼠标和键盘模式下，状态为 `KeyboardMode`，按键会被拒绝：这时请发送你自己的按键和点击。
- **状态值**：`Idle`（没有任何一方请求输出）、`WaitingForGame`、`NoController`（游戏没有选择手柄）、`KeyboardMode`、`Ready`（按键现在可以到达游戏）、`NotInFront`（焦点在另一个窗口上，包括 POEFixer 自己的菜单窗口：按键会被拒绝）、`UnsupportedBuild`、`Busy`（另一个 POEFixer 占用了游戏的手柄输出）、`Error`（会自行恢复）、`UnsupportedController`（所选手柄不是 XInput）、`ForeignHook`（另一个工具在修改手柄输入）、`IncompatibleBridge`（请重启游戏）、`Unsupported`（早于 366 的宿主）。`Ready` 或 `NotInFront` 时 `GetState().Port` 是游戏读取的 XInput 用户索引，否则为 `-1`。`ctx()->Game.IsForeground()` 也会把 POEFixer 自己的窗口算作游戏；对于手柄按键，请以 `GetState().Ready()` 为准。
- **按钮**：`A`、`B`、`X`、`Y`、`Start`、`Back`、`DPadUp`、`DPadDown`、`DPadLeft`、`DPadRight`、`LB`、`RB`、`LS`、`RS`（摇杆按下）、`LT`、`RT`（扳机，完全按下）。Guide 按钮无法发送，摇杆也永远不会被移动。
- 在早于 366 的宿主上，`IsSupported()` 为 false，`RequestOutput` 返回 false，`Pulse` 返回 `Unsupported`，`GetState().Status` 为 `Unsupported`。发送按键的插件需要 `min_host_version` 366（`tools/plugin_publish/plugins.json`）。

---

## 14. Prices — 宿主加载的物品价格

宿主在每次会话中**从 [poe2scout](https://poe2scout.com) 后台线程加载一次**市场价格，并通过 `ctx()->Prices` 向所有插件公开。插件**不需要**自行获取价格——内置雷达、宿主叠加层和所有插件共享同一个价格数据库，因此该 API 只被调用一次，而非每个消费者各调用一次。

- 价格**联赛**由用户在**配置 → 设置**中选择（默认为 *Runes of Aldur*），并持久化在宿主端。插件始终读取用户选择的联赛，不能自行指定。
- 加载是**触发一次，按类别回退**的（失败后依次在 1 → 5 → 10 → 20 → 30 → 60 分钟后重试，然后放弃，直到应用重启）。**没有定期刷新**——价格在整个会话期间保持稳定。
- 所有价格均以**混沌石计价**。如果需要以其他单位显示，可通过 `GetRates()` 获取神圣石/崇高石的换算率。

### 查询价格

```cpp
PluginSDK::PriceResult p = ctx()->Prices.LookupPrice("Divine Orb");
if (p.found) {
    ctx()->Log.Info(("Divine Orb = " + std::to_string(p.chaos) + "c").c_str());
    // p.category — 匹配到的 poe2scout 分类（currency、fragments、runes……
    // 或某个传奇物品分类）。适合用于区分货币与传奇物品的逻辑分支。
}
```

`LookupPrice` 接受物品的**显示名称**（货币名称、传奇名称或基础类型），在所有已加载分类中进行模糊宿主端匹配。未匹配时返回 `found == false`，所有价格字段均为零。

| `PriceResult` 字段 | 类型 | 含义 |
|---|---|---|
| `found`    | `bool`        | 是否匹配到价格 |
| `chaos`    | `float`       | 以混沌石计的价格（规范单位） |
| `divine`   | `float`       | 以神圣石计的同等价格 |
| `exalt`    | `float`       | 以崇高石计的同等价格 |
| `category` | `std::string` | 匹配到的 poe2scout 分类（currency / fragments / runes / … / 某个传奇分类） |

### 汇率与加载状态

```cpp
PluginSDK::PriceRates  r = ctx()->Prices.GetRates();   // divineInChaos, exaltedInChaos
PluginSDK::PriceStatus s = ctx()->Prices.GetStatus();
if (!s.loaded) {
    // 尚未就绪（仍在加载，或所有分类均失败）。
    // s.catsOk / s.catsPending / s.catsFailed 显示加载器的进度。
}
```

`GetStatus().loaded` 是显示价格前应检查的门控条件——仅当换算率及至少第一个分类都已到达时，才会翻转为 true。在此之前，应渲染"正在加载价格…"状态而非零值。

---

## 15. Runeshape 设备

`ctx()->Runeshape` 公开宿主在当前区域解析到的 **Expedition2Encounter**（"Runeshape"）设备，以及每个配方可获得的奖励。宿主负责完成设备链遍历和离线配方匹配，插件只需读取结果。这正是内置雷达奖励标签和 NinjaPricer 的 Runeshape 窗口的数据来源——第三方插件也可以渲染相同的数据。

```cpp
for (const PluginSDK::Runeshape& rs : ctx()->Runeshape.Runeshapes()) {
    // rs.color 为每个设备提供独特颜色（可用于分组/染色）。
    // rs.bestIndex 是价格最高奖励的索引（若无则为 -1）。
    for (const PluginSDK::RuneshapeReward& rw : ctx()->Runeshape.Rewards(rs.entityId)) {
        if (rw.priced)
            ctx()->Log.Info((rw.name + " x" + std::to_string(rw.count) +
                             " = " + std::to_string(rw.totalChaos) + "c").c_str());
        if (rw.propagatingCount > 0)   // 0.5.4：延续到下一个遗迹的符文
            ctx()->Log.Info(("  propagates: " + rw.propagatingRunes).c_str());
    }
}
```

| `Runeshape` 字段 | 类型 | 含义 |
|---|---|---|
| `entityId`    | `uint64_t`    | 设备实体 id——传给 `Rewards()` |
| `color`       | `uint32_t`    | 打包 RGBA，每个设备稳定不变（用于分组/染色） |
| `isUnique`    | `bool`        | 该设备提供稀有物品配方 |
| `holeCount`   | `int`         | 锚点上的符文孔数 |
| `anchorName`  | `std::string` | 锚点符文名称 |
| `rewardCount` | `int`         | 奖励槽数量 |
| `bestIndex`   | `int`         | `totalChaos` 最高奖励的索引，若无则为 `-1` |
| `propagatingSlots` | `std::vector<int>` | 符文孔槽索引列表，该槽中的符文会**传递**到下一个遗迹（0.5.4 延续机制）；通常为 1 个，偶尔为 2 个 |

| `RuneshapeReward` 字段 | 类型 | 含义 |
|---|---|---|
| `name`       | `std::string` | 奖励物品名称 |
| `count`      | `int`         | 奖励数量 |
| `unitChaos`  | `float`       | 单件混沌石价格（来自 Prices 服务） |
| `totalChaos` | `float`       | `unitChaos × count` |
| `priced`     | `bool`        | 已找到该奖励的价格 |
| `propagatingRunes`   | `std::string` | 此配方传递槽中的符文——完成配方后会延续的符文；例如 `"Power"` 或 `"Cold, Time"`；若配方未覆盖该槽则为空 |
| `propagatingCount`   | `int`         | 此奖励的传递符文数量 |
| `propagatingHasRare` | `bool`        | 任一传递符文为稀有（"紫色"/高价值） |

奖励价格来自同一个 `ctx()->Prices` 数据库，因此未定价的奖励（`priced == false`）通常只是意味着价格尚未加载，或该物品未在 poe2scout 上架。

**符文传递（0.5.4）。** 每个遗迹随机选择一个符文*槽*，使该槽中的符文**延续**到下一个遗迹（游戏内：Runeshape Combinations 列表中高亮显示的金冠标记）。`Runeshape::propagatingSlots` 是原始槽位列表；由于它是槽*位置*，传递的符文因配方而异，因此 `RuneshapeReward::propagatingRunes` 会为每个奖励单独解析。这正是 NinjaPricer 黄色槽位点和每奖励标记的数据来源。

---

## 16. Atlas 面板数据

`ctx()->Atlas` 公开实时的**终局 Atlas** 面板——地图节点、每个锚点的邻接关系、当前的 Rite 选择以及原始资格权重——这些都由宿主侧通过 GameLibrary 的 Atlas 偏移读取。这正是内置 Atlas 叠加层和参考插件 **ForetoldRewards** 的数据来源。一切都以 `GetPanel()` 为起点：`0` 表示 Atlas UI 尚未构建（不在游戏中 / 面板已关闭）。

```cpp
if (!ctx()->Atlas.GetPanel()) return;                     // atlas UI absent
for (const PluginSDK::AtlasNode& n : ctx()->Atlas.Nodes()) {
    // n.gridX / n.gridY are stable per map; n.marker / n.mapState carry UI state.
    std::string name = ctx()->Atlas.GetNodeName(n.uiAddress);  // resolve lazily
}
uint32_t seed = ctx()->Atlas.GetLineSeed();               // 0 = no Rite line
```

| 方法 | 返回值 | 用途 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Atlas 面板地址；`0` = 面板不存在 |
| `Nodes(detail)` | `std::vector<AtlasNode>` | 所有 Atlas 节点（`gridX/Y`、`uiAddress`、`marker`、`flags`、`biome`、`mapState`）；默认 `detail` 跳过名称——通过 `GetNodeName()` 解析 |
| `Connections()` | `std::vector<AtlasConnection>` | 每个锚点的邻接关系（`x/y` + 最多 5 个 `neighbors`）；依赖视口 |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `which=0` 为已揭示的 Rite 线路地图，`which=1` 为已选锚点（按选择顺序） |
| `GetLineSeed()` | `uint32_t` | Rite 奖励选择种子；`0` = 无 Rite 线路 / 面板不存在 |
| `Weights()` | `std::vector<AtlasWeight>` | 原始资格权重行（`key`、`value`） |
| `GetNodeName(uiAddress)` | `std::string` | 节点 `uiAddress` 对应的显示名称（未解析时为 `""`） |

按值传递的 `AtlasServiceAbi` 已冻结（其后已追加了另一个 HostAbi 成员），因此未来任何新的 Atlas 读取都必须以新的 HostAbi 尾部函数形式落地——绝不能作为新的 `AtlasServiceAbi` 成员。

---

## 17. Sekhema 试炼数据

`ctx()->Sekhema` 公开 **Trial of the Sekhemas** 的楼层地图数据——静态房间图、本次挑战的选择以及每个房间的内容 FK 行——外加试炼房间所需的 StateMachine 标志读取。图相关的调用需要显式传入试炼面板的 UI 地址：从 `GetPanel()`（宿主的直接子索引解析）开始，或使用低开销的 `ProbeFloor()` 预筛选自行运行 UI 树 BFS。这正是参考插件 **SekhemaHelper** 的数据来源。

```cpp
uintptr_t panel = ctx()->Sekhema.GetPanel();
if (!panel) return;                                       // not on a trial floor
PluginSDK::SekhemaFloor floor = ctx()->Sekhema.GetFloor(panel);
for (const PluginSDK::SekhemaRoom& r : ctx()->Sekhema.Rooms(panel)) {
    bool chosen = r.layer < (int)floor.choices.size() && floor.choices[r.layer] == r.index;
    // r.connections lists the room indices in the NEXT layer
}
```

| 方法 | 返回值 | 用途 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | 宿主解析出的试炼面板；`0` = 不存在 / 手柄模式 / 不在游戏中 |
| `ProbeFloor(uiAddress)` | `int` | `uiAddress` 处 FloorData 的层数，`0` = 不是试炼楼层（低开销的 BFS 预筛选） |
| `GetFloor(panel)` | `SekhemaFloor` | 楼层头部：`layerCount`、`roomCounts`、`choices`（每层已选索引，`0xFF`=无）、`counter` |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | 按 `(layer, index)` 顺序的静态房间图；每个房间的 `connections` 指向下一层 |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | 每个房间的内容 FK 行，解析为 `rowId` / `rowName`（按 `tablePath` 分派） |
| `GetRoomUsedFlag(sm)` | `int` | StateMachine 已用/已关闭标志：`1`=已用，`0`=激活中，`-1`=不可读 |
| `GetStateMachineValue(sm, i, out)` | `bool` | 单个 shared-state 值（每条 `define_shared_state` 记录 8 字节，按定义顺序） |
| `GetUiStringId(uiAddress)` | `std::string` | UI 元素的 `StringId`（UTF-8）——试炼 HUD 叶子节点渲染数值的那个数字字段（不是 `Ui.GetText`） |

---

## 18. 设置持久化

约定：`<plugin directory>/config/settings.json`。`Directory()` 返回插件文件夹的绝对 UTF-8 路径。

对于简单的设置，手写一个 JSON 序列化器即可，能保持 DLL 自包含。参阅 `Plugins/Radar/src/RadarSettings.h` 获取可运行示例。骨架代码：

```cpp
struct MySettings {
    bool  DrawEnabled = true;
    float Opacity     = 0.9f;

    void Save(const std::string& directory) const {
        std::filesystem::path p =
            std::filesystem::path(directory) / "config" / "settings.json";
        std::error_code ec;
        std::filesystem::create_directories(p.parent_path(), ec);
        std::ofstream out(p);
        if (!out.is_open()) return;
        out << "{\n";
        out << "  \"DrawEnabled\":" << (DrawEnabled ? "true" : "false") << ",\n";
        out << "  \"Opacity\":"     << Opacity << "\n";
        out << "}\n";
    }

    void Load(const std::string& directory) {
        std::filesystem::path p =
            std::filesystem::path(directory) / "config" / "settings.json";
        if (!std::filesystem::exists(p)) return;
        // ... parse ...
    }
};

// In your plugin:
void OnEnable(bool) override   { m_settings.Load(Directory()); }
void SaveSettings() override   { m_settings.Save(Directory()); }
```

对于结构化数据（嵌套对象、数组），可在插件文件夹中内嵌一个真正的 JSON 库。宿主不强制选择哪一个。

`SaveSettings` 会被定期调用（约每 5 秒），以及在禁用时调用；你不需要自己调用它。

---

## 19. 日志

```cpp
ctx()->Log.Debug("verbose detail");
ctx()->Log.Info ("normal status");
ctx()->Log.Warn ("something unexpected");
ctx()->Log.Error("operation failed");
ctx()->Log.Log  ("custom-level", "message");
```

所有四个等级都会路由到宿主的中央日志器。消息会出现在宿主的 Logs 选项卡以及磁盘日志文件中。请在调用前自行格式化；宿主不接受 printf 风格的可变参数。

在内部，便捷方法发出的字符串是 `"Debug"`、`"Info"`、`"Warning"` 和 `"Error"`（`Warn` 映射到 `"Warning"`）。宿主桥接层做大小写不敏感匹配，因此插件调用 `Log("warn", "msg")` 仍可正确路由——但便捷方法更清晰。

---

## 20. 内存（高级用法）

直接内存原语。**只要可能就优先使用高层服务**——它们了解偏移、能处理 ABI 变化，并且是 SEH 安全的。直接内存读取只在没有更高层调用能满足需求时才合适。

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

如果你发现自己频繁使用这些接口，请反问一下：你需要的数据是否本应属于更高层的服务。

---

## 21. 桥接层 / SEH 安全

宿主与插件之间的每一次跨 DLL 调用，在宿主侧都运行在 `__try / __except` 块中。一个行为异常的插件——解引用过期指针、除零、或在 SDK 调用内部以其他方式触发故障——会得到一条错误日志，但宿主进程**不**会崩溃，游戏继续运行，用户也可以继续使用其他插件。

但这并不意味着插件可以马虎。SEH 捕获的是症状而非根因。如果你的插件每一帧都触发故障，用户就会看到大量错误日志，并且你的数据实际上无法使用。请处理 SDK 调用的空返回，检查组件数据上的 `Valid` 标志，并且不要直接解引用 `uintptr_t` 地址——通过已经正确封装了 RPM 的 `ComponentsService` / `Ui` / `Memory` 调用来处理它们。

宿主能应付一个有 bug 的插件。但它无法应付一个挂起的插件 DLL——`DrawSettings` 耗时 100ms 就会阻塞整个 UI 线程。请保持每帧工作的开销低廉。

---

## 22. 常见陷阱

插件作者初次集成时容易踩到的若干问题。其中大多数已在上文中就地说明；此处汇总为一份清单。

1. **`OnAreaChange` 在可行走网格被重新解析之前就触发了。** 不要从事件中刷新 `WalkableGridHandle`——在 `DrawUI` 中按帧轮询，并在 `Data()` 变化时交换。（§11）
2. **`Entity::Zone` 对本地玩家始终为 `None`。** 这是相对于玩家的距离分类，因此玩家按定义就处于距离零。不要在玩家信息展示中显示它。
3. **`Components.ReadMods()` 只返回汇总标志——不包含词缀列表。** 要按类别获取词缀列表，请调用 `Inventory.ReadItemMods(entityAddr)`。（§8）
4. **掉落到地面上的物品可能缺少 `EntitySubtype`。** 如果你要过滤世界中的物品，更倾向使用 `EntityType == Item || EntityType == Chest`，而不是更窄的子类型检查。
5. **`Directory()` 返回绝对路径。** 不要自己在前面拼接 EXE 目录——你会得到 `EXEDIR\EXEDIR\Plugins\X`，配置写入会落到插件文件夹之外。
6. **`ctx()` 返回 `const Context*`。** 像 `EventsService::Subscribe` 这种会修改状态的方法需要 `const_cast`。这是有意为之——不需要修改的服务应该不可能被意外修改。
7. **`ImGui::SetCurrentContext` 是按 DLL 设置的。** 在每个进行绘制的入口（`OnEnable`、`DrawUI`、`DrawSettings`）都要调用它，因为插件 DLL 默认拥有自己独立的 ImGui 状态。 自 POEFixer 366 起，宿主还会在每次 `DrawUI` 和 `DrawSettings` 之前为你绑定上下文（即 `POEFIXER_PLUGIN_INFO` 生成的 `PluginSDK_BindImGui` 导出；请针对当前 SDK 重新构建以获得它）。启用 **菜单使用独立窗口** 后，`DrawUI`（游戏内叠加层）与 `DrawSettings`（菜单窗口）运行在**两个不同的 ImGui 上下文**中，每个宿主帧各执行一次：切勿比较两者之间的 `ImGui::GetFrameCount()` / `GetTime()` 值，也不要在两者之间保留 `ImGuiID` / 窗口指针；切勿在 `DrawSettings` 中把 `io.DisplaySize` 当作游戏尺寸使用——请使用 `ctx()->Game.GetScreenSize()`。在 366 之前构建的插件不会被重新绑定：启用 **菜单使用独立窗口** 后，游戏内叠加层运行期间不会调用其 `DrawUI`（其标签页会有提示），因此请针对当前 SDK 重新构建。
8. **便捷辅助函数每次调用都会重新读取组件。** `GetHealthPercent(addr)` 内部会执行一次全新的 `ReadLife(addr)`。如果你已经从之前的调用中持有 `Life` 结构体，请直接访问其字段。

---

## 23. 服务速查表

每个服务每个公共方法的一行摘要。完整的类型签名和使用说明请参阅上文的章节。

### GameService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `GetSnapshot()` | `Snapshot` | 完整的每帧视图，含 `Entities` |
| `GetSnapshot(entityType)` | `Snapshot` | 在转换前按 `EntityType` 筛选 `Entities`；快照的其他字段仍会填充 |
| `GetState()` | `GameState` | 枚举：`InGame`、`Login`、`Loading`、… |
| `IsAttached()` | `bool` | 是否已附加到游戏进程 |
| `IsInGame()` | `bool` | State == InGame |
| `IsForeground()` | `bool` | 游戏窗口或 POEFixer 叠加层窗口是否获得焦点 |
| `IsMenuVisible()` | `bool` | POEFixer 自己的菜单是否显示 |
| `IsOverlayMode()` | `bool` | 宿主是否处于叠加（点击穿透）模式 |
| `GetProcessId()` | `DWORD` | 游戏 PID |
| `GetGameWindow()` | `HWND` | 游戏窗口句柄 |
| `GetScreenSize()` | `ScreenSize` | `{Width, Height}` 浮点数 |
| `GetGold()` | `int` | 角色金币计数器（不在游戏中时为 `0`） |
| `GetAreaId()` | `std::string` | 当前区域的原始 WorldArea id（携带 Sekhemas 楼层编号） |
| `GetHiveblood(out)` | `bool` | Genesis 树（Hiveblood）资源 → `out`；旧版宿主 / 不在游戏中时为 `false` |
| `GetAreaMods()` | `std::vector<AreaMod>` | 当前地图区域信息面板的各行，`{statRowIndex, value, text, statId}`；按 `statId` 匹配（Stats.dat Id，旧版宿主上为空）；见§6 |
| `IsHostAutomationActive()` / `HasHostAutomationFlag()` | `bool` | 宿主持有自动化锁：暂停你自己的输入（desktop 365+）；见§6 |
| `EnumerateStashObjects()` / `HasStashObjects()` | `std::optional<std::vector<StashObject>>` | 区域内的仓库与公会仓库对象，rank 2 优先；需要 `EntityScan::StashObjects`；见§6 |
| `EnumerateStashTabs(domain)` / `HasStashTabs()` | `StashTabList` | 已打开的自己 / 公会仓库面板的标签页：名称、矩形、选中的标签页；见§6 |

### EntitiesService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `Enumerate(cb)` | — | 遍历每个附近实体（返回 `false` 停止） |
| `GetPlayer()` | `Entity` | 本地玩家实体 |
| `FindById(id)` | `std::optional<Entity>` | 按实体 ID 查找 |
| `GetWorldItemInner(addr)` | `std::optional<Entity>` | WorldItem 容器的内部物品实体（地面物品） |
| `Watch(id)` | — | 关注实体，使其组件保持可读 |
| `Unwatch(id)` | — | 释放关注 |
| `IsWatched(id)` | `bool` | 关注状态 |
| `GetWatchedComponents(id)` | `std::optional<ComponentAddresses>` | 读取已关注的组件 |

### ComponentsService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `ReadLife / ReadRender / ReadPositioned / ReadTargetable / ReadChest / ReadShrine / ReadStack / ReadCharges / ReadPlayer / ReadAnimated / ReadTransitionable / ReadTriggerableBlockage / ReadMinimapIcon / ReadStateMachine / ReadBase / ReadMods / ReadStats / ReadBuffs / ReadActor / ReadNpc / ReadDiesAfterTime` | 组件结构体 | 21 个读取器，每个组件类型一个 |
| `EnumerateBuffs(addr)` | `std::vector<Buff>` | 实体上的活跃增益 |
| `EnumerateActiveSkills(addr)` | `std::vector<ActiveSkill>` | 来自 `Actor` 组件的技能（`ActiveSkill` 字段表见§7） |
| `EnumerateSkillStats(skillDetailsAddr)` | `std::vector<SkillStatEntry>` | 单个技能的已评估属性集（`{SetIndex, StatId, Value}`，`StatId` = Stats.dat 行 + 1）——集合 0 为当前上下文，含技能面板 DPS（692，×100）；见§7 |
| `EnumerateStats(addr)` | `std::vector<StatEntry>` | 物品 + 增益来源的属性 |
| `EnumerateItemMods(addr)` | `std::vector<Mod>` | 从 `Mods` 组件可达的词缀 |
| `ReadGroundEffect(entityAddr)` | `GroundEffect` | 从 `VisibleServerGroundEffect` 实体读取地面效果类型与半径——传入实体地址；通过 `TypeId`（`ShockedGround`/`IgnitedGround`/…）进行匹配。可区分共用同一实体路径的多种效果 |
| `GetHealthPercent / GetEsPercent / GetManaPercent` | `float` | 便捷的百分比辅助函数 |
| `IsAlive(addr)` | `bool` | Health > 0 |
| `GetItemRarity(addr)` | `int` | 来自 `Mods` 组件的稀有度 |
| `IsItemIdentified(addr)` | `bool` | 鉴定标志 |
| `GetStackCount(addr)` | `int` | 当前堆叠数 |
| `IsChestOpened(addr)` | `bool` | 箱子是否打开 |
| `GetPlayerName(addr)` | `std::string` | 来自 `Player` 组件的玩家名 |
| `GetWorldPosition(renderAddr, x, y, z)` | `bool` | 世界坐标的便捷访问 |

### InventoryService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `Scan(inventoryId)` | — | 触发宿主侧重新扫描（`-1` = 全部） |
| `Get(inventoryId)` | `Inventory` | 单个背包，物品已填充 |
| `GetItems(inventoryId)` | `std::vector<InventoryItem>` | 仅物品 |
| `GetAll()` | `std::vector<Inventory>` | 所有已扫描的背包 |
| `GetName(inventoryId)` | `const char*` | 显示名称（`"Backpack"`、`"Stash"`、…） |
| `ReadItemRarity(addr)` | `int` | 按实体的稀有度（自动解析 WorldItem 容器） |
| `ReadItemStackCount(addr)` | `int` | 按实体的堆叠数（自动解析 WorldItem 容器） |
| `ReadItemBaseTypeName(addr)` | `std::string` | 基础类型（本地化 UTF-8），自动解析 WorldItem 容器 |
| `ReadItemUniqueName(addr)` | `std::string` | 唯一名称（本地化 UTF-8），自动解析 WorldItem 容器 |
| `ReadItemPath(addr)` | `std::string` | `Metadata/Items/...` 路径，自动解析 WorldItem 容器 |
| `ReadItemMods(addr)` | `ItemMods` | 汇总标志 + 5 个按类别的词缀向量，自动解析 WorldItem 容器 |
| `FormatStat(statKey, v0, v1)` | `std::string` | 通过宿主 `.csd` 格式化器将属性键 + 数值格式化为游戏内风格文本；描述数据加载完成前返回空字符串 |
| `FormatStatLocalized(statKey, v0, v1, language)` | `std::string` | 以指定游戏语言返回的同样文本（`"Korean"`、`"ru"`、...），UTF-8；可选的第 5 个参数 `bool* pending` 在该语言加载期间被置位（稍后再请求）；语言未知或宿主早于 347 时为空 |
| `ReadItemBaseStats(addr)` | `ItemBaseStats` | 基础防御数值（计算后的能量护盾；基础护灵/护甲/闪避）；无 Armour 组件时 `Valid` 为 false；自动解析 WorldItem 容器 |
| `ReadItemAggregatedStats(addr)` | `std::vector<std::pair<int,int>>` | 聚合的 `{statId, value}`（路径石物品稀有度 8206 / 怪物包大小 8207 / 怪物稀有度 8208 / 怪物效力 8209 / 路径石掉落几率 8210）；自动解析 WorldItem 容器 |

### UiService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `Read(addr)` | `UiElement` | 元素字段（矩形、标志、子节点数） |
| `GetChildren(addr)` | `std::vector<uintptr_t>` | 子元素地址 |
| `GetChildAt(addr, index)` | `uintptr_t` | 按索引取单个子节点 |
| `FollowPath(root, indices, count)` | `uintptr_t` | 沿已知索引路径遍历 |
| `IsVisible(addr)` | `bool` | 元素是否在屏幕上 |
| `GetStringId(addr)` | `std::string` | 元素显示的文本，本地化的 UTF-8（在 0.5.x 上与 `GetText` 是同一字段） |
| `GetText(addr)` | `std::string` | 渲染的文本 |
| `ComputeScreenRect(addr, x, y, w, h)` | `bool` | 最终屏幕空间矩形 |
| `GetGameUiRoot()` | `uintptr_t` | 游戏内 UI 的根节点 |
| `GetUiRoot()` | `uintptr_t` | 顶层 UI 根节点 |
| `GetCullValue()` | `int` | 宿主的 UI 剔除阈值 |
| `FindPanelByStringId(parent, stringId)` | `uintptr_t` | 定向后代查找 |
| `GetControlName(addr)` / `HasControlNames()` | `std::string` | 与语言无关的控件名，没有时为 `""`（desktop 365+）；见§9 |
| `FindElements(root, text, match, maxDepth, visibleOnly, maxResults)` / `HasFindElements()` | `std::vector<uintptr_t>` | 按控件名、前缀或本地化文本进行有界的广度优先搜索；见§9 |

### RenderService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `WorldToScreen(wx, wy, wz, sx, sy)` | `bool` | 透视投影 |
| `GridToLargeMap(gx, gy, worldZ, sx, sy)` | `bool` | 投影到大地图叠加层 |
| `GridToMiniMap(gx, gy, worldZ, sx, sy)` | `bool` | 投影到小地图 |
| `GetLargeMapTransform()` | `MapTransform` | 用于批量计算的预乘变换 |
| `GetMiniMapTransform()` | `MapTransform` | 同上，用于小地图 |

### TerrainService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `GetWalkableGrid()` | `WalkableGridHandle` | 每格 4 bit 的可行走位图 RAII 句柄 |
| `GetHeightGrid()` | `HeightGridHandle` | 每格地形高度的 RAII 句柄 |
| `IsWalkable(gx, gy)` | `bool` | 打包可行走网格中的一个单元；没有 `GetAreaRooms` 的宿主会读取错误的字节（在那里请解码 `GetWalkableGrid()`） |
| `GetTerrainHeight(gx, gy)` | `float` | 世界空间 Z |
| `GetWorldToGridConvertor()` | `float` | 世界 → 网格的转换系数 |
| `EnumerateTgtLocations(cb)` | — | 遍历当前区域内每个 TGT 实例 |
| `GetAreaRooms()` | `AreaRooms` | 与雷达匹配时相同的区域生成房间：`.arm` 路径、图块边界、网格中心；`{Supported, Ready, Revision, Rooms}`；见§11 |
| `GetAreaRoomsRevision(&ready)` | `uint64_t` | 当前房间列表的修订号，未就绪时为 `0`；非零值绝不会被另一个列表复用；调用 `GetAreaRooms()` 前的廉价检查 |
| `AreaRoom::Matches(pattern)` | `bool` | 雷达的 `RoomPattern` 规则：整个名称、忽略 ASCII 大小写、仅支持 `*` |

### MemoryService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `Read(addr, buf, size)` | `bool` | 原始 RPM |
| `ReadString(addr)` | `std::string` | 以空字符结尾的窄字符串 |
| `ReadWString(addr)` | `std::wstring` | 以空字符结尾的宽字符串 |
| `ReadStdWString(addr)` | `std::wstring` | 读取游戏侧的 `std::wstring` 容器（处理 SSO） |
| `ReadStdVector(addr, elemSize, maxElems)` | `std::vector<uint8_t>` | 原始字节；按你的类型重解释 |
| `GetBaseAddress()` | `uintptr_t` | 游戏模块基址 |
| `GetModuleSize()` | `uintptr_t` | 游戏模块大小 |
| `GetPatternAddress(name)` | `uintptr_t` | 命名特征码查找 |

### LogService
| 方法 | 用途 |
|---|---|
| `Debug / Info / Warn / Error(msg)` | 以对应等级输出 |
| `Log(level, msg)` | 自定义等级字符串 |

### EventsService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `Subscribe(kind, cb)` | `Token` | 通用分发 |
| `OnAreaChange / OnFrame / OnGameAttached / OnGameDetached(cb)` | `Token` | 一行式订阅辅助 |
| `Unsubscribe(token)` | — | 手动释放（析构函数也会自动释放） |

### OverlayService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `SetIncludeSleepingEntities(enable)` | — | 选择接收 `EntitiesService.Enumerate` 中的 `EntityState::Useless` 实体 |
| `SetWantsOverlayInput(enable)` | — | 请求叠加层捕获鼠标点击而非穿透 |
| `SetEntityScanFlags(flags)` / `HasEntityScanFlags()` | — | 扩大宿主的实体扫描（`EntityScan::IncludeSleeping`、`EntityScan::StashObjects`）；desktop 365+ |
| `HasInfoWindows()`；`PluginSDK::InfoWindow`（`PluginInfoWindow.h`） | — | 带有宿主齿轮菜单（锁定、移出游戏、重置位置、关闭）和宿主所记忆位置的信息窗口；desktop 366+ |

所有方法均为幂等操作，按插件隔离，与宿主及其他插件进行 OR 聚合，在 Disable/Unload 时自动清除。完整模式（包括地图拾取器插件的背景绘制列表注意事项）见第 13 节。

### FlasksService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `GetFlask(slot)` | `std::optional<Flask>` | 按腰带槽位获取生命/魔力药瓶（0=生命，1=魔力）；超出范围或不在游戏中返回 `nullopt` |
| `GetCharm(slot)` | `std::optional<Charm>` | 按腰带槽位获取护符（0..2）；超出范围或不在游戏中返回 `nullopt` |
| `AllFlasks()` | `std::vector<Flask>` | 所有药瓶槽位，包含空槽（`FlaskSlotCount()` 个条目） |
| `AllCharms()` | `std::vector<Charm>` | 所有护符槽位，包含空槽（`CharmSlotCount()` 个条目） |
| `FlaskSlotCount()` | `int32_t` | 药瓶槽位数量（POE2 为 2） |
| `CharmSlotCount()` | `int32_t` | 护符槽位数量（POE2 为 3） |

`Flask` / `Charm` 字段表及 `PerUseEffective` 限制说明见第 8 节（"Flasks & charms"）。

### PricesService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `LookupPrice(name)` | `PriceResult` | 按显示名称进行宿主端模糊价格查找（`found`、`chaos`、`divine`、`exalt`、`category`） |
| `GetRates()` | `PriceRates` | 神圣石 / 崇高石 → 混沌石汇率 |
| `GetStatus()` | `PriceStatus` | `loaded` 门控 + 各分类计数（`catsOk` / `catsPending` / `catsFailed`） |

### RuneshapeService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `Runeshapes()` | `std::vector<Runeshape>` | 所有已解析的 Expedition2Encounter 设备（id、颜色、锚点、`bestIndex`） |
| `Rewards(entityId)` | `std::vector<RuneshapeReward>` | 每台设备的奖励槽位，各槽位通过 Prices 服务定价 |

### AtlasService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Atlas 面板地址；`0` = 不存在 |
| `Nodes(detail)` | `std::vector<AtlasNode>` | 所有 Atlas 节点（网格坐标、`marker`、`mapState`） |
| `Connections()` | `std::vector<AtlasConnection>` | 每个锚点的邻接关系（依赖视口） |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `0` = 已揭示的 Rite 线路地图，`1` = 已选锚点 |
| `GetLineSeed()` | `uint32_t` | Rite 奖励选择种子（`0` = 无） |
| `Weights()` | `std::vector<AtlasWeight>` | 原始资格权重行（`key`、`value`） |
| `GetNodeName(uiAddress)` | `std::string` | 节点显示名称（未解析时为 `""`） |

### SekhemaService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | 宿主解析出的试炼面板；`0` = 不存在 |
| `ProbeFloor(uiAddress)` | `int` | FloorData 的层数（`0` = 不是试炼楼层）；低开销预筛选 |
| `GetFloor(panel)` | `SekhemaFloor` | 楼层头部（`layerCount`、`roomCounts`、`choices`、`counter`） |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | 按 `(layer, index)` 顺序的静态房间图 |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | 每个房间的内容 FK 行（`rowId` / `rowName`） |
| `GetRoomUsedFlag(sm)` | `int` | `1`=已用，`0`=激活中，`-1`=不可读 |
| `GetStateMachineValue(sm, i, out)` | `bool` | 单个 shared-state 值（按定义顺序） |
| `GetUiStringId(uiAddress)` | `std::string` | UI 元素的 `StringId`（UTF-8）（数字 HUD 字段） |

### GamepadService
| 方法 | 返回值 | 用途 |
|---|---|---|
| `IsSupported()` | `bool` | 宿主为插件提供手柄输出（desktop 366+） |
| `RequestOutput(enable)` | `bool` | 请求或撤回手柄输出（撤回会松开此插件仍按住的按钮）；在旧版宿主上、对未启用的插件，或 16 个输出槽位都没有空闲时返回 `false` |
| `Pulse(button, holdMs = 100, holdLeftTrigger = false)` | `GamepadPulseResult` | 按下按钮 100–9950 ms：`Admitted`、`Refused`、`NotRequested`、`HostAutomation`、`NotEnabled`、`BadArgument`、`Unsupported` |
| `Cancel()` | — | 松开此插件的按键仍按住的所有按钮（绝不松开其他任何一方的按键） |
| `GetState()` | `GamepadState` | `Status`、`Port`、`ControllerUi`、`Requested`、`Ready()` |

请求按插件区分，在 Disable/Unload 时丢弃。规则见第 13 节（"手柄输出"）。

---

## 24. 版本管理

`PluginAbi.h` 中定义：

```cpp
constexpr int PLUGIN_SDK_VERSION = 6;
```

加载时宿主调用 `plugin->GetSDKVersion()`，并与自身的 `PLUGIN_SDK_VERSION` 比对。不匹配 → 宿主记录警告并拒绝加载该插件。

SDK 版本不是你的插件版本。插件自己的 `X.Y.Z` 版本写在 `POEFIXER_PLUGIN_INFO` 中，用于决定更新（§26、§28）；`PluginSDK_GetInfo` 还会报告构建该 DLL 时使用的 SDK 和 ImGui 版本，宿主会在 `CreatePlugin` 之前检查这两者。

宿主还会在 `PluginSDK_AttachHost`（设置 `PLUGIN_EXPORTS` 时由 `PluginSDK.h` 内联定义）中检查 `HostAbi::version` 和 `HostAbi::size_bytes`。任一字段与插件构建时不一致，`ctx()` 都将无法工作。基类访问器 `HostCompatible()` 在此情况下返回 false；任何想要规范行事的插件都应拒绝执行：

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

## 25. 示例插件

以下四个插件专为当作文档阅读而设计：

- **[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)** —— 广覆盖面展示。一个几乎涉及所有服务的插件，组织为 11 个 `examples/Example*.h` 子文件（Area & Vitals、Buffs、Entities、Inventory、Memory、UI Explorer、Component Reader、Render、Terrain、Events、Log），并附带一个覆盖率摘要横幅。当你想了解一个服务在上下文中*如何被使用*时，请阅读它。

- **[`Plugins/Radar/`](https://github.com/POEFixer/Radar)** —— 聚焦的实际示例。约 200 行。完全基于公开 SDK 构建的雷达叠加层——无偏移、无原始内存读取。通过 `Render.GridToLargeMap` 渲染可行走地图以及按实体的圆点。当你想了解某一特定结果的*最少*代码时，请阅读它。

- **[`Plugins/FarmCounter/`](https://github.com/POEFixer/FarmCounter)** —— 刷图记录器。记录地图轮次，通过 `ctx()->Prices` 计算战利品价值，通过 `ctx()->Game.GetAreaMods` 读取区域词缀，使用背包快照、内置的 SQLite 历史和覆盖层。展示如何在一个 DLL 中同时提供持久化和覆盖层。

- **[`Plugins/NinjaPricer/`](https://github.com/POEFixer/NinjaPricer)** —— poe.ninja 价格叠加层。HTTP 拉取（Exchange API）+ 背包扫描 + 按物品定价。展示真实工作流中的网络代码、第三方数据接入和背包遍历。

每个官方插件都是 [github.com/POEFixer](https://github.com/POEFixer) 上的公开仓库；最新列表见插件目录（[`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)）。

---

## 26. 插件信息与版本（必需）

每个插件都要用 `POEFIXER_PLUGIN_INFO` 描述自己一次。该宏会生成导出函数 `PluginSDK_GetInfo`，POEFixer 会在 `CreatePlugin` **之前**调用它。没有该函数的 DLL 不会被加载。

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

每个插件只写一次，放在某一个 `.cpp` 的全局作用域中，位于包含 `PluginSDK.h` 和 `imgui.h` 之后。只使用字符串字面量，每行一个参数：发布工具会从源码中读取这个宏。

| 字段 | 含义 |
|---|---|
| id | 文件夹名 = DLL 名（`Plugins/FarmCounter/FarmCounter.dll`）。由 `A-Z a-z 0-9 _` 组成的 1-64 个字符。id 与文件夹名不同时仍会加载，但会给出警告。 |
| 显示名称 | UTF-8。显示为插件选项卡的标题，并出现在插件管理器和插件目录中。请使用带空格的普通词语（`"Farm Counter"`）；`GetName()` 仍是内部名称。 |
| 版本 | `X.Y.Z`：X 为 1-3 位且不以 0 开头，Y 和 Z 各为一位数字。不加前缀或后缀（写 `1.0.0`，不写 `v1.0.0` 或 `1.0.0-beta`）。 |
| 作者 | UTF-8，显示在插件管理器中。 |
| 描述 | 一句简短的话（最多 200 字节），告诉玩家插件能带来什么。显示在插件管理器和目录中。 |

**版本号。** 每次发布把最后一位加一，9 会进位：`1.0.8` → `1.0.9` → `1.1.0`，`1.9.9` → `2.0.0`。只有当发布的版本高于已安装版本时，POEFixer 才会提示更新，因此每次发布都需要新的版本号。

宏会在编译时检查 id、版本格式和描述长度（`static_assert`），所以错误的值会以清晰的信息让构建失败。插件可以读取自己的信息块，例如显示版本：`PluginSDK_GetInfo()->version`。

**POEFixer 会拒绝什么。** 宿主在 `CreatePlugin` 之前读取信息块，在以下情况下不加载 DLL：

- DLL 没有 `PluginSDK_GetInfo`（为早于 364 的 POEFixer 构建）；
- 信息块损坏，或读取时崩溃；
- `sdk_version` 与宿主的 `PLUGIN_SDK_VERSION` 不同；
- `imgui_version_num` 与宿主的 `IMGUI_VERSION_NUM` 不同；
- 版本或 id 违反上述规则。

被拒绝的插件会带着原因留在列表中，其选项卡和插件管理器会提供更新。之所以检查 ImGui，是因为插件编译自己的一份 Dear ImGui（§3），却绘制到宿主的 ImGui 上下文中。上下文的结构会随 ImGui 版本变化，因此用其他版本构建的插件会破坏宿主的界面状态或导致覆盖层崩溃。

---

## 27. 插件 UI 套件（`PluginUi.h`）

`POEFixer/plugin_sdk/PluginUi.h` 让插件设置拥有与 POEFixer 自身选项卡（Health Bars、Atlas）相同的外观。它只有一个头文件，仅依赖 `imgui.h`。颜色取自当前的 ImGui 样式，由宿主根据用户主题填充，因此插件无需指定主题名即可适配所有主题。插件不做本地化：请传入你自己的文字。

| 辅助函数 | 提供的功能 |
|---|---|
| `BeginCard(id)` / `EndCard()` | 每个分区一张带边框的卡片，内部留白，任何内容都不贴边 |
| `Heading(icon, title, help)` | 分隔线上方的强调色分区标题（`icon` 可以为 `nullptr`）；可选的 `help` 会在标题之后、分隔线之前的空隙里放一个带详细说明的 `?` |
| `Hint(text)` | 一行自动换行的次要说明 |
| `Tip(text)`, `HelpMarker(text)` | 为上一个控件（即使已禁用）显示自动换行的多行提示；位于控件旁、带详细说明的 `?` 标记（分区标题请使用 `Heading` 的 `help`） |
| `Check(label, id, &value, tip)` | 带固定 `###id` 和提示的复选框 |
| `LabelColumn`, `Row(label)`, `RowNoWidth(label)` | 每组“标签在左”的行共用一列经测量的标签列；`Row` 还会设置合适的控件宽度 |
| `SliderIntRow`, `SliderFloatRow` | 一次调用完成标签、限定范围的滑块和提示 |
| `SubtleButton`, `ButtonWidth`, `AlignRight` | 低调的次要按钮、测量后的按钮宽度、右对齐 |
| `Swatch`, `Combo`, `InputString`, `InputStringMultiline` | 颜色块、条目 id 固定的下拉框、`std::string` 文本框 |
| `ConfirmPopup(id, text)` | 小型非模态确认框（用 `ImGui::OpenPopup(id)` 打开） |
| `StatusPill(text, color)` | 小型圆角状态标签（"Live"、"Off"） |
| `HotkeyCapture(id, &vk, tip)`, `KeyName(vk)` | 按键绑定按钮：点击后按下一个键或鼠标按钮（右键、中键、4、5）；Esc 取消，**Clear** 解除绑定。保存 Windows 虚拟键码 |
| `Disclosure(label, id, open)` | 留在卡片内的低调可展开行（无需 `TreePop`） |
| `BeginDiagnostics(tip, id)` / `EndDiagnostics()` | 插件的诊断区：一张独立的卡片，只有一行（虫子图标、**Diagnostics**），点击即可展开。绘制内容，并且只在返回 `true` 时调用 `EndDiagnostics()`；返回 `false` 时卡片已经关闭 |
| `IsCapturingHotkey()` | 正在绑定按键时为 true：此期间请暂停插件自己的热键 |
| `WideEnoughForTwoColumns()` | 是否还放得下两列 |
| `TextOutlined`, `Panel`, `PanelPadding`, `SnapPx` | 游戏内覆盖层绘制：对齐像素、带深色描边的文字，以及标准的半透明面板 |

一张设置卡片：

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

布局规则：

1. **卡片。** 每个分区一张卡片，卡片之间用 `ImGui::Spacing()`。文字、输入框和按钮都不能贴住选项卡、窗口或卡片的边缘。
2. **标签列。** 同一组“标签在左”的行共用一个由该组全部标签构建的 `LabelColumn`。不要写死位置或宽度，例如 `SameLine(120)` 或 `PushItemWidth(80)`。
3. **提示。** 每个作用不明显的控件都要有 `Tip(...)`。提示要自动换行（约 30 em）或用 `\n` 分行。较长的细节放在 `?` 后面，而不是写进标签：分区的细节放在 `Heading(icon, title, help)` 中，控件的细节放在 `HelpMarker` 中（标题后面的 `HelpMarker` 会落在该标题所在的那一行）。
4. **依赖控件**用 `ImGui::BeginDisabled()` / `EndDisabled()` 变暗，不要隐藏。
5. **固定 id。** 使用 `Check(label, id, ...)` 或 `"Text###id"`，这样修改标签不会重置控件。
6. **两列**只在 `WideEnoughForTwoColumns()` 时使用；否则把卡片上下排列。
7. **快捷键**使用 `HotkeyCapture`，它保存的虚拟键码可以直接传给 `GetAsyncKeyState`。
8. **覆盖层文字**使用 `TextOutlined`（在任何背景上都清晰），背景使用 `Panel`。
9. **不要用 `ImGui::BeginPopupModal`：** 覆盖层无法处理模态窗口背景上的点击。请使用 `ConfirmPopup` 或 `ImGui::BeginPopup`。
10. **窄窗口和大字体都要检查。** 把 POEFixer 窗口调窄，并尝试 Font Scale 0.8 到 1.5：不能有任何重叠或被截断的内容。
11. **Diagnostics**（试运行、扫描状态、插件看到的内容）放在最后，位于 `BeginDiagnostics` / `EndDiagnostics` 之内，这样它们在每个插件中看起来都一致。

[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) 在其设置选项卡中使用了该套件，是布局的参考实现。

---

## 28. 分发与更新

**构建。** 编译 SDK 自带的 Dear ImGui 1.93.0（`POEFixer/imgui/`，§3），不要使用其他 ImGui 副本或版本：宿主会拒绝用不同 `IMGUI_VERSION_NUM` 构建的插件（§26）。以 Release x64 构建且不生成调试信息，使 DLL 不含 PDB 引用和本地文件夹路径。

**发布。** 把每个版本发布为 GitHub release：

- 标签 `v<版本>`，与 `POEFIXER_PLUGIN_INFO` 中的版本号相同（`"1.2.3"` 对应 `v1.2.3`）；
- 一个名为 `<Name>.zip` 的附件，包含 `Plugins/<Name>/<Name>.dll`，以及插件运行所需、位于 `Plugins/<Name>/` 下的文件（例如 `Plugins/SekhemaHelper/resources/`）。zip 中不能有其他内容：只要有一项位于 `Plugins/<Name>/` 之外，整个包都会被拒绝；
- 不包含 PDB 文件，也不包含带有你本地路径的文件；
- 发布说明使用 `- ` 开头的列表行；POEFixer 会在 "What's new" 中显示它们。

更新只替换 zip 中的文件，插件文件夹中的其他文件都会保留。不要分发用户会修改的文件（设置、历史记录）：请在运行时创建它们，这样更新永远不会覆盖它们。

**玩家如何安装。**

- **官方插件**列在 POEFixer 插件目录（[`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)）中。玩家在 **Plugins → Plugin Manager → Available** 中安装；下载内容会用目录中的 SHA-256 校验。
- **你自己的插件**可以通过 **Plugins → Plugin Manager → Add from GitHub** 输入仓库地址来安装。为此，仓库名必须与插件 id 相同，最新 release 的标签必须是 `vX.Y.Z`，附件名必须是 `<Repo>.zip`（最大 64 MiB）。官方目录中已有的 id 无法用这种方式添加。请提醒玩家只添加他们信任的作者的插件。

POEFixer 会在启动时以及按玩家选择的间隔检查目录和已添加的仓库。当最新 release 的版本高于已安装版本时，它会提示更新；更新会被下载、校验，然后插件就地重新加载，并保留设置和开关状态。从插件管理器安装的插件会立即启用；手动复制到 `Plugins/` 的插件启动时处于关闭状态。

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
