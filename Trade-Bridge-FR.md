# Trade Bridge (extension de navigateur)

Cette page concerne POE2Fixer, le programme pour Path of Exile 2. Pour Path of Exile 1, lisez [Trade Bridge pour POE1Fixer](POE1-Trade-Bridge-FR).

[Toutes les langues](Home) · [Guide d'utilisation](wiki_fr) · [Configurer le trade](wiki_fr#trade) · [TradeNode](TradeNode-FR)

L'extension gratuite Trade Bridge utilise votre connexion au site de trade dans le navigateur pour trouver des objets et contacter les vendeurs. C'est POEFixer qui s'occupe des achats. Gardez POEFixer et le navigateur ouverts sur le même ordinateur.

Vous gérez les recherches, les réglages d'achat et les journaux dans POEFixer. Vous n'avez pas à copier de cookies en mode **Extension de navigateur**. Votre licence doit inclure les fonctions de trade que vous utilisez.

[Installer](#install) · [Connecter](#connect) · [Acheter des objets](#use) · [Agent distant](#remote-agent) · [Aide](#help)

<a id="1-how-it-works"></a>
<a id="2-install-the-extension"></a>
<a id="install"></a>
## Installer l'extension

Choisissez les instructions correspondant à votre navigateur. L'extension est fournie avec POEFixer. Elle n'est pas dans le Chrome Web Store ni dans la boutique de modules complémentaires de Firefox. Chrome, Edge et Firefox sont pris en charge.

<a id="install-by-hand"></a>
### Le bouton ne fait rien : installez-la à la main

**Installation assistée…** se trouve dans **Échange → Paramètres** à côté de **Source des données de trade**, et seulement tant que **Extension de navigateur** y est choisi. Ce bouton n'installe rien tout seul : il prépare les dossiers et ouvre ce guide. Les dernières étapes se font dans le navigateur. Cela prend un moment. En cas d'échec, l'extension que vous avez déjà reste telle quelle.

Si rien ne se passe ou s'il signale une erreur, vous n'avez pas besoin du bouton :

1. Ouvrez le dossier de POEFixer, puis `Resources\extension`.
2. Décompressez `poefixer-extension-chrome.zip` pour Chrome ou Edge, `poefixer-extension-firefox.zip` pour Firefox. Décompressez-le dans un dossier que vous garderez : le navigateur charge l'extension depuis ce dossier.
3. Chrome ou Edge : ouvrez `chrome://extensions` ou `edge://extensions`, activez **Developer mode** (mode développeur), cliquez sur **Load unpacked** (charger l'extension non empaquetée) et choisissez le dossier décompressé contenant le fichier `manifest.json`.
4. Firefox : suivez [ces étapes](#firefox) à partir de l'étape 4.

Si les fichiers ZIP manquent, décompressez à nouveau tout le téléchargement de POEFixer dans un dossier normal.

<a id="chrome--edge"></a>
<a id="chrome-edge"></a>
### Chrome ou Edge

1. Dans POEFixer, ouvrez **Échange → Paramètres** et choisissez **Extension de navigateur** sous **Source des données de trade**.
2. Cliquez sur **Installation assistée…**. Les deux dossiers d'extension sont préparés et ce guide s'ouvre.
3. Dans le message de réussite, sous **Chrome / Edge**, cliquez sur **Copier** à côté du chemin du dossier affiché. Utilisez ce dossier pour Chrome ou Edge.
4. Ouvrez `chrome://extensions` dans Chrome ou `edge://extensions` dans Edge.
5. Activez **Developer mode**.
6. Cliquez sur **Load unpacked**. Collez le chemin copié et sélectionnez ce dossier.

Pour une installation manuelle, décompressez `Resources\extension\poefixer-extension-chrome.zip` depuis votre dossier POEFixer. À l'étape 6, sélectionnez le dossier extrait contenant `manifest.json`.

Après une mise à jour de POEFixer qui apporte une nouvelle extension, installez-la à nouveau : cliquez sur **Installation assistée…** pour préparer des dossiers neufs, puis ouvrez la page des extensions du navigateur et cliquez sur **Reload** (actualiser) pour Trade Bridge. POEFixer refuse une extension plus ancienne et le dit. Si vous avez installé depuis un ZIP, extrayez d'abord la nouvelle copie.

<a id="firefox"></a>
### Firefox

Pour une installation manuelle, décompressez `Resources\extension\poefixer-extension-firefox.zip` depuis votre dossier POEFixer.

1. Dans POEFixer, ouvrez **Échange → Paramètres** et choisissez **Extension de navigateur** sous **Source des données de trade**.
2. Cliquez sur **Installation assistée…**. Les deux dossiers d'extension sont préparés et ce guide s'ouvre.
3. Dans le message de réussite, sous **Firefox**, cliquez sur **Copier** à côté du chemin du dossier affiché.
4. Ouvrez `about:debugging#/runtime/this-firefox` dans Firefox.
5. Cliquez sur **Load Temporary Add-on…** (charger un module complémentaire temporaire) et sélectionnez `manifest.json` dans le dossier Firefox copié.
6. Recommencez après chaque redémarrage de Firefox ; les modules temporaires ne restent pas installés.

Une installation permanente dans Firefox nécessite une extension signée par Mozilla. Le ZIP fourni s'utilise avec les étapes d'installation temporaire ci-dessus.

Après une mise à jour de POEFixer, cliquez à nouveau sur **Installation assistée…**, copiez le nouveau chemin **Firefox**, sélectionnez son `manifest.json`, puis cliquez sur **Reload** pour Trade Bridge. Recommencez après chaque redémarrage de Firefox.

<a id="then-connect"></a>
<a id="connect"></a>
## Se connecter à POEFixer

1. Laissez **Échange → Paramètres → Source des données de trade** sur **Extension de navigateur**.
2. Notez le **Port**. La valeur par défaut est **47362**. Si le pont est arrêté, cliquez sur **Démarrer le pont**. Pour changer le port, arrêtez d'abord le pont. Le nombre doit être compris entre 1024 et 65535.
3. Ouvrez la fenêtre de l'extension dans votre navigateur. Saisissez le même **Port** et cliquez sur **Save**.
4. Vérifiez que la fenêtre affiche **Host: connected**. Sinon, le pont est arrêté ou les ports diffèrent.
5. Connectez-vous au site de trade officiel dans ce navigateur avec le compte sur lequel vous ferez du trade.

Pour **Mémoire (Mode Utilisateur)**, laissez le jeu tourner et restez dans votre repaire ou une ville : les recherches se mettent en pause dans les cartes. Pour [Packages](wiki_fr#packages), connectez-vous depuis POEFixer ; le client du jeu peut rester fermé.

<a id="3-use-it"></a>
<a id="use"></a>
## Trouver et acheter des objets

1. Créez une recherche sur le site de trade officiel pour le bon jeu et la bonne ligue. Fixez un prix que vous êtes prêt à payer, puis copiez l'adresse (URL) de la recherche.
2. Ouvrez **Échange → Liens** dans POEFixer et cliquez sur **+** au-dessus des recherches. Collez l'adresse, saisissez un nom et appuyez sur **Suivre URL**.
3. Vérifiez les filtres de monnaie du lien et vos [limites de dépenses](wiki_fr#spend-limit).
4. Appuyez sur le bouton de lecture du lien pour commencer à acheter les nouvelles annonces correspondantes. Appuyez à nouveau dessus pour arrêter cette recherche.

L'extension ouvre un onglet épinglé à l'arrière-plan pour chaque recherche active. Laissez ces onglets ouverts et restez connecté. Vous n'avez pas besoin de lancer la recherche en direct à la main dans le navigateur. Vérifiez l'état de la recherche dans POEFixer pour voir quand elle est prête. Vous pouvez aussi vous connecter au site dans un tel onglet : l'extension ne vous interrompt pas.

Si le site de trade affiche une vérification du navigateur dans l'un de ces onglets épinglés, POEFixer met l'état de cette recherche sur **Cloudflare**, affiche une notification, et l'icône de l'extension montre **!**. Appuyez sur **Afficher l'onglet** dans l'avis, ou sur **Show tab** dans la fenêtre de l'extension, pour ouvrir cet onglet. Effectuez-y la vérification ; la recherche se connecte alors d'elle-même.

Pour acheter des annonces existantes, arrêtez les recherches en direct et cliquez sur le chariot du lien. Saisissez un nombre d'objets et appuyez sur **Acheter une quantité spécifique**, ou appuyez sur **Acheter TOUT ce qui est listé**. L'Achat manuel et les recherches en direct ne peuvent pas fonctionner en même temps. Consultez les résultats dans les **Journaux d'échange**. Un achat manuel se termine quand POEFixer se ferme ou perd la connexion avec le navigateur : relancez-le. S'il n'a rien acheté, le journal de la recherche dit pourquoi.

Avec **Mémoire (Mode Utilisateur)**, un achat manuel de 10 objets fait environ 12 requêtes au site de trade. L'extension ne les ralentit pas à l'avance, même quand **Activer la limitation de débit** est activé. **Acheter TOUT ce qui est listé**, ou un nombre de 0, relance la recherche sans cesse jusqu'à ce que vous annuliez l'achat. Si vous atteignez souvent la limite du site, voir [comment faire moins de requêtes](wiki_fr#live-search-and-manual-buy).

<a id="packages-multi-item-seller-batches"></a>

Gardez les options d'achat dans **Échange → Paramètres**. Les mêmes réglages de [rangement automatique](wiki_fr#auto-stash) s'appliquent. En mode Packages, plusieurs objets correspondants d'un même vendeur peuvent être achetés pendant une seule visite. Vérifiez tout résultat affiché comme **Unknown** (inconnu) avant d'essayer d'acheter à nouveau cet objet.

<a id="remote-agent"></a>
## Facultatif : Agent TLS distant

C'est une source de données à part pour les utilisateurs qui ont leur propre serveur Linux. L'agent ne fait que parler au site de trade pour vous. Ce n'est pas le programme et il n'achète pas : POEFixer doit rester en marche sur votre PC. Pour faire du trade avec votre PC éteint, voir [TradeNode](TradeNode-FR). Vous n'avez pas besoin d'un agent pour faire du trade.

1. Choisissez **Agent TLS distant** dans **Échange → Paramètres**. Suivez sur votre serveur Linux les instructions d'installation qui y sont affichées.
2. Sous **Agents TLS distants**, saisissez le serveur dans **Adresse de l'agent**. Utilisez `host` ou `host:port` ; le port par défaut est **47362**. Ce port doit être accessible à travers les pare-feu du serveur et de l'hébergeur. Écrivez une adresse IPv6 avec un port sous la forme `[address]:port`.
3. Appuyez sur **Générer**, copiez le **Code d'appairage** et collez ce code en entier dans l'invite d'appairage de l'installateur.
4. Saisissez votre **POESESSID** sous **Cookies de Trade** sur la même page. Voir [Cookies de trade](Trade-Cookies-FR).
5. Cliquez sur **Démarrer le pont** et attendez que l'agent affiche **Connecté** dans la liste.

<a id="several-agents"></a>
### Plusieurs agents

POEFixer peut utiliser plusieurs agents, un par serveur Linux. Appuyez sur **Ajouter un agent**, puis donnez au nouvel agent sa propre adresse et son code d'appairage, comme aux étapes 2 et 3. Chaque groupe de recherches choisit son agent sous **Agent** dans ses **Paramètres du groupe** ; les recherches sans groupe et les groupes sans choix tournent sur l'**Agent par défaut**.

- Une recherche tourne sur un seul agent. Si la même recherche est dans deux groupes avec des agents différents, la seconde copie affiche **Doublon** et ne tourne pas.
- Quand plusieurs agents trouvent un objet au même instant, POEFixer achète à partir du premier ; les autres attendent la fin de cet achat.
- Si un agent est hors ligne, ses recherches affichent **Agent non prêt**. Elles ne sont pas déplacées vers un autre agent.
- **Retirer** supprime un agent : appuyez deux fois.

Une adresse ou une clé d'appairage modifiée s'applique toute seule : seul cet agent se reconnecte. Une nouvelle clé d'appairage doit aussi être saisie sur le serveur avec `pfx pair`. Quand POEFixer dit qu'un agent est périmé, lancez `sudo pfx update` sur ce serveur. Un agent sert une seule instance de POEFixer à la fois. L'Agent TLS distant ne prend pas en charge le royaume coréen.

<a id="5-troubleshooting"></a>
<a id="help"></a>
## Aide

| Ce que vous voyez | Quoi faire |
|---|---|
| **Host: disconnected** | Laissez POEFixer ouvert, démarrez le pont et mettez le même Port dans le programme et dans la fenêtre de l'extension. |
| L'extension est connectée, mais l'achat n'est pas disponible | Vérifiez l'état de votre compte et du jeu et le message dans POEFixer. Pour Packages, terminez la connexion et le choix du personnage. |
| Une recherche ne devient pas prête, ou reste sur **Liaison...** | Ouvrez son onglet épinglé et vérifiez que le site de trade est connecté. Effectuez toute vérification du navigateur. Si vous venez de mettre POEFixer à jour, mettez aussi l'extension à jour. Si une recherche en direct ne fonctionne pas non plus dans le navigateur, le site de trade a un problème : réessayez plus tard. |
| État **Cloudflare** | Appuyez sur **Afficher l'onglet** dans l'avis ou sur **Show tab** dans la fenêtre de l'extension, ou ouvrez vous-même l'onglet épinglé de cette recherche, et effectuez la vérification. La recherche se connecte alors d'elle-même. |
| **Extension Trade Bridge obsolète** | L'achat est désactivé jusqu'à ce que vous mettiez l'extension à jour. Appuyez sur **Installation assistée…** dans **Échange → Paramètres**, puis ouvrez la page des extensions du navigateur et cliquez sur **Reload** pour Trade Bridge ([Chrome ou Edge](#chrome-edge), [Firefox](#firefox)). La version actuelle de l'extension est la 1.5.3 ; le navigateur affiche la version sur sa page des extensions. |
| **Extension plus récente que le client — mettez à jour POEFixer** | [Mettez POEFixer à jour](wiki_fr#updates). |
| **L'extension de navigateur n'est pas connectée** | Lancez le navigateur et vérifiez que l'extension y est activée. Si elle n'a jamais été installée, appuyez sur **Installation assistée…**. |
| Le port est déjà utilisé | Arrêtez le pont, choisissez un autre port dans POEFixer et dans la fenêtre de l'extension, puis redémarrez le pont. |
| L'agent ne peut pas se connecter | Vérifiez son adresse, son service et les deux pare-feu. Si l'appairage est refusé, saisissez un nouveau code d'appairage sur le serveur. |
| **Agent distant non prêt** : tous les agents distants sont désactivés | Cochez **Activé** pour l'un d'eux dans **Échange → Paramètres**. |
| L'agent affiche **Pris ailleurs** | Une autre copie de POEFixer utilise maintenant cet agent. Appuyez sur **Reconnecter** pour le reprendre. POEFixer ne le fait pas tout seul. |
| L'agent affiche **Refusé** | L'agent sur le serveur n'est pas du bon type ou de la bonne version. Installez-le ou mettez-le à jour là-bas, puis appuyez sur **Reconnecter**. |

[Retour au guide d'utilisation](wiki_fr) · [Cookies de trade](Trade-Cookies-FR) · [Plus d'aide](wiki_fr#help)
