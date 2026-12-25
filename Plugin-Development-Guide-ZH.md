[← Home](Home)

---

# 外掛開發指南

POEFixer 外掛是原生 C++ DLL，在執行階段從 `Plugins/<PluginName>/<PluginName>.dll` 載入。它們讀取即時遊戲狀態、繪製 ImGui 疊加層、持久化自身設定，並訂閱宿主事件。

---

## 1. 概述

外掛 SDK 採用三層架構：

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

- 外掛作者只需包含一個標頭檔：`POEFixer/plugin_sdk/PluginSDK.h`。
- 該標頭檔宣告 `PluginSDK::` 命名空間中的全部內容，並在底層引入 `PluginAbi.h` 中的 C ABI。你可以知道後者的存在，但幾乎不需要去看它。
- 所有 `std::*` 容器都保留在外掛 DLL 內部。只有 POD 型別可以跨越宿主邊界。這意味著用某個工具鏈版本建置的外掛不會與宿主的 STL 糾纏在一起——雙方共享的型別只有整數、浮點數、指標和小型結構。

可以在以下位置找到 SDK 標頭檔：

- `POEFixer/plugin_sdk/PluginSDK.h` —— 外掛作者使用的 C++ 包裝層。
- `POEFixer/plugin_sdk/PluginAbi.h` —— 底層的純 C ABI。

