# Cookies de trade pour POE1Fixer

Cette page concerne POE1Fixer, le programme pour Path of Exile 1. Pour Path of Exile 2, lisez [Cookies de trade pour POE2Fixer](Trade-Cookies-FR) : le formulaire et le site de trade y sont différents.

[Toutes les langues](Home) · [Guide de POE1Fixer](POE1Fixer-FR) · [Trade Bridge pour POE1Fixer](POE1-Trade-Bridge-FR)

Les cookies permettent à POE1Fixer d'utiliser votre connexion au site de trade. Traitez-les comme un mot de passe : ne les envoyez à personne, pas même au support.

[En ai-je besoin](#when) · [Copier](#copy) · [Vérifier](#check) · [Royaume coréen](#korean-realm) · [Aide](#help)

<a id="when"></a>
## Ai-je besoin de cookies ?

| **Échange → Paramètres → Source** | Cookies |
|---|---|
| **Extension de navigateur** (par défaut) | Aucun. La section est masquée. Connectez-vous au site de trade dans le navigateur. |
| **Intégré (tls-client)** | POESESSID |
| **Agent TLS distant** | POESESSID |

<a id="copy"></a>
## Copier et saisir le POESESSID

1. Arrêtez vos recherches. F12, qui ouvre ci-dessous les outils du navigateur, est aussi la touche d'arrêt de POE1Fixer.
2. Dans POE1Fixer, ouvrez **Échange → Paramètres** et trouvez **Cookies de Trade**. S'il manque, réglez **Source** sur **Intégré (tls-client)**.
3. Sous **Navigateur**, choisissez Google Chrome ou Firefox : le navigateur depuis lequel vous copiez.
4. Dans ce navigateur, ouvrez `https://www.pathofexile.com/trade` et connectez-vous avec le compte sur lequel vous jouez.
5. Appuyez sur F12. Dans Chrome, ouvrez « Application », puis « Cookies ». Dans Firefox, ouvrez « Stockage », puis « Cookies ». Choisissez `pathofexile.com`.
6. Trouvez `POESESSID` et copiez sa valeur, sans le nom.
7. Collez-la dans **POESESSID (obligatoire)**. **Afficher la valeur** montre ce que vous avez saisi.
8. Appuyez sur **Enregistrer**.

**cf_clearance (facultatif)** n'est nécessaire que quand le site continue de répondre par une vérification du navigateur. Il ne fonctionne qu'avec le navigateur d'où il vient : choisissez donc ce navigateur sous **Navigateur**. Avec **Agent TLS distant**, le champ n'est pas affiché : il n'y est pas nécessaire.

**Identité utilisée** n'est qu'une information. Vous ne pouvez pas la changer.

Pour supprimer les cookies, videz les champs et appuyez sur **Enregistrer**. Ne vous déconnectez pas ensuite sur le site de trade : cela rend le POESESSID invalide. Fermer le navigateur ne pose pas de problème.

Les cookies sont enregistrés pour ce PC et ce compte Windows uniquement. Sur un autre PC, saisissez-les à nouveau.

<a id="check"></a>
## Vérifier les cookies

Appuyez sur **Vérifier les cookies**. Cela enregistre les champs et interroge le site de trade.

| Réponse | Ce que cela signifie |
|---|---|
| « POETOKEN reçu — les cookies sont valides » | Tout va bien |
| « Session confirmée » | Tout va bien (royaume coréen) |
| « POETOKEN non reçu » | Vous pouvez continuer. Si le trade ne fonctionne pas, copiez de nouveaux cookies. |
| « Session invalide ou expirée » | Reconnectez-vous au site de trade et copiez un nouveau POESESSID |
| « Saisissez d’abord POESESSID. » | Le champ est vide |

<a id="korean-realm"></a>
## Royaume coréen

Ceci ne concerne que les comptes du royaume coréen. Essayez d'abord le POESESSID seul. Si la recherche en direct répond 401 :

1. Ouvrez `https://poe.kakaogames.com/trade` dans le navigateur et connectez-vous.
2. Appuyez sur F12, ouvrez « Réseau » et choisissez n'importe quelle requête vers ce site.
3. Sous « Request Headers » (en-têtes de la requête), copiez la valeur entière de « Cookie ».
4. Collez-la dans **Full Cookie (Korean realm)** et appuyez sur **Enregistrer**.

Pour tous les autres royaumes, laissez ce champ vide.

<a id="help"></a>
## Aide

| Problème | Quoi faire |
|---|---|
| Il n'y a pas de section **Cookies de Trade** | La **Source** est **Extension de navigateur**. Elle n'a pas besoin de cookies. |
| « Cookie de session requis » | Saisissez le POESESSID et appuyez sur **Enregistrer** |
| Une recherche reste sur **Liaison...**, ou s'arrête avec une session expirée | Reconnectez-vous au site de trade et copiez un nouveau POESESSID. Une déconnexion ou une nouvelle connexion peut mettre fin à l'ancienne session. |
| HTTP 403 | Passez la vérification du navigateur du site dans le navigateur choisi, puis copiez des valeurs neuves, **cf_clearance (facultatif)** compris |
| « Mauvais compte » | Les cookies appartiennent à un autre compte que le jeu. Copiez-les depuis le bon. |
| Les cookies sont bons, mais rien n'est acheté | Voir [Rien n'est acheté](POE1Fixer-FR#nothing-is-bought) |
| Vous avez envoyé votre POESESSID à quelqu'un | Déconnectez-vous tout de suite sur le site de trade, reconnectez-vous et saisissez la nouvelle valeur |

[Retour au guide de POE1Fixer](POE1Fixer-FR) · [Trade Bridge pour POE1Fixer](POE1-Trade-Bridge-FR)
