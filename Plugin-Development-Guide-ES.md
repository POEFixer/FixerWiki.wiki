[← Home](Home)

---

# Guía de Desarrollo de Plugins

Los plugins de POEFixer son DLLs nativas en C++ cargadas en tiempo de ejecución desde `Plugins/<PluginName>/<PluginName>.dll`. Leen el estado del juego en vivo, dibujan superposiciones con ImGui, persisten su propia configuración y se suscriben a eventos del anfitrión.

---

## 1. Visión general

El SDK de plugins tiene una arquitectura de tres capas:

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

- Los autores de plugins incluyen exactamente una cabecera: `POEFixer/plugin_sdk/PluginSDK.h`.
- Esa cabecera declara todo dentro del espacio de nombres `PluginSDK::` e importa internamente la ABI de C desde `PluginAbi.h`. Puedes mencionar que la última existe; casi nunca tendrás que mirarla.
- Todos los contenedores `std::*` viven dentro de la DLL del plugin. Solo POD cruza la frontera del anfitrión. Esto significa que un plugin compilado con una versión de toolchain no puede enredarse con la STL del anfitrión — los únicos tipos compartidos son enteros, flotantes, punteros y pequeñas estructuras.

Encuentra las cabeceras del SDK en:

- `POEFixer/plugin_sdk/PluginSDK.h` — el envoltorio C++ que utilizan los autores de plugins.
- `POEFixer/plugin_sdk/PluginAbi.h` — la ABI pura en C que está por debajo.