儲存庫中附帶的參考外掛（可作為文件閱讀）：`Plugins/ExamplePlugin/`、`Plugins/Radar/`、`Plugins/FarmCounter/`、`Plugins/NinjaPricer/`。它們都是 [github.com/POEFixer](https://github.com/POEFixer) 上的公開儲存庫。

---

## 2. Hello-world 外掛

一個能夠載入並在宿主日誌中輸出訊息的最小外掛：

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

建置為 `Plugins/Hello/Hello.dll`，重新啟動宿主，然後在 **外掛** 下該外掛的分頁中啟用。`POEFIXER_PLUGIN_INFO` 是必需的：沒有它，POEFixer 會拒絕該 DLL（§26）。

---

## 3. 專案設定

使用 [`Plugins/ExamplePlugin/ExamplePlugin.vcxproj`](https://github.com/POEFixer/ExamplePlugin/blob/master/ExamplePlugin.vcxproj) 作為標準模板。關鍵設定如下：

- **組態類型：** DynamicLibrary
- **平台工具集：** v143（Visual Studio 2022）
- **字元集：** Unicode
- **語言標準：** `stdcpp20`
- **執行階段程式庫：** `MultiThreadedDLL`（Release）/ `MultiThreadedDebugDLL`（Debug）。必須與宿主一致。
- **前置處理器定義：** `PLUGIN_EXPORTS;NDEBUG;_WINDOWS;_USRDLL;_CRT_SECURE_NO_WARNINGS`
- **其他包含目錄：** `$(SolutionDir)POEFixer`
- **輸出目錄：** `$(SolutionDir)x64\Release\Plugins\<YourPlugin>\`
- **目標名稱：** 必須與資料夾名一致（`Plugins/MyPlugin/` → `MyPlugin.dll`）

宿主會掃描 `Plugins/` 下的每個子資料夾，尋找 `<FolderName>.dll`。該 DLL 必須匯出四個符號：

- `CreatePlugin` —— 工廠函式；傳回 `PluginSDK::Plugin*`。
- `DestroyPlugin` —— 解構函式；接受 `PluginSDK::Plugin*`。
- `PluginSDK_AttachHost` —— 裝配 `Context`。在 `PluginSDK.h` 內為你定義好，並在設定 `PLUGIN_EXPORTS` 時自動發出。
- `PluginSDK_GetInfo` —— 外掛的 id、顯示名稱、版本，以及建置時使用的 ImGui 版本。由 `POEFIXER_PLUGIN_INFO(...)` 生成（§26）。

推薦的原始碼佈局：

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

`Directory()` 傳回以宿主 EXE 目錄為根的絕對 UTF-8 路徑——不要自己再在前面串接 EXE 路徑。該目錄字串按值儲存在 `PluginSDK::Plugin` 內部，因此可以在宿主容器重新分配和重新載入週期中存活，不存在生命週期問題。

進行檔案系統操作時，請優先使用 **`DirectoryPath()`** 而不是 `Directory()`。`DirectoryPath()` 傳回一個經由明確的 UTF-8→寬字元轉換建構的 `std::filesystem::path`。若把原始的 `Directory()` 字串直接傳給 `std::filesystem::path` 或 `std::ifstream`，系統的 ANSI 字碼頁會重新解讀這些位元組，因此安裝在西里爾字母/CJK 使用者資料夾下的宿主會產生錯亂的路徑，你的設定也會寫到外掛資料夾之外。`Directory()` 用於顯示和記錄日誌；凡是要建構路徑或開啟檔案，請使用 `DirectoryPath()`。

每個外掛都要在 `POEFIXER_PLUGIN_INFO` 之前包含 `POEFixer/imgui/imgui.h`，巨集會記錄其版本。SDK 在 `POEFixer/imgui/` 中自帶 Dear ImGui **1.93.0**；請只編譯這一份，不要使用其他 ImGui 副本或版本，因為宿主會拒絕用其他 ImGui 版本建置的外掛（§26）。要繪製介面，請把以下檔案加入 `<ClCompile>`（宿主也會連結它們，但外掛側的 ImGui 是每個 DLL 獨立的）：

```
..\..\POEFixer\imgui\imgui.cpp
..\..\POEFixer\imgui\imgui_draw.cpp
..\..\POEFixer\imgui\imgui_tables.cpp
..\..\POEFixer\imgui\imgui_widgets.cpp
```

在 `OnEnable`、`DrawUI` 和 `DrawSettings` 中，連接到宿主的 ImGui 上下文（`DrawUI` 與 `DrawSettings` 之間它可能不同，參見 §22 中的陷阱 7）：

```cpp
if (ctx()->ImGuiContext)
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
```

---

## 4. 生命週期掛鉤

`PluginSDK::Plugin` 是一個虛擬基底類別。在你的外掛中覆寫以下方法（按大致呼叫順序排列）：

| 方法 | 呼叫時機 | 典型用途 |
|---|---|---|
| `const char* GetName() const` | 建構完成後呼叫一次 | 傳回你的外掛顯示名稱 |
| `void OnEnable(bool isGameAttached)` | 使用者啟用外掛時（或啟動時若已持久化） | 載入設定、訂閱事件、連接 ImGui 上下文 |
| `void DrawSettings()` | 外掛設定面板開啟時的每一幀 | 組態項目的 ImGui 控制項 |
| `void DrawUI()` | 外掛啟用時的每一幀 | 繪製 ImGui 疊加層（遊戲疊加層使用 `ImGui::GetBackgroundDrawList()`）|
| `bool WantsOverlay() const` | 每幀輪詢 | 若需要宿主進入疊加（點擊穿透）模式則傳回 `true` |
| `void SaveSettings()` | 每 60 秒（宿主自動儲存）、停用時以及宿主關閉時 | 將組態持久化到磁碟 |
| `void OnDisable()` | 使用者停用時，或宿主關閉時 | 釋放資源、取消訂閱事件 |

只有 `GetName` 是必須實作的；其餘都有安全的預設實作。

在 `CreatePlugin` 之前，宿主會讀取外掛的資訊區塊（§26），並拒絕沒有資訊區塊、或為其他 SDK 或 ImGui 版本建置的 DLL。 宿主會在 `CreatePlugin` 之後立即把 `GetName()` 的傳回值當作不可信任的資料讀取：只要不是不含控制字元、最多 256 位元組的可讀文字，外掛就會被拒絕（§26）。

---

## 5. Context 上下文

`ctx()` 傳回 `const PluginSDK::Context*`，這是 18 個服務的聚合體：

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

一眼看懂——每個服務的用途：

| 服務 | 用途 |
|---|---|
| `GameService`       | 快照、狀態旗標、螢幕與視窗資訊 |
| `EntitiesService`   | 列舉、按 ID 查詢、關注生命週期 |
| `ComponentsService` | 21 個讀取器 + 4 個列舉器 + 約 10 個便利輔助函式 |
| `InventoryService`  | 掃描、列舉、按物品讀取詞綴 |
| `UiService`         | 樹走訪、`FindPanelByStringId`、`ComputeScreenRect` |
| `RenderService`     | `WorldToScreen`、`GridTo{Large,Mini}Map`、各種變換 |
| `TerrainService`    | 可行走網格 + 高度網格（RAII）、TGT 位置 |
| `MemoryService`     | RPM 基元——只在沒有更高層呼叫時使用 |
| `LogService`        | `Debug` / `Info` / `Warn` / `Error` |
| `EventsService`     | `Subscribe` / `Unsubscribe` / `On{Area,Frame,Attach,Detach}` |
| `OverlayService`    | `SetIncludeSleepingEntities` / `SetWantsOverlayInput`——對地圖拾取器友善 |
| `FlasksService`     | 生命/魔力藥劑 + 護符——充能數、`Usable`、`Active`、每次使用量、詞綴數量 |
| `PricesService`     | `LookupPrice` / `GetRates` / `GetStatus`——宿主載入的物品價格，所有外掛共享 |
| `RuneshapeService`  | `Runeshapes` / `Rewards`——已解析的 Expedition2Encounter 裝置及每裝置獎勵 |
| `AtlasService`      | `GetPanel` / `Nodes` / `Connections` / `Selection` / `GetLineSeed` / `Weights`——終局輿圖面板的即時資料 |
| `SekhemaService`    | `GetPanel` / `GetFloor` / `Rooms` / `Content` / 房間旗標讀取——絲克瑪試煉樓層地圖資料 |
| `GamepadService`    | `RequestOutput` / `Pulse` / `Cancel` / `GetState`——在遊戲讀取的手把上按下按鈕（desktop 366+，§13） |
| `LanguageService`   | `UiLanguage` / `GameLanguage` / `GameString` / `GameDataRevision`——介面語言與遊戲語言（desktop 371+，見下文） |

`ctx()` 從宿主呼叫 `OnEnable` 起到 `OnDisable` 傳回之前一直有效。不要在熱重新載入或 DLL 卸載邊界之間快取 `ctx()`。

### 介面語言與遊戲語言（`ctx()->Lang`）

POEFixer 同時使用兩種語言（desktop 371+），外掛會在各自適用的地方跟隨它們：

- **介面語言**（**組態 → 設定 → 語言**）是 POEFixer 選單所用的語言。你的外掛自己的文字（標籤、提示、訊息）跟隨它，`PluginI18n.h` 會替你完成這件事（見下一小節）。
- **遊戲語言**（同一頁面上的**遊戲語言**；除非玩家自行選擇，否則由遊戲偵測）是 Path of Exile 2 用戶端執行時所用的語言。你顯示或比對的遊戲文字（物品名稱、詞綴行、從 UI 樹讀取的文字）都使用這種語言。它可以與介面語言不同：玩家可能以英文執行 POEFixer，而遊戲使用俄文。

```cpp
const PluginSDK::GameLanguageInfo game = ctx()->Lang.GameLanguage();
// game.gameCode "ru", game.csdName "Russian"; English with game.known == false on an older host
std::string line = ctx()->Inventory.FormatStatLocalized(statKey, value, 0.0f, game.csdName.c_str());
std::string ok   = ctx()->Lang.GameString("OK");   // the game's own "OK" text, in the game language
```

| 呼叫 | 傳回內容 |
|---|---|
| `UiLanguage(&revision)` | 介面語言，以 POEFixer 自己的語言代碼表示：`en`、`pt_BR`、`ru`、`th`、`de`、`fr`、`es`、`ja`、`ko`、`zh_TW`。每當宿主載入一種語言，`revision` 就會變化。`PluginI18n.h` 會替你讀取它 |
| `GameLanguage()` | `GameLanguageInfo`：`gameCode`（遊戲自己的代碼：`en`、`fr`、`de`、`pt-BR`、`ru`、`th`、`zh-TW`、`zh-CN`、`es`、`ko-KR`、`ja-JP`）、`csdName`（`English`、`Russian`、`Simplified Chinese`、...：`FormatStatLocalized` 的 `language` 參數，§8）、`revision`（僅在遊戲語言變化時才變化）以及 `known` |
| `GameString(id, gameCode)` | `id`（`"OK"`、`"ItemPopupCorrupted"`、...）對應的遊戲自己的 UI 文字（ClientStrings），與遊戲顯示的形式相同，使用 `gameCode` 所指的語言（`nullptr` = 目前的遊戲語言）；id 或語言未知時為 `""` |
| `GameDataRevision(group)` | 宿主在執行期間安裝並更新的遊戲資料的世代：`PSDK_GAMEDATA_GROUP_RADAR_ICONS`（`Resources/radar/icons.png`）和 `PSDK_GAMEDATA_GROUP_DAT_SCHEMA`（`Resources/dat-schema/schema.min.json`）。它變化時，請重新讀取該檔案，並重建由它產生的內容。`0` 表示尚無資料（首次執行時，檔案可能在你的外掛啟動之後才到達：請持續檢查）或群組未知 |
| `HostText(key)` | 宿主對 `plugin_kit_*` 鍵以介面語言提供的文字：`PluginUi.h` 自己繪製的標籤（見下一小節）。其他任何鍵為 `""` |
| `IsSupported()` | 宿主能回答介面語言和遊戲語言、套件文字以及遊戲資料的修訂號 |

規則：

- **切勿拿遊戲文字與英文字面值比較。** 俄文用戶端顯示的是俄文名稱和按鈕。請依不隨語言改變的內容來辨識事物：實體和物品路徑、id、控制項名稱（`GetControlName`，§9），或遊戲在目前語言中的自身文字（`GameString`）。請依物品的身分為其定價（`LookupPriceByItem`，§14），而不是依你讀到的名稱。
- **舊版宿主。** 這些呼叫以及 `LookupPriceByItem`（§14）使用 `gamepad_get_status` 之後附加到 `HostAbi` 的六個函式（desktop 371）：`get_ui_language`、`get_game_language`、`get_host_text`、`get_game_data_revision`、`lookup_price_by_item` 和 `get_game_string`。SDK 的每個呼叫在呼叫之前，都會檢查宿主的 `size_bytes` 是否涵蓋該函式、指標是否已設定，因此在舊版宿主上不會出錯：`UiLanguage` 回答 `"en"`，`GameLanguage` 回答英文且 `known == false`，`GameString` 與 `HostText` 回答 `""`，`GameDataRevision` 回答 `0`。請為這些宿主保留一條英文路徑；你不需要 `min_host_version` 371。直接呼叫原始 ABI 的程式碼也要做同樣的檢查：`size_bytes >= offsetof(HostAbi, <field>) + sizeof(<field>)`。
- **執行緒。** 所有呼叫都是執行緒安全的。如果你根據遊戲語言衍生資料，請在 `GameLanguage().revision` 變化時重建它。

### 在地化（`PluginI18n.h`）

你的外掛自己的文字透過 `PluginI18n.h`（`PluginSDK.h` 會包含它）跟隨介面語言。請在 DLL 旁為每種介面語言各放一個扁平的 JSON 檔案，並讓每個使用者可見的文字都經由 `I18n::Tr` 取得。

**檔案。** `Plugins/<Name>/lang/` 為每種介面語言放一個檔案，共十個：`en.json`、`pt_BR.json`、`ru.json`、`th.json`、`de.json`、`fr.json`、`es.json`、`ja.json`、`ko.json` 和 `zh_TW.json`（繁體中文）。每個檔案是一個 JSON 物件，其值全部為字串，使用 UTF-8（容許位元組順序標記），最大 1 MiB，且每個檔案的鍵都相同：

```json
{
  "settings_show_monsters": "Show monsters",
  "status_found": "{count} items found"
}
```

請依文字出現的位置，以 snake_case 命名鍵（`settings_show_monsters`）。把 `lang/` 與 DLL 一起放進發行 zip（`Plugins/<Name>/lang/*.json`，§28）。

**內嵌英文。** `en.json` 會被編譯進 DLL，因此英文從不依賴檔案。`python tools/plugin_i18n/gen.py Plugins/<Name>` 會把它寫成 `src/lang_en.generated.h`（外掛沒有 `src/` 資料夾時，則寫成專案旁的 `lang_en.generated.h`）。請在 `PluginSDK.h` 之後，於某一個 `.cpp` 中包含該標頭檔一次；每當 `en.json` 變動，就再執行一次此工具。該標頭檔包含兩個宣告，依鍵排序：

```cpp
inline constexpr PluginSDK::I18n::Entry kPluginLangEn[] = {
    { "settings_show_monsters", "Show monsters" },
    { "status_found", "{count} items found" },
};
inline const PluginSDK::I18n::EmbeddedEnglish g_pluginLangEn{ kPluginLangEn, std::size(kPluginLangEn) };
```

**顯示文字。**

```cpp
using namespace PluginSDK;

ImGui::TextUnformatted(I18n::Tr("status_ready"));                         // a text
ImGui::Checkbox(I18n::TrId("settings_show_monsters"), &m_show);           // a label that is its ImGui id
const std::string count = std::to_string(n);
ImGui::TextUnformatted(I18n::TrF("status_found", { { "count", count } }).c_str());   // "{count} items found"
// The kit's Check takes its own id, so its label takes Tr:
PluginUi::Check(I18n::Tr("settings_show_monsters"), "showMonsters", &m_show, I18n::Tr("settings_show_monsters_tip"));
```

| 呼叫 | 傳回內容 |
|---|---|
| `I18n::Tr(key)` | 該鍵在介面語言中的文字：先取該語言的檔案，其次是內嵌英文，最後是鍵本身。指標在 DLL 的整個生命週期內都有效，語言切換之後亦然 |
| `I18n::TrF(key, { { "name", value }, ... })` | 填入 `{name}` 佔位符的 `Tr(key)`，型別為 `std::string`。文字中沒有提到的引數會被忽略；沒有對應引數的佔位符保持為 `{name}` |
| `I18n::TrId(key)` | `"<text>###<key>"`：用於 ImGui id 不得隨語言變化的控制項的標籤 |
| `I18n::Language()` | `Tr` 所提供的語言：程式的語言代碼；如果你的外掛沒有該介面語言的檔案，則為 `"en"` |
| `I18n::Revision()` | 每當宿主載入一種介面語言就會變化的數字：它變化時，請重建你從 `Tr` 快取的內容 |

規則（下文的翻譯門控會檢查這些檔案）：

- **不變的 id。** 每個以標籤作為 ImGui id 的控制項都使用 `TrId`：`Checkbox`、`Button`、`TreeNode`、`BeginTabItem`、`Selectable`、`CollapsingHeader`、`MenuItem`、`Combo`。id 在每種語言中都保持為該鍵，因此展開與收合狀態、選中的分頁和已儲存的版面配置，在切換語言後依然保留。接受獨立 id 的套件輔助函式（`Check(label, id, ...)`、`Combo(id, value, items)`、`Disclosure(label, id)`）則對它們的文字使用 `Tr`。
- **不使用 printf 格式。** 文字絕不是格式字串：值中不得出現 `%d` 或 `%s`，並且要把文字傳給 `TextUnformatted`，而不是 `Text`。請在你的程式碼中格式化數字，並以具名佔位符（`{count}`）傳給 `TrF`；翻譯可以移動佔位符，但名稱必須相同。值中同樣不得出現 `###`：`TrId` 會加上 id。
- **不要在 `static` 中放翻譯過的內容。** 以 `Tr` 初始化的 `static` 會永遠停在第一種語言。請在繪製的地方呼叫 `Tr`，或在 `I18n::Revision()` 變化時重建快取的標籤陣列（下拉式選單項目、欄標題）。
- **字面值鍵。** 請寫 `Tr("settings_show_monsters")`，絕不要在執行時組出鍵：門控會找出你原始碼中的每個 `Tr`、`TrF` 和 `TrId` 鍵，並要求它們都在 `en.json` 中。
- **較長的文字。** 翻譯往往比英文更長。請用測量過的寬度（`LabelColumn`，§27）排版，而不是固定寬度，並用德文這類較長的語言檢查你的分頁。
- **保持英文的內容：** 你的日誌行（`ctx()->Log`）、檔案名稱、設定鍵和 id。遊戲名稱（物品、區域、詞綴）不由你翻譯：請顯示遊戲自己的文字（上一小節）。

**翻譯門控。** `python tools/plugin_i18n/gen.py --gate Plugins/<Name>` 在以下情況會失敗，每個問題一行：某個介面語言缺少其 `lang/<code>.json`、`lang/` 中有多餘的檔案、SDK 會拒絕的檔案、某種語言缺少或多出一個鍵、`{name}` 集合與英文的不同、值中含有 printf 轉換或 `###`，以及你的原始碼中有 `en.json` 所沒有的 `Tr` / `TrF` / `TrId` 鍵。`--check` 會回報與 `en.json` 不再相符的內嵌英文標頭檔。官方外掛只有在兩項都通過時才會發布。

**語言如何傳到你的外掛。** 每當宿主連接你的 ImGui 上下文時（在 `DrawUI` 和 `DrawSettings` 之前），以及透過上述呼叫（最多每 250 ms 一次），SDK 都會向宿主詢問介面語言，因此 `Tr` 無需你寫任何程式碼就能跟隨語言切換。某種語言的檔案只在你的外掛第一次遇到該語言時讀取一次，且每個已讀取的表都會在 DLL 的整個生命週期內保持載入（最多十個）。SDK 拒絕的檔案（不是由字串組成的單一扁平物件，或大於 1 MiB）會在 POEFixer 日誌中記錄一次，你的外掛在該語言下維持英文。某種語言缺少的鍵會顯示其英文文字。每個呼叫都可在任何執行緒上運作。

**舊版宿主。** 在早於 371、無法得知自己語言的宿主上，`Tr` 回答英文，`Revision()` 保持為 `0`。同一個 DLL 在那裡以英文執行：在地化不需要更高的 `min_host_version`。

**套件文字。** `PluginUi.h` 會繪製一些自己的標籤：**Diagnostics**、`ConfirmPopup` 預設的 **Yes** / **Cancel**、熱鍵按鈕的 "Press a key..." 提示、**Clear** 及其提示，以及 `KeyName` 中的滑鼠按鈕、修飾鍵、**None** 和 "Key {code}"。它們由宿主以介面語言提供（`ctx()->Lang.HostText`），在舊版宿主上為英文；鍵盤按鍵名稱保持英文。只需翻譯你傳給套件的文字。

**完整範例。** [`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) 就是這樣在地化的：其 `lang/` 資料夾包含全部十種語言，其分頁的每個文字都經由 `Tr`、`TrF` 或 `TrId`。

---

## 6. 讀取遊戲狀態

`ctx()->Game.GetSnapshot()` 傳回按值傳遞的 `Snapshot`——目前幀的完整不可變檢視。`GetSnapshot()` 會走訪 `abi->entities.enumerate` 並在傳回前填充 `snap.Entities`，因此開銷隨附近實體數量而增長。每幀只呼叫一次並複用結果。

如果只需要一種實體型別，可以傳入 `EntityType` 篩選條件：

```cpp
auto monsters = ctx()->Game.GetSnapshot(PluginSDK::EntityType::Monster);
```

`monsters.Entities` 中只包含怪物；`Player`、區域資料、地圖和生命狀態等資訊仍會填充。SDK 仍然走訪主程式的 ABI 項目，但會在轉換前跳過其他實體型別，從而避免為其字串分配記憶體和進行複製。不傳引數的 `GetSnapshot()` 仍然包含所有實體。要使用篩選功能，請用更新後的 SDK 重新建置外掛；現有相容的 v6 主程式無需更新，ABI 佈局和版本也保持不變。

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

快照本身直接攜帶的內容（無需進一步呼叫服務）：
- 狀態與旗標：`State`、`IsAttached`、`IsWindowValid`、`GameWindowForeground`、`IsTown`、`IsHideout`、`IsPaused`、`IsSkillTreeVisible`。
- 區域：`CurrentAreaName`、`CurrentAreaHash`、`CurrentAreaLevel`、`AreaChangeCounter`。
- 世界：`Player`（完整 `Entity`）、`Entities`（完整 `std::vector<Entity>`）、`Vitals`、`LargeMap`、`MiniMap`、`WorldToScreenMatrix[16]`。
- 視窗：`ScreenWidth`、`ScreenHeight`、`ProcessId`、`GameWindow`、`LastUpdateTime`、`WorldToGridConvertor`。

快照中**不**包含的內容——需透過服務取得：背包內容（`InventoryService`）、增益（`ComponentsService::EnumerateBuffs`）、按物品的詞綴清單（`InventoryService::ReadItemMods`）、UI 面板（`UiService`）。

當你不需要完整快照時可用的輕量輔助函式：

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

當 POEFixer 疊加層自身擁有焦點時，`IsForeground()` 同樣為 true。向遊戲傳送輸入的外掛還應額外要求 `GetForegroundWindow() == ctx()->Game.GetGameWindow()`。遊戲的 Esc 選單對應 `snap.IsPaused` / `GameState::Escape`。

`GetHiveblood` 讀取 Genesis 樹（Hiveblood）資源計數器——這是一次經由 `GameService` 路由的 host-tail 讀取（與 `GetGold` / `GetAreaId` 同族）：

```cpp
int32_t hiveblood = 0;
if (ctx()->Game.GetHiveblood(hiveblood)) {
    // in a Genesis map: hiveblood holds the current resource count
}
// Returns false (leaving the out param untouched) when not in game, the chain
// is broken, or the host predates the tail function — always gate on the return.
```

### 區域詞綴（`GetAreaMods`）

`GetAreaMods()` 按面板順序傳回目前地圖區域資訊面板中的各行；在地圖之外為空。請按 `statId`（即其 Stats.dat Id）比對詞綴：該字串在各修補程式之間保持不變，而 `statRowIndex`（遊戲的執行階段屬性鍵，Stats.dat 行 + 1，與 `EnumerateSkillStats` 使用的編號相同）每當遊戲修補程式在 Stats.dat 中插入行時都會變化。

```cpp
for (const auto& mod : ctx()->Game.GetAreaMods()) {
    // mod.text   "27% increased Rarity of Items found in this Area"
    // mod.statId "map_item_drop_rarity_+%"  (empty on an older host)
    // mod.value  27 (raw final value)
    if (mod.statId == "map_item_drop_rarity_+%") { /* ... */ }
}
```

描述有兩行的詞綴會以兩個 `statId` 相同的項目出現。文字與 Id 來自宿主地圖詞綴表的同一行，因此二者始終一致；在插入了 Stats.dat 行的遊戲修補程式之後，只要宿主已針對該修補程式完成更新，二者就都是正確的。

### 宿主自動化鎖（`IsHostAutomationActive`）

宿主的自動化正在驅動遊戲輸入時，`IsHostAutomationActive()` 為 `true`：包括製作自動化、記憶體模式交易與 Manual Buy、Auto-Stash 行程（走路、存放、補充）、交易恢復，以及大廳自動登入。自行傳送輸入（點擊、按鍵）的外掛應在其為 `true` 時保持不動。製作期間，宿主還會跳過外掛的背包掃描（`Inventory.Scan`）。在早於 desktop 365 的宿主上，`HasHostAutomationFlag()` 為 `false`，此時 `IsHostAutomationActive()` 始終傳回 `false`。

```cpp
if (ctx()->Game.IsHostAutomationActive()) return;   // let the host finish first
```

### 倉庫物件（`EnumerateStashObjects`）

倉庫和公會倉庫物件經常不在 `Snapshot.Entities` 中：遊戲會把其中許多標記為無效，而實體清單會丟棄這些物件。宿主為自己走向倉庫的流程單獨維護一份倉庫物件清單，並在任一外掛透過 `ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects)`（§13）請求期間將其提供給外掛：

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

物件按 rank 2 優先的順序傳回，因此某個域中的第一個物件就是宿主自己走向倉庫時會選擇的那個。`std::nullopt` 表示"不可用"：沒有外掛請求該清單、宿主尚未建立它（請求後的第一個宿主節拍、載入中、不在遊戲中），或宿主早於 desktop 365（`HasStashObjects()` 為 false）。空 vector 是真實的答案：該區域沒有倉庫物件。位置未知的物件會被省略。

### 倉庫頁（`EnumerateStashTabs`）

`EnumerateStashTabs(domain)` 按標籤清單順序列出某個域（`StashDomain::Own` 或 `StashDomain::Guild`）**已開啟**的倉庫面板中的標籤頁，包括使用者設定的標籤頁名稱，以及以用戶端像素表示的點擊矩形（即 `ComputeScreenRect` 使用的座標）：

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

- `Status`：`>= 0` 表示面板已開啟（值為標籤頁數量）；`-1` 表示該面板未開啟（或不在遊戲中）；`-2` 表示不支援該域（在早於 desktop 365 的宿主上也是如此，此時 `Supported` 為 false）。
- `OnScreen` 表示該矩形正在顯示且其中心位於螢幕上。宿主能讀取時，標籤清單來自面板的標籤下拉選單，否則來自按鈕條。清單項被隱藏的標籤頁（清單已摺疊）如果有可見的按鈕條按鈕，就使用該按鈕的矩形（捲動到按鈕條邊緣之外的按鈕不算可見）；沒有人能看到的標籤頁會報告 `OnScreen == false`，矩形為宿主計算出的任意值。
- `Toggle` 是展開已摺疊標籤清單的控制項；只有在清單摺疊且該控制項顯示時，`Toggle.OnScreen` 才為 true（desktop 365 至 383 從不識別它）。`IsActive` 取自所顯示標籤的內容與標籤列上被選取的按鈕；宿主無法判斷（或兩者不一致）時，所有標籤皆為 -1。
- 自己的倉庫與公會倉庫透過哪一方的標籤網格被實例化（是否為玩家背包）來區分，絕不透過在地化的標題區分。

---

## 7. 讀取元件

實體透過 `entity.Components` 暴露其元件——一個由 `uintptr_t` 位址構成的 `ComponentAddresses` 結構。將每個位址傳給對應的 `ComponentsService::Read*` 即可取得按值傳回的快照。

```cpp
for (const auto& e : snap.Entities) {
    if (!e.Components.HasLife()) continue;
    PluginSDK::Life life = ctx()->Components.ReadLife(e.Components.Life);
    if (life.Valid && life.Health.Current > 0) {
        ctx()->Log.Info("alive monster");
    }
}
```

共有 **21 個元件讀取器**：`ReadLife`、`ReadRender`、`ReadPositioned`、`ReadTargetable`、`ReadChest`、`ReadShrine`、`ReadStack`、`ReadCharges`、`ReadPlayer`、`ReadAnimated`、`ReadTransitionable`、`ReadTriggerableBlockage`、`ReadMinimapIcon`、`ReadStateMachine`、`ReadBase`、`ReadMods`、`ReadStats`、`ReadBuffs`、`ReadActor`、`ReadNpc`、`ReadDiesAfterTime`。

`ComponentAddresses` 本身包含 24 個槽位：上述 21 個加上三個標記位元（`Buffs`、`WorldItem`、`AreaTransition`）以及 `OMP`（宿主內部使用）。`Buffs` 是一個存在性標記——實際的增益清單來自 `EnumerateBuffs`。`WorldItem` / `AreaTransition` 是實體型別標記，而非真正的元件。所有槽位都在 `ComponentAddresses` 上有對應的 `HasX()` 述詞。

針對可變長度資料元件的集合式讀取器：

```cpp
auto buffs  = ctx()->Components.EnumerateBuffs(e.Components.Buffs);            // std::vector<Buff>
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);     // std::vector<ActiveSkill>
auto stats  = ctx()->Components.EnumerateStats(e.Components.Stats);            // std::vector<StatEntry>
auto mods   = ctx()->Components.EnumerateItemMods(e.Components.Mods);          // std::vector<Mod>
auto mmods  = ctx()->Components.EnumerateMonsterMods(e.Components.OMP);        // std::vector<MonsterMod>
```

便利輔助函式（一次性使用——內部會為你呼叫 `Read*`）：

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

**在生成時偵測怪物的詞綴** —— `EnumerateMonsterMods` 直接從怪物的 `ObjectMagicProperties` 元件（`Components.OMP`）讀取其骰出的詞綴，因此你可以在怪物出現的瞬間就辨識它——在任何相關增益（例如 `abyss_lightless_well_immune_XX`）被套用*之前*。每個 `MonsterMod` 提供 `Id` / `Name` / `Metadata`（Mods.dat 的欄位）以及 `Hash16` / `Hash32`：

```cpp
bool HasAmanamuMod(const PluginSDK::Entity& e) {
    if (!e.Components.HasOMP()) return false;
    for (const auto& mod : ctx()->Components.EnumerateMonsterMods(e.Components.OMP)) {
        if (mod.Id == "MonsterAbyssLightlessFaction1") return true;   // 最穩定的鍵
        if (mod.Hash32 == 0xBFDA2A36) return true;
        if (mod.Metadata == "Metadata/Monsters/MonsterMods/LeagueAbyss/LightlessWells") return true;
    }
    return false;
}
```

每個傳回結構上的 `Valid` 旗標讓你無需例外即可處理"元件位址為 0 / 讀取失敗"的情況。如果你已經取得了父結構（`Life`、`Mods` 等），請直接存取其欄位，而不要再呼叫輔助函式——輔助函式每次都會重新讀取元件。

**區分地面效果** —— 許多地面效果共用同一個實體路徑 `Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect`，因此僅憑路徑無法區分「感電地面」和「燃燒地面」。`ReadGroundEffect` 解析該實體的 `GroundEffect` 元件及其 `groundeffects.datc64` 行。傳入**實體位址**（`GroundEffect` 元件不在 `Components` 中，宿主會替你解析——與 `ReadPathfinding` 的慣例相同），然後透過 `TypeId` 進行比對，這是穩定的、與修補程式無關的鍵：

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

`GroundEffect` 結構：

| 欄位 | 含義 |
|---|---|
| `Valid` | 若實體沒有 `GroundEffect` 元件或讀取失敗則為 `false` |
| `TypeId` | `groundeffecttypes` Id —— 用於比對的穩定鍵（如 `ShockedGround`） |
| `Radius` | 效果半徑（世界單位）；變體未設定時為 `0` |
| `EndEffect` | 結束行為：`fadeout` / `close` / `end` |
| `BuffVisual1` | `buffvisuals` Id（如 `ground_fire_burn_white`）；未設定時為空 |
| `BuffVisual2` | `buffdefinitions` Name（如 `ground_tar_gold`）；未設定時為空 |
| `AoFile` | 首個 `.ao`/`.aoc` 視覺路徑；無時為空 |
| `GroundEffectsRowAddr` / `GroundEffectTypesRowAddr` | 原始 dat 行指標（工作階段內穩定），用於進階交叉引用 |

效果的世界座標來自實體本身（`Entity.WorldX/Y/Z`，或 `Render`/`Positioned` 元件），因此不在結構中重複儲存。`ReadGroundEffect` 每次呼叫都會重新讀取，請按掃描間隔快取結果。在此 API 加入之前建置的宿主上，該函式傳回無效的 `GroundEffect`（它位於 SDK v6 只增尾部，已做空值檢查）。

### ActiveSkill 欄位

`EnumerateActiveSkills(actorAddr)` 為實體 `Actor` 上每個已授予/已鑲嵌的技能各傳回一個 `ActiveSkill`。除 `Name` 外，該結構還攜帶冷卻狀態以及一個已解碼的寶石/插槽描述符：

| 欄位 | 含義 |
|---|---|
| `Name` | 技能內部名稱 |
| `CurrentSize` / `TotalUses` / `UseStage` | 階段/使用次數計數器（原始值） |
| `CastType` | 原始施法型別 id |
| `TotalCooldownMs` | 完整冷卻時長，單位毫秒 |
| `CanBeUsed` | 宿主的"目前可用"旗標 |
| `MaxUses` | 該技能擁有的冷卻充能數（`0` = 不受冷卻約束） |
| `TotalActiveCooldowns` | 目前處於冷卻中的充能數。當 `MaxUses > 0` 時，**剩餘可用次數 = `MaxUses - TotalActiveCooldowns`**。 |
| `GrantedEffectsPerLevelAddr`, `ActiveSkillsDatAddr`, `GrantedEffectStatSetsPerLevelAddr`, `SkillDetailsAddr` | 原始 DAT 行位址——傳給 `ctx()->Memory.Read*` 以取得更深層的技能資料。 |
| `EquipmentInfoPacked` | 原始的寶石/插槽打包字（解碼結果見下方 `Equipment`）。 |

該打包字已為你解碼進 `skill.Equipment`：

| `Equipment` 欄位 | 含義 |
|---|---|
| `GemNameHash` | 高 16 位——寶石身份雜湊 |
| `InventorySlot` | 寶石所在的裝備槽位（從 1 開始編號） |
| `LinkIndex` | 該物品內的連結組索引 |
| `SocketIndex` | 該連結組內的插槽索引 |
| `UnknownFlag` / `CanBeOnPlayerItem` | 剩餘旗標位元（位元佈局見 `PluginSDK.h`） |

```cpp
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);
for (const auto& s : skills) {
    if (s.MaxUses > 0) {
        int remaining = s.MaxUses - s.TotalActiveCooldowns;
        ctx()->Log.Info((s.Name + ": " + std::to_string(remaining) +
                         "/" + std::to_string(s.MaxUses) + " charges").c_str());
    }
    // s.Equipment.LinkIndex / s.Equipment.SocketIndex —— 寶石所在的位置
}
```

### 單個技能的已評估屬性與 DPS（`EnumerateSkillStats`）

`EnumerateSkillStats(skillDetailsAddr)` 暴露的是遊戲引擎自身對單個技能的已評估屬性容器——包括遊戲內技能面板所顯示的 DPS 系列屬性。請傳入**同一幀**內某次 `EnumerateActiveSkills` 結果中的 `ActiveSkill::SkillDetailsAddr`（技能位址會在跨幀/跨區域切換後過期；過期位址會安全地傳回空向量，在此 API 加入之前建置的宿主上同樣如此）。

每個傳回的 `SkillStatEntry` 為 `{SetIndex, StatId, Value}`：

- **`SetIndex 0` 是該技能的目前上下文屬性集**——每個技能都有，具有持久性（面板關閉後依舊保留），是技能面板 DPS 行資料的準確來源。
- 後續的集合是該技能按部分劃分的屬性集——對於召喚/指揮類技能，隨從一側的屬性就存放在這裡。
- `StatId` 是 **Stats.dat 行索引 + 1**（引擎在執行階段使用的屬性鍵；`0` 是遊戲用於表示"無屬性"的哨兵值）。屬性名稱需要透過匯出 `Stats.dat` 來解析。
- `Value` 是原始 `int32`；許多 DPS 系列屬性採用 ×100 定點數表示。

常用的執行階段 id：

| StatId (PoE2 1.0.1) | 屬性（Stats.dat 行 + 1） | 縮放 |
|---|---|---|
| 690 | `hundred_times_attacks_per_second` | ×100 |
| 691 | `hundred_times_damage_per_second` | ×100 |
| 694 | `hundred_times_casts_per_second` | ×100 |
| 1965 / 1966 | `hundred_times_average_damage_per_hit` / `..._per_skill_use` | ×100 |
| 693 | `base_spell_cast_time_ms` | ms |
| 2063 | `skill_show_average_damage_instead_of_dps` | 旗標 |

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

需要注意的幾點：

- **DPS 系列屬性是虛擬的。** 引擎透過回呼計算這些屬性（`DPS = rate/100 × avg damage`），並且只為它實際顯示過的上下文儲存結果。目前上下文屬性集攜帶的是遊戲本身最後一次評估出的數值；其他上下文（灌注提示頁籤、武器切換預覽等）只在滑鼠懸停時臨時評估，無法持久讀取。因此在擁有動態傷害增益的怪物身上，數值可能會比即時提示框落後幾個百分點——遊戲自身的技能清單和提示框之間也是同樣的不一致。
- **隨從的 DPS 記錄在隨從自己身上。** 召喚類技能自身的屬性集只描述召喚物本身；提示框中"Basic Attack"數值來自隨從實體的 `Actor` 元件——需走訪實體清單找到友方怪物，再對其攻擊技能呼叫 `EnumerateActiveSkills(minion.Components.Actor)` → `EnumerateSkillStats(...)`。
- `EnumerateActiveSkills` 對每個技能名都會傳回**兩條記錄**（對應不同的評估上下文，例如武器組）——如果你要查詢特定屬性，兩條都需要查詢。

### 實體欄位

每個 `Entity`（包括 `snap.Player` 以及 `snap.Entities` 中的成員）都攜帶相同的欄位集合：

| 群組 | 欄位 |
|---|---|
| Identity | `Id`、`Address`、`EntityDetailsAddress`、`RenderComponentAddress`、`IsValid` |
| Classification | `EntityType`、`EntitySubtype`、`EntityState`、`Rarity`、`Reaction`、`Zone`（`NearbyZone`：InnerCircle≈60 / OuterCircle≈120 / Far）|
| Position | `GridPositionX`、`GridPositionY`、`TerrainHeight`、`WorldX/Y/Z`、`ModelBoundsZ` |
| Quick vitals | `CurrentHP`、`MaxHP`、`CurrentES`、`MaxES`（當你只需要總量時，可避免一次 `ReadLife`）|
| Strings | `Path`（`std::wstring`，`Metadata/...`）、`PlayerName`（`std::wstring`）、`TgtPath`（`std::string`，保留，始終為空）|
| State | `IsSleeping`、`IsChestOpened` |
| Components | `Components`（`ComponentAddresses` 子結構）|

### 關注特定實體

如果你需要跨幀追蹤某一個實體（例如玩家正在開啟的箱子），又不想每幀掃描完整的實體清單，請依 id 查詢：`GetWatchedComponents(id)` 對宿主目前清單中的任何實體都會回答，無論是否已關注；實體不在清單中時傳回 `std::nullopt`。實體離開清單後，沒有任何機制能讓它保持可讀，因此請每幀重新查詢，絕不要保留位址。`Watch(id)` 不會固定任何東西：它只標記這個 id，之後 `IsWatched(id)` 會告訴你宿主是否見過該實體處於活動狀態（awake）。實體離開後，這個答案仍為 `true`，直到呼叫 `Unwatch(id)` 或遊戲中斷附加為止；這些標記由所有外掛共用。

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

`FindById(id)` 用於一次性查詢，傳回 `std::optional<Entity>`；`GetPlayer()` 始終傳回本地玩家。

### 地面物品（WorldItem 容器）

掉落在地面上的物品在 `snap.Entities` 中以路徑 `Metadata/MiscellaneousObjects/WorldItem` 的 `EntityType::Item` 實體形式出現。它們是**容器實體** — 它們不直接攜帶 `Mods` / `Base` / `Stack` / `Sockets`。真實的物品實體位於一次間接引用之外。

要將內部物品實體作為常規 `Entity` 快照取得，請使用 `Entities.GetWorldItemInner`：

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

`GetWorldItemInner` 僅對真正的 WorldItem 容器成功 — 使用背包物品位址呼叫會傳回 `std::nullopt`。如果您希望取得與背包物品相同的資料形態（無需手動走訪元件），下一節中的 `Inventory.ReadItem*` 系列會透明地自動解析 WorldItem 容器。

---

## 8. 背包

`ctx()->Inventory.Scan(inventoryId)` 觸發宿主側的重新掃描。使用 `-1` 掃描所有背包。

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

每個 `Inventory` 同時暴露一個 `Grid` 結構，描述該背包在螢幕上的繪製位置：

```cpp
if (inv.Grid.Valid) {
    float originX = inv.Grid.GridScreenX;
    float originY = inv.Grid.GridScreenY;
    float cell    = inv.Grid.CellSize;
    // Slot (x, y) screen-space top-left = (originX + x*cell, originY + y*cell)
}
```

按 ID 取得單個背包（回傳的結構中 `Items` 已經填充好）：

```cpp
PluginSDK::Inventory backpack = ctx()->Inventory.Get(/*inventoryId=*/1);   // 1 = MainInventory1, the 12x5 backpack
```

如果只想要物品清單而不需要包裝結構：

```cpp
std::vector<PluginSDK::InventoryItem> items = ctx()->Inventory.GetItems(1);
```

常用 id：`1` 為主背包（`MainInventory1`，12x5），`12` 為藥劑腰帶，`13` 為游標上的物品（`Cursor1`），`10001` 為當前開啟的儀式商店（"Favours" 視窗，`"RitualShop"`），`10002` 為當前開啟的公會倉庫頁（見下文），`10003` 為 NPC 商店當前開啟的標籤頁（見下文；只能按 id 取得，永遠不會出現在 `GetAll()` 中），`10004` 為寶箱當前開啟的物品視窗（見下文；只能按 id 取得，永遠不會出現在 `GetAll()` 中），`10100` 至 `10163` 為玩家自己的商人商店的標籤頁（見下文；只能按 id 取得，永遠不會出現在 `GetAll()` 中）。自己的倉庫頁在其面板可見時會以額外的 id 出現。清單僅在 `Scan` 之後重新整理：請在一到兩幀（≥ 60 ms）之後讀取，並預期在宿主的製作自動化執行期間外掛掃描會被跳過（它會使 `ctx()->Game.IsHostAutomationActive()` 為 true，§6）。

`PluginAbi.h` 為保留 id 提供了名稱：`PSDK_INVENTORY_ID_RITUAL_SHOP`（`10001`）、`PSDK_INVENTORY_ID_GUILD_STASH`（`10002`）、`PSDK_INVENTORY_ID_NPC_SHOP`（`10003`），以及 `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST`（`10100`）與 `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT`（`64`）。請使用名稱而不是數字。物品容器 `10004`（見下文）在 `PluginAbi.h` 中尚無名稱：請使用數字。

### 公會倉庫——保留 id `10002`

目前開啟的**公會倉庫頁**會以保留 id `PSDK_INVENTORY_ID_GUILD_STASH`（`10002`）發布為一個單獨合成的背包，其 `GetName()` 傳回 `"GuildStash1"`。遊戲自己的玩家背包清單中並不存在公會倉庫頁，因此這是存取它的唯一途徑，也是在存入或取出之前，把公會儲存空間與玩家個人倉庫頁區分開來的方法：

```cpp
for (const auto& inv : ctx()->Inventory.GetAll()) {
    if (PluginSDK::IsGuildStashInventory(inv)) {
        // The OPEN guild tab: full grid + items, same layout as any other inventory.
    }
}
```

約定細節：

- **一個 id 涵蓋整個公會倉庫。** 遊戲只會實體化*被選中*的公會倉庫頁，因此切換標籤頁時，id `10002` 會以新標籤頁的網格和物品重新發布；關閉面板則會把它從 `GetAll()`/`Get()` 中完全移除。
- 網格幾何、每個物品的螢幕矩形（包括公會特殊倉庫頁，如通貨 / 路徑石）以及所有按物品的輔助函式，與個人倉庫頁的行為完全一致。
- 這是資料層面的約定（沒有 ABI 變更，SDK 仍為 v6）：在早於公會發布機制的宿主上，該 id 就是永遠不會出現。請優先使用 `PluginSDK::IsGuildStashInventoryId(id)` / `"GuildStash"` 名稱前綴，而不要寫死該數字。

### NPC 商店——保留 id `10003`（desktop 392+）

NPC 商店（遊戲的 **"Buy or Sell"** 視窗：城鎮商人、賭博商人、玩家商人的商店）當前開啟的標籤頁，會以保留 id `10003` 發布為一個單獨合成的背包，其 `GetName()` 傳回 `"NpcShop"`。商店的商品不在遊戲的玩家背包清單中，因此這是無需懸停任何物品就能讀取商品的方法：每個物品都附帶其 `Address` 以及它在螢幕上的矩形。

```cpp
constexpr int kNpcShopInventoryId = PSDK_INVENTORY_ID_NPC_SHOP;   // 10003

