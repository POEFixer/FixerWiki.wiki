# Trade Bridge — extensão do navegador

[Todos os idiomas](Home) · [Guia do usuário](wiki_pt) · [Configurar o comércio](wiki_pt#trade)

A extensão gratuita Trade Bridge usa seu login no site de comércio pelo navegador para encontrar itens e contatar vendedores. O POEFixer faz as compras. Mantenha o POEFixer e o navegador abertos no mesmo computador.

Você controla buscas, opções de compra e registros no POEFixer. Não precisa copiar cookies no modo **Extensão do navegador**. Sua licença deve incluir as funções de comércio que você usa.

[Instalar](#install) · [Conectar](#connect) · [Comprar itens](#use) · [Agente remoto](#remote-agent) · [Ajuda](#help)

<a id="1-how-it-works"></a>
<a id="2-install-the-extension"></a>
<a id="install"></a>
## Instale a extensão

Siga as instruções do seu navegador. A extensão vem com o POEFixer.

<a id="chrome--edge"></a>
<a id="chrome-edge"></a>
### Chrome ou Edge

1. No POEFixer, abra **Configuração → Comércio** e escolha **Extensão do navegador** em **Fonte de dados do trade**.
2. Clique em **Instalação assistida…**. As duas pastas de extensões serão preparadas e este guia será aberto.
3. Na mensagem de sucesso, em **Chrome / Edge**, clique em **Copy** ao lado do caminho exibido. Use essa pasta no Chrome ou Edge.
4. Abra `chrome://extensions` no Chrome ou `edge://extensions` no Edge.
5. Ative **Developer mode**.
6. Clique em **Load unpacked**. Cole o caminho copiado e selecione a pasta.

Para instalar manualmente, extraia `Resources\extension\poefixer-extension-chrome.zip` da pasta do POEFixer. No passo 5, selecione a pasta extraída que contém `manifest.json`.

Após atualizar o POEFixer, clique novamente em **Instalação assistida…** para preparar pastas novas, abra a página de extensões do navegador e clique em **Reload** no Trade Bridge. Se instalou pelo ZIP, extraia primeiro a nova cópia.

<a id="firefox"></a>
### Firefox

Para instalar manualmente, extraia `Resources\extension\poefixer-extension-firefox.zip` da pasta do POEFixer.


1. No POEFixer, abra **Configuração → Comércio** e escolha **Extensão do navegador** em **Fonte de dados do trade**.
2. Clique em **Instalação assistida…**. As duas pastas de extensões serão preparadas e este guia será aberto.
3. Na mensagem de sucesso, em **Firefox**, clique em **Copy** ao lado do caminho exibido.
4. Abra `about:debugging#/runtime/this-firefox` no Firefox.
5. Clique em **Load Temporary Add-on…** e selecione `manifest.json` na pasta copiada do Firefox.
6. Repita após reiniciar o Firefox; complementos temporários não ficam instalados.

A instalação permanente no Firefox exige um complemento assinado pela Mozilla. O ZIP incluído usa a instalação temporária descrita acima.

Após atualizar o POEFixer, clique novamente em **Instalação assistida…**, copie o novo caminho de **Firefox**, selecione o `manifest.json` e clique em **Reload** no Trade Bridge. Repita após reiniciar o Firefox.
<a id="then-connect"></a>
<a id="connect"></a>
## Conecte ao POEFixer

1. Mantenha **Configuração → Comércio → Fonte de dados do trade** em **Extensão do navegador**.
2. Confira **Port**. O padrão é **47362**. Se a ponte estiver parada, clique em **Iniciar ponte**.
3. Abra a janela da extensão no navegador. Digite o mesmo **Port** e clique em **Save**.
4. Confira se a janela mostra **Host: connected**.
5. Entre no site oficial de comércio nesse navegador com a conta que usará para negociar.

Para **Memory** ou **WGC**, mantenha o jogo aberto. Para [Packages](wiki_pt#packages), entre pelo POEFixer; o cliente do jogo pode ficar fechado.

<a id="3-use-it"></a>
<a id="use"></a>
## Encontre e compre itens

1. Crie uma busca no site oficial de comércio para o jogo e a liga corretos. Defina um preço que aceita pagar e copie o endereço da busca.
2. Abra **Links de Comércio** no POEFixer e clique em **+** acima das buscas. Cole o endereço, digite um nome e pressione **Rastrear URL**.
3. Confira os filtros de moedas da busca e seus [limites de gastos](wiki_pt#spend-limit).
4. Pressione **Play** na busca para começar a comprar novos anúncios correspondentes. Pressione **Stop** para parar essa busca.

A extensão abre uma aba fixada em segundo plano para cada busca ativa. Mantenha essas abas abertas e continue conectado à conta no site. Não precisa iniciar Live Search manualmente no navegador. Confira o estado da busca no POEFixer para saber quando ela está pronta.

Se o site de comércio exibir uma verificação do navegador em uma dessas abas fixadas, o POEFixer coloca essa busca no estado **Cloudflare**, mostra uma notificação e o ícone da extensão exibe **!**. Abra essa aba fixada no navegador e conclua a verificação; depois disso a busca se conecta sozinha.

Para comprar anúncios existentes, pare as buscas ao vivo e clique no **carrinho** da busca. Escolha uma quantidade ou **Comprar TODOS Listados**. Manual Buy e buscas ao vivo não podem funcionar juntos. Veja os resultados em **Registros de comércio**.

<a id="packages-multi-item-seller-batches"></a>
As opções de compra ficam em **Configuração → Comércio**. As mesmas configurações de [Auto-Stash](wiki_pt#auto-stash) são usadas. Em Packages, vários itens correspondentes de um vendedor podem ser comprados na mesma visita. Confira resultados **Unknown** antes de tentar comprar o item novamente.

<a id="remote-agent"></a>
## Opcional: Remote TLS agent

É uma fonte de dados separada para quem tem seu próprio host Linux. O POEFixer precisa continuar aberto no PC. Para negociar com o computador desligado, veja [TradeNode](wiki_pt#tradenode).

1. Escolha **Agente TLS remoto** em **Configuração → Comércio**. Siga no seu host Linux as instruções do instalador exibidas nessa seção.
2. Em **Agentes TLS remotos**, digite o host em **Endereço do agente**. Use `host` ou `host:port`; a porta padrão é **47362**. Essa porta deve estar acessível pelos firewalls do host e do provedor de hospedagem.
3. Pressione **Gerar**, copie o **Código de pareamento** e cole o código completo quando o instalador pedir o pareamento.
4. Digite seu **POESESSID** em **Cookies de Trade** na mesma página. Veja [cookies de comércio](Trade-Cookies-PT).
5. Clique em **Iniciar ponte** e aguarde **Agente conectado**.

<a id="several-agents"></a>
### Vários agentes

O POEFixer pode usar vários agentes, um por host Linux. Clique em **Adicionar agente** e dê ao novo agente seu próprio endereço e seu próprio código de pareamento, como nos passos 2 e 3. Cada grupo de buscas escolhe seu agente em **Agente**, nas **Configurações do grupo**; buscas sem grupo e grupos sem escolha rodam no **Agente padrão**.

- Uma busca roda em um único agente. Se a mesma busca estiver em dois grupos com agentes diferentes, a segunda cópia mostra **Duplicada** e não roda.
- Quando vários agentes encontram um item no mesmo momento, o POEFixer compra pelo primeiro; os outros esperam até essa compra terminar.
- Se um agente estiver offline, as buscas dele mostram **Agente fora do ar**. Elas não são passadas para outro agente.

Uma mudança de endereço ou de chave de pareamento é aplicada sozinha: só esse agente se reconecta. Uma nova chave também deve ser inserida no host com `pfx pair`. Quando o POEFixer informar que um agente está desatualizado, execute `sudo pfx update` nesse host. Um agente atende a uma instância do POEFixer de cada vez. O Remote TLS agent não aceita o reino coreano.

<a id="5-troubleshooting"></a>
<a id="help"></a>
## Ajuda

| O que aparece | O que fazer |
|---|---|
| **Host: disconnected** | Mantenha o POEFixer aberto, inicie a ponte e use o mesmo Port no aplicativo e na extensão. |
| Extensão conectada, mas compras indisponíveis | Confira o estado da conta/jogo e a mensagem no POEFixer. Em Packages, conclua o login e a seleção de personagem. |
| Uma busca não fica pronta | Abra a aba fixada dela e confira o login no site de comércio. Conclua as verificações do navegador. |
| Estado **Cloudflare** | Abra a aba fixada dessa busca no navegador e conclua a verificação. Depois disso a busca se conecta sozinha. |
| Extensão desatualizada | Atualize o POEFixer e recarregue a extensão. |
| Porta já em uso | Escolha outro Port no POEFixer e na extensão, depois reinicie a ponte. |
| O agente não conecta | Confira o endereço, o serviço e os dois firewalls. Se o pareamento for recusado, insira um novo código no host. |

[Voltar ao guia](wiki_pt) · [Cookies de comércio](Trade-Cookies-PT) · [Mais ajuda](wiki_pt#help)
