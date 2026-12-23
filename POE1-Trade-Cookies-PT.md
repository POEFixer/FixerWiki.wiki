# Cookies de comércio para o POE1Fixer

Esta página é do POE1Fixer, o programa para Path of Exile 1. Para Path of Exile 2, leia [Cookies de comércio para o POE2Fixer](Trade-Cookies-PT): o formulário e o site de comércio lá são diferentes.

[Todos os idiomas](Home) · [Guia do POE1Fixer](POE1Fixer-PT) · [Trade Bridge para o POE1Fixer](POE1-Trade-Bridge-PT)

Os cookies permitem que o POE1Fixer use o seu login no site de comércio. Trate-os como uma senha: nunca os envie a ninguém, nem mesmo ao suporte.

[Preciso deles](#when) · [Copiar](#copy) · [Verificar](#check) · [Reino coreano](#korean-realm) · [Ajuda](#help)

<a id="when"></a>
## Eu preciso de cookies?

| **Comércio → Configurações → Fonte** | Cookies |
|---|---|
| **Extensão do navegador** (o padrão) | Nenhum. A seção fica oculta. Entre no site de comércio pelo navegador. |
| **Integrado (tls-client)** | POESESSID |
| **Agente TLS remoto** | POESESSID |

<a id="copy"></a>
## Copie e insira o POESESSID

1. Pare as suas pesquisas. F12, que abre as ferramentas do navegador abaixo, também é a tecla de parar do POE1Fixer.
2. No POE1Fixer, abra **Comércio → Configurações** e encontre **Cookies de Trade**. Se a seção não aparecer, coloque **Fonte** em **Integrado (tls-client)**.
3. Em **Navegador**, escolha Google Chrome ou Firefox: o navegador de onde você vai copiar.
4. Nesse navegador, abra `https://www.pathofexile.com/trade` e entre com a conta em que você joga.
5. Pressione F12. No Chrome, abra "Application" e depois "Cookies". No Firefox, abra "Storage" e depois "Cookies". Escolha `pathofexile.com`.
6. Encontre `POESESSID` e copie o valor dele, sem o nome.
7. Cole em **POESESSID (obrigatório)**. **Mostrar valor** mostra o que você inseriu.
8. Clique em **Salvar**.

O **cf_clearance (opcional)** só é necessário quando o site continua respondendo com uma verificação do navegador. Ele só funciona junto com o navegador de onde veio, então escolha esse navegador em **Navegador**. Com o **Agente TLS remoto** o campo não aparece: ali ele não é necessário.

**Identidade em uso** é apenas uma informação. Você não pode alterá-la.

Para remover os cookies, limpe os campos e clique em **Salvar**. Não saia da conta no site de comércio depois disso: isso invalida o POESESSID. Fechar o navegador não tem problema.

Os cookies são salvos apenas para este PC e esta conta do Windows. Em outro PC, insira-os novamente.

<a id="check"></a>
## Verifique os cookies

Clique em **Verificar cookies**. Isso salva os campos e consulta o site de comércio.

| Resposta | O que significa |
|---|---|
| "POETOKEN recebido — os cookies são válidos" | Está tudo certo |
| "Sessão confirmada" | Está tudo certo (reino coreano) |
| "POETOKEN não recebido" | Você pode continuar. Se o comércio não funcionar, copie cookies novos. |
| "Sessão inválida ou expirada" | Entre no site de comércio novamente e copie um POESESSID novo |
| "Insira primeiro o POESESSID." | O campo está vazio |

<a id="korean-realm"></a>
## Reino coreano

Isto é só para contas do reino coreano. Tente primeiro apenas o POESESSID. Se a pesquisa ao vivo responder 401:

1. Abra `https://poe.kakaogames.com/trade` no navegador e entre na conta.
2. Pressione F12, abra "Network" e escolha qualquer requisição a esse site.
3. Em "Request Headers", copie o valor inteiro de "Cookie".
4. Cole em **Full Cookie (Korean realm)** e clique em **Salvar**.

Em todos os outros reinos, deixe esse campo vazio.

<a id="help"></a>
## Ajuda

| Problema | O que fazer |
|---|---|
| A seção **Cookies de Trade** não existe | A **Fonte** está em **Extensão do navegador**. Ela não precisa de cookies. |
| "Cookie de sessão obrigatório" | Insira o POESESSID e clique em **Salvar** |
| Uma pesquisa continua em **Vinculando...** ou para com sessão expirada | Entre no site de comércio novamente e copie um POESESSID novo. Sair da conta ou entrar de novo pode encerrar a sessão antiga. |
| HTTP 403 | Passe pela verificação do site no navegador escolhido e depois copie valores novos, incluindo o **cf_clearance (opcional)** |
| "Conta errada" | Os cookies são de uma conta diferente da do jogo. Copie os da conta certa. |
| Os cookies estão certos, mas nada é comprado | Veja [Nada é comprado](POE1Fixer-PT#nothing-is-bought) |
| Você enviou o seu POESESSID a alguém | Saia da conta no site de comércio imediatamente, entre de novo e insira o valor novo |

[Voltar ao guia do POE1Fixer](POE1Fixer-PT) · [Trade Bridge para o POE1Fixer](POE1-Trade-Bridge-PT)