// 需要商店期間請每隔幾百 ms 重新請求一次，不要每幀請求：每次掃描
// 都會走訪遊戲的 UI，而在 desktop 426 之前的宿主上，一次請求會取代另一個外掛等待中的請求。
if (now - lastShopScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kNpcShopInventoryId);   // 非同步：讀取結果會在一到兩幀之後到達
    lastShopScan = now;
}
PluginSDK::InventorySnapshot shop = ctx()->Inventory.ReadSnapshot(kNpcShopInventoryId);
if (shop.Ready && shop.Value.Grid.Valid) {
    for (const auto& item : shop.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH：物品在螢幕上的矩形
        // item.SlotX / SlotY / Width / Height：物品在該標籤頁網格中所佔的格子
        // ctx()->Inventory.ReadItemMods(item.Address)：物品的詞綴（請快取，見下文）
    }
}
```

約定細節：

- **只能按 id、按需取得。** `Get(10003)`、`GetItems(10003)` 和 `ReadSnapshot(10003)` 會回應它；`GetAll()` 永遠不會列出它（走訪 `GetAll()` 的外掛會把任何不是玩家背包的網格當成開啟的倉庫，而在商人的商品上 Ctrl+點擊就會把它買下）。宿主會在你呼叫 `Scan(10003)` 時讀取商店，在你最後一次呼叫後的 5 秒內，於每一次完整掃描中也讀取它（無論是宿主自己的還是其他外掛的），並在這段時間內，只要 `10003` 已經發布，於其他背包的掃描中也讀取它；一旦 5 秒內沒有任何一方請求，下一次完整掃描就會將它移除。因此在繪製期間請持續呼叫 `Scan(10003)`（每 250–1000 ms 一次）。
- **只發布開啟的標籤頁。** 遊戲會把視窗的每個標籤頁都保留在記憶體中，宿主發布的是螢幕上顯示的那一頁。切換標籤頁時，`10003` 會以新標籤頁的物品重新發布。
- **關閉視窗。** 只有掃描會改變讀取結果。視窗關閉之後，`Scan(10003)` 或完整的 `Scan(-1)` 會移除 `10003`；對其他背包的掃描則會為 `Get` / `GetItems` 保留最後一次讀取的結果，其 `Grid.Valid == false`、每個 `ScreenValid == false`，且背包本身的 `Address` 為 0，此時 `ReadSnapshot(10003)` 不是 `Ready`。在任何掃描執行之前，最後一次讀取的結果會原封不動地保留，仍為 `Grid.Valid`：這就是你在繪製期間要持續掃描的原因。當視窗開啟但沒有顯示標籤頁網格時（畫面上正顯示一筆交易、讀取時正好切換標籤頁到一半），最後一次讀取的結果也會以同樣的方式保留，處於螢幕之外的狀態。
- **每個物品都有自己的矩形。** 商店網格是均勻的，網格計算由宿主替你完成：在 `Grid.Valid` 為 `true` 的讀取結果中，每個物品的 `ScreenValid` 都為 `true`（對其他均勻網格它保持 `false`，你要使用上文的 `Grid`）。
- **詞綴。** `item.Address` 適用於所有 `ReadItem*` 呼叫以及 `ReadItemMods`。商人的一般商品帶有詞綴；賭博商人的商品則沒有（遊戲在購買之前並不知道它們），因此在那裡 `ReadItemMods` 會傳回空清單。物品的詞綴請只讀取一次，而不要每幀讀取，並以 `item.Address` 連同 `item.Path`、`SlotX` 和 `SlotY` 為鍵保存；當 `10003` 消失或區域變更時請將它們丟棄，因為商店補貨之後遊戲會重複使用物品位址。
- 這是資料層面的約定（沒有 ABI 變更，SDK 仍為 v6）。較舊的宿主永遠不會發布該 id，其 `GetName(10003)` 會傳回 `"Inventory_10003"`，外掛可據此判斷自己執行在哪個宿主上。

### 物品容器——保留 id `10004`（desktop 415+）

寶箱當前開啟的物品視窗（遊戲的 `GenericItemContainer`；例如顯示 **"Take 1 item"** 的獎勵寶箱 **"War Spoils"**）會以保留 id `10004` 發布為一個單獨合成的背包，其 `GetName()` 傳回 `"ItemContainer"`。寶箱的物品不在遊戲的玩家背包清單中，因此這是無需懸停任何物品就能讀取它們的方法：每個物品都附帶其 `Address` 以及它在螢幕上的矩形。

```cpp
constexpr int kItemContainerInventoryId = 10004;   // 尚無 PSDK_INVENTORY_ID_* 名稱

