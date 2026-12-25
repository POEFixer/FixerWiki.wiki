[← Home](Home)

---

# 플러그인 개발 가이드

POEFixer 플러그인은 런타임에 `Plugins/<PluginName>/<PluginName>.dll` 경로에서 로드되는 네이티브 C++ DLL입니다. 실시간 게임 상태를 읽고, ImGui 오버레이를 그리고, 자체 설정을 영구 저장하고, 호스트 이벤트를 구독합니다.

---

## 1. 개요

플러그인 SDK는 3계층 아키텍처로 구성되어 있습니다.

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

- 플러그인 작성자는 정확히 하나의 헤더만 포함하면 됩니다. `POEFixer/plugin_sdk/PluginSDK.h`.
- 해당 헤더는 `PluginSDK::` 네임스페이스 내의 모든 것을 선언하며, 그 아래에서 `PluginAbi.h`의 C ABI를 가져옵니다. 후자의 존재를 언급할 수는 있지만, 직접 들여다볼 일은 거의 없습니다.
- 모든 `std::*` 컨테이너는 플러그인 DLL 내부에 존재합니다. 호스트 경계를 넘는 것은 POD뿐입니다. 즉, 특정 툴체인 버전으로 빌드된 플러그인이 호스트의 STL과 얽힐 일이 없습니다 — 공유되는 타입은 정수, 부동소수점, 포인터, 작은 구조체뿐입니다.

SDK 헤더 위치는 다음과 같습니다.

- `POEFixer/plugin_sdk/PluginSDK.h` — 플러그인 작성자가 사용하는 C++ 래퍼.
- `POEFixer/plugin_sdk/PluginAbi.h` — 그 아래의 순수 C ABI.

저장소에 함께 제공되는 참조 플러그인(문서처럼 읽어보세요): `Plugins/ExamplePlugin/`, `Plugins/Radar/`, `Plugins/FarmCounter/`, `Plugins/NinjaPricer/`. 모두 [github.com/POEFixer](https://github.com/POEFixer)의 공개 저장소입니다.

---

## 2. Hello-world 플러그인

로드되어 호스트 로그에 메시지를 출력하는 최소한의 플러그인입니다.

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

`Plugins/Hello/Hello.dll`로 빌드하고 호스트를 다시 시작한 다음, **Plugins** 아래의 해당 플러그인 탭에서 활성화합니다. `POEFIXER_PLUGIN_INFO`는 필수이며, 없으면 POEFixer가 DLL을 거부합니다(§26).

---

## 3. 프로젝트 설정

[`Plugins/ExamplePlugin/ExamplePlugin.vcxproj`](https://github.com/POEFixer/ExamplePlugin/blob/master/ExamplePlugin.vcxproj)를 표준 템플릿으로 사용하세요. 필수 설정은 다음과 같습니다.

- **Configuration type:** DynamicLibrary
- **Platform toolset:** v143 (Visual Studio 2022)
- **Character set:** Unicode
- **Language standard:** `stdcpp20`
- **Runtime library:** `MultiThreadedDLL` (Release) / `MultiThreadedDebugDLL` (Debug). 호스트와 반드시 일치해야 합니다.
- **Preprocessor definitions:** `PLUGIN_EXPORTS;NDEBUG;_WINDOWS;_USRDLL;_CRT_SECURE_NO_WARNINGS`
- **Additional include directories:** `$(SolutionDir)POEFixer`
- **Output directory:** `$(SolutionDir)x64\Release\Plugins\<YourPlugin>\`
- **Target name:** 폴더 이름과 일치해야 합니다 (`Plugins/MyPlugin/` → `MyPlugin.dll`)

호스트는 `Plugins/` 내의 각 하위 폴더를 스캔하여 `<FolderName>.dll`을 찾습니다. DLL은 네 가지 심볼을 내보내야 합니다.

- `CreatePlugin` — 팩토리; `PluginSDK::Plugin*`을 반환합니다.
- `DestroyPlugin` — 소멸자; `PluginSDK::Plugin*`을 받습니다.
- `PluginSDK_AttachHost` — `Context`를 연결합니다. `PluginSDK.h` 내부에 정의되어 있으며, `PLUGIN_EXPORTS`가 설정되면 자동으로 생성됩니다.
- `PluginSDK_GetInfo` — 플러그인의 id, 표시 이름, 버전, 빌드에 사용한 ImGui 버전. `POEFIXER_PLUGIN_INFO(...)`가 생성합니다(§26).

권장 소스 레이아웃:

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

`Directory()`는 호스트 EXE 디렉터리를 기준으로 한 절대 UTF-8 경로를 반환합니다 — EXE 경로를 직접 앞에 붙이지 마세요. 디렉터리 문자열은 `PluginSDK::Plugin` 내부에 값으로 소유되므로, 호스트의 컨테이너 재할당이나 리로드 주기에 영향을 받지 않고 수명이 보장됩니다.

파일 시스템 작업에는 `Directory()`보다 **`DirectoryPath()`** 사용을 권장합니다. `DirectoryPath()`는 명시적인 UTF-8→와이드 문자 변환을 거쳐 만든 `std::filesystem::path`를 반환합니다. `Directory()` 문자열을 그대로 `std::filesystem::path`나 `std::ifstream`에 전달하면 시스템 ANSI 코드 페이지가 그 바이트를 다르게 해석하므로, 키릴 문자/CJK 이름의 사용자 폴더 아래에 설치된 호스트에서는 경로가 깨지고 설정 파일이 플러그인 폴더 밖에 저장됩니다. 표시와 로깅에는 `Directory()`를 쓰고, 경로를 만들거나 파일을 열 때는 항상 `DirectoryPath()`를 쓰세요.

모든 플러그인은 `POEFIXER_PLUGIN_INFO` 앞에서 `POEFixer/imgui/imgui.h`를 포함하며, 매크로가 그 버전을 기록합니다. SDK는 `POEFixer/imgui/`에 Dear ImGui **1.93.0**을 포함합니다. 반드시 이 사본을 컴파일하고 다른 ImGui 사본이나 버전은 사용하지 마세요. 호스트는 다른 ImGui 버전으로 빌드된 플러그인을 거부합니다(§26). 그리려면 다음 파일을 `<ClCompile>`에 추가하세요(호스트도 이 파일을 링크하지만 플러그인 쪽 ImGui는 DLL마다 따로 있습니다).

```
..\..\POEFixer\imgui\imgui.cpp
..\..\POEFixer\imgui\imgui_draw.cpp
..\..\POEFixer\imgui\imgui_tables.cpp
..\..\POEFixer\imgui\imgui_widgets.cpp
```

`OnEnable`, `DrawUI`, `DrawSettings`에서 호스트의 ImGui 컨텍스트에 연결합니다. 이 컨텍스트는 `DrawUI`와 `DrawSettings` 사이에서 다를 수 있습니다(§22의 함정 7 참고).

```cpp
if (ctx()->ImGuiContext)
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
```

---

## 4. 수명주기 훅

`PluginSDK::Plugin`은 가상 베이스 클래스입니다. 플러그인에서 다음 항목들을 오버라이드하세요(대략 호출 순서대로 정리됨).

| 메서드 | 호출 시점 | 일반적인 용도 |
|---|---|---|
| `const char* GetName() const` | 생성 직후 한 번 | 플러그인 표시 이름 반환 |
| `void OnEnable(bool isGameAttached)` | 사용자가 플러그인을 활성화할 때(또는 영구 저장된 경우 시작 시) | 설정 로드, 이벤트 구독, ImGui 컨텍스트 연결 |
| `void DrawSettings()` | 플러그인 설정 패널이 열려 있는 동안 매 프레임 | 설정용 ImGui 컨트롤 |
| `void DrawUI()` | 플러그인이 활성화된 동안 매 프레임 | ImGui 오버레이 그리기 (게임 오버레이용으로는 `ImGui::GetBackgroundDrawList()` 사용) |
| `bool WantsOverlay() const` | 매 프레임 폴링 | 호스트가 오버레이(클릭-스루) 모드이길 원하면 `true` 반환 |
| `void SaveSettings()` | 60초마다(호스트 자동 저장), 비활성화 시 및 호스트 종료 시 | 설정을 디스크에 영구 저장 |
| `void OnDisable()` | 사용자가 비활성화하거나 호스트 종료 시 | 리소스 해제, 이벤트 구독 해제 |

`GetName`만 필수이며, 나머지는 안전한 기본값이 있습니다.

`CreatePlugin` 전에 호스트는 플러그인의 정보 블록(§26)을 읽고, 블록이 없거나 다른 SDK 또는 ImGui 버전용으로 빌드된 DLL을 거부합니다. 호스트는 `CreatePlugin` 직후 `GetName()`의 반환값을 신뢰할 수 없는 데이터로 읽습니다. 제어 문자가 없는 256바이트 이하의 읽을 수 있는 텍스트가 아니면 플러그인이 거부됩니다(§26).

---

## 5. Context

`ctx()`는 `const PluginSDK::Context*`를 반환하며, 18개의 서비스를 집합한 것입니다.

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

각 서비스가 무엇에 사용되는지 한눈에 보기:

| 서비스 | 사용 목적 |
|---|---|
| `GameService`       | 스냅샷, 상태 플래그, 화면 + 창 정보 |
| `EntitiesService`   | 열거, id로 조회, watch 수명주기 |
| `ComponentsService` | 21개의 리더 + 4개의 열거자 + 약 10개의 편의 헬퍼 |
| `InventoryService`  | 스캔, 열거, 아이템별 모드 읽기 |
| `UiService`         | 트리 순회, `FindPanelByStringId`, `ComputeScreenRect` |
| `RenderService`     | `WorldToScreen`, `GridTo{Large,Mini}Map`, 좌표 변환 |
| `TerrainService`    | 보행 가능 + 높이 그리드(RAII), TGT 위치 |
| `MemoryService`     | RPM 기본 함수 — 더 상위 레벨의 호출이 맞지 않을 때만 사용 |
| `LogService`        | `Debug` / `Info` / `Warn` / `Error` |
| `EventsService`     | `Subscribe` / `Unsubscribe` / `On{Area,Frame,Attach,Detach}` |
| `OverlayService`    | `SetIncludeSleepingEntities` / `SetWantsOverlayInput` — 맵 피커 친화적 |
| `FlasksService`     | 생명/마나 플라스크 + 장신구 — 충전, `Usable`, `Active`, 사용당, 모드 수 |
| `PricesService`     | `LookupPrice` / `GetRates` / `GetStatus` — 호스트가 로드한 아이템 가격, 모든 플러그인이 공유 |
| `RuneshapeService`  | `Runeshapes` / `Rewards` — 해결된 Expedition2Encounter 장치 + 장치별 보상 |
| `AtlasService`      | `GetPanel` / `Nodes` / `Connections` / `Selection` / `GetLineSeed` / `Weights` — 엔드게임 아틀라스 패널의 라이브 데이터 |
| `SekhemaService`    | `GetPanel` / `GetFloor` / `Rooms` / `Content` / 방 플래그 읽기 — Trial of the Sekhemas 층 맵 데이터 |
| `GamepadService`    | `RequestOutput` / `Pulse` / `Cancel` / `GetState` — 게임이 읽는 컨트롤러의 버튼 누르기 (desktop 366+, §13) |
| `LanguageService`   | `UiLanguage` / `GameLanguage` / `GameString` / `GameDataRevision` — 프로그램과 게임의 언어 (desktop 371+, 아래) |

`ctx()`는 호스트가 `OnEnable`을 호출하는 순간부터 `OnDisable`이 반환될 때까지 유효합니다. 핫 리로드나 DLL 언로드 경계를 넘어 `ctx()`를 캐시하지 마세요.

### 프로그램 언어와 게임 언어 (`ctx()->Lang`)

POEFixer는 두 가지 언어로 동작하며(desktop 371+), 플러그인은 각 언어를 알맞은 곳에서 따릅니다:

- **프로그램 언어**(**구성 → 설정 → 언어**)는 POEFixer 메뉴의 언어입니다. 플러그인 자체의 텍스트(레이블, 툴팁, 메시지)는 이 언어를 따르며, `PluginI18n.h`가 이를 대신 처리합니다(다음 하위 섹션).
- **게임 언어**(같은 페이지의 **게임 언어**; 플레이어가 직접 고르지 않으면 게임에서 감지)는 Path of Exile 2 클라이언트가 실행되는 언어입니다. 표시하거나 매칭하는 게임 텍스트(아이템 이름, 모드 줄, UI 트리에서 읽은 텍스트)는 이 언어로 되어 있습니다. 프로그램 언어와 다를 수 있습니다: 플레이어가 POEFixer는 영어로, 게임은 러시아어로 실행할 수도 있습니다.

```cpp
const PluginSDK::GameLanguageInfo game = ctx()->Lang.GameLanguage();
// game.gameCode "ru", game.csdName "Russian"; English with game.known == false on an older host
std::string line = ctx()->Inventory.FormatStatLocalized(statKey, value, 0.0f, game.csdName.c_str());
std::string ok   = ctx()->Lang.GameString("OK");   // the game's own "OK" text, in the game language
```

| 호출 | 반환 |
|---|---|
| `UiLanguage(&revision)` | 프로그램 코드로 된 프로그램 언어: `en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW`. `revision`은 호스트가 언어를 로드할 때마다 바뀝니다. `PluginI18n.h`가 대신 읽습니다 |
| `GameLanguage()` | `GameLanguageInfo`: `gameCode`(게임 자체의 코드: `en`, `fr`, `de`, `pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko-KR`, `ja-JP`), `csdName`(`English`, `Russian`, `Simplified Chinese`, ...: `FormatStatLocalized`의 `language` 인수, §8), `revision`(게임 언어가 바뀔 때만 바뀜), `known` |
| `GameString(id, gameCode)` | `id`(`"OK"`, `"ItemPopupCorrupted"`, ...)에 대한 게임 자체의 UI 텍스트(ClientStrings)를 게임이 표시하는 그대로, `gameCode`의 언어로 반환합니다(`nullptr` = 현재 게임 언어); id나 언어를 알 수 없으면 `""` |
| `GameDataRevision(group)` | 호스트가 실행 중에 설치하고 업데이트하는 게임 데이터의 세대: `PSDK_GAMEDATA_GROUP_RADAR_ICONS`(`Resources/radar/icons.png`)와 `PSDK_GAMEDATA_GROUP_DAT_SCHEMA`(`Resources/dat-schema/schema.min.json`). 값이 바뀌면 파일을 다시 읽고 그 파일로 만든 것을 다시 구성하세요. `0`은 아직 데이터가 없음(처음 실행할 때는 플러그인이 시작된 뒤에 파일이 도착할 수 있으니 계속 확인하세요) 또는 알 수 없는 그룹을 뜻합니다 |
| `HostText(key)` | 프로그램 언어로 된 `plugin_kit_*` 키에 대한 호스트의 텍스트: `PluginUi.h`가 직접 그리는 레이블(다음 하위 섹션). 다른 키에는 `""` |
| `IsSupported()` | 호스트가 프로그램 및 게임 언어, 키트 텍스트, 게임 데이터 리비전에 응답함 |

규칙:

- **게임 텍스트를 영어 리터럴과 비교하지 마세요.** 러시아어 클라이언트는 러시아어 이름과 버튼을 표시합니다. 언어에 따라 변하지 않는 것으로 식별하세요: 엔티티와 아이템 경로, id, 컨트롤 이름(`GetControlName`, §9), 또는 현재 언어의 게임 자체 텍스트(`GameString`). 아이템 가격은 읽은 이름이 아니라 아이템의 정체성으로 조회하세요(`LookupPriceByItem`, §14).
- **오래된 호스트.** 이 호출들과 `LookupPriceByItem`(§14)은 `gamepad_get_status` 뒤에 `HostAbi`에 추가된 여섯 함수(desktop 371)를 사용합니다: `get_ui_language`, `get_game_language`, `get_host_text`, `get_game_data_revision`, `lookup_price_by_item`, `get_game_string`. 모든 SDK 호출은 호출하기 전에 호스트의 `size_bytes`가 해당 함수를 포함하는지와 포인터가 설정되어 있는지 확인하므로 오래된 호스트에서도 오류가 나지 않습니다: `UiLanguage`는 `"en"`을, `GameLanguage`는 `known == false`인 영어를, `GameString`과 `HostText`는 `""`를, `GameDataRevision`은 `0`을 반환합니다. 이런 호스트를 위해 영어 경로를 유지하세요. `min_host_version` 371은 필요하지 않습니다. 원시 ABI를 호출하는 코드도 같은 확인을 합니다: `size_bytes >= offsetof(HostAbi, <field>) + sizeof(<field>)`.
- **스레드.** 모든 호출은 스레드 안전합니다. 게임 언어에서 데이터를 파생한다면 `GameLanguage().revision`이 바뀔 때 다시 만드세요.

### 현지화 (`PluginI18n.h`)

플러그인 자체의 텍스트는 `PluginSDK.h`가 포함하는 `PluginI18n.h`를 통해 프로그램 언어를 따릅니다. 프로그램 언어마다 평면 JSON 파일 하나를 DLL 옆에 두고, 사용자에게 보이는 모든 텍스트를 `I18n::Tr`로 그리세요.

**파일.** `Plugins/<Name>/lang/`에는 프로그램 언어마다 파일이 하나씩, 모두 열 개 있습니다: `en.json`, `pt_BR.json`, `ru.json`, `th.json`, `de.json`, `fr.json`, `es.json`, `ja.json`, `ko.json`, `zh_TW.json`(번체 중국어). 각 파일은 값이 모두 문자열인 JSON 객체 하나이며, UTF-8(바이트 순서 표식은 허용)이고, 최대 1 MiB이며, 모든 파일의 키가 같아야 합니다:

```json
{
  "settings_show_monsters": "Show monsters",
  "status_found": "{count} items found"
}
```

키는 텍스트가 나타나는 위치에 따라 snake_case로 이름 짓습니다(`settings_show_monsters`). `lang/`을 릴리스 zip에 DLL 옆에 함께 넣으세요(`Plugins/<Name>/lang/*.json`, §28).

**내장 영어.** `en.json`은 DLL에 컴파일되어 들어가므로 영어는 파일에 의존하지 않습니다. `python tools/plugin_i18n/gen.py Plugins/<Name>`은 이를 `src/lang_en.generated.h`로 씁니다(플러그인에 `src/` 폴더가 없으면 프로젝트 옆의 `lang_en.generated.h`). 이 헤더는 `PluginSDK.h` 뒤에 한 `.cpp`에서 한 번만 포함하고, `en.json`이 바뀔 때마다 도구를 다시 실행하세요. 헤더에는 키 순으로 정렬된 선언 두 개가 들어 있습니다:

```cpp
inline constexpr PluginSDK::I18n::Entry kPluginLangEn[] = {
    { "settings_show_monsters", "Show monsters" },
    { "status_found", "{count} items found" },
};
inline const PluginSDK::I18n::EmbeddedEnglish g_pluginLangEn{ kPluginLangEn, std::size(kPluginLangEn) };
```

**텍스트 그리기.**

```cpp
using namespace PluginSDK;

ImGui::TextUnformatted(I18n::Tr("status_ready"));                         // a text
ImGui::Checkbox(I18n::TrId("settings_show_monsters"), &m_show);           // a label that is its ImGui id
const std::string count = std::to_string(n);
ImGui::TextUnformatted(I18n::TrF("status_found", { { "count", count } }).c_str());   // "{count} items found"
// The kit's Check takes its own id, so its label takes Tr:
PluginUi::Check(I18n::Tr("settings_show_monsters"), "showMonsters", &m_show, I18n::Tr("settings_show_monsters_tip"));
```

| 호출 | 반환 |
|---|---|
| `I18n::Tr(key)` | 프로그램 언어로 된 키의 텍스트: 그 언어의 파일, 없으면 내장 영어, 그것도 없으면 키 자체. 포인터는 언어를 전환한 뒤에도 DLL 수명 동안 유효합니다 |
| `I18n::TrF(key, { { "name", value }, ... })` | `{name}` 자리 표시자를 채운 `Tr(key)`를 `std::string`으로. 텍스트가 쓰지 않는 이름의 인수는 무시되고, 인수가 없는 자리 표시자는 `{name}`으로 남습니다 |
| `I18n::TrId(key)` | `"<text>###<key>"`: ImGui id가 언어에 따라 바뀌면 안 되는 위젯의 레이블 |
| `I18n::Language()` | `Tr`이 제공하는 언어: 프로그램 코드, 또는 플러그인에 프로그램 언어의 파일이 없으면 `"en"` |
| `I18n::Revision()` | 호스트가 프로그램 언어를 로드할 때마다 바뀌는 숫자: 바뀌면 `Tr`로 캐시한 것을 다시 만드세요 |

규칙(아래의 번역 게이트가 파일을 검사합니다):

- **바뀌지 않는 id.** 레이블이 곧 ImGui id인 모든 위젯은 `TrId`를 사용합니다: `Checkbox`, `Button`, `TreeNode`, `BeginTabItem`, `Selectable`, `CollapsingHeader`, `MenuItem`, `Combo`. id는 모든 언어에서 키 그대로이므로 열림/닫힘 상태, 선택된 탭, 저장된 레이아웃이 언어를 바꿔도 유지됩니다. 별도의 id를 받는 키트 헬퍼(`Check(label, id, ...)`, `Combo(id, value, items)`, `Disclosure(label, id)`)는 텍스트에 `Tr`을 사용합니다.
- **printf 형식 금지.** 텍스트는 절대 형식 문자열이 아닙니다: 값에 `%d`나 `%s`를 쓰지 말고, 텍스트는 `Text`가 아니라 `TextUnformatted`에 전달하세요. 숫자는 코드에서 서식을 맞춘 뒤 이름 있는 자리 표시자(`{count}`)로 `TrF`에 전달하세요. 번역에서 자리 표시자의 위치는 옮길 수 있지만 이름은 같아야 합니다. 값에 `###`도 넣지 마세요: `TrId`가 id를 붙입니다.
- **`static`에서 번역하지 마세요.** `Tr`로 초기화한 `static`은 처음의 언어를 영구히 유지합니다. 그리는 곳에서 `Tr`을 호출하거나, 캐시한 레이블 배열(콤보 항목, 열 머리글)을 `I18n::Revision()`이 바뀔 때 다시 만드세요.
- **리터럴 키.** `Tr("settings_show_monsters")`처럼 쓰고, 실행 중에 만든 키는 절대 쓰지 마세요: 게이트가 소스에서 모든 `Tr`, `TrF`, `TrId` 키를 찾아 `en.json`에 있을 것을 요구합니다.
- **더 긴 텍스트.** 번역은 영어보다 길어지는 경우가 많습니다. 고정 너비가 아니라 측정된 너비(`LabelColumn`, §27)로 배치하고, 독일어처럼 긴 언어에서 탭을 확인하세요.
- **영어로 유지되는 것:** 로그 줄(`ctx()->Log`), 파일 이름, 설정 키, id. 게임 이름(아이템, 지역, 모드)은 번역할 대상이 아닙니다: 게임 자체의 텍스트를 표시하세요(이전 하위 섹션).

**번역 게이트.** `python tools/plugin_i18n/gen.py --gate Plugins/<Name>`은 문제마다 한 줄씩 보고하며 다음의 경우 실패합니다: `lang/<code>.json`이 없는 프로그램 언어, `lang/`에 있는 불필요한 파일, SDK가 거부할 파일, 어떤 언어에서 빠졌거나 더 많은 키, 영어와 다른 `{name}` 집합, 값의 printf 변환이나 `###`, 소스의 `Tr` / `TrF` / `TrId` 키 중 `en.json`에 없는 것. `--check`는 더 이상 `en.json`과 일치하지 않는 내장 영어 헤더를 보고합니다. 공식 플러그인은 둘 다 통과해야만 게시됩니다.

**언어가 플러그인에 전달되는 방법.** SDK는 호스트가 ImGui 컨텍스트를 바인딩할 때마다(`DrawUI`와 `DrawSettings` 전) 그리고 위 호출들에서 최대 250 ms마다 호스트에 프로그램 언어를 물어보므로, `Tr`은 여러분의 코드 없이도 언어 전환을 따릅니다. 어떤 언어의 파일은 플러그인이 그 언어를 처음 만났을 때 한 번 읽으며, 읽은 모든 테이블은 DLL 수명 동안 로드된 채로 유지됩니다(최대 열 개). SDK가 거부한 파일(문자열로 이루어진 평면 객체 하나가 아니거나 1 MiB보다 큰 것)은 POEFixer 로그에 한 번 기록되고, 그 언어에서는 플러그인이 영어로 유지됩니다. 어떤 언어에 빠진 키는 영어 텍스트로 표시됩니다. 모든 호출은 어느 스레드에서나 동작합니다.

**오래된 호스트.** 371보다 오래되어 자신의 언어를 알려 줄 수 없는 호스트에서는 `Tr`이 영어를 반환하고 `Revision()`은 `0`으로 유지됩니다. 같은 DLL이 거기서 영어로 실행됩니다: 현지화에는 더 높은 `min_host_version`이 필요하지 않습니다.

**키트 텍스트.** `PluginUi.h`는 몇 가지 레이블을 직접 그립니다: **Diagnostics**, `ConfirmPopup`의 기본 **Yes** / **Cancel**, 단축키 버튼의 "Press a key..." 안내, **Clear**와 그 툴팁, 그리고 `KeyName`의 마우스 버튼, 수정 키, **None**, "Key {code}". 이것들은 호스트에서 프로그램 언어로 제공되며(`ctx()->Lang.HostText`), 오래된 호스트에서는 영어입니다. 키보드 키 이름은 영어로 유지됩니다. 키트에 전달하는 텍스트만 번역하세요.

**실제 예제.** [`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)은 이런 방식으로 현지화되어 있습니다: `lang/` 폴더에 열 개 언어가 모두 들어 있고, 탭의 모든 텍스트가 `Tr`, `TrF`, `TrId`를 거칩니다.

---

## 6. 게임 상태 읽기

`ctx()->Game.GetSnapshot()`은 값 타입의 `Snapshot`을 반환합니다 — 현재 프레임의 완전한 불변 뷰입니다. `GetSnapshot()`은 반환 전에 `abi->entities.enumerate`를 순회하여 `snap.Entities`를 채우므로, 비용은 근처 엔티티 수에 비례합니다. 프레임당 한 번 호출하고 재사용하세요.

한 종류의 엔티티만 필요하면 `EntityType` 필터를 전달하세요.

```cpp
auto monsters = ctx()->Game.GetSnapshot(PluginSDK::EntityType::Monster);
```

`monsters.Entities`에는 몬스터만 포함되며, `Player`, 지역 데이터, 지도와 생명력 등의 상태 정보는 계속 채워집니다. SDK는 여전히 호스트의 ABI 항목을 순회하지만 다른 종류는 변환 전에 건너뛰므로 해당 문자열의 메모리 할당과 복사를 줄일 수 있습니다. 인수 없이 `GetSnapshot()`을 호출하면 모든 엔티티가 유지됩니다. 필터를 사용하려면 업데이트된 SDK로 플러그인을 다시 빌드하세요. 기존의 호환 가능한 v6 호스트는 업데이트할 필요가 없으며 ABI 레이아웃과 버전도 그대로입니다.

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

스냅샷이 직접 담고 있는 것(추가 서비스 호출이 필요 없음):
- 상태 + 플래그: `State`, `IsAttached`, `IsWindowValid`, `GameWindowForeground`, `IsTown`, `IsHideout`, `IsPaused`, `IsSkillTreeVisible`.
- 영역: `CurrentAreaName`, `CurrentAreaHash`, `CurrentAreaLevel`, `AreaChangeCounter`.
- 월드: `Player` (전체 `Entity`), `Entities` (전체 `std::vector<Entity>`), `Vitals`, `LargeMap`, `MiniMap`, `WorldToScreenMatrix[16]`.
- 윈도우: `ScreenWidth`, `ScreenHeight`, `ProcessId`, `GameWindow`, `LastUpdateTime`, `WorldToGridConvertor`.

스냅샷에 **없는** 것 — 서비스를 통해 가져오세요: 인벤토리 내용물(`InventoryService`), 버프(`ComponentsService::EnumerateBuffs`), 아이템별 모드 목록(`InventoryService::ReadItemMods`), UI 패널(`UiService`).

전체 스냅샷이 필요하지 않을 때의 가벼운 헬퍼들:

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

`IsForeground()`는 POEFixer 오버레이 자체가 포커스를 가진 동안에도 true입니다. 게임에 입력을 보내는 플러그인은 `GetForegroundWindow() == ctx()->Game.GetGameWindow()`도 함께 요구해야 합니다. 게임의 ESC 메뉴는 `snap.IsPaused` / `GameState::Escape`입니다.

`GetHiveblood`는 Genesis 트리(Hiveblood) 리소스 카운터를 읽습니다 — `GameService`를 통해 라우팅되는 host-tail 읽기입니다(`GetGold` / `GetAreaId`와 같은 계열):

```cpp
int32_t hiveblood = 0;
if (ctx()->Game.GetHiveblood(hiveblood)) {
    // in a Genesis map: hiveblood holds the current resource count
}
// Returns false (leaving the out param untouched) when not in game, the chain
// is broken, or the host predates the tail function — always gate on the return.
```

### 지역 모드 (`GetAreaMods`)

`GetAreaMods()`는 현재 맵의 지역 정보 패널 줄을 패널 순서대로 반환합니다. 맵 밖에서는 비어 있습니다. 모드는 `statId`(Stats.dat Id)로 매칭하세요: 이 문자열은 패치가 바뀌어도 그대로 유지되지만, `statRowIndex`(게임의 런타임 스탯 키, Stats.dat 행 + 1, `EnumerateSkillStats`와 같은 번호 체계)는 게임 패치가 Stats.dat에 행을 삽입할 때마다 바뀝니다.

```cpp
for (const auto& mod : ctx()->Game.GetAreaMods()) {
    // mod.text   "27% increased Rarity of Items found in this Area"
    // mod.statId "map_item_drop_rarity_+%"  (empty on an older host)
    // mod.value  27 (raw final value)
    if (mod.statId == "map_item_drop_rarity_+%") { /* ... */ }
}
```

설명이 두 줄인 모드는 같은 `statId`를 가진 두 개의 항목으로 전달됩니다. 텍스트와 Id는 호스트의 맵 모드 테이블의 같은 행에서 가져오므로 항상 일치합니다. Stats.dat에 행을 삽입하는 게임 패치 이후에는, 호스트가 그 패치에 맞게 업데이트되면 둘 다 올바른 값이 됩니다.

### 호스트 자동화 잠금 (`IsHostAutomationActive`)

`IsHostAutomationActive()`는 호스트 자동화가 게임 입력을 제어하는 동안 `true`입니다: 제작 자동화, 메모리 모드 거래와 Manual Buy, Auto-Stash 과정(이동, 보관, 보충), 거래 복구, 로비 자동 로그인이 여기에 해당합니다. 자체 입력(클릭, 키)을 보내는 플러그인은 이 값이 `true`인 동안 아무것도 하지 말고 기다려야 합니다. 제작 중에는 호스트가 플러그인 인벤토리 스캔(`Inventory.Scan`)도 건너뜁니다. desktop 365보다 오래된 호스트에서는 `HasHostAutomationFlag()`가 `false`이며, 이때 `IsHostAutomationActive()`는 항상 `false`를 반환합니다.

```cpp
if (ctx()->Game.IsHostAutomationActive()) return;   // let the host finish first
```

### 보관함 오브젝트 (`EnumerateStashObjects`)

보관함과 길드 보관함 오브젝트는 `Snapshot.Entities`에서 자주 빠져 있습니다: 게임이 그중 다수를 유효하지 않은 것으로 표시하고, 엔티티 목록은 그것들을 제외하기 때문입니다. 호스트는 자체 보관함 이동을 위해 별도의 보관함 오브젝트 목록을 유지하며, 플러그인 중 하나라도 `ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects)`(§13)로 요청하는 동안 이를 플러그인에 제공합니다:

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

오브젝트는 rank 2가 먼저 오므로, 도메인의 첫 번째 오브젝트가 곧 호스트 자체 보관함 이동이 선택할 오브젝트입니다. `std::nullopt`는 "사용할 수 없음"을 뜻합니다: 아무도 목록을 요청하지 않았거나, 호스트가 아직 목록을 만들지 않았거나(요청 후 첫 호스트 틱, 로딩 중, 게임 밖), 호스트가 desktop 365보다 오래된 경우입니다(`HasStashObjects()`가 false). 빈 벡터는 실제 응답입니다: 이 지역에는 보관함 오브젝트가 없습니다. 위치를 알 수 없는 오브젝트는 제외됩니다.

### 보관함 탭 (`EnumerateStashTabs`)

`EnumerateStashTabs(domain)`는 도메인(`StashDomain::Own` 또는 `StashDomain::Guild`)의 **열려 있는** 보관함 패널의 탭을 탭 목록 순서대로, 사용자가 지정한 탭 이름과 클라이언트 픽셀 단위의 클릭 사각형(`ComputeScreenRect`가 사용하는 좌표)과 함께 나열합니다:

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

- `Status`: `>= 0`이면 패널이 열려 있음(탭 개수); `-1`이면 해당 패널이 열려 있지 않음(또는 게임 밖); `-2`이면 도메인이 지원되지 않음(desktop 365보다 오래된 호스트에서도 마찬가지이며, 이때 `Supported`는 false).
- `OnScreen`은 사각형이 표시되어 있고 그 중심이 화면 안에 있다는 뜻입니다. 탭 목록은 호스트가 읽을 수 있으면 패널의 탭 드롭다운에서, 그렇지 않으면 버튼 스트립에서 가져옵니다. 목록 항목이 숨겨진 탭(접힌 목록)은 보이는 스트립 버튼이 있으면 그 사각형을 사용합니다(스트립 가장자리 밖으로 스크롤된 버튼은 보이지 않는 것으로 봅니다). 아무도 볼 수 없는 탭은 호스트가 계산한 사각형과 함께 `OnScreen == false`를 보고합니다.
- `Toggle`은 접힌 탭 목록을 여는 컨트롤입니다. `Toggle.OnScreen`은 목록이 접혀 있고 그 컨트롤이 표시되는 동안에만 true입니다(desktop 365~383은 식별하지 않음). `IsActive`는 표시된 탭의 내용과 탭 막대의 선택된 버튼에서 정해지며, 호스트가 알 수 없거나 둘이 일치하지 않으면 모든 탭이 -1입니다.
- 내 보관함과 길드 보관함은 어느 쪽의 탭 그리드가 실체화되어 있는지(플레이어 인벤토리인지 여부)로 구분하며, 현지화된 헤더로는 절대 구분하지 않습니다.

---

## 7. 컴포넌트 읽기

엔티티는 `entity.Components`를 통해 컴포넌트를 노출합니다 — `uintptr_t` 주소들로 이루어진 `ComponentAddresses` 구조체입니다. 각 주소를 해당하는 `ComponentsService::Read*`에 전달하여 값 타입 스냅샷을 얻습니다.

```cpp
for (const auto& e : snap.Entities) {
    if (!e.Components.HasLife()) continue;
    PluginSDK::Life life = ctx()->Components.ReadLife(e.Components.Life);
    if (life.Valid && life.Health.Current > 0) {
        ctx()->Log.Info("alive monster");
    }
}
```

**21개의 컴포넌트 리더**가 있습니다: `ReadLife`, `ReadRender`, `ReadPositioned`, `ReadTargetable`, `ReadChest`, `ReadShrine`, `ReadStack`, `ReadCharges`, `ReadPlayer`, `ReadAnimated`, `ReadTransitionable`, `ReadTriggerableBlockage`, `ReadMinimapIcon`, `ReadStateMachine`, `ReadBase`, `ReadMods`, `ReadStats`, `ReadBuffs`, `ReadActor`, `ReadNpc`, `ReadDiesAfterTime`.

`ComponentAddresses` 자체는 24개의 슬롯을 가집니다: 위의 21개에 세 개의 마커(`Buffs`, `WorldItem`, `AreaTransition`)와 `OMP`(호스트 내부용)가 더해진 것입니다. `Buffs`는 존재 여부 마커입니다 — 실제 버프 목록은 `EnumerateBuffs`에서 가져옵니다. `WorldItem` / `AreaTransition`은 실제 컴포넌트가 아니라 엔티티 유형 마커입니다. 모든 슬롯에는 `ComponentAddresses` 상의 일치하는 `HasX()` 술어가 있습니다.

가변 크기 데이터를 가지는 컴포넌트용 컬렉션 스타일 리더:

```cpp
auto buffs  = ctx()->Components.EnumerateBuffs(e.Components.Buffs);            // std::vector<Buff>
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);     // std::vector<ActiveSkill>
auto stats  = ctx()->Components.EnumerateStats(e.Components.Stats);            // std::vector<StatEntry>
auto mods   = ctx()->Components.EnumerateItemMods(e.Components.Mods);          // std::vector<Mod>
auto mmods  = ctx()->Components.EnumerateMonsterMods(e.Components.OMP);        // std::vector<MonsterMod>
```

편의용 헬퍼(원샷 — 내부적으로 `Read*`를 호출합니다):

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

**스폰 시 몬스터 모드 감지** — `EnumerateMonsterMods`는 몬스터에 굴려진 모드를 `ObjectMagicProperties` 컴포넌트(`Components.OMP`)에서 직접 읽으므로, 관련 버프(예: `abyss_lightless_well_immune_XX`)가 적용되기 *전에*, 몬스터가 나타나는 즉시 식별할 수 있습니다. 반환되는 각 `MonsterMod`는 `Id` / `Name` / `Metadata`(Mods.dat의 열)와 `Hash16` / `Hash32`를 제공합니다:

```cpp
bool HasAmanamuMod(const PluginSDK::Entity& e) {
    if (!e.Components.HasOMP()) return false;
    for (const auto& mod : ctx()->Components.EnumerateMonsterMods(e.Components.OMP)) {
        if (mod.Id == "MonsterAbyssLightlessFaction1") return true;   // 가장 안정적인 키
        if (mod.Hash32 == 0xBFDA2A36) return true;
        if (mod.Metadata == "Metadata/Monsters/MonsterMods/LeagueAbyss/LightlessWells") return true;
    }
    return false;
}
```

반환되는 모든 구조체에 `Valid` 플래그가 있어 예외 없이 "컴포넌트 주소가 0이었거나 / 읽기 실패" 상황을 처리할 수 있습니다. 이미 상위 구조체(`Life`, `Mods`, …)를 가지고 있다면 헬퍼를 다시 호출하지 말고 그 필드에 직접 접근하세요 — 헬퍼는 매번 컴포넌트를 다시 읽습니다.

**지면 효과 구분** — 많은 지면 효과는 단일 엔티티 경로 `Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect`를 공유하므로, 경로만으로는 감전된 땅과 불타는 땅을 구분할 수 없습니다. `ReadGroundEffect`는 엔티티의 `GroundEffect` 컴포넌트와 `groundeffects.datc64` 행을 해결합니다. **엔티티 주소**를 전달하세요(`GroundEffect` 컴포넌트는 `Components`에 없으므로, 호스트가 대신 해결해줍니다 — `ReadPathfinding`과 동일한 규칙), 그런 다음 패치에 영향받지 않는 안정적인 키인 `TypeId`로 매칭하세요:

```cpp
for (const auto& e : snap.Entities) {
    if (e.Path != L"Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect") continue;
    PluginSDK::GroundEffect ge = ctx()->Components.ReadGroundEffect(e.Address);
    if (!ge.Valid) continue;
    // ge.TypeId -> "ShockedGround" / "IgnitedGround" / "CausticCloud" / "ChilledGround" / ...
    // ge.Radius -> 월드 단위; (e.WorldX, e.WorldY, e.WorldZ)에 이 반경으로 원을 그립니다
    if (ge.TypeId == "ShockedGround") {
        // 설정에 따라 강조 표시 (ge.TypeId로 색상/알파 지정)
    }
}
```

`GroundEffect` 구조체:

| 필드 | 의미 |
|---|---|
| `Valid` | 엔티티에 `GroundEffect` 컴포넌트가 없거나 읽기에 실패하면 `false` |
| `TypeId` | `groundeffecttypes` Id — 매칭할 안정적인 키 (예: `ShockedGround`) |
| `Radius` | 월드 단위 효과 반경; 변형이 미설정이면 `0` |
| `EndEffect` | 종료 동작: `fadeout` / `close` / `end` |
| `BuffVisual1` | `buffvisuals` Id (예: `ground_fire_burn_white`); 미설정이면 빈 값 |
| `BuffVisual2` | `buffdefinitions` Name (예: `ground_tar_gold`); 미설정이면 빈 값 |
| `AoFile` | 첫 번째 `.ao`/`.aoc` 비주얼 경로; 없으면 빈 값 |
| `GroundEffectsRowAddr` / `GroundEffectTypesRowAddr` | 원시 dat-행 포인터 (세션 안정적), 고급 크로스-레퍼런스용 |

효과의 월드 위치는 엔티티 자체(`Entity.WorldX/Y/Z` 또는 `Render`/`Positioned` 컴포넌트)에서 가져오므로 구조체에 중복되지 않습니다. `ReadGroundEffect`는 호출할 때마다 다시 읽으므로, 스캔 간격마다 결과를 캐시하세요. 이 API가 도입되기 전에 빌드된 호스트에서는 유효하지 않은 `GroundEffect`를 반환합니다(SDK v6 추가 전용 테일에 있으며 null 체크됨).

### ActiveSkill 필드

`EnumerateActiveSkills(actorAddr)`는 엔티티의 `Actor`에 부여되거나 소켓된 스킬마다 하나의 `ActiveSkill`을 반환합니다. `Name` 외에도, 이 구조체는 쿨다운 상태와 디코딩된 젬-소켓 디스크립터를 담고 있습니다:

| 필드 | 의미 |
|---|---|
| `Name` | 스킬 내부 이름 |
| `CurrentSize` / `TotalUses` / `UseStage` | 스테이지 / 사용 카운터 (원시 값) |
| `CastType` | 원시 시전 타입 id |
| `TotalCooldownMs` | 전체 쿨다운 지속시간, 밀리초 |
| `CanBeUsed` | 호스트의 "지금 사용 가능" 플래그 |
| `MaxUses` | 스킬이 보유한 쿨다운 충전 수 (`0` = 쿨다운에 묶이지 않음) |
| `TotalActiveCooldowns` | 현재 쿨다운 중인 충전 수. `MaxUses > 0`일 때 **남은 사용 횟수 = `MaxUses - TotalActiveCooldowns`**. |
| `GrantedEffectsPerLevelAddr`, `ActiveSkillsDatAddr`, `GrantedEffectStatSetsPerLevelAddr`, `SkillDetailsAddr` | 원시 DAT-행 주소 — 더 깊은 스킬 데이터를 위해 `ctx()->Memory.Read*`에 전달하세요. |
| `EquipmentInfoPacked` | 원시 패킹된 젬/소켓 워드 (아래 `Equipment`로 디코딩됨). |

패킹된 워드는 `skill.Equipment`로 미리 디코딩되어 제공됩니다:

| `Equipment` 필드 | 의미 |
|---|---|
| `GemNameHash` | 상위 16비트 — 젬 식별 해시 |
| `InventorySlot` | 젬이 위치한 1-기반 장비 슬롯 |
| `LinkIndex` | 아이템 내 링크-그룹 인덱스 |
| `SocketIndex` | 링크 그룹 내 소켓 인덱스 |
| `UnknownFlag` / `CanBeOnPlayerItem` | 잔여 플래그 (비트 레이아웃은 `PluginSDK.h` 참고) |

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

### 스킬별 평가된 스탯 & DPS (`EnumerateSkillStats`)

`EnumerateSkillStats(skillDetailsAddr)`는 하나의 스킬에 대해 게임 자체가 평가한 스탯 컨테이너를 노출합니다 — 게임 내 스킬 패널이 보여주는 DPS 계열도 포함됩니다. **동일 프레임**의 `EnumerateActiveSkills` 결과에서 얻은 `ActiveSkill::SkillDetailsAddr`를 전달하세요 (스킬 주소는 프레임/지역 전환 사이에 오래된 값이 됩니다 — 오래된 주소는 안전하게 빈 벡터를 반환하며, 이 API 이전에 빌드된 호스트 역시 마찬가지입니다).

반환되는 각 `SkillStatEntry`는 `{SetIndex, StatId, Value}`입니다:

- **`SetIndex 0`은 스킬의 현재 컨텍스트 스탯 세트입니다** — 모든 스킬에 존재하며, 지속적이고(패널을 닫아도 유지됨), 스킬 패널 DPS 라인의 정확한 소스입니다.
- 이후의 세트들은 스킬의 파트별 스탯 세트입니다 — 소환/커맨드 스킬의 경우 미니언 측 스탯이 여기에 있습니다.
- `StatId`는 **Stats.dat 행 인덱스 + 1**입니다 (엔진의 런타임 스탯 키; `0`은 게임의 "스탯 없음" 센티널입니다). 이름은 `Stats.dat`를 덤프하여 확인하세요.
- `Value`는 원시 `int32`입니다. 많은 DPS 계열 스탯은 ×100 고정소수점입니다.

유용한 런타임 id:

| StatId (PoE2 1.0.1) | 스탯 (Stats.dat 행 + 1) | 스케일링 |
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

알아두어야 할 주의사항:

- **DPS 계열은 가상(virtual)입니다.** 엔진은 콜백을 통해 이 스탯들을 계산하며(`DPS = rate/100 × avg damage`), 표시했던 컨텍스트에 대해서만 결과를 저장합니다. 현재 컨텍스트 세트는 게임 자체가 마지막으로 평가한 값을 담고 있습니다. 대체 컨텍스트(주입 툴팁 탭, 무기 교체 미리보기)는 호버 시 일시적으로만 평가되며 지속적으로 읽을 수 없습니다. 따라서 동적 피해 버프를 가진 몬스터에서는 값이 실시간 툴팁보다 몇 퍼센트 뒤처질 수 있습니다 — 게임 자체의 스킬 목록과 툴팁도 서로 동일하게 어긋납니다.
- **미니언 DPS는 미니언에 있습니다.** 소환 스킬 자체의 세트는 소환수만 설명합니다. 툴팁의 "기본 공격" 수치는 미니언 엔티티의 Actor에서 나옵니다 — 엔티티를 열거해 우호적인 몬스터를 찾은 다음, 그 공격 스킬에 대해 `EnumerateActiveSkills(minion.Components.Actor)` → `EnumerateSkillStats(...)`를 사용하세요.
- `EnumerateActiveSkills`는 **스킬 이름당 두 개의 항목**을 반환합니다 (다른 평가 컨텍스트, 예: 무기 세트) — 특정 스탯을 찾고 있다면 둘 다 조회하세요.

### 엔티티 필드

모든 `Entity`(`snap.Player`와 `snap.Entities`의 멤버 포함)는 동일한 필드 집합을 가집니다.

| 그룹 | 필드 |
|---|---|
| 식별 | `Id`, `Address`, `EntityDetailsAddress`, `RenderComponentAddress`, `IsValid` |
| 분류 | `EntityType`, `EntitySubtype`, `EntityState`, `Rarity`, `Reaction`, `Zone` (`NearbyZone`: InnerCircle≈60 / OuterCircle≈120 / Far) |
| 위치 | `GridPositionX`, `GridPositionY`, `TerrainHeight`, `WorldX/Y/Z`, `ModelBoundsZ` |
| 빠른 생명력 수치 | `CurrentHP`, `MaxHP`, `CurrentES`, `MaxES` (합계만 필요한 경우 `ReadLife`를 피할 수 있음) |
| 문자열 | `Path` (`std::wstring`, `Metadata/...`), `PlayerName` (`std::wstring`), `TgtPath` (`std::string`, 예약됨, 항상 비어 있음) |
| 상태 | `IsSleeping`, `IsChestOpened` |
| 컴포넌트 | `Components` (`ComponentAddresses` sub-struct) |

### 특정 엔티티 감시

매 프레임 전체 엔티티 목록을 스캔하지 않고 여러 프레임에 걸쳐 한 엔티티(예: 플레이어가 여는 상자)를 추적하려면 ID로 요청하세요. `GetWatchedComponents(id)`는 watch 여부와 관계없이 호스트의 현재 목록에 있는 모든 엔티티에 대해 답하고, 목록에 없으면 `std::nullopt`를 반환합니다. 목록에서 사라진 엔티티를 계속 읽을 수 있게 해 주는 것은 없으므로 매 프레임 다시 요청하고 주소를 보관하지 마세요. `Watch(id)`는 아무것도 고정하지 않습니다. ID에 표시만 해 두며, 이후 `IsWatched(id)`가 호스트가 그 엔티티를 활성 상태(awake)로 본 적이 있는지 알려 줍니다. 이 답은 엔티티가 사라진 뒤에도 `Unwatch(id)`를 호출하거나 게임이 분리될 때까지 `true`로 남고, 표시는 모든 플러그인이 공유합니다.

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

`FindById(id)`는 원샷 조회를 위해 `std::optional<Entity>`를 반환하며, `GetPlayer()`는 항상 로컬 플레이어를 반환합니다.

### 바닥 아이템 (WorldItem 컨테이너)

바닥에 떨어진 아이템은 `snap.Entities`에 `Metadata/MiscellaneousObjects/WorldItem` 경로의 `EntityType::Item` 엔티티로 나타납니다. 이들은 **컨테이너 엔티티**입니다 — `Mods` / `Base` / `Stack` / `Sockets`을 직접 가지고 있지 않습니다. 실제 아이템 엔티티는 한 단계의 간접 참조 뒤에 있습니다.

내부 아이템 엔티티를 일반 `Entity` 스냅샷으로 얻으려면 `Entities.GetWorldItemInner`를 사용하세요:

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

`GetWorldItemInner`는 실제 WorldItem 컨테이너에서만 성공합니다 — 인벤토리 아이템 주소로 호출하면 `std::nullopt`를 반환합니다. 인벤토리 아이템과 동일한 데이터 형태를 원한다면(수동으로 컴포넌트를 탐색하지 않고), 다음 섹션의 `Inventory.ReadItem*` 계열이 WorldItem 컨테이너를 투명하게 자동 해결합니다.

---

## 8. 인벤토리

`ctx()->Inventory.Scan(inventoryId)`는 호스트 측 재스캔을 트리거합니다. 모든 인벤토리를 스캔하려면 `-1`을 사용하세요.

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

각 `Inventory`는 또한 인벤토리가 화면에 그려지는 위치를 설명하는 `Grid` 구조체를 노출합니다.

```cpp
if (inv.Grid.Valid) {
    float originX = inv.Grid.GridScreenX;
    float originY = inv.Grid.GridScreenY;
    float cell    = inv.Grid.CellSize;
    // Slot (x, y) screen-space top-left = (originX + x*cell, originY + y*cell)
}
```

id로 단일 인벤토리를 가져오려면(이미 채워진 `Items`와 함께 동일한 구조체를 반환):

```cpp
PluginSDK::Inventory backpack = ctx()->Inventory.Get(/*inventoryId=*/1);   // 1 = MainInventory1, the 12x5 backpack
```

또는 래핑 구조체 없이 아이템 벡터만 원한다면:

```cpp
std::vector<PluginSDK::InventoryItem> items = ctx()->Inventory.GetItems(1);
```

자주 쓰는 id: `1` 가방(`MainInventory1`, 12x5), `12` 플라스크 벨트, `13` 커서에 들린 아이템(`Cursor1`), `10001` 열려 있는 의식 상점("Favours" 창, `"RitualShop"`), `10002` 열려 있는 길드 보관함 탭(아래 참조), `10003` 열려 있는 NPC 상점 탭(아래 참조; id로만 조회되며 `GetAll()`에는 절대 나오지 않음), `10004` 열려 있는 상자의 아이템 창(아래 참조; id로만 조회되며 `GetAll()`에는 절대 나오지 않음), `10100`~`10163` 플레이어 자신의 상인 상점 탭(아래 참조; id로만 조회되며 `GetAll()`에는 절대 나오지 않음). 내 보관함 탭은 해당 패널이 보이는 동안 추가 id로 나타납니다. 목록은 `Scan` 이후에만 갱신됩니다: 한두 프레임(≥ 60 ms) 뒤에 읽고, 호스트의 제작 자동화가 실행되는 동안(이때 `ctx()->Game.IsHostAutomationActive()`가 `true`가 됩니다, §6)에는 플러그인 스캔을 건너뛴다는 점을 염두에 두세요.

`PluginAbi.h`는 예약 id에 이름을 붙여 둡니다: `PSDK_INVENTORY_ID_RITUAL_SHOP`(`10001`), `PSDK_INVENTORY_ID_GUILD_STASH`(`10002`), `PSDK_INVENTORY_ID_NPC_SHOP`(`10003`), 그리고 `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST`(`10100`)와 `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT`(`64`)입니다. 숫자 대신 이름을 사용하세요. 아이템 컨테이너 `10004`(아래 참조)는 아직 `PluginAbi.h`에 이름이 없으므로 숫자를 사용하세요.

### 길드 보관함 — 예약 id `10002`

현재 열려 있는 **길드 보관함 탭**은 예약 id `PSDK_INVENTORY_ID_GUILD_STASH`(`10002`)로 합성된 별도의 인벤토리로 게시되며, `GetName()`은 `"GuildStash1"`을 반환합니다. 길드 탭은 게임 자체의 플레이어 인벤토리 목록에 존재하지 않으므로 이것이 길드 탭에 접근하는 유일한 방법이며, 입금하거나 출금하기 전에 길드 보관함과 플레이어의 내 보관함 탭을 구별하는 방법이기도 합니다.

```cpp
for (const auto& inv : ctx()->Inventory.GetAll()) {
    if (PluginSDK::IsGuildStashInventory(inv)) {
        // The OPEN guild tab: full grid + items, same layout as any other inventory.
    }
}
```

계약 세부 사항:

- **하나의 id가 길드 보관함 전체를 포괄합니다.** 게임은 *선택된* 길드 탭만 실체화하므로, 탭을 전환하면 id `10002`가 새 탭의 그리드와 아이템으로 다시 게시되고, 패널을 닫으면 `GetAll()`/`Get()`에서 완전히 사라집니다.
- 그리드 배치, 아이템별 화면 사각형(통화/결계석 같은 길드 특수 탭 포함), 그리고 모든 아이템별 헬퍼는 내 보관함 탭과 똑같이 작동합니다.
- 이는 데이터 수준의 계약입니다(ABI 변경 없음, SDK는 v6 유지). 길드 게시 기능이 없는 이전 호스트에서는 이 id가 나타나지 않을 뿐입니다. 숫자를 직접 코드에 넣기보다 `PluginSDK::IsGuildStashInventoryId(id)` / `"GuildStash"` 이름 접두사를 사용하세요.

### NPC 상점 — 예약 id `10003` (desktop 392+)

NPC 상점, 즉 게임의 **"Buy or Sell"** 창(마을 상인, 도박 상인, 플레이어 상인의 상점)에서 열려 있는 탭은 예약 id `10003`으로 합성된 별도의 인벤토리로 게시되며, `GetName()`은 `"NpcShop"`을 반환합니다. 상점의 판매 물품은 게임의 플레이어 인벤토리 목록에 없으므로, 이것이 아이템에 호버하지 않고 판매 물품을 읽는 방법입니다: 모든 아이템에 `Address`와 화면상의 사각형이 함께 제공됩니다.

```cpp
constexpr int kNpcShopInventoryId = PSDK_INVENTORY_ID_NPC_SHOP;   // 10003

// 상점이 필요한 동안에는 매 프레임이 아니라 수백 ms마다 다시 요청하세요: 스캔할 때마다
// 게임의 UI를 훑고, desktop 426 이전 호스트에서는 요청 하나가 다른 플러그인의 대기 중인 요청을 대체합니다.
if (now - lastShopScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kNpcShopInventoryId);   // 비동기: 읽은 결과는 한두 프레임 뒤에 도착합니다
    lastShopScan = now;
}
PluginSDK::InventorySnapshot shop = ctx()->Inventory.ReadSnapshot(kNpcShopInventoryId);
if (shop.Ready && shop.Value.Grid.Valid) {
    for (const auto& item : shop.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: 화면상의 아이템 사각형
        // item.SlotX / SlotY / Width / Height: 탭 그리드에서 아이템이 차지하는 칸
        // ctx()->Inventory.ReadItemMods(item.Address): 아이템의 모드(캐시하세요, 아래 참조)
    }
}
```

계약 세부 사항:

- **id로만, 요청할 때만 읽힙니다.** `Get(10003)`, `GetItems(10003)`, `ReadSnapshot(10003)`은 이 id에 응답하지만, `GetAll()`은 이를 절대 나열하지 않습니다(`GetAll()`을 순회하는 플러그인은 플레이어 인벤토리가 아닌 그리드를 모두 열린 보관함으로 간주하는데, 상인의 판매 물품을 Ctrl+클릭하면 그 물품을 구매하게 됩니다). 호스트는 플러그인이 `Scan(10003)`을 호출할 때, 마지막 `Scan(10003)` 이후 5초 동안은 모든 전체 스캔(호스트 자신의 스캔과 다른 플러그인의 스캔) 때, 그리고 그 시간 동안 `10003`이 이미 게시되어 있으면 다른 인벤토리의 스캔 때에도 상점을 읽습니다. 5초 동안 아무도 요청하지 않으면 다음 전체 스캔이 이를 제거합니다. 따라서 그리는 동안에는 `Scan(10003)`을 계속 호출하세요(250–1000 ms마다).
- **열려 있는 탭만 게시됩니다.** 게임은 창의 모든 탭을 메모리에 유지하며, 호스트는 화면에 보이는 탭을 게시합니다. 탭을 전환하면 `10003`이 새 탭의 아이템으로 다시 게시됩니다.
- **창 닫기.** 읽기 결과를 바꾸는 것은 스캔뿐입니다. 창이 닫힌 뒤에는 `Scan(10003)` 또는 전체 `Scan(-1)`이 `10003`을 제거합니다. 다른 인벤토리의 스캔은 마지막 읽기 결과를 `Get` / `GetItems`용으로 `Grid.Valid == false`, 모든 `ScreenValid == false`, 인벤토리 자체의 `Address`가 0인 상태로 유지하며, 이때 `ReadSnapshot(10003)`은 `Ready`가 아닙니다. 어떤 스캔이든 실행되기 전까지는 마지막 읽기 결과가 정확히 그대로, 여전히 `Grid.Valid`인 상태로 남습니다: 그리는 동안 스캔을 계속해야 하는 이유가 이것입니다. 창은 열려 있지만 탭 그리드가 보이지 않는 동안(화면에 거래가 떠 있거나, 탭 전환 도중에 읽힌 경우)에도 마지막 읽기 결과는 같은 방식으로, 화면 밖 상태로 유지됩니다.
- **모든 아이템에 사각형이 있습니다.** 상점 그리드는 균일하며, 그리드 계산은 호스트가 대신 해 줍니다: `Grid.Valid`가 `true`인 읽기 결과에서는 모든 아이템의 `ScreenValid`가 `true`입니다(다른 균일 그리드에서는 `false`로 남으므로 위의 `Grid`를 사용합니다).
- **모드.** `item.Address`는 모든 `ReadItem*` 호출과 `ReadItemMods`에서 사용할 수 있습니다. 상인의 일반 판매 물품에는 모드가 있지만, 도박 상인의 판매 물품에는 모드가 없으므로(게임은 구매 전에는 모드를 알지 못합니다) 그곳에서 `ReadItemMods`는 빈 목록을 반환합니다. 아이템의 모드는 매 프레임 읽지 말고 한 번 읽어 `item.Address`와 함께 `item.Path`, `SlotX`, `SlotY`를 키로 보관하세요. 게임은 판매 물품이 갱신된 뒤 아이템 주소를 재사용하므로, `10003`이 사라지거나 지역이 바뀌면 보관한 모드를 버리세요.
- 이는 데이터 수준의 계약입니다(ABI 변경 없음, SDK는 v6 유지). 이전 호스트는 이 id를 게시하지 않으며, 그 호스트의 `GetName(10003)`은 `"Inventory_10003"`을 반환하므로 플러그인은 자신이 어떤 호스트에서 실행 중인지 알 수 있습니다.

### 아이템 컨테이너 — 예약 id `10004` (desktop 415+)

열려 있는 상자의 아이템 창(게임의 `GenericItemContainer`; 예를 들어 **"Take 1 item"**이라고 표시되는 보상 상자 **"War Spoils"**)은 예약 id `10004`로 합성된 별도의 인벤토리로 게시되며, `GetName()`은 `"ItemContainer"`를 반환합니다. 상자의 아이템은 게임의 플레이어 인벤토리 목록에 없으므로, 이것이 아이템에 호버하지 않고 그 아이템들을 읽는 방법입니다: 모든 아이템에 `Address`와 화면상의 사각형이 함께 제공됩니다.

```cpp
constexpr int kItemContainerInventoryId = 10004;   // 아직 PSDK_INVENTORY_ID_* 이름이 없음

// 그리는 동안에는 매 프레임이 아니라 수백 ms마다 요청하세요. 어차피 실행하는 전체 Scan(-1)도 이를 읽습니다.
if (now - lastChestScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kItemContainerInventoryId);   // 비동기: 읽은 결과는 한두 프레임 뒤에 도착합니다
    lastChestScan = now;
}
PluginSDK::InventorySnapshot chest = ctx()->Inventory.ReadSnapshot(kItemContainerInventoryId);
if (chest.Ready && chest.Value.Grid.Valid) {
    for (const auto& item : chest.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: 화면상의 아이템 사각형
    }
}
```

계약 세부 사항:

- **id로만 읽힙니다.** `Get(10004)`, `GetItems(10004)`, `ReadSnapshot(10004)`은 이 id에 응답하지만, `GetAll()`은 이를 절대 나열하지 않습니다(`GetAll()`을 순회하는 플러그인은 플레이어 인벤토리가 아닌 그리드를 모두 열린 보관함으로 간주하는데, 상자 창에서 Ctrl+클릭하면 그 아이템을 가져가게 됩니다). 호스트는 플러그인이 `Scan(10004)`을 호출할 때 창을 읽고, NPC 상점과 달리 창이 열려 있는 동안에는 모든 전체 스캔 때에도 읽습니다. 그 스캔을 누가 요청했는지(호스트 자신이든 어떤 플러그인이든)는 상관없습니다. `10004`가 게시되어 있는 동안에는 다른 인벤토리의 스캔도 이를 다시 읽습니다. 직접 전체 스캔을 실행하지 않는다면, 그리는 동안 `Scan(10004)`을 계속 호출하세요(250–1000 ms마다).
- **창 닫기.** 읽기 결과를 바꾸는 것은 스캔뿐입니다. 창이 닫힌 뒤에는 `Scan(10004)` 또는 전체 `Scan(-1)`이 `10004`를 제거합니다. 다른 인벤토리의 스캔은 마지막 읽기 결과를 `Get` / `GetItems`용으로 `Grid.Valid == false`, 모든 `ScreenValid == false`, 인벤토리 자체의 `Address`가 0인 상태로 유지하며, 이때 `ReadSnapshot(10004)`은 `Ready`가 아닙니다. 어떤 스캔이든 실행되기 전까지는 마지막 읽기 결과가 정확히 그대로, 여전히 `Grid.Valid`인 상태로 남습니다.
- **모든 아이템에 사각형이 있습니다.** 상자의 그리드는 균일하므로(War Spoils는 12x12), `Grid.Valid`가 `true`인 읽기 결과에서는 모든 아이템의 `ScreenValid`가 `true`입니다.
- **모드.** `item.Address`는 모든 `ReadItem*` 호출과 `ReadItemMods`에서 사용할 수 있습니다. 게임은 아이템 주소를 재사용하므로, `10004`가 사라지거나 지역이 바뀌면 `item.Address`를 키로 보관한 것을 버리세요.
- 이는 데이터 수준의 계약입니다(ABI 변경 없음, SDK는 v6 유지). 이전 호스트는 이 id를 게시하지 않으며, 그 호스트의 `GetName(10004)`은 `"Inventory_10004"`를 반환하므로 플러그인은 자신이 어떤 호스트에서 실행 중인지 알 수 있습니다.

### 상인 탭 — 예약 id `10100+` (desktop 395+)

플레이어 자신의 상인 상점 탭, 즉 플레이어 은신처에 있는 상인 Ange의 **"Manage Shop"** 창에 있는 탭은 예약 id `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k`(`10100 + k`, k는 0부터 `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT - 1` = 63까지)로 합성된 인벤토리로 게시되며, `GetName()`은 각각에 대해 `"MerchantTab"`을 반환합니다. 불러온 탭은 창을 닫은 뒤에도 읽을 수 있으므로, 플러그인은 아이템에 호버하지 않고도 플레이어의 판매 등록을 가격 및 잠금(`ReadItemListing`, 아래 참조)과 함께 보여 줄 수 있습니다.

```cpp
// 탭을 보여 주는 동안에는 매 프레임이 아니라 250-1000 ms마다 요청하세요.
if (now - lastMerchantScan >= std::chrono::milliseconds(500)) {
    ctx()->Inventory.ScanMerchantTabs();   // 비동기: 읽은 결과는 한두 프레임 뒤에 도착합니다
    lastMerchantScan = now;
}
for (int k = 0; k < PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT; ++k) {
    const int id = PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k;   // k는 화면상의 탭 번호가 아닙니다
    PluginSDK::InventorySnapshot tab = ctx()->Inventory.ReadSnapshot(id);
    if (!tab.Ready) continue;                      // 불러오지 않았거나 최근 5초 동안 요청되지 않음
    if (tab.ScanStamp == lastStamp[k]) continue;   // 이 탭을 마지막으로 읽은 뒤 새것이 없음
    lastStamp[k] = tab.ScanStamp;
    for (const auto& item : tab.Value.Items) {
        // 이 스캔의 주소로 지금 읽으세요: 게임은 판매 등록이 바뀔 때마다
        // 등록된 아이템의 엔티티를 교체합니다.
        PluginSDK::ItemListing listing = ctx()->Inventory.ReadItemListing(item.Address);
        // 결과는 (id, item.SlotX, item.SlotY, item.Path)를 키로 보관하고, 절대 item.Address로 보관하지 마세요.
        // item.ScreenValid: 이 탭이 화면에 있는 동안의 item.ScreenX / ScreenY / ScreenW / ScreenH
    }
}
```

계약 세부 사항:

- **id로만, 요청할 때만 읽힙니다.** `Scan(id)`, `Get`, `GetItems`, `ReadSnapshot`은 상인 id를 받지만, `GetAll()`은 이를 절대 나열하지 않습니다. 등록된 아이템을 Ctrl+클릭하면 상점에서 빠지므로, 상인 탭을 절대 보관함으로 취급하지 마세요. 범위 판별에는 `PluginSDK::IsMerchantTabInventoryId(id)`를 사용합니다.
- **자신의 은신처에서만, 플레이어가 보여 준 탭만.** 게임은 은신처에 들어온 뒤 플레이어가 Manage Shop 창에서 해당 탭을 처음 보여 줄 때 그 탭의 아이템을 불러옵니다. 그 전까지 탭은 비어 있는 것이 아니라 아예 없습니다. 플레이어에게 Manage Shop을 열고 각 탭을 한 번씩 클릭하도록 안내하세요. 은신처를 떠나면 모든 탭이 사라지며, 돌아온 뒤에는 각 탭을 다시 보여 줘야 합니다. 불러온 탭은 창이 닫혀 있어도 읽을 수 있습니다.
- **숫자 k는 화면상의 탭 번호가 아니며**, id는 화면상의 탭 순서에 대해 아무것도 알려 주지 않습니다. 위 예처럼 범위 전체를 확인하세요.
- **계속 요청하세요.** 탭은 최근 5초 안에 어떤 플러그인이 상인 탭을 요청한 동안에만 게시되며, 게시할 때마다 탭을 다시 읽습니다: 게임은 창이 닫혀 있는 동안에도 등록된 아이템의 엔티티를 교체할 수 있기 때문입니다. 5초보다 오래된 읽기 결과는 더 이상 스캔이 실행되지 않더라도 `Get`, `GetItems`, `ReadSnapshot`에서 없는 것으로 취급됩니다. 따라서 보여 주는 동안에는 250–1000 ms마다 계속 요청하세요.
- **여러 탭: `ScanMerchantTabs()`.** 여러 탭을 게시된 상태로 유지하는 방법은 `ScanMerchantTabs()`뿐입니다: 이 함수는 첫 번째 id를 요청해 플러그인이 상인 탭을 원한다는 것을 호스트에 알리고, 이어서 전체 스캔을 요청하며, 그 스캔이 불러온 모든 탭을 읽습니다. 상인 id 하나에 대한 `Scan(id)`는 그 탭만 읽고, 다른 탭은 5초 안에 사라집니다. 이미 `Ready`인 것을 확인한 탭 하나만 보여 주는 플러그인에서만 사용하세요. 같은 프레임 안의 두 `Scan(id)` 요청은 서로를 대체합니다(desktop 426 이전 호스트는 대기 중인 요청을 하나만 유지합니다). 그래서 `Scan(10100); Scan(10101);`은 `10101`만 읽습니다. 불러온 탭을 찾으려고 64개의 id를 `Scan(id)`로 프레임마다 하나씩 확인하지 마세요: 스캔할 때마다 게임의 UI 트리 전체를 훑습니다.
- **아이템 주소는 바뀝니다.** 게임은 판매 등록을 갱신할 때마다(아이템이 등록되었을 때, 짧은 편집 유예가 끝났을 때, 잠금이 끝났을 때) 등록된 아이템의 엔티티를 교체합니다. 보관하는 정보는 탭 id + `SlotX` / `SlotY` + `Path`를 키로 하고 절대 `Address`를 키로 하지 마세요. 또한 `ReadItemListing`, `ReadItemGrantedSkills` 및 다른 `ReadItem*` 호출에는 최근 1초 안의 스캔에서 얻은 `Address`만 넘기세요.
- **사각형은 화면에 있을 때만.** `Grid.Valid`, 그리고 각 아이템의 `ScreenValid`와 `ScreenX` / `ScreenY` / `ScreenW` / `ScreenH`는 해당 탭의 그리드가 화면에 있는 동안에만 설정됩니다. 이 그리드의 칸은 정사각형이 아닐 수 있습니다: `Grid.CellSize`가 아니라 아이템 자신의 사각형을 사용하세요.
- 이는 id에 대한 데이터 수준의 계약입니다(ABI 변경 없음, SDK는 v6 유지). 이전 호스트는 이 id를 게시하지 않으며, 그 호스트의 `GetName(10100)`은 `"Inventory_10100"`을 반환합니다. 이 id가 생기기 전의 호스트는 불러온 탭을 음수 id로 `GetAll()`에 나열했습니다: 그것에 의존하지 마세요.

### 판매 등록 읽기 (`ReadItemListing`) (desktop 395+)

`ReadItemListing(item)`은 아이템 하나의 판매 등록 정보를 게임에서 읽습니다: 아이템에 붙은 노트, 그 노트 안의 가격, 아이템의 잠금 상태입니다. 호출할 때마다 게임을 새로 읽으며(아무것도 캐시하지 않음), 어느 스레드에서든 호출할 수 있습니다. `item`은 최근 1초 안의 스캔에서 얻은 인벤토리 아이템의 `Address`, 또는 바닥에 있는 WorldItem입니다.

```cpp
PluginSDK::ItemListing l = ctx()->Inventory.ReadItemListing(item.Address);
if (!l.Supported) {
    // 이전 호스트: 이 호출이 없습니다.
} else if (l.Status == 1) {
    if (l.HasPrice) {
        // "~b/o 75 divine": l.PriceKind == PSDK_LISTING_PRICE_BO, l.Amount == 75.0, l.Currency == "divine"
    }
    if (l.Locked) {
        // 게임이 자물쇠를 표시합니다. l.LockUntilUnix는 자물쇠가 사라지는 시점의 추정치입니다.
    }
} else if (l.Status == -2) {
    // 호스트가 지금은 게임 메모리를 읽을 수 없습니다: 나중에 다시 요청하세요.
}
```

| `ItemListing` 필드 | 의미 |
|---|---|
| `Supported` | 이 호출보다 오래된 호스트에서는 `false`(`HasItemListing()`으로 미리 알 수 있음) |
| `Status` | `1` 읽음(노트가 없는 아이템도 포함); `-1` 읽을 수 없음(그 주소에 더 이상 아이템이 없거나, 호스트가 신뢰하지 않는 값); `-2` 호스트가 지금은 게임 메모리를 읽을 수 없음(게임이 없거나, 이 게임 버전의 게임 데이터가 아직 없음): 나중에 다시 요청하세요. 나머지 필드는 `1`일 때만 채워집니다 |
| `HasNote` / `Note` | 아이템에 노트가 있음; `Note`는 노트 전체, UTF-8 |
| `PriceKind` | 노트의 첫 단어(대소문자 구분 없이 비교): `PSDK_LISTING_PRICE_BO`(`~b/o`), `PSDK_LISTING_PRICE_PRICE`(`~price`), `PSDK_LISTING_PRICE_ABO`(`~a/b/o`), `PSDK_LISTING_PRICE_EABO`(`=a/b/o`), `PSDK_LISTING_PRICE_SKIP`(`~skip`, 절대 가격이 아님), `PSDK_LISTING_PRICE_NONE`(노트가 없거나 다른 단어) |
| `HasPrice` / `Amount` / `Currency` | 노트에 가격이 있음: `Amount`는 0보다 크고 정수가 아닐 수도 있음(`5.5`, `1/2` = 0.5); `Currency`는 노트에 적힌 그대로의 통화 코드(아래 참조) |
| `Locked` / `LockUntilUnix` | 게임이 아이템에 자물쇠를 표시함; `LockUntilUnix`는 잠금이 끝나는 시점(unix 초, 0 = 없음)이며 추정치(아래 참조) |
| `EditGrace` | 게임이 이 판매 등록을 가격 변경 뒤 잠금이 시작되기 전의 짧은 편집 유예 중으로 표시함 |
| `Secured` | 게임이 이 판매 등록을 구매자가 확보한 것으로 표시함 |
| `CannotRemove` | 게임이 이 판매 등록을 판매자가 지금은 꺼낼 수 없는 것으로 표시함 |

- **잠금 종료 시점은 추정치입니다.** `Locked`는 게임의 자물쇠를 그대로 반영합니다. 게임 서버는 업데이트로 잠금을 해제하며, 이는 `LockUntilUnix`보다 이를 때도 있습니다. 종료 시점이 이미 지났는데 `Locked`라면 그 업데이트가 아직 도착하지 않았다는 뜻입니다. 초 단위로 카운트다운하지 말고 다음 스캔 뒤에 판매 등록을 다시 읽으세요.
- **`EditGrace`, `Secured`, `CannotRemove`**는 게임이 판매 등록에 보관하는 표시를 반영합니다. 게임이 주는 힌트로 보여 주세요: 플레이어가 아이템의 가격을 바꾸거나 꺼낼 수 있는지는 게임이 결정합니다.
- **통화 코드.** `Currency`는 노트에 적힌 그대로의 코드이며, 예를 들어 `"divine"`입니다: 문자열로 비교하세요. 숫자로 된 통화 id는 없습니다. 손으로 입력한 노트에는 1~31자의 ASCII로 된 어떤 단어든 들어갈 수 있으므로, 모르는 코드는 알 수 없는 것으로 취급하세요. 작성 시점에 게임 자체의 가격 목록에 있는 코드를 그 순서대로 보여 줍니다:

| 코드 | 통화 |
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

- **원시 호출.** `HostAbi::read_item_listing(item, &abi, note, note_size)`: 먼저 `abi.size_bytes = sizeof(ItemListingAbi)`를 설정하세요. 호스트는 최대 그만큼의 바이트만 채우고, 채운 바이트 수를 `size_bytes`에 다시 쓰며, 그 뒤의 바이트는 건드리지 않습니다. 노트는 NUL로 끝나며, 들어가도록 문자 경계에서 잘려 도착합니다. `note`가 NULL이거나 `note_size`가 0이면 노트의 전체 길이인 `abi.note_bytes`만 요청합니다. 반환값은 위의 `Status`와 같고, `abi`가 NULL이거나 그 `size_bytes`가 `flags`를 포함하지 못하면 `0`입니다. `ReadItemListing`은 이 모든 것을 대신 처리하며, 노트가 1 KiB에 들어가지 않으면 다시 요청합니다.

### 아이템이 부여하는 스킬 (`ReadItemGrantedSkills`) (desktop 395+)

스킬을 부여하는 아이템이 있습니다: 여러 스킬 중 하나가 굴려진 아뮬렛, 지팡이, 셉터 등입니다. `ReadItemMods`는 그 뒤에 있는 모드를 보여 주지만 스킬 자체는 보여 주지 않습니다. `ReadItemGrantedSkills(item)`은 스킬 자체를 각 젬의 레벨과 함께 나열하며, 어떤 아이템에도 사용할 수 있습니다: 장착 중, 가방이나 보관함 탭 안, 상인 탭 안, 또는 바닥(WorldItem).

```cpp
PluginSDK::GrantedSkillList g = ctx()->Inventory.ReadItemGrantedSkills(item.Address);
if (g.Supported && g.Status > 0) {
    for (const PluginSDK::GrantedSkill& s : g.Skills) {
        // s.Name:  게임 언어로 된 젬 이름, UTF-8(보통 스킬 이름)
        // s.Path:  메타데이터 경로, "Metadata/Items/Gems/SkillGem..."(대소문자 구분 없이 비교하세요)
        // s.Level: 1-40, 읽을 수 없으면 -1
    }
}
```

- `Status`: 스킬 수(`Skills`에 아이템의 순서대로 들어 있음); `0` 아이템이 스킬을 부여하지 않음(벨트, 대부분의 아이템); `-1` 읽을 수 없음; `-2` 호스트가 지금은 게임 메모리를 읽을 수 없음: 나중에 다시 요청하세요. 이 호출보다 오래된 호스트에서는 `Supported`가 `false`입니다(`HasGrantedSkills()`로 미리 알 수 있음).
- `Name`은 젬의 이름으로, 보통 스킬 이름과 같지만 스킬 자체의 이름보다 짧을 수 있습니다(예: 셉터의 "Skeletal Warrior"는 스킬 "Skeletal Warrior Minion"의 젬). 이름은 게임 언어로 도착합니다(아래의 "현지화된 아이템 텍스트" 참조). 언어에 따라 바뀌지 않는 키가 필요하면 `Path`를 사용하고 대소문자 구분 없이 비교하세요(게임은 일부 경로를 소문자 `items`로 씁니다).
- 호스트가 읽지 못하면 `Level`은 -1이지만, 항목의 나머지는 여전히 유효합니다.
- 젬의 엔티티인 `GemEntity`는 `item.Address`와 마찬가지로 게임이 아이템을 다시 보낼 때마다 바뀝니다: 보관하지 마세요.
- 호출할 때마다 게임을 새로 읽습니다: 아이템의 스킬은 매 프레임이 아니라 한 번만 읽으세요(상인 탭에서는 새 스캔마다 한 번).
- **원시 호출.** `HostAbi::enumerate_item_granted_skills(item, cb, userdata)`는 스킬마다 `GrantedSkillAbi` 하나를 방문하며(그 문자열은 콜백 동안에만 유효; `cb`가 0을 반환하면 중단; `cb`가 NULL이면 개수만 셈), 방문한 수 또는 위와 같은 -1 / -2를 반환합니다.

### "The Well of Souls" 창 (`ReadUnveilOptions`) (desktop 396+)

The Well of Souls는 아이템의 아직 공개되지 않은 모드를 공개하는 창입니다: 플레이어가 아이템을 우물의 슬롯에 넣고 Reveal을 누르면 게임이 모드 세 개를 제시하고, 플레이어는 그중 하나를 클릭하고 Confirm을 누릅니다. 화면의 텍스트에는 티어가 없습니다. `ReadUnveilOptions()`는 화면에 있는 제시 항목을 나열하며, 각 항목에 Mods.dat 행, 굴려진 값, 슬롯에 있는 아이템에 대한 티어(게임의 고급 툴팁과 같은 번호)를 담습니다. 호출할 때마다 게임을 새로 읽으며(아무것도 캐시하지 않음), 어느 스레드에서나 호출할 수 있습니다.

```cpp
// 창이 열려 있는 동안: 매 프레임이 아니라 초당 몇 번.
if (now - lastWellRead >= std::chrono::milliseconds(250)) {
    lastWellRead = now;
    PluginSDK::UnveilOptionList offers = ctx()->Inventory.ReadUnveilOptions();
    if (offers.Supported && offers.Status > 0) {
        for (const PluginSDK::UnveilOption& o : offers.Options) {
            // o.Index: 게임의 옵션 번호(표시 순서대로 0, 1, 2); o.Selected: 클릭된 항목
            // o.Id / o.Hash32 / o.Level / o.GenerationType(1 접두사, 2 접미사): 그 Mods.dat 행
            // o.Tier / o.TierCount: 1 = 슬롯에 있는 아이템의 클래스에서 최고; 0 = 티어 없음
            // o.ItemEntity: 슬롯에 있는 아이템
            std::string line = std::to_string(o.Index) + " " + o.Id + " T" + std::to_string(o.Tier);
            for (int32_t v : o.Values) line += " " + std::to_string(v);   // 굴려진 원시 값
            ctx()->Log.Info(line.c_str());   // 석궁에서는 "0 LocalAddedLightningDamageTwoHand6 T5 3 97"
        }
    }
}
```

계약 세부 사항:

- **화면에 있는 제시 항목만.** `Status`: 제시 항목 수(`Options`에 게임의 옵션 순서대로 들어 있음); `0` 화면에 없음(창이 닫혀 있거나, 열려 있지만 아직 공개되지 않았거나, 찾지 못함); `-1` 읽을 수 없음(호스트가 신뢰하지 않는 값; 부분 목록은 절대 반환하지 않음); `-2` 호스트가 지금은 게임 메모리를 읽을 수 없음(게임이 없거나 이 게임 버전의 게임 데이터가 아직 없음): 나중에 다시 요청하세요. `-1`은 일시적일 수 있습니다(Reveal, 재굴림 또는 클릭과 겹친 읽기): 마지막으로 얻은 올바른 목록을 유지하고 다음 폴링에서 다시 요청하세요. 이 호출보다 오래된 호스트에서는 `Supported`가 `false`입니다(`HasUnveilOptions()`로 미리 알 수 있음). 게임은 창이 닫힌 뒤와 다음 Reveal 전에도 마지막 제시 항목을 메모리에 유지하지만, 이 호출은 그것을 절대 보고하지 않습니다.
- **창이 열려 있는 동안 폴링하세요.** 많아야 초당 몇 번(250–500 ms마다)이며, 매 프레임은 아닙니다. 공개 애니메이션 동안 제시 항목이 하나씩 나타나므로, 몇 번의 호출에 걸쳐 수가 1에서 3으로 늘어날 수 있습니다. 호출할 때마다 게임 UI를 루트부터 검색하므로(루트에서 시작하는 `FindElements`와 같음), 우물이 열려 있을 수 있는 곳에서만 폴링하고, 가능하면 `DrawUI`에서 매 프레임 호출하지 마세요.
- **제시 항목은 `Index`(와 `Hash32`)로 식별하고**, 주소로는 절대 식별하지 마세요: 게임은 Reveal마다 새 제시 요소를 만들고, 같은 아이템에는 같은 모드가 다시 제시됩니다. `Selected`는 플레이어가 클릭한 항목(아직 Confirm을 누르지 않음)에서 `true`이며, 선택된 항목은 많아야 하나입니다.
- **모드.** `Id`, `Hash32`, `Level`은 그 Mods.dat 행의 `Id`(ASCII), `HASH32`, `Level`입니다: `Hash32`나 `Id`로 비교하고, 화면의 텍스트로는 절대 비교하지 마세요. `GenerationType`은 접두사면 1, 접미사면 2, 또는 3(Mods.dat GenerationType 3)입니다. 그 밖의 유형의 모드가 있으면 호출 전체가 `-1`이 됩니다. `AffixName`은 게임 언어로 된 접사 이름이며 UTF-8입니다(아래의 "현지화된 아이템 텍스트" 참조).
- **`Tier`**는 게임의 고급 아이템 툴팁(Alt)이 그 아이템의 그 모드에 표시하는 번호로, 1 = 최고이며, 슬롯에 있는 아이템의 클래스에 대해 POEFixer의 클래스별 모드 카탈로그에서 가져옵니다. `TierCount`는 그 클래스에서 그 모드가 가진 티어 수입니다. `0`(`TierCount`도 0)은 티어가 없다는 뜻입니다: 티어가 없는 모드(Amanamu, Ulaman, Kurgal의 리치 모드는 능력치마다 행이 하나뿐입니다), 카탈로그가 이 클래스에 대해 싣지 않은 모드, 또는 슬롯의 아이템을 읽지 못한 경우입니다. 게임 패치 후 티어는 호스트의 모드 카탈로그만큼만 최신입니다.
- **`Values`**는 모드의 굴려진 원시 능력치 값으로, 그 능력치 순서대로입니다(최대 8개). `ReadItemMods`가 아이템의 모드를 주는 방식과 같습니다: "Adds 3 to 97 Lightning Damage"는 `{3, 97}`입니다. 일부 능력치는 화면에서 배율이 적용되어 표시됩니다. 예를 들어 치명타 확률 +1.56%는 `156`입니다.
- **슬롯에 있는 아이템.** `ItemEntity`(모든 제시 항목에서 같음)는 우물 슬롯에 있는 아이템이며, 호스트가 읽지 못했으면 0입니다(이때 모든 `Tier`는 0). `ReadItemMods`, `ReadItemPath` 또는 다른 `ReadItem*` 호출에 넘기세요. 창이 열려 있는 동안 게임이 아이템을 다시 보내므로, 가장 최근 호출에서 가져오고 보관하지 마세요. 슬롯은 인벤토리이기도 하며, 이름이 `Unveiling1`인 인벤토리입니다: `GetAll()`에서 `GetName(inv.InventoryId)`로 그 id를 찾은 다음(현재 게임에서는 34이지만 게임의 인벤토리 id는 패치로 바뀔 수 있으니 이름으로 찾으세요), `Scan(id)`를 호출하고 한두 프레임 뒤에 `GetItems(id)` / `ReadSnapshot(id)`를 사용하세요(읽는 동안 `Scan(id)`를 계속 호출하세요). 이는 Reveal 전에도, 창이 닫힌 뒤에도 동작합니다: 아이템은 슬롯에 남아 있습니다. 아이템의 아직 공개되지 않은 모드는 `ReadItemMods`에서 Mods.dat 행 `VeiledPrefix` 또는 `VeiledSuffix`로 읽힙니다.
- **원시 호출.** `HostAbi::enumerate_unveil_options(cb, userdata)`는 제시 항목마다 `UnveilOptionAbi` 하나를 게임의 옵션 순서대로 방문하며(그 문자열은 콜백 동안에만 유효; `cb`가 0을 반환하면 중단; `cb`가 NULL이면 개수만 셈), 방문한 수 또는 위와 같은 0 / -1 / -2를 반환합니다. 다른 방문자 구조체와 달리 `UnveilOptionAbi`는 끝쪽으로 커질 수 있습니다: 첫 필드인 `size_bytes`는 호스트 구조체의 크기이며, 필드는 `size_bytes` 안에 완전히 들어갈 때만 존재합니다. `ReadUnveilOptions`가 이를 대신 처리합니다: 오래된 호스트에서는 그 구조체 뒤의 필드가 기본값을 유지합니다.

### 아이템 모드: 두 API, 두 범위

`ComponentsService::ReadMods(addr)`는 요약 플래그만 반환합니다(`IsCorrupted`, `IsRelic`, `IsSplit`, `IsMirrored`, `IsSynthesised`, `IsIdentified`, `Rarity`, `ItemLevel`, `RequiredLevel`, `CraftedModCount`). 종류별 모드 목록은 포함되지 **않습니다**.

전체 그림(요약 + 모드 목록)을 위해서는 `InventoryService::ReadItemMods(entityAddr)`를 사용하세요.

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

이미 아이템 주소를 보유한 경우(재스캔보다 저렴한) 기타 엔티티별 직접 읽기:

```cpp
int          rarity = ctx()->Inventory.ReadItemRarity(item.Address);
int          stack  = ctx()->Inventory.ReadItemStackCount(item.Address);
std::string  base   = ctx()->Inventory.ReadItemBaseTypeName(item.Address);
std::string  uniq   = ctx()->Inventory.ReadItemUniqueName(item.Address);
std::string  path   = ctx()->Inventory.ReadItemPath(item.Address);
```

**인벤토리 API를 통한 바닥 아이템.** 위의 다섯 가지 `Inventory.ReadItem*` 읽기 (그리고 `ReadItemMods`)는 인벤토리 아이템 주소와 WorldItem 컨테이너 주소를 모두 받습니다. 컨테이너 주소는 읽기 전에 자동으로 내부 아이템으로 해결되므로, 동일한 플러그인 코드 경로가 가방 안의 아이템과 바닥의 아이템 모두에 대해 작동합니다:

```cpp
// `addr` may be either an inventory item address or a WorldItem container.
PluginSDK::ItemMods im = ctx()->Inventory.ReadItemMods(addr);
int          rarity   = ctx()->Inventory.ReadItemRarity(addr);
std::string  baseName = ctx()->Inventory.ReadItemBaseTypeName(addr);
```

내부 아이템의 컴포넌트 주소가 직접 필요한 경우 (예: `ctx()->Components.ReadStack(...)`을 호출하거나 소켓을 탐색하는 경우), 대신 섹션 7의 `Entities.GetWorldItemInner`를 사용하세요.

**게임 내 스타일 모드 텍스트 + 기본 / 집계 스탯 (v6, 2026-06-24).** 스탯 키를 게임 내 툴팁에 표시되는 것과 동일한 텍스트로 포맷하고, 아이템의 기본 방어 수치와 집계된 지도/결계석 속성을 읽습니다.

```cpp
// 게임이 표시하는 방식으로 모드를 렌더링합니다 ("19% increased Monster Damage").
for (const auto& m : im.ExplicitMods) {
    std::string text = ctx()->Inventory.FormatStat(m.StatKey, m.Value0, m.Value1);
    if (!text.empty()) { /* draw `text` */ }
}

