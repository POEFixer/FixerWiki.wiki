[← Home](Home)

---

# Посібник з розробки плагінів

Плагіни POEFixer — це нативні C++ DLL, які завантажуються під час виконання з `Plugins/<PluginName>/<PluginName>.dll`. Вони читають поточний стан гри, малюють ImGui-оверлеї, зберігають власні налаштування й підписуються на події хоста.

---

## 1. Огляд

SDK плагінів має тришарову архітектуру:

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

- Автори плагінів підключають рівно один заголовок: `POEFixer/plugin_sdk/PluginSDK.h`.
- Цей заголовок оголошує все в namespace `PluginSDK::` і підтягує C ABI з `PluginAbi.h` нижче. Знати про його існування корисно; заглядати туди майже ніколи не доводиться.
- Усі контейнери `std::*` живуть усередині DLL плагіна. Через межу хоста переходить лише POD. Це означає, що плагін, зібраний іншою версією тулчейну, не заплутається зі STL хоста — спільними типами лишаються лише цілі, float, вказівники й невеликі структури.

Заголовки SDK тут:

- `POEFixer/plugin_sdk/PluginSDK.h` — C++-обгортка, яку використовують автори плагінів.
- `POEFixer/plugin_sdk/PluginAbi.h` — чистий C ABI під капотом.

