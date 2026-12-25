[← Home](Home)

---

# Руководство по разработке плагинов

Плагины POEFixer — это нативные C++ DLL, загружаемые во время выполнения из `Plugins/<PluginName>/<PluginName>.dll`. Они читают живое состояние игры, рисуют ImGui-оверлеи, сохраняют собственные настройки и подписываются на события хоста.

---

## 1. Обзор

SDK плагинов построен на трёхслойной архитектуре:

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

- Авторы плагинов подключают ровно один заголовок: `POEFixer/plugin_sdk/PluginSDK.h`.
- Этот заголовок объявляет всё в пространстве имён `PluginSDK::` и под капотом подтягивает C-ABI из `PluginAbi.h`. Знать о существовании последнего полезно; смотреть в него почти никогда не приходится.
- Все контейнеры `std::*` живут внутри DLL плагина. Через границу хоста проходят только POD-типы. Это значит, что плагин, собранный другой версией тулчейна, не будет конфликтовать с STL хоста — единственными общими типами остаются целые числа, числа с плавающей точкой, указатели и небольшие структуры.

Заголовки SDK находятся здесь:

- `POEFixer/plugin_sdk/PluginSDK.h` — C++-обёртка, которую используют авторы плагинов.
- `POEFixer/plugin_sdk/PluginAbi.h` — чистый C-ABI под ней.