// 繪製期間請每隔幾百 ms 請求一次，不要每幀請求；你本來就會執行的完整 Scan(-1) 也會讀取它。
if (now - lastChestScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kItemContainerInventoryId);   // 非同步：讀取結果會在一到兩幀之後到達
    lastChestScan = now;
}
PluginSDK::InventorySnapshot chest = ctx()->Inventory.ReadSnapshot(kItemContainerInventoryId);
if (chest.Ready && chest.Value.Grid.Valid) {
    for (const auto& item : chest.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH：物品在螢幕上的矩形
    }
}
```

約定細節：

- **只能按 id 取得。** `Get(10004)`、`GetItems(10004)` 和 `ReadSnapshot(10004)` 會回應它；`GetAll()` 永遠不會列出它（走訪 `GetAll()` 的外掛會把任何不是玩家背包的網格當成開啟的倉庫，而在寶箱視窗中 Ctrl+點擊就會把該物品拿走）。宿主會在你呼叫 `Scan(10004)` 時讀取該視窗；與 NPC 商店不同，只要視窗開著，每一次完整掃描都會讀取它，不論該掃描是誰請求的（宿主自己或任何外掛）；只要 `10004` 已經發布，對其他背包的掃描也會重新讀取它。如果你自己不執行完整掃描，請在繪製期間持續呼叫 `Scan(10004)`（每 250–1000 ms 一次）。
- **關閉視窗。** 只有掃描會改變讀取結果。視窗關閉之後，`Scan(10004)` 或完整的 `Scan(-1)` 會移除 `10004`；對其他背包的掃描則會為 `Get` / `GetItems` 保留最後一次讀取的結果，其 `Grid.Valid == false`、每個 `ScreenValid == false`，且背包本身的 `Address` 為 0，此時 `ReadSnapshot(10004)` 不是 `Ready`。在任何掃描執行之前，最後一次讀取的結果會原封不動地保留，仍為 `Grid.Valid`。
- **每個物品都有自己的矩形。** 寶箱的網格是均勻的（War Spoils 為 12x12），因此在 `Grid.Valid` 為 `true` 的讀取結果中，每個物品的 `ScreenValid` 都為 `true`。
- **詞綴。** `item.Address` 適用於所有 `ReadItem*` 呼叫以及 `ReadItemMods`。當 `10004` 消失或區域變更時，請丟棄你以 `item.Address` 為鍵保存的內容：遊戲會重複使用物品位址。
- 這是資料層面的約定（沒有 ABI 變更，SDK 仍為 v6）。較舊的宿主永遠不會發布該 id，其 `GetName(10004)` 會傳回 `"Inventory_10004"`，外掛可據此判斷自己執行在哪個宿主上。

### 商人標籤頁——保留 id `10100+`（desktop 395+）

玩家自己的商人商店的標籤頁，也就是玩家藏身處裡的商人 Ange 的 **"Manage Shop"** 視窗中的標籤頁，會以保留 id `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k`（`10100 + k`，k 從 0 到 `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT - 1` = 63）發布為合成的背包，每一頁的 `GetName()` 都傳回 `"MerchantTab"`。已載入的標籤頁在視窗關閉之後仍然可以讀取，因此外掛無需懸停任何物品，就能顯示玩家上架的物品以及它們的價格和鎖定狀態（`ReadItemListing`，見下文）。

```cpp
// 顯示標籤頁期間請每 250-1000 ms 請求一次，不要每幀請求。
if (now - lastMerchantScan >= std::chrono::milliseconds(500)) {
    ctx()->Inventory.ScanMerchantTabs();   // 非同步：讀取結果會在一到兩幀之後到達
    lastMerchantScan = now;
}
for (int k = 0; k < PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT; ++k) {
    const int id = PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k;   // k 不是標籤頁在螢幕上的編號
    PluginSDK::InventorySnapshot tab = ctx()->Inventory.ReadSnapshot(id);
    if (!tab.Ready) continue;                      // 尚未載入，或最近 5 秒內沒有人請求
    if (tab.ScanStamp == lastStamp[k]) continue;   // 自上次讀取此標籤頁以來沒有新的結果
    lastStamp[k] = tab.ScanStamp;
    for (const auto& item : tab.Value.Items) {
        // 現在就用這次掃描的位址讀取：每當上架資訊改變時，
        // 遊戲都會替換上架物品的實體。
        PluginSDK::ItemListing listing = ctx()->Inventory.ReadItemListing(item.Address);
        // 以 (id, item.SlotX, item.SlotY, item.Path) 為鍵保存結果，永遠不要以 item.Address 為鍵。
        // item.ScreenValid：此標籤頁顯示在螢幕上期間的 item.ScreenX / ScreenY / ScreenW / ScreenH
    }
}
```

約定細節：

- **只能按 id、按需取得。** `Scan(id)`、`Get`、`GetItems` 和 `ReadSnapshot` 接受商人 id；`GetAll()` 永遠不會列出它們。在上架物品上 Ctrl+點擊會把它從商店中取下，因此永遠不要把商人標籤頁當成倉庫。可用 `PluginSDK::IsMerchantTabInventoryId(id)` 判斷該範圍。
- **只在你自己的藏身處，只有玩家顯示過的標籤頁。** 玩家進入藏身處後，第一次在 Manage Shop 視窗中顯示某個標籤頁時，遊戲才會載入該標籤頁的物品；在那之前該標籤頁是不存在，而不是空的。請讓玩家打開 Manage Shop 並把每個標籤頁各點擊一次。離開藏身處會讓所有標籤頁消失，回來之後每一頁都需要重新顯示。已載入的標籤頁在視窗關閉時仍然可以讀取。
- **數字 k 不是標籤頁在螢幕上的編號**，這些 id 也不代表標籤頁在螢幕上的順序。請像上面那樣探查整個範圍。
- **持續請求。** 只有在最近 5 秒內有外掛請求過商人標籤頁時，標籤頁才會被發布，而且每次發布都會重新讀取該標籤頁：即使視窗關閉，遊戲也可能替換上架物品的實體。超過 5 秒的讀取結果對 `Get`、`GetItems` 和 `ReadSnapshot` 而言等同於不存在，即使已經沒有任何掃描在執行。因此在顯示期間請每 250–1000 ms 持續請求。
- **多個標籤頁：`ScanMerchantTabs()`。** `ScanMerchantTabs()` 是讓多個標籤頁保持發布的唯一方式：它會先請求第一個 id，藉此告訴宿主有外掛需要商人標籤頁，再請求一次完整掃描，由完整掃描讀取每個已載入的標籤頁。對單一商人 id 呼叫 `Scan(id)` 只會讀取該標籤頁，其他標籤頁會在 5 秒內消失；它只適合只顯示單一標籤頁、且已讀到該標籤頁為 `Ready` 的外掛。同一幀內的兩個 `Scan(id)` 請求會互相取代（desktop 426 之前的宿主只保留一個等待中的請求），因此 `Scan(10100); Scan(10101);` 只會讀取 `10101`。不要為了找出已載入的標籤頁，用 `Scan(id)` 每幀一個地逐一探測這 64 個 id：每次掃描都會走訪遊戲的整個 UI 樹。
- **物品位址會改變。** 每當遊戲更新上架資訊時（物品上架、短暫的編輯寬限期結束、鎖定結束），都會替換上架物品的實體。請以標籤頁 id + `SlotX` / `SlotY` + `Path` 為鍵保存資料，永遠不要以 `Address` 為鍵，並且只把最近一秒內掃描所得的 `Address` 傳給 `ReadItemListing`、`ReadItemGrantedSkills` 及其他 `ReadItem*` 呼叫。
- **只有在螢幕上才有矩形。** `Grid.Valid`，以及每個物品的 `ScreenValid` 和 `ScreenX` / `ScreenY` / `ScreenW` / `ScreenH`，只有在該標籤頁的網格顯示在螢幕上時才會設定。這個網格的格子不一定是正方形：請使用物品自己的矩形，而不是 `Grid.CellSize`。
- 這是針對這些 id 的資料層面約定（沒有 ABI 變更，SDK 仍為 v6）。較舊的宿主永遠不會發布它們，其 `GetName(10100)` 會傳回 `"Inventory_10100"`。在這些 id 出現之前的宿主會以負數 id 在 `GetAll()` 中列出已載入的標籤頁：請不要依賴它們。

### 讀取上架資訊（`ReadItemListing`）（desktop 395+）

`ReadItemListing(item)` 從遊戲讀取一個物品的上架資訊：物品上的備註、該備註中的價格，以及物品的鎖定狀態。每次呼叫都會重新讀取遊戲（不做任何快取），可從任何執行緒呼叫。`item` 是最近一秒內掃描所得的背包物品 `Address`，或地面上的 WorldItem。

```cpp
PluginSDK::ItemListing l = ctx()->Inventory.ReadItemListing(item.Address);
if (!l.Supported) {
    // 較舊的宿主：沒有這個呼叫。
} else if (l.Status == 1) {
    if (l.HasPrice) {
        // "~b/o 75 divine"：l.PriceKind == PSDK_LISTING_PRICE_BO，l.Amount == 75.0，l.Currency == "divine"
    }
    if (l.Locked) {
        // 遊戲顯示了鎖頭。l.LockUntilUnix 是它消失時間的估計值。
    }
} else if (l.Status == -2) {
    // 宿主目前無法讀取遊戲記憶體：稍後再請求。
}
```

| `ItemListing` 欄位 | 含義 |
|---|---|
| `Supported` | 在比此呼叫更舊的宿主上為 `false`（可事先用 `HasItemListing()` 得知） |
| `Status` | `1` 已讀取（沒有備註的物品也是）；`-1` 無法讀取（該位址已經沒有物品，或是宿主不信任的值）；`-2` 宿主目前無法讀取遊戲記憶體（沒有遊戲，或尚無此遊戲版本的遊戲資料）：請稍後再請求。其他欄位只有在 `1` 時才會填入 |
| `HasNote` / `Note` | 物品帶有備註；`Note` 是完整的備註，UTF-8 |
| `PriceKind` | 備註的第一個詞，比較時不區分大小寫：`PSDK_LISTING_PRICE_BO`（`~b/o`）、`PSDK_LISTING_PRICE_PRICE`（`~price`）、`PSDK_LISTING_PRICE_ABO`（`~a/b/o`）、`PSDK_LISTING_PRICE_EABO`（`=a/b/o`）、`PSDK_LISTING_PRICE_SKIP`（`~skip`，永遠不是價格）、`PSDK_LISTING_PRICE_NONE`（沒有備註，或是其他詞） |
| `HasPrice` / `Amount` / `Currency` | 備註中含有價格：`Amount` 大於 0，且不一定是整數（`5.5`、`1/2` = 0.5）；`Currency` 是備註中所寫的通貨代碼（見下文） |
| `Locked` / `LockUntilUnix` | 遊戲在物品上顯示了鎖頭；`LockUntilUnix` 是鎖定結束的時間（unix 秒，0 = 無），為估計值（見下文） |
| `EditGrace` | 遊戲將此上架標記為處於改價之後、鎖定開始之前的短暫編輯寬限期 |
| `Secured` | 遊戲將此上架標記為已被買家保留 |
| `CannotRemove` | 遊戲將此上架標記為賣家目前無法取出 |

- **鎖定結束時間是估計值。** `Locked` 反映遊戲的鎖頭。遊戲伺服器會以一次更新解除鎖定，有時會早於 `LockUntilUnix`；結束時間已過卻仍為 `Locked`，表示該更新尚未到達。請在下一次掃描之後重新讀取上架資訊，而不要精確到秒地倒數。
- **`EditGrace`、`Secured` 和 `CannotRemove`** 反映遊戲在上架資訊上保存的標記。請把它們當作遊戲提供的提示來顯示：是否允許玩家改價或取出物品，由遊戲決定。
- **通貨代碼。** `Currency` 是備註中所寫的代碼，例如 `"divine"`：請比對字串，沒有數字形式的通貨 id。手動輸入的備註可以寫任何由 1 到 31 個 ASCII 字元組成的詞，因此請把不認得的代碼視為未知。撰寫本文時遊戲自身價格清單中的代碼，依其順序如下：

| 代碼 | 通貨 |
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

- **原始呼叫。** `HostAbi::read_item_listing(item, &abi, note, note_size)`：請先設定 `abi.size_bytes = sizeof(ItemListingAbi)`；宿主最多填入這麼多位元組，把實際填入的位元組數寫回 `size_bytes`，並且不會動到其後的位元組。備註以 NUL 結尾，並在字元邊界上截斷以便放得下；`note` 為 NULL 或 `note_size` 為 0 時，只會取得備註的完整長度 `abi.note_bytes`。傳回值與上述 `Status` 相同，當 `abi` 為 NULL 或其 `size_bytes` 未涵蓋 `flags` 時傳回 `0`。`ReadItemListing` 會替你完成這一切，並在備註超過 1 KiB 時再請求一次。

### 物品賦予的技能（`ReadItemGrantedSkills`）（desktop 395+）

有些物品會賦予技能：在數個技能中骰出其中一個的護身符、法杖、權杖。`ReadItemMods` 顯示的是背後的詞綴，而不是技能本身。`ReadItemGrantedSkills(item)` 會列出技能本身，並附上各自寶石的等級，適用於任何物品：已裝備的、在背包或倉庫頁中的、在商人標籤頁中的，或地面上的（WorldItem）。

```cpp
PluginSDK::GrantedSkillList g = ctx()->Inventory.ReadItemGrantedSkills(item.Address);
if (g.Supported && g.Status > 0) {
    for (const PluginSDK::GrantedSkill& s : g.Skills) {
        // s.Name：寶石在遊戲語言中的名稱，UTF-8（通常就是技能名稱）
        // s.Path：它的中繼資料路徑，"Metadata/Items/Gems/SkillGem..."（比較時不區分大小寫）
        // s.Level：1-40，無法讀取時為 -1
    }
}
```

- `Status`：技能的數量（依物品的順序放在 `Skills` 中）；`0` 表示物品不賦予任何技能（腰帶、大多數物品）；`-1` 無法讀取；`-2` 宿主目前無法讀取遊戲記憶體：請稍後再請求。在比此呼叫更舊的宿主上 `Supported` 為 `false`（可事先用 `HasGrantedSkills()` 得知）。
- `Name` 是寶石的名稱，通常就是技能的名稱；它可能比技能本身的名稱短（例如權杖的 "Skeletal Warrior" 對應技能 "Skeletal Warrior Minion"）。名稱以遊戲語言傳回（見下文的「在地化的物品文字」）；若需要不隨語言改變的鍵，請使用 `Path`，並以不區分大小寫的方式比較（遊戲會把某些路徑寫成小寫的 `items`）。
- 宿主無法讀取時 `Level` 為 -1；該項目的其餘部分仍然有效。
- 寶石的實體 `GemEntity` 與 `item.Address` 一樣，每當遊戲重新傳送物品時都會改變：請不要保存它。
- 每次呼叫都會重新讀取遊戲：物品的技能只需讀取一次（商人標籤頁則每次新掃描讀取一次），不要每幀讀取。
- **原始呼叫。** `HostAbi::enumerate_item_granted_skills(item, cb, userdata)` 會為每個技能走訪一個 `GrantedSkillAbi`（其字串只在回呼期間有效；`cb` 傳回 0 即停止；`cb` 為 NULL 時只計數），並傳回走訪的數量，或與上述相同的 -1 / -2。

### 「The Well of Souls」視窗（`ReadUnveilOptions`）（desktop 396+）

The Well of Souls 是揭露物品尚未揭露之詞綴的視窗：玩家把物品放進井的槽位並按下 Reveal，遊戲提供三個詞綴，玩家點選其中一個再按下 Confirm。畫面上的文字不含階級（tier）。`ReadUnveilOptions()` 會列出畫面上的選項，每個選項附上它的 Mods.dat 列、擲出的數值，以及它對槽位中物品的階級，編號方式與遊戲的進階提示框相同。每次呼叫都會重新讀取遊戲（不做任何快取），可從任何執行緒呼叫。

```cpp
// 視窗開啟期間：每秒幾次，不要每幀讀取。
if (now - lastWellRead >= std::chrono::milliseconds(250)) {
    lastWellRead = now;
    PluginSDK::UnveilOptionList offers = ctx()->Inventory.ReadUnveilOptions();
    if (offers.Supported && offers.Status > 0) {
        for (const PluginSDK::UnveilOption& o : offers.Options) {
            // o.Index：遊戲的選項編號（依顯示順序為 0、1、2）；o.Selected：被點選的那個
            // o.Id / o.Hash32 / o.Level / o.GenerationType（1 前綴、2 後綴）：它的 Mods.dat 列
            // o.Tier / o.TierCount：1 = 對槽位中物品的類別最好；0 = 無階級
            // o.ItemEntity：槽位中的物品
            std::string line = std::to_string(o.Index) + " " + o.Id + " T" + std::to_string(o.Tier);
            for (int32_t v : o.Values) line += " " + std::to_string(v);   // 擲出的原始數值
            ctx()->Log.Info(line.c_str());   // 在十字弓上為 "0 LocalAddedLightningDamageTwoHand6 T5 3 97"
        }
    }
}
```

約定細節：

- **只有畫面上的選項。** `Status`：選項的數量（依遊戲的選項順序放在 `Options` 中）；`0` 畫面上沒有（視窗已關閉、已開啟但尚未揭露，或找不到）；`-1` 無法讀取（宿主不信任的值；絕不傳回部分清單）；`-2` 宿主目前無法讀取遊戲記憶體（沒有遊戲，或尚無此遊戲版本的遊戲資料）：請稍後再請求。`-1` 可能只是暫時的（讀取時恰逢 Reveal、重新擲骰或點擊）：請保留上一份正確的清單，並在下一次輪詢時再請求。在比此呼叫更舊的宿主上 `Supported` 為 `false`（可事先用 `HasUnveilOptions()` 得知）。視窗關閉後以及下一次 Reveal 之前，遊戲仍會在記憶體中保留最後一組選項；此呼叫絕不回報它們。
- **在視窗開啟期間輪詢**，每秒最多幾次（每 250–500 ms），不要每幀輪詢。揭露動畫期間選項會逐一出現，因此數量可能在幾次呼叫之間從 1 增加到 3。每次呼叫都會從遊戲 UI 的根節點開始搜尋（如同從根節點呼叫 `FindElements`），所以只在井可能開啟的地方輪詢，並且最好不要在 `DrawUI` 中每幀呼叫。
- **以 `Index`（與 `Hash32`）識別選項**，絕不要用位址：遊戲每次 Reveal 都會建立新的選項元素，而同一件物品會再次獲得相同的詞綴。`Selected` 在玩家點選的選項上為 `true`（尚未按下 Confirm）；最多只有一個選項被選取。
- **詞綴。** `Id`、`Hash32` 與 `Level` 是它的 Mods.dat 列的 `Id`（ASCII）、`HASH32` 與 `Level`：請以 `Hash32` 或 `Id` 比對，絕不要用畫面上的文字。`GenerationType` 為 1 表示前綴，2 表示後綴，或為 3（Mods.dat 的 GenerationType 3）；任何其他類型的詞綴都會使整個呼叫為 `-1`。`AffixName` 是遊戲語言中的詞綴名稱，UTF-8（見下文的「在地化的物品文字」）。
- **`Tier`** 是遊戲的進階物品提示框（Alt）為該物品上的該詞綴顯示的數字，1 = 最好，取自 POEFixer 依類別的詞綴目錄（槽位物品所屬的類別）；`TierCount` 是該詞綴在該類別中的階級數。`0`（且 `TierCount` 為 0）表示沒有階級：沒有階級的詞綴（Amanamu、Ulaman 與 Kurgal 的巫妖詞綴每個屬性只有一列）、目錄未為此類別列出的詞綴，或未讀到槽位中的物品。遊戲更新後，階級的新舊程度與宿主的詞綴目錄相同。
- **`Values`** 是該詞綴擲出的原始屬性數值，依其屬性順序排列（最多 8 個），與 `ReadItemMods` 提供物品詞綴的方式相同："Adds 3 to 97 Lightning Damage" 為 `{3, 97}`；少數屬性在畫面上會經過換算，例如 +1.56% 暴擊率為 `156`。
- **槽位中的物品。** `ItemEntity`（每個選項上都相同）是井的槽位中的物品，宿主無法讀取時為 0（此時所有 `Tier` 皆為 0）。可將它傳給 `ReadItemMods`、`ReadItemPath` 或任何其他 `ReadItem*` 呼叫；視窗開啟期間遊戲會重新傳送物品，所以請取用最近一次呼叫的值，不要保存它。這個槽位也是一個背包，名稱為 `Unveiling1`：在 `GetAll()` 中用 `GetName(inv.InventoryId)` 找到它的 id（目前遊戲中為 34；遊戲的背包 id 可能隨更新改變，所以請依名稱尋找），然後呼叫 `Scan(id)`，並在一到兩幀之後使用 `GetItems(id)` / `ReadSnapshot(id)`（讀取期間請持續呼叫 `Scan(id)`）。這在 Reveal 之前以及視窗關閉之後也都可用：物品會留在槽位中。物品尚未揭露的詞綴透過 `ReadItemMods` 會讀成 Mods.dat 列 `VeiledPrefix` 或 `VeiledSuffix`。
- **原始呼叫。** `HostAbi::enumerate_unveil_options(cb, userdata)` 會依遊戲的選項順序，為每個選項走訪一個 `UnveilOptionAbi`（其字串只在回呼期間有效；`cb` 傳回 0 即停止；`cb` 為 NULL 時只計數），並傳回走訪的數量，或與上述相同的 0 / -1 / -2。與其他走訪結構不同，`UnveilOptionAbi` 可以在尾端擴充：它的第一個欄位 `size_bytes` 是宿主結構的大小，一個欄位只有完全落在 `size_bytes` 之內時才存在。`ReadUnveilOptions` 會替你處理：在較舊的宿主上，超出其結構的欄位會保持預設值。

### 物品詞綴：兩套 API，兩種範圍

`ComponentsService::ReadMods(addr)` 僅回傳彙總旗標（`IsCorrupted`、`IsRelic`、`IsSplit`、`IsMirrored`、`IsSynthesised`、`IsIdentified`、`Rarity`、`ItemLevel`、`RequiredLevel`、`CraftedModCount`），**不**包含按類別的詞綴清單。

要取得完整資訊（彙總 + 詞綴清單），請使用 `InventoryService::ReadItemMods(entityAddr)`：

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

其他按實體的直接讀取（當你已經持有物品位址時，比重新掃描更省）：

```cpp
int          rarity = ctx()->Inventory.ReadItemRarity(item.Address);
int          stack  = ctx()->Inventory.ReadItemStackCount(item.Address);
std::string  base   = ctx()->Inventory.ReadItemBaseTypeName(item.Address);
std::string  uniq   = ctx()->Inventory.ReadItemUniqueName(item.Address);
std::string  path   = ctx()->Inventory.ReadItemPath(item.Address);
```

**透過背包 API 讀取地面物品。** 以上所有五個 `Inventory.ReadItem*` 讀取（以及 `ReadItemMods`）同時接受背包物品位址和 WorldItem 容器位址。容器位址在讀取前會自動解析為內部物品，因此同一份外掛程式碼路徑既適用於背包中的物品也適用於地面上的物品：

```cpp
// `addr` may be either an inventory item address or a WorldItem container.
PluginSDK::ItemMods im = ctx()->Inventory.ReadItemMods(addr);
int          rarity   = ctx()->Inventory.ReadItemRarity(addr);
std::string  baseName = ctx()->Inventory.ReadItemBaseTypeName(addr);
```

如果您需要直接取得內部物品的元件位址（例如呼叫 `ctx()->Components.ReadStack(...)` 或走訪插槽），請改用第 7 節中的 `Entities.GetWorldItemInner`。

**遊戲內風格的詞綴文字 + 基礎 / 聚合屬性（v6，2026-06-24）。** 將任意屬性鍵格式化為遊戲內提示框中顯示的相同文字，並讀取物品的基礎防禦數值以及聚合的地圖/路徑石屬性：

```cpp
// 以遊戲呈現的方式渲染詞綴（"19% increased Monster Damage"）。
for (const auto& m : im.ExplicitMods) {
    std::string text = ctx()->Inventory.FormatStat(m.StatKey, m.Value0, m.Value1);
    if (!text.empty()) { /* draw `text` */ }
}

// 物品基礎防禦數值。EnergyShield 是遊戲內（計算後）的數值；
// Ward/Armour/Evasion 是物品的基礎數值。當物品
// 沒有 Armour 元件時（通貨、寶石、珠寶、路徑石等），Valid == false。
PluginSDK::ItemBaseStats bs = ctx()->Inventory.ReadItemBaseStats(item.Address);
if (bs.Valid) { /* bs.EnergyShield, bs.Ward, bs.Armour, bs.Evasion */ }

// 以屬性 id 為鍵的聚合屬性 —— 例如路徑石的物品稀有度（8103）、
// 怪物群大小（8104）、怪物稀有度（8105）、怪物效力（8106）、
// 路徑石掉落機率（8107）。
for (const auto& [statId, value] : ctx()->Inventory.ReadItemAggregatedStats(item.Address)) {
    // 自行將 statId 對映到標籤；數值為帶符號的百分比
}
```

`FormatStat` 使用宿主的 `.csd` 屬性描述集（首次使用時下載），因此在該資料準備好之前會傳回空字串——此時可改用原始 `Mod` 欄位。`ReadItemBaseStats` / `ReadItemAggregatedStats` 均接受背包物品或 WorldItem 容器位址。 請直接傳入 `Mod` 中的數值：文字會以遊戲顯示的單位呈現每個數字（`base_life_regeneration_rate_per_minute` 的 1746 會顯示為 `29.1 Life Regeneration per second`）。

**在地化的物品文字（宿主 347+）。** 基底類型和詞綴名稱以遊戲用戶端的語言傳回，編碼為 UTF-8：`InventoryItem.BaseTypeName`、`ReadItemBaseTypeName`、`Mod.AffixName`、`Base.BaseTypeName`、`Flask.BaseType`、`Charm.BaseType` 和 `MonsterMod.Name`；`Player.Name` 也是 UTF-8。在韓語用戶端上，Seal Relic 顯示為 `인장 유물`，而不是 `Seal Relic`。347 之前的宿主會把每個非 ASCII 字元都變成 `?`（`?? ??`）。`InventoryItem.UniqueName` 和 `ReadItemUniqueName` 在每種遊戲語言下都是英文：傳奇物品自己的名稱（未鑑定的按其美術圖命名），或已鑑定稀有物品的隨機名稱，因此這裡有名稱並不代表物品是傳奇。物品有這種名稱時，`Flask.Name` 和 `Charm.Name` 存放該名稱，否則存放在地化的基底類型。`Path`、`Mod.Name`、`Mod.StatKey` 和 `Mod.Id` 仍是 ASCII 識別字。請逐位元組比較這些字串，或只對 ASCII 字母做不區分大小寫的比較：對普通 `char` 呼叫 `std::tolower` 無法處理 UTF-8。`Ui.FindPanelByStringId` 同樣比較 UTF-8 形式的 id，與 `Ui.GetText` / `Ui.GetStringId` 傳回的形式相同。

`FormatStat` 始終傳回英文。`FormatStatLocalized` 以你選擇的遊戲語言傳回同樣的文字，這樣外掛就能與玩家在遊戲中看到的內容對應：

```cpp
// "Korean", "Russian", "Simplified Chinese", ... 或 "ko", "ru", "zh-CN", ...
bool pending = false;
std::string ko = ctx()->Inventory.FormatStatLocalized(m.StatKey, m.Value0, m.Value1, "Korean", &pending);
if (pending) {
    // 宿主仍在載入該語言：請在之後的幀中再次請求，不要快取空結果。
} else if (ko.empty()) {
    // 沒有文字：語言或屬性未知、宿主的 .csd 描述集載入失敗，或宿主早於 347。
}
```

語言：`English`、`French`、`German`、`Portuguese`、`Russian`、`Thai`、`Traditional Chinese`、`Simplified Chinese`、`Spanish`、`Korean`、`Japanese`（不區分大小寫），或短代碼 `en`、`fr`、`de`、`pt`/`pt-BR`、`ru`、`th`、`zh-TW`、`zh-CN`、`es`、`ko`、`ja`。`nullptr`、`""` 和 `"English"` 傳回 `FormatStat` 的文字。宿主的 `.csd` 描述集載入完成後，對某種語言的首次請求會在背景解析該語言，耗時遠低於一秒；在此之前，呼叫傳回空字串並設定 `pending`。宿主從它已經下載的 `.csd` 檔案中取文字，這些檔案包含所有語言，因此不會額外下載任何內容。遊戲從未翻譯過的屬性保留英文文字，與遊戲內一致；無法讀取其 `stat_descriptions.csd` 的宿主對所有屬性都傳回英文。從 desktop 371 起，用戶端的語言是 `ctx()->Lang.GameLanguage().csdName`（§5，"介面語言與遊戲語言"）。較舊的宿主不會偵測它：請傳入你需要的語言。例如，一個已經能識別 Highlight Items 標籤的外掛知道用戶端使用哪種語言。

### 藥劑與護符

`ctx()->Flasks` 是對功能腰帶（`Inventory[12]`）的便利檢視——它把每個藥劑/護符的充能數、啟用狀態和每次使用的消耗量打包在一起，這樣你就不必自己把 Charges 元件、玩家的 Buffs 和背包網格拼湊起來。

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

`GetFlask(slot)` / `GetCharm(slot)` 在超出範圍或不在遊戲中時傳回 `std::nullopt`；腰帶上已裝備但為空的槽位會傳回 `Valid == false` 的值。`AllFlasks()` / `AllCharms()` 始終傳回 `FlaskSlotCount()` / `CharmSlotCount()` 個項目（POE2 上分別為 2 / 3），包含空槽，因此可以按腰帶位置索引。

| `Flask` 欄位 | 含義 |
|---|---|
| `ChargesCurrent`  | 目前儲存的充能數 |
| `PerUseBase`      | 單次使用消耗的充能數（原始值） |
| `PerUseEffective` | 套用藥劑自身「增加充能使用量」詞綴後的 `PerUseBase` |
| `Usable`          | `PerUseBase > 0 && ChargesCurrent >= PerUseEffective` |
| `Active`          | 藥劑的增益目前生效中（來自玩家的 Buffs） |
| `IsLife` / `IsMana` | 藥劑類型（兩者皆為 false = 未來的功能型藥劑） |
| `Name` / `BaseType` / `Path` | 顯示名稱（傳奇名稱優先，退回基底類型）、基底類型、中繼資料路徑 |
| `EntityAddress`   | 物品實體——傳給 `ReadItemMods` 以取得詞綴清單 |
| `ModCount`        | 提示物品攜帶多少條詞綴 |

`Charm` 的欄位與其相同，但沒有 `PerUseEffective`、`Usable`、`IsLife`、`IsMana`。

**讀取詞綴清單。** 藥劑/護符的詞綴不會內嵌——`ModCount` 只是提示。要取得實際詞綴，請把 `EntityAddress` 傳給上一小節的背包詞綴讀取器：

```cpp
if (auto f = ctx()->Flasks.GetFlask(0); f && f->Valid) {
    PluginSDK::ItemMods mods = ctx()->Inventory.ReadItemMods(f->EntityAddress);
    for (const auto& m : mods.ExplicitMods) { /* m.AffixName, m.StatKey, m.Value0 */ }
}
```

**限制。** `PerUseEffective` 只套用藥劑*自身*的「增加充能使用量」詞綴。玩家全域的被動屬性 `flask_charges_used_positive_percentage` 尚未計入，因此當被動技能提高充能使用量時，`PerUseEffective` 可能偏低。`ChargesCurrent`、`Active` 和詞綴清單都是精確的。

---

## 9. UI 樹

遊戲的 UI 樹以 `uintptr_t` 元素位址的形式暴露。從一個根節點開始，走訪子節點，讀取元素欄位。

查詢已知面板的簡潔方式是使用它的控制項名稱（見下文），該名稱在每種用戶端語言中都相同。`FindPanelByStringId` 比對的則是在地化文字，而且只比對父元素的直接子元素：

```cpp
uintptr_t gameUiRoot = ctx()->Ui.GetGameUiRoot();
auto shops = ctx()->Ui.FindElements(gameUiRoot, "NPCBuyWindow", PluginSDK::UiMatchKind::ControlName,
                                    /*maxDepth*/ 2, /*visibleOnly*/ true, /*maxResults*/ 1);