// 아이템 기본 방어 수치. EnergyShield는 게임 내 (계산된) 수치이며;
// Ward/Armour/Evasion은 아이템의 기본 수치입니다. Armour 컴포넌트가 없는 아이템
// (통화, 젬, 장신구, 결계석 등)에서는 Valid == false입니다.
PluginSDK::ItemBaseStats bs = ctx()->Inventory.ReadItemBaseStats(item.Address);
if (bs.Valid) { /* bs.EnergyShield, bs.Ward, bs.Armour, bs.Evasion */ }

// 스탯 id로 키가 지정된 집계 스탯 — 예: 결계석의 아이템 희귀도 (8103),
// 무리 크기 (8104), 몬스터 희귀도 (8105), 몬스터 효과도 (8106),
// 결계석 드롭 확률 (8107).
for (const auto& [statId, value] : ctx()->Inventory.ReadItemAggregatedStats(item.Address)) {
    // statId를 라벨로 직접 매핑하세요; 값은 부호 있는 백분율입니다
}
```

`FormatStat`은 호스트의 `.csd` 스탯 설명 세트를 사용합니다(처음 사용 시 다운로드됨). 해당 데이터가 준비되기 전까지는 빈 문자열을 반환하므로 — 원시 `Mod` 필드로 폴백하세요. `ReadItemBaseStats` / `ReadItemAggregatedStats`는 모두 인벤토리 아이템 주소와 WorldItem 컨테이너 주소를 받습니다. 값은 `Mod`에 있는 그대로 넘기세요. 텍스트의 숫자는 게임이 보여 주는 단위로 표시됩니다(`base_life_regeneration_rate_per_minute`의 1746은 `29.1 Life Regeneration per second`).

**현지화된 아이템 텍스트 (호스트 347+).** 기본 유형 및 모드 이름은 게임 클라이언트의 언어로 된 UTF-8로 제공됩니다: `InventoryItem.BaseTypeName`, `ReadItemBaseTypeName`, `Mod.AffixName`, `Base.BaseTypeName`, `Flask.BaseType`, `Charm.BaseType`, `MonsterMod.Name`. `Player.Name`도 UTF-8입니다. 한국어 클라이언트에서 Seal Relic은 `Seal Relic`이 아니라 `인장 유물`로 표시됩니다. 347 이전 호스트는 ASCII가 아닌 모든 문자를 `?`로 바꿨습니다(`?? ??`). `InventoryItem.UniqueName`과 `ReadItemUniqueName`은 모든 게임 언어에서 영어입니다: 고유 아이템의 고유한 이름(미확인 아이템은 아트를 기준으로 이름이 붙습니다) 또는 확인된 희귀 아이템의 무작위 이름이므로, 여기에 이름이 있다고 해서 고유 아이템인 것은 아닙니다. `Flask.Name`과 `Charm.Name`은 아이템에 그 이름이 있으면 그 이름을, 없으면 현지화된 기본 유형을 담습니다. `Path`, `Mod.Name`, `Mod.StatKey`, `Mod.Id`는 ASCII 식별자로 유지됩니다. 이 문자열들은 바이트 단위로 비교하거나 ASCII 문자만 대소문자를 무시하고 비교하세요: 일반 `char`에 대한 `std::tolower`는 UTF-8을 처리하지 못합니다. `Ui.FindPanelByStringId`도 UTF-8 ID를 비교하며, 이는 `Ui.GetText` / `Ui.GetStringId`가 반환하는 것과 같은 형식입니다.

`FormatStat`은 항상 영어를 반환합니다. `FormatStatLocalized`는 같은 텍스트를 원하는 게임 언어로 반환하므로, 플러그인이 플레이어가 게임에서 보는 텍스트와 맞춰 볼 수 있습니다:

```cpp
// "Korean", "Russian", "Simplified Chinese", ... 또는 "ko", "ru", "zh-CN", ...
bool pending = false;
std::string ko = ctx()->Inventory.FormatStatLocalized(m.StatKey, m.Value0, m.Value1, "Korean", &pending);
if (pending) {
    // 호스트가 아직 이 언어를 로드 중입니다: 이후 프레임에서 다시 요청하고, 빈 결과는 캐시하지 마세요.
} else if (ko.empty()) {
    // 텍스트 없음: 알 수 없는 언어나 스탯, .csd 세트를 로드하지 못한 호스트, 또는 347 이전 호스트.
}
```

언어: `English`, `French`, `German`, `Portuguese`, `Russian`, `Thai`, `Traditional Chinese`, `Simplified Chinese`, `Spanish`, `Korean`, `Japanese`(대소문자 무관), 또는 짧은 코드 `en`, `fr`, `de`, `pt`/`pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko`, `ja`. `nullptr`, `""`, `"English"`는 `FormatStat`의 텍스트를 반환합니다. 호스트의 `.csd` 세트가 로드된 뒤 어떤 언어를 처음 요청하면, 그 언어를 백그라운드에서 1초보다 훨씬 짧은 시간 안에 파싱합니다. 그때까지 호출은 빈 문자열을 반환하고 `pending`을 설정합니다. 호스트는 이미 다운로드하는 `.csd` 파일에서 텍스트를 가져오며, 이 파일에는 모든 언어가 들어 있으므로 추가로 다운로드하는 것은 없습니다. 게임이 번역하지 않은 스탯은 게임 내와 마찬가지로 영어 텍스트를 유지합니다. `stat_descriptions.csd`를 읽을 수 없는 호스트는 모든 스탯을 영어로 반환합니다. desktop 371부터 클라이언트의 언어는 `ctx()->Lang.GameLanguage().csdName`입니다(§5, "프로그램 언어와 게임 언어"). 오래된 호스트는 이를 감지하지 않습니다: 필요한 언어를 전달하세요. 예를 들어 Highlight Items 라벨을 이미 인식하는 플러그인은 클라이언트가 어떤 언어를 쓰는지 알고 있습니다.

### 플라스크 & 장신구

`ctx()->Flasks`는 유틸리티 벨트(`Inventory[12]`)에 대한 편의 뷰입니다. 각 플라스크/장신구의 충전량, 활성 상태, 사용당 비용을 한데 묶어 제공하므로, Charges 컴포넌트와 플레이어의 Buffs, 인벤토리 그리드를 직접 이어 붙일 필요가 없습니다.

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

`GetFlask(slot)` / `GetCharm(slot)`는 범위를 벗어났거나 게임 안이 아닐 때 `std::nullopt`를 반환하며, 장착되었지만 비어 있는 슬롯은 `Valid == false`인 값을 반환합니다. `AllFlasks()` / `AllCharms()`는 빈 슬롯을 포함해 항상 `FlaskSlotCount()` / `CharmSlotCount()`개(POE2에서는 2 / 3)의 항목을 반환하므로 벨트 위치로 인덱싱할 수 있습니다.

| `Flask` 필드 | 의미 |
|---|---|
| `ChargesCurrent`  | 현재 저장된 충전량 |
| `PerUseBase`      | 한 번 사용할 때 드는 충전량 (원시 값) |
| `PerUseEffective` | 플라스크 자체의 "충전 사용량 증가" 모드를 적용한 뒤의 `PerUseBase` |
| `Usable`          | `PerUseBase > 0 && ChargesCurrent >= PerUseEffective` |
| `Active`          | 플라스크의 버프가 현재 활성 상태 (플레이어의 Buffs 기준) |
| `IsLife` / `IsMana` | 플라스크 종류 (둘 다 false = 향후의 유틸리티 플라스크) |
| `Name` / `BaseType` / `Path` | 표시 이름 (고유 이름 → 기본 타입 순으로 폴백), 기본 타입, 메타데이터 경로 |
| `EntityAddress`   | 아이템 엔티티 — 모드 목록을 보려면 `ReadItemMods`에 전달 |
| `ModCount`        | 아이템이 가진 모드 수에 대한 힌트 |

`Charm`은 `PerUseEffective`, `Usable`, `IsLife`, `IsMana`를 제외하고 같은 필드를 가집니다.

**모드 목록 읽기.** 플라스크/장신구 모드는 인라인으로 들어 있지 않으며 `ModCount`는 힌트일 뿐입니다. 실제 접사를 보려면 앞 하위 절의 인벤토리 모드 리더에 `EntityAddress`를 전달하세요.

```cpp
if (auto f = ctx()->Flasks.GetFlask(0); f && f->Valid) {
    PluginSDK::ItemMods mods = ctx()->Inventory.ReadItemMods(f->EntityAddress);
    for (const auto& m : mods.ExplicitMods) { /* m.AffixName, m.StatKey, m.Value0 */ }
}
```

**제한 사항.** `PerUseEffective`는 플라스크 *자체*의 "충전 사용량 증가" 모드만 적용합니다. 플레이어 전체 패시브 스탯 `flask_charges_used_positive_percentage`는 아직 반영되지 않았으므로, 패시브가 충전 사용량을 늘리는 경우 `PerUseEffective`가 실제보다 적게 계산될 수 있습니다. `ChargesCurrent`, `Active`, 모드 목록은 정확합니다.

---

## 9. UI 트리

게임의 UI 트리는 `uintptr_t` 요소 주소로 노출됩니다. 루트에서 시작하여 자식을 순회하고 요소 필드를 읽습니다.

알려진 패널을 찾는 깔끔한 방법은 모든 클라이언트 언어에서 같은 컨트롤 이름(아래 참고)을 쓰는 것입니다. 반면 `FindPanelByStringId`는 현지화된 텍스트를 비교하며, 부모의 직계 자식만 대상으로 합니다:

```cpp
uintptr_t gameUiRoot = ctx()->Ui.GetGameUiRoot();
auto shops = ctx()->Ui.FindElements(gameUiRoot, "NPCBuyWindow", PluginSDK::UiMatchKind::ControlName,
                                    /*maxDepth*/ 2, /*visibleOnly*/ true, /*maxResults*/ 1);
uintptr_t shopPanel = shops.empty() ? 0 : shops[0];
if (shopPanel) {
    // panel is on-screen
}
```

이름을 모를 때의 수동 트리 순회:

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

`GetStringId`와 `GetText`는 같은 필드를 읽습니다: 요소에 표시되는 텍스트이며, 클라이언트 언어의 UTF-8입니다(영어 클라이언트에서는 `Highlight Items`, 한국어 클라이언트에서는 `아이템 강조하기`). 언어와 무관한 식별자가 아니므로, 비교에 쓰는 ID는 모든 클라이언트 언어에 대해 알고 있어야 합니다. 대신 요소의 컨트롤 이름으로 매칭하거나(아래 참고) 구조로 요소를 찾으세요.

> `ctx()->Sekhema.GetUiStringId()`도 이 필드를 읽되 255바이트에서 자릅니다. `SekhemaHelper`는 이것으로 트라이얼 HUD의 숫자를 읽습니다. 새 플러그인에서는 `GetText()`를 사용하세요.

### 컨트롤 이름과 검색 (`GetControlName`, `FindElements`)

많은 UI 요소에는 **컨트롤 이름**도 있습니다: 엔진 내부에서 쓰는 요소 이름(`death_screen`, `respawn_button`, `NPCBuyWindow`)으로, 모든 클라이언트 언어에서 동일합니다. 버튼은 보통 컨트롤 이름은 있지만 텍스트가 없고, 그 자식 레이블은 텍스트는 있지만 컨트롤 이름이 없습니다. 컨트롤 이름이 없는 요소는 `""`를 반환합니다.

```cpp
std::string name = ctx()->Ui.GetControlName(element);   // "" when the element has none
```

`FindElements`는 루트 아래를 너비 우선(얕은 것부터)으로 검색하여, 컨트롤 이름이 텍스트와 같은 요소(`UiMatchKind::ControlName`), 컨트롤 이름이 그 텍스트로 시작하는 요소(`UiMatchKind::ControlNamePrefix`), 또는 현지화된 텍스트가 그와 같은 요소(`UiMatchKind::StringId`)를 찾습니다:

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

호스트는 모든 호출에 상한을 둡니다: `maxDepth`는 32로 제한되고, 최대 4000개의 요소를 읽으며, 요소당 최대 2048개의 자식을 살펴봅니다. `IsVisible()`은 요소 자신의 플래그만 확인하지만, `FindElements(..., visibleOnly = true)`는 조상 체인 전체를 확인합니다. 알고 있는 가장 작은 루트(한 번 찾아 둔 패널)에서 검색하고, 매 프레임 검색하지 마세요: 트리 전체 검색은 요소마다 메모리 읽기 한 번의 비용이 듭니다. 컨트롤 이름은 실행 중인 게임에서 알아냅니다(요소별 `GetControlName` UI 덤프). 이름이 게임 `.ui` 파일의 요소 id와 같다는 것은 좋은 첫 추측일 뿐 규칙이 아닙니다. desktop 365보다 오래된 호스트에서는 `HasControlNames()` / `HasFindElements()`가 false이며, 두 호출 모두 빈 결과를 반환합니다.

---

## 10. 렌더링 및 투영

세 가지 투영 헬퍼, 두 가지 좌표계.

**원근 (3D world → screen)** — 게임이 월드에 사물을 그리는 데 사용하는 동일한 투영. 이름표, 디버그 마커, 타겟 표시기에 적합합니다.

```cpp
float sx, sy;
if (ctx()->Render.WorldToScreen(e.WorldX, e.WorldY, e.WorldZ, sx, sy)) {
    ImGui::GetBackgroundDrawList()->AddCircleFilled({sx, sy}, 4.f, IM_COL32(255,0,0,255));
}
```

**아이소메트릭 (grid → minimap)** — 대형 또는 미니맵에 그려지는 레이더 스타일 오버레이용. 표시되는 맵의 줌, 팬, 회전을 존중합니다.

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

일괄 수학을 위해(엔티티당 함수 호출 생략) 트랜스폼을 한 번 가져와 인라인으로 투영합니다.

```cpp
PluginSDK::MapTransform t = ctx()->Render.GetLargeMapTransform();
if (t.IsVisible) {
    // dx = gx - t.PlayerGridX; dy = gy - t.PlayerGridY;
    // sx = t.CenterX + (dx - dy) * t.ScaleX;
    // sy = t.CenterY + ((z - snap.Player.TerrainHeight) * worldToGrid - (dx + dy)) * t.ScaleY;
}
// And ctx()->Render.GetMiniMapTransform() for the minimap.
```

이 호출들로만 구축된 레이더의 작동 예시는 `Plugins/Radar/src/Radar.cpp`를 참고하세요.

---

## 11. 지형 및 보행 가능 그리드

보행 가능 그리드는 플레이어가 밟을 수 있는 지형 셀을 나타내는 타일당 4비트 비트맵입니다. 호스트는 각 영역 변경 시 이를 업데이트하며, 플러그인은 (RAII를 통해) 플러그인이 해제할 때까지 유지되는 안정적인 핸들을 받습니다.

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

`Width()`는 셀 수이며 바이트당 두 셀이므로, 한 행은 `Width() / 2`바이트입니다. `HeightGridHandle`은 동일한 형태를 따르지만 타일당 하나의 `float`를 보유합니다(`Data()`는 `const float*`이며, `ElementCount()`와 `SizeBytes()`가 추가됨).

**핸들을 새로 고치기 위해 `OnAreaChange`를 구독하지 마세요.** 이벤트는 호스트 워커가 영역 변경을 감지할 때 발생하지만, 새 보행 가능 그리드가 아직 파싱되지 않았을 수 있습니다 — 한두 프레임 동안 오래된 포인터를 보유하게 됩니다. 대신 `DrawUI`에서 프레임마다 폴링하세요.

```cpp
auto current = ctx()->Terrain.GetWalkableGrid();
if (current.Data() != m_walkable.Data()) {
    m_walkable = std::move(current);   // swap when the host re-parses
}
```

저렴한 작업입니다(ABI 호출 1개 + 포인터 비교 1개). 프로덕션 버전은 `Plugins/Radar/src/Radar.cpp`를 참고하세요.

기타 지형 접근자:

```cpp
bool  ok        = ctx()->Terrain.IsWalkable(gx, gy);
float worldZ    = ctx()->Terrain.GetTerrainHeight(gx, gy);
float worldToG  = ctx()->Terrain.GetWorldToGridConvertor();

ctx()->Terrain.EnumerateTgtLocations([](const PluginSDK::TgtLocation& loc) {
    // loc.Path, loc.TileX, loc.TileY, loc.X, loc.Y
    return true;  // continue
});
```

### 생성된 방 (`GetAreaRooms`)

지역은 방(`.arm` 파일)들로 조립됩니다. `GetAreaRooms()`는 현재 지역의 이름 있는 방을 각 방의 경계 및 중심과 함께 나열합니다. 이는 호스트의 내장 레이더가 방 타깃(`Resources/radar/room_targets.json`의 `RoomPattern`)을 매칭할 때 쓰는 것과 같은 목록입니다.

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

- 그리드 셀은 `IsWalkable`, 보행 가능 그리드, 엔티티 그리드 위치의 단위입니다.
- `GridX` / `GridY`는 레이더의 방 타깃이 시작하는 지점입니다. 레이더는 경로를 그리기 전에 이 지점을 보행 가능한 셀로 스냅합니다. 중심 자체는 보행 불가능할 수 있으므로, 그곳으로 경로를 찾기 전에 같은 방식으로 스냅하세요.
- `IsWalkable(gx, gy)`는 `GetAreaRooms`가 있는 호스트(`Supported == true`)에서 패킹된 보행 가능 그리드를 올바르게 읽습니다. 구버전 호스트는 그 위치에서 잘못된 바이트를 읽습니다. 구버전 호스트도 지원해야 한다면 위에서 보인 것처럼 `GetWalkableGrid()`를 디코딩하세요.
- `Matches(pattern)`은 레이더의 `RoomPattern` 규칙을 적용합니다: 이름 전체가 일치해야 하고, ASCII 대소문자는 무시되며, `*`는 임의 길이의 문자열과 일치하고, 다른 와일드카드는 없습니다. `"*Ritual*"`은 `.../Rooms/Ritual_02.arm`과 일치하지만 `"Ritual_02.arm"`은 일치하지 않습니다. 빈 패턴은 아무것과도 일치하지 않습니다.
- 게임 밖, 로딩 중, 그리고 호스트가 아직 새 지역을 읽는 동안에는 `Ready == false`입니다: 이 지역의 방은 아직 알 수 없습니다. 이전 지역의 목록을 재사용하지 말고 이후 프레임에서 다시 요청하세요. 준비된 목록이 비어 있을 수도 있습니다. 구버전 호스트에서는 `Supported == false`입니다.
- 리소스 경로가 없는 방은 나열되지 않습니다. 모든 맵에서 모든 리그 메커니즘이 별도의 방으로 존재하는 것은 아닙니다.

`GetAreaRooms()`는 모든 방을 복사합니다(방 40개인 일반적인 지역에서 약 2 µs, 200개에서 약 10 µs). 목록이 바뀔 때만 복사하려면 마지막 결과를 보관하고 그 `Revision`을 `GetAreaRoomsRevision()`과 비교하세요. 0이 아닌 리비전은 게시된 목록 하나를 가리키며, 프로그램이 실행되는 동안 다른 목록에 다시 쓰이지 않습니다. 목록이 준비되지 않았을 때 리비전은 항상 0입니다.

```cpp
// PluginSDK::AreaRooms m_rooms;  (a plugin member)
if (!m_rooms.Supported || ctx()->Terrain.GetAreaRoomsRevision() != m_rooms.Revision)
    m_rooms = ctx()->Terrain.GetAreaRooms();   // Ready, Revision, Rooms
```

---

## 12. 이벤트

호스트가 발생시키는 이벤트를 구독합니다. 각 `Subscribe`는 나중에 `Unsubscribe`로 전달할 수 있는 `Token`을 반환합니다. 플러그인이 꺼져 있는 동안 호스트는 그 콜백을 전혀 호출하지 않지만 구독은 유지합니다. 다음 `OnEnable`이 반환되면 해당 이벤트가 다시 들어옵니다. 따라서 `OnEnable`에서 구독한 것은 `OnDisable`에서 구독 해제하세요. 한 번도 구독 해제하지 않는 이벤트 종류(아래의 연결 관련 이벤트 두 개)는 다음 `OnEnable`이 같은 종류를 다시 구독할 때 호스트가 이전 구독을 끝내므로 콜백이 중복되지 않습니다. 플러그인을 언로드하면 남아 있는 모든 구독이 끝납니다.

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

네 가지 이벤트 종류는 `AreaChange`, `Frame`, `GameAttached`, `GameDetached`입니다. 디스패치 테이블을 구축하고 싶다면 일반 `Subscribe(EventKind, callback)`도 있습니다.

`const_cast`가 필요한 이유는 `Events`가 내부 토큰 맵을 변경하기 때문입니다. 베이스 클래스는 다른 서비스를 실수로 변경하지 못하도록 `const Context*`를 반환합니다.

### 구독 그룹화

플러그인이 여러 구독을 소유한다면, `ExamplePlugin` 패턴은 활성화/비활성화 대칭을 깔끔하게 유지하는 좋은 방법입니다 — 토큰과 카운터를 단일 상태 구조체로 묶고 모든 것을 하나의 `SubscribeAll/UnsubscribeAll` 쌍을 통해 라우팅하세요.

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

전체 패턴은 `Plugins/ExamplePlugin/examples/ExampleEvents.h`를 참고하세요.

---

## 13. OverlayService — 입력 캡처, Useless 엔티티 및 확장 엔티티 스캔

`ctx()->Overlay`는 호스트 전체 동작을 변경하는 플러그인별 세 가지 요청을 노출합니다. 호스트는 `this` 포인터로 키링된 플러그인별 상태를 저장하고, 호스트의 자체 내장 플래그(메인 메뉴 가시성, AutoCraft 잠금, 호스트 내장 맵에서 엔티티 추가 피커, 다른 모든 플러그인의 요청)와 OR-집계합니다. 플러그인 비활성화/언로드 시 자동으로 지워집니다 — 충돌하거나 버그가 있는 플러그인이 오버레이를 이상한 상태로 영구적으로 고착시킬 수 없습니다.

### SetIncludeSleepingEntities

기본적으로 `EntitiesService.Enumerate`와 `Snapshot.Entities`는 `EntityState::Useless` 상태의 엔티티를 숨깁니다(호스트의 "수면" 필터는 멀리 떨어진 휴면 몬스터/NPC/상자를 제외합니다). 이를 통해 프레임당 스냅샷 비용을 제한합니다 — 일반적인 지역에는 플러그인이 신경 쓰지 않는 수백 개의 Useless 엔티티가 있습니다.

지역의 전체 엔티티 풀이 필요한 맵 피커 UI 및 디버그 뷰어(사용자가 아직 활성화되지 않은 엔티티를 클릭할 수 있어야 하는 경우)에서는 필터를 끄세요:

```cpp
ctx()->Overlay.SetIncludeSleepingEntities(true);
// 이제 ctx()->Entities.Enumerate도 Useless 엔티티(죽은 몬스터, 열린 상자 등)를
// 볼 수 있습니다. 하지만 호스트가 멀리 있는 엔티티를 읽게 하지는 않습니다:
// 그것은 아래의 SetEntityScanFlags(EntityScan::IncludeSleeping)입니다.
```

이름과 달리 이 요청은 `EntityState::Useless` 상태의 엔티티를 다시 포함시킬 뿐이며, 호스트가 읽는 범위를 넓히지 않습니다. **비용:** 활성화 중 프레임당 스냅샷 CPU 약 +5–15%. 필요하지 않으면 끄세요.

### SetEntityScanFlags

기본적으로 호스트의 엔티티 목록은 게임의 깨어 있는 엔티티 맵(awake map, 대략 플레이어 주변의 네트워크 버블)에 있는 엔티티를 장식 id(`>= 0x40000000`) 없이 담습니다. `SetEntityScanFlags`는 어느 플러그인이든 요청하는 동안 모든 플러그인을 위해 호스트가 읽는 범위를 넓힙니다(desktop 365+; 오래된 호스트에서는 `HasEntityScanFlags()`가 false이고 호출은 아무 효과가 없음):

```cpp
using PluginSDK::EntityScan;
ctx()->Overlay.SetEntityScanFlags(EntityScan::IncludeSleeping);  // + sleeping map, decoration ids
ctx()->Overlay.SetEntityScanFlags(EntityScan::StashObjects);     // keep the stash-object list (§6); implies IncludeSleeping
ctx()->Overlay.SetEntityScanFlags(0);                            // drop the request
```

- `IncludeSleeping`: 엔티티 목록에 게임의 수면 엔티티 맵(`Entity::IsSleeping == true`)과 깨어 있는 엔티티 맵의 장식 id도 포함됩니다. Useless 엔티티에는 여전히 `SetIncludeSleepingEntities(true)`가 필요합니다.
- `StashObjects`: `GameService::EnumerateStashObjects`가 응답합니다(그렇지 않으면 `std::nullopt`를 반환).
- 알 수 없는 비트는 무시됩니다. 각 호출은 이 플러그인의 이전 플래그를 대체합니다.

**비용:** 수면 엔티티 맵을 읽는 것은 밀집 지역에서 호스트 엔티티 순회 중 가장 비싼 부분이며, 모든 플러그인의 스냅샷도 함께 커집니다. 플래그는 필요한 동안에만 유지하고(예: 마을과 은신처에서의 `StashObjects`), `SetEntityScanFlags(0)`로 해제하세요.

### SetWantsOverlayInput

오버레이 창은 기본적으로 **클릭-스루** (`WS_EX_TRANSPARENT`)입니다: 모든 마우스 클릭이 아래 게임으로 바로 전달됩니다. 이것은 읽기 전용 오버레이(레이더, 체력 바, DPS 표시)의 올바른 기본값입니다 — 플레이어는 오버레이를 알아채지 못한 채 계속 플레이할 수 있습니다.

플러그인이 사용자가 **오버레이 내의 무언가를 클릭**하기를 원하는 순간 — 팝업 확인, 맵에서 엔티티 선택, 마커 드래그 — 해당 기본값이 깨집니다. `SetWantsOverlayInput(true)`는 호스트에게 ImGui 창이 덮고 있는 곳에서 마우스 클릭을 받아들이기 시작하도록 요청합니다:

```cpp
ctx()->Overlay.SetWantsOverlayInput(true);
// ...
// 완료 시 (사용자가 선택하거나, 팝업을 닫거나, Escape를 누를 때):
ctx()->Overlay.SetWantsOverlayInput(false);
```

호스트의 프레임별 로직은 커서가 보이는 ImGui 창 위에 있을 때만 클릭을 받아들입니다 — 그 외의 곳에서는 클릭-스루가 유지되어 플레이어가 팝업 주변에서 이동/공격/루팅을 계속할 수 있습니다.

**범위 (중요):**

- **마우스 버튼 (LMB/RMB):** 예 — 이 플래그로 제어됩니다.
- **마우스 위치/호버:** 이 플래그와 관계없이 항상 작동합니다. 호버 툴팁은 이 플래그가 필요 없습니다.
- **키보드:** 이 플래그와 독립적으로 호스트의 WindowProc을 통해 항상 플러그인에 전달됩니다. `ImGui::IsKeyPressed(ImGuiKey_Escape)`는 어느 쪽에서나 작동합니다.

### 배경 드로우 목록 주의사항 — 맵 피커 플러그인 필독

`ImGui::GetBackgroundDrawList()`를 통해 클릭 가능한 마커를 그린다면(레이더/대형 맵 오버레이에서 일반적), 배경 드로우 목록에는 ImGui 창 백킹이 없습니다. 호스트의 히트 테스트가 `ctx->Windows`를 순회하여 커서 아래에서 아무것도 찾지 못하고 클릭-스루를 다시 활성화합니다 — 마커는 보이지만 클릭할 수 없습니다.

수정 방법: 피커 영역을 덮는 실제 ImGui 창을 열고 그 안에 `ImGui::InvisibleButton`을 넣으세요. 창이 호스트가 히트 테스트하는 것이고, InvisibleButton이 클릭 감지를 위한 `ImGui::IsItemClicked()`를 제공합니다. 스케치:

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

// ImGui::GetForegroundDrawList() (또는 GetWindowDrawList())를 통해 마커를 그립니다:
ImDrawList* dl = ImGui::GetForegroundDrawList();
ctx()->Terrain.EnumerateTgtLocations([&](const auto& tgt) {
    float sx, sy;
    if (ctx()->Render.GridToLargeMap(tgt.X, tgt.Y, 0.f, sx, sy)) {
        ImVec2 mp = ImGui::GetMousePos();
        bool hovered = std::hypot(mp.x - sx, mp.y - sy) < 12.f;
        dl->AddCircleFilled({sx, sy}, 8.f, hovered ? 0xFF00FFFF : 0xFFFFFF00);
        if (clickedThisFrame && hovered) {
            // 사용자가 이 POI를 선택함
        }
    }
    return true;
});
ImGui::End();
```

피커 영역만 덮는 작은 창도 동일하게 작동합니다 — 호스트는 크기가 아니라 커서 아래에 창이 있는지만 확인합니다.

### 실제 예제 — 맵에서 POI 추가

```cpp
class RadarPlugin : public PluginSDK::Plugin {
    bool m_pickerMode = false;

    void DrawUI() override {
        if (!ctx()->Game.IsInGame()) return;
        ImGui::SetCurrentContext((ImGuiContext*)ctx()->ImGuiContext);

        // 단축키 토글. 키보드는 캡처 상태와 관계없이 플러그인에 전달되므로,
        // 오버레이가 클릭-스루일 때도 작동합니다.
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
        // ... 피커 UI (ImGui::Begin + InvisibleButton 패턴은
        //     위의 배경 드로우 목록 주의사항을 참고하세요).
    }

    void OnDisable() override {
        // 이중 안전장치. 호스트도 비활성화 시 플래그를 지우지만,
        // 명시적인 정리는 OnDisable과 PluginManager 처리 사이에
        // 동기 프레임이 발생할 경우 상태를 일관되게 유지합니다.
        ctx()->Overlay.SetIncludeSleepingEntities(false);
        ctx()->Overlay.SetWantsOverlayInput     (false);
    }
};
```

### 정보 창: `PluginSDK::InfoWindow` (`PluginInfoWindow.h`)

정보를 보여 주는 창(카운터, 목록, 타이머)은 `ImGui::Begin` 대신 `PluginSDK::InfoWindow`로 그리세요(desktop 366+). 그러면 호스트가 자체 창과 같은 톱니바퀴 버튼을 붙여 줍니다: **창 고정**, **게임 오버레이 모드**(끄면 창이 게임 밖으로 나가 사용자의 화면 어디에나 둘 수 있습니다), **위치 초기화**, **닫기**. 호스트는 창의 위치와 크기를 게임 안과 밖에서 따로, 그리고 접힘 여부도 자체 파일에 플러그인 id와 창 id를 키로 기억하므로, 플러그인은 이 창의 위치를 따로 저장하지 않습니다. 이를 사용하는 플러그인에는 desktop 366이 필요합니다(`tools/plugin_publish/plugins.json`의 `min_host_version` 366).

```cpp
#include "../../POEFixer/plugin_sdk/PluginInfoWindow.h"

void DrawUI() override {
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
    if (!m_showList) return;
    PluginSDK::InfoWindowOptions o;
    o.id = "list";                            // 고정값: [A-Za-z0-9_.-] 문자 1~48자
    o.title = "Skill DPS";                    // ImGuiWindowFlags_NoTitleBar 창에는 nullptr
    o.flags = ImGuiWindowFlags_AlwaysAutoResize;
    o.defaultPos = ImVec2(40, 200);
    o.legacyPos = ImVec2(m_oldX, m_oldY);     // 이전에 저장해 둔 위치: 호스트 저장소를 한 번만 채웁니다
    ImGui::SetNextWindowBgAlpha(0.8f);        // 창 수준 스타일은 창 앞에 둡니다...
    {
        PluginSDK::InfoWindow window(ctx()->Overlay, o, &m_showList);   // 닫기는 m_showList를 해제합니다
        if (window) ImGui::Text("...");
    }                                         // ...창은 여기서 끝납니다: 스타일은 이 지점 뒤에서 pop 하세요
    if (!m_showList) SaveSettings();
}
```

규칙:

- `DrawUI`에서만 호출하세요. 창이 닫혀 있거나 접혀 있거나 이번 프레임에 표시되지 않으면 아무것도 그리지 않습니다.
- 이 창에 `SetNextWindowPos`나 `SetNextWindowCollapsed`를 호출하지 마세요. `SetNextWindowSize`는 `AlwaysAutoResize` / `NoResize` 창에만 사용하세요. 나머지는 호스트가 관리합니다.
- 창 수준 스타일(`PushStyleVar`, `PushStyleColor`, `SetNextWindowBgAlpha`, `SetNextWindowSizeConstraints`)은 창 앞에서 설정하고 창이 끝난 뒤에 되돌리세요. 그 사이에서는 하지 마세요. 게임 밖에서는 창이 다른 ImGui 컨텍스트에 그려집니다. 창이 열려 있는 동안 호스트가 플러그인을 그 컨텍스트에 연결하고(`ctx()->ImGuiContext`도 따라갑니다), 끝나면 다시 원래대로 연결합니다.
- 창 안에서는 그 창에만 그리고(`GetForegroundDrawList()` 사용 금지), `ImGui::GetIO().MousePos`를 게임 화면의 위치와 비교하는 것은 `window.Detached()`가 false인 동안에만 하세요.
- 게임 안의 클릭-스루 플래그(`NoInputs`, 또는 설정이 닫혀 있는 동안의 `NoMove`)는 그대로 두세요. 호스트는 창이 게임 밖에 있는 동안에만 이를 해제합니다.
- 366보다 오래된 호스트에서는 같은 코드가 `legacyPos` / `defaultPos`에 일반 ImGui 창을 그리며, 톱니바퀴는 없습니다.

### 수명주기 및 집계

- 모든 요청은 **멱등적**입니다 — `Set(true)`를 연속으로 두 번 호출하면 두 번째는 no-op이며, 카운터가 두 배로 증가하지 않습니다.
- 모든 요청은 호스트의 자체 상태 및 다른 모든 플러그인의 요청과 **OR-집계**됩니다. 여러 플러그인이 동시에 피커 모드여도 공존할 수 있습니다.
- 호스트는 플러그인이 비활성화될 때(Plugins 탭을 통해, 충돌로 인한 비활성화, 또는 종료) 플러그인의 모든 플래그를 **자동으로 지웁니다**. 프레임 중간의 충돌이 오버레이를 캡처 모드에 영구적으로 고착시키지 않습니다 — 하지만 잘 작동하는 플러그인은 여전히 켜기/끄기 호출을 짝지어서 그 사이에 다른 플러그인과 게임이 반응성을 유지할 수 있도록 합니다.
- **레이턴시:** Set 호출은 플래그를 동기적으로 업데이트하지만, 실질적인 동작 변경은 다음 호스트 프레임(오버레이 입력) 또는 다음 GameClient 워커 틱(엔티티 필터, 엔티티 스캔, 보관함 오브젝트 목록)에 나타납니다. 서브-프레임으로 관찰할 수 없습니다.
- 모든 메서드는 **어느 스레드에서나 안전하게 호출**할 수 있습니다.

### 컨트롤러 출력 (`ctx()->Gamepad`)

플러그인은 호스트의 AutoPot과 Hotkeys처럼 게임 자체 컨트롤러의 버튼을 누를 수 있습니다(desktop 366+). 호스트는 게임이 선택한 컨트롤러(XInput 또는 지원되는 네이티브 입력)에서 플레이어가 누르는 입력에 그 누름을 더합니다. 가상 컨트롤러나 드라이버는 설치하지 않으며, 누름은 게임이 컨트롤러 모드이고 게임 자체 창이 앞에 있는 동안에만 게임에 전달됩니다.

