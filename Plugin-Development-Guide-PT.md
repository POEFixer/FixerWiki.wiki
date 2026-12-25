[← Home](Home)

---

# Guia de Desenvolvimento de Plugins

Plugins do POEFixer são DLLs C++ nativas carregadas em tempo de execução a partir de `Plugins/<PluginName>/<PluginName>.dll`. Eles leem o estado do jogo em tempo real, desenham overlays ImGui, persistem suas próprias configurações e se inscrevem em eventos do host.

---

## 1. Visão geral

O SDK de plugins possui uma arquitetura de três camadas:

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

- Autores de plugins incluem exatamente um header: `POEFixer/plugin_sdk/PluginSDK.h`.
- Esse header declara tudo no namespace `PluginSDK::` e por baixo dele puxa o ABI em C de `PluginAbi.h`. Você pode mencionar que o segundo existe; você quase nunca olha para ele.
- Todos os containers `std::*` vivem dentro da DLL do plugin. Apenas POD atravessa a fronteira do host. Isso significa que um plugin compilado com uma versão de toolchain não pode se misturar com a STL do host — os únicos tipos compartilhados são inteiros, floats, ponteiros e structs pequenos.

Encontre os headers do SDK em:

- `POEFixer/plugin_sdk/PluginSDK.h` — o wrapper C++ que autores de plugins usam.
- `POEFixer/plugin_sdk/PluginAbi.h` — o ABI puro em C por baixo.

