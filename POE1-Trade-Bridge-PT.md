# Trade Bridge para o POE1Fixer (extensão do navegador)

Esta página é do POE1Fixer, o programa para Path of Exile 1. Para Path of Exile 2, leia [Trade Bridge para o POE2Fixer](Trade-Bridge-PT): a instalação lá é diferente.

[Todos os idiomas](Home) · [Guia do POE1Fixer](POE1Fixer-PT) · [Cookies de comércio para o POE1Fixer](POE1-Trade-Cookies-PT)

A Trade Bridge é uma extensão de navegador gratuita. Ela usa o site de comércio em que você está conectado, encontra os itens e os passa ao POE1Fixer, que os compra no jogo. Você não copia nenhum cookie. O navegador, o POE1Fixer e o jogo rodam no mesmo computador.

A extensão se chama "POEFixer Trade Bridge". Uma única extensão atende os dois programas.

[Instalar](#install) · [Conectar](#connect) · [Usar](#use) · [Atualizar](#update) · [Agente remoto](#remote-agent) · [Ajuda](#help)

<a id="install"></a>
## Instale a extensão

A extensão vem com o POE1Fixer, na pasta `Resources\extension` ao lado do programa. Você a carrega à mão; o POE1Fixer não tem botão de instalação. Se uma mensagem do programa citar "Assisted install", siga esta página.

<a id="chrome-edge"></a>
### Chrome ou Edge

1. Abra `chrome://extensions` no Chrome ou `edge://extensions` no Edge.
2. Ligue o "Developer mode".
3. Clique em "Load unpacked".
4. Escolha a pasta `Resources\extension\chrome` dentro da sua pasta do POE1Fixer. Ela contém o arquivo `manifest.json`.
5. "POEFixer Trade Bridge" aparece na lista. Mantenha-a ligada.

Se não houver uma pasta `chrome`, descompacte `poefixer-extension-chrome.zip`, de `Resources\extension`, em uma pasta nova e escolha essa. Não apague a pasta depois: o navegador lê a extensão dali.

<a id="firefox"></a>
### Firefox

Você precisa do Firefox 128 ou mais novo.

1. Descompacte `poefixer-extension-firefox.zip`, de `Resources\extension`, em uma pasta nova.
2. Abra `about:debugging#/runtime/this-firefox`.
3. Clique em "Load Temporary Add-on…" e escolha o `manifest.json` nessa pasta.

O Firefox remove os complementos temporários quando é fechado. Repita os passos 2 e 3 toda vez que abrir o Firefox.

<a id="connect"></a>
## Conecte ao POE1Fixer

1. No POE1Fixer, abra **Comércio → Configurações**. Em **Fonte de dados do trade**, coloque **Fonte** em **Extensão do navegador**. Esse é o padrão.
2. Veja a **Porta**. O padrão é 47362.
3. Na linha **Ponte**, o botão precisa mostrar **Parar ponte**: a ponte inicia sozinha junto com o programa. Se mostrar **Iniciar ponte**, clique nele.
4. No navegador, entre em `https://www.pathofexile.com/trade` com a conta em que você joga.
5. Clique no ícone da extensão. Ele precisa mostrar "Host: connected". Se a porta ali for diferente, digite a mesma porta e clique em "Save".
6. O POE1Fixer passa a mostrar **Extensão conectada**.

Para desconectar, clique em **Parar ponte**.

POE1Fixer e POE2Fixer: uma chave de licença roda apenas um deles por vez, então feche o POE2Fixer antes de iniciar o POE1Fixer. Os dois usam a porta 47362 no começo, e só um programa pode ocupar uma porta. Se você rodar os dois com duas chaves, dê outra porta a um dos programas e use um segundo navegador ou perfil de navegador com essa porta: a extensão se conecta a uma única porta.

Depois de mudar a porta, clique em **Parar ponte** e em **Iniciar ponte**. São permitidas portas de 1024 a 65535.

<a id="use"></a>
## Encontre e compre itens

1. Faça uma pesquisa no site de comércio e copie o endereço dela.
2. No POE1Fixer, abra **Comércio → Links de Comércio**, clique em +, cole o endereço e clique em **Rastrear URL**.
3. Clique no botão de play da pesquisa. O estado passa a ser **Monitorando**.

A extensão abre uma aba fixada para cada pesquisa em execução. Deixe essas abas abertas. Você não precisa iniciar a pesquisa ao vivo no site por conta própria.

Às vezes o site de comércio pergunta "Verify you are human" em uma aba fixada. O ícone da extensão então mostra "!". Abra essa aba e passe pela verificação; a pesquisa se conecta sozinha. Com várias pesquisas, uma verificação concluída geralmente basta: a extensão recarrega as outras abas. O botão "Show tab" na janela da extensão abre a aba certa.

Filtros de preço, **Compra manual**, limites e registros estão descritos no [guia do POE1Fixer](POE1Fixer-PT#trade).

<a id="update"></a>
## Atualize a extensão

Depois de uma atualização do POE1Fixer, o navegador continua rodando a extensão antiga. Até você atualizá-la, as compras podem ficar desligadas com a mensagem **Extensão desatualizada — atualize-a**.

- Chrome ou Edge: abra a página de extensões e clique no botão de recarregar da Trade Bridge. Se foi você quem descompactou um ZIP, descompacte antes o novo na mesma pasta.
- Firefox: descompacte o novo ZIP e carregue o `manifest.json` novamente.

"Extensão mais nova que o cliente" significa o contrário: atualize o POE1Fixer.

<a id="turn-off"></a>
## Desligue a extensão

- Por um tempo: clique em **Parar ponte** em **Comércio → Configurações**.
- Para negociar sem navegador: coloque **Fonte** em **Integrado (tls-client)** e insira os [cookies](POE1-Trade-Cookies-PT). As pesquisas em execução param quando você troca a fonte.
- De vez: remova a extensão na página de extensões do navegador.

<a id="remote-agent"></a>
## Opcional: agente TLS remoto

Esta fonte é para quem tem o próprio host Linux: 64 bits (x86-64), com direitos de administrador (root). As pesquisas rodam lá; o POE1Fixer e o jogo continuam abertos no seu computador. Isso não é o [TradeNode](TradeNode-PT).

1. Em **Comércio → Configurações**, coloque **Fonte** em **Agente TLS remoto**.
2. Copie o comando de **Instalar no host** e execute-o no seu host Linux.
3. Digite o host em **Endereço do agente**: `host` ou `host:port`. Sem porta, vale a 47362. Essa porta precisa estar aberta para conexões de entrada no host e no painel da hospedagem.
4. Agora aparece o **Código de pareamento**. Clique em **Copiar** ao lado dele e cole no host quando o instalador pedir. Se o programa disser que ainda não há chave de pareamento, clique primeiro em **Gerar**.
5. Insira o **POESESSID (obrigatório)** em **Cookies de Trade** na mesma página. Veja [Cookies de comércio](POE1-Trade-Cookies-PT).
6. Se o botão **Reiniciar a ponte** aparecer, clique nele. Depois clique em **Iniciar ponte** e espere aparecer **Agente conectado**.

**Gerar** cria uma nova chave de pareamento, e o código de pareamento antigo deixa de funcionar. Insira o código novo no host com `sudo pfx pair`. `pfx status` mostra se o agente está rodando, `sudo pfx update` o atualiza e `sudo pfx uninstall` o remove.

O POE1Fixer usa um agente, e um agente atende um programa por vez. Se outro programa o assumiu, clique em **Reconectar**.

Para deixar de usá-lo, escolha outra **Fonte**.

<a id="help"></a>
## Ajuda

| O que você vê | O que fazer |
|---|---|
| "A extensão do navegador não está conectada" | Abra o navegador, confira se a extensão está ligada, clique em **Iniciar ponte** e compare a porta nos dois lugares |
| **Aguardando a extensão…** não sai | O navegador está fechado, a extensão está desligada ou a porta dela é diferente |
| Continua **Parado** depois de **Iniciar ponte** | Outro programa está ocupando a porta, geralmente o POE2Fixer. Feche-o ou mude a porta nos dois lugares. |
| "Host: disconnected" na extensão | O POE1Fixer está fechado ou a ponte está parada |
| **Extensão desatualizada — atualize-a** | [Atualize a extensão](#update) |
| **configurações alteradas – reinicie a ponte para aplicar** | Clique em **Parar ponte** e depois em **Iniciar ponte** |
| "Extensão mais nova que o cliente" | As compras continuam funcionando. Atualize o POE1Fixer quando puder. |
| Uma pesquisa continua em **Vinculando...** | Abra a aba fixada dela. Entre na conta e passe pela verificação do navegador. Se não resolver, [atualize a extensão](#update). |
| "Conta errada" | O navegador está conectado a uma conta diferente da do jogo. Troque de conta e inicie as pesquisas novamente. |
| Conecta, mas nada é comprado | Veja [Nada é comprado](POE1Fixer-PT#nothing-is-bought) |
| "Agente remoto não está pronto" | Confira o endereço, a porta aberta e o `pfx status` no host |
| O agente recusou a chave de pareamento | Copie um **Código de pareamento** novo e insira-o no host com `sudo pfx pair` |
| "O agente remoto está desatualizado" | Execute `sudo pfx update` no host |
| "Outra instância do POEFixer assumiu este agente" | Clique em **Reconectar**. Um agente atende um programa por vez. |

[Voltar ao guia do POE1Fixer](POE1Fixer-PT) · [Cookies de comércio para o POE1Fixer](POE1-Trade-Cookies-PT)