uintptr_t shopPanel = shops.empty() ? 0 : shops[0];
if (shopPanel) {
    // panel is on-screen
}
```

不知道名稱時的手動樹走訪：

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

`GetStringId` 和 `GetText` 讀取同一個欄位：元素顯示的文字，以用戶端語言的 UTF-8 表示（英文用戶端上為 `Highlight Items`，韓文用戶端上為 `아이템 강조하기`）。它不是與語言無關的識別符號，因此你用來比對的 id 必須對每種用戶端語言都已知：請改為比對元素的控制項名稱（見下文），或按結構查詢元素。

> `ctx()->Sekhema.GetUiStringId()` 讀取的也是這個欄位，並在 255 位元組處截斷：`SekhemaHelper` 用它讀取試煉 HUD 的數字。在新外掛中請使用 `GetText()`。

### 控制項名稱與搜尋（`GetControlName`、`FindElements`）

許多 UI 元素還帶有一個**控制項名稱**：引擎內部對該元素的命名（`death_screen`、`respawn_button`、`NPCBuyWindow`），在所有用戶端語言中都相同。按鈕通常有控制項名稱但沒有文字；其子標籤有文字但沒有控制項名稱。沒有控制項名稱的元素回傳 `""`。

```cpp
std::string name = ctx()->Ui.GetControlName(element);   // "" when the element has none
```

`FindElements` 在某個根節點之下按廣度優先（由淺到深）搜尋以下元素：控制項名稱等於給定文字的（`UiMatchKind::ControlName`）、控制項名稱以該文字開頭的（`UiMatchKind::ControlNamePrefix`），或本地化文字等於該文字的（`UiMatchKind::StringId`）：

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

宿主為每次呼叫設定上限：`maxDepth` 被限制為 32，最多讀取 4000 個元素，每個元素最多檢視 2048 個子元素。`IsVisible()` 只檢查元素自身的旗標；`FindElements(..., visibleOnly = true)` 會檢查整條祖先鏈。請從你所知的最小根節點（一個你已經找到過的面板）開始搜尋，並且不要每幀都搜尋：搜尋整棵樹的代價是每個元素一次記憶體讀取。控制項名稱需要在執行中的遊戲裡實際取得（對每個元素呼叫 `GetControlName` 做一次 UI 傾印）；名稱等於遊戲 `.ui` 檔案中的元素 id 是一個不錯的初步猜測，但不是規則。在早於 desktop 365 的宿主上，`HasControlNames()` / `HasFindElements()` 為 false，兩個呼叫都回傳空結果。

---

## 10. 渲染與投影

三個投影輔助函式，兩個座標系統。

**透視（3D 世界 → 螢幕）** —— 與遊戲在世界中繪製物體所用的投影一致。適合名牌、除錯標記、目標指示器：

```cpp
float sx, sy;
if (ctx()->Render.WorldToScreen(e.WorldX, e.WorldY, e.WorldZ, sx, sy)) {
    ImGui::GetBackgroundDrawList()->AddCircleFilled({sx, sy}, 4.f, IM_COL32(255,0,0,255));
}
```

**等距投影（網格 → 小地圖）** —— 用於繪製在大地圖或小地圖上的雷達式疊加層。這些投影會遵循當前可見地圖的縮放、平移和旋轉：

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

對於批次計算（避免按實體呼叫函式），一次性取得變換矩陣後內嵌投影：

```cpp
PluginSDK::MapTransform t = ctx()->Render.GetLargeMapTransform();
if (t.IsVisible) {
    // dx = gx - t.PlayerGridX; dy = gy - t.PlayerGridY;
    // sx = t.CenterX + (dx - dy) * t.ScaleX;
    // sy = t.CenterY + ((z - snap.Player.TerrainHeight) * worldToGrid - (dx + dy)) * t.ScaleY;
}
// And ctx()->Render.GetMiniMapTransform() for the minimap.
```

參閱 `Plugins/Radar/src/Radar.cpp` 以取得完全基於這些呼叫建構的雷達可執行範例。

---

## 11. 地形與可行走網格

可行走網格是每格 4 bit 的位元圖，標記玩家可踏入的地形單元。宿主在每次區域切換時更新它；外掛接收一個穩定的控制代碼，該控制代碼會一直存在直到外掛釋放它（透過 RAII）。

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

`Width()` 以格為單位計數，每位元組兩格，因此一行為 `Width() / 2` 位元組。`HeightGridHandle` 具有相同的形狀，但每格儲存一個 `float`（`Data()` 是 `const float*`，並提供 `ElementCount()` 與 `SizeBytes()`）。

**不要訂閱 `OnAreaChange` 來重新整理控制代碼。** 事件在宿主工作執行緒偵測到區域變化時觸發，但新的可行走網格可能還未被解析——你會持有過期指標一兩幀。正確做法是在 `DrawUI` 中按幀輪詢：

```cpp
auto current = ctx()->Terrain.GetWalkableGrid();
if (current.Data() != m_walkable.Data()) {
    m_walkable = std::move(current);   // swap when the host re-parses
}
```

這非常輕量（一次 ABI 呼叫 + 一次指標比較）。參閱 `Plugins/Radar/src/Radar.cpp` 以取得正式版本。

其他地形存取器：

```cpp
bool  ok        = ctx()->Terrain.IsWalkable(gx, gy);
float worldZ    = ctx()->Terrain.GetTerrainHeight(gx, gy);
float worldToG  = ctx()->Terrain.GetWorldToGridConvertor();

ctx()->Terrain.EnumerateTgtLocations([](const PluginSDK::TgtLocation& loc) {
    // loc.Path, loc.TileX, loc.TileY, loc.X, loc.Y
    return true;  // continue
});
```

### 產生的房間（`GetAreaRooms`）

區域由房間（`.arm` 檔案）拼裝而成。`GetAreaRooms()` 列出當前區域中已命名的房間，並附帶每個房間的邊界和中心：這與宿主內建雷達用來比對其房間目標（`Resources/radar/room_targets.json` 中的 `RoomPattern`）的清單相同。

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

- 網格單元是 `IsWalkable`、可行走網格以及實體網格位置所使用的單位。
- `GridX` / `GridY` 是雷達房間目標的起點。雷達在繪製路徑之前會把它吸附到一個可行走的單元上；中心本身可能不可行走，因此在向它尋路之前，請以同樣的方式進行吸附。
- `IsWalkable(gx, gy)` 在具有 `GetAreaRooms` 的宿主上（`Supported == true`）能正確讀取打包的可行走網格。舊版宿主在這裡讀取的是錯誤的位元組；如果必須支援它們，請按上文所示解碼 `GetWalkableGrid()`。
- `Matches(pattern)` 套用雷達的 `RoomPattern` 規則：必須符合整個名稱，忽略 ASCII 大小寫，`*` 符合任意長度的字元序列，沒有其他萬用字元。`"*Ritual*"` 符合 `.../Rooms/Ritual_02.arm`；`"Ritual_02.arm"` 則不符合。空模式不符合任何內容。
- 不在遊戲中、載入期間以及宿主仍在讀取新區域時，`Ready == false`：此區域的房間尚不可知。不要重複使用上一個區域的清單；請在之後的幀中再次請求。已就緒的清單也可能為空。在舊版宿主上 `Supported == false`。
- 沒有資源路徑的房間不會被列出。並非每種聯盟機制在每張地圖上都是獨立的房間。

`GetAreaRooms()` 會複製每個房間（40 個房間的典型區域約 2 µs，200 個房間約 10 µs）。若只想在清單變化時複製，請保留上一次的結果，並將其 `Revision` 與 `GetAreaRoomsRevision()` 進行比較。非零修訂編號對應一個已發布的清單，在程式執行期間絕不會再用於另一個清單；只要清單尚未就緒，修訂編號就為 0。

```cpp
// PluginSDK::AreaRooms m_rooms;  (a plugin member)
if (!m_rooms.Supported || ctx()->Terrain.GetAreaRoomsRevision() != m_rooms.Revision)
    m_rooms = ctx()->Terrain.GetAreaRooms();   // Ready, Revision, Rooms
```

---

## 12. 事件

訂閱宿主發出的事件。每次 `Subscribe` 回傳一個 `Token`，之後可以傳給 `Unsubscribe`。外掛關閉期間，宿主不會呼叫它的任何回呼，但會保留它的訂閱：下一次 `OnEnable` 返回後，這些訂閱的事件會再次到來。因此，請在 `OnDisable` 中取消你在 `OnEnable` 中的訂閱。對於你從不取消訂閱的事件種類（下方的兩個附加事件），當下一次 `OnEnable` 再次訂閱該種類時，宿主會結束先前的訂閱，因此回呼不會重複。解除安裝外掛會結束所有仍未結清的訂閱。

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

四種事件型別為 `AreaChange`、`Frame`、`GameAttached`、`GameDetached`。如果你更願意建立一張分派表，也可以使用通用的 `Subscribe(EventKind, callback)`。

需要 `const_cast` 是因為 `Events` 會改變其內部 token 對映。基底類別回傳 `const Context*` 是為了防止意外修改其他服務。

### 分組管理訂閱

如果你的外掛擁有多個訂閱，`ExamplePlugin` 模式是保持啟用/停用對稱的一種簡潔方式——將 token 和計數器打包成單個狀態結構，然後將所有操作集中到一對 `SubscribeAll/UnsubscribeAll` 中：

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

完整模式參閱 `Plugins/ExamplePlugin/examples/ExampleEvents.h`。

---

## 13. OverlayService — 輸入擷取、Useless 實體與擴充實體掃描

`ctx()->Overlay` 公開三個逐外掛的請求，用於改變整個宿主的行為。宿主以你的 `this` 指標為鍵儲存每個外掛的狀態，並將其與宿主自身內建旗標（主選單可見性、AutoCraft 鎖定、宿主內建的地圖實體拾取器，以及所有其他外掛的請求）進行 OR 聚合。這些旗標在外掛停用/解除安裝時自動清除——崩潰或有缺陷的外掛無法永久將疊加層卡在異常狀態。

### SetIncludeSleepingEntities

預設情況下，`EntitiesService.Enumerate` 和 `Snapshot.Entities` 會隱藏具有 `EntityState::Useless` 狀態的實體（宿主的"休眠"過濾器，用於丟棄遠處的休眠怪物/NPC/箱子）。這可以將每幀快照的開銷控制在合理範圍內——通常一個區域內有數百個外掛不關心的 Useless 實體。

對於需要完整實體池的地圖拾取 UI 和除錯檢視器（以便使用者能夠點選尚未啟用的實體），可以關閉此過濾器：

```cpp
ctx()->Overlay.SetIncludeSleepingEntities(true);
// 此時 ctx()->Entities.Enumerate 也能看到 Useless 實體（死亡的怪物、
// 已開啟的箱子等）。它並不會讓宿主讀取遠處的實體：
// 那是下文的 SetEntityScanFlags(EntityScan::IncludeSleeping)。
```

儘管名字如此，此請求只會重新納入處於 `EntityState::Useless` 狀態的實體，並不會擴大宿主讀取的範圍。**開銷：** 啟用期間每幀快照 CPU 約增加 5–15%。除非有需要，請保持關閉。

### SetEntityScanFlags

預設情況下，宿主的實體清單包含遊戲清醒實體表（awake map，大致是玩家周圍的網路氣泡）中的實體，不含裝飾 id（`>= 0x40000000`）。只要有任一外掛請求，`SetEntityScanFlags` 就會為所有外掛擴大宿主讀取的範圍（desktop 365+；在舊版宿主上 `HasEntityScanFlags()` 為 false，呼叫無效果）：

```cpp
using PluginSDK::EntityScan;
ctx()->Overlay.SetEntityScanFlags(EntityScan::IncludeSleeping);  // + sleeping map, decoration ids
ctx()->Overlay.SetEntityScanFlags(EntityScan::StashObjects);     // keep the stash-object list (§6); implies IncludeSleeping
ctx()->Overlay.SetEntityScanFlags(0);                            // drop the request
```

- `IncludeSleeping`：實體清單還會包含遊戲的休眠實體表（`Entity::IsSleeping == true`）以及清醒實體表中的裝飾 id。Useless 實體仍需要 `SetIncludeSleepingEntities(true)`。
- `StashObjects`：`GameService::EnumerateStashObjects` 會給出結果（否則回傳 `std::nullopt`）。
- 未知位會被忽略。每次呼叫都會替換該外掛之前的旗標。

**開銷：** 在密集區域，讀取休眠實體表是宿主實體走訪中最昂貴的部分，並且每個外掛的快照都會隨之變大。只在需要時持有這些旗標（例如在城鎮和藏身處使用 `StashObjects`），並用 `SetEntityScanFlags(0)` 撤銷。

### SetWantsOverlayInput

疊加層視窗預設是**穿透點選**（`WS_EX_TRANSPARENT`）的：所有滑鼠點選都直接傳遞給下方的遊戲。對於唯讀疊加層（雷達、血量條、DPS 顯示）來說這是正確的預設行為——玩家可以正常操作遊戲，感覺不到疊加層的存在。

一旦你的外掛需要使用者**在疊加層內點選某處**——確認彈出視窗、在地圖上選擇實體、拖曳標記——預設行為就會出問題。`SetWantsOverlayInput(true)` 請求宿主開始攔截游標所在 ImGui 視窗上的滑鼠點選：

```cpp
ctx()->Overlay.SetWantsOverlayInput(true);
// ...
// 完成後（使用者已選擇、關閉彈出視窗或按下 Escape）：
ctx()->Overlay.SetWantsOverlayInput(false);
```

宿主每幀邏輯**僅**在游標位於可見 ImGui 視窗上時才攔截點選——其他位置仍保持穿透，玩家依然可以在你的彈出視窗周圍移動/攻擊/拾取。

**作用範圍（重要）：**

- **滑鼠按鍵（LMB/RMB）：** 是——受此旗標控制。
- **滑鼠位置 / 懸停：** 始終有效，與此旗標無關。懸停提示無需該旗標。
- **鍵盤：** 始終透過宿主的 WindowProc 傳達給外掛，與此旗標無關。`ImGui::IsKeyPressed(ImGuiKey_Escape)` 在任何情況下均可工作。

### 背景繪製清單注意事項——地圖拾取外掛請務必閱讀

如果你透過 `ImGui::GetBackgroundDrawList()` 繪製可點選標記（雷達/大地圖疊加層的常見做法），背景繪製清單沒有 ImGui 視窗作為支撐。宿主的命中測試走訪 `ctx->Windows`，在游標下方找不到任何內容，從而重新啟用穿透——你的標記可見但無法被點選。

解決方案：開啟一個覆蓋拾取區域的真實 ImGui 視窗，並在其中放置一個 `ImGui::InvisibleButton`。視窗是宿主命中測試的目標；InvisibleButton 為你提供用於偵測點選的 `ImGui::IsItemClicked()`。示意程式碼：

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

// 透過 ImGui::GetForegroundDrawList()（或 GetWindowDrawList()）繪製標記：
ImDrawList* dl = ImGui::GetForegroundDrawList();
ctx()->Terrain.EnumerateTgtLocations([&](const auto& tgt) {
    float sx, sy;
    if (ctx()->Render.GridToLargeMap(tgt.X, tgt.Y, 0.f, sx, sy)) {
        ImVec2 mp = ImGui::GetMousePos();
        bool hovered = std::hypot(mp.x - sx, mp.y - sy) < 12.f;
        dl->AddCircleFilled({sx, sy}, 8.f, hovered ? 0xFF00FFFF : 0xFFFFFF00);
        if (clickedThisFrame && hovered) {
            // 使用者選中了此 POI
        }
    }
    return true;
});
ImGui::End();
```

僅覆蓋拾取區域的較小視窗同樣有效——宿主不關心視窗大小，只要游標下方有視窗即可。

### 完整範例——從地圖新增 POI

```cpp
class RadarPlugin : public PluginSDK::Plugin {
    bool m_pickerMode = false;

    void DrawUI() override {
        if (!ctx()->Game.IsInGame()) return;
        ImGui::SetCurrentContext((ImGuiContext*)ctx()->ImGuiContext);

        // 熱鍵切換。鍵盤無論擷取狀態如何都會傳達給外掛，
        // 因此即使疊加層是穿透狀態，此處也能正常工作。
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
        // ... 拾取 UI（有關 ImGui::Begin + InvisibleButton 模式，
        //     請參閱上方"背景繪製清單注意事項"）
    }

    void OnDisable() override {
        // 雙保險。宿主在停用時也會清除旗標，但明確清理可確保狀態一致，
        // 即便在 OnDisable 與 PluginManager 內務處理之間有同步幀觸發。
        ctx()->Overlay.SetIncludeSleepingEntities(false);
        ctx()->Overlay.SetWantsOverlayInput     (false);
    }
};
```

### 資訊視窗：`PluginSDK::InfoWindow`（`PluginInfoWindow.h`）

顯示資訊的視窗（計數器、清單、計時器）請透過 `PluginSDK::InfoWindow` 繪製，而不是 `ImGui::Begin`（desktop 366+）。宿主會為它加上與宿主自身視窗相同的齒輪按鈕：**鎖定視窗**、**遊戲覆蓋層模式**（關閉後視窗離開遊戲，可放在使用者螢幕上的任意位置）、**重設位置**和**關閉**。宿主會在自己的檔案中分別記住視窗在遊戲內和遊戲外的位置與大小，以及是否摺疊，以你的外掛 id 和視窗 id 為鍵，因此你的外掛無需為它儲存任何位置。使用它的外掛需要 desktop 366（`tools/plugin_publish/plugins.json` 中的 `min_host_version` 366）。

```cpp
#include "../../POEFixer/plugin_sdk/PluginInfoWindow.h"

void DrawUI() override {
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
    if (!m_showList) return;
    PluginSDK::InfoWindowOptions o;
    o.id = "list";                            // 保持穩定：由 [A-Za-z0-9_.-] 組成的 1-48 個字元
    o.title = "Skill DPS";                    // 無標題欄視窗（ImGuiWindowFlags_NoTitleBar）時為 nullptr
    o.flags = ImGuiWindowFlags_AlwaysAutoResize;
    o.defaultPos = ImVec2(40, 200);
    o.legacyPos = ImVec2(m_oldX, m_oldY);     // 你之前儲存的位置：僅一次性寫入宿主的儲存
    ImGui::SetNextWindowBgAlpha(0.8f);        // 視窗級樣式放在視窗之前……
    {
        PluginSDK::InfoWindow window(ctx()->Overlay, o, &m_showList);   // 關閉按鈕會清除 m_showList
        if (window) ImGui::Text("...");
    }                                         // ……視窗到此結束：此處之後再 pop 樣式
    if (!m_showList) SaveSettings();
}
```

規則：

- 只在 `DrawUI` 中呼叫。視窗已關閉、已摺疊或本幀不顯示時，它不會繪製任何內容。
- 切勿對它呼叫 `SetNextWindowPos` 或 `SetNextWindowCollapsed`；`SetNextWindowSize` 只用於 `AlwaysAutoResize` / `NoResize` 視窗：其餘均由宿主管理。
- 視窗級樣式（`PushStyleVar`、`PushStyleColor`、`SetNextWindowBgAlpha`、`SetNextWindowSizeConstraints`）要在視窗之前推入，並在視窗結束之後彈出，不要夾在兩者之間。在遊戲之外，視窗繪製在另一個 ImGui 上下文中：視窗開啟期間，宿主會把你的外掛繫結到該上下文（`ctx()->ImGuiContext` 隨之改變），結束時再繫結回來。
- 在視窗內只往視窗本身繪製（不要用 `GetForegroundDrawList()`），並且只有在 `window.Detached()` 為 false 時，才把 `ImGui::GetIO().MousePos` 與遊戲螢幕上的位置比較。
- 保留你在遊戲內使用的滑鼠穿透旗標（`NoInputs`，或設定關閉時的 `NoMove`）：宿主只在視窗處於遊戲之外時才解除它們。
- 在早於 366 的宿主上，同樣的程式碼會在 `legacyPos` / `defaultPos` 處繪製一個普通的 ImGui 視窗，沒有齒輪按鈕。

### 生命週期與聚合

- 所有請求都是**冪等的**——連續呼叫 `Set(true)` 兩次，第二次是空操作，計數器不會重複遞增。
- 所有請求都與宿主自身狀態及所有其他外掛的請求進行 **OR 聚合**。多個外掛同時處於拾取模式可以正常共存。
- 宿主在外掛被停用時（透過 Plugins 分頁、崩潰停用或關閉）會**自動清除**該外掛的所有旗標。幀中途崩潰不會永久將疊加層卡在擷取模式——但行為良好的外掛仍應配對開/關呼叫，以在期間保持其他外掛和遊戲的響應性。
- **延遲：** Set 呼叫會同步更新旗標，但實際行為變化將在下一個宿主幀（疊加層輸入）或下一個 GameClient 工作執行緒節拍（實體過濾、實體掃描、倉庫物件清單）時生效。子幀等級，不可感知。
- 所有方法均可**從任意執行緒安全呼叫**。

### 手把輸出（`ctx()->Gamepad`）

外掛可以在遊戲自己的手把上按下按鈕（desktop 366+），方式與宿主的 AutoPot 和 Hotkeys 相同。宿主把這次按鍵疊加到玩家在遊戲所選手把（XInput 或支援的原生輸入）上的按鍵之上。它不安裝任何虛擬手把或驅動；只有當遊戲處於手把模式且遊戲自己的視窗位於前景時，按鍵才會到達遊戲。

```cpp
void OnEnable(bool) override {
    if (ctx()->Gamepad.IsSupported()) ctx()->Gamepad.RequestOutput(true);   // 在該功能開啟期間
}

// 在你自己的工作執行緒上呼叫，切勿在 DrawUI 中呼叫：Pulse 可能阻塞幾百毫秒。
void Press() {
    if (ctx()->Game.IsHostAutomationActive()) return;
    if (!ctx()->Gamepad.GetState().Ready()) return;   // 例如 KeyboardMode，或 NotInFront：焦點在另一個視窗上
    switch (ctx()->Gamepad.Pulse(PluginSDK::GamepadButton::X, 120)) {
    case PluginSDK::GamepadPulseResult::Admitted: break;   // 正在送往遊戲
    case PluginSDK::GamepadPulseResult::Refused:  break;   // 現在不行，沒有按下任何按鈕：稍後再試
    default: break;                                        // NotRequested、HostAutomation、NotEnabled……
    }
}

void OnDisable() override {
    ctx()->Gamepad.Cancel();                 // 鬆開仍按住的所有按鈕
    ctx()->Gamepad.RequestOutput(false);
}
```

