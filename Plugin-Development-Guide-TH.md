[← Home](Home)

---

# คู่มือการพัฒนาปลั๊กอิน

ปลั๊กอินของ POEFixer คือ DLL C++ แบบเนทีฟที่โหลดในขณะรันไทม์จาก `Plugins/<PluginName>/<PluginName>.dll` ปลั๊กอินสามารถอ่านสถานะเกมแบบเรียลไทม์ วาด ImGui overlay บันทึกการตั้งค่าของตัวเอง และสมัครรับเหตุการณ์จากโฮสต์

---

## 1. ภาพรวม

SDK ของปลั๊กอินมีสถาปัตยกรรมสามชั้น:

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

- ผู้พัฒนาปลั๊กอินจะ include เฮดเดอร์เพียงไฟล์เดียว: `POEFixer/plugin_sdk/PluginSDK.h`
- เฮดเดอร์นั้นประกาศทุกอย่างใน namespace `PluginSDK::` และดึง C ABI จาก `PluginAbi.h` มาให้ภายใน คุณสามารถพูดถึงการมีอยู่ของไฟล์หลังได้ แต่แทบไม่จำเป็นต้องเปิดดู
- คอนเทนเนอร์ `std::*` ทั้งหมดอยู่ภายในปลั๊กอิน DLL เท่านั้น มีเพียง POD เท่านั้นที่ข้ามขอบเขตโฮสต์ ซึ่งหมายความว่าปลั๊กอินที่สร้างด้วย toolchain คนละเวอร์ชันจะไม่ปะปนกับ STL ของโฮสต์ — มีเพียง integer, float, pointer และ struct ขนาดเล็กเท่านั้นที่ใช้ร่วมกัน

เฮดเดอร์ของ SDK อยู่ที่:

- `POEFixer/plugin_sdk/PluginSDK.h` — wrapper C++ ที่ผู้เขียนปลั๊กอินใช้
- `POEFixer/plugin_sdk/PluginAbi.h` — C ABI ล้วน ๆ ที่อยู่ด้านล่าง

