[← Home](Home)

---

# Guide de Développement de Plugins

Les plugins POEFixer sont des DLL C++ natives chargées à l'exécution depuis `Plugins/<PluginName>/<PluginName>.dll`. Ils lisent l'état du jeu en direct, dessinent des superpositions ImGui, persistent leurs propres paramètres et s'abonnent aux événements de l'hôte.

---

## 1. Vue d'ensemble

Le SDK de plugin possède une architecture à trois couches :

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

- Les auteurs de plugins incluent exactement un en-tête : `POEFixer/plugin_sdk/PluginSDK.h`.
- Cet en-tête déclare tout dans l'espace de noms `PluginSDK::` et tire l'ABI C depuis `PluginAbi.h` en dessous. Vous pouvez mentionner que ce dernier existe ; vous n'y jetez presque jamais un œil.
- Tous les conteneurs `std::*` vivent à l'intérieur de la DLL du plugin. Seuls les POD traversent la frontière de l'hôte. Cela signifie qu'un plugin construit avec une version de toolchain ne peut pas s'emmêler avec la STL de l'hôte — les seuls types partagés sont les entiers, flottants, pointeurs et petites structures.

Localisez les en-têtes du SDK ici :

- `POEFixer/plugin_sdk/PluginSDK.h` — le wrapper C++ que les auteurs de plugins utilisent.
- `POEFixer/plugin_sdk/PluginAbi.h` — l'ABI C pure en dessous.