```cpp
void OnEnable(bool) override {
    if (ctx()->Gamepad.IsSupported()) ctx()->Gamepad.RequestOutput(true);   // 기능이 켜져 있는 동안
}

// DrawUI가 아니라 자체 워커 스레드에서 호출하세요: Pulse는 수백 밀리초 동안 블록될 수 있습니다.
void Press() {
    if (ctx()->Game.IsHostAutomationActive()) return;
    if (!ctx()->Gamepad.GetState().Ready()) return;   // 예: KeyboardMode 또는 NotInFront: 다른 창에 포커스가 있음
    switch (ctx()->Gamepad.Pulse(PluginSDK::GamepadButton::X, 120)) {
    case PluginSDK::GamepadPulseResult::Admitted: break;   // 게임으로 전달되는 중
    case PluginSDK::GamepadPulseResult::Refused:  break;   // 지금은 안 됨, 아무것도 눌리지 않음: 나중에 다시 시도
    default: break;                                        // NotRequested, HostAutomation, NotEnabled, ...
    }
}

void OnDisable() override {
    ctx()->Gamepad.Cancel();                 // 아직 눌려 있는 버튼을 모두 놓음
    ctx()->Gamepad.RequestOutput(false);
}
```

규칙:

- **먼저 요청하세요.** 누를 때마다가 아니라 누르는 기능이 켜져 있는 동안 `RequestOutput(true)`를 호출하세요: 호스트는 무언가(이 플러그인, AutoPot 또는 Hotkeys)가 요청하는 동안에만 게임의 컨트롤러에 연결하고, 마지막 요청이 멈추면 연결을 해제합니다. 요청이 없으면 `Pulse`는 `NotRequested`를 반환합니다. `RequestOutput(false)`는 요청을 철회하고 플러그인이 아직 누르고 있는 버튼을 놓습니다. 플러그인이 비활성화되거나 언로드되거나 충돌하면 호스트가 그 요청을 삭제합니다. 첫 요청 시 플러그인은 16개의 출력 슬롯 중 하나를 받으며, 그 슬롯은 철회한 후에도 플러그인이 비활성화되거나 언로드될 때까지 그 플러그인의 것으로 유지됩니다. 빈 슬롯이 없으면 `RequestOutput(true)`가 `false`를 반환합니다(나중에 다시 시도하세요).
- **누름은 저절로 끝납니다.** `Pulse(button, holdMs, holdLeftTrigger)`는 버튼을 `holdMs`(100–9950 ms) 동안 누르고 있다가 놓습니다. `holdLeftTrigger`는 같은 시간 동안 LT를 누르고 있습니다(LT + 버튼 조합). `Cancel()`은 이 플러그인의 누름이 아직 누르고 있는 모든 버튼을 놓으며, 다른 플러그인이나 호스트의 누름은 절대 놓지 않습니다.
- **반복 간격.** 같은 버튼은 누름이 수락된 뒤 그 유지 시간에 약 100 ms를 더한 시점부터 다시 누를 수 있으므로, 한 버튼은 최소 200 ms 간격으로만 반복됩니다. 그보다 이른 누름은 `GetState().Status`가 `Ready`인 동안 `Refused`를 반환합니다. 이 간격은 이 플러그인만의 것입니다.
- **누르고 있는 버튼은 합쳐집니다.** 이 플러그인이 누르고 있는 버튼은 플레이어, AutoPot, Hotkeys 또는 다른 플러그인이 누른 같은 버튼과 합쳐집니다: 그 버튼을 누르고 있는 동안에는 그들이 그 버튼을 눌러도 게임에서 새로운 누름이 생기지 않습니다. 버튼은 게임에 필요한 동안만 누르고 있도록 하세요.
- **`Refused`는 안전하게 재시도할 수 있습니다**: 아무것도 눌리지 않았습니다. `Admitted`는 누름이 게임에 전달되었다는 뜻이지, 게임이 그것을 읽었다는 뜻은 아닙니다.
- **호스트 자동화 중에는 누를 수 없습니다.** 호스트 자동화가 게임 입력을 제어하는 동안(`ctx()->Game.IsHostAutomationActive()`) `Pulse`는 `HostAutomation`을 반환하며, 자동화가 시작될 때 이 플러그인이 아직 누르고 있던 누름은 놓아집니다.
- **스레드.** 모든 호출은 스레드 안전합니다. `Pulse`와 `Cancel`은 자체 워커 스레드에서 호출하고, `DrawUI`에서는 절대 호출하지 마세요.
- **게임의 입력 모드.** `GetState().ControllerUi`는 게임이 컨트롤러 UI를 표시하는 동안 `1`, 마우스와 키보드 UI에서는 `0`, 게임 밖에서는 `-1`입니다. 마우스와 키보드 모드에서는 상태가 `KeyboardMode`이며 누름이 거부됩니다: 그때는 자체 키와 클릭을 보내세요.
- **상태 값**: `Idle`(출력을 요청하는 것이 없음), `WaitingForGame`, `NoController`(게임에 선택된 컨트롤러가 없음), `KeyboardMode`, `Ready`(지금 누름이 게임에 전달될 수 있음), `NotInFront`(POEFixer 자체 메뉴 창을 포함해 다른 창에 포커스가 있음: 누름이 거부됨), `UnsupportedBuild`, `Busy`(일시적으로 사용 중이며 저절로 끝남: 호스트가 아직 게임을 확인하고 있거나 컨트롤러 출력 변경을 마무리하는 중이거나, 다른 POEFixer가 게임의 컨트롤러 출력을 소유함), `Error`(저절로 복구됨), `UnsupportedController`(374보다 오래된 호스트에서만: 선택된 컨트롤러가 XInput이 아니었음), `ForeignHook`(다른 도구가 컨트롤러 입력을 변경함), `IncompatibleBridge`(게임을 다시 시작하세요), `Unsupported`(366보다 오래된 호스트). `GetState().Port`는 `Ready` 또는 `NotInFront`인 동안 게임이 읽는 XInput 사용자 인덱스이며, 그 외에는 `-1`입니다. `ctx()->Game.IsForeground()`는 POEFixer 자체 창도 게임으로 간주합니다. 컨트롤러 누름에는 `GetState().Ready()`를 기준으로 하세요.

네이티브 컨트롤러에는 XInput 인덱스가 없으므로 출력이 준비되어도 `GetState().Port`는 `-1`입니다. 준비 여부는 `Port`가 아니라 `GetState().Ready()` 또는 `Status`로 확인하세요. 네이티브 지원 여부는 호스트와 게임 버전에 따라 달라집니다.
- **버튼**: `A`, `B`, `X`, `Y`, `Start`, `Back`, `DPadUp`, `DPadDown`, `DPadLeft`, `DPadRight`, `LB`, `RB`, `LS`, `RS`(스틱 클릭), `LT`, `RT`(트리거, 끝까지 누름). Guide 버튼은 보낼 수 없으며 스틱은 절대 움직이지 않습니다.
- 366보다 오래된 호스트에서는 `IsSupported()`가 false이고, `RequestOutput`은 false를 반환하며, `Pulse`는 `Unsupported`를 반환하고, `GetState().Status`는 `Unsupported`입니다. 누르는 플러그인에는 `min_host_version` 366이 필요합니다(`tools/plugin_publish/plugins.json`).

---

## 14. Prices — 호스트 로드 아이템 가격 정보

호스트는 백그라운드 스레드에서 시장 가격을 로드하고 `ctx()->Prices`를 통해 모든 플러그인에 제공합니다. 플러그인은 직접 가격을 가져오지 **않습니다** — 내장 레이더, 호스트 오버레이, 모든 플러그인이 하나의 가격 데이터베이스를 공유합니다.

- **가격 출처**(기본값 poe.ninja, 또는 poe2scout)와 **리그**는 사용자가 **구성 → 설정 → 가격**에서 선택합니다. 플러그인은 항상 이 선택을 읽으며, 직접 선택하지 않습니다.
- 가격은 **프로그램이 실행되는 동안 갱신됩니다**: 약 한 시간마다, 로드에 실패한 후, 그리고 사용자가 다른 출처나 리그를 선택하면 즉시 갱신됩니다. `ctx()->Prices.GetRevision()`이 바뀌면 보관 중인 가격을 모두 버리세요. 세션 내내 가격을 보관하지 마세요.
- 모든 가격은 **Chaos 단위**입니다. 해당 단위로 표시하려면 `GetRates()`가 Divine/Exalted 환율을 제공합니다.

### 가격 조회

```cpp
PluginSDK::PriceResult p = ctx()->Prices.LookupPrice("Divine Orb");
if (p.found) {
    ctx()->Log.Info(("Divine Orb = " + std::to_string(p.chaos) + "c").c_str());
    // p.category — 매칭된 카테고리 (currency, fragments, runes,
    // …, 또는 고유 아이템 카테고리). currency vs. unique 분기에 유용합니다.
}
```

`LookupPrice`는 아이템의 **표시 이름**(통화 이름, 고유 이름, 또는 기본 유형)을 받아 로드된 모든 카테고리에 걸쳐 퍼지 호스트 측 매칭을 수행합니다. 미스는 모든 가격이 0인 `found == false`를 반환합니다.

| `PriceResult` 필드 | 타입 | 의미 |
|---|---|---|
| `found`    | `bool`        | 가격이 매칭됨 |
| `chaos`    | `float`       | Chaos Orb 기준 가격 (표준 단위) |
| `divine`   | `float`       | Divine Orb 기준 동일 가격 |
| `exalt`    | `float`       | Exalted Orb 기준 동일 가격 |
| `category` | `std::string` | 매칭된 카테고리 (currency / fragments / runes / … / 고유 카테고리) |

### 아이템 조회 (`LookupPriceByItem`)

`LookupPrice`는 이름을 매칭하므로 그 답은 전달하는 이름에 따라 달라집니다: 영어 이름은 항상 동작하지만, 게임에서 읽은 기본 유형 이름은 게임 언어로 제공됩니다(§8). `LookupPriceByItem`(desktop 371+)은 아이템 자체를 정체성(희귀도, 고유 이름, 기본 아이템 경로)으로 조회하므로 모든 게임 언어에서 같은 가격을 반환합니다. 미확인 고유 아이템은 아트를 기준으로 가격이 책정됩니다.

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

- `item`은 아이템 엔티티 주소입니다: 인벤토리 아이템의 `Address`, 또는 바닥에 있는 WorldItem 엔티티의 `Address`(호스트가 그 안의 아이템을 읽습니다).
- `englishName`(선택)은 가격을 조회할 때 쓴 영어 이름을 받으며, 아이템에 가격이 없을 때도 받습니다. 직접 만든 영어 아이템 목록과 맞춰 보거나, 게임 언어에 따라 바뀌지 않는 캐시 키로 사용하세요.
- 호출할 때마다 호출한 스레드에서 게임 메모리로부터 아이템을 다시 읽습니다. 매 프레임 호출하지 말고 아이템마다 한 번 호출한 뒤 영어 이름을 엔티티 id별로 캐시하세요.
- 영어 이름과 함께 `found == false`: 아이템은 알려져 있지만 가격이 없습니다. `""`와 함께 `found == false`: 아이템을 읽을 수 없었습니다(예: 더 이상 그곳에 없음).
- 371보다 오래된 호스트에서는 `CanLookupByItem()`이 `false`이고 `LookupPriceByItem`은 `found == false`와 `""`로 답합니다: 거기서는 이름으로 가격을 조회하세요.

### 환율 및 로드 상태

```cpp
PluginSDK::PriceRates  r = ctx()->Prices.GetRates();   // divineInChaos, exaltedInChaos
PluginSDK::PriceStatus s = ctx()->Prices.GetStatus();
if (!s.loaded) {
    // 아직 준비되지 않음 (로딩 중이거나 모든 카테고리가 실패한 경우).
    // s.catsOk / s.catsPending / s.catsFailed는 로더가 얼마나 진행됐는지 보여줍니다.
}
```

`GetStatus().loaded`는 가격을 표시하기 전에 확인할 게이트입니다 — 환율 및 최소 첫 번째 카테고리가 도착했을 때만 true로 전환됩니다. 그 전까지는 0 대신 "가격 로딩 중..." 상태를 렌더링하세요.

---

## 15. Runeshape 장치

`ctx()->Runeshape`은 호스트가 현재 지역에서 해결한 **Expedition2Encounter**("Runeshape") 장치와 각 레시피가 부여할 보상을 노출합니다. 호스트가 장치 체인 탐색 및 오프라인 레시피 매칭을 수행하므로 플러그인은 결과만 읽으면 됩니다. 이것이 내장 레이더의 보상 태그와 NinjaPricer의 Runeshape 창을 구동합니다 — 서드파티 플러그인도 동일한 데이터를 렌더링할 수 있습니다.

```cpp
for (const PluginSDK::Runeshape& rs : ctx()->Runeshape.Runeshapes()) {
    // rs.color는 각 장치에 고유한 색상을 부여합니다 (그룹화/색상 지정에 활용).
    // rs.bestIndex는 가장 높은 가격의 보상 인덱스입니다 (없으면 -1).
    for (const PluginSDK::RuneshapeReward& rw : ctx()->Runeshape.Rewards(rs.entityId)) {
        if (rw.priced)
            ctx()->Log.Info((rw.name + " x" + std::to_string(rw.count) +
                             " = " + std::to_string(rw.totalChaos) + "c").c_str());
        if (rw.propagatingCount > 0)   // 0.5.4: 다음 remnant로 이어지는 룬(들)
            ctx()->Log.Info(("  propagates: " + rw.propagatingRunes).c_str());
    }
}
```

| `Runeshape` 필드 | 타입 | 의미 |
|---|---|---|
| `entityId`    | `uint64_t`    | 장치 엔티티 id — `Rewards()`에 전달 |
| `color`       | `uint32_t`    | 장치별 고정 패킹 RGBA (그룹화/색상 지정용) |
| `isUnique`    | `bool`        | 장치가 고유 아이템 레시피를 제공함 |
| `holeCount`   | `int`         | 앵커의 룬 홀 수 |
| `anchorName`  | `std::string` | 앵커 룬 이름 |
| `rewardCount` | `int`         | 보상 슬롯 수 |
| `bestIndex`   | `int`         | `totalChaos`가 가장 높은 보상의 인덱스, 없으면 `-1` |
| `propagatingSlots` | `std::vector<int>` | 룬이 다음 remnant로 **전달**되는 룬 홀 슬롯 인덱스(들) (0.5.4 이월); 보통 1, 가끔 2 |

| `RuneshapeReward` 필드 | 타입 | 의미 |
|---|---|---|
| `name`       | `std::string` | 보상 아이템 이름 |
| `count`      | `int`         | 지급 수량 |
| `unitChaos`  | `float`       | 단위당 Chaos 가격 (Prices 서비스에서) |
| `totalChaos` | `float`       | `unitChaos × count` |
| `priced`     | `bool`        | 이 보상의 가격을 찾음 |
| `propagatingRunes`   | `std::string` | 이 레시피의 전달 슬롯(들)에 있는 룬(들) — 레시피 완료 시 이월되는 것; 예: `"Power"` 또는 `"Cold, Time"`; 레시피가 해당 슬롯을 포함하지 않으면 빈 값 |
| `propagatingCount`   | `int`         | 이 보상의 전달되는 룬 수 |
| `propagatingHasRare` | `bool`        | 전달되는 룬 중 하나 이상이 레어("보라색"/고가)임 |

보상 가격은 동일한 `ctx()->Prices` 데이터베이스에서 가져오므로, 가격 미확인 보상(`priced == false`)은 보통 가격이 아직 로드되지 않았거나 가격 출처에 해당 아이템이 없음을 의미합니다.

**룬 전달 (0.5.4).** 각 remnant는 무작위로 하나의 룬 *슬롯*을 선택하며 해당 룬이 다음 remnant로 **이월**됩니다 (게임 내 Runeshape Combinations 목록의 금색 왕관 하이라이트). `Runeshape::propagatingSlots`는 원시 슬롯 목록입니다; 슬롯 *위치*이므로 이월되는 룬은 레시피마다 다르며, `RuneshapeReward::propagatingRunes`가 보상별로 이를 해결합니다. 이것이 NinjaPricer의 노란 슬롯 점과 보상별 마커를 구동합니다.

---

## 16. 아틀라스 패널 데이터

`ctx()->Atlas`는 라이브 **엔드게임 아틀라스** 패널을 노출합니다 — 맵 노드, 앵커별 인접 관계, 현재 Rite 선택, 원시 적격성 가중치 — 모두 GameLibrary의 아틀라스 오프셋을 통해 호스트 측에서 읽습니다. 이것이 내장 아틀라스 오버레이와 참조 플러그인 **ForetoldRewards**를 구동합니다. 모든 것은 `GetPanel()`에서 시작합니다: `0`은 아틀라스 UI가 구성되지 않았음을 의미합니다(게임 밖 / 패널 닫힘).

```cpp
if (!ctx()->Atlas.GetPanel()) return;                     // atlas UI absent
for (const PluginSDK::AtlasNode& n : ctx()->Atlas.Nodes()) {
    // n.gridX / n.gridY are stable per map; n.marker / n.mapState carry UI state.
    std::string name = ctx()->Atlas.GetNodeName(n.uiAddress);  // resolve lazily
}
uint32_t seed = ctx()->Atlas.GetLineSeed();               // 0 = no Rite line
```

| 메서드 | 반환 | 목적 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | 아틀라스 패널 주소; `0` = 패널 없음 |
| `Nodes(detail)` | `std::vector<AtlasNode>` | 모든 아틀라스 노드(`gridX/Y`, `uiAddress`, `marker`, `flags`, `biome`, `mapState`); 기본 `detail`은 이름을 건너뜀 — `GetNodeName()`으로 해석 |
| `Connections()` | `std::vector<AtlasConnection>` | 앵커별 인접 관계(`x/y` + 최대 5개의 `neighbors`); 뷰포트에 따라 달라짐 |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `which=0` 공개된 Rite 라인 맵, `which=1` 선택된 앵커(선택 순서대로) |
| `GetLineSeed()` | `uint32_t` | Rite 보상 선택 시드; `0` = Rite 라인 없음 / 패널 없음 |
| `Weights()` | `std::vector<AtlasWeight>` | 원시 적격성 가중치 행(`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | 노드의 `uiAddress`에 대한 표시 이름(해석 안 되면 `""`) |

값으로 전달되는 `AtlasServiceAbi`는 동결되었습니다(그 뒤에 다른 HostAbi 멤버가 추가되었기 때문). 따라서 향후의 아틀라스 읽기는 반드시 새로운 HostAbi tail 함수로 추가해야 하며 — 절대 새로운 `AtlasServiceAbi` 멤버로 추가해서는 안 됩니다.

---

## 17. Sekhema 트라이얼 데이터

`ctx()->Sekhema`는 **Trial of the Sekhemas** 층 맵 데이터를 노출합니다 — 정적 방 그래프, 현재 런의 선택, 각 방의 콘텐츠 FK 행 — 그리고 트라이얼 방에 필요한 StateMachine 플래그 읽기도 제공합니다. 그래프 호출은 트라이얼 패널 UI 주소를 명시적으로 받습니다: `GetPanel()`(게임이 창들 사이 어디에 두든 호스트가 패널을 직접 찾습니다)에서 시작하거나, 저렴한 `ProbeFloor()`로 사전 필터링한 자체 UI 트리 BFS를 실행하세요. 이것이 참조 플러그인 **SekhemaHelper**를 구동합니다.

```cpp
uintptr_t panel = ctx()->Sekhema.GetPanel();
if (!panel) return;                                       // not on a trial floor
PluginSDK::SekhemaFloor floor = ctx()->Sekhema.GetFloor(panel);
for (const PluginSDK::SekhemaRoom& r : ctx()->Sekhema.Rooms(panel)) {
    bool chosen = r.layer < (int)floor.choices.size() && floor.choices[r.layer] == r.index;
    // r.connections lists the room indices in the NEXT layer
}
```

| 메서드 | 반환 | 목적 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | 호스트가 해석한 트라이얼 패널; `0` = 없음 / 컨트롤러 모드 / 게임 밖 |
| `ProbeFloor(uiAddress)` | `int` | `uiAddress`에 있는 FloorData의 레이어 수, `0` = 트라이얼 층이 아님(저렴한 BFS 사전 필터) |
| `GetFloor(panel)` | `SekhemaFloor` | 층 헤더: `layerCount`, `roomCounts`, `choices`(레이어별 선택 인덱스, `0xFF`=없음), `counter` |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | `(layer, index)` 순서의 정적 방 그래프; 각 방은 다음 레이어로의 `connections`를 가짐 |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | 방별 콘텐츠 FK 행을 `rowId` / `rowName`으로 해석한 것(`tablePath`로 디스패치) |
| `GetRoomUsedFlag(sm)` | `int` | StateMachine 사용됨/닫힘 플래그: `1`=사용됨, `0`=활성, `-1`=읽기 불가 |
| `GetStateMachineValue(sm, i, out)` | `bool` | shared-state 값 하나(정의 순서로 `define_shared_state` 항목당 8바이트) |
| `GetUiStringId(uiAddress)` | `std::string` | 요소에 표시되는 텍스트. `Ui.GetText`와 같은 필드이며 255바이트에서 잘림. 트라이얼 HUD의 숫자도 이런 텍스트임 |

---

## 18. 설정 영구 저장

규칙: `<plugin directory>/config/settings.json`. `Directory()`는 플러그인 폴더의 절대 UTF-8 경로를 반환합니다. 파일 작업에는 `DirectoryPath()`(UTF-8 안전한 `std::filesystem::path` — §3 참고)를 사용하세요.

사소한 설정의 경우, 직접 작성한 JSON writer가 잘 작동하며 DLL을 자체 완결적으로 유지합니다. 작동 예시는 `Plugins/Radar/src/RadarSettings.h`를 참고하세요. 스켈레톤:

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

// 플러그인 안에서 — Directory()가 아니라 DirectoryPath()(UTF-8 안전한 fs::path)를 전달하세요:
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

구조화된 데이터(중첩 객체, 배열)의 경우 플러그인 폴더에 실제 JSON 라이브러리를 벤더링하세요. 호스트는 선택을 강제하지 않습니다.

`SaveSettings`는 주기적(~60초) 및 비활성화 시 호출됩니다; 직접 호출할 필요는 없습니다.

---

## 19. 로깅

```cpp
ctx()->Log.Debug("verbose detail");
ctx()->Log.Info ("normal status");
ctx()->Log.Warn ("something unexpected");
ctx()->Log.Error("operation failed");
ctx()->Log.Log  ("custom-level", "message");
```

네 가지 레벨 모두 호스트의 중앙 로거로 라우팅됩니다. 메시지는 호스트의 Logs 탭과 디스크의 로그 파일에 표시됩니다. 호출 전에 직접 포맷하세요; 호스트는 printf 스타일 가변 인자를 받지 않습니다.

내부적으로 편의 메서드는 `"Debug"`, `"Info"`, `"Warning"`, `"Error"` 문자열을 내보냅니다(`Warn`은 `"Warning"`에 매핑됨). 호스트 브리지는 대소문자를 구분하지 않고 매칭하므로 `Log("warn", "msg")`를 호출하는 플러그인도 올바르게 라우팅됩니다 — 하지만 편의 메서드가 더 명확합니다.

---

## 20. 메모리 (파워 유저용)

직접 메모리 프리미티브입니다. 가능하면 **상위 레벨 서비스를 우선 사용**하세요 — 이들은 오프셋을 이해하고, ABI 변경을 처리하며, SEH 안전합니다. 직접 메모리 읽기는 필요한 것에 대한 상위 레벨 호출이 없을 때만 적절합니다.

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

이들에 자주 손을 뻗는 자신을 발견한다면, 필요한 데이터가 상위 레벨 서비스에 속해야 하는지 자문하세요.

---

## 21. 브리지 / SEH 안전성

호스트와 플러그인 간의 모든 DLL 간 호출은 호스트 측에서 `__try / __except` 블록 내에서 실행됩니다. SDK 호출 내에서 오래된 포인터를 역참조하거나, 0으로 나누거나, 그 외 다른 방식으로 폴트를 일으키는 잘못된 플러그인은 로그된 오류를 받습니다 — 호스트 프로세스는 **충돌하지 않으며**, 게임은 계속 실행되고, 사용자는 다른 플러그인을 계속 사용할 수 있습니다.

그렇다고 플러그인이 부주의해도 된다는 의미는 아닙니다. SEH는 증상을 잡지, 원인을 잡지 않습니다. 플러그인이 매 프레임 폴트를 일으키면 사용자는 오류 로그의 홍수를 보게 되고, 데이터는 사실상 사용 불가능합니다. SDK 호출에서 null 반환을 처리하고, 컴포넌트 데이터의 `Valid` 플래그를 확인하고, `uintptr_t` 주소를 직접 역참조하지 마세요 — 이미 RPM을 적절히 감싸는 `ComponentsService` / `Ui` / `Memory` 호출을 통해 전달하세요.

호스트는 버그가 있는 플러그인은 다룰 수 있습니다. 하지만 멈춘 플러그인 DLL은 다룰 수 없습니다 — 100ms가 걸리는 `DrawSettings`는 전체 UI 스레드를 차단합니다. 프레임당 작업을 가볍게 유지하세요.

---

## 22. 흔한 함정

플러그인 작성자가 처음 통합할 때 부딪히는 짧은 목록입니다. 대부분 위에서 인라인으로 문서화되어 있지만, 여기에 체크리스트로 모았습니다.

1. **`OnAreaChange`는 보행 가능 그리드가 재파싱되기 전에 발생합니다.** 이벤트에서 `WalkableGridHandle`을 새로 고치지 마세요 — `DrawUI`에서 프레임마다 폴링하고 `Data()`가 변경되면 교체하세요. (§11)
2. **`Entity::Zone`은 로컬 플레이어에 대해 항상 `None`입니다.** 이는 플레이어로부터의 거리 분류이므로, 정의상 플레이어는 거리 0에 있습니다. 플레이어 정보 표시에 노출하지 마세요.
3. **`Components.ReadMods()`는 요약 플래그만 반환합니다 — 모드 목록 없음.** 종류별 모드 목록은 `Inventory.ReadItemMods(entityAddr)`를 호출하세요. (§8)
4. **땅에 드롭된 아이템은 `EntitySubtype`이 없을 수 있습니다.** 월드의 아이템을 필터링한다면, 더 좁은 subtype 체크보다 `EntityType == Item || EntityType == Chest`를 선호하세요.
5. **`Directory()`는 절대 경로를 반환합니다.** EXE 디렉터리를 직접 앞에 붙이지 마세요 — `EXEDIR\EXEDIR\Plugins\X`가 되어 설정 파일이 플러그인 폴더 밖에 저장됩니다.
6. **`ctx()`는 `const Context*`를 반환합니다.** `EventsService::Subscribe` 같은 변경 메서드는 `const_cast`가 필요합니다. 이는 의도적입니다 — 변경하지 않는 서비스는 실수로 변경할 수 없어야 합니다.
7. **`ImGui::SetCurrentContext`는 DLL별로 호출해야 합니다.** 플러그인 DLL은 기본적으로 자체 ImGui 상태를 가지므로, 그리기를 하는 모든 진입점(`OnEnable`, `DrawUI`, `DrawSettings`)에서 호출하세요. POEFixer 366부터는 호스트가 매번 `DrawUI`와 `DrawSettings` 직전에 컨텍스트를 대신 연결해 줍니다(`POEFIXER_PLUGIN_INFO`가 생성하는 `PluginSDK_BindImGui` 익스포트이며, 이를 받으려면 현재 SDK로 다시 빌드하세요). **메뉴를 별도 창으로 표시**를 켜면 `DrawUI`(게임 내 오버레이)와 `DrawSettings`(메뉴 창)는 호스트 프레임마다 한 번씩 **서로 다른 두 ImGui 컨텍스트**에서 실행됩니다. 두 곳 사이에서 `ImGui::GetFrameCount()` / `GetTime()` 값을 비교하거나 `ImGuiID` / 창 포인터를 유지하지 마세요. 또한 `DrawSettings` 안에서 `io.DisplaySize`를 게임 크기로 쓰지 말고 `ctx()->Game.GetScreenSize()`를 사용하세요. 366 이전에 빌드된 플러그인은 다시 연결되지 않습니다. **메뉴를 별도 창으로 표시**를 켜면 게임 내 오버레이가 실행되는 동안 해당 플러그인의 `DrawUI`가 호출되지 않으므로(탭에 그렇게 표시됩니다) 현재 SDK로 다시 빌드하세요.
8. **편의 헬퍼는 호출할 때마다 컴포넌트를 다시 읽습니다.** `GetHealthPercent(addr)`는 내부적으로 새로운 `ReadLife(addr)`를 수행합니다. 이전 호출에서 이미 `Life` 구조체를 가지고 있다면, 그 필드에 직접 접근하세요.

---

## 23. 서비스 빠른 참조

모든 서비스의 모든 공개 메서드에 대한 한 줄 요약입니다. 전체 타입 시그니처와 사용 노트는 위의 산문 섹션을 참고하세요.

### GameService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `GetSnapshot()` | `Snapshot` | 프레임별 전체 뷰, `Entities` 포함 |
| `GetSnapshot(entityType)` | `Snapshot` | 변환 전에 `EntityType`으로 `Entities`를 필터링하며 다른 스냅샷 필드는 계속 채움 |
| `GetState()` | `GameState` | 열거형: `InGame`, `Login`, `Loading` 등 |
| `IsAttached()` | `bool` | 게임 프로세스가 연결됨 |
| `IsInGame()` | `bool` | `State`가 `InGame`인지 여부 |
| `IsForeground()` | `bool` | 게임 창 또는 POEFixer 오버레이 창이 포커스를 가짐 |
| `IsMenuVisible()` | `bool` | POEFixer 자체 메뉴가 표시됨 |
| `IsOverlayMode()` | `bool` | 호스트가 오버레이(클릭-스루) 모드임 |
| `GetProcessId()` | `DWORD` | 게임 PID |
| `GetGameWindow()` | `HWND` | 게임 창 핸들 |
| `GetScreenSize()` | `ScreenSize` | `{Width, Height}` 부동소수점 값 |
| `GetGold()` | `int` | 캐릭터 골드 카운터(게임 밖에서는 `0`) |
| `GetAreaId()` | `std::string` | 현재 존의 원시 WorldArea id(Sekhemas 층 번호를 담고 있음) |
| `GetHiveblood(out)` | `bool` | Genesis 트리(Hiveblood) 리소스 → `out`; 구버전 호스트 / 게임 밖에서는 `false` |
| `GetAreaMods()` | `std::vector<AreaMod>` | 현재 맵의 지역 정보 패널 줄, `{statRowIndex, value, text, statId}`; `statId`로 매칭 (Stats.dat Id, 구버전 호스트에서는 빈 값); §6 참고 |
| `IsHostAutomationActive()` / `HasHostAutomationFlag()` | `bool` | 호스트 자동화가 게임 입력을 제어함: 자체 입력을 멈추세요(desktop 365+); §6 참고 |
| `EnumerateStashObjects()` / `HasStashObjects()` | `std::optional<std::vector<StashObject>>` | 지역의 보관함 및 길드 보관함 오브젝트, rank 2 먼저; `EntityScan::StashObjects` 필요; §6 참고 |
| `EnumerateStashTabs(domain)` / `HasStashTabs()` | `StashTabList` | 열려 있는 내 / 길드 보관함 패널의 탭: 이름, 사각형, 선택된 탭; §6 참고 |

### EntitiesService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `Enumerate(cb)` | — | 주변의 모든 엔티티를 방문 (중단하려면 `false` 반환) |
| `GetPlayer()` | `Entity` | 로컬 플레이어 엔티티 |
| `FindById(id)` | `std::optional<Entity>` | id로 엔티티 조회 |
| `GetWorldItemInner(addr)` | `std::optional<Entity>` | WorldItem 컨테이너의 내부 아이템 엔티티(바닥 아이템) |
| `Watch(id)` | — | `IsWatched`용으로 엔티티 ID에 표시함. 아무것도 고정하지 않음(§7) |
| `Unwatch(id)` | — | 표시 제거 |
| `IsWatched(id)` | `bool` | 호스트가 표시된 엔티티를 활성 상태로 본 적이 있음. 사라진 뒤에도 `true`로 남음 |
| `GetWatchedComponents(id)` | `std::optional<ComponentAddresses>` | 현재 목록에 있는 모든 엔티티의 컴포넌트 주소(watch 여부 무관). 목록에 없으면 `nullopt` |

### ComponentsService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `ReadLife / ReadRender / ReadPositioned / ReadTargetable / ReadChest / ReadShrine / ReadStack / ReadCharges / ReadPlayer / ReadAnimated / ReadTransitionable / ReadTriggerableBlockage / ReadMinimapIcon / ReadStateMachine / ReadBase / ReadMods / ReadStats / ReadBuffs / ReadActor / ReadNpc / ReadDiesAfterTime` | Component struct | 컴포넌트 타입당 하나씩, 총 21개의 리더 |
| `EnumerateBuffs(addr)` | `std::vector<Buff>` | 엔티티에 적용된 활성 버프 |
| `EnumerateActiveSkills(addr)` | `std::vector<ActiveSkill>` | `Actor` 컴포넌트로부터 얻는 스킬 목록 (ActiveSkill 필드 표는 §7 참고) |
| `EnumerateSkillStats(skillDetailsAddr)` | `std::vector<SkillStatEntry>` | 단 하나의 스킬에 대해 평가된 스탯 세트 (`{SetIndex, StatId, Value}`, `StatId` = Stats.dat 행 + 1) — 세트 0은 현재 컨텍스트이며 스킬 패널 DPS (691, ×100)를 포함; §7 참고 |
| `EnumerateStats(addr)` | `std::vector<StatEntry>` | 아이템 + 버프에서 비롯된 스탯 |
| `EnumerateItemMods(addr)` | `std::vector<Mod>` | `Mods` 컴포넌트로부터 도달 가능한 모드 |
| `EnumerateMonsterMods(ompAddr)` | `std::vector<MonsterMod>` | `ObjectMagicProperties` 컴포넌트(`Components.OMP`)의 몬스터 모드 — `Id` / `Name` / `Metadata` + `Hash16` / `Hash32`; 어떤 버프보다 먼저 스폰 시점에 감지 |
| `ReadGroundEffect(entityAddr)` | `GroundEffect` | `VisibleServerGroundEffect` 엔티티에서 지면 효과 유형 + 반경 — 엔티티 주소를 전달; `TypeId`로 매칭 (`ShockedGround`/`IgnitedGround`/…). 하나의 엔티티 경로를 공유하는 효과들을 구분함 |
| `GetHealthPercent / GetEsPercent / GetManaPercent` | `float` | 편의용 퍼센트(%) 헬퍼 |
| `IsAlive(addr)` | `bool` | `Health`가 0보다 큼 |
| `GetItemRarity(addr)` | `int` | `Mods` 컴포넌트에서 가져온 희귀도 |
| `IsItemIdentified(addr)` | `bool` | 감정 여부 플래그 |
| `GetStackCount(addr)` | `int` | 현재 스택 수 |
| `IsChestOpened(addr)` | `bool` | 상자 열림 플래그 |
| `GetPlayerName(addr)` | `std::string` | `Player` 컴포넌트에서 가져온 플레이어 이름 |
| `GetWorldPosition(renderAddr, x, y, z)` | `bool` | 월드 좌표용 편의 접근자 |

### InventoryService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `Scan(inventoryId)` | — | 호스트 측 재스캔 트리거 (`-1` = 전체) |
| `Get(inventoryId)` | `Inventory` | 인벤토리 하나, 아이템이 이미 채워진 상태 |
| `GetItems(inventoryId)` | `std::vector<InventoryItem>` | 아이템만 |
| `GetAll()` | `std::vector<Inventory>` | 스캔된 모든 인벤토리 |
| `GetName(inventoryId)` | `const char*` | 인벤토리 이름 (`"MainInventory1"`, `"Cursor1"` 등). 보관함 탭처럼 자체 이름이 없는 ID는 `"Inventory_<id>"` |
| `ReadItemRarity(addr)` | `int` | 엔티티별 희귀도 (WorldItem 컨테이너 자동 해결) |
| `ReadItemStackCount(addr)` | `int` | 엔티티별 스택 수 (WorldItem 컨테이너 자동 해결) |
| `ReadItemBaseTypeName(addr)` | `std::string` | 기본 유형 (현지화된 UTF-8), WorldItem 컨테이너 자동 해결 |
| `ReadItemUniqueName(addr)` | `std::string` | 고유 이름, 모든 게임 언어에서 영어(확인된 희귀 아이템의 무작위 이름 포함), WorldItem 컨테이너 자동 해결 |
| `ReadItemPath(addr)` | `std::string` | `Metadata/Items/...` 경로, WorldItem 컨테이너 자동 해결 |
| `ReadItemMods(addr)` | `ItemMods` | 요약 플래그 + 종류별 모드 벡터 5개, WorldItem 컨테이너 자동 해결 |
| `FormatStat(statKey, v0, v1)` | `std::string` | 호스트 `.csd` 포매터를 통해 스탯 키 + 값(들)의 게임 내 스타일 텍스트로 변환; 설명이 로드되기 전까지는 빈 문자열 반환 |
| `FormatStatLocalized(statKey, v0, v1, language)` | `std::string` | 같은 텍스트를 게임 언어로 반환 (`"Korean"`, `"ru"`, ...), UTF-8; 선택적인 다섯 번째 인수 `bool* pending`은 해당 언어 로드 중에 설정됨 (나중에 다시 요청); 알 수 없는 언어 또는 347 이전 호스트에서는 빈 문자열 |
| `ReadItemBaseStats(addr)` | `ItemBaseStats` | 기본 방어 수치 (계산된 에너지 실드; 기본 Ward/Armour/Evasion); Armour 컴포넌트 없이는 `Valid` false; WorldItem 컨테이너 자동 해결 |
| `ReadItemAggregatedStats(addr)` | `std::vector<std::pair<int,int>>` | 집계된 `{statId, value}` (결계석 아이템 희귀도 8103 / 무리 크기 8104 / 몬스터 희귀도 8105 / 몬스터 효과도 8106 / 결계석 드롭 확률 8107); WorldItem 컨테이너 자동 해결 |
| `ScanMerchantTabs()` | — | 불러온 각 상인 탭(`10100+`)을 게시된 상태로 유지: `Scan(PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST)` 다음 `Scan(-1)`; 보여 주는 동안 250–1000 ms마다(desktop 395+, §8) |
| `HasItemListing()` / `ReadItemListing(addr)` | `bool` / `ItemListing` | 아이템의 판매 등록: 노트, 그 안의 가격(종류, 금액, 통화 코드), 잠금 상태; `Status` 1 / -1 / -2(desktop 395+, §8) |
| `HasGrantedSkills()` / `ReadItemGrantedSkills(addr)` | `bool` / `GrantedSkillList` | 아이템이 부여하는 스킬: 각 젬의 경로, 게임 언어로 된 이름, 레벨; `Status` = 그 수, -1 또는 -2(desktop 395+, §8) |
| `HasUnveilOptions()` / `ReadUnveilOptions()` | `bool` / `UnveilOptionList` | 화면에 있는 The Well of Souls 제시 항목: 각 항목의 Mods.dat Id, HASH32, 레벨, 굴려진 값, 슬롯에 있는 아이템에 대한 티어와 그 아이템; `Status` = 그 수(0 = 화면에 없음), -1 또는 -2(desktop 396+, §8) |

### UiService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `Read(addr)` | `UiElement` | 요소 필드 (rect, 플래그, 자식 수) |
| `GetChildren(addr)` | `std::vector<uintptr_t>` | 자식 요소 주소 목록 |
| `GetChildAt(addr, index)` | `uintptr_t` | 인덱스로 단일 자식 조회 |
| `FollowPath(root, indices, count)` | `uintptr_t` | 알려진 인덱스 경로를 따라가기 |
| `IsVisible(addr)` | `bool` | 요소 자체의 표시 플래그. 조상의 플래그는 보지 않음(§9) |
| `GetStringId(addr)` | `std::string` | 요소에 표시되는 텍스트, 현지화된 UTF-8(`GetText`와 같은 필드) |
| `GetText(addr)` | `std::string` | 요소에 표시되는 텍스트, 현지화된 UTF-8 |
| `ComputeScreenRect(addr, x, y, w, h)` | `bool` | 최종 화면 공간 사각형 |
| `GetGameUiRoot()` | `uintptr_t` | 인게임 UI의 루트 |
| `GetUiRoot()` | `uintptr_t` | 최상위 UI 루트 |
| `GetCullValue()` | `int` | 호스트의 UI 컬링 임계값 |
| `FindPanelByStringId(parent, stringId)` | `uintptr_t` | 표시되는 텍스트가 `stringId`와 같은 `parent`의 첫 번째 직계 자식 |
| `GetControlName(addr)` / `HasControlNames()` | `std::string` | 언어와 무관한 컨트롤 이름, 없으면 `""` (desktop 365+); §9 참고 |
| `FindElements(root, text, match, maxDepth, visibleOnly, maxResults)` / `HasFindElements()` | `std::vector<uintptr_t>` | 컨트롤 이름, 접두사 또는 현지화된 텍스트로 하는 제한된 너비 우선 검색; §9 참고 |

### RenderService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `WorldToScreen(wx, wy, wz, sx, sy)` | `bool` | 원근 투영 |
| `GridToLargeMap(gx, gy, worldZ, sx, sy)` | `bool` | 대형 맵 오버레이로 투영 |
| `GridToMiniMap(gx, gy, worldZ, sx, sy)` | `bool` | 미니맵으로 투영 |
| `GetLargeMapTransform()` | `MapTransform` | 일괄 계산용으로 미리 곱해진 변환 |
| `GetMiniMapTransform()` | `MapTransform` | 동일하며, 미니맵용 |

### TerrainService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `GetWalkableGrid()` | `WalkableGridHandle` | 타일당 4비트 보행 가능 비트맵에 대한 RAII 핸들 |
| `GetHeightGrid()` | `HeightGridHandle` | 타일별 지형 높이에 대한 RAII 핸들 |
| `IsWalkable(gx, gy)` | `bool` | 패킹된 보행 가능 그리드의 셀 하나; `GetAreaRooms`가 없는 호스트는 잘못된 바이트를 읽음 (그곳에서는 `GetWalkableGrid()`를 디코딩) |
| `GetTerrainHeight(gx, gy)` | `float` | 월드 공간 Z 값 |
| `GetWorldToGridConvertor()` | `float` | 월드 → 그리드 변환 계수 |
| `EnumerateTgtLocations(cb)` | — | 현재 지역의 모든 TGT 인스턴스 방문 |
| `GetAreaRooms()` | `AreaRooms` | 레이더가 매칭하는 그대로의 지역 생성 방: `.arm` 경로, 타일 경계, 그리드 중심; `{Supported, Ready, Revision, Rooms}`; §11 참고 |
| `GetAreaRoomsRevision(&ready)` | `uint64_t` | 현재 방 목록의 리비전, 준비되지 않은 동안은 `0`; 0이 아닌 값은 다른 목록에 다시 쓰이지 않음; `GetAreaRooms()` 전에 하는 저렴한 확인 |
| `AreaRoom::Matches(pattern)` | `bool` | 레이더의 `RoomPattern` 규칙: 이름 전체, ASCII 대소문자 무시, `*`만 지원 |

### MemoryService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `Read(addr, buf, size)` | `bool` | 원시 RPM |
| `ReadString(addr)` | `std::string` | 널(NUL)로 끝나는 narrow 문자열 |
| `ReadWString(addr)` | `std::wstring` | 널(NUL)로 끝나는 wide 문자열 |
| `ReadStdWString(addr)` | `std::wstring` | 게임 측 `std::wstring` 컨테이너를 읽음 (SSO 처리) |
| `ReadStdVector(addr, elemSize, maxElems)` | `std::vector<uint8_t>` | 원시 바이트; 원하는 타입으로 재해석(reinterpret_cast) |
| `GetBaseAddress()` | `uintptr_t` | 게임 모듈 베이스 |
| `GetModuleSize()` | `uintptr_t` | 게임 모듈 크기 |
| `GetPatternAddress(name)` | `uintptr_t` | 이름 기반 패턴 조회 |

### LogService
| 메서드 | 목적 |
|---|---|
| `Debug / Info / Warn / Error(msg)` | 해당 레벨로 출력 |
| `Log(level, msg)` | 사용자 지정 레벨 문자열 |

### EventsService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `Subscribe(kind, cb)` | `Token` | 범용 디스패치 |
| `OnAreaChange / OnFrame / OnGameAttached / OnGameDetached(cb)` | `Token` | 한 줄짜리 구독 헬퍼 |
| `Unsubscribe(token)` | — | 구독 하나를 끝냄. 플러그인을 끄면 알림만 멈추고, 언로드하면 구독이 끝남(§12) |

### OverlayService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `SetIncludeSleepingEntities(enable)` | — | `EntitiesService.Enumerate`에서 `EntityState::Useless` 엔티티를 수신하도록 선택 |
| `SetWantsOverlayInput(enable)` | — | 오버레이가 클릭 통과 대신 마우스 클릭을 캡처하도록 요청 |
| `SetEntityScanFlags(flags)` / `HasEntityScanFlags()` | — | 호스트의 엔티티 스캔 확장(`EntityScan::IncludeSleeping`, `EntityScan::StashObjects`); desktop 365+ |
| `HasInfoWindows()`; `PluginSDK::InfoWindow` (`PluginInfoWindow.h`) | — | 호스트의 톱니바퀴 메뉴(고정, 게임 밖으로, 위치 초기화, 닫기)와 호스트가 기억하는 위치를 갖춘 정보 창; desktop 366+ |

모든 메서드는 멱등성이 있으며, 플러그인별로 적용되고, 호스트 + 다른 플러그인과 OR 집계되며, Disable/Unload 시 자동으로 초기화됩니다. 전체 패턴(맵 피커 플러그인의 백그라운드 드로우 리스트 주의사항 포함)은 섹션 13을 참고하세요.

### FlasksService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `GetFlask(slot)` | `std::optional<Flask>` | 벨트 슬롯별 생명/마나 플라스크 (0=생명, 1=마나); 범위 초과 또는 게임 외 시 `nullopt` |
| `GetCharm(slot)` | `std::optional<Charm>` | 벨트 슬롯별 장신구 (0..2); 범위 초과 또는 게임 외 시 `nullopt` |
| `AllFlasks()` | `std::vector<Flask>` | 빈 슬롯 포함 모든 플라스크 슬롯 (`FlaskSlotCount()` 항목) |
| `AllCharms()` | `std::vector<Charm>` | 빈 슬롯 포함 모든 장신구 슬롯 (`CharmSlotCount()` 항목) |
| `FlaskSlotCount()` | `int32_t` | 플라스크 슬롯 수 (POE2에서는 2) |
| `CharmSlotCount()` | `int32_t` | 장신구 슬롯 수 (POE2에서는 3) |

`Flask` / `Charm` 필드 테이블과 `PerUseEffective` 제한에 대해서는 섹션 8("플라스크 & 장신구")을 참고하세요.

### PricesService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `LookupPrice(name)` | `PriceResult` | 표시 이름으로 호스트 측 가격 퍼지 조회 (`found`, `chaos`, `divine`, `exalt`, `category`) |
| `LookupPriceByItem(item, &englishName)` | `PriceResult` | 아이템 정체성(희귀도, 고유 이름, 기본 경로)으로 조회한 가격으로 모든 게임 언어에서 같음; `englishName`(선택)은 조회에 쓴 영어 이름을 받음; 371보다 오래된 호스트에서는 `found == false`와 `""`; §14 참고 |
| `CanLookupByItem()` | `bool` | 호스트가 아이템을 정체성으로 가격 책정함 (desktop 371+) |
| `GetRates()` | `PriceRates` | 신성한 / 고귀한 → 카오스 변환율 |
| `GetStatus()` | `PriceStatus` | `loaded` 게이트 + 카테고리별 카운트 (`catsOk` / `catsPending` / `catsFailed`) |
| `GetRevision()` | `uint64_t` | 가격 스냅샷, 선택, 재정의의 리비전. 0이 아닌 리비전이 바뀌면 환산 비율이 그대로여도 가격 및 렌더링된 라벨 캐시를 무효화하세요. 이전 호스트가 선택적 콜백을 제공하지 않으면 `0`을 반환함 |

### RuneshapeService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `Runeshapes()` | `std::vector<Runeshape>` | 모든 해결된 Expedition2Encounter 장치 (id, color, anchor, `bestIndex`) |
| `Rewards(entityId)` | `std::vector<RuneshapeReward>` | 장치별 보상 슬롯, 각각 Prices 서비스를 통해 가격 책정 |

### AtlasService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | 아틀라스 패널 주소; `0` = 없음 |
| `Nodes(detail)` | `std::vector<AtlasNode>` | 모든 아틀라스 노드(그리드 좌표, `marker`, `mapState`) |
| `Connections()` | `std::vector<AtlasConnection>` | 앵커별 인접 관계(뷰포트에 따라 달라짐) |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `0` = 공개된 Rite 라인 맵, `1` = 선택된 앵커 |
| `GetLineSeed()` | `uint32_t` | Rite 보상 선택 시드(`0` = 없음) |
| `Weights()` | `std::vector<AtlasWeight>` | 원시 적격성 가중치 행(`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | 노드 표시 이름(해석 안 되면 `""`) |

### SekhemaService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | 호스트가 해석한 트라이얼 패널; `0` = 없음 |
| `ProbeFloor(uiAddress)` | `int` | FloorData의 레이어 수(`0` = 트라이얼 층이 아님); 저렴한 사전 필터 |
| `GetFloor(panel)` | `SekhemaFloor` | 층 헤더(`layerCount`, `roomCounts`, `choices`, `counter`) |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | `(layer, index)` 순서의 정적 방 그래프 |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | 방별 콘텐츠 FK 행(`rowId` / `rowName`) |
| `GetRoomUsedFlag(sm)` | `int` | `1`=사용됨, `0`=활성, `-1`=읽기 불가 |
| `GetStateMachineValue(sm, i, out)` | `bool` | shared-state 값 하나(정의 순서) |
| `GetUiStringId(uiAddress)` | `std::string` | 요소에 표시되는 텍스트. `Ui.GetText`와 같으며 255바이트에서 잘림 |

### GamepadService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `IsSupported()` | `bool` | 호스트가 플러그인용 컨트롤러 출력을 제공함 (desktop 366+) |
| `RequestOutput(enable)` | `bool` | 컨트롤러 출력 요청 또는 철회(철회하면 이 플러그인이 누르고 있는 것을 놓음); 구버전 호스트, 활성화되지 않은 플러그인, 또는 16개의 출력 슬롯 중 빈 슬롯이 없을 때는 `false` |
| `Pulse(button, holdMs = 100, holdLeftTrigger = false)` | `GamepadPulseResult` | 버튼을 100–9950 ms 동안 누름: `Admitted`, `Refused`, `NotRequested`, `HostAutomation`, `NotEnabled`, `BadArgument`, `Unsupported` |
| `Cancel()` | — | 이 플러그인의 누름이 아직 누르고 있는 모든 버튼을 놓음 (다른 누구의 것도 놓지 않음) |
| `GetState()` | `GamepadState` | `Status`, `Port`, `ControllerUi`, `Requested`, `Ready()` |

요청은 플러그인별로 적용되며 Disable/Unload 시 삭제됩니다. 규칙은 섹션 13("컨트롤러 출력")을 참고하세요.

### LanguageService
| 메서드 | 반환 | 목적 |
|---|---|---|
| `IsSupported()` | `bool` | 호스트가 프로그램 및 게임 언어, 키트 텍스트, 게임 데이터 리비전에 응답함 (desktop 371+) |
| `UiLanguage(&revision)` | `std::string` | 프로그램 코드로 된 프로그램 언어(`en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW`); `revision`(선택)은 호스트가 언어를 로드할 때마다 바뀜; 오래된 호스트에서는 `"en"`과 `0` |
| `GameLanguage()` | `GameLanguageInfo` | 게임 클라이언트의 언어: `gameCode`(`en`, `ru`, `pt-BR`, `zh-TW`, `ko-KR`, ...), `csdName`(`English`, `Russian`, ...: `FormatStatLocalized`의 language 인수), `revision`(바뀔 때만 바뀜), `known`(오래된 호스트에서는 `false`와 영어) |
| `GameString(id, gameCode = nullptr)` | `std::string` | 게임 언어(`nullptr` = 현재 언어)로 된 `id`에 대한 게임 자체의 UI 텍스트(ClientStrings); 알 수 없거나 오래된 호스트에서는 `""` |
| `GameDataRevision(group)` | `uint64_t` | 설치된 게임 데이터 그룹의 세대(`PSDK_GAMEDATA_GROUP_RADAR_ICONS`, `PSDK_GAMEDATA_GROUP_DAT_SCHEMA`): 바뀌면 그로부터 파생한 것을 다시 로드하세요; `0` = 아직 데이터 없음, 알 수 없는 그룹 또는 오래된 호스트 |
| `HostText(key)` | `std::string` | 프로그램 언어로 된 `plugin_kit_*` 키에 대한 호스트의 텍스트(`PluginUi.h`가 직접 그리는 레이블); 다른 키이거나 오래된 호스트에서는 `""` |

플러그인 자체의 텍스트는 `PluginSDK::I18n::Tr` / `TrF` / `TrId` / `Language()` / `Revision()`(`PluginI18n.h`)을 거칩니다. 섹션 5("프로그램 언어와 게임 언어", "현지화")를 참고하세요.

---

## 24. 버전 관리

`PluginAbi.h`는 다음을 정의합니다.

```cpp
constexpr int PLUGIN_SDK_VERSION = 6;
```

호스트는 `CreatePlugin` 전에 정보 블록(`PluginSDK_GetInfo`, §26)의 `sdk_version`을 자신의 `PLUGIN_SDK_VERSION`과 비교하며, 일치하지 않으면 플러그인을 거부합니다. `GetSDKVersion()`은 기본 클래스의 도우미 함수이며 호스트는 이를 호출하지 않습니다.

SDK 버전은 플러그인 자체의 버전이 아닙니다. 플러그인의 `X.Y.Z` 버전은 `POEFIXER_PLUGIN_INFO`에 있으며 업데이트를 결정합니다(§26, §28). `PluginSDK_GetInfo`는 DLL 빌드에 사용한 SDK와 ImGui 버전도 알려 주며, 호스트는 `CreatePlugin` 전에 두 버전을 모두 확인합니다.

호스트는 또한 `PluginSDK_AttachHost` 내부에서 `HostAbi::version`과 `HostAbi::size_bytes`를 확인합니다(`PLUGIN_EXPORTS`가 설정된 경우 `PluginSDK.h`에서 인라인으로 정의됨). 두 필드 중 하나라도 플러그인이 빌드된 것과 일치하지 않으면, `ctx()`는 동작하지 않습니다. 베이스 클래스 접근자 `HostCompatible()`은 이 경우 false를 반환하며, 예의 바른 플러그인이라면 동작을 거부해야 합니다.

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

## 25. 샘플 플러그인

다음 네 플러그인은 문서처럼 읽을 수 있도록 설계되었습니다.

- **[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)** — 광범위 표면 쇼케이스. 거의 모든 서비스를 다루는 단일 플러그인으로, 11개의 `examples/Example*.h` 하위 파일(Area & Vitals, Buffs, Entities, Inventory, Memory, UI Explorer, Component Reader, Render, Terrain, Events, Log)과 커버리지 요약 배너로 구성되어 있습니다. 서비스가 문맥 속에서 *어떻게 사용되는지* 보고 싶을 때 읽어보세요.

- **[`Plugins/Radar/`](https://github.com/POEFixer/Radar)** — 집중된 실제 예시. ~200줄. 공개 SDK만으로 구축된 레이더 오버레이 — 오프셋 없음, 원시 메모리 읽기 없음. `Render.GridToLargeMap`을 통해 보행 가능 맵과 엔티티별 점을 렌더링합니다. 특정 결과를 위한 *최소* 코드를 보고 싶을 때 읽어보세요.

- **[`Plugins/FarmCounter/`](https://github.com/POEFixer/FarmCounter)** — 파밍 기록기. 지도 진행, `ctx()->Prices`를 통한 전리품 가치, `ctx()->Game.GetAreaMods`를 통한 지역 모드, 인벤토리 스냅샷, 포함된 SQLite 기록, 오버레이. 영속 데이터와 오버레이를 DLL 하나로 제공하는 방법을 보여 줍니다.

- **[`Plugins/NinjaPricer/`](https://github.com/POEFixer/NinjaPricer)** — 아이템 가격 오버레이. 호스트의 공유 가격 서비스(`ctx()->Prices`, §14)로 인벤토리와 바닥 아이템의 가격을 매기며, 자체 네트워크 코드는 없습니다. Runeshape별 보상 창(`ctx()->Runeshape`, §15)도 제공합니다. 호스트 데이터 서비스를 기반으로 한 실제 인벤토리 순회와 가격 책정을 보여줍니다.

모든 공식 플러그인은 [github.com/POEFixer](https://github.com/POEFixer)의 공개 저장소입니다. 최신 목록은 플러그인 카탈로그([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog))에 있습니다.

---

## 26. 플러그인 정보와 버전 (필수)

모든 플러그인은 `POEFIXER_PLUGIN_INFO`로 자신을 한 번 설명합니다. 이 매크로는 내보내기 함수 `PluginSDK_GetInfo`를 만들며, POEFixer는 `CreatePlugin` **전에** 이를 호출합니다. 이 함수가 없는 DLL은 로드되지 않습니다.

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

플러그인마다 정확히 한 번, 하나의 `.cpp` 전역 범위에서 `PluginSDK.h`와 `imgui.h`를 포함한 뒤에 작성합니다. 문자열 리터럴만 사용하고 한 줄에 인수 하나를 둡니다. 게시 도구가 소스에서 매크로를 읽기 때문입니다.

| 필드 | 의미 |
|---|---|
| id | 폴더 이름 = DLL 이름(`Plugins/FarmCounter/FarmCounter.dll`). `A-Z a-z 0-9 _`로 된 1~64자. id가 폴더 이름과 달라도 로드되지만 경고가 표시됩니다. |
| 표시 이름 | UTF-8. 플러그인 탭 제목, 플러그인 관리자, 플러그인 카탈로그에 표시됩니다. 공백이 있는 일반 단어를 사용하세요(`"Farm Counter"`). `GetName()`은 내부 이름으로 남습니다. |
| 버전 | `X.Y.Z`: X는 0으로 시작하지 않는 1~3자리, Y와 Z는 각각 정확히 한 자리. 접두사와 접미사는 없습니다(`v1.0.0`이나 `1.0.0-beta`가 아니라 `1.0.0`). |
| 제작자 | UTF-8, 플러그인 관리자에 표시됩니다. |
| 설명 | 플러그인이 플레이어에게 무엇을 주는지 알려 주는 짧은 한 문장(최대 200바이트). 플러그인 관리자와 카탈로그에 표시됩니다. |

**버전 번호.** 릴리스할 때마다 마지막 자리를 1 올리고, 9는 다음 자리로 올림합니다: `1.0.8` → `1.0.9` → `1.1.0`, `1.9.9` → `2.0.0`. POEFixer는 배포된 버전이 설치된 버전보다 높을 때만 업데이트를 제안하므로 릴리스마다 새 번호가 필요합니다.

매크로는 컴파일할 때 id, 버전 형식, 설명 길이를 확인하므로(`static_assert`) 잘못된 값은 이해하기 쉬운 메시지와 함께 빌드를 실패시킵니다. 플러그인은 자기 블록을 읽을 수 있습니다. 예를 들어 버전을 표시하려면 `PluginSDK_GetInfo()->version`을 사용합니다.

**POEFixer가 거부하는 경우.** 호스트는 `CreatePlugin` 전에 블록을 읽고 다음 경우 DLL을 로드하지 않습니다.

- DLL에 `PluginSDK_GetInfo`가 없음(364보다 오래된 POEFixer용으로 빌드됨)
- 블록이 손상되었거나 읽는 중에 충돌함
- `sdk_version`이 호스트의 `PLUGIN_SDK_VERSION`과 다름
- `imgui_version_num`이 호스트의 `IMGUI_VERSION_NUM`과 다름
- 버전이나 id가 위 규칙을 어김

거부된 플러그인은 이유와 함께 목록에 남고, 해당 탭과 플러그인 관리자가 업데이트를 제안합니다. ImGui 검사가 있는 이유는 플러그인이 자체 Dear ImGui 사본을 컴파일하지만(§3) 호스트의 ImGui 컨텍스트에 그리기 때문입니다. 컨텍스트 구조는 ImGui 버전마다 바뀌므로, 다른 버전으로 빌드된 플러그인은 호스트의 인터페이스 상태를 망가뜨리거나 오버레이를 중단시킵니다.

**`CreatePlugin` 이후** 호스트는 이 SDK에서 나올 수 없는 응답을 하는 플러그인을 거부합니다: `CreatePlugin`이 사용할 수 있는 객체를 반환하지 않거나, `PluginSDK_AttachHost` 또는 `GetName()`이 충돌하거나, `GetName()`이 제어 문자가 없는 256바이트 이하의 읽을 수 있는 텍스트가 아닌 것을 반환하는 경우입니다(널 포인터는 허용되며, 이때는 폴더 이름이 사용됩니다). Visual C++와 C++ ABI가 다른 컴파일러(MinGW / GCC, GNU 모드의 clang)나 수정된 `PluginSDK.h`로 빌드한 DLL에서 이런 일이 생깁니다. 호스트는 그런 플러그인을 다시 호출하지 않고 프로그램이 끝날 때까지 DLL을 로드된 상태로 두므로, 그 플러그인의 업데이트는 다음 시작부터 적용됩니다. Visual C++(v143, x64)와 수정하지 않은 SDK 헤더로 빌드하세요.

**로드 중에 프로그램을 종료시키는 플러그인**(손상된 힙처럼 어떤 예외 처리기도 잡지 못하는 충돌, 또는 시작 시 `DllMain`, `CreatePlugin`, `OnEnable` 중에 플러그인 코드가 프로그램을 종료하는 경우)은 다음 시작에서 건너뜁니다. 사용자는 해당 탭에서 이유를 보고 다시 로드할 수 있으며, 새 빌드의 DLL은 자동으로 다시 로드됩니다.

**실행 중인 프로그램을 충돌시키거나 멈추게 하는 플러그인**은 이름이 확인되고 기록됩니다(POEFixer 415+). 충돌의 첫 프레임이 Windows와 C++ 런타임 코드 다음에 여러분의 DLL에 있거나(자신의 스레드를 포함한 모든 스레드: 예를 들어 여러분의 콜백이나 스레드를 빠져나간 예외), 프로그램이 여러분의 프레임 콜백(`Frame`으로 `Events.Subscribe`)이나 `DrawUI` 안에서 응답하지 않게 되면, 다음 시작에서 그것을 여러분의 플러그인에 기록합니다. 7일 안의 첫 번째는 사용자에게 한 번 알립니다. 7일 안의 두 번째에는 사용자가 플러그인 탭에서 **다시 켜기**를 클릭할 때까지 프로그램이 여러분의 플러그인 없이 시작합니다(사용하겠다는 사용자의 선택은 유지됩니다). 그 이후에는 새로운 충돌이나 멈춤이 있을 때만 이후 시작에서 멈춥니다. DLL의 새 빌드(업데이트)는 횟수를 다시 시작하고, 일주일 동안 아무 일이 없으면 지워집니다. 프로그램 자체 카탈로그의 플러그인도 같은 규칙을 따릅니다. 그러니 자신의 스레드와 콜백에서 모든 예외를 잡고, 예외가 스레드나 Windows 콜백 밖으로 나가지 않게 하며, 프레임 콜백과 `DrawUI`는 짧게 유지하세요.

---

## 27. 플러그인 UI 키트 (`PluginUi.h`)

`POEFixer/plugin_sdk/PluginUi.h`는 플러그인 설정에 POEFixer 자체 탭(Health Bars, Atlas)과 같은 모양을 제공합니다. 헤더 하나로 되어 있고 `imgui.h`와 `PluginI18n.h`에만 의존합니다. 색상은 호스트가 사용자 테마로 채우는 현재 ImGui 스타일에서 가져오므로, 플러그인은 테마 이름을 몰라도 모든 테마를 따릅니다. 플러그인 자체의 텍스트는 `I18n::Tr`로 전달하세요(§5, "현지화"). 키트 자체의 몇몇 레이블은 이미 프로그램 언어를 따릅니다.

| 도우미 | 제공하는 것 |
|---|---|
| `BeginCard(id)` / `EndCard()` | 섹션마다 테두리 있는 카드 하나. 안쪽 여백이 있어 어떤 것도 가장자리에 닿지 않음 |
| `Heading(icon, title, help)` | 구분선 위에 강조색으로 표시되는 섹션 제목(`icon`은 `nullptr` 가능); 선택 사항인 `help`는 긴 설명이 담긴 `?`를 제목 바로 뒤, 선 앞의 틈에 표시합니다 |
| `Hint(text)` | 줄 바꿈되는 보조 설명 한 줄 |
| `Tip(text)`, `HelpMarker(text)` | 마지막 항목(비활성 상태 포함)에 대한 줄 바꿈 여러 줄 툴팁, 컨트롤 옆에 두는, 긴 설명이 있는 `?` 표시(섹션 제목에는 `Heading`의 `help`를 사용) |
| `Check(label, id, &value, tip)` | 고정된 `###id`와 툴팁이 있는 체크박스 |
| `LabelColumn`, `Row(label)`, `RowNoWidth(label)` | 왼쪽 레이블 행 블록마다 측정된 레이블 열 하나. `Row`는 적절한 컨트롤 너비도 설정 |
| `SliderIntRow`, `SliderFloatRow` | 레이블, 범위 제한 슬라이더, 툴팁을 한 번에 |
| `SubtleButton`, `ButtonWidth`, `AlignRight` | 차분한 보조 버튼, 측정된 버튼 너비, 오른쪽 정렬 |
| `Swatch`, `Combo`, `InputString`, `InputStringMultiline` | 색상 견본, 항목 id가 고정된 콤보, `std::string`용 텍스트 필드 |
| `ConfirmPopup(id, text)` | 작은 비모달 확인 창(`ImGui::OpenPopup(id)`으로 열기) |
| `StatusPill(text, color)` | 작고 둥근 상태 칩("Live", "Off") |
| `HotkeyCapture(id, &vk, tip)`, `KeyName(vk)` | 키 지정 버튼: 클릭한 뒤 키나 마우스 버튼(오른쪽, 가운데, 4, 5)을 누릅니다. Esc는 취소, **Clear**는 지정 해제. Windows 가상 키 코드를 저장 |
| `Disclosure(label, id, open)` | 카드 안에 머무는 조용한 펼침 행(`TreePop` 불필요) |
| `BeginDiagnostics(tip, id)` / `EndDiagnostics()` | 플러그인의 진단 섹션: 자체 카드이며, 하나뿐인 행(벌레 아이콘, **Diagnostics**)을 누르면 열립니다. 내용을 그리고 `EndDiagnostics()`는 `true`가 반환됐을 때만 호출하세요. `false`이면 카드는 이미 닫혀 있습니다 |
| `IsCapturingHotkey()`, `IsWaitingForKey()` | `IsCapturingHotkey()`는 키를 지정하는 동안과 지정한 키를 뗄 때까지 true: 그동안 자체 단축키를 멈추세요. `IsWaitingForKey()`는 버튼이 키 입력을 기다리는 동안에만 true |
| `WideEnoughForTwoColumns()` | 두 열이 아직 들어가는지 여부 |
| `TextOutlined`, `Panel`, `PanelPadding`, `SnapPx` | 게임 내 오버레이 그리기: 어두운 외곽선이 있는 픽셀 정렬 텍스트, 표준 반투명 패널 |

설정 카드 예:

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

레이아웃 규칙:

1. **카드.** 섹션마다 카드 하나, 카드 사이에는 `ImGui::Spacing()`. 텍스트, 입력란, 버튼이 탭, 창, 카드의 가장자리에 닿지 않게 합니다.
2. **레이블 열.** 한 블록의 왼쪽 레이블 행은 블록의 모든 레이블로 만든 `LabelColumn` 하나를 함께 씁니다. `SameLine(120)`이나 `PushItemWidth(80)`처럼 위치나 너비를 고정값으로 쓰지 마세요.
3. **툴팁.** 효과가 분명하지 않은 모든 컨트롤에는 `Tip(...)`을 붙입니다. 툴팁은 줄 바꿈(약 30 em)하거나 `\n`으로 나눕니다. 긴 설명은 레이블이 아니라 `?` 뒤에 둡니다. 섹션의 설명은 `Heading(icon, title, help)`에, 컨트롤의 설명은 `HelpMarker`에 넣습니다(제목 뒤의 `HelpMarker`는 그 제목과 같은 줄에 놓이게 됩니다).
4. **종속 컨트롤**은 `ImGui::BeginDisabled()` / `EndDisabled()`로 흐리게 하고 숨기지 않습니다.
5. **고정 id.** `Check(label, id, ...)`나 `"Text###id"`를 사용해 레이블이 바뀌어도 컨트롤이 초기화되지 않게 합니다.
6. **두 열**은 `WideEnoughForTwoColumns()`일 때만 사용하고, 그렇지 않으면 카드를 세로로 쌓습니다.
7. **단축키**는 `HotkeyCapture`를 사용합니다. 저장된 가상 키 코드는 `GetAsyncKeyState`에 전달할 수 있습니다.
8. **오버레이 텍스트**는 `TextOutlined`(어떤 배경에서도 읽힘)를, 배경은 `Panel`을 사용합니다.
9. **`ImGui::BeginPopupModal` 금지:** 오버레이는 모달 배경의 클릭을 처리할 수 없습니다. `ConfirmPopup`이나 `ImGui::BeginPopup`을 사용하세요.
10. **좁게, 크게 확인.** POEFixer 창을 좁히고 Font Scale을 0.8~1.5로 바꿔 보세요. 겹치거나 잘리는 것이 없어야 합니다.
11. **Diagnostics**(드라이 런, 스캔 상태, 플러그인이 보는 것)는 맨 마지막에 `BeginDiagnostics` / `EndDiagnostics` 안에 둡니다. 그러면 모든 플러그인에서 똑같이 보입니다.

[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)은 설정 탭에 이 키트를 사용하며 레이아웃의 기준입니다.

---

## 28. 배포와 업데이트

**빌드.** SDK에 포함된 Dear ImGui 1.93.0(`POEFixer/imgui/`, §3)을 컴파일하고 다른 ImGui 사본이나 버전은 사용하지 마세요. 호스트는 다른 `IMGUI_VERSION_NUM`으로 빌드된 플러그인을 거부합니다(§26). 디버그 정보 없이 Release x64로 빌드해 DLL에 PDB 참조나 로컬 폴더 경로가 남지 않게 합니다.

**릴리스.** 각 버전을 GitHub release로 게시합니다.

- 태그 `v<버전>`: `POEFIXER_PLUGIN_INFO`와 같은 번호(`"1.2.3"`이면 `v1.2.3`)
- 에셋 `<Name>.zip` 하나: `Plugins/<Name>/<Name>.dll`과 플러그인 실행에 필요한 파일을 `Plugins/<Name>/` 아래에 포함(예: `Plugins/SekhemaHelper/resources/`). zip에는 그 밖의 것을 넣으면 안 됩니다. `Plugins/<Name>/` 밖의 항목이 있으면 패키지 전체가 거부됩니다
- PDB 파일과 로컬 경로가 들어 있는 파일은 넣지 않음
- 릴리스 노트는 `- ` 글머리 기호 줄로 작성. POEFixer가 "What's new"에 표시합니다

업데이트는 zip에 있는 파일만 교체하고 플러그인 폴더의 다른 파일은 모두 유지합니다. 사용자가 바꾸는 파일(설정, 기록)은 배포하지 말고 실행 중에 만드세요. 그러면 업데이트가 그 파일을 덮어쓰지 않습니다.

**플레이어가 설치하는 방법.**

- **공식 플러그인**은 POEFixer 플러그인 카탈로그([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog))에 있습니다. 플레이어는 **Plugins → Plugin Manager → Available**에서 설치하며, 다운로드는 카탈로그의 SHA-256으로 검증됩니다.
- **직접 만든 플러그인**은 **Plugins → Plugin Manager → Add from GitHub**에 저장소 주소를 넣어 설치할 수 있습니다. 이를 위해 저장소 이름이 플러그인 id와 같아야 하고, 최신 release의 태그가 `vX.Y.Z`여야 하며, 에셋 이름이 `<Repo>.zip`(최대 64 MiB)이어야 합니다. 공식 카탈로그에 이미 있는 id는 이 방법으로 추가할 수 없습니다. 플레이어에게 신뢰하는 제작자의 플러그인만 추가하라고 안내하세요.

POEFixer는 시작할 때와 플레이어가 고른 간격마다 카탈로그와 추가된 저장소를 확인합니다. 최신 release의 버전이 설치된 버전보다 높으면 업데이트를 제안하고, 업데이트는 다운로드와 검증을 거친 뒤 설정과 켜짐/꺼짐 상태를 유지한 채 플러그인을 그 자리에서 다시 로드합니다. 플러그인 관리자에서 설치한 플러그인은 바로 켜지고, `Plugins/`에 직접 복사한 플러그인은 꺼진 상태로 시작합니다.

---

## 인벤토리 스냅샷 (SDK v6, 2026-09-13)

`ctx()->Inventory.ReadSnapshot(inventoryId)`는 일관된 하나의 `PluginSDK::InventorySnapshot`을 반환합니다.

| 필드 | 의미 |
|---|---|
| `Supported` | 호스트가 이 선택적 SDK v6 콜백을 제공합니다. |
| `Ready` | 요청한 인벤토리에, 보관 중인 게시본의 현재 지역에 속하는 실제 아이템 스캔이 있습니다. |
| `ScanStamp` | 해당 인벤토리의 완료된 스캔을 식별하는 불투명 토큰이며, 사용할 수 없으면 0입니다. 동등성만 비교하세요. |
| `AreaChangeCounter` | 보관 중인 게시본의 지역 토큰입니다. 소비 측에서 사용하는 게임 스냅샷과 비교하세요. |
| `Value` | 같은 게시본에서 가져온 인벤토리 메타데이터와 소유권이 있는 아이템/문자열 사본입니다. 준비되지 않았으면 비어 있습니다. |

`Value.Items.empty()`인 준비된(`Ready`) 결과는 인벤토리가 비어 있음을 증명합니다. 읽지 않았거나, 없거나, 게임에서 분리되었거나, 지역이 오래되었거나, 불완전한 결과는 `Ready == false`이며, 이를 빈 인벤토리로 취급하지 마세요. 이 호출은 캐시를 읽습니다. `Scan(id)`는 계속 비동기 요청이며, 완료된 같은 스캔을 반복해서 읽으면 같은 `ScanStamp`가 반환됩니다. 서로 일치하는 스캔 두 번이 필요한 소비 측은 서로 다른 0이 아닌 스탬프 두 개를 기다려야 합니다. 스탬프를 시계로 해석하거나 경과 시간으로 환산하지 마세요.

인벤토리 게시본은 별도로 얻은 게임 스냅샷보다 더 최신일 수 있습니다. 스캔을 특정 맵이나 세션에 귀속시키기 전에 그 `AreaChangeCounter`가 해당 게임 스냅샷과 일치하는지 확인하세요. 일치하지 않으면 `ScanStamp`를 소비하지 말고 거부하세요. 이 확인은 다음 게임 프레임 전에 수행하는 세션 초기화용 peek에도 똑같이 적용됩니다.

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

ABI는 끝에 `HostAbi::read_inventory_snapshot`만 추가하며, SDK는 그 포인터를 읽기 전에 전체 `size_bytes` 범위를 확인합니다. SDK 버전은 6으로 유지됩니다. `InventoryAbi`, `InventoryServiceAbi`와 기존 `Get`, `GetAll`, `GetItems`, `Scan`의 동작은 변경되지 않습니다. 어떤 호출자도 별도의 준비 상태 확인과 레거시 열거를 조합해 이 보장을 재구성해서는 안 됩니다.


---

[← Home](Home)
