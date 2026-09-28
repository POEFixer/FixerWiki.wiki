# Trade Bridge (extension de navigateur)

[Toutes les langues](Home) · [Guide d’utilisation](wiki_fr) · [Configurer le commerce](wiki_fr#trade)

L’extension gratuite Trade Bridge utilise votre connexion au site de commerce dans le navigateur pour trouver des objets et contacter les vendeurs. POEFixer effectue les achats. Gardez POEFixer et le navigateur ouverts sur le même ordinateur.

Vous gérez les recherches, les réglages d’achat et les journaux dans POEFixer. Vous n’avez pas à copier de cookies en mode **Extension de navigateur**. Votre licence doit inclure les fonctions de commerce utilisées.

[Installer](#install) · [Connecter](#connect) · [Acheter des objets](#use) · [Agent distant](#remote-agent) · [Aide](#help)

<a id="1-how-it-works"></a>
<a id="2-install-the-extension"></a>
<a id="install"></a>

## Installer l’extension

Choisissez les instructions pour votre navigateur. L’extension est fournie avec POEFixer.

<a id="chrome--edge"></a>
<a id="chrome-edge"></a>

### Chrome ou Edge

1. Dans POEFixer, ouvrez **Paramètres → Échange** et choisissez **Extension de navigateur** sous **Source des données de trade**.
2. Cliquez sur **Installation assistée…**. Les deux dossiers d’extension sont préparés et ce guide s’ouvre.
3. Dans le message de réussite, sous **Chrome / Edge**, cliquez sur **Copy** à côté du chemin affiché. Utilisez ce dossier pour Chrome ou Edge.
4. Ouvrez `chrome://extensions` dans Chrome ou `edge://extensions` dans Edge.
5. Activez **Developer mode**.
6. Cliquez sur **Load unpacked**. Collez le chemin copié et sélectionnez ce dossier.

Pour une installation manuelle, décompressez `Resources\extension\poefixer-extension-chrome.zip` depuis votre dossier POEFixer. À l’étape 5, sélectionnez le dossier extrait contenant `manifest.json`.

Après une mise à jour de POEFixer, cliquez de nouveau sur **Installation assistée…** pour préparer de nouveaux dossiers, puis ouvrez la page des extensions du navigateur et cliquez sur **Reload** pour Trade Bridge. Si vous avez installé depuis un ZIP, extrayez d’abord la nouvelle version.

<a id="firefox"></a>

Décompressez `Resources\extension\poefixer-extension-firefox.zip` depuis votre dossier POEFixer.

### Firefox

Pour une installation manuelle,

1. Dans POEFixer, ouvrez **Paramètres → Échange** et choisissez **Extension de navigateur** sous **Source des données de trade**.
2. Cliquez sur **Installation assistée…**. Les deux dossiers d’extension sont préparés et ce guide s’ouvre.
3. Dans le message de réussite, sous **Firefox**, cliquez sur **Copy** à côté du chemin affiché.
4. Ouvrez `about:debugging#/runtime/this-firefox` dans Firefox.
5. Cliquez sur **Load Temporary Add-on…** et sélectionnez `manifest.json` dans le dossier Firefox copié.
6. Recommencez après chaque redémarrage de Firefox ; les extensions temporaires ne restent pas installées.

Une installation permanente dans Firefox nécessite une extension signée par Mozilla. Le ZIP fourni s’utilise avec les étapes d’installation temporaire ci-dessus.

Après une mise à jour de POEFixer, cliquez de nouveau sur **Installation assistée…**, copiez le nouveau chemin **Firefox**, sélectionnez son `manifest.json`, puis cliquez sur **Reload** pour Trade Bridge. Recommencez après chaque redémarrage de Firefox.
<a id="then-connect"></a>
<a id="connect"></a>

## Se connecter à POEFixer

1. Gardez **Paramètres → Échange → Source des données de trade** sur **Extension de navigateur**.
2. Notez le **Port**. La valeur par défaut est **47362**. Si la passerelle est arrêtée, cliquez sur **Démarrer le pont**.
3. Ouvrez la fenêtre de l’extension dans le navigateur. Entrez le même **Port** et cliquez sur **Save**.
4. Vérifiez qu’elle indique **Host: connected**.
5. Connectez-vous au site de commerce officiel dans ce navigateur avec le compte utilisé pour commercer.

Avec **Memory** ou **WGC**, laissez le jeu ouvert. Avec [Packages](wiki_fr#packages), connectez-vous depuis POEFixer ; le client du jeu peut rester fermé.

<a id="3-use-it"></a>
<a id="use"></a>

## Trouver et acheter des objets

1. Créez une recherche sur le site officiel pour le bon jeu et la bonne ligue. Fixez un prix que vous acceptez de payer, puis copiez l’URL de recherche.
2. Ouvrez **Liens Commerce** dans POEFixer et cliquez sur **+** au-dessus des recherches. Collez l’adresse, entrez un nom et cliquez sur **Suivre URL**.
3. Vérifiez les filtres de monnaies de la recherche et vos [limites de dépenses](wiki_fr#spend-limit).
4. Cliquez sur **Play** pour commencer à acheter les nouvelles annonces correspondantes. Cliquez sur **Stop** pour arrêter cette recherche.

L’extension ouvre un onglet épinglé en arrière-plan pour chaque recherche active. Gardez ces onglets ouverts et restez connecté. Vous n’avez pas à lancer Live Search manuellement dans le navigateur. Consultez l’état de la recherche dans POEFixer pour savoir quand elle est prête.

Si le site de commerce affiche une vérification du navigateur dans l’un de ces onglets épinglés, POEFixer passe l’état de cette recherche à **Cloudflare**, affiche une notification, et l’icône de l’extension affiche **!**. Ouvrez cet onglet épinglé dans le navigateur et effectuez la vérification ; la recherche se connecte ensuite toute seule.

Pour acheter des annonces existantes, arrêtez les recherches en direct et cliquez sur le **panier** de la recherche. Choisissez un nombre d’objets ou **Acheter TOUT ce qui est listé**. Manual Buy et les recherches en direct ne peuvent pas fonctionner ensemble. Consultez les résultats dans **Journaux d'échange**.

<a id="packages-multi-item-seller-batches"></a>
Réglez les options d’achat dans **Paramètres → Échange**. Les mêmes réglages [Auto-Stash](wiki_fr#auto-stash) s’appliquent. En mode Packages, plusieurs objets correspondants d’un même vendeur peuvent être achetés en une visite. Vérifiez tout résultat **Unknown** avant de tenter de racheter cet objet.

<a id="remote-agent"></a>

## Facultatif : Remote TLS agent

C’est une source de données distincte pour les utilisateurs disposant de leur propre hôte Linux. POEFixer doit rester ouvert sur votre PC. Pour commercer avec le PC éteint, consultez [TradeNode](wiki_fr#tradenode).

1. Choisissez **Agent TLS distant** dans **Paramètres → Échange**. Suivez les instructions d’installation affichées sur votre hôte Linux.
2. Sous **Agents TLS distants**, entrez l’hôte dans **Adresse de l'agent**. Utilisez `host` ou `host:port` ; le port par défaut est **47362**. Il doit être accessible à travers les pare-feu de l’hôte et de l’hébergeur.
3. Cliquez sur **Générer**, copiez le **Code d'appairage** et collez ce code complet dans la demande d’association de l’installateur.
4. Entrez votre **POESESSID** sous **Cookies de Trade** sur la même page. Consultez les [cookies de commerce](Trade-Cookies-FR).
5. Cliquez sur **Démarrer le pont** et attendez **Agent connecté**.

<a id="several-agents"></a>

### Plusieurs agents

POEFixer peut utiliser plusieurs agents, un par hôte Linux. Cliquez sur **Ajouter un agent**, puis donnez au nouvel agent sa propre adresse et son propre code d’appairage comme aux étapes 2 et 3. Chaque groupe de recherches choisit son agent sous **Agent** dans ses **Paramètres du groupe** ; les recherches hors groupe et les groupes sans choix utilisent l’**Agent par défaut**.

- Une recherche ne s’exécute que sur un seul agent. Si la même recherche figure dans deux groupes avec des agents différents, la seconde copie affiche **Doublon** et ne s’exécute pas.
- Lorsque plusieurs agents trouvent un objet au même moment, POEFixer achète via le premier ; les autres attendent la fin de cet achat.
- Si un agent est hors ligne, ses recherches affichent **Agent non prêt**. Elles ne sont pas déplacées vers un autre agent.

Une adresse ou une clé d’association modifiée s’applique d’elle-même : seul cet agent se reconnecte. Une nouvelle clé doit aussi être saisie sur l’hôte avec `pfx pair`. Lorsque POEFixer signale un agent obsolète, exécutez `sudo pfx update` sur cet hôte. Un agent sert une seule instance de POEFixer à la fois. Remote TLS agent ne prend pas en charge le royaume coréen.

<a id="5-troubleshooting"></a>
<a id="help"></a>

## Aide

| Ce que vous voyez | Que faire |
|---|---|
| **Host: disconnected** | Gardez POEFixer ouvert, démarrez la passerelle et utilisez le même Port dans l’application et l’extension. |
| Extension connectée, mais achat indisponible | Vérifiez l’état du compte/du jeu et le message dans POEFixer. Avec Packages, terminez la connexion et le choix du personnage. |
| Une recherche ne devient pas prête | Ouvrez son onglet épinglé et vérifiez votre connexion au site. Effectuez toute vérification du navigateur. |
| État **Cloudflare** | Ouvrez l’onglet épinglé de cette recherche dans le navigateur et effectuez la vérification. La recherche se connecte ensuite toute seule. |
| Extension de navigateur obsolète | Mettez POEFixer à jour, puis rechargez l’extension. |
| Port déjà utilisé | Choisissez un autre Port dans POEFixer et l’extension, puis redémarrez la passerelle. |
| L’agent ne se connecte pas | Vérifiez son adresse, son service et les deux pare-feu. Si l’association est refusée, saisissez un nouveau code sur l’hôte. |

[Retour au guide](wiki_fr) · [Cookies de commerce](Trade-Cookies-FR) · [Plus d’aide](wiki_fr#help)
