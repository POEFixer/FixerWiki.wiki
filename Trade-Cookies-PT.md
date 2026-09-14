# Cookies de comércio

[Todos os idiomas](Home) · [Guia do usuário](wiki_pt) · [Configurar o comércio](wiki_pt#trade)

Os cookies permitem que o POEFixer use seu login no site de comércio. Copie-os da mesma conta do jogo que usará para negociar. Mantenha os valores em sigilo.

[Escolher a opção](#setup) · [Copiar cookies](#copy) · [Reino coreano](#korean-realm) · [Ajuda](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## Escolha sua opção

| Sua opção | O que inserir |
|---|---|
| **Extensão do navegador** | Não precisa copiar. Entre no site de comércio pelo navegador. Veja [Trade Bridge](Trade-Bridge-PT). |
| **Integrado (tls-client)** | **POESESSID** e **cf_clearance**, em **Configuração → Comércio → Cookies de Trade**. |
| **Agente TLS remoto** | **POESESSID** na mesma página. Esse modo não precisa de **cf_clearance**. |
| **TradeNode** | **POESESSID** dessa conta na seção **Trade** do painel web. Veja [a configuração do TradeNode](wiki_pt#tradenode). |

<a id="how-to-get-them"></a>
<a id="copy"></a>
## Copie e insira os cookies

1. Pare o comércio ativo antes de mudar os cookies no programa do computador.
2. Para a fonte integrada, selecione **Google Chrome** ou **Firefox** em **Navegador**. Copie os cookies desse mesmo navegador no PC.
3. Abra o site oficial de comércio do Path of Exile no navegador, entre na conta e conclua as verificações do navegador.
4. Pressione **F12**. No Chrome, abra **Application → Cookies**. No Firefox, abra **Storage → Cookies**. Selecione o domínio do site de comércio.
5. Encontre **POESESSID**, selecione seu **Value** e copie. Cole o valor no campo **POESESSID** do POEFixer. Copie apenas o valor, sem o nome do cookie.
6. Para a fonte integrada, repita com **cf_clearance**.
7. Clique fora do campo. As alterações são salvas automaticamente. Use o botão de olho para conferir o que digitou.

O formulário de cookies do programa não tem botões **Save** ou **Check cookies**. Se ele informar que uma alteração não foi salva porque o comércio está ativo, pare o comércio e aguarde a confirmação.

<a id="korean-realm"></a>
## Reino coreano

Para a fonte integrada, use **Full Cookie (Korean realm)** se o site coreano recusar apenas o POESESSID. Nas ferramentas de desenvolvedor do navegador, abra **Network**, selecione uma requisição ao site coreano e copie **Request Headers → Cookie** para esse campo. Ele recebe o valor completo do cabeçalho.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## Ajuda

| Problema | O que fazer |
|---|---|
| A seção Trade Cookies não aparece | Confira a fonte de dados. O modo Browser extension oculta a seção porque o login é feito pelo navegador. |
| O site recusa a sessão ou mostra **401** | Entre novamente na conta correta e copie um novo POESESSID. |
| O comércio integrado mostra **403** ou uma verificação do navegador | Abra o site no navegador selecionado, conclua a verificação e renove os cookies. |
| Os cookies foram inseridos, mas o comércio não inicia | Confira a [configuração do comércio](wiki_pt#trade) e o estado da conta. Os cookies não conectam seu personagem ao jogo. |

[Voltar ao guia](wiki_pt) · [Trade Bridge](Trade-Bridge-PT) · [Mais ajuda](wiki_pt#help)