[← Home](Home)

---

# プラグイン開発ガイド

POEFixerのプラグインは、`Plugins/<PluginName>/<PluginName>.dll`から実行時にロードされるネイティブC++ DLLです。ライブなゲーム状態の読み取り、ImGuiオーバーレイの描画、独自の設定の永続化、ホストイベントの購読が可能です。

---

## 1. 概要

プラグインSDKは3層アーキテクチャを採用しています。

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

- プラグイン作者がインクルードするヘッダーは1つだけです: `POEFixer/plugin_sdk/PluginSDK.h`。
- このヘッダーは`PluginSDK::`名前空間のすべてを宣言し、内部で`PluginAbi.h`からC ABIを取り込みます。後者の存在には言及できますが、ほとんど目にすることはありません。
- すべての`std::*`コンテナはプラグインDLLの中に存在します。ホスト境界を越えるのはPODのみです。これは、あるツールチェーンバージョンでビルドされたプラグインがホストのSTLと絡まることがないことを意味します。共有される型は整数、浮動小数点数、ポインタ、小さな構造体だけです。

SDKヘッダーは以下の場所にあります。

- `POEFixer/plugin_sdk/PluginSDK.h` — プラグイン作者が使うC++ラッパー。
- `POEFixer/plugin_sdk/PluginAbi.h` — その下にある純粋なC ABI。