Эталонные плагины из репозитория (читайте их как документацию): `Plugins/ExamplePlugin/`, `Plugins/Radar/`, `Plugins/FarmCounter/`, `Plugins/NinjaPricer/`. Каждый из них — публичный репозиторий на [github.com/POEFixer](https://github.com/POEFixer).

---

## 2. Плагин «Hello, world»

Минимальный плагин, который загружается и выводит сообщение в лог хоста:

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

Соберите как `Plugins/Hello/Hello.dll`, перезапустите хост и включите плагин на его вкладке в разделе **Plugins**. `POEFIXER_PLUGIN_INFO` обязателен: без него POEFixer отклоняет DLL (§26).

---

## 3. Настройка проекта

В качестве канонического шаблона используйте [`Plugins/ExamplePlugin/ExamplePlugin.vcxproj`](https://github.com/POEFixer/ExamplePlugin/blob/master/ExamplePlugin.vcxproj). Ключевые параметры:

- **Тип конфигурации:** DynamicLibrary
- **Платформенный тулсет:** v143 (Visual Studio 2022)
- **Кодировка:** Unicode
- **Стандарт языка:** `stdcpp20`
- **Среда выполнения:** `MultiThreadedDLL` (Release) / `MultiThreadedDebugDLL` (Debug). ДОЛЖНА совпадать с хостом.
- **Препроцессорные определения:** `PLUGIN_EXPORTS;NDEBUG;_WINDOWS;_USRDLL;_CRT_SECURE_NO_WARNINGS`
- **Дополнительные пути включаемых файлов:** `$(SolutionDir)POEFixer`
- **Выходной каталог:** `$(SolutionDir)x64\Release\Plugins\<YourPlugin>\`
- **Имя цели:** должно совпадать с именем папки (`Plugins/MyPlugin/` → `MyPlugin.dll`)

Хост сканирует каждую подпапку в `Plugins/` и ищет `<FolderName>.dll`. DLL должна экспортировать четыре символа:

- `CreatePlugin` — фабрика; возвращает `PluginSDK::Plugin*`.
- `DestroyPlugin` — деструктор; принимает `PluginSDK::Plugin*`.
- `PluginSDK_AttachHost` — пробрасывает `Context`. Определяется за вас внутри `PluginSDK.h` и автоматически эмитируется при заданном `PLUGIN_EXPORTS`.
- `PluginSDK_GetInfo` — id плагина, отображаемое имя, версия и версия ImGui, с которой он собран. Генерируется макросом `POEFIXER_PLUGIN_INFO(...)` (§26).

Рекомендуемая раскладка исходников:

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

`Directory()` возвращает абсолютный UTF-8 путь, выровненный относительно директории EXE хоста — не нужно склеивать его с путём к EXE самостоятельно. Строка каталога хранится по значению внутри `PluginSDK::Plugin`, поэтому она переживает перевыделения контейнеров хоста и циклы перезагрузки без проблем со временем жизни.

Для операций с файловой системой предпочитайте **`DirectoryPath()`**, а не `Directory()`. `DirectoryPath()` возвращает `std::filesystem::path`, построенный через явную конвертацию UTF-8→wide. Передача сырой строки `Directory()` в `std::filesystem::path` или `std::ifstream` приводит к тому, что системная ANSI-кодовая страница переинтерпретирует байты, — и при установке хоста в папку с кириллицей/CJK путь искажается, а запись конфига уходит мимо папки плагина. Используйте `Directory()` для отображения и логов; используйте `DirectoryPath()`, когда строите путь или открываете файл.

Каждый плагин подключает `POEFixer/imgui/imgui.h` до `POEFIXER_PLUGIN_INFO` — макрос записывает его версию. SDK поставляет Dear ImGui **1.93.0** в `POEFixer/imgui/`; компилируйте именно эту копию, а не другую копию или версию ImGui: хост отклоняет плагин, собранный с другой версией ImGui (§26). Чтобы рисовать, добавьте в `<ClCompile>` (хост их тоже линкует, но ImGui на стороне плагина свой для каждой DLL):

```
..\..\POEFixer\imgui\imgui.cpp
..\..\POEFixer\imgui\imgui_draw.cpp
..\..\POEFixer\imgui\imgui_tables.cpp
..\..\POEFixer\imgui\imgui_widgets.cpp
```

В `OnEnable`, `DrawUI` и `DrawSettings` подключайтесь к ImGui-контексту хоста (в `DrawUI` и `DrawSettings` он может различаться, см. пункт 7 в §22):

```cpp
if (ctx()->ImGuiContext)
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
```

---

## 4. Хуки жизненного цикла

`PluginSDK::Plugin` — это виртуальный базовый класс. Переопределите следующие методы в своём плагине (примерный порядок вызова):

| Метод | Когда вызывается | Типичное использование |
|---|---|---|
| `const char* GetName() const` | Один раз сразу после конструирования | Возвращайте отображаемое имя плагина |
| `void OnEnable(bool isGameAttached)` | Когда пользователь включает плагин (или при запуске, если он был включён ранее) | Загрузка настроек, подписка на события, подключение ImGui-контекста |
| `void DrawSettings()` | Каждый кадр, пока открыта панель настроек плагина | Элементы управления ImGui для конфига |
| `void DrawUI()` | Каждый кадр, пока плагин включён | Отрисовка ImGui-оверлея (используйте `ImGui::GetBackgroundDrawList()` для оверлея поверх игры) |
| `bool WantsOverlay() const` | Опрашивается каждый кадр | Возвращайте `true`, если хочется, чтобы хост был в режиме оверлея (с проходом кликов) |
| `void SaveSettings()` | Каждые 60 с (автосохранение хоста), при выключении и при завершении работы хоста | Сохранение конфига на диск |
| `void OnDisable()` | Когда пользователь выключает плагин или при завершении работы хоста | Освобождение ресурсов, отписка от событий |

Обязателен только `GetName`; у остальных есть безопасные значения по умолчанию.

До `CreatePlugin` хост читает информационный блок плагина (§26) и отклоняет DLL без него или собранную под другую версию SDK или ImGui. Сразу после `CreatePlugin` хост читает то, что возвращает `GetName()`, как недоверенные данные: всё, что не является читаемым текстом не длиннее 256 байт без управляющих символов, приводит к отклонению плагина (§26).

---

## 5. Context

`ctx()` возвращает `const PluginSDK::Context*` — агрегат из 18 сервисов:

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
    FlasksService     Flasks;       // фляги жизни/маны + талисманы: заряды, usable, active
    PricesService     Prices;       // цены предметов от хоста (одна общая база)
    RuneshapeService  Runeshape;    // устройства Expedition2Encounter + награды по каждому
    AtlasService      Atlas;        // endgame-atlas nodes / adjacency / Rite selection / weights
    SekhemaService    Sekhema;      // Trial-of-the-Sekhemas floor graph / choices / content FKs
    GamepadService    Gamepad;      // press buttons on the game's controller (desktop 366+)
    LanguageService   Lang;         // program and game language, kit texts, game-data revisions (desktop 371+)
    void* ImGuiContext;            // pass to ImGui::SetCurrentContext
    void* D3DDevice;               // ID3D11Device* for texture loading
};
```

Кратко — для чего каждый сервис:

| Сервис | За чем к нему обращаются |
|---|---|
| `GameService`       | Snapshot, флаги состояния, информация об экране и окне |
| `EntitiesService`   | Перечисление, поиск по id, отслеживание жизненного цикла |
| `ComponentsService` | 21 ридер + 4 перечислителя + ~10 удобных хелперов |
| `InventoryService`  | Сканирование, перечисление, чтение модификаторов по предметам |
| `UiService`         | Обход дерева, `FindPanelByStringId`, `ComputeScreenRect` |
| `RenderService`     | `WorldToScreen`, `GridTo{Large,Mini}Map`, преобразования |
| `TerrainService`    | Сетки проходимости и высот (RAII), TGT-локации |
| `MemoryService`     | Примитивы RPM — только когда не подходит ни один высокоуровневый вызов |
| `LogService`        | `Debug` / `Info` / `Warn` / `Error` |
| `EventsService`     | `Subscribe` / `Unsubscribe` / `On{Area,Frame,Attach,Detach}` |
| `OverlayService`    | `SetIncludeSleepingEntities` / `SetWantsOverlayInput` — для map-picker UI |
| `FlasksService`     | Фляги жизни/маны + талисманы — заряды, `Usable`, `Active`, расход за использование, число модов |
| `PricesService`     | `LookupPrice` / `GetRates` / `GetStatus` — цены предметов, загружаемые хостом и общие для всех плагинов |
| `RuneshapeService`  | `Runeshapes` / `Rewards` — найденные устройства Expedition2Encounter + награды по каждому |
| `AtlasService`      | `GetPanel` / `Nodes` / `Connections` / `Selection` / `GetLineSeed` / `Weights` — живые данные панели атласа эндгейма |
| `SekhemaService`    | `GetPanel` / `GetFloor` / `Rooms` / `Content` / чтение флагов комнат — данные карты этажа Trial of the Sekhemas |
| `GamepadService`    | `RequestOutput` / `Pulse` / `Cancel` / `GetState` — нажатия кнопок на контроллере, который читает игра (desktop 366+, §13) |
| `LanguageService`   | `UiLanguage` / `GameLanguage` / `GameString` / `GameDataRevision` — язык программы и язык игры (desktop 371+, ниже) |

`ctx()` валиден с момента вызова хостом `OnEnable` до возврата из `OnDisable`. Не кэшируйте `ctx()` между горячими перезагрузками или выгрузками DLL.

### Язык программы и язык игры (`ctx()->Lang`)

POEFixer работает с двумя языками (desktop 371+), и плагин следует каждому из них там, где он нужен:

- **Язык программы** (**Конфигурация → Настройки → Язык**) — язык меню POEFixer. Ему следуют собственные тексты вашего плагина (подписи, подсказки, сообщения), и `PluginI18n.h` делает это за вас (следующий подраздел).
- **Язык игры** (**Язык игры** на той же странице; определяется по игре, если игрок не выбрал его сам) — язык, на котором работает клиент Path of Exile 2. Игровой текст, который вы показываете или с которым сравниваете (названия предметов, строки модов, тексты из дерева UI), приходит на этом языке. Он может отличаться от языка программы: игрок может запустить POEFixer на английском, а игру на русском.

```cpp
const PluginSDK::GameLanguageInfo game = ctx()->Lang.GameLanguage();
// game.gameCode "ru", game.csdName "Russian"; English with game.known == false on an older host
std::string line = ctx()->Inventory.FormatStatLocalized(statKey, value, 0.0f, game.csdName.c_str());
std::string ok   = ctx()->Lang.GameString("OK");   // the game's own "OK" text, in the game language
```

| Вызов | Что даёт |
|---|---|
| `UiLanguage(&revision)` | Язык программы как код программы: `en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW`. `revision` меняется каждый раз, когда хост загружает язык. `PluginI18n.h` читает его за вас |
| `GameLanguage()` | `GameLanguageInfo`: `gameCode` (собственный код игры: `en`, `fr`, `de`, `pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko-KR`, `ja-JP`), `csdName` (`English`, `Russian`, `Simplified Chinese`, ...: аргумент `language` у `FormatStatLocalized`, §8), `revision` (меняется, только когда меняется язык игры) и `known` |
| `GameString(id, gameCode)` | Собственный текст интерфейса игры (ClientStrings) для `id` (`"OK"`, `"ItemPopupCorrupted"`, ...) в том виде, в каком его показывает игра, на языке `gameCode` (`nullptr` — текущий язык игры); `""`, если id или язык неизвестны |
| `GameDataRevision(group)` | Поколение игровых данных, которые хост устанавливает и обновляет во время работы: `PSDK_GAMEDATA_GROUP_RADAR_ICONS` (`Resources/radar/icons.png`) и `PSDK_GAMEDATA_GROUP_DAT_SCHEMA` (`Resources/dat-schema/schema.min.json`). Когда оно меняется, прочитайте файл заново и перестройте то, что из него получили. `0` — данных ещё нет (при первом запуске файл может появиться уже после старта плагина: продолжайте проверять) или группа неизвестна |
| `HostText(key)` | Текст хоста для ключа `plugin_kit_*` на языке программы: подписи, которые `PluginUi.h` рисует сам (следующий подраздел). `""` для любого другого ключа |
| `IsSupported()` | Хост сообщает язык программы и язык игры, тексты кита и поколения игровых данных |

Правила:

- **Никогда не сравнивайте игровой текст с английским литералом.** Русский клиент показывает русские названия и кнопки. Узнавайте объекты по тому, что не меняется вместе с языком: пути сущностей и предметов, id, имена элементов управления (`GetControlName`, §9) или собственный текст игры на текущем языке (`GameString`). Оценивайте предметы по их идентичности (`LookupPriceByItem`, §14), а не по прочитанному имени.
- **Старые хосты.** Эти вызовы и `LookupPriceByItem` (§14) используют шесть функций, добавленных в `HostAbi` после `gamepad_get_status` (desktop 371): `get_ui_language`, `get_game_language`, `get_host_text`, `get_game_data_revision`, `lookup_price_by_item` и `get_game_string`. Каждый вызов SDK перед обращением проверяет, что `size_bytes` хоста покрывает его функцию и что указатель задан, поэтому на старом хосте ничего не падает: `UiLanguage` отвечает `"en"`, `GameLanguage` — английский с `known == false`, `GameString` и `HostText` — `""`, `GameDataRevision` — `0`. Оставьте для таких хостов английский путь; `min_host_version` 371 не нужен. Код, который вызывает сырой ABI, делает ту же проверку: `size_bytes >= offsetof(HostAbi, <field>) + sizeof(<field>)`.
- **Потоки.** Любой вызов потокобезопасен. Если вы строите данные на основе языка игры, перестраивайте их, когда меняется `GameLanguage().revision`.

### Локализация (`PluginI18n.h`)

Собственные тексты вашего плагина следуют языку программы через `PluginI18n.h`, который подключает `PluginSDK.h`. Держите рядом с DLL по одному плоскому JSON-файлу на каждый язык программы и выводите каждый видимый пользователю текст через `I18n::Tr`.

**Файлы.** В `Plugins/<Name>/lang/` лежит по одному файлу на язык программы, всего десять: `en.json`, `pt_BR.json`, `ru.json`, `th.json`, `de.json`, `fr.json`, `es.json`, `ja.json`, `ko.json` и `zh_TW.json` (традиционный китайский). Каждый файл — один JSON-объект, все значения которого строки, в UTF-8 (метка порядка байтов допускается), не больше 1 МиБ, с одинаковыми ключами во всех файлах:

```json
{
  "settings_show_monsters": "Show monsters",
  "status_found": "{count} items found"
}
```

Называйте ключи в snake_case по месту, где появляется текст (`settings_show_monsters`). Кладите `lang/` в архив релиза рядом с DLL (`Plugins/<Name>/lang/*.json`, §28).

**Встроенный английский.** `en.json` компилируется в DLL, поэтому английский никогда не зависит от файла. `python tools/plugin_i18n/gen.py Plugins/<Name>` записывает его как `src/lang_en.generated.h` (как `lang_en.generated.h` рядом с проектом, если у плагина нет папки `src/`). Подключите этот заголовок один раз, в одном `.cpp`, после `PluginSDK.h`, и запускайте инструмент снова после каждого изменения `en.json`. В заголовке два объявления, отсортированные по ключу:

```cpp
inline constexpr PluginSDK::I18n::Entry kPluginLangEn[] = {
    { "settings_show_monsters", "Show monsters" },
    { "status_found", "{count} items found" },
};
inline const PluginSDK::I18n::EmbeddedEnglish g_pluginLangEn{ kPluginLangEn, std::size(kPluginLangEn) };
```

**Вывод текстов.**

```cpp
using namespace PluginSDK;

ImGui::TextUnformatted(I18n::Tr("status_ready"));                         // a text
ImGui::Checkbox(I18n::TrId("settings_show_monsters"), &m_show);           // a label that is its ImGui id
const std::string count = std::to_string(n);
ImGui::TextUnformatted(I18n::TrF("status_found", { { "count", count } }).c_str());   // "{count} items found"
// The kit's Check takes its own id, so its label takes Tr:
PluginUi::Check(I18n::Tr("settings_show_monsters"), "showMonsters", &m_show, I18n::Tr("settings_show_monsters_tip"));
```

| Вызов | Что даёт |
|---|---|
| `I18n::Tr(key)` | Текст ключа на языке программы: из файла этого языка, иначе встроенный английский, иначе сам ключ. Указатель действителен всё время жизни DLL, в том числе после смены языка |
| `I18n::TrF(key, { { "name", value }, ... })` | `Tr(key)` с заполненными плейсхолдерами `{name}`, как `std::string`. Аргумент, которого нет в тексте, игнорируется; плейсхолдер без аргумента остаётся `{name}` |
| `I18n::TrId(key)` | `"<text>###<key>"`: подпись виджета, чей ImGui id не должен меняться вместе с языком |
| `I18n::Language()` | Язык, на котором отвечает `Tr`: код программы или `"en"`, если у вашего плагина нет файла для языка программы |
| `I18n::Revision()` | Число, которое меняется каждый раз, когда хост загружает язык программы: тогда перестраивайте то, что закэшировали из `Tr` |

Правила (файлы проверяет шлюз переводов, см. ниже):

- **Неизменные id.** Каждый виджет, у которого подпись служит ImGui id, получает `TrId`: `Checkbox`, `Button`, `TreeNode`, `BeginTabItem`, `Selectable`, `CollapsingHeader`, `MenuItem`, `Combo`. Id остаётся привязан к ключу на любом языке, поэтому открытое или закрытое состояние, выбранная вкладка и сохранённые раскладки переживают смену языка. Хелперы кита с отдельным id (`Check(label, id, ...)`, `Combo(id, value, items)`, `Disclosure(label, id)`) получают для своих текстов `Tr`.
- **Никаких форматов printf.** Текст никогда не бывает форматной строкой: в значении нет `%d` или `%s`, а тексты передаются в `TextUnformatted`, а не в `Text`. Форматируйте числа в своём коде и передавайте их в `TrF` как именованные плейсхолдеры (`{count}`); перевод может переставить плейсхолдер, но сохраняет те же имена. `###` в значении тоже не бывает: id добавляет `TrId`.
- **Ничего переведённого в `static`.** `static`, инициализированный из `Tr`, навсегда остаётся на первом языке. Вызывайте `Tr` там, где рисуете, или перестраивайте закэшированные массивы подписей (пункты списков, заголовки колонок), когда меняется `I18n::Revision()`.
- **Ключи-литералы.** Пишите `Tr("settings_show_monsters")` и никогда не собирайте ключ во время работы: шлюз находит каждый ключ `Tr`, `TrF` и `TrId` в ваших исходниках и требует его в `en.json`.
- **Более длинные тексты.** Переводы часто длиннее английского. Раскладывайте элементы по измеренным ширинам (`LabelColumn`, §27), а не по фиксированным, и проверяйте вкладку на длинном языке, например на немецком.
- **Что остаётся английским:** ваши строки лога (`ctx()->Log`), имена файлов, ключи настроек и id. Игровые названия (предметы, локации, моды) переводить не вам: показывайте собственный текст игры (предыдущий подраздел).

**Шлюз переводов.** `python tools/plugin_i18n/gen.py --gate Plugins/<Name>` завершается с ошибкой, по одной строке на проблему, когда: у языка программы нет своего `lang/<code>.json`, в `lang/` есть лишний файл, файл отклонил бы SDK, в каком-то языке не хватает ключа или есть лишний, набор `{name}` отличается от английского, в значении есть преобразование printf или `###`, или ключа `Tr` / `TrF` / `TrId` из ваших исходников нет в `en.json`. `--check` сообщает о встроенном английском заголовке, который больше не совпадает с `en.json`. Официальный плагин публикуется, только когда проходят обе проверки.

**Как язык доходит до плагина.** SDK спрашивает у хоста язык программы каждый раз, когда хост привязывает ваш контекст ImGui (перед `DrawUI` и `DrawSettings`), а также не чаще раза в 250 мс из перечисленных выше вызовов, поэтому `Tr` следует смене языка без какого-либо вашего кода. Файл языка читается один раз, когда плагин впервые встречает этот язык, и каждая прочитанная таблица остаётся загруженной всё время жизни DLL (не больше десяти). Файл, который SDK отклоняет (не один плоский объект строк, больше 1 МиБ), один раз записывается в лог POEFixer, и на этом языке ваш плагин остаётся английским. Ключ, которого нет в языке, показывает свой английский текст. Любой вызов работает из любого потока.

**Старые хосты.** На хосте до 371, который не умеет сообщать свой язык, `Tr` отвечает по-английски, а `Revision()` остаётся `0`. Та же DLL работает там на английском: для локализации не нужен более высокий `min_host_version`.

**Тексты кита.** `PluginUi.h` рисует несколько собственных подписей: **Diagnostics**, стандартные **Yes** / **Cancel** у `ConfirmPopup`, приглашение «Press a key...» у кнопки назначения клавиши, **Clear** и его подсказку, а в `KeyName` — кнопки мыши, клавиши-модификаторы, **None** и «Key {code}». Они приходят от хоста на языке программы (`ctx()->Lang.HostText`), на старом хосте — по-английски; названия клавиш клавиатуры остаются английскими. Переводите только тексты, которые передаёте в кит.

**Полный пример.** [`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) локализован именно так: в его папке `lang/` все десять языков, и каждый текст его вкладок проходит через `Tr`, `TrF` или `TrId`.

---

## 6. Чтение состояния игры

`ctx()->Game.GetSnapshot()` возвращает `Snapshot` по значению — полный неизменяемый срез текущего кадра. `GetSnapshot()` обходит `abi->entities.enumerate` и заполняет `snap.Entities` до возврата, поэтому стоимость пропорциональна количеству ближайших сущностей. Вызывайте его один раз за кадр и переиспользуйте.

Если нужен только один тип сущностей, передайте фильтр `EntityType`:

```cpp
auto monsters = ctx()->Game.GetSnapshot(PluginSDK::EntityType::Monster);
```

В `monsters.Entities` попадут только монстры; `Player`, данные области, карты и показатели персонажа по-прежнему заполняются. SDK всё ещё обходит записи ABI хоста, но пропускает остальные типы до преобразования, избегая выделения памяти и копирования их строк. Вызов `GetSnapshot()` без аргумента сохраняет все сущности. Для использования фильтра пересоберите плагин с обновлённым SDK; обновлять существующий совместимый хост v6 не требуется, структура и версия ABI не меняются.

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

Что снапшот несёт напрямую (дополнительные обращения к сервисам не нужны):
- Состояние и флаги: `State`, `IsAttached`, `IsWindowValid`, `GameWindowForeground`, `IsTown`, `IsHideout`, `IsPaused`, `IsSkillTreeVisible`.
- Локация: `CurrentAreaName`, `CurrentAreaHash`, `CurrentAreaLevel`, `AreaChangeCounter`.
- Мир: `Player` (полный `Entity`), `Entities` (полный `std::vector<Entity>`), `Vitals`, `LargeMap`, `MiniMap`, `WorldToScreenMatrix[16]`.
- Окно: `ScreenWidth`, `ScreenHeight`, `ProcessId`, `GameWindow`, `LastUpdateTime`, `WorldToGridConvertor`.

Чего **нет** в снапшоте — запрашивайте через сервисы: содержимое инвентаря (`InventoryService`), баффы (`ComponentsService::EnumerateBuffs`), списки модификаторов по предметам (`InventoryService::ReadItemMods`), панели UI (`UiService`).

Дешёвые хелперы, когда полный снапшот не нужен:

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

`IsForeground()` возвращает true и тогда, когда фокус у самого оверлея POEFixer. Плагину, который отправляет ввод в игру, нужно дополнительно проверять `GetForegroundWindow() == ctx()->Game.GetGameWindow()`. Escape-меню самой игры — это `snap.IsPaused` / `GameState::Escape`.

`GetHiveblood` читает счётчик ресурса Genesis-дерева (Hiveblood) — чтение через хвостовую функцию хоста, маршрутизируемое через `GameService` (то же семейство, что `GetGold` / `GetAreaId`):

```cpp
int32_t hiveblood = 0;
if (ctx()->Game.GetHiveblood(hiveblood)) {
    // in a Genesis map: hiveblood holds the current resource count
}
// Returns false (leaving the out param untouched) when not in game, the chain
// is broken, or the host predates the tail function — always gate on the return.
```

### Модификаторы области (`GetAreaMods`)

`GetAreaMods()` возвращает строки панели информации об области текущей карты в порядке панели; вне карты список пуст. Сопоставляйте модификатор по `statId` — Id стата из Stats.dat: эта строка не меняется от патча к патчу, а `statRowIndex` (рантайм-ключ стата игры, строка Stats.dat + 1, та же нумерация, что в `EnumerateSkillStats`) сдвигается каждый раз, когда патч игры добавляет строки в Stats.dat.

```cpp
for (const auto& mod : ctx()->Game.GetAreaMods()) {
    // mod.text   "27% increased Rarity of Items found in this Area"
    // mod.statId "map_item_drop_rarity_+%"  (empty on an older host)
    // mod.value  27 (raw final value)
    if (mod.statId == "map_item_drop_rarity_+%") { /* ... */ }
}
```

Модификатор, у которого описание в две строки, приходит двумя записями с одинаковым `statId`. Текст и Id берутся из одной и той же строки таблицы модификаторов карты хоста, поэтому всегда согласованы; после патча игры, добавившего строки в Stats.dat, оба верны, как только хост обновлён под этот патч.

### Блокировка автоматизации хоста (`IsHostAutomationActive`)

`IsHostAutomationActive()` возвращает `true`, пока автоматизация хоста управляет вводом в игре: автоматизация крафта, торговля в режиме памяти и Manual Buy, поход Auto-Stash (путь, выгрузка, пополнение), восстановление торговли и автоматический вход из лобби. Плагин, который сам отправляет ввод (клики, клавиши), должен ничего не делать, пока значение равно `true`. Во время крафта хост также пропускает сканирования инвентаря от плагинов (`Inventory.Scan`). `HasHostAutomationFlag()` возвращает `false` на хосте до desktop 365 — там `IsHostAutomationActive()` всегда отвечает `false`.

```cpp
if (ctx()->Game.IsHostAutomationActive()) return;   // дайте хосту сначала закончить
```

### Объекты тайника (`EnumerateStashObjects`)

Объектов тайника и тайника гильдии часто нет в `Snapshot.Entities`: игра помечает многие из них как невалидные, и список сущностей их отбрасывает. Хост ведёт отдельный список объектов тайника для собственного обхода тайника и отдаёт его плагинам, пока хотя бы один из них запрашивает его через `ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects)` (§13):

```cpp
ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects);   // например, при входе в город / убежище
// ... через тик хоста:
if (auto objects = ctx()->Game.EnumerateStashObjects()) {
    for (const auto& o : *objects) {
        // o.Domain (StashDomain::Own / Guild), o.Rank (2 = Stash / GuildStash без скина,
        // 1 = скин, affinity-тайник или тайник питомца), o.GridX / o.GridY, o.WorldX/Y/Z,
        // o.EntityId, o.EntityAddress, o.Path
    }
}
ctx()->Overlay.SetEntityScanFlags(0);   // когда список больше не нужен
```

Объекты приходят начиная с ранга 2, поэтому первый объект домена — тот, который выбрал бы собственный обход тайника хоста. `std::nullopt` означает «недоступно»: список никто не запрашивает, хост его ещё не построил (первый тик хоста после запроса, загрузка, не в игре) или хост версии до desktop 365 (`HasStashObjects()` равен false). Пустой вектор — настоящий ответ: в этой области нет объектов тайника. Объекты без известной позиции не включаются.

### Вкладки тайника (`EnumerateStashTabs`)

`EnumerateStashTabs(domain)` перечисляет вкладки ОТКРЫТОЙ панели тайника указанного домена (`StashDomain::Own` или `StashDomain::Guild`) в порядке списка вкладок, с пользовательскими именами вкладок и прямоугольниками для клика в клиентских пикселях (в тех же координатах, что использует `ComputeScreenRect`):

```cpp
auto list = ctx()->Game.EnumerateStashTabs(PluginSDK::StashDomain::Own);
if (list.IsOpen()) {
    for (const auto& tab : list.Tabs) {
        if (tab.Name == "Dump" && tab.OnScreen) {
            // кликнуть в (tab.CenterX(), tab.CenterY()), переведя координаты через ClientToScreen
        }
        // tab.IsActive: 1 выбрана, 0 нет, -1 хост не может определить
    }
}
```

- `Status`: `>= 0` — панель открыта (значение равно числу вкладок); `-1` — эта панель не открыта (или не в игре); `-2` — домен не поддерживается (так же на хосте до desktop 365, где `Supported` равен false).
- `OnScreen` означает, что прямоугольник показан и его центр лежит на экране. Список вкладок берётся из выпадающего списка вкладок панели, если хост может его прочитать, иначе из полосы кнопок. Вкладка, чей пункт списка скрыт (свёрнутый список), получает прямоугольник своей видимой кнопки на полосе, если такая есть (кнопка, прокрученная за край полосы, видимой не считается); вкладки, которые никто не видит, сообщают `OnScreen == false` с тем прямоугольником, который вычислил хост.
- `Toggle` — элемент, раскрывающий свёрнутый список вкладок; `Toggle.OnScreen` равен true, только пока список свёрнут и этот элемент показан (desktop 365–383 его не определяют). `IsActive` берётся из содержимого показанной вкладки и из выбранной кнопки полосы вкладок; если хост не может определить (или эти два источника расходятся), у всех вкладок -1.
- Собственный тайник и тайник гильдии различаются по тому, чья сетка вкладки материализована (инвентарь игрока или нет), и никогда — по локализованному заголовку.

---

## 7. Чтение компонентов

Сущности предоставляют свои компоненты через `entity.Components` — структуру `ComponentAddresses` из адресов `uintptr_t`. Передайте каждый адрес в соответствующий `ComponentsService::Read*`, чтобы получить срез значения.

```cpp
for (const auto& e : snap.Entities) {
    if (!e.Components.HasLife()) continue;
    PluginSDK::Life life = ctx()->Components.ReadLife(e.Components.Life);
    if (life.Valid && life.Health.Current > 0) {
        ctx()->Log.Info("alive monster");
    }
}
```

Всего предусмотрено **21 ридер компонентов**: `ReadLife`, `ReadRender`, `ReadPositioned`, `ReadTargetable`, `ReadChest`, `ReadShrine`, `ReadStack`, `ReadCharges`, `ReadPlayer`, `ReadAnimated`, `ReadTransitionable`, `ReadTriggerableBlockage`, `ReadMinimapIcon`, `ReadStateMachine`, `ReadBase`, `ReadMods`, `ReadStats`, `ReadBuffs`, `ReadActor`, `ReadNpc`, `ReadDiesAfterTime`.

Сам `ComponentAddresses` содержит 24 слота: 21 перечисленный выше плюс три маркера (`Buffs`, `WorldItem`, `AreaTransition`) и `OMP` (внутренний для хоста). `Buffs` — маркер присутствия; реальный список баффов получают через `EnumerateBuffs`. `WorldItem` / `AreaTransition` — это скорее маркеры типа сущности, чем настоящие компоненты. Для всех слотов в `ComponentAddresses` доступны парные предикаты `HasX()`.

Ридеры коллекций для компонентов с переменным размером данных:

```cpp
auto buffs  = ctx()->Components.EnumerateBuffs(e.Components.Buffs);            // std::vector<Buff>
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);     // std::vector<ActiveSkill>
auto stats  = ctx()->Components.EnumerateStats(e.Components.Stats);            // std::vector<StatEntry>
auto mods   = ctx()->Components.EnumerateItemMods(e.Components.Mods);          // std::vector<Mod>
auto mmods  = ctx()->Components.EnumerateMonsterMods(e.Components.OMP);        // std::vector<MonsterMod>
```

Удобные хелперы (одноразовые — внутри они сами вызывают нужный `Read*`):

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

**Определение модификаторов монстра при появлении** — `EnumerateMonsterMods` читает выпавшие модификаторы монстра прямо из его компонента `ObjectMagicProperties` (`Components.OMP`), поэтому вы можете опознать монстра в момент появления, *до* того как применён любой связанный бафф (например, `abyss_lightless_well_immune_XX`). Каждый `MonsterMod` предоставляет `Id` / `Name` / `Metadata` (колонки Mods.dat), а также `Hash16` / `Hash32`:

```cpp
bool HasAmanamuMod(const PluginSDK::Entity& e) {
    if (!e.Components.HasOMP()) return false;
    for (const auto& mod : ctx()->Components.EnumerateMonsterMods(e.Components.OMP)) {
        if (mod.Id == "MonsterAbyssLightlessFaction1") return true;   // самый стабильный ключ
        if (mod.Hash32 == 0xBFDA2A36) return true;
        if (mod.Metadata == "Metadata/Monsters/MonsterMods/LeagueAbyss/LightlessWells") return true;
    }
    return false;
}
```

Флаг `Valid` в каждой возвращаемой структуре позволяет обрабатывать ситуации «адрес компонента был 0 / чтение не удалось» без исключений. Если у вас уже есть родительская структура (`Life`, `Mods`, …), обращайтесь к её полям напрямую вместо повторного вызова хелпера — каждый хелпер заново перечитывает компонент.

**Различение наземных эффектов** — многие наземные эффекты разделяют единственный путь сущности `Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect`, поэтому по одному лишь пути нельзя отличить Shocked Ground от Burning Ground. `ReadGroundEffect` извлекает компонент `GroundEffect` сущности и соответствующую строку `groundeffects.datc64`. Передайте **адрес сущности** (компонент `GroundEffect` отсутствует в `Components`, поэтому хост разрешает его за вас — та же конвенция, что у `ReadPathfinding`), а затем сопоставляйте по `TypeId` — стабильному, не зависящему от патча ключу:

```cpp
for (const auto& e : snap.Entities) {
    if (e.Path != L"Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect") continue;
    PluginSDK::GroundEffect ge = ctx()->Components.ReadGroundEffect(e.Address);
    if (!ge.Valid) continue;
    // ge.TypeId -> "ShockedGround" / "IgnitedGround" / "CausticCloud" / "ChilledGround" / ...
    // ge.Radius -> мировые единицы; нарисуйте окружность в (e.WorldX, e.WorldY, e.WorldZ) этого радиуса
    if (ge.TypeId == "ShockedGround") {
        // подсветка по вашей конфигурации (цвет/прозрачность по ключу ge.TypeId)
    }
}
```

Структура `GroundEffect`:

| Поле | Значение |
|---|---|
| `Valid` | `false`, если у сущности нет компонента `GroundEffect` или чтение не удалось |
| `TypeId` | Id из `groundeffecttypes` — стабильный ключ для сопоставления (напр. `ShockedGround`) |
| `Radius` | Радиус эффекта в мировых единицах; `0`, если в данном варианте не задан |
| `EndEffect` | Поведение при завершении: `fadeout` / `close` / `end` |
| `BuffVisual1` | Id из `buffvisuals` (напр. `ground_fire_burn_white`); пустой, если не задан |
| `BuffVisual2` | Name из `buffdefinitions` (напр. `ground_tar_gold`); пустой, если не задан |
| `AoFile` | Первый визуальный путь `.ao`/`.aoc`; пустой, если нет |
| `GroundEffectsRowAddr` / `GroundEffectTypesRowAddr` | Сырые указатели на строку dat (стабильны в сессии) для продвинутых перекрёстных обращений |

Мировая позиция эффекта берётся из самой сущности (`Entity.WorldX/Y/Z` или компоненты `Render`/`Positioned`) и не дублируется в структуре. `ReadGroundEffect` перечитывает при каждом вызове — кэшируйте результат на интервал сканирования. На хостах, собранных до этого API, возвращает невалидный `GroundEffect` (функция расположена в append-only хвосте SDK v6 и проверяется на null).

### Поля ActiveSkill

`EnumerateActiveSkills(actorAddr)` возвращает по одному `ActiveSkill` на каждый дарованный/вставленный навык компонента `Actor` сущности. Помимо `Name`, структура несёт состояние перезарядки и декодированный дескриптор гнезда камня:

| Поле | Значение |
|---|---|
| `Name` | Внутреннее имя навыка |
| `CurrentSize` / `TotalUses` / `UseStage` | Счётчики стадий / использований (сырые) |
| `CastType` | Сырой id типа применения |
| `TotalCooldownMs` | Полная длительность перезарядки, миллисекунды |
| `CanBeUsed` | Флаг хоста «можно применить сейчас» |
| `MaxUses` | Сколько зарядов перезарядки у навыка (`0` = не привязан к КД) |
| `TotalActiveCooldowns` | Зарядов сейчас на перезарядке. **Осталось применений = `MaxUses - TotalActiveCooldowns`** при `MaxUses > 0`. |
| `GrantedEffectsPerLevelAddr`, `ActiveSkillsDatAddr`, `GrantedEffectStatSetsPerLevelAddr`, `SkillDetailsAddr` | Сырые адреса строк DAT — передавайте в `ctx()->Memory.Read*` для более глубоких данных навыка. |
| `EquipmentInfoPacked` | Сырое упакованное слово камня/сокета (декодируется в `Equipment`, ниже). |

Упакованное слово декодируется за вас в `skill.Equipment`:

| Поле `Equipment` | Значение |
|---|---|
| `GemNameHash` | Старшие 16 бит — хеш идентичности камня |
| `InventorySlot` | 1-based слот экипировки, где находится камень |
| `LinkIndex` | Индекс группы линков внутри предмета |
| `SocketIndex` | Индекс сокета внутри группы линков |
| `UnknownFlag` / `CanBeOnPlayerItem` | Остаточные флаги (битовая раскладка в `PluginSDK.h`) |

```cpp
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);
for (const auto& s : skills) {
    if (s.MaxUses > 0) {
        int remaining = s.MaxUses - s.TotalActiveCooldowns;
        ctx()->Log.Info((s.Name + ": " + std::to_string(remaining) +
                         "/" + std::to_string(s.MaxUses) + " charges").c_str());
    }
    // s.Equipment.LinkIndex / s.Equipment.SocketIndex — где сидит камень
}
```

### Вычисленные статы и DPS одного скилла (`EnumerateSkillStats`)

`EnumerateSkillStats(skillDetailsAddr)` открывает доступ к собственным вычисленным контейнерам статов игры для одного скилла — включая семейство DPS, которое показывает игровая панель скиллов. Передавайте `ActiveSkill::SkillDetailsAddr` из результата `EnumerateActiveSkills` **того же кадра** (адреса скиллов устаревают между кадрами/сменами зоны; устаревший адрес безопасно возвращает пустой вектор — как и хост, собранный до появления этого API).

Каждый возвращаемый `SkillStatEntry` — это `{SetIndex, StatId, Value}`:

- **`SetIndex 0` — набор статов текущего контекста скилла** — присутствует у каждого скилла, персистентен (переживает закрытые панели) и является точным источником строки DPS в панели скиллов.
- Более поздние наборы — это статы по частям скилла (per-part); для скиллов призыва/командования там находятся статы стороны миньона.
- `StatId` — это **индекс строки Stats.dat + 1** (рантайм-ключ стата движка; `0` — игровой sentinel «нет стата»). Разрешайте имена, сдампив `Stats.dat`.
- `Value` — сырой `int32`; многие статы семейства DPS хранятся в формате fixed-point ×100.

Полезные рантайм-id:

| StatId (PoE2 1.0.1) | Стат (строка Stats.dat + 1) | Масштаб |
|---|---|---|
| 690 | `hundred_times_attacks_per_second` | ×100 |
| 691 | `hundred_times_damage_per_second` | ×100 |
| 694 | `hundred_times_casts_per_second` | ×100 |
| 1965 / 1966 | `hundred_times_average_damage_per_hit` / `..._per_skill_use` | ×100 |
| 693 | `base_spell_cast_time_ms` | мс |
| 2063 | `skill_show_average_damage_instead_of_dps` | флаг |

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

Стоит знать следующие нюансы:

- **Семейство DPS — виртуальное.** Движок вычисляет эти статы через колбэки (`DPS = скорость/100 × средний урон`) и сохраняет результат только для тех контекстов, которые он показывал. Набор текущего контекста несёт последнее значение, вычисленное самой игрой; альтернативные контексты (вкладки тултипа инфузии, превью смены оружия) вычисляются кратковременно при наведении курсора и персистентно не читаются. Поэтому на монстрах с динамическими баффами урона значения могут отставать от живого тултипа на несколько процентов — список скиллов и тултип самой игры расходятся точно так же.
- **DPS миньона живёт на самом миньоне.** Собственные наборы скилла призыва описывают только сам призыв; цифры «Basic Attack» в тултипе берутся из `Actor` сущности миньона — переберите сущности, найдите дружественного монстра, затем `EnumerateActiveSkills(minion.Components.Actor)` → `EnumerateSkillStats(...)` для его атакующего скилла.
- `EnumerateActiveSkills` возвращает **две записи на имя скилла** (разные контексты вычисления, например наборы оружия) — опрашивайте обе, если охотитесь за конкретным статом.

### Поля Entity

Каждая `Entity` (включая `snap.Player` и элементы `snap.Entities`) несёт одинаковый набор полей:

| Группа | Поля |
|---|---|
| Идентификация | `Id`, `Address`, `EntityDetailsAddress`, `RenderComponentAddress`, `IsValid` |
| Классификация | `EntityType`, `EntitySubtype`, `EntityState`, `Rarity`, `Reaction`, `Zone` (`NearbyZone`: InnerCircle≈60 / OuterCircle≈120 / Far) |
| Позиция | `GridPositionX`, `GridPositionY`, `TerrainHeight`, `WorldX/Y/Z`, `ModelBoundsZ` |
| Быстрые витал-значения | `CurrentHP`, `MaxHP`, `CurrentES`, `MaxES` (избавляет от вызова `ReadLife`, если нужны только суммарные значения) |
| Строки | `Path` (`std::wstring`, `Metadata/...`), `PlayerName` (`std::wstring`), `TgtPath` (`std::string`, зарезервировано, всегда пусто) |
| Состояние | `IsSleeping`, `IsChestOpened` |
| Компоненты | `Components` (под-структура `ComponentAddresses`) |

### Отслеживание конкретной сущности

Чтобы следить за одной сущностью на протяжении нескольких кадров (например, за сундуком, который открывает игрок) и не сканировать полный список сущностей каждый кадр, запрашивайте её по id: `GetWatchedComponents(id)` отвечает для любой сущности из текущего списка хоста, с watch или без него, и возвращает `std::nullopt`, если сущности в списке нет. Ничто не сохраняет сущность читаемой после того, как она покинула список, поэтому запрашивайте её заново каждый кадр и никогда не храните адреса. `Watch(id)` ничего не закрепляет: он только помечает id, а `IsWatched(id)` затем говорит, видел ли хост эту сущность активной (awake). Этот ответ остаётся `true` и после ухода сущности, до `Unwatch(id)` или до отсоединения игры, а пометки общие для всех плагинов.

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

`FindById(id)` возвращает `std::optional<Entity>` для разовых поисков, а `GetPlayer()` всегда возвращает локального игрока.

### Предметы на земле (контейнеры WorldItem)

Предметы, выброшенные на землю, появляются в `snap.Entities` как сущности с `EntityType::Item` по пути `Metadata/MiscellaneousObjects/WorldItem`. Это **сущности-контейнеры** — они не несут напрямую `Mods` / `Base` / `Stack` / `Sockets`. Настоящая сущность предмета находится на одну ступень дальше.

Чтобы получить внутреннюю сущность предмета как обычный снапшот `Entity`, используйте `Entities.GetWorldItemInner`:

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

`GetWorldItemInner` срабатывает только для настоящих контейнеров WorldItem — вызов с адресом предмета из инвентаря вернёт `std::nullopt`. Если вам нужна та же форма данных, что и для предметов в инвентаре (без ручного обхода компонентов), семейство `Inventory.ReadItem*` из следующего раздела прозрачно авторазрешает контейнеры WorldItem.

---

## 8. Инвентарь

`ctx()->Inventory.Scan(inventoryId)` инициирует пересканирование на стороне хоста. Используйте `-1`, чтобы просканировать все инвентари.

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

Каждый `Inventory` также содержит структуру `Grid`, описывающую, где инвентарь нарисован на экране:

```cpp
if (inv.Grid.Valid) {
    float originX = inv.Grid.GridScreenX;
    float originY = inv.Grid.GridScreenY;
    float cell    = inv.Grid.CellSize;
    // Slot (x, y) screen-space top-left = (originX + x*cell, originY + y*cell)
}
```

Чтобы получить отдельный инвентарь по id (возвращает ту же структуру с уже заполненным `Items`):

```cpp
PluginSDK::Inventory backpack = ctx()->Inventory.Get(/*inventoryId=*/1);   // 1 = MainInventory1, рюкзак 12x5
```

Или, если нужен только вектор предметов без обёртки:

```cpp
std::vector<PluginSDK::InventoryItem> items = ctx()->Inventory.GetItems(1);
```

Часто используемые id: `1` — рюкзак (`MainInventory1`, 12x5), `12` — пояс с флягами, `13` — предмет на курсоре (`Cursor1`), `10001` — открытый магазин Ритуала (окно "Favours", `"RitualShop"`), `10002` — открытая вкладка тайника гильдии (см. ниже), `10003` — открытая вкладка магазина NPC (см. ниже; только по id, в `GetAll()` никогда не попадает), `10004` — открытое окно предметов сундука (см. ниже; только по id, в `GetAll()` никогда не попадает), с `10100` по `10163` — вкладки собственного магазина торговца игрока (см. ниже; только по id, в `GetAll()` никогда не попадают). Вкладки собственного тайника появляются как дополнительные id, пока их панель видна. Списки обновляются только после `Scan`: читайте их через кадр-другой (≥ 60 мс) и учитывайте, что сканирования плагинов пропускаются, пока работает автоматизация крафта хоста (она поднимает `ctx()->Game.IsHostAutomationActive()`, §6).

У зарезервированных id есть имена в `PluginAbi.h`: `PSDK_INVENTORY_ID_RITUAL_SHOP` (`10001`), `PSDK_INVENTORY_ID_GUILD_STASH` (`10002`), `PSDK_INVENTORY_ID_NPC_SHOP` (`10003`), а также `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST` (`10100`) вместе с `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT` (`64`). Используйте имена, а не числа. У контейнера предметов `10004` (см. ниже) имени там пока нет: используйте число.

### Тайник гильдии — зарезервированный id `10002`

Сейчас открытая **вкладка тайника гильдии** публикуется как отдельный синтезированный инвентарь под зарезервированным id `PSDK_INVENTORY_ID_GUILD_STASH` (`10002`); `GetName()` возвращает `"GuildStash1"`. Вкладки гильдии нет в игровом списке инвентарей игрока, поэтому это единственный способ добраться до неё — и способ отличить хранилище гильдии от личных вкладок тайника игрока перед тем, как класть или забирать предметы:

```cpp
for (const auto& inv : ctx()->Inventory.GetAll()) {
    if (PluginSDK::IsGuildStashInventory(inv)) {
        // The OPEN guild tab: full grid + items, same layout as any other inventory.
    }
}
```

Детали контракта:

- **Один id покрывает весь тайник гильдии.** Игра материализует только *выбранную* вкладку гильдии, поэтому при переключении вкладок id `10002` публикуется заново с сеткой и предметами новой вкладки, а при закрытии панели он полностью исчезает из `GetAll()`/`Get()`.
- Геометрия сетки, экранные прямоугольники предметов (включая особые вкладки гильдии вроде Currency/Waystone) и все хелперы для отдельных предметов работают точно так же, как для личных вкладок.
- Это контракт на уровне данных (ABI не меняется, SDK остаётся v6): на хостах, которые старше публикатора гильдии, этого id просто никогда не будет. Используйте `PluginSDK::IsGuildStashInventoryId(id)` / префикс имени `"GuildStash"` вместо жёстко прописанного числа.

### Магазин NPC — зарезервированный id `10003` (desktop 392+)

Открытая вкладка магазина NPC — игрового окна **"Buy or Sell"** (городской торговец, торговец азартными покупками (gambler), магазин торговца-игрока) — публикуется как отдельный синтезированный инвентарь под зарезервированным id `10003`; `GetName()` возвращает `"NpcShop"`. Товара магазина нет в игровом списке инвентарей игрока, поэтому это способ прочитать его, не наводя курсор ни на один предмет: каждый предмет приходит со своим `Address` и своим прямоугольником на экране.

```cpp
constexpr int kNpcShopInventoryId = PSDK_INVENTORY_ID_NPC_SHOP;   // 10003

