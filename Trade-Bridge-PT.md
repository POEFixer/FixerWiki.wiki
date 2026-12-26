# Trade Bridge (extensão do navegador)

Esta página é do POE2Fixer, o programa para Path of Exile 2. Para Path of Exile 1, leia [Trade Bridge para o POE1Fixer](POE1-Trade-Bridge-PT).

[Todos os idiomas](Home) · [Guia do usuário](wiki_pt) · [Configurar o comércio](wiki_pt#trade) · [TradeNode](TradeNode-PT)

A extensão gratuita Trade Bridge usa o login do site de comércio feito no seu navegador para encontrar itens e contatar vendedores. O POEFixer cuida das compras. Mantenha o POEFixer e o navegador rodando no mesmo computador.

Você gerencia pesquisas, configurações de compra e registros no POEFixer. No modo **Extensão do navegador** não é preciso copiar cookies. Sua licença precisa incluir os recursos de comércio que você usa.

[Instalar](#install) · [Conectar](#connect) · [Comprar itens](#use) · [Agente remoto](#remote-agent) · [Ajuda](#help)

<a id="1-how-it-works"></a>
<a id="2-install-the-extension"></a>
<a id="install"></a>
## Instale a extensão

Escolha as instruções do seu navegador. A extensão vem junto com o POEFixer. Ela não está na Chrome Web Store nem na loja de complementos do Firefox. Chrome, Edge e Firefox são compatíveis.

<a id="install-by-hand"></a>
### O botão não faz nada: instale à mão

**Instalação assistida…** fica em **Comércio → Configurações**, ao lado de **Fonte de dados do trade**, e só aparece enquanto **Extensão do navegador** estiver escolhida ali. Ele não instala nada sozinho: prepara as pastas e abre este guia. Os últimos passos você faz no navegador. Leva um momento. Se falhar, a extensão que você já tem fica como estava.

Se nada acontecer ou aparecer um erro, você não precisa do botão:

1. Abra a pasta do POEFixer e depois `Resources\extension`.
2. Descompacte `poefixer-extension-chrome.zip` para o Chrome ou o Edge, ou `poefixer-extension-firefox.zip` para o Firefox. Descompacte em uma pasta que você vai manter: o navegador carrega a extensão dali.
3. Chrome ou Edge: abra `chrome://extensions` ou `edge://extensions`, ligue o **Developer mode**, clique em **Load unpacked** e escolha a pasta descompactada que tem o arquivo `manifest.json`.
4. Firefox: siga [estes passos](#firefox) a partir do passo 4.

Se os arquivos ZIP não estiverem lá, descompacte novamente o download completo do POEFixer em uma pasta comum.

<a id="chrome--edge"></a>
<a id="chrome-edge"></a>
### Chrome ou Edge

1. No POEFixer, abra **Comércio → Configurações** e escolha **Extensão do navegador** em **Fonte de dados do trade**.
2. Clique em **Instalação assistida…**. Isso prepara as pastas das duas extensões e abre este guia.
3. Na mensagem de sucesso, em **Chrome / Edge**, clique em **Copiar** ao lado do caminho de pasta mostrado. Use essa pasta para o Chrome ou o Edge.
4. Abra `chrome://extensions` no Chrome ou `edge://extensions` no Edge.
5. Ligue o **Developer mode**.
6. Clique em **Load unpacked**. Cole o caminho de pasta copiado e selecione essa pasta.

Para instalar manualmente, descompacte `Resources\extension\poefixer-extension-chrome.zip` da sua pasta do POEFixer. No passo 6, selecione a pasta extraída que contém o `manifest.json`.

Depois de uma atualização do POEFixer que traz uma extensão nova, instale-a de novo: clique em **Instalação assistida…** para preparar pastas novas, depois abra a página de extensões do navegador e clique em **Reload** na Trade Bridge. O POEFixer recusa uma extensão mais antiga e avisa. Se você instalou a partir de um ZIP, extraia primeiro a cópia nova.

<a id="firefox"></a>
### Firefox

Para instalar manualmente, descompacte `Resources\extension\poefixer-extension-firefox.zip` da sua pasta do POEFixer.

1. No POEFixer, abra **Comércio → Configurações** e escolha **Extensão do navegador** em **Fonte de dados do trade**.
2. Clique em **Instalação assistida…**. Isso prepara as pastas das duas extensões e abre este guia.
3. Na mensagem de sucesso, em **Firefox**, clique em **Copiar** ao lado do caminho de pasta mostrado.
4. Abra `about:debugging#/runtime/this-firefox` no Firefox.
5. Clique em **Load Temporary Add-on…** e selecione o `manifest.json` na pasta do Firefox que você copiou.
6. Repita depois de reiniciar o Firefox; complementos temporários não continuam instalados.

Uma instalação permanente no Firefox exige um complemento assinado pela Mozilla. O ZIP que acompanha o programa usa os passos de instalação temporária acima.

Depois de uma atualização do POEFixer, clique em **Instalação assistida…** novamente, copie o novo caminho do **Firefox**, selecione o `manifest.json` dele e depois clique em **Reload** na Trade Bridge. Repita depois de reiniciar o Firefox.

<a id="then-connect"></a>
<a id="connect"></a>
## Conecte ao POEFixer

1. Deixe **Comércio → Configurações → Fonte de dados do trade** em **Extensão do navegador**.
2. Anote a **Porta**. O padrão é **47362**. Se a ponte estiver parada, clique em **Iniciar ponte**. Para mudar a porta, pare a ponte primeiro. O número precisa estar entre 1024 e 65535.
3. Abra o pop-up da extensão no seu navegador. Digite a mesma **Port** e clique em **Save**.
4. Confira se o pop-up mostra **Host: connected**. Se não mostrar, a ponte está parada ou as portas são diferentes.
5. Entre no site de comércio oficial nesse navegador com a conta com a qual você vai negociar.

Para **Memória (Modo Usuário)**, mantenha o jogo aberto e fique no seu esconderijo ou em uma cidade: as pesquisas pausam nos mapas. Para [Pacotes](wiki_pt#packages), entre pelo POEFixer; o cliente do jogo pode ficar fechado.

<a id="3-use-it"></a>
<a id="use"></a>
## Encontre e compre itens

1. Crie uma pesquisa no site de comércio oficial para o jogo e a liga corretos. Defina um preço que você esteja disposto a pagar e copie a URL da pesquisa.
2. Abra **Comércio → Links** no POEFixer e clique em **+** acima das pesquisas. Cole o endereço, digite um nome e clique em **Rastrear URL**.
3. Confira os filtros de moeda do link e os seus [limites de gastos](wiki_pt#spend-limit).
4. Clique no botão de play do link para começar a comprar os anúncios novos que corresponderem. Clique de novo para parar essa pesquisa.

A extensão abre uma aba fixada em segundo plano para cada pesquisa ativa. Mantenha essas abas abertas e continue conectado à sua conta. Você não precisa iniciar o Live Search manualmente no navegador. Confira o status da pesquisa no POEFixer para ver quando ela está pronta. Você também pode entrar no site em uma aba dessas: a extensão não interrompe você.

Se o site de comércio mostrar uma verificação do navegador em uma dessas abas fixadas, o POEFixer muda o status da pesquisa para **Cloudflare**, mostra uma notificação e o ícone da extensão mostra **!**. Clique em **Mostrar aba** no aviso, ou no pop-up da extensão, para abrir essa aba. Conclua a verificação ali; a pesquisa então se conecta sozinha.

Para comprar anúncios que já existem, pare as pesquisas ao vivo e clique no carrinho de compras do link. Digite a quantidade de itens e clique em **Comprar Quantidade Específica**, ou clique em **Comprar TODOS Listados**. A Compra manual e as pesquisas ao vivo não podem rodar juntas. Confira os resultados em **Registros de comércio**. Uma compra manual termina quando o POEFixer fecha ou perde a conexão com o navegador: inicie-a de novo. Se ela não comprou nada, o log da pesquisa diz o motivo.

Com **Memória (Modo Usuário)**, uma compra manual de 10 faz cerca de 12 requisições ao site de comércio. A extensão não reduz o ritmo delas de antemão, nem com **Ativar Limite de Taxa** ligado. **Comprar TODOS Listados**, ou uma quantidade de 0, pesquisa repetidas vezes até você cancelar. Se você esbarra muito no limite do site, veja [como precisar de menos requisições](wiki_pt#live-search-and-manual-buy).

<a id="packages-multi-item-seller-batches"></a>

Mantenha as opções de compra em **Comércio → Configurações**. Valem as mesmas configurações de [Auto-Armazenar](wiki_pt#auto-stash). No modo Pacotes, vários itens correspondentes de um mesmo vendedor podem ser comprados em uma única visita. Confira qualquer resultado mostrado como **Desconhecido** antes de tentar comprar aquele item de novo.

<a id="remote-agent"></a>
## Opcional: agente TLS remoto

Esta é uma fonte de dados separada para quem tem o próprio servidor (host) Linux. O agente apenas conversa com o site de comércio por você. Ele não é o programa e não compra: o POEFixer precisa continuar rodando no seu PC. Para negociar com o PC desligado, veja [TradeNode](TradeNode-PT). Você não precisa de um agente para negociar.

1. Escolha **Agente TLS remoto** em **Comércio → Configurações**. Siga no seu host Linux as instruções do instalador mostradas ali.
2. Em **Agentes TLS remotos**, digite o host em **Endereço do agente**. Use `host` ou `host:port`; a porta padrão é **47362**. Essa porta precisa estar acessível através dos firewalls do host e do provedor de hospedagem. Escreva um endereço IPv6 com porta como `[address]:port`.
3. Clique em **Gerar**, copie o **Código de pareamento** e cole o código completo no pedido de pareamento do instalador.
4. Digite o seu **POESESSID** em **Cookies de Trade** na mesma página. Veja [Cookies de comércio](Trade-Cookies-PT).
5. Clique em **Iniciar ponte** e espere até o agente mostrar **Conectado** na lista.

<a id="several-agents"></a>
### Vários agentes

O POEFixer pode usar vários agentes, um por host Linux. Clique em **Adicionar agente** e depois dê ao novo agente o próprio endereço e código de pareamento, como nos passos 2 e 3. Cada grupo de pesquisas escolhe o seu agente em **Agente** nas suas **Configurações do grupo**; pesquisas sem grupo e grupos sem escolha rodam no **Agente padrão**.

- Uma pesquisa roda em um único agente. Se a mesma pesquisa estiver em dois grupos com agentes diferentes, a segunda cópia mostra **Duplicada** e não roda.
- Quando vários agentes encontram um item ao mesmo tempo, o POEFixer compra do primeiro; os outros esperam essa compra terminar.
- Se um agente estiver offline, as pesquisas dele mostram **Agente fora do ar**. Elas não são movidas para outro agente.
- **Remover** apaga um agente: clique duas vezes.

Um endereço ou uma chave de pareamento alterados são aplicados sozinhos: só aquele agente se reconecta. Uma nova chave de pareamento também precisa ser inserida no host com `pfx pair`. Quando o POEFixer avisar que um agente está desatualizado, execute `sudo pfx update` naquele host. Um agente atende uma instância do POEFixer por vez. O agente TLS remoto não é compatível com o reino coreano.

<a id="5-troubleshooting"></a>
<a id="help"></a>
## Ajuda

| O que você vê | O que fazer |
|---|---|
| **Host: disconnected** | Mantenha o POEFixer aberto, inicie a ponte e use a mesma porta no programa e no pop-up. |
| A extensão está conectada, mas não dá para comprar | Confira o estado da sua conta e do jogo e a mensagem no POEFixer. Para Pacotes, conclua o login e a escolha do personagem. |
| Uma pesquisa não fica pronta ou continua em **Vinculando...** | Abra a aba fixada dela e confira se o site de comércio está com a conta conectada. Conclua qualquer verificação do navegador. Se você acabou de atualizar o POEFixer, atualize a extensão também. Se uma pesquisa ao vivo também não funcionar no navegador, o problema é do site de comércio: tente mais tarde. |
| Status **Cloudflare** | Clique em **Mostrar aba** no aviso ou no pop-up da extensão, ou abra você mesmo a aba fixada dessa pesquisa, e conclua a verificação. A pesquisa então se conecta sozinha. |
| **Extensão Trade Bridge desatualizada** | As compras ficam desligadas até você atualizar a extensão. Clique em **Instalação assistida…** em **Comércio → Configurações**, depois abra a página de extensões do navegador e clique em **Reload** na Trade Bridge ([Chrome ou Edge](#chrome-edge), [Firefox](#firefox)). A versão atual da extensão é a 1.5.3; o navegador mostra a versão na página de extensões. |
| **Extensão mais nova que o cliente — atualize o POEFixer** | [Atualize o POEFixer](wiki_pt#updates). |
| **A extensão do navegador não está conectada** | Abra o navegador e confira se a extensão está ligada nele. Se ela nunca foi instalada, clique em **Instalação assistida…**. |
| A porta já está em uso | Pare a ponte, escolha outra porta no POEFixer e na janela da extensão e inicie a ponte de novo. |
| O agente não consegue conectar | Confira o endereço, o serviço e os dois firewalls. Se o pareamento for recusado, insira um código de pareamento novo no host. |
| **Agente remoto não está pronto**: todos os agentes remotos estão desligados | Marque **Habilitado** em um deles em **Comércio → Configurações**. |
| O agente mostra **Assumido** | Outra cópia do POEFixer está usando esse agente agora. Clique em **Reconectar** para retomá-lo. O POEFixer não faz isso sozinho. |
| O agente mostra **Recusado** | O agente no host é do tipo ou da versão errada. Instale-o ou atualize-o lá e depois clique em **Reconectar**. |

[Voltar ao guia do usuário](wiki_pt) · [Cookies de comércio](Trade-Cookies-PT) · [Mais ajuda](wiki_pt#help)