Референсні плагіни, які постачаються з репозиторієм (читайте їх як документацію): `Plugins/ExamplePlugin/`, `Plugins/Radar/`, `Plugins/FarmCounter/`, `Plugins/NinjaPricer/`. Кожен із них — публічний репозиторій на [github.com/POEFixer](https://github.com/POEFixer).

---

## 2. Hello-world плагін

Мінімальний плагін, що завантажується і пише повідомлення у лог хоста:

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

Зберіть як `Plugins/Hello/Hello.dll`, перезапустіть хост і увімкніть плагін на його вкладці в розділі **Plugins**. `POEFIXER_PLUGIN_INFO` обов’язковий: без нього POEFixer відхиляє DLL (§26).

---

## 3. Налаштування проєкту

Як канонічний шаблон використайте [`Plugins/ExamplePlugin/ExamplePlugin.vcxproj`](https://github.com/POEFixer/ExamplePlugin/blob/master/ExamplePlugin.vcxproj). Ключові налаштування:

- **Тип конфігурації:** DynamicLibrary
- **Platform toolset:** v143 (Visual Studio 2022)
- **Набір символів:** Unicode
- **Стандарт мови:** `stdcpp20`
- **Бібліотека виконання:** `MultiThreadedDLL` (Release) / `MultiThreadedDebugDLL` (Debug). МАЄ збігатися з хостом.
- **Визначення препроцесора:** `PLUGIN_EXPORTS;NDEBUG;_WINDOWS;_USRDLL;_CRT_SECURE_NO_WARNINGS`
- **Додаткові каталоги include:** `$(SolutionDir)POEFixer`
- **Каталог виводу:** `$(SolutionDir)x64\Release\Plugins\<ВашПлагін>\`
- **Ім'я цілі:** має збігатися з ім'ям папки (`Plugins/MyPlugin/` → `MyPlugin.dll`)

Хост сканує кожну підпапку в `Plugins/` і шукає `<НазваПапки>.dll`. DLL мусить експортувати чотири символи:

- `CreatePlugin` — фабрика; повертає `PluginSDK::Plugin*`.
- `DestroyPlugin` — деструктор; приймає `PluginSDK::Plugin*`.
- `PluginSDK_AttachHost` — під'єднує `Context`. Визначено за вас усередині `PluginSDK.h` і автоматично емітується, коли задано `PLUGIN_EXPORTS`.
- `PluginSDK_GetInfo` — id плагіна, відображувана назва, версія та версія ImGui, з якою його зібрано. Генерується макросом `POEFIXER_PLUGIN_INFO(...)` (§26).

Рекомендована розкладка джерел:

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

`Directory()` повертає абсолютний UTF-8-шлях, прив'язаний до каталогу EXE хоста — не додавайте шлях до EXE самостійно. Рядок каталогу зберігається за значенням усередині `PluginSDK::Plugin`, тож він переживає перерозподіли контейнерів хоста й цикли перезавантаження без проблем з часом життя.

Кожен плагін підключає `POEFixer/imgui/imgui.h` до `POEFIXER_PLUGIN_INFO` — макрос записує його версію. SDK постачає Dear ImGui **1.93.0** у `POEFixer/imgui/`; компілюйте саме цю копію, а не іншу копію чи версію ImGui: хост відхиляє плагін, зібраний з іншою версією ImGui (§26). Щоб малювати, додайте в `<ClCompile>` (хост їх теж лінкує, але ImGui на боці плагіна свій для кожної DLL):

```
..\..\POEFixer\imgui\imgui.cpp
..\..\POEFixer\imgui\imgui_draw.cpp
..\..\POEFixer\imgui\imgui_tables.cpp
..\..\POEFixer\imgui\imgui_widgets.cpp
```

У `OnEnable`, `DrawUI` і `DrawSettings` приєднуйтеся до ImGui-контексту хоста (у `DrawUI` та `DrawSettings` він може відрізнятися, див. пастку 7 у §22):

```cpp
if (ctx()->ImGuiContext)
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
```

---

## 4. Хуки життєвого циклу

`PluginSDK::Plugin` — це віртуальний базовий клас. Перевизначте ці методи у своєму плагіні (приблизно в порядку виклику):

| Метод | Викликається коли | Типове застосування |
|---|---|---|
| `const char* GetName() const` | Одноразово, відразу після створення | Поверніть відображуване ім'я плагіна |
| `void OnEnable(bool isGameAttached)` | Коли користувач вмикає плагін (або при старті, якщо стан збережено) | Завантажити налаштування, підписатися на події, приєднати ImGui-контекст |
| `void DrawSettings()` | Щокадру, поки відкрита панель налаштувань плагіна | ImGui-контроли для вашого конфіга |
| `void DrawUI()` | Щокадру, поки плагін увімкнено | Малювання ImGui-оверлею (використовуйте `ImGui::GetBackgroundDrawList()` для оверлею над грою) |
| `bool WantsOverlay() const` | Опитується щокадру | Поверніть `true`, якщо хочете, щоб хост був у режимі оверлею (click-through) |
| `void SaveSettings()` | Кожні 60 с (автозбереження хоста), при вимкненні та при завершенні роботи хоста | Зберегти конфіг на диск |
| `void OnDisable()` | Коли користувач вимикає плагін або при завершенні роботи хоста | Звільнити ресурси, скасувати підписки на події |

Обов'язковим є лише `GetName`; решта мають безпечні значення за замовчуванням.

До `CreatePlugin` хост читає інформаційний блок плагіна (§26) і відхиляє DLL без нього або зібрану під іншу версію SDK чи ImGui. Хост також викликає `GetSDKVersion()` (визначено у базовому класі, НЕ перевизначайте) одразу після `CreatePlugin`, щоб упевнитися, що плагін і хост узгоджені. Розбіжність → плагіну відмовлено.

---

## 5. Context

`ctx()` повертає `const PluginSDK::Context*`, агрегацію з 17 сервісів:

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

Огляд — для чого потрібен кожен сервіс:

| Сервіс | Коли потрібен |
|---|---|
| `GameService`       | Snapshot, прапорці стану, інформація про екран і вікно |
| `EntitiesService`   | Перебір, пошук за id, відстеження життєвого циклу |
| `ComponentsService` | 21 ридер + 4 перелічувачі + ~10 допоміжних функцій |
| `InventoryService`  | Сканування, перебір, читання модів окремих предметів |
| `UiService`         | Обхід дерева, `FindPanelByStringId`, `ComputeScreenRect` |
| `RenderService`     | `WorldToScreen`, `GridTo{Large,Mini}Map`, перетворення |
| `TerrainService`    | Сітка прохідності й висот (RAII), TGT-локації |
| `MemoryService`     | RPM-примітиви — лише коли немає відповідного виклику вищого рівня |
| `LogService`        | `Debug` / `Info` / `Warn` / `Error` |
| `EventsService`     | `Subscribe` / `Unsubscribe` / `On{Area,Frame,Attach,Detach}` |
| `OverlayService`    | `SetIncludeSleepingEntities` / `SetWantsOverlayInput` — зручно для плагінів вибору на мапі |
| `FlasksService`     | Колби life/mana + чарми — заряди, `Usable`, `Active`, on-use, кількість модів |
| `PricesService`     | `LookupPrice` / `GetRates` / `GetStatus` — ціни poe2scout, завантажені хостом, спільні для всіх плагінів |
| `RuneshapeService`  | `Runeshapes` / `Rewards` — вирішені пристрої Expedition2Encounter + нагороди на пристрій |
| `AtlasService`      | `GetPanel` / `Nodes` / `Connections` / `Selection` / `GetLineSeed` / `Weights` — живі дані панелі атласу ендгейму |
| `SekhemaService`    | `GetPanel` / `GetFloor` / `Rooms` / `Content` / читання прапорців кімнат — дані мапи поверху Trial of the Sekhemas |
| `GamepadService`    | `RequestOutput` / `Pulse` / `Cancel` / `GetState` — натискання кнопок на контролері, який читає гра (desktop 366+, §13) |

`ctx()` дійсний з моменту виклику хостом `OnEnable` до повернення `OnDisable`. Не кешуйте `ctx()` через межі hot-reload або вивантаження DLL.

---

## 6. Читання стану гри

`ctx()->Game.GetSnapshot()` повертає `Snapshot` за значенням — повне незмінне представлення поточного кадру. `GetSnapshot()` проходить по `abi->entities.enumerate` і заповнює `snap.Entities` перед поверненням, тож вартість зростає з кількістю сусідніх сутностей. Викликайте раз на кадр і перевикористовуйте.

Якщо потрібен лише один тип сутностей, передайте фільтр `EntityType`:

```cpp
auto monsters = ctx()->Game.GetSnapshot(PluginSDK::EntityType::Monster);
```

До `monsters.Entities` потраплять лише монстри; `Player`, дані області, мапи та показники персонажа й надалі заповнюються. SDK усе ще обходить записи ABI хоста, але пропускає решту типів до перетворення, уникаючи виділення пам'яті та копіювання їхніх рядків. Виклик `GetSnapshot()` без аргументу зберігає всі сутності. Для використання фільтра перекомпілюйте плагін з оновленим SDK; наявні сумісні хости v6 не потребують оновлення, структура й версія ABI не змінюються.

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

Що snapshot несе безпосередньо (додаткові виклики сервісів не потрібні):
- Стан і прапорці: `State`, `IsAttached`, `IsWindowValid`, `GameWindowForeground`, `IsTown`, `IsHideout`, `IsPaused`, `IsSkillTreeVisible`.
- Локація: `CurrentAreaName`, `CurrentAreaHash`, `CurrentAreaLevel`, `AreaChangeCounter`.
- Світ: `Player` (повна `Entity`), `Entities` (повний `std::vector<Entity>`), `Vitals`, `LargeMap`, `MiniMap`, `WorldToScreenMatrix[16]`.
- Вікно: `ScreenWidth`, `ScreenHeight`, `ProcessId`, `GameWindow`, `LastUpdateTime`, `WorldToGridConvertor`.

Чого **немає** в snapshot — отримуйте через сервіси: вміст інвентаря (`InventoryService`), баффи (`ComponentsService::EnumerateBuffs`), списки модів предмета (`InventoryService::ReadItemMods`), UI-панелі (`UiService`).

Дешеві хелпери, коли повний snapshot не потрібен:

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

`IsForeground()` також повертає true, коли фокус має сам оверлей POEFixer. Плагін, що надсилає введення в гру, має додатково вимагати `GetForegroundWindow() == ctx()->Game.GetGameWindow()`. Escape-меню самої гри — це `snap.IsPaused` / `GameState::Escape`.

`GetHiveblood` читає лічильник ресурсу Genesis-дерева (Hiveblood) — читання через хвостову функцію хоста, маршрутизоване через `GameService` (те саме сімейство, що `GetGold` / `GetAreaId`):

```cpp
int32_t hiveblood = 0;
if (ctx()->Game.GetHiveblood(hiveblood)) {
    // in a Genesis map: hiveblood holds the current resource count
}
// Returns false (leaving the out param untouched) when not in game, the chain
// is broken, or the host predates the tail function — always gate on the return.
```

### Модифікатори локації (`GetAreaMods`)

`GetAreaMods()` повертає рядки панелі інформації про локацію поточної мапи в порядку панелі; поза мапою список порожній. Зіставляйте модифікатор за `statId` — Id стата зі Stats.dat: цей рядок не змінюється від патча до патча, а `statRowIndex` (рантайм-ключ стата гри, рядок Stats.dat + 1, та сама нумерація, що й у `EnumerateSkillStats`) зсувається щоразу, коли патч гри додає рядки до Stats.dat.

```cpp
for (const auto& mod : ctx()->Game.GetAreaMods()) {
    // mod.text   "27% increased Rarity of Items found in this Area"
    // mod.statId "map_item_drop_rarity_+%"  (empty on an older host)
    // mod.value  27 (raw final value)
    if (mod.statId == "map_item_drop_rarity_+%") { /* ... */ }
}
```

Модифікатор, опис якого займає два рядки, надходить двома записами з однаковим `statId`. Текст і Id беруться з одного й того самого рядка таблиці модифікаторів мапи хоста, тому завжди узгоджені; після патча гри, що додав рядки до Stats.dat, обидва правильні, щойно хост оновлено під цей патч.

### Блокування автоматизації хоста (`IsHostAutomationActive`)

`IsHostAutomationActive()` повертає `true`, поки утримується блокування автоматизації хоста: автоматизація хоста керує введенням у грі, і на цей час хост пропускає сканування інвентарю від плагінів (`Inventory.Scan`). Плагін, що сам надсилає введення (кліки, клавіші), має нічого не робити, поки значення дорівнює `true`. `HasHostAutomationFlag()` повертає `false` на хості, старішому за desktop 365, де `IsHostAutomationActive()` завжди відповідає `false`. Наразі це блокування утримує автоматизація крафту хоста.

```cpp
if (ctx()->Game.IsHostAutomationActive()) return;   // дайте хосту спершу завершити
```

### Об'єкти сховища (`EnumerateStashObjects`)

Об'єктів сховища та сховища гільдії часто немає в `Snapshot.Entities`: гра позначає багато з них як невалідні, і список сутностей їх відкидає. Хост веде окремий список об'єктів сховища для власного обходу сховища й віддає його плагінам, поки хоча б один із них запитує його через `ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects)` (§13):

```cpp
ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects);   // наприклад, під час входу в місто / схованку
// ... через тік хоста:
if (auto objects = ctx()->Game.EnumerateStashObjects()) {
    for (const auto& o : *objects) {
        // o.Domain (StashDomain::Own / Guild), o.Rank (2 = Stash / GuildStash без скіна,
        // 1 = скін, affinity-сховище або сховище улюбленця), o.GridX / o.GridY, o.WorldX/Y/Z,
        // o.EntityId, o.EntityAddress, o.Path
    }
}
ctx()->Overlay.SetEntityScanFlags(0);   // коли список більше не потрібен
```

Об'єкти надходять починаючи з рангу 2, тож перший об'єкт домену — той, який обрав би власний обхід сховища хоста. `std::nullopt` означає «недоступно»: список ніхто не запитує, хост його ще не побудував (перший тік хоста після запиту, завантаження, не в грі) або хост старіший за desktop 365 (`HasStashObjects()` дорівнює false). Порожній вектор — справжня відповідь: у цій локації немає об'єктів сховища. Об'єкти без відомої позиції не включаються.

### Вкладки сховища (`EnumerateStashTabs`)

`EnumerateStashTabs(domain)` перелічує вкладки ВІДКРИТОЇ панелі сховища вказаного домену (`StashDomain::Own` або `StashDomain::Guild`) у порядку списку вкладок, з назвами вкладок, які дав користувач, і прямокутниками для кліку в клієнтських пікселях (у тих самих координатах, що використовує `ComputeScreenRect`):

```cpp
auto list = ctx()->Game.EnumerateStashTabs(PluginSDK::StashDomain::Own);
if (list.IsOpen()) {
    for (const auto& tab : list.Tabs) {
        if (tab.Name == "Dump" && tab.OnScreen) {
            // клікнути в (tab.CenterX(), tab.CenterY()), перевівши координати через ClientToScreen
        }
        // tab.IsActive: 1 вибрана, 0 ні, -1 хост не може визначити
    }
}
```

- `Status`: `>= 0` — панель відкрита (значення дорівнює кількості вкладок); `-1` — ця панель не відкрита (або не в грі); `-2` — домен не підтримується (так само на хості, старішому за desktop 365, де `Supported` дорівнює false).
- `OnScreen` означає, що прямокутник показано і його центр лежить на екрані. Список вкладок береться з випадного списку вкладок панелі, якщо хост може його прочитати, інакше зі смуги кнопок. Вкладка, чий пункт списку прихований (згорнутий список), отримує прямокутник своєї видимої кнопки на смузі, якщо така є; вкладки, яких ніхто не бачить, повідомляють `OnScreen == false` з тим прямокутником, який обчислив хост.
- `Toggle` — елемент, що розгортає згорнутий список вкладок; `Toggle.OnScreen` дорівнює false, поки хост не може його визначити (так на desktop 365).
- Власне сховище та сховище гільдії розрізняються за тим, чия сітка вкладки матеріалізована (інвентар гравця чи ні), і ніколи — за локалізованим заголовком.

---

## 7. Читання компонентів

Сутності експонують свої компоненти через `entity.Components` — структуру `ComponentAddresses` з адрес типу `uintptr_t`. Передайте кожну адресу у відповідний `ComponentsService::Read*`, щоб отримати snapshot за значенням.

```cpp
for (const auto& e : snap.Entities) {
    if (!e.Components.HasLife()) continue;
    PluginSDK::Life life = ctx()->Components.ReadLife(e.Components.Life);
    if (life.Valid && life.Health.Current > 0) {
        ctx()->Log.Info("alive monster");
    }
}
```

Існує **21 ридер компонентів**: `ReadLife`, `ReadRender`, `ReadPositioned`, `ReadTargetable`, `ReadChest`, `ReadShrine`, `ReadStack`, `ReadCharges`, `ReadPlayer`, `ReadAnimated`, `ReadTransitionable`, `ReadTriggerableBlockage`, `ReadMinimapIcon`, `ReadStateMachine`, `ReadBase`, `ReadMods`, `ReadStats`, `ReadBuffs`, `ReadActor`, `ReadNpc`, `ReadDiesAfterTime`.

Сама `ComponentAddresses` має 24 слоти: вищезгадані 21 плюс три маркери (`Buffs`, `WorldItem`, `AreaTransition`) і `OMP` (внутрішній для хоста). `Buffs` — це маркер присутності; фактичний список баффів отримується через `EnumerateBuffs`. `WorldItem` / `AreaTransition` — маркери типу сутності, а не справжні компоненти. Усі слоти мають відповідні предикати `HasX()` у `ComponentAddresses`.

Ридери у вигляді колекцій для компонентів зі змінним розміром даних:

```cpp
auto buffs  = ctx()->Components.EnumerateBuffs(e.Components.Buffs);            // std::vector<Buff>
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);     // std::vector<ActiveSkill>
auto stats  = ctx()->Components.EnumerateStats(e.Components.Stats);            // std::vector<StatEntry>
auto mods   = ctx()->Components.EnumerateItemMods(e.Components.Mods);          // std::vector<Mod>
```

Зручні хелпери (one-shot — внутрішньо викликають `Read*` за вас):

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

Прапорець `Valid` у кожній поверненій структурі дозволяє опрацьовувати випадок «адреса компонента була 0 / читання провалилось» без винятків. Якщо у вас уже є батьківська структура (`Life`, `Mods`, …), звертайтеся до її полів напряму замість повторного виклику хелпера — хелпер читає компонент знову кожного разу.

**Розрізнення наземних ефектів** — багато наземних ефектів мають однаковий шлях сутності `Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect`, тому за самим шляхом неможливо відрізнити Shocked Ground від Burning Ground. `ReadGroundEffect` розв'язує компонент `GroundEffect` сутності та відповідний рядок `groundeffects.datc64`. Передайте **адресу сутності** (компонент `GroundEffect` відсутній у `Components`, тому хост розв'язує його за вас — та сама конвенція, що й `ReadPathfinding`), а потім зіставляйте за `TypeId` — стабільним, патч-незалежним ключем:

```cpp
for (const auto& e : snap.Entities) {
    if (e.Path != L"Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect") continue;
    PluginSDK::GroundEffect ge = ctx()->Components.ReadGroundEffect(e.Address);
    if (!ge.Valid) continue;
    // ge.TypeId -> "ShockedGround" / "IgnitedGround" / "CausticCloud" / "ChilledGround" / ...
    // ge.Radius -> одиниці світу; намалюйте коло в (e.WorldX, e.WorldY, e.WorldZ) цього радіуса
    if (ge.TypeId == "ShockedGround") {
        // підсвітьте відповідно до вашого конфіга (колір/альфа за ge.TypeId)
    }
}
```

Структура `GroundEffect`:

| Поле | Значення |
|---|---|
| `Valid` | `false`, якщо у сутності немає компонента `GroundEffect` або читання провалилося |
| `TypeId` | Id `groundeffecttypes` — стабільний ключ для зіставлення (напр. `ShockedGround`) |
| `Radius` | Радіус ефекту в одиницях світу; `0`, якщо варіант не задає значення |
| `EndEffect` | Поведінка завершення: `fadeout` / `close` / `end` |
| `BuffVisual1` | Id `buffvisuals` (напр. `ground_fire_burn_white`); порожньо, якщо не задано |
| `BuffVisual2` | Назва `buffdefinitions` (напр. `ground_tar_gold`); порожньо, якщо не задано |
| `AoFile` | Перший візуальний шлях `.ao`/`.aoc`; порожньо, якщо відсутній |
| `GroundEffectsRowAddr` / `GroundEffectTypesRowAddr` | Сирі вказівники dat-рядків (стабільні в межах сесії) для поглибленого перехресного зіставлення |

Позиція ефекту у світовому просторі береться з самої сутності (`Entity.WorldX/Y/Z` або компоненти `Render`/`Positioned`), тому вона не дублюється у структурі. `ReadGroundEffect` перечитує дані при кожному виклику — кешуйте результат на інтервал сканування. На хостах, зібраних до цього API, повертає недійсний `GroundEffect` (метод розташований у append-only хвості SDK v6 і перевіряється на null).

### Поля ActiveSkill

`EnumerateActiveSkills(actorAddr)` повертає один `ActiveSkill` на кожен наданий або вставлений у сокет скіл компонента `Actor` сутності. Окрім `Name`, структура несе стан перезарядки та розкодований дескриптор сокета самоцвіта:

| Поле | Значення |
|---|---|
| `Name` | Внутрішня назва скіла |
| `CurrentSize` / `TotalUses` / `UseStage` | Лічильники стадії / використань (сирі) |
| `CastType` | Сирий id типу каста |
| `TotalCooldownMs` | Повна тривалість перезарядки, мілісекунди |
| `CanBeUsed` | Прапорець хоста «можна використати прямо зараз» |
| `MaxUses` | Кількість зарядів перезарядки скіла (`0` = не прив'язаний до перезарядки) |
| `TotalActiveCooldowns` | Заряди, що зараз на перезарядці. **Залишок використань = `MaxUses - TotalActiveCooldowns`**, коли `MaxUses > 0`. |
| `GrantedEffectsPerLevelAddr`, `ActiveSkillsDatAddr`, `GrantedEffectStatSetsPerLevelAddr`, `SkillDetailsAddr` | Сирі адреси DAT-рядків — передавайте в `ctx()->Memory.Read*` для поглиблених даних скіла. |
| `EquipmentInfoPacked` | Сире упаковане слово самоцвіта/сокета (розкодоване в `Equipment`, нижче). |

Упаковане слово вже розкодовано для вас у `skill.Equipment`:

| Поле `Equipment` | Значення |
|---|---|
| `GemNameHash` | Старші 16 біт — хеш ідентичності самоцвіта |
| `InventorySlot` | Слот спорядження (нумерація з 1), у якому перебуває самоцвіт |
| `LinkIndex` | Індекс групи лінків у межах предмета |
| `SocketIndex` | Індекс сокета в межах групи лінків |
| `UnknownFlag` / `CanBeOnPlayerItem` | Залишкові прапорці (розкладка бітів у `PluginSDK.h`) |

```cpp
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);
for (const auto& s : skills) {
    if (s.MaxUses > 0) {
        int remaining = s.MaxUses - s.TotalActiveCooldowns;
        ctx()->Log.Info((s.Name + ": " + std::to_string(remaining) +
                         "/" + std::to_string(s.MaxUses) + " charges").c_str());
    }
    // s.Equipment.LinkIndex / s.Equipment.SocketIndex — де перебуває самоцвіт
}
```

### Обчислені стати та DPS для окремого скіла (`EnumerateSkillStats`)

`EnumerateSkillStats(skillDetailsAddr)` надає доступ до контейнерів обчислених статів, які сама гра веде для одного скіла — включно із сімейством DPS-статів, що показує ігрова панель скілів. Передавайте `ActiveSkill::SkillDetailsAddr` з результату `EnumerateActiveSkills` **того самого кадру** (адреси скілів застарівають між кадрами та при зміні локації; застаріла адреса безпечно повертає порожній вектор — так само, як і хост, зібраний до появи цього API).

Кожен повернений `SkillStatEntry` — це `{SetIndex, StatId, Value}`:

- **`SetIndex 0` — набір статів поточного контексту скіла** — присутній у кожного скіла, персистентний (переживає закриті панелі) і є точним джерелом рядка DPS на панелі скілів.
- Наступні набори — це посегментні (per-part) набори статів скіла — для скілів призову/команди статистика сторони прислужника знаходиться саме там.
- `StatId` — це **індекс рядка Stats.dat + 1** (рантайм-ключ стата рушія; `0` — сентінел гри «немає стата»). Розв'язуйте назви, знявши дамп `Stats.dat`.
- `Value` — сирий `int32`; багато статів сімейства DPS зберігаються як число з фіксованою комою ×100.

Корисні рантайм-ID:

| StatId | Стат (рядок Stats.dat + 1) | Масштаб |
|---|---|---|
| 691 | `hundred_times_attacks_per_second` | ×100 |
| 692 | `hundred_times_damage_per_second` | ×100 |
| 695 | `hundred_times_casts_per_second` | ×100 |
| 1982 / 1983 | `hundred_times_average_damage_per_hit` / `..._per_skill_use` | ×100 |
| 694 | `base_spell_cast_time_ms` | мс |
| 2079 | `skill_show_average_damage_instead_of_dps` | прапорець |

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

Застереження, які варто знати:

- **Сімейство DPS — віртуальне.** Рушій обчислює ці стати через колбеки (`DPS = rate/100 × avg damage`) і зберігає результат лише для контекстів, які він відображав. Набір поточного контексту несе останнє значення, обчислене самою грою; альтернативні контексти (вкладки підказки інфузії, попередній перегляд зміни зброї) обчислюються транзієнтно при наведенні курсора і не читаються персистентно. Тому на монстрах з динамічними баффами шкоди значення можуть відставати від живої підказки на кілька відсотків — власний список скілів гри та її підказка так само розходяться між собою.
- **DPS прислужника живе на самому прислужнику.** Власні набори скіла призову описують лише самого прислужника; цифри "Basic Attack" у підказці беруться з `Actor` сутності прислужника — перелічіть сутності, знайдіть дружнього монстра, тоді `EnumerateActiveSkills(minion.Components.Actor)` → `EnumerateSkillStats(...)` для його атакуючого скіла.
- `EnumerateActiveSkills` повертає **два записи на кожну назву скіла** (різні контексти обчислення, напр. набори зброї) — опитуйте обидва, якщо шукаєте конкретний стат.

### Поля Entity

Кожна `Entity` (включно зі `snap.Player` і членами `snap.Entities`) несе той самий набір полів:

| Група | Поля |
|---|---|
| Ідентифікація | `Id`, `Address`, `EntityDetailsAddress`, `RenderComponentAddress`, `IsValid` |
| Класифікація | `EntityType`, `EntitySubtype`, `EntityState`, `Rarity`, `Reaction`, `Zone` (`NearbyZone`: InnerCircle≈60 / OuterCircle≈120 / Far) |
| Позиція | `GridPositionX`, `GridPositionY`, `TerrainHeight`, `WorldX/Y/Z`, `ModelBoundsZ` |
| Швидкі вітал-значення | `CurrentHP`, `MaxHP`, `CurrentES`, `MaxES` (позбавляє від виклику `ReadLife`, якщо потрібні лише сумарні значення) |
| Рядки | `Path` (`std::wstring`, `Metadata/...`), `PlayerName` (`std::wstring`), `TgtPath` (`std::string`, шлях до ассета) |
| Стан | `IsSleeping`, `IsChestOpened` |
| Компоненти | `Components` (під-структура `ComponentAddresses`) |

### Відстеження конкретної сутності

Якщо потрібно відстежувати одну сутність крізь кадри (наприклад, скриню, яку відкриває гравець) і не хочеться сканувати весь список сутностей кожного кадру, зареєструйте watch:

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

`FindById(id)` повертає `std::optional<Entity>` для одноразових пошуків, а `GetPlayer()` завжди повертає локального гравця.

### Предмети на землі (контейнери WorldItem)

Предмети, кинуті на землю, з'являються у `snap.Entities` як сутності з `EntityType::Item` за шляхом `Metadata/MiscellaneousObjects/WorldItem`. Це **сутності-контейнери** — вони не несуть напряму `Mods` / `Base` / `Stack` / `Sockets`. Справжня сутність предмета знаходиться на одну непрямість далі.

Щоб отримати внутрішню сутність предмета як звичайний снапшот `Entity`, використовуйте `Entities.GetWorldItemInner`:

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

`GetWorldItemInner` спрацьовує лише для справжніх контейнерів WorldItem — виклик з адресою предмета інвентаря поверне `std::nullopt`. Якщо вам потрібна та сама форма даних, що й для предметів інвентаря (без ручного обходу компонентів), сімейство `Inventory.ReadItem*` із наступного розділу прозоро автоматично розв'язує контейнери WorldItem.

---

## 8. Інвентар

`ctx()->Inventory.Scan(inventoryId)` запускає повторне сканування на стороні хоста. Використовуйте `-1`, щоб просканувати всі інвентарі.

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

Кожен `Inventory` також експонує структуру `Grid`, що описує, де інвентар намальовано на екрані:

```cpp
if (inv.Grid.Valid) {
    float originX = inv.Grid.GridScreenX;
    float originY = inv.Grid.GridScreenY;
    float cell    = inv.Grid.CellSize;
    // Slot (x, y) screen-space top-left = (originX + x*cell, originY + y*cell)
}
```

Щоб отримати окремий інвентар за id (повертає ту саму структуру з уже заповненим `Items`):

```cpp
PluginSDK::Inventory backpack = ctx()->Inventory.Get(/*inventoryId=*/1);   // 1 = MainInventory1, рюкзак 12x5
```

Або якщо потрібен лише вектор предметів без обгортки:

```cpp
std::vector<PluginSDK::InventoryItem> items = ctx()->Inventory.GetItems(1);
```

Поширені id: `1` — рюкзак (`MainInventory1`, 12x5), `12` — пояс із колбами, `13` — предмет на курсорі (`Cursor1`), `10002` — відкрита вкладка сховища гільдії (`PSDK_INVENTORY_ID_GUILD_STASH`). Вкладки власного сховища з'являються як додаткові id, поки їхня панель видима. Списки оновлюються лише після `Scan`: читайте їх через кадр-два (≥ 60 мс) і враховуйте, що сканування плагінів пропускаються, поки утримується блокування автоматизації хоста (`ctx()->Game.IsHostAutomationActive()`, §6).

### Моди предметів: два API, два рівні деталізації

`ComponentsService::ReadMods(addr)` повертає лише підсумкові прапорці (`IsCorrupted`, `IsRelic`, `IsSplit`, `IsMirrored`, `IsSynthesised`, `IsIdentified`, `Rarity`, `ItemLevel`, `RequiredLevel`, `CraftedModCount`). Він **не** несе списки модів за категоріями.

Для повної картини (підсумок + списки модів) використовуйте `InventoryService::ReadItemMods(entityAddr)`:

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

Інші прямі читання за сутністю (дешевше за повторне сканування, якщо у вас уже є адреса предмета):

```cpp
int          rarity = ctx()->Inventory.ReadItemRarity(item.Address);
int          stack  = ctx()->Inventory.ReadItemStackCount(item.Address);
std::string  base   = ctx()->Inventory.ReadItemBaseTypeName(item.Address);
std::string  uniq   = ctx()->Inventory.ReadItemUniqueName(item.Address);
std::string  path   = ctx()->Inventory.ReadItemPath(item.Address);
```

**Предмети на землі через API інвентаря.** Усі сім читань `Inventory.ReadItem*` вище (і `ReadItemMods`) приймають ЯК адреси предметів інвентаря, ТАК і адреси контейнерів WorldItem. Адреси контейнерів автоматично розв'язуються до внутрішнього предмета перед читанням, тож один і той самий шлях коду плагіна працює і для предметів у сумках, і для предметів на землі:

```cpp
// `addr` може бути або адресою предмета інвентаря, або контейнером WorldItem.
PluginSDK::ItemMods im = ctx()->Inventory.ReadItemMods(addr);
int          rarity   = ctx()->Inventory.ReadItemRarity(addr);
std::string  baseName = ctx()->Inventory.ReadItemBaseTypeName(addr);
```

Якщо вам потрібні адреси компонентів внутрішнього предмета напряму (наприклад, щоб викликати `ctx()->Components.ReadStack(...)` або пройтися по сокетах), використовуйте натомість `Entities.GetWorldItemInner` із розділу 7.

**Текст мода у стилі гри + базові / агреговані статистики (v6, 2026-06-24).** Відформатуйте будь-який ключ статистики в той самий текст, який показує внутрішньоігровий тултіп, і прочитайте базові захисні значення предмета та агреговані властивості мап/вейстонів:

```cpp
// Відрендерити мод так, як це робить гра ("19% increased Monster Damage").
for (const auto& m : im.ExplicitMods) {
    std::string text = ctx()->Inventory.FormatStat(m.StatKey, m.Value0, m.Value1);
    if (!text.empty()) { /* відобразити `text` */ }
}