規則：

- **先請求。** 在負責按鍵的功能開啟期間呼叫 `RequestOutput(true)`，而不是在每次按鍵前後呼叫：只有當有一方請求時（你的外掛、AutoPot 或 Hotkeys），宿主才會附加到遊戲的手把，並在最後一個請求停止時分離。沒有請求時，`Pulse` 回傳 `NotRequested`。`RequestOutput(false)` 會撤回請求，並鬆開你的外掛仍按住的按鈕。外掛被停用、解除安裝或崩潰時，宿主會丟棄你的請求。第一次請求會為你的外掛分配 16 個輸出槽位中的一個，該槽位在外掛被停用或解除安裝之前一直歸你的外掛所有，撤回請求後也是如此；沒有空閒槽位時，`RequestOutput(true)` 回傳 `false`（請稍後重試）。
- **按鍵會自行結束。** `Pulse(button, holdMs, holdLeftTrigger)` 按住按鈕 `holdMs`（100–9950 ms），然後鬆開。`holdLeftTrigger` 在同樣的時間內按住 LT（LT + 按鈕組合）。`Cancel()` 會鬆開你的外掛的按鍵仍按住的所有按鈕，且絕不會鬆開其他外掛或宿主的按鍵。
- **重複間隔。** 同一個按鈕被接納後，要經過它的按住時間再加約 100 ms 才能再次按下，因此一個按鈕最多每 200 ms 重複一次。在 `GetState().Status` 為 `Ready` 時，過早的按鍵會回傳 `Refused`。這些間隔只屬於你的外掛。
- **按住的按鈕會合並。** 你的外掛按住的按鈕會與玩家、AutoPot、Hotkeys 或其他外掛按下的同一按鈕合併：在它被按住期間，他們對該按鈕的按鍵不會在遊戲中產生新的按鍵。只在遊戲需要的時間內按住按鈕。
- **`Refused` 可以安全重試**：沒有按下任何按鈕。`Admitted` 表示按鍵已交給遊戲，而不是遊戲已經讀取了它。
- **宿主自動化期間不可用。** 宿主的自動化驅動遊戲輸入期間（`ctx()->Game.IsHostAutomationActive()`），`Pulse` 回傳 `HostAutomation`，並且在它開始時你的外掛仍按住的按鍵會被鬆開。
- **執行緒。** 所有呼叫都是執行緒安全的。請從你自己的工作執行緒呼叫 `Pulse` 和 `Cancel`，切勿從 `DrawUI` 呼叫。
- **遊戲的輸入模式。** 遊戲顯示手把介面時 `GetState().ControllerUi` 為 `1`，顯示滑鼠和鍵盤介面時為 `0`，不在遊戲中時為 `-1`。在滑鼠和鍵盤模式下，狀態為 `KeyboardMode`，按鍵會被拒絕：這時請傳送你自己的按鍵和點選。
- **狀態值**：`Idle`（沒有任何一方請求輸出）、`WaitingForGame`、`NoController`（遊戲沒有選擇手把）、`KeyboardMode`、`Ready`（按鍵現在可以到達遊戲）、`NotInFront`（焦點在另一個視窗上，包括 POEFixer 自己的選單視窗：按鍵會被拒絕）、`UnsupportedBuild`、`Busy`（暫時忙碌，會自行結束：宿主仍在檢查遊戲或正在完成手把輸出的變更，或者另一個 POEFixer 佔用了遊戲的手把輸出）、`Error`（會自行恢復）、`UnsupportedController`（僅早於 374 的宿主：所選手把不是 XInput）、`ForeignHook`（另一個工具在修改手把輸入）、`IncompatibleBridge`（請重新啟動遊戲）、`Unsupported`（早於 366 的宿主）。`Ready` 或 `NotInFront` 時 `GetState().Port` 是遊戲讀取的 XInput 使用者索引，否則為 `-1`。`ctx()->Game.IsForeground()` 也會把 POEFixer 自己的視窗算作遊戲；對於手把按鍵，請以 `GetState().Ready()` 為準。

原生手把沒有 XInput 索引，因此即使輸出已就緒，`GetState().Port` 仍為 `-1`。請透過 `GetState().Ready()` 或 `Status` 判斷就緒狀態，不要依賴 `Port`。原生手把支援取決於宿主和遊戲版本。
- **按鈕**：`A`、`B`、`X`、`Y`、`Start`、`Back`、`DPadUp`、`DPadDown`、`DPadLeft`、`DPadRight`、`LB`、`RB`、`LS`、`RS`（搖桿按下）、`LT`、`RT`（扳機，完全按下）。Guide 按鈕無法傳送，搖桿也永遠不會被移動。
- 在早於 366 的宿主上，`IsSupported()` 為 false，`RequestOutput` 回傳 false，`Pulse` 回傳 `Unsupported`，`GetState().Status` 為 `Unsupported`。傳送按鍵的外掛需要 `min_host_version` 366（`tools/plugin_publish/plugins.json`）。

---

## 14. Prices — 宿主載入的物品價格

宿主在背景執行緒載入市場價格，並透過 `ctx()->Prices` 向所有外掛公開。外掛**不需要**自行取得價格——內建雷達、宿主疊加層和所有外掛共享同一個價格資料庫。

- **價格來源**（預設為 poe.ninja，也可選 poe2scout）和**聯盟**由使用者在**組態 → 設定 → 價格**中選擇。外掛始終讀取該選擇，不能自行指定。
- 價格會**在程式執行期間更新**：大約每小時一次、載入失敗之後，以及使用者選擇其他來源或聯盟時立即更新。當 `ctx()->Prices.GetRevision()` 改變時，請捨棄所有保留的價格；切勿在整個工作階段保留價格。
- 所有價格均以**混沌石計價**。如果需要以其他單位顯示，可透過 `GetRates()` 取得神聖石/崇高石的換算率。

### 查詢價格

```cpp
PluginSDK::PriceResult p = ctx()->Prices.LookupPrice("Divine Orb");
if (p.found) {
    ctx()->Log.Info(("Divine Orb = " + std::to_string(p.chaos) + "c").c_str());
    // p.category — 比對到的分類（currency、fragments、runes……
    // 或某個傳奇物品分類）。適合用於區分通貨與傳奇物品的邏輯分支。
}
```

`LookupPrice` 接受物品的**顯示名稱**（通貨名稱、傳奇名稱或基底類型），在所有已載入分類中進行模糊宿主端比對。未比對到時回傳 `found == false`，所有價格欄位均為零。

| `PriceResult` 欄位 | 型別 | 含義 |
|---|---|---|
| `found`    | `bool`        | 是否比對到價格 |
| `chaos`    | `float`       | 以混沌石計的價格（規範單位） |
| `divine`   | `float`       | 以神聖石計的同等價格 |
| `exalt`    | `float`       | 以崇高石計的同等價格 |
| `category` | `std::string` | 比對到的分類（currency / fragments / runes / … / 某個傳奇分類） |

### 查詢物品（`LookupPriceByItem`）

`LookupPrice` 比對的是名稱，因此它的答案取決於你傳入的名稱：英文名稱始終有效，但你從遊戲讀到的基底類型名稱是遊戲語言的（§8）。`LookupPriceByItem`（desktop 371+）依物品自身的身分（稀有度、傳奇名稱、基底物品路徑）為其定價，因此在每種遊戲語言下給出相同的價格。未鑑定的傳奇物品依其美術圖定價。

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

- `item` 是物品實體位址：背包物品的 `Address`，或地面上 WorldItem 實體的 `Address`（宿主會讀取其中的物品）。
- `englishName`（可選）接收查價所用的英文名稱，即使該物品沒有價格也是如此。可用它比對你自己的英文物品清單，或作為不隨遊戲語言變化的快取鍵。
- 每次呼叫都會在您的執行緒上重新從遊戲記憶體讀取物品：每個物品只呼叫一次，並依實體 id 快取英文名稱，而不是每一幀都呼叫。
- `found == false` 且帶有英文名稱：物品已知，但沒有價格。`found == false` 且為 `""`：無法讀取該物品（例如它已不在原處）。
- 在早於 371 的宿主上，`CanLookupByItem()` 為 `false`，`LookupPriceByItem` 回答 `found == false` 和 `""`：在那裡請按名稱查價。

### 匯率與載入狀態

```cpp
PluginSDK::PriceRates  r = ctx()->Prices.GetRates();   // divineInChaos, exaltedInChaos
PluginSDK::PriceStatus s = ctx()->Prices.GetStatus();
if (!s.loaded) {
    // 尚未就緒（仍在載入，或所有分類均失敗）。
    // s.catsOk / s.catsPending / s.catsFailed 顯示載入器的進度。
}
```

`GetStatus().loaded` 是顯示價格前應檢查的門控條件——僅當換算率及至少第一個分類都已到達時，才會翻轉為 true。在此之前，應渲染"正在載入價格…"狀態而非零值。

---

## 15. Runeshape 裝置

`ctx()->Runeshape` 公開宿主在目前區域解析到的 **Expedition2Encounter**（"Runeshape"）裝置，以及每個配方可取得的獎勵。宿主負責完成裝置鏈遍歷和離線配方比對，外掛只需讀取結果。這正是內建雷達獎勵標籤和 NinjaPricer 的 Runeshape 視窗的資料來源——第三方外掛也可以渲染相同的資料。

```cpp
for (const PluginSDK::Runeshape& rs : ctx()->Runeshape.Runeshapes()) {
    // rs.color 為每個裝置提供獨特顏色（可用於分組/染色）。
    // rs.bestIndex 是價格最高獎勵的索引（若無則為 -1）。
    for (const PluginSDK::RuneshapeReward& rw : ctx()->Runeshape.Rewards(rs.entityId)) {
        if (rw.priced)
            ctx()->Log.Info((rw.name + " x" + std::to_string(rw.count) +
                             " = " + std::to_string(rw.totalChaos) + "c").c_str());
        if (rw.propagatingCount > 0)   // 0.5.4：延續到下一個遺蹟的符文
            ctx()->Log.Info(("  propagates: " + rw.propagatingRunes).c_str());
    }
}
```

| `Runeshape` 欄位 | 型別 | 含義 |
|---|---|---|
| `entityId`    | `uint64_t`    | 裝置實體 id——傳給 `Rewards()` |
| `color`       | `uint32_t`    | 打包 RGBA，每個裝置穩定不變（用於分組/染色） |
| `isUnique`    | `bool`        | 該裝置提供稀有物品配方 |
| `holeCount`   | `int`         | 錨點上的符文孔數 |
| `anchorName`  | `std::string` | 錨點符文名稱 |
| `rewardCount` | `int`         | 獎勵槽數量 |
| `bestIndex`   | `int`         | `totalChaos` 最高獎勵的索引，若無則為 `-1` |
| `propagatingSlots` | `std::vector<int>` | 符文孔槽索引列表，該槽中的符文會**傳遞**到下一個遺蹟（0.5.4 延續機制）；通常為 1 個，偶爾為 2 個 |

| `RuneshapeReward` 欄位 | 型別 | 含義 |
|---|---|---|
| `name`       | `std::string` | 獎勵物品名稱 |
| `count`      | `int`         | 獎勵數量 |
| `unitChaos`  | `float`       | 單件混沌石價格（來自 Prices 服務） |
| `totalChaos` | `float`       | `unitChaos × count` |
| `priced`     | `bool`        | 已找到該獎勵的價格 |
| `propagatingRunes`   | `std::string` | 此配方傳遞槽中的符文——完成配方後會延續的符文；例如 `"Power"` 或 `"Cold, Time"`；若配方未覆蓋該槽則為空 |
| `propagatingCount`   | `int`         | 此獎勵的傳遞符文數量 |
| `propagatingHasRare` | `bool`        | 任一傳遞符文為稀有（"紫色"/高價值） |

獎勵價格來自同一個 `ctx()->Prices` 資料庫，因此未定價的獎勵（`priced == false`）通常只是意味著價格尚未載入，或價格來源未收錄該物品。

**符文傳遞（0.5.4）。** 每個遺蹟隨機選擇一個符文*槽*，使該槽中的符文**延續**到下一個遺蹟（遊戲內：Runeshape Combinations 列表中醒目顯示的金冠標記）。`Runeshape::propagatingSlots` 是原始槽位列表；由於它是槽*位置*，傳遞的符文因配方而異，因此 `RuneshapeReward::propagatingRunes` 會為每個獎勵單獨解析。這正是 NinjaPricer 黃色槽位點和每獎勵標記的資料來源。

---

## 16. 輿圖面板資料

`ctx()->Atlas` 公開即時的**終局輿圖** 面板——地圖節點、每個錨點的鄰接關係、目前的 Rite 選擇以及原始資格權重——這些都由宿主側透過 GameLibrary 的輿圖偏移讀取。這正是內建輿圖疊加層和參考外掛 **ForetoldRewards** 的資料來源。一切都以 `GetPanel()` 為起點：`0` 表示 輿圖 UI 尚未建立（不在遊戲中 / 面板已關閉）。

```cpp
if (!ctx()->Atlas.GetPanel()) return;                     // atlas UI absent
for (const PluginSDK::AtlasNode& n : ctx()->Atlas.Nodes()) {
    // n.gridX / n.gridY are stable per map; n.marker / n.mapState carry UI state.
    std::string name = ctx()->Atlas.GetNodeName(n.uiAddress);  // resolve lazily
}
uint32_t seed = ctx()->Atlas.GetLineSeed();               // 0 = no Rite line
```

| 方法 | 回傳值 | 用途 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Atlas 面板位址；`0` = 面板不存在 |
| `Nodes(detail)` | `std::vector<AtlasNode>` | 所有 Atlas 節點（`gridX/Y`、`uiAddress`、`marker`、`flags`、`biome`、`mapState`）；預設 `detail` 跳過名稱——透過 `GetNodeName()` 解析 |
| `Connections()` | `std::vector<AtlasConnection>` | 每個錨點的鄰接關係（`x/y` + 最多 5 個 `neighbors`）；依賴檢視區 |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `which=0` 為已揭露的 Rite 線路地圖，`which=1` 為已選錨點（按選擇順序） |
| `GetLineSeed()` | `uint32_t` | Rite 獎勵選擇種子；`0` = 無 Rite 線路 / 面板不存在 |
| `Weights()` | `std::vector<AtlasWeight>` | 原始資格權重行（`key`、`value`） |
| `GetNodeName(uiAddress)` | `std::string` | 節點 `uiAddress` 對應的顯示名稱（未解析時為 `""`） |

按值傳遞的 `AtlasServiceAbi` 已凍結（其後已追加了另一個 HostAbi 成員），因此未來任何新的 Atlas 讀取都必須以新的 HostAbi 尾部函式形式落地——絕不能作為新的 `AtlasServiceAbi` 成員。

---

## 17. 絲克瑪試煉資料

`ctx()->Sekhema` 公開 **絲克瑪試煉** 的樓層地圖資料——靜態房間圖、本次挑戰的選擇以及每個房間的內容 FK 行——外加試煉房間所需的 StateMachine 旗標讀取。圖相關的呼叫需要明確傳入試煉面板的 UI 位址：從 `GetPanel()`（無論遊戲把它放在哪個視窗位置，宿主都會自行找到面板）開始，或使用低成本的 `ProbeFloor()` 預篩選自行執行 UI 樹 BFS。這正是參考外掛 **SekhemaHelper** 的資料來源。

```cpp
uintptr_t panel = ctx()->Sekhema.GetPanel();
if (!panel) return;                                       // not on a trial floor
PluginSDK::SekhemaFloor floor = ctx()->Sekhema.GetFloor(panel);
for (const PluginSDK::SekhemaRoom& r : ctx()->Sekhema.Rooms(panel)) {
    bool chosen = r.layer < (int)floor.choices.size() && floor.choices[r.layer] == r.index;
    // r.connections lists the room indices in the NEXT layer
}
```

| 方法 | 回傳值 | 用途 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | 宿主解析出的試煉面板；`0` = 不存在 / 手把模式 / 不在遊戲中 |
| `ProbeFloor(uiAddress)` | `int` | `uiAddress` 處 FloorData 的層數，`0` = 不是試煉樓層（低成本的 BFS 預篩選） |
| `GetFloor(panel)` | `SekhemaFloor` | 樓層頭部：`layerCount`、`roomCounts`、`choices`（每層已選索引，`0xFF`=無）、`counter` |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | 按 `(layer, index)` 順序的靜態房間圖；每個房間的 `connections` 指向下一層 |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | 每個房間的內容 FK 行，解析為 `rowId` / `rowName`（按 `tablePath` 分派） |
| `GetRoomUsedFlag(sm)` | `int` | StateMachine 已用/已關閉旗標：`1`=已用，`0`=啟用中，`-1`=不可讀 |
| `GetStateMachineValue(sm, i, out)` | `bool` | 單個 shared-state 值（每條 `define_shared_state` 記錄 8 位元組，按定義順序） |
| `GetUiStringId(uiAddress)` | `std::string` | 元素顯示的文字，與 `Ui.GetText` 是同一欄位，在 255 位元組處截斷；試煉 HUD 的數字就是這種文字 |

---

## 18. 設定持久化

慣例：`<plugin directory>/config/settings.json`。`Directory()` 回傳外掛資料夾的絕對 UTF-8 路徑；進行檔案操作時請使用 `DirectoryPath()`（UTF-8 安全的 `std::filesystem::path`，見 §3）。

對於簡單的設定，手寫一個 JSON 序列化器即可，能保持 DLL 自包含。參閱 `Plugins/Radar/src/RadarSettings.h` 取得可執行範例。骨架程式碼：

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

// 在你的外掛中 —— 傳入 DirectoryPath()（UTF-8 安全的 fs::path），而不是 Directory()：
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

對於結構化資料（巢狀物件、陣列），可在外掛資料夾中內嵌一個真正的 JSON 程式庫。宿主不強制選擇哪一個。

`SaveSettings` 會被定期呼叫（約每 60 秒），以及在停用時呼叫；你不需要自己呼叫它。

---

## 19. 日誌

```cpp
ctx()->Log.Debug("verbose detail");
ctx()->Log.Info ("normal status");
ctx()->Log.Warn ("something unexpected");
ctx()->Log.Error("operation failed");
ctx()->Log.Log  ("custom-level", "message");
```

所有四個等級都會路由到宿主的中央日誌器。訊息會出現在宿主的 Logs 標籤頁以及磁碟日誌檔案中。請在呼叫前自行格式化；宿主不接受 printf 風格的可變引數。

在內部，便利方法發出的字串是 `"Debug"`、`"Info"`、`"Warning"` 和 `"Error"`（`Warn` 對映到 `"Warning"`）。宿主橋接層做大小寫不敏感比對，因此外掛呼叫 `Log("warn", "msg")` 仍可正確路由——但便利方法更清晰。

---

## 20. 記憶體（高階用法）

直接記憶體原語。**只要可能就優先使用高層服務**——它們了解偏移、能處理 ABI 變化，並且是 SEH 安全的。直接記憶體讀取只在沒有更高層呼叫能滿足需求時才合適。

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

如果你發現自己頻繁使用這些介面，請反問一下：你需要的資料是否本應屬於更高層的服務。

---

## 21. 橋接層 / SEH 安全

宿主與外掛之間的每一次跨 DLL 呼叫，在宿主側都執行在 `__try / __except` 區塊中。一個行為異常的外掛——解參考過期指標、除零、或在 SDK 呼叫內部以其他方式觸發故障——會得到一條錯誤日誌，但宿主處理程序**不**會崩潰，遊戲繼續執行，使用者也可以繼續使用其他外掛。

但這並不意味著外掛可以馬虎。SEH 捕獲的是症狀而非根因。如果你的外掛每一幀都觸發故障，使用者就會看到大量錯誤日誌，並且你的資料實際上無法使用。請處理 SDK 呼叫的空回傳值，檢查元件資料上的 `Valid` 旗標，並且不要直接解參考 `uintptr_t` 位址——透過已經正確封裝了 RPM 的 `ComponentsService` / `Ui` / `Memory` 呼叫來處理它們。

宿主能應付一個有 bug 的外掛。但它無法應付一個卡住的外掛 DLL——`DrawSettings` 耗時 100ms 就會阻塞整個 UI 執行緒。請保持每幀工作的成本低廉。

---

## 22. 常見陷阱

外掛作者初次整合時容易踩到的若干問題。其中大多數已在上文中就地說明；此處彙總為一份清單。