Plugins de référence livrés avec le dépôt (à lire comme documentation) : `Plugins/ExamplePlugin/`, `Plugins/Radar/`, `Plugins/FarmCounter/`, `Plugins/NinjaPricer/`. Chacun est un dépôt public sur [github.com/POEFixer](https://github.com/POEFixer).

---

## 2. Plugin Hello-world

Plugin minimal qui se charge et affiche un message dans le journal de l'hôte :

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

Compilez-le en `Plugins/Hello/Hello.dll`, redémarrez l'hôte, puis activez-le dans son onglet sous **Plugins**. `POEFIXER_PLUGIN_INFO` est obligatoire : sans lui, POEFixer refuse la DLL (§26).

---

## 3. Configuration du projet

Utilisez [`Plugins/ExamplePlugin/ExamplePlugin.vcxproj`](https://github.com/POEFixer/ExamplePlugin/blob/master/ExamplePlugin.vcxproj) comme modèle canonique. Les paramètres essentiels :

- **Type de configuration :** DynamicLibrary
- **Jeu d'outils de plateforme :** v143 (Visual Studio 2022)
- **Jeu de caractères :** Unicode
- **Standard du langage :** `stdcpp20`
- **Bibliothèque d'exécution :** `MultiThreadedDLL` (Release) / `MultiThreadedDebugDLL` (Debug). DOIT correspondre à l'hôte.
- **Définitions du préprocesseur :** `PLUGIN_EXPORTS;NDEBUG;_WINDOWS;_USRDLL;_CRT_SECURE_NO_WARNINGS`
- **Répertoires d'inclusion additionnels :** `$(SolutionDir)POEFixer`
- **Répertoire de sortie :** `$(SolutionDir)x64\Release\Plugins\<YourPlugin>\`
- **Nom de la cible :** doit correspondre au nom du dossier (`Plugins/MyPlugin/` → `MyPlugin.dll`)

L'hôte analyse chaque sous-dossier dans `Plugins/` et recherche `<FolderName>.dll`. La DLL doit exporter quatre symboles :

- `CreatePlugin` — factory ; retourne `PluginSDK::Plugin*`.
- `DestroyPlugin` — destructeur ; prend `PluginSDK::Plugin*`.
- `PluginSDK_AttachHost` — connecte le `Context`. Défini pour vous à l'intérieur de `PluginSDK.h` et émis automatiquement lorsque `PLUGIN_EXPORTS` est défini.
- `PluginSDK_GetInfo` — l'id du plugin, son nom affiché, sa version et la version d'ImGui avec laquelle il a été compilé. Émis par `POEFIXER_PLUGIN_INFO(...)` (§26).

Disposition source recommandée :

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

`Directory()` renvoie un chemin UTF-8 absolu enraciné dans le répertoire de l'EXE de l'hôte — n'ajoutez pas vous-même le chemin de l'EXE. La chaîne du répertoire est possédée par valeur à l'intérieur de `PluginSDK::Plugin`, donc elle survit aux réallocations de conteneurs de l'hôte et aux cycles de rechargement sans préoccupation de durée de vie.

Pour les opérations sur le système de fichiers, préférez **`DirectoryPath()`** à `Directory()`. `DirectoryPath()` renvoie un `std::filesystem::path` construit par une conversion explicite UTF-8→caractères larges. Passer la chaîne brute de `Directory()` à `std::filesystem::path` ou à `std::ifstream` laisse la page de codes ANSI du système réinterpréter les octets : un hôte installé sous un dossier utilisateur en cyrillique/CJK produit alors un chemin altéré, et les écritures de votre configuration aboutissent hors du dossier du plugin. Utilisez `Directory()` pour l'affichage et la journalisation ; utilisez `DirectoryPath()` dès que vous construisez un chemin ou ouvrez un fichier.

Chaque plugin inclut `POEFixer/imgui/imgui.h` avant `POEFIXER_PLUGIN_INFO`, qui en enregistre la version. Le SDK fournit Dear ImGui **1.93.0** dans `POEFixer/imgui/` ; compilez exactement cette copie, jamais une autre copie ou version d'ImGui, car l'hôte refuse un plugin compilé avec une autre version d'ImGui (§26). Pour dessiner, ajoutez ces fichiers à `<ClCompile>` (l'hôte les lie aussi, mais l'ImGui côté plugin est propre à chaque DLL) :

```
..\..\POEFixer\imgui\imgui.cpp
..\..\POEFixer\imgui\imgui_draw.cpp
..\..\POEFixer\imgui\imgui_tables.cpp
..\..\POEFixer\imgui\imgui_widgets.cpp
```

Dans `OnEnable`, `DrawUI` et `DrawSettings`, attachez-vous au contexte ImGui de l'hôte (il peut différer entre `DrawUI` et `DrawSettings`, voir le piège 7 au §22) :

```cpp
if (ctx()->ImGuiContext)
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
```

---

## 4. Hooks du cycle de vie

`PluginSDK::Plugin` est une classe de base virtuelle. Redéfinissez-les dans votre plugin (dans l'ordre d'appel approximatif) :

| Méthode | Appelée quand | Utilisation typique |
|---|---|---|
| `const char* GetName() const` | Une fois, juste après la construction | Renvoyer le nom d'affichage de votre plugin |
| `void OnEnable(bool isGameAttached)` | Lorsque l'utilisateur active le plugin (ou au démarrage si persisté) | Charger les paramètres, s'abonner aux événements, attacher le contexte ImGui |
| `void DrawSettings()` | Chaque frame tant que le panneau de paramètres du plugin est ouvert | Contrôles ImGui pour votre configuration |
| `void DrawUI()` | Chaque frame tant que le plugin est activé | Dessin de la superposition ImGui (utilisez `ImGui::GetBackgroundDrawList()` pour la superposition du jeu) |
| `bool WantsOverlay() const` | Interrogée chaque frame | Renvoyer `true` si vous souhaitez que l'hôte soit en mode superposition (transparent au clic) |
| `void SaveSettings()` | Toutes les 60 s (sauvegarde automatique de l'hôte), à la désactivation et à l'arrêt de l'hôte | Persister la config sur disque |
| `void OnDisable()` | Lorsque l'utilisateur désactive, ou à l'arrêt de l'hôte | Libérer les ressources, se désabonner des événements |

Seul `GetName` est obligatoire ; le reste a des valeurs par défaut sûres.

Avant `CreatePlugin`, l'hôte lit le bloc d'informations du plugin (§26) et refuse une DLL qui n'en a pas, ou qui a été compilée pour une autre version du SDK ou d'ImGui. Juste après `CreatePlugin`, l'hôte lit ce que renvoie `GetName()` comme des données non fiables : tout ce qui n'est pas un texte lisible d'au plus 256 octets sans caractère de contrôle fait refuser le plugin (§26).

---

## 5. Le Contexte

`ctx()` renvoie `const PluginSDK::Context*`, un agrégat de 18 services :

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

En un coup d'œil — à quoi sert chaque service :

| Service | Pourquoi vous y avez recours |
|---|---|
| `GameService`       | Snapshot, indicateurs d'état, infos écran + fenêtre |
| `EntitiesService`   | Énumérer, rechercher par id, surveiller le cycle de vie |
| `ComponentsService` | 21 lecteurs + 4 énumérateurs + ~10 helpers de commodité |
| `InventoryService`  | Scan, énumération, lectures de mods par item |
| `UiService`         | Parcours d'arbre, `FindPanelByStringId`, `ComputeScreenRect` |
| `RenderService`     | `WorldToScreen`, `GridTo{Large,Mini}Map`, transformations |
| `TerrainService`    | Grilles walkable + hauteur (RAII), emplacements TGT |
| `MemoryService`     | Primitives RPM — uniquement quand aucun appel de plus haut niveau ne convient |
| `LogService`        | `Debug` / `Info` / `Warn` / `Error` |
| `EventsService`     | `Subscribe` / `Unsubscribe` / `On{Area,Frame,Attach,Detach}` |
| `OverlayService`    | `SetIncludeSleepingEntities` / `SetWantsOverlayInput` — compatible avec les plugins carte |
| `FlasksService`     | Fioles de vie/mana + charmes — charges, `Usable`, `Active`, par utilisation, nombre de mods |
| `PricesService`     | `LookupPrice` / `GetRates` / `GetStatus` — prix des objets chargés par l'hôte, partagés par tous les plugins |
| `RuneshapeService`  | `Runeshapes` / `Rewards` — dispositifs Expedition2Encounter résolus + récompenses par dispositif |
| `AtlasService`      | `GetPanel` / `Nodes` / `Connections` / `Selection` / `GetLineSeed` / `Weights` — données live du panneau d'atlas endgame |
| `SekhemaService`    | `GetPanel` / `GetFloor` / `Rooms` / `Content` / lectures de flags de salle — données de carte d'étage du Trial of the Sekhemas |
| `GamepadService`    | `RequestOutput` / `Pulse` / `Cancel` / `GetState` — appuyer sur les boutons de la manette que lit le jeu (desktop 366+, §13) |
| `LanguageService`   | `UiLanguage` / `GameLanguage` / `GameString` / `GameDataRevision` — la langue du programme et celle du jeu (desktop 371+, ci-dessous) |

`ctx()` est valide depuis le moment où l'hôte appelle `OnEnable` jusqu'au retour de `OnDisable`. Ne mettez pas en cache `ctx()` à travers les rechargements à chaud ou les frontières de déchargement de DLL.

### Langue du programme et du jeu (`ctx()->Lang`)

POEFixer fonctionne avec deux langues (desktop 371+), et un plugin suit chacune là où elle s'applique :

- La **langue du programme** (**Configuration → Paramètres → Langue**) est la langue des menus de POEFixer. Les textes propres à votre plugin (libellés, infobulles, messages) la suivent, et `PluginI18n.h` s'en charge pour vous (sous-section suivante).
- La **langue du jeu** (**Langue du jeu** sur la même page ; détectée à partir du jeu, sauf si le joueur en choisit une) est la langue dans laquelle tourne le client de Path of Exile 2. Le texte du jeu que vous affichez ou que vous faites correspondre (noms d'items, lignes de mods, textes lus dans l'arbre UI) est dans cette langue. Elle peut différer de la langue du programme : un joueur peut utiliser POEFixer en anglais et le jeu en russe.

```cpp
const PluginSDK::GameLanguageInfo game = ctx()->Lang.GameLanguage();
// game.gameCode "ru", game.csdName "Russian"; English with game.known == false on an older host
std::string line = ctx()->Inventory.FormatStatLocalized(statKey, value, 0.0f, game.csdName.c_str());
std::string ok   = ctx()->Lang.GameString("OK");   // the game's own "OK" text, in the game language
```

| Appel | Ce qu'il apporte |
|---|---|
| `UiLanguage(&revision)` | La langue du programme sous forme de code de programme : `en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW`. `revision` change chaque fois que l'hôte charge une langue. `PluginI18n.h` la lit pour vous |
| `GameLanguage()` | `GameLanguageInfo` : `gameCode` (le code propre au jeu : `en`, `fr`, `de`, `pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko-KR`, `ja-JP`), `csdName` (`English`, `Russian`, `Simplified Chinese`, ... : l'argument `language` de `FormatStatLocalized`, §8), `revision` (ne change que lorsque la langue du jeu change) et `known` |
| `GameString(id, gameCode)` | Le texte d'interface propre au jeu (ClientStrings) pour `id` (`"OK"`, `"ItemPopupCorrupted"`, ...) tel que le jeu l'affiche, dans la langue de `gameCode` (`nullptr` = la langue actuelle du jeu) ; `""` quand l'id ou la langue sont inconnus |
| `GameDataRevision(group)` | La génération des données de jeu que l'hôte installe et met à jour pendant son exécution : `PSDK_GAMEDATA_GROUP_RADAR_ICONS` (`Resources/radar/icons.png`) et `PSDK_GAMEDATA_GROUP_DAT_SCHEMA` (`Resources/dat-schema/schema.min.json`). Quand elle change, relisez le fichier et reconstruisez ce que vous en avez tiré. `0` signifie pas encore de données (au premier lancement, le fichier peut arriver après le démarrage de votre plugin : continuez à vérifier) ou un groupe inconnu |
| `HostText(key)` | Le texte de l'hôte pour une clé `plugin_kit_*` dans la langue du programme : les libellés que `PluginUi.h` dessine lui-même (sous-section suivante). `""` pour toute autre clé |
| `IsSupported()` | L'hôte répond pour la langue du programme et du jeu, les textes du kit et les révisions des données de jeu |

Règles :

- **Ne comparez jamais un texte du jeu à un littéral anglais.** Un client russe affiche des noms et des boutons en russe. Reconnaissez les choses à ce qui ne change pas avec la langue : chemins d'entités et d'items, ids, noms de contrôle (`GetControlName`, §9), ou le texte propre au jeu dans la langue actuelle (`GameString`). Tarifez les items par leur identité (`LookupPriceByItem`, §14), pas par le nom que vous lisez.
- **Hôtes plus anciens.** Ces appels et `LookupPriceByItem` (§14) utilisent les six fonctions ajoutées à `HostAbi` après `gamepad_get_status` (desktop 371) : `get_ui_language`, `get_game_language`, `get_host_text`, `get_game_data_revision`, `lookup_price_by_item` et `get_game_string`. Chaque appel du SDK vérifie que le `size_bytes` de l'hôte couvre sa fonction et que le pointeur est défini avant d'appeler, de sorte que rien ne plante sur un hôte plus ancien : `UiLanguage` répond `"en"`, `GameLanguage` l'anglais avec `known == false`, `GameString` et `HostText` `""`, `GameDataRevision` `0`. Gardez une voie en anglais pour ces hôtes ; vous n'avez pas besoin de `min_host_version` 371. Le code qui appelle l'ABI brute fait la même vérification : `size_bytes >= offsetof(HostAbi, <field>) + sizeof(<field>)`.
- **Threads.** Chaque appel est sûr depuis n'importe quel thread. Si vous dérivez des données de la langue du jeu, reconstruisez-les quand `GameLanguage().revision` change.

### Localisation (`PluginI18n.h`)

Les textes propres à votre plugin suivent la langue du programme grâce à `PluginI18n.h`, que `PluginSDK.h` inclut. Gardez un fichier JSON plat par langue du programme à côté de votre DLL et dessinez chaque texte visible par l'utilisateur via `I18n::Tr`.

**Fichiers.** `Plugins/<Name>/lang/` contient un fichier par langue du programme, dix au total : `en.json`, `pt_BR.json`, `ru.json`, `th.json`, `de.json`, `fr.json`, `es.json`, `ja.json`, `ko.json` et `zh_TW.json` (chinois traditionnel). Chaque fichier est un objet JSON dont toutes les valeurs sont des chaînes, en UTF-8 (une marque d'ordre des octets est tolérée), de 1 Mio au plus, avec les mêmes clés dans chaque fichier :

```json
{
  "settings_show_monsters": "Show monsters",
  "status_found": "{count} items found"
}
```

Nommez les clés en snake_case d'après l'endroit où le texte apparaît (`settings_show_monsters`). Livrez `lang/` dans votre zip de release à côté de la DLL (`Plugins/<Name>/lang/*.json`, §28).

**L'anglais intégré.** `en.json` est compilé dans la DLL : l'anglais ne dépend donc jamais d'un fichier. `python tools/plugin_i18n/gen.py Plugins/<Name>` l'écrit sous la forme `src/lang_en.generated.h` (`lang_en.generated.h` à côté du projet quand le plugin n'a pas de dossier `src/`). Incluez cet en-tête une seule fois, dans un seul `.cpp`, après `PluginSDK.h`, et relancez l'outil chaque fois que `en.json` change. L'en-tête contient deux déclarations, triées par clé :

```cpp
inline constexpr PluginSDK::I18n::Entry kPluginLangEn[] = {
    { "settings_show_monsters", "Show monsters" },
    { "status_found", "{count} items found" },
};
inline const PluginSDK::I18n::EmbeddedEnglish g_pluginLangEn{ kPluginLangEn, std::size(kPluginLangEn) };
```

**Dessiner les textes.**

```cpp
using namespace PluginSDK;

ImGui::TextUnformatted(I18n::Tr("status_ready"));                         // a text
ImGui::Checkbox(I18n::TrId("settings_show_monsters"), &m_show);           // a label that is its ImGui id
const std::string count = std::to_string(n);
ImGui::TextUnformatted(I18n::TrF("status_found", { { "count", count } }).c_str());   // "{count} items found"
// The kit's Check takes its own id, so its label takes Tr:
PluginUi::Check(I18n::Tr("settings_show_monsters"), "showMonsters", &m_show, I18n::Tr("settings_show_monsters_tip"));
```

| Appel | Ce qu'il apporte |
|---|---|
| `I18n::Tr(key)` | Le texte de la clé dans la langue du programme : le fichier de cette langue, sinon l'anglais intégré, sinon la clé elle-même. Le pointeur reste valide pendant toute la durée de vie de la DLL, y compris après un changement de langue |
| `I18n::TrF(key, { { "name", value }, ... })` | `Tr(key)` avec ses espaces réservés `{name}` remplis, sous forme de `std::string`. Un argument que le texte ne nomme pas est ignoré ; un espace réservé sans argument reste `{name}` |
| `I18n::TrId(key)` | `"<text>###<key>"` : le libellé d'un widget dont l'id ImGui ne doit pas changer avec la langue |
| `I18n::Language()` | La langue que sert `Tr` : un code de programme, ou `"en"` quand votre plugin n'a pas de fichier pour la langue du programme |
| `I18n::Revision()` | Un nombre qui change chaque fois que l'hôte charge une langue du programme : reconstruisez ce que vous avez mis en cache à partir de `Tr` quand il change |

Règles (le contrôle de traduction ci-dessous vérifie les fichiers) :

- **Des ids qui ne changent jamais.** Chaque widget dont le libellé est son id ImGui prend `TrId` : `Checkbox`, `Button`, `TreeNode`, `BeginTabItem`, `Selectable`, `CollapsingHeader`, `MenuItem`, `Combo`. L'id reste celui de la clé dans toutes les langues : l'état ouvert ou fermé, l'onglet sélectionné et les dispositions enregistrées survivent donc à un changement de langue. Les helpers du kit qui prennent un id séparé (`Check(label, id, ...)`, `Combo(id, value, items)`, `Disclosure(label, id)`) prennent `Tr` pour leurs textes.
- **Pas de formats printf.** Un texte n'est jamais un format : ni `%d` ni `%s` dans une valeur, et passez les textes à `TextUnformatted`, pas à `Text`. Formatez les nombres dans votre code et passez-les à `TrF` comme espaces réservés nommés (`{count}`) ; une traduction peut déplacer un espace réservé mais garde les mêmes noms. Pas de `###` non plus dans une valeur : `TrId` ajoute l'id.
- **Rien de traduit dans un `static`.** Un `static` initialisé à partir de `Tr` garde la première langue pour toujours. Appelez `Tr` là où vous dessinez, ou reconstruisez les tableaux de libellés mis en cache (éléments de combo, en-têtes de colonnes) quand `I18n::Revision()` change.
- **Clés littérales.** Écrivez `Tr("settings_show_monsters")`, jamais une clé construite à l'exécution : le contrôle trouve chaque clé `Tr`, `TrF` et `TrId` de vos sources et exige qu'elle figure dans `en.json`.
- **Textes plus longs.** Les traductions sont souvent plus longues que l'anglais. Mettez en page avec des largeurs mesurées (`LabelColumn`, §27), jamais fixes, et vérifiez votre onglet dans une langue longue comme l'allemand.
- **Ce qui reste en anglais :** vos lignes de journal (`ctx()->Log`), les noms de fichiers, les clés de paramètres et les ids. Les noms du jeu (items, zones, mods) ne sont pas à vous de les traduire : affichez le texte propre au jeu (sous-section précédente).

**Le contrôle de traduction.** `python tools/plugin_i18n/gen.py --gate Plugins/<Name>` échoue, une ligne par problème, sur : une langue du programme sans son `lang/<code>.json`, un fichier en trop dans `lang/`, un fichier que le SDK refuserait, une clé manquante dans une langue ou en trop, un ensemble de `{name}` différent de celui de l'anglais, une conversion printf ou `###` dans une valeur, et une clé `Tr` / `TrF` / `TrId` de vos sources que `en.json` n'a pas. `--check` signale un en-tête d'anglais intégré qui ne correspond plus à `en.json`. Un plugin officiel n'est publié que si les deux réussissent.

**Comment la langue parvient à votre plugin.** Le SDK demande à l'hôte la langue du programme chaque fois que l'hôte lie votre contexte ImGui (avant `DrawUI` et `DrawSettings`) et, au plus toutes les 250 ms, depuis les appels ci-dessus : `Tr` suit ainsi un changement de langue sans aucun code de votre part. Le fichier d'une langue est lu une seule fois, la première fois que votre plugin rencontre cette langue, et chaque table lue reste chargée pendant toute la durée de vie de la DLL (dix au plus). Un fichier que le SDK refuse (qui n'est pas un unique objet de chaînes, ou de plus de 1 Mio) est consigné une fois dans le journal de POEFixer, et votre plugin reste en anglais dans cette langue. Une clé absente d'une langue affiche son texte anglais. Chaque appel fonctionne depuis n'importe quel thread.

**Hôtes plus anciens.** Sur un hôte antérieur à 371, qui ne peut pas indiquer sa langue, `Tr` répond en anglais et `Revision()` reste à `0`. La même DLL y tourne en anglais : la localisation n'exige pas de `min_host_version` plus élevé.

**Textes du kit.** `PluginUi.h` dessine quelques libellés qui lui sont propres : **Diagnostics**, les **Yes** / **Cancel** par défaut de `ConfirmPopup`, l'invite « Press a key... » du bouton de raccourci, **Clear** et son infobulle, et, dans `KeyName`, les boutons de la souris, les touches de modification, **None** et « Key {code} ». Ils viennent de l'hôte dans la langue du programme (`ctx()->Lang.HostText`), en anglais sur un hôte plus ancien ; les noms des touches du clavier restent en anglais. Ne traduisez que les textes que vous passez au kit.

**Exemple concret.** [`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) est localisé de cette façon : son dossier `lang/` contient les dix langues, et chaque texte de ses onglets passe par `Tr`, `TrF` ou `TrId`.

---

## 6. Lecture de l'état du jeu

`ctx()->Game.GetSnapshot()` renvoie un `Snapshot` typé par valeur — une vue immuable complète de la frame actuelle. `GetSnapshot()` parcourt `abi->entities.enumerate` et peuple `snap.Entities` avant de retourner, donc le coût se met à l'échelle avec le nombre d'entités proches. Appelez-le une fois par frame et réutilisez.

Si vous n'avez besoin que d'un seul type d'entité, passez un filtre `EntityType` :

```cpp
auto monsters = ctx()->Game.GetSnapshot(PluginSDK::EntityType::Monster);
```

Seuls les monstres figurent dans `monsters.Entities` ; `Player`, les données de zone, les cartes et les constantes vitales restent renseignés. Le SDK parcourt toujours les entrées ABI de l'hôte, mais ignore les autres types d'entités avant la conversion, évitant ainsi les allocations et les copies de leurs chaînes. Sans argument, `GetSnapshot()` conserve toutes les entités. Recompilez votre plugin avec le SDK mis à jour pour utiliser le filtre ; les hôtes v6 compatibles existants ne nécessitent aucune mise à jour, et la disposition ainsi que la version de l'ABI restent inchangées.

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

Ce que le snapshot transporte directement (aucun autre appel de service nécessaire) :
- État + indicateurs : `State`, `IsAttached`, `IsWindowValid`, `GameWindowForeground`, `IsTown`, `IsHideout`, `IsPaused`, `IsSkillTreeVisible`.
- Zone : `CurrentAreaName`, `CurrentAreaHash`, `CurrentAreaLevel`, `AreaChangeCounter`.
- Monde : `Player` (`Entity` complet), `Entities` (`std::vector<Entity>` complet), `Vitals`, `LargeMap`, `MiniMap`, `WorldToScreenMatrix[16]`.
- Fenêtre : `ScreenWidth`, `ScreenHeight`, `ProcessId`, `GameWindow`, `LastUpdateTime`, `WorldToGridConvertor`.

Ce qui n'est **pas** sur le snapshot — récupérez via les services : contenu de l'inventaire (`InventoryService`), buffs (`ComponentsService::EnumerateBuffs`), listes de mods par item (`InventoryService::ReadItemMods`), panneaux UI (`UiService`).

Helpers économiques lorsque vous n'avez pas besoin d'un snapshot complet :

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

`IsForeground()` est également vrai lorsque la superposition POEFixer elle-même a le focus. Un plugin qui envoie des entrées au jeu doit aussi exiger `GetForegroundWindow() == ctx()->Game.GetGameWindow()`. Le menu Échap du jeu correspond à `snap.IsPaused` / `GameState::Escape`.

`GetHiveblood` lit le compteur de ressource de l'arbre Genesis (Hiveblood) — une lecture host-tail routée via `GameService` (même famille que `GetGold` / `GetAreaId`) :

```cpp
int32_t hiveblood = 0;
if (ctx()->Game.GetHiveblood(hiveblood)) {
    // in a Genesis map: hiveblood holds the current resource count
}
// Returns false (leaving the out param untouched) when not in game, the chain
// is broken, or the host predates the tail function — always gate on the return.
```

### Modificateurs de zone (`GetAreaMods`)

`GetAreaMods()` renvoie les lignes du panneau d'informations de zone de la carte courante, dans l'ordre du panneau ; la liste est vide hors d'une carte. Identifiez un modificateur par `statId`, son Id Stats.dat : cette chaîne reste la même d'un patch à l'autre, tandis que `statRowIndex` (la clé de stat d'exécution du jeu, ligne Stats.dat + 1, la numérotation qu'utilise `EnumerateSkillStats`) se décale chaque fois qu'un patch du jeu insère des lignes dans Stats.dat.

```cpp
for (const auto& mod : ctx()->Game.GetAreaMods()) {
    // mod.text   "27% increased Rarity of Items found in this Area"
    // mod.statId "map_item_drop_rarity_+%"  (empty on an older host)
    // mod.value  27 (raw final value)
    if (mod.statId == "map_item_drop_rarity_+%") { /* ... */ }
}
```

Un modificateur dont la description tient sur deux lignes arrive sous forme de deux entrées avec le même `statId`. Le texte et l'Id proviennent de la même ligne de la table des modificateurs de carte de l'hôte : ils concordent donc toujours ; après un patch du jeu qui insère des lignes dans Stats.dat, tous deux sont corrects dès que l'hôte est mis à jour pour ce patch.

### Verrou d'automatisation de l'hôte (`IsHostAutomationActive`)

`IsHostAutomationActive()` vaut `true` tant que l'automatisation de l'hôte pilote les entrées du jeu : l'automatisation de craft, le trade en mode mémoire et Manual Buy, le trajet Auto-Stash (marche, dépôt, réapprovisionnement), la récupération du trade et la connexion automatique depuis le lobby. Un plugin qui envoie ses propres entrées (clics, touches) doit attendre sans rien faire tant qu'il vaut `true`. Pendant le craft, l'hôte ignore aussi les scans d'inventaire des plugins (`Inventory.Scan`). `HasHostAutomationFlag()` vaut `false` sur un hôte antérieur à desktop 365, où `IsHostAutomationActive()` répond toujours `false`.

```cpp
if (ctx()->Game.IsHostAutomationActive()) return;   // laisser l'hôte terminer d'abord
```

### Objets de réserve (`EnumerateStashObjects`)

Les objets de la réserve et de la réserve de guilde manquent souvent dans `Snapshot.Entities` : le jeu en marque beaucoup comme invalides, et la liste des entités les écarte. L'hôte tient une liste distincte d'objets de réserve pour son propre trajet vers la réserve et la fournit aux plugins tant que l'un d'eux la demande avec `ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects)` (§13) :

```cpp
ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects);   // p. ex. en entrant dans une ville / un repaire
// ... un tick d'hôte plus tard :
if (auto objects = ctx()->Game.EnumerateStashObjects()) {
    for (const auto& o : *objects) {
        // o.Domain (StashDomain::Own / Guild), o.Rank (2 = la Stash / GuildStash sans skin,
        // 1 = un skin, une réserve d'affinité ou une réserve de familier), o.GridX / o.GridY, o.WorldX/Y/Z,
        // o.EntityId, o.EntityAddress, o.Path
    }
}
ctx()->Overlay.SetEntityScanFlags(0);   // quand vous n'en avez plus besoin
```

Les objets arrivent rang 2 en premier : le premier objet d'un domaine est donc celui que choisirait le propre trajet vers la réserve de l'hôte. `std::nullopt` signifie « non disponible » : personne ne demande la liste, l'hôte ne l'a pas encore construite (premier tick d'hôte après la demande, chargement, hors jeu) ou l'hôte est antérieur à desktop 365 (`HasStashObjects()` faux). Un vecteur vide est une vraie réponse : cette zone n'a aucun objet de réserve. Les objets sans position connue sont omis.

### Onglets de réserve (`EnumerateStashTabs`)

`EnumerateStashTabs(domain)` liste les onglets du panneau de réserve OUVERT d'un domaine (`StashDomain::Own` ou `StashDomain::Guild`), dans l'ordre de la liste d'onglets, avec les noms d'onglets donnés par l'utilisateur et les rectangles de clic en pixels client (les coordonnées qu'utilise `ComputeScreenRect`) :

```cpp
auto list = ctx()->Game.EnumerateStashTabs(PluginSDK::StashDomain::Own);
if (list.IsOpen()) {
    for (const auto& tab : list.Tabs) {
        if (tab.Name == "Dump" && tab.OnScreen) {
            // cliquer en (tab.CenterX(), tab.CenterY()), converti avec ClientToScreen
        }
        // tab.IsActive: 1 sélectionné, 0 non, -1 l'hôte ne peut pas le déterminer
    }
}
```

- `Status` : `>= 0` le panneau est ouvert (le nombre d'onglets) ; `-1` ce panneau n'est pas ouvert (ou hors jeu) ; `-2` le domaine n'est pas pris en charge (y compris sur un hôte antérieur à desktop 365, où `Supported` est faux).
- `OnScreen` signifie que le rectangle est affiché et que son centre se trouve à l'écran. La liste d'onglets provient de la liste déroulante d'onglets du panneau lorsque l'hôte peut la lire, sinon de la barre de boutons. Un onglet dont l'entrée de liste est masquée (liste repliée) prend le rectangle de son bouton visible dans la barre s'il en a un (un bouton défilé au-delà du bord de la barre n'est pas visible) ; les onglets que personne ne peut voir indiquent `OnScreen == false` avec le rectangle que l'hôte a calculé.
- `Toggle` est le contrôle qui ouvre une liste d'onglets repliée ; `Toggle.OnScreen` n'est vrai que tant que la liste est repliée et que ce contrôle est affiché (desktop 365 à 383 ne l'identifient jamais). `IsActive` vient du contenu de l'onglet affiché et du bouton sélectionné de la barre d'onglets ; quand l'hôte ne peut pas le savoir (ou que les deux divergent), tous les onglets indiquent -1.
- La réserve personnelle et la réserve de guilde se distinguent selon que la grille d'onglet matérialisée est un inventaire du joueur ou non, jamais par l'en-tête localisé.

---

## 7. Lecture des composants

Les entités exposent leurs composants via `entity.Components` — une structure `ComponentAddresses` d'adresses `uintptr_t`. Passez chaque adresse au `ComponentsService::Read*` correspondant pour obtenir un snapshot typé par valeur.

```cpp
for (const auto& e : snap.Entities) {
    if (!e.Components.HasLife()) continue;
    PluginSDK::Life life = ctx()->Components.ReadLife(e.Components.Life);
    if (life.Valid && life.Health.Current > 0) {
        ctx()->Log.Info("alive monster");
    }
}
```

Il existe **21 lecteurs de composants** : `ReadLife`, `ReadRender`, `ReadPositioned`, `ReadTargetable`, `ReadChest`, `ReadShrine`, `ReadStack`, `ReadCharges`, `ReadPlayer`, `ReadAnimated`, `ReadTransitionable`, `ReadTriggerableBlockage`, `ReadMinimapIcon`, `ReadStateMachine`, `ReadBase`, `ReadMods`, `ReadStats`, `ReadBuffs`, `ReadActor`, `ReadNpc`, `ReadDiesAfterTime`.

`ComponentAddresses` lui-même contient 24 slots : les 21 ci-dessus plus trois marqueurs (`Buffs`, `WorldItem`, `AreaTransition`) et `OMP` (interne à l'hôte). `Buffs` est un marqueur de présence — la liste réelle des buffs vient de `EnumerateBuffs`. `WorldItem` / `AreaTransition` sont des marqueurs de type d'entité plutôt que de vrais composants. Tous les slots ont des prédicats `HasX()` correspondants sur `ComponentAddresses`.

Lecteurs de style collection pour les composants avec données de taille variable :

```cpp
auto buffs  = ctx()->Components.EnumerateBuffs(e.Components.Buffs);            // std::vector<Buff>
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);     // std::vector<ActiveSkill>
auto stats  = ctx()->Components.EnumerateStats(e.Components.Stats);            // std::vector<StatEntry>
auto mods   = ctx()->Components.EnumerateItemMods(e.Components.Mods);          // std::vector<Mod>
auto mmods  = ctx()->Components.EnumerateMonsterMods(e.Components.OMP);        // std::vector<MonsterMod>
```

Helpers de commodité (à un coup — ils appellent en interne `Read*` pour vous) :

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

**Détecter les modificateurs d'un monstre dès son apparition** — `EnumerateMonsterMods` lit les mods tirés d'un monstre directement depuis son composant `ObjectMagicProperties` (`Components.OMP`), ce qui permet de l'identifier à l'instant même où il apparaît, *avant* qu'un buff associé (par ex. `abyss_lightless_well_immune_XX`) soit appliqué. Chaque `MonsterMod` expose `Id` / `Name` / `Metadata` (les colonnes de Mods.dat) ainsi que `Hash16` / `Hash32` :

```cpp
bool HasAmanamuMod(const PluginSDK::Entity& e) {
    if (!e.Components.HasOMP()) return false;
    for (const auto& mod : ctx()->Components.EnumerateMonsterMods(e.Components.OMP)) {
        if (mod.Id == "MonsterAbyssLightlessFaction1") return true;   // clé la plus stable
        if (mod.Hash32 == 0xBFDA2A36) return true;
        if (mod.Metadata == "Metadata/Monsters/MonsterMods/LeagueAbyss/LightlessWells") return true;
    }
    return false;
}
```

Un indicateur `Valid` sur chaque structure renvoyée vous permet de gérer « adresse de composant à 0 / lecture échouée » sans exceptions. Si vous avez déjà la structure parent (`Life`, `Mods`, …), accédez directement à ses champs plutôt que d'appeler à nouveau le helper — le helper relit le composant à chaque fois.

**Distinguer les effets au sol** — de nombreux effets au sol partagent le chemin d'entité unique `Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect`, de sorte que le chemin seul ne permet pas de distinguer un Sol Choqué d'un Sol en Feu. `ReadGroundEffect` résout le composant `GroundEffect` de l'entité et sa ligne `groundeffects.datc64`. Passez l'**adresse de l'entité** (le composant `GroundEffect` n'est pas dans `Components`, l'hôte le résout donc pour vous — même convention que `ReadPathfinding`), puis faites correspondre sur `TypeId`, la clé stable et indépendante des mises à jour :

```cpp
for (const auto& e : snap.Entities) {
    if (e.Path != L"Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect") continue;
    PluginSDK::GroundEffect ge = ctx()->Components.ReadGroundEffect(e.Address);
    if (!ge.Valid) continue;
    // ge.TypeId -> "ShockedGround" / "IgnitedGround" / "CausticCloud" / "ChilledGround" / ...
    // ge.Radius -> unités monde ; dessinez un cercle à (e.WorldX, e.WorldY, e.WorldZ) de ce rayon
    if (ge.TypeId == "ShockedGround") {
        // surligner selon votre config (couleur/alpha indexés par ge.TypeId)
    }
}
```

La structure `GroundEffect` :

| Champ | Signification |
|---|---|
| `Valid` | `false` si l'entité n'a pas de composant `GroundEffect` ou si la lecture a échoué |
| `TypeId` | Id `groundeffecttypes` — la clé stable sur laquelle faire correspondre (ex. `ShockedGround`) |
| `Radius` | Rayon de l'effet en unités monde ; `0` quand la variante ne le définit pas |
| `EndEffect` | Comportement de fin : `fadeout` / `close` / `end` |
| `BuffVisual1` | Id `buffvisuals` (ex. `ground_fire_burn_white`) ; vide si non défini |
| `BuffVisual2` | Nom `buffdefinitions` (ex. `ground_tar_gold`) ; vide si non défini |
| `AoFile` | Premier chemin visuel `.ao`/`.aoc` ; vide si aucun |
| `GroundEffectsRowAddr` / `GroundEffectTypesRowAddr` | Pointeurs bruts vers les lignes dat (stables par session) pour des références croisées avancées |

La position mondiale de l'effet provient de l'entité elle-même (`Entity.WorldX/Y/Z`, ou les composants `Render`/`Positioned`), elle n'est donc pas dupliquée dans la structure. `ReadGroundEffect` relit à chaque appel, mettez donc en cache le résultat selon votre intervalle de scan. Il renvoie un `GroundEffect` invalide sur les hôtes construits avant cette API (il se trouve dans la queue append-only du SDK v6 et est vérifié null).

### Champs ActiveSkill

`EnumerateActiveSkills(actorAddr)` renvoie une `ActiveSkill` par compétence accordée ou sertie sur l'`Actor` de l'entité. Au-delà de `Name`, la structure porte l'état de recharge et un descripteur de gemme/socket décodé :

| Champ | Signification |
|---|---|
| `Name` | Nom interne de la compétence |
| `CurrentSize` / `TotalUses` / `UseStage` | Compteurs de stage / d'utilisation (bruts) |
| `CastType` | Id brut de type de lancement |
| `TotalCooldownMs` | Durée totale du temps de recharge, en millisecondes |
| `CanBeUsed` | Indicateur hôte « utilisable maintenant » |
| `MaxUses` | Charges de recharge que possède la compétence (`0` = non liée à un temps de recharge) |
| `TotalActiveCooldowns` | Charges actuellement en recharge. **Utilisations restantes = `MaxUses - TotalActiveCooldowns`** quand `MaxUses > 0`. |
| `GrantedEffectsPerLevelAddr`, `ActiveSkillsDatAddr`, `GrantedEffectStatSetsPerLevelAddr`, `SkillDetailsAddr` | Adresses brutes de lignes DAT — passez-les à `ctx()->Memory.Read*` pour des données de compétence plus poussées. |
| `EquipmentInfoPacked` | Mot brut empaqueté gemme/socket (décodé dans `Equipment`, ci-dessous). |

Le mot empaqueté est décodé pour vous dans `skill.Equipment` :

| Champ `Equipment` | Signification |
|---|---|
| `GemNameHash` | 16 bits de poids fort — hash d'identité de la gemme |
| `InventorySlot` | Emplacement d'équipement (indexé à partir de 1) où se trouve la gemme |
| `LinkIndex` | Index du groupe de liens dans l'item |
| `SocketIndex` | Index du socket dans le groupe de liens |
| `UnknownFlag` / `CanBeOnPlayerItem` | Indicateurs résiduels (disposition des bits dans `PluginSDK.h`) |

```cpp
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);
for (const auto& s : skills) {
    if (s.MaxUses > 0) {
        int remaining = s.MaxUses - s.TotalActiveCooldowns;
        ctx()->Log.Info((s.Name + ": " + std::to_string(remaining) +
                         "/" + std::to_string(s.MaxUses) + " charges").c_str());
    }
    // s.Equipment.LinkIndex / s.Equipment.SocketIndex — où se trouve la gemme
}
```

### Stats évaluées par compétence et DPS (`EnumerateSkillStats`)

`EnumerateSkillStats(skillDetailsAddr)` expose les propres conteneurs de stats évaluées du jeu pour une compétence — y compris la famille DPS affichée par le panneau de compétences en jeu. Passez `ActiveSkill::SkillDetailsAddr` depuis un résultat `EnumerateActiveSkills` de la **même frame** (les adresses de compétence deviennent obsolètes d'une frame à l'autre / lors des changements de zone ; une adresse obsolète renvoie sans risque un vecteur vide, tout comme un hôte construit avant cette API).

Chaque `SkillStatEntry` renvoyé est `{SetIndex, StatId, Value}` :

- **`SetIndex 0` est le set de stats du contexte courant de la compétence** — présent sur chaque compétence, persistant (survit à la fermeture des panneaux), et la source exacte de la ligne DPS du panneau de compétences.
- Les sets suivants sont les sets de stats par partie de la compétence — pour les compétences d'invocation/de commandement, les stats côté sbire s'y trouvent.
- `StatId` est l'**index de ligne Stats.dat + 1** (la clé de stat runtime du moteur ; `0` est la sentinelle « pas de stat » du jeu). Résolvez les noms en dumpant `Stats.dat`.
- `Value` est un `int32` brut ; de nombreuses stats de la famille DPS sont en virgule fixe ×100.

Ids runtime utiles :

| StatId (PoE2 1.0.1) | Stat (ligne Stats.dat + 1) | Échelle |
|---|---|---|
| 690 | `hundred_times_attacks_per_second` | ×100 |
| 691 | `hundred_times_damage_per_second` | ×100 |
| 694 | `hundred_times_casts_per_second` | ×100 |
| 1965 / 1966 | `hundred_times_average_damage_per_hit` / `..._per_skill_use` | ×100 |
| 693 | `base_spell_cast_time_ms` | ms |
| 2063 | `skill_show_average_damage_instead_of_dps` | indicateur |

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

Mises en garde à connaître :

- **La famille DPS est virtuelle.** Le moteur calcule ces stats via des callbacks (`DPS = rate/100 × avg damage`) et ne stocke le résultat que pour les contextes qu'il a affichés. Le set du contexte courant porte la dernière valeur évaluée par le jeu lui-même ; les contextes alternatifs (onglets d'infobulle d'infusion, aperçus d'échange d'arme) sont évalués de manière transitoire au survol et ne sont pas lisibles de façon persistante. Les valeurs peuvent donc accuser un retard de quelques pourcents par rapport à l'infobulle en direct sur les monstres avec des buffs de dégâts dynamiques — la liste de compétences et l'infobulle du jeu lui-même divergent de la même façon.
- **Le DPS du sbire vit sur le sbire.** Les propres sets d'une compétence d'invocation ne décrivent que l'invocation elle-même ; les chiffres « Attaque de base » de l'infobulle proviennent de l'`Actor` de l'entité du sbire — énumérez les entités, trouvez le monstre amical, puis `EnumerateActiveSkills(minion.Components.Actor)` → `EnumerateSkillStats(...)` sur sa compétence d'attaque.
- `EnumerateActiveSkills` renvoie **deux entrées par nom de compétence** (contextes d'évaluation différents, ex. jeux d'armes) — interrogez les deux si vous recherchez une stat spécifique.

### Champs Entity

Chaque `Entity` (y compris `snap.Player` et les membres de `snap.Entities`) porte le même ensemble de champs :

| Groupe | Champs |
|---|---|
| Identité | `Id`, `Address`, `EntityDetailsAddress`, `RenderComponentAddress`, `IsValid` |
| Classification | `EntityType`, `EntitySubtype`, `EntityState`, `Rarity`, `Reaction`, `Zone` (`NearbyZone` : InnerCircle≈60 / OuterCircle≈120 / Far) |
| Position | `GridPositionX`, `GridPositionY`, `TerrainHeight`, `WorldX/Y/Z`, `ModelBoundsZ` |
| Vitaux rapides | `CurrentHP`, `MaxHP`, `CurrentES`, `MaxES` (évite un `ReadLife` si vous n'avez besoin que des totaux) |
| Chaînes | `Path` (`std::wstring`, `Metadata/...`), `PlayerName` (`std::wstring`), `TgtPath` (`std::string`, réservé, toujours vide) |
| État | `IsSleeping`, `IsChestOpened` |
| Composants | `Components` (sous-structure `ComponentAddresses`) |

### Surveillance d'une entité spécifique

Pour suivre une entité à travers les frames (par ex. un coffre que le joueur ouvre) sans analyser la liste complète des entités à chaque frame, demandez-la par son id : `GetWatchedComponents(id)` répond pour toute entité de la liste actuelle de l'hôte, surveillée ou non, et renvoie `std::nullopt` quand l'entité n'y est pas. Rien ne garde une entité lisible après sa sortie de la liste : redemandez-la à chaque frame et ne conservez jamais les adresses. `Watch(id)` n'épingle rien : il marque seulement l'id, et `IsWatched(id)` indique ensuite si l'hôte a vu cette entité active (awake). Cette réponse reste `true` après le départ de l'entité, jusqu'à `Unwatch(id)` ou jusqu'au détachement du jeu, et les marques sont communes à tous les plugins.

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

`FindById(id)` renvoie `std::optional<Entity>` pour les recherches ponctuelles, et `GetPlayer()` renvoie toujours le joueur local.

### Items au sol (conteneurs WorldItem)

Les items jetés au sol apparaissent dans `snap.Entities` comme entités `EntityType::Item` au chemin `Metadata/MiscellaneousObjects/WorldItem`. Ce sont des **entités conteneurs** — elles ne portent pas directement `Mods` / `Base` / `Stack` / `Sockets`. La véritable entité d'item se trouve à une indirection.

Pour obtenir l'entité interne de l'item sous forme de snapshot `Entity` régulier, utilisez `Entities.GetWorldItemInner` :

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

`GetWorldItemInner` ne réussit que sur les véritables conteneurs WorldItem — l'appel avec une adresse d'item d'inventaire renvoie `std::nullopt`. Si vous souhaitez la même forme de données que pour les items d'inventaire (sans parcourir manuellement les composants), la famille `Inventory.ReadItem*` de la section suivante résout les conteneurs WorldItem de manière transparente.

---

## 8. Inventaire

`ctx()->Inventory.Scan(inventoryId)` déclenche un nouveau scan côté hôte. Utilisez `-1` pour scanner tous les inventaires.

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

Chaque `Inventory` expose également une structure `Grid` décrivant où l'inventaire est dessiné à l'écran :

```cpp
if (inv.Grid.Valid) {
    float originX = inv.Grid.GridScreenX;
    float originY = inv.Grid.GridScreenY;
    float cell    = inv.Grid.CellSize;
    // Slot (x, y) screen-space top-left = (originX + x*cell, originY + y*cell)
}
```

Pour récupérer un seul inventaire par id (renvoie la même structure avec `Items` déjà peuplée) :

```cpp
PluginSDK::Inventory backpack = ctx()->Inventory.Get(/*inventoryId=*/1);   // 1 = MainInventory1, le sac à dos 12x5
```

Ou si vous voulez uniquement le vecteur d'items sans la structure enveloppante :

```cpp
std::vector<PluginSDK::InventoryItem> items = ctx()->Inventory.GetItems(1);
```

Identifiants courants : `1` le sac à dos (`MainInventory1`, 12x5), `12` la ceinture de fioles, `13` l'item sur le curseur (`Cursor1`), `10001` la boutique du Rituel ouverte (la fenêtre « Favours », `"RitualShop"`), `10002` l'onglet de réserve de guilde ouvert (ci-dessous), `10003` l'onglet ouvert d'une boutique de PNJ (ci-dessous ; uniquement par identifiant, jamais dans `GetAll()`), `10004` la fenêtre d'items ouverte d'un coffre (ci-dessous ; uniquement par identifiant, jamais dans `GetAll()`), de `10100` à `10163` les onglets de la propre boutique de marchand du joueur (ci-dessous ; uniquement par identifiant, jamais dans `GetAll()`). Les onglets de la réserve personnelle apparaissent comme des identifiants supplémentaires tant que leur panneau est visible. Les listes ne sont rafraîchies qu'après `Scan` : lisez-les une ou deux frames (≥ 60 ms) plus tard, et attendez-vous à ce que les scans des plugins soient ignorés pendant que l'automatisation de craft de l'hôte s'exécute (elle active `ctx()->Game.IsHostAutomationActive()`, §6).

`PluginAbi.h` nomme les identifiants réservés : `PSDK_INVENTORY_ID_RITUAL_SHOP` (`10001`), `PSDK_INVENTORY_ID_GUILD_STASH` (`10002`), `PSDK_INVENTORY_ID_NPC_SHOP` (`10003`), ainsi que `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST` (`10100`) avec `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT` (`64`). Utilisez les noms plutôt que les nombres. Le conteneur d'items `10004` (ci-dessous) n'y a pas encore de nom : utilisez le nombre.

### Réserve de guilde — l'identifiant réservé `10002`

L'**onglet de réserve de guilde** actuellement ouvert est publié comme son propre inventaire synthétisé sous l'identifiant réservé `PSDK_INVENTORY_ID_GUILD_STASH` (`10002`), dont `GetName()` renvoie `"GuildStash1"`. L'onglet de guilde n'existe pas dans la liste d'inventaires du joueur tenue par le jeu lui-même : c'est donc le seul moyen de l'atteindre — et le moyen de distinguer le stockage de guilde des onglets de réserve personnels du joueur avant de déposer ou de retirer :

```cpp
for (const auto& inv : ctx()->Inventory.GetAll()) {
    if (PluginSDK::IsGuildStashInventory(inv)) {
        // The OPEN guild tab: full grid + items, same layout as any other inventory.
    }
}
```

Détails du contrat :

- **Un seul identifiant couvre toute la réserve de guilde.** Le jeu ne matérialise que l'onglet de guilde *sélectionné* : changer d'onglet republie donc l'identifiant `10002` avec la grille et les items du nouvel onglet, et fermer le panneau le retire entièrement de `GetAll()`/`Get()`.
- La géométrie de la grille, les rectangles d'écran par item (y compris pour les onglets spéciaux de guilde comme Currency/Waystone) et tous les helpers par item fonctionnent exactement comme pour les onglets personnels.
- Il s'agit d'un contrat au niveau des données (aucun changement d'ABI, le SDK reste en v6) : sur les hôtes antérieurs à la publication de la réserve de guilde, l'identifiant n'apparaît tout simplement jamais. Préférez `PluginSDK::IsGuildStashInventoryId(id)` ou le préfixe de nom `"GuildStash"` à un numéro codé en dur.

### Boutique de PNJ — l'identifiant réservé `10003` (desktop 392+)

L'onglet ouvert d'une boutique de PNJ, la fenêtre **« Buy or Sell »** du jeu (un marchand de ville, un marchand de jeux de hasard, la boutique de marchand d'un joueur), est publié comme son propre inventaire synthétisé sous l'identifiant réservé `10003`, dont `GetName()` renvoie `"NpcShop"`. La marchandise de la boutique ne figure pas dans la liste d'inventaires du joueur tenue par le jeu ; c'est donc le moyen de la lire sans survoler le moindre item : chaque item arrive avec son `Address` et son rectangle à l'écran.

```cpp
constexpr int kNpcShopInventoryId = PSDK_INVENTORY_ID_NPC_SHOP;   // 10003