リポジトリに同梱されているリファレンスプラグイン(ドキュメントとして読んでください): `Plugins/ExamplePlugin/`, `Plugins/Radar/`, `Plugins/FarmCounter/`, `Plugins/NinjaPricer/`。いずれも [github.com/POEFixer](https://github.com/POEFixer) の公開リポジトリです。

---

## 2. Hello-worldプラグイン

ロードされてホストログにメッセージを出力する最小限のプラグインです。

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

`Plugins/Hello/Hello.dll`としてビルドし、ホストを再起動して、**Plugins**の下にあるそのプラグインのタブで有効化します。`POEFIXER_PLUGIN_INFO`は必須で、これがないとPOEFixerはDLLを拒否します (§26)。

---

## 3. プロジェクトの設定

[`Plugins/ExamplePlugin/ExamplePlugin.vcxproj`](https://github.com/POEFixer/ExamplePlugin/blob/master/ExamplePlugin.vcxproj)を標準テンプレートとして使用してください。必須の設定:

- **構成タイプ:** DynamicLibrary
- **プラットフォームツールセット:** v143 (Visual Studio 2022)
- **文字セット:** Unicode
- **言語標準:** `stdcpp20`
- **ランタイムライブラリ:** `MultiThreadedDLL` (Release) / `MultiThreadedDebugDLL` (Debug)。ホストと一致させる必要があります。
- **プリプロセッサ定義:** `PLUGIN_EXPORTS;NDEBUG;_WINDOWS;_USRDLL;_CRT_SECURE_NO_WARNINGS`
- **追加のインクルードディレクトリ:** `$(SolutionDir)POEFixer`
- **出力ディレクトリ:** `$(SolutionDir)x64\Release\Plugins\<YourPlugin>\`
- **ターゲット名:** フォルダ名と一致させる必要があります (`Plugins/MyPlugin/` → `MyPlugin.dll`)

ホストは`Plugins/`内の各サブフォルダをスキャンし、`<FolderName>.dll`を探します。DLLは次の4つのシンボルをエクスポートする必要があります。

- `CreatePlugin` — ファクトリ。`PluginSDK::Plugin*`を返します。
- `DestroyPlugin` — デストラクタ。`PluginSDK::Plugin*`を受け取ります。
- `PluginSDK_AttachHost` — `Context`の配線を行います。`PluginSDK.h`内で定義されており、`PLUGIN_EXPORTS`が設定されると自動的に出力されます。
- `PluginSDK_GetInfo` — プラグインのid、表示名、バージョン、ビルドに使ったImGuiのバージョン。`POEFIXER_PLUGIN_INFO(...)`が生成します (§26)。

推奨されるソースレイアウト:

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

`Directory()`はホストEXEのディレクトリを起点とする絶対UTF-8パスを返します。自分でEXEパスを前置する必要はありません。ディレクトリ文字列は`PluginSDK::Plugin`内で値として保持されているため、ホストのコンテナ再配置やリロードサイクルを経てもライフタイムの懸念なく維持されます。

ファイルシステム操作では、`Directory()`よりも**`DirectoryPath()`**を優先してください。`DirectoryPath()`は、明示的なUTF-8→ワイド変換を経て構築された`std::filesystem::path`を返します。生の`Directory()`文字列を`std::filesystem::path`や`std::ifstream`に渡すと、システムのANSIコードページがバイト列を再解釈するため、キリル文字/CJKのユーザーフォルダ配下にインストールされたホストではパスが文字化けし、configの書き込みがプラグインフォルダの外側に着地します。`Directory()`は表示とログ用に、パスを構築したりファイルを開いたりするときは常に`DirectoryPath()`を使用してください。

すべてのプラグインは`POEFIXER_PLUGIN_INFO`より前に`POEFixer/imgui/imgui.h`をインクルードします。マクロがそのバージョンを記録します。SDKは`POEFixer/imgui/`にDear ImGui **1.93.0**を同梱しています。必ずこのコピーをコンパイルし、別のImGuiのコピーやバージョンは使わないでください。ホストは別のImGuiバージョンでビルドされたプラグインを拒否します (§26)。描画するには、次のファイルを`<ClCompile>`に追加します（ホストもこれらをリンクしますが、プラグイン側のImGuiはDLLごとに独立しています）。

```
..\..\POEFixer\imgui\imgui.cpp
..\..\POEFixer\imgui\imgui_draw.cpp
..\..\POEFixer\imgui\imgui_tables.cpp
..\..\POEFixer\imgui\imgui_widgets.cpp
```

`OnEnable`、`DrawUI`、`DrawSettings`では、ホストのImGuiコンテキストにアタッチします。コンテキストは`DrawUI`と`DrawSettings`で異なる場合があります (§22の落とし穴7を参照)。

```cpp
if (ctx()->ImGuiContext)
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
```

---

## 4. ライフサイクルフック

`PluginSDK::Plugin`は仮想基底クラスです。プラグインで以下をオーバーライドします(おおむね呼び出し順)。

| メソッド | 呼び出されるタイミング | 一般的な用途 |
|---|---|---|
| `const char* GetName() const` | 構築直後に一度 | プラグインの表示名を返す |
| `void OnEnable(bool isGameAttached)` | ユーザーがプラグインを有効化したとき(または永続化されていた場合は起動時) | 設定の読み込み、イベント購読、ImGuiコンテキストへのアタッチ |
| `void DrawSettings()` | プラグインの設定パネルが開いている間、毎フレーム | 設定用のImGuiコントロール |
| `void DrawUI()` | プラグインが有効な間、毎フレーム | ImGuiオーバーレイ描画 (ゲームオーバーレイには`ImGui::GetBackgroundDrawList()`を使用) |
| `bool WantsOverlay() const` | 毎フレームポーリング | ホストをオーバーレイ (クリックスルー) モードにしたい場合に`true`を返す |
| `void SaveSettings()` | 60秒ごと (ホストの自動保存)、無効化時、およびホストのシャットダウン時 | 設定をディスクに永続化 |
| `void OnDisable()` | ユーザーが無効化したとき、またはホストシャットダウン時 | リソース解放、イベント購読解除 |

必須なのは`GetName`のみです。それ以外は安全なデフォルト実装があります。

`CreatePlugin`の前に、ホストはプラグインの情報ブロック (§26) を読み、それがないDLLや、別のSDKまたはImGuiバージョン向けにビルドされたDLLを拒否します。 ホストは`CreatePlugin`の直後に`GetName()`の戻り値を信頼できないデータとして読みます。制御文字を含まない 256 バイト以下の読み取り可能なテキスト以外が返された場合、プラグインは拒否されます (§26)。

---

## 5. Context

`ctx()`は`const PluginSDK::Context*`を返し、18個のサービスの集合体です。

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

ひと目で各サービスの用途がわかる一覧:

| サービス | 何のために使うか |
|---|---|
| `GameService`       | スナップショット、状態フラグ、画面・ウィンドウ情報 |
| `EntitiesService`   | 列挙、IDによる検索、ライフサイクルの監視 |
| `ComponentsService` | 21個のReader + 4個のEnumerator + 約10個の便利ヘルパー |
| `InventoryService`  | スキャン、列挙、アイテムごとのMod読み取り |
| `UiService`         | ツリーウォーク、`FindPanelByStringId`、`ComputeScreenRect` |
| `RenderService`     | `WorldToScreen`、`GridTo{Large,Mini}Map`、変換 |
| `TerrainService`    | 歩行可能グリッド・高さグリッド (RAII)、TGT locations |
| `MemoryService`     | RPMプリミティブ — 上位APIが該当しない場合のみ |
| `LogService`        | `Debug` / `Info` / `Warn` / `Error` |
| `EventsService`     | `Subscribe` / `Unsubscribe` / `On{Area,Frame,Attach,Detach}` |
| `OverlayService`    | `SetIncludeSleepingEntities` / `SetWantsOverlayInput` — マップピッカー対応 |
| `FlasksService`     | ライフ/マナフラスコ + チャーム — チャージ数、`Usable`、`Active`、使用あたり、Mod数 |
| `PricesService`     | `LookupPrice` / `GetRates` / `GetStatus` — ホストが読み込むアイテム価格、全プラグイン共有 |
| `RuneshapeService`  | `Runeshapes` / `Rewards` — 解決済みのExpedition2Encounterデバイス + デバイスごとの報酬 |
| `AtlasService`      | `GetPanel` / `Nodes` / `Connections` / `Selection` / `GetLineSeed` / `Weights` — エンドゲームアトラスパネルのライブデータ |
| `SekhemaService`    | `GetPanel` / `GetFloor` / `Rooms` / `Content` / 部屋フラグの読み取り — Trial of the Sekhemasのフロアマップデータ |
| `GamepadService`    | `RequestOutput` / `Pulse` / `Cancel` / `GetState` — ゲームが読み取るコントローラーのボタンを押す (desktop 366+、§13) |
| `LanguageService`   | `UiLanguage` / `GameLanguage` / `GameString` / `GameDataRevision` — プログラムの言語とゲーム言語 (desktop 371+、下記) |

`ctx()`はホストが`OnEnable`を呼んだ瞬間から`OnDisable`が戻るまで有効です。ホットリロードやDLLアンロード境界をまたいで`ctx()`をキャッシュしないでください。

### プログラムの言語とゲーム言語 (`ctx()->Lang`)

POEFixerは2つの言語を扱い (desktop 371+)、プラグインはそれぞれを本来の場所で追従します:

- **プログラムの言語** (**Configuration → Settings → Language**) は、POEFixerのメニューの言語です。プラグイン自身のテキスト (ラベル、ツールチップ、メッセージ) はこれに追従し、`PluginI18n.h`がそれを代行します (次のサブセクション)。
- **ゲーム言語** (同じページの**Game language**; プレイヤーが選ばない限りゲームから検出されます) は、Path of Exile 2クライアントが動作している言語です。表示または照合するゲームのテキスト (アイテム名、Mod行、UIツリーから読み取ったテキスト) はこの言語です。プログラムの言語と異なる場合があります: プレイヤーがPOEFixerを英語で、ゲームをロシア語で実行していることもあります。

```cpp
const PluginSDK::GameLanguageInfo game = ctx()->Lang.GameLanguage();
// game.gameCode "ru", game.csdName "Russian"; English with game.known == false on an older host
std::string line = ctx()->Inventory.FormatStatLocalized(statKey, value, 0.0f, game.csdName.c_str());
std::string ok   = ctx()->Lang.GameString("OK");   // the game's own "OK" text, in the game language
```

| 呼び出し | 提供するもの |
|---|---|
| `UiLanguage(&revision)` | プログラムの言語をプログラムコードで返します: `en`、`pt_BR`、`ru`、`th`、`de`、`fr`、`es`、`ja`、`ko`、`zh_TW`。`revision`はホストが言語をロードするたびに変化します。`PluginI18n.h`がこれを代わりに読み取ります |
| `GameLanguage()` | `GameLanguageInfo`: `gameCode` (ゲーム自身のコード: `en`、`fr`、`de`、`pt-BR`、`ru`、`th`、`zh-TW`、`zh-CN`、`es`、`ko-KR`、`ja-JP`)、`csdName` (`English`、`Russian`、`Simplified Chinese`、...: `FormatStatLocalized`の`language`引数、§8)、`revision` (ゲーム言語が変わったときだけ変化します)、`known` |
| `GameString(id, gameCode)` | `id` (`"OK"`、`"ItemPopupCorrupted"`、...) に対するゲーム自身のUIテキスト (ClientStrings) を、ゲームが表示するとおりに、`gameCode`の言語で返します (`nullptr` = 現在のゲーム言語)。idまたは言語が不明な場合は`""`です |
| `GameDataRevision(group)` | ホストが実行中にインストールおよび更新するゲームデータの世代: `PSDK_GAMEDATA_GROUP_RADAR_ICONS` (`Resources/radar/icons.png`) と`PSDK_GAMEDATA_GROUP_DAT_SCHEMA` (`Resources/dat-schema/schema.min.json`)。変化したら、ファイルを読み直し、そこから作ったものを再構築してください。`0`はまだデータがない (初回起動では、プラグインの開始後にファイルが届くことがあります: 確認を続けてください) か、不明なグループを意味します |
| `HostText(key)` | `plugin_kit_*`キーに対するホストのテキストをプログラムの言語で返します: `PluginUi.h`が自分で描画するラベルです (次のサブセクション)。それ以外のキーでは`""`です |
| `IsSupported()` | ホストがプログラムの言語とゲーム言語、キットのテキスト、ゲームデータのリビジョンに対応しています |

ルール:

- **ゲームのテキストを英語のリテラルと比較しないでください。** ロシア語クライアントはロシア語の名前とボタンを表示します。言語によって変わらないもので識別してください: エンティティとアイテムのパス、id、コントロール名 (`GetControlName`、§9)、または現在の言語でのゲーム自身のテキスト (`GameString`)。アイテムの価格は、読み取った名前ではなく、その識別情報で調べてください (`LookupPriceByItem`、§14)。
- **旧ホスト。** これらの呼び出しと`LookupPriceByItem` (§14) は、`gamepad_get_status`の後に`HostAbi`へ追加された6つの関数 (desktop 371) を使います: `get_ui_language`、`get_game_language`、`get_host_text`、`get_game_data_revision`、`lookup_price_by_item`、`get_game_string`。SDKの各呼び出しは、呼び出す前に、ホストの`size_bytes`がその関数をカバーしていること、およびポインターが設定されていることを確認するため、旧ホストでも何も落ちません: `UiLanguage`は`"en"`を、`GameLanguage`は`known == false`の英語を、`GameString`と`HostText`は`""`を、`GameDataRevision`は`0`を返します。そうしたホスト向けに英語のパスを残してください。`min_host_version` 371は不要です。生のABIを呼び出すコードも同じチェックを行います: `size_bytes >= offsetof(HostAbi, <field>) + sizeof(<field>)`。
- **スレッド。** すべての呼び出しはスレッドセーフです。ゲーム言語から派生したデータを持つ場合は、`GameLanguage().revision`が変化したときに再構築してください。

### ローカライズ (`PluginI18n.h`)

プラグイン自身のテキストは、`PluginI18n.h` (`PluginSDK.h`がインクルードします) を通じてプログラムの言語に追従します。プログラムの言語ごとにフラットなJSONファイルを1つずつDLLの隣に置き、ユーザーに見えるテキストはすべて`I18n::Tr`経由で描画してください。

**ファイル。** `Plugins/<Name>/lang/`にはプログラムの言語ごとに1ファイルが入り、全部で10個です: `en.json`、`pt_BR.json`、`ru.json`、`th.json`、`de.json`、`fr.json`、`es.json`、`ja.json`、`ko.json`、`zh_TW.json` (繁体字中国語)。各ファイルは値がすべて文字列の1つのJSONオブジェクトで、UTF-8 (バイトオーダーマークは許容)、最大1 MiB、すべてのファイルで同じキーを持ちます:

```json
{
  "settings_show_monsters": "Show monsters",
  "status_found": "{count} items found"
}
```

キーは、テキストが現れる場所にちなんでsnake_caseで命名してください (`settings_show_monsters`)。`lang/`は、リリースzipのDLLの隣に含めてください (`Plugins/<Name>/lang/*.json`、§28)。

**埋め込みの英語。** `en.json`はDLLにコンパイルして組み込まれるため、英語がファイルに依存することはありません。`python tools/plugin_i18n/gen.py Plugins/<Name>`は、これを`src/lang_en.generated.h`として書き出します (プラグインに`src/`フォルダーがない場合は、プロジェクトの隣に`lang_en.generated.h`として)。このヘッダーは、`PluginSDK.h`の後で、1つの`.cpp`にだけインクルードし、`en.json`が変わるたびにツールを再実行してください。ヘッダーには、キーでソートされた2つの宣言が入っています:

```cpp
inline constexpr PluginSDK::I18n::Entry kPluginLangEn[] = {
    { "settings_show_monsters", "Show monsters" },
    { "status_found", "{count} items found" },
};
inline const PluginSDK::I18n::EmbeddedEnglish g_pluginLangEn{ kPluginLangEn, std::size(kPluginLangEn) };
```

**テキストの描画。**

```cpp
using namespace PluginSDK;

ImGui::TextUnformatted(I18n::Tr("status_ready"));                         // a text
ImGui::Checkbox(I18n::TrId("settings_show_monsters"), &m_show);           // a label that is its ImGui id
const std::string count = std::to_string(n);
ImGui::TextUnformatted(I18n::TrF("status_found", { { "count", count } }).c_str());   // "{count} items found"
// The kit's Check takes its own id, so its label takes Tr:
PluginUi::Check(I18n::Tr("settings_show_monsters"), "showMonsters", &m_show, I18n::Tr("settings_show_monsters_tip"));
```

| 呼び出し | 提供するもの |
|---|---|
| `I18n::Tr(key)` | キーのテキストをプログラムの言語で返します: その言語のファイル、なければ埋め込みの英語、それもなければキーそのもの。ポインターは、言語を切り替えた後も、DLLの存続期間中有効です |
| `I18n::TrF(key, { { "name", value }, ... })` | `Tr(key)`の`{name}`プレースホルダーを埋めたものを`std::string`で返します。テキストが挙げていない名前の引数は無視され、引数のないプレースホルダーは`{name}`のまま残ります |
| `I18n::TrId(key)` | `"<text>###<key>"`: ImGuiのidが言語によって変わってはならないウィジェットのラベルです |
| `I18n::Language()` | `Tr`が提供する言語: プログラムコード、またはプラグインにプログラムの言語のファイルがない場合は`"en"` |
| `I18n::Revision()` | ホストがプログラムの言語をロードするたびに変化する数値: 変化したら、`Tr`からキャッシュしたものを再構築してください |

ルール (下の翻訳ゲートがファイルをチェックします):

- **変わらないid。** ラベルがそのままImGuiのidになるウィジェットは、すべて`TrId`を使います: `Checkbox`、`Button`、`TreeNode`、`BeginTabItem`、`Selectable`、`CollapsingHeader`、`MenuItem`、`Combo`。idはどの言語でもキーのままなので、開閉状態、選択中のタブ、保存されたレイアウトは、言語を切り替えても保たれます。別のidを取るキットのヘルパー (`Check(label, id, ...)`、`Combo(id, value, items)`、`Disclosure(label, id)`) は、テキストに`Tr`を使います。
- **printf書式を使わない。** テキストが書式になることはありません: 値に`%d`や`%s`を入れず、テキストは`Text`ではなく`TextUnformatted`に渡します。数値はコード側で整形し、名前付きプレースホルダー (`{count}`) として`TrF`に渡してください。翻訳はプレースホルダーの位置を動かせますが、名前は同じままにします。値に`###`も入れないでください: idは`TrId`が付けます。
- **`static`の中で翻訳しない。** `Tr`から初期化した`static`は、最初の言語を永久に保持します。描画する場所で`Tr`を呼ぶか、キャッシュしたラベル配列 (コンボの項目、列見出し) を`I18n::Revision()`が変化したときに再構築してください。
- **リテラルのキー。** `Tr("settings_show_monsters")`のように書き、実行時に組み立てたキーは使わないでください: ゲートはソース内のすべての`Tr`、`TrF`、`TrId`のキーを探し、それが`en.json`にあることを要求します。
- **長いテキスト。** 翻訳は英語より長くなることがよくあります。固定幅ではなく計測した幅 (`LabelColumn`、§27) でレイアウトし、ドイツ語のような長い言語で自分のタブを確認してください。
- **英語のままにするもの:** 自分のログ行 (`ctx()->Log`)、ファイル名、設定キー、id。ゲームの名前 (アイテム、エリア、Mod) は、あなたが翻訳するものではありません: ゲーム自身のテキストを表示してください (前のサブセクション)。

**翻訳ゲート。** `python tools/plugin_i18n/gen.py --gate Plugins/<Name>`は、次の場合に問題ごとに1行で失敗します: `lang/<code>.json`のないプログラムの言語、`lang/`内の余分なファイル、SDKが拒否するファイル、言語で欠けている、または余分なキー、英語と異なる`{name}`の集合、値の中のprintf変換や`###`、そして`en.json`にないソース内の`Tr` / `TrF` / `TrId`のキー。`--check`は、`en.json`と一致しなくなった埋め込み英語ヘッダーを報告します。公式プラグインは、両方に合格した場合にのみ公開されます。

**言語がプラグインに届く仕組み。** SDKは、ホストがプラグインのImGuiコンテキストをバインドするたび (`DrawUI`と`DrawSettings`の前)、および上記の呼び出しの中で (最大250 msごとに) ホストにプログラムの言語を問い合わせるため、`Tr`はプラグイン側のコードなしで言語の切り替えに追従します。言語のファイルは、プラグインがその言語に初めて出会ったときに一度だけ読み込まれ、読み込まれたテーブルはすべてDLLの存続期間中ロードされたままです (最大10個)。SDKが拒否するファイル (文字列のフラットな1つのオブジェクトではない、1 MiBを超える) はPOEFixerのログに一度だけ記録され、プラグインはその言語では英語のままになります。言語で欠けているキーは、英語のテキストを表示します。すべての呼び出しは、どのスレッドからでも動作します。

**旧ホスト。** 言語を判別できない371より古いホストでは、`Tr`は英語を返し、`Revision()`は`0`のままです。同じDLLがそこでも英語で動作します: ローカライズに、より高い`min_host_version`は不要です。

**キットのテキスト。** `PluginUi.h`は独自のラベルをいくつか描画します: **Diagnostics**、`ConfirmPopup`のデフォルトの**Yes** / **Cancel**、ホットキーボタンの"Press a key..."プロンプト、**Clear**とそのツールチップ、そして`KeyName`のマウスボタン、修飾キー、**None**、"Key {code}"。これらはホストからプログラムの言語で届き (`ctx()->Lang.HostText`)、旧ホストでは英語です。キーボードのキー名は英語のままです。キットに渡すテキストだけを翻訳してください。

**実例。** [`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)はこの方法でローカライズされています: `lang/`フォルダーには10言語すべてが入り、タブのすべてのテキストは`Tr`、`TrF`、`TrId`を通ります。

---

## 6. ゲーム状態の読み取り

`ctx()->Game.GetSnapshot()`は値型の`Snapshot`を返します。これは現在のフレームの不変ビュー全体です。`GetSnapshot()`は`abi->entities.enumerate`をたどり、戻る前に`snap.Entities`を構築するため、コストは近傍エンティティの数に応じてスケールします。フレームごとに1回だけ呼び出して再利用してください。

特定の種類のエンティティだけが必要な場合は、`EntityType`フィルターを渡します。

```cpp
auto monsters = ctx()->Game.GetSnapshot(PluginSDK::EntityType::Monster);
```

`monsters.Entities`にはモンスターだけが格納されます。`Player`、エリア情報、マップ、バイタル情報は引き続き設定されます。SDKはホストのABIエントリーをすべて走査しますが、他の種類は変換前に除外するため、その文字列のメモリ確保とコピーを省けます。引数なしの`GetSnapshot()`は従来どおりすべてのエンティティを含みます。フィルターを使うには、更新したSDKでプラグインを再ビルドしてください。既存の互換性のあるv6ホストの更新は不要で、ABIのレイアウトとバージョンも変わりません。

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

スナップショットが直接持つもの(追加のサービス呼び出し不要):
- 状態とフラグ: `State`, `IsAttached`, `IsWindowValid`, `GameWindowForeground`, `IsTown`, `IsHideout`, `IsPaused`, `IsSkillTreeVisible`。
- エリア: `CurrentAreaName`, `CurrentAreaHash`, `CurrentAreaLevel`, `AreaChangeCounter`。
- ワールド: `Player` (完全な`Entity`), `Entities` (完全な`std::vector<Entity>`), `Vitals`, `LargeMap`, `MiniMap`, `WorldToScreenMatrix[16]`。
- ウィンドウ: `ScreenWidth`, `ScreenHeight`, `ProcessId`, `GameWindow`, `LastUpdateTime`, `WorldToGridConvertor`。

スナップショットに**含まれないもの** — サービス経由で取得します: インベントリの内容 (`InventoryService`)、バフ (`ComponentsService::EnumerateBuffs`)、アイテムごとのModリスト (`InventoryService::ReadItemMods`)、UIパネル (`UiService`)。

フルスナップショットが不要なときの軽量ヘルパー:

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

`IsForeground()`は、POEFixerのオーバーレイ自体にフォーカスがある間も`true`になります。ゲームに入力を送るプラグインは、`GetForegroundWindow() == ctx()->Game.GetGameWindow()`も条件にしてください。ゲームのエスケープメニューは`snap.IsPaused` / `GameState::Escape`です。

`GetHiveblood`はGenesisツリー (Hiveblood) のリソースカウンターを読み取ります — `GameService`経由でルーティングされるhost-tail読み取りです (`GetGold` / `GetAreaId`と同じファミリー):

```cpp
int32_t hiveblood = 0;
if (ctx()->Game.GetHiveblood(hiveblood)) {
    // in a Genesis map: hiveblood holds the current resource count
}
// Returns false (leaving the out param untouched) when not in game, the chain
// is broken, or the host predates the tail function — always gate on the return.
```

### エリアMod (`GetAreaMods`)

`GetAreaMods()`は現在のマップのエリア情報パネルの行をパネル上の順序で返します。マップの外では空です。Modは`statId` (そのStats.datのId) でマッチさせてください: この文字列はパッチをまたいでも変わりませんが、`statRowIndex` (ゲームのランタイムstatキー、Stats.dat行 + 1、`EnumerateSkillStats`と同じ番号付け) はゲームパッチがStats.datに行を挿入するたびにずれます。

```cpp
for (const auto& mod : ctx()->Game.GetAreaMods()) {
    // mod.text   "27% increased Rarity of Items found in this Area"
    // mod.statId "map_item_drop_rarity_+%"  (empty on an older host)
    // mod.value  27 (raw final value)
    if (mod.statId == "map_item_drop_rarity_+%") { /* ... */ }
}
```

説明が2行にわたるModは、同じ`statId`を持つ2つのエントリとして届きます。テキストとIdはホストのマップModテーブルの同じ行から取得されるため、常に一致します。Stats.datに行を挿入するゲームパッチの後は、ホストがそのパッチに合わせて更新されれば、どちらも正しくなります。

### ホストの自動化ロック (`IsHostAutomationActive`)

`IsHostAutomationActive()`は、ホストの自動化がゲームの入力を操作している間`true`になります: クラフト自動化、メモリモードのトレードとManual Buy、Auto-Stashの巡回 (移動、預け入れ、補充)、トレードの復旧、ロビーからの自動ログインが該当します。独自の入力 (クリック、キー) を送るプラグインは、これが`true`の間は何もせずに待つべきです。クラフト中はホストがプラグインのインベントリスキャン (`Inventory.Scan`) もスキップします。desktop 365より古いホストでは`HasHostAutomationFlag()`が`false`で、`IsHostAutomationActive()`は常に`false`を返します。

```cpp
if (ctx()->Game.IsHostAutomationActive()) return;   // let the host finish first
```

### スタッシュオブジェクト (`EnumerateStashObjects`)

スタッシュとギルドスタッシュのオブジェクトは、`Snapshot.Entities`に含まれないことがよくあります: ゲームがその多くを無効としてマークし、エンティティリストはそれらを除外するためです。ホストは自身のスタッシュへの移動のために別のスタッシュオブジェクトリストを保持しており、いずれかのプラグインが`ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects)` (§13) で要求している間、それをプラグインに提供します:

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

オブジェクトはrank 2から先に届くため、ドメインの最初のオブジェクトは、ホスト自身のスタッシュへの移動が選ぶものと同じです。`std::nullopt`は「利用不可」を意味します: 誰もリストを要求していない、ホストがまだリストを構築していない (要求後の最初のホストティック、ロード中、ゲーム外)、またはホストがdesktop 365より古い (`HasStashObjects()`がfalse) のいずれかです。空のvectorは正当な応答です: このエリアにはスタッシュオブジェクトがありません。位置が不明なオブジェクトは除外されます。

### スタッシュタブ (`EnumerateStashTabs`)

`EnumerateStashTabs(domain)`は、ドメイン (`StashDomain::Own`または`StashDomain::Guild`) の**開いている**スタッシュパネルのタブを、タブリストの順序で、ユーザーが付けたタブ名とクライアントピクセル単位のクリック矩形 (`ComputeScreenRect`が使う座標) とともに列挙します:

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

- `Status`: `>= 0`はパネルが開いている (タブ数); `-1`はそのパネルが開いていない (またはゲーム外); `-2`はドメインがサポートされていない (desktop 365より古いホストでも同様で、その場合`Supported`はfalse)。
- `OnScreen`は、矩形が表示されていて、その中心が画面上にあることを意味します。タブリストは、ホストが読み取れる場合はパネルのタブドロップダウンから、そうでなければボタンストリップから取得されます。リストのエントリが非表示のタブ (折りたたまれたリスト) は、表示されているストリップボタンがあればその矩形を使います (ストリップの端より外へスクロールされたボタンは表示されていないものとして扱います)。誰にも見えないタブは、ホストが計算した矩形のまま`OnScreen == false`を報告します。
- `Toggle`は折りたたまれたタブリストを開くコントロールです。`Toggle.OnScreen`がtrueになるのは、リストが折りたたまれていてそのコントロールが表示されている間だけです (desktop 365〜383は特定しません)。`IsActive`は表示中のタブの内容とタブバーの選択中のボタンから決まり、ホストが判断できない場合 (または両者が食い違う場合) はすべてのタブが-1になります。
- 自分のスタッシュとギルドスタッシュは、どちらのタブグリッドが実体化されているか (プレイヤーインベントリかどうか) で区別され、ローカライズされたヘッダーで区別されることはありません。

---

## 7. コンポーネントの読み取り

エンティティは`entity.Components`(`uintptr_t`アドレスからなる`ComponentAddresses`構造体)を介してコンポーネントを公開します。それぞれのアドレスを対応する`ComponentsService::Read*`に渡すと値型のスナップショットが得られます。

```cpp
for (const auto& e : snap.Entities) {
    if (!e.Components.HasLife()) continue;
    PluginSDK::Life life = ctx()->Components.ReadLife(e.Components.Life);
    if (life.Valid && life.Health.Current > 0) {
        ctx()->Log.Info("alive monster");
    }
}
```

コンポーネントReaderは**21個**あります: `ReadLife`, `ReadRender`, `ReadPositioned`, `ReadTargetable`, `ReadChest`, `ReadShrine`, `ReadStack`, `ReadCharges`, `ReadPlayer`, `ReadAnimated`, `ReadTransitionable`, `ReadTriggerableBlockage`, `ReadMinimapIcon`, `ReadStateMachine`, `ReadBase`, `ReadMods`, `ReadStats`, `ReadBuffs`, `ReadActor`, `ReadNpc`, `ReadDiesAfterTime`。

`ComponentAddresses`自体は24個のスロットを保持します。上記21個に加えて3つのマーカー (`Buffs`, `WorldItem`, `AreaTransition`) と`OMP` (ホスト内部用) です。`Buffs`は存在マーカーで、実際のバフリストは`EnumerateBuffs`から取得します。`WorldItem` / `AreaTransition`は実際のコンポーネントというよりエンティティタイプのマーカーです。すべてのスロットには対応する`HasX()`述語が`ComponentAddresses`に存在します。

可変サイズデータを持つコンポーネント用のコレクション形式Reader:

```cpp
auto buffs  = ctx()->Components.EnumerateBuffs(e.Components.Buffs);            // std::vector<Buff>
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);     // std::vector<ActiveSkill>
auto stats  = ctx()->Components.EnumerateStats(e.Components.Stats);            // std::vector<StatEntry>
auto mods   = ctx()->Components.EnumerateItemMods(e.Components.Mods);          // std::vector<Mod>
auto mmods  = ctx()->Components.EnumerateMonsterMods(e.Components.OMP);        // std::vector<MonsterMod>
```

便利ヘルパー (一発呼び出し — 内部で`Read*`を呼び出します):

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

**スポーン時のモンスターModの検出** — `EnumerateMonsterMods`は、モンスターに付与されたModを`ObjectMagicProperties`コンポーネント (`Components.OMP`) から直接読み取ります。そのため、関連するバフ (例: `abyss_lightless_well_immune_XX`) が適用される*前*、つまり出現した瞬間にそのモンスターを識別できます。返される各`MonsterMod`は、`Id` / `Name` / `Metadata` (Mods.datの列) に加えて`Hash16` / `Hash32`を公開します:

```cpp
bool HasAmanamuMod(const PluginSDK::Entity& e) {
    if (!e.Components.HasOMP()) return false;
    for (const auto& mod : ctx()->Components.EnumerateMonsterMods(e.Components.OMP)) {
        if (mod.Id == "MonsterAbyssLightlessFaction1") return true;   // 最も安定したキー
        if (mod.Hash32 == 0xBFDA2A36) return true;
        if (mod.Metadata == "Metadata/Monsters/MonsterMods/LeagueAbyss/LightlessWells") return true;
    }
    return false;
}
```

返される構造体すべてに`Valid`フラグがあり、「コンポーネントアドレスが0、または読み取り失敗」を例外を使わずに扱えます。すでに親構造体 (`Life`, `Mods`, …) を持っている場合は、ヘルパーを再度呼び出すのではなく、そのフィールドに直接アクセスしてください。ヘルパーは呼び出しのたびにコンポーネントを再読込します。

**地面エフェクトの識別** — 多くの地面エフェクトは単一のエンティティパス `Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect` を共有しているため、パスだけではShocked GroundとBurning Groundを区別できません。`ReadGroundEffect` はエンティティの `GroundEffect` コンポーネントとその `groundeffects.datc64` 行を解決します。**エンティティアドレス**を渡してください (`GroundEffect` コンポーネントは `Components` に含まれていないため、ホストが代わりに解決します — `ReadPathfinding` と同じ規約です)。その後、パッチをまたいで安定したキーである `TypeId` でマッチさせます:

```cpp
for (const auto& e : snap.Entities) {
    if (e.Path != L"Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect") continue;
    PluginSDK::GroundEffect ge = ctx()->Components.ReadGroundEffect(e.Address);
    if (!ge.Valid) continue;
    // ge.TypeId -> "ShockedGround" / "IgnitedGround" / "CausticCloud" / "ChilledGround" / ...
    // ge.Radius -> ワールド単位; (e.WorldX, e.WorldY, e.WorldZ) を中心にこの半径の円を描く
    if (ge.TypeId == "ShockedGround") {
        // 設定に応じてハイライト (color/alpha は ge.TypeId でキー)
    }
}
```

`GroundEffect` 構造体:

| フィールド | 意味 |
|---|---|
| `Valid` | エンティティに `GroundEffect` コンポーネントがないか読み取りに失敗した場合は `false` |
| `TypeId` | `groundeffecttypes` Id — マッチに使う安定したキー (例: `ShockedGround`) |
| `Radius` | ワールド単位でのエフェクト半径; バリアントが未設定の場合は `0` |
| `EndEffect` | 終了時の挙動: `fadeout` / `close` / `end` |
| `BuffVisual1` | `buffvisuals` Id (例: `ground_fire_burn_white`); 未設定の場合は空 |
| `BuffVisual2` | `buffdefinitions` Name (例: `ground_tar_gold`); 未設定の場合は空 |
| `AoFile` | 最初の `.ao`/`.aoc` ビジュアルパス; なければ空 |
| `GroundEffectsRowAddr` / `GroundEffectTypesRowAddr` | 高度なクロスリファレンス用のdat行ポインタ (セッション内安定) |

エフェクトのワールド座標はエンティティ自身から取得します (`Entity.WorldX/Y/Z`、または `Render`/`Positioned` コンポーネント) ので、この構造体には重複して含まれません。`ReadGroundEffect` は呼び出しのたびに再読込するため、スキャンインターバルごとに結果をキャッシュしてください。このAPIより前のホストビルドでは無効な `GroundEffect` を返します (SDK v6 のappend-onlyテールに存在し、nullチェックされます)。

### ActiveSkillのフィールド

`EnumerateActiveSkills(actorAddr)` は、エンティティの`Actor`に付与/装着されているスキルごとに1つの`ActiveSkill`を返します。`Name`に加えて、この構造体はクールダウン状態とデコード済みのジェムソケット記述子を保持します:

| フィールド | 意味 |
|---|---|
| `Name` | スキルの内部名 |
| `CurrentSize` / `TotalUses` / `UseStage` | ステージ/使用回数カウンター (生データ) |
| `CastType` | 生のキャストタイプID |
| `TotalCooldownMs` | クールダウンの全体時間 (ミリ秒) |
| `CanBeUsed` | ホストの「今すぐ使用可能」フラグ |
| `MaxUses` | スキルが持つクールダウンチャージ数 (`0` = クールダウンに紐づかない) |
| `TotalActiveCooldowns` | 現在クールダウン中のチャージ数。`MaxUses > 0`のとき、**残り使用回数 = `MaxUses - TotalActiveCooldowns`** |
| `GrantedEffectsPerLevelAddr`, `ActiveSkillsDatAddr`, `GrantedEffectStatSetsPerLevelAddr`, `SkillDetailsAddr` | 生のDAT行アドレス — より詳細なスキルデータには`ctx()->Memory.Read*`に渡してください |
| `EquipmentInfoPacked` | 生のパック済みジェム/ソケットワード (以下の`Equipment`にデコード済み) |

このパック済みワードは自動的に`skill.Equipment`にデコードされます:

| `Equipment`フィールド | 意味 |
|---|---|
| `GemNameHash` | 上位16ビット — ジェムの識別ハッシュ |
| `InventorySlot` | ジェムが装着されている装備スロット (1始まり) |
| `LinkIndex` | アイテム内でのリンクグループのインデックス |
| `SocketIndex` | リンクグループ内でのソケットインデックス |
| `UnknownFlag` / `CanBeOnPlayerItem` | 残存フラグ (ビットレイアウトは`PluginSDK.h`を参照) |

```cpp
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);
for (const auto& s : skills) {
    if (s.MaxUses > 0) {
        int remaining = s.MaxUses - s.TotalActiveCooldowns;
        ctx()->Log.Info((s.Name + ": " + std::to_string(remaining) +
                         "/" + std::to_string(s.MaxUses) + " charges").c_str());
    }
    // s.Equipment.LinkIndex / s.Equipment.SocketIndex — ジェムがどこにあるか
}
```

### スキルごとの評価済みステータスとDPS (`EnumerateSkillStats`)

`EnumerateSkillStats(skillDetailsAddr)` は、1つのスキルについてゲーム自身が評価済みのstatコンテナを公開します — ゲーム内スキルパネルが表示するDPS系統も含まれます。`EnumerateActiveSkills` の結果から**同一フレーム**の `ActiveSkill::SkillDetailsAddr` を渡してください (スキルアドレスはフレーム/エリア変更をまたぐと古くなります。古いアドレスを渡した場合と、このAPIより前のホストの場合は、安全に空のvectorを返します)。

返される各 `SkillStatEntry` は `{SetIndex, StatId, Value}` です:

- **`SetIndex 0` はスキルの現在コンテキストのstatセットです** — すべてのスキルに存在し、永続的 (パネルを閉じても保持される) で、スキルパネルのDPS行そのものの取得元です。
- それ以降のセットはスキルのパート別statセットです — 召喚/コマンド系スキルでは、ミニオン側のstatsがここに格納されます。
- `StatId` は **Stats.datの行インデックス+1** です (エンジンのランタイムstatキー。`0` はゲームの「statなし」センチネルです)。名前解決には `Stats.dat` をダンプしてください。
- `Value` は生の `int32` です。DPS系統のstatsの多くは×100の固定小数点です。

実用的なランタイムid:

| StatId (PoE2 1.0.1) | Stat (Stats.dat行 + 1) | スケーリング |
|---|---|---|
| 690 | `hundred_times_attacks_per_second` | ×100 |
| 691 | `hundred_times_damage_per_second` | ×100 |
| 694 | `hundred_times_casts_per_second` | ×100 |
| 1965 / 1966 | `hundred_times_average_damage_per_hit` / `..._per_skill_use` | ×100 |
| 693 | `base_spell_cast_time_ms` | ms |
| 2063 | `skill_show_average_damage_instead_of_dps` | フラグ |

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

知っておくべき注意点:

- **DPS系統は仮想 (virtual) です。** エンジンはこれらのstatsをコールバック経由で計算し (`DPS = rate/100 × avg damage`)、実際に表示したコンテキストの結果のみを保存します。現在コンテキストのセットにはゲーム自身が最後に評価した値が入っていますが、代替コンテキスト (インフュージョンのツールチップタブ、武器切り替えのプレビューなど) はホバー時に一時的に評価されるだけで、永続的には読み取れません。そのため、ダメージバフが動的に変化するモンスターでは、値がライブのツールチップから数%遅れることがあります — ゲーム自身のスキルリストとツールチップも同様に食い違います。
- **ミニオンのDPSはミニオン側にあります。** 召喚スキル自身のセットは召喚体そのものしか記述しません。ツールチップの「Basic Attack」の数値はミニオンエンティティのActorから取得されます — エンティティを列挙してフレンドリーモンスターを見つけ、その攻撃スキルに対して `EnumerateActiveSkills(minion.Components.Actor)` → `EnumerateSkillStats(...)` を呼び出してください。
- `EnumerateActiveSkills` は**スキル名ごとに2つのエントリ**を返します (武器セットなど、評価コンテキストが異なるもの) — 特定のstatを探す場合は両方をクエリしてください。

### Entityのフィールド

すべての`Entity` (`snap.Player`や`snap.Entities`のメンバーを含む) は同じフィールドセットを持ちます。

| グループ | フィールド |
|---|---|
| Identity | `Id`, `Address`, `EntityDetailsAddress`, `RenderComponentAddress`, `IsValid` |
| Classification | `EntityType`, `EntitySubtype`, `EntityState`, `Rarity`, `Reaction`, `Zone` (`NearbyZone`: InnerCircle≈60 / OuterCircle≈120 / Far) |
| Position | `GridPositionX`, `GridPositionY`, `TerrainHeight`, `WorldX/Y/Z`, `ModelBoundsZ` |
| Quick vitals | `CurrentHP`, `MaxHP`, `CurrentES`, `MaxES` (合計値だけが必要なら`ReadLife`を回避できます) |
| Strings | `Path` (`std::wstring`, `Metadata/...`), `PlayerName` (`std::wstring`), `TgtPath` (`std::string`, 予約済み、常に空) |
| State | `IsSleeping`, `IsChestOpened` |
| Components | `Components` (`ComponentAddresses`サブ構造体) |

### 特定のエンティティを監視する

毎フレーム全エンティティリストをスキャンせずに、複数フレームにわたって1つのエンティティを追跡したい場合 (例: プレイヤーが開けている宝箱) は、IDで問い合わせます。`GetWatchedComponents(id)`は、watchの有無にかかわらずホストの現在のリストにあるすべてのエンティティについて答え、リストにない場合は`std::nullopt`を返します。リストから外れたエンティティを読み取り可能に保つ仕組みはないため、毎フレーム問い合わせ直し、アドレスを保持しないでください。`Watch(id)`は何もピン留めしません。IDに印を付けるだけで、その後`IsWatched(id)`が、ホストがそのエンティティをアクティブな状態 (awake) で見たことがあるかを答えます。この答えはエンティティがいなくなった後も、`Unwatch(id)`を呼ぶかゲームがデタッチされるまで`true`のままです。印は全プラグインで共有されます。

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

`FindById(id)`は単発の検索用に`std::optional<Entity>`を返します。`GetPlayer()`は常にローカルプレイヤーを返します。

### 地面アイテム (WorldItemコンテナ)

地面に落ちているアイテムは`snap.Entities`内で、パス`Metadata/MiscellaneousObjects/WorldItem`の`EntityType::Item`エンティティとして現れます。これらは**コンテナエンティティ**です — `Mods` / `Base` / `Stack` / `Sockets`を直接保持しません。本当のアイテムエンティティは1段階の間接参照の先にあります。

内側のアイテムエンティティを通常の`Entity`スナップショットとして取得するには、`Entities.GetWorldItemInner`を使ってください:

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

`GetWorldItemInner`は本物のWorldItemコンテナでのみ成功します — インベントリアイテムのアドレスで呼び出すと`std::nullopt`を返します。インベントリアイテムと同じデータ形状が欲しい場合(コンポーネントを手動でたどらずに)、次のセクションの`Inventory.ReadItem*`ファミリーはWorldItemコンテナを透過的に自動解決します。

---

## 8. インベントリ

`ctx()->Inventory.Scan(inventoryId)`はホスト側の再スキャンをトリガします。`-1`を渡すとすべてのインベントリをスキャンします。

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

各`Inventory`は、画面上のどこにインベントリが描画されているかを示す`Grid`構造体も公開します。

```cpp
if (inv.Grid.Valid) {
    float originX = inv.Grid.GridScreenX;
    float originY = inv.Grid.GridScreenY;
    float cell    = inv.Grid.CellSize;
    // Slot (x, y) screen-space top-left = (originX + x*cell, originY + y*cell)
}
```

IDで単一のインベントリを取得するには (`Items`がすでに構築された同じ構造体を返します):

```cpp
PluginSDK::Inventory backpack = ctx()->Inventory.Get(/*inventoryId=*/1);   // 1 = MainInventory1, the 12x5 backpack
```

ラップ構造体なしでアイテムベクタだけが欲しい場合:

```cpp
std::vector<PluginSDK::InventoryItem> items = ctx()->Inventory.GetItems(1);
```

よく使うID: `1`はバックパック (`MainInventory1`、12x5)、`12`はフラスコベルト、`13`はカーソル上のアイテム (`Cursor1`)、`10001`は開いているリチュアルショップ ("Favours"ウィンドウ、`"RitualShop"`)、`10002`は開いているギルドスタッシュタブ (下記)、`10003`は開いているNPCショップのタブ (下記。IDでのみ取得でき、`GetAll()`には決して含まれません)、`10004`は宝箱の開いているアイテムウィンドウ (下記。IDでのみ取得でき、`GetAll()`には決して含まれません)、`10100`〜`10163`はプレイヤー自身のマーチャントショップのタブ (下記。IDでのみ取得でき、`GetAll()`には決して含まれません) です。自分のスタッシュタブは、そのパネルが表示されている間、追加のIDとして現れます。リストは`Scan`の後にしか更新されません: 1〜2フレーム (≥ 60 ms) 後に読み取ってください。また、ホストのクラフト自動化の実行中 (このとき`ctx()->Game.IsHostAutomationActive()`が`true`になります、§6) はプラグインのスキャンがスキップされることを想定してください。

`PluginAbi.h`は予約IDに名前を付けています: `PSDK_INVENTORY_ID_RITUAL_SHOP` (`10001`)、`PSDK_INVENTORY_ID_GUILD_STASH` (`10002`)、`PSDK_INVENTORY_ID_NPC_SHOP` (`10003`)、そして`PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST` (`10100`) と`PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT` (`64`) です。数値ではなく名前を使ってください。アイテムコンテナ`10004` (下記) には`PluginAbi.h`での名前がまだないため、数値を使ってください。

### ギルドスタッシュ — 予約ID `10002`

現在開いている**ギルドスタッシュタブ**は、予約ID `PSDK_INVENTORY_ID_GUILD_STASH` (`10002`) の下に、独自の合成されたインベントリとして公開され、`GetName()`は`"GuildStash1"`を返します。ギルドタブはゲーム自身のプレイヤーインベントリのリストには存在しないため、これがそこに到達する唯一の方法であり、預け入れや引き出しの前に、ギルドのストレージとプレイヤー個人のスタッシュタブを区別する方法でもあります。

```cpp
for (const auto& inv : ctx()->Inventory.GetAll()) {
    if (PluginSDK::IsGuildStashInventory(inv)) {
        // The OPEN guild tab: full grid + items, same layout as any other inventory.
    }
}
```

契約の詳細:

- **1つのIDでギルドスタッシュ全体をカバーします。** ゲームが実体化するのは*選択中の*ギルドタブだけなので、タブを切り替えるとID `10002`が新しいタブのグリッドとアイテムで再公開され、パネルを閉じると`GetAll()` / `Get()`から完全に削除されます。
- グリッドの形状、アイテムごとの画面上の矩形 (Currency / Waystoneなどのギルド特殊タブを含む)、およびアイテムごとのすべてのヘルパーは、個人のタブとまったく同じように動作します。
- これはデータレベルの契約です (ABIの変更なし、SDKはv6のまま): ギルドのパブリッシャーを持たない旧ホストでは、このIDは単に現れません。数値をハードコードするのではなく、`PluginSDK::IsGuildStashInventoryId(id)` / `"GuildStash"`という名前のプレフィックスを使ってください。

### NPCショップ — 予約ID `10003` (desktop 392+)

NPCショップ、つまりゲームの **"Buy or Sell"** ウィンドウ (町の商人、ギャンブラー、プレイヤー商人のショップ) で開いているタブは、予約ID `10003`の下に独自の合成されたインベントリとして公開され、`GetName()`は`"NpcShop"`を返します。ショップの商品はゲームのプレイヤーインベントリのリストには存在しないため、これがアイテムにホバーせずに商品を読み取る方法です: すべてのアイテムに、その`Address`と画面上の矩形が付いてきます。

```cpp
constexpr int kNpcShopInventoryId = PSDK_INVENTORY_ID_NPC_SHOP;   // 10003