Plugins de referencia incluidos con el repositorio (léelos como documentación): `Plugins/ExamplePlugin/`, `Plugins/Radar/`, `Plugins/FarmCounter/`, `Plugins/NinjaPricer/`. Cada uno es un repositorio público en [github.com/POEFixer](https://github.com/POEFixer).

---

## 2. Plugin hola-mundo

Plugin mínimo que se carga e imprime un mensaje en el registro del anfitrión:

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

Compílalo como `Plugins/Hello/Hello.dll`, reinicia el anfitrión y actívalo en su pestaña dentro de **Plugins**. `POEFIXER_PLUGIN_INFO` es obligatorio: sin él, POEFixer rechaza la DLL (§26).

---

## 3. Configuración del proyecto

Usa [`Plugins/ExamplePlugin/ExamplePlugin.vcxproj`](https://github.com/POEFixer/ExamplePlugin/blob/master/ExamplePlugin.vcxproj) como plantilla canónica. Los ajustes esenciales:

- **Tipo de configuración:** DynamicLibrary
- **Conjunto de herramientas de plataforma:** v143 (Visual Studio 2022)
- **Conjunto de caracteres:** Unicode
- **Estándar del lenguaje:** `stdcpp20`
- **Biblioteca en tiempo de ejecución:** `MultiThreadedDLL` (Release) / `MultiThreadedDebugDLL` (Debug). DEBE coincidir con el anfitrión.
- **Definiciones del preprocesador:** `PLUGIN_EXPORTS;NDEBUG;_WINDOWS;_USRDLL;_CRT_SECURE_NO_WARNINGS`
- **Directorios de inclusión adicionales:** `$(SolutionDir)POEFixer`
- **Directorio de salida:** `$(SolutionDir)x64\Release\Plugins\<YourPlugin>\`
- **Nombre del objetivo:** debe coincidir con el nombre de la carpeta (`Plugins/MyPlugin/` → `MyPlugin.dll`)

El anfitrión escanea cada subcarpeta en `Plugins/` y busca `<FolderName>.dll`. La DLL debe exportar cuatro símbolos:

- `CreatePlugin` — fábrica; devuelve `PluginSDK::Plugin*`.
- `DestroyPlugin` — destructor; recibe `PluginSDK::Plugin*`.
- `PluginSDK_AttachHost` — conecta el `Context`. Definido por ti dentro de `PluginSDK.h` y emitido automáticamente cuando se establece `PLUGIN_EXPORTS`.
- `PluginSDK_GetInfo` — el id del plugin, su nombre visible, su versión y la versión de ImGui con la que se compiló. Lo emite `POEFIXER_PLUGIN_INFO(...)` (§26).

Disposición recomendada del código fuente:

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

`Directory()` devuelve una ruta absoluta UTF-8 enraizada en el directorio del EXE del anfitrión — no antepongas tú mismo la ruta del EXE. La cadena del directorio se almacena por valor dentro de `PluginSDK::Plugin`, así que sobrevive a las reasignaciones de contenedores del anfitrión y a los ciclos de recarga sin problemas de tiempo de vida.

Para las operaciones con el sistema de archivos, prefiere **`DirectoryPath()`** a `Directory()`. `DirectoryPath()` devuelve un `std::filesystem::path` construido mediante una conversión explícita UTF-8→wide. Pasar la cadena sin procesar de `Directory()` a `std::filesystem::path` o a `std::ifstream` deja que la página de códigos ANSI del sistema reinterprete los bytes, de modo que un anfitrión instalado en una carpeta de usuario con caracteres cirílicos o CJK produce una ruta corrupta y tus escrituras de configuración acaban fuera de la carpeta del plugin. Usa `Directory()` para mostrar y registrar; usa `DirectoryPath()` siempre que construyas una ruta o abras un archivo.

Cada plugin incluye `POEFixer/imgui/imgui.h` antes de `POEFIXER_PLUGIN_INFO`, que registra su versión. El SDK incluye Dear ImGui **1.93.0** en `POEFixer/imgui/`; compila exactamente esa copia, nunca otra copia o versión de ImGui, porque el anfitrión rechaza un plugin compilado con otra versión de ImGui (§26). Para dibujar, añade esto a `<ClCompile>` (el anfitrión también los enlaza, pero ImGui del lado del plugin es por DLL):

```
..\..\POEFixer\imgui\imgui.cpp
..\..\POEFixer\imgui\imgui_draw.cpp
..\..\POEFixer\imgui\imgui_tables.cpp
..\..\POEFixer\imgui\imgui_widgets.cpp
```

En `OnEnable`, `DrawUI` y `DrawSettings`, conéctate al contexto ImGui del anfitrión (puede ser distinto entre `DrawUI` y `DrawSettings`, véase la trampa 7 del §22):

```cpp
if (ctx()->ImGuiContext)
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
```

---

## 4. Ganchos del ciclo de vida

`PluginSDK::Plugin` es una clase base virtual. Sobrescribe estos métodos en tu plugin (en orden aproximado de llamada):

| Método | Cuándo se llama | Uso típico |
|---|---|---|
| `const char* GetName() const` | Una vez, justo después de la construcción | Devuelve el nombre para mostrar de tu plugin |
| `void OnEnable(bool isGameAttached)` | Cuando el usuario habilita el plugin (o al inicio si está persistido) | Cargar configuración, suscribirse a eventos, adjuntar contexto ImGui |
| `void DrawSettings()` | Cada frame mientras el panel de configuración del plugin está abierto | Controles ImGui para tu configuración |
| `void DrawUI()` | Cada frame mientras el plugin está habilitado | Dibujado de superposición ImGui (usa `ImGui::GetBackgroundDrawList()` para superposición del juego) |
| `bool WantsOverlay() const` | Consultado cada frame | Devuelve `true` si quieres el anfitrión en modo superposición (transparente al click) |
| `void SaveSettings()` | Cada 60 s (autoguardado del anfitrión), al deshabilitar y al cerrar el anfitrión | Persistir configuración a disco |
| `void OnDisable()` | Cuando el usuario deshabilita, o al apagar el anfitrión | Liberar recursos, desuscribir eventos |

Solo `GetName` es obligatorio; el resto tiene valores predeterminados seguros.

Antes de `CreatePlugin`, el anfitrión lee el bloque de información del plugin (§26) y rechaza una DLL sin él, o compilada para otra versión del SDK o de ImGui. Justo después de `CreatePlugin`, el anfitrión lee lo que devuelve `GetName()` como datos no fiables: cualquier cosa que no sea un texto legible de 256 bytes como máximo sin caracteres de control hace que se rechace el plugin (§26).

---

## 5. El Context

`ctx()` devuelve `const PluginSDK::Context*`, un agregado de 18 servicios:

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

De un vistazo — para qué sirve cada servicio:

| Servicio | Para qué lo usas |
|---|---|
| `GameService`       | Snapshot, banderas de estado, información de pantalla y ventana |
| `EntitiesService`   | Enumerar, buscar por id, observar el ciclo de vida |
| `ComponentsService` | 21 lectores + 4 enumeradores + ~10 ayudantes de conveniencia |
| `InventoryService`  | Escanear, enumerar, leer mods por ítem |
| `UiService`         | Recorrer el árbol, `FindPanelByStringId`, `ComputeScreenRect` |
| `RenderService`     | `WorldToScreen`, `GridTo{Large,Mini}Map`, transformaciones |
| `TerrainService`    | Rejillas de caminabilidad y altura (RAII), ubicaciones TGT |
| `MemoryService`     | Primitivas RPM — solo cuando no hay una llamada de mayor nivel adecuada |
| `LogService`        | `Debug` / `Info` / `Warn` / `Error` |
| `EventsService`     | `Subscribe` / `Unsubscribe` / `On{Area,Frame,Attach,Detach}` |
| `OverlayService`    | `SetIncludeSleepingEntities` / `SetWantsOverlayInput` — compatible con el selector de mapa |
| `FlasksService`     | Frascos de vida/maná + amuletos — cargas, `Usable`, `Active`, uso por aplicación, cantidad de mods |
| `PricesService`     | `LookupPrice` / `GetRates` / `GetStatus` — precios de objetos cargados por el anfitrión, compartidos por todos los plugins |
| `RuneshapeService`  | `Runeshapes` / `Rewards` — dispositivos Expedition2Encounter resueltos + recompensas por dispositivo |
| `AtlasService`      | `GetPanel` / `Nodes` / `Connections` / `Selection` / `GetLineSeed` / `Weights` — datos en vivo del panel del atlas de endgame |
| `SekhemaService`    | `GetPanel` / `GetFloor` / `Rooms` / `Content` / lecturas de flags de sala — datos del mapa de piso del Trial of the Sekhemas |
| `GamepadService`    | `RequestOutput` / `Pulse` / `Cancel` / `GetState` — pulsar botones del mando que lee el juego (desktop 366+, §13) |
| `LanguageService`   | `UiLanguage` / `GameLanguage` / `GameString` / `GameDataRevision` — el idioma del programa y del juego (desktop 371+, más abajo) |

`ctx()` es válido desde el momento en que el anfitrión llama a `OnEnable` hasta que `OnDisable` retorna. No almacenes en caché `ctx()` entre recargas en caliente o fronteras de descarga de DLL.

### Idioma del programa y del juego (`ctx()->Lang`)

POEFixer trabaja con dos idiomas (desktop 371+), y un plugin sigue a cada uno donde corresponde:

- El **idioma del programa** (**Configuración → Ajustes → Idioma**) es el idioma de los menús de POEFixer. Los textos propios de tu plugin (etiquetas, información emergente, mensajes) lo siguen, y `PluginI18n.h` lo hace por ti (subsección siguiente).
- El **idioma del juego** (**Idioma del juego** en la misma página; se detecta a partir del juego salvo que el jugador elija uno) es el idioma en el que corre el cliente de Path of Exile 2. El texto del juego que muestras o comparas (nombres de ítems, líneas de mods, textos leídos del árbol de UI) está en este idioma. Puede diferir del idioma del programa: un jugador puede usar POEFixer en inglés y el juego en ruso.

```cpp
const PluginSDK::GameLanguageInfo game = ctx()->Lang.GameLanguage();
// game.gameCode "ru", game.csdName "Russian"; English with game.known == false on an older host
std::string line = ctx()->Inventory.FormatStatLocalized(statKey, value, 0.0f, game.csdName.c_str());
std::string ok   = ctx()->Lang.GameString("OK");   // the game's own "OK" text, in the game language
```

| Llamada | Devuelve |
|---|---|
| `UiLanguage(&revision)` | El idioma del programa como código de programa: `en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW`. `revision` cambia cada vez que el anfitrión carga un idioma. `PluginI18n.h` lo lee por ti |
| `GameLanguage()` | `GameLanguageInfo`: `gameCode` (el código propio del juego: `en`, `fr`, `de`, `pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko-KR`, `ja-JP`), `csdName` (`English`, `Russian`, `Simplified Chinese`, ...: el argumento `language` de `FormatStatLocalized`, §8), `revision` (cambia solo cuando cambia el idioma del juego) y `known` |
| `GameString(id, gameCode)` | El texto de UI propio del juego (ClientStrings) para `id` (`"OK"`, `"ItemPopupCorrupted"`, ...) tal como lo muestra el juego, en el idioma de `gameCode` (`nullptr` = el idioma actual del juego); `""` cuando el id o el idioma son desconocidos |
| `GameDataRevision(group)` | La generación de datos del juego que el anfitrión instala y actualiza mientras se ejecuta: `PSDK_GAMEDATA_GROUP_RADAR_ICONS` (`Resources/radar/icons.png`) y `PSDK_GAMEDATA_GROUP_DAT_SCHEMA` (`Resources/dat-schema/schema.min.json`). Cuando cambia, vuelve a leer el archivo y reconstruye lo que hiciste con él. `0` significa que aún no hay datos (en una primera ejecución el archivo puede llegar después de que arranque tu plugin: sigue comprobando) o un grupo desconocido |
| `HostText(key)` | El texto del anfitrión para una clave `plugin_kit_*` en el idioma del programa: las etiquetas que dibuja el propio `PluginUi.h` (subsección siguiente). `""` para cualquier otra clave |
| `IsSupported()` | El anfitrión responde el idioma del programa y del juego, los textos del kit y las revisiones de datos del juego |

Reglas:

- **Nunca compares el texto del juego con un literal en inglés.** Un cliente en ruso muestra nombres y botones en ruso. Reconoce las cosas por lo que no cambia con el idioma: rutas de entidades e ítems, ids, nombres de control (`GetControlName`, §9), o el propio texto del juego en el idioma actual (`GameString`). Valora los ítems por su identidad (`LookupPriceByItem`, §14), no por el nombre que lees.
- **Anfitriones antiguos.** Estas llamadas y `LookupPriceByItem` (§14) usan las seis funciones añadidas a `HostAbi` después de `gamepad_get_status` (desktop 371): `get_ui_language`, `get_game_language`, `get_host_text`, `get_game_data_revision`, `lookup_price_by_item` y `get_game_string`. Cada llamada del SDK comprueba que el `size_bytes` del anfitrión cubre su función y que el puntero está definido antes de llamarla, así que nada falla en un anfitrión antiguo: `UiLanguage` responde `"en"`, `GameLanguage` inglés con `known == false`, `GameString` y `HostText` `""`, `GameDataRevision` `0`. Mantén una ruta en inglés para esos anfitriones; no necesitas `min_host_version` 371. El código que llama a la ABI en bruto hace la misma comprobación: `size_bytes >= offsetof(HostAbi, <field>) + sizeof(<field>)`.
- **Hilos.** Cada llamada es segura entre hilos. Si derivas datos del idioma del juego, reconstrúyelos cuando `GameLanguage().revision` cambie.

### Localización (`PluginI18n.h`)

Los textos propios de tu plugin siguen el idioma del programa mediante `PluginI18n.h`, que incluye `PluginSDK.h`. Mantén un archivo JSON plano por idioma del programa junto a tu DLL y dibuja todo texto visible para el usuario con `I18n::Tr`.

**Archivos.** `Plugins/<Name>/lang/` contiene un archivo por idioma del programa, diez en total: `en.json`, `pt_BR.json`, `ru.json`, `th.json`, `de.json`, `fr.json`, `es.json`, `ja.json`, `ko.json` y `zh_TW.json` (chino tradicional). Cada archivo es un único objeto JSON cuyos valores son todos cadenas, en UTF-8 (se tolera una marca de orden de bytes), de como máximo 1 MiB, con las mismas claves en todos los archivos:

```json
{
  "settings_show_monsters": "Show monsters",
  "status_found": "{count} items found"
}
```

Nombra las claves en snake_case según el lugar donde aparece el texto (`settings_show_monsters`). Incluye `lang/` en el zip de tu versión junto a la DLL (`Plugins/<Name>/lang/*.json`, §28).

**El inglés incrustado.** `en.json` se compila dentro de la DLL, así que el inglés nunca depende de un archivo. `python tools/plugin_i18n/gen.py Plugins/<Name>` lo escribe como `src/lang_en.generated.h` (como `lang_en.generated.h` junto al proyecto cuando el plugin no tiene carpeta `src/`). Incluye esa cabecera una vez, en un solo `.cpp`, después de `PluginSDK.h`, y vuelve a ejecutar la herramienta cada vez que `en.json` cambie. La cabecera contiene dos declaraciones, ordenadas por clave:

```cpp
inline constexpr PluginSDK::I18n::Entry kPluginLangEn[] = {
    { "settings_show_monsters", "Show monsters" },
    { "status_found", "{count} items found" },
};
inline const PluginSDK::I18n::EmbeddedEnglish g_pluginLangEn{ kPluginLangEn, std::size(kPluginLangEn) };
```

**Dibujar textos.**

```cpp
using namespace PluginSDK;

ImGui::TextUnformatted(I18n::Tr("status_ready"));                         // a text
ImGui::Checkbox(I18n::TrId("settings_show_monsters"), &m_show);           // a label that is its ImGui id
const std::string count = std::to_string(n);
ImGui::TextUnformatted(I18n::TrF("status_found", { { "count", count } }).c_str());   // "{count} items found"
// The kit's Check takes its own id, so its label takes Tr:
PluginUi::Check(I18n::Tr("settings_show_monsters"), "showMonsters", &m_show, I18n::Tr("settings_show_monsters_tip"));
```

| Llamada | Devuelve |
|---|---|
| `I18n::Tr(key)` | El texto de la clave en el idioma del programa: el de ese idioma, si no el inglés incrustado, si no la propia clave. El puntero sigue siendo válido durante toda la vida de la DLL, también tras un cambio de idioma |
| `I18n::TrF(key, { { "name", value }, ... })` | `Tr(key)` con sus marcadores `{name}` rellenados, como `std::string`. Un argumento que el texto no nombra se ignora; un marcador sin argumento queda como `{name}` |
| `I18n::TrId(key)` | `"<text>###<key>"`: la etiqueta de un widget cuyo id de ImGui no debe cambiar con el idioma |
| `I18n::Language()` | El idioma que sirve `Tr`: un código de programa, o `"en"` cuando tu plugin no tiene archivo para el idioma del programa |
| `I18n::Revision()` | Un número que cambia cada vez que el anfitrión carga un idioma del programa: reconstruye lo que hayas guardado en caché a partir de `Tr` cuando cambie |

Reglas (la compuerta de traducción de más abajo comprueba los archivos):

- **Ids que nunca cambian.** Todo widget cuya etiqueta es su id de ImGui usa `TrId`: `Checkbox`, `Button`, `TreeNode`, `BeginTabItem`, `Selectable`, `CollapsingHeader`, `MenuItem`, `Combo`. El id sigue siendo el de la clave en todos los idiomas, así que el estado abierto y cerrado, la pestaña seleccionada y los diseños guardados sobreviven a un cambio de idioma. Los ayudantes del kit que toman un id aparte (`Check(label, id, ...)`, `Combo(id, value, items)`, `Disclosure(label, id)`) usan `Tr` para sus textos.
- **Sin formatos printf.** Un texto nunca es un formato: ni `%d` ni `%s` en un valor, y pasa los textos a `TextUnformatted`, no a `Text`. Formatea los números en tu código y pásalos a `TrF` como marcadores con nombre (`{count}`); una traducción puede mover un marcador, pero conserva los mismos nombres. Tampoco `###` en un valor: `TrId` añade el id.
- **Nada traducido en un `static`.** Un `static` inicializado desde `Tr` conserva el primer idioma para siempre. Llama a `Tr` donde dibujas, o reconstruye las matrices de etiquetas en caché (elementos de combo, cabeceras de columna) cuando `I18n::Revision()` cambie.
- **Claves literales.** Escribe `Tr("settings_show_monsters")`, nunca una clave construida en tiempo de ejecución: la compuerta encuentra en tus fuentes cada clave de `Tr`, `TrF` y `TrId` y exige que esté en `en.json`.
- **Textos más largos.** Las traducciones suelen ser más largas que el inglés. Maqueta con anchos medidos (`LabelColumn`, §27), nunca fijos, y revisa tu pestaña en un idioma largo como el alemán.
- **Lo que sigue en inglés:** tus líneas de registro (`ctx()->Log`), nombres de archivo, claves de configuración e ids. Los nombres del juego (ítems, áreas, mods) no te corresponde traducirlos: muestra el texto propio del juego (subsección anterior).

**La compuerta de traducción.** `python tools/plugin_i18n/gen.py --gate Plugins/<Name>` falla, con una línea por problema, por: un idioma del programa sin su `lang/<code>.json`, un archivo de más en `lang/`, un archivo que el SDK rechazaría, una clave que falta o sobra en un idioma, un conjunto de `{name}` distinto del del inglés, una conversión printf o `###` en un valor, y una clave de `Tr` / `TrF` / `TrId` en tus fuentes que `en.json` no tiene. `--check` informa de una cabecera de inglés incrustado que ya no coincide con `en.json`. Un plugin oficial solo se publica cuando ambas pasan.

**Cómo llega el idioma a tu plugin.** El SDK pide al anfitrión el idioma del programa cada vez que el anfitrión vincula tu contexto de ImGui (antes de `DrawUI` y `DrawSettings`) y, como máximo cada 250 ms, desde las llamadas de arriba, de modo que `Tr` sigue un cambio de idioma sin ningún código tuyo. El archivo de un idioma se lee una vez, la primera vez que tu plugin se encuentra con ese idioma, y cada tabla leída permanece cargada durante toda la vida de la DLL (diez como máximo). Un archivo que el SDK rechaza (que no es un único objeto plano de cadenas, o de más de 1 MiB) se registra una vez en el log de POEFixer, y tu plugin sigue en inglés en ese idioma. Una clave que falta en un idioma muestra su texto en inglés. Cada llamada funciona desde cualquier hilo.

**Anfitriones antiguos.** En un anfitrión anterior a 371, que no puede indicar su idioma, `Tr` responde en inglés y `Revision()` se queda en `0`. La misma DLL funciona allí en inglés: la localización no exige un `min_host_version` más alto.

**Textos del kit.** `PluginUi.h` dibuja unas pocas etiquetas propias: **Diagnostics**, los **Yes** / **Cancel** predeterminados de `ConfirmPopup`, el aviso "Press a key..." del botón de asignación de tecla, **Clear** y su información emergente, y en `KeyName` los botones del ratón, las teclas modificadoras, **None** y "Key {code}". Vienen del anfitrión en el idioma del programa (`ctx()->Lang.HostText`), en inglés en un anfitrión antiguo; los nombres de las teclas del teclado siguen en inglés. Traduce solo los textos que pasas al kit.

**Ejemplo práctico.** [`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) está localizado así: su carpeta `lang/` contiene los diez idiomas, y cada texto de sus pestañas pasa por `Tr`, `TrF` o `TrId`.

---

## 6. Lectura del estado del juego

`ctx()->Game.GetSnapshot()` devuelve un `Snapshot` de tipo por valor — una vista inmutable completa del frame actual. `GetSnapshot()` recorre `abi->entities.enumerate` y rellena `snap.Entities` antes de retornar, por lo que el costo escala con el número de entidades cercanas. Llámalo una vez por frame y reutilízalo.

Si solo necesitas un tipo de entidad, pasa un filtro `EntityType`:

```cpp
auto monsters = ctx()->Game.GetSnapshot(PluginSDK::EntityType::Monster);
```

Solo los monstruos se incluyen en `monsters.Entities`; `Player`, los datos de zona, los mapas y los valores vitales se siguen rellenando. El SDK sigue recorriendo las entradas ABI del host, pero omite los demás tipos antes de convertirlos, evitando las asignaciones de memoria y las copias de sus cadenas. Sin argumentos, `GetSnapshot()` conserva todas las entidades. Recompila el plugin con el SDK actualizado para usar el filtro; los hosts v6 compatibles existentes no necesitan actualizarse y la disposición y la versión de la ABI no cambian.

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

Lo que el snapshot lleva directamente (sin necesidad de más llamadas a servicios):
- Estado y banderas: `State`, `IsAttached`, `IsWindowValid`, `GameWindowForeground`, `IsTown`, `IsHideout`, `IsPaused`, `IsSkillTreeVisible`.
- Área: `CurrentAreaName`, `CurrentAreaHash`, `CurrentAreaLevel`, `AreaChangeCounter`.
- Mundo: `Player` (`Entity` completo), `Entities` (`std::vector<Entity>` completo), `Vitals`, `LargeMap`, `MiniMap`, `WorldToScreenMatrix[16]`.
- Ventana: `ScreenWidth`, `ScreenHeight`, `ProcessId`, `GameWindow`, `LastUpdateTime`, `WorldToGridConvertor`.

Lo que **no** está en el snapshot — recupéralo vía servicios: contenido del inventario (`InventoryService`), buffs (`ComponentsService::EnumerateBuffs`), listas de mods por ítem (`InventoryService::ReadItemMods`), paneles de UI (`UiService`).

Ayudantes económicos para cuando no necesitas un snapshot completo:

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

`IsForeground()` también es verdadero mientras la propia superposición de POEFixer tiene el foco. Un plugin que envía entrada al juego debe exigir además `GetForegroundWindow() == ctx()->Game.GetGameWindow()`. El menú de Escape del juego es `snap.IsPaused` / `GameState::Escape`.

`GetHiveblood` lee el contador del recurso del árbol Genesis (Hiveblood) — una lectura host-tail encaminada a través de `GameService` (la misma familia que `GetGold` / `GetAreaId`):

```cpp
int32_t hiveblood = 0;
if (ctx()->Game.GetHiveblood(hiveblood)) {
    // in a Genesis map: hiveblood holds the current resource count
}
// Returns false (leaving the out param untouched) when not in game, the chain
// is broken, or the host predates the tail function — always gate on the return.
```

### Modificadores de área (`GetAreaMods`)

`GetAreaMods()` devuelve las líneas del panel de información del área del mapa actual, en el orden del panel; fuera de un mapa está vacía. Identifica un modificador por `statId`, su Id de Stats.dat: esa cadena se mantiene igual de un parche a otro, mientras que `statRowIndex` (la clave de stat en tiempo de ejecución del juego, fila de Stats.dat + 1, la numeración que usa `EnumerateSkillStats`) se desplaza cada vez que un parche del juego inserta filas en Stats.dat.

```cpp
for (const auto& mod : ctx()->Game.GetAreaMods()) {
    // mod.text   "27% increased Rarity of Items found in this Area"
    // mod.statId "map_item_drop_rarity_+%"  (empty on an older host)
    // mod.value  27 (raw final value)
    if (mod.statId == "map_item_drop_rarity_+%") { /* ... */ }
}
```

Un modificador cuya descripción tiene dos líneas llega como dos entradas con el mismo `statId`. El texto y el Id provienen de la misma fila de la tabla de modificadores de mapa del anfitrión, por lo que siempre concuerdan; tras un parche del juego que inserta filas en Stats.dat, ambos son correctos en cuanto el anfitrión se actualiza para ese parche.

### Bloqueo de automatización del anfitrión (`IsHostAutomationActive`)

`IsHostAutomationActive()` es `true` mientras la automatización del anfitrión está controlando la entrada del juego: la automatización de crafteo, el comercio en modo memoria y Manual Buy, el viaje de Auto-Stash (caminar, depositar, reponer), la recuperación del comercio y el inicio de sesión automático en el lobby. Un plugin que envía su propia entrada (clics, teclas) debe quedarse quieto mientras sea `true`. Durante el crafteo, el anfitrión además omite los escaneos de inventario de los plugins (`Inventory.Scan`). `HasHostAutomationFlag()` es `false` en un anfitrión anterior a desktop 365, donde `IsHostAutomationActive()` siempre responde `false`.

```cpp
if (ctx()->Game.IsHostAutomationActive()) return;   // deja que el anfitrión termine primero
```

### Objetos de alijo (`EnumerateStashObjects`)

Los objetos del alijo y del alijo del gremio a menudo faltan en `Snapshot.Entities`: el juego marca muchos de ellos como inválidos y la lista de entidades los descarta. El anfitrión mantiene una lista aparte de objetos de alijo para su propio recorrido hasta el alijo y la sirve a los plugins mientras alguno de ellos la pida con `ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects)` (§13):

```cpp
ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects);   // p. ej., al entrar en una ciudad / guarida
// ... un tick del anfitrión después:
if (auto objects = ctx()->Game.EnumerateStashObjects()) {
    for (const auto& o : *objects) {
        // o.Domain (StashDomain::Own / Guild), o.Rank (2 = el Stash / GuildStash sin skin,
        // 1 = un skin, un alijo de afinidad o un alijo de mascota), o.GridX / o.GridY, o.WorldX/Y/Z,
        // o.EntityId, o.EntityAddress, o.Path
    }
}
ctx()->Overlay.SetEntityScanFlags(0);   // cuando ya no la necesites
```

Los objetos llegan con el rango 2 primero, así que el primer objeto de un dominio es el que elegiría el propio recorrido hasta el alijo del anfitrión. `std::nullopt` significa "no disponible": nadie pide la lista, el anfitrión aún no la ha construido (el primer tick del anfitrión tras la petición, carga, fuera del juego) o el anfitrión es anterior a desktop 365 (`HasStashObjects()` es false). Un vector vacío es una respuesta real: esta área no tiene ningún objeto de alijo. Los objetos sin posición conocida se omiten.

### Pestañas del alijo (`EnumerateStashTabs`)

`EnumerateStashTabs(domain)` enumera las pestañas del panel de alijo ABIERTO de un dominio (`StashDomain::Own` o `StashDomain::Guild`), en el orden de la lista de pestañas, con los nombres que el usuario dio a las pestañas y los rectángulos de clic en píxeles de cliente (las coordenadas que usa `ComputeScreenRect`):

```cpp
auto list = ctx()->Game.EnumerateStashTabs(PluginSDK::StashDomain::Own);
if (list.IsOpen()) {
    for (const auto& tab : list.Tabs) {
        if (tab.Name == "Dump" && tab.OnScreen) {
            // haz clic en (tab.CenterX(), tab.CenterY()), convertido con ClientToScreen
        }
        // tab.IsActive: 1 seleccionada, 0 no, -1 el anfitrión no puede saberlo
    }
}
```

- `Status`: `>= 0` el panel está abierto (el número de pestañas); `-1` ese panel no está abierto (o fuera del juego); `-2` el dominio no está soportado (también en un anfitrión anterior a desktop 365, donde `Supported` es false).
- `OnScreen` significa que el rectángulo se muestra y su centro está en la pantalla. La lista de pestañas sale del desplegable de pestañas del panel cuando el anfitrión puede leerlo; si no, de la tira de botones. Una pestaña cuya entrada de la lista está oculta (una lista contraída) toma el rectángulo de su botón visible en la tira, si lo hay (un botón desplazado más allá del borde de la tira no es visible); las pestañas que nadie puede ver informan `OnScreen == false` con el rectángulo que haya calculado el anfitrión.
- `Toggle` es el control que abre una lista de pestañas contraída; `Toggle.OnScreen` solo es true mientras la lista está contraída y ese control se muestra (desktop 365 a 383 nunca lo identifican). `IsActive` sale del contenido de la pestaña mostrada y del botón seleccionado de la barra de pestañas; cuando el anfitrión no puede saberlo (o ambos no coinciden), todas las pestañas indican -1.
- El alijo propio y el alijo del gremio se distinguen según si la cuadrícula de pestaña materializada es un inventario del jugador o no, nunca por el encabezado localizado.

---

## 7. Lectura de componentes

Las entidades exponen sus componentes a través de `entity.Components` — una estructura `ComponentAddresses` de direcciones `uintptr_t`. Pasa cada dirección al `ComponentsService::Read*` correspondiente para obtener una instantánea de tipo por valor.

```cpp
for (const auto& e : snap.Entities) {
    if (!e.Components.HasLife()) continue;
    PluginSDK::Life life = ctx()->Components.ReadLife(e.Components.Life);
    if (life.Valid && life.Health.Current > 0) {
        ctx()->Log.Info("alive monster");
    }
}
```

Hay **21 lectores de componentes**: `ReadLife`, `ReadRender`, `ReadPositioned`, `ReadTargetable`, `ReadChest`, `ReadShrine`, `ReadStack`, `ReadCharges`, `ReadPlayer`, `ReadAnimated`, `ReadTransitionable`, `ReadTriggerableBlockage`, `ReadMinimapIcon`, `ReadStateMachine`, `ReadBase`, `ReadMods`, `ReadStats`, `ReadBuffs`, `ReadActor`, `ReadNpc`, `ReadDiesAfterTime`.

`ComponentAddresses` en sí mismo contiene 24 ranuras: los 21 anteriores más tres marcadores (`Buffs`, `WorldItem`, `AreaTransition`) y `OMP` (interno del anfitrión). `Buffs` es un marcador de presencia — la lista real de buffs proviene de `EnumerateBuffs`. `WorldItem` / `AreaTransition` son marcadores de tipo de entidad en lugar de componentes reales. Todas las ranuras tienen predicados `HasX()` correspondientes en `ComponentAddresses`.

Lectores estilo colección para componentes con datos de tamaño variable:

```cpp
auto buffs  = ctx()->Components.EnumerateBuffs(e.Components.Buffs);            // std::vector<Buff>
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);     // std::vector<ActiveSkill>
auto stats  = ctx()->Components.EnumerateStats(e.Components.Stats);            // std::vector<StatEntry>
auto mods   = ctx()->Components.EnumerateItemMods(e.Components.Mods);          // std::vector<Mod>
auto mmods  = ctx()->Components.EnumerateMonsterMods(e.Components.OMP);        // std::vector<MonsterMod>
```

Ayudantes de conveniencia (de una sola pasada — internamente llaman a `Read*` por ti):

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

**Detectar los modificadores de un monstruo al aparecer** — `EnumerateMonsterMods` lee los mods asignados a un monstruo directamente de su componente `ObjectMagicProperties` (`Components.OMP`), así que puedes identificarlo en el instante en que aparece, *antes* de que se aplique cualquier buff relacionado (p. ej. `abyss_lightless_well_immune_XX`). Cada `MonsterMod` expone `Id` / `Name` / `Metadata` (las columnas de Mods.dat) más `Hash16` / `Hash32`:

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

Una bandera `Valid` en cada estructura devuelta te permite manejar "la dirección del componente era 0 / la lectura falló" sin excepciones. Si ya tienes la estructura padre (`Life`, `Mods`, …), accede a sus campos directamente en lugar de llamar al ayudante de nuevo — el ayudante vuelve a leer el componente cada vez.

**Diferenciación de efectos de suelo** — muchos efectos de suelo comparten la ruta de entidad única `Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect`, por lo que la ruta sola no puede distinguir Shocked Ground de Burning Ground. `ReadGroundEffect` resuelve el componente `GroundEffect` de la entidad y su fila en `groundeffects.datc64`. Pasa la **dirección de la entidad** (el componente `GroundEffect` no está en `Components`, por lo que el anfitrión lo resuelve por ti — la misma convención que `ReadPathfinding`), luego compara con `TypeId`, la clave estable e independiente de parches:

```cpp
for (const auto& e : snap.Entities) {
    if (e.Path != L"Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect") continue;
    PluginSDK::GroundEffect ge = ctx()->Components.ReadGroundEffect(e.Address);
    if (!ge.Valid) continue;
    // ge.TypeId -> "ShockedGround" / "IgnitedGround" / "CausticCloud" / "ChilledGround" / ...
    // ge.Radius -> unidades de mundo; dibuja un círculo en (e.WorldX, e.WorldY, e.WorldZ) de este radio
    if (ge.TypeId == "ShockedGround") {
        // resalta según tu configuración (color/alpha indexado por ge.TypeId)
    }
}
```

La estructura `GroundEffect`:

| Campo | Significado |
|---|---|
| `Valid` | `false` si la entidad no tiene componente `GroundEffect` o la lectura falló |
| `TypeId` | Id de `groundeffecttypes` — la clave estable para comparar (p. ej. `ShockedGround`) |
| `Radius` | Radio del efecto en unidades de mundo; `0` cuando la variante lo deja sin definir |
| `EndEffect` | Comportamiento al finalizar: `fadeout` / `close` / `end` |
| `BuffVisual1` | Id de `buffvisuals` (p. ej. `ground_fire_burn_white`); vacío si no está definido |
| `BuffVisual2` | Nombre en `buffdefinitions` (p. ej. `ground_tar_gold`); vacío si no está definido |
| `AoFile` | Primera ruta visual `.ao`/`.aoc`; vacío si no hay ninguna |
| `GroundEffectsRowAddr` / `GroundEffectTypesRowAddr` | Punteros crudos de fila de dat (estables por sesión) para referencias cruzadas avanzadas |

La posición del efecto en el mundo proviene de la propia entidad (`Entity.WorldX/Y/Z`, o los componentes `Render`/`Positioned`), por lo que no se duplica en la estructura. `ReadGroundEffect` vuelve a leer en cada llamada, así que almacena el resultado en caché por intervalo de escaneo. Devuelve un `GroundEffect` inválido en anfitriones compilados antes de esta API (vive en la cola de solo-extensión del SDK v6 y se verifica frente a nulo).

### Campos de ActiveSkill

`EnumerateActiveSkills(actorAddr)` devuelve un `ActiveSkill` por cada habilidad otorgada o engarzada en el `Actor` de la entidad. Más allá de `Name`, la estructura lleva el estado del cooldown y un descriptor decodificado de gema/socket:

| Campo | Significado |
|---|---|
| `Name` | Nombre interno de la habilidad |
| `CurrentSize` / `TotalUses` / `UseStage` | Contadores de etapa / uso (crudos) |
| `CastType` | Id crudo del tipo de lanzamiento |
| `TotalCooldownMs` | Duración total del cooldown, en milisegundos |
| `CanBeUsed` | Bandera del anfitrión "usable ahora mismo" |
| `MaxUses` | Cargas de cooldown que tiene la habilidad (`0` = no ligada a cooldown) |
| `TotalActiveCooldowns` | Cargas actualmente en cooldown. **Usos restantes = `MaxUses - TotalActiveCooldowns`** cuando `MaxUses > 0`. |
| `GrantedEffectsPerLevelAddr`, `ActiveSkillsDatAddr`, `GrantedEffectStatSetsPerLevelAddr`, `SkillDetailsAddr` | Direcciones crudas de fila DAT — pásalas a `ctx()->Memory.Read*` para datos más profundos de la habilidad. |
| `EquipmentInfoPacked` | Palabra cruda empaquetada de gema/socket (decodificada en `Equipment`, abajo). |

La palabra empaquetada se decodifica automáticamente en `skill.Equipment`:

| Campo de `Equipment` | Significado |
|---|---|
| `GemNameHash` | Bits superiores 16 — hash de identidad de la gema |
| `InventorySlot` | Ranura de equipo (base 1) en la que se encuentra la gema |
| `LinkIndex` | Índice de grupo de enlace dentro del ítem |
| `SocketIndex` | Índice de socket dentro del grupo de enlace |
| `UnknownFlag` / `CanBeOnPlayerItem` | Banderas residuales (diseño de bits en `PluginSDK.h`) |

```cpp
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);
for (const auto& s : skills) {
    if (s.MaxUses > 0) {
        int remaining = s.MaxUses - s.TotalActiveCooldowns;
        ctx()->Log.Info((s.Name + ": " + std::to_string(remaining) +
                         "/" + std::to_string(s.MaxUses) + " charges").c_str());
    }
    // s.Equipment.LinkIndex / s.Equipment.SocketIndex — dónde se aloja la gema
}
```

### Estadísticas evaluadas por habilidad y DPS (`EnumerateSkillStats`)

`EnumerateSkillStats(skillDetailsAddr)` expone los propios contenedores de estadísticas evaluadas del juego para una habilidad — incluyendo la familia de DPS que muestra el panel de habilidades dentro del juego. Pasa `ActiveSkill::SkillDetailsAddr` de un resultado de `EnumerateActiveSkills` del **mismo frame** (las direcciones de habilidad quedan obsoletas entre frames/cambios de área; una dirección obsoleta devuelve de forma segura un vector vacío, igual que un anfitrión compilado antes de esta API).

Cada `SkillStatEntry` devuelto es `{SetIndex, StatId, Value}`:

- **`SetIndex 0` es el conjunto de estadísticas del contexto actual de la habilidad** — presente en todas las habilidades, persistente (sobrevive a paneles cerrados) y la fuente exacta de la línea de DPS del panel de habilidades.
- Los conjuntos posteriores son los conjuntos de estadísticas por parte de la habilidad — para habilidades de invocación/mando, las estadísticas del lado del secuaz viven ahí.
- `StatId` es el **índice de fila de Stats.dat + 1** (la clave de estadística en tiempo de ejecución del motor; `0` es el centinela de "sin estadística" del juego). Resuelve los nombres volcando `Stats.dat`.
- `Value` es un `int32` crudo; muchas estadísticas de la familia DPS son de punto fijo ×100.

Ids en tiempo de ejecución útiles:

| StatId (PoE2 1.0.1) | Estadística (fila de Stats.dat + 1) | Escala |
|---|---|---|
| 690 | `hundred_times_attacks_per_second` | ×100 |
| 691 | `hundred_times_damage_per_second` | ×100 |
| 694 | `hundred_times_casts_per_second` | ×100 |
| 1965 / 1966 | `hundred_times_average_damage_per_hit` / `..._per_skill_use` | ×100 |
| 693 | `base_spell_cast_time_ms` | ms |
| 2063 | `skill_show_average_damage_instead_of_dps` | bandera |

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

Advertencias que conviene tener en cuenta:

- **La familia de DPS es virtual.** El motor calcula esas estadísticas mediante callbacks (`DPS = rate/100 × avg damage`) y almacena el resultado solo para los contextos que mostró. El conjunto del contexto actual lleva el último valor que el propio juego evaluó; los contextos alternativos (pestañas de tooltip de infusión, vistas previas de cambio de arma) se evalúan de forma transitoria al pasar el cursor y no son legibles de forma persistente. Por ello, los valores pueden retrasarse unos pocos puntos porcentuales respecto al tooltip en vivo en monstruos con buffs de daño dinámicos — la propia lista de habilidades del juego y el tooltip discrepan de la misma manera.
- **El DPS del secuaz vive en el secuaz.** Los propios conjuntos de una habilidad de invocación solo describen a la invocación; los números de "Basic Attack" del tooltip provienen del `Actor` de la entidad del secuaz — enumera las entidades, encuentra el monstruo amistoso y luego aplica `EnumerateActiveSkills(minion.Components.Actor)` → `EnumerateSkillStats(...)` sobre su habilidad de ataque.
- `EnumerateActiveSkills` devuelve **dos entradas por nombre de habilidad** (contextos de evaluación distintos, p. ej. conjuntos de armas) — consulta ambas si estás buscando una estadística específica.

### Campos de Entity

Cada `Entity` (incluyendo `snap.Player` y los miembros de `snap.Entities`) lleva el mismo conjunto de campos:

| Grupo | Campos |
|---|---|
| Identidad | `Id`, `Address`, `EntityDetailsAddress`, `RenderComponentAddress`, `IsValid` |
| Clasificación | `EntityType`, `EntitySubtype`, `EntityState`, `Rarity`, `Reaction`, `Zone` (`NearbyZone`: InnerCircle≈60 / OuterCircle≈120 / Far) |
| Posición | `GridPositionX`, `GridPositionY`, `TerrainHeight`, `WorldX/Y/Z`, `ModelBoundsZ` |
| Vitales rápidos | `CurrentHP`, `MaxHP`, `CurrentES`, `MaxES` (evita un `ReadLife` si solo necesitas los totales) |
| Cadenas | `Path` (`std::wstring`, `Metadata/...`), `PlayerName` (`std::wstring`), `TgtPath` (`std::string`, reservado, siempre vacío) |
| Estado | `IsSleeping`, `IsChestOpened` |
| Componentes | `Components` (subestructura `ComponentAddresses`) |

### Observar una entidad específica

Para seguir una entidad a lo largo de los frames (p. ej. un cofre que el jugador está abriendo) sin escanear la lista completa de entidades en cada frame, pídela por su id: `GetWatchedComponents(id)` responde para cualquier entidad de la lista actual del anfitrión, observada o no, y devuelve `std::nullopt` cuando la entidad no está en ella. Nada mantiene legible una entidad después de que haya salido de la lista, así que pídela de nuevo en cada frame y nunca guardes las direcciones. `Watch(id)` no fija nada: solo marca el id, y después `IsWatched(id)` indica si el anfitrión ha visto esa entidad activa (awake). Esa respuesta sigue siendo `true` después de que la entidad se haya ido, hasta `Unwatch(id)` o hasta que el juego se desconecte, y las marcas son comunes a todos los plugins.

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

`FindById(id)` devuelve `std::optional<Entity>` para búsquedas puntuales, y `GetPlayer()` siempre devuelve el jugador local.

### Ítems en el suelo (contenedores WorldItem)

Los ítems tirados al suelo aparecen en `snap.Entities` como entidades `EntityType::Item` en la ruta `Metadata/MiscellaneousObjects/WorldItem`. Son **entidades contenedoras** — no llevan directamente `Mods` / `Base` / `Stack` / `Sockets`. La entidad real del ítem está a una indirección de distancia.

Para obtener la entidad interna del ítem como un snapshot `Entity` regular, usa `Entities.GetWorldItemInner`:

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

`GetWorldItemInner` sólo tiene éxito en contenedores WorldItem reales — llamarlo con una dirección de ítem de inventario devuelve `std::nullopt`. Si quieres la misma forma de datos que para ítems de inventario (sin recorrer manualmente los componentes), la familia `Inventory.ReadItem*` de la siguiente sección resuelve los contenedores WorldItem de forma transparente.

---

## 8. Inventario

`ctx()->Inventory.Scan(inventoryId)` desencadena un re-escaneo en el lado del anfitrión. Usa `-1` para escanear todos los inventarios.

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

Cada `Inventory` también expone una estructura `Grid` que describe dónde se dibuja el inventario en pantalla:

```cpp
if (inv.Grid.Valid) {
    float originX = inv.Grid.GridScreenX;
    float originY = inv.Grid.GridScreenY;
    float cell    = inv.Grid.CellSize;
    // Slot (x, y) screen-space top-left = (originX + x*cell, originY + y*cell)
}
```

Para obtener un inventario único por id (devuelve la misma estructura con `Items` ya poblado):

```cpp
PluginSDK::Inventory backpack = ctx()->Inventory.Get(/*inventoryId=*/1);   // 1 = MainInventory1, la mochila de 12x5
```

O si solo quieres el vector de ítems sin la estructura envolvente:

```cpp
std::vector<PluginSDK::InventoryItem> items = ctx()->Inventory.GetItems(1);
```

Ids habituales: `1` la mochila (`MainInventory1`, 12x5), `12` el cinturón de frascos, `13` el ítem en el cursor (`Cursor1`), `10001` la tienda del Ritual abierta (la ventana "Favours", `"RitualShop"`), `10002` la pestaña abierta del alijo del gremio (ver más abajo), `10003` la pestaña abierta de una tienda de NPC (ver más abajo; solo por id, nunca en `GetAll()`), `10004` la ventana de ítems abierta de un cofre (ver más abajo; solo por id, nunca en `GetAll()`), de `10100` a `10163` las pestañas de la tienda de mercader propia del jugador (ver más abajo; solo por id, nunca en `GetAll()`). Las pestañas del alijo propio aparecen como ids adicionales mientras su panel está visible. Los listados solo se actualizan tras `Scan`: léelos uno o dos frames (≥ 60 ms) después, y cuenta con que los escaneos de plugins se omiten mientras se ejecuta la automatización de crafteo del anfitrión (que activa `ctx()->Game.IsHostAutomationActive()`, §6).

`PluginAbi.h` da nombre a los ids reservados: `PSDK_INVENTORY_ID_RITUAL_SHOP` (`10001`), `PSDK_INVENTORY_ID_GUILD_STASH` (`10002`), `PSDK_INVENTORY_ID_NPC_SHOP` (`10003`), y `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST` (`10100`) con `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT` (`64`). Usa los nombres en lugar de los números. El contenedor de ítems `10004` (ver más abajo) todavía no tiene nombre ahí: usa el número.

### Alijo del gremio — el id reservado `10002`

La **pestaña del alijo del gremio** abierta en ese momento se publica como un inventario sintetizado propio bajo el id reservado `PSDK_INVENTORY_ID_GUILD_STASH` (`10002`), y `GetName()` devuelve `"GuildStash1"`. La pestaña del gremio no existe en la lista de inventarios del jugador del propio juego, así que esta es la única forma de acceder a ella — y la forma de distinguir el almacenamiento del gremio de las pestañas de alijo personal del jugador antes de depositar o retirar:

```cpp
for (const auto& inv : ctx()->Inventory.GetAll()) {
    if (PluginSDK::IsGuildStashInventory(inv)) {
        // The OPEN guild tab: full grid + items, same layout as any other inventory.
    }
}
```

Detalles del contrato:

- **Un solo id cubre todo el alijo del gremio.** El juego materializa únicamente la pestaña del gremio *seleccionada*, así que al cambiar de pestaña se vuelve a publicar el id `10002` con la cuadrícula y los ítems de la nueva pestaña, y al cerrar el panel desaparece por completo de `GetAll()`/`Get()`.
- La geometría de la cuadrícula, los rectángulos de pantalla por ítem (incluidas las pestañas especiales del gremio como Currency/Waystone) y todos los ayudantes por ítem funcionan exactamente igual que en las pestañas personales.
- Es un contrato a nivel de datos (sin cambio de ABI, el SDK sigue en v6): en los anfitriones anteriores al publicador del alijo del gremio, el id simplemente nunca aparece. Prefiere `PluginSDK::IsGuildStashInventoryId(id)` o el prefijo de nombre `"GuildStash"` antes que escribir el número a mano.

### Tienda de NPC — el id reservado `10003` (desktop 392+)

La pestaña abierta de una tienda de NPC, la ventana **"Buy or Sell"** del juego (un vendedor de la ciudad, un vendedor de apuestas, la tienda de mercader de un jugador), se publica como un inventario sintetizado propio bajo el id reservado `10003`, y `GetName()` devuelve `"NpcShop"`. La mercancía de la tienda no está en la lista de inventarios del jugador del juego, así que esta es la forma de leerla sin pasar el cursor por encima de ningún ítem: cada ítem viene con su `Address` y su rectángulo en pantalla.

```cpp
constexpr int kNpcShopInventoryId = PSDK_INVENTORY_ID_NPC_SHOP;   // 10003

// Vuelve a pedirlo cada pocos cientos de ms mientras necesites la tienda, no en cada frame: cada escaneo
// recorre la interfaz del juego, y en anfitriones anteriores a desktop 426 una petición sustituye la pendiente de otro plugin.
if (now - lastShopScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kNpcShopInventoryId);   // asíncrono: la lectura llega uno o dos frames después
    lastShopScan = now;
}
PluginSDK::InventorySnapshot shop = ctx()->Inventory.ReadSnapshot(kNpcShopInventoryId);
if (shop.Ready && shop.Value.Grid.Valid) {
    for (const auto& item : shop.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: el rectángulo del ítem en pantalla
        // item.SlotX / SlotY / Width / Height: sus celdas en la cuadrícula de la pestaña
        // ctx()->Inventory.ReadItemMods(item.Address): sus mods (guárdalos en caché, ver más abajo)
    }
}
```

Detalles del contrato:

- **Solo por id, bajo demanda.** `Get(10003)`, `GetItems(10003)` y `ReadSnapshot(10003)` lo responden; `GetAll()` nunca lo lista (los plugins que recorren `GetAll()` toman cualquier cuadrícula que no sea un inventario del jugador por un alijo abierto, y un Ctrl+clic sobre la mercancía de un vendedor la compra). El anfitrión lee la tienda con tu `Scan(10003)`, con cada escaneo completo durante los 5 segundos posteriores al último (sea del propio anfitrión o de otros plugins) y, en ese tiempo, también con los escaneos de otros inventarios mientras `10003` ya está publicado; cuando nadie lo ha pedido durante 5 segundos, el siguiente escaneo completo lo elimina. Así que sigue llamando a `Scan(10003)` (cada 250–1000 ms) mientras dibujas.
- **Solo la pestaña abierta.** El juego mantiene en memoria todas las pestañas de la ventana, y el anfitrión publica la que está en pantalla. Al cambiar de pestaña se vuelve a publicar `10003` con los ítems de la nueva pestaña.
- **Cierre de la ventana.** Solo un escaneo cambia la lectura. Cuando la ventana se cierra, `Scan(10003)` o un `Scan(-1)` completo elimina `10003`; un escaneo de otro inventario conserva la última lectura para `Get` / `GetItems` con `Grid.Valid == false`, cada `ScreenValid == false` y el propio `Address` del inventario a 0, y `ReadSnapshot(10003)` entonces no está `Ready`. Hasta que se ejecute algún escaneo, la última lectura se queda exactamente como estaba, todavía `Grid.Valid`: por eso sigues escaneando mientras dibujas. Mientras la ventana está abierta pero no muestra ninguna cuadrícula de pestaña (un trato en pantalla, un cambio de pestaña captado a medio camino), la última lectura se conserva de la misma manera, fuera de pantalla.
- **Cada ítem tiene su rectángulo.** La cuadrícula de la tienda es uniforme, y el anfitrión hace por ti el cálculo de la cuadrícula: `ScreenValid` es `true` en cada ítem de una lectura cuyo `Grid.Valid` es `true` (en otras cuadrículas uniformes se queda en `false` y usas `Grid`, más arriba).
- **Mods.** `item.Address` funciona con cada llamada `ReadItem*` y con `ReadItemMods`. La mercancía normal de un vendedor lleva sus mods; la de un vendedor de apuestas no lleva ninguno (el juego no los conoce antes de la compra), así que `ReadItemMods` devuelve listas vacías ahí. Lee los mods de un ítem una vez en lugar de en cada frame, y guárdalos por `item.Address` junto con `item.Path`, `SlotX` y `SlotY`; olvídalos cuando `10003` desaparezca o cambie el área, porque el juego reutiliza las direcciones de los ítems tras reponer la mercancía.
- Es un contrato a nivel de datos (sin cambio de ABI, el SDK sigue en v6). Un anfitrión antiguo nunca publica el id, y su `GetName(10003)` devuelve `"Inventory_10003"`, lo que le indica a un plugin en qué anfitrión se ejecuta.

### Contenedor de ítems — el id reservado `10004` (desktop 415+)

La ventana de ítems abierta de un cofre (el `GenericItemContainer` del juego; por ejemplo, el cofre de recompensa **"War Spoils"**, que dice **"Take 1 item"**) se publica como un inventario sintetizado propio bajo el id reservado `10004`, y `GetName()` devuelve `"ItemContainer"`. Los ítems del cofre no están en la lista de inventarios del jugador del juego, así que esta es la forma de leerlos sin pasar el cursor por encima de ningún ítem: cada ítem viene con su `Address` y su rectángulo en pantalla.

```cpp
constexpr int kItemContainerInventoryId = 10004;   // todavía sin nombre PSDK_INVENTORY_ID_*