// Redemandez toutes les quelques centaines de ms tant que vous avez besoin de la boutique, pas à chaque frame :
// chaque scan parcourt l'interface du jeu, et sur les hôtes antérieurs à desktop 426 une requête remplace celle en attente d'un autre plugin.
if (now - lastShopScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kNpcShopInventoryId);   // asynchrone : la lecture arrive une ou deux frames plus tard
    lastShopScan = now;
}
PluginSDK::InventorySnapshot shop = ctx()->Inventory.ReadSnapshot(kNpcShopInventoryId);
if (shop.Ready && shop.Value.Grid.Valid) {
    for (const auto& item : shop.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH : le rectangle de l'item à l'écran
        // item.SlotX / SlotY / Width / Height : ses cases dans la grille de l'onglet
        // ctx()->Inventory.ReadItemMods(item.Address) : ses mods (à mettre en cache, voir ci-dessous)
    }
}
```

Détails du contrat :

- **Uniquement par identifiant, à la demande.** `Get(10003)`, `GetItems(10003)` et `ReadSnapshot(10003)` y répondent ; `GetAll()` ne le liste jamais (les plugins qui parcourent `GetAll()` prennent toute grille qui n'est pas un inventaire du joueur pour une réserve ouverte, et un Ctrl+clic sur la marchandise d'un marchand l'achète). L'hôte lit la boutique lors de votre `Scan(10003)`, lors de chaque scan complet pendant les 5 secondes qui suivent le dernier (qu'il vienne de l'hôte lui-même ou d'autres plugins) et, pendant ce temps, également lors des scans d'autres inventaires tant que `10003` est déjà publié ; une fois que personne ne l'a demandé depuis 5 secondes, le prochain scan complet le retire. Continuez donc à appeler `Scan(10003)` (toutes les 250–1000 ms) tant que vous dessinez.
- **Uniquement l'onglet ouvert.** Le jeu garde chaque onglet de la fenêtre en mémoire, et l'hôte publie celui qui est à l'écran. Changer d'onglet republie `10003` avec les items du nouvel onglet.
- **Fermeture de la fenêtre.** Seul un scan change la lecture. Après la fermeture de la fenêtre, `Scan(10003)` ou un `Scan(-1)` complet retire `10003` ; un scan d'un autre inventaire conserve la dernière lecture pour `Get` / `GetItems` avec `Grid.Valid == false`, chaque `ScreenValid == false` et le propre `Address` de l'inventaire à 0, et `ReadSnapshot(10003)` n'est alors pas `Ready`. Tant qu'aucun scan ne s'exécute, la dernière lecture reste exactement telle qu'elle était, toujours `Grid.Valid` : c'est pourquoi vous continuez à scanner tant que vous dessinez. Tant que la fenêtre est ouverte mais n'affiche aucune grille d'onglet (une transaction à l'écran, un changement d'onglet saisi à mi-chemin), la dernière lecture est conservée de la même façon, hors écran.
- **Chaque item a son rectangle.** La grille de la boutique est uniforme, et l'hôte fait le calcul de grille pour vous : `ScreenValid` vaut `true` sur chaque item d'une lecture dont le `Grid.Valid` vaut `true` (pour les autres grilles uniformes, il reste à `false` et vous utilisez `Grid`, ci-dessus).
- **Mods.** `item.Address` fonctionne avec chaque appel `ReadItem*` et avec `ReadItemMods`. La marchandise ordinaire d'un marchand porte ses mods ; celle d'un marchand de jeux de hasard n'en porte aucun (le jeu ne les connaît pas avant l'achat), donc `ReadItemMods` y renvoie des listes vides. Lisez les mods d'un item une seule fois plutôt qu'à chaque frame, et conservez-les par `item.Address` avec `item.Path`, `SlotX` et `SlotY` ; oubliez-les quand `10003` disparaît ou que la zone change, car le jeu réutilise les adresses d'items après un réassort.
- Il s'agit d'un contrat au niveau des données (aucun changement d'ABI, le SDK reste en v6). Un hôte plus ancien ne publie jamais l'identifiant, et son `GetName(10003)` renvoie `"Inventory_10003"`, ce qui indique à un plugin sur quel hôte il s'exécute.

### Conteneur d'items — l'identifiant réservé `10004` (desktop 415+)

La fenêtre d'items ouverte d'un coffre (le `GenericItemContainer` du jeu ; par exemple le coffre de récompense **« War Spoils »**, qui indique **« Take 1 item »**) est publiée comme son propre inventaire synthétisé sous l'identifiant réservé `10004`, dont `GetName()` renvoie `"ItemContainer"`. Les items du coffre ne figurent pas dans la liste d'inventaires du joueur tenue par le jeu ; c'est donc le moyen de les lire sans survoler le moindre item : chaque item arrive avec son `Address` et son rectangle à l'écran.

```cpp
constexpr int kItemContainerInventoryId = 10004;   // pas encore de nom PSDK_INVENTORY_ID_*

// Demandez toutes les quelques centaines de ms tant que vous dessinez, pas à chaque frame ; un Scan(-1) complet que vous lancez de toute façon le lit aussi.
if (now - lastChestScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kItemContainerInventoryId);   // asynchrone : la lecture arrive une ou deux frames plus tard
    lastChestScan = now;
}
PluginSDK::InventorySnapshot chest = ctx()->Inventory.ReadSnapshot(kItemContainerInventoryId);
if (chest.Ready && chest.Value.Grid.Valid) {
    for (const auto& item : chest.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH : le rectangle de l'item à l'écran
    }
}
```

Détails du contrat :

- **Uniquement par identifiant.** `Get(10004)`, `GetItems(10004)` et `ReadSnapshot(10004)` y répondent ; `GetAll()` ne le liste jamais (les plugins qui parcourent `GetAll()` prennent toute grille qui n'est pas un inventaire du joueur pour une réserve ouverte, et un Ctrl+clic dans la fenêtre du coffre prend l'item). L'hôte lit la fenêtre lors de votre `Scan(10004)` et, contrairement à la boutique de PNJ, lors de chaque scan complet tant que la fenêtre est ouverte, quel que soit celui qui a demandé ce scan (l'hôte lui-même ou n'importe quel plugin) ; tant que `10004` est publié, les scans d'autres inventaires le relisent aussi. Si vous ne lancez pas vous-même de scans complets, continuez à appeler `Scan(10004)` (toutes les 250–1000 ms) tant que vous dessinez.
- **Fermeture de la fenêtre.** Seul un scan change la lecture. Après la fermeture de la fenêtre, `Scan(10004)` ou un `Scan(-1)` complet retire `10004` ; un scan d'un autre inventaire conserve la dernière lecture pour `Get` / `GetItems` avec `Grid.Valid == false`, chaque `ScreenValid == false` et le propre `Address` de l'inventaire à 0, et `ReadSnapshot(10004)` n'est alors pas `Ready`. Tant qu'aucun scan ne s'exécute, la dernière lecture reste exactement telle qu'elle était, toujours `Grid.Valid`.
- **Chaque item a son rectangle.** La grille du coffre est uniforme (12x12 pour War Spoils), donc `ScreenValid` vaut `true` sur chaque item d'une lecture dont le `Grid.Valid` vaut `true`.
- **Mods.** `item.Address` fonctionne avec chaque appel `ReadItem*` et avec `ReadItemMods`. Oubliez ce que vous conservez par `item.Address` quand `10004` disparaît ou que la zone change : le jeu réutilise les adresses d'items.
- Il s'agit d'un contrat au niveau des données (aucun changement d'ABI, le SDK reste en v6). Un hôte plus ancien ne publie jamais l'identifiant, et son `GetName(10004)` renvoie `"Inventory_10004"`, ce qui indique à un plugin sur quel hôte il s'exécute.

### Onglets de marchand — les identifiants réservés `10100+` (desktop 395+)

Les onglets de la propre boutique de marchand du joueur, la fenêtre **« Manage Shop »** d'Ange, le marchand du repaire du joueur, sont publiés comme inventaires synthétisés sous les identifiants réservés `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k` (`10100 + k`, k de 0 à `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT - 1` = 63), et `GetName()` renvoie `"MerchantTab"` pour chacun. Un onglet chargé reste lisible après la fermeture de la fenêtre : un plugin peut donc afficher les annonces du joueur, avec leurs prix et leurs verrous (`ReadItemListing`, ci-dessous), sans survoler le moindre item.

```cpp
// Demandez toutes les 250-1000 ms tant que vous affichez les onglets, pas à chaque frame.
if (now - lastMerchantScan >= std::chrono::milliseconds(500)) {
    ctx()->Inventory.ScanMerchantTabs();   // asynchrone : les lectures arrivent une ou deux frames plus tard
    lastMerchantScan = now;
}
for (int k = 0; k < PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT; ++k) {
    const int id = PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k;   // k n'est pas le numéro de l'onglet à l'écran
    PluginSDK::InventorySnapshot tab = ctx()->Inventory.ReadSnapshot(id);
    if (!tab.Ready) continue;                      // pas chargé, ou pas demandé dans les 5 dernières s
    if (tab.ScanStamp == lastStamp[k]) continue;   // rien de nouveau depuis votre dernière lecture de cet onglet
    lastStamp[k] = tab.ScanStamp;
    for (const auto& item : tab.Value.Items) {
        // Lisez maintenant, avec l'adresse de ce scan : le jeu remplace l'entité d'un item
        // en vente chaque fois que son annonce change.
        PluginSDK::ItemListing listing = ctx()->Inventory.ReadItemListing(item.Address);
        // Gardez le résultat par (id, item.SlotX, item.SlotY, item.Path), jamais par item.Address.
        // item.ScreenValid : item.ScreenX / ScreenY / ScreenW / ScreenH tant que cet onglet est à l'écran
    }
}
```

Détails du contrat :

- **Uniquement par identifiant, à la demande.** `Scan(id)`, `Get`, `GetItems` et `ReadSnapshot` acceptent les identifiants de marchand ; `GetAll()` ne les liste jamais. Un Ctrl+clic sur un item en vente le retire de la boutique : ne traitez donc jamais un onglet de marchand comme une réserve. `PluginSDK::IsMerchantTabInventoryId(id)` reconnaît la plage.
- **Uniquement dans votre propre repaire, uniquement les onglets que le joueur a affichés.** Le jeu charge les items d'un onglet quand le joueur affiche cet onglet pour la première fois dans la fenêtre Manage Shop après être entré dans le repaire ; jusque-là, l'onglet est absent, pas vide. Demandez au joueur d'ouvrir Manage Shop et de cliquer une fois sur chaque onglet. Quitter le repaire fait disparaître tous les onglets, et au retour chacun doit être affiché de nouveau. Un onglet chargé reste lisible fenêtre fermée.
- **Le nombre k n'est pas le numéro de l'onglet à l'écran**, et les identifiants ne disent rien de l'ordre des onglets à l'écran. Parcourez toute la plage, comme ci-dessus.
- **Continuez à demander.** Un onglet n'est publié que tant qu'un plugin a demandé les onglets de marchand dans les 5 dernières secondes, et chaque publication relit l'onglet : le jeu peut remplacer l'entité d'un item en vente même fenêtre fermée. Une lecture de plus de 5 secondes est absente pour `Get`, `GetItems` et `ReadSnapshot`, même quand plus aucun scan ne s'exécute. Continuez donc à demander toutes les 250–1000 ms tant que vous les affichez.
- **Plusieurs onglets : `ScanMerchantTabs()`.** `ScanMerchantTabs()` est le seul moyen de garder plusieurs onglets publiés : il demande le premier identifiant, ce qui indique à l'hôte qu'un plugin veut les onglets de marchand, puis un scan complet, qui lit chaque onglet chargé. Un `Scan(id)` d'un seul identifiant de marchand ne lit que cet onglet, et les autres onglets disparaissent dans les 5 secondes ; ne l'utilisez que dans un plugin qui affiche un seul onglet qu'il a déjà vu `Ready`. Deux requêtes `Scan(id)` dans la même frame se remplacent l'une l'autre (les hôtes antérieurs à desktop 426 gardent une seule requête en attente), donc `Scan(10100); Scan(10101);` ne lit que `10101`. Ne sondez pas les 64 identifiants avec `Scan(id)`, un par frame, pour trouver les onglets chargés : chaque scan parcourt tout l'arbre d'interface du jeu.
- **Les adresses des items changent.** Le jeu remplace l'entité d'un item en vente chaque fois qu'il met l'annonce à jour (l'item mis en vente, son court délai de modification écoulé, son verrou levé). Rangez ce que vous gardez par identifiant d'onglet + `SlotX` / `SlotY` + `Path`, jamais par `Address`, et ne passez à `ReadItemListing`, `ReadItemGrantedSkills` et aux autres appels `ReadItem*` qu'une `Address` issue d'un scan de la dernière seconde.
- **Rectangles uniquement à l'écran.** `Grid.Valid` et, sur chaque item, `ScreenValid` avec `ScreenX` / `ScreenY` / `ScreenW` / `ScreenH` ne sont renseignés que tant que la grille de cet onglet est à l'écran. Les cases de cette grille ne sont pas forcément carrées : utilisez le rectangle propre de l'item, pas `Grid.CellSize`.
- Il s'agit d'un contrat au niveau des données pour les identifiants (aucun changement d'ABI, le SDK reste en v6). Un hôte plus ancien ne les publie jamais, et son `GetName(10100)` renvoie `"Inventory_10100"`. Les hôtes antérieurs à ces identifiants listaient les onglets chargés dans `GetAll()` sous des identifiants négatifs : ne vous y fiez pas.

### Lire une annonce (`ReadItemListing`) (desktop 395+)

`ReadItemListing(item)` lit dans le jeu l'annonce d'un item : la note qu'il porte, le prix de cette note et l'état de verrouillage de l'item. Chaque appel relit le jeu (rien n'est mis en cache), depuis n'importe quel thread. `item` est l'`Address` d'un item d'inventaire issue d'un scan de la dernière seconde, ou un WorldItem au sol.

```cpp
PluginSDK::ItemListing l = ctx()->Inventory.ReadItemListing(item.Address);
if (!l.Supported) {
    // Un hôte plus ancien : l'appel n'y existe pas.
} else if (l.Status == 1) {
    if (l.HasPrice) {
        // "~b/o 75 divine" : l.PriceKind == PSDK_LISTING_PRICE_BO, l.Amount == 75.0, l.Currency == "divine"
    }
    if (l.Locked) {
        // Le jeu affiche le cadenas. l.LockUntilUnix estime quand il disparaît.
    }
} else if (l.Status == -2) {
    // L'hôte ne peut pas lire la mémoire du jeu maintenant : redemandez plus tard.
}
```

| Champ de `ItemListing` | Signification |
|---|---|
| `Supported` | `false` sur un hôte plus ancien que cet appel (`HasItemListing()` l'indique d'avance) |
| `Status` | `1` lu (un item sans note aussi) ; `-1` illisible (plus d'item à cette adresse, ou une valeur à laquelle l'hôte ne se fie pas) ; `-2` l'hôte ne peut pas lire la mémoire du jeu maintenant (pas de jeu, ou pas encore de données de jeu pour cette version du jeu) : redemandez plus tard. Les autres champs ne sont remplis qu'avec `1` |
| `HasNote` / `Note` | L'item porte une note ; `Note` est la note entière, en UTF-8 |
| `PriceKind` | Le premier mot de la note, comparé sans tenir compte de la casse : `PSDK_LISTING_PRICE_BO` (`~b/o`), `PSDK_LISTING_PRICE_PRICE` (`~price`), `PSDK_LISTING_PRICE_ABO` (`~a/b/o`), `PSDK_LISTING_PRICE_EABO` (`=a/b/o`), `PSDK_LISTING_PRICE_SKIP` (`~skip`, jamais un prix), `PSDK_LISTING_PRICE_NONE` (pas de note, ou un autre mot) |
| `HasPrice` / `Amount` / `Currency` | La note contient un prix : `Amount` est supérieur à 0 et pas toujours entier (`5.5`, `1/2` = 0.5) ; `Currency` est le code de monnaie tel que la note l'écrit (ci-dessous) |
| `Locked` / `LockUntilUnix` | Le jeu affiche le cadenas sur l'item ; `LockUntilUnix` est la fin du verrou, en secondes unix (0 = aucun), une estimation (ci-dessous) |
| `EditGrace` | Le jeu marque l'annonce comme étant dans son court délai de modification après un changement de prix, avant que le verrou ne commence |
| `Secured` | Le jeu marque l'annonce comme réservée par un acheteur |
| `CannotRemove` | Le jeu marque l'annonce comme une annonce que le vendeur ne peut pas retirer maintenant |

- **La fin du verrou est une estimation.** `Locked` reflète le cadenas du jeu. Le serveur du jeu lève le verrou par une mise à jour, parfois avant `LockUntilUnix` ; `Locked` avec une fin déjà passée signifie que cette mise à jour n'est pas encore arrivée. Relisez l'annonce après le scan suivant plutôt que de décompter à la seconde.
- **`EditGrace`, `Secured` et `CannotRemove`** reflètent des marques que le jeu garde sur l'annonce. Affichez-les comme des indications du jeu : c'est le jeu qui décide s'il laisse le joueur changer le prix d'un item ou le retirer.
- **Codes de monnaie.** `Currency` est le code tel que la note l'écrit, par exemple `"divine"` : comparez des chaînes, il n'existe pas d'identifiant numérique de monnaie. Une note tapée à la main peut contenir n'importe quel mot de 1 à 31 caractères ASCII : traitez donc un code que vous ne connaissez pas comme inconnu. Les codes de la liste de prix du jeu au moment de la rédaction, dans son ordre :

| Code | Monnaie |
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

- **L'appel brut.** `HostAbi::read_item_listing(item, &abi, note, note_size)` : réglez d'abord `abi.size_bytes = sizeof(ItemListingAbi)` ; l'hôte remplit au plus ce nombre d'octets, réécrit dans `size_bytes` le nombre qu'il a rempli et laisse intacts les octets suivants. La note arrive terminée par NUL et coupée sur une limite de caractère pour tenir ; un `note` NULL ou un `note_size` de 0 ne demande que `abi.note_bytes`, la longueur complète de la note. L'appel renvoie `Status` comme ci-dessus, et `0` quand `abi` est NULL ou que son `size_bytes` ne couvre pas `flags`. `ReadItemListing` fait tout cela pour vous et redemande quand une note ne tient pas dans 1 Kio.

### Compétences qu'un item confère (`ReadItemGrantedSkills`) (desktop 395+)

Certains items confèrent une compétence : une amulette qui a tiré l'une de plusieurs compétences, un bâton, un sceptre. `ReadItemMods` montre le mod qui est derrière, pas la compétence. `ReadItemGrantedSkills(item)` liste les compétences elles-mêmes, chacune avec le niveau de sa gemme, pour n'importe quel item : équipé, dans le sac à dos ou un onglet de réserve, dans un onglet de marchand ou au sol (un WorldItem).

```cpp
PluginSDK::GrantedSkillList g = ctx()->Inventory.ReadItemGrantedSkills(item.Address);
if (g.Supported && g.Status > 0) {
    for (const PluginSDK::GrantedSkill& s : g.Skills) {
        // s.Name :  le nom de la gemme dans la langue du jeu, UTF-8 (en général celui de la compétence)
        // s.Path :  son chemin de métadonnées, "Metadata/Items/Gems/SkillGem..." (à comparer sans la casse)
        // s.Level : 1-40, ou -1 quand il est illisible
    }
}
```

- `Status` : le nombre de compétences (`Skills` les contient, dans l'ordre de l'item) ; `0` l'item n'en confère aucune (une ceinture, la plupart des items) ; `-1` illisible ; `-2` l'hôte ne peut pas lire la mémoire du jeu maintenant : redemandez plus tard. `Supported` vaut `false` sur un hôte plus ancien que cet appel (`HasGrantedSkills()` l'indique d'avance).
- `Name` est le nom de la gemme, en général celui de la compétence ; il peut être plus court que le nom propre de la compétence (par exemple « Skeletal Warrior » d'un sceptre pour la compétence « Skeletal Warrior Minion »). Il arrive dans la langue du jeu (voir « Texte d'item localisé » ci-dessous) ; pour une clé qui ne change pas avec la langue, utilisez `Path`, comparé sans tenir compte de la casse (le jeu écrit certains chemins avec un `items` en minuscules).
- `Level` vaut -1 quand l'hôte ne peut pas le lire ; le reste de l'entrée reste valable.
- `GemEntity`, l'entité de la gemme, change chaque fois que le jeu renvoie l'item, comme `item.Address` : ne la gardez pas.
- Chaque appel relit le jeu : lisez les compétences d'un item une fois (pour un onglet de marchand, une fois par nouveau scan), pas à chaque frame.
- **L'appel brut.** `HostAbi::enumerate_item_granted_skills(item, cb, userdata)` visite un `GrantedSkillAbi` par compétence (ses chaînes ne sont valides que pendant le callback ; `cb` renvoie 0 pour s'arrêter ; un `cb` NULL ne fait que compter) et renvoie le nombre de visites, ou -1 / -2 comme ci-dessus.

### La fenêtre « The Well of Souls » (`ReadUnveilOptions`) (desktop 396+)

The Well of Souls est la fenêtre où le modificateur non révélé d'un item est révélé : le joueur place l'item dans l'emplacement du puits et appuie sur Reveal, le jeu propose trois modificateurs, puis le joueur clique sur l'un d'eux et appuie sur Confirm. Le texte à l'écran n'indique aucun tier. `ReadUnveilOptions()` liste les offres à l'écran, chacune avec sa ligne de Mods.dat, ses valeurs tirées et son tier pour l'item de l'emplacement, numéroté comme le numérote l'infobulle avancée du jeu. Chaque appel relit le jeu (rien n'est mis en cache), depuis n'importe quel thread.

```cpp
// Tant que la fenêtre est ouverte : quelques fois par seconde, pas à chaque frame.
if (now - lastWellRead >= std::chrono::milliseconds(250)) {
    lastWellRead = now;
    PluginSDK::UnveilOptionList offers = ctx()->Inventory.ReadUnveilOptions();
    if (offers.Supported && offers.Status > 0) {
        for (const PluginSDK::UnveilOption& o : offers.Options) {
            // o.Index : le numéro d'option du jeu (0, 1, 2 dans l'ordre d'affichage) ; o.Selected : celle cliquée
            // o.Id / o.Hash32 / o.Level / o.GenerationType (1 préfixe, 2 suffixe) : sa ligne de Mods.dat
            // o.Tier sur o.TierCount : 1 = le meilleur pour la classe de l'item de l'emplacement ; 0 = pas de tier
            // o.ItemEntity : l'item de l'emplacement
            std::string line = std::to_string(o.Index) + " " + o.Id + " T" + std::to_string(o.Tier);
            for (int32_t v : o.Values) line += " " + std::to_string(v);   // les valeurs tirées brutes
            ctx()->Log.Info(line.c_str());   // "0 LocalAddedLightningDamageTwoHand6 T5 3 97" sur une arbalète
        }
    }
}
```

Détails du contrat :

- **Seulement les offres à l'écran.** `Status` : le nombre d'offres (`Options` les contient dans l'ordre des options du jeu) ; `0` aucune à l'écran (la fenêtre est fermée, ouverte mais pas encore révélée, ou introuvable) ; `-1` illisible (une valeur à laquelle l'hôte ne se fie pas ; jamais une liste partielle) ; `-2` l'hôte ne peut pas lire la mémoire du jeu maintenant (pas de jeu, ou pas encore de données de jeu pour cette version du jeu) : redemandez plus tard. Un `-1` peut être momentané (une lecture qui croise Reveal, un nouveau tirage ou un clic) : gardez la dernière bonne liste et redemandez à l'interrogation suivante. `Supported` vaut `false` sur un hôte plus ancien que cet appel (`HasUnveilOptions()` l'indique d'avance). Le jeu garde les dernières offres en mémoire après la fermeture de la fenêtre et avant le Reveal suivant ; l'appel ne les rapporte jamais.
- **Interrogez tant que la fenêtre est ouverte**, quelques fois par seconde au plus (toutes les 250–500 ms), pas à chaque frame. Pendant l'animation de révélation, les offres apparaissent une à une : leur nombre peut donc passer de 1 à 3 en quelques appels. Chaque appel cherche dans l'UI du jeu depuis sa racine, comme `FindElements` depuis la racine : n'interrogez donc que là où le puits peut être ouvert et, de préférence, pas depuis `DrawUI` à chaque frame.
- **Identifiez une offre par `Index`** (et `Hash32`), jamais par une adresse : le jeu crée de nouveaux éléments d'offre à chaque Reveal, et le même item se voit proposer de nouveau les mêmes modificateurs. `Selected` vaut `true` sur l'offre sur laquelle le joueur a cliqué (Confirm pas encore appuyé) ; au plus une offre est sélectionnée.
- **Le modificateur.** `Id`, `Hash32` et `Level` sont l'`Id` (ASCII), le `HASH32` et le `Level` de sa ligne de Mods.dat : comparez par `Hash32` ou `Id`, jamais par le texte à l'écran. `GenerationType` vaut 1 pour un préfixe, 2 pour un suffixe ou 3 (GenerationType 3 de Mods.dat) ; un modificateur de tout autre type fait renvoyer `-1` à tout l'appel. `AffixName` est le nom d'affixe dans la langue du jeu, en UTF-8 (voir « Texte d'item localisé » ci-dessous).
- **`Tier`** est le nombre que l'infobulle avancée d'item du jeu (Alt) affiche pour ce modificateur sur cet item, 1 = le meilleur, tiré du catalogue de mods par classe de POEFixer pour la classe de l'item de l'emplacement ; `TierCount` est le nombre de tiers du modificateur dans cette classe. `0` (avec `TierCount` à 0) signifie pas de tier : un modificateur sans tiers (les modificateurs de liche d'Amanamu, d'Ulaman et de Kurgal ont une seule ligne par stat), un modificateur que le catalogue ne liste pas pour cette classe, ou aucun item lu dans l'emplacement. Après un patch du jeu, le tier est aussi à jour que le catalogue de mods de l'hôte.
- **`Values`** sont les valeurs de stat brutes tirées du modificateur, dans l'ordre de ses stats (8 au plus), comme `ReadItemMods` donne les mods d'un item : « Adds 3 to 97 Lightning Damage » donne `{3, 97}` ; quelques stats sont mises à l'échelle à l'écran, par exemple +1,56 % de chances de coup critique vaut `156`.
- **L'item de l'emplacement.** `ItemEntity` (le même sur chaque offre) est l'item dans l'emplacement du puits, ou 0 quand l'hôte n'a pas pu le lire (chaque `Tier` vaut alors 0). Passez-le à `ReadItemMods`, `ReadItemPath` ou à tout autre appel `ReadItem*` ; le jeu renvoie l'item tant que la fenêtre est ouverte : prenez-le donc dans le dernier appel et ne le gardez pas. L'emplacement est aussi un inventaire, celui nommé `Unveiling1` : trouvez son identifiant dans `GetAll()` par `GetName(inv.InventoryId)` (34 dans le jeu actuel ; les identifiants d'inventaire du jeu peuvent changer avec un patch, cherchez-le donc par son nom), puis `Scan(id)` et, une ou deux frames plus tard, `GetItems(id)` / `ReadSnapshot(id)` (continuez d'appeler `Scan(id)` tant que vous le lisez). Cela fonctionne aussi avant Reveal et après la fermeture de la fenêtre : l'item reste dans l'emplacement. Le modificateur non révélé de l'item se lit via `ReadItemMods` comme la ligne de Mods.dat `VeiledPrefix` ou `VeiledSuffix`.
- **L'appel brut.** `HostAbi::enumerate_unveil_options(cb, userdata)` visite un `UnveilOptionAbi` par offre, dans l'ordre des options du jeu (ses chaînes ne sont valides que pendant le callback ; `cb` renvoie 0 pour s'arrêter ; un `cb` NULL ne fait que compter), et renvoie le nombre de visites, ou 0 / -1 / -2 comme ci-dessus. Contrairement aux autres structs de visiteur, `UnveilOptionAbi` peut grandir à sa fin : son premier champ, `size_bytes`, est la taille de la struct de l'hôte, et un champ n'est présent que s'il tient entièrement dans `size_bytes`. `ReadUnveilOptions` s'en charge pour vous : sur un hôte plus ancien, les champs au-delà de sa struct gardent leurs valeurs par défaut.

### Mods d'items : deux API, deux portées

`ComponentsService::ReadMods(addr)` ne renvoie que les indicateurs de résumé (`IsCorrupted`, `IsRelic`, `IsSplit`, `IsMirrored`, `IsSynthesised`, `IsIdentified`, `Rarity`, `ItemLevel`, `RequiredLevel`, `CraftedModCount`). Il ne porte **pas** les listes de mods par type.

Pour l'image complète (résumé + listes de mods), utilisez `InventoryService::ReadItemMods(entityAddr)` :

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

Autres lectures directes par entité (moins coûteuses que de rescanner lorsque vous détenez déjà l'adresse d'un item) :

```cpp
int          rarity = ctx()->Inventory.ReadItemRarity(item.Address);
int          stack  = ctx()->Inventory.ReadItemStackCount(item.Address);
std::string  base   = ctx()->Inventory.ReadItemBaseTypeName(item.Address);
std::string  uniq   = ctx()->Inventory.ReadItemUniqueName(item.Address);
std::string  path   = ctx()->Inventory.ReadItemPath(item.Address);
```

**Items au sol via l'API d'inventaire.** Les cinq lectures `Inventory.ReadItem*` ci-dessus (et `ReadItemMods`) acceptent À LA FOIS les adresses d'items d'inventaire ET les adresses de conteneurs WorldItem. Les adresses de conteneurs sont automatiquement résolues vers l'item interne avant la lecture, de sorte que le même chemin de code de plugin fonctionne pour les items dans les sacs et les items au sol :

```cpp
// `addr` peut être soit une adresse d'item d'inventaire, soit un conteneur WorldItem.
PluginSDK::ItemMods im = ctx()->Inventory.ReadItemMods(addr);
int          rarity   = ctx()->Inventory.ReadItemRarity(addr);
std::string  baseName = ctx()->Inventory.ReadItemBaseTypeName(addr);
```

Si vous avez besoin directement des adresses de composants de l'item interne (par exemple, pour appeler `ctx()->Components.ReadStack(...)` ou parcourir les sockets), utilisez plutôt `Entities.GetWorldItemInner` de la section 7.

**Texte de mod en style in-game + statistiques de base / agrégées (v6, 2026-06-24).** Formatez n'importe quelle clé de statistique en le même texte que l'infobulle in-game affiche, et lisez les valeurs défensives de base d'un item ainsi que les propriétés agrégées de map/waystone :

```cpp
// Afficher un mod comme le jeu le fait ("19% increased Monster Damage").
for (const auto& m : im.ExplicitMods) {
    std::string text = ctx()->Inventory.FormatStat(m.StatKey, m.Value0, m.Value1);
    if (!text.empty()) { /* draw `text` */ }
}

// Valeurs défensives de base de l'item. EnergyShield est la valeur en jeu (calculée) ;
// Ward/Armour/Evasion sont les valeurs de base de l'item. Valid == false quand l'item
// n'a pas de composant Armour (monnaie, gemmes, bijoux, waystones, ...).
PluginSDK::ItemBaseStats bs = ctx()->Inventory.ReadItemBaseStats(item.Address);
if (bs.Valid) { /* bs.EnergyShield, bs.Ward, bs.Armour, bs.Evasion */ }

// Statistiques agrégées indexées par id de stat — par ex. Item Rarity d'un waystone (8103),
// Pack Size (8104), Monster Rarity (8105), Monster Effectiveness (8106),
// Waystone Drop Chance (8107).
for (const auto& [statId, value] : ctx()->Inventory.ReadItemAggregatedStats(item.Address)) {
    // associez statId -> libellé vous-même ; les valeurs sont des pourcentages signés
}
```

`FormatStat` utilise l'ensemble de descriptions de stats `.csd` de l'hôte (téléchargé à la première utilisation), et renvoie donc une chaîne vide tant que ces données ne sont pas prêtes — retombez sur les champs bruts de `Mod`. `ReadItemBaseStats` / `ReadItemAggregatedStats` acceptent tous les deux des adresses d'items d'inventaire OU des adresses de conteneurs WorldItem. Passez les valeurs telles que `Mod` les donne : le texte affiche chaque nombre dans l'unité affichée par le jeu (1746 de `base_life_regeneration_rate_per_minute` donne `29.1 Life Regeneration per second`).

**Texte d'item localisé (hôte 347+).** Les noms de types de base et de mods arrivent dans la langue du client du jeu, en UTF-8 : `InventoryItem.BaseTypeName`, `ReadItemBaseTypeName`, `Mod.AffixName`, `Base.BaseTypeName`, `Flask.BaseType`, `Charm.BaseType` et `MonsterMod.Name` ; `Player.Name` est aussi en UTF-8. Sur un client coréen, une Seal Relic s'affiche `인장 유물`, et non `Seal Relic`. Les hôtes antérieurs à 347 transformaient chaque caractère non ASCII en `?` (`?? ??`). `InventoryItem.UniqueName` et `ReadItemUniqueName` sont en anglais dans toutes les langues du jeu : le nom propre d'un unique (un unique non identifié est nommé d'après son illustration) ou le nom aléatoire d'un rare identifié ; un nom à cet endroit ne prouve donc pas que l'item est unique. `Flask.Name` et `Charm.Name` contiennent ce nom quand l'item en a un, sinon le type de base localisé. `Path`, `Mod.Name`, `Mod.StatKey` et `Mod.Id` restent des identifiants ASCII. Comparez ces chaînes octet par octet ou sans tenir compte de la casse pour l'ASCII seulement : `std::tolower` sur un `char` simple ne gère pas l'UTF-8. `Ui.FindPanelByStringId` compare lui aussi un id UTF-8, sous la même forme que celle que renvoient `Ui.GetText` / `Ui.GetStringId`.

`FormatStat` renvoie toujours de l'anglais. `FormatStatLocalized` renvoie le même texte dans la langue du jeu de votre choix, pour qu'un plugin puisse retrouver ce que le joueur voit en jeu :

```cpp
// "Korean", "Russian", "Simplified Chinese", ... ou "ko", "ru", "zh-CN", ...
bool pending = false;
std::string ko = ctx()->Inventory.FormatStatLocalized(m.StatKey, m.Value0, m.Value1, "Korean", &pending);
if (pending) {
    // L'hôte charge encore cette langue : redemandez à une frame ultérieure, ne mettez pas le résultat vide en cache.
} else if (ko.empty()) {
    // Pas de texte : langue ou stat inconnue, hôte dont l'ensemble .csd n'a pas pu être chargé, ou hôte antérieur à 347.
}
```

Langues : `English`, `French`, `German`, `Portuguese`, `Russian`, `Thai`, `Traditional Chinese`, `Simplified Chinese`, `Spanish`, `Korean`, `Japanese` (casse indifférente), ou les codes courts `en`, `fr`, `de`, `pt`/`pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko`, `ja`. `nullptr`, `""` et `"English"` renvoient le texte de `FormatStat`. La première demande d'une langue, une fois l'ensemble `.csd` de l'hôte chargé, analyse cette langue en arrière-plan en bien moins d'une seconde ; d'ici là, l'appel renvoie une chaîne vide et positionne `pending`. L'hôte prend le texte dans les fichiers `.csd` qu'il télécharge déjà, qui contiennent toutes les langues : rien de plus n'est téléchargé. Une stat que le jeu n'a jamais traduite garde son texte anglais, comme en jeu ; un hôte qui ne peut pas lire son `stat_descriptions.csd` répond en anglais pour chaque stat. À partir de desktop 371, la langue du client est `ctx()->Lang.GameLanguage().csdName` (§5, « Langue du programme et du jeu »). Un hôte plus ancien ne la détecte pas : passez celle dont vous avez besoin. Par exemple, un plugin qui reconnaît déjà le libellé Highlight Items sait quelle langue le client utilise.

### Fioles & charmes

`ctx()->Flasks` est une vue pratique de la ceinture utilitaire (`Inventory[12]`) : elle regroupe pour chaque fiole/charme ses charges, son état actif et son coût par utilisation, pour que vous n'ayez pas à recoller vous-même le composant Charges, les Buffs du joueur et la grille d'inventaire.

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

`GetFlask(slot)` / `GetCharm(slot)` renvoient `std::nullopt` lorsque l'emplacement est hors plage ou que vous n'êtes pas en jeu ; un emplacement équipé mais vide renvoie une valeur avec `Valid == false`. `AllFlasks()` / `AllCharms()` renvoient toujours `FlaskSlotCount()` / `CharmSlotCount()` entrées (2 / 3 sur POE2), y compris les entrées vides, de sorte que vous pouvez indexer par position sur la ceinture.

| Champ `Flask` | Signification |
|---|---|
| `ChargesCurrent`  | Charges actuellement stockées |
| `PerUseBase`      | Charges consommées par une seule utilisation (brut) |
| `PerUseEffective` | `PerUseBase` après les mods « charges utilisées augmentées » propres à la fiole |
| `Usable`          | `PerUseBase > 0 && ChargesCurrent >= PerUseEffective` |
| `Active`          | Le buff de la fiole est actuellement actif (d'après les Buffs du joueur) |
| `IsLife` / `IsMana` | Type de fiole (les deux faux = une future fiole utilitaire) |
| `Name` / `BaseType` / `Path` | Nom affiché (unique → repli sur la base), type de base, chemin de métadonnées |
| `EntityAddress`   | Entité de l'item — à passer à `ReadItemMods` pour la liste de mods |
| `ModCount`        | Indication du nombre de mods que porte l'item |

`Charm` a les mêmes champs, sauf `PerUseEffective`, `Usable`, `IsLife` et `IsMana`.

**Lecture de la liste de mods.** Les mods des fioles/charmes ne sont pas inclus directement — `ModCount` n'est qu'une indication. Pour les affixes eux-mêmes, passez `EntityAddress` au lecteur de mods d'inventaire de la sous-section précédente :

```cpp
if (auto f = ctx()->Flasks.GetFlask(0); f && f->Valid) {
    PluginSDK::ItemMods mods = ctx()->Inventory.ReadItemMods(f->EntityAddress);
    for (const auto& m : mods.ExplicitMods) { /* m.AffixName, m.StatKey, m.Value0 */ }
}
```

**Limitation.** `PerUseEffective` n'applique que les mods « charges utilisées augmentées » *propres* à la fiole. La stat passive globale `flask_charges_used_positive_percentage` n'est pas encore prise en compte : `PerUseEffective` peut donc sous-estimer la valeur lorsqu'un passif augmente les charges utilisées. `ChargesCurrent`, `Active` et la liste de mods sont exacts.

---

## 9. Arbre UI

L'arbre UI du jeu est exposé sous forme d'adresses d'éléments `uintptr_t`. Commencez depuis une racine, parcourez les enfants, lisez les champs d'élément.

La manière propre de trouver un panneau connu est son nom de contrôle (ci-dessous), le même dans toutes les langues du client. `FindPanelByStringId` compare au contraire le texte localisé, et seulement celui des enfants directs du parent :

```cpp
uintptr_t gameUiRoot = ctx()->Ui.GetGameUiRoot();
auto shops = ctx()->Ui.FindElements(gameUiRoot, "NPCBuyWindow", PluginSDK::UiMatchKind::ControlName,
                                    /*maxDepth*/ 2, /*visibleOnly*/ true, /*maxResults*/ 1);
uintptr_t shopPanel = shops.empty() ? 0 : shops[0];
if (shopPanel) {
    // panel is on-screen
}
```

Parcours manuel de l'arbre lorsque vous ne connaissez pas le nom :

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

`GetStringId` et `GetText` lisent le même champ : le texte affiché de l'élément, en UTF-8 dans la langue du client (`Highlight Items` sur un client anglais, `아이템 강조하기` sur un client coréen). Ce n'est pas un identifiant indépendant de la langue : un id auquel vous comparez doit donc être connu pour chaque langue du client. Comparez plutôt le nom de contrôle de l'élément (ci-dessous), ou trouvez-le par sa structure.

> `ctx()->Sekhema.GetUiStringId()` lit aussi ce champ, coupé à 255 octets : `SekhemaHelper` s'en sert pour lire les nombres du HUD du trial. Dans un nouveau plugin, utilisez `GetText()`.

### Noms de contrôle et recherche (`GetControlName`, `FindElements`)

De nombreux éléments d'UI portent aussi un **nom de contrôle** (control name) : le nom interne de l'élément dans le moteur (`death_screen`, `respawn_button`, `NPCBuyWindow`), identique dans toutes les langues du client. Un bouton a généralement un nom de contrôle et pas de texte ; son libellé enfant a le texte et pas de nom de contrôle. Les éléments qui n'en ont pas renvoient `""`.

```cpp
std::string name = ctx()->Ui.GetControlName(element);   // "" si l'élément n'en a pas
```

`FindElements` cherche sous une racine, en largeur d'abord (les niveaux les moins profonds en premier), les éléments dont le nom de contrôle est égal au texte (`UiMatchKind::ControlName`), commence par lui (`UiMatchKind::ControlNamePrefix`) ou dont le texte localisé lui est égal (`UiMatchKind::StringId`) :

```cpp
using PluginSDK::UiMatchKind;
// root 0 = GetGameUiRoot(); visibleOnly: l'élément et chaque ancêtre jusqu'à la racine doivent être visibles
auto screens = ctx()->Ui.FindElements(0, "death_screen", UiMatchKind::ControlName, /*maxDepth*/ 12,
                                      /*visibleOnly*/ true, /*maxResults*/ 1);
if (!screens.empty()) {
    auto buttons = ctx()->Ui.FindElements(screens[0], "respawn_at_checkpoint_button",
                                          UiMatchKind::ControlName, 8, true, 1);
    float x, y, w, h;
    if (!buttons.empty() && ctx()->Ui.ComputeScreenRect(buttons[0], x, y, w, h)) { /* click its centre */ }
}
```

L'hôte borne chaque appel : `maxDepth` est plafonné à 32, au plus 4000 éléments sont lus, au plus 2048 enfants sont examinés par élément. `IsVisible()` ne vérifie que l'indicateur propre de l'élément ; `FindElements(..., visibleOnly = true)` vérifie toute la chaîne d'ancêtres. Cherchez depuis la plus petite racine que vous connaissez (un panneau trouvé une fois) et ne cherchez pas à chaque frame : une recherche dans tout l'arbre coûte une lecture mémoire par élément. Les noms de contrôle s'apprennent en direct (un dump de l'UI avec `GetControlName` pour chaque élément) ; qu'un nom soit égal à l'id de l'élément dans les fichiers `.ui` du jeu est une bonne première hypothèse, pas une règle. `HasControlNames()` / `HasFindElements()` sont faux sur un hôte antérieur à desktop 365, où les deux appels renvoient des résultats vides.

---

## 10. Rendu & projection

Trois helpers de projection, deux systèmes de coordonnées.

**Perspective (monde 3D → écran)** — même projection que le jeu utilise pour dessiner les choses dans le monde. Bon pour les plaques de noms, marqueurs de debug, indicateurs de cible :

```cpp
float sx, sy;
if (ctx()->Render.WorldToScreen(e.WorldX, e.WorldY, e.WorldZ, sx, sy)) {
    ImGui::GetBackgroundDrawList()->AddCircleFilled({sx, sy}, 4.f, IM_COL32(255,0,0,255));
}
```

**Isométrique (grille → minimap)** — pour les superpositions de style radar dessinées sur la grande ou la mini carte. Celles-ci respectent le zoom, le panoramique et la rotation de la carte visible :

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

Pour les calculs par lots (sauter les appels de fonction par entité), récupérez la transformation une fois et effectuez la projection en ligne :

```cpp
PluginSDK::MapTransform t = ctx()->Render.GetLargeMapTransform();
if (t.IsVisible) {
    // dx = gx - t.PlayerGridX; dy = gy - t.PlayerGridY;
    // sx = t.CenterX + (dx - dy) * t.ScaleX;
    // sy = t.CenterY + ((z - snap.Player.TerrainHeight) * worldToGrid - (dx + dy)) * t.ScaleY;
}
// And ctx()->Render.GetMiniMapTransform() for the minimap.
```

Voir `Plugins/Radar/src/Radar.cpp` pour un radar fonctionnel construit entièrement sur ces appels.

---

## 11. Terrain & grille walkable

La grille walkable est un bitmap de 4 bits par tuile indiquant les cellules de terrain sur lesquelles le joueur peut marcher. L'hôte la met à jour à chaque changement de zone ; les plugins reçoivent un handle stable qui survit jusqu'à ce que le plugin le libère (via RAII).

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

`Width()` compte des cellules, deux par octet, donc une ligne fait `Width() / 2` octets. `HeightGridHandle` reflète la même forme mais contient un `float` par tuile (`Data()` est `const float*`, plus `ElementCount()` et `SizeBytes()`).

**Ne vous abonnez pas à `OnAreaChange` pour rafraîchir le handle.** L'événement se déclenche lorsque le worker de l'hôte détecte un changement de zone, mais la nouvelle grille walkable peut ne pas avoir encore été parsée — vous garderiez un pointeur obsolète pendant une ou deux frames. À la place, sondez par frame dans `DrawUI` :

```cpp
auto current = ctx()->Terrain.GetWalkableGrid();
if (current.Data() != m_walkable.Data()) {
    m_walkable = std::move(current);   // swap when the host re-parses
}
```

C'est peu coûteux (un appel ABI + une comparaison de pointeur). Voir `Plugins/Radar/src/Radar.cpp` pour la version de production.

Autres accesseurs de terrain :

```cpp
bool  ok        = ctx()->Terrain.IsWalkable(gx, gy);
float worldZ    = ctx()->Terrain.GetTerrainHeight(gx, gy);
float worldToG  = ctx()->Terrain.GetWorldToGridConvertor();

ctx()->Terrain.EnumerateTgtLocations([](const PluginSDK::TgtLocation& loc) {
    // loc.Path, loc.TileX, loc.TileY, loc.X, loc.Y
    return true;  // continue
});
```

### Salles générées (`GetAreaRooms`)

Une zone est assemblée à partir de salles (fichiers `.arm`). `GetAreaRooms()` liste les salles nommées de la zone courante : la même liste que celle à laquelle le radar intégré de l'hôte confronte ses cibles de salle (`RoomPattern` dans `Resources/radar/room_targets.json`), avec les limites et le centre de chaque salle.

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

- Les cellules de grille sont l'unité de `IsWalkable`, de la grille walkable et des positions de grille des entités.
- `GridX` / `GridY` est le point d'où partent les cibles de salle du radar. Le radar l'aligne sur une cellule walkable avant de tracer un chemin ; le centre lui-même peut être non walkable, alignez-le donc de la même manière avant de calculer un chemin vers lui.
- `IsWalkable(gx, gy)` lit correctement la grille walkable compactée sur les hôtes qui disposent de `GetAreaRooms` (`Supported == true`). Les hôtes plus anciens y lisent le mauvais octet ; si vous devez les prendre en charge, décodez `GetWalkableGrid()` comme montré plus haut.
- `Matches(pattern)` applique la règle `RoomPattern` du radar : le nom entier doit correspondre, la casse ASCII est ignorée, `*` correspond à n'importe quelle suite de caractères, et il n'existe aucun autre joker. `"*Ritual*"` correspond à `.../Rooms/Ritual_02.arm` ; `"Ritual_02.arm"` non. Un motif vide ne correspond à rien.
- `Ready == false` hors du jeu, pendant le chargement et tant que l'hôte lit encore une nouvelle zone : les salles de cette zone ne sont pas encore connues. Ne réutilisez pas la liste de la zone précédente ; redemandez lors d'une frame ultérieure. Une liste prête peut être vide. `Supported == false` sur un hôte plus ancien.
- Les salles sans chemin de ressource ne sont pas listées. Toutes les mécaniques de ligue ne constituent pas une salle à part entière sur chaque carte.

`GetAreaRooms()` copie chaque salle (environ 2 µs pour une zone typique de 40 salles, environ 10 µs pour 200). Pour ne copier que lorsque la liste change, conservez le dernier résultat et comparez son champ `Revision` avec `GetAreaRoomsRevision()`. Une révision non nulle désigne une seule liste publiée et ne revient jamais pour une autre liste tant que le programme tourne ; la révision vaut 0 chaque fois que la liste n'est pas prête.

```cpp
// PluginSDK::AreaRooms m_rooms;  (a plugin member)
if (!m_rooms.Supported || ctx()->Terrain.GetAreaRoomsRevision() != m_rooms.Revision)
    m_rooms = ctx()->Terrain.GetAreaRooms();   // Ready, Revision, Rooms
```

---

## 12. Événements

Abonnez-vous aux événements émis par l'hôte. Chaque `Subscribe` renvoie un `Token` que vous pouvez plus tard passer à `Unsubscribe`. Tant que votre plugin est désactivé, l'hôte n'appelle aucun de ses callbacks mais conserve ses abonnements : une fois votre prochain `OnEnable` terminé, leurs événements arrivent de nouveau. Désabonnez donc dans `OnDisable` ce que vous abonnez dans `OnEnable`. Pour un type d'événement dont vous ne vous désabonnez jamais (les deux événements d'attachement ci-dessous), l'hôte met fin à l'abonnement précédent quand votre prochain `OnEnable` s'abonne de nouveau à ce type : aucun callback n'est donc doublé. Le déchargement du plugin met fin à tout ce qui reste en cours.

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

Les quatre types d'événements sont `AreaChange`, `Frame`, `GameAttached`, `GameDetached`. Il existe également un `Subscribe(EventKind, callback)` générique si vous préférez construire une table de dispatch.

Le `const_cast` est nécessaire parce que `Events` mute sa carte de tokens interne. La classe de base renvoie `const Context*` pour décourager la mutation accidentelle d'autres services.

### Groupement d'abonnements

Si votre plugin possède plusieurs abonnements, le pattern `ExamplePlugin` est une manière propre de garder enable/disable symétriques — groupez les tokens et compteurs dans une seule structure d'état et routez tout par une seule paire `SubscribeAll/UnsubscribeAll` :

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

Voir `Plugins/ExamplePlugin/examples/ExampleEvents.h` pour le pattern complet.

---

## 13. OverlayService — capture des entrées, entités Useless et scan d'entités élargi

`ctx()->Overlay` expose trois requêtes par plugin qui modifient le comportement de tout l'hôte. L'hôte stocke l'état par plugin, indexé par votre pointeur `this`, et le combine par OR avec les indicateurs intégrés de l'hôte (visibilité du menu principal, verrou AutoCraft, le sélecteur intégré Ajouter-Entité-depuis-la-Carte, la requête de chaque autre plugin). Effacés automatiquement à la désactivation/déchargement du plugin — un plugin planté ou buggé ne peut pas bloquer définitivement la superposition dans un état incohérent.

### SetIncludeSleepingEntities

Par défaut, `EntitiesService.Enumerate` et `Snapshot.Entities` masquent les entités ayant `EntityState::Useless` (le filtre « endormi » de l'hôte qui exclut les monstres / PNJ / coffres dormants éloignés). Cela maintient le coût du snapshot par frame dans des limites raisonnables — une zone typique contient des centaines d'entités Useless dont le plugin n'a pas besoin.

Pour les UI de sélection sur la carte et les vues de débogage qui nécessitent l'ensemble complet des entités de la zone (afin que l'utilisateur puisse cliquer sur une entité pas encore active), désactivez le filtre :

```cpp
ctx()->Overlay.SetIncludeSleepingEntities(true);
// Désormais ctx()->Entities.Enumerate voit aussi les entités Useless (monstres morts,
// coffres ouverts, ...). Cela ne fait PAS lire à l'hôte les entités lointaines :
// c'est le rôle de SetEntityScanFlags(EntityScan::IncludeSleeping) ci-dessous.
```

Malgré son nom, cette requête ne fait que réadmettre les entités à l'état `EntityState::Useless` ; elle n'élargit pas ce que lit l'hôte. **Coût :** environ +5–15 % de CPU de snapshot par frame lorsqu'activé. Laissez DÉSACTIVÉ si vous n'en avez pas besoin.

### SetEntityScanFlags

Par défaut, la liste d'entités de l'hôte contient les entités de la collection d'entités éveillées du jeu (en gros la bulle réseau autour du joueur), sans les ids de décoration (`>= 0x40000000`). `SetEntityScanFlags` élargit ce que lit l'hôte pour tous les plugins tant qu'un plugin le demande (desktop 365+ ; sur les hôtes plus anciens, `HasEntityScanFlags()` est faux et l'appel est sans effet) :

```cpp
using PluginSDK::EntityScan;
ctx()->Overlay.SetEntityScanFlags(EntityScan::IncludeSleeping);  // + collection endormie, ids de décoration
ctx()->Overlay.SetEntityScanFlags(EntityScan::StashObjects);     // conserver la liste des objets de réserve (§6) ; implique IncludeSleeping
ctx()->Overlay.SetEntityScanFlags(0);                            // retirer la demande
```

- `IncludeSleeping` : la liste d'entités contient aussi la collection d'entités endormies du jeu (`Entity::IsSleeping == true`) et les ids de décoration de la collection éveillée. Les entités Useless nécessitent toujours `SetIncludeSleepingEntities(true)`.
- `StashObjects` : `GameService::EnumerateStashObjects` répond (sinon il renvoie `std::nullopt`).
- Les bits inconnus sont ignorés. Chaque appel remplace les indicateurs précédents de ce plugin.

**Coût :** lire la collection endormie est la partie la plus coûteuse du parcours des entités par l'hôte dans les zones denses, et le snapshot de chaque plugin grossit avec elle. Ne conservez les indicateurs que tant que vous en avez besoin (p. ex. `StashObjects` en ville et au repaire) et retirez-les avec `SetEntityScanFlags(0)`.

### SetWantsOverlayInput

La fenêtre de superposition est normalement **transparente aux clics** (`WS_EX_TRANSPARENT`) : chaque clic de souris passe directement au jeu en dessous. C'est la valeur par défaut appropriée pour les superpositions en lecture seule (radar, barres de vie, afficheurs de DPS) — le joueur continue de jouer sans remarquer la superposition.

Dès que votre plugin veut que l'utilisateur **clique sur quelque chose dans la superposition** — confirmer une fenêtre contextuelle, sélectionner une entité sur la carte, faire glisser un marqueur — cette valeur par défaut pose problème. `SetWantsOverlayInput(true)` demande à l'hôte de commencer à consommer les clics de souris là où vos fenêtres ImGui les couvrent :

```cpp
ctx()->Overlay.SetWantsOverlayInput(true);
// ...
// Une fois terminé (utilisateur a choisi, fermé la popup, appuyé sur Échap) :
ctx()->Overlay.SetWantsOverlayInput(false);
```

La logique par frame de l'hôte capture les clics UNIQUEMENT là où le curseur survole une fenêtre ImGui visible — partout ailleurs, la transparence aux clics est préservée afin que le joueur puisse encore se déplacer/attaquer/ramasser autour de votre fenêtre contextuelle.

**Portée (important) :**

- **Boutons de souris (LMB/RMB) :** OUI — conditionné par cet indicateur.
- **Position de souris / survol :** TOUJOURS disponible quelle que soit la valeur. Les infobulles de survol n'ont pas besoin de cet indicateur.
- **Clavier :** ATTEINT TOUJOURS le plugin via le WindowProc de l'hôte, indépendamment de cet indicateur. `ImGui::IsKeyPressed(ImGuiKey_Escape)` fonctionne dans tous les cas.

### Mise en garde sur la liste de dessin d'arrière-plan — À LIRE pour les plugins de sélection sur la carte

Si vous dessinez des marqueurs cliquables via `ImGui::GetBackgroundDrawList()` (typique pour les superpositions radar / grande carte), la liste de dessin d'arrière-plan n'a aucune fenêtre ImGui en support. Le test de collision de l'hôte parcourt `ctx->Windows`, ne trouve rien sous le curseur et réactive la transparence aux clics — vos marqueurs sont visibles mais non cliquables.

La solution : ouvrez une vraie fenêtre ImGui couvrant votre zone de sélection et placez-y un `ImGui::InvisibleButton`. C'est la fenêtre que l'hôte soumet au test de collision ; l'InvisibleButton vous fournit `ImGui::IsItemClicked()` pour la détection de clics. Exemple :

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

// Dessinez les marqueurs via ImGui::GetForegroundDrawList() (ou GetWindowDrawList()) :
ImDrawList* dl = ImGui::GetForegroundDrawList();
ctx()->Terrain.EnumerateTgtLocations([&](const auto& tgt) {
    float sx, sy;
    if (ctx()->Render.GridToLargeMap(tgt.X, tgt.Y, 0.f, sx, sy)) {
        ImVec2 mp = ImGui::GetMousePos();
        bool hovered = std::hypot(mp.x - sx, mp.y - sy) < 12.f;
        dl->AddCircleFilled({sx, sy}, 8.f, hovered ? 0xFF00FFFF : 0xFFFFFF00);
        if (clickedThisFrame && hovered) {
            // l'utilisateur a sélectionné ce POI
        }
    }
    return true;
});
ImGui::End();
```

Des fenêtres plus petites couvrant uniquement la région du sélecteur fonctionnent de la même manière — l'hôte ne se soucie pas de la taille, seulement qu'une fenêtre se trouve sous le curseur.

### Exemple concret — Ajouter un POI depuis la carte

```cpp
class RadarPlugin : public PluginSDK::Plugin {
    bool m_pickerMode = false;

    void DrawUI() override {
        if (!ctx()->Game.IsInGame()) return;
        ImGui::SetCurrentContext((ImGuiContext*)ctx()->ImGuiContext);

        // Bascule par raccourci. Le clavier atteint le plugin quel que soit l'état de capture
        // de la superposition, cela fonctionne même en mode transparent aux clics.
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
        // ... UI du sélecteur (voir la mise en garde sur la liste de dessin d'arrière-plan
        //     ci-dessus pour le pattern ImGui::Begin + InvisibleButton).
    }

    void OnDisable() override {
        // Sécurité redondante. L'hôte efface aussi les indicateurs à la désactivation, mais
        // un nettoyage explicite maintient l'état cohérent si une frame synchrone
        // se déclenche entre OnDisable et la gestion interne du PluginManager.
        ctx()->Overlay.SetIncludeSleepingEntities(false);
        ctx()->Overlay.SetWantsOverlayInput     (false);
    }
};
```

### Fenêtres d'information : `PluginSDK::InfoWindow` (`PluginInfoWindow.h`)

Dessinez une fenêtre qui affiche des informations (un compteur, une liste, un minuteur) avec `PluginSDK::InfoWindow` plutôt qu'avec `ImGui::Begin` (desktop 366+). L'hôte lui donne alors le même bouton en forme de roue dentée qu'à ses propres fenêtres : **Verrouiller la fenêtre**, **Mode overlay du jeu** (désactivé : la fenêtre quitte le jeu et peut être placée n'importe où sur les écrans de l'utilisateur), **Réinitialiser la position** et **Fermer**. L'hôte mémorise la position et la taille de la fenêtre séparément en jeu et hors du jeu, ainsi que son état replié, dans son propre fichier, avec pour clé l'id de votre plugin et l'id de la fenêtre : votre plugin ne stocke donc aucune position pour elle. Les plugins qui l'utilisent nécessitent desktop 366 (`min_host_version` 366 dans `tools/plugin_publish/plugins.json`).

```cpp
#include "../../POEFixer/plugin_sdk/PluginInfoWindow.h"

void DrawUI() override {
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
    if (!m_showList) return;
    PluginSDK::InfoWindowOptions o;
    o.id = "list";                            // stable : 1 à 48 caractères parmi [A-Za-z0-9_.-]
    o.title = "Skill DPS";                    // nullptr pour une fenêtre avec ImGuiWindowFlags_NoTitleBar
    o.flags = ImGuiWindowFlags_AlwaysAutoResize;
    o.defaultPos = ImVec2(40, 200);
    o.legacyPos = ImVec2(m_oldX, m_oldY);     // une position que vous aviez enregistrée : alimente une seule fois le stockage de l'hôte
    ImGui::SetNextWindowBgAlpha(0.8f);        // le style de niveau fenêtre se place avant la fenêtre...
    {
        PluginSDK::InfoWindow window(ctx()->Overlay, o, &m_showList);   // Fermer remet m_showList à false
        if (window) ImGui::Text("...");
    }                                         // ...la fenêtre se termine ici : retirez les styles après ce point
    if (!m_showList) SaveSettings();
}
```

Règles :

- Appelez-la uniquement depuis `DrawUI`. Elle ne dessine rien quand la fenêtre est fermée, repliée ou non affichée dans cette frame.
- N'appelez jamais `SetNextWindowPos` ni `SetNextWindowCollapsed` pour elle, et `SetNextWindowSize` seulement pour une fenêtre `AlwaysAutoResize` / `NoResize` : l'hôte gère le reste.
- Empilez le style de niveau fenêtre (`PushStyleVar`, `PushStyleColor`, `SetNextWindowBgAlpha`, `SetNextWindowSizeConstraints`) avant la fenêtre et retirez-le après la fin de la fenêtre, jamais entre les deux. Hors du jeu, la fenêtre est dessinée dans un autre contexte ImGui : l'hôte y lie votre plugin tant que la fenêtre est ouverte (`ctx()->ImGuiContext` suit) et le rebranche sur le contexte d'origine à la fin.
- Dans la fenêtre, ne dessinez que dans la fenêtre elle-même (pas de `GetForegroundDrawList()`), et ne comparez `ImGui::GetIO().MousePos` à des positions de l'écran du jeu que tant que `window.Detached()` est false.
- Conservez vos drapeaux de clic traversant en jeu (`NoInputs`, ou `NoMove` tant que vos réglages sont fermés) : l'hôte ne les lève que lorsque la fenêtre est hors du jeu.
- Sur un hôte antérieur à 366, le même code dessine une fenêtre ImGui ordinaire à `legacyPos` / `defaultPos`, sans la roue dentée.

### Cycle de vie et agrégation

- Toutes les requêtes sont **idempotentes** — appeler `Set(true)` deux fois de suite est sans effet la deuxième fois, le compteur n'est pas doublé.
- Toutes sont **agrégées par OR** avec l'état propre de l'hôte et les requêtes de chaque autre plugin. Plusieurs plugins en mode sélection simultanément coexistent bien.
- L'hôte **efface automatiquement** tous les indicateurs d'un plugin lorsqu'il est désactivé (via l'onglet Plugins, désactivation par crash, ou arrêt). Un crash en milieu de frame ne bloquera pas définitivement la superposition en mode capture — mais les plugins bien conçus couplent toujours leurs appels on/off pour que les autres plugins et le jeu restent réactifs entre-temps.
- **Latence :** un appel Set met à jour l'indicateur de manière synchrone, mais le changement de comportement effectif se manifeste à la frame d'hôte suivante (entrée de superposition) ou au prochain tick du worker GameClient (filtres d'entités, scan d'entités, liste des objets de réserve). Sous la frame, imperceptible.
- Toutes les méthodes sont **sûres à appeler depuis n'importe quel thread**.

### Sortie manette (`ctx()->Gamepad`)