// ショップが必要な間は、毎フレームではなく数百msごとにリクエストし直す: スキャンのたびに
// ゲームのUIをたどり、desktop 426より前のホストではリクエストが他のプラグインの保留中のリクエストを置き換える。
if (now - lastShopScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kNpcShopInventoryId);   // 非同期: 読み取り結果は1〜2フレーム後に届く
    lastShopScan = now;
}
PluginSDK::InventorySnapshot shop = ctx()->Inventory.ReadSnapshot(kNpcShopInventoryId);
if (shop.Ready && shop.Value.Grid.Valid) {
    for (const auto& item : shop.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: 画面上のアイテムの矩形
        // item.SlotX / SlotY / Width / Height: タブのグリッド内でアイテムが占めるセル
        // ctx()->Inventory.ReadItemMods(item.Address): アイテムのMod (キャッシュする。下記参照)
    }
}
```

契約の詳細:

- **IDでのみ、要求に応じて読み取られます。** `Get(10003)`、`GetItems(10003)`、`ReadSnapshot(10003)`はこのIDに応答しますが、`GetAll()`がこれを列挙することはありません (`GetAll()`を走査するプラグインは、プレイヤーインベントリではないグリッドをすべて開いているスタッシュとみなします。そして商人の商品をCtrl+クリックすると、それを購入してしまいます)。ホストは、`Scan(10003)`が呼ばれたとき、最後の`Scan(10003)`から5秒間はすべての全体スキャン (ホスト自身のものも他のプラグインのものも) のとき、そしてその間、`10003`がすでに公開されていれば他のインベントリのスキャンのときにも、ショップを読み取ります。5秒間誰もリクエストしなければ、次の全体スキャンがこのIDを削除します。そのため、描画している間は`Scan(10003)`を (250〜1000 msごとに) 呼び続けてください。
- **開いているタブだけが公開されます。** ゲームはウィンドウのすべてのタブをメモリに保持しており、ホストは画面に表示されているタブを公開します。タブを切り替えると、`10003`が新しいタブのアイテムで再公開されます。
- **ウィンドウを閉じたとき。** 読み取り結果を変えるのはスキャンだけです。ウィンドウを閉じた後は、`Scan(10003)`または全体の`Scan(-1)`が`10003`を削除します。他のインベントリのスキャンでは、最後の読み取り結果が`Get` / `GetItems`向けに`Grid.Valid == false`、すべての`ScreenValid == false`、インベントリ自体の`Address`が0の状態で残り、このとき`ReadSnapshot(10003)`は`Ready`になりません。何らかのスキャンが実行されるまでは、最後の読み取り結果はまったくそのまま、`Grid.Valid`のまま残ります: 描画している間スキャンを続けるのはそのためです。ウィンドウが開いていてもタブのグリッドが表示されていない間 (取引が画面に表示されている、タブ切り替えの途中を捉えた) も、最後の読み取り結果は同じように画面外の状態で保持されます。
- **すべてのアイテムが矩形を持ちます。** ショップのグリッドは均一で、グリッドの計算はホストが代わりに行います: `Grid.Valid`が`true`である読み取り結果では、すべてのアイテムで`ScreenValid`が`true`になります (他の均一なグリッドでは`false`のままなので、上記の`Grid`を使います)。
- **Mod。** `item.Address`は、すべての`ReadItem*`呼び出しと`ReadItemMods`で使えます。商人の通常の商品はModを持っていますが、ギャンブラーの商品は持っていません (ゲームは購入前にそれを知りません)。そのため、そこでは`ReadItemMods`は空のリストを返します。アイテムのModは毎フレーム読むのではなく一度だけ読み、`item.Address`に`item.Path`、`SlotX`、`SlotY`を合わせたものをキーに保持してください。`10003`が消えたとき、またはエリアが変わったときは破棄してください。ゲームは商品の入れ替え後にアイテムのアドレスを再利用するためです。
- これはデータレベルの契約です (ABIの変更なし、SDKはv6のまま)。旧ホストはこのIDを公開せず、その`GetName(10003)`は`"Inventory_10003"`を返すため、プラグインは自分がどのホストで動作しているかを判別できます。

### アイテムコンテナ — 予約ID `10004` (desktop 415+)

宝箱の開いているアイテムウィンドウ (ゲームの`GenericItemContainer`。たとえば **"Take 1 item"** と表示される報酬の宝箱 **"War Spoils"**) は、予約ID `10004`の下に独自の合成されたインベントリとして公開され、`GetName()`は`"ItemContainer"`を返します。宝箱のアイテムはゲームのプレイヤーインベントリのリストには存在しないため、これがアイテムにホバーせずにそれらを読み取る方法です: すべてのアイテムに、その`Address`と画面上の矩形が付いてきます。

```cpp
constexpr int kItemContainerInventoryId = 10004;   // PSDK_INVENTORY_ID_* の名前はまだない

