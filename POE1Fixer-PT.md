# Guia do usuário do POE1Fixer

Este guia é do POE1Fixer, o programa para Path of Exile 1. Para Path of Exile 2, abra o [guia do POE2Fixer](wiki_pt): várias teclas, abas e caminhos de menu são diferentes.

[Todos os idiomas](Home) · [Trade Bridge para o POE1Fixer](POE1-Trade-Bridge-PT) · [Cookies de comércio para o POE1Fixer](POE1-Trade-Cookies-PT) · [TradeNode](TradeNode-PT)

<a name="contents"></a>

| Quero… | Abra |
|---|---|
| Instalar o programa e entrar | [Início rápido](#quick-start) |
| Encontrar e comprar itens | [Comércio](#trade) |
| Escolher como um item é comprado | [Configurações de compra](#buy-settings) |
| Guardar os itens comprados no baú | [Auto-Armazenar](#auto-stash) |
| Limitar os gastos, ver o que foi comprado | [Limites de gastos e Registros de comércio](#limits-and-logs) |
| Voltar ao jogo depois de uma desconexão | [Recuperação AFK](#afk-recovery) |
| Receber mensagens no jogo, no Discord ou no Telegram | [Notificações](#notifications) |
| Usar frascos automaticamente | [AutoPot](#autopot) |
| Ver o mapa, as rotas e o guia da campanha | [Radar](#radar) |
| Mudar a aparência do jogo | [Suavizador](#smoother) |
| Iniciar o jogo em outra conta do Windows | [Usuário limitado](#limited-user) |
| Adicionar plugins | [Plugins](#plugins) |
| Mudar idioma, teclas, tamanho ou atualizar | [Configuração](#configuration) |
| Resolver um problema | [Solução de problemas](#help) |
| Negociar com o computador desligado | [TradeNode para POE1](#tradenode) |

Os nomes em negrito são botões, abas ou seções que você deve procurar no programa.

<a name="quick-start"></a>

## Início rápido

1. Baixe o POE1Fixer em [poefixer.trade](https://poefixer.trade) ([link direto](https://poefixer.trade/download/latest?product=poe1)). A mesma página oferece o POE2Fixer: são dois programas separados, e nenhum deles pode ser mudado para o outro jogo. Uma mesma chave de licença funciona nos dois, mas só em um deles por vez.
2. Descompacte o arquivo inteiro em uma pasta própria, não na raiz de uma unidade, na pasta do Windows nem na pasta do jogo. Não inicie o programa de dentro do arquivo compactado.
3. Inicie o `POE1Fixer.exe`. O Windows pede direitos de administrador; permita.
4. Escolha o **Idioma** no cartão de login. Na primeira vez, o programa o pega do Windows.
5. Cole a sua chave em **Chave de licença** e clique em **Pago**. Sem chave, clique em **Grátis**. A chave é lembrada para a próxima vez.
6. Se aparecer uma atualização, instale-a.
7. Inicie o Path of Exile, de preferência em tela cheia em janela (Windowed Fullscreen), e entre no jogo com um personagem.
8. Olhe o ícone de tomada na ponta direita da fileira de abas. Verde significa que o programa está conectado ao jogo.
9. Pressione Insert para ocultar ou mostrar a janela do programa.

Antes da primeira compra automática, lembre-se da tecla de parar: F12 para todo o comércio de uma vez.

Se o login for recusado, veja [Problemas de login](#sign-in-problems). Se o programa nem abrir, veja [O programa não inicia](#does-not-start).

<a name="main-window"></a>

### A janela principal

As abas são, da esquerda para a direita: **Comércio**, **AutoPot**, **Radar**, **Plugins**, **Configuração**, **Suavizador**, **Usuário limitado**, Debug, **Logs do Sistema**. Debug é para os desenvolvedores; abra só quando o suporte pedir.

Na ponta direita da fileira:

- O indicador de licença: quanto tempo a sua chave ainda tem, **Vitalício** para uma chave sem fim, ou **Grátis**.
- A versão, por exemplo `v54`. Quando há uma atualização, ela vira um botão de atualizar.
- **Entrar no Discord**. Com uma chave paga, ele vincula a sua conta do Discord e abre o nosso servidor; veja [Discord e Telegram](#discord-telegram).
- O ícone de tomada. Verde: no jogo (com o **Modo de compra** **WGC**: o jogo foi encontrado). Amarelo: conectando, ainda sem personagem no jogo, ou um problema. Vermelho: o jogo não foi encontrado. Passe o mouse sobre ele para ler o motivo.

Se várias janelas do jogo estiverem abertas, clique no ícone de tomada e escolha uma em **Processo de jogo**. **Automático (recomendado)** deixa o programa escolher, **Atualizar** lê a lista de novo.

Uma aba bloqueada diz por que está bloqueada:

| O que a aba diz | O que significa |
|---|---|
| "recurso pago" | A aba não faz parte do seu acesso atual. Entre com uma chave que a inclua e depois reinicie o POE1Fixer. |
| "sem conexão com o servidor" | A lista dos seus recursos ainda não chegou. A aba abre sozinha quando chegar. Depois de mais de um minuto, verifique a conexão com a internet e reinicie o POE1Fixer. |

Quais abas precisam de chave: veja [Grátis e pago](#free-and-paid).

Algumas abas ficam cinzas enquanto o **Modo de compra** é **WGC**; veja [Memória ou WGC](#buy-mode).

<a name="free-and-paid"></a>

### Grátis e pago

| Parte do POE1Fixer | Do que precisa |
|---|---|
| **Comércio** (toda compra automática), **Radar** (com o guia de missões), mensagens no Discord e no Telegram | Uma chave paga |
| **Suavizador**, **AutoPot**, **Plugins** (todos os plugins do catálogo), **Usuário limitado**, **Configuração**, **Logs do Sistema** | De nada. Clique em **Grátis** no login. |

- Não existe uma chave especial para Path of Exile 1. A chave comum do POE2Fixer também abre o POE1Fixer, então você só precisa de uma.
- Uma chave com comércio por pacotes também funciona, mas não acrescenta nada aqui: negociar com o jogo fechado só existe no POE2Fixer.
- Uma chave não é presa a um PC. Ela roda um programa por vez.

Se isso um dia mudar, uma aba bloqueada avisa depois do login.

<a name="not-included"></a>

### O que o POE1Fixer não tem

- Não há troca entre os jogos. Path of Exile 2 precisa do programa separado POE2Fixer.
- Não há teclas para habilidades: nada de atalhos personalizados, nada de macros e nenhum plugin para isso. O [AutoPot](#autopot) pressiona apenas frascos.
- Não há preços de itens no jogo, nem criação de itens, nem ferramentas do Atlas, nem Casa de Câmbio automática, nem coleta de itens do chão.
- Não há compra com o jogo fechado. Para isso existe o [TradeNode](#tradenode).
- Não há configuração de proxy.
- Não há versão para Linux, macOS, Steam Deck ou consoles. O POE1Fixer é um programa para Windows, e o jogo precisa rodar no mesmo PC.

O [catálogo de plugins](#plugins) é pequeno. O que há nele agora você vê em **Plugins → Catálogo**.

<a name="trade"></a>

## Comércio

O POE1Fixer acompanha pesquisas do site de comércio oficial e compra o que elas encontram. Ele viaja até o esconderijo do vendedor, compra o item na janela da loja e pode voltar para casa. O jogo precisa estar rodando neste computador, com um personagem dentro dele. O comércio precisa de uma chave paga.

O que precisa estar pronto:

- Uma fonte de dados do site de comércio: a extensão de navegador ([Trade Bridge](POE1-Trade-Bridge-PT)) ou os cookies ([Cookies de comércio](POE1-Trade-Cookies-PT)).
- O navegador ou os cookies pertencem à mesma conta que está no jogo.
- O personagem é de nível 25 ou mais. O site de comércio recusa os de nível menor.
- O personagem joga na liga da pesquisa.
- A moeda está no inventário do personagem. Moeda no baú não conta. O [Reabastecimento de moeda](#currency-restock) pode reabastecê-lo a partir do baú.
- O personagem tem ouro suficiente para as viagens e espaço livre no inventário.

Não use a sua conta principal para isso: o comércio automático sempre traz risco de banimento.

<a name="first-search"></a>

### Inicie a sua primeira pesquisa

1. Configure a [Trade Bridge](POE1-Trade-Bridge-PT) ou os [Cookies de comércio](POE1-Trade-Cookies-PT).
2. Abra o site de comércio oficial `https://www.pathofexile.com/trade` no navegador e entre na sua conta.
3. Escolha a liga, os filtros do item e um preço que você aceita pagar. Execute a pesquisa.
4. Copie o endereço inteiro da barra de endereços do navegador. Ele não precisa terminar com `/live`.
5. No POE1Fixer, abra **Comércio → Links de Comércio** e clique no botão + acima da lista. Cole o endereço, digite um nome e clique em **Rastrear URL**.
6. Clique no botão de play da pesquisa.
7. Espere até **Estado** mostrar **Monitorando**. Os anúncios novos que corresponderem passam a ser comprados sozinhos.

Comece com uma pesquisa bem específica. Adicione outras quando ela funcionar.

Para parar uma pesquisa, clique no botão de parar dela. Para parar tudo, pressione F12.

<a name="live-or-manual"></a>

### Live Search ou Compra manual

| | Como iniciar | O que faz |
|---|---|---|
| Live Search | O botão de play de uma pesquisa | Espera anúncios novos e os compra |
| **Compra manual** | O carrinho de compras de uma pesquisa | Compra dos anúncios que já existem |

**Compra manual** abre a **Configuração de Compra Manual**. Digite um número em **Limite de Quantidade (0 = Sem Limite):** e clique em **Comprar Quantidade Específica**, ou clique em **Comprar TODOS Listados**. **Comprar TODOS Listados** pode comprar muitos itens, então confira antes o preço na pesquisa. Vários itens de um mesmo vendedor podem ser comprados em uma única visita. Clique no carrinho de novo para cancelar.

Com a fonte **Integrado (tls-client)**, várias compras manuais esperam em uma fila. Com a **Extensão do navegador**, inicie a próxima quando a primeira terminar.

As duas coisas não rodam juntas. "Não é possível iniciar Manual Buy" significa: pare antes as pesquisas ao vivo. "Não é possível iniciar Live Search" significa: deixe a compra manual terminar ou cancele-a.

O POE1Fixer faz uma compra por vez. Anúncios que aparecem enquanto ele está comprando ou armazenando são ignorados.

<a name="search-list"></a>

### A lista de pesquisas

| Botão de uma pesquisa | O que faz |
|---|---|
| Play / parar | Inicia ou para a pesquisa ao vivo |
| Carrinho de compras | **Compra manual** |
| Caneta | **Editar nota e URL**: muda o nome, o endereço ou o grupo |
| Engrenagem | **Configuração da Busca**: filtros de preço e outras configurações desta pesquisa |
| Prancheta | Registros de comércio desta pesquisa |
| Lixeira | Remove a pesquisa depois de **Sim, Remover** |

Clique no nome de uma pesquisa para abri-la no navegador. Clique com o botão direito no nome e use **Mover para grupo** para movê-la.

**Estado** mostra **Monitorando** (está funcionando), **Vinculando...** (conectando), **Pausado**, **Parado**, **Compra manual**, ou um tempo de espera quando o site de comércio pede uma pausa. A pesquisa continua sozinha depois desse tempo.

**Pausado** permanece quando um limite de gastos foi atingido ou, com **Integrado (tls-client)**, quando o site de comércio recusou a pesquisa, por exemplo porque o personagem joga em outra liga. Resolva o motivo, clique no botão da pesquisa para pará-la e depois clique em play.

Se uma pesquisa continuar em **Vinculando...**: com a **Extensão do navegador**, abra a aba fixada dela, entre na conta, passe pela verificação do navegador e [atualize a extensão](POE1-Trade-Bridge-PT#update). Com **Integrado (tls-client)**, insira um POESESSID novo.

**Desempenho** conta o que esta pesquisa fez: viagens a vendedores, itens comprados, tentativas que falharam, itens que estavam em demanda e quanto de um limite de gastos foi usado. Passe o mouse sobre um número para ler o nome dele. **Tempo de compra** mostra quanto demorou a última compra; passe o mouse para ver as etapas.

O botão de play fica cinza enquanto o jogo não for encontrado. A **Compra manual** também fica bloqueada enquanto a linha vermelha "Trade interrompido" estiver visível; veja [O comércio parou sozinho](#trade-stopped).

<a name="trade-groups"></a>

### Grupos

1. Clique no botão de pasta acima da lista, digite um **Nome do grupo** e clique em **Criar**.
2. Adicione pesquisas com o + no cabeçalho do grupo, ou clique com o botão direito no nome de uma pesquisa e escolha **Mover para grupo**.
3. Os botões do cabeçalho iniciam ou param todas as pesquisas do grupo. A caneta renomeia o grupo.

Pesquisas sem grupo ficam em **Desagrupado**, no final. Um grupo sem pesquisas some depois que o programa é reiniciado. Não há um botão que inicie todos os grupos de uma vez, e o POE1Fixer não tem exportação nem importação de pesquisas.

<a name="price-filters"></a>

### Filtros de preço e outras configurações de uma pesquisa

A engrenagem de uma pesquisa abre a **Configuração da Busca**. As mudanças são salvas na hora; **Salvar e Fechar** fecha a janela.

| Configuração | Ligada | Desligada |
|---|---|---|
| **Filtros de Lucro** | Marque uma moeda e defina **Mín** e **Máx**. Só são comprados os anúncios em uma moeda marcada e dentro da faixa dela. 0 em **Máx** significa sem limite superior. | Desmarque todas as moedas: qualquer preço é comprado |
| **Auto-Reconectar** | A pesquisa se reconecta sozinha depois de uma queda, até 5 tentativas seguidas | Ela continua parada |
| **Ativar notificações** | Você é avisado dos itens encontrados por esta pesquisa. A mensagem do Discord e do Telegram sobre uma compra também segue esta caixa. | Nenhuma mensagem desta pesquisa |
| **Ativar atraso de sussurro** | A **Compra manual** espera **Atraso (ms):** (de 1 a 10000, no início 500) depois de cada item comprado. Só com a fonte **Integrado (tls-client)**. | Sem pausa |

Uma moeda que não está na lista não pode ser marcada. Assim que uma moeda é marcada, os preços em todas as outras são ignorados.

O preço escrito na pesquisa do site de comércio também vale sempre. Se uma pesquisa encontra itens mas nunca compra, olhe primeiro os **Filtros de Lucro**.

<a name="data-source"></a>

### Fonte de dados do comércio

**Comércio → Configurações → Fonte de dados do trade → Fonte** decide como o POE1Fixer conversa com o site de comércio.

| Fonte | Do que precisa | Guia |
|---|---|---|
| **Extensão do navegador** (o padrão) | O seu navegador fica aberto, com a extensão e o site de comércio com a conta conectada | [Trade Bridge](POE1-Trade-Bridge-PT) |
| **Integrado (tls-client)** | O cookie POESESSID; não é preciso navegador enquanto negocia | [Cookies de comércio](POE1-Trade-Cookies-PT) |
| **Agente TLS remoto** | O seu próprio host Linux e o cookie POESESSID | [Agente remoto](POE1-Trade-Bridge-PT#remote-agent) |

Trocar a fonte para as pesquisas em execução. Inicie-as novamente depois.

O POE1Fixer não tem configuração de proxy. Com o **Agente TLS remoto**, as pesquisas rodam no seu próprio host Linux; o jogo continua usando a conexão do seu PC.

Com qualquer fonte, o POE1Fixer e o jogo continuam abertos no seu computador. Para negociar com o computador desligado, veja [TradeNode](#tradenode).

<a name="buy-settings"></a>

## Configurações de compra

Abra **Comércio → Configurações** e procure **Compra automática no jogo**. Essas configurações valem para todas as pesquisas.

Quando a loja do vendedor abre, o POE1Fixer encontra o item e clica nele na janela do jogo. Ele usa o seu mouse e o seu teclado de verdade: o ponteiro se move e a janela do jogo vem para a frente, também quando estava minimizada. Não existe um modo que compre sem o mouse.

- Enquanto as pesquisas só esperam, você pode usar outras janelas no PC.
- Durante uma compra ou um armazenamento, não toque no mouse nem no teclado.
- F12 para a compra que está em andamento.

<a name="buy-mode"></a>

### Memória ou WGC

| **Modo de compra** | Como ele encontra o item | Quando escolher |
|---|---|---|
| **Memória** (o padrão) | Lê a loja direto do jogo e clica na célula exata | Normalmente. É o modo mais rápido e confiável. |
| **WGC** | Procura o item destacado na tela | Quando o programa ainda não é compatível com a nova versão do jogo |

O **WGC** precisa do jogo no modo de janela (Windowed) ou sem bordas (Borderless). Enquanto ele está ligado, o POE1Fixer não lê o jogo, então **AutoPot**, **Radar**, Debug, **Limites de gastos**, **Armazenamento automático** e a recuperação AFK não ficam disponíveis. Volte para **Memória** para usá-los.

<a name="shop-open"></a>

### Quando a loja não abre

Estas configurações funcionam apenas no modo **Memória**.

- **Abrir a loja eu mesmo** (ligada por padrão). Se a loja não abrir depois da viagem, o personagem vai até Faustus no esconderijo do vendedor e escolhe "Comprar Itens". Isso é tentado uma vez por compra. Desmarque para desligar.
- **Esperar antes de tentar**: quanto esperar primeiro pela loja, de 1000 a 15000 ms, padrão 3000. Um valor maior ajuda quando as suas telas de carregamento são demoradas.
- **Texto "Comprar Itens"**: deixe vazio. O programa conhece o texto nos idiomas do jogo. Preencha apenas quando o registro disser que nenhuma linha correspondeu; copie a linha que o registro mostrar.
- **Intervalo de cliques**: a pausa entre cliques repetidos, de 1 a 300 ms, padrão 15. Um valor menor repete mais cedo um clique perdido. O primeiro clique nunca é atrasado.

<a name="return-home"></a>

### Voltar ao esconderijo

**Retornar ao esconderijo após uma viagem comercial (/esconderijo)** vem ligada por padrão. Depois de cada viagem, também quando o item já tinha sido vendido, o personagem volta para o seu esconderijo (o comando é `/hideout`). Desmarque para ficar no esconderijo do vendedor.

<a name="in-demand"></a>

### O item está em demanda

O site de comércio pode responder que um item está em demanda: outro comprador chegou primeiro.

**O item está em demanda - sussurre novamente** (em **Sussurro / teletransporte**, desligada por padrão) envia a mesma requisição mais uma vez nesse caso, como se você clicasse no botão "Teleport anyway?" do próprio site. Marque para ligar. O item ainda pode ser vendido antes de você chegar.

<a name="force-teleport"></a>

### Forçar teletransporte

**Forçar teletransporte (continuar=true)** pede ao site que teletransporte você mesmo quando outro comprador chegou primeiro.

O programa marca essa opção como "RISCO DE BAN MUITO ALTO" e avisa de uma "chance muito alta de banimento permanente e irrecuperável da conta". Ele aconselha usar **O item está em demanda - sussurre novamente** em vez disso. A decisão e o risco são seus.

- Para ligar: marque, leia o aviso e clique em **Sim, aceito o risco de banimento**.
- Para desligar: desmarque.
- Essa opção nunca é salva. Toda vez que o POE1Fixer é iniciado, ela está desligada.

<a name="auto-stash"></a>

## Auto-Armazenar

O armazenamento automático coloca os itens comprados no seu próprio baú ou no baú da guilda quando o inventário fica cheio. Ele funciona com pesquisas ao vivo e com a **Compra manual**. Precisa do **Modo de compra** **Memória** e de um baú no seu esconderijo.

Ele vem ligado por padrão: **Comércio → Configurações → Armazenamento automático → Armazenar itens comprados automaticamente**. Desmarque para desligar. As configurações abaixo só aparecem enquanto ele está ligado. Ele não pode ser ligado enquanto uma pesquisa ou uma compra manual está rodando; pare o comércio antes.

1. **Limite de estoque %**: quão cheio o inventário precisa estar antes de guardar, de 10 a 80, padrão 50.
2. **Slots protegidos (nunca escondidos)**: clique com o botão esquerdo nas células cujos itens precisam ficar com você. Quanto mais células você proteger, maior será o menor limite possível. **Limpar tudo** remove as marcações.
3. **Despejar para**: **Esconderijo próprio** (o seu baú) ou **Estoque da guilda**.
4. **Guias de stash alvo**: digite o nome exato de uma aba e clique em **Adicionar**. As abas são usadas de cima para baixo; as setas mudam a ordem. Sem nenhuma aba na lista, é usada uma aba normal com espaço livre. Uma aba especial, por exemplo a de moedas, só é usada quando você a informa pelo nome.
5. **Quando todas as guias de destino estiverem cheias**: **Use qualquer guia gratuita** (o padrão, ou seja, qualquer aba livre) ou **Pare e avise**. A segunda para o comércio até você abrir espaço e clicar em **Retomar**.

Se uma aba da lista foi renomeada, mude o nome dela aqui também.

Você tem mais abas do que cabem na fileira acima do baú? Abra a lista de todas as abas do jogo no lado direito da janela do baú e deixe-a aberta: o programa encontra as abas ali pelo nome. Uma aba cujo botão ou linha esteja fora de vista é ignorada. Mova-a para a frente. Isso vale também para o **Reabastecimento de moeda**.

Não há nenhuma opção que ignore as afinidades do jogo. Se os itens caírem em uma aba diferente da que você escolheu, remova a afinidade daquela aba no jogo.

Para o baú da guilda, coloque-o no seu esconderijo e confira se o seu cargo na guilda permite colocar itens na aba.

Não há plugin nem botão que mova itens entre o seu próprio baú e o baú da guilda.

<a name="currency-restock"></a>

### Reabastecimento de moeda

O POE1Fixer pode repor a moeda com que você paga. **Armazenar itens comprados automaticamente** precisa estar ligado, e o jogo precisa estar em inglês: o programa procura os nomes das moedas em inglês.

1. Em **Slots protegidos (nunca escondidos)**, clique com o botão esquerdo em uma célula para protegê-la.
2. Clique com o botão direito na célula protegida e escolha uma moeda em **Atribuir moeda**. Vincule quantas células você precisar de pilhas.
3. Em **Reabastecimento de moeda**, escolha **Tirar de**: **Esconderijo próprio** ou **Estoque da guilda**.
4. Adicione em **Guias de origem (em ordem)** os nomes das abas que guardam a moeda. A aba especial de moedas também funciona. Sem um nome ali, nada é reposto.

A reposição começa quando todas as células vinculadas a uma moeda estão vazias e coloca uma pilha em cada célula. Para desligá-la em uma célula, clique com o botão direito nela e escolha **Limpar atribuição**.

"Falha no reabastecimento de moeda" significa que a moeda não foi encontrada ou não foi pega. Confira os nomes das abas, se as abas ainda têm essa moeda, se a lista de todas as abas está aberta na janela do baú e o idioma do jogo. Quando o baú não tiver mais nada, o programa tenta de novo depois de 5 minutos.

<a name="stash-advanced"></a>

### Tempos avançados

**Avançado…** guarda quatro valores. Mude-os apenas quando sobrarem itens ou o jogo estiver lento.

| Valor | Faixa | Padrão |
|---|---|---|
| **Atraso na transferência de itens (ms)** | 30-1000 | 80 |
| **Atraso de verificação de abertura de stash (ms)** | 50-2000 | 200 |
| **Novas tentativas de mover-clique** | 1-20 | 5 |
| **Máximo de cliques de transferência por despejo** | 10-500 | 80 |

Se sobrarem itens no inventário, aumente primeiro o **Atraso na transferência de itens (ms)**.

<a name="limits-and-logs"></a>

## Limites de gastos e Registros de comércio

Os **Limites de gastos** param de comprar quando uma quantia é gasta. Os **Registros de comércio** mostram cada tentativa e o seu resultado.

<a name="spend-limits"></a>

### Limites de gastos

Precisa do **Modo de compra** **Memória**.

1. Abra **Comércio → Limites de gastos** e clique em **Adicionar limite**.
2. Escolha a **Moeda** e digite o **Valor do limite**.
3. Em **Aplicar a links**, marque as pesquisas para as quais ele conta. Nenhuma marcada significa todas.
4. Clique em **Salvar**.

A caixa no início de uma linha liga e desliga a regra. Os outros botões a editam, zeram o progresso dela ou a apagam. **Redefinir tudo** zera todas as regras.

Um item que faria a soma passar do limite não é comprado, e a pesquisa dele é pausada. Por isso uma pesquisa pode parar antes de a regra mostrar **ATINGIDO**.

Para continuar: zere a regra ou aumente o limite dela. Depois pare a pesquisa pausada e clique em play.

Bom saber:

- Cada regra conta uma moeda. Chaos e divine não são somados.
- A contagem não é salva. Ela começa em zero toda vez que o POE1Fixer é iniciado.

Uma regra para **Ouro** conta toda perda de ouro no jogo. Viagens até vendedores custam ouro, então essa regra protege a sua reserva.

<a name="trade-logs"></a>

### Registros de comércio

O botão de prancheta acima das pesquisas abre todos os registros. O botão de prancheta de uma pesquisa abre só os dela.

| Status | O que aconteceu |
|---|---|
| **Sucesso** | O item foi comprado |
| **Em demanda** | Outro comprador chegou primeiro. Mostrado com a fonte **Integrado (tls-client)**. |
| **Teleporte falhou** | A viagem foi recusada. Com a **Extensão do navegador** ou o **Agente TLS remoto**, significa que outro comprador chegou primeiro. |
| **Compra falhou** | O personagem chegou, mas a compra não aconteceu, muitas vezes porque o item já não estava lá |

Abra um registro para ver o item, o preço e quanto demorou cada etapa. Você pode pesquisar, ordenar e filtrar por status. A página de estatísticas tem **Visão geral**, **Sessão**, **Por dia** e **Por URL**.

**Limpar** apaga de forma definitiva. Limpar as estatísticas também apaga os registros de onde elas são contadas.

<a name="afk-recovery"></a>

## Recuperação AFK

**Comércio → Configurações → Recuperação AFK** traz o personagem de volta para que o comércio continue. Ela funciona apenas enquanto uma pesquisa ou uma compra manual está rodando e precisa do **Modo de compra** **Memória**.

| Configuração | O que faz | Padrão |
|---|---|---|
| **Login automático** | Quando o jogo volta para a tela de login, clica em Log In e em Play de novo | Ligada |
| **Tempo limite de desconexão de carga suspensa (s)** | Uma tela de carregamento mais longa que isso é considerada travada; o programa desconecta e entra de novo. De 10 a 300 s. | 120 |
| **Reinicie o jogo após uma falha** | Inicia o jogo de novo quando ele fecha ou trava durante o comércio. Funciona junto com o **Login automático**. | Ligada |
| **Caminho do jogo** | Onde está o jogo. É preenchido sozinho enquanto o jogo roda. **Navegar...** define à mão; limpe o campo para voltar ao automático. | Automático |

Desmarque o **Login automático** quando quiser cuidar do jogo por conta própria.

O jogo precisa lembrar os seus dados de login, porque o POE1Fixer não digita a senha da conta. Ele só encontra os botões Log In e Play quando o jogo roda em inglês ou russo. Em outro idioma do jogo, desmarque o **Login automático**: o programa então espera você entrar, e o comércio continua. Se o login falhar várias vezes, o comércio para com "Falha no novo login – negociação interrompida"; entre no jogo você mesmo e clique em **Retomar**.

<a name="notifications"></a>

## Notificações

Abra **Comércio → Notificação**. O lado direito configura as mensagens neste computador.

- Ligar ou desligar: **Habilitar notificações**.
- **Mostrar notificações em**: **Automático (jogo ou Windows)** as mostra no jogo enquanto o jogo está na frente e como notificações do Windows nos outros casos. Você também pode fixar uma das duas: **Sobreposição de jogo** ou **Notificação do Windows**.
- **Mostrar notificações em** (a posição): um canto, ou **Personalizado (arrastado)**. Marque **Mostrar notificação de teste** e arraste o exemplo até o lugar que você quer.
- **Tocar um som** e **Som de notificação**: desmarque o primeiro para ficar em silêncio.
- **O que exibir**: **Ícone de item**, **Preço**, **Nome do vendedor**, **Modificações de itens**.
- **Tempo de exibição**: de 3 a 30 segundos.

<a name="discord-telegram"></a>

### Discord e Telegram

Essas mensagens precisam de uma licença paga.

Para vincular o Discord:

1. Clique em **Entrar no Discord** na ponta direita da fileira de abas. Ou abra **Comércio → Notificação → Notificações remotas (Discord e Telegram)** e clique em **Vincular** ao lado de **Discord**.
2. O navegador abre. Confirme o acesso no Discord.
3. Volte ao programa: a linha agora mostra o seu nome do Discord.

Isso também dá a você o cargo Legend no nosso servidor do Discord. Na versão gratuita, **Entrar no Discord** apenas abre o convite.

Se o navegador disser "This Link Was Already Used or Has Expired", a última página foi carregada uma segunda vez ou passaram mais de dez minutos até você confirmar. Se o programa mostrar a sua conta do Discord, está tudo pronto. Senão, clique em **Entrar no Discord** de novo. Se disser "Too Many Attempts", espere antes 15 minutos.

Para vincular o Telegram:

1. Clique em **Vincular** ao lado de **Telegram** no mesmo lugar.
2. O bot do Telegram abre. Clique em Start nele.

Depois escolha as mensagens:

| Evento | Quando |
|---|---|
| **Item comprado** | Uma compra é confirmada |
| **Armazenamento automático iniciado (inventário cheio)** | Um armazenamento começa. Desligado por padrão. |
| **Compras interrompidas** | A compra parou sozinha |
| **Logado novamente no jogo** | A recuperação AFK entrou de novo |
| **Limite de taxa do site comercial** | O site de comércio pediu uma pausa |
| **Resumo periódico** | Um resumo no intervalo de **Resumo cada**, de 15 a 360 minutos |

**Testar** envia uma mensagem de teste; funciona depois que o Discord ou o Telegram está vinculado. **Desvincular** desliga o serviço para essa chave.

Com o **Modo de compra** **WGC**, são enviadas apenas as mensagens sobre limites de taxa, conta errada e atualizações.

<a name="autopot"></a>

## AutoPot

O AutoPot pressiona os seus frascos segundo regras, por exemplo quando a vida cai abaixo de um limite. É gratuito. Ele pressiona apenas frascos: nenhuma habilidade como Steelskin, e o POE1Fixer também não tem plugin nem outra função para habilidades. Vem desligado por padrão e precisa do **Modo de compra** **Memória**.

1. Entre no jogo com o seu personagem.
2. Abra **AutoPot → Frascos**. Escolha a sua **Build**, ou deixe **Detectar pelo meu personagem**.
3. Clique em **Configurar automaticamente**. O AutoPot lê o seu cinto e define uma regra para cada frasco.
4. Olhe os quadros. Clique em um frasco para mudar a regra dele.
5. Ligue a chave no topo. Ela passa a mostrar **AutoPot ligado**.

Para desligar, use a mesma chave. Você pode definir uma tecla para isso: **Configuração → Teclas de Atalho → Alternar AutoPot**. A tecla funciona enquanto o jogo ou o programa está na frente.

Cada personagem tem as suas próprias regras. Depois de trocar de frascos, clique em **Configurar automaticamente** de novo; ele pergunta antes de substituir regras que você mudou à mão.

O AutoPot não pressiona nada em cidades e esconderijos, enquanto você digita, enquanto a janela do jogo não está na frente e logo depois de você entrar em uma área. A linha no topo sempre diz o que ele está esperando.

<a name="autopot-builds"></a>

### Predefinições de build

| **Build** | Para quem |
|---|---|
| **Detectar pelo meu personagem** | Escolhe vida, escudo de energia ou os dois a partir dos seus valores máximos |
| **Vida** | Você vive de vida. Frascos de vida em 60 %, frascos de mana em 40 %. |
| **Vida Baixa** | Você mantém a vida baixa de propósito |
| **Vida e Escudo de Energia** | Você depende dos dois |
| **Escudo de Energia (Inoculação do Caos)** | Você vive de escudo de energia |
| **Bateria Anciã** | Suas habilidades gastam escudo de energia |
| **Mente Sobre Matéria** | O dano atinge primeiro a sua mana, então os frascos de mana entram antes, em 50 % |
| **Círculo Ardente** | Nenhum frasco que apagaria o seu fogo é pressionado |

Uma nova escolha passa a valer depois que você clica em **Configurar automaticamente**.

<a name="autopot-rules"></a>

### Mude a regra de um frasco

Clique no quadro do frasco.

- **Usar este frasco** liga ou desliga este frasco. A regra permanece.
- **Tecla** vem das configurações do jogo. Se o jogo usa um botão do mouse ou uma combinação de teclas, o AutoPot não consegue pressioná-lo: defina uma tecla simples no jogo e escolha a mesma aqui.
- **Usar quando qualquer um destes for verdadeiro**: basta uma condição verdadeira. **Adicionar condição** oferece limites de vida, mana e escudo de energia, dano sofrido, efeitos ruins como **Congelado** ou **Sangrando**, inimigos por perto, movimento, um temporizador, cargas e outros frascos.
- **Mas só enquanto tudo isto for verdadeiro**: condições extras que precisam valer todas.
- **Avançado**: **Usos a guardar para você**, **Tempo mínimo entre usos**, **Usar enquanto outro está curando**.
- **Para todos os frascos: menor intervalo**: a pausa entre dois usos quaisquer.

Alguns frascos únicos podem matar você na hora errada. O AutoPot os marca como **Perigoso** e os deixa desligados até você clicar em **Permitir**. Tinturas são mostradas, mas nunca pressionadas.

<a name="autopot-tiles"></a>

### Por que um frasco não é pressionado

| O quadro diz | O que fazer |
|---|---|
| **Sem regra** | Clique em **Configurar automaticamente** ou adicione uma condição |
| **Sem tecla** | Defina uma tecla para o frasco no jogo, ou escolha uma aqui |
| **Desligado** | Marque **Usar este frasco** |
| **Precisa de permissão** | O frasco é perigoso. Permita só se você souber o que ele faz. |
| **Em espera** | Leia a linha no topo: cidade, digitando, outra janela, recém-chegado |
| **Poucas cargas**, **Aguardando**, **Ativo**, **Curando** | Normal. O frasco ainda não tem cargas ou não é necessário agora. |
| **Sem resposta** | O jogo não reagiu. Confira se a tecla é a mesma no jogo. |
| **Sem efeito** | Pressionado duas vezes sem efeito visível. Fica pausado até a próxima área. |
| **Sem dados** | O programa não consegue ler o frasco agora. Entre no jogo e espere um momento. |

**AutoPot → Registro** mostra os últimos 32 usos e desconexões com o motivo. **Copiar** copia tudo para o suporte.

<a name="auto-disconnect"></a>

### Autodesconexão

Quando o personagem está prestes a morrer, o AutoPot pode cortar a conexão do jogo. Você vai parar na tela de login.

1. Abra **AutoPot → Autodesconexão**.
2. Ligue **Desconectar automaticamente**. Vem desligada por padrão e só funciona enquanto o AutoPot está ligado.
3. Marque os limites que você precisa: **Vida abaixo de**, **Vida abaixo de, em pontos**, **Escudo de Energia abaixo de**, **Vida e Escudo juntos abaixo de**, **Perdido em um segundo**. **Vida abaixo de** vem marcada no início, em 25 %. Cada um pode disparar sozinho.
4. **Mas só se nenhum frasco de vida puder ajudar** faz a desconexão esperar enquanto um frasco de vida ainda tiver um uso.

Mantenha o limite abaixo do limite do seu frasco de emergência, para que o frasco tenha a chance dele primeiro.

Para desconectar à mão, defina uma tecla em **Configuração → Teclas de Atalho → AutoPot: desconectar agora**. Ela funciona mesmo com o AutoPot desligado, mas só enquanto o jogo está na frente e você não está digitando. **Teste: desconectar agora** realmente desconecta você. Os dois são recusados em cidades e esconderijos.

**O que ele não pode fazer**

- Um único golpe grande ainda pode matar você: um golpe que o servidor já contou não pode ser desfeito.
- Com uma conexão ruim, o personagem pode ficar no jogo alguns segundos a mais.
- Você perde a área e precisa de um portal para voltar.
- Não funciona quando o jogo está conectado por IPv6. O programa avisa.

Se o comércio estava rodando, ele continua parado depois de uma desconexão de emergência até você clicar em **Retomar**.

<a name="radar"></a>

## Radar

O radar desenha o traçado da área, monstros, baús, objetos de liga e rotas sobre o mapa do jogo. Ele faz parte do POE1Fixer e precisa de uma chave paga, do **Modo de compra** **Memória** e de um personagem no jogo.

- Ligar ou desligar: **Radar → Geral → Ativar radar** (ligado por padrão). Uma tecla pode ser definida em **Configuração → Teclas de Atalho → Alternar radar**.
- **Ocultar na cidade e no refúgio** vem ligado por padrão: ele não desenha nada ali.

| Configuração em **Geral** | O que faz | Padrão |
|---|---|---|
| **Desenhar no mapa grande** | Desenha no mapa completo | Ligado |
| **Desenhar no minimapa** | Desenha no minimapa do canto | Ligado |
| **Mostrar terreno caminhável** | O traçado da área; **Estilo** é **Contorno** ou **Preenchido** | Ligado, **Contorno** |
| **Desenhar caminhos** | Rotas a pé até as coisas que têm um caminho ligado; **Máximo de caminhos** limita a quantidade | Ligado, 6 |
| **Mostrar pontos de interesse** | Marca chefes, encontros e saídas que correspondem aos seus alvos | Ligado |
| **Ocultar monstros não selecionáveis**, **Ocultar monstros sem vida**, **Ocultar monstros de Legião inativos** | Mantém o mapa limpo | Ligado |
| **Desenhar apenas monstros perto de você** | Oculta monstros além do raio ao lado | Desligado |

**Painel independente** é uma janela de mapa separada do radar. Por padrão ela aparece **Quando o mapa não está disponível**; escolha **Sempre** ou **Desligado** para mudar isso.

Se os ícones ficarem ao lado dos ícones do próprio jogo, abra **Avançado: calibração do mapa** e mude a escala ou a posição. **Redefinir calibração** volta aos valores iniciais.

<a name="radar-icons"></a>

### Ícones

**Radar → Ícones** tem uma linha para cada tipo de objeto: monstros por raridade, baús, mecânicas de liga, NPCs, jogadores, objetos de missão, saídas e mais.

- **Mostrar** liga ou desliga o tipo.
- **Ícone**, **Tamanho** e **Cor** mudam a aparência dele.
- **Rótulo** escreve o nome ao lado.
- **Caminho** desenha uma rota até os mais próximos.

**Usar os ícones do jogo** (ligado por padrão) desenha mecânicas de liga e objetos de missão com as imagens do jogo. Desmarque para usar os ícones da tabela. **Definir todos os tamanhos para** com **Aplicar a todos** muda todos os tamanhos de uma vez.

<a name="radar-targets"></a>

### Alvos

Um alvo marca uma coisa específica: um monstro, um objeto ou uma parte do mapa.

1. Abra **Radar → Alvos** perto da coisa que você quer marcar.
2. Encontre-a na lista "Por perto" e clique em +. Você também pode clicar no + acima e digitar você mesmo o **Padrão de caminho**.
3. Dê a ele um nome, um ícone e uma cor. Marque **Desenhar um caminho** para ter uma rota até ele.
4. Em **Aplica-se em**, escolha **Todas as áreas**, **Área atual** ou outra área.

**Ignorar (ocultar em vez de marcar)** esconde a coisa. Desmarque **Ativado** para desligar um alvo sem apagá-lo.

<a name="quest-guide"></a>

### Guia de missões

O guia de missões conduz você pela campanha com rotas no mapa: vermelhas para a história, amarelas para objetivos secundários úteis (pontos de habilidade passiva, provas do Labirinto), cinzas para os que você pode pular.

- Ligar ou desligar: **Radar → Guia de missões → Ativar o guia de missões** (ligado por padrão). O radar precisa estar ligado.
- **Mostrar objetivos secundários úteis** vem ligado, **Mostrar objetivos dispensáveis** vem desligado.
- **Pular o que o registro de missões mostra como feito** lê o registro de missões do jogo e deixa de fora os objetivos concluídos.
- **Adivinhar saídas inexploradas** desenha rotas tracejadas até saídas desconhecidas até que a certa seja encontrada.
- **Destacar missões na lista do jogo** emoldura as missões no lado direito da tela com as mesmas cores. **Mostrar a ordem** as numera.
- **Máximo de caminhos do guia** é 3 por padrão.

O progresso é guardado para cada personagem. Se o guia mostrar o passo errado, use **Passo anterior** e **Próximo passo**. Para voltar antes de um objetivo que você já concluiu, desmarque antes **Pular o que o registro de missões mostra como feito**. **Redefinir o progresso deste personagem** começa de novo. **Esquecer saídas aprendidas** apaga as saídas que ele lembrava.

<a name="radar-status"></a>

### O radar não mostra nada

Abra **Radar → Status** e leia as linhas **Radar**, **Terreno** e **Mapa do jogo**.

| O que diz | O que fazer |
|---|---|
| "não está lendo (desligado)" | Marque **Ativar radar** |
| "não está lendo (fora do jogo)" | Entre no jogo com um personagem |
| "não está lendo (o modo de compra WGC não lê a memória do jogo)" | Coloque o **Modo de compra** em **Memória** |
| "pausado enquanto uma troca está em andamento" | Espere a compra ou o armazenamento terminar |
| "não disponível para esta versão do jogo" | Espere uma atualização do POE1Fixer. Até lá, o radar usa o próprio painel. |
| "dados da área não reconhecidos (jogo atualizado?)" | Espere uma atualização do POE1Fixer |
| Tudo é lido, mas você não vê nada | Você pode estar em uma cidade ou esconderijo com **Ocultar na cidade e no refúgio** ligado, ou as duas opções de mapa estão desligadas |

<a name="smoother"></a>

## Suavizador

O Suavizador altera arquivos do jogo no seu disco: menos efeitos, mais FPS, outras cores. Alterar arquivos do jogo é uma decisão sua e um risco seu. Não prometemos que algum patch seja seguro para a sua conta.

Para aplicar patches:

1. Depois de uma atualização do jogo, inicie o jogo uma vez, para que a atualização termine. Depois feche o Path of Exile.
2. Abra **Suavizador**. Em **Arquivos de jogo**, clique em **Pasta...** e escolha a pasta do jogo, ou em **Arquivo...** e escolha `Content.ggpk` (jogo standalone) ou `_.index.bin` na pasta `Bundles2` (Steam). O jogo standalone não tem `_.index.bin`.
3. Marque os patches. A engrenagem ao lado de um patch abre as opções dele.
4. Clique em **Aplicar Patches Selecionados** e espere até aparecer **Concluído**. Um backup é feito antes, quando os arquivos estão sem patches.
5. Inicie o jogo.

Para voltar atrás:

1. Feche o jogo.
2. Clique em **Reverter Alterações**. Isso devolve os arquivos originais a partir do backup.

Aplicar acrescenta patches e nunca remove nenhum. Para tirar um único patch, clique antes em **Reverter Alterações**, depois marque os patches que quer manter e clique em **Aplicar Patches Selecionados**.

Uma atualização do jogo pode remover os patches. Aplique-os de novo nesse caso. O programa recusa um backup que não serve para a nova versão do jogo.

**Excluir backup** apaga o original salvo. Sem ele, **Reverter Alterações** não consegue desfazer patches, então não clique nisso enquanto houver patches aplicados.

<a name="smoother-patches"></a>

### O que cada patch faz

| Patch | Efeito |
|---|---|
| **Coloração de Mods** | Colore nomes e modificadores no jogo como você escolher |
| **Desbloqueio de Zoom** | Deixa a câmera se afastar mais; o controle deslizante ao lado define o quanto |
| **Revelar Mapa** | Remove a névoa de guerra do minimapa; a engrenagem dele define as cores |
| **Remoção de Efeitos (Epk)** | Remove arquivos de efeitos para menos poluição visual e mais FPS |
| **Remover Neblina** | Remove a neblina |
| **Remover Partículas de Amb.** | Remove poeira, cinzas e outras partículas flutuantes |
| **Remover Sombras** | Desliga as sombras |
| **Remover Iluminação** | Deixa a luz plana e uniforme |
| **Remover cadáveres** | Os corpos mortos não são desenhados |
| **Remover Neblina de Delirium** | Remove a neblina do Delirium |
| **Remova todas as partículas** | Remove quase todas as partículas |
| **Filtrar Efeitos de Habilidade** | Remove os efeitos das habilidades que você escolher |
| **Desativar Mundo 3D (Tela Preta)** | Desenha só a interface, para o maior FPS possível |
| **Mostrar barra de HP** | Os monstros sempre mostram a barra de vida |

**Coloração de Mods** e **Filtrar Efeitos de Habilidade** precisam ler as listas do jogo uma vez: clique em **Carregar dados do jogo** com o jogo fechado. Todos os patches ficam desligados até você marcá-los.

**Desativar Mundo 3D (Tela Preta)** esconde mais do que você quer? A engrenagem dele lista os tipos de arquivo que ele esvazia, e no início todos estão marcados. Desmarque `.dds` para manter as imagens da interface, `.wav` e `.ogg` para manter o som. Depois clique em **Reverter Alterações** e aplique de novo.

<a name="smoother-problems"></a>

### Problemas com o Suavizador

| O que você vê | O que fazer |
|---|---|
| "O jogo está rodando" | Feche o jogo por completo e tente de novo |
| "Content.ggpk / Bundles2\_.index.bin não encontrado nessa pasta" | Escolha a pasta onde o jogo está instalado |
| "Jogo errado?" | Você escolheu Path of Exile 2. Escolha a pasta do Path of Exile 1. |
| O jogo baixa os arquivos de novo depois de cada aplicação | Feche o jogo, repare os arquivos do jogo (abaixo), inicie o jogo uma vez, feche e aplique de novo. Se continuar, instale o jogo novamente. |
| O filtro de itens não carrega depois da **Coloração de Mods** | O filtro procura nomes de itens que você mudou. Tire os itens coloridos da **Coloração de Mods** e mantenha as cores dos modificadores. Clique em **Reverter Alterações** e aplique de novo. |
| Nada mudou no jogo | Confira se a pasta escolhida é a do jogo que você inicia e se os patches estavam marcados. Uma atualização do jogo os remove: aplique de novo. |
| "Nenhum backup foi criado" | Os arquivos já têm patches. Repare os arquivos do jogo (abaixo) e depois clique em **Criar backup**. |
| **Reverter Alterações** é recusado, ou o jogo não inicia | Repare os arquivos do jogo |

Para reparar os arquivos do jogo:

- Steam: clique com o botão direito no jogo, Propriedades, Arquivos instalados, Verificar integridade dos arquivos do jogo.
- Epic: use a opção Verificar no launcher.
- Jogo standalone: execute o `PackCheck.exe` da pasta do jogo e depois inicie o jogo, para que ele repare o que foi encontrado.

<a name="limited-user"></a>

## Usuário limitado

Esta aba inicia o Path of Exile em uma conta separada do Windows que não tem acesso à pasta do POE1Fixer, então o jogo não consegue analisar os seus outros programas. A própria página tem o título **Usuário Limitado**. Recomendamos se você usa o programa sem trocas. É uma precaução a mais, não uma promessa, e não ajuda contra um banimento por trocas automáticas.

1. Coloque o POE1Fixer em uma pasta própria. Ela não pode ser a raiz de uma unidade, uma pasta do Windows, a Área de Trabalho, Downloads ou Documentos, e o jogo não pode estar dentro dela.
2. Abra **Usuário limitado**, clique em **Criar Novo** e digite um **Nome de Usuário** e uma **Senha** duas vezes.
3. Escolha a conta em **Selecionar Usuário**.
4. Clique em **Procurar** e escolha o arquivo do jogo. Para a Steam, escolha `steam.exe` e antes feche a Steam por completo (ícone na bandeja, Sair).
5. Clique em **Iniciar Jogo**.

**Selecionar Usuário** lista apenas as contas criadas aqui. A sua própria conta do Windows não está nela, por isso a lista começa vazia.

A linha **Processo de jogo detectado:** diz se o jogo em execução usa a conta restrita. A linha **Última inicialização:** explica um início que falhou.

Para deixar de usar, inicie o jogo do jeito habitual. **Excluir** remove a conta que você escolheu; a pasta de perfil dela continua no disco. **Gerenciar Todos** lista as contas do Windows. Não exclua contas que você não criou.

Se **Iniciar Jogo** disser que a pasta não serve, mova o POE1Fixer ou o jogo como a mensagem pedir.

<a name="plugins"></a>

## Plugins

Plugins acrescentam funções ao POE1Fixer. Os plugins do POE2Fixer não funcionam aqui.

1. Abra **Plugins → Catálogo** e clique em **Instalar** no plugin que você quer. Ele inicia na hora.
2. Abra **Plugins → Instalados**, escolha-o e configure em **Configurações do plugin**.

| Controle | O que faz |
|---|---|
| **Executar plugins** | Liga ou desliga todos os plugins |
| **Ativar** | Liga ou desliga um plugin |
| **Permitir entrada** | Deixa o plugin pressionar teclas e clicar no jogo. Desligado até você marcar. |
| **Reiniciar** | Inicia o plugin de novo, também depois de erros repetidos |
| "Atualizar para …", **Reparar** | Instala uma versão nova ou uma cópia limpa; as suas configurações são mantidas |
| **Remover** | Apaga o plugin; as configurações dele são mantidas |
| **Verificar de novo**, **Abrir pasta de plugins** | Para plugins que você mesmo colocou na pasta |

Um plugin é um programa de outro autor. Instale apenas plugins de autores em quem você confia.

Se um plugin não funcionar, abra o **Log recente** dele. "Parado após erros" significa que ele falhou várias vezes: clique em **Reiniciar** e depois procure uma atualização.

Para escrever o seu próprio plugin, comece pelo plugin "SDK Example" do catálogo.

<a name="passive-tree-planner"></a>

### Passive Tree Planner

Este plugin mostra uma build do Path of Building sobre a própria árvore passiva do jogo.

1. Instale o "Passive Tree Planner" em **Plugins → Catálogo**.
2. Abra as **Configurações do plugin** dele e a página "Builds". Cole um código de exportação do Path of Building, um link do pobb.in, pastebin.com ou poe.ninja, ou um link de árvore passiva do pathofexile.com. Clique em "Import".
3. Abra a árvore passiva no jogo.

O que você vê: anéis verdes são pontos a pegar, os números indicam a ordem, anéis vermelhos são pontos a reembolsar, anéis laranja são maestrias com um efeito diferente do da build.

- Uma build com várias árvores acompanha o seu nível enquanto "Automatic" e "Follow my level" estiverem ligados. Clique em uma árvore na tabela para escolhê-la você mesmo.
- Nada é desenhado enquanto a árvore passiva está fechada.
- Pontos de joias de cluster não são mostrados. Pontos que você planejou mas não aplicou não contam.
- "The tree data does not match the game" depois de um patch: clique em "Update tree data" na página "Status".

Para desligá-lo, desmarque **Ativar**.

<a name="configuration"></a>

## Configuração

Abra **Configuração → Geral**.

- **Idioma**: inglês, alemão, espanhol, francês, japonês, coreano, português (Brasil), russo ou tailandês. A mudança vale na hora.
- **Tema**: as cores do programa.
- **Escala de interface**: de 80 a 200 %. **Redefinir** volta a 100 %.

<a name="hotkeys"></a>

### Teclas de atalho

Abra **Configuração → Teclas de Atalho**.

| Ação | Padrão |
|---|---|
| **Pare todas as negociações** | F12 |
| **Mostrar/ocultar janela do programa** | Insert |
| **Alternar radar** | não definida |
| **Alternar AutoPot** | não definida |
| **AutoPot: desconectar agora** | não definida |

Clique na tecla e pressione uma nova; segure Ctrl, Shift ou Alt para uma combinação. Esc cancela. O x ao lado da tecla a apaga. Só teclas do teclado funcionam. Uma tecla faz uma única coisa: se você der uma tecla já usada a outra ação, a primeira ação a perde.

As teclas funcionam em qualquer lugar do Windows, não só no jogo. F12 no seu navegador também para o comércio.

Se você apagou a tecla da janela do programa, clique no ícone do POE1Fixer perto do relógio do Windows: isso mostra a janela de novo.

<a name="settings-files"></a>

### Configurações, outro PC, redefinição

Todas as configurações e pesquisas ficam na pasta `Configs` ao lado do programa. Uma atualização a mantém.

- **Outro PC ou uma pasta nova.** Feche o programa e copie a pasta `Configs` para a pasta nova do programa. Em outro PC, insira novamente a chave de licença e os cookies: eles são salvos apenas para um PC. Uma chave não é presa a um PC, mas roda em um PC por vez.
- **Começar do zero.** Feche o programa e renomeie a pasta `Configs`. A próxima inicialização usa as configurações padrão.

Nunca envie essa pasta a ninguém. Ela guarda a sua chave e os seus cookies salvos.

<a name="updates"></a>

### Atualizações

- **Configuração → Geral → Atualizações → Verifique se há atualizações** procura uma versão nova. Quando há uma, a versão na ponta direita da fileira de abas também vira um botão.
- Clique em **Atualizar**, espere o download e depois clique em **Instale e reinicie**. O programa reinicia; inicie as suas pesquisas de novo.
- **Verifique se há atualizações na inicialização** vem ligado por padrão. Desmarque para desligar a verificação.
- "Atualização necessária" significa que o programa não consegue entrar sem a versão nova.

Depois de uma atualização, recarregue também a extensão do navegador; veja [Atualize a extensão](POE1-Trade-Bridge-PT#update).

<a name="help"></a>

## Solução de problemas

| Problema | O que fazer |
|---|---|
| O programa não inicia ou fecha logo | Veja [O programa não inicia](#does-not-start) |
| A janela do programa sumiu | Pressione Insert, ou a tecla que você escolheu para **Mostrar/ocultar janela do programa**. Ou clique no ícone do POE1Fixer perto do relógio do Windows. |
| O ícone de tomada está vermelho | Inicie o jogo. Se ele estiver rodando, clique no ícone, clique em **Atualizar** e escolha o processo. |
| O ícone de tomada continua amarelo | Passe o mouse sobre ele e leia o motivo; veja [Conexão com o jogo](#game-connection) |
| Uma aba está bloqueada ou cinza | Veja [A janela principal](#main-window) |
| Nada é comprado | Veja [Nada é comprado](#nothing-is-bought) |
| A linha vermelha "Trade interrompido" | Veja [O comércio parou sozinho](#trade-stopped) |
| O AutoPot não pressiona | Veja [Por que um frasco não é pressionado](#autopot-tiles) |
| O radar está vazio | Veja [O radar não mostra nada](#radar-status) |
| Funcionava até um patch do jogo | Espere uma atualização do POE1Fixer. Enquanto isso, o comércio pode funcionar com o **Modo de compra** **WGC**. |

<a name="does-not-start"></a>

### O programa não inicia

1. Descompacte o arquivo inteiro em uma pasta nova. O programa não funciona de dentro do arquivo compactado.
2. Olhe o antivírus, o Windows Defender também. Se ele removeu um arquivo, adicione a pasta do programa às exceções dele e descompacte o arquivo novamente. O Defender pode voltar a se ligar sozinho.
3. Reinicie o PC e inicie o `POE1Fixer.exe`. Permita os direitos de administrador.
4. "O POE1Fixer não conseguiu iniciar os gráficos" significa: atualize o driver da placa de vídeo.

Se ele ainda fechar, informe ao suporte a sua versão do Windows, o antivírus e o texto exato da mensagem.

<a name="sign-in-problems"></a>

### Problemas de login

| Título da mensagem | O que fazer |
|---|---|
| "Nenhuma chave de licença inserida" | Cole a chave e depois clique em **Pago**. Sem chave, clique em **Grátis**. |
| "Esta chave de licença não é reconhecida" | Copie a chave novamente da sua compra, sem espaços |
| "Sua licença expirou" | Renove-a, ou clique em **Grátis** |
| "Esta chave de licença está congelada", "Esta chave de licença está bloqueada", "Chave desativada", "Este PC está bloqueado" | Fale com o suporte |
| "O relógio do seu PC está errado" | No Windows, abra Data e hora e ligue "Definir horário automaticamente" |
| "Sem conexão com o servidor" | A sua licença está normal. Verifique a internet, a VPN, o proxy e o firewall. |
| "O servidor não respondeu", "O servidor não conseguiu fazer login", "O serviço está temporariamente fora do ar" | Não há nada errado com a sua chave. Tente de novo em alguns minutos. |
| "Não foi possível configurar uma conexão segura", "A conexão não é confiável" | Desligue a verificação de HTTPS do antivírus, um proxy ou uma VPN para o POE1Fixer |
| "A versão gratuita está desativada" | Entre com uma chave, ou tente mais tarde |
| "É necessária uma atualização" | Instale a atualização oferecida |
| "A atualização oferecida não pôde ser verificada" | Baixe o POE1Fixer novamente em [poefixer.trade](https://poefixer.trade/download/latest?product=poe1) |
| "O servidor e POE1Fixer não concordaram" | Tente de novo daqui a pouco. Se continuar, baixe a versão mais recente. |
| "Esta chave está em uso em outro computador agora" | Uma chave roda um programa por vez, contando POE1Fixer e POE2Fixer juntos. A inicialização mais nova fecha a mais antiga. Feche o outro programa ou o do outro PC e inicie de novo. |
| "Não foi possível ler o ID de hardware deste PC" | Feche o programa, clique nele com o botão direito e escolha "Executar como administrador" |
| "Não foi possível iniciar o login", "O login foi recusado" | Tente de novo e reinicie o programa. Se continuar, envie ao suporte o código da mensagem. |

**Tente novamente** repete o login.

<a name="game-connection"></a>

### Conexão com o jogo

| O motivo no ícone de tomada | O que fazer |
|---|---|
| "esta versão do jogo ainda não é suportada" | O jogo recebeu um patch. Espere uma atualização do POE1Fixer. |
| "o Windows negou o acesso ao processo" | Inicie o POE1Fixer como administrador |
| "seus módulos ainda não podem ser lidos" | Normal por alguns segundos enquanto o jogo inicia |
| "o processo selecionado não é o jogo" | Clique no ícone e escolha **Automático (recomendado)** |
| "o processo foi encerrado" | Inicie o jogo de novo |

O ícone de tomada está verde, mas nada aparece no jogo: coloque o jogo em "Windowed Fullscreen" (tela cheia em janela) nas opções gráficas dele. Em tela cheia exclusiva nada pode ser desenhado por cima.

<a name="nothing-is-bought"></a>

### Nada é comprado

Verifique nesta ordem:

1. O ícone de tomada está verde e o personagem está dentro do jogo.
2. A pesquisa mostra **Monitorando**. Se ela mostra um tempo de espera, espere. Se está **Parado**, clique em play.
3. Não há a linha vermelha "Trade interrompido". Se houver, resolva o motivo e clique em **Retomar**. **Pausado** precisa de uma parada e um novo início; veja [A lista de pesquisas](#search-list).
4. Abra a pesquisa no navegador. Aparecem mesmo anúncios novos? Um item raro pode ficar horas sem aparecer.
5. A engrenagem da pesquisa: os **Filtros de Lucro** permitem a moeda e o preço.
6. **Comércio → Limites de gastos**: nenhuma regra mostra **ATINGIDO**.
7. A moeda está no inventário do personagem, não só no baú. O personagem tem ouro para as viagens e espaço livre, e joga na liga da pesquisa.
8. O navegador, ou os cookies, usam a mesma conta do jogo.
9. Abra os **Registros de comércio**. **Em demanda**, **Teleporte falhou** e **Compra falhou** em geral significam que outros compradores foram mais rápidos; isso é normal para itens baratos e populares. Nenhum registro significa que a pesquisa não encontrou nada ou não está conectada.

<a name="trade-stopped"></a>

### O comércio parou sozinho

Uma linha vermelha "Trade interrompido" informa o motivo. Resolva-o e depois clique em **Retomar** ao lado.

| Motivo | O que fazer |
|---|---|
| "restrição da conta (nível de personagem abaixo de 25)" | Negocie com um personagem de nível 25 ou mais |
| "Estoque cheio" | Libere espaço, adicione abas ou escolha **Use qualquer guia gratuita** |
| "Falha repetida ao guardar no estoque" | Confira se o baú está no esconderijo e se os nomes das abas em **Guias de stash alvo** ainda existem |
| "Falha no novo login" | Entre no jogo você mesmo |
| "Desconexão de emergência" | O AutoPot desconectou o personagem. Entre no jogo novamente. |
| "parada de segurança" | Leia as últimas linhas de **Logs do Sistema** para saber o motivo |

Uma janela "Conta errada" significa que o navegador ou os cookies são de uma conta diferente da do jogo. Entre no site de comércio com a mesma conta e inicie as pesquisas novamente.

<a name="trade-errors"></a>

### Erros do site de comércio

| Mensagem | O que fazer |
|---|---|
| "Cookie de sessão obrigatório", "O POESESSID está ausente" | Clique em **Abrir Configurações** e insira o POESESSID. Veja [Cookies de comércio](POE1-Trade-Cookies-PT). |
| "Sua sessão no site de comércio é inválida ou expirou" | Entre no site de comércio novamente e copie um POESESSID novo |
| "Aguardar: …s" em **Estado** (limite de requisições) | O site de comércio pede uma pausa. Espere o tempo acabar; as pesquisas continuam sozinhas. Rode menos pesquisas ao mesmo tempo: o site permite cerca de 20 pesquisas ao vivo por conta, e as pesquisas abertas no seu navegador também contam. |
| "Connection failed after 5 attempts" | A sessão provavelmente terminou. Entre no site de comércio novamente, copie um POESESSID novo e clique em play. |
| "Não foi possível adicionar", "Não foi salvo" | Cole o endereço de uma pesquisa do site de comércio do Path of Exile 1. Execute a pesquisa lá antes: aí o endereço contém `/trade/search/`, a liga e um código longo. Um link do Path of Exile 2 não serve. |
| "Este link está incompleto ou danificado" | Copie o endereço inteiro do navegador novamente e cole-o com o botão da caneta |
| "Longo demais" | Remova alguns filtros no site de comércio e copie o endereço de novo |
| HTTP 403 | Passe pela verificação do site no navegador e depois insira cookies novos |
| HTTP 404 | A pesquisa ou a liga não existe mais. Faça uma nova pesquisa. |
| "The trade site … could not be reached" | Verifique o site no navegador, depois o firewall, o antivírus e a VPN |
| "A extensão do navegador não está conectada", "Extensão Trade Bridge desatualizada" | Veja a [ajuda da Trade Bridge](POE1-Trade-Bridge-PT#help) |
| "A biblioteca do cliente TLS está ausente" | O antivírus pode ter removido um arquivo. Descompacte o POE1Fixer novamente. |

<a name="update-errors"></a>

### Erros de atualização

| Mensagem | O que fazer |
|---|---|
| "Não foi possível acessar o servidor de atualização" | Verifique a conexão e tente de novo |
| "O download está corrompido" | Tente de novo |
| "Não há espaço livre suficiente em disco" | Libere espaço no disco |
| "A atualização falhou e a versão anterior foi restaurada" | Você pode continuar. Tente mais tarde, ou baixe o programa em [poefixer.trade](https://poefixer.trade/download/latest?product=poe1). |
| "POE1Fixer.exe não pôde ser restaurado" | Renomeie `POE1Fixer.exe.bak` para `POE1Fixer.exe` |

<a name="ask-for-help"></a>

### Peça ajuda

O suporte responde no [Discord](https://discord.gg/ysg64jfG62). Escreva:

- que você usa o POE1Fixer, e a versão mostrada na ponta direita da fileira de abas;
- o que você fez, o que esperava e o que aconteceu;
- o texto exato da mensagem e a hora do problema.

No caso de uma compra, abra o registro em **Registros de comércio** e envie o resultado e as etapas dele. Para todo o resto, abra **Logs do Sistema**, clique em **Exportar** logo depois do problema e envie o arquivo quando o suporte pedir. **Tamanho do buffer** diz quantas linhas são guardadas.

Nunca envie a sua chave de licença, senhas, códigos de login, POESESSID ou outros cookies. Esconda-os nas capturas de tela.

<a name="tradenode"></a>

## TradeNode para POE1

O TradeNode é um serviço separado, com assinatura própria. Ele roda a sua conta do Path of Exile 1 para você: não precisa de programa, de jogo nem de computador ligado. Você o configura em um painel web.

Uma chave do POE1Fixer não inclui o TradeNode, e o TradeNode não inclui o POE1Fixer. Veja o [guia do TradeNode](TradeNode-PT).

[Voltar ao índice](#contents) · [Todos os idiomas](Home) · [Trade Bridge para o POE1Fixer](POE1-Trade-Bridge-PT) · [Cookies de comércio para o POE1Fixer](POE1-Trade-Cookies-PT)
