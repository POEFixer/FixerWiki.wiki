# Guia do usuário do POEFixer

[Todos os idiomas](Home) · [Trade Bridge](Trade-Bridge-PT) · [Cookies de comércio](Trade-Cookies-PT)

Escolha o que você quer fazer. Não é preciso ler o guia inteiro.

<a name="contents"></a>

| Quero… | Abrir |
|---|---|
| Configurar o POEFixer | [Início rápido](#quick-start) |
| Encontrar e comprar itens | [Comércio](#trade) |
| Negociar com o jogo fechado | [Packages](#packages) |
| Negociar no PoE 2 ou no PoE 1 com o computador desligado | [TradeNode](#tradenode) |
| Negociar moedas automaticamente | [Casa de Câmbio](#currency-exchange) |
| Ver mapas, rotas e recompensas | [Mapas e sobreposições](#maps) |
| Configurar frascos ou criação de itens | [Automação](#automation) |
| Adicionar plugins para saque, preços e mais | [Plugins](#plugins) |
| Mudar preços, idioma ou alertas | [Configurações](#settings) |
| Resolver um problema | [Ajuda](#help) |

Este guia é para Path of Exile 2; o serviço hospedado [TradeNode](#tradenode) também roda contas de Path of Exile 1. Algumas funções exigem uma licença específica. Os nomes em **negrito** são botões ou seções que você deve procurar no aplicativo.

<a name="quick-start"></a>

## Início rápido

1. Abra o POEFixer e instale a atualização oferecida. Enquanto houver uma disponível, a versão no extremo direito da fileira de abas é um botão de atualização.
2. Depois que você entra, o POEFixer baixa os dados do jogo de que precisa. Na primeira inicialização, o download é feito uma vez; uma faixa acima das abas mostra o progresso ([Dados do jogo](#game-data)).
3. Abra **Configuração → Configurações** para escolher o idioma do programa e ajustar o tamanho da interface. O POEFixer detecta o idioma do jogo sozinho ([Idioma do programa e do jogo](#languages)).
4. Para mapas, barras de vida e outras funções exibidas no jogo, inicie o PoE 2 e entre com seu personagem.
5. Pressione **Insert** para mostrar ou ocultar o menu do POEFixer, caso não tenha alterado essa tecla.
6. Ative a função desejada. Comece com as configurações padrão e ajuste apenas o que precisar.

Para negociar, escolha a opção adequada:

| Opção | O que precisa ficar aberto? | Guia |
|---|---|---|
| Comércio pela janela do jogo | POEFixer e o jogo | [Comércio](#trade) |
| Packages | POEFixer; também o navegador, se usar Trade Bridge | [Packages](#packages) |
| TradeNode hospedado (PoE 2 e PoE 1) | Nada: o serviço continua comprando depois que você fecha o painel e desliga o computador | [TradeNode](#tradenode) |

Antes de iniciar compras automáticas, abra **Atalhos** e atribua uma tecla para parar o comércio. Essa tecla não vem atribuída por padrão.

<a name="trade"></a>
<a name="3-trade"></a>
<a name="2-trade"></a>
<a name="2-trade-cookies"></a>
<a name="1-login-trade-browser"></a>

## Comércio

Há duas configurações de comércio em **Comércio → Configurações**:

- **Método de Escaneamento** define como as compras são feitas. Escolha **Memória (Modo Usuário)** para negociar com o PoE 2 aberto, ou **Pacotes (Snipe por pacotes)** para negociar com o jogo fechado.
- **Fonte de dados do trade** conecta ao site de comércio. **Extensão do navegador** usa o [Trade Bridge](Trade-Bridge-PT). **Integrado (tls-client)** usa [cookies de comércio](Trade-Cookies-PT).

O **Agente TLS remoto** é opcional e acessa o site por um agente configurado separadamente. Ele não é o serviço hospedado TradeNode.

### Inicie sua primeira busca

1. Configure o [Trade Bridge](Trade-Bridge-PT) ou os [cookies de comércio](Trade-Cookies-PT).
2. Abra o [site oficial de comércio do PoE 2](https://pathofexile2.com/trade) no navegador. Entre na conta que usará para negociar.
3. Escolha a liga correta. Defina os filtros do item e o preço que aceita pagar, depois faça a busca.
4. Copie o endereço completo da busca no navegador.
5. No POEFixer, abra **Comércio → Links** e clique em **+** acima das buscas. Cole o endereço, dê um nome claro à busca e pressione **Rastrear URL**.
6. Confira se o personagem tem moedas, ouro suficiente e espaço para as compras.
7. Inicie a busca pelo botão de reprodução. Confira o estado dela e os **Registros de comércio**.

Comece com uma busca bem específica. Adicione outras depois de verificar a primeira.

![Comércio → Links com um grupo de buscas e as buscas que ele contém](https://i.imgur.com/Rpub8NK.png)

### Live Search ou Manual Buy

- **Live Search** acompanha novos anúncios que correspondem à sua busca.
- **Compra manual** compra dos resultados já disponíveis. Use o carrinho ao lado da busca e escolha uma quantidade de itens ou **Comprar TODOS Listados**.

As duas opções podem comprar automaticamente depois de iniciadas. **Comprar TODOS Listados** pode comprar muitos itens; confira primeiro a busca e as moedas disponíveis.

Pare uma busca com seu botão de parada. Cada grupo tem seus próprios botões de iniciar e parar; veja [Grupos, ordem, exportação e importação](#trade-groups). Pare todas as buscas ao vivo antes de usar Manual Buy; aguarde o término de Manual Buy antes de iniciá-las novamente.

Abra as configurações de uma busca para ajustar os [filtros de moedas](#currency-filters) e as opções de compra. O registro dela mostra seus resultados; o botão de prancheta acima das buscas mostra o histórico geral.

![Registros de comércio com cada tentativa de compra e seu resultado](https://i.imgur.com/pF9GILJ.png)

<a name="currency-filters"></a>

### Filtros de moedas

O botão de engrenagem de uma busca abre **Configuração da Busca**. Seus **Filtros de Lucro** têm uma linha por moeda:

1. Clique em **Adicionar moeda** e escolha a moeda na lista da linha. A lista mostra todas as moedas em que o jogo define preços, com seu ícone. Uma moeda que outra linha já usa não é oferecida.
2. Defina **Mín** e **Máx**: o menor e o maior preço que você paga nessa moeda. 0 significa sem limite.
3. Marque **Aplicar** para usar a linha. O botão × remove a linha.

Enquanto alguma linha estiver marcada, a busca só compra itens com preço em uma moeda marcada dentro da faixa dessa linha. Sem linha marcada, compra a qualquer preço. Uma busca pode ter até 8 linhas de moedas.

![Janela Configuração da Busca com os Filtros de Lucro](https://i.imgur.com/FVWuORs.png)

<a name="trade-groups"></a>

### Grupos, ordem, exportação e importação

- Crie um grupo com o botão de pasta com mais acima das buscas. Um grupo novo entra no fim e mantém seu lugar; um grupo sem buscas continua lá até você excluí-lo.
- Arraste uma busca pela alça de pontos antes do nome: solte-a sobre outra busca para colocá-la naquele lugar, ou sobre o cabeçalho de um grupo para movê-la para esse grupo, mesmo recolhido ou vazio. Para tirar uma busca do grupo, solte-a sobre o cabeçalho **Desagrupado** no fim; se nenhuma busca estiver fora de grupo, uma faixa para isso aparece ali enquanto você arrasta. Arraste um grupo pela alça antes do cabeçalho para mudar a ordem dos grupos. A ordem é salva.
- O botão de controles deslizantes de um grupo (**Configurações do grupo**) o renomeia, o copia para a área de transferência com **Exportar grupo** ou o remove com **Excluir o grupo e suas pesquisas**: clique nesse botão duas vezes; após o primeiro clique ele mostra quantas buscas serão excluídas. As buscas do grupo em execução são paradas antes. Um nome que outro grupo já usa é recusado. Nas opções **Integrado (tls-client)** e **Agente TLS remoto**, **Configurações do grupo** também guarda o **POESESSID** próprio do grupo; veja [POESESSID de um grupo](Trade-Cookies-PT#group-poesessid). Com vários agentes TLS remotos, **Configurações do grupo** também escolhe o **Agente** do grupo; veja [Vários agentes](Trade-Bridge-PT#several-agents). Na opção **Integrado (tls-client)**, **Conectar por** em **Configurações do grupo** escolhe um endereço deste PC para as buscas ao vivo e o carregamento de anúncios do grupo (útil com várias conexões de rede ou um segundo IP); as compras sempre usam a conexão habitual. Se esse endereço deixar de existir, as buscas do grupo param e mostram **Endereço ausente** em vez de usar outro endereço.
- O botão de exportar acima das buscas (**Exportar todos os grupos e pesquisas**) copia todos os grupos e buscas para a área de transferência. O botão de importar (**Importar pesquisas**) abre uma janela: cole ali esse texto (Ctrl+V ou **Colar da área de transferência**), confira a prévia de grupos, buscas a adicionar e entradas ignoradas e clique em **Importar**.
- A importação soma ao que você já tem: um grupo com o mesmo nome recebe as buscas novas, grupos novos vão para o fim, e buscas que você já tem ou endereços que não são buscas do site de comércio do PoE 2 são ignorados. As buscas importadas não são iniciadas. POESESSID, estado de execução e estatísticas nunca fazem parte do texto. O painel do TradeNode importa o mesmo texto, mas só os endereços de pathofexile2.com (os antigos de www.pathofexile.com também são aceitos). A janela de importação recebe texto colado: para trazer um arquivo salvo pelo painel do TradeNode, abra-o em um editor de texto e copie o texto dele.
- Clique com o botão direito no nome de uma busca e escolha um grupo em **Mover para grupo** para movê-la sem arrastar.

<a name="auto-stash"></a>

### Guarde as compras automaticamente

Abra as configurações de Auto-Stash em **Comércio → Configurações**.

1. Ative **Auto-Stash**.
2. Em **Armazenar em**, escolha seu baú ou o baú da guilda.
3. Adicione os nomes das abas de destino na ordem em que deseja usá-las.
4. Escolha a ocupação do inventário que deve iniciar o depósito.
5. Marque as células cujo conteúdo deve ser mantido. Itens em células protegidas não são depositados.
6. Para reabastecer moedas, escolha **Repor moeda de**, adicione as abas de origem e configure as células de moedas.
7. Escolha o que fazer quando as abas de destino estiverem cheias: parar ou usar outra aba adequada.

O depósito e o reabastecimento podem usar baús diferentes. Cada baú tem sua própria lista de abas. Essas opções também funcionam em Packages.

As quatro colunas da direita do inventário ficam reservadas para novas compras. Você pode proteger até 40 células à esquerda. A porcentagem de ocupação considera o espaço deixado para compras.

![Comércio → Configurações com Auto-Stash, células protegidas do inventário e reabastecimento de moedas](https://i.imgur.com/GdIktzq.png)

Ao negociar pela janela do jogo, deixe o baú escolhido acessível no seu refúgio. Se usar o baú da guilda, coloque-o lá também. Se o depósito parar, confira os nomes das abas, o espaço livre e o acesso ao baú.

<a name="spend-limit"></a>
<a name="4-spend-limit"></a>

### Limite os gastos

Abra **Comércio → Limite de gastos**.

Crie uma regra, escolha a moeda e o limite e aplique-a às buscas desejadas. Confira o total atual da regra antes de começar. Use a opção de zerar somente quando quiser reiniciar a contagem.

Uma compra já em andamento pode terminar antes de a busca pausar pelo limite. Defina também o filtro de preço de cada busca e deixe uma margem para essa compra.

[Voltar ao índice](#contents)

<a name="currency-exchange"></a>

### Negociar na Casa de Câmbio

Abra **Comércio → Casa de Câmbio**. O POEFixer coloca ordens de compra e venda na Casa de Câmbio do jogo sozinho, entre as compras ou por conta própria, coleta o que terminou e guarda no baú.

A Casa de Câmbio funciona em Memory e em Packages. Em Memory ela clica na janela real do câmbio, então espera o personagem estar em um esconderijo, o jogo ser a janela ativa e você ficar 10 segundos sem tocar no mouse e no teclado, e cede a qualquer compra; a página diz o que ela está esperando. Uma chave Standard vê a página bloqueada com Packages selecionado. O personagem precisa estar em um esconderijo com um NPC de câmbio.

1. Abra **Regras** e clique em **Adicionar regra**. Escolha **Venda**, **Compra** ou **Revenda**, o item, pelo que trocar e a quantidade.
2. Defina o preço: **Preço exato** ou **Porcentagem do mercado**. Uma revenda primeiro compra e depois vende o que recebeu com a margem definida.
3. Opcional: limite a quantidade por dia e, em **Quando**, adicione janelas de horário com dias e horas. Uma janela pode ter preço próprio.
4. A linha abaixo do editor mostra a ordem que a regra colocará ou o que há de errado. Clique em **Salvar**.
5. Com **Iniciar junto com o comércio**, o câmbio roda enquanto o comércio roda, desde que uma regra esteja ligada. Clique em **Iniciar sem comércio** para rodá-lo sozinho.

**Opções** reúne a verificação do mercado (a cada 5 minutos por padrão), a reserva de ouro e o limite diário, os espaços livres, a coleta e a lista de abas do baú. Ordens nunca levam o ouro abaixo da sua reserva nem do mínimo de comércio mais 50.000. Uma aba cheia gera uma notificação e a próxima assume. Com pouco espaço, o câmbio coleta em várias viagens e não mexe nas células protegidas.

**Ordens** mostra cada ordem com sua execução e um botão de fechar ou coletar. Fechar perde a taxa em ouro. **Agenda** mostra a semana de relance e **Histórico** mostra o que aconteceu, com os totais de hoje e da semana. Para escolher quais eventos notificam você, abra **Configuração → Notificações**.

[Voltar ao índice](#contents)

<a name="packages"></a>

## Packages: negocie com o jogo fechado

Packages conecta seu personagem pelo POEFixer. Você pode fechar o jogo, mas **o POEFixer precisa continuar aberto**. Se usar Trade Bridge, mantenha o navegador aberto também.

### Entre na conta

1. Pare as buscas ativas e abra **Comércio → Configurações**.
2. Escolha **Pacotes (Snipe por pacotes)** como método de escaneamento.
3. Preencha **E-mail da conta** e **Senha**. Use a mesma conta do jogo em que entrou no site de comércio.
4. Ative **Lembrar neste computador** se quiser guardar os dados para usar depois.
5. Pressione **Entrar**. Se solicitado, digite o código recebido por e-mail e pressione **Enviar**.
6. Se a lista de personagens aparecer, escolha o seu com **Jogar**.
7. Aguarde **personagem online - pronto para negociar** e inicie uma busca em **Comércio → Links**.

A conexão com o site de comércio continua necessária. Entrar em Packages não substitui o [Trade Bridge](Trade-Bridge-PT) nem os [cookies de comércio](Trade-Cookies-PT).

Só uma sessão do jogo pode usar a conta de cada vez. Antes de jogar nessa conta pelo cliente normal, pare o comércio e pressione **Desconectar** em Packages.

### Mantenha o comércio funcionando

- **Reconexão automática** pode entrar novamente após uma desconexão. Pedidos de código por e-mail ou seleção de personagem ainda precisam da sua atenção.
- **Renovar a instância do esconderijo (após o login e a cada hora)** (em **Reconexão automática**, ativado por padrão): após cada login, o personagem passa uma vez para uma nova instância do próprio esconderijo antes de qualquer compra, então as compras começam de um servidor de jogo próximo ao gateway de login. Depois, a cada hora, enquanto o personagem espera no próprio esconderijo, ele passa de novo para uma nova cópia do esconderijo até que a cópia esteja em outro servidor de jogo (no máximo 10 tentativas). A renovação de hora em hora espera um momento tranquilo e nunca manda o personagem para casa por isso. Enquanto isso, as buscas ao vivo ficam pausadas e as compras aguardam alguns segundos. Um personagem que entra fora do esconderijo fica onde está.
- **Ouro mínimo** para Packet Trade e desconecta a conta quando o ouro está baixo. Reponha o ouro do personagem antes de entrar novamente.
- **Waiting for gold balance** significa que o POEFixer está aguardando o saldo atual. Espere terminar; isso não significa que o ouro está em zero.
- **Auto-Stash** e reabastecimento de moedas funcionam sem a janela do jogo. Configure-os como explicado [acima](#auto-stash).
- Com o **Auto-Stash** desligado, o Packet Trade para quando o inventário não tem espaço para o item que está sendo comprado. Esse item não é comprado e nenhuma moeda é gasta com ele. O POEFixer mostra a notificação **Sem espaço para o item: trade interrompido**; se o evento **Comércio interrompido** estiver ativo, Discord ou Telegram também avisam. Libere espaço no inventário dentro do jogo (ou ative o **Auto-Stash**) e depois pressione **Retomar** em **Comércio → Links**.
- Se a área do vendedor ainda não for compatível, a compra pode ser ignorada. Confira o registro do item e tente outros anúncios.

Estar online indica que o personagem está conectado. O registro de compras mostra se o item foi realmente comprado.

<a name="tradenode"></a>

## TradeNode: negocie com o computador desligado

O TradeNode continua comprando para você nos nossos servidores, no Path of Exile 2 e no Path of Exile 1 (chamados de **POE2** e **POE1** no painel e daqui em diante). Nos dois jogos, as compras de vendedores distantes são feitas por um servidor regional perto do vendedor, onde houver um, e por isso são muito rápidas ([como funciona](#tradenode-regional)). Você controla tudo pelo painel web, em qualquer navegador. Não há nada para instalar nem cliente do jogo para rodar: depois de iniciar suas buscas, você pode fechar o painel e desligar o computador. O POEFixer do computador também não precisa estar aberto.

<a name="tradenode-features"></a>

### O que o TradeNode faz

- Conecta sua conta do jogo nos nossos servidores e mantém o personagem online.
- Acompanha suas buscas ao vivo do site oficial de comércio e tenta comprar cada anúncio novo assim que ele aparece: o personagem viaja até o vendedor e compra o item sozinho.
- Compra de vendedores distantes por um servidor regional perto deles, onde houver um, e assim a compra chega ao vendedor muito antes ([como funciona](#tradenode-regional)).
- Mantém até 180 buscas por conta do jogo, em até 100 grupos com nome; 20 buscas rodam ao mesmo tempo em cada endereço IP e com cada POESESSID, e mais com [IPs adicionais](#tradenode-ips) que você compra e POESESSIDs próprios dos grupos. Um grupo pode usar seu próprio POESESSID, e uma busca pode ter um filtro de moedas.
- Guarda as compras com o **Auto-stash**: deposita-as nas abas do baú que você indicar, no seu próprio baú ou no baú da guilda, preserva as células da mochila que você proteger e reabastece as moedas nelas.
- Pode usar o **Force Teleport** para chegar ao vendedor mesmo quando outro comprador já está comprando o item.
- Funciona com os serviços opcionais que você compra em **Billing** (helpers pessoais, vagas de Super Helper e IPs adicionais) nos dois jogos.
- Para o comércio quando o ouro cai abaixo do seu **Minimum gold**.
- Registra cada tentativa de compra em **Trade Logs**, com o item, o preço, o vendedor, o resultado e o tempo de cada etapa, guardados por 15 dias.
- Resume suas compras do jogo selecionado nos últimos 15 dias em **Purchase statistics**, na página **Overview**: totais, onde você compra, por onde suas compras passaram, seus helpers pessoais e vagas de Super Helper, quanto você gastou e sua atividade por dia.
- Avisa sobre compras, compras que falharam, pedidos de login, logins agendados que falharam e paradas no Discord, no Telegram ou em um pop-up no painel.
- Reconecta a conta sozinho depois que a sessão cai, quando a senha está salva.
- Faz suas contas salvas de um mesmo jogo se revezarem sozinhas nos horários que você define para cada dia ([agenda](#tradenode-schedule)).

![Purchase statistics do TradeNode com os totais e as compras por cidade do vendedor](https://i.imgur.com/Ur6KgT3.png)

Cada jogo tem sua própria assinatura, e você pode salvar até 10 contas do jogo para cada jogo ([assinaturas](#tradenode-subscriptions)). Uma assinatura roda uma conta do jogo de cada vez, de qualquer um dos dois jogos; com uma assinatura para cada jogo, uma conta POE2 e uma POE1 rodam ao mesmo tempo.

Onde os dois jogos diferem:

| Função | POE2 | POE1 |
|---|---|---|
| **Game realm** | Qualquer um da lista do painel; **Texas (US)** está marcado como **Best** | **Texas (US)** |
| Anunciar na sua loja os itens comprados | Sim | Não |
| Visualizador **Show stash** | Sim | Não |
| Seção **Currency Exchange** | Sim | Não |

<a name="tradenode-regional"></a>

### Compras muito rápidas de vendedores distantes

A velocidade de compra é a prioridade número um do TradeNode. As ordens da Casa de Câmbio e os pedidos do **Show stash** rodam nos intervalos entre as compras, e a compra passa na frente.

Comprar um item é uma curta troca de mensagens com o servidor de jogo que hospeda o esconderijo do vendedor: o pedido de viagem, o carregamento do esconderijo, a abertura da janela do vendedor e a compra. Cada etapa espera a resposta desse servidor de jogo. Quando o vendedor joga em um servidor de jogo de outro continente, cada etapa demora mais, e um comprador mais perto desse servidor pode chegar primeiro.

O TradeNode resolve isso para você, nos dois jogos. Além do servidor da própria conta, o TradeNode mantém servidores regionais em outras partes do mundo. Quando o servidor de jogo do vendedor está longe e há um servidor regional livre perto dele, o TradeNode faz a compra a partir dali, perto do vendedor, e assim ela costuma chegar ao vendedor muito antes. Você não precisa apertar nem escolher nada, e isso está incluído na sua assinatura.

- Cada servidor regional compartilhado faz várias compras ao mesmo tempo, em cada jogo. Quando todas as vagas dele estão ocupadas, ou não há servidor regional perto do vendedor, a compra é feita do jeito normal, pelo servidor da própria conta.
- Quando o vendedor está perto do servidor da sua conta, a compra é feita diretamente. Uma compra de um servidor de jogo que o TradeNode ainda não conhece pode ser feita diretamente na primeira vez; o TradeNode aprende esse servidor, e as compras seguintes nesse servidor podem usar um servidor regional.
- Uma compra regional interrompida cujo resultado é incerto não é repetida automaticamente, para que o mesmo item não seja comprado duas vezes por engano.
- Quando a conta entra no jogo já no esconderijo, o personagem normalmente passa primeiro para uma nova cópia desse esconderijo no reino em que entrou, para que as compras comecem de um servidor de jogo perto desse reino.

Para as compras mais rápidas:

- Mantenha o **Game realm** em **Texas (US)**, marcado como **Best**. O painel pede confirmação para um reino fora dos EUA, porque a velocidade de compra cai bastante ali.

Para ver como foi uma compra, abra **Trade Logs**. Cada linha mostra a cidade do vendedor com a bandeira dela, ou um traço quando ela não é conhecida. Embaixo aparece por onde a compra passou: **Helper** (um servidor regional compartilhado), **Your helper** (o seu helper), **Your helper slot** (a sua vaga de Super Helper) ou **Node** (o servidor em que a sua conta roda), com a cidade e a bandeira desse servidor quando são conhecidas. Um traço ali significa que a tentativa terminou antes de o local da compra ser escolhido. Cada linha mostra o tempo total; abra uma linha para ver o tempo de cada etapa em **Purchase cycle**. Cada busca também mostra seu tempo médio de compra. Para incluir a cidade do helper e a cidade do vendedor nas mensagens de compra, marque **Helper region** e **Purchase region** em **Notifications → Message contents**.

**Billing** começa com **Optional services**, seguido de **Subscription**, **Balance**, **Licence keys**, **Billing history** e **Orders**. **Trade** lembra que você pode comprar mais helpers ali, e o **?** dele explica o que os helpers fazem. **Optional services** oferece esses serviços para contas POE2 e POE1 nas abas **Main Node**, **Service 1**, **Service 2** e **Super Helpers**, e lista os locais oferecidos no momento:

- **Service 1** e **Service 2**: um **Personal helper** em uma cidade que você escolhe; essas duas abas não vendem mais nada. Ele acompanha a alocação real das suas contas e pode ajudar com vendedores distantes; na cidade dele, suas compras passam por ele no lugar dos servidores regionais compartilhados, nos dois jogos, enquanto ele estiver ligado. O desempenho varia e não garante uma compra. O prazo de 30 dias começa quando ele fica pronto. Para trocar um helper, compre um novo na mesma cidade com **Replace my helper**: o novo helper é configurado e verificado primeiro, e só depois o antigo é removido. Você paga o preço integral do novo helper, nada é reembolsado pelo tempo que sobrar do antigo, e se o novo helper não puder ser configurado, o antigo continua.
- **Super Helpers** (marcado como **Best speed**): uma vaga paga em um helper compartilhado rápido em uma cidade, além dos servidores regionais da sua assinatura, enquanto houver vagas à venda. Atende igualmente às suas contas POE2 e POE1, começa quando é paga e dura 30 dias. Quando o helper compartilhado está ocupado, as compras seguem o caminho normal.
- **Main Node**: IPs adicionais no servidor compartilhado. Cada IP adicional é só seu e permite rodar mais 20 buscas ao mesmo tempo em um grupo de buscas que também tenha seu próprio POESESSID ([IPs adicionais](#tradenode-ips)).

**Helpers**, no menu do painel, mostra os helpers pessoais e as vagas de Super Helper que você tem e o estado da configuração de cada um. Eles atendem igualmente às suas contas POE2 e POE1, ao lado dos servidores regionais compartilhados incluídos na assinatura. Um IP adicional atende ao jogo que você define para ele.

Cada helper pessoal e cada vaga de Super Helper tem ali uma chave: **Use this helper for my purchases** (**Use this slot for my purchases** em uma vaga). Desmarque para deixar de usar esse helper por um tempo: suas compras na cidade dele passam a ser feitas como seriam sem ele, por um servidor regional compartilhado, onde houver, e o prazo pago dele continua correndo. Marque de novo quando quiser; a mudança leva cerca de um minuto. Para comparar, abra **Trade Logs**: uma compra feita pelo seu helper aparece como **Your helper**, uma compra feita por um servidor regional compartilhado aparece como **Helper**, e cada linha mostra o seu tempo.

<a name="tradenode-easy"></a>

### Fácil de usar

- **Nada para instalar.** Abra o painel em qualquer navegador. O TradeNode continua comprando com o computador desligado.
- **Login guiado.** Quando o jogo manda um código por e-mail, o painel pede esse código; quando o jogo pede um personagem, o painel lista seus personagens para você escolher.
- **Alocação automática.** O TradeNode escolhe o servidor em que sua conta roda; o cartão da conta mostra a região.
- **Salva sozinho.** As configurações de Trade, Auto-stash e (POE2) Currency Exchange são salvas automaticamente, e as mudanças do Auto-stash valem sem parar e iniciar a conta. Só adicionar, remover e limpar esperam você apertar o botão.
- **Painel ao vivo.** Os estados das contas e das buscas e os contadores se atualizam conforme as coisas acontecem, cada um com um motivo curto. **Recent activity** em **Game accounts** lista o que aconteceu, com as abas **Session**, **Trade** e **System**.
- **Traga suas buscas.** **Import searches** aceita o texto que o botão **Exportar todos os grupos e pesquisas** do POEFixer copia (buscas do POE2) ou um arquivo exportado do painel.
- **Reconecta sozinho.** Com a senha salva, a conta entra de novo sozinha depois que a sessão cai; **Automatic re-sign-in** no cartão da conta define quantas tentativas ela faz e quanto tempo espera entre elas.
- **Notificações.** Discord, Telegram ou um pop-up no painel, com as linhas de mensagem que você escolher e um **Purchase summary** a cada poucas horas.
- **Veja o que mudou.** **Changelog**, o último item do menu do painel, lista o que mudou no serviço. As atualizações do TradeNode também são publicadas no canal changelog do nosso servidor do Discord.
- **Jogue você mesmo quando quiser.** Pressione **Stop & release** para assumir a conta do jogo; suas buscas ao vivo esperam como **Paused**. Pressione **Start** quando terminar: se o TradeNode voltar a ter a conta no jogo em até 10 minutos, elas continuam; senão, são desligadas e você as inicia de novo.
- **Os dois jogos.** Com uma assinatura para cada jogo, uma conta POE2 e uma POE1 rodam ao mesmo tempo. Com uma assinatura só, pressione **Stop & release**, escolha o outro jogo em **TradeNode game** e pressione **Start**; a assinatura troca de jogo sozinha.

### Configure uma conta

1. No painel, abra **Billing**. Em **Subscription**, pressione **Buy 30 days for POE2** ou **Buy 30 days for POE1** na linha do seu jogo, ou resgate um código em **Redeem a voucher** ([como](#tradenode-subscriptions)). Se você recarregou seu **Balance** e ele cobre o preço, pode pressionar **Pay … from balance** nessa mesma linha em vez disso.
2. Na página **Overview**, em **TradeNode game**, pressione **POE2** ou **POE1**. O selo ao lado do título da página mostra o jogo escolhido; **Game accounts** e **Trade** passam a mostrar a conta desse jogo.
3. Abra **Game accounts**. Em **Add a game account**, digite um **Name**, o **Game account email** e a **Game account password**.
4. Escolha o **Game realm**, o gateway de login do jogo; o servidor em que sua conta roda é atribuído para você. No POE2, **Texas (US)** está marcado como **Best**; um reino fora dos EUA pede confirmação, porque a velocidade de compra cai bastante ali. No POE1, o único reino é **Texas (US)**.
5. Abaixo de **Add account**, deixe **Save this password so the account can sign itself back in** marcado. Sem isso, você digita a senha a cada **Start** e sempre que a conta for desconectada (depois de um reinício do nosso lado, uma falha ou uma sessão perdida).
6. Pressione **Add account**. Nada começa até você pressionar **Start**.
7. Pressione **Start**. Se a conta mostrar **Code needed**, digite o código recebido por e-mail em **Sign-in code** e pressione **Send the code**. Se mostrar **Character needed**, pressione o personagem que deve ser usado. Se mostrar **Password needed**, digite a senha e pressione **Sign in**. Aguarde **Online**.
8. Abra **Trade**. O painel da conta abre sozinho; se estiver recolhido, clique no nome da conta. Cole o **POESESSID** dessa conta no campo dela, no cabeçalho, e clique fora dele para salvar. Veja [como copiá-lo](Trade-Cookies-PT#copy).
9. No POE2, leia a lista de verificação da configuração na página **Overview** antes de adicionar buscas. No POE1, confira se cada busca é bem específica e se a conta do jogo não está negociando em nenhum outro lugar.
10. Pressione o botão de lupa com mais (**Add a search**) e cole o endereço de uma busca ao vivo da liga correta: uma busca de comércio do PoE 2 para uma conta POE2, uma busca de comércio do PoE 1 para uma conta POE1. Endereços longos de buscas com muitos filtros são aceitos; se o painel disser que um é longo demais, tire alguns filtros no site de comércio e cole o novo endereço. Comece com uma busca e depois abra **Trade Logs** pelo botão de documento (**Trade log of this account**).

O TradeNode não tem limite de gastos: defina filtros de moeda e de preço bem específicos no site de comércio.

**Start** fica cinza enquanto a assinatura não está ativa, e o cartão diz por quê. Para escolher outro personagem depois, pressione **Choose a different character next time** na conta em execução; o próximo início pergunta de novo.

<a name="tradenode-subscriptions"></a>

### Assinaturas de POE2 e POE1

Cada jogo tem sua própria assinatura. Em **Billing**, o cartão **Subscription** tem uma linha **POE2** e uma linha **POE1**, cada uma com sua data de término, **Buy 30 days for …** ou **Renew … for 30 days**, **Pay … from balance** e **Renew … automatically from my balance**.

- Com uma assinatura para cada jogo, uma conta do jogo POE2 e uma POE1 rodam ao mesmo tempo.
- Uma assinatura só atende a qualquer um dos dois jogos, um de cada vez. Iniciar uma conta do outro jogo, depois que a conta em execução parou, troca a assinatura para esse jogo (veja Alterne entre POE2 e POE1, abaixo); depois disso, **Billing** a mostra na linha desse jogo.

Uma assinatura dá a você uma vaga no nosso servidor, para qualquer um dos jogos. Uma segunda assinatura, para o outro jogo, permite que os dois jogos rodem ao mesmo tempo: ela não ocupa uma segunda vaga e vem com um endereço IP próprio ([IPs adicionais](#tradenode-ips)). Quando todas as vagas do servidor estão ocupadas, um novo cliente ainda pode iniciar uma assinatura, por um preço mais alto nos primeiros 30 dias; renová-la depois custa o preço normal. Chaves de voucher compradas enquanto todas as vagas estão ocupadas também custam esse preço mais alto, e cada uma pode iniciar uma nova assinatura. Uma chave comprada pelo preço normal pode estender uma assinatura em andamento, mas não pode iniciar uma nova enquanto todas as vagas estiverem ocupadas: uma chave recusada não é consumida, então você pode guardá-la e resgatá-la depois. Enquanto você tem uma assinatura, sempre pode renová-la pelo preço normal, e pode adicionar a segunda enquanto houver um endereço IP livre para ela. **Billing** mostra o preço antes de você pagar e avisa quando uma assinatura não pode ser iniciada.

Para resgatar um código:

1. Cole a chave em **Voucher key**, dentro de **Redeem a voucher**, e pressione **Redeem voucher**.
2. Em **Which game is this voucher for?**, pressione o botão do jogo. Cada botão diz o que faz, por exemplo **Extend POE2 until …** ou **Activate POE1**. Nada mais é perguntado; **Cancel** volta para a chave.

Um crédito de assinatura pendente (**Apply (+30 days)**) pergunta o jogo do mesmo jeito.

Para prolongar, pressione **Renew POE2 for 30 days** ou **Renew POE1 for 30 days** na linha do jogo, ou resgate um código para esse jogo: cada vez são adicionados 30 dias, inclusive depois que a assinatura expirou. Marque **Renew POE2 automatically from my balance** (ou a mesma opção na linha POE1) para renovar essa assinatura com o seu saldo 24 horas antes de ela terminar; uma assinatura que já terminou só é renovada manualmente.

Se o suporte congelar uma assinatura, a linha dela em **Billing** e a conta do jogo mostram que ela está congelada pelo suporte. Enquanto estiver congelada, a conta do jogo fica parada e não pode ser iniciada. Os dias restantes são mantidos e voltam a contar quando o suporte a descongelar. Você ainda pode renovar uma assinatura congelada; os 30 dias são somados aos dias mantidos.

### Alterne entre POE2 e POE1

Com uma assinatura para cada jogo não há nada para trocar: a conta de cada jogo roda por conta própria. Uma assinatura só roda uma conta do jogo de cada vez; para passá-la ao outro jogo:

1. Pressione **Stop & release** na conta em execução e aguarde até ela mostrar **Stopped**.
2. Na página **Overview**, escolha o outro jogo em **TradeNode game**. O painel recarrega para esse jogo.
3. Abra **Game accounts** e pressione **Start** em uma conta desse jogo; se ainda não houver uma, adicione-a antes, como em Configure uma conta, acima. A assinatura troca para esse jogo sozinha. Se o painel disser que sua outra conta do jogo está terminando o último trabalho, pressione **Start** de novo alguns segundos depois.

<a name="tradenode-accounts"></a>

### Várias contas do jogo

Você pode salvar até 10 contas do jogo para cada jogo. Das contas de um mesmo jogo, roda uma de cada vez.

- Para adicionar outra conta, preencha de novo **Add a game account** em **Game accounts**; o cartão continua na página enquanto você puder adicionar mais e mostra quantas estão salvas.
- Com duas ou mais contas, **Game accounts** as mostra como blocos; pressione um para abrir o cartão da conta. **Runs now** marca a que está rodando.
- Para rodar outra conta do mesmo jogo, pressione **Stop & release** na que está rodando, aguarde até ela mostrar **Stopped** e pressione **Start** na outra, ou deixe a [agenda](#tradenode-schedule) fazer isso.
- Faça o login de cada conta nova uma vez manualmente: pressione **Start** e digite o código que o jogo envia por e-mail para essa conta. Só depois disso uma agenda consegue fazer o login nela sozinha.
- Para substituir uma conta, pressione **Stop & release** nela e depois use **Delete**. Uma conta adicionada depois de uma exclusão começa com uma cópia das configurações da conta excluída e das buscas ao vivo dela, desligadas: confira a liga, remova as que não quer mais e inicie as que vai manter.

<a name="tradenode-schedule"></a>

### Agenda: as contas se revezam sozinhas

O cartão **Schedule** em **Game accounts** faz o login e para as suas contas do jogo escolhido sozinho, nos horários que você define, todos os dias. Os horários ficam no fuso horário do seu navegador, que o cartão indica.

1. Escolha o **Mode**: **Off** (nada é iniciado ou parado por você), **Manual** ou **Auto**.
2. Em **Manual**, cada conta tem suas próprias janelas: pressione **Add a window** e escolha **From** e **To**. Uma janela dura pelo menos 30 minutos, uma conta tem até 6, e uma janela pode passar da meia-noite (aí ela termina no dia seguinte). Os horários já ocupados pela janela de outra conta aparecem como ocupados. O resto do dia é tempo livre, em que nada é iniciado.
3. Em **Auto**, o dia é dividido igualmente entre as contas, na ordem delas, a partir de 00:00. Mude a ordem com as setas; desmarque **Takes part** para deixar uma conta de fora.
4. Pressione **Save schedule**. Uma mudança salva vale em até um minuto.

Como funciona:

- Quando uma janela começa, o serviço para a conta cuja janela terminou e depois inicia a conta da nova janela.
- Com uma assinatura só, suas janelas de POE1 e POE2 não podem se sobrepor, e uma agenda em **Auto** ocupa o dia inteiro. Com uma assinatura para cada jogo, elas podem se sobrepor.
- Se uma conta não conseguir fazer login no horário dela, você recebe um aviso (**Scheduled sign-in failed** em **Notifications**), nada mais é iniciado nessa janela, e a próxima conta começa no horário dela. Se o jogo pedir o código enviado por e-mail, um personagem ou a senha, você também recebe um aviso; responda no cartão da conta antes de a janela dela terminar.
- Um **Stop & release** que você pressiona vale até o início da próxima janela. Enquanto uma janela está em andamento, outra conta deste jogo não pode ser iniciada manualmente; uma conta que você inicia manualmente no tempo livre roda até a próxima janela.
- Uma agenda só faz login em uma conta marcada **Ready**. Para uma conta marcada **Sign in once first**, salve a senha, pressione **Start** manualmente, digite o código do e-mail, escolha o personagem, aguarde **Online** e pare a conta; o cartão mostra os passos que faltam.

### Buscas e grupos

As configurações são salvas automaticamente. Pressione o botão de pasta com mais (**Add a group**) para organizar as buscas. Cada conta do jogo guarda até 180 buscas em até 100 grupos, e 20 buscas rodam ao mesmo tempo em cada endereço IP e com cada POESESSID; o contador **▶ n/20** no cabeçalho de um grupo mostra quantas buscas rodam no endereço IP dele, e acrescenta **POESESSID n/20** quando o POESESSID do grupo roda mais.

O lápis (**Edit this search**) reúne **Enable currency filter**, o endereço, uma **Description** que só você vê, o **Group** e se você quer ser avisado das compras dessa busca. O filtro de moedas aceita até 8 moedas, cada uma com **Min** e **Max**; marque **Apply** para usar uma linha. Um anúncio com preço em uma moeda sem linha marcada não é comprado; 0 significa sem limite, e os preços incluem os dois limites. O filtro de moedas é um filtro a mais e não substitui os filtros do próprio site de comércio: defina primeiro seus limites de moeda e de preço no site de comércio. Quando você o ativa, o painel avisa que continua recebendo e carregando as ofertas da busca, então ofertas demais podem acionar os limites de requisições; pressione **I understand** para continuar.

Arraste uma busca ou um grupo pela alça para reordená-lo, ou solte uma busca sobre o cabeçalho de outro grupo para movê-la para lá; uma alça em foco também se move com as setas para cima e para baixo do teclado. Solte uma busca sobre **Ungrouped** para tirá-la do grupo; se nenhuma busca estiver fora de grupo, uma faixa para isso aparece no fim enquanto você arrasta. A ordem é salva. A engrenagem de um grupo (**Group settings**) reúne o nome, o POESESSID próprio (**POESESSID for this group**: as buscas ao vivo e o carregamento de anúncios do grupo o usam; até 10 grupos; sem um POESESSID da conta, só os grupos com POESESSID próprio podem rodar), **Export group** e **Delete group and its searches**; a exclusão pede confirmação, informando quantas buscas saem e que as ativas param, e **Keep it** cancela. Uma chave cinza no cabeçalho de um grupo marca o POESESSID próprio dele; uma vermelha significa que o site de comércio o recusou: as buscas desse grupo foram paradas, então cole um novo e inicie o grupo novamente. Veja [POESESSID de um grupo](Trade-Cookies-PT#group-poesessid). **Export group** e o botão de download (**Export all groups and searches**) salvam um arquivo que você pode importar em qualquer conta ou cujo texto pode colar na importação do POEFixer; o botão de upload (**Import searches**) adiciona buscas desse arquivo ou de um texto colado. Buscas que a conta já tem e endereços do outro jogo são ignorados, as buscas importadas ficam paradas e uma importação que passaria de 180 buscas ou 100 grupos é recusada. O POESESSID nunca faz parte da exportação.

Os botões de **Trade** são ícones; passe o mouse sobre um para ver o nome. O botão de reproduzir ao lado da conta ou de um grupo (**Start every search of this account** / **Start every search in this group**) inicia todas as suas buscas; enquanto alguma estiver ativa, ele vira um botão de parar que as interrompe. Cada linha de busca tem reproduzir/parar, um lápis (**Edit this search**), um documento (**Log for this search**) e uma lixeira (**Remove this search**). A engrenagem de um grupo abre suas configurações. A lixeira dos contadores (**Clear these totals** / **Clear this search’s counters**) os zera; pressione duas vezes para confirmar.

Nos dois jogos:

- **Mais buscas rodando.** Dê ao grupo um [IP adicional](#tradenode-ips) em **Group IP**, dentro de **Group settings** (**Auto** atribui um disponível), e seu próprio POESESSID: o POESESSID da conta roda no máximo 20 buscas para Ungrouped e todos os grupos sem POESESSID próprio, seja qual for o IP deles.
- **Force Teleport**, nas configurações de comércio da conta, pede ao jogo que leve o personagem até o vendedor mesmo quando outro comprador já está comprando o item.

Só no POE2:

- **Anúncio na loja.** **List the bought item in my shop** (em **Edit this search**) ou **Shop listing for this group** (em **Group settings**) anuncia o que for comprado pelo seu preço, nas abas da loja que você indicar (até 10): depois da compra, o personagem volta para casa, abre a loja da Ange e anuncia o item. A Ange precisa estar no seu esconderijo. Se todas as abas da loja estiverem cheias ou o anúncio falhar, o item vai para o seu baú.
- Marque **Show stash** no cabeçalho da conta para abrir uma janela com suas abas **Stash**, **Guild** e **Sale**; escolha uma aba para ver o que há nela enquanto o personagem está parado no esconderijo.

<a name="tradenode-ips"></a>

### IPs adicionais

Cada assinatura tem seu próprio IP, que nenhum outro cliente usa: as buscas da sua conta em execução saem por ele, 20 ao mesmo tempo. Nenhum IP é distribuído de graça: um grupo de buscas só ganha um IP próprio a partir de um IP adicional que você compra.

1. Abra **Game accounts** e, em **Additional IPs**, pressione **Buy an IP**; ele é pago com o seu saldo. Com uma assinatura para cada jogo, pressione **Buy an IP for POE2** ou **Buy an IP for POE1**: o IP passa a pertencer a esse jogo. Ele costuma ficar pronto em poucos minutos, e o prazo dele começa nesse momento. **Billing** vende os mesmos IPs na aba **Main Node** de **Optional services**.
2. Um grupo de buscas cujo **Group IP** (em **Group settings**) está em **Auto** pega o IP sozinho assim que ele fica pronto; para dá-lo a um grupo específico, escolha-o ali (**IP 1**, **IP 2** …). Dê também a esse grupo seu próprio POESESSID: 20 buscas rodam ao mesmo tempo com cada POESESSID. **Free IPs** no cabeçalho da conta mostra quantos IPs um grupo ainda pode pegar.

Na lista dos seus IPs, **Game** define a qual jogo um IP atende; você pode mudar isso a qualquer momento:

- **POE2** ou **POE1**: as 20 buscas do IP atendem a esse jogo.
- **Split**: informe quantas buscas atendem a cada jogo (de 1 a 19 cada, no máximo 20 juntas) e pressione **Save**. Antes de salvar, o painel diz quais buscas uma mudança vai parar.
- Com uma assinatura só, cada IP adicional atende ao jogo para o qual a assinatura está trocada; o jogo escolhido aqui passa a valer quando você tiver uma assinatura para cada jogo.

**Auto-renew** paga o próximo prazo com o seu saldo 24 horas antes de o IP terminar; **Renew** paga mais um prazo na hora. Um IP expirado continua funcionando por um curto período de carência. **Cancel** remove o IP na hora, sem reembolso. Um IP adicional funciona no **Main Node**, o servidor compartilhado.

### Auto-stash e ouro

Configure isto no bloco **Auto-stash** da conta, em **Trade**, de cima para baixo:

1. Marque **Deposit the backpack into the stash after buying**.
2. Defina **Deposit when the backpack is over**.
3. Em **Protected inventory slots**, pressione uma célula para protegê-la junto com as células antes dela. Até 48 células podem ser protegidas; doze células no canto inferior direito ficam livres para os itens comprados. Clique com o botão direito em uma célula protegida para fixar uma moeda e a quantidade de reposição: amarelo significa que ela espera essa moeda, verde confirma que a moeda está nessa célula. Em um telefone ou tablet, mantenha o dedo sobre a célula protegida em vez de clicar com o botão direito.
4. Defina **Minimum gold**: o comércio para abaixo desse valor. O bloco também mostra o ouro da conta.
5. Se você fixou uma moeda, indique as abas de onde ela é reabastecida em **Refill currency from these tabs**.
6. Indique as abas de depósito em **Deposit into these stash tabs**.
7. Escolha **When the target tabs are full**: **Stop and tell me** ou **Use any tab with room**.

Nos dois jogos você escolhe, em **Deposit into** e **Refill protected cells from**, **Your own stash** ou **The guild stash**, e indica as abas a usar. No POE1, as moedas são reabastecidas de uma aba de moedas da guilda da qual o seu cargo na guilda permite retirar; se o baú da guilda não puder ser usado (sem guilda, ou o seu cargo não permite depositar ou retirar), o comércio para com uma mensagem dizendo por quê, e nada vai para o seu próprio baú em vez disso. Nos dois jogos o personagem volta para casa depois de cada compra. No POE1, indique pelo menos uma aba de depósito (ou escolha **Use any tab with room**) e, antes de fixar uma moeda, as abas de onde ela é reabastecida. As mudanças valem sem parar e iniciar a conta (**When changes apply**).

Mantenha moedas e ouro suficientes para as buscas ativadas. Com o **Auto-stash** desligado, o comércio para quando a mochila não tem espaço para o item que está sendo comprado; libere espaço dentro do jogo e depois pressione **Resume**, ou ative o **Auto-stash** (salvar a alteração retoma o comércio). As outras paradas do baú também mostram um aviso com o que fazer e um botão **Resume**.

### Jogue na conta você mesmo

Você pode fechar o painel depois de configurar. Para usar a mesma conta no jogo você mesmo, selecione primeiro **Stop & release**. Suas buscas ao vivo continuam conectadas e mostram **Paused**; elas retomam na hora quando você pressiona **Start** e o serviço volta a ter a conta no jogo. O mesmo acontece enquanto o serviço reconecta a conta sozinho depois que a sessão do jogo caiu. Se o serviço não voltar a ter a conta no jogo em 10 minutos, as buscas são desligadas e você recebe um aviso **Searches stopped**; inicie-as de novo você mesmo. Com uma [agenda](#tradenode-schedule) ligada, o seu **Stop & release** vale até o início da próxima janela.

Se o painel disser que a conta aguarda alocação ou não está pronta, siga a mensagem ou contate o suporte. O servidor de comércio é atribuído para você.

<a name="maps"></a>

## Mapas e sobreposições

Essas funções são usadas com o PoE 2 aberto. Ative somente as informações que deseja ver.

<a name="radar"></a>
<a name="7-radar-poe-2"></a>

### Sobreposição do mapa: encontre coisas no mapa

1. Abra **Radar** e ative-o.
2. Escolha os monstros, baús, saídas e outros objetos que deseja mostrar.
3. Ajuste o tamanho dos ícones, as legendas e as cores.
4. Use **Objetos** para encontrar um objeto ou adicionar uma rota até ele.

![Sobreposição do mapa no jogo com rotas, a área transitável e objetos](https://i.imgur.com/fts7rV9.jpeg)

Você pode mostrar caminhos transitáveis e salvar filtros de objetos. Adicione uma sala como destino no mapa quando quiser uma rota até ela, em vez de até um objeto.

![Radar → Objetos com configurações de caminhos, pontos de interesse e filtros de objetos](https://i.imgur.com/StyMbBp.png)

Em **Gerenciamento de Ícones → Mecânicas de liga**, escolha o que o radar marca nos mapas de endgame: Supplies, Ritual, Breach, Monolith e Waygate. A engrenagem de uma linha abre as configurações dela: se é exibida, o caminho até ela e a cor do caminho. Um baú Supplies aberto e um Breach fechado somem do mapa. Um Ritual, Monolith ou Waygate concluído mantém um ícone inativo e perde o caminho.

Alguns monstros se escondem no subsolo até você se aproximar. O radar também mostra os ícones deles. Para ver um tipo de monstro só depois que ele sair, abra a engrenagem desse tipo em **Gerenciamento de Ícones → Ícones base** e desmarque **Mostrar monstros escondidos no subsolo**. O tamanho do ícone do tipo continua valendo: 0 o oculta.

Em **Fogos-fátuos de Azmeri**, escolha os marcadores de wisps desejados. As opções de Wildwood podem mostrar a luz restante, wisps que repõem luz, bombas de luz e rotas até os ajudantes. Para mover o indicador de luz, abra o menu do POEFixer e arraste-o. A engrenagem dele também permite travá-lo ou tirá-lo do jogo ([Organizar as janelas de informações](#info-windows)).

<a name="expedition"></a>

### Expedição: planeje explosivos e compare recompensas

Abra **Radar → Grand Expedition**.

- **Configurações do planejador** permite definir prioridades e o que evitar. Confira a rota sugerida antes de colocar explosivos.
- **Recompensas** lista as recompensas encontradas e seu valor estimado. Escolha a expedição atual ou todas as recompensas descobertas.
- A janela separada de recompensas é opcional. Use-a para ver a lista ao lado do jogo, em vez de dentro do menu.

![Planejador da Expedição no jogo com explosivos numerados e a sobreposição de runas](https://i.imgur.com/lpN8hA7.jpeg)

O total considera uma recompensa escolhida ou a melhor disponível por monólito, sem somar todas as alternativas. Preço desconhecido não significa recompensa sem valor. Entradas já vistas podem continuar na lista quando você se afasta.

Em mapas normais, **Raio dos alvos em mapas normais** define a distância em que o planejador procura alvos. Aumente se os seus alvos estiverem faltando; reduza se a rota incluir uma expedição vizinha. Isso não altera Grand Expeditions.

**Pesos das runas** define quanto cada runa vale no Remnant que a adiciona. **Pesos de transferência** define quanto uma runa brilhante vale em cada Remnant posterior para o qual a cadeia a leva. Dê a uma runa um peso de transferência alto e o planejador coloca o Remnant dela no início da cadeia, de modo que a runa fortaleça todos os Remnants seguintes. Uma runa sem peso de transferência próprio segue o peso da runa, e o controle deslizante dela fica esmaecido; clique com o botão direito em um controle deslizante para que ela volte a seguir.

![Radar → Grand Expedition → Configurações do planejador](https://i.imgur.com/QV1C1lX.png)

**Aguardando a quantidade de cargas da expedição** significa que o planejador está aguardando informações do jogo. Espere a expedição ficar pronta antes de usar a rota.

Um explosivo colocado no ponto marcado não inicia um novo cálculo: a rota apenas avança para o próximo ponto. A rota é recalculada quando você coloca um explosivo fora dela ou desfaz uma colocação (ela fica oculta até a nova rota ficar pronta) e quando novos alvos entram no campo de visão enquanto você anda. Nesse caso, a janela de runas mostra **plano desatualizado** e depois **calculando rota...**, e a rota antiga continua na tela até a nova substituí-la.

<a name="atlas"></a>
<a name="11-atlas"></a>

### Atlas: escolha o próximo mapa

Ative **Overlay do Atlas** e abra o atlas do mundo no dispositivo de mapas. O overlay também funciona dentro de um mapa enquanto o Grande Espelho do Delírio escolhe um mapa.

![Overlay do Atlas sobre o atlas do mundo](https://i.imgur.com/6yS0rVn.jpeg)

Em **Busca**, digite um nome de mapa, um conteúdo como Breach ou um modificador; separe vários com vírgulas. Cada correspondência recebe uma linha a partir do centro da tela, e as correspondências fora da tela ficam fixadas na borda dela.

- Escolha **Rota pelos mapas** para ver o caminho pelo atlas revelado. O número ao lado do destino indica quantos mapas você precisa concluir antes que ele fique disponível.
- **Limite de distância** ignora correspondências em regiões distantes.
- Coloque um termo entre aspas para encontrar só esse nome exato, diferenciando maiúsculas e minúsculas: `"Headhunter"` encontra a recompensa Headhunter do Refúgio do Jogador, mas não o modificador Headhunters. Sem aspas, qualquer parte de um nome corresponde, sem diferenciar maiúsculas e minúsculas.
- **Buscar também nas propriedades do mapa** encontra conteúdos e modificadores, por exemplo com a busca em inglês `All Verisium Remnants` ou `Area contains +3 Verisium Remnants`. Também encontra um Refúgio do Jogador pela recompensa, por exemplo `Divine Orb`, no idioma do jogo ou em inglês; a recompensa aparece como rótulo acima do cartão desse refúgio, e a dica dela mostra a recompensa em inglês quando o jogo a escreve em outro idioma. Também encontra um Entreposto de Recrutamento pelas tropas que ele oferece, por exemplo `Necromante Espinhento`, no idioma do jogo ou em inglês. As tropas aparecem como rótulo acima do cartão do entreposto; enquanto estão prontas para recrutar, o rótulo começa pelo número delas, por exemplo `27x Gigante Subjugado`, e tropas Veterano ou Elite mostram a patente depois do nome. Enquanto não é possível entrar em um entreposto, o jogo não diz quantas tropas ele tem, e o rótulo não mostra número. Um entreposto em que o jogo mostra 0 tropas não é encontrado por elas, e o rótulo dele começa com `0x`: todas já foram recrutadas ou uma torre com uma tábua única abriu os mapas ao redor.
- As caixas abaixo dessa opção escolhem o que é buscado: **Recompensas do Refúgio do Jogador**, **Tropas dos entrepostos**, **Conteúdo e modificadores**, **Rumores das ilhas** e **Biomas**. Desmarque **Nomes de mapas** para encontrar mapas só pelas propriedades. Enquanto **Tropas dos entrepostos** estiver ligado, uma palavra do nome das tropas, por exemplo `Karui`, encontra os entrepostos que as oferecem, mas não os mapas de batalha de exércitos nem mapas pelo bioma. Para encontrar esses, digite mais do nome, por exemplo `Castelo Karui`.
- Guarde buscas frequentes em **Buscas salvas** e ative ou desative cada uma. Cada uma é desenhada na própria cor e pode ter **Configurações de exibição próprias**. A ordem é a prioridade: um mapa que várias buscas encontram recebe a cor e as configurações de linhas da mais alta, e a caixa de busca sempre vem primeiro. Arraste uma busca pela alça à esquerda da sua linha para movê-la.

![Aba Busca do Overlay do Atlas](https://i.imgur.com/mArESoU.png)

Em **Exibição**, a **Prévia** mostra seus cartões de mapa como aparecem no jogo. Ajuste **Tamanho geral**, as cores dos cartões, **Ocultar mapas concluídos** e **Ocultar mapas em que você ainda não pode entrar**. **Visão da névoa de guerra** mostra os mapas ainda na névoa dentro da tela, com suas conexões. **Linhas de disponibilidade** colore cada conexão conforme você já pode ou não entrar no mapa. O jogo marca um entreposto como concluído assim que você recruta as tropas dele, então **Ocultar mapas concluídos** também o oculta.

![Aba Exibição do Overlay do Atlas com a Prévia dos cartões de mapa](https://i.imgur.com/0ZhoXMe.png)

Em **Ícones e biomas**, escolha onde os ícones de conteúdo aparecem e quais tipos de conteúdo são exibidos (o rótulo **Tropas do Entreposto de Recrutamento** é um deles); passe o cursor sobre um ícone no atlas para ver a descrição dele. As bordas de bioma colorem cada cartão conforme o bioma do mapa.

![Aba Ícones e biomas do Overlay do Atlas](https://i.imgur.com/zfNvUlu.png)

Em **Destaques**, passe o cursor sobre um navio de Uncharted Waters para destacar os mapas que o mapeamento dele abre. Segure **Ctrl**, ou a sua **Tecla de fixação**, para manter o destaque ao mover o mouse. Enquanto o Grande Espelho escolhe um mapa, todo alvo válido brilha. A tabela de rumores sobre ilhas aparece ao passar o cursor; Ctrl+Alt move a tabela e a fixa. Um rumor aparece como o jogo o escreve no idioma dele (um jogo em inglês mostra a linha em inglês do próprio overlay), e a atividade no idioma do programa; a busca encontra os dois e também o texto em inglês.

![Destaque de um navio de Uncharted Waters fixado com Ctrl, com a tabela de rumores sobre ilhas](https://i.imgur.com/kFXvcf0.png)

Em **Grupos de mapas**, os cartões dos mapas de um grupo assumem as cores dele. Os nomes de um grupo correspondem não só a nomes de mapas, mas também à recompensa de um Refúgio do Jogador, às tropas de um Entreposto de Recrutamento e ao conteúdo, aos modificadores e ao rumor de ilha de um mapa. No atlas, use Ctrl + clique esquerdo no cartão de um mapa para colocá-lo em um grupo ou em uma busca salva. **Usar como busca salva** transforma um grupo em uma busca salva.

Se todos os cartões ficam deslocados do ícone do mapa na mesma medida, desloque o overlay em **Avançado**.

Se o overlay não mostra nada no seu atlas, clique em **Relatório do Atlas** no topo da aba e abra o Atlas no dispositivo de mapas; se o relatório não começar sozinho, clique em **O Atlas está aberto**. Um arquivo de texto é salvo na pasta `Logs\Atlas`, e **Abrir pasta** o mostra. Envie esse arquivo ao suporte. Ele descreve o programa, o jogo e suas configurações do Atlas, e não contém chave de licença nem dados de conta ou de personagens.

<a name="health-bars"></a>
<a name="10-healthbars"></a>

### HealthBars: deixe a vida mais visível

Ative **Mostrar barras de vida**. A **Prévia** no topo desenha cada grupo exatamente como aparece no jogo; clique em uma barra de exemplo para editar o grupo dela.

![Barras de vida e ícones de buffs sobre os monstros no jogo](https://i.imgur.com/bsrMHeB.png)

Em **Aparência**, escolha um grupo: **Normais**, **Mágicos**, **Raros**, **Únicos**, **Lacaios**, **Grupo** ou **Você**. Para cada grupo, escolha as linhas exibidas (**Vida**, **Escudo de energia** e **Mana** para o seu próprio personagem), o tamanho, os **Segmentos**, o **Texto** acima da barra e as cores. **Só após dano** mantém legíveis os grandes bandos: monstros intactos não desenham nada. **Moldura de raridade** contorna a barra com a cor da raridade, enquanto a vida continua vermelha.

Formatos de texto: **Porcentagem** (`72%`), **Curto** (vida mais escudo de energia, `8.30K`) e **Atual / máximo** (`7500/10000`, cada recurso com sua própria cor). Para o seu personagem, o máximo é a capacidade após a reserva, e valores acima dele continuam visíveis, como `7500/5000`.

![Aba Aparência do HealthBars com o grupo Raros selecionado](https://i.imgur.com/U3L0Jbd.png)

Em **Comportamento**, escolha onde as barras aparecem (**Em cidades**, **Em esconderijos**), como elas se movem (**Movimento suave**, **Rastro de dano**, **Aparição gradual**), a **Escala das barras** geral, o **Tamanho do texto** e a marca de **Golpe de Misericórdia (Culling Strike)**. A marca só aparece nas barras de inimigos, nos limites do jogo de 30 / 20 / 10 / 5 %, a menos que você aumente os números para combinar com sua build.

![Aba Comportamento do HealthBars](https://i.imgur.com/jOpwQGh.png)

Em **Monstros ocultos**, adicione parte de um caminho de metadados ou clique em um monstro na lista de próximos para tirar da tela as barras desse tipo. A sua própria barra nunca é ocultada.

Se a tela estiver carregada, ative **Só após dano** em mais grupos antes de reduzir o tamanho de todas as barras.

<a name="automation"></a>

## Automação

Configure uma ação de cada vez e confira no jogo antes de adicionar outras.

<a name="auto-pot"></a>
<a name="6-autopot-poe-2"></a>

### AutoPot: use uma tecla quando um recurso estiver baixo

1. Abra **AutoPot** e ative **Ativar AutoPot**.
2. Ative o recurso que deseja monitorar: **Vida**, **Mana**, **Escudo** ou **Ward**.
3. Defina o nível de **Gatilho**.
4. Pressione **Definir tecla** e escolha a tecla de frasco ou ação usada no jogo.
5. Defina **Atraso de repetição** para que a ação não se repita mais do que deseja.

Cada recurso tem suas próprias opções. Sem uma tecla atribuída, ele apenas mostra o valor. Clique com o botão direito na tecla vinculada para removê-la.

**Desconexão automática** é uma ação separada e opcional, com seu próprio limite. Em **Ação**, escolha o que ela faz:

- **Desconectar** encerra na hora a conexão do jogo e você vai para o lobby. Também funciona com a janela do jogo em segundo plano ou com o menu do jogo aberto (em grupo o jogo continua por trás do menu).
- **Pausar (Esc)** aperta Esc para abrir o menu do jogo, tanto no modo teclado quanto no modo de controle. Um toque por queda; se um painel ou o chat estava aberto, toca de novo, no máximo três vezes (se a tecla de uma regra for um botão do controle, uma repetição pode apertar Start). Enquanto você segura Ctrl, Alt ou a tecla Windows, ele espera, porque Esc com elas vai para o Windows. Se você mesmo fechar o menu, não toca de novo até o valor subir alguns pontos acima do limite ou você mudar de área. O jogo só pausa de verdade quando você joga sozinho; em grupo o menu abre, mas o jogo continua. Mantenha o jogo em primeiro plano.

Para usar botões do controle, conecte um controle compatível com o jogo e ative o modo de controle. Mantenha o jogo em primeiro plano. No AutoPot ou Hotkeys, escolha o botão na lista de botões do controle; a captura habitual de teclas e botões Xbox continua disponível. Os equivalentes Xbox e PlayStation aparecem juntos. Não é necessário um segundo controle. O suporte nativo depende da versão do programa e do jogo.

A entrada do controle é ativada quando AutoPot ou Hotkeys está em execução com uma tecla de controle habilitada. O status aparece no AutoPot e, quando há botões de controle configurados, no Hotkeys. As repetições têm um intervalo mínimo de 200 ms; intervalos menores ficam limitados a esse valor.

<a name="hotkeys"></a>
<a name="12-hotkeys-custom-hotkeys"></a>

### Hotkeys: coloque ações em uma tecla

Abra **Atalhos**, adicione um grupo e depois um atalho com suas ações. Escolha se ele executa uma vez, enquanto a tecla estiver pressionada ou como alternância. Teste uma ação simples antes de criar uma sequência maior.

![Aba Atalhos com um grupo de atalhos e Atalhos do Sistema](https://i.imgur.com/xfeQR7o.png)

Padrões úteis:

| Ação | Tecla |
|---|---|
| Mostrar ou ocultar o menu do POEFixer | Insert |
| Parar o comércio ou pausar buscas ao vivo | Atribua sua própria tecla |
| Selecionar um item para AutoCraft | Ctrl+Alt com o cursor sobre o item |
| Parar AutoCraft | Esc |
| Mostrar ou ocultar Runeshape | Atribua sua própria tecla |

As teclas podem ser alteradas nas configurações. Ctrl+Alt também realiza ações nas telas do Atlas; use a combinação na tela correta.

<a name="auto-craft"></a>
<a name="9-autocraft"></a>

### AutoCraft: pare quando o item atender aos critérios

1. Abra **AutoCraft**, ative **Ativar AutoCraft** e abra o inventário ou o baú no jogo.
2. Passe o cursor sobre o item e pressione **Ctrl+Alt**. Para craftar vários itens de uma vez, pressione **Ctrl+Alt** sobre cada um deles; se pressionar sobre um item já escolhido, esse item sai da lista.
3. Escolha a moeda do craft e defina um **Limite** para o uso dela. Com vários itens, o limite vale para cada item. Um modelo que ainda não tem moeda, como um modelo novo, pega o Orbe do Caos se houver um no lugar de onde o craft tira a moeda (**Pegar de**, por padrão o seu inventário).
4. Em **Modificadores desejados**, digite parte do texto de um modificador e adicione os de que você precisa. Para cada um, escolha uma categoria ("T1+" significa esta categoria ou uma melhor para este tipo de item) ou digite valores. Uma categoria que não pode aparecer no tipo base do item fica cinza na lista: uma Pedra-guia (Nível 15), por exemplo, só recebe T2. Um modificador que nunca aparece neste tipo base, como evasão em um peitoral só de armadura, fica no fim da lista com um símbolo.
5. Organize as condições, confira-as em **O craft termina quando o item tem** e pressione **Iniciar Craft**. Pressione **Esc** ou **Ctrl+Alt** para parar.

**Vários itens.** Os itens escolhidos têm uma moldura colorida no jogo: o azul está aguardando, o laranja está sendo craftado, o verde tem os modificadores e o vermelho terminou sem eles. O craft passa pelos itens um após o outro, com a mesma moeda e as mesmas condições, e segue para o próximo quando um item fica pronto, atinge seu limite ou não pode receber os modificadores. A lista **Itens** na janela de craft mostra como está cada um. O próximo item escolhido depois de um craft começa uma lista nova, sem os itens com os quais o craft já terminou.

**Itens e moeda no baú.** Os itens podem estar no seu inventário e em abas diferentes do baú. **Pegar de** define de onde vem a moeda: do seu inventário (o padrão) ou de uma aba do baú. Abra o baú uma vez para que as abas dele apareçam na lista. O craft abre as abas sozinho, mas não as páginas dentro de uma aba, como as de uma aba de mapas: abra a página dos itens antes de iniciar. Quando um item está em uma aba diferente da aba da moeda, pilhas da moeda são primeiro passadas para o seu inventário: deixe um espaço livre nele. O que sobrar fica no seu inventário.

Um craft que trabalha no baú usa seu mouse. Mantenha o baú aberto e a janela do jogo em primeiro plano, e não mexa no mouse até o craft terminar; uma pequena faixa no topo da tela mostra o progresso. Pressione **Esc** ou **Ctrl+Alt** para parar.

A busca de modificadores também aceita o texto dos modificadores e os nomes de afixos no idioma do seu jogo; nesse caso, a lista mostra os modificadores nesse idioma, com o texto em inglês na dica. Modificadores híbridos, que dão vários stats de uma vez, ficam na mesma lista.

Como os modificadores adicionados se combinam:

- **OU**: entradas separadas são alternativas. Qualquer uma delas termina o craft.
- **E**: arraste um modificador sobre outro para uni-los em um conjunto. O item precisa ter todos os modificadores do conjunto. Um conjunto pode ter mais de dois.
- **E UM DE**: um modificador que precisa vir junto com qualquer modificador de um conjunto. Arraste-o para a faixa tracejada abaixo do conjunto. Ele pode ser pareado com vários conjuntos.

Clique em uma etiqueta para mudá-la; **Desfazer** desfaz sua última alteração. O botão de lápis muda a categoria ou os valores de um modificador.

Por exemplo, una Vida e Resistência a Fogo em um conjunto e depois pareie Espírito com esse conjunto. O craft termina com Vida e Resistência a Fogo, com Espírito e Vida, ou com Espírito e Resistência a Fogo.

**O craft termina quando o item tem** lista cada variante que termina o craft. Quando uma variante nunca pode acontecer neste item com esta moeda, a lista diz por quê: por exemplo, um Orbe do Caos troca um modificador por outro, então um item com um modificador nunca terá dois. Quando nenhuma variante é possível, **Iniciar Craft** fica desativado; com vários itens, o craft pula esse item.

Modelos criados em versões anteriores são convertidos. Um modelo que não pode ser convertido com exatidão abre com os modificadores desligados e um aviso: confira-os e ligue o que precisar.

Abra a aba **Histórico** do AutoCraft para ver seus crafts concluídos, a moeda que eles usaram e o gasto médio por achado.

Salve como modelos as configurações que você repete; a aba **Modelos** exporta e importa esses modelos.

<a name="smoother"></a>
<a name="8-smoother"></a>

### Smoother: reduza efeitos visuais

Feche o jogo antes de aplicar alterações nos arquivos. Abra **Smoother**, selecione a instalação do jogo e escolha os efeitos ou ajustes que deseja mudar.

Clique em **Aplicar Patches Selecionados** e aguarde o resultado. Use **Reverter Alterações** para restaurar a cópia de segurança.

![Aba Smoother com a lista de patches](https://i.imgur.com/SOmlD4a.png)

Comece com poucas alterações e confira o resultado. Mantenha uma cópia de segurança quando oferecida. Após atualizar o jogo, confira a compatibilidade antes de aplicar novamente.

As ferramentas de cores, efeitos de habilidades e tela preta são opcionais. Mudanças visuais mais fortes também podem ocultar coisas que você quer ver.

<a name="launcher"></a>
<a name="15-launcher-limited-user"></a>

### Launcher: execute o jogo como outro usuário do Windows

Use esta opção somente se quiser um usuário separado do Windows para o jogo.

Em **Usuário limitado**, escolha ou crie o usuário do Windows, selecione o executável do jogo e pressione **Iniciar Jogo**. Para uma instalação do Steam, selecione **steam.exe**.

Enquanto o Windows cria ou exclui um usuário, lê a lista de usuários ou inicia o jogo, a aba mostra uma linha dizendo o que está fazendo e os botões dela esperam; o restante do POEFixer continua funcionando. O primeiro início de um novo usuário pode levar um minuto ou mais enquanto o Windows prepara o perfil dele.

Um usuário do Windows é diferente da sua conta do Path of Exile.

<a name="plugins"></a>
<a name="18-plugins"></a>

## Plugins

Plugins adicionam ferramentas opcionais ao POEFixer. Você os instala, atualiza e remove em **Plugins → Gerenciador de plugins**, a primeira aba de **Plugins**. Cada plugin instalado ganha a própria aba ao lado.

<a name="plugin-manager"></a>

### Instalar e atualizar plugins

1. Abra **Plugins → Gerenciador de plugins**.
2. Em **Disponíveis**, pressione **Instalar** ao lado do plugin desejado. Ele é baixado, verificado e ativado.
3. Abra a aba do plugin e escolha o que ele mostra. **Ativado**, no topo da aba, liga ou desliga o plugin.

Para encontrar um plugin, digite parte do nome ou da descrição dele no campo de busca acima de **Instalados**. **Instalados** e **Disponíveis** passam a mostrar só os plugins que correspondem; o botão × no fim do campo mostra todos de novo.

Os plugins exibem seus textos no idioma do programa que você escolhe em **Configuração → Configurações**.

Quando há atualizações, **Atualizações**, no topo do Gerenciador de plugins, mostra quantas. Pressione **Atualizar todos** para instalar todas, ou **Atualizar** ao lado de um plugin em **Instalados**. Na aba de um plugin, a versão aparece à direita de **Ativado**; quando existe uma versão mais nova, o botão **Atualizar para v…** aparece ali.

Uma atualização recarrega o plugin no lugar. As configurações e o estado ligado/desligado são mantidos. **Remover** desliga o plugin e apaga a pasta dele, incluindo as configurações.

**Verificar agora** procura atualizações na hora. Em **Configurações** do Gerenciador de plugins, escolha se o POEFixer verifica ao iniciar, com que frequência verifica enquanto está aberto e se as atualizações são instaladas automaticamente.

Cada verificação, download, instalação e erro do Gerenciador de plugins é registrado em **Logs do Sistema**, em linhas que começam com `[Plugins]`.

Para mudar a ordem das abas dos plugins, arraste um plugin em **Instalados** pela alça à esquerda do nome dele e solte-o onde ele deve ficar: as abas seguem a lista. Clicar no nome de um plugin abre a página dele no GitHub.

Se um plugin causar problemas, o POEFixer o interrompe, e uma linha abaixo do nome do plugin, na aba dele e em **Instalados**, diz o motivo e o que fazer. Sua escolha de usar o plugin é sempre mantida:

- **Ele deixa o overlay lento:** ele pausa por 30 segundos e depois volta sozinho; as configurações dele continuam disponíveis. Depois de três pausas em 10 minutos, ele fica desligado até você pressionar **Ligar de novo** na aba dele ou reiniciar o POEFixer. Desligue as opções do plugin de que você não precisa.
- **O POEFixer fechou enquanto o plugin carregava:** o plugin é pulado na próxima inicialização. Instale a atualização dele se o Gerenciador de plugins oferecer uma (um plugin atualizado carrega sozinho). Se o POEFixer fechou por outro motivo, pressione **Carregar de novo**.
- **Ele fez o POEFixer fechar com erro ou travar:** na primeira vez você só vê um aviso. Se acontecer de novo em até 7 dias, o POEFixer inicia sem o plugin: atualize-o ou pressione **Ligar de novo** para iniciá-lo agora. Se você tinha desligado o plugin, nenhum aviso é mostrado e aparece **Carregar de novo** no lugar: o plugin é carregado e continua desligado.
- **Ele foi feito para outra interface de plugins:** ele não é carregado. Atualize-o no Gerenciador de plugins; a atualização carrega na próxima inicialização.
- **Uma atualização pede reinício:** reinicie o POEFixer para usar a nova versão.

Se o problema voltar e não houver atualização, avise o autor do plugin ou desligue o plugin na aba dele.

### Depois de atualizar para o POEFixer 364

Versões de plugins feitas para versões antigas do POEFixer não são mais carregadas. As abas delas mostram **Desatualizado**, e o Gerenciador de plugins as marca como **Precisa atualizar**. Pressione **Atualizar todos** uma vez no Gerenciador de plugins. As configurações dos plugins são mantidas.

<a name="plugins-from-github"></a>

### Plugins de outros autores

1. Abra **Plugins → Gerenciador de plugins → Adicionar do GitHub**.
2. Cole o endereço do repositório do autor no GitHub e pressione **Adicionar**.

O plugin é instalado e verificado quanto a atualizações junto com os demais. O repositório aparece em **Suas fontes**. O POEFixer não verifica plugins de outros autores: adicione apenas plugins de autores em quem você confia.

<a name="farm-counter"></a>

### Farm Counter: acompanhe suas sessões

Farm Counter mostra o saque do mapa e da sessão, o valor estimado, mortes de inimigos, ouro e XP.

- Use **Statistics** para rever mapas e sessões, incluindo modificadores dos mapas e saque.
- Escolha **Visible item rows** para encurtar a lista na tela. As pilhas mais valiosas aparecem primeiro; linhas ocultas continuam nos totais e no histórico.
- Adicione um preço próprio para um item sem estimativa útil.
- Ative a exibição compacta de XP para ver nível, XP por hora e XP do mapa atual.
- **Reset XP measurement** reinicia a medição de XP por hora. O XP do mapa atual, o saque e o histórico são mantidos.

![Aba de configurações do Farm Counter](https://i.imgur.com/s2aMu84.png)

Penalidades por morte reduzem o XP líquido. Os temporizadores pausam com o menu de pausa no jogo solo, e o tempo ativo de farm pausa após uma permanência no refúgio. Voltar ao mesmo mapa continua sua execução.

Os contadores de Hiveblood e de sinalizadores de Atziri também estão disponíveis nas opções da sobreposição.

<a name="ninja-pricer"></a>

### Ninja Pricer: veja preços estimados

Escolha a liga e a fonte em **Configuração → Configurações → Preços** e ative os locais desejados no Ninja Pricer.

Os preços podem aparecer em itens no chão, no inventário e no baú, nas recompensas de Ritual, nas lojas de NPC, nos baús de recompensa e nas opções de Runeshape. Há uma janela separada de Runeshape para comparar recompensas ao lado do jogo.

Um baú de recompensa é um baú que abre uma janela de itens, na qual você pega um deles. Os preços nele exigem POEFixer 415 ou mais recente e Ninja Pricer 1.1.0 ou mais recente; a opção é **Baús de recompensa** na aba **Overlays** do plugin.

Escolha uma moeda de exibição e um valor mínimo para reduzir a quantidade de informações. O mínimo considera a pilha ou recompensa inteira. Cada moeda de exibição tem seu próprio mínimo; **0** desativa esse limite.

Itens da própria moeda usada na exibição não recebem etiqueta de preço. Por exemplo, escolher Divine oculta as etiquetas de Orbes Divinos.

Os preços são estimativas. Confira o item e os anúncios atuais antes de uma decisão cara.

<a name="plugin-list"></a>

### Plugins disponíveis

| Plugin | No que ajuda |
|---|---|
| Amanamu Void Alert | Marca os monstros do abismo de Amanamu (Lightless Well) com um anel, um rótulo e uma seta na borda da tela; a cor mostra se o monstro ainda está na nuvem de vazio |
| Auto My Aim | Move o cursor para o melhor monstro perto de você enquanto você segura uma tecla ou depois de ativar, para que as habilidades mirem nele; considera linha de visão, raridade e prioridade por vida |
| Belt Toggle On Buff | Reequipa o cinto automaticamente (abre o inventário, dois cliques, fecha) quando um monstro Walker morre perto de você ou surge um novo bônus de modificador roubado |
| Buff Overlay | Mostra bônus e estados de habilidades escolhidos como ícones, cargas, tempo restante ou texto próprio em qualquer lugar da tela, com prévia ao vivo e posicionamento arrastando |
| Build Planner | Mostra uma build do Path of Building no jogo: os próximos pontos na árvore de habilidades passivas, o item da build ao apontar para um espaço de equipamento e as habilidades da build com suas gemas de reforço; cole o link ou o código de uma build e as dicas aparecem na hora |
| Example Plugin | Uma referência para quem desenvolve plugins; não é necessário para jogar normalmente |
| Farm Counter | Registra as rodadas de mapas: valor do saque, tempo do mapa, abates, ouro e XP por hora, com histórico ([detalhes](#farm-counter)) |
| Foretold Rewards | Mostra com preços as recompensas que o Rite of the Nameless pode oferecer em cada mapa do Atlas, para planejar uma rota; passe o cursor sobre um mapa revelado e pressione Ctrl+Alt para escolher o início |
| GGPK Explorer | Uma ferramenta avançada para navegar e extrair os arquivos do jogo; não é necessária para jogar normalmente |
| Get Back My Zoom | Restaura um afastamento de câmera muito maior, remove a névoa do Atlas, revela o mapa inteiro e aumenta o raio de luz; desfeito ao desligar |
| Ground Effects | Desenha círculos coloridos em tamanho real sobre efeitos de chão perigosos: chão eletrificado, congelante ou em chamas, nuvens cáusticas e suas próprias regras |
| Ninja Pricer | Mostra preços em itens no chão, no inventário e no baú, na loja do Ritual, nas lojas de NPC, nos baús de recompensa e nas recompensas de Runeshape ([detalhes](#ninja-pricer)) |
| Pick My Loot | Coleta os itens do chão que você marcar, ou tudo acima de um preço definido, começando pelos mais próximos, com os preços do POEFixer; pausa com painéis abertos, inimigos por perto, na cidade e no menu |
| Quick Stash | Move itens da mochila para o baú, a janela do vendedor ou de troca aberta com um clique, e retira itens do baú pela busca do próprio jogo |
| Radar | Uma exibição de mapa separada e mais simples, com monstros, NPCs, baús, saídas e a área andável; as configurações principais do mapa ficam na aba **Radar** |
| Ritual Helper | Destaca as recompensas do Ritual que você quer na janela Favours, mostra os preços e adia todas com um clique |
| Sekhema Helper | Avalia cada sala da Provação das Sekhemas, sugere a melhor rota até o chefe e a marca no mapa; não completa a Provação por você |
| Skill DPS | Mostra o DPS calculado pelo próprio jogo para cada habilidade nos ícones da barra de habilidades, além de uma lista móvel opcional de todas as habilidades avaliadas, incluindo lacaios |
| Tablet Helper | Destaca as tábuas Precursoras no inventário, no baú, no baú da guilda e nas janelas de comerciantes, coloridas por tipo e filtradas por bônus, valores e usos restantes |
| Waystone Helper | Marca as pedras de passagem no inventário e no baú com selos de número de afixos, atributos do mapa e grupos de afixos, bordas coloridas pelas suas regras e um detalhamento ao passar o cursor |

<table>
<tr><td align="center" valign="top"><b>Buff Overlay</b><br><a href="https://i.imgur.com/Q5siU9Q.png"><img src="https://i.imgur.com/Q5siU9Q.png" alt="Aba do plugin Buff Overlay" width="420"></a></td><td align="center" valign="top"><b>Build Planner</b><br><a href="https://i.imgur.com/Plc3ib2.png"><img src="https://i.imgur.com/Plc3ib2.png" alt="Aba do plugin Build Planner" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ground Effects</b><br><a href="https://i.imgur.com/vP7hqTA.png"><img src="https://i.imgur.com/vP7hqTA.png" alt="Aba do plugin Ground Effects" width="420"></a></td><td align="center" valign="top"><b>Pick My Loot</b><br><a href="https://i.imgur.com/v5AWXdG.png"><img src="https://i.imgur.com/v5AWXdG.png" alt="Aba do plugin Pick My Loot" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ritual Helper</b><br><a href="https://i.imgur.com/R05Gdjw.png"><img src="https://i.imgur.com/R05Gdjw.png" alt="Aba do plugin Ritual Helper" width="420"></a></td><td align="center" valign="top"><b>Sekhema Helper</b><br><a href="https://i.imgur.com/mB121Wf.png"><img src="https://i.imgur.com/mB121Wf.png" alt="Aba do plugin Sekhema Helper" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Skill DPS</b><br><a href="https://i.imgur.com/yVfwf4y.png"><img src="https://i.imgur.com/yVfwf4y.png" alt="Aba do plugin Skill DPS" width="420"></a></td><td align="center" valign="top"><b>Tablet Helper</b><br><a href="https://i.imgur.com/xGzzM6t.png"><img src="https://i.imgur.com/xGzzM6t.png" alt="Aba do plugin Tablet Helper" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Waystone Helper</b><br><a href="https://i.imgur.com/e4FYdJc.png"><img src="https://i.imgur.com/e4FYdJc.png" alt="Aba do plugin Waystone Helper" width="420"></a></td><td></td></tr>
</table>

Os plugins podem mudar de uma versão para outra. A aba de cada plugin explica as próprias configurações.

<a name="settings"></a>
<a name="5-settings"></a>
<a name="1-status"></a>

## Configurações, atualizações e notificações

Use **Configuração → Configurações** para idioma, tema e tamanho da interface. Se houver várias instâncias do jogo abertas, **Seleção manual de processo** permite escolher a usada pelo POEFixer.

![Configuração → Configurações com idioma, aparência, desempenho e preços](https://i.imgur.com/y8VzOCZ.png)

Algumas opções de comércio ficam indisponíveis durante buscas ou compras. Pare essas atividades antes de mudar conta, liga, método de escaneamento ou conexão de comércio.

A versão do POEFixer aparece no extremo direito da fileira de abas. Passe o mouse sobre ela para ver qual versão você usa: **Versão gratuita**, **Versão paga** ou **Versão paga + comércio por pacotes**. Com uma chave paga, a dica também mostra quanto tempo resta na chave.

Quando houver atualização, o POEFixer abre a janela de atualização. Pressione **Update**, aguarde o download e depois pressione **Launch New Version**. Se você fechou a janela, a versão no extremo direito da fileira de abas agora é um botão amarelo de atualização: clique nele para abrir a janela de novo. Siga as mensagens que pedirem uma atualização antes de continuar.

<a name="languages"></a>

### Idioma do programa e do jogo

O POEFixer oferece os dez idiomas do Path of Exile 2: inglês, português do Brasil, russo, tailandês, alemão, francês, espanhol, japonês, coreano e chinês tradicional. Escolha o idioma do programa em **Configuração → Configurações → Idioma e aparência**. Se você usava ucraniano ou chinês simplificado, o POEFixer passou para o russo ou o chinês tradicional e avisou você uma vez.

**Adicionar outro idioma.** Pressione o botão redondo **+** ao lado do seletor de idioma, escolha o idioma e para que serve a tradução (o programa ou um plugin) e, em seguida, solte seu arquivo de tradução no formulário ou clique para escolhê-lo. O arquivo é um arquivo JSON com as mesmas chaves do arquivo em inglês, e o formulário mostra onde encontrar esse arquivo. O POEFixer verifica cada texto antes de salvar qualquer coisa e lista o que está faltando ou errado. Esses textos continuam em inglês, e o idioma é adicionado ao final da lista. A fonte é escolhida automaticamente, ou você pode escolher uma instalada no Windows. Idiomas escritos da direita para a esquerda e escritas com letras ligadas, como o árabe ou o hindi, podem ser adicionados, mas não são exibidos corretamente.

**Idioma do jogo** é o idioma em que o seu jogo é executado. Os textos do jogo que o POEFixer exibe, como nomes de buffs, conteúdo do Atlas e nomes de habilidades e de modificadores, usam esse idioma. **Automático** o detecta a partir do jogo, e a linha abaixo mostra o que foi encontrado, por exemplo **Detectado: Português (Brasil) (pelo arquivo de configurações do jogo)**. Escolha um idioma você mesmo apenas se a detecção estiver errada. Os dois idiomas podem ser diferentes: os menus do POEFixer seguem o idioma do programa, e os textos do jogo seguem o idioma do jogo.

<a name="game-data"></a>

### Dados do jogo

Depois que você entra, o POEFixer baixa os dados do jogo de que suas funções precisam: ícones de mapa e de buffs, dados do Atlas e do Runeshape, listas de modificadores e descrições de atributos, textos do jogo no idioma do seu jogo e os dados de compatibilidade do Visual. Na primeira inicialização, tudo é baixado uma vez; nas inicializações seguintes, ele apenas verifica se houve mudanças. Todo download é verificado antes de ser instalado.

Uma faixa acima das abas mostra **Verificando os dados do jogo…**, depois **Baixando os dados do jogo** com as partes, o tamanho e a velocidade, depois **Instalando os dados do jogo…**, e desaparece quando termina. Quando os dados do jogo mudam mais tarde, por exemplo após uma atualização do jogo, o POEFixer os baixa e aplica enquanto está em execução, sem atualização do programa nem reinício.

Até os dados chegarem, uma função mostra **Aguardando os dados do jogo**. Se o download falhar, a faixa diz **Não foi possível baixar os dados do jogo** com o motivo e um botão **Tentar de novo**:

- **sem conexão com o servidor**: verifique sua conexão com a internet, o firewall ou a VPN e pressione **Tentar de novo**.
- **os dados baixados não passaram na verificação**: nada foi instalado; pressione **Tentar de novo**.
- **não foi possível gravar os arquivos**: verifique o espaço livre em disco e se a pasta do POEFixer permite gravação.
- **o servidor respondeu com um erro**: o POEFixer tenta de novo automaticamente.

<a name="mtx-changer"></a>

### Experimentar MTX localmente

Abra **Visual → MTX Changer** e ative **Ativar**; passe o mouse sobre o **?** ao lado para ver uma breve explicação. Abra um MTX na loja do jogo e pressione **EQUIP** para aplicar a prévia local. A linha abaixo do interruptor mostra o estado, por exemplo **Pronto — use EQUIP no jogo**, **Aguardando os dados do jogo** até que os [dados do jogo](#game-data) cheguem, ou **Indisponível nesta versão do jogo** se a versão do jogo não for compatível. O Cursor Pack não tem botão **EQUIP**: escolha os cursores dele na lista **Cursor**. Essa escolha é temporária, e **Cursor do jogo** volta ao cursor escolhido no jogo. Desative a opção para restaurar a aparência anterior. Isso não compra cosméticos nem os adiciona à sua conta.

<a name="effect-removal"></a>

### Ocultar efeitos visuais

Abra **Visual → Ocultar efeitos**. Em **Efeitos a ocultar**, marque os efeitos que você não quer ver e depois ative **Ativar**. **Habilidades atuais** lista as habilidades do seu personagem e das criaturas dele carregadas no momento; **Todos os efeitos** lista todos os efeitos por categoria, com **Buscar** e ordenação pelos cabeçalhos das colunas. As duas listas compartilham a mesma seleção. **Selecionar tudo** e **Desmarcar tudo** se aplicam aos resultados exibidos com a busca e os filtros atuais; **Limpar seleção** desmarca tudo. Os efeitos são ocultados apenas na sua tela e os arquivos do jogo não são alterados; um efeito compartilhado por várias habilidades fica oculto para todos os personagens. Sua seleção é mantida enquanto a opção está desativada. A linha abaixo do interruptor mostra o estado, como **Pronto**, **Ocultação de efeitos ativa**, **Aguardando os dados do jogo** ou **Indisponível para esta versão do jogo**.

![Visual → Ocultar efeitos com a lista de efeitos](https://i.imgur.com/iMyacOf.png)

<a name="game-graphics"></a>

### Reduzir os gráficos do jogo

Abra **Visual → Jogo**. Em **Predefinição de qualidade**, o controle oferece seis modos, de **Original** a **Sem imagem**, que oculta o mundo e a interface do jogo; qualquer modo diferente de **Original** liga **Ativar redução gráfica**. Em **Mundo**, **Iluminação e tela** e **Interface** você também pode escolher individualmente: ocultar o mundo ou só partículas, rastros, decalques ou terreno, congelar as sombras, desativar os efeitos de tela ou a suavização SMAA, ou ocultar a interface do jogo. Desligue **Ativar redução gráfica** para ver os gráficos originais; suas escolhas são mantidas. O POEFixer continua visível; **Restaurar original** desliga a redução e limpa as escolhas desta aba. As configurações do Windows não são alteradas. O ganho de FPS depende do computador e da cena.

![Visual → Jogo com a Predefinição de qualidade e as opções gráficas](https://i.imgur.com/5W5Juiq.png)

<a name="game-text-editor"></a>

### Editar os textos do jogo

Abra **Visual → Editor de texto**, entre **Jogo** e **Outros**, e ative **Ativar alterações de texto**. Escolha uma categoria como **Todo o texto**, **Modificadores**, **Itens**, **Habilidades**, **Interface**, **Missões e diálogos** ou **Mundo**; depois encontre um texto com **Buscar texto do jogo** ou use **Adicionar texto exato** para digitá-lo exatamente como o jogo o mostra. Selecione-o e defina **Cor do texto**, **Negrito**, **Itálico**, **Sublinhado**, **Ajuste de tamanho**, **Fonte** ou **Cor do contorno**, ou digite a nova redação em **Substituir texto**; mantenha marcadores numéricos como `{0}` onde o original os tiver. **Prévia** mostra o conteúdo e a cor; a fonte, o tamanho e a disposição no jogo podem variar. Pressione **Aplicar** para usar suas alterações; **Descartar rascunho** descarta as alterações que você ainda não aplicou.

Uma alteração vale em todo lugar onde o mesmo texto aparece. **Suas alterações** lista o que você mudou: **Restaurar este texto** remove uma alteração e **Restaurar tudo** remove todas. A lista de textos segue o idioma do jogo, e uma alteração feita em um idioma do jogo também vale para o mesmo texto em outro idioma; uma alteração sem correspondente ali fica pausada. As mudanças afetam apenas o que você vê; os arquivos do jogo não são alterados.

![Visual → Editor de texto com a busca de texto do jogo](https://i.imgur.com/3UeiBXQ.png)

<a name="game-others"></a>

### Outras configurações do jogo

Abra **Visual → Outros**, logo após **Editor de texto**. As opções estão agrupadas em **Delirium**, **Atlas**, **Monstros**, **Mapa da área**, **Clima** e **Coleta automática**. Os controles visuais abaixo ficam desativados por padrão e afetam apenas o jogo; as configurações do Windows não mudam.

- **Remover a névoa do Delirium** oculta a névoa durante o Delirium.
- **Silenciar a música do Delirium** silencia apenas a música do Delirium. As outras músicas e efeitos sonoros continuam tocando.
- **Remover a névoa do Atlas** oculta a névoa do Atlas e mantém os nós do mapa e a interface visíveis.
- **Mostrar barras de vida de todos os monstros** mostra as barras de vida dos monstros vivos, incluindo aliados e criaturas invocadas, e mantém as regras de visibilidade do jogo e a distinção entre aliados e inimigos.
- **Revelar o mapa da área** — As áreas não exploradas aparecem mais escuras. O limite azul continua mostrando por onde você já passou.
- **Remover efeitos climáticos** oculta chuva, neve e efeitos atmosféricos do clima. A névoa do Delirium tem uma opção própria.

Essas opções são independentes das seleções em **Ocultar efeitos** e do modo gráfico em **Jogo**. Desative uma opção para que esta aba deixe de aplicá-la, ou use **Restaurar padrões** para restaurar os valores padrão desta aba. As configurações das outras abas são preservadas.

<a name="auto-loot"></a>

#### Coleta automática

Ative **Coletar itens automaticamente** em **Visual → Outros → Coleta automática**; a opção vem desativada. O **Raio de coleta** vai de **1–200** células da grade do jogo, com valor padrão de **100**. Itens ocultos pelo filtro de itens nunca são coletados, mesmo quando **Alt** exibe seus nomes.

**Ignorar itens que descartei** vem ativado. A opção protege novos itens que seu personagem descarta e que o POEFixer observa depois de se conectar ao jogo. Itens que já estavam no chão podem ser coletados. Se não for possível distinguir itens do mesmo tipo ou faltarem informações no acompanhamento, os itens incertos ficam no chão enquanto essa opção estiver ativada.

Defina uma tecla em **Atalhos → Atalhos do sistema**. Nenhuma tecla vem atribuída; ela só funciona durante a partida com o menu do POEFixer fechado.

**Tentativas de coleta** define o limite por item entre **1–20**, com valor padrão de **3**. Se essa quantidade de tentativas for enviada e o item continuar no chão, um aviso de inventário cheio aparece no jogo por **5 segundos**. Esse item é ignorado na área atual; os demais continuam sendo coletados. A coleta pode fazer seu personagem se mover em direção ao item.

Pressione **Configurar aviso** para manter uma prévia visível enquanto o menu do POEFixer estiver aberto. Arraste a mensagem para movê-la e use a engrenagem para alterar sua aparência; essas configurações são salvas. Escolha **Fechar** na engrenagem ou feche o menu do POEFixer para ocultar a prévia. Isso não desativa a coleta automática; os avisos normais continuam durando **5 segundos**.

<a name="separate-menu-window"></a>

### Manter o menu em uma janela própria

**Configuração → Configurações → Menu em janela separada** vem ativado por padrão: o menu aparece em uma janela normal fora do jogo, por exemplo em um segundo monitor. O radar, as barras de vida, os overlays de plugins e os demais overlays do jogo continuam sendo desenhados sobre o jogo por conta própria.

- Mova e redimensione a janela do menu como qualquer outra janela. O POEFixer lembra onde você a colocou.
- A tecla de menu e o ícone na bandeja do sistema mostram e ocultam a janela do menu. Minimizá-la a oculta na bandeja.
- Para mover uma janela de overlay, como o indicador de luz do Wildwood ou as barras de sinais vitais, clique primeiro na janela do menu e depois arraste a janela de overlay. Clicar no jogo encerra isso. Para colocá-la fora do jogo, use a engrenagem dela ([Organizar as janelas de informações](#info-windows)).
- Com **Sempre no topo**, a janela do menu fica acima das outras janelas. Enquanto o próprio POEFixer clica no jogo (comércio, login automático), uma janela de menu sobre o jogo é ocultada e volta depois.
- Um plugin criado para uma versão mais antiga do POEFixer pausa sua parte no jogo (seu overlay e o que ele faz no jogo) neste modo até você atualizá-lo no **Gerenciador de plugins**.

Desative a opção para ter o menu de volta dentro do overlay do jogo.

<a name="info-windows"></a>

### Organizar as janelas de informações

As janelas que mostram informações têm uma engrenagem: o contador de FPS, o indicador de luz do Wildwood, as janelas de runas e recompensas da Expedição, as barras de sinais vitais e as janelas de plugins atualizados, como Runeshape, Farm Counter ou Skill DPS. A engrenagem fica na barra de título da janela ou, quando você aponta para uma janela sem barra de título, no canto superior direito dela. No jogo, ela aparece enquanto você pode clicar na janela; na maioria, enquanto o menu do POEFixer está aberto.

Clique na engrenagem para:

- **Travar janela**: a janela não pode mais ser movida nem redimensionada até você destravá-la.
- **Modo overlay do jogo**: ativado por padrão. Desative para tirar a janela do jogo. Ela passa a ficar no topo em qualquer lugar das suas telas, por exemplo em um segundo monitor, tem a mesma aparência que no jogo e pode ser arrastada a qualquer momento. Ative de novo para colocar a janela de volta no jogo.
- **Redefinir posição**: coloca a janela de volta no lugar padrão.
- **Fechar**: oculta a janela. Mostre-a de novo com a opção de exibição dela no menu.

Cada janela lembra a posição dela separadamente no jogo e fora dele, inclusive após reiniciar.

<a name="prices"></a>

### Escolha os preços corretos

Abra **Configuração → Configurações → Preços**.

1. Escolha a liga em que você joga.
2. Escolha **poe.ninja** ou **poe2scout**.
3. Confira na linha de estado a liga e a fonte carregadas.

Os preços e a lista de ligas são atualizados automaticamente: as ligas encerradas saem da lista e as novas aparecem. Quando termina uma liga que o programa escolheu por você, ele passa para a nova liga do mesmo tipo (uma liga HC para a nova liga HC), e uma linha abaixo do estado mostra as duas. Uma liga que você mesmo escolheu continua selecionada e aparece como indisponível ao terminar: escolha então uma liga atual. Se o estado indicar cache ou indisponibilidade, as estimativas podem estar antigas ou ausentes.

<a name="notifications"></a>
<a name="13-notifications"></a>

### Receba alertas

Abra **Configuração → Notificações**.

Escolha os alertas que deseja receber no computador. Se a licença incluir notificações remotas, conecte Discord ou Telegram pelos botões da seção. Envie uma notificação de teste e ative os eventos desejados.

![Configuração → Notificações com alertas no computador, Discord, Telegram e eventos](https://i.imgur.com/H4RFiGK.png)

<a name="help"></a>

## Ajuda

| Problema | O que fazer |
|---|---|
| Não vejo o menu do POEFixer | Pressione Insert ou a tecla de menu que escolheu. |
| Uma função está indisponível | Confira se sua licença está ativa e inclui essa função. |
| A sobreposição do mapa, as barras de vida ou um plugin não mostram nada | Entre com seu personagem no PoE 2, ative a função e confira a instância do jogo selecionada. Packages sozinho não fornece as sobreposições da janela do jogo. |
| O overlay trava por alguns segundos em combates intensos | Abra **Configuração → Configurações** e defina **Desenhar o overlay com** como **Processador**; depois reinicie o POEFixer. Se preferir manter a placa de vídeo, ative **Prioridade de GPU para o overlay**; alguns drivers de vídeo ficam instáveis com ela. |
| O POEFixer reinicia e avisa que o driver de vídeo parou de responder | Com **Desenhar o overlay com** em **Automático**, ele reinicia uma vez e o processador desenha o overlay pelos 7 dias seguintes. Se continuar reiniciando, escolha **Processador** em **Configuração → Configurações** e reinicie o POEFixer. Atualize também o driver de vídeo. |
| Uma função mostra **Aguardando os dados do jogo** | Aguarde até a faixa acima das abas terminar depois que você entrar. Se ela mostrar um erro, siga o motivo indicado e pressione **Tentar de novo** ([Dados do jogo](#game-data)). |
| Os textos do jogo estão no idioma errado | Confira **Idioma do jogo** em **Configuração → Configurações** ([Idioma do programa e do jogo](#languages)). |
| Não consigo mudar uma opção | Pare as buscas e compras ativas e tente novamente. |
| Trade Bridge está desconectado ou não está pronto | Mantenha o navegador e o POEFixer abertos, entre no site de comércio e confira o [guia do Bridge](Trade-Bridge-PT#help). |
| O comércio informa sessão inválida ou acesso negado | Entre novamente no site de comércio. Se usa cookies, [copie valores novos](Trade-Cookies-PT). |
| Uma busca mostra uma contagem de limite de requisições | Espere terminar. Reconectar várias vezes não remove o limite. |
| Nenhum item é comprado | Confira a liga, os filtros de preço e moedas, o estado do personagem, moedas, ouro, espaço no inventário e Trade Logs. |
| Packages pede código ou personagem | Conclua a solicitação em Comércio → Configurações. |
| Packages para por falta de ouro | Reponha o ouro do personagem e entre novamente. |
| Sem espaço para o item: trade interrompido | Libere espaço no inventário dentro do jogo (ou ative o Auto-Stash) e depois pressione **Retomar** em **Comércio → Links**. |
| Auto-Stash para | Confira os nomes das abas de destino, espaço livre, células protegidas e acesso ao baú escolhido. |
| Os preços parecem errados | Confira a liga e a fonte carregada em [Prices](#prices) e se o valor é por item ou pela pilha inteira. |

<a name="logs"></a>
<a name="16-logs"></a>
<a name="17-debug-poe-2"></a>

### Peça ajuda

Para um problema de compra, abra **Registros de comércio** e encontre o item afetado. Para um problema no aplicativo, abra **Logs do Sistema** e procure a mensagem do horário em que aconteceu.

![Entrada aberta nos Registros de comércio com as etapas do ciclo de compra e os modificadores do item](https://i.imgur.com/7BAxg09.png)

Envie ao suporte:

- Sua versão do POEFixer.
- A função e o modo usados.
- O que você tentou e o que aconteceu.
- O horário do problema e a mensagem de erro exibida.

Oculte senhas, chaves de licença e valores de cookies em capturas de tela ou textos copiados. Abra **Depuração** somente se o suporte pedir informações dessa seção.

[Voltar ao índice](#contents) · [Todos os idiomas](Home) · [Trade Bridge](Trade-Bridge-PT) · [Cookies de comércio](Trade-Cookies-PT)
