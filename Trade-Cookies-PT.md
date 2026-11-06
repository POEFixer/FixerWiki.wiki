# Cookies de comércio

[Todos os idiomas](Home) · [Guia do usuário](wiki_pt) · [Configurar o comércio](wiki_pt#trade)

Os cookies permitem que o POEFixer use seu login no site de comércio. Copie-os da mesma conta do jogo que usará para negociar. Mantenha os valores em sigilo.

[Escolher a opção](#setup) · [Copiar cookies](#copy) · [POESESSID de um grupo](#group-poesessid) · [Reino coreano](#korean-realm) · [Ajuda](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## Escolha sua opção

| Sua opção | O que inserir |
|---|---|
| **Extensão do navegador** | Não precisa copiar. Entre no site de comércio pelo navegador. Veja [Trade Bridge](Trade-Bridge-PT). |
| **Integrado (tls-client)** | **POESESSID**, em **Comércio → Configurações → Cookies de Trade**. **Cookies adicionais** é opcional. |
| **Agente TLS remoto** | **POESESSID** na mesma página. O agente usa apenas POESESSID. |
| **TradeNode** | **POESESSID** dessa conta na seção **Trade** do painel web. Veja [a configuração do TradeNode](wiki_pt#tradenode). |

Grupos de buscas também podem ter um POESESSID próprio nas opções **Integrado (tls-client)** e **Agente TLS remoto** e no TradeNode. Veja [POESESSID de um grupo](#group-poesessid).

<a id="how-to-get-them"></a>
<a id="copy"></a>
## Copie e insira os cookies

1. Pare o comércio ativo antes de mudar os cookies no aplicativo para computador.
2. Para a fonte integrada, selecione **Google Chrome** ou **Firefox** em **Navegador**. Copie os cookies desse mesmo navegador no PC.
3. Abra o site oficial de comércio do Path of Exile no navegador, entre na conta e conclua as verificações do navegador.
4. Pressione **F12**. No Chrome, abra **Application → Cookies**. No Firefox, abra **Storage → Cookies**. Selecione o domínio do site de comércio.
5. Encontre **POESESSID**, selecione seu **Value** e copie. Cole o valor no campo **POESESSID** do POEFixer. Copie apenas o valor, sem o nome do cookie.
6. Se precisar de outros cookies, marque **Cookies adicionais** e digite-os no campo que aparece, por exemplo `name=value; name2=value2`. Você pode incluir `cf_clearance` aqui se necessário.
7. Clique fora do campo. As alterações são salvas automaticamente. Use o botão de olho para conferir o que digitou.

O formulário de cookies do aplicativo não tem botões **Save** ou **Check cookies**. Se ele informar que uma alteração não foi salva porque o comércio está ativo, pare o comércio e aguarde a confirmação.

Para o uso normal, deixe **Cookies adicionais** desmarcado: POESESSID é obrigatório e os demais cookies são opcionais. Desmarcar mantém o texto salvo, mas deixa de usá-lo. Se os cookies colados contiverem outro POESESSID, o campo principal **POESESSID** tem prioridade. Os cookies adicionais se aplicam à sessão comum do aplicativo; grupos com POESESSID próprio mantêm suas próprias sessões. No modo **Agente TLS remoto**, os cookies adicionais se aplicam apenas às requisições enviadas pelo próprio aplicativo; o agente usa apenas POESESSID.

<a id="group-poesessid"></a>
## POESESSID de um grupo

Um grupo de buscas pode usar um POESESSID próprio, por exemplo uma conta de comércio por grupo. Isso funciona com **Integrado (tls-client)** e **Agente TLS remoto** e no TradeNode. A **Extensão do navegador** não o usa: ela sempre usa a sessão do navegador em que roda.

1. Copie o POESESSID da conta que você quer para esse grupo, como em [Copie e insira os cookies](#copy).
2. Em **Comércio → Links**, clique no botão de controles deslizantes do grupo (**Configurações do grupo**) e cole o valor em **POESESSID**. Clique fora do campo; ele é salvo sozinho. O botão de olho mostra o valor e a borracha (**Limpar**) o apaga.
3. Uma chave aparece no cabeçalho do grupo.

- As buscas ao vivo e o carregamento de anúncios do grupo usam o POESESSID próprio dele. As compras sempre usam o POESESSID comum de **Cookies de Trade**, que continua obrigatório.
- Grupos sem POESESSID próprio usam o comum. No máximo 10 grupos podem ter um próprio.
- Quando você o altera, as buscas em execução do grupo se reconectam sozinhas com o novo valor, depois que a compra em andamento termina. Uma busca em execução movida para um grupo com outro POESESSID se reconecta da mesma forma.
- Se o site de comércio recusar o POESESSID próprio de um grupo, só as buscas que o usam param (em todos os grupos com esse POESESSID), a chave do grupo delas fica vermelha e o POEFixer mostra uma mensagem. Um grupo cujo POESESSID é igual ao comum conta como o comum. Com **Comércio interrompido** ativado em **Configuração → Notificações**, a mensagem também chega ao Discord ou ao Telegram. Copie um POESESSID novo, cole-o em **Configurações do grupo** e inicie o grupo novamente.
- No reino coreano, enquanto **Cookies adicionais** estiver marcado e preenchido, todas as buscas usam os cookies comuns e o campo do grupo fica desativado.
- No TradeNode, a engrenagem de um grupo (**Group settings**) tem o mesmo campo, **POESESSID for this group**. Uma chave cinza no cabeçalho do grupo indica que ele tem um POESESSID próprio; uma vermelha, que o site de comércio o recusou e que as buscas desse grupo foram paradas. A seção **Notifications** do painel pode avisar você pelo Discord, pelo Telegram ou por um pop-up (**Group POESESSID refused**).

<a id="korean-realm"></a>
## Reino coreano

Para a fonte integrada, marque **Cookies adicionais** se o site coreano recusar apenas o POESESSID. Nas ferramentas de desenvolvedor do navegador, abra **Network**, selecione uma requisição ao site coreano e copie o valor completo de **Request Headers → Cookie** para o campo que aparece. Se você também preencher o campo principal **POESESSID**, o valor dele tem prioridade.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## Ajuda

| Problema | O que fazer |
|---|---|
| A seção Trade Cookies não aparece | Confira a fonte de dados. O modo Browser extension oculta a seção porque o login é feito pelo navegador. |
| O site recusa a sessão ou mostra **401** | Entre novamente na conta correta e copie um novo POESESSID. |
| A chave de um grupo está vermelha | O site de comércio recusou o POESESSID desse grupo. Copie um novo da conta que esse grupo usa, cole-o em **Configurações do grupo** e inicie o grupo. Veja [POESESSID de um grupo](#group-poesessid). |
| O comércio integrado mostra **403** ou uma verificação do navegador | Abra o site no navegador selecionado, conclua a verificação e renove os cookies. |
| Os cookies foram inseridos, mas o comércio não inicia | Confira a [configuração do comércio](wiki_pt#trade) e o estado da conta. Os cookies não conectam seu personagem ao jogo. |

[Voltar ao guia](wiki_pt) · [Trade Bridge](Trade-Bridge-PT) · [Mais ajuda](wiki_pt#help)