Un plugin peut appuyer sur les boutons de la manette qu'utilise le jeu lui-même (desktop 366+), comme le font AutoPot et Hotkeys de l'hôte. L'hôte ajoute la pression à ce que le joueur presse sur la manette sélectionnée par le jeu (XInput ou entrée native prise en charge). Il n'installe ni manette virtuelle ni pilote, et une pression n'atteint le jeu que tant que le jeu est en mode manette et que la fenêtre du jeu elle-même est au premier plan.

```cpp
void OnEnable(bool) override {
    if (ctx()->Gamepad.IsSupported()) ctx()->Gamepad.RequestOutput(true);   // tant que la fonctionnalité est active
}

// Sur votre propre thread de travail, jamais dans DrawUI : Pulse peut bloquer quelques centaines de millisecondes.
void Press() {
    if (ctx()->Game.IsHostAutomationActive()) return;
    if (!ctx()->Gamepad.GetState().Ready()) return;   // p. ex. KeyboardMode, ou NotInFront : une autre fenêtre a le focus
    switch (ctx()->Gamepad.Pulse(PluginSDK::GamepadButton::X, 120)) {
    case PluginSDK::GamepadPulseResult::Admitted: break;   // en route vers le jeu
    case PluginSDK::GamepadPulseResult::Refused:  break;   // pas maintenant, rien n'a été pressé : réessayez plus tard
    default: break;                                        // NotRequested, HostAutomation, NotEnabled, ...
    }
}

void OnDisable() override {
    ctx()->Gamepad.Cancel();                 // relâcher tout ce qui est encore maintenu
    ctx()->Gamepad.RequestOutput(false);
}
```

Règles :