// Pídelo cada pocos cientos de ms mientras dibujas, no en cada frame; un Scan(-1) completo que ya hagas también lo lee.
if (now - lastChestScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kItemContainerInventoryId);   // asíncrono: la lectura llega uno o dos frames después
    lastChestScan = now;
}
PluginSDK::InventorySnapshot chest = ctx()->Inventory.ReadSnapshot(kItemContainerInventoryId);
if (chest.Ready && chest.Value.Grid.Valid) {
    for (const auto& item : chest.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: el rectángulo del ítem en pantalla
    }
}
```

Detalles del contrato:

- **Solo por id.** `Get(10004)`, `GetItems(10004)` y `ReadSnapshot(10004)` lo responden; `GetAll()` nunca lo lista (los plugins que recorren `GetAll()` toman cualquier cuadrícula que no sea un inventario del jugador por un alijo abierto, y un Ctrl+clic en la ventana del cofre se lleva el ítem). El anfitrión lee la ventana con tu `Scan(10004)` y, a diferencia de la tienda de NPC, con cada escaneo completo mientras la ventana está abierta, sin importar quién lo haya pedido (el propio anfitrión o cualquier plugin); mientras `10004` está publicado, los escaneos de otros inventarios también lo vuelven a leer. Si no haces escaneos completos tú mismo, sigue llamando a `Scan(10004)` (cada 250–1000 ms) mientras dibujas.
- **Cierre de la ventana.** Solo un escaneo cambia la lectura. Cuando la ventana se cierra, `Scan(10004)` o un `Scan(-1)` completo elimina `10004`; un escaneo de otro inventario conserva la última lectura para `Get` / `GetItems` con `Grid.Valid == false`, cada `ScreenValid == false` y el propio `Address` del inventario a 0, y `ReadSnapshot(10004)` entonces no está `Ready`. Hasta que se ejecute algún escaneo, la última lectura se queda exactamente como estaba, todavía `Grid.Valid`.
- **Cada ítem tiene su rectángulo.** La cuadrícula del cofre es uniforme (12x12 en War Spoils), así que `ScreenValid` es `true` en cada ítem de una lectura cuyo `Grid.Valid` es `true`.
- **Mods.** `item.Address` funciona con cada llamada `ReadItem*` y con `ReadItemMods`. Olvida lo que guardes por `item.Address` cuando `10004` desaparezca o cambie el área: el juego reutiliza las direcciones de los ítems.
- Es un contrato a nivel de datos (sin cambio de ABI, el SDK sigue en v6). Un anfitrión antiguo nunca publica el id, y su `GetName(10004)` devuelve `"Inventory_10004"`, lo que le indica a un plugin en qué anfitrión se ejecuta.

### Pestañas de mercader — los ids reservados `10100+` (desktop 395+)

Las pestañas de la tienda de mercader propia del jugador, la ventana **"Manage Shop"** de Ange, el mercader del escondite del jugador, se publican como inventarios sintetizados bajo los ids reservados `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k` (`10100 + k`, k de 0 a `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT - 1` = 63), y `GetName()` devuelve `"MerchantTab"` para cada una. Una pestaña cargada sigue siendo legible después de cerrar la ventana, así que un plugin puede mostrar los anuncios del jugador, con sus precios y bloqueos (`ReadItemListing`, más abajo), sin pasar el cursor por encima de ningún ítem.

```cpp
// Pide cada 250-1000 ms mientras muestras las pestañas, no en cada frame.
if (now - lastMerchantScan >= std::chrono::milliseconds(500)) {
    ctx()->Inventory.ScanMerchantTabs();   // asíncrono: las lecturas llegan uno o dos frames después
    lastMerchantScan = now;
}
for (int k = 0; k < PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT; ++k) {
    const int id = PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k;   // k no es el número de la pestaña en pantalla
    PluginSDK::InventorySnapshot tab = ctx()->Inventory.ReadSnapshot(id);
    if (!tab.Ready) continue;                      // no cargada, o nadie la pidió en los últimos 5 s
    if (tab.ScanStamp == lastStamp[k]) continue;   // nada nuevo desde la última vez que leíste esta pestaña
    lastStamp[k] = tab.ScanStamp;
    for (const auto& item : tab.Value.Items) {
        // Lee ahora, con la dirección de este escaneo: el juego sustituye la entidad de un ítem
        // anunciado cada vez que cambia su anuncio.
        PluginSDK::ItemListing listing = ctx()->Inventory.ReadItemListing(item.Address);
        // Guarda el resultado por (id, item.SlotX, item.SlotY, item.Path), nunca por item.Address.
        // item.ScreenValid: item.ScreenX / ScreenY / ScreenW / ScreenH mientras esta pestaña está en pantalla
    }
}
```

Detalles del contrato:

- **Solo por id, bajo demanda.** `Scan(id)`, `Get`, `GetItems` y `ReadSnapshot` aceptan los ids de mercader; `GetAll()` nunca los lista. Un Ctrl+clic sobre un ítem anunciado lo saca de la tienda, así que nunca trates una pestaña de mercader como un alijo. `PluginSDK::IsMerchantTabInventoryId(id)` reconoce el rango.
- **Solo en tu propio escondite, solo las pestañas que el jugador ha mostrado.** El juego carga los ítems de una pestaña cuando el jugador la muestra por primera vez en la ventana Manage Shop después de entrar en el escondite; hasta entonces la pestaña falta, no está vacía. Pide al jugador que abra Manage Shop y haga clic una vez en cada pestaña. Al salir del escondite desaparecen todas las pestañas, y al volver hay que mostrar cada una otra vez. Una pestaña cargada sigue siendo legible con la ventana cerrada.
- **El número k no es el número de la pestaña en pantalla**, y los ids no dicen nada sobre el orden de las pestañas ahí. Recorre todo el rango, como arriba.
- **Sigue pidiendo.** Una pestaña solo se publica mientras algún plugin haya pedido las pestañas de mercader en los últimos 5 segundos, y cada publicación vuelve a leer la pestaña: el juego puede sustituir la entidad de un ítem anunciado incluso con la ventana cerrada. Una lectura de más de 5 segundos no existe para `Get`, `GetItems` y `ReadSnapshot`, aunque ya no se ejecute ningún escaneo. Así que sigue pidiendo cada 250–1000 ms mientras las muestras.
- **Varias pestañas: `ScanMerchantTabs()`.** `ScanMerchantTabs()` es la única forma de mantener publicadas varias pestañas: pide el primer id, lo que le indica al anfitrión que un plugin quiere las pestañas de mercader, y después un escaneo completo, que lee cada pestaña cargada. Un `Scan(id)` de un solo id de mercader lee solo esa pestaña, y las demás desaparecen en 5 segundos como máximo; úsalo solo en un plugin que muestra una única pestaña que ya ha visto `Ready`. Dos peticiones `Scan(id)` en el mismo frame se sustituyen entre sí (los anfitriones anteriores a desktop 426 guardan una sola petición pendiente), así que `Scan(10100); Scan(10101);` lee solo `10101`. No sondees los 64 ids con `Scan(id)`, uno por frame, para encontrar las pestañas cargadas: cada escaneo recorre todo el árbol de interfaz del juego.
- **Las direcciones de los ítems cambian.** El juego sustituye la entidad de un ítem anunciado cada vez que actualiza el anuncio (el ítem anunciado, su breve periodo de edición terminado, su bloqueo terminado). Guarda lo que conserves por id de pestaña + `SlotX` / `SlotY` + `Path`, nunca por `Address`, y pasa a `ReadItemListing`, `ReadItemGrantedSkills` y a las demás llamadas `ReadItem*` solo un `Address` de un escaneo del último segundo.
- **Rectángulos solo en pantalla.** `Grid.Valid` y, en cada ítem, `ScreenValid` con `ScreenX` / `ScreenY` / `ScreenW` / `ScreenH` solo se rellenan mientras la cuadrícula de esa pestaña está en pantalla. Las celdas de esta cuadrícula no tienen por qué ser cuadradas: usa el rectángulo propio del ítem, no `Grid.CellSize`.
- Es un contrato a nivel de datos para los ids (sin cambio de ABI, el SDK sigue en v6). Un anfitrión antiguo nunca los publica, y su `GetName(10100)` devuelve `"Inventory_10100"`. Los anfitriones anteriores a estos ids listaban las pestañas cargadas en `GetAll()` con ids negativos: no te fíes de ellos.

### Leer un anuncio (`ReadItemListing`) (desktop 395+)

`ReadItemListing(item)` lee del juego el anuncio de un ítem: la nota que lleva, el precio de esa nota y el estado de bloqueo del ítem. Cada llamada vuelve a leer el juego (nada se guarda en caché), desde cualquier hilo. `item` es el `Address` de un ítem de inventario de un escaneo del último segundo, o un WorldItem en el suelo.

```cpp
PluginSDK::ItemListing l = ctx()->Inventory.ReadItemListing(item.Address);
if (!l.Supported) {
    // Un anfitrión antiguo: la llamada no existe ahí.
} else if (l.Status == 1) {
    if (l.HasPrice) {
        // "~b/o 75 divine": l.PriceKind == PSDK_LISTING_PRICE_BO, l.Amount == 75.0, l.Currency == "divine"
    }
    if (l.Locked) {
        // El juego muestra el candado. l.LockUntilUnix estima cuándo desaparece.
    }
} else if (l.Status == -2) {
    // El anfitrión no puede leer la memoria del juego ahora: vuelve a pedirlo más tarde.
}
```

| Campo de `ItemListing` | Significado |
|---|---|
| `Supported` | `false` en un anfitrión anterior a esta llamada (`HasItemListing()` lo indica de antemano) |
| `Status` | `1` leído (también un ítem sin nota); `-1` ilegible (ya no hay ningún ítem en la dirección, o un valor del que el anfitrión no se fía); `-2` el anfitrión no puede leer la memoria del juego ahora (no hay juego, o aún no hay datos del juego para esta versión del juego): vuelve a pedirlo más tarde. Los demás campos solo se rellenan con `1` |
| `HasNote` / `Note` | El ítem lleva una nota; `Note` es la nota entera, en UTF-8 |
| `PriceKind` | La primera palabra de la nota, sin distinguir mayúsculas y minúsculas: `PSDK_LISTING_PRICE_BO` (`~b/o`), `PSDK_LISTING_PRICE_PRICE` (`~price`), `PSDK_LISTING_PRICE_ABO` (`~a/b/o`), `PSDK_LISTING_PRICE_EABO` (`=a/b/o`), `PSDK_LISTING_PRICE_SKIP` (`~skip`, nunca un precio), `PSDK_LISTING_PRICE_NONE` (sin nota, u otra palabra) |
| `HasPrice` / `Amount` / `Currency` | La nota contiene un precio: `Amount` es mayor que 0 y no siempre entero (`5.5`, `1/2` = 0.5); `Currency` es el código de moneda tal como lo escribe la nota (más abajo) |
| `Locked` / `LockUntilUnix` | El juego muestra el candado en el ítem; `LockUntilUnix` es cuándo termina el bloqueo, en segundos unix (0 = ninguno), una estimación (más abajo) |
| `EditGrace` | El juego marca el anuncio como dentro de su breve periodo de edición tras un cambio de precio, antes de que empiece el bloqueo |
| `Secured` | El juego marca el anuncio como reservado por un comprador |
| `CannotRemove` | El juego marca el anuncio como uno que el vendedor no puede retirar ahora |

- **El fin del bloqueo es una estimación.** `Locked` refleja el candado del juego. El servidor del juego levanta el bloqueo con una actualización, a veces antes de `LockUntilUnix`; `Locked` con un fin que ya pasó significa que esa actualización aún no ha llegado. Vuelve a leer el anuncio tras el siguiente escaneo en lugar de hacer una cuenta atrás al segundo.
- **`EditGrace`, `Secured` y `CannotRemove`** reflejan marcas que el juego guarda en el anuncio. Muéstralas como indicaciones del juego: si el juego deja al jugador cambiar el precio de un ítem o retirarlo lo decide el juego.
- **Códigos de moneda.** `Currency` es el código tal como lo escribe la nota, por ejemplo `"divine"`: compara cadenas, no hay ningún id numérico de moneda. Una nota escrita a mano puede nombrar cualquier palabra de 1 a 31 caracteres ASCII, así que trata un código que no conozcas como desconocido. Los códigos de la propia lista de precios del juego en el momento de escribir esto, en su orden:

| Código | Moneda |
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

- **La llamada en bruto.** `HostAbi::read_item_listing(item, &abi, note, note_size)`: pon primero `abi.size_bytes = sizeof(ItemListingAbi)`; el anfitrión rellena como mucho esa cantidad de bytes, escribe de vuelta en `size_bytes` el número que rellenó y deja intactos los bytes posteriores. La nota llega terminada en NUL y cortada en un límite de carácter para que quepa; un `note` NULL o un `note_size` de 0 pide solo `abi.note_bytes`, la longitud completa de la nota. Devuelve `Status` como arriba, y `0` cuando `abi` es NULL o su `size_bytes` no cubre `flags`. `ReadItemListing` hace todo esto por ti y vuelve a pedir cuando una nota no cabe en 1 KiB.

### Habilidades que otorga un ítem (`ReadItemGrantedSkills`) (desktop 395+)

Algunos ítems otorgan una habilidad: un amuleto al que le tocó una de varias habilidades, un báculo, un cetro. `ReadItemMods` muestra el mod que hay detrás, no la habilidad. `ReadItemGrantedSkills(item)` lista las habilidades mismas, cada una con el nivel de su gema, para cualquier ítem: equipado, en la mochila o en una pestaña del alijo, en una pestaña de mercader o en el suelo (un WorldItem).

```cpp
PluginSDK::GrantedSkillList g = ctx()->Inventory.ReadItemGrantedSkills(item.Address);
if (g.Supported && g.Status > 0) {
    for (const PluginSDK::GrantedSkill& s : g.Skills) {
        // s.Name:  el nombre de la gema en el idioma del juego, UTF-8 (normalmente el de la habilidad)
        // s.Path:  su ruta de metadatos, "Metadata/Items/Gems/SkillGem..." (compárala sin distinguir mayúsculas)
        // s.Level: 1-40, o -1 cuando no se puede leer
    }
}
```

- `Status`: el número de habilidades (`Skills` las contiene, en el orden del ítem); `0` el ítem no otorga ninguna (un cinturón, la mayoría de los ítems); `-1` ilegible; `-2` el anfitrión no puede leer la memoria del juego ahora: vuelve a pedirlo más tarde. `Supported` es `false` en un anfitrión anterior a esta llamada (`HasGrantedSkills()` lo indica de antemano).
- `Name` es el nombre de la gema, normalmente el de la habilidad; puede ser más corto que el nombre propio de la habilidad (por ejemplo, "Skeletal Warrior" de un cetro para la habilidad "Skeletal Warrior Minion"). Llega en el idioma del juego (ver "Texto de ítems localizado" más abajo); como clave que no cambie con el idioma usa `Path`, comparada sin distinguir mayúsculas y minúsculas (el juego escribe algunas rutas con `items` en minúscula).
- `Level` es -1 cuando el anfitrión no puede leerlo; el resto de la entrada sigue siendo válido.
- `GemEntity`, la entidad de la gema, cambia cada vez que el juego vuelve a enviar el ítem, igual que `item.Address`: no la conserves.
- Cada llamada vuelve a leer el juego: lee las habilidades de un ítem una vez (en una pestaña de mercader, una vez por cada escaneo nuevo), no en cada frame.
- **La llamada en bruto.** `HostAbi::enumerate_item_granted_skills(item, cb, userdata)` visita un `GrantedSkillAbi` por habilidad (sus cadenas solo son válidas durante el callback; `cb` devuelve 0 para detenerse; un `cb` NULL solo cuenta) y devuelve el número de visitas, o -1 / -2 como arriba.

### La ventana "The Well of Souls" (`ReadUnveilOptions`) (desktop 396+)

The Well of Souls es la ventana donde se revela el modificador aún no revelado de un ítem: el jugador pone el ítem en la ranura del pozo y pulsa Reveal, el juego ofrece tres modificadores, y el jugador hace clic en uno y pulsa Confirm. El texto en pantalla no indica ningún tier. `ReadUnveilOptions()` lista las ofertas en pantalla, cada una con su fila de Mods.dat, sus valores obtenidos y su tier para el ítem de la ranura, numerado como lo numera el tooltip avanzado del juego. Cada llamada vuelve a leer el juego (nada se guarda en caché), desde cualquier hilo.

```cpp
// Mientras la ventana está abierta: unas pocas veces por segundo, no en cada frame.
if (now - lastWellRead >= std::chrono::milliseconds(250)) {
    lastWellRead = now;
    PluginSDK::UnveilOptionList offers = ctx()->Inventory.ReadUnveilOptions();
    if (offers.Supported && offers.Status > 0) {
        for (const PluginSDK::UnveilOption& o : offers.Options) {
            // o.Index: el número de opción del juego (0, 1, 2 en orden de pantalla); o.Selected: la que se clicó
            // o.Id / o.Hash32 / o.Level / o.GenerationType (1 prefijo, 2 sufijo): su fila de Mods.dat
            // o.Tier de o.TierCount: 1 = el mejor para la clase del ítem de la ranura; 0 = sin tier
            // o.ItemEntity: el ítem de la ranura
            std::string line = std::to_string(o.Index) + " " + o.Id + " T" + std::to_string(o.Tier);
            for (int32_t v : o.Values) line += " " + std::to_string(v);   // los valores obtenidos en bruto
            ctx()->Log.Info(line.c_str());   // "0 LocalAddedLightningDamageTwoHand6 T5 3 97" en una ballesta
        }
    }
}
```

Detalles del contrato:

- **Solo las ofertas en pantalla.** `Status`: el número de ofertas (`Options` las contiene en el orden de opciones del juego); `0` ninguna en pantalla (la ventana está cerrada, abierta pero aún sin revelar, o no se encontró); `-1` ilegible (un valor en el que el anfitrión no confía; nunca una lista parcial); `-2` el anfitrión no puede leer la memoria del juego ahora (no hay juego, o aún no hay datos del juego para esta versión del juego): vuelve a pedirlo más tarde. Un `-1` puede ser momentáneo (una lectura que coincide con Reveal, una nueva tirada o un clic): conserva la última lista buena y vuelve a pedirla en la siguiente consulta. `Supported` es `false` en un anfitrión anterior a esta llamada (`HasUnveilOptions()` lo indica de antemano). El juego conserva las últimas ofertas en memoria después de cerrar la ventana y antes del siguiente Reveal; la llamada nunca las informa.
- **Consulta mientras la ventana está abierta**, como mucho unas pocas veces por segundo (cada 250–500 ms), no en cada frame. Durante la animación de revelado las ofertas aparecen una a una, así que su número puede crecer de 1 a 3 a lo largo de unas pocas llamadas. Cada llamada busca en la UI del juego desde su raíz, como `FindElements` desde la raíz, así que consulta solo donde el pozo puede estar abierto y, preferiblemente, no desde `DrawUI` en cada frame.
- **Identifica una oferta por `Index`** (y `Hash32`), nunca por una dirección: el juego crea nuevos elementos de oferta en cada Reveal, y al mismo ítem se le vuelven a ofrecer los mismos modificadores. `Selected` es `true` en la oferta en la que el jugador hizo clic (aún sin pulsar Confirm); como mucho una oferta está seleccionada.
- **El modificador.** `Id`, `Hash32` y `Level` son el `Id` (ASCII), el `HASH32` y el `Level` de su fila de Mods.dat: compara por `Hash32` o `Id`, nunca por el texto en pantalla. `GenerationType` es 1 para un prefijo, 2 para un sufijo o 3 (GenerationType 3 de Mods.dat); un modificador de cualquier otro tipo hace que toda la llamada devuelva `-1`. `AffixName` es el nombre del afijo en el idioma del juego, UTF-8 (ver "Texto de ítems localizado" más abajo).
- **`Tier`** es el número que muestra el tooltip avanzado de ítems del juego (Alt) para ese modificador en ese ítem, 1 = el mejor, del catálogo de mods por clase de POEFixer para la clase del ítem de la ranura; `TierCount` es cuántos tiers tiene el modificador en esa clase. `0` (con `TierCount` 0) significa sin tier: un modificador sin tiers (los modificadores de liche de Amanamu, Ulaman y Kurgal tienen una sola fila por estadística), uno que el catálogo no lista para esta clase, o ningún ítem leído en la ranura. Tras un parche del juego, el tier está tan al día como el catálogo de mods del anfitrión.
- **`Values`** son los valores de estadística obtenidos en bruto del modificador, en el orden de sus estadísticas (como mucho 8), tal como `ReadItemMods` da los mods de un ítem: "Adds 3 to 97 Lightning Damage" es `{3, 97}`; unas pocas estadísticas se escalan en pantalla, por ejemplo +1,56 % de probabilidad de golpe crítico es `156`.
- **El ítem de la ranura.** `ItemEntity` (el mismo en todas las ofertas) es el ítem de la ranura del pozo, o 0 cuando el anfitrión no pudo leerlo (entonces todo `Tier` es 0). Pásalo a `ReadItemMods`, `ReadItemPath` o a cualquier otra llamada `ReadItem*`; el juego vuelve a enviar el ítem mientras la ventana está abierta, así que tómalo de la última llamada y no lo conserves. La ranura también es un inventario, el llamado `Unveiling1`: busca su id en `GetAll()` con `GetName(inv.InventoryId)` (34 en el juego actual; los ids de inventario del juego pueden cambiar con un parche, así que búscalo por el nombre), luego `Scan(id)` y, uno o dos frames después, `GetItems(id)` / `ReadSnapshot(id)` (sigue llamando a `Scan(id)` mientras lo lees). Eso funciona también antes de Reveal y después de cerrar la ventana: el ítem se queda en la ranura. El modificador aún no revelado del ítem se lee con `ReadItemMods` como la fila de Mods.dat `VeiledPrefix` o `VeiledSuffix`.
- **La llamada en bruto.** `HostAbi::enumerate_unveil_options(cb, userdata)` visita un `UnveilOptionAbi` por oferta, en el orden de opciones del juego (sus cadenas solo son válidas durante el callback; `cb` devuelve 0 para detenerse; un `cb` NULL solo cuenta), y devuelve el número de visitas, o 0 / -1 / -2 como arriba. A diferencia de los demás structs de visitante, `UnveilOptionAbi` puede crecer por su final: su primer campo, `size_bytes`, es el tamaño del struct del anfitrión, y un campo solo está presente cuando cae entero dentro de `size_bytes`. `ReadUnveilOptions` hace esto por ti: en un anfitrión más antiguo, los campos posteriores a su struct conservan sus valores por defecto.

### Mods de ítems: dos APIs, dos alcances

`ComponentsService::ReadMods(addr)` devuelve solo banderas de resumen (`IsCorrupted`, `IsRelic`, `IsSplit`, `IsMirrored`, `IsSynthesised`, `IsIdentified`, `Rarity`, `ItemLevel`, `RequiredLevel`, `CraftedModCount`). **No** lleva las listas de mods por tipo.

Para la imagen completa (resumen + listas de mods), utiliza `InventoryService::ReadItemMods(entityAddr)`:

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

Otras lecturas directas por entidad (más económicas que re-escanear cuando ya tienes la dirección de un ítem):

```cpp
int          rarity = ctx()->Inventory.ReadItemRarity(item.Address);
int          stack  = ctx()->Inventory.ReadItemStackCount(item.Address);
std::string  base   = ctx()->Inventory.ReadItemBaseTypeName(item.Address);
std::string  uniq   = ctx()->Inventory.ReadItemUniqueName(item.Address);
std::string  path   = ctx()->Inventory.ReadItemPath(item.Address);
```

**Ítems en el suelo a través de la API de inventario.** Las cinco lecturas `Inventory.ReadItem*` anteriores (y `ReadItemMods`) aceptan TANTO direcciones de ítems de inventario COMO direcciones de contenedores WorldItem. Las direcciones de contenedores se resuelven automáticamente al ítem interno antes de la lectura, por lo que la misma ruta de código de plugin funciona para ítems en bolsas y para ítems en el suelo:

```cpp
// `addr` puede ser una dirección de ítem de inventario o un contenedor WorldItem.
PluginSDK::ItemMods im = ctx()->Inventory.ReadItemMods(addr);
int          rarity   = ctx()->Inventory.ReadItemRarity(addr);
std::string  baseName = ctx()->Inventory.ReadItemBaseTypeName(addr);
```

Si necesitas directamente las direcciones de componentes del ítem interno (por ejemplo, para llamar a `ctx()->Components.ReadStack(...)` o recorrer sockets), usa en su lugar `Entities.GetWorldItemInner` de la sección 7.

**Texto de mod al estilo del juego + estadísticas base / agregadas (v6, 2026-06-24).** Formatea cualquier clave de estadística al mismo texto que muestra el tooltip del juego, y lee los valores defensivos base de un ítem y las propiedades agregadas de mapas/piedras guía:

```cpp
// Renderiza un mod tal como lo muestra el juego ("19% increased Monster Damage").
for (const auto& m : im.ExplicitMods) {
    std::string text = ctx()->Inventory.FormatStat(m.StatKey, m.Value0, m.Value1);
    if (!text.empty()) { /* draw `text` */ }
}

// Valores defensivos base del ítem. EnergyShield es el valor calculado en el juego;
// Ward/Armour/Evasion son los valores base del ítem. Valid == false cuando el ítem
// no tiene componente Armour (monedas, gemas, joyería, piedras guía, ...).
PluginSDK::ItemBaseStats bs = ctx()->Inventory.ReadItemBaseStats(item.Address);
if (bs.Valid) { /* bs.EnergyShield, bs.Ward, bs.Armour, bs.Evasion */ }

// Estadísticas agregadas indexadas por id de stat — por ejemplo, Item Rarity (8103),
// Pack Size (8104), Monster Rarity (8105), Monster Effectiveness (8106),
// Waystone Drop Chance (8107) de una piedra guía.
for (const auto& [statId, value] : ctx()->Inventory.ReadItemAggregatedStats(item.Address)) {
    // asigna statId -> etiqueta tú mismo; los valores son porcentajes con signo
}
```

`FormatStat` utiliza el conjunto de descripciones de estadísticas `.csd` del anfitrión (descargado en el primer uso), por lo que devuelve una cadena vacía hasta que esos datos estén listos — recurre a los campos crudos de `Mod` como alternativa. `ReadItemBaseStats` / `ReadItemAggregatedStats` aceptan tanto direcciones de ítems de inventario COMO direcciones de contenedores WorldItem. Pasa los valores tal como los da `Mod`: el texto muestra cada número en la unidad que muestra el juego (1746 de `base_life_regeneration_rate_per_minute` da `29.1 Life Regeneration per second`).

**Texto de ítems localizado (anfitrión 347+).** Los nombres de tipos base y de mods llegan en el idioma del cliente del juego, en UTF-8: `InventoryItem.BaseTypeName`, `ReadItemBaseTypeName`, `Mod.AffixName`, `Base.BaseTypeName`, `Flask.BaseType`, `Charm.BaseType` y `MonsterMod.Name`; `Player.Name` también es UTF-8. En un cliente coreano, una Seal Relic se muestra como `인장 유물`, no como `Seal Relic`. Los anfitriones anteriores a 347 convertían cada carácter no ASCII en `?` (`?? ??`). `InventoryItem.UniqueName` y `ReadItemUniqueName` están en inglés en todos los idiomas del juego: el nombre propio de un único (uno sin identificar se nombra según su arte) o el nombre aleatorio de un raro identificado, así que un nombre ahí no demuestra que el ítem sea único. `Flask.Name` y `Charm.Name` contienen ese nombre cuando el ítem lo tiene; si no, el tipo base localizado. `Path`, `Mod.Name`, `Mod.StatKey` y `Mod.Id` siguen siendo identificadores ASCII. Compara estas cadenas byte a byte o sin distinguir mayúsculas y minúsculas solo en ASCII: `std::tolower` sobre un `char` simple no maneja UTF-8. `Ui.FindPanelByStringId` también compara un id en UTF-8, en la misma forma que devuelven `Ui.GetText` / `Ui.GetStringId`.

`FormatStat` siempre devuelve inglés. `FormatStatLocalized` devuelve el mismo texto en el idioma del juego que elijas, para que un plugin pueda coincidir con lo que el jugador ve en el juego:

```cpp
// "Korean", "Russian", "Simplified Chinese", ... o "ko", "ru", "zh-CN", ...
bool pending = false;
std::string ko = ctx()->Inventory.FormatStatLocalized(m.StatKey, m.Value0, m.Value1, "Korean", &pending);
if (pending) {
    // El anfitrión aún está cargando este idioma: vuelve a pedirlo en un frame posterior, no guardes en caché el resultado vacío.
} else if (ko.empty()) {
    // Sin texto: idioma o estadística desconocidos, un anfitrión cuyo conjunto .csd no se pudo cargar, o un anfitrión anterior a 347.
}
```

Idiomas: `English`, `French`, `German`, `Portuguese`, `Russian`, `Thai`, `Traditional Chinese`, `Simplified Chinese`, `Spanish`, `Korean`, `Japanese` (sin distinguir mayúsculas y minúsculas), o los códigos cortos `en`, `fr`, `de`, `pt`/`pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko`, `ja`. `nullptr`, `""` y `"English"` devuelven el texto de `FormatStat`. La primera petición de un idioma, una vez cargado el conjunto `.csd` del anfitrión, analiza ese idioma en segundo plano en mucho menos de un segundo; hasta entonces la llamada devuelve una cadena vacía con `pending` activado. El anfitrión toma el texto de los archivos `.csd` que ya descarga, que contienen todos los idiomas, así que no se descarga nada extra. Una estadística que el juego nunca tradujo conserva su texto en inglés, igual que en el juego; un anfitrión que no puede leer su `stat_descriptions.csd` responde cada estadística en inglés. Desde desktop 371 el idioma del cliente es `ctx()->Lang.GameLanguage().csdName` (§5, "Idioma del programa y del juego"). Un anfitrión anterior no lo detecta: pasa el que necesites. Por ejemplo, un plugin que ya reconoce la etiqueta Highlight Items sabe qué idioma usa el cliente.

### Frascos y amuletos

`ctx()->Flasks` es una vista de conveniencia sobre el cinturón de utilidades (`Inventory[12]`): agrupa las cargas de cada frasco o amuleto, su estado activo y su coste por uso, para que no tengas que unir tú mismo el componente Charges, los Buffs del jugador y la cuadrícula del inventario.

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

`GetFlask(slot)` / `GetCharm(slot)` devuelven `std::nullopt` cuando la ranura está fuera de rango o no se está en el juego; una ranura equipada pero vacía devuelve un valor con `Valid == false`. `AllFlasks()` / `AllCharms()` siempre devuelven `FlaskSlotCount()` / `CharmSlotCount()` entradas (2 / 3 en POE2), incluidas las vacías, de modo que puedes indexar por posición en el cinturón.

| Campo de `Flask` | Significado |
|---|---|
| `ChargesCurrent`  | Cargas almacenadas actualmente |
| `PerUseBase`      | Cargas que cuesta un solo uso (sin procesar) |
| `PerUseEffective` | `PerUseBase` tras los mods propios del frasco de "increased charges used" |
| `Usable`          | `PerUseBase > 0 && ChargesCurrent >= PerUseEffective` |
| `Active`          | El buff del frasco está activo ahora mismo (según los Buffs del jugador) |
| `IsLife` / `IsMana` | Tipo de frasco (ambos en false = un futuro frasco de utilidad) |
| `Name` / `BaseType` / `Path` | Nombre mostrado (único → tipo base como alternativa), tipo base, ruta de metadatos |
| `EntityAddress`   | Entidad del ítem — pásala a `ReadItemMods` para obtener la lista de mods |
| `ModCount`        | Pista de cuántos mods lleva el ítem |

`Charm` tiene los mismos campos salvo `PerUseEffective`, `Usable`, `IsLife` e `IsMana`.

**Lectura de la lista de mods.** Los mods de frascos y amuletos no vienen incluidos: `ModCount` es solo una pista. Para los afijos reales, pasa `EntityAddress` al lector de mods del inventario de la subsección anterior:

```cpp
if (auto f = ctx()->Flasks.GetFlask(0); f && f->Valid) {
    PluginSDK::ItemMods mods = ctx()->Inventory.ReadItemMods(f->EntityAddress);
    for (const auto& m : mods.ExplicitMods) { /* m.AffixName, m.StatKey, m.Value0 */ }
}
```

**Limitación.** `PerUseEffective` aplica únicamente los mods *propios* del frasco de "increased charges used". La estadística pasiva global del jugador `flask_charges_used_positive_percentage` todavía no se incorpora, así que `PerUseEffective` puede quedarse corto cuando una pasiva aumenta las cargas usadas. `ChargesCurrent`, `Active` y la lista de mods son exactos.

---

## 9. Árbol de UI

El árbol de UI del juego se expone como direcciones `uintptr_t` de elementos. Empieza desde una raíz, recorre los hijos, lee los campos del elemento.

La forma limpia de encontrar un panel conocido es su nombre de control (abajo), igual en todos los idiomas del cliente. `FindPanelByStringId` compara en cambio el texto localizado, y solo el de los hijos directos del padre:

```cpp
uintptr_t gameUiRoot = ctx()->Ui.GetGameUiRoot();
auto shops = ctx()->Ui.FindElements(gameUiRoot, "NPCBuyWindow", PluginSDK::UiMatchKind::ControlName,
                                    /*maxDepth*/ 2, /*visibleOnly*/ true, /*maxResults*/ 1);
uintptr_t shopPanel = shops.empty() ? 0 : shops[0];
if (shopPanel) {
    // panel is on-screen
}
```

Recorrido manual del árbol cuando no conoces el nombre:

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

`GetStringId` y `GetText` leen el mismo campo: el texto mostrado del elemento, en UTF-8 y en el idioma del cliente (`Highlight Items` en un cliente en inglés, `아이템 강조하기` en uno en coreano). No es un identificador independiente del idioma, así que un id con el que compares debe conocerse para cada idioma del cliente: compara en su lugar el nombre de control del elemento (abajo), o búscalo por su estructura.

> `ctx()->Sekhema.GetUiStringId()` también lee ese campo, cortado a 255 bytes: `SekhemaHelper` lee con él los números del HUD del trial. En un plugin nuevo usa `GetText()`.

### Nombres de control y búsqueda (`GetControlName`, `FindElements`)

Muchos elementos de la UI también llevan un **nombre de control** (control name): el nombre interno del elemento en el motor (`death_screen`, `respawn_button`, `NPCBuyWindow`), igual en todos los idiomas del cliente. Un botón suele tener nombre de control y no tener texto; su etiqueta hija tiene el texto y no tiene nombre de control. Los elementos sin uno devuelven `""`.

```cpp
std::string name = ctx()->Ui.GetControlName(element);   // "" si el elemento no tiene
```

`FindElements` busca bajo una raíz en anchura (los niveles menos profundos primero) los elementos cuyo nombre de control es igual al texto (`UiMatchKind::ControlName`), empieza por él (`UiMatchKind::ControlNamePrefix`) o cuyo texto localizado es igual a él (`UiMatchKind::StringId`):

```cpp
using PluginSDK::UiMatchKind;
// root 0 = GetGameUiRoot(); visibleOnly: el elemento y cada ancestro hasta la raíz deben ser visibles
auto screens = ctx()->Ui.FindElements(0, "death_screen", UiMatchKind::ControlName, /*maxDepth*/ 12,
                                      /*visibleOnly*/ true, /*maxResults*/ 1);
if (!screens.empty()) {
    auto buttons = ctx()->Ui.FindElements(screens[0], "respawn_at_checkpoint_button",
                                          UiMatchKind::ControlName, 8, true, 1);
    float x, y, w, h;
    if (!buttons.empty() && ctx()->Ui.ComputeScreenRect(buttons[0], x, y, w, h)) { /* click its centre */ }
}
```

El anfitrión acota cada llamada: `maxDepth` se limita a 32, se leen como máximo 4000 elementos y se miran como máximo 2048 hijos por elemento. `IsVisible()` comprueba solo el indicador propio del elemento; `FindElements(..., visibleOnly = true)` comprueba toda la cadena de ancestros. Busca desde la raíz más pequeña que conozcas (un panel que ya encontraste una vez) y no busques en cada frame: una búsqueda en todo el árbol cuesta una lectura de memoria por elemento. Los nombres de control se averiguan en vivo (un volcado de la UI con `GetControlName` por elemento); que un nombre coincida con el id del elemento en los archivos `.ui` del juego es una buena primera suposición, no una regla. `HasControlNames()` / `HasFindElements()` son false en un anfitrión anterior a desktop 365, donde ambas llamadas devuelven resultados vacíos.

---

## 10. Renderizado y proyección

Tres ayudantes de proyección, dos sistemas de coordenadas.

**Perspectiva (3D mundo → pantalla)** — la misma proyección que usa el juego para dibujar cosas en el mundo. Útil para placas de identificación, marcadores de depuración, indicadores de objetivo:

```cpp
float sx, sy;
if (ctx()->Render.WorldToScreen(e.WorldX, e.WorldY, e.WorldZ, sx, sy)) {
    ImGui::GetBackgroundDrawList()->AddCircleFilled({sx, sy}, 4.f, IM_COL32(255,0,0,255));
}
```

**Isométrico (rejilla → minimapa)** — para superposiciones tipo radar dibujadas en el mapa grande o el minimapa. Estas respetan el zoom, paneo y rotación del mapa visible:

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

Para cálculos por lotes (sin llamadas de función por entidad), obtén la transformación una vez y realiza la proyección en línea:

```cpp
PluginSDK::MapTransform t = ctx()->Render.GetLargeMapTransform();
if (t.IsVisible) {
    // dx = gx - t.PlayerGridX; dy = gy - t.PlayerGridY;
    // sx = t.CenterX + (dx - dy) * t.ScaleX;
    // sy = t.CenterY + ((z - snap.Player.TerrainHeight) * worldToGrid - (dx + dy)) * t.ScaleY;
}
// And ctx()->Render.GetMiniMapTransform() for the minimap.
```

Consulta `Plugins/Radar/src/Radar.cpp` para un radar funcional construido enteramente sobre estas llamadas.

---

## 11. Terreno y rejilla de caminabilidad

La rejilla de caminabilidad es un mapa de bits de 4 bits por tile que indica qué celdas del terreno puede pisar el jugador. El anfitrión la actualiza en cada cambio de área; los plugins reciben un handle estable que sobrevive hasta que el plugin lo libera (vía RAII).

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

`Width()` cuenta celdas, dos por byte, así que una fila ocupa `Width() / 2` bytes. `HeightGridHandle` refleja la misma forma pero mantiene un `float` por tile (`Data()` es `const float*`, además de `ElementCount()` y `SizeBytes()`).

**No te suscribas a `OnAreaChange` para refrescar el handle.** El evento se dispara cuando el worker del anfitrión detecta un cambio de área, pero la nueva rejilla de caminabilidad puede no haber sido parseada todavía — mantendrías un puntero obsoleto durante uno o dos frames. En su lugar, sondea por frame en `DrawUI`:

```cpp
auto current = ctx()->Terrain.GetWalkableGrid();
if (current.Data() != m_walkable.Data()) {
    m_walkable = std::move(current);   // swap when the host re-parses
}
```

Esto es económico (una llamada ABI + una comparación de punteros). Consulta `Plugins/Radar/src/Radar.cpp` para la versión de producción.

Otros accesores de terreno:

```cpp
bool  ok        = ctx()->Terrain.IsWalkable(gx, gy);
float worldZ    = ctx()->Terrain.GetTerrainHeight(gx, gy);
float worldToG  = ctx()->Terrain.GetWorldToGridConvertor();

ctx()->Terrain.EnumerateTgtLocations([](const PluginSDK::TgtLocation& loc) {
    // loc.Path, loc.TileX, loc.TileY, loc.X, loc.Y
    return true;  // continue
});
```

### Salas generadas (`GetAreaRooms`)

Un área se compone de salas (archivos `.arm`). `GetAreaRooms()` enumera las salas con nombre del área actual: la misma lista con la que el radar integrado del anfitrión compara sus objetivos de sala (`RoomPattern` en `Resources/radar/room_targets.json`), con los límites y el centro de cada sala.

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

- Las celdas de la rejilla son las unidades de `IsWalkable`, de la rejilla de caminabilidad y de las posiciones de las entidades en la rejilla.
- `GridX` / `GridY` es el punto del que parten los objetivos de sala del radar. El radar lo ajusta a una celda caminable antes de trazar un camino; el centro en sí puede no ser caminable, así que ajústalo de la misma forma antes de calcular un camino hacia él.
- `IsWalkable(gx, gy)` lee correctamente la rejilla de caminabilidad empaquetada en los anfitriones que tienen `GetAreaRooms` (`Supported == true`). Los anfitriones antiguos leen ahí el byte equivocado; si necesitas darles soporte, decodifica `GetWalkableGrid()` como se muestra arriba.
- `Matches(pattern)` aplica la regla `RoomPattern` del radar: el nombre completo debe coincidir, se ignoran las mayúsculas y minúsculas ASCII, `*` coincide con cualquier secuencia de caracteres y no hay ningún otro comodín. `"*Ritual*"` coincide con `.../Rooms/Ritual_02.arm`; `"Ritual_02.arm"` no. Un patrón vacío no coincide con nada.
- `Ready == false` fuera del juego, durante la carga y mientras el anfitrión todavía lee un área nueva: las salas de esta área aún no se conocen. No reutilices la lista del área anterior; vuelve a preguntar en un frame posterior. Una lista preparada puede estar vacía. `Supported == false` en un anfitrión antiguo.
- Las salas sin ruta de recurso no se enumeran. No todas las mecánicas de liga son una sala propia en cada mapa.

`GetAreaRooms()` copia todas las salas (unos 2 µs para un área típica de 40 salas, unos 10 µs para 200). Para copiar solo cuando la lista cambia, guarda el último resultado y compara su `Revision` con `GetAreaRoomsRevision()`. Una revisión distinta de cero identifica una única lista publicada y nunca vuelve a aparecer para otra lista mientras el programa se ejecuta; la revisión es 0 mientras la lista no esté preparada.

```cpp
// PluginSDK::AreaRooms m_rooms;  (a plugin member)
if (!m_rooms.Supported || ctx()->Terrain.GetAreaRoomsRevision() != m_rooms.Revision)
    m_rooms = ctx()->Terrain.GetAreaRooms();   // Ready, Revision, Rooms
```

---

## 12. Eventos

Suscríbete a eventos emitidos por el anfitrión. Cada `Subscribe` devuelve un `Token` que más tarde puedes pasar a `Unsubscribe`. Mientras tu plugin está desactivado, el anfitrión no llama a ninguno de sus callbacks, pero conserva sus suscripciones: cuando tu siguiente `OnEnable` haya terminado, sus eventos vuelven a llegar. Por eso, cancela en `OnDisable` las suscripciones que haces en `OnEnable`. Para un tipo de evento cuya suscripción nunca cancelas (los dos eventos de conexión de abajo), el anfitrión termina la suscripción anterior cuando tu siguiente `OnEnable` se suscribe de nuevo a ese tipo, así que ningún callback se duplica. Al descargar el plugin termina todo lo que quede pendiente.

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

Los cuatro tipos de eventos son `AreaChange`, `Frame`, `GameAttached`, `GameDetached`. También existe un `Subscribe(EventKind, callback)` genérico si prefieres construir una tabla de despacho.

El `const_cast` es necesario porque `Events` muta su mapa interno de tokens. La clase base devuelve `const Context*` para desincentivar la mutación accidental de otros servicios.

### Agrupando suscripciones

Si tu plugin posee varias suscripciones, el patrón de `ExamplePlugin` es una manera limpia de mantener la simetría entre enable/disable — agrupa los tokens y contadores en una sola estructura de estado y enruta todo a través de un único par `SubscribeAll/UnsubscribeAll`:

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

Consulta `Plugins/ExamplePlugin/examples/ExampleEvents.h` para el patrón completo.

---

## 13. OverlayService — captura de entrada, entidades Useless y escaneo ampliado de entidades

`ctx()->Overlay` expone tres solicitudes por plugin que cambian el comportamiento de todo el anfitrión. El anfitrión almacena el estado por plugin indexado por tu puntero `this` y lo agrega con OR a los propios marcadores integrados del anfitrión (visibilidad del menú principal, bloqueo de AutoCraft, selector integrado de Añadir-Entidad-desde-el-Mapa, la solicitud de cada otro plugin). Se limpia automáticamente al deshabilitar/descargar el plugin — un plugin bloqueado o con errores no puede dejar permanentemente la superposición en un estado extraño.

### SetIncludeSleepingEntities

Por defecto, `EntitiesService.Enumerate` y `Snapshot.Entities` ocultan las entidades con `EntityState::Useless` (el filtro "durmiente" del anfitrión que descarta monstruos/NPCs/cofres lejanos inactivos). Esto mantiene acotado el costo de la instantánea por frame — un área típica tiene cientos de entidades Useless que el plugin no necesita.

Para UIs de selector de mapa y visores de depuración que necesitan la reserva completa de entidades del área (para que el usuario pueda hacer clic en una entidad que aún no está activa), desactiva el filtro:

```cpp
ctx()->Overlay.SetIncludeSleepingEntities(true);
// Ahora ctx()->Entities.Enumerate también ve las entidades Useless (monstruos muertos,
// cofres abiertos, ...). NO hace que el anfitrión lea entidades lejanas:
// para eso está SetEntityScanFlags(EntityScan::IncludeSleeping), más abajo.
```

Pese a su nombre, esta solicitud solo vuelve a admitir las entidades en estado `EntityState::Useless`; no amplía lo que lee el anfitrión. **Costo:** aproximadamente +5–15% de CPU de instantánea por frame mientras está habilitado. Déjalo DESACTIVADO salvo que lo necesites.

### SetEntityScanFlags

Por defecto, la lista de entidades del anfitrión contiene las entidades de la colección de entidades despiertas del juego (aproximadamente la burbuja de red alrededor del jugador), sin los ids de decoración (`>= 0x40000000`). `SetEntityScanFlags` amplía lo que lee el anfitrión para todos los plugins mientras algún plugin lo pida (desktop 365+; en anfitriones antiguos `HasEntityScanFlags()` es false y la llamada no hace nada):

```cpp
using PluginSDK::EntityScan;
ctx()->Overlay.SetEntityScanFlags(EntityScan::IncludeSleeping);  // + colección durmiente, ids de decoración
ctx()->Overlay.SetEntityScanFlags(EntityScan::StashObjects);     // mantener la lista de objetos de alijo (§6); implica IncludeSleeping
ctx()->Overlay.SetEntityScanFlags(0);                            // retirar la solicitud
```

- `IncludeSleeping`: la lista de entidades también incluye la colección de entidades durmientes del juego (`Entity::IsSleeping == true`) y los ids de decoración de la colección despierta. Las entidades Useless siguen necesitando `SetIncludeSleepingEntities(true)`.
- `StashObjects`: `GameService::EnumerateStashObjects` responde (si no, devuelve `std::nullopt`).
- Los bits desconocidos se ignoran. Cada llamada reemplaza los marcadores anteriores de este plugin.

**Costo:** leer la colección durmiente es la parte más cara del recorrido de entidades del anfitrión en áreas densas, y la instantánea de cada plugin crece con ella. Mantén los marcadores solo mientras los necesites (p. ej., `StashObjects` en ciudades y guaridas) y retíralos con `SetEntityScanFlags(0)`.

### SetWantsOverlayInput

La ventana de superposición es normalmente **transparente al click** (`WS_EX_TRANSPARENT`): cada clic del ratón pasa directamente al juego que está por debajo. Este es el comportamiento correcto para superposiciones de solo lectura (radar, barras de vida, lecturas de DPS) — el jugador sigue jugando sin notar la superposición.

En el momento en que tu plugin quiere que el usuario **haga clic en algo dentro de la superposición** — confirmar un popup, seleccionar una entidad en el mapa, arrastrar un marcador — ese comportamiento predeterminado falla. `SetWantsOverlayInput(true)` pide al anfitrión que empiece a consumir los clics del ratón donde tus ventanas ImGui los cubren:

```cpp
ctx()->Overlay.SetWantsOverlayInput(true);
// ...
// Cuando termines (el usuario eligió, cerró el popup, pulsó Escape):
ctx()->Overlay.SetWantsOverlayInput(false);
```

La lógica por frame del anfitrión reclama los clics SOLO donde el cursor está sobre una ventana ImGui visible — en cualquier otro lugar, la transparencia al click se preserva para que el jugador pueda seguir moviéndose/atacando/saqueando alrededor de tu popup.

**Qué ventanas cuentan para la prueba de impacto:** cualquiera de tus ventanas ImGui *excepto* las que rechazan la entrada del ratón (`ImGuiWindowFlags_NoMouseInputs`, sola o mediante la combinación completa `NoInputs`). Marca con `NoInputs` tus ventanas de superposición que solo muestran información, para que los clics sigan pasando al juego; una ventana con solo `NoNav` **sí** participa en la prueba de impacto y reclamará los clics siempre que la entrada de la superposición esté activa. (En los anfitriones anteriores al 2026-08-23 esto estaba invertido: una ventana con solo `NoNav` nunca era clicable allí.)

**Alcance (importante):**

- **Botones del ratón (LMB/RMB):** SÍ — controlados por este marcador.
- **Posición del ratón / hover:** SIEMPRE funciona independientemente. Los tooltips de hover no necesitan este marcador.
- **Teclado:** SIEMPRE llega al plugin a través del WindowProc del anfitrión, independientemente de este marcador. `ImGui::IsKeyPressed(ImGuiKey_Escape)` funciona de cualquier modo.

### Advertencia sobre la lista de dibujo de fondo — LEE ESTO para plugins de selector de mapa

Si dibujas marcadores clicables mediante `ImGui::GetBackgroundDrawList()` (típico para superposiciones de radar / mapa grande), la lista de dibujo de fondo no tiene ninguna ventana ImGui que la respalde. La prueba de impacto del anfitrión recorre `ctx->Windows`, no encuentra nada bajo el cursor y vuelve a habilitar la transparencia al click — tus marcadores son visibles pero no se pueden clicar.

La solución: abre una ventana ImGui real que cubra tu área de selección y coloca un `ImGui::InvisibleButton` dentro de ella. La ventana es lo que el anfitrión somete a la prueba de impacto; el InvisibleButton te da `ImGui::IsItemClicked()` para detectar clics. Esquema:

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

// Dibuja marcadores mediante ImGui::GetForegroundDrawList() (o GetWindowDrawList()):
ImDrawList* dl = ImGui::GetForegroundDrawList();
ctx()->Terrain.EnumerateTgtLocations([&](const auto& tgt) {
    float sx, sy;
    if (ctx()->Render.GridToLargeMap(tgt.X, tgt.Y, 0.f, sx, sy)) {
        ImVec2 mp = ImGui::GetMousePos();
        bool hovered = std::hypot(mp.x - sx, mp.y - sy) < 12.f;
        dl->AddCircleFilled({sx, sy}, 8.f, hovered ? 0xFF00FFFF : 0xFFFFFF00);
        if (clickedThisFrame && hovered) {
            // el usuario seleccionó este POI
        }
    }
    return true;
});
ImGui::End();
```

Las ventanas más pequeñas que cubren solo la región del selector funcionan igual — al anfitrión no le importa el tamaño, solo que haya alguna ventana bajo el cursor.

### Ejemplo práctico — Añadir POI desde el Mapa

```cpp
class RadarPlugin : public PluginSDK::Plugin {
    bool m_pickerMode = false;

    void DrawUI() override {
        if (!ctx()->Game.IsInGame()) return;
        ImGui::SetCurrentContext((ImGuiContext*)ctx()->ImGuiContext);

        // Alternar con tecla rápida. El teclado llega al plugin independientemente del estado
        // de captura, así que esto funciona incluso cuando la superposición es transparente al click.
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
        // ... UI del selector (consulta la advertencia sobre la lista de dibujo de fondo
        //     para el patrón ImGui::Begin + InvisibleButton).
    }

    void OnDisable() override {
        // Por precaución. El anfitrión también limpia los marcadores al deshabilitar, pero
        // la limpieza explícita mantiene el estado consistente si algún frame síncrono
        // se dispara entre OnDisable y la gestión interna del PluginManager.
        ctx()->Overlay.SetIncludeSleepingEntities(false);
        ctx()->Overlay.SetWantsOverlayInput     (false);
    }
};
```

### Ventanas de información: `PluginSDK::InfoWindow` (`PluginInfoWindow.h`)

Dibuja una ventana que muestre información (un contador, una lista, un temporizador) con `PluginSDK::InfoWindow` en lugar de `ImGui::Begin` (desktop 366+). El anfitrión le da entonces el mismo botón de engranaje que a sus propias ventanas: **Bloquear ventana**, **Modo overlay del juego** (desactivado: la ventana sale del juego y puede colocarse en cualquier lugar de las pantallas del usuario), **Restablecer posición** y **Cerrar**. El anfitrión recuerda la posición y el tamaño de la ventana por separado dentro y fuera del juego, además de si está plegada, en su propio archivo, con la clave formada por el id de tu plugin y el id de la ventana, así que tu plugin no guarda ninguna posición para ella. Los plugins que la usan necesitan desktop 366 (`min_host_version` 366 en `tools/plugin_publish/plugins.json`).

```cpp
#include "../../POEFixer/plugin_sdk/PluginInfoWindow.h"

void DrawUI() override {
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
    if (!m_showList) return;
    PluginSDK::InfoWindowOptions o;
    o.id = "list";                            // estable: 1-48 caracteres de [A-Za-z0-9_.-]
    o.title = "Skill DPS";                    // nullptr para una ventana con ImGuiWindowFlags_NoTitleBar
    o.flags = ImGuiWindowFlags_AlwaysAutoResize;
    o.defaultPos = ImVec2(40, 200);
    o.legacyPos = ImVec2(m_oldX, m_oldY);     // una posición que guardaste antes: rellena una sola vez el almacén del anfitrión
    ImGui::SetNextWindowBgAlpha(0.8f);        // el estilo a nivel de ventana va antes de la ventana...
    {
        PluginSDK::InfoWindow window(ctx()->Overlay, o, &m_showList);   // Cerrar pone m_showList a false
        if (window) ImGui::Text("...");
    }                                         // ...la ventana termina aquí: quita los estilos después de este punto
    if (!m_showList) SaveSettings();
}
```

Reglas:

- Llámala solo desde `DrawUI`. No dibuja nada cuando la ventana está cerrada, plegada o no se muestra en este frame.
- No llames nunca a `SetNextWindowPos` ni a `SetNextWindowCollapsed` para ella, y a `SetNextWindowSize` solo para una ventana `AlwaysAutoResize` / `NoResize`: el anfitrión se encarga del resto.
- Aplica el estilo a nivel de ventana (`PushStyleVar`, `PushStyleColor`, `SetNextWindowBgAlpha`, `SetNextWindowSizeConstraints`) antes de la ventana y quítalo después de que termine, nunca entre medias. Fuera del juego la ventana se dibuja en otro contexto de ImGui: mientras la ventana está abierta, el anfitrión enlaza tu plugin a él (`ctx()->ImGuiContext` lo sigue) y lo vuelve a enlazar al contexto original al final.
- Dentro de la ventana dibuja solo en la propia ventana (sin `GetForegroundDrawList()`) y compara `ImGui::GetIO().MousePos` con posiciones de la pantalla del juego solo mientras `window.Detached()` sea false.
- Conserva tus flags de clic a través dentro del juego (`NoInputs`, o `NoMove` mientras tus ajustes estén cerrados): el anfitrión solo las levanta mientras la ventana está fuera del juego.
- En un anfitrión anterior a 366, el mismo código dibuja una ventana ImGui normal en `legacyPos` / `defaultPos`, sin el engranaje.

### Ciclo de vida y agregación

- Todas las solicitudes son **idempotentes** — llamar a `Set(true)` dos veces seguidas es una operación nula la segunda vez; el contador no se incrementa dos veces.
- Todas se **agregan con OR** con el propio estado del anfitrión y la solicitud de cada otro plugin. Varios plugins en modo selector simultáneamente coexisten sin problemas.
- El anfitrión **limpia automáticamente** todos los marcadores de un plugin cuando el plugin se deshabilita (mediante la pestaña Plugins, deshabilitación por fallo o apagado). Un fallo a mitad de frame no dejará permanentemente la superposición en modo de captura — pero los plugins bien comportados siguen emparejando sus llamadas on/off para que los demás plugins y el juego permanezcan reactivos en el ínterin.
- **Latencia:** una llamada a Set actualiza el marcador de forma síncrona, pero el cambio de comportamiento efectivo se manifiesta en el próximo frame del anfitrión (entrada de superposición) o en el próximo tick del worker de GameClient (filtros de entidades, escaneo de entidades, lista de objetos de alijo). Infrafotograma, inobservable.
- Todos los métodos son **seguros para llamar desde cualquier hilo**.

### Salida del mando (`ctx()->Gamepad`)

Un plugin puede pulsar botones del propio mando del juego (desktop 366+), igual que lo hacen AutoPot y Hotkeys del anfitrión. El anfitrión suma la pulsación a lo que el jugador pulsa en el mando que el juego tiene seleccionado (XInput o entrada nativa compatible). No instala ningún mando virtual ni driver, y una pulsación solo llega al juego mientras el juego está en modo mando y la propia ventana del juego está en primer plano.

```cpp
void OnEnable(bool) override {
    if (ctx()->Gamepad.IsSupported()) ctx()->Gamepad.RequestOutput(true);   // mientras la función esté activada
}

// En tu propio hilo de trabajo, nunca en DrawUI: Pulse puede bloquearse unos cientos de milisegundos.
void Press() {
    if (ctx()->Game.IsHostAutomationActive()) return;
    if (!ctx()->Gamepad.GetState().Ready()) return;   // p. ej. KeyboardMode, o NotInFront: otra ventana tiene el foco
    switch (ctx()->Gamepad.Pulse(PluginSDK::GamepadButton::X, 120)) {
    case PluginSDK::GamepadPulseResult::Admitted: break;   // en camino al juego
    case PluginSDK::GamepadPulseResult::Refused:  break;   // ahora no, no se pulsó nada: vuelve a intentarlo más tarde
    default: break;                                        // NotRequested, HostAutomation, NotEnabled, ...
    }
}

void OnDisable() override {
    ctx()->Gamepad.Cancel();                 // suelta lo que siga pulsado
    ctx()->Gamepad.RequestOutput(false);
}
```

Reglas:

- **Pide primero.** Llama a `RequestOutput(true)` mientras la función que pulsa esté activada, no alrededor de cada pulsación: el anfitrión se conecta al mando del juego solo mientras algo lo pide (tu plugin, AutoPot o Hotkeys) y se desconecta cuando el último deja de pedirlo. Sin una solicitud, `Pulse` responde `NotRequested`. `RequestOutput(false)` retira la solicitud y suelta los botones que tu plugin todavía mantiene. El anfitrión retira tu solicitud cuando el plugin se deshabilita, se descarga o falla. La primera solicitud da a tu plugin una de las 16 ranuras de salida, que sigue siendo suya hasta que el plugin se deshabilita o se descarga, también después de una retirada; cuando no queda ninguna ranura libre, `RequestOutput(true)` devuelve `false` (inténtalo de nuevo más tarde).
- **Una pulsación termina sola.** `Pulse(button, holdMs, holdLeftTrigger)` mantiene el botón pulsado durante `holdMs` (100–9950 ms) y después lo suelta. `holdLeftTrigger` mantiene LT pulsado durante el mismo tiempo (combinaciones LT + botón). `Cancel()` suelta todos los botones que las pulsaciones de tu plugin todavía mantienen, y nunca las pulsaciones de otro plugin ni las del anfitrión.
- **Intervalo de repetición.** El mismo botón puede volver a pulsarse a partir de su tiempo de pulsación más unos 100 ms después de que se admitiera, así que un botón se repite como mucho cada 200 ms. Una pulsación anterior a ese momento responde `Refused` mientras `GetState().Status` es `Ready`. Estos intervalos son propios de tu plugin.
- **Los botones mantenidos se combinan.** Un botón que tu plugin mantiene pulsado se combina con el mismo botón pulsado por el jugador, AutoPot, Hotkeys u otro plugin: mientras está pulsado, sus pulsaciones de ese botón no producen ninguna pulsación nueva en el juego. Mantén un botón pulsado solo el tiempo que el juego lo necesite.
- **`Refused` se puede reintentar sin riesgo**: no se pulsó nada. `Admitted` significa que la pulsación se entregó al juego, no que el juego ya la haya leído.
- **Nada durante la automatización del anfitrión.** Mientras la automatización del anfitrión controla la entrada del juego (`ctx()->Game.IsHostAutomationActive()`), `Pulse` responde `HostAutomation`, y se suelta la pulsación que tu plugin todavía mantenga cuando la automatización comienza.
- **Hilos.** Todas las llamadas son seguras desde cualquier hilo. Llama a `Pulse` y `Cancel` desde tu propio hilo de trabajo, nunca desde `DrawUI`.
- **El modo de entrada del juego.** `GetState().ControllerUi` es `1` mientras el juego muestra su interfaz de mando, `0` con su interfaz de ratón y teclado y `-1` fuera del juego. En modo ratón y teclado el estado es `KeyboardMode` y las pulsaciones se rechazan: en ese caso envía tus propias teclas y clics.
- **Valores de estado**: `Idle` (nada pide salida), `WaitingForGame`, `NoController` (el juego no tiene ningún mando seleccionado), `KeyboardMode`, `Ready` (una pulsación puede llegar al juego ahora), `NotInFront` (otra ventana tiene el foco, incluida la propia ventana de menú de POEFixer: las pulsaciones se rechazan), `UnsupportedBuild`, `Busy` (ocupado temporalmente, termina solo: el anfitrión todavía está comprobando el juego o terminando un cambio de la salida del mando, u otro POEFixer tiene la salida del mando del juego), `Error` (se recupera solo), `UnsupportedController` (solo un anfitrión anterior a 374: el mando seleccionado no era XInput), `ForeignHook` (otra herramienta modifica la entrada del mando), `IncompatibleBridge` (reinicia el juego), `Unsupported` (un anfitrión anterior a 366). `GetState().Port` es el índice de usuario XInput que lee el juego mientras el estado es `Ready` o `NotInFront`; si no, `-1`. `ctx()->Game.IsForeground()` también cuenta las propias ventanas de POEFixer como el juego; para las pulsaciones del mando, guíate por `GetState().Ready()`.

Un mando nativo no tiene índice XInput: `GetState().Port` permanece en `-1` aunque la salida esté lista. Comprueba `GetState().Ready()` o `Status`, no `Port`, para saber si está lista. La compatibilidad nativa depende de la versión del host y del juego.
- **Botones**: `A`, `B`, `X`, `Y`, `Start`, `Back`, `DPadUp`, `DPadDown`, `DPadLeft`, `DPadRight`, `LB`, `RB`, `LS`, `RS` (clics de los sticks), `LT`, `RT` (gatillos, pulsados a fondo). El botón Guide no se puede enviar y los sticks nunca se mueven.
- En un anfitrión anterior a 366, `IsSupported()` es false, `RequestOutput` devuelve false, `Pulse` responde `Unsupported` y `GetState().Status` es `Unsupported`. Un plugin que pulsa botones necesita `min_host_version` 366 (`tools/plugin_publish/plugins.json`).

---

## 14. Precios — precios de ítems cargados por el anfitrión

El anfitrión carga los precios de mercado en un hilo de fondo y los expone a todos los plugins a través de `ctx()->Prices`. Los plugins **no** obtienen los precios por sí mismos — hay una única base de datos de precios compartida detrás del radar integrado, las superposiciones del anfitrión y todos los plugins.

- La **fuente de precios** (poe.ninja por defecto, o poe2scout) y la **liga** las elige el usuario en **Configuración → Ajustes → Precios**. Los plugins siempre leen esa selección; no hacen una propia.
- Los precios **se actualizan mientras el programa está en marcha**: aproximadamente una vez por hora, tras una carga fallida y de inmediato cuando el usuario elige otra fuente o liga. Descarta todos los precios guardados cuando cambie `ctx()->Prices.GetRevision()`; nunca los conserves durante toda la sesión.
- Cada precio está **denominado en Chaos**. `GetRates()` da la conversión a Divine / Exalted si quieres mostrarlo en esas unidades.

### Consultar un precio

```cpp
PluginSDK::PriceResult p = ctx()->Prices.LookupPrice("Divine Orb");
if (p.found) {
    ctx()->Log.Info(("Divine Orb = " + std::to_string(p.chaos) + "c").c_str());
    // p.category — qué categoría coincidió (currency, fragments, runes,
    // …, o una categoría de objeto único). Útil para ramificar entre moneda y único.
}
```

`LookupPrice` toma el **nombre de visualización** de un ítem (nombre de moneda, nombre único o tipo base) y realiza una comparación aproximada en el lado del anfitrión en todas las categorías cargadas. Una falta de coincidencia devuelve `found == false` con todos los precios a cero.

| Campo `PriceResult` | Tipo | Significado |
|---|---|---|
| `found`    | `bool`        | Se encontró un precio |
| `chaos`    | `float`       | Precio en Chaos Orbs (la unidad canónica) |
| `divine`   | `float`       | El mismo precio expresado en Divine Orbs |
| `exalt`    | `float`       | El mismo precio expresado en Exalted Orbs |
| `category` | `std::string` | Categoría que coincidió (currency / fragments / runes / … / una categoría de objeto único) |

### Consultar un ítem (`LookupPriceByItem`)

`LookupPrice` compara un nombre, así que su respuesta depende del nombre que pasas: los nombres en inglés siempre funcionan, pero los nombres de tipos base que lees del juego vienen en el idioma del juego (§8). `LookupPriceByItem` (desktop 371+) valora el propio ítem, por su identidad (rareza, nombre único, ruta del ítem base), así que da el mismo precio en todos los idiomas del juego. Un ítem único sin identificar se valora a partir de su arte.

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

- `item` es la dirección de una entidad de ítem: la `Address` de un ítem del inventario, o la `Address` de una entidad WorldItem en el suelo (el anfitrión lee el ítem que contiene).
- `englishName` (opcional) recibe el nombre en inglés por el que se buscó el precio, también cuando el ítem no tiene precio. Úsalo para compararlo con tus propias listas de ítems en inglés, o como clave de caché que no cambia con el idioma del juego.
- Cada llamada vuelve a leer el ítem de la memoria del juego, en tu hilo: llámala una vez por ítem y guarda en caché el nombre en inglés por id de entidad en lugar de llamarla en cada frame.
- `found == false` con un nombre en inglés: el ítem es conocido pero no tiene precio. `found == false` con `""`: no se pudo leer el ítem (por ejemplo, ya no está allí).
- En un anfitrión anterior a 371, `CanLookupByItem()` es `false` y `LookupPriceByItem` responde `found == false` y `""`: allí busca el precio por nombre.

### Tasas y estado de carga

```cpp
PluginSDK::PriceRates  r = ctx()->Prices.GetRates();   // divineInChaos, exaltedInChaos
PluginSDK::PriceStatus s = ctx()->Prices.GetStatus();
if (!s.loaded) {
    // Aún no está listo (todavía cargando, o todas las categorías fallaron).
    // s.catsOk / s.catsPending / s.catsFailed muestran hasta dónde llegó el cargador.
}
```

`GetStatus().loaded` es la comprobación que hay que hacer antes de mostrar precios — pasa a verdadero solo cuando han llegado las tasas de conversión más al menos la primera categoría. Hasta entonces, muestra un estado "cargando precios…" en lugar de ceros.

---

## 15. Dispositivos Runeshape

`ctx()->Runeshape` expone los dispositivos **Expedition2Encounter** ("Runeshape") que el anfitrión ha resuelto en el área actual, junto con la recompensa que otorgaría cada receta. El anfitrión realiza el recorrido de la cadena de dispositivos y la comparación de recetas sin conexión; tu plugin simplemente lee el resultado. Esto es lo que impulsa la etiqueta de recompensa del radar integrado y la ventana Runeshape de NinjaPricer — un plugin de terceros puede renderizar los mismos datos.

```cpp
for (const PluginSDK::Runeshape& rs : ctx()->Runeshape.Runeshapes()) {
    // rs.color da a cada dispositivo un color distinto (úsalo para agrupar/teñir).
    // rs.bestIndex es el índice de la recompensa con mayor precio (o -1).
    for (const PluginSDK::RuneshapeReward& rw : ctx()->Runeshape.Rewards(rs.entityId)) {
        if (rw.priced)
            ctx()->Log.Info((rw.name + " x" + std::to_string(rw.count) +
                             " = " + std::to_string(rw.totalChaos) + "c").c_str());
        if (rw.propagatingCount > 0)   // 0.5.4: runa(s) que se transfieren al siguiente remanente
            ctx()->Log.Info(("  propagates: " + rw.propagatingRunes).c_str());
    }
}
```

| Campo `Runeshape` | Tipo | Significado |
|---|---|---|
| `entityId`    | `uint64_t`    | Id de entidad del dispositivo — pásalo a `Rewards()` |
| `color`       | `uint32_t`    | RGBA empaquetado, estable por dispositivo (para agrupar/teñir) |
| `isUnique`    | `bool`        | El dispositivo ofrece una receta de objeto único |
| `holeCount`   | `int`         | Número de ranuras de runa en el ancla |
| `anchorName`  | `std::string` | Nombre de la runa ancla |
| `rewardCount` | `int`         | Número de ranuras de recompensa |
| `bestIndex`   | `int`         | Índice de la recompensa con mayor `totalChaos`, o `-1` |
| `propagatingSlots` | `std::vector<int>` | Índice(s) de ranura de runa cuya runa **se propaga** al siguiente remanente (transferencia 0.5.4); normalmente 1, a veces 2 |

| Campo `RuneshapeReward` | Tipo | Significado |
|---|---|---|
| `name`       | `std::string` | Nombre del objeto de recompensa |
| `count`      | `int`         | Cantidad otorgada |
| `unitChaos`  | `float`       | Precio por unidad en Chaos (del servicio Prices) |
| `totalChaos` | `float`       | `unitChaos × count` |
| `priced`     | `bool`        | Se encontró un precio para esta recompensa |
| `propagatingRunes`   | `std::string` | Runa(s) en las ranuras propagantes de esta receta — lo que se transfiere si completas esta receta; p. ej. `"Power"` o `"Cold, Time"`; vacío si la receta no cubre la ranura |
| `propagatingCount`   | `int`         | Número de runas propagantes para esta recompensa |
| `propagatingHasRare` | `bool`        | Alguna runa propagante es rara ("morada"/valiosa) |

Los precios de las recompensas provienen de la misma base de datos `ctx()->Prices`, por lo que una recompensa sin precio (`priced == false`) normalmente significa que los precios aún no se han cargado, o que la fuente de precios no incluye el objeto.

**Propagación de runas (0.5.4).** Cada remanente selecciona aleatoriamente una *ranura* de runa cuya runa **se transfiere** al siguiente remanente (en el juego: el resaltado con corona dorada en la lista de Runeshape Combinations). `Runeshape::propagatingSlots` es la lista de ranuras en bruto; como es una *posición* de ranura, la runa que se propaga difiere por receta, por lo que `RuneshapeReward::propagatingRunes` la resuelve por recompensa. Esto es lo que impulsa el punto amarillo de ranura de NinjaPricer y el marcador por recompensa.

---

## 16. Datos del panel del atlas

`ctx()->Atlas` expone el panel en vivo del **atlas de endgame** — los nodos de mapa, su adyacencia por ancla, la selección Rite actual y los pesos de elegibilidad en bruto — leídos del lado del anfitrión a través de los offsets de atlas de GameLibrary. Esto es lo que impulsa el overlay de atlas integrado y el plugin de referencia **ForetoldRewards**. Todo parte de `GetPanel()`: `0` significa que la UI del atlas no está construida (no estás en el juego / panel cerrado).

```cpp
if (!ctx()->Atlas.GetPanel()) return;                     // atlas UI absent
for (const PluginSDK::AtlasNode& n : ctx()->Atlas.Nodes()) {
    // n.gridX / n.gridY are stable per map; n.marker / n.mapState carry UI state.
    std::string name = ctx()->Atlas.GetNodeName(n.uiAddress);  // resolve lazily
}
uint32_t seed = ctx()->Atlas.GetLineSeed();               // 0 = no Rite line
```

