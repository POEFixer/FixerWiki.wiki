# Guia do usuário do POE2Fixer

Este guia é do POE2Fixer, o programa para Windows para Path of Exile 2. Nos próprios menus, o programa se chama POEFixer. O programa para Path of Exile 1 é um download separado, com [o seu próprio guia](POE1Fixer-PT).

[Todos os idiomas](Home) · [Trade Bridge](Trade-Bridge-PT) · [Cookies de comércio](Trade-Cookies-PT) · [TradeNode](TradeNode-PT)

Escolha o que você quer fazer. Não é preciso ler o guia inteiro.

<a name="contents"></a>

| Quero… | Abra |
|---|---|
| Baixar, entrar, escolher grátis ou pago | [Primeiros passos](#get-the-program) |
| Resolver uma mensagem de login | [Problemas de login](#sign-in-problems) |
| Me achar no menu | [O menu](#menu) |
| Encontrar e comprar itens | [Comércio](#trade), [primeira pesquisa](#first-search), [todas as configurações de comércio](#trade-settings) |
| Negociar com o jogo fechado | [Pacotes](#packages) |
| Negociar no PoE 2 ou no PoE 1 com o computador desligado | [TradeNode](#tradenode) |
| Negociar moeda automaticamente | [Casa de Câmbio](#currency-exchange) |
| Ver o mapa, as rotas e as recompensas | [Radar](#radar), [Guia da campanha](#campaign-guide), [Expedição](#expedition), [Runeshapes](#runeshapes), [Atlas](#atlas) |
| Planejar o Templo Vaal | [Templo](#temple) <!-- since 425 --> |
| Ver barras de vida e buffs | [Barras de vida](#health-bars), [Ícones de buff](#buff-icons) |
| Usar frascos, atalhos e criação de itens | [AutoPot](#auto-pot), [Atalhos](#hotkeys), [AutoCraft](#auto-craft) |
| Mudar a aparência do jogo | [Smoother](#smoother), [Ocultar efeitos](#effect-removal), [Gráficos do jogo](#game-graphics), [Outros ajustes visuais do jogo](#game-others) |
| Adicionar plugins | [Plugins](#plugins), [lista de plugins](#plugin-list) |
| Mudar idioma, velocidade, preços ou avisos | [Configurações](#settings), [Preços](#prices), [Notificações](#notifications) |
| Resolver um problema ou pedir ajuda | [Solução de problemas](#help), [Logs e suporte](#logs) |

Os nomes em **negrito** são botões, caixas e páginas como o programa os mostra em português do Brasil.

<a name="quick-start"></a>

## Início rápido

1. [Baixe e inicie o POE2Fixer](#get-the-program) e depois [entre](#sign-in) com a sua chave ou como **Grátis**.
2. Instale a atualização, se for oferecida. Enquanto houver uma, a versão na ponta direita da fileira de cima é um botão de atualizar.
3. Espere os dados do jogo chegarem. A primeira inicialização os baixa uma vez; uma faixa acima das abas mostra o progresso ([Dados do jogo](#game-data)).
4. Abra **Configuração → Configurações** para escolher o idioma do programa e o tamanho do texto. O POEFixer detecta o idioma do jogo sozinho ([Idioma do programa e do jogo](#languages)).
5. Para o mapa, as barras de vida e outros recursos mostrados no jogo, inicie o PoE 2 e entre com o seu personagem. Coloque o jogo em tela cheia em janela (windowed fullscreen) nas opções gráficas dele.
6. Pressione **Insert** para mostrar ou ocultar o menu, a menos que você tenha mudado essa tecla.
7. Ligue o recurso de que precisa. Comece com as configurações padrão dele e mude só o que você quiser mudar.

Para o comércio, escolha a opção que serve para você:

| Opção | O que precisa ficar aberto? | Guia |
|---|---|---|
| Comércio pela janela do jogo | O POEFixer e o jogo | [Comércio](#trade) |
| Pacotes | O POEFixer; também o navegador, se você usar a Trade Bridge | [Pacotes](#packages) |
| TradeNode hospedado (PoE 2 e PoE 1) | Nada: o serviço continua comprando depois que você fecha o painel e desliga o computador | [TradeNode](TradeNode-PT) |

Antes de começar as compras automáticas, abra **Atalhos** e defina uma tecla para **Parar Operações de Comércio**. Nenhuma tecla vem definida por padrão.

<a name="get-the-program"></a>

## Baixe o programa

1. Baixe o POE2Fixer [do nosso site](https://poefixer.trade/download/latest?product=poe2). Se o site não abrir para você, baixe-o [do GitHub](https://github.com/POEFixer/PoeFixer/releases/latest/download/PoeFixer.zip). Para Path of Exile 1 há um programa separado, o [POE1Fixer](https://poefixer.trade/download/latest?product=poe1).
2. Coloque o programa em uma pasta própria, onde o Windows deixe gravar arquivos. As configurações, os logs e os dados baixados ficam nessa pasta.
3. Inicie o programa e concorde quando o Windows pedir direitos de administrador. O POEFixer não inicia sem eles.
4. [Entre](#sign-in).

Se você recebeu o programa em um arquivo compactado, descompacte antes. Não o inicie de dentro do arquivo: ele não conseguiria guardar as configurações ali.

O POE2Fixer é um programa para Windows. Não há versão para Linux, macOS ou celulares.

<a name="does-not-start"></a>

### O programa não inicia, fecha logo ou é apagado

Siga estes passos em ordem. Depois de cada um, tente iniciar o programa de novo.

1. Extraia o arquivo inteiro para uma pasta normal e inicie o programa a partir dela. Uma mensagem dizendo que `Resources\language\en.json` está ausente ou danificado tem a mesma causa: o programa foi iniciado de dentro do arquivo compactado, ou faltam arquivos na pasta `Resources` dele.
2. O Windows Defender ou outro antivírus apagou o arquivo ou o bloqueia: adicione a pasta do programa às exceções e depois baixe o programa novamente em [poefixer.trade](https://poefixer.trade/download/latest?product=poe2) ([GitHub](https://github.com/POEFixer/PoeFixer/releases/latest/download/PoeFixer.zip)). O Defender pode voltar a se ligar sozinho depois de reiniciar ou de uma atualização do Windows.
3. Instale o Microsoft Visual C++ Redistributable (x64), de microsoft.com, e reinicie o computador.
4. Coloque um download novo em uma pasta nova e vazia e inicie-o ali, sem as suas configurações antigas.
5. Uma mensagem diz que outra cópia está rodando: veja [abaixo](#second-copy).
6. Uma mensagem diz que o programa não consegue criar uma pasta: mova a pasta inteira do programa para um lugar normal, por exemplo `C:\POEFixer`, ou permita o programa na Segurança do Windows, em "Acesso a pastas controladas".
7. Uma mensagem diz que o Windows recusou uma etapa necessária e mostra um código: reinicie o PC, adicione a pasta do programa às exceções do antivírus e baixe o programa de novo em uma pasta nova. Se continuar, envie o código ao suporte.
8. Uma mensagem fala de Direct3D 11: atualize o driver de vídeo e reinicie o PC. Se só a placa de vídeo falhar, o programa inicia mesmo assim e o processador desenha o overlay. Se isso acontecer a cada início, defina **Desenhar o overlay com** como **Processador** em **Configuração → Configurações**.

Se ele ainda fechar, escreva ao suporte: a sua versão do Windows, a versão do programa, se há um antivírus ligado e o texto exato do erro. Se a pasta `CrashReports`, ao lado do programa, tiver um arquivo novo, avise.

<a name="game-not-found"></a>

### O programa não encontra o jogo

O POE2Fixer encontra apenas o Path of Exile 2. Steam, Epic e o cliente standalone funcionam. Não é preciso chave para isso.

1. Inicie o Path of Exile 2. Se o Path of Exile 1 estiver rodando, feche-o: este programa não consegue usá-lo, e não há uma opção de troca para ele. O [POE1Fixer](POE1Fixer-PT) é um download separado.
2. Coloque o jogo em "Windowed Fullscreen" (tela cheia em janela) nas opções gráficas dele. Em tela cheia exclusiva nada pode ser desenhado sobre o jogo, e parece que o programa não está conectado.
3. Em **Configuração → Configurações**, desmarque **Não procurar o jogo**.
4. Há duas ou mais janelas do jogo abertas: o programa trabalha com a que está na frente quando se conecta, e fica com ela até esse jogo fechar. Para escolher você mesmo, ligue **Seleção manual de processo** e escolha o jogo em **Processo:**.
5. Reinicie o POEFixer com o jogo rodando.

<a name="second-copy"></a>

### Duas cópias, ou "already running"

Uma pasta roda uma cópia do programa. Quando você o inicia de novo, uma mensagem diz que outra cópia já está rodando a partir desta pasta. Se você acabou de fechar o programa, um novo início espera até 15 segundos para a cópia antiga terminar.

- Você não vê a primeira cópia: procure o ícone dela ao lado do relógio do Windows e clique nele.
- A primeira cópia travou ou não fechou: encerre o POEFixer no Gerenciador de Tarefas do Windows, ou reinicie o Windows. Depois inicie-o de novo.
- Você quer duas cópias: coloque a segunda em uma pasta própria e inicie-a ali.

Uma chave paga roda em uma cópia por vez, também em dois computadores. Se você entrar com a mesma chave em uma segunda cópia, a primeira mostra uma mensagem e fecha. Para duas cópias pagas ao mesmo tempo, você precisa de duas chaves. Cópias gratuitas não têm esse limite.

<a name="reset-settings"></a>

### Redefina todas as configurações ou uma parte, ou remova o programa

Não há um botão de redefinir no programa. Se o problema é só a tecla do menu, veja [A tecla do menu](#menu-key).

Tudo o que o POEFixer guarda está na própria pasta dele. As configurações ficam na pasta `Configs`, ali dentro.

Para recomeçar com as configurações padrão:

1. Feche o POEFixer.
2. Renomeie a pasta `Configs`, por exemplo para `Configs_old`. Isso redefine as suas pesquisas, atalhos, modelos de craft, o login salvo dos Pacotes e todas as outras configurações do programa. Os plugins e os seus alvos do radar mantêm as configurações deles.
3. Inicie o POEFixer. Se quiser as configurações antigas de volta, feche-o e dê à pasta antiga o nome dela novamente.

Para redefinir só uma parte, faça o mesmo com uma pasta dentro de `Configs`:

| Pasta em `Configs` | O que volta ao padrão |
|---|---|
| `radar` | Radar, mecânicas de liga, planejador de expedição, ícones de buff |
| `atlas` | Atlas, com as buscas e os grupos de mapas |
| `temple` | Templo: seus planos, os templos que você marcou e os fechamentos contados <!-- since 425 --> |
| `health_bar` | Barras de vida |
| `auto_pot` | AutoPot |
| `auto_craft` | AutoCraft, com os modelos e o histórico |
| `trade` | Pesquisas, grupos, Registros de comércio e as regras da Casa de Câmbio |
| `prices` | Liga de preços, fonte de preços e os seus próprios preços |
| `general` | Idioma, aparência, atalhos, tudo de **Comércio → Configurações**, limites de gastos, cookies, o login dos Pacotes, Visual |

Exporte antes as suas pesquisas se for redefinir `trade` ([como](#trade-groups)).

Se um arquivo de configuração estiver danificado ou tiver um valor errado, só volta ao padrão o que não pode ser lido. O programa guarda o arquivo como estava ao lado, com o final `.rejected`.

Para um começo completamente limpo, baixe o programa novamente em uma pasta nova e vazia.

Para remover o programa:

1. Se você usou o [Smoother](#smoother), feche o jogo e clique antes em **Reverter Alterações**. Se você não tem mais o backup, deixe a Steam ou o launcher do jogo reparar os arquivos do jogo.
2. Feche o POEFixer e apague a pasta dele.

<a name="sign-in"></a>

## Entrar

O programa abre com a janela de login.

- Com uma chave: cole-a em **Insira a Chave de Licença:** e clique em **Pago** ou pressione a tecla Enter.
- Sem chave: clique em **Grátis**.

A chave é lembrada depois de funcionar uma vez, e o campo já vem preenchido na próxima inicialização. Se você clicar em **Pago** com o campo vazio, abre uma janela com **Erro de autenticação**: feche-a e depois digite a chave ou clique em **Grátis**.

**Idioma**, **Tema** e **Escala da fonte** também podem ser mudados nessa janela. O número no canto inferior direito é a versão do programa; o suporte pode pedi-lo.

Se aparecer uma mensagem em vez do menu, veja [Problemas de login](#sign-in-problems).

<a name="free-and-paid"></a>

## Grátis, pago e comércio por pacotes

**Grátis**, sem chave:

- AutoPot, atalhos personalizados, AutoCraft, Atlas, Barras de vida, Smoother
- Visual: prévia de MTX, ocultação de efeitos, gráficos, texto e coleta automática
- Plugins: todos os plugins do catálogo podem ser instalados de graça
- Usuário limitado, preços, configurações e notificações pop-up no PC
- Templo: o planejador do Templo Vaal e as próximas jogadas <!-- since 425 -->

Uma chave paga é necessária para:

- Comércio: Live Search, Compra manual, Auto-Armazenar e Casa de Câmbio
- Radar com tudo o que está na aba dele: a sobreposição do mapa, o guia da campanha, as mecânicas de liga, o planejador de expedição, os ícones de buff, os fogos-fátuos e a luz do Wildwood
- Notificações no Telegram e no Discord

Há dois tipos de chave:

| Chave | O que ela libera |
|---|---|
| A chave comum | Tudo das duas listas acima. O comércio funciona enquanto o jogo está aberto no seu PC. |
| A chave com comércio por pacotes | Tudo da chave comum, mais os [Pacotes](#packages): negociar com o jogo fechado. |

Você só precisa de uma delas. A chave com comércio por pacotes inclui a comum, então nunca compre as duas. Cada preço na página de compra é o preço inteiro daquela chave: nada é somado a ele.

Para adicionar o comércio por pacotes a uma chave comum: entre com ela, abra **Comércio → Configurações**, escolha **Pacotes (Snipe por pacotes)** em **Método de Escaneamento** e clique em **Desbloquear comércio por pacotes**. A página que abre mostra o preço pelos dias que a sua chave ainda tem. Se ela disser que existe um pedido de upgrade não pago, o link de pagamento está no seu e-mail.

- Onde comprar: em poefixer.trade, com criptomoeda. Com cartão bancário: nas lojas online Digiseller, Plati e FunPay, ou com um Reseller (revendedor) no nosso servidor do Discord.
- Uma chave funciona no POE2Fixer e no POE1Fixer. O comércio por pacotes faz parte apenas do POE2Fixer. O [TradeNode](TradeNode-PT) é uma assinatura separada; nenhuma chave o inclui.
- Uma chave não é presa a um computador: você pode entrar com ela em outro PC. Ela roda em uma cópia do programa por vez.
- O tempo de uma chave começa a contar quando você a usa pela primeira vez, não quando você a compra.
- Para ver o que você tem, passe o mouse sobre a versão na ponta direita da fileira de cima: **Versão gratuita**, **Versão paga** ou **Versão paga + comércio por pacotes**. Com uma chave, também aparece o tempo restante.

Uma página que você não pode usar mostra um cadeado e o motivo:

| Mensagem | O que fazer |
|---|---|
| **Chave de licença necessária** | Clique em **Comprar uma chave**, ou entre com a chave que você tem. |
| **O comércio por pacotes é uma assinatura separada** | Clique em **Desbloquear comércio por pacotes**. Abre uma página com o preço pelos dias que a sua chave ainda tem. |
| **Aguardando o servidor** | Deixe o POEFixer aberto. A página volta sozinha. |
| **Temporariamente indisponível** | O recurso está desligado por enquanto. Tente mais tarde; **Entrar no Discord** tem as novidades. |

Quais recursos são gratuitos pode mudar. Se esta lista e um cadeado no programa discordarem, o cadeado está certo.

<a name="what-it-does-not-do"></a>

### O que o programa não faz

Não há nenhuma função, grátis ou paga, que jogue a campanha, suba o nível de um personagem, limpe mapas ou farme sozinha. Quem joga é você; o programa mostra coisas, pressiona teclas segundo as suas regras, cria itens e negocia.

O que chega mais perto: o plugin [Follow Bot](#follow-bot) faz um segundo personagem seguir você, o [guia da campanha](#campaign-guide) mostra o caminho pelos atos e a [coleta automática](#auto-loot) pega itens.

<a name="sign-in-problems"></a>

## Problemas de login

A janela nomeia o problema e lista o que tentar. Embaixo, ela mostra um código de erro e a hora. Algumas janelas têm um botão **Copiar log**, que copia essas informações: envie esse texto ao suporte. Se não houver esse botão, envie uma captura de tela da janela. Nunca envie a sua chave em um canal público.

| Mensagem | O que fazer |
|---|---|
| **O relógio do sistema está fora de sincronia** | Clique em **Abrir Configurações de Hora** e escolha Sincronizar agora. Ligue o ajuste automático da hora e do fuso horário. Se voltar, confira se o serviço W32Time do Windows está em execução. |
| **Chave de licença inválida** | Verifique se a chave não tem erros de digitação. Sem chave, clique em **Grátis**. |
| **Assinatura expirada** | Clique em **Renovar**, ou entre com **Grátis**. |
| **Chave de licença congelada** | A chave está pausada. Clique em **Contatar suporte**. |
| **Chave desativada pelo administrador** | Clique em **Contatar suporte** e pergunte o motivo. |
| **Chave de licença banida**, **Dispositivo banido** | Leia o motivo na janela. Clique em **Contatar suporte** e adicione o texto de **Copiar log**. |
| **Não foi possível conectar ao servidor** | Verifique a conexão com a internet. Desligue a VPN ou o proxy. Adicione o POEFixer às exceções do antivírus e do firewall. Uma rede de empresa pode bloquear a conexão. Espere alguns minutos e clique em **Tentar agora**. Se falha só na sua conexão de internet, o seu provedor pode estar bloqueando: veja abaixo da tabela. |
| **Resposta suspeita do servidor** | Desligue a VPN ou o proxy, e a opção do antivírus que verifica o tráfego criptografado (HTTPS). Se continuar, instale o POEFixer novamente a partir do site oficial. |
| **Incompatibilidade de protocolo** | Atualize o POEFixer. Se você tem a versão mais nova, o servidor pode estar em manutenção: tente mais tarde. |
| **Falha ao obter o ID de hardware** | Inicie o POEFixer como administrador. Reinicie o PC e inicie o programa de novo. Se o erro voltar, inicie o serviço do Windows "Instrumentação de Gerenciamento do Windows" (Windows Management Instrumentation). |
| **Erro criptográfico interno** | Reinicie o Windows. Confira se o serviço CNG Key Isolation do Windows está em execução. Se continuar, instale o POEFixer novamente. |
| **O serviço está pausado no momento** | Espere um pouco e tente de novo. O nosso servidor do Discord avisa quando ele voltar. |
| **A versão gratuita está desativada no momento** | Entre com uma chave ou tente de novo mais tarde. |
| **Erro de autenticação** | Verifique a conexão com a internet e tente de novo em alguns minutos. Se continuar, envie o log ao suporte. |

**Não foi possível conectar ao servidor** embora a internet funcione: alguns provedores de internet bloqueiam a conexão. Então tente o contrário:

- Ligue uma VPN, ou use outra conexão, por exemplo a do seu celular.
- Se você usa um programa contra esse tipo de bloqueio, desligue-o, inicie o POEFixer, entre e depois ligue-o de novo.

**O POEFixer se fechou sozinho da última vez**, ao iniciar, significa que o programa perdeu a conexão e não conseguiu restabelecê-la, ou que o servidor se recusou a restabelecê-la, por exemplo porque a chave tinha acabado. Se você está conectado agora, já passou. Se acontece com frequência, verifique a conexão com a internet. **O servidor fechou o POEFixer da última vez** diz o motivo, por exemplo que a sua chave foi iniciada em outra cópia, e o que fazer.

<a name="menu"></a>

## O menu

Passe o mouse sobre os ícones da fileira de cima para ver os nomes. A fileira mostra desenhos sem texto. Da esquerda para a direita:

| Aba | O que há nela |
|---|---|
| **Comércio** | [Pesquisas](#trade), [configurações de comércio](#trade-settings), [limites de gastos](#spend-limit), [Casa de Câmbio](#currency-exchange) |
| **Configuração** | [Configurações](#settings) e [Notificações](#notifications) |
| **AutoPot** | [Frascos e vitais](#auto-pot) |
| **Radar** | [A sobreposição do mapa](#radar) |
| **Smoother** | [Patches de arquivos do jogo](#smoother) |
| **Visual** | [Prévia de MTX](#mtx-changer), [efeitos](#effect-removal), [gráficos](#game-graphics), [texto](#game-text-editor), [outros ajustes visuais e coleta automática](#game-others) |
| **AutoCraft** | [Criação de itens](#auto-craft) |
| **Barras de vida** | [Barras de vida](#health-bars) |
| **Atlas** | [Sobreposição do Atlas](#atlas) |
| **Templo** | [Planejador do Templo Vaal](#temple) <!-- since 425 --> |
| **Atalhos** | [Atalhos do sistema e personalizados](#hotkeys) |
| **Usuário limitado** | [Iniciar o jogo como outro usuário do Windows](#launcher) |
| **Plugins** | [Plugins](#plugins) |
| **Depuração** | Só quando o suporte pedir |
| **Logs do Sistema** | [Mensagens do programa](#logs) |

Na ponta direita ficam a versão e **Entrar no Discord**. Quando há uma atualização, a versão é um botão amarelo. Quando o menu está dentro da sobreposição do jogo, **Minimizar** e **Fechar aplicativo** também estão ali; a janela separada do menu tem, no lugar, os botões normais do Windows.

Fechar a janela do menu encerra o POEFixer. Para apenas ocultá-la, pressione Insert ou minimize-a. O ícone ao lado do relógio do Windows a mostra novamente.

Este guia escreve um caminho pelo menu como **Radar → Objetos**: primeiro o ícone na fileira de cima, depois a página dentro dele.

<a name="trade"></a>
<a name="3-trade"></a>
<a name="2-trade"></a>
<a name="2-trade-cookies"></a>
<a name="1-login-trade-browser"></a>

## Comércio

O comércio precisa de uma chave paga. A aba **Comércio** tem quatro páginas: **Links** (as suas pesquisas), **Configurações**, **Limite de gastos** e **Casa de Câmbio**.

Escolha antes duas coisas em **Comércio → Configurações**:

- **Método de Escaneamento** decide como as compras são feitas. Escolha **Memória (Modo Usuário)** para negociar com o PoE 2 aberto, ou **Pacotes (Snipe por pacotes)** para negociar com o jogo fechado. Os Pacotes precisam de uma chave com comércio por pacotes.
- **Fonte de dados do trade** decide como o POEFixer acompanha o site de comércio, veja abaixo.

<a name="trade-data-source"></a>

### Extensão do navegador ou Integrado (tls-client)?

As três fazem o mesmo trabalho: acompanham as suas pesquisas e pedem a viagem até o vendedor. A compra em si depende do **Método de Escaneamento**, não desta escolha.

| Fonte de dados do trade | Como funciona | Do que você precisa |
|---|---|---|
| **Extensão do navegador** | As pesquisas rodam no seu próprio navegador, conectado ao site de comércio | Instalar a [Trade Bridge](Trade-Bridge-PT). O navegador fica aberto. Não há cookies para copiar. |
| **Integrado (tls-client)** | O próprio POEFixer conversa com o site de comércio. Não precisa de navegador | Copiar o seu [POESESSID](Trade-Cookies-PT). Copiar um novo quando o site de comércio encerrar a sessão. |
| **Agente TLS remoto** | O mesmo, a partir de um servidor Linux seu | Um servidor, [o agente](Trade-Bridge-PT#remote-agent) nele e o seu POESESSID. O POEFixer fica aberto no seu PC. |

Se uma delas não conectar, escolha outra em **Fonte de dados do trade** e inicie as pesquisas de novo. Se ainda houver pesquisas rodando ou esperando para reconectar, o programa pergunta primeiro: **Desconectar tudo e aplicar** para todas e muda a configuração. Ele pergunta o mesmo quando você muda o **Método de Escaneamento** ou o navegador. Nenhuma das três protege uma conta de um banimento.

O **Agente TLS remoto** não é o serviço hospedado [TradeNode](TradeNode-PT).

<a name="first-search"></a>

### Inicie a sua primeira pesquisa

Nada é comprado até você clicar no botão de play de uma pesquisa. Salvar as configurações não a inicia.

1. Configure a [Trade Bridge](Trade-Bridge-PT) ou os [cookies de comércio](Trade-Cookies-PT).
2. Abra o [site de comércio oficial do PoE 2](https://pathofexile2.com/trade) no navegador. Entre na conta com a qual você vai negociar.
3. Selecione a liga correta. Defina os filtros do item e um preço que você esteja disposto a pagar e execute a pesquisa.
4. Copie o endereço completo da pesquisa no navegador.
5. No POEFixer, abra **Comércio → Links** e clique em **+** acima das pesquisas. Cole o endereço, dê à pesquisa um nome claro e clique em **Rastrear URL**. Se o POEFixer não conseguir adicioná-la, copie de novo o endereço inteiro da página da pesquisa. Ele não precisa terminar com `/live`. Endereços antigos de pesquisas do Path of Exile 2 em pathofexile.com são trocados para o site novo automaticamente; pesquisas do Path of Exile 1 não são aceitas.
6. Coloque a moeda das compras no inventário do seu personagem. Não conte com moeda que está no baú. Tenha também ouro suficiente e espaço livre. O POEFixer pode [repor a moeda](#currency-refill) para você.
   Se este personagem nunca comprou de Ange, compre antes um item dela à mão no jogo. Sem isso, todas as compras podem falhar.
7. Com **Memória (Modo Usuário)**, fique no seu esconderijo ou em uma cidade. As pesquisas ficam pausadas enquanto você está em um mapa.
8. Inicie essa pesquisa com o botão de play dela. Confira o status e os **Registros de comércio**.

O seu personagem precisa ter pelo menos o nível 25: o site de trade recusa níveis menores.

Comece com uma pesquisa bem específica. Adicione outras depois de conferir a primeira. O site de comércio permite cerca de 20 pesquisas ao vivo ao mesmo tempo por conta; uma pesquisa acima desse número não conecta. Pesquisas abertas no seu navegador também contam. Nenhuma chave aumenta esse limite.

O preço máximo que você quer pagar deve ir na pesquisa do site de comércio, nos [filtros de moeda](#currency-filters) da pesquisa no POEFixer, ou nos dois. Um [limite de gastos](#spend-limit) é outra coisa: ele limita a soma de todas as compras.

![Comércio → Links com um grupo de pesquisas e as suas pesquisas](https://i.imgur.com/Rpub8NK.png)

<a name="live-search-and-manual-buy"></a>

### Live Search ou Compra manual

- A Live Search fica esperando itens recém-anunciados que correspondam à sua pesquisa.
- A **Compra manual** compra dos resultados que já estão disponíveis. Use o carrinho de compras ao lado de uma pesquisa, digite a quantidade de itens e clique em **Comprar Quantidade Específica**, ou clique em **Comprar TODOS Listados**. A quantidade diz quantos anúncios a compra tenta no máximo; um anúncio que já sumiu também conta.

As duas opções podem fazer compras automaticamente depois de iniciadas. **Comprar TODOS Listados** pode comprar muitos itens, então confira antes a pesquisa e a moeda disponível.

Pare uma pesquisa com o botão de parar dela. Cada grupo tem os próprios botões de iniciar e parar; veja [Grupos, ordem, exportação e importação](#trade-groups). Pare as pesquisas ao vivo antes de usar a Compra manual; deixe a Compra manual terminar antes de iniciar as pesquisas ao vivo de novo.

Se você iniciar uma segunda compra manual enquanto outra roda, ela espera e começa sozinha depois da primeira. Se você cancelar uma compra manual com o personagem no vendedor, ele volta para casa quando **Auto-Esconderijo (/hideout)** está ligado. A tecla de **Parar Operações de Comércio** para tudo de uma vez, também uma compra em andamento e a volta para casa.

**A Compra manual e o limite do site de comércio.** O site de comércio limita quantas requisições a sua conta pode fazer. Com **Memória (Modo Usuário)** e **Extensão do navegador**, uma compra manual de 10 faz cerca de 12: uma para pesquisar, uma para ler os anúncios e uma para cada vendedor. Com **Pacotes (Snipe por pacotes)**, são cerca de 2. Para esbarrar menos no limite:

- Defina um preço mínimo e um máximo razoáveis na pesquisa do site de comércio. A Compra manual começa pelos anúncios mais baratos, e os recusados (vendidos ou muito disputados) são os que gastam requisições mais rápido, porque o próximo vendedor é consultado na hora.
- Faça uma compra só de 10 em vez de várias curtas: cada início pesquisa de novo.
- As pesquisas que você faz à mão no site também contam, assim como outras ferramentas de comércio na mesma conta.
- **Ativar atraso de sussurro**, nas [opções da pesquisa](#search-settings), deixa a compra mais lenta, mas só depois de uma visita a um vendedor, não depois de uma recusa.
- Com **Extensão do navegador**, **Comprar TODOS Listados** ou uma quantidade de 0 pesquisa repetidas vezes até você cancelar.

Se o limite for atingido, não cancele para começar de novo: a Compra manual espera o tempo que o site informa e normalmente continua sozinha.

Quando algo sério dá errado, o POEFixer para todas as compras e mostra **Trade interrompido**: veja [os motivos](#trade-stopped).

Abra as configurações de uma pesquisa para ajustar os [filtros de moeda](#currency-filters) e as [outras opções](#search-settings) dela. Abra os registros dela para ver os resultados dessa pesquisa, ou use o botão de prancheta acima das pesquisas para o histórico combinado.

![Registros de comércio com cada tentativa de compra e o seu resultado](https://i.imgur.com/pF9GILJ.png)

<a name="search-status"></a>

### O que significa o status de uma pesquisa

| Status | Significado |
|---|---|
| **Monitorando** | A pesquisa está conectada e espera anúncios novos. Ela encontra itens, mas não viaja? Veja [abaixo](#trade-teleport-limit). |
| **Vinculando...** | Ela está se conectando, ou espera a próxima tentativa depois de uma queda. Se continuar assim, veja [abaixo](#search-does-not-connect). |
| Espera, com um número de minutos | Com **Extensão do navegador**: as conexões desta hora acabaram, o site de comércio pediu uma pausa à sua conta ou as últimas conexões falharam. A pesquisa se conecta sozinha. Passe o mouse sobre o status para ver qual desses é o caso e o que fazer. Enquanto isso, não pare nem inicie as pesquisas: isso gasta mais conexões. Veja [abaixo](#search-does-not-connect). <!-- since 423 --> |
| **Pausada** | Está conectada, mas não compra agora: por exemplo, você está em um mapa (com **Memória (Modo Usuário)**), a conta não está conectada (com os Pacotes), você pressionou a tecla de pausa ou um limite de gastos foi atingido. |
| **Parado** | Ela está desligada. Clique no botão de iniciar dela. Se ela não puder iniciar, uma janela diz o motivo e o que fazer. |
| **Compra manual** | Está comprando dos anúncios que já existem. |
| Espera: com um número de segundos | O site de comércio pediu para esperar. Ela continua sozinha. |
| **Cloudflare** | O site de comércio quer uma verificação do navegador. Abra o site ou a aba fixada da pesquisa e conclua a verificação. |
| **Requer atualização** | O grupo tem um endereço escolhido em **Conectar por**, e um arquivo da pasta do seu programa é antigo demais para isso. Atualize o POEFixer, ou volte **Conectar por** para **Automático** e inicie a pesquisa de novo. |
| **Duplicada** | A mesma pesquisa já está rodando em outro grupo, em outro agente. |
| **Agente fora do ar** | O [agente remoto](Trade-Bridge-PT#several-agents) desta pesquisa está offline, recusou a chave de pareamento ou está desatualizado. A pesquisa inicia sozinha quando o agente voltar. |
| **Endereço ausente** | O endereço escolhido em **Conectar por** não existe mais. Veja [grupos](#trade-groups). |
| **Pesquisa recusada** pelo site | Com **Extensão do navegador**: o site de trocas fechou esta busca três vezes logo depois de ela conectar, então o POEFixer a parou. Cada tentativa também gasta as conexões das suas outras buscas. Faça a busca de novo em inglês no site de trocas, confira se a liga dela ainda está ativa, coloque o link novo e inicie a busca. |
| **Não está em inglês** | O link traz o nome de um item em outro idioma, e o POEFixer não encontrou o nome em inglês. Veja [abaixo](#search-link-language). |

A linha também conta quantas vezes a pesquisa viajou, comprou e falhou; passe o mouse sobre um número para ver o que ele significa. Os **Registros de comércio** dão o motivo de cada compra.

Se o POEFixer mostrar **A extensão está ativa em dois navegadores. Desative-a em um deles.** acima das buscas: os dois navegadores tiram a conexão um do outro, e as buscas caem o tempo todo. Abra a página de extensões em um dos navegadores e desative o Trade Bridge ali.

<a name="trade-teleport-limit"></a>

### As pesquisas encontram itens, mas não há teleporte

Com **Memória (Modo Usuário)** e **Integrado (tls-client)**, uma pesquisa pode mostrar **Monitorando** e encontrar itens enquanto o personagem não viaja. Nesse caso, o limite do site de comércio para requisições de teleporte está quase esgotado, e o POEFixer espera (**Ativar Limite de Taxa**). O programa não mostra um número para isso. Você só vê isso na aba **Logs do Sistema**, em linhas com `the trade site's rate limit is at 90 %`.

- **O que conta:** cada requisição de teleporte até um vendedor, mesmo recusada, e os teleportes em que você mesmo clica no site de comércio. Encontrar itens não gasta esse limite.
- **Quanto:** o site de comércio aplica o limite por conta. Em dezembro de 2026, ele permitia 15 requisições em um minuto, 75 em 10 minutos e 300 em uma hora. Ele pode mudar esses números.
- **Quanto tempo o POEFixer espera:** normalmente até 10 minutos, e até cerca de uma hora quando o limite da hora se esgota. Ele continua sozinho.
- **O que não ajuda:** parar as pesquisas ou um endereço IP novo. Reiniciar também não libera o limite. Se a espera passar de meia hora, reiniciar uma vez ainda pode ajudar, porque aí o POEFixer pergunta de novo ao site de comércio. Não reinicie muitas vezes: cada início conecta todas as pesquisas de novo, e as conexões têm um limite próprio.

Para esbarrar menos no limite:

1. Desligue **O item está em demanda, teleportar mesmo assim!** em **Comércio → Configurações → Teleporte**. Assim, um item que outra pessoa já está comprando custa uma requisição em vez de duas.
2. Veja nos **Registros de comércio** quais pesquisas mais falham, e deixe-as mais específicas ou desligue-as.
3. Fique em cerca de 4 tentativas por minuto em média, somando todas as pesquisas.

<a name="search-does-not-connect"></a>

### Uma pesquisa fica em Vinculando

1. Abra o site de comércio no navegador e inicie uma pesquisa ao vivo lá. Se também não funcionar lá, o site de comércio está com problema, e todo mundo está com ele. Acontece muito à noite e depois de atualizações do jogo. O POEFixer não pode mudar isso: espere e tente mais tarde.
2. Com **Integrado (tls-client)** ou **Agente TLS remoto**: entre no site de comércio novamente e [copie um POESESSID novo](Trade-Cookies-PT#copy).
3. Com a **Extensão do navegador**: atualize a extensão depois de cada atualização do POEFixer ([como](Trade-Bridge-PT#install)) e deixe as abas fixadas dela abertas.
4. Pare algumas pesquisas se cerca de 20 estiverem rodando, contando também as abertas no seu navegador.
5. Uma pesquisa de uma liga que já acabou não funciona. Faça-a de novo para a liga que você joga.
6. Não fique parando e iniciando a pesquisa toda hora. O programa conecta sozinho; depois de uma falha ele tenta de novo em intervalos de até 5 minutos. Enquanto o site de comércio faz você esperar, nenhuma pesquisa conecta. A espera pode levar minutos, às vezes até uma hora. Iniciar de novo não a encurta. Quando o site de trade reinicia, muitas vezes uma vez por dia por volta das 03:00 UTC, **Integrado (tls-client)** espera cerca de 20 minutos e depois se conecta sozinho.
7. Se ainda assim não conectar, [envie o log ao suporte](#logs).

A aba que a extensão abriu diz `Failed to load search state. The search is no longer valid.` O site não conseguiu abrir a busca para a sua conta. Um link novo raramente ajuda. Quase sempre este navegador não está mais com login em pathofexile2.com, mesmo que buscar lá ainda funcione: uma busca não precisa de login, mas abrir uma busca salva e a busca ao vivo precisam. Um login no site antigo pathofexile.com não conta.

Em horários de muito movimento, principalmente à noite, a mesma mensagem vermelha também pode significar que o site de comércio está sobrecarregado. Então aperte F5 nessa aba, com pausas de uns 20 segundos, até a busca abrir. Se ainda assim não abrir, siga estes passos:

1. No mesmo navegador, abra pathofexile2.com, saia da conta e entre de novo.
2. Teste no site: faça qualquer busca e aperte F5. Se a busca abrir de novo sem a mensagem vermelha, inicie lá uma busca ao vivo com o botão do site.
3. Se as duas coisas funcionarem, feche a aba que o POEFixer abriu, pare a busca no POEFixer e inicie de novo.
4. Se a mensagem vermelha voltar depois do F5, tente sem VPN e com as outras extensões desligadas. Se só esta busca falhar, faça-a de novo: ela é de uma liga encerrada ou o link está danificado.

Com **Extensão do navegador**, a aba da busca abre bem, mas o programa fica em **Vinculando...**: a extensão só conecta umas 15 a 18 vezes por hora, todas as buscas juntas, para o site de trocas não limitar a sua conta. Muitos inícios e paradas, ou uma busca que não consegue conectar, gastam esse número. Aí ela espera, até uma hora, e conecta sozinha. Para começar do zero, feche o navegador por completo uma vez, com todas as janelas, abra de novo e inicie as buscas uma por uma.

Desde a versão 423 o programa mostra quanto falta: a pesquisa mostra então "Espera" e os minutos restantes em vez de **Vinculando...**. <!-- since 423 -->

<a name="search-link-language"></a>

### Um link de busca do site em outro idioma

A partir do POEFixer 422, você pode usar um link do site de trocas em qualquer um dos idiomas dele. O programa passa sozinho os nomes de itens do link para o inglês quando você o adiciona, altera ou importa, e também nas buscas que você já salvou. Ele então avisa, por exemplo: `O link estava em russo. O POEFixer usa a versão dele em inglês.` O nome, o grupo e as configurações da busca continuam os mesmos.

Às vezes ele não consegue: não conhece o nome, ou vários itens têm o mesmo nome nesse idioma. Aí ele avisa acima das buscas, e a busca mostra **Não está em inglês**. Faça o link de novo com os passos abaixo. As palavras que você mesmo digitou na busca também não são traduzidas: escreva-as em inglês.

No POEFixer 421 e anteriores, uma busca feita no site de trocas em um idioma que não seja inglês não conecta. Dá para ver no link: depois de `pathofexile2.com` há uma etiqueta curta como `/ru/`, `/de/` ou `/br/`. A busca fica em **Vinculando...** e a aba dela no navegador diz `Failed to load search state. The search is no longer valid.` O link guarda o nome do item nesse idioma, mas o programa o abre no site em inglês, que não conhece esse nome.

1. Abra `https://pathofexile2.com/trade`, sem essa etiqueta no endereço.
2. Escolha o mesmo item pelo nome em inglês e ponha os mesmos filtros.
3. Coloque o link novo no programa e apague a busca antiga.

Apague em qualquer caso: uma busca que não consegue conectar gasta também as tentativas das outras, no máximo umas 15 por hora. Se outra busca parou por causa disso, ela conecta de novo sozinha dentro de uma hora.

<a name="trade-results"></a>

### Por que um item não foi comprado

A maioria das compras que falham é normal: outro comprador foi mais rápido. Os **Registros de comércio** nomeiam o resultado.

- O personagem não viaja embora um item tenha sido encontrado: outro comprador clicou no mesmo instante. O resultado é **Em demanda**, **Item vendido** ou **Falha no teleporte**. À mão seria a mesma coisa.
- O personagem viaja, mas de vez em quando não compra: o item já não estava lá. Não há nada a consertar.
- O personagem viaja e nunca compra: veja [abaixo](#travels-but-does-not-buy).

| Resultado | Significado |
|---|---|
| **Sucesso** | O item foi comprado. |
| **Compra falhou** | O personagem chegou, mas o item não foi comprado. Geralmente ele já não estava lá. |
| **Falha no teleporte** | O personagem não chegou até o vendedor. Na maioria das vezes, o item já tinha sido vendido. Abra o registro: ele mostra a resposta. É comum com itens disputados e com itens muito abaixo do preço normal. Nenhuma configuração muda isso. Com Packages, também pode significar que a sessão do jogo caiu enquanto o programa esperava o vendedor: o registro diz isso, e o programa entra de novo sozinho. |
| **Em demanda** | Outro comprador já está comprando este item, ou o vendedor não convidou você. Com **Memória (Modo Usuário)**, **O item está em demanda, teleportar mesmo assim!** pede mais uma vez ([Configurações de teleporte](#trade-teleport)). |
| **Outro comprador foi mais rápido** | Você viajou, mas o item foi vendido antes da sua compra. |
| **Item vendido** | O anúncio foi vendido ou removido antes de você poder viajar. |
| **Fora do jogo** | O site de comércio diz que a sua conta não está no jogo. Entre no site de comércio com a conta em que o seu personagem está. As compras param até você clicar em **Retomar**. |
| **Viagem recusada** | O site de comércio recusou a viagem até o vendedor, não a pesquisa. Veja se o grupo da pesquisa tem o [POESESSID de outra conta](Trade-Cookies-PT#group-poesessid) e se o seu personagem está na liga da pesquisa. Depois clique em **Retomar**. <!-- since 422 --> |
| "Consulta inválida" (versão 421 e anteriores) | O site de comércio recusou a viagem até o vendedor com HTTP 400 "Invalid query". O programa fala da pesquisa, mas, quando ela está conectada e encontra itens, o link e a liga dela costumam estar certos. Com **Memória (Modo Usuário)**, veja se o grupo da pesquisa tem o [POESESSID de outra conta](Trade-Cookies-PT#group-poesessid). Depois clique em **Retomar**. |
| **Limite de requisições** | O site de comércio pediu para esperar. Continua sozinho. Quanto mais requisições você envia, mais o site faz você esperar: de segundos a meia hora. Rode menos pesquisas. |
| **Não autorizado** | O site de comércio não aceitou o seu login. [Copie um POESESSID novo](Trade-Cookies-PT#copy), ou entre novamente no navegador. |
| **Bloqueado** | O site de comércio recusou a requisição, muitas vezes porque quer uma verificação do navegador. |
| **Manutenção**, **Site ocupado** | O site de comércio está fora do ar ou sobrecarregado. Tente mais tarde. |
| **Esconderijo não aprendido** | Só nos Pacotes: este tipo de esconderijo ainda não é compatível, então o item foi ignorado. |
| **Skipped: Spend Limit** | O seu [limite de gastos](#spend-limit) seria ultrapassado. |
| **Desconhecido** | A compra foi enviada, mas o resultado não é certo. Olhe no inventário antes de comprar o mesmo item de novo. |

<a name="travels-but-does-not-buy"></a>

### Ele viaja toda vez, mas nunca compra

1. Coloque a moeda no seu **inventário**, não no baú. Este é o motivo mais comum. Deixe o POEFixer [repô-la](#currency-refill).
2. Confira o ouro e o espaço livre no inventário. Negociar também custa ouro.
3. Se este personagem nunca comprou de Ange, compre uma vez um item dela à mão.
4. Com **Memória (Modo Usuário)**, olhe em **Comércio → Configurações**: **Ativar Auto-Clique** e **Segurar CTRL ao Clicar** precisam estar ligados. Coloque o jogo em tela cheia em janela e não toque no mouse enquanto ele compra.
5. Há duas janelas do jogo abertas: o POEFixer trabalha com a que estava na frente quando se conectou. Feche a outra ou escolha a certa com **Seleção manual de processo** em **Configuração → Configurações**.
6. Teste com um item barato e comum, que ninguém tenha pressa de comprar. Se ele for comprado, tudo funciona e você só está perdendo para compradores mais rápidos.

Se o item barato também não for comprado, [envie o log](#logs) daquela compra ao suporte.

<a name="win-more-items"></a>

### Como ganhar mais itens

Muitos compradores e bots querem o mesmo item barato no mesmo segundo. Ninguém pode prometer uma parcela de itens ganhos, e nenhuma configuração ganha todos. Isto ajuda:

- Mantenha a moeda no inventário com [células protegidas e reposição](#currency-refill), para que nenhuma compra falhe por falta dela.
- Procure itens que menos pessoas estão acompanhando. Um item muito popular e muito abaixo do preço é o mais difícil, e muitas vezes é só isca.
- Faça pesquisas bem específicas. Uma pesquisa que encontra tudo mantém o personagem ocupado com itens ruins enquanto um bom passa.
- Com **Memória (Modo Usuário)**, ligue **O item está em demanda, teleportar mesmo assim!** ([o que faz](#trade-teleport)).
- Com **Memória (Modo Usuário)**, o seu PC precisa carregar o esconderijo do vendedor e mover o mouse. Os [Pacotes](#packages) não precisam de nenhuma das duas coisas, mas exigem uma chave com comércio por pacotes.
- Com os Pacotes, escolha o [gateway](#packages-sign-in) mais próximo de você.
- Um [Agente TLS remoto](Trade-Bridge-PT#remote-agent) em um servidor seu pode trazer os anúncios novos mais cedo se a sua própria conexão com o site de comércio for lenta. A compra no esconderijo do vendedor não fica mais rápida com isso.
- Não rode muitas pesquisas ao mesmo tempo: aí o site de comércio faz você esperar.

<a name="trade-stopped"></a>

### Trade interrompido: os motivos

O POEFixer parou todas as compras por segurança. A linha em **Comércio → Links** informa o motivo. Resolva-o e depois clique em **Retomar**. Se o mesmo motivo voltar, ele ainda não foi resolvido.

| A linha diz | O que fazer |
|---|---|
| O baú está cheio, ou nenhuma aba aceitou os itens | Abra espaço, ou adicione outra aba em Abas de baú alvo. Confira os nomes das abas. |
| A moeda de reposição acabou | Coloque essa moeda na aba-fonte. |
| As configurações do Auto-Armazenar não podem ser aplicadas | Informe pelo menos uma aba em Abas de baú alvo, escrita exatamente como está no jogo. Com **Memória (Modo Usuário)**, as abas também precisam estar na parte visível da lista: mova-as mais para cima no baú. |
| A mochila não tem espaço e o Auto-Armazenar está desligado | Libere o inventário, ou ligue o **Auto-Armazenar**. |
| A sessão do site de comércio está em outra conta, ou o jogo não está rodando | Entre no site de comércio com a conta que está jogando e entre no jogo. |
| O site de comércio recusou a viagem até o vendedor | Com **Memória (Modo Usuário)**, limpe o POESESSID do grupo da pesquisa se ele for de [outra conta](Trade-Cookies-PT#group-poesessid). Confira se o seu personagem está na liga da pesquisa. Se a pesquisa continuar em **Pausado** depois de **Retomar**, pare-a e inicie-a de novo. <!-- since 422 --> |
| O site de comércio rejeitou a consulta da pesquisa (versão 421 e anteriores) | Trata-se da viagem até o vendedor. Se a pesquisa está conectada e encontra itens, o link e a liga dela costumam estar certos. Com **Memória (Modo Usuário)**, limpe o POESESSID do grupo da pesquisa se ele for de [outra conta](Trade-Cookies-PT#group-poesessid). Se a pesquisa continuar em **Pausado** depois de **Retomar**, pare-a e inicie-a de novo. |
| Ouro abaixo do mínimo | Consiga ouro e depois entre nos Pacotes novamente. |
| Um item ficou preso no cursor, ou um item em conflito está preso no slot de moeda | Guarde o item no jogo. |
| O relogin automático falhou repetidamente | Inicie o jogo e entre com o seu personagem. |
| Desconexão de emergência do AutoPot | Entre no jogo quando for seguro. |
| O processo do jogo foi trocado | Você escolheu outra janela do jogo. Clique em **Retomar**. |

Para qualquer outro texto, [envie o log](#logs) ao suporte.

<a name="currency-filters"></a>

### Filtros de moeda

O botão de engrenagem de uma pesquisa abre a **Configuração da Busca**. Os **Filtros de Lucro** dela têm uma linha por moeda:

1. Clique em **Adicionar moeda** e escolha a moeda na lista da linha. A lista mostra todas as moedas em que o jogo dá preço aos itens, com o ícone. Uma moeda já usada em outra linha não é oferecida.
2. Defina **Mín** e **Máx**: o menor e o maior preço que você vai pagar nessa moeda. 0 significa sem limite.
3. Marque **Aplicar** para usar a linha. O botão × remove a linha.

Enquanto alguma linha estiver marcada, a pesquisa só compra itens com preço em uma moeda marcada, dentro da faixa daquela linha. Sem nenhuma linha marcada, ela compra por qualquer preço. Uma pesquisa pode ter até 8 linhas de moeda.

O filtro não atrasa a viagem até o vendedor: o preço vem junto com a oferta, que o programa lê de qualquer forma. Mas uma oferta que o filtro recusa também precisa ser lida antes, então defina o limite de preço também na busca do site de trocas.

![Janela Configuração da Busca com Filtros de Lucro](https://i.imgur.com/FVWuORs.png)

<a name="search-settings"></a>

### Opções de uma pesquisa

O botão de engrenagem de uma pesquisa abre a **Configuração da Busca**. Além dos filtros de moeda, ela tem:

- **Auto-Reconectar**: a pesquisa se conecta de novo sozinha quando a conexão dela com o site de trade cai, não importa quanto tempo dure a falha. Com **Integrado (tls-client)** e isto desligado, a pesquisa termina quando a conexão cai.
- **Ativar notificações**: um pop-up para esta pesquisa. Com **Memória (Modo Usuário)**, ele aparece quando a pesquisa encontra um item até o qual viajar; com **Pacotes (Snipe por pacotes)**, só depois que uma compra é confirmada. Os pop-ups também precisam de **Habilitar Notificações de Área de Trabalho** em [Notificações](#notifications).
- **Ativar atraso de sussurro** e **Atraso (ms):** (de 1 a 10000, desligado por padrão): quanto esperar depois dos itens de um vendedor antes de tratar os próximos. A Compra manual também usa isso. Não há espera depois de uma viagem recusada; com **Pacotes (Snipe por pacotes)**, só há depois de um item comprado.

Clique em **Salvar e Fechar**. A engrenagem ao lado de **Configurações do grupo** é outra coisa: ela pertence ao [grupo](#trade-groups). Outro link para uma pesquisa em andamento vale na hora: a pesquisa se reconecta com ele.

<a name="trade-groups"></a>

### Grupos, ordem, exportação e importação

- Crie um grupo com o botão de pasta com sinal de mais acima das pesquisas. Um grupo novo é adicionado no final e mantém o lugar; um grupo sem pesquisas continua existindo até você excluí-lo.
- Arraste uma pesquisa pela alça pontilhada antes do nome: solte-a sobre outra pesquisa para colocá-la ali, ou sobre o cabeçalho de um grupo para movê-la para esse grupo, também quando o grupo está recolhido ou vazio. Para tirar uma pesquisa do grupo, solte-a sobre o cabeçalho **Desagrupado**, no final; se nenhuma pesquisa estiver sem grupo, aparece ali uma faixa para isso enquanto você arrasta. Arraste um grupo pela alça antes do cabeçalho para mudar a ordem dos grupos. A ordem é salva.
- O botão de controles deslizantes de um grupo (**Configurações do grupo**) o renomeia, copia o grupo para a área de transferência com **Exportar grupo**, ou o remove com **Excluir o grupo e suas pesquisas**: clique nesse botão duas vezes; depois do primeiro clique, ele mostra quantas pesquisas serão excluídas. As pesquisas em execução no grupo são paradas antes. Um nome que outro grupo já tem é recusado. Nas opções **Integrado (tls-client)** e **Agente TLS remoto**, as **Configurações do grupo** também guardam o **POESESSID** próprio do grupo; veja [POESESSID de um grupo](Trade-Cookies-PT#group-poesessid). Com **Memória (Modo Usuário)**, ele precisa ser o POESESSID da conta que compra. Com vários agentes TLS remotos, as **Configurações do grupo** também escolhem o **Agente** do grupo; veja [Vários agentes](Trade-Bridge-PT#several-agents). Na opção **Integrado (tls-client)**, **Conectar por**, nas **Configurações do grupo**, escolhe um endereço deste PC para as pesquisas ao vivo e o carregamento de anúncios do grupo (útil com várias conexões de rede ou um segundo IP); as compras sempre usam a conexão habitual. Se esse endereço deixar de existir, as pesquisas do grupo param e mostram **Endereço ausente**, em vez de usar outro endereço.
- O botão de exportar acima das pesquisas (**Exportar todos os grupos e pesquisas**) copia todos os grupos e pesquisas para a área de transferência. O botão de importar (**Importar pesquisas**) abre uma caixa: cole esse texto ali (Ctrl+V ou **Colar da área de transferência**), confira a prévia dos grupos, das pesquisas a adicionar e das entradas ignoradas e depois clique em **Importar**.
- A importação soma ao que você tem: um grupo com o mesmo nome recebe as pesquisas novas, grupos novos vão para o final, e pesquisas que você já tem ou endereços que não são pesquisas de comércio do PoE 2 são ignorados. Pesquisas importadas não são iniciadas. POESESSID, estado de execução e estatísticas nunca fazem parte do texto. O painel do TradeNode importa o mesmo texto, mas apenas os endereços de pathofexile2.com dele (os antigos de www.pathofexile.com também são aceitos). A caixa de importação recebe texto colado: para trazer um arquivo salvo pelo painel do TradeNode, abra-o em um editor de texto e copie o texto.
- Clique com o botão direito no nome de uma pesquisa e escolha um grupo em **Mover para grupo** para movê-la sem arrastar.

<a name="auto-stash"></a>

### Guarde as compras automaticamente

Você não precisa disso para comprar. Com ele desligado, o personagem compra e volta para casa até o inventário ficar cheio.

1. Abra **Comércio → Configurações** e ligue o **Auto-Armazenar**. Ele vem desligado por padrão. Pare as suas pesquisas antes: não dá para mudar isso enquanto elas rodam.
2. Em **Armazenar em**, escolha o seu próprio baú ou o baú da guilda.
3. Em Abas de baú alvo, adicione os nomes das abas na ordem em que você quer que sejam usadas. Informe sempre pelo menos uma: com a lista vazia, os Pacotes param o comércio a menos que **Usar qualquer aba 12x12/24x24 livre** esteja escolhido, e para o baú da guilda é sempre preciso um nome.
4. **Guardar quando inventário >** define quão cheio o inventário pode ficar antes de o personagem ir ao baú (70 % por padrão). Células protegidas não são contadas.
5. Em Slots de inventário protegidos, clique nas células que precisam ser mantidas. Itens em células protegidas nunca são armazenados.
6. Para também repor moeda, veja [Reponha moeda](#currency-refill).
7. Em **Quando as abas alvo estiverem cheias:**, escolha **Parar negociação e notificar** ou **Usar qualquer aba 12x12/24x24 livre**.

Para desligar, desmarque o **Auto-Armazenar**.

O armazenamento e a reposição podem usar baús diferentes, e cada baú tem a própria lista de abas. Algumas células à direita do inventário ficam sempre livres para compras novas e não podem ser protegidas. Até a versão 427, são as quatro colunas mais à direita, então você pode proteger até 40 células. Com muitas células protegidas, um item grande pode não encontrar espaço, e o POEFixer avisa.

![Comércio → Configurações com Auto-Armazenar, células protegidas do inventário e reposição de moeda](https://i.imgur.com/GdIktzq.png)

Funciona nos dois métodos de escaneamento. O que precisa ser verdade para o comércio pela janela do jogo:

- O baú está no seu esconderijo e pode ser alcançado. Para o baú da guilda, coloque-o ali também.
- A lista de abas do baú está visível, e as suas abas alvo não estão dentro de pastas. Elas precisam estar na parte visível da lista. Se nenhuma das abas informadas for encontrada ali, nada é movido e o comércio para com um aviso, a não ser que **Usar qualquer aba 12x12/24x24 livre** esteja escolhido.
- **Tecla de Movimento:** (T por padrão) é a tecla que você usa no jogo para se mover, e o tipo de controle do jogo é Click to Move. No jogo, coloque "Método de Entrada" em "Clique para se mover" (Click to Move): [como fazer](#click-to-move). Precisa ser uma tecla do teclado: se no jogo você se move com um botão do mouse, defina no jogo uma segunda tecla para mover.

Uma aba conta como cheia a partir do **Limite de baú cheio** (90 % por padrão). Com os Pacotes, ele fica na mesma página. Com **Memória (Modo Usuário)**, fica atrás de **Configurações avançadas...**, junto com os tempos para conexões lentas, por exemplo **Atraso ao abrir baú (ms)**. Deixe como estão, a menos que o armazenamento falhe.

Se um armazenamento parar, confira os nomes das abas, o espaço livre e o acesso a esse baú.

<a name="click-to-move"></a>

### Coloque o jogo em "Clique para se mover" (Click to Move)

Sempre que o POEFixer move o seu personagem, o próprio jogo precisa estar em "Clique para se mover" (Click to Move). Isso vale para o caminho até o baú ([Auto-Stash](#auto-stash) e [reposição de moeda](#currency-refill) com **Memória (Modo Usuário)**), até o NPC da [Casa de Câmbio](#currency-exchange) e para o [Follow Bot](#follow-bot). Com "WASD" o personagem fica parado, e o baú ou a casa de câmbio não abre.

1. No jogo, abra "Opções" → "Entrada".
2. Coloque "Método de Entrada" em "Clique para se mover".
3. Feche as opções e inicie a função de novo.

O comércio com **Pacotes (Snipe por pacotes)** não precisa disso: ali nada é clicado na janela do jogo.

<a name="currency-refill"></a>

### Reponha moeda a partir do baú

O POEFixer pode manter moeda no inventário e pegar novas pilhas do baú. Ele nunca pega moeda para uma célula que você não configurou.

1. Em **Comércio → Configurações**, ligue o **Auto-Armazenar**.
2. Em Slots de inventário protegidos, clique em uma célula. Ela fica verde: está protegida.
3. Clique com o botão direito nessa célula e escolha a moeda. Para uma que não está na lista, use **Outra moeda** e digite o nome exato dela em inglês.
4. Com **Pacotes (Snipe por pacotes)**, defina na janela em **Quantidade da pilha de moeda** abaixo de que número a pilha é completada. 0 preenche a célula apenas quando ela está vazia.
5. Em **Repor moeda de**, escolha **Baú próprio** ou **Baú da guilda**.
6. Em Abas-fonte de Moeda, digite o nome da aba que guarda a moeda e clique em **Adicionar**. A aba Currency também funciona. Sem uma aba-fonte, nada é reposto.

Quando ele repõe:

- Com **Memória (Modo Usuário)**: quando todas as células de uma moeda estão vazias. Uma célula que ainda tenha um único orbe é suficiente para ele esperar.
- Com os Pacotes: quando uma célula está vazia ou tem menos que a quantidade que você definiu.

Se ele não repuser, confira:

- O nome da aba está escrito exatamente como no jogo, e ela está na lista do baú certo. O seu baú e o baú da guilda têm listas separadas.
- A aba-fonte realmente tem essa moeda. Se não tiver, aparece **Moeda não encontrada no baú**, ou o comércio para porque a moeda acabou.
- Com **Memória (Modo Usuário)**, a lista de todas as abas está aberta ao lado do baú e a aba-fonte não está dentro de uma pasta.
- Se a fonte for o baú da guilda, o seu cargo na guilda permite tirar itens dessa aba. Com Packages, uma aba que não entrega nada fica de fora por algumas visitas: corrija o cargo ou informe outra aba.

<a name="spend-limit"></a>
<a name="4-spend-limit"></a>

### Limite os gastos

1. Abra **Comércio → Limite de gastos** e clique em **Adicionar limite**.
2. Escolha a **Moeda** e o **Valor do limite**. O valor precisa ser maior que 0.
3. Em **Aplicar a links**, marque as pesquisas. Sem nenhuma marcada, o limite vale para todas.
4. Clique em **Salvar**.

**Progresso** mostra quanto já foi gasto. Quando uma compra passaria do limite, a pesquisa é pausada, e um contador cheio mostra **ATINGIDO**. Para continuar, zere ou aumente o limite e depois pare a pesquisa e inicie-a novamente. Os botões em uma linha editam, zeram ou apagam aquele limite; **Redefinir tudo** coloca todos os contadores em zero. Os contadores também começam em zero depois de reiniciar o POEFixer. Se você mudar a moeda de um limite, o contador dele volta a zero. **Limites por link** mostra para cada pesquisa o limite que a para primeiro, e os outros entre parênteses.

Bom saber:

- Um limite conta uma única moeda. Com um limite para Exalted Orbs, um item por Divine Orbs ainda é comprado. Adicione um limite para cada moeda que você carrega.
- Ele não é um preço máximo para um item. Para isso, use os [filtros de moeda](#currency-filters) da pesquisa.
- Com **Memória (Modo Usuário)** e na Compra manual, o item que passaria do limite não é comprado. Com os Pacotes, um último item pode passar do limite antes de a pesquisa pausar: deixe folga para ele.

[Voltar ao índice](#contents)

<a name="currency-exchange"></a>

### Negocie na Casa de Câmbio

Abra **Comércio → Casa de Câmbio**. O POEFixer coloca ordens de compra e venda na Casa de Câmbio do jogo sozinho, entre as compras ou por conta própria, coleta o que terminou e guarda no baú.

A Casa de Câmbio funciona em Memória e em Pacotes. Em Memória, ele clica na janela real da casa de câmbio, então espera até o personagem estar em um esconderijo, o jogo ser a janela ativa e você não ter tocado no mouse nem no teclado por 10 segundos, e dá lugar a qualquer compra; a página diz o que ele está esperando. Com uma chave sem comércio por pacotes, a página fica bloqueada enquanto Pacotes estiver selecionado. O personagem precisa estar em um esconderijo com um NPC da Casa de Câmbio. No jogo, coloque "Método de Entrada" em "Clique para se mover" (Click to Move): [como fazer](#click-to-move). Na Memória, o jogo também precisa usar mouse e teclado, não a interface de controle.

1. Abra **Regras** e clique em **Adicionar regra**. Escolha **Venda**, **Compra** ou **Revenda**, o item, pelo que você o troca e a quantidade.
2. Defina o preço: um **Preço exato**, ou uma **Porcentagem do mercado**. Uma Revenda primeiro compra e depois vende o que recebeu, com a margem que você definir. O spread é o mínimo que ele pede: se o mercado subiu, ele pede mais.
3. Opcional: **Por dia** limita quanto a regra negocia em um dia; a última ordem do dia só pega o que resta. Em **Quando**, adicione janelas de horário com os seus dias e horas. Uma janela pode ter o próprio preço e, com um preço pelo mercado, também os próprios preços mínimo e máximo. Uma regra que fecha a ordem no fim de uma janela não coloca nada nos últimos 15 minutos dela (menos em uma janela com menos de uma hora).
4. A linha abaixo do editor mostra a ordem que a regra vai colocar, ou o que está errado nela. Clique em **Salvar**.
5. Com **Iniciar junto com o comércio** ligado, a casa de câmbio roda sempre que o comércio roda, desde que haja uma regra ligada. Clique em **Iniciar sem comércio** para rodá-la sozinha.

Pode haver 30 regras, com até 4 janelas de horário cada.

A página **Opções**:

- **Verificar o mercado** lê os preços de mercado para as regras com **Porcentagem do mercado**, a cada 5 minutos por padrão (**Intervalo, minutos**).
- **Reserva de ouro** (100.000 por padrão) e **Limite diário de ouro** seguram ouro. **Espaços mantidos livres** deixa espaços de ordem para você.
- **Gastar moeda de células protegidas**: desligado, uma regra cuja moeda está em uma célula protegida espera enquanto o comércio roda.
- **Relistar quando o mercado mudar** fecha uma ordem e a coloca de novo com o preço novo; cada fechamento perde a taxa em ouro da ordem. **Movimento do mercado, %** e **Relistagens por dia** limitam isso.
- **Coletar ordens concluídas automaticamente** traz as ordens concluídas para o inventário. **Incluir ordens colocadas à mão** coleta também as suas próprias ordens. Um Flip precisa da coleta automática: ele só vende o que foi coletado.
- **Guardar logo após coletar** termina cada coleta com uma ida ao baú; as compras esperam enquanto isso. Abaixo fica a lista de abas do baú.

As ordens nunca levam o ouro abaixo da sua reserva ou do mínimo do comércio mais 50.000. Uma aba do baú cheia gera uma notificação e a aba seguinte assume. Com pouco espaço livre, a casa de câmbio coleta em várias idas e não mexe nas células protegidas.

**Ordens** mostra cada ordem com o quanto foi preenchido e um botão Close ou Collect; **Coletar tudo** coleta todas as concluídas. Fechar uma ordem faz perder a taxa em ouro dela. **Agenda** mostra a semana em um relance, e **Histórico** mostra o que aconteceu, com os totais de hoje e da semana. Para escolher quais eventos da casa de câmbio avisam você, abra **Configuração → Notificações**.

Enquanto a casa de câmbio espera, a página diz o motivo e, muitas vezes, a hora da próxima tentativa. Uma queda curta da conexão, um mercado lento ou um clique perdido não pedem nada de você: ela continua sozinha. Nestes casos você pode fazer algo:

| A página ou a regra diz | O que fazer |
|---|---|
| **Você fechou a ordem dela** | Você fechou a ordem aqui ou no jogo. Ela não é colocada de novo, porque isso custaria a taxa em ouro uma segunda vez. Edite a regra, ou desligue e ligue a regra, e ela continua. |
| **A ordem dela terminou sem ser vista** | A ordem foi fechada ou coletada fora do programa. Venda você mesmo o que ela comprou e depois desligue e ligue a regra: ela recomeça com uma compra. |
| **Compre mais por ordem** | A quantidade é tão pequena que a venda teria de pedir muito mais que o seu spread. Aumente a quantidade. |
| **Os itens dela aguardam coleta** | Colete-os em **Ordens**, ou ligue **Coletar ordens concluídas automaticamente**. |
| **Aguarda sua ordem aberta neste par** | Feche ou colete essa ordem. |
| **O horário dela está acabando** | Nada: a regra continua na próxima janela. |
| **Sem NPC de câmbio no esconderijo** | Coloque esse NPC no seu esconderijo. Depois ela continua sozinha. |
| Não foi possível salvar o arquivo de estado | Libere espaço em disco, confira se a pasta do programa não é somente leitura e se o antivírus não bloqueia o POEFixer. Ela continua sozinha. |
| A casa de câmbio parou por causa de um erro no programa | Clique em **Iniciar** de novo. Se parar outra vez, [envie o log](#logs). |

<a name="trade-settings"></a>

### Todas as configurações de Comércio → Configurações

**Comércio → Configurações** abre com qualquer licença. Algumas configurações ficam bloqueadas enquanto uma pesquisa ou uma compra está rodando: pare antes.

| Grupo | O que faz | Mais |
|---|---|---|
| **Método de Escaneamento** | **Memória (Modo Usuário)** ou **Pacotes (Snipe por pacotes)** | [Comércio](#trade), [Pacotes](#packages) |
| **Auto-Armazenar** | Guarda as compras no baú e repõe moeda | [Auto-Armazenar](#auto-stash) |
| **Fonte de dados do trade** | Como o POEFixer acessa o site de comércio | [Trade Bridge](Trade-Bridge-PT), [Cookies de comércio](Trade-Cookies-PT) |
| **Controles de Automação** | Como ele compra no vendedor | abaixo |
| **Teleporte** | O que acontece quando outra pessoa está comprando o item | [Configurações de teleporte](#trade-teleport) |
| **Recuperação AFK**, **Reconexão automática** | O que acontece depois de uma desconexão | [Volte depois de uma desconexão](#trade-recovery) |

**Controles de Automação** com **Memória (Modo Usuário)**:

- **Ativar Auto-Clique** (ligado por padrão): o POEFixer clica no item por você. Desligado, ele apenas avisa e nunca move o mouse; você viaja e clica você mesmo. Nesse caso, um item só conta como comprado se você der Ctrl+clique nele no jogo.
- **Qtd. de Cliques** (1-10, padrão 5): o máximo de cliques para uma compra. Ele para assim que o item está no seu inventário. Com vários itens de um vendedor, cada um só conta como comprado quando chegou à sua mochila.
- **Tempo Limite de Busca (seg)** (1-60, padrão 11): por quanto tempo procurar o item no esconderijo do vendedor. A tela de carregamento não conta.
- **Segurar CTRL ao Clicar** (ligado por padrão): deixe ligado. Sem isso, nada é comprado.

Nos dois métodos de escaneamento:

- **Ativar Limite de Taxa** (ligado por padrão): o POEFixer faz uma pausa antes de o limite de requisições do site de comércio ser atingido. Desligado, o site pode bloquear o seu endereço por um tempo. Com **Extensão do navegador**, esta opção não reduz o ritmo de nada de antemão; ali, um tempo de espera informado pelo site de comércio interrompe todas as pesquisas e a compra manual até acabar, seja qual for a sua escolha aqui. Como precisar de menos requisições: [Compra manual](#live-search-and-manual-buy), [Live Search](#trade-teleport-limit).
- **Auto-Esconderijo (/hideout)** (ligado por padrão): o personagem volta para o seu esconderijo depois das compras. Desligado, ele ainda volta para casa quando o [Auto-Armazenar](#auto-stash) precisa abrir espaço.

**Compra por pacotes** com **Pacotes (Snipe por pacotes)**:

- **Tempo de compra no vendedor** (3-60 segundos, padrão 10): quanto uma compra pode demorar depois que o personagem entrou no esconderijo do vendedor. Um item que já não está lá encerra a visita na hora.

<a name="trade-teleport"></a>

### Configurações de teleporte

**Forçar teleporte** não existe mais com **Memória (Modo Usuário)**: o site de comércio não aceita mais uma primeira requisição forçada. Ali, use **O item está em demanda, teleportar mesmo assim!** no lugar. **Forçar teleporte** continua existindo com **Pacotes (Snipe por pacotes)**.

Essas configurações ficam em **Comércio → Configurações → Teleporte**. Elas importam quando outro comprador já está comprando o mesmo item. Qual delas você vê depende do método de escaneamento.

**O item está em demanda, teleportar mesmo assim!** (só em Memória (Modo Usuário), desligado por padrão): quando o site de comércio responde que o item está em demanda, o POEFixer envia a requisição mais uma vez, como se você clicasse em "Teleport anyway?" no site. O outro comprador ainda pode ser mais rápido.

**Forçar teleporte** (só em Pacotes (Snipe por pacotes), desligado por padrão):

- Desligado: primeiro é enviada uma requisição de viagem comum. Somente se o jogo responder que outro comprador já está comprando o item, o programa a envia mais uma vez, agora forçada.
- Ligado: a requisição forçada é enviada de uma vez.

Quando você o marca, o programa mostra este aviso e pede que você clique em **Ativar mesmo assim** ou **Cancelar**:

> RISCO DE BANIMENTO MUITO ALTO! Forçar o teleporte pode resultar em banimento permanente da conta, sem possibilidade de recuperação. Use por sua conta e risco. Chegar ao vendedor não garante que o item ainda esteja disponível.

Para desligar, desmarque a caixa. Isso vale na hora. A escolha é mantida depois de reiniciar.

<a name="trade-recovery"></a>

### Volte depois de uma desconexão

A **Recuperação AFK** é mostrada com **Memória (Modo Usuário)**. Ela funciona enquanto o comércio está rodando.

- **Login automático** (ligado por padrão): depois de uma expulsão para o lobby ou de uma tela de carregamento travada, o POEFixer clica em Log In e em Play no jogo e continua negociando. Desligado, o comércio fica pausado até você entrar você mesmo. Para isso, um jogo minimizado volta para a frente.
- **Tempo limite de desconexão por carregamento travado** (10-300 segundos, padrão 120): quanto uma tela de carregamento pode ficar antes de o POEFixer desconectar o jogo e entrar de novo. Um valor baixo demais interrompe carregamentos lentos, mas saudáveis.

Se o jogo fechar, o comércio pausa, e uma Compra manual na fila é cancelada. Se a **Desconexão automática** do AutoPot colocou você no lobby, o POEFixer não entra de novo: o comércio para até você clicar em **Retomar**.

A **Reconexão automática** é mostrada com **Pacotes (Snipe por pacotes)**.

- **Reconectar automaticamente** (ligado por padrão): quando a sessão da conta cai, o POEFixer entra de novo e continua negociando.
- **Tentativas por queda** (1-10, padrão 3), **Espera antes de cada tentativa** (3-120 segundos, padrão 10).
- **Tempo limite por etapa**: quanto uma etapa do login pode demorar. Aumente em uma conexão lenta.
- **Renovar a instância do esconderijo (após o login e a cada hora)**: veja [Mantenha o comércio rodando](#packages-keep-running).

[Voltar ao índice](#contents)

<a name="packages"></a>

## Pacotes: negocie com o jogo fechado

Os Pacotes fazem o login do seu personagem a partir do POEFixer. Você pode fechar o jogo, e ele nem precisa estar instalado naquele computador, mas o POEFixer precisa continuar rodando. Se você usa a Trade Bridge, deixe o navegador aberto também.

Isso precisa de uma chave com comércio por pacotes. Sem ela, o login é substituído por um cadeado com **Desbloquear comércio por pacotes** ([licenças](#free-and-paid)).

<a name="packages-questions"></a>

### Pacotes: uma segunda conta, um servidor, o que os outros veem

- **Posso jogar com outra conta no mesmo computador enquanto isso?** Sim. Inicie o jogo e entre com a outra conta. Só a conta que negocia não pode estar no jogo ao mesmo tempo: entrar com ela ali encerra a sessão de comércio.
- **Duas contas podem negociar com os Pacotes ao mesmo tempo?** Não em uma única cópia do programa. Você precisa de uma segunda cópia na própria pasta e de uma segunda chave com comércio por pacotes.
- **Funciona em um servidor alugado (VPS)?** Sim, em um com Windows. O jogo não precisa estar instalado lá. Ligue **Não procurar o jogo** em **Configuração → Configurações**.
- **O meu computador pode ficar desligado?** Não, o POEFixer precisa rodar. Negociar com o computador desligado é o [TradeNode](TradeNode-PT), uma assinatura separada.
- **Posso entrar pela Steam?** Não. Os Pacotes precisam do e-mail e da senha da conta do jogo.
- **A sessão terminou e a mensagem diz que a assinatura de terreno da área "has never been learned". E agora?** O personagem está em um lugar em que o programa não consegue entrar. Inicie o jogo normalmente, leve o personagem ao próprio esconderijo dele, saia do jogo e entre novamente em **Pacotes (Snipe por pacotes)**.
- **Onde está o meu personagem?** Ele está online e espera no esconderijo dele. Ele viaja até os vendedores e volta. Não há janela do jogo para assistir; os **Registros de comércio** mostram o que ele faz.
- **É seguro?** Nenhuma forma de comércio automático está a salvo de banimento, esta inclusive. Não use uma conta que você não pode se dar ao luxo de perder.

<a name="packages-sign-in"></a>

### Entre nos Pacotes

1. Pare as pesquisas ativas e abra **Comércio → Configurações**.
2. Selecione **Pacotes (Snipe por pacotes)** como método de escaneamento.
3. Digite o **E-mail da conta** e a **Senha**. Use a conta do jogo que corresponde ao seu login no site de comércio. Deixe **Personagem** vazio para escolher em uma lista depois.
4. Marque **Lembrar neste computador** se o POEFixer deve guardar os dados. Eles são armazenados criptografados neste PC; sem a marcação, nada é armazenado.
5. Clique em **Entrar**. Se for pedido, digite em **Código** o código enviado por e-mail e clique em **Enviar**. O código tem 10 caracteres, 0-9 e a-f. Se um for recusado, chega outro por e-mail: digite o mais novo.
6. Escolha o seu personagem com **Jogar**, se a lista de personagens aparecer.
7. Espere aparecer **personagem online - pronto para negociar** e então inicie uma pesquisa em **Comércio → Links**.

A sua conexão com o site de comércio continua sendo necessária. Entrar nos Pacotes não substitui a [Trade Bridge](Trade-Bridge-PT) nem os [cookies de comércio](Trade-Cookies-PT).

Só uma sessão de jogo pode usar a conta por vez. Antes de jogar com essa conta no cliente normal do jogo, pare o comércio e clique em **Desconectar**.

Se o login for recusado, a linha mostra "sign-in refused" com um número e o motivo. O e-mail ou a senha não foi aceito: digite os dois de novo. O jogo foi atualizado: a sua conta está bem, atualize o POEFixer ou tente mais tarde.

O botão **Configurações** ao lado de **Desconectar** abre a lista de gateways, os servidores do jogo que o login pode usar. Quanto mais perto de você o gateway, melhor. **Aprender do log do cliente** adiciona os gateways que o seu jogo já usou; o caminho do jogo precisa estar definido antes em **Usuário limitado**. Se a conta estiver conectada quando você escolher outro gateway, o POEFixer pergunta antes e depois desconecta e entra de novo pelo novo. A sua escolha é mantida depois de um reinício.

<a name="packages-keep-running"></a>

### Mantenha o comércio rodando

- **Reconectar automaticamente**, em **Reconexão automática**, entra de novo depois de uma conexão perdida ([detalhes](#trade-recovery)). Um pedido de código por e-mail ou de personagem ainda precisa da sua atenção.
- **Renovar a instância do esconderijo (após o login e a cada hora)** (em **Reconexão automática**, ligado por padrão): depois de cada login, o personagem passa uma vez para uma instância nova do próprio esconderijo antes de qualquer compra, para que as compras partam de um servidor do jogo perto do gateway de login. Depois, uma vez por hora, enquanto o personagem espera no próprio esconderijo, ele passa de novo para uma cópia nova do esconderijo, até que a cópia esteja em um servidor de jogo diferente (no máximo 10 tentativas). A renovação de hora em hora espera um momento calmo e nunca manda o personagem para casa por causa disso. As pesquisas ao vivo pausam e as compras esperam alguns segundos enquanto isso. Um personagem que entra fora do esconderijo fica onde está.
- **Ouro mínimo** (50.000 por padrão) para e desconecta o comércio por pacotes quando o ouro do personagem está abaixo dele. O campo é mostrado em **Comércio → Configurações** enquanto o **Auto-Armazenar** está ligado. Reponha o ouro do personagem antes de entrar de novo.
- Uma linha sobre esperar o saldo de ouro significa que o POEFixer está esperando o saldo atual. Deixe terminar; não significa que o ouro é zero.
- O [Auto-Armazenar](#auto-stash) e a reposição de moeda funcionam sem a janela do jogo. Com **Auto-Esconderijo (/hideout)** ligado, o personagem vai para casa depois de uma compra e a ida ao baú vem em seguida; com ele desligado, só vai para casa quando o inventário precisa ser esvaziado.
- Com o **Auto-Armazenar** desligado, o comércio por pacotes para quando o inventário não tem espaço para o item que está sendo comprado. Esse item não é comprado e nenhuma moeda é gasta nele. O POEFixer mostra a notificação na área de trabalho **Sem espaço para o item: trade interrompido**; se o evento **Comércio interrompido** estiver ligado, o Discord ou o Telegram também avisam você. Libere espaço no inventário do jogo (ou ligue o **Auto-Armazenar**) e depois clique em **Retomar** em **Comércio → Links**.
- Se o esconderijo de um vendedor ainda não é compatível, aquela compra é ignorada e o log diz **Esconderijo não aprendido**. Os outros anúncios não são afetados.

Estar online mostra que o personagem está conectado. O registro de compras mostra se um item foi realmente comprado.

<a name="tradenode"></a>
<a name="tradenode-features"></a>
<a name="tradenode-regional"></a>
<a name="tradenode-easy"></a>
<a name="tradenode-subscriptions"></a>
<a name="tradenode-accounts"></a>
<a name="tradenode-schedule"></a>
<a name="tradenode-ips"></a>

## TradeNode: negocie com o computador desligado

O TradeNode é um serviço hospedado para Path of Exile 2 e Path of Exile 1. Ele continua comprando enquanto o seu computador está desligado, e você o controla em um painel web. O POEFixer não precisa estar rodando.

Tudo sobre ele está na própria página, [TradeNode](TradeNode-PT):

- [O que ele faz](TradeNode-PT#tradenode-features), [primeira configuração](TradeNode-PT#tradenode-first-setup) e [assinaturas](TradeNode-PT#tradenode-subscriptions)
- [Contas do jogo](TradeNode-PT#tradenode-accounts), [agenda](TradeNode-PT#tradenode-schedule), [helpers perto dos vendedores](TradeNode-PT#tradenode-regional) e [IPs adicionais](TradeNode-PT#tradenode-ips)
- [Notificações](TradeNode-PT#tradenode-notifications) e [ajuda](TradeNode-PT#tradenode-help)

Você pode mover pesquisas de **Comércio → Links** para o painel e de volta com a [exportação e importação](#trade-groups).

[Voltar ao índice](#contents)

<a name="maps"></a>

## Mapas e sobreposições

Esses recursos precisam do PoE 2 rodando neste PC com o seu personagem no jogo. Ligue apenas as informações que você quer ver.

<a name="radar"></a>
<a name="7-radar-poe-2"></a>

### Radar: encontre coisas no mapa

A aba **Radar** precisa de uma chave paga. Isso vale para todas as páginas dela: o guia da campanha, as mecânicas de liga, os fogos-fátuos do Wildwood, os ícones de buff, o planejador de Expedição e os pesos de Runeshape. Funciona com mouse e teclado e com um controle.

1. Abra o **Radar** e ligue **Ativar Sobreposição de Radar**. Desmarque para ocultar o radar.
2. Entre em uma área. Em cidades e esconderijos o radar fica oculto, a menos que você mude isso nas [Configurações Gerais](#radar-general).
3. Escolha os ícones de monstros, baús e saídas em [Gerenciamento de Ícones](#radar-icons).
4. Use [Objetos](#radar-objects) para adicionar um alvo e uma rota até ele.

![Sobreposição do mapa no jogo com rotas, a área caminhável e objetos](https://i.imgur.com/fts7rV9.jpeg)

As outras páginas são **Campanha** ([guia pelos atos](#campaign-guide)), **Grand Expedition** ([planejador](#expedition)) e **RuneShape** ([pesos e rotas](#runeshapes)).

<a name="radar-limits"></a>

### O que o radar não consegue mostrar de longe

**Abismos, caixas-fortes e essências: não.** Não há ícone, seta nem caminho até eles antes de você chegar perto. O servidor do jogo só os envia nessa hora, então nenhuma configuração e nenhuma chave paga os mostra antes.

**Supplies (Suprimentos), Breach (Fenda), Monolith (Monólito) e Waygate (Passagem): sim.** O lugar deles é conhecido assim que você entra em um mapa do endgame, e o radar desenha um caminho até cada um. **Monolith** aqui é o círculo de pedras desta liga, não o cristal que guarda uma essência. Veja [Ícones e mecânicas de liga](#radar-icons).

O radar só consegue mostrar o que o jogo já enviou para o seu PC. O mesmo vale para qualquer outra coisa que só aparece quando você chega perto.

Pontos conhecidos de um mapa e salas podem ser mostrados de imediato: adicione-os com **Adic. POI do Mapa** ou **Adicionar Sala do Mapa** em [Objetos](#radar-objects). Se você não encontrar uma coisa em uma lista, procure na outra.

<a name="radar-general"></a>

### Configurações gerais do radar

Abra **Radar → Configurações Gerais**.

| Configuração | O que faz | Padrão |
|---|---|---|
| **Sobreposição de Terreno (Maphack)** | Desenha o chão caminhável da área no mapa do jogo, também onde você ainda não esteve. Escolha a cor e a espessura da borda ao lado da caixa | ligado |
| **Raio de desenho de mapas enormes** | Em áreas muito grandes, como os andares das provas de Sekhema, desenha apenas até essa distância ao seu redor. 0 desenha o mapa inteiro e pode custar FPS | 2100 |
| **Ocultar em Cidades/Esconderijos** | Sem radar em cidades e esconderijos | ligado |
| **Ocultar na Pausa** | Sem radar enquanto o menu do jogo está aberto | ligado |
| **Ocultar Entidades Distantes** | Oculta objetos a mais de cerca de uma tela e meia | desligado |
| **Desenhar Nomes de Jogadores** | Escreve os nomes dos outros jogadores | desligado |
| **Zoom no Jogo** | Afasta a câmera além do que o jogo permite. Marque a caixa e depois defina o fator de 1.0 (o limite do jogo) a 10.0 | desligado |

Para desligar uma delas, desmarque a caixa. A **Sobreposição de Terreno (Maphack)** mostra mais do mapa do que o jogo mostra, e o **Zoom no Jogo** muda um valor dentro do jogo em execução. O programa não mostra um aviso separado para elas. Isso não é uma promessa de que sejam seguras para a sua conta: use por sua conta e risco.

Se um aviso disser que o Zoom no Jogo está pausado, o POEFixer não conseguiu verificar os dados da versão atual do jogo. Ele volta sozinho depois que os dados forem atualizados.

<a name="radar-objects"></a>

### Objetos, pontos de interesse e rotas

Abra **Radar → Objetos**.

- **Habilitar PathFinder** (ligado por padrão) desenha rotas até os seus alvos. **Multicolorido** dá a cada rota uma cor própria.
- **Pontos de Interesse (POI)** mostra rótulos de lugares importantes. **Fundo do Texto** os torna mais fáceis de ler.

Para adicionar um alvo:

1. Entre na área. Para um objeto ou um ponto de interesse, abra também o mapa do jogo.
2. Clique em **Adic. POI do Mapa**, **Adic. Entidade do Mapa** ou **Adicionar Sala do Mapa** e escolha o alvo no mapa. Um alvo de sala leva a uma sala em vez de um único objeto.
3. Na janela, defina o nome, a cor, **Desenhar Caminho** e **Mostrar como ícone**. **Sempre mostrar caminho** mantém a rota depois que você chegou ao alvo. **Quantidade:** é quantos você espera; 0 mostra todos. Sem isso, a rota termina ali, também quando você volta ao mesmo mapa.
4. Clique em **Salvar**. Um alvo precisa de um caminho e de um id de área, ou de `*` para todas as áreas; a janela diz em vermelho o que falta.

**Caminhos demais, ou você quer só alguns, por exemplo apenas chefes e expedições:**

- Desmarque a caixa de um alvo que você não precisa. O programa vem com muitos alvos, como chefes e saídas.
- Para manter o marcador e perder só o caminho, clique no botão de editar do alvo e desmarque **Desenhar Caminho**.
- Supplies, Ritual, Breach, Monolith e Waygate não estão nesta lista: clique na engrenagem deles em [Gerenciamento de Ícones → Mecânicas de liga](#radar-icons).
- Para não ter caminho nenhum, desmarque **Habilitar PathFinder**.

Os seus alvos são listados em **Endgame**, **Atos (Nível < 65)** e **Alvos de Sala (Endgame)** ou **Alvos de Sala (Nível < 65)**. Cada linha tem uma caixa para desligá-lo, um botão para editá-lo e um para removê-lo. Alvos em **Ignorar** nunca são desenhados.

Você pode colocar os três botões de adicionar em teclas em **Atalhos → Atalhos do Sistema**. Essas teclas funcionam enquanto o jogo ou o POEFixer está na frente e você não está digitando em um campo.

![Radar → Objetos com configurações de caminho, pontos de interesse e filtro de objetos](https://i.imgur.com/StyMbBp.png)

<a name="radar-icons"></a>

### Ícones, mecânicas de liga e monstros escondidos

Abra **Radar → Gerenciamento de Ícones**. Clique em um ícone para escolher outra imagem. O número ao lado é o tamanho dele no radar; 0 o oculta. **Tamanho para todos os ícones** com **Aplicar** dá a todos os ícones o mesmo tamanho, também aos que agora estão em 0.

**Mecânicas de liga.** Sim, o radar mostra o caminho até o baú de Supplies (Suprimentos) e até Ritual, Breach (Fenda), Monolith (Monólito) e Waygate (Passagem). Ícone e caminho vêm ligados por padrão. Eles aparecem em mapas do endgame (nível de área 65 ou mais), não na campanha. Para mudar um deles:

1. Abra **Gerenciamento de Ícones → Mecânicas de liga** e clique na engrenagem da linha dele.
2. **Mostrar no radar** liga ou desliga o ícone e o caminho.
3. **Desenhar um caminho** liga ou desliga apenas o caminho. A cor dele fica ao lado.
4. **Manter o caminho até concluir**: desligado, o caminho termina quando você chega perto.

Se o bloco **Mecânicas de liga** não estiver ali, o seu programa é antigo: atualize-o. Um baú de Suprimentos aberto e uma Fenda fechada saem do mapa. Um Ritual, um Monólito ou uma Passagem concluídos mantêm um ícone inativo e perdem o caminho.

Alguns monstros se escondem no subsolo até você chegar perto. O radar mostra os ícones deles também. Para ver um tipo de monstro só depois que ele sai, abra a engrenagem desse tipo em **Gerenciamento de Ícones → Ícones base** e desmarque **Mostrar monstros escondidos no subsolo**. O tamanho do ícone do tipo continua valendo: 0 o oculta.

**Wildwood.** Os fogos-fátuos fazem parte do radar, então precisam de uma chave paga. Em **Fogos-fátuos de Azmeri**, escolha os marcadores de fogo-fátuo de que você precisa. As opções do Wildwood podem mostrar a luz restante, os fogos-fátuos de combustível, as bombas de luz e rotas até os auxiliares. **Mostrar acúmulos de fogos-fátuos**, **Rota até fogos-fátuos de combustível e bombas de luz** e **Mostrar medidor de combustível no Wildwood** ligam ou desligam cada parte. Para mover o mostrador de luz, abra o menu do POEFixer e arraste-o. O botão de engrenagem dele também pode travá-lo ou tirá-lo do jogo ([Organize as janelas de informação](#info-windows)).

<a name="buff-icons"></a>

### Ícones de buff sobre você e os monstros

O POEFixer pode mostrar os buffs e debuffs ativos de personagens e monstros como uma fileira de ícones: no radar acima do ícone, no jogo acima da barra de vida. Um ícone também pode mostrar o número de acúmulos, por exemplo de um debuff que você colocou em um chefe. Faz parte da aba **Radar**, então precisa de uma chave paga, e vem desligado por padrão. Para os seus próprios buffs, há também o plugin gratuito Buff Overlay.

1. Abra **Radar → Gerenciamento de Ícones** e ligue **Habilitar ícones de buff**.
2. Em **Ícones base**, clique na engrenagem ao lado de um tipo, por exemplo monstros raros.
3. Marque **Mostrar** na coluna Radar, na coluna Jogo ou nas duas. Um tipo sem marcação não mostra nada.
4. Escolha o estilo do **Temporizador**, marque **Valor** para ver o que o buff concede e defina o **Tamanho do ícone**.
5. Abaixo, marque os buffs a mostrar em **Buffs** e **Debuffs**. **Ativar tudo** e **Desativar tudo** funcionam nos buffs que a busca encontrou. **Ocultos** reúne buffs que o próprio jogo nunca mostra.

**Mostrar nomes dos buffs** escreve o nome acima de cada ícone. Ligue para descobrir qual desmarcar. **Máx. de ícones no radar** e **Máx. de ícones no jogo** (1-16) limitam a fileira; o resto vira +N. **Raio de leitura de buffs** (20-400) é até que distância de você os buffs são lidos; os seus próprios são sempre lidos.

Para parar, desligue **Habilitar ícones de buff**. As suas escolhas são mantidas.

<a name="campaign-guide"></a>

### Guia da campanha: o que fazer nos atos

O guia da campanha mostra no mapa as saídas, os chefes de área e os objetivos de missão dos atos, com um caminho até o próximo passo. Faz parte da aba **Radar** e precisa de uma chave paga. Você não precisa de um plugin para isso. Ele só mostra o caminho: não joga a campanha por você.

Ele desenha para onde a história vai em seguida, o que dá uma recompensa permanente e para onde cada saída leva. Ele lê do jogo o progresso de missões do seu personagem, então os passos concluídos desaparecem.

1. Ligue **Ativar Sobreposição de Radar**.
2. Abra **Radar → Campanha**. **Mostrar o guia da campanha** vem ligado por padrão.
3. Em **Atos**, ligue os atos que você quer. Os atos 5 e 6 vêm ligados por padrão. Os atos 1-4 vêm desligados, porque os alvos de atos mais antigos em **Radar → Objetos** os cobrem.
4. Em **O que o radar mostra**, escolha os tipos de objetivos.

| Configuração | O que faz |
|---|---|
| **Usar o progresso das missões** | Ligado: os passos concluídos são ocultados e o próximo passo tem um número. Desligado: tudo na área é mostrado |
| **História principal (sempre exibida)** | O próximo passo da história e a saída dele. Clique na cor para mudá-la |
| **Recompensas permanentes** | Pontos passivos e de conjunto de armas, Spirit, resistências, vida, espaços de charm |
| **Útil** | Chefes de área, desbloqueios de criação de itens e de vendedores |
| **Opcional** | Objetos secundários e baús sem uma recompensa duradoura (desligado por padrão) |
| **Nomes dos objetivos no mapa** | Escreve o nome curto do objetivo e a recompensa dele |
| **Destinos nas transições de área** | Escreve para onde leva uma saída visível |
| **Nomes das outras saídas** | Também nomeia saídas de que você não precisa agora; nenhuma rota é desenhada até elas |
| **Janela de informação com as próximas etapas** | Uma janelinha com o próximo passo de missão, também nas cidades. Mova-a enquanto o menu está aberto |

**Esta área** lista os objetivos da área em que você está. *Not located yet* significa que o lugar aparece quando você chegar mais perto.

**Ajudante de atos antigo (meus alvos)** liga ou desliga os seus próprios alvos de atos de **Radar → Objetos** em todas as áreas. Onde o guia da campanha é mostrado, ele os substitui; marque **também nas áreas onde o guia da campanha é mostrado** para ver os dois.

Para parar o guia, desligue **Mostrar o guia da campanha**. Se a página disser que o progresso das missões não está disponível para esta versão do jogo, as rotas continuam sendo desenhadas e nada é ocultado.

<a name="runeshapes"></a>

### Runeshapes: pesos, rotas e preços

O radar mostra os Runeshapes com as runas, a melhor recompensa e o preço dela. Abra **Radar → RuneShape** para avaliá-los pelas runas de que você gosta:

- **Mostrar pesos no mapa** escreve o peso da melhor combinação de runas ao lado de cada Runeshape: verde é bom, vermelho é ruim.
- **Caminho até o melhor Runeshape** desenha uma rota até o de maior peso. Quando você chega, a rota segue para o próximo melhor.
- **Peso mínimo**: sem rota quando o melhor está abaixo desse valor. -100 significa sempre.
- **Mostrar runas brilhantes** marca um monólito que tem, ou pode ter, uma runa da sua lista em um soquete brilhante. Adicione uma runa com **+ Adicionar runa...**.

As quatro opções começam desligadas ou em "sempre". Defina o peso de cada runa na lista da mesma página.

Para a aparência da etiqueta no mapa, clique na engrenagem de Runeshape em **Radar → Gerenciamento de Ícones**. Ali você escolhe o que a etiqueta mostra (**Runas (soquetes)**, **Recompensa**, **Cor**, **Preço**), a **Moeda do preço** e a tecla de **Mostrar/Ocultar Runeshape**. Em **Preços Personalizados**, você pode dar um preço a uma recompensa que não tem; um preço encontrado automaticamente sempre vem primeiro. Uma recompensa nunca pega o preço de outro nível nem de um item com nome parecido.

<a name="expedition"></a>

### Expedição: planeje os explosivos e compare as recompensas

O ajudante de Expedição não é um plugin. Ele está no programa: **Radar → Grand Expedition**, e precisa de uma chave paga como o resto do radar. As configurações padrão funcionam; mude os pesos depois se a sua build sofrer com uma certa runa.

Abra **Radar → Grand Expedition**. **Ativar planejador de Expedição** liga ou desliga o planejador (ligado por padrão). **Mostrar sobreposição de runas** é uma janela com as runas que os monstros vão receber na rota planejada. Ela também mostra os Remnants que uma explosão de óleo ou de barril pega.

- **Configurações do planejador** permite escolher prioridades e coisas a evitar. Leia a rota sugerida antes de colocar os explosivos. **Auto (do jogo)** lê do mapa o raio e a distância da explosão; deixe ligado.
- **Recompensas** lista as recompensas descobertas e o valor estimado delas. Escolha o encontro atual ou todas as recompensas descobertas.
- **Explorador de recompensas** liga ou desliga a lista de recompensas. **Janela flutuante** mostra a lista ao lado do jogo, e não apenas dentro do menu.

![Planejador de Expedição no jogo com explosivos numerados e a sobreposição de runas](https://i.imgur.com/lpN8hA7.jpeg)

O total de recompensas usa uma recompensa escolhida ou a melhor disponível por monólito, não todas as escolhas possíveis somadas. Um preço desconhecido não é uma recompensa de valor zero. Entradas vistas antes podem continuar listadas quando você se afasta.

Em mapas normais, **Raio dos alvos em mapas normais** controla até que distância o planejador procura alvos. Aumente se os seus próprios alvos estiverem faltando; diminua se a rota incluir uma expedição vizinha. Isso não muda as Grand Expeditions.

**Priorizar recompensas caras** faz de um Remnant cuja recompensa vale pelo menos **Cara a partir de** uma parada fixa da rota. **Maior grupo por último** move o maior grupo de monstros para o fim da rota. Em **Pesos: baús/caixas-fortes/outros** e **Pesos de relíquias**, 0 ignora um alvo e 100 sempre vai até ele; uma relíquia com um modificador ruim pode ser colocada abaixo de 0 para ser evitada. As propriedades das relíquias aparecem no idioma do jogo.

**Pesos das runas** definem quanto cada runa vale no Remnant que a adiciona. **Pesos de transferência** definem quanto uma runa brilhante vale em cada Remnant posterior ao qual a corrente a leva. Dê a uma runa um peso de transferência alto e o planejador coloca o Remnant dela cedo na corrente, para que a runa fortaleça todos os Remnants depois dele. Uma runa sem peso de transferência próprio segue o peso dela, e o controle deslizante fica esmaecido; clique com o botão direito em um controle para fazê-lo seguir de novo.

Uma moldura dourada na lista de combinações de runas do jogo marca a combinação com que a rota planejada conta para esse Remnant: uma única linha, enquanto o Remnant estiver na rota ou dentro do círculo de um explosivo já colocado. Ela é escolhida por **Pesos das runas** e **Pesos de transferência**. Com **Priorizar recompensas caras** (ligado desde o início), uma combinação cuja recompensa vale pelo menos **Cara a partir de** vem primeiro; abaixo disso a moldura não segue o preço. Você pode escolher outra linha, e o planejador calcula então com ela. Desligar **Ativar planejador de Expedição** remove a moldura junto com a rota. Os números verdes e vermelhos ao lado das linhas são outra coisa: o plugin [Ninja Pricer](#ninja-pricer) escreve ali o peso total das runas, com os pesos separados de **Radar → RuneShape**.

![Radar → Grand Expedition → Planner settings](https://i.imgur.com/QV1C1lX.png)

**Aguardando a quantidade de cargas da expedição** significa que o planejador está esperando informações do jogo. Espere o encontro estar pronto antes de usar a rota.

Um explosivo colocado no ponto marcado não inicia um novo cálculo: a rota passa para o próximo ponto. A rota é calculada de novo quando você coloca um explosivo longe dela ou desfaz uma colocação (ela fica oculta até a nova rota estar pronta) e quando novos alvos aparecem enquanto você anda. Nesse caso, a janela de runas mostra **plano desatualizado**, depois **calculando rota...**, e a rota antiga fica na tela até a nova substituí-la.

<a name="atlas"></a>
<a name="11-atlas"></a>

### Atlas: escolha o seu próximo mapa

A sobreposição do Atlas funciona na versão gratuita. Você não precisa de nenhuma configuração especial: ligue-a e use as configurações padrão. O que procurar depende do que você farma.

Abra **Atlas** e ligue **Overlay do Atlas**, depois abra o Atlas do mundo no dispositivo de mapas e feche o inventário: a sobreposição se esconde enquanto o inventário está aberto. Não há tecla de atalho que ligue e desligue a sobreposição.

**Mostre só os mapas que você quer.** Digite-os na busca da página **Busca**. Enquanto há algo na busca, só os mapas que ela encontra têm um cartão; todos os outros perdem o nome. Limpe o campo e desligue as buscas salvas para ver todos os mapas de novo. (Com a **Visão da névoa de guerra** ligada, os mapas na névoa mantêm os cartões.) Para dar a alguns mapas um nome ou uma cor sua, use um [grupo de mapas](#atlas-display); um mapa em si não pode ser renomeado. A sobreposição também funciona dentro de um mapa enquanto o Grand Mirror of Delirium escolhe um mapa.

![Sobreposição do Atlas no Atlas do mundo](https://i.imgur.com/6yS0rVn.jpeg)

Em **Busca**, digite o nome de um mapa, um conteúdo como Breach ou um modificador; separe vários com vírgulas. Cada resultado ganha uma linha a partir do centro da tela, e os resultados fora da tela são presos à borda dela.

- Escolha **Rota pelos mapas** para ver o caminho pelo atlas revelado. O número ao lado do alvo mostra quantos mapas você precisa concluir antes que ele fique disponível. Enquanto uma rota ainda não é conhecida, ou se não dá para chegar a um mapa, o resultado tem o seu cartão, mas não uma linha. Um resultado distante só fica preso à borda enquanto uma parte da rota dele está na tela.
- **Limite de distância** ignora resultados em regiões distantes.
- Coloque um termo entre aspas para encontrar apenas aquele nome exato, incluindo maiúsculas e minúsculas: `"Headhunter"` encontra a recompensa Headhunter do Refúgio do Jogador, mas não o modificador Headhunters. Sem aspas, qualquer parte de um nome corresponde, com maiúsculas ou minúsculas.
- **Buscar também nas propriedades do mapa** encontra conteúdo e modificadores, por exemplo a consulta em inglês `All Verisium Remnants` ou `Area contains +3 Verisium Remnants`. Também encontra um Refúgio do Jogador pela recompensa, por exemplo `Divine Orb`, no idioma do jogo ou em inglês; a recompensa aparece como um rótulo acima do cartão daquele esconderijo, e a dica dele informa a recompensa em inglês quando o jogo a escreve em outro idioma. Também encontra um Entreposto de Recrutamento pelas tropas que ele oferece, por exemplo `Spined Necromancer`, no idioma do jogo ou em inglês. As tropas aparecem como um rótulo acima do cartão do entreposto; enquanto estão prontas para recrutar, o rótulo começa com o número delas, por exemplo `27x Subdued Behemoth`, e tropas Veteran ou Elite mostram a patente depois do nome. Até que se possa entrar em um entreposto, o jogo não diz quantas tropas ele tem, e o rótulo não mostra número. Um entreposto em que o jogo mostra 0 tropas não é encontrado por elas, e o rótulo dele começa com `0x`: as tropas foram todas recrutadas, ou uma torre com uma tablet única abriu os mapas ao redor.
- As caixas abaixo escolhem o que é pesquisado: **Recompensas do Refúgio do Jogador**, **Tropas dos entrepostos**, **Conteúdo e modificadores**, **Rumores das ilhas** e **Biomas**. Desligue **Nomes de mapas** para encontrar mapas apenas pelas propriedades. Enquanto **Tropas dos entrepostos** está ligada, uma palavra do nome de uma tropa, por exemplo `Karui`, encontra os entrepostos que oferecem essas tropas, mas nenhum mapa de batalha de exércitos e nenhum mapa pelo bioma. Digite mais do nome para encontrá-los, por exemplo `Karui castle`.
- Guarde as buscas frequentes em **Buscas salvas** e ligue ou desligue cada uma. Cada uma desenha na própria cor e pode ter **Configurações de exibição próprias**. A ordem é a prioridade: um mapa que várias buscas encontram recebe a cor e as configurações de linha da que está mais acima, e a caixa de busca sempre vem primeiro. Arraste uma busca pela alça à esquerda da linha para movê-la.

Se uma configuração oculta mapas que a sua busca encontra, uma linha abaixo do campo de busca avisa, por exemplo *12 mapas encontrados, 8 deles estão ocultos por “Ocultar mapas concluídos”*. Clique em **Mostrar** para desligar o que a linha cita: uma configuração ou as duas. A linha só aparece enquanto o Atlas está aberto. <!-- since 423 -->

![Aba Busca da sobreposição do Atlas](https://i.imgur.com/mArESoU.png)

<a name="atlas-hideouts"></a>

### Encontre Refúgios do Jogador e o que a busca não acha

**Refúgios do Jogador na névoa de guerra: não.** Eles não podem mais ser mostrados nem pesquisados, e as recompensas deles também não. O jogo (GGG) fechou isso, de vez. Não é um bug do POEFixer e nenhuma configuração traz isso de volta. Você precisa primeiro revelar o Atlas naquele lugar.

**Refúgios do Jogador na parte aberta do Atlas: sim.** Abra **Atlas → Busca** e digite:

- `"Player Hideout"`, entre aspas, para encontrar todos eles, no idioma do seu jogo se não for inglês. A palavra `hideout` sozinha encontra também os mapas que você pode tomar como seu próprio esconderijo e os que têm o Player Hideout Modifier, e esses mapas atrapalham;
- ou a recompensa entre aspas, por exemplo `"Headhunter"`. Separe várias com vírgulas: `"Mageblood", "Headhunter", "Mirror of Kalandra"`. Entre aspas, a busca encontra só essa recompensa. Sem aspas, `Headhunter` encontra também todos os mapas com o modificador Headhunters, e esses mapas atrapalham. **Buscar também nas propriedades do mapa** e **Recompensas do Refúgio do Jogador** precisam estar marcadas; elas vêm assim desde o início. A recompensa fica acima do cartão do esconderijo.

Se um mapa que você espera não for encontrado:

- O jogo carrega o Atlas em partes, apenas em volta do lugar que você olha. Role uma vez rapidamente por todo o Atlas: a busca encontra os mapas que o jogo carregou. Longe dali, pode levar um momento até os nomes aparecerem.
- Você vê uma parede de névoa, ou só uma pequena parte do Atlas, também com a névoa removida: o próprio jogo mostra os mapas apenas até uma certa distância dos seus mapas abertos. O POEFixer não pode mudar isso. Jogue mapas naquela direção.
- Digite a recompensa em inglês ou no idioma do seu jogo. Entre aspas ela precisa estar escrita exatamente como no jogo, com as mesmas letras maiúsculas: `"headhunter"` não encontra nada. A quantidade não importa: `"Divine Orb"` também encontra 10x Divine Orb.

**Configurações que podem ocultar um Player Hideout**, ou outro mapa, na parte aberta do Atlas:

- **Ocultar mapas em que você ainda não pode entrar** (Exibição, desligada no início): oculta todo mapa sem um mapa concluído ao lado, também quando a busca o encontra. Um Player Hideout a que você ainda não chegou é um desses mapas. Desligue-a.
- **Ocultar mapas concluídos** (Exibição, ligada no início): oculta os mapas que você já concluiu, também da busca. Desligue-a.
- Veja a linha abaixo do campo de busca: ela diz quantos dos mapas encontrados essas duas configurações ocultam. **Mostrar** desliga a que a linha cita, ou as duas. Um mapa concluído em que você ainda pode entrar não é ocultado de uma busca. <!-- since 423 -->
- **Limite de distância** (Busca): abaixo do valor máximo deixa de fora os mapas distantes.
- **Nomes de mapas** (Busca): sem essa marca, `"Player Hideout"` não encontra nada. Sem **Buscar também nas propriedades do mapa** ou **Recompensas do Refúgio do Jogador**, a recompensa não encontra nada.
- Uma busca salva que está ligada: enquanto houver alguma busca ativa, só têm cartão os mapas que uma das buscas encontra.
- **Visão da névoa de guerra** (Exibição): enquanto está ligada, um mapa da parte aberta só tem cartão se uma busca o encontrar.
- **Desenhar uma linha até cada correspondência** (Busca): sem isso, nada aponta para um esconderijo encontrado fora da tela; você só o vê ao rolar até lá.
- **Recompensa do Refúgio do Jogador** oculta em **Ícones e biomas**: só some o rótulo com a recompensa, o cartão fica.

Para dar a mapas de um tipo uma cor própria, coloque-os em um [grupo de mapas](#atlas-display).

<a name="atlas-castles"></a>

### Encontre castelos no Atlas

Abra **Atlas → Busca** e digite o nome do castelo: `Castelo Karui`, `Castelo Maraketh` ou `Castelo Ezomyta`; em um jogo em inglês, `Karui Castle`, `Maraketh Castle` ou `Ezomyte Castle`. A palavra `castelo` (`castle`) sozinha encontra os castelos de todas as facções.

Os mapas da região em volta de um castelo têm o nome dele como bioma, por isso a busca também os encontra, muitas vezes dezenas. Para ver só os castelos:

1. Em **Buscar também nas propriedades do mapa**, desmarque **Biomas**. Deixe **Nomes de mapas** marcado.
2. Digite o nome como o seu jogo o escreve.

Não achou nada? Role uma vez rapidamente por todo o Atlas: o jogo carrega os mapas só em volta do lugar que você está olhando. Marque **Biomas** de novo quando procurar mapas pelo bioma.

<a name="atlas-display"></a>

### Atlas: exibição, ícones, destaques e grupos de mapas

Em **Exibição**, a **Prévia** mostra os seus cartões de mapa como eles aparecem no jogo. Defina o **Tamanho geral**, as cores dos cartões, **Ocultar mapas concluídos** e **Ocultar mapas em que você ainda não pode entrar**. A **Visão da névoa de guerra** mostra os mapas ainda na névoa dentro da tela, com as conexões deles. As **Linhas de disponibilidade** colorem cada conexão conforme se é possível entrar no mapa agora. O jogo marca um entreposto como concluído quando você recruta as tropas dele, então **Ocultar mapas concluídos** o oculta também.

Um mapa concluído em que você ainda pode entrar, inclusive uma cidadela fracassada, continua visível enquanto uma busca o encontra, mesmo com **Ocultar mapas concluídos** ligado. Um mapa concluído em que você não pode mais entrar continua oculto. <!-- since 423 -->

![Aba Exibição da sobreposição do Atlas com a Prévia dos cartões de mapa](https://i.imgur.com/0ZhoXMe.png)

Em **Ícones e biomas**, escolha onde os ícones de conteúdo aparecem e quais tipos de conteúdo são mostrados (o rótulo **Tropas do Entreposto de Recrutamento** é um deles); passe o mouse sobre um ícone no atlas para ver a descrição. As bordas de bioma colorem cada cartão pelo bioma do mapa.

![Aba Ícones e biomas da sobreposição do Atlas](https://i.imgur.com/zfNvUlu.png)

Em **Destaques**, passe o mouse sobre um navio de Uncharted Waters para destacar os mapas que o mapeamento dele abre. Segure **Ctrl**, ou a sua **Tecla de fixação**, para manter o destaque enquanto move o mouse. Enquanto o Grand Mirror escolhe um mapa, todo alvo válido brilha. A tabela de rumores das ilhas aparece ao passar o mouse; Ctrl+Alt a move e a fixa. Um rumor aparece como o jogo o escreve no idioma do seu jogo (um jogo em inglês mostra a linha em inglês da própria sobreposição), e a atividade dele no idioma do programa; a busca encontra os dois, e as palavras em inglês também.

![Destaque de navio de Uncharted Waters fixado com Ctrl, com a tabela de rumores das ilhas](https://i.imgur.com/kFXvcf0.png)

Em **Grupos de mapas**, os cartões dos mapas de um grupo recebem as cores dele. Os nomes de um grupo correspondem não só a nomes de mapas, mas também à recompensa de um Refúgio do Jogador, às tropas de um Entreposto de Recrutamento e ao conteúdo, aos modificadores e ao rumor de ilha de um mapa. No atlas, Ctrl + clique esquerdo em um cartão de mapa coloca o mapa em um grupo ou em uma busca salva. **Usar como busca salva** transforma um grupo em uma busca salva.

<a name="atlas-advanced"></a>

### Atlas: posição, controle e zoom

Abra **Atlas → Avançado**.

- **Deslocamento X** e **Deslocamento Y** movem a sobreposição inteira. Use-os apenas se todos os cartões estiverem deslocados do ícone do mapa na mesma medida.
- **Forçar o layout de controle**: marque apenas se a sobreposição não encontrar o atlas enquanto você joga com um gamepad.
- **Ativar zoom** afasta o atlas além do que o jogo permite. Vem desligado por padrão. O programa mostra este aviso e pede **Entendi, ativar**:

> O zoom do atlas funciona injetando uma chamada no processo do jogo (uma thread remota de curta duração que executa a função de zoom nativa do jogo). É exatamente o tipo de ação que os sistemas anti-cheat procuram, portanto usá-lo carrega um risco real de detecção e banimento. Use-o raramente e por sua conta e risco. Em caso de dúvida, deixe desativado.

Para parar de usar, desmarque **Ativar zoom**. **Redefinir tudo**, no topo da aba, restaura as configurações padrão do Atlas.

<a name="atlas-report"></a>

### O Atlas não mostra nada: envie um Relatório do Atlas

Se a sobreposição não mostrar nada no seu atlas, verifique primeiro:

1. **Overlay do Atlas** está ligado, o seu personagem está no jogo e o inventário está fechado.
2. O campo de busca está vazio e as buscas salvas estão desligadas: uma busca que não encontra nada esconde todos os cartões.
3. O jogo acabou de receber uma atualização? Espere o POEFixer receber os novos dados do jogo, ou instale a atualização dele.
4. Reinicie o POEFixer.

Se ainda não mostrar nada, clique em **Relatório do Atlas** no topo da aba e abra o Atlas no dispositivo de mapas; clique em **O Atlas está aberto** se o relatório não começar sozinho. Um arquivo de texto é salvo na pasta `Logs\Atlas`, e **Abrir pasta** o mostra. Envie esse arquivo ao suporte. Ele descreve o programa, o jogo e as suas configurações do Atlas e não contém chave de licença, dados de conta nem de personagem.

<a name="temple"></a>

### Templo: planeje o Templo Vaal e veja a próxima jogada
<!-- since 425 -->

A aba **Templo** ajuda você a construir o Templo Vaal de Atziri (Fate of the Vaal). Ela lê do jogo seu templo, as cartas oferecidas e seus medalhões, compara tudo com um plano e diz onde vai cada carta, e por quê. Ela só lê e mostra: quem coloca as cartas é você.

1. Abra **Templo** e a página **Planos**. Escolha um plano e clique em **Seguir este plano**. Para o primeiro templo, escolha *Direto ao chefe* (o mais fácil) ou *Anel de ferrarias*.
2. No jogo, vá até as Ruínas Vaal e clique uma vez no Terminal do Templo. O jogo só carrega o templo nesse momento, então antes disso a aba pede que você o abra ou mostra o último templo do personagem com que você joga. Faça o mesmo depois de mudar de área.
3. Abra a página **Assistente**. Os números no tabuleiro e em **Próximas jogadas** são a ordem em que colocar as cartas; as linhas abaixo de cada jogada dizem por quê. Uma carta citada em **Melhor deixar de fora** não traz nada agora.

Cada casa é indicada por uma letra e um número: E9 é a entrada, E1 é a casa antes de Atziri. No tabuleiro, azul é o que ainda falta construir, vermelho quer dizer que uma sala sua atrapalha o plano, e uma seta branca, que uma sala precisa de um nível mais alto. Uma carta de **Caminho** é desenhada com os lados abertos, porque só o formato certo serve.

**Cristais**, no topo da aba, mostra quantos você tem, de um máximo de 60. O programa lê esse número quando você abre o Terminal do Templo com esta aba aberta, então nos mapas ele pode estar desatualizado. Para os mapas, use o [Farm Counter](#farm-counter-crystals).

**Já tem um templo?** Nada precisa ser derrubado. Em **Planos**, a linha verde de cada plano diz quantas das suas salas ele aproveita. Quando salas ou o Arquiteto atrapalham, o **Assistente** oferece **Adaptar o plano ao meu templo**: ele salva uma cópia do plano que mantém suas salas e faz a rota contorná-las, e diz quanto isso custa. Quando um plano aproveitaria claramente mais salas suas se fosse invertido, ele oferece **Espelhar o plano**. Planos com ordem de construção passam sozinhos para a próxima etapa.

**Quer só a rota mais curta?** Em **Planos**, em **A partir do seu templo**, clique em **Rota até Atziri** ou **Rota até o Arquiteto**: o programa faz um plano com o mínimo de caminhos novos pelo templo que você tem.

**Quando o templo fecha**, algumas salas e caminhos caem. O jogo não informa quantos, então os números são estimativas; depois de três fechamentos seus, o programa usa o que contou no seu templo. As salas no fim de uma corrente caem primeiro. **Marcar o que pode cair** destaca essas salas no tabuleiro. Ligue salas de sobra baratas como becos sem saída: elas podem cair no lugar das salas que você quer. Se você vai matar um chefe, escolha ali **Depois de um chefe**, e as jogadas passam a contar com uma perda maior. Depois de um fechamento, a aba diz quais casas você perdeu. Quando cai uma sala ou um caminho do qual outras dependem, fica no lugar um **caminho temporário**, com a borda tracejada. Uma sala pode ficar ao lado, mas nenhuma carta de caminho se liga a ele.

**Medalhões.** A lista diz, para cada medalhão que você tem, se é para usar, e em qual sala, ou para guardar. Quando o terminal do Arquiteto oferece salas proibidas, as três melhores aparecem com suas casas. Os cofres que você prefere são escolhidos em **Salas**; essa escolha vale também com um plano.

**Um layout de um vídeo ou de um guia.** Copie o link dele, abra **Planos** e clique em **Colar**. Funcionam os links de sulozor.github.io, poe2way.com, exiledb.com, ninthskygames.com e ex3ma1.github.io, e também uma mensagem que contenha um deles. **Copiar link** cria um link assim a partir do seu próprio plano. Em **Editor** você pode desenhar um plano ou mudar uma cópia de um. Depois de um clique em outro plano, **Layout importado** mostra de novo o que você colou.

**Sem plano, ou fora do jogo?** Sem um plano, as jogadas seguem as salas que você marca com o polegar para cima em **Salas**. Quando o programa não consegue ler o templo, clique em **Marcar à mão** e desenhe-o em **Editor**; depois escolha em **Assistente** as cartas que o jogo oferece. Na próxima vez que você abrir o Terminal do Templo, o templo do jogo toma o lugar do que você marcou.

**Por cima do jogo:** marque **Mostrar as próximas jogadas sobre o jogo** em **Assistente**. Uma janela pequena mostra então o tabuleiro e as jogadas numeradas enquanto você tem cartas para colocar. Se você pegou passivas do Atlas do templo, marque-as em **Templo → Configurações**.

<a name="health-bars"></a>
<a name="10-healthbars"></a>

### Barras de vida: veja a vida com mais facilidade

Abra **Barras de vida** e ligue **Mostrar barras de vida**; desmarque para ocultá-las. A **Prévia** no topo desenha cada grupo exatamente como aparece no jogo; clique em uma barra de exemplo para editar o grupo dela.

![Barras de vida e ícones de buff sobre monstros no jogo](https://i.imgur.com/bsrMHeB.png)

Em **Aparência**, escolha um grupo: **Normais**, **Mágicos**, **Raros**, **Únicos**, **Lacaios**, **Grupo** ou **Você**. Para cada grupo, escolha as linhas a mostrar (**Vida**, **Escudo de energia** e **Mana** para o seu próprio personagem), o tamanho, os **Segmentos**, o **Texto** acima da barra e as cores. **Só após dano** mantém os grupos grandes legíveis: monstros intocados não desenham nada. **Moldura de raridade** contorna a barra na cor da raridade enquanto a vida continua vermelha.

Formatos de texto: **Porcentagem** (`72%`), **Curto** (vida mais escudo de energia, `8.30K`) e **Atual / máximo** (`7500/10000`, cada recurso na própria cor). Para o seu personagem, o máximo é a capacidade depois da reserva, e valores acima dele continuam visíveis, como `7500/5000`.

![Aba Aparência das Barras de vida com o grupo Raros selecionado](https://i.imgur.com/U3L0Jbd.png)

Em **Comportamento**, escolha onde as barras aparecem (**Em cidades**, **Em esconderijos**), como se movem (**Movimento suave**, **Rastro de dano**, **Aparição gradual**), a **Escala das barras** e o **Tamanho do texto** gerais e a marca de **Golpe de Misericórdia (Culling Strike)**. A marca é desenhada apenas em barras de inimigos, nos 30 / 20 / 10 / 5 % do jogo, a menos que você aumente os números conforme a sua build.

![Aba Comportamento das Barras de vida](https://i.imgur.com/jOpwQGh.png)

Em **Monstros ocultos**, adicione parte de um caminho de metadados, ou clique em um monstro na lista de próximos, para tirar da tela as barras desse tipo. A sua própria barra nunca é ocultada.

Se a tela estiver lotada, ligue **Só após dano** para mais grupos antes de reduzir o tamanho de todas as barras.

<a name="automation"></a>

## Automação

Configure uma ação por vez e confira no jogo antes de adicionar mais.

<a name="auto-pot"></a>
<a name="6-autopot-poe-2"></a>

### AutoPot: use uma tecla quando um vital estiver baixo

O AutoPot funciona na versão gratuita.

1. Abra o **AutoPot** e ligue **Ativar AutoPot**.
2. Ative o vital que você quer monitorar: **Vida**, **Mana**, **Escudo** ou **Ward**.
3. Defina o nível do **Gatilho** dele.
4. Clique em **Definir tecla** e escolha a tecla do frasco ou da ação que você usa no jogo.
5. Defina o **Atraso de repetição** para que a ação não se repita mais vezes do que você quer.

Cada vital tem as próprias configurações. No início, Vida pressiona a tecla 1 e Mana pressiona a tecla 2 em 50 %; Escudo não tem tecla e Ward vem desligado. Sem tecla atribuída, um vital apenas mostra o valor. Clique com o botão direito em uma tecla atribuída para limpá-la.

A **Desconexão automática** é uma ação opcional separada, com nível próprio. Em **Ação**, escolha o que ela faz:

- **Desconectar** fecha a conexão do jogo na hora e você vai parar no lobby. Também funciona com a janela do jogo em segundo plano e com o menu do jogo aberto (em grupo, o jogo continua rodando atrás do menu). Se o Windows não deixar fechar a conexão, as poções continuam e a desconexão é tentada de novo.
- **Pausar (Esc)** pressiona Esc para abrir o menu do jogo, tanto no modo teclado quanto no modo controle. Ela pressiona uma vez a cada queda; se um painel ou o chat estava aberto, pressiona de novo, no máximo três vezes (quando a tecla de uma regra é um botão do controle, uma repetição pode pressionar Start). Enquanto você segura Ctrl, Alt ou a tecla Windows, ela espera, porque Esc com elas vai para o Windows. Depois que você mesmo fecha o menu, ela não pressiona de novo até o vital ficar alguns pontos acima do nível ou você mudar de área. O jogo só pausa de verdade quando você joga sozinho; em grupo, o menu abre, mas o jogo continua. Mantenha a janela do jogo na frente.

**O AutoPot não pressiona:**

- Leia o estado na página: ele diz o que o AutoPot espera, por exemplo o jogo ou os dados do seu personagem. **Vitais Atuais** mostra a sua vida e mana reais, mesmo antes de ligar o AutoPot.
- Ele espera em cidades e esconderijos, e enquanto o menu do jogo está aberto. Teste em um mapa.
- A janela do jogo precisa estar na frente.
- Ele só sabe quanto de vida, mana, escudo ou ward resta, em porcentagem. Se a sua build precisa de outra regra, por exemplo um buff ou um número de monstros, faça um [atalho personalizado](#hotkey-conditions).

**Controle (Xbox, DualSense, DualShock).** Todos funcionam, os de PlayStation desde a versão 412: atualize o POEFixer se o seu for mais antigo. Não é preciso um controle de Xbox virtual.

1. Conecte o controle e mude o jogo para o modo controle.
2. No **AutoPot**, clique no botão do controle ao lado da tecla e escolha o botão na lista. Os nomes do Xbox e do PlayStation são mostrados juntos. (Um aperto em um controle de Xbox também é reconhecido com **Definir tecla**; para um controle de PlayStation, use a lista.)
3. Mantenha a janela do jogo na frente e olhe **Dispositivo de Entrada** na mesma página: ali diz se o controle está pronto e, se não estiver, o que falta. Em [Atalhos](#hotkeys) você escolhe botões do mesmo jeito.

A saída para o controle fica ativa quando o AutoPot ou os Atalhos estão rodando com um botão de controle ativado. Apertos repetidos no controle têm um ciclo mínimo de 200 ms; intervalos menores rodam nesse limite.

<a name="vitals-overlay"></a>

### A sua vida, mana e escudo na tela

1. Abra o **AutoPot** e ligue **Ativar AutoPot**.
2. Ative os vitais que você quer ver. Deixe **Definir tecla** vazio para um vital que deve apenas ser mostrado.
3. Em **Overlay de Vitais**, marque **Mostrar no jogo**.
4. Escolha um dos sete estilos em **Modo de Exibição**, por exemplo **Barras Horizontais** ou **Indicadores Circulares**, e a **Escala**. **Valores numéricos** mostra 1500/3000 em vez de porcentagem.

Para movê-lo, abra o menu e arraste-o no jogo. Para ocultá-lo, desmarque **Mostrar no jogo**.

<a name="hotkeys"></a>
<a name="12-hotkeys-custom-hotkeys"></a>

### Atalhos: coloque ações em uma tecla

Os **Atalhos do Sistema** são as teclas do próprio programa. Clique em um e pressione a nova tecla; o botão ao lado o apaga. Também pode ser um botão de controle; um controle de PlayStation só funciona aqui se o Windows o vir como um de Xbox, por exemplo pelo Steam Input. Um clique em outro lugar encerra a escolha e mantém a tecla antiga.

![Aba Atalhos com um grupo de atalhos e os Atalhos do Sistema](https://i.imgur.com/xfeQR7o.png)

| Atalho | O que faz | Padrão |
|---|---|---|
| **Mostrar/Ocultar Menu** | Mostra ou oculta o menu. O botão esquerdo do mouse não pode ser usado para isso | Insert |
| **Parar Operações de Comércio** | Para todas as pesquisas e a compra manual, também uma compra em andamento e a volta para casa | nenhuma |
| **Pausar Live Search** | Pausa as pesquisas em execução; pressione de novo para continuar | nenhum |
| **Mostrar/Ocultar Runeshape** | Runeshapes no radar | nenhum |
| **Alternar coleta automática** | [Coleta automática](#auto-loot), só enquanto você joga com o menu fechado | nenhum |
| **Adic. Entidade do Mapa**, **Adic. POI do Mapa**, **Adicionar Sala do Mapa** | Adiciona um [alvo do radar](#radar-objects) | nenhum |

O [AutoCraft](#auto-craft) usa Ctrl+Alt para escolher um item e Esc para parar. Ctrl+Alt também tem ações nas telas do Atlas, então use-o na tela certa.

Não há atalho para iniciar o AutoCraft, para o radar nem para a sobreposição do Atlas.

<a name="menu-key"></a>

### A tecla do menu não funciona, ou você definiu uma errada

Se você ainda consegue chegar ao menu (por exemplo, com o ícone do POEFixer ao lado do relógio do Windows): abra **Atalhos**, clique na tecla em **Mostrar/Ocultar Menu** e pressione Insert.

Se não consegue, coloque a tecla de volta no arquivo de configurações:

1. Feche o POEFixer.
2. Na pasta do POEFixer, abra `Configs\general\config.json` com o Bloco de Notas.
3. Encontre `"hotkeyMenuToggle"` e mude o número dele para `45`. Essa é a tecla Insert. Deixe a vírgula no fim da linha. Se `"hotkeyMenuToggleMod"`, logo abaixo, não for 0, coloque `0`: é Ctrl, Shift ou Alt que precisa ser segurado junto.
4. Salve o arquivo e inicie o POEFixer.

Se você tinha definido o botão esquerdo do mouse: a versão atual o recusa e volta para Insert na próxima inicialização. Atualize o POEFixer se o seu for mais antigo.

<a name="hotkey-conditions"></a>

### Atalhos personalizados: condições, combos e macros

Um atalho personalizado pressiona uma tecla do seu jogo por você, por exemplo uma habilidade ou um frasco. A tecla que você define nele é a tecla que o POEFixer **pressiona**, não uma tecla que você pressiona para iniciá-lo. Ele funciona sozinho enquanto as condições forem atendidas.

1. Abra **Atalhos**. Em **Atalhos Personalizados**, clique em **Adicionar Grupo** e depois no botão de mais do grupo.
2. Defina a tecla da habilidade, por exemplo Q.
3. Clique em **Ação** e adicione **Repetir**. Isso pressiona a tecla várias vezes; o controle deslizante ao lado é o tempo entre dois apertos.
4. Clique em **Ação** de novo para cada condição: **Vida**, **Mana**, **Escudo de energia**, **Cargas**, **Buff/Debuff** ou **Contagem de Monstros**.

**Todas as condições precisam ser atendidas?** Com **Repetir**: sim, todas (AND). Sem **Repetir**: não, cada condição pressiona a tecla por conta própria, então uma basta. Se o seu atalho dispara embora uma condição não seja atendida, falta o **Repetir**. Dentro de uma condição **Buff/Debuff** com várias linhas, **Correspondência** decide: **ALL** ou **ANY**.

**Pressionar um frasco quando ele está cheio.** Defina a tecla que esse frasco tem no jogo, adicione **Repetir** e a condição **Cargas do Frasco**, e escolha **Frasco de vida** ou **Frasco de mana** e **Cheio**. Use isso para um frasco que deve ser bebido toda vez que chega ao máximo, por exemplo Berço de Sangue. Já **Cargas** e **Porcentagem** comparam com um número de cargas ou com uma parte do máximo. A linha abaixo da condição mostra quantas cargas o frasco tem agora. <!-- since 425 -->

Exemplo: pressionar Q quando o escudo de energia está abaixo de 70 % e um buff está faltando. Tecla Q, **Repetir**, **Escudo de energia** abaixo de 70 e **Buff/Debuff** com o nome do buff e uma marcação em **NOT**.

**O nome de um buff:** é o nome interno do jogo, não o que você vê no jogo. Para encontrá-lo, instale o plugin gratuito Buff Overlay, clique em **Pick** (Escolher) em **What to watch** (O que observar) enquanto o buff está em você e copie o nome. Nomes com o final antigo `_79` ainda funcionam.

**Combos.** **Cadeia (Chain)** pressiona a tecla de um segundo atalho depois do primeiro, com um atraso que você define. Adicione **Cadeia (Chain)** ao primeiro atalho e escolha o segundo na lista. **Modo de Disparo** diz o que a inicia: A lista fica ao lado de **Depois pressionar:**. Se uma tecla de atalho tem várias correntes, todas são executadas.

| Modo de Disparo | A segunda tecla é pressionada depois que |
|---|---|
| **Apenas Programa** (padrão) | o POEFixer pressionou a primeira tecla |
| **Pressionar Tecla** | você mesmo pressionou a primeira tecla |
| **Ambos** | qualquer um dos dois |

A segunda tecla é apenas tocada, não segurada. Ela deixa de funcionar sozinha, só funciona pela cadeia. Então um combo como "segurar uma habilidade e soltar no momento certo" (por exemplo um Snipe perfeito) não pode ser feito com ela, e não há uma configuração pronta para isso.

**O que as condições não conseguem ver:**

- Buffs e debuffs de monstros. **Buff/Debuff** olha apenas o seu próprio personagem; **Contagem de Monstros** só conta os monstros perto de você por raridade.
- Janelas do jogo como a tela do Templo ou a do exército: um atalho continua funcionando ali. Desmarque a caixa do grupo dele enquanto você as usa.
- A quantidade de Rage. Rage não é um buff, por isso **Buff/Debuff** não tem um nome para ela e o Buff Overlay não a lista. Para Blood Rage, use **Repetir** e **Contagem de Monstros**, como na [próxima seção](#hotkey-skill-ready). A tecla então é pressionada assim que o jogo permite a habilidade, mesmo com muito pouca Rage. <!-- until 428 -->

Mais duas ações: **Manter** mantém a tecla pressionada por um tempo definido, repetidas vezes; sozinha, ela não espera condições. **Mover mouse** move o cursor até um monstro, um baú, um santuário ou outro alvo. Com ele, todas as condições ao lado precisam ser atendidas, e só são escolhidos alvos que estão na tela. Para baús, **Qualquer** pega todos os baús e **Caixa-forte** todos os tipos de caixa-forte.

**Foco** limita um atalho a quando a janela do jogo está na frente, **Em jogo** ao jogo em andamento, e **Zona Segura** o desliga em cidades e esconderijos. As três vêm ligadas no início, então teste em um mapa. Pode haver 30 atalhos com até 10 ações cada. A caixa de um grupo liga ou desliga o grupo inteiro. Atalhos personalizados não fazem nada enquanto o menu está aberto. **Em jogo** também segura uma tecla de atalho enquanto o menu do próprio jogo está aberto.

<a name="hotkey-skill-ready"></a>

### Pressionar uma habilidade assim que ela estiver pronta

Não existe a condição "a habilidade está pronta": um atalho não vê o tempo de recarga de uma habilidade nem a Glória (Glory) dela. Você também não precisa de um temporizador. O jogo não usa uma habilidade que não está pronta, então deixe o atalho pressionar com frequência, e a habilidade sai no primeiro toque assim que estiver pronta:

1. Defina a tecla que a habilidade tem no jogo e adicione **Repetir** com cerca de 500 ms.
2. Adicione **Buff/Debuff** se a habilidade dá um buff a você: digite o nome dele, marque **NOT** e desmarque **Quantidade**. Assim a tecla não é pressionada enquanto o buff está em você.
3. Adicione **Contagem de Monstros**, escolha `>` e 0, para que nada seja pressionado sem monstros por perto.

Com **Repetir**, todas as condições precisam ser atendidas. Se os toques atrapalharem, aumente o tempo de **Repetir**.

Exemplo, Clamor Ancestral (Ancestral Cry): ele gasta Glória, que você ganha ao incendiar inimigos, por isso um temporizador não serve. O nome do buff dele é `ancestral_cry`.

<a name="auto-craft"></a>
<a name="9-autocraft"></a>

### AutoCraft: pare quando o item corresponder

O AutoCraft usa um tipo de moeda, por exemplo o Chaos Orb, em um item repetidas vezes até o item ter os modificadores que você quer. Funciona na versão gratuita. Faz parte do POE2Fixer; o TradeNode e o POE1Fixer não o têm.

- Ele sempre precisa de pelo menos um modificador desejado: sem um, **Iniciar Craft** fica desligado. Então você não pode usá-lo apenas para corromper waystones, ou para colocar uma moeda em itens sem procurar algo.
- Um craft usa uma moeda. Ele não passa de um orbe para o próximo sozinho.
- O mouse não se move? Isso é normal quando o item e a moeda estão os dois no seu inventário. Olhe o item: os modificadores dele mudam. O mouse só se move em um craft no baú.

1. Abra o **AutoCraft**, ligue **Ativar AutoCraft** e abra o seu inventário ou baú no jogo.
2. Passe o mouse sobre o item e pressione Ctrl+Alt uma vez. Para trabalhar em vários itens em uma só rodada, pressione Ctrl+Alt sobre cada um deles; sobre um item já escolhido, isso o retira de novo. Fechar a janela de craft limpa a lista. Ctrl esquerdo com a tecla Alt direita (AltGr) não conta.
   Deixe o item na célula dele até o craft terminar: o programa guarda a célula e não acompanha um item que você move.
3. Escolha a moeda de craft e defina um **Limite** de uso. Um modelo novo para depois de 10; aumente o número para um craft mais longo. Com vários itens, o limite é para cada item. Um modelo ainda sem moeda, como um novo, usa o Chaos Orb quando há um no lugar de onde o craft tira a moeda (**Pegar de**, o seu inventário por padrão). Cada craft começa com o limite inteiro, e nunca se usa mais que o limite.
4. Em **Modificadores desejados**, digite parte do texto de um modificador e adicione os modificadores de que você precisa. Cada um pede um tier ("T1+" significa este tier ou um melhor para este tipo de item) ou valores que você digita. Digite os valores como o jogo os mostra, por exemplo 30 para 30 de regeneração de vida por segundo.
5. Arrume as condições, leia **O craft termina quando o item tem** e depois clique em **Iniciar Craft**. Pressione Esc ou Ctrl+Alt para parar.

Um tier que não pode aparecer na base do item fica cinza na lista: uma Waystone (Tier 15), por exemplo, só recebe T2. Um modificador que essa base nunca recebe, como evasão em uma armadura de corpo só com armadura, fica no final da lista com uma marca.

Enquanto a janela de craft está aberta, cada item escolhido tem uma moldura colorida no jogo: azul-claro está esperando, laranja está sendo trabalhado, verde tem os modificadores, vermelho terminou sem eles. Uma moldura amarela só marca o item que está sob o mouse; ela não significa que o item foi escolhido.

Com vários itens, o craft os pega em sequência com a mesma moeda e as mesmas condições, e passa para o próximo quando um item termina, atinge o limite ou não pode receber os modificadores. A lista **Itens** na janela de craft mostra como está cada um. O próximo item que você escolher depois de um craft inicia uma nova lista, sem os itens com os quais o craft já terminou.

Os itens podem estar no seu inventário e em abas diferentes do baú. **Pegar de** define de onde vem a moeda: o seu inventário (o padrão) ou uma aba do baú. Abra o baú uma vez para que as abas apareçam na lista. O craft abre as abas sozinho, mas não as páginas dentro de uma aba, como as de uma aba de mapas: abra a página com os itens antes de começar. Quando um item está em uma aba diferente da moeda, primeiro são movidas pilhas da moeda para o seu inventário: deixe uma célula livre ali. O que sobrar fica no seu inventário.

Um craft que trabalha no baú usa o seu mouse. Deixe o baú aberto e a janela do jogo na frente, e não toque no mouse até o craft terminar; uma pequena faixa no topo da tela mostra o progresso. Esc ou Ctrl+Alt o para.

Um craft para sozinho quando o POEFixer precisa do jogo para uma compra, uma ida ao baú ou o login. Inicie-o de novo depois.

A busca de modificadores também aceita o texto do modificador e os nomes de afixos no idioma do seu jogo; a lista então mostra os modificadores nesse idioma, com o texto em inglês na dica. Modificadores híbridos, que dão vários atributos de uma vez, estão na mesma lista.

<a name="auto-craft-conditions"></a>

### AutoCraft: combine condições

Como os modificadores que você adiciona funcionam juntos:

- **OU**: entradas separadas são alternativas. Qualquer uma delas termina o craft.
- **E**: arraste um modificador sobre outro para uni-los em um conjunto. O item precisa ter todos os modificadores do conjunto. Um conjunto pode ter mais de dois.
- **E UM DE**: um modificador que precisa vir junto com qualquer um dos modificadores de um conjunto. Arraste-o para a faixa tracejada embaixo do conjunto. Ele pode ser pareado com vários conjuntos.

Clique em uma etiqueta para mudá-la; **Desfazer** desfaz a sua última alteração. O botão de lápis muda o tier ou os valores de um modificador.

Por exemplo, una Life e Fire Resistance em um conjunto e depois pareie Spirit com esse conjunto. O craft termina com Life e Fire Resistance, com Spirit e Life, ou com Spirit e Fire Resistance.

**O craft termina quando o item tem** lista todas as variantes que terminam o craft. Quando uma variante nunca pode acontecer neste item com esta moeda, a lista diz o motivo: por exemplo, um Chaos Orb substitui um modificador por outro, então um item com um modificador nunca passa a ter dois. Quando nenhuma variante é possível, **Iniciar Craft** fica desativado; com vários itens, o craft passa por cima de um item assim.

Modelos feitos em versões anteriores são convertidos. Um que não possa ser convertido exatamente abre com os modificadores desligados e um aviso: confira-os e ligue o que você precisa.

<a name="auto-craft-settings"></a>

### AutoCraft: velocidade, modelos e histórico

**Configurações**:

- **Velocidade de clique** (-10 a +10): 0 é cerca de meio segundo por clique, +10 cerca de 50 ms, -10 cerca de 3 segundos. Diminua se cliques estiverem sendo perdidos.
- **Espera de reroll (ms)** (800 por padrão): quanto esperar pelos novos modificadores. Deixe em 800; isso serve para a maioria das conexões e não há um valor melhor. Aumente só se o AutoCraft clicar de novo antes de o jogo mostrá-los. Um valor menor não deixa o craft mais rápido: ele continua assim que os modificadores mudam.
- **Limite padrão** (10 por padrão): o **Limite** com que um modelo novo começa.
- **Pegar a moeda de novo quando ela acabar no cursor**: ligado, o craft pega mais da mesma moeda no seu inventário e continua.

**Modelos** guardam configurações repetidas. Marque modelos e clique em **Copiar para a área de transferência** ou **Salvar em arquivo** para compartilhá-los. Para trazer alguns, escolha a origem, clique em **Mostrar modelos**, marque os que você quer e clique em **Importar marcados**. Nada seu é substituído.

O **Histórico** mostra os seus últimos 1000 crafts concluídos, a moeda que usaram e a quantidade média gasta por acerto. **Limpar histórico** o esvazia.

<a name="auto-craft-problems"></a>

### O AutoCraft não começa ou para cedo

| O que você vê | O que fazer |
|---|---|
| Ctrl+Alt não abre nada | Ligue **Ativar AutoCraft**, abra o seu inventário ou baú no jogo e passe o mouse sobre o item. |
| O mouse não se move | Normal quando o item e a moeda estão no inventário. Veja se os modificadores do item mudam. |
| **O item não está no seu espaço. Selecione-o de novo com Ctrl+Alt.** No log: Target item not found | O item não está mais na célula onde você o escolheu, ou o programa não consegue lê-lo ali; uma moldura vermelha marca essa célula. Coloque o item em uma célula livre, também quando ele está preso ao cursor do mouse, e deixe-o ali. Feche a janela de craft, o que limpa a escolha antiga. Depois passe o mouse sobre o item e pressione Ctrl+Alt uma vez: se pressionar de novo, o item é retirado. Ao lado do nome dele, no topo da janela, você precisa ver a raridade e o nível do item. |
| A busca não encontra modificadores | Escreva o modificador em inglês ou no idioma do seu jogo, e só uma parte dele. Confira **Idioma do jogo** em **Configuração → Configurações**. |
| **Iniciar Craft** fica desligado: **Adicione pelo menos um modificador.** | O AutoCraft precisa de algo para procurar. Ele não pode usar uma moeda sem um modificador desejado. |
| A moeda acabou | A moeda precisa estar onde **Pegar de** diz: no seu inventário por padrão, não no baú. Coloque mais ali ou escolha a aba do baú. |
| Limite atingido, nada encontrado | Aumente o **Limite** e comece de novo. |
| Os modificadores do item não mudam | Essa moeda não pode ser usada nesse item, ou um clique foi perdido. Diminua a **Velocidade de clique** e aumente a **Espera de reroll (ms)**. |
| **Iniciar Craft** não pode ser clicado | Leia **O craft termina quando o item tem**: ali está o motivo pelo qual os modificadores não podem vir juntos nesse item. |
| Ele para em um modificador que você não queria | Entradas separadas são alternativas: qualquer uma delas termina o craft. Una os modificadores com [E](#auto-craft-conditions). |
| O baú está fechado | Abra o baú no jogo e comece de novo. |
| O craft parou porque o programa precisou do jogo para uma compra ou outra ação automática | Inicie de novo quando ela terminar. |
| **Iniciar Craft** continua desativado: o programa está comprando ou movendo itens no jogo | Espere terminar. |

Teste condições novas primeiro em um item barato.

<a name="not-available"></a>

### O que o POE2Fixer não consegue fazer

Os clientes procuram estas coisas com frequência. Elas não existem, nem na versão gratuita nem na paga, e não como um plugin no Gerenciador de plugins:

- um bot que limpe mapas, jogue a campanha ou lute contra chefes sozinho. O [Follow Bot](#follow-bot) apenas segue outro jogador;
- ajuda para a tela do exército;
- um aviso quando um membro do grupo está longe demais;
- um aperto de tecla no momento perfeito de uma habilidade como Snipe;
- um único controle para dois personagens;
- outros nomes para os mapas do Atlas, ou uma cor de barra de vida para um certo monstro.

Plugins de outros autores podem fazer mais: veja [Plugins de outros autores](#plugins-from-github). Ideias são bem-vindas no canal do Discord para relatos de erros e ideias.

<a name="camera-zoom"></a>

### Afaste o zoom da câmera

| Onde | Como | Precisa de chave |
|---|---|---|
| Plugin Get Back My Zoom | Instale-o no Gerenciador de plugins e marque o zoom na aba dele. Depois use a roda do mouse. Funciona com o jogo rodando | não |
| **Smoother** | Marque **Desbloqueio de Zoom**, defina **Distância da Câmera:**, feche o jogo e clique em **Aplicar Patches Selecionados** | não |
| **Radar → Configurações Gerais** | Marque **Zoom no Jogo** e defina o fator. Funciona com o jogo rodando | sim |

Use só um deles por vez. Quanto mais longe a câmera, menor o seu FPS. Se o zoom não fizer nada logo depois de uma atualização do jogo, espere a atualização do POEFixer ou do plugin. Nenhum dos três tem a promessa de ser seguro para a sua conta: use por sua conta e risco. O zoom do Atlas é uma configuração diferente: [Atlas → Avançado](#atlas-advanced).

<a name="smoother-or-visuals"></a>

### Smoother ou Visual: qual usar

Os dois mudam a aparência do jogo, e os dois funcionam na versão gratuita.

| | **Smoother** | **Visual** |
|---|---|---|
| Como funciona | Altera os arquivos do jogo antes de você iniciá-lo. Depois disso, o POEFixer nem precisa estar rodando | Funciona com o jogo rodando enquanto o POEFixer roda. Os arquivos do jogo ficam como estão |
| Mudar alguma coisa | Feche o jogo, aplique o patch, inicie o jogo | Marque uma caixa: você vê na hora |
| Depois de uma atualização do jogo | Aplique os patches de novo | Pode ficar indisponível até o POEFixer ser compatível com a nova versão do jogo |
| Melhor para | Mais FPS | Experimentar, esconder efeitos isolados, mudar enquanto você joga |

**Mais FPS:** use o Smoother. Ele tira mais coisas e poupa mais trabalho do seu PC.

**Os dois juntos: sim.** Não há problema, e pode ajudar ainda mais. Não ligue a mesma coisa nos dois (por exemplo a névoa do Delirium): não traz nada a mais.

**O FPS piorou depois do Smoother?** Olhe primeiro o **Desbloqueio de Zoom**: uma câmera afastada tem muito mais para desenhar. Defina uma **Distância da Câmera:** menor ou deixe esse patch de fora: clique em **Reverter Alterações** e aplique os outros de novo.

<a name="smoother"></a>
<a name="8-smoother"></a>

### Smoother: aplique patches nos arquivos do jogo

O Smoother altera arquivos do jogo instalado, por exemplo para remover efeitos e ganhar FPS. Funciona na versão gratuita. As páginas de **Visual** não mexem nos arquivos ([a diferença](#smoother-or-visuals)). O programa não mostra aqui um aviso sobre a sua conta. Isso não é uma promessa de que arquivos alterados sejam seguros: use os patches por sua conta e risco.

Para aplicar patches:

1. Feche o jogo.
2. Abra o **Smoother**. Em **Caminho do Arquivo GGPK / Jogo:**, clique em **Selecionar Arquivo...** e escolha o arquivo do jogo. Para a Steam é `Bundles2\_.index.bin` na pasta do jogo; para o cliente standalone é `Content.ggpk`.
3. Quando o programa perguntar, você pode clicar em **Carregar Dados**: isso carrega a lista de habilidades para **Filtrar Feitiços**. Os outros patches funcionam sem ela.
4. Marque os patches. Passe o mouse sobre um para ler o que ele faz. Comece com poucos.
5. Clique em **Aplicar Patches Selecionados** e espere **Aplicação de Patch Bem-sucedida**. Depois inicie o jogo. Se nada foi escolhido para um patch marcado, o resultado diz que ele ficou de fora.

![Aba Smoother com a lista de patches](https://i.imgur.com/SOmlD4a.png)

| Patch | O que faz |
|---|---|
| **Coloração de Mods** | Colore os modificadores segundo a sua lista (**Personalizar Cores**) |
| **Desbloqueio de Zoom** | Deixa a câmera se afastar mais (**Distância da Câmera:**) |
| **Revelar Mapa** | Remove a névoa de guerra do minimapa; **Cores...** muda as cores dele |
| **Remoção de Efeitos (Epk)**, **Filtrar Efeitos de Habilidade** | Remove arquivos de efeitos, ou apenas os efeitos das habilidades escolhidas em **Filtrar Feitiços** |
| **Remover Neblina do Atlas**, **Remover Neblina**, **Remover Neblina de Delirium**, **Remover Chuva**, **Remover Nuvens**, **Remover Partículas de Amb.** | Remove essa névoa, clima ou poeira |
| **Remover Sombras**, **Remover Iluminação** | Desliga as sombras, ou deixa a luz plana |
| **Desativar Mundo 3D (Tela Preta)** | Mostra apenas a interface; as opções ficam em **Tela Preta** |
| **Mostrar barra de HP** | As barras de vida dos monstros ficam sempre visíveis |

**Remova o efeito de uma habilidade, por exemplo um twister:** clique em **Filtrar Feitiços**, procure a habilidade pelo nome no idioma do seu jogo e marque-a. Feche essa janela no X, marque o patch **Filtrar Efeitos de Habilidade** e clique em **Aplicar Patches Selecionados**. Chão em chamas e outros efeitos que não pertencem a nenhuma habilidade não estão nesta lista: use a [Ocultação de efeitos](#burning-ground). **Mostrar MTX** na lista mostra também as variantes da loja.

**Tela preta, mas a interface também sumiu?** Clique em **Tela Preta** e desmarque `.dds`: essas são as imagens da interface. Desmarque `.wav` e `.ogg` para manter o som. Depois clique em **Reverter Alterações** e aplique de novo.

Para desfazer tudo, feche o jogo e clique em **Reverter Alterações**. Isso devolve o backup feito antes do primeiro patch. Também remove os textos de modificadores que você editou em **Personalizar Cores**.

**Reverter Alterações** recusa um backup danificado, que já contém patches ou que é de outra versão do jogo. A janela diz qual é o caso, e os arquivos do jogo ficam como estão. Repare o jogo no Steam ou no launcher dele e depois clique em **Limpar backup**.

Para tirar um único patch, desmarcar a caixa não basta: ele continua nos arquivos do jogo. Clique em **Reverter Alterações**, marque só os patches que você quer e clique em **Aplicar Patches Selecionados** de novo.

Cuidado com **Limpar backup**: isso apaga o backup, e depois **Reverter Alterações** não tem nada para restaurar. Um backup novo só é feito a partir de arquivos do jogo sem patches. Se os seus têm patches, deixe primeiro o Steam ou o launcher reparar o jogo.

Depois de uma atualização do jogo, deixe o launcher ou o Steam terminá-la e aplique os seus patches de novo. O programa faz um backup novo sozinho, então você não precisa de **Limpar backup** para isso. Se o jogo não iniciar depois dos patches, clique em **Reverter Alterações**, ou deixe o launcher ou o Steam reparar os arquivos do jogo.

<a name="smoother-problems"></a>

### Smoother: a aplicação falha, trava ou não muda nada

Primeiro feche o jogo por completo e depois inicie a aplicação de novo. Essa é a solução usual: o jogo mantém os arquivos travados enquanto roda. Se a janela mostrar um motivo, **Copiar Log** o copia para o suporte.

- Trava na criação do backup: feche o jogo (olhe também no Gerenciador de Tarefas), reinicie o PC se for preciso e inicie a aplicação de novo. O backup em si é pequeno e leva só um instante, então não espere muito.
- `Cannot find bundle`: o jogo ainda está aberto. Feche-o e aplique de novo.
- `Read range out of bounds`: os arquivos do jogo estão danificados ou não combinam entre si. Deixe a Steam ou o launcher reparar o jogo, clique em **Limpar backup**, depois **Carregar Dados** e aplique de novo.
- O Windows não deixa o POEFixer gravar na pasta do jogo: o antivírus pode estar protegendo essa pasta. Libere o POEFixer ali.
- O disco está quase cheio: deixe cerca de 200 MB livres no disco do jogo. Se a aplicação dos patches falhar ou for interrompida, o jogo fica como estava.
- A mensagem `Invalid GGPK file: first record is not GGPKRecord` significa que o arquivo escolhido não é o `Content.ggpk` do jogo, ou que o arquivo está danificado. Escolha o arquivo certo. Se for o certo, deixe o launcher reparar o jogo.
- A aplicação deu certo, mas o jogo continua igual: confira em **Caminho do Arquivo GGPK / Jogo:** se é o arquivo do jogo que você inicia. PCs com a Steam e o jogo standalone, ou com os dois jogos Path of Exile, têm vários.

<a name="launcher"></a>
<a name="15-launcher-limited-user"></a>

### Usuário limitado: rode o jogo como outro usuário do Windows

Recomendamos se você usa o POEFixer sem trocas, por exemplo pelo radar, pelo Atlas ou pelo AutoPot: o jogo roda então como um usuário separado do Windows e não consegue analisar os seus outros programas. É uma precaução a mais, não uma promessa, e não ajuda contra um banimento por trocas automáticas. Um usuário do Windows é diferente da sua conta do Path of Exile.

1. Abra **Usuário limitado** na fileira de cima. A página tem o título **Usuário Limitado**.
2. Em **Selecionar Usuário**, escolha um usuário do Windows, ou clique em **Criar Novo** e defina o nome e a senha dele.
3. Em **Caminho do Jogo:**, selecione o executável do jogo. Para uma instalação pela Steam, selecione steam.exe.
4. Clique em **Iniciar Jogo**.

Enquanto o Windows cria ou exclui um usuário, lê a lista ou inicia o jogo, a página mostra uma linha sobre isso e os botões dela esperam; o resto do POEFixer continua funcionando. A primeira inicialização de um usuário novo pode levar um minuto ou mais, enquanto o Windows prepara o perfil dele.

Se não der para criar um usuário ou iniciar o jogo, a janela diz o motivo e o que fazer. Muitas vezes é uma destas causas: o jogo está em uma pasta pessoal, como Área de Trabalho ou Documentos, que o novo usuário não pode abrir; a senha não atende às regras do Windows; ou o POEFixer está em um disco que não é NTFS.

**Excluir** remove o usuário selecionado. **Gerenciar Todos** lista os usuários do Windows deste PC, e **Excluir** ali remove a conta do Windows de forma definitiva, com todos os arquivos dela. Não exclua um usuário que você não conhece.

<a name="plugins"></a>
<a name="18-plugins"></a>

## Plugins

Plugins adicionam ferramentas opcionais ao POEFixer. Você os instala, atualiza e remove em **Plugins → Gerenciador de plugins**, a primeira aba em **Plugins**. Cada plugin instalado ganha a própria aba ao lado dela.

**Todos os plugins do Gerenciador de plugins são gratuitos.** Eles funcionam na versão gratuita, sem chave, e não há nada para comprar para eles. Você não precisa de nenhum deles para usar o POEFixer: instale apenas os que quiser.

Procurando um plugin antigo? A janela de Runeshape faz parte do [Ninja Pricer](#ninja-pricer). A contagem de abates e de Hiveblood faz parte do [Farm Counter](#farm-counter). O ajudante de Expedição e o guia da campanha não são plugins: estão na aba **Radar**.

<a name="plugin-manager"></a>

### Instale e atualize plugins

1. Abra **Plugins → Gerenciador de plugins**.
2. Em **Disponíveis**, clique em **Instalar** ao lado do plugin que você quer. Ele é baixado, verificado e ligado.
3. Abra a aba do próprio plugin e escolha o que ele mostra. **Ativado**, no topo da aba, liga ou desliga o plugin.

Para encontrar um plugin, digite parte do nome ou da descrição dele no campo de busca acima de **Instalados**. **Instalados** e **Disponíveis** passam a mostrar apenas os plugins que correspondem; o botão × no fim do campo volta a mostrar todos.

Os plugins mostram o texto no idioma do programa que você escolher em **Configuração → Configurações**.

Quando há atualizações, **Atualizações**, no topo do Gerenciador de plugins, mostra quantas. Clique em **Atualizar todos** para instalar todas as atualizações, ou em **Atualizar** ao lado de um plugin em **Instalados**. Na aba do próprio plugin, a versão é mostrada à direita de **Ativado**; quando há uma versão mais nova, o botão **Atualizar para v…** aparece ali.

Uma atualização recarrega o plugin no lugar. As configurações e o estado ligado/desligado são mantidos. **Remover** desliga um plugin e apaga a pasta dele, incluindo as configurações. Se uma atualização falhar, a versão que você tem continua funcionando. **Remover** também funciona para um plugin que não carregou.

**Verificar agora** procura atualizações na hora. Em **Configurações**, no Gerenciador de plugins, escolha se o POEFixer verifica ao iniciar, com que frequência verifica enquanto roda e se as atualizações são instaladas automaticamente.

Toda verificação, download, instalação e erro do Gerenciador de plugins é gravado em **Logs do Sistema**, em linhas que começam com `[Plugins]`.

Para mudar a ordem das abas de plugins, arraste um plugin em **Instalados** pela alça à esquerda do nome e solte-o onde ele deve ficar: as abas seguem a lista. Clique no nome de um plugin para abrir a página dele no GitHub.

<a name="plugin-problems"></a>

### Quando um plugin é pausado, parado ou não carregado

Se um plugin causa um problema, o POEFixer o para, e uma linha embaixo do nome do plugin, na aba dele e em **Instalados**, diz o motivo e o que fazer. A sua escolha de usar o plugin é mantida em todos os casos:

- Ele deixa a sobreposição lenta: pausa por 30 segundos e depois começa de novo sozinho; as configurações dele continuam disponíveis. Depois de três pausas em 10 minutos, ele fica desligado até você clicar em **Ligar de novo** na aba dele ou reiniciar o POEFixer. Desligue as opções do plugin de que você não precisa.
- O POEFixer fechou enquanto o plugin estava carregando: o plugin é pulado na próxima inicialização. Instale a atualização dele se o Gerenciador de plugins oferecer uma (um plugin atualizado carrega sozinho). Se o POEFixer fechou por outro motivo, clique em **Carregar de novo**.
- Ele derrubou ou travou o POEFixer: na primeira vez, você só vê um aviso. Se acontecer de novo dentro de 7 dias, o POEFixer inicia sem o plugin: atualize-o, ou clique em **Ligar de novo** para iniciá-lo agora. Se você tinha desligado o plugin, não vê aviso, e ele mostra **Carregar de novo** no lugar: o plugin carrega e continua desligado.
- Ele foi feito para outra interface de plugins: não é carregado. Atualize-o no Gerenciador de plugins; a atualização carrega na próxima inicialização.
- Uma atualização pede para reiniciar: reinicie o POEFixer para usar a versão nova.

Se o problema continuar voltando e não houver atualização, avise o autor do plugin ou desligue o plugin na aba dele.

<a name="plugins-364"></a>

### Depois de atualizar para o POEFixer 364

Plugins feitos para versões mais antigas do POEFixer não são mais carregados. As abas deles mostram **Desatualizado**, e o Gerenciador de plugins os marca como **Precisa atualizar**. Clique em **Atualizar todos** uma vez no Gerenciador de plugins. As configurações dos seus plugins são mantidas.

<a name="plugins-from-github"></a>

### Plugins de outros autores

1. Abra **Plugins → Gerenciador de plugins → Adicionar do GitHub**.
2. Cole o endereço do repositório GitHub do autor e clique em **Adicionar**.

O plugin é instalado e tem as atualizações verificadas junto com os outros. O repositório aparece em **Suas fontes**. O POEFixer não verifica plugins de outros autores: adicione apenas plugins de autores em quem você confia.

<a name="farm-counter"></a>

### Farm Counter: acompanhe o seu farm

O Farm Counter mostra o loot do mapa e da sessão, o valor estimado, abates, ouro e XP.

- Use **Statistics** (Estatísticas) para revisar corridas e sessões, incluindo os modificadores de mapa e o loot.
- Escolha **Visible item rows** (Linhas de itens visíveis) para encurtar a lista na tela. As pilhas mais valiosas aparecem primeiro; as linhas ocultas continuam contando nos totais e no histórico.
- Adicione um preço personalizado para um item sem estimativa útil.
- Ligue o mostrador compacto de XP para ver o nível, XP por hora e XP do mapa atual.
- **Reset XP measurement** (Redefinir medição de XP) reinicia a medição de XP por hora. Mantém a XP do mapa atual, o loot e o histórico de farm.
- `--` no lugar de um valor significa que ainda não há dados de preços.

![Aba de configurações do Farm Counter](https://i.imgur.com/s2aMu84.png)

Penalidades de morte reduzem a XP líquida. Os cronômetros pausam com o menu de pausa do jogo solo, e o tempo de farm ativo pausa depois de uma estadia no esconderijo. Voltar ao mesmo mapa continua a corrida dele.

Itens que você move entre a mochila e um baú, o seu ou o da guilda, não contam como loot em nenhum sentido, mesmo quando o baú fica dentro da área, como em The Burning Monolith (O Monólito Ardente) ou no Simulacrum. As Vaal Ruins (Ruínas Vaal), em frente ao Templo de Atziri, e o Monastery of the Keepers (Monastério dos Protetores) não contam como mapas. É preciso a versão 1.1.3 do plugin ou mais recente.

A janela também mostra o seu Hiveblood e os seus [cristais do templo](#farm-counter-crystals). Os dois já vêm ligados quando você instala o plugin; as opções deles ficam nas abas **Hiveblood** (Sangue de Colmeia) e **Atziri** do próprio plugin.

<a name="farm-counter-crystals"></a>

### Farm Counter: quantos cristais do templo você tem

O plugin gratuito Farm Counter mostra quantos cristais para o Templo Vaal você tem. O jogo os chama de Energised Crystals (Cristais Energizados), e você os consegue nos Vaal Beacons (sinalizadores Vaal). O plugin os chama de **Atziri Beacons** (Sinalizadores de Atziri).

1. Abra **Plugins → Gerenciador de plugins** e clique em **Instalar** ao lado de Farm Counter. O contador já vem ligado quando você instala o plugin.
2. Vá a um mapa e olhe a janela do contador, que no começo fica perto do canto superior esquerdo. A linha com a gema laranja são os seus cristais. "17 / 60 (+2)" significa que você tem 17 e conseguiu 2 deles neste mapa.

O plugin procura o número nos mapas, não em uma cidade ou no esconderijo, então ali ele pode faltar. Em um mapa, a linha pode levar cerca de meio minuto para aparecer. A janela se esconde enquanto o mouse está sobre ela.

**Não vê a linha?** Abra **Plugins** e a aba Farm Counter. **Ativado**, no topo dela, precisa estar marcado. Depois confira:

- **Settings** (Configurações): **Show the counter window** (Mostrar a janela do contador) está marcado.
- **Atziri**: **Show Atziri Beacons overlay** (Mostrar overlay dos Sinalizadores de Atziri) está marcado e **Show as separate window** (Mostrar em janela separada) não está. A janela separada é só uma barra, sem o número.
- **Atziri**, em **Live** (Agora), enquanto você está em um mapa: "Current: 17 / 60" (Atual: 17 / 60) significa que funciona. "Beacon counter not visible yet" (O contador de sinalizadores ainda não está visível) significa que o número ainda não foi encontrado. Energize um Vaal Beacon e espere meio minuto; isso pode ajudar. Se o texto não mudar enquanto você está em um mapa, envie ao suporte uma captura de tela da aba **Atziri**.

<a name="farm-counter-beacon-sound"></a>

### Farm Counter: ligar ou desligar o som depois de um Vaal Beacon

O bipe curto que toca em um mapa depois que você conclui um Vaal Beacon (sinalizador Vaal) vem do plugin Farm Counter, não do jogo. Ele toca toda vez que o seu contador de sinalizadores de Atziri sobe.

A partir da versão 1.1.6 do plugin, o som vem desligado quando você instala o plugin. A atualização não muda a sua configuração: se o som já estava ligado, continua ligado até você desligar.

1. Abra **Plugins** e a aba Farm Counter.
2. Nessa aba, abra **Atziri**.
3. Desmarque a caixa **Sound on beacon gain** (Som ao ganhar sinalizador) para desligar o som, ou marque-a para ligar.

Para manter o som, só que mais baixo, deixe a caixa marcada e diminua o **Volume** logo abaixo; **Test** (Testar) toca o som. Os dois só aparecem enquanto a caixa está marcada. O contador de sinalizadores funciona do mesmo jeito sem o som.

<a name="ninja-pricer"></a>

### Ninja Pricer: veja preços estimados

Os preços no jogo vêm deste plugin gratuito. Sem ele você não vê nenhum.

1. Abra **Plugins → Gerenciador de plugins** e clique em **Instalar** ao lado do Ninja Pricer.
2. Na aba dele, abra **Overlay Toggles** (Overlays) e marque onde os preços devem aparecer: **Show prices on dropped items** (Mostrar preços em itens no chão), **Show prices in inventory** (Mostrar preços no inventário), **Show prices in stash** (Mostrar preços no baú), **Ritual**, **NPC shops** (Lojas de NPC), **Reward chests** (Baús de recompensa), **Runeshape**.
3. Escolha a sua liga em **Configuração → Configurações → Preços**.

**Um item não tem preço:**

- O preço mínimo em **Display Settings** (Exibição) esconde itens baratos. Coloque **0** para ver todos.
- Só têm preço os itens que a fonte de preços lista: moedas e materiais parecidos, únicos, gemas não lapidadas e gemas de suporte de linhagem. Gemas de habilidade comuns e itens raros com modificadores próprios não têm.
- Recompensas únicas no Ritual agora têm preços. Se as suas não mostrarem nada, atualize o POEFixer e clique em **Atualizar todos** no Gerenciador de plugins.

**Não é possível:** um total único para o inventário inteiro ou o baú. O plugin dá preço a cada item separadamente.

Uma janela separada de Runeshape compara as recompensas ao lado do jogo. **Runeshape window** (Janela Runeshape), em **Overlay Toggles**, a liga ou desliga. Em uma área sem Runeshapes, ela não tem nada para mostrar.

Um baú de recompensa é um baú que abre uma janela de itens, como War Spoils, em que você pega um deles. Os preços ali precisam do POEFixer 415 ou mais novo e do Ninja Pricer 1.1.0 ou mais novo; ligue ou desligue com **Reward chests** na aba **Overlay Toggles** do plugin.

Escolha uma moeda de exibição e um valor mínimo para reduzir a poluição na tela. O mínimo usa o valor da pilha inteira ou da recompensa. Cada moeda de exibição tem o próprio mínimo; **0** desliga esse mínimo.

A moeda que você usa para exibição não tem etiqueta de preço nos próprios itens. Por exemplo, ao escolher Divine, as etiquetas nos Divine Orbs ficam ocultas.

Os preços são estimativas. Confira o item e os anúncios atuais do comércio antes de tomar uma decisão cara.

<a name="foretold-rewards"></a>

### Foretold Rewards: planeje o Rite of the Nameless

1. Instale o plugin. **Show window** (Mostrar janela) na aba dele vem ligado. Se você fechou a janela, marque de novo: o plugin se lembra disso.
2. No jogo, abra o Atlas e aplique o Head of the King, para que a linha roxa do Rite seja mostrada. A janela só aparece então.
3. Clique em **Find best path** (Encontrar melhor rota) para ver as 100 rotas mais valiosas, a melhor primeiro. Ou passe o mouse sobre um mapa e pressione Ctrl+Alt para torná-lo o início da rota; Esc o libera.
4. Para procurar uma recompensa, digite o nome dela no campo de busca e clique em **Search** (Buscar).
5. Escolha os mapas no jogo na ordem da rota. O plugin não os escolhe por você.

**Não encontra rotas, ou o botão não faz nada:** espere até ele dizer que os preços foram carregados, role o Atlas um pouco para todos os lados para que o jogo o carregue e clique em **Find best path** de novo. Na página **Exclusions** (Exclusões), veja se você excluiu mapas ou biomas. Se você tinha tornado um mapa o início com Ctrl+Alt, libere-o com Esc.

**Por que só 100 rotas?** **Find best path** verifica todas as rotas que consegue montar na parte carregada do Atlas e depois lista as 100 mais valiosas. Pelas estimativas do plugin, nenhuma rota que ficou de fora vale mais que a última da lista. Nenhuma configuração muda esse 100. **Search** é diferente: lista as rotas com a recompensa que você digitou, não só as 100 melhores, então pode mostrar mais. Use-o também para recompensas sem preço, como "+25% Tribute" (Tributo +25%): em **Find best path**, elas contam como 0.

**Ocultar rotas baratas:** não há configuração de valor mínimo. As rotas ficam da melhor para a pior, então as baratas estão no fim.

Uma rota só contém mapas que o jogo deixa você escolher. Se o plugin disser que um número de "branch(es) stop at the edge of the loaded atlas" (ramos param na borda do atlas carregado), afaste o zoom e planeje de novo. São caminhos que foram cortados, então quanto menos, melhor. Os valores são estimativas; um único muito raro tem um valor provisório. O plugin não planeja o primeiro Rite de um personagem. Se os ramos ainda param na borda com o atlas totalmente afastado, eles levam a mapas além da parte explorada, que não podem estar em uma rota.

<a name="ritual-helper"></a>

### Ritual Helper: adie as recompensas que você quer

1. Na aba do plugin, marque os itens que você quer, ou defina um **Minimum value** (Valor mínimo) para que recompensas caras sejam escolhidas sozinhas.
2. No jogo, abra a janela de Favours. As recompensas escolhidas ganham uma moldura.
3. Feche o menu do POEFixer e clique no botão **DEFER** (ADIAR) da janela.

**Uma tecla de atalho em vez do botão: sim.** Defina **Defer hotkey** (Tecla de atalho) em **Clicking** (Cliques), na aba do plugin, por exemplo uma tecla de função ou um botão lateral do mouse. Funciona enquanto a janela de Favours está aberta. Se você não vê essa configuração, atualize o plugin.

**O botão só funciona no segundo clique, ou o plugin diz que o modo de adiamento está desligado ou que o jogo perdeu o foco:** isso era uma falha de versões antigas e foi corrigido a partir da 1.6.7. Clique em **Atualizar todos** no Gerenciador de plugins.

**A ampulheta não foi encontrada:** atualize o plugin primeiro. Se a mensagem continuar, ligue o modo de adiamento no jogo à mão e depois clique em DEFER ou use a sua tecla.

**O plugin diz que nada ou só uma parte foi adiada:** o jogo recusou as outras recompensas. Você não tem Tributo suficiente, chegou ao limite de itens adiados, ou um item é barato demais para ser adiado de novo. Quando falta Tributo, as recompensas mais valiosas são adiadas primeiro.

Ele para quando você clica com o botão direito, pressiona Esc, move o mouse, abre o menu do POEFixer ou quando o jogo perde o foco.

<a name="plugin-list"></a>

### Plugins disponíveis

Todos são gratuitos.

| Plugin | Em que ajuda |
|---|---|
| Amanamu Void Alert | Marca os monstros de abismo de Amanamu (Lightless Well) com um anel, um rótulo e uma seta na borda; a cor mostra se o monstro ainda está na nuvem do vazio |
| Auto My Aim | Move o cursor para o melhor monstro perto de você enquanto você segura uma tecla ou depois de uma alternância, para que as habilidades sejam lançadas nele; usa linha de visão, raridade e prioridade de vida. Ele só mira: você ainda pressiona as suas habilidades. Ele pausa com o menu Esc ou a árvore passiva aberta |
| Belt Toggle On Buff | Tira o seu cinto e o coloca de volta sozinho (por exemplo um Headhunter, para se livrar de um buff roubado de flicker ou walker) quando um monstro Walker morre perto de você ou um novo buff de modificador roubado aparece |
| Buff Overlay | Mostra buffs escolhidos e estados de habilidades como ícones, cargas, tempo restante ou o seu próprio texto em qualquer lugar da tela, com prévia ao vivo e posicionamento ao arrastar |
| Build Planner | Mostra uma build do Path of Building no jogo: os próximos pontos da árvore passiva, o item da build quando você passa o mouse sobre um espaço de equipamento e as habilidades da build com as gemas de suporte; cole um link de build (pobb.in, poe.ninja, Maxroll ou Mobalytics) ou um código do Path of Building e as dicas aparecem na hora. Ele não carrega arquivos de build do Build Planner do próprio jogo. As dicas no equipamento precisam de mouse e teclado, não de um controle |
| Example Plugin | Uma referência para desenvolvedores de plugins; não é necessário para o jogo normal |
| Farm Counter | Registra as corridas de mapa: valor do loot, tempo no mapa, abates, ouro e XP por hora, com histórico ([detalhes](#farm-counter)) |
| Follow Bot | Faz o seu segundo personagem seguir um líder que você informa, contornando paredes e passando por transições e portais; também pode usar habilidades, pegar loot e usar o baú ([detalhes](#follow-bot)) |
| Foretold Rewards | Mostra em cada mapa do Atlas as recompensas com preço que o Rite of the Nameless pode oferecer, para você planejar uma rota ([detalhes](#foretold-rewards)) |
| GGPK Explorer | Uma ferramenta avançada que navega e extrai os arquivos de conteúdo do jogo; não é necessária para o jogo normal |
| Get Back My Zoom | Restaura um zoom de câmera muito mais afastado, remove a névoa do Atlas, revela o mapa inteiro e aumenta o raio de luz; tudo é desfeito quando desligado |
| Ground Effects | Desenha círculos coloridos no tamanho real sobre efeitos de chão perigosos: chão eletrocutado, gelado e em chamas, nuvens cáusticas e as suas próprias regras |
| Ninja Pricer | Mostra preços em itens no chão, itens do inventário e do baú, na loja do Ritual, em lojas de NPCs, em baús de recompensa e em recompensas de Runeshape ([detalhes](#ninja-pricer)) |
| Pick My Loot | Pega do chão os itens que você marcar, ou tudo acima de um preço que você definir, os mais próximos primeiro, usando os preços do POEFixer; pausa com painéis abertos, perto de inimigos, na cidade e no menu |
| Quick Stash | Leva para o seu inventário todos os itens que a caixa de busca do baú destaca: digite na caixa e clique no botão **TAKE** (PEGAR) acima dela. Também coloca a mochila inteira no baú, no vendedor ou na janela de troca abertos com **Transfer** (Transferir). Os dois são botões na tela; não há tecla de atalho para eles |
| Radar | Uma exibição de mapa separada e mais simples de monstros, NPCs, baús, saídas e o mapa caminhável; as configurações principais de mapa estão na aba **Radar** |
| Ritual Helper | Destaca na janela de Favours as recompensas de Ritual que você quer, mostra os preços e as adia todas com um clique ou uma tecla ([detalhes](#ritual-helper)) |
| Sekhema Helper | Pontua cada sala da Trial of the Sekhemas, sugere a melhor rota até o chefe e a marca no mapa; não completa a Trial por você |
| Skill DPS | Mostra o DPS do próprio jogo para cada habilidade nos ícones da sua barra, mais uma lista móvel opcional de todas as habilidades avaliadas, incluindo lacaios |
| Tablet Helper | Destaca Precursor Tablets no seu inventário, baú, baú da guilda e janelas de mercador, coloridas por tipo e filtradas por bônus, valores de rolagem e usos restantes |
| Tablet Reforge | Tira do baú as Precursor Tablets que você escolheu, as reforja três de cada vez na bancada do Forgemaster e guarda os resultados de volta ([detalhes](#tablet-reforge)) |
| Waystone Helper | Marca waystones no seu inventário e baú com selos de contagem de afixos, atributos de mapa e grupos de afixos, bordas coloridas pelas suas próprias regras e um detalhamento ao passar o mouse |
| Where Are You Going | Desenha anéis no chão em volta de monstros raros e únicos, coloridos pela raridade; linhas opcionais mostram para onde cada um está indo |

<table>
<tr><td align="center" valign="top"><b>Buff Overlay</b><br><a href="https://i.imgur.com/Q5siU9Q.png"><img src="https://i.imgur.com/Q5siU9Q.png" alt="Aba do plugin Buff Overlay" width="420"></a></td><td align="center" valign="top"><b>Build Planner</b><br><a href="https://i.imgur.com/Plc3ib2.png"><img src="https://i.imgur.com/Plc3ib2.png" alt="Aba do plugin Build Planner" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ground Effects</b><br><a href="https://i.imgur.com/vP7hqTA.png"><img src="https://i.imgur.com/vP7hqTA.png" alt="Aba do plugin Ground Effects" width="420"></a></td><td align="center" valign="top"><b>Pick My Loot</b><br><a href="https://i.imgur.com/v5AWXdG.png"><img src="https://i.imgur.com/v5AWXdG.png" alt="Aba do plugin Pick My Loot" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ritual Helper</b><br><a href="https://i.imgur.com/R05Gdjw.png"><img src="https://i.imgur.com/R05Gdjw.png" alt="Aba do plugin Ritual Helper" width="420"></a></td><td align="center" valign="top"><b>Sekhema Helper</b><br><a href="https://i.imgur.com/mB121Wf.png"><img src="https://i.imgur.com/mB121Wf.png" alt="Aba do plugin Sekhema Helper" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Skill DPS</b><br><a href="https://i.imgur.com/yVfwf4y.png"><img src="https://i.imgur.com/yVfwf4y.png" alt="Aba do plugin Skill DPS" width="420"></a></td><td align="center" valign="top"><b>Tablet Helper</b><br><a href="https://i.imgur.com/xGzzM6t.png"><img src="https://i.imgur.com/xGzzM6t.png" alt="Aba do plugin Tablet Helper" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Waystone Helper</b><br><a href="https://i.imgur.com/e4FYdJc.png"><img src="https://i.imgur.com/e4FYdJc.png" alt="Aba do plugin Waystone Helper" width="420"></a></td><td></td></tr>
</table>

Os plugins podem mudar entre versões. A aba de cada plugin explica as próprias configurações.

<a name="follow-bot"></a>

### Follow Bot: um segundo personagem que segue

O Follow Bot move o seu segundo personagem com entrada real de teclado e mouse. Ele age somente enquanto a janela do jogo está na frente e o menu do POEFixer está fechado. Use dentro das regras do jogo.

**Dois personagens em um PC: não.** Só a janela da frente recebe a entrada, então o seguidor não consegue rodar em segundo plano ao lado do seu próprio jogo. Ele precisa de um segundo PC ou de uma máquina virtual com a própria cópia do jogo e do POEFixer.

**Funciona agora?** Sim. A versão 1.0.7 do plugin consertou as falhas que vieram com a versão 1.0 do jogo. Se a sua for mais antiga, clique em **Atualizar todos** no Gerenciador de plugins. O que ele ainda não consegue: entrar na arena de um chefe cujo portão se fechou atrás do líder.

1. No jogo, clique em um espaço livre da barra de habilidades e escolha “Mover apenas” (Move only) na lista. A tecla desse espaço agora faz o personagem andar. O bot espera a tecla T, então dê essa tecla ao espaço em Options → Input, ou use outra tecla que não faça mais nada.
2. Instale e ligue o Follow Bot e depois abra a aba dele. Em **General** (Geral), digite o nome do personagem líder e defina a tecla desse espaço como a tecla Move.
3. Fique perto do líder e pressione F8 para iniciar ou parar. A tecla Pause para todas as ações na hora.

A sua própria entrada de mouse ou teclado no jogo o pausa por um momento. Quando ele fica parado, a janela de status dele diz o motivo. Viagens do líder por waypoint e checkpoint não podem ser seguidas. Loot, habilidades, o baú e o renascimento têm páginas próprias na aba. Um botão ou uma tecla que você segura conta enquanto você segura.

<a name="tablet-reforge"></a>

### Tablet Reforge: reforje tablets de uma vez

1. Fique no seu esconderijo com o baú e a bancada do Forgemaster à vista. Feche o inventário e todos os outros painéis do jogo.
2. Esvazie a sua mochila de tudo o que você quer manter com você: quando o ciclo devolve os resultados, ele coloca todos os itens da mochila no baú.
3. Na aba do plugin, escolha as categorias de tablets e os modificadores a manter.
4. Clique em **Start automatic cycle** (Iniciar ciclo automático). Não toque no mouse até terminar. Se o menu do POEFixer estiver dentro do overlay do jogo, feche-o antes de começar; uma janela de menu separada é minimizada sozinha.

Esc o para a qualquer momento. Tablets santificadas nunca são pegas. Se ele parar sozinho, a linha de status informa o motivo; retire as tablets que ficaram na bancada antes de começar de novo.

<a name="settings"></a>
<a name="5-settings"></a>
<a name="1-status"></a>

## Configurações, atualizações e notificações

**Configuração** tem duas páginas: **Configurações** e [Notificações](#notifications).

![Configuração → Configurações com idioma, aparência, desempenho e preços](https://i.imgur.com/y8VzOCZ.png)

As configurações de comércio estão em [Comércio → Configurações](#trade-settings).

<a name="general-settings"></a>

### Configurações gerais e de desempenho

Todas estas estão em **Configuração → Configurações**.

| Configuração | O que faz | Padrão |
|---|---|---|
| **Não procurar o jogo** | O POEFixer nunca procura o jogo. Para PCs que só negociam com os [Pacotes](#packages) | desligado |
| **Seleção manual de processo** | Você mesmo escolhe o jogo na lista. Desligado, o POEFixer usa a janela do jogo que está na frente quando se conecta | desligado |
| **FPS da interface** | Com que frequência o menu e a sobreposição são desenhados, 30-240 | 60 |
| **Hz de consulta do jogo** | Com que frequência o jogo é lido. Mais alto reage mais rápido, mais baixo usa menos processador | 60 |
| **Desenhar o overlay com** | **Automática**, **Placa de vídeo** ou **Processador** ([travamentos em lutas](#help)). Funciona depois de reiniciar | **Automática** |
| **Prioridade de GPU para o overlay** | O Windows desenha a sobreposição primeiro quando o jogo usa a placa de vídeo inteira. Alguns drivers ficam instáveis com isso. Funciona depois de reiniciar | desligado |
| **Mostrar overlay de FPS** | Uma janelinha com o FPS e a taxa de consulta | desligado |
| **Sempre no topo** | Mantém a sobreposição visível quando outra janela está na frente do jogo | desligado |
| **Menu em janela separada** | O menu é uma janela própria ([mais](#separate-menu-window)) | ligado |
| **Modo Streamer** | Esconde as janelas e as notificações do POEFixer de programas de gravação e compartilhamento como OBS ou Discord. Você continua vendo | desligado |
| **Tema** | Oito temas de cores | **Meia-noite** |
| **Escala da fonte** | Tamanho de todo o texto no menu | 1.0 |

<a name="updates"></a>

### Atualizações do programa

Quando há uma atualização disponível, o POEFixer abre uma janela com as mudanças. **Mais tarde** adia uma atualização que não é obrigatória.

1. Clique em **Atualizar** e espere o download.
2. Clique em **Iniciar a nova versão**. O POEFixer salva as suas configurações, fecha e abre de novo na nova versão.

O arquivo antigo do programa é mantido ao lado do novo com o final .bak. Se você fechou a janela, clique na versão amarela na ponta direita da fileira de cima para abri-la de novo.

Com **Atualização obrigatória** não há como pular: aquela versão não pode mais ser usada. Se o download falhar, a janela diz o motivo; clique em **Tentar de novo**. Se falhar de novo, verifique a conexão com a internet, o espaço livre em disco e o antivírus, ou baixe o programa em [poefixer.trade](https://poefixer.trade/download/latest?product=poe2) ([GitHub](https://github.com/POEFixer/PoeFixer/releases/latest/download/PoeFixer.zip)).

<a name="languages"></a>

### Idioma do programa e do jogo

O POEFixer oferece os dez idiomas do Path of Exile 2: inglês, português do Brasil, russo, tailandês, alemão, francês, espanhol, japonês, coreano e chinês tradicional. Escolha o idioma do programa em **Configuração → Configurações → Idioma e aparência**. Se você usava ucraniano ou chinês simplificado antes, o POEFixer mudou para russo ou chinês tradicional e avisou uma vez.

**Uma mensagem diz que `Resources\language\en.json` está ausente ou danificado:** o programa não encontra os arquivos de texto dele. Ele foi iniciado de dentro do arquivo compactado, ou só o .exe foi copiado. Extraia o arquivo inteiro para uma pasta normal e inicie o POEFixer a partir dela. Se o arquivo sumir de novo, adicione essa pasta às exceções do antivírus.

**Pontos de interrogação em vez de letras:** escolha inglês em **Idioma** e coloque **Idioma do jogo** no idioma em que o seu jogo realmente roda. Depois reinicie o POEFixer.

Para adicionar outro idioma, clique no botão redondo **+** ao lado do seletor de idioma, escolha o idioma e para que é a tradução (o programa ou um plugin) e depois solte o seu arquivo de tradução no formulário ou clique para escolhê-lo. O arquivo é um arquivo JSON com as mesmas chaves do inglês, e o formulário mostra onde encontrar esse arquivo. O POEFixer verifica cada texto antes de salvar qualquer coisa e lista o que está faltando ou errado. Esses textos ficam em inglês, e o idioma é adicionado ao final da lista. A fonte é escolhida automaticamente, ou você pode escolher uma instalada no Windows. Idiomas escritos da direita para a esquerda, e escritas com letras unidas como árabe ou hindi, podem ser adicionados, mas não são exibidos corretamente.

**Idioma do jogo** é o idioma em que o seu jogo roda. Os textos do jogo que o POEFixer mostra, como nomes de buffs, conteúdo do Atlas, nomes de habilidades e modificadores, o usam. **Automático** o detecta a partir do jogo, e a linha abaixo mostra o que foi encontrado, por exemplo *Detected: English (from the game's settings file)*. Escolha um idioma você mesmo só se a detecção estiver errada. Os dois idiomas podem ser diferentes: os menus do POEFixer seguem o idioma do programa, e os textos do jogo seguem o idioma do jogo.

<a name="game-data"></a>

### Dados do jogo

Depois que você entra, o POEFixer baixa os dados do jogo que os recursos dele precisam: ícones de mapa e de buff, dados do Atlas e de Runeshape, listas de modificadores e descrições de atributos, textos do jogo no idioma do seu jogo e os dados de compatibilidade do Visual. A primeira inicialização baixa tudo uma vez; as seguintes só verificam mudanças. Todo download é verificado antes de ser instalado.

Uma faixa acima das abas mostra **Verificando os dados do jogo…**, depois **Baixando os dados do jogo** com as partes, o tamanho e a velocidade, depois **Instalando os dados do jogo…**, e desaparece quando termina. Quando os dados do jogo mudam depois, por exemplo após um patch do jogo, o POEFixer os baixa e aplica enquanto roda, sem atualizar nem reiniciar o programa.

Até os dados chegarem, um recurso mostra **Aguardando os dados do jogo**. Se o download falhar, a faixa diz **Não foi possível baixar os dados do jogo** com o motivo e um botão **Tentar de novo**:

- sem conexão com o servidor: verifique a sua conexão com a internet, o firewall ou a VPN e depois clique em **Tentar de novo**.
- os dados baixados falharam na verificação: nada foi instalado; clique em **Tentar de novo**.
- não foi possível gravar os arquivos: verifique o espaço livre em disco, se a pasta do POEFixer permite gravação e se o antivírus não bloqueia o POEFixer.
- o servidor respondeu com um erro: o POEFixer tenta de novo sozinho.

<a name="mtx-changer"></a>

### Veja prévias de MTX localmente

Abra **Visual → MTX Changer** e ligue **Ativar**; passe o mouse sobre o **?** ao lado para uma explicação curta. Abra um MTX na loja do jogo e clique em EQUIP para aplicar a prévia local dele. A linha abaixo da chave mostra o estado, por exemplo **Pronto — use EQUIP no jogo**, **Aguardando os dados do jogo** até os [dados do jogo](#game-data) dele chegarem, ou **Indisponível nesta versão do jogo** quando a versão do jogo não é compatível. O Cursor Pack não tem botão EQUIP: escolha os cursores dele na lista **Cursor**. Essa escolha é temporária, e **Cursor do jogo** volta ao cursor selecionado no jogo. Desligue a opção para restaurar a aparência anterior. Isso não compra cosméticos nem os adiciona à sua conta.

Se uma prévia não funcionar, a linha abaixo da chave diz o que ajuda: por exemplo reiniciar o jogo, abrir o MTX na loja de novo e clicar em EQUIP, ou fechar outra cópia do POE2Fixer que já mostra MTX neste jogo.

**"As prévias de MTX só voltarão a funcionar depois de reiniciar o jogo. Reinicie o jogo."** Normalmente, o jogo em execução ainda guarda uma alteração de uma execução anterior do POEFixer ou de outra ferramenta. Desligar e ligar a chave de novo não ajuda.

1. Feche o jogo por completo. Confira no Gerenciador de Tarefas se ele não está mais lá.
2. Feche outras cópias do POEFixer e outras ferramentas que alteram o jogo ou desenham por cima dele.
3. Inicie o jogo de novo e entre com o seu personagem.

Se a linha continuar, passe o mouse sobre ela e envie ao suporte uma captura de tela com o código da dica, junto com o [log](#logs).

<a name="effect-removal"></a>

### Remova efeitos visuais

Abra **Visual → Ocultar efeitos**. Em **Efeitos a ocultar**, marque os efeitos que você não quer ver e depois ligue **Ativar**. **Habilidades atuais** lista as habilidades do seu personagem e das criaturas dele carregadas no momento; **Todos os efeitos** lista todos os efeitos por categoria, com **Busca** e ordenação pelos cabeçalhos das colunas. As duas listas compartilham uma seleção. **Selecionar tudo** e **Desmarcar tudo** valem para os resultados mostrados com a busca e os filtros atuais; **Limpar seleção** desmarca tudo. Os efeitos são ocultados apenas na sua tela e os arquivos do jogo não são alterados; um efeito que várias habilidades compartilham é ocultado para todos os personagens. A sua seleção é mantida enquanto a opção está desligada. A linha abaixo da chave mostra o estado, como **Pronto**, **Ocultação de efeitos ativa**, **Aguardando os dados do jogo** ou **Indisponível nesta versão do jogo**. Efeitos escolhidos que não existem nesta versão do jogo continuam salvos e são contados em uma nota; os outros continuam ocultos.

![Visual → Ocultar efeitos com a lista de efeitos](https://i.imgur.com/iMyacOf.png)

<a name="burning-ground"></a>

### Remova o chão em chamas, explosões ou um efeito irritante

**Chão em chamas: sim.** Ele pode ser ocultado, também na versão gratuita. O fogo no chão é um efeito à parte. Ocultar a habilidade que o acende (Oil Grenade, Flameblast) não o remove.

1. Abra **Visual → Ocultar efeitos → Todos os efeitos**.
2. Digite `grd_burning` na busca. O chão em chamas comum é a entrada que termina em `grd_zones/grd_burning01.ao`. Marque-a.
3. Ligue **Ativar**.
4. Se algum fogo continuar, marque os outros resultados um por um. Uma habilidade com um efeito da loja (MTX) tem o próprio fogo: a entrada dele tem a categoria **Cosméticos**.

Cuidado: o chão em chamas de monstros e mapas também pode ficar invisível, e ele continua causando dano. O plugin gratuito Ground Effects, em vez disso, desenha um círculo em volta do chão perigoso.

**Qualquer outro efeito, por exemplo um twister ou a explosão de uma habilidade:**

1. Use a habilidade, depois abra **Habilidades atuais** e marque-a. Ou procure o nome dela em inglês em **Todos os efeitos**.
2. Se parte do efeito continuar, ela está guardada com outro nome: marque os resultados relacionados um depois do outro até sumir.

**Corpos de monstros:** não há uma chave que os oculte.

Se a linha abaixo da chave disser **Indisponível nesta versão do jogo**, espere uma atualização do POEFixer. No [Smoother](#smoother), só efeitos de habilidades podem ser escolhidos um a um.

<a name="game-graphics"></a>

### Reduza os gráficos do jogo

Abra **Visual → Jogo**. Em **Predefinição de qualidade**, o controle deslizante oferece seis modos, de **Original** a **Sem imagem**, que oculta o mundo e a interface do jogo; qualquer modo diferente de **Original** liga **Ativar redução gráfica**. Em **Mundo**, **Iluminação e tela** e **Interface**, você também pode escolher um por um: ocultar o mundo ou apenas as partículas, os rastros, os decalques ou o terreno dele, congelar as atualizações de sombra, desativar efeitos de tela ou o anti-aliasing SMAA, ou ocultar a interface do jogo. Desligue **Ativar redução gráfica** para ver os gráficos originais; as suas escolhas são mantidas. O POEFixer continua visível; **Restaurar original** desliga a redução e limpa as escolhas desta aba. As configurações do Windows não são afetadas. O ganho de FPS depende do seu hardware e da cena.

![Visual → Jogo com a Predefinição de qualidade e as opções gráficas](https://i.imgur.com/5W5Juiq.png)

**"Não foi possível aplicar a redução gráfica."** O POEFixer não conseguiu aplicar a alteração dele no jogo em execução. As suas escolhas nesta aba não são a causa. Se a linha sumir depois de alguns segundos, está tudo bem. Se ela continuar:

1. Feche o jogo por completo. Confira no Gerenciador de Tarefas se ele não está mais lá.
2. Feche outras cópias do POEFixer e outras ferramentas que alteram o jogo ou desenham por cima dele.
3. Inicie o jogo de novo e entre com o seu personagem. A linha deve mudar para **A redução gráfica está ativa.**

Se ela ainda continuar, passe o mouse sobre a linha: a dica mostra um código. Envie ao suporte uma captura de tela com esse código, porque o log não o contém. Diga também qual antivírus, quais overlays e quais ferramentas de jogo você usa.

<a name="game-text-editor"></a>

### Edite textos do jogo

Abra **Visual → Editor de texto**, entre **Jogo** e **Outros**, e ligue **Ativar alterações de texto**. Escolha uma categoria como **Todo o texto**, **Modificadores**, **Itens**, **Habilidades**, **Interface**, **Missões e diálogos** ou **Mundo** e depois encontre um texto com **Buscar texto do jogo**, ou use **Adicionar texto exato** para digitá-lo exatamente como o jogo o mostra. Selecione-o e defina **Cor do texto**, **Negrito**, **Itálico**, **Sublinhado**, **Ajuste de tamanho**, **Fonte** ou **Cor do contorno**, ou digite um texto novo em **Substituir texto**; mantenha os marcadores de número, como `{0}`, onde o original os tem. A **Prévia** mostra o conteúdo e a cor; a fonte, o tamanho e o layout do jogo podem ser diferentes. Clique em **Aplicar** para usar as suas alterações; **Descartar rascunho** descarta as alterações que você ainda não aplicou. A busca não diferencia maiúsculas de minúsculas. Os textos são carregados quando você abre a página, o que leva um momento.

Uma edição vale em todos os lugares onde o mesmo texto aparece. **Suas alterações** lista o que você mudou: **Restaurar este texto** remove uma edição e **Redefinir tudo** remove todas. A lista de textos segue o idioma do jogo, e uma edição feita em um idioma do jogo também vale para o mesmo texto em outro; uma edição sem correspondente ali fica pausada. As alterações afetam apenas o que você vê; os arquivos do jogo não são alterados.

![Visual → Editor de texto com a busca de textos do jogo](https://i.imgur.com/3UeiBXQ.png)

<a name="game-others"></a>

### Outros ajustes visuais do jogo

Abra **Visual → Outros**, logo depois de **Editor de texto**. As opções estão agrupadas em **Delirium**, **Atlas**, **Monstros**, **Mapa da área**, **Clima**, **Coleta automática** e **Identificador do jogo**. As chaves visuais abaixo vêm desligadas por padrão e afetam apenas o jogo; as configurações do Windows não mudam.

- **Remover a névoa do Delirium** oculta a névoa durante o Delirium. Se a névoa continuar: confira se essa caixa está marcada e se o seu POEFixer está atualizado. Depois de uma atualização do jogo, esta aba pode ficar desligada até o POEFixer ser compatível com a nova versão do jogo. O outro caminho é o patch **Remover Neblina de Delirium** no [Smoother](#smoother).
- **Silenciar a música do Delirium** silencia apenas a música do Delirium. As outras músicas e os efeitos sonoros continuam tocando.
- **Remover a névoa do Atlas** oculta a névoa do Atlas, mantendo visíveis os pontos dos mapas e a interface. Não mostra o Atlas inteiro: o jogo envia os mapas apenas até uma certa distância ([mais](#atlas-hideouts)).
- **Mostrar barras de vida de todos os monstros** mostra barras para monstros vivos, incluindo aliados e invocações, mantendo as regras de visibilidade do jogo e a distinção entre aliado e inimigo.
- **Revelar o mapa da área** mostra o mapa inteiro da área. As áreas não exploradas aparecem mais escuras. O contorno azul ainda mostra onde você explorou.
- **Remover efeitos climáticos** oculta chuva, neve e efeitos climáticos de atmosfera. A névoa do Delirium tem a própria opção.

Essas opções são independentes das seleções de **Ocultar efeitos** e da predefinição de gráficos de **Jogo**. Desligue opções individuais para parar de aplicá-las a partir desta aba, ou use **Restaurar padrões** para restaurar os padrões desta aba. As suas configurações nas outras abas são preservadas. Se as configurações salvas desta página não puderem ser lidas, todas as opções ficam desligadas até você clicar em **Restaurar padrões**.

<a name="auto-loot"></a>

### Coleta automática: pegue itens automaticamente

Ligue **Coletar itens automaticamente** em **Visual → Outros → Coleta automática**; vem desligado por padrão. O **Raio de coleta** é medido em células da grade do jogo, de 1 a 200, com padrão **100**. Itens ocultados pelo seu filtro de loot nunca são pegos, mesmo quando **Alt** mostra os rótulos deles.

As três configurações seguintes ficam atrás de **Mais opções**.

**Ignorar itens que descartei** vem ligado por padrão. Protege os itens que o seu personagem solta depois que o POEFixer se conectou ao jogo e os observa. Itens que já estavam no chão quando o acompanhamento começa ainda podem ser pegos. Se não for possível distinguir itens iguais, ou se o acompanhamento perder informações, os itens em dúvida são deixados em paz enquanto essa opção está ligada.

Escolha uma tecla de alternância em **Atalhos → Atalhos do Sistema**. Nenhuma tecla vem atribuída por padrão; a alternância funciona apenas durante o jogo, com o menu do POEFixer fechado.

**Tentativas de coleta** define o limite por item, de 1 a 20, com padrão **3**. Se essa quantidade de tentativas for enviada e o item continuar no chão, um aviso de inventário cheio aparece no jogo por 5 segundos. Esse item é ignorado na área atual; a coleta continua para os outros itens. Pegar um item pode fazer o seu personagem andar até ele.

Clique em **Configurar aviso** para manter uma prévia visível enquanto o menu do POEFixer está aberto. Arraste a mensagem para movê-la e use a engrenagem dela para mudar a aparência; essas configurações são salvas. Escolha **Fechar** no menu da engrenagem ou feche o menu do POEFixer para ocultar a prévia. Fechar a prévia não desliga a coleta automática; os avisos normais continuam durando 5 segundos.

Para parar a coleta automática, desmarque **Coletar itens automaticamente** ou pressione a sua tecla de alternância.

<a name="game-identifier"></a>

### Identificador do jogo: um ID de hardware aleatório

**Visual → Outros → Identificador do jogo → Usar ID de hardware aleatório** vem desligado por padrão. Ligado, o jogo lê um valor aleatório em vez do ID de hardware deste PC. Não tem nada a ver com a sua chave do POEFixer.

- O valor é gerado uma vez e salvo. Ele continua o mesmo até você clicar em **Gerar novamente**.
- Um valor novo é usado na próxima vez que o jogo ler o ID dele, por exemplo no próximo login.
- **Copiar** copia o valor salvo.
- Desligar a opção restaura o valor original.

**Muitas vezes ela não funciona.** Precisa bater com a versão exata do jogo, e nós a atualizamos com menos frequência que o resto do programa, então depois da maioria das atualizações do jogo ela não bate. Não conte com ela.

O POEFixer não faz nenhuma promessa sobre o efeito disso em uma conta do jogo. Use por sua conta e risco.

<a name="separate-menu-window"></a>

### Mantenha o menu em uma janela própria

**Configuração → Configurações → Menu em janela separada** vem ligado por padrão: o menu é uma janela normal fora do jogo, por exemplo em um segundo monitor. O radar, as barras de vida, as sobreposições de plugins e as outras sobreposições no jogo continuam sendo desenhados sobre o jogo por conta própria.

- Mova e redimensione a janela do menu como qualquer outra janela. O POEFixer lembra onde você a colocou. Ela sempre abre em um monitor conectado.
- A tecla do menu e o ícone da bandeja mostram e ocultam a janela do menu. Minimizá-la a esconde na bandeja. Fechá-la encerra o POEFixer.
- Para mover uma janela de sobreposição, como o mostrador de luz do Wildwood ou as barras de vitais, clique primeiro na janela do menu e depois arraste a janela de sobreposição. Clicar no jogo encerra isso. Para colocá-la fora do jogo, use o botão de engrenagem dela ([Organize as janelas de informação](#info-windows)).
- Com **Sempre no topo**, a janela do menu fica acima das outras janelas. Enquanto o próprio POEFixer clica no jogo (comércio, login automático), uma janela de menu que esteja sobre o jogo é ocultada e volta depois.
- Um plugin feito para um POEFixer mais antigo pausa a parte dele no jogo (a sobreposição e o que ele faz no jogo) neste modo até você atualizá-lo no **Gerenciador de plugins**.

Desligue a opção para ter o menu dentro da sobreposição do jogo de novo.

<a name="info-windows"></a>

### Organize as janelas de informação

As janelas que mostram informações têm um botão de engrenagem: o contador de FPS, o mostrador de luz do Wildwood, as janelas de runas e de recompensas da Expedição, as barras de vitais e as janelas de plugins atualizados, como Runeshape, Farm Counter ou Skill DPS. A engrenagem fica na barra de título da janela, ou no canto superior direito quando você passa o mouse sobre uma janela sem barra. No jogo, ela aparece enquanto é possível clicar na janela, na maioria dos casos enquanto o menu do POEFixer está aberto.

Clique na engrenagem para:

- **Travar janela**: a janela não pode mais ser movida nem redimensionada até você destravá-la.
- **Modo overlay do jogo**: ligado por padrão. Desligue para tirar a janela do jogo. Ela então fica no topo em qualquer lugar das suas telas, por exemplo em um segundo monitor, com a mesma aparência que no jogo, e você pode arrastá-la a qualquer momento. Ligue de novo para colocar a janela de volta no jogo.
- **Redefinir posição**: coloca a janela de volta no lugar padrão.
- **Fechar**: oculta a janela. Ligue-a de novo com a opção de mostrar dela no menu.

Cada janela lembra a própria posição separadamente no jogo e fora dele, também depois de reiniciar.

<a name="prices"></a>

### Escolha os preços certos

Abra **Configuração → Configurações → Preços**.

1. Em **Liga de preços**, escolha a liga em que você realmente joga.
2. Em **Fonte de preços preferida**, escolha **poe.ninja** ou **poe2scout**. Se ela não responder, o POEFixer tenta a outra para a mesma liga.
3. Confira na linha de status a liga e a fonte carregadas no momento.

**Os preços estão errados ou antigos, ou o status cita outra fonte que não a que você escolheu:** o seu PC não consegue alcançar a fonte de preços, então o POEFixer usa a outra fonte ou os últimos preços que tem. Confira primeiro a liga e depois reinicie o POEFixer. Se continuar, ligue uma VPN ou use outra conexão de internet.

Esses preços são usados em todo lugar: no Ninja Pricer, no Ritual Helper, no Farm Counter, no Foretold Rewards e no radar.

Os preços se atualizam automaticamente, e a lista de ligas também: ligas encerradas saem dela e novas aparecem. Quando uma liga que o programa escolheu para você termina, ele passa para a nova liga do mesmo tipo (de uma liga HC para a nova liga HC), e uma linha abaixo do status cita as duas. Uma liga que você mesmo escolheu continua selecionada e é mostrada como indisponível quando termina: escolha uma atual. Se o status disser em cache ou indisponível, as estimativas podem estar antigas ou faltando.

<a name="notifications"></a>
<a name="13-notifications"></a>

### Receba avisos

Abra **Configuração → Notificações**.

Os avisos de área de trabalho são pop-ups neste PC, também sobre o jogo:

- **Habilitar Notificações de Área de Trabalho** (ligado por padrão) os liga ou desliga.
- **Posição** e **Tempo de Exibição (seg)** (3-30, padrão 10) definem onde e por quanto tempo aparecem; **Habilitar Som** adiciona um som.
- **Mostrar Ícone do Item**, **Mostrar Preço**, **Mostrar Vendedor** e **Mostrar Mods do Item** escolhem o que um aviso de compra contém. Com **Extensão do navegador** não há imagem do item.
- **Notificação de Teste** mostra um agora.
- Um clique em uma notificação abre o POEFixer. Enquanto o próprio programa clica no jogo, as notificações deixam os cliques passar.

Cada pesquisa tem a própria caixa **Ativar notificações** nas [configurações](#search-settings) dela.

Os avisos do Telegram e do Discord precisam de uma licença paga:

1. Clique em **Vincular Discord** ou **Vincular Telegram** e siga os passos.
2. Marque os eventos que você quer: **Problemas no jogo durante o comércio**, **Inventário cheio**, **Aba do baú cheia**, **Atualização disponível**, **Limite de gastos atingido**, **Moeda não encontrada no baú**, **Comércio interrompido** e os da [Casa de Câmbio](#currency-exchange).
3. Clique em **Testar**.

Mensagens que surgem enquanto a conexão com o nosso servidor está fora chegam depois. Se o Windows não conseguir abrir o seu navegador para a vinculação, o programa copia o link: cole-o você mesmo em um navegador.

Se o navegador disser "This Link Was Already Used or Has Expired", a última página foi carregada uma segunda vez ou passaram mais de dez minutos até você confirmar. Se o programa mostrar a sua conta do Discord, está tudo pronto. Senão, clique em **Vincular Discord** de novo. Se disser "Too Many Attempts", espere antes 15 minutos.

Você recebe no Discord mensagens privadas que não quer, por exemplo a cada versão nova? Desmarque aqui esse evento, **Atualização disponível** para versões novas; é salvo na hora e vale para Discord e Telegram. Não clique em **Desvincular Discord** por isso: o cargo Legend e a cor do nome vêm do Discord vinculado e da chave paga, não das mensagens. O programa continua mostrando a própria janela de atualização. As caixas e o Telegram vinculado pertencem à chave. Com uma chave nova, vincule o mesmo Discord a ela: as caixas vêm da sua chave anterior, e o Telegram também se você usar a chave nova no mesmo PC. Em outro PC, ou em um onde também foi usada uma chave com outro Discord, vincule o Telegram de novo.

![Configuração → Notificações com avisos na área de trabalho, Discord, Telegram e eventos](https://i.imgur.com/H4RFiGK.png)

<a name="help"></a>

## Solução de problemas

| Problema | O que fazer |
|---|---|
| Não vejo o menu do POEFixer | Pressione Insert, ou a tecla do menu que você escolheu. Ou clique no ícone do POEFixer ao lado do relógio do Windows. |
| O programa não inicia, fecha logo ou foi apagado | Veja [O programa não inicia](#does-not-start). |
| O POEFixer não encontra o jogo | Veja [O programa não encontra o jogo](#game-not-found). |
| O POEFixer diz que outra cópia já está rodando | Veja [Duas cópias](#second-copy). |
| As minhas configurações sumiram depois de reiniciar | Descompacte o programa em uma pasta comum onde o Windows deixe gravar arquivos e inicie-o ali. |
| Não consigo entrar | Veja [Problemas de login](#sign-in-problems). |
| Um recurso está bloqueado | A página diz o motivo. Veja [Grátis, pago e comércio por pacotes](#free-and-paid). |
| A sobreposição do mapa, as barras de vida ou um plugin não mostram nada | Entre com o seu personagem no PoE 2, ligue o recurso e confira se **Não procurar o jogo** está desligado em **Configuração → Configurações**. Com várias janelas do jogo, escolha a certa em **Seleção manual de processo**. Se ainda não mostrar nada, reinicie o POEFixer. Os Pacotes sozinhos não fornecem as sobreposições na janela do jogo. |
| Uma sobreposição parou de funcionar depois de uma atualização do jogo | Espere: ela volta depois de novos [dados do jogo](#game-data) ou de uma atualização do POEFixer. Deixe o POEFixer aberto ou inicie-o de novo mais tarde. |
| Uma sobreposição de um plugin está errada ou não aparece | Clique em **Atualizar todos** em **Plugins → Gerenciador de plugins**. |
| O radar não mostra Abismos nem caixas-fortes | Veja [O que o radar não consegue mostrar](#radar-limits). |
| A busca do Atlas não acha um mapa ou um Refúgio do Jogador | Veja [Encontre Refúgios do Jogador](#atlas-hideouts). |
| O POEFixer usa muito processador, ou o jogo fica mais lento | Diminua o **FPS da interface** e os **Hz de consulta do jogo** em **Configuração → Configurações** e desligue sobreposições e plugins de que você não precisa. Para mais FPS no jogo, veja [Smoother](#smoother) e [Gráficos do jogo](#game-graphics). |
| A própria sobreposição ou o menu está lento, muito abaixo do **FPS da interface** | O **FPS da interface** é só um limite máximo. Desligue os plugins um por um e observe **Mostrar overlay de FPS**: um deles pode ser a causa. Depois tente a outra opção em **Desenhar o overlay com** e reinicie. |
| Itens são pegos sozinhos | Desligue a [coleta automática](#auto-loot) em **Visual → Outros**, ou o plugin Pick My Loot. |
| A sobreposição trava por alguns segundos em lutas pesadas | Abra **Configuração → Configurações**, coloque **Desenhar o overlay com** em **Processador** e reinicie o POEFixer. Se preferir continuar com a placa de vídeo, ligue **Prioridade de GPU para o overlay** no lugar; alguns drivers de vídeo ficam instáveis com isso. |
| O POEFixer reinicia e diz que o driver de vídeo parou de responder | Com **Desenhar o overlay com** em **Automática**, ele reinicia uma vez, e o processador desenha a sobreposição pelos próximos 7 dias. Se continuar reiniciando, escolha **Processador** em **Configuração → Configurações** e reinicie o POEFixer. Atualize também o driver de vídeo. |
| Um aviso diz que a leitura da memória do jogo está pausada ou aguardando | Deixe o POEFixer aberto: ele continua quando o servidor responder. Depois de um patch do jogo, o servidor pode ainda não ter os dados da nova versão, e o radar, as barras de vida, o AutoPot e o comércio pela janela do jogo esperam por eles. Se o aviso pedir uma atualização, atualize o POEFixer. |
| Um recurso mostra **Aguardando os dados do jogo** | Espere a faixa acima das abas terminar depois de entrar. Se ela mostrar um erro, siga o motivo e clique em **Tentar de novo** ([Dados do jogo](#game-data)). |
| Textos do jogo estão no idioma errado | Confira **Idioma do jogo** em **Configuração → Configurações** ([Idioma do programa e do jogo](#languages)). |
| Uma configuração não pode ser mudada | Pare as pesquisas e compras ativas e tente de novo. |
| A Trade Bridge está desconectada ou não está pronta | Deixe o navegador e o POEFixer abertos, entre no site de comércio e veja o [guia da Bridge](Trade-Bridge-PT#help). |
| O comércio diz que a sessão é inválida ou que o acesso foi negado | Entre no site de comércio novamente. Se usa cookies, [copie valores novos](Trade-Cookies-PT). |
| Uma pesquisa fica em **Vinculando...** | Veja [Uma pesquisa fica em Vinculando](#search-does-not-connect). |
| **Falha de Conexão** ao iniciar uma pesquisa | A janela diz a causa e o que fazer. Na maioria das vezes o site de trade não aceitou a sua sessão: entre no site e copie um [POESESSID novo](Trade-Cookies-PT#copy). Também pode ser que a pesquisa ou a liga não exista mais, que o site esteja fora do ar ou que uma rede o bloqueie. |
| **Cookies necessárias** | Insira o **POESESSID** em **Comércio → Configurações** ([como](Trade-Cookies-PT)). |
| Uma pesquisa mostra uma contagem de limite de requisições, ou **Limite de taxa excedido** | Espere terminar. Reconectar repetidamente não remove o limite. Deixe **Ativar Limite de Taxa** ligado em **Comércio → Configurações**. Um limite só pausa as pesquisas a que se aplica; com **Extensão do navegador**, pausa todas. |
| O personagem viaja, mas nada é comprado | Coloque a moeda no seu inventário, não no baú. Depois siga [Ele viaja toda vez, mas nunca compra](#travels-but-does-not-buy). Muitas vezes outro comprador foi mais rápido: veja [Por que um item não foi comprado](#trade-results). |
| Nenhum item está sendo comprado | Com **Memória (Modo Usuário)**, fique no seu esconderijo ou em uma cidade: as pesquisas pausam nos mapas. Confira a liga, os filtros de preço e de moeda da pesquisa, se o personagem está pronto, a moeda, o ouro, o espaço no inventário e os Registros de comércio. |
| Os Pacotes pedem um código ou um personagem | Responda ao pedido em **Comércio → Configurações**. |
| Os Pacotes param por falta de ouro | Reponha o ouro do personagem e entre de novo. |
| Sem espaço para o item: trade interrompido | Libere espaço no inventário do jogo (ou ligue o **Auto-Armazenar**) e depois clique em **Retomar** em **Comércio → Links**. |
| Uma mensagem diz que o histórico de compras está danificado ou não pôde ser aberto | O comércio continua. Um arquivo danificado é guardado como `trade_logs.db.corrupt` em `Configs\trade`, e um histórico novo começa. Se não pôde ser aberto: feche os programas que o usam, verifique o espaço livre em disco e o antivírus, e inicie o POEFixer de novo. |
| O Auto-Armazenar para | Confira os nomes das abas de destino, o espaço livre, as células protegidas e o acesso ao baú escolhido. |
| Os preços parecem errados | Confira a liga e a fonte carregada em [Preços](#prices) e se o valor é por item ou pela pilha inteira. |

<a name="logs"></a>
<a name="16-logs"></a>
<a name="17-debug-poe-2"></a>

### Logs e como pedir ajuda

Para um problema de compra, abra **Comércio → Links**, depois os registros da pesquisa, e encontre o item. Um registro mostra o que aconteceu e quanto demorou cada etapa. O campo de busca encontra itens por nome, tipo base ou vendedor. **Limpar** nas páginas de estatísticas apaga os próprios registros de comércio, porque as estatísticas são calculadas a partir deles.

![Registro de comércio aberto mostrando as etapas do ciclo de compra e os modificadores do item](https://i.imgur.com/7BAxg09.png)

Para um problema do programa, abra **Logs do Sistema**, o último ícone da fileira de cima:

- Digite no campo de busca para encontrar uma mensagem.
- **Info**, **Avi**, **Err** e **Dbg** mostram ou ocultam mensagens por importância. O botão **Filtros de categoria** escolhe a parte do programa.
- Clique com o botão direito na lista e escolha **Copiar Tudo** para copiar o log inteiro, ou **Copiar Linha** para uma mensagem.
- **Salvar em arquivo** grava as mensagens mostradas no momento em um arquivo na pasta `Logs` e abre essa pasta.
- **Limpar Filtrados** apaga só as mensagens mostradas agora, **Limpar Tudo** apaga todas.
- **Separar janela** mantém o log à vista enquanto você usa outras abas.

A lista começa vazia a cada inicialização do programa, então salve-a antes de fechar o POEFixer.

Envie ao suporte:

1. A versão do programa (ponta direita da fileira de cima).
2. O recurso e, para o comércio, o método de escaneamento e a fonte de dados do comércio.
3. O que você fez, o que esperava e o que aconteceu.
4. A hora do problema e o texto exato da mensagem, de preferência em uma captura de tela.
5. O log, copiado ou salvo logo depois do problema.

Para um problema de login, envie o texto de **Copiar log**, ou uma captura de tela da janela de erro. Para o Atlas, envie um [Relatório do Atlas](#atlas-report).

Clique em **Entrar no Discord** na ponta direita da fileira de cima para falar com o suporte. Nunca envie a sua senha, a sua chave de licença ou os valores dos cookies, e esconda-os nas capturas de tela. Abra a **Depuração** somente se o suporte pedir.

[Voltar ao índice](#contents) · [Todos os idiomas](Home) · [Trade Bridge](Trade-Bridge-PT) · [Cookies de comércio](Trade-Cookies-PT) · [TradeNode](TradeNode-PT)