- **Demandez d'abord.** Appelez `RequestOutput(true)` tant que la fonctionnalité qui appuie sur les boutons est active, et non autour de chaque pression : l'hôte ne se connecte à la manette du jeu que tant que quelque chose le demande (votre plugin, AutoPot ou Hotkeys) et s'en détache quand la dernière demande s'arrête. Sans demande, `Pulse` répond `NotRequested`. `RequestOutput(false)` retire la demande et relâche les boutons que votre plugin maintient encore. L'hôte abandonne votre demande quand le plugin est désactivé, déchargé ou plante. La première demande donne à votre plugin l'un des 16 emplacements de sortie, qui lui reste attribué jusqu'à ce que le plugin soit désactivé ou déchargé, même après un retrait ; quand aucun emplacement n'est libre, `RequestOutput(true)` renvoie `false` (réessayez plus tard).
- **Une pression se termine d'elle-même.** `Pulse(button, holdMs, holdLeftTrigger)` maintient le bouton pendant `holdMs` (100–9950 ms), puis le relâche. `holdLeftTrigger` maintient LT pendant la même durée (combinaisons LT + bouton). `Cancel()` relâche tous les boutons que les pressions de votre plugin maintiennent encore, et jamais les pressions d'un autre plugin ou de l'hôte.
- **Intervalle de répétition.** Le même bouton ne peut être pressé de nouveau qu'une fois écoulés son temps de maintien plus environ 100 ms depuis l'acceptation de la pression : un bouton se répète donc au plus toutes les 200 ms. Une pression envoyée plus tôt répond `Refused` tant que `GetState().Status` vaut `Ready`. Ces intervalles sont propres à votre plugin.
- **Les boutons maintenus fusionnent.** Un bouton que votre plugin maintient fusionne avec le même bouton pressé par le joueur, AutoPot, Hotkeys ou un autre plugin : tant qu'il est maintenu, leurs pressions sur ce bouton ne produisent aucune nouvelle pression dans le jeu. Ne maintenez un bouton que le temps dont le jeu a besoin.
- **`Refused` peut être réessayé sans risque** : rien n'a été pressé. `Admitted` signifie que la pression a été transmise au jeu, pas que le jeu l'a lue.
- **Pas pendant l'automatisation de l'hôte.** Tant que l'automatisation de l'hôte pilote les entrées du jeu (`ctx()->Game.IsHostAutomationActive()`), `Pulse` répond `HostAutomation`, et une pression que votre plugin maintient encore lorsqu'elle commence est relâchée.
- **Threads.** Chaque appel peut être fait depuis n'importe quel thread. Appelez `Pulse` et `Cancel` depuis votre propre thread de travail, jamais depuis `DrawUI`.
- **Le mode d'entrée du jeu.** `GetState().ControllerUi` vaut `1` tant que le jeu affiche son interface manette, `0` pour son interface souris et clavier, et `-1` hors du jeu. En mode souris et clavier, le statut est `KeyboardMode` et les pressions sont refusées : envoyez alors vos propres touches et clics.
- **Valeurs de statut** : `Idle` (rien ne demande de sortie), `WaitingForGame`, `NoController` (le jeu n'a sélectionné aucune manette), `KeyboardMode`, `Ready` (une pression peut atteindre le jeu maintenant), `NotInFront` (une autre fenêtre a le focus, y compris la propre fenêtre de menu de POEFixer : les pressions sont refusées), `UnsupportedBuild`, `Busy` (temporairement occupé, cela se termine de soi-même : l'hôte vérifie encore le jeu ou termine un changement de la sortie manette, ou une autre instance de POEFixer détient la sortie manette du jeu), `Error` (se rétablit d'elle-même), `UnsupportedController` (uniquement un hôte antérieur à 374 : la manette sélectionnée n’était pas XInput), `ForeignHook` (un autre outil modifie les entrées de la manette), `IncompatibleBridge` (redémarrez le jeu), `Unsupported` (un hôte antérieur à 366). `GetState().Port` est l'index d'utilisateur XInput que lit le jeu tant que le statut vaut `Ready` ou `NotInFront`, sinon `-1`. `ctx()->Game.IsForeground()` compte aussi les propres fenêtres de POEFixer comme le jeu ; pour les pressions manette, fiez-vous à `GetState().Ready()`.

Une manette native n’a pas d’index XInput : `GetState().Port` reste à `-1` même lorsque la sortie est prête. Vérifiez `GetState().Ready()` ou `Status`, et non `Port`, pour savoir si la sortie est prête. La prise en charge native dépend des versions de l’hôte et du jeu.
- **Boutons** : `A`, `B`, `X`, `Y`, `Start`, `Back`, `DPadUp`, `DPadDown`, `DPadLeft`, `DPadRight`, `LB`, `RB`, `LS`, `RS` (clics des sticks), `LT`, `RT` (gâchettes, enfoncées à fond). Le bouton Guide ne peut pas être envoyé et les sticks ne sont jamais déplacés.
- Sur un hôte antérieur à 366, `IsSupported()` vaut false, `RequestOutput` renvoie false, `Pulse` répond `Unsupported` et `GetState().Status` vaut `Unsupported`. Un plugin qui appuie sur des boutons nécessite `min_host_version` 366 (`tools/plugin_publish/plugins.json`).

---

## 14. Prices — tarification d'items chargée par l'hôte

L'hôte charge les prix du marché sur un thread d'arrière-plan et les expose à chaque plugin via `ctx()->Prices`. Les plugins ne récupèrent **pas** les prix eux-mêmes — il existe une base de prix partagée unique derrière le radar intégré, les superpositions de l'hôte et tous les plugins.

- La **source des prix** (poe.ninja par défaut, ou poe2scout) et la **ligue** sont choisies par l'utilisateur dans **Configuration → Paramètres → Prix**. Les plugins lisent toujours ce choix ; ils n'en font pas.
- Les prix sont **actualisés pendant que le programme tourne** : environ une fois par heure, après un chargement échoué, et immédiatement lorsque l'utilisateur choisit une autre source ou une autre ligue. Abandonnez tous les prix conservés dès que `ctx()->Prices.GetRevision()` change ; ne gardez jamais des prix pour toute la session.
- Chaque prix est **exprimé en Chaos**. `GetRates()` fournit la conversion Divine / Exalted si vous souhaitez afficher dans ces unités.

### Consulter un prix

```cpp
PluginSDK::PriceResult p = ctx()->Prices.LookupPrice("Divine Orb");
if (p.found) {
    ctx()->Log.Info(("Divine Orb = " + std::to_string(p.chaos) + "c").c_str());
    // p.category — quelle catégorie a correspondu (currency, fragments, runes,
    // …, ou une catégorie d'item unique). Pratique pour distinguer monnaie vs. unique.
}
```

`LookupPrice` prend le **nom d'affichage** d'un item (nom de monnaie, nom unique ou type de base) et effectue une correspondance approximative côté hôte dans toutes les catégories chargées. Une absence de correspondance renvoie `found == false` avec tous les prix à zéro.

| Champ `PriceResult` | Type | Signification |
|---|---|---|
| `found`    | `bool`        | Un prix a été trouvé |
| `chaos`    | `float`       | Prix en Chaos Orbs (l'unité canonique) |
| `divine`   | `float`       | Même prix exprimé en Divine Orbs |
| `exalt`    | `float`       | Même prix exprimé en Exalted Orbs |
| `category` | `std::string` | Catégorie correspondante (currency / fragments / runes / … / une catégorie d'item unique) |

### Consulter un item (`LookupPriceByItem`)

`LookupPrice` fait correspondre un nom : sa réponse dépend donc du nom que vous passez. Les noms anglais fonctionnent toujours, mais les noms de types de base que vous lisez dans le jeu sont dans la langue du jeu (§8). `LookupPriceByItem` (desktop 371+) tarifie l'item lui-même, par son identité (rareté, nom unique, chemin de l'item de base), et donne donc le même prix dans toutes les langues du jeu. Un unique non identifié est tarifé d'après son illustration.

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

- `item` est une adresse d'entité d'item : l'`Address` d'un item d'inventaire, ou l'`Address` d'une entité WorldItem au sol (l'hôte lit l'item qu'elle contient).
- `englishName` (facultatif) reçoit le nom anglais par lequel le prix a été recherché, y compris quand l'item n'a pas de prix. Servez-vous-en pour faire correspondre vos propres listes d'items en anglais, ou comme clé de cache qui ne change pas avec la langue du jeu.
- Chaque appel relit l'item dans la mémoire du jeu, sur votre thread : appelez-le une fois par item et mettez en cache le nom anglais par id d'entité au lieu de l'appeler à chaque frame.
- `found == false` avec un nom anglais : l'item est connu mais n'a pas de prix. `found == false` avec `""` : l'item n'a pas pu être lu (par exemple, il n'est plus là).
- Sur un hôte antérieur à 371, `CanLookupByItem()` vaut `false` et `LookupPriceByItem` répond `found == false` et `""` : cherchez-y le prix par nom.

### Taux et statut de chargement

```cpp
PluginSDK::PriceRates  r = ctx()->Prices.GetRates();   // divineInChaos, exaltedInChaos
PluginSDK::PriceStatus s = ctx()->Prices.GetStatus();
if (!s.loaded) {
    // Pas encore prêt (chargement en cours, ou toutes les catégories ont échoué).
    // s.catsOk / s.catsPending / s.catsFailed indiquent l'avancement du chargeur.
}
```

`GetStatus().loaded` est la condition à vérifier avant d'afficher les prix — il passe à true uniquement une fois que les taux de conversion et au moins la première catégorie sont arrivés. Jusque-là, affichez un état « chargement des prix… » plutôt que des zéros.

---

## 15. Appareils Runeshape

`ctx()->Runeshape` expose les appareils **Expedition2Encounter** (« Runeshape ») que l'hôte a résolus dans la zone courante, ainsi que la récompense que chaque recette accorderait. L'hôte effectue le parcours de la chaîne d'appareils et la correspondance de recettes hors ligne ; votre plugin se contente de lire le résultat. C'est ce qui alimente l'étiquette de récompense du radar intégré et la fenêtre Runeshape de NinjaPricer — un plugin tiers peut afficher les mêmes données.

```cpp
for (const PluginSDK::Runeshape& rs : ctx()->Runeshape.Runeshapes()) {
    // rs.color donne à chaque appareil une couleur distincte (utiliser pour grouper/teinter).
    // rs.bestIndex est l'index de la récompense au prix le plus élevé (ou -1).
    for (const PluginSDK::RuneshapeReward& rw : ctx()->Runeshape.Rewards(rs.entityId)) {
        if (rw.priced)
            ctx()->Log.Info((rw.name + " x" + std::to_string(rw.count) +
                             " = " + std::to_string(rw.totalChaos) + "c").c_str());
        if (rw.propagatingCount > 0)   // 0.5.4 : rune(s) se propageant au remnant suivant
            ctx()->Log.Info(("  propagates: " + rw.propagatingRunes).c_str());
    }
}
```

| Champ `Runeshape` | Type | Signification |
|---|---|---|
| `entityId`    | `uint64_t`    | Id d'entité de l'appareil — à passer à `Rewards()` |
| `color`       | `uint32_t`    | RGBA groupé, stable par appareil (pour le groupement / le teintage) |
| `isUnique`    | `bool`        | L'appareil propose une recette d'objet unique |
| `holeCount`   | `int`         | Nombre de logements de runes sur l'ancre |
| `anchorName`  | `std::string` | Nom de la rune ancre |
| `rewardCount` | `int`         | Nombre d'emplacements de récompense |
| `bestIndex`   | `int`         | Index de la récompense avec le `totalChaos` le plus élevé, ou `-1` |
| `propagatingSlots` | `std::vector<int>` | Index(es) de logement de rune dont la rune **se propage** au remnant suivant (report 0.5.4) ; généralement 1, parfois 2 |

| Champ `RuneshapeReward` | Type | Signification |
|---|---|---|
| `name`       | `std::string` | Nom de l'objet récompense |
| `count`      | `int`         | Quantité accordée |
| `unitChaos`  | `float`       | Prix par unité en Chaos (issu du service Prices) |
| `totalChaos` | `float`       | `unitChaos × count` |
| `priced`     | `bool`        | Un prix a été trouvé pour cette récompense |
| `propagatingRunes`   | `std::string` | Rune(s) aux emplacements propagants de cette recette — ce qui est reporté si vous complétez cette recette ; ex. `"Power"` ou `"Cold, Time"` ; vide si la recette ne couvre pas le logement |
| `propagatingCount`   | `int`         | Nombre de runes propagantes pour cette récompense |
| `propagatingHasRare` | `bool`        | Au moins une rune propagante est rare (« violette » / précieuse) |

Les prix des récompenses proviennent de la même base de données `ctx()->Prices`, donc une récompense non valorisée (`priced == false`) signifie généralement que les prix ne sont pas encore chargés, ou que la source des prix ne référence pas l'objet.

**Propagation des runes (0.5.4).** Chaque remnant choisit aléatoirement un *logement* de rune dont la rune **est reportée** au remnant suivant (en jeu : le surlignage à couronne dorée dans la liste Runeshape Recipes). `Runeshape::propagatingSlots` contient la liste brute des logements ; comme il s'agit d'une *position* de logement, la rune qui se propage diffère par recette, donc `RuneshapeReward::propagatingRunes` la résout par récompense. C'est ce qui alimente le point jaune de logement et le marqueur par récompense de NinjaPricer.

---

## 16. Données du panneau d'atlas

`ctx()->Atlas` expose le panneau live de l'**atlas endgame** — les nœuds de carte, leur adjacence par ancre, la sélection Rite courante et les poids d'éligibilité bruts — lus côté hôte via les offsets d'atlas de la GameLibrary. C'est ce qui alimente l'overlay d'atlas intégré et le plugin de référence **ForetoldRewards**. Tout part de `GetPanel()` : `0` signifie que l'UI de l'atlas n'est pas construite (pas en jeu / panneau fermé).

```cpp
if (!ctx()->Atlas.GetPanel()) return;                     // atlas UI absent
for (const PluginSDK::AtlasNode& n : ctx()->Atlas.Nodes()) {
    // n.gridX / n.gridY are stable per map; n.marker / n.mapState carry UI state.
    std::string name = ctx()->Atlas.GetNodeName(n.uiAddress);  // resolve lazily
}
uint32_t seed = ctx()->Atlas.GetLineSeed();               // 0 = no Rite line
```

| Méthode | Renvoie | Objectif |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Adresse du panneau d'atlas ; `0` = panneau absent |
| `Nodes(detail)` | `std::vector<AtlasNode>` | Tous les nœuds de l'atlas (`gridX/Y`, `uiAddress`, `marker`, `flags`, `biome`, `mapState`) ; le `detail` par défaut saute les noms — résolvez via `GetNodeName()` |
| `Connections()` | `std::vector<AtlasConnection>` | Adjacence par ancre (`x/y` + jusqu'à 5 `neighbors`) ; dépend du viewport |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `which=0` cartes révélées de la ligne Rite, `which=1` ancres choisies (dans l'ordre de choix) |
| `GetLineSeed()` | `uint32_t` | Seed de sélection des récompenses Rite ; `0` = pas de ligne Rite / panneau absent |
| `Weights()` | `std::vector<AtlasWeight>` | Lignes de poids d'éligibilité brutes (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | Nom affiché pour l'`uiAddress` d'un nœud (`""` si non résolu) |

L'`AtlasServiceAbi` passé par valeur est gelé (un autre membre HostAbi a été ajouté après lui), donc toute future lecture d'atlas doit arriver comme une nouvelle fonction tail de HostAbi — jamais comme un nouveau membre d'`AtlasServiceAbi`.

---

## 17. Données du trial Sekhema

`ctx()->Sekhema` expose les données de carte d'étage du **Trial of the Sekhemas** — le graphe statique des salles, les choix du run en cours et les lignes de FK de contenu de chaque salle — plus les lectures de flags StateMachine dont les salles du trial ont besoin. Les appels de graphe prennent explicitement l'adresse UI du panneau du trial : partez de `GetPanel()` (l'hôte trouve lui-même le panneau, où que le jeu le place parmi ses fenêtres) ou exécutez votre propre BFS de l'arbre UI, préfiltré avec le peu coûteux `ProbeFloor()`. C'est ce qui alimente le plugin de référence **SekhemaHelper**.

```cpp
uintptr_t panel = ctx()->Sekhema.GetPanel();
if (!panel) return;                                       // not on a trial floor
PluginSDK::SekhemaFloor floor = ctx()->Sekhema.GetFloor(panel);
for (const PluginSDK::SekhemaRoom& r : ctx()->Sekhema.Rooms(panel)) {
    bool chosen = r.layer < (int)floor.choices.size() && floor.choices[r.layer] == r.index;
    // r.connections lists the room indices in the NEXT layer
}
```

| Méthode | Renvoie | Objectif |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Panneau du trial résolu par l'hôte ; `0` = absent / mode manette / pas en jeu |
| `ProbeFloor(uiAddress)` | `int` | Nombre de couches du FloorData à `uiAddress`, `0` = pas un étage de trial (préfiltre BFS peu coûteux) |
| `GetFloor(panel)` | `SekhemaFloor` | En-tête d'étage : `layerCount`, `roomCounts`, `choices` (index choisi par couche, `0xFF`=aucun), `counter` |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | Graphe statique des salles dans l'ordre `(layer, index)` ; chacune a des `connections` vers la couche suivante |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | Lignes de FK de contenu par salle, résolues en `rowId` / `rowName` (dispatch sur `tablePath`) |
| `GetRoomUsedFlag(sm)` | `int` | Flag StateMachine utilisée/fermée : `1`=utilisée, `0`=active, `-1`=illisible |
| `GetStateMachineValue(sm, i, out)` | `bool` | Une valeur de shared-state (8 octets par entrée `define_shared_state`, dans l'ordre de définition) |
| `GetUiStringId(uiAddress)` | `std::string` | Le texte affiché de l'élément, le même champ que `Ui.GetText`, coupé à 255 octets ; les nombres du HUD du trial sont de tels textes |

---

## 18. Persistance des paramètres

Convention : `<plugin directory>/config/settings.json`. `Directory()` renvoie le chemin UTF-8 absolu vers le dossier de votre plugin ; pour les opérations sur les fichiers, utilisez `DirectoryPath()` (un `std::filesystem::path` sûr en UTF-8 — voir §3).

Pour les paramètres triviaux, un writer JSON fait main fonctionne bien et garde la DLL auto-contenue. Voir `Plugins/Radar/src/RadarSettings.h` pour un exemple fonctionnel. Le squelette :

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

// Dans votre plugin — passez DirectoryPath() (fs::path sûr en UTF-8), PAS Directory() :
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

Pour les données structurées (objets imbriqués, tableaux), embarquez une vraie bibliothèque JSON dans votre dossier de plugin. L'hôte n'impose pas de choix.

`SaveSettings` est appelé périodiquement (~60s) et à la désactivation ; vous n'avez pas besoin de l'appeler vous-même.

---

## 19. Journalisation

```cpp
ctx()->Log.Debug("verbose detail");
ctx()->Log.Info ("normal status");
ctx()->Log.Warn ("something unexpected");
ctx()->Log.Error("operation failed");
ctx()->Log.Log  ("custom-level", "message");
```

Les quatre niveaux sont routés vers le logger central de l'hôte. Les messages apparaissent dans l'onglet Logs de l'hôte et dans le fichier journal sur disque. Formatez vous-même avant d'appeler ; l'hôte n'accepte pas de varargs de style printf.

En interne, les méthodes de commodité émettent les chaînes `"Debug"`, `"Info"`, `"Warning"` et `"Error"` (`Warn` se mappe sur `"Warning"`). Le pont de l'hôte effectue une correspondance insensible à la casse, donc un plugin appelant `Log("warn", "msg")` est tout de même routé correctement — mais les méthodes de commodité sont plus claires.

---

## 20. Mémoire (utilisateur avancé)

Primitives mémoire directes. **Préférez les services de haut niveau** chaque fois que possible — ils comprennent les offsets, gèrent les changements d'ABI et sont SEH-safe. Les lectures mémoire directes ne sont appropriées que lorsqu'aucun appel de plus haut niveau n'existe pour ce dont vous avez besoin.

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

Si vous vous retrouvez à les utiliser souvent, demandez-vous si les données dont vous avez besoin appartiennent aux services de plus haut niveau.

---

## 21. Pont / sécurité SEH

Chaque appel inter-DLL entre l'hôte et un plugin s'exécute à l'intérieur d'un bloc `__try / __except` côté hôte. Un plugin qui se comporte mal et déréférence un pointeur obsolète, divise par zéro, ou défaille autrement à l'intérieur d'un appel SDK obtient une erreur consignée — le processus hôte ne **crashe pas**, le jeu continue de tourner, et l'utilisateur peut continuer à utiliser d'autres plugins.

Cela ne signifie pas que les plugins peuvent être négligents. SEH attrape le symptôme, pas la cause. Si votre plugin lève des fautes à chaque frame, l'utilisateur voit un flot de journaux d'erreur et vos données sont effectivement indisponibles. Gérez les retours null des appels SDK, vérifiez les indicateurs `Valid` sur les données de composant, et ne déréférencez pas directement les adresses `uintptr_t` — passez-les par les appels `ComponentsService` / `Ui` / `Memory` qui enveloppent déjà RPM correctement.

L'hôte peut gérer un plugin buggé. Il ne peut pas gérer une DLL de plugin figée — un `DrawSettings` qui prend 100ms bloque tout le thread UI. Gardez le travail par frame peu coûteux.

---

## 22. Pièges communs

Une courte liste de choses sur lesquelles les auteurs de plugins butent lors de l'intégration initiale. La plupart sont documentées en ligne plus haut ; rassemblées ici sous forme de checklist.

1. **`OnAreaChange` se déclenche avant que la grille walkable ne soit re-parsée.** Ne rafraîchissez pas `WalkableGridHandle` depuis l'événement — sondez par frame dans `DrawUI` et faites le swap quand `Data()` change. (§11)
2. **`Entity::Zone` est toujours `None` pour le joueur local.** C'est une classification de distance-par-rapport-au-joueur, donc le joueur est par définition à distance zéro. Ne l'affichez pas dans les écrans d'info joueur.
3. **`Components.ReadMods()` ne renvoie que les indicateurs de résumé — pas de listes de mods.** Pour les listes de mods par type, appelez `Inventory.ReadItemMods(entityAddr)`. (§8)
4. **Les items lâchés au sol peuvent manquer d'`EntitySubtype`.** Si vous filtrez les items dans le monde, préférez `EntityType == Item || EntityType == Chest` à une vérification de sous-type plus restrictive.
5. **`Directory()` renvoie un chemin absolu.** N'ajoutez pas vous-même le répertoire de l'EXE — vous obtiendrez `EXEDIR\EXEDIR\Plugins\X` et vos écritures de config atterriront en dehors du dossier du plugin.
6. **`ctx()` renvoie `const Context*`.** Les méthodes mutantes comme `EventsService::Subscribe` nécessitent un `const_cast`. C'est intentionnel — les services qui ne mutent pas devraient être impossibles à muter par accident.
7. **`ImGui::SetCurrentContext` est par DLL.** Appelez-le à chaque point d'entrée qui dessine (`OnEnable`, `DrawUI`, `DrawSettings`) car la DLL du plugin a son propre état ImGui par défaut. Depuis POEFixer 366, l'hôte lie aussi le contexte pour vous, juste avant chaque `DrawUI` et `DrawSettings` (l'export `PluginSDK_BindImGui` que `POEFIXER_PLUGIN_INFO` émet ; recompilez avec le SDK actuel pour l'obtenir). Avec **Menu dans une fenêtre séparée** activé, `DrawUI` (l'overlay en jeu) et `DrawSettings` (la fenêtre du menu) s'exécutent dans **deux contextes ImGui différents**, chacun une fois par frame de l'hôte : ne comparez jamais les valeurs de `ImGui::GetFrameCount()` / `GetTime()` et ne conservez aucun `ImGuiID` ni pointeur de fenêtre entre les deux, et n'utilisez jamais `io.DisplaySize` dans `DrawSettings` comme taille du jeu — utilisez `ctx()->Game.GetScreenSize()`. Un plugin compilé avant 366 n'est jamais lié de nouveau : avec **Menu dans une fenêtre séparée** activé, son `DrawUI` n'est pas appelé tant que l'overlay en jeu est actif (son onglet le signale) ; recompilez-le donc avec le SDK actuel.
8. **Les helpers de commodité relisent le composant à chaque appel.** `GetHealthPercent(addr)` effectue un `ReadLife(addr)` frais en interne. Si vous avez déjà la structure `Life` d'un appel précédent, accédez directement à ses champs au lieu de cela.

---

## 23. Référence rapide des services

Résumé en une ligne de chaque méthode publique sur chaque service. Utilisez les sections de prose ci-dessus pour les signatures de types complètes et les notes d'utilisation.

### GameService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `GetSnapshot()` | `Snapshot` | Vue complète par frame, incluant `Entities` |
| `GetSnapshot(entityType)` | `Snapshot` | Filtre `Entities` par `EntityType` avant la conversion ; les autres champs du snapshot restent renseignés |
| `GetState()` | `GameState` | Enum : `InGame`, `Login`, `Loading`, … |
| `IsAttached()` | `bool` | Processus du jeu attaché |
| `IsInGame()` | `bool` | State == InGame |
| `IsForeground()` | `bool` | La fenêtre du jeu ou celle de la superposition POEFixer a le focus |
| `IsMenuVisible()` | `bool` | Le menu propre à POEFixer est affiché |
| `IsOverlayMode()` | `bool` | L'hôte est en superposition (transparent au clic) |
| `GetProcessId()` | `DWORD` | PID du jeu |
| `GetGameWindow()` | `HWND` | Handle de la fenêtre du jeu |
| `GetScreenSize()` | `ScreenSize` | Flottants `{Width, Height}` |
| `GetGold()` | `int` | Compteur d'or du personnage (`0` quand pas en jeu) |
| `GetAreaId()` | `std::string` | Id WorldArea brut de la zone courante (porte le numéro d'étage des Sekhemas) |
| `GetHiveblood(out)` | `bool` | Ressource de l'arbre Genesis (Hiveblood) → `out` ; `false` sur les hôtes plus anciens / pas en jeu |
| `GetAreaMods()` | `std::vector<AreaMod>` | Lignes du panneau d'informations de zone de la carte courante, `{statRowIndex, value, text, statId}` ; identifier par `statId` (Id Stats.dat, vide sur les hôtes plus anciens) ; voir §6 |
| `IsHostAutomationActive()` / `HasHostAutomationFlag()` | `bool` | Le verrou d'automatisation de l'hôte est tenu : suspendez vos propres entrées (desktop 365+) ; voir §6 |
| `EnumerateStashObjects()` / `HasStashObjects()` | `std::optional<std::vector<StashObject>>` | Objets de réserve et de réserve de guilde de la zone, rang 2 en premier ; nécessite `EntityScan::StashObjects` ; voir §6 |
| `EnumerateStashTabs(domain)` / `HasStashTabs()` | `StashTabList` | Onglets du panneau de réserve personnelle / de guilde ouvert : noms, rectangles, onglet sélectionné ; voir §6 |

### EntitiesService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `Enumerate(cb)` | — | Visiter chaque entité proche (renvoyer `false` pour arrêter) |
| `GetPlayer()` | `Entity` | L'entité du joueur local |
| `FindById(id)` | `std::optional<Entity>` | Recherche par id d'entité |
| `GetWorldItemInner(addr)` | `std::optional<Entity>` | Entité interne d'item pour un conteneur WorldItem (items au sol) |
| `Watch(id)` | — | Marquer un id d'entité pour `IsWatched` ; n'épingle rien (§7) |
| `Unwatch(id)` | — | Retirer la marque |
| `IsWatched(id)` | `bool` | L'hôte a vu l'entité marquée active ; reste `true` après son départ |
| `GetWatchedComponents(id)` | `std::optional<ComponentAddresses>` | Adresses des composants de toute entité de la liste actuelle, surveillée ou non ; `nullopt` quand elle n'y est pas |

### ComponentsService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `ReadLife / ReadRender / ReadPositioned / ReadTargetable / ReadChest / ReadShrine / ReadStack / ReadCharges / ReadPlayer / ReadAnimated / ReadTransitionable / ReadTriggerableBlockage / ReadMinimapIcon / ReadStateMachine / ReadBase / ReadMods / ReadStats / ReadBuffs / ReadActor / ReadNpc / ReadDiesAfterTime` | Structure de composant | 21 lecteurs, un par type de composant |
| `EnumerateBuffs(addr)` | `std::vector<Buff>` | Buffs actifs sur l'entité |
| `EnumerateActiveSkills(addr)` | `std::vector<ActiveSkill>` | Compétences depuis un composant `Actor` (voir §7 pour le tableau des champs ActiveSkill) |
| `EnumerateSkillStats(skillDetailsAddr)` | `std::vector<SkillStatEntry>` | Sets de stats évaluées d'UNE compétence (`{SetIndex, StatId, Value}`, `StatId` = ligne Stats.dat + 1) — le set 0 est le contexte courant, incl. le DPS du panneau de compétences (691, ×100) ; voir §7 |
| `EnumerateStats(addr)` | `std::vector<StatEntry>` | Stats provenant d'items + buffs |
| `EnumerateItemMods(addr)` | `std::vector<Mod>` | Mods accessibles depuis un composant `Mods` |
| `EnumerateMonsterMods(ompAddr)` | `std::vector<MonsterMod>` | Mods de monstre depuis un composant `ObjectMagicProperties` (`Components.OMP`) — `Id` / `Name` / `Metadata` + `Hash16` / `Hash32` ; détection dès l'apparition, avant tout buff |
| `ReadGroundEffect(entityAddr)` | `GroundEffect` | Type + rayon d'un effet au sol depuis une entité `VisibleServerGroundEffect` — passez l'adresse de l'ENTITÉ ; faites correspondre sur `TypeId` (`ShockedGround`/`IgnitedGround`/…). Distingue les effets qui partagent un même chemin d'entité |
| `GetHealthPercent / GetEsPercent / GetManaPercent` | `float` | Helpers de commodité en % |
| `IsAlive(addr)` | `bool` | Santé > 0 |
| `GetItemRarity(addr)` | `int` | Rareté depuis un composant `Mods` |
| `IsItemIdentified(addr)` | `bool` | Indicateur d'identification |
| `GetStackCount(addr)` | `int` | Nombre actuel dans la pile |
| `IsChestOpened(addr)` | `bool` | Indicateur de coffre ouvert |
| `GetPlayerName(addr)` | `std::string` | Nom du joueur depuis un composant `Player` |
| `GetWorldPosition(renderAddr, x, y, z)` | `bool` | Accesseur de commodité pour les coords monde |

### InventoryService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `Scan(inventoryId)` | — | Déclencher un nouveau scan côté hôte (`-1` = tous) |
| `Get(inventoryId)` | `Inventory` | Un inventaire, items déjà peuplés |
| `GetItems(inventoryId)` | `std::vector<InventoryItem>` | Items uniquement |
| `GetAll()` | `std::vector<Inventory>` | Tous les inventaires scannés |
| `GetName(inventoryId)` | `const char*` | Nom de l'inventaire (`"MainInventory1"`, `"Cursor1"`, …) ; `"Inventory_<id>"` pour un id sans nom propre, comme un onglet de coffre |
| `ReadItemRarity(addr)` | `int` | Rareté par entité (résout automatiquement les conteneurs WorldItem) |
| `ReadItemStackCount(addr)` | `int` | Pile par entité (résout automatiquement les conteneurs WorldItem) |
| `ReadItemBaseTypeName(addr)` | `std::string` | Type de base (UTF-8 localisé), résout automatiquement les conteneurs WorldItem |
| `ReadItemUniqueName(addr)` | `std::string` | Nom d'unique, en anglais dans toutes les langues du jeu (aussi le nom aléatoire d'un rare identifié), résout automatiquement les conteneurs WorldItem |
| `ReadItemPath(addr)` | `std::string` | Chemin `Metadata/Items/...`, résout automatiquement les conteneurs WorldItem |
| `ReadItemMods(addr)` | `ItemMods` | Indicateurs de résumé + 5 vecteurs de mods par type, résout automatiquement les conteneurs WorldItem |
| `FormatStat(statKey, v0, v1)` | `std::string` | Texte en style in-game pour une clé de stat + valeur(s) via le formateur `.csd` de l'hôte ; vide tant que les descriptions ne sont pas chargées |
| `FormatStatLocalized(statKey, v0, v1, language)` | `std::string` | Le même texte dans une langue du jeu (`"Korean"`, `"ru"`, ...), UTF-8 ; le 5e argument facultatif `bool* pending` est positionné pendant le chargement de cette langue (redemandez plus tard) ; vide pour une langue inconnue ou sur un hôte antérieur à 347 |
| `ReadItemBaseStats(addr)` | `ItemBaseStats` | Valeurs défensives de base (Energy Shield calculé ; Ward/Armour/Evasion de base) ; `Valid` faux sans composant Armour ; résout automatiquement les conteneurs WorldItem |
| `ReadItemAggregatedStats(addr)` | `std::vector<std::pair<int,int>>` | `{statId, value}` agrégés (waystone Item Rarity 8103 / Pack Size 8104 / Monster Rarity 8105 / Monster Effectiveness 8106 / Waystone Drop Chance 8107) ; résout automatiquement les conteneurs WorldItem |
| `ScanMerchantTabs()` | — | Garder publié chaque onglet de marchand chargé (`10100+`) : `Scan(PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST)` puis `Scan(-1)` ; toutes les 250–1000 ms tant que vous les affichez (desktop 395+, §8) |
| `HasItemListing()` / `ReadItemListing(addr)` | `bool` / `ItemListing` | L'annonce d'un item : sa note, le prix qu'elle contient (type, montant, code de monnaie) et son état de verrouillage ; `Status` 1 / -1 / -2 (desktop 395+, §8) |
| `HasGrantedSkills()` / `ReadItemGrantedSkills(addr)` | `bool` / `GrantedSkillList` | Les compétences qu'un item confère : le chemin, le nom dans la langue du jeu et le niveau de chaque gemme ; `Status` = leur nombre, -1 ou -2 (desktop 395+, §8) |
| `HasUnveilOptions()` / `ReadUnveilOptions()` | `bool` / `UnveilOptionList` | Les offres de The Well of Souls à l'écran : l'Id, le HASH32 et le niveau Mods.dat de chaque offre, les valeurs tirées, le tier pour l'item de l'emplacement et cet item ; `Status` = leur nombre (0 = aucune à l'écran), -1 ou -2 (desktop 396+, §8) |

### UiService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `Read(addr)` | `UiElement` | Champs d'élément (rect, indicateurs, nombre d'enfants) |
| `GetChildren(addr)` | `std::vector<uintptr_t>` | Adresses d'éléments enfants |
| `GetChildAt(addr, index)` | `uintptr_t` | Un seul enfant par index |
| `FollowPath(root, indices, count)` | `uintptr_t` | Parcourir un chemin d'index connu |
| `IsVisible(addr)` | `bool` | Le propre indicateur de visibilité de l'élément, pas celui de ses ancêtres (§9) |
| `GetStringId(addr)` | `std::string` | Texte affiché de l'élément, UTF-8 localisé (le même champ que `GetText`) |
| `GetText(addr)` | `std::string` | Texte affiché de l'élément, UTF-8 localisé |
| `ComputeScreenRect(addr, x, y, w, h)` | `bool` | Rect espace-écran final |
| `GetGameUiRoot()` | `uintptr_t` | Racine de l'UI en jeu |
| `GetUiRoot()` | `uintptr_t` | Racine UI de niveau supérieur |
| `GetCullValue()` | `int` | Seuil de cull UI de l'hôte |
| `FindPanelByStringId(parent, stringId)` | `uintptr_t` | Le premier enfant direct de `parent` dont le texte affiché est égal à `stringId` |
| `GetControlName(addr)` / `HasControlNames()` | `std::string` | Nom de contrôle indépendant de la langue, `""` s'il n'y en a pas (desktop 365+) ; voir §9 |
| `FindElements(root, text, match, maxDepth, visibleOnly, maxResults)` / `HasFindElements()` | `std::vector<uintptr_t>` | Recherche bornée en largeur d'abord par nom de contrôle, préfixe ou texte localisé ; voir §9 |

### RenderService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `WorldToScreen(wx, wy, wz, sx, sy)` | `bool` | Projection en perspective |
| `GridToLargeMap(gx, gy, worldZ, sx, sy)` | `bool` | Projeter sur la superposition grande carte |
| `GridToMiniMap(gx, gy, worldZ, sx, sy)` | `bool` | Projeter sur la minimap |
| `GetLargeMapTransform()` | `MapTransform` | Transformation pré-multipliée pour calculs par lots |
| `GetMiniMapTransform()` | `MapTransform` | Idem, pour la minimap |

### TerrainService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `GetWalkableGrid()` | `WalkableGridHandle` | Handle RAII vers le bitmap walkable 4 bits par tuile |
| `GetHeightGrid()` | `HeightGridHandle` | Handle RAII vers les hauteurs de terrain par tuile |
| `IsWalkable(gx, gy)` | `bool` | Une cellule de la grille walkable compactée ; les hôtes sans `GetAreaRooms` lisent le mauvais octet (décodez `GetWalkableGrid()` sur ces hôtes) |
| `GetTerrainHeight(gx, gy)` | `float` | Z espace-monde |
| `GetWorldToGridConvertor()` | `float` | Facteur de conversion monde → grille |
| `EnumerateTgtLocations(cb)` | — | Visiter chaque instance TGT dans la zone actuelle |
| `GetAreaRooms()` | `AreaRooms` | Les salles générées de la zone telles que le radar les confronte : chemin `.arm`, limites en tuiles, centre sur la grille ; `{Supported, Ready, Revision, Rooms}` ; voir §11 |
| `GetAreaRoomsRevision(&ready)` | `uint64_t` | Révision de la liste des salles courante, `0` tant qu'elle n'est pas prête ; une valeur non nulle n'est jamais réutilisée pour une autre liste ; vérification peu coûteuse avant `GetAreaRooms()` |
| `AreaRoom::Matches(pattern)` | `bool` | La règle `RoomPattern` du radar : nom entier, casse ASCII ignorée, `*` uniquement |

### MemoryService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `Read(addr, buf, size)` | `bool` | RPM brut |
| `ReadString(addr)` | `std::string` | Chaîne étroite null-terminée |
| `ReadWString(addr)` | `std::wstring` | Chaîne large null-terminée |
| `ReadStdWString(addr)` | `std::wstring` | Lit un conteneur `std::wstring` côté jeu (gère SSO) |
| `ReadStdVector(addr, elemSize, maxElems)` | `std::vector<uint8_t>` | Octets bruts ; réinterpréter selon votre type |
| `GetBaseAddress()` | `uintptr_t` | Base du module du jeu |
| `GetModuleSize()` | `uintptr_t` | Taille du module du jeu |
| `GetPatternAddress(name)` | `uintptr_t` | Recherche de pattern nommé |

### LogService
| Méthode | Objectif |
|---|---|
| `Debug / Info / Warn / Error(msg)` | Émettre au niveau correspondant |
| `Log(level, msg)` | Chaîne de niveau personnalisé |

### EventsService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `Subscribe(kind, cb)` | `Token` | Dispatch générique |
| `OnAreaChange / OnFrame / OnGameAttached / OnGameDetached(cb)` | `Token` | Helpers d'abonnement en une ligne |
| `Unsubscribe(token)` | — | Mettre fin à un abonnement ; désactiver le plugin le rend seulement muet, le décharger y met fin (§12) |

### OverlayService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `SetIncludeSleepingEntities(enable)` | — | Recevoir les entités `EntityState::Useless` dans `EntitiesService.Enumerate` (opt-in) |
| `SetWantsOverlayInput(enable)` | — | Demander à la superposition de capturer les clics souris au lieu d'être transparente aux clics |
| `SetEntityScanFlags(flags)` / `HasEntityScanFlags()` | — | Élargir le scan d'entités de l'hôte (`EntityScan::IncludeSleeping`, `EntityScan::StashObjects`) ; desktop 365+ |
| `HasInfoWindows()` ; `PluginSDK::InfoWindow` (`PluginInfoWindow.h`) | — | Une fenêtre d'information avec le menu en roue dentée de l'hôte (verrouiller, sortir du jeu, réinitialiser la position, fermer) et des positions mémorisées par l'hôte ; desktop 366+ |

Toutes sont idempotentes, par plugin, agrégées par OU avec l'hôte + les autres plugins, et automatiquement annulées lors de Disable/Unload. Voir la section 13 pour le modèle complet (y compris la mise en garde sur la liste de dessin en arrière-plan pour les plugins de sélection de carte).

### FlasksService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `GetFlask(slot)` | `std::optional<Flask>` | Fiole de vie/mana par emplacement de ceinture (0=vie, 1=mana) ; `nullopt` hors plage ou pas en jeu |
| `GetCharm(slot)` | `std::optional<Charm>` | Charme par emplacement de ceinture (0..2) ; `nullopt` hors plage ou pas en jeu |
| `AllFlasks()` | `std::vector<Flask>` | Tous les emplacements de fioles, y compris vides (entrées `FlaskSlotCount()`) |
| `AllCharms()` | `std::vector<Charm>` | Tous les emplacements de charmes, y compris vides (entrées `CharmSlotCount()`) |
| `FlaskSlotCount()` | `int32_t` | Nombre d'emplacements de fioles (2 sur POE2) |
| `CharmSlotCount()` | `int32_t` | Nombre d'emplacements de charmes (3 sur POE2) |

Voir la section 8 (« Fioles & charmes ») pour les tableaux de champs `Flask` / `Charm` et la limitation `PerUseEffective`.

### PricesService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `LookupPrice(name)` | `PriceResult` | Recherche de prix côté hôte par nom d'affichage (`found`, `chaos`, `divine`, `exalt`, `category`) |
| `LookupPriceByItem(item, &englishName)` | `PriceResult` | Prix par identité d'item (rareté, nom unique, chemin de base), identique dans toutes les langues du jeu ; `englishName` (facultatif) reçoit le nom anglais par lequel il a été recherché ; `found == false` et `""` sur un hôte antérieur à 371 ; voir §14 |
| `CanLookupByItem()` | `bool` | L'hôte tarifie les items par identité (desktop 371+) |
| `GetRates()` | `PriceRates` | Taux de conversion Divine / Exalted → Chaos |
| `GetStatus()` | `PriceStatus` | Indicateur `loaded` + comptages par catégorie (`catsOk` / `catsPending` / `catsFailed`) |
| `GetRevision()` | `uint64_t` | Révision de l'instantané des prix, de la sélection et des remplacements ; invalidez les caches de prix et d'étiquettes rendues quand une révision non nulle change, même si les taux de conversion restent identiques. Renvoie `0` quand un hôte plus ancien ne fournit pas le callback facultatif. |

### RuneshapeService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `Runeshapes()` | `std::vector<Runeshape>` | Tous les dispositifs Expedition2Encounter résolus (id, couleur, ancre, `bestIndex`) |
| `Rewards(entityId)` | `std::vector<RuneshapeReward>` | Emplacements de récompenses par dispositif, chacun tarifé via le service Prices |

### AtlasService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Adresse du panneau d'atlas ; `0` = absent |
| `Nodes(detail)` | `std::vector<AtlasNode>` | Tous les nœuds de l'atlas (coordonnées de grille, `marker`, `mapState`) |
| `Connections()` | `std::vector<AtlasConnection>` | Adjacence par ancre (dépend du viewport) |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `0` = cartes révélées de la ligne Rite, `1` = ancres choisies |
| `GetLineSeed()` | `uint32_t` | Seed de sélection des récompenses Rite (`0` = aucun) |
| `Weights()` | `std::vector<AtlasWeight>` | Lignes de poids d'éligibilité brutes (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | Nom affiché du nœud (`""` si non résolu) |

### SekhemaService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Panneau du trial résolu par l'hôte ; `0` = absent |
| `ProbeFloor(uiAddress)` | `int` | Nombre de couches du FloorData (`0` = pas un étage de trial) ; préfiltre peu coûteux |
| `GetFloor(panel)` | `SekhemaFloor` | En-tête d'étage (`layerCount`, `roomCounts`, `choices`, `counter`) |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | Graphe statique des salles dans l'ordre `(layer, index)` |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | Lignes de FK de contenu par salle (`rowId` / `rowName`) |
| `GetRoomUsedFlag(sm)` | `int` | `1`=utilisée, `0`=active, `-1`=illisible |
| `GetStateMachineValue(sm, i, out)` | `bool` | Une valeur de shared-state (ordre de définition) |
| `GetUiStringId(uiAddress)` | `std::string` | Le texte affiché de l'élément, comme `Ui.GetText`, coupé à 255 octets |

### GamepadService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `IsSupported()` | `bool` | L'hôte propose la sortie manette aux plugins (desktop 366+) |
| `RequestOutput(enable)` | `bool` | Demander ou retirer la sortie manette (un retrait relâche ce que ce plugin maintient) ; `false` sur un hôte plus ancien, pour un plugin qui n'est pas activé, ou quand aucun des 16 emplacements de sortie n'est libre |
| `Pulse(button, holdMs = 100, holdLeftTrigger = false)` | `GamepadPulseResult` | Appuyer sur un bouton pendant 100–9950 ms : `Admitted`, `Refused`, `NotRequested`, `HostAutomation`, `NotEnabled`, `BadArgument`, `Unsupported` |
| `Cancel()` | — | Relâcher tous les boutons que les pressions de ce plugin maintiennent encore (jamais ceux de quelqu'un d'autre) |
| `GetState()` | `GamepadState` | `Status`, `Port`, `ControllerUi`, `Requested`, `Ready()` |

La demande est propre à chaque plugin et abandonnée lors de Disable/Unload. Voir la section 13 (« Sortie manette ») pour les règles.

### LanguageService
| Méthode | Renvoie | Objectif |
|---|---|---|
| `IsSupported()` | `bool` | L'hôte répond pour la langue du programme et du jeu, les textes du kit et les révisions des données de jeu (desktop 371+) |
| `UiLanguage(&revision)` | `std::string` | La langue du programme sous forme de code de programme (`en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW`) ; `revision` (facultatif) change chaque fois que l'hôte charge une langue ; `"en"` et `0` sur un hôte plus ancien |
| `GameLanguage()` | `GameLanguageInfo` | La langue du client de jeu : `gameCode` (`en`, `ru`, `pt-BR`, `zh-TW`, `ko-KR`, ...), `csdName` (`English`, `Russian`, ... : l'argument de langue de `FormatStatLocalized`), `revision` (ne change que lorsqu'elle change), `known` (`false` et anglais sur un hôte plus ancien) |
| `GameString(id, gameCode = nullptr)` | `std::string` | Le texte d'interface propre au jeu (ClientStrings) pour `id` dans une langue du jeu (`nullptr` = la langue actuelle) ; `""` si inconnu ou sur un hôte plus ancien |
| `GameDataRevision(group)` | `uint64_t` | Génération d'un groupe de données de jeu installé (`PSDK_GAMEDATA_GROUP_RADAR_ICONS`, `PSDK_GAMEDATA_GROUP_DAT_SCHEMA`) : rechargez ce que vous en avez dérivé quand elle change ; `0` = pas encore de données, un groupe inconnu ou un hôte plus ancien |
| `HostText(key)` | `std::string` | Le texte de l'hôte pour une clé `plugin_kit_*` dans la langue du programme (les libellés que `PluginUi.h` dessine lui-même) ; `""` pour toute autre clé ou sur un hôte plus ancien |

Les textes propres à votre plugin passent par `PluginSDK::I18n::Tr` / `TrF` / `TrId` / `Language()` / `Revision()` (`PluginI18n.h`). Voir la section 5 (« Langue du programme et du jeu », « Localisation »).

---

## 24. Versionnage

`PluginAbi.h` définit :

```cpp
constexpr int PLUGIN_SDK_VERSION = 6;
```

Avant `CreatePlugin`, l'hôte compare le `sdk_version` de votre bloc d'informations (`PluginSDK_GetInfo`, §26) à sa propre `PLUGIN_SDK_VERSION` ; en cas d'écart, le plugin est refusé. `GetSDKVersion()` est une aide de la classe de base que l'hôte n'appelle pas.

La version du SDK n'est pas la version de votre plugin. La version `X.Y.Z` propre au plugin se trouve dans `POEFIXER_PLUGIN_INFO` et pilote les mises à jour (§26, §28) ; `PluginSDK_GetInfo` indique aussi les versions du SDK et d'ImGui avec lesquelles la DLL a été compilée, et l'hôte vérifie les deux avant `CreatePlugin`.

L'hôte vérifie également `HostAbi::version` et `HostAbi::size_bytes` à l'intérieur de `PluginSDK_AttachHost` (défini inline par `PluginSDK.h` lorsque `PLUGIN_EXPORTS` est défini). Si l'un ou l'autre champ ne s'accorde pas avec ce contre quoi le plugin a été construit, `ctx()` est non-fonctionnel. L'accesseur de la classe de base `HostCompatible()` renvoie false dans ce cas, et tout plugin qui veut être poli devrait refuser d'agir :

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

## 25. Exemples de plugins

Quatre plugins sont conçus pour être lus comme de la documentation :

- **[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)** — vitrine à large surface. Un plugin qui touche presque chaque service, organisé en 11 sous-fichiers `examples/Example*.h` (Area & Vitals, Buffs, Entities, Inventory, Memory, UI Explorer, Component Reader, Render, Terrain, Events, Log) plus une bannière de résumé de couverture. Lisez ceci lorsque vous voulez voir comment un service est *utilisé*, en contexte.

- **[`Plugins/Radar/`](https://github.com/POEFixer/Radar)** — exemple ciblé du monde réel. ~200 lignes. Une superposition radar construite entièrement sur le SDK public — pas d'offsets, pas de lectures mémoire brutes. Rend la carte walkable plus des points par entité via `Render.GridToLargeMap`. Lisez ceci lorsque vous voulez voir le *minimum* de code pour un résultat particulier.

- **[`Plugins/FarmCounter/`](https://github.com/POEFixer/FarmCounter)** — suivi des sessions de farm. Cartes jouées, valeur du butin via `ctx()->Prices`, modificateurs de zone via `ctx()->Game.GetAreaMods`, instantanés d'inventaire, un historique SQLite embarqué et un overlay. Montre comment livrer de la persistance et un overlay dans une seule DLL.

- **[`Plugins/NinjaPricer/`](https://github.com/POEFixer/NinjaPricer)** — superposition de prix des objets. Évalue les objets de l'inventaire et au sol via le service de prix partagé de l'hôte (`ctx()->Prices`, §14), sans code réseau propre, avec en plus une fenêtre de récompenses par Runeshape (`ctx()->Runeshape`, §15). Montre l'itération d'inventaire et la tarification bâties sur les services de données de l'hôte dans un cas réel.

Chaque plugin officiel est un dépôt public sur [github.com/POEFixer](https://github.com/POEFixer) ; la liste à jour se trouve dans le catalogue de plugins ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)).

---

## 26. Informations du plugin et versions (obligatoire)

Chaque plugin se décrit une seule fois avec `POEFIXER_PLUGIN_INFO`. La macro émet la fonction exportée `PluginSDK_GetInfo`, que POEFixer appelle **avant** `CreatePlugin`. Une DLL qui ne l'a pas n'est pas chargée.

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

Écrivez-la exactement une fois par plugin, dans la portée globale d'un seul `.cpp`, après avoir inclus `PluginSDK.h` et `imgui.h`. Uniquement des littéraux de chaîne, un argument par ligne : les outils de publication lisent la macro dans le source.

| Champ | Signification |
|---|---|
| id | Nom du dossier = nom de la DLL (`Plugins/FarmCounter/FarmCounter.dll`). 1 à 64 caractères parmi `A-Z a-z 0-9 _`. Un id différent du nom du dossier se charge quand même, avec un avertissement. |
| nom affiché | UTF-8. Affiché comme titre de l'onglet du plugin, dans le Gestionnaire de plugins et dans le catalogue de plugins. Utilisez des mots normaux avec des espaces (`"Farm Counter"`) ; `GetName()` reste le nom interne. |
| version | `X.Y.Z` : X a 1 à 3 chiffres sans zéro initial, Y et Z exactement un chiffre chacun. Ni préfixe ni suffixe (`1.0.0`, pas `v1.0.0` ni `1.0.0-beta`). |
| auteur | UTF-8, affiché dans le Gestionnaire de plugins. |
| description | Une phrase courte (200 octets au plus) qui dit au joueur ce que le plugin lui apporte. Affichée dans le Gestionnaire de plugins et le catalogue. |

**Numéros de version.** Chaque publication augmente le dernier chiffre de un, et un 9 donne une retenue : `1.0.8` → `1.0.9` → `1.1.0`, `1.9.9` → `2.0.0`. POEFixer ne propose une mise à jour que si la version publiée est supérieure à la version installée : chaque publication a donc besoin d'un nouveau numéro.

La macro vérifie l'id, le format de version et la longueur de la description à la compilation (`static_assert`) : une valeur incorrecte fait échouer la compilation avec un message lisible. Le plugin peut lire son propre bloc, par exemple pour afficher sa version : `PluginSDK_GetInfo()->version`.

**Ce que POEFixer refuse.** L'hôte lit le bloc avant `CreatePlugin` et ne charge pas la DLL lorsque :

- la DLL n'a pas de `PluginSDK_GetInfo` (elle a été compilée pour un POEFixer antérieur à 364) ;
- le bloc est endommagé, ou sa lecture plante ;
- `sdk_version` diffère du `PLUGIN_SDK_VERSION` de l'hôte ;
- `imgui_version_num` diffère du `IMGUI_VERSION_NUM` de l'hôte ;
- la version ou l'id enfreint les règles ci-dessus.

Un plugin refusé reste dans la liste avec la raison, et son onglet comme le Gestionnaire de plugins proposent la mise à jour. La vérification d'ImGui existe parce qu'un plugin compile sa propre copie de Dear ImGui (§3) mais dessine dans le contexte ImGui de l'hôte. Les structures du contexte changent d'une version d'ImGui à l'autre : un plugin compilé avec une autre version corromprait l'état de l'interface de l'hôte ou ferait planter l'overlay.

**Après `CreatePlugin`**, l'hôte refuse un plugin dont les réponses ne peuvent pas venir de ce SDK : `CreatePlugin` ne renvoie aucun objet utilisable, `PluginSDK_AttachHost` ou `GetName()` plante, ou `GetName()` renvoie autre chose qu'un texte lisible d'au plus 256 octets sans caractère de contrôle (un pointeur nul est accepté : le nom du dossier est alors utilisé). C'est ce que fait une DLL compilée avec un compilateur dont l'ABI C++ diffère de celle de Visual C++ (MinGW / GCC, clang en mode GNU) ou avec un `PluginSDK.h` modifié. L'hôte n'appelle plus ce plugin et garde sa DLL chargée jusqu'à la fin du programme : une mise à jour de celui-ci prend donc effet au démarrage suivant. Compilez avec Visual C++ (v143, x64) et les en-têtes du SDK non modifiés.

**Un plugin qui arrête le programme pendant son chargement** (un plantage qu'aucun gestionnaire d'exceptions n'intercepte, comme un tas corrompu, ou une sortie du programme depuis le code du plugin pendant `DllMain`, `CreatePlugin` ou l'`OnEnable` d'un démarrage) est ignoré au démarrage suivant. L'utilisateur en voit la raison dans son onglet et peut le charger à nouveau ; une nouvelle version de la DLL est de nouveau chargée d'elle-même.

**Un plugin qui fait planter ou figer le programme en cours d'exécution** est nommé et mémorisé (POEFixer 415+). Lorsque la première frame d'un plantage après le code de Windows et du runtime C++ se trouve dans votre DLL (sur n'importe quel thread, y compris les vôtres : par exemple une exception qui sort de l'un de vos callbacks ou threads), ou que le programme cesse de répondre dans votre callback de frame (`Events.Subscribe` avec `Frame`) ou votre `DrawUI`, le démarrage suivant l'impute à votre plugin. La première fois en 7 jours, l'utilisateur est prévenu une fois. La deuxième fois en 7 jours, le programme démarre sans votre plugin (le choix de l'utilisateur de l'utiliser est conservé) jusqu'à ce que l'utilisateur clique sur **Réactiver** dans son onglet ; ensuite, seul un nouveau plantage ou blocage l'arrête lors d'un démarrage ultérieur. Une nouvelle build de votre DLL (une mise à jour) remet le compte à zéro, et une semaine sans incident l'efface. Les plugins du catalogue du programme suivent la même règle. Attrapez donc toute exception dans vos propres threads et callbacks, n'en laissez jamais une sortir d'un thread ou d'un callback Windows, et gardez les callbacks de frame et `DrawUI` courts.

---

## 27. Kit d'interface pour plugins (`PluginUi.h`)

`POEFixer/plugin_sdk/PluginUi.h` donne aux réglages d'un plugin le même aspect que les onglets de POEFixer (Health Bars, Atlas). Il tient en un seul en-tête et ne dépend que de `imgui.h` et de `PluginI18n.h`. Les couleurs viennent du style ImGui courant, que l'hôte remplit à partir du thème de l'utilisateur : un plugin suit donc chaque thème sans le nommer. Passez vos propres textes par `I18n::Tr` (§5, « Localisation ») ; les quelques libellés propres au kit suivent déjà la langue du programme.

| Fonction | Ce qu'elle apporte |
|---|---|
| `BeginCard(id)` / `EndCard()` | Une carte encadrée par section, avec une marge intérieure pour que rien ne touche un bord |
| `Heading(icon, title, help)` | Titre de section dans la couleur d'accent au-dessus d'un séparateur (`icon` peut valoir `nullptr`); le paramètre facultatif `help` place un `?` avec l'explication longue juste après le titre, dans un espace avant la ligne |
| `Hint(text)` | Une ligne d'explication secondaire, renvoyée à la ligne |
| `Tip(text)`, `HelpMarker(text)` | Info-bulle multiligne renvoyée à la ligne pour le dernier élément (même désactivé) ; un marqueur `?` à côté d'un contrôle avec l'explication longue (pour un titre de section, utilisez le `help` de `Heading`) |
| `Check(label, id, &value, tip)` | Case à cocher avec un `###id` stable et une info-bulle |
| `LabelColumn`, `Row(label)`, `RowNoWidth(label)` | Une colonne de libellés mesurée par bloc de lignes « libellé à gauche » ; `Row` fixe aussi une largeur de contrôle raisonnable |
| `SliderIntRow`, `SliderFloatRow` | Libellé, curseur borné et info-bulle en un appel |
| `SubtleButton`, `ButtonWidth`, `AlignRight` | Bouton secondaire discret, largeur de bouton mesurée, alignement à droite |
| `Swatch`, `Combo`, `InputString`, `InputStringMultiline` | Pastille de couleur, liste déroulante aux ids d'éléments stables, champs texte pour `std::string` |
| `ConfirmPopup(id, text)` | Petite confirmation non modale (ouverte avec `ImGui::OpenPopup(id)`) |
| `StatusPill(text, color)` | Petite pastille d'état arrondie (« Live », « Off ») |
| `HotkeyCapture(id, &vk, tip)`, `KeyName(vk)` | Bouton d'affectation de touche : cliquez-le, puis appuyez sur une touche ou un bouton de souris (droit, milieu, 4, 5) ; Échap annule, **Clear** retire l'affectation. Stocke un code de touche virtuelle Windows |
| `Disclosure(label, id, open)` | Ligne dépliable discrète qui reste dans une carte (sans `TreePop`) |
| `BeginDiagnostics(tip, id)` / `EndDiagnostics()` | La section Diagnostics du plugin : une carte à part dont l'unique ligne (icône d'insecte, **Diagnostics**) l'ouvre. Dessinez le contenu et n'appelez `EndDiagnostics()` que si la fonction a renvoyé `true` ; sur `false`, la carte est déjà fermée |
| `IsCapturingHotkey()`, `IsWaitingForKey()` | `IsCapturingHotkey()` est vrai pendant l'attribution d'une touche et jusqu'au relâchement de la touche attribuée : suspendez vos propres raccourcis pendant ce temps. `IsWaitingForKey()` n'est vrai que tant que le bouton attend une touche |
| `WideEnoughForTwoColumns()` | Indique si deux colonnes tiennent encore |
| `TextOutlined`, `Panel`, `PanelPadding`, `SnapPx` | Dessin d'overlay en jeu : texte aligné sur les pixels avec un contour sombre, le panneau translucide standard |

Une carte de réglages :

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

Règles de mise en page :

1. **Cartes.** Une carte par section, `ImGui::Spacing()` entre les cartes. Aucun texte, champ ou bouton ne touche le bord de l'onglet, d'une fenêtre ou d'une carte.
2. **Colonne de libellés.** Les lignes « libellé à gauche » d'un bloc partagent une `LabelColumn` construite avec tous les libellés du bloc. Ne codez jamais en dur des positions ou largeurs comme `SameLine(120)` ou `PushItemWidth(80)`.
3. **Info-bulles.** Chaque contrôle dont l'effet n'est pas évident reçoit un `Tip(...)`. Les info-bulles sont renvoyées à la ligne (environ 30 em) ou coupées avec `\n`. Les détails plus longs vont derrière un `?`, pas dans le libellé : ceux d'une section dans `Heading(icon, title, help)`, ceux d'un contrôle dans `HelpMarker` (un `HelpMarker` placé après un titre atterrirait sur sa ligne).
4. **Les contrôles dépendants** sont grisés avec `ImGui::BeginDisabled()` / `EndDisabled()`, jamais masqués.
5. **Ids stables.** Utilisez `Check(label, id, ...)` ou `"Text###id"`, afin qu'un libellé modifié ne réinitialise jamais le contrôle.
6. **Deux colonnes** seulement si `WideEnoughForTwoColumns()` ; sinon empilez les cartes.
7. **Raccourcis** via `HotkeyCapture`, qui stocke un code de touche virtuelle utilisable avec `GetAsyncKeyState`.
8. **Texte d'overlay** via `TextOutlined` (lisible sur tout fond) et `Panel` pour les fonds.
9. **Pas de `ImGui::BeginPopupModal` :** l'overlay ne peut pas gérer les clics sur le fond d'une fenêtre modale. Utilisez `ConfirmPopup` ou `ImGui::BeginPopup`.
10. **Vérifiez en étroit et en grand.** Rendez la fenêtre de POEFixer étroite et essayez Font Scale de 0.8 à 1.5 : rien ne doit se chevaucher ni être coupé.
11. **Diagnostics** (essais à blanc, état du scan, ce que voit le plugin) vont en dernier, dans `BeginDiagnostics` / `EndDiagnostics`, pour avoir le même aspect dans chaque plugin.

[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) utilise le kit pour son onglet de réglages et sert de mise en page de référence.

---

## 28. Distribution et mises à jour

**Compilation.** Compilez la copie de Dear ImGui 1.93.0 fournie par le SDK dans `POEFixer/imgui/` (§3), jamais une autre copie ou version d'ImGui : l'hôte refuse un plugin compilé avec un autre `IMGUI_VERSION_NUM` (§26). Compilez en Release x64 sans informations de débogage, afin que la DLL ne contienne ni référence PDB ni chemin de dossier local.

**Publication.** Publiez chaque version comme une release GitHub :

- tag `v<version>`, le même numéro que dans `POEFIXER_PLUGIN_INFO` (`v1.2.3` pour `"1.2.3"`) ;
- un seul asset `<Name>.zip` contenant `Plugins/<Name>/<Name>.dll`, plus les fichiers d'exécution nécessaires à votre plugin sous `Plugins/<Name>/` (par exemple `Plugins/SekhemaHelper/resources/`). Rien d'autre dans le zip : une entrée hors de `Plugins/<Name>/` fait refuser tout le paquet ;
- aucun fichier PDB et aucun fichier contenant vos chemins locaux ;
- des notes de version en lignes à puces `- ` ; POEFixer les affiche sous « What's new ».

Une mise à jour ne remplace que les fichiers du zip et garde tous les autres fichiers du dossier du plugin. Ne livrez pas de fichiers que vos utilisateurs modifient (réglages, historique) : créez-les à l'exécution, pour qu'une mise à jour ne les écrase jamais.

**Comment les joueurs l'installent.**

- **Les plugins officiels** figurent dans le catalogue de plugins de POEFixer ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)). Les joueurs les installent depuis **Plugins → Plugin Manager → Available** ; le téléchargement est vérifié avec le SHA-256 du catalogue.
- **Votre propre plugin** s'installe avec **Plugins → Plugin Manager → Add from GitHub** et l'adresse de votre dépôt. Pour cela, le nom du dépôt doit être égal à l'id du plugin, la dernière release doit avoir le tag `vX.Y.Z` et son asset doit s'appeler `<Repo>.zip` (64 Mio au plus). Un id déjà présent dans le catalogue officiel ne peut pas être ajouté ainsi. Demandez aux joueurs de n'ajouter que des plugins d'auteurs en qui ils ont confiance.

POEFixer vérifie le catalogue et les dépôts ajoutés au démarrage et à l'intervalle choisi par le joueur. Il propose une mise à jour lorsque la version de la dernière release est supérieure à la version installée ; la mise à jour est téléchargée, vérifiée, et le plugin est rechargé sur place en conservant ses réglages et son état activé/désactivé. Un plugin installé depuis le Gestionnaire de plugins est activé tout de suite ; un plugin copié à la main dans `Plugins/` démarre désactivé.

---

## Instantanés d'inventaire (SDK v6, 2026-09-13)

`ctx()->Inventory.ReadSnapshot(inventoryId)` renvoie un
`PluginSDK::InventorySnapshot` cohérent :

| Champ | Signification |
| --- | --- |
| `Supported` | L'hôte fournit ce callback SDK v6 optionnel. |
| `Ready` | L'inventaire demandé dispose d'un véritable scan d'items appartenant à la zone courante de la publication retenue. |
| `ScanStamp` | Jeton opaque identifiant le scan terminé de cet inventaire ; zéro lorsqu'il n'est pas disponible. Comparez uniquement l'égalité. |
| `AreaChangeCounter` | Jeton de zone de cette publication retenue ; à comparer avec le snapshot de jeu utilisé par votre consommateur. |
| `Value` | Métadonnées de l'inventaire et copies possédées des items/chaînes issues de la même publication ; vide lorsque le résultat n'est pas prêt. |

Un résultat prêt avec `Value.Items.empty()` prouve que l'inventaire est vide.
Un résultat non lu, manquant, détaché, d'une zone périmée ou incomplet a
`Ready == false` ; ne le traitez pas comme vide. L'appel lit un cache :
`Scan(id)` reste une requête asynchrone, et des lectures répétées du même scan
terminé renvoient le même `ScanStamp`. Les consommateurs qui exigent deux scans
concordants doivent attendre deux jetons non nuls différents. N'interprétez pas
le jeton comme une horloge et n'appliquez aucune conversion d'âge.

La publication d'inventaire peut être plus récente qu'un snapshot de jeu
acquis séparément. Avant d'attribuer un scan à une carte ou à une session,
exigez que son `AreaChangeCounter` corresponde à ce snapshot de jeu. Rejetez
une discordance sans consommer son `ScanStamp`. Cette vérification s'applique
aussi aux lectures de contrôle de réinitialisation de session effectuées avant
la frame de jeu suivante.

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

L'ABI n'ajoute que `HostAbi::read_inventory_snapshot` à la fin ; le SDK vérifie
l'étendue complète de `size_bytes` avant de lire son pointeur. La version du SDK
reste 6. `InventoryAbi`, `InventoryServiceAbi` et le comportement existant de
`Get`, `GetAll`, `GetItems` et `Scan` restent inchangés. Aucun appelant ne doit
combiner une vérification de disponibilité séparée avec l'énumération héritée
pour reconstituer cette garantie.


---

[← Home](Home)