1. **`OnAreaChange` 在可行走網格被重新解析之前就觸發了。** 不要從事件中重新整理 `WalkableGridHandle`——在 `DrawUI` 中按幀輪詢，並在 `Data()` 變化時交換。（§11）
2. **`Entity::Zone` 對本地玩家始終為 `None`。** 這是相對於玩家的距離分類，因此玩家按定義就處於距離零。不要在玩家資訊展示中顯示它。
3. **`Components.ReadMods()` 只回傳彙總旗標——不包含詞綴列表。** 要按類別取得詞綴列表，請呼叫 `Inventory.ReadItemMods(entityAddr)`。（§8）
4. **掉落到地面上的物品可能缺少 `EntitySubtype`。** 如果你要過濾世界中的物品，更傾向使用 `EntityType == Item || EntityType == Chest`，而不是更窄的子類型檢查。
5. **`Directory()` 回傳絕對路徑。** 不要自己在前面拼接 EXE 目錄——你會得到 `EXEDIR\EXEDIR\Plugins\X`，配置寫入會落到外掛資料夾之外。
6. **`ctx()` 回傳 `const Context*`。** 像 `EventsService::Subscribe` 這種會修改狀態的方法需要 `const_cast`。這是有意為之——不需要修改的服務應該不可能被意外修改。
7. **`ImGui::SetCurrentContext` 是按 DLL 設定的。** 在每個進行繪製的入口（`OnEnable`、`DrawUI`、`DrawSettings`）都要呼叫它，因為外掛 DLL 預設擁有自己獨立的 ImGui 狀態。 自 POEFixer 366 起，宿主還會在每次 `DrawUI` 和 `DrawSettings` 之前為你繫結上下文（即 `POEFIXER_PLUGIN_INFO` 產生的 `PluginSDK_BindImGui` 匯出；請針對目前 SDK 重新建置以取得它）。啟用 **選單使用獨立視窗** 後，`DrawUI`（遊戲內疊加層）與 `DrawSettings`（選單視窗）執行在**兩個不同的 ImGui 上下文**中，每個宿主幀各執行一次：切勿比較兩者之間的 `ImGui::GetFrameCount()` / `GetTime()` 值，也不要在兩者之間保留 `ImGuiID` / 視窗指標；切勿在 `DrawSettings` 中把 `io.DisplaySize` 當作遊戲尺寸使用——請使用 `ctx()->Game.GetScreenSize()`。在 366 之前建置的外掛不會被重新繫結：啟用 **選單使用獨立視窗** 後，遊戲內疊加層執行期間不會呼叫其 `DrawUI`（其標籤頁會有提示），因此請針對目前 SDK 重新建置。
8. **便利輔助函式每次呼叫都會重新讀取元件。** `GetHealthPercent(addr)` 內部會執行一次全新的 `ReadLife(addr)`。如果你已經從之前的呼叫中持有 `Life` 結構，請直接存取其欄位。

---

## 23. 服務速查表

每個服務每個公共方法的一行摘要。完整的型別簽章和使用說明請參閱上文的章節。

### GameService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `GetSnapshot()` | `Snapshot` | 完整的每幀檢視，含 `Entities` |
| `GetSnapshot(entityType)` | `Snapshot` | 在轉換前按 `EntityType` 篩選 `Entities`；快照的其他欄位仍會填充 |
| `GetState()` | `GameState` | 列舉：`InGame`、`Login`、`Loading`、… |
| `IsAttached()` | `bool` | 是否已附加到遊戲處理程序 |
| `IsInGame()` | `bool` | State == InGame |
| `IsForeground()` | `bool` | 遊戲視窗或 POEFixer 疊加層視窗是否取得焦點 |
| `IsMenuVisible()` | `bool` | POEFixer 自己的選單是否顯示 |
| `IsOverlayMode()` | `bool` | 宿主是否處於疊加（點選穿透）模式 |
| `GetProcessId()` | `DWORD` | 遊戲 PID |
| `GetGameWindow()` | `HWND` | 遊戲視窗控制代碼 |
| `GetScreenSize()` | `ScreenSize` | `{Width, Height}` 浮點數 |
| `GetGold()` | `int` | 角色金幣計數器（不在遊戲中時為 `0`） |
| `GetAreaId()` | `std::string` | 目前區域的原始 WorldArea id（攜帶 Sekhemas 樓層編號） |
| `GetHiveblood(out)` | `bool` | Genesis 樹（Hiveblood）資源 → `out`；舊版宿主 / 不在遊戲中時為 `false` |
| `GetAreaMods()` | `std::vector<AreaMod>` | 目前地圖區域資訊面板的各行，`{statRowIndex, value, text, statId}`；按 `statId` 比對（Stats.dat Id，舊版宿主上為空）；見§6 |
| `IsHostAutomationActive()` / `HasHostAutomationFlag()` | `bool` | 宿主的自動化正在驅動遊戲輸入：暫停你自己的輸入（desktop 365+）；見§6 |
| `EnumerateStashObjects()` / `HasStashObjects()` | `std::optional<std::vector<StashObject>>` | 區域內的倉庫與公會倉庫物件，rank 2 優先；需要 `EntityScan::StashObjects`；見§6 |
| `EnumerateStashTabs(domain)` / `HasStashTabs()` | `StashTabList` | 已開啟的自己 / 公會倉庫面板的標籤頁：名稱、矩形、選中的標籤頁；見§6 |

### EntitiesService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `Enumerate(cb)` | — | 遍歷每個附近實體（回傳 `false` 停止） |
| `GetPlayer()` | `Entity` | 本地玩家實體 |
| `FindById(id)` | `std::optional<Entity>` | 按實體 ID 查詢 |
| `GetWorldItemInner(addr)` | `std::optional<Entity>` | WorldItem 容器的內部物品實體（地面物品） |
| `Watch(id)` | — | 為 `IsWatched` 標記實體 id；不固定任何東西（§7） |
| `Unwatch(id)` | — | 移除標記 |
| `IsWatched(id)` | `bool` | 宿主見過被標記的實體處於活動狀態；實體離開後仍為 `true` |
| `GetWatchedComponents(id)` | `std::optional<ComponentAddresses>` | 目前清單中任何實體的元件位址，無論是否已關注；不在清單中時為 `nullopt` |

### ComponentsService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `ReadLife / ReadRender / ReadPositioned / ReadTargetable / ReadChest / ReadShrine / ReadStack / ReadCharges / ReadPlayer / ReadAnimated / ReadTransitionable / ReadTriggerableBlockage / ReadMinimapIcon / ReadStateMachine / ReadBase / ReadMods / ReadStats / ReadBuffs / ReadActor / ReadNpc / ReadDiesAfterTime` | 元件結構 | 21 個讀取器，每個元件類型一個 |
| `EnumerateBuffs(addr)` | `std::vector<Buff>` | 實體上的活躍增益 |
| `EnumerateActiveSkills(addr)` | `std::vector<ActiveSkill>` | 來自 `Actor` 元件的技能（`ActiveSkill` 欄位表見§7） |
| `EnumerateSkillStats(skillDetailsAddr)` | `std::vector<SkillStatEntry>` | 單個技能的已評估屬性集（`{SetIndex, StatId, Value}`，`StatId` = Stats.dat 行 + 1）——集合 0 為目前上下文，含技能面板 DPS（691，×100）；見§7 |
| `EnumerateStats(addr)` | `std::vector<StatEntry>` | 物品 + 增益來源的屬性 |
| `EnumerateItemMods(addr)` | `std::vector<Mod>` | 從 `Mods` 元件可達的詞綴 |
| `EnumerateMonsterMods(ompAddr)` | `std::vector<MonsterMod>` | 從 `ObjectMagicProperties` 元件（`Components.OMP`）取得怪物詞綴——`Id` / `Name` / `Metadata` + `Hash16` / `Hash32`；可在生成時、任何增益出現之前就偵測 |
| `ReadGroundEffect(entityAddr)` | `GroundEffect` | 從 `VisibleServerGroundEffect` 實體讀取地面效果類型與半徑——傳入實體位址；透過 `TypeId`（`ShockedGround`/`IgnitedGround`/…）進行比對。可區分共用同一實體路徑的多種效果 |
| `GetHealthPercent / GetEsPercent / GetManaPercent` | `float` | 便利的百分比輔助函式 |
| `IsAlive(addr)` | `bool` | Health > 0 |
| `GetItemRarity(addr)` | `int` | 來自 `Mods` 元件的稀有度 |
| `IsItemIdentified(addr)` | `bool` | 鑑定旗標 |
| `GetStackCount(addr)` | `int` | 目前堆疊數 |
| `IsChestOpened(addr)` | `bool` | 箱子是否開啟 |
| `GetPlayerName(addr)` | `std::string` | 來自 `Player` 元件的玩家名 |
| `GetWorldPosition(renderAddr, x, y, z)` | `bool` | 世界座標的便利存取 |

### InventoryService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `Scan(inventoryId)` | — | 觸發宿主側重新掃描（`-1` = 全部） |
| `Get(inventoryId)` | `Inventory` | 單個背包，物品已填充 |
| `GetItems(inventoryId)` | `std::vector<InventoryItem>` | 僅物品 |
| `GetAll()` | `std::vector<Inventory>` | 所有已掃描的背包 |
| `GetName(inventoryId)` | `const char*` | 物品欄名稱（`"MainInventory1"`、`"Cursor1"`、…）；沒有自己名稱的 id（例如倉庫分頁）為 `"Inventory_<id>"` |
| `ReadItemRarity(addr)` | `int` | 按實體的稀有度（自動解析 WorldItem 容器） |
| `ReadItemStackCount(addr)` | `int` | 按實體的堆疊數（自動解析 WorldItem 容器） |
| `ReadItemBaseTypeName(addr)` | `std::string` | 基底類型（本地化 UTF-8），自動解析 WorldItem 容器 |
| `ReadItemUniqueName(addr)` | `std::string` | 傳奇名稱，在每種遊戲語言下都是英文（也包括已鑑定稀有物品的隨機名稱），自動解析 WorldItem 容器 |
| `ReadItemPath(addr)` | `std::string` | `Metadata/Items/...` 路徑，自動解析 WorldItem 容器 |
| `ReadItemMods(addr)` | `ItemMods` | 彙總旗標 + 5 個按類別的詞綴向量，自動解析 WorldItem 容器 |
| `FormatStat(statKey, v0, v1)` | `std::string` | 透過宿主 `.csd` 格式化器將屬性鍵 + 數值格式化為遊戲內風格文字；描述資料載入完成前回傳空字串 |
| `FormatStatLocalized(statKey, v0, v1, language)` | `std::string` | 以指定遊戲語言回傳的同樣文字（`"Korean"`、`"ru"`、...），UTF-8；可選的第 5 個引數 `bool* pending` 在該語言載入期間被設定（稍後再請求）；語言未知或宿主早於 347 時為空 |
| `ReadItemBaseStats(addr)` | `ItemBaseStats` | 基礎防禦數值（計算後的能量護盾；基礎護靈/護甲/閃避）；無 Armour 元件時 `Valid` 為 false；自動解析 WorldItem 容器 |
| `ReadItemAggregatedStats(addr)` | `std::vector<std::pair<int,int>>` | 聚合的 `{statId, value}`（路徑石物品稀有度 8103 / 怪物包大小 8104 / 怪物稀有度 8105 / 怪物效力 8106 / 路徑石掉落機率 8107）；自動解析 WorldItem 容器 |
| `ScanMerchantTabs()` | — | 讓每個已載入的商人標籤頁（`10100+`）保持發布：先 `Scan(PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST)` 再 `Scan(-1)`；顯示期間每 250–1000 ms 一次（desktop 395+，§8） |
| `HasItemListing()` / `ReadItemListing(addr)` | `bool` / `ItemListing` | 物品的上架資訊：備註、其中的價格（種類、數量、通貨代碼）及鎖定狀態；`Status` 1 / -1 / -2（desktop 395+，§8） |
| `HasGrantedSkills()` / `ReadItemGrantedSkills(addr)` | `bool` / `GrantedSkillList` | 物品賦予的技能：每個寶石的路徑、遊戲語言中的名稱與等級；`Status` = 技能數量、-1 或 -2（desktop 395+，§8） |
| `HasUnveilOptions()` / `ReadUnveilOptions()` | `bool` / `UnveilOptionList` | 畫面上 The Well of Souls 的選項：每個選項的 Mods.dat Id、HASH32 與等級、擲出的數值、對槽位中物品的階級以及該物品；`Status` = 選項數量（0 = 畫面上沒有）、-1 或 -2（desktop 396+，§8） |

### UiService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `Read(addr)` | `UiElement` | 元素欄位（矩形、旗標、子節點數） |
| `GetChildren(addr)` | `std::vector<uintptr_t>` | 子元素位址 |
| `GetChildAt(addr, index)` | `uintptr_t` | 按索引取單個子節點 |
| `FollowPath(root, indices, count)` | `uintptr_t` | 沿已知索引路徑遍歷 |
| `IsVisible(addr)` | `bool` | 元素自身的可見旗標，不含其祖先的（§9） |
| `GetStringId(addr)` | `std::string` | 元素顯示的文字，本地化的 UTF-8（與 `GetText` 是同一欄位） |
| `GetText(addr)` | `std::string` | 元素顯示的文字，本地化的 UTF-8 |
| `ComputeScreenRect(addr, x, y, w, h)` | `bool` | 最終螢幕空間矩形 |
| `GetGameUiRoot()` | `uintptr_t` | 遊戲內 UI 的根節點 |
| `GetUiRoot()` | `uintptr_t` | 頂層 UI 根節點 |
| `GetCullValue()` | `int` | 宿主的 UI 剔除閾值 |
| `FindPanelByStringId(parent, stringId)` | `uintptr_t` | `parent` 的第一個顯示文字等於 `stringId` 的直接子元素 |
| `GetControlName(addr)` / `HasControlNames()` | `std::string` | 與語言無關的控制項名，沒有時為 `""`（desktop 365+）；見§9 |
| `FindElements(root, text, match, maxDepth, visibleOnly, maxResults)` / `HasFindElements()` | `std::vector<uintptr_t>` | 按控制項名、字首或本地化文字進行有界的廣度優先搜尋；見§9 |

### RenderService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `WorldToScreen(wx, wy, wz, sx, sy)` | `bool` | 透視投影 |
| `GridToLargeMap(gx, gy, worldZ, sx, sy)` | `bool` | 投影到大地圖疊加層 |
| `GridToMiniMap(gx, gy, worldZ, sx, sy)` | `bool` | 投影到小地圖 |
| `GetLargeMapTransform()` | `MapTransform` | 用於批次計算的預乘變換 |
| `GetMiniMapTransform()` | `MapTransform` | 同上，用於小地圖 |

### TerrainService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `GetWalkableGrid()` | `WalkableGridHandle` | 每格 4 bit 的可行走點陣圖 RAII 控制代碼 |
| `GetHeightGrid()` | `HeightGridHandle` | 每格地形高度的 RAII 控制代碼 |
| `IsWalkable(gx, gy)` | `bool` | 打包可行走網格中的一個單元；沒有 `GetAreaRooms` 的宿主會讀取錯誤的位元組（在那裡請解碼 `GetWalkableGrid()`） |
| `GetTerrainHeight(gx, gy)` | `float` | 世界空間 Z |
| `GetWorldToGridConvertor()` | `float` | 世界 → 網格的轉換系數 |
| `EnumerateTgtLocations(cb)` | — | 遍歷目前區域內每個 TGT 實例 |
| `GetAreaRooms()` | `AreaRooms` | 與雷達比對時相同的區域產生房間：`.arm` 路徑、圖塊邊界、網格中心；`{Supported, Ready, Revision, Rooms}`；見§11 |
| `GetAreaRoomsRevision(&ready)` | `uint64_t` | 目前房間列表的修訂號，未就緒時為 `0`；非零值絕不會被另一個列表複用；呼叫 `GetAreaRooms()` 前的廉價檢查 |
| `AreaRoom::Matches(pattern)` | `bool` | 雷達的 `RoomPattern` 規則：整個名稱、忽略 ASCII 大小寫、僅支援 `*` |

### MemoryService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `Read(addr, buf, size)` | `bool` | 原始 RPM |
| `ReadString(addr)` | `std::string` | 以空字元結尾的窄字串 |
| `ReadWString(addr)` | `std::wstring` | 以空字元結尾的寬字串 |
| `ReadStdWString(addr)` | `std::wstring` | 讀取遊戲側的 `std::wstring` 容器（處理 SSO） |
| `ReadStdVector(addr, elemSize, maxElems)` | `std::vector<uint8_t>` | 原始位元組；按你的型別重解釋 |
| `GetBaseAddress()` | `uintptr_t` | 遊戲模組基底位址 |
| `GetModuleSize()` | `uintptr_t` | 遊戲模組大小 |
| `GetPatternAddress(name)` | `uintptr_t` | 命名特徵碼查詢 |

### LogService
| 方法 | 用途 |
|---|---|
| `Debug / Info / Warn / Error(msg)` | 以對應等級輸出 |
| `Log(level, msg)` | 自訂等級字串 |

### EventsService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `Subscribe(kind, cb)` | `Token` | 通用分派 |
| `OnAreaChange / OnFrame / OnGameAttached / OnGameDetached(cb)` | `Token` | 一行式訂閱輔助 |
| `Unsubscribe(token)` | — | 結束一個訂閱；關閉外掛只會使其靜默，解除安裝才會結束它（§12） |

### OverlayService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `SetIncludeSleepingEntities(enable)` | — | 選擇接收 `EntitiesService.Enumerate` 中的 `EntityState::Useless` 實體 |
| `SetWantsOverlayInput(enable)` | — | 請求疊加層擷取滑鼠點選而非穿透 |
| `SetEntityScanFlags(flags)` / `HasEntityScanFlags()` | — | 擴大宿主的實體掃描（`EntityScan::IncludeSleeping`、`EntityScan::StashObjects`）；desktop 365+ |
| `HasInfoWindows()`；`PluginSDK::InfoWindow`（`PluginInfoWindow.h`） | — | 帶有宿主齒輪選單（鎖定、移出遊戲、重設位置、關閉）和宿主所記憶位置的資訊視窗；desktop 366+ |

所有方法均為冪等操作，按外掛隔離，與宿主及其他外掛進行 OR 聚合，在 Disable/Unload 時自動清除。完整模式（包括地圖拾取器外掛的背景繪製列表注意事項）見第 13 節。

### FlasksService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `GetFlask(slot)` | `std::optional<Flask>` | 按腰帶槽位取得生命/魔力藥瓶（0=生命，1=魔力）；超出範圍或不在遊戲中回傳 `nullopt` |
| `GetCharm(slot)` | `std::optional<Charm>` | 按腰帶槽位取得護符（0..2）；超出範圍或不在遊戲中回傳 `nullopt` |
| `AllFlasks()` | `std::vector<Flask>` | 所有藥瓶槽位，包含空槽（`FlaskSlotCount()` 個項目） |
| `AllCharms()` | `std::vector<Charm>` | 所有護符槽位，包含空槽（`CharmSlotCount()` 個項目） |
| `FlaskSlotCount()` | `int32_t` | 藥瓶槽位數量（POE2 為 2） |
| `CharmSlotCount()` | `int32_t` | 護符槽位數量（POE2 為 3） |

`Flask` / `Charm` 欄位表及 `PerUseEffective` 限制說明見第 8 節（"藥劑與護符"）。

### PricesService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `LookupPrice(name)` | `PriceResult` | 按顯示名稱進行宿主端模糊價格查詢（`found`、`chaos`、`divine`、`exalt`、`category`） |
| `LookupPriceByItem(item, &englishName)` | `PriceResult` | 依物品身分（稀有度、傳奇名稱、基底路徑）查價，在每種遊戲語言下結果相同；`englishName`（可選）接收查價所用的英文名稱；在早於 371 的宿主上為 `found == false` 和 `""`；見§14 |
| `CanLookupByItem()` | `bool` | 宿主依物品身分定價（desktop 371+） |
| `GetRates()` | `PriceRates` | 神聖石 / 崇高石 → 混沌石匯率 |
| `GetStatus()` | `PriceStatus` | `loaded` 門控 + 各分類計數（`catsOk` / `catsPending` / `catsFailed`） |
| `GetRevision()` | `uint64_t` | 價格快照、選擇與覆寫的修訂號；當非零修訂號變更時，即使換算匯率未變，也要讓價格與已渲染標籤的快取失效。較舊的宿主未提供此選用回呼時傳回 `0`。 |

### RuneshapeService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `Runeshapes()` | `std::vector<Runeshape>` | 所有已解析的 Expedition2Encounter 裝置（id、顏色、錨點、`bestIndex`） |
| `Rewards(entityId)` | `std::vector<RuneshapeReward>` | 每台裝置的獎勵槽位，各槽位透過 Prices 服務定價 |

### AtlasService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Atlas 面板位址；`0` = 不存在 |
| `Nodes(detail)` | `std::vector<AtlasNode>` | 所有 Atlas 節點（網格座標、`marker`、`mapState`） |
| `Connections()` | `std::vector<AtlasConnection>` | 每個錨點的鄰接關係（依賴檢視區） |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `0` = 已揭露的 Rite 線路地圖，`1` = 已選錨點 |
| `GetLineSeed()` | `uint32_t` | Rite 獎勵選擇種子（`0` = 無） |
| `Weights()` | `std::vector<AtlasWeight>` | 原始資格權重行（`key`、`value`） |
| `GetNodeName(uiAddress)` | `std::string` | 節點顯示名稱（未解析時為 `""`） |

### SekhemaService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | 宿主解析出的試煉面板；`0` = 不存在 |
| `ProbeFloor(uiAddress)` | `int` | FloorData 的層數（`0` = 不是試煉樓層）；低成本預篩選 |
| `GetFloor(panel)` | `SekhemaFloor` | 樓層頭部（`layerCount`、`roomCounts`、`choices`、`counter`） |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | 按 `(layer, index)` 順序的靜態房間圖 |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | 每個房間的內容 FK 行（`rowId` / `rowName`） |
| `GetRoomUsedFlag(sm)` | `int` | `1`=已用，`0`=啟用中，`-1`=不可讀 |
| `GetStateMachineValue(sm, i, out)` | `bool` | 單個 shared-state 值（按定義順序） |
| `GetUiStringId(uiAddress)` | `std::string` | 元素顯示的文字，同 `Ui.GetText`，在 255 位元組處截斷 |