// Базові захисні значення предмета. EnergyShield — це внутрішньоігрове (обчислене) значення;
// Ward/Armour/Evasion — базові значення предмета. Valid == false, якщо предмет
// не має компонента Armour (валюта, самоцвіти, ювелірні вироби, вейстони тощо).
PluginSDK::ItemBaseStats bs = ctx()->Inventory.ReadItemBaseStats(item.Address);
if (bs.Valid) { /* bs.EnergyShield, bs.Ward, bs.Armour, bs.Evasion */ }

// Агреговані статистики за ключем stat id — наприклад, Item Rarity вейстона (8206),
// Pack Size (8207), Monster Rarity (8208), Monster Effectiveness (8209),
// Waystone Drop Chance (8210).
for (const auto& [statId, value] : ctx()->Inventory.ReadItemAggregatedStats(item.Address)) {
    // відобразіть statId -> мітку самостійно; значення є знаковими відсотками
}
```

`FormatStat` використовує набір описів статистик `.csd` хоста (завантажується при першому використанні), тому повертає порожній рядок, поки ці дані не готові — використовуйте запасний варіант з необробленими полями `Mod`. `ReadItemBaseStats` / `ReadItemAggregatedStats` обидва приймають як адреси предметів інвентаря, так і адреси контейнерів WorldItem.

**Локалізований текст предметів (хост 347+).** Назви предметів і модів надходять мовою ігрового клієнта в UTF-8: `InventoryItem.BaseTypeName` / `UniqueName`, `ReadItemBaseTypeName` / `ReadItemUniqueName`, `Mod.AffixName`, `Base.BaseTypeName`, `Flask.Name` / `Flask.BaseType`, `Charm.Name` / `Charm.BaseType`, `Player.Name` і `MonsterMod.Name`. У корейському клієнті Seal Relic називається `인장 유물`, а не `Seal Relic`. Хости до 347 перетворювали кожен не-ASCII символ на `?` (`?? ??`). `Path`, `Mod.Name`, `Mod.StatKey` і `Mod.Id` залишаються ASCII-ідентифікаторами. Неідентифікований унікальний предмет отримує назву за своїм артом, англійською. Порівнюйте ці рядки побайтово або без урахування регістру лише для ASCII: `std::tolower` на звичайному `char` не працює з UTF-8. `Ui.FindPanelByStringId` теж порівнює id в UTF-8, у тому самому вигляді, у якому його повертають `Ui.GetText` / `Ui.GetStringId`.

`FormatStat` завжди повертає англійський текст. `FormatStatLocalized` повертає той самий текст обраною вами мовою гри, щоб плагін міг звірятися з тим, що гравець бачить у грі:

```cpp
// "Korean", "Russian", "Simplified Chinese", ... або "ko", "ru", "zh-CN", ...
bool pending = false;
std::string ko = ctx()->Inventory.FormatStatLocalized(m.StatKey, m.Value0, m.Value1, "Korean", &pending);
if (pending) {
    // Хост ще завантажує цю мову: запитайте знову в одному з наступних кадрів, порожній результат не кешуйте.
} else if (ko.empty()) {
    // Тексту немає: невідома мова чи статистика, хост, у якого не завантажився набір .csd, або хост до 347.
}
```

Мови: `English`, `French`, `German`, `Portuguese`, `Russian`, `Thai`, `Traditional Chinese`, `Simplified Chinese`, `Spanish`, `Korean`, `Japanese` (регістр літер не має значення) або короткі коди `en`, `fr`, `de`, `pt`/`pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko`, `ja`. `nullptr`, `""` і `"English"` повертають текст `FormatStat`. Перший запит мови, коли набір `.csd` хоста вже завантажено, розбирає цю мову у фоні значно швидше за секунду; до того виклик повертає порожній рядок і встановлює `pending`. Хост бере текст із файлів `.csd`, які він і так завантажує і які містять усі мови, тому нічого додатково не завантажується. Статистика, яку гра так і не переклала, зберігає англійський текст, як і в грі; хост, який не може прочитати свій `stat_descriptions.csd`, відповідає на кожну статистику англійською. Хост не визначає мову клієнта: передавайте потрібну вам. Наприклад, плагін, який уже розпізнає напис Highlight Items, знає, якою мовою працює клієнт.

---

## 9. UI-дерево

UI-дерево гри експонується як адреси елементів типу `uintptr_t`. Почніть з кореня, обходьте дітей, читайте поля елементів.

Чистий спосіб знайти відому панель за її `StringId`:

```cpp
uintptr_t gameUiRoot = ctx()->Ui.GetGameUiRoot();
uintptr_t invPanel   = ctx()->Ui.FindPanelByStringId(gameUiRoot, "Inventory");
if (invPanel && ctx()->Ui.IsVisible(invPanel)) {
    // panel is on-screen
}
```

Ручний обхід дерева, якщо StringId невідомий:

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

На клієнтах 0.5.x `GetStringId` і `GetText` читають те саме поле: відображуваний текст елемента в UTF-8 мовою клієнта (`Highlight Items` на англійському клієнті, `아이템 강조하기` на корейському). Це не ідентифікатор, незалежний від мови, тож id, з яким ви порівнюєте, має бути відомий для кожної мови клієнта: натомість порівнюйте ім'я елемента керування (нижче) або шукайте елемент за структурою.

> **Примітка щодо 0.5.x.** `Ui.GetStringId()` стежить за патчами гри й повертає відображуваний текст елемента — той самий рядок, що й `GetText()`. (Для *числового* StringId, у який field-листки HUD випробування рендерять свої значення — це інше поле, ніж `GetText()` — `SekhemaHelper` читає `ctx()->Sekhema.GetUiStringId()`.)

### Імена елементів керування та пошук (`GetControlName`, `FindElements`)

Багато елементів UI також мають **ім'я елемента керування** (control name): внутрішнє ім'я елемента в рушії (`death_screen`, `respawn_button`, `NPCBuyWindow`), однакове для всіх мов клієнта. Кнопка зазвичай має ім'я елемента керування й не має тексту; її дочірній напис має текст і не має імені. Елементи без імені повертають `""`.

```cpp
std::string name = ctx()->Ui.GetControlName(element);   // "", якщо елемент не має імені
```

`FindElements` шукає під коренем у ширину (спершу найближчі до кореня рівні) елементи, чиє ім'я елемента керування дорівнює тексту (`UiMatchKind::ControlName`), починається з нього (`UiMatchKind::ControlNamePrefix`) або чий локалізований текст дорівнює йому (`UiMatchKind::StringId`):

```cpp
using PluginSDK::UiMatchKind;
// root 0 = GetGameUiRoot(); visibleOnly: сам елемент і кожен предок до кореня мають бути видимими
auto screens = ctx()->Ui.FindElements(0, "death_screen", UiMatchKind::ControlName, /*maxDepth*/ 12,
                                      /*visibleOnly*/ true, /*maxResults*/ 1);
if (!screens.empty()) {
    auto buttons = ctx()->Ui.FindElements(screens[0], "respawn_at_checkpoint_button",
                                          UiMatchKind::ControlName, 8, true, 1);
    float x, y, w, h;
    if (!buttons.empty() && ctx()->Ui.ComputeScreenRect(buttons[0], x, y, w, h)) { /* клікнути в центр */ }
}
```

Хост обмежує кожен виклик: `maxDepth` обрізається до 32, читається не більше 4000 елементів, у кожного елемента переглядається не більше 2048 нащадків. `IsVisible()` перевіряє лише власний прапорець елемента; `FindElements(..., visibleOnly = true)` перевіряє весь ланцюжок предків. Шукайте від найменшого відомого кореня (панелі, яку ви вже колись знайшли) і не шукайте щокадру: пошук по всьому дереву коштує одне читання пам'яті на елемент. Імена елементів керування з'ясовують наживо (дамп UI з `GetControlName` для кожного елемента); те, що ім'я збігається з id елемента у файлах `.ui` гри, — добра перша здогадка, а не правило. `HasControlNames()` / `HasFindElements()` дорівнюють false на хості, старішому за desktop 365, де обидва виклики повертають порожні результати.

---

## 10. Render і проєкція

Три проєкційні хелпери, дві системи координат.

**Перспектива (3D world → screen)** — та сама проєкція, якою гра малює об'єкти у світі. Підходить для табличок з іменами, маркерів дебагу, індикаторів цілей:

```cpp
float sx, sy;
if (ctx()->Render.WorldToScreen(e.WorldX, e.WorldY, e.WorldZ, sx, sy)) {
    ImGui::GetBackgroundDrawList()->AddCircleFilled({sx, sy}, 4.f, IM_COL32(255,0,0,255));
}
```

**Ізометрія (grid → minimap)** — для оверлеїв на кшталт радара, що малюються на великій або міні-мапі. Вони враховують зум, панорамування й обертання видимої мапи:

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

Для пакетної математики (без виклику функції на кожну сутність) візьміть трансформацію один раз і виконуйте проєкцію inline:

```cpp
PluginSDK::MapTransform t = ctx()->Render.GetLargeMapTransform();
if (t.IsVisible) {
    // dx = gx - t.PlayerGridX; dy = gy - t.PlayerGridY;
    // sx = t.CenterX + (dx - dy) * t.ScaleX;
    // sy = t.CenterY + (worldZ * worldToGrid - (dx + dy)) * t.ScaleY;
}
// And ctx()->Render.GetMiniMapTransform() for the minimap.
```

Дивіться `Plugins/Radar/src/Radar.cpp` для робочого радара, побудованого виключно на цих викликах.

---

## 11. Рельєф і сітка прохідності

Сітка прохідності — це бітмап з 4 бітами на тайл, який показує, на які клітинки рельєфу гравець може ступити. Хост оновлює її при кожній зміні локації; плагіни отримують стабільний хендл, що живе, доки плагін його не звільнить (через RAII).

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

`Width()` рахує клітинки, по дві на байт, тож рядок займає `Width() / 2` байт. `HeightGridHandle` дзеркалить ту саму форму, але містить один `float` на тайл (`Data()` — `const float*`, плюс `ElementCount()` і `SizeBytes()`).

**Не підписуйтеся на `OnAreaChange`, щоб оновити хендл.** Подія спрацьовує, коли воркер хоста виявляє зміну локації, але нова сітка прохідності може ще не бути розібраною — і ви триматимете застарілий вказівник один-два кадри. Замість цього опитуйте щокадру в `DrawUI`:

```cpp
auto current = ctx()->Terrain.GetWalkableGrid();
if (current.Data() != m_walkable.Data()) {
    m_walkable = std::move(current);   // swap when the host re-parses
}
```

Це дешево (один виклик ABI + одне порівняння вказівників). Дивіться `Plugins/Radar/src/Radar.cpp` для production-версії.

Інші аксесори рельєфу:

```cpp
bool  ok        = ctx()->Terrain.IsWalkable(gx, gy);
float worldZ    = ctx()->Terrain.GetTerrainHeight(gx, gy);
float worldToG  = ctx()->Terrain.GetWorldToGridConvertor();