// Запрашивайте снова раз в несколько сотен мс, пока магазин вам нужен, а не каждый кадр: каждое сканирование
// обходит интерфейс игры, а на хостах до desktop 426 запрос заменяет ожидающий запрос другого плагина.
if (now - lastShopScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kNpcShopInventoryId);   // асинхронно: результат чтения приходит через кадр-другой
    lastShopScan = now;
}
PluginSDK::InventorySnapshot shop = ctx()->Inventory.ReadSnapshot(kNpcShopInventoryId);
if (shop.Ready && shop.Value.Grid.Valid) {
    for (const auto& item : shop.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: прямоугольник предмета на экране
        // item.SlotX / SlotY / Width / Height: его ячейки в сетке вкладки
        // ctx()->Inventory.ReadItemMods(item.Address): его модификаторы (кэшируйте их, см. ниже)
    }
}
```

Детали контракта:

- **Только по id, по запросу.** На него отвечают `Get(10003)`, `GetItems(10003)` и `ReadSnapshot(10003)`; `GetAll()` никогда его не перечисляет (плагины, обходящие `GetAll()`, принимают любую сетку, которая не является инвентарём игрока, за открытый тайник, а Ctrl+клик по товару торговца его покупает). Хост читает магазин по вашему `Scan(10003)`, в течение 5 секунд после последнего такого вызова — при каждом полном сканировании (как собственном у хоста, так и запрошенном другими плагинами), а в это время ещё и при сканированиях других инвентарей, если `10003` уже опубликован; когда его никто не запрашивал 5 секунд, следующее полное сканирование его удаляет. Поэтому продолжайте вызывать `Scan(10003)` (каждые 250–1000 мс), пока рисуете.
- **Только открытая вкладка.** Игра держит в памяти все вкладки окна, а хост публикует ту, что на экране. При переключении вкладок `10003` публикуется заново с предметами новой вкладки.
- **Закрытие окна.** Чтение меняется только при сканировании. После закрытия окна `Scan(10003)` или полный `Scan(-1)` удаляет `10003`; сканирование другого инвентаря оставляет последнее чтение для `Get` / `GetItems` с `Grid.Valid == false`, `ScreenValid == false` у каждого предмета и собственным `Address` инвентаря, равным 0, а `ReadSnapshot(10003)` тогда не `Ready`. Пока не пройдёт какое-нибудь сканирование, последнее чтение остаётся ровно таким, каким было, по-прежнему с `Grid.Valid`: вот почему вы продолжаете сканировать, пока рисуете. Пока окно открыто, но не показывает сетку вкладки (на экране сделка, переключение вкладок застигнуто на полпути), последнее чтение сохраняется так же — вне экрана.
- **У каждого предмета есть свой прямоугольник.** Сетка магазина однородна, и хост сам выполняет расчёт по сетке: `ScreenValid` равен `true` у каждого предмета чтения, в котором `Grid.Valid` равен `true` (для других однородных сеток он остаётся `false`, и вы пользуетесь `Grid`, см. выше).
- **Модификаторы.** `item.Address` работает с каждым вызовом `ReadItem*` и с `ReadItemMods`. Обычный товар торговца несёт свои модификаторы; товар торговца азартными покупками не несёт ни одного (игра не знает их до покупки), поэтому `ReadItemMods` возвращает там пустые списки. Читайте модификаторы предмета один раз, а не каждый кадр, и храните их по `item.Address` вместе с `item.Path`, `SlotX` и `SlotY`; забывайте их, когда `10003` исчезает или меняется область, потому что после обновления ассортимента игра повторно использует адреса предметов.
- Это контракт на уровне данных (ABI не меняется, SDK остаётся v6). Старый хост никогда не публикует этот id, и его `GetName(10003)` возвращает `"Inventory_10003"` — так плагин узнаёт, на каком хосте он работает.

### Контейнер предметов — зарезервированный id `10004` (desktop 415+)

Открытое окно предметов сундука (игровой `GenericItemContainer`; например, сундук с наградами **"War Spoils"**, в окне которого написано **"Take 1 item"**) публикуется как отдельный синтезированный инвентарь под зарезервированным id `10004`; `GetName()` возвращает `"ItemContainer"`. Предметов сундука нет в игровом списке инвентарей игрока, поэтому это способ прочитать их, не наводя курсор ни на один предмет: каждый предмет приходит со своим `Address` и своим прямоугольником на экране.

```cpp
constexpr int kItemContainerInventoryId = 10004;   // имени PSDK_INVENTORY_ID_* пока нет

// Запрашивайте раз в несколько сотен мс, пока рисуете, а не каждый кадр; полный Scan(-1), который вы и так выполняете, тоже его читает.
if (now - lastChestScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kItemContainerInventoryId);   // асинхронно: чтение приходит через кадр-другой
    lastChestScan = now;
}
PluginSDK::InventorySnapshot chest = ctx()->Inventory.ReadSnapshot(kItemContainerInventoryId);
if (chest.Ready && chest.Value.Grid.Valid) {
    for (const auto& item : chest.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: прямоугольник предмета на экране
    }
}
```

Детали контракта:

- **Только по id.** На него отвечают `Get(10004)`, `GetItems(10004)` и `ReadSnapshot(10004)`; `GetAll()` никогда его не перечисляет (плагины, обходящие `GetAll()`, принимают любую сетку, которая не является инвентарём игрока, за открытый тайник, а Ctrl+клик в окне сундука забирает предмет). Хост читает окно по вашему `Scan(10004)` и, в отличие от магазина NPC, при каждом полном сканировании, пока окно открыто, кто бы это сканирование ни запросил (сам хост или любой плагин); пока `10004` опубликован, его заново читают и сканирования других инвентарей. Если вы сами не выполняете полные сканирования, продолжайте вызывать `Scan(10004)` (каждые 250–1000 мс), пока рисуете.
- **Закрытие окна.** Чтение меняется только при сканировании. После закрытия окна `Scan(10004)` или полный `Scan(-1)` удаляет `10004`; сканирование другого инвентаря оставляет последнее чтение для `Get` / `GetItems` с `Grid.Valid == false`, `ScreenValid == false` у каждого предмета и собственным `Address` инвентаря, равным 0, а `ReadSnapshot(10004)` тогда не `Ready`. Пока не пройдёт какое-нибудь сканирование, последнее чтение остаётся ровно таким, каким было, по-прежнему с `Grid.Valid`.
- **У каждого предмета есть свой прямоугольник.** Сетка сундука однородна (12x12 у War Spoils), поэтому `ScreenValid` равен `true` у каждого предмета чтения, в котором `Grid.Valid` равен `true`.
- **Модификаторы.** `item.Address` работает с каждым вызовом `ReadItem*` и с `ReadItemMods`. Забывайте то, что храните по `item.Address`, когда `10004` исчезает или меняется область: игра повторно использует адреса предметов.
- Это контракт на уровне данных (ABI не меняется, SDK остаётся v6). Старый хост никогда не публикует этот id, и его `GetName(10004)` возвращает `"Inventory_10004"` — так плагин узнаёт, на каком хосте он работает.

### Вкладки торговца — зарезервированные id `10100+` (desktop 395+)

Вкладки собственного магазина игрока — окна **"Manage Shop"** торговца Ange в убежище игрока — публикуются как синтезированные инвентари под зарезервированными id `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k` (`10100 + k`, k от 0 до `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT - 1` = 63); `GetName()` для каждой из них возвращает `"MerchantTab"`. Загруженная вкладка остаётся доступной для чтения и после закрытия окна, поэтому плагин может показать выставленные игроком лоты с их ценами и блокировками (`ReadItemListing`, см. ниже), не наводя курсор ни на один предмет.

```cpp
// Запрашивайте каждые 250-1000 мс, пока показываете вкладки, а не каждый кадр.
if (now - lastMerchantScan >= std::chrono::milliseconds(500)) {
    ctx()->Inventory.ScanMerchantTabs();   // асинхронно: результаты чтения приходят через кадр-другой
    lastMerchantScan = now;
}
for (int k = 0; k < PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT; ++k) {
    const int id = PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k;   // k — не номер вкладки на экране
    PluginSDK::InventorySnapshot tab = ctx()->Inventory.ReadSnapshot(id);
    if (!tab.Ready) continue;                      // не загружена или её не запрашивали последние 5 с
    if (tab.ScanStamp == lastStamp[k]) continue;   // ничего нового с тех пор, как вы читали эту вкладку
    lastStamp[k] = tab.ScanStamp;
    for (const auto& item : tab.Value.Items) {
        // Читайте сразу, с адресом из этого сканирования: игра заменяет сущность выставленного
        // предмета при каждом изменении его лота.
        PluginSDK::ItemListing listing = ctx()->Inventory.ReadItemListing(item.Address);
        // Храните результат по (id, item.SlotX, item.SlotY, item.Path), никогда по item.Address.
        // item.ScreenValid: item.ScreenX / ScreenY / ScreenW / ScreenH, пока эта вкладка на экране
    }
}
```

Детали контракта:

- **Только по id, по запросу.** `Scan(id)`, `Get`, `GetItems` и `ReadSnapshot` работают с id вкладок торговца; `GetAll()` никогда их не перечисляет. Ctrl+клик по выставленному предмету снимает его с продажи, поэтому никогда не принимайте вкладку торговца за тайник. Диапазон проверяет `PluginSDK::IsMerchantTabInventoryId(id)`.
- **Только в собственном убежище и только показанные вкладки.** Игра загружает предметы вкладки, когда игрок после входа в убежище впервые показывает эту вкладку в окне Manage Shop; до тех пор вкладка отсутствует, а не пуста. Попросите игрока открыть Manage Shop и один раз щёлкнуть по каждой вкладке. При выходе из убежища пропадают все вкладки, а после возвращения каждую нужно показать снова. Загруженная вкладка читается и при закрытом окне.
- **Число k — не номер вкладки на экране**, и id ничего не говорят о порядке вкладок там. Перебирайте весь диапазон, как в примере выше.
- **Продолжайте запрашивать.** Вкладка публикуется, только пока какой-нибудь плагин запрашивал вкладки торговца в последние 5 секунд, и каждая публикация читает вкладку заново: игра может заменить сущность выставленного предмета, даже когда окно закрыто. Чтение старше 5 секунд для `Get`, `GetItems` и `ReadSnapshot` отсутствует, даже если сканирования больше не идут. Поэтому продолжайте запрашивать каждые 250–1000 мс, пока показываете вкладки.
- **Несколько вкладок: `ScanMerchantTabs()`.** Держать опубликованными несколько вкладок можно только через `ScanMerchantTabs()`: он запрашивает первый id, сообщая хосту, что плагину нужны вкладки торговца, а затем полное сканирование, которое читает каждую загруженную вкладку. `Scan(id)` с одним id торговца читает только эту вкладку, а остальные пропадают в течение 5 секунд; он подходит только плагину, который показывает одну вкладку и уже получал её снимок с `Ready`. Два запроса `Scan(id)` в одном кадре заменяют друг друга (хосты до desktop 426 держат один ожидающий запрос), поэтому `Scan(10100); Scan(10101);` читает только `10101`. Не перебирайте 64 id через `Scan(id)` по одному за кадр, чтобы найти загруженные вкладки: каждое сканирование обходит всё дерево интерфейса игры.
- **Адреса предметов меняются.** Игра заменяет сущность выставленного предмета всякий раз, когда обновляет его лот (предмет выставлен, его короткий период правки закончился, его блокировка снята). Храните данные по id вкладки + `SlotX` / `SlotY` + `Path`, никогда по `Address`, и передавайте в `ReadItemListing`, `ReadItemGrantedSkills` и другие вызовы `ReadItem*` только `Address` из сканирования не старше секунды.
- **Прямоугольники только на экране.** `Grid.Valid`, а у каждого предмета `ScreenValid` вместе с `ScreenX` / `ScreenY` / `ScreenW` / `ScreenH` выставляются, только пока сетка этой вкладки на экране. Ячейки этой сетки не обязательно квадратные: берите собственный прямоугольник предмета, а не `Grid.CellSize`.
- Это контракт на уровне данных для этих id (ABI не меняется, SDK остаётся v6). Старый хост никогда их не публикует, и его `GetName(10100)` возвращает `"Inventory_10100"`. Хосты, появившиеся до этих id, перечисляли загруженные вкладки в `GetAll()` под отрицательными id: не полагайтесь на них.

### Чтение выставленного лота (`ReadItemListing`) (desktop 395+)

`ReadItemListing(item)` читает из игры лот одного предмета: заметку на нём, цену в этой заметке и состояние блокировки предмета. Каждый вызов читает игру заново (ничего не кэшируется), из любого потока. `item` — `Address` предмета инвентаря из сканирования не старше секунды или WorldItem на земле.

```cpp
PluginSDK::ItemListing l = ctx()->Inventory.ReadItemListing(item.Address);
if (!l.Supported) {
    // Старый хост: этого вызова нет.
} else if (l.Status == 1) {
    if (l.HasPrice) {
        // "~b/o 75 divine": l.PriceKind == PSDK_LISTING_PRICE_BO, l.Amount == 75.0, l.Currency == "divine"
    }
    if (l.Locked) {
        // Игра показывает замок. l.LockUntilUnix — оценка того, когда он исчезнет.
    }
} else if (l.Status == -2) {
    // Хост сейчас не может читать память игры: спросите позже.
}
```

| Поле `ItemListing` | Значение |
|---|---|
| `Supported` | `false` на хосте старше этого вызова (`HasItemListing()` сообщает это заранее) |
| `Status` | `1` прочитано (в том числе предмет без заметки); `-1` не читается (по адресу больше нет предмета или значение, которому хост не доверяет); `-2` хост сейчас не может читать память игры (игры нет или для этой версии игры ещё нет игровых данных): спросите позже. Остальные поля заполняются только при `1` |
| `HasNote` / `Note` | У предмета есть заметка; `Note` — вся заметка целиком, UTF-8 |
| `PriceKind` | Первое слово заметки, без учёта регистра: `PSDK_LISTING_PRICE_BO` (`~b/o`), `PSDK_LISTING_PRICE_PRICE` (`~price`), `PSDK_LISTING_PRICE_ABO` (`~a/b/o`), `PSDK_LISTING_PRICE_EABO` (`=a/b/o`), `PSDK_LISTING_PRICE_SKIP` (`~skip`, никогда не цена), `PSDK_LISTING_PRICE_NONE` (заметки нет или другое слово) |
| `HasPrice` / `Amount` / `Currency` | В заметке есть цена: `Amount` больше 0 и не всегда целое (`5.5`, `1/2` = 0.5); `Currency` — код валюты в том виде, как он записан в заметке (см. ниже) |
| `Locked` / `LockUntilUnix` | Игра показывает на предмете замок; `LockUntilUnix` — момент окончания блокировки в секундах unix (0 = блокировки нет), оценка (см. ниже) |
| `EditGrace` | Игра помечает лот как находящийся в коротком периоде правки после изменения цены, до начала блокировки |
| `Secured` | Игра помечает лот как закреплённый за покупателем |
| `CannotRemove` | Игра помечает лот как такой, который продавец сейчас не может забрать |

- **Окончание блокировки — это оценка.** `Locked` повторяет замок, который показывает игра. Сервер игры снимает блокировку обновлением, иногда раньше `LockUntilUnix`; `Locked` с уже прошедшим моментом окончания означает, что это обновление ещё не пришло. Читайте лот снова после следующего сканирования, а не ведите обратный отсчёт до секунды.
- **`EditGrace`, `Secured` и `CannotRemove`** повторяют пометки, которые игра хранит на лоте. Показывайте их как подсказки игры: позволит ли игра игроку изменить цену или забрать предмет, решает сама игра.
- **Коды валют.** `Currency` — код в том виде, как он записан в заметке, например `"divine"`: сравнивайте строки, числового id валюты нет. В заметке, набранной вручную, может стоять любое слово из 1–31 символа ASCII, поэтому считайте незнакомый код неизвестным. Коды из собственного списка цен игры на момент написания, в его порядке:

| Код | Валюта |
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

- **Прямой вызов.** `HostAbi::read_item_listing(item, &abi, note, note_size)`: сначала выставьте `abi.size_bytes = sizeof(ItemListingAbi)`; хост заполняет не больше этого числа байт, записывает число заполненных обратно в `size_bytes` и не трогает байты после них. Заметка приходит с завершающим NUL, обрезанная по границе символа, чтобы поместиться; `note`, равный NULL, или `note_size`, равный 0, запрашивает только `abi.note_bytes` — полную длину заметки. Вызов возвращает `Status`, как выше, и `0`, если `abi` равен NULL или его `size_bytes` не покрывает `flags`. `ReadItemListing` делает всё это за вас и запрашивает снова, если заметка не помещается в 1 КиБ.

### Навыки, которые даёт предмет (`ReadItemGrantedSkills`) (desktop 395+)

Некоторые предметы дают навык: амулет, на котором выпал один из нескольких навыков, посох, скипетр. `ReadItemMods` показывает модификатор, который за этим стоит, но не сам навык. `ReadItemGrantedSkills(item)` перечисляет сами навыки, каждый с уровнем его камня, для любого предмета: надетого, лежащего в рюкзаке или во вкладке тайника, во вкладке торговца или на земле (WorldItem).

```cpp
PluginSDK::GrantedSkillList g = ctx()->Inventory.ReadItemGrantedSkills(item.Address);
if (g.Supported && g.Status > 0) {
    for (const PluginSDK::GrantedSkill& s : g.Skills) {
        // s.Name:  имя камня на языке игры, UTF-8 (обычно это имя навыка)
        // s.Path:  его путь метаданных, "Metadata/Items/Gems/SkillGem..." (сравнивайте без учёта регистра)
        // s.Level: 1-40 или -1, если уровень не читается
    }
}
```

- `Status`: число навыков (они лежат в `Skills`, в порядке предмета); `0` — предмет не даёт ни одного (пояс, большинство предметов); `-1` — не читается; `-2` — хост сейчас не может читать память игры: спросите позже. `Supported` равен `false` на хосте старше этого вызова (`HasGrantedSkills()` сообщает это заранее).
- `Name` — имя камня, обычно совпадающее с именем навыка; оно может быть короче собственного имени навыка (например, "Skeletal Warrior" у скипетра для навыка "Skeletal Warrior Minion"). Оно приходит на языке игры (см. «Локализованный текст предметов» ниже); как ключ, не зависящий от языка, используйте `Path` и сравнивайте его без учёта регистра (игра пишет некоторые пути со строчным `items`).
- `Level` равен -1, когда хост не может его прочитать; остальная часть записи при этом верна.
- `GemEntity`, сущность камня, меняется всякий раз, когда игра заново присылает предмет, как и `item.Address`: не храните её.
- Каждый вызов читает игру заново: читайте навыки предмета один раз (для вкладки торговца — один раз на каждое новое сканирование), а не каждый кадр.
- **Прямой вызов.** `HostAbi::enumerate_item_granted_skills(item, cb, userdata)` обходит по одному `GrantedSkillAbi` на навык (его строки действительны только во время обратного вызова; `cb` возвращает 0, чтобы остановиться; `cb`, равный NULL, только считает) и возвращает число посещённых или -1 / -2, как выше.

### Окно "The Well of Souls" (`ReadUnveilOptions`) (desktop 396+)

The Well of Souls — окно, в котором раскрывается ещё не раскрытый модификатор предмета: игрок кладёт предмет в ячейку колодца и нажимает Reveal, игра предлагает три модификатора, а игрок щёлкает по одному из них и нажимает Confirm. Текст на экране не называет тир. `ReadUnveilOptions()` перечисляет предложения на экране, каждое со своей строкой Mods.dat, выпавшими значениями и тиром для предмета в ячейке, пронумерованным так же, как его нумерует расширенная подсказка игры. Каждый вызов читает игру заново (ничего не кешируется), из любого потока.

```cpp
// Пока окно открыто: несколько раз в секунду, а не каждый кадр.
if (now - lastWellRead >= std::chrono::milliseconds(250)) {
    lastWellRead = now;
    PluginSDK::UnveilOptionList offers = ctx()->Inventory.ReadUnveilOptions();
    if (offers.Supported && offers.Status > 0) {
        for (const PluginSDK::UnveilOption& o : offers.Options) {
            // o.Index: номер варианта в игре (0, 1, 2 в порядке на экране); o.Selected: тот, по которому щёлкнули
            // o.Id / o.Hash32 / o.Level / o.GenerationType (1 префикс, 2 суффикс): его строка Mods.dat
            // o.Tier из o.TierCount: 1 = лучший для класса предмета в ячейке; 0 = тира нет
            // o.ItemEntity: предмет в ячейке
            std::string line = std::to_string(o.Index) + " " + o.Id + " T" + std::to_string(o.Tier);
            for (int32_t v : o.Values) line += " " + std::to_string(v);   // сырые выпавшие значения
            ctx()->Log.Info(line.c_str());   // "0 LocalAddedLightningDamageTwoHand6 T5 3 97" на арбалете
        }
    }
}
```

Детали контракта:

- **Только предложения на экране.** `Status`: число предложений (они лежат в `Options`, в порядке вариантов игры); `0` — на экране нет ни одного (окно закрыто, открыто, но ещё не раскрыто, или не найдено); `-1` — не читается (значение, которому хост не доверяет; частичного списка не бывает); `-2` — хост сейчас не может читать память игры (игры нет или для этой версии игры ещё нет игровых данных): спросите позже. `-1` бывает кратковременным (чтение совпало с Reveal, перебросом или щелчком): держите последний верный список и спросите снова при следующем опросе. `Supported` равен `false` на хосте старше этого вызова (`HasUnveilOptions()` сообщает это заранее). Игра хранит последние предложения в памяти после закрытия окна и до следующего Reveal; вызов их никогда не сообщает.
- **Опрашивайте, пока окно открыто**, не чаще нескольких раз в секунду (каждые 250–500 мс), а не каждый кадр. Во время анимации раскрытия предложения появляются по одному, поэтому их число может вырасти с 1 до 3 за несколько вызовов. Каждый вызов ищет по UI игры от его корня, как `FindElements` от корня, поэтому опрашивайте только там, где колодец может быть открыт, и лучше не из `DrawUI` в каждом кадре.
- **Ключ предложения — `Index`** (и `Hash32`), никогда не адрес: игра создаёт новые элементы предложений при каждом Reveal, а тому же предмету снова предлагаются те же модификаторы. `Selected` равен `true` у предложения, по которому щёлкнул игрок (Confirm ещё не нажат); выбрано не больше одного предложения.
- **Модификатор.** `Id`, `Hash32` и `Level` — это `Id` (ASCII), `HASH32` и `Level` его строки Mods.dat: сравнивайте по `Hash32` или `Id`, никогда по тексту на экране. `GenerationType` равен 1 для префикса, 2 для суффикса или 3 (GenerationType 3 в Mods.dat); модификатор любого другого типа делает весь вызов `-1`. `AffixName` — имя аффикса на языке игры, UTF-8 (см. «Локализованный текст предметов» ниже).
- **`Tier`** — число, которое расширенная подсказка предмета в игре (Alt) показывает для этого модификатора на этом предмете, 1 = лучший, из каталога модов POEFixer по классам для класса предмета в ячейке; `TierCount` — сколько тиров у модификатора в этом классе. `0` (с `TierCount`, равным 0) означает, что тира нет: модификатор без тиров (у модификаторов личей Amanamu, Ulaman и Kurgal одна строка на стат), модификатор, которого каталог не знает для этого класса, или предмет в ячейке не прочитан. После патча игры тир актуален настолько, насколько актуален каталог модов хоста.
- **`Values`** — выпавшие сырые значения статов модификатора в порядке его статов (не больше 8), как `ReadItemMods` выдаёт моды предмета: "Adds 3 to 97 Lightning Damage" — это `{3, 97}`; некоторые статы на экране масштабируются, например +1,56% шанса критического удара — это `156`.
- **Предмет в ячейке.** `ItemEntity` (одинаковый у всех предложений) — предмет в ячейке колодца, или 0, если хост не смог его прочитать (тогда каждый `Tier` равен 0). Передавайте его в `ReadItemMods`, `ReadItemPath` или любой другой вызов `ReadItem*`; пока окно открыто, игра заново присылает предмет, поэтому берите его из последнего вызова и не храните. Ячейка — это ещё и инвентарь, тот, что называется `Unveiling1`: найдите его id в `GetAll()` по `GetName(inv.InventoryId)` (34 в текущей игре; id инвентарей игры могут меняться с патчем, поэтому ищите его по имени), затем `Scan(id)`, а через кадр-другой `GetItems(id)` / `ReadSnapshot(id)` (продолжайте вызывать `Scan(id)`, пока читаете его). Это работает и до Reveal, и после закрытия окна: предмет остаётся в ячейке. Ещё не раскрытый модификатор предмета читается через `ReadItemMods` как строка Mods.dat `VeiledPrefix` или `VeiledSuffix`.
- **Прямой вызов.** `HostAbi::enumerate_unveil_options(cb, userdata)` обходит по одному `UnveilOptionAbi` на предложение, в порядке вариантов игры (его строки действительны только во время обратного вызова; `cb` возвращает 0, чтобы остановиться; `cb`, равный NULL, только считает), и возвращает число посещённых или 0 / -1 / -2, как выше. В отличие от других структур обхода, `UnveilOptionAbi` может расти в конце: его первое поле, `size_bytes`, — размер структуры хоста, и поле присутствует, только если оно целиком лежит в пределах `size_bytes`. `ReadUnveilOptions` делает это за вас: на более старом хосте поля за пределами его структуры сохраняют значения по умолчанию.

### Модификаторы предметов: два API, две области применения

`ComponentsService::ReadMods(addr)` возвращает только сводные флаги (`IsCorrupted`, `IsRelic`, `IsSplit`, `IsMirrored`, `IsSynthesised`, `IsIdentified`, `Rarity`, `ItemLevel`, `RequiredLevel`, `CraftedModCount`). Он **не** содержит списки модификаторов по категориям.

Для полной картины (сводка + списки модификаторов) используйте `InventoryService::ReadItemMods(entityAddr)`:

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

Другие прямые чтения по сущности (дешевле пересканирования, если у вас уже есть адрес предмета):

```cpp
int          rarity = ctx()->Inventory.ReadItemRarity(item.Address);
int          stack  = ctx()->Inventory.ReadItemStackCount(item.Address);
std::string  base   = ctx()->Inventory.ReadItemBaseTypeName(item.Address);
std::string  uniq   = ctx()->Inventory.ReadItemUniqueName(item.Address);
std::string  path   = ctx()->Inventory.ReadItemPath(item.Address);
```

**Предметы на земле через API инвентаря.** Все пять чтений `Inventory.ReadItem*` выше (и `ReadItemMods`) принимают КАК адреса предметов из инвентаря, ТАК и адреса контейнеров WorldItem. Адреса контейнеров автоматически разрешаются во внутренний предмет перед чтением, поэтому один и тот же код плагина работает и для предметов в сумках, и для предметов на земле:

```cpp
// `addr` может быть либо адресом предмета инвентаря, либо контейнером WorldItem.
PluginSDK::ItemMods im = ctx()->Inventory.ReadItemMods(addr);
int          rarity   = ctx()->Inventory.ReadItemRarity(addr);
std::string  baseName = ctx()->Inventory.ReadItemBaseTypeName(addr);
```

Если вам нужны адреса компонентов внутреннего предмета напрямую (например, чтобы вызвать `ctx()->Components.ReadStack(...)` или обойти сокеты), используйте `Entities.GetWorldItemInner` из раздела 7.

**Текст модификатора в стиле игры + базовые / агрегированные статы (v6, 2026-06-24).** Форматируйте любой ключ стата в тот же текст, который показывает внутриигровая подсказка, а также считывайте базовые защитные значения предмета и агрегированные свойства карты/вейстоуна:

```cpp
// Отрисовка модификатора так, как это делает игра ("19% increased Monster Damage").
for (const auto& m : im.ExplicitMods) {
    std::string text = ctx()->Inventory.FormatStat(m.StatKey, m.Value0, m.Value1);
    if (!text.empty()) { /* draw `text` */ }
}

// Базовые защитные значения предмета. EnergyShield — внутриигровое (вычисленное) значение;
// Ward/Armour/Evasion — базовые значения предмета. Valid == false, когда у предмета
// нет компонента Armour (валюта, самоцветы, украшения, вейстоуны, ...).
PluginSDK::ItemBaseStats bs = ctx()->Inventory.ReadItemBaseStats(item.Address);
if (bs.Valid) { /* bs.EnergyShield, bs.Ward, bs.Armour, bs.Evasion */ }

// Агрегированные статы с ключом по id стата — например, Item Rarity (8103) вейстоуна,
// Pack Size (8104), Monster Rarity (8105), Monster Effectiveness (8106),
// Waystone Drop Chance (8107).
for (const auto& [statId, value] : ctx()->Inventory.ReadItemAggregatedStats(item.Address)) {
    // сопоставьте statId → метку самостоятельно; значения — знаковые проценты
}
```

`FormatStat` использует набор описаний статов `.csd` хоста (загружается при первом обращении), поэтому возвращает пустую строку, пока эти данные не готовы — в таком случае используйте сырые поля `Mod` как запасной вариант. `ReadItemBaseStats` / `ReadItemAggregatedStats` принимают как адреса предметов из инвентаря, так и адреса контейнеров WorldItem. Передавайте значения так, как они лежат в `Mod`: текст показывает каждое число в той единице, в которой его показывает игра (1746 у `base_life_regeneration_rate_per_minute` — это `29.1 Life Regeneration per second`).

**Локализованный текст предметов (хост 347+).** Названия базовых типов и модов приходят на языке игрового клиента в UTF-8: `InventoryItem.BaseTypeName`, `ReadItemBaseTypeName`, `Mod.AffixName`, `Base.BaseTypeName`, `Flask.BaseType`, `Charm.BaseType` и `MonsterMod.Name`; `Player.Name` тоже в UTF-8. В корейском клиенте Seal Relic называется `인장 유물`, а не `Seal Relic`. Хосты до 347 превращали каждый не-ASCII символ в `?` (`?? ??`). `InventoryItem.UniqueName` и `ReadItemUniqueName` на английском при любом языке игры: это собственное имя уникального предмета (неопознанный получает имя по своему арту) или случайное имя опознанного редкого, поэтому имя в этом поле не доказывает, что предмет уникальный. `Flask.Name` и `Charm.Name` содержат это имя, если оно у предмета есть, иначе локализованный базовый тип. `Path`, `Mod.Name`, `Mod.StatKey` и `Mod.Id` остаются ASCII-идентификаторами. Сравнивайте эти строки побайтово или без учёта регистра только для ASCII: `std::tolower` на обычном `char` не работает с UTF-8. `Ui.FindPanelByStringId` тоже сравнивает id в UTF-8, в том же виде, в каком его возвращают `Ui.GetText` / `Ui.GetStringId`.

`FormatStat` всегда возвращает английский текст. `FormatStatLocalized` возвращает тот же текст на выбранном вами языке игры, чтобы плагин мог сверяться с тем, что игрок видит в игре:

```cpp
// "Korean", "Russian", "Simplified Chinese", ... или "ko", "ru", "zh-CN", ...
bool pending = false;
std::string ko = ctx()->Inventory.FormatStatLocalized(m.StatKey, m.Value0, m.Value1, "Korean", &pending);
if (pending) {
    // Хост ещё загружает этот язык: запросите снова в одном из следующих кадров, пустой результат не кэшируйте.
} else if (ko.empty()) {
    // Текста нет: неизвестный язык или стат, хост, у которого не загрузился набор .csd, либо хост до 347.
}
```

Языки: `English`, `French`, `German`, `Portuguese`, `Russian`, `Thai`, `Traditional Chinese`, `Simplified Chinese`, `Spanish`, `Korean`, `Japanese` (регистр букв не важен) или короткие коды `en`, `fr`, `de`, `pt`/`pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko`, `ja`. `nullptr`, `""` и `"English"` возвращают текст `FormatStat`. Первый запрос языка, когда набор `.csd` хоста уже загружен, разбирает этот язык в фоне гораздо быстрее секунды; до этого вызов возвращает пустую строку и выставляет `pending`. Хост берёт текст из файлов `.csd`, которые он и так скачивает и в которых есть все языки, поэтому ничего дополнительно не скачивается. Стат, который игра так и не перевела, сохраняет английский текст, как и в игре; хост, который не может прочитать свой `stat_descriptions.csd`, отвечает на каждый стат по-английски. Начиная с desktop 371 язык клиента — это `ctx()->Lang.GameLanguage().csdName` (§5, «Язык программы и язык игры»). Старый хост его не определяет: передавайте нужный вам. Например, плагин, который уже распознаёт надпись Highlight Items, знает, какой язык использует клиент.

### Фляги и талисманы

`ctx()->Flasks` — это удобное представление над поясом утилит (`Inventory[12]`): он собирает заряды каждой фляги/талисмана, состояние активности и расход за использование, чтобы вам не пришлось вручную сшивать компонент Charges, баффы игрока и сетку инвентаря.

```cpp
// Фляга жизни = слот 0, фляга маны = слот 1.
if (auto f = ctx()->Flasks.GetFlask(0); f && f->Valid) {
    ctx()->Log.Info((f->Name + " " +
        std::to_string(f->ChargesCurrent) + "/" +
        std::to_string(f->PerUseEffective) +
        (f->Usable ? " [usable]" : " [empty]") +
        (f->Active ? " [active]" : "")).c_str());
}

// Талисманы = слоты 0..2.
for (const auto& c : ctx()->Flasks.AllCharms()) {
    if (!c.Valid) continue;            // пустой слот пояса
    // c.Name, c.ChargesCurrent, c.Active, ...
}
```

`GetFlask(slot)` / `GetCharm(slot)` возвращают `std::nullopt`, когда слот вне диапазона или вы не в игре; надетый, но пустой слот возвращает значение с `Valid == false`. `AllFlasks()` / `AllCharms()` всегда возвращают `FlaskSlotCount()` / `CharmSlotCount()` элементов (2 / 3 в POE2), включая пустые, поэтому вы можете индексировать по позиции в поясе.

| Поле `Flask` | Значение |
|---|---|
| `ChargesCurrent`  | Текущий запас зарядов |
| `PerUseBase`      | Сколько зарядов тратит одно использование (без учёта модов) |
| `PerUseEffective` | `PerUseBase` с учётом собственных модов фляги «increased charges used» |
| `Usable`          | `PerUseBase > 0 && ChargesCurrent >= PerUseEffective` |
| `Active`          | Бафф фляги сейчас активен (берётся из баффов игрока) |
| `IsLife` / `IsMana` | Тип фляги (оба false = будущая утилитарная фляга) |
| `Name` / `BaseType` / `Path` | Отображаемое имя (уникальное → откат к базовому), базовый тип, путь в метаданных |
| `EntityAddress`   | Сущность предмета — передайте в `ReadItemMods`, чтобы получить список модов |
| `ModCount`        | Подсказка о том, сколько модов несёт предмет |

`Charm` имеет те же поля за вычетом `PerUseEffective`, `Usable`, `IsLife`, `IsMana`.

**Чтение списка модов.** Моды фляг/талисманов не встроены — `ModCount` лишь подсказка. За реальными аффиксами передайте `EntityAddress` в ридер модов инвентаря из предыдущего подраздела:

```cpp
if (auto f = ctx()->Flasks.GetFlask(0); f && f->Valid) {
    PluginSDK::ItemMods mods = ctx()->Inventory.ReadItemMods(f->EntityAddress);
    for (const auto& m : mods.ExplicitMods) { /* m.AffixName, m.StatKey, m.Value0 */ }
}
```

**Ограничение.** `PerUseEffective` учитывает только *собственные* моды фляги «increased charges used». Общеигровой пассивный стат `flask_charges_used_positive_percentage` пока не складывается, поэтому `PerUseEffective` может занижать значение, когда пассивка повышает расход зарядов. `ChargesCurrent`, `Active` и список модов — точные.

---

## 9. Дерево UI

UI-дерево игры предоставляется как адреса элементов типа `uintptr_t`. Начните с корня, обходите потомков, читайте поля элементов.

Чистый способ найти известную панель — её имя элемента управления (ниже), одинаковое на любом языке клиента. `FindPanelByStringId` вместо этого сравнивает локализованный текст, причём только у прямых потомков родителя:

```cpp
uintptr_t gameUiRoot = ctx()->Ui.GetGameUiRoot();
auto shops = ctx()->Ui.FindElements(gameUiRoot, "NPCBuyWindow", PluginSDK::UiMatchKind::ControlName,
                                    /*maxDepth*/ 2, /*visibleOnly*/ true, /*maxResults*/ 1);