### GamepadService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `IsSupported()` | `bool` | 宿主為外掛提供手把輸出（desktop 366+） |
| `RequestOutput(enable)` | `bool` | 請求或撤回手把輸出（撤回會鬆開此外掛仍按住的按鈕）；在舊版宿主上、對未啟用的外掛，或 16 個輸出槽位都沒有空閒時回傳 `false` |
| `Pulse(button, holdMs = 100, holdLeftTrigger = false)` | `GamepadPulseResult` | 按下按鈕 100–9950 ms：`Admitted`、`Refused`、`NotRequested`、`HostAutomation`、`NotEnabled`、`BadArgument`、`Unsupported` |
| `Cancel()` | — | 鬆開此外掛的按鍵仍按住的所有按鈕（絕不鬆開其他任何一方的按鍵） |
| `GetState()` | `GamepadState` | `Status`、`Port`、`ControllerUi`、`Requested`、`Ready()` |

請求按外掛區分，在 Disable/Unload 時丟棄。規則見第 13 節（"手把輸出"）。

### LanguageService
| 方法 | 回傳值 | 用途 |
|---|---|---|
| `IsSupported()` | `bool` | 宿主能回答介面語言和遊戲語言、套件文字以及遊戲資料的修訂號（desktop 371+） |
| `UiLanguage(&revision)` | `std::string` | 介面語言，以 POEFixer 自己的語言代碼表示（`en`、`pt_BR`、`ru`、`th`、`de`、`fr`、`es`、`ja`、`ko`、`zh_TW`）；`revision`（可選）每當宿主載入一種語言就會變化；在舊版宿主上為 `"en"` 和 `0` |
| `GameLanguage()` | `GameLanguageInfo` | 遊戲用戶端的語言：`gameCode`（`en`、`ru`、`pt-BR`、`zh-TW`、`ko-KR`、...）、`csdName`（`English`、`Russian`、...：`FormatStatLocalized` 的語言參數）、`revision`（僅在它變化時才變化）、`known`（在舊版宿主上為 `false`，語言為英文） |
| `GameString(id, gameCode = nullptr)` | `std::string` | `id` 在某種遊戲語言（`nullptr` = 目前的語言）下對應的遊戲自己的 UI 文字（ClientStrings）；未知或在舊版宿主上為 `""` |
| `GameDataRevision(group)` | `uint64_t` | 已安裝的遊戲資料群組（`PSDK_GAMEDATA_GROUP_RADAR_ICONS`、`PSDK_GAMEDATA_GROUP_DAT_SCHEMA`）的世代：它變化時，請重新載入由它衍生的內容；`0` = 尚無資料、群組未知或舊版宿主 |
| `HostText(key)` | `std::string` | 宿主對 `plugin_kit_*` 鍵以介面語言提供的文字（`PluginUi.h` 自己繪製的標籤）；其他任何鍵或在舊版宿主上為 `""` |

你的外掛自己的文字透過 `PluginSDK::I18n::Tr` / `TrF` / `TrId` / `Language()` / `Revision()`（`PluginI18n.h`）處理。見第 5 節（"介面語言與遊戲語言"、"在地化"）。

---

## 24. 版本管理

`PluginAbi.h` 中定義：

```cpp
constexpr int PLUGIN_SDK_VERSION = 6;
```

宿主會在 `CreatePlugin` 之前，將你資訊區塊（`PluginSDK_GetInfo`，§26）中的 `sdk_version` 與自身的 `PLUGIN_SDK_VERSION` 比對；不符時會拒絕載入外掛。`GetSDKVersion()` 是基底類別的輔助函式，宿主不會呼叫它。

SDK 版本不是你的外掛版本。外掛自己的 `X.Y.Z` 版本寫在 `POEFIXER_PLUGIN_INFO` 中，用於決定更新（§26、§28）；`PluginSDK_GetInfo` 還會回報建置該 DLL 時使用的 SDK 和 ImGui 版本，宿主會在 `CreatePlugin` 之前檢查這兩者。

宿主還會在 `PluginSDK_AttachHost`（設定 `PLUGIN_EXPORTS` 時由 `PluginSDK.h` 內嵌定義）中檢查 `HostAbi::version` 和 `HostAbi::size_bytes`。任一欄位與外掛建置時不一致，`ctx()` 都將無法運作。基底類別存取器 `HostCompatible()` 在此情況下回傳 false；任何想要規範行事的外掛都應拒絕執行：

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

## 25. 範例外掛

以下四個外掛專為當作文件閱讀而設計：

- **[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)** —— 廣覆蓋面展示。一個幾乎涉及所有服務的外掛，組織為 11 個 `examples/Example*.h` 子檔案（Area & Vitals、Buffs、Entities、Inventory、Memory、UI Explorer、Component Reader、Render、Terrain、Events、Log），並附帶一個覆蓋率摘要橫幅。當你想了解一個服務在實際情境中*如何被使用*時，請閱讀它。

- **[`Plugins/Radar/`](https://github.com/POEFixer/Radar)** —— 聚焦的實際範例。約 200 行。完全基於公開 SDK 建置的雷達疊加層——無偏移、無原始記憶體讀取。透過 `Render.GridToLargeMap` 繪製可行走地圖以及逐實體的圓點。當你想了解某一特定結果的*最少*程式碼時，請閱讀它。

- **[`Plugins/FarmCounter/`](https://github.com/POEFixer/FarmCounter)** —— 刷圖紀錄器。記錄地圖輪次，透過 `ctx()->Prices` 計算戰利品價值，透過 `ctx()->Game.GetAreaMods` 讀取區域詞綴，使用背包快照、內建的 SQLite 歷史和覆蓋層。展示如何在一個 DLL 中同時提供持久化和覆蓋層。

- **[`Plugins/NinjaPricer/`](https://github.com/POEFixer/NinjaPricer)** —— 物品價格疊加層。透過宿主的共享價格服務（`ctx()->Prices`，§14）為背包和地面物品定價，本身沒有網路程式碼，另有每個 Runeshape 的獎勵視窗（`ctx()->Runeshape`，§15）。展示以宿主資料服務為基礎的實際背包走訪與定價。

每個官方外掛都是 [github.com/POEFixer](https://github.com/POEFixer) 上的公開儲存庫；最新清單見外掛目錄（[`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)）。

---

## 26. 外掛資訊與版本（必要）

每個外掛都要用 `POEFIXER_PLUGIN_INFO` 描述自己一次。該巨集會產生匯出函式 `PluginSDK_GetInfo`，POEFixer 會在 `CreatePlugin` **之前**呼叫它。沒有該函式的 DLL 不會被載入。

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

每個外掛只寫一次，放在某一個 `.cpp` 的全域範圍中，位於包含 `PluginSDK.h` 和 `imgui.h` 之後。只使用字串常值，每行一個參數：發布工具會從原始碼中讀取這個巨集。

| 欄位 | 含義 |
|---|---|
| id | 資料夾名稱 = DLL 名稱（`Plugins/FarmCounter/FarmCounter.dll`）。由 `A-Z a-z 0-9 _` 組成的 1-64 個字元。id 與資料夾名稱不同時仍會載入，但會顯示警告。 |
| 顯示名稱 | UTF-8。顯示為外掛分頁的標題，並出現在外掛管理員和外掛目錄中。請使用帶空格的一般詞語（`"Farm Counter"`）；`GetName()` 仍是內部名稱。 |
| 版本 | `X.Y.Z`：X 為 1-3 位且不以 0 開頭，Y 和 Z 各為一位數字。不加前綴或後綴（寫 `1.0.0`，不寫 `v1.0.0` 或 `1.0.0-beta`）。 |
| 作者 | UTF-8，顯示在外掛管理員中。 |
| 描述 | 一句簡短的話（最多 200 位元組），告訴玩家外掛能帶來什麼。顯示在外掛管理員和目錄中。 |

**版本號碼。** 每次發布把最後一位加一，9 會進位：`1.0.8` → `1.0.9` → `1.1.0`，`1.9.9` → `2.0.0`。只有當發布的版本高於已安裝版本時，POEFixer 才會提示更新，因此每次發布都需要新的版本號碼。

巨集會在編譯時檢查 id、版本格式和描述長度（`static_assert`），所以錯誤的值會以清楚的訊息讓建置失敗。外掛可以讀取自己的資訊區塊，例如顯示版本：`PluginSDK_GetInfo()->version`。

**POEFixer 會拒絕什麼。** 宿主在 `CreatePlugin` 之前讀取資訊區塊，在以下情況下不載入 DLL：

- DLL 沒有 `PluginSDK_GetInfo`（為早於 364 的 POEFixer 建置）；
- 資訊區塊損毀，或讀取時當機；
- `sdk_version` 與宿主的 `PLUGIN_SDK_VERSION` 不同；
- `imgui_version_num` 與宿主的 `IMGUI_VERSION_NUM` 不同；
- 版本或 id 違反上述規則。

被拒絕的外掛會帶著原因留在清單中，其分頁和外掛管理員會提供更新。之所以檢查 ImGui，是因為外掛編譯自己的一份 Dear ImGui（§3），卻繪製到宿主的 ImGui 上下文中。上下文的結構會隨 ImGui 版本變化，因此用其他版本建置的外掛會破壞宿主的介面狀態或導致覆蓋層當機。

**`CreatePlugin` 之後**，宿主會拒絕回應不可能來自此 SDK 的外掛：`CreatePlugin` 沒有傳回可用的物件、`PluginSDK_AttachHost` 或 `GetName()` 當機，或 `GetName()` 傳回的不是不含控制字元、最多 256 位元組的可讀文字（允許空指標：此時使用資料夾名稱）。以 C++ ABI 與 Visual C++ 不同的編譯器（MinGW / GCC、GNU 模式的 clang）或修改過的 `PluginSDK.h` 建置的 DLL 就會這樣。宿主不會再呼叫這種外掛，並在程式結束前一直保持其 DLL 載入，因此它的更新會在下次啟動時生效。請使用 Visual C++（v143，x64）與未經修改的 SDK 標頭檔建置。

**在載入時讓程式結束的外掛**（任何例外處理常式都攔截不到的當機，例如損毀的堆積，或在啟動時的 `DllMain`、`CreatePlugin`、`OnEnable` 期間由外掛程式碼結束程式）會在下次啟動時被略過。使用者可在它的分頁看到原因並再次載入；新版本的 DLL 會自動再次載入。

**使執行中的程式當機或凍結的外掛**會被指名並記錄下來（POEFixer 415 以上）。當一次當機在 Windows 與 C++ 執行階段程式碼之後的第一個框架位於你的 DLL 中（任何執行緒，包括你自己的：例如從你的回呼或執行緒中拋出的例外），或程式在你的逐幀回呼（以 `Frame` 呼叫 `Events.Subscribe`）或你的 `DrawUI` 中停止回應時，下次啟動會將它記在你的外掛上。7 天內的第一次會告知使用者一次。7 天內的第二次，程式會在不啟動你的外掛的情況下開啟（使用者使用它的選擇會保留），直到使用者在它的分頁中按下 **重新開啟**；之後只有新的當機或凍結才會在之後的啟動中停止它。你的 DLL 的新版本（更新）會重新開始計數，一週沒有發生則會清除。程式本身目錄中的外掛也遵循同樣的規則。因此，請在你自己的執行緒與回呼中攔截所有例外，絕不讓例外離開執行緒或 Windows 回呼，並讓逐幀回呼與 `DrawUI` 保持簡短。

---

## 27. 外掛 UI 套件（`PluginUi.h`）

`POEFixer/plugin_sdk/PluginUi.h` 讓外掛設定擁有與 POEFixer 自身分頁（Health Bars、Atlas）相同的外觀。它只有一個標頭檔，僅依賴 `imgui.h` 和 `PluginI18n.h`。顏色取自目前的 ImGui 樣式，由宿主根據使用者佈景主題填入，因此外掛無需指定主題名稱即可適配所有主題。請透過 `I18n::Tr` 傳入你自己的文字（§5，"在地化"）；套件自己的少數標籤已經跟隨介面語言。

| 輔助函式 | 提供的功能 |
|---|---|
| `BeginCard(id)` / `EndCard()` | 每個分區一張帶邊框的卡片，內部留白，任何內容都不貼邊 |
| `Heading(icon, title, help)` | 分隔線上方的強調色分區標題（`icon` 可以為 `nullptr`）；可選的 `help` 會在標題之後、分隔線之前的空隙裡放一個帶詳細說明的 `?` |
| `Hint(text)` | 一行自動換行的次要說明 |
| `Tip(text)`, `HelpMarker(text)` | 為上一個控制項（即使已停用）顯示自動換行的多行提示；位於控制項旁、帶詳細說明的 `?` 標記（分區標題請使用 `Heading` 的 `help`） |
| `Check(label, id, &value, tip)` | 帶固定 `###id` 和提示的核取方塊 |
| `LabelColumn`, `Row(label)`, `RowNoWidth(label)` | 每組「標籤在左」的列共用一欄經測量的標籤欄；`Row` 還會設定合適的控制項寬度 |
| `SliderIntRow`, `SliderFloatRow` | 一次呼叫完成標籤、限定範圍的滑桿和提示 |
| `SubtleButton`, `ButtonWidth`, `AlignRight` | 低調的次要按鈕、測量後的按鈕寬度、靠右對齊 |
| `Swatch`, `Combo`, `InputString`, `InputStringMultiline` | 色塊、項目 id 固定的下拉式選單、`std::string` 文字方塊 |
| `ConfirmPopup(id, text)` | 小型非強制回應確認方塊（用 `ImGui::OpenPopup(id)` 開啟） |
| `StatusPill(text, color)` | 小型圓角狀態標籤（"Live"、"Off"） |
| `HotkeyCapture(id, &vk, tip)`, `KeyName(vk)` | 按鍵綁定按鈕：點擊後按下一個鍵或滑鼠按鈕（右鍵、中鍵、4、5）；Esc 取消，**Clear** 解除綁定。儲存 Windows 虛擬鍵碼 |
| `Disclosure(label, id, open)` | 留在卡片內的低調可展開列（無需 `TreePop`） |
| `BeginDiagnostics(tip, id)` / `EndDiagnostics()` | 外掛的診斷區：一張獨立的卡片，只有一列（蟲子圖示、**Diagnostics**），點擊即可展開。繪製內容，並且只在回傳 `true` 時呼叫 `EndDiagnostics()`；回傳 `false` 時卡片已經關閉 |
| `IsCapturingHotkey()`、`IsWaitingForKey()` | `IsCapturingHotkey()` 在綁定按鍵期間以及剛綁定的按鍵放開之前為 true：此期間請暫停外掛自己的熱鍵。`IsWaitingForKey()` 只在按鈕等待按鍵時為 true |
| `WideEnoughForTwoColumns()` | 是否還放得下兩欄 |
| `TextOutlined`, `Panel`, `PanelPadding`, `SnapPx` | 遊戲內覆蓋層繪製：對齊像素、帶深色描邊的文字，以及標準的半透明面板 |

一張設定卡片：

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

版面配置規則：

1. **卡片。** 每個分區一張卡片，卡片之間用 `ImGui::Spacing()`。文字、輸入框和按鈕都不能貼住分頁、視窗或卡片的邊緣。
2. **標籤欄。** 同一組「標籤在左」的列共用一個由該組全部標籤建構的 `LabelColumn`。不要寫死位置或寬度，例如 `SameLine(120)` 或 `PushItemWidth(80)`。
3. **提示。** 每個作用不明顯的控制項都要有 `Tip(...)`。提示要自動換行（約 30 em）或用 `\n` 分行。較長的細節放在 `?` 後面，而不是寫進標籤：分區的細節放在 `Heading(icon, title, help)` 中，控制項的細節放在 `HelpMarker` 中（標題後面的 `HelpMarker` 會落在該標題所在的那一行）。
4. **相依的控制項**用 `ImGui::BeginDisabled()` / `EndDisabled()` 變暗，不要隱藏。
5. **固定 id。** 使用 `Check(label, id, ...)` 或 `"Text###id"`，這樣修改標籤不會重置控制項。
6. **兩欄**只在 `WideEnoughForTwoColumns()` 時使用；否則把卡片上下排列。
7. **熱鍵**使用 `HotkeyCapture`，它儲存的虛擬鍵碼可以直接傳給 `GetAsyncKeyState`。
8. **覆蓋層文字**使用 `TextOutlined`（在任何背景上都清晰），背景使用 `Panel`。
9. **不要用 `ImGui::BeginPopupModal`：** 覆蓋層無法處理強制回應視窗背景上的點擊。請使用 `ConfirmPopup` 或 `ImGui::BeginPopup`。
10. **窄視窗和大字型都要檢查。** 把 POEFixer 視窗調窄，並嘗試 Font Scale 0.8 到 1.5：不能有任何重疊或被截斷的內容。
11. **Diagnostics**（試執行、掃描狀態、外掛看到的內容）放在最後，位於 `BeginDiagnostics` / `EndDiagnostics` 之內，這樣它們在每個外掛中看起來都一致。

[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) 在其設定分頁中使用了該套件，是版面配置的參考實作。

---

## 28. 發行與更新

**建置。** 編譯 SDK 自帶的 Dear ImGui 1.93.0（`POEFixer/imgui/`，§3），不要使用其他 ImGui 副本或版本：宿主會拒絕用不同 `IMGUI_VERSION_NUM` 建置的外掛（§26）。以 Release x64 建置且不產生偵錯資訊，使 DLL 不含 PDB 參照和本機資料夾路徑。

**發布。** 把每個版本發布為 GitHub release：

- 標籤 `v<版本>`，與 `POEFIXER_PLUGIN_INFO` 中的版本號碼相同（`"1.2.3"` 對應 `v1.2.3`）；
- 一個名為 `<Name>.zip` 的附件，包含 `Plugins/<Name>/<Name>.dll`，以及外掛執行所需、位於 `Plugins/<Name>/` 下的檔案（例如 `Plugins/SekhemaHelper/resources/`）。zip 中不能有其他內容：只要有一項位於 `Plugins/<Name>/` 之外，整個套件都會被拒絕；
- 不包含 PDB 檔案，也不包含帶有你本機路徑的檔案；
- 發布說明使用 `- ` 開頭的清單行；POEFixer 會在 "What's new" 中顯示它們。

更新只替換 zip 中的檔案，外掛資料夾中的其他檔案都會保留。不要隨附使用者會修改的檔案（設定、歷史記錄）：請在執行階段建立它們，這樣更新永遠不會覆寫它們。

**玩家如何安裝。**

- **官方外掛**列在 POEFixer 外掛目錄（[`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)）中。玩家在 **外掛 → 外掛管理員 → 可用** 中安裝；下載內容會用目錄中的 SHA-256 驗證。
- **你自己的外掛**可以透過 **外掛 → 外掛管理員 → 從 GitHub 新增** 輸入儲存庫位址來安裝。為此，儲存庫名稱必須與外掛 id 相同，最新 release 的標籤必須是 `vX.Y.Z`，附件名稱必須是 `<Repo>.zip`（最大 64 MiB）。官方目錄中已有的 id 無法用這種方式新增。請提醒玩家只新增他們信任的作者的外掛。

POEFixer 會在啟動時以及按玩家選擇的間隔檢查目錄和已新增的儲存庫。當最新 release 的版本高於已安裝版本時，它會提示更新；更新會被下載、驗證，然後外掛就地重新載入，並保留設定和開關狀態。從外掛管理員安裝的外掛會立即啟用；手動複製到 `Plugins/` 的外掛啟動時處於關閉狀態。

---

## 背包快照（SDK v6，2026-09-13）

`ctx()->Inventory.ReadSnapshot(inventoryId)` 傳回一個一致的 `PluginSDK::InventorySnapshot`：

| 欄位 | 含義 |
| --- | --- |
| `Supported` | 宿主提供了這個可選的 SDK v6 回呼。 |
| `Ready` | 所請求的背包有一次真實的物品掃描，且它屬於所保留發布內容的當前區域。 |
| `ScanStamp` | 標識該背包已完成掃描的不透明權杖；不可用時為零。只比較是否相等。 |
| `AreaChangeCounter` | 該保留發布內容的區域權杖；請與你的取用方所使用的遊戲快照比較。 |
| `Value` | 來自同一次發布的背包中繼資料以及物品/字串的自有副本；未就緒時為空。 |

就緒的結果若 `Value.Items.empty()`，即證明背包為空。未讀取、缺失、已分離、區域已過期或不完整的結果其 `Ready == false`；不要把它視為空。該呼叫讀取的是快取：`Scan(id)` 仍是非同步請求，對同一次已完成掃描的重複讀取會傳回相同的 `ScanStamp`。需要兩次一致掃描的取用方，必須等待兩個不同的非零戳記。不要把該戳記解讀為時鐘，也不要套用任何時間換算。

背包發布內容可能比另行取得的遊戲快照更新。在把某次掃描歸屬到某張地圖或某個工作階段之前，要求其 `AreaChangeCounter` 與該遊戲快照一致。不一致時予以拒絕，且不要消耗它的 `ScanStamp`。這項檢查同樣適用於在下一個遊戲幀之前執行的工作階段重設窺視讀取。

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

ABI 只在尾部新增 `HostAbi::read_inventory_snapshot`；SDK 在讀取其指標之前會檢查完整的 `size_bytes` 範圍。SDK 版本仍為 6。`InventoryAbi`、`InventoryServiceAbi` 以及現有的 `Get`、`GetAll`、`GetItems` 和 `Scan` 的行為都保持不變。任何呼叫方都不應把單獨的就緒檢查與舊式列舉結合起來，以重建這項保證。


---

[← Home](Home)
