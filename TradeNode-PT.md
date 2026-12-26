# Guia do TradeNode

[Todos os idiomas](Home) · [Trade Bridge](Trade-Bridge-PT) · [Cookies de comércio](Trade-Cookies-PT)

Esta página é sobre o **TradeNode**, o serviço que negocia por você nos nossos servidores e é gerenciado no painel web. Ela não é sobre o programa POEFixer no seu PC: esse tem o próprio [guia](wiki_pt).

O painel é em inglês, por isso cada botão e mensagem está escrito aqui exatamente como você o vê lá.

<a name="contents"></a>

## Índice

| Quero… | Abra |
|---|---|
| Saber o que o TradeNode é e faz | [O que é o TradeNode](#tradenode) |
| Configurar do zero até a primeira compra | [Primeira configuração](#tradenode-first-setup) |
| Ligar ou desligar uma função | [Ligue ou desligue qualquer função](#tradenode-switches) |
| Ler os meus resultados | [Visão geral e estatísticas](#tradenode-overview) |
| Adicionar, iniciar, parar ou substituir uma conta do jogo | [Contas do jogo](#tradenode-accounts) |
| Manter as minhas pesquisas quando troco de conta | [Exporte e importe pesquisas](#tradenode-import) |
| Saber por que a conta caiu | [Voltar a entrar sozinha](#tradenode-relogin) |
| Fazer as contas se revezarem sozinhas | [Agenda](#tradenode-schedule) |
| Adicionar pesquisas, grupos, filtros | [Pesquisas e grupos](#tradenode-searches) |
| Pegar anúncios que a pesquisa ao vivo perdeu | [Search refresh](#tradenode-search-refresh) |
| Guardar compras no baú, repor moeda, vigiar o ouro | [Auto-stash e ouro](#tradenode-auto-stash) |
| Anunciar compras na minha loja, olhar o meu baú | [Anúncio na loja e Show stash](#tradenode-shop) |
| Colocar ordens na Casa de Câmbio | [Currency Exchange](#tradenode-exchange) |
| Comprar mais rápido de vendedores distantes | [Velocidade e helpers](#tradenode-regional) |
| Rodar mais pesquisas ao mesmo tempo | [IPs adicionais](#tradenode-ips) |
| Saber por que uma compra falhou | [Trade Logs](#tradenode-logs) |
| Saber por que tantas compras falham, e por que mais à tarde e à noite | [Por que as compras falham](#tradenode-why-lost) |
| Saber por que itens disputados são perdidos | [Itens disputados](#tradenode-popular-items) |
| Saber por que nenhum helper foi usado | [Sem um helper](#tradenode-no-helper) |
| Fazer o comércio voltar a funcionar | [O comércio parou](#tradenode-stopped) |
| Fazer a conta iniciar | [A conta não inicia](#tradenode-not-starting) |
| Receber mensagens no Discord ou no Telegram | [Notificações](#tradenode-notifications) |
| Pagar, renovar, usar um voucher | [Cobrança](#tradenode-subscriptions) |
| Proteger a minha conta web | [Segurança da conta web](#tradenode-security) |
| Falar com o suporte, ler respostas rápidas | [Atualizações, suporte e perguntas](#tradenode-help) |

<a name="tradenode"></a>

## O que é o TradeNode

O TradeNode mantém o seu personagem online nos nossos servidores e compra por você, para Path of Exile 2 e Path of Exile 1. O painel os chama de **POE2** e **POE1**.

- Não há nada para instalar nem cliente do jogo para rodar. Você precisa de um navegador.
- Depois que as suas pesquisas são iniciadas, você pode fechar o painel e desligar o computador.
- O programa POEFixer não precisa estar rodando, e você não precisa dele para usar o TradeNode.
- O painel fica em [poefixer.trade](https://poefixer.trade).

O personagem não precisa estar online no seu PC. E não deve estar: o próprio TradeNode entra na conta, e só uma sessão pode usar uma conta do jogo por vez.

Cada jogo tem a própria assinatura. Uma assinatura roda uma conta do jogo por vez. Com uma assinatura para cada jogo, uma conta de POE2 e uma de POE1 rodam ao mesmo tempo.

<a name="tradenode-features"></a>

### O que o TradeNode faz

Tudo isto roda nos nossos servidores. O seu computador pode estar desligado e o jogo fechado.

- Entra na sua conta do jogo e mantém o personagem online.
- Acompanha as suas pesquisas ao vivo do site de comércio oficial e tenta comprar cada anúncio novo: o personagem viaja até o vendedor, compra o item e volta para casa.
- Compra de vendedores distantes por meio de um [helper](#tradenode-regional) perto deles, onde houver um disponível.
- Guarda as compras no seu baú ou no baú da guilda, mantém as células da mochila que você protege e repõe moeda nelas ([Auto-stash](#tradenode-auto-stash)).
- Para quando o ouro fica abaixo do seu **Minimum gold**.
- Anota cada tentativa nos [Trade Logs](#tradenode-logs), com o resultado e o motivo.
- Faz as suas contas salvas se revezarem pelo relógio ([Agenda](#tradenode-schedule)).
- Avisa você sobre compras e problemas no Discord, no Telegram ou no painel ([Notificações](#tradenode-notifications)).
- Só POE2: anuncia as compras na sua loja e coloca ordens na [Currency Exchange](#tradenode-exchange).

![Estatísticas de compra do TradeNode com totais e compras por cidade do vendedor](https://i.imgur.com/Ur6KgT3.png)

O TradeNode não pode prometer uma compra: outro comprador sempre pode chegar primeiro. Ele não tem um teto de gastos, então defina os seus limites de preço nas próprias pesquisas.

<a name="tradenode-does-not"></a>

### O que o TradeNode não faz

- Ele só negocia. Não há criação de itens, nem radar ou outra sobreposição, nem plugins, e ele não joga por você. Essas são funções dos programas [POE2Fixer](wiki_pt) e [POE1Fixer](POE1Fixer-PT) no seu PC.
- Não há Compra manual como nos programas. Ele compra só o que é anunciado depois que uma pesquisa foi iniciada, não o que já está à venda.
- Não há teto de gastos.
- Não há configuração de proxy, e você não pode escolher onde fica um endereço IP. Você não precisa de proxy: a conta entra a partir dos nossos servidores, não da sua conexão.
- Duas contas do mesmo jogo não podem negociar ao mesmo tempo.

<a name="tradenode-games"></a>

### Como POE2 e POE1 diferem

| Recurso | POE2 | POE1 |
|---|---|---|
| Site de comércio para pesquisas e POESESSID | pathofexile2.com | www.pathofexile.com |
| **Game realm** | Todos os reinos que o painel lista; **Texas (US)** é marcado como **Best** | **Texas (US)** |
| Anunciar itens comprados na sua loja | Sim | Não |
| **Show stash** | Sim | Não |
| Seção **Currency Exchange** | Sim | Não |
| **Force Teleport** | Sim | Quando é oferecido no painel |
| Abas do baú que podem receber compras | As abas que você nomear | As abas Normal, Premium e Quad que você nomear |
| Baú da guilda | Sim | Quando é oferecido no painel |

Um POESESSID copiado para um jogo não funciona no outro.

<a name="tradenode-switch-game"></a>

### Troque entre POE2 e POE1

O painel mostra um jogo por vez. Para trocar, abra **Overview** e clique em **POE2** ou **POE1** em **TradeNode game**. O selo ao lado do título da página mostra o jogo escolhido.

Com uma assinatura para cada jogo, é só isso: a conta de cada jogo roda por conta própria.

Uma assinatura roda uma conta por vez. Para movê-la para o outro jogo:

1. Clique em **Stop & release** na conta em execução e espere até ela mostrar **Stopped**.
2. Escolha o outro jogo em **TradeNode game**.
3. Abra **Game accounts** e clique em **Start** em uma conta desse jogo. A assinatura muda sozinha.

Se o painel disser que a conta anterior está terminando o último trabalho, clique em **Start** de novo alguns segundos depois. Se a mensagem continuar, veja [Uma conta está terminando o último trabalho](#tradenode-last-work).

[Voltar ao índice](#contents)

<a name="tradenode-first-setup"></a>

## Primeira configuração

Você precisa de: uma conta web, uma assinatura do TradeNode, uma conta do jogo com um personagem, o **POESESSID** dessa conta e moeda e ouro no jogo.

<a name="tradenode-register"></a>

### Registre-se e entre

1. Abra [poefixer.trade/account/register](https://poefixer.trade/account/register).
2. Digite o seu endereço de e-mail e uma senha de pelo menos 10 caracteres, ou clique em **Continue with Google**.
3. Abra o link do e-mail de confirmação. Ele funciona por 24 horas.

Até o endereço ser confirmado, você não pode comprar, adicionar uma conta do jogo nem iniciá-la. Se o e-mail não chegou, olhe na pasta de spam e depois clique em **Send the link again** no painel.

Não consegue entrar: clique em **Forgot your password?** na página de login. Se a autenticação em duas etapas estiver ligada, você também precisa do código do seu aplicativo autenticador ou de um código de recuperação.

O e-mail traz um link que funciona por uma hora. Escolher uma nova senha por ele também confirma o seu endereço de e-mail, se ainda não estava confirmado. O e-mail de confirmação anterior deixa de ser necessário: o link dele diz "This link is no longer valid", e você pode ignorar isso.

<a name="tradenode-prepare"></a>

### Prepare a conta do jogo

Faça isto uma vez no cliente normal do jogo e depois saia do jogo.

1. POE2: compre você mesmo um item de Ange. Até essa primeira compra ser feita à mão, toda compra do serviço termina como **Buy failed**.
2. Tire os itens de missão da mochila.
3. Coloque a moeda com que as suas pesquisas pagam na mochila, ou em uma aba do baú de onde o TradeNode possa repô-la.
4. Tenha ouro suficiente. Cada compra custa ouro.
5. Deixe o personagem no próprio esconderijo.
6. Saia do jogo. Só uma sessão pode usar a conta por vez.

A **Overview** do painel mostra a mesma lista de verificação para POE2. Para compras rápidas, siga também [estas configurações](#tradenode-fast-setup).

<a name="tradenode-add-account"></a>

### Adicione a conta e inicie-a

1. Abra **Billing**. Em **Subscription**, clique em **Buy 30 days for POE2** ou **Buy 30 days for POE1**, ou [use um voucher](#tradenode-vouchers).
2. Na **Overview**, escolha o jogo em **TradeNode game**.
3. Abra **Game accounts**. Em **Add a game account**, preencha **Name** (só para você), **Game account email** e **Game account password**. Não é possível entrar pelo Steam: a conta do jogo precisa ter e-mail e senha próprios.
4. Escolha o **Game realm**. Para POE2, mantenha **Texas (US)**, marcado como **Best**. Um reino fora dos EUA deixa as compras muito mais lentas, e o painel pede que você confirme.
5. Deixe marcado **Save this password so the account can sign itself back in**. Sem isso, você digita a senha a cada inicialização e depois de cada sessão perdida.
6. Clique em **Add account** e depois em **Start**.
7. Se o cartão mostrar **Code needed**, digite em **Sign-in code** o código que o jogo enviou por e-mail e clique em **Send the code**.
8. Se mostrar **Character needed**, clique no personagem que vai jogar.
9. Espere aparecer **Online**.

<a name="tradenode-first-search"></a>

### Adicione a primeira pesquisa

1. Copie o **POESESSID** da mesma conta do jogo. Veja [como copiá-lo](Trade-Cookies-PT#copy). Para POE2, copie de pathofexile2.com; para POE1, de www.pathofexile.com. Continue conectado lá: sair da conta inutiliza o POESESSID.
2. Abra **Trade**, abra a conta e cole o valor em **POESESSID**, no cabeçalho dela. Clique fora do campo para salvar.
3. No site de comércio, monte uma pesquisa bem específica com um limite de preço e copie o endereço dela.
4. Em **Trade**, clique em **Add a search** (a lupa com um mais), cole o endereço em **Live search address** e clique em **Save and close**.
5. Confira o [Auto-stash](#tradenode-auto-stash) e o **Minimum gold**. Em uma conta nova, o Auto-stash está ligado e pode usar qualquer aba do baú, e o **Minimum gold** é 50.000. Com menos ouro, a conta é parada.
6. Clique em **Start this search**. Ela está funcionando quando mostra **Monitoring**.
7. Depois da primeira tentativa, clique em **Trade log of this account** e leia o resultado.

Comece com uma pesquisa. Adicione outras quando as compras derem certo.

[Voltar ao índice](#contents)

<a name="tradenode-switches"></a>

## Ligue ou desligue qualquer função

As configurações são salvas sozinhas, a menos que a tabela diga o contrário.

| Função | Ligar | Desligar |
|---|---|---|
| Uma conta do jogo | **Game accounts** → **Start** | **Stop & release** |
| Uma pesquisa | **Trade** → **Start this search** na linha dela | **Stop this search** |
| Todas as pesquisas de uma conta ou de um grupo | **Start every search of this account**, **Start every search in this group** | O mesmo botão enquanto alguma delas está rodando |
| Voltar a entrar sozinha | Marque **Save this password so the account can sign itself back in**; defina **Attempts after a session drop** acima de 0 | Coloque **Attempts after a session drop** em 0 |
| Agenda | **Game accounts** → **Schedule** → **Manual** ou **Auto**, **Save schedule** | **Off**, **Save schedule** |
| Filtro de moeda | **Edit this search** → **Enable currency filter** | Desmarque |
| Search refresh de uma pesquisa | **Edit this search** → **Also refresh this search** | Desmarque |
| POESESSID próprio de um grupo | **Group settings** → **POESESSID for this group** | **Remove this group’s POESESSID** |
| IP próprio de um grupo | **Group settings** → **Group IP** → **Auto** ou um IP | **Common IP** |
| **Force Teleport** | Marque nas configurações de comércio da conta | Desmarque |
| Auto-stash | **Deposit the backpack into the stash after buying** | Desmarque |
| Uma célula protegida | Clique na célula em **Protected inventory slots** | Clique em uma célula anterior, ou em **Clear all** |
| Moeda em uma célula protegida | Clique com o botão direito na célula (segure-a no celular) → escolha a moeda → **Apply** | Botão direito → **Clear** |
| Parar com pouco ouro | **Minimum gold** acima de 0 | 0 |
| Anúncio na loja de uma pesquisa (POE2) | **Edit this search** → **List the bought item in my shop** | Desmarque |
| Anúncio na loja de um grupo (POE2) | **Group settings** → **Shop listing for this group** | Desmarque |
| Janela do baú (POE2) | **Show stash** no cabeçalho da conta | Desmarque |
| Currency Exchange (POE2) | **Currency Exchange** → **Options** → **The rules run on this account**, e pelo menos uma regra ligada. A caixa vem marcada | Desmarque |
| Casa de câmbio sem comércio (POE2) | **Start exchange only** | **Turn trading back on** |
| Um helper que você comprou | **Helpers** → **Use this helper for my purchases** | Desmarque |
| Uma vaga de Super Helper | **Helpers** → **Use this slot for my purchases** | Desmarque |
| Renovação automática de uma assinatura | **Billing** → **Renew POE2 automatically from my balance**, o mesmo para POE1 | Desmarque |
| Renovação automática de um IP adicional | **Auto-renew** no IP | Desmarque |
| Mensagens sobre um evento | **Notifications** → marque o evento na coluna Discord, Telegram ou pop-up | Desmarque |
| Pop-ups no painel | **Show pop-ups on this panel** | Desmarque |
| Login em duas etapas | **Settings** → **Set up authenticator** | **Turn off two-factor** |

Os helpers incluídos na sua assinatura não têm chave de ligar e desligar: são usados sozinhos.

[Voltar ao índice](#contents)

<a name="tradenode-easy"></a>
<a name="tradenode-overview"></a>

## Visão geral e estatísticas

**Overview** é a primeira página do painel. Ela tem a escolha de **TradeNode game**, o estado da sua assinatura, a lista de verificação da configuração (POE2) e **Purchase statistics**.

**Purchase statistics** cobre os últimos 15 dias do jogo escolhido: tentativas, compras, falhas, taxa de sucesso, tempo médio, onde você compra, por onde as compras passaram, quanto você gastou e a atividade por dia.

Como ela conta:

- Anúncios que foram pulados não são tentativas.
- Uma compra que outro cliente do TradeNode fez primeiro não é contada como falha sua.
- Contas que você excluiu continuam incluídas.
- O histórico que você limpou com **Clear Trade Logs** não é contado.

O painel se atualiza sozinho. Você não precisa recarregá-lo.

O menu: **Overview**, **Game accounts**, **Trade**, **Currency Exchange** (POE2), **Notifications**, **Billing**, **Helpers**, **Settings**, **Changelog**.

[Voltar ao índice](#contents)

<a name="tradenode-accounts"></a>

## Contas do jogo

Você pode salvar até 10 contas do jogo para cada jogo. Uma conta de um jogo roda por vez, com um dos personagens dela. Com duas ou mais, o painel mostra blocos; **Runs now** marca a que está rodando.

Duas contas do mesmo jogo nunca rodam juntas, nem com duas assinaturas. Uma segunda assinatura é para o outro jogo: aí uma conta de POE2 e uma de POE1 rodam ao mesmo tempo.

- Adicionar outra: preencha **Add a game account** de novo.
- Rodar outra: clique em **Stop & release** na que está rodando, espere **Stopped** e clique em **Start** na outra. Ou use a [Agenda](#tradenode-schedule).
- A outra é recusada porque a conta anterior "is finishing its last work" (está terminando o último trabalho): clique em **Start** de novo depois de 10 segundos. Se depois de dois minutos ainda for recusada: inicie de novo a conta que rodou por último, com as pesquisas dela desligadas, pare-a quando ela estiver **Online** e depois inicie a que você quer. [Passo a passo](#tradenode-last-work).
- Substituir uma: clique em **Stop & release** e depois em **Delete**. Os dados de login salvos dela são removidos junto. A próxima conta que você adicionar para esse jogo começa com uma cópia das configurações, grupos e pesquisas dela, desligados. O POESESSID não é copiado: cole o da conta nova. Confira a liga das pesquisas antes de iniciá-las.
- Manter as duas contas e levar as pesquisas: [exporte-as e importe-as](#tradenode-import) na outra conta.
- Jogar com outro personagem: clique em **Choose a different character next time** na conta em execução e depois em **Stop & release** e **Start**. O painel pergunta qual personagem usar. Em uma conta parada, esvazie o campo **Character** em **Account & session**.
- Mudar o nome, o reino, o e-mail ou a senha: pare a conta e abra **Account & session**. As mudanças são salvas sozinhas. Em uma conta salva, você não precisa preencher nada ali: **New game account email** e **New password** sempre aparecem vazios, e vazio mantém os dados salvos. Só **Name** não pode ficar vazio. Se o painel disser "Enter a name of 1–64 characters", recarregue a página e o nome salvo volta; até lá, **Start** é recusado.
- Remover a senha salva: pare a conta e clique em **Forget the saved password**. Depois disso, a conta não consegue mais voltar a entrar sozinha.

Se **Stop & release** não fizer nada, ou o botão voltar atrás, recarregue a página e clique de novo.

<a name="tradenode-last-work"></a>

### Uma conta está terminando o último trabalho

Uma assinatura roda uma conta por vez, por isso ela passa de uma conta para outra: entre as suas contas de um mesmo jogo, e entre POE2 e POE1 quando uma só assinatura serve aos dois. Logo depois de **Stop & release**, o painel pode recusar **Start** na conta seguinte: "The account that used your subscription before is finishing its last work." (A conta que usava a sua assinatura antes está terminando o último trabalho.) É a conta que rodou por último, seja de que jogo for.

Por alguns segundos isso é normal: clique em **Start** de novo depois de 10 segundos. Se havia uma compra em andamento quando você clicou em **Stop & release**, a conta a termina primeiro, e demora um pouco mais.

Se depois de dois minutos ainda for recusada:

1. Em **Trade**, na conta que rodou por último, clique em **Stop every search of this account**. Caso contrário, as pesquisas dela voltam a comprar assim que ela estiver **Online**. 10 minutos depois de parar a conta, elas se desligam sozinhas: deixe-as então desligadas. Se a conta for do outro jogo, escolha antes esse jogo: **Overview** → **TradeNode game**.
2. Em **Game accounts**, clique em **Start** nessa conta e espere até ela mostrar **Online**.
3. Clique em **Stop & release** e espere até ela mostrar **Stopped**.
4. Clique em **Start** na conta que você quer. Se a mensagem aparecer mais uma vez, clique em **Start** de novo depois de 10 segundos.

Se isso não ajudar, escreva ao suporte e diga o nome das duas contas.

<a name="tradenode-account-states"></a>

### Estados da conta

| Estado | O que significa | O que fazer |
|---|---|---|
| **Stopped** | A conta não está rodando. | Clique em **Start**. |
| **Starting** | Está entrando. Em geral leva menos de um minuto. | Espere. |
| **Code needed** | O jogo enviou um código por e-mail. | Digite-o em **Sign-in code** e clique em **Send the code**. |
| **Character needed** | O jogo pergunta com qual personagem jogar. | Clique no personagem. A lista pode levar alguns segundos. |
| **Password needed** | A senha é necessária de novo e não está salva. | Digite-a e clique em **Sign in**. |
| **Online** | O personagem está no jogo. | Nada. As pesquisas podem rodar. |
| **Failed** | O login ou a sessão falhou. O cartão mostra o motivo. | Leia o motivo, confira o e-mail, a senha e o reino, clique em **Stop & release** e depois em **Start**. |
| **Blocked** | Não vai tentar de novo sozinha. O cartão mostra o motivo. | Resolva o motivo, clique em **Stop & release** e depois em **Start**. |
| **Out of touch** | O painel perdeu o contato com o servidor que roda a conta. Você vê o último estado conhecido. | Espere: ele volta sozinho. Se durar, escreva ao suporte. |

**Recent activity**, no cartão, lista o que aconteceu. A aba **Session** mostra logins e desconexões, **Trade** mostra compras e paradas. As anotações sobre comércio, inícios e paradas ficam por 7 dias, as outras por 24 horas. **Clear** esvazia apenas a aba em que você está.

<a name="tradenode-relogin"></a>

### Voltar a entrar sozinha

Quando a sessão do jogo cai, a conta entra de novo sozinha. Você não precisa clicar em **Start** toda vez. Uma queda de vez em quando é normal: os servidores do jogo encerram sessões, e depois de uma viagem que falhou no vendedor a conta também pode ter que entrar de novo.

Duas configurações no cartão da conta em **Game accounts**, em **Automatic re-sign-in**:

- **Attempts after a session drop**: de 0 a 20, 3 no início. 0 desliga. Se a conta fica muito tempo offline, aumente.
- **Wait between attempts**: de 3 a 120 segundos, 10 no início.

Isso só funciona por completo com a senha salva. Um código ou a escolha de personagem pedidos pelo jogo ainda precisam de você: o cartão mostra, e uma mensagem **Waiting for you** é enviada.

Enquanto isso, as pesquisas em execução esperam como **Paused**. Se o personagem não voltar ao jogo em 10 minutos, as pesquisas são desligadas e você recebe uma mensagem **Searches stopped**. Inicie-as você mesmo de novo. No POE1, o tempo em que a conta está entrando de novo sozinha não conta.

Ela não voltou sozinha? Abra **Recent activity** → **Session** no cartão e procure o motivo:

| Motivo | O que fazer |
|---|---|
| Todas as tentativas foram usadas. A contagem só recomeça depois que a conta passou um minuto no jogo. | Clique em **Start**. Aumente **Attempts after a session drop**. |
| **Attempts after a session drop** está em 0 | Coloque acima de 0 e clique em **Start**. |
| A senha não está salva, ou é preciso um código ou um personagem | Responda no cartão. Salve a senha. |
| Alguém entrou na conta | Saia do jogo nesse lugar e clique em **Start**. |
| O jogo limita os logins | Espere alguns minutos e clique em **Start** uma vez. |
| O texto diz que o terreno da área nunca foi aprendido | O personagem está em um lugar em que o serviço não consegue entrar. No cliente do jogo, leve-o ao próprio esconderijo, saia do jogo e clique em **Start**. |

Se cair de novo e de novo sem um motivo que você possa ver, escreva ao suporte com o texto e a hora.

<a name="tradenode-play-yourself"></a>

### Jogue com a conta você mesmo

1. Clique em **Stop & release** e espere **Stopped**.
2. Jogue. As suas pesquisas esperam como **Paused**.
3. Saia do jogo e clique em **Start**.

Se a conta voltar ao jogo em 10 minutos, as pesquisas continuam. Caso contrário, são desligadas e você as inicia de novo.

Se você entrar no jogo sem parar a conta antes, o jogo encerra a sessão do TradeNode, e uma compra em andamento pode ser perdida. Com uma agenda ligada, **Stop & release** só vale até a próxima janela começar.

[Voltar ao índice](#contents)

<a name="tradenode-schedule"></a>

## Agenda

O cartão **Schedule** em **Game accounts** inicia e para as suas contas do jogo escolhido em horários definidos, todos os dias. Os horários estão no fuso do seu navegador.

1. Escolha o modo: **Off**, **Manual** ou **Auto**.
2. **Manual**: clique em **Add a window** para uma conta e escolha **From** e **To**. Uma janela dura pelo menos 30 minutos, pode passar da meia-noite, e uma conta pode ter até 6.
3. **Auto**: o dia é dividido igualmente entre as contas, a partir das 00:00. Mude a ordem com as setas. Desmarque **Takes part** para deixar uma conta de fora.
4. Clique em **Save schedule**. Passa a valer em até um minuto. **Undo changes** descarta o que você não salvou.

Uma conta precisa estar marcada como **Ready**. Se ela mostrar **Sign in once first**: salve a senha dela, clique em **Start** à mão, digite o código, escolha o personagem, espere **Online** e depois pare-a.

Bom saber:

- **Stop & release** vale até a próxima janela começar.
- Durante uma janela, você não pode iniciar à mão outra conta do mesmo jogo.
- Uma conta iniciada à mão em um horário livre roda até a próxima janela.
- Com uma assinatura, as janelas de POE1 e POE2 não podem se sobrepor, e **Auto** ocupa o dia inteiro.

<a name="tradenode-schedule-failed"></a>

### Um login agendado falhou

Você recebe a mensagem **Scheduled sign-in failed**. Nada mais inicia nessa janela. A próxima conta inicia no horário dela.

| Motivo | O que fazer |
|---|---|
| Sem senha salva | Salve a senha no cartão da conta. |
| Não ficou online em 10 minutos | Abra o cartão: pode ser preciso um código, um personagem ou uma senha. A conta espera a sua resposta até o fim da janela. |
| O login terminou | Leia o motivo no cartão, resolva-o e clique em **Start** à mão uma vez. |
| A assinatura não está ativa ou está congelada | Veja [Cobrança](#tradenode-subscriptions). Nesse caso nenhuma mensagem é enviada: o cartão **Schedule** mostra. |
| A assinatura está sendo usada pelo outro jogo | Pare a conta do outro jogo, afaste as janelas uma da outra ou adicione uma assinatura para este jogo. |
| A conta anterior ainda estava parando, ou o servidor não pôde recebê-la | A agenda continua tentando enquanto a janela durar. Se a conta ainda assim não ficar online, clique em **Start** à mão. Se repetir, escreva ao suporte. |

[Voltar ao índice](#contents)

<a name="tradenode-searches"></a>

## Pesquisas e grupos

Tudo aqui está em **Trade**, no painel da conta do jogo. Os botões são ícones: deixe o ponteiro sobre um para ver o nome. As configurações são salvas sozinhas.

<a name="tradenode-add-search"></a>

### Adicione e inicie uma pesquisa

1. Clique em **Add a search** e cole o endereço em **Live search address**.
2. Opcional: **Description** (só você vê) e **Group**.
3. Clique em **Save and close** e depois em **Start this search**.

Endereços aceitos:

| Jogo | Endereço |
|---|---|
| POE2 | `https://pathofexile2.com/trade/search/poe2/<league>/<search>` |
| POE1 | `https://www.pathofexile.com/trade/search/<league>/<search>` |

- O site de comércio do Path of Exile 2 mudou para pathofexile2.com. Um endereço copiado do antigo (www.pathofexile.com/trade2) ainda é aceito, mas um POESESSID de lá não: veja [POESESSID](#tradenode-poesessid).
- A liga no endereço precisa ser a liga do seu personagem.
- Uma pesquisa de um jogo não pode ser adicionada a uma conta do outro.
- Se o painel disser que o endereço é longo demais, remova alguns filtros no site de comércio e copie o novo endereço.
- Uma pesquisa só inicia enquanto o personagem está **Online**.
- **Edit this search** a altera, **Log for this search** mostra as tentativas dela, **Remove this search** a apaga.

Mantenha cada pesquisa bem específica e defina o limite de preço no site de comércio. Não há teto de gastos.

<a name="tradenode-same-item"></a>

### Duas pesquisas encontram o mesmo item

Elas não atrapalham uma à outra, e nada é comprado duas vezes. Uma conta vai atrás de um item por vez. A pesquisa que relata o item primeiro inicia a viagem, e o mesmo item vindo de outra pesquisa é ignorado. Você não precisa apagar nenhuma delas.

Um item que aparece enquanto a conta está ocupada com outra compra:

- POE2: o mais novo é guardado e tentado assim que a conta ficar livre de novo, se só tiverem passado alguns segundos. Os outros são pulados.
- POE1: ele é pulado.

Por isso, menos pesquisas, e mais específicas, deixam a conta livre para os itens que você mais quer.

<a name="tradenode-limits"></a>

### Quantas pesquisas

- 20 pesquisas rodam ao mesmo tempo em cada endereço IP, e 20 com cada POESESSID. A sua assinatura traz um endereço IP.
- Para rodar mais, um grupo precisa de um [IP adicional](#tradenode-ips) e também do próprio POESESSID. Um sem o outro não ajuda.
- Uma conta guarda até 100 grupos. Até 10 deles podem ter o próprio POESESSID.
- O painel mostra quantas pesquisas a conta pode guardar, como "… of … searches", abaixo da lista. Pesquisas paradas também contam. É o número que você pode guardar, não o número que roda ao mesmo tempo. Você não precisa preenchê-lo: algumas boas pesquisas bastam. Uma conta pode guardar até 180 pesquisas. Se já tiver mais, todas ficam, mas você só pode adicionar uma nova quando restarem menos de 180.
- Um cliente pode ter até 8 IPs adicionais.

O próprio site de comércio permite cerca de 20 pesquisas ao vivo para cada POESESSID. Uma pesquisa ao vivo aberta no seu navegador com o mesmo POESESSID ocupa um desses lugares: feche-a.

<a name="tradenode-poesessid"></a>

### POESESSID

O POESESSID no cabeçalho da conta precisa pertencer à mesma conta do jogo em que o TradeNode entra. Copie apenas o valor: veja [como copiá-lo](Trade-Cookies-PT#copy).

- Para POE2, copie de pathofexile2.com; para POE1, de www.pathofexile.com.
- O comércio do Path of Exile 2 mudou de www.pathofexile.com para pathofexile2.com. Um POESESSID do site antigo não funciona mais para POE2: pesquisas ou viagens terminam como **POESESSID refused**. Entre em pathofexile2.com, copie um novo e cole-o no cabeçalho da conta e em cada grupo que tem o seu.
- Clique fora do campo para salvar. O botão de olho mostra o valor salvo. Limpar o campo o remove.
- Continue conectado no site de comércio no navegador de onde você o copiou. Sair da conta ali encerra o POESESSID.
- Se o site de comércio o recusar depois, por exemplo após uma atualização do jogo, entre lá novamente e copie um novo.

Um grupo pode ter o próprio POESESSID, de outra conta de comércio: abra **Group settings** e cole-o em **POESESSID for this group**. As pesquisas ao vivo do grupo o usam. As compras são sempre feitas pela conta do jogo que está conectada. **Remove this group’s POESESSID** o apaga; o painel avisa antes se pesquisas fossem parar.

Uma chave cinza no cabeçalho do grupo significa que ele tem o próprio POESESSID. Uma chave vermelha significa que o site de comércio o recusou: cole um novo e inicie o grupo novamente. Veja também [POESESSID de um grupo](Trade-Cookies-PT#group-poesessid).

<a name="tradenode-groups"></a>

### Grupos

- **Add a group** cria um. Os nomes precisam ser diferentes.
- **Start every search in this group** inicia todas as pesquisas dele. Enquanto alguma estiver rodando, o mesmo botão as para.
- Arraste uma pesquisa para o cabeçalho de um grupo para movê-la, ou para **Ungrouped** para tirá-la. Arraste um grupo pela alça para reordenar.
- **Group settings** (a engrenagem) reúne **Name**, **POESESSID for this group**, **Group IP** quando você tem um IP adicional, **Shop listing for this group** (POE2), **Export group** e **Delete group and its searches**.
- A exclusão pergunta mais uma vez: **Delete group** apaga o grupo com as pesquisas, **Keep it** cancela.

<a name="tradenode-currency-filter"></a>

### Filtro de moeda

1. Abra **Edit this search** e marque **Enable currency filter**. Na primeira vez, leia o aviso e clique em **I understand**.
2. Clique em **+ Add currency** para cada moeda com que você paga, até 8.
3. Defina **Min** e **Max**. 0 significa sem limite. Os dois extremos estão incluídos.
4. Marque **Apply** em cada linha que você quer usar.

Um item com preço em uma moeda sem linha marcada não é comprado. A pesquisa ainda recebe essas ofertas, então isso não substitui os filtros do site de comércio: uma pesquisa ampla demais ainda pode ficar **Rate limited**.

O filtro não atrasa a viagem até o vendedor: o preço vem junto com a oferta, que o TradeNode lê de qualquer forma. Mas uma oferta que o filtro recusa também precisa ser lida, e enquanto isso a próxima oferta da mesma conta espera. Por isso, defina o limite de preço também na pesquisa do site de comércio e deixe este filtro como proteção.

Para desligar, desmarque **Enable currency filter**.

<a name="tradenode-force-teleport"></a>

### Force Teleport

**Force Teleport** é uma caixa de seleção nas configurações de comércio da conta. Uma conta nova vem com ela marcada. No POE1, ela só aparece quando é oferecida. O TradeNode ainda tem essa função.

- **Desligada**: o personagem pede uma viagem comum. Se o jogo responder que outro comprador já está comprando o item, ele pede mais uma vez e vai assim mesmo. O registro então mostra **Travel requests: 2**.
- **Ligada**: ele pede para ir assim mesmo de imediato, sem a requisição comum.

Então esses itens são tentados nos dois casos. Isso não torna o item seu: o primeiro comprador costuma ficar com ele. Desligar a opção também não traz mais itens para você: nos nossos dados não vimos diferença nenhuma.

O risco é seu. O programa POEFixer avisa sobre a mesma função: ela pode levar a um banimento permanente da conta do jogo.

<a name="tradenode-search-refresh"></a>

### Search refresh

Uma pesquisa ao vivo só fica sabendo de um anúncio no momento em que o site de comércio o divulga. Com o Search refresh, o TradeNode também repete a pesquisa sozinho, como se você clicasse em Search no site de comércio, a cada poucos segundos ou até uma vez por minuto, e compra os anúncios que acabaram de aparecer.

- É uma segunda olhada, não uma mais rápida. A pesquisa ao vivo continua ligada e ainda fica sabendo primeiro da maioria dos anúncios. O Search refresh pega os que ela perdeu.
- Só anúncios novos são comprados: os feitos nos últimos minutos. O que já estava anunciado quando a atualização começou é pulado.
- Depois de uma interrupção de mais de 10 minutos (uma espera, ou a conta fora do jogo), ele começa de novo. O que foi anunciado durante a interrupção também é pulado.
- A pesquisa mantém o lugar dela entre as 20 pesquisas rodando. O Search refresh não ocupa nenhum lugar a mais.
- O [filtro de moeda](#tradenode-currency-filter) da pesquisa vale também para esses anúncios.

Para ligar:

1. Abra **Edit this search**.
2. Marque **Also refresh this search**. Isso é salvo sozinho.
3. Inicie a pesquisa e a conta, se estiverem paradas. O Search refresh funciona enquanto o personagem está no jogo.

Uma pesquisa em cada endereço IP pode ser atualizada, porque o site de comércio limita com que frequência uma pesquisa pode ser repetida:

- Pesquisas sem grupo e grupos sem IP próprio usam o IP da sua assinatura, então têm uma única pesquisa atualizada para todos eles.
- Cada grupo com o próprio [IP adicional](#tradenode-ips) pode ter mais uma.
- Marcar a chave em outra pesquisa do mesmo IP passa o Search refresh para ela. A linha abaixo da chave diz qual pesquisa está com ele agora.
- O TradeNode escolhe a frequência das verificações pelos limites que o site de comércio informa, e desacelera sozinho. Você não pode ajustar isso.
- Pesquisar no site de comércio pelo seu navegador com a mesma conta usa a mesma cota. As verificações ficam mais lentas enquanto você faz isso.
- Uma pesquisa bem específica funciona melhor: cada verificação vê só os 100 anúncios mais novos da pesquisa.

Uma pesquisa atualizada tem uma etiqueta abaixo do estado dela. Deixe o ponteiro sobre a etiqueta para ler mais. Quando o Search refresh espera ou falha, a linha abaixo de **Also refresh this search** também diz o motivo.

| Etiqueta | O que significa | O que fazer |
|---|---|---|
| "every 12 s", verde | O Search refresh está verificando, mais ou menos com essa frequência. A etiqueta também mostra a última verificação, quantos anúncios novos foram encontrados e quantos foram comprados. | Nada. |
| A mesma, amarela | Outra coisa está usando as pesquisas deste IP ou deste POESESSID no site de comércio, por exemplo uma aba do navegador. As verificações ficam mais lentas. | Feche as abas do site de comércio que usam esta conta. |
| **Refresh** | Está iniciando, a pesquisa está parada ou a conta está fora do jogo. | Inicie a pesquisa e a conta. |
| **Refresh paused** | A conta não pode comprar agora. Ou o site de comércio limita quantos anúncios podem ser abertos, e a pesquisa ao vivo vai primeiro. | Nada. Ele continua sozinho. |
| **Refresh waits** | O site de comércio pediu para ir mais devagar. A etiqueta diz quando as verificações continuam. | Espere. Parar e iniciar não encurta isso. |
| **Refresh failed** | O Search refresh não está funcionando. A etiqueta diz o motivo. | Veja abaixo. |

**Refresh failed**, conforme o que a etiqueta diz:

- O site de comércio não aceitou esta pesquisa, ou o link está em um formato antigo: abra o link no site de comércio, clique em Search lá e cole o novo endereço em **Live search address**.
- O site de comércio recusou o pedido de pesquisa: ele tenta de novo sozinho. Se durar, cole um [POESESSID](#tradenode-poesessid) novo.
- O site de comércio não está respondendo a pedidos de pesquisa: ele tenta de novo sozinho.
- A pesquisa não está conectada: olhe o estado da pesquisa em [Estados de uma pesquisa](#tradenode-search-states).

Os mesmos problemas são anotados em **Recent activity** → **Trade**, no cartão da conta, assim como cada anúncio novo que o Search refresh vai comprar.

A chave fica cinza quando não pode ser ligada. A linha abaixo dela diz o motivo:

- "Your trade node needs an update for search refresh": o servidor da sua conta está sendo atualizado. Tente de novo mais tarde.
- "Search refresh is switched off for now": nós o desligamos para todos por um tempo. A sua escolha é mantida e volta a valer depois.
- "Search refresh is not available for Path of Exile 1 yet": por enquanto, ele funciona só para POE2.

<a name="tradenode-import"></a>

### Exporte e importe pesquisas

As pesquisas pertencem a uma conta do jogo. Para levá-las a outra, exporte-as lá e importe-as aqui. Você não precisa adicioná-las à mão.

1. Em **Trade**, na conta antiga, clique em **Export all groups and searches**. Um arquivo é salvo. Faça isso antes de excluir uma conta.
2. Na conta nova, clique em **Import searches**, escolha o arquivo e clique em **Import**.
3. Cole o POESESSID da conta nova no cabeçalho dela e também em cada grupo que tinha o seu.
4. Confira as ligas e depois inicie as pesquisas.

O arquivo contém os grupos, os endereços das pesquisas, as descrições e os filtros de moeda delas. Ele não contém POESESSID, o anúncio na loja, o IP de um grupo, as configurações do Auto-stash nem os contadores.

- **Export group** salva um único grupo.
- **Import searches** também aceita texto colado, incluindo o texto que a exportação do próprio POEFixer copia.
- Pesquisas que a conta já tem, e pesquisas do outro jogo, são puladas.
- Pesquisas importadas ficam paradas. Inicie-as você mesmo.
- Uma importação que passaria dos limites da conta é recusada. Importe menos.

<a name="tradenode-counters"></a>

### Contadores

Cada pesquisa, grupo e conta registra viagens, compras e falhas. A taxa de sucesso é o número de compras dividido pelo de viagens. **Clear this search’s counters** e **Clear these totals** os zeram: clique duas vezes. Isso não mexe nos Trade Logs.

<a name="tradenode-search-states"></a>

### Estados de uma pesquisa

| Estado | O que significa | O que fazer |
|---|---|---|
| **Monitoring** | A pesquisa está ao vivo e espera anúncios. | Nada. |
| **Buying** | Uma compra está em andamento. | Nada. |
| **Connecting** | Está conectando. Várias pesquisas conectam uma depois da outra, com alguns segundos de intervalo. | Espere. |
| **Reconnecting** | O site de comércio derrubou a conexão. | Espere, ela se reconecta sozinha. |
| **Paused** | O personagem não está no jogo, ou está acabando de voltar. | Inicie a conta se você a parou. Depois de 10 minutos, a pesquisa é desligada. |
| **Idle** | A pesquisa está ligada, mas o comércio está retido ou o personagem está fora do jogo. | Leia a faixa acima das pesquisas: [O comércio parou](#tradenode-stopped). |
| **Waiting for a free slot** | O site de comércio recusou mais uma pesquisa ao vivo com este POESESSID. | Feche as pesquisas ao vivo com ele em abas do navegador e em outros programas. A pesquisa inicia sozinha. |
| **Rate limited** | O site de comércio pediu para ir mais devagar. A espera pode durar até cerca de uma hora. | Espere. Reiniciar as pesquisas não a encurta. Use pesquisas em menor número e mais específicas. |
| **POESESSID refused** | O site de comércio não aceitou o POESESSID. | Copie um novo, cole-o no cabeçalho ou no grupo e inicie a pesquisa de novo. |
| **No POESESSID** | Nem a conta nem o grupo têm um. | Cole um. |
| **Search not found** | O site de comércio não conhece essa pesquisa, muitas vezes depois que uma liga terminou. | Abra o endereço no seu navegador. Faça a pesquisa de novo e cole o novo endereço. |
| **Address unavailable** | O endereço IP do grupo não pode ser usado agora. | Em **Group settings**, coloque **Group IP** em **Auto** ou em outro IP. Se repetir, escreva ao suporte. |
| **Connection error** | A conexão falhou. | Espere, ela tenta de novo. Se durar, escreva ao suporte. |
| **Stopped** | A pesquisa está desligada. | Clique em **Start this search**. |

A palavra no topo da conta resume tudo: **Buying** significa que o comércio está ligado, não que uma compra está acontecendo neste momento. **Held** e um **Stopped** vermelho têm uma faixa que diz o motivo.

As pesquisas mostram **Monitoring**, mas chegam poucos itens: abra uma delas no site de comércio como uma pesquisa comum. Se itens novos aparecem ali o tempo todo, o site de comércio está repassando apenas parte deles às pesquisas ao vivo. Isso acontece às vezes, com todo mundo. Deixe as pesquisas rodando, passa sozinho. Nesses momentos, o [Search refresh](#tradenode-search-refresh) dá uma segunda olhada para uma pesquisa em cada IP.

O site de comércio reinicia as pesquisas ao vivo dele de tempos em tempos, muitas vezes uma vez por dia por volta das 03:00 UTC. Aí todas as pesquisas perdem a conexão ao mesmo tempo, e muitas mostram **Rate limited** por cerca de uma hora. Elas voltam sozinhas. Um POESESSID novo, ou parar e iniciar, não encurta isso.

[Voltar ao índice](#contents)

<a name="tradenode-auto-stash"></a>

## Auto-stash e ouro

Essas configurações estão no bloco **Auto-stash** da conta em **Trade**. Uma mudança vale sem parar a conta.

Uma conta nova começa com o Auto-stash ligado: ele guarda quando a mochila passa de 10 %, nenhuma aba é nomeada e **Use any tab with room** está escolhido. Então as compras podem parar em qualquer uma das suas abas até você nomear as suas. Se você excluiu antes uma conta deste jogo, a nova tem as configurações daquela conta no lugar.

<a name="tradenode-stash-setup"></a>

### Ligue o Auto-stash

1. Marque **Deposit the backpack into the stash after buying**.
2. Defina **Deposit when the backpack is over**, de 10 a 80 %.
3. Em **Deposit into**, escolha **Your own stash** ou **The guild stash**.
4. Adicione os nomes das abas, na ordem de uso, em **Deposit into these stash tabs**. Até 20 nomes em cada lista. Digite-os como no jogo.
5. Em **When the target tabs are full**, escolha **Stop and tell me** ou **Use any tab with room**.

O personagem vai para casa depois de cada compra. O armazenamento acontece lá.

Para desligar, desmarque a primeira caixa. Os itens comprados então ficam na mochila, e o comércio para quando não há espaço para o próximo item.

Mais duas configurações:

- **Wait between items**: de 30 a 1000 ms entre dois movimentos no baú, 100 no início. Deixe em 100. Isso não atrasa a compra em si, mas nada é comprado enquanto a conta guarda os itens, então um valor maior custa tempo. Um valor menor economiza muito pouco.
- **Give a purchase this long to confirm**: de 1 a 60 segundos, 10 no início. Também limita a espera até a loja do vendedor abrir, que nunca é menor que 3 segundos. Vale também com o Auto-stash desligado. Se as compras terminam como `purchase_timeout` e a linha aberta mostra **Buy attempts** 1 ou mais, aumente. Quando nenhuma loja apareceu, um tempo maior não ajuda.

<a name="tradenode-protected-cells"></a>

### Mantenha e reponha moeda na mochila

Células protegidas nunca são guardadas no baú. Use-as para a moeda com que as suas pesquisas pagam.

1. Em **Protected inventory slots**, clique em uma célula. Ela e todas as células antes dela ficam protegidas, coluna por coluna. Até 48 células; doze células no canto inferior direito ficam sempre livres para as compras.
2. No POE1, nomeie antes as abas de reposição (passo 4).
3. Clique com o botão direito em uma célula protegida (no celular, segure-a), escolha a moeda na lista, digite a quantidade e clique em **Apply**. A célula é reposta quando tem menos que essa quantidade. 0 significa: só quando está vazia.
4. Em **Refill protected cells from**, escolha o baú e nomeie as abas em **Refill currency from these tabs**.

- Amarelo: a célula espera a moeda dela. Verde: a moeda está lá.
- Outras pilhas da mesma moeda na mochila voltam para a aba de reposição.
- As células protegidas antes dela que ainda não têm moeda recebem a mesma moeda e quantidade. Se uma delas precisa ficar sem moeda, clique nela com o botão direito e clique em **Clear**.
- Uma célula protegida sem moeda é deixada em paz. Use isso para um item de missão que precisa ficar. Qualquer outra coisa que cair ali também fica, inclusive um item que cubra apenas uma dessas células. Esse é o motivo usual pelo qual um item comprado não é guardado. Então dê uma moeda a todas as outras células protegidas.
- Uma célula que ainda tem alguma moeda nunca para o comércio, também quando está abaixo da sua quantidade e as abas de reposição não têm mais. O comércio só para quando uma célula está vazia e nenhuma aba de reposição tem a moeda dela.
- **Clear**, na mesma janela, remove a moeda da célula. **Clear all** remove a proteção de todas as células.

<a name="tradenode-guild"></a>

### Baú da guilda

- Os nomes das abas precisam ser exatamente iguais.
- O seu cargo na guilda precisa permitir adicionar itens à aba e pegá-los para uma reposição.
- Abas que aceitam um único tipo de item, como as de moedas ou de essências, não são usadas para guardar.
- Com **Use any tab with room**, os itens nunca vão para uma aba da guilda que você não nomeou. Quando as abas nomeadas estão cheias, eles vão para o seu próprio baú.
- Um armazenamento no baú da guilda não pode ser desfeito pelo serviço. Outras pessoas da guilda podem pegar os itens.
- POE1: a moeda só é reposta a partir de uma aba Currency da guilda. Se o baú da guilda não puder ser usado, o comércio para; nada vai para o seu próprio baú no lugar. As opções de guilda só aparecem quando são oferecidas.

<a name="tradenode-poe1-tabs"></a>

### Abas do baú no POE1

- As compras vão apenas para abas Normal, Premium e Quad. Os outros tipos nunca são usados.
- Com **Use any tab with room**, as suas outras abas Normal são usadas primeiro, depois as abas Quad. Uma aba Premium só é usada quando você a nomeia.
- Atenção: uma aba pública coloca à venda, pelo preço da aba, o que cai nela. Torne essas abas privadas, ou escolha **Stop and tell me**.

No POE2, **Use any tab with room** pode colocar um item em uma aba para um único tipo de item. Se você não quer isso, escolha **Stop and tell me**.

<a name="tradenode-gold"></a>

### Ouro mínimo

**Minimum gold**, no mesmo bloco, protege o seu último ouro. É 50.000 no início. Quando o saldo cai abaixo dele, a conta é parada e você recebe uma mensagem.

Para continuar: consiga ouro no personagem dentro do jogo e clique em **Start**, ou diminua o **Minimum gold** e clique em **Start**. 0 desliga.

Se o saldo aparece como desconhecido, o serviço ainda está esperando por ele. Isso não significa que o ouro é zero.

[Voltar ao índice](#contents)

<a name="tradenode-shop"></a>

## Anúncio na loja e Show stash

Os dois funcionam apenas no POE2.

<a name="tradenode-shop-listing"></a>

### Anuncie na minha loja o que é comprado

Ange precisa estar no seu esconderijo.

Para uma pesquisa: abra **Edit this search**, marque **List the bought item in my shop**, defina o preço e a moeda dele, adicione nomes de abas da loja se quiser e clique em **Save and close**.

Para um grupo: abra **Group settings** e use **Shop listing for this group**. Em **Apply to these searches**, desmarque as pesquisas a deixar de fora. Uma pesquisa com regra própria usa a dela.

- O preço é um número inteiro de 1 a 99.999.999.
- Você pode nomear até 10 abas da loja. Elas são tentadas em ordem, depois qualquer outra aba da loja com espaço.
- Se todas as abas da loja estiverem cheias ou o anúncio falhar, o item vai para o seu baú.
- O jogo trava um item anunciado por alguns minutos.

Para parar de anunciar, desmarque a mesma caixa. Itens já anunciados continuam na loja.

Se os itens não são anunciados: confira se Ange está no esconderijo, se uma aba da loja tem espaço e se os nomes das abas coincidem. **Notifications** tem os eventos **Item listed in your shop** e **Shop listing problems**.

<a name="tradenode-show-stash"></a>

### Show stash

Marque **Show stash** no cabeçalho da conta. Abre uma janela com **Stash**, **Guild** e **Sale**. Escolha uma aba para ver o que há nela.

Uma aba só carrega enquanto o personagem está no esconderijo dele e não tem mais nada para fazer. Uma compra vem primeiro, então pode demorar um pouco. Você só pode olhar: nada pode ser movido pelo painel. Desmarque **Show stash** para fechar a janela.

[Voltar ao índice](#contents)

<a name="tradenode-exchange"></a>

## Currency Exchange

A seção **Currency Exchange** (só POE2) coloca ordens na Casa de Câmbio do jogo segundo as suas regras, coleta o que foi preenchido e guarda no baú. As mudanças são salvas sozinhas. O programa POEFixer tem uma página parecida, própria, descrita [no guia dele](wiki_pt#currency-exchange); os dois não compartilham configurações.

O personagem precisa estar em um esconderijo que tenha um NPC com a Casa de Câmbio.

<a name="tradenode-exchange-rules"></a>

### Crie uma regra e inicie

1. Abra a conta em **Currency Exchange** e clique em **Add rule**.
2. Escolha o tipo: **Sell**, **Buy** ou **Flip** (comprar e depois vender o que chegou a um preço maior).
3. Escolha o item e em que moeda ele é pago (**Paid in**).
4. Defina **Amount per order** e, se quiser, **Limit per day**. 0 é sem limite. O limite conta o que foi negociado, e a última ordem do dia só pega o que resta.
5. Defina o preço: **Market percent** ou **Exact price**. Com uma porcentagem, você também pode definir **Lowest price** e **Highest price**.
6. Para um Flip, defina **Spread, %**. Precisa ser maior que 0. É o mínimo que a venda pede: se o mercado subiu, ela pede mais.
7. Opcional: **Add a time window** para rodar a regra só em certas horas, até 4 janelas. Uma regra que fecha a ordem no fim de uma janela não coloca nada nos últimos 15 minutos dela (menos em uma janela com menos de uma hora).
8. Leia a frase abaixo do formulário: ela diz o que vai ser colocado. Clique em **Done**.
9. Confira em **Options** que **The rules run on this account** está marcado. Ele vem assim.

Uma conta pode ter até 30 regras. **Edit** muda uma regra, **Remove** e depois **Remove rule** a apagam. As ordens que ela colocou continuam listadas.

Para rodar a casa de câmbio sem comprar itens, clique em **Start exchange only**. Isso liga as regras, para de comprar das pesquisas e inicia a conta. **Turn trading back on** traz as compras de volta. Qualquer mudança nas suas pesquisas também faz isso.

<a name="tradenode-exchange-options"></a>

### Opções

| Opção | O que faz |
|---|---|
| **The rules run on this account** | A chave principal. |
| **Run together with trade** | Ligada: as ordens são colocadas nos intervalos entre as compras, e uma compra vem primeiro. Desligada: as regras rodam só enquanto as compras estão desligadas. |
| **Check the market on a schedule** | Lê os preços de mercado em intervalos de 1 minuto a 24 horas; 5 minutos no início. |
| **Gold reserve** | Nenhuma ordem leva o seu ouro abaixo disso, ou abaixo do **Minimum gold** mais 50.000. É 100.000 no início. |
| **Daily gold limit** | O máximo de ouro gasto em taxas em um dia. 0 é sem limite. |
| **Slots to keep free** | Espaços de ordem deixados para você. |
| **Price guard, %** | Uma ordem pior que o mercado nessa medida não é colocada. 10 no início. |
| **Relist an order when the market moves** | Desligada no início. Fecha uma ordem e a coloca de novo. Fechar uma ordem perde a taxa em ouro dela. |
| **Also sell currency kept in protected cells** | Permite vender a moeda que você guarda para as compras. |
| **Collect filled orders by itself** | Ligada no início. Desligada: clique você mesmo em **Collect**. Um Flip só vende o que foi coletado. |
| **Also collect orders placed by hand** | Ligada no início. Inclui as ordens que você colocou no jogo. |
| **Deposit right after collecting** | Desligada no início: os itens esperam a próxima ida ao baú. |
| **Stash tabs, one per line, in order** | Para onde vão os resultados. Depois as abas do Auto-stash, depois qualquer aba. |

Em **Orders**, **Collect** pega o que foi preenchido e **Close** encerra uma ordem. A taxa em ouro de uma ordem fechada não é devolvida. A regra de uma ordem que você fecha, aqui ou no jogo, espera até você editá-la ou desligá-la e ligá-la de novo, para não pagar a taxa em ouro duas vezes.

<a name="tradenode-exchange-waiting"></a>

### A casa de câmbio não coloca ordens

A linha no cartão e a palavra em cada regra dizem o motivo.

| O painel diz | O que fazer |
|---|---|
| The rules are switched off | Marque **The rules run on this account**. |
| No rule is on | Ligue ou adicione uma regra. |
| Run together with trade is off | Marque **Run together with trade**, ou clique em **Start exchange only**. |
| Waiting for the session | Inicie a conta e espere **Online**. |
| Waiting: not in a hideout | O personagem precisa estar em um esconderijo. Inicie a conta a partir de um. |
| No exchange NPC in the hideout | Coloque o NPC no seu esconderijo no jogo. A casa de câmbio continua assim que houver um ali. |
| No free order slot | Colete ou feche uma ordem, ou diminua **Slots to keep free**. |
| Gold at the reserve | Consiga mais ouro, ou diminua **Gold reserve** ou **Minimum gold**. |
| Daily gold limit reached, Daily limit reached | Espere o dia seguinte ou aumente o limite. |
| Price too far from the market | Mude o preço, ou **Price guard, %**. |
| This price cannot be listed | Mude um pouco o preço ou a quantidade. |
| No market price yet | Espere a próxima verificação, ou use **Exact price**. |
| Kept for purchases | A moeda está em células protegidas. Libere com **Also sell currency kept in protected cells**. |
| No room in the backpack, No stash tab has room | Libere espaço na mochila ou nas abas do baú. |
| Paused for a while | Espere, continua sozinho. |
| You closed its order | Edite a regra, ou desligue e ligue a regra, para que ela volte a colocar ordens. |
| Its order ended outside the exchange | Venda você mesmo o que ela comprou e depois desligue e ligue a regra: ela recomeça com uma compra. |
| Waits for your open order on this pair | Feche ou colete essa ordem, e a regra continua. |
| At this amount the sale would ask far more than the spread | Compre mais por ordem. |
| Waiting for its items to be collected | Clique em **Collect** em **Orders**, ou marque **Collect filled orders by itself**. |
| Its time window is about to end | Nada: a regra continua na próxima janela. |
| Paused by the service | A casa de câmbio está desligada para todos por enquanto. Espere: as suas regras são mantidas. |

Se você mudou as regras em duas janelas do navegador, o painel pergunta qual manter: **Keep mine** ou **Use the saved rules**.

[Voltar ao índice](#contents)

<a name="tradenode-regional"></a>

## Velocidade e helpers

Uma compra é uma conversa curta com o servidor do jogo onde está o esconderijo do vendedor. Quando esse servidor fica em outro continente, cada passo demora mais.

Um **helper** é um dos nossos servidores colocado perto dos servidores do jogo de uma região. Quando o vendedor está longe, o helper mais próximo do vendedor faz a compra. Você não precisa clicar em nada.

- Os helpers incluídos na sua assinatura são usados sozinhos, nos dois jogos.
- Quando todos os lugares do helper incluído estão ocupados naquele momento, ou nenhum está perto do vendedor, a compra é feita a partir do servidor principal. Ninguém tem prioridade: quem chega primeiro fica com o lugar.
- Com um Personal helper você tem o seu próprio lugar na cidade que escolheu e não espera um ficar livre.
- Um vendedor perto do servidor principal é atendido diretamente. Isso é normal e não é mais lento.
- Um helper deixa uma compra mais rápida. Ele não pode garanti-la: outro comprador ainda pode chegar primeiro.

O que você pode fazer pela velocidade:

- Mantenha o **Game realm** em **Texas (US)**.
- Mantenha as pesquisas específicas, para a conta não ficar ocupada com itens de que você não precisa.
- Siga a [lista de configurações para as compras mais rápidas](#tradenode-fast-setup), antes de tudo células protegidas com moeda e nenhuma guilda.
- Olhe os **Trade Logs**: abra uma linha para ver o tempo de cada etapa.

<a name="tradenode-fast-setup"></a>

### Configurações para as compras mais rápidas

Cada compra é uma viagem até o vendedor e de volta para casa. Quanto menos o jogo precisar carregar no caminho, mais rápida é a compra. Estas configurações são obrigatórias para compras rápidas, da mais importante para a menos importante. Os pontos 1 e 2 são os que mais contam.

1. **Protected inventory slots** com moeda. Proteja células e fixe nelas a moeda com que suas pesquisas pagam: [como fazer](#tradenode-protected-cells). Assim a moeda já está na mochila quando um item aparece. Como quantidade, coloque uma pilha cheia, não uma parte dela.
2. Sem guilda. O personagem não pode estar em uma guilda; se estiver, o jogo carrega o baú da guilda a cada viagem. Guarde no seu próprio baú e reponha a partir dele.
3. O mínimo possível de abas do baú. Bastam uma aba Quad para os itens e uma aba de moeda.
4. O mínimo possível de NPCs no esconderijo. A Ange também não precisa estar lá: um esconderijo sem ela também é bom. Ela é também o NPC da Casa de Câmbio, então você só precisa dela para [anunciar na loja](#tradenode-shop-listing) ou para [o câmbio](#tradenode-exchange). O baú precisa ficar.
5. Uma lista de amigos vazia, ou com o mínimo possível de amigos.
6. Nenhum equipamento no personagem. Também não o deixe na mochila: as compras precisam do espaço.
7. Um personagem de nível baixo. Quanto menor o nível, melhor. O ideal é um personagem separado, criado só para o TradeNode.

<a name="tradenode-helpers"></a>

### Helpers que você pode comprar

Eles estão em **Billing**, em **Optional services**, quando são oferecidos. O painel mostra as cidades e o preço. Atendem igualmente as suas contas de POE2 e de POE1. Adicione uma conta do jogo antes de comprar um. Uma vaga de Super Helper também precisa de uma assinatura ativa.

- **Personal helper** (abas **Service 1** e **Service 2**): atende você na cidade que escolher, a partir de um endereço IP que só as suas contas do jogo usam. Um para cada cidade. Os 30 dias dele começam quando ele mostra **Ready**. A instalação pode levar meia hora: isso é normal, apenas espere. Se não puder ser instalado, o preço volta para o seu saldo e você pode tentar de novo uma hora depois, ou o cartão pede que você escreva ao suporte.
- **Super Helpers** (**Best speed**): uma vaga em um helper rápido em uma cidade. Começa quando é paga e dura 30 dias. Quando ele está ocupado, a compra é feita do jeito usual.

Naquela cidade, as suas compras passam pelo que você comprou no lugar do helper incluído.

**Helpers**, no menu, lista o que você tem:

- **Use this helper for my purchases** / **Use this slot for my purchases**: desmarque para parar de usá-lo, marque para voltar a usar. Leva cerca de um minuto. O tempo pago continua correndo.
- Com um Personal helper e uma vaga de Super Helper na mesma cidade, escolha ali qual dos dois é usado.
- **Add renewal to basket**: renova por 30 dias, somados ao tempo que resta. Conclua o pagamento em **Billing**.
- **Cancel service**, para uma vaga **Cancel**: encerra. Nada é reembolsado.
- **Renew automatically from my balance**: renova 24 horas antes do fim se o saldo for suficiente.

Para substituir um Personal helper, abra **Billing** → **Optional services** e clique em **Replace my helper** na mesma cidade. O novo custa o preço cheio. O antigo funciona até o novo ficar pronto. Nada é reembolsado pelo antigo.

| Estado | O que fazer |
|---|---|
| **Awaiting payment** | Conclua o pagamento em **Billing**. |
| **Queued**, **Setting up** | Espere. Os dias pagos não começaram. |
| **Ready**, **Active** | Está funcionando. |
| **Grace** | O tempo pago de uma vaga acabou. Ela ainda funciona por 24 horas. Renove-a. |
| **Expired** | Não funciona mais. Um Personal helper ainda pode ser renovado por um curto período: o cartão mostra até quando. Uma vaga precisa ser comprada de novo. |
| **Needs attention** | Escreva ao suporte. |
| **Ended**, **Cancelled**, **Deleted** | Não existe mais. Compre um novo se precisar. |

Se um serviço não pode ser comprado, o painel diz o motivo: as vendas estão pausadas, tudo foi vendido, você precisa de uma assinatura ativa ou a cidade abre de novo em breve. Se nada for dito, pergunte ao suporte.

<a name="tradenode-no-helper"></a>

### Uma compra não usou um helper

Muitas vezes isso é normal e não significa que os helpers estejam com defeito. Motivos:

- A compra terminou antes de o personagem chegar ao esconderijo do vendedor: o item já tinha sido vendido, ou o esconderijo não deixou o personagem entrar. Uma linha assim mostra um traço, ou **Node** em uma viagem que falhou. Isso acontece mais com itens que muitos compradores querem. Um helper não muda nada nesse ponto.
- A viagem falhou na porta do vendedor: **Hideout loading**, na linha aberta, diz `timeout` ou `failed`. A linha então mostra **Node** mesmo que um helper tenha pegado a viagem.
- O vendedor está perto do servidor principal, ou nenhum helper está perto do vendedor. Um helper que você comprou é para a própria cidade, não para todas as cidades daquele país.
- Todos os lugares do helper incluído estavam ocupados naquele momento.
- O seu próprio helper está desligado, ainda sendo instalado ou em manutenção por alguns minutos. Olhe em **Helpers**.
- O vendedor está em um servidor do jogo novo que o serviço ainda não conhece.

Não existe mais uma chave para "voltar para casa depois de cada compra". Toda conta faz isso, e os helpers não precisam de mais nada de você.

Se as compras na cidade de um helper que você comprou continuam mostrando **Node**, embora o helper esteja **Ready** e em uso, escreva ao suporte com dois ou três números de **Case**.

[Voltar ao índice](#contents)

<a name="tradenode-ips"></a>

## IPs adicionais

Um IP adicional permite que mais 20 pesquisas de um grupo rodem ao mesmo tempo. O grupo também precisa do próprio POESESSID; sem ele, o IP não traz nada. Ele não deixa as compras mais rápidas.

Uma pesquisa de POE2 em cada IP também pode usar o [Search refresh](#tradenode-search-refresh), então um grupo com IP próprio pode ter a sua própria pesquisa atualizada.

Você o compra em **Game accounts**, em **Additional IPs**. Se o painel disser "The IP address limit has been reached", todos foram vendidos e nenhum pode ser comprado agora. Ninguém sabe dizer quando um vai ficar livre de novo: olhe mais tarde. Um cliente pode ter no máximo 8 IPs adicionais; o IP que vem com a assinatura não conta.

1. Em **Game accounts**, em **Additional IPs**, clique em **Buy an IP**. Ele é pago com o seu [saldo](#tradenode-balance). **Billing** → **Optional services** → **Main Node** vende o mesmo.
2. Espere até ficar pronto, em geral alguns minutos. O tempo pago começa então. Se não puder ser instalado, o preço volta para o seu saldo.
3. Em **Trade**, abra o **Group settings** de um grupo. Coloque **Group IP** em **Auto** ou nesse IP.
4. Cole o POESESSID próprio do grupo em **POESESSID for this group**.
5. Inicie o grupo.

Os IPs pertencem à sua conta web, não a uma conta do jogo. Se você trocar para outra conta do mesmo jogo, inicie essa conta primeiro e depois escolha o IP nos grupos dela.

<a name="tradenode-ip-blocks"></a>

### Blocos de IPs

Um IP de um bloco funciona exatamente como um avulso. Só o pagamento é diferente. Vários IPs podem ser vendidos juntos como um bloco, quando isso é oferecido. O painel mostra os tamanhos e o preço. Um bloco é renovado e cancelado como um todo. Os IPs dele são mostrados com dois números, por exemplo IP 3.1 e IP 3.2. Cada um pode ir para um grupo diferente.

<a name="tradenode-ip-manage"></a>

### Jogo, renovação e cancelamento

- **Game**: **POE2**, **POE1** ou **Split**. Com **Split**, digite quantas das 20 pesquisas cada jogo recebe e clique em **Save**. O painel diz quais pesquisas serão paradas pela mudança.
- Com uma assinatura, o IP atende o jogo para o qual a sua assinatura está sendo usada.
- **Auto-renew** paga com o saldo 24 horas antes do fim. É tentado uma vez por período: se o saldo for baixo demais, o IP não é renovado e você é avisado. Recarregue o saldo e clique você mesmo em **Renew**. A opção continua ligada para o próximo período.
- **Renew** paga mais um período agora. Ele é somado ao tempo que resta.
- Depois do fim, o IP funciona um pouco mais: o cartão e a mensagem sobre o fim do período mostram até quando. Se você renovar nesse intervalo, o novo período conta a partir do fim antigo. Depois disso, o grupo volta para o IP comum, e as pesquisas que não couberem lá são paradas.
- Você recebe uma mensagem alguns dias antes do fim se **Auto-renew** estiver desligado ("Additional IP expires soon"), quando uma renovação automática falhou e quando o período terminou. Ela chega por e-mail, e também no Discord, no Telegram e nos pop-ups do painel se **Billing and service problems** estiver marcado para eles em [Notificações](#tradenode-notification-events).
- **Cancel** o remove de imediato. Nada é reembolsado.

Se as pesquisas de um grupo pararam com o motivo de que o IP dele voltou para a conta: renove ou compre um IP, escolha-o em **Group IP** e inicie o grupo.

[Voltar ao índice](#contents)

<a name="tradenode-logs"></a>

## Trade Logs: por que uma compra falhou

Cada tentativa é anotada com o item, o preço, o vendedor, o resultado e a hora.

- **Trade log of this account** abre todas as tentativas da conta, **Log for this search** as de uma pesquisa.
- No registro da conta inteira, cada linha mostra o grupo e a descrição da pesquisa de onde veio. Você pode parar essa pesquisa ali mesmo com **Stop**.
- Filtre por **Status**, mude a ordenação, ou busque por item, vendedor, descrição ou grupo. Os horários estão em UTC.
- Os registros são mantidos por 15 dias.
- Clique em uma linha para abri-la: **Purchase cycle** mostra o tempo de cada etapa, **Reason** a causa exata e **Case** o número para enviar ao suporte.
- **Clear Trade Logs** e depois **Confirm clear** apagam os registros e as estatísticas feitas a partir deles. Isso não pode ser desfeito.

<a name="tradenode-log-status"></a>

### Status

| Status | O que significa |
|---|---|
| **Success** | O item foi comprado. |
| **Unknown** | A compra foi enviada, mas a resposta não chegou. O item pode ter sido comprado. Confira a mochila e o baú. |
| **In Demand** | Outro comprador já tinha garantido o item. |
| **Travel failed** | O personagem não entrou no esconderijo do vendedor. Na maioria das vezes, o item já tinha sido vendido. Nada foi comprado e nada foi pago. Comum com [itens disputados](#tradenode-popular-items). |
| **Buy failed** | O personagem estava lá, mas a compra não aconteceu. |
| **Skipped hideout** | O TradeNode ainda não consegue comprar no esconderijo deste vendedor. Não é contado como tentativa. |
| **Lost to buyer** | Outro comprador chegou primeiro. |
| **Lost to TradeNode** | Outro cliente do TradeNode foi mais rápido. Ninguém tem prioridade. Não é contado como falha sua. |
| **Item Gone** | O item foi vendido ou retirado da venda antes da viagem. |
| **Maintenance**, **Site Busy**, **Rate Limited** | O site de comércio não atendeu a requisição. Espere. |
| **Not In Game**, **Unauthorized**, **Bad Query**, **Blocked** | O site de comércio recusou a requisição. Veja os motivos abaixo. |
| **Skipped spend limit** | Não é esperado: o TradeNode não tem limite de gastos. Se você o vir, escreva ao suporte. |

Perder itens para outros compradores é normal, sobretudo com os baratos e populares. Não é um erro das suas configurações. Os números estão em [Por que as compras falham](#tradenode-why-lost).

<a name="tradenode-why-lost"></a>

### Por que as compras falham, e por que mais à tarde e à noite

Os números vêm dos nossos dados: compras no Path of Exile 2 em dezembro de 2026 com **Force Teleport** ligado. Não são uma promessa.

**A maior parte das perdas é corrida perdida.** Em cerca de seis em cada dez, o jogo aceitou a viagem, mas o item foi vendido antes de o personagem chegar. Em cerca de uma em cada cinco, ele foi vendido antes mesmo de a viagem ser pedida.

**À tarde e à noite mais compras falham.** É assim desde 19 de dezembro de 2026, em algum momento entre 11:00 e 21:00 UTC. O horário muda de um dia para o outro.

- Desde 21 de dezembro, o site de comércio manda os anúncios novos atrasados nesses horários. Normalmente eles chegam 1 a 2 segundos depois de anunciados. No pico, metade chega 5 a 10 segundos atrasada, às vezes 15 ou mais.
- Em 19 e 20 de dezembro, o que houve foi o site de comércio e o jogo respondendo devagar.
- Isso atinge todas as contas e todas as pesquisas ao mesmo tempo. Acontece antes de o anúncio chegar ao TradeNode, então nenhuma configuração muda isso. Não sabemos se vai continuar.

O que o atraso custa:

| Quando o TradeNode pede a viagem | O item já foi embora |
|---|---|
| 3 a 4 segundos depois do anúncio | em cerca de 2 de cada 100 tentativas |
| 8 a 11 segundos depois | em cerca de 20 de cada 100 |
| 15 segundos depois | em mais da metade |

Se o item ainda está à venda nesse momento, a chance é tão boa quanto nos horários calmos.

**Um esconderijo não é limitado a um único comprador.** Não encontramos nenhum sinal dessa regra. Em duas de cada três visitas, no pico também, havia dois ou mais outros jogadores lá. Um esconderijo comporta cerca de 30 jogadores. Aí o jogo diz que está cheio: isso aconteceu mais ou menos uma vez a cada 2.000 viagens.

**Um item é de um único comprador.** O jogo reserva o item para o primeiro comprador que ele deixa entrar. Com **Force Teleport**, os outros podem ir também, mas o primeiro costuma ficar com ele.

**Quem chega primeiro decide.** Quando não havia mais ninguém lá na chegada, cerca de 9 em cada 10 itens foram comprados. Com dois ou mais outros, foi cerca de 1 em 5; com mais de dez, quase nenhum.

**Uma correria pode manter o esconderijo fechado.** Com itens muito disputados, às vezes o esconderijo do vendedor não deixa o personagem entrar de jeito nenhum, principalmente quando muitos compradores vão ao mesmo tempo. Nada é pago. Nenhuma configuração muda isso.

**O que mais pesa é o que você procura:**

| Item | Comprado |
|---|---|
| Poucos compradores vão atrás dele, ou há muitos anúncios dele | cerca de 8 em cada 10 |
| Muito disputado | 3 a 4 em cada 10 |
| Os mais famosos | cerca de 1 em cada 10 |
| Anunciado abaixo da metade do preço de costume | cerca de 2 em cada 10 |
| Anunciado perto do preço de costume | 4 a 5 em cada 10 |

Um preço alto por si só não é desvantagem.

O que você pode fazer:

- Tenha moeda suficiente. Faltar moeda é a única causa frequente que você pode resolver: cerca de 5 em cada 100 falhas, mas em algumas contas é a principal. Uma linha assim mostra `send_failed` e **Buy attempts** 1 ou mais. Veja as [células protegidas](#tradenode-protected-cells).
- Procure só o que você precisa. Enquanto a conta está fora atrás de um item, o próximo espera, e cada segundo diminui a chance dele. Ter muitas pesquisas não é problema por si só; achados de que você não precisa são.
- Adicione pesquisas de itens que menos gente procura.

O que não ajuda: desligar o **Force Teleport**, tentar de novo na hora um item vendido (ele quase nunca volta logo depois) ou evitar vendedores distantes (depois que a viagem é aceita, um vendedor distante não é desvantagem).

<a name="tradenode-log-reasons"></a>

### Motivos e o que fazer

**Reason**, em uma linha aberta, mostra um destes códigos. As mensagens no Discord e no Telegram dizem o mesmo em palavras. As mensagens antigas eram mais curtas: "The game refused the next step" é `continue_refused` e "The game refused the trip to the seller" é `whisper_refused`.

Nada a consertar:

| Motivo | O que aconteceu |
|---|---|
| `continue_refused`, `item_gone` | O item já tinha sido vendido quando o jogo recebeu o pedido, então a viagem não começou. Nada foi pago. Tentar de novo na hora não ajuda. |
| `continue_refused`, e **Travel request** levou 13,5 segundos ou mais | O esconderijo do vendedor não respondeu a tempo. Muitos compradores podem ter ido para lá ao mesmo tempo. Nada foi pago. |
| `sold_before_entry` | Outro comprador comprou o item enquanto o personagem estava a caminho. Nada foi pago. |
| `lost_to_other_buyer`, `not_found` | O personagem estava na loja do vendedor, mas o item já tinha sido levado. Nada foi pago. |
| `send_failed` com **Travel failed**, **Travel request** `ok` | O jogo aceitou a viagem, mas o esconderijo do vendedor não deixou o personagem entrar. Acontece principalmente com itens muito disputados, quando muitos compradores vão lá ao mesmo tempo. Nada foi pago. |
| `send_failed` com **Travel failed**, **Travel request** `failed` | Não foi possível enviar a solicitação. Nada foi pago. |
| `purchase_timeout`, **Buy attempts** 0 | O personagem estava no esconderijo, mas nenhuma loja apareceu. Nada foi pago. Um tempo maior para confirmar não ajuda. |
| `unlearned` | O esconderijo do vendedor é um que o TradeNode ainda não conhece. Ele aprende novos com o tempo. |

Algo que você pode conferir:

| Motivo | Causa | O que fazer |
|---|---|---|
| `send_failed` com **Buy failed**, **Buy attempts** 1 ou mais | Não havia moeda suficiente para o preço. O jogo não vendeu o item. | Coloque mais dessa moeda na aba de reposição e nas células protegidas, ou defina um **Max** no [filtro de moeda](#tradenode-currency-filter). |
| `send_failed` com **Buy failed**, **Buy attempts** 0 | O personagem estava na loja, mas a compra foi interrompida antes de pagar: moeda insuficiente, falta de espaço na mochila ou o vendedor tinha mudado o anúncio. | Se repetir: confira a moeda e a mochila. |
| `failed_after_5_attempts` | Cinco requisições de compra não foram aceitas. | POE2: compre à mão um item de Ange no cliente do jogo. Confira a moeda, o ouro e o espaço na mochila. |
| `purchase_timeout`, **Buy attempts** 1 ou mais | A compra foi enviada, mas o jogo não a confirmou a tempo. | Olhe na mochila. Veja se há espaço. Aumente **Give a purchase this long to confirm** se você o deixou curto. |
| `travel_timeout` | O jogo não deixou o personagem entrar no esconderijo a tempo. Acontece quando muitos compradores vão ao mesmo vendedor, ou quando os servidores do jogo estão lentos. | Normal para itens disputados. Se as viagens para itens baratos e comuns também terminam assim, escreva ao suporte. |
| `whisper_refused` | A viagem não começou. Na maioria das vezes, o personagem ainda estava ocupado ou reconectando; às vezes o item já tinha sido vendido. Nada foi pago. | Se continuar por mais de uma hora: pare e inicie a conta, depois escreva ao suporte. |
| `session_lost` | A sessão do jogo terminou durante a compra. | Não entre nesta conta em outro lugar. Confira o cartão da conta. |
| `not_in_game` | O site de comércio não vê esta conta no jogo. | O POESESSID precisa ser da mesma conta do jogo. Copie-o de novo e cole. A conta precisa estar **Online**. |
| `unauthorized` | O site de comércio recusou o POESESSID. | Copie um novo e cole. |
| `rate_limited` | Requisições demais em pouco tempo, então esta foi pulada. | Nada. Menos pesquisas, ou mais específicas, ajudam. Não use o mesmo POESESSID em nenhum outro lugar. |
| `bad_query` | O site de comércio não aceitou a pesquisa. | Abra-a no site de comércio, confira a liga, adicione-a de novo. |
| `cancelled_before_send` | Parada antes da compra: você ou o serviço parou a pesquisa ou a conta. Nada foi comprado. | Nada. |
| `cancelled_after_send` | Parada depois que a compra foi enviada. | Confira a mochila e o baú. |
| `unknown_confirmation`, `unknown_ambiguous` | A compra foi enviada, o resultado não é conhecido. Ela não é repetida, então nada é pago duas vezes. | Confira a mochila e o baú. |
| `ambiguous_duplicate` | O vendedor tinha vários itens idênticos e não foi possível distinguir o certo. Nada foi comprado. | Nada. |
| `maintenance`, `site_busy` | O site de comércio está em manutenção ou sobrecarregado. | Espere. |
| `blocked` | O site de comércio recusou a própria requisição. | Espere um pouco. Se continuar, escreva ao suporte. |

Depois que um anúncio não pôde ser pago, no POE2 a conta pula por 5 minutos os anúncios com esse preço ou mais na mesma moeda. Um [filtro de moeda](#tradenode-currency-filter) com um **Max** que você pode pagar evita essas tentativas.

<a name="tradenode-bought-not-found"></a>

### O registro diz Success, mas o item não está lá

**Success** significa que o jogo confirmou o item na mochila do personagem. Depois, o Auto-stash o guarda no baú. Para encontrá-lo:

1. Entre no jogo com o personagem dessa conta e abra o baú.
2. Digite o nome do item na busca do baú e percorra todas as abas. O registro mostra o nome em inglês: se o seu jogo estiver em outro idioma, lá o item tem outro nome, então busque uma palavra das propriedades dele ou procure pela imagem do registro. Com **Use any tab with room**, um item que não cabe nas abas indicadas vai para outra. Um item grande, por exemplo um arco, precisa de um espaço livre do seu tamanho inteiro, então pode estar em uma aba diferente da dos itens pequenos.
3. Olhe também na mochila, no baú da guilda, se você guarda lá, e nas abas da sua loja, se **List the bought item in my shop** estiver ligado.

`4 [9, 8]` em uma linha do registro é a aba e o lugar no baú do vendedor, não no seu.

Se o item não estiver em lugar nenhum, não clique em **Clear Trade Logs**. Abra a linha e envie ao suporte o número em **Case**.

<a name="tradenode-log-details"></a>

### Linhas em um registro aberto

| Linha | Significado |
|---|---|
| **Travel requests** | Quantas vezes a viagem foi pedida ao jogo. 1 é o usual. |
| **Buy attempts** | Quantas vezes a compra foi enviada. 0: não se chegou a comprar, então nada foi pago. |
| **Force teleport** | Se a opção estava marcada. |
| **Continue sent** | Se foi pedido ao jogo para ir assim mesmo. |
| **Send committed** | Se a compra partiu para o jogo. |
| **Seller instance entered** | Se o personagem esteve no esconderijo do vendedor. |
| **Packet / delivery** | Como a tentativa terminou. `cancelled` em uma viagem que falhou significa que ela terminou antes da compra, não que alguém a cancelou. |

Duas requisições de viagem são normais e não são duas compras. Você nunca paga duas vezes por elas. Elas aparecem em dois casos:

- **Force Teleport** está desligado e o jogo respondeu que outro comprador já está comprando o item. Então a conta pede mais uma vez para ir assim mesmo.
- POE2: o item era tão novo que o jogo ainda não o conhecia. Então ele é pedido mais uma vez um instante depois. Isso acontece também com **Force Teleport** ligado.

<a name="tradenode-popular-items"></a>

### Itens disputados são perdidos com frequência

Um item que muita gente quer, ou um bem abaixo do preço de costume, é visto por muitíssimos compradores no mesmo segundo. Ele fica com o primeiro que o jogo deixa entrar. Por isso, **Travel failed**, **In Demand** e **Lost to buyer** são normais para esses itens. Nos nossos dados, deu certo cerca de 1 em cada 10 compras dos itens mais famosos, 3 a 4 em cada 10 de outros muito disputados e cerca de 2 em cada 10 de itens abaixo da metade do preço de costume.

Um preço alto por si só não é desvantagem. Nenhuma configuração ganha a corrida por um item disputado. Um helper só pode deixar mais rápida a parte que vem depois que a viagem começa.

Em alguns dias, e principalmente à tarde e à noite, é muito pior, embora você não tenha mudado nada. Não mude as suas configurações por causa disso: veja [Por que as compras falham, e por que mais à tarde e à noite](#tradenode-why-lost).

Para testar se tudo funciona, adicione uma pesquisa de um item barato que ninguém tem pressa de levar. Se ele for comprado, a sua conta está bem. Se as viagens para itens assim também falharem, o dia todo, escreva ao suporte com alguns números de **Case**.

Para comprar mais, use pesquisas de itens que menos pessoas procuram.

<a name="tradenode-no-purchases"></a>

### Não há compra nenhuma

Percorra esta lista de cima para baixo:

1. **Game accounts**: a conta está **Online**. Se não, veja [A conta não inicia](#tradenode-not-starting).
2. **Trade**: não há faixa acima das pesquisas. Se houver, veja [O comércio parou](#tradenode-stopped).
3. A pesquisa mostra **Monitoring**. Se não, veja [Estados de uma pesquisa](#tradenode-search-states).
4. Abra a pesquisa no site de comércio. Se nenhum item novo aparece ali, não há o que comprar: amplie-a. Se aparecem ali mas não aqui, veja [Estados de uma pesquisa](#tradenode-search-states).
5. A liga da pesquisa é a liga do personagem.
6. O [filtro de moeda](#tradenode-currency-filter), se estiver ligado, tem uma linha marcada para a moeda que os vendedores pedem.
7. Os **Trade Logs** não estão vazios. Então leia os motivos acima. Se as tentativas pararam, veja abaixo.
8. Toda compra falha: no POE2, compre à mão um item de Ange e depois confira a moeda e o ouro.

**Havia muitas tentativas e agora não há nenhuma.** A conta está **Online**, não há faixa e as pesquisas mostram **Monitoring**, mas os **Trade Logs** não têm nenhuma tentativa há 10 a 15 minutos. Então clique em **Stop & release** na conta, espere por **Stopped** e clique em **Start**. Mudar as pesquisas ou colar o POESESSID de novo normalmente não ajuda aqui. Se depois disso também não vierem tentativas, escreva ao suporte e informe a conta e a hora da última tentativa.

Se tudo isso estiver certo e ainda assim não comprar, escreva ao suporte com o número de **Case** de uma compra que falhou.

<a name="tradenode-log-stages"></a>

### Etapas, lugares e tempos

As etapas: **Listing fetch**, **Travel request**, **Hideout loading**, **Seller window**, **Buy**.

Abaixo da cidade do vendedor, uma linha mostra por onde a compra passou:

| Valor | Significado |
|---|---|
| **Helper** | Um helper incluído na sua assinatura. |
| **Your helper** | O seu Personal helper. |
| **Your helper slot** | A sua vaga de Super Helper. |
| **Node** | O servidor principal que roda a sua conta. |
| Um traço | A tentativa terminou antes de um lugar ser escolhido. |

[Voltar ao índice](#contents)

<a name="tradenode-stopped"></a>

## O comércio parou: o que fazer

Abra **Trade** e leia a faixa acima das pesquisas.

- Uma faixa vermelha que começa com "Trading stopped" vem do baú. Resolva a causa e clique em **Resume**. Salvar uma configuração alterada do Auto-stash também retoma o comércio.
- Uma faixa amarela significa que o comércio está retido. Termina sozinho quando a causa desaparece.
- A própria conta está parada: veja [A conta foi parada](#tradenode-account-stopped).

Se você entrar no jogo para consertar algo, clique antes em **Stop & release** e depois em **Start**. Se a faixa continuar lá, clique em **Resume**.

<a name="tradenode-stash-stops"></a>

### Paradas vindas do baú

| A faixa diz | O que fazer |
|---|---|
| The backpack has no room for the item being bought. (A mochila não tem espaço para o item que está sendo comprado) | O Auto-stash está desligado. Ligue-o, ou libere a mochila no jogo e clique em **Resume**. |
| Every target tab is full. (Todas as abas de destino estão cheias) | Libere uma aba de destino, ou adicione outro nome de aba. |
| No stash tab would take the items. (Nenhuma aba do baú aceitou os itens) | Liberar espaço pode não adiantar. Confira se as abas nomeadas são abas comuns e se o seu cargo na guilda permite adicionar itens. Nomeie outras abas. |
| The stash could not be used. (Não foi possível usar o baú) | Confira os nomes das abas e as células protegidas e clique em **Resume**. |
| The refill currency ran out. (A moeda de reposição acabou) | Coloque a moeda em uma aba de reposição e clique em **Resume**. |
| The auto-stash settings cannot be applied. (As configurações do auto-stash não podem ser aplicadas) | A faixa cita a configuração: veja abaixo. |
| An item was left held on the cursor. (Um item ficou preso no cursor) | **Resume** não ajuda. Clique em **Stop & release** e depois em **Start**. |
| A stash action had no effect in the game. (Uma ação no baú não teve efeito no jogo) | Clique em **Resume**. Se parar de novo, clique em **Stop & release** e depois em **Start**. |
| Auto-stash could not finish in five visits. (O Auto-stash não conseguiu terminar em cinco visitas) | Procure abas cheias e itens de missão na mochila e clique em **Resume**. |
| An item in the backpack is unknown to the size table of this build. (Um item na mochila é desconhecido para a tabela de tamanhos desta versão) | No jogo, tire esse item da mochila e clique em **Resume**. Informe o nome dele ao suporte. |
| The stash phase was cancelled. (A fase do baú foi cancelada) | Clique em **Resume**. |
| The stash phase sent more packets than one visit allows. (A fase do baú enviou mais pacotes do que uma visita permite) | Clique em **Resume**. Se repetir, escreva ao suporte. |
| A packet the deposit needs is not known to this build. (Um pacote de que o armazenamento precisa não é conhecido por esta versão) | Este você não consegue resolver. Escreva ao suporte. Você pode desligar o Auto-stash até isso ser resolvido. |
| No cause was reported. (Nenhuma causa foi informada) | Clique em **Resume**. Se repetir, clique em **Stop & release** e depois em **Start**. |

O que "settings cannot be applied" pode significar:

| Detalhe | O que fazer |
|---|---|
| No target tab is named (Nenhuma aba de destino está nomeada) | Adicione uma aba em **Deposit into these stash tabs**, ou escolha **Use any tab with room**. |
| No guild target tab is named (Nenhuma aba de destino da guilda está nomeada) | Adicione uma aba em **Deposit into these guild stash tabs**. |
| None of the target tab names matches (Nenhum dos nomes das abas de destino coincide) | Copie de novo os nomes das abas do jogo. Confira se o baú certo está escolhido em **Deposit into**. |
| None of the currency source tab names matches (Nenhum dos nomes das abas de origem da moeda coincide) | O mesmo para **Refill protected cells from** e as abas dele. |
| The protected cells do not fit (As células protegidas não cabem) | Clique em **Clear all** e escolha as células de novo. |

Um item de missão na mochila pode parar o armazenamento várias e várias vezes. Tire-o no jogo, ou proteja a célula dele e não dê moeda a ela.

<a name="tradenode-holds"></a>

### O comércio está retido

| Causa | O que fazer |
|---|---|
| Sem POESESSID | Cole-o no cabeçalho da conta. |
| O site de comércio recusou o POESESSID | Copie um novo, cole-o e inicie as pesquisas novamente. |
| Nenhuma pesquisa está ligada | Inicie uma pesquisa. |
| O site de comércio diz que a conta não está conectada ao jogo | Espere até a conta ficar **Online**. Depois copie o POESESSID desta mesma conta do jogo e cole-o de novo, mesmo que o valor seja igual. |
| O site de comércio rejeitou uma pesquisa | A liga pode ter terminado. Corrija ou remova a pesquisa e depois clique em **Stop & release** e **Start**. |
| As configurações não são válidas | Abra as pesquisas, confira-as e salve de novo. |
| O serviço perdeu o rastro de uma compra | Ele retém para que nada seja pago duas vezes. Em geral se resolve em minutos. Enquanto o cartão da conta disser que uma compra está sendo apurada, espere. Caso contrário, clique em **Stop & release** e depois em **Start**. Em uma conta parada, a marca `engine_control_lost` pode continuar no cartão: ela não bloqueia nada e some quando as pesquisas da conta voltam a rodar. |
| A faixa pede a atualização de um servidor ou de um nó | Não é algo que você resolva. Escreva ao suporte. |

<a name="tradenode-account-stopped"></a>

### A conta foi parada

| Mensagem ou causa | O que fazer |
|---|---|
| O ouro ficou abaixo do **Minimum gold** | Consiga ouro, ou diminua o **Minimum gold**, e depois clique em **Start**. |
| A sessão do jogo terminou porque alguém entrou na conta | Saia do cliente do jogo e clique em **Start**. Se não foi você, mude a senha da conta do jogo. |
| O login terminou com um erro | Leia-o no cartão. Veja [A conta não inicia](#tradenode-not-starting). |
| Ela não ficou online a tempo | Clique em **Start** e responda logo ao pedido de código ou de personagem. |
| A assinatura terminou | Renove-a em **Billing** e clique em **Start**. |
| Parada pelo suporte: **Recent activity** → **Session** diz "Stopped by support." | Escreva ao suporte. |
| O servidor ficou offline | Espere. Ele volta sozinho. |
| Ela pede a senha depois de uma atualização do servidor | Digite-a e clique em **Sign in**. Salve a senha para evitar isso. |

<a name="tradenode-searches-stopped"></a>

### As pesquisas foram desligadas

Você recebe a mensagem **Searches stopped** com um destes motivos:

- O personagem não voltou ao jogo em 10 minutos. Inicie a conta, espere **Online** e inicie as pesquisas.
- O IP próprio do grupo voltou para a conta: o IP terminou ou foi cancelado. Renove-o ou escolha outro em **Group IP**.
- Não havia espaço: 20 pesquisas já rodam nesse IP ou com esse POESESSID. Pare algumas, ou veja [IPs adicionais](#tradenode-ips).
- O IP do grupo não pôde ser usado. Coloque **Group IP** em **Auto** e inicie o grupo.
- O site de comércio recusou o POESESSID. Cole um novo e inicie-as.

[Voltar ao índice](#contents)

<a name="tradenode-not-starting"></a>

## A conta não inicia

Quando **Start** está cinza ou é recusado, o cartão diz o motivo.

| O painel diz | O que fazer |
|---|---|
| A assinatura expirou, ou não há nenhuma | Compre ou renove em **Billing**. |
| A assinatura está congelada pelo suporte | Escreva ao suporte. Os seus dias restantes são mantidos. |
| A assinatura foi anulada pelo suporte | Escreva ao suporte, ou compre uma nova. |
| O seu endereço de e-mail não está confirmado | Abra o link do e-mail, ou clique em **Send the link again**. |
| Outra conta deste jogo está rodando | Clique em **Stop & release** nela e espere **Stopped**. |
| A conta do outro jogo usa a assinatura | Pare essa conta, ou compre uma assinatura para este jogo também. |
| Outra das suas contas ainda usa a sua assinatura | Se alguma estiver rodando, clique em **Stop & release** nela e espere **Stopped**. Se nenhuma estiver rodando, clique em **Start** de novo em um minuto. Se a mensagem continuar, siga [estes passos](#tradenode-last-work). |
| A conta que usava a sua assinatura antes está terminando o último trabalho | Clique em **Start** de novo em alguns segundos. Se depois de dois minutos ainda for recusado, veja [Uma conta está terminando o último trabalho](#tradenode-last-work). |
| A agenda dá este horário a outra conta | Inicie-a na própria janela ou em um horário livre, ou coloque a agenda em **Off**. |
| É necessária uma senha | Digite-a e salve-a. |
| Um endereço está sendo preparado para a conta | Espere cerca de um minuto e clique em **Start** de novo. |
| Os servidores estão sendo atualizados | Espere o fim da atualização mostrado na faixa. |
| Não é possível alcançar o servidor | Tente de novo daqui a pouco. Se durar, escreva ao suporte. |
| Nenhum servidor está atribuído, ou nenhum endereço está livre | Escreva ao suporte. |
| O jogo ainda não está disponível | O comércio para este jogo está desligado por enquanto, muitas vezes depois de uma atualização do jogo. Acompanhe o **Changelog**. |

<a name="tradenode-signin-fails"></a>

### O login falha

1. Leia o motivo no cartão da conta.
2. Confira o e-mail e a senha: entre com eles no cliente normal do jogo ou no site oficial. Depois pare a conta aqui, abra **Account & session** e digite-os de novo.
3. Digite apenas o código mais recente. Um mais antigo não funciona mais. Se nenhum e-mail chegou, olhe na pasta de spam, clique em **Stop & release**, espere um minuto e clique em **Start**.
4. A conta precisa ter um personagem no jogo que você escolheu, POE2 ou POE1.
5. Confira o **Game realm**.
6. No cliente do jogo, leve o personagem ao próprio esconderijo e depois saia do jogo. De alguns outros lugares o serviço não consegue entrar no jogo.
7. Logo depois de uma atualização do jogo ou durante a manutenção do jogo, ninguém consegue entrar. Espere.
8. Não clique em **Start** repetidas vezes depois de um erro. Espere alguns minutos entre as tentativas.

Se ainda falhar, escreva ao suporte com o texto do cartão. Nunca envie a sua senha.

[Voltar ao índice](#contents)

<a name="tradenode-notifications"></a>

## Notificações

1. Abra **Notifications**.
2. Clique em **Link Discord** ou **Link Telegram** e siga os passos.
3. Marque os eventos que você quer, para cada canal separadamente.
4. Clique em **Send a test**. Funciona uma vez por minuto.

**Unlink** desconecta um canal.

Enquanto a sua assinatura está ativa, vincular o Discord aqui também lhe dá automaticamente o cargo TradeNode no nosso servidor do Discord e, com ele, o canal privado do TradeNode. Ninguém precisa dá-lo a você. Se o cargo estiver faltando, confira se você entrou no servidor com a mesma conta do Discord que está vinculada aqui. Se ainda assim ele não vier, escreva ao suporte.

<a name="tradenode-notification-events"></a>

### Eventos

| Grupo | Eventos |
|---|---|
| Precisam de você | **Waiting for you**, **Trading stopped**, **A POESESSID was refused**, **Account stopped**, **Searches stopped**, **Scheduled sign-in failed** |
| Conexão | **Session dropped**, **Search rate limited**, **Server problems**, **Server updates** |
| Compras | **Purchases**, **Failed purchases**, **Purchase summary** |
| Loja (POE2) | **Item listed in your shop**, **Shop listing problems** |
| Currency Exchange (POE2) | **Exchange order placed**, **Exchange order filled**, **Exchange: stash tab full**, **Exchange: gold limit**, **Exchange problem**, **Exchange stopped** |
| Serviço | **Updates**, **Service notices**, **Payments and services**, **Billing and service problems** |

No início, estes estão desligados: **Purchases**, **Failed purchases**, **Search rate limited**, **Item listed in your shop**, **Exchange order placed** e **Exchange order filled**. Marque-os se quiser uma mensagem para cada um.

- **Purchase summary** chega a cada 1, 3, 5, 9, 12 ou 24 horas, conforme você escolher, e somente quando algo foi tentado. Quando você muda o intervalo e salva, a contagem recomeça nesse momento: o primeiro resumo chega um intervalo completo depois e cobre só esse tempo.
- **Billing and service problems** também avisa que um IP adicional termina em breve, que a renovação automática dele falhou ou que o período dele terminou.
- **Message contents** define quais linhas uma mensagem de compra tem e a ordem delas. **Preview** a mostra.
- Para silenciar uma pesquisa, abra **Edit this search** e desmarque ali a caixa de notificação.

<a name="tradenode-popups"></a>

### Pop-ups e som no painel

- **Show pop-ups on this panel** os liga e desliga. O painel precisa estar aberto.
- **Close a pop-up after (seconds)**: de 0 a 3600. 0 o mantém até você fechá-lo.
- **Play a sound** liga o som. Escolha o som e o volume. Sem som: clique uma vez em qualquer lugar da página, os navegadores precisam disso.

Se nenhuma mensagem chega ao Discord ou ao Telegram, confira se a sua assinatura está ativa, o canal está vinculado, o evento está marcado na coluna dele e **Send a test** chega. No Discord, permita mensagens diretas do servidor. No Telegram, não bloqueie o bot.

[Voltar ao índice](#contents)

<a name="tradenode-subscriptions"></a>

## Cobrança

**Billing** reúne **Optional services**, **Subscription**, **Balance**, **Licence keys**, **Billing history** e **Orders**. Os preços são mostrados ali antes de você pagar.

**Subscription** tem uma linha para POE2 e uma linha para POE1, cada uma com a própria data de término.

- Comprar: clique em **Buy 30 days for POE2** ou **Buy 30 days for POE1**, ou em **Pay … from balance** na linha. Esse botão aparece quando o seu saldo é suficiente.
- Renovar: clique em **Renew POE2 for 30 days** ou **Renew POE1 for 30 days**. Os 30 dias são somados ao que resta, então você não perde nada renovando cedo, também com a renovação automática ligada. O mesmo vale para IPs adicionais e helpers. Você também pode renovar depois do fim.
- Renovar sozinha: marque **Renew POE2 automatically from my balance** (o mesmo para POE1). Ela paga 24 horas antes do fim. Se o saldo for baixo demais, nada é cobrado e você recebe um e-mail. É tentado uma vez para cada período: depois de uma recarga, renove à mão. A chave continua ligada para o período seguinte. Uma assinatura que já terminou não é renovada sozinha.
- Congelada pelo suporte: a conta é parada e os dias restantes são mantidos. Escreva ao suporte.

Às vezes não há lugar livre para uma nova assinatura, ou os primeiros 30 dias custam mais. **Billing** avisa antes de você pagar. A renovação mantém o preço usual enquanto a sua assinatura está ativa. Se você a deixar terminar e todos os lugares estiverem ocupados, começar de novo custa o mesmo que uma nova. Então renove a tempo.

<a name="tradenode-pay"></a>

### Pague um pedido

No painel, você paga com criptomoeda. Ele não aceita cartões bancários nem PayPal. Escolha a moeda em **Pay with**: ali estão as moedas que você pode usar agora. Envie exatamente o valor mostrado, na mesma rede, antes de a fatura terminar.

| Status do pedido | O que fazer |
|---|---|
| **Awaiting payment** | Pague. **Pay** ou **Resume payment** abre a fatura de novo. Para helpers, **Cancel invoice** a cancela. |
| **Paid** | Pronto. |
| **Under review** | O pagamento precisa ser conferido à mão, por exemplo porque o valor é diferente. Escreva ao suporte se durar, e também antes de enviar qualquer coisa de novo. Com USDT, o pedido também se conclui sozinho se exatamente o valor mostrado chegar antes de o tempo dele acabar. |
| **Expired** | O tempo acabou. Não pague: faça um novo pedido. Se você já enviou o dinheiro, ele não está perdido: escreva ao suporte com o número do pedido, ele pode creditá-lo neste pedido. |
| **Canceled** | Foi cancelado. |

**Com cartão bancário:** compre uma chave do TradeNode em uma das lojas online Digiseller, Plati ou FunPay e depois [use-a como voucher](#tradenode-vouchers) em **Billing**. Se a página que abre depois de uma compra na Digiseller disser que a Digiseller não está respondendo, nada se perdeu: abra o mesmo link de novo em alguns minutos.

**Teste e reembolsos:** o TradeNode não tem período de teste, e os pagamentos não são reembolsados. Se você não tem certeza, leia primeiro [o que o TradeNode faz](#tradenode) e pergunte no nosso servidor do Discord antes de pagar.

Um pagamento em cripto precisa de algum tempo para ser confirmado pela rede. Um pagamento enviado nos últimos minutos do prazo também conta: o pedido muda sozinho para **Paid** assim que o pagamento é encontrado, mesmo que até lá apareça **Expired**. Se você pagou e o pedido não muda, escreva ao suporte com o número do pedido.

<a name="tradenode-balance"></a>

### Saldo

Recarregue em **Balance**. O painel mostra o valor mínimo e o máximo. O saldo paga assinaturas, IPs adicionais, helpers e renovações automáticas. Ele não é pago de volta em dinheiro.

<a name="tradenode-vouchers"></a>

### Vouchers

Uma chave de voucher dá 30 dias de TradeNode para o jogo que você escolher.

Para usar: cole a chave em **Voucher key**, clique em **Redeem voucher** e depois clique no botão do jogo.

Para comprar: em **Buy voucher keys**, escolha quantas, de 1 a 20 em um pedido. Depois do pagamento, clique em **Reveal voucher keys** em **Orders**. Elas são mostradas uma vez e também enviadas por e-mail. Guarde-as.

O botão fica por sete dias ou até você clicar nele, na página do pedido e em **Orders**, também quando o e-mail não pôde ser entregue. Se você não abriu as chaves e o e-mail não chegou, por exemplo porque o endereço estava errado, escreva ao suporte com o número do pedido: ele pode enviá-las ao endereço certo.

- Uma chave recusada não é gasta. A mensagem diz o motivo: por exemplo, pode não haver lugar para uma nova assinatura agora. Tente mais tarde ou pergunte ao suporte. Uma chave comprada pelo preço mais alto, quando todos os lugares estavam ocupados, não precisa de um lugar livre, só de um endereço IP livre. Se não houver nenhum, o painel dá a mesma resposta: "All places on the server are taken right now". Nesse caso não compre outra chave, escreva ao suporte.
- **Pending subscription credits**: clique em **Apply (+30 days)** e escolha o jogo.

<a name="tradenode-fixer-keys"></a>

### Chaves de licença do POEFixer

**Licence keys** vende chaves para o programa POEFixer no seu PC. Elas não são uma assinatura do TradeNode, e uma assinatura do TradeNode não é uma chave do programa.

1. Escolha o tipo de chave, quantas (de 1 a 50) e por quantos dias (de 1 a 365).
2. Clique em **Buy keys** e pague.
3. As suas chaves estão em **Your keys**. **Copy** copia uma. Os dias começam quando a chave é usada pela primeira vez.

[Voltar ao índice](#contents)

<a name="tradenode-security"></a>

## Segurança da conta web

Abra **Settings**.

- **Change password** desconecta você em todos os dispositivos. Se você entra com o Google, clique em **Signed in with Google, or forgot your password? Email me a set-password link** e escolha uma senha a partir do e-mail.
- **Change email**: digite o novo endereço e clique em **Send confirmation link**. O endereço antigo continua até você abrir o link.
- **Signed-in devices** mostra onde você está conectado. **Sign out everywhere** encerra todas as sessões.

Para ligar a autenticação em duas etapas, digite a sua senha atual, clique em **Set up authenticator**, escaneie o código com um aplicativo autenticador, digite o código dele e clique em **Turn on two-factor**. Salve os dez códigos de recuperação: eles são mostrados uma vez, e cada um funciona uma vez. Depois entre de novo.

Para desligar, clique em **Turn off two-factor**. **Replace recovery codes** cria dez novos e encerra os antigos.

Perdeu o telefone: entre com um código de recuperação e configure de novo. Não restam códigos de recuperação: escreva ao suporte e informe o endereço de e-mail da sua conta.

Ninguém do suporte pede a sua senha, código de login, códigos de recuperação ou POESESSID. Não os envie a ninguém.

Para que a sua conta web e os dados dela sejam excluídos, escreva ao suporte.

[Voltar ao índice](#contents)

<a name="tradenode-help"></a>

## Atualizações, suporte e perguntas

**Changelog**, no menu do painel, lista o que mudou. O mesmo é publicado no nosso servidor do Discord.

Durante uma atualização do servidor, o painel mostra uma faixa. O comércio pausa. Depois da atualização, cada conta que estava rodando inicia de novo e continua o comércio sozinha. Uma conta que você mesmo parou durante a atualização continua parada. Uma conta sem senha salva pode pedi-la depois.

Se um botão não faz nada, ou o painel diz que a página está desatualizada, recarregue a página e clique de novo.

Suporte: o nosso [servidor do Discord](https://discord.gg/ysg64jfG62). O painel mostra os contatos atuais sempre que pede que você escreva ao suporte.

Envie: qual jogo, o nome da conta no painel, o texto da mensagem ou da faixa e o número de **Case** da compra ou o número do pedido. Nunca envie senhas, códigos, chaves de voucher ou POESESSID.

<a name="tradenode-faq"></a>

### Perguntas comuns

*O meu computador precisa estar ligado?* Não. O TradeNode funciona com o seu computador desligado. Feche o painel quando as pesquisas estiverem rodando.

*O meu personagem precisa estar online no meu PC?* Não. Saia do jogo: o próprio TradeNode entra na conta.

*Qual Game realm é o melhor?* **Texas (US)**. Ele é marcado como **Best** no painel. Os reinos são servidores de login do jogo. Para o TradeNode, o reino perto da sua casa não importa, porque o seu computador não participa.

*Posso jogar enquanto ele negocia?* Não na mesma conta do jogo. Clique antes em **Stop & release**, ou jogue em outra conta.

*Ele compra itens que já estão anunciados?* Não. Uma pesquisa compra só o que é anunciado depois que você a iniciou.

*O Search refresh compra mais rápido?* Não. Ele repete uma pesquisa em cada IP para pegar anúncios que a pesquisa ao vivo perdeu: veja [Search refresh](#tradenode-search-refresh).

*Duas contas podem negociar ao mesmo tempo?* Uma de cada jogo, com uma assinatura para cada jogo. Duas contas do mesmo jogo se revezam, também com duas assinaturas: veja [Agenda](#tradenode-schedule).

*Existe um limite de gastos?* Não. Defina limites de preço nas pesquisas e use o [filtro de moeda](#tradenode-currency-filter).

*Por que foi comprado um item que eu não queria?* Ele correspondeu a uma das suas pesquisas. Abra a linha dele nos **Trade Logs** para ver qual, e deixe essa pesquisa mais específica.

*Por que um item comprado não está no meu baú?* Confira primeiro a mochila: o armazenamento só começa quando a mochila passa da sua porcentagem. Um item que cobre uma [célula protegida](#tradenode-protected-cells) sem moeda fica lá. Depois confira as outras abas e, no POE2, a loja, se o anúncio estiver ligado.

*Preciso de uma chave do POEFixer?* Não. O TradeNode tem a própria assinatura.

*Ele também cria itens ou joga mapas?* Não. O TradeNode só negocia: compra, usa o baú e, no POE2, anuncia itens e usa a Currency Exchange.

*Qual pesquisa comprou este item?* A linha dele nos **Trade Logs** cita o grupo e a descrição da pesquisa.

*Ele funciona depois de uma atualização do jogo?* Ele pode pausar até o serviço estar pronto para a nova versão. O **Changelog** e o nosso servidor do Discord dizem quando.

*Posso pagar com cartão bancário?* Não no painel, mas sim nas lojas online Digiseller, Plati e FunPay: veja [Pague um pedido](#tradenode-pay).

*Existe período de teste ou reembolso?* Não. O TradeNode não tem período de teste, e os pagamentos não são reembolsados.

*É seguro para a minha conta do jogo?* Não, ninguém pode prometer isso. O comércio automático é mais arriscado do que as outras funções dos nossos programas. O TradeNode joga com a conta por você, e os termos de uso do jogo restringem o jogo automatizado. Contas do jogo que negociam sozinhas são, sim, banidas. Não use uma conta que você não pode perder. A decisão é sua.

[Voltar ao índice](#contents)