Plugins de referência fornecidos no repositório (leia-os como documentação): `Plugins/ExamplePlugin/`, `Plugins/Radar/`, `Plugins/FarmCounter/`, `Plugins/NinjaPricer/`. Cada um é um repositório público em [github.com/POEFixer](https://github.com/POEFixer).

---

## 2. Plugin Hello-world

Plugin mínimo que carrega e imprime uma mensagem no log do host:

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

Compile como `Plugins/Hello/Hello.dll`, reinicie o host e ative-o na aba dele em **Plugins**. `POEFIXER_PLUGIN_INFO` é obrigatório: sem ele, o POEFixer recusa a DLL (§26).

---

## 3. Configuração do projeto

Use [`Plugins/ExamplePlugin/ExamplePlugin.vcxproj`](https://github.com/POEFixer/ExamplePlugin/blob/master/ExamplePlugin.vcxproj) como template canônico. As configurações essenciais:

- **Configuration type:** DynamicLibrary
- **Platform toolset:** v143 (Visual Studio 2022)
- **Character set:** Unicode
- **Language standard:** `stdcpp20`
- **Runtime library:** `MultiThreadedDLL` (Release) / `MultiThreadedDebugDLL` (Debug). DEVE coincidir com o host.
- **Preprocessor definitions:** `PLUGIN_EXPORTS;NDEBUG;_WINDOWS;_USRDLL;_CRT_SECURE_NO_WARNINGS`
- **Additional include directories:** `$(SolutionDir)POEFixer`
- **Output directory:** `$(SolutionDir)x64\Release\Plugins\<YourPlugin>\`
- **Target name:** deve coincidir com o nome da pasta (`Plugins/MyPlugin/` → `MyPlugin.dll`)

O host varre cada subpasta em `Plugins/` e procura por `<FolderName>.dll`. A DLL deve exportar quatro símbolos:

- `CreatePlugin` — factory; retorna `PluginSDK::Plugin*`.
- `DestroyPlugin` — destrutor; recebe `PluginSDK::Plugin*`.
- `PluginSDK_AttachHost` — conecta o `Context`. Definido para você dentro de `PluginSDK.h` e emitido automaticamente quando `PLUGIN_EXPORTS` está definido.
- `PluginSDK_GetInfo` — o id do plugin, o nome de exibição, a versão e a versão do ImGui com que foi compilado. Emitido por `POEFIXER_PLUGIN_INFO(...)` (§26).

Layout de código-fonte recomendado:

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

`Directory()` retorna um caminho absoluto em UTF-8 enraizado no diretório do EXE do host — não acrescente o caminho do EXE você mesmo. A string do diretório é mantida por valor dentro de `PluginSDK::Plugin`, então ela sobrevive a realocações de containers do host e ciclos de recarregamento sem preocupações de tempo de vida.

Para operações no sistema de arquivos, prefira **`DirectoryPath()`** a `Directory()`. `DirectoryPath()` retorna um `std::filesystem::path` construído por uma conversão explícita de UTF-8 para wide. Passar a string bruta de `Directory()` para `std::filesystem::path` ou `std::ifstream` deixa a página de código ANSI do sistema reinterpretar os bytes, então um host instalado em uma pasta de usuário com caracteres cirílicos/CJK produz um caminho corrompido e as suas escritas de configuração caem fora da pasta do plugin. Use `Directory()` para exibição e logging; use `DirectoryPath()` sempre que montar um caminho ou abrir um arquivo.

Todo plugin inclui `POEFixer/imgui/imgui.h` antes de `POEFIXER_PLUGIN_INFO`, que registra a versão dele. O SDK traz o Dear ImGui **1.93.0** em `POEFixer/imgui/`; compile exatamente essa cópia, nunca outra cópia ou versão do ImGui, porque o host recusa um plugin compilado com outra versão do ImGui (§26). Para desenhar, adicione também estes arquivos ao `<ClCompile>` (o host também os linka, mas o ImGui do lado do plugin é por DLL):

```
..\..\POEFixer\imgui\imgui.cpp
..\..\POEFixer\imgui\imgui_draw.cpp
..\..\POEFixer\imgui\imgui_tables.cpp
..\..\POEFixer\imgui\imgui_widgets.cpp
```

No `OnEnable`, no `DrawUI` e no `DrawSettings`, anexe ao contexto ImGui do host (ele pode ser diferente entre `DrawUI` e `DrawSettings`, veja a armadilha 7 no §22):

```cpp
if (ctx()->ImGuiContext)
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
```

---

## 4. Hooks de ciclo de vida

`PluginSDK::Plugin` é uma classe base virtual. Sobrescreva estes no seu plugin (em ordem aproximada de chamada):

| Método | Chamado quando | Uso típico |
|---|---|---|
| `const char* GetName() const` | Uma vez, logo após a construção | Retorna o nome de exibição do seu plugin |
| `void OnEnable(bool isGameAttached)` | Quando o usuário ativa o plugin (ou na inicialização se persistido) | Carregar configurações, assinar eventos, anexar contexto ImGui |
| `void DrawSettings()` | A cada frame enquanto o painel de configurações do plugin está aberto | Controles ImGui para sua configuração |
| `void DrawUI()` | A cada frame enquanto o plugin está ativado | Desenho de overlay ImGui (use `ImGui::GetBackgroundDrawList()` para overlay do jogo) |
| `bool WantsOverlay() const` | Consultado a cada frame | Retorna `true` se quiser o host em modo overlay (click-through) |
| `void SaveSettings()` | A cada 60 s (salvamento automático do host), ao desativar e no encerramento do host | Persiste configuração para o disco |
| `void OnDisable()` | Quando o usuário desativa, ou no shutdown do host | Liberar recursos, cancelar inscrição de eventos |

Apenas `GetName` é obrigatório; o resto tem defaults seguros.

Antes de `CreatePlugin`, o host lê o bloco de informações do plugin (§26) e recusa uma DLL sem ele, ou compilada para outra versão do SDK ou do ImGui. Logo após `CreatePlugin`, o host lê o que `GetName()` retorna como dados não confiáveis: qualquer coisa que não seja um texto legível de no máximo 256 bytes sem caracteres de controle faz o plugin ser recusado (§26).

---

## 5. O Context

`ctx()` retorna `const PluginSDK::Context*`, um agregado de 18 serviços:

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

Em resumo — para que serve cada serviço:

| Serviço | Para que você o usa |
|---|---|
| `GameService`       | Snapshot, state flags, informações de tela + janela |
| `EntitiesService`   | Enumerar, buscar por id, observar ciclo de vida |
| `ComponentsService` | 21 readers + 4 enumeradores + ~10 helpers de conveniência |
| `InventoryService`  | Scan, enumerar, leituras de mods por item |
| `UiService`         | Percurso de árvore, `FindPanelByStringId`, `ComputeScreenRect` |
| `RenderService`     | `WorldToScreen`, `GridTo{Large,Mini}Map`, transformações |
| `TerrainService`    | Grids de walkable + altura (RAII), locais TGT |
| `MemoryService`     | Primitivas RPM — apenas quando nenhuma chamada de alto nível serve |
| `LogService`        | `Debug` / `Info` / `Warn` / `Error` |
| `EventsService`     | `Subscribe` / `Unsubscribe` / `On{Area,Frame,Attach,Detach}` |
| `OverlayService`    | `SetIncludeSleepingEntities` / `SetWantsOverlayInput` — amigável para plugins de seleção de mapa |
| `FlasksService`     | Frascos de vida/mana + amuletos — cargas, `Usable`, `Active`, por uso, contagem de mods |
| `PricesService`     | `LookupPrice` / `GetRates` / `GetStatus` — preços de itens carregados pelo host, compartilhados por todos os plugins |
| `RuneshapeService`  | `Runeshapes` / `Rewards` — dispositivos Expedition2Encounter resolvidos + recompensas por dispositivo |
| `AtlasService`      | `GetPanel` / `Nodes` / `Connections` / `Selection` / `GetLineSeed` / `Weights` — dados ao vivo do painel do atlas de endgame |
| `SekhemaService`    | `GetPanel` / `GetFloor` / `Rooms` / `Content` / leituras de flags de sala — dados do mapa de andar do Trial of the Sekhemas |
| `GamepadService`    | `RequestOutput` / `Pulse` / `Cancel` / `GetState` — pressionar botões no controle que o jogo lê (desktop 366+, §13) |
| `LanguageService`   | `UiLanguage` / `GameLanguage` / `GameString` / `GameDataRevision` — o idioma do programa e o do jogo (desktop 371+, abaixo) |

`ctx()` é válido a partir do momento em que o host chama `OnEnable` até `OnDisable` retornar. Não armazene `ctx()` em cache através de hot-reloads ou limites de descarregamento de DLL.

### Idioma do programa e do jogo (`ctx()->Lang`)

O POEFixer trabalha com dois idiomas (desktop 371+), e um plugin segue cada um deles onde ele se aplica:

- O **idioma do programa** (**Configuração → Configurações → Idioma**) é o idioma dos menus do POEFixer. Os textos do seu próprio plugin (rótulos, tooltips, mensagens) o acompanham, e o `PluginI18n.h` faz isso por você (próxima subseção).
- O **idioma do jogo** (**Idioma do jogo** na mesma página; detectado a partir do jogo, a menos que o jogador escolha um) é o idioma em que o cliente do Path of Exile 2 roda. O texto do jogo que você exibe ou compara (nomes de itens, linhas de mods, textos lidos da árvore de UI) está nesse idioma. Ele pode diferir do idioma do programa: um jogador pode usar o POEFixer em inglês e o jogo em russo.

```cpp
const PluginSDK::GameLanguageInfo game = ctx()->Lang.GameLanguage();
// game.gameCode "ru", game.csdName "Russian"; English with game.known == false on an older host
std::string line = ctx()->Inventory.FormatStatLocalized(statKey, value, 0.0f, game.csdName.c_str());
std::string ok   = ctx()->Lang.GameString("OK");   // the game's own "OK" text, in the game language
```

| Chamada | Retorna |
|---|---|
| `UiLanguage(&revision)` | O idioma do programa como código do programa: `en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW`. `revision` muda toda vez que o host carrega um idioma. O `PluginI18n.h` o lê por você |
| `GameLanguage()` | `GameLanguageInfo`: `gameCode` (o código do próprio jogo: `en`, `fr`, `de`, `pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko-KR`, `ja-JP`), `csdName` (`English`, `Russian`, `Simplified Chinese`, ...: o argumento `language` de `FormatStatLocalized`, §8), `revision` (muda apenas quando o idioma do jogo muda) e `known` |
| `GameString(id, gameCode)` | O texto de UI do próprio jogo (ClientStrings) para `id` (`"OK"`, `"ItemPopupCorrupted"`, ...) como o jogo o exibe, no idioma de `gameCode` (`nullptr` = o idioma atual do jogo); `""` quando o id ou o idioma é desconhecido |
| `GameDataRevision(group)` | A geração dos dados do jogo que o host instala e atualiza enquanto roda: `PSDK_GAMEDATA_GROUP_RADAR_ICONS` (`Resources/radar/icons.png`) e `PSDK_GAMEDATA_GROUP_DAT_SCHEMA` (`Resources/dat-schema/schema.min.json`). Quando muda, leia o arquivo de novo e reconstrua o que você criou a partir dele. `0` significa ainda sem dados (na primeira execução o arquivo pode chegar depois que o seu plugin iniciou: continue verificando) ou um grupo desconhecido |
| `HostText(key)` | O texto do host para uma chave `plugin_kit_*` no idioma do programa: os rótulos que o `PluginUi.h` desenha por conta própria (próxima subseção). `""` para qualquer outra chave |
| `IsSupported()` | O host responde o idioma do programa e do jogo, os textos do kit e as revisões dos dados do jogo |

Regras:

- **Nunca compare texto do jogo com um literal em inglês.** Um cliente em russo mostra nomes e botões em russo. Reconheça as coisas pelo que não muda com o idioma: caminhos de entidades e de itens, ids, nomes de controle (`GetControlName`, §9) ou o próprio texto do jogo no idioma atual (`GameString`). Precifique os itens pela identidade deles (`LookupPriceByItem`, §14), não pelo nome que você lê.
- **Hosts mais antigos.** Essas chamadas e `LookupPriceByItem` (§14) usam as seis funções acrescentadas ao `HostAbi` depois de `gamepad_get_status` (desktop 371): `get_ui_language`, `get_game_language`, `get_host_text`, `get_game_data_revision`, `lookup_price_by_item` e `get_game_string`. Toda chamada do SDK verifica se o `size_bytes` do host cobre a função e se o ponteiro está definido antes de chamá-la, então nada causa falha em um host mais antigo: `UiLanguage` responde `"en"`, `GameLanguage` inglês com `known == false`, `GameString` e `HostText` `""`, `GameDataRevision` `0`. Mantenha um caminho em inglês para esses hosts; você não precisa de `min_host_version` 371. O código que chama a ABI bruta faz a mesma verificação: `size_bytes >= offsetof(HostAbi, <field>) + sizeof(<field>)`.
- **Threads.** Toda chamada é segura de qualquer thread. Se você deriva dados do idioma do jogo, reconstrua-os quando `GameLanguage().revision` mudar.

### Localização (`PluginI18n.h`)

Os textos do seu próprio plugin acompanham o idioma do programa por meio do `PluginI18n.h`, que o `PluginSDK.h` inclui. Mantenha um arquivo JSON plano por idioma do programa ao lado da sua DLL e desenhe todo texto visível ao usuário com `I18n::Tr`.

**Arquivos.** `Plugins/<Name>/lang/` contém um arquivo por idioma do programa, dez no total: `en.json`, `pt_BR.json`, `ru.json`, `th.json`, `de.json`, `fr.json`, `es.json`, `ja.json`, `ko.json` e `zh_TW.json` (chinês tradicional). Cada arquivo é um único objeto JSON cujos valores são todos strings, em UTF-8 (uma marca de ordem de bytes é tolerada), com no máximo 1 MiB, e com as mesmas chaves em todos os arquivos:

```json
{
  "settings_show_monsters": "Show monsters",
  "status_found": "{count} items found"
}
```

Nomeie as chaves em snake_case conforme o lugar onde o texto aparece (`settings_show_monsters`). Inclua `lang/` no seu zip de lançamento, ao lado da DLL (`Plugins/<Name>/lang/*.json`, §28).

**O inglês embutido.** O `en.json` é compilado dentro da DLL, então o inglês nunca depende de um arquivo. `python tools/plugin_i18n/gen.py Plugins/<Name>` o grava como `src/lang_en.generated.h` (como `lang_en.generated.h` ao lado do projeto quando o plugin não tem pasta `src/`). Inclua esse header uma vez, em um único `.cpp`, depois de `PluginSDK.h`, e execute a ferramenta de novo sempre que o `en.json` mudar. O header contém duas declarações, ordenadas por chave:

```cpp
inline constexpr PluginSDK::I18n::Entry kPluginLangEn[] = {
    { "settings_show_monsters", "Show monsters" },
    { "status_found", "{count} items found" },
};
inline const PluginSDK::I18n::EmbeddedEnglish g_pluginLangEn{ kPluginLangEn, std::size(kPluginLangEn) };
```

**Desenhando textos.**

```cpp
using namespace PluginSDK;

ImGui::TextUnformatted(I18n::Tr("status_ready"));                         // a text
ImGui::Checkbox(I18n::TrId("settings_show_monsters"), &m_show);           // a label that is its ImGui id
const std::string count = std::to_string(n);
ImGui::TextUnformatted(I18n::TrF("status_found", { { "count", count } }).c_str());   // "{count} items found"
// The kit's Check takes its own id, so its label takes Tr:
PluginUi::Check(I18n::Tr("settings_show_monsters"), "showMonsters", &m_show, I18n::Tr("settings_show_monsters_tip"));
```

| Chamada | Retorna |
|---|---|
| `I18n::Tr(key)` | O texto da chave no idioma do programa: o arquivo desse idioma, senão o inglês embutido, senão a própria chave. O ponteiro permanece válido durante toda a vida da DLL, também depois de uma troca de idioma |
| `I18n::TrF(key, { { "name", value }, ... })` | `Tr(key)` com os seus placeholders `{name}` preenchidos, como `std::string`. Um argumento que o texto não nomeia é ignorado; um placeholder sem argumento permanece `{name}` |
| `I18n::TrId(key)` | `"<text>###<key>"`: o rótulo de um widget cujo id do ImGui não pode mudar com o idioma |
| `I18n::Language()` | O idioma que `Tr` serve: um código do programa, ou `"en"` quando o seu plugin não tem arquivo para o idioma do programa |
| `I18n::Revision()` | Um número que muda sempre que o host carrega um idioma do programa: reconstrua o que você guardou em cache a partir de `Tr` quando ele mudar |

Regras (o gate de tradução abaixo verifica os arquivos):

- **Ids que nunca mudam.** Todo widget cujo rótulo é o seu id do ImGui usa `TrId`: `Checkbox`, `Button`, `TreeNode`, `BeginTabItem`, `Selectable`, `CollapsingHeader`, `MenuItem`, `Combo`. O id continua sendo o da chave em todos os idiomas, então o estado aberto e fechado, a aba selecionada e os layouts salvos sobrevivem a uma troca de idioma. Os helpers do kit que recebem um id separado (`Check(label, id, ...)`, `Combo(id, value, items)`, `Disclosure(label, id)`) usam `Tr` para os textos deles.
- **Sem formatos printf.** Um texto nunca é um formato: nada de `%d` ou `%s` em um valor, e passe os textos a `TextUnformatted`, não a `Text`. Formate os números no seu código e passe-os a `TrF` como placeholders nomeados (`{count}`); uma tradução pode mover um placeholder, mas mantém os mesmos nomes. Também nada de `###` em um valor: o `TrId` acrescenta o id.
- **Nada traduzido em um `static`.** Um `static` inicializado a partir de `Tr` mantém o primeiro idioma para sempre. Chame `Tr` onde você desenha, ou reconstrua os arrays de rótulos em cache (itens de combo, cabeçalhos de coluna) quando `I18n::Revision()` mudar.
- **Chaves literais.** Escreva `Tr("settings_show_monsters")`, nunca uma chave montada em tempo de execução: o gate encontra toda chave de `Tr`, `TrF` e `TrId` no seu código-fonte e exige que ela exista em `en.json`.
- **Textos mais longos.** As traduções costumam ser mais longas que o inglês. Faça o layout com larguras medidas (`LabelColumn`, §27), nunca fixas, e confira a sua aba em um idioma longo como o alemão.
- **O que continua em inglês:** as suas linhas de log (`ctx()->Log`), nomes de arquivo, chaves de configuração e ids. Os nomes do jogo (itens, áreas, mods) não são seus para traduzir: mostre o próprio texto do jogo (subseção anterior).

**O gate de tradução.** `python tools/plugin_i18n/gen.py --gate Plugins/<Name>` falha, uma linha por problema, quando há: um idioma do programa sem o seu `lang/<code>.json`, um arquivo extra em `lang/`, um arquivo que o SDK recusaria, uma chave ausente ou extra em um idioma, um conjunto de `{name}` diferente do inglês, uma conversão printf ou `###` em um valor, e uma chave `Tr` / `TrF` / `TrId` no seu código-fonte que o `en.json` não tem. `--check` informa um header de inglês embutido que não corresponde mais ao `en.json`. Um plugin oficial só é publicado quando ambos passam.

**Como o idioma chega ao seu plugin.** O SDK pergunta ao host o idioma do programa sempre que o host vincula o seu contexto ImGui (antes de `DrawUI` e `DrawSettings`) e, no máximo a cada 250 ms, a partir das chamadas acima, então o `Tr` acompanha uma troca de idioma sem nenhum código seu. O arquivo de um idioma é lido uma vez, na primeira vez que o seu plugin encontra esse idioma, e toda tabela lida permanece carregada durante a vida da DLL (dez no máximo). Um arquivo que o SDK recusa (que não seja um único objeto plano de strings, ou que seja maior que 1 MiB) é registrado uma vez no log do POEFixer, e o seu plugin continua em inglês nesse idioma. Uma chave ausente em um idioma mostra o texto em inglês dela. Toda chamada funciona de qualquer thread.

**Hosts mais antigos.** Em um host anterior ao 371, que não sabe informar o próprio idioma, o `Tr` responde em inglês e `Revision()` permanece `0`. A mesma DLL roda ali em inglês: a localização não exige um `min_host_version` mais alto.

**Textos do kit.** O `PluginUi.h` desenha alguns rótulos próprios: **Diagnostics**, os **Yes** / **Cancel** padrão do `ConfirmPopup`, o prompt "Press a key..." do botão de atalho, **Clear** e o tooltip dele, e, em `KeyName`, os botões do mouse, as teclas modificadoras, **None** e "Key {code}". Eles vêm do host no idioma do programa (`ctx()->Lang.HostText`), em inglês em um host mais antigo; os nomes das teclas do teclado continuam em inglês. Traduza apenas os textos que você passa ao kit.

**Exemplo prático.** [`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) é localizado dessa forma: a pasta `lang/` dele contém os dez idiomas, e todo texto das suas abas passa por `Tr`, `TrF` ou `TrId`.

---

## 6. Lendo o estado do jogo

`ctx()->Game.GetSnapshot()` retorna um `Snapshot` por valor — uma visão imutável completa do frame atual. `GetSnapshot()` percorre `abi->entities.enumerate` e popula `snap.Entities` antes de retornar, então o custo escala com a contagem de entidades próximas. Chame uma vez por frame e reutilize.

Se você só precisa de um tipo de entidade, passe um filtro `EntityType`:

```cpp
auto monsters = ctx()->Game.GetSnapshot(PluginSDK::EntityType::Monster);
```

Apenas monstros entram em `monsters.Entities`; `Player`, os dados da área, os mapas e os atributos vitais continuam sendo preenchidos. O SDK ainda percorre as entradas ABI do host, mas ignora os outros tipos antes da conversão, evitando as alocações e cópias de suas strings. Sem argumento, `GetSnapshot()` mantém todas as entidades. Recompile o plugin com o SDK atualizado para usar o filtro; os hosts v6 compatíveis existentes não precisam ser atualizados, e o layout e a versão da ABI permanecem iguais.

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

O que o snapshot carrega diretamente (sem necessidade de chamadas adicionais a serviços):
- Estado + flags: `State`, `IsAttached`, `IsWindowValid`, `GameWindowForeground`, `IsTown`, `IsHideout`, `IsPaused`, `IsSkillTreeVisible`.
- Área: `CurrentAreaName`, `CurrentAreaHash`, `CurrentAreaLevel`, `AreaChangeCounter`.
- Mundo: `Player` (`Entity` completa), `Entities` (`std::vector<Entity>` completo), `Vitals`, `LargeMap`, `MiniMap`, `WorldToScreenMatrix[16]`.
- Janela: `ScreenWidth`, `ScreenHeight`, `ProcessId`, `GameWindow`, `LastUpdateTime`, `WorldToGridConvertor`.

O que **não** está no snapshot — obtenha via serviços: conteúdo do inventário (`InventoryService`), buffs (`ComponentsService::EnumerateBuffs`), listas de mods por item (`InventoryService::ReadItemMods`), painéis de UI (`UiService`).

Helpers baratos quando você não precisa de um snapshot completo:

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

`IsForeground()` também é verdadeiro enquanto o próprio overlay do POEFixer tem o foco. Um plugin que envia entrada ao jogo deve também exigir `GetForegroundWindow() == ctx()->Game.GetGameWindow()`. O menu de escape do jogo é `snap.IsPaused` / `GameState::Escape`.

`GetHiveblood` lê o contador do recurso da árvore Genesis (Hiveblood) — uma leitura host-tail roteada através do `GameService` (mesma família de `GetGold` / `GetAreaId`):

```cpp
int32_t hiveblood = 0;
if (ctx()->Game.GetHiveblood(hiveblood)) {
    // in a Genesis map: hiveblood holds the current resource count
}
// Returns false (leaving the out param untouched) when not in game, the chain
// is broken, or the host predates the tail function — always gate on the return.
```

### Modificadores de área (`GetAreaMods`)

`GetAreaMods()` retorna as linhas do painel de informações da área do mapa atual, na ordem do painel; fora de um mapa, a lista é vazia. Compare um modificador pelo `statId`, o seu Id em Stats.dat: essa string permanece a mesma de um patch para outro, enquanto `statRowIndex` (a chave de stat em tempo de execução do jogo, linha de Stats.dat + 1, a mesma numeração que `EnumerateSkillStats` usa) muda sempre que um patch do jogo insere linhas em Stats.dat.

```cpp
for (const auto& mod : ctx()->Game.GetAreaMods()) {
    // mod.text   "27% increased Rarity of Items found in this Area"
    // mod.statId "map_item_drop_rarity_+%"  (empty on an older host)
    // mod.value  27 (raw final value)
    if (mod.statId == "map_item_drop_rarity_+%") { /* ... */ }
}
```

Um modificador cuja descrição tem duas linhas chega como duas entradas com o mesmo `statId`. O texto e o Id vêm da mesma linha da tabela de modificadores de mapa do host, então sempre concordam; depois de um patch do jogo que insere linhas em Stats.dat, ambos ficam corretos assim que o host é atualizado para esse patch.

### Bloqueio de automação do host (`IsHostAutomationActive`)

`IsHostAutomationActive()` é `true` enquanto a automação do host está controlando a entrada do jogo: a automação de crafting, o trade em modo de memória e o Manual Buy, o percurso do auto-stash (caminhada, depósito, reabastecimento), a recuperação do trade e o login automático no lobby. Um plugin que envia entrada própria (cliques, teclas) deve ficar parado enquanto ele for `true`. Durante o crafting, o host também pula as varreduras de inventário dos plugins (`Inventory.Scan`). `HasHostAutomationFlag()` é `false` em um host anterior ao desktop 365, onde `IsHostAutomationActive()` sempre responde `false`.

```cpp
if (ctx()->Game.IsHostAutomationActive()) return;   // let the host finish first
```

### Objetos de stash (`EnumerateStashObjects`)

Objetos de stash e de stash da guilda muitas vezes não aparecem em `Snapshot.Entities`: o jogo marca muitos deles como inválidos, e a lista de entidades descarta esses. O host mantém uma lista separada de objetos de stash para o seu próprio percurso até o stash e a fornece aos plugins enquanto algum deles a solicitar com `ctx()->Overlay.SetEntityScanFlags(PluginSDK::EntityScan::StashObjects)` (§13):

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

Os objetos chegam com rank 2 primeiro, então o primeiro objeto de um domínio é o que o próprio percurso até o stash do host escolheria. `std::nullopt` significa "não disponível": ninguém solicita a lista, o host ainda não a montou (o primeiro tick do host após a solicitação, carregamento, fora do jogo) ou o host é anterior ao desktop 365 (`HasStashObjects()` false). Um vetor vazio é uma resposta real: esta área não tem objeto de stash. Objetos sem posição conhecida ficam de fora.

### Abas do stash (`EnumerateStashTabs`)

`EnumerateStashTabs(domain)` lista as abas do painel de stash ABERTO de um domínio (`StashDomain::Own` ou `StashDomain::Guild`), na ordem da lista de abas, com os nomes de aba dados pelo usuário e os retângulos de clique em pixels do cliente (as coordenadas que `ComputeScreenRect` usa):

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

- `Status`: `>= 0` o painel está aberto (o número de abas); `-1` esse painel não está aberto (ou fora do jogo); `-2` o domínio não é suportado (também em um host anterior ao desktop 365, onde `Supported` é false).
- `OnScreen` significa que o retângulo está sendo exibido e o seu centro fica na tela. A lista de abas vem do dropdown de abas do painel quando o host consegue lê-lo; caso contrário, da faixa de botões. Uma aba cuja entrada na lista está oculta (uma lista recolhida) assume o retângulo do seu botão visível na faixa, quando houver um (um botão rolado para além da borda da faixa não é visível); abas que ninguém consegue ver reportam `OnScreen == false` com o retângulo que o host tiver calculado.
- `Toggle` é o controle que abre uma lista de abas recolhida; `Toggle.OnScreen` só é true enquanto a lista está recolhida e esse controle aparece (desktop 365 a 383 nunca o identificam). `IsActive` vem do conteúdo da aba mostrada e do botão selecionado da barra de abas; quando o host não consegue saber (ou os dois divergem), todas as abas indicam -1.
- O stash próprio e o stash da guilda são diferenciados pela grade de abas que está materializada (um inventário do jogador ou não), nunca pelo cabeçalho localizado.

---

## 7. Lendo componentes

Entidades expõem seus componentes via `entity.Components` — um struct `ComponentAddresses` de endereços `uintptr_t`. Passe cada endereço para o `ComponentsService::Read*` correspondente para obter um snapshot tipado por valor.

```cpp
for (const auto& e : snap.Entities) {
    if (!e.Components.HasLife()) continue;
    PluginSDK::Life life = ctx()->Components.ReadLife(e.Components.Life);
    if (life.Valid && life.Health.Current > 0) {
        ctx()->Log.Info("alive monster");
    }
}
```

Existem **21 leitores de componentes**: `ReadLife`, `ReadRender`, `ReadPositioned`, `ReadTargetable`, `ReadChest`, `ReadShrine`, `ReadStack`, `ReadCharges`, `ReadPlayer`, `ReadAnimated`, `ReadTransitionable`, `ReadTriggerableBlockage`, `ReadMinimapIcon`, `ReadStateMachine`, `ReadBase`, `ReadMods`, `ReadStats`, `ReadBuffs`, `ReadActor`, `ReadNpc`, `ReadDiesAfterTime`.

`ComponentAddresses` em si contém 24 slots: os 21 acima mais três marcadores (`Buffs`, `WorldItem`, `AreaTransition`) e `OMP` (interno do host). `Buffs` é um marcador de presença — a lista real de buffs vem de `EnumerateBuffs`. `WorldItem` / `AreaTransition` são marcadores de tipo de entidade em vez de componentes reais. Todos os slots têm predicados `HasX()` correspondentes em `ComponentAddresses`.

Leitores no estilo de coleção para componentes com dados de tamanho variável:

```cpp
auto buffs  = ctx()->Components.EnumerateBuffs(e.Components.Buffs);            // std::vector<Buff>
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);     // std::vector<ActiveSkill>
auto stats  = ctx()->Components.EnumerateStats(e.Components.Stats);            // std::vector<StatEntry>
auto mods   = ctx()->Components.EnumerateItemMods(e.Components.Mods);          // std::vector<Mod>
auto mmods  = ctx()->Components.EnumerateMonsterMods(e.Components.OMP);        // std::vector<MonsterMod>
```

Helpers de conveniência (one-shot — eles chamam `Read*` internamente para você):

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

**Detectando os modificadores de um monstro no spawn** — `EnumerateMonsterMods` lê os mods sorteados de um monstro diretamente do seu componente `ObjectMagicProperties` (`Components.OMP`), de modo que você consegue identificá-lo no instante em que ele aparece, *antes* de qualquer buff relacionado (por exemplo `abyss_lightless_well_immune_XX`) ser aplicado. Cada `MonsterMod` expõe `Id` / `Name` / `Metadata` (as colunas de Mods.dat) mais `Hash16` / `Hash32`:

```cpp
bool HasAmanamuMod(const PluginSDK::Entity& e) {
    if (!e.Components.HasOMP()) return false;
    for (const auto& mod : ctx()->Components.EnumerateMonsterMods(e.Components.OMP)) {
        if (mod.Id == "MonsterAbyssLightlessFaction1") return true;   // chave mais estável
        if (mod.Hash32 == 0xBFDA2A36) return true;
        if (mod.Metadata == "Metadata/Monsters/MonsterMods/LeagueAbyss/LightlessWells") return true;
    }
    return false;
}
```

Uma flag `Valid` em cada struct retornado permite tratar "endereço do componente era 0 / leitura falhou" sem exceções. Se você já possui o struct pai (`Life`, `Mods`, …), acesse seus campos diretamente em vez de chamar o helper novamente — o helper relê o componente a cada vez.

**Distinguindo efeitos de chão** — muitos efeitos de chão compartilham o caminho de entidade único `Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect`, então o caminho sozinho não consegue distinguir Shocked Ground de Burning Ground. `ReadGroundEffect` resolve o componente `GroundEffect` da entidade e sua linha em `groundeffects.datc64`. Passe o **endereço da entidade** (o componente `GroundEffect` não está em `Components`, então o host o resolve para você — mesma convenção que `ReadPathfinding`), depois compare com `TypeId`, a chave estável independente de patch:

```cpp
for (const auto& e : snap.Entities) {
    if (e.Path != L"Metadata/Effects/Spells/ground_effects/VisibleServerGroundEffect") continue;
    PluginSDK::GroundEffect ge = ctx()->Components.ReadGroundEffect(e.Address);
    if (!ge.Valid) continue;
    // ge.TypeId -> "ShockedGround" / "IgnitedGround" / "CausticCloud" / "ChilledGround" / ...
    // ge.Radius -> unidades do mundo; desenhe um círculo em (e.WorldX, e.WorldY, e.WorldZ) com esse raio
    if (ge.TypeId == "ShockedGround") {
        // destaque conforme sua config (cor/alfa indexados por ge.TypeId)
    }
}
```

O struct `GroundEffect`:

| Campo | Significado |
|---|---|
| `Valid` | `false` se a entidade não tem componente `GroundEffect` ou a leitura falhou |
| `TypeId` | Id de `groundeffecttypes` — a chave estável para comparar (ex.: `ShockedGround`) |
| `Radius` | Raio do efeito em unidades do mundo; `0` quando a variante não o define |
| `EndEffect` | Comportamento de término: `fadeout` / `close` / `end` |
| `BuffVisual1` | Id de `buffvisuals` (ex.: `ground_fire_burn_white`); vazio se não definido |
| `BuffVisual2` | Nome em `buffdefinitions` (ex.: `ground_tar_gold`); vazio se não definido |
| `AoFile` | Primeiro caminho visual `.ao`/`.aoc`; vazio se nenhum |
| `GroundEffectsRowAddr` / `GroundEffectTypesRowAddr` | Ponteiros brutos de linha dat (estáveis por sessão) para referência cruzada avançada |

A posição no mundo do efeito vem da própria entidade (`Entity.WorldX/Y/Z`, ou os componentes `Render`/`Positioned`), então não é duplicada no struct. `ReadGroundEffect` relê a cada chamada, então armazene em cache o resultado por intervalo de scan. Retorna um `GroundEffect` inválido em hosts construídos antes desta API (está na cauda append-only do SDK v6 e é verificado contra null).

### Campos de ActiveSkill

`EnumerateActiveSkills(actorAddr)` retorna um `ActiveSkill` para cada skill concedida/socketada no `Actor` da entidade. Além de `Name`, o struct carrega o estado de cooldown e um descritor decodificado de gema/socket:

| Campo | Significado |
|---|---|
| `Name` | Nome interno da skill |
| `CurrentSize` / `TotalUses` / `UseStage` | Contadores de estágio / uso (raw) |
| `CastType` | Id bruto do tipo de cast |
| `TotalCooldownMs` | Duração total do cooldown, em milissegundos |
| `CanBeUsed` | Flag do host "utilizável agora" |
| `MaxUses` | Cargas de cooldown que a skill possui (`0` = não vinculada a cooldown) |
| `TotalActiveCooldowns` | Cargas atualmente em cooldown. **Usos restantes = `MaxUses - TotalActiveCooldowns`** quando `MaxUses > 0`. |
| `GrantedEffectsPerLevelAddr`, `ActiveSkillsDatAddr`, `GrantedEffectStatSetsPerLevelAddr`, `SkillDetailsAddr` | Endereços brutos de linha DAT — passe para `ctx()->Memory.Read*` para obter dados mais profundos da skill. |
| `EquipmentInfoPacked` | Valor bruto compactado de gema/socket (decodificado em `Equipment`, abaixo). |

O valor compactado é decodificado automaticamente em `skill.Equipment`:

| Campo `Equipment` | Significado |
|---|---|
| `GemNameHash` | 16 bits superiores — hash de identidade da gema |
| `InventorySlot` | Slot de equipamento (baseado em 1) onde a gema está encaixada |
| `LinkIndex` | Índice do grupo de links dentro do item |
| `SocketIndex` | Índice do socket dentro do grupo de links |
| `UnknownFlag` / `CanBeOnPlayerItem` | Flags residuais (layout de bits em `PluginSDK.h`) |

```cpp
auto skills = ctx()->Components.EnumerateActiveSkills(e.Components.Actor);
for (const auto& s : skills) {
    if (s.MaxUses > 0) {
        int remaining = s.MaxUses - s.TotalActiveCooldowns;
        ctx()->Log.Info((s.Name + ": " + std::to_string(remaining) +
                         "/" + std::to_string(s.MaxUses) + " charges").c_str());
    }
    // s.Equipment.LinkIndex / s.Equipment.SocketIndex — onde a gema está
}
```

### Stats avaliadas por skill & DPS (`EnumerateSkillStats`)

`EnumerateSkillStats(skillDetailsAddr)` expõe os próprios containers de stats avaliadas do jogo para uma skill — incluindo a família de DPS que o painel de skills do jogo exibe. Passe `ActiveSkill::SkillDetailsAddr` a partir de um resultado de `EnumerateActiveSkills` do **mesmo frame** (endereços de skill ficam obsoletos entre frames/mudanças de área; um endereço obsoleto retorna com segurança um vetor vazio, assim como um host construído antes desta API).

Cada `SkillStatEntry` retornado é `{SetIndex, StatId, Value}`:

- **`SetIndex 0` é o conjunto de stats do contexto atual da skill** — presente em toda skill, persistente (sobrevive a painéis fechados), e a fonte exata da linha de DPS do painel de skills.
- Conjuntos posteriores são os conjuntos de stats por parte da skill — em skills de invocação/comando, as stats do lado do minion ficam ali.
- `StatId` é o **índice da linha de Stats.dat + 1** (a chave de stat em tempo de execução do engine; `0` é o sentinela "sem stat" do jogo). Resolva os nomes fazendo dump de `Stats.dat`.
- `Value` é um `int32` bruto; muitas stats da família DPS são fixed-point ×100.

IDs de runtime úteis:

| StatId (PoE2 1.0.1) | Stat (linha de Stats.dat + 1) | Escala |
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

Ressalvas importantes:

- **A família de DPS é virtual.** O engine calcula essas stats via callbacks (`DPS = rate/100 × avg damage`) e armazena o resultado apenas para os contextos que exibiu. O conjunto do contexto atual carrega o último valor que o próprio jogo avaliou; contextos alternativos (abas de tooltip de infusão, previews de troca de arma) são avaliados de forma transitória no hover e não são legíveis de forma persistente. Os valores podem, portanto, ficar alguns pontos percentuais atrás do tooltip ao vivo em monstros com buffs de dano dinâmicos — a própria lista de skills do jogo e o tooltip discordam da mesma forma.
- **O DPS do minion vive no minion.** Os conjuntos de uma skill de invocação descrevem apenas o invocado; os números de "Basic Attack" do tooltip vêm do Actor da entidade do minion — enumere as entidades, encontre o monstro amigável e então `EnumerateActiveSkills(minion.Components.Actor)` → `EnumerateSkillStats(...)` na skill de ataque dele.
- `EnumerateActiveSkills` retorna **duas entradas por nome de skill** (contextos de avaliação diferentes, ex.: troca de armas) — consulte ambas se estiver procurando uma stat específica.

### Campos de Entity

Cada `Entity` (incluindo `snap.Player` e membros de `snap.Entities`) carrega o mesmo conjunto de campos:

| Grupo | Campos |
|---|---|
| Identidade | `Id`, `Address`, `EntityDetailsAddress`, `RenderComponentAddress`, `IsValid` |
| Classificação | `EntityType`, `EntitySubtype`, `EntityState`, `Rarity`, `Reaction`, `Zone` (`NearbyZone`: InnerCircle≈60 / OuterCircle≈120 / Far) |
| Posição | `GridPositionX`, `GridPositionY`, `TerrainHeight`, `WorldX/Y/Z`, `ModelBoundsZ` |
| Vitais rápidos | `CurrentHP`, `MaxHP`, `CurrentES`, `MaxES` (evita um `ReadLife` se você só precisa dos totais) |
| Strings | `Path` (`std::wstring`, `Metadata/...`), `PlayerName` (`std::wstring`), `TgtPath` (`std::string`, reservado, sempre vazio) |
| Estado | `IsSleeping`, `IsChestOpened` |
| Componentes | `Components` (sub-struct `ComponentAddresses`) |

### Observando uma entidade específica

Para rastrear uma entidade através de frames (por exemplo, um baú que o jogador está abrindo) sem varrer a lista completa de entidades a cada frame, peça-a pelo id: `GetWatchedComponents(id)` responde para qualquer entidade da lista atual do host, observada ou não, e retorna `std::nullopt` quando a entidade não está nela. Nada mantém uma entidade legível depois que ela saiu da lista, então peça de novo a cada frame e nunca guarde os endereços. `Watch(id)` não fixa nada: apenas marca o id, e `IsWatched(id)` passa a dizer se o host viu essa entidade ativa (awake). Essa resposta continua `true` depois que a entidade foi embora, até `Unwatch(id)` ou até o jogo ser desconectado, e as marcas são compartilhadas por todos os plugins.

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

`FindById(id)` retorna `std::optional<Entity>` para lookups one-shot, e `GetPlayer()` sempre retorna o jogador local.

### Itens no chão (contêineres WorldItem)

Itens largados no chão aparecem em `snap.Entities` como entidades `EntityType::Item` no caminho `Metadata/MiscellaneousObjects/WorldItem`. Estas são **entidades contêiner** — elas não carregam `Mods` / `Base` / `Stack` / `Sockets` diretamente. A entidade real do item fica a uma indireção de distância.

Para obter a entidade interna do item como um snapshot `Entity` regular, use `Entities.GetWorldItemInner`:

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

`GetWorldItemInner` só tem sucesso em contêineres WorldItem reais — chamá-lo com um endereço de item de inventário retorna `std::nullopt`. Se você quiser o mesmo formato de dados dos itens de inventário (sem percorrer componentes manualmente), a família `Inventory.ReadItem*` da próxima seção resolve contêineres WorldItem de forma transparente.

---

## 8. Inventário

`ctx()->Inventory.Scan(inventoryId)` dispara um rescan do lado do host. Use `-1` para varrer todos os inventários.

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

Cada `Inventory` também expõe um struct `Grid` descrevendo onde o inventário é desenhado na tela:

```cpp
if (inv.Grid.Valid) {
    float originX = inv.Grid.GridScreenX;
    float originY = inv.Grid.GridScreenY;
    float cell    = inv.Grid.CellSize;
    // Slot (x, y) screen-space top-left = (originX + x*cell, originY + y*cell)
}
```

Para pegar um único inventário por id (retorna o mesmo struct com `Items` já populado):

```cpp
PluginSDK::Inventory backpack = ctx()->Inventory.Get(/*inventoryId=*/1);   // 1 = MainInventory1, the 12x5 backpack
```

Ou se você só quer o vetor de itens sem o struct envoltório:

```cpp
std::vector<PluginSDK::InventoryItem> items = ctx()->Inventory.GetItems(1);
```

Ids comuns: `1` a mochila (`MainInventory1`, 12x5), `12` o cinto de frascos, `13` o item no cursor (`Cursor1`), `10001` a loja do Ritual aberta (a janela "Favours", `"RitualShop"`), `10002` a aba aberta do stash da guilda (abaixo), `10003` a aba aberta de uma loja de NPC (abaixo; só por id, nunca em `GetAll()`), `10004` a janela de itens aberta de um baú (abaixo; só por id, nunca em `GetAll()`), de `10100` a `10163` as abas da própria loja de mercador do jogador (abaixo; só por id, nunca em `GetAll()`). As abas do stash próprio aparecem como ids adicionais enquanto o seu painel está visível. As listagens só são atualizadas depois de `Scan`: leia-as um ou dois frames (≥ 60 ms) depois e espere que as varreduras de plugins sejam puladas enquanto a automação de crafting do host estiver em execução (ela ativa `ctx()->Game.IsHostAutomationActive()`, §6).

`PluginAbi.h` dá nome aos ids reservados: `PSDK_INVENTORY_ID_RITUAL_SHOP` (`10001`), `PSDK_INVENTORY_ID_GUILD_STASH` (`10002`), `PSDK_INVENTORY_ID_NPC_SHOP` (`10003`) e `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST` (`10100`) com `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT` (`64`). Use os nomes em vez dos números. O contêiner de itens `10004` (abaixo) ainda não tem nome ali: use o número.

### Stash da guilda — o id reservado `10002`

A **aba do stash da guilda** atualmente aberta é publicada como um inventário sintetizado próprio, sob o id reservado `PSDK_INVENTORY_ID_GUILD_STASH` (`10002`), com `GetName()` retornando `"GuildStash1"`. A aba da guilda não existe na lista de inventários do jogador do próprio jogo, então esta é a única forma de alcançá-la — e a forma de distinguir o armazenamento da guilda das abas de stash pessoais do jogador antes de depositar ou sacar:

```cpp
for (const auto& inv : ctx()->Inventory.GetAll()) {
    if (PluginSDK::IsGuildStashInventory(inv)) {
        // The OPEN guild tab: full grid + items, same layout as any other inventory.
    }
}
```

Detalhes do contrato:

- **Um id cobre todo o stash da guilda.** O jogo materializa apenas a aba da guilda *selecionada*, então trocar de aba republica o id `10002` com a grade e os itens da nova aba, e fechar o painel o remove por completo de `GetAll()`/`Get()`.
- A geometria da grade, os retângulos de tela por item (incluindo abas especiais da guilda, como as de moeda e de pedras do caminho) e todos os helpers por item funcionam exatamente como nas abas pessoais.
- Este é um contrato em nível de dados (sem mudança de ABI, o SDK continua v6): em hosts anteriores ao publicador da guilda, o id simplesmente nunca aparece. Prefira `PluginSDK::IsGuildStashInventoryId(id)` / o prefixo de nome `"GuildStash"` a fixar o número no código.

### Loja de NPC — o id reservado `10003` (desktop 392+)

A aba aberta de uma loja de NPC, a janela **"Buy or Sell"** do jogo (um vendedor da cidade, um apostador, a loja de um mercador de jogador), é publicada como um inventário sintetizado próprio, sob o id reservado `10003`, com `GetName()` retornando `"NpcShop"`. O estoque da loja não está na lista de inventários do jogador do jogo, então esta é a forma de lê-lo sem passar o mouse sobre nenhum item: cada item vem com o seu `Address` e o seu retângulo na tela.

```cpp
constexpr int kNpcShopInventoryId = PSDK_INVENTORY_ID_NPC_SHOP;   // 10003

