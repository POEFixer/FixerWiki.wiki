[← Home](Home)

---

# Plugin-Entwicklungshandbuch

POEFixer-Plugins sind native C++-DLLs, die zur Laufzeit aus `Plugins/<PluginName>/<PluginName>.dll` geladen werden. Sie lesen den Live-Spielzustand, zeichnen ImGui-Overlays, persistieren ihre eigenen Einstellungen und abonnieren Host-Ereignisse.

---

## 1. Überblick

Das Plugin-SDK besitzt eine dreischichtige Architektur:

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

- Plugin-Autoren binden genau einen Header ein: `POEFixer/plugin_sdk/PluginSDK.h`.
- Dieser Header deklariert alles im Namespace `PluginSDK::` und zieht darunter das C-ABI aus `PluginAbi.h`. Dass Letzteres existiert, kann man erwähnen; ein Blick hinein ist fast nie nötig.
- Alle `std::*`-Container leben innerhalb der Plugin-DLL. Nur POD-Typen überqueren die Hostgrenze. Damit verheddert sich ein mit einer anderen Toolchain-Version gebautes Plugin nicht im STL des Hosts – die einzigen geteilten Typen sind Ganzzahlen, Gleitkommawerte, Zeiger und kleine Structs.

Die SDK-Header finden Sie hier:

- `POEFixer/plugin_sdk/PluginSDK.h` – der C++-Wrapper, den Plugin-Autoren verwenden.
- `POEFixer/plugin_sdk/PluginAbi.h` – das reine C-ABI darunter.

