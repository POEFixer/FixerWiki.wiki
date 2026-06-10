[← Home](Home)

---

# Cookies de Trade

POE2Fixer precisa de dois cookies da sua sessão do navegador `pathofexile.com` para fazer requisições de trade em seu nome:

- `POESESSID` — seu token de sessão autenticada.
- `cf_clearance` — cookie de liberação anti-bot do Cloudflare.

Estes são inseridos manualmente em **Configuration → Settings → Trade Cookies**. Os valores são criptografados em repouso (Windows DPAPI, vinculado à máquina) e mantidos em memória dentro de um `SecureString` que se limpa na saída do app.

## Seleção de navegador

As requisições de trade se passam por um navegador real, e o `cf_clearance` só funciona junto com o navegador exato que o emitiu. **O Google Chrome ou o Firefox precisa estar instalado** — escolha um no seletor *Browser* no topo da seção Trade Cookies e sempre copie os cookies do mesmo navegador neste PC. O POE2Fixer ajusta automaticamente sua identidade de trade à versão instalada do navegador selecionado (cookies de qualquer outro navegador, por exemplo o Edge, não passarão na verificação do site de trade).

## Como obtê-los

1. Instale o Google Chrome ou o Firefox e selecione o mesmo navegador no seletor *Browser*.
2. Abra `https://www.pathofexile.com/trade2/` nesse navegador e faça login. Complete a verificação do Cloudflare se aparecer.
3. Pressione **F12** para abrir o DevTools → aba **Application** (Chrome) ou aba **Storage** (Firefox) → **Cookies** → selecione `pathofexile.com`.
4. Encontre a linha `POESESSID`, dê duplo clique em seu **Value**, pressione **Ctrl+C**.

   *(Screenshot: DevTools mostrando POESESSID destacado)*
5. No POE2Fixer, clique no botão 📋 **Paste** ao lado de *POESESSID* em Settings.
6. Repita para `cf_clearance`, depois pressione **Verificar cookies**.

## Verificação dos cookies

O botão **Verificar cookies** carrega o site de trade com seus cookies e verifica se um `POETOKEN` é emitido:

- **POETOKEN recebido** — os cookies passam totalmente na verificação do site de trade; está tudo pronto.
- **POETOKEN não recebido** — você ainda pode continuar (o token é opcional e o trade funciona sem ele), mas se o trade apresentar problemas, cole cookies novos do navegador selecionado e verifique novamente.

## Quando atualizar

- `POESESSID` expira quando você sai do pathofexile.com no seu navegador, ou após algumas semanas de inatividade. Se o trade parar de funcionar com HTTP 401, atualize ambos os cookies.
- `cf_clearance` expira após ~1 hora sem uso, ou sempre que o Cloudflare decide te desafiar novamente. Se o trade retornar HTTP 403, atualize `cf_clearance`.

## Segurança

- Armazenado como um único blob DPAPI: `Configs/general/cookies.dat`. O arquivo é ilegível em qualquer outra máquina.
- O arquivo `config.json` **não** contém cookies (são separados para evitar vazamento via config em texto plano).
- A UI de Settings não permite copiar valores de volta — a exibição mascarada usa um rótulo não-copiável, não um campo de texto. O botão de revelar mostra o valor no local apenas para verificação.


---

[← Home](Home)