// Peça de novo a cada algumas centenas de ms enquanto precisar da loja, não a cada frame: cada varredura
// percorre a interface do jogo, e em hosts anteriores ao desktop 426 um pedido substitui o pendente de outro plugin.
if (now - lastShopScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kNpcShopInventoryId);   // assíncrono: a leitura chega um ou dois frames depois
    lastShopScan = now;
}
PluginSDK::InventorySnapshot shop = ctx()->Inventory.ReadSnapshot(kNpcShopInventoryId);
if (shop.Ready && shop.Value.Grid.Valid) {
    for (const auto& item : shop.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: o retângulo do item na tela
        // item.SlotX / SlotY / Width / Height: as suas células na grade da aba
        // ctx()->Inventory.ReadItemMods(item.Address): os seus mods (guarde-os em cache, veja abaixo)
    }
}
```

Detalhes do contrato:

- **Só por id, sob demanda.** `Get(10003)`, `GetItems(10003)` e `ReadSnapshot(10003)` respondem por ele; `GetAll()` nunca o lista (plugins que percorrem `GetAll()` tomam qualquer grade que não seja um inventário do jogador por um stash aberto, e um Ctrl+clique no estoque de um vendedor o compra). O host lê a loja no seu `Scan(10003)`, em toda varredura completa durante 5 segundos depois do seu último (seja do próprio host, seja de outros plugins) e, nesse tempo, também nas varreduras de outros inventários enquanto o `10003` já estiver publicado; quando ninguém o pede há 5 segundos, a próxima varredura completa o remove. Por isso, continue chamando `Scan(10003)` (a cada 250–1000 ms) enquanto desenha.
- **Só a aba aberta.** O jogo mantém todas as abas da janela na memória, e o host publica a que está na tela. Trocar de aba republica o `10003` com os itens da nova aba.
- **Fechar a janela.** Só uma varredura muda a leitura. Depois que a janela fecha, `Scan(10003)` ou um `Scan(-1)` completo remove o `10003`; uma varredura de outro inventário mantém a última leitura para `Get` / `GetItems` com `Grid.Valid == false`, todo `ScreenValid == false` e o `Address` do próprio inventário em 0, e `ReadSnapshot(10003)` então não está `Ready`. Até que alguma varredura rode, a última leitura permanece exatamente como estava, ainda `Grid.Valid`: é por isso que você continua fazendo varreduras enquanto desenha. Enquanto a janela está aberta mas não mostra nenhuma grade de aba (uma negociação na tela, uma troca de aba pega no meio), a última leitura é mantida da mesma forma, fora da tela.
- **Todo item tem o seu retângulo.** A grade da loja é uniforme, e o host faz a conta da grade por você: `ScreenValid` é `true` em todo item de uma leitura cujo `Grid.Valid` é `true` (em outras grades uniformes ele continua `false` e você usa `Grid`, acima).
- **Mods.** `item.Address` funciona com todas as chamadas `ReadItem*` e com `ReadItemMods`. O estoque comum de um vendedor traz os seus mods; o estoque de um apostador não traz nenhum (o jogo não os conhece antes da compra), então `ReadItemMods` retorna listas vazias nesse caso. Leia os mods de um item uma vez em vez de a cada frame e guarde-os por `item.Address` junto com `item.Path`, `SlotX` e `SlotY`; descarte-os quando o `10003` desaparecer ou a área mudar, porque o jogo reutiliza endereços de itens depois de uma reposição do estoque.
- Este é um contrato em nível de dados (sem mudança de ABI, o SDK continua v6). Um host mais antigo nunca publica o id, e o seu `GetName(10003)` retorna `"Inventory_10003"`, o que diz ao plugin em qual host ele está rodando.

### Contêiner de itens — o id reservado `10004` (desktop 415+)

A janela de itens aberta de um baú (o `GenericItemContainer` do jogo; por exemplo, o baú de recompensa **"War Spoils"**, que diz **"Take 1 item"**) é publicada como um inventário sintetizado próprio, sob o id reservado `10004`, com `GetName()` retornando `"ItemContainer"`. Os itens do baú não estão na lista de inventários do jogador do jogo, então esta é a forma de lê-los sem passar o mouse sobre nenhum item: cada item vem com o seu `Address` e o seu retângulo na tela.

```cpp
constexpr int kItemContainerInventoryId = 10004;   // ainda sem nome PSDK_INVENTORY_ID_*

// Peça a cada poucas centenas de ms enquanto desenha, não a cada frame; um Scan(-1) completo que você já faz também o lê.
if (now - lastChestScan >= std::chrono::milliseconds(250)) {
    ctx()->Inventory.Scan(kItemContainerInventoryId);   // assíncrono: a leitura chega um ou dois frames depois
    lastChestScan = now;
}
PluginSDK::InventorySnapshot chest = ctx()->Inventory.ReadSnapshot(kItemContainerInventoryId);
if (chest.Ready && chest.Value.Grid.Valid) {
    for (const auto& item : chest.Value.Items) {
        if (!item.ScreenValid) continue;
        // item.ScreenX / ScreenY / ScreenW / ScreenH: o retângulo do item na tela
    }
}
```

Detalhes do contrato:

- **Só por id.** `Get(10004)`, `GetItems(10004)` e `ReadSnapshot(10004)` respondem por ele; `GetAll()` nunca o lista (plugins que percorrem `GetAll()` tomam qualquer grade que não seja um inventário do jogador por um stash aberto, e um Ctrl+clique na janela do baú pega o item). O host lê a janela no seu `Scan(10004)` e, ao contrário da loja de NPC, em toda varredura completa enquanto a janela estiver aberta, seja quem for que a pediu (o próprio host ou qualquer plugin); enquanto o `10004` estiver publicado, as varreduras de outros inventários também o leem de novo. Se você mesmo não faz varreduras completas, continue chamando `Scan(10004)` (a cada 250–1000 ms) enquanto desenha.
- **Fechar a janela.** Só uma varredura muda a leitura. Depois que a janela fecha, `Scan(10004)` ou um `Scan(-1)` completo remove o `10004`; uma varredura de outro inventário mantém a última leitura para `Get` / `GetItems` com `Grid.Valid == false`, todo `ScreenValid == false` e o `Address` do próprio inventário em 0, e `ReadSnapshot(10004)` então não está `Ready`. Até que alguma varredura rode, a última leitura permanece exatamente como estava, ainda `Grid.Valid`.
- **Todo item tem o seu retângulo.** A grade do baú é uniforme (12x12 no War Spoils), então `ScreenValid` é `true` em todo item de uma leitura cujo `Grid.Valid` é `true`.
- **Mods.** `item.Address` funciona com todas as chamadas `ReadItem*` e com `ReadItemMods`. Descarte o que você guarda por `item.Address` quando o `10004` desaparecer ou a área mudar: o jogo reutiliza endereços de itens.
- Este é um contrato em nível de dados (sem mudança de ABI, o SDK continua v6). Um host mais antigo nunca publica o id, e o seu `GetName(10004)` retorna `"Inventory_10004"`, o que diz ao plugin em qual host ele está rodando.

### Abas de mercador — os ids reservados `10100+` (desktop 395+)

As abas da própria loja de mercador do jogador, a janela **"Manage Shop"** de Ange, o mercador do esconderijo do jogador, são publicadas como inventários sintetizados sob os ids reservados `PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k` (`10100 + k`, k de 0 a `PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT - 1` = 63), com `GetName()` retornando `"MerchantTab"` para cada uma. Uma aba carregada continua legível depois que a janela fecha, então um plugin pode mostrar os anúncios do jogador, com os seus preços e bloqueios (`ReadItemListing`, abaixo), sem passar o mouse sobre nenhum item.

```cpp
// Peça a cada 250-1000 ms enquanto mostra as abas, não a cada frame.
if (now - lastMerchantScan >= std::chrono::milliseconds(500)) {
    ctx()->Inventory.ScanMerchantTabs();   // assíncrono: as leituras chegam um ou dois frames depois
    lastMerchantScan = now;
}
for (int k = 0; k < PSDK_INVENTORY_ID_MERCHANT_TAB_COUNT; ++k) {
    const int id = PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST + k;   // k não é o número da aba na tela
    PluginSDK::InventorySnapshot tab = ctx()->Inventory.ReadSnapshot(id);
    if (!tab.Ready) continue;                      // não carregada, ou ninguém pediu nos últimos 5 s
    if (tab.ScanStamp == lastStamp[k]) continue;   // nada novo desde a última vez que você leu esta aba
    lastStamp[k] = tab.ScanStamp;
    for (const auto& item : tab.Value.Items) {
        // Leia agora, com o endereço desta varredura: o jogo substitui a entidade de um item
        // anunciado sempre que o anúncio dele muda.
        PluginSDK::ItemListing listing = ctx()->Inventory.ReadItemListing(item.Address);
        // Guarde o resultado por (id, item.SlotX, item.SlotY, item.Path), nunca por item.Address.
        // item.ScreenValid: item.ScreenX / ScreenY / ScreenW / ScreenH enquanto esta aba estiver na tela
    }
}
```

Detalhes do contrato:

- **Só por id, sob demanda.** `Scan(id)`, `Get`, `GetItems` e `ReadSnapshot` aceitam os ids de mercador; `GetAll()` nunca os lista. Um Ctrl+clique num item anunciado o tira da loja, então nunca trate uma aba de mercador como um stash. `PluginSDK::IsMerchantTabInventoryId(id)` reconhece a faixa.
- **Só no seu próprio esconderijo, só as abas que o jogador mostrou.** O jogo carrega os itens de uma aba quando o jogador mostra essa aba pela primeira vez na janela Manage Shop depois de entrar no esconderijo; até lá a aba está ausente, não vazia. Peça ao jogador que abra o Manage Shop e clique uma vez em cada aba. Sair do esconderijo remove todas as abas, e depois de voltar cada uma precisa ser mostrada de novo. Uma aba carregada continua legível com a janela fechada.
- **O número k não é o número da aba na tela**, e os ids não dizem nada sobre a ordem das abas ali. Percorra a faixa inteira, como acima.
- **Continue pedindo.** Uma aba só é publicada enquanto algum plugin tiver pedido as abas de mercador nos últimos 5 segundos, e cada publicação lê a aba de novo: o jogo pode substituir a entidade de um item anunciado mesmo com a janela fechada. Uma leitura com mais de 5 segundos fica ausente para `Get`, `GetItems` e `ReadSnapshot`, mesmo quando nenhuma varredura roda mais. Por isso, continue pedindo a cada 250–1000 ms enquanto as mostra.
- **Várias abas: `ScanMerchantTabs()`.** `ScanMerchantTabs()` é a única forma de manter várias abas publicadas: ele pede o primeiro id, o que diz ao host que um plugin quer as abas de mercador, e depois uma varredura completa, que lê cada aba carregada. Um `Scan(id)` de um único id de mercador lê só essa aba, e as outras somem em até 5 segundos; use-o só em um plugin que mostra uma única aba que ele já viu `Ready`. Dois pedidos `Scan(id)` no mesmo frame substituem um ao outro (hosts anteriores ao desktop 426 guardam um único pedido pendente), então `Scan(10100); Scan(10101);` lê só `10101`. Não sonde os 64 ids com `Scan(id)`, um por frame, para achar as abas carregadas: cada varredura percorre toda a árvore de interface do jogo.
- **Os endereços dos itens mudam.** O jogo substitui a entidade de um item anunciado sempre que atualiza o anúncio (o item anunciado, o seu curto período de edição encerrado, o seu bloqueio encerrado). Guarde o que mantiver por id da aba + `SlotX` / `SlotY` + `Path`, nunca por `Address`, e passe a `ReadItemListing`, `ReadItemGrantedSkills` e às outras chamadas `ReadItem*` só um `Address` de uma varredura do último segundo.
- **Retângulos só na tela.** `Grid.Valid` e, em cada item, `ScreenValid` com `ScreenX` / `ScreenY` / `ScreenW` / `ScreenH` só são preenchidos enquanto a grade dessa aba estiver na tela. As células desta grade não são necessariamente quadradas: use o retângulo do próprio item, não `Grid.CellSize`.
- Este é um contrato em nível de dados para os ids (sem mudança de ABI, o SDK continua v6). Um host mais antigo nunca os publica, e o seu `GetName(10100)` retorna `"Inventory_10100"`. Hosts anteriores a estes ids listavam as abas carregadas em `GetAll()` sob ids negativos: não confie neles.

### Ler um anúncio (`ReadItemListing`) (desktop 395+)

`ReadItemListing(item)` lê do jogo o anúncio de um item: a nota que ele tem, o preço dessa nota e o estado de bloqueio do item. Cada chamada lê o jogo de novo (nada fica em cache), de qualquer thread. `item` é o `Address` de um item de inventário de uma varredura do último segundo, ou um WorldItem no chão.

```cpp
PluginSDK::ItemListing l = ctx()->Inventory.ReadItemListing(item.Address);
if (!l.Supported) {
    // Um host mais antigo: a chamada não existe ali.
} else if (l.Status == 1) {
    if (l.HasPrice) {
        // "~b/o 75 divine": l.PriceKind == PSDK_LISTING_PRICE_BO, l.Amount == 75.0, l.Currency == "divine"
    }
    if (l.Locked) {
        // O jogo mostra o cadeado. l.LockUntilUnix estima quando ele some.
    }
} else if (l.Status == -2) {
    // O host não consegue ler a memória do jogo agora: peça de novo mais tarde.
}
```

| Campo de `ItemListing` | Significado |
|---|---|
| `Supported` | `false` num host mais antigo que esta chamada (`HasItemListing()` diz isso de antemão) |
| `Status` | `1` lido (um item sem nota também); `-1` ilegível (não há mais item no endereço, ou um valor em que o host não confia); `-2` o host não consegue ler a memória do jogo agora (sem jogo, ou ainda sem dados do jogo para esta versão do jogo): peça de novo mais tarde. Os outros campos só são preenchidos com `1` |
| `HasNote` / `Note` | O item tem uma nota; `Note` é a nota inteira, em UTF-8 |
| `PriceKind` | A primeira palavra da nota, comparada sem diferenciar maiúsculas de minúsculas: `PSDK_LISTING_PRICE_BO` (`~b/o`), `PSDK_LISTING_PRICE_PRICE` (`~price`), `PSDK_LISTING_PRICE_ABO` (`~a/b/o`), `PSDK_LISTING_PRICE_EABO` (`=a/b/o`), `PSDK_LISTING_PRICE_SKIP` (`~skip`, nunca um preço), `PSDK_LISTING_PRICE_NONE` (sem nota, ou outra palavra) |
| `HasPrice` / `Amount` / `Currency` | A nota contém um preço: `Amount` é maior que 0 e nem sempre inteiro (`5.5`, `1/2` = 0.5); `Currency` é o código da moeda como a nota o escreve (abaixo) |
| `Locked` / `LockUntilUnix` | O jogo mostra o cadeado no item; `LockUntilUnix` é quando o bloqueio termina, em segundos unix (0 = nenhum), uma estimativa (abaixo) |
| `EditGrace` | O jogo marca o anúncio como no seu curto período de edição após uma mudança de preço, antes de o bloqueio começar |
| `Secured` | O jogo marca o anúncio como reservado por um comprador |
| `CannotRemove` | O jogo marca o anúncio como um que o vendedor não pode retirar agora |

- **O fim do bloqueio é uma estimativa.** `Locked` espelha o cadeado do jogo. O servidor do jogo levanta o bloqueio com uma atualização, às vezes antes de `LockUntilUnix`; `Locked` com um fim já no passado significa que essa atualização ainda não chegou. Leia o anúncio de novo depois da próxima varredura em vez de fazer uma contagem regressiva ao segundo.
- **`EditGrace`, `Secured` e `CannotRemove`** espelham marcas que o jogo guarda no anúncio. Mostre-as como indicações do jogo: quem decide se o jogador pode mudar o preço de um item ou retirá-lo é o jogo.
- **Códigos de moeda.** `Currency` é o código como a nota o escreve, por exemplo `"divine"`: compare strings, não existe id numérico de moeda. Uma nota digitada à mão pode trazer qualquer palavra de 1 a 31 caracteres ASCII, então trate um código que você não conhece como desconhecido. Os códigos da própria lista de preços do jogo no momento em que isto foi escrito, na ordem dela:

| Código | Moeda |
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

- **A chamada crua.** `HostAbi::read_item_listing(item, &abi, note, note_size)`: defina primeiro `abi.size_bytes = sizeof(ItemListingAbi)`; o host preenche no máximo essa quantidade de bytes, escreve de volta em `size_bytes` o número que preencheu e deixa intactos os bytes depois deles. A nota chega terminada em NUL e cortada num limite de caractere para caber; um `note` NULL ou um `note_size` de 0 pede só `abi.note_bytes`, o comprimento completo da nota. Retorna `Status` como acima, e `0` quando `abi` é NULL ou o seu `size_bytes` não cobre `flags`. `ReadItemListing` faz tudo isso por você e pede de novo quando uma nota não cabe em 1 KiB.

### Habilidades que um item concede (`ReadItemGrantedSkills`) (desktop 395+)

Alguns itens concedem uma habilidade: um amuleto que rolou uma de várias habilidades, um cajado, um cetro. `ReadItemMods` mostra o mod por trás disso, não a habilidade. `ReadItemGrantedSkills(item)` lista as próprias habilidades, cada uma com o nível da sua gema, para qualquer item: equipado, na mochila ou numa aba do stash, numa aba de mercador ou no chão (um WorldItem).

```cpp
PluginSDK::GrantedSkillList g = ctx()->Inventory.ReadItemGrantedSkills(item.Address);
if (g.Supported && g.Status > 0) {
    for (const PluginSDK::GrantedSkill& s : g.Skills) {
        // s.Name:  o nome da gema no idioma do jogo, UTF-8 (em geral o da habilidade)
        // s.Path:  o seu caminho de metadados, "Metadata/Items/Gems/SkillGem..." (compare sem diferenciar maiúsculas)
        // s.Level: 1-40, ou -1 quando ilegível
    }
}
```

- `Status`: o número de habilidades (`Skills` as contém, na ordem do item); `0` o item não concede nenhuma (um cinto, a maioria dos itens); `-1` ilegível; `-2` o host não consegue ler a memória do jogo agora: peça de novo mais tarde. `Supported` é `false` num host mais antigo que esta chamada (`HasGrantedSkills()` diz isso de antemão).
- `Name` é o nome da gema, em geral o da habilidade; pode ser mais curto que o nome próprio da habilidade (por exemplo, "Skeletal Warrior" de um cetro para a habilidade "Skeletal Warrior Minion"). Chega no idioma do jogo (veja "Texto de item localizado" abaixo); como chave que não muda com o idioma, use `Path`, comparado sem diferenciar maiúsculas de minúsculas (o jogo escreve alguns caminhos com `items` em minúsculas).
- `Level` é -1 quando o host não consegue lê-lo; o resto da entrada continua válido.
- `GemEntity`, a entidade da gema, muda sempre que o jogo reenvia o item, como `item.Address`: não a guarde.
- Cada chamada lê o jogo de novo: leia as habilidades de um item uma vez (numa aba de mercador, uma vez por varredura nova), não a cada frame.
- **A chamada crua.** `HostAbi::enumerate_item_granted_skills(item, cb, userdata)` visita um `GrantedSkillAbi` por habilidade (as suas strings só valem durante o callback; `cb` retorna 0 para parar; um `cb` NULL só conta) e retorna o número de visitas, ou -1 / -2 como acima.

### A janela "The Well of Souls" (`ReadUnveilOptions`) (desktop 396+)

The Well of Souls é a janela onde o modificador ainda não revelado de um item é revelado: o jogador coloca o item no espaço do poço e pressiona Reveal, o jogo oferece três modificadores, e o jogador clica em um e pressiona Confirm. O texto na tela não traz nenhum tier. `ReadUnveilOptions()` lista as ofertas na tela, cada uma com a sua linha de Mods.dat, os seus valores rolados e o seu tier para o item no espaço, numerado como o tooltip avançado do jogo o numera. Cada chamada lê o jogo de novo (nada fica em cache), de qualquer thread.

```cpp
// Enquanto a janela está aberta: algumas vezes por segundo, não a cada frame.
if (now - lastWellRead >= std::chrono::milliseconds(250)) {
    lastWellRead = now;
    PluginSDK::UnveilOptionList offers = ctx()->Inventory.ReadUnveilOptions();
    if (offers.Supported && offers.Status > 0) {
        for (const PluginSDK::UnveilOption& o : offers.Options) {
            // o.Index: o número de opção do jogo (0, 1, 2 na ordem de exibição); o.Selected: a que foi clicada
            // o.Id / o.Hash32 / o.Level / o.GenerationType (1 prefixo, 2 sufixo): a sua linha de Mods.dat
            // o.Tier de o.TierCount: 1 = o melhor para a classe do item no espaço; 0 = sem tier
            // o.ItemEntity: o item no espaço
            std::string line = std::to_string(o.Index) + " " + o.Id + " T" + std::to_string(o.Tier);
            for (int32_t v : o.Values) line += " " + std::to_string(v);   // os valores rolados crus
            ctx()->Log.Info(line.c_str());   // "0 LocalAddedLightningDamageTwoHand6 T5 3 97" numa besta
        }
    }
}
```

Detalhes do contrato:

- **Só as ofertas na tela.** `Status`: o número de ofertas (`Options` as contém na ordem de opções do jogo); `0` nenhuma na tela (a janela está fechada, aberta mas ainda não revelada, ou não foi encontrada); `-1` ilegível (um valor em que o host não confia; nunca uma lista parcial); `-2` o host não consegue ler a memória do jogo agora (sem jogo, ou ainda sem dados de jogo para esta versão do jogo): peça de novo mais tarde. Um `-1` pode ser momentâneo (uma leitura que coincide com o Reveal, uma nova rolagem ou um clique): mantenha a última lista boa e peça de novo na próxima consulta. `Supported` é `false` num host mais antigo que esta chamada (`HasUnveilOptions()` diz isso de antemão). O jogo mantém as últimas ofertas na memória depois que a janela fecha e antes do próximo Reveal; a chamada nunca as informa.
- **Consulte enquanto a janela está aberta**, no máximo algumas vezes por segundo (a cada 250–500 ms), não a cada frame. Durante a animação de revelação as ofertas aparecem uma a uma, então o número delas pode crescer de 1 a 3 ao longo de algumas chamadas. Cada chamada busca na UI do jogo a partir da raiz dela, como `FindElements` a partir da raiz, então consulte só onde o poço pode estar aberto e, de preferência, não a partir do `DrawUI` a cada frame.
- **Identifique uma oferta por `Index`** (e `Hash32`), nunca por um endereço: o jogo cria novos elementos de oferta a cada Reveal, e o mesmo item recebe de novo os mesmos modificadores. `Selected` é `true` na oferta em que o jogador clicou (Confirm ainda não pressionado); no máximo uma oferta está selecionada.
- **O modificador.** `Id`, `Hash32` e `Level` são o `Id` (ASCII), o `HASH32` e o `Level` da sua linha de Mods.dat: compare por `Hash32` ou `Id`, nunca pelo texto na tela. `GenerationType` é 1 para um prefixo, 2 para um sufixo ou 3 (GenerationType 3 de Mods.dat); um modificador de qualquer outro tipo faz a chamada inteira retornar `-1`. `AffixName` é o nome do afixo no idioma do jogo, UTF-8 (veja "Texto de item localizado" abaixo).
- **`Tier`** é o número que o tooltip avançado de item do jogo (Alt) mostra para esse modificador nesse item, 1 = o melhor, do catálogo de mods por classe do POEFixer para a classe do item no espaço; `TierCount` é quantos tiers o modificador tem nessa classe. `0` (com `TierCount` 0) significa sem tier: um modificador sem tiers (os modificadores de lich de Amanamu, Ulaman e Kurgal têm uma única linha por stat), um que o catálogo não lista para esta classe, ou nenhum item lido no espaço. Depois de um patch do jogo, o tier está tão atualizado quanto o catálogo de mods do host.
- **`Values`** são os valores de stat crus rolados do modificador, na ordem dos seus stats (no máximo 8), como `ReadItemMods` dá os mods de um item: "Adds 3 to 97 Lightning Damage" é `{3, 97}`; alguns stats são escalados na tela, por exemplo +1,56% de chance de acerto crítico é `156`.
- **O item no espaço.** `ItemEntity` (o mesmo em todas as ofertas) é o item no espaço do poço, ou 0 quando o host não conseguiu lê-lo (todo `Tier` é então 0). Passe-o para `ReadItemMods`, `ReadItemPath` ou qualquer outra chamada `ReadItem*`; o jogo reenvia o item enquanto a janela está aberta, então pegue-o da última chamada e não o guarde. O espaço também é um inventário, o chamado `Unveiling1`: encontre o seu id em `GetAll()` por `GetName(inv.InventoryId)` (34 no jogo atual; ids de inventário do jogo podem mudar com um patch, então procure-o pelo nome), depois `Scan(id)` e, um ou dois frames mais tarde, `GetItems(id)` / `ReadSnapshot(id)` (continue chamando `Scan(id)` enquanto o lê). Isso funciona também antes do Reveal e depois que a janela fecha: o item fica no espaço. O modificador ainda não revelado do item é lido por `ReadItemMods` como a linha de Mods.dat `VeiledPrefix` ou `VeiledSuffix`.
- **A chamada crua.** `HostAbi::enumerate_unveil_options(cb, userdata)` visita um `UnveilOptionAbi` por oferta, na ordem de opções do jogo (as suas strings só valem durante o callback; `cb` retorna 0 para parar; um `cb` NULL só conta), e retorna o número de visitas, ou 0 / -1 / -2 como acima. Ao contrário das outras structs de visitante, `UnveilOptionAbi` pode crescer no seu fim: o seu primeiro campo, `size_bytes`, é o tamanho da struct do host, e um campo só existe quando cabe inteiro dentro de `size_bytes`. `ReadUnveilOptions` faz isso por você: num host mais antigo, os campos além da sua struct mantêm os seus valores padrão.

### Mods de item: duas APIs, dois escopos

`ComponentsService::ReadMods(addr)` retorna apenas flags de resumo (`IsCorrupted`, `IsRelic`, `IsSplit`, `IsMirrored`, `IsSynthesised`, `IsIdentified`, `Rarity`, `ItemLevel`, `RequiredLevel`, `CraftedModCount`). Ele **não** carrega as listas de mods por categoria.

Para o quadro completo (resumo + listas de mods), use `InventoryService::ReadItemMods(entityAddr)`:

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

Outras leituras diretas por entidade (mais baratas que rescanear quando você já tem um endereço de item):

```cpp
int          rarity = ctx()->Inventory.ReadItemRarity(item.Address);
int          stack  = ctx()->Inventory.ReadItemStackCount(item.Address);
std::string  base   = ctx()->Inventory.ReadItemBaseTypeName(item.Address);
std::string  uniq   = ctx()->Inventory.ReadItemUniqueName(item.Address);
std::string  path   = ctx()->Inventory.ReadItemPath(item.Address);
```

**Itens no chão via API de inventário.** Todas as cinco leituras `Inventory.ReadItem*` acima (e `ReadItemMods`) aceitam TANTO endereços de itens de inventário QUANTO endereços de contêineres WorldItem. Endereços de contêineres são resolvidos automaticamente para o item interno antes da leitura, então o mesmo caminho de código do plugin funciona para itens em mochilas e itens no chão:

```cpp
// `addr` pode ser um endereço de item de inventário ou um contêiner WorldItem.
PluginSDK::ItemMods im = ctx()->Inventory.ReadItemMods(addr);
int          rarity   = ctx()->Inventory.ReadItemRarity(addr);
std::string  baseName = ctx()->Inventory.ReadItemBaseTypeName(addr);
```

Se você precisar dos endereços de componentes do item interno diretamente (por exemplo, para chamar `ctx()->Components.ReadStack(...)` ou percorrer sockets), use `Entities.GetWorldItemInner` da seção 7 em vez disso.

**Texto de mod no estilo do jogo + estatísticas base / agregadas (v6, 2026-06-24).** Formate qualquer chave de stat no mesmo texto que o tooltip do jogo exibe, e leia os valores defensivos base de um item e as propriedades agregadas de mapas/pedras do caminho:

```cpp
// Renderiza um mod da forma que o jogo faz ("19% increased Monster Damage").
for (const auto& m : im.ExplicitMods) {
    std::string text = ctx()->Inventory.FormatStat(m.StatKey, m.Value0, m.Value1);
    if (!text.empty()) { /* draw `text` */ }
}