// 描画している間は、毎フレームではなく数百msごとにリクエストする。どのみち実行している全体のScan(-1)でも読み取られる。
if (now - lastChestScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kItemContainerInventoryId);   // 非同期: 読み取り結果は1〜2フレーム後に届く
    lastChestScan = now;
}
PluginSDK::InventorySnapshot chest = ctx()->Inventory.ReadSnapshot(kItemContainerInventoryId);
if (chest.Ready && chest.Value.Grid.Valid) {
    for (const auto& item : chest.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: 画面上のアイテムの矩形
    }
}
```

契約の詳細:

- **IDでのみ読み取られます。** `Get(10004)`、`GetItems(10004)`、`ReadSnapshot(10004)`はこのIDに応答しますが、`GetAll()`がこれを列挙することはありません (`GetAll()`を走査するプラグインは、プレイヤーインベントリではないグリッドをすべて開いているスタッシュとみなします。そして宝箱のウィンドウでCtrl+クリックすると、そのアイテムを取ってしまいます)。ホストは、`Scan(10004)`が呼ばれたときにウィンドウを読み取り、NPCショップとは違って、ウィンドウが開いている間はすべての全体スキャンでも読み取ります。そのスキャンを誰がリクエストしたか (ホスト自身か、どのプラグインか) は問いません。`10004`が公開されている間は、他のインベントリのスキャンでも再び読み取られます。自分で全体スキャンを実行しない場合は、描画している間`Scan(10004)`を (250〜1000 msごとに) 呼び続けてください。
- **ウィンドウを閉じたとき。** 読み取り結果を変えるのはスキャンだけです。ウィンドウを閉じた後は、`Scan(10004)`または全体の`Scan(-1)`が`10004`を削除します。他のインベントリのスキャンでは、最後の読み取り結果が`Get` / `GetItems`向けに`Grid.Valid == false`、すべての`ScreenValid == false`、インベントリ自体の`Address`が0の状態で残り、このとき`ReadSnapshot(10004)`は`Ready`になりません。何らかのスキャンが実行されるまでは、最後の読み取り結果はまったくそのまま、`Grid.Valid`のまま残ります。
- **すべてのアイテムが矩形を持ちます。** 宝箱のグリッドは均一 (War Spoilsでは12x12) なので、`Grid.Valid`が`true`である読み取り結果では、すべてのアイテムで`ScreenValid`が`true`になります。
- **Mod。** `item.Address`は、すべての`ReadItem*`呼び出しと`ReadItemMods`で使えます。`10004`が消えたとき、またはエリアが変わったときは、`item.Address`をキーに保持しているものを破棄してください。ゲームはアイテムのアドレスを再利用するためです。
- これはデータレベルの契約です (ABIの変更なし、SDKはv6のまま)。旧ホストはこのIDを公開せず、その`GetName(10004)`は`"Inventory_10004"`を返すため、プラグインは自分がどのホストで動作しているかを判別できます。

### マーチャントタブ — 予約ID `10100+` (desktop 395+)

プレイヤー自身のマーチャントショップのタブ、つまりプレイヤーの隠れ家にいる商人Angeの **"Manage Shop"** ウィンドウのタブは、予約ID `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k` (`10100 + k`、kは0から`PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT - 1` = 63まで) の下に合成されたインベントリとして公開され、`GetName()`はどれに対しても`"MerchantTab"`を返します。読み込まれたタブはウィンドウを閉じた後も読み取れるため、プラグインはアイテムにホバーすることなく、プレイヤーの出品をその価格やロック (`ReadItemListing`、下記) と一緒に表示できます。

```cpp
// タブを表示している間は、毎フレームではなく250-1000 msごとにリクエストする。
if (now - lastMerchantScan >= std::chrono::milliseconds(500)) {
    ctx()->Inventory.ScanMerchantTabs();   // 非同期: 読み取り結果は1〜2フレーム後に届く
    lastMerchantScan = now;
}
for (int k = 0; k < PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT; ++k) {
    const int id = PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k;   // kは画面上のタブ番号ではない
    PluginSDK::InventorySnapshot tab = ctx()->Inventory.ReadSnapshot(id);
    if (!tab.Ready) continue;                      // 読み込まれていない、または直近5秒間リクエストされていない
    if (tab.ScanStamp == lastStamp[k]) continue;   // 前回このタブを読んでから新しいものはない
    lastStamp[k] = tab.ScanStamp;
    for (const auto& item : tab.Value.Items) {
        // このスキャンのアドレスで今すぐ読む: ゲームは出品の状態が変わるたびに
        // 出品中のアイテムのエンティティを置き換える。
        PluginSDK::ItemListing listing = ctx()->Inventory.ReadItemListing(item.Address);
        // 結果は (id, item.SlotX, item.SlotY, item.Path) をキーに保持し、item.Addressでは決して保持しない。
        // item.ScreenValid: このタブが画面に表示されている間のitem.ScreenX / ScreenY / ScreenW / ScreenH
    }
}
```

契約の詳細:

- **IDでのみ、要求に応じて読み取られます。** `Scan(id)`、`Get`、`GetItems`、`ReadSnapshot`はマーチャントIDを受け付けますが、`GetAll()`がこれらを列挙することはありません。出品中のアイテムをCtrl+クリックするとショップから取り下げられてしまうため、マーチャントタブを決してスタッシュとして扱わないでください。範囲の判定には`PluginSDK::IsMerchantTabInventoryId(id)`を使います。
- **自分の隠れ家でのみ、プレイヤーが表示したタブのみ。** ゲームは、隠れ家に入った後にプレイヤーがManage Shopウィンドウでそのタブを初めて表示したときに、タブのアイテムを読み込みます。それまでタブは存在せず、空なのではありません。プレイヤーにManage Shopを開いて各タブを一度ずつクリックしてもらってください。隠れ家を出るとすべてのタブが消え、戻った後は各タブを再び表示する必要があります。読み込まれたタブは、ウィンドウを閉じた状態でも読み取れます。
- **数値kは画面上のタブ番号ではなく**、IDは画面上のタブの順序について何も示しません。上の例のように範囲全体を調べてください。
- **リクエストを続けてください。** タブが公開されるのは、直近5秒以内にいずれかのプラグインがマーチャントタブをリクエストしている間だけで、公開のたびにタブは読み直されます: ゲームはウィンドウが閉じている間も出品中のアイテムのエンティティを置き換えることがあるためです。5秒より古い読み取り結果は、スキャンがもう実行されていなくても、`Get`、`GetItems`、`ReadSnapshot`からは存在しないものとして扱われます。そのため、表示している間は250〜1000 msごとにリクエストを続けてください。
- **複数のタブ: `ScanMerchantTabs()`。** 複数のタブを公開された状態に保つ方法は`ScanMerchantTabs()`だけです: これは最初のIDをリクエストして、プラグインがマーチャントタブを必要としていることをホストに伝え、続いて全体スキャンをリクエストし、それが読み込まれた各タブを読み取ります。1つのマーチャントIDに対する`Scan(id)`はそのタブだけを読み取り、ほかのタブは5秒以内に消えます。これは、すでに`Ready`になったことを確認した1つのタブだけを表示するプラグインでのみ使ってください。同じフレーム内の2つの`Scan(id)`リクエストは互いを置き換えます (desktop 426より前のホストは保留中のリクエストを1つしか保持しません)。そのため`Scan(10100); Scan(10101);`は`10101`だけを読み取ります。読み込まれたタブを探すために、64個のIDを`Scan(id)`で1フレームに1つずつ調べないでください: スキャンのたびにゲームのUIツリー全体をたどります。
- **アイテムのアドレスは変わります。** ゲームは出品を更新するたびに (アイテムが出品されたとき、短い編集猶予が終わったとき、ロックが終わったとき) 出品中のアイテムのエンティティを置き換えます。保持するものはタブID + `SlotX` / `SlotY` + `Path`をキーにし、決して`Address`をキーにしないでください。また、`ReadItemListing`、`ReadItemGrantedSkills`、その他の`ReadItem*`呼び出しには、直近1秒以内のスキャンで得た`Address`だけを渡してください。
- **矩形は画面上にあるときだけ。** `Grid.Valid`、そして各アイテムの`ScreenValid`と`ScreenX` / `ScreenY` / `ScreenW` / `ScreenH`は、そのタブのグリッドが画面に表示されている間だけ設定されます。このグリッドのセルは正方形とは限りません: `Grid.CellSize`ではなく、アイテム自身の矩形を使ってください。
- これはIDについてのデータレベルの契約です (ABIの変更なし、SDKはv6のまま)。旧ホストはこれらのIDを公開せず、その`GetName(10100)`は`"Inventory_10100"`を返します。これらのIDより前のホストは、読み込まれたタブを負のIDで`GetAll()`に列挙していました: それには頼らないでください。

### 出品の読み取り (`ReadItemListing`) (desktop 395+)

`ReadItemListing(item)`は、1つのアイテムの出品情報をゲームから読み取ります: アイテムに付いているノート、そのノート内の価格、アイテムのロック状態です。呼び出しのたびにゲームを読み直し (何もキャッシュされません)、どのスレッドからでも呼べます。`item`は直近1秒以内のスキャンで得たインベントリアイテムの`Address`、または地面のWorldItemです。

```cpp
PluginSDK::ItemListing l = ctx()->Inventory.ReadItemListing(item.Address);
if (!l.Supported) {
    // 旧ホスト: この呼び出しは存在しない。
} else if (l.Status == 1) {
    if (l.HasPrice) {
        // "~b/o 75 divine": l.PriceKind == PSDK_LISTING_PRICE_BO, l.Amount == 75.0, l.Currency == "divine"
    }
    if (l.Locked) {
        // ゲームが南京錠を表示している。l.LockUntilUnixはそれが消える時刻の推定。
    }
} else if (l.Status == -2) {
    // ホストは今ゲームメモリを読めない: 後で再度リクエストする。
}
```

| `ItemListing`のフィールド | 意味 |
|---|---|
| `Supported` | この呼び出しより古いホストでは`false` (`HasItemListing()`で事前に分かります) |
| `Status` | `1`読み取り成功 (ノートのないアイテムも含む)。`-1`読み取り不能 (そのアドレスにもうアイテムがない、またはホストが信頼しない値)。`-2`ホストは今ゲームメモリを読めない (ゲームがない、またはこのゲームバージョンのゲームデータがまだない): 後で再度リクエストしてください。他のフィールドは`1`のときだけ設定されます |
| `HasNote` / `Note` | アイテムにノートが付いている。`Note`はノート全体、UTF-8 |
| `PriceKind` | ノートの先頭の語 (大文字小文字を区別せずに比較): `PSDK_LISTING_PRICE_BO` (`~b/o`)、`PSDK_LISTING_PRICE_PRICE` (`~price`)、`PSDK_LISTING_PRICE_ABO` (`~a/b/o`)、`PSDK_LISTING_PRICE_EABO` (`=a/b/o`)、`PSDK_LISTING_PRICE_SKIP` (`~skip`、価格には決してならない)、`PSDK_LISTING_PRICE_NONE` (ノートがない、または別の語) |
| `HasPrice` / `Amount` / `Currency` | ノートに価格が含まれている: `Amount`は0より大きく、整数とは限らない (`5.5`、`1/2` = 0.5)。`Currency`はノートに書かれたとおりの通貨コード (下記) |
| `Locked` / `LockUntilUnix` | ゲームがアイテムに南京錠を表示している。`LockUntilUnix`はロックが終わる時刻 (unix秒、0 = なし) で、推定値 (下記) |
| `EditGrace` | ゲームはこの出品を、価格変更後ロックが始まる前の短い編集猶予中としてマークしている |
| `Secured` | ゲームはこの出品を、購入者によって確保されたものとしてマークしている |
| `CannotRemove` | ゲームはこの出品を、出品者が今は取り出せないものとしてマークしている |

- **ロックの終了時刻は推定値です。** `Locked`はゲームの南京錠をそのまま反映します。ゲームのサーバーは更新によってロックを解除し、それは`LockUntilUnix`より早いこともあります。終了時刻がすでに過ぎているのに`Locked`である場合、その更新がまだ届いていないことを意味します。秒単位でカウントダウンするのではなく、次のスキャンの後に出品を読み直してください。
- **`EditGrace`、`Secured`、`CannotRemove`**は、ゲームが出品に保持しているマークを反映します。ゲームからのヒントとして表示してください: プレイヤーにアイテムの価格変更や取り出しを許すかどうかを決めるのはゲームです。
- **通貨コード。** `Currency`はノートに書かれたとおりのコードで、例えば`"divine"`です: 文字列で照合してください。数値の通貨IDはありません。手入力されたノートには1〜31文字のASCIIの任意の語が入り得るため、知らないコードは不明として扱ってください。執筆時点でのゲーム自身の価格リストのコードを、その順序で示します:

| コード | 通貨 |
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

- **生の呼び出し。** `HostAbi::read_item_listing(item, &abi, note, note_size)`: まず`abi.size_bytes = sizeof(ItemListingAbi)`を設定してください。ホストは最大でそのバイト数だけ書き込み、書き込んだバイト数を`size_bytes`に書き戻し、それ以降のバイトには触れません。ノートはNUL終端され、収まるように文字の境界で切り詰められて届きます。`note`がNULL、または`note_size`が0の場合は、ノート全体の長さである`abi.note_bytes`だけを求めます。戻り値は上記の`Status`と同じで、`abi`がNULLの場合やその`size_bytes`が`flags`をカバーしない場合は`0`です。`ReadItemListing`はこれらすべてを代わりに行い、ノートが1 KiBに収まらないときは再度リクエストします。

### アイテムが付与するスキル (`ReadItemGrantedSkills`) (desktop 395+)

スキルを付与するアイテムがあります: 複数のスキルのうち1つがロールされたアミュレット、スタッフ、セプターなどです。`ReadItemMods`はその背後にあるModを示しますが、スキルそのものは示しません。`ReadItemGrantedSkills(item)`はスキルそのものを、それぞれのジェムのレベルと一緒に列挙します。どのアイテムにも使えます: 装備中、バックパックやスタッシュタブの中、マーチャントタブの中、または地面 (WorldItem)。

```cpp
PluginSDK::GrantedSkillList g = ctx()->Inventory.ReadItemGrantedSkills(item.Address);
if (g.Supported && g.Status > 0) {
    for (const PluginSDK::GrantedSkill& s : g.Skills) {
        // s.Name:  ゲームの言語でのジェムの名前、UTF-8 (通常はスキルの名前)
        // s.Path:  メタデータパス、"Metadata/Items/Gems/SkillGem..." (大文字小文字を区別せずに比較する)
        // s.Level: 1-40、読み取れないときは-1
    }
}
```

- `Status`: スキルの数 (`Skills`にアイテムの順序で入っています)。`0`はアイテムがスキルを付与しない (ベルト、ほとんどのアイテム)。`-1`は読み取り不能。`-2`はホストが今ゲームメモリを読めない: 後で再度リクエストしてください。この呼び出しより古いホストでは`Supported`が`false`です (`HasGrantedSkills()`で事前に分かります)。
- `Name`はジェムの名前で、通常はスキルの名前と同じですが、スキル自身の名前より短いことがあります (例えばセプターの"Skeletal Warrior"はスキル"Skeletal Warrior Minion"のもの)。名前はゲームの言語で届きます (下記の「ローカライズされたアイテムテキスト」を参照)。言語によって変わらないキーが必要なら`Path`を使い、大文字小文字を区別せずに比較してください (ゲームは一部のパスを小文字の`items`で書きます)。
- ホストが読み取れないとき`Level`は-1ですが、エントリの残りは有効です。
- ジェムのエンティティである`GemEntity`は、`item.Address`と同じく、ゲームがアイテムを送り直すたびに変わります: 保持しないでください。
- 呼び出しのたびにゲームを読み直します: アイテムのスキルは毎フレームではなく一度だけ読んでください (マーチャントタブでは新しいスキャンごとに一度)。
- **生の呼び出し。** `HostAbi::enumerate_item_granted_skills(item, cb, userdata)`はスキルごとに`GrantedSkillAbi`を1つ訪問し (その文字列はコールバック中だけ有効。`cb`が0を返すと停止。`cb`がNULLなら数えるだけ)、訪問した数、または上記と同じ-1 / -2を返します。

### "The Well of Souls"ウィンドウ (`ReadUnveilOptions`) (desktop 396+)

The Well of Soulsは、アイテムの未公開のModを公開するウィンドウです: プレイヤーはアイテムを井戸のスロットに置いてRevealを押し、ゲームが3つのModを提示し、プレイヤーはそのうち1つをクリックしてConfirmを押します。画面上のテキストにはティアが含まれません。`ReadUnveilOptions()`は画面上の提示を列挙し、それぞれについてMods.datの行、ロールされた値、スロット内のアイテムに対するティア (ゲームの詳細ツールチップと同じ番号付け) を返します。呼び出しのたびにゲームを読み直し (何もキャッシュしません)、どのスレッドからでも呼べます。

```cpp
// ウィンドウが開いている間: 毎フレームではなく1秒に数回。
if (now - lastWellRead >= std::chrono::milliseconds(250)) {
    lastWellRead = now;
    PluginSDK::UnveilOptionList offers = ctx()->Inventory.ReadUnveilOptions();
    if (offers.Supported && offers.Status > 0) {
        for (const PluginSDK::UnveilOption& o : offers.Options) {
            // o.Index: ゲームのオプション番号 (表示順に0, 1, 2)。o.Selected: クリックされた提示
            // o.Id / o.Hash32 / o.Level / o.GenerationType (1 プレフィックス、2 サフィックス): そのMods.datの行
            // o.Tier / o.TierCount: 1 = スロット内のアイテムのクラスで最良。0 = ティアなし
            // o.ItemEntity: スロット内のアイテム
            std::string line = std::to_string(o.Index) + " " + o.Id + " T" + std::to_string(o.Tier);
            for (int32_t v : o.Values) line += " " + std::to_string(v);   // ロールされた生の値
            ctx()->Log.Info(line.c_str());   // クロスボウでは "0 LocalAddedLightningDamageTwoHand6 T5 3 97"
        }
    }
}
```

契約の詳細:

- **画面上の提示だけ。** `Status`: 提示の数 (`Options`にゲームのオプション順で入っています)。`0`は画面上に提示がない (ウィンドウが閉じている、開いているがまだRevealされていない、または見つからない)。`-1`は読み取り不能 (ホストが信頼しない値。部分的なリストは決して返しません)。`-2`はホストが今ゲームメモリを読めない (ゲームがない、またはこのゲームバージョンのゲームデータがまだない): 後で再度リクエストしてください。`-1`は一時的なこともあります (Reveal、再抽選、クリックと重なった読み取り): 最後に得た正しいリストを保持し、次のポーリングで再度リクエストしてください。この呼び出しより古いホストでは`Supported`が`false`です (`HasUnveilOptions()`で事前に分かります)。ゲームはウィンドウを閉じた後や次のRevealの前にも最後の提示をメモリに保持しますが、この呼び出しはそれを決して報告しません。
- **ウィンドウが開いている間にポーリングしてください。** 多くても1秒に数回 (250–500 msごと) で、毎フレームではありません。Revealのアニメーション中は提示が1つずつ現れるため、数回の呼び出しの間に数が1から3へ増えることがあります。呼び出しのたびにゲームのUIをそのルートから検索する (ルートからの`FindElements`と同じ) ので、井戸が開いている可能性のある場所でだけポーリングし、できれば`DrawUI`から毎フレーム呼ばないでください。
- **提示は`Index` (と`Hash32`) で識別し**、アドレスでは決して識別しないでください: ゲームはRevealのたびに新しい提示要素を作り、同じアイテムには同じModが再び提示されます。`Selected`はプレイヤーがクリックした提示 (まだConfirmを押していない) で`true`になり、選択される提示は多くても1つです。
- **Mod。** `Id`、`Hash32`、`Level`は、そのMods.datの行の`Id` (ASCII)、`HASH32`、`Level`です: `Hash32`または`Id`で照合し、画面上のテキストでは決して照合しないでください。`GenerationType`はプレフィックスなら1、サフィックスなら2、または3 (Mods.datのGenerationType 3) です。それ以外の種類のModがあると呼び出し全体が`-1`になります。`AffixName`はゲームの言語での接辞名で、UTF-8です (下記の「ローカライズされたアイテムテキスト」を参照)。
- **`Tier`**は、ゲームの詳細アイテムツールチップ (Alt) がそのアイテムのそのModに表示する番号で、1 = 最良です。スロット内のアイテムのクラスについて、POEFixerのクラス別Modカタログから得られます。`TierCount`はそのクラスでそのModが持つティアの数です。`0` (`TierCount`も0) はティアなしを意味します: ティアのないMod (Amanamu、Ulaman、KurgalのリッチのModはステータスごとに1行しかありません)、カタログがこのクラスについて載せていないMod、またはスロット内のアイテムを読み取れなかった場合です。ゲームのパッチ後、ティアはホストのModカタログと同じだけ最新です。
- **`Values`**は、Modのロールされた生のステータス値で、そのステータスの順に並びます (最大8個)。`ReadItemMods`がアイテムのModを返すのと同じです: "Adds 3 to 97 Lightning Damage"は`{3, 97}`です。画面上で倍率がかかって表示されるステータスもあり、例えばクリティカルヒット率+1.56%は`156`です。
- **スロット内のアイテム。** `ItemEntity` (どの提示でも同じ) は井戸のスロットにあるアイテムで、ホストが読み取れなかったときは0です (そのとき`Tier`はすべて0)。`ReadItemMods`、`ReadItemPath`、その他の`ReadItem*`呼び出しに渡してください。ウィンドウが開いている間、ゲームはアイテムを送り直すので、最新の呼び出しから取り、保持しないでください。スロットはインベントリでもあり、`Unveiling1`という名前のものです: `GetAll()`の中から`GetName(inv.InventoryId)`でそのIDを探し (現在のゲームでは34ですが、ゲームのインベントリIDはパッチで変わることがあるので名前で探してください)、それから`Scan(id)`を呼び、1〜2フレーム後に`GetItems(id)` / `ReadSnapshot(id)`を使います (読み取る間は`Scan(id)`を呼び続けてください)。これはRevealの前でも、ウィンドウを閉じた後でも使えます: アイテムはスロットに残ります。アイテムの未公開のModは、`ReadItemMods`ではMods.datの行`VeiledPrefix`または`VeiledSuffix`として読めます。
- **生の呼び出し。** `HostAbi::enumerate_unveil_options(cb, userdata)`は提示ごとに`UnveilOptionAbi`を1つ、ゲームのオプション順に訪問し (その文字列はコールバック中だけ有効。`cb`が0を返すと停止。`cb`がNULLなら数えるだけ)、訪問した数、または上記と同じ0 / -1 / -2を返します。ほかのビジター構造体と違い、`UnveilOptionAbi`は末尾に向かって拡張されることがあります: 最初のフィールド`size_bytes`はホストの構造体のサイズで、フィールドは`size_bytes`の範囲内に完全に収まるときだけ存在します。`ReadUnveilOptions`がこれを代わりに処理します: 古いホストでは、その構造体より後ろのフィールドは既定値のままです。

### アイテムMod: 2つのAPI、2つのスコープ

`ComponentsService::ReadMods(addr)`が返すのは要約フラグのみです (`IsCorrupted`, `IsRelic`, `IsSplit`, `IsMirrored`, `IsSynthesised`, `IsIdentified`, `Rarity`, `ItemLevel`, `RequiredLevel`, `CraftedModCount`)。種類ごとのModリストは**含まれません**。

完全な情報 (要約 + Modリスト) が必要なら、`InventoryService::ReadItemMods(entityAddr)`を使ってください。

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

すでにアイテムアドレスを保持している場合に再スキャンよりも安価なエンティティごとの直接読み取り:

```cpp
int          rarity = ctx()->Inventory.ReadItemRarity(item.Address);
int          stack  = ctx()->Inventory.ReadItemStackCount(item.Address);
std::string  base   = ctx()->Inventory.ReadItemBaseTypeName(item.Address);
std::string  uniq   = ctx()->Inventory.ReadItemUniqueName(item.Address);
std::string  path   = ctx()->Inventory.ReadItemPath(item.Address);
```

**インベントリAPI経由の地面アイテム。** 上記の5つの`Inventory.ReadItem*`読み取り (および`ReadItemMods`) は、インベントリアイテムのアドレスと、WorldItemコンテナのアドレスの両方を受け付けます。コンテナのアドレスは読み取り前に自動的に内側のアイテムへ解決されるため、同じプラグインコードパスがバッグの中のアイテムにも地面のアイテムにも動作します:

```cpp
// `addr` may be either an inventory item address or a WorldItem container.
PluginSDK::ItemMods im = ctx()->Inventory.ReadItemMods(addr);
int          rarity   = ctx()->Inventory.ReadItemRarity(addr);
std::string  baseName = ctx()->Inventory.ReadItemBaseTypeName(addr);
```

内側のアイテムのコンポーネントアドレスが直接必要な場合 (例えば`ctx()->Components.ReadStack(...)`を呼び出したり、ソケットをたどったりする場合)、代わりにセクション7の`Entities.GetWorldItemInner`を使ってください。

**ゲーム内スタイルのModテキスト + ベース / 集計スタット (v6, 2026-06-24)。** 任意のstatキーをゲーム内ツールチップと同じテキストにフォーマットし、アイテムのベース防御値と集計マップ/ウェイストーンプロパティを読み取ります。

```cpp
// Modをゲームが表示する形式でレンダリングする ("19% increased Monster Damage")。
for (const auto& m : im.ExplicitMods) {
    std::string text = ctx()->Inventory.FormatStat(m.StatKey, m.Value0, m.Value1);
    if (!text.empty()) { /* draw `text` */ }
}

// アイテムのベース防御値。EnergyShieldはゲーム内 (計算済み) の値。
// Ward/Armour/Evasionはアイテムのベース値。アイテムにArmourコンポーネントが
// ない場合 (通貨、ジェム、ジュエリー、ウェイストーンなど) はValid == false。
PluginSDK::ItemBaseStats bs = ctx()->Inventory.ReadItemBaseStats(item.Address);
if (bs.Valid) { /* bs.EnergyShield, bs.Ward, bs.Armour, bs.Evasion */ }

// statIdをキーとした集計スタット — 例: ウェイストーンのItem Rarity (8103)、
// Pack Size (8104)、Monster Rarity (8105)、Monster Effectiveness (8106)、
// Waystone Drop Chance (8107)。
for (const auto& [statId, value] : ctx()->Inventory.ReadItemAggregatedStats(item.Address)) {
    // statIdを自分でラベルにマッピングする; 値は符号付きパーセント
}
```

`FormatStat`はホストの`.csd` stat-descriptionセット (初回使用時にダウンロード) を使うため、そのデータが準備できるまでは空文字列を返します — 生の`Mod`フィールドにフォールバックしてください。`ReadItemBaseStats` / `ReadItemAggregatedStats`はどちらもインベントリアイテムのアドレスとWorldItemコンテナのアドレスの両方を受け付けます。 値は `Mod` にあるまま渡してください。テキストの数値はゲームが表示する単位になります（`base_life_regeneration_rate_per_minute` の 1746 は `29.1 Life Regeneration per second`）。

**ローカライズされたアイテムテキスト (ホスト 347+)。** ベースタイプ名とMod名は、ゲームクライアントの言語のUTF-8で返されます: `InventoryItem.BaseTypeName`、`ReadItemBaseTypeName`、`Mod.AffixName`、`Base.BaseTypeName`、`Flask.BaseType`、`Charm.BaseType`、`MonsterMod.Name`。`Player.Name`もUTF-8です。韓国語クライアントでは、Seal Relicは`Seal Relic`ではなく`인장 유물`になります。347より前のホストは、非ASCII文字をすべて`?`に変換していました (`?? ??`)。`InventoryItem.UniqueName`と`ReadItemUniqueName`は、どのゲーム言語でも英語です: ユニークの固有名 (未鑑定のものはアートから名前が付けられます)、または鑑定済みレアのランダムな名前です。そのため、ここに名前があってもユニークとは限りません。`Flask.Name`と`Charm.Name`は、アイテムにその名前があればそれを、なければローカライズされたベースタイプを保持します。`Path`、`Mod.Name`、`Mod.StatKey`、`Mod.Id`はASCII識別子のままです。これらの文字列はバイト単位で比較するか、ASCII文字だけ大文字小文字を無視して比較してください: 素の`char`に対する`std::tolower`はUTF-8を扱えません。`Ui.FindPanelByStringId`もUTF-8のIDで比較します。これは`Ui.GetText` / `Ui.GetStringId`が返すのと同じ形式です。

`FormatStat`は常に英語を返します。`FormatStatLocalized`は同じテキストを選んだゲーム言語で返すため、プラグインはプレイヤーがゲーム内で見ている表示と照合できます:

```cpp
// "Korean", "Russian", "Simplified Chinese", ... または "ko", "ru", "zh-CN", ...
bool pending = false;
std::string ko = ctx()->Inventory.FormatStatLocalized(m.StatKey, m.Value0, m.Value1, "Korean", &pending);
if (pending) {
    // ホストはまだこの言語をロード中です: 後のフレームで再度呼び出し、空の結果はキャッシュしないでください。
} else if (ko.empty()) {
    // テキストなし: 不明な言語またはstat、.csdセットのロードに失敗したホスト、または347より前のホスト。
}
```

言語: `English`、`French`、`German`、`Portuguese`、`Russian`、`Thai`、`Traditional Chinese`、`Simplified Chinese`、`Spanish`、`Korean`、`Japanese` (大文字小文字は区別しない)、または短いコード`en`、`fr`、`de`、`pt`/`pt-BR`、`ru`、`th`、`zh-TW`、`zh-CN`、`es`、`ko`、`ja`。`nullptr`、`""`、`"English"`は`FormatStat`のテキストを返します。ホストの`.csd`セットのロード後、ある言語を初めて要求すると、その言語はバックグラウンドで解析されます (1秒よりずっと短い時間)。それまでは、呼び出しは空文字列を返し、`pending`が設定されます。ホストはすでにダウンロードしている`.csd`ファイルからテキストを取り、このファイルには全言語が含まれているため、追加のダウンロードはありません。ゲームが翻訳していないstatは、ゲーム内と同じく英語のテキストのままです。`stat_descriptions.csd`を読み取れないホストは、すべてのstatを英語で返します。desktop 371以降、クライアントの言語は`ctx()->Lang.GameLanguage().csdName`です (§5、「プログラムの言語とゲーム言語」)。旧ホストはそれを検出しません: 必要な言語を渡してください。たとえば、Highlight Itemsのラベルをすでに認識しているプラグインは、クライアントの言語を知っています。

### フラスコとチャーム

`ctx()->Flasks`は、ユーティリティベルト (`Inventory[12]`) の上に用意された便利なビューです。各フラスコ/チャームのチャージ数、アクティブ状態、使用ごとのコストをまとめて提供するため、Chargesコンポーネント、プレイヤーのBuffs、インベントリグリッドを自分で組み合わせる必要はありません。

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

`GetFlask(slot)` / `GetCharm(slot)`は、範囲外またはゲーム外では`std::nullopt`を返します。装備されているが空のスロットは、`Valid == false`の値を返します。`AllFlasks()` / `AllCharms()`は、空のものも含めて常に`FlaskSlotCount()` / `CharmSlotCount()`件 (POE2では2 / 3) を返すため、ベルト上の位置でインデックスできます。

| `Flask`フィールド | 意味 |
|---|---|
| `ChargesCurrent`  | 現在蓄えられているチャージ数 |
| `PerUseBase`      | 1回の使用に必要なチャージ数 (素の値) |
| `PerUseEffective` | フラスコ自身の「使用チャージ増加」Modを適用した後の`PerUseBase` |
| `Usable`          | `PerUseBase > 0 && ChargesCurrent >= PerUseEffective` |
| `Active`          | フラスコのバフが現在有効 (プレイヤーのBuffsから) |
| `IsLife` / `IsMana` | フラスコの種類 (両方falseなら将来のユーティリティフラスコ) |
| `Name` / `BaseType` / `Path` | 表示名 (ユニーク名 → ベース名の順にフォールバック)、ベースタイプ、メタデータパス |
| `EntityAddress`   | アイテムエンティティ — Modリストを得るには`ReadItemMods`に渡します |
| `ModCount`        | アイテムが持つModの数のヒント |

`Charm`は、`PerUseEffective`、`Usable`、`IsLife`、`IsMana`を除いた同じフィールドを持ちます。

**Modリストの読み取り。** フラスコ/チャームのModはインラインでは保持されません — `ModCount`は単なるヒントです。実際のModを得るには、前の小節のインベントリModリーダーに`EntityAddress`を渡してください。

```cpp
if (auto f = ctx()->Flasks.GetFlask(0); f && f->Valid) {
    PluginSDK::ItemMods mods = ctx()->Inventory.ReadItemMods(f->EntityAddress);
    for (const auto& m : mods.ExplicitMods) { /* m.AffixName, m.StatKey, m.Value0 */ }
}
```

**制限。** `PerUseEffective`が適用するのは、フラスコ*自身の*「使用チャージ増加」Modだけです。プレイヤー全体のパッシブstat `flask_charges_used_positive_percentage`はまだ織り込まれていないため、パッシブによって使用チャージが増える場合、`PerUseEffective`は実際より少なく見積もられることがあります。`ChargesCurrent`、`Active`、Modリストは正確です。

---

## 9. UIツリー

ゲームのUIツリーは`uintptr_t`の要素アドレスとして公開されています。ルートから開始し、子をたどり、要素フィールドを読み取ります。

既知のパネルを探すきれいな方法は、どのクライアント言語でも同じコントロール名 (後述) を使うことです。一方、`FindPanelByStringId`はローカライズされたテキストを比較し、対象は親の直接の子だけです:

```cpp
uintptr_t gameUiRoot = ctx()->Ui.GetGameUiRoot();
auto shops = ctx()->Ui.FindElements(gameUiRoot, "NPCBuyWindow", PluginSDK::UiMatchKind::ControlName,
                                    /*maxDepth*/ 2, /*visibleOnly*/ true, /*maxResults*/ 1);
uintptr_t shopPanel = shops.empty() ? 0 : shops[0];
if (shopPanel) {
    // panel is on-screen
}
```

名前がわからない場合の手動ツリーウォーク:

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

`GetStringId`と`GetText`は同じフィールドを読み取ります: 要素の表示テキストで、クライアントの言語のUTF-8です (英語クライアントでは`Highlight Items`、韓国語クライアントでは`아이템 강조하기`)。言語に依存しない識別子ではないため、照合するIDはクライアントのすべての言語について把握しておく必要があります。代わりに要素のコントロール名で照合する (後述) か、構造で要素を見つけてください。

> `ctx()->Sekhema.GetUiStringId()`も同じフィールドを読み取り、255バイトで切り詰めます。`SekhemaHelper`はこれでトライアルHUDの数値を読み取ります。新しいプラグインでは`GetText()`を使ってください。

### コントロール名と検索 (`GetControlName`、`FindElements`)

多くのUI要素は**コントロール名**も持っています: エンジン内部での要素名 (`death_screen`、`respawn_button`、`NPCBuyWindow`) で、クライアントのすべての言語で同じです。ボタンは通常コントロール名を持ちテキストを持たず、その子ラベルはテキストを持ちコントロール名を持ちません。コントロール名のない要素は`""`を返します。

```cpp
std::string name = ctx()->Ui.GetControlName(element);   // "" when the element has none
```

`FindElements`はルート以下を幅優先 (浅いものから順) で検索し、コントロール名がテキストと等しい要素 (`UiMatchKind::ControlName`)、コントロール名がそのテキストで始まる要素 (`UiMatchKind::ControlNamePrefix`)、またはローカライズされたテキストがそれと等しい要素 (`UiMatchKind::StringId`) を探します:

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

ホストはすべての呼び出しに上限を設けます: `maxDepth`は32に制限され、読み取る要素は最大4000個、1要素あたり調べる子は最大2048個です。`IsVisible()`は要素自身のフラグだけを確認しますが、`FindElements(..., visibleOnly = true)`は祖先チェーン全体を確認します。分かっている最小のルート (一度見つけたパネル) から検索し、毎フレーム検索しないでください: ツリー全体の検索には要素1つごとにメモリ読み取り1回のコストがかかります。コントロール名は実行中のゲームで調べます (要素ごとの`GetControlName`によるUIダンプ)。名前がゲームの`.ui`ファイルにある要素IDと等しいというのは良い最初の推測であって、規則ではありません。desktop 365より古いホストでは`HasControlNames()` / `HasFindElements()`がfalseで、両方の呼び出しが空の結果を返します。

---

## 10. レンダーと投影

3つの投影ヘルパー、2つの座標系。

**透視投影 (3Dワールド → 画面)** — ゲームがワールド内のオブジェクトを描画するのと同じ投影。ネームプレート、デバッグマーカー、ターゲットインジケータに向いています。

```cpp
float sx, sy;
if (ctx()->Render.WorldToScreen(e.WorldX, e.WorldY, e.WorldZ, sx, sy)) {
    ImGui::GetBackgroundDrawList()->AddCircleFilled({sx, sy}, 4.f, IM_COL32(255,0,0,255));
}
```

**アイソメトリック (グリッド → ミニマップ)** — 大マップやミニマップに描画するレーダースタイルのオーバーレイ用。可視マップのズーム、パン、回転を尊重します。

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

バッチ処理 (エンティティごとの関数呼び出しをスキップ) には、変換を一度取得してインライン投影します。

```cpp
PluginSDK::MapTransform t = ctx()->Render.GetLargeMapTransform();
if (t.IsVisible) {
    // dx = gx - t.PlayerGridX; dy = gy - t.PlayerGridY;
    // sx = t.CenterX + (dx - dy) * t.ScaleX;
    // sy = t.CenterY + ((z - snap.Player.TerrainHeight) * worldToGrid - (dx + dy)) * t.ScaleY;
}
// And ctx()->Render.GetMiniMapTransform() for the minimap.
```

これらの呼び出しのみで構築されたレーダーの動作例は`Plugins/Radar/src/Radar.cpp`を参照してください。

---

## 11. 地形と歩行可能グリッド

歩行可能グリッドはタイルあたり4ビットのビットマップで、プレイヤーが踏める地形セルを示します。ホストはエリア変更ごとにこれを更新し、プラグインはプラグインが解放するまで存続する安定したハンドル (RAII経由) を受け取ります。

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

`Width()`はセル数です。1バイトに2セルなので、1行は`Width() / 2`バイトです。`HeightGridHandle`は同じ形状ですが、タイルあたり1つの`float`を保持します (`Data()`は`const float*`、加えて`ElementCount()`と`SizeBytes()`)。

**ハンドル更新のために`OnAreaChange`を購読しないでください。** イベントはホストワーカーがエリア変更を検出したときに発火しますが、新しい歩行可能グリッドがまだパースされていない場合があります。1〜2フレームの間、古いポインタを保持してしまいます。代わりに、`DrawUI`内でフレームごとにポーリングしてください。

```cpp
auto current = ctx()->Terrain.GetWalkableGrid();
if (current.Data() != m_walkable.Data()) {
    m_walkable = std::move(current);   // swap when the host re-parses
}
```

これは安価です (ABI呼び出し1回 + ポインタ比較1回)。プロダクションバージョンは`Plugins/Radar/src/Radar.cpp`を参照してください。

他の地形アクセサ:

```cpp
bool  ok        = ctx()->Terrain.IsWalkable(gx, gy);
float worldZ    = ctx()->Terrain.GetTerrainHeight(gx, gy);
float worldToG  = ctx()->Terrain.GetWorldToGridConvertor();

ctx()->Terrain.EnumerateTgtLocations([](const PluginSDK::TgtLocation& loc) {
    // loc.Path, loc.TileX, loc.TileY, loc.X, loc.Y
    return true;  // continue
});
```

### 生成された部屋 (`GetAreaRooms`)

エリアは部屋 (`.arm`ファイル) から組み立てられます。`GetAreaRooms()`は現在のエリアの名前付き部屋を、各部屋の範囲と中心とともに列挙します。これはホストのビルトインレーダーが部屋ターゲット (`Resources/radar/room_targets.json`の`RoomPattern`) を照合するのと同じリストです。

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

- グリッドセルは`IsWalkable`、歩行可能グリッド、エンティティのグリッド位置で使われる単位です。
- `GridX` / `GridY`はレーダーの部屋ターゲットの起点となる点です。レーダーはパスを描画する前にこの点を歩行可能なセルにスナップします。中心自体が歩行不可能な場合もあるため、そこへのパスを求める前に同じ方法でスナップしてください。
- `IsWalkable(gx, gy)`は、`GetAreaRooms`を持つホスト (`Supported == true`) ではパックされた歩行可能グリッドを正しく読み取ります。旧ホストはそこで誤ったバイトを読み取ります。旧ホストもサポートする必要がある場合は、上で示したとおりに`GetWalkableGrid()`をデコードしてください。
- `Matches(pattern)`はレーダーの`RoomPattern`ルールを適用します: 名前全体が一致する必要があり、ASCIIの大文字小文字は区別されず、`*`は任意の文字の並びに一致し、それ以外のワイルドカードはありません。`"*Ritual*"`は`.../Rooms/Ritual_02.arm`に一致しますが、`"Ritual_02.arm"`は一致しません。空のパターンは何にも一致しません。
- ゲーム外、ロード中、そしてホストが新しいエリアをまだ読み取っている間は`Ready == false`です: このエリアの部屋はまだ分かっていません。前のエリアのリストを再利用せず、後のフレームで再度問い合わせてください。準備済みのリストが空のこともあります。旧ホストでは`Supported == false`です。
- リソースパスを持たない部屋は列挙されません。すべてのマップで、すべてのリーグメカニクスがそれ自体の部屋になっているわけではありません。

`GetAreaRooms()`はすべての部屋をコピーします (40部屋の一般的なエリアで約2 µs、200部屋で約10 µs)。リストが変わったときだけコピーするには、最後の結果を保持し、その`Revision`を`GetAreaRoomsRevision()`と比較してください。0以外のリビジョンは公開された1つのリストを指し、プログラムの実行中に別のリストに対して再び使われることはありません。リストの準備ができていないときは、リビジョンは常に0です。

```cpp
// PluginSDK::AreaRooms m_rooms;  (a plugin member)
if (!m_rooms.Supported || ctx()->Terrain.GetAreaRoomsRevision() != m_rooms.Revision)
    m_rooms = ctx()->Terrain.GetAreaRooms();   // Ready, Revision, Rooms
```

---

## 12. イベント

ホストが発火するイベントを購読します。各`Subscribe`は`Token`を返し、後で`Unsubscribe`に渡せます。プラグインが無効の間、ホストはそのコールバックを一切呼び出しませんが、購読は保持します。次の`OnEnable`が戻ると、そのイベントが再び届きます。したがって、`OnEnable`で購読したものは`OnDisable`で`Unsubscribe`してください。一度も購読解除しない種類のイベント (下の2つのアタッチ系イベント) については、次の`OnEnable`が同じ種類を再び購読した時点でホストが以前の購読を終了するため、コールバックが二重になることはありません。プラグインをアンロードすると、残っている購読はすべて終了します。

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

4種類のイベントは`AreaChange`, `Frame`, `GameAttached`, `GameDetached`です。ディスパッチテーブルを構築したい場合は汎用の`Subscribe(EventKind, callback)`もあります。

`const_cast`が必要なのは、`Events`が内部トークンマップを変更するためです。基底クラスは`const Context*`を返すことで、他のサービスを誤って変更してしまうことを防ぎます。

### 購読のグループ化

プラグインが複数の購読を所有する場合、`ExamplePlugin`のパターンが有効化/無効化を対称に保つきれいな方法です — トークンとカウンタを単一の状態構造体にまとめ、すべてを1つの`SubscribeAll/UnsubscribeAll`ペアでルーティングします。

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

完全なパターンは`Plugins/ExamplePlugin/examples/ExampleEvents.h`を参照してください。

---

## 13. OverlayService — 入力キャプチャ、Uselessエンティティ、拡張エンティティスキャン

`ctx()->Overlay` は、ホスト全体の挙動を変更するプラグインごとのリクエストを3つ公開します。ホストはプラグインごとの状態を`this`ポインタをキーとして保持し、ホスト自身のビルトインフラグ (メインメニューの可視性、AutoCraftロック、ホストビルトインのマップからエンティティ追加ピッカー、他のすべてのプラグインのリクエスト) とORで集約します。プラグインの無効化/アンロード時に自動クリアされます — クラッシュしたプラグインやバグのあるプラグインが、オーバーレイを異常な状態に永続的に固定してしまうことはありません。

### SetIncludeSleepingEntities

デフォルトでは、`EntitiesService.Enumerate` と `Snapshot.Entities` は `EntityState::Useless` のエンティティを非表示にします (遠くにいる休眠中のモンスター/NPC/宝箱を除外するホストの「スリーピング」フィルター)。これによりフレームごとのスナップショットコストが制限されます — 典型的なエリアには、プラグインが気にしない数百のUselessエンティティが存在します。

エリアの完全なエンティティプールが必要なマップピッカーUIやデバッグビューア (まだアクティブでないエンティティをユーザーがクリックできるよう) では、フィルターをオフにしてください:

```cpp
ctx()->Overlay.SetIncludeSleepingEntities(true);
// これで ctx()->Entities.Enumerate は Useless エンティティ (死んだモンスター、
// 開いた宝箱など) も見えるようになります。ただし、ホストが遠くのエンティティを
// 読むようにはなりません: それは下記の SetEntityScanFlags(EntityScan::IncludeSleeping) です。
```

名前に反して、このリクエストは`EntityState::Useless`状態のエンティティを再び含めるだけで、ホストが読み取る範囲は広げません。**コスト:** 有効中はフレームあたり約+5〜15%のスナップショットCPU。必要でなければOFFのままにしてください。

### SetEntityScanFlags

デフォルトでは、ホストのエンティティリストはゲームの起きているエンティティのマップ (awake map、おおよそプレイヤー周囲のネットワークバブル) のエンティティを、デコレーションID (`>= 0x40000000`) を除いて保持します。`SetEntityScanFlags`は、いずれかのプラグインが要求している間、すべてのプラグインに対してホストが読み取る範囲を広げます (desktop 365+。古いホストでは`HasEntityScanFlags()`がfalseで、呼び出しは何もしません):

```cpp
using PluginSDK::EntityScan;
ctx()->Overlay.SetEntityScanFlags(EntityScan::IncludeSleeping);  // + sleeping map, decoration ids
ctx()->Overlay.SetEntityScanFlags(EntityScan::StashObjects);     // keep the stash-object list (§6); implies IncludeSleeping
ctx()->Overlay.SetEntityScanFlags(0);                            // drop the request
```

- `IncludeSleeping`: エンティティリストに、ゲームのスリーピングエンティティのマップ (`Entity::IsSleeping == true`) と、起きているエンティティのマップのデコレーションIDも含まれます。Uselessエンティティには引き続き`SetIncludeSleepingEntities(true)`が必要です。
- `StashObjects`: `GameService::EnumerateStashObjects`が応答します (そうでなければ`std::nullopt`を返します)。
- 未知のビットは無視されます。各呼び出しは、このプラグインの以前のフラグを置き換えます。

**コスト:** スリーピングエンティティのマップの読み取りは、密集したエリアにおけるホストのエンティティ走査で最もコストの高い部分であり、すべてのプラグインのスナップショットもそれに伴って大きくなります。フラグは必要な間だけ保持し (例: 町やハイドアウトでの`StashObjects`)、`SetEntityScanFlags(0)`で解除してください。

### SetWantsOverlayInput

オーバーレイウィンドウは通常**クリックスルー** (`WS_EX_TRANSPARENT`) です: すべてのマウスクリックは下のゲームにそのまま通過します。これは読み取り専用オーバーレイ (レーダー、ヘルスバー、DPS表示) の正しいデフォルトです — プレイヤーはオーバーレイに気づかずプレイを続けられます。

プラグインがユーザーに**オーバーレイ内の何かをクリック**させたい瞬間 — ポップアップの確認、マップ上のエンティティの選択、マーカーのドラッグ — そのデフォルトは機能しなくなります。`SetWantsOverlayInput(true)` は、ImGuiウィンドウがカバーしている場所でマウスクリックを消費するようホストに依頼します:

```cpp
ctx()->Overlay.SetWantsOverlayInput(true);
// ...
// 完了時 (ユーザーが選択した、ポップアップを閉じた、Escapeを押した):
ctx()->Overlay.SetWantsOverlayInput(false);
```

ホストのフレームごとのロジックは、カーソルが可視のImGuiウィンドウ上にある場所**のみ**クリックを消費します — それ以外の場所ではクリックスルーが維持されるため、プレイヤーはポップアップの周りで移動/攻撃/ルート収集を続けられます。

**スコープ (重要):**

- **マウスボタン (LMB/RMB):** YES — このフラグでゲートされます。
- **マウス位置/ホバー:** フラグに関わらず**常に**機能します。ホバーツールチップにはこのフラグは不要です。
- **キーボード:** ホストのWindowProc経由で**常に**プラグインに届きます。このフラグとは独立しています。`ImGui::IsKeyPressed(ImGuiKey_Escape)` はどちらの場合でも機能します。

### Background-draw-list の注意点 — マップピッカープラグインは必ずお読みください

`ImGui::GetBackgroundDrawList()` を使ってクリッカブルなマーカーを描画する場合 (レーダー/大型マップオーバーレイでよく使われます)、バックグラウンドドローリストにはImGuiウィンドウのバッキングがありません。ホストのヒットテストは `ctx->Windows` を走査し、カーソル下に何もないと判断してクリックスルーを再有効化します — マーカーは見えていますがクリックできません。

修正方法: ピッカーエリアをカバーする本物のImGuiウィンドウを開き、その中に `ImGui::InvisibleButton` を配置してください。ウィンドウがホストのヒットテスト対象となり、InvisibleButtonで `ImGui::IsItemClicked()` によるクリック検出が可能になります。スケッチ:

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

// ImGui::GetForegroundDrawList() (または GetWindowDrawList()) でマーカーを描画:
ImDrawList* dl = ImGui::GetForegroundDrawList();
ctx()->Terrain.EnumerateTgtLocations([&](const auto& tgt) {
    float sx, sy;
    if (ctx()->Render.GridToLargeMap(tgt.X, tgt.Y, 0.f, sx, sy)) {
        ImVec2 mp = ImGui::GetMousePos();
        bool hovered = std::hypot(mp.x - sx, mp.y - sy) < 12.f;
        dl->AddCircleFilled({sx, sy}, 8.f, hovered ? 0xFF00FFFF : 0xFFFFFF00);
        if (clickedThisFrame && hovered) {
            // ユーザーがこのPOIを選択した
        }
    }
    return true;
});
ImGui::End();
```

ピッカー領域だけをカバーする小さなウィンドウでも同様に機能します — ホストはサイズを気にしません。カーソル下に何らかのウィンドウがあるかどうかだけを確認します。

### 実用例 — マップからPOIを追加する

```cpp
class RadarPlugin : public PluginSDK::Plugin {
    bool m_pickerMode = false;

    void DrawUI() override {
        if (!ctx()->Game.IsInGame()) return;
        ImGui::SetCurrentContext((ImGuiContext*)ctx()->ImGuiContext);

        // ホットキートグル。キーボードはキャプチャ状態に関わらずプラグインに届くので、
        // オーバーレイがクリックスルーのときでも機能します。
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
        // ... ピッカーUI (ImGui::Begin + InvisibleButton パターンについては
        //     上記の Background-draw-list の注意点を参照)。
    }

    void OnDisable() override {
        // 念のため。ホストも無効化時にフラグをクリアしますが、
        // OnDisable と PluginManager の後処理の間に同期フレームが
        // 発火した場合に備え、明示的なクリーンアップで状態を一貫させます。
        ctx()->Overlay.SetIncludeSleepingEntities(false);
        ctx()->Overlay.SetWantsOverlayInput     (false);
    }
};
```

### 情報ウィンドウ: `PluginSDK::InfoWindow` (`PluginInfoWindow.h`)

情報 (カウンター、リスト、タイマーなど) を表示するウィンドウは、`ImGui::Begin` の代わりに `PluginSDK::InfoWindow` で描画します (desktop 366+)。すると、ホストが自身のウィンドウと同じ歯車ボタンを付けます: **ウィンドウを固定**、**ゲームオーバーレイモード** (オフ: ウィンドウがゲームの外に出て、ユーザーの画面上の好きな場所に置けます)、**位置をリセット**、**閉じる**。ホストはウィンドウの位置とサイズをゲーム内とゲーム外で別々に、さらに折りたたみ状態も、専用ファイルへプラグインIDとウィンドウIDをキーにして記憶します。そのため、プラグイン側でこのウィンドウの位置を保存する必要はありません。これを使うプラグインには desktop 366 が必要です (`tools/plugin_publish/plugins.json` の `min_host_version` 366)。

```cpp
#include "../../POEFixer/plugin_sdk/PluginInfoWindow.h"

void DrawUI() override {
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
    if (!m_showList) return;
    PluginSDK::InfoWindowOptions o;
    o.id = "list";                            // 固定値: [A-Za-z0-9_.-] の1〜48文字
    o.title = "Skill DPS";                    // ImGuiWindowFlags_NoTitleBar のウィンドウでは nullptr
    o.flags = ImGuiWindowFlags_AlwaysAutoResize;
    o.defaultPos = ImVec2(40, 200);
    o.legacyPos = ImVec2(m_oldX, m_oldY);     // 以前に保存した位置: ホストのストアを1度だけ初期化します
    ImGui::SetNextWindowBgAlpha(0.8f);        // ウィンドウ単位のスタイルはウィンドウの前に置きます...
    {
        PluginSDK::InfoWindow window(ctx()->Overlay, o, &m_showList);   // 閉じるで m_showList がクリアされます
        if (window) ImGui::Text("...");
    }                                         // ...ウィンドウはここで終わり: スタイルはこの後で pop します
    if (!m_showList) SaveSettings();
}
```

ルール:

- `DrawUI` からのみ呼び出してください。ウィンドウが閉じている、折りたたまれている、またはそのフレームで表示されない場合は何も描画しません。
- このウィンドウに対して `SetNextWindowPos` や `SetNextWindowCollapsed` を呼ばないでください。`SetNextWindowSize` は `AlwaysAutoResize` / `NoResize` のウィンドウにのみ使えます。それ以外はホストが管理します。
- ウィンドウ単位のスタイル (`PushStyleVar`、`PushStyleColor`、`SetNextWindowBgAlpha`、`SetNextWindowSizeConstraints`) はウィンドウの前に設定し、ウィンドウが終わった後で戻してください。途中では行わないでください。ゲームの外ではウィンドウは別の ImGui コンテキストで描画されます。ウィンドウが開いている間、ホストはプラグインをそのコンテキストに結び付け (`ctx()->ImGuiContext` も追従します)、終了時に元へ戻します。
- ウィンドウ内では、そのウィンドウにだけ描画してください (`GetForegroundDrawList()` は使いません)。`ImGui::GetIO().MousePos` をゲーム画面上の位置と比較するのは、`window.Detached()` が false の間だけです。
- ゲーム内のクリックスルー用フラグ (`NoInputs`、または設定を閉じている間の `NoMove`) はそのまま残してください。ホストは、ウィンドウがゲームの外にある間だけそれらを外します。
- 366 より古いホストでは、同じコードが `legacyPos` / `defaultPos` に通常の ImGui ウィンドウを描画します。歯車ボタンはありません。

### ライフサイクルと集約

- すべてのリクエストは**冪等**です — `Set(true)` を連続して2回呼んでも2回目はno-opで、カウンタは二重インクリメントされません。
- すべてのリクエストはホスト自身の状態と他のすべてのプラグインのリクエストと**ORで集約**されます。複数のプラグインが同時にピッカーモードになっても問題ありません。
- ホストはプラグインが無効化されたとき (Pluginsタブ、クラッシュ無効化、またはシャットダウン) にそのプラグインのフラグをすべて**自動クリア**します。フレーム途中のクラッシュでオーバーレイがキャプチャモードに永続的に固定されることはありません — ただし、行儀の良いプラグインはon/off呼び出しを対称にして、他のプラグインとゲームが途中でも反応できるようにします。
- **レイテンシー:** Set呼び出しはフラグを同期的に更新しますが、実際の挙動変化は次のホストフレーム (オーバーレイ入力) または次のGameClientワーカーティック (エンティティフィルター、エンティティスキャン、スタッシュオブジェクトリスト) で現れます。サブフレームで、観察できません。
- すべてのメソッドは**どのスレッドからでも安全に呼び出せます**。

### コントローラー出力 (`ctx()->Gamepad`)

プラグインは、ホストの AutoPot や Hotkeys と同じように、ゲーム自身のコントローラーのボタンを押せます (desktop 366+)。ホストは、ゲームが選択しているコントローラー (XInputまたは対応するネイティブ入力) でプレイヤーが押している入力に、その押下を加えます。仮想コントローラーやドライバーはインストールしません。押下がゲームに届くのは、ゲームがコントローラーモードで、ゲーム自身のウィンドウが前面にある間だけです。

```cpp
void OnEnable(bool) override {
    if (ctx()->Gamepad.IsSupported()) ctx()->Gamepad.RequestOutput(true);   // 機能がオンの間
}

// DrawUI ではなく、自分のワーカースレッドで呼びます: Pulse は数百ミリ秒ブロックすることがあります。
void Press() {
    if (ctx()->Game.IsHostAutomationActive()) return;
    if (!ctx()->Gamepad.GetState().Ready()) return;   // 例: KeyboardMode、または NotInFront: 別のウィンドウにフォーカスがある
    switch (ctx()->Gamepad.Pulse(PluginSDK::GamepadButton::X, 120)) {
    case PluginSDK::GamepadPulseResult::Admitted: break;   // ゲームへ送られた
    case PluginSDK::GamepadPulseResult::Refused:  break;   // 今は不可、何も押されていない: 後で再試行
    default: break;                                        // NotRequested, HostAutomation, NotEnabled, ...
    }
}

void OnDisable() override {
    ctx()->Gamepad.Cancel();                 // まだ押されているボタンをすべて離す
    ctx()->Gamepad.RequestOutput(false);
}
```

ルール:

- **まず要求します。** 押下を行う機能がオンの間は `RequestOutput(true)` を呼んでください。押下のたびに呼ぶものではありません: ホストは、何か (このプラグイン、AutoPot、Hotkeys) が要求している間だけゲームのコントローラーにアタッチし、最後の要求が止まるとデタッチします。要求がない場合、`Pulse` は `NotRequested` を返します。`RequestOutput(false)` は要求を取り下げ、プラグインがまだ押しているボタンを離します。プラグインが無効化、アンロード、またはクラッシュすると、ホストはそのリクエストを破棄します。最初の要求でプラグインには16個の出力スロットのうち1つが割り当てられ、そのスロットは取り下げた後も、プラグインが無効化またはアンロードされるまでそのプラグインのものです。空いているスロットがない場合、`RequestOutput(true)` は `false` を返します (後でもう一度試してください)。
- **押下は自動で終わります。** `Pulse(button, holdMs, holdLeftTrigger)` はボタンを `holdMs` (100–9950 ms) の間押し続け、その後離します。`holdLeftTrigger` は同じ時間 LT を押し続けます (LT + ボタンの組み合わせ)。`Cancel()` は、このプラグインの押下がまだ押しているボタンをすべて離し、他のプラグインやホストの押下を離すことは決してありません。
- **繰り返しの間隔。** 同じボタンを再び押せるのは、押下が受け付けられてから、そのホールド時間に約100 msを加えた時間が経った後です。そのため、1つのボタンの繰り返しは最短でも200 msごとになります。それより早い押下は、`GetState().Status` が `Ready` の間は `Refused` を返します。これらの間隔はこのプラグイン独自のものです。
- **押しているボタンは合成されます。** このプラグインが押しているボタンは、プレイヤー、AutoPot、Hotkeys、または別のプラグインが押す同じボタンと合成されます: そのボタンを押している間、それらによるそのボタンの押下はゲーム内で新しい押下になりません。ボタンは、ゲームが必要とする間だけ押してください。
- **`Refused` は安全に再試行できます**: 何も押されていません。`Admitted` は押下がゲームに渡されたことを意味し、ゲームがそれを読み取ったことは意味しません。
- **ホストの自動化中は押せません。** ホストの自動化がゲームの入力を操作している間 (`ctx()->Game.IsHostAutomationActive()`)、`Pulse` は `HostAutomation` を返し、自動化が始まった時点でこのプラグインがまだ押している押下は離されます。
- **スレッド。** すべての呼び出しはスレッドセーフです。`Pulse` と `Cancel` は自分のワーカースレッドから呼び、`DrawUI` からは決して呼ばないでください。
- **ゲームの入力モード。** `GetState().ControllerUi` は、ゲームがコントローラーUIを表示している間は `1`、マウスとキーボードのUIでは `0`、ゲーム外では `-1` です。マウスとキーボードのモードではステータスが `KeyboardMode` になり、押下は拒否されます: その場合は独自のキーとクリックを送ってください。
- **ステータス値**: `Idle` (出力を要求しているものがない)、`WaitingForGame`、`NoController` (ゲームがコントローラーを選択していない)、`KeyboardMode`、`Ready` (今、押下がゲームに届く)、`NotInFront` (別のウィンドウにフォーカスがある。POEFixer自身のメニューウィンドウも含む: 押下は拒否されます)、`UnsupportedBuild`、`Busy` (一時的に使用中で、自動的に解消します: ホストがまだゲームを確認しているか、コントローラー出力の変更を完了している途中であるか、別のPOEFixerがゲームのコントローラー出力を所有している)、`Error` (自動的に回復します)、`UnsupportedController` (374より古いホストのみ: 選択されたコントローラーがXInputではなかった)、`ForeignHook` (別のツールがコントローラー入力を変更している)、`IncompatibleBridge` (ゲームを再起動してください)、`Unsupported` (366より古いホスト)。`GetState().Port` は、`Ready` または `NotInFront` の間はゲームが読み取るXInputのユーザーインデックスで、それ以外は `-1` です。`ctx()->Game.IsForeground()` はPOEFixer自身のウィンドウもゲームとして数えます。コントローラーの押下については `GetState().Ready()` に従ってください。

ネイティブコントローラーにはXInputインデックスがないため、出力が利用可能でも `GetState().Port` は `-1` のままです。利用可能かどうかは `Port` ではなく `GetState().Ready()` または `Status` で確認してください。ネイティブ対応はホストとゲームのバージョンによって異なります。
- **ボタン**: `A`、`B`、`X`、`Y`、`Start`、`Back`、`DPadUp`、`DPadDown`、`DPadLeft`、`DPadRight`、`LB`、`RB`、`LS`、`RS` (スティックの押し込み)、`LT`、`RT` (トリガー、完全に押し込み)。Guideボタンは送信できず、スティックが動かされることはありません。
- 366より古いホストでは、`IsSupported()` はfalse、`RequestOutput` はfalseを返し、`Pulse` は `Unsupported` を返し、`GetState().Status` は `Unsupported` です。押下を行うプラグインには `min_host_version` 366 が必要です (`tools/plugin_publish/plugins.json`)。

---

## 14. Prices — ホストがロードするアイテム価格

ホストはバックグラウンドスレッドでマーケット価格をロードし、`ctx()->Prices` 経由ですべてのプラグインに公開します。プラグイン自身は価格を取得**しません** — ビルトインレーダー、ホストオーバーレイ、すべてのプラグインの背後には単一の共有価格データベースがあります。

- **価格ソース** (デフォルトは poe.ninja、または poe2scout) と**リーグ**は、ユーザーが **Configuration → Settings → 価格** で選択します。プラグインは常にその選択を読み取り、自分では選択しません。
- 価格は**プログラムの実行中に更新されます**: 約1時間ごと、ロードに失敗した後、そしてユーザーが別のソースやリーグを選択した直後です。`ctx()->Prices.GetRevision()` が変わったら、保持している価格をすべて破棄してください。セッション全体を通じて価格を保持してはいけません。
- すべての価格は**Chaos建て**です。それらの単位で表示したい場合は `GetRates()` でDivine/Exaltedの換算レートを取得できます。

### 価格の検索

```cpp
PluginSDK::PriceResult p = ctx()->Prices.LookupPrice("Divine Orb");
if (p.found) {
    ctx()->Log.Info(("Divine Orb = " + std::to_string(p.chaos) + "c").c_str());
    // p.category — どのカテゴリーがマッチしたか (currency, fragments, runes,
    // …, またはユニークアイテムカテゴリー)。通貨かユニークかで分岐するのに便利。
}
```

`LookupPrice` はアイテムの**表示名** (通貨名、ユニーク名、またはベースタイプ) を受け取り、ロード済みのすべてのカテゴリーにわたってホスト側でファジーマッチングを行います。ミスの場合は `found == false` ですべての価格がゼロで返ります。

| `PriceResult` フィールド | 型 | 意味 |
|---|---|---|
| `found`    | `bool`        | 価格がマッチした |
| `chaos`    | `float`       | Chaos Orb建ての価格 (基本単位) |
| `divine`   | `float`       | Divine Orb建ての同価格 |
| `exalt`    | `float`       | Exalted Orb建ての同価格 |
| `category` | `std::string` | マッチしたカテゴリー (currency / fragments / runes / … / ユニークカテゴリー) |

### アイテムの検索 (`LookupPriceByItem`)

`LookupPrice`は名前をマッチングするため、その答えは渡す名前に左右されます: 英語名は常に動作しますが、ゲームから読み取るベースタイプ名はゲーム言語で届きます (§8)。`LookupPriceByItem` (desktop 371+) は、アイテムそのものをその識別情報 (レアリティ、ユニーク名、ベースアイテムのパス) で価格付けするため、どのゲーム言語でも同じ価格を返します。未鑑定のユニークは、そのアートから価格付けされます。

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

- `item`はアイテムエンティティのアドレスです: インベントリアイテムの`Address`、または地面にあるWorldItemエンティティの`Address` (ホストがその中のアイテムを読み取ります)。
- `englishName` (省略可) は、価格を調べた際の英語名を受け取ります。アイテムに価格がない場合も同様です。自分の英語のアイテムリストとの照合や、ゲーム言語によって変わらないキャッシュキーとして使ってください。
- 呼び出すたびに、呼び出したスレッドでゲームメモリからアイテムを読み直します。毎フレーム呼び出さず、アイテムごとに一度呼び出して、英語名をエンティティidごとにキャッシュしてください。
- `found == false`で英語名が返る場合: アイテムは既知ですが、価格がありません。`found == false`で`""`の場合: アイテムを読み取れませんでした (たとえば、もうそこにありません)。
- 371より古いホストでは、`CanLookupByItem()`は`false`で、`LookupPriceByItem`は`found == false`と`""`を返します: そこでは名前で価格を調べてください。

### レートとロード状態

```cpp
PluginSDK::PriceRates  r = ctx()->Prices.GetRates();   // divineInChaos, exaltedInChaos
PluginSDK::PriceStatus s = ctx()->Prices.GetStatus();
if (!s.loaded) {
    // まだ準備できていません (ロード中、またはすべてのカテゴリーが失敗)。
    // s.catsOk / s.catsPending / s.catsFailed でローダーがどこまで進んだかを確認できます。
}
```

`GetStatus().loaded` は価格を表示する前に確認すべきゲートです — 換算レートと少なくとも最初のカテゴリーが到着して初めてtrueに変わります。それまでは、ゼロではなく「価格ロード中…」状態をレンダリングしてください。

---

## 15. Runeshapeデバイス

`ctx()->Runeshape` は、ホストが現在のエリアで解決した **Expedition2Encounter** ("Runeshape") デバイスと、各レシピが付与するリワードを公開します。ホストがデバイスチェーンのウォークとオフラインのレシピマッチングを行い、プラグインはその結果を読み取るだけです。これはビルトインレーダーのリワードタグと NinjaPricer の Runeshape ウィンドウを動かしているものです — サードパーティプラグインも同じデータをレンダリングできます。

```cpp
for (const PluginSDK::Runeshape& rs : ctx()->Runeshape.Runeshapes()) {
    // rs.color は各デバイスを識別する色 (グループ化/着色に使用)。
    // rs.bestIndex は最高価格のリワードのインデックス (-1の場合あり)。
    for (const PluginSDK::RuneshapeReward& rw : ctx()->Runeshape.Rewards(rs.entityId)) {
        if (rw.priced)
            ctx()->Log.Info((rw.name + " x" + std::to_string(rw.count) +
                             " = " + std::to_string(rw.totalChaos) + "c").c_str());
        if (rw.propagatingCount > 0)   // 0.5.4: 次の残骸に引き継がれるルーン
            ctx()->Log.Info(("  propagates: " + rw.propagatingRunes).c_str());
    }
}
```

| `Runeshape` フィールド | 型 | 意味 |
|---|---|---|
| `entityId`    | `uint64_t`    | デバイスエンティティID — `Rewards()` に渡す |
| `color`       | `uint32_t`    | パックされたRGBA、デバイスごとに固定 (グループ化/着色に使用) |
| `isUnique`    | `bool`        | デバイスがユニークアイテムレシピを提供している |
| `holeCount`   | `int`         | アンカーのルーン穴の数 |
| `anchorName`  | `std::string` | アンカールーン名 |
| `rewardCount` | `int`         | リワードスロット数 |
| `bestIndex`   | `int`         | 最高 `totalChaos` リワードのインデックス。なければ `-1` |
| `propagatingSlots` | `std::vector<int>` | ルーンが次の残骸に**引き継がれる**ルーン穴スロットインデックス (0.5.4 キャリーオーバー)。通常1、まれに2 |

| `RuneshapeReward` フィールド | 型 | 意味 |
|---|---|---|
| `name`       | `std::string` | リワードアイテム名 |
| `count`      | `int`         | 付与数量 |
| `unitChaos`  | `float`       | 単体Chaos価格 (Pricesサービスから) |
| `totalChaos` | `float`       | `unitChaos × count` |
| `priced`     | `bool`        | このリワードの価格が見つかった |
| `propagatingRunes`   | `std::string` | このレシピの伝播スロットのルーン — レシピを完了したときに引き継がれるもの。例: `"Power"` または `"Cold, Time"`。レシピがそのスロットをカバーしない場合は空 |
| `propagatingCount`   | `int`         | このリワードの伝播ルーン数 |
| `propagatingHasRare` | `bool`        | 伝播ルーンのいずれかがレア ("紫"/高価値) |

リワード価格は同じ `ctx()->Prices` データベースから取得されるため、未定価のリワード (`priced == false`) は通常、価格がまだロードされていないか、価格ソースにそのアイテムが掲載されていないことを意味します。

**ルーン伝播 (0.5.4)。** 各残骸は、ルーンが次の残骸に**引き継がれる**ルーン*スロット*をランダムに選択します (ゲーム内: Runeshape Recipesリストの金色の王冠ハイライト)。`Runeshape::propagatingSlots` は生のスロットリストです。スロットの*位置*であるため、伝播するルーンはレシピごとに異なり、`RuneshapeReward::propagatingRunes` がリワードごとに解決します。これは NinjaPricer の黄色スロットドットとリワードごとのマーカーを動かしているものです。

---

## 16. アトラスパネルデータ

`ctx()->Atlas`はライブの**エンドゲームアトラス**パネルを公開します — マップノード、アンカーごとの隣接関係、現在のRite選択、生の適格性ウェイト — これらはGameLibraryのアトラスオフセットを通じてホスト側で読み取られます。これはビルトインのアトラスオーバーレイとリファレンスプラグイン **ForetoldRewards** を動かしているものです。すべては`GetPanel()`が起点です: `0`はアトラスUIが構築されていないことを意味します (ゲーム外 / パネルが閉じている)。

```cpp
if (!ctx()->Atlas.GetPanel()) return;                     // atlas UI absent
for (const PluginSDK::AtlasNode& n : ctx()->Atlas.Nodes()) {
    // n.gridX / n.gridY are stable per map; n.marker / n.mapState carry UI state.
    std::string name = ctx()->Atlas.GetNodeName(n.uiAddress);  // resolve lazily
}
uint32_t seed = ctx()->Atlas.GetLineSeed();               // 0 = no Rite line
```

| メソッド | 戻り値 | 用途 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | アトラスパネルのアドレス; `0` = パネルなし |
| `Nodes(detail)` | `std::vector<AtlasNode>` | すべてのアトラスノード (`gridX/Y`、`uiAddress`、`marker`、`flags`、`biome`、`mapState`); デフォルトの`detail`は名前をスキップ — `GetNodeName()`で解決 |
| `Connections()` | `std::vector<AtlasConnection>` | アンカーごとの隣接関係 (`x/y` + 最大5つの`neighbors`); ビューポート依存 |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `which=0`は公開済みRiteラインのマップ、`which=1`は選択済みアンカー (選択順) |
| `GetLineSeed()` | `uint32_t` | Riteリワード選択シード; `0` = Riteラインなし / パネルなし |
| `Weights()` | `std::vector<AtlasWeight>` | 生の適格性ウェイト行 (`key`、`value`) |
| `GetNodeName(uiAddress)` | `std::string` | ノードの`uiAddress`に対する表示名 (未解決なら`""`) |

by-valueの`AtlasServiceAbi`は凍結されています (その後ろに別のHostAbiメンバーが追加されたため)。今後のアトラス読み取りは必ず新しいHostAbi tail関数として追加する必要があります — 新しい`AtlasServiceAbi`メンバーとしては決して追加しないでください。

---

## 17. Sekhemaトライアルデータ

`ctx()->Sekhema`は **Trial of the Sekhemas** のフロアマップデータを公開します — 静的な部屋グラフ、ラン中の選択、各部屋のコンテンツFK行 — さらにトライアルの部屋に必要なStateMachineフラグ読み取りも提供します。グラフ系の呼び出しはトライアルパネルのUIアドレスを明示的に受け取ります: `GetPanel()` (ゲームがウィンドウの中のどこに置いても、ホストがパネルを自分で見つけます) から始めるか、低コストの`ProbeFloor()`で事前フィルタリングした独自のUIツリーBFSを実行してください。これはリファレンスプラグイン **SekhemaHelper** を動かしているものです。

```cpp
uintptr_t panel = ctx()->Sekhema.GetPanel();
if (!panel) return;                                       // not on a trial floor
PluginSDK::SekhemaFloor floor = ctx()->Sekhema.GetFloor(panel);
for (const PluginSDK::SekhemaRoom& r : ctx()->Sekhema.Rooms(panel)) {
    bool chosen = r.layer < (int)floor.choices.size() && floor.choices[r.layer] == r.index;
    // r.connections lists the room indices in the NEXT layer
}
```

| メソッド | 戻り値 | 用途 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | ホストが解決したトライアルパネル; `0` = なし / コントローラーモード / ゲーム外 |
| `ProbeFloor(uiAddress)` | `int` | `uiAddress`にあるFloorDataのレイヤー数。`0` = トライアルフロアではない (低コストなBFS事前フィルター) |
| `GetFloor(panel)` | `SekhemaFloor` | フロアヘッダー: `layerCount`、`roomCounts`、`choices` (レイヤーごとの選択インデックス、`0xFF`=なし)、`counter` |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | `(layer, index)`順の静的な部屋グラフ; 各部屋は次レイヤーへの`connections`を持つ |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | 部屋ごとのコンテンツFK行を`rowId` / `rowName`に解決したもの (`tablePath`でディスパッチ) |
| `GetRoomUsedFlag(sm)` | `int` | StateMachineの使用済み/クローズフラグ: `1`=使用済み, `0`=アクティブ, `-1`=読み取り不能 |
| `GetStateMachineValue(sm, i, out)` | `bool` | shared-state値を1つ (定義順で`define_shared_state`エントリごとに8バイト) |
| `GetUiStringId(uiAddress)` | `std::string` | 要素の表示テキスト。`Ui.GetText`と同じフィールドで、255バイトで切り詰めます。トライアルHUDの数値もこのテキストです |

---

## 18. 設定の永続化

慣例: `<plugin directory>/config/settings.json`。`Directory()`はプラグインフォルダへの絶対UTF-8パスを返します。ファイル操作には`DirectoryPath()` (UTF-8安全な`std::filesystem::path` — §3参照) を使用してください。

簡単な設定なら手書きのJSONライターで十分で、DLLを自己完結に保てます。動く例は`Plugins/Radar/src/RadarSettings.h`を参照してください。スケルトン:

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

// プラグイン側 — Directory() ではなく DirectoryPath() (UTF-8安全なfs::path) を渡す:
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

構造化データ (ネストされたオブジェクト、配列) には、プラグインフォルダ内に実際のJSONライブラリをベンダー化してください。ホストは選択を強制しません。

`SaveSettings`は定期的 (~60秒) および無効化時に呼び出されるので、自分で呼ぶ必要はありません。

---

## 19. ロギング

```cpp
ctx()->Log.Debug("verbose detail");
ctx()->Log.Info ("normal status");
ctx()->Log.Warn ("something unexpected");
ctx()->Log.Error("operation failed");
ctx()->Log.Log  ("custom-level", "message");
```

4つのレベルすべてがホストの中央ロガーにルーティングされます。メッセージはホストのLogsタブとディスク上のログファイルに表示されます。呼び出し前に自分でフォーマットしてください。ホストはprintf形式の可変長引数を受け付けません。

内部的には、便利メソッドは文字列`"Debug"`, `"Info"`, `"Warning"`, `"Error"`を出力します (`Warn`は`"Warning"`にマップ)。ホストブリッジは大文字小文字を無視した照合を行うので、プラグインが`Log("warn", "msg")`と呼んでも正しくルーティングされます。とはいえ、便利メソッドのほうが明瞭です。

---

## 20. メモリ (上級者向け)

直接メモリプリミティブです。**可能な限り上位サービスを優先してください** — オフセットを理解し、ABI変更に対応し、SEH安全です。直接メモリ読み取りが適切なのは、必要なものに対応する上位呼び出しが存在しない場合だけです。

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

これらに頻繁に手を伸ばしているなら、必要なデータが上位サービスに属すべきかどうかを問い直してください。

---

## 21. ブリッジ / SEH安全性

ホストとプラグインの間のDLL間呼び出しはすべて、ホスト側で`__try / __except`ブロック内で実行されます。古いポインタを参照したり、ゼロ除算したり、その他SDK呼び出し内でフォルトを起こすような不行儀なプラグインがあっても、ログにエラーが残るだけで、ホストプロセスはクラッシュ**しません**。ゲームは動き続け、ユーザーは他のプラグインを使い続けられます。

だからといって、プラグインがいいかげんでよいわけではありません。SEHは症状を捕えるだけで、原因は捕えません。プラグインがフレームごとにフォルトを起こせば、ユーザーはエラーログの洪水を見ることになり、データは事実上利用不可能になります。SDK呼び出しのnull戻り値を扱い、コンポーネントデータの`Valid`フラグをチェックし、`uintptr_t`アドレスを直接参照しないでください — すでにRPMを適切にラップしている`ComponentsService` / `Ui` / `Memory`呼び出しを介して渡してください。

ホストはバグのあるプラグインには対処できます。しかし、ハングしたプラグインDLLには対処できません — 100msかかる`DrawSettings`はUIスレッド全体をブロックします。フレームごとの作業は安価に保ってください。

---

## 22. よくある落とし穴

プラグイン作者が最初に統合するときに遭遇する事柄の短いリスト。これらのほとんどは上記でインラインに文書化されていますが、チェックリストとしてここにまとめています。