uintptr_t shopPanel = shops.empty() ? 0 : shops[0];
if (shopPanel) {
    // panel is on-screen
}
```

Ручной обход дерева, если имя неизвестно:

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

`GetStringId` и `GetText` читают одно и то же поле: отображаемый текст элемента в UTF-8 на языке клиента (`Highlight Items` на английском клиенте, `아이템 강조하기` на корейском). Это не идентификатор, независимый от языка, поэтому id, с которым вы сравниваете, должен быть известен для каждого языка клиента: вместо этого сравнивайте имя элемента управления (ниже) или ищите элемент по структуре.

> `ctx()->Sekhema.GetUiStringId()` читает то же поле, но обрезает текст до 255 байт: через него `SekhemaHelper` читает числа HUD испытания. В новом плагине используйте `GetText()`.

### Имена элементов управления и поиск (`GetControlName`, `FindElements`)

Многие элементы UI несут также **имя элемента управления** (control name): внутреннее имя элемента в движке (`death_screen`, `respawn_button`, `NPCBuyWindow`), одинаковое на всех языках клиента. У кнопки обычно есть имя элемента управления и нет текста; у её дочерней надписи есть текст и нет имени. Элементы без имени возвращают `""`.

```cpp
std::string name = ctx()->Ui.GetControlName(element);   // "", если у элемента нет имени
```

`FindElements` ищет под корнем в ширину (сначала ближайшие к корню уровни) элементы, у которых имя элемента управления равно тексту (`UiMatchKind::ControlName`), начинается с него (`UiMatchKind::ControlNamePrefix`) или у которых локализованный текст равен ему (`UiMatchKind::StringId`):

```cpp
using PluginSDK::UiMatchKind;
// root 0 = GetGameUiRoot(); visibleOnly: сам элемент и каждый предок до корня должны быть видимы
auto screens = ctx()->Ui.FindElements(0, "death_screen", UiMatchKind::ControlName, /*maxDepth*/ 12,
                                      /*visibleOnly*/ true, /*maxResults*/ 1);
if (!screens.empty()) {
    auto buttons = ctx()->Ui.FindElements(screens[0], "respawn_at_checkpoint_button",
                                          UiMatchKind::ControlName, 8, true, 1);
    float x, y, w, h;
    if (!buttons.empty() && ctx()->Ui.ComputeScreenRect(buttons[0], x, y, w, h)) { /* click its centre */ }
}
```

Хост ограничивает каждый вызов: `maxDepth` обрезается до 32, читается не более 4000 элементов, у каждого элемента просматривается не более 2048 потомков. `IsVisible()` проверяет только собственный флаг элемента; `FindElements(..., visibleOnly = true)` проверяет всю цепочку предков. Ищите от самого маленького известного корня (панели, которую вы уже однажды нашли) и не ищите каждый кадр: поиск по всему дереву стоит одно чтение памяти на элемент. Имена элементов управления узнают вживую (дамп UI с `GetControlName` для каждого элемента); то, что имя совпадает с id элемента в `.ui`-файлах игры, — хорошая первая догадка, а не правило. `HasControlNames()` / `HasFindElements()` равны false на хосте до desktop 365, где оба вызова возвращают пустые результаты.

---

## 10. Рендеринг и проекция

Три помощника по проекции, две системы координат.

**Перспектива (3D-мир → экран)** — та же проекция, которой игра рисует объекты в мире. Подходит для имён над головой, отладочных маркеров, индикаторов целей:

```cpp
float sx, sy;
if (ctx()->Render.WorldToScreen(e.WorldX, e.WorldY, e.WorldZ, sx, sy)) {
    ImGui::GetBackgroundDrawList()->AddCircleFilled({sx, sy}, 4.f, IM_COL32(255,0,0,255));
}
```

**Изометрия (сетка → миникарта)** — для радар-оверлеев, отрисованных на большой или миникарте. Эти вызовы учитывают зум, панорамирование и поворот видимой карты:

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

Для пакетной математики (без вызова функции на каждую сущность) возьмите трансформацию один раз и выполняйте проекцию инлайном:

```cpp
PluginSDK::MapTransform t = ctx()->Render.GetLargeMapTransform();
if (t.IsVisible) {
    // dx = gx - t.PlayerGridX; dy = gy - t.PlayerGridY;
    // sx = t.CenterX + (dx - dy) * t.ScaleX;
    // sy = t.CenterY + ((z - snap.Player.TerrainHeight) * worldToGrid - (dx + dy)) * t.ScaleY;
}
// And ctx()->Render.GetMiniMapTransform() for the minimap.
```

Смотрите `Plugins/Radar/src/Radar.cpp` — рабочий радар, построенный исключительно на этих вызовах.

---

## 11. Ландшафт и сетка проходимости

Сетка проходимости — это битмап с 4 битами на тайл, показывающий, на какие клетки рельефа игрок может наступить. Хост обновляет её при каждой смене области; плагины получают стабильный хендл, живущий до тех пор, пока плагин его не освободит (через RAII).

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

`Width()` считает клетки, по две на байт, поэтому строка занимает `Width() / 2` байт. `HeightGridHandle` повторяет ту же форму, но хранит по одному `float` на тайл (`Data()` — это `const float*`, плюс `ElementCount()` и `SizeBytes()`).

**Не подписывайтесь на `OnAreaChange`, чтобы обновить хендл.** Событие срабатывает, когда воркер хоста зафиксировал смену области, но новая сетка проходимости к этому моменту может быть ещё не разобрана — вы получите устаревший указатель на кадр-другой. Вместо этого опрашивайте её каждый кадр в `DrawUI`:

```cpp
auto current = ctx()->Terrain.GetWalkableGrid();
if (current.Data() != m_walkable.Data()) {
    m_walkable = std::move(current);   // swap when the host re-parses
}
```

Это дёшево (один вызов ABI и одно сравнение указателей). Боевую версию смотрите в `Plugins/Radar/src/Radar.cpp`.

Прочие аксессоры рельефа:

```cpp
bool  ok        = ctx()->Terrain.IsWalkable(gx, gy);
float worldZ    = ctx()->Terrain.GetTerrainHeight(gx, gy);
float worldToG  = ctx()->Terrain.GetWorldToGridConvertor();

ctx()->Terrain.EnumerateTgtLocations([](const PluginSDK::TgtLocation& loc) {
    // loc.Path, loc.TileX, loc.TileY, loc.X, loc.Y
    return true;  // continue
});
```

### Сгенерированные комнаты (`GetAreaRooms`)

Область собирается из комнат (файлы `.arm`). `GetAreaRooms()` перечисляет именованные комнаты текущей области — тот же список, с которым встроенный Радар хоста сопоставляет свои цели-комнаты (`RoomPattern` в `Resources/radar/room_targets.json`), — с границами и центром каждой комнаты.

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

- Клетки сетки — это единицы `IsWalkable`, сетки проходимости и сеточных позиций сущностей.
- `GridX` / `GridY` — точка, от которой отталкиваются цели-комнаты Радара. Перед построением пути Радар привязывает её к проходимой клетке; сам центр может быть непроходимым, поэтому привяжите его так же, прежде чем строить к нему путь.
- `IsWalkable(gx, gy)` правильно читает упакованную сетку проходимости на хостах, где есть `GetAreaRooms` (`Supported == true`). Старые хосты читают в нём не тот байт; если нужно их поддерживать, декодируйте `GetWalkableGrid()`, как показано выше.
- `Matches(pattern)` применяет правило `RoomPattern` Радара: совпасть должно всё имя целиком, регистр ASCII не учитывается, `*` совпадает с любой последовательностью символов, других подстановочных знаков нет. `"*Ritual*"` совпадает с `.../Rooms/Ritual_02.arm`, а `"Ritual_02.arm"` — нет. Пустой шаблон не совпадает ни с чем.
- `Ready == false` вне игры, во время загрузки и пока хост ещё читает новую область: комнаты этой области пока неизвестны. Не используйте список предыдущей области; спросите снова на следующем кадре. Готовый список может быть пустым. `Supported == false` на старом хосте.
- Комнаты без пути к ресурсу в список не попадают. Не каждая лиговая механика на каждой карте является отдельной комнатой.

`GetAreaRooms()` копирует все комнаты (около 2 мкс для обычной области из 40 комнат, около 10 мкс для 200). Чтобы копировать только при изменении списка, храните последний результат и сравнивайте его `Revision` с `GetAreaRoomsRevision()`. Ненулевая ревизия обозначает один опубликованный список и никогда не повторяется для другого списка, пока программа работает; пока список не готов, ревизия равна 0.

```cpp
// PluginSDK::AreaRooms m_rooms;  (a plugin member)
if (!m_rooms.Supported || ctx()->Terrain.GetAreaRoomsRevision() != m_rooms.Revision)
    m_rooms = ctx()->Terrain.GetAreaRooms();   // Ready, Revision, Rooms
```

---

## 12. События

Подписывайтесь на события, эмитируемые хостом. Каждая `Subscribe` возвращает `Token`, который позже можно передать в `Unsubscribe`. Пока плагин выключен, хост не вызывает ни один его callback, но сохраняет подписки: когда следующий `OnEnable` вернёт управление, их события придут снова. Поэтому отписывайтесь в `OnDisable` от того, на что подписались в `OnEnable`. Если от какого-то вида событий вы никогда не отписываетесь (два события attach ниже), хост завершает прежнюю подписку, когда следующий `OnEnable` снова подписывается на этот вид, поэтому callback не удваивается. Выгрузка плагина завершает все оставшиеся подписки.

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

Четыре вида событий: `AreaChange`, `Frame`, `GameAttached`, `GameDetached`. Есть также универсальный `Subscribe(EventKind, callback)`, если вам удобнее построить таблицу диспетчеризации.

`const_cast` обязателен, потому что `Events` мутирует свою внутреннюю карту токенов. Базовый класс возвращает `const Context*`, чтобы случайно не мутировать остальные сервисы.

### Группировка подписок

Если в вашем плагине несколько подписок, шаблон из `ExamplePlugin` — аккуратный способ держать симметрию enable/disable: соберите токены и счётчики в одну структуру состояния и пропустите всё через пару `SubscribeAll/UnsubscribeAll`:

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

Полный паттерн смотрите в `Plugins/ExamplePlugin/examples/ExampleEvents.h`.

---

## 13. OverlayService — захват ввода, Useless-entity и расширенное сканирование entity

`ctx()->Overlay` экспонирует три per-plugin запроса, влияющих на поведение всего хоста. Хост хранит per-plugin состояние, ключ — указатель `this` вашего плагина, и OR-агрегирует флаги со встроенным состоянием хоста (видимость главного меню, AutoCraft lock, встроенный пикер Add-Entity-from-Map, запросы других плагинов). Авто-очистка при Disable/Unload плагина — упавший или забывший выключить флаг плагин не залипит overlay в странном состоянии навечно.

### SetIncludeSleepingEntities

По умолчанию `EntitiesService.Enumerate` и `Snapshot.Entities` скрывают entity с состоянием `EntityState::Useless` (хостовый «sleeping»-фильтр, отсекающий далёкие/спящие монстры, NPC, сундуки). Это ограничивает CPU на снапшот — в типичной зоне сотни Useless-entity, которые плагину не интересны.

Для map-picker UI и debug-вьюверов, которым нужен полный entity-пул зоны (чтобы пользователь мог кликнуть на entity, ещё не активного), выключите фильтр:

```cpp
ctx()->Overlay.SetIncludeSleepingEntities(true);
// Теперь ctx()->Entities.Enumerate видит и Useless-entity тоже (мёртвые монстры,
// открытые сундуки, ...). Это НЕ заставляет хост читать далёкие entity:
// для этого служит SetEntityScanFlags(EntityScan::IncludeSleeping) ниже.
```

Вопреки названию, этот запрос лишь возвращает в выдачу entity в состоянии `EntityState::Useless`; он не расширяет то, что читает хост. **Цена:** примерно +5–15% CPU на снапшот за кадр пока включено. Оставляйте ВЫКЛ если не нужно.

### SetEntityScanFlags

По умолчанию список entity хоста содержит entity из игровой коллекции бодрствующих entity (примерно сетевой пузырь вокруг игрока) без декоративных id (`>= 0x40000000`). `SetEntityScanFlags` расширяет то, что читает хост, сразу для всех плагинов, пока об этом просит хотя бы один плагин (desktop 365+; на старых хостах `HasEntityScanFlags()` равен false, а вызов ничего не делает):

```cpp
using PluginSDK::EntityScan;
ctx()->Overlay.SetEntityScanFlags(EntityScan::IncludeSleeping);  // + коллекция спящих entity, декоративные id
ctx()->Overlay.SetEntityScanFlags(EntityScan::StashObjects);     // держать список объектов тайника (§6); включает IncludeSleeping
ctx()->Overlay.SetEntityScanFlags(0);                            // снять запрос
```

- `IncludeSleeping`: список entity также содержит игровую коллекцию спящих entity (`Entity::IsSleeping == true`) и декоративные id из коллекции бодрствующих entity. Для Useless-entity по-прежнему нужен `SetIncludeSleepingEntities(true)`.
- `StashObjects`: `GameService::EnumerateStashObjects` отвечает (без этого флага он возвращает `std::nullopt`).
- Неизвестные биты игнорируются. Каждый вызов заменяет предыдущие флаги этого плагина.

**Цена:** чтение коллекции спящих entity — самая дорогая часть обхода entity хостом в плотных зонах, и снапшот каждого плагина растёт вместе с ней. Держите флаги только пока они нужны (например, `StashObjects` в городах и убежищах) и снимайте их через `SetEntityScanFlags(0)`.

### SetWantsOverlayInput

Окно overlay обычно **click-through** (`WS_EX_TRANSPARENT`): каждый клик мыши проходит насквозь в игру. Это правильный дефолт для read-only оверлеев (радар, health-bars, DPS-readout) — игрок продолжает играть, не замечая overlay.

Как только плагину нужно, чтобы пользователь **кликнул внутри overlay** — подтвердить popup, выбрать entity на карте, перетащить маркер — дефолт ломается. `SetWantsOverlayInput(true)` просит хост начать ловить клики там, где их перекрывают ImGui-окна плагина:

```cpp
ctx()->Overlay.SetWantsOverlayInput(true);
// ...
// Когда закончили (пользователь выбрал, закрыл popup, нажал Escape):
ctx()->Overlay.SetWantsOverlayInput(false);
```

Per-frame логика хоста ловит клики ТОЛЬКО там, где курсор над видимым ImGui-окном — везде ещё click-through сохраняется, и игрок продолжает двигаться/атаковать/лутать вокруг вашего popup.

**Scope (важно):**

- **Кнопки мыши (LMB/RMB):** ДА — гейтятся этим флагом.
- **Позиция мыши / hover:** ВСЕГДА работает независимо от флага. Hover-tooltip'ы не требуют этот флаг.
- **Клавиатура:** ВСЕГДА доходит до плагина через WindowProc хоста, независимо от флага. `ImGui::IsKeyPressed(ImGuiKey_Escape)` работает в обоих режимах.

### Caveat про background-draw-list — ЧИТАЙТЕ для map-picker плагинов

Если рисуете кликабельные маркеры через `ImGui::GetBackgroundDrawList()` (типично для radar / large-map оверлеев), background-draw-list не имеет ImGui-окна за собой. Hit-test хоста проходит по `ctx->Windows`, ничего не находит под курсором, восстанавливает click-through — маркеры видны, но не кликабельны.

Фикс: откройте настоящее ImGui-окно поверх picker-области и поместите `ImGui::InvisibleButton` внутри. Окно — это то, что видит hit-test хоста; InvisibleButton даёт `ImGui::IsItemClicked()` для детекции клика. Скетч:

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

// Рисуем маркеры через ImGui::GetForegroundDrawList() (или GetWindowDrawList()):
ImDrawList* dl = ImGui::GetForegroundDrawList();
ctx()->Terrain.EnumerateTgtLocations([&](const auto& tgt) {
    float sx, sy;
    if (ctx()->Render.GridToLargeMap(tgt.X, tgt.Y, 0.f, sx, sy)) {
        ImVec2 mp = ImGui::GetMousePos();
        bool hovered = std::hypot(mp.x - sx, mp.y - sy) < 12.f;
        dl->AddCircleFilled({sx, sy}, 8.f, hovered ? 0xFF00FFFF : 0xFFFFFF00);
        if (clickedThisFrame && hovered) {
            // пользователь выбрал этот POI
        }
    }
    return true;
});
ImGui::End();
```

Меньшие окна, покрывающие только picker-область, работают так же — хосту неважен размер, важно лишь чтобы под курсором было какое-то ImGui-окно.

### Полный пример — Add POI from Map

```cpp
class RadarPlugin : public PluginSDK::Plugin {
    bool m_pickerMode = false;

    void DrawUI() override {
        if (!ctx()->Game.IsInGame()) return;
        ImGui::SetCurrentContext((ImGuiContext*)ctx()->ImGuiContext);

        // Toggle на хоткей. Клавиатура достаёт плагин независимо от
        // состояния захвата мыши, поэтому работает даже когда overlay в
        // click-through режиме.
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
        // ... picker UI (см. Caveat про background-draw-list выше для
        //     паттерна ImGui::Begin + InvisibleButton).
    }

    void OnDisable() override {
        // Подстраховка. Хост и сам почистит флаги при disable, но явная
        // очистка держит состояние согласованным если синхронный кадр
        // выстрелит между OnDisable и bookkeeping в PluginManager.
        ctx()->Overlay.SetIncludeSleepingEntities(false);
        ctx()->Overlay.SetWantsOverlayInput     (false);
    }
};
```

### Информационные окна: `PluginSDK::InfoWindow` (`PluginInfoWindow.h`)

Окно, которое показывает информацию (счётчик, список, таймер), рисуйте через `PluginSDK::InfoWindow` вместо `ImGui::Begin` (desktop 366+). Тогда хост даёт ему ту же кнопку с шестерёнкой, что и своим окнам: **Закрепить окно**, **Режим оверлея игры** (выключен: окно покидает игру, и его можно поставить в любое место на экранах пользователя), **Сбросить положение** и **Закрыть**. Хост запоминает положение и размер окна отдельно в игре и вне её, а также свёрнуто ли оно, в собственном файле по ключу из id вашего плагина и id окна, поэтому плагину не нужно хранить для него никакого положения. Плагинам, которые его используют, нужен desktop 366 (`min_host_version` 366 в `tools/plugin_publish/plugins.json`).

```cpp
#include "../../POEFixer/plugin_sdk/PluginInfoWindow.h"

void DrawUI() override {
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
    if (!m_showList) return;
    PluginSDK::InfoWindowOptions o;
    o.id = "list";                            // постоянный: 1-48 символов из [A-Za-z0-9_.-]
    o.title = "Skill DPS";                    // nullptr для окна с ImGuiWindowFlags_NoTitleBar
    o.flags = ImGuiWindowFlags_AlwaysAutoResize;
    o.defaultPos = ImVec2(40, 200);
    o.legacyPos = ImVec2(m_oldX, m_oldY);     // ранее сохранённая вами позиция: один раз заполняет хранилище хоста
    ImGui::SetNextWindowBgAlpha(0.8f);        // стиль уровня окна задаётся до окна...
    {
        PluginSDK::InfoWindow window(ctx()->Overlay, o, &m_showList);   // кнопка Закрыть сбрасывает m_showList
        if (window) ImGui::Text("...");
    }                                         // ...здесь окно заканчивается: стили снимайте после этого места
    if (!m_showList) SaveSettings();
}
```

Правила:

- Вызывайте его только из `DrawUI`. Окно ничего не рисует, если оно закрыто, свёрнуто или в этом кадре не показывается.
- Никогда не вызывайте для него `SetNextWindowPos` или `SetNextWindowCollapsed`, а `SetNextWindowSize` — только для окна с `AlwaysAutoResize` / `NoResize`: всё остальное принадлежит хосту.
- Стиль уровня окна (`PushStyleVar`, `PushStyleColor`, `SetNextWindowBgAlpha`, `SetNextWindowSizeConstraints`) задавайте до окна, а снимайте после его завершения, но никогда между ними. Вне игры окно рисуется в другом ImGui-контексте: пока окно открыто, хост привязывает к нему ваш плагин (`ctx()->ImGuiContext` следует за ним), а в конце привязывает обратно.
- Внутри окна рисуйте только в самом окне (без `GetForegroundDrawList()`), а `ImGui::GetIO().MousePos` сравнивайте с позициями на экране игры только пока `window.Detached()` равно false.
- Оставьте свои внутриигровые флаги click-through (`NoInputs` или `NoMove`, пока ваши настройки закрыты): хост снимает их только пока окно находится вне игры.
- На хосте старше 366 тот же код рисует обычное окно ImGui в позиции `legacyPos` / `defaultPos`, без шестерёнки.

### Жизненный цикл и агрегация

- Все запросы **идемпотентны** — повторный `Set(true)` подряд — no-op, счётчик не двоится.
- Все **OR-агрегируются** со встроенным состоянием хоста и с запросами каждого другого плагина. Несколько плагинов в picker-режиме одновременно сосуществуют без проблем.
- Хост **автоматически чистит** все флаги плагина при его отключении (через Plugins-вкладку, crash-disable, или Shutdown). Краш в середине кадра не залипит overlay в captured-режиме навечно — но плагины должны всё равно явно парить on/off-вызовы, чтобы соседние плагины и игра оставались отзывчивыми между этим.
- **Латентность:** вызов Set обновляет флаг синхронно, но реальное изменение поведения произойдёт на следующем кадре хоста (для overlay input) или следующем тике GameClient worker (для фильтров entity, скана entity и списка объектов тайника). Sub-frame, незаметно.
- Все методы **безопасны для вызова из любого потока**.

### Вывод на контроллер (`ctx()->Gamepad`)

Плагин может нажимать кнопки на контроллере самой игры (desktop 366+) так же, как это делают AutoPot и Hotkeys хоста. Хост добавляет нажатие к тому, что игрок нажимает на контроллере, выбранном в игре (XInput или поддерживаемый нативный ввод). Он не устанавливает виртуальный контроллер или драйвер, а нажатие доходит до игры, только пока игра в режиме контроллера и на переднем плане собственное окно игры.