// Valores defensivos base do item. EnergyShield é o valor calculado pelo jogo;
// Ward/Armour/Evasion são os valores base do item. Valid == false quando o item
// não tem componente Armour (moedas, gemas, joias, pedras do caminho, ...).
PluginSDK::ItemBaseStats bs = ctx()->Inventory.ReadItemBaseStats(item.Address);
if (bs.Valid) { /* bs.EnergyShield, bs.Ward, bs.Armour, bs.Evasion */ }

// Estatísticas agregadas indexadas por stat id — ex.: Item Rarity de uma pedra do caminho (8103),
// Pack Size (8104), Monster Rarity (8105), Monster Effectiveness (8106),
// Waystone Drop Chance (8107).
for (const auto& [statId, value] : ctx()->Inventory.ReadItemAggregatedStats(item.Address)) {
    // mapeie statId -> rótulo você mesmo; os valores são percentuais com sinal
}
```

`FormatStat` usa o conjunto de descrições de stats `.csd` do host (baixado na primeira utilização), portanto retorna uma string vazia até que esses dados estejam prontos — use os campos brutos de `Mod` como alternativa. `ReadItemBaseStats` / `ReadItemAggregatedStats` aceitam endereços de item de inventário OU de contêiner WorldItem. Passe os valores como `Mod` os traz: o texto mostra cada número na unidade que o jogo mostra (1746 de `base_life_regeneration_rate_per_minute` vira `29.1 Life Regeneration per second`).

**Texto de item localizado (host 347+).** Os nomes de tipos base e de mods chegam no idioma do cliente do jogo, em UTF-8: `InventoryItem.BaseTypeName`, `ReadItemBaseTypeName`, `Mod.AffixName`, `Base.BaseTypeName`, `Flask.BaseType`, `Charm.BaseType` e `MonsterMod.Name`; `Player.Name` também é UTF-8. Em um cliente coreano, uma Seal Relic aparece como `인장 유물`, não como `Seal Relic`. Hosts anteriores ao 347 transformavam todo caractere não ASCII em `?` (`?? ??`). `InventoryItem.UniqueName` e `ReadItemUniqueName` são em inglês em qualquer idioma do jogo: o nome próprio de um item único (um não identificado é nomeado pela sua arte) ou o nome aleatório de um raro identificado, então um nome ali não prova que o item é único. `Flask.Name` e `Charm.Name` contêm esse nome quando o item tem um; caso contrário, o tipo base localizado. `Path`, `Mod.Name`, `Mod.StatKey` e `Mod.Id` continuam sendo identificadores ASCII. Compare essas strings byte a byte ou ignorando maiúsculas e minúsculas apenas em ASCII: `std::tolower` em um `char` simples não trata UTF-8. `Ui.FindPanelByStringId` também compara um id em UTF-8, no mesmo formato que `Ui.GetText` / `Ui.GetStringId` retornam.

`FormatStat` sempre retorna inglês. `FormatStatLocalized` retorna o mesmo texto em um idioma do jogo à sua escolha, para que um plugin possa corresponder ao que o jogador vê no jogo:

```cpp
// "Korean", "Russian", "Simplified Chinese", ... ou "ko", "ru", "zh-CN", ...
bool pending = false;
std::string ko = ctx()->Inventory.FormatStatLocalized(m.StatKey, m.Value0, m.Value1, "Korean", &pending);
if (pending) {
    // O host ainda está carregando este idioma: peça de novo em um frame posterior, não guarde em cache o resultado vazio.
} else if (ko.empty()) {
    // Sem texto: idioma ou stat desconhecido, um host cujo conjunto .csd não carregou, ou um host anterior ao 347.
}
```

Idiomas: `English`, `French`, `German`, `Portuguese`, `Russian`, `Thai`, `Traditional Chinese`, `Simplified Chinese`, `Spanish`, `Korean`, `Japanese` (sem diferenciar maiúsculas e minúsculas), ou os códigos curtos `en`, `fr`, `de`, `pt`/`pt-BR`, `ru`, `th`, `zh-TW`, `zh-CN`, `es`, `ko`, `ja`. `nullptr`, `""` e `"English"` retornam o texto de `FormatStat`. A primeira solicitação de um idioma, depois que o conjunto `.csd` do host carregou, analisa esse idioma em segundo plano em bem menos de um segundo; até lá, a chamada retorna uma string vazia com `pending` definido. O host tira o texto dos arquivos `.csd` que já baixa, que contêm todos os idiomas, então nada extra é baixado. Um stat que o jogo nunca traduziu mantém o texto em inglês, como no jogo; um host que não consegue ler seu `stat_descriptions.csd` responde todo stat em inglês. A partir do desktop 371, o idioma do cliente é `ctx()->Lang.GameLanguage().csdName` (§5, "Idioma do programa e do jogo"). Um host mais antigo não o detecta: passe o idioma de que você precisa. Por exemplo, um plugin que já reconhece o rótulo Highlight Items sabe qual idioma o cliente usa.

### Frascos & amuletos

`ctx()->Flasks` é uma visão de conveniência sobre o cinto de utilitários (`Inventory[12]`) — ela reúne as cargas, o estado ativo e o custo por uso de cada frasco/amuleto, para que você não precise juntar por conta própria o componente Charges, os Buffs do jogador e a grade do inventário.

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

`GetFlask(slot)` / `GetCharm(slot)` retornam `std::nullopt` quando o slot está fora do intervalo ou o jogador não está no jogo; um slot equipado, mas vazio, retorna um valor com `Valid == false`. `AllFlasks()` / `AllCharms()` sempre retornam `FlaskSlotCount()` / `CharmSlotCount()` entradas (2 / 3 no POE2), incluindo as vazias, de modo que você pode indexar pela posição no cinto.

| Campo `Flask` | Significado |
|---|---|
| `ChargesCurrent`  | Cargas atualmente armazenadas |
| `PerUseBase`      | Cargas que um único uso custa (bruto) |
| `PerUseEffective` | `PerUseBase` depois dos mods "increased charges used" do próprio frasco |
| `Usable`          | `PerUseBase > 0 && ChargesCurrent >= PerUseEffective` |
| `Active`          | O buff do frasco está ativo no momento (obtido dos Buffs do jogador) |
| `IsLife` / `IsMana` | Tipo de frasco (ambos false = um futuro frasco utilitário) |
| `Name` / `BaseType` / `Path` | Nome de exibição (único → base como alternativa), tipo base, caminho de metadados |
| `EntityAddress`   | Entidade do item — passe-o para `ReadItemMods` para obter a lista de mods |
| `ModCount`        | Dica de quantos mods o item carrega |

`Charm` tem os mesmos campos, menos `PerUseEffective`, `Usable`, `IsLife` e `IsMana`.

**Lendo a lista de mods.** Os mods de frascos/amuletos não vêm embutidos — `ModCount` é apenas uma dica. Para os afixos reais, passe `EntityAddress` para o leitor de mods do inventário da subseção anterior:

```cpp
if (auto f = ctx()->Flasks.GetFlask(0); f && f->Valid) {
    PluginSDK::ItemMods mods = ctx()->Inventory.ReadItemMods(f->EntityAddress);
    for (const auto& m : mods.ExplicitMods) { /* m.AffixName, m.StatKey, m.Value0 */ }
}
```

**Limitação.** `PerUseEffective` aplica apenas os mods "increased charges used" do *próprio* frasco. O stat passivo global do jogador `flask_charges_used_positive_percentage` ainda não é incorporado, então `PerUseEffective` pode subestimar o custo quando uma passiva aumenta as cargas usadas. `ChargesCurrent`, `Active` e a lista de mods são exatos.

---

## 9. Árvore de UI

A árvore de UI do jogo é exposta como endereços `uintptr_t` de elementos. Comece a partir de uma raiz, percorra os filhos, leia os campos do elemento.

A maneira limpa de encontrar um painel conhecido é o nome de controle dele (abaixo), igual em todos os idiomas do cliente. `FindPanelByStringId` compara, em vez disso, o texto localizado, e apenas o dos filhos diretos do pai:

```cpp
uintptr_t gameUiRoot = ctx()->Ui.GetGameUiRoot();
auto shops = ctx()->Ui.FindElements(gameUiRoot, "NPCBuyWindow", PluginSDK::UiMatchKind::ControlName,
                                    /*maxDepth*/ 2, /*visibleOnly*/ true, /*maxResults*/ 1);