1. **`OnAreaChange`は歩行可能グリッドが再パースされる前に発火します。** イベントから`WalkableGridHandle`を更新せず、`DrawUI`内でフレームごとにポーリングし、`Data()`が変化したらスワップしてください。(§11)
2. **`Entity::Zone`はローカルプレイヤーでは常に`None`です。** プレイヤーからの距離分類なので、プレイヤー自身は定義により距離0です。プレイヤー情報表示には出さないでください。
3. **`Components.ReadMods()`は要約フラグのみを返します — Modリストはありません。** 種類別のModリストには、`Inventory.ReadItemMods(entityAddr)`を呼んでください。(§8)
4. **地面に落ちたアイテムは`EntitySubtype`を持たない場合があります。** ワールド内のアイテムをフィルタリングするなら、狭いsubtypeチェックよりも`EntityType == Item || EntityType == Chest`を優先してください。
5. **`Directory()`は絶対パスを返します。** EXEディレクトリを自分で前置しないでください — そうしないと`EXEDIR\EXEDIR\Plugins\X`になり、configの書き込みがプラグインフォルダの外側に着地します。
6. **`ctx()`は`const Context*`を返します。** `EventsService::Subscribe`のような変更を伴うメソッドは`const_cast`が必要です。これは意図的なものです — 変更すべきでないサービスは、誤って変更できないようになっています。
7. **`ImGui::SetCurrentContext`はDLLごとです。** 描画するすべてのエントリポイント (`OnEnable`, `DrawUI`, `DrawSettings`) で呼び出してください。プラグインDLLはデフォルトで独自のImGui状態を持つためです。POEFixer 366以降は、ホストが`DrawUI`と`DrawSettings`の直前にもコンテキストをバインドします (`POEFIXER_PLUGIN_INFO`が生成する`PluginSDK_BindImGui`エクスポート。これを得るには現在のSDKで再ビルドしてください)。**メニューを別ウィンドウで表示**をオンにすると、`DrawUI` (ゲーム内オーバーレイ) と`DrawSettings` (メニューウィンドウ) は**2つの異なるImGuiコンテキスト**で、ホストのフレームごとに1回ずつ実行されます。両者の間で`ImGui::GetFrameCount()` / `GetTime()`の値を比較したり、`ImGuiID`やウィンドウポインタを保持したりしないでください。また`DrawSettings`内で`io.DisplaySize`をゲームのサイズとして使わず、`ctx()->Game.GetScreenSize()`を使ってください。366より前にビルドされたプラグインは再バインドされません。**メニューを別ウィンドウで表示**をオンにすると、ゲーム内オーバーレイの実行中はそのプラグインの`DrawUI`が呼び出されません (タブにその旨が表示されます)。現在のSDKで再ビルドしてください。
8. **便利ヘルパーは呼び出しのたびにコンポーネントを再読込します。** `GetHealthPercent(addr)`は内部で新たに`ReadLife(addr)`を行います。すでに以前の呼び出しから`Life`構造体を持っている場合は、代わりにそのフィールドに直接アクセスしてください。

---

## 23. サービスクイックリファレンス

すべてのサービスのすべての公開メソッドの1行要約。完全な型シグネチャと使い方は上記の本文セクションを参照してください。

### GameService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `GetSnapshot()` | `Snapshot` | フレームごとの完全ビュー、`Entities`を含む |
| `GetSnapshot(entityType)` | `Snapshot` | 変換前に`EntityType`で`Entities`を絞り込み、他のスナップショットフィールドは引き続き設定 |
| `GetState()` | `GameState` | Enum: `InGame`, `Login`, `Loading`, … |
| `IsAttached()` | `bool` | ゲームプロセスにアタッチ済み |
| `IsInGame()` | `bool` | State == InGame |
| `IsForeground()` | `bool` | ゲームまたはPOEFixerオーバーレイのウィンドウにフォーカス |
| `IsMenuVisible()` | `bool` | POEFixer自身のメニューが表示中 |
| `IsOverlayMode()` | `bool` | ホストがオーバーレイ (クリックスルー) |
| `GetProcessId()` | `DWORD` | ゲームPID |
| `GetGameWindow()` | `HWND` | ゲームウィンドウハンドル |
| `GetScreenSize()` | `ScreenSize` | `{Width, Height}` floats |
| `GetGold()` | `int` | キャラクターのゴールドカウンター (ゲーム外では`0`) |
| `GetAreaId()` | `std::string` | 現在のゾーンの生のWorldArea id (Sekhemasのフロア番号を含む) |
| `GetHiveblood(out)` | `bool` | Genesisツリー (Hiveblood) リソース → `out`; 旧ホスト / ゲーム外では`false` |
| `GetAreaMods()` | `std::vector<AreaMod>` | 現在のマップのエリア情報パネルの行、`{statRowIndex, value, text, statId}`; `statId`でマッチ (Stats.datのId、旧ホストでは空); §6参照 |
| `IsHostAutomationActive()` / `HasHostAutomationFlag()` | `bool` | ホストの自動化ロックが保持中: 自分の入力を控える (desktop 365+); §6参照 |
| `EnumerateStashObjects()` / `HasStashObjects()` | `std::optional<std::vector<StashObject>>` | エリアのスタッシュとギルドスタッシュのオブジェクト、rank 2が先; `EntityScan::StashObjects`が必要; §6参照 |
| `EnumerateStashTabs(domain)` / `HasStashTabs()` | `StashTabList` | 開いている自分の / ギルドのスタッシュパネルのタブ: 名前、矩形、選択中のタブ; §6参照 |

### EntitiesService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `Enumerate(cb)` | — | 近傍エンティティをすべて訪問 (停止するには`false`を返す) |
| `GetPlayer()` | `Entity` | ローカルプレイヤーエンティティ |
| `FindById(id)` | `std::optional<Entity>` | エンティティIDで検索 |
| `GetWorldItemInner(addr)` | `std::optional<Entity>` | WorldItemコンテナの内側のアイテムエンティティ (地面アイテム) |
| `Watch(id)` | — | `IsWatched`用にエンティティIDに印を付ける。何もピン留めしない (§7) |
| `Unwatch(id)` | — | 印を外す |
| `IsWatched(id)` | `bool` | 印を付けたエンティティをホストがアクティブな状態で見たことがある。いなくなった後も`true`のまま |
| `GetWatchedComponents(id)` | `std::optional<ComponentAddresses>` | 現在のリストにある任意のエンティティのコンポーネントアドレス (watchの有無を問わない)。リストにない場合は`nullopt` |

### ComponentsService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `ReadLife / ReadRender / ReadPositioned / ReadTargetable / ReadChest / ReadShrine / ReadStack / ReadCharges / ReadPlayer / ReadAnimated / ReadTransitionable / ReadTriggerableBlockage / ReadMinimapIcon / ReadStateMachine / ReadBase / ReadMods / ReadStats / ReadBuffs / ReadActor / ReadNpc / ReadDiesAfterTime` | Component struct | 21個のReader、コンポーネントタイプごとに1つ |
| `EnumerateBuffs(addr)` | `std::vector<Buff>` | エンティティ上のアクティブなバフ |
| `EnumerateActiveSkills(addr)` | `std::vector<ActiveSkill>` | `Actor`コンポーネントからのスキル (ActiveSkillフィールド表は§7参照) |
| `EnumerateSkillStats(skillDetailsAddr)` | `std::vector<SkillStatEntry>` | 1つのスキルの評価済みstatセット (`{SetIndex, StatId, Value}`、`StatId` = Stats.dat行 + 1) — set 0が現在コンテキストで、スキルパネルのDPS (691、×100) を含む; §7参照 |
| `EnumerateStats(addr)` | `std::vector<StatEntry>` | アイテムとバフから取得したstats |
| `EnumerateItemMods(addr)` | `std::vector<Mod>` | `Mods`コンポーネントから到達できるmod |
| `EnumerateMonsterMods(ompAddr)` | `std::vector<MonsterMod>` | `ObjectMagicProperties`コンポーネント (`Components.OMP`) からモンスターModを取得 — `Id` / `Name` / `Metadata` + `Hash16` / `Hash32`; バフが適用される前のスポーン時に検出可能 |
| `ReadGroundEffect(entityAddr)` | `GroundEffect` | `VisibleServerGroundEffect` エンティティから地面エフェクトの種類と半径を取得 — ENTITYアドレスを渡す; `TypeId` でマッチ (`ShockedGround`/`IgnitedGround`/…)。単一のエンティティパスを共有するエフェクトを識別する |
| `GetHealthPercent / GetEsPercent / GetManaPercent` | `float` | 便利な%ヘルパー |
| `IsAlive(addr)` | `bool` | Health > 0 |
| `GetItemRarity(addr)` | `int` | `Mods`コンポーネントからのレアリティ |
| `IsItemIdentified(addr)` | `bool` | 識別済みフラグ |
| `GetStackCount(addr)` | `int` | 現在のスタック数 |
| `IsChestOpened(addr)` | `bool` | 宝箱の開封フラグ |
| `GetPlayerName(addr)` | `std::string` | `Player`コンポーネントからのプレイヤー名 |
| `GetWorldPosition(renderAddr, x, y, z)` | `bool` | ワールド座標の便利アクセサ |

### InventoryService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `Scan(inventoryId)` | — | ホスト側の再スキャンをトリガ (`-1` = 全部) |
| `Get(inventoryId)` | `Inventory` | 1つのインベントリ、アイテム構築済み |
| `GetItems(inventoryId)` | `std::vector<InventoryItem>` | アイテムのみ |
| `GetAll()` | `std::vector<Inventory>` | スキャン済み全インベントリ |
| `GetName(inventoryId)` | `const char*` | インベントリ名 (`"MainInventory1"`, `"Cursor1"`, …)。スタッシュタブのように固有の名前がないIDは`"Inventory_<id>"` |
| `ReadItemRarity(addr)` | `int` | エンティティごとのレアリティ (WorldItemコンテナを自動解決) |
| `ReadItemStackCount(addr)` | `int` | エンティティごとのスタック (WorldItemコンテナを自動解決) |
| `ReadItemBaseTypeName(addr)` | `std::string` | Base type (ローカライズ済みUTF-8)、WorldItemコンテナを自動解決 |
| `ReadItemUniqueName(addr)` | `std::string` | Unique名。どのゲーム言語でも英語 (鑑定済みレアのランダムな名前も含む)、WorldItemコンテナを自動解決 |
| `ReadItemPath(addr)` | `std::string` | `Metadata/Items/...`パス、WorldItemコンテナを自動解決 |
| `ReadItemMods(addr)` | `ItemMods` | 要約フラグ + 種類別modベクタ5つ、WorldItemコンテナを自動解決 |
| `FormatStat(statKey, v0, v1)` | `std::string` | ホストの`.csd`フォーマッタによるstatキー+値のゲーム内スタイルテキスト; descriptionがロードされるまでは空文字列 |
| `FormatStatLocalized(statKey, v0, v1, language)` | `std::string` | 同じテキストを指定したゲーム言語で返す (`"Korean"`、`"ru"`、...)、UTF-8; 省略可能な第5引数`bool* pending`はその言語のロード中に設定される (後で再度呼び出す); 不明な言語、または347より前のホストでは空文字列 |
| `ReadItemBaseStats(addr)` | `ItemBaseStats` | ベース防御値 (計算済みEnergy Shield; ベースWard/Armour/Evasion); Armourコンポーネントがない場合は`Valid` false; WorldItemコンテナを自動解決 |
| `ReadItemAggregatedStats(addr)` | `std::vector<std::pair<int,int>>` | 集計された`{statId, value}` (ウェイストーンのItem Rarity 8103 / Pack Size 8104 / Monster Rarity 8105 / Monster Effectiveness 8106 / Waystone Drop Chance 8107); WorldItemコンテナを自動解決 |
| `ScanMerchantTabs()` | — | 読み込まれた各マーチャントタブ (`10100+`) を公開された状態に保つ: `Scan(PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST)`の後に`Scan(-1)`。表示している間は250〜1000 msごとに (desktop 395+、§8) |
| `HasItemListing()` / `ReadItemListing(addr)` | `bool` / `ItemListing` | アイテムの出品情報: ノート、その中の価格 (種類、金額、通貨コード)、ロック状態。`Status`は1 / -1 / -2 (desktop 395+、§8) |
| `HasGrantedSkills()` / `ReadItemGrantedSkills(addr)` | `bool` / `GrantedSkillList` | アイテムが付与するスキル: 各ジェムのパス、ゲームの言語での名前、レベル。`Status` = その数、-1または-2 (desktop 395+、§8) |
| `HasUnveilOptions()` / `ReadUnveilOptions()` | `bool` / `UnveilOptionList` | 画面上のThe Well of Soulsの提示: 各提示のMods.datのId、HASH32、レベル、ロールされた値、スロット内のアイテムに対するティア、そのアイテム。`Status` = その数 (0 = 画面上になし)、-1または-2 (desktop 396+、§8) |

### UiService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `Read(addr)` | `UiElement` | 要素のフィールド (rect, flags, 子の数) |
| `GetChildren(addr)` | `std::vector<uintptr_t>` | 子要素のアドレス |
| `GetChildAt(addr, index)` | `uintptr_t` | インデックスによる単一の子 |
| `FollowPath(root, indices, count)` | `uintptr_t` | 既知のインデックスパスをたどる |
| `IsVisible(addr)` | `bool` | 要素自身の表示フラグ。祖先のフラグは見ない (§9) |
| `GetStringId(addr)` | `std::string` | 要素の表示テキスト、ローカライズされたUTF-8 (`GetText`と同じフィールド) |
| `GetText(addr)` | `std::string` | 要素の表示テキスト、ローカライズされたUTF-8 |
| `ComputeScreenRect(addr, x, y, w, h)` | `bool` | 最終的なスクリーン空間rect |
| `GetGameUiRoot()` | `uintptr_t` | ゲーム内UIのルート |
| `GetUiRoot()` | `uintptr_t` | トップレベルUIルート |
| `GetCullValue()` | `int` | ホストのUI cullしきい値 |
| `FindPanelByStringId(parent, stringId)` | `uintptr_t` | 表示テキストが`stringId`と等しい、`parent`の最初の直接の子 |
| `GetControlName(addr)` / `HasControlNames()` | `std::string` | 言語に依存しないコントロール名、なければ`""` (desktop 365+); §9参照 |
| `FindElements(root, text, match, maxDepth, visibleOnly, maxResults)` / `HasFindElements()` | `std::vector<uintptr_t>` | コントロール名、プレフィックス、またはローカライズされたテキストによる上限付き幅優先検索; §9参照 |

### RenderService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `WorldToScreen(wx, wy, wz, sx, sy)` | `bool` | 透視投影 |
| `GridToLargeMap(gx, gy, worldZ, sx, sy)` | `bool` | 大マップオーバーレイへの投影 |
| `GridToMiniMap(gx, gy, worldZ, sx, sy)` | `bool` | ミニマップへの投影 |
| `GetLargeMapTransform()` | `MapTransform` | バッチ算術用の事前計算済み変換 |
| `GetMiniMapTransform()` | `MapTransform` | 同上、ミニマップ用 |

### TerrainService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `GetWalkableGrid()` | `WalkableGridHandle` | タイルあたり4ビット歩行可能ビットマップへのRAIIハンドル |
| `GetHeightGrid()` | `HeightGridHandle` | タイルごとの地形高さへのRAIIハンドル |
| `IsWalkable(gx, gy)` | `bool` | パックされた歩行可能グリッドの1セル; `GetAreaRooms`を持たないホストは誤ったバイトを読み取る (そこでは`GetWalkableGrid()`をデコード) |
| `GetTerrainHeight(gx, gy)` | `float` | ワールド空間Z |
| `GetWorldToGridConvertor()` | `float` | ワールド → グリッド変換係数 |
| `EnumerateTgtLocations(cb)` | — | 現在のエリア内のすべてのTGTインスタンスを訪問 |
| `GetAreaRooms()` | `AreaRooms` | レーダーが照合するのと同じ、エリアの生成された部屋: `.arm`パス、タイル範囲、グリッド中心; `{Supported, Ready, Revision, Rooms}`; §11参照 |
| `GetAreaRoomsRevision(&ready)` | `uint64_t` | 現在の部屋リストのリビジョン、準備ができていない間は`0`; 0以外の値が別のリストに再利用されることはない; `GetAreaRooms()`の前の安価なチェック |
| `AreaRoom::Matches(pattern)` | `bool` | レーダーの`RoomPattern`ルール: 名前全体、ASCIIの大文字小文字を無視、`*`のみ |

### MemoryService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `Read(addr, buf, size)` | `bool` | 生のRPM |
| `ReadString(addr)` | `std::string` | null終端ナロー文字列 |
| `ReadWString(addr)` | `std::wstring` | null終端ワイド文字列 |
| `ReadStdWString(addr)` | `std::wstring` | ゲーム側`std::wstring`コンテナを読む (SSO対応) |
| `ReadStdVector(addr, elemSize, maxElems)` | `std::vector<uint8_t>` | 生バイト。自分の型として再解釈 |
| `GetBaseAddress()` | `uintptr_t` | ゲームモジュールのベース |
| `GetModuleSize()` | `uintptr_t` | ゲームモジュールのサイズ |
| `GetPatternAddress(name)` | `uintptr_t` | 名前付きパターン検索 |

### LogService
| メソッド | 用途 |
|---|---|
| `Debug / Info / Warn / Error(msg)` | 対応するレベルで出力 |
| `Log(level, msg)` | カスタムレベル文字列 |

### EventsService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `Subscribe(kind, cb)` | `Token` | 汎用ディスパッチ |
| `OnAreaChange / OnFrame / OnGameAttached / OnGameDetached(cb)` | `Token` | 1行で書ける購読ヘルパー |
| `Unsubscribe(token)` | — | 購読を1つ終了する。プラグインの無効化は通知を止めるだけで、アンロードすると終了する (§12) |

### OverlayService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `SetIncludeSleepingEntities(enable)` | — | `EntitiesService.Enumerate`で`EntityState::Useless`のエンティティも受け取るようにオプトイン |
| `SetWantsOverlayInput(enable)` | — | クリックスルーの代わりに、オーバーレイがマウスクリックをキャプチャするよう要求 |
| `SetEntityScanFlags(flags)` / `HasEntityScanFlags()` | — | ホストのエンティティスキャンを拡張 (`EntityScan::IncludeSleeping`、`EntityScan::StashObjects`); desktop 365+ |
| `HasInfoWindows()`; `PluginSDK::InfoWindow` (`PluginInfoWindow.h`) | — | ホストの歯車メニュー (固定、ゲームの外へ、位置のリセット、閉じる) とホストが記憶する位置を備えた情報ウィンドウ; desktop 366+ |

すべてのメソッドは冪等であり、プラグインごとに管理され、ホストおよび他プラグインとOR集約され、Disable/Unload時に自動クリアされます。セクション13でフルパターン（マップピッカープラグイン向けのバックグラウンドDrawListに関する注意事項を含む）を参照してください。

### FlasksService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `GetFlask(slot)` | `std::optional<Flask>` | ベルトスロットのライフ/マナフラスコ (0=ライフ, 1=マナ)。範囲外またはゲーム外では`nullopt` |
| `GetCharm(slot)` | `std::optional<Charm>` | ベルトスロットのチャーム (0..2)。範囲外またはゲーム外では`nullopt` |
| `AllFlasks()` | `std::vector<Flask>` | 空スロットを含む全フラスコスロット (`FlaskSlotCount()`件) |
| `AllCharms()` | `std::vector<Charm>` | 空スロットを含む全チャームスロット (`CharmSlotCount()`件) |
| `FlaskSlotCount()` | `int32_t` | フラスコスロット数 (POE2では2) |
| `CharmSlotCount()` | `int32_t` | チャームスロット数 (POE2では3) |

セクション8（「フラスコとチャーム」）で`Flask` / `Charm`のフィールド表と`PerUseEffective`の制限を参照してください。

### PricesService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `LookupPrice(name)` | `PriceResult` | 表示名によるファジーホスト側価格検索 (`found`、`chaos`、`divine`、`exalt`、`category`) |
| `LookupPriceByItem(item, &englishName)` | `PriceResult` | アイテムの識別情報 (レアリティ、ユニーク名、ベースのパス) による価格。どのゲーム言語でも同じ; `englishName` (省略可) は価格を調べた英語名を受け取る; 371より古いホストでは`found == false`と`""`; §14参照 |
| `CanLookupByItem()` | `bool` | ホストがアイテムを識別情報で価格付けする (desktop 371+) |
| `GetRates()` | `PriceRates` | Divine / Exalted → Chaos変換レート |
| `GetStatus()` | `PriceStatus` | `loaded`ゲート + カテゴリごとのカウント (`catsOk` / `catsPending` / `catsFailed`) |
| `GetRevision()` | `uint64_t` | 価格スナップショット、選択、上書きのリビジョン。ゼロ以外のリビジョンが変わったら、換算レートが同じでも価格と描画済みラベルのキャッシュを破棄してください。古いホストが任意のコールバックを提供しない場合は`0`を返します |

### RuneshapeService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `Runeshapes()` | `std::vector<Runeshape>` | 解決済みの全Expedition2Encounterデバイス (id, color, anchor, `bestIndex`) |
| `Rewards(entityId)` | `std::vector<RuneshapeReward>` | デバイスごとの報酬スロット。各スロットはPricesサービスで価格付け |

### AtlasService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | アトラスパネルのアドレス; `0` = なし |
| `Nodes(detail)` | `std::vector<AtlasNode>` | すべてのアトラスノード (グリッド座標、`marker`、`mapState`) |
| `Connections()` | `std::vector<AtlasConnection>` | アンカーごとの隣接関係 (ビューポート依存) |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `0` = 公開済みRiteラインのマップ、`1` = 選択済みアンカー |
| `GetLineSeed()` | `uint32_t` | Riteリワード選択シード (`0` = なし) |
| `Weights()` | `std::vector<AtlasWeight>` | 生の適格性ウェイト行 (`key`、`value`) |
| `GetNodeName(uiAddress)` | `std::string` | ノードの表示名 (未解決なら`""`) |

### SekhemaService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `GetPanel()` | `uintptr_t` | ホストが解決したトライアルパネル; `0` = なし |
| `ProbeFloor(uiAddress)` | `int` | FloorDataのレイヤー数 (`0` = トライアルフロアではない); 低コストな事前フィルター |
| `GetFloor(panel)` | `SekhemaFloor` | フロアヘッダー (`layerCount`、`roomCounts`、`choices`、`counter`) |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | `(layer, index)`順の静的な部屋グラフ |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | 部屋ごとのコンテンツFK行 (`rowId` / `rowName`) |
| `GetRoomUsedFlag(sm)` | `int` | `1`=使用済み, `0`=アクティブ, `-1`=読み取り不能 |
| `GetStateMachineValue(sm, i, out)` | `bool` | shared-state値を1つ (定義順) |
| `GetUiStringId(uiAddress)` | `std::string` | 要素の表示テキスト。`Ui.GetText`と同じで、255バイトで切り詰める |