ปลั๊กอินอ้างอิงที่มาพร้อมกับ repo (อ่านได้ในฐานะเอกสารประกอบ): `Plugins/ExamplePlugin/`, `Plugins/Radar/`, `Plugins/FarmCounter/`, `Plugins/NinjaPricer/` แต่ละตัวเป็นรีโพซิทอรีสาธารณะที่ [github.com/POEFixer](https://github.com/POEFixer)

---

## 2. ปลั๊กอิน Hello-world

ปลั๊กอินขั้นต่ำที่สามารถโหลดและพิมพ์ข้อความลงในล็อกของโฮสต์:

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

บิลด์เป็น `Plugins/Hello/Hello.dll` รีสตาร์ทโฮสต์ แล้วเปิดใช้งานในแท็บของปลั๊กอินภายใต้ **Plugins** โดย `POEFIXER_PLUGIN_INFO` เป็นสิ่งที่ต้องมี หากไม่มี POEFixer จะปฏิเสธ DLL (§26)

---

## 3. การตั้งค่าโปรเจ็กต์

ใช้ [`Plugins/ExamplePlugin/ExamplePlugin.vcxproj`](https://github.com/POEFixer/ExamplePlugin/blob/master/ExamplePlugin.vcxproj) เป็นเทมเพลตหลัก การตั้งค่าที่จำเป็น:

- **Configuration type:** DynamicLibrary
- **Platform toolset:** v143 (Visual Studio 2022)
- **Character set:** Unicode
- **Language standard:** `stdcpp20`
- **Runtime library:** `MultiThreadedDLL` (Release) / `MultiThreadedDebugDLL` (Debug) ต้องตรงกับโฮสต์
- **Preprocessor definitions:** `PLUGIN_EXPORTS;NDEBUG;_WINDOWS;_USRDLL;_CRT_SECURE_NO_WARNINGS`
- **Additional include directories:** `$(SolutionDir)POEFixer`
- **Output directory:** `$(SolutionDir)x64\Release\Plugins\<YourPlugin>\`
- **Target name:** ต้องตรงกับชื่อโฟลเดอร์ (`Plugins/MyPlugin/` → `MyPlugin.dll`)

โฮสต์จะสแกนแต่ละโฟลเดอร์ย่อยใน `Plugins/` และมองหา `<FolderName>.dll` โดย DLL ต้อง export สัญลักษณ์สี่รายการ:

- `CreatePlugin` — โรงงานสร้าง คืนค่าเป็น `PluginSDK::Plugin*`
- `DestroyPlugin` — destructor รับ `PluginSDK::Plugin*`
- `PluginSDK_AttachHost` — เชื่อม `Context` เข้ากับปลั๊กอิน ถูกประกาศไว้ใน `PluginSDK.h` และ emit ให้อัตโนมัติเมื่อกำหนด `PLUGIN_EXPORTS`
- `PluginSDK_GetInfo` — id ของปลั๊กอิน ชื่อที่แสดง เวอร์ชัน และเวอร์ชัน ImGui ที่ใช้บิลด์ สร้างโดย `POEFIXER_PLUGIN_INFO(...)` (§26)

โครงสร้างซอร์สที่แนะนำ:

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

`Directory()` คืนค่า path แบบ absolute เข้ารหัส UTF-8 ที่ชี้ไปยังไดเรกทอรีของ EXE โฮสต์ — ไม่ต้อง prepend path ของ EXE เอง สตริงไดเรกทอรีถูกเก็บแบบ by-value ภายใน `PluginSDK::Plugin` จึงคงอยู่ผ่านการ realloc คอนเทนเนอร์ของโฮสต์และวงจรการ reload ได้โดยไม่ต้องกังวลเรื่อง lifetime

สำหรับการทำงานกับระบบไฟล์ ให้ใช้ **`DirectoryPath()`** แทน `Directory()` `DirectoryPath()` คืน `std::filesystem::path` ที่สร้างผ่านการแปลง UTF-8→wide อย่างชัดแจ้ง การส่งสตริง `Directory()` ดิบ ๆ ให้ `std::filesystem::path` หรือ `std::ifstream` จะทำให้ ANSI codepage ของระบบตีความไบต์ใหม่ ดังนั้นโฮสต์ที่ติดตั้งไว้ใต้โฟลเดอร์ผู้ใช้ภาษา Cyrillic/CJK จะได้ path ที่เพี้ยน และการเขียน config ของคุณจะตกลงนอกโฟลเดอร์ปลั๊กอิน ใช้ `Directory()` สำหรับการแสดงผลและการบันทึก log ส่วน `DirectoryPath()` ให้ใช้ทุกครั้งที่สร้าง path หรือเปิดไฟล์

ทุกปลั๊กอินต้อง include `POEFixer/imgui/imgui.h` ก่อน `POEFIXER_PLUGIN_INFO` ซึ่งจะบันทึกเวอร์ชันไว้ SDK มาพร้อม Dear ImGui **1.93.0** ใน `POEFixer/imgui/` ให้คอมไพล์ชุดนี้เท่านั้น ห้ามใช้ ImGui ชุดอื่นหรือเวอร์ชันอื่น เพราะโฮสต์จะปฏิเสธปลั๊กอินที่บิลด์ด้วย ImGui เวอร์ชันอื่น (§26) หากต้องการวาด ให้เพิ่มไฟล์เหล่านี้ใน `<ClCompile>` (โฮสต์ก็ลิงก์ไฟล์เหล่านี้ด้วย แต่ ImGui ฝั่งปลั๊กอินเป็นของแต่ละ DLL):

```
..\..\POEFixer\imgui\imgui.cpp
..\..\POEFixer\imgui\imgui_draw.cpp
..\..\POEFixer\imgui\imgui_tables.cpp
..\..\POEFixer\imgui\imgui_widgets.cpp
```

ใน `OnEnable`, `DrawUI` และ `DrawSettings` ให้เชื่อมต่อกับ ImGui context ของโฮสต์ (ระหว่าง `DrawUI` กับ `DrawSettings` อาจเป็นคนละ context ดูปัญหาข้อ 7 ใน §22):

```cpp
if (ctx()->ImGuiContext)
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
```

---

## 4. Hook สำหรับวงจรชีวิต

`PluginSDK::Plugin` เป็น virtual base class ให้ override เมธอดเหล่านี้ในปลั๊กอินของคุณ (ตามลำดับการเรียกโดยประมาณ):

| เมธอด | เรียกเมื่อไร | การใช้งานทั่วไป |
|---|---|---|
| `const char* GetName() const` | ครั้งเดียวหลังการสร้างวัตถุ | คืนชื่อแสดงของปลั๊กอิน |
| `void OnEnable(bool isGameAttached)` | เมื่อผู้ใช้เปิดใช้งานปลั๊กอิน (หรือตอนเริ่มต้นหากบันทึกไว้) | โหลดการตั้งค่า สมัครรับ event เชื่อมต่อ ImGui context |
| `void DrawSettings()` | ทุกเฟรมที่แผงการตั้งค่าของปลั๊กอินเปิดอยู่ | ตัวควบคุม ImGui สำหรับการกำหนดค่า |
| `void DrawUI()` | ทุกเฟรมที่ปลั๊กอินเปิดใช้งาน | วาด overlay ImGui (ใช้ `ImGui::GetBackgroundDrawList()` สำหรับ overlay ในเกม) |
| `bool WantsOverlay() const` | สำรวจทุกเฟรม | คืน `true` ถ้าต้องการให้โฮสต์อยู่ในโหมด overlay (click-through) |
| `void SaveSettings()` | ทุก 60 วินาที (การบันทึกอัตโนมัติของโฮสต์) ตอนปิดใช้งาน และตอนโฮสต์ปิดตัว | บันทึกการกำหนดค่าลงดิสก์ |
| `void OnDisable()` | เมื่อผู้ใช้ปิดใช้งาน หรือตอนโฮสต์ shutdown | ปล่อยทรัพยากร ยกเลิกการรับ event |

มีเพียง `GetName` เท่านั้นที่จำเป็น ส่วนที่เหลือมีค่า default ที่ปลอดภัย

ก่อน `CreatePlugin` โฮสต์จะอ่านบล็อกข้อมูลของปลั๊กอิน (§26) และปฏิเสธ DLL ที่ไม่มีบล็อกนี้ หรือบิลด์สำหรับ SDK หรือ ImGui เวอร์ชันอื่น ทันทีหลัง `CreatePlugin` โฮสต์จะอ่านค่าที่ `GetName()` คืนมาเป็นข้อมูลที่ไม่น่าเชื่อถือ: หากไม่ใช่ข้อความที่อ่านได้ยาวไม่เกิน 256 ไบต์และไม่มีอักขระควบคุม ปลั๊กอินจะถูกปฏิเสธ (§26)

---

## 5. Context

`ctx()` คืนค่า `const PluginSDK::Context*` ซึ่งเป็นการรวมของบริการทั้ง 18:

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

ภาพรวมแบบเร็ว ๆ — แต่ละบริการมีไว้ทำอะไร:

| บริการ | ใช้เพื่ออะไร |
|---|---|
| `GameService`       | Snapshot, แฟล็กสถานะ, ข้อมูลหน้าจอและหน้าต่าง |
| `EntitiesService`   | แจกแจงเอนทิตี, ค้นหาด้วย id, เฝ้าดูวงจรชีวิต |
| `ComponentsService` | ตัวอ่าน 21 ตัว + ตัวแจกแจง 4 ตัว + ตัวช่วยอำนวยความสะดวกอีก ~10 ตัว |
| `InventoryService`  | สแกน, แจกแจง, อ่าน mod ต่อไอเทม |
| `UiService`         | เดินต้นไม้, `FindPanelByStringId`, `ComputeScreenRect` |
| `RenderService`     | `WorldToScreen`, `GridTo{Large,Mini}Map`, การแปลงพิกัด |
| `TerrainService`    | ตาราง Walkable + ตาราง height (RAII), ตำแหน่ง TGT |
| `MemoryService`     | RPM primitive — ใช้เฉพาะเมื่อไม่มีการเรียกระดับสูงกว่าที่เหมาะสม |
| `LogService`        | `Debug` / `Info` / `Warn` / `Error` |
| `EventsService`     | `Subscribe` / `Unsubscribe` / `On{Area,Frame,Attach,Detach}` |
| `OverlayService`    | `SetIncludeSleepingEntities` / `SetWantsOverlayInput` — เป็นมิตรกับ map-picker |
| `FlasksService`     | ขวด life/mana + charm — charges, `Usable`, `Active`, การใช้ต่อครั้ง, จำนวน mod |
| `PricesService`     | `LookupPrice` / `GetRates` / `GetStatus` — ราคาไอเทมที่โหลดโดยโฮสต์ แชร์กับทุกปลั๊กอิน |
| `RuneshapeService`  | `Runeshapes` / `Rewards` — อุปกรณ์ Expedition2Encounter ที่แก้ไขแล้ว + รางวัลต่ออุปกรณ์ |
| `AtlasService`      | `GetPanel` / `Nodes` / `Connections` / `Selection` / `GetLineSeed` / `Weights` — ข้อมูลสดของพาเนล endgame atlas |
| `SekhemaService`    | `GetPanel` / `GetFloor` / `Rooms` / `Content` / การอ่าน flag ของห้อง — ข้อมูลแผนที่ชั้นของ Trial of the Sekhemas |
| `GamepadService`    | `RequestOutput` / `Pulse` / `Cancel` / `GetState` — กดปุ่มบนคอนโทรลเลอร์ที่เกมอ่าน (desktop 366+, §13) |
| `LanguageService`   | `UiLanguage` / `GameLanguage` / `GameString` / `GameDataRevision` — ภาษาของโปรแกรมและภาษาของเกม (desktop 371+, ด้านล่าง) |

`ctx()` ใช้งานได้ตั้งแต่วินาทีที่โฮสต์เรียก `OnEnable` จนกระทั่ง `OnDisable` คืนค่ากลับ ห้าม cache `ctx()` ข้ามการ hot-reload หรือขอบเขตการ unload DLL

### ภาษาของโปรแกรมและภาษาของเกม (`ctx()->Lang`)

POEFixer ทำงานกับสองภาษา (desktop 371+) และปลั๊กอินควรตามแต่ละภาษาในส่วนที่เกี่ยวข้อง:

- **ภาษาของโปรแกรม** (**Configuration → Settings → Language**) คือภาษาของเมนู POEFixer ข้อความของปลั๊กอินเอง (ป้ายกำกับ ทูลทิป ข้อความแจ้ง) ควรตามภาษานี้ และ `PluginI18n.h` ทำส่วนนี้ให้คุณ (หัวข้อย่อยถัดไป)
- **ภาษาของเกม** (**Game language** ในหน้าเดียวกัน; ตรวจจับจากเกม เว้นแต่ผู้เล่นเลือกเอง) คือภาษาที่ไคลเอนต์ Path of Exile 2 ทำงานอยู่ ข้อความของเกมที่คุณแสดงหรือจับคู่ (ชื่อไอเทม บรรทัด mod ข้อความที่อ่านจากต้นไม้ UI) อยู่ในภาษานี้ ซึ่งอาจต่างจากภาษาของโปรแกรมได้: ผู้เล่นอาจใช้ POEFixer เป็นภาษาอังกฤษและเกมเป็นภาษารัสเซีย

```cpp
const PluginSDK::GameLanguageInfo game = ctx()->Lang.GameLanguage();
// game.gameCode "ru", game.csdName "Russian"; English with game.known == false on an older host
std::string line = ctx()->Inventory.FormatStatLocalized(statKey, value, 0.0f, game.csdName.c_str());
std::string ok   = ctx()->Lang.GameString("OK");   // the game's own "OK" text, in the game language
```

| การเรียก | สิ่งที่ได้ |
|---|---|
| `UiLanguage(&revision)` | ภาษาของโปรแกรมเป็นรหัสโปรแกรม: `en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW` `revision` เปลี่ยนทุกครั้งที่โฮสต์โหลดภาษา `PluginI18n.h` อ่านค่านี้ให้คุณ |
| `GameLanguage()` | `GameLanguageInfo`: `gameCode` (รหัสของเกมเอง: `en`, `fr`, `de`, `pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko-KR`, `ja-JP`), `csdName` (`English`, `Russian`, `Simplified Chinese`, ...: อาร์กิวเมนต์ `language` ของ `FormatStatLocalized`, §8), `revision` (เปลี่ยนเฉพาะเมื่อภาษาของเกมเปลี่ยน) และ `known` |
| `GameString(id, gameCode)` | ข้อความ UI ของเกมเอง (ClientStrings) สำหรับ `id` (`"OK"`, `"ItemPopupCorrupted"`, ...) ตามที่เกมแสดง ในภาษาของ `gameCode` (`nullptr` = ภาษาของเกมปัจจุบัน); `""` เมื่อไม่รู้จัก id หรือภาษา |
| `GameDataRevision(group)` | รุ่นของข้อมูลเกมที่โฮสต์ติดตั้งและอัปเดตขณะทำงาน: `PSDK_GAMEDATA_GROUP_RADAR_ICONS` (`Resources/radar/icons.png`) และ `PSDK_GAMEDATA_GROUP_DAT_SCHEMA` (`Resources/dat-schema/schema.min.json`) เมื่อค่าเปลี่ยน ให้อ่านไฟล์ใหม่และสร้างใหม่ทุกอย่างที่คุณสร้างจากไฟล์นั้น `0` หมายถึงยังไม่มีข้อมูล (ในการรันครั้งแรก ไฟล์อาจมาถึงหลังจากปลั๊กอินของคุณเริ่มแล้ว: ให้ตรวจต่อไป) หรือเป็นกลุ่มที่ไม่รู้จัก |
| `HostText(key)` | ข้อความของโฮสต์สำหรับคีย์ `plugin_kit_*` ในภาษาของโปรแกรม: ป้ายกำกับที่ `PluginUi.h` วาดเอง (หัวข้อย่อยถัดไป) `""` สำหรับคีย์อื่นทุกตัว |
| `IsSupported()` | โฮสต์ตอบเรื่องภาษาของโปรแกรมและภาษาของเกม ข้อความของชุดเครื่องมือ และรุ่นของข้อมูลเกม |

กฎ:

- **ห้ามเปรียบเทียบข้อความของเกมกับ literal ภาษาอังกฤษ** ไคลเอนต์ภาษารัสเซียแสดงชื่อและปุ่มเป็นภาษารัสเซีย ให้จดจำสิ่งต่าง ๆ จากสิ่งที่ไม่เปลี่ยนตามภาษา: พาธของเอนทิตีและไอเทม, id, ชื่อ control (`GetControlName`, §9) หรือข้อความของเกมเองในภาษาปัจจุบัน (`GameString`) กำหนดราคาไอเทมด้วยตัวตนของมัน (`LookupPriceByItem`, §14) ไม่ใช่ด้วยชื่อที่คุณอ่านมา
- **โฮสต์รุ่นเก่า** การเรียกเหล่านี้และ `LookupPriceByItem` (§14) ใช้ฟังก์ชันหกตัวที่ต่อท้าย `HostAbi` หลัง `gamepad_get_status` (desktop 371): `get_ui_language`, `get_game_language`, `get_host_text`, `get_game_data_revision`, `lookup_price_by_item` และ `get_game_string` ทุกการเรียกของ SDK ตรวจว่า `size_bytes` ของโฮสต์ครอบคลุมฟังก์ชันของมัน และตัวชี้ถูกตั้งค่าแล้ว ก่อนจะเรียก จึงไม่เกิด fault บนโฮสต์รุ่นเก่า: `UiLanguage` ตอบ `"en"`, `GameLanguage` ตอบภาษาอังกฤษพร้อม `known == false`, `GameString` และ `HostText` ตอบ `""`, `GameDataRevision` ตอบ `0` ให้เก็บเส้นทางภาษาอังกฤษไว้สำหรับโฮสต์เหล่านั้น; คุณไม่ต้องใช้ `min_host_version` 371 โค้ดที่เรียก ABI ดิบก็ตรวจแบบเดียวกัน: `size_bytes >= offsetof(HostAbi, <field>) + sizeof(<field>)`
- **Thread** ทุกการเรียกปลอดภัยต่อ thread หากคุณสร้างข้อมูลจากภาษาของเกม ให้สร้างใหม่เมื่อ `GameLanguage().revision` เปลี่ยน

### การแปลภาษา (`PluginI18n.h`)

ข้อความของปลั๊กอินเองตามภาษาของโปรแกรมผ่าน `PluginI18n.h` ซึ่ง `PluginSDK.h` include ไว้ ให้เก็บไฟล์ JSON แบบแบนหนึ่งไฟล์ต่อภาษาของโปรแกรมไว้ข้าง DLL ของคุณ และวาดทุกข้อความที่ผู้ใช้เห็นผ่าน `I18n::Tr`

**ไฟล์** `Plugins/<Name>/lang/` เก็บหนึ่งไฟล์ต่อภาษาของโปรแกรม รวมสิบไฟล์: `en.json`, `pt_BR.json`, `ru.json`, `th.json`, `de.json`, `fr.json`, `es.json`, `ja.json`, `ko.json` และ `zh_TW.json` (จีนตัวเต็ม) แต่ละไฟล์เป็นออบเจกต์ JSON หนึ่งตัวที่ทุกค่าเป็นสตริง เข้ารหัส UTF-8 (ยอมรับ byte order mark) ขนาดไม่เกิน 1 MiB และมีคีย์ชุดเดียวกันในทุกไฟล์:

```json
{
  "settings_show_monsters": "Show monsters",
  "status_found": "{count} items found"
}
```

ตั้งชื่อคีย์แบบ snake_case ตามตำแหน่งที่ข้อความปรากฏ (`settings_show_monsters`) ใส่ `lang/` ไว้ใน zip รีลีสของคุณข้าง DLL (`Plugins/<Name>/lang/*.json`, §28)

**ภาษาอังกฤษที่ฝังไว้** `en.json` ถูกคอมไพล์รวมใน DLL ภาษาอังกฤษจึงไม่ขึ้นกับไฟล์ `python tools/plugin_i18n/gen.py Plugins/<Name>` เขียนมันเป็น `src/lang_en.generated.h` (เป็น `lang_en.generated.h` ข้างโปรเจ็กต์เมื่อปลั๊กอินไม่มีโฟลเดอร์ `src/`) ให้ include header นั้นหนึ่งครั้งใน `.cpp` หนึ่งไฟล์ หลัง `PluginSDK.h` และรันเครื่องมือนี้อีกครั้งทุกครั้งที่ `en.json` เปลี่ยน header มีการประกาศสองรายการ เรียงตามคีย์:

```cpp
inline constexpr PluginSDK::I18n::Entry kPluginLangEn[] = {
    { "settings_show_monsters", "Show monsters" },
    { "status_found", "{count} items found" },
};
inline const PluginSDK::I18n::EmbeddedEnglish g_pluginLangEn{ kPluginLangEn, std::size(kPluginLangEn) };
```

**การวาดข้อความ**

```cpp
using namespace PluginSDK;

ImGui::TextUnformatted(I18n::Tr("status_ready"));                         // a text
ImGui::Checkbox(I18n::TrId("settings_show_monsters"), &m_show);           // a label that is its ImGui id
const std::string count = std::to_string(n);
ImGui::TextUnformatted(I18n::TrF("status_found", { { "count", count } }).c_str());   // "{count} items found"
// The kit's Check takes its own id, so its label takes Tr:
PluginUi::Check(I18n::Tr("settings_show_monsters"), "showMonsters", &m_show, I18n::Tr("settings_show_monsters_tip"));
```

| การเรียก | สิ่งที่ได้ |
|---|---|
| `I18n::Tr(key)` | ข้อความของคีย์ในภาษาของโปรแกรม: ไฟล์ของภาษานั้น ไม่เช่นนั้นภาษาอังกฤษที่ฝังไว้ ไม่เช่นนั้นตัวคีย์เอง ตัวชี้ใช้ได้ตลอดอายุของ DLL รวมถึงหลังสลับภาษา |
| `I18n::TrF(key, { { "name", value }, ... })` | `Tr(key)` ที่เติม placeholder `{name}` แล้ว เป็น `std::string` อาร์กิวเมนต์ที่ข้อความไม่ได้ระบุชื่อจะถูกละเลย; placeholder ที่ไม่มีอาร์กิวเมนต์จะยังคงเป็น `{name}` |
| `I18n::TrId(key)` | `"<text>###<key>"`: ป้ายกำกับของวิดเจ็ตที่ ImGui id ต้องไม่เปลี่ยนตามภาษา |
| `I18n::Language()` | ภาษาที่ `Tr` ให้บริการ: รหัสโปรแกรม หรือ `"en"` เมื่อปลั๊กอินของคุณไม่มีไฟล์สำหรับภาษาของโปรแกรม |
| `I18n::Revision()` | ตัวเลขที่เปลี่ยนทุกครั้งที่โฮสต์โหลดภาษาของโปรแกรม: สร้างใหม่ทุกอย่างที่คุณแคชจาก `Tr` เมื่อมันเปลี่ยน |

กฎ (เกตการแปลด้านล่างตรวจไฟล์เหล่านี้):

- **id ที่ไม่เปลี่ยน** ทุกวิดเจ็ตที่ป้ายกำกับเป็น ImGui id ของมันเองใช้ `TrId`: `Checkbox`, `Button`, `TreeNode`, `BeginTabItem`, `Selectable`, `CollapsingHeader`, `MenuItem`, `Combo` id คงเป็นของคีย์ในทุกภาษา สถานะเปิด/ปิด แท็บที่เลือก และเลย์เอาต์ที่บันทึกไว้จึงอยู่รอดหลังสลับภาษา ตัวช่วยของชุดเครื่องมือที่รับ id แยกต่างหาก (`Check(label, id, ...)`, `Combo(id, value, items)`, `Disclosure(label, id)`) ใช้ `Tr` สำหรับข้อความของมัน
- **ห้ามใช้ printf format** ข้อความไม่เคยเป็น format: ห้ามมี `%d` หรือ `%s` ในค่า และให้ส่งข้อความให้ `TextUnformatted` ไม่ใช่ `Text` จัดรูปแบบตัวเลขในโค้ดของคุณแล้วส่งให้ `TrF` เป็น placeholder ที่มีชื่อ (`{count}`); คำแปลย้าย placeholder ได้ แต่ต้องใช้ชื่อเดิม และห้ามมี `###` ในค่าเช่นกัน: `TrId` เป็นผู้เพิ่ม id
- **ไม่มีการแปลใน `static`** `static` ที่เริ่มต้นจาก `Tr` จะค้างอยู่กับภาษาแรกตลอดไป ให้เรียก `Tr` ตรงที่คุณวาด หรือสร้างอาร์เรย์ป้ายกำกับที่แคชไว้ (รายการ combo, หัวคอลัมน์) ใหม่เมื่อ `I18n::Revision()` เปลี่ยน
- **คีย์แบบ literal** เขียน `Tr("settings_show_monsters")` ห้ามใช้คีย์ที่สร้างตอนรัน: เกตจะหาทุกคีย์ `Tr`, `TrF` และ `TrId` ในซอร์สของคุณ และต้องการให้คีย์นั้นมีใน `en.json`
- **ข้อความที่ยาวกว่า** คำแปลมักยาวกว่าภาษาอังกฤษ ให้จัดเลย์เอาต์ด้วยความกว้างที่วัดได้ (`LabelColumn`, §27) ไม่ใช่ความกว้างคงที่ และตรวจแท็บของคุณในภาษาที่ยาว เช่น เยอรมัน
- **สิ่งที่คงเป็นภาษาอังกฤษ:** บรรทัด log ของคุณ (`ctx()->Log`), ชื่อไฟล์, คีย์การตั้งค่า และ id ชื่อในเกม (ไอเทม พื้นที่ mod) ไม่ใช่สิ่งที่คุณต้องแปล: ให้แสดงข้อความของเกมเอง (หัวข้อย่อยก่อนหน้า)

**เกตการแปล** `python tools/plugin_i18n/gen.py --gate Plugins/<Name>` ล้มเหลวพร้อมหนึ่งบรรทัดต่อหนึ่งปัญหา เมื่อพบ: ภาษาของโปรแกรมที่ไม่มี `lang/<code>.json`, ไฟล์เกินใน `lang/`, ไฟล์ที่ SDK จะปฏิเสธ, คีย์ที่ขาดหรือเกินในภาษาหนึ่ง, ชุด `{name}` ที่ต่างจากของภาษาอังกฤษ, printf conversion หรือ `###` ในค่า และคีย์ `Tr` / `TrF` / `TrId` ในซอร์สของคุณที่ `en.json` ไม่มี `--check` รายงาน header ภาษาอังกฤษที่ฝังไว้ซึ่งไม่ตรงกับ `en.json` อีกต่อไป ปลั๊กอินทางการจะถูกเผยแพร่ก็ต่อเมื่อผ่านทั้งสองอย่าง

**ภาษามาถึงปลั๊กอินของคุณอย่างไร** SDK ถามโฮสต์เรื่องภาษาของโปรแกรมทุกครั้งที่โฮสต์ bind ImGui context ของคุณ (ก่อน `DrawUI` และ `DrawSettings`) และถามจากการเรียกข้างต้นอย่างถี่ที่สุดทุก 250 ms ดังนั้น `Tr` จึงตามการสลับภาษาโดยที่คุณไม่ต้องเขียนโค้ดเลย ไฟล์ของภาษาหนึ่งถูกอ่านครั้งเดียว ตอนที่ปลั๊กอินของคุณพบภาษานั้นครั้งแรก และทุกตารางที่อ่านแล้วจะค้างอยู่ตลอดอายุของ DLL (สิบตารางอย่างมาก) ไฟล์ที่ SDK ปฏิเสธ (ไม่ใช่ออบเจกต์แบบแบนของสตริงหนึ่งตัว หรือใหญ่กว่า 1 MiB) จะถูกบันทึกครั้งเดียวใน log ของ POEFixer และปลั๊กอินของคุณจะเป็นภาษาอังกฤษในภาษานั้น คีย์ที่ขาดจากภาษาหนึ่งจะแสดงข้อความภาษาอังกฤษของมัน ทุกการเรียกทำงานได้จากทุก thread

**โฮสต์รุ่นเก่า** บนโฮสต์ที่เก่ากว่า 371 ซึ่งบอกภาษาของตัวเองไม่ได้ `Tr` จะตอบเป็นภาษาอังกฤษ และ `Revision()` คงเป็น `0` DLL ตัวเดียวกันทำงานที่นั่นเป็นภาษาอังกฤษ: การแปลภาษาไม่ต้องใช้ `min_host_version` ที่สูงขึ้น

**ข้อความของชุดเครื่องมือ** `PluginUi.h` วาดป้ายกำกับของตัวเองอยู่ไม่กี่อัน: **Diagnostics**, ค่าเริ่มต้น **Yes** / **Cancel** ของ `ConfirmPopup`, ข้อความ "Press a key..." ของปุ่ม hotkey, **Clear** และทูลทิปของมัน และใน `KeyName` ได้แก่ปุ่มเมาส์ ปุ่ม modifier **None** และ "Key {code}" ป้ายเหล่านี้มาจากโฮสต์ในภาษาของโปรแกรม (`ctx()->Lang.HostText`) เป็นภาษาอังกฤษบนโฮสต์รุ่นเก่า; ชื่อปุ่มคีย์บอร์ดคงเป็นภาษาอังกฤษ ให้แปลเฉพาะข้อความที่คุณส่งให้ชุดเครื่องมือ

**ตัวอย่างที่ใช้งานได้จริง** [`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) แปลภาษาด้วยวิธีนี้: โฟลเดอร์ `lang/` มีครบทั้งสิบภาษา และทุกข้อความของแท็บถูกส่งผ่าน `Tr`, `TrF` หรือ `TrId`

---

## 6. การอ่านสถานะของเกม

`ctx()->Game.GetSnapshot()` คืนค่า `Snapshot` แบบ value type — มุมมองที่สมบูรณ์และไม่เปลี่ยนแปลงของเฟรมปัจจุบัน `GetSnapshot()` จะเรียก `abi->entities.enumerate` และเติม `snap.Entities` ก่อนคืนค่า ดังนั้นต้นทุนจึงปรับตามจำนวนเอนทิตีที่อยู่ใกล้ ๆ ควรเรียกเพียงครั้งเดียวต่อเฟรมและนำกลับมาใช้ใหม่

หากต้องการเอนทิตีเพียงประเภทเดียว ให้ส่งตัวกรอง `EntityType`:

```cpp
auto monsters = ctx()->Game.GetSnapshot(PluginSDK::EntityType::Monster);
```

`monsters.Entities` จะมีเฉพาะมอนสเตอร์ ส่วน `Player` ข้อมูลพื้นที่ แผนที่ และค่าสถานะตัวละครยังคงได้รับการเติมตามปกติ SDK ยังคงวนอ่านรายการ ABI ของโฮสต์ แต่จะข้ามเอนทิตีประเภทอื่นก่อนการแปลง จึงไม่ต้องจัดสรรหน่วยความจำและคัดลอกสตริงของเอนทิตีเหล่านั้น การเรียก `GetSnapshot()` โดยไม่ส่งอาร์กิวเมนต์ยังคงรวมเอนทิตีทั้งหมด หากต้องการใช้ตัวกรอง ให้คอมไพล์ปลั๊กอินใหม่ด้วย SDK ที่อัปเดตแล้ว โฮสต์ v6 ที่เข้ากันได้อยู่แล้วไม่ต้องอัปเดต และโครงสร้างกับเวอร์ชันของ ABI ไม่เปลี่ยนแปลง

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

ข้อมูลที่ snapshot นำมาด้วยโดยตรง (ไม่ต้องเรียกบริการเพิ่ม):
- State + flags: `State`, `IsAttached`, `IsWindowValid`, `GameWindowForeground`, `IsTown`, `IsHideout`, `IsPaused`, `IsSkillTreeVisible`
- Area: `CurrentAreaName`, `CurrentAreaHash`, `CurrentAreaLevel`, `AreaChangeCounter`
- World: `Player` (`Entity` แบบเต็ม), `Entities` (`std::vector<Entity>` แบบเต็ม), `Vitals`, `LargeMap`, `MiniMap`, `WorldToScreenMatrix[16]`
- Window: `ScreenWidth`, `ScreenHeight`, `ProcessId`, `GameWindow`, `LastUpdateTime`, `WorldToGridConvertor`

สิ่งที่ **ไม่ได้** อยู่ใน snapshot — ต้องดึงผ่านบริการ: เนื้อหา inventory (`InventoryService`), buff (`ComponentsService::EnumerateBuffs`), รายการ mod ต่อไอเทม (`InventoryService::ReadItemMods`), แผง UI (`UiService`)

ตัวช่วยราคาถูกเมื่อคุณไม่ต้องการ snapshot แบบเต็ม:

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

`IsForeground()` เป็นจริงด้วยในขณะที่ overlay ของ POEFixer เองมีโฟกัส ปลั๊กอินที่ส่ง input ไปยังเกมควรตรวจ `GetForegroundWindow() == ctx()->Game.GetGameWindow()` ด้วย ส่วนเมนู escape ของเกมคือ `snap.IsPaused` / `GameState::Escape`

`GetHiveblood` อ่านตัวนับทรัพยากรของต้น Genesis (Hiveblood) — เป็นการอ่านแบบ host-tail ที่ส่งผ่าน `GameService` (ตระกูลเดียวกับ `GetGold` / `GetAreaId`):

```cpp
int32_t hiveblood = 0;
if (ctx()->Game.GetHiveblood(hiveblood)) {
    // in a Genesis map: hiveblood holds the current resource count
}
// Returns false (leaving the out param untouched) when not in game, the chain
// is broken, or the host predates the tail function — always gate on the return.
```

### Modifier ของพื้นที่ (`GetAreaMods`)

`GetAreaMods()` คืนค่าบรรทัดต่าง ๆ ของแผงข้อมูลพื้นที่ของแผนที่ปัจจุบัน ตามลำดับในแผง และจะว่างเปล่าเมื่ออยู่นอกแผนที่ ให้จับคู่ modifier ด้วย `statId` ซึ่งเป็น Id ของมันใน Stats.dat: สตริงนี้คงเดิมจากแพตช์หนึ่งไปอีกแพตช์หนึ่ง ขณะที่ `statRowIndex` (คีย์สถิติที่เกมใช้ตอนรันไทม์ คือแถวใน Stats.dat + 1 ซึ่งเป็นการนับแบบเดียวกับที่ `EnumerateSkillStats` ใช้) จะเลื่อนไปทุกครั้งที่แพตช์ของเกมแทรกแถวใหม่ลงใน Stats.dat

```cpp
for (const auto& mod : ctx()->Game.GetAreaMods()) {
    // mod.text   "27% increased Rarity of Items found in this Area"
    // mod.statId "map_item_drop_rarity_+%"  (empty on an older host)
    // mod.value  27 (raw final value)
    if (mod.statId == "map_item_drop_rarity_+%") { /* ... */ }
}
```

Modifier ที่มีคำอธิบายสองบรรทัดจะมาเป็นสองรายการที่มี `statId` เดียวกัน ข้อความและ Id มาจากแถวเดียวกันในตาราง modifier ของแผนที่ของโฮสต์ ดังนั้นทั้งสองจึงตรงกันเสมอ หลังจากแพตช์ของเกมที่แทรกแถวใหม่ลงใน Stats.dat ทั้งสองจะถูกต้องเมื่อโฮสต์ได้รับการอัปเดตสำหรับแพตช์นั้นแล้ว

### ล็อกระบบอัตโนมัติของโฮสต์ (`IsHostAutomationActive`)

`IsHostAutomationActive()` เป็น `true` ในขณะที่ระบบอัตโนมัติของโฮสต์กำลังควบคุม input ของเกม ได้แก่ ระบบอัตโนมัติการคราฟต์, การเทรดในโหมดหน่วยความจำและ Manual Buy, รอบการทำงานของ Auto-Stash (เดิน, เก็บของลง stash, เติมของ), การกู้คืนการเทรด และการล็อกอินอัตโนมัติจากล็อบบี้ ปลั๊กอินที่ส่ง input ของตัวเอง (คลิก, ปุ่มคีย์บอร์ด) ควรหยุดนิ่งไว้ตราบที่ค่านี้เป็น `true` ระหว่างการคราฟต์ โฮสต์จะข้ามการสแกน inventory ของปลั๊กอิน (`Inventory.Scan`) ด้วย `HasHostAutomationFlag()` เป็น `false` บนโฮสต์ที่เก่ากว่า desktop 365 ซึ่ง `IsHostAutomationActive()` จะตอบ `false` เสมอ

```cpp
if (ctx()->Game.IsHostAutomationActive()) return;   // let the host finish first
```

### ออบเจกต์ stash (`EnumerateStashObjects`)

ออบเจกต์ stash และ guild stash มักไม่ปรากฏใน `Snapshot.Entities`: เกมทำเครื่องหมายหลายตัวว่าไม่ถูกต้อง (invalid) และรายการเอนทิตีจะตัดพวกนั้นทิ้ง โฮสต์เก็บรายการออบเจกต์ stash แยกไว้สำหรับการเดินไปยัง stash ของโฮสต์เอง และให้บริการรายการนี้แก่ปลั๊กอินตราบที่มีปลั๊กอินตัวใดขอด้วย `ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects)` (§13):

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

ออบเจกต์จะมาโดยเรียง rank 2 ก่อน ดังนั้นออบเจกต์แรกของแต่ละ domain คือตัวที่การเดินไปยัง stash ของโฮสต์เองจะเลือก `std::nullopt` หมายถึง "ไม่มีให้ใช้": ไม่มีใครขอรายการนี้ โฮสต์ยังไม่ได้สร้างรายการ (tick แรกของโฮสต์หลังการขอ, กำลังโหลด, ไม่ได้อยู่ในเกม) หรือโฮสต์เก่ากว่า desktop 365 (`HasStashObjects()` เป็น false) vector ว่างคือคำตอบจริง: พื้นที่นี้ไม่มีออบเจกต์ stash ออบเจกต์ที่ไม่ทราบตำแหน่งจะถูกตัดออก

### แท็บ stash (`EnumerateStashTabs`)

`EnumerateStashTabs(domain)` แสดงรายการแท็บของแผง stash **ที่เปิดอยู่** ของ domain หนึ่ง (`StashDomain::Own` หรือ `StashDomain::Guild`) ตามลำดับในรายการแท็บ พร้อมชื่อแท็บที่ผู้ใช้ตั้งและสี่เหลี่ยมสำหรับคลิกในหน่วยพิกเซลของ client (พิกัดเดียวกับที่ `ComputeScreenRect` ใช้):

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

- `Status`: `>= 0` แผงเปิดอยู่ (จำนวนแท็บ); `-1` แผงนั้นไม่ได้เปิด (หรือไม่ได้อยู่ในเกม); `-2` ไม่รองรับ domain นี้ (รวมถึงบนโฮสต์ที่เก่ากว่า desktop 365 ซึ่ง `Supported` เป็น false)
- `OnScreen` หมายถึงสี่เหลี่ยมนั้นแสดงอยู่และจุดกึ่งกลางอยู่บนหน้าจอ รายการแท็บมาจาก dropdown แท็บของแผงเมื่อโฮสต์อ่านได้ มิฉะนั้นมาจากแถบปุ่ม แท็บที่รายการในลิสต์ถูกซ่อน (ลิสต์ที่ถูกยุบ) จะใช้สี่เหลี่ยมของปุ่มในแถบที่มองเห็นได้ถ้ามี (ปุ่มที่เลื่อนพ้นขอบแถบไปแล้วถือว่ามองไม่เห็น) ส่วนแท็บที่ไม่มีใครมองเห็นจะรายงาน `OnScreen == false` พร้อมสี่เหลี่ยมใดก็ตามที่โฮสต์คำนวณได้
- `Toggle` คือ control ที่เปิดรายการแท็บที่ถูกยุบ `Toggle.OnScreen` เป็น true เฉพาะตอนที่รายการถูกยุบอยู่และ control นั้นแสดงอยู่ (desktop 365 ถึง 383 ไม่เคยระบุมัน) `IsActive` มาจากเนื้อหาของแท็บที่แสดงและจากปุ่มที่ถูกเลือกในแถบแท็บ ถ้าโฮสต์บอกไม่ได้ (หรือสองแหล่งไม่ตรงกัน) ทุกแท็บจะเป็น -1
- stash ของตัวเองและ guild stash แยกจากกันด้วยว่ากริดแท็บของฝั่งใดถูกสร้างขึ้นจริง (เป็น inventory ของผู้เล่นหรือไม่) ไม่ใช่จากหัวข้อที่แปลตามภาษา

---

## 7. การอ่าน Component

เอนทิตีเปิดเผย component ของตนผ่าน `entity.Components` ซึ่งเป็น struct `ComponentAddresses` ที่บรรจุ address แบบ `uintptr_t` ส่งแต่ละ address ให้ `ComponentsService::Read*` ที่สอดคล้องเพื่อรับ snapshot แบบ value type

```cpp
for (const auto& e : snap.Entities) {
    if (!e.Components.HasLife()) continue;
    PluginSDK::Life life = ctx()->Components.ReadLife(e.Components.Life);
    if (life.Valid && life.Health.Current > 0) {
        ctx()->Log.Info("alive monster");
    }
}
```

มีตัวอ่าน component ทั้งหมด **21 ตัว**: `ReadLife`, `ReadRender`, `ReadPositioned`, `ReadTargetable`, `ReadChest`, `ReadShrine`, `ReadStack`, `ReadCharges`, `ReadPlayer`, `ReadAnimated`, `ReadTransitionable`, `ReadTriggerableBlockage`, `ReadMinimapIcon`, `ReadStateMachine`, `ReadBase`, `ReadMods`, `ReadStats`, `ReadBuffs`, `ReadActor`, `ReadNpc`, `ReadDiesAfterTime`

ตัว `ComponentAddresses` มี 24 ช่อง: 21 ตัวข้างต้นบวกกับตัวบ่งชี้สามตัว (`Buffs`, `WorldItem`, `AreaTransition`) และ `OMP` (สำหรับโฮสต์ภายใน) `Buffs` เป็นตัวบ่งชี้การมีอยู่ — รายการ buff จริง ๆ มาจาก `EnumerateBuffs` ส่วน `WorldItem` / `AreaTransition` เป็นตัวบ่งชี้ประเภทเอนทิตีมากกว่าเป็น component จริง ทุกช่องมี predicate `HasX()` ที่ตรงกันใน `ComponentAddresses`

ตัวอ่านแบบ collection สำหรับ component ที่มีข้อมูลขนาดผันแปร:

```cpp
auto buffs  = ctx()->Components.EnumerateBuffs(e.Components.Buffs);            // std::vector<Buff>
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);     // std::vector<ActiveSkill>
auto stats  = ctx()->Components.EnumerateStats(e.Components.Stats);            // std::vector<StatEntry>
auto mods   = ctx()->Components.EnumerateItemMods(e.Components.Mods);          // std::vector<Mod>
auto mmods  = ctx()->Components.EnumerateMonsterMods(e.Components.OMP);        // std::vector<MonsterMod>
```

ตัวช่วยอำนวยความสะดวก (one-shot — เรียก `Read*` ภายในให้คุณ):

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

**การตรวจจับ modifier ของมอนสเตอร์ตอนเกิด** — `EnumerateMonsterMods` อ่าน mod ที่สุ่มได้ของมอนสเตอร์โดยตรงจาก component `ObjectMagicProperties` (`Components.OMP`) ดังนั้นคุณจึงระบุมอนสเตอร์ได้ทันทีที่มันปรากฏ *ก่อนที่* buff ที่เกี่ยวข้อง (เช่น `abyss_lightless_well_immune_XX`) จะถูกใส่ แต่ละ `MonsterMod` เปิดเผย `Id` / `Name` / `Metadata` (คอลัมน์ของ Mods.dat) รวมถึง `Hash16` / `Hash32`:

```cpp
bool HasAmanamuMod(const PluginSDK::Entity& e) {
    if (!e.Components.HasOMP()) return false;
    for (const auto& mod : ctx()->Components.EnumerateMonsterMods(e.Components.OMP)) {
        if (mod.Id == "MonsterAbyssLightlessFaction1") return true;   // key ที่เสถียรที่สุด
        if (mod.Hash32 == 0xBFDA2A36) return true;
        if (mod.Metadata == "Metadata/Monsters/MonsterMods/LeagueAbyss/LightlessWells") return true;
    }
    return false;
}
```

ทุก struct ที่คืนค่ามี flag `Valid` ช่วยให้คุณจัดการกรณี "address ของ component เป็น 0 / อ่านล้มเหลว" ได้โดยไม่ต้องใช้ exception หากคุณมี struct หลักอยู่แล้ว (`Life`, `Mods`, ...) ให้เข้าถึง field โดยตรงแทนการเรียกตัวช่วยซ้ำ — ตัวช่วยจะอ่าน component ใหม่ทุกครั้ง

**การแยกแยะ ground effect** — ground effect หลายตัวใช้ path เอนทิตีเดียวกันคือ `Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect` ดังนั้น path เพียงอย่างเดียวไม่สามารถแยกแยะ Shocked Ground จาก Burning Ground ได้ `ReadGroundEffect` แก้ไข component `GroundEffect` ของเอนทิตีและแถว `groundeffects.datc64` ของมัน ส่ง **address ของเอนทิตี** (component `GroundEffect` ไม่ได้อยู่ใน `Components` ดังนั้นโฮสต์จะแก้ไขให้คุณ — ตามแบบแผนเดียวกับ `ReadPathfinding`) จากนั้นจับคู่ด้วย `TypeId` ซึ่งเป็น key ที่เสถียรและไม่ขึ้นกับ patch:

```cpp
for (const auto& e : snap.Entities) {
    if (e.Path != L"Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect") continue;
    PluginSDK::GroundEffect ge = ctx()->Components.ReadGroundEffect(e.Address);
    if (!ge.Valid) continue;
    // ge.TypeId -> "ShockedGround" / "IgnitedGround" / "CausticCloud" / "ChilledGround" / ...
    // ge.Radius -> หน่วยโลก; วาดวงกลมที่ (e.WorldX, e.WorldY, e.WorldZ) ด้วยรัศมีนี้
    if (ge.TypeId == "ShockedGround") {
        // ไฮไลต์ตามการตั้งค่าของคุณ (สี/alpha ตาม ge.TypeId)
    }
}
```

struct `GroundEffect`:

| Field | Meaning |
|---|---|
| `Valid` | `false` หากเอนทิตีไม่มี component `GroundEffect` หรืออ่านล้มเหลว |
| `TypeId` | Id ของ `groundeffecttypes` — key ที่เสถียรสำหรับจับคู่ (เช่น `ShockedGround`) |
| `Radius` | รัศมีของ effect ในหน่วยโลก; `0` เมื่อ variant นั้นไม่ได้กำหนดค่า |
| `EndEffect` | พฤติกรรมการสิ้นสุด: `fadeout` / `close` / `end` |
| `BuffVisual1` | Id ของ `buffvisuals` (เช่น `ground_fire_burn_white`); ว่างเปล่าหากไม่ได้กำหนด |
| `BuffVisual2` | Name ของ `buffdefinitions` (เช่น `ground_tar_gold`); ว่างเปล่าหากไม่ได้กำหนด |
| `AoFile` | พาธ visual `.ao`/`.aoc` แรก; ว่างเปล่าหากไม่มี |
| `GroundEffectsRowAddr` / `GroundEffectTypesRowAddr` | ตัวชี้ dat-row แบบ raw (เสถียรตลอดเซสชัน) สำหรับการอ้างอิงข้ามขั้นสูง |

ตำแหน่งโลกของ effect มาจากเอนทิตีเอง (`Entity.WorldX/Y/Z` หรือ component `Render`/`Positioned`) จึงไม่ถูกทำซ้ำใน struct `ReadGroundEffect` อ่านใหม่ทุกครั้งที่เรียก ดังนั้นควร cache ผลลัพธ์ตามช่วงเวลาการสแกน จะคืน `GroundEffect` ที่ไม่ valid บนโฮสต์ที่สร้างก่อน API นี้ (อยู่ในส่วนท้ายแบบ append-only ของ SDK v6 และถูกตรวจสอบ null)

### Field ของ ActiveSkill

`EnumerateActiveSkills(actorAddr)` คืนค่า `ActiveSkill` หนึ่งตัวต่อทักษะที่ได้รับหรือเสียบไว้ (granted/socketed) แต่ละตัวบน `Actor` ของเอนทิตี นอกเหนือจาก `Name` แล้ว struct นี้ยังบรรจุสถานะ cooldown และตัวอธิบาย gem-socket ที่ถูกถอดรหัสไว้แล้ว:

| Field | Meaning |
|---|---|
| `Name` | ชื่อภายในของทักษะ |
| `CurrentSize` / `TotalUses` / `UseStage` | ตัวนับ stage / การใช้งาน (แบบ raw) |
| `CastType` | cast-type id แบบ raw |
| `TotalCooldownMs` | ระยะเวลา cooldown เต็ม หน่วยมิลลิวินาที |
| `CanBeUsed` | แฟล็กจากโฮสต์ที่บ่งชี้ว่า "ใช้งานได้ในตอนนี้" |
| `MaxUses` | จำนวน charges ของ cooldown ที่ทักษะนี้มี (`0` = ไม่ผูกกับ cooldown) |
| `TotalActiveCooldowns` | จำนวน charges ที่กำลังติด cooldown อยู่ในขณะนี้ **จำนวนการใช้ที่เหลือ = `MaxUses - TotalActiveCooldowns`** เมื่อ `MaxUses > 0` |
| `GrantedEffectsPerLevelAddr`, `ActiveSkillsDatAddr`, `GrantedEffectStatSetsPerLevelAddr`, `SkillDetailsAddr` | address ของ DAT-row แบบ raw — ส่งให้ `ctx()->Memory.Read*` เพื่อดึงข้อมูลทักษะเชิงลึกเพิ่มเติม |
| `EquipmentInfoPacked` | word แบบ raw ที่อัดรวมข้อมูล gem/socket ไว้ (packed; ถอดรหัสเป็น `Equipment` ด้านล่าง) |

ค่า word ที่ถูกอัดรวมนี้ถูกถอดรหัสไว้ให้แล้วใน `skill.Equipment`:

| `Equipment` field | Meaning |
|---|---|
| `GemNameHash` | 16 บิตบน — hash บ่งชี้ตัวตนของ gem |
| `InventorySlot` | ช่อง equipment ที่ gem นี้เสียบอยู่ (นับเริ่มจาก 1) |
| `LinkIndex` | Index ของ link-group ภายในไอเทม |
| `SocketIndex` | Index ของ socket ภายใน link-group นั้น |
| `UnknownFlag` / `CanBeOnPlayerItem` | แฟล็กที่เหลือ (bit layout อยู่ใน `PluginSDK.h`) |

```cpp
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);
for (const auto& s : skills) {
    if (s.MaxUses > 0) {
        int remaining = s.MaxUses - s.TotalActiveCooldowns;
        ctx()->Log.Info((s.Name + ": " + std::to_string(remaining) +
                         "/" + std::to_string(s.MaxUses) + " charges").c_str());
    }
    // s.Equipment.LinkIndex / s.Equipment.SocketIndex — ตำแหน่งที่ gem นี้เสียบอยู่
}
```

### สถิติที่ประเมินต่อทักษะและ DPS (`EnumerateSkillStats`)

`EnumerateSkillStats(skillDetailsAddr)` เปิดเผย container สถิติที่เกมประเมินไว้เองสำหรับทักษะหนึ่งตัว — รวมถึงกลุ่มสถิติ DPS ที่แผงทักษะในเกมแสดงผล ส่ง `ActiveSkill::SkillDetailsAddr` จากผลลัพธ์ของ `EnumerateActiveSkills` ที่มาจาก**เฟรมเดียวกัน** (address ของทักษะจะล้าสมัยข้ามเฟรม/การเปลี่ยนพื้นที่ — address ที่ล้าสมัยจะคืนค่า vector ว่างอย่างปลอดภัย เช่นเดียวกับโฮสต์ที่สร้างขึ้นก่อน API นี้)

`SkillStatEntry` แต่ละตัวที่คืนค่ามีรูปแบบ `{SetIndex, StatId, Value}`:

- **`SetIndex 0` คือชุดสถิติของบริบทปัจจุบันของทักษะ** — มีอยู่ในทุกทักษะ คงอยู่ถาวร (รอดจากการปิดแผง) และเป็นแหล่งที่มาที่แท้จริงของบรรทัด DPS ในแผงทักษะ
- ชุดถัดไปเป็นชุดสถิติแบบแยกตามส่วนของทักษะ (per-part) — สำหรับทักษะเรียกซัมมอน/สั่งการ สถิติฝั่งมินเนียนจะอยู่ตรงนี้
- `StatId` คือ **แถวใน `Stats.dat` + 1** (คีย์สถิติที่เอนจินใช้ตอนรันไทม์; `0` คือค่า sentinel "ไม่มีสถิติ" ของเกม) หาชื่อสถิติได้ด้วยการ dump `Stats.dat`
- `Value` เป็นค่า `int32` แบบ raw; สถิติในกลุ่ม DPS หลายตัวเป็นแบบ fixed-point ×100

Id รันไทม์ที่มีประโยชน์:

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

ข้อควรรู้:

- **กลุ่มสถิติ DPS เป็นค่าเสมือน** เอนจินคำนวณสถิติเหล่านี้ผ่าน callback (`DPS = rate/100 × avg damage`) และเก็บผลลัพธ์ไว้เฉพาะบริบทที่เคยแสดงผลเท่านั้น ชุดของบริบทปัจจุบันเก็บค่าล่าสุดที่ตัวเกมเองประเมินไว้ ส่วนบริบทอื่น ๆ (แท็บ tooltip ของ infusion, พรีวิวตอนสลับชุดอาวุธ) จะถูกประเมินแบบชั่วคราวตอนโฮเวอร์เท่านั้น และไม่สามารถอ่านค่าแบบคงอยู่ถาวรได้ ด้วยเหตุนี้ค่าที่อ่านได้อาจตามหลัง tooltip สด ๆ อยู่สองสามเปอร์เซ็นต์บนมอนสเตอร์ที่มีบัฟดาเมจแบบไดนามิก — รายการทักษะและ tooltip ของเกมเองก็ไม่ตรงกันในลักษณะเดียวกัน
- **DPS ของมินเนียนอยู่ที่ตัวมินเนียนเอง** ชุดสถิติของทักษะซัมมอนเองอธิบายเฉพาะตัวซัมมอนเท่านั้น ส่วนตัวเลข "Basic Attack" ใน tooltip มาจาก `Actor` ของเอนทิตีมินเนียน — ให้สำรวจเอนทิตีทั้งหมด หามอนสเตอร์ที่เป็นมิตร แล้วเรียก `EnumerateActiveSkills(minion.Components.Actor)` → `EnumerateSkillStats(...)` บนทักษะโจมตีของมัน
- `EnumerateActiveSkills` คืนค่า **สองรายการต่อชื่อทักษะ** (บริบทการประเมินที่ต่างกัน เช่น ชุดอาวุธที่ต่างกัน) — สอบถามทั้งสองรายการหากคุณกำลังตามหาสถิติตัวใดตัวหนึ่งโดยเฉพาะ

### Field ของ Entity

ทุก `Entity` (รวมถึง `snap.Player` และสมาชิกของ `snap.Entities`) มี field ชุดเดียวกัน:

| กลุ่ม | ฟิลด์ |
|---|---|
| อัตลักษณ์ | `Id`, `Address`, `EntityDetailsAddress`, `RenderComponentAddress`, `IsValid` |
| การจำแนกประเภท | `EntityType`, `EntitySubtype`, `EntityState`, `Rarity`, `Reaction`, `Zone` (`NearbyZone`: InnerCircle≈60 / OuterCircle≈120 / Far) |
| ตำแหน่ง | `GridPositionX`, `GridPositionY`, `TerrainHeight`, `WorldX/Y/Z`, `ModelBoundsZ` |
| พลังชีวิตแบบเร็ว | `CurrentHP`, `MaxHP`, `CurrentES`, `MaxES` (ช่วยเลี่ยงการเรียก `ReadLife` หากคุณต้องการแค่ค่ารวม) |
| สตริง | `Path` (`std::wstring`, `Metadata/...`), `PlayerName` (`std::wstring`), `TgtPath` (`std::string`, สงวนไว้ ว่างเสมอ) |
| สถานะ | `IsSleeping`, `IsChestOpened` |
| คอมโพเนนต์ | `Components` (`ComponentAddresses` sub-struct) |

### การเฝ้าดูเอนทิตีที่เจาะจง

หากต้องการติดตามเอนทิตีเดียวข้ามเฟรม (เช่น หีบที่ผู้เล่นกำลังเปิด) โดยไม่สแกนรายการเอนทิตีทั้งหมดทุกเฟรม ให้ขอด้วย id: `GetWatchedComponents(id)` ตอบสำหรับทุกเอนทิตีในรายการปัจจุบันของโฮสต์ ไม่ว่าจะ watch ไว้หรือไม่ และคืน `std::nullopt` เมื่อเอนทิตีไม่อยู่ในรายการ ไม่มีสิ่งใดทำให้เอนทิตียังอ่านได้หลังจากออกจากรายการแล้ว ดังนั้นให้ขอใหม่ทุกเฟรมและอย่าเก็บ address ไว้ `Watch(id)` ไม่ได้ปักหมุดอะไร: มันเพียงทำเครื่องหมายที่ id แล้ว `IsWatched(id)` จะบอกว่าโฮสต์เคยเห็นเอนทิตีนั้นในสถานะ awake หรือไม่ คำตอบนี้ยังคงเป็น `true` หลังจากเอนทิตีหายไปแล้ว จนกว่าจะเรียก `Unwatch(id)` หรือจนกว่าเกมจะ detach และเครื่องหมายเหล่านี้ใช้ร่วมกันทุกปลั๊กอิน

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

`FindById(id)` คืน `std::optional<Entity>` สำหรับการค้นหาแบบ one-shot และ `GetPlayer()` คืนผู้เล่นโลคัลเสมอ

### ไอเทมบนพื้น (WorldItem container)

ไอเทมที่ถูกทิ้งลงบนพื้นจะปรากฏใน `snap.Entities` เป็นเอนทิตี `EntityType::Item` ที่พาธ `Metadata/MiscellaneousObjects/WorldItem` ซึ่งเป็น **เอนทิตี container** — ไม่ได้บรรจุ `Mods` / `Base` / `Stack` / `Sockets` โดยตรง เอนทิตีไอเทมจริงอยู่ห่างออกไปอีกหนึ่ง indirection

เพื่อรับเอนทิตีไอเทมด้านในเป็น snapshot `Entity` ปกติ ให้ใช้ `Entities.GetWorldItemInner`:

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

`GetWorldItemInner` สำเร็จเฉพาะกับ WorldItem container จริงเท่านั้น — การเรียกด้วย address ของไอเทมในอินเวนทอรี่จะคืน `std::nullopt` หากคุณต้องการรูปแบบข้อมูลแบบเดียวกับไอเทมในอินเวนทอรี่ (โดยไม่ต้องเดิน component เอง) กลุ่ม `Inventory.ReadItem*` ในหัวข้อถัดไปจะ resolve WorldItem container ให้แบบโปร่งใส

---

## 8. Inventory

`ctx()->Inventory.Scan(inventoryId)` ทริกเกอร์การสแกนใหม่ฝั่งโฮสต์ ใช้ `-1` เพื่อสแกน inventory ทั้งหมด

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

แต่ละ `Inventory` ยังเปิดเผย struct `Grid` ซึ่งอธิบายตำแหน่งที่ inventory ถูกวาดบนหน้าจอ:

```cpp
if (inv.Grid.Valid) {
    float originX = inv.Grid.GridScreenX;
    float originY = inv.Grid.GridScreenY;
    float cell    = inv.Grid.CellSize;
    // Slot (x, y) screen-space top-left = (originX + x*cell, originY + y*cell)
}
```

หากต้องการดึง inventory เดี่ยวด้วย id (คืน struct เดิมที่ `Items` ถูกเติมไว้แล้ว):

```cpp
PluginSDK::Inventory backpack = ctx()->Inventory.Get(/*inventoryId=*/1);   // 1 = MainInventory1, the 12x5 backpack
```

หรือถ้าต้องการเพียง vector ของไอเทมโดยไม่ต้องการ struct ครอบ:

```cpp
std::vector<PluginSDK::InventoryItem> items = ctx()->Inventory.GetItems(1);
```

id ที่ใช้บ่อย: `1` กระเป๋า (`MainInventory1`, 12x5), `12` เข็มขัดขวดยา (flask belt), `13` ไอเทมบนเคอร์เซอร์ (`Cursor1`), `10001` ร้านค้า Ritual ที่เปิดอยู่ (หน้าต่าง "Favours", `"RitualShop"`), `10002` แท็บ guild stash ที่เปิดอยู่ (ดูด้านล่าง), `10003` แท็บที่เปิดอยู่ของร้านค้า NPC (ดูด้านล่าง; เข้าถึงได้ด้วย id เท่านั้น ไม่อยู่ใน `GetAll()` เลย), `10004` หน้าต่างไอเทมที่เปิดอยู่ของหีบ (ดูด้านล่าง; เข้าถึงได้ด้วย id เท่านั้น ไม่อยู่ใน `GetAll()` เลย), `10100` ถึง `10163` แท็บของร้านค้าพ่อค้าของผู้เล่นเอง (ดูด้านล่าง; เข้าถึงได้ด้วย id เท่านั้น ไม่อยู่ใน `GetAll()` เลย) แท็บ stash ของตัวเองจะปรากฏเป็น id เพิ่มเติมขณะที่แผงของมันมองเห็นได้ รายการจะรีเฟรชหลัง `Scan` เท่านั้น: ให้อ่านหลังจากนั้นหนึ่งหรือสองเฟรม (≥ 60 ms) และคาดไว้ว่าการสแกนของปลั๊กอินจะถูกข้ามขณะที่ระบบอัตโนมัติการคราฟต์ของโฮสต์ทำงานอยู่ (ซึ่งจะยกธง `ctx()->Game.IsHostAutomationActive()`, §6)

`PluginAbi.h` ตั้งชื่อให้ id สงวนไว้แล้ว: `PSDK_INVENTORY_ID_RITUAL_SHOP` (`10001`), `PSDK_INVENTORY_ID_GUILD_STASH` (`10002`), `PSDK_INVENTORY_ID_NPC_SHOP` (`10003`) และ `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST` (`10100`) คู่กับ `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT` (`64`) ให้ใช้ชื่อเหล่านี้แทนตัวเลข ส่วน item container `10004` (ดูด้านล่าง) ยังไม่มีชื่อใน `PluginAbi.h`: ให้ใช้ตัวเลข

### Guild stash — id สงวน `10002`

**แท็บ guild stash** ที่เปิดอยู่ในขณะนั้นจะถูกเผยแพร่เป็น inventory สังเคราะห์ของมันเองภายใต้ id สงวน `PSDK_INVENTORY_ID_GUILD_STASH` (`10002`) โดย `GetName()` คืนค่า `"GuildStash1"` แท็บ guild ไม่มีอยู่ในรายการ inventory ของผู้เล่นของเกมเอง ดังนั้นนี่จึงเป็นทางเดียวที่จะเข้าถึงมันได้ และเป็นวิธีแยกที่เก็บของ guild ออกจากแท็บ stash ส่วนตัวของผู้เล่นก่อนฝากหรือถอนของ:

```cpp
for (const auto& inv : ctx()->Inventory.GetAll()) {
    if (PluginSDK::IsGuildStashInventory(inv)) {
        // The OPEN guild tab: full grid + items, same layout as any other inventory.
    }
}
```

รายละเอียดของ contract:

- **id เดียวครอบคลุม guild stash ทั้งหมด** เกมสร้างเฉพาะแท็บ guild ที่ *ถูกเลือกอยู่* เท่านั้น ดังนั้นการสลับแท็บจะเผยแพร่ id `10002` ใหม่พร้อมกริดและไอเทมของแท็บใหม่ และการปิดแผงจะลบมันออกจาก `GetAll()`/`Get()` ทั้งหมด
- รูปทรงของกริด สี่เหลี่ยมบนหน้าจอต่อไอเทม (รวมถึงแท็บพิเศษของ guild เช่น Currency/Waystone) และ helper ต่อไอเทมทั้งหมดทำงานเหมือนกับแท็บส่วนตัวทุกประการ
- นี่เป็น contract ระดับข้อมูล (ไม่มีการเปลี่ยน ABI, SDK ยังคงเป็น v6): บนโฮสต์ที่เก่ากว่าตัวเผยแพร่ guild stash จะไม่มี id นี้ปรากฏเลย ควรใช้ `PluginSDK::IsGuildStashInventoryId(id)` / คำนำหน้าชื่อ `"GuildStash"` แทนการฮาร์ดโค้ดตัวเลข

### ร้านค้า NPC — id สงวน `10003` (desktop 392+)

แท็บที่เปิดอยู่ของร้านค้า NPC ซึ่งก็คือหน้าต่าง **"Buy or Sell"** ของเกม (พ่อค้าในเมือง, gambler, ร้านของพ่อค้าผู้เล่น) จะถูกเผยแพร่เป็น inventory สังเคราะห์ของมันเองภายใต้ id สงวน `10003` โดย `GetName()` คืนค่า `"NpcShop"` สินค้าของร้านไม่มีอยู่ในรายการ inventory ของผู้เล่นของเกม ดังนั้นนี่คือวิธีอ่านมันโดยไม่ต้องเอาเมาส์ไปชี้ (hover) ที่ไอเทมใด ๆ: ไอเทมทุกชิ้นมาพร้อม `Address` และสี่เหลี่ยมบนหน้าจอของมัน

```cpp
constexpr int kNpcShopInventoryId = PSDK_INVENTORY_ID_NPC_SHOP;   // 10003

// ขอใหม่ทุก ๆ ไม่กี่ร้อย ms ขณะที่ยังต้องการร้านค้า ไม่ใช่ทุกเฟรม: การสแกนแต่ละครั้ง
// จะไล่ดู UI ของเกม และบนโฮสต์ก่อน desktop 426 คำขอหนึ่งครั้งจะแทนที่คำขอที่ค้างอยู่ของปลั๊กอินอื่น
if (now - lastShopScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kNpcShopInventoryId);   // แบบ asynchronous: ผลการอ่านจะมาถึงหลังจากนั้นหนึ่งหรือสองเฟรม
    lastShopScan = now;
}
PluginSDK::InventorySnapshot shop = ctx()->Inventory.ReadSnapshot(kNpcShopInventoryId);
if (shop.Ready && shop.Value.Grid.Valid) {
    for (const auto& item : shop.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: สี่เหลี่ยมของไอเทมบนหน้าจอ
        // item.SlotX / SlotY / Width / Height: ช่องของมันในกริดของแท็บ
        // ctx()->Inventory.ReadItemMods(item.Address): mod ของมัน (แคชไว้ ดูด้านล่าง)
    }
}
```

รายละเอียดของ contract:

- **ใช้ได้ด้วย id เท่านั้น และตามคำขอ** `Get(10003)`, `GetItems(10003)` และ `ReadSnapshot(10003)` ตอบ id นี้ ส่วน `GetAll()` ไม่แสดงมันเลย (ปลั๊กอินที่วนผ่าน `GetAll()` จะถือว่ากริดใดก็ตามที่ไม่ใช่ inventory ของผู้เล่นเป็น stash ที่เปิดอยู่ และการ Ctrl+คลิกที่สินค้าของพ่อค้าจะเป็นการซื้อมัน) โฮสต์อ่านร้านค้าเมื่อคุณเรียก `Scan(10003)` ภายใน 5 วินาทีหลังการเรียกครั้งล่าสุดของคุณ ก็อ่านในการสแกนแบบเต็มทุกครั้ง (ทั้งของโฮสต์เองและของปลั๊กอินอื่น) และในช่วงเวลานั้น ถ้า `10003` ถูกเผยแพร่อยู่แล้ว ก็อ่านในการสแกน inventory อื่นด้วย เมื่อไม่มีใครร้องขอมันมาแล้ว 5 วินาที การสแกนแบบเต็มครั้งถัดไปจะลบมันออก ดังนั้นให้เรียก `Scan(10003)` ต่อไปเรื่อย ๆ (ทุก 250–1000 ms) ขณะที่คุณวาด
- **เฉพาะแท็บที่เปิดอยู่** เกมเก็บทุกแท็บของหน้าต่างไว้ในหน่วยความจำ และโฮสต์เผยแพร่แท็บที่อยู่บนหน้าจอ การสลับแท็บจะเผยแพร่ `10003` ใหม่พร้อมไอเทมของแท็บใหม่
- **การปิดหน้าต่าง** มีเพียงการสแกนเท่านั้นที่เปลี่ยนผลการอ่าน หลังจากหน้าต่างปิด `Scan(10003)` หรือ `Scan(-1)` แบบเต็มจะลบ `10003` ออก ส่วนการสแกน inventory อื่นจะเก็บผลการอ่านล่าสุดไว้ให้ `Get` / `GetItems` โดยมี `Grid.Valid == false`, `ScreenValid == false` ทุกชิ้น และ `Address` ของ inventory เองเป็น 0 และเมื่อนั้น `ReadSnapshot(10003)` จะไม่ `Ready` จนกว่าจะมีการสแกนใดเกิดขึ้น ผลการอ่านล่าสุดจะคงอยู่เหมือนเดิมทุกประการ และยังคงเป็น `Grid.Valid`: นี่คือเหตุผลที่คุณต้องสแกนต่อไปขณะที่วาด ขณะที่หน้าต่างเปิดอยู่แต่ไม่แสดงกริดของแท็บ (มีการซื้อขายแสดงอยู่บนหน้าจอ หรือจับได้ระหว่างที่กำลังสลับแท็บ) ผลการอ่านล่าสุดจะถูกเก็บไว้ในแบบเดียวกัน คืออยู่นอกหน้าจอ
- **ไอเทมทุกชิ้นมีสี่เหลี่ยมของมัน** กริดของร้านค้ามีช่องสม่ำเสมอ และโฮสต์คำนวณตามกริดให้คุณ: `ScreenValid` เป็น `true` บนไอเทมทุกชิ้นของผลการอ่านที่ `Grid.Valid` เป็น `true` (สำหรับกริดสม่ำเสมออื่น ๆ มันจะยังเป็น `false` และคุณใช้ `Grid` ตามด้านบน)
- **Mod** `item.Address` ใช้ได้กับการเรียก `ReadItem*` ทุกตัวและกับ `ReadItemMods` สินค้าปกติของพ่อค้ามี mod ของมันมาด้วย ส่วนสินค้าของ gambler ไม่มีเลย (เกมไม่รู้ mod เหล่านั้นก่อนการซื้อ) ดังนั้น `ReadItemMods` จะคืนรายการว่างในกรณีนั้น ให้อ่าน mod ของไอเทมครั้งเดียวแทนการอ่านทุกเฟรม และเก็บไว้ตาม `item.Address` ร่วมกับ `item.Path`, `SlotX` และ `SlotY` แล้วทิ้งมันเมื่อ `10003` หายไปหรือพื้นที่เปลี่ยน เพราะเกมนำ address ของไอเทมกลับมาใช้ใหม่หลังจากร้านเติมสินค้า
- นี่เป็น contract ระดับข้อมูล (ไม่มีการเปลี่ยน ABI, SDK ยังคงเป็น v6) โฮสต์ที่เก่ากว่าจะไม่เผยแพร่ id นี้เลย และ `GetName(10003)` ของมันจะคืน `"Inventory_10003"` ซึ่งบอกปลั๊กอินว่ามันกำลังทำงานบนโฮสต์ตัวไหน

### Item container — id สงวน `10004` (desktop 415+)

หน้าต่างไอเทมที่เปิดอยู่ของหีบ (`GenericItemContainer` ของเกม เช่น หีบรางวัล **"War Spoils"** ที่มีข้อความ **"Take 1 item"**) จะถูกเผยแพร่เป็น inventory สังเคราะห์ของมันเองภายใต้ id สงวน `10004` โดย `GetName()` คืนค่า `"ItemContainer"` ไอเทมในหีบไม่มีอยู่ในรายการ inventory ของผู้เล่นของเกม ดังนั้นนี่คือวิธีอ่านไอเทมเหล่านั้นโดยไม่ต้องเอาเมาส์ไปชี้ (hover) ที่ไอเทมใด ๆ: ไอเทมทุกชิ้นมาพร้อม `Address` และสี่เหลี่ยมบนหน้าจอของมัน

```cpp
constexpr int kItemContainerInventoryId = 10004;   // ยังไม่มีชื่อ PSDK_INVENTORY_ID_*

// ขอทุก ๆ ไม่กี่ร้อย ms ขณะที่วาด ไม่ใช่ทุกเฟรม; Scan(-1) แบบเต็มที่คุณเรียกอยู่แล้วก็อ่านมันด้วย
if (now - lastChestScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kItemContainerInventoryId);   // แบบ asynchronous: ผลการอ่านจะมาถึงหลังจากนั้นหนึ่งหรือสองเฟรม
    lastChestScan = now;
}
PluginSDK::InventorySnapshot chest = ctx()->Inventory.ReadSnapshot(kItemContainerInventoryId);
if (chest.Ready && chest.Value.Grid.Valid) {
    for (const auto& item : chest.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: สี่เหลี่ยมของไอเทมบนหน้าจอ
    }
}
```

รายละเอียดของ contract:

- **ใช้ได้ด้วย id เท่านั้น** `Get(10004)`, `GetItems(10004)` และ `ReadSnapshot(10004)` ตอบ id นี้ ส่วน `GetAll()` ไม่แสดงมันเลย (ปลั๊กอินที่วนผ่าน `GetAll()` จะถือว่ากริดใดก็ตามที่ไม่ใช่ inventory ของผู้เล่นเป็น stash ที่เปิดอยู่ และการ Ctrl+คลิกในหน้าต่างของหีบจะเป็นการหยิบไอเทมนั้น) โฮสต์อ่านหน้าต่างนี้เมื่อคุณเรียก `Scan(10004)` และต่างจากร้านค้า NPC ตรงที่ขณะหน้าต่างเปิดอยู่ โฮสต์จะอ่านมันในการสแกนแบบเต็มทุกครั้ง ไม่ว่าใครจะเป็นผู้ร้องขอการสแกนนั้น (ตัวโฮสต์เองหรือปลั๊กอินใดก็ตาม) และขณะที่ `10004` ถูกเผยแพร่อยู่ การสแกน inventory อื่นก็จะอ่านมันใหม่ด้วย ถ้าคุณไม่ได้สแกนแบบเต็มเอง ให้เรียก `Scan(10004)` ต่อไปเรื่อย ๆ (ทุก 250–1000 ms) ขณะที่คุณวาด
- **การปิดหน้าต่าง** มีเพียงการสแกนเท่านั้นที่เปลี่ยนผลการอ่าน หลังจากหน้าต่างปิด `Scan(10004)` หรือ `Scan(-1)` แบบเต็มจะลบ `10004` ออก ส่วนการสแกน inventory อื่นจะเก็บผลการอ่านล่าสุดไว้ให้ `Get` / `GetItems` โดยมี `Grid.Valid == false`, `ScreenValid == false` ทุกชิ้น และ `Address` ของ inventory เองเป็น 0 และเมื่อนั้น `ReadSnapshot(10004)` จะไม่ `Ready` จนกว่าจะมีการสแกนใดเกิดขึ้น ผลการอ่านล่าสุดจะคงอยู่เหมือนเดิมทุกประการ และยังคงเป็น `Grid.Valid`
- **ไอเทมทุกชิ้นมีสี่เหลี่ยมของมัน** กริดของหีบมีช่องสม่ำเสมอ (12x12 สำหรับ War Spoils) ดังนั้น `ScreenValid` เป็น `true` บนไอเทมทุกชิ้นของผลการอ่านที่ `Grid.Valid` เป็น `true`
- **Mod** `item.Address` ใช้ได้กับการเรียก `ReadItem*` ทุกตัวและกับ `ReadItemMods` ให้ทิ้งสิ่งที่คุณเก็บไว้ตาม `item.Address` เมื่อ `10004` หายไปหรือพื้นที่เปลี่ยน เพราะเกมนำ address ของไอเทมกลับมาใช้ใหม่
- นี่เป็น contract ระดับข้อมูล (ไม่มีการเปลี่ยน ABI, SDK ยังคงเป็น v6) โฮสต์ที่เก่ากว่าจะไม่เผยแพร่ id นี้เลย และ `GetName(10004)` ของมันจะคืน `"Inventory_10004"` ซึ่งบอกปลั๊กอินว่ามันกำลังทำงานบนโฮสต์ตัวไหน

### แท็บร้านค้าของผู้เล่น — id สงวน `10100+` (desktop 395+)

แท็บของร้านค้าพ่อค้าของผู้เล่นเอง ซึ่งก็คือหน้าต่าง **"Manage Shop"** ของ Ange พ่อค้าในที่ซ่อน (hideout) ของผู้เล่น จะถูกเผยแพร่เป็น inventory สังเคราะห์ภายใต้ id สงวน `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k` (`10100 + k`, k ตั้งแต่ 0 ถึง `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT - 1` = 63) โดย `GetName()` คืนค่า `"MerchantTab"` สำหรับทุกแท็บ แท็บที่โหลดแล้วยังอ่านได้หลังจากปิดหน้าต่าง ดังนั้นปลั๊กอินจึงแสดงรายการขายของผู้เล่นพร้อมราคาและการล็อก (`ReadItemListing` ดูด้านล่าง) ได้โดยไม่ต้องเอาเมาส์ไปชี้ที่ไอเทมใด ๆ

```cpp
// ขอทุก 250-1000 ms ขณะที่แสดงแท็บ ไม่ใช่ทุกเฟรม
if (now - lastMerchantScan >= std::chrono::milliseconds(500)) {
    ctx()->Inventory.ScanMerchantTabs();   // แบบ asynchronous: ผลการอ่านจะมาถึงหลังจากนั้นหนึ่งหรือสองเฟรม
    lastMerchantScan = now;
}
for (int k = 0; k < PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT; ++k) {
    const int id = PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k;   // k ไม่ใช่หมายเลขของแท็บบนหน้าจอ
    PluginSDK::InventorySnapshot tab = ctx()->Inventory.ReadSnapshot(id);
    if (!tab.Ready) continue;                      // ยังไม่โหลด หรือไม่มีใครขอในช่วง 5 วินาทีล่าสุด
    if (tab.ScanStamp == lastStamp[k]) continue;   // ไม่มีอะไรใหม่ตั้งแต่ครั้งล่าสุดที่คุณอ่านแท็บนี้
    lastStamp[k] = tab.ScanStamp;
    for (const auto& item : tab.Value.Items) {
        // อ่านตอนนี้ด้วย address จากการสแกนครั้งนี้: เกมจะแทนที่ entity ของไอเทมที่วางขาย
        // ทุกครั้งที่รายการขายของมันเปลี่ยน
        PluginSDK::ItemListing listing = ctx()->Inventory.ReadItemListing(item.Address);
        // เก็บผลลัพธ์ตาม (id, item.SlotX, item.SlotY, item.Path) ห้ามเก็บตาม item.Address
        // item.ScreenValid: item.ScreenX / ScreenY / ScreenW / ScreenH ขณะที่แท็บนี้อยู่บนหน้าจอ
    }
}
```

รายละเอียดของ contract:

- **ใช้ได้ด้วย id เท่านั้น และตามคำขอ** `Scan(id)`, `Get`, `GetItems` และ `ReadSnapshot` รับ id ของแท็บร้านค้า ส่วน `GetAll()` ไม่แสดงมันเลย การ Ctrl+คลิกที่ไอเทมที่วางขายจะเอามันออกจากร้าน ดังนั้นอย่าถือว่าแท็บร้านค้าเป็น stash เด็ดขาด `PluginSDK::IsMerchantTabInventoryId(id)` ใช้ตรวจช่วงของ id
- **เฉพาะในที่ซ่อนของคุณเอง และเฉพาะแท็บที่ผู้เล่นเปิดดูแล้ว** เกมจะโหลดไอเทมของแท็บเมื่อผู้เล่นเปิดแท็บนั้นในหน้าต่าง Manage Shop เป็นครั้งแรกหลังจากเข้าที่ซ่อน ก่อนหน้านั้นแท็บจะไม่มีอยู่ ไม่ใช่ว่างเปล่า ให้ขอผู้เล่นเปิด Manage Shop แล้วคลิกแต่ละแท็บหนึ่งครั้ง การออกจากที่ซ่อนจะทำให้ทุกแท็บหายไป และเมื่อกลับมาต้องเปิดดูแต่ละแท็บอีกครั้ง แท็บที่โหลดแล้วยังอ่านได้แม้หน้าต่างปิดอยู่
- **ตัวเลข k ไม่ใช่หมายเลขของแท็บบนหน้าจอ** และ id ไม่ได้บอกอะไรเกี่ยวกับลำดับของแท็บบนหน้าจอ ให้ไล่ตรวจทั้งช่วงตามตัวอย่างด้านบน
- **ขอต่อไปเรื่อย ๆ** แท็บจะถูกเผยแพร่เฉพาะขณะที่มีปลั๊กอินขอแท็บร้านค้าภายใน 5 วินาทีล่าสุด และการเผยแพร่แต่ละครั้งจะอ่านแท็บใหม่: เกมอาจแทนที่ entity ของไอเทมที่วางขายได้แม้ในขณะที่หน้าต่างปิดอยู่ ผลการอ่านที่เก่ากว่า 5 วินาทีจะถือว่าไม่มีอยู่สำหรับ `Get`, `GetItems` และ `ReadSnapshot` แม้ว่าจะไม่มีการสแกนใดทำงานอีกแล้วก็ตาม ดังนั้นให้ขอต่อไปทุก 250–1000 ms ขณะที่แสดงแท็บ
- **หลายแท็บ: `ScanMerchantTabs()`** `ScanMerchantTabs()` เป็นวิธีเดียวที่จะทำให้หลายแท็บยังคงถูกเผยแพร่: มันจะขอ id แรก ซึ่งบอกโฮสต์ว่ามีปลั๊กอินต้องการแท็บร้านค้า แล้วจึงขอการสแกนแบบเต็ม ซึ่งจะอ่านทุกแท็บที่โหลดแล้ว `Scan(id)` ของ id ร้านค้าเพียงตัวเดียวจะอ่านแค่แท็บนั้น และแท็บอื่นจะหายไปภายใน 5 วินาที ใช้มันเฉพาะในปลั๊กอินที่แสดงแท็บเดียวซึ่งเคยเห็นเป็น `Ready` แล้วเท่านั้น คำขอ `Scan(id)` สองครั้งในเฟรมเดียวกันจะแทนที่กันเอง (โฮสต์ก่อน desktop 426 เก็บคำขอที่ค้างอยู่ไว้เพียงหนึ่งรายการ) ดังนั้น `Scan(10100); Scan(10101);` จะอ่านแค่ `10101` อย่าไล่ตรวจ id ทั้ง 64 ตัวด้วย `Scan(id)` ทีละตัวต่อเฟรมเพื่อหาแท็บที่โหลดแล้ว: การสแกนแต่ละครั้งจะไล่ดูทั้งต้นไม้ UI ของเกม
- **address ของไอเทมเปลี่ยนได้** เกมจะแทนที่ entity ของไอเทมที่วางขายทุกครั้งที่อัปเดตรายการขาย (ไอเทมถูกวางขาย, ช่วงผ่อนผันสั้น ๆ สำหรับแก้ไขสิ้นสุด, การล็อกสิ้นสุด) ให้เก็บข้อมูลตาม id ของแท็บ + `SlotX` / `SlotY` + `Path` ห้ามเก็บตาม `Address` และส่งให้ `ReadItemListing`, `ReadItemGrantedSkills` และการเรียก `ReadItem*` อื่น ๆ เฉพาะ `Address` จากการสแกนภายในหนึ่งวินาทีล่าสุดเท่านั้น
- **สี่เหลี่ยมมีเฉพาะเมื่ออยู่บนหน้าจอ** `Grid.Valid` และ `ScreenValid` ของไอเทมแต่ละชิ้นพร้อม `ScreenX` / `ScreenY` / `ScreenW` / `ScreenH` จะถูกตั้งค่าเฉพาะขณะที่กริดของแท็บนั้นอยู่บนหน้าจอ ช่องของกริดนี้ไม่จำเป็นต้องเป็นสี่เหลี่ยมจัตุรัส: ให้ใช้สี่เหลี่ยมของไอเทมเอง ไม่ใช่ `Grid.CellSize`
- นี่เป็น contract ระดับข้อมูลสำหรับ id เหล่านี้ (ไม่มีการเปลี่ยน ABI, SDK ยังคงเป็น v6) โฮสต์ที่เก่ากว่าจะไม่เผยแพร่ id เหล่านี้เลย และ `GetName(10100)` ของมันจะคืน `"Inventory_10100"` โฮสต์ก่อนที่จะมี id เหล่านี้เคยแสดงแท็บที่โหลดแล้วใน `GetAll()` ภายใต้ id ติดลบ: อย่าพึ่งพาสิ่งนั้น

### การอ่านรายการขาย (`ReadItemListing`) (desktop 395+)

`ReadItemListing(item)` อ่านรายการขายของไอเทมหนึ่งชิ้นจากเกม: โน้ตที่ติดอยู่กับไอเทม ราคาในโน้ตนั้น และสถานะการล็อกของไอเทม การเรียกแต่ละครั้งจะอ่านเกมใหม่ (ไม่มีการแคชใด ๆ) และเรียกได้จากทุกเธรด `item` คือ `Address` ของไอเทมใน inventory จากการสแกนภายในหนึ่งวินาทีล่าสุด หรือ WorldItem บนพื้น

```cpp
PluginSDK::ItemListing l = ctx()->Inventory.ReadItemListing(item.Address);
if (!l.Supported) {
    // โฮสต์ที่เก่ากว่า: ไม่มีการเรียกนี้
} else if (l.Status == 1) {
    if (l.HasPrice) {
        // "~b/o 75 divine": l.PriceKind == PSDK_LISTING_PRICE_BO, l.Amount == 75.0, l.Currency == "divine"
    }
    if (l.Locked) {
        // เกมแสดงรูปแม่กุญแจ l.LockUntilUnix เป็นค่าประมาณว่ามันจะหายไปเมื่อใด
    }
} else if (l.Status == -2) {
    // ตอนนี้โฮสต์อ่านหน่วยความจำของเกมไม่ได้: ขอใหม่ภายหลัง
}
```

| ฟิลด์ของ `ItemListing` | ความหมาย |
|---|---|
| `Supported` | เป็น `false` บนโฮสต์ที่เก่ากว่าการเรียกนี้ (`HasItemListing()` บอกได้ล่วงหน้า) |
| `Status` | `1` อ่านได้ (รวมถึงไอเทมที่ไม่มีโน้ต); `-1` อ่านไม่ได้ (ไม่มีไอเทมที่ address นั้นแล้ว หรือเป็นค่าที่โฮสต์ไม่เชื่อถือ); `-2` ตอนนี้โฮสต์อ่านหน่วยความจำของเกมไม่ได้ (ไม่มีเกม หรือยังไม่มีข้อมูลเกมสำหรับเวอร์ชันเกมนี้): ให้ขอใหม่ภายหลัง ฟิลด์อื่นจะถูกเติมเฉพาะเมื่อเป็น `1` |
| `HasNote` / `Note` | ไอเทมมีโน้ต; `Note` คือโน้ตทั้งหมด เป็น UTF-8 |
| `PriceKind` | คำแรกของโน้ต เปรียบเทียบโดยไม่สนตัวพิมพ์ใหญ่เล็ก: `PSDK_LISTING_PRICE_BO` (`~b/o`), `PSDK_LISTING_PRICE_PRICE` (`~price`), `PSDK_LISTING_PRICE_ABO` (`~a/b/o`), `PSDK_LISTING_PRICE_EABO` (`=a/b/o`), `PSDK_LISTING_PRICE_SKIP` (`~skip` ไม่เป็นราคาเลย), `PSDK_LISTING_PRICE_NONE` (ไม่มีโน้ต หรือเป็นคำอื่น) |
| `HasPrice` / `Amount` / `Currency` | โน้ตมีราคา: `Amount` มากกว่า 0 และไม่จำเป็นต้องเป็นจำนวนเต็ม (`5.5`, `1/2` = 0.5); `Currency` คือรหัสสกุลเงินตามที่เขียนไว้ในโน้ต (ดูด้านล่าง) |
| `Locked` / `LockUntilUnix` | เกมแสดงรูปแม่กุญแจบนไอเทม; `LockUntilUnix` คือเวลาที่การล็อกสิ้นสุด เป็นวินาที unix (0 = ไม่มี) และเป็นค่าประมาณ (ดูด้านล่าง) |
| `EditGrace` | เกมทำเครื่องหมายว่ารายการขายนี้อยู่ในช่วงผ่อนผันสั้น ๆ สำหรับแก้ไขหลังการเปลี่ยนราคา ก่อนการล็อกจะเริ่ม |
| `Secured` | เกมทำเครื่องหมายว่ารายการขายนี้ถูกผู้ซื้อจองไว้แล้ว |
| `CannotRemove` | เกมทำเครื่องหมายว่ารายการขายนี้เป็นรายการที่ผู้ขายยังเอาออกไม่ได้ในตอนนี้ |

- **เวลาสิ้นสุดการล็อกเป็นค่าประมาณ** `Locked` สะท้อนรูปแม่กุญแจของเกม เซิร์ฟเวอร์ของเกมจะปลดล็อกด้วยการอัปเดต ซึ่งบางครั้งเร็วกว่า `LockUntilUnix`; `Locked` ที่มีเวลาสิ้นสุดผ่านไปแล้วหมายความว่าการอัปเดตนั้นยังมาไม่ถึง ให้อ่านรายการขายใหม่หลังการสแกนครั้งถัดไป แทนการนับถอยหลังทีละวินาที
- **`EditGrace`, `Secured` และ `CannotRemove`** สะท้อนเครื่องหมายที่เกมเก็บไว้บนรายการขาย ให้แสดงเป็นคำใบ้จากเกม: เกมเป็นผู้ตัดสินว่าจะยอมให้ผู้เล่นเปลี่ยนราคาหรือเอาไอเทมออกได้หรือไม่
- **รหัสสกุลเงิน** `Currency` คือรหัสตามที่เขียนไว้ในโน้ต เช่น `"divine"`: ให้เปรียบเทียบสตริง ไม่มี id สกุลเงินแบบตัวเลข โน้ตที่พิมพ์เองอาจมีคำใดก็ได้ที่ยาว 1 ถึง 31 ตัวอักษร ASCII ดังนั้นให้ถือว่ารหัสที่คุณไม่รู้จักเป็นรหัสที่ไม่ทราบ รหัสในรายการราคาของเกมเอง ณ เวลาที่เขียน เรียงตามลำดับของมัน:

| รหัส | สกุลเงิน |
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

- **การเรียกแบบดิบ** `HostAbi::read_item_listing(item, &abi, note, note_size)`: ให้ตั้ง `abi.size_bytes = sizeof(ItemListingAbi)` ก่อน โฮสต์จะเติมข้อมูลไม่เกินจำนวนไบต์นั้น เขียนจำนวนไบต์ที่เติมกลับลงใน `size_bytes` และไม่แตะไบต์ที่อยู่ถัดไป โน้ตจะมาพร้อม NUL ปิดท้ายและถูกตัดที่ขอบของตัวอักษรเพื่อให้พอดี การส่ง `note` เป็น NULL หรือ `note_size` เป็น 0 จะขอเพียง `abi.note_bytes` ซึ่งเป็นความยาวเต็มของโน้ต การเรียกนี้คืนค่า `Status` ตามด้านบน และคืน `0` เมื่อ `abi` เป็น NULL หรือ `size_bytes` ของมันไม่ครอบคลุม `flags` `ReadItemListing` ทำทั้งหมดนี้ให้คุณ และจะขอใหม่เมื่อโน้ตยาวเกิน 1 KiB

### สกิลที่ไอเทมมอบให้ (`ReadItemGrantedSkills`) (desktop 395+)

ไอเทมบางชิ้นมอบสกิลให้: อมูเล็ตที่สุ่มได้สกิลหนึ่งจากหลายสกิล, ไม้เท้า (staff), คทา (sceptre) `ReadItemMods` แสดง mod ที่อยู่เบื้องหลัง แต่ไม่แสดงตัวสกิล `ReadItemGrantedSkills(item)` จะแสดงรายการสกิลเอง พร้อมเลเวลของเจมของแต่ละสกิล ใช้ได้กับไอเทมทุกชิ้น: ที่สวมใส่อยู่, ในกระเป๋าหรือแท็บ stash, ในแท็บร้านค้า หรือบนพื้น (WorldItem)

```cpp
PluginSDK::GrantedSkillList g = ctx()->Inventory.ReadItemGrantedSkills(item.Address);
if (g.Supported && g.Status > 0) {
    for (const PluginSDK::GrantedSkill& s : g.Skills) {
        // s.Name:  ชื่อของเจมในภาษาของเกม เป็น UTF-8 (ปกติคือชื่อของสกิล)
        // s.Path:  path metadata ของมัน "Metadata/Items/Gems/SkillGem..." (เปรียบเทียบโดยไม่สนตัวพิมพ์ใหญ่เล็ก)
        // s.Level: 1-40 หรือ -1 เมื่ออ่านไม่ได้
    }
}
```

- `Status`: จำนวนสกิล (`Skills` เก็บไว้ตามลำดับของไอเทม); `0` ไอเทมไม่มอบสกิลใดเลย (เข็มขัด, ไอเทมส่วนใหญ่); `-1` อ่านไม่ได้; `-2` ตอนนี้โฮสต์อ่านหน่วยความจำของเกมไม่ได้: ให้ขอใหม่ภายหลัง `Supported` เป็น `false` บนโฮสต์ที่เก่ากว่าการเรียกนี้ (`HasGrantedSkills()` บอกได้ล่วงหน้า)
- `Name` คือชื่อของเจม ซึ่งปกติเป็นชื่อของสกิล แต่อาจสั้นกว่าชื่อของสกิลเอง (เช่น "Skeletal Warrior" ของคทา สำหรับสกิล "Skeletal Warrior Minion") ชื่อจะมาในภาษาของเกม (ดู "ข้อความไอเทมแบบแปลภาษา" ด้านล่าง) หากต้องการคีย์ที่ไม่เปลี่ยนตามภาษา ให้ใช้ `Path` และเปรียบเทียบโดยไม่สนตัวพิมพ์ใหญ่เล็ก (เกมเขียนบาง path ด้วย `items` ตัวพิมพ์เล็ก)
- `Level` เป็น -1 เมื่อโฮสต์อ่านไม่ได้ แต่ส่วนที่เหลือของรายการยังใช้ได้
- `GemEntity` ซึ่งเป็น entity ของเจม จะเปลี่ยนทุกครั้งที่เกมส่งไอเทมมาใหม่ เช่นเดียวกับ `item.Address`: อย่าเก็บมันไว้
- การเรียกแต่ละครั้งจะอ่านเกมใหม่: ให้อ่านสกิลของไอเทมครั้งเดียว (สำหรับแท็บร้านค้า ครั้งเดียวต่อการสแกนใหม่แต่ละครั้ง) ไม่ใช่ทุกเฟรม
- **การเรียกแบบดิบ** `HostAbi::enumerate_item_granted_skills(item, cb, userdata)` จะเยี่ยม `GrantedSkillAbi` หนึ่งตัวต่อหนึ่งสกิล (สตริงของมันใช้ได้เฉพาะระหว่าง callback; `cb` คืน 0 เพื่อหยุด; `cb` ที่เป็น NULL จะนับอย่างเดียว) และคืนจำนวนที่เยี่ยม หรือ -1 / -2 ตามด้านบน

### หน้าต่าง "The Well of Souls" (`ReadUnveilOptions`) (desktop 396+)

The Well of Souls คือหน้าต่างที่ใช้เปิดเผย mod ที่ยังไม่ถูกเปิดเผยของไอเทม: ผู้เล่นวางไอเทมลงในช่องของบ่อแล้วกด Reveal เกมจะเสนอ mod สามตัว จากนั้นผู้เล่นคลิกเลือกหนึ่งตัวแล้วกด Confirm ข้อความบนหน้าจอไม่ได้บอก tier `ReadUnveilOptions()` จะแสดงรายการข้อเสนอที่อยู่บนหน้าจอ แต่ละรายการมีแถว Mods.dat ของมัน ค่าที่สุ่มได้ และ tier สำหรับไอเทมในช่อง โดยใช้หมายเลขเดียวกับ tooltip ขั้นสูงของเกม การเรียกแต่ละครั้งจะอ่านเกมใหม่ (ไม่มีการแคชใด ๆ) และเรียกได้จากทุก thread

```cpp
// ระหว่างที่หน้าต่างเปิดอยู่: ไม่กี่ครั้งต่อวินาที ไม่ใช่ทุกเฟรม
if (now - lastWellRead >= std::chrono::milliseconds(250)) {
    lastWellRead = now;
    PluginSDK::UnveilOptionList offers = ctx()->Inventory.ReadUnveilOptions();
    if (offers.Supported && offers.Status > 0) {
        for (const PluginSDK::UnveilOption& o : offers.Options) {
            // o.Index: หมายเลขตัวเลือกของเกม (0, 1, 2 ตามลำดับที่แสดง); o.Selected: ตัวที่ถูกคลิก
            // o.Id / o.Hash32 / o.Level / o.GenerationType (1 prefix, 2 suffix): แถว Mods.dat ของมัน
            // o.Tier จาก o.TierCount: 1 = ดีที่สุดสำหรับคลาสของไอเทมในช่อง; 0 = ไม่มี tier
            // o.ItemEntity: ไอเทมในช่อง
            std::string line = std::to_string(o.Index) + " " + o.Id + " T" + std::to_string(o.Tier);
            for (int32_t v : o.Values) line += " " + std::to_string(v);   // ค่าดิบที่สุ่มได้
            ctx()->Log.Info(line.c_str());   // "0 LocalAddedLightningDamageTwoHand6 T5 3 97" บนหน้าไม้ (crossbow)
        }
    }
}
```

รายละเอียดของ contract:

- **เฉพาะข้อเสนอที่อยู่บนหน้าจอ** `Status`: จำนวนข้อเสนอ (`Options` เก็บไว้ตามลำดับตัวเลือกของเกม); `0` ไม่มีบนหน้าจอ (หน้าต่างปิดอยู่, เปิดอยู่แต่ยังไม่ได้ Reveal หรือหาไม่พบ); `-1` อ่านไม่ได้ (ค่าที่โฮสต์ไม่เชื่อถือ; ไม่มีการคืนรายการเพียงบางส่วน); `-2` ตอนนี้โฮสต์อ่านหน่วยความจำของเกมไม่ได้ (ไม่มีเกม หรือยังไม่มีข้อมูลเกมสำหรับเวอร์ชันเกมนี้): ให้ขอใหม่ภายหลัง ค่า `-1` อาจเป็นเพียงชั่วขณะ (การอ่านที่ชนกับ Reveal, การสุ่มใหม่ หรือการคลิก): ให้เก็บรายการที่ดีล่าสุดไว้และขอใหม่ในการ poll ครั้งถัดไป `Supported` เป็น `false` บนโฮสต์ที่เก่ากว่าการเรียกนี้ (`HasUnveilOptions()` บอกได้ล่วงหน้า) เกมยังเก็บข้อเสนอชุดล่าสุดไว้ในหน่วยความจำหลังปิดหน้าต่างและก่อน Reveal ครั้งถัดไป แต่การเรียกนี้จะไม่รายงานข้อเสนอเหล่านั้นเลย
- **ให้ poll ระหว่างที่หน้าต่างเปิดอยู่** อย่างมากไม่กี่ครั้งต่อวินาที (ทุก 250–500 ms) ไม่ใช่ทุกเฟรม ระหว่างแอนิเมชันการเปิดเผย ข้อเสนอจะปรากฏทีละรายการ จำนวนจึงอาจเพิ่มจาก 1 เป็น 3 ภายในการเรียกไม่กี่ครั้ง การเรียกแต่ละครั้งจะค้นหา UI ของเกมตั้งแต่ root ของมัน เหมือน `FindElements` ที่เริ่มจาก root ดังนั้นให้ poll เฉพาะในที่ที่บ่ออาจเปิดอยู่ได้ และหากเป็นไปได้ ไม่ควรเรียกจาก `DrawUI` ทุกเฟรม
- **ใช้ `Index` (และ `Hash32`) เป็นคีย์ของข้อเสนอ** ห้ามใช้ address: เกมสร้าง element ของข้อเสนอใหม่ทุกครั้งที่ Reveal และไอเทมเดิมจะได้รับข้อเสนอ mod ชุดเดิมอีกครั้ง `Selected` เป็น `true` บนข้อเสนอที่ผู้เล่นคลิก (ยังไม่ได้กด Confirm) และถูกเลือกได้อย่างมากหนึ่งข้อเสนอ
- **ตัว mod** `Id`, `Hash32` และ `Level` คือ `Id` (ASCII), `HASH32` และ `Level` ของแถว Mods.dat ของมัน: ให้จับคู่ด้วย `Hash32` หรือ `Id` ห้ามจับคู่ด้วยข้อความบนหน้าจอ `GenerationType` เป็น 1 สำหรับ prefix, 2 สำหรับ suffix หรือ 3 (GenerationType 3 ของ Mods.dat) ส่วน mod ชนิดอื่นจะทำให้การเรียกทั้งหมดได้ `-1` `AffixName` คือชื่อ affix ในภาษาของเกม เป็น UTF-8 (ดู "ข้อความไอเทมแบบแปลภาษา" ด้านล่าง)
- **`Tier`** คือหมายเลขที่ tooltip ไอเทมขั้นสูงของเกม (Alt) แสดงสำหรับ mod นั้นบนไอเทมนั้น โดย 1 = ดีที่สุด มาจากแคตตาล็อก mod แยกตามคลาสของ POEFixer สำหรับคลาสของไอเทมในช่อง; `TierCount` คือจำนวน tier ที่ mod นั้นมีในคลาสนั้น `0` (และ `TierCount` เป็น 0) หมายถึงไม่มี tier: mod ที่ไม่มี tier (mod ของ lich ทั้ง Amanamu, Ulaman และ Kurgal มีเพียงแถวเดียวต่อ stat), mod ที่แคตตาล็อกไม่ได้ระบุไว้สำหรับคลาสนี้ หรืออ่านไอเทมในช่องไม่ได้ หลังแพตช์ของเกม tier จะเป็นปัจจุบันเท่ากับแคตตาล็อก mod ของโฮสต์
- **`Values`** คือค่า stat ดิบที่สุ่มได้ของ mod ตามลำดับ stat ของมัน (ไม่เกิน 8 ค่า) เหมือนที่ `ReadItemMods` ให้ mod ของไอเทม: "Adds 3 to 97 Lightning Damage" คือ `{3, 97}`; stat บางตัวถูกปรับสเกลเมื่อแสดงบนหน้าจอ เช่น โอกาสคริติคอล +1.56% คือ `156`
- **ไอเทมในช่อง** `ItemEntity` (เหมือนกันในทุกข้อเสนอ) คือไอเทมในช่องของบ่อ หรือ 0 เมื่อโฮสต์อ่านไม่ได้ (เมื่อนั้น `Tier` ทุกตัวเป็น 0) ส่งมันให้ `ReadItemMods`, `ReadItemPath` หรือการเรียก `ReadItem*` อื่น ๆ ได้; เกมจะส่งไอเทมมาใหม่ระหว่างที่หน้าต่างเปิดอยู่ ดังนั้นให้ใช้ค่าจากการเรียกล่าสุดและอย่าเก็บไว้ ช่องนี้ยังเป็น inventory ด้วย คือ inventory ที่ชื่อ `Unveiling1`: หา id ของมันใน `GetAll()` ด้วย `GetName(inv.InventoryId)` (34 ในเกมปัจจุบัน; id ของ inventory ในเกมอาจเปลี่ยนเมื่อมีแพตช์ จึงควรหาจากชื่อ) แล้วเรียก `Scan(id)` และอีกหนึ่งหรือสองเฟรมต่อมาจึงใช้ `GetItems(id)` / `ReadSnapshot(id)` (เรียก `Scan(id)` ต่อไประหว่างที่อ่านมัน) วิธีนี้ใช้ได้ทั้งก่อน Reveal และหลังปิดหน้าต่าง: ไอเทมยังอยู่ในช่อง mod ที่ยังไม่ถูกเปิดเผยของไอเทมจะอ่านผ่าน `ReadItemMods` ได้เป็นแถว Mods.dat `VeiledPrefix` หรือ `VeiledSuffix`
- **การเรียกแบบดิบ** `HostAbi::enumerate_unveil_options(cb, userdata)` จะเยี่ยม `UnveilOptionAbi` หนึ่งตัวต่อหนึ่งข้อเสนอ ตามลำดับตัวเลือกของเกม (สตริงของมันใช้ได้เฉพาะระหว่าง callback; `cb` คืน 0 เพื่อหยุด; `cb` ที่เป็น NULL จะนับอย่างเดียว) และคืนจำนวนที่เยี่ยม หรือ 0 / -1 / -2 ตามด้านบน ต่างจาก visitor struct ตัวอื่น `UnveilOptionAbi` อาจขยายที่ส่วนท้ายได้: ฟิลด์แรก `size_bytes` คือขนาดของ struct ของโฮสต์ และฟิลด์หนึ่งจะมีอยู่ก็ต่อเมื่ออยู่ภายใน `size_bytes` ทั้งหมด `ReadUnveilOptions` จัดการเรื่องนี้ให้: บนโฮสต์ที่เก่ากว่า ฟิลด์ที่อยู่เลย struct ของมันจะคงค่าเริ่มต้นไว้

### Mod ของไอเทม: สอง API สองขอบเขต

`ComponentsService::ReadMods(addr)` คืนเฉพาะ flag สรุป (`IsCorrupted`, `IsRelic`, `IsSplit`, `IsMirrored`, `IsSynthesised`, `IsIdentified`, `Rarity`, `ItemLevel`, `RequiredLevel`, `CraftedModCount`) **ไม่ได้** บรรจุรายการ mod ต่อประเภท

สำหรับภาพรวมทั้งหมด (สรุป + รายการ mod) ให้ใช้ `InventoryService::ReadItemMods(entityAddr)`:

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

การอ่านโดยตรงต่อเอนทิตีอื่น ๆ (ถูกกว่าการสแกนใหม่เมื่อคุณมี address ของไอเทมอยู่แล้ว):

```cpp
int          rarity = ctx()->Inventory.ReadItemRarity(item.Address);
int          stack  = ctx()->Inventory.ReadItemStackCount(item.Address);
std::string  base   = ctx()->Inventory.ReadItemBaseTypeName(item.Address);
std::string  uniq   = ctx()->Inventory.ReadItemUniqueName(item.Address);
std::string  path   = ctx()->Inventory.ReadItemPath(item.Address);
```

**ไอเทมบนพื้นผ่าน inventory API** การอ่าน `Inventory.ReadItem*` ทั้งห้าด้านบน (และ `ReadItemMods`) รับ ทั้ง address ของไอเทมในอินเวนทอรี่ และ address ของ WorldItem container address ของ container จะถูก resolve เป็นไอเทมด้านในก่อนอ่านโดยอัตโนมัติ ดังนั้นโค้ดปลั๊กอินชุดเดียวกันใช้ได้ทั้งกับไอเทมในกระเป๋าและไอเทมบนพื้น:

```cpp
// `addr` may be either an inventory item address or a WorldItem container.
PluginSDK::ItemMods im = ctx()->Inventory.ReadItemMods(addr);
int          rarity   = ctx()->Inventory.ReadItemRarity(addr);
std::string  baseName = ctx()->Inventory.ReadItemBaseTypeName(addr);
```

หากคุณต้องการ address ของ component ภายในไอเทมโดยตรง (เช่น เพื่อเรียก `ctx()->Components.ReadStack(...)` หรือเดิน socket) ให้ใช้ `Entities.GetWorldItemInner` จากหัวข้อ 7 แทน

**ข้อความ mod แบบในเกม + สถิติพื้นฐาน / สถิติรวม (v6, 2026-06-24).** แปลง stat key ใด ๆ ให้เป็นข้อความเดียวกับที่ tooltip ในเกมแสดง และอ่านค่าป้องกันพื้นฐานของไอเทมรวมถึงคุณสมบัติ map/waystone แบบรวม:

```cpp
// แสดง mod ในแบบเดียวกับที่เกมแสดง เช่น "19% increased Monster Damage"
for (const auto& m : im.ExplicitMods) {
    std::string text = ctx()->Inventory.FormatStat(m.StatKey, m.Value0, m.Value1);
    if (!text.empty()) { /* draw `text` */ }
}

// ค่าป้องกันพื้นฐานของไอเทม EnergyShield คือค่าที่คำนวณแล้ว (แบบในเกม)
// Ward/Armour/Evasion คือค่าพื้นฐานของไอเทม Valid == false เมื่อไอเทม
// ไม่มี Armour component (สกุลเงิน, เพชร, เครื่องประดับ, waystone, ...)
PluginSDK::ItemBaseStats bs = ctx()->Inventory.ReadItemBaseStats(item.Address);
if (bs.Valid) { /* bs.EnergyShield, bs.Ward, bs.Armour, bs.Evasion */ }

// สถิติรวมที่ใช้ stat id เป็น key — เช่น Item Rarity ของ waystone (8103),
// Pack Size (8104), Monster Rarity (8105), Monster Effectiveness (8106),
// Waystone Drop Chance (8107)
for (const auto& [statId, value] : ctx()->Inventory.ReadItemAggregatedStats(item.Address)) {
    // map statId -> label ด้วยตัวเอง; ค่าเป็น signed percentage
}
```

`FormatStat` ใช้ชุดคำอธิบาย stat `.csd` ของโฮสต์ (ดาวน์โหลดในการใช้งานครั้งแรก) ดังนั้นจะคืนค่าสตริงว่างจนกว่าข้อมูลนั้นจะพร้อม — ให้ใช้ field `Mod` แบบ raw เป็น fallback แทน `ReadItemBaseStats` / `ReadItemAggregatedStats` รับทั้ง address ของไอเทมในอินเวนทอรี่ และ address ของ WorldItem container ส่งค่าตามที่อยู่ใน `Mod` ได้เลย: ข้อความจะแสดงตัวเลขในหน่วยเดียวกับที่เกมแสดง (1746 ของ `base_life_regeneration_rate_per_minute` จะเป็น `29.1 Life Regeneration per second`)

**ข้อความไอเทมแบบแปลภาษา (โฮสต์ 347+).** ชื่อ base type และ mod มาเป็น UTF-8 ในภาษาของไคลเอนต์เกม: `InventoryItem.BaseTypeName`, `ReadItemBaseTypeName`, `Mod.AffixName`, `Base.BaseTypeName`, `Flask.BaseType`, `Charm.BaseType` และ `MonsterMod.Name` ส่วน `Player.Name` ก็เป็น UTF-8 เช่นกัน บนไคลเอนต์ภาษาเกาหลี Seal Relic จะแสดงเป็น `인장 유물` ไม่ใช่ `Seal Relic` โฮสต์ก่อน 347 แปลงอักขระที่ไม่ใช่ ASCII ทุกตัวเป็น `?` (`?? ??`) `InventoryItem.UniqueName` และ `ReadItemUniqueName` เป็นภาษาอังกฤษในทุกภาษาของเกม: เป็นชื่อเฉพาะของไอเทม unique (ชิ้นที่ยังไม่ได้ identify จะได้ชื่อจากภาพ (art) ของมัน) หรือชื่อสุ่มของไอเทม rare ที่ identify แล้ว ดังนั้นการมีชื่อในฟิลด์นี้จึงไม่ได้พิสูจน์ว่าไอเทมเป็น unique `Flask.Name` และ `Charm.Name` เก็บชื่อนั้นเมื่อไอเทมมีชื่อ มิฉะนั้นจะเป็น base type ที่แปลภาษาแล้ว ส่วน `Path`, `Mod.Name`, `Mod.StatKey` และ `Mod.Id` ยังคงเป็น identifier แบบ ASCII ให้เปรียบเทียบสตริงเหล่านี้ทีละ byte หรือแบบไม่สนตัวพิมพ์เล็ก/ใหญ่เฉพาะ ASCII: `std::tolower` บน `char` ธรรมดาไม่รองรับ UTF-8 `Ui.FindPanelByStringId` ก็เปรียบเทียบ id แบบ UTF-8 เช่นกัน ในรูปแบบเดียวกับที่ `Ui.GetText` / `Ui.GetStringId` คืนค่ามา

`FormatStat` คืนค่าเป็นภาษาอังกฤษเสมอ ส่วน `FormatStatLocalized` คืนข้อความเดียวกันในภาษาของเกมที่คุณเลือก ปลั๊กอินจึงจับคู่กับสิ่งที่ผู้เล่นเห็นในเกมได้:

```cpp
// "Korean", "Russian", "Simplified Chinese", ... หรือ "ko", "ru", "zh-CN", ...
bool pending = false;
std::string ko = ctx()->Inventory.FormatStatLocalized(m.StatKey, m.Value0, m.Value1, "Korean", &pending);
if (pending) {
    // โฮสต์ยังโหลดภาษานี้อยู่: ให้ขอใหม่ในเฟรมถัดๆ ไป และอย่าแคชผลลัพธ์ที่ว่าง
} else if (ko.empty()) {
    // ไม่มีข้อความ: ไม่รู้จักภาษาหรือ stat, เป็นโฮสต์ที่โหลดชุด .csd ไม่สำเร็จ หรือเป็นโฮสต์ก่อน 347
}
```

ภาษา: `English`, `French`, `German`, `Portuguese`, `Russian`, `Thai`, `Traditional Chinese`, `Simplified Chinese`, `Spanish`, `Korean`, `Japanese` (ตัวพิมพ์เล็กหรือใหญ่ก็ได้) หรือโค้ดสั้น `en`, `fr`, `de`, `pt`/`pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko`, `ja` ส่วน `nullptr`, `""` และ `"English"` จะคืนข้อความของ `FormatStat` คำขอแรกสำหรับภาษาหนึ่งๆ เมื่อชุด `.csd` ของโฮสต์โหลดเสร็จแล้ว จะ parse ภาษานั้นในเบื้องหลังโดยใช้เวลาน้อยกว่าหนึ่งวินาทีมาก ระหว่างนั้นการเรียกจะคืนสตริงว่างและตั้งค่า `pending` โฮสต์ดึงข้อความจากไฟล์ `.csd` ที่ดาวน์โหลดอยู่แล้ว ซึ่งมีครบทุกภาษา จึงไม่มีการดาวน์โหลดเพิ่ม stat ที่เกมไม่เคยแปลจะยังคงเป็นข้อความภาษาอังกฤษ เหมือนในเกม ส่วนโฮสต์ที่อ่าน `stat_descriptions.csd` ของตัวเองไม่ได้จะตอบทุก stat เป็นภาษาอังกฤษ ตั้งแต่ desktop 371 ภาษาของไคลเอนต์คือ `ctx()->Lang.GameLanguage().csdName` (§5, "ภาษาของโปรแกรมและภาษาของเกม") โฮสต์รุ่นเก่าไม่ตรวจจับภาษานี้: ให้ส่งภาษาที่คุณต้องการเอง ตัวอย่างเช่น ปลั๊กอินที่รู้จัก label Highlight Items อยู่แล้วจะรู้ว่าไคลเอนต์ใช้ภาษาอะไร

### ขวดยาและ charm (Flasks & charms)

`ctx()->Flasks` เป็นมุมมองอำนวยความสะดวกบน utility belt (เข็มขัดขวดยา, `Inventory[12]`) โดยรวม charges สถานะ active และต้นทุนต่อการใช้หนึ่งครั้งของแต่ละขวด/charm ไว้ให้ คุณจึงไม่ต้องประกอบ component Charges, Buffs ของผู้เล่น และกริด inventory เข้าด้วยกันเอง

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

`GetFlask(slot)` / `GetCharm(slot)` คืน `std::nullopt` เมื่ออยู่นอกช่วงหรือไม่ได้อยู่ในเกม ส่วนช่องที่ติดตั้งไว้แต่ว่างจะคืนค่าที่มี `Valid == false` `AllFlasks()` / `AllCharms()` คืนรายการจำนวน `FlaskSlotCount()` / `CharmSlotCount()` เสมอ (2 / 3 ใน POE2) รวมถึงช่องที่ว่าง คุณจึงใช้ index ตามตำแหน่งบนเข็มขัดได้

| `Flask` field | Meaning |
|---|---|
| `ChargesCurrent`  | charges ที่เก็บอยู่ในขณะนี้ |
| `PerUseBase`      | charges ที่การใช้หนึ่งครั้งต้องเสีย (ค่า raw) |
| `PerUseEffective` | `PerUseBase` หลังรวม mod "increased charges used" ของขวดเอง |
| `Usable`          | `PerUseBase > 0 && ChargesCurrent >= PerUseEffective` |
| `Active`          | buff ของขวดกำลังทำงานอยู่ (อ่านจาก Buffs ของผู้เล่น) |
| `IsLife` / `IsMana` | ประเภทขวด (false ทั้งคู่ = ขวด utility ในอนาคต) |
| `Name` / `BaseType` / `Path` | ชื่อที่แสดง (unique → fallback เป็น base), base type, metadata path |
| `EntityAddress`   | เอนทิตีไอเทม — ส่งให้ `ReadItemMods` เพื่อดึงรายการ mod |
| `ModCount`        | ตัวบอกใบ้ว่าไอเทมมี mod กี่รายการ |

`Charm` มี field เดียวกัน ยกเว้น `PerUseEffective`, `Usable`, `IsLife`, `IsMana`

**การอ่านรายการ mod** mod ของ flask/charm ไม่ได้ฝังรวมมาให้ — `ModCount` เป็นเพียงตัวบอกใบ้ หากต้องการ affix จริง ให้ส่ง `EntityAddress` ให้ตัวอ่าน mod ของ inventory จากหัวข้อย่อยก่อนหน้า:

```cpp
if (auto f = ctx()->Flasks.GetFlask(0); f && f->Valid) {
    PluginSDK::ItemMods mods = ctx()->Inventory.ReadItemMods(f->EntityAddress);
    for (const auto& m : mods.ExplicitMods) { /* m.AffixName, m.StatKey, m.Value0 */ }
}
```

**ข้อจำกัด** `PerUseEffective` นำมาใช้เฉพาะ mod "increased charges used" ของ *ตัวขวดเอง* เท่านั้น stat passive ระดับผู้เล่น `flask_charges_used_positive_percentage` ยังไม่ถูกนำมารวม ดังนั้น `PerUseEffective` อาจต่ำกว่าความเป็นจริงเมื่อ passive เพิ่ม charges ที่ใช้ ส่วน `ChargesCurrent`, `Active` และรายการ mod นั้นแม่นยำ

---

## 9. UI Tree

ต้นไม้ UI ของเกมถูกเปิดเผยเป็น address ของ element แบบ `uintptr_t` เริ่มจาก root เดิน child ไป และอ่าน field ของ element

วิธีที่สะอาดในการค้นหาแผงที่รู้จักคือชื่อ control ของมัน (ด้านล่าง) ซึ่งเหมือนกันในทุกภาษาของไคลเอนต์ ส่วน `FindPanelByStringId` เปรียบเทียบข้อความที่แปลภาษาแล้ว และเฉพาะของ child โดยตรงของ parent เท่านั้น:

```cpp
uintptr_t gameUiRoot = ctx()->Ui.GetGameUiRoot();
auto shops = ctx()->Ui.FindElements(gameUiRoot, "NPCBuyWindow", PluginSDK::UiMatchKind::ControlName,
                                    /*maxDepth*/ 2, /*visibleOnly*/ true, /*maxResults*/ 1);
uintptr_t shopPanel = shops.empty() ? 0 : shops[0];
if (shopPanel) {
    // panel is on-screen
}
```

การเดินต้นไม้ด้วยมือเมื่อคุณไม่รู้ชื่อ:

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

`GetStringId` และ `GetText` อ่านฟิลด์เดียวกัน คือข้อความที่แสดงของ element เป็น UTF-8 ในภาษาของไคลเอนต์ (`Highlight Items` บนไคลเอนต์ภาษาอังกฤษ, `아이템 강조하기` บนไคลเอนต์ภาษาเกาหลี) ค่านี้ไม่ใช่ตัวระบุที่ไม่ขึ้นกับภาษา ดังนั้น id ที่คุณใช้เปรียบเทียบต้องรู้ค่าของทุกภาษาของไคลเอนต์: ให้จับคู่ด้วยชื่อ control ของ element แทน (ด้านล่าง) หรือหา element จากโครงสร้าง

> `ctx()->Sekhema.GetUiStringId()` ก็อ่านฟิลด์นี้เช่นกัน โดยตัดที่ 255 ไบต์: `SekhemaHelper` ใช้อ่านตัวเลขของ HUD ใน trial ในปลั๊กอินใหม่ให้ใช้ `GetText()`

### ชื่อ control และการค้นหา (`GetControlName`, `FindElements`)

UI element จำนวนมากยังมี **ชื่อ control** ด้วย: ชื่อภายในของ element ใน engine (`death_screen`, `respawn_button`, `NPCBuyWindow`) ซึ่งเหมือนกันในทุกภาษาของไคลเอนต์ ปุ่มมักมีชื่อ control แต่ไม่มีข้อความ ส่วน label ลูกของมันมีข้อความแต่ไม่มีชื่อ control element ที่ไม่มีชื่อ control จะคืน `""`

```cpp
std::string name = ctx()->Ui.GetControlName(element);   // "" when the element has none
```

`FindElements` ค้นหาใต้ root แบบ breadth-first (ตื้นที่สุดก่อน) เพื่อหา element ที่ชื่อ control ตรงกับข้อความ (`UiMatchKind::ControlName`) ที่ชื่อ control ขึ้นต้นด้วยข้อความนั้น (`UiMatchKind::ControlNamePrefix`) หรือที่ข้อความแปลตามภาษาตรงกับข้อความนั้น (`UiMatchKind::StringId`):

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

โฮสต์จำกัดทุกการเรียก: `maxDepth` ถูกจำกัดไว้ที่ 32 อ่าน element ได้สูงสุด 4000 ตัว และดู child ได้สูงสุด 2048 ตัวต่อ element `IsVisible()` ตรวจเฉพาะแฟล็กของ element เอง ส่วน `FindElements(..., visibleOnly = true)` ตรวจทั้งสาย ancestor ให้ค้นหาจาก root ที่เล็กที่สุดที่คุณรู้ (แผงที่คุณเคยหาเจอแล้ว) และอย่าค้นหาทุกเฟรม: การค้นหาทั้งต้นไม้มีต้นทุนเป็นการอ่านหน่วยความจำหนึ่งครั้งต่อ element ชื่อ control ต้องเรียนรู้จากเกมที่กำลังรันจริง (dump UI ด้วย `GetControlName` ของแต่ละ element) การที่ชื่อตรงกับ id ของ element ในไฟล์ `.ui` ของเกมเป็นการเดาแรกที่ดี ไม่ใช่กฎ `HasControlNames()` / `HasFindElements()` เป็น false บนโฮสต์ที่เก่ากว่า desktop 365 ซึ่งทั้งสองการเรียกจะคืนผลลัพธ์ว่าง

---

## 10. Render และการฉาย

มีตัวช่วยการฉายสามตัว ระบบพิกัดสองระบบ

**Perspective (โลก 3D → หน้าจอ)** — เป็น projection แบบเดียวกับที่เกมใช้วาดสิ่งของในโลก เหมาะสำหรับ nameplate, debug marker, ตัวบ่งชี้เป้าหมาย:

```cpp
float sx, sy;
if (ctx()->Render.WorldToScreen(e.WorldX, e.WorldY, e.WorldZ, sx, sy)) {
    ImGui::GetBackgroundDrawList()->AddCircleFilled({sx, sy}, 4.f, IM_COL32(255,0,0,255));
}
```

**Isometric (grid → minimap)** — สำหรับ overlay แบบเรดาร์ที่วาดบนแผนที่ใหญ่หรือ minimap ตัวเหล่านี้เคารพการซูม การ pan และการหมุนของแผนที่ที่มองเห็น:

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

สำหรับการคำนวณแบบ batched (ข้ามการเรียกฟังก์ชันต่อเอนทิตี) ให้คว้า transform ครั้งเดียวและทำ projection แบบ inline:

```cpp
PluginSDK::MapTransform t = ctx()->Render.GetLargeMapTransform();
if (t.IsVisible) {
    // dx = gx - t.PlayerGridX; dy = gy - t.PlayerGridY;
    // sx = t.CenterX + (dx - dy) * t.ScaleX;
    // sy = t.CenterY + ((z - snap.Player.TerrainHeight) * worldToGrid - (dx + dy)) * t.ScaleY;
}
// And ctx()->Render.GetMiniMapTransform() for the minimap.
```

ดู `Plugins/Radar/src/Radar.cpp` สำหรับเรดาร์ที่ใช้งานได้ซึ่งสร้างขึ้นบนการเรียกเหล่านี้ทั้งหมด

---

## 11. ภูมิประเทศและตาราง Walkable

ตาราง walkable คือ bitmap แบบ 4-bit ต่อ tile ที่ระบุว่าผู้เล่นสามารถเหยียบเซลล์ภูมิประเทศใดได้บ้าง โฮสต์จะอัปเดตทุกครั้งที่มีการเปลี่ยนพื้นที่ ปลั๊กอินจะได้รับ handle ที่เสถียรซึ่งคงอยู่จนกว่าปลั๊กอินจะปล่อยมัน (ผ่าน RAII)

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

`Width()` นับเป็นเซลล์ สองเซลล์ต่อหนึ่ง byte ดังนั้นหนึ่งแถวคือ `Width() / 2` byte `HeightGridHandle` มีรูปแบบเดียวกันแต่เก็บ `float` หนึ่งค่าต่อ tile (`Data()` เป็น `const float*` พร้อม `ElementCount()` และ `SizeBytes()`)

**อย่าสมัครรับ `OnAreaChange` เพื่อรีเฟรช handle** event จะถูก fire เมื่อ worker ของโฮสต์ตรวจพบการเปลี่ยนพื้นที่ แต่ตาราง walkable ใหม่อาจยังไม่ถูก parse — คุณจะถือ pointer เก่าค้างไว้หนึ่งหรือสองเฟรม แทนที่จะเป็นเช่นนั้น ให้สำรวจทุกเฟรมใน `DrawUI`:

```cpp
auto current = ctx()->Terrain.GetWalkableGrid();
if (current.Data() != m_walkable.Data()) {
    m_walkable = std::move(current);   // swap when the host re-parses
}
```

วิธีนี้ราคาถูก (เรียก ABI หนึ่งครั้ง + เปรียบเทียบ pointer หนึ่งครั้ง) ดูเวอร์ชันโปรดักชันใน `Plugins/Radar/src/Radar.cpp`

ตัวเข้าถึงภูมิประเทศอื่น ๆ:

```cpp
bool  ok        = ctx()->Terrain.IsWalkable(gx, gy);
float worldZ    = ctx()->Terrain.GetTerrainHeight(gx, gy);
float worldToG  = ctx()->Terrain.GetWorldToGridConvertor();

ctx()->Terrain.EnumerateTgtLocations([](const PluginSDK::TgtLocation& loc) {
    // loc.Path, loc.TileX, loc.TileY, loc.X, loc.Y
    return true;  // continue
});
```

### ห้องที่ถูกสร้างขึ้น (`GetAreaRooms`)

พื้นที่หนึ่งประกอบขึ้นจากห้องต่าง ๆ (ไฟล์ `.arm`) `GetAreaRooms()` แสดงรายการห้องที่มีชื่อของพื้นที่ปัจจุบัน: เป็นรายการเดียวกับที่ radar ในตัวของโฮสต์ใช้จับคู่เป้าหมายห้องของมัน (`RoomPattern` ใน `Resources/radar/room_targets.json`) พร้อมขอบเขตและจุดศูนย์กลางของแต่ละห้อง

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

- เซลล์ของ grid คือหน่วยของ `IsWalkable` ตาราง walkable และตำแหน่ง grid ของเอนทิตี
- `GridX` / `GridY` คือจุดที่เป้าหมายห้องของ radar ใช้เป็นจุดเริ่มต้น ก่อนวาดเส้นทาง radar จะขยับจุดนี้ไปยังเซลล์ที่ walkable ส่วนจุดศูนย์กลางเองอาจไม่ walkable ดังนั้นให้ขยับแบบเดียวกันก่อนหาเส้นทางไปยังจุดนั้น
- `IsWalkable(gx, gy)` อ่านตาราง walkable แบบอัดรวม (packed) ได้ถูกต้องบนโฮสต์ที่มี `GetAreaRooms` (`Supported == true`) โฮสต์รุ่นเก่าจะอ่านไบต์ผิดตัวในจุดนี้ หากคุณจำเป็นต้องรองรับโฮสต์เหล่านั้น ให้ถอดรหัส `GetWalkableGrid()` ตามที่แสดงไว้ด้านบน
- `Matches(pattern)` ใช้กฎ `RoomPattern` ของ radar: ชื่อทั้งหมดต้องตรงกัน ไม่สนตัวพิมพ์เล็ก/ใหญ่ของ ASCII `*` ตรงกับลำดับอักขระใด ๆ และไม่มี wildcard อื่น `"*Ritual*"` ตรงกับ `.../Rooms/Ritual_02.arm` แต่ `"Ritual_02.arm"` ไม่ตรง pattern ที่ว่างเปล่าไม่ตรงกับอะไรเลย
- `Ready == false` เมื่อไม่อยู่ในเกม ระหว่างการโหลด และขณะที่โฮสต์ยังอ่านพื้นที่ใหม่อยู่: ยังไม่ทราบห้องของพื้นที่นี้ อย่านำรายการของพื้นที่ก่อนหน้ามาใช้ซ้ำ ให้ถามใหม่ในเฟรมถัด ๆ ไป รายการที่พร้อมแล้วอาจว่างเปล่าได้ `Supported == false` บนโฮสต์รุ่นเก่า
- ห้องที่ไม่มี resource path จะไม่ถูกแสดงในรายการ ไม่ใช่ทุกกลไกของลีกจะเป็นห้องของตัวเองในทุกแผนที่

`GetAreaRooms()` คัดลอกทุกห้อง (ประมาณ 2 µs สำหรับพื้นที่ทั่วไปที่มี 40 ห้อง และประมาณ 10 µs สำหรับ 200 ห้อง) หากต้องการคัดลอกเฉพาะเมื่อรายการเปลี่ยน ให้เก็บผลลัพธ์ล่าสุดไว้ แล้วเปรียบเทียบ `Revision` ของผลลัพธ์นั้นกับ `GetAreaRoomsRevision()` revision ที่ไม่เป็นศูนย์จะระบุรายการที่เผยแพร่แล้วเพียงรายการเดียว และจะไม่ถูกนำกลับมาใช้กับรายการอื่นตลอดเวลาที่โปรแกรมทำงานอยู่ ส่วน revision จะเป็น 0 ทุกครั้งที่รายการยังไม่พร้อม

```cpp
// PluginSDK::AreaRooms m_rooms;  (a plugin member)
if (!m_rooms.Supported || ctx()->Terrain.GetAreaRoomsRevision() != m_rooms.Revision)
    m_rooms = ctx()->Terrain.GetAreaRooms();   // Ready, Revision, Rooms
```

---

## 12. Event

สมัครรับ event ที่ปล่อยมาจากโฮสต์ แต่ละ `Subscribe` จะคืน `Token` ที่คุณสามารถนำไปส่งให้ `Unsubscribe` ในภายหลัง ขณะที่ปลั๊กอินปิดอยู่ โฮสต์จะไม่เรียก callback ใดของมัน แต่ยังเก็บการสมัครไว้: เมื่อ `OnEnable` ครั้งถัดไปทำงานเสร็จ event ของการสมัครเหล่านั้นจะมาอีกครั้ง ดังนั้นให้ unsubscribe ใน `OnDisable` สิ่งที่คุณ subscribe ใน `OnEnable` สำหรับชนิด event ที่คุณไม่เคย unsubscribe เลย (event attach ทั้งสองด้านล่าง) โฮสต์จะยุติการสมัครเดิมเมื่อ `OnEnable` ครั้งถัดไป subscribe ชนิดนั้นอีกครั้ง จึงไม่มี callback ใดถูกเรียกซ้ำสองครั้ง การ unload ปลั๊กอินจะยุติทุกการสมัครที่ยังค้างอยู่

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

ประเภทของ event มีสี่ชนิดคือ `AreaChange`, `Frame`, `GameAttached`, `GameDetached` นอกจากนี้ยังมี `Subscribe(EventKind, callback)` ทั่วไปหากคุณต้องการสร้างตาราง dispatch เอง

`const_cast` จำเป็นเพราะ `Events` มีการเปลี่ยนแปลงตาราง token ภายใน base class คืน `const Context*` เพื่อป้องกันการแก้ไขบริการอื่น ๆ โดยไม่ได้ตั้งใจ

### การจัดกลุ่ม subscription

หากปลั๊กอินของคุณเป็นเจ้าของ subscription หลายตัว รูปแบบของ `ExamplePlugin` เป็นวิธีที่สะอาดในการให้การเปิด/ปิดสมมาตรกัน — รวม token และตัวนับเข้าไว้ใน state struct เดียวและส่งผ่านทุกอย่างผ่านคู่ `SubscribeAll/UnsubscribeAll`:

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

ดู `Plugins/ExamplePlugin/examples/ExampleEvents.h` สำหรับรูปแบบเต็ม

---

## 13. OverlayService — การจับ input, เอนทิตี Useless และการสแกนเอนทิตีแบบขยาย

`ctx()->Overlay` เปิดเผยการร้องขอต่อปลั๊กอินสามรายการที่เปลี่ยนพฤติกรรมระดับโฮสต์ทั้งหมด โฮสต์จัดเก็บสถานะต่อปลั๊กอินโดยใช้ตัวชี้ `this` ของคุณเป็นคีย์ และรวมด้วย OR กับแฟล็กบิลต์อินของโฮสต์เอง (การมองเห็นเมนูหลัก, การล็อก AutoCraft, ตัวเลือก Add-Entity-from-Map บิลต์อินของโฮสต์, แฟล็กของปลั๊กอินอื่น ๆ ทุกตัว) ถูกล้างอัตโนมัติเมื่อปลั๊กอินถูกปิดใช้งาน/unload — ปลั๊กอินที่ crash หรือมีบั๊กไม่สามารถทำให้ overlay ติดค้างในสถานะแปลก ๆ อย่างถาวรได้

### SetIncludeSleepingEntities

โดยค่าเริ่มต้น `EntitiesService.Enumerate` และ `Snapshot.Entities` จะซ่อนเอนทิตีที่มี `EntityState::Useless` (ตัวกรอง "หลับ" ของโฮสต์ที่ตัดมอนสเตอร์/NPC/หีบที่อยู่ไกลออกไปและไม่ได้ใช้งาน) ซึ่งช่วยให้ค่าใช้จ่าย snapshot ต่อเฟรมอยู่ในขอบเขตที่กำหนด — พื้นที่ทั่วไปมีเอนทิตี Useless หลายร้อยตัวที่ปลั๊กอินไม่สนใจ

สำหรับ UI ตัวเลือกแผนที่และผู้ดู debug ที่ต้องการ entity pool เต็มของพื้นที่ (เพื่อให้ผู้ใช้คลิกเอนทิตีที่ยังไม่ได้ใช้งาน) ให้ปิดตัวกรอง:

```cpp
ctx()->Overlay.SetIncludeSleepingEntities(true);
// ตอนนี้ ctx()->Entities.Enumerate จะเห็นเอนทิตี Useless ด้วย (มอนสเตอร์ที่ตายแล้ว
// หีบที่เปิดแล้ว ...) แต่ไม่ได้ทำให้โฮสต์อ่านเอนทิตีที่อยู่ไกล:
// นั่นคือ SetEntityScanFlags(EntityScan::IncludeSleeping) ด้านล่าง
```

แม้จะมีชื่อแบบนี้ การร้องขอนี้เพียงรับเอนทิตีในสถานะ `EntityState::Useless` กลับเข้ามา ไม่ได้ขยายสิ่งที่โฮสต์อ่าน **ต้นทุน:** เพิ่มขึ้นประมาณ +5–15% ของ CPU snapshot ต่อเฟรมในขณะที่เปิดใช้งาน ปิดไว้ เว้นแต่จะจำเป็น

### SetEntityScanFlags

โดยค่าเริ่มต้น รายการเอนทิตีของโฮสต์จะเก็บเอนทิตีของ awake map ของเกม (map ของเอนทิตีที่ตื่นอยู่ โดยประมาณคือ network bubble รอบตัวผู้เล่น) โดยไม่รวม decoration id (`>= 0x40000000`) `SetEntityScanFlags` ขยายสิ่งที่โฮสต์อ่านให้กับทุกปลั๊กอินตราบที่มีปลั๊กอินใดร้องขอ (desktop 365+; บนโฮสต์รุ่นเก่า `HasEntityScanFlags()` เป็น false และการเรียกไม่มีผล):

```cpp
using PluginSDK::EntityScan;
ctx()->Overlay.SetEntityScanFlags(EntityScan::IncludeSleeping);  // + sleeping map, decoration ids
ctx()->Overlay.SetEntityScanFlags(EntityScan::StashObjects);     // keep the stash-object list (§6); implies IncludeSleeping
ctx()->Overlay.SetEntityScanFlags(0);                            // drop the request
```

- `IncludeSleeping`: รายการเอนทิตีจะมี sleeping map ของเกมด้วย (map ของเอนทิตีที่หลับอยู่, `Entity::IsSleeping == true`) และ decoration id ของ awake map เอนทิตี Useless ยังคงต้องใช้ `SetIncludeSleepingEntities(true)`
- `StashObjects`: `GameService::EnumerateStashObjects` จะตอบ (มิฉะนั้นจะคืน `std::nullopt`)
- บิตที่ไม่รู้จักจะถูกละเว้น การเรียกแต่ละครั้งจะแทนที่แฟล็กก่อนหน้าของปลั๊กอินนี้

**ต้นทุน:** การอ่าน sleeping map เป็นส่วนที่แพงที่สุดของการไล่อ่านเอนทิตีของโฮสต์ในพื้นที่ที่หนาแน่น และ snapshot ของทุกปลั๊กอินจะใหญ่ขึ้นตามไปด้วย ให้ถือแฟล็กไว้เฉพาะตอนที่จำเป็น (เช่น `StashObjects` ในเมืองและ hideout) แล้วยกเลิกด้วย `SetEntityScanFlags(0)`

### SetWantsOverlayInput

หน้าต่าง overlay โดยปกติจะเป็น **click-through** (`WS_EX_TRANSPARENT`): ทุกการคลิกเมาส์จะผ่านไปถึงเกมด้านล่างโดยตรง นี่เป็นค่าเริ่มต้นที่เหมาะสมสำหรับ overlay แบบอ่านอย่างเดียว (radar, health bar, ตัวแสดง DPS) — ผู้เล่นยังคงเล่นได้โดยไม่สังเกตเห็น overlay

ในขณะที่ปลั๊กอินของคุณต้องการให้ผู้ใช้ **คลิกบางอย่างภายใน overlay** — ยืนยัน popup, เลือกเอนทิตีบนแผนที่, ลาก marker — ค่าเริ่มต้นนั้นจะพังลง `SetWantsOverlayInput(true)` ขอให้โฮสต์เริ่มจับการคลิกเมาส์ตรงที่หน้าต่าง ImGui ของคุณปิดบัง:

```cpp
ctx()->Overlay.SetWantsOverlayInput(true);
// ...
// เมื่อเสร็จสิ้น (ผู้ใช้เลือก, ปิด popup, กด Escape):
ctx()->Overlay.SetWantsOverlayInput(false);
```

ลอจิกต่อเฟรมของโฮสต์จะจับการคลิก **เฉพาะ** ที่เคอร์เซอร์อยู่เหนือหน้าต่าง ImGui ที่มองเห็นได้ — ที่อื่น click-through จะยังคงอยู่เพื่อให้ผู้เล่นยังคงเคลื่อนที่/โจมตี/เก็บไอเทมรอบ popup ของคุณได้

**ขอบเขต (สำคัญ):**

- **ปุ่มเมาส์ (LMB/RMB):** ใช่ — ถูกควบคุมโดยแฟล็กนี้
- **ตำแหน่งเมาส์ / โฮเวอร์:** ใช้งานได้เสมอโดยไม่คำนึงถึง โฮเวอร์ tooltip ไม่ต้องการแฟล็กนี้
- **คีย์บอร์ด:** ถึงปลั๊กอินเสมอผ่าน WindowProc ของโฮสต์ โดยไม่ขึ้นกับแฟล็กนี้ `ImGui::IsKeyPressed(ImGuiKey_Escape)` ทำงานได้ทั้งสองกรณี

### ข้อควรระวังเรื่อง background draw list — อ่านนี้สำหรับปลั๊กอิน map-picker

หากคุณวาด marker ที่คลิกได้ผ่าน `ImGui::GetBackgroundDrawList()` (ทั่วไปสำหรับ overlay radar/large-map) background draw list ไม่มีหน้าต่าง ImGui รองรับ การทดสอบ hit ของโฮสต์จะเดินผ่าน `ctx->Windows` ไม่พบอะไรใต้เคอร์เซอร์ และเปิดใช้งาน click-through ใหม่ — marker ของคุณมองเห็นได้แต่คลิกไม่ได้

วิธีแก้ไข: เปิดหน้าต่าง ImGui จริงที่ปิดบังพื้นที่ตัวเลือกของคุณและใส่ `ImGui::InvisibleButton` ภายใน หน้าต่างคือสิ่งที่โฮสต์ทดสอบ hit; InvisibleButton ให้ `ImGui::IsItemClicked()` สำหรับการตรวจจับการคลิก โครงร่าง:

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

// วาด marker ผ่าน ImGui::GetForegroundDrawList() (หรือ GetWindowDrawList()):
ImDrawList* dl = ImGui::GetForegroundDrawList();
ctx()->Terrain.EnumerateTgtLocations([&](const auto& tgt) {
    float sx, sy;
    if (ctx()->Render.GridToLargeMap(tgt.X, tgt.Y, 0.f, sx, sy)) {
        ImVec2 mp = ImGui::GetMousePos();
        bool hovered = std::hypot(mp.x - sx, mp.y - sy) < 12.f;
        dl->AddCircleFilled({sx, sy}, 8.f, hovered ? 0xFF00FFFF : 0xFFFFFF00);
        if (clickedThisFrame && hovered) {
            // ผู้ใช้เลือก POI นี้
        }
    }
    return true;
});
ImGui::End();
```

หน้าต่างขนาดเล็กที่ปิดบังเพียงพื้นที่ตัวเลือกก็ทำงานในลักษณะเดียวกัน — โฮสต์ไม่สนใจขนาด มีเพียงว่ามีหน้าต่างอยู่ใต้เคอร์เซอร์

### ตัวอย่างที่ใช้งานได้จริง — เพิ่ม POI จากแผนที่

```cpp
class RadarPlugin : public PluginSDK::Plugin {
    bool m_pickerMode = false;

    void DrawUI() override {
        if (!ctx()->Game.IsInGame()) return;
        ImGui::SetCurrentContext((ImGuiContext*)ctx()->ImGuiContext);

        // สลับด้วย hotkey Keyboard ถึงปลั๊กอินโดยไม่คำนึงถึงสถานะการจับ
        // ดังนั้นสิ่งนี้ทำงานได้แม้ว่า overlay จะเป็น click-through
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
        // ... picker UI (ดู Background-draw-list caveat ด้านบนสำหรับรูปแบบ
        //     ImGui::Begin + InvisibleButton)
    }

    void OnDisable() override {
        // เพื่อความปลอดภัย โฮสต์ยังล้างแฟล็กเมื่อปิดใช้งาน แต่
        // การล้างอย่างชัดเจนช่วยให้สถานะสอดคล้องกัน หากเฟรมซิงโครนัสใด
        // ทำงานระหว่าง OnDisable กับการจองสมุดบัญชีของ PluginManager
        ctx()->Overlay.SetIncludeSleepingEntities(false);
        ctx()->Overlay.SetWantsOverlayInput     (false);
    }
};
```

### หน้าต่างข้อมูล: `PluginSDK::InfoWindow` (`PluginInfoWindow.h`)

วาดหน้าต่างที่แสดงข้อมูล (ตัวนับ รายการ ตัวจับเวลา) ผ่าน `PluginSDK::InfoWindow` แทน `ImGui::Begin` (desktop 366+) โฮสต์จะมอบปุ่มรูปเฟืองแบบเดียวกับหน้าต่างของโฮสต์เองให้หน้าต่างนั้น ได้แก่ **ล็อกหน้าต่าง**, **โหมดโอเวอร์เลย์ของเกม** (ปิด: หน้าต่างออกจากเกมและวางตรงไหนก็ได้บนหน้าจอของผู้ใช้), **รีเซ็ตตำแหน่ง** และ **ปิด** โฮสต์จำตำแหน่งและขนาดของหน้าต่างแยกกันระหว่างในเกมกับนอกเกม รวมถึงสถานะพับ ไว้ในไฟล์ของตัวเอง โดยใช้ id ของปลั๊กอินและ id ของหน้าต่างเป็นคีย์ ปลั๊กอินของคุณจึงไม่ต้องเก็บตำแหน่งของหน้าต่างนี้เอง ปลั๊กอินที่ใช้หน้าต่างนี้ต้องใช้ desktop 366 (`min_host_version` 366 ใน `tools/plugin_publish/plugins.json`)

```cpp
#include "../../POEFixer/plugin_sdk/PluginInfoWindow.h"

void DrawUI() override {
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
    if (!m_showList) return;
    PluginSDK::InfoWindowOptions o;
    o.id = "list";                            // คงที่: 1-48 ตัวอักษรจาก [A-Za-z0-9_.-]
    o.title = "Skill DPS";                    // nullptr สำหรับหน้าต่างที่ใช้ ImGuiWindowFlags_NoTitleBar
    o.flags = ImGuiWindowFlags_AlwaysAutoResize;
    o.defaultPos = ImVec2(40, 200);
    o.legacyPos = ImVec2(m_oldX, m_oldY);     // ตำแหน่งที่คุณเคยบันทึกไว้: ใช้เป็นค่าตั้งต้นของที่เก็บของโฮสต์ครั้งเดียว
    ImGui::SetNextWindowBgAlpha(0.8f);        // สไตล์ระดับหน้าต่างต้องมาก่อนหน้าต่าง...
    {
        PluginSDK::InfoWindow window(ctx()->Overlay, o, &m_showList);   // ปิด จะล้าง m_showList
        if (window) ImGui::Text("...");
    }                                         // ...หน้าต่างจบตรงนี้: pop สไตล์หลังจุดนี้
    if (!m_showList) SaveSettings();
}
```

กฎ:

- เรียกจาก `DrawUI` เท่านั้น จะไม่วาดอะไรเลยเมื่อหน้าต่างถูกปิด พับอยู่ หรือไม่แสดงในเฟรมนี้
- ห้ามใช้ `SetNextWindowPos` หรือ `SetNextWindowCollapsed` กับหน้าต่างนี้ และใช้ `SetNextWindowSize` เฉพาะหน้าต่างแบบ `AlwaysAutoResize` / `NoResize` เท่านั้น ส่วนที่เหลือโฮสต์เป็นผู้ดูแล
- push สไตล์ระดับหน้าต่าง (`PushStyleVar`, `PushStyleColor`, `SetNextWindowBgAlpha`, `SetNextWindowSizeConstraints`) ก่อนหน้าต่าง และ pop หลังหน้าต่างจบ ห้ามทำระหว่างกลาง เมื่ออยู่นอกเกม หน้าต่างจะถูกวาดใน ImGui context อีกตัว โฮสต์จะผูกปลั๊กอินของคุณเข้ากับ context นั้นตราบที่หน้าต่างเปิดอยู่ (`ctx()->ImGuiContext` เปลี่ยนตาม) และผูกกลับเมื่อจบ
- ภายในหน้าต่าง วาดลงในหน้าต่างเท่านั้น (ห้ามใช้ `GetForegroundDrawList()`) และเทียบ `ImGui::GetIO().MousePos` กับตำแหน่งบนหน้าจอเกมเฉพาะเมื่อ `window.Detached()` เป็น false
- คงแฟล็ก click-through ในเกมของคุณไว้ (`NoInputs` หรือ `NoMove` ขณะที่การตั้งค่าของคุณปิดอยู่) โฮสต์จะปลดแฟล็กเหล่านั้นเฉพาะตอนที่หน้าต่างอยู่นอกเกม
- บนโฮสต์ที่เก่ากว่า 366 โค้ดเดียวกันจะวาดหน้าต่าง ImGui ธรรมดาที่ `legacyPos` / `defaultPos` โดยไม่มีปุ่มเฟือง

### วงจรชีวิตและการรวม

- การร้องขอทั้งหมดเป็น **idempotent** — การเรียก `Set(true)` สองครั้งติดต่อกันจะไม่นับเพิ่มซ้ำซ้อน
- ทั้งหมดถูก **รวมด้วย OR** กับสถานะของโฮสต์เองและการร้องขอของปลั๊กอินอื่น ๆ ทุกตัว ปลั๊กอินหลายตัวในโหมด picker พร้อมกันอยู่ร่วมกันได้ดี
- โฮสต์ **ล้างอัตโนมัติ** แฟล็กทั้งหมดของปลั๊กอินเมื่อปลั๊กอินถูกปิดใช้งาน (ผ่านแท็บ Plugins, crash-disable, หรือ shutdown) การ crash กลางเฟรมจะไม่ทำให้ overlay ติดค้างในโหมดจับอย่างถาวร — แต่ปลั๊กอินที่มีพฤติกรรมดียังคงจับคู่การเรียก on/off เพื่อให้ปลั๊กอินอื่น ๆ และเกมยังคงตอบสนองในระหว่างนั้น
- **ความหน่วง:** การเรียก Set จะอัปเดทแฟล็กแบบซิงโครนัส แต่การเปลี่ยนแปลงพฤติกรรมที่มีผลจะปรากฏในเฟรมโฮสต์ถัดไป (overlay input) หรือ tick ของ GameClient worker ถัดไป (ตัวกรองเอนทิตี, การสแกนเอนทิตี, รายการออบเจกต์ stash) ต่ำกว่าเฟรม ไม่สังเกตได้
- ทุกเมธอดปลอดภัย **สำหรับเรียกจาก thread ใดก็ได้**

### เอาต์พุตคอนโทรลเลอร์ (`ctx()->Gamepad`)

ปลั๊กอินกดปุ่มบนคอนโทรลเลอร์ของเกมเองได้ (desktop 366+) แบบเดียวกับที่ AutoPot และ Hotkeys ของโฮสต์ทำ โฮสต์จะเพิ่มการกดนี้เข้ากับสิ่งที่ผู้เล่นกดอยู่บนคอนโทรลเลอร์ที่เกมเลือกไว้ (XInput หรืออินพุตเนทีฟที่รองรับ) โฮสต์ไม่ติดตั้งคอนโทรลเลอร์เสมือนหรือไดรเวอร์ใด ๆ และการกดจะไปถึงเกมเฉพาะเมื่อเกมอยู่ในโหมดคอนโทรลเลอร์และหน้าต่างของเกมเองอยู่ด้านหน้า

```cpp
void OnEnable(bool) override {
    if (ctx()->Gamepad.IsSupported()) ctx()->Gamepad.RequestOutput(true);   // ตราบที่ฟีเจอร์เปิดอยู่
}

// บน worker thread ของคุณเอง ห้ามเรียกใน DrawUI: Pulse อาจ block ได้หลายร้อยมิลลิวินาที
void Press() {
    if (ctx()->Game.IsHostAutomationActive()) return;
    if (!ctx()->Gamepad.GetState().Ready()) return;   // เช่น KeyboardMode หรือ NotInFront: หน้าต่างอื่นได้รับโฟกัสอยู่
    switch (ctx()->Gamepad.Pulse(PluginSDK::GamepadButton::X, 120)) {
    case PluginSDK::GamepadPulseResult::Admitted: break;   // กำลังส่งไปยังเกม
    case PluginSDK::GamepadPulseResult::Refused:  break;   // ยังไม่ได้ตอนนี้ ไม่มีปุ่มใดถูกกด: ลองใหม่ภายหลัง
    default: break;                                        // NotRequested, HostAutomation, NotEnabled, ...
    }
}

void OnDisable() override {
    ctx()->Gamepad.Cancel();                 // ปล่อยทุกปุ่มที่ยังกดค้างอยู่
    ctx()->Gamepad.RequestOutput(false);
}
```

กฎ:

- **ขอก่อน** เรียก `RequestOutput(true)` ตราบที่ฟีเจอร์ที่กดปุ่มเปิดอยู่ ไม่ใช่เรียกก่อนและหลังการกดแต่ละครั้ง: โฮสต์จะเชื่อมต่อกับคอนโทรลเลอร์ของเกมเฉพาะเมื่อมีผู้ขอ (ปลั๊กอินของคุณ, AutoPot หรือ Hotkeys) และจะตัดการเชื่อมต่อเมื่อผู้ขอรายสุดท้ายหยุด หากไม่มีการร้องขอ `Pulse` จะตอบ `NotRequested` `RequestOutput(false)` จะถอนการขอและปล่อยปุ่มที่ปลั๊กอินของคุณยังกดค้างอยู่ โฮสต์จะทิ้งการร้องขอของคุณเมื่อปลั๊กอินถูกปิดใช้งาน ถูก unload หรือ crash การร้องขอครั้งแรกจะให้ช่องเอาต์พุตหนึ่งใน 16 ช่องแก่ปลั๊กอินของคุณ ช่องนี้จะยังเป็นของปลั๊กอินคุณจนกว่าปลั๊กอินจะถูกปิดใช้งานหรือถูก unload แม้หลังจากถอนการขอแล้วก็ตาม เมื่อไม่มีช่องที่ว่างอยู่ `RequestOutput(true)` จะคืนค่า `false` (ให้ลองใหม่ภายหลัง)
- **การกดจะจบเอง** `Pulse(button, holdMs, holdLeftTrigger)` กดปุ่มค้างไว้ `holdMs` (100–9950 ms) แล้วปล่อย `holdLeftTrigger` กด LT ค้างไว้เป็นเวลาเท่ากัน (คอมโบ LT + ปุ่ม) `Cancel()` ปล่อยทุกปุ่มที่การกดของปลั๊กอินคุณยังค้างอยู่ และไม่ปล่อยการกดของปลั๊กอินอื่นหรือของโฮสต์เลย
- **ช่วงห่างของการกดซ้ำ** ปุ่มเดิมกดซ้ำได้เมื่อพ้นเวลากดค้างของมันบวกอีกประมาณ 100 ms นับจากตอนที่การกดได้รับการยอมรับ ปุ่มหนึ่งจึงกดซ้ำได้อย่างมากทุก 200 ms การกดที่เร็วกว่านั้นจะได้คำตอบ `Refused` ขณะที่ `GetState().Status` เป็น `Ready` ช่วงห่างเหล่านี้เป็นของปลั๊กอินคุณเอง
- **ปุ่มที่กดค้างจะรวมกัน** ปุ่มที่ปลั๊กอินของคุณกดค้างอยู่จะรวมกับปุ่มเดียวกันที่ผู้เล่น, AutoPot, Hotkeys หรือปลั๊กอินอื่นกด: ขณะที่ปุ่มนั้นถูกกดค้าง การกดปุ่มนั้นของพวกเขาจะไม่ทำให้เกิดการกดใหม่ในเกม กดปุ่มค้างไว้เพียงเท่าที่เกมต้องการเท่านั้น
- **`Refused` ลองใหม่ได้อย่างปลอดภัย**: ไม่มีปุ่มใดถูกกด `Admitted` หมายถึงการกดถูกส่งต่อให้เกมแล้ว ไม่ได้หมายความว่าเกมอ่านมันแล้ว
- **ไม่ทำงานระหว่างระบบอัตโนมัติของโฮสต์** ขณะที่ระบบอัตโนมัติของโฮสต์ควบคุม input ของเกม (`ctx()->Game.IsHostAutomationActive()`) `Pulse` จะตอบ `HostAutomation` และการกดที่ปลั๊กอินของคุณยังค้างอยู่ตอนที่ระบบอัตโนมัติเริ่มทำงานจะถูกปล่อย
- **Thread** ทุกการเรียกปลอดภัยต่อ thread เรียก `Pulse` และ `Cancel` จาก worker thread ของคุณเอง ห้ามเรียกจาก `DrawUI`
- **โหมด input ของเกม** `GetState().ControllerUi` เป็น `1` ขณะที่เกมแสดง UI แบบคอนโทรลเลอร์ เป็น `0` สำหรับ UI แบบเมาส์และคีย์บอร์ด และเป็น `-1` เมื่ออยู่นอกเกม ในโหมดเมาส์และคีย์บอร์ด สถานะจะเป็น `KeyboardMode` และการกดจะถูกปฏิเสธ: ในตอนนั้นให้ส่งคีย์และคลิกของคุณเองแทน
- **ค่าสถานะ**: `Idle` (ไม่มีผู้ใดขอเอาต์พุต), `WaitingForGame`, `NoController` (เกมไม่ได้เลือกคอนโทรลเลอร์ไว้), `KeyboardMode`, `Ready` (การกดไปถึงเกมได้ในตอนนี้), `NotInFront` (หน้าต่างอื่นได้รับโฟกัสอยู่ รวมถึงหน้าต่างเมนูของ POEFixer เอง: การกดจะถูกปฏิเสธ), `UnsupportedBuild`, `Busy` (ไม่ว่างชั่วคราวและหายได้เอง: โฮสต์ยังตรวจสอบเกมอยู่หรือกำลังเปลี่ยนเอาต์พุตคอนโทรลเลอร์ให้เสร็จ หรือ POEFixer อีกตัวครอบครองเอาต์พุตคอนโทรลเลอร์ของเกมอยู่), `Error` (กู้คืนได้เอง), `UnsupportedController` (เฉพาะโฮสต์ที่เก่ากว่า 374: คอนโทรลเลอร์ที่เลือกไม่ใช่ XInput), `ForeignHook` (มีเครื่องมืออื่นแก้ไข input ของคอนโทรลเลอร์), `IncompatibleBridge` (ให้รีสตาร์ทเกม), `Unsupported` (โฮสต์ที่เก่ากว่า 366) `GetState().Port` คือ XInput user index ที่เกมอ่านขณะที่เป็น `Ready` หรือ `NotInFront` มิฉะนั้นเป็น `-1` `ctx()->Game.IsForeground()` นับหน้าต่างของ POEFixer เองว่าเป็นเกมด้วย สำหรับการกดคอนโทรลเลอร์ให้ยึดตาม `GetState().Ready()`

จอยแบบเนทีฟไม่มีดัชนี XInput ดังนั้น `GetState().Port` จะยังเป็น `-1` แม้เอาต์พุตพร้อมใช้งาน ให้ตรวจสอบความพร้อมด้วย `GetState().Ready()` หรือ `Status` แทน `Port` การรองรับแบบเนทีฟขึ้นอยู่กับเวอร์ชันโฮสต์และเกม
- **ปุ่ม**: `A`, `B`, `X`, `Y`, `Start`, `Back`, `DPadUp`, `DPadDown`, `DPadLeft`, `DPadRight`, `LB`, `RB`, `LS`, `RS` (การกดสติ๊ก), `LT`, `RT` (ทริกเกอร์ กดจนสุด) ส่งปุ่ม Guide ไม่ได้ และสติ๊กจะไม่ถูกขยับเลย
- บนโฮสต์ที่เก่ากว่า 366 `IsSupported()` เป็น false, `RequestOutput` คืนค่า false, `Pulse` ตอบ `Unsupported` และ `GetState().Status` เป็น `Unsupported` ปลั๊กอินที่กดปุ่มต้องใช้ `min_host_version` 366 (`tools/plugin_publish/plugins.json`)

---

## 14. Prices — การกำหนดราคาไอเทมที่โฮสต์โหลด

โฮสต์โหลดราคาตลาดบน background thread และเปิดเผยผ่าน `ctx()->Prices` ให้ทุกปลั๊กอิน ปลั๊กอิน **ไม่** ดึงราคาเอง — มีฐานข้อมูลราคาที่แชร์กันเพียงชุดเดียวที่อยู่เบื้องหลัง radar บิลต์อิน, overlay ของโฮสต์ และปลั๊กอินทั้งหมด

- **แหล่งราคา** (ค่าเริ่มต้น poe.ninja หรือ poe2scout) และ **ลีก** ถูกเลือกโดยผู้ใช้ใน **Configuration → Settings → ราคา** ปลั๊กอินจะอ่านตัวเลือกนั้นเสมอ ไม่ได้เลือกเอง
- ราคาจะ **รีเฟรชขณะที่โปรแกรมทำงาน**: ประมาณชั่วโมงละครั้ง หลังจากโหลดล้มเหลว และทันทีเมื่อผู้ใช้เลือกแหล่งราคาหรือลีกอื่น ทิ้งราคาที่เก็บไว้ทั้งหมดเมื่อ `ctx()->Prices.GetRevision()` เปลี่ยน อย่าเก็บราคาไว้ตลอดทั้งเซสชัน
- ราคาทุกอย่างถูก **ระบุเป็น Chaos** `GetRates()` ให้การแปลง Divine / Exalted หากคุณต้องการแสดงในหน่วยเหล่านั้น

### การค้นหาราคา

```cpp
PluginSDK::PriceResult p = ctx()->Prices.LookupPrice("Divine Orb");
if (p.found) {
    ctx()->Log.Info(("Divine Orb = " + std::to_string(p.chaos) + "c").c_str());
    // p.category — หมวดหมู่ที่ตรงกัน (currency, fragments, runes,
    // …, หรือหมวดหมู่ unique-item) มีประโยชน์สำหรับแยกแยะ currency กับ unique
}
```

`LookupPrice` รับ **ชื่อที่แสดง** ของไอเทม (ชื่อ currency, ชื่อ unique, หรือ base type) และทำการจับคู่แบบ fuzzy ฝั่งโฮสต์ในทุกหมวดหมู่ที่โหลด การไม่พบจะคืน `found == false` พร้อมราคาเป็นศูนย์ทั้งหมด

| `PriceResult` field | Type | Meaning |
|---|---|---|
| `found`    | `bool`        | พบราคาที่ตรงกัน |
| `chaos`    | `float`       | ราคาใน Chaos Orbs (หน่วยมาตรฐาน) |
| `divine`   | `float`       | ราคาเดียวกันในหน่วย Divine Orbs |
| `exalt`    | `float`       | ราคาเดียวกันในหน่วย Exalted Orbs |
| `category` | `std::string` | หมวดหมู่ที่ตรงกัน (currency / fragments / runes / … / หมวดหมู่ unique) |

### การค้นหาราคาตามไอเทม (`LookupPriceByItem`)

`LookupPrice` จับคู่ชื่อ คำตอบของมันจึงขึ้นกับชื่อที่คุณส่ง: ชื่อภาษาอังกฤษใช้ได้เสมอ แต่ชื่อ base type ที่คุณอ่านจากเกมมาในภาษาของเกม (§8) `LookupPriceByItem` (desktop 371+) กำหนดราคาให้ตัวไอเทมเอง ด้วยตัวตนของมัน (rarity, ชื่อ unique, พาธของ base item) จึงให้ราคาเดียวกันในทุกภาษาของเกม unique ที่ยังไม่ได้ identify จะถูกกำหนดราคาจากภาพ (art) ของมัน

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

- `item` คือ address ของเอนทิตีไอเทม: `Address` ของไอเทมในอินเวนทอรี่ หรือ `Address` ของเอนทิตี WorldItem บนพื้น (โฮสต์อ่านไอเทมที่อยู่ข้างใน)
- `englishName` (ไม่บังคับ) รับชื่อภาษาอังกฤษที่ใช้ค้นหาราคา แม้ไอเทมจะไม่มีราคาก็ตาม ใช้จับคู่กับรายการไอเทมภาษาอังกฤษของคุณเอง หรือเป็นคีย์แคชที่ไม่เปลี่ยนตามภาษาของเกม
- การเรียกแต่ละครั้งจะอ่านไอเท็มจากหน่วยความจำของเกมใหม่บนเธรดของคุณ: ให้เรียกครั้งเดียวต่อไอเท็ม และแคชชื่อภาษาอังกฤษตาม id ของเอนทิตี แทนการเรียกทุกเฟรม
- `found == false` พร้อมชื่อภาษาอังกฤษ: รู้จักไอเทมนี้แต่ไม่มีราคา `found == false` พร้อม `""`: อ่านไอเทมไม่ได้ (เช่น ไอเทมไม่อยู่ที่เดิมแล้ว)
- บนโฮสต์ที่เก่ากว่า 371 `CanLookupByItem()` เป็น `false` และ `LookupPriceByItem` ตอบ `found == false` และ `""`: ให้ค้นหาราคาตามชื่อที่นั่นแทน

### อัตราและสถานะการโหลด

```cpp
PluginSDK::PriceRates  r = ctx()->Prices.GetRates();   // divineInChaos, exaltedInChaos
PluginSDK::PriceStatus s = ctx()->Prices.GetStatus();
if (!s.loaded) {
    // ยังไม่พร้อม (กำลังโหลด หรือทุกหมวดหมู่ล้มเหลว)
    // s.catsOk / s.catsPending / s.catsFailed แสดงว่า loader ดำเนินไปได้ไกลแค่ไหน
}
```

`GetStatus().loaded` คือเกตที่ต้องตรวจสอบก่อนแสดงราคา — จะเป็น true เมื่อได้รับอัตราการแปลงพร้อมกับหมวดหมู่แรกอย่างน้อยแล้ว จนกว่าจะถึงจุดนั้น ให้แสดงสถานะ "กำลังโหลดราคา…" แทนที่จะเป็นศูนย์

---

## 15. อุปกรณ์ Runeshape

`ctx()->Runeshape` เปิดเผยอุปกรณ์ **Expedition2Encounter** ("Runeshape") ที่โฮสต์ได้แก้ไขแล้วในพื้นที่ปัจจุบัน พร้อมกับรางวัลที่สูตรแต่ละสูตรจะมอบให้ โฮสต์ทำการเดินห่วงโซ่อุปกรณ์และจับคู่สูตรแบบออฟไลน์ — ปลั๊กอินของคุณเพียงแค่อ่านผลลัพธ์ นี่คือสิ่งที่ขับเคลื่อนแท็กรางวัลของ radar ในตัวและหน้าต่าง Runeshape ของ NinjaPricer — ปลั๊กอินจากบุคคลที่สามสามารถแสดงผลข้อมูลเดียวกันได้

```cpp
for (const PluginSDK::Runeshape& rs : ctx()->Runeshape.Runeshapes()) {
    // rs.color ให้สีที่แตกต่างกันแก่อุปกรณ์แต่ละตัว (ใช้สำหรับการจัดกลุ่ม/การแรเงา)
    // rs.bestIndex คือ index ของรางวัลที่ราคาสูงสุด (หรือ -1)
    for (const PluginSDK::RuneshapeReward& rw : ctx()->Runeshape.Rewards(rs.entityId)) {
        if (rw.priced)
            ctx()->Log.Info((rw.name + " x" + std::to_string(rw.count) +
                             " = " + std::to_string(rw.totalChaos) + "c").c_str());
        if (rw.propagatingCount > 0)   // 0.5.4: หินรูนที่ส่งต่อไปยัง remnant ถัดไป
            ctx()->Log.Info(("  propagates: " + rw.propagatingRunes).c_str());
    }
}
```

| `Runeshape` field | Type | Meaning |
|---|---|---|
| `entityId`    | `uint64_t`    | id ของเอนทิตีอุปกรณ์ — ส่งให้ `Rewards()` |
| `color`       | `uint32_t`    | Packed RGBA เสถียรต่ออุปกรณ์ (สำหรับการจัดกลุ่ม / การแรเงา) |
| `isUnique`    | `bool`        | อุปกรณ์มีสูตรไอเทม unique |
| `holeCount`   | `int`         | จำนวนช่องหินรูนบน anchor |
| `anchorName`  | `std::string` | ชื่อหินรูน anchor |
| `rewardCount` | `int`         | จำนวนช่องรางวัล |
| `bestIndex`   | `int`         | Index ของรางวัลที่มี `totalChaos` สูงสุด หรือ `-1` |
| `propagatingSlots` | `std::vector<int>` | index ช่องสล็อตหินรูนที่หินรูนจะ **ส่งต่อ** ไปยัง remnant ถัดไป (carryover ใน 0.5.4); ปกติ 1 ช่อง บางครั้ง 2 |

| `RuneshapeReward` field | Type | Meaning |
|---|---|---|
| `name`       | `std::string` | ชื่อไอเทมรางวัล |
| `count`      | `int`         | จำนวนที่ได้รับ |
| `unitChaos`  | `float`       | ราคา Chaos ต่อหน่วย (จาก Prices service) |
| `totalChaos` | `float`       | `unitChaos × count` |
| `priced`     | `bool`        | พบราคาสำหรับรางวัลนี้ |
| `propagatingRunes`   | `std::string` | หินรูนที่ช่องสล็อตที่ส่งต่อของสูตรนี้ — สิ่งที่จะ carryover หากคุณทำสูตรนี้สำเร็จ เช่น `"Power"` หรือ `"Cold, Time"`; ว่างเปล่าหากสูตรไม่ครอบคลุมช่องนั้น |
| `propagatingCount`   | `int`         | จำนวนหินรูนที่ส่งต่อสำหรับรางวัลนี้ |
| `propagatingHasRare` | `bool`        | มีหินรูนส่งต่อที่เป็น rare ("สีม่วง"/มีค่า) |

ราคารางวัลมาจากฐานข้อมูล `ctx()->Prices` เดียวกัน ดังนั้นรางวัลที่ไม่มีราคา (`priced == false`) ส่วนใหญ่หมายความว่าราคายังโหลดไม่เสร็จ หรือแหล่งราคาไม่มีไอเทมนั้น

**Rune propagation (0.5.4).** แต่ละ remnant จะสุ่มเลือกหนึ่ง *ช่องสล็อต* ที่หินรูนจะ **ส่งต่อ** ไปยัง remnant ถัดไป (ในเกม: ไฮไลต์มงกุฎสีทองในรายการ Runeshape Combinations) `Runeshape::propagatingSlots` คือรายการช่องสล็อต raw; เนื่องจากเป็น *ตำแหน่ง* ของช่องสล็อต หินรูนที่ส่งต่อจึงแตกต่างกันในแต่ละสูตร ดังนั้น `RuneshapeReward::propagatingRunes` จึงแก้ไขให้ต่อรางวัล นี่คือสิ่งที่ขับเคลื่อนจุดสล็อตสีเหลืองและเครื่องหมายต่อรางวัลของ NinjaPricer

---

## 16. ข้อมูลพาเนล Atlas

`ctx()->Atlas` เปิดเผยพาเนล **endgame atlas** แบบสด — โหนดแผนที่, ความเชื่อมโยงต่อ anchor, การเลือก Rite ปัจจุบัน และน้ำหนัก eligibility ดิบ — อ่านฝั่งโฮสต์ผ่าน offset ของ atlas ใน GameLibrary นี่คือสิ่งที่ขับเคลื่อน overlay ของ atlas ในตัวและปลั๊กอินอ้างอิง **ForetoldRewards** ทุกอย่างเริ่มจาก `GetPanel()`: `0` หมายความว่า UI ของ atlas ยังไม่ถูกสร้าง (ไม่อยู่ในเกม / พาเนลปิดอยู่)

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
| `GetPanel()` | `uintptr_t` | ที่อยู่ของพาเนล atlas; `0` = ไม่มีพาเนล |
| `Nodes(detail)` | `std::vector<AtlasNode>` | โหนด atlas ทั้งหมด (`gridX/Y`, `uiAddress`, `marker`, `flags`, `biome`, `mapState`); ค่า `detail` เริ่มต้นจะข้ามชื่อ — แก้ไขผ่าน `GetNodeName()` |
| `Connections()` | `std::vector<AtlasConnection>` | ความเชื่อมโยงต่อ anchor (`x/y` + `neighbors` สูงสุด 5 ตัว); ขึ้นกับ viewport |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `which=0` แผนที่ของเส้น Rite ที่เปิดเผยแล้ว, `which=1` anchor ที่เลือก (ตามลำดับการเลือก) |
| `GetLineSeed()` | `uint32_t` | seed การเลือกรางวัลของ Rite; `0` = ไม่มีเส้น Rite / ไม่มีพาเนล |
| `Weights()` | `std::vector<AtlasWeight>` | แถวน้ำหนัก eligibility ดิบ (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | ชื่อที่แสดงของโหนดจาก `uiAddress` (`""` เมื่อยังแก้ไขไม่ได้) |

`AtlasServiceAbi` แบบ by-value ถูกแช่แข็งแล้ว (มีสมาชิก HostAbi ตัวอื่นถูกต่อท้ายหลังจากมัน) ดังนั้นการอ่าน atlas ใหม่ในอนาคตต้องลงเป็นฟังก์ชัน tail ใหม่ของ HostAbi เท่านั้น — ห้ามเป็นสมาชิกใหม่ของ `AtlasServiceAbi`

---

## 17. ข้อมูล Trial ของ Sekhema

`ctx()->Sekhema` เปิดเผยข้อมูลแผนที่ชั้นของ **Trial of the Sekhemas** — กราฟห้องแบบคงที่, ตัวเลือกของรอบเล่นปัจจุบัน และแถว FK เนื้อหาของแต่ละห้อง — รวมถึงการอ่าน flag ของ StateMachine ที่ห้อง trial ต้องใช้ การเรียกกราฟรับที่อยู่ UI ของพาเนล trial อย่างชัดเจน: เริ่มจาก `GetPanel()` (โฮสต์จะหาพาเนลเองไม่ว่าเกมจะวางไว้ตรงไหนในหน้าต่างของมัน) หรือรัน BFS ต้นไม้ UI ของคุณเอง โดยกรองล่วงหน้าด้วย `ProbeFloor()` ที่ต้นทุนต่ำ นี่คือสิ่งที่ขับเคลื่อนปลั๊กอินอ้างอิง **SekhemaHelper**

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
| `GetPanel()` | `uintptr_t` | พาเนล trial ที่โฮสต์แก้ไขให้; `0` = ไม่มี / โหมดคอนโทรลเลอร์ / ไม่อยู่ในเกม |
| `ProbeFloor(uiAddress)` | `int` | จำนวนเลเยอร์ของ FloorData ที่ `uiAddress`, `0` = ไม่ใช่ชั้นของ trial (ตัวกรองล่วงหน้า BFS ต้นทุนต่ำ) |
| `GetFloor(panel)` | `SekhemaFloor` | ส่วนหัวของชั้น: `layerCount`, `roomCounts`, `choices` (index ที่เลือกต่อเลเยอร์, `0xFF`=ไม่มี), `counter` |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | กราฟห้องแบบคงที่ตามลำดับ `(layer, index)`; แต่ละห้องมี `connections` ไปยังเลเยอร์ถัดไป |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | แถว FK เนื้อหาต่อห้อง แก้ไขเป็น `rowId` / `rowName` (dispatch ตาม `tablePath`) |
| `GetRoomUsedFlag(sm)` | `int` | flag ใช้แล้ว/ปิดแล้วของ StateMachine: `1`=ใช้แล้ว, `0`=ยังใช้งาน, `-1`=อ่านไม่ได้ |
| `GetStateMachineValue(sm, i, out)` | `bool` | ค่า shared-state หนึ่งค่า (8 ไบต์ต่อรายการ `define_shared_state` ตามลำดับการประกาศ) |
| `GetUiStringId(uiAddress)` | `std::string` | ข้อความที่แสดงของ element ฟิลด์เดียวกับ `Ui.GetText` ตัดที่ 255 ไบต์ ตัวเลขของ HUD ใน trial ก็เป็นข้อความแบบนี้ |

---

## 18. การเก็บการตั้งค่า

หลักการ: `<plugin directory>/config/settings.json` `Directory()` คืน path แบบ absolute UTF-8 ไปยังโฟลเดอร์ปลั๊กอินของคุณ ส่วนการทำงานกับไฟล์ให้ใช้ `DirectoryPath()` (`std::filesystem::path` ที่ปลอดภัยกับ UTF-8 — ดู §3)

สำหรับการตั้งค่าง่าย ๆ JSON writer ที่เขียนเองทำงานได้ดีและช่วยให้ DLL พึ่งพาตัวเองได้ ดู `Plugins/Radar/src/RadarSettings.h` เป็นตัวอย่างที่ใช้งานได้ โครงสร้าง:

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

// ในปลั๊กอินของคุณ — ส่ง DirectoryPath() (fs::path ที่ปลอดภัยกับ UTF-8) ไม่ใช่ Directory():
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

สำหรับข้อมูลที่มีโครงสร้าง (object ที่ซ้อนกัน, array) ให้นำ JSON library จริงมาใส่ในโฟลเดอร์ปลั๊กอินของคุณ โฮสต์ไม่ได้บังคับให้เลือก

`SaveSettings` ถูกเรียกเป็นระยะ (~60 วินาที) และตอนปิดใช้งาน คุณไม่จำเป็นต้องเรียกเอง

---

## 19. การ Log

```cpp
ctx()->Log.Debug("verbose detail");
ctx()->Log.Info ("normal status");
ctx()->Log.Warn ("something unexpected");
ctx()->Log.Error("operation failed");
ctx()->Log.Log  ("custom-level", "message");
```

ทั้งสี่ระดับจะถูกส่งต่อไปยัง logger หลักของโฮสต์ ข้อความจะปรากฏในแท็บ Logs ของโฮสต์และในไฟล์ log บนดิสก์ จัดรูปแบบข้อความเองก่อนเรียก โฮสต์ไม่รับ printf-style varargs

ภายในเมธอดอำนวยความสะดวกจะปล่อยสตริง `"Debug"`, `"Info"`, `"Warning"` และ `"Error"` (`Warn` map ไปยัง `"Warning"`) bridge ของโฮสต์ทำการเทียบแบบ case-insensitive ดังนั้นปลั๊กอินที่เรียก `Log("warn", "msg")` ก็ยัง route ถูกต้อง — แต่เมธอดอำนวยความสะดวกชัดเจนกว่า

---

## 20. Memory (สำหรับผู้ใช้ขั้นสูง)

Memory primitive โดยตรง **ควรใช้บริการระดับสูงก่อน** หากเป็นไปได้ — บริการเหล่านั้นเข้าใจ offset จัดการการเปลี่ยนแปลง ABI และปลอดภัยจาก SEH การอ่าน memory โดยตรงเหมาะสมเฉพาะเมื่อไม่มีการเรียกระดับสูงสำหรับสิ่งที่คุณต้องการ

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

หากคุณพบว่าตัวเองเรียกใช้สิ่งเหล่านี้บ่อย ๆ ให้ถามว่าข้อมูลที่คุณต้องการควรอยู่ในบริการระดับสูงกว่าหรือไม่

---

## 21. ความปลอดภัยของ Bridge / SEH

การเรียกข้าม DLL ทุกครั้งระหว่างโฮสต์และปลั๊กอินจะทำงานภายในบล็อก `__try / __except` ฝั่งโฮสต์ ปลั๊กอินที่มีปัญหาซึ่ง dereference pointer เก่า, หารด้วยศูนย์ หรือเกิด fault ภายใน SDK call จะได้รับ error ที่ถูก log — กระบวนการโฮสต์ **ไม่** crash, เกมยังคงทำงาน และผู้ใช้ยังคงใช้ปลั๊กอินอื่นได้

นั่นไม่ได้แปลว่าปลั๊กอินสามารถเขียนแบบสะเพร่า SEH จับอาการ ไม่ได้จับสาเหตุ หากปลั๊กอินของคุณเกิด fault ทุกเฟรม ผู้ใช้จะเห็น error log จำนวนมหาศาลและข้อมูลของคุณจะใช้งานไม่ได้จริง ๆ ให้จัดการ null return จาก SDK call ตรวจสอบ flag `Valid` ในข้อมูล component และอย่า dereference address แบบ `uintptr_t` โดยตรง — ส่งผ่าน `ComponentsService` / `Ui` / `Memory` call ที่ wrap RPM ไว้ให้แล้ว

โฮสต์รับมือกับปลั๊กอินที่มีบั๊กได้ แต่รับมือกับปลั๊กอิน DLL ที่ค้างไม่ได้ — `DrawSettings` ที่ใช้เวลา 100ms จะ block UI thread ทั้งหมด ทำงานต่อเฟรมให้ราคาถูก

---

## 22. ปัญหาที่พบบ่อย

รายการสั้น ๆ ของสิ่งที่ผู้เขียนปลั๊กอินมักพบเมื่อเริ่ม integrate ส่วนใหญ่ได้รับการบันทึก inline ด้านบนแล้ว รวบรวมที่นี่เป็น checklist

1. **`OnAreaChange` ถูก fire ก่อนที่ตาราง walkable จะถูก re-parse** อย่ารีเฟรช `WalkableGridHandle` จาก event — ให้สำรวจทุกเฟรมใน `DrawUI` และสลับเมื่อ `Data()` เปลี่ยน (§11)
2. **`Entity::Zone` เป็น `None` เสมอสำหรับผู้เล่นโลคัล** เป็นการจำแนกตามระยะห่างจากผู้เล่น ดังนั้นโดยนิยามผู้เล่นอยู่ที่ระยะศูนย์ อย่าแสดงในจอแสดงข้อมูลผู้เล่น
3. **`Components.ReadMods()` คืนเฉพาะ flag สรุป — ไม่มีรายการ mod** สำหรับรายการ mod ต่อประเภท ให้เรียก `Inventory.ReadItemMods(entityAddr)` (§8)
4. **ไอเทมที่ตกบนพื้นอาจไม่มี `EntitySubtype`** หากคุณกรองไอเทมในโลก ให้ใช้ `EntityType == Item || EntityType == Chest` แทนการเช็ค subtype ที่แคบกว่า
5. **`Directory()` คืน path แบบ absolute** อย่า prepend ไดเรกทอรี EXE เอง — คุณจะได้ `EXEDIR\EXEDIR\Plugins\X` และการเขียน config จะตกลงนอกโฟลเดอร์ปลั๊กอิน
6. **`ctx()` คืน `const Context*`** เมธอดที่เปลี่ยนแปลงเช่น `EventsService::Subscribe` ต้องใช้ `const_cast` นี่เป็นความตั้งใจ — บริการที่ไม่เปลี่ยนแปลงควรเป็นไปไม่ได้ที่จะเปลี่ยนโดยอุบัติเหตุ
7. **`ImGui::SetCurrentContext` เป็นต่อ DLL** เรียกที่จุดเข้าทุกจุดที่วาด (`OnEnable`, `DrawUI`, `DrawSettings`) เพราะปลั๊กอิน DLL มี state ของ ImGui ของตัวเองโดย default ตั้งแต่ POEFixer 366 โฮสต์ยังเชื่อมต่อ context ให้คุณโดยอัตโนมัติก่อนเรียก `DrawUI` และ `DrawSettings` ทุกครั้ง (export `PluginSDK_BindImGui` ที่ `POEFIXER_PLUGIN_INFO` สร้างให้ ต้องบิลด์ใหม่กับ SDK ปัจจุบันจึงจะมี) เมื่อเปิด **เมนูในหน้าต่างแยก** `DrawUI` (overlay ในเกม) และ `DrawSettings` (หน้าต่างเมนู) จะทำงานใน **ImGui context สองตัวที่ต่างกัน** อย่างละหนึ่งครั้งต่อเฟรมของโฮสต์ ห้ามเปรียบเทียบค่า `ImGui::GetFrameCount()` / `GetTime()` หรือเก็บ `ImGuiID` / พอยน์เตอร์ของหน้าต่างข้ามระหว่างสองตัวนี้ และห้ามใช้ `io.DisplaySize` ใน `DrawSettings` เป็นขนาดของเกม — ให้ใช้ `ctx()->Game.GetScreenSize()` แทน ปลั๊กอินที่บิลด์ก่อน 366 จะไม่ถูกเชื่อมต่อใหม่ เมื่อเปิด **เมนูในหน้าต่างแยก** `DrawUI` ของมันจะไม่ถูกเรียกขณะที่ overlay ในเกมทำงานอยู่ (แท็บของมันแจ้งไว้) ดังนั้นให้บิลด์ใหม่กับ SDK ปัจจุบัน
8. **ตัวช่วยอำนวยความสะดวกจะอ่าน component ใหม่ทุกครั้ง** `GetHealthPercent(addr)` จะทำ `ReadLife(addr)` ใหม่ภายใน หากคุณมี struct `Life` จากการเรียกก่อนหน้านี้แล้ว ให้เข้าถึง field โดยตรงแทน

---

## 23. อ้างอิงด่วนสำหรับบริการ

สรุปบรรทัดเดียวของทุก public method ในทุกบริการ ใช้ส่วน prose ด้านบนสำหรับ type signature เต็มและหมายเหตุการใช้งาน

### GameService
| Method | Returns | Purpose |
|---|---|---|
| `GetSnapshot()` | `Snapshot` | มุมมองแบบเต็มต่อเฟรม รวมถึง `Entities` |
| `GetSnapshot(entityType)` | `Snapshot` | กรอง `Entities` ตาม `EntityType` ก่อนการแปลง โดยยังเติมฟิลด์อื่นของ snapshot ตามปกติ |
| `GetState()` | `GameState` | ค่า enum: `InGame`, `Login`, `Loading`, … |
| `IsAttached()` | `bool` | กระบวนการเกมเชื่อมต่ออยู่ |
| `IsInGame()` | `bool` | State == InGame |
| `IsForeground()` | `bool` | หน้าต่างเกมหรือหน้าต่าง overlay ของ POEFixer มีโฟกัส |
| `IsMenuVisible()` | `bool` | เมนูของ POEFixer เองกำลังแสดงอยู่ |
| `IsOverlayMode()` | `bool` | โฮสต์อยู่ในโหมด overlay (click-through) |
| `GetProcessId()` | `DWORD` | PID ของเกม |
| `GetGameWindow()` | `HWND` | handle ของหน้าต่างเกม |
| `GetScreenSize()` | `ScreenSize` | `{Width, Height}` แบบ float |
| `GetGold()` | `int` | ตัวนับทองของตัวละคร (`0` เมื่อไม่อยู่ในเกม) |
| `GetAreaId()` | `std::string` | id ดิบของ WorldArea ของโซนปัจจุบัน (มีหมายเลขชั้นของ Sekhemas อยู่ด้วย) |
| `GetHiveblood(out)` | `bool` | ทรัพยากรต้น Genesis (Hiveblood) → `out`; `false` บนโฮสต์รุ่นเก่า / ไม่อยู่ในเกม |
| `GetAreaMods()` | `std::vector<AreaMod>` | บรรทัดในแผงข้อมูลพื้นที่ของแผนที่ปัจจุบัน `{statRowIndex, value, text, statId}`; จับคู่ด้วย `statId` (Id ใน Stats.dat ว่างบนโฮสต์รุ่นเก่า); ดู §6 |
| `IsHostAutomationActive()` / `HasHostAutomationFlag()` | `bool` | ล็อกระบบอัตโนมัติของโฮสต์ถูกถือไว้: หยุดส่ง input ของคุณเอง (desktop 365+); ดู §6 |
| `EnumerateStashObjects()` / `HasStashObjects()` | `std::optional<std::vector<StashObject>>` | ออบเจกต์ stash และ guild stash ของพื้นที่ rank 2 มาก่อน; ต้องใช้ `EntityScan::StashObjects`; ดู §6 |
| `EnumerateStashTabs(domain)` / `HasStashTabs()` | `StashTabList` | แท็บของแผง stash ของตัวเอง / guild stash ที่เปิดอยู่: ชื่อ, สี่เหลี่ยม, แท็บที่เลือก; ดู §6 |

### EntitiesService
| Method | Returns | Purpose |
|---|---|---|
| `Enumerate(cb)` | — | เยี่ยมชมทุกเอนทิตีที่อยู่ใกล้เคียง (คืนค่า `false` เพื่อหยุด) |
| `GetPlayer()` | `Entity` | เอนทิตีผู้เล่นโลคัล |
| `FindById(id)` | `std::optional<Entity>` | ค้นหาด้วย id ของเอนทิตี |
| `GetWorldItemInner(addr)` | `std::optional<Entity>` | เอนทิตีไอเทมด้านในของ WorldItem container (ไอเทมบนพื้น) |
| `Watch(id)` | — | ทำเครื่องหมาย id ของเอนทิตีสำหรับ `IsWatched` ไม่ได้ปักหมุดอะไร (§7) |
| `Unwatch(id)` | — | ลบเครื่องหมาย |
| `IsWatched(id)` | `bool` | โฮสต์เคยเห็นเอนทิตีที่ทำเครื่องหมายในสถานะ awake ยังคงเป็น `true` หลังจากมันหายไปแล้ว |
| `GetWatchedComponents(id)` | `std::optional<ComponentAddresses>` | address ของ component ของเอนทิตีใดก็ได้ในรายการปัจจุบัน ไม่ว่าจะ watch ไว้หรือไม่ `nullopt` เมื่อไม่อยู่ในรายการ |

### ComponentsService
| Method | Returns | Purpose |
|---|---|---|
| `ReadLife / ReadRender / ReadPositioned / ReadTargetable / ReadChest / ReadShrine / ReadStack / ReadCharges / ReadPlayer / ReadAnimated / ReadTransitionable / ReadTriggerableBlockage / ReadMinimapIcon / ReadStateMachine / ReadBase / ReadMods / ReadStats / ReadBuffs / ReadActor / ReadNpc / ReadDiesAfterTime` | Component struct | ตัวอ่าน 21 ตัว หนึ่งตัวต่อประเภท component |
| `EnumerateBuffs(addr)` | `std::vector<Buff>` | buff ที่กำลังทำงานอยู่บนเอนทิตี |
| `EnumerateActiveSkills(addr)` | `std::vector<ActiveSkill>` | ทักษะจาก component `Actor` (ดู §7 สำหรับตาราง field ของ ActiveSkill) |
| `EnumerateSkillStats(skillDetailsAddr)` | `std::vector<SkillStatEntry>` | ชุดสถิติที่ประเมินแล้วของทักษะเพียงหนึ่งเดียว (`{SetIndex, StatId, Value}`, `StatId` = แถวใน Stats.dat + 1) — set 0 คือบริบทปัจจุบัน รวมถึงค่า DPS ในแผงทักษะ (691, ×100); ดู §7 |
| `EnumerateStats(addr)` | `std::vector<StatEntry>` | สถิติที่มาจากไอเทม + บัฟ |
| `EnumerateItemMods(addr)` | `std::vector<Mod>` | Mod ที่เข้าถึงได้จาก component `Mods` |
| `EnumerateMonsterMods(ompAddr)` | `std::vector<MonsterMod>` | Mod ของมอนสเตอร์จาก component `ObjectMagicProperties` (`Components.OMP`) — `Id` / `Name` / `Metadata` + `Hash16` / `Hash32`; ตรวจจับได้ตอนเกิดก่อนที่จะมี buff ใด ๆ |
| `ReadGroundEffect(entityAddr)` | `GroundEffect` | ประเภท ground effect + รัศมีจากเอนทิตี `VisibleServerGroundEffect` — ส่ง address ของ ENTITY; จับคู่ด้วย `TypeId` (`ShockedGround`/`IgnitedGround`/…) แยกแยะ effect ที่ใช้ path เอนทิตีเดียวกัน |
| `GetHealthPercent / GetEsPercent / GetManaPercent` | `float` | ตัวช่วยอำนวยความสะดวกสำหรับค่าเปอร์เซ็นต์ |
| `IsAlive(addr)` | `bool` | พลังชีวิต > 0 |
| `GetItemRarity(addr)` | `int` | ค่า Rarity จาก component `Mods` |
| `IsItemIdentified(addr)` | `bool` | แฟล็ก Identified |
| `GetStackCount(addr)` | `int` | จำนวน stack ปัจจุบัน |
| `IsChestOpened(addr)` | `bool` | แฟล็กการเปิดหีบ |
| `GetPlayerName(addr)` | `std::string` | ชื่อผู้เล่นจาก component `Player` |
| `GetWorldPosition(renderAddr, x, y, z)` | `bool` | ตัวเข้าถึงอำนวยความสะดวกสำหรับพิกัดโลก |

### InventoryService
| Method | Returns | Purpose |
|---|---|---|
| `Scan(inventoryId)` | — | ทริกเกอร์การสแกนใหม่ฝั่งโฮสต์ (`-1` = ทั้งหมด) |
| `Get(inventoryId)` | `Inventory` | inventory เดียว โดยมีไอเทมเติมไว้แล้ว |
| `GetItems(inventoryId)` | `std::vector<InventoryItem>` | เฉพาะไอเทม |
| `GetAll()` | `std::vector<Inventory>` | inventory ทั้งหมดที่สแกนแล้ว |
| `GetName(inventoryId)` | `const char*` | ชื่อ inventory (`"MainInventory1"`, `"Cursor1"`, …) และ `"Inventory_<id>"` สำหรับ id ที่ไม่มีชื่อของตัวเอง เช่น แท็บ stash |
| `ReadItemRarity(addr)` | `int` | Rarity ต่อเอนทิตี (แก้ไข WorldItem container ให้อัตโนมัติ) |
| `ReadItemStackCount(addr)` | `int` | stack ต่อเอนทิตี (แก้ไข WorldItem container ให้อัตโนมัติ) |
| `ReadItemBaseTypeName(addr)` | `std::string` | Base type เป็น UTF-8 แบบแปลภาษา (แก้ไข WorldItem container ให้อัตโนมัติ) |
| `ReadItemUniqueName(addr)` | `std::string` | ชื่อ unique เป็นภาษาอังกฤษในทุกภาษาของเกม (รวมถึงชื่อสุ่มของไอเทม rare ที่ identify แล้ว) แก้ไข WorldItem container ให้อัตโนมัติ |
| `ReadItemPath(addr)` | `std::string` | path แบบ `Metadata/Items/...` (แก้ไข WorldItem container ให้อัตโนมัติ) |
| `ReadItemMods(addr)` | `ItemMods` | แฟล็กสรุป + vector ของ mod แยกตามประเภท 5 ชนิด (แก้ไข WorldItem container ให้อัตโนมัติ) |
| `FormatStat(statKey, v0, v1)` | `std::string` | ข้อความแบบในเกมสำหรับ stat key + ค่า ผ่าน formatter `.csd` ของโฮสต์; คืนค่าว่างจนกว่าคำอธิบายจะโหลด |
| `FormatStatLocalized(statKey, v0, v1, language)` | `std::string` | ข้อความเดียวกันในภาษาของเกม (`"Korean"`, `"ru"`, ...) เป็น UTF-8; อาร์กิวเมนต์ตัวที่ 5 ที่ไม่บังคับ `bool* pending` จะถูกตั้งค่าระหว่างที่ภาษานั้นกำลังโหลด (ให้เรียกใหม่ภายหลัง); คืนค่าว่างเมื่อไม่รู้จักภาษา หรือบนโฮสต์ก่อน 347 |
| `ReadItemBaseStats(addr)` | `ItemBaseStats` | ค่าป้องกันพื้นฐาน (Energy Shield ที่คำนวณแล้ว; Ward/Armour/Evasion พื้นฐาน); `Valid` เป็น false เมื่อไม่มี Armour component; resolve WorldItem container อัตโนมัติ |
| `ReadItemAggregatedStats(addr)` | `std::vector<std::pair<int,int>>` | `{statId, value}` รวม (waystone Item Rarity 8103 / Pack Size 8104 / Monster Rarity 8105 / Monster Effectiveness 8106 / Waystone Drop Chance 8107); resolve WorldItem container อัตโนมัติ |
| `ScanMerchantTabs()` | — | ทำให้แท็บร้านค้าที่โหลดแล้วทุกแท็บ (`10100+`) ยังคงถูกเผยแพร่: `Scan(PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST)` แล้วตามด้วย `Scan(-1)`; ทุก 250–1000 ms ขณะที่แสดงแท็บ (desktop 395+, §8) |
| `HasItemListing()` / `ReadItemListing(addr)` | `bool` / `ItemListing` | รายการขายของไอเทม: โน้ต ราคาในโน้ต (ชนิด, จำนวน, รหัสสกุลเงิน) และสถานะการล็อก; `Status` 1 / -1 / -2 (desktop 395+, §8) |
| `HasGrantedSkills()` / `ReadItemGrantedSkills(addr)` | `bool` / `GrantedSkillList` | สกิลที่ไอเทมมอบให้: path, ชื่อในภาษาของเกม และเลเวลของเจมแต่ละตัว; `Status` = จำนวนสกิล, -1 หรือ -2 (desktop 395+, §8) |
| `HasUnveilOptions()` / `ReadUnveilOptions()` | `bool` / `UnveilOptionList` | ข้อเสนอของ The Well of Souls ที่อยู่บนหน้าจอ: Id, HASH32 และเลเวลใน Mods.dat ของแต่ละข้อเสนอ ค่าที่สุ่มได้ tier สำหรับไอเทมในช่อง และไอเทมนั้น; `Status` = จำนวนข้อเสนอ (0 = ไม่มีบนหน้าจอ), -1 หรือ -2 (desktop 396+, §8) |

### UiService
| Method | Returns | Purpose |
|---|---|---|
| `Read(addr)` | `UiElement` | field ของ element (rect, แฟล็ก, จำนวน children) |
| `GetChildren(addr)` | `std::vector<uintptr_t>` | address ของ child element |
| `GetChildAt(addr, index)` | `uintptr_t` | child ตัวเดียวตาม index |
| `FollowPath(root, indices, count)` | `uintptr_t` | เดินตาม index path ที่รู้จัก |
| `IsVisible(addr)` | `bool` | แฟล็กการมองเห็นของ element เอง ไม่รวมของ ancestor (§9) |
| `GetStringId(addr)` | `std::string` | ข้อความที่แสดงของ element เป็น UTF-8 แบบแปลภาษา (ฟิลด์เดียวกับ `GetText`) |
| `GetText(addr)` | `std::string` | ข้อความที่แสดงของ element เป็น UTF-8 แบบแปลภาษา |
| `ComputeScreenRect(addr, x, y, w, h)` | `bool` | rect พิกัดหน้าจอสุดท้าย |
| `GetGameUiRoot()` | `uintptr_t` | root ของ UI ในเกม |
| `GetUiRoot()` | `uintptr_t` | root ของ UI ระดับบนสุด |
| `GetCullValue()` | `int` | threshold การ cull UI ของโฮสต์ |
| `FindPanelByStringId(parent, stringId)` | `uintptr_t` | child โดยตรงตัวแรกของ `parent` ที่ข้อความที่แสดงเท่ากับ `stringId` |
| `GetControlName(addr)` / `HasControlNames()` | `std::string` | ชื่อ control ที่ไม่ขึ้นกับภาษา, `""` ถ้าไม่มี (desktop 365+); ดู §9 |
| `FindElements(root, text, match, maxDepth, visibleOnly, maxResults)` / `HasFindElements()` | `std::vector<uintptr_t>` | ค้นหาแบบ breadth-first ที่มีขอบเขต ด้วยชื่อ control, prefix หรือข้อความแปลตามภาษา; ดู §9 |

### RenderService
| Method | Returns | Purpose |
|---|---|---|
| `WorldToScreen(wx, wy, wz, sx, sy)` | `bool` | การฉายแบบ Perspective |
| `GridToLargeMap(gx, gy, worldZ, sx, sy)` | `bool` | ฉายไปยัง overlay ของแผนที่ใหญ่ |
| `GridToMiniMap(gx, gy, worldZ, sx, sy)` | `bool` | ฉายไปยัง minimap |
| `GetLargeMapTransform()` | `MapTransform` | transform ที่คูณไว้ล่วงหน้าสำหรับการคำนวณแบบ batch |
| `GetMiniMapTransform()` | `MapTransform` | เหมือนกัน แต่สำหรับ minimap |

### TerrainService
| Method | Returns | Purpose |
|---|---|---|
| `GetWalkableGrid()` | `WalkableGridHandle` | handle แบบ RAII ไปยัง bitmap walkable ที่ใช้ 4 บิตต่อ tile |
| `GetHeightGrid()` | `HeightGridHandle` | handle แบบ RAII ไปยังความสูงภูมิประเทศต่อ tile |
| `IsWalkable(gx, gy)` | `bool` | เซลล์เดียวของตาราง walkable แบบอัดรวม (packed); โฮสต์ที่ไม่มี `GetAreaRooms` จะอ่านไบต์ผิดตัว (บนโฮสต์เหล่านั้นให้ถอดรหัส `GetWalkableGrid()` แทน) |
| `GetTerrainHeight(gx, gy)` | `float` | ค่า Z ในพิกัดโลก |
| `GetWorldToGridConvertor()` | `float` | ตัวคูณแปลงจากโลก → grid |
| `EnumerateTgtLocations(cb)` | — | เยี่ยมชมทุก instance ของ TGT ในพื้นที่ปัจจุบัน |
| `GetAreaRooms()` | `AreaRooms` | ห้องที่ถูกสร้างขึ้นของพื้นที่ในรูปแบบที่ radar ใช้จับคู่: path `.arm`, ขอบเขตเป็น tile, จุดศูนย์กลางบน grid; `{Supported, Ready, Revision, Rooms}`; ดู §11 |
| `GetAreaRoomsRevision(&ready)` | `uint64_t` | revision ของรายการห้องปัจจุบัน เป็น `0` ขณะที่ยังไม่พร้อม; ค่าที่ไม่เป็นศูนย์จะไม่ถูกนำกลับมาใช้กับรายการอื่น; การตรวจสอบราคาถูกก่อนเรียก `GetAreaRooms()` |
| `AreaRoom::Matches(pattern)` | `bool` | กฎ `RoomPattern` ของ radar: ทั้งชื่อ ไม่สนตัวพิมพ์เล็ก/ใหญ่ของ ASCII รองรับเฉพาะ `*` |

### MemoryService
| Method | Returns | Purpose |
|---|---|---|
| `Read(addr, buf, size)` | `bool` | RPM แบบดิบ |
| `ReadString(addr)` | `std::string` | narrow string ที่จบด้วย null |
| `ReadWString(addr)` | `std::wstring` | wide string ที่จบด้วย null |
| `ReadStdWString(addr)` | `std::wstring` | อ่าน container `std::wstring` ฝั่งเกม (รองรับ SSO) |
| `ReadStdVector(addr, elemSize, maxElems)` | `std::vector<uint8_t>` | byte แบบดิบ; reinterpret เป็น type ของคุณเอง |
| `GetBaseAddress()` | `uintptr_t` | base ของ module เกม |
| `GetModuleSize()` | `uintptr_t` | ขนาดของ module เกม |
| `GetPatternAddress(name)` | `uintptr_t` | ค้นหา pattern ตามชื่อ |

### LogService
| Method | Purpose |
|---|---|
| `Debug / Info / Warn / Error(msg)` | emit ที่ level ที่ตรงกัน |
| `Log(level, msg)` | string level แบบกำหนดเอง |

### EventsService
| Method | Returns | Purpose |
|---|---|---|
| `Subscribe(kind, cb)` | `Token` | dispatch แบบทั่วไป |
| `OnAreaChange / OnFrame / OnGameAttached / OnGameDetached(cb)` | `Token` | ตัวช่วย subscribe แบบบรรทัดเดียว |
| `Unsubscribe(token)` | — | ยุติการสมัครหนึ่งรายการ การปิดปลั๊กอินเพียงทำให้มันเงียบ การ unload จึงยุติมัน (§12) |

### OverlayService
| Method | Returns | Purpose |
|---|---|---|
| `SetIncludeSleepingEntities(enable)` | — | เลือกรับ entity ที่มีสถานะ `EntityState::Useless` ใน `EntitiesService.Enumerate` |
| `SetWantsOverlayInput(enable)` | — | ขอให้ overlay รับ mouse click แทนที่จะเป็น click-through |
| `SetEntityScanFlags(flags)` / `HasEntityScanFlags()` | — | ขยายการสแกนเอนทิตีของโฮสต์ (`EntityScan::IncludeSleeping`, `EntityScan::StashObjects`); desktop 365+ |
| `HasInfoWindows()`; `PluginSDK::InfoWindow` (`PluginInfoWindow.h`) | — | หน้าต่างข้อมูลพร้อมเมนูรูปเฟืองของโฮสต์ (ล็อก นำออกจากเกม รีเซ็ตตำแหน่ง ปิด) และตำแหน่งที่โฮสต์จำไว้; desktop 366+ |

ทั้งหมดเป็น idempotent ต่อปลั๊กอิน รวมกันด้วย OR กับโฮสต์และปลั๊กอินอื่น ๆ และล้างอัตโนมัติเมื่อ Disable/Unload ดูส่วนที่ 13 สำหรับรูปแบบเต็ม (รวมถึงข้อควรระวัง background-draw-list สำหรับปลั๊กอิน map-picker)

### FlasksService
| Method | Returns | Purpose |
|---|---|---|
| `GetFlask(slot)` | `std::optional<Flask>` | ขวด life/mana ตาม belt slot (0=life, 1=mana); `nullopt` หากอยู่นอกช่วงหรือไม่ได้อยู่ในเกม |
| `GetCharm(slot)` | `std::optional<Charm>` | Charm ตาม belt slot (0..2); `nullopt` หากอยู่นอกช่วงหรือไม่ได้อยู่ในเกม |
| `AllFlasks()` | `std::vector<Flask>` | ทุก flask slot รวมถึงที่ว่าง (รายการ `FlaskSlotCount()`) |
| `AllCharms()` | `std::vector<Charm>` | ทุก charm slot รวมถึงที่ว่าง (รายการ `CharmSlotCount()`) |
| `FlaskSlotCount()` | `int32_t` | จำนวน flask slot (2 ใน POE2) |
| `CharmSlotCount()` | `int32_t` | จำนวน charm slot (3 ใน POE2) |

ดูส่วนที่ 8 ("Flasks & charms") สำหรับตาราง field ของ `Flask` / `Charm` และข้อจำกัดของ `PerUseEffective`

### PricesService
| Method | Returns | Purpose |
|---|---|---|
| `LookupPrice(name)` | `PriceResult` | ค้นหาราคา fuzzy ฝั่งโฮสต์ตามชื่อที่แสดง (`found`, `chaos`, `divine`, `exalt`, `category`) |
| `LookupPriceByItem(item, &englishName)` | `PriceResult` | ราคาตามตัวตนของไอเทม (rarity, ชื่อ unique, พาธของ base) เหมือนกันในทุกภาษาของเกม; `englishName` (ไม่บังคับ) รับชื่อภาษาอังกฤษที่ใช้ค้นหา; `found == false` และ `""` บนโฮสต์ที่เก่ากว่า 371; ดู §14 |
| `CanLookupByItem()` | `bool` | โฮสต์กำหนดราคาไอเทมตามตัวตน (desktop 371+) |
| `GetRates()` | `PriceRates` | อัตราแปลง Divine / Exalted → Chaos |
| `GetStatus()` | `PriceStatus` | ตัวควบคุม `loaded` + จำนวนต่อหมวดหมู่ (`catsOk` / `catsPending` / `catsFailed`) |
| `GetRevision()` | `uint64_t` | revision ของ snapshot ราคา การเลือก และการแทนที่ราคา ให้ล้างแคชราคาและแคชป้ายที่เรนเดอร์แล้วเมื่อ revision ที่ไม่ใช่ศูนย์เปลี่ยน แม้อัตราแปลงจะไม่เปลี่ยน คืน `0` เมื่อโฮสต์รุ่นเก่าไม่มี callback เสริมนี้ |

### RuneshapeService
| Method | Returns | Purpose |
|---|---|---|
| `Runeshapes()` | `std::vector<Runeshape>` | อุปกรณ์ Expedition2Encounter ที่แก้ไขแล้วทั้งหมด (id, color, anchor, `bestIndex`) |
| `Rewards(entityId)` | `std::vector<RuneshapeReward>` | slot รางวัลต่ออุปกรณ์ โดยแต่ละ slot ถูกตีราคาผ่าน Prices service |

### AtlasService
| Method | Returns | Purpose |
|---|---|---|
| `GetPanel()` | `uintptr_t` | ที่อยู่ของพาเนล atlas; `0` = ไม่มี |
| `Nodes(detail)` | `std::vector<AtlasNode>` | โหนด atlas ทั้งหมด (พิกัดกริด, `marker`, `mapState`) |
| `Connections()` | `std::vector<AtlasConnection>` | ความเชื่อมโยงต่อ anchor (ขึ้นกับ viewport) |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `0` = แผนที่ของเส้น Rite ที่เปิดเผยแล้ว, `1` = anchor ที่เลือก |
| `GetLineSeed()` | `uint32_t` | seed การเลือกรางวัลของ Rite (`0` = ไม่มี) |
| `Weights()` | `std::vector<AtlasWeight>` | แถวน้ำหนัก eligibility ดิบ (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | ชื่อที่แสดงของโหนด (`""` เมื่อยังแก้ไขไม่ได้) |

### SekhemaService
| Method | Returns | Purpose |
|---|---|---|
| `GetPanel()` | `uintptr_t` | พาเนล trial ที่โฮสต์แก้ไขให้; `0` = ไม่มี |
| `ProbeFloor(uiAddress)` | `int` | จำนวนเลเยอร์ของ FloorData (`0` = ไม่ใช่ชั้นของ trial); ตัวกรองล่วงหน้าต้นทุนต่ำ |
| `GetFloor(panel)` | `SekhemaFloor` | ส่วนหัวของชั้น (`layerCount`, `roomCounts`, `choices`, `counter`) |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | กราฟห้องแบบคงที่ตามลำดับ `(layer, index)` |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | แถว FK เนื้อหาต่อห้อง (`rowId` / `rowName`) |
| `GetRoomUsedFlag(sm)` | `int` | `1`=ใช้แล้ว, `0`=ยังใช้งาน, `-1`=อ่านไม่ได้ |
| `GetStateMachineValue(sm, i, out)` | `bool` | ค่า shared-state หนึ่งค่า (ตามลำดับการประกาศ) |
| `GetUiStringId(uiAddress)` | `std::string` | ข้อความที่แสดงของ element เหมือน `Ui.GetText` ตัดที่ 255 ไบต์ |

### GamepadService
| Method | Returns | Purpose |
|---|---|---|
| `IsSupported()` | `bool` | โฮสต์มีเอาต์พุตคอนโทรลเลอร์สำหรับปลั๊กอิน (desktop 366+) |
| `RequestOutput(enable)` | `bool` | ขอหรือถอนการขอเอาต์พุตคอนโทรลเลอร์ (การถอนการขอจะปล่อยปุ่มที่ปลั๊กอินนี้ยังกดค้างอยู่); `false` บนโฮสต์รุ่นเก่า, สำหรับปลั๊กอินที่ไม่ได้เปิดใช้งาน หรือเมื่อช่องเอาต์พุตทั้ง 16 ช่องไม่มีช่องใดว่างเลย |
| `Pulse(button, holdMs = 100, holdLeftTrigger = false)` | `GamepadPulseResult` | กดปุ่ม 100–9950 ms: `Admitted`, `Refused`, `NotRequested`, `HostAutomation`, `NotEnabled`, `BadArgument`, `Unsupported` |
| `Cancel()` | — | ปล่อยทุกปุ่มที่การกดของปลั๊กอินนี้ยังค้างอยู่ (ไม่ปล่อยของผู้อื่นเลย) |
| `GetState()` | `GamepadState` | `Status`, `Port`, `ControllerUi`, `Requested`, `Ready()` |

การร้องขอเป็นแบบต่อปลั๊กอินและถูกทิ้งเมื่อ Disable/Unload ดูส่วนที่ 13 ("เอาต์พุตคอนโทรลเลอร์") สำหรับกฎ

### LanguageService
| Method | Returns | Purpose |
|---|---|---|
| `IsSupported()` | `bool` | โฮสต์ตอบเรื่องภาษาของโปรแกรมและภาษาของเกม ข้อความของชุดเครื่องมือ และรุ่นของข้อมูลเกม (desktop 371+) |
| `UiLanguage(&revision)` | `std::string` | ภาษาของโปรแกรมเป็นรหัสโปรแกรม (`en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW`); `revision` (ไม่บังคับ) เปลี่ยนทุกครั้งที่โฮสต์โหลดภาษา; `"en"` และ `0` บนโฮสต์รุ่นเก่า |
| `GameLanguage()` | `GameLanguageInfo` | ภาษาของไคลเอนต์เกม: `gameCode` (`en`, `ru`, `pt-BR`, `zh-TW`, `ko-KR`, ...), `csdName` (`English`, `Russian`, ...: อาร์กิวเมนต์ภาษาของ `FormatStatLocalized`), `revision` (เปลี่ยนเฉพาะเมื่อภาษาเปลี่ยน), `known` (`false` และภาษาอังกฤษบนโฮสต์รุ่นเก่า) |
| `GameString(id, gameCode = nullptr)` | `std::string` | ข้อความ UI ของเกมเอง (ClientStrings) สำหรับ `id` ในภาษาของเกมที่ระบุ (`nullptr` = ภาษาปัจจุบัน); `""` เมื่อไม่รู้จัก หรือบนโฮสต์รุ่นเก่า |
| `GameDataRevision(group)` | `uint64_t` | รุ่นของกลุ่มข้อมูลเกมที่ติดตั้งแล้ว (`PSDK_GAMEDATA_GROUP_RADAR_ICONS`, `PSDK_GAMEDATA_GROUP_DAT_SCHEMA`): โหลดใหม่ทุกอย่างที่คุณสร้างจากกลุ่มนั้นเมื่อค่าเปลี่ยน; `0` = ยังไม่มีข้อมูล, กลุ่มที่ไม่รู้จัก หรือโฮสต์รุ่นเก่า |
| `HostText(key)` | `std::string` | ข้อความของโฮสต์สำหรับคีย์ `plugin_kit_*` ในภาษาของโปรแกรม (ป้ายกำกับที่ `PluginUi.h` วาดเอง); `""` สำหรับคีย์อื่นทุกตัว หรือบนโฮสต์รุ่นเก่า |

ข้อความของปลั๊กอินเองผ่าน `PluginSDK::I18n::Tr` / `TrF` / `TrId` / `Language()` / `Revision()` (`PluginI18n.h`) ดูส่วนที่ 5 ("ภาษาของโปรแกรมและภาษาของเกม", "การแปลภาษา")

---

## 24. การกำหนดเวอร์ชัน

`PluginAbi.h` กำหนด:

```cpp
constexpr int PLUGIN_SDK_VERSION = 6;
```

ก่อน `CreatePlugin` โฮสต์จะเปรียบเทียบ `sdk_version` ในบล็อกข้อมูลของคุณ (`PluginSDK_GetInfo`, §26) กับ `PLUGIN_SDK_VERSION` ของตัวเอง หากไม่ตรงกัน ปลั๊กอินจะถูกปฏิเสธ `GetSDKVersion()` เป็นฟังก์ชันช่วยของ base class ที่โฮสต์ไม่ได้เรียก

เวอร์ชัน SDK ไม่ใช่เวอร์ชันของปลั๊กอินคุณ เวอร์ชัน `X.Y.Z` ของปลั๊กอินเองอยู่ใน `POEFIXER_PLUGIN_INFO` และใช้ตัดสินการอัปเดต (§26, §28) นอกจากนี้ `PluginSDK_GetInfo` ยังรายงานเวอร์ชัน SDK และ ImGui ที่ใช้บิลด์ DLL และโฮสต์ตรวจทั้งสองค่าก่อน `CreatePlugin`

โฮสต์ยังตรวจสอบ `HostAbi::version` และ `HostAbi::size_bytes` ภายใน `PluginSDK_AttachHost` (ประกาศแบบ inline ใน `PluginSDK.h` เมื่อกำหนด `PLUGIN_EXPORTS`) หาก field ใดไม่ตรงกับสิ่งที่ปลั๊กอินถูกสร้างด้วย `ctx()` จะใช้งานไม่ได้ accessor ของ base class `HostCompatible()` จะรายงานเป็นเท็จในกรณีนั้น และปลั๊กอินที่สุภาพควรปฏิเสธที่จะทำงาน:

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

## 25. ปลั๊กอินตัวอย่าง

มีปลั๊กอินสี่ตัวที่ออกแบบให้อ่านเป็นเอกสารประกอบได้:

- **[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)** — การแสดงตัวอย่างที่ครอบคลุมกว้าง ปลั๊กอินเดียวที่สัมผัสเกือบทุกบริการ จัดระเบียบเป็นไฟล์ย่อย `examples/Example*.h` 11 ไฟล์ (Area & Vitals, Buffs, Entities, Inventory, Memory, UI Explorer, Component Reader, Render, Terrain, Events, Log) บวกกับแบนเนอร์สรุปความครอบคลุม อ่านเมื่อต้องการเห็นการ *ใช้* บริการในบริบท

- **[`Plugins/Radar/`](https://github.com/POEFixer/Radar)** — ตัวอย่างที่เน้นการใช้งานจริง ~200 บรรทัด overlay แบบเรดาร์ที่สร้างขึ้นบน public SDK ทั้งหมด — ไม่มี offset ไม่มีการอ่าน memory ดิบ render แผนที่ walkable พร้อมจุดต่อเอนทิตีผ่าน `Render.GridToLargeMap` อ่านเมื่อต้องการดูโค้ด *ขั้นต่ำ* สำหรับผลลัพธ์เฉพาะ

- **[`Plugins/FarmCounter/`](https://github.com/POEFixer/FarmCounter)** — ตัวติดตามการฟาร์ม บันทึกการลงแผนที่ มูลค่าของที่ได้ผ่าน `ctx()->Prices` ม็อดของพื้นที่ผ่าน `ctx()->Game.GetAreaMods` สแนปช็อตช่องเก็บของ ประวัติ SQLite ที่รวมมาในตัว และโอเวอร์เลย์ แสดงวิธีรวมการเก็บข้อมูลถาวรและโอเวอร์เลย์ไว้ใน DLL เดียว

- **[`Plugins/NinjaPricer/`](https://github.com/POEFixer/NinjaPricer)** — overlay ราคาไอเทม ตั้งราคาไอเทมใน inventory และบนพื้นผ่านบริการราคาที่แชร์กันของโฮสต์ (`ctx()->Prices`, §14) โดยไม่มีโค้ดเครือข่ายของตัวเอง พร้อมหน้าต่างรางวัลต่อ Runeshape (`ctx()->Runeshape`, §15) แสดงการ iterate inventory และการตั้งราคาจริงที่สร้างบนบริการข้อมูลของโฮสต์

ปลั๊กอินทางการทุกตัวเป็นรีโพซิทอรีสาธารณะที่ [github.com/POEFixer](https://github.com/POEFixer) รายการล่าสุดอยู่ในแคตตาล็อกปลั๊กอิน ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog))

---

## 26. ข้อมูลปลั๊กอินและเวอร์ชัน (จำเป็น)

ทุกปลั๊กอินต้องอธิบายตัวเองหนึ่งครั้งด้วย `POEFIXER_PLUGIN_INFO` มาโครนี้สร้างฟังก์ชันที่ export ชื่อ `PluginSDK_GetInfo` ซึ่ง POEFixer เรียก **ก่อน** `CreatePlugin` DLL ที่ไม่มีฟังก์ชันนี้จะไม่ถูกโหลด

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

เขียนมาโครนี้เพียงครั้งเดียวต่อปลั๊กอิน ในขอบเขต global ของไฟล์ `.cpp` ไฟล์เดียว หลัง include `PluginSDK.h` และ `imgui.h` ใช้เฉพาะ string literal และหนึ่งอาร์กิวเมนต์ต่อบรรทัด เพราะเครื่องมือเผยแพร่จะอ่านมาโครจากซอร์สโค้ด

| ฟิลด์ | ความหมาย |
|---|---|
| id | ชื่อโฟลเดอร์ = ชื่อ DLL (`Plugins/FarmCounter/FarmCounter.dll`) ยาว 1-64 อักขระจาก `A-Z a-z 0-9 _` หาก id ต่างจากชื่อโฟลเดอร์ ปลั๊กอินยังโหลดได้แต่จะมีคำเตือน |
| ชื่อที่แสดง | UTF-8 แสดงเป็นชื่อแท็บของปลั๊กอิน ในตัวจัดการปลั๊กอิน และในแคตตาล็อกปลั๊กอิน ใช้คำปกติที่มีช่องว่าง (`"Farm Counter"`) ส่วน `GetName()` ยังเป็นชื่อภายใน |
| เวอร์ชัน | `X.Y.Z`: X มี 1-3 หลักโดยไม่ขึ้นต้นด้วยศูนย์ Y และ Z มีหลักเดียวพอดี ไม่มีคำนำหน้าหรือคำต่อท้าย (`1.0.0` ไม่ใช่ `v1.0.0` หรือ `1.0.0-beta`) |
| ผู้พัฒนา | UTF-8 แสดงในตัวจัดการปลั๊กอิน |
| คำอธิบาย | ประโยคสั้น ๆ หนึ่งประโยค (ไม่เกิน 200 ไบต์) บอกผู้เล่นว่าปลั๊กอินให้อะไร แสดงในตัวจัดการปลั๊กอินและแคตตาล็อก |

**หมายเลขเวอร์ชัน** ทุกรีลีสเพิ่มหลักสุดท้ายทีละหนึ่ง และเลข 9 จะทดไปหลักถัดไป: `1.0.8` → `1.0.9` → `1.1.0`, `1.9.9` → `2.0.0` POEFixer จะเสนออัปเดตก็ต่อเมื่อเวอร์ชันที่เผยแพร่สูงกว่าเวอร์ชันที่ติดตั้งอยู่ ดังนั้นทุกรีลีสต้องมีหมายเลขใหม่

มาโครตรวจ id รูปแบบเวอร์ชัน และความยาวคำอธิบายตอนคอมไพล์ (`static_assert`) ค่าที่ผิดจึงทำให้บิลด์ล้มพร้อมข้อความที่อ่านเข้าใจได้ ปลั๊กอินอ่านบล็อกของตัวเองได้ เช่น เพื่อแสดงเวอร์ชัน: `PluginSDK_GetInfo()->version`

**สิ่งที่ POEFixer ปฏิเสธ** โฮสต์อ่านบล็อกก่อน `CreatePlugin` และจะไม่โหลด DLL เมื่อ:

- DLL ไม่มี `PluginSDK_GetInfo` (บิลด์สำหรับ POEFixer ที่เก่ากว่า 364)
- บล็อกเสียหาย หรือการอ่านบล็อกทำให้เกิดข้อผิดพลาด
- `sdk_version` ต่างจาก `PLUGIN_SDK_VERSION` ของโฮสต์
- `imgui_version_num` ต่างจาก `IMGUI_VERSION_NUM` ของโฮสต์
- เวอร์ชันหรือ id ผิดกฎข้างต้น

ปลั๊กอินที่ถูกปฏิเสธยังอยู่ในรายการพร้อมเหตุผล และทั้งแท็บของปลั๊กอินและตัวจัดการปลั๊กอินจะเสนอการอัปเดต การตรวจ ImGui มีขึ้นเพราะปลั๊กอินคอมไพล์ Dear ImGui ชุดของตัวเอง (§3) แต่วาดลงในคอนเท็กซ์ ImGui ของโฮสต์ โครงสร้างของคอนเท็กซ์เปลี่ยนไปในแต่ละเวอร์ชันของ ImGui ปลั๊กอินที่บิลด์ด้วยเวอร์ชันอื่นจึงอาจทำให้สถานะอินเทอร์เฟซของโฮสต์เสียหายหรือทำให้โอเวอร์เลย์ล่ม

**หลัง `CreatePlugin`** โฮสต์จะปฏิเสธปลั๊กอินที่ตอบด้วยข้อมูลที่ไม่อาจมาจาก SDK นี้: `CreatePlugin` ไม่คืนออบเจ็กต์ที่ใช้ได้ `PluginSDK_AttachHost` หรือ `GetName()` แครช หรือ `GetName()` คืนค่าที่ไม่ใช่ข้อความที่อ่านได้ยาวไม่เกิน 256 ไบต์และไม่มีอักขระควบคุม (อนุญาตพอยน์เตอร์ว่าง: จะใช้ชื่อโฟลเดอร์แทน) กรณีนี้เกิดกับ DLL ที่บิลด์ด้วยคอมไพเลอร์ที่มี C++ ABI ต่างจาก Visual C++ (MinGW / GCC, clang ในโหมด GNU) หรือด้วย `PluginSDK.h` ที่ถูกแก้ไข โฮสต์จะไม่เรียกปลั๊กอินนั้นอีกและคง DLL ไว้จนโปรแกรมปิด การอัปเดตปลั๊กอินนั้นจึงมีผลในการเริ่มครั้งถัดไป ให้บิลด์ด้วย Visual C++ (v143, x64) และ header ของ SDK ที่ไม่ได้แก้ไข

**ปลั๊กอินที่ทำให้โปรแกรมปิดลงระหว่างโหลด** (การแครชที่ไม่มีตัวจัดการ exception ใดจับได้ เช่น heap เสียหาย หรือโค้ดของปลั๊กอินสั่งปิดโปรแกรมระหว่าง `DllMain`, `CreatePlugin` หรือ `OnEnable` ตอนเริ่มโปรแกรม) จะถูกข้ามในการเริ่มครั้งถัดไป ผู้ใช้จะเห็นสาเหตุในแท็บของปลั๊กอินและโหลดอีกครั้งได้ ส่วน DLL บิลด์ใหม่จะถูกโหลดอีกครั้งเอง

**ปลั๊กอินที่ทำให้โปรแกรมที่กำลังทำงานแครชหรือค้าง** จะถูกระบุชื่อและจดจำไว้ (POEFixer 415 ขึ้นไป) เมื่อเฟรมแรกของการแครชหลังโค้ดของ Windows และรันไทม์ C++ อยู่ใน DLL ของคุณ (ในเธรดใดก็ได้ รวมถึงเธรดของคุณเอง เช่น exception ที่หลุดออกจาก callback หรือเธรดของคุณ) หรือโปรแกรมหยุดตอบสนองภายใน frame callback ของคุณ (`Events.Subscribe` ด้วย `Frame`) หรือ `DrawUI` ของคุณ การเริ่มครั้งถัดไปจะนับเหตุการณ์นั้นให้ปลั๊กอินของคุณ ครั้งแรกใน 7 วันผู้ใช้จะได้รับแจ้งหนึ่งครั้ง ครั้งที่สองภายใน 7 วันโปรแกรมจะเริ่มโดยไม่เปิดปลั๊กอินของคุณ (ตัวเลือกของผู้ใช้ว่าจะใช้งานยังคงถูกเก็บไว้) จนกว่าผู้ใช้จะคลิก **เปิดอีกครั้ง** ในแท็บของมัน หลังจากนั้นจะหยุดในการเริ่มครั้งต่อ ๆ ไปเฉพาะเมื่อเกิดการแครชหรือค้างครั้งใหม่ บิลด์ใหม่ของ DLL ของคุณ (การอัปเดต) จะเริ่มนับใหม่ และหนึ่งสัปดาห์ที่ไม่มีเหตุการณ์จะล้างการนับ ปลั๊กอินในแคตตาล็อกของโปรแกรมเองก็ใช้กฎเดียวกัน ดังนั้นให้ดักจับทุก exception ในเธรดและ callback ของคุณเอง อย่าปล่อยให้ exception หลุดออกจากเธรดหรือ Windows callback และทำให้ frame callback และ `DrawUI` สั้น

---

## 27. ชุดเครื่องมือ UI สำหรับปลั๊กอิน (`PluginUi.h`)

`POEFixer/plugin_sdk/PluginUi.h` ทำให้หน้าตั้งค่าของปลั๊กอินดูเหมือนแท็บของ POEFixer เอง (Health Bars, Atlas) เป็น header ไฟล์เดียวและพึ่งพาเพียง `imgui.h` และ `PluginI18n.h` สีมาจากสไตล์ ImGui ปัจจุบันซึ่งโฮสต์เติมจากธีมของผู้ใช้ ปลั๊กอินจึงตามทุกธีมโดยไม่ต้องระบุชื่อธีม ให้ส่งข้อความของคุณเองผ่าน `I18n::Tr` (§5, "การแปลภาษา") ป้ายกำกับไม่กี่อันของชุดเครื่องมือเองตามภาษาของโปรแกรมอยู่แล้ว

| ตัวช่วย | สิ่งที่ได้ |
|---|---|
| `BeginCard(id)` / `EndCard()` | การ์ดมีกรอบหนึ่งใบต่อหนึ่งส่วน มีระยะขอบด้านในเพื่อไม่ให้อะไรชิดขอบ |
| `Heading(icon, title, help)` | หัวข้อส่วนด้วยสีเน้นเหนือเส้นคั่น (`icon` เป็น `nullptr` ได้); `help` ที่ไม่บังคับจะวาง `?` พร้อมคำอธิบายยาวไว้ถัดจากชื่อหัวข้อทันที ในช่องว่างก่อนถึงเส้น |
| `Hint(text)` | บรรทัดคำอธิบายรองที่ตัดบรรทัดอัตโนมัติ |
| `Tip(text)`, `HelpMarker(text)` | ทูลทิปหลายบรรทัดแบบตัดบรรทัดสำหรับรายการล่าสุด (แม้ถูกปิดใช้งาน) และเครื่องหมาย `?` ข้างตัวควบคุมที่มีคำอธิบายยาว (สำหรับหัวข้อส่วนให้ใช้ `help` ของ `Heading`) |
| `Check(label, id, &value, tip)` | ช่องทำเครื่องหมายที่มี `###id` คงที่และทูลทิป |
| `LabelColumn`, `Row(label)`, `RowNoWidth(label)` | คอลัมน์ป้ายกำกับที่วัดขนาดแล้วหนึ่งคอลัมน์ต่อบล็อกของแถวที่มีป้ายด้านซ้าย `Row` ยังตั้งความกว้างของตัวควบคุมให้เหมาะสม |
| `SliderIntRow`, `SliderFloatRow` | ป้ายกำกับ แถบเลื่อนแบบจำกัดค่า และทูลทิปในการเรียกครั้งเดียว |
| `SubtleButton`, `ButtonWidth`, `AlignRight` | ปุ่มรองแบบเรียบ ความกว้างปุ่มที่วัดแล้ว การจัดชิดขวา |
| `Swatch`, `Combo`, `InputString`, `InputStringMultiline` | ช่องสี คอมโบที่ id รายการคงที่ และช่องข้อความสำหรับ `std::string` |
| `ConfirmPopup(id, text)` | การยืนยันขนาดเล็กแบบไม่ใช่โมดัล (เปิดด้วย `ImGui::OpenPopup(id)`) |
| `StatusPill(text, color)` | ชิปสถานะขอบมนขนาดเล็ก ("Live", "Off") |
| `HotkeyCapture(id, &vk, tip)`, `KeyName(vk)` | ปุ่มกำหนดคีย์: คลิกปุ่มแล้วกดคีย์หรือปุ่มเมาส์ (ขวา กลาง 4 5) Esc ยกเลิก **Clear** ล้างการกำหนด เก็บเป็นรหัส virtual-key ของ Windows |
| `Disclosure(label, id, open)` | แถวพับ/ขยายแบบเรียบที่อยู่ภายในการ์ด (ไม่ต้องเรียก `TreePop`) |
| `BeginDiagnostics(tip, id)` / `EndDiagnostics()` | ส่วนวินิจฉัยของปลั๊กอิน: การ์ดของตัวเองที่มีแถวเดียว (ไอคอนแมลง, **Diagnostics**) สำหรับเปิดส่วนนี้ ให้วาดเนื้อหา และเรียก `EndDiagnostics()` เฉพาะเมื่อได้ค่า `true` เท่านั้น ถ้าเป็น `false` การ์ดถูกปิดอยู่แล้ว |
| `IsCapturingHotkey()`, `IsWaitingForKey()` | `IsCapturingHotkey()` เป็นจริงขณะกำลังกำหนดปุ่มและจนกว่าจะปล่อยปุ่มที่เพิ่งกำหนด: ให้หยุดปุ่มลัดของปลั๊กอินเองระหว่างนั้น ส่วน `IsWaitingForKey()` เป็นจริงเฉพาะขณะที่ปุ่มกำลังรอการกดคีย์ |
| `WideEnoughForTwoColumns()` | ยังพอสำหรับสองคอลัมน์หรือไม่ |
| `TextOutlined`, `Panel`, `PanelPadding`, `SnapPx` | การวาดโอเวอร์เลย์ในเกม: ข้อความตรงพิกเซลที่มีขอบเข้ม และแผงโปร่งแสงมาตรฐาน |

ตัวอย่างการ์ดตั้งค่า:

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

กฎการจัดวาง:

1. **การ์ด** หนึ่งการ์ดต่อหนึ่งส่วน และ `ImGui::Spacing()` ระหว่างการ์ด ข้อความ ช่องกรอก หรือปุ่มต้องไม่ชิดขอบแท็บ หน้าต่าง หรือการ์ด
2. **คอลัมน์ป้ายกำกับ** แถวที่มีป้ายด้านซ้ายในบล็อกเดียวกันใช้ `LabelColumn` เดียวที่สร้างจากป้ายทั้งหมดของบล็อก ห้ามกำหนดตำแหน่งหรือความกว้างตายตัว เช่น `SameLine(120)` หรือ `PushItemWidth(80)`
3. **ทูลทิป** ตัวควบคุมที่ผลไม่ชัดเจนทุกตัวต้องมี `Tip(...)` ทูลทิปต้องตัดบรรทัด (ประมาณ 30 em) หรือแบ่งด้วย `\n` รายละเอียดยาวให้อยู่หลัง `?` ไม่ใช่ในป้าย ของส่วนอยู่ใน `Heading(icon, title, help)` ของตัวควบคุมอยู่ใน `HelpMarker` (`HelpMarker` ที่วางหลังหัวข้อจะไปอยู่บนบรรทัดของหัวข้อนั้น)
4. **ตัวควบคุมที่ขึ้นกับตัวอื่น** ให้ทำให้จางด้วย `ImGui::BeginDisabled()` / `EndDisabled()` ห้ามซ่อน
5. **id คงที่** ใช้ `Check(label, id, ...)` หรือ `"Text###id"` เพื่อไม่ให้การเปลี่ยนป้ายรีเซ็ตตัวควบคุม
6. **สองคอลัมน์** เฉพาะเมื่อ `WideEnoughForTwoColumns()` มิฉะนั้นให้เรียงการ์ดต่อกันลงมา
7. **ปุ่มลัด** ใช้ `HotkeyCapture` ซึ่งเก็บรหัส virtual-key ที่ส่งให้ `GetAsyncKeyState` ได้
8. **ข้อความโอเวอร์เลย์** ใช้ `TextOutlined` (อ่านได้บนทุกพื้นหลัง) และใช้ `Panel` เป็นพื้นหลัง
9. **ห้ามใช้ `ImGui::BeginPopupModal`** เพราะโอเวอร์เลย์ไม่สามารถจัดการการคลิกบนพื้นหลังของโมดัลได้ ให้ใช้ `ConfirmPopup` หรือ `ImGui::BeginPopup`
10. **ทดสอบแบบแคบและแบบใหญ่** ทำหน้าต่าง POEFixer ให้แคบและลอง Font Scale 0.8 ถึง 1.5 ต้องไม่มีอะไรซ้อนทับหรือถูกตัด
11. **Diagnostics** (การทดลองรัน สถานะการสแกน สิ่งที่ปลั๊กอินมองเห็น) ให้อยู่ท้ายสุด ภายใน `BeginDiagnostics` / `EndDiagnostics` เพื่อให้หน้าตาเหมือนกันในทุกปลั๊กอิน

[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) ใช้ชุดเครื่องมือนี้ในแท็บตั้งค่าและเป็นเลย์เอาต์อ้างอิง

---

## 28. การแจกจ่ายและการอัปเดต

**การบิลด์** คอมไพล์ Dear ImGui 1.93.0 ชุดของ SDK จาก `POEFixer/imgui/` (§3) ห้ามใช้ ImGui ชุดอื่นหรือเวอร์ชันอื่น เพราะโฮสต์จะปฏิเสธปลั๊กอินที่บิลด์ด้วย `IMGUI_VERSION_NUM` อื่น (§26) บิลด์ Release x64 โดยไม่มีข้อมูลดีบัก เพื่อให้ DLL ไม่มีการอ้างอิง PDB และไม่มีพาธโฟลเดอร์ในเครื่อง

**การเผยแพร่** เผยแพร่แต่ละเวอร์ชันเป็น release บน GitHub:

- แท็ก `v<เวอร์ชัน>` ซึ่งเป็นหมายเลขเดียวกับใน `POEFIXER_PLUGIN_INFO` (`v1.2.3` สำหรับ `"1.2.3"`)
- asset หนึ่งไฟล์ชื่อ `<Name>.zip` ที่มี `Plugins/<Name>/<Name>.dll` และไฟล์ที่ปลั๊กอินต้องใช้ขณะทำงานใน `Plugins/<Name>/` (เช่น `Plugins/SekhemaHelper/resources/`) ห้ามมีอย่างอื่นใน zip รายการที่อยู่นอก `Plugins/<Name>/` จะทำให้ทั้งแพ็กเกจถูกปฏิเสธ
- ไม่มีไฟล์ PDB และไม่มีไฟล์ที่มีพาธในเครื่องของคุณ
- บันทึกรีลีสเป็นบรรทัดหัวข้อย่อย `- ` ซึ่ง POEFixer จะแสดงใน "What's new"

การอัปเดตจะแทนที่เฉพาะไฟล์ใน zip และเก็บไฟล์อื่นทั้งหมดในโฟลเดอร์ปลั๊กอินไว้ อย่าใส่ไฟล์ที่ผู้ใช้แก้ไข (การตั้งค่า ประวัติ) ใน zip ให้สร้างขึ้นขณะทำงาน เพื่อไม่ให้การอัปเดตเขียนทับ

**ผู้เล่นติดตั้งอย่างไร**

- **ปลั๊กอินทางการ** อยู่ในแคตตาล็อกปลั๊กอินของ POEFixer ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)) ผู้เล่นติดตั้งได้จาก **Plugins → Plugin Manager → Available** และไฟล์ที่ดาวน์โหลดจะถูกตรวจกับ SHA-256 ในแคตตาล็อก
- **ปลั๊กอินของคุณเอง** ติดตั้งได้ด้วย **Plugins → Plugin Manager → Add from GitHub** และที่อยู่รีโพซิทอรีของคุณ โดยชื่อรีโพซิทอรีต้องตรงกับ id ของปลั๊กอิน release ล่าสุดต้องมีแท็ก `vX.Y.Z` และ asset ต้องชื่อ `<Repo>.zip` (ไม่เกิน 64 MiB) id ที่มีอยู่แล้วในแคตตาล็อกทางการเพิ่มด้วยวิธีนี้ไม่ได้ ขอให้ผู้เล่นเพิ่มเฉพาะปลั๊กอินจากผู้พัฒนาที่ไว้ใจ

POEFixer ตรวจแคตตาล็อกและรีโพซิทอรีที่เพิ่มไว้เมื่อเริ่มโปรแกรมและตามช่วงเวลาที่ผู้เล่นเลือก และเสนออัปเดตเมื่อเวอร์ชันของ release ล่าสุดสูงกว่าเวอร์ชันที่ติดตั้ง การอัปเดตจะถูกดาวน์โหลด ตรวจสอบ และโหลดปลั๊กอินใหม่ในที่เดิมโดยคงการตั้งค่าและสถานะเปิด/ปิดไว้ ปลั๊กอินที่ติดตั้งจากตัวจัดการปลั๊กอินจะเปิดใช้งานทันที ส่วนปลั๊กอินที่คัดลอกไปไว้ใน `Plugins/` ด้วยมือจะเริ่มในสถานะปิด

---

## Snapshot ของ inventory (SDK v6, 2026-09-13)

`ctx()->Inventory.ReadSnapshot(inventoryId)` คืน `PluginSDK::InventorySnapshot` ที่สอดคล้องกันเป็นชุดเดียว:

| Field | Meaning |
| --- | --- |
| `Supported` | โฮสต์มี callback SDK v6 แบบ optional ตัวนี้ |
| `Ready` | inventory ที่ร้องขอมีการสแกนไอเทมจริงซึ่งเป็นของพื้นที่ปัจจุบันของ publication ที่เก็บไว้ |
| `ScanStamp` | โทเค็นทึบแสง (opaque) ที่ระบุการสแกนที่เสร็จสมบูรณ์ของ inventory นั้น เป็นศูนย์เมื่อไม่มีให้ ใช้เปรียบเทียบความเท่ากันเท่านั้น |
| `AreaChangeCounter` | โทเค็นพื้นที่ของ publication ที่เก็บไว้นั้น ให้เทียบกับ snapshot ของเกมที่ consumer ของคุณใช้ |
| `Value` | metadata ของ inventory และสำเนาของไอเทม/สตริงที่เป็นเจ้าของเอง จาก publication เดียวกัน; ว่างเปล่าเมื่อยังไม่พร้อม |

ผลลัพธ์ที่พร้อม (Ready) ซึ่ง `Value.Items.empty()` เป็น true พิสูจน์ได้ว่า inventory ว่างจริง ผลลัพธ์ที่ยังไม่ได้อ่าน หายไป ถูกถอดการเชื่อมต่อ (detached) มาจากพื้นที่เก่า (stale-area) หรือไม่สมบูรณ์ จะมี `Ready == false` อย่าถือว่ามันว่าง การเรียกนี้อ่านจากแคช: `Scan(id)` ยังคงเป็นคำขอแบบ asynchronous และการอ่านซ้ำของการสแกนที่เสร็จสมบูรณ์เดียวกันจะคืน `ScanStamp` ตัวเดิม consumer ที่ต้องการการสแกนสองครั้งที่ตรงกันต้องรอ stamp ที่ไม่ใช่ศูนย์และต่างกันสองค่า อย่าตีความ stamp เป็นนาฬิกา และอย่านำไปแปลงเป็นอายุ

publication ของ inventory อาจใหม่กว่า snapshot ของเกมที่ได้มาแยกต่างหาก ก่อนจะนำการสแกนไปเป็นของแผนที่หรือเซสชันใด ให้กำหนดว่า `AreaChangeCounter` ของมันต้องตรงกับ snapshot ของเกมนั้น หากไม่ตรงให้ปฏิเสธโดยไม่ใช้ (consume) `ScanStamp` ของมัน การตรวจนี้ใช้กับการ peek เพื่อรีเซ็ตเซสชันที่ทำก่อนเฟรมเกมถัดไปด้วย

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

ABI เพิ่มเพียง `HostAbi::read_inventory_snapshot` ที่ส่วนท้าย; SDK ตรวจช่วง `size_bytes` ทั้งหมดก่อนอ่านตัวชี้ของมัน เวอร์ชัน SDK ยังคงเป็น 6 `InventoryAbi`, `InventoryServiceAbi` และพฤติกรรมเดิมของ `Get`, `GetAll`, `GetItems` และ `Scan` ไม่เปลี่ยนแปลง ผู้เรียกไม่ควรนำการตรวจความพร้อมแยกต่างหากมารวมกับการ enumerate แบบเดิมเพื่อสร้างการรับประกันนี้ขึ้นใหม่


---

[← Home](Home)