uintptr_t shopPanel = shops.empty() ? 0 : shops[0];
if (shopPanel) {
    // panel is on-screen
}
```

Percurso manual da árvore quando você não conhece o nome:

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

`GetStringId` e `GetText` leem o mesmo campo: o texto exibido do elemento, em UTF-8 no idioma do cliente (`Highlight Items` em um cliente em inglês, `아이템 강조하기` em um em coreano). Não é um identificador independente de idioma, então um id com o qual você compara precisa ser conhecido para cada idioma do cliente: compare o nome de controle do elemento (abaixo) ou encontre-o pela estrutura.

> `ctx()->Sekhema.GetUiStringId()` também lê esse campo, cortado em 255 bytes: o `SekhemaHelper` lê os números do HUD do trial com ele. Em um plugin novo, use `GetText()`.

### Nomes de controle e busca (`GetControlName`, `FindElements`)

Muitos elementos de UI também carregam um **nome de controle**: o nome interno do elemento na engine (`death_screen`, `respawn_button`, `NPCBuyWindow`), igual em todos os idiomas do cliente. Um botão geralmente tem nome de controle e nenhum texto; o seu rótulo filho tem o texto e nenhum nome de controle. Elementos sem nome de controle retornam `""`.

```cpp
std::string name = ctx()->Ui.GetControlName(element);   // "" when the element has none
```

`FindElements` faz uma busca em largura (os mais rasos primeiro) abaixo de uma raiz por elementos cujo nome de controle é igual ao texto (`UiMatchKind::ControlName`), cujo nome de controle começa com ele (`UiMatchKind::ControlNamePrefix`) ou cujo texto localizado é igual a ele (`UiMatchKind::StringId`):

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

O host limita cada chamada: `maxDepth` é limitado a 32, no máximo 4000 elementos são lidos e no máximo 2048 filhos são examinados por elemento. `IsVisible()` verifica apenas o flag do próprio elemento; `FindElements(..., visibleOnly = true)` verifica toda a cadeia de ancestrais. Busque a partir da menor raiz que você conhece (um painel que você já encontrou) e não busque a cada frame: uma busca na árvore inteira custa uma leitura de memória por elemento. Os nomes de controle são descobertos com o jogo rodando (um dump da UI com `GetControlName` por elemento); supor que um nome é igual ao id do elemento nos arquivos `.ui` do jogo é um bom primeiro palpite, não uma regra. `HasControlNames()` / `HasFindElements()` são false em um host anterior ao desktop 365, onde ambas as chamadas retornam resultados vazios.

---

## 10. Renderização & projeção

Três helpers de projeção, dois sistemas de coordenadas.

**Perspectiva (mundo 3D → tela)** — mesma projeção que o jogo usa para desenhar coisas no mundo. Bom para nameplates, marcadores de debug, indicadores de alvo:

```cpp
float sx, sy;
if (ctx()->Render.WorldToScreen(e.WorldX, e.WorldY, e.WorldZ, sx, sy)) {
    ImGui::GetBackgroundDrawList()->AddCircleFilled({sx, sy}, 4.f, IM_COL32(255,0,0,255));
}
```

**Isométrica (grid → minimapa)** — para overlays no estilo radar desenhados no mapa grande ou pequeno. Estes respeitam o zoom, pan e rotação do mapa visível:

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

Para matemática em lote (pular chamadas de função por entidade), pegue a transformação uma vez e faça a projeção inline:

```cpp
PluginSDK::MapTransform t = ctx()->Render.GetLargeMapTransform();
if (t.IsVisible) {
    // dx = gx - t.PlayerGridX; dy = gy - t.PlayerGridY;
    // sx = t.CenterX + (dx - dy) * t.ScaleX;
    // sy = t.CenterY + ((z - snap.Player.TerrainHeight) * worldToGrid - (dx + dy)) * t.ScaleY;
}
// And ctx()->Render.GetMiniMapTransform() for the minimap.
```

Veja `Plugins/Radar/src/Radar.cpp` para um radar funcional construído inteiramente sobre essas chamadas.

---

## 11. Terreno & grid de walkable

O grid de walkable é um bitmap de 4 bits por tile indicando quais células de terreno o jogador pode pisar. O host o atualiza a cada mudança de área; plugins recebem um handle estável que sobrevive até o plugin liberá-lo (via RAII).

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

`Width()` conta células, duas por byte, então uma linha tem `Width() / 2` bytes. `HeightGridHandle` espelha o mesmo formato mas guarda um `float` por tile (`Data()` é `const float*`, mais `ElementCount()` e `SizeBytes()`).

**Não se inscreva em `OnAreaChange` para atualizar o handle.** O evento dispara quando o worker do host detecta uma mudança de área, mas o novo grid de walkable pode ainda não ter sido parseado — você ficaria com um ponteiro obsoleto por um ou dois frames. Em vez disso, faça polling por frame em `DrawUI`:

```cpp
auto current = ctx()->Terrain.GetWalkableGrid();
if (current.Data() != m_walkable.Data()) {
    m_walkable = std::move(current);   // swap when the host re-parses
}
```

Isso é barato (uma chamada ABI + uma comparação de ponteiros). Veja `Plugins/Radar/src/Radar.cpp` para a versão de produção.

Outros acessores de terreno:

```cpp
bool  ok        = ctx()->Terrain.IsWalkable(gx, gy);
float worldZ    = ctx()->Terrain.GetTerrainHeight(gx, gy);
float worldToG  = ctx()->Terrain.GetWorldToGridConvertor();

ctx()->Terrain.EnumerateTgtLocations([](const PluginSDK::TgtLocation& loc) {
    // loc.Path, loc.TileX, loc.TileY, loc.X, loc.Y
    return true;  // continue
});
```

### Salas geradas (`GetAreaRooms`)

Uma área é montada a partir de salas (arquivos `.arm`). `GetAreaRooms()` lista as salas nomeadas da área atual: a mesma lista com a qual o radar interno do host compara seus alvos de sala (`RoomPattern` em `Resources/radar/room_targets.json`), com os limites e o centro de cada sala.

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

- As células do grid são as unidades de `IsWalkable`, do grid de walkable e das posições de entidades no grid.
- `GridX` / `GridY` é o ponto de onde partem os alvos de sala do radar. Antes de desenhar um caminho, o radar ajusta esse ponto para uma célula walkable; o próprio centro pode não ser walkable, então ajuste-o da mesma forma antes de traçar um caminho até ele.
- `IsWalkable(gx, gy)` lê corretamente o grid de walkable compactado em hosts que têm `GetAreaRooms` (`Supported == true`). Hosts mais antigos leem o byte errado ali; se você precisar suportá-los, decodifique `GetWalkableGrid()` como mostrado acima.
- `Matches(pattern)` aplica a regra `RoomPattern` do radar: o nome inteiro precisa corresponder, maiúsculas/minúsculas ASCII são ignoradas, `*` corresponde a qualquer sequência de caracteres e não há nenhum outro curinga. `"*Ritual*"` corresponde a `.../Rooms/Ritual_02.arm`; `"Ritual_02.arm"` não. Um padrão vazio não corresponde a nada.
- `Ready == false` fora do jogo, durante o carregamento e enquanto o host ainda lê uma nova área: as salas desta área ainda não são conhecidas. Não reutilize a lista da área anterior; peça de novo em um frame posterior. Uma lista pronta pode ser vazia. `Supported == false` em um host antigo.
- Salas sem caminho de recurso não são listadas. Nem toda mecânica de liga é uma sala própria em todos os mapas.

`GetAreaRooms()` copia todas as salas (cerca de 2 µs para uma área típica de 40 salas, cerca de 10 µs para 200). Para copiar apenas quando a lista mudar, guarde o último resultado e compare o seu `Revision` com `GetAreaRoomsRevision()`. Uma revisão diferente de zero identifica uma única lista publicada e nunca volta a ser usada para outra lista enquanto o programa está em execução; a revisão é 0 sempre que a lista não está pronta.

```cpp
// PluginSDK::AreaRooms m_rooms;  (a plugin member)
if (!m_rooms.Supported || ctx()->Terrain.GetAreaRoomsRevision() != m_rooms.Revision)
    m_rooms = ctx()->Terrain.GetAreaRooms();   // Ready, Revision, Rooms
```

---

## 12. Eventos

Inscreva-se em eventos emitidos pelo host. Cada `Subscribe` retorna um `Token` que você pode mais tarde passar para `Unsubscribe`. Enquanto o seu plugin está desligado, o host não chama nenhum dos callbacks dele, mas mantém as inscrições: assim que o seu próximo `OnEnable` retornar, os eventos delas voltam a chegar. Por isso, cancele em `OnDisable` as inscrições que você faz em `OnEnable`. Para um tipo de evento cuja inscrição você nunca cancela (os dois eventos de conexão abaixo), o host encerra a inscrição anterior quando o seu próximo `OnEnable` se inscreve nesse tipo de novo, então nenhum callback é duplicado. Descarregar o plugin encerra tudo o que ainda estiver pendente.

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

Os quatro tipos de eventos são `AreaChange`, `Frame`, `GameAttached`, `GameDetached`. Há também um `Subscribe(EventKind, callback)` genérico se você preferir construir uma tabela de dispatch.

O `const_cast` é necessário porque `Events` muta seu mapa interno de tokens. A classe base retorna `const Context*` para desencorajar mutar outros serviços acidentalmente.

### Agrupando assinaturas

Se seu plugin é dono de várias assinaturas, o padrão do `ExamplePlugin` é uma maneira limpa de manter enable/disable simétricos — agrupe tokens e contadores em um único struct de estado e roteie tudo através de um par único `SubscribeAll/UnsubscribeAll`:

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

Veja `Plugins/ExamplePlugin/examples/ExampleEvents.h` para o padrão completo.

---

## 13. OverlayService — captura de entrada, entidades Useless e varredura ampliada de entidades

`ctx()->Overlay` expõe três requests por plugin que alteram o comportamento global do host. O host armazena o estado por plugin indexado pelo seu ponteiro `this` e o combina via OR com os próprios flags internos do host (visibilidade do menu principal, bloqueio do AutoCraft, o seletor interno de Adicionar-Entidade-do-Mapa, o request de cada outro plugin). Limpos automaticamente quando o plugin é desativado/descarregado — um plugin travado ou com bugs não pode fixar permanentemente o overlay num estado estranho.

### SetIncludeSleepingEntities

Por padrão, `EntitiesService.Enumerate` e `Snapshot.Entities` ocultam entidades com `EntityState::Useless` (o filtro "adormecido" do host que descarta monstros / NPCs / baús dormentes distantes). Isso mantém o custo do snapshot por frame sob controle — uma área típica tem centenas de entidades Useless que o plugin não precisa.

Para UIs de seleção de entidades no mapa e visualizadores de debug que precisam do pool completo de entidades da área (para que o usuário possa clicar em uma entidade que ainda não está ativa), desative o filtro:

```cpp
ctx()->Overlay.SetIncludeSleepingEntities(true);
// Agora ctx()->Entities.Enumerate vê entidades Useless também (monstros
// mortos, baús abertos, ...). Isso NÃO faz o host ler entidades distantes:
// para isso existe SetEntityScanFlags(EntityScan::IncludeSleeping) abaixo.
```

Apesar do nome, esse request só readmite entidades no estado `EntityState::Useless`; ele não amplia o que o host lê. **Custo:** aproximadamente +5–15% de CPU de snapshot por frame enquanto ativado. Deixe DESATIVADO a menos que precise.

### SetEntityScanFlags

Por padrão, a lista de entidades do host contém as entidades do mapa de entidades acordadas do jogo (awake map; aproximadamente a bolha de rede ao redor do jogador), sem ids de decoração (`>= 0x40000000`). `SetEntityScanFlags` amplia o que o host lê, para todos os plugins, enquanto qualquer plugin solicitar (desktop 365+; em hosts mais antigos `HasEntityScanFlags()` é false e a chamada não tem efeito):

```cpp
using PluginSDK::EntityScan;
ctx()->Overlay.SetEntityScanFlags(EntityScan::IncludeSleeping);  // + sleeping map, decoration ids
ctx()->Overlay.SetEntityScanFlags(EntityScan::StashObjects);     // keep the stash-object list (§6); implies IncludeSleeping
ctx()->Overlay.SetEntityScanFlags(0);                            // drop the request
```

- `IncludeSleeping`: a lista de entidades também traz o mapa de entidades adormecidas do jogo (`Entity::IsSleeping == true`) e os ids de decoração do mapa de entidades acordadas. Entidades Useless ainda precisam de `SetIncludeSleepingEntities(true)`.
- `StashObjects`: `GameService::EnumerateStashObjects` responde (caso contrário, retorna `std::nullopt`).
- Bits desconhecidos são ignorados. Cada chamada substitui os flags anteriores deste plugin.

**Custo:** ler o mapa de entidades adormecidas é a parte mais cara do percurso de entidades do host em áreas densas, e o snapshot de cada plugin cresce junto. Mantenha os flags apenas enquanto precisar deles (por exemplo, `StashObjects` em cidades e hideouts) e remova-os com `SetEntityScanFlags(0)`.

### SetWantsOverlayInput

A janela do overlay é normalmente **click-through** (`WS_EX_TRANSPARENT`): cada clique do mouse passa diretamente para o jogo abaixo. Este é o padrão correto para overlays somente leitura (radar, barras de vida, leituras de DPS) — o jogador continua jogando sem perceber o overlay.

No momento em que seu plugin quiser que o usuário **clique em algo dentro do overlay** — confirmar um popup, selecionar uma entidade no mapa, arrastar um marcador — esse padrão falha. `SetWantsOverlayInput(true)` solicita ao host que comece a consumir cliques do mouse onde suas janelas ImGui os cobrem:

```cpp
ctx()->Overlay.SetWantsOverlayInput(true);
// ...
// Quando terminar (usuário selecionou, fechou popup, pressionou Escape):
ctx()->Overlay.SetWantsOverlayInput(false);
```

A lógica por frame do host reivindica cliques SOMENTE onde o cursor está sobre uma janela ImGui visível — em qualquer outro lugar, o click-through é preservado para que o jogador ainda possa se mover/atacar/saquear ao redor do seu popup.

**Escopo (importante):**

- **Botões do mouse (LMB/RMB):** SIM — controlado por este flag.
- **Posição do mouse / hover:** SEMPRE funciona independentemente. Tooltips de hover não precisam deste flag.
- **Teclado:** SEMPRE chega ao plugin via WindowProc do host, independente deste flag. `ImGui::IsKeyPressed(ImGuiKey_Escape)` funciona de qualquer forma.

### Ressalva do background-draw-list — LEIA ISTO para plugins de seleção no mapa

Se você desenha marcadores clicáveis via `ImGui::GetBackgroundDrawList()` (típico para overlays de radar / mapa grande), o background draw list não tem uma janela ImGui por trás. O hit-test do host percorre `ctx->Windows`, não encontra nada sob o cursor e reativa o click-through — seus marcadores são visíveis mas não clicáveis.

A solução: abra uma janela ImGui real cobrindo a área do seletor e coloque um `ImGui::InvisibleButton` dentro dela. A janela é o que o host verifica no hit-test; o InvisibleButton fornece `ImGui::IsItemClicked()` para detecção de cliques. Esboço:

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

// Desenhe marcadores via ImGui::GetForegroundDrawList() (ou GetWindowDrawList()):
ImDrawList* dl = ImGui::GetForegroundDrawList();
ctx()->Terrain.EnumerateTgtLocations([&](const auto& tgt) {
    float sx, sy;
    if (ctx()->Render.GridToLargeMap(tgt.X, tgt.Y, 0.f, sx, sy)) {
        ImVec2 mp = ImGui::GetMousePos();
        bool hovered = std::hypot(mp.x - sx, mp.y - sy) < 12.f;
        dl->AddCircleFilled({sx, sy}, 8.f, hovered ? 0xFF00FFFF : 0xFFFFFF00);
        if (clickedThisFrame && hovered) {
            // usuário selecionou este POI
        }
    }
    return true;
});
ImGui::End();
```

Janelas menores cobrindo apenas a região do seletor funcionam da mesma forma — o host não se importa com o tamanho, apenas que alguma janela esteja sob o cursor.

### Exemplo prático — Adicionar POI do Mapa

```cpp
class RadarPlugin : public PluginSDK::Plugin {
    bool m_pickerMode = false;

    void DrawUI() override {
        if (!ctx()->Game.IsInGame()) return;
        ImGui::SetCurrentContext((ImGuiContext*)ctx()->ImGuiContext);

        // Alternância por hotkey. O teclado chega ao plugin independente do
        // estado de captura, então isso funciona mesmo quando o overlay é click-through.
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
        // ... UI do seletor (veja a ressalva do background-draw-list acima para o
        //     padrão ImGui::Begin + InvisibleButton).
    }

    void OnDisable() override {
        // Precaução adicional. O host também limpa os flags na desativação, mas
        // a limpeza explícita mantém o estado consistente se algum frame síncrono
        // ocorrer entre OnDisable e o bookkeeping do PluginManager.
        ctx()->Overlay.SetIncludeSleepingEntities(false);
        ctx()->Overlay.SetWantsOverlayInput     (false);
    }
};
```

### Janelas de informações: `PluginSDK::InfoWindow` (`PluginInfoWindow.h`)

Desenhe uma janela que mostra informações (um contador, uma lista, um temporizador) por meio de `PluginSDK::InfoWindow` em vez de `ImGui::Begin` (desktop 366+). O host então dá a ela o mesmo botão de engrenagem das janelas dele: **Travar janela**, **Modo overlay do jogo** (desativado: a janela sai do jogo e pode ser colocada em qualquer lugar das telas do usuário), **Redefinir posição** e **Fechar**. O host lembra a posição e o tamanho da janela separadamente dentro e fora do jogo, além de se ela está recolhida, em um arquivo próprio, com chave formada pelo id do seu plugin e pelo id da janela, então o seu plugin não guarda posição nenhuma para ela. Os plugins que a usam precisam do desktop 366 (`min_host_version` 366 em `tools/plugin_publish/plugins.json`).

```cpp
#include "../../POEFixer/plugin_sdk/PluginInfoWindow.h"

void DrawUI() override {
    ImGui::SetCurrentContext(static_cast<ImGuiContext*>(ctx()->ImGuiContext));
    if (!m_showList) return;
    PluginSDK::InfoWindowOptions o;
    o.id = "list";                            // estável: 1-48 caracteres de [A-Za-z0-9_.-]
    o.title = "Skill DPS";                    // nullptr para uma janela com ImGuiWindowFlags_NoTitleBar
    o.flags = ImGuiWindowFlags_AlwaysAutoResize;
    o.defaultPos = ImVec2(40, 200);
    o.legacyPos = ImVec2(m_oldX, m_oldY);     // uma posição que você salvou antes: alimenta o armazenamento do host uma única vez
    ImGui::SetNextWindowBgAlpha(0.8f);        // o estilo de nível de janela vem antes da janela...
    {
        PluginSDK::InfoWindow window(ctx()->Overlay, o, &m_showList);   // Fechar zera m_showList
        if (window) ImGui::Text("...");
    }                                         // ...a janela termina aqui: desempilhe os estilos depois deste ponto
    if (!m_showList) SaveSettings();
}
```

Regras:

- Chame-a apenas de `DrawUI`. Ela não desenha nada quando a janela está fechada, recolhida ou não é exibida neste frame.
- Nunca chame `SetNextWindowPos` nem `SetNextWindowCollapsed` para ela, e `SetNextWindowSize` apenas para uma janela `AlwaysAutoResize` / `NoResize`: o host cuida do resto.
- Empilhe o estilo de nível de janela (`PushStyleVar`, `PushStyleColor`, `SetNextWindowBgAlpha`, `SetNextWindowSizeConstraints`) antes da janela e desempilhe-o depois que ela terminar, nunca entre as duas. Fora do jogo, a janela é desenhada em outro contexto do ImGui: enquanto a janela está aberta, o host associa o seu plugin a ele (`ctx()->ImGuiContext` acompanha) e o associa de volta ao original no fim.
- Dentro da janela, desenhe apenas na própria janela (sem `GetForegroundDrawList()`) e compare `ImGui::GetIO().MousePos` com posições da tela do jogo apenas enquanto `window.Detached()` for false.
- Mantenha as suas flags de clique-através no jogo (`NoInputs`, ou `NoMove` enquanto as suas configurações estão fechadas): o host só as remove enquanto a janela está fora do jogo.
- Em um host anterior à 366, o mesmo código desenha uma janela ImGui comum em `legacyPos` / `defaultPos`, sem a engrenagem.

### Ciclo de vida e agregação

- Todos os requests são **idempotentes** — chamar `Set(true)` duas vezes seguidas é uma no-op na segunda vez, o contador não é incrementado duas vezes.
- Todos são **combinados via OR** com o próprio estado do host e o request de cada outro plugin. Múltiplos plugins em modo de seleção simultâneo coexistem sem problemas.
- O host **limpa automaticamente** todos os flags de um plugin quando ele é desativado (via aba Plugins, desativação por crash ou encerramento). Um crash no meio de um frame não vai fixar permanentemente o overlay em modo de captura — mas plugins bem-comportados ainda emparelham suas chamadas de ativação/desativação para que outros plugins e o jogo permaneçam responsivos entre elas.
- **Latência:** uma chamada Set atualiza o flag de forma síncrona, mas a mudança de comportamento efetiva se manifesta no próximo frame do host (entrada do overlay) ou no próximo tick do worker do GameClient (filtros de entidades, varredura de entidades, lista de objetos de stash). Subframe, imperceptível.
- Todos os métodos são **seguros para chamar de qualquer thread**.

### Saída do controle (`ctx()->Gamepad`)

Um plugin pode pressionar botões no próprio controle do jogo (desktop 366+), como fazem o AutoPot e o Hotkeys do host. O host soma o pressionamento ao que o jogador pressiona no controle que o jogo selecionou (XInput ou entrada nativa compatível). Ele não instala nenhum controle virtual nem driver, e um pressionamento só chega ao jogo enquanto o jogo está no modo de controle e a própria janela do jogo está em primeiro plano.

```cpp
void OnEnable(bool) override {
    if (ctx()->Gamepad.IsSupported()) ctx()->Gamepad.RequestOutput(true);   // enquanto o recurso estiver ativado
}

// Na sua própria thread de trabalho, nunca em DrawUI: Pulse pode bloquear por algumas centenas de milissegundos.
void Press() {
    if (ctx()->Game.IsHostAutomationActive()) return;
    if (!ctx()->Gamepad.GetState().Ready()) return;   // p. ex. KeyboardMode, ou NotInFront: outra janela tem o foco
    switch (ctx()->Gamepad.Pulse(PluginSDK::GamepadButton::X, 120)) {
    case PluginSDK::GamepadPulseResult::Admitted: break;   // a caminho do jogo
    case PluginSDK::GamepadPulseResult::Refused:  break;   // agora não, nada foi pressionado: tente de novo mais tarde
    default: break;                                        // NotRequested, HostAutomation, NotEnabled, ...
    }
}

void OnDisable() override {
    ctx()->Gamepad.Cancel();                 // solta o que ainda estiver pressionado
    ctx()->Gamepad.RequestOutput(false);
}
```

Regras:

