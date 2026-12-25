# Cookies de trade

Cette page concerne POE2Fixer, le programme pour Path of Exile 2, et TradeNode. Pour Path of Exile 1, lisez [Cookies de trade pour POE1Fixer](POE1-Trade-Cookies-FR).

[Toutes les langues](Home) · [Guide d'utilisation](wiki_fr) · [Configurer le trade](wiki_fr#trade) · [TradeNode](TradeNode-FR)

Les cookies permettent à POEFixer d'utiliser votre connexion au site de trade. Copiez-les depuis le compte de jeu avec lequel vous ferez du trade. Gardez leurs valeurs secrètes.

[Choisir votre configuration](#setup) · [Copier les cookies](#copy) · [POESESSID de groupe](#group-poesessid) · [Royaume coréen](#korean-realm) · [Aide](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## Choisir votre configuration

| Votre configuration | Quoi saisir |
|---|---|
| **Extension de navigateur** | Rien à copier. Connectez-vous au site de trade dans votre navigateur. Voir [Trade Bridge](Trade-Bridge-FR). |
| **Intégré (tls-client)** | **POESESSID**, sous **Échange → Paramètres → Cookies de Trade**. **Cookies supplémentaires** est facultatif. |
| **Agent TLS distant** | **POESESSID** sur la même page. L'agent n'utilise que le POESESSID. |
| TradeNode | Le **POESESSID** de ce compte dans le panneau web. Voir [POESESSID dans TradeNode](TradeNode-FR#tradenode-poesessid). |

Les groupes de recherches peuvent aussi avoir leur propre POESESSID dans les configurations **Intégré (tls-client)** et **Agent TLS distant** et sur TradeNode. Voir [POESESSID de groupe](#group-poesessid).

<a id="how-to-get-them"></a>
<a id="copy"></a>
## Copier et saisir les cookies

1. Arrêtez le trade en cours avant de changer les cookies du programme.
2. Pour la source de données intégrée, choisissez **Google Chrome** ou **Firefox** dans **Navigateur**. Copiez les cookies de ce même navigateur sur ce PC.
3. Ouvrez le [site de trade officiel de PoE 2](https://pathofexile2.com/trade) dans le navigateur, connectez-vous et effectuez toute vérification du navigateur.
4. Appuyez sur F12. Dans Chrome, ouvrez Application → Cookies. Dans Firefox, ouvrez Stockage → Cookies. Sélectionnez `pathofexile2.com`, pas un autre site de Path of Exile.
5. Trouvez **POESESSID**, sélectionnez sa **Value** (valeur) et copiez-la. Collez la valeur dans le champ **POESESSID** de POEFixer. Copiez seulement la valeur, sans le nom du cookie. Vous pouvez aussi coller toute une ligne Cookie : le programme en extrait le POESESSID. Un texte sans POESESSID complet est refusé, et celui qui est enregistré reste.
6. Si vous avez besoin d'autres cookies, cochez **Cookies supplémentaires** et saisissez-les dans le champ qui apparaît, par exemple `name=value; name2=value2`. Vous pouvez y inclure `cf_clearance` si nécessaire.
7. Cliquez en dehors du champ. Les changements sont enregistrés automatiquement. Utilisez le bouton en forme d'œil pour vérifier ce que vous avez saisi.

Le formulaire des cookies n'a pas de bouton pour enregistrer ni pour vérifier les cookies. S'il dit **Pas encore enregistré : une opération d'échange est en cours. La modification sera appliquée dès qu'elle sera terminée.**, attendez la fin de l'opération de trade ou arrêtez le trade.

Pour un usage normal, laissez **Cookies supplémentaires** décoché : le POESESSID est obligatoire, les cookies en plus sont facultatifs. Décocher conserve le texte enregistré mais cesse de l'utiliser. Si les cookies collés contiennent un POESESSID différent, le champ principal **POESESSID** a la priorité. Les cookies supplémentaires s'appliquent à la session commune du programme ; les groupes avec leur propre POESESSID gardent leurs propres sessions. En mode **Agent TLS distant**, les cookies supplémentaires ne s'appliquent qu'aux requêtes que le programme envoie lui-même ; l'agent n'utilise que le POESESSID.

<a id="group-poesessid"></a>
## POESESSID de groupe

Un groupe de recherches peut utiliser son propre POESESSID, par exemple un compte de trade par groupe. Cela fonctionne avec **Intégré (tls-client)** et **Agent TLS distant**, et sur TradeNode. L'**Extension de navigateur** ne l'utilise pas : elle utilise toujours la session du navigateur dans lequel elle tourne.

1. Copiez le POESESSID du compte que vous voulez pour ce groupe, comme dans [Copier et saisir les cookies](#copy).
2. Dans **Échange → Liens**, appuyez sur le bouton à curseurs du groupe (**Paramètres du groupe**) et collez la valeur dans **POESESSID**. Cliquez en dehors du champ ; il s'enregistre tout seul. Le bouton en forme d'œil montre la valeur ; la gomme (**Effacer**) l'efface.
3. Une clé apparaît dans l'en-tête du groupe.

- Les recherches en direct et la récupération des annonces du groupe utilisent son propre POESESSID. Les achats utilisent toujours le POESESSID commun des **Cookies de Trade**, qui reste obligatoire.
- Avec **Mémoire (Mode Utilisateur)**, le POESESSID du groupe doit être celui du compte qui achète. Le groupe trouve les objets avec son propre POESESSID, mais le voyage vers le vendeur utilise le commun. Si le groupe a un autre compte, le site de trade refuse le voyage avec HTTP 400 "Invalid query", et POEFixer arrête tous les échanges. Effacez le POESESSID du groupe, pour qu'un seul compte cherche et achète. Chercher avec un compte et acheter avec un autre fonctionne avec **Paquets (Snipe par paquets)** : là, le voyage passe par le jeu.
- Les groupes sans POESESSID propre utilisent le commun. 10 groupes au maximum peuvent avoir le leur.
- Quand vous le changez, les recherches en cours du groupe se reconnectent d'elles-mêmes avec la nouvelle valeur, après la fin d'un achat en cours. Déplacer une recherche en cours dans un groupe avec un POESESSID différent la reconnecte de la même façon.
- Si le site de trade refuse le POESESSID propre d'un groupe, seules les recherches qui l'utilisent s'arrêtent (tous les groupes avec ce POESESSID), la clé de leur groupe devient rouge et POEFixer affiche un message. Un groupe dont le POESESSID est le même que le commun compte comme le commun. Avec **Échanges arrêtés** activé dans **Paramètres → Notifications**, le message arrive aussi sur Discord ou Telegram. Copiez un nouveau POESESSID, collez-le dans **Paramètres du groupe**, puis redémarrez le groupe.
- Pour le royaume coréen, tant que **Cookies supplémentaires** est coché et rempli, chaque recherche utilise les cookies communs et le champ du groupe est désactivé.
- Sur TradeNode, l'engrenage d'un groupe (**Group settings**) a le même champ, **POESESSID for this group**. Une clé grise dans l'en-tête du groupe signifie que le groupe a son propre POESESSID ; une clé rouge signifie que le site de trade l'a refusé et que les recherches de ce groupe ont été arrêtées. La section **Notifications** du panneau peut vous le signaler sur Discord, Telegram ou par une notification contextuelle (**A POESESSID was refused**).

<a id="korean-realm"></a>
## Royaume coréen

Pour la source de données intégrée, cochez **Cookies supplémentaires** si le site de trade coréen refuse le POESESSID seul. Dans les outils de développement de votre navigateur, ouvrez Réseau, sélectionnez une requête vers le site de trade coréen et copiez la valeur entière de Request Headers → Cookie dans le champ qui apparaît. Si vous remplissez aussi le champ principal **POESESSID**, sa valeur a la priorité.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## Aide

| Problème | Quoi faire |
|---|---|
| La section Cookies de Trade manque | Vérifiez la source de données. Le mode Extension de navigateur la masque, puisque vous vous connectez par le navigateur. |
| Le site de trade rejette la session ou affiche 401 | Reconnectez-vous avec le bon compte et copiez un nouveau POESESSID. Prenez-le sur `pathofexile2.com`, pas sur un autre site de Path of Exile. Ne vous déconnectez pas ensuite dans le navigateur : cela met fin à la session que vous avez copiée. |
| Une recherche trouve des objets, mais chaque voyage échoue avec HTTP 400 "Invalid query" | Avec **Mémoire (Mode Utilisateur)**, regardez si le groupe de la recherche a le POESESSID d'un autre compte. Si oui, effacez-le dans **Paramètres du groupe**. Sinon, vérifiez que votre personnage est dans la ligue de la recherche et que le POESESSID commun est celui du compte qui joue. Voir [POESESSID de groupe](#group-poesessid). |
| Je dois sans cesse saisir un nouveau POESESSID | Le site de trade met lui-même fin aux sessions, souvent après les mises à jour du jeu. Il n'y a pas de durée fixe. Se déconnecter dans le navigateur y met fin aussi, tout comme le copier depuis www.pathofexile.com au lieu de `pathofexile2.com`. Avec **Extension de navigateur**, il n'y a rien à copier. |
| « POESESSID refused » alors que la recherche affiche **Surveillance** | Le trade de Path of Exile 2 a déménagé sur `pathofexile2.com` : une valeur venant de www.pathofexile.com est refusée. Copiez-en une nouvelle depuis `pathofexile2.com` dans le champ principal (**Cookies de Trade** dans le programme, le compte sur TradeNode) et dans chaque groupe qui a la sienne. Dans le programme, les achats utilisent toujours le champ principal. |
| Les recherches restent sur **Liaison...** | Copiez un nouveau POESESSID. Si cela n'aide pas, voir [Une recherche reste sur Liaison](wiki_fr#search-does-not-connect). |
| La clé d'un groupe est rouge | Le site de trade a refusé le POESESSID de ce groupe. Copiez-en un nouveau pour le compte que ce groupe utilise, collez-le dans **Paramètres du groupe** (dans TradeNode : **Group settings**), puis démarrez le groupe. Voir [POESESSID de groupe](#group-poesessid). |
| Le trade intégré affiche 403 ou une vérification du navigateur | Ouvrez le site dans le navigateur sélectionné, effectuez la vérification et actualisez les cookies. |
| Les cookies sont saisis, mais le trade ne peut pas démarrer | Vérifiez la [configuration du trade](wiki_fr#trade) et l'état du compte. Les cookies ne connectent pas votre personnage au jeu. |

[Retour au guide d'utilisation](wiki_fr) · [Trade Bridge](Trade-Bridge-FR) · [Plus d'aide](wiki_fr#help)