ctx()->Terrain.EnumerateTgtLocations([](const PluginSDK::TgtLocation& loc) {
    // loc.Path, loc.TileX, loc.TileY, loc.X, loc.Y
    return true;  // continue
});
```

### Згенеровані кімнати (`GetAreaRooms`)

Локація збирається з кімнат (файли `.arm`). `GetAreaRooms()` перелічує іменовані кімнати поточної локації — той самий список, з яким вбудований радар хоста зіставляє свої цілі-кімнати (`RoomPattern` у `Resources/radar/room_targets.json`), — з межами й центром кожної кімнати.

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

- Клітинки сітки — це одиниці `IsWalkable`, сітки прохідності та сіткових позицій сутностей.
- `GridX` / `GridY` — точка, від якої відштовхуються цілі-кімнати радара. Перед побудовою шляху радар прив'язує її до прохідної клітинки; сам центр може бути непрохідним, тому прив'яжіть його так само, перш ніж будувати до нього шлях.
- `IsWalkable(gx, gy)` правильно читає упаковану сітку прохідності на хостах, де є `GetAreaRooms` (`Supported == true`). Старіші хости читають у ньому не той байт; якщо потрібно їх підтримувати, розкодовуйте `GetWalkableGrid()`, як показано вище.
- `Matches(pattern)` застосовує правило `RoomPattern` радара: збігатися має все ім'я цілком, регістр ASCII не враховується, `*` відповідає будь-якій послідовності символів, інших символів підстановки немає. `"*Ritual*"` збігається з `.../Rooms/Ritual_02.arm`, а `"Ritual_02.arm"` — ні. Порожній шаблон не збігається ні з чим.
- `Ready == false` поза грою, під час завантаження і поки хост ще читає нову локацію: кімнати цієї локації поки невідомі. Не використовуйте список попередньої локації; запитайте знову в одному з наступних кадрів. Готовий список може бути порожнім. `Supported == false` на старішому хості.
- Кімнати без шляху до ресурсу до списку не потрапляють. Не кожна лігова механіка на кожній мапі є окремою кімнатою.

`GetAreaRooms()` копіює всі кімнати (близько 2 µs для типової локації з 40 кімнат, близько 10 µs для 200). Щоб копіювати лише тоді, коли список змінюється, зберігайте останній результат і порівнюйте його `Revision` з `GetAreaRoomsRevision()`. Ненульова ревізія позначає один опублікований список і ніколи не повторюється для іншого списку, поки програма працює; поки список не готовий, ревізія дорівнює 0.

```cpp
// PluginSDK::AreaRooms m_rooms;  (a plugin member)
if (!m_rooms.Supported || ctx()->Terrain.GetAreaRoomsRevision() != m_rooms.Revision)
    m_rooms = ctx()->Terrain.GetAreaRooms();   // Ready, Revision, Rooms
```

---

## 12. Події

Підпишіться на події, які емітує хост. Кожен `Subscribe` повертає `Token`, який пізніше можна передати в `Unsubscribe`. Деструктор `EventsService` (спрацьовує при вимкненні або вивантаженні плагіна) автоматично звільняє все, що лишилося — тому суворо вручну відписуватися *не обов'язково*, але це гарний тон.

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

Чотири види подій — `AreaChange`, `Frame`, `GameAttached`, `GameDetached`. Є також узагальнений `Subscribe(EventKind, callback)`, якщо вам зручніше будувати таблицю диспетчеризації.

`const_cast` обов'язковий, тому що `Events` мутує свою внутрішню мапу токенів. Базовий клас повертає `const Context*`, щоб важче було випадково змінити інші сервіси.

### Групування підписок

Якщо ваш плагін володіє кількома підписками, патерн з `ExamplePlugin` — це чистий спосіб тримати enable/disable симетричними: складіть токени й лічильники в одну структуру стану й маршрутизуйте все через одну пару `SubscribeAll/UnsubscribeAll`:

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

Дивіться `Plugins/ExamplePlugin/examples/ExampleEvents.h` для повного патерну.

---

## 13. OverlayService — захоплення вводу, Useless-сутності та розширене сканування сутностей

`ctx()->Overlay` надає три запити на плагін, що змінюють поведінку всього хоста. Хост зберігає стан кожного плагіна за його вказівником `this` і об'єднує їх через OR із власними вбудованими прапорцями (видимість головного меню, блокування AutoCraft, вбудований хостовий засіб вибору сутностей з мапи, прапорці кожного іншого плагіна). Автоматично скидаються при вимкненні/вивантаженні плагіна — плагін, що впав або має помилку, не може назавжди залишити оверлей у некоректному стані.

### SetIncludeSleepingEntities

За замовчуванням `EntitiesService.Enumerate` і `Snapshot.Entities` приховують сутності з `EntityState::Useless` (фільтр «сплячих» хоста, який відкидає далеких неактивних монстрів / NPC / скрині). Це обмежує вартість снапшота за кадр — у типовій локації є сотні Useless-сутностей, які плагіну не потрібні.

Для UI вибору на мапі та переглядачів налагоджування, яким потрібен повний пул сутностей локації (щоб користувач міг клікнути на ще неактивну сутність), вимкніть фільтр:

```cpp
ctx()->Overlay.SetIncludeSleepingEntities(true);
// Тепер ctx()->Entities.Enumerate бачить і Useless-сутності (мертві монстри,
// відкриті скрині, ...). Це НЕ змушує хост читати далекі сутності:
// для цього є SetEntityScanFlags(EntityScan::IncludeSleeping) нижче.
```

Попри назву, цей запит лише повертає у видачу сутності зі станом `EntityState::Useless`; він не розширює те, що читає хост. **Вартість:** приблизно +5–15% CPU снапшота за кадр під час увімкнення. Залишайте ВИМКНЕНИМ, якщо не потрібно.

### SetEntityScanFlags

За замовчуванням список сутностей хоста містить сутності з ігрової колекції активних сутностей (приблизно мережева бульбашка навколо гравця) без декоративних id (`>= 0x40000000`). `SetEntityScanFlags` розширює те, що читає хост, одразу для всіх плагінів, поки про це просить хоча б один плагін (desktop 365+; на старіших хостах `HasEntityScanFlags()` дорівнює false, а виклик нічого не робить):

```cpp
using PluginSDK::EntityScan;
ctx()->Overlay.SetEntityScanFlags(EntityScan::IncludeSleeping);  // + колекція сплячих сутностей, декоративні id
ctx()->Overlay.SetEntityScanFlags(EntityScan::StashObjects);     // тримати список об'єктів сховища (§6); включає IncludeSleeping
ctx()->Overlay.SetEntityScanFlags(0);                            // зняти запит
```

- `IncludeSleeping`: список сутностей також містить ігрову колекцію сплячих сутностей (`Entity::IsSleeping == true`) і декоративні id з колекції активних сутностей. Для Useless-сутностей і далі потрібен `SetIncludeSleepingEntities(true)`.
- `StashObjects`: `GameService::EnumerateStashObjects` відповідає (без цього прапорця він повертає `std::nullopt`).
- Невідомі біти ігноруються. Кожен виклик замінює попередні прапорці цього плагіна.

**Вартість:** читання колекції сплячих сутностей — найдорожча частина обходу сутностей хостом у щільних локаціях, і снапшот кожного плагіна зростає разом із нею. Тримайте прапорці лише доки вони потрібні (наприклад, `StashObjects` у містах і схованках) і знімайте їх через `SetEntityScanFlags(0)`.

### SetWantsOverlayInput

Вікно оверлея зазвичай є **наскрізним** (`WS_EX_TRANSPARENT`): кожен клік миші проходить безпосередньо до гри під ним. Це правильне значення за замовчуванням для оверлеїв лише для читання (радар, смуги здоров'я, показники DPS) — гравець продовжує грати, не помічаючи оверлея.

Щойно плагін хоче, щоб користувач **клікнув по чомусь всередині оверлея** — підтвердив спливне вікно, вибрав сутність на мапі, перетягнув маркер — це значення за замовчуванням ламається. `SetWantsOverlayInput(true)` просить хост почати захоплювати кліки миші там, де ваші ImGui-вікна їх перекривають:

```cpp
ctx()->Overlay.SetWantsOverlayInput(true);
// ...
// Коли завершено (користувач вибрав, закрив спливне вікно, натиснув Escape):
ctx()->Overlay.SetWantsOverlayInput(false);
```

Логіка хоста за кадр захоплює кліки ЛИШЕ там, де курсор знаходиться над видимим ImGui-вікном — будь-де ще наскрізний режим зберігається, тому гравець може рухатися/атакувати/підбирати предмети навколо вашого спливного вікна.

**Область дії (важливо):**

- **Кнопки миші (ЛКМ/ПКМ):** ТАК — управляється цим прапорцем.
- **Позиція миші / наведення:** ЗАВЖДИ працює незалежно. Підказки при наведенні не потребують цього прапорця.
- **Клавіатура:** ЗАВЖДИ надходить до плагіна через WindowProc хоста, незалежно від цього прапорця. `ImGui::IsKeyPressed(ImGuiKey_Escape)` працює в будь-якому разі.

### Застереження щодо фонового списку малювання — ПРОЧИТАЙТЕ ЦЕ для плагінів вибору на мапі

Якщо ви малюєте кліковні маркери через `ImGui::GetBackgroundDrawList()` (типово для радарних або великомапних оверлеїв), фоновий список малювання не має підтримки ImGui-вікна. Хостова перевірка попадання обходить `ctx->Windows`, нічого не знаходить під курсором і знову вмикає наскрізний режим — ваші маркери видимі, але на них не можна клікнути.

Виправлення: відкрийте справжнє ImGui-вікно, що охоплює область вашого засобу вибору, і розмістіть всередині `ImGui::InvisibleButton`. Саме вікно перевіряє хост; InvisibleButton дає вам `ImGui::IsItemClicked()` для визначення кліків. Схема:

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

// Малюйте маркери через ImGui::GetForegroundDrawList() (або GetWindowDrawList()):
ImDrawList* dl = ImGui::GetForegroundDrawList();
ctx()->Terrain.EnumerateTgtLocations([&](const auto& tgt) {
    float sx, sy;
    if (ctx()->Render.GridToLargeMap(tgt.X, tgt.Y, 0.f, sx, sy)) {
        ImVec2 mp = ImGui::GetMousePos();
        bool hovered = std::hypot(mp.x - sx, mp.y - sy) < 12.f;
        dl->AddCircleFilled({sx, sy}, 8.f, hovered ? 0xFF00FFFF : 0xFFFFFF00);
        if (clickedThisFrame && hovered) {
            // користувач вибрав цей POI
        }
    }
    return true;
});
ImGui::End();
```

Менші вікна, що охоплюють лише область вибору, працюють так само — хост не переймається розміром, лише тим, що якесь вікно знаходиться під курсором.

### Практичний приклад — Додавання POI з мапи

```cpp
class RadarPlugin : public PluginSDK::Plugin {
    bool m_pickerMode = false;

    void DrawUI() override {
        if (!ctx()->Game.IsInGame()) return;
        ImGui::SetCurrentContext((ImGuiContext*)ctx()->ImGuiContext);

        // Перемикання гарячою клавішею. Клавіатура надходить до плагіна незалежно від стану
        // захоплення, тому це працює, навіть коли оверлей є наскрізним.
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
        // ... UI засобу вибору (дивіться розділ «Застереження щодо фонового
        //     списку малювання» вище для патерну ImGui::Begin + InvisibleButton).
    }

    void OnDisable() override {
        // Перестраховка. Хост також скидає прапорці при вимкненні, але явне
        // очищення підтримує узгодженість стану, якщо між OnDisable і
        // обробкою PluginManager спрацює синхронний кадр.
        ctx()->Overlay.SetIncludeSleepingEntities(false);
        ctx()->Overlay.SetWantsOverlayInput     (false);
    }
};
```

### Інформаційні вікна: `PluginSDK::InfoWindow` (`PluginInfoWindow.h`)

Малюйте вікно, що показує інформацію (лічильник, список, таймер), через `PluginSDK::InfoWindow` замість `ImGui::Begin` (desktop 366+). Тоді хост дає йому ту саму кнопку з шестернею, що й власним вікнам: **Закріпити вікно**, **Режим оверлея гри** (вимкнено: вікно залишає гру й може стояти будь-де на екранах користувача), **Скинути положення** та **Закрити**. Хост запам'ятовує положення й розмір вікна окремо в грі та поза нею, а також чи воно згорнуте, у власному файлі за ключем із id вашого плагіна та id вікна, тому плагін не зберігає для нього жодного положення. Плагіни, які його використовують, потребують desktop 366 (`min_host_version` 366 у `tools/plugin_publish/plugins.json`).

```cpp
#include "../../POEFixer/plugin_sdk/PluginInfoWindow.h"

void DrawUI() override {
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
    if (!m_showList) return;
    PluginSDK::InfoWindowOptions o;
    o.id = "list";                            // стабільний: 1-48 символів із [A-Za-z0-9_.-]
    o.title = "Skill DPS";                    // nullptr для вікна з ImGuiWindowFlags_NoTitleBar
    o.flags = ImGuiWindowFlags_AlwaysAutoResize;
    o.defaultPos = ImVec2(40, 200);
    o.legacyPos = ImVec2(m_oldX, m_oldY);     // позиція, яку ви зберегли раніше: один раз заповнює сховище хоста
    ImGui::SetNextWindowBgAlpha(0.8f);        // стиль рівня вікна задається перед вікном...
    {
        PluginSDK::InfoWindow window(ctx()->Overlay, o, &m_showList);   // кнопка Закрити скидає m_showList
        if (window) ImGui::Text("...");
    }                                         // ...тут вікно закінчується: знімайте стилі після цього місця
    if (!m_showList) SaveSettings();
}
```

Правила:

- Викликайте його лише з `DrawUI`. Воно нічого не малює, коли вікно закрите, згорнуте або в цьому кадрі не показується.
- Ніколи не викликайте для нього `SetNextWindowPos` чи `SetNextWindowCollapsed`, а `SetNextWindowSize` — лише для вікна з `AlwaysAutoResize` / `NoResize`: решта належить хосту.
- Стиль рівня вікна (`PushStyleVar`, `PushStyleColor`, `SetNextWindowBgAlpha`, `SetNextWindowSizeConstraints`) задавайте перед вікном, а знімайте після його завершення, але ніколи між ними. Поза грою вікно малюється в іншому ImGui-контексті: поки вікно відкрите, хост прив'язує до нього ваш плагін (`ctx()->ImGuiContext` слідує за ним), а наприкінці прив'язує назад.
- Усередині вікна малюйте лише в самому вікні (без `GetForegroundDrawList()`), а `ImGui::GetIO().MousePos` порівнюйте з позиціями на екрані гри лише доки `window.Detached()` дорівнює false.
- Залиште свої внутрішньоігрові прапорці click-through (`NoInputs` або `NoMove`, поки ваші налаштування закриті): хост знімає їх лише доки вікно перебуває поза грою.
- На хості старшому за 366 той самий код малює звичайне вікно ImGui у позиції `legacyPos` / `defaultPos`, без шестірні.

### Життєвий цикл та агрегація