- **Peça primeiro.** Chame `RequestOutput(true)` enquanto o recurso que pressiona estiver ativado, e não em torno de cada pressionamento: o host se conecta ao controle do jogo apenas enquanto algo pede isso (o seu plugin, o AutoPot ou o Hotkeys) e se desconecta quando o último para de pedir. Sem uma solicitação, `Pulse` responde `NotRequested`. `RequestOutput(false)` retira a solicitação e solta os botões que o seu plugin ainda mantém. O host descarta a sua solicitação quando o plugin é desativado, descarregado ou sofre um crash. A primeira solicitação dá ao seu plugin um dos 16 slots de saída, que continua sendo seu até o plugin ser desativado ou descarregado, também depois de uma retirada; quando nenhum slot está livre, `RequestOutput(true)` retorna `false` (tente novamente mais tarde).
- **Um pressionamento termina sozinho.** `Pulse(button, holdMs, holdLeftTrigger)` mantém o botão pressionado por `holdMs` (100–9950 ms) e depois o solta. `holdLeftTrigger` mantém LT pressionado pelo mesmo tempo (combinações LT + botão). `Cancel()` solta todos os botões que os pressionamentos do seu plugin ainda mantêm, e nunca os pressionamentos de outro plugin ou do host.
- **Intervalo de repetição.** O mesmo botão pode ser pressionado de novo a partir do tempo de pressionamento dele mais cerca de 100 ms depois de ter sido admitido, então um botão se repete no máximo a cada 200 ms. Um pressionamento anterior a isso responde `Refused` enquanto `GetState().Status` for `Ready`. Esses intervalos são próprios do seu plugin.
- **Botões mantidos se combinam.** Um botão que o seu plugin mantém pressionado se combina com o mesmo botão pressionado pelo jogador, pelo AutoPot, pelo Hotkeys ou por outro plugin: enquanto ele está pressionado, os pressionamentos desse botão feitos por eles não geram nenhum pressionamento novo no jogo. Mantenha um botão pressionado apenas pelo tempo que o jogo precisar.
- **`Refused` pode ser repetido com segurança**: nada foi pressionado. `Admitted` significa que o pressionamento foi entregue ao jogo, não que o jogo já o leu.
- **Não durante a automação do host.** Enquanto a automação do host controla a entrada do jogo (`ctx()->Game.IsHostAutomationActive()`), `Pulse` responde `HostAutomation`, e um pressionamento que o seu plugin ainda mantenha quando a automação começa é solto.
- **Threads.** Todas as chamadas são seguras de qualquer thread. Chame `Pulse` e `Cancel` da sua própria thread de trabalho, nunca de `DrawUI`.
- **O modo de entrada do jogo.** `GetState().ControllerUi` é `1` enquanto o jogo mostra a interface de controle, `0` com a interface de mouse e teclado e `-1` fora do jogo. No modo mouse e teclado o status é `KeyboardMode` e os pressionamentos são recusados: nesse caso, envie as suas próprias teclas e cliques.
- **Valores de status**: `Idle` (nada pede saída), `WaitingForGame`, `NoController` (o jogo não tem nenhum controle selecionado), `KeyboardMode`, `Ready` (um pressionamento pode chegar ao jogo agora), `NotInFront` (outra janela tem o foco, incluindo a própria janela de menu do POEFixer: os pressionamentos são recusados), `UnsupportedBuild`, `Busy` (temporariamente ocupado, termina sozinho: o host ainda está verificando o jogo ou concluindo uma mudança da saída do controle, ou outro POEFixer detém a saída do controle do jogo), `Error` (se recupera sozinho), `UnsupportedController` (apenas um host anterior à 374: o controle selecionado não era XInput), `ForeignHook` (outra ferramenta modifica a entrada do controle), `IncompatibleBridge` (reinicie o jogo), `Unsupported` (um host anterior à 366). `GetState().Port` é o índice de usuário XInput que o jogo lê enquanto o status é `Ready` ou `NotInFront`; caso contrário, `-1`. `ctx()->Game.IsForeground()` também conta as próprias janelas do POEFixer como o jogo; para pressionamentos do controle, oriente-se por `GetState().Ready()`.

Um controle nativo não tem índice XInput: `GetState().Port` permanece em `-1` mesmo quando a saída está pronta. Verifique `GetState().Ready()` ou `Status`, não `Port`, para saber se está pronta. O suporte nativo depende da versão do host e do jogo.
- **Botões**: `A`, `B`, `X`, `Y`, `Start`, `Back`, `DPadUp`, `DPadDown`, `DPadLeft`, `DPadRight`, `LB`, `RB`, `LS`, `RS` (cliques dos analógicos), `LT`, `RT` (gatilhos, totalmente pressionados). O botão Guide não pode ser enviado e os analógicos nunca são movidos.
- Em um host anterior à 366, `IsSupported()` é false, `RequestOutput` retorna false, `Pulse` responde `Unsupported` e `GetState().Status` é `Unsupported`. Um plugin que pressiona botões precisa de `min_host_version` 366 (`tools/plugin_publish/plugins.json`).

---

## 14. Prices — precificação de itens carregada pelo host

O host carrega os preços de mercado em uma thread em segundo plano e os expõe a todos os plugins via `ctx()->Prices`. Os plugins **não** buscam preços por conta própria — há um único banco de dados de preços compartilhado por trás do radar interno, dos overlays do host e de todos os plugins.

- A **fonte de preços** (poe.ninja por padrão, ou poe2scout) e a **liga** são escolhidas pelo usuário em **Configuração → Configurações → Preços**. Os plugins sempre leem essa seleção; eles não fazem uma própria.
- Os preços são **atualizados enquanto o programa está em execução**: cerca de uma vez por hora, após um carregamento com falha e imediatamente quando o usuário escolhe outra fonte ou liga. Descarte todos os preços guardados quando `ctx()->Prices.GetRevision()` mudar; nunca os mantenha durante toda a sessão.
- Cada preço é **denominado em Caos**. `GetRates()` fornece a conversão de Divine / Exalted se você quiser exibir nessas unidades.

### Consultando um preço

```cpp
PluginSDK::PriceResult p = ctx()->Prices.LookupPrice("Divine Orb");
if (p.found) {
    ctx()->Log.Info(("Divine Orb = " + std::to_string(p.chaos) + "c").c_str());
    // p.category — qual categoria correspondeu (currency, fragments, runes,
    // …, ou uma categoria de item único). Útil para distinguir moeda vs. único.
}
```

`LookupPrice` recebe o **nome de exibição** de um item (nome de moeda, nome único ou tipo base) e faz correspondência fuzzy no lado do host em todas as categorias carregadas. Uma falha retorna `found == false` com todos os preços em zero.

| Campo `PriceResult` | Tipo | Significado |
|---|---|---|
| `found`    | `bool`        | Um preço foi encontrado |
| `chaos`    | `float`       | Preço em Chaos Orbs (a unidade canônica) |
| `divine`   | `float`       | Mesmo preço expresso em Divine Orbs |
| `exalt`    | `float`       | Mesmo preço expresso em Exalted Orbs |
| `category` | `std::string` | Categoria que correspondeu (currency / fragments / runes / … / uma categoria de único) |

### Consultando um item (`LookupPriceByItem`)

`LookupPrice` faz correspondência por nome, então a resposta depende do nome que você passa: nomes em inglês sempre funcionam, mas os nomes de tipos base que você lê do jogo vêm no idioma do jogo (§8). `LookupPriceByItem` (desktop 371+) precifica o próprio item, pela identidade dele (raridade, nome único, caminho do item base), então dá o mesmo preço em qualquer idioma do jogo. Um item único não identificado é precificado pela arte dele.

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

- `item` é o endereço de uma entidade de item: o `Address` de um item do inventário, ou o `Address` de uma entidade WorldItem no chão (o host lê o item dentro dela).
- `englishName` (opcional) recebe o nome em inglês pelo qual o preço foi consultado, também quando o item não tem preço. Use-o para corresponder às suas próprias listas de itens em inglês, ou como chave de cache que não muda com o idioma do jogo.
- Cada chamada lê o item novamente da memória do jogo, na sua thread: chame-a uma vez por item e guarde em cache o nome em inglês por id de entidade em vez de chamá-la a cada frame.
- `found == false` com um nome em inglês: o item é conhecido, mas não tem preço. `found == false` com `""`: o item não pôde ser lido (por exemplo, não está mais lá).
- Em um host anterior ao 371, `CanLookupByItem()` é `false` e `LookupPriceByItem` responde `found == false` e `""`: consulte o preço pelo nome nesse caso.

### Taxas de conversão e status de carregamento

```cpp
PluginSDK::PriceRates  r = ctx()->Prices.GetRates();   // divineInChaos, exaltedInChaos
PluginSDK::PriceStatus s = ctx()->Prices.GetStatus();
if (!s.loaded) {
    // Ainda não está pronto (ainda carregando, ou todas as categorias falharam).
    // s.catsOk / s.catsPending / s.catsFailed mostram até onde o carregador chegou.
}
```

`GetStatus().loaded` é o gate a verificar antes de exibir preços — muda para verdadeiro somente quando as taxas de conversão mais pelo menos a primeira categoria chegarem. Até lá, renderize um estado "carregando preços…" em vez de zeros.

---

## 15. Dispositivos Runeshape

`ctx()->Runeshape` expõe os dispositivos **Expedition2Encounter** ("Runeshape") que o host resolveu na área atual, juntamente com a recompensa que cada receita concederia. O host faz a travessia da cadeia de dispositivos e a correspondência offline de receitas; seu plugin apenas lê o resultado. É isso que alimenta a tag de recompensa do radar interno e a janela Runeshape do NinjaPricer — um plugin de terceiros pode renderizar os mesmos dados.

```cpp
for (const PluginSDK::Runeshape& rs : ctx()->Runeshape.Runeshapes()) {
    // rs.color dá a cada dispositivo uma cor distinta (use para agrupar/colorir).
    // rs.bestIndex é o índice da recompensa de maior preço (ou -1).
    for (const PluginSDK::RuneshapeReward& rw : ctx()->Runeshape.Rewards(rs.entityId)) {
        if (rw.priced)
            ctx()->Log.Info((rw.name + " x" + std::to_string(rw.count) +
                             " = " + std::to_string(rw.totalChaos) + "c").c_str());
        if (rw.propagatingCount > 0)   // 0.5.4: runa(s) que se propagam para o próximo remnant
            ctx()->Log.Info(("  propagates: " + rw.propagatingRunes).c_str());
    }
}
```

| Campo `Runeshape` | Tipo | Significado |
|---|---|---|
| `entityId`    | `uint64_t`    | Id de entidade do dispositivo — passe para `Rewards()` |
| `color`       | `uint32_t`    | RGBA comprimido, estável por dispositivo (para agrupamento / coloração) |
| `isUnique`    | `bool`        | O dispositivo oferece uma receita de item único |
| `holeCount`   | `int`         | Número de orifícios de runa no âncora |
| `anchorName`  | `std::string` | Nome da runa âncora |
| `rewardCount` | `int`         | Número de slots de recompensa |
| `bestIndex`   | `int`         | Índice da recompensa de maior `totalChaos`, ou `-1` |
| `propagatingSlots` | `std::vector<int>` | Índice(s) do(s) slot(s) de orifício de runa cuja runa **se propaga** para o próximo remnant (carryover 0.5.4); normalmente 1, às vezes 2 |

| Campo `RuneshapeReward` | Tipo | Significado |
|---|---|---|
| `name`       | `std::string` | Nome do item de recompensa |
| `count`      | `int`         | Quantidade concedida |
| `unitChaos`  | `float`       | Preço de Caos por unidade (do serviço Prices) |
| `totalChaos` | `float`       | `unitChaos × count` |
| `priced`     | `bool`        | Um preço foi encontrado para esta recompensa |
| `propagatingRunes`   | `std::string` | Runa(s) no(s) slot(s) propagantes desta receita — o que se propaga se você completar esta receita; ex.: `"Power"` ou `"Cold, Time"`; vazio se a receita não cobrir o slot |
| `propagatingCount`   | `int`         | Número de runas propagantes para esta recompensa |
| `propagatingHasRare` | `bool`        | Alguma runa propagante é rara ("roxa"/valiosa) |

Os preços das recompensas vêm do mesmo banco de dados `ctx()->Prices`, portanto uma recompensa sem preço (`priced == false`) geralmente significa apenas que os preços ainda não foram carregados, ou que a fonte de preços não lista o item.

**Propagação de runas (0.5.4).** Cada remnant escolhe aleatoriamente um *slot* de runa cuja runa **se propaga** para o próximo remnant (no jogo: o destaque com coroa dourada na lista Runeshape Recipes). `Runeshape::propagatingSlots` é a lista bruta de slots; como é uma *posição* de slot, a runa que se propaga difere por receita, portanto `RuneshapeReward::propagatingRunes` a resolve por recompensa. É isso que alimenta o ponto-slot amarelo do NinjaPricer e o marcador por recompensa.

---

## 16. Dados do painel do atlas

`ctx()->Atlas` expõe o painel ao vivo do **atlas de endgame** — os nós de mapa, sua adjacência por âncora, a seleção Rite atual e os pesos de elegibilidade brutos — lidos no lado do host através dos offsets de atlas da GameLibrary. É isso que alimenta o overlay de atlas interno e o plugin de referência **ForetoldRewards**. Tudo parte de `GetPanel()`: `0` significa que a UI do atlas não está construída (fora do jogo / painel fechado).

```cpp
if (!ctx()->Atlas.GetPanel()) return;                     // atlas UI absent
for (const PluginSDK::AtlasNode& n : ctx()->Atlas.Nodes()) {
    // n.gridX / n.gridY are stable per map; n.marker / n.mapState carry UI state.
    std::string name = ctx()->Atlas.GetNodeName(n.uiAddress);  // resolve lazily
}
uint32_t seed = ctx()->Atlas.GetLineSeed();               // 0 = no Rite line
```

| Método | Retorna | Propósito |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Endereço do painel do atlas; `0` = painel ausente |
| `Nodes(detail)` | `std::vector<AtlasNode>` | Todos os nós do atlas (`gridX/Y`, `uiAddress`, `marker`, `flags`, `biome`, `mapState`); o `detail` padrão pula nomes — resolva via `GetNodeName()` |
| `Connections()` | `std::vector<AtlasConnection>` | Adjacência por âncora (`x/y` + até 5 `neighbors`); depende do viewport |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `which=0` mapas revelados da linha Rite, `which=1` âncoras escolhidas (na ordem de escolha) |
| `GetLineSeed()` | `uint32_t` | Seed de seleção de recompensas do Rite; `0` = sem linha Rite / painel ausente |
| `Weights()` | `std::vector<AtlasWeight>` | Linhas brutas de pesos de elegibilidade (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | Nome de exibição para o `uiAddress` de um nó (`""` quando não resolvido) |

O `AtlasServiceAbi` passado por valor está congelado (outro membro do HostAbi foi acrescentado depois dele), então qualquer leitura futura do atlas deve chegar como uma nova função tail do HostAbi — nunca como um novo membro do `AtlasServiceAbi`.

---

## 17. Dados do trial de Sekhema

`ctx()->Sekhema` expõe os dados do mapa de andar do **Trial of the Sekhemas** — o grafo estático de salas, as escolhas da run atual e as linhas de FK de conteúdo de cada sala — além das leituras de flags de StateMachine de que as salas do trial precisam. As chamadas de grafo recebem explicitamente o endereço UI do painel do trial: comece por `GetPanel()` (o host encontra o painel sozinho, onde quer que o jogo o coloque entre suas janelas) ou rode seu próprio BFS da árvore de UI pré-filtrado com o barato `ProbeFloor()`. É isso que alimenta o plugin de referência **SekhemaHelper**.

```cpp
uintptr_t panel = ctx()->Sekhema.GetPanel();
if (!panel) return;                                       // not on a trial floor
PluginSDK::SekhemaFloor floor = ctx()->Sekhema.GetFloor(panel);
for (const PluginSDK::SekhemaRoom& r : ctx()->Sekhema.Rooms(panel)) {
    bool chosen = r.layer < (int)floor.choices.size() && floor.choices[r.layer] == r.index;
    // r.connections lists the room indices in the NEXT layer
}
```

| Método | Retorna | Propósito |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Painel do trial resolvido pelo host; `0` = ausente / modo controle / fora do jogo |
| `ProbeFloor(uiAddress)` | `int` | Número de camadas do FloorData em `uiAddress`, `0` = não é um andar de trial (pré-filtro BFS barato) |
| `GetFloor(panel)` | `SekhemaFloor` | Cabeçalho do andar: `layerCount`, `roomCounts`, `choices` (índice escolhido por camada, `0xFF`=nenhum), `counter` |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | Grafo estático de salas na ordem `(layer, index)`; cada uma tem `connections` para a camada seguinte |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | Linhas de FK de conteúdo por sala, resolvidas para `rowId` / `rowName` (despache por `tablePath`) |
| `GetRoomUsedFlag(sm)` | `int` | Flag de StateMachine usada/fechada: `1`=usada, `0`=ativa, `-1`=ilegível |
| `GetStateMachineValue(sm, i, out)` | `bool` | Um valor de shared-state (8 B por entrada `define_shared_state`, na ordem de definição) |
| `GetUiStringId(uiAddress)` | `std::string` | O texto exibido do elemento, o mesmo campo que `Ui.GetText`, cortado em 255 bytes; os números do HUD do trial são textos desse tipo |

---

## 18. Persistência de configurações

Convenção: `<plugin directory>/config/settings.json`. `Directory()` retorna o caminho absoluto em UTF-8 da pasta do seu plugin; para operações com arquivos, use `DirectoryPath()` (um `std::filesystem::path` seguro para UTF-8 — ver §3).

Para configurações triviais, um writer JSON feito à mão funciona bem e mantém a DLL autocontida. Veja `Plugins/Radar/src/RadarSettings.h` para um exemplo funcional. O esqueleto:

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

// No seu plugin — passe DirectoryPath() (fs::path seguro para UTF-8), NÃO Directory():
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

Para dados estruturados (objetos aninhados, arrays), inclua uma biblioteca JSON real na pasta do seu plugin. O host não impõe uma escolha.

`SaveSettings` é chamado periodicamente (~60s) e ao desativar; você não precisa chamá-lo você mesmo.

---

## 19. Logging

```cpp
ctx()->Log.Debug("verbose detail");
ctx()->Log.Info ("normal status");
ctx()->Log.Warn ("something unexpected");
ctx()->Log.Error("operation failed");
ctx()->Log.Log  ("custom-level", "message");
```

Todos os quatro níveis são roteados para o logger central do host. As mensagens aparecem na aba Logs do host e no arquivo de log em disco. Formate você mesmo antes de chamar; o host não aceita varargs no estilo printf.

Internamente, os métodos de conveniência emitem as strings `"Debug"`, `"Info"`, `"Warning"` e `"Error"` (`Warn` mapeia para `"Warning"`). A ponte do host faz uma correspondência case-insensitive, então um plugin chamando `Log("warn", "msg")` ainda roteia corretamente — mas os métodos de conveniência são mais claros.

---

## 20. Memória (usuário avançado)

Primitivas diretas de memória. **Prefira os serviços de alto nível** sempre que possível — eles entendem offsets, lidam com mudanças de ABI e são SEH-safe. Leituras diretas de memória são apropriadas apenas quando não existe nenhuma chamada de alto nível para o que você precisa.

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

Se você se encontra recorrendo a estes com frequência, pergunte-se se os dados que você precisa pertencem aos serviços de alto nível.

---

## 21. Bridge / segurança SEH

Cada chamada cross-DLL entre o host e um plugin roda dentro de um bloco `__try / __except` no lado do host. Um plugin mal comportado que dereferencia um ponteiro obsoleto, divide por zero, ou de outra forma falha dentro de uma chamada do SDK recebe um erro logado — o processo do host **não** crasha, o jogo continua rodando, e o usuário pode continuar usando outros plugins.

Isso não significa que plugins podem ser desleixados. SEH captura o sintoma, não a causa. Se seu plugin lança falhas a cada frame, o usuário vê uma enxurrada de logs de erro e seus dados ficam efetivamente indisponíveis. Trate retornos nulos das chamadas do SDK, verifique flags `Valid` em dados de componentes, e não dereferencie endereços `uintptr_t` diretamente — passe-os através das chamadas `ComponentsService` / `Ui` / `Memory` que já envelopam RPM apropriadamente.

O host pode lidar com um plugin bugado. Ele não pode lidar com uma DLL de plugin travada — um `DrawSettings` que leva 100ms bloqueia toda a thread de UI. Mantenha o trabalho por frame barato.

---

## 22. Armadilhas comuns

Uma lista curta de coisas que autores de plugins encontram ao integrar pela primeira vez. A maioria está documentada inline acima; coletadas aqui como checklist.

1. **`OnAreaChange` dispara antes do grid de walkable ser re-parseado.** Não atualize `WalkableGridHandle` a partir do evento — faça polling por frame em `DrawUI` e troque quando `Data()` mudar. (§11)
2. **`Entity::Zone` é sempre `None` para o jogador local.** É uma classificação de distância-do-jogador, então o jogador está por definição na distância zero. Não mostre isso em displays de informações do jogador.
3. **`Components.ReadMods()` retorna apenas flags de resumo — sem listas de mods.** Para listas de mods por categoria, chame `Inventory.ReadItemMods(entityAddr)`. (§8)
4. **Itens dropados no chão podem não ter `EntitySubtype`.** Se você está filtrando por itens no mundo, prefira `EntityType == Item || EntityType == Chest` em vez de uma checagem de subtipo mais estreita.
5. **`Directory()` retorna um caminho absoluto.** Não acrescente o diretório do EXE você mesmo — você obterá `EXEDIR\EXEDIR\Plugins\X` e suas escritas de configuração cairão fora da pasta do plugin.
6. **`ctx()` retorna `const Context*`.** Métodos mutantes como `EventsService::Subscribe` requerem `const_cast`. Isso é intencional — serviços que não mutam devem ser impossíveis de mutar por acidente.
7. **`ImGui::SetCurrentContext` é por DLL.** Chame-o em cada ponto de entrada que desenha (`OnEnable`, `DrawUI`, `DrawSettings`) porque a DLL do plugin tem seu próprio estado ImGui por padrão. Desde o POEFixer 366, o host também vincula o contexto para você, logo antes de cada `DrawUI` e `DrawSettings` (a exportação `PluginSDK_BindImGui` que `POEFIXER_PLUGIN_INFO` emite; recompile com o SDK atual para obtê-la). Com **Menu em janela separada** ativado, `DrawUI` (o overlay no jogo) e `DrawSettings` (a janela do menu) rodam em **dois contextos ImGui diferentes**, cada um uma vez por frame do host: nunca compare valores de `ImGui::GetFrameCount()` / `GetTime()` nem mantenha `ImGuiID` / ponteiros de janela entre os dois, e nunca use `io.DisplaySize` dentro de `DrawSettings` como o tamanho do jogo — use `ctx()->Game.GetScreenSize()`. Um plugin compilado antes de 366 nunca é vinculado novamente: com **Menu em janela separada** ativado, o `DrawUI` dele não é chamado enquanto o overlay no jogo está em execução (a aba dele avisa isso), então recompile-o com o SDK atual.
8. **Os helpers de conveniência releem o componente a cada chamada.** `GetHealthPercent(addr)` faz um novo `ReadLife(addr)` internamente. Se você já tem o struct `Life` de uma chamada anterior, acesse seus campos diretamente em vez disso.

---

## 23. Referência rápida de serviços

Resumo de uma linha de cada método público em cada serviço. Use as seções em prosa acima para as assinaturas de tipos completas e notas de uso.

### GameService
| Método | Retorna | Propósito |
|---|---|---|
| `GetSnapshot()` | `Snapshot` | Visão completa por frame, incluindo `Entities` |
| `GetSnapshot(entityType)` | `Snapshot` | Filtra `Entities` por `EntityType` antes da conversão; os demais campos do snapshot continuam sendo preenchidos |
| `GetState()` | `GameState` | Enum: `InGame`, `Login`, `Loading`, … |
| `IsAttached()` | `bool` | Processo do jogo anexado |
| `IsInGame()` | `bool` | State == InGame |
| `IsForeground()` | `bool` | A janela do jogo ou a do overlay do POEFixer tem foco |
| `IsMenuVisible()` | `bool` | O próprio menu do POEFixer está sendo exibido |
| `IsOverlayMode()` | `bool` | Host está em overlay (click-through) |
| `GetProcessId()` | `DWORD` | PID do jogo |
| `GetGameWindow()` | `HWND` | Handle da janela do jogo |
| `GetScreenSize()` | `ScreenSize` | floats `{Width, Height}` |
| `GetGold()` | `int` | Contador de ouro do personagem (`0` quando fora do jogo) |
| `GetAreaId()` | `std::string` | Id WorldArea bruto da zona atual (carrega o número do andar das Sekhemas) |
| `GetHiveblood(out)` | `bool` | Recurso da árvore Genesis (Hiveblood) → `out`; `false` em hosts antigos / fora do jogo |
| `GetAreaMods()` | `std::vector<AreaMod>` | Linhas do painel de informações da área do mapa atual, `{statRowIndex, value, text, statId}`; compare pelo `statId` (Id de Stats.dat, vazio em hosts antigos); ver §6 |
| `IsHostAutomationActive()` / `HasHostAutomationFlag()` | `bool` | A automação do host está controlando a entrada do jogo: suspenda a sua própria entrada (desktop 365+); ver §6 |
| `EnumerateStashObjects()` / `HasStashObjects()` | `std::optional<std::vector<StashObject>>` | Objetos de stash e de stash da guilda da área, rank 2 primeiro; requer `EntityScan::StashObjects`; ver §6 |
| `EnumerateStashTabs(domain)` / `HasStashTabs()` | `StashTabList` | Abas do painel aberto de stash próprio / da guilda: nomes, retângulos, aba selecionada; ver §6 |

### EntitiesService
| Método | Retorna | Propósito |
|---|---|---|
| `Enumerate(cb)` | — | Visita cada entidade próxima (retorna `false` para parar) |
| `GetPlayer()` | `Entity` | A entidade do jogador local |
| `FindById(id)` | `std::optional<Entity>` | Lookup por id de entidade |
| `GetWorldItemInner(addr)` | `std::optional<Entity>` | Entidade interna do item para um contêiner WorldItem (itens no chão) |
| `Watch(id)` | — | Marca o id de uma entidade para `IsWatched`; não fixa nada (§7) |
| `Unwatch(id)` | — | Remove a marca |
| `IsWatched(id)` | `bool` | O host viu a entidade marcada ativa; continua `true` depois que ela foi embora |
| `GetWatchedComponents(id)` | `std::optional<ComponentAddresses>` | Endereços dos componentes de qualquer entidade da lista atual, observada ou não; `nullopt` quando ela não está lá |

### ComponentsService
| Método | Retorna | Propósito |
|---|---|---|
| `ReadLife / ReadRender / ReadPositioned / ReadTargetable / ReadChest / ReadShrine / ReadStack / ReadCharges / ReadPlayer / ReadAnimated / ReadTransitionable / ReadTriggerableBlockage / ReadMinimapIcon / ReadStateMachine / ReadBase / ReadMods / ReadStats / ReadBuffs / ReadActor / ReadNpc / ReadDiesAfterTime` | Struct do componente | 21 leitores, um por tipo de componente |
| `EnumerateBuffs(addr)` | `std::vector<Buff>` | Buffs ativos na entidade |
| `EnumerateActiveSkills(addr)` | `std::vector<ActiveSkill>` | Skills de um componente `Actor` (ver §7 para a tabela de campos de ActiveSkill) |
| `EnumerateSkillStats(skillDetailsAddr)` | `std::vector<SkillStatEntry>` | Conjuntos de stats avaliadas de UMA skill (`{SetIndex, StatId, Value}`, `StatId` = linha de Stats.dat + 1) — o conjunto 0 é o contexto atual, incl. o DPS do painel de skills (691, ×100); ver §7 |
| `EnumerateStats(addr)` | `std::vector<StatEntry>` | Stats originadas de itens + buffs |
| `EnumerateItemMods(addr)` | `std::vector<Mod>` | Mods acessíveis a partir de um componente `Mods` |
| `EnumerateMonsterMods(ompAddr)` | `std::vector<MonsterMod>` | Mods de monstro de um componente `ObjectMagicProperties` (`Components.OMP`) — `Id` / `Name` / `Metadata` + `Hash16` / `Hash32`; detecte no spawn, antes de qualquer buff |
| `ReadGroundEffect(entityAddr)` | `GroundEffect` | Tipo de efeito de chão + raio de uma entidade `VisibleServerGroundEffect` — passe o endereço da ENTIDADE; compare com `TypeId` (`ShockedGround`/`IgnitedGround`/…). Distingue efeitos que compartilham um único caminho de entidade |
| `GetHealthPercent / GetEsPercent / GetManaPercent` | `float` | Helpers de conveniência de % |
| `IsAlive(addr)` | `bool` | Health > 0 |
| `GetItemRarity(addr)` | `int` | Raridade de um componente `Mods` |
| `IsItemIdentified(addr)` | `bool` | Flag de identificado |
| `GetStackCount(addr)` | `int` | Contagem atual do stack |
| `IsChestOpened(addr)` | `bool` | Flag de baú aberto |
| `GetPlayerName(addr)` | `std::string` | Nome do jogador de um componente `Player` |
| `GetWorldPosition(renderAddr, x, y, z)` | `bool` | Acessor de conveniência para coordenadas do mundo |

### InventoryService
| Método | Retorna | Propósito |
|---|---|---|
| `Scan(inventoryId)` | — | Dispara um rescan no host (`-1` = todos) |
| `Get(inventoryId)` | `Inventory` | Um inventário, itens já populados |
| `GetItems(inventoryId)` | `std::vector<InventoryItem>` | Apenas itens |
| `GetAll()` | `std::vector<Inventory>` | Todos os inventários escaneados |
| `GetName(inventoryId)` | `const char*` | Nome do inventário (`"MainInventory1"`, `"Cursor1"`, …); `"Inventory_<id>"` para um id sem nome próprio, como uma aba do baú |
| `ReadItemRarity(addr)` | `int` | Raridade por entidade (resolve automaticamente contêineres WorldItem) |
| `ReadItemStackCount(addr)` | `int` | Stack por entidade (resolve automaticamente contêineres WorldItem) |
| `ReadItemBaseTypeName(addr)` | `std::string` | Tipo base (UTF-8 localizado), resolve automaticamente contêineres WorldItem |
| `ReadItemUniqueName(addr)` | `std::string` | Nome único, em inglês em qualquer idioma do jogo (também o nome aleatório de um raro identificado), resolve automaticamente contêineres WorldItem |
| `ReadItemPath(addr)` | `std::string` | Caminho `Metadata/Items/...`, resolve automaticamente contêineres WorldItem |
| `ReadItemMods(addr)` | `ItemMods` | Flags de resumo + 5 vetores de mods por categoria, resolve automaticamente contêineres WorldItem |
| `FormatStat(statKey, v0, v1)` | `std::string` | Texto no estilo do jogo para uma chave de stat + valor(es) via formatador `.csd` do host; vazio até que as descrições sejam carregadas |
| `FormatStatLocalized(statKey, v0, v1, language)` | `std::string` | O mesmo texto em um idioma do jogo (`"Korean"`, `"ru"`, ...), UTF-8; o 5º argumento opcional `bool* pending` é definido enquanto esse idioma carrega (peça de novo mais tarde); vazio para um idioma desconhecido ou em um host anterior ao 347 |
| `ReadItemBaseStats(addr)` | `ItemBaseStats` | Valores defensivos base (Energy Shield calculado; Ward/Armour/Evasion base); `Valid` falso sem componente Armour; resolve automaticamente contêineres WorldItem |
| `ReadItemAggregatedStats(addr)` | `std::vector<std::pair<int,int>>` | `{statId, valor}` agregados (pedra do caminho: Item Rarity 8103 / Pack Size 8104 / Monster Rarity 8105 / Monster Effectiveness 8106 / Waystone Drop Chance 8107); resolve automaticamente contêineres WorldItem |
| `ScanMerchantTabs()` | — | Manter publicada cada aba de mercador carregada (`10100+`): `Scan(PSDK_INVENTORY_ID_MERCHANT_TAB_FIRST)` e depois `Scan(-1)`; a cada 250–1000 ms enquanto as mostra (desktop 395+, §8) |
| `HasItemListing()` / `ReadItemListing(addr)` | `bool` / `ItemListing` | O anúncio de um item: a sua nota, o preço nela (tipo, valor, código da moeda) e o seu estado de bloqueio; `Status` 1 / -1 / -2 (desktop 395+, §8) |
| `HasGrantedSkills()` / `ReadItemGrantedSkills(addr)` | `bool` / `GrantedSkillList` | As habilidades que um item concede: o caminho, o nome no idioma do jogo e o nível de cada gema; `Status` = o número delas, -1 ou -2 (desktop 395+, §8) |
| `HasUnveilOptions()` / `ReadUnveilOptions()` | `bool` / `UnveilOptionList` | As ofertas de The Well of Souls na tela: o Id, o HASH32 e o nível de Mods.dat de cada oferta, os valores rolados, o tier para o item no espaço e esse item; `Status` = o número delas (0 = nenhuma na tela), -1 ou -2 (desktop 396+, §8) |

### UiService
| Método | Retorna | Propósito |
|---|---|---|
| `Read(addr)` | `UiElement` | Campos do elemento (rect, flags, contagem de filhos) |
| `GetChildren(addr)` | `std::vector<uintptr_t>` | Endereços dos elementos filhos |
| `GetChildAt(addr, index)` | `uintptr_t` | Único filho por índice |
| `FollowPath(root, indices, count)` | `uintptr_t` | Percorre um caminho de índices conhecido |
| `IsVisible(addr)` | `bool` | O indicador de visibilidade do próprio elemento, não o dos ancestrais (§9) |
| `GetStringId(addr)` | `std::string` | O texto exibido do elemento, UTF-8 localizado (o mesmo campo que `GetText`) |
| `GetText(addr)` | `std::string` | O texto exibido do elemento, UTF-8 localizado |
| `ComputeScreenRect(addr, x, y, w, h)` | `bool` | Rect final no espaço de tela |
| `GetGameUiRoot()` | `uintptr_t` | Raiz da UI in-game |
| `GetUiRoot()` | `uintptr_t` | Raiz de UI de topo |
| `GetCullValue()` | `int` | Threshold de cull de UI do host |
| `FindPanelByStringId(parent, stringId)` | `uintptr_t` | O primeiro filho direto de `parent` cujo texto exibido é igual a `stringId` |
| `GetControlName(addr)` / `HasControlNames()` | `std::string` | Nome de controle independente de idioma, `""` se não houver (desktop 365+); ver §9 |
| `FindElements(root, text, match, maxDepth, visibleOnly, maxResults)` / `HasFindElements()` | `std::vector<uintptr_t>` | Busca em largura limitada por nome de controle, prefixo ou texto localizado; ver §9 |

### RenderService
| Método | Retorna | Propósito |
|---|---|---|
| `WorldToScreen(wx, wy, wz, sx, sy)` | `bool` | Projeção em perspectiva |
| `GridToLargeMap(gx, gy, worldZ, sx, sy)` | `bool` | Projeta para o overlay do mapa grande |
| `GridToMiniMap(gx, gy, worldZ, sx, sy)` | `bool` | Projeta para o minimapa |
| `GetLargeMapTransform()` | `MapTransform` | Transformação pré-multiplicada para matemática em lote |
| `GetMiniMapTransform()` | `MapTransform` | Mesma, para o minimapa |

### TerrainService
| Método | Retorna | Propósito |
|---|---|---|
| `GetWalkableGrid()` | `WalkableGridHandle` | Handle RAII para o bitmap de walkable de 4 bits por tile |
| `GetHeightGrid()` | `HeightGridHandle` | Handle RAII para as alturas de terreno por tile |
| `IsWalkable(gx, gy)` | `bool` | Uma célula do grid de walkable compactado; hosts sem `GetAreaRooms` leem o byte errado (nesses hosts, decodifique `GetWalkableGrid()`) |
| `GetTerrainHeight(gx, gy)` | `float` | Z no espaço do mundo |
| `GetWorldToGridConvertor()` | `float` | Fator de conversão mundo → grid |
| `EnumerateTgtLocations(cb)` | — | Visita cada instância TGT na área atual |
| `GetAreaRooms()` | `AreaRooms` | As salas geradas da área como o radar as compara: caminho `.arm`, limites em tiles, centro no grid; `{Supported, Ready, Revision, Rooms}`; ver §11 |
| `GetAreaRoomsRevision(&ready)` | `uint64_t` | Revisão da lista de salas atual, `0` enquanto ela não está pronta; um valor diferente de zero nunca é reutilizado para outra lista; verificação barata antes de `GetAreaRooms()` |
| `AreaRoom::Matches(pattern)` | `bool` | A regra `RoomPattern` do radar: nome inteiro, maiúsculas/minúsculas ASCII ignoradas, apenas `*` |

### MemoryService
| Método | Retorna | Propósito |
|---|---|---|
| `Read(addr, buf, size)` | `bool` | RPM raw |
| `ReadString(addr)` | `std::string` | String narrow terminada em null |
| `ReadWString(addr)` | `std::wstring` | String wide terminada em null |
| `ReadStdWString(addr)` | `std::wstring` | Lê um container `std::wstring` do lado do jogo (lida com SSO) |
| `ReadStdVector(addr, elemSize, maxElems)` | `std::vector<uint8_t>` | Bytes raw; reinterprete como seu tipo |
| `GetBaseAddress()` | `uintptr_t` | Base do módulo do jogo |
| `GetModuleSize()` | `uintptr_t` | Tamanho do módulo do jogo |
| `GetPatternAddress(name)` | `uintptr_t` | Lookup de pattern nomeado |

### LogService
| Método | Propósito |
|---|---|
| `Debug / Info / Warn / Error(msg)` | Emite no nível correspondente |
| `Log(level, msg)` | String de nível customizado |

### EventsService
| Método | Retorna | Propósito |
|---|---|---|
| `Subscribe(kind, cb)` | `Token` | Dispatch genérico |
| `OnAreaChange / OnFrame / OnGameAttached / OnGameDetached(cb)` | `Token` | Helpers de inscrição em uma linha |
| `Unsubscribe(token)` | — | Encerra uma inscrição; desligar o plugin apenas a silencia, descarregá-lo a encerra (§12) |

### OverlayService
| Método | Retorna | Propósito |
|---|---|---|
| `SetIncludeSleepingEntities(enable)` | — | Opta por receber entidades `EntityState::Useless` em `EntitiesService.Enumerate` |
| `SetWantsOverlayInput(enable)` | — | Solicita ao overlay que capture cliques do mouse em vez de ser click-through |
| `SetEntityScanFlags(flags)` / `HasEntityScanFlags()` | — | Amplia a varredura de entidades do host (`EntityScan::IncludeSleeping`, `EntityScan::StashObjects`); desktop 365+ |
| `HasInfoWindows()`; `PluginSDK::InfoWindow` (`PluginInfoWindow.h`) | — | Uma janela de informações com o menu de engrenagem do host (travar, tirar do jogo, redefinir posição, fechar) e posições que o host lembra; desktop 366+ |

Todos são idempotentes, por plugin, agregados por OR com o host + outros plugins, e limpos automaticamente no Disable/Unload. Veja a seção 13 para o padrão completo (incluindo a ressalva da background-draw-list para plugins de seleção de mapa).

### FlasksService
| Método | Retorna | Propósito |
|---|---|---|
| `GetFlask(slot)` | `std::optional<Flask>` | Frasco de vida/mana por slot do cinto (0=vida, 1=mana); `nullopt` fora do intervalo ou fora do jogo |
| `GetCharm(slot)` | `std::optional<Charm>` | Amuleto por slot do cinto (0..2); `nullopt` fora do intervalo ou fora do jogo |
| `AllFlasks()` | `std::vector<Flask>` | Todos os slots de frasco incluindo vazios (entradas `FlaskSlotCount()`) |
| `AllCharms()` | `std::vector<Charm>` | Todos os slots de amuleto incluindo vazios (entradas `CharmSlotCount()`) |
| `FlaskSlotCount()` | `int32_t` | Número de slots de frasco (2 no POE2) |
| `CharmSlotCount()` | `int32_t` | Número de slots de amuleto (3 no POE2) |

Veja a seção 8 ("Frascos & amuletos") para as tabelas de campos de `Flask` / `Charm` e a limitação do `PerUseEffective`.

### PricesService
| Método | Retorna | Propósito |
|---|---|---|
| `LookupPrice(name)` | `PriceResult` | Busca de preço fuzzy pelo lado do host por nome de exibição (`found`, `chaos`, `divine`, `exalt`, `category`) |
| `LookupPriceByItem(item, &englishName)` | `PriceResult` | Preço pela identidade do item (raridade, nome único, caminho base), o mesmo em qualquer idioma do jogo; `englishName` (opcional) recebe o nome em inglês pelo qual foi consultado; `found == false` e `""` em um host anterior ao 371; veja §14 |
| `CanLookupByItem()` | `bool` | O host precifica itens pela identidade (desktop 371+) |
| `GetRates()` | `PriceRates` | Taxas de conversão Divino / Exaltado → Caos |
| `GetStatus()` | `PriceStatus` | Gate `loaded` + contagens por categoria (`catsOk` / `catsPending` / `catsFailed`) |
| `GetRevision()` | `uint64_t` | Revisão do instantâneo, da seleção e das substituições de preços; invalide os caches de preços e de etiquetas renderizadas quando uma revisão diferente de zero mudar, mesmo que as taxas de conversão não mudem. Retorna `0` quando um host mais antigo não fornece o callback opcional. |

### RuneshapeService
| Método | Retorna | Propósito |
|---|---|---|
| `Runeshapes()` | `std::vector<Runeshape>` | Todos os dispositivos Expedition2Encounter resolvidos (id, cor, âncora, `bestIndex`) |
| `Rewards(entityId)` | `std::vector<RuneshapeReward>` | Slots de recompensa por dispositivo, cada um com preço via o serviço Prices |

### AtlasService
| Método | Retorna | Propósito |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Endereço do painel do atlas; `0` = ausente |
| `Nodes(detail)` | `std::vector<AtlasNode>` | Todos os nós do atlas (coordenadas de grade, `marker`, `mapState`) |
| `Connections()` | `std::vector<AtlasConnection>` | Adjacência por âncora (depende do viewport) |
| `Selection(which)` | `std::vector<AtlasGridPoint>` | `0` = mapas revelados da linha Rite, `1` = âncoras escolhidas |
| `GetLineSeed()` | `uint32_t` | Seed de seleção de recompensas do Rite (`0` = nenhum) |
| `Weights()` | `std::vector<AtlasWeight>` | Linhas brutas de pesos de elegibilidade (`key`, `value`) |
| `GetNodeName(uiAddress)` | `std::string` | Nome de exibição do nó (`""` quando não resolvido) |

### SekhemaService
| Método | Retorna | Propósito |
|---|---|---|
| `GetPanel()` | `uintptr_t` | Painel do trial resolvido pelo host; `0` = ausente |
| `ProbeFloor(uiAddress)` | `int` | Número de camadas do FloorData (`0` = não é um andar de trial); pré-filtro barato |
| `GetFloor(panel)` | `SekhemaFloor` | Cabeçalho do andar (`layerCount`, `roomCounts`, `choices`, `counter`) |
| `Rooms(panel)` | `std::vector<SekhemaRoom>` | Grafo estático de salas na ordem `(layer, index)` |
| `Content(panel)` | `std::vector<SekhemaContentEntry>` | Linhas de FK de conteúdo por sala (`rowId` / `rowName`) |
| `GetRoomUsedFlag(sm)` | `int` | `1`=usada, `0`=ativa, `-1`=ilegível |
| `GetStateMachineValue(sm, i, out)` | `bool` | Um valor de shared-state (ordem de definição) |
| `GetUiStringId(uiAddress)` | `std::string` | O texto exibido do elemento, como `Ui.GetText`, cortado em 255 bytes |

### GamepadService
| Método | Retorna | Propósito |
|---|---|---|
| `IsSupported()` | `bool` | O host oferece saída do controle para plugins (desktop 366+) |
| `RequestOutput(enable)` | `bool` | Pede ou retira a saída do controle (uma retirada solta o que este plugin mantém); `false` em um host mais antigo, para um plugin que não está ativado ou quando nenhum dos 16 slots de saída está livre |
| `Pulse(button, holdMs = 100, holdLeftTrigger = false)` | `GamepadPulseResult` | Pressiona um botão por 100–9950 ms: `Admitted`, `Refused`, `NotRequested`, `HostAutomation`, `NotEnabled`, `BadArgument`, `Unsupported` |
| `Cancel()` | — | Solta todos os botões que os pressionamentos deste plugin ainda mantêm (nunca os de mais ninguém) |
| `GetState()` | `GamepadState` | `Status`, `Port`, `ControllerUi`, `Requested`, `Ready()` |

A solicitação é por plugin e descartada no Disable/Unload. Veja a seção 13 ("Saída do controle") para as regras.

### LanguageService
| Método | Retorna | Propósito |
|---|---|---|
| `IsSupported()` | `bool` | O host responde o idioma do programa e do jogo, os textos do kit e as revisões dos dados do jogo (desktop 371+) |
| `UiLanguage(&revision)` | `std::string` | O idioma do programa como código do programa (`en`, `pt_BR`, `ru`, `th`, `de`, `fr`, `es`, `ja`, `ko`, `zh_TW`); `revision` (opcional) muda toda vez que o host carrega um idioma; `"en"` e `0` em um host mais antigo |
| `GameLanguage()` | `GameLanguageInfo` | O idioma do cliente do jogo: `gameCode` (`en`, `ru`, `pt-BR`, `zh-TW`, `ko-KR`, ...), `csdName` (`English`, `Russian`, ...: o argumento de idioma de `FormatStatLocalized`), `revision` (muda apenas quando ele muda), `known` (`false` e inglês em um host mais antigo) |
| `GameString(id, gameCode = nullptr)` | `std::string` | O texto de UI do próprio jogo (ClientStrings) para `id` em um idioma do jogo (`nullptr` = o atual); `""` quando desconhecido ou em um host mais antigo |
| `GameDataRevision(group)` | `uint64_t` | Geração de um grupo de dados do jogo instalado (`PSDK_GAMEDATA_GROUP_RADAR_ICONS`, `PSDK_GAMEDATA_GROUP_DAT_SCHEMA`): recarregue o que você derivou dele quando ele mudar; `0` = ainda sem dados, um grupo desconhecido ou um host mais antigo |
| `HostText(key)` | `std::string` | O texto do host para uma chave `plugin_kit_*` no idioma do programa (os rótulos que o `PluginUi.h` desenha por conta própria); `""` para qualquer outra chave ou em um host mais antigo |

Os textos do seu próprio plugin passam por `PluginSDK::I18n::Tr` / `TrF` / `TrId` / `Language()` / `Revision()` (`PluginI18n.h`). Veja a seção 5 ("Idioma do programa e do jogo", "Localização").

---

## 24. Versionamento

`PluginAbi.h` define:

```cpp
constexpr int PLUGIN_SDK_VERSION = 6;
```

Antes de `CreatePlugin`, o host compara o `sdk_version` do seu bloco de informações (`PluginSDK_GetInfo`, §26) com o seu próprio `PLUGIN_SDK_VERSION`; se forem diferentes, o plugin é recusado. `GetSDKVersion()` é um auxiliar da classe base que o host não chama.

A versão do SDK não é a versão do seu plugin. A versão `X.Y.Z` do próprio plugin fica em `POEFIXER_PLUGIN_INFO` e controla as atualizações (§26, §28); `PluginSDK_GetInfo` também informa as versões do SDK e do ImGui com que a DLL foi compilada, e o host verifica as duas antes de `CreatePlugin`.

O host também verifica `HostAbi::version` e `HostAbi::size_bytes` dentro de `PluginSDK_AttachHost` (definido inline por `PluginSDK.h` quando `PLUGIN_EXPORTS` está definido). Se qualquer campo discordar do que o plugin foi compilado, `ctx()` fica não funcional. O accessor da classe base `HostCompatible()` reporta false nesse caso, e qualquer plugin que queira ser educado deve recusar agir:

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

## 25. Plugins de exemplo

Quatro plugins são projetados para serem lidos como documentação:

- **[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin)** — showcase de superfície ampla. Um plugin que toca quase todos os serviços, organizado como 11 sub-arquivos `examples/Example*.h` (Area & Vitals, Buffs, Entities, Inventory, Memory, UI Explorer, Component Reader, Render, Terrain, Events, Log) mais um banner de resumo de cobertura. Leia isto quando quiser ver como um serviço é *usado*, no contexto.

- **[`Plugins/Radar/`](https://github.com/POEFixer/Radar)** — exemplo focado do mundo real. ~200 linhas. Um overlay de radar construído inteiramente sobre o SDK público — sem offsets, sem leituras raw de memória. Renderiza o mapa de walkable mais pontos por entidade via `Render.GridToLargeMap`. Leia isto quando quiser ver o *mínimo* de código para um resultado específico.

- **[`Plugins/FarmCounter/`](https://github.com/POEFixer/FarmCounter)** — acompanhamento de sessões de farm. Rodadas de mapas, valor do saque via `ctx()->Prices`, modificadores de área via `ctx()->Game.GetAreaMods`, snapshots de inventário, um histórico SQLite embutido e um overlay. Mostra como entregar persistência e um overlay em uma única DLL.

- **[`Plugins/NinjaPricer/`](https://github.com/POEFixer/NinjaPricer)** — overlay de preços de itens. Precifica os itens do inventário e do chão pelo serviço de preços compartilhado do host (`ctx()->Prices`, §14), sem código de rede próprio, e traz uma janela de recompensas por Runeshape (`ctx()->Runeshape`, §15). Mostra, em um caso real, a iteração de inventário e a precificação sobre os serviços de dados do host.

Todo plugin oficial é um repositório público em [github.com/POEFixer](https://github.com/POEFixer); a lista atual está no catálogo de plugins ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)).

---

## 26. Informações do plugin e versões (obrigatório)

Todo plugin se descreve uma única vez com `POEFIXER_PLUGIN_INFO`. A macro emite a função exportada `PluginSDK_GetInfo`, que o POEFixer chama **antes** de `CreatePlugin`. Uma DLL sem ela não é carregada.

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

Escreva-a exatamente uma vez por plugin, no escopo global de um único `.cpp`, depois de incluir `PluginSDK.h` e `imgui.h`. Apenas literais de string, um argumento por linha: as ferramentas de publicação leem a macro do código-fonte.

| Campo | Significado |
|---|---|
| id | Nome da pasta = nome da DLL (`Plugins/FarmCounter/FarmCounter.dll`). De 1 a 64 caracteres de `A-Z a-z 0-9 _`. Um id diferente do nome da pasta ainda carrega, com um aviso. |
| nome de exibição | UTF-8. Aparece como título da aba do plugin, no Gerenciador de plugins e no catálogo de plugins. Use palavras normais com espaços (`"Farm Counter"`); `GetName()` continua sendo o nome interno. |
| versão | `X.Y.Z`: X tem de 1 a 3 dígitos sem zero à esquerda, Y e Z têm exatamente um dígito cada. Sem prefixo nem sufixo (`1.0.0`, não `v1.0.0` nem `1.0.0-beta`). |
| autor | UTF-8, exibido no Gerenciador de plugins. |
| descrição | Uma frase curta (no máximo 200 bytes) dizendo ao jogador o que o plugin oferece. Exibida no Gerenciador de plugins e no catálogo. |

**Números de versão.** Cada lançamento aumenta o último dígito em um, e um 9 vai para a casa seguinte: `1.0.8` → `1.0.9` → `1.1.0`, `1.9.9` → `2.0.0`. O POEFixer só oferece uma atualização quando a versão lançada é maior que a instalada, então cada lançamento precisa de um número novo.

A macro verifica o id, o formato da versão e o tamanho da descrição na compilação (`static_assert`), então um valor errado interrompe o build com uma mensagem clara. O plugin pode ler o próprio bloco, por exemplo para mostrar a versão: `PluginSDK_GetInfo()->version`.

**O que o POEFixer recusa.** O host lê o bloco antes de `CreatePlugin` e não carrega a DLL quando:

- a DLL não tem `PluginSDK_GetInfo` (foi compilada para um POEFixer anterior ao 364);
- o bloco está danificado ou lê-lo causa uma falha;
- `sdk_version` é diferente do `PLUGIN_SDK_VERSION` do host;
- `imgui_version_num` é diferente do `IMGUI_VERSION_NUM` do host;
- a versão ou o id violam as regras acima.

Um plugin recusado continua na lista com o motivo, e a aba dele e o Gerenciador de plugins oferecem a atualização. A verificação do ImGui existe porque o plugin compila a própria cópia do Dear ImGui (§3), mas desenha no contexto ImGui do host. As estruturas do contexto mudam entre versões do ImGui, então um plugin compilado com outra versão corromperia o estado da interface do host ou derrubaria o overlay.

**Depois de `CreatePlugin`**, o host recusa um plugin cujas respostas não podem vir deste SDK: `CreatePlugin` não retorna um objeto utilizável, `PluginSDK_AttachHost` ou `GetName()` trava, ou `GetName()` retorna algo diferente de um texto legível de no máximo 256 bytes sem caracteres de controle (um ponteiro nulo é aceito: o nome da pasta é usado). É o que faz uma DLL compilada com um compilador cuja ABI de C++ difere da do Visual C++ (MinGW / GCC, clang em modo GNU) ou com um `PluginSDK.h` alterado. O host não chama mais esse plugin e mantém a DLL carregada até o programa terminar, então uma atualização dele vale a partir da próxima inicialização. Compile com o Visual C++ (v143, x64) e os headers do SDK sem alterações.

**Um plugin que encerra o programa durante o carregamento** (uma falha que nenhum tratador de exceções captura, como um heap corrompido, ou uma saída do programa a partir do código do plugin durante `DllMain`, `CreatePlugin` ou o `OnEnable` de uma inicialização) é ignorado na próxima inicialização. O usuário vê o motivo na aba dele e pode carregá-lo de novo; uma nova versão da DLL volta a ser carregada sozinha.

**Um plugin que derruba ou congela o programa em execução** é identificado e lembrado (POEFixer 415+). Quando o primeiro frame de uma falha depois do código do Windows e do runtime do C++ está na sua DLL (em qualquer thread, incluindo as suas: por exemplo, uma exceção que sai de um dos seus callbacks ou threads), ou o programa para de responder dentro do seu callback de frame (`Events.Subscribe` com `Frame`) ou do seu `DrawUI`, a próxima inicialização atribui isso ao seu plugin. Na primeira vez em 7 dias o usuário é avisado uma vez. Na segunda vez em 7 dias o programa inicia sem o seu plugin (a escolha do usuário de usá-lo é mantida) até o usuário clicar em **Ligar de novo** na aba dele; depois disso, só uma nova falha ou congelamento o para numa inicialização posterior. Uma nova build da sua DLL (uma atualização) recomeça a contagem, e uma semana sem ocorrências a apaga. Os plugins do catálogo do próprio programa seguem a mesma regra. Por isso, capture toda exceção nas suas próprias threads e callbacks, nunca deixe uma sair de uma thread ou de um callback do Windows, e mantenha curtos os callbacks de frame e o `DrawUI`.

---

## 27. Kit de interface para plugins (`PluginUi.h`)

`POEFixer/plugin_sdk/PluginUi.h` dá às configurações do plugin a mesma aparência das abas do próprio POEFixer (Health Bars, Atlas). É um único header e depende apenas de `imgui.h` e `PluginI18n.h`. As cores vêm do estilo atual do ImGui, que o host preenche a partir do tema do usuário, então o plugin acompanha qualquer tema sem citá-lo. Passe os seus próprios textos por `I18n::Tr` (§5, "Localização"); os poucos rótulos do próprio kit já acompanham o idioma do programa.

| Função | O que oferece |
|---|---|
| `BeginCard(id)` / `EndCard()` | Um cartão com borda por seção, com espaçamento interno para que nada encoste na borda |
| `Heading(icon, title, help)` | Título de seção na cor de destaque sobre um separador (`icon` pode ser `nullptr`); o `help` opcional coloca um `?` com a explicação longa logo depois do título, num espaço antes da linha |
| `Hint(text)` | Uma linha de explicação secundária com quebra automática |
| `Tip(text)`, `HelpMarker(text)` | Tooltip de várias linhas com quebra para o último item (também quando desativado); um marcador `?` ao lado de um controle com a explicação longa (para o título de uma seção, use o `help` de `Heading`) |
| `Check(label, id, &value, tip)` | Caixa de seleção com `###id` estável e tooltip |
| `LabelColumn`, `Row(label)`, `RowNoWidth(label)` | Uma coluna de rótulos medida por bloco de linhas com rótulo à esquerda; `Row` também define uma largura sensata para o controle |
| `SliderIntRow`, `SliderFloatRow` | Rótulo, controle deslizante limitado e tooltip em uma chamada |
| `SubtleButton`, `ButtonWidth`, `AlignRight` | Botão secundário discreto, largura de botão medida, alinhamento à direita |
| `Swatch`, `Combo`, `InputString`, `InputStringMultiline` | Amostra de cor, combo com ids de itens estáveis, campos de texto para `std::string` |
| `ConfirmPopup(id, text)` | Pequena confirmação não modal (aberta com `ImGui::OpenPopup(id)`) |
| `StatusPill(text, color)` | Pequena etiqueta de status arredondada ("Live", "Off") |
| `HotkeyCapture(id, &vk, tip)`, `KeyName(vk)` | Botão de atribuição de tecla: clique nele e pressione uma tecla ou um botão do mouse (direito, meio, 4, 5); Esc cancela, **Clear** remove a atribuição. Guarda um código de tecla virtual do Windows |
| `Disclosure(label, id, open)` | Linha expansível discreta que fica dentro de um cartão (sem `TreePop`) |
| `BeginDiagnostics(tip, id)` / `EndDiagnostics()` | A seção de diagnóstico do plugin: um cartão próprio cuja única linha (ícone de inseto, **Diagnostics**) a abre. Desenhe o conteúdo e chame `EndDiagnostics()` apenas se a função retornou `true`; com `false` o cartão já está fechado |
| `IsCapturingHotkey()`, `IsWaitingForKey()` | `IsCapturingHotkey()` é verdadeiro enquanto uma tecla está sendo atribuída e até a tecla atribuída ser solta: pause seus próprios atalhos nesse meio-tempo. `IsWaitingForKey()` é verdadeiro só enquanto o botão espera uma tecla |
| `WideEnoughForTwoColumns()` | Se ainda cabem duas colunas |
| `TextOutlined`, `Panel`, `PanelPadding`, `SnapPx` | Desenho do overlay no jogo: texto alinhado ao pixel com contorno escuro, o painel translúcido padrão |

Um cartão de configurações:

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

Regras de layout:

1. **Cartões.** Um cartão por seção, `ImGui::Spacing()` entre os cartões. Nenhum texto, campo ou botão encosta na borda da aba, de uma janela ou de um cartão.
2. **Coluna de rótulos.** As linhas com rótulo à esquerda de um bloco compartilham uma `LabelColumn` criada com todos os rótulos do bloco. Nunca fixe posições ou larguras como `SameLine(120)` ou `PushItemWidth(80)`.
3. **Tooltips.** Todo controle cujo efeito não é óbvio recebe um `Tip(...)`. Os tooltips têm quebra (cerca de 30 em) ou são divididos com `\n`. Detalhes longos ficam atrás de um `?`, não no rótulo: os de uma seção em `Heading(icon, title, help)`, os de um controle em `HelpMarker` (um `HelpMarker` depois de um título cairia na linha dele).
4. **Controles dependentes** ficam esmaecidos com `ImGui::BeginDisabled()` / `EndDisabled()`, nunca escondidos.
5. **Ids estáveis.** Use `Check(label, id, ...)` ou `"Text###id"`, para que mudar um rótulo nunca reinicie o controle.
6. **Duas colunas** só quando `WideEnoughForTwoColumns()`; caso contrário, empilhe os cartões.
7. **Atalhos** usam `HotkeyCapture`, que guarda um código de tecla virtual que você pode passar para `GetAsyncKeyState`.
8. **Texto do overlay** usa `TextOutlined` (legível em qualquer fundo) e `Panel` para fundos.
9. **Nada de `ImGui::BeginPopupModal`:** o overlay não consegue tratar cliques no fundo de um modal. Use `ConfirmPopup` ou `ImGui::BeginPopup`.
10. **Teste estreito e grande.** Deixe a janela do POEFixer estreita e experimente Font Scale de 0.8 a 1.5: nada pode se sobrepor nem ser cortado.
11. **Diagnostics** (simulações, estado da varredura, o que o plugin enxerga) ficam por último, dentro de `BeginDiagnostics` / `EndDiagnostics`, para ter a mesma aparência em todos os plugins.

[`Plugins/ExamplePlugin/`](https://github.com/POEFixer/ExamplePlugin) usa o kit na aba de configurações e é o layout de referência.

---

## 28. Distribuição e atualizações

**Build.** Compile a cópia do Dear ImGui 1.93.0 do próprio SDK, em `POEFixer/imgui/` (§3), nunca outra cópia ou versão do ImGui: o host recusa um plugin compilado com outro `IMGUI_VERSION_NUM` (§26). Compile Release x64 sem informações de depuração, para que a DLL não tenha referência a PDB nem caminhos de pastas locais.

**Lançamento.** Publique cada versão como uma release do GitHub:

- tag `v<versão>`, o mesmo número de `POEFIXER_PLUGIN_INFO` (`v1.2.3` para `"1.2.3"`);
- um único asset `<Name>.zip` contendo `Plugins/<Name>/<Name>.dll` e os arquivos de execução de que o plugin precisa em `Plugins/<Name>/` (por exemplo `Plugins/SekhemaHelper/resources/`). Nada mais pode estar no zip: uma entrada fora de `Plugins/<Name>/` faz o pacote inteiro ser recusado;
- sem arquivos PDB e sem arquivos com seus caminhos locais;
- notas da versão como linhas com marcador `- `; o POEFixer as mostra em "What's new".

Uma atualização substitui apenas os arquivos do zip e mantém todos os outros arquivos da pasta do plugin. Não distribua arquivos que seus usuários alteram (configurações, histórico): crie-os em tempo de execução, para que uma atualização nunca os sobrescreva.

**Como os jogadores instalam.**

- **Plugins oficiais** aparecem no catálogo de plugins do POEFixer ([`POEFixer/PluginCatalog`](https://github.com/POEFixer/PluginCatalog)). Os jogadores os instalam em **Plugins → Plugin Manager → Available**; o download é conferido com o SHA-256 do catálogo.
- **O seu próprio plugin** pode ser instalado com **Plugins → Plugin Manager → Add from GitHub** e o endereço do seu repositório. Para isso, o nome do repositório deve ser igual ao id do plugin, a release mais recente deve ter a tag `vX.Y.Z` e o asset dela deve se chamar `<Repo>.zip` (no máximo 64 MiB). Um id que já está no catálogo oficial não pode ser adicionado assim. Peça aos jogadores que adicionem apenas plugins de autores em quem confiam.

O POEFixer verifica o catálogo e os repositórios adicionados ao iniciar e no intervalo escolhido pelo jogador. Ele oferece uma atualização quando a versão da release mais recente é maior que a instalada; a atualização é baixada, verificada, e o plugin é recarregado no lugar, mantendo as configurações e o estado ligado/desligado. Um plugin instalado pelo Gerenciador de plugins é ativado na hora; um plugin copiado à mão para `Plugins/` começa desativado.

---

## Snapshots de inventário (SDK v6, 2026-09-13)

`ctx()->Inventory.ReadSnapshot(inventoryId)` retorna um único `PluginSDK::InventorySnapshot` coerente:

| Campo | Significado |
| --- | --- |
| `Supported` | O host fornece este callback opcional do SDK v6. |
| `Ready` | O inventário solicitado tem uma varredura real de itens que pertence à área atual da publicação retida. |
| `ScanStamp` | Token opaco que identifica a varredura concluída desse inventário; zero quando indisponível. Compare apenas a igualdade. |
| `AreaChangeCounter` | Token de área dessa publicação retida; compare com o snapshot do jogo usado pelo seu consumidor. |
| `Value` | Metadados do inventário e cópias próprias dos itens/strings da mesma publicação; vazio quando não está pronto. |

Um resultado pronto com `Value.Items.empty()` prova que o inventário está vazio. Um resultado não lido, ausente, desanexado, de área obsoleta ou incompleto tem `Ready == false`; não o trate como vazio. A chamada lê um cache: `Scan(id)` continua sendo uma solicitação assíncrona, e leituras repetidas da mesma varredura concluída retornam o mesmo `ScanStamp`. Consumidores que exigem duas varreduras concordantes devem esperar por dois stamps diferentes e não nulos. Não interprete o stamp como um relógio nem aplique uma conversão de idade.

A publicação do inventário pode ser mais nova do que um snapshot do jogo obtido separadamente. Antes de atribuir uma varredura a um mapa ou a uma sessão, exija que o seu `AreaChangeCounter` coincida com esse snapshot do jogo. Rejeite uma divergência sem consumir o seu `ScanStamp`. Esta verificação também vale para as consultas (peeks) de reinício de sessão feitas antes do próximo frame do jogo.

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

A ABI adiciona apenas `HostAbi::read_inventory_snapshot` no final; o SDK verifica toda a extensão de `size_bytes` antes de ler o seu ponteiro. A versão do SDK continua sendo 6. `InventoryAbi`, `InventoryServiceAbi` e o comportamento existente de `Get`, `GetAll`, `GetItems` e `Scan` permanecem inalterados. Nenhum chamador deve combinar uma verificação de prontidão separada com a enumeração legada para reconstruir essa garantia.


---

[← Home](Home)
