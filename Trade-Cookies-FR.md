# Cookies de commerce

[Toutes les langues](Home) · [Guide d’utilisation](wiki_fr) · [Configurer le commerce](wiki_fr#trade)

Les cookies permettent à POEFixer d’utiliser votre connexion au site de commerce. Copiez-les depuis le compte de jeu avec lequel vous allez commercer. Gardez leurs valeurs privées.

[Choisir la configuration](#setup) · [Copier les cookies](#copy) · [POESESSID d’un groupe](#group-poesessid) · [Royaume coréen](#korean-realm) · [Aide](#help)

<a id="browser-selection"></a>
<a id="setup"></a>

## Choisir la configuration

| Votre configuration | Quoi saisir |
|---|---|
| **Extension de navigateur** | Aucune copie nécessaire. Connectez-vous au site de commerce dans votre navigateur. Consultez [Trade Bridge](Trade-Bridge-FR). |
| **Intégré (tls-client)** | **POESESSID**, dans **Échange → Paramètres → Cookies de Trade**. **Cookies supplémentaires** est facultatif. |
| **Agent TLS distant** | **POESESSID** sur la même page. L’agent utilise uniquement POESESSID. |
| **TradeNode** | La **POESESSID** du compte dans la rubrique **Trade** du panneau web. Consultez la [configuration TradeNode](wiki_fr#tradenode). |

Les groupes de recherches peuvent aussi avoir leur propre POESESSID avec **Intégré (tls-client)** et **Agent TLS distant**, ainsi que sur TradeNode. Consultez [POESESSID d’un groupe](#group-poesessid).

<a id="how-to-get-them"></a>
<a id="copy"></a>

## Copier et saisir les cookies

1. Arrêtez le commerce actif avant de modifier les cookies de l’application de bureau.
2. Pour la source intégrée, sélectionnez **Google Chrome** ou **Firefox** dans **Navigateur**. Copiez les cookies depuis ce même navigateur sur ce PC.
3. Ouvrez le site officiel de commerce de Path of Exile dans le navigateur, connectez-vous et effectuez toute vérification du navigateur.
4. Appuyez sur **F12**. Dans Chrome, ouvrez **Application → Cookies**. Dans Firefox, ouvrez **Storage → Cookies**. Sélectionnez le domaine du site de commerce.
5. Trouvez **POESESSID**, sélectionnez sa **Value** et copiez-la. Collez la valeur dans le champ **POESESSID** de POEFixer. Copiez seulement la valeur, sans le nom du cookie.
6. Si nécessaire, cochez **Cookies supplémentaires** et saisissez les cookies dans le champ qui apparaît, par exemple `name=value; name2=value2`. Vous pouvez y ajouter `cf_clearance` si nécessaire.
7. Cliquez en dehors du champ. Les changements s’enregistrent automatiquement. Utilisez l’icône en forme d’œil pour vérifier la saisie.

Le formulaire de cookies de l’application de bureau n’a pas de bouton **Save** ou **Check cookies**. S’il indique qu’un changement n’a pas été enregistré parce que le commerce est actif, arrêtez le commerce et attendez la confirmation d’enregistrement.

Pour un usage normal, laissez **Cookies supplémentaires** décoché : POESESSID est nécessaire, les autres cookies sont facultatifs. Décocher conserve le texte enregistré sans l’utiliser. Si les cookies collés contiennent une autre POESESSID, le champ principal **POESESSID** est prioritaire. Les cookies supplémentaires s’appliquent à la session commune de l’application ; les groupes ayant leur propre POESESSID gardent leurs propres sessions. En mode **Agent TLS distant**, les cookies supplémentaires s’appliquent uniquement aux requêtes envoyées par l’application elle-même ; l’agent utilise uniquement POESESSID.

<a id="group-poesessid"></a>

## POESESSID d’un groupe

Un groupe de recherches peut utiliser sa propre POESESSID, par exemple un compte de commerce par groupe. Cela fonctionne avec **Intégré (tls-client)** et **Agent TLS distant**, ainsi que sur TradeNode. L’**Extension de navigateur** ne l’utilise pas : elle utilise toujours la session du navigateur dans lequel elle s’exécute.

1. Copiez la POESESSID du compte que vous voulez pour ce groupe, comme dans [Copier et saisir les cookies](#copy).
2. Dans **Échange → Liens**, cliquez sur le bouton à curseurs du groupe (**Paramètres du groupe**) et collez la valeur dans **POESESSID**. Cliquez en dehors du champ ; elle s’enregistre toute seule. L’icône en forme d’œil affiche la valeur, la gomme (**Effacer**) l’efface.
3. Une clé apparaît dans l’en-tête du groupe.

- Les recherches en direct et le chargement des annonces du groupe utilisent sa propre POESESSID. Les achats utilisent toujours la POESESSID commune de **Cookies de Trade**, qui reste nécessaire.
- Les groupes sans POESESSID propre utilisent la commune. Au plus 10 groupes peuvent avoir la leur.
- Quand vous la modifiez, les recherches en cours du groupe se reconnectent d’elles-mêmes avec la nouvelle valeur, une fois l’achat en cours terminé. Une recherche en cours déplacée vers un groupe qui a une autre POESESSID se reconnecte de la même façon.
- Si le site de commerce refuse la POESESSID propre d’un groupe, seules les recherches qui l’utilisent s’arrêtent (dans chaque groupe qui a cette POESESSID), la clé de leur groupe devient rouge et POEFixer affiche un message. Un groupe dont la POESESSID est identique à la commune compte comme la commune. Si **Échange arrêté** est activé dans **Paramètres → Notifications**, le message arrive aussi sur Discord ou Telegram. Copiez une nouvelle POESESSID, collez-la dans **Paramètres du groupe**, puis relancez le groupe.
- Dans le royaume coréen, tant que **Cookies supplémentaires** est coché et renseigné, toutes les recherches utilisent les cookies communs et le champ du groupe est désactivé.
- Sur TradeNode, la roue dentée d’un groupe (**Group settings**) contient le même champ, **POESESSID for this group**. Une clé grise dans l’en-tête du groupe indique qu’il a sa propre POESESSID ; une clé rouge, que le site de commerce l’a refusée et que les recherches de ce groupe ont été arrêtées. La rubrique **Notifications** du panneau peut vous en avertir sur Discord, Telegram ou par une fenêtre contextuelle (**Group POESESSID refused**).

<a id="korean-realm"></a>

## Royaume coréen

Pour la source intégrée, cochez **Cookies supplémentaires** si le site de commerce coréen refuse POESESSID seul. Dans les outils de développement du navigateur, ouvrez **Network**, sélectionnez une requête vers le site coréen et copiez la valeur complète de **Request Headers → Cookie** dans le champ qui apparaît. Si vous remplissez aussi le champ principal **POESESSID**, sa valeur est prioritaire.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>

## Aide

| Problème | Que faire |
|---|---|
| La rubrique Trade Cookies manque | Vérifiez la source de données. Le mode Browser extension la masque, car vous vous connectez par le navigateur. |
| Le site refuse la session ou affiche **401** | Reconnectez-vous avec le bon compte et copiez une nouvelle POESESSID. |
| La clé d’un groupe est rouge | Le site de commerce a refusé la POESESSID de ce groupe. Copiez-en une nouvelle pour le compte qu’utilise ce groupe, collez-la dans **Paramètres du groupe**, puis lancez le groupe. Consultez [POESESSID d’un groupe](#group-poesessid). |
| Le commerce intégré affiche **403** ou une vérification du navigateur | Ouvrez le site dans le navigateur sélectionné, terminez la vérification et actualisez les cookies. |
| Les cookies sont saisis, mais le commerce ne démarre pas | Vérifiez la [configuration du commerce](wiki_fr#trade) et l’état du compte. Les cookies ne connectent pas votre personnage au jeu. |

[Retour au guide](wiki_fr) · [Trade Bridge](Trade-Bridge-FR) · [Plus d’aide](wiki_fr#help)