# Cookies de commerce

[Toutes les langues](Home) · [Guide d’utilisation](wiki_fr) · [Configurer le commerce](wiki_fr#trade)

Les cookies permettent à POEFixer d’utiliser votre connexion au site de commerce. Copiez-les depuis le compte de jeu avec lequel vous allez commercer. Gardez leurs valeurs privées.

[Choisir la configuration](#setup) · [Copier les cookies](#copy) · [Royaume coréen](#korean-realm) · [Aide](#help)

<a id="browser-selection"></a>
<a id="setup"></a>

## Choisir la configuration

| Votre configuration | Quoi saisir |
|---|---|
| **Extension de navigateur** | Aucune copie nécessaire. Connectez-vous au site de commerce dans votre navigateur. Consultez [Trade Bridge](Trade-Bridge-FR). |
| **Intégré (tls-client)** | **POESESSID** et **cf_clearance**, dans **Paramètres → Échange → Cookies de Trade**. |
| **Agent TLS distant** | **POESESSID** sur la même page. Ce mode n’a pas besoin de **cf_clearance**. |
| **TradeNode** | La **POESESSID** du compte dans la rubrique **Trade** du panneau web. Consultez la [configuration TradeNode](wiki_fr#tradenode). |

<a id="how-to-get-them"></a>
<a id="copy"></a>

## Copier et saisir les cookies

1. Arrêtez le commerce actif avant de modifier les cookies du programme de bureau.
2. Pour la source intégrée, sélectionnez **Google Chrome** ou **Firefox** dans **Navigateur**. Copiez les cookies depuis ce même navigateur sur ce PC.
3. Ouvrez le site officiel de commerce de Path of Exile dans le navigateur, connectez-vous et effectuez toute vérification du navigateur.
4. Appuyez sur **F12**. Dans Chrome, ouvrez **Application → Cookies**. Dans Firefox, ouvrez **Storage → Cookies**. Sélectionnez le domaine du site de commerce.
5. Trouvez **POESESSID**, sélectionnez sa **Value** et copiez-la. Collez la valeur dans le champ **POESESSID** de POEFixer. Copiez seulement la valeur, sans le nom du cookie.
6. Pour la source intégrée, recommencez avec **cf_clearance**.
7. Cliquez en dehors du champ. Les changements s’enregistrent automatiquement. Utilisez l’icône en forme d’œil pour vérifier la saisie.

Le formulaire de cookies du programme de bureau n’a pas de bouton **Save** ou **Check cookies**. S’il indique qu’un changement n’a pas été enregistré parce que le commerce est actif, arrêtez le commerce et attendez la confirmation d’enregistrement.

<a id="korean-realm"></a>

## Royaume coréen

Pour la source intégrée, utilisez **Full Cookie (Korean realm)** si le site de commerce coréen refuse POESESSID seul. Dans les outils de développement du navigateur, ouvrez **Network**, sélectionnez une requête vers le site coréen et copiez **Request Headers → Cookie** dans ce champ. Ce champ attend la valeur complète de l’en-tête.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>

## Aide

| Problème | Que faire |
|---|---|
| La rubrique Trade Cookies manque | Vérifiez la source de données. Le mode Browser extension la masque, car vous vous connectez par le navigateur. |
| Le site refuse la session ou affiche **401** | Reconnectez-vous avec le bon compte et copiez une nouvelle POESESSID. |
| Le commerce intégré affiche **403** ou une vérification du navigateur | Ouvrez le site dans le navigateur sélectionné, terminez la vérification et actualisez les cookies. |
| Les cookies sont saisis, mais le commerce ne démarre pas | Vérifiez la [configuration du commerce](wiki_fr#trade) et l’état du compte. Les cookies ne connectent pas votre personnage au jeu. |

[Retour au guide](wiki_fr) · [Trade Bridge](Trade-Bridge-FR) · [Plus d’aide](wiki_fr#help)