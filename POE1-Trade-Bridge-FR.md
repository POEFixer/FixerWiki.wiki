# Trade Bridge pour POE1Fixer (extension de navigateur)

Cette page concerne POE1Fixer, le programme pour Path of Exile 1. Pour Path of Exile 2, lisez [Trade Bridge pour POE2Fixer](Trade-Bridge-FR) : l'installation y est différente.

[Toutes les langues](Home) · [Guide de POE1Fixer](POE1Fixer-FR) · [Cookies de trade pour POE1Fixer](POE1-Trade-Cookies-FR)

Trade Bridge est une extension de navigateur gratuite. Elle utilise le site de trade auquel vous êtes connecté, trouve les objets et les transmet à POE1Fixer, qui les achète dans le jeu. Vous ne copiez aucun cookie. Le navigateur, POE1Fixer et le jeu tournent sur le même ordinateur.

L'extension s'appelle « POEFixer Trade Bridge ». Une seule extension sert les deux programmes.

[Installer](#install) · [Connecter](#connect) · [Utiliser](#use) · [Mettre à jour](#update) · [Agent distant](#remote-agent) · [Aide](#help)

<a id="install"></a>
## Installer l'extension

L'extension est fournie avec POE1Fixer, dans le dossier `Resources\extension` à côté du programme. Vous la chargez à la main ; POE1Fixer n'a pas de bouton d'installation. Si un message du programme mentionne « Assisted install » (installation assistée), suivez plutôt cette page.

<a id="chrome-edge"></a>
### Chrome ou Edge

1. Ouvrez `chrome://extensions` dans Chrome ou `edge://extensions` dans Edge.
2. Activez « Developer mode » (mode développeur).
3. Appuyez sur « Load unpacked » (charger l'extension non empaquetée).
4. Choisissez le dossier `Resources\extension\chrome` à l'intérieur de votre dossier POE1Fixer. Il contient le fichier `manifest.json`.
5. « POEFixer Trade Bridge » apparaît dans la liste. Laissez-la activée.

S'il n'y a pas de dossier `chrome`, décompressez `poefixer-extension-chrome.zip` depuis `Resources\extension` dans un nouveau dossier et choisissez celui-là. Ne supprimez pas le dossier ensuite : le navigateur lit l'extension depuis ce dossier.

<a id="firefox"></a>
### Firefox

Il vous faut Firefox 128 ou plus récent.

1. Décompressez `poefixer-extension-firefox.zip` depuis `Resources\extension` dans un nouveau dossier.
2. Ouvrez `about:debugging#/runtime/this-firefox`.
3. Appuyez sur « Load Temporary Add-on… » (charger un module temporaire) et choisissez `manifest.json` dans ce dossier.

Firefox supprime les modules temporaires à sa fermeture. Répétez les étapes 2 et 3 après chaque démarrage de Firefox.

<a id="connect"></a>
## Se connecter à POE1Fixer

1. Dans POE1Fixer, ouvrez **Échange → Paramètres**. Sous **Source des données de trade**, réglez **Source** sur **Extension de navigateur**. C'est la valeur par défaut.
2. Regardez le **Port**. La valeur par défaut est 47362.
3. Sur la ligne **Pont**, le bouton doit afficher **Arrêter le pont** : le pont démarre tout seul avec le programme. S'il affiche **Démarrer le pont**, appuyez dessus.
4. Dans le navigateur, connectez-vous à `https://www.pathofexile.com/trade` avec le compte sur lequel vous jouez.
5. Cliquez sur l'icône de l'extension. Elle doit afficher « Host: connected ». Si le port y est différent, saisissez le même port et appuyez sur « Save ».
6. POE1Fixer affiche alors **Extension connectée**.

Pour déconnecter, appuyez sur **Arrêter le pont**.

POE1Fixer et POE2Fixer : une clé de licence ne fait tourner qu'un seul des deux à la fois, fermez donc POE2Fixer avant de lancer POE1Fixer. Les deux utilisent d'abord le port 47362, et un seul programme peut occuper un port. Si vous faites tourner les deux avec deux clés, donnez à l'un des programmes un autre port et utilisez un second navigateur ou profil de navigateur avec ce port : l'extension ne se connecte qu'à un seul port.

Après avoir changé le port, appuyez sur **Arrêter le pont** puis **Démarrer le pont**. Les ports de 1024 à 65535 sont autorisés.

<a id="use"></a>
## Trouver et acheter des objets

1. Faites une recherche sur le site de trade et copiez son adresse.
2. Dans POE1Fixer, ouvrez **Échange → Liens Commerce**, appuyez sur +, collez l'adresse et appuyez sur **Suivre URL**.
3. Appuyez sur le bouton de lecture de la recherche. L'état devient **Surveillance**.

L'extension ouvre un onglet épinglé pour chaque recherche en cours. Laissez ces onglets ouverts. Vous n'avez pas besoin de lancer vous-même la recherche en direct sur le site.

Parfois, le site de trade demande « Verify you are human » (vérifiez que vous êtes humain) dans un onglet épinglé. L'icône de l'extension affiche alors « ! ». Ouvrez cet onglet et passez la vérification ; la recherche se connecte d'elle-même. Avec plusieurs recherches, une seule vérification réussie suffit en général : l'extension recharge les autres onglets. Le bouton « Show tab » dans la fenêtre de l'extension ouvre le bon onglet.

Les filtres de prix, **Achat manuel**, les limites et les journaux sont décrits dans le [guide de POE1Fixer](POE1Fixer-FR#trade).

<a id="update"></a>
## Mettre à jour l'extension

Après une mise à jour de POE1Fixer, le navigateur fait encore tourner l'ancienne extension. Tant que vous ne la mettez pas à jour, l'achat peut être désactivé avec le message **Extension obsolète — mettez-la à jour**.

- Chrome ou Edge : ouvrez la page des extensions et appuyez sur le bouton de rechargement de Trade Bridge. Si vous avez décompressé vous-même un ZIP, décompressez d'abord le nouveau dans le même dossier.
- Firefox : décompressez le nouveau ZIP et chargez à nouveau `manifest.json`.

« Extension plus récente que le client » signifie le contraire : mettez POE1Fixer à jour.

<a id="turn-off"></a>
## La désactiver

- Pour un moment : appuyez sur **Arrêter le pont** dans **Échange → Paramètres**.
- Pour faire du trade sans navigateur : réglez **Source** sur **Intégré (tls-client)** et saisissez les [cookies](POE1-Trade-Cookies-FR). Les recherches en cours s'arrêtent quand vous changez la source.
- Définitivement : supprimez l'extension sur la page des extensions du navigateur.

<a id="remote-agent"></a>
## Facultatif : Agent TLS distant

Cette source est destinée aux utilisateurs qui ont leur propre serveur Linux : 64 bits (x86-64), avec les droits d'administrateur (root). Les recherches y tournent ; POE1Fixer et le jeu restent ouverts sur votre ordinateur. Ce n'est pas [TradeNode](TradeNode-FR).

1. Dans **Échange → Paramètres**, réglez **Source** sur **Agent TLS distant**.
2. Copiez la commande de **Installer sur l'hôte** et exécutez-la sur votre serveur Linux.
3. Saisissez le serveur dans **Adresse de l'agent** : `host` ou `host:port`. Sans port, c'est 47362. Ce port doit être ouvert aux connexions entrantes sur le serveur et dans le panneau de l'hébergeur.
4. Le **Code d'appairage** apparaît alors. Appuyez sur **Copier** à côté et collez-le sur le serveur quand l'installateur le demande. Si le programme dit qu'il n'y a pas encore de clé d'appairage, appuyez d'abord sur **Générer**.
5. Saisissez **POESESSID (obligatoire)** sous **Cookies de Trade** sur la même page. Voir [Cookies de trade](POE1-Trade-Cookies-FR).
6. Si le bouton **Redémarrer le pont** est affiché, appuyez dessus. Puis appuyez sur **Démarrer le pont** et attendez **Agent connecté**.

**Générer** crée une nouvelle clé d'appairage, et l'ancien code d'appairage cesse de fonctionner. Saisissez le nouveau code sur le serveur avec `sudo pfx pair`. `pfx status` montre si l'agent tourne, `sudo pfx update` le met à jour, `sudo pfx uninstall` le supprime.

POE1Fixer utilise un seul agent, et un agent sert un seul programme à la fois. Si un autre programme l'a pris, appuyez sur **Reconnecter**.

Pour ne plus l'utiliser, choisissez une autre **Source**.

<a id="help"></a>
## Aide

| Ce que vous voyez | Quoi faire |
|---|---|
| « L'extension de navigateur n'est pas connectée » | Ouvrez le navigateur, vérifiez que l'extension est activée, appuyez sur **Démarrer le pont**, comparez le port aux deux endroits |
| **En attente de l'extension…** reste affiché | Le navigateur est fermé, l'extension est désactivée ou son port est différent |
| **Arrêté** reste affiché après **Démarrer le pont** | Un autre programme occupe le port, en général POE2Fixer. Fermez-le, ou changez le port aux deux endroits. |
| « Host: disconnected » dans l'extension | POE1Fixer est fermé ou le pont est arrêté |
| **Extension obsolète — mettez-la à jour** | [Mettez l'extension à jour](#update) |
| **paramètres modifiés : redémarrez le pont pour appliquer** | Appuyez sur **Arrêter le pont**, puis **Démarrer le pont** |
| « Extension plus récente que le client » | L'achat fonctionne toujours. Mettez POE1Fixer à jour quand vous pouvez. |
| Une recherche reste sur **Liaison...** | Ouvrez son onglet épinglé. Connectez-vous et passez la vérification du navigateur. Si cela n'aide pas, [mettez l'extension à jour](#update). |
| « Mauvais compte » | Le navigateur est connecté à un autre compte que le jeu. Changez-le et redémarrez les recherches. |
| Elle se connecte, mais rien n'est acheté | Voir [Rien n'est acheté](POE1Fixer-FR#nothing-is-bought) |
| « Agent distant non prêt » | Vérifiez l'adresse, le port ouvert et `pfx status` sur le serveur |
| L'agent a refusé la clé d'appairage | Copiez un nouveau **Code d'appairage** et saisissez-le sur le serveur avec `sudo pfx pair` |
| « L'agent distant est obsolète » | Lancez `sudo pfx update` sur le serveur |
| « Une autre instance de POEFixer a pris cet agent » | Appuyez sur **Reconnecter**. Un agent sert un seul programme à la fois. |

[Retour au guide de POE1Fixer](POE1Fixer-FR) · [Cookies de trade pour POE1Fixer](POE1-Trade-Cookies-FR)