```cpp
void OnEnable(bool) override {
    if (ctx()->Gamepad.IsSupported()) ctx()->Gamepad.RequestOutput(true);   // пока функция включена
}

// В собственном рабочем потоке, никогда в DrawUI: Pulse может блокироваться на несколько сотен миллисекунд.
void Press() {
    if (ctx()->Game.IsHostAutomationActive()) return;
    if (!ctx()->Gamepad.GetState().Ready()) return;   // например, KeyboardMode или NotInFront: фокус у другого окна
    switch (ctx()->Gamepad.Pulse(PluginSDK::GamepadButton::X, 120)) {
    case PluginSDK::GamepadPulseResult::Admitted: break;   // уже на пути в игру
    case PluginSDK::GamepadPulseResult::Refused:  break;   // не сейчас, ничего не нажато: повторите позже
    default: break;                                        // NotRequested, HostAutomation, NotEnabled, ...
    }
}

void OnDisable() override {
    ctx()->Gamepad.Cancel();                 // отпустить всё, что ещё удерживается
    ctx()->Gamepad.RequestOutput(false);
}
```

Правила:

- **Сначала запросите вывод.** Вызывайте `RequestOutput(true)`, пока включена функция, которая нажимает кнопки, а не вокруг каждого нажатия: хост подключается к контроллеру игры, только пока его кто-то запрашивает (ваш плагин, AutoPot или Hotkeys), и отключается, когда останавливается последний из них. Без запроса `Pulse` отвечает `NotRequested`. `RequestOutput(false)` отзывает запрос и отпускает кнопки, которые ваш плагин ещё удерживает. Хост снимает ваш запрос, когда плагин выключается, выгружается или падает. Первый запрос выделяет вашему плагину один из 16 слотов вывода, который остаётся за ним, пока плагин не будет выключен или выгружен, в том числе после отзыва запроса; когда свободного слота нет, `RequestOutput(true)` возвращает `false` (попробуйте позже).
- **Нажатие заканчивается само.** `Pulse(button, holdMs, holdLeftTrigger)` удерживает кнопку `holdMs` (100–9950 мс), а затем отпускает её. `holdLeftTrigger` удерживает LT столько же (комбинации LT + кнопка). `Cancel()` отпускает все кнопки, которые ещё удерживают нажатия вашего плагина, и никогда не отпускает нажатия другого плагина или хоста.
- **Интервал повтора.** Ту же кнопку можно нажать снова, когда после принятия нажатия пройдёт время удержания плюс примерно 100 мс, поэтому одна кнопка повторяется не чаще чем раз в 200 мс. Нажатие раньше этого срока отвечает `Refused`, пока `GetState().Status` равно `Ready`. Эти интервалы относятся только к вашему плагину.
- **Удерживаемые кнопки объединяются.** Кнопка, которую удерживает ваш плагин, объединяется с той же кнопкой, нажатой игроком, AutoPot, Hotkeys или другим плагином: пока она удерживается, их нажатия этой кнопки не создают в игре нового нажатия. Удерживайте кнопку только столько, сколько нужно игре.
- **`Refused` можно безопасно повторить**: ничего не было нажато. `Admitted` означает, что нажатие передано игре, а не что игра его прочитала.
- **Не во время автоматизации хоста.** Пока автоматизация хоста управляет вводом в игре (`ctx()->Game.IsHostAutomationActive()`), `Pulse` отвечает `HostAutomation`, а нажатие, которое ваш плагин ещё удерживает в момент её начала, отпускается.
- **Потоки.** Любой вызов потокобезопасен. Вызывайте `Pulse` и `Cancel` из собственного рабочего потока, никогда из `DrawUI`.
- **Режим ввода игры.** `GetState().ControllerUi` равно `1`, пока игра показывает интерфейс для контроллера, `0` — для интерфейса мыши и клавиатуры и `-1` вне игры. В режиме мыши и клавиатуры статус равен `KeyboardMode`, и нажатия отклоняются: тогда отправляйте собственные клавиши и клики.
- **Значения статуса**: `Idle` (никто не запрашивает вывод), `WaitingForGame`, `NoController` (в игре не выбран контроллер), `KeyboardMode`, `Ready` (нажатие может дойти до игры сейчас), `NotInFront` (фокус у другого окна, в том числе у собственного окна меню POEFixer: нажатия отклоняются), `UnsupportedBuild`, `Busy` (временно занят, проходит само: хост ещё проверяет игру или завершает изменение вывода на контроллер либо этим выводом владеет другой POEFixer), `Error` (восстанавливается сам), `UnsupportedController` (только хост до 374: выбранный контроллер был не XInput), `ForeignHook` (ввод контроллера изменяет другая программа), `IncompatibleBridge` (перезапустите игру), `Unsupported` (хост до 366). `GetState().Port` — индекс пользователя XInput, который читает игра, пока статус `Ready` или `NotInFront`, иначе `-1`. `ctx()->Game.IsForeground()` также считает игрой собственные окна POEFixer; для нажатий на контроллере ориентируйтесь на `GetState().Ready()`.

У нативного контроллера нет индекса XInput: `GetState().Port` остаётся `-1`, даже когда вывод готов. Проверяйте готовность по `GetState().Ready()` или `Status`, а не по `Port`. Поддержка нативных контроллеров зависит от версии хоста и игры.
- **Кнопки**: `A`, `B`, `X`, `Y`, `Start`, `Back`, `DPadUp`, `DPadDown`, `DPadLeft`, `DPadRight`, `LB`, `RB`, `LS`, `RS` (нажатия стиков), `LT`, `RT` (триггеры, нажатые до конца). Кнопку Guide отправить нельзя, а стики никогда не двигаются.
- На хосте до 366 `IsSupported()` равно false, `RequestOutput` возвращает false, `Pulse` отвечает `Unsupported`, а `GetState().Status` равно `Unsupported`. Плагину, который нажимает кнопки, нужен `min_host_version` 366 (`tools/plugin_publish/plugins.json`).

---

## 14. Цены — загрузка цен предметов хостом

Хост загружает рыночные цены в фоновом потоке и предоставляет их каждому плагину через `ctx()->Prices`. Плагины **не** запрашивают цены сами — за встроенным радаром, оверлеями хоста и всеми плагинами стоит единая общая база цен.

- **Источник цен** (по умолчанию poe.ninja, либо poe2scout) и **лигу** выбирает пользователь в **Конфигурация → Настройки → Цены**. Плагины всегда читают этот выбор; сами они ничего не выбирают.
- Цены **обновляются во время работы программы**: примерно раз в час, после неудачной загрузки и сразу, когда пользователь выбирает другой источник или лигу. Сбрасывайте все сохранённые цены при изменении `ctx()->Prices.GetRevision()`; никогда не храните цены всю сессию.
- Все цены **выражены в Chaos**. `GetRates()` даёт курс Divine / Exalted, если хотите показывать в этих единицах.

### Поиск цены

```cpp
PluginSDK::PriceResult p = ctx()->Prices.LookupPrice("Divine Orb");
if (p.found) {
    ctx()->Log.Info(("Divine Orb = " + std::to_string(p.chaos) + "c").c_str());
    // p.category — какая категория совпала (currency, fragments, runes,
    // …, либо категория уникального предмета). Удобно ветвить currency vs. unique.
}
```

`LookupPrice` принимает **отображаемое имя** предмета (имя валюты, имя уника или базовый тип) и выполняет нечёткое сопоставление на стороне хоста по всем загруженным категориям. Промах возвращает `found == false` и нулевые цены.

| Поле `PriceResult` | Тип | Значение |
|---|---|---|
| `found`    | `bool`        | Цена найдена |
| `chaos`    | `float`       | Цена в Chaos Orb (каноническая единица) |
| `divine`   | `float`       | Та же цена в Divine Orb |
| `exalt`    | `float`       | Та же цена в Exalted Orb |
| `category` | `std::string` | Совпавшая категория (currency / fragments / runes / … / категория уника) |

### Цена предмета (`LookupPriceByItem`)

`LookupPrice` сопоставляет имя, поэтому его ответ зависит от того, какое имя вы передаёте: английские имена работают всегда, а названия базовых типов, прочитанные из игры, приходят на языке игры (§8). `LookupPriceByItem` (desktop 371+) оценивает сам предмет по его идентичности (редкость, имя уника, путь базового предмета), поэтому даёт одну и ту же цену на любом языке игры. Неопознанный уник оценивается по его арту.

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

- `item` — адрес сущности предмета: `Address` предмета инвентаря или `Address` сущности WorldItem на земле (хост читает предмет внутри неё).
- `englishName` (необязательный) получает английское имя, по которому искалась цена, в том числе когда у предмета нет цены. Используйте его для сопоставления со своими английскими списками предметов или как ключ кэша, который не меняется вместе с языком игры.
- Каждый вызов заново читает предмет из памяти игры в вашем потоке: вызывайте его один раз для предмета и кэшируйте английское имя по id сущности, а не вызывайте его каждый кадр.
- `found == false` с английским именем: предмет известен, но цены у него нет. `found == false` с `""`: предмет не удалось прочитать (например, его уже нет).
- На хосте до 371 `CanLookupByItem()` равно `false`, а `LookupPriceByItem` отвечает `found == false` и `""`: там ищите цену по имени.

### Курсы и статус загрузки

```cpp
PluginSDK::PriceRates  r = ctx()->Prices.GetRates();   // divineInChaos, exaltedInChaos
PluginSDK::PriceStatus s = ctx()->Prices.GetStatus();
if (!s.loaded) {
    // Ещё не готово (грузится или все категории упали).
    // s.catsOk / s.catsPending / s.catsFailed показывают, насколько продвинулся загрузчик.
}
```

`GetStatus().loaded` — это признак, который надо проверять перед показом цен: он становится true только когда пришли курсы конвертации плюс хотя бы первая категория. До этого показывайте состояние «загрузка цен…», а не нули.

---

## 15. Устройства Runeshape

`ctx()->Runeshape` предоставляет устройства **Expedition2Encounter** («Runeshape»), которые хост нашёл в текущей локации, вместе с наградой, которую дал бы каждый рецепт. Хост сам проходит цепочку устройства и делает офлайн-сопоставление рецепта; ваш плагин просто читает результат. Именно это питает тег награды встроенного радара и окно Runeshape в NinjaPricer — сторонний плагин может отрисовать те же данные.

```cpp
for (const PluginSDK::Runeshape& rs : ctx()->Runeshape.Runeshapes()) {
    // rs.color даёт каждому устройству свой цвет (для группировки/подкраски).
    // rs.bestIndex — индекс самой дорогой награды (или -1).
    for (const PluginSDK::RuneshapeReward& rw : ctx()->Runeshape.Rewards(rs.entityId)) {
        if (rw.priced)
            ctx()->Log.Info((rw.name + " x" + std::to_string(rw.count) +
                             " = " + std::to_string(rw.totalChaos) + "c").c_str());
        if (rw.propagatingCount > 0)   // 0.5.4: руна(ы), переносимые на следующий remnant
            ctx()->Log.Info(("  propagates: " + rw.propagatingRunes).c_str());
    }
}
```

| Поле `Runeshape` | Тип | Значение |
|---|---|---|
| `entityId`    | `uint64_t`    | id сущности устройства — передаётся в `Rewards()` |
| `color`       | `uint32_t`    | Упакованный RGBA, стабильный на устройство (для группировки / подкраски) |
| `isUnique`    | `bool`        | Устройство предлагает рецепт уникального предмета |
| `holeCount`   | `int`         | Число отверстий под руны на якоре |
| `anchorName`  | `std::string` | Имя якорной руны |
| `rewardCount` | `int`         | Число слотов наград |
| `bestIndex`   | `int`         | Индекс награды с наибольшим `totalChaos`, либо `-1` |
| `propagatingSlots` | `std::vector<int>` | Индекс(ы) слота отверстия, чья руна **переносится** на следующий remnant (carryover 0.5.4); обычно 1, иногда 2 |

| Поле `RuneshapeReward` | Тип | Значение |
|---|---|---|
| `name`       | `std::string` | Имя предмета-награды |
| `count`      | `int`         | Выдаваемое количество |
| `unitChaos`  | `float`       | Цена за единицу в Chaos (из сервиса Prices) |
| `totalChaos` | `float`       | `unitChaos × count` |
| `priced`     | `bool`        | Для этой награды найдена цена |
| `propagatingRunes`   | `std::string` | Руна(ы) в пропагируемом слоте(ах) этого рецепта — то, что переносится при выполнении рецепта; напр. `"Power"` или `"Cold, Time"`; пусто, если рецепт не покрывает слот |
| `propagatingCount`   | `int`         | Число пропагируемых рун для этой награды |
| `propagatingHasRare` | `bool`        | Хотя бы одна пропагируемая руна — rare («фиолетовая»/ценная) |

Цены наград берутся из той же базы `ctx()->Prices`, поэтому награда без цены (`priced == false`) обычно означает, что цены ещё не загрузились или предмета нет в источнике цен.

**Пропагация рун (0.5.4).** Каждый remnant случайно выбирает один *слот* руны, чья руна **переносится** на следующий remnant (в игре — золотая подсветка с короной в списке Runeshape Combinations). `Runeshape::propagatingSlots` — это сырой список слотов; поскольку это *позиция* слота, переносимая руна различается по рецептам, поэтому `RuneshapeReward::propagatingRunes` вычисляет её на каждую награду. На этом построены жёлтая точка слота и метка на награду в NinjaPricer.

---

## 16. Данные панели атласа

`ctx()->Atlas` предоставляет живую панель **атласа эндгейма** — узлы карт, их смежность по якорям, текущий выбор Rite и сырые веса пригодности — читаемые на стороне хоста через смещения атласа из GameLibrary. Именно это питает встроенный оверлей атласа и эталонный плагин **ForetoldRewards**. Всё отталкивается от `GetPanel()`: `0` означает, что UI атласа не построен (не в игре / панель закрыта).

```cpp
if (!ctx()->Atlas.GetPanel()) return;                     // atlas UI absent
for (const PluginSDK::AtlasNode& n : ctx()->Atlas.Nodes()) {
    // n.gridX / n.gridY are stable per map; n.marker / n.mapState carry UI state.
    std::string name = ctx()->Atlas.GetNodeName(n.uiAddress);  // resolve lazily
}
uint32_t seed = ctx()->Atlas.GetLineSeed();               // 0 = no Rite line
```