Referenz-Plugins im Repository (lesen Sie diese als Dokumentation): `Plugins/ExamplePlugin/`, `Plugins/Radar/`, `Plugins/FarmCounter/`, `Plugins/NinjaPricer/`. Jedes davon ist ein öffentliches Repository unter [github.com/POEFixer](https://github.com/POEFixer).

---

## 2. Hello-World-Plugin

Minimales Plugin, das geladen wird und eine Meldung in das Host-Log schreibt:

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

Als `Plugins/Hello/Hello.dll` bauen, Host neu starten, dann in seinem Tab unter **Plugins** aktivieren. `POEFIXER_PLUGIN_INFO` ist Pflicht: ohne das Makro lehnt POEFixer die DLL ab (§26).

---

## 3. Projekt-Setup

Verwenden Sie [`Plugins/ExamplePlugin/ExamplePlugin.vcxproj`](https://github.com/POEFixer/ExamplePlugin/blob/master/ExamplePlugin.vcxproj) als kanonische Vorlage. Die wesentlichen Einstellungen:

- **Konfigurationstyp:** DynamicLibrary
- **Plattform-Toolset:** v143 (Visual Studio 2022)
- **Zeichensatz:** Unicode
- **Sprachstandard:** `stdcpp20`
- **Laufzeitbibliothek:** `MultiThreadedDLL` (Release) / `MultiThreadedDebugDLL` (Debug). MUSS mit dem Host übereinstimmen.
- **Präprozessor-Definitionen:** `PLUGIN_EXPORTS;NDEBUG;_WINDOWS;_USRDLL;_CRT_SECURE_NO_WARNINGS`
- **Zusätzliche Include-Verzeichnisse:** `$(SolutionDir)POEFixer`
- **Ausgabeverzeichnis:** `$(SolutionDir)x64\Release\Plugins\<YourPlugin>\`
- **Zielname:** muss mit dem Ordnernamen übereinstimmen (`Plugins/MyPlugin/` → `MyPlugin.dll`)

Der Host scannt jeden Unterordner in `Plugins/` und sucht nach `<FolderName>.dll`. Die DLL muss vier Symbole exportieren:

- `CreatePlugin` – Factory; gibt `PluginSDK::Plugin*` zurück.
- `DestroyPlugin` – Destruktor; nimmt `PluginSDK::Plugin*`.
- `PluginSDK_AttachHost` – verdrahtet den `Context`. Wird für Sie innerhalb von `PluginSDK.h` definiert und automatisch emittiert, wenn `PLUGIN_EXPORTS` gesetzt ist.
- `PluginSDK_GetInfo` – ID, Anzeigename und Version des Plugins sowie die ImGui-Version, mit der es gebaut wurde. Wird von `POEFIXER_PLUGIN_INFO(...)` erzeugt (§26).

Empfohlenes Quellcode-Layout:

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

`Directory()` liefert einen absoluten, UTF-8-codierten Pfad mit Wurzel im Host-EXE-Verzeichnis – stellen Sie den EXE-Pfad nicht selbst voran. Die Verzeichniszeichenkette wird per Wert innerhalb von `PluginSDK::Plugin` gehalten, sodass sie Container-Reallokationen und Reload-Zyklen des Hosts ohne Lebensdauerprobleme übersteht.

Für Dateisystemoperationen bevorzugen Sie **`DirectoryPath()`** gegenüber `Directory()`. `DirectoryPath()` liefert einen `std::filesystem::path`, der über eine explizite UTF-8→Wide-Konvertierung erzeugt wird. Übergeben Sie die rohe `Directory()`-Zeichenkette an `std::filesystem::path` oder `std::ifstream`, interpretiert die ANSI-Codepage des Systems die Bytes neu: Ist der Host unter einem kyrillischen/CJK-Benutzerordner installiert, entsteht ein verstümmelter Pfad, und Ihre Konfigurations-Writes landen außerhalb des Plugin-Ordners. Verwenden Sie `Directory()` für Anzeige und Protokollierung; verwenden Sie `DirectoryPath()`, sobald Sie einen Pfad zusammensetzen oder eine Datei öffnen.

Jedes Plugin bindet `POEFixer/imgui/imgui.h` vor `POEFIXER_PLUGIN_INFO` ein; das Makro hält dessen Version fest. Das SDK liefert Dear ImGui **1.93.0** in `POEFixer/imgui/` mit; kompilieren Sie genau diese Kopie, nie eine andere ImGui-Kopie oder -Version, denn der Host lehnt ein Plugin ab, das mit einer anderen ImGui-Version gebaut wurde (§26). Zum Zeichnen fügen Sie diese Dateien in `<ClCompile>` ein (der Host linkt sie ebenfalls, aber Plugin-seitiges ImGui ist pro-DLL):

```
..\..\POEFixer\imgui\imgui.cpp
..\..\POEFixer\imgui\imgui_draw.cpp
..\..\POEFixer\imgui\imgui_tables.cpp
..\..\POEFixer\imgui\imgui_widgets.cpp
```

In `OnEnable`, `DrawUI` und `DrawSettings` an den ImGui-Context des Hosts anbinden (er kann sich zwischen `DrawUI` und `DrawSettings` unterscheiden, siehe Fallstrick 7 in §22):

```cpp
if (ctx()->ImGuiContext)
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
```

---

## 4. Lebenszyklus-Hooks

`PluginSDK::Plugin` ist eine virtuelle Basisklasse. Überschreiben Sie diese Methoden in Ihrem Plugin (ungefähr in Aufrufreihenfolge):

| Methode | Wird aufgerufen | Typische Verwendung |
|---|---|---|
| `const char* GetName() const` | Einmal, direkt nach der Konstruktion | Den Anzeigenamen Ihres Plugins zurückgeben |
| `void OnEnable(bool isGameAttached)` | Wenn der Benutzer das Plugin aktiviert (oder beim Start, falls persistiert) | Einstellungen laden, Events abonnieren, ImGui-Context anbinden |
| `void DrawSettings()` | Jeden Frame, solange das Einstellungs-Panel des Plugins geöffnet ist | ImGui-Bedienelemente für Ihre Konfiguration |
| `void DrawUI()` | Jeden Frame, solange das Plugin aktiviert ist | ImGui-Overlay zeichnen (für ein Spiel-Overlay `ImGui::GetBackgroundDrawList()` verwenden) |
| `bool WantsOverlay() const` | Wird jeden Frame abgefragt | `true` zurückgeben, wenn der Host im Overlay-Modus (klickbar durch) laufen soll |
| `void SaveSettings()` | Alle 60 s (Autospeichern des Hosts), beim Deaktivieren und beim Herunterfahren des Hosts | Konfiguration auf die Festplatte schreiben |
| `void OnDisable()` | Wenn der Benutzer deaktiviert oder beim Herunterfahren des Hosts | Ressourcen freigeben, Event-Abos kündigen |

Nur `GetName` ist verpflichtend; alle übrigen besitzen sichere Defaults.

Vor `CreatePlugin` liest der Host den Info-Block des Plugins (§26) und lehnt eine DLL ohne diesen Block oder eine für eine andere SDK- oder ImGui-Version gebaute DLL ab. Unmittelbar nach `CreatePlugin` liest der Host, was `GetName()` zurückgibt, als nicht vertrauenswürdige Daten: Alles außer einem lesbaren Text von höchstens 256 Bytes ohne Steuerzeichen führt zur Ablehnung des Plugins (§26).

---

## 5. Der Context

`ctx()` liefert `const PluginSDK::Context*`, ein Aggregat aus 18 Services:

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

Auf einen Blick – wofür jeder Service zuständig ist:

| Service | Wann Sie ihn greifen |
|---|---|
| `GameService`       | Snapshot, Zustands-Flags, Bildschirm- und Fensterinformationen |
| `EntitiesService`   | Enumerieren, Lookup per ID, Lifecycle beobachten |
| `ComponentsService` | 21 Reader + 4 Enumeratoren + ~10 Komfort-Helfer |
| `InventoryService`  | Scannen, enumerieren, Mod-Reads pro Item |
| `UiService`         | Baum durchlaufen, `FindPanelByStringId`, `ComputeScreenRect` |
| `RenderService`     | `WorldToScreen`, `GridTo{Large,Mini}Map`, Transforms |
| `TerrainService`    | Begehbarkeits- und Höhen-Grids (RAII), TGT-Standorte |
| `MemoryService`     | RPM-Primitive – nur wenn kein höherer Aufruf passt |
| `LogService`        | `Debug` / `Info` / `Warn` / `Error` |
| `EventsService`     | `Subscribe` / `Unsubscribe` / `On{Area,Frame,Attach,Detach}` |
| `OverlayService`    | `SetIncludeSleepingEntities` / `SetWantsOverlayInput` – Map-Picker-freundlich |
| `FlasksService`     | Lebens-/Mana-Kolben + Talismane – Ladungen, `Usable`, `Active`, Verbrauch, Mod-Anzahl |
| `PricesService`     | `LookupPrice` / `GetRates` / `GetStatus` – vom Host geladene Item-Preise, für alle Plugins geteilt |
| `RuneshapeService`  | `Runeshapes` / `Rewards` – aufgelöste Expedition2Encounter-Geräte + geräteweise Belohnungen |
| `AtlasService`      | `GetPanel` / `Nodes` / `Connections` / `Selection` / `GetLineSeed` / `Weights` – Live-Daten des Endgame-Atlas-Panels |
| `SekhemaService`    | `GetPanel` / `GetFloor` / `Rooms` / `Content` / Raum-Flag-Reads – Etagenkarten-Daten des Trial of the Sekhemas |
| `GamepadService`    | `RequestOutput` / `Pulse` / `Cancel` / `GetState` – Tasten auf dem Controller drücken, den das Spiel liest (desktop 366+, §13) |
| `LanguageService`   | `UiLanguage` / `GameLanguage` / `GameString` / `GameDataRevision` – die Sprache des Programms und die des Spiels (desktop 371+, unten) |

`ctx()` ist gültig ab dem Moment, in dem der Host `OnEnable` aufruft, bis `OnDisable` zurückkehrt. Cachen Sie `ctx()` nicht über Hot-Reloads oder DLL-Entladegrenzen hinweg.

### Programm- und Spielsprache (`ctx()->Lang`)

POEFixer arbeitet mit zwei Sprachen (desktop 371+), und ein Plugin folgt jeder von beiden dort, wo sie hingehört:

- Die **Programmsprache** (**Konfiguration → Einstellungen → Sprache**) ist die Sprache der Menüs von POEFixer. Die eigenen Texte Ihres Plugins (Beschriftungen, Tooltips, Meldungen) folgen ihr, und `PluginI18n.h` erledigt das für Sie (nächster Unterabschnitt).
- Die **Spielsprache** (**Spielsprache** auf derselben Seite; wird anhand des Spiels erkannt, solange der Spieler keine wählt) ist die Sprache, in der der Client von Path of Exile 2 läuft. Spieltext, den Sie anzeigen oder abgleichen (Item-Namen, Mod-Zeilen, aus dem UI-Baum gelesene Texte), liegt in dieser Sprache vor. Sie kann von der Programmsprache abweichen: Ein Spieler kann POEFixer auf Englisch und das Spiel auf Russisch laufen lassen.

```cpp
const PluginSDK::GameLanguageInfo game = ctx()->Lang.GameLanguage();
// game.gameCode "ru", game.csdName "Russian"; English with game.known == false on an older host
std::string line = ctx()->Inventory.FormatStatLocalized(statKey, value, 0.0f, game.csdName.c_str());
std::string ok   = ctx()->Lang.GameString("OK");   // the game's own "OK" text, in the game language
```

| Aufruf | Liefert |
|---|---|
| `UiLanguage(&revision)` | Die Programmsprache als Programmcode: `en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW`. `revision` ändert sich jedes Mal, wenn der Host eine Sprache lädt. `PluginI18n.h` liest sie für Sie |
| `GameLanguage()` | `GameLanguageInfo`: `gameCode` (der eigene Code des Spiels: `en`, `fr`, `de`, `pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko-KR`, `ja-JP`), `csdName` (`English`, `Russian`, `Simplified Chinese`, ...: das `language`-Argument von `FormatStatLocalized`, §8), `revision` (ändert sich nur, wenn sich die Spielsprache ändert) und `known` |
| `GameString(id, gameCode)` | Der eigene UI-Text des Spiels (ClientStrings) für `id` (`"OK"`, `"ItemPopupCorrupted"`, ...), so wie das Spiel ihn anzeigt, in der Sprache von `gameCode` (`nullptr` = die aktuelle Spielsprache); `""`, wenn die ID oder die Sprache unbekannt ist |
| `GameDataRevision(group)` | Die Generation der Spieldaten, die der Host während des Betriebs installiert und aktualisiert: `PSDK_GAMEDATA_GROUP_RADAR_ICONS` (`Resources/radar/icons.png`) und `PSDK_GAMEDATA_GROUP_DAT_SCHEMA` (`Resources/dat-schema/schema.min.json`). Ändert sie sich, lesen Sie die Datei erneut und bauen Sie neu auf, was Sie daraus erstellt haben. `0` bedeutet noch keine Daten (beim ersten Start kann die Datei erst eintreffen, nachdem Ihr Plugin gestartet ist: prüfen Sie weiter) oder eine unbekannte Gruppe |
| `HostText(key)` | Der Text des Hosts für einen `plugin_kit_*`-Schlüssel in der Programmsprache: die Beschriftungen, die `PluginUi.h` selbst zeichnet (nächster Unterabschnitt). `""` für jeden anderen Schlüssel |
| `IsSupported()` | Der Host beantwortet Programm- und Spielsprache, die Kit-Texte und die Spieldaten-Revisionen |

Regeln:

- **Vergleichen Sie Spieltext nie mit einem englischen Literal.** Ein russischer Client zeigt russische Namen und Schaltflächen. Erkennen Sie Dinge an dem, was sich mit der Sprache nicht ändert: Entity- und Item-Pfade, IDs, Steuerelementnamen (`GetControlName`, §9) oder der eigene Text des Spiels in der aktuellen Sprache (`GameString`). Ermitteln Sie Item-Preise über die Identität des Items (`LookupPriceByItem`, §14), nicht über den Namen, den Sie lesen.
- **Ältere Hosts.** Diese Aufrufe und `LookupPriceByItem` (§14) nutzen die sechs Funktionen, die nach `gamepad_get_status` an `HostAbi` angehängt wurden (desktop 371): `get_ui_language`, `get_game_language`, `get_host_text`, `get_game_data_revision`, `lookup_price_by_item` und `get_game_string`. Jeder SDK-Aufruf prüft vor dem Aufruf, dass `size_bytes` des Hosts seine Funktion abdeckt und dass der Zeiger gesetzt ist, sodass auf einem älteren Host nichts abstürzt: `UiLanguage` antwortet `"en"`, `GameLanguage` Englisch mit `known == false`, `GameString` und `HostText` `""`, `GameDataRevision` `0`. Halten Sie für solche Hosts einen englischen Pfad bereit; ein `min_host_version` 371 brauchen Sie nicht. Code, der die rohe ABI aufruft, führt dieselbe Prüfung aus: `size_bytes >= offsetof(HostAbi, <field>) + sizeof(<field>)`.
- **Threads.** Jeder Aufruf ist thread-sicher. Leiten Sie Daten aus der Spielsprache ab, bauen Sie diese neu auf, sobald sich `GameLanguage().revision` ändert.

### Lokalisierung (`PluginI18n.h`)

Die eigenen Texte Ihres Plugins folgen der Programmsprache über `PluginI18n.h`, das `PluginSDK.h` einbindet. Legen Sie neben Ihre DLL eine flache JSON-Datei pro Programmsprache und zeichnen Sie jeden für den Nutzer sichtbaren Text über `I18n::Tr`.

**Dateien.** `Plugins/<Name>/lang/` enthält eine Datei pro Programmsprache, insgesamt zehn: `en.json`, `pt_BR.json`, `ru.json`, `th.json`, `de.json`, `fr.json`, `es.json`, `ja.json`, `ko.json` und `zh_TW.json` (Traditionelles Chinesisch). Jede Datei ist ein einziges JSON-Objekt, dessen Werte alle Strings sind, in UTF-8 (eine Byte-Order-Mark wird toleriert), höchstens 1 MiB groß, mit denselben Schlüsseln in jeder Datei:

```json
{
  "settings_show_monsters": "Show monsters",
  "status_found": "{count} items found"
}
```

Benennen Sie die Schlüssel in snake_case danach, wo der Text erscheint (`settings_show_monsters`). Liefern Sie `lang/` in Ihrem Release-ZIP neben der DLL aus (`Plugins/<Name>/lang/*.json`, §28).

**Das eingebettete Englisch.** `en.json` ist in die DLL einkompiliert, sodass Englisch nie von einer Datei abhängt. `python tools/plugin_i18n/gen.py Plugins/<Name>` schreibt es als `src/lang_en.generated.h` (als `lang_en.generated.h` neben dem Projekt, wenn das Plugin keinen Ordner `src/` hat). Binden Sie diesen Header einmal ein, in genau einer `.cpp` nach `PluginSDK.h`, und führen Sie das Tool erneut aus, sobald sich `en.json` ändert. Der Header enthält zwei Deklarationen, nach Schlüssel sortiert:

```cpp
inline constexpr PluginSDK::I18n::Entry kPluginLangEn[] = {
    { "settings_show_monsters", "Show monsters" },
    { "status_found", "{count} items found" },
};
inline const PluginSDK::I18n::EmbeddedEnglish g_pluginLangEn{ kPluginLangEn, std::size(kPluginLangEn) };
```

**Texte zeichnen.**

```cpp
using namespace PluginSDK;

ImGui::TextUnformatted(I18n::Tr("status_ready"));                         // a text
ImGui::Checkbox(I18n::TrId("settings_show_monsters"), &m_show);           // a label that is its ImGui id
const std::string count = std::to_string(n);
ImGui::TextUnformatted(I18n::TrF("status_found", { { "count", count } }).c_str());   // "{count} items found"
// The kit's Check takes its own id, so its label takes Tr:
PluginUi::Check(I18n::Tr("settings_show_monsters"), "showMonsters", &m_show, I18n::Tr("settings_show_monsters_tip"));
```

| Aufruf | Liefert |
|---|---|
| `I18n::Tr(key)` | Der Text des Schlüssels in der Programmsprache: aus der Datei dieser Sprache, sonst das eingebettete Englisch, sonst der Schlüssel selbst. Der Zeiger bleibt für die Lebensdauer der DLL gültig, auch nach einem Sprachwechsel |
| `I18n::TrF(key, { { "name", value }, ... })` | `Tr(key)` mit gefüllten `{name}`-Platzhaltern, als `std::string`. Ein Argument, das der Text nicht nennt, wird ignoriert; ein Platzhalter ohne Argument bleibt `{name}` |
| `I18n::TrId(key)` | `"<text>###<key>"`: die Beschriftung eines Widgets, dessen ImGui-ID sich mit der Sprache nicht ändern darf |
| `I18n::Language()` | Die Sprache, die `Tr` liefert: ein Programmcode oder `"en"`, wenn Ihr Plugin keine Datei für die Programmsprache hat |
| `I18n::Revision()` | Eine Zahl, die sich ändert, sobald der Host eine Programmsprache lädt: Bauen Sie neu auf, was Sie aus `Tr` zwischengespeichert haben, wenn sie sich ändert |

Regeln (die Übersetzungsprüfung unten prüft die Dateien):

- **IDs, die sich nie ändern.** Jedes Widget, dessen Beschriftung seine ImGui-ID ist, nimmt `TrId`: `Checkbox`, `Button`, `TreeNode`, `BeginTabItem`, `Selectable`, `CollapsingHeader`, `MenuItem`, `Combo`. Die ID bleibt in jeder Sprache die des Schlüssels, sodass Auf-/Zu-Zustand, der gewählte Tab und gespeicherte Layouts einen Sprachwechsel überstehen. Kit-Helfer, die eine eigene ID nehmen (`Check(label, id, ...)`, `Combo(id, value, items)`, `Disclosure(label, id)`), nehmen für ihre Texte `Tr`.
- **Keine printf-Formate.** Ein Text ist nie ein Format: kein `%d` oder `%s` in einem Wert, und übergeben Sie Texte an `TextUnformatted`, nicht an `Text`. Formatieren Sie Zahlen in Ihrem Code und übergeben Sie sie als benannte Platzhalter (`{count}`) an `TrF`; eine Übersetzung darf einen Platzhalter verschieben, behält aber dieselben Namen. Auch kein `###` in einem Wert: `TrId` fügt die ID hinzu.
- **Nichts Übersetztes in einem `static`.** Ein `static`, das aus `Tr` initialisiert wird, behält die erste Sprache für immer. Rufen Sie `Tr` dort auf, wo Sie zeichnen, oder bauen Sie zwischengespeicherte Beschriftungs-Arrays (Combo-Einträge, Spaltenköpfe) neu auf, wenn sich `I18n::Revision()` ändert.
- **Literale Schlüssel.** Schreiben Sie `Tr("settings_show_monsters")`, nie einen zur Laufzeit gebauten Schlüssel: Die Prüfung findet jeden `Tr`-, `TrF`- und `TrId`-Schlüssel in Ihren Quellen und verlangt ihn in `en.json`.
- **Längere Texte.** Übersetzungen sind oft länger als das Englische. Layouten Sie mit gemessenen Breiten (`LabelColumn`, §27), nie mit festen, und prüfen Sie Ihren Tab in einer langen Sprache wie Deutsch.
- **Was Englisch bleibt:** Ihre Logzeilen (`ctx()->Log`), Dateinamen, Einstellungsschlüssel und IDs. Spielnamen (Items, Gebiete, Mods) übersetzen nicht Sie: Zeigen Sie den eigenen Text des Spiels (vorheriger Unterabschnitt).

**Die Übersetzungsprüfung.** `python tools/plugin_i18n/gen.py --gate Plugins/<Name>` schlägt fehl, eine Zeile pro Problem, bei: einer Programmsprache ohne ihre `lang/<code>.json`, einer zusätzlichen Datei in `lang/`, einer Datei, die das SDK ablehnen würde, einem Schlüssel, der in einer Sprache fehlt oder überzählig ist, einer anderen Menge von `{name}` als im Englischen, einer printf-Konvertierung oder `###` in einem Wert und einem `Tr`- / `TrF`- / `TrId`-Schlüssel in Ihren Quellen, der in `en.json` fehlt. `--check` meldet einen eingebetteten englischen Header, der nicht mehr zu `en.json` passt. Ein offizielles Plugin wird nur veröffentlicht, wenn beide Prüfungen bestehen.

**Wie die Sprache Ihr Plugin erreicht.** Das SDK fragt den Host nach der Programmsprache, sobald der Host Ihren ImGui-Kontext bindet (vor `DrawUI` und `DrawSettings`) und aus den obigen Aufrufen höchstens alle 250 ms, sodass `Tr` einem Sprachwechsel ohne Code von Ihnen folgt. Die Datei einer Sprache wird einmal gelesen, wenn Ihr Plugin dieser Sprache zum ersten Mal begegnet, und jede gelesene Tabelle bleibt für die Lebensdauer der DLL geladen (höchstens zehn). Eine Datei, die das SDK ablehnt (kein flaches Objekt aus Strings, größer als 1 MiB), wird einmal im Log von POEFixer protokolliert, und Ihr Plugin bleibt in dieser Sprache auf Englisch. Ein Schlüssel, der in einer Sprache fehlt, zeigt seinen englischen Text. Jeder Aufruf funktioniert aus jedem Thread.

**Ältere Hosts.** Auf einem Host älter als 371, der seine Sprache nicht nennen kann, antwortet `Tr` auf Englisch, und `Revision()` bleibt `0`. Dieselbe DLL läuft dort auf Englisch: Die Lokalisierung braucht kein höheres `min_host_version`.

**Kit-Texte.** `PluginUi.h` zeichnet einige Beschriftungen selbst: **Diagnostics**, das vorgegebene **Yes** / **Cancel** von `ConfirmPopup`, die Aufforderung „Press a key..." der Hotkey-Schaltfläche, **Clear** samt Tooltip und in `KeyName` die Maustasten, die Modifikatortasten, **None** und „Key {code}". Sie kommen vom Host in der Programmsprache (`ctx()->Lang.HostText`), auf einem älteren Host auf Englisch; Tastennamen bleiben Englisch. Übersetzen Sie nur die Texte, die Sie an das Kit übergeben.

**Vollständiges Beispiel.** [`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) ist auf diese Weise lokalisiert: Sein Ordner `lang/` enthält alle zehn Sprachen, und jeder Text seiner Tabs läuft über `Tr`, `TrF` oder `TrId`.

---

## 6. Spielzustand lesen

`ctx()->Game.GetSnapshot()` liefert einen wertbasierten `Snapshot` – eine vollständige, unveränderliche Sicht auf den aktuellen Frame. `GetSnapshot()` durchläuft `abi->entities.enumerate` und befüllt `snap.Entities`, bevor zurückgekehrt wird, sodass die Kosten mit der Anzahl naher Entities skalieren. Rufen Sie es einmal pro Frame auf und verwenden Sie es wieder.

Wenn Sie nur einen Entity-Typ benötigen, übergeben Sie einen `EntityType`-Filter:

```cpp
auto monsters = ctx()->Game.GetSnapshot(PluginSDK::EntityType::Monster);
```

`monsters.Entities` enthält dann nur Monster; `Player`, Gebietsdaten, Karten und Vitalwerte werden weiterhin befüllt. Das SDK durchläuft weiterhin die ABI-Einträge des Hosts, überspringt andere Entity-Typen jedoch vor der Konvertierung und vermeidet so deren String-Allokationen und Kopien. Ohne Argument liefert `GetSnapshot()` weiterhin alle Entities. Kompilieren Sie Ihr Plugin mit dem aktualisierten SDK neu, um den Filter zu verwenden; bestehende kompatible v6-Hosts benötigen kein Update, ABI-Layout und -Version bleiben unverändert.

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

Was der Snapshot direkt mitliefert (keine weiteren Service-Aufrufe nötig):
- Zustand und Flags: `State`, `IsAttached`, `IsWindowValid`, `GameWindowForeground`, `IsTown`, `IsHideout`, `IsPaused`, `IsSkillTreeVisible`.
- Gebiet: `CurrentAreaName`, `CurrentAreaHash`, `CurrentAreaLevel`, `AreaChangeCounter`.
- Welt: `Player` (vollständiges `Entity`), `Entities` (vollständiger `std::vector<Entity>`), `Vitals`, `LargeMap`, `MiniMap`, `WorldToScreenMatrix[16]`.
- Fenster: `ScreenWidth`, `ScreenHeight`, `ProcessId`, `GameWindow`, `LastUpdateTime`, `WorldToGridConvertor`.

Was **nicht** im Snapshot enthalten ist – über Services abrufen: Inventarinhalt (`InventoryService`), Buffs (`ComponentsService::EnumerateBuffs`), Mod-Listen pro Item (`InventoryService::ReadItemMods`), UI-Panels (`UiService`).

Günstige Helfer, wenn Sie keinen vollen Snapshot benötigen:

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

`IsForeground()` ist auch dann true, wenn das POEFixer-Overlay selbst den Fokus hat. Ein Plugin, das Eingaben an das Spiel sendet, sollte zusätzlich `GetForegroundWindow() == ctx()->Game.GetGameWindow()` verlangen. Das Escape-Menü des Spiels ist `snap.IsPaused` / `GameState::Escape`.

`GetHiveblood` liest den Ressourcenzähler des Genesis-Baums (Hiveblood) — ein Host-Tail-Read, der über den `GameService` geleitet wird (dieselbe Familie wie `GetGold` / `GetAreaId`):

```cpp
int32_t hiveblood = 0;
if (ctx()->Game.GetHiveblood(hiveblood)) {
    // in a Genesis map: hiveblood holds the current resource count
}
// Returns false (leaving the out param untouched) when not in game, the chain
// is broken, or the host predates the tail function — always gate on the return.
```

### Gebietsmodifikatoren (`GetAreaMods`)

`GetAreaMods()` liefert die Zeilen des Gebietsinfo-Panels der aktuellen Karte in Panel-Reihenfolge; außerhalb einer Karte ist die Liste leer. Gleichen Sie einen Modifikator über `statId` ab, seine Stats.dat-Id: Dieser String bleibt von Patch zu Patch gleich, während sich `statRowIndex` (der Laufzeit-Stat-Schlüssel des Spiels, Stats.dat-Zeile + 1, dieselbe Nummerierung wie bei `EnumerateSkillStats`) verschiebt, sobald ein Spiel-Patch Zeilen in Stats.dat einfügt.

```cpp
for (const auto& mod : ctx()->Game.GetAreaMods()) {
    // mod.text   "27% increased Rarity of Items found in this Area"
    // mod.statId "map_item_drop_rarity_+%"  (empty on an older host)
    // mod.value  27 (raw final value)
    if (mod.statId == "map_item_drop_rarity_+%") { /* ... */ }
}
```

Ein Modifikator, dessen Beschreibung zwei Zeilen hat, kommt als zwei Einträge mit derselben `statId` an. Text und Id stammen aus derselben Zeile der Kartenmodifikator-Tabelle des Hosts und stimmen daher immer überein; nach einem Spiel-Patch, der Zeilen in Stats.dat einfügt, sind beide korrekt, sobald der Host für diesen Patch aktualisiert ist.

### Automatisierungssperre des Hosts (`IsHostAutomationActive`)

`IsHostAutomationActive()` ist `true`, solange die Host-Automatisierung die Eingaben des Spiels steuert: die Crafting-Automatisierung, der Handel im Speichermodus und Manual Buy, der Auto-Stash-Durchlauf (Laufen, Ablegen, Auffüllen), die Wiederherstellung des Handels und der automatische Lobby-Login. Ein Plugin, das selbst Eingaben sendet (Klicks, Tasten), sollte stillhalten, solange der Wert `true` ist. Während des Craftings überspringt der Host außerdem Inventar-Scans von Plugins (`Inventory.Scan`). `HasHostAutomationFlag()` ist `false` auf einem Host vor desktop 365, wo `IsHostAutomationActive()` immer `false` liefert.

```cpp
if (ctx()->Game.IsHostAutomationActive()) return;   // den Host zuerst fertig werden lassen
```

### Truhenobjekte (`EnumerateStashObjects`)

Objekte der Truhe und der Gildentruhe fehlen oft in `Snapshot.Entities`: Das Spiel markiert viele von ihnen als ungültig, und die Entity-Liste verwirft diese. Der Host führt eine separate Liste der Truhenobjekte für seinen eigenen Stash-Walk (den Gang zur Truhe) und stellt sie Plugins bereit, solange eines von ihnen sie mit `ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects)` anfordert (§13):

```cpp
ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects);   // z. B. beim Betreten einer Stadt / eines Verstecks
// ... einen Host-Tick später:
if (auto objects = ctx()->Game.EnumerateStashObjects()) {
    for (const auto& o : *objects) {
        // o.Domain (StashDomain::Own / Guild), o.Rank (2 = Stash / GuildStash ohne Skin,
        // 1 = ein Skin, eine Affinitäts- oder eine Haustier-Truhe), o.GridX / o.GridY, o.WorldX/Y/Z,
        // o.EntityId, o.EntityAddress, o.Path
    }
}
ctx()->Overlay.SetEntityScanFlags(0);   // sobald Sie die Liste nicht mehr brauchen
```

Objekte kommen mit Rang 2 zuerst an, daher ist das erste Objekt einer Domäne dasjenige, das der eigene Stash-Walk des Hosts wählen würde. `std::nullopt` bedeutet „nicht verfügbar": Niemand fordert die Liste an, der Host hat sie noch nicht aufgebaut (der erste Host-Tick nach der Anforderung, Laden, nicht im Spiel) oder der Host ist älter als desktop 365 (`HasStashObjects()` false). Ein leerer Vektor ist eine echte Antwort: Dieses Gebiet hat kein Truhenobjekt. Objekte ohne bekannte Position werden ausgelassen.

### Truhen-Tabs (`EnumerateStashTabs`)

`EnumerateStashTabs(domain)` listet die Tabs des GEÖFFNETEN Truhen-Panels einer Domäne (`StashDomain::Own` oder `StashDomain::Guild`) in der Reihenfolge der Tab-Liste auf, mit den vom Benutzer vergebenen Tab-Namen und Klick-Rechtecken in Client-Pixeln (den Koordinaten, die `ComputeScreenRect` verwendet):

```cpp
auto list = ctx()->Game.EnumerateStashTabs(PluginSDK::StashDomain::Own);
if (list.IsOpen()) {
    for (const auto& tab : list.Tabs) {
        if (tab.Name == "Dump" && tab.OnScreen) {
            // auf (tab.CenterX(), tab.CenterY()) klicken, umgerechnet mit ClientToScreen
        }
        // tab.IsActive: 1 ausgewählt, 0 nicht, -1 der Host kann es nicht feststellen
    }
}
```

- `Status`: `>= 0` das Panel ist geöffnet (die Anzahl der Tabs); `-1` dieses Panel ist nicht geöffnet (oder nicht im Spiel); `-2` die Domäne wird nicht unterstützt (auch auf einem Host vor desktop 365, wo `Supported` false ist).
- `OnScreen` bedeutet, dass das Rechteck angezeigt wird und sein Mittelpunkt auf dem Bildschirm liegt. Die Tab-Liste stammt aus dem Tab-Dropdown des Panels, wenn der Host es lesen kann, sonst aus der Schaltflächenleiste. Ein Tab, dessen Listeneintrag verborgen ist (eine eingeklappte Liste), übernimmt das Rechteck seiner sichtbaren Leisten-Schaltfläche, falls es eine gibt (eine über den Rand der Leiste hinausgescrollte Schaltfläche ist nicht sichtbar); Tabs, die niemand sehen kann, melden `OnScreen == false` mit dem Rechteck, das der Host berechnet hat.
- `Toggle` ist das Steuerelement, das eine eingeklappte Tab-Liste öffnet; `Toggle.OnScreen` ist nur true, solange die Liste eingeklappt ist und das Steuerelement angezeigt wird (desktop 365 bis 383 benennen es nie). `IsActive` stammt aus dem Inhalt des angezeigten Tabs und aus dem ausgewählten Knopf der Tab-Leiste; kann der Host es nicht bestimmen (oder widersprechen sich beide), melden alle Tabs -1.
- Die eigene Truhe und die Gildentruhe werden danach unterschieden, wessen Tab-Raster materialisiert ist (ein Spielerinventar oder nicht), niemals nach der lokalisierten Überschrift.

---

## 7. Komponenten lesen

Entities legen ihre Komponenten über `entity.Components` offen – ein `ComponentAddresses`-Struct aus `uintptr_t`-Adressen. Übergeben Sie jede Adresse an das passende `ComponentsService::Read*`, um einen wertbasierten Snapshot zu erhalten.

```cpp
for (const auto& e : snap.Entities) {
    if (!e.Components.HasLife()) continue;
    PluginSDK::Life life = ctx()->Components.ReadLife(e.Components.Life);
    if (life.Valid && life.Health.Current > 0) {
        ctx()->Log.Info("alive monster");
    }
}
```

Es gibt **21 Komponenten-Reader**: `ReadLife`, `ReadRender`, `ReadPositioned`, `ReadTargetable`, `ReadChest`, `ReadShrine`, `ReadStack`, `ReadCharges`, `ReadPlayer`, `ReadAnimated`, `ReadTransitionable`, `ReadTriggerableBlockage`, `ReadMinimapIcon`, `ReadStateMachine`, `ReadBase`, `ReadMods`, `ReadStats`, `ReadBuffs`, `ReadActor`, `ReadNpc`, `ReadDiesAfterTime`.

`ComponentAddresses` selbst hält 24 Slots: die 21 oben genannten plus drei Marker (`Buffs`, `WorldItem`, `AreaTransition`) und `OMP` (host-intern). `Buffs` ist ein Präsenz-Marker – die eigentliche Buff-Liste kommt von `EnumerateBuffs`. `WorldItem` / `AreaTransition` sind Entity-Typ-Marker, keine echten Komponenten. Alle Slots haben passende `HasX()`-Prädikate auf `ComponentAddresses`.

Sammlungsbasierte Reader für Komponenten mit variabel großen Daten:

```cpp
auto buffs  = ctx()->Components.EnumerateBuffs(e.Components.Buffs);            // std::vector<Buff>
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);     // std::vector<ActiveSkill>
auto stats  = ctx()->Components.EnumerateStats(e.Components.Stats);            // std::vector<StatEntry>
auto mods   = ctx()->Components.EnumerateItemMods(e.Components.Mods);          // std::vector<Mod>
auto mmods  = ctx()->Components.EnumerateMonsterMods(e.Components.OMP);        // std::vector<MonsterMod>
```

Komfort-Helfer (Einmalaufruf – sie rufen intern `Read*` für Sie auf):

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

**Modifikatoren eines Monsters beim Spawn erkennen** — `EnumerateMonsterMods` liest die gewürfelten Mods eines Monsters direkt aus dessen `ObjectMagicProperties`-Komponente (`Components.OMP`), sodass Sie es im Moment seines Erscheinens identifizieren können, *bevor* ein zugehöriger Buff (z. B. `abyss_lightless_well_immune_XX`) angewendet wird. Jedes `MonsterMod` stellt `Id` / `Name` / `Metadata` (die Mods.dat-Spalten) sowie `Hash16` / `Hash32` bereit:

```cpp
bool HasAmanamuMod(const PluginSDK::Entity& e) {
    if (!e.Components.HasOMP()) return false;
    for (const auto& mod : ctx()->Components.EnumerateMonsterMods(e.Components.OMP)) {
        if (mod.Id == "MonsterAbyssLightlessFaction1") return true;   // stabilster Schlüssel
        if (mod.Hash32 == 0xBFDA2A36) return true;
        if (mod.Metadata == "Metadata/Monsters/MonsterMods/LeagueAbyss/LightlessWells") return true;
    }
    return false;
}
```

Ein `Valid`-Flag auf jedem zurückgegebenen Struct erlaubt es Ihnen, „Komponentenadresse war 0 / Lesen fehlgeschlagen” ohne Exceptions zu behandeln. Wenn Sie das übergeordnete Struct (`Life`, `Mods`, …) bereits haben, greifen Sie direkt auf dessen Felder zu, anstatt den Helfer erneut aufzurufen – der Helfer liest die Komponente jedes Mal neu.

**Bodeneffekte unterscheiden** — viele Bodeneffekte teilen sich den einzelnen Entity-Pfad `Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect`, sodass der Pfad allein nicht zwischen Shocked Ground und Burning Ground unterscheiden kann. `ReadGroundEffect` löst die `GroundEffect`-Komponente der Entity und deren `groundeffects.datc64`-Zeile auf. Übergeben Sie die **Entity-Adresse** (die `GroundEffect`-Komponente ist nicht in `Components` enthalten, daher löst der Host sie für Sie auf — gleiche Konvention wie bei `ReadPathfinding`), und prüfen Sie dann auf `TypeId`, den stabilen, patch-unabhängigen Schlüssel:

```cpp
for (const auto& e : snap.Entities) {
    if (e.Path != L"Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect") continue;
    PluginSDK::GroundEffect ge = ctx()->Components.ReadGroundEffect(e.Address);
    if (!ge.Valid) continue;
    // ge.TypeId -> "ShockedGround" / "IgnitedGround" / "CausticCloud" / "ChilledGround" / ...
    // ge.Radius -> Welteinheiten; zeichnen Sie einen Kreis bei (e.WorldX, e.WorldY, e.WorldZ) mit diesem Radius
    if (ge.TypeId == "ShockedGround") {
        // Hervorhebung gemäß Ihrer Konfiguration (Farbe/Alpha nach ge.TypeId)
    }
}
```

Das `GroundEffect`-Struct:

| Feld | Bedeutung |
|---|---|
| `Valid` | `false`, wenn die Entity keine `GroundEffect`-Komponente hat oder das Lesen fehlgeschlagen ist |
| `TypeId` | `groundeffecttypes`-Id — der stabile Schlüssel zum Abgleichen (z. B. `ShockedGround`) |
| `Radius` | Effektradius in Welteinheiten; `0`, wenn die Variante ihn nicht setzt |
| `EndEffect` | Endverhalten: `fadeout` / `close` / `end` |
| `BuffVisual1` | `buffvisuals`-Id (z. B. `ground_fire_burn_white`); leer, wenn nicht gesetzt |
| `BuffVisual2` | `buffdefinitions`-Name (z. B. `ground_tar_gold`); leer, wenn nicht gesetzt |
| `AoFile` | Erster `.ao`/`.aoc`-Visualisierungspfad; leer, wenn keiner vorhanden |
| `GroundEffectsRowAddr` / `GroundEffectTypesRowAddr` | Rohe Dat-Zeilen-Zeiger (sitzungsstabil) für erweitertes Cross-Referencing |

Die Weltposition des Effekts stammt von der Entity selbst (`Entity.WorldX/Y/Z` oder den `Render`-/`Positioned`-Komponenten) und wird daher nicht auf dem Struct dupliziert. `ReadGroundEffect` liest bei jedem Aufruf neu, daher sollten Sie das Ergebnis pro Scan-Intervall cachen. Es gibt ein ungültiges `GroundEffect` zurück, wenn der Host vor dieser API gebaut wurde (es liegt auf dem append-only Tail von SDK v6 und wird auf Null geprüft).

### ActiveSkill-Felder

`EnumerateActiveSkills(actorAddr)` liefert ein `ActiveSkill` für jeden gewährten oder eingesockelten Skill auf dem `Actor` der Entity. Neben `Name` trägt das Struct den Cooldown-Status sowie einen dekodierten Gem-Socket-Deskriptor:

| Feld | Bedeutung |
|---|---|
| `Name` | Interner Skill-Name |
| `CurrentSize` / `TotalUses` / `UseStage` | Stage-/Nutzungszähler (roh) |
| `CastType` | Rohe Cast-Type-Id |
| `TotalCooldownMs` | Volle Cooldown-Dauer in Millisekunden |
| `CanBeUsed` | Host-Flag „gerade jetzt nutzbar" |
| `MaxUses` | Cooldown-Ladungen, über die der Skill verfügt (`0` = nicht an einen Cooldown gebunden) |
| `TotalActiveCooldowns` | Aktuell im Cooldown befindliche Ladungen. **Verbleibende Nutzungen = `MaxUses - TotalActiveCooldowns`**, wenn `MaxUses > 0`. |
| `GrantedEffectsPerLevelAddr`, `ActiveSkillsDatAddr`, `GrantedEffectStatSetsPerLevelAddr`, `SkillDetailsAddr` | Rohe DAT-Zeilen-Adressen — für tiefergehende Skill-Daten an `ctx()->Memory.Read*` übergeben. |
| `EquipmentInfoPacked` | Rohes gepacktes Gem-/Socket-Wort (unten in `Equipment` dekodiert). |

Das gepackte Wort wird für Sie bereits in `skill.Equipment` dekodiert:

| `Equipment`-Feld | Bedeutung |
|---|---|
| `GemNameHash` | Obere 16 Bits — Gem-Identitäts-Hash |
| `InventorySlot` | 1-basierter Ausrüstungs-Slot, in dem das Gem sitzt |
| `LinkIndex` | Link-Gruppen-Index innerhalb des Items |
| `SocketIndex` | Socket-Index innerhalb der Link-Gruppe |
| `UnknownFlag` / `CanBeOnPlayerItem` | Restliche Flags (Bit-Layout in `PluginSDK.h`) |

```cpp
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);
for (const auto& s : skills) {
    if (s.MaxUses > 0) {
        int remaining = s.MaxUses - s.TotalActiveCooldowns;
        ctx()->Log.Info((s.Name + ": " + std::to_string(remaining) +
                         "/" + std::to_string(s.MaxUses) + " charges").c_str());
    }
    // s.Equipment.LinkIndex / s.Equipment.SocketIndex — wo das Gem sitzt
}
```

### Pro Skill ausgewertete Stats & DPS (`EnumerateSkillStats`)

`EnumerateSkillStats(skillDetailsAddr)` legt die spieleigenen, bereits ausgewerteten Stat-Container für einen Skill offen — einschließlich der DPS-Familie, die das Skills-Panel im Spiel anzeigt. Übergeben Sie `ActiveSkill::SkillDetailsAddr` aus einem `EnumerateActiveSkills`-Ergebnis desselben **Frames** (Skill-Adressen veralten über Frames/Gebietswechsel hinweg; eine veraltete Adresse liefert sicher einen leeren Vektor zurück, ebenso wie ein Host, der vor dieser API gebaut wurde).

Jeder zurückgegebene `SkillStatEntry` ist `{SetIndex, StatId, Value}`:

- **`SetIndex 0` ist das Stat-Set des aktuellen Kontexts des Skills** — bei jedem Skill vorhanden, persistent (übersteht geschlossene Panels) und die exakte Quelle der DPS-Zeile im Skills-Panel.
- Spätere Sets sind die Pro-Teil-Stat-Sets des Skills — bei Beschwörungs-/Kommando-Skills liegen dort die dienerseitigen Stats.
- `StatId` ist der **Stats.dat-Zeilenindex + 1** (der Laufzeit-Stat-Schlüssel der Engine; `0` ist der Sentinel-Wert des Spiels für „kein Stat"). Namen lassen sich durch einen Dump von `Stats.dat` auflösen.
- `Value` ist ein roher `int32`; viele Stats der DPS-Familie sind ×100-Festkommazahlen.

Nützliche Laufzeit-IDs:

| StatId (PoE2 1.0.1) | Stat (Stats.dat-Zeile + 1) | Skalierung |
|---|---|---|
| 690 | `hundred_times_attacks_per_second` | ×100 |
| 691 | `hundred_times_damage_per_second` | ×100 |
| 694 | `hundred_times_casts_per_second` | ×100 |
| 1965 / 1966 | `hundred_times_average_damage_per_hit` / `..._per_skill_use` | ×100 |
| 693 | `base_spell_cast_time_ms` | ms |
| 2063 | `skill_show_average_damage_instead_of_dps` | Flag |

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

Wissenswerte Einschränkungen:

- **Die DPS-Familie ist virtuell.** Die Engine berechnet diese Stats über Callbacks (`DPS = rate/100 × avg damage`) und speichert das Ergebnis nur für Kontexte, die sie angezeigt hat. Das Set des aktuellen Kontexts trägt den letzten Wert, den das Spiel selbst ausgewertet hat; alternative Kontexte (Infusions-Tooltip-Tabs, Waffenwechsel-Vorschauen) werden nur vorübergehend beim Hover ausgewertet und sind nicht dauerhaft lesbar. Werte können daher bei Monstern mit dynamischen Schadens-Buffs um ein paar Prozent hinter dem Live-Tooltip zurückbleiben — die eigene Skill-Liste und der Tooltip des Spiels weichen auf dieselbe Weise voneinander ab.
- **Diener-DPS liegt beim Diener.** Die eigenen Sets eines Beschwörungs-Skills beschreiben nur den Diener selbst; die „Grundangriff"-Werte des Tooltips stammen vom Actor der Diener-Entity — Entities durchlaufen, das freundliche Monster finden, dann `EnumerateActiveSkills(minion.Components.Actor)` → `EnumerateSkillStats(...)` auf dessen Angriffsskill.
- `EnumerateActiveSkills` liefert **zwei Einträge pro Skill-Name** (unterschiedliche Auswertungskontexte, z. B. Waffensets) — fragen Sie beide ab, wenn Sie einen bestimmten Stat suchen.

### Entity-Felder

Jede `Entity` (einschließlich `snap.Player` und Elementen von `snap.Entities`) trägt denselben Satz an Feldern:

| Gruppe | Felder |
|---|---|
| Identität | `Id`, `Address`, `EntityDetailsAddress`, `RenderComponentAddress`, `IsValid` |
| Klassifikation | `EntityType`, `EntitySubtype`, `EntityState`, `Rarity`, `Reaction`, `Zone` (`NearbyZone`: InnerCircle≈60 / OuterCircle≈120 / Far) |
| Position | `GridPositionX`, `GridPositionY`, `TerrainHeight`, `WorldX/Y/Z`, `ModelBoundsZ` |
| Schnelle Vitalwerte | `CurrentHP`, `MaxHP`, `CurrentES`, `MaxES` (vermeidet einen `ReadLife`, wenn Sie nur die Summen brauchen) |
| Strings | `Path` (`std::wstring`, `Metadata/...`), `PlayerName` (`std::wstring`), `TgtPath` (`std::string`, reserviert, immer leer) |
| Zustand | `IsSleeping`, `IsChestOpened` |
| Komponenten | `Components` (`ComponentAddresses`-Sub-Struct) |

### Eine bestimmte Entity beobachten

Um eine Entity über mehrere Frames hinweg zu verfolgen (z. B. eine Truhe, die der Spieler gerade öffnet), ohne jeden Frame die gesamte Entity-Liste durchzuscannen, fragen Sie sie über ihre ID ab: `GetWatchedComponents(id)` antwortet für jede Entity in der aktuellen Liste des Hosts, mit oder ohne Watch, und liefert `std::nullopt`, wenn die Entity nicht darin steht. Nichts hält eine Entity lesbar, nachdem sie die Liste verlassen hat: Fragen Sie daher in jedem Frame neu und bewahren Sie die Adressen nie auf. `Watch(id)` heftet nichts an: Es markiert nur die ID, und `IsWatched(id)` sagt danach, ob der Host diese Entity wach (awake) gesehen hat. Diese Antwort bleibt `true`, auch nachdem die Entity verschwunden ist, bis zu `Unwatch(id)` oder bis das Spiel getrennt wird, und alle Plugins teilen sich die Markierungen.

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

`FindById(id)` liefert ein `std::optional<Entity>` für Einmal-Lookups, und `GetPlayer()` gibt immer den lokalen Spieler zurück.

### Bodengegenstände (WorldItem-Container)

Auf den Boden geworfene Items erscheinen in `snap.Entities` als `EntityType::Item`-Entities am Pfad `Metadata/MiscellaneousObjects/WorldItem`. Dies sind **Container-Entities** — sie tragen `Mods` / `Base` / `Stack` / `Sockets` nicht direkt. Die eigentliche Item-Entity liegt eine Indirektion weiter.

Um die innere Item-Entity als regulären `Entity`-Snapshot zu erhalten, verwenden Sie `Entities.GetWorldItemInner`:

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

`GetWorldItemInner` ist nur bei echten WorldItem-Containern erfolgreich — der Aufruf mit einer Inventar-Item-Adresse liefert `std::nullopt`. Wenn Sie dieselbe Datenform wie bei Inventar-Items wünschen (ohne manuelles Durchwandern der Komponenten), löst die `Inventory.ReadItem*`-Familie aus dem nächsten Abschnitt WorldItem-Container transparent auf.

---

## 8. Inventar

`ctx()->Inventory.Scan(inventoryId)` löst auf der Host-Seite einen erneuten Scan aus. Verwenden Sie `-1`, um alle Inventare zu scannen.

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

Jedes `Inventory` legt zudem ein `Grid`-Struct offen, das beschreibt, wo das Inventar auf dem Bildschirm gezeichnet wird:

```cpp
if (inv.Grid.Valid) {
    float originX = inv.Grid.GridScreenX;
    float originY = inv.Grid.GridScreenY;
    float cell    = inv.Grid.CellSize;
    // Slot (x, y) screen-space top-left = (originX + x*cell, originY + y*cell)
}
```

Um ein einzelnes Inventar per ID zu greifen (liefert dasselbe Struct mit bereits gefüllten `Items`):

```cpp
PluginSDK::Inventory backpack = ctx()->Inventory.Get(/*inventoryId=*/1);   // 1 = MainInventory1, der 12x5-Rucksack
```

Oder, wenn Sie nur den Item-Vektor ohne das umschließende Struct wollen:

```cpp
std::vector<PluginSDK::InventoryItem> items = ctx()->Inventory.GetItems(1);
```

Häufige IDs: `1` der Rucksack (`MainInventory1`, 12x5), `12` der Kolbengürtel, `13` das Item am Cursor (`Cursor1`), `10001` der geöffnete Ritual-Laden (das Fenster "Favours", `"RitualShop"`), `10002` der geöffnete Gildentruhen-Tab (siehe unten), `10003` der geöffnete Tab eines NPC-Ladens (siehe unten; nur per ID, nie in `GetAll()`), `10004` das geöffnete Item-Fenster einer Truhe (siehe unten; nur per ID, nie in `GetAll()`), `10100` bis `10163` die Tabs des eigenen Händlerladens des Spielers (siehe unten; nur per ID, nie in `GetAll()`). Tabs der eigenen Truhe erscheinen als weitere IDs, solange ihr Panel sichtbar ist. Listen werden erst nach `Scan` aktualisiert: Lesen Sie sie ein oder zwei Frames (≥ 60 ms) später und rechnen Sie damit, dass Plugin-Scans übersprungen werden, solange die Crafting-Automatisierung des Hosts läuft (sie setzt `ctx()->Game.IsHostAutomationActive()` auf `true`, §6).

`PluginAbi.h` benennt die reservierten IDs: `PSDK_INVENTORY_ID_RITUAL_SHOP` (`10001`), `PSDK_INVENTORY_ID_GUILD_STASH` (`10002`), `PSDK_INVENTORY_ID_NPC_SHOP` (`10003`) sowie `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST` (`10100`) mit `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT` (`64`). Verwenden Sie die Namen statt der Zahlen. Der Item-Container `10004` (siehe unten) hat dort noch keinen Namen: Verwenden Sie die Zahl.

### Gildentruhe — die reservierte ID `10002`

Der aktuell geöffnete **Gildentruhen-Tab** wird als eigenes, synthetisiertes Inventar unter der reservierten ID `PSDK_INVENTORY_ID_GUILD_STASH` (`10002`) veröffentlicht; `GetName()` liefert dafür `"GuildStash1"`. Der Gildentab existiert nicht in der Spieler-Inventarliste des Spiels selbst, daher ist dies der einzige Weg, ihn zu erreichen – und der Weg, die Gildentruhe von den persönlichen Truhen-Tabs des Spielers zu unterscheiden, bevor Sie einlagern oder entnehmen:

```cpp
for (const auto& inv : ctx()->Inventory.GetAll()) {
    if (PluginSDK::IsGuildStashInventory(inv)) {
        // The OPEN guild tab: full grid + items, same layout as any other inventory.
    }
}
```

Vertragsdetails:

- **Eine ID deckt die gesamte Gildentruhe ab.** Das Spiel materialisiert nur den *ausgewählten* Gildentab; beim Wechsel des Tabs wird die ID `10002` daher mit Raster und Items des neuen Tabs neu veröffentlicht, und beim Schließen des Panels verschwindet sie vollständig aus `GetAll()`/`Get()`.
- Rastergeometrie, Bildschirmrechtecke pro Item (einschließlich spezieller Gildentabs wie Währung/Wegstein) und alle Item-Helfer funktionieren genau wie bei persönlichen Tabs.
- Dies ist ein Vertrag auf Datenebene (keine ABI-Änderung, das SDK bleibt v6): Auf Hosts, die älter sind als der Gilden-Publisher, erscheint die ID schlicht nie. Bevorzugen Sie `PluginSDK::IsGuildStashInventoryId(id)` bzw. das Namenspräfix `"GuildStash"`, statt die Zahl fest zu codieren.

### NPC-Laden — die reservierte ID `10003` (desktop 392+)

Der geöffnete Tab eines NPC-Ladens, des Fensters **"Buy or Sell"** des Spiels (ein Händler in der Stadt, ein Glücksspielhändler, der Händlerladen eines Spielers), wird als eigenes, synthetisiertes Inventar unter der reservierten ID `10003` veröffentlicht; `GetName()` liefert dafür `"NpcShop"`. Das Angebot des Ladens steht nicht in der Spieler-Inventarliste des Spiels, daher ist dies der Weg, es zu lesen, ohne mit der Maus über ein Item zu fahren: Jedes Item kommt mit seiner `Address` und seinem Rechteck auf dem Bildschirm.

```cpp
constexpr int kNpcShopInventoryId = PSDK_INVENTORY_ID_NPC_SHOP;   // 10003

// Fragen Sie alle paar hundert ms erneut an, solange Sie den Laden brauchen, nicht in jedem Frame:
// Jeder Scan durchläuft die UI des Spiels, und auf Hosts vor Desktop 426 ersetzt eine Anfrage die ausstehende eines anderen Plugins.
if (now - lastShopScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kNpcShopInventoryId);   // asynchron: das Ergebnis kommt ein oder zwei Frames später
    lastShopScan = now;
}
PluginSDK::InventorySnapshot shop = ctx()->Inventory.ReadSnapshot(kNpcShopInventoryId);
if (shop.Ready && shop.Value.Grid.Valid) {
    for (const auto& item : shop.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: das Rechteck des Items auf dem Bildschirm
        // item.SlotX / SlotY / Width / Height: seine Zellen im Raster des Tabs
        // ctx()->Inventory.ReadItemMods(item.Address): seine Mods (zwischenspeichern, siehe unten)
    }
}
```

Vertragsdetails:

- **Nur per ID, auf Anfrage.** `Get(10003)`, `GetItems(10003)` und `ReadSnapshot(10003)` liefern sie; `GetAll()` listet sie nie auf (Plugins, die `GetAll()` durchlaufen, halten jedes Raster, das kein Spielerinventar ist, für eine geöffnete Truhe, und ein Ctrl+Klick auf das Angebot eines Händlers kauft es). Der Host liest den Laden bei Ihrem `Scan(10003)`, in den 5 Sekunden nach Ihrem letzten zudem bei jedem vollständigen Scan (den der Host selbst ausführt oder ein anderes Plugin anfordert) und in dieser Zeit auch bei Scans anderer Inventare, solange `10003` bereits veröffentlicht ist; hat 5 Sekunden lang niemand danach gefragt, entfernt der nächste vollständige Scan die ID. Rufen Sie `Scan(10003)` daher weiter auf (alle 250–1000 ms), solange Sie zeichnen.
- **Nur der geöffnete Tab.** Das Spiel hält jeden Tab des Fensters im Speicher, und der Host veröffentlicht den, der auf dem Bildschirm ist. Beim Wechsel des Tabs wird `10003` mit den Items des neuen Tabs neu veröffentlicht.
- **Schließen des Fensters.** Nur ein Scan ändert das Ergebnis. Nachdem das Fenster geschlossen wurde, entfernt `Scan(10003)` oder ein vollständiger `Scan(-1)` die ID `10003`; ein Scan eines anderen Inventars behält das letzte Ergebnis für `Get` / `GetItems` bei, mit `Grid.Valid == false`, jedem `ScreenValid == false` und der eigenen `Address` des Inventars auf 0, und `ReadSnapshot(10003)` ist dann nicht `Ready`. Bis irgendein Scan läuft, bleibt das letzte Ergebnis genau so, wie es war, weiterhin `Grid.Valid`: Deshalb scannen Sie weiter, solange Sie zeichnen. Solange das Fenster geöffnet ist, aber kein Tab-Raster zeigt (ein Handel auf dem Bildschirm, ein Tab-Wechsel, der mittendrin erfasst wurde), wird das letzte Ergebnis auf dieselbe Weise behalten, ohne Position auf dem Bildschirm.
- **Jedes Item hat sein Rechteck.** Das Raster des Ladens ist gleichmäßig, und der Host übernimmt die Rasterrechnung für Sie: `ScreenValid` ist bei jedem Item eines Ergebnisses `true`, dessen `Grid.Valid` `true` ist (bei anderen gleichmäßigen Rastern bleibt es `false`, und Sie verwenden `Grid`, siehe oben).
- **Mods.** `item.Address` funktioniert mit jedem `ReadItem*`-Aufruf und mit `ReadItemMods`. Das gewöhnliche Angebot eines Händlers trägt seine Mods; das Angebot eines Glücksspielhändlers trägt keine (das Spiel kennt sie vor dem Kauf nicht), daher liefert `ReadItemMods` dort leere Listen. Lesen Sie die Mods eines Items einmal statt in jedem Frame, und halten Sie sie nach `item.Address` zusammen mit `item.Path`, `SlotX` und `SlotY` vor; verwerfen Sie sie, wenn `10003` verschwindet oder das Gebiet wechselt, denn das Spiel verwendet Item-Adressen nach dem Auffüllen des Angebots wieder.
- Dies ist ein Vertrag auf Datenebene (keine ABI-Änderung, das SDK bleibt v6). Ein älterer Host veröffentlicht die ID nie, und sein `GetName(10003)` liefert `"Inventory_10003"`; daran erkennt ein Plugin, auf welchem Host es läuft.

### Item-Container — die reservierte ID `10004` (desktop 415+)

Das geöffnete Item-Fenster einer Truhe in der Spielwelt (der `GenericItemContainer` des Spiels; zum Beispiel die Belohnungstruhe **"War Spoils"**, in der **"Take 1 item"** steht) wird als eigenes, synthetisiertes Inventar unter der reservierten ID `10004` veröffentlicht; `GetName()` liefert dafür `"ItemContainer"`. Die Items der Truhe stehen nicht in der Spieler-Inventarliste des Spiels, daher ist dies der Weg, sie zu lesen, ohne mit der Maus über ein Item zu fahren: Jedes Item kommt mit seiner `Address` und seinem Rechteck auf dem Bildschirm.

```cpp
constexpr int kItemContainerInventoryId = 10004;   // noch kein Name PSDK_INVENTORY_ID_*

// Fragen Sie alle paar hundert ms an, solange Sie zeichnen, nicht in jedem Frame; ein vollständiger Scan(-1), den Sie ohnehin ausführen, liest sie ebenfalls.
if (now - lastChestScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kItemContainerInventoryId);   // asynchron: das Ergebnis kommt ein oder zwei Frames später
    lastChestScan = now;
}
PluginSDK::InventorySnapshot chest = ctx()->Inventory.ReadSnapshot(kItemContainerInventoryId);
if (chest.Ready && chest.Value.Grid.Valid) {
    for (const auto& item : chest.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: das Rechteck des Items auf dem Bildschirm
    }
}
```

Vertragsdetails:

- **Nur per ID.** `Get(10004)`, `GetItems(10004)` und `ReadSnapshot(10004)` liefern sie; `GetAll()` listet sie nie auf (Plugins, die `GetAll()` durchlaufen, halten jedes Raster, das kein Spielerinventar ist, für einen geöffneten Truhen-Tab, und ein Ctrl+Klick im Fenster der Truhe nimmt das Item). Der Host liest das Fenster bei Ihrem `Scan(10004)` und, anders als beim NPC-Laden, bei jedem vollständigen Scan, solange das Fenster geöffnet ist, gleich wer diesen Scan angefordert hat (der Host selbst oder ein beliebiges Plugin); solange `10004` veröffentlicht ist, lesen auch Scans anderer Inventare es erneut. Wenn Sie selbst keine vollständigen Scans ausführen, rufen Sie `Scan(10004)` weiter auf (alle 250–1000 ms), solange Sie zeichnen.
- **Schließen des Fensters.** Nur ein Scan ändert das Ergebnis. Nachdem das Fenster geschlossen wurde, entfernt `Scan(10004)` oder ein vollständiger `Scan(-1)` die ID `10004`; ein Scan eines anderen Inventars behält das letzte Ergebnis für `Get` / `GetItems` bei, mit `Grid.Valid == false`, jedem `ScreenValid == false` und der eigenen `Address` des Inventars auf 0, und `ReadSnapshot(10004)` ist dann nicht `Ready`. Bis irgendein Scan läuft, bleibt das letzte Ergebnis genau so, wie es war, weiterhin `Grid.Valid`.
- **Jedes Item hat sein Rechteck.** Das Raster der Truhe ist gleichmäßig (12x12 bei War Spoils), daher ist `ScreenValid` bei jedem Item eines Ergebnisses `true`, dessen `Grid.Valid` `true` ist.
- **Mods.** `item.Address` funktioniert mit jedem `ReadItem*`-Aufruf und mit `ReadItemMods`. Verwerfen Sie, was Sie nach `item.Address` vorhalten, wenn `10004` verschwindet oder das Gebiet wechselt: Das Spiel verwendet Item-Adressen wieder.
- Dies ist ein Vertrag auf Datenebene (keine ABI-Änderung, das SDK bleibt v6). Ein älterer Host veröffentlicht die ID nie, und sein `GetName(10004)` liefert `"Inventory_10004"`; daran erkennt ein Plugin, auf welchem Host es läuft.

### Händler-Tabs — die reservierten IDs `10100+` (desktop 395+)

Die Tabs des eigenen Händlerladens des Spielers, des Fensters **"Manage Shop"** von Ange, dem Händler im Versteck des Spielers, werden als synthetisierte Inventare unter den reservierten IDs `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k` (`10100 + k`, k von 0 bis `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT - 1` = 63) veröffentlicht; `GetName()` liefert für jede davon `"MerchantTab"`. Ein geladener Tab bleibt lesbar, nachdem das Fenster geschlossen wurde, sodass ein Plugin die Angebote des Spielers mit ihren Preisen und Sperren (`ReadItemListing`, siehe unten) anzeigen kann, ohne mit der Maus über ein Item zu fahren.

```cpp
// Fragen Sie alle 250-1000 ms an, solange Sie die Tabs anzeigen, nicht in jedem Frame.
if (now - lastMerchantScan >= std::chrono::milliseconds(500)) {
    ctx()->Inventory.ScanMerchantTabs();   // asynchron: die Ergebnisse kommen ein oder zwei Frames später
    lastMerchantScan = now;
}
for (int k = 0; k < PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT; ++k) {
    const int id = PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k;   // k ist nicht die Nummer des Tabs auf dem Bildschirm
    PluginSDK::InventorySnapshot tab = ctx()->Inventory.ReadSnapshot(id);
    if (!tab.Ready) continue;                      // nicht geladen oder in den letzten 5 s nicht angefragt
    if (tab.ScanStamp == lastStamp[k]) continue;   // nichts Neues, seit Sie diesen Tab zuletzt gelesen haben
    lastStamp[k] = tab.ScanStamp;
    for (const auto& item : tab.Value.Items) {
        // Jetzt lesen, mit der Adresse aus diesem Scan: Das Spiel ersetzt die Entity eines
        // angebotenen Items, wann immer sich sein Angebot ändert.
        PluginSDK::ItemListing listing = ctx()->Inventory.ReadItemListing(item.Address);
        // Das Ergebnis nach (id, item.SlotX, item.SlotY, item.Path) ablegen, nie nach item.Address.
        // item.ScreenValid: item.ScreenX / ScreenY / ScreenW / ScreenH, solange dieser Tab auf dem Bildschirm ist
    }
}
```

Vertragsdetails:

- **Nur per ID, auf Anfrage.** `Scan(id)`, `Get`, `GetItems` und `ReadSnapshot` nehmen die Händler-IDs an; `GetAll()` listet sie nie auf. Ein Ctrl+Klick auf ein angebotenes Item nimmt es aus dem Laden, behandeln Sie einen Händler-Tab daher nie als Truhe. `PluginSDK::IsMerchantTabInventoryId(id)` erkennt den Bereich.
- **Nur im eigenen Versteck, nur Tabs, die der Spieler gezeigt hat.** Das Spiel lädt die Items eines Tabs, wenn der Spieler diesen Tab nach dem Betreten des Verstecks zum ersten Mal im Fenster Manage Shop zeigt; bis dahin fehlt der Tab, er ist nicht leer. Bitten Sie den Spieler, Manage Shop zu öffnen und jeden Tab einmal anzuklicken. Verlässt der Spieler das Versteck, verschwinden alle Tabs, und nach der Rückkehr muss jeder erneut gezeigt werden. Ein geladener Tab bleibt bei geschlossenem Fenster lesbar.
- **Die Zahl k ist nicht die Nummer des Tabs auf dem Bildschirm**, und die IDs sagen nichts über die Reihenfolge der Tabs dort. Prüfen Sie den ganzen Bereich, wie oben.
- **Weiter anfragen.** Ein Tab wird nur veröffentlicht, solange ein Plugin in den letzten 5 Sekunden nach Händler-Tabs gefragt hat, und jede Veröffentlichung liest den Tab neu: Das Spiel kann die Entity eines angebotenen Items auch bei geschlossenem Fenster ersetzen. Ein Ergebnis, das älter als 5 Sekunden ist, fehlt für `Get`, `GetItems` und `ReadSnapshot`, auch wenn kein Scan mehr läuft. Fragen Sie daher alle 250–1000 ms weiter an, solange Sie die Tabs anzeigen.
- **Mehrere Tabs: `ScanMerchantTabs()`.** `ScanMerchantTabs()` ist der einzige Weg, mehrere Tabs veröffentlicht zu halten: Es fragt nach der ersten ID, was dem Host sagt, dass ein Plugin die Händler-Tabs will, und dann nach einem vollständigen Scan, der jeden geladenen Tab liest. Ein `Scan(id)` einer einzelnen Händler-ID liest nur diesen Tab, und die anderen Tabs fallen innerhalb von 5 Sekunden weg; nutzen Sie ihn nur in einem Plugin, das einen einzigen Tab zeigt, den es bereits als `Ready` gesehen hat. Zwei `Scan(id)`-Anfragen im selben Frame ersetzen einander (Hosts vor Desktop 426 halten nur eine ausstehende Anfrage), daher liest `Scan(10100); Scan(10101);` nur `10101`. Fragen Sie die 64 IDs nicht mit `Scan(id)` ab, eine pro Frame, um die geladenen Tabs zu finden: Jeder Scan durchläuft den gesamten UI-Baum des Spiels.
- **Item-Adressen ändern sich.** Das Spiel ersetzt die Entity eines angebotenen Items, wann immer es das Angebot aktualisiert (das Item eingestellt, seine kurze Bearbeitungsfrist vorbei, seine Sperre vorbei). Legen Sie Gespeichertes nach Tab-ID + `SlotX` / `SlotY` + `Path` ab, nie nach `Address`, und übergeben Sie `ReadItemListing`, `ReadItemGrantedSkills` und den anderen `ReadItem*`-Aufrufen nur eine `Address` aus einem Scan der letzten Sekunde.
- **Rechtecke nur auf dem Bildschirm.** `Grid.Valid` und bei jedem Item `ScreenValid` mit `ScreenX` / `ScreenY` / `ScreenW` / `ScreenH` sind nur gesetzt, solange das Raster dieses Tabs auf dem Bildschirm ist. Die Zellen dieses Rasters sind nicht unbedingt quadratisch: Verwenden Sie das eigene Rechteck des Items, nicht `Grid.CellSize`.
- Dies ist ein Vertrag auf Datenebene für die IDs (keine ABI-Änderung, das SDK bleibt v6). Ein älterer Host veröffentlicht sie nie, und sein `GetName(10100)` liefert `"Inventory_10100"`. Hosts vor diesen IDs listeten die geladenen Tabs in `GetAll()` unter negativen IDs: Verlassen Sie sich nicht darauf.

### Ein Angebot lesen (`ReadItemListing`) (desktop 395+)

`ReadItemListing(item)` liest das Angebot eines Items aus dem Spiel: die Notiz darauf, den Preis in dieser Notiz und den Sperrzustand des Items. Jeder Aufruf liest das Spiel neu (nichts wird zwischengespeichert), von jedem Thread aus. `item` ist die `Address` eines Inventar-Items aus einem Scan der letzten Sekunde oder ein WorldItem auf dem Boden.

```cpp
PluginSDK::ItemListing l = ctx()->Inventory.ReadItemListing(item.Address);
if (!l.Supported) {
    // Ein älterer Host: Den Aufruf gibt es dort nicht.
} else if (l.Status == 1) {
    if (l.HasPrice) {
        // "~b/o 75 divine": l.PriceKind == PSDK_LISTING_PRICE_BO, l.Amount == 75.0, l.Currency == "divine"
    }
    if (l.Locked) {
        // Das Spiel zeigt das Vorhängeschloss. l.LockUntilUnix schätzt, wann es verschwindet.
    }
} else if (l.Status == -2) {
    // Der Host kann den Spielspeicher gerade nicht lesen: später erneut fragen.
}
```

| `ItemListing`-Feld | Bedeutung |
|---|---|
| `Supported` | `false` auf einem Host, der älter als dieser Aufruf ist (`HasItemListing()` sagt es vorab) |
| `Status` | `1` gelesen (auch ein Item ohne Notiz); `-1` nicht lesbar (kein Item mehr an der Adresse oder ein Wert, dem der Host nicht traut); `-2` der Host kann den Spielspeicher gerade nicht lesen (kein Spiel oder noch keine Spieldaten für diese Spielversion): später erneut fragen. Die übrigen Felder sind nur bei `1` gefüllt |
| `HasNote` / `Note` | Das Item trägt eine Notiz; `Note` ist die ganze Notiz, UTF-8 |
| `PriceKind` | Das erste Wort der Notiz, ohne Beachtung der Groß-/Kleinschreibung: `PSDK_LISTING_PRICE_BO` (`~b/o`), `PSDK_LISTING_PRICE_PRICE` (`~price`), `PSDK_LISTING_PRICE_ABO` (`~a/b/o`), `PSDK_LISTING_PRICE_EABO` (`=a/b/o`), `PSDK_LISTING_PRICE_SKIP` (`~skip`, nie ein Preis), `PSDK_LISTING_PRICE_NONE` (keine Notiz oder ein anderes Wort) |
| `HasPrice` / `Amount` / `Currency` | Die Notiz enthält einen Preis: `Amount` ist größer als 0 und nicht immer ganzzahlig (`5.5`, `1/2` = 0.5); `Currency` ist der Währungscode, wie die Notiz ihn schreibt (siehe unten) |
| `Locked` / `LockUntilUnix` | Das Spiel zeigt das Vorhängeschloss am Item; `LockUntilUnix` ist das Ende der Sperre in Unix-Sekunden (0 = keine), eine Schätzung (siehe unten) |
| `EditGrace` | Das Spiel markiert das Angebot als in seiner kurzen Bearbeitungsfrist nach einer Preisänderung, bevor die Sperre beginnt |
| `Secured` | Das Spiel markiert das Angebot als von einem Käufer gesichert |
| `CannotRemove` | Das Spiel markiert das Angebot als eines, das der Verkäufer gerade nicht herausnehmen kann |

- **Das Ende der Sperre ist eine Schätzung.** `Locked` spiegelt das Vorhängeschloss des Spiels. Der Server des Spiels hebt die Sperre mit einer Aktualisierung auf, manchmal früher als `LockUntilUnix`; `Locked` mit einem bereits vergangenen Ende bedeutet, dass diese Aktualisierung noch nicht angekommen ist. Lesen Sie das Angebot nach dem nächsten Scan erneut, statt sekundengenau herunterzuzählen.
- **`EditGrace`, `Secured` und `CannotRemove`** spiegeln Markierungen, die das Spiel am Angebot führt. Zeigen Sie sie als Hinweise des Spiels: Ob das Spiel den Spieler ein Item neu bepreisen oder herausnehmen lässt, entscheidet das Spiel.
- **Währungscodes.** `Currency` ist der Code, wie die Notiz ihn schreibt, zum Beispiel `"divine"`: Vergleichen Sie Zeichenketten, eine numerische Währungs-ID gibt es nicht. Eine von Hand getippte Notiz kann jedes Wort aus 1 bis 31 ASCII-Zeichen nennen, behandeln Sie einen Code, den Sie nicht kennen, daher als unbekannt. Die Codes der Preisliste des Spiels zum Zeitpunkt des Schreibens, in ihrer Reihenfolge:

| Code | Währung |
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

- **Der rohe Aufruf.** `HostAbi::read_item_listing(item, &abi, note, note_size)`: Setzen Sie zuerst `abi.size_bytes = sizeof(ItemListingAbi)`; der Host füllt höchstens so viele Bytes, schreibt die Zahl der gefüllten Bytes zurück in `size_bytes` und lässt die Bytes danach unberührt. Die Notiz kommt NUL-terminiert und an einer Zeichengrenze gekürzt, damit sie passt; ein NULL-`note` oder ein `note_size` von 0 fragt nur nach `abi.note_bytes`, der vollen Länge der Notiz. Der Aufruf liefert `Status` wie oben und `0`, wenn `abi` NULL ist oder sein `size_bytes` `flags` nicht abdeckt. `ReadItemListing` erledigt all das für Sie und fragt erneut, wenn eine Notiz nicht in 1 KiB passt.

### Skills, die ein Item gewährt (`ReadItemGrantedSkills`) (desktop 395+)

Manche Items gewähren einen Skill: ein Amulett, das einen von mehreren Skills ausgewürfelt hat, ein Stab, ein Zepter. `ReadItemMods` zeigt die Mod dahinter, nicht den Skill. `ReadItemGrantedSkills(item)` listet die Skills selbst, jeden mit der Stufe seines Gems, für jedes Item: ausgerüstet, im Rucksack oder in einem Truhen-Tab, in einem Händler-Tab oder auf dem Boden (ein WorldItem).

```cpp
PluginSDK::GrantedSkillList g = ctx()->Inventory.ReadItemGrantedSkills(item.Address);
if (g.Supported && g.Status > 0) {
    for (const PluginSDK::GrantedSkill& s : g.Skills) {
        // s.Name:  der Name des Gems in der Sprache des Spiels, UTF-8 (meist der Name des Skills)
        // s.Path:  sein Metadaten-Pfad, "Metadata/Items/Gems/SkillGem..." (ohne Groß-/Kleinschreibung vergleichen)
        // s.Level: 1-40, oder -1, wenn nicht lesbar
    }
}
```

- `Status`: die Zahl der Skills (`Skills` enthält sie, in der Reihenfolge des Items); `0` das Item gewährt keinen (ein Gürtel, die meisten Items); `-1` nicht lesbar; `-2` der Host kann den Spielspeicher gerade nicht lesen: später erneut fragen. `Supported` ist `false` auf einem Host, der älter als dieser Aufruf ist (`HasGrantedSkills()` sagt es vorab).
- `Name` ist der Name des Gems, meist der des Skills; er kann kürzer sein als der eigene Name des Skills (zum Beispiel "Skeletal Warrior" eines Zepters für den Skill "Skeletal Warrior Minion"). Er kommt in der Sprache des Spiels (siehe "Lokalisierter Item-Text" unten); als Schlüssel, der sich mit der Sprache nicht ändert, verwenden Sie `Path` und vergleichen ohne Beachtung der Groß-/Kleinschreibung (das Spiel schreibt manche Pfade mit kleingeschriebenem `items`).
- `Level` ist -1, wenn der Host sie nicht lesen kann; der Rest des Eintrags gilt trotzdem.
- `GemEntity`, die Entity des Gems, ändert sich, wann immer das Spiel das Item neu sendet, wie `item.Address`: Behalten Sie sie nicht.
- Jeder Aufruf liest das Spiel neu: Lesen Sie die Skills eines Items einmal (bei einem Händler-Tab einmal pro neuem Scan), nicht in jedem Frame.
- **Der rohe Aufruf.** `HostAbi::enumerate_item_granted_skills(item, cb, userdata)` besucht ein `GrantedSkillAbi` pro Skill (seine Zeichenketten gelten nur während des Callbacks; `cb` liefert 0, um anzuhalten; ein NULL-`cb` zählt nur) und liefert die Zahl der besuchten oder -1 / -2 wie oben.

### Das Fenster "The Well of Souls" (`ReadUnveilOptions`) (desktop 396+)

The Well of Souls ist das Fenster, in dem die noch nicht enthüllte Mod eines Items enthüllt wird: Der Spieler legt das Item in den Slot des Brunnens und drückt Reveal, das Spiel bietet drei Mods an, und der Spieler klickt eine davon an und drückt Confirm. Der Text auf dem Bildschirm nennt kein Tier. `ReadUnveilOptions()` listet die Angebote auf dem Bildschirm, jedes mit seiner Mods.dat-Zeile, seinen ausgewürfelten Werten und seinem Tier für das Item im Slot, nummeriert wie im erweiterten Tooltip des Spiels. Jeder Aufruf liest das Spiel neu (nichts wird zwischengespeichert), von jedem Thread aus.

```cpp
// Solange das Fenster offen ist: einige Male pro Sekunde, nicht in jedem Frame.
if (now - lastWellRead >= std::chrono::milliseconds(250)) {
    lastWellRead = now;
    PluginSDK::UnveilOptionList offers = ctx()->Inventory.ReadUnveilOptions();
    if (offers.Supported && offers.Status > 0) {
        for (const PluginSDK::UnveilOption& o : offers.Options) {
            // o.Index: die Optionsnummer des Spiels (0, 1, 2 in Anzeigereihenfolge); o.Selected: das angeklickte Angebot
            // o.Id / o.Hash32 / o.Level / o.GenerationType (1 Präfix, 2 Suffix): seine Mods.dat-Zeile
            // o.Tier von o.TierCount: 1 = das beste für die Klasse des Items im Slot; 0 = kein Tier
            // o.ItemEntity: das Item im Slot
            std::string line = std::to_string(o.Index) + " " + o.Id + " T" + std::to_string(o.Tier);
            for (int32_t v : o.Values) line += " " + std::to_string(v);   // die rohen ausgewürfelten Werte
            ctx()->Log.Info(line.c_str());   // "0 LocalAddedLightningDamageTwoHand6 T5 3 97" auf einer Armbrust
        }
    }
}
```

Vertragsdetails:

- **Nur die Angebote auf dem Bildschirm.** `Status`: die Zahl der Angebote (`Options` enthält sie in der Optionsreihenfolge des Spiels); `0` keine auf dem Bildschirm (das Fenster ist geschlossen, offen, aber noch nicht enthüllt, oder nicht gefunden); `-1` nicht lesbar (ein Wert, dem der Host nicht traut; nie eine Teilliste); `-2` der Host kann den Spielspeicher gerade nicht lesen (kein Spiel oder noch keine Spieldaten für diese Spielversion): später erneut fragen. Ein `-1` kann vorübergehend sein (ein Lesen, das mit Reveal, einem Neuwurf oder einem Klick zusammenfällt): Behalten Sie die letzte gute Liste und fragen Sie bei der nächsten Abfrage erneut. `Supported` ist `false` auf einem Host, der älter als dieser Aufruf ist (`HasUnveilOptions()` sagt es vorab). Das Spiel behält die letzten Angebote im Speicher, nachdem das Fenster geschlossen wurde und vor dem nächsten Reveal; der Aufruf meldet sie nie.
- **Fragen Sie ab, solange das Fenster offen ist**, höchstens einige Male pro Sekunde (alle 250–500 ms), nicht in jedem Frame. Während der Enthüllungsanimation erscheinen die Angebote eines nach dem anderen, daher kann ihre Zahl über einige Aufrufe von 1 auf 3 steigen. Jeder Aufruf durchsucht die UI des Spiels ab ihrer Wurzel, wie `FindElements` ab der Wurzel, fragen Sie also nur dort ab, wo der Brunnen offen sein kann, und möglichst nicht in jedem Frame aus `DrawUI`.
- **Erkennen Sie ein Angebot an `Index`** (und `Hash32`), nie an einer Adresse: Das Spiel baut bei jedem Reveal neue Angebotselemente, und demselben Item werden wieder dieselben Mods angeboten. `Selected` ist `true` beim Angebot, das der Spieler angeklickt hat (Confirm noch nicht gedrückt); höchstens ein Angebot ist ausgewählt.
- **Die Mod.** `Id`, `Hash32` und `Level` sind `Id` (ASCII), `HASH32` und `Level` ihrer Mods.dat-Zeile: Vergleichen Sie nach `Hash32` oder `Id`, nie nach dem Text auf dem Bildschirm. `GenerationType` ist 1 für ein Präfix, 2 für ein Suffix oder 3 (Mods.dat-GenerationType 3); eine Mod jedes anderen Typs lässt den ganzen Aufruf `-1` liefern. `AffixName` ist der Affixname in der Sprache des Spiels, UTF-8 (siehe "Lokalisierter Item-Text" unten).
- **`Tier`** ist die Zahl, die der erweiterte Item-Tooltip des Spiels (Alt) für diese Mod auf diesem Item zeigt, 1 = das beste, aus POEFixers Mod-Katalog pro Klasse für die Klasse des Items im Slot; `TierCount` ist die Zahl der Tiers, die die Mod in dieser Klasse hat. `0` (mit `TierCount` 0) bedeutet kein Tier: eine Mod ohne Tiers (die Lich-Mods von Amanamu, Ulaman und Kurgal haben eine einzige Zeile pro Stat), eine Mod, die der Katalog für diese Klasse nicht führt, oder kein gelesenes Item im Slot. Nach einem Spielpatch ist das Tier so aktuell wie der Mod-Katalog des Hosts.
- **`Values`** sind die ausgewürfelten rohen Stat-Werte der Mod in der Reihenfolge ihrer Stats (höchstens 8), so wie `ReadItemMods` die Mods eines Items liefert: "Adds 3 to 97 Lightning Damage" ist `{3, 97}`; einige Stats werden auf dem Bildschirm skaliert, zum Beispiel ist +1,56 % kritische Trefferchance `156`.
- **Das Item im Slot.** `ItemEntity` (bei jedem Angebot gleich) ist das Item im Slot des Brunnens, oder 0, wenn der Host es nicht lesen konnte (jedes `Tier` ist dann 0). Übergeben Sie es an `ReadItemMods`, `ReadItemPath` oder jeden anderen `ReadItem*`-Aufruf; das Spiel sendet das Item neu, solange das Fenster offen ist, nehmen Sie es also aus dem letzten Aufruf und behalten Sie es nicht. Der Slot ist auch ein Inventar, das mit dem Namen `Unveiling1`: Finden Sie seine ID in `GetAll()` über `GetName(inv.InventoryId)` (34 im aktuellen Spiel; Inventar-IDs des Spiels können sich mit einem Patch ändern, suchen Sie es also nach dem Namen), dann `Scan(id)` und ein oder zwei Frames später `GetItems(id)` / `ReadSnapshot(id)` (rufen Sie `Scan(id)` weiter auf, solange Sie es lesen). Das funktioniert auch vor Reveal und nachdem das Fenster geschlossen wurde: Das Item bleibt im Slot. Die noch nicht enthüllte Mod des Items liest sich über `ReadItemMods` als die Mods.dat-Zeile `VeiledPrefix` oder `VeiledSuffix`.
- **Der rohe Aufruf.** `HostAbi::enumerate_unveil_options(cb, userdata)` besucht ein `UnveilOptionAbi` pro Angebot, in der Optionsreihenfolge des Spiels (seine Zeichenketten gelten nur während des Callbacks; `cb` liefert 0, um anzuhalten; ein NULL-`cb` zählt nur), und liefert die Zahl der besuchten oder 0 / -1 / -2 wie oben. Anders als die anderen Visitor-Structs darf `UnveilOptionAbi` an seinem Ende wachsen: Sein erstes Feld, `size_bytes`, ist die Größe der Struct des Hosts, und ein Feld ist nur vorhanden, wenn es ganz innerhalb von `size_bytes` liegt. `ReadUnveilOptions` erledigt das für Sie: Auf einem älteren Host behalten die Felder hinter seiner Struct ihre Standardwerte.

### Item-Mods: zwei APIs, zwei Reichweiten

`ComponentsService::ReadMods(addr)` liefert nur zusammenfassende Flags (`IsCorrupted`, `IsRelic`, `IsSplit`, `IsMirrored`, `IsSynthesised`, `IsIdentified`, `Rarity`, `ItemLevel`, `RequiredLevel`, `CraftedModCount`). Die einzelnen Mod-Listen pro Art sind **nicht** enthalten.

Für das vollständige Bild (Zusammenfassung + Mod-Listen) verwenden Sie `InventoryService::ReadItemMods(entityAddr)`:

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

Weitere direkte Reads pro Entity (günstiger als ein erneuter Scan, wenn Sie bereits eine Item-Adresse halten):

```cpp
int          rarity = ctx()->Inventory.ReadItemRarity(item.Address);
int          stack  = ctx()->Inventory.ReadItemStackCount(item.Address);
std::string  base   = ctx()->Inventory.ReadItemBaseTypeName(item.Address);
std::string  uniq   = ctx()->Inventory.ReadItemUniqueName(item.Address);
std::string  path   = ctx()->Inventory.ReadItemPath(item.Address);
```

**Bodengegenstände über die Inventory-API.** Alle fünf `Inventory.ReadItem*`-Reads oben (und `ReadItemMods`) akzeptieren SOWOHL Inventar-Item-Adressen ALS AUCH WorldItem-Container-Adressen. Container-Adressen werden vor dem Lesen automatisch zum inneren Item aufgelöst, sodass derselbe Plugin-Code-Pfad sowohl für Items in Taschen als auch für Items auf dem Boden funktioniert:

```cpp
// `addr` kann entweder eine Inventar-Item-Adresse oder ein WorldItem-Container sein.
PluginSDK::ItemMods im = ctx()->Inventory.ReadItemMods(addr);
int          rarity   = ctx()->Inventory.ReadItemRarity(addr);
std::string  baseName = ctx()->Inventory.ReadItemBaseTypeName(addr);
```

Wenn Sie die Komponenten-Adressen des inneren Items direkt benötigen (z. B. um `ctx()->Components.ReadStack(...)` aufzurufen oder Sockets zu durchlaufen), verwenden Sie stattdessen `Entities.GetWorldItemInner` aus Abschnitt 7.

**Mod-Text im Spielstil + Basis- und aggregierte Stats (v6, 2026-06-24).** Formatieren Sie einen beliebigen Stat-Schlüssel in denselben Text, den der Spieltooltip anzeigt, und lesen Sie die defensiven Basiswerte eines Items sowie aggregierte Karten-/Wegstein-Eigenschaften:

```cpp
// Einen Mod so darstellen, wie das Spiel es tut ("19% increased Monster Damage").
for (const auto& m : im.ExplicitMods) {
    std::string text = ctx()->Inventory.FormatStat(m.StatKey, m.Value0, m.Value1);
    if (!text.empty()) { /* draw `text` */ }
}

// Defensive Basiswerte des Items. EnergyShield ist der im Spiel angezeigte (berechnete) Wert;
// Ward/Armour/Evasion sind die Basiswerte des Items. Valid == false, wenn das Item
// keine Armour-Komponente hat (Währung, Gems, Schmuck, Wegsteine, ...).
PluginSDK::ItemBaseStats bs = ctx()->Inventory.ReadItemBaseStats(item.Address);
if (bs.Valid) { /* bs.EnergyShield, bs.Ward, bs.Armour, bs.Evasion */ }

// Aggregierte Stats nach Stat-ID — z. B. Item-Seltenheit eines Wegsteins (8103),
// Packungsgröße (8104), Monster-Seltenheit (8105), Monster-Effektivität (8106),
// Wegstein-Dropp-Chance (8107).
for (const auto& [statId, value] : ctx()->Inventory.ReadItemAggregatedStats(item.Address)) {
    // statId selbst einer Beschriftung zuordnen; Werte sind vorzeichenbehaftete Prozentwerte
}
```

`FormatStat` verwendet den `.csd`-Stat-Beschreibungssatz des Hosts (wird beim ersten Aufruf heruntergeladen) und gibt daher einen leeren String zurück, bis diese Daten bereit sind — greifen Sie in diesem Fall auf die rohen `Mod`-Felder zurück. `ReadItemBaseStats` / `ReadItemAggregatedStats` akzeptieren jeweils Inventar-Item- ODER WorldItem-Container-Adressen. Übergeben Sie die Werte so, wie `Mod` sie enthält: Der Text zeigt jede Zahl in der Einheit, die das Spiel anzeigt (1746 von `base_life_regeneration_rate_per_minute` ergibt `29.1 Life Regeneration per second`).

**Lokalisierter Item-Text (Host 347+).** Namen von Basistypen und Mods kommen in der Sprache des Spielclients als UTF-8: `InventoryItem.BaseTypeName`, `ReadItemBaseTypeName`, `Mod.AffixName`, `Base.BaseTypeName`, `Flask.BaseType`, `Charm.BaseType` und `MonsterMod.Name`; auch `Player.Name` ist UTF-8. Auf einem koreanischen Client heißt ein Seal Relic `인장 유물`, nicht `Seal Relic`. Hosts vor 347 haben jedes Nicht-ASCII-Zeichen in `?` umgewandelt (`?? ??`). `InventoryItem.UniqueName` und `ReadItemUniqueName` sind in jeder Spielsprache englisch: der eigene Name eines Uniques (ein nicht identifiziertes wird nach seiner Grafik benannt) oder der Zufallsname eines identifizierten seltenen Items; ein Name dort beweist also kein Unique. `Flask.Name` und `Charm.Name` enthalten diesen Namen, wenn das Item einen hat, sonst den lokalisierten Basistyp. `Path`, `Mod.Name`, `Mod.StatKey` und `Mod.Id` bleiben ASCII-Bezeichner. Vergleichen Sie diese Strings Byte für Byte oder ohne Beachtung der Groß-/Kleinschreibung nur für ASCII-Zeichen: `std::tolower` auf einem einfachen `char` kann kein UTF-8 verarbeiten. `Ui.FindPanelByStringId` vergleicht ebenfalls eine UTF-8-ID, in derselben Form, die `Ui.GetText` / `Ui.GetStringId` liefern.

`FormatStat` liefert immer Englisch. `FormatStatLocalized` liefert denselben Text in einer Spielsprache Ihrer Wahl, sodass ein Plugin mit dem abgleichen kann, was der Spieler im Spiel sieht:

```cpp
// "Korean", "Russian", "Simplified Chinese", ... oder "ko", "ru", "zh-CN", ...
bool pending = false;
std::string ko = ctx()->Inventory.FormatStatLocalized(m.StatKey, m.Value0, m.Value1, "Korean", &pending);
if (pending) {
    // Der Host lädt diese Sprache noch: in einem späteren Frame erneut anfragen, das leere Ergebnis nicht cachen.
} else if (ko.empty()) {
    // Kein Text: unbekannte Sprache oder unbekannter Stat, ein Host, dessen .csd-Satz nicht geladen werden konnte, oder ein Host vor 347.
}
```

Sprachen: `English`, `French`, `German`, `Portuguese`, `Russian`, `Thai`, `Traditional Chinese`, `Simplified Chinese`, `Spanish`, `Korean`, `Japanese` (Groß-/Kleinschreibung egal) oder die Kurzcodes `en`, `fr`, `de`, `pt`/`pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko`, `ja`. `nullptr`, `""` und `"English"` liefern den Text von `FormatStat`. Die erste Anfrage für eine Sprache parst diese Sprache, sobald der `.csd`-Satz des Hosts geladen ist, im Hintergrund in deutlich unter einer Sekunde; bis dahin liefert der Aufruf einen leeren String und setzt `pending`. Der Host nimmt den Text aus den `.csd`-Dateien, die er ohnehin herunterlädt und die jede Sprache enthalten, daher wird nichts zusätzlich heruntergeladen. Ein Stat, den das Spiel nie übersetzt hat, behält seinen englischen Text, wie im Spiel; ein Host, der seine `stat_descriptions.csd` nicht lesen kann, liefert jeden Stat auf Englisch. Ab desktop 371 ist die Sprache des Clients `ctx()->Lang.GameLanguage().csdName` (§5, „Programm- und Spielsprache"). Ein älterer Host erkennt sie nicht: Übergeben Sie die Sprache, die Sie brauchen. Ein Plugin, das zum Beispiel bereits die Beschriftung Highlight Items erkennt, weiß, welche Sprache der Client verwendet.

### Kolben & Talismane

`ctx()->Flasks` ist eine Komfortsicht auf den Kolbengürtel (`Inventory[12]`): Sie bündelt Ladungen, aktiven Zustand und Kosten pro Verwendung jedes Kolbens bzw. Talismans, sodass Sie die Charges-Komponente, die Buffs des Spielers und das Inventarraster nicht selbst zusammensetzen müssen.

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

`GetFlask(slot)` / `GetCharm(slot)` liefern `std::nullopt`, wenn der Slot außerhalb des Bereichs liegt oder man nicht im Spiel ist; ein vorhandener, aber leerer Slot liefert einen Wert mit `Valid == false`. `AllFlasks()` / `AllCharms()` liefern immer `FlaskSlotCount()` / `CharmSlotCount()` Einträge (2 / 3 in POE2), auch die leeren, sodass Sie nach Gürtelposition indizieren können.

| `Flask`-Feld | Bedeutung |
|---|---|
| `ChargesCurrent`  | Aktuell gespeicherte Ladungen |
| `PerUseBase`      | Ladungen, die eine einzelne Verwendung kostet (roh) |
| `PerUseEffective` | `PerUseBase` nach den eigenen Mods „increased charges used" des Kolbens |
| `Usable`          | `PerUseBase > 0 && ChargesCurrent >= PerUseEffective` |
| `Active`          | Der Buff des Kolbens ist gerade aktiv (aus den Buffs des Spielers) |
| `IsLife` / `IsMana` | Kolbentyp (beide false = ein künftiger Nutzkolben) |
| `Name` / `BaseType` / `Path` | Anzeigename (Unique → Basistyp als Fallback), Basistyp, Metadatenpfad |
| `EntityAddress`   | Item-Entity – an `ReadItemMods` für die Mod-Liste übergeben |
| `ModCount`        | Hinweis, wie viele Mods das Item trägt |

`Charm` hat dieselben Felder, jedoch ohne `PerUseEffective`, `Usable`, `IsLife`, `IsMana`.

**Die Mod-Liste lesen.** Mods von Kolben und Talismanen sind nicht inline enthalten – `ModCount` ist nur ein Hinweis. Für die tatsächlichen Affixe übergeben Sie `EntityAddress` an den Inventar-Mod-Reader aus dem vorigen Unterabschnitt:

```cpp
if (auto f = ctx()->Flasks.GetFlask(0); f && f->Valid) {
    PluginSDK::ItemMods mods = ctx()->Inventory.ReadItemMods(f->EntityAddress);
    for (const auto& m : mods.ExplicitMods) { /* m.AffixName, m.StatKey, m.Value0 */ }
}
```

**Einschränkung.** `PerUseEffective` berücksichtigt nur die *eigenen* Mods „increased charges used" des Kolbens. Der spielerweite Passiv-Stat `flask_charges_used_positive_percentage` ist noch nicht eingerechnet, daher kann `PerUseEffective` zu niedrig ausfallen, wenn ein Passiv die verbrauchten Ladungen erhöht. `ChargesCurrent`, `Active` und die Mod-Liste sind exakt.

---

## 9. UI-Baum

Der UI-Baum des Spiels wird als `uintptr_t`-Element-Adressen offengelegt. Starten Sie an einer Wurzel, durchlaufen Sie die Kinder und lesen Sie Elementfelder.

Der saubere Weg, ein bekanntes Panel zu finden, ist sein Steuerelementname (siehe unten), der in jeder Client-Sprache gleich ist. `FindPanelByStringId` vergleicht stattdessen den lokalisierten Text, und zwar nur bei den direkten Kindern des Elternelements:

```cpp
uintptr_t gameUiRoot = ctx()->Ui.GetGameUiRoot();
auto shops = ctx()->Ui.FindElements(gameUiRoot, "NPCBuyWindow", PluginSDK::UiMatchKind::ControlName,
                                    /*maxDepth*/ 2, /*visibleOnly*/ true, /*maxResults*/ 1);
uintptr_t shopPanel = shops.empty() ? 0 : shops[0];
if (shopPanel) {
    // panel is on-screen
}
```

Manuelles Durchlaufen des Baums, wenn Sie den Namen nicht kennen:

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

`GetStringId` und `GetText` lesen dasselbe Feld: den angezeigten Text des Elements, als UTF-8 in der Sprache des Clients (`Highlight Items` auf einem englischen Client, `아이템 강조하기` auf einem koreanischen). Das ist kein sprachunabhängiger Identifikator: Eine ID, mit der Sie vergleichen, muss daher für jede Client-Sprache bekannt sein. Vergleichen Sie stattdessen den Steuerelementnamen des Elements (siehe unten), oder finden Sie es über seine Struktur.

> `ctx()->Sekhema.GetUiStringId()` liest ebenfalls dieses Feld, auf 255 Bytes gekürzt: `SekhemaHelper` liest damit die Zahlen des Trial-HUD. Verwenden Sie in einem neuen Plugin `GetText()`.

### Steuerelementnamen und Suche (`GetControlName`, `FindElements`)

Viele UI-Elemente tragen außerdem einen **Steuerelementnamen** (control name): den internen Namen des Elements in der Engine (`death_screen`, `respawn_button`, `NPCBuyWindow`), in jeder Client-Sprache gleich. Eine Schaltfläche hat meist einen Steuerelementnamen und keinen Text; ihr untergeordnetes Label hat den Text und keinen Steuerelementnamen. Elemente ohne Namen liefern `""`.

```cpp
std::string name = ctx()->Ui.GetControlName(element);   // "", wenn das Element keinen hat
```

`FindElements` sucht unterhalb einer Wurzel in Breitensuche (flachste Ebenen zuerst) nach Elementen, deren Steuerelementname dem Text gleicht (`UiMatchKind::ControlName`), mit ihm beginnt (`UiMatchKind::ControlNamePrefix`) oder deren lokalisierter Text ihm gleicht (`UiMatchKind::StringId`):

```cpp
using PluginSDK::UiMatchKind;
// root 0 = GetGameUiRoot(); visibleOnly: das Element und jeder Vorfahr bis zur Wurzel müssen sichtbar sein
auto screens = ctx()->Ui.FindElements(0, "death_screen", UiMatchKind::ControlName, /*maxDepth*/ 12,
                                      /*visibleOnly*/ true, /*maxResults*/ 1);
if (!screens.empty()) {
    auto buttons = ctx()->Ui.FindElements(screens[0], "respawn_at_checkpoint_button",
                                          UiMatchKind::ControlName, 8, true, 1);
    float x, y, w, h;
    if (!buttons.empty() && ctx()->Ui.ComputeScreenRect(buttons[0], x, y, w, h)) { /* click its centre */ }
}
```

Der Host begrenzt jeden Aufruf: `maxDepth` wird auf 32 gekappt, höchstens 4000 Elemente werden gelesen, höchstens 2048 Kinder pro Element werden betrachtet. `IsVisible()` prüft nur das eigene Flag des Elements; `FindElements(..., visibleOnly = true)` prüft die gesamte Vorfahrenkette. Suchen Sie ab der kleinsten Wurzel, die Sie kennen (einem Panel, das Sie einmal gefunden haben), und suchen Sie nicht in jedem Frame: Eine Suche über den ganzen Baum kostet einen Speicherlesezugriff pro Element. Steuerelementnamen ermittelt man live (ein UI-Dump von `GetControlName` pro Element); dass ein Name der Element-ID in den `.ui`-Dateien des Spiels entspricht, ist eine gute erste Vermutung, keine Regel. `HasControlNames()` / `HasFindElements()` sind false auf einem Host vor desktop 365, wo beide Aufrufe leere Ergebnisse liefern.

---

## 10. Rendering und Projektion

Drei Projektions-Helfer, zwei Koordinatensysteme.

**Perspektivisch (3D-Welt → Bildschirm)** – dieselbe Projektion, mit der das Spiel Dinge in der Welt zeichnet. Gut für Namensschilder, Debug-Marker, Zielindikatoren:

```cpp
float sx, sy;
if (ctx()->Render.WorldToScreen(e.WorldX, e.WorldY, e.WorldZ, sx, sy)) {
    ImGui::GetBackgroundDrawList()->AddCircleFilled({sx, sy}, 4.f, IM_COL32(255,0,0,255));
}
```

**Isometrisch (Grid → Minimap)** – für radarartige Overlays, die auf der großen oder kleinen Karte gezeichnet werden. Diese respektieren Zoom, Pan und Rotation der sichtbaren Karte:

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

Für gebündelte Mathematik (Funktionsaufrufe pro Entity vermeiden) holen Sie die Transformation einmal und führen die Projektion inline durch:

```cpp
PluginSDK::MapTransform t = ctx()->Render.GetLargeMapTransform();
if (t.IsVisible) {
    // dx = gx - t.PlayerGridX; dy = gy - t.PlayerGridY;
    // sx = t.CenterX + (dx - dy) * t.ScaleX;
    // sy = t.CenterY + ((z - snap.Player.TerrainHeight) * worldToGrid - (dx + dy)) * t.ScaleY;
}
// And ctx()->Render.GetMiniMapTransform() for the minimap.
```

Siehe `Plugins/Radar/src/Radar.cpp` für ein funktionierendes Radar, das vollständig auf diesen Aufrufen aufbaut.

---

## 11. Terrain und begehbares Grid

Das begehbare Grid ist eine 4-Bit-pro-Kachel-Bitmap, die angibt, welche Terrain-Zellen der Spieler betreten kann. Der Host aktualisiert es bei jedem Gebietswechsel; Plugins erhalten ein stabiles Handle, das überlebt, bis das Plugin es freigibt (via RAII).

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

`Width()` zählt Zellen, zwei pro Byte, daher ist eine Zeile `Width() / 2` Bytes lang. `HeightGridHandle` spiegelt die gleiche Form, hält aber ein `float` pro Kachel (`Data()` ist `const float*`, ergänzt um `ElementCount()` und `SizeBytes()`).

**Abonnieren Sie `OnAreaChange` nicht, um das Handle zu aktualisieren.** Das Event feuert, wenn der Host-Worker einen Gebietswechsel erkennt, aber das neue begehbare Grid ist möglicherweise noch nicht geparst – Sie würden für ein oder zwei Frames einen veralteten Zeiger halten. Pollen Sie stattdessen pro Frame in `DrawUI`:

```cpp
auto current = ctx()->Terrain.GetWalkableGrid();
if (current.Data() != m_walkable.Data()) {
    m_walkable = std::move(current);   // swap when the host re-parses
}
```

Das ist günstig (ein ABI-Aufruf plus ein Zeiger-Vergleich). Siehe `Plugins/Radar/src/Radar.cpp` für die produktive Version.

Weitere Terrain-Accessoren:

```cpp
bool  ok        = ctx()->Terrain.IsWalkable(gx, gy);
float worldZ    = ctx()->Terrain.GetTerrainHeight(gx, gy);
float worldToG  = ctx()->Terrain.GetWorldToGridConvertor();

ctx()->Terrain.EnumerateTgtLocations([](const PluginSDK::TgtLocation& loc) {
    // loc.Path, loc.TileX, loc.TileY, loc.X, loc.Y
    return true;  // continue
});
```

### Generierte Räume (`GetAreaRooms`)

Ein Gebiet wird aus Räumen (`.arm`-Dateien) zusammengesetzt. `GetAreaRooms()` listet die benannten Räume des aktuellen Gebiets auf – dieselbe Liste, gegen die das eingebaute Radar des Hosts seine Raumziele (`RoomPattern` in `Resources/radar/room_targets.json`) abgleicht –, mit den Grenzen und dem Mittelpunkt jedes Raums.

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

- Grid-Zellen sind die Einheiten von `IsWalkable`, des begehbaren Grids und der Grid-Positionen von Entities.
- `GridX` / `GridY` ist der Punkt, von dem die Raumziele des Radars ausgehen. Das Radar rastet ihn auf eine begehbare Zelle ein, bevor es einen Pfad zeichnet; der Mittelpunkt selbst kann unbegehbar sein, rasten Sie ihn daher auf dieselbe Weise ein, bevor Sie einen Pfad dorthin suchen.
- `IsWalkable(gx, gy)` liest das gepackte begehbare Grid auf Hosts, die `GetAreaRooms` haben (`Supported == true`), korrekt. Ältere Hosts lesen dort das falsche Byte; wenn Sie diese unterstützen müssen, dekodieren Sie `GetWalkableGrid()` wie oben gezeigt.
- `Matches(pattern)` wendet die `RoomPattern`-Regel des Radars an: Der ganze Name muss passen, die ASCII-Groß-/Kleinschreibung wird ignoriert, `*` passt auf eine beliebige Zeichenfolge, und es gibt keinen weiteren Platzhalter. `"*Ritual*"` passt auf `.../Rooms/Ritual_02.arm`; `"Ritual_02.arm"` nicht. Ein leeres Muster passt auf nichts.
- `Ready == false` außerhalb des Spiels, während des Ladens und solange der Host ein neues Gebiet noch einliest: Die Räume dieses Gebiets sind noch nicht bekannt. Verwenden Sie die Liste des vorherigen Gebiets nicht weiter; fragen Sie in einem späteren Frame erneut. Eine bereite Liste kann leer sein. `Supported == false` auf einem älteren Host.
- Räume ohne Ressourcenpfad werden nicht aufgeführt. Nicht jede Liga-Mechanik ist auf jeder Karte ein eigener Raum.

`GetAreaRooms()` kopiert jeden Raum (etwa 2 µs für ein typisches Gebiet mit 40 Räumen, etwa 10 µs für 200). Um nur dann zu kopieren, wenn sich die Liste ändert, behalten Sie das letzte Ergebnis und vergleichen dessen `Revision` mit `GetAreaRoomsRevision()`. Eine Revision ungleich null bezeichnet genau eine veröffentlichte Liste und kehrt, solange das Programm läuft, nie für eine andere Liste zurück; die Revision ist immer dann 0, wenn die Liste nicht bereit ist.

```cpp
// PluginSDK::AreaRooms m_rooms;  (a plugin member)
if (!m_rooms.Supported || ctx()->Terrain.GetAreaRoomsRevision() != m_rooms.Revision)
    m_rooms = ctx()->Terrain.GetAreaRooms();   // Ready, Revision, Rooms
```

---

## 12. Events

Abonnieren Sie vom Host emittierte Ereignisse. Jedes `Subscribe` liefert ein `Token`, das Sie später an `Unsubscribe` übergeben können. Solange Ihr Plugin aus ist, ruft der Host keinen seiner Callbacks auf, behält aber die Abonnements: Sobald Ihr nächstes `OnEnable` zurückgekehrt ist, kommen ihre Ereignisse wieder. Bestellen Sie deshalb in `OnDisable` ab, was Sie in `OnEnable` abonnieren. Bei einer Ereignisart, die Sie nie abbestellen (die beiden Attach-Ereignisse unten), beendet der Host das frühere Abonnement, wenn Ihr nächstes `OnEnable` diese Art erneut abonniert; kein Callback wird also verdoppelt. Das Entladen des Plugins beendet alles noch Ausstehende.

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

Die vier Event-Arten sind `AreaChange`, `Frame`, `GameAttached`, `GameDetached`. Es gibt zudem ein generisches `Subscribe(EventKind, callback)`, falls Sie lieber eine Dispatch-Tabelle aufbauen.

Der `const_cast` ist erforderlich, weil `Events` seine interne Token-Map mutiert. Die Basisklasse liefert `const Context*`, um versehentliches Mutieren anderer Services zu erschweren.

### Abonnements gruppieren

Wenn Ihr Plugin mehrere Abonnements besitzt, ist das Muster aus `ExamplePlugin` eine saubere Methode, Aktivieren und Deaktivieren symmetrisch zu halten – bündeln Sie Tokens und Zähler in ein einziges Status-Struct und leiten Sie alles über ein einziges `SubscribeAll/UnsubscribeAll`-Paar:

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

Siehe `Plugins/ExamplePlugin/examples/ExampleEvents.h` für das vollständige Muster.

---

## 13. OverlayService — Eingabeerfassung, Useless-Entities und der erweiterte Entity-Scan

`ctx()->Overlay` stellt drei pluginspezifische Anfragen bereit, die das Verhalten des gesamten Hosts ändern. Der Host speichert den Zustand pro Plugin, indiziert über Ihren `this`-Zeiger, und OR-aggregiert ihn mit den eigenen internen Flags des Hosts (Sichtbarkeit des Hauptmenüs, AutoCraft-Sperre, der eingebaute Entity-aus-Map-Picker des Hosts sowie die Anfragen aller anderen Plugins). Beim Deaktivieren oder Entladen des Plugins werden die Flags automatisch zurückgesetzt – ein abgestürztes oder fehlerhaftes Plugin kann das Overlay nicht dauerhaft in einem ungewöhnlichen Zustand feststecken.

### SetIncludeSleepingEntities

Standardmäßig blenden `EntitiesService.Enumerate` und `Snapshot.Entities` Entities mit `EntityState::Useless` aus (der „schlafende"-Filter des Hosts, der weit entfernte, inaktive Monster/NPCs/Truhen verwirft). Dadurch bleibt der Snapshot-Aufwand pro Frame begrenzt – ein typisches Gebiet enthält hunderte Useless-Entities, die das Plugin nicht interessieren.

Für Map-Picker-UIs und Debug-Viewer, die den vollständigen Entity-Pool des Gebiets benötigen (damit der Benutzer auf eine noch inaktive Entity klicken kann), schalten Sie den Filter ab:

```cpp
ctx()->Overlay.SetIncludeSleepingEntities(true);
// Jetzt sieht ctx()->Entities.Enumerate auch Useless-Entities (tote Monster,
// geöffnete Truhen, ...). Der Host liest dadurch NICHT weit entfernte Entities:
// dafür gibt es SetEntityScanFlags(EntityScan::IncludeSleeping) weiter unten.
```

Trotz ihres Namens lässt diese Anfrage nur Entities im Zustand `EntityState::Useless` wieder zu; sie erweitert nicht, was der Host liest. **Kosten:** ca. +5–15 % Snapshot-CPU pro Frame während der Aktivierung. Lassen Sie es AUS, sofern Sie es nicht benötigen.

### SetEntityScanFlags

Standardmäßig enthält die Entity-Liste des Hosts die Entities aus der Sammlung wacher Entities des Spiels (ungefähr die Netzwerkblase um den Spieler) ohne Dekorations-IDs (`>= 0x40000000`). `SetEntityScanFlags` erweitert, was der Host liest, für alle Plugins, solange irgendein Plugin es anfordert (desktop 365+; auf älteren Hosts ist `HasEntityScanFlags()` false und der Aufruf ein No-op):

```cpp
using PluginSDK::EntityScan;
ctx()->Overlay.SetEntityScanFlags(EntityScan::IncludeSleeping);  // + Sammlung schlafender Entities, Dekorations-IDs
ctx()->Overlay.SetEntityScanFlags(EntityScan::StashObjects);     // Truhenobjekt-Liste behalten (§6); impliziert IncludeSleeping
ctx()->Overlay.SetEntityScanFlags(0);                            // Anforderung zurücknehmen
```

- `IncludeSleeping`: Die Entity-Liste enthält zusätzlich die Sammlung schlafender Entities des Spiels (`Entity::IsSleeping == true`) und die Dekorations-IDs der Sammlung wacher Entities. Useless-Entities brauchen weiterhin `SetIncludeSleepingEntities(true)`.
- `StashObjects`: `GameService::EnumerateStashObjects` antwortet (sonst liefert es `std::nullopt`).
- Unbekannte Bits werden ignoriert. Jeder Aufruf ersetzt die vorherigen Flags dieses Plugins.

**Kosten:** Das Lesen der Sammlung schlafender Entities ist in dichten Gebieten der teuerste Teil des Entity-Durchlaufs des Hosts, und der Snapshot jedes Plugins wächst mit. Halten Sie die Flags nur, solange Sie sie brauchen (z. B. `StashObjects` in Städten und Verstecken), und nehmen Sie sie mit `SetEntityScanFlags(0)` zurück.

### SetWantsOverlayInput

Das Overlay-Fenster ist normalerweise **klickdurchlässig** (`WS_EX_TRANSPARENT`): Jeder Mausklick wird direkt an das darunterliegende Spiel weitergegeben. Dies ist der richtige Standard für rein lesende Overlays (Radar, Lebensbalken, DPS-Anzeigen) – der Spieler spielt weiter, ohne das Overlay zu bemerken.

Sobald Ihr Plugin möchte, dass der Benutzer **auf etwas innerhalb des Overlays klickt** – ein Popup bestätigt, eine Entity auf der Karte auswählt, einen Marker zieht – funktioniert dieser Standard nicht mehr. `SetWantsOverlayInput(true)` weist den Host an, Mausklicks dort zu empfangen, wo Ihre ImGui-Fenster sie abdecken:

```cpp
ctx()->Overlay.SetWantsOverlayInput(true);
// ...
// Wenn fertig (Benutzer hat ausgewählt, Popup geschlossen, Escape gedrückt):
ctx()->Overlay.SetWantsOverlayInput(false);
```

Die Pro-Frame-Logik des Hosts beansprucht Klicks NUR dort, wo sich der Cursor über einem sichtbaren ImGui-Fenster befindet – überall sonst bleibt die Klickdurchlässigkeit erhalten, sodass der Spieler sich weiterhin bewegen, angreifen und plündern kann.

**Reichweite (wichtig):**

- **Maustasten (LMB/RMB):** JA – durch dieses Flag gesteuert.
- **Mausposition / Hover:** Funktioniert IMMER, unabhängig vom Flag. Hover-Tooltips benötigen dieses Flag nicht.
- **Tastatur:** Erreicht das Plugin IMMER über den WindowProc des Hosts, unabhängig von diesem Flag. `ImGui::IsKeyPressed(ImGuiKey_Escape)` funktioniert in beiden Fällen.

### Hintergrund-Draw-List-Hinweis — LESEN SIE DIES für Map-Picker-Plugins

Wenn Sie klickbare Marker über `ImGui::GetBackgroundDrawList()` zeichnen (typisch für Radar-/Großkarten-Overlays), besitzt die Hintergrund-Draw-List kein darunterliegendes ImGui-Fenster. Der Hit-Test des Hosts durchläuft `ctx->Windows`, findet nichts unter dem Cursor und aktiviert die Klickdurchlässigkeit erneut – Ihre Marker sind sichtbar, aber nicht anklickbar.

Die Lösung: Öffnen Sie ein echtes ImGui-Fenster, das Ihren Picker-Bereich abdeckt, und platzieren Sie darin einen `ImGui::InvisibleButton`. Das Fenster ist das, was der Host per Hit-Test prüft; der InvisibleButton liefert Ihnen `ImGui::IsItemClicked()` zur Klick-Erkennung. Skizze:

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

// Marker über ImGui::GetForegroundDrawList() (oder GetWindowDrawList()) zeichnen:
ImDrawList* dl = ImGui::GetForegroundDrawList();
ctx()->Terrain.EnumerateTgtLocations([&](const auto& tgt) {
    float sx, sy;
    if (ctx()->Render.GridToLargeMap(tgt.X, tgt.Y, 0.f, sx, sy)) {
        ImVec2 mp = ImGui::GetMousePos();
        bool hovered = std::hypot(mp.x - sx, mp.y - sy) < 12.f;
        dl->AddCircleFilled({sx, sy}, 8.f, hovered ? 0xFF00FFFF : 0xFFFFFF00);
        if (clickedThisFrame && hovered) {
            // Benutzer hat diesen POI ausgewählt
        }
    }
    return true;
});
ImGui::End();
```

Kleinere Fenster, die nur den Picker-Bereich abdecken, funktionieren genauso – dem Host ist die Größe egal, er prüft nur, ob irgendein Fenster unter dem Cursor liegt.

### Anwendungsbeispiel — POI von der Karte hinzufügen

```cpp
class RadarPlugin : public PluginSDK::Plugin {
    bool m_pickerMode = false;

    void DrawUI() override {
        if (!ctx()->Game.IsInGame()) return;
        ImGui::SetCurrentContext((ImGuiContext*)ctx()->ImGuiContext);

        // Hotkey-Umschalten. Tastatureingaben erreichen das Plugin unabhängig vom
        // Capture-Zustand, sodass dies auch bei klickdurchlässigem Overlay funktioniert.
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
        // ... Picker-UI (siehe Hintergrund-Draw-List-Hinweis oben für das
        //     ImGui::Begin + InvisibleButton-Muster).
    }

    void OnDisable() override {
        // Zur Sicherheit. Der Host löscht Flags auch beim Deaktivieren, aber
        // explizites Aufräumen hält den Zustand konsistent, falls ein synchroner
        // Frame zwischen OnDisable und dem PluginManager-Bookkeeping stattfindet.
        ctx()->Overlay.SetIncludeSleepingEntities(false);
        ctx()->Overlay.SetWantsOverlayInput     (false);
    }
};
```

### Informationsfenster: `PluginSDK::InfoWindow` (`PluginInfoWindow.h`)

Zeichnen Sie ein Fenster, das Informationen anzeigt (einen Zähler, eine Liste, einen Timer), über `PluginSDK::InfoWindow` statt über `ImGui::Begin` (desktop 366+). Der Host gibt ihm dann denselben Zahnrad-Button wie seinen eigenen Fenstern: **Fenster fixieren**, **Spiel-Overlay-Modus** (aus: Das Fenster verlässt das Spiel und lässt sich an beliebiger Stelle auf den Bildschirmen des Nutzers platzieren), **Position zurücksetzen** und **Schließen**. Der Host merkt sich Position und Größe des Fensters getrennt im Spiel und außerhalb davon sowie den Eingeklappt-Zustand in einer eigenen Datei, geführt unter der ID Ihres Plugins und der Fenster-ID; Ihr Plugin speichert dafür also keine Position. Plugins, die es verwenden, benötigen desktop 366 (`min_host_version` 366 in `tools/plugin_publish/plugins.json`).

```cpp
#include "../../POEFixer/plugin_sdk/PluginInfoWindow.h"

void DrawUI() override {
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
    if (!m_showList) return;
    PluginSDK::InfoWindowOptions o;
    o.id = "list";                            // stabil: 1-48 Zeichen aus [A-Za-z0-9_.-]
    o.title = "Skill DPS";                    // nullptr für ein Fenster mit ImGuiWindowFlags_NoTitleBar
    o.flags = ImGuiWindowFlags_AlwaysAutoResize;
    o.defaultPos = ImVec2(40, 200);
    o.legacyPos = ImVec2(m_oldX, m_oldY);     // eine früher von Ihnen gespeicherte Position: füllt den Speicher des Hosts einmalig
    ImGui::SetNextWindowBgAlpha(0.8f);        // Fensterstil kommt vor das Fenster...
    {
        PluginSDK::InfoWindow window(ctx()->Overlay, o, &m_showList);   // Schließen setzt m_showList zurück
        if (window) ImGui::Text("...");
    }                                         // ...hier endet das Fenster: Stile erst danach zurücknehmen
    if (!m_showList) SaveSettings();
}
```

Regeln:

- Rufen Sie es nur aus `DrawUI` auf. Es zeichnet nichts, wenn das Fenster geschlossen, eingeklappt oder in diesem Frame nicht sichtbar ist.
- Rufen Sie dafür niemals `SetNextWindowPos` oder `SetNextWindowCollapsed` auf, und `SetNextWindowSize` nur bei einem `AlwaysAutoResize`- / `NoResize`-Fenster: Den Rest verwaltet der Host.
- Setzen Sie Fensterstile (`PushStyleVar`, `PushStyleColor`, `SetNextWindowBgAlpha`, `SetNextWindowSizeConstraints`) vor dem Fenster und nehmen Sie sie nach dem Ende des Fensters zurück, niemals dazwischen. Außerhalb des Spiels wird das Fenster in einem anderen ImGui-Kontext gezeichnet: Solange das Fenster offen ist, bindet der Host Ihr Plugin daran (`ctx()->ImGuiContext` folgt) und am Ende wieder zurück.
- Zeichnen Sie im Fenster nur in das Fenster selbst (kein `GetForegroundDrawList()`), und vergleichen Sie `ImGui::GetIO().MousePos` nur dann mit Positionen auf dem Spielbildschirm, wenn `window.Detached()` false ist.
- Behalten Sie Ihre Klickdurchlass-Flags für das Spiel bei (`NoInputs`, oder `NoMove`, solange Ihre Einstellungen geschlossen sind): Der Host hebt sie nur auf, solange das Fenster außerhalb des Spiels ist.
- Auf einem Host älter als 366 zeichnet derselbe Code ein einfaches ImGui-Fenster an `legacyPos` / `defaultPos`, ohne Zahnrad.

### Lebenszyklus und Aggregation

- Alle Anfragen sind **idempotent** – ein zweimaliger Aufruf von `Set(true)` hintereinander ist beim zweiten Mal ein No-op; der Zähler wird nicht doppelt inkrementiert.
- Alle werden **OR-aggregiert** mit dem eigenen Zustand des Hosts und den Anfragen aller anderen Plugins. Mehrere Plugins gleichzeitig im Picker-Modus koexistieren problemlos.
- Der Host **löscht automatisch** alle Flags eines Plugins, wenn das Plugin deaktiviert wird (über den Plugins-Tab, Crash-Deaktivierung oder Herunterfahren). Ein Absturz mitten in einem Frame steckt das Overlay nicht dauerhaft im Capture-Modus fest – gut verhaltene Plugins paaren ihre Ein-/Aus-Aufrufe jedoch trotzdem, damit andere Plugins und das Spiel dazwischen reaktionsfähig bleiben.
- **Latenz:** Ein Set-Aufruf aktualisiert das Flag synchron, aber die tatsächliche Verhaltensänderung zeigt sich erst im nächsten Host-Frame (Overlay-Eingabe) oder nächsten GameClient-Worker-Tick (Entity-Filter, Entity-Scan, Truhenobjekt-Liste). Unter einem Frame, nicht wahrnehmbar.
- Alle Methoden sind **thread-sicher aus beliebigen Threads aufrufbar**.

### Controller-Ausgabe (`ctx()->Gamepad`)

Ein Plugin kann Tasten auf dem Controller drücken, den das Spiel selbst verwendet (desktop 366+), so wie es AutoPot und Hotkeys des Hosts tun. Der Host fügt den Tastendruck zu dem hinzu, was der Spieler auf dem vom Spiel ausgewählten Controller (XInput oder unterstützte native Eingabe) drückt. Er installiert keinen virtuellen Controller und keinen Treiber, und ein Tastendruck erreicht das Spiel nur, solange das Spiel im Controller-Modus ist und das eigene Fenster des Spiels im Vordergrund liegt.

```cpp
void OnEnable(bool) override {
    if (ctx()->Gamepad.IsSupported()) ctx()->Gamepad.RequestOutput(true);   // solange die Funktion aktiv ist
}

// Auf Ihrem eigenen Worker-Thread, nie in DrawUI: Pulse kann einige hundert Millisekunden blockieren.
void Press() {
    if (ctx()->Game.IsHostAutomationActive()) return;
    if (!ctx()->Gamepad.GetState().Ready()) return;   // z. B. KeyboardMode oder NotInFront: Ein anderes Fenster hat den Fokus
    switch (ctx()->Gamepad.Pulse(PluginSDK::GamepadButton::X, 120)) {
    case PluginSDK::GamepadPulseResult::Admitted: break;   // auf dem Weg zum Spiel
    case PluginSDK::GamepadPulseResult::Refused:  break;   // nicht jetzt, nichts wurde gedrückt: später erneut versuchen
    default: break;                                        // NotRequested, HostAutomation, NotEnabled, ...
    }
}

void OnDisable() override {
    ctx()->Gamepad.Cancel();                 // alles loslassen, was noch gehalten wird
    ctx()->Gamepad.RequestOutput(false);
}
```

Regeln:

- **Zuerst anfragen.** Rufen Sie `RequestOutput(true)` auf, solange die Funktion aktiv ist, die Tasten drückt, nicht um jeden einzelnen Tastendruck herum: Der Host verbindet sich nur mit dem Controller des Spiels, solange etwas danach fragt (Ihr Plugin, AutoPot oder Hotkeys), und trennt sich wieder, wenn die letzte Anfrage endet. Ohne Anfrage antwortet `Pulse` mit `NotRequested`. `RequestOutput(false)` zieht die Anfrage zurück und lässt die Tasten los, die Ihr Plugin noch hält. Der Host verwirft Ihre Anfrage, wenn das Plugin deaktiviert oder entladen wird oder abstürzt. Die erste Anfrage gibt Ihrem Plugin einen von 16 Ausgabeplätzen, der ihm gehört, bis das Plugin deaktiviert oder entladen wird, auch nach einem Zurückziehen; ist kein Platz frei, liefert `RequestOutput(true)` `false` (versuchen Sie es später erneut).
- **Ein Tastendruck endet von selbst.** `Pulse(button, holdMs, holdLeftTrigger)` hält die Taste `holdMs` lang (100–9950 ms) und lässt sie dann los. `holdLeftTrigger` hält LT für dieselbe Dauer (Kombinationen aus LT + Taste). `Cancel()` lässt alle Tasten los, die die Tastendrücke Ihres Plugins noch halten, und nie die Tastendrücke eines anderen Plugins oder des Hosts.
- **Wiederholungsabstand.** Dieselbe Taste kann erst nach ihrer Haltezeit plus etwa 100 ms ab ihrer Annahme erneut gedrückt werden, eine Taste wiederholt sich also höchstens alle 200 ms. Ein zu früher Tastendruck liefert `Refused`, solange `GetState().Status` `Ready` ist. Diese Abstände gelten nur für Ihr eigenes Plugin.
- **Gehaltene Tasten verschmelzen.** Eine Taste, die Ihr Plugin hält, verschmilzt mit derselben Taste, die der Spieler, AutoPot, Hotkeys oder ein anderes Plugin drückt: Solange sie gehalten wird, erzeugen deren Tastendrücke auf diese Taste keinen neuen Tastendruck im Spiel. Halten Sie eine Taste nur so lange, wie das Spiel sie braucht.
- **`Refused` lässt sich gefahrlos wiederholen**: Es wurde nichts gedrückt. `Admitted` bedeutet, dass der Tastendruck an das Spiel übergeben wurde, nicht, dass das Spiel ihn gelesen hat.
- **Nicht während der Host-Automatisierung.** Solange die Host-Automatisierung die Eingaben des Spiels steuert (`ctx()->Game.IsHostAutomationActive()`), antwortet `Pulse` mit `HostAutomation`, und ein Tastendruck, den Ihr Plugin bei ihrem Beginn noch hält, wird losgelassen.
- **Threads.** Jeder Aufruf ist thread-sicher. Rufen Sie `Pulse` und `Cancel` aus Ihrem eigenen Worker-Thread auf, nie aus `DrawUI`.
- **Der Eingabemodus des Spiels.** `GetState().ControllerUi` ist `1`, solange das Spiel seine Controller-Oberfläche zeigt, `0` bei seiner Maus-und-Tastatur-Oberfläche und `-1` außerhalb des Spiels. Im Maus-und-Tastatur-Modus ist der Status `KeyboardMode` und Tastendrücke werden abgelehnt: Senden Sie dann Ihre eigenen Tastatureingaben und Klicks.
- **Statuswerte**: `Idle` (nichts fragt Ausgabe an), `WaitingForGame`, `NoController` (das Spiel hat keinen Controller ausgewählt), `KeyboardMode`, `Ready` (ein Tastendruck kann das Spiel jetzt erreichen), `NotInFront` (ein anderes Fenster hat den Fokus, einschließlich des eigenen Menüfensters von POEFixer: Tastendrücke werden abgelehnt), `UnsupportedBuild`, `Busy` (vorübergehend belegt, endet von selbst: der Host prüft das Spiel noch oder schließt eine Änderung der Controller-Ausgabe ab, oder eine andere POEFixer-Instanz belegt die Controller-Ausgabe des Spiels), `Error` (behebt sich von selbst), `UnsupportedController` (nur ein Host vor 374: der ausgewählte Controller war kein XInput-Controller), `ForeignHook` (ein anderes Tool verändert die Controller-Eingaben), `IncompatibleBridge` (Spiel neu starten), `Unsupported` (ein Host älter als 366). `GetState().Port` ist der XInput-Benutzerindex, den das Spiel liest, solange der Status `Ready` oder `NotInFront` ist, sonst `-1`. `ctx()->Game.IsForeground()` zählt auch die eigenen Fenster von POEFixer als das Spiel; richten Sie sich bei Controller-Tastendrücken nach `GetState().Ready()`.

Native Controller haben keinen XInput-Index: `GetState().Port` bleibt auch bei bereiter Ausgabe `-1`. Prüfe die Bereitschaft mit `GetState().Ready()` oder `Status`, nicht mit `Port`. Die native Unterstützung hängt von der Host- und Spielversion ab.
- **Tasten**: `A`, `B`, `X`, `Y`, `Start`, `Back`, `DPadUp`, `DPadDown`, `DPadLeft`, `DPadRight`, `LB`, `RB`, `LS`, `RS` (Stick-Klicks), `LT`, `RT` (Trigger, voll durchgedrückt). Die Guide-Taste kann nicht gesendet werden, und die Sticks werden nie bewegt.
- Auf einem Host älter als 366 ist `IsSupported()` false, `RequestOutput` liefert false, `Pulse` antwortet mit `Unsupported` und `GetState().Status` ist `Unsupported`. Ein Plugin, das Tasten drückt, benötigt `min_host_version` 366 (`tools/plugin_publish/plugins.json`).

---

## 14. Prices — vom Host geladene Item-Preise

Der Host lädt Marktpreise in einem Hintergrund-Thread und stellt sie jedem Plugin über `ctx()->Prices` zur Verfügung. Plugins rufen Preise **nicht** selbst ab – hinter dem eingebauten Radar, den Host-Overlays und allen Plugins liegt eine einzige gemeinsame Preisdatenbank.

- **Preisquelle** (standardmäßig poe.ninja, alternativ poe2scout) und **Liga** wählt der Benutzer unter **Konfiguration → Einstellungen → Preise**. Plugins lesen stets diese Auswahl; sie treffen keine eigene.
- Preise werden **während der Laufzeit aktualisiert**: etwa einmal pro Stunde, nach einem fehlgeschlagenen Laden und sofort, wenn der Benutzer eine andere Quelle oder Liga wählt. Verwirf alle gemerkten Preise, sobald sich `ctx()->Prices.GetRevision()` ändert; behalte Preise nie für die ganze Sitzung.
- Jeder Preis ist **in Chaos denominiert**. `GetRates()` liefert die Divine/Exalted-Umrechnung, wenn Sie in diesen Einheiten anzeigen möchten.

### Einen Preis nachschlagen

```cpp
PluginSDK::PriceResult p = ctx()->Prices.LookupPrice("Divine Orb");
if (p.found) {
    ctx()->Log.Info(("Divine Orb = " + std::to_string(p.chaos) + "c").c_str());
    // p.category — welche Kategorie übereinstimmte (currency, fragments, runes,
    // …, oder eine Unique-Item-Kategorie). Hilfreich, um zwischen Währung und Unique zu unterscheiden.
}
```

`LookupPrice` nimmt den **Anzeigenamen** eines Items (Währungsname, Unique-Name oder Basistyp) und führt eine unscharfe Host-seitige Suche über alle geladenen Kategorien durch. Bei keiner Übereinstimmung wird `found == false` zurückgegeben und alle Preise sind null.

| `PriceResult`-Feld | Typ | Bedeutung |
|---|---|---|
| `found`    | `bool`        | Ein Preis wurde gefunden |
| `chaos`    | `float`       | Preis in Chaos Orbs (die kanonische Einheit) |
| `divine`   | `float`       | Derselbe Preis in Divine Orbs ausgedrückt |
| `exalt`    | `float`       | Derselbe Preis in Exalted Orbs ausgedrückt |
| `category` | `std::string` | Übereinstimmende Kategorie (currency / fragments / runes / … / eine Unique-Kategorie) |

### Ein Item nachschlagen (`LookupPriceByItem`)

`LookupPrice` gleicht einen Namen ab, seine Antwort hängt also vom übergebenen Namen ab: Englische Namen funktionieren immer, aber die Basistyp-Namen, die Sie aus dem Spiel lesen, kommen in der Spielsprache (§8). `LookupPriceByItem` (desktop 371+) bepreist das Item selbst über seine Identität (Seltenheit, Unique-Name, Basis-Item-Pfad) und liefert deshalb in jeder Spielsprache denselben Preis. Ein nicht identifiziertes Unique wird anhand seiner Grafik bepreist.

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

- `item` ist die Adresse einer Item-Entity: die `Address` eines Inventar-Items oder die `Address` einer WorldItem-Entity am Boden (der Host liest das Item darin).
- `englishName` (optional) erhält den englischen Namen, unter dem der Preis nachgeschlagen wurde, auch wenn das Item keinen Preis hat. Nutzen Sie ihn, um Ihre eigenen englischen Item-Listen abzugleichen oder als Cache-Schlüssel, der sich mit der Spielsprache nicht ändert.
- Jeder Aufruf liest das Item erneut aus dem Spielspeicher, auf Ihrem Thread: Rufen Sie ihn einmal pro Item auf und speichern Sie den englischen Namen pro Entity-ID zwischen, statt ihn in jedem Frame aufzurufen.
- `found == false` mit einem englischen Namen: Das Item ist bekannt, hat aber keinen Preis. `found == false` mit `""`: Das Item konnte nicht gelesen werden (zum Beispiel, weil es nicht mehr da ist).
- Auf einem Host älter als 371 ist `CanLookupByItem()` `false`, und `LookupPriceByItem` antwortet `found == false` und `""`: Schlagen Sie den Preis dort nach dem Namen nach.

### Umrechnungskurse und Ladestatus

```cpp
PluginSDK::PriceRates  r = ctx()->Prices.GetRates();   // divineInChaos, exaltedInChaos
PluginSDK::PriceStatus s = ctx()->Prices.GetStatus();
if (!s.loaded) {
    // Noch nicht bereit (wird noch geladen oder alle Kategorien fehlgeschlagen).
    // s.catsOk / s.catsPending / s.catsFailed zeigen den Fortschritt des Laders.
}
```

`GetStatus().loaded` ist der zu prüfende Schalter, bevor Preise angezeigt werden – er wechselt auf true erst, wenn die Umrechnungskurse und mindestens die erste Kategorie eingetroffen sind. Zeigen Sie bis dahin einen „Preise werden geladen…"-Zustand anstelle von Nullen.

---

## 15. Runeshape-Geräte

`ctx()->Runeshape` stellt die **Expedition2Encounter**-Geräte ("Runeshape") bereit, die der Host im aktuellen Gebiet aufgelöst hat, zusammen mit der Belohnung, die jedes Rezept gewähren würde. Der Host führt den Geräteketten-Durchlauf und den Offline-Rezept-Abgleich durch; Ihr Plugin liest lediglich das Ergebnis. Dies ist dasselbe, was das integrierte Radar-Belohnungs-Tag und das Runeshape-Fenster von NinjaPricer antreibt — ein Drittanbieter-Plugin kann dieselben Daten rendern.

```cpp
for (const PluginSDK::Runeshape& rs : ctx()->Runeshape.Runeshapes()) {
    // rs.color weist jedem Gerät eine eindeutige Farbe zu (zum Gruppieren/Einfärben verwenden).
    // rs.bestIndex ist der Index der Belohnung mit dem höchsten Preis (oder -1).
    for (const PluginSDK::RuneshapeReward& rw : ctx()->Runeshape.Rewards(rs.entityId)) {
        if (rw.priced)
            ctx()->Log.Info((rw.name + " x" + std::to_string(rw.count) +
                             " = " + std::to_string(rw.totalChaos) + "c").c_str());
        if (rw.propagatingCount > 0)   // 0.5.4: Rune(n), die zum nächsten Überrest weitergegeben werden
            ctx()->Log.Info(("  propagates: " + rw.propagatingRunes).c_str());
    }
}
```

| `Runeshape`-Feld | Typ | Bedeutung |
|---|---|---|
| `entityId`    | `uint64_t`    | Entity-ID des Geräts — an `Rewards()` übergeben |
| `color`       | `uint32_t`    | Gepacktes RGBA, stabil pro Gerät (zum Gruppieren/Einfärben) |
| `isUnique`    | `bool`        | Gerät bietet ein Unique-Item-Rezept an |
| `holeCount`   | `int`         | Anzahl der Runen-Schlitze am Anker |
| `anchorName`  | `std::string` | Name der Anker-Rune |
| `rewardCount` | `int`         | Anzahl der Belohnungs-Slots |
| `bestIndex`   | `int`         | Index der Belohnung mit dem höchsten `totalChaos`, oder `-1` |
| `propagatingSlots` | `std::vector<int>` | Slot-Index(e) der Runen-Schlitze, deren Rune zum nächsten Überrest **weitergegeben** wird (0.5.4 Carryover); üblicherweise 1, manchmal 2 |

| `RuneshapeReward`-Feld | Typ | Bedeutung |
|---|---|---|
| `name`       | `std::string` | Name des Belohnungs-Items |
| `count`      | `int`         | Gewährte Menge |
| `unitChaos`  | `float`       | Chaos-Preis pro Einheit (aus dem Prices-Service) |
| `totalChaos` | `float`       | `unitChaos × count` |
| `priced`     | `bool`        | Ein Preis wurde für diese Belohnung gefunden |
| `propagatingRunes`   | `std::string` | Rune(n) an den weiterzugebenden Slot(s) dieses Rezepts — was übertragen wird, wenn Sie dieses Rezept abschließen; z. B. `"Power"` oder `"Cold, Time"`; leer, wenn das Rezept den Slot nicht abdeckt |
| `propagatingCount`   | `int`         | Anzahl der weiterzugebenden Runen für diese Belohnung |
| `propagatingHasRare` | `bool`        | Mindestens eine weiterzugebende Rune ist selten ("lila"/wertvoll) |

Belohnungspreise stammen aus derselben `ctx()->Prices`-Datenbank, daher bedeutet eine nicht bepreiste Belohnung (`priced == false`) in der Regel, dass die Preise noch nicht geladen wurden oder die Preisquelle das Item nicht führt.

**Runen-Weitergabe (0.5.4).** Jeder Überrest wählt zufällig einen Runen-*Slot*, dessen Rune zum nächsten Überrest **weitergegeben** wird (im Spiel: die goldfarbene Hervorhebung in der Runeshape Recipes-Liste). `Runeshape::propagatingSlots` ist die rohe Slot-Liste; da es sich um eine Slot-*Position* handelt, unterscheidet sich die weiterzugebende Rune je nach Rezept, sodass `RuneshapeReward::propagatingRunes` dies pro Belohnung auflöst. Dies treibt den gelben Slot-Punkt und den Pro-Belohnungs-Marker von NinjaPricer an.

---

## 16. Atlas-Panel-Daten

`ctx()->Atlas` stellt das live **Endgame-Atlas**-Panel bereit — die Karten-Knoten, ihre Adjazenz pro Anker, die aktuelle Rite-Auswahl und die rohen Eignungs-Gewichte — hostseitig über die Atlas-Offsets der GameLibrary gelesen. Dies ist dasselbe, was das integrierte Atlas-Overlay und das Referenz-Plugin **ForetoldRewards** antreibt. Alles hängt an `GetPanel()`: `0` bedeutet, dass die Atlas-UI nicht aufgebaut ist (nicht im Spiel / Panel geschlossen).

```cpp
if (!ctx()->Atlas.GetPanel()) return;                     // atlas UI absent
for (const PluginSDK::AtlasNode& n : ctx()->Atlas.Nodes()) {
    // n.gridX / n.gridY are stable per map; n.marker / n.mapState carry UI state.
    std::string name = ctx()->Atlas.GetNodeName(n.uiAddress);  // resolve lazily
}
uint32_t seed = ctx()->Atlas.GetLineSeed();               // 0 = no Rite line
```

| Methode | Liefert | Zweck |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Adresse des Atlas-Panels; `0` = Panel nicht vorhanden |
| `Nodes(detail)` | `std::vector<AtlasNode>` | Alle Atlas-Knoten (`gridX/Y`, `uiAddress`, `marker`, `flags`, `biome`, `mapState`); das Standard-`detail` überspringt Namen – über `GetNodeName()` auflösen |
| `Connections()` | `std::vector<AtlasConnection>` | Adjazenz pro Anker (`x/y` + bis zu 5 `neighbors`); viewport-abhängig |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `which=0` aufgedeckte Karten der Rite-Linie, `which=1` gewählte Anker (in Wahlreihenfolge) |
| `GetLineSeed()` | `uint32_t` | Seed der Rite-Belohnungsauswahl; `0` = keine Rite-Linie / Panel nicht vorhanden |
| `Weights()` | `std::vector<AtlasWeight>` | Rohe Eignungs-Gewichtszeilen (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | Anzeigename für die `uiAddress` eines Knotens (`""`, wenn nicht auflösbar) |

Das by-value übergebene `AtlasServiceAbi` ist eingefroren (nach ihm wurde ein weiteres HostAbi-Mitglied angehängt), daher muss jeder künftige Atlas-Read als neue HostAbi-Tail-Funktion landen — niemals als neues `AtlasServiceAbi`-Mitglied.

---

## 17. Sekhema-Trial-Daten

`ctx()->Sekhema` stellt die Etagenkarten-Daten des **Trial of the Sekhemas** bereit — den statischen Raum-Graphen, die Auswahlen des aktuellen Runs und die Content-FK-Zeilen jedes Raums — plus die StateMachine-Flag-Reads, die Trial-Räume benötigen. Die Graph-Aufrufe nehmen die UI-Adresse des Trial-Panels explizit entgegen: Starten Sie bei `GetPanel()` (der Host findet das Panel selbst, wo immer das Spiel es unter seinen Fenstern hält) oder führen Sie Ihre eigene UI-Baum-BFS aus, vorgefiltert mit dem günstigen `ProbeFloor()`. Dies ist dasselbe, was das Referenz-Plugin **SekhemaHelper** antreibt.

```cpp
uintptr_t panel = ctx()->Sekhema.GetPanel();
if (!panel) return;                                       // not on a trial floor
PluginSDK::SekhemaFloor floor = ctx()->Sekhema.GetFloor(panel);
for (const PluginSDK::SekhemaRoom& r : ctx()->Sekhema.Rooms(panel)) {
    bool chosen = r.layer < (int)floor.choices.size() && floor.choices[r.layer] == r.index;
    // r.connections lists the room indices in the NEXT layer
}
```

| Methode | Liefert | Zweck |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Vom Host aufgelöstes Trial-Panel; `0` = nicht vorhanden / Controller-Modus / nicht im Spiel |
| `ProbeFloor(uiAddress)` | `int` | Ebenenzahl der FloorData an `uiAddress`, `0` = keine Trial-Etage (günstiger BFS-Vorfilter) |
| `GetFloor(panel)` | `SekhemaFloor` | Etagen-Header: `layerCount`, `roomCounts`, `choices` (gewählter Index pro Ebene, `0xFF`=keiner), `counter` |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | Statischer Raum-Graph in `(layer, index)`-Reihenfolge; jeder hat `connections` in die nächste Ebene |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | Content-FK-Zeilen pro Raum, aufgelöst zu `rowId` / `rowName` (Dispatch über `tablePath`) |
| `GetRoomUsedFlag(sm)` | `int` | StateMachine-Flag benutzt/geschlossen: `1`=benutzt, `0`=aktiv, `-1`=nicht lesbar |
| `GetStateMachineValue(sm, i, out)` | `bool` | Ein Shared-State-Wert (8 B pro `define_shared_state`-Eintrag, in Definitionsreihenfolge) |
| `GetUiStringId(uiAddress)` | `std::string` | Der angezeigte Text des Elements, dasselbe Feld wie `Ui.GetText`, auf 255 Bytes gekürzt; die Zahlen des Trial-HUD sind solche Texte |

---

## 18. Einstellungen persistieren

Konvention: `<plugin directory>/config/settings.json`. `Directory()` liefert den absoluten UTF-8-Pfad zu Ihrem Plugin-Ordner; für Dateioperationen verwenden Sie `DirectoryPath()` (ein UTF-8-sicherer `std::filesystem::path` – siehe §3).

Für triviale Einstellungen funktioniert ein selbstgeschriebener JSON-Writer einwandfrei und hält die DLL selbstgenügsam. Siehe `Plugins/Radar/src/RadarSettings.h` für ein funktionierendes Beispiel. Das Grundgerüst:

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

// In Ihrem Plugin – DirectoryPath() übergeben (UTF-8-sicherer fs::path), NICHT Directory():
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

Für strukturierte Daten (verschachtelte Objekte, Arrays) binden Sie eine echte JSON-Bibliothek in Ihrem Plugin-Ordner ein. Der Host gibt keine Wahl vor.

`SaveSettings` wird periodisch (~60 s) und beim Deaktivieren aufgerufen; Sie müssen es nicht selbst aufrufen.

---

## 19. Logging

```cpp
ctx()->Log.Debug("verbose detail");
ctx()->Log.Info ("normal status");
ctx()->Log.Warn ("something unexpected");
ctx()->Log.Error("operation failed");
ctx()->Log.Log  ("custom-level", "message");
```

Alle vier Ebenen werden in den zentralen Logger des Hosts geleitet. Meldungen erscheinen im Logs-Tab des Hosts und in der Logdatei auf der Festplatte. Formatieren Sie selbst vor dem Aufruf; der Host akzeptiert keine printf-artigen Variadic-Argumente.

Intern emittieren die Komfortmethoden die Strings `"Debug"`, `"Info"`, `"Warning"` und `"Error"` (`Warn` wird auf `"Warning"` abgebildet). Die Host-Bridge führt einen Vergleich ohne Berücksichtigung der Groß-/Kleinschreibung durch, sodass ein Plugin, das `Log("warn", "msg")` aufruft, ebenfalls korrekt geleitet wird – die Komfortmethoden sind aber klarer.

---

## 20. Memory (Power-User)

Direkte Speicher-Primitive. **Bevorzugen Sie die High-Level-Services**, wo immer möglich – sie kennen Offsets, behandeln ABI-Änderungen und sind SEH-sicher. Direkte Memory-Reads sind nur dann angemessen, wenn es keinen höheren Aufruf für das gibt, was Sie benötigen.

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

Wenn Sie sich öfter dabei ertappen, dass Sie zu diesen Aufrufen greifen, fragen Sie sich, ob die Daten, die Sie brauchen, eigentlich in die höheren Services gehören.

---

## 21. Bridge / SEH-Sicherheit

Jeder DLL-übergreifende Aufruf zwischen Host und Plugin läuft auf der Host-Seite innerhalb eines `__try / __except`-Blocks. Ein sich fehlverhaltendes Plugin, das einen veralteten Zeiger dereferenziert, durch Null teilt oder anderweitig innerhalb eines SDK-Aufrufs faultet, bekommt einen geloggten Fehler – der Host-Prozess **stürzt nicht ab**, das Spiel läuft weiter und der Benutzer kann andere Plugins weiter benutzen.

Das heißt nicht, dass Plugins schludrig sein dürfen. SEH fängt das Symptom, nicht die Ursache. Wenn Ihr Plugin in jedem Frame Faults wirft, sieht der Benutzer eine Flut von Fehlerlogs und Ihre Daten sind faktisch unverfügbar. Behandeln Sie Null-Rückgaben aus SDK-Aufrufen, prüfen Sie `Valid`-Flags auf Komponentendaten und dereferenzieren Sie `uintptr_t`-Adressen nicht direkt – führen Sie sie durch die `ComponentsService` / `Ui` / `Memory`-Aufrufe, die RPM bereits korrekt einwickeln.

Der Host kommt mit einem fehlerhaften Plugin zurecht. Mit einer hängenden Plugin-DLL nicht – ein `DrawSettings`, das 100 ms braucht, blockiert den gesamten UI-Thread. Halten Sie die Arbeit pro Frame günstig.

---

## 22. Häufige Fallstricke

Eine kurze Liste mit Dingen, auf die Plugin-Autoren bei der ersten Integration stoßen. Das meiste davon ist oben inline dokumentiert; hier als Checkliste gesammelt.

1. **`OnAreaChange` feuert, bevor das begehbare Grid neu geparst ist.** Aktualisieren Sie `WalkableGridHandle` nicht aus dem Event – pollen Sie pro Frame in `DrawUI` und tauschen Sie, wenn sich `Data()` ändert. (§11)
2. **`Entity::Zone` ist für den lokalen Spieler immer `None`.** Es ist eine Entfernungsklassifikation relativ zum Spieler, also liegt der Spieler per Definition bei Entfernung null. Zeigen Sie es nicht in Spieler-Info-Anzeigen.
3. **`Components.ReadMods()` liefert nur zusammenfassende Flags – keine Mod-Listen.** Für Mod-Listen pro Art rufen Sie `Inventory.ReadItemMods(entityAddr)` auf. (§8)
4. **Auf den Boden gefallene Items können kein `EntitySubtype` haben.** Wenn Sie nach Items in der Welt filtern, bevorzugen Sie `EntityType == Item || EntityType == Chest` gegenüber einer engeren Subtype-Prüfung.
5. **`Directory()` liefert einen absoluten Pfad.** Stellen Sie das EXE-Verzeichnis nicht selbst voran – Sie bekommen `EXEDIR\EXEDIR\Plugins\X` und Ihre Konfigurations-Writes landen außerhalb des Plugin-Ordners.
6. **`ctx()` liefert `const Context*`.** Mutierende Methoden wie `EventsService::Subscribe` erfordern einen `const_cast`. Das ist Absicht – Services, die nicht mutieren, sollen sich auch nicht versehentlich mutieren lassen.
7. **`ImGui::SetCurrentContext` ist pro DLL.** Rufen Sie es an jedem Einstiegspunkt auf, der zeichnet (`OnEnable`, `DrawUI`, `DrawSettings`), weil die Plugin-DLL standardmäßig ihren eigenen ImGui-Zustand besitzt. Seit POEFixer 366 bindet der Host den Context außerdem selbst, unmittelbar vor jedem `DrawUI` und `DrawSettings` (der Export `PluginSDK_BindImGui`, den `POEFIXER_PLUGIN_INFO` erzeugt; bauen Sie gegen das aktuelle SDK neu, um ihn zu erhalten). Ist **Menü in separatem Fenster** aktiv, laufen `DrawUI` (das Ingame-Overlay) und `DrawSettings` (das Menüfenster) in **zwei verschiedenen ImGui-Contexts**, jeweils einmal pro Host-Frame: Vergleichen Sie niemals `ImGui::GetFrameCount()`- / `GetTime()`-Werte und behalten Sie keine `ImGuiID`- / Fensterzeiger zwischen beiden, und verwenden Sie `io.DisplaySize` in `DrawSettings` nie als Spielgröße – nutzen Sie `ctx()->Game.GetScreenSize()`. Ein vor 366 gebautes Plugin wird nie erneut gebunden: Ist **Menü in separatem Fenster** aktiv, wird sein `DrawUI` nicht aufgerufen, solange das Ingame-Overlay läuft (sein Tab weist darauf hin); bauen Sie es daher gegen das aktuelle SDK neu.
8. **Die Komfort-Helfer lesen die Komponente bei jedem Aufruf neu.** `GetHealthPercent(addr)` führt intern ein frisches `ReadLife(addr)` aus. Wenn Sie das `Life`-Struct aus einem früheren Aufruf bereits halten, greifen Sie stattdessen direkt auf dessen Felder zu.

---

## 23. Service-Schnellreferenz

Einzeilige Zusammenfassung jeder öffentlichen Methode jedes Services. Verwenden Sie die Fließtext-Abschnitte oben für die vollständigen Typsignaturen und Verwendungshinweise.

### GameService
| Methode | Liefert | Zweck |
|---|---|---|
| `GetSnapshot()` | `Snapshot` | Vollständige Sicht pro Frame, einschließlich `Entities` |
| `GetSnapshot(entityType)` | `Snapshot` | Filtert `Entities` vor der Konvertierung nach `EntityType`; die übrigen Snapshot-Felder werden weiterhin befüllt |
| `GetState()` | `GameState` | Enum: `InGame`, `Login`, `Loading`, … |
| `IsAttached()` | `bool` | Spielprozess angebunden |
| `IsInGame()` | `bool` | State == InGame |
| `IsForeground()` | `bool` | Das Spielfenster oder das POEFixer-Overlay hat den Fokus |
| `IsMenuVisible()` | `bool` | Das eigene Menü von POEFixer wird angezeigt |
| `IsOverlayMode()` | `bool` | Host ist im Overlay (klickbar durch) |
| `GetProcessId()` | `DWORD` | PID des Spiels |
| `GetGameWindow()` | `HWND` | Handle des Spielfensters |
| `GetScreenSize()` | `ScreenSize` | `{Width, Height}` als Floats |
| `GetGold()` | `int` | Gold-Zähler des Charakters (`0`, wenn nicht im Spiel) |
| `GetAreaId()` | `std::string` | Rohe WorldArea-Id der aktuellen Zone (trägt die Sekhemas-Etagennummer) |
| `GetHiveblood(out)` | `bool` | Genesis-Baum-Ressource (Hiveblood) → `out`; `false` auf älteren Hosts / nicht im Spiel |
| `GetAreaMods()` | `std::vector<AreaMod>` | Zeilen des Gebietsinfo-Panels der aktuellen Karte, `{statRowIndex, value, text, statId}`; Abgleich über `statId` (Stats.dat-Id, leer auf älteren Hosts); siehe §6 |
| `IsHostAutomationActive()` / `HasHostAutomationFlag()` | `bool` | Die Automatisierungssperre des Hosts wird gehalten: eigene Eingaben zurückhalten (desktop 365+); siehe §6 |
| `EnumerateStashObjects()` / `HasStashObjects()` | `std::optional<std::vector<StashObject>>` | Truhen- und Gildentruhen-Objekte des Gebiets, Rang 2 zuerst; benötigt `EntityScan::StashObjects`; siehe §6 |
| `EnumerateStashTabs(domain)` / `HasStashTabs()` | `StashTabList` | Tabs des geöffneten eigenen / Gildentruhen-Panels: Namen, Rechtecke, ausgewählter Tab; siehe §6 |

### EntitiesService
| Methode | Liefert | Zweck |
|---|---|---|
| `Enumerate(cb)` | — | Jede nahe Entity besuchen (`false` zum Stoppen zurückgeben) |
| `GetPlayer()` | `Entity` | Die lokale Spieler-Entity |
| `FindById(id)` | `std::optional<Entity>` | Lookup per Entity-ID |
| `GetWorldItemInner(addr)` | `std::optional<Entity>` | Innere Item-Entity für einen WorldItem-Container (Bodengegenstände) |
| `Watch(id)` | — | Eine Entity-ID für `IsWatched` markieren; heftet nichts an (§7) |
| `Unwatch(id)` | — | Die Markierung entfernen |
| `IsWatched(id)` | `bool` | Der Host hat die markierte Entity wach gesehen; bleibt `true`, auch nachdem sie verschwunden ist |
| `GetWatchedComponents(id)` | `std::optional<ComponentAddresses>` | Komponentenadressen jeder Entity in der aktuellen Liste, mit oder ohne Watch; `nullopt`, wenn sie nicht darin steht |

### ComponentsService
| Methode | Liefert | Zweck |
|---|---|---|
| `ReadLife / ReadRender / ReadPositioned / ReadTargetable / ReadChest / ReadShrine / ReadStack / ReadCharges / ReadPlayer / ReadAnimated / ReadTransitionable / ReadTriggerableBlockage / ReadMinimapIcon / ReadStateMachine / ReadBase / ReadMods / ReadStats / ReadBuffs / ReadActor / ReadNpc / ReadDiesAfterTime` | Komponenten-Struct | 21 Reader, einer pro Komponententyp |
| `EnumerateBuffs(addr)` | `std::vector<Buff>` | Aktive Buffs auf der Entity |
| `EnumerateActiveSkills(addr)` | `std::vector<ActiveSkill>` | Skills aus einer `Actor`-Komponente (siehe §7 für die ActiveSkill-Feldtabelle) |
| `EnumerateSkillStats(skillDetailsAddr)` | `std::vector<SkillStatEntry>` | Ausgewertete Stat-Sets EINES Skills (`{SetIndex, StatId, Value}`, `StatId` = Stats.dat-Zeile + 1) — Set 0 ist der aktuelle Kontext inkl. der DPS im Skills-Panel (691, ×100); siehe §7 |
| `EnumerateStats(addr)` | `std::vector<StatEntry>` | Aus Items + Buffs bezogene Stats |
| `EnumerateItemMods(addr)` | `std::vector<Mod>` | Über eine `Mods`-Komponente erreichbare Mods |
| `EnumerateMonsterMods(ompAddr)` | `std::vector<MonsterMod>` | Monster-Mods aus einer `ObjectMagicProperties`-Komponente (`Components.OMP`) — `Id` / `Name` / `Metadata` + `Hash16` / `Hash32`; Erkennung beim Spawn, vor jedem Buff |
| `ReadGroundEffect(entityAddr)` | `GroundEffect` | Bodeneffekt-Typ + Radius aus einer `VisibleServerGroundEffect`-Entity — ENTITY-Adresse übergeben; auf `TypeId` abgleichen (`ShockedGround`/`IgnitedGround`/…). Unterscheidet Effekte, die sich einen Entity-Pfad teilen |
| `GetHealthPercent / GetEsPercent / GetManaPercent` | `float` | Komfort-Prozent-Helfer |
| `IsAlive(addr)` | `bool` | Gesundheit > 0 |
| `GetItemRarity(addr)` | `int` | Seltenheit aus einer `Mods`-Komponente |
| `IsItemIdentified(addr)` | `bool` | Identifiziert-Flag |
| `GetStackCount(addr)` | `int` | Aktueller Stapelzähler |
| `IsChestOpened(addr)` | `bool` | Truhen-Offen-Flag |
| `GetPlayerName(addr)` | `std::string` | Spielername aus einer `Player`-Komponente |
| `GetWorldPosition(renderAddr, x, y, z)` | `bool` | Komfortzugriff auf Weltkoordinaten |

### InventoryService
| Methode | Liefert | Zweck |
|---|---|---|
| `Scan(inventoryId)` | — | Host-seitigen Rescan auslösen (`-1` = alle) |
| `Get(inventoryId)` | `Inventory` | Ein Inventar, Items bereits gefüllt |
| `GetItems(inventoryId)` | `std::vector<InventoryItem>` | Nur Items |
| `GetAll()` | `std::vector<Inventory>` | Alle gescannten Inventare |
| `GetName(inventoryId)` | `const char*` | Inventarname (`"MainInventory1"`, `"Cursor1"`, …); `"Inventory_<id>"` für eine ID ohne eigenen Namen, etwa einen Truhen-Tab |
| `ReadItemRarity(addr)` | `int` | Seltenheit pro Entity (löst WorldItem-Container automatisch auf) |
| `ReadItemStackCount(addr)` | `int` | Stapel pro Entity (löst WorldItem-Container automatisch auf) |
| `ReadItemBaseTypeName(addr)` | `std::string` | Basistyp (lokalisiertes UTF-8), löst WorldItem-Container automatisch auf |
| `ReadItemUniqueName(addr)` | `std::string` | Unique-Name, in jeder Spielsprache englisch (auch der Zufallsname eines identifizierten seltenen Items), löst WorldItem-Container automatisch auf |
| `ReadItemPath(addr)` | `std::string` | `Metadata/Items/...`-Pfad, löst WorldItem-Container automatisch auf |
| `ReadItemMods(addr)` | `ItemMods` | Zusammenfassungs-Flags + 5 Mod-Vektoren pro Art, löst WorldItem-Container automatisch auf |
| `FormatStat(statKey, v0, v1)` | `std::string` | Mod-Text im Spielstil für einen Stat-Schlüssel + Wert(e) via den Host-`.csd`-Formatierer; leer, bis die Beschreibungen geladen sind |
| `FormatStatLocalized(statKey, v0, v1, language)` | `std::string` | Derselbe Text in einer Spielsprache (`"Korean"`, `"ru"`, ...), UTF-8; das optionale 5. Argument `bool* pending` wird gesetzt, solange diese Sprache lädt (später erneut anfragen); leer bei unbekannter Sprache oder auf einem Host vor 347 |
| `ReadItemBaseStats(addr)` | `ItemBaseStats` | Defensive Basiswerte (berechnetes Energy Shield; Basis-Ward/Armour/Evasion); `Valid` false ohne Armour-Komponente; löst WorldItem-Container automatisch auf |
| `ReadItemAggregatedStats(addr)` | `std::vector<std::pair<int,int>>` | Aggregierte `{statId, value}`-Paare (Wegstein-Item-Seltenheit 8103 / Packungsgröße 8104 / Monster-Seltenheit 8105 / Monster-Effektivität 8106 / Wegstein-Dropp-Chance 8107); löst WorldItem-Container automatisch auf |
| `ScanMerchantTabs()` | — | Jeden geladenen Händler-Tab (`10100+`) veröffentlicht halten: `Scan(PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST)`, dann `Scan(-1)`; alle 250–1000 ms, solange Sie sie anzeigen (desktop 395+, §8) |
| `HasItemListing()` / `ReadItemListing(addr)` | `bool` / `ItemListing` | Das Angebot eines Items: seine Notiz, der Preis darin (Art, Betrag, Währungscode) und sein Sperrzustand; `Status` 1 / -1 / -2 (desktop 395+, §8) |
| `HasGrantedSkills()` / `ReadItemGrantedSkills(addr)` | `bool` / `GrantedSkillList` | Die Skills, die ein Item gewährt: Pfad, Name in der Sprache des Spiels und Stufe jedes Gems; `Status` = ihre Zahl, -1 oder -2 (desktop 395+, §8) |
| `HasUnveilOptions()` / `ReadUnveilOptions()` | `bool` / `UnveilOptionList` | Die Angebote von The Well of Souls auf dem Bildschirm: Mods.dat-Id, HASH32 und Level jedes Angebots, die ausgewürfelten Werte, das Tier für das Item im Slot und dieses Item; `Status` = ihre Zahl (0 = keine auf dem Bildschirm), -1 oder -2 (desktop 396+, §8) |

### UiService
| Methode | Liefert | Zweck |
|---|---|---|
| `Read(addr)` | `UiElement` | Element-Felder (Rechteck, Flags, Kinderanzahl) |
| `GetChildren(addr)` | `std::vector<uintptr_t>` | Adressen der Kindelemente |
| `GetChildAt(addr, index)` | `uintptr_t` | Einzelnes Kind per Index |
| `FollowPath(root, indices, count)` | `uintptr_t` | Einen bekannten Indexpfad durchlaufen |
| `IsVisible(addr)` | `bool` | Das eigene Sichtbarkeits-Flag des Elements, nicht das seiner Vorfahren (§9) |
| `GetStringId(addr)` | `std::string` | Der angezeigte Text des Elements, lokalisiertes UTF-8 (dasselbe Feld wie `GetText`) |
| `GetText(addr)` | `std::string` | Der angezeigte Text des Elements, lokalisiertes UTF-8 |
| `ComputeScreenRect(addr, x, y, w, h)` | `bool` | Finales Rechteck im Bildschirmraum |
| `GetGameUiRoot()` | `uintptr_t` | Wurzel der In-Game-UI |
| `GetUiRoot()` | `uintptr_t` | Oberste UI-Wurzel |
| `GetCullValue()` | `int` | UI-Cull-Schwellwert des Hosts |
| `FindPanelByStringId(parent, stringId)` | `uintptr_t` | Das erste direkte Kind von `parent`, dessen angezeigter Text gleich `stringId` ist |
| `GetControlName(addr)` / `HasControlNames()` | `std::string` | Sprachunabhängiger Steuerelementname, `""`, wenn keiner vorhanden ist (desktop 365+); siehe §9 |
| `FindElements(root, text, match, maxDepth, visibleOnly, maxResults)` / `HasFindElements()` | `std::vector<uintptr_t>` | Begrenzte Breitensuche nach Steuerelementname, Präfix oder lokalisiertem Text; siehe §9 |

### RenderService
| Methode | Liefert | Zweck |
|---|---|---|
| `WorldToScreen(wx, wy, wz, sx, sy)` | `bool` | Perspektivische Projektion |
| `GridToLargeMap(gx, gy, worldZ, sx, sy)` | `bool` | Projektion auf das Large-Map-Overlay |
| `GridToMiniMap(gx, gy, worldZ, sx, sy)` | `bool` | Projektion auf die Minimap |
| `GetLargeMapTransform()` | `MapTransform` | Vorberechnete Transformation für gebündelte Mathematik |
| `GetMiniMapTransform()` | `MapTransform` | Dasselbe, für die Minimap |

### TerrainService
| Methode | Liefert | Zweck |
|---|---|---|
| `GetWalkableGrid()` | `WalkableGridHandle` | RAII-Handle auf die 4-Bit-pro-Kachel-Begehbarkeits-Bitmap |
| `GetHeightGrid()` | `HeightGridHandle` | RAII-Handle auf die Terrain-Höhen pro Kachel |
| `IsWalkable(gx, gy)` | `bool` | Eine Zelle des gepackten begehbaren Grids; Hosts ohne `GetAreaRooms` lesen das falsche Byte (dort `GetWalkableGrid()` dekodieren) |
| `GetTerrainHeight(gx, gy)` | `float` | Z-Wert im Weltraum |
| `GetWorldToGridConvertor()` | `float` | Umrechnungsfaktor Welt → Grid |
| `EnumerateTgtLocations(cb)` | — | Jede TGT-Instanz im aktuellen Gebiet besuchen |
| `GetAreaRooms()` | `AreaRooms` | Die generierten Räume des Gebiets, wie das Radar sie abgleicht: `.arm`-Pfad, Grenzen in Kacheln, Mittelpunkt im Grid; `{Supported, Ready, Revision, Rooms}`; siehe §11 |
| `GetAreaRoomsRevision(&ready)` | `uint64_t` | Revision der aktuellen Raumliste, `0`, solange sie nicht bereit ist; ein Wert ungleich null wird nie für eine andere Liste wiederverwendet; günstige Prüfung vor `GetAreaRooms()` |
| `AreaRoom::Matches(pattern)` | `bool` | Die `RoomPattern`-Regel des Radars: ganzer Name, ASCII-Groß-/Kleinschreibung ignoriert, nur `*` |

### MemoryService
| Methode | Liefert | Zweck |
|---|---|---|
| `Read(addr, buf, size)` | `bool` | Roher RPM |
| `ReadString(addr)` | `std::string` | Nullterminierter schmaler String |
| `ReadWString(addr)` | `std::wstring` | Nullterminierter Wide-String |
| `ReadStdWString(addr)` | `std::wstring` | Liest einen spielseitigen `std::wstring`-Container (mit SSO-Unterstützung) |
| `ReadStdVector(addr, elemSize, maxElems)` | `std::vector<uint8_t>` | Rohbytes; reinterpretieren als Ihr Typ |
| `GetBaseAddress()` | `uintptr_t` | Basis des Spielmoduls |
| `GetModuleSize()` | `uintptr_t` | Größe des Spielmoduls |
| `GetPatternAddress(name)` | `uintptr_t` | Lookup eines benannten Patterns |

### LogService
| Methode | Zweck |
|---|---|
| `Debug / Info / Warn / Error(msg)` | Auf der entsprechenden Ebene emittieren |
| `Log(level, msg)` | Beliebige Level-Zeichenkette |

### EventsService
| Methode | Liefert | Zweck |
|---|---|---|
| `Subscribe(kind, cb)` | `Token` | Generischer Dispatch |
| `OnAreaChange / OnFrame / OnGameAttached / OnGameDetached(cb)` | `Token` | Einzeilen-Abonnement-Helfer |
| `Unsubscribe(token)` | — | Ein Abonnement beenden; das Ausschalten des Plugins legt es nur still, das Entladen beendet es (§12) |

### OverlayService
| Methode | Liefert | Zweck |
|---|---|---|
| `SetIncludeSleepingEntities(enable)` | — | Opt-in, um `EntityState::Useless`-Entities in `EntitiesService.Enumerate` zu empfangen |
| `SetWantsOverlayInput(enable)` | — | Overlay auffordern, Mausklicks abzufangen, anstatt klick-transparent zu sein |
| `SetEntityScanFlags(flags)` / `HasEntityScanFlags()` | — | Den Entity-Scan des Hosts erweitern (`EntityScan::IncludeSleeping`, `EntityScan::StashObjects`); desktop 365+ |
| `HasInfoWindows()`; `PluginSDK::InfoWindow` (`PluginInfoWindow.h`) | — | Ein Informationsfenster mit dem Zahnrad-Menü des Hosts (fixieren, aus dem Spiel nehmen, Position zurücksetzen, schließen) und vom Host gemerkten Positionen; desktop 366+ |

Alle sind idempotent, plugin-spezifisch, OR-aggregiert mit Host + anderen Plugins, werden bei Deaktivierung/Entladen automatisch zurückgesetzt. Siehe Abschnitt 13 für das vollständige Muster (einschließlich des Hintergrund-Draw-List-Vorbehalts für Map-Picker-Plugins).

### FlasksService
| Methode | Liefert | Zweck |
|---|---|---|
| `GetFlask(slot)` | `std::optional<Flask>` | Lebens-/Mana-Kolben nach Gürtel-Slot (0=Lebenskolben, 1=Manakolben); `nullopt` außerhalb des Bereichs oder nicht im Spiel |
| `GetCharm(slot)` | `std::optional<Charm>` | Talisman nach Gürtel-Slot (0..2); `nullopt` außerhalb des Bereichs oder nicht im Spiel |
| `AllFlasks()` | `std::vector<Flask>` | Alle Kolben-Slots inkl. leerer (`FlaskSlotCount()` Einträge) |
| `AllCharms()` | `std::vector<Charm>` | Alle Talisman-Slots inkl. leerer (`CharmSlotCount()` Einträge) |
| `FlaskSlotCount()` | `int32_t` | Anzahl der Kolben-Slots (2 in POE2) |
| `CharmSlotCount()` | `int32_t` | Anzahl der Talisman-Slots (3 in POE2) |

Siehe Abschnitt 8 („Kolben & Talismane") für die `Flask`- / `Charm`-Feldtabellen und die Einschränkung von `PerUseEffective`.

### PricesService
| Methode | Liefert | Zweck |
|---|---|---|
| `LookupPrice(name)` | `PriceResult` | Unscharfe host-seitige Preisabfrage nach Anzeigename (`found`, `chaos`, `divine`, `exalt`, `category`) |
| `LookupPriceByItem(item, &englishName)` | `PriceResult` | Preis nach Item-Identität (Seltenheit, Unique-Name, Basispfad), in jeder Spielsprache gleich; `englishName` (optional) erhält den englischen Namen, unter dem nachgeschlagen wurde; `found == false` und `""` auf einem Host älter als 371; siehe §14 |
| `CanLookupByItem()` | `bool` | Der Host bepreist Items nach ihrer Identität (desktop 371+) |
| `GetRates()` | `PriceRates` | Divine / Exalted → Chaos-Umrechnungskurse |
| `GetStatus()` | `PriceStatus` | `loaded`-Tor + Zähler pro Kategorie (`catsOk` / `catsPending` / `catsFailed`) |
| `GetRevision()` | `uint64_t` | Revision von Preisstand, Auswahl und Überschreibungen; verwerfen Sie Preis- und Beschriftungs-Caches, wenn sich eine Revision ungleich null ändert, auch wenn die Umrechnungskurse gleich bleiben. Liefert `0`, wenn ein älterer Host den optionalen Callback nicht bereitstellt. |

### RuneshapeService
| Methode | Liefert | Zweck |
|---|---|---|
| `Runeshapes()` | `std::vector<Runeshape>` | Alle aufgelösten Expedition2Encounter-Geräte (id, Farbe, Anker, `bestIndex`) |
| `Rewards(entityId)` | `std::vector<RuneshapeReward>` | Belohnungsslots pro Gerät, jeweils über den Prices-Service bewertet |

### AtlasService
| Methode | Liefert | Zweck |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Adresse des Atlas-Panels; `0` = nicht vorhanden |
| `Nodes(detail)` | `std::vector<AtlasNode>` | Alle Atlas-Knoten (Gitterkoordinaten, `marker`, `mapState`) |
| `Connections()` | `std::vector<AtlasConnection>` | Adjazenz pro Anker (viewport-abhängig) |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `0` = aufgedeckte Rite-Linien-Karten, `1` = gewählte Anker |
| `GetLineSeed()` | `uint32_t` | Seed der Rite-Belohnungsauswahl (`0` = keiner) |
| `Weights()` | `std::vector<AtlasWeight>` | Rohe Eignungs-Gewichtszeilen (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | Anzeigename des Knotens (`""`, wenn nicht auflösbar) |

### SekhemaService
| Methode | Liefert | Zweck |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Vom Host aufgelöstes Trial-Panel; `0` = nicht vorhanden |
| `ProbeFloor(uiAddress)` | `int` | Ebenenzahl der FloorData (`0` = keine Trial-Etage); günstiger Vorfilter |
| `GetFloor(panel)` | `SekhemaFloor` | Etagen-Header (`layerCount`, `roomCounts`, `choices`, `counter`) |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | Statischer Raum-Graph in `(layer, index)`-Reihenfolge |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | Content-FK-Zeilen pro Raum (`rowId` / `rowName`) |
| `GetRoomUsedFlag(sm)` | `int` | `1`=benutzt, `0`=aktiv, `-1`=nicht lesbar |
| `GetStateMachineValue(sm, i, out)` | `bool` | Ein Shared-State-Wert (Definitionsreihenfolge) |
| `GetUiStringId(uiAddress)` | `std::string` | Der angezeigte Text des Elements, wie `Ui.GetText`, auf 255 Bytes gekürzt |

### GamepadService
| Methode | Liefert | Zweck |
|---|---|---|
| `IsSupported()` | `bool` | Der Host bietet Plugins Controller-Ausgabe (desktop 366+) |
| `RequestOutput(enable)` | `bool` | Controller-Ausgabe anfragen oder zurückziehen (ein Zurückziehen lässt los, was dieses Plugin hält); `false` auf einem älteren Host, für ein Plugin, das nicht aktiviert ist, oder wenn keiner der 16 Ausgabeplätze frei ist |
| `Pulse(button, holdMs = 100, holdLeftTrigger = false)` | `GamepadPulseResult` | Eine Taste 100–9950 ms lang drücken: `Admitted`, `Refused`, `NotRequested`, `HostAutomation`, `NotEnabled`, `BadArgument`, `Unsupported` |
| `Cancel()` | — | Alle Tasten loslassen, die die Tastendrücke dieses Plugins noch halten (nie die eines anderen) |
| `GetState()` | `GamepadState` | `Status`, `Port`, `ControllerUi`, `Requested`, `Ready()` |

Die Anfrage gilt pro Plugin und wird bei Deaktivierung/Entladen verworfen. Siehe Abschnitt 13 („Controller-Ausgabe") für die Regeln.

### LanguageService
| Methode | Liefert | Zweck |
|---|---|---|
| `IsSupported()` | `bool` | Der Host beantwortet Programm- und Spielsprache, die Kit-Texte und die Spieldaten-Revisionen (desktop 371+) |
| `UiLanguage(&revision)` | `std::string` | Die Programmsprache als Programmcode (`en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW`); `revision` (optional) ändert sich jedes Mal, wenn der Host eine Sprache lädt; `"en"` und `0` auf einem älteren Host |
| `GameLanguage()` | `GameLanguageInfo` | Die Sprache des Spielclients: `gameCode` (`en`, `ru`, `pt-BR`, `zh-TW`, `ko-KR`, ...), `csdName` (`English`, `Russian`, ...: das Sprachargument von `FormatStatLocalized`), `revision` (ändert sich nur, wenn sich die Sprache ändert), `known` (`false` und Englisch auf einem älteren Host) |
| `GameString(id, gameCode = nullptr)` | `std::string` | Der eigene UI-Text des Spiels (ClientStrings) für `id` in einer Spielsprache (`nullptr` = die aktuelle); `""`, wenn unbekannt oder auf einem älteren Host |
| `GameDataRevision(group)` | `uint64_t` | Generation einer installierten Spieldaten-Gruppe (`PSDK_GAMEDATA_GROUP_RADAR_ICONS`, `PSDK_GAMEDATA_GROUP_DAT_SCHEMA`): Laden Sie neu, was Sie daraus abgeleitet haben, wenn sie sich ändert; `0` = noch keine Daten, eine unbekannte Gruppe oder ein älterer Host |
| `HostText(key)` | `std::string` | Der Text des Hosts für einen `plugin_kit_*`-Schlüssel in der Programmsprache (die Beschriftungen, die `PluginUi.h` selbst zeichnet); `""` für jeden anderen Schlüssel oder auf einem älteren Host |

Die eigenen Texte Ihres Plugins laufen über `PluginSDK::I18n::Tr` / `TrF` / `TrId` / `Language()` / `Revision()` (`PluginI18n.h`). Siehe Abschnitt 5 („Programm- und Spielsprache", „Lokalisierung").

---

## 24. Versionierung

`PluginAbi.h` definiert:

```cpp
constexpr int PLUGIN_SDK_VERSION = 6;
```

Der Host vergleicht vor `CreatePlugin` die `sdk_version` aus Ihrem Info-Block (`PluginSDK_GetInfo`, §26) mit seiner eigenen `PLUGIN_SDK_VERSION`; bei einer Abweichung wird das Plugin abgelehnt. `GetSDKVersion()` ist eine Hilfsfunktion der Basisklasse, die der Host nicht aufruft.

Die SDK-Version ist nicht die Version Ihres Plugins. Die eigene `X.Y.Z`-Version des Plugins steht in `POEFIXER_PLUGIN_INFO` und steuert die Updates (§26, §28); `PluginSDK_GetInfo` meldet außerdem die SDK- und ImGui-Version, mit der die DLL gebaut wurde, und der Host prüft beide vor `CreatePlugin`.

Der Host prüft außerdem `HostAbi::version` und `HostAbi::size_bytes` innerhalb von `PluginSDK_AttachHost` (durch `PluginSDK.h` inline definiert, wenn `PLUGIN_EXPORTS` gesetzt ist). Stimmt eines der Felder nicht mit dem überein, gegen das das Plugin gebaut wurde, ist `ctx()` funktionslos. Der Basisklassen-Accessor `HostCompatible()` meldet in diesem Fall `false`, und jedes Plugin, das sich höflich verhalten will, sollte den Dienst verweigern:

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

## 25. Beispiel-Plugins

Vier Plugins sind dafür gedacht, als Dokumentation gelesen zu werden:

- **[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)** – Breitenschau über die gesamte Oberfläche. Ein Plugin, das nahezu jeden Service berührt, organisiert in 11 `examples/Example*.h`-Unterdateien (Area & Vitals, Buffs, Entities, Inventory, Memory, UI Explorer, Component Reader, Render, Terrain, Events, Log) plus ein Abdeckungs-Übersichts-Banner. Lesen Sie dies, wenn Sie sehen möchten, wie ein Service in seinem Kontext *verwendet* wird.

- **[`Plugins/Radar/`](https://github.com/POEFixer/Radar)** – fokussiertes Praxisbeispiel. ~200 Zeilen. Ein Radar-Overlay, das vollständig auf dem öffentlichen SDK aufbaut – keine Offsets, keine rohen Memory-Reads. Zeichnet die begehbare Karte sowie Punkte pro Entity über `Render.GridToLargeMap`. Lesen Sie dies, wenn Sie den *minimalen* Code für ein bestimmtes Ergebnis sehen möchten.

- **[`Plugins/FarmCounter/`](https://github.com/POEFixer/FarmCounter)** – Farm-Tracker. Kartenrunden, Beutewert über `ctx()->Prices`, Gebietsmodifikatoren über `ctx()->Game.GetAreaMods`, Inventar-Snapshots, ein mitgelieferter SQLite-Verlauf und ein Overlay. Zeigt, wie man Persistenz und ein Overlay in einer DLL ausliefert.

- **[`Plugins/NinjaPricer/`](https://github.com/POEFixer/NinjaPricer)** – Overlay für Item-Preise. Bepreist Items im Inventar und am Boden über den gemeinsamen Preisdienst des Hosts (`ctx()->Prices`, §14), ohne eigenen Netzwerkcode, dazu ein Belohnungsfenster pro Runeshape (`ctx()->Runeshape`, §15). Zeigt Inventar-Iteration und Preisermittlung auf Basis der Host-Dienste in einem realen Arbeitsablauf.

Jedes offizielle Plugin ist ein öffentliches Repository unter [github.com/POEFixer](https://github.com/POEFixer); die aktuelle Liste steht im Plugin-Katalog ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)).

---

## 26. Plugin-Informationen und Versionen (Pflicht)

Jedes Plugin beschreibt sich einmal mit `POEFIXER_PLUGIN_INFO`. Das Makro erzeugt die exportierte Funktion `PluginSDK_GetInfo`, die POEFixer **vor** `CreatePlugin` aufruft. Eine DLL ohne sie wird nicht geladen.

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

Schreiben Sie es genau einmal pro Plugin, im globalen Gültigkeitsbereich einer `.cpp`, nach dem Einbinden von `PluginSDK.h` und `imgui.h`. Nur String-Literale, ein Argument pro Zeile: Die Veröffentlichungswerkzeuge lesen das Makro aus dem Quelltext.

| Feld | Bedeutung |
|---|---|
| ID | Ordnername = DLL-Name (`Plugins/FarmCounter/FarmCounter.dll`). 1-64 Zeichen aus `A-Z a-z 0-9 _`. Eine ID, die vom Ordnernamen abweicht, wird trotzdem geladen, mit einer Warnung. |
| Anzeigename | UTF-8. Erscheint als Titel des Plugin-Tabs, im Plugin-Manager und im Plugin-Katalog. Verwenden Sie normale Wörter mit Leerzeichen (`"Farm Counter"`); `GetName()` bleibt der interne Name. |
| Version | `X.Y.Z`: X hat 1-3 Ziffern ohne führende Null, Y und Z genau eine Ziffer. Kein Präfix, kein Suffix (`1.0.0`, nicht `v1.0.0` oder `1.0.0-beta`). |
| Autor | UTF-8, wird im Plugin-Manager angezeigt. |
| Beschreibung | Ein kurzer Satz (höchstens 200 Bytes), der Spielern sagt, was das Plugin ihnen bringt. Wird im Plugin-Manager und im Katalog angezeigt. |

**Versionsnummern.** Jede Veröffentlichung erhöht die letzte Ziffer um eins, eine 9 wird übertragen: `1.0.8` → `1.0.9` → `1.1.0`, `1.9.9` → `2.0.0`. POEFixer bietet ein Update nur an, wenn die veröffentlichte Version höher ist als die installierte, daher braucht jede Veröffentlichung eine neue Nummer.

Das Makro prüft ID, Versionsformat und Beschreibungslänge zur Kompilierzeit (`static_assert`), ein falscher Wert bricht den Build also mit einer verständlichen Meldung ab. Das Plugin kann seinen eigenen Block lesen, etwa um seine Version anzuzeigen: `PluginSDK_GetInfo()->version`.

**Was POEFixer ablehnt.** Der Host liest den Block vor `CreatePlugin` und lädt die DLL nicht, wenn:

- die DLL kein `PluginSDK_GetInfo` hat (sie wurde für ein POEFixer älter als 364 gebaut);
- der Block beschädigt ist oder das Lesen abstürzt;
- `sdk_version` von `PLUGIN_SDK_VERSION` des Hosts abweicht;
- `imgui_version_num` von `IMGUI_VERSION_NUM` des Hosts abweicht;
- Version oder ID gegen die obigen Regeln verstoßen.

Ein abgelehntes Plugin bleibt mit dem Grund in der Liste, und sein Tab sowie der Plugin-Manager bieten das Update an. Die ImGui-Prüfung gibt es, weil ein Plugin seine eigene Kopie von Dear ImGui kompiliert (§3), aber in den ImGui-Kontext des Hosts zeichnet. Die Strukturen des Kontexts ändern sich zwischen ImGui-Versionen, daher würde ein mit einer anderen Version gebautes Plugin den Oberflächenzustand des Hosts beschädigen oder das Overlay abstürzen lassen.

**Nach `CreatePlugin`** lehnt der Host ein Plugin ab, dessen Antworten nicht von diesem SDK stammen können: `CreatePlugin` liefert kein brauchbares Objekt, `PluginSDK_AttachHost` oder `GetName()` stürzt ab, oder `GetName()` liefert etwas anderes als einen lesbaren Text von höchstens 256 Bytes ohne Steuerzeichen (ein Nullzeiger ist erlaubt: dann gilt der Ordnername). Das passiert bei einer DLL, die mit einem Compiler mit anderer C++-ABI als Visual C++ (MinGW / GCC, clang im GNU-Modus) oder mit einer geänderten `PluginSDK.h` gebaut wurde. Der Host ruft ein solches Plugin nicht mehr auf und hält seine DLL bis zum Programmende geladen, daher wirkt ein Update davon erst beim nächsten Start. Bauen Sie mit Visual C++ (v143, x64) und unveränderten SDK-Headern.

**Ein Plugin, das beim Laden das Programm beendet** (ein Absturz, den kein Exception-Handler abfängt, etwa ein beschädigter Heap, oder ein Beenden aus Plugin-Code während `DllMain`, `CreatePlugin` oder des `OnEnable` eines Starts), wird beim nächsten Start übersprungen. Der Benutzer sieht den Grund in seinem Tab und kann es erneut laden; ein neuer Build der DLL wird von selbst wieder geladen.

**Ein Plugin, das das laufende Programm abstürzen lässt oder einfriert**, wird benannt und gemerkt (POEFixer 415+). Liegt der erste Frame eines Absturzes nach dem Code von Windows und der C++-Laufzeit in deiner DLL (in jedem Thread, auch deinen eigenen: zum Beispiel eine Ausnahme, die einen deiner Callbacks oder Threads verlässt), oder reagiert das Programm innerhalb deines Frame-Callbacks (`Events.Subscribe` mit `Frame`) oder deines `DrawUI` nicht mehr, rechnet der nächste Start es deinem Plugin an. Beim ersten Mal in 7 Tagen wird der Nutzer einmal informiert. Beim zweiten Mal innerhalb von 7 Tagen startet das Programm ohne dein Plugin (die Wahl des Nutzers, es zu verwenden, bleibt erhalten), bis der Nutzer in seinem Tab auf **Wieder einschalten** klickt; danach hält es bei späteren Starts nur ein neuer Absturz oder ein neues Einfrieren an. Ein neuer Build deiner DLL (ein Update) beginnt die Zählung neu, und eine Woche ohne Vorfall löscht sie. Die Katalog-Plugins des Programms folgen derselben Regel. Fange also jede Ausnahme in deinen eigenen Threads und Callbacks ab, lass nie eine einen Thread oder einen Windows-Callback verlassen, und halte Frame-Callbacks und `DrawUI` kurz.

---

## 27. Plugin-UI-Kit (`PluginUi.h`)

`POEFixer/plugin_sdk/PluginUi.h` gibt Plugin-Einstellungen dasselbe Aussehen wie die eigenen Tabs von POEFixer (Health Bars, Atlas). Es besteht nur aus einem Header und hängt nur von `imgui.h` und `PluginI18n.h` ab. Die Farben kommen aus dem aktuellen ImGui-Stil, den der Host aus dem Theme des Nutzers füllt; so folgt ein Plugin jedem Theme, ohne es zu benennen. Übergeben Sie Ihre eigenen Texte über `I18n::Tr` (§5, „Lokalisierung"); die wenigen eigenen Beschriftungen des Kits folgen bereits der Programmsprache.

| Helfer | Was er bietet |
|---|---|
| `BeginCard(id)` / `EndCard()` | Eine umrandete Karte pro Abschnitt, innen gepolstert, damit nichts einen Rand berührt |
| `Heading(icon, title, help)` | Abschnittstitel in Akzentfarbe über einem Trenner (`icon` darf `nullptr` sein); das optionale `help` setzt ein `?` mit der längeren Erklärung direkt hinter den Titel, in eine Lücke vor der Linie |
| `Hint(text)` | Eine umbrochene Zeile ergänzender Erklärung |
| `Tip(text)`, `HelpMarker(text)` | Umbrochener, mehrzeiliger Tooltip für das letzte Element (auch wenn es deaktiviert ist); eine `?`-Markierung neben einem Steuerelement mit der längeren Erklärung (für einen Abschnittstitel nehmen Sie das `help` von `Heading`) |
| `Check(label, id, &value, tip)` | Checkbox mit stabiler `###id` und Tooltip |
| `LabelColumn`, `Row(label)`, `RowNoWidth(label)` | Eine gemessene Beschriftungsspalte pro Block von Zeilen mit Beschriftung links; `Row` setzt auch eine sinnvolle Steuerelementbreite |
| `SliderIntRow`, `SliderFloatRow` | Beschriftung, begrenzter Schieberegler und Tooltip in einem Aufruf |
| `SubtleButton`, `ButtonWidth`, `AlignRight` | Unauffällige Nebenschaltfläche, gemessene Schaltflächenbreite, Rechtsausrichtung |
| `Swatch`, `Combo`, `InputString`, `InputStringMultiline` | Farbfeld, Combo mit stabilen Eintrags-IDs, Textfelder für `std::string` |
| `ConfirmPopup(id, text)` | Kleine nicht-modale Bestätigung (öffnen mit `ImGui::OpenPopup(id)`) |
| `StatusPill(text, color)` | Kleiner abgerundeter Statuschip ("Live", "Off") |
| `HotkeyCapture(id, &vk, tip)`, `KeyName(vk)` | Tastenbelegungs-Schaltfläche: anklicken, dann eine Taste oder Maustaste drücken (rechts, Mitte, 4, 5); Esc bricht ab, **Clear** entfernt die Belegung. Speichert einen Windows-Virtual-Key-Code |
| `Disclosure(label, id, open)` | Unauffällige aufklappbare Zeile innerhalb einer Karte (kein `TreePop`) |
| `BeginDiagnostics(tip, id)` / `EndDiagnostics()` | Der Diagnoseabschnitt des Plugins: eine eigene Karte, deren einzige Zeile (Käfer-Symbol, **Diagnostics**) ihn öffnet. Zeichnen Sie den Inhalt und rufen Sie `EndDiagnostics()` nur auf, wenn `true` zurückkam; bei `false` ist die Karte schon geschlossen |
| `IsCapturingHotkey()`, `IsWaitingForKey()` | `IsCapturingHotkey()` ist wahr, solange eine Taste belegt wird und bis die belegte Taste losgelassen ist: eigene Hotkeys währenddessen pausieren. `IsWaitingForKey()` ist nur wahr, solange die Schaltfläche auf eine Taste wartet |
| `WideEnoughForTwoColumns()` | Ob noch zwei Spalten passen |
| `TextOutlined`, `Panel`, `PanelPadding`, `SnapPx` | Zeichnen im Spiel-Overlay: pixelgenauer Text mit dunkler Kontur, das übliche durchscheinende Panel |

Eine Einstellungskarte:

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

Layoutregeln:

1. **Karten.** Eine Karte pro Abschnitt, `ImGui::Spacing()` zwischen Karten. Kein Text, kein Feld und keine Schaltfläche berührt den Rand des Tabs, eines Fensters oder einer Karte.
2. **Beschriftungsspalte.** Zeilen mit Beschriftung links in einem Block teilen sich eine `LabelColumn`, die aus allen Beschriftungen des Blocks gebaut wird. Nie feste Positionen oder Breiten wie `SameLine(120)` oder `PushItemWidth(80)`.
3. **Tooltips.** Jedes Steuerelement, dessen Wirkung nicht offensichtlich ist, bekommt ein `Tip(...)`. Tooltips werden umbrochen (etwa 30 em) oder mit `\n` geteilt. Längere Details gehören hinter ein `?`, nicht in die Beschriftung: bei einem Abschnitt in `Heading(icon, title, help)`, bei einem Steuerelement in `HelpMarker` (ein `HelpMarker` nach einer Überschrift würde in deren Zeile landen).
4. **Abhängige Steuerelemente** werden mit `ImGui::BeginDisabled()` / `EndDisabled()` abgeblendet, nie ausgeblendet.
5. **Stabile IDs.** Verwenden Sie `Check(label, id, ...)` oder `"Text###id"`, damit eine geänderte Beschriftung das Steuerelement nie zurücksetzt.
6. **Zwei Spalten** nur, wenn `WideEnoughForTwoColumns()`; sonst die Karten untereinander stapeln.
7. **Hotkeys** nutzen `HotkeyCapture`, das einen Virtual-Key-Code speichert, den Sie an `GetAsyncKeyState` übergeben können.
8. **Overlay-Text** nutzt `TextOutlined` (auf jedem Untergrund lesbar) und `Panel` für Hintergründe.
9. **Kein `ImGui::BeginPopupModal`:** Das Overlay kann den Hintergrund eines Modals nicht treffen. Verwenden Sie `ConfirmPopup` oder `ImGui::BeginPopup`.
10. **Schmal und groß prüfen.** Machen Sie das POEFixer-Fenster schmal und probieren Sie Font Scale 0.8 bis 1.5: Nichts darf sich überlappen oder abgeschnitten werden.
11. **Diagnostics** (Probeläufe, Scan-Zustand, was das Plugin sieht) kommen ganz ans Ende, innerhalb von `BeginDiagnostics` / `EndDiagnostics`, damit sie in jedem Plugin gleich aussehen.

[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) nutzt das Kit für seinen Einstellungstab und ist das Referenzlayout.

---

## 28. Verteilung und Updates

**Build.** Kompilieren Sie die SDK-eigene Kopie von Dear ImGui 1.93.0 aus `POEFixer/imgui/` (§3), nie eine andere ImGui-Kopie oder -Version: Der Host lehnt ein Plugin ab, das mit einem anderen `IMGUI_VERSION_NUM` gebaut wurde (§26). Bauen Sie Release x64 ohne Debug-Informationen, damit die DLL keinen PDB-Verweis und keine lokalen Ordnerpfade enthält.

**Veröffentlichung.** Veröffentlichen Sie jede Version als GitHub-Release:

- Tag `v<Version>`, dieselbe Nummer wie in `POEFIXER_PLUGIN_INFO` (`v1.2.3` für `"1.2.3"`);
- ein Asset `<Name>.zip` mit `Plugins/<Name>/<Name>.dll` und allen Laufzeitdateien, die Ihr Plugin braucht, unter `Plugins/<Name>/` (zum Beispiel `Plugins/SekhemaHelper/resources/`). Sonst darf nichts im Zip sein: Ein Eintrag außerhalb von `Plugins/<Name>/` lässt das ganze Paket ablehnen;
- keine PDB-Dateien und keine Dateien mit Ihren lokalen Pfaden;
- Release-Notizen als `- `-Aufzählungszeilen; POEFixer zeigt sie unter "What's new".

Ein Update ersetzt nur die Dateien aus dem Zip und behält alle anderen Dateien im Plugin-Ordner. Liefern Sie keine Dateien aus, die Ihre Nutzer ändern (Einstellungen, Verlauf): Legen Sie sie zur Laufzeit an, damit ein Update sie nie überschreibt.

**Wie Spieler es installieren.**

- **Offizielle Plugins** stehen im POEFixer-Plugin-Katalog ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)). Spieler installieren sie unter **Plugins → Plugin Manager → Available**; der Download wird gegen die SHA-256 des Katalogs geprüft.
- **Ihr eigenes Plugin** lässt sich über **Plugins → Plugin Manager → Add from GitHub** mit der Adresse Ihres Repositorys installieren. Dafür muss der Repository-Name der Plugin-ID entsprechen, das neueste Release das Tag `vX.Y.Z` tragen und sein Asset `<Repo>.zip` heißen (höchstens 64 MiB). Eine ID, die schon im offiziellen Katalog steht, lässt sich so nicht hinzufügen. Bitten Sie Spieler, nur Plugins von Autoren hinzuzufügen, denen sie vertrauen.

POEFixer prüft den Katalog und die hinzugefügten Repositorys beim Start und im vom Spieler gewählten Intervall. Es bietet ein Update an, wenn die Version des neuesten Releases höher ist als die installierte; das Update wird heruntergeladen, geprüft und das Plugin an Ort und Stelle neu geladen, wobei Einstellungen und Ein/Aus-Zustand erhalten bleiben. Ein über den Plugin-Manager installiertes Plugin ist sofort eingeschaltet; ein von Hand nach `Plugins/` kopiertes Plugin startet ausgeschaltet.

---

## Inventar-Snapshots (SDK v6, 2026-09-13)

`ctx()->Inventory.ReadSnapshot(inventoryId)` liefert einen kohärenten `PluginSDK::InventorySnapshot`:

| Feld | Bedeutung |
|---|---|
| `Supported` | Der Host stellt diesen optionalen SDK-v6-Callback bereit. |
| `Ready` | Das angeforderte Inventar hat einen echten Item-Scan, der zum aktuellen Gebiet der gehaltenen Veröffentlichung gehört. |
| `ScanStamp` | Opakes Token, das den abgeschlossenen Scan dieses Inventars identifiziert; null, wenn nicht verfügbar. Nur auf Gleichheit vergleichen. |
| `AreaChangeCounter` | Gebiets-Token dieser gehaltenen Veröffentlichung; mit dem Game-Snapshot vergleichen, den Ihr Verbraucher verwendet. |
| `Value` | Inventar-Metadaten sowie eigene Kopien von Items und Strings aus derselben Veröffentlichung; leer, wenn nicht bereit. |

Ein bereites Ergebnis mit `Value.Items.empty()` belegt ein leeres Inventar. Ein ungelesenes, fehlendes, abgekoppeltes, gebietsveraltetes oder unvollständiges Ergebnis hat `Ready == false`; behandeln Sie es nicht als leer. Der Aufruf liest einen Cache: `Scan(id)` bleibt eine asynchrone Anfrage, und wiederholte Lesevorgänge desselben abgeschlossenen Scans liefern denselben `ScanStamp`. Verbraucher, die zwei übereinstimmende Scans benötigen, müssen auf zwei verschiedene Stamps ungleich null warten. Interpretieren Sie den Stamp nicht als Uhr und leiten Sie daraus kein Alter ab.

Die Inventarveröffentlichung kann neuer sein als ein separat abgerufener Game-Snapshot. Bevor Sie einen Scan einer Karte oder Sitzung zuordnen, verlangen Sie, dass sein `AreaChangeCounter` mit diesem Game-Snapshot übereinstimmt. Verwerfen Sie eine Abweichung, ohne ihren `ScanStamp` zu verbrauchen. Diese Prüfung gilt auch für Peeks beim Sitzungs-Reset, die vor dem nächsten Spiel-Frame erfolgen.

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

Die ABI fügt am Ende nur `HostAbi::read_inventory_snapshot` hinzu; das SDK prüft den vollständigen `size_bytes`-Umfang, bevor es den Zeiger liest. Die SDK-Version bleibt 6. `InventoryAbi`, `InventoryServiceAbi` und das bestehende Verhalten von `Get`, `GetAll`, `GetItems` und `Scan` bleiben unverändert. Kein Aufrufer sollte eine separate Bereitschaftsprüfung mit der Legacy-Enumeration kombinieren, um diese Garantie nachzubauen.


---

[← Home](Home)