- Усі запити є **ідемпотентними** — подвійний виклик `Set(true)` є no-op; лічильник не подвоюється.
- Усі **об'єднуються через OR** із власним станом хоста та запитами кожного іншого плагіна. Декілька плагінів у режимі вибору одночасно чудово співіснують.
- Хост **автоматично скидає** всі прапорці плагіна при його вимкненні (через вкладку Plugins, вимкненні після збою або завершенні роботи). Збій посеред кадру не залишить оверлей назавжди у режимі захоплення — але добре поведені плагіни все одно поєднують виклики on/off, щоб інші плагіни та гра лишались чутливими.
- **Затримка:** виклик Set оновлює прапорець синхронно, але ефективна зміна поведінки проявляється на наступному кадрі хоста (введення оверлея) або наступному тіку воркера GameClient (фільтри сутностей, сканування сутностей, список об'єктів сховища). Субкадрово, непомітно.
- Усі методи **безпечно викликати з будь-якого потоку**.

### Виведення на контролер (`ctx()->Gamepad`)

Плагін може натискати кнопки на контролері самої гри (desktop 366+) так само, як це роблять AutoPot і Hotkeys хоста. Хост додає натискання до того, що гравець натискає на контролері, вибраному в грі (XInput). Він не встановлює віртуального контролера чи драйвера, а натискання доходить до гри, лише поки гра в режимі контролера і на передньому плані власне вікно гри.

```cpp
void OnEnable(bool) override {
    if (ctx()->Gamepad.IsSupported()) ctx()->Gamepad.RequestOutput(true);   // поки функцію ввімкнено
}

// У власному робочому потоці, ніколи в DrawUI: Pulse може блокуватися на кілька сотень мілісекунд.
void Press() {
    if (ctx()->Game.IsHostAutomationActive()) return;
    if (!ctx()->Gamepad.GetState().Ready()) return;   // наприклад, KeyboardMode або NotInFront: фокус має інше вікно
    switch (ctx()->Gamepad.Pulse(PluginSDK::GamepadButton::X, 120)) {
    case PluginSDK::GamepadPulseResult::Admitted: break;   // уже на шляху до гри
    case PluginSDK::GamepadPulseResult::Refused:  break;   // не зараз, нічого не натиснуто: спробуйте пізніше
    default: break;                                        // NotRequested, HostAutomation, NotEnabled, ...
    }
}

void OnDisable() override {
    ctx()->Gamepad.Cancel();                 // відпустити все, що ще утримується
    ctx()->Gamepad.RequestOutput(false);
}
```

Правила:

- **Спершу запитайте виведення.** Викликайте `RequestOutput(true)`, поки ввімкнена функція, яка натискає кнопки, а не навколо кожного натискання: хост під'єднується до контролера гри, лише поки його хтось запитує (ваш плагін, AutoPot або Hotkeys), і від'єднується, коли зупиняється останній із них. Без запиту `Pulse` відповідає `NotRequested`. `RequestOutput(false)` відкликає запит і відпускає кнопки, які ваш плагін ще утримує. Хост знімає ваш запит, коли плагін вимикається, вивантажується або зазнає збою. Перший запит виділяє вашому плагіну один із 16 слотів виведення, який залишається за ним, доки плагін не буде вимкнено або вивантажено, зокрема й після відкликання запиту; коли вільного слота немає, `RequestOutput(true)` повертає `false` (спробуйте пізніше).
- **Натискання завершується саме.** `Pulse(button, holdMs, holdLeftTrigger)` утримує кнопку `holdMs` (100–9950 мс), а потім відпускає її. `holdLeftTrigger` утримує LT стільки ж часу (комбінації LT + кнопка). `Cancel()` відпускає всі кнопки, які ще утримують натискання вашого плагіна, і ніколи не відпускає натискання іншого плагіна чи хоста.
- **Інтервал повтору.** Ту саму кнопку можна натиснути знову, коли після прийняття натискання мине час утримання плюс приблизно 100 мс, тому одна кнопка повторюється не частіше ніж раз на 200 мс. Натискання раніше цього строку відповідає `Refused`, поки `GetState().Status` дорівнює `Ready`. Ці інтервали стосуються лише вашого плагіна.
- **Утримувані кнопки об'єднуються.** Кнопка, яку утримує ваш плагін, об'єднується з тією самою кнопкою, натиснутою гравцем, AutoPot, Hotkeys або іншим плагіном: поки вона утримується, їхні натискання цієї кнопки не створюють у грі нового натискання. Утримуйте кнопку лише стільки, скільки потрібно грі.
- **`Refused` можна безпечно повторити**: нічого не було натиснуто. `Admitted` означає, що натискання передано грі, а не що гра його прочитала.
- **Не під час автоматизації хоста.** Поки автоматизація хоста керує введенням у грі (`ctx()->Game.IsHostAutomationActive()`), `Pulse` відповідає `HostAutomation`, а натискання, яке ваш плагін ще утримує в момент її початку, відпускається.
- **Потоки.** Кожен виклик потокобезпечний. Викликайте `Pulse` і `Cancel` з власного робочого потоку, ніколи з `DrawUI`.
- **Режим введення гри.** `GetState().ControllerUi` дорівнює `1`, поки гра показує інтерфейс для контролера, `0` — для інтерфейсу миші та клавіатури і `-1` поза грою. У режимі миші та клавіатури статус дорівнює `KeyboardMode`, і натискання відхиляються: тоді надсилайте власні клавіші та кліки.
- **Значення статусу**: `Idle` (ніхто не запитує виведення), `WaitingForGame`, `NoController` (у грі не вибрано контролер), `KeyboardMode`, `Ready` (натискання може дійти до гри зараз), `NotInFront` (фокус має інше вікно, зокрема власне вікно меню POEFixer: натискання відхиляються), `UnsupportedBuild`, `Busy` (виведення на контролер гри зайняв інший POEFixer), `Error` (відновлюється саме), `UnsupportedController` (вибраний контролер — не XInput), `ForeignHook` (введення контролера змінює інша програма), `IncompatibleBridge` (перезапустіть гру), `Unsupported` (хост, старіший за 366). `GetState().Port` — індекс користувача XInput, який читає гра, поки статус `Ready` або `NotInFront`, інакше `-1`. `ctx()->Game.IsForeground()` також вважає грою власні вікна POEFixer; для натискань на контролері орієнтуйтеся на `GetState().Ready()`.
- **Кнопки**: `A`, `B`, `X`, `Y`, `Start`, `Back`, `DPadUp`, `DPadDown`, `DPadLeft`, `DPadRight`, `LB`, `RB`, `LS`, `RS` (натискання стіків), `LT`, `RT` (тригери, натиснуті до кінця). Кнопку Guide надіслати не можна, а стіки ніколи не рухаються.
- На хості, старішому за 366, `IsSupported()` дорівнює false, `RequestOutput` повертає false, `Pulse` відповідає `Unsupported`, а `GetState().Status` дорівнює `Unsupported`. Плагін, що натискає кнопки, потребує `min_host_version` 366 (`tools/plugin_publish/plugins.json`).

---

## 14. Prices — ціни предметів, завантажені хостом

Хост завантажує ринкові ціни **один раз за сесію** з [poe2scout](https://poe2scout.com) у фоновому потоці й надає їх кожному плагіну через `ctx()->Prices`. Плагіни **не** отримують ціни самостійно — за вбудованим радаром, оверлеями хоста та всіма плагінами стоїть єдина спільна база даних цін, тому API викликається один раз, а не по одному разу на споживача.

- **Ліга** цін обирається користувачем у **Конфігурація → Налаштування** (за замовчуванням *Runes of Aldur*) і зберігається на стороні хоста. Плагіни завжди зчитують обрану користувачем лігу; самостійно вибрати її не можна.
- Завантаження є **одноразовим з відкотом за категоріями** (повтор через 1 → 5 → 10 → 20 → 30 → 60 хв при помилці, потім відмова до перезапуску додатку). **Регулярного оновлення немає** — ціни стабільні протягом усієї сесії.
- Кожна ціна є **деномінованою в Chaos**. `GetRates()` надає конвертацію Divine / Exalted, якщо хочете відображати в цих одиницях.

### Отримання ціни

```cpp
PluginSDK::PriceResult p = ctx()->Prices.LookupPrice("Divine Orb");
if (p.found) {
    ctx()->Log.Info(("Divine Orb = " + std::to_string(p.chaos) + "c").c_str());
    // p.category — яке сховище poe2scout збіглося (currency, fragments, runes,
    // …, або категорія унікального предмета). Зручно для розгалуження currency vs. unique.
}
```

`LookupPrice` приймає **відображувану назву** предмета (назву валюти, унікальної або базового типу) і виконує нечітке зіставлення на стороні хоста по всіх завантажених категоріях. Збіг не знайдено → `found == false`, усі ціни нульові.

| Поле `PriceResult` | Тип | Значення |
|---|---|---|
| `found`    | `bool`        | Ціну знайдено |
| `chaos`    | `float`       | Ціна в Chaos Orbs (канонічна одиниця) |
| `divine`   | `float`       | Та сама ціна в Divine Orbs |
| `exalt`    | `float`       | Та сама ціна в Exalted Orbs |
| `category` | `std::string` | Категорія poe2scout, що збіглася (currency / fragments / runes / … / категорія унікального) |

### Курси та стан завантаження

```cpp
PluginSDK::PriceRates  r = ctx()->Prices.GetRates();   // divineInChaos, exaltedInChaos
PluginSDK::PriceStatus s = ctx()->Prices.GetStatus();
if (!s.loaded) {
    // Ще не готово (завантажується або всі категорії зазнали помилки).
    // s.catsOk / s.catsPending / s.catsFailed показують, наскільки далеко просунувся завантажувач.
}
```

`GetStatus().loaded` — це ворота для перевірки перед відображенням цін — стає `true` лише після того, як надійшли курси конвертації і принаймні перша категорія. До того часу відображайте стан «завантаження цін…» замість нулів.

---

## 15. Пристрої Runeshape

`ctx()->Runeshape` надає пристрої **Expedition2Encounter** («Runeshape»), які хост знайшов у поточній локації, разом із нагородою, яку давав би кожен рецепт. Хост сам обходить ланцюжок пристрою і виконує офлайн-зіставлення рецепта; ваш плагін просто читає результат. Саме це живить тег нагороди вбудованого радара і вікно Runeshape в NinjaPricer — сторонній плагін може відрисовувати ті самі дані.

```cpp
for (const PluginSDK::Runeshape& rs : ctx()->Runeshape.Runeshapes()) {
    // rs.color надає кожному пристрою власний колір (для групування/підфарбовування).
    // rs.bestIndex — індекс найдорожчої нагороди (або -1).
    for (const PluginSDK::RuneshapeReward& rw : ctx()->Runeshape.Rewards(rs.entityId)) {
        if (rw.priced)
            ctx()->Log.Info((rw.name + " x" + std::to_string(rw.count) +
                             " = " + std::to_string(rw.totalChaos) + "c").c_str());
        if (rw.propagatingCount > 0)   // 0.5.4: руна(и), що переносяться на наступний remnant
            ctx()->Log.Info(("  propagates: " + rw.propagatingRunes).c_str());
    }
}
```

| Поле `Runeshape` | Тип | Значення |
|---|---|---|
| `entityId`    | `uint64_t`    | id сутності пристрою — передається в `Rewards()` |
| `color`       | `uint32_t`    | Запакований RGBA, стабільний на пристрій (для групування / підфарбовування) |
| `isUnique`    | `bool`        | Пристрій пропонує рецепт унікального предмета |
| `holeCount`   | `int`         | Кількість отворів під руни на якорі |
| `anchorName`  | `std::string` | Назва якорної руни |
| `rewardCount` | `int`         | Кількість слотів нагород |
| `bestIndex`   | `int`         | Індекс нагороди з найбільшим `totalChaos`, або `-1` |
| `propagatingSlots` | `std::vector<int>` | Індекс(и) слота отвору, чия руна **переноситься** на наступний remnant (carryover 0.5.4); зазвичай 1, іноді 2 |

| Поле `RuneshapeReward` | Тип | Значення |
|---|---|---|
| `name`       | `std::string` | Назва предмета-нагороди |
| `count`      | `int`         | Кількість, що видається |
| `unitChaos`  | `float`       | Ціна за одиницю в Chaos (з сервісу Prices) |
| `totalChaos` | `float`       | `unitChaos × count` |
| `priced`     | `bool`        | Для цієї нагороди знайдено ціну |
| `propagatingRunes`   | `std::string` | Руна(и) у пропагованому слоті(ах) цього рецепта — те, що переноситься при виконанні рецепта; напр. `"Power"` або `"Cold, Time"`; порожньо, якщо рецепт не покриває слот |
| `propagatingCount`   | `int`         | Кількість пропагованих рун для цієї нагороди |
| `propagatingHasRare` | `bool`        | Хоча б одна пропагована руна є рідкісною («фіолетовою»/цінною) |

Ціни нагород беруться з тієї самої бази `ctx()->Prices`, тому нагорода без ціни (`priced == false`) зазвичай означає, що ціни ще не завантажились, або предмет відсутній на poe2scout.

**Поширення рун (0.5.4).** Кожен remnant випадково обирає один *слот* руни, чия руна **переноситься** на наступний remnant (у грі — золота підсвітка з короною в списку Runeshape Combinations). `Runeshape::propagatingSlots` — це сирий список слотів; оскільки це *позиція* слота, переносна руна різниться між рецептами, тому `RuneshapeReward::propagatingRunes` вирішує це для кожної нагороди. На цьому побудовано жовту точку слота і мітку на нагороду в NinjaPricer.

---

## 16. Дані панелі атласу

`ctx()->Atlas` надає живу панель **атласу ендгейму** — вузли мап, їхню суміжність за якорями, поточний вибір Rite і сирі ваги придатності — читані на боці хоста через зсуви атласу з GameLibrary. Саме це живить вбудований оверлей атласу та референсний плагін **ForetoldRewards**. Усе відштовхується від `GetPanel()`: `0` означає, що UI атласу не побудовано (не в грі / панель закрита).

```cpp
if (!ctx()->Atlas.GetPanel()) return;                     // atlas UI absent
for (const PluginSDK::AtlasNode& n : ctx()->Atlas.Nodes()) {
    // n.gridX / n.gridY are stable per map; n.marker / n.mapState carry UI state.
    std::string name = ctx()->Atlas.GetNodeName(n.uiAddress);  // resolve lazily
}
uint32_t seed = ctx()->Atlas.GetLineSeed();               // 0 = no Rite line
```

| Метод | Повертає | Призначення |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Адреса панелі атласу; `0` = панель відсутня |
| `Nodes(detail)` | `std::vector<AtlasNode>` | Усі вузли атласу (`gridX/Y`, `uiAddress`, `marker`, `flags`, `biome`, `mapState`); типовий `detail` пропускає імена — вирішуйте через `GetNodeName()` |
| `Connections()` | `std::vector<AtlasConnection>` | Суміжність за якорями (`x/y` + до 5 `neighbors`); залежить від в'юпорта |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `which=0` — відкриті мапи лінії Rite, `which=1` — вибрані якорі (в порядку вибору) |
| `GetLineSeed()` | `uint32_t` | Сід вибору нагород Rite; `0` = немає лінії Rite / панель відсутня |
| `Weights()` | `std::vector<AtlasWeight>` | Сирі рядки ваг придатності (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | Відображуване ім'я вузла за його `uiAddress` (`""`, якщо не вирішено) |

Переданий за значенням `AtlasServiceAbi` заморожено (після нього було додано інший член HostAbi), тому будь-яке майбутнє читання атласу має з'являтися як нова хвостова функція HostAbi — і ніколи як новий член `AtlasServiceAbi`.

---

## 17. Дані випробування Sekhema

`ctx()->Sekhema` надає дані мапи поверхів **Trial of the Sekhemas** — статичний граф кімнат, вибори поточного забігу та рядки content-FK кожної кімнати — плюс читання прапорців StateMachine, потрібні кімнатам випробування. Графові виклики приймають UI-адресу панелі випробування явно: почніть з `GetPanel()` (пряме вирішення за індексами дітей на боці хоста) або виконайте власний BFS по дереву UI з дешевим передфільтром `ProbeFloor()`. Саме це живить референсний плагін **SekhemaHelper**.

```cpp
uintptr_t panel = ctx()->Sekhema.GetPanel();
if (!panel) return;                                       // not on a trial floor
PluginSDK::SekhemaFloor floor = ctx()->Sekhema.GetFloor(panel);
for (const PluginSDK::SekhemaRoom& r : ctx()->Sekhema.Rooms(panel)) {
    bool chosen = r.layer < (int)floor.choices.size() && floor.choices[r.layer] == r.index;
    // r.connections lists the room indices in the NEXT layer
}
```

| Метод | Повертає | Призначення |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Панель випробування, вирішена хостом; `0` = відсутня / режим контролера / не в грі |
| `ProbeFloor(uiAddress)` | `int` | Кількість шарів FloorData за адресою `uiAddress`, `0` = не поверх випробування (дешевий передфільтр для BFS) |
| `GetFloor(panel)` | `SekhemaFloor` | Заголовок поверху: `layerCount`, `roomCounts`, `choices` (вибраний індекс на шар, `0xFF`=немає), `counter` |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | Статичний граф кімнат у порядку `(layer, index)`; кожна має `connections` у наступний шар |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | Рядки content-FK по кімнатах, вирішені в `rowId` / `rowName` (диспетчеризуйте за `tablePath`) |
| `GetRoomUsedFlag(sm)` | `int` | Прапорець StateMachine «використана/закрита»: `1`=використана, `0`=активна, `-1`=не читається |
| `GetStateMachineValue(sm, i, out)` | `bool` | Одне значення shared-state (8 байтів на запис `define_shared_state`, у порядку оголошення) |
| `GetUiStringId(uiAddress)` | `std::string` | `StringId` UI-елемента як UTF-8 — числове поле, в яке рендерять значення листки HUD випробування (не `Ui.GetText`) |

---

## 18. Збереження налаштувань

Конвенція: `<plugin directory>/config/settings.json`. `Directory()` повертає абсолютний UTF-8-шлях до папки вашого плагіна.

Для тривіальних налаштувань самостійно написаний JSON-райтер цілком підходить і тримає DLL самодостатнім. Дивіться `Plugins/Radar/src/RadarSettings.h` як робочий приклад. Скелет:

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

Для структурованих даних (вкладені об'єкти, масиви) додайте справжню JSON-бібліотеку в папку свого плагіна. Хост не нав'язує вибору.

`SaveSettings` викликається періодично (~5с) і при вимкненні; самостійно викликати його не потрібно.

---

## 19. Логування

```cpp
ctx()->Log.Debug("verbose detail");
ctx()->Log.Info ("normal status");
ctx()->Log.Warn ("something unexpected");
ctx()->Log.Error("operation failed");
ctx()->Log.Log  ("custom-level", "message");
```

Усі чотири рівні маршрутизуються до центрального логера хоста. Повідомлення з'являються у вкладці Logs хоста й у файлі логу на диску. Форматуйте текст самостійно перед викликом; хост не приймає varargs у стилі printf.

Внутрішньо зручні методи емітують рядки `"Debug"`, `"Info"`, `"Warning"` та `"Error"` (`Warn` мапиться у `"Warning"`). Bridge хоста виконує case-insensitive порівняння, тож плагін, що викликає `Log("warn", "msg")`, теж маршрутизується коректно — але зручні методи прозоріші.

---

## 20. Memory (power user)

Прямі примітиви читання пам'яті. **Надавайте перевагу високорівневим сервісам** скрізь, де можливо — вони знають оффсети, опрацьовують зміни ABI й безпечні щодо SEH. Прямі читання пам'яті доречні лише тоді, коли немає виклику вищого рівня, що покриває вашу потребу.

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

Якщо ви часто тягнетеся до цих викликів, запитайте себе, чи не належать потрібні вам дані до високорівневих сервісів.

---

## 21. Bridge / SEH-безпека

Кожен крос-DLL-виклик між хостом і плагіном виконується всередині блоку `__try / __except` на стороні хоста. Плагін, який поводиться неправильно — розіменовує застарілий вказівник, ділить на нуль або інакше падає всередині виклику SDK — отримує залогену помилку, а процес хоста **не** падає, гра продовжує працювати, і користувач може продовжувати користуватися іншими плагінами.

Це не означає, що плагіни можна писати неохайно. SEH ловить симптом, а не причину. Якщо ваш плагін падає кожного кадру — користувач бачить потік помилок у логах, і ваші дані фактично недоступні. Опрацьовуйте null-повернення з викликів SDK, перевіряйте прапорці `Valid` у даних компонентів і не розіменовуйте адреси `uintptr_t` напряму — пропускайте їх через виклики `ComponentsService` / `Ui` / `Memory`, які вже правильно обгортають RPM.

Хост може впоратись з багатим плагіном. Він не може впоратись із зависаючим DLL-плагіном — `DrawSettings`, що займає 100 мс, блокує весь UI-потік. Тримайте роботу на кадр дешевою.

---

## 22. Поширені пастки

Короткий перелік речей, з якими стикаються автори плагінів під час першої інтеграції. Більшість з них описано вище інлайн; зібрано тут як чек-лист.

1. **`OnAreaChange` спрацьовує до того, як сітка прохідності розібрана наново.** Не оновлюйте `WalkableGridHandle` з події — опитуйте щокадру в `DrawUI` і робіть swap, коли змінюється `Data()`. (§11)
2. **`Entity::Zone` завжди `None` для локального гравця.** Це класифікація за відстанню від гравця, тож гравець за визначенням на нульовій відстані. Не показуйте це в інформаційних блоках про гравця.
3. **`Components.ReadMods()` повертає лише підсумкові прапорці — без списків модів.** Для списків модів за категоріями викликайте `Inventory.ReadItemMods(entityAddr)`. (§8)
4. **Предмети, кинуті на землю, можуть не мати `EntitySubtype`.** Якщо фільтруєте предмети у світі, надайте перевагу `EntityType == Item || EntityType == Chest` перед вужчою перевіркою підтипу.
5. **`Directory()` повертає абсолютний шлях.** Не додавайте каталог EXE самостійно — отримаєте `EXEDIR\EXEDIR\Plugins\X`, і записи конфіга опиняться поза папкою плагіна.
6. **`ctx()` повертає `const Context*`.** Методи, що мутують стан, як-от `EventsService::Subscribe`, потребують `const_cast`. Це навмисно — сервіси, які не мутують, мають бути неможливими для випадкової зміни.
7. **`ImGui::SetCurrentContext` — per-DLL.** Викликайте його в кожній точці входу, де ви малюєте (`OnEnable`, `DrawUI`, `DrawSettings`), бо DLL плагіна за замовчуванням має власний стан ImGui. Починаючи з POEFixer 366 хост також прив'язує контекст за вас безпосередньо перед кожним `DrawUI` і `DrawSettings` (експорт `PluginSDK_BindImGui`, який генерує `POEFIXER_PLUGIN_INFO`; перезберіть плагін з актуальним SDK, щоб він з'явився). Коли ввімкнено **Меню в окремому вікні**, `DrawUI` (внутрішньоігровий оверлей) і `DrawSettings` (вікно меню) працюють у **двох різних ImGui-контекстах**, кожен по одному разу за кадр хоста: ніколи не порівнюйте значення `ImGui::GetFrameCount()` / `GetTime()` і не зберігайте `ImGuiID` / вказівники на вікна між ними, а `io.DisplaySize` усередині `DrawSettings` ніколи не використовуйте як розмір гри — беріть `ctx()->Game.GetScreenSize()`. Плагін, зібраний до 366, ніколи не прив'язується заново: коли ввімкнено **Меню в окремому вікні**, його `DrawUI` не викликається, поки працює внутрішньоігровий оверлей (про це сказано на його вкладці), тому перезберіть його з актуальним SDK.
8. **Зручні хелпери щоразу читають компонент заново.** `GetHealthPercent(addr)` внутрішньо робить свіжий `ReadLife(addr)`. Якщо у вас уже є структура `Life` з попереднього виклику, звертайтеся до її полів напряму.

---

## 23. Швидкий довідник по сервісах

Однорядковий підсумок кожного публічного методу кожного сервісу. Повні сигнатури типів і нотатки про використання — у текстових секціях вище.

### GameService
| Метод | Повертає | Призначення |
|---|---|---|
| `GetSnapshot()` | `Snapshot` | Повне per-frame представлення, включно з `Entities` |
| `GetSnapshot(entityType)` | `Snapshot` | Фільтрує `Entities` за `EntityType` до перетворення; решта полів знімка заповнюється як і раніше |
| `GetState()` | `GameState` | Enum: `InGame`, `Login`, `Loading`, … |
| `IsAttached()` | `bool` | Процес гри прикріплено |
| `IsInGame()` | `bool` | State == InGame |
| `IsForeground()` | `bool` | Фокус має вікно гри або оверлея POEFixer |
| `IsMenuVisible()` | `bool` | Показано власне меню POEFixer |
| `IsOverlayMode()` | `bool` | Хост у режимі оверлею (click-through) |
| `GetProcessId()` | `DWORD` | PID гри |
| `GetGameWindow()` | `HWND` | Хендл вікна гри |
| `GetScreenSize()` | `ScreenSize` | `{Width, Height}` floats |
| `GetGold()` | `int` | Лічильник золота персонажа (`0`, коли не в грі) |
| `GetAreaId()` | `std::string` | Сирий id WorldArea поточної зони (несе номер поверху Sekhemas) |
| `GetHiveblood(out)` | `bool` | Ресурс Genesis-дерева (Hiveblood) → `out`; `false` на старіших хостах / не в грі |
| `GetAreaMods()` | `std::vector<AreaMod>` | Рядки панелі інформації про локацію поточної мапи, `{statRowIndex, value, text, statId}`; зіставляйте за `statId` (Id зі Stats.dat, порожній на старіших хостах); див. §6 |
| `IsHostAutomationActive()` / `HasHostAutomationFlag()` | `bool` | Утримується блокування автоматизації хоста: притримайте власне введення (desktop 365+); див. §6 |
| `EnumerateStashObjects()` / `HasStashObjects()` | `std::optional<std::vector<StashObject>>` | Об'єкти сховища та сховища гільдії в локації, спершу ранг 2; потрібен `EntityScan::StashObjects`; див. §6 |
| `EnumerateStashTabs(domain)` / `HasStashTabs()` | `StashTabList` | Вкладки відкритої панелі власного / гільдійного сховища: назви, прямокутники, вибрана вкладка; див. §6 |

### EntitiesService
| Метод | Повертає | Призначення |
|---|---|---|
| `Enumerate(cb)` | — | Відвідати кожну сусідню сутність (повернути `false`, щоб зупинити) |
| `GetPlayer()` | `Entity` | Сутність локального гравця |
| `FindById(id)` | `std::optional<Entity>` | Пошук за entity id |
| `GetWorldItemInner(addr)` | `std::optional<Entity>` | Внутрішня сутність предмета для контейнера WorldItem (предмети на землі) |
| `Watch(id)` | — | Закріпити сутність, щоб її компоненти лишалися читабельними |
| `Unwatch(id)` | — | Звільнити watch |
| `IsWatched(id)` | `bool` | Стан watch |
| `GetWatchedComponents(id)` | `std::optional<ComponentAddresses>` | Прочитати закріплені компоненти |

### ComponentsService
| Метод | Повертає | Призначення |
|---|---|---|
| `ReadLife / ReadRender / ReadPositioned / ReadTargetable / ReadChest / ReadShrine / ReadStack / ReadCharges / ReadPlayer / ReadAnimated / ReadTransitionable / ReadTriggerableBlockage / ReadMinimapIcon / ReadStateMachine / ReadBase / ReadMods / ReadStats / ReadBuffs / ReadActor / ReadNpc / ReadDiesAfterTime` | Структура компонента | 21 ридер, по одному на тип компонента |
| `EnumerateBuffs(addr)` | `std::vector<Buff>` | Активні баффи на сутності |
| `EnumerateActiveSkills(addr)` | `std::vector<ActiveSkill>` | Скіли з компонента `Actor` (див. §7 — таблиця полів ActiveSkill) |
| `EnumerateSkillStats(skillDetailsAddr)` | `std::vector<SkillStatEntry>` | Обчислені набори статів ОДНОГО скіла (`{SetIndex, StatId, Value}`, `StatId` = рядок Stats.dat + 1) — набір 0 це поточний контекст, включно з DPS панелі скілів (692, ×100); див. §7 |
| `EnumerateStats(addr)` | `std::vector<StatEntry>` | Стати з джерелами (предмети + баффи) |
| `EnumerateItemMods(addr)` | `std::vector<Mod>` | Моди, доступні з компонента `Mods` |
| `EnumerateMonsterMods(ompAddr)` | `std::vector<MonsterMod>` | Моди монстра з компонента `ObjectMagicProperties` (`Components.OMP`) — `Id` / `Name` / `Metadata` + `Hash16` / `Hash32`; виявляйте при спавні, до накладання баффів |
| `ReadGroundEffect(entityAddr)` | `GroundEffect` | Тип наземного ефекту + радіус з сутності `VisibleServerGroundEffect` — передайте адресу СУТНОСТІ; зіставляйте за `TypeId` (`ShockedGround`/`IgnitedGround`/…). Розрізняє ефекти, що мають спільний шлях сутності |
| `GetHealthPercent / GetEsPercent / GetManaPercent` | `float` | Зручні відсоткові хелпери |
| `IsAlive(addr)` | `bool` | Health > 0 |
| `GetItemRarity(addr)` | `int` | Рарність з компонента `Mods` |
| `IsItemIdentified(addr)` | `bool` | Прапорець ідентифіковано |
| `GetStackCount(addr)` | `int` | Поточний розмір стака |
| `IsChestOpened(addr)` | `bool` | Прапорець відкритої скрині |
| `GetPlayerName(addr)` | `std::string` | Ім'я гравця з компонента `Player` |
| `GetWorldPosition(renderAddr, x, y, z)` | `bool` | Зручний доступ до світових координат |

### InventoryService
| Метод | Повертає | Призначення |
|---|---|---|
| `Scan(inventoryId)` | — | Тригернути повторне сканування на стороні хоста (`-1` = всі) |
| `Get(inventoryId)` | `Inventory` | Один інвентар, предмети вже заповнено |
| `GetItems(inventoryId)` | `std::vector<InventoryItem>` | Лише предмети |
| `GetAll()` | `std::vector<Inventory>` | Усі просканований інвентарі |
| `GetName(inventoryId)` | `const char*` | Відображуване ім'я (`"Backpack"`, `"Stash"`, …) |
| `ReadItemRarity(addr)` | `int` | Рарність окремої сутності (автоматичне розв'язання контейнерів WorldItem) |
| `ReadItemStackCount(addr)` | `int` | Стак окремої сутності (автоматичне розв'язання контейнерів WorldItem) |
| `ReadItemBaseTypeName(addr)` | `std::string` | Базовий тип (локалізований UTF-8), автоматичне розв'язання контейнерів WorldItem |
| `ReadItemUniqueName(addr)` | `std::string` | Унікальна назва (локалізований UTF-8), автоматичне розв'язання контейнерів WorldItem |
| `ReadItemPath(addr)` | `std::string` | Шлях `Metadata/Items/...`, автоматичне розв'язання контейнерів WorldItem |
| `ReadItemMods(addr)` | `ItemMods` | Підсумкові прапорці + 5 векторів модів за категоріями, автоматичне розв'язання контейнерів WorldItem |
| `FormatStat(statKey, v0, v1)` | `std::string` | Текст у стилі гри для ключа статистики + значення через форматувальник `.csd` хоста; порожній, поки описи не завантажено |
| `FormatStatLocalized(statKey, v0, v1, language)` | `std::string` | Той самий текст мовою гри (`"Korean"`, `"ru"`, ...), UTF-8; необов'язковий 5-й аргумент `bool* pending` встановлюється, поки ця мова завантажується (запитайте пізніше); порожній для невідомої мови або на хості до 347 |
| `ReadItemBaseStats(addr)` | `ItemBaseStats` | Базові захисні значення (обчислений Energy Shield; базові Ward/Armour/Evasion); `Valid` false без компонента Armour; автоматично розв'язує контейнери WorldItem |
| `ReadItemAggregatedStats(addr)` | `std::vector<std::pair<int,int>>` | Агреговані `{statId, value}` (Item Rarity вейстона 8206 / Pack Size 8207 / Monster Rarity 8208 / Monster Effectiveness 8209 / Waystone Drop Chance 8210); автоматично розв'язує контейнери WorldItem |

### UiService
| Метод | Повертає | Призначення |
|---|---|---|
| `Read(addr)` | `UiElement` | Поля елемента (rect, прапорці, кількість дітей) |
| `GetChildren(addr)` | `std::vector<uintptr_t>` | Адреси дочірніх елементів |
| `GetChildAt(addr, index)` | `uintptr_t` | Одна дитина за індексом |
| `FollowPath(root, indices, count)` | `uintptr_t` | Пройти відомий шлях індексів |
| `IsVisible(addr)` | `bool` | Елемент на екрані |
| `GetStringId(addr)` | `std::string` | Відображуваний текст елемента, локалізований UTF-8 (на 0.5.x те саме поле, що й `GetText`) |
| `GetText(addr)` | `std::string` | Відрендерений текст |
| `ComputeScreenRect(addr, x, y, w, h)` | `bool` | Підсумковий екранний прямокутник |
| `GetGameUiRoot()` | `uintptr_t` | Корінь in-game UI |
| `GetUiRoot()` | `uintptr_t` | Верхньорівневий корінь UI |
| `GetCullValue()` | `int` | Поріг відсікання UI у хоста |
| `FindPanelByStringId(parent, stringId)` | `uintptr_t` | Цільовий пошук нащадка |
| `GetControlName(addr)` / `HasControlNames()` | `std::string` | Незалежне від мови ім'я елемента керування, `""`, якщо його немає (desktop 365+); див. §9 |
| `FindElements(root, text, match, maxDepth, visibleOnly, maxResults)` / `HasFindElements()` | `std::vector<uintptr_t>` | Обмежений пошук у ширину за іменем елемента керування, префіксом або локалізованим текстом; див. §9 |

### RenderService
| Метод | Повертає | Призначення |
|---|---|---|
| `WorldToScreen(wx, wy, wz, sx, sy)` | `bool` | Перспективна проєкція |
| `GridToLargeMap(gx, gy, worldZ, sx, sy)` | `bool` | Проєкція на оверлей великої мапи |
| `GridToMiniMap(gx, gy, worldZ, sx, sy)` | `bool` | Проєкція на мінімапу |
| `GetLargeMapTransform()` | `MapTransform` | Попередньо перемножена трансформація для пакетної математики |
| `GetMiniMapTransform()` | `MapTransform` | Те саме, для мінімапи |

### TerrainService
| Метод | Повертає | Призначення |
|---|---|---|
| `GetWalkableGrid()` | `WalkableGridHandle` | RAII-хендл до бітмапу прохідності 4 біти/тайл |
| `GetHeightGrid()` | `HeightGridHandle` | RAII-хендл до висот рельєфу по тайлах |
| `IsWalkable(gx, gy)` | `bool` | Одна клітинка упакованої сітки прохідності; хости без `GetAreaRooms` читають не той байт (там розкодовуйте `GetWalkableGrid()`) |
| `GetTerrainHeight(gx, gy)` | `float` | Z у світовому просторі |
| `GetWorldToGridConvertor()` | `float` | Коефіцієнт перетворення world → grid |
| `EnumerateTgtLocations(cb)` | — | Відвідати кожен TGT-екземпляр у поточній локації |
| `GetAreaRooms()` | `AreaRooms` | Згенеровані кімнати локації в тому вигляді, в якому їх зіставляє радар: шлях `.arm`, межі в тайлах, центр на сітці; `{Supported, Ready, Revision, Rooms}`; див. §11 |
| `GetAreaRoomsRevision(&ready)` | `uint64_t` | Ревізія поточного списку кімнат, `0`, поки він не готовий; ненульове значення ніколи не використовується повторно для іншого списку; дешева перевірка перед `GetAreaRooms()` |
| `AreaRoom::Matches(pattern)` | `bool` | Правило `RoomPattern` радара: ім'я цілком, регістр ASCII не враховується, лише `*` |

### MemoryService
| Метод | Повертає | Призначення |
|---|---|---|
| `Read(addr, buf, size)` | `bool` | Сирий RPM |
| `ReadString(addr)` | `std::string` | Narrow-рядок з нульовим завершенням |
| `ReadWString(addr)` | `std::wstring` | Wide-рядок з нульовим завершенням |
| `ReadStdWString(addr)` | `std::wstring` | Читає контейнер `std::wstring` з боку гри (обробляє SSO) |
| `ReadStdVector(addr, elemSize, maxElems)` | `std::vector<uint8_t>` | Сирі байти; інтерпретуйте як свій тип |
| `GetBaseAddress()` | `uintptr_t` | База ігрового модуля |
| `GetModuleSize()` | `uintptr_t` | Розмір ігрового модуля |
| `GetPatternAddress(name)` | `uintptr_t` | Пошук іменованого паттерну |

### LogService
| Метод | Призначення |
|---|---|
| `Debug / Info / Warn / Error(msg)` | Емітувати на відповідному рівні |
| `Log(level, msg)` | Кастомний рядок рівня |

### EventsService
| Метод | Повертає | Призначення |
|---|---|---|
| `Subscribe(kind, cb)` | `Token` | Загальний диспетч |
| `OnAreaChange / OnFrame / OnGameAttached / OnGameDetached(cb)` | `Token` | Однорядкові хелпери підписки |
| `Unsubscribe(token)` | — | Ручне звільнення (деструктор все одно звільняє автоматично) |

### OverlayService
| Метод | Повертає | Призначення |
|---|---|---|
| `SetIncludeSleepingEntities(enable)` | — | Увімкнути отримання сутностей `EntityState::Useless` у `EntitiesService.Enumerate` |
| `SetWantsOverlayInput(enable)` | — | Запросити в оверлея захоплення кліків миші замість режиму click-through |
| `SetEntityScanFlags(flags)` / `HasEntityScanFlags()` | — | Розширити сканування сутностей хостом (`EntityScan::IncludeSleeping`, `EntityScan::StashObjects`); desktop 365+ |
| `HasInfoWindows()`; `PluginSDK::InfoWindow` (`PluginInfoWindow.h`) | — | Інформаційне вікно з меню-шестернею хоста (закріпити, винести з гри, скинути положення, закрити) та положеннями, які запам'ятовує хост; desktop 366+ |

Усі ідемпотентні, дія на рівні плагіна, OR-агрегація з хостом і іншими плагінами, автоматично скидаються при Disable/Unload. Дивіться розділ 13 для повного патерну (включаючи застереження щодо background-draw-list для плагінів вибору на мапі).

### FlasksService
| Метод | Повертає | Призначення |
|---|---|---|
| `GetFlask(slot)` | `std::optional<Flask>` | Колба life/mana за слотом пояса (0=life, 1=mana); `nullopt` за межами або не в грі |
| `GetCharm(slot)` | `std::optional<Charm>` | Чарм за слотом пояса (0..2); `nullopt` за межами або не в грі |
| `AllFlasks()` | `std::vector<Flask>` | Усі слоти колб включно з порожніми (записи `FlaskSlotCount()`) |
| `AllCharms()` | `std::vector<Charm>` | Усі слоти чармів включно з порожніми (записи `CharmSlotCount()`) |
| `FlaskSlotCount()` | `int32_t` | Кількість слотів колб (2 у POE2) |
| `CharmSlotCount()` | `int32_t` | Кількість слотів чармів (3 у POE2) |

Дивіться розділ 8 ("Flasks & charms") для таблиць полів `Flask` / `Charm` та обмеження `PerUseEffective`.

### PricesService
| Метод | Повертає | Призначення |
|---|---|---|
| `LookupPrice(name)` | `PriceResult` | Нечіткий пошук ціни з боку хоста за відображуваним ім'ям (`found`, `chaos`, `divine`, `exalt`, `category`) |
| `GetRates()` | `PriceRates` | Курси конвертації Divine / Exalted → Chaos |
| `GetStatus()` | `PriceStatus` | Шлюз `loaded` + кількість за категоріями (`catsOk` / `catsPending` / `catsFailed`) |

### RuneshapeService
| Метод | Повертає | Призначення |
|---|---|---|
| `Runeshapes()` | `std::vector<Runeshape>` | Усі вирішені пристрої Expedition2Encounter (id, колір, якір, `bestIndex`) |
| `Rewards(entityId)` | `std::vector<RuneshapeReward>` | Слоти нагород на пристрій, кожен оцінений через сервіс Prices |

### AtlasService
| Метод | Повертає | Призначення |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Адреса панелі атласу; `0` = відсутня |
| `Nodes(detail)` | `std::vector<AtlasNode>` | Усі вузли атласу (координати сітки, `marker`, `mapState`) |
| `Connections()` | `std::vector<AtlasConnection>` | Суміжність за якорями (залежить від в'юпорта) |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `0` = відкриті мапи лінії Rite, `1` = вибрані якорі |
| `GetLineSeed()` | `uint32_t` | Сід вибору нагород Rite (`0` = немає) |
| `Weights()` | `std::vector<AtlasWeight>` | Сирі рядки ваг придатності (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | Відображуване ім'я вузла (`""`, якщо не вирішено) |

### SekhemaService
| Метод | Повертає | Призначення |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Панель випробування, вирішена хостом; `0` = відсутня |
| `ProbeFloor(uiAddress)` | `int` | Кількість шарів FloorData (`0` = не поверх випробування); дешевий передфільтр |
| `GetFloor(panel)` | `SekhemaFloor` | Заголовок поверху (`layerCount`, `roomCounts`, `choices`, `counter`) |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | Статичний граф кімнат у порядку `(layer, index)` |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | Рядки content-FK по кімнатах (`rowId` / `rowName`) |
| `GetRoomUsedFlag(sm)` | `int` | `1`=використана, `0`=активна, `-1`=не читається |
| `GetStateMachineValue(sm, i, out)` | `bool` | Одне значення shared-state (у порядку оголошення) |
| `GetUiStringId(uiAddress)` | `std::string` | `StringId` UI-елемента як UTF-8 (числове поле HUD) |

### GamepadService
| Метод | Повертає | Призначення |
|---|---|---|
| `IsSupported()` | `bool` | Хост підтримує виведення на контролер для плагінів (desktop 366+) |
| `RequestOutput(enable)` | `bool` | Запросити або відкликати виведення на контролер (відкликання відпускає те, що утримує цей плагін); `false` на старішому хості, для плагіна, який не ввімкнено, або коли жоден із 16 слотів виведення не вільний |
| `Pulse(button, holdMs = 100, holdLeftTrigger = false)` | `GamepadPulseResult` | Натиснути кнопку на 100–9950 мс: `Admitted`, `Refused`, `NotRequested`, `HostAutomation`, `NotEnabled`, `BadArgument`, `Unsupported` |
| `Cancel()` | — | Відпустити всі кнопки, які ще утримують натискання цього плагіна (ніколи чужі) |
| `GetState()` | `GamepadState` | `Status`, `Port`, `ControllerUi`, `Requested`, `Ready()` |

Запит діє на рівні плагіна й скидається при Disable/Unload. Правила дивіться в розділі 13 ("Виведення на контролер").

---

## 24. Версіонування

`PluginAbi.h` визначає:

```cpp
constexpr int PLUGIN_SDK_VERSION = 6;
```

Під час завантаження хост викликає `plugin->GetSDKVersion()` і порівнює зі своїм `PLUGIN_SDK_VERSION`. Розбіжність → хост логує попередження і відмовляється завантажувати плагін.

Версія SDK — це не версія вашого плагіна. Власна версія плагіна `X.Y.Z` задається в `POEFIXER_PLUGIN_INFO` і керує оновленнями (§26, §28); `PluginSDK_GetInfo` також повідомляє версії SDK та ImGui, з якими зібрано DLL, і хост перевіряє обидві до `CreatePlugin`.

Хост також перевіряє `HostAbi::version` і `HostAbi::size_bytes` усередині `PluginSDK_AttachHost` (визначено inline у `PluginSDK.h`, коли задано `PLUGIN_EXPORTS`). Якщо якесь із цих полів не збігається з тим, на чому збирався плагін, `ctx()` непрацездатний. Аксесор базового класу `HostCompatible()` у цьому випадку повертає false, і будь-який плагін, що хоче поводитися ввічливо, має відмовитися від дій:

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

## 25. Приклади плагінів

Чотири плагіни спроєктовано так, щоб їх читали як документацію:

- **[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)** — оглядовий showcase з широкою поверхнею. Один плагін, що торкається майже кожного сервісу, організований як 11 sub-файлів `examples/Example*.h` (Area & Vitals, Buffs, Entities, Inventory, Memory, UI Explorer, Component Reader, Render, Terrain, Events, Log) плюс підсумковий банер про покриття. Читайте його, коли хочете побачити, як сервіс *використовується* у контексті.

- **[`Plugins/Radar/`](https://github.com/POEFixer/Radar)** — сфокусований реальний приклад. ~200 рядків. Радар-оверлей, побудований виключно на публічному SDK — без оффсетів, без сирих читань пам'яті. Малює сітку прохідності плюс точки по сутностях через `Render.GridToLargeMap`. Читайте його, коли хочете побачити *мінімальний* код для конкретного результату.

- **[`Plugins/FarmCounter/`](https://github.com/POEFixer/FarmCounter)** — трекер фарму. Забіги картами, вартість здобичі через `ctx()->Prices`, модифікатори зони через `ctx()->Game.GetAreaMods`, знімки інвентарю, вбудована історія на SQLite та оверлей. Показує, як вмістити персистентність і оверлей в одну DLL.

- **[`Plugins/NinjaPricer/`](https://github.com/POEFixer/NinjaPricer)** — оверлей цін з poe.ninja. HTTP-запит (Exchange API) + сканування інвентаря + ціноутворення по предметах. Показує мережевий код, споживання сторонніх даних і ітерацію по інвентарю в реальному робочому процесі.

Кожен офіційний плагін — публічний репозиторій на [github.com/POEFixer](https://github.com/POEFixer); актуальний список — у каталозі плагінів ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)).

---

## 26. Інформація про плагін і версії (обов’язково)

Кожен плагін один раз описує себе макросом `POEFIXER_PLUGIN_INFO`. Макрос генерує експортовану функцію `PluginSDK_GetInfo`, яку POEFixer викликає **до** `CreatePlugin`. DLL без неї не завантажується.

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

Пишіть його рівно один раз на плагін, у глобальній області одного `.cpp`, після підключення `PluginSDK.h` і `imgui.h`. Лише рядкові літерали, по одному аргументу на рядок: інструменти публікації читають макрос із вихідного коду.

| Поле | Значення |
|---|---|
| id | Назва теки = назва DLL (`Plugins/FarmCounter/FarmCounter.dll`). 1-64 символи з `A-Z a-z 0-9 _`. Якщо id відрізняється від назви теки, плагін однаково завантажується, але з попередженням. |
| відображувана назва | UTF-8. Показується як заголовок вкладки плагіна, у Менеджері плагінів і в каталозі плагінів. Використовуйте звичайні слова з пробілами (`"Farm Counter"`); `GetName()` лишається внутрішньою назвою. |
| версія | `X.Y.Z`: X — 1-3 цифри без провідного нуля, Y і Z — рівно по одній цифрі. Без префікса й суфікса (`1.0.0`, а не `v1.0.0` чи `1.0.0-beta`). |
| автор | UTF-8, показується в Менеджері плагінів. |
| опис | Одне коротке речення (не більше 200 байтів) про те, що плагін дає гравцеві. Показується в Менеджері плагінів і в каталозі. |

**Номери версій.** Кожен реліз збільшує останню цифру на одиницю, а 9 переноситься в старший розряд: `1.0.8` → `1.0.9` → `1.1.0`, `1.9.9` → `2.0.0`. POEFixer пропонує оновлення, лише якщо випущена версія вища за встановлену, тому кожному релізу потрібен новий номер.

Макрос перевіряє id, формат версії й довжину опису під час компіляції (`static_assert`), тож хибне значення зупиняє збірку зрозумілим повідомленням. Плагін може прочитати свій блок, наприклад щоб показати версію: `PluginSDK_GetInfo()->version`.

**Що POEFixer відхиляє.** Хост читає блок до `CreatePlugin` і не завантажує DLL, якщо:

- у DLL немає `PluginSDK_GetInfo` (її зібрано для POEFixer, старішого за 364);
- блок пошкоджено або його читання падає;
- `sdk_version` відрізняється від `PLUGIN_SDK_VERSION` хоста;
- `imgui_version_num` відрізняється від `IMGUI_VERSION_NUM` хоста;
- версія або id порушують правила вище.

Відхилений плагін лишається в списку з причиною, а його вкладка й Менеджер плагінів пропонують оновлення. Перевірка ImGui потрібна тому, що плагін компілює власну копію Dear ImGui (§3), але малює в ImGui-контекст хоста. Структури контексту змінюються між версіями ImGui, тож плагін, зібраний з іншою версією, пошкодив би стан інтерфейсу хоста або обвалив би оверлей.

---

## 27. UI-кит для плагінів (`PluginUi.h`)

`POEFixer/plugin_sdk/PluginUi.h` дає налаштуванням плагіна той самий вигляд, що й у власних вкладок POEFixer (Health Bars, Atlas). Він складається з одного заголовка й залежить лише від `imgui.h`. Кольори беруться з поточного стилю ImGui, який хост заповнює з теми користувача, тож плагін слідує будь-якій темі, не називаючи її. Плагіни не локалізуються: передавайте власний текст.

| Помічник | Що дає |
|---|---|
| `BeginCard(id)` / `EndCard()` | Одна картка з рамкою на розділ, із внутрішнім відступом, щоб ніщо не торкалося краю |
| `Heading(icon, title, help)` | Заголовок розділу акцентним кольором над роздільником (`icon` може бути `nullptr`); необов'язковий `help` ставить `?` з докладним поясненням одразу після заголовка, у проміжку перед лінією |
| `Hint(text)` | Рядок додаткового пояснення з перенесенням |
| `Tip(text)`, `HelpMarker(text)` | Багаторядкова підказка з перенесенням для останнього елемента (і для вимкненого); маркер `?` біля елемента з докладним поясненням (для заголовка розділу використовуйте `help` у `Heading`) |
| `Check(label, id, &value, tip)` | Прапорець зі стабільним `###id` і підказкою |
| `LabelColumn`, `Row(label)`, `RowNoWidth(label)` | Одна виміряна колонка підписів на блок рядків «підпис ліворуч»; `Row` також задає розумну ширину елемента |
| `SliderIntRow`, `SliderFloatRow` | Підпис, обмежений повзунок і підказка одним викликом |
| `SubtleButton`, `ButtonWidth`, `AlignRight` | Тиха другорядна кнопка, виміряна ширина кнопки, вирівнювання праворуч |
| `Swatch`, `Combo`, `InputString`, `InputStringMultiline` | Зразок кольору, список зі стабільними id пунктів, текстові поля для `std::string` |
| `ConfirmPopup(id, text)` | Невелике немодальне підтвердження (відкривається через `ImGui::OpenPopup(id)`) |
| `StatusPill(text, color)` | Невелика заокруглена мітка стану («Live», «Off») |
| `HotkeyCapture(id, &vk, tip)`, `KeyName(vk)` | Кнопка призначення клавіші: натисніть її, потім клавішу або кнопку миші (праву, середню, 4, 5); Esc скасовує, **Clear** знімає призначення. Зберігає віртуальний код клавіші Windows |
| `Disclosure(label, id, open)` | Неяскравий розгортуваний рядок усередині картки (без `TreePop`) |
| `BeginDiagnostics(tip, id)` / `EndDiagnostics()` | Розділ діагностики плагіна: окрема картка, єдиний рядок якої (значок жука, **Diagnostics**) розкриває його. Малюйте вміст і викликайте `EndDiagnostics()` лише тоді, коли функція повернула `true`; при `false` картка вже закрита |
| `IsCapturingHotkey()` | Істина, поки призначається клавіша: на цей час призупиніть власні гарячі клавіші |
| `WideEnoughForTwoColumns()` | Чи ще вміщаються дві колонки |
| `TextOutlined`, `Panel`, `PanelPadding`, `SnapPx` | Малювання оверлею в грі: текст із темною обводкою, вирівняний за пікселями, і стандартна напівпрозора панель |

Картка налаштувань:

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

Правила розкладки:

1. **Картки.** Одна картка на розділ, між картками `ImGui::Spacing()`. Ні текст, ні поле, ні кнопка не торкаються краю вкладки, вікна чи картки.
2. **Колонка підписів.** Рядки «підпис ліворуч» одного блоку використовують одну `LabelColumn`, побудовану з усіх підписів блоку. Ніколи не задавайте позиції та ширини числами на кшталт `SameLine(120)` чи `PushItemWidth(80)`.
3. **Підказки.** Кожен елемент, дія якого неочевидна, отримує `Tip(...)`. Підказки переносяться (близько 30 em) або діляться `\n`. Подробиці йдуть за `?`, а не в підпис: у розділу — у `Heading(icon, title, help)`, в елемента — у `HelpMarker` (`HelpMarker` після заголовка опиниться на його рядку).
4. **Залежні елементи** приглушуються через `ImGui::BeginDisabled()` / `EndDisabled()`, а не ховаються.
5. **Стабільні id.** Використовуйте `Check(label, id, ...)` або `"Text###id"`, щоб зміна підпису не скидала елемент.
6. **Дві колонки** — лише коли `WideEnoughForTwoColumns()`; інакше картки йдуть одна під одною.
7. **Гарячі клавіші** — через `HotkeyCapture`: він зберігає віртуальний код клавіші, який можна передати в `GetAsyncKeyState`.
8. **Текст оверлею** — через `TextOutlined` (читається на будь-якому тлі), тла — через `Panel`.
9. **Без `ImGui::BeginPopupModal`:** оверлей не може обробити клацання по тлу модального вікна. Використовуйте `ConfirmPopup` або `ImGui::BeginPopup`.
10. **Перевіряйте вузько й великим шрифтом.** Зробіть вікно POEFixer вузьким і спробуйте Font Scale від 0.8 до 1.5: ніщо не має перекриватися чи обрізатися.
11. **Diagnostics** (пробні запуски, стан сканування, що бачить плагін) ідуть останніми, всередині `BeginDiagnostics` / `EndDiagnostics`, щоб виглядати однаково в кожному плагіні.

[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) використовує кит на своїй вкладці налаштувань і є еталоном розкладки.

---

## 28. Поширення й оновлення

**Збірка.** Компілюйте власну копію Dear ImGui 1.93.0 із SDK (`POEFixer/imgui/`, §3), а не іншу копію чи версію ImGui: хост відхиляє плагін, зібраний з іншим `IMGUI_VERSION_NUM` (§26). Збирайте Release x64 без налагоджувальної інформації, щоб у DLL не було посилання на PDB і локальних шляхів до тек.

**Реліз.** Публікуйте кожну версію як реліз GitHub:

- тег `v<версія>` з тим самим номером, що в `POEFIXER_PLUGIN_INFO` (`v1.2.3` для `"1.2.3"`);
- один асет `<Name>.zip`, що містить `Plugins/<Name>/<Name>.dll` і потрібні плагіну файли часу виконання в `Plugins/<Name>/` (наприклад `Plugins/SekhemaHelper/resources/`). Більше нічого в архіві бути не повинно: запис поза `Plugins/<Name>/` відхиляє весь пакет;
- без файлів PDB і без файлів із вашими локальними шляхами;
- опис релізу рядками-пунктами `- `; POEFixer показує їх у розділі «What's new».

Оновлення замінює лише файли з архіву й зберігає всі інші файли в теці плагіна. Не кладіть в архів файли, які змінюють користувачі (налаштування, історія): створюйте їх під час роботи, щоб оновлення їх не перезаписало.

**Як гравці його встановлюють.**

- **Офіційні плагіни** перелічено в каталозі плагінів POEFixer ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)). Гравці встановлюють їх у **Plugins → Plugin Manager → Available**; завантаження звіряється із SHA-256 з каталогу.
- **Ваш власний плагін** можна встановити через **Plugins → Plugin Manager → Add from GitHub** за адресою вашого репозиторію. Для цього назва репозиторію має збігатися з id плагіна, останній реліз повинен мати тег `vX.Y.Z`, а його асет — називатися `<Repo>.zip` (не більше 64 МіБ). Id, який уже є в офіційному каталозі, так додати не можна. Просіть гравців додавати лише плагіни авторів, яким вони довіряють.

POEFixer перевіряє каталог і додані репозиторії під час запуску та з інтервалом, який вибрав гравець. Він пропонує оновлення, коли версія останнього релізу вища за встановлену; оновлення завантажується, перевіряється, а плагін перезавантажується на місці зі збереженням налаштувань і стану увімк./вимк. Плагін, установлений із Менеджера плагінів, вмикається одразу; плагін, скопійований у `Plugins/` вручну, стартує вимкненим.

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