| Метод | Возвращает | Назначение |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Адрес панели атласа; `0` = панель отсутствует |
| `Nodes(detail)` | `std::vector<AtlasNode>` | Все узлы атласа (`gridX/Y`, `uiAddress`, `marker`, `flags`, `biome`, `mapState`); `detail` по умолчанию пропускает имена — разрешайте через `GetNodeName()` |
| `Connections()` | `std::vector<AtlasConnection>` | Смежность по якорям (`x/y` + до 5 `neighbors`); зависит от вьюпорта |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `which=0` — открытые карты линии Rite, `which=1` — выбранные якоря (в порядке выбора) |
| `GetLineSeed()` | `uint32_t` | Сид выбора наград Rite; `0` = нет линии Rite / панель отсутствует |
| `Weights()` | `std::vector<AtlasWeight>` | Сырые строки весов пригодности (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | Отображаемое имя узла по его `uiAddress` (`""`, если не разрешилось) |

Передаваемый по значению `AtlasServiceAbi` заморожен (после него был добавлен другой член HostAbi), поэтому любое будущее чтение атласа должно появляться как новая хвостовая функция HostAbi — и никогда как новый член `AtlasServiceAbi`.

---

## 17. Данные испытания Sekhema

`ctx()->Sekhema` предоставляет данные карты этажей **Trial of the Sekhemas** — статический граф комнат, выборы текущего забега и строки content-FK каждой комнаты — плюс чтения флагов StateMachine, нужные комнатам испытания. Графовые вызовы принимают UI-адрес панели испытания явно: начните с `GetPanel()` (хост сам находит панель, где бы игра её ни держала среди своих окон) или выполните собственный BFS по дереву UI с дешёвым предфильтром `ProbeFloor()`. Именно это питает эталонный плагин **SekhemaHelper**.

```cpp
uintptr_t panel = ctx()->Sekhema.GetPanel();
if (!panel) return;                                       // not on a trial floor
PluginSDK::SekhemaFloor floor = ctx()->Sekhema.GetFloor(panel);
for (const PluginSDK::SekhemaRoom& r : ctx()->Sekhema.Rooms(panel)) {
    bool chosen = r.layer < (int)floor.choices.size() && floor.choices[r.layer] == r.index;
    // r.connections lists the room indices in the NEXT layer
}
```

| Метод | Возвращает | Назначение |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Панель испытания, разрешённая хостом; `0` = отсутствует / режим контроллера / не в игре |
| `ProbeFloor(uiAddress)` | `int` | Число слоёв FloorData по адресу `uiAddress`, `0` = не этаж испытания (дешёвый предфильтр для BFS) |
| `GetFloor(panel)` | `SekhemaFloor` | Заголовок этажа: `layerCount`, `roomCounts`, `choices` (выбранный индекс по слою, `0xFF`=нет), `counter` |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | Статический граф комнат в порядке `(layer, index)`; у каждой есть `connections` в следующий слой |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | Строки content-FK по комнатам, разрешённые в `rowId` / `rowName` (диспетчеризуйте по `tablePath`) |
| `GetRoomUsedFlag(sm)` | `int` | Флаг StateMachine «использована/закрыта»: `1`=использована, `0`=активна, `-1`=не читается |
| `GetStateMachineValue(sm, i, out)` | `bool` | Одно значение shared-state (8 байт на запись `define_shared_state`, в порядке объявления) |
| `GetUiStringId(uiAddress)` | `std::string` | Отображаемый текст элемента, то же поле, что у `Ui.GetText`, обрезанный до 255 байт; числа HUD испытания — такие тексты |

---

## 18. Сохранение настроек

Соглашение: `<plugin directory>/config/settings.json`. `Directory()` возвращает абсолютный UTF-8 путь к папке вашего плагина; для файловых операций используйте `DirectoryPath()` (UTF-8-safe `std::filesystem::path` — см. §3).

Для тривиальных настроек подойдёт самописный JSON-писатель — это сохраняет DLL самодостаточным. Рабочий пример смотрите в `Plugins/Radar/src/RadarSettings.h`. Скелет:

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

// В вашем плагине — передавайте DirectoryPath() (UTF-8-safe fs::path), НЕ Directory():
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

Для структурированных данных (вложенные объекты, массивы) подключите к папке плагина настоящую JSON-библиотеку. Хост не навязывает выбор.

`SaveSettings` вызывается периодически (~60 с) и при выключении; вызывать его самостоятельно не нужно.

---

## 19. Логирование

```cpp
ctx()->Log.Debug("verbose detail");
ctx()->Log.Info ("normal status");
ctx()->Log.Warn ("something unexpected");
ctx()->Log.Error("operation failed");
ctx()->Log.Log  ("custom-level", "message");
```

Все четыре уровня направляются в центральный логгер хоста. Сообщения появляются на вкладке Logs хоста и в файле лога на диске. Форматируйте строку самостоятельно перед вызовом — хост не принимает printf-стиль с varargs.

Внутри удобные методы эмитируют строки `"Debug"`, `"Info"`, `"Warning"` и `"Error"` (`Warn` отображается в `"Warning"`). Мост хоста делает сравнение без учёта регистра, поэтому плагин, вызывающий `Log("warn", "msg")`, по-прежнему попадёт куда нужно — но удобные методы читаются яснее.

---

## 20. Память (для опытных пользователей)

Примитивы прямой работы с памятью. **Везде, где возможно, отдавайте предпочтение высокоуровневым сервисам** — они знают смещения, переживают изменения ABI и безопасны относительно SEH. Прямые чтения памяти уместны только тогда, когда для нужной задачи нет более высокоуровневого вызова.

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

Если вы часто тянетесь к этим вызовам, задайтесь вопросом: не место ли нужным данным в более высокоуровневых сервисах.

---

## 21. Мост / безопасность SEH

Каждый кросс-DLL-вызов между хостом и плагином выполняется внутри блока `__try / __except` на стороне хоста. Криво ведущий себя плагин, который разыменовывает устаревший указатель, делит на ноль или иным образом падает внутри SDK-вызова, получает запись в лог об ошибке — процесс хоста при этом **не** падает, игра продолжает работать, и пользователь может продолжать пользоваться остальными плагинами.

Это не значит, что плагины можно писать небрежно. SEH ловит симптом, а не причину. Если ваш плагин падает каждый кадр, пользователь видит поток лог-ошибок, а ваши данные фактически недоступны. Обрабатывайте null-возвраты от SDK-вызовов, проверяйте флаги `Valid` у данных компонентов и не разыменовывайте адреса `uintptr_t` напрямую — пропускайте их через вызовы `ComponentsService` / `Ui` / `Memory`, которые уже корректно оборачивают RPM.

С глючным плагином хост справится. С зависшим DLL плагина — нет: `DrawSettings` длиной 100 мс блокирует весь UI-поток. Держите работу за кадр дешёвой.

---

## 22. Типичные подводные камни

Короткий список того, на что натыкаются авторы плагинов при первой интеграции. Большая часть пунктов уже задокументирована выше — здесь они собраны как чек-лист.

1. **`OnAreaChange` срабатывает до того, как переразобрана сетка проходимости.** Не обновляйте `WalkableGridHandle` из события — опрашивайте каждый кадр в `DrawUI` и подменяйте, когда меняется `Data()`. (§11)
2. **`Entity::Zone` для локального игрока всегда `None`.** Это классификация по расстоянию от игрока, а игрок по определению на нулевом расстоянии. Не показывайте это в панелях с информацией об игроке.
3. **`Components.ReadMods()` возвращает только сводные флаги — без списков модификаторов.** Для списков по категориям вызывайте `Inventory.ReadItemMods(entityAddr)`. (§8)
4. **У предметов, лежащих на земле, может отсутствовать `EntitySubtype`.** Если фильтруете предметы в мире, предпочитайте `EntityType == Item || EntityType == Chest` более узкой проверке по подтипу.
5. **`Directory()` возвращает абсолютный путь.** Не приклеивайте к нему путь EXE сами — получите `EXEDIR\EXEDIR\Plugins\X`, и запись конфига окажется вне папки плагина.
6. **`ctx()` возвращает `const Context*`.** Мутирующие методы вроде `EventsService::Subscribe` требуют `const_cast`. Это сделано намеренно — сервисы, которые не мутируют, нельзя случайно изменить.
7. **`ImGui::SetCurrentContext` ставится для каждого DLL отдельно.** Вызывайте его в каждой точке входа, где идёт отрисовка (`OnEnable`, `DrawUI`, `DrawSettings`), потому что у DLL плагина по умолчанию своё состояние ImGui. Начиная с POEFixer 366 хост также привязывает контекст за вас прямо перед каждым `DrawUI` и `DrawSettings` (экспорт `PluginSDK_BindImGui`, который генерирует `POEFIXER_PLUGIN_INFO`; пересоберите плагин с актуальным SDK, чтобы он появился). При включённой опции **Меню в отдельном окне** `DrawUI` (внутриигровой оверлей) и `DrawSettings` (окно меню) работают в **двух разных ImGui-контекстах**, каждый по одному разу за кадр хоста: никогда не сравнивайте значения `ImGui::GetFrameCount()` / `GetTime()` и не храните `ImGuiID` / указатели на окна между ними, а `io.DisplaySize` внутри `DrawSettings` никогда не используйте как размер игры — берите `ctx()->Game.GetScreenSize()`. Плагин, собранный до 366, никогда не привязывается заново: при включённой опции **Меню в отдельном окне** его `DrawUI` не вызывается, пока работает внутриигровой оверлей (об этом сказано на его вкладке), поэтому пересоберите его с актуальным SDK.
8. **Удобные хелперы перечитывают компонент при каждом вызове.** `GetHealthPercent(addr)` внутри делает свежий `ReadLife(addr)`. Если структура `Life` у вас уже есть из предыдущего вызова, обращайтесь к её полям напрямую.

---

## 23. Краткий справочник по сервисам

Однострочное описание каждого публичного метода каждого сервиса. Полные сигнатуры типов и заметки по использованию ищите в разделах выше.

### GameService
| Метод | Возвращает | Назначение |
|---|---|---|
| `GetSnapshot()` | `Snapshot` | Полный обзор кадра, включая `Entities` |
| `GetSnapshot(entityType)` | `Snapshot` | Фильтрует `Entities` по `EntityType` до преобразования; остальные поля снимка заполняются как обычно |
| `GetState()` | `GameState` | Перечисление: `InGame`, `Login`, `Loading`, … |
| `IsAttached()` | `bool` | Подключение к процессу игры |
| `IsInGame()` | `bool` | State == InGame |
| `IsForeground()` | `bool` | В фокусе окно игры или оверлея POEFixer |
| `IsMenuVisible()` | `bool` | Показано собственное меню POEFixer |
| `IsOverlayMode()` | `bool` | Хост в режиме оверлея (click-through) |
| `GetProcessId()` | `DWORD` | PID игры |
| `GetGameWindow()` | `HWND` | Хендл окна игры |
| `GetScreenSize()` | `ScreenSize` | `{Width, Height}` в float |
| `GetGold()` | `int` | Счётчик золота персонажа (`0`, когда не в игре) |
| `GetAreaId()` | `std::string` | Сырой id WorldArea текущей зоны (несёт номер этажа Sekhemas) |
| `GetHiveblood(out)` | `bool` | Ресурс Genesis-дерева (Hiveblood) → `out`; `false` на старых хостах / не в игре |
| `GetAreaMods()` | `std::vector<AreaMod>` | Строки панели информации об области текущей карты, `{statRowIndex, value, text, statId}`; сопоставляйте по `statId` (Id из Stats.dat, пустой на старых хостах); см. §6 |
| `IsHostAutomationActive()` / `HasHostAutomationFlag()` | `bool` | Удерживается блокировка автоматизации хоста: придержите собственный ввод (desktop 365+); см. §6 |
| `EnumerateStashObjects()` / `HasStashObjects()` | `std::optional<std::vector<StashObject>>` | Объекты тайника и тайника гильдии в области, сначала ранг 2; нужен `EntityScan::StashObjects`; см. §6 |
| `EnumerateStashTabs(domain)` / `HasStashTabs()` | `StashTabList` | Вкладки открытой панели своего / гильдейского тайника: имена, прямоугольники, выбранная вкладка; см. §6 |

### EntitiesService
| Метод | Возвращает | Назначение |
|---|---|---|
| `Enumerate(cb)` | — | Обход всех ближайших сущностей (верните `false`, чтобы остановиться) |
| `GetPlayer()` | `Entity` | Сущность локального игрока |
| `FindById(id)` | `std::optional<Entity>` | Поиск по id сущности |
| `GetWorldItemInner(addr)` | `std::optional<Entity>` | Внутренняя сущность предмета для контейнера WorldItem (предметы на земле) |
| `Watch(id)` | — | Пометить id сущности для `IsWatched`; ничего не закрепляет (§7) |
| `Unwatch(id)` | — | Снять пометку |
| `IsWatched(id)` | `bool` | Хост видел помеченную сущность активной; остаётся `true` и после её ухода |
| `GetWatchedComponents(id)` | `std::optional<ComponentAddresses>` | Адреса компонентов любой сущности из текущего списка, с watch или без; `nullopt`, если её там нет |

### ComponentsService
| Метод | Возвращает | Назначение |
|---|---|---|
| `ReadLife / ReadRender / ReadPositioned / ReadTargetable / ReadChest / ReadShrine / ReadStack / ReadCharges / ReadPlayer / ReadAnimated / ReadTransitionable / ReadTriggerableBlockage / ReadMinimapIcon / ReadStateMachine / ReadBase / ReadMods / ReadStats / ReadBuffs / ReadActor / ReadNpc / ReadDiesAfterTime` | Структура компонента | 21 ридер — по одному на каждый тип компонента |
| `EnumerateBuffs(addr)` | `std::vector<Buff>` | Активные баффы на сущности |
| `EnumerateActiveSkills(addr)` | `std::vector<ActiveSkill>` | Скиллы из компонента `Actor` (см. §7 — таблица полей ActiveSkill) |
| `EnumerateSkillStats(skillDetailsAddr)` | `std::vector<SkillStatEntry>` | Вычисленные наборы статов ОДНОГО скилла (`{SetIndex, StatId, Value}`, `StatId` = строка Stats.dat + 1) — набор 0 — это текущий контекст, включая DPS панели скиллов (691, ×100); см. §7 |
| `EnumerateStats(addr)` | `std::vector<StatEntry>` | Статы от предметов и баффов |
| `EnumerateItemMods(addr)` | `std::vector<Mod>` | Модификаторы, доступные из компонента `Mods` |
| `EnumerateMonsterMods(ompAddr)` | `std::vector<MonsterMod>` | Модификаторы монстра из компонента `ObjectMagicProperties` (`Components.OMP`) — `Id` / `Name` / `Metadata` + `Hash16` / `Hash32`; определяйте при появлении, до любого баффа |
| `ReadGroundEffect(entityAddr)` | `GroundEffect` | Тип и радиус наземного эффекта из сущности `VisibleServerGroundEffect` — передайте адрес СУЩНОСТИ; сопоставляйте по `TypeId` (`ShockedGround`/`IgnitedGround`/…). Различает эффекты, разделяющие один путь сущности |
| `GetHealthPercent / GetEsPercent / GetManaPercent` | `float` | Удобные процентные хелперы |
| `IsAlive(addr)` | `bool` | Health > 0 |
| `GetItemRarity(addr)` | `int` | Редкость из компонента `Mods` |
| `IsItemIdentified(addr)` | `bool` | Флаг идентификации |
| `GetStackCount(addr)` | `int` | Текущий размер стека |
| `IsChestOpened(addr)` | `bool` | Флаг открытия сундука |
| `GetPlayerName(addr)` | `std::string` | Имя игрока из компонента `Player` |
| `GetWorldPosition(renderAddr, x, y, z)` | `bool` | Удобный аксессор мировых координат |

### InventoryService
| Метод | Возвращает | Назначение |
|---|---|---|
| `Scan(inventoryId)` | — | Запустить пересканирование на стороне хоста (`-1` = все) |
| `Get(inventoryId)` | `Inventory` | Один инвентарь с уже заполненными `Items` |
| `GetItems(inventoryId)` | `std::vector<InventoryItem>` | Только предметы |
| `GetAll()` | `std::vector<Inventory>` | Все просканированные инвентари |
| `GetName(inventoryId)` | `const char*` | Имя инвентаря (`"MainInventory1"`, `"Cursor1"`, …); `"Inventory_<id>"` для id без собственного имени, например вкладки тайника |
| `ReadItemRarity(addr)` | `int` | Редкость по сущности (авторазрешение контейнеров WorldItem) |
| `ReadItemStackCount(addr)` | `int` | Размер стека по сущности (авторазрешение контейнеров WorldItem) |
| `ReadItemBaseTypeName(addr)` | `std::string` | Базовый тип (локализованный UTF-8), авторазрешение контейнеров WorldItem |
| `ReadItemUniqueName(addr)` | `std::string` | Имя уникального предмета, на английском при любом языке игры (также случайное имя опознанного редкого), авторазрешение контейнеров WorldItem |
| `ReadItemPath(addr)` | `std::string` | Путь `Metadata/Items/...`, авторазрешение контейнеров WorldItem |
| `ReadItemMods(addr)` | `ItemMods` | Сводные флаги + 5 векторов модификаторов по категориям, авторазрешение контейнеров WorldItem |
| `FormatStat(statKey, v0, v1)` | `std::string` | Текст стата в стиле игры для ключа + значения(й) через форматтер `.csd` хоста; пустой до загрузки описаний |
| `FormatStatLocalized(statKey, v0, v1, language)` | `std::string` | Тот же текст на языке игры (`"Korean"`, `"ru"`, ...), UTF-8; необязательный 5-й аргумент `bool* pending` выставляется, пока этот язык загружается (запросите позже); пустой для неизвестного языка или на хосте до 347 |
| `ReadItemBaseStats(addr)` | `ItemBaseStats` | Базовые защитные значения (вычисленный Energy Shield; базовые Ward/Armour/Evasion); `Valid` false без компонента Armour; авторазрешение контейнеров WorldItem |
| `ReadItemAggregatedStats(addr)` | `std::vector<std::pair<int,int>>` | Агрегированные `{statId, value}` (Item Rarity вейстоуна 8103 / Pack Size 8104 / Monster Rarity 8105 / Monster Effectiveness 8106 / Waystone Drop Chance 8107); авторазрешение контейнеров WorldItem |
| `ScanMerchantTabs()` | — | Держать каждую загруженную вкладку торговца (`10100+`) опубликованной: `Scan(PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST)`, затем `Scan(-1)`; каждые 250–1000 мс, пока вы их показываете (desktop 395+, §8) |
| `HasItemListing()` / `ReadItemListing(addr)` | `bool` / `ItemListing` | Лот предмета: его заметка, цена в ней (вид, сумма, код валюты) и состояние блокировки; `Status` 1 / -1 / -2 (desktop 395+, §8) |
| `HasGrantedSkills()` / `ReadItemGrantedSkills(addr)` | `bool` / `GrantedSkillList` | Навыки, которые даёт предмет: путь, имя на языке игры и уровень каждого камня; `Status` = их число, -1 или -2 (desktop 395+, §8) |
| `HasUnveilOptions()` / `ReadUnveilOptions()` | `bool` / `UnveilOptionList` | Предложения The Well of Souls на экране: Id, HASH32 и уровень Mods.dat каждого предложения, выпавшие значения, тир для предмета в ячейке и сам этот предмет; `Status` = их число (0 = на экране нет ни одного), -1 или -2 (desktop 396+, §8) |

### UiService
| Метод | Возвращает | Назначение |
|---|---|---|
| `Read(addr)` | `UiElement` | Поля элемента (rect, флаги, количество потомков) |
| `GetChildren(addr)` | `std::vector<uintptr_t>` | Адреса потомков |
| `GetChildAt(addr, index)` | `uintptr_t` | Один потомок по индексу |
| `FollowPath(root, indices, count)` | `uintptr_t` | Пройти по известному пути индексов |
| `IsVisible(addr)` | `bool` | Собственный флаг видимости элемента, без учёта предков (§9) |
| `GetStringId(addr)` | `std::string` | Отображаемый текст элемента, локализованный UTF-8 (то же поле, что и `GetText`) |
| `GetText(addr)` | `std::string` | Отображаемый текст элемента, локализованный UTF-8 |
| `ComputeScreenRect(addr, x, y, w, h)` | `bool` | Итоговый прямоугольник в экранных координатах |
| `GetGameUiRoot()` | `uintptr_t` | Корень игрового UI |
| `GetUiRoot()` | `uintptr_t` | Самый верхний UI-корень |
| `GetCullValue()` | `int` | Порог отсечения UI у хоста |
| `FindPanelByStringId(parent, stringId)` | `uintptr_t` | Первый прямой потомок `parent`, чей отображаемый текст равен `stringId` |
| `GetControlName(addr)` / `HasControlNames()` | `std::string` | Имя элемента управления, не зависящее от языка, `""`, если его нет (desktop 365+); см. §9 |
| `FindElements(root, text, match, maxDepth, visibleOnly, maxResults)` / `HasFindElements()` | `std::vector<uintptr_t>` | Ограниченный поиск в ширину по имени элемента управления, префиксу или локализованному тексту; см. §9 |

### RenderService
| Метод | Возвращает | Назначение |
|---|---|---|
| `WorldToScreen(wx, wy, wz, sx, sy)` | `bool` | Перспективная проекция |
| `GridToLargeMap(gx, gy, worldZ, sx, sy)` | `bool` | Проекция на оверлей большой карты |
| `GridToMiniMap(gx, gy, worldZ, sx, sy)` | `bool` | Проекция на миникарту |
| `GetLargeMapTransform()` | `MapTransform` | Предвычисленная трансформация для пакетной математики |
| `GetMiniMapTransform()` | `MapTransform` | То же для миникарты |

### TerrainService
| Метод | Возвращает | Назначение |
|---|---|---|
| `GetWalkableGrid()` | `WalkableGridHandle` | RAII-хендл к битмапу проходимости (4 бита на тайл) |
| `GetHeightGrid()` | `HeightGridHandle` | RAII-хендл к высотам рельефа по тайлам |
| `IsWalkable(gx, gy)` | `bool` | Одна клетка упакованной сетки проходимости; хосты без `GetAreaRooms` читают не тот байт (там декодируйте `GetWalkableGrid()`) |
| `GetTerrainHeight(gx, gy)` | `float` | Мировая Z-координата |
| `GetWorldToGridConvertor()` | `float` | Коэффициент перевода мир → сетка |
| `EnumerateTgtLocations(cb)` | — | Обход всех TGT-инстансов в текущей области |
| `GetAreaRooms()` | `AreaRooms` | Сгенерированные комнаты области в том виде, в каком их сопоставляет Радар: путь `.arm`, границы в тайлах, центр на сетке; `{Supported, Ready, Revision, Rooms}`; см. §11 |
| `GetAreaRoomsRevision(&ready)` | `uint64_t` | Ревизия текущего списка комнат, `0` пока он не готов; ненулевое значение никогда не повторяется для другого списка; дешёвая проверка перед `GetAreaRooms()` |
| `AreaRoom::Matches(pattern)` | `bool` | Правило `RoomPattern` Радара: имя целиком, регистр ASCII не учитывается, только `*` |

### MemoryService
| Метод | Возвращает | Назначение |
|---|---|---|
| `Read(addr, buf, size)` | `bool` | Сырой RPM |
| `ReadString(addr)` | `std::string` | Узкая строка с нулевым терминатором |
| `ReadWString(addr)` | `std::wstring` | Широкая строка с нулевым терминатором |
| `ReadStdWString(addr)` | `std::wstring` | Чтение игрового контейнера `std::wstring` (учитывает SSO) |
| `ReadStdVector(addr, elemSize, maxElems)` | `std::vector<uint8_t>` | Сырые байты; интерпретируйте в нужный тип |
| `GetBaseAddress()` | `uintptr_t` | Базовый адрес модуля игры |
| `GetModuleSize()` | `uintptr_t` | Размер модуля игры |
| `GetPatternAddress(name)` | `uintptr_t` | Поиск по именованному паттерну |

### LogService
| Метод | Назначение |
|---|---|
| `Debug / Info / Warn / Error(msg)` | Эмит на соответствующем уровне |
| `Log(level, msg)` | Строка уровня по выбору |

### EventsService
| Метод | Возвращает | Назначение |
|---|---|---|
| `Subscribe(kind, cb)` | `Token` | Универсальная диспетчеризация |
| `OnAreaChange / OnFrame / OnGameAttached / OnGameDetached(cb)` | `Token` | Однострочные хелперы подписки |
| `Unsubscribe(token)` | — | Завершить одну подписку; выключение плагина её только заглушает, выгрузка завершает (§12) |

### OverlayService
| Метод | Возвращает | Назначение |
|---|---|---|
| `SetIncludeSleepingEntities(enable)` | — | Запросить включение entity со state `EntityState::Useless` в `EntitiesService.Enumerate` |
| `SetWantsOverlayInput(enable)` | — | Попросить overlay ловить клики мыши вместо click-through |
| `SetEntityScanFlags(flags)` / `HasEntityScanFlags()` | — | Расширить скан entity хоста (`EntityScan::IncludeSleeping`, `EntityScan::StashObjects`); desktop 365+ |
| `HasInfoWindows()`; `PluginSDK::InfoWindow` (`PluginInfoWindow.h`) | — | Информационное окно с меню-шестерёнкой хоста (закрепить, вынести из игры, сбросить положение, закрыть) и положениями, которые запоминает хост; desktop 366+ |

Все идемпотентны, per-plugin, OR-агрегируются с хостом + другими плагинами, авто-чистка при Disable/Unload. См. секцию 13 для полного паттерна (включая caveat про background-draw-list для map-picker плагинов).

### FlasksService
| Метод | Возвращает | Назначение |
|---|---|---|
| `GetFlask(slot)` | `std::optional<Flask>` | Фляга жизни/маны по слоту пояса (0=жизнь, 1=мана); `nullopt` вне диапазона или вне игры |
| `GetCharm(slot)` | `std::optional<Charm>` | Талисман по слоту пояса (0..2); `nullopt` вне диапазона или вне игры |
| `AllFlasks()` | `std::vector<Flask>` | Все слоты фляг, включая пустые (`FlaskSlotCount()` элементов) |
| `AllCharms()` | `std::vector<Charm>` | Все слоты талисманов, включая пустые (`CharmSlotCount()` элементов) |
| `FlaskSlotCount()` | `int32_t` | Количество слотов фляг (2 в POE2) |
| `CharmSlotCount()` | `int32_t` | Количество слотов талисманов (3 в POE2) |

Таблицы полей `Flask` / `Charm` и ограничение `PerUseEffective` см. в разделе 8 («Фляги и талисманы»).

### PricesService
| Метод | Возвращает | Назначение |
|---|---|---|
| `LookupPrice(name)` | `PriceResult` | Нечёткий поиск цены на стороне хоста по имени (`found`, `chaos`, `divine`, `exalt`, `category`) |
| `LookupPriceByItem(item, &englishName)` | `PriceResult` | Цена по идентичности предмета (редкость, имя уника, базовый путь), одинаковая на любом языке игры; `englishName` (необязательный) получает английское имя, по которому искалась цена; `found == false` и `""` на хосте до 371; см. §14 |
| `CanLookupByItem()` | `bool` | Хост оценивает предметы по идентичности (desktop 371+) |
| `GetRates()` | `PriceRates` | Курсы Divine / Exalted → Chaos |
| `GetStatus()` | `PriceStatus` | Признак `loaded` + счётчики состояния категорий (`catsOk` / `catsPending` / `catsFailed`) |
| `GetRevision()` | `uint64_t` | Версия данных цен, выбора и пользовательских цен. При изменении ненулевого значения сбрасывайте кэш цен и нарисованных ценников, даже если курсы не изменились. Возвращает `0`, если старый хост не предоставляет необязательный callback. |

### RuneshapeService
| Метод | Возвращает | Назначение |
|---|---|---|
| `Runeshapes()` | `std::vector<Runeshape>` | Все найденные устройства Expedition2Encounter (id, цвет, якорь, `bestIndex`) |
| `Rewards(entityId)` | `std::vector<RuneshapeReward>` | Слоты наград по устройству, цена каждой — через сервис Prices |

### AtlasService
| Метод | Возвращает | Назначение |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Адрес панели атласа; `0` = отсутствует |
| `Nodes(detail)` | `std::vector<AtlasNode>` | Все узлы атласа (координаты сетки, `marker`, `mapState`) |
| `Connections()` | `std::vector<AtlasConnection>` | Смежность по якорям (зависит от вьюпорта) |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `0` = открытые карты линии Rite, `1` = выбранные якоря |
| `GetLineSeed()` | `uint32_t` | Сид выбора наград Rite (`0` = нет) |
| `Weights()` | `std::vector<AtlasWeight>` | Сырые строки весов пригодности (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | Отображаемое имя узла (`""`, если не разрешилось) |

### SekhemaService
| Метод | Возвращает | Назначение |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Панель испытания, разрешённая хостом; `0` = отсутствует |
| `ProbeFloor(uiAddress)` | `int` | Число слоёв FloorData (`0` = не этаж испытания); дешёвый предфильтр |
| `GetFloor(panel)` | `SekhemaFloor` | Заголовок этажа (`layerCount`, `roomCounts`, `choices`, `counter`) |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | Статический граф комнат в порядке `(layer, index)` |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | Строки content-FK по комнатам (`rowId` / `rowName`) |
| `GetRoomUsedFlag(sm)` | `int` | `1`=использована, `0`=активна, `-1`=не читается |
| `GetStateMachineValue(sm, i, out)` | `bool` | Одно значение shared-state (в порядке объявления) |
| `GetUiStringId(uiAddress)` | `std::string` | Отображаемый текст элемента, как `Ui.GetText`, обрезанный до 255 байт |

### GamepadService
| Метод | Возвращает | Назначение |
|---|---|---|
| `IsSupported()` | `bool` | Хост поддерживает вывод на контроллер для плагинов (desktop 366+) |
| `RequestOutput(enable)` | `bool` | Запросить или отозвать вывод на контроллер (отзыв отпускает то, что удерживает этот плагин); `false` на более старом хосте, для плагина, который не включён, или когда ни один из 16 слотов вывода не свободен |
| `Pulse(button, holdMs = 100, holdLeftTrigger = false)` | `GamepadPulseResult` | Нажать кнопку на 100–9950 мс: `Admitted`, `Refused`, `NotRequested`, `HostAutomation`, `NotEnabled`, `BadArgument`, `Unsupported` |
| `Cancel()` | — | Отпустить все кнопки, которые ещё удерживают нажатия этого плагина (никогда чужие) |
| `GetState()` | `GamepadState` | `Status`, `Port`, `ControllerUi`, `Requested`, `Ready()` |

Запрос отдельный для каждого плагина и снимается при Disable/Unload. Правила см. в разделе 13 («Вывод на контроллер»).

### LanguageService
| Метод | Возвращает | Назначение |
|---|---|---|
| `IsSupported()` | `bool` | Хост сообщает язык программы и язык игры, тексты кита и поколения игровых данных (desktop 371+) |
| `UiLanguage(&revision)` | `std::string` | Язык программы как код программы (`en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW`); `revision` (необязательный) меняется каждый раз, когда хост загружает язык; `"en"` и `0` на старом хосте |
| `GameLanguage()` | `GameLanguageInfo` | Язык клиента игры: `gameCode` (`en`, `ru`, `pt-BR`, `zh-TW`, `ko-KR`, ...), `csdName` (`English`, `Russian`, ...: аргумент языка у `FormatStatLocalized`), `revision` (меняется только при смене языка), `known` (`false` и английский на старом хосте) |
| `GameString(id, gameCode = nullptr)` | `std::string` | Собственный текст интерфейса игры (ClientStrings) для `id` на языке игры (`nullptr` — текущий); `""`, если текст неизвестен, или на старом хосте |
| `GameDataRevision(group)` | `uint64_t` | Поколение установленной группы игровых данных (`PSDK_GAMEDATA_GROUP_RADAR_ICONS`, `PSDK_GAMEDATA_GROUP_DAT_SCHEMA`): когда оно меняется, перестройте то, что из неё получили; `0` — данных ещё нет, группа неизвестна или хост старый |
| `HostText(key)` | `std::string` | Текст хоста для ключа `plugin_kit_*` на языке программы (подписи, которые `PluginUi.h` рисует сам); `""` для любого другого ключа или на старом хосте |

Собственные тексты вашего плагина проходят через `PluginSDK::I18n::Tr` / `TrF` / `TrId` / `Language()` / `Revision()` (`PluginI18n.h`). См. раздел 5 («Язык программы и язык игры», «Локализация»).

---

## 24. Версионирование

`PluginAbi.h` определяет:

```cpp
constexpr int PLUGIN_SDK_VERSION = 6;
```

До `CreatePlugin` хост сравнивает `sdk_version` из вашего информационного блока (`PluginSDK_GetInfo`, §26) с собственным `PLUGIN_SDK_VERSION`; при несовпадении плагин отклоняется. `GetSDKVersion()` — вспомогательный метод базового класса, хост его не вызывает.

Версия SDK — это не версия вашего плагина. Собственная версия плагина `X.Y.Z` задаётся в `POEFIXER_PLUGIN_INFO` и управляет обновлениями (§26, §28); `PluginSDK_GetInfo` также сообщает версии SDK и ImGui, с которыми собрана DLL, и хост проверяет обе до `CreatePlugin`.

SDK проверяет `HostAbi::version` и размер обязательного префикса `HostAbi::size_bytes` внутри `PluginSDK_AttachHost` (определён инлайн в `PluginSDK.h` при заданном `PLUGIN_EXPORTS`). Доступ к необязательным callback в конце структуры, например версии цен, отдельно проверяется по размеру таблицы. Если версия или обязательный префикс несовместимы, `ctx()` нерабочий. Аксессор `HostCompatible()` базового класса вернёт false, и плагин должен отказаться от работы:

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

## 25. Примеры плагинов

Четыре плагина спроектированы так, чтобы их читали как документацию:

- **[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)** — широкоохватная демонстрация. Один плагин, который касается почти каждого сервиса; организован как по одному `examples/*.h` на область SDK (Buffs, Entities, Inventory, Flasks, Memory, UI Explorer, Component Reader, Render, Terrain, Events, Log, Skills и Prices) плюс баннер с итоговым покрытием. Читайте его, когда хотите увидеть, как сервис *используется* в контексте — например, вкладка **Prices** — это канонический пример получения цен (§14).

- **[`Plugins/Radar/`](https://github.com/POEFixer/Radar)** — сфокусированный пример из реальной жизни. ~200 строк. Радар-оверлей, построенный целиком на публичном SDK — без смещений и без сырых чтений памяти. Рисует карту проходимости плюс точки по сущностям через `Render.GridToLargeMap`. Читайте его, когда хотите увидеть *минимальный* объём кода для конкретного результата.

- **[`Plugins/FarmCounter/`](https://github.com/POEFixer/FarmCounter)** — трекер фарма. Забеги по картам, стоимость добычи через `ctx()->Prices`, модификаторы зоны через `ctx()->Game.GetAreaMods`, снимки инвентаря, встроенная история на SQLite и оверлей. Показывает, как уместить персистентность и оверлей в одном DLL.

- **[`Plugins/NinjaPricer/`](https://github.com/POEFixer/NinjaPricer)** — оверлей цен предметов. Расценивает предметы в инвентаре и на земле через общий сервис цен хоста (`ctx()->Prices`, §14) — без собственного сетевого кода — плюс окно наград по каждому Runeshape (`ctx()->Runeshape`, §15). Показывает итерацию по инвентарю и расценку в реальном процессе на основе сервисов данных хоста.

Каждый официальный плагин — публичный репозиторий на [github.com/POEFixer](https://github.com/POEFixer); актуальный список — в каталоге плагинов ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)).

---

## 26. Информация о плагине и версии (обязательно)

Каждый плагин один раз описывает себя макросом `POEFIXER_PLUGIN_INFO`. Макрос генерирует экспортируемую функцию `PluginSDK_GetInfo`, которую POEFixer вызывает **до** `CreatePlugin`. DLL без неё не загружается.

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

Пишите его ровно один раз на плагин, в глобальной области одного `.cpp`, после подключения `PluginSDK.h` и `imgui.h`. Только строковые литералы, по одному аргументу на строку: инструменты публикации читают макрос из исходника.

| Поле | Значение |
|---|---|
| id | Имя папки = имя DLL (`Plugins/FarmCounter/FarmCounter.dll`). 1-64 символа из `A-Z a-z 0-9 _`. Если id отличается от имени папки, плагин всё равно загружается, но с предупреждением. |
| отображаемое имя | UTF-8. Показывается как заголовок вкладки плагина, в Менеджере плагинов и в каталоге плагинов. Используйте обычные слова с пробелами (`"Farm Counter"`); `GetName()` остаётся внутренним именем. |
| версия | `X.Y.Z`: X — 1-3 цифры без ведущего нуля, Y и Z — ровно по одной цифре. Без префикса и суффикса (`1.0.0`, а не `v1.0.0` или `1.0.0-beta`). |
| автор | UTF-8, показывается в Менеджере плагинов. |
| описание | Одно короткое предложение (не больше 200 байт) о том, что плагин даёт игроку. Показывается в Менеджере плагинов и в каталоге. |

**Номера версий.** Каждый релиз увеличивает последнюю цифру на единицу, а 9 переносится в старший разряд: `1.0.8` → `1.0.9` → `1.1.0`, `1.9.9` → `2.0.0`. POEFixer предлагает обновление, только если выпущенная версия выше установленной, поэтому каждому релизу нужен новый номер.

Макрос проверяет id, формат версии и длину описания при компиляции (`static_assert`), так что неверное значение останавливает сборку понятным сообщением. Плагин может прочитать свой блок, например чтобы показать версию: `PluginSDK_GetInfo()->version`.

**Что POEFixer отклоняет.** Хост читает блок до `CreatePlugin` и не загружает DLL, если:

- в DLL нет `PluginSDK_GetInfo` (она собрана для POEFixer старше 364);
- блок повреждён или его чтение падает;
- `sdk_version` отличается от `PLUGIN_SDK_VERSION` хоста;
- `imgui_version_num` отличается от `IMGUI_VERSION_NUM` хоста;
- версия или id нарушают правила выше.

Отклонённый плагин остаётся в списке с указанием причины, а его вкладка и Менеджер плагинов предлагают обновление. Проверка ImGui нужна потому, что плагин компилирует собственную копию Dear ImGui (§3), но рисует в ImGui-контекст хоста. Структуры контекста меняются между версиями ImGui, поэтому плагин, собранный с другой версией, повредил бы состояние интерфейса хоста или уронил бы оверлей.

**После `CreatePlugin`** хост отклоняет плагин, ответы которого не могут исходить от этого SDK: `CreatePlugin` не возвращает пригодный объект, `PluginSDK_AttachHost` или `GetName()` падает, либо `GetName()` возвращает что-то кроме читаемого текста не длиннее 256 байт без управляющих символов (нулевой указатель допустим: тогда используется имя папки). Так ведёт себя DLL, собранная компилятором с другим C++ ABI, чем у Visual C++ (MinGW / GCC, clang в режиме GNU), или с изменённым `PluginSDK.h`. Хост больше не обращается к такому плагину и держит его DLL загруженной до закрытия программы, поэтому его обновление начинает действовать со следующего запуска. Собирайте в Visual C++ (v143, x64) с неизменёнными заголовками SDK.

**Плагин, который завершает программу во время загрузки** (падение, которое не перехватывает ни один обработчик исключений, например повреждённая куча, или выход из программы из кода плагина во время `DllMain`, `CreatePlugin` или `OnEnable` при запуске), при следующем запуске пропускается. Пользователь видит причину на его вкладке и может загрузить его снова; новая сборка DLL снова загружается сама.

**Плагин, который роняет или замораживает работающую программу**, называется по имени и запоминается (POEFixer 415+). Если первый кадр стека при падении после кода Windows и среды выполнения C++ находится в вашей DLL (в любом потоке, включая ваши собственные: например, исключение, вышедшее из вашего обратного вызова или потока), или программа перестаёт отвечать внутри вашего покадрового обратного вызова (`Events.Subscribe` с `Frame`) или вашего `DrawUI`, при следующем запуске это засчитывается вашему плагину. В первый раз за 7 дней пользователю один раз об этом сообщают. Во второй раз за 7 дней программа запускается без вашего плагина (выбор пользователя пользоваться им сохраняется), пока пользователь не нажмёт **Включить снова** во вкладке плагина; после этого при следующих запусках его остановит только новое падение или зависание. Новая сборка вашей DLL (обновление) начинает счёт заново, а неделя без таких случаев его сбрасывает. Плагины каталога самой программы подчиняются тому же правилу. Поэтому перехватывайте все исключения в своих потоках и обратных вызовах, никогда не выпускайте их из потока или обратного вызова Windows и делайте покадровые обратные вызовы и `DrawUI` короткими.

---

## 27. UI-кит для плагинов (`PluginUi.h`)

`POEFixer/plugin_sdk/PluginUi.h` даёт настройкам плагина тот же вид, что у собственных вкладок POEFixer (Health Bars, Atlas). Он состоит из одного заголовка и зависит только от `imgui.h` и `PluginI18n.h`. Цвета берутся из текущего стиля ImGui, который хост заполняет из темы пользователя, поэтому плагин следует любой теме, не называя её. Передавайте свои тексты через `I18n::Tr` (§5, «Локализация»); немногие собственные подписи кита уже следуют языку программы.

| Помощник | Что даёт |
|---|---|
| `BeginCard(id)` / `EndCard()` | Одна карточка с рамкой на раздел, с внутренним отступом, чтобы ничего не касалось края |
| `Heading(icon, title, help)` | Заголовок раздела акцентным цветом над разделителем (`icon` может быть `nullptr`); необязательный `help` ставит `?` с подробным пояснением сразу после заголовка, в промежутке перед линией |
| `Hint(text)` | Перенесённая по ширине строка дополнительного пояснения |
| `Tip(text)`, `HelpMarker(text)` | Многострочная подсказка с переносом для последнего элемента (и для отключённого); маркер `?` у элемента с подробным пояснением (для заголовка раздела используйте `help` у `Heading`) |
| `Check(label, id, &value, tip)` | Флажок со стабильным `###id` и подсказкой |
| `LabelColumn`, `Row(label)`, `RowNoWidth(label)` | Одна измеренная колонка подписей на блок строк «подпись слева»; `Row` также задаёт разумную ширину элемента |
| `SliderIntRow`, `SliderFloatRow` | Подпись, ограниченный ползунок и подсказка одним вызовом |
| `SubtleButton`, `ButtonWidth`, `AlignRight` | Тихая второстепенная кнопка, измеренная ширина кнопки, выравнивание вправо |
| `Swatch`, `Combo`, `InputString`, `InputStringMultiline` | Образец цвета, список со стабильными id пунктов, текстовые поля для `std::string` |
| `ConfirmPopup(id, text)` | Небольшое немодальное подтверждение (открывается через `ImGui::OpenPopup(id)`) |
| `StatusPill(text, color)` | Небольшая скруглённая метка состояния («Live», «Off») |
| `HotkeyCapture(id, &vk, tip)`, `KeyName(vk)` | Кнопка назначения клавиши: нажмите её, затем клавишу или кнопку мыши (правую, среднюю, 4, 5); Esc отменяет, **Clear** снимает назначение. Хранит виртуальный код клавиши Windows |
| `Disclosure(label, id, open)` | Неброская раскрывающаяся строка внутри карточки (без `TreePop`) |
| `BeginDiagnostics(tip, id)` / `EndDiagnostics()` | Раздел диагностики плагина: отдельная карточка, единственная строка которой (значок жука, **Diagnostics**) раскрывает его. Рисуйте содержимое и вызывайте `EndDiagnostics()` только если функция вернула `true`; при `false` карточка уже закрыта |
| `IsCapturingHotkey()`, `IsWaitingForKey()` | `IsCapturingHotkey()` — истина, пока назначается клавиша и пока назначенная клавиша не отпущена: на это время приостановите свои горячие клавиши. `IsWaitingForKey()` — истина, только пока кнопка ждёт нажатия |
| `WideEnoughForTwoColumns()` | Помещаются ли ещё две колонки |
| `TextOutlined`, `Panel`, `PanelPadding`, `SnapPx` | Рисование оверлея в игре: текст с тёмной обводкой, выровненный по пикселям, и стандартная полупрозрачная панель |

Карточка настроек:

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

Правила раскладки:

1. **Карточки.** Одна карточка на раздел, между карточками `ImGui::Spacing()`. Ни текст, ни поле, ни кнопка не касаются края вкладки, окна или карточки.
2. **Колонка подписей.** Строки «подпись слева» одного блока используют одну `LabelColumn`, построенную из всех подписей блока. Никогда не задавайте позиции и ширины числами вроде `SameLine(120)` или `PushItemWidth(80)`.
3. **Подсказки.** Каждый элемент, действие которого неочевидно, получает `Tip(...)`. Подсказки переносятся (около 30 em) или делятся `\n`. Подробности уходят за `?`, а не в подпись: у раздела — в `Heading(icon, title, help)`, у элемента — в `HelpMarker` (`HelpMarker` после заголовка окажется на его линии).
4. **Зависимые элементы** приглушаются через `ImGui::BeginDisabled()` / `EndDisabled()`, а не скрываются.
5. **Стабильные id.** Используйте `Check(label, id, ...)` или `"Text###id"`, чтобы смена подписи не сбрасывала элемент.
6. **Две колонки** — только когда `WideEnoughForTwoColumns()`; иначе карточки идут друг под другом.
7. **Горячие клавиши** — через `HotkeyCapture`: он хранит виртуальный код клавиши, который можно передать в `GetAsyncKeyState`.
8. **Текст оверлея** — через `TextOutlined` (читается на любом фоне), фоны — через `Panel`.
9. **Без `ImGui::BeginPopupModal`:** оверлей не может обработать клики по фону модального окна. Используйте `ConfirmPopup` или `ImGui::BeginPopup`.
10. **Проверяйте узко и крупно.** Сделайте окно POEFixer узким и попробуйте Font Scale от 0.8 до 1.5: ничего не должно перекрываться или обрезаться.
11. **Diagnostics** (пробные прогоны, состояние сканирования, что видит плагин) идут в самом конце, внутри `BeginDiagnostics` / `EndDiagnostics`, чтобы выглядеть одинаково в каждом плагине.

[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) использует кит на своей вкладке настроек и служит эталоном раскладки.

---

## 28. Распространение и обновления

**Сборка.** Компилируйте собственную копию Dear ImGui 1.93.0 из SDK (`POEFixer/imgui/`, §3), а не другую копию или версию ImGui: хост отклоняет плагин, собранный с другим `IMGUI_VERSION_NUM` (§26). Собирайте Release x64 без отладочной информации, чтобы в DLL не было ссылки на PDB и локальных путей к папкам.

**Релиз.** Публикуйте каждую версию как релиз GitHub:

- тег `v<версия>` с тем же номером, что в `POEFIXER_PLUGIN_INFO` (`v1.2.3` для `"1.2.3"`);
- один ассет `<Name>.zip`, содержащий `Plugins/<Name>/<Name>.dll` и нужные плагину файлы времени выполнения в `Plugins/<Name>/` (например `Plugins/SekhemaHelper/resources/`). Больше ничего в архиве быть не должно: запись вне `Plugins/<Name>/` отклоняет весь пакет;
- без файлов PDB и без файлов с вашими локальными путями;
- описание релиза строками-пунктами `- `; POEFixer показывает их в разделе «What's new».

Обновление заменяет только файлы из архива и сохраняет все остальные файлы в папке плагина. Не кладите в архив файлы, которые меняют пользователи (настройки, история): создавайте их во время работы, чтобы обновление их не перезаписало.

**Как игроки его устанавливают.**

- **Официальные плагины** перечислены в каталоге плагинов POEFixer ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)). Игроки устанавливают их в **Plugins → Plugin Manager → Available**; загрузка сверяется с SHA-256 из каталога.
- **Ваш собственный плагин** можно установить через **Plugins → Plugin Manager → Add from GitHub** по адресу вашего репозитория. Для этого имя репозитория должно совпадать с id плагина, последний релиз должен иметь тег `vX.Y.Z`, а его ассет — называться `<Repo>.zip` (не больше 64 МиБ). Id, который уже есть в официальном каталоге, так добавить нельзя. Просите игроков добавлять только плагины авторов, которым они доверяют.

POEFixer проверяет каталог и добавленные репозитории при запуске и с выбранным игроком интервалом. Он предлагает обновление, когда версия последнего релиза выше установленной; обновление загружается, проверяется, а плагин перезагружается на месте с сохранением настроек и состояния вкл./выкл. Плагин, установленный из Менеджера плагинов, включается сразу; плагин, скопированный в `Plugins/` вручную, стартует выключенным.

---

## Снимки инвентаря (SDK v6, 2026-09-13)

`ctx()->Inventory.ReadSnapshot(inventoryId)` возвращает один согласованный
`PluginSDK::InventorySnapshot`:

| Поле | Значение |
| --- | --- |
| `Supported` | Хост предоставляет этот необязательный колбэк SDK v6. |
| `Ready` | У запрошенного инвентаря есть реальное сканирование предметов, относящееся к текущей области сохранённой публикации. |
| `ScanStamp` | Непрозрачный токен, идентифицирующий завершённое сканирование этого инвентаря; ноль, если недоступно. Сравнивайте только на равенство. |
| `AreaChangeCounter` | Токен области этой сохранённой публикации; сравнивайте со снимком игры, который использует ваш потребитель. |
| `Value` | Метаданные инвентаря и принадлежащие вам копии предметов и строк из той же публикации; пусто, когда не готово. |

Готовый результат с `Value.Items.empty()` доказывает, что инвентарь пуст.
Непрочитанный, отсутствующий, отсоединённый, относящийся к устаревшей области
или неполный результат имеет `Ready == false`; не считайте его пустым. Вызов
читает кэш: `Scan(id)` по-прежнему остаётся асинхронным запросом, а повторные
чтения одного и того же завершённого сканирования возвращают один и тот же
`ScanStamp`. Потребители, которым нужны два совпадающих сканирования, должны
дождаться двух разных ненулевых штампов. Не интерпретируйте штамп как часы и не
переводите его в возраст.

Публикация инвентаря может быть новее отдельно полученного снимка игры. Прежде
чем относить сканирование к карте или сессии, требуйте, чтобы его
`AreaChangeCounter` совпадал с этим снимком игры. Отклоняйте несовпадение, не
расходуя его `ScanStamp`. Эта проверка действует и для «подглядываний» при сбросе
сессии, выполняемых до следующего игрового кадра.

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

ABI добавляет в хвост только `HostAbi::read_inventory_snapshot`; SDK проверяет
полный охват `size_bytes`, прежде чем читать его указатель. Версия SDK
остаётся 6. `InventoryAbi`, `InventoryServiceAbi` и поведение существующих
`Get`, `GetAll`, `GetItems` и `Scan` не меняются. Вызывающий код не должен
сочетать отдельную проверку готовности со старым перечислением, чтобы
воссоздать эту гарантию.


---

[← Home](Home)