### GamepadService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `IsSupported()` | `bool` | ホストがプラグイン向けのコントローラー出力を持つ (desktop 366+) |
| `RequestOutput(enable)` | `bool` | コントローラー出力を要求または取り下げ (取り下げると、このプラグインが押しているものを離します); 旧ホスト、有効化されていないプラグイン、または16個の出力スロットのどれも空いていない場合は`false` |
| `Pulse(button, holdMs = 100, holdLeftTrigger = false)` | `GamepadPulseResult` | ボタンを100–9950 ms押す: `Admitted`、`Refused`、`NotRequested`、`HostAutomation`、`NotEnabled`、`BadArgument`、`Unsupported` |
| `Cancel()` | — | このプラグインの押下がまだ押しているボタンをすべて離す (他者のものは決して離さない) |
| `GetState()` | `GamepadState` | `Status`、`Port`、`ControllerUi`、`Requested`、`Ready()` |

リクエストはプラグインごとで、Disable/Unload時に破棄されます。ルールについてはセクション13（「コントローラー出力」）を参照してください。

### LanguageService
| メソッド | 戻り値 | 用途 |
|---|---|---|
| `IsSupported()` | `bool` | ホストがプログラムの言語とゲーム言語、キットのテキスト、ゲームデータのリビジョンに対応している (desktop 371+) |
| `UiLanguage(&revision)` | `std::string` | プログラムの言語をプログラムコードで (`en`、`pt_BR`、`ru`、`th`、`de`、`fr`、`es`、`ja`、`ko`、`zh_TW`); `revision` (省略可) はホストが言語をロードするたびに変化する; 旧ホストでは`"en"`と`0` |
| `GameLanguage()` | `GameLanguageInfo` | ゲームクライアントの言語: `gameCode` (`en`、`ru`、`pt-BR`、`zh-TW`、`ko-KR`、...)、`csdName` (`English`、`Russian`、...: `FormatStatLocalized`の言語引数)、`revision` (変わったときだけ変化する)、`known` (旧ホストでは`false`で英語) |
| `GameString(id, gameCode = nullptr)` | `std::string` | `id`に対するゲーム自身のUIテキスト (ClientStrings) をゲーム言語で (`nullptr` = 現在の言語); 不明な場合や旧ホストでは`""` |
| `GameDataRevision(group)` | `uint64_t` | インストール済みゲームデータグループの世代 (`PSDK_GAMEDATA_GROUP_RADAR_ICONS`、`PSDK_GAMEDATA_GROUP_DAT_SCHEMA`): 変化したら、そこから派生させたものを再ロードする; `0` = まだデータなし、不明なグループ、または旧ホスト |
| `HostText(key)` | `std::string` | `plugin_kit_*`キーに対するホストのテキストをプログラムの言語で (`PluginUi.h`が自分で描画するラベル); それ以外のキー、または旧ホストでは`""` |

プラグイン自身のテキストは、`PluginSDK::I18n::Tr` / `TrF` / `TrId` / `Language()` / `Revision()` (`PluginI18n.h`) を通ります。セクション5（「プログラムの言語とゲーム言語」、「ローカライズ」）を参照してください。

---

## 24. バージョニング

`PluginAbi.h`は以下を定義します。

```cpp
constexpr int PLUGIN_SDK_VERSION = 6;
```

ホストは`CreatePlugin`の前に、情報ブロック (`PluginSDK_GetInfo`、§26) の`sdk_version`を自身の`PLUGIN_SDK_VERSION`と比較します。一致しない場合、プラグインは拒否されます。`GetSDKVersion()`は基底クラスのヘルパーで、ホストは呼び出しません。

SDKのバージョンはプラグイン自身のバージョンではありません。プラグインの`X.Y.Z`バージョンは`POEFIXER_PLUGIN_INFO`に書き、更新の判定に使われます (§26, §28)。`PluginSDK_GetInfo`はDLLのビルドに使ったSDKとImGuiのバージョンも報告し、ホストは`CreatePlugin`の前に両方を確認します。

ホストはまた`PluginSDK_AttachHost`内 (`PLUGIN_EXPORTS`が設定されているとき`PluginSDK.h`によりインラインで定義) で`HostAbi::version`と`HostAbi::size_bytes`もチェックします。どちらかのフィールドがプラグインがビルドされたものと一致しない場合、`ctx()`は機能しません。基底クラスアクセサの`HostCompatible()`はその場合falseを返し、行儀よくしたいプラグインは動作を拒否すべきです。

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

## 25. サンプルプラグイン

次の4つのプラグインは、ドキュメントとして読めるように設計されています。

- **[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)** — 広範囲なショーケース。ほぼすべてのサービスに触れる1つのプラグインで、11個の`examples/Example*.h`サブファイル (Area & Vitals, Buffs, Entities, Inventory, Memory, UI Explorer, Component Reader, Render, Terrain, Events, Log) とカバレッジサマリーバナーで構成されます。サービスがコンテキストの中でどのように*使われる*かを見たいときに読んでください。

- **[`Plugins/Radar/`](https://github.com/POEFixer/Radar)** — 焦点を絞った実世界の例。約200行。公開SDKのみで構築されたレーダーオーバーレイ — オフセットなし、生のメモリ読み取りなし。`Render.GridToLargeMap`を介して歩行可能マップとエンティティごとのドットを描画します。特定の成果のための*最小*コードを見たいときに読んでください。

- **[`Plugins/FarmCounter/`](https://github.com/POEFixer/FarmCounter)** — 周回トラッカー。マップ周回、`ctx()->Prices`による戦利品の価値、`ctx()->Game.GetAreaMods`によるエリアモディファイア、インベントリのスナップショット、同梱のSQLite履歴、オーバーレイ。永続化とオーバーレイを1つのDLLで提供する方法を示します。

- **[`Plugins/NinjaPricer/`](https://github.com/POEFixer/NinjaPricer)** — アイテム価格オーバーレイ。ホストの共有価格サービス (`ctx()->Prices`、§14) を使ってインベントリと地面のアイテムに価格を付けます。独自のネットワークコードはありません。さらに Runeshape ごとのリワードウィンドウ (`ctx()->Runeshape`、§15) があります。ホストのデータサービス上に構築した、実際のインベントリ反復と価格設定を示します。

公式プラグインはすべて [github.com/POEFixer](https://github.com/POEFixer) の公開リポジトリです。最新の一覧はプラグインカタログ ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)) にあります。

---

## 26. プラグイン情報とバージョン (必須)

すべてのプラグインは`POEFIXER_PLUGIN_INFO`で自身を一度だけ記述します。このマクロはエクスポート関数`PluginSDK_GetInfo`を生成し、POEFixerはそれを`CreatePlugin`の**前に**呼び出します。この関数がないDLLは読み込まれません。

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

プラグインごとにちょうど1回、1つの`.cpp`のグローバルスコープに、`PluginSDK.h`と`imgui.h`をインクルードした後で書きます。文字列リテラルのみを使い、1行に1引数とします。公開ツールはソースからマクロを読み取ります。

| フィールド | 意味 |
|---|---|
| id | フォルダ名 = DLL名 (`Plugins/FarmCounter/FarmCounter.dll`)。`A-Z a-z 0-9 _` の1〜64文字。idがフォルダ名と異なる場合も読み込まれますが、警告が出ます。 |
| 表示名 | UTF-8。プラグインのタブのタイトル、プラグインマネージャー、プラグインカタログに表示されます。スペースを含む普通の言葉を使います (`"Farm Counter"`)。`GetName()`は内部名のままです。 |
| バージョン | `X.Y.Z`: Xは先頭がゼロでない1〜3桁、YとZはそれぞれちょうど1桁。接頭辞や接尾辞は付けません (`1.0.0`であり、`v1.0.0`や`1.0.0-beta`ではありません)。 |
| 作者 | UTF-8。プラグインマネージャーに表示されます。 |
| 説明 | プラグインがプレイヤーに何をもたらすかを伝える短い1文 (200バイト以内)。プラグインマネージャーとカタログに表示されます。 |

**バージョン番号。** リリースごとに最後の桁を1つ上げ、9は繰り上がります: `1.0.8` → `1.0.9` → `1.1.0`、`1.9.9` → `2.0.0`。POEFixerは公開バージョンがインストール済みのものより高い場合にだけ更新を提示するため、リリースごとに新しい番号が必要です。

マクロはid、バージョンの形式、説明の長さをコンパイル時に確認する (`static_assert`) ため、誤った値は分かりやすいメッセージとともにビルドを失敗させます。プラグインは自分のブロックを読むこともでき、たとえばバージョンを表示できます: `PluginSDK_GetInfo()->version`。

**POEFixerが拒否するもの。** ホストは`CreatePlugin`の前にブロックを読み、次の場合はDLLを読み込みません。

- DLLに`PluginSDK_GetInfo`がない (364より前のPOEFixer向けにビルドされた)
- ブロックが壊れている、または読み取り中にクラッシュする
- `sdk_version`がホストの`PLUGIN_SDK_VERSION`と異なる
- `imgui_version_num`がホストの`IMGUI_VERSION_NUM`と異なる
- バージョンまたはidが上記の規則に違反している

拒否されたプラグインは理由とともに一覧に残り、そのタブとプラグインマネージャーが更新を提示します。ImGuiの確認がある理由は、プラグインが自分のDear ImGuiのコピーをコンパイルする (§3) 一方で、ホストのImGuiコンテキストに描画するためです。コンテキストの構造はImGuiのバージョン間で変わるため、別のバージョンでビルドされたプラグインはホストのインターフェース状態を壊したり、オーバーレイをクラッシュさせたりします。

**`CreatePlugin`の後**、ホストはこの SDK からは来るはずのない応答を返すプラグインを拒否します: `CreatePlugin`が使えるオブジェクトを返さない、`PluginSDK_AttachHost`または`GetName()`がクラッシュする、または`GetName()`が制御文字を含まない 256 バイト以下の読み取り可能なテキスト以外を返す場合です (null ポインターは許可され、その場合はフォルダー名が使われます)。これは Visual C++ と C++ ABI が異なるコンパイラー (MinGW / GCC、GNU モードの clang) や、変更した`PluginSDK.h`でビルドした DLL で起こります。ホストはそのプラグインを二度と呼び出さず、プログラムが終了するまでその DLL を読み込んだままにするため、そのプラグインの更新は次回の起動から有効になります。Visual C++ (v143、x64) と変更していない SDK ヘッダーでビルドしてください。

**読み込み中にプログラムを終了させるプラグイン** (破損したヒープのように、どの例外ハンドラーも捕捉できないクラッシュや、起動時の`DllMain`、`CreatePlugin`、`OnEnable`の間にプラグインのコードがプログラムを終了させる場合) は、次回の起動でスキップされます。ユーザーはそのタブで理由を確認でき、再度読み込むことができます。新しいビルドの DLL は自動的に再び読み込まれます。

**実行中のプログラムをクラッシュまたはフリーズさせたプラグイン**は特定され、記録されます（POEFixer 415 以降）。クラッシュ時、Windows と C++ ランタイムのコードを除いた最初のフレームがあなたの DLL にある場合（自分のスレッドを含むどのスレッドでも。たとえば、あなたのコールバックやスレッドから抜け出た例外）、またはあなたのフレームコールバック（`Events.Subscribe` の `Frame`）や `DrawUI` の中でプログラムが応答しなくなった場合、次回の起動でそれがあなたのプラグインに記録されます。7日以内の1回目は、ユーザーに一度だけ知らされます。7日以内の2回目は、ユーザーがプラグインのタブで **再びオンにする** をクリックするまで、プログラムはあなたのプラグインなしで起動します（使用するというユーザーの選択は保持されます）。その後は、新たなクラッシュやフリーズがあった場合だけ以降の起動で止まります。DLL の新しいビルド（アップデート）でカウントはやり直しになり、1週間何もなければ消えます。プログラム自身のカタログのプラグインも同じルールに従います。ですから、自分のスレッドとコールバックではすべての例外を捕捉し、スレッドや Windows のコールバックの外へ決して出さず、フレームコールバックと `DrawUI` は短く保ってください。

---

## 27. プラグインUIキット (`PluginUi.h`)

`POEFixer/plugin_sdk/PluginUi.h`は、プラグインの設定をPOEFixer自身のタブ (Health Bars、Atlas) と同じ見た目にします。ヘッダーのみで、`imgui.h`と`PluginI18n.h`だけに依存します。色はホストがユーザーのテーマから設定する現在のImGuiスタイルから取得されるため、プラグインはテーマ名を知らなくてもすべてのテーマに追従します。独自のテキストは`I18n::Tr`を通して渡してください (§5、「ローカライズ」)。キット自身のいくつかのラベルは、すでにプログラムの言語に追従します。

| ヘルパー | 提供するもの |
|---|---|
| `BeginCard(id)` / `EndCard()` | セクションごとの枠付きカード。内側に余白があり、何も端に触れません |
| `Heading(icon, title, help)` | 区切り線の上にアクセント色で表示するセクション見出し (`icon`は`nullptr`可)。省略可能な`help`を渡すと、長い説明付きの`?`がタイトルのすぐ後ろ、線の手前の隙間に表示されます |
| `Hint(text)` | 折り返される補足説明の行 |
| `Tip(text)`, `HelpMarker(text)` | 直前の項目 (無効化されていても) の折り返し複数行ツールチップと、コントロールの横に置く、長い説明付きの`?`マーカー (セクション見出しには`Heading`の`help`を使います) |
| `Check(label, id, &value, tip)` | 安定した`###id`とツールチップ付きのチェックボックス |
| `LabelColumn`, `Row(label)`, `RowNoWidth(label)` | ラベルが左にある行のブロックごとに、計測した1つのラベル列。`Row`はコントロールの幅も適切に設定します |
| `SliderIntRow`, `SliderFloatRow` | ラベル、範囲制限付きスライダー、ツールチップを1回の呼び出しで |
| `SubtleButton`, `ButtonWidth`, `AlignRight` | 控えめな補助ボタン、計測したボタン幅、右寄せ |
| `Swatch`, `Combo`, `InputString`, `InputStringMultiline` | カラースウォッチ、項目idが安定したコンボ、`std::string`用のテキスト欄 |
| `ConfirmPopup(id, text)` | 小さな非モーダルの確認 (`ImGui::OpenPopup(id)`で開く) |
| `StatusPill(text, color)` | 小さな角丸の状態チップ ("Live"、"Off") |
| `HotkeyCapture(id, &vk, tip)`, `KeyName(vk)` | キー割り当てボタン: クリックしてからキーかマウスボタン (右、中、4、5) を押します。Escで取り消し、**Clear**で割り当て解除。Windowsの仮想キーコードを保存します |
| `Disclosure(label, id, open)` | カード内に収まる控えめな折りたたみ行（`TreePop` 不要） |
| `BeginDiagnostics(tip, id)` / `EndDiagnostics()` | プラグインの診断セクション: 専用のカードで、唯一の行 (虫のアイコンと**Diagnostics**) を押すと開きます。中身を描画し、`EndDiagnostics()`は`true`が返ったときだけ呼びます。`false`の場合、カードはすでに閉じています |
| `IsCapturingHotkey()`、`IsWaitingForKey()` | `IsCapturingHotkey()` はキー割り当て中、および割り当てたキーが離されるまで true：その間は自前のホットキーを止めてください。`IsWaitingForKey()` はボタンがキー入力を待っている間だけ true |
| `WideEnoughForTwoColumns()` | 2列がまだ収まるかどうか |
| `TextOutlined`, `Panel`, `PanelPadding`, `SnapPx` | ゲーム内オーバーレイの描画: 暗い縁取り付きでピクセルに揃えたテキスト、標準の半透明パネル |

設定カードの例:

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

レイアウトの規則:

1. **カード。** セクションごとに1枚のカードを使い、カードの間に`ImGui::Spacing()`を入れます。テキスト、入力欄、ボタンがタブ、ウィンドウ、カードの端に触れないようにします。
2. **ラベル列。** ブロック内のラベルが左にある行は、ブロックのすべてのラベルから作った1つの`LabelColumn`を共有します。`SameLine(120)`や`PushItemWidth(80)`のように位置や幅を固定値で書かないでください。
3. **ツールチップ。** 効果が分かりにくいコントロールにはすべて`Tip(...)`を付けます。ツールチップは折り返す (約30 em) か、`\n`で区切ります。長い説明はラベルではなく`?`の後ろに置きます。セクションの説明は`Heading(icon, title, help)`に、コントロールの説明は`HelpMarker`に書きます (見出しの後ろの`HelpMarker`は、その見出しの行に載ってしまいます)。
4. **依存するコントロール**は`ImGui::BeginDisabled()` / `EndDisabled()`で淡色表示にし、隠しません。
5. **安定したid。** `Check(label, id, ...)`または`"Text###id"`を使い、ラベルを変えてもコントロールがリセットされないようにします。
6. **2列**は`WideEnoughForTwoColumns()`のときだけ。それ以外はカードを縦に並べます。
7. **ホットキー**は`HotkeyCapture`を使います。保存される仮想キーコードは`GetAsyncKeyState`に渡せます。
8. **オーバーレイのテキスト**には`TextOutlined` (どの背景でも読める) を、背景には`Panel`を使います。
9. **`ImGui::BeginPopupModal`は使わない:** オーバーレイはモーダルの背景へのクリックを処理できません。`ConfirmPopup`または`ImGui::BeginPopup`を使ってください。
10. **狭い幅と大きい文字で確認。** POEFixerのウィンドウを狭くし、Font Scaleを0.8〜1.5で試してください。何も重なったり切れたりしてはいけません。
11. **Diagnostics** (ドライラン、スキャン状態、プラグインに見えているもの) は最後に、`BeginDiagnostics` / `EndDiagnostics`の中に置きます。どのプラグインでも同じ見た目になります。

[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)は設定タブでこのキットを使っており、レイアウトのお手本です。

---

## 28. 配布と更新

**ビルド。** SDK同梱のDear ImGui 1.93.0 (`POEFixer/imgui/`、§3) をコンパイルし、別のImGuiのコピーやバージョンは使わないでください。ホストは異なる`IMGUI_VERSION_NUM`でビルドされたプラグインを拒否します (§26)。デバッグ情報なしでRelease x64をビルドし、DLLにPDBへの参照やローカルのフォルダパスが含まれないようにします。

**リリース。** 各バージョンをGitHubのreleaseとして公開します。

- タグ`v<バージョン>`。`POEFIXER_PLUGIN_INFO`と同じ番号にします (`"1.2.3"`なら`v1.2.3`)
- アセットは`<Name>.zip`の1つで、`Plugins/<Name>/<Name>.dll`と、プラグインが実行時に必要とするファイルを`Plugins/<Name>/`の下に含めます (例: `Plugins/SekhemaHelper/resources/`)。zipにはそれ以外を入れないでください。`Plugins/<Name>/`の外にある項目が1つでもあると、パッケージ全体が拒否されます
- PDBファイルや、ローカルパスを含むファイルは入れない
- リリースノートは`- `の箇条書き行で書きます。POEFixerはそれを"What's new"に表示します

更新ではzip内のファイルだけが置き換えられ、プラグインフォルダの他のファイルはすべて残ります。ユーザーが変更するファイル (設定、履歴) は配布せず、実行時に作成してください。そうすれば更新で上書きされません。

**プレイヤーのインストール方法。**

- **公式プラグイン**はPOEFixerのプラグインカタログ ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)) に掲載されています。プレイヤーは**Plugins → Plugin Manager → Available**からインストールし、ダウンロードはカタログのSHA-256で検証されます。
- **自作のプラグイン**は、**Plugins → Plugin Manager → Add from GitHub**にリポジトリのアドレスを入力してインストールできます。そのためには、リポジトリ名がプラグインのidと一致し、最新のreleaseのタグが`vX.Y.Z`で、そのアセット名が`<Repo>.zip` (64 MiB以内) である必要があります。公式カタログにすでにあるidはこの方法では追加できません。信頼できる作者のプラグインだけを追加するようプレイヤーに伝えてください。

POEFixerは起動時と、プレイヤーが選んだ間隔で、カタログと追加されたリポジトリを確認します。最新のreleaseのバージョンがインストール済みより高いと更新を提示し、更新はダウンロード・検証された後、設定とオン/オフの状態を保ったままプラグインがその場で再読み込みされます。プラグインマネージャーからインストールしたプラグインはすぐに有効になり、`Plugins/`に手動でコピーしたプラグインは無効の状態で始まります。

---

## インベントリスナップショット (SDK v6, 2026-09-13)

`ctx()->Inventory.ReadSnapshot(inventoryId)`は、整合性の取れた1つの`PluginSDK::InventorySnapshot`を返します。

| フィールド | 意味 |
| --- | --- |
| `Supported` | ホストがこのオプションのSDK v6コールバックを提供している。 |
| `Ready` | 要求したインベントリが、保持されている公開データの現在のエリアに属する実際のアイテムスキャンを持っている。 |
| `ScanStamp` | そのインベントリの完了したスキャンを識別する不透明なトークン。利用できないときはゼロ。等値比較にのみ使ってください。 |
| `AreaChangeCounter` | その保持されている公開データのエリアトークン。コンシューマが使うゲームスナップショットのものと比較してください。 |
| `Value` | 同じ公開データに由来する、インベントリのメタデータと、所有された (コピーされた) アイテム/文字列。準備ができていないときは空。 |

`Ready`な結果で`Value.Items.empty()`であれば、インベントリが空であることが証明されます。未読、欠落、デタッチ済み、エリアが古い、または不完全な結果は`Ready == false`になります。それを空として扱わないでください。この呼び出しはキャッシュを読み取ります: `Scan(id)`は非同期のリクエストのままで、完了した同じスキャンを繰り返し読み取ると同じ`ScanStamp`が返ります。2つの一致するスキャンを必要とするコンシューマは、ゼロでない異なる2つのスタンプを待つ必要があります。スタンプを時計として解釈したり、経過時間への変換を適用したりしないでください。

インベントリの公開データは、別に取得したゲームスナップショットより新しいことがあります。スキャンをマップやセッションに帰属させる前に、その`AreaChangeCounter`がそのゲームスナップショットと一致していることを確認してください。不一致の場合は、その`ScanStamp`を消費せずに拒否します。このチェックは、次のゲームフレームより前に行われるセッションリセット時の先読みにも適用されます。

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

ABIが追加するのは末尾の`HostAbi::read_inventory_snapshot`だけです。SDKは、そのポインタを読み取る前に`size_bytes`の全範囲を確認します。SDKバージョンは6のままです。`InventoryAbi`、`InventoryServiceAbi`、および既存の`Get`、`GetAll`、`GetItems`、`Scan`の動作は変わりません。この保証を再現するために、別個の準備完了チェックと従来の列挙を組み合わせてはいけません。


---

[← Home](Home)
