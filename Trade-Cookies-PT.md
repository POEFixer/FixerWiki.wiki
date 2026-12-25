# Cookies de comércio

Esta página é do POE2Fixer, o programa para Path of Exile 2, e do TradeNode. Para Path of Exile 1, leia [Cookies de comércio para o POE1Fixer](POE1-Trade-Cookies-PT).

[Todos os idiomas](Home) · [Guia do usuário](wiki_pt) · [Configurar o comércio](wiki_pt#trade) · [TradeNode](TradeNode-PT)

Os cookies permitem que o POEFixer use o seu login no site de comércio. Copie-os da mesma conta do jogo com a qual você vai negociar. Mantenha os valores em sigilo.

[Escolher sua opção](#setup) · [Copiar os cookies](#copy) · [POESESSID de um grupo](#group-poesessid) · [Reino coreano](#korean-realm) · [Ajuda](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## Escolha sua opção

| Sua opção | O que inserir |
|---|---|
| **Extensão do navegador** | Não é preciso copiar nada. Entre no site de comércio pelo seu navegador. Veja [Trade Bridge](Trade-Bridge-PT). |
| **Integrado (tls-client)** | **POESESSID**, em **Comércio → Configurações → Cookies de Trade**. **Cookies adicionais** é opcional. |
| **Agente TLS remoto** | **POESESSID** na mesma página. O agente usa apenas o POESESSID. |
| TradeNode | O **POESESSID** daquela conta no painel web. Veja [POESESSID no TradeNode](TradeNode-PT#tradenode-poesessid). |

Os grupos de pesquisas também podem ter um POESESSID próprio nas opções **Integrado (tls-client)** e **Agente TLS remoto** e no TradeNode. Veja [POESESSID de um grupo](#group-poesessid).

<a id="how-to-get-them"></a>
<a id="copy"></a>
## Copie e insira os cookies

1. Pare o comércio ativo antes de mudar os cookies no programa do computador.
2. Para a fonte de dados integrada, selecione **Google Chrome** ou **Firefox** em **Navegador**. Copie os cookies desse mesmo navegador neste PC.
3. Abra o [site de comércio oficial do PoE 2](https://pathofexile2.com/trade) no navegador, entre na sua conta e conclua qualquer verificação do navegador.
4. Pressione F12. No Chrome, abra Application → Cookies. No Firefox, abra Storage → Cookies. Selecione `pathofexile2.com`, não outro site de Path of Exile.
5. Encontre **POESESSID**, selecione o seu **Value** e copie. Cole o valor no campo **POESESSID** do POEFixer. Copie apenas o valor, sem o nome do cookie. Você também pode colar uma linha Cookie inteira: o programa tira o POESESSID dela. Um texto sem um POESESSID completo é recusado, e o que está salvo continua.
6. Se você precisar de outros cookies, marque **Cookies adicionais** e digite-os no campo que aparece, por exemplo `name=value; name2=value2`. Você pode incluir o `cf_clearance` aqui se for necessário.
7. Clique fora do campo. As alterações são salvas automaticamente. Use o botão de olho para conferir o que você digitou.

O formulário de cookies não tem botão para salvar nem para verificar os cookies. Se aparecer **Ainda não salvo: há uma operação de troca em andamento. A alteração será aplicada assim que ela terminar.**, espere a operação de comércio acabar ou pare o comércio.

No uso normal, deixe **Cookies adicionais** desmarcado: o POESESSID é obrigatório e os cookies extras são opcionais. Ao desmarcar, o texto salvo é mantido, mas deixa de ser usado. Se os cookies colados contiverem outro POESESSID, o campo principal **POESESSID** tem prioridade. Os cookies extras valem para a sessão comum do programa; os grupos com POESESSID próprio mantêm as suas próprias sessões. No modo **Agente TLS remoto**, os cookies extras valem apenas para as requisições que o próprio programa envia; o agente usa apenas o POESESSID.

<a id="group-poesessid"></a>
## POESESSID de um grupo

Um grupo de pesquisas pode usar um POESESSID próprio, por exemplo uma conta de comércio por grupo. Isso funciona com **Integrado (tls-client)** e **Agente TLS remoto** e no TradeNode. A **Extensão do navegador** não o usa: ela sempre usa a sessão do navegador em que está rodando.

1. Copie o POESESSID da conta que você quer para aquele grupo, como em [Copie e insira os cookies](#copy).
2. Em **Comércio → Links**, clique no botão de controles deslizantes do grupo (**Configurações do grupo**) e cole o valor em **POESESSID**. Clique fora do campo; ele é salvo sozinho. O botão de olho mostra o valor; a borracha (**Limpar**) o apaga.
3. Uma chave aparece no cabeçalho do grupo.

- As pesquisas ao vivo e o carregamento de anúncios do grupo usam o POESESSID próprio dele. As compras sempre usam o POESESSID comum de **Cookies de Trade**, que continua obrigatório.
- Com **Memória (Modo Usuário)**, o POESESSID do grupo precisa ser da conta que compra. O grupo encontra os itens com o POESESSID próprio, mas a viagem até o vendedor usa o comum. Se o grupo tiver outra conta, o site de comércio recusa a viagem com HTTP 400 "Invalid query", e o POEFixer interrompe todo o comércio. Limpe o POESESSID do grupo, para que uma só conta pesquise e compre. Pesquisar com uma conta e comprar com outra funciona com **Pacotes (Snipe por pacotes)**: ali a viagem passa pelo jogo.
- Grupos sem POESESSID próprio usam o comum. No máximo 10 grupos podem ter um próprio.
- Quando você o altera, as pesquisas em execução do grupo se reconectam sozinhas com o novo valor, depois que a compra em andamento terminar. Mover uma pesquisa em execução para um grupo com outro POESESSID a reconecta da mesma forma.
- Se o site de comércio recusar o POESESSID próprio de um grupo, param apenas as pesquisas que o usam (em todos os grupos com esse POESESSID), a chave do grupo delas fica vermelha e o POEFixer mostra uma mensagem. Um grupo cujo POESESSID é igual ao comum conta como o comum. Com **Comércio interrompido** ativado em **Configuração → Notificações**, a mensagem também chega ao Discord ou ao Telegram. Copie um POESESSID novo, cole-o em **Configurações do grupo** e inicie o grupo novamente.
- No reino coreano, enquanto **Cookies adicionais** estiver marcado e preenchido, todas as pesquisas usam os cookies comuns e o campo do grupo fica desativado.
- No TradeNode, a engrenagem de um grupo (**Group settings**) tem o mesmo campo, **POESESSID for this group**. Uma chave cinza no cabeçalho do grupo significa que o grupo tem um POESESSID próprio; uma chave vermelha significa que o site de comércio o recusou e que as pesquisas desse grupo foram paradas. A seção **Notifications** do painel pode avisar você pelo Discord, pelo Telegram ou por um pop-up (**A POESESSID was refused**).

<a id="korean-realm"></a>
## Reino coreano

Para a fonte de dados integrada, marque **Cookies adicionais** se o site de comércio coreano rejeitar o POESESSID sozinho. Nas ferramentas de desenvolvedor do navegador, abra Network, selecione uma requisição ao site de comércio coreano e copie o valor completo de Request Headers → Cookie para o campo que aparece. Se você também preencher o campo principal **POESESSID**, o valor dele tem prioridade.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## Ajuda

| Problema | O que fazer |
|---|---|
| A seção Cookies de Trade não aparece | Confira a fonte de dados. No modo Extensão do navegador ela fica oculta, porque o login é feito pelo navegador. |
| O site de comércio rejeita a sessão ou mostra 401 | Entre novamente com a conta correta e copie um POESESSID novo. Pegue-o em `pathofexile2.com`, não em outro site de Path of Exile. Não saia da conta no navegador depois disso: isso encerra a sessão que você copiou. |
| Uma pesquisa encontra itens, mas toda viagem falha com HTTP 400 "Invalid query" | Com **Memória (Modo Usuário)**, veja se o grupo da pesquisa tem o POESESSID de outra conta. Se tiver, limpe-o em **Configurações do grupo**. Se não, verifique se o seu personagem está na liga da pesquisa e se o POESESSID comum é da conta que joga. Veja [POESESSID de um grupo](#group-poesessid). |
| Preciso inserir um POESESSID novo toda hora | O próprio site de comércio encerra as sessões, muitas vezes depois de atualizações do jogo. Não há um prazo fixo. Sair da conta no navegador também a encerra, e copiá-lo de www.pathofexile.com em vez de `pathofexile2.com` também não funciona. Com a **Extensão do navegador** não há nada para copiar. |
| "POESESSID refused" embora a pesquisa mostre **Monitorando** | O comércio do Path of Exile 2 mudou para `pathofexile2.com`: um valor de www.pathofexile.com é recusado. Copie um novo de `pathofexile2.com` para o campo principal (**Cookies de Trade** no programa, a conta no TradeNode) e para cada grupo que tenha o seu. No programa, as compras sempre usam o campo principal. |
| As pesquisas ficam em **Vinculando...** | Copie um POESESSID novo. Se isso não resolver, veja [Uma pesquisa fica em Vinculando](wiki_pt#search-does-not-connect). |
| A chave de um grupo está vermelha | O site de comércio recusou o POESESSID desse grupo. Copie um novo da conta que esse grupo usa, cole-o em **Configurações do grupo** e inicie o grupo. Veja [POESESSID de um grupo](#group-poesessid). |
| O comércio integrado mostra 403 ou uma verificação do navegador | Abra o site no navegador selecionado, conclua a verificação e atualize os cookies. |
| Os cookies foram inseridos, mas o comércio não inicia | Confira a [configuração do comércio](wiki_pt#trade) e o estado da conta. Os cookies não conectam o seu personagem ao jogo. |

[Voltar ao guia do usuário](wiki_pt) · [Trade Bridge](Trade-Bridge-PT) · [Mais ajuda](wiki_pt#help)