| Método | Devuelve | Propósito |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Dirección del panel del atlas; `0` = panel ausente |
| `Nodes(detail)` | `std::vector<AtlasNode>` | Todos los nodos del atlas (`gridX/Y`, `uiAddress`, `marker`, `flags`, `biome`, `mapState`); el `detail` por defecto omite nombres — resuélvelos vía `GetNodeName()` |
| `Connections()` | `std::vector<AtlasConnection>` | Adyacencia por ancla (`x/y` + hasta 5 `neighbors`); depende del viewport |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `which=0` mapas revelados de la línea Rite, `which=1` anclas elegidas (en orden de elección) |
| `GetLineSeed()` | `uint32_t` | Seed de selección de recompensas Rite; `0` = sin línea Rite / panel ausente |
| `Weights()` | `std::vector<AtlasWeight>` | Filas de pesos de elegibilidad en bruto (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | Nombre mostrado para la `uiAddress` de un nodo (`""` si no se resuelve) |

El `AtlasServiceAbi` pasado por valor está congelado (otro miembro de HostAbi se añadió después de él), así que cualquier lectura futura del atlas debe llegar como una nueva función tail de HostAbi — nunca como un nuevo miembro de `AtlasServiceAbi`.

---

## 17. Datos del trial de Sekhema

`ctx()->Sekhema` expone los datos del mapa de piso del **Trial of the Sekhemas** — el grafo estático de salas, las elecciones de la run actual y las filas de FK de contenido de cada sala — además de las lecturas de flags de StateMachine que las salas del trial necesitan. Las llamadas de grafo toman explícitamente la dirección UI del panel del trial: parte de `GetPanel()` (el anfitrión encuentra el panel por sí mismo, dondequiera que el juego lo coloque entre sus ventanas) o ejecuta tu propio BFS del árbol de UI prefiltrado con el barato `ProbeFloor()`. Esto es lo que impulsa el plugin de referencia **SekhemaHelper**.

```cpp
uintptr_t panel = ctx()->Sekhema.GetPanel();
if (!panel) return;                                       // not on a trial floor
PluginSDK::SekhemaFloor floor = ctx()->Sekhema.GetFloor(panel);
for (const PluginSDK::SekhemaRoom& r : ctx()->Sekhema.Rooms(panel)) {
    bool chosen = r.layer < (int)floor.choices.size() && floor.choices[r.layer] == r.index;
    // r.connections lists the room indices in the NEXT layer
}
```

| Método | Devuelve | Propósito |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Panel del trial resuelto por el anfitrión; `0` = ausente / modo mando / no en el juego |
| `ProbeFloor(uiAddress)` | `int` | Número de capas del FloorData en `uiAddress`, `0` = no es un piso de trial (prefiltro BFS barato) |
| `GetFloor(panel)` | `SekhemaFloor` | Cabecera del piso: `layerCount`, `roomCounts`, `choices` (índice elegido por capa, `0xFF`=ninguno), `counter` |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | Grafo estático de salas en orden `(layer, index)`; cada una tiene `connections` hacia la capa siguiente |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | Filas de FK de contenido por sala, resueltas a `rowId` / `rowName` (despacha según `tablePath`) |
| `GetRoomUsedFlag(sm)` | `int` | Flag de StateMachine usada/cerrada: `1`=usada, `0`=activa, `-1`=ilegible |
| `GetStateMachineValue(sm, i, out)` | `bool` | Un valor de shared-state (8 B por entrada `define_shared_state`, en orden de definición) |
| `GetUiStringId(uiAddress)` | `std::string` | El texto mostrado del elemento, el mismo campo que `Ui.GetText`, cortado a 255 bytes; los números del HUD del trial son textos de este tipo |

---

## 18. Persistencia de la configuración

Convención: `<plugin directory>/config/settings.json`. `Directory()` devuelve la ruta absoluta UTF-8 a la carpeta de tu plugin; para las operaciones con archivos usa `DirectoryPath()` (un `std::filesystem::path` seguro para UTF-8; consulta §3).

Para configuraciones triviales, un escritor JSON hecho a mano funciona bien y mantiene la DLL autocontenida. Consulta `Plugins/Radar/src/RadarSettings.h` para un ejemplo funcional. El esqueleto:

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

Para datos estructurados (objetos anidados, arrays), incorpora una biblioteca JSON real en la carpeta de tu plugin. El anfitrión no impone una elección.

`SaveSettings` se llama periódicamente (~60s) y al deshabilitar; no necesitas llamarlo tú mismo.

---

## 19. Registro de logs

```cpp
ctx()->Log.Debug("verbose detail");
ctx()->Log.Info ("normal status");
ctx()->Log.Warn ("something unexpected");
ctx()->Log.Error("operation failed");
ctx()->Log.Log  ("custom-level", "message");
```

Los cuatro niveles se enrutan al logger central del anfitrión. Los mensajes aparecen en la pestaña Logs del anfitrión y en el archivo de log en disco. Formatea tú mismo antes de llamar; el anfitrión no acepta varargs estilo printf.

Internamente, los métodos de conveniencia emiten las cadenas `"Debug"`, `"Info"`, `"Warning"` y `"Error"` (`Warn` se asigna a `"Warning"`). El puente del anfitrión hace una comparación insensible a mayúsculas/minúsculas, por lo que un plugin que llame a `Log("warn", "msg")` también se enruta correctamente — pero los métodos de conveniencia son más claros.

---

## 20. Memoria (usuario avanzado)

Primitivas de memoria directas. **Prefiere los servicios de alto nivel** siempre que sea posible — entienden los offsets, manejan cambios de ABI y son seguros frente a SEH. Las lecturas directas de memoria solo son apropiadas cuando no existe una llamada de mayor nivel para lo que necesitas.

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

Si te encuentras recurriendo a estas a menudo, pregúntate si los datos que necesitas pertenecen a los servicios de mayor nivel.

---

## 21. Puente / Seguridad SEH

Cada llamada entre DLLs entre el anfitrión y un plugin se ejecuta dentro de un bloque `__try / __except` en el lado del anfitrión. Un plugin con mal comportamiento que dereferencia un puntero obsoleto, divide por cero o falla de otra forma dentro de una llamada SDK obtiene un error registrado — el proceso del anfitrión **no** crashea, el juego sigue funcionando y el usuario puede seguir utilizando otros plugins.

Eso no significa que los plugins puedan ser descuidados. SEH atrapa el síntoma, no la causa. Si tu plugin lanza fallos en cada frame, el usuario ve una avalancha de logs de error y tus datos son efectivamente no disponibles. Maneja los retornos nulos de las llamadas SDK, comprueba las banderas `Valid` en los datos de componentes y no dereferences direcciones `uintptr_t` directamente — pásalas a través de las llamadas `ComponentsService` / `Ui` / `Memory` que ya envuelven RPM correctamente.

El anfitrión puede lidiar con un plugin con errores. No puede lidiar con una DLL de plugin colgada — un `DrawSettings` que tarda 100ms bloquea todo el hilo de UI. Mantén el trabajo por frame económico.

---

## 22. Trampas comunes

Una lista corta de cosas con las que los autores de plugins se topan al integrarse por primera vez. La mayoría están documentadas en línea más arriba; recopiladas aquí como una lista de verificación.

1. **`OnAreaChange` se dispara antes de que la rejilla de caminabilidad sea reparseada.** No refresques `WalkableGridHandle` desde el evento — sondea por frame en `DrawUI` e intercambia cuando `Data()` cambie. (§11)
2. **`Entity::Zone` siempre es `None` para el jugador local.** Es una clasificación de distancia desde el jugador, por lo que el jugador está por definición a distancia cero. No lo muestres en visualizaciones de información del jugador.
3. **`Components.ReadMods()` devuelve solo banderas de resumen — sin listas de mods.** Para listas de mods por tipo, llama a `Inventory.ReadItemMods(entityAddr)`. (§8)
4. **Los ítems caídos en el suelo pueden carecer de `EntitySubtype`.** Si estás filtrando ítems en el mundo, prefiere `EntityType == Item || EntityType == Chest` sobre una comprobación de subtipo más estrecha.
5. **`Directory()` devuelve una ruta absoluta.** No antepongas tú mismo el directorio del EXE — obtendrás `EXEDIR\EXEDIR\Plugins\X` y tus escrituras de configuración aterrizarán fuera de la carpeta del plugin.
6. **`ctx()` devuelve `const Context*`.** Los métodos mutadores como `EventsService::Subscribe` requieren `const_cast`. Esto es intencional — los servicios que no mutan deberían ser imposibles de mutar accidentalmente.
7. **`ImGui::SetCurrentContext` es por DLL.** Llámalo en cada punto de entrada que dibuje (`OnEnable`, `DrawUI`, `DrawSettings`) porque la DLL del plugin tiene su propio estado ImGui por defecto. Desde POEFixer 366, el anfitrión también enlaza el contexto por ti justo antes de cada `DrawUI` y `DrawSettings` (la exportación `PluginSDK_BindImGui` que emite `POEFIXER_PLUGIN_INFO`; recompila con el SDK actual para obtenerla). Con **Menú en ventana separada** activado, `DrawUI` (la superposición dentro del juego) y `DrawSettings` (la ventana del menú) se ejecutan en **dos contextos ImGui distintos**, cada uno una vez por frame del anfitrión: nunca compares valores de `ImGui::GetFrameCount()` / `GetTime()` ni conserves `ImGuiID` / punteros de ventana entre ambos, y nunca uses `io.DisplaySize` dentro de `DrawSettings` como tamaño del juego — usa `ctx()->Game.GetScreenSize()`. Un plugin compilado antes de 366 nunca se vuelve a enlazar: con **Menú en ventana separada** activado, no se llama a su `DrawUI` mientras la superposición dentro del juego está en ejecución (su pestaña lo indica), así que recompílalo con el SDK actual.
8. **Los ayudantes de conveniencia releen el componente en cada llamada.** `GetHealthPercent(addr)` hace un `ReadLife(addr)` fresco internamente. Si ya tienes la estructura `Life` de una llamada anterior, accede a sus campos directamente en su lugar.

---

## 23. Referencia rápida de servicios

Resumen de una línea de cada método público en cada servicio. Usa las secciones en prosa de arriba para las firmas de tipo completas y notas de uso.

### GameService
| Método | Devuelve | Propósito |
|---|---|---|
| `GetSnapshot()` | `Snapshot` | Vista completa por frame, incluyendo `Entities` |
| `GetSnapshot(entityType)` | `Snapshot` | Filtra `Entities` por `EntityType` antes de la conversión; los demás campos del snapshot se siguen rellenando |
| `GetState()` | `GameState` | Enum: `InGame`, `Login`, `Loading`, … |
| `IsAttached()` | `bool` | Proceso del juego adjuntado |
| `IsInGame()` | `bool` | State == InGame |
| `IsForeground()` | `bool` | La ventana del juego o la de la superposición de POEFixer tiene el foco |
| `IsMenuVisible()` | `bool` | Se muestra el menú propio de POEFixer |
| `IsOverlayMode()` | `bool` | El anfitrión está en superposición (transparente al click) |
| `GetProcessId()` | `DWORD` | PID del juego |
| `GetGameWindow()` | `HWND` | Handle de ventana del juego |
| `GetScreenSize()` | `ScreenSize` | floats `{Width, Height}` |
| `GetGold()` | `int` | Contador de oro del personaje (`0` cuando no estás en el juego) |
| `GetAreaId()` | `std::string` | Id WorldArea en bruto de la zona actual (lleva el número de piso de las Sekhemas) |
| `GetHiveblood(out)` | `bool` | Recurso del árbol Genesis (Hiveblood) → `out`; `false` en anfitriones antiguos / no en el juego |
| `GetAreaMods()` | `std::vector<AreaMod>` | Líneas del panel de información del área del mapa actual, `{statRowIndex, value, text, statId}`; identifica por `statId` (Id de Stats.dat, vacío en anfitriones antiguos); ver §6 |
| `IsHostAutomationActive()` / `HasHostAutomationFlag()` | `bool` | La automatización del anfitrión controla la entrada del juego: retén tu propia entrada (desktop 365+); ver §6 |
| `EnumerateStashObjects()` / `HasStashObjects()` | `std::optional<std::vector<StashObject>>` | Objetos de alijo y de alijo del gremio del área, rango 2 primero; requiere `EntityScan::StashObjects`; ver §6 |
| `EnumerateStashTabs(domain)` / `HasStashTabs()` | `StashTabList` | Pestañas del panel abierto del alijo propio / del gremio: nombres, rectángulos, pestaña seleccionada; ver §6 |

### EntitiesService
| Método | Devuelve | Propósito |
|---|---|---|
| `Enumerate(cb)` | — | Visita cada entidad cercana (devuelve `false` para detener) |
| `GetPlayer()` | `Entity` | La entidad del jugador local |
| `FindById(id)` | `std::optional<Entity>` | Búsqueda por id de entidad |
| `GetWorldItemInner(addr)` | `std::optional<Entity>` | Entidad interna del ítem para un contenedor WorldItem (ítems en el suelo) |
| `Watch(id)` | — | Marca el id de una entidad para `IsWatched`; no fija nada (§7) |
| `Unwatch(id)` | — | Quita la marca |
| `IsWatched(id)` | `bool` | El anfitrión ha visto activa la entidad marcada; sigue siendo `true` después de que se haya ido |
| `GetWatchedComponents(id)` | `std::optional<ComponentAddresses>` | Direcciones de los componentes de cualquier entidad de la lista actual, observada o no; `nullopt` cuando no está en ella |

### ComponentsService
| Método | Devuelve | Propósito |
|---|---|---|
| `ReadLife / ReadRender / ReadPositioned / ReadTargetable / ReadChest / ReadShrine / ReadStack / ReadCharges / ReadPlayer / ReadAnimated / ReadTransitionable / ReadTriggerableBlockage / ReadMinimapIcon / ReadStateMachine / ReadBase / ReadMods / ReadStats / ReadBuffs / ReadActor / ReadNpc / ReadDiesAfterTime` | Estructura de componente | 21 lectores, uno por tipo de componente |
| `EnumerateBuffs(addr)` | `std::vector<Buff>` | Buffs activos en la entidad |
| `EnumerateActiveSkills(addr)` | `std::vector<ActiveSkill>` | Habilidades de un componente `Actor` (ver §7 para la tabla de campos de ActiveSkill) |
| `EnumerateSkillStats(skillDetailsAddr)` | `std::vector<SkillStatEntry>` | Conjuntos de estadísticas evaluadas de UNA habilidad (`{SetIndex, StatId, Value}`, `StatId` = fila de Stats.dat + 1) — el conjunto 0 es el contexto actual, incl. el DPS del panel de habilidades (691, ×100); ver §7 |
| `EnumerateStats(addr)` | `std::vector<StatEntry>` | Stats provenientes de ítems + buffs |
| `EnumerateItemMods(addr)` | `std::vector<Mod>` | Mods alcanzables desde un componente `Mods` |
| `EnumerateMonsterMods(ompAddr)` | `std::vector<MonsterMod>` | Mods de monstruo de un componente `ObjectMagicProperties` (`Components.OMP`) — `Id` / `Name` / `Metadata` + `Hash16` / `Hash32`; detección al aparecer, antes de cualquier buff |
| `ReadGroundEffect(entityAddr)` | `GroundEffect` | Tipo de efecto de suelo + radio a partir de una entidad `VisibleServerGroundEffect` — pasa la dirección de la ENTIDAD; compara con `TypeId` (`ShockedGround`/`IgnitedGround`/…). Distingue efectos que comparten una misma ruta de entidad |
| `GetHealthPercent / GetEsPercent / GetManaPercent` | `float` | Ayudantes de % de conveniencia |
| `IsAlive(addr)` | `bool` | Health > 0 |
| `GetItemRarity(addr)` | `int` | Rareza de un componente `Mods` |
| `IsItemIdentified(addr)` | `bool` | Bandera de identificado |
| `GetStackCount(addr)` | `int` | Recuento actual de stack |
| `IsChestOpened(addr)` | `bool` | Bandera de cofre abierto |
| `GetPlayerName(addr)` | `std::string` | Nombre del jugador de un componente `Player` |
| `GetWorldPosition(renderAddr, x, y, z)` | `bool` | Accesor de conveniencia para coordenadas del mundo |

### InventoryService
| Método | Devuelve | Propósito |
|---|---|---|
| `Scan(inventoryId)` | — | Desencadena un re-escaneo en el lado del anfitrión (`-1` = todos) |
| `Get(inventoryId)` | `Inventory` | Un inventario, ítems ya poblados |
| `GetItems(inventoryId)` | `std::vector<InventoryItem>` | Solo ítems |
| `GetAll()` | `std::vector<Inventory>` | Todos los inventarios escaneados |
| `GetName(inventoryId)` | `const char*` | Nombre del inventario (`"MainInventory1"`, `"Cursor1"`, …); `"Inventory_<id>"` para un id sin nombre propio, como una pestaña del alijo |
| `ReadItemRarity(addr)` | `int` | Rareza por entidad (resuelve automáticamente contenedores WorldItem) |
| `ReadItemStackCount(addr)` | `int` | Stack por entidad (resuelve automáticamente contenedores WorldItem) |
| `ReadItemBaseTypeName(addr)` | `std::string` | Tipo base (UTF-8 localizado), resuelve automáticamente contenedores WorldItem |
| `ReadItemUniqueName(addr)` | `std::string` | Nombre único, en inglés en todos los idiomas del juego (también el nombre aleatorio de un raro identificado), resuelve automáticamente contenedores WorldItem |
| `ReadItemPath(addr)` | `std::string` | Ruta `Metadata/Items/...`, resuelve automáticamente contenedores WorldItem |
| `ReadItemMods(addr)` | `ItemMods` | Banderas de resumen + 5 vectores de mods por tipo, resuelve automáticamente contenedores WorldItem |
| `FormatStat(statKey, v0, v1)` | `std::string` | Texto al estilo del juego para una clave de stat + valor(es) mediante el formateador `.csd` del anfitrión; vacío hasta que carguen las descripciones |
| `FormatStatLocalized(statKey, v0, v1, language)` | `std::string` | El mismo texto en un idioma del juego (`"Korean"`, `"ru"`, ...), UTF-8; el 5.º argumento opcional `bool* pending` se activa mientras ese idioma carga (vuelve a pedirlo más tarde); vacío con un idioma desconocido o en un anfitrión anterior a 347 |
| `ReadItemBaseStats(addr)` | `ItemBaseStats` | Valores defensivos base (Energy Shield calculado; Ward/Armour/Evasion base); `Valid` falso sin componente Armour; resuelve automáticamente contenedores WorldItem |
| `ReadItemAggregatedStats(addr)` | `std::vector<std::pair<int,int>>` | `{statId, value}` agregados (piedra guía Item Rarity 8103 / Pack Size 8104 / Monster Rarity 8105 / Monster Effectiveness 8106 / Waystone Drop Chance 8107); resuelve automáticamente contenedores WorldItem |
| `ScanMerchantTabs()` | — | Mantener publicada cada pestaña de mercader cargada (`10100+`): `Scan(PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST)` y luego `Scan(-1)`; cada 250–1000 ms mientras las muestras (desktop 395+, §8) |
| `HasItemListing()` / `ReadItemListing(addr)` | `bool` / `ItemListing` | El anuncio de un ítem: su nota, el precio que contiene (tipo, importe, código de moneda) y su estado de bloqueo; `Status` 1 / -1 / -2 (desktop 395+, §8) |
| `HasGrantedSkills()` / `ReadItemGrantedSkills(addr)` | `bool` / `GrantedSkillList` | Las habilidades que otorga un ítem: la ruta, el nombre en el idioma del juego y el nivel de cada gema; `Status` = su número, -1 o -2 (desktop 395+, §8) |
| `HasUnveilOptions()` / `ReadUnveilOptions()` | `bool` / `UnveilOptionList` | Las ofertas de The Well of Souls en pantalla: el Id, el HASH32 y el nivel de Mods.dat de cada oferta, los valores obtenidos, el tier para el ítem de la ranura y ese ítem; `Status` = su número (0 = ninguna en pantalla), -1 o -2 (desktop 396+, §8) |

### UiService
| Método | Devuelve | Propósito |
|---|---|---|
| `Read(addr)` | `UiElement` | Campos del elemento (rect, banderas, número de hijos) |
| `GetChildren(addr)` | `std::vector<uintptr_t>` | Direcciones de elementos hijos |
| `GetChildAt(addr, index)` | `uintptr_t` | Hijo único por índice |
| `FollowPath(root, indices, count)` | `uintptr_t` | Recorre una ruta de índices conocida |
| `IsVisible(addr)` | `bool` | El indicador de visibilidad del propio elemento, no el de sus ancestros (§9) |
| `GetStringId(addr)` | `std::string` | El texto mostrado del elemento, UTF-8 localizado (el mismo campo que `GetText`) |
| `GetText(addr)` | `std::string` | El texto mostrado del elemento, UTF-8 localizado |
| `ComputeScreenRect(addr, x, y, w, h)` | `bool` | Rect final en espacio de pantalla |
| `GetGameUiRoot()` | `uintptr_t` | Raíz de la UI en el juego |
| `GetUiRoot()` | `uintptr_t` | Raíz UI de nivel superior |
| `GetCullValue()` | `int` | Umbral de descarte de UI del anfitrión |
| `FindPanelByStringId(parent, stringId)` | `uintptr_t` | El primer hijo directo de `parent` cuyo texto mostrado es igual a `stringId` |
| `GetControlName(addr)` / `HasControlNames()` | `std::string` | Nombre de control independiente del idioma, `""` si no tiene (desktop 365+); ver §9 |
| `FindElements(root, text, match, maxDepth, visibleOnly, maxResults)` / `HasFindElements()` | `std::vector<uintptr_t>` | Búsqueda acotada en anchura por nombre de control, prefijo o texto localizado; ver §9 |

### RenderService
| Método | Devuelve | Propósito |
|---|---|---|
| `WorldToScreen(wx, wy, wz, sx, sy)` | `bool` | Proyección en perspectiva |
| `GridToLargeMap(gx, gy, worldZ, sx, sy)` | `bool` | Proyectar a la superposición del mapa grande |
| `GridToMiniMap(gx, gy, worldZ, sx, sy)` | `bool` | Proyectar al minimapa |
| `GetLargeMapTransform()` | `MapTransform` | Transformación pre-multiplicada para cálculos por lotes |
| `GetMiniMapTransform()` | `MapTransform` | Lo mismo, para el minimapa |

### TerrainService
| Método | Devuelve | Propósito |
|---|---|---|
| `GetWalkableGrid()` | `WalkableGridHandle` | Handle RAII al mapa de bits de caminabilidad de 4 bits por tile |
| `GetHeightGrid()` | `HeightGridHandle` | Handle RAII a las alturas de terreno por tile |
| `IsWalkable(gx, gy)` | `bool` | Una celda de la rejilla de caminabilidad empaquetada; los anfitriones sin `GetAreaRooms` leen el byte equivocado (decodifica `GetWalkableGrid()` en ellos) |
| `GetTerrainHeight(gx, gy)` | `float` | Z en espacio del mundo |
| `GetWorldToGridConvertor()` | `float` | Factor de conversión mundo → rejilla |
| `EnumerateTgtLocations(cb)` | — | Visita cada instancia TGT en el área actual |
| `GetAreaRooms()` | `AreaRooms` | Las salas generadas del área tal como las compara el radar: ruta `.arm`, límites en tiles, centro en la rejilla; `{Supported, Ready, Revision, Rooms}`; ver §11 |
| `GetAreaRoomsRevision(&ready)` | `uint64_t` | Revisión de la lista de salas actual, `0` mientras no esté preparada; un valor distinto de cero nunca se reutiliza para otra lista; comprobación barata antes de `GetAreaRooms()` |
| `AreaRoom::Matches(pattern)` | `bool` | La regla `RoomPattern` del radar: nombre completo, mayúsculas/minúsculas ASCII ignoradas, solo `*` |

### MemoryService
| Método | Devuelve | Propósito |
|---|---|---|
| `Read(addr, buf, size)` | `bool` | RPM crudo |
| `ReadString(addr)` | `std::string` | Cadena estrecha terminada en nulo |
| `ReadWString(addr)` | `std::wstring` | Cadena ancha terminada en nulo |
| `ReadStdWString(addr)` | `std::wstring` | Lee un contenedor `std::wstring` del lado del juego (maneja SSO) |
| `ReadStdVector(addr, elemSize, maxElems)` | `std::vector<uint8_t>` | Bytes crudos; reinterprétalos como tu tipo |
| `GetBaseAddress()` | `uintptr_t` | Base del módulo del juego |
| `GetModuleSize()` | `uintptr_t` | Tamaño del módulo del juego |
| `GetPatternAddress(name)` | `uintptr_t` | Búsqueda de patrón con nombre |

### LogService
| Método | Propósito |
|---|---|
| `Debug / Info / Warn / Error(msg)` | Emite al nivel correspondiente |
| `Log(level, msg)` | Cadena de nivel personalizada |

### EventsService
| Método | Devuelve | Propósito |
|---|---|---|
| `Subscribe(kind, cb)` | `Token` | Despacho genérico |
| `OnAreaChange / OnFrame / OnGameAttached / OnGameDetached(cb)` | `Token` | Ayudantes de suscripción de una línea |
| `Unsubscribe(token)` | — | Termina una suscripción; desactivar el plugin solo la silencia, descargarlo la termina (§12) |

### OverlayService
| Método | Devuelve | Propósito |
|---|---|---|
| `SetIncludeSleepingEntities(enable)` | — | Activar la recepción de entidades `EntityState::Useless` en `EntitiesService.Enumerate` |
| `SetWantsOverlayInput(enable)` | — | Solicitar al overlay que capture clics del ratón en lugar de ser transparente a clics |
| `SetEntityScanFlags(flags)` / `HasEntityScanFlags()` | — | Ampliar el escaneo de entidades del anfitrión (`EntityScan::IncludeSleeping`, `EntityScan::StashObjects`); desktop 365+ |
| `HasInfoWindows()`; `PluginSDK::InfoWindow` (`PluginInfoWindow.h`) | — | Una ventana de información con el menú de engranaje del anfitrión (bloquear, sacar del juego, restablecer posición, cerrar) y posiciones que recuerda el anfitrión; desktop 366+ |

Todos son idempotentes, por plugin, combinados con OR junto al anfitrión y otros plugins, y se limpian automáticamente al desactivar o descargar. Consulta la sección 13 para el patrón completo (incluyendo la advertencia sobre la lista de dibujo en segundo plano para plugins selectores de mapa).

### FlasksService
| Método | Devuelve | Propósito |
|---|---|---|
| `GetFlask(slot)` | `std::optional<Flask>` | Frasco de vida/maná por ranura del cinturón (0=vida, 1=maná); `nullopt` fuera de rango o si no está en el juego |
| `GetCharm(slot)` | `std::optional<Charm>` | Amuleto por ranura del cinturón (0..2); `nullopt` fuera de rango o si no está en el juego |
| `AllFlasks()` | `std::vector<Flask>` | Todas las ranuras de frascos incl. vacías (entradas `FlaskSlotCount()`) |
| `AllCharms()` | `std::vector<Charm>` | Todas las ranuras de amuletos incl. vacías (entradas `CharmSlotCount()`) |
| `FlaskSlotCount()` | `int32_t` | Número de ranuras de frascos (2 en POE2) |
| `CharmSlotCount()` | `int32_t` | Número de ranuras de amuletos (3 en POE2) |

Consulta la sección 8 ("Frascos y amuletos") para las tablas de campos `Flask` / `Charm` y la limitación de `PerUseEffective`.

### PricesService
| Método | Devuelve | Propósito |
|---|---|---|
| `LookupPrice(name)` | `PriceResult` | Búsqueda difusa de precios en el lado del anfitrión por nombre de visualización (`found`, `chaos`, `divine`, `exalt`, `category`) |
| `LookupPriceByItem(item, &englishName)` | `PriceResult` | Precio por la identidad del ítem (rareza, nombre único, ruta base), el mismo en todos los idiomas del juego; `englishName` (opcional) recibe el nombre en inglés por el que se buscó; `found == false` y `""` en un anfitrión anterior a 371; ver §14 |
| `CanLookupByItem()` | `bool` | El anfitrión valora ítems por su identidad (desktop 371+) |
| `GetRates()` | `PriceRates` | Tasas de conversión Divine / Exalted → Chaos |
| `GetStatus()` | `PriceStatus` | Compuerta `loaded` + conteos por categoría (`catsOk` / `catsPending` / `catsFailed`) |
| `GetRevision()` | `uint64_t` | Revisión de la instantánea, la selección y las anulaciones de precios; invalida las cachés de precios y de etiquetas renderizadas cuando cambia una revisión distinta de cero, aunque las tasas de conversión no cambien. Devuelve `0` cuando un anfitrión anterior no proporciona el callback opcional. |

### RuneshapeService
| Método | Devuelve | Propósito |
|---|---|---|
| `Runeshapes()` | `std::vector<Runeshape>` | Todos los dispositivos Expedition2Encounter resueltos (id, color, anchor, `bestIndex`) |
| `Rewards(entityId)` | `std::vector<RuneshapeReward>` | Ranuras de recompensa por dispositivo, cada una con precio obtenido a través del servicio Prices |

### AtlasService
| Método | Devuelve | Propósito |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Dirección del panel del atlas; `0` = ausente |
| `Nodes(detail)` | `std::vector<AtlasNode>` | Todos los nodos del atlas (coordenadas de rejilla, `marker`, `mapState`) |
| `Connections()` | `std::vector<AtlasConnection>` | Adyacencia por ancla (depende del viewport) |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `0` = mapas revelados de la línea Rite, `1` = anclas elegidas |
| `GetLineSeed()` | `uint32_t` | Seed de selección de recompensas Rite (`0` = ninguno) |
| `Weights()` | `std::vector<AtlasWeight>` | Filas de pesos de elegibilidad en bruto (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | Nombre mostrado del nodo (`""` si no se resuelve) |

### SekhemaService
| Método | Devuelve | Propósito |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Panel del trial resuelto por el anfitrión; `0` = ausente |
| `ProbeFloor(uiAddress)` | `int` | Número de capas del FloorData (`0` = no es un piso de trial); prefiltro barato |
| `GetFloor(panel)` | `SekhemaFloor` | Cabecera del piso (`layerCount`, `roomCounts`, `choices`, `counter`) |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | Grafo estático de salas en orden `(layer, index)` |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | Filas de FK de contenido por sala (`rowId` / `rowName`) |
| `GetRoomUsedFlag(sm)` | `int` | `1`=usada, `0`=activa, `-1`=ilegible |
| `GetStateMachineValue(sm, i, out)` | `bool` | Un valor de shared-state (orden de definición) |
| `GetUiStringId(uiAddress)` | `std::string` | El texto mostrado del elemento, como `Ui.GetText`, cortado a 255 bytes |

### GamepadService
| Método | Devuelve | Propósito |
|---|---|---|
| `IsSupported()` | `bool` | El anfitrión ofrece salida del mando a los plugins (desktop 366+) |
| `RequestOutput(enable)` | `bool` | Pedir o retirar la salida del mando (una retirada suelta lo que este plugin mantiene); `false` en un anfitrión anterior, para un plugin que no está habilitado o cuando ninguna de las 16 ranuras de salida está libre |
| `Pulse(button, holdMs = 100, holdLeftTrigger = false)` | `GamepadPulseResult` | Pulsar un botón durante 100–9950 ms: `Admitted`, `Refused`, `NotRequested`, `HostAutomation`, `NotEnabled`, `BadArgument`, `Unsupported` |
| `Cancel()` | — | Soltar todos los botones que las pulsaciones de este plugin todavía mantienen (nunca los de nadie más) |
| `GetState()` | `GamepadState` | `Status`, `Port`, `ControllerUi`, `Requested`, `Ready()` |

La solicitud es por plugin y se descarta al desactivar o descargar. Consulta la sección 13 ("Salida del mando") para las reglas.

### LanguageService
| Método | Devuelve | Propósito |
|---|---|---|
| `IsSupported()` | `bool` | El anfitrión responde el idioma del programa y del juego, los textos del kit y las revisiones de datos del juego (desktop 371+) |
| `UiLanguage(&revision)` | `std::string` | El idioma del programa como código de programa (`en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW`); `revision` (opcional) cambia cada vez que el anfitrión carga un idioma; `"en"` y `0` en un anfitrión antiguo |
| `GameLanguage()` | `GameLanguageInfo` | El idioma del cliente del juego: `gameCode` (`en`, `ru`, `pt-BR`, `zh-TW`, `ko-KR`, ...), `csdName` (`English`, `Russian`, ...: el argumento de idioma de `FormatStatLocalized`), `revision` (cambia solo cuando cambia el idioma), `known` (`false` e inglés en un anfitrión antiguo) |
| `GameString(id, gameCode = nullptr)` | `std::string` | El texto de UI propio del juego (ClientStrings) para `id` en un idioma del juego (`nullptr` = el actual); `""` cuando es desconocido o en un anfitrión antiguo |
| `GameDataRevision(group)` | `uint64_t` | Generación de un grupo de datos del juego instalado (`PSDK_GAMEDATA_GROUP_RADAR_ICONS`, `PSDK_GAMEDATA_GROUP_DAT_SCHEMA`): recarga lo que derivaste de él cuando cambie; `0` = aún no hay datos, un grupo desconocido o un anfitrión antiguo |
| `HostText(key)` | `std::string` | El texto del anfitrión para una clave `plugin_kit_*` en el idioma del programa (las etiquetas que dibuja el propio `PluginUi.h`); `""` para cualquier otra clave o en un anfitrión antiguo |

Los textos propios de tu plugin pasan por `PluginSDK::I18n::Tr` / `TrF` / `TrId` / `Language()` / `Revision()` (`PluginI18n.h`). Consulta la sección 5 ("Idioma del programa y del juego", "Localización").

---

## 24. Versionado

`PluginAbi.h` define:

```cpp
constexpr int PLUGIN_SDK_VERSION = 6;
```

Antes de `CreatePlugin`, el anfitrión compara el `sdk_version` de tu bloque de información (`PluginSDK_GetInfo`, §26) con su propio `PLUGIN_SDK_VERSION`; si no coinciden, rechaza el plugin. `GetSDKVersion()` es una ayuda de la clase base que el anfitrión no llama.

La versión del SDK no es la versión de tu plugin. La versión `X.Y.Z` propia del plugin está en `POEFIXER_PLUGIN_INFO` y rige las actualizaciones (§26, §28); `PluginSDK_GetInfo` también indica las versiones del SDK y de ImGui con las que se compiló la DLL, y el anfitrión comprueba ambas antes de `CreatePlugin`.

El anfitrión también verifica `HostAbi::version` y `HostAbi::size_bytes` dentro de `PluginSDK_AttachHost` (definido en línea por `PluginSDK.h` cuando se establece `PLUGIN_EXPORTS`). Si alguno de estos campos no concuerda con aquello contra lo que se compiló el plugin, `ctx()` no es funcional. El accesor de la clase base `HostCompatible()` reporta false en ese caso, y cualquier plugin que quiera ser cortés debería rehusarse a actuar:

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

## 25. Plugins de ejemplo

Cuatro plugins están diseñados para leerse como documentación:

- **[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)** — escaparate de superficie amplia. Un plugin que toca casi todos los servicios, organizado como un `examples/*.h` por área del SDK (Buffs, Entities, Inventory, Flasks, Memory, UI Explorer, Component Reader, Render, Terrain, Events, Log, Skills y Prices) más un banner de resumen de cobertura. Léelo cuando quieras ver cómo se *utiliza* un servicio, en contexto; p. ej., la pestaña **Prices** es la demostración canónica de obtención de precios (§14).

- **[`Plugins/Radar/`](https://github.com/POEFixer/Radar)** — ejemplo enfocado del mundo real. ~200 líneas. Una superposición de radar construida enteramente sobre el SDK público — sin offsets, sin lecturas directas de memoria. Renderiza el mapa caminable más puntos por entidad vía `Render.GridToLargeMap`. Léelo cuando quieras ver el código *mínimo* para un resultado particular.

- **[`Plugins/FarmCounter/`](https://github.com/POEFixer/FarmCounter)** — seguimiento de sesiones de farmeo. Partidas de mapas, valor del botín mediante `ctx()->Prices`, modificadores de zona mediante `ctx()->Game.GetAreaMods`, instantáneas de inventario, un historial SQLite incluido y una superposición. Muestra cómo distribuir persistencia y una superposición en una sola DLL.

- **[`Plugins/NinjaPricer/`](https://github.com/POEFixer/NinjaPricer)** — superposición de precios de objetos. Valora los ítems del inventario y del suelo mediante el servicio de precios compartido del anfitrión (`ctx()->Prices`, §14), sin código de red propio, y añade una ventana de recompensas por Runeshape (`ctx()->Runeshape`, §15). Muestra, en un caso real, la iteración de inventario y la valoración construidas sobre los servicios de datos del anfitrión.

Cada plugin oficial es un repositorio público en [github.com/POEFixer](https://github.com/POEFixer); la lista actual está en el catálogo de plugins ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)).

---

## 26. Información del plugin y versiones (obligatorio)

Cada plugin se describe una sola vez con `POEFIXER_PLUGIN_INFO`. La macro emite la función exportada `PluginSDK_GetInfo`, que POEFixer llama **antes** de `CreatePlugin`. Una DLL sin ella no se carga.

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

Escríbela exactamente una vez por plugin, en el ámbito global de un solo `.cpp`, después de incluir `PluginSDK.h` e `imgui.h`. Solo literales de cadena, un argumento por línea: las herramientas de publicación leen la macro del código fuente.

| Campo | Significado |
|---|---|
| id | Nombre de la carpeta = nombre de la DLL (`Plugins/FarmCounter/FarmCounter.dll`). De 1 a 64 caracteres de `A-Z a-z 0-9 _`. Un id distinto del nombre de la carpeta se carga igualmente, con un aviso. |
| nombre visible | UTF-8. Se muestra como título de la pestaña del plugin, en el Gestor de plugins y en el catálogo de plugins. Usa palabras normales con espacios (`"Farm Counter"`); `GetName()` sigue siendo el nombre interno. |
| versión | `X.Y.Z`: X tiene de 1 a 3 dígitos sin cero inicial, Y y Z exactamente un dígito cada uno. Sin prefijo ni sufijo (`1.0.0`, no `v1.0.0` ni `1.0.0-beta`). |
| autor | UTF-8, se muestra en el Gestor de plugins. |
| descripción | Una frase corta (200 bytes como máximo) que dice al jugador qué le aporta el plugin. Se muestra en el Gestor de plugins y en el catálogo. |

**Números de versión.** Cada publicación sube el último dígito en uno, y un 9 se acarrea: `1.0.8` → `1.0.9` → `1.1.0`, `1.9.9` → `2.0.0`. POEFixer ofrece una actualización solo cuando la versión publicada es mayor que la instalada, así que cada publicación necesita un número nuevo.

La macro comprueba el id, el formato de versión y la longitud de la descripción al compilar (`static_assert`), así que un valor incorrecto detiene la compilación con un mensaje claro. El plugin puede leer su propio bloque, por ejemplo para mostrar su versión: `PluginSDK_GetInfo()->version`.

**Qué rechaza POEFixer.** El anfitrión lee el bloque antes de `CreatePlugin` y no carga la DLL cuando:

- la DLL no tiene `PluginSDK_GetInfo` (se compiló para un POEFixer anterior a 364);
- el bloque está dañado o leerlo provoca un fallo;
- `sdk_version` difiere del `PLUGIN_SDK_VERSION` del anfitrión;
- `imgui_version_num` difiere del `IMGUI_VERSION_NUM` del anfitrión;
- la versión o el id incumplen las reglas anteriores.

Un plugin rechazado sigue en la lista con el motivo, y su pestaña y el Gestor de plugins ofrecen la actualización. La comprobación de ImGui existe porque un plugin compila su propia copia de Dear ImGui (§3) pero dibuja en el contexto ImGui del anfitrión. Las estructuras del contexto cambian entre versiones de ImGui, así que un plugin compilado con otra versión corrompería el estado de la interfaz del anfitrión o haría fallar la superposición.

**Después de `CreatePlugin`**, el anfitrión rechaza un plugin cuyas respuestas no pueden venir de este SDK: `CreatePlugin` no devuelve un objeto utilizable, `PluginSDK_AttachHost` o `GetName()` falla, o `GetName()` devuelve algo distinto de un texto legible de 256 bytes como máximo sin caracteres de control (se admite un puntero nulo: se usa el nombre de la carpeta). Es lo que hace una DLL compilada con un compilador cuya ABI de C++ difiere de la de Visual C++ (MinGW / GCC, clang en modo GNU) o con un `PluginSDK.h` modificado. El anfitrión no vuelve a llamar a ese plugin y mantiene su DLL cargada hasta que el programa termina, así que una actualización suya surte efecto en el siguiente inicio. Compila con Visual C++ (v143, x64) y los encabezados del SDK sin modificar.

**Un plugin que cierra el programa mientras se carga** (un fallo que ningún manejador de excepciones atrapa, como un heap dañado, o una salida desde el código del plugin durante `DllMain`, `CreatePlugin` o el `OnEnable` de un inicio) se omite en el siguiente inicio. El usuario ve el motivo en su pestaña y puede volver a cargarlo; una nueva versión de la DLL se vuelve a cargar sola.

**Un plugin que hace fallar o congela el programa en ejecución** se nombra y se recuerda (POEFixer 415+). Cuando el primer frame de un fallo después del código de Windows y del runtime de C++ está en tu DLL (en cualquier hilo, incluidos los tuyos: por ejemplo, una excepción que sale de uno de tus callbacks o hilos), o el programa deja de responder dentro de tu callback de frame (`Events.Subscribe` con `Frame`) o tu `DrawUI`, el siguiente inicio se lo atribuye a tu plugin. La primera vez en 7 días se avisa al usuario una vez. La segunda vez en 7 días el programa se inicia sin tu plugin (se conserva la elección del usuario de usarlo) hasta que el usuario haga clic en **Volver a activar** en su pestaña; después, solo un nuevo fallo o congelamiento lo detiene en un inicio posterior. Una nueva compilación de tu DLL (una actualización) reinicia la cuenta, y una semana sin incidentes la borra. Los plugins del catálogo del programa siguen la misma regla. Así que captura toda excepción en tus propios hilos y callbacks, nunca dejes que una salga de un hilo o de un callback de Windows, y mantén breves los callbacks de frame y `DrawUI`.

---

## 27. Kit de interfaz para plugins (`PluginUi.h`)

`POEFixer/plugin_sdk/PluginUi.h` da a los ajustes del plugin el mismo aspecto que las pestañas propias de POEFixer (Health Bars, Atlas). Es un único archivo de cabecera y solo depende de `imgui.h` y de `PluginI18n.h`. Los colores salen del estilo actual de ImGui, que el anfitrión rellena con el tema del usuario, así que el plugin sigue cualquier tema sin nombrarlo. Pasa tus propios textos por `I18n::Tr` (§5, "Localización"); las pocas etiquetas propias del kit ya siguen el idioma del programa.

| Función | Qué aporta |
|---|---|
| `BeginCard(id)` / `EndCard()` | Una tarjeta con borde por sección, con relleno interior para que nada toque un borde |
| `Heading(icon, title, help)` | Título de sección en el color de acento sobre un separador (`icon` puede ser `nullptr`); el `help` opcional pone un `?` con la explicación larga justo después del título, en un hueco antes de la línea |
| `Hint(text)` | Una línea de explicación secundaria con ajuste de línea |
| `Tip(text)`, `HelpMarker(text)` | Información emergente multilínea con ajuste para el último elemento (también si está desactivado); un marcador `?` junto a un control con la explicación larga (para el título de una sección usa el `help` de `Heading`) |
| `Check(label, id, &value, tip)` | Casilla con un `###id` estable y una información emergente |
| `LabelColumn`, `Row(label)`, `RowNoWidth(label)` | Una columna de etiquetas medida por bloque de filas con la etiqueta a la izquierda; `Row` también fija un ancho de control razonable |
| `SliderIntRow`, `SliderFloatRow` | Etiqueta, deslizador limitado e información emergente en una llamada |
| `SubtleButton`, `ButtonWidth`, `AlignRight` | Botón secundario discreto, ancho de botón medido, alineación a la derecha |
| `Swatch`, `Combo`, `InputString`, `InputStringMultiline` | Muestra de color, combo con ids de elementos estables, campos de texto para `std::string` |
| `ConfirmPopup(id, text)` | Pequeña confirmación no modal (se abre con `ImGui::OpenPopup(id)`) |
| `StatusPill(text, color)` | Pequeña etiqueta de estado redondeada ("Live", "Off") |
| `HotkeyCapture(id, &vk, tip)`, `KeyName(vk)` | Botón de asignación de tecla: haz clic en él y pulsa una tecla o un botón del ratón (derecho, central, 4, 5); Esc cancela, **Clear** quita la asignación. Guarda un código de tecla virtual de Windows |
| `Disclosure(label, id, open)` | Fila desplegable discreta que queda dentro de una tarjeta (sin `TreePop`) |
| `BeginDiagnostics(tip, id)` / `EndDiagnostics()` | La sección de diagnóstico del plugin: una tarjeta propia cuya única fila (icono de insecto, **Diagnostics**) la abre. Dibuja el contenido y llama a `EndDiagnostics()` solo si devolvió `true`; con `false` la tarjeta ya está cerrada |
| `IsCapturingHotkey()`, `IsWaitingForKey()` | `IsCapturingHotkey()` es verdadero mientras se asigna una tecla y hasta que se suelta la tecla asignada: pausa tus propios atajos mientras tanto. `IsWaitingForKey()` es verdadero solo mientras el botón espera una tecla |
| `WideEnoughForTwoColumns()` | Si todavía caben dos columnas |
| `TextOutlined`, `Panel`, `PanelPadding`, `SnapPx` | Dibujo de la superposición en el juego: texto ajustado a píxeles con contorno oscuro, el panel translúcido estándar |

Una tarjeta de ajustes:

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

Reglas de diseño:

1. **Tarjetas.** Una tarjeta por sección, `ImGui::Spacing()` entre tarjetas. Ningún texto, campo o botón toca el borde de la pestaña, de una ventana o de una tarjeta.
2. **Columna de etiquetas.** Las filas con etiqueta a la izquierda de un bloque comparten una `LabelColumn` creada con todas las etiquetas del bloque. Nunca fijes posiciones o anchos a mano como `SameLine(120)` o `PushItemWidth(80)`.
3. **Información emergente.** Todo control cuyo efecto no sea evidente lleva un `Tip(...)`. Los textos se ajustan (unos 30 em) o se dividen con `\n`. Los detalles largos van tras un `?`, no en la etiqueta: los de una sección, en `Heading(icon, title, help)`; los de un control, en `HelpMarker` (un `HelpMarker` tras un título quedaría en su línea).
4. **Los controles dependientes** se atenúan con `ImGui::BeginDisabled()` / `EndDisabled()`, nunca se ocultan.
5. **Ids estables.** Usa `Check(label, id, ...)` o `"Text###id"`, para que cambiar una etiqueta nunca reinicie el control.
6. **Dos columnas** solo si `WideEnoughForTwoColumns()`; si no, apila las tarjetas.
7. **Las teclas rápidas** usan `HotkeyCapture`, que guarda un código de tecla virtual que puedes pasar a `GetAsyncKeyState`.
8. **El texto de la superposición** usa `TextOutlined` (legible sobre cualquier fondo) y `Panel` para los fondos.
9. **Nada de `ImGui::BeginPopupModal`:** la superposición no puede gestionar los clics en el fondo de un modal. Usa `ConfirmPopup` o `ImGui::BeginPopup`.
10. **Comprueba en estrecho y en grande.** Estrecha la ventana de POEFixer y prueba Font Scale de 0.8 a 1.5: nada debe solaparse ni quedar cortado.
11. **Diagnostics** (simulaciones, estado del escaneo, lo que ve el plugin) van al final, dentro de `BeginDiagnostics` / `EndDiagnostics`, para que se vean igual en todos los plugins.

[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) usa el kit en su pestaña de ajustes y es el diseño de referencia.

---

## 28. Distribución y actualizaciones

**Compilación.** Compila la copia de Dear ImGui 1.93.0 del propio SDK, en `POEFixer/imgui/` (§3), nunca otra copia o versión de ImGui: el anfitrión rechaza un plugin compilado con otro `IMGUI_VERSION_NUM` (§26). Compila Release x64 sin información de depuración, para que la DLL no lleve referencia a PDB ni rutas de carpetas locales.

**Publicación.** Publica cada versión como una release de GitHub:

- etiqueta `v<versión>`, el mismo número que en `POEFIXER_PLUGIN_INFO` (`v1.2.3` para `"1.2.3"`);
- un único asset `<Name>.zip` con `Plugins/<Name>/<Name>.dll` y los archivos de ejecución que necesite tu plugin dentro de `Plugins/<Name>/` (por ejemplo `Plugins/SekhemaHelper/resources/`). Nada más puede ir en el zip: una entrada fuera de `Plugins/<Name>/` hace rechazar todo el paquete;
- sin archivos PDB y sin archivos con tus rutas locales;
- notas de la versión como líneas con viñeta `- `; POEFixer las muestra en "What's new".

Una actualización sustituye solo los archivos del zip y conserva el resto de archivos de la carpeta del plugin. No distribuyas archivos que tus usuarios modifican (ajustes, historial): créalos en tiempo de ejecución, para que una actualización nunca los sobrescriba.

**Cómo lo instalan los jugadores.**

- **Los plugins oficiales** aparecen en el catálogo de plugins de POEFixer ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)). Los jugadores los instalan desde **Plugins → Plugin Manager → Available**; la descarga se comprueba con el SHA-256 del catálogo.
- **Tu propio plugin** se puede instalar con **Plugins → Plugin Manager → Add from GitHub** y la dirección de tu repositorio. Para ello, el nombre del repositorio debe coincidir con el id del plugin, la última release debe tener la etiqueta `vX.Y.Z` y su asset debe llamarse `<Repo>.zip` (64 MiB como máximo). Un id que ya está en el catálogo oficial no se puede añadir así. Pide a los jugadores que añadan solo plugins de autores en los que confíen.

POEFixer comprueba el catálogo y los repositorios añadidos al iniciar y con el intervalo que elija el jugador. Ofrece una actualización cuando la versión de la última release es mayor que la instalada; la actualización se descarga, se comprueba y el plugin se recarga en su sitio conservando sus ajustes y su estado activado/desactivado. Un plugin instalado desde el Gestor de plugins se activa enseguida; un plugin copiado a mano en `Plugins/` empieza desactivado.

---

## Instantáneas de inventario (SDK v6, 2026-09-13)

`ctx()->Inventory.ReadSnapshot(inventoryId)` devuelve una única
`PluginSDK::InventorySnapshot` coherente:

| Campo | Significado |
| --- | --- |
| `Supported` | El anfitrión proporciona este callback opcional del SDK v6. |
| `Ready` | El inventario solicitado tiene un escaneo real de ítems que pertenece al área actual de la publicación retenida. |
| `ScanStamp` | Token opaco que identifica el escaneo completado de ese inventario; cero cuando no está disponible. Compara solo la igualdad. |
| `AreaChangeCounter` | Token de área de esa publicación retenida; compáralo con la instantánea del juego que use tu consumidor. |
| `Value` | Metadatos del inventario y copias propias de ítems y cadenas de la misma publicación; vacío cuando no está listo. |

Un resultado listo con `Value.Items.empty()` demuestra que el inventario está
vacío. Un resultado sin leer, ausente, desconectado, de un área obsoleta o
incompleto tiene `Ready == false`; no lo trates como vacío. La llamada lee una
caché: `Scan(id)` sigue siendo una petición asíncrona, y las lecturas repetidas
del mismo escaneo completado devuelven el mismo `ScanStamp`. Los consumidores
que necesiten dos escaneos coincidentes deben esperar a dos sellos diferentes y
distintos de cero. No interpretes el sello como un reloj ni le apliques una
conversión de antigüedad.

La publicación del inventario puede ser más reciente que una instantánea del
juego obtenida por separado. Antes de atribuir un escaneo a un mapa o a una
sesión, exige que su `AreaChangeCounter` coincida con esa instantánea del juego.
Rechaza una discrepancia sin consumir su `ScanStamp`. Esta comprobación también
se aplica a las lecturas de reinicio de sesión (peeks) realizadas antes del
siguiente frame del juego.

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

La ABI añade únicamente `HostAbi::read_inventory_snapshot` al final; el SDK
comprueba la extensión completa de `size_bytes` antes de leer su puntero. La
versión del SDK sigue siendo 6. `InventoryAbi`, `InventoryServiceAbi` y el
comportamiento existente de `Get`, `GetAll`, `GetItems` y `Scan` no cambian.
Ningún llamador debe combinar una comprobación de disponibilidad separada con la
enumeración heredada para reconstruir esta garantía.


---

[← Home](Home)
