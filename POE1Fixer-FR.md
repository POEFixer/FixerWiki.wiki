# Guide d'utilisation de POE1Fixer

Ce guide concerne POE1Fixer, le programme pour Path of Exile 1. Pour Path of Exile 2, ouvrez le [guide de POE2Fixer](wiki_fr) : plusieurs touches, onglets et chemins de menu diffèrent.

[Toutes les langues](Home) · [Trade Bridge pour POE1Fixer](POE1-Trade-Bridge-FR) · [Cookies de trade pour POE1Fixer](POE1-Trade-Cookies-FR) · [TradeNode](TradeNode-FR)

<a name="contents"></a>

| Je veux… | Ouvrir |
|---|---|
| Installer le programme et me connecter | [Démarrage rapide](#quick-start) |
| Trouver et acheter des objets | [Trade](#trade) |
| Choisir comment un objet est acheté | [Réglages d'achat](#buy-settings) |
| Ranger les objets achetés dans le coffre | [Cache automatique](#auto-stash) |
| Limiter les dépenses, voir ce qui a été acheté | [Limites de dépenses et Journaux d'échange](#limits-and-logs) |
| Revenir dans le jeu après une déconnexion | [Récupération AFK](#afk-recovery) |
| Recevoir des messages dans le jeu, sur Discord ou Telegram | [Notifications](#notifications) |
| Utiliser les flacons automatiquement | [AutoPot](#autopot) |
| Voir la carte, les itinéraires et le guide de campagne | [Radar](#radar) |
| Changer l'apparence du jeu | [Lissage](#smoother) |
| Lancer le jeu sous un autre compte Windows | [Utilisateur limité](#limited-user) |
| Ajouter des plugins | [Plugins](#plugins) |
| Changer la langue, les touches, la taille ou mettre à jour | [Paramétrage](#configuration) |
| Régler un problème | [Dépannage](#help) |
| Faire du trade avec l'ordinateur éteint | [TradeNode pour POE1](#tradenode) |

Les noms en gras sont les boutons, les onglets ou les sections à chercher dans le programme.

<a name="quick-start"></a>

## Démarrage rapide

1. Téléchargez POE1Fixer sur [poefixer.trade](https://poefixer.trade) ([lien direct](https://poefixer.trade/download/latest?product=poe1)). La même page propose POE2Fixer : ce sont deux programmes distincts, et aucun ne peut être basculé vers l'autre jeu. Une clé de licence fonctionne dans les deux, mais dans un seul à la fois.
2. Décompressez toute l'archive dans un dossier à elle, pas à la racine d'un disque, ni dans le dossier Windows ou le dossier du jeu. Ne lancez pas le programme depuis l'intérieur de l'archive.
3. Lancez `POE1Fixer.exe`. Windows demande les droits d'administrateur ; accordez-les.
4. Choisissez la **Langue** sur la carte de connexion. La première fois, le programme la reprend de Windows.
5. Collez votre clé dans **Clé de licence** et appuyez sur **Payant**. Sans clé, appuyez sur **Gratuit**. La clé est mémorisée pour le prochain démarrage.
6. Si une mise à jour est proposée, installez-la.
7. Lancez Path of Exile, de préférence en plein écran fenêtré, et entrez dans le jeu avec un personnage.
8. Regardez l'icône de prise à droite de la rangée d'onglets. Vert signifie que le programme est connecté au jeu.
9. Appuyez sur Insert (Inser) pour masquer ou afficher la fenêtre du programme.

Avant le premier achat automatique, retenez la touche d'arrêt : F12 arrête tout le trade immédiatement.

Si la connexion est refusée, voir [Problèmes de connexion](#sign-in-problems). Si le programme ne démarre pas du tout, voir [Le programme ne démarre pas](#does-not-start).

<a name="main-window"></a>

### La fenêtre principale

Les onglets sont, de gauche à droite : **Échange**, **AutoPot**, **Radar**, **Extensions**, **Paramétrage**, **Lissage**, **Utilisateur limité**, Debug, **Journaux Système**. Debug est pour les développeurs ; ne l'ouvrez que quand le support le demande.

À droite de la rangée :

- Le signe de licence : le temps qu'il reste à votre clé, **Durée de vie** pour une clé sans fin, ou **Gratuit**.
- La version, par exemple `v54`. Quand une mise à jour est disponible, elle devient un bouton de mise à jour.
- **Rejoindre Discord**. Avec une clé payante, il lie votre compte Discord et ouvre notre serveur ; voir [Discord et Telegram](#discord-telegram).
- L'icône de prise. Vert : dans le jeu (avec le **Mode Achat** **WGC** : le jeu a été trouvé). Jaune : connexion en cours, pas encore de personnage dans le jeu, ou un problème. Rouge : le jeu n'a pas été trouvé. Pointez-la pour lire la raison.

Si plusieurs fenêtres du jeu sont ouvertes, cliquez sur l'icône de prise et choisissez-en une sous **Processus de jeu**. **Automatique (recommandé)** laisse le programme choisir, **Actualiser** relit la liste.

Un onglet verrouillé dit pourquoi il est verrouillé :

| Ce que dit l'onglet | Ce que cela signifie |
|---|---|
| "paid feature" (fonction payante) | L'onglet ne fait pas partie de votre accès actuel. Connectez-vous avec une clé qui l'inclut, puis redémarrez POE1Fixer. |
| "no connection to the server" (pas de connexion au serveur) | La liste de vos fonctions n'est pas encore arrivée. L'onglet s'ouvre tout seul quand elle arrive. Après plus d'une minute, vérifiez la connexion Internet et redémarrez POE1Fixer. |

Quels onglets nécessitent une clé : voir [Gratuit et payant](#free-and-paid).

Certains onglets sont grisés tant que le **Mode Achat** est **WGC** ; voir [Mémoire ou WGC](#buy-mode).

<a name="free-and-paid"></a>

### Gratuit et payant

| Partie de POE1Fixer | Ce qu'il lui faut |
|---|---|
| **Échange** (tous les achats automatiques), **Radar** (avec le guide de quêtes), messages sur Discord et Telegram | Une clé payante |
| **Lissage**, **AutoPot**, **Extensions** (tous les plugins du catalogue), **Utilisateur limité**, **Paramétrage**, **Journaux Système** | Rien. Appuyez sur **Gratuit** à la connexion. |

- Il n'y a pas de clé spéciale pour Path of Exile 1. La clé ordinaire de POE2Fixer ouvre aussi POE1Fixer : il ne vous en faut donc qu'une.
- Une clé avec commerce par paquets fonctionne aussi, mais n'apporte rien de plus ici : le trade avec le jeu fermé n'existe que dans POE2Fixer.
- Une clé n'est pas liée à un PC. Elle fait tourner un seul programme à la fois.

Si cela change un jour, un onglet verrouillé le dit après la connexion.

<a name="not-included"></a>

### Ce que POE1Fixer n'a pas

- Pas de bouton pour changer de jeu. Path of Exile 2 nécessite le programme distinct POE2Fixer.
- Pas de touches pour les compétences : ni raccourcis personnalisés, ni macros, ni plugin pour cela. [AutoPot](#autopot) n'appuie que sur les flacons.
- Pas de prix des objets dans le jeu, pas de craft, pas d'outils d'Atlas, pas de marché d'échange de monnaies automatique, pas de ramassage de butin.
- Pas d'achat avec le jeu fermé. Pour cela, il y a [TradeNode](#tradenode).
- Pas de réglage de proxy.
- Pas de version pour Linux, macOS, Steam Deck ou les consoles. POE1Fixer est un programme Windows, et le jeu doit tourner sur le même PC.

Le [catalogue de plugins](#plugins) est petit. Ce qu'il contient maintenant se voit dans **Extensions → Catalogue**.

<a name="trade"></a>

## Trade

POE1Fixer surveille des recherches du site de trade officiel et achète ce qu'elles trouvent. Il voyage jusqu'au repaire du vendeur, achète l'objet dans la fenêtre de la boutique et peut rentrer. Le jeu doit tourner sur cet ordinateur, avec un personnage dedans. Le trade nécessite une clé payante.

Ce qui doit être prêt :

- Une source de données du site de trade : l'extension de navigateur ([Trade Bridge](POE1-Trade-Bridge-FR)) ou des cookies ([Cookies de trade](POE1-Trade-Cookies-FR)).
- Le navigateur ou les cookies appartiennent au même compte que celui qui est en jeu.
- Le personnage est au niveau 25 ou plus. Le site de trade refuse les niveaux inférieurs.
- Le personnage joue dans la ligue de la recherche.
- La monnaie est dans l'inventaire du personnage. La monnaie dans le coffre ne compte pas. Le [réapprovisionnement en devises](#currency-restock) peut la recharger depuis le coffre.
- Le personnage a assez d'or pour les voyages et de la place libre dans l'inventaire.

N'utilisez pas votre compte principal pour cela : le trade automatique comporte toujours un risque de bannissement.

<a name="first-search"></a>

### Démarrer votre première recherche

1. Installez [Trade Bridge](POE1-Trade-Bridge-FR) ou configurez les [cookies de trade](POE1-Trade-Cookies-FR).
2. Ouvrez le site de trade officiel `https://www.pathofexile.com/trade` dans votre navigateur et connectez-vous.
3. Choisissez la ligue, les filtres d'objet et un prix que vous acceptez de payer. Lancez la recherche.
4. Copiez l'adresse entière depuis la barre d'adresse du navigateur. Elle n'a pas besoin de se terminer par `/live`.
5. Dans POE1Fixer, ouvrez **Échange → Liens Commerce** et appuyez sur le bouton + au-dessus de la liste. Collez l'adresse, tapez un nom et appuyez sur **Suivre URL**.
6. Appuyez sur le bouton de lecture de la recherche.
7. Attendez que **État** affiche **Surveillance**. Les nouvelles annonces correspondantes sont maintenant achetées toutes seules.

Commencez avec une seule recherche précise. Ajoutez-en d'autres quand elle fonctionne.

Pour arrêter une recherche, appuyez sur son bouton d'arrêt. Pour tout arrêter, appuyez sur F12.

<a name="live-or-manual"></a>

### Recherche en direct ou Achat manuel

| | Comment démarrer | Ce que cela fait |
|---|---|---|
| Recherche en direct (Live Search) | Le bouton de lecture d'une recherche | Attend les nouvelles annonces et les achète |
| **Achat manuel** | Le chariot d'une recherche | Achète parmi les annonces qui existent déjà |

**Achat manuel** ouvre **Configuration d'achat manuel**. Tapez un nombre sous **Limite de quantité (0 = Pas de limite) :** et appuyez sur **Acheter une quantité spécifique**, ou appuyez sur **Acheter TOUT ce qui est listé**. **Acheter TOUT ce qui est listé** peut acheter beaucoup d'objets : vérifiez donc d'abord le prix dans la recherche. Plusieurs objets d'un même vendeur peuvent être achetés en une seule visite. Appuyez à nouveau sur le chariot pour annuler.

Avec la source **Intégré (tls-client)**, plusieurs achats manuels attendent dans une file. Avec **Extension de navigateur**, démarrez le suivant quand le premier est terminé.

Les deux ne tournent pas ensemble. « Impossible de démarrer Manual Buy » signifie : arrêtez d'abord les recherches en direct. « Impossible de démarrer Live Search » signifie : laissez l'achat manuel se terminer ou annulez-le.

POE1Fixer fait un achat à la fois. Les annonces qui apparaissent pendant qu'il achète ou dépose sont ignorées.

<a name="search-list"></a>

### La liste des recherches

| Bouton d'une recherche | Ce qu'il fait |
|---|---|
| Lecture / arrêt | Démarre ou arrête la recherche en direct |
| Chariot | **Achat manuel** |
| Stylo | **Modifier la note et l'URL** : changer le nom, l'adresse ou le groupe |
| Engrenage | **Config Recherche** : filtres de prix et autres réglages de cette recherche |
| Presse-papiers | Journaux d'échange de cette recherche |
| Corbeille | Supprime la recherche après **Oui, supprimer** |

Cliquez sur le nom d'une recherche pour l'ouvrir dans le navigateur. Faites un clic droit sur le nom et utilisez **Passer au groupe** pour la déplacer.

**État** affiche **Surveillance** (elle fonctionne), **Liaison...** (connexion en cours), **En pause**, **Arrêté**, **Achat manuel**, ou un temps d'attente quand le site de trade demande une pause. La recherche reprend toute seule après ce temps.

**En pause** reste affiché quand une limite de dépenses a été atteinte ou, avec **Intégré (tls-client)**, quand le site de trade a refusé la recherche, par exemple parce que le personnage joue dans une autre ligue. Corrigez la raison, appuyez sur le bouton de la recherche pour l'arrêter, puis sur lecture.

Si une recherche reste sur **Liaison...** : avec **Extension de navigateur**, ouvrez son onglet épinglé, connectez-vous, passez la vérification du navigateur et [mettez l'extension à jour](POE1-Trade-Bridge-FR#update). Avec **Intégré (tls-client)**, saisissez un nouveau POESESSID.

**Perf.** compte ce qu'a fait cette recherche : voyages chez les vendeurs, objets achetés, essais ratés, objets qui étaient demandés, et quelle part d'une limite de dépenses est utilisée. Pointez un nombre pour lire son nom. **Temps d'achat** montre combien de temps a duré le dernier achat ; pointez-le pour les étapes.

Le bouton de lecture est grisé tant que le jeu n'est pas trouvé. **Achat manuel** est aussi bloqué tant que la ligne rouge « Trade arrêté » est affichée ; voir [Le trade s'est arrêté tout seul](#trade-stopped).

<a name="trade-groups"></a>

### Groupes

1. Appuyez sur le bouton dossier au-dessus de la liste, tapez un **Nom du groupe** et appuyez sur **Créer**.
2. Ajoutez des recherches avec le + sur l'en-tête du groupe, ou faites un clic droit sur le nom d'une recherche et choisissez **Passer au groupe**.
3. Les boutons de l'en-tête démarrent ou arrêtent toutes les recherches du groupe. Le stylo renomme le groupe.

Les recherches sans groupe se trouvent sous **Non groupé** à la fin. Un groupe sans recherche disparaît après un redémarrage du programme. Il n'y a pas de bouton qui démarre tous les groupes à la fois, et POE1Fixer n'a ni export ni import de recherches.

<a name="price-filters"></a>

### Filtres de prix et autres réglages d'une recherche

L'engrenage d'une recherche ouvre **Config Recherche**. Les changements sont enregistrés tout de suite ; **Enregistrer & Fermer** ferme la fenêtre.

| Réglage | Activé | Désactivé |
|---|---|---|
| **Filtres de Profit** | Cochez une monnaie et réglez **Min** et **Max**. Seules les annonces dans une monnaie cochée et dans sa fourchette sont achetées. 0 dans **Max** signifie aucune limite haute. | Décochez toutes les monnaies : tout prix est acheté |
| **Auto-Reconnexion** | La recherche se reconnecte d'elle-même après une coupure, jusqu'à 5 essais de suite | Elle reste arrêtée |
| **Activer les notifications** | Vous êtes averti des résultats de cette recherche. Le message Discord et Telegram sur un achat suit aussi cette case. | Aucun message pour cette recherche |
| **Activer le délai de chuchotement** | **Achat manuel** attend le **Délai (ms) :** (1 à 10000, 500 au départ) après chaque objet acheté. Seulement avec la source **Intégré (tls-client)**. | Aucune pause |

Une monnaie qui n'est pas dans la liste ne peut pas être cochée. Dès qu'une monnaie est cochée, les prix dans toutes les autres sont ignorés.

Le prix écrit dans la recherche sur le site de trade s'applique toujours aussi. Si une recherche trouve des objets mais n'achète jamais, regardez d'abord les **Filtres de Profit**.

<a name="data-source"></a>

### Source des données de trade

**Échange → Paramètres → Source des données de trade → Source** détermine comment POE1Fixer parle au site de trade.

| Source | Ce qu'il lui faut | Guide |
|---|---|---|
| **Extension de navigateur** (par défaut) | Votre navigateur reste ouvert, avec l'extension et un site de trade connecté | [Trade Bridge](POE1-Trade-Bridge-FR) |
| **Intégré (tls-client)** | Le cookie POESESSID ; aucun navigateur n'est nécessaire pendant le trade | [Cookies de trade](POE1-Trade-Cookies-FR) |
| **Agent TLS distant** | Votre propre serveur Linux et le cookie POESESSID | [Agent distant](POE1-Trade-Bridge-FR#remote-agent) |

Changer de source arrête les recherches en cours. Redémarrez-les ensuite.

POE1Fixer n'a pas de réglage de proxy. Avec **Agent TLS distant**, les recherches tournent sur votre propre serveur Linux ; le jeu utilise toujours la connexion de votre PC.

Avec toute source, POE1Fixer et le jeu restent ouverts sur votre ordinateur. Pour faire du trade avec l'ordinateur éteint, voir [TradeNode](#tradenode).

<a name="buy-settings"></a>

## Réglages d'achat

Ouvrez **Échange → Paramètres** et trouvez **Achat automatique en jeu**. Ces réglages s'appliquent à toutes les recherches.

Quand la boutique du vendeur s'ouvre, POE1Fixer trouve l'objet et clique dessus dans la fenêtre du jeu. Il utilise votre vraie souris et votre vrai clavier : le pointeur bouge, et la fenêtre du jeu passe au premier plan, même si elle était réduite. Il n'existe pas de mode qui achète sans la souris.

- Tant que les recherches ne font qu'attendre, vous pouvez utiliser d'autres fenêtres du PC.
- Pendant un achat ou un dépôt, ne touchez ni à la souris ni au clavier.
- F12 arrête l'achat en cours.

<a name="buy-mode"></a>

### Mémoire ou WGC

| **Mode Achat** | Comment il trouve l'objet | Quand le choisir |
|---|---|---|
| **Mémoire** (par défaut) | Lit la boutique dans le jeu et clique sur la case exacte | Normalement. C'est le mode le plus rapide et le plus fiable. |
| **WGC** | Cherche à l'écran l'objet mis en surbrillance | Quand le programme ne prend pas encore en charge la nouvelle version du jeu |

**WGC** nécessite le jeu en mode fenêtré ou sans bordures. Tant qu'il est activé, POE1Fixer ne lit pas le jeu : **AutoPot**, **Radar**, Debug, **Limites de dépenses**, **Cache automatique** et la récupération AFK ne sont donc pas disponibles. Revenez à **Mémoire** pour les utiliser.

<a name="shop-open"></a>

### Quand la boutique ne s'ouvre pas

Ces réglages ne fonctionnent qu'en mode **Mémoire**.

- **Ouvrir la boutique moi-même** (activé par défaut). Si la boutique ne s'ouvre pas après le voyage, le personnage marche jusqu'à Faustus dans le repaire du vendeur et choisit « Acheter des objets » (Purchase Items). C'est essayé une fois par achat. Décochez pour le désactiver.
- **Attendre avant d’essayer** : combien de temps attendre d'abord la boutique, de 1000 à 15000 ms, 3000 par défaut. Une valeur plus haute aide quand vos écrans de chargement sont longs.
- **Texte « Acheter des objets »** : laissez-le vide. Le programme connaît la formulation dans les langues du jeu. Ne le remplissez que quand le journal dit qu'aucune ligne ne correspondait ; copiez la ligne que le journal montre.
- **Intervalle de clic** : la pause entre des clics répétés, de 1 à 300 ms, 15 par défaut. Une valeur plus basse répète plus tôt un clic perdu. Le premier clic n'est jamais retardé.

<a name="return-home"></a>

### Retour au repaire

**Retour à la cachette après un voyage commercial (/ cachette)** est activé par défaut. Après chaque voyage, même quand l'objet était déjà vendu, le personnage rentre dans votre repaire. Décochez pour rester dans le repaire du vendeur.

<a name="in-demand"></a>

### L'objet est demandé

Le site de trade peut répondre qu'un objet est demandé : un autre acheteur a été le premier.

**L'article est en demande - murmurez à nouveau** (sous **Chuchoter/téléporter**, désactivé par défaut) envoie alors la même requête une fois de plus, comme le bouton « Teleport anyway? » (se téléporter quand même ?) du site lui-même. Cochez pour l'activer. L'objet peut quand même être vendu avant votre arrivée.

<a name="force-teleport"></a>

### Téléportation forcée

**Forcer la téléportation (continue=true)** demande au site de vous téléporter même quand un autre acheteur a été le premier.

Le programme la marque « RISQUE D'INTERDICTION TRÈS ÉLEVÉ » et avertit d'un « risque très élevé d'interdiction de compte permanente et irrécupérable », c'est-à-dire d'un bannissement définitif du compte. Il conseille d'utiliser plutôt **L'article est en demande - murmurez à nouveau**. La décision et le risque vous appartiennent.

- Activer : cochez la case, lisez l'avertissement, appuyez sur **Oui, j'accepte le risque d'interdiction**.
- Désactiver : décochez-la.
- Elle n'est jamais enregistrée. Après chaque démarrage de POE1Fixer, elle est désactivée.

<a name="auto-stash"></a>

## Cache automatique

Le cache automatique (Auto-Stash) met les objets achetés dans votre coffre ou dans le coffre de guilde quand l'inventaire se remplit. Il fonctionne avec les recherches en direct et avec **Achat manuel**. Il nécessite le **Mode Achat** **Mémoire** et un coffre dans votre repaire.

Il est activé par défaut : **Échange → Paramètres → Cache automatique → Cacher automatiquement les articles achetés**. Décochez pour le désactiver. Les réglages ci-dessous ne sont affichés que tant qu'il est activé. Il ne peut pas être activé pendant qu'une recherche ou un achat manuel tourne ; arrêtez d'abord le trade.

1. **Seuil d'inventaire %** : à quel point l'inventaire doit être plein avant un dépôt, de 10 à 80, 50 par défaut.
2. **Emplacements protégés (jamais cachés)** : faites un clic gauche sur les cases dont les objets doivent rester avec vous. Plus vous protégez de cases, plus le seuil le plus bas possible est élevé. **Tout effacer** retire les marques.
3. **Vider vers** : **Propre réserve** ou **Cachette de guilde**.
4. **Cibler les onglets de réserve** : tapez le nom exact d'un onglet et appuyez sur **Ajouter**. Les onglets sont utilisés de haut en bas ; les flèches changent l'ordre. Sans onglet dans la liste, un onglet normal avec de la place libre est utilisé. Un onglet spécial, par exemple celui de la monnaie, n'est utilisé que quand vous le nommez.
5. **Lorsque tous les onglets cibles sont pleins** : **Utilisez n'importe quel onglet gratuit** (n'importe quel onglet libre, par défaut) ou **Arrêtez-vous et avertissez**. Le second arrête le trade jusqu'à ce que vous fassiez de la place et appuyiez sur **Reprendre**.

Si un onglet de la liste a été renommé, changez aussi son nom ici.

Vous avez plus d'onglets que ne peut en contenir la rangée au-dessus du coffre ? Ouvrez la liste de tous les onglets du jeu sur le côté droit de la fenêtre du coffre et laissez-la ouverte : le programme y trouve les onglets par leur nom. Un onglet dont le bouton ou la ligne est hors de vue est ignoré. Déplacez-le vers l'avant. Cela vaut aussi pour le **Réapprovisionnement en devises**.

Aucun réglage n'ignore les affinités du jeu. Si des objets arrivent dans un autre onglet que celui que vous avez choisi, retirez l'affinité de cet onglet dans le jeu.

Pour le coffre de guilde, placez-le dans votre repaire et vérifiez que votre rang de guilde permet de mettre des objets dans l'onglet.

Il n'y a ni plugin ni bouton qui déplace des objets entre votre coffre et le coffre de guilde.

<a name="currency-restock"></a>

### Réapprovisionnement en devises

POE1Fixer peut recharger la monnaie avec laquelle vous payez. **Cacher automatiquement les articles achetés** doit être activé, et le jeu doit tourner en anglais : le programme cherche les noms anglais des monnaies.

1. Sous **Emplacements protégés (jamais cachés)**, faites un clic gauche sur une case pour la protéger.
2. Faites un clic droit sur la case protégée et choisissez une monnaie sous **Attribuer une devise**. Liez autant de cases que vous avez besoin de piles.
3. Sous **Réapprovisionnement en devises**, choisissez **Prendre de** : **Propre réserve** ou **Cachette de guilde**.
4. Ajoutez les noms des onglets qui contiennent la monnaie sous **Onglets Source (dans l'ordre)**. L'onglet spécial de monnaie fonctionne aussi. Sans nom ici, rien n'est rechargé.

Le rechargement commence quand toutes les cases liées à une monnaie sont vides, et met une pile dans chaque case. Pour le désactiver pour une case, faites un clic droit dessus et choisissez **Affectation claire** (effacer l'attribution).

« Échec du réapprovisionnement en devises » signifie que la monnaie n'a pas été trouvée ou pas prise. Vérifiez les noms des onglets, que les onglets contiennent encore cette monnaie, que la liste de tous les onglets est ouverte dans la fenêtre du coffre, et la langue du jeu. Quand le coffre n'en a plus, le programme réessaie au bout de 5 minutes.

<a name="stash-advanced"></a>

### Délais avancés

**Avancé…** contient quatre valeurs. Ne les changez que quand des objets restent en arrière ou que le jeu est lent.

| Valeur | Plage | Par défaut |
|---|---|---|
| **Délai de transfert d'article (ms)** | 30-1000 | 80 |
| **Délai de vérification de l'ouverture du cache (ms)** | 50-2000 | 200 |
| **Nouvelles tentatives de déplacement-clic** | 1-20 | 5 |
| **Nombre maximum de clics de transfert par dump** | 10-500 | 80 |

Si des objets restent dans l'inventaire, augmentez d'abord le **Délai de transfert d'article (ms)**.

<a name="limits-and-logs"></a>

## Limites de dépenses et Journaux d'échange

**Limites de dépenses** arrête d'acheter quand une somme est dépensée. **Journaux d'échange** montre chaque essai et son résultat.

<a name="spend-limits"></a>

### Limites de dépenses

Il faut le **Mode Achat** **Mémoire**.

1. Ouvrez **Échange → Limites de dépenses** et appuyez sur **Ajouter une limite**.
2. Choisissez la **Devise** et tapez le **Montant de la limite**.
3. Sous **Appliquer aux liens**, cochez les recherches pour lesquelles elle compte. Aucune cochée signifie toutes.
4. Appuyez sur **Enregistrer**.

La case au début d'une ligne active et désactive la règle. Les autres boutons la modifient, réinitialisent sa progression ou la suppriment. **Tout réinitialiser** réinitialise toutes les règles.

Un objet qui ferait dépasser la limite n'est pas acheté, et sa recherche est mise en pause. Une recherche peut donc s'arrêter avant que la règle affiche **ATTEINT**.

Pour continuer : réinitialisez la règle ou augmentez sa limite. Puis arrêtez la recherche en pause et appuyez sur lecture.

Bon à savoir :

- Chaque règle compte une seule monnaie. Le chaos et le divin ne sont pas additionnés.
- Le compte n'est pas enregistré. Il repart de zéro après chaque démarrage de POE1Fixer.

Une règle pour **Or** compte chaque perte d'or dans le jeu. Les voyages chez les vendeurs coûtent de l'or : cette règle protège donc votre réserve.

<a name="trade-logs"></a>

### Journaux d'échange

Le bouton presse-papiers au-dessus des recherches ouvre tous les journaux. Le bouton presse-papiers d'une recherche n'ouvre que les siens.

| Statut | Ce qui s'est passé |
|---|---|
| **Succès** | L'objet a été acheté |
| **Très demandé** | Un autre acheteur a été le premier. Affiché avec la source **Intégré (tls-client)**. |
| **Téléport échoué** | Le voyage a été refusé. Avec **Extension de navigateur** ou **Agent TLS distant**, cela signifie qu'un autre acheteur a été le premier. |
| **Achat échoué** | Le personnage est arrivé mais l'achat n'a pas eu lieu, souvent parce que l'objet était déjà parti |

Ouvrez une entrée pour voir l'objet, le prix et combien de temps a duré chaque étape. Vous pouvez rechercher, trier et filtrer par statut. La page de statistiques a **Aperçu**, **Session**, **Par jour** et **Par URL**.

**Effacer** supprime définitivement. Effacer les statistiques supprime aussi les entrées du journal à partir desquelles elles sont calculées.

<a name="afk-recovery"></a>

## Récupération AFK

**Échange → Paramètres → Récupération AFK** ramène le personnage pour que le trade puisse continuer. Elle ne fonctionne que pendant qu'une recherche ou un achat manuel tourne, et nécessite le **Mode Achat** **Mémoire**.

| Réglage | Ce qu'il fait | Par défaut |
|---|---|---|
| **Connexion automatique** | Quand le jeu retombe sur l'écran de connexion, appuie de nouveau sur Log In et Play | Activé |
| **Délai(s) d'expiration de déconnexion de charge suspendue** | Un écran de chargement plus long que cela compte comme bloqué ; le programme déconnecte et se reconnecte. De 10 à 300 s. | 120 |
| **Redémarrez le jeu après un crash** | Relance le jeu quand il se ferme ou plante pendant le trade. Fonctionne avec **Connexion automatique**. | Activé |
| **Chemin de jeu** | Où se trouve le jeu. Il se remplit tout seul pendant que le jeu tourne. **Parcourir...** le règle à la main ; videz le champ pour revenir à l'automatique. | Automatique |

Décochez **Connexion automatique** quand vous voulez vous occuper du jeu vous-même.

Le jeu doit mémoriser vos identifiants, car POE1Fixer ne tape pas le mot de passe du compte. Il ne trouve les boutons Log In et Play que quand le jeu tourne en anglais ou en russe. Dans une autre langue du jeu, décochez **Connexion automatique** : le programme attend alors que vous vous soyez connecté, et le trade continue. Si la connexion échoue encore et encore, le trade s'arrête avec « Échec de la reconnexion » ; connectez-vous vous-même au jeu et appuyez sur **Reprendre**.

<a name="notifications"></a>

## Notifications

Ouvrez **Échange → Notification**. Le côté droit règle les messages sur cet ordinateur.

- Activer ou désactiver : **Activer les notifications**.
- **Afficher les notifications dans** : **Automatique (jeu ou Windows)** les montre dans le jeu tant que le jeu est au premier plan, et sinon en notifications Windows. Vous pouvez aussi fixer l'un des deux : **Superposition de jeu** ou **Notification Windows**.
- **Afficher les notifications à** : un coin, ou **Personnalisé (déplacé)**. Cochez **Afficher la notification de test** et faites glisser l'exemple à l'endroit voulu.
- **Jouer un son** et **Son de notification** : décochez le premier pour le silence.
- **Quoi afficher** : **Icône d'article**, **Prix**, **Nom du vendeur**, **Mods d'objet**.
- **Temps d'affichage** : de 3 à 30 secondes.

<a name="discord-telegram"></a>

### Discord et Telegram

Ces messages nécessitent une licence payante.

Pour lier Discord :

1. Appuyez sur **Rejoindre Discord** à droite de la rangée d'onglets. Ou ouvrez **Échange → Notification → Notifications à distance (Discord et télégramme)** et appuyez sur **Lier** à côté de **Discord**.
2. Le navigateur s'ouvre. Confirmez l'accès dans Discord.
3. Revenez au programme : la ligne affiche maintenant votre nom Discord.

Cela vous donne aussi le rôle Legend sur notre serveur Discord. Avec la version gratuite, **Rejoindre Discord** n'ouvre que l'invitation.

Si le navigateur affiche « This Link Was Already Used or Has Expired », la dernière page a été chargée une deuxième fois, ou plus de dix minutes se sont écoulées avant votre confirmation. Si le programme affiche votre compte Discord, tout est fait. Sinon, appuyez à nouveau sur **Rejoindre Discord**. S'il affiche « Too Many Attempts », attendez d'abord 15 minutes.

Pour lier Telegram :

1. Appuyez sur **Lier** à côté de **Telegram** au même endroit.
2. Le bot Telegram s'ouvre. Appuyez sur Start (démarrer) dedans.

Puis choisissez les messages :

| Événement | Quand |
|---|---|
| **Article acheté** | Un achat est confirmé |
| **Cache automatique démarré (inventaire plein)** | Un dépôt commence. Désactivé par défaut. |
| **Les achats arrêtés** | Les achats se sont arrêtés tout seuls |
| **Reconnecté au jeu** | La récupération AFK s'est reconnectée |
| **Limite tarifaire du site commercial** | Le site de trade a demandé une pause |
| **Résumé périodique** | Un récapitulatif à l'intervalle de **Résumé tous les**, de 15 à 360 minutes |

**Tester** envoie un message de test ; il fonctionne une fois Discord ou Telegram lié. **Délier** désactive le service pour cette clé.

Avec le **Mode Achat** **WGC**, seuls les messages sur les limites de débit, un mauvais compte et les mises à jour sont envoyés.

<a name="autopot"></a>

## AutoPot

AutoPot appuie sur vos flacons selon des règles, par exemple quand la vie descend sous un seuil. Il est gratuit. Il n'appuie que sur les flacons : pas sur les compétences comme Steelskin, et POE1Fixer n'a pas non plus de plugin ou d'autre fonction pour les compétences. Il est désactivé par défaut et nécessite le **Mode Achat** **Mémoire**.

1. Entrez dans le jeu avec votre personnage.
2. Ouvrez **AutoPot → Flacons**. Choisissez votre **Build**, ou laissez **Détecter selon mon personnage**.
3. Appuyez sur **Configurer automatiquement**. AutoPot lit votre ceinture et définit une règle pour chaque flacon.
4. Regardez les tuiles. Cliquez sur un flacon pour changer sa règle.
5. Activez l'interrupteur en haut. Il affiche alors **AutoPot activé**.

Pour le désactiver, utilisez le même interrupteur. Vous pouvez lui donner une touche : **Paramétrage → Raccourcis → Activer/désactiver AutoPot**. La touche fonctionne tant que le jeu ou le programme est au premier plan.

Chaque personnage a ses propres règles. Après avoir changé de flacons, appuyez à nouveau sur **Configurer automatiquement** ; il demande avant de remplacer les règles que vous avez changées à la main.

AutoPot n'appuie sur rien dans les villes et les repaires, pendant que vous tapez du texte, pendant que la fenêtre du jeu n'est pas au premier plan, ni juste après votre entrée dans une zone. La ligne en haut dit toujours ce qu'il attend.

<a name="autopot-builds"></a>

### Préréglages de build

| **Build** | Pour qui |
|---|---|
| **Détecter selon mon personnage** | Choisit la vie, le bouclier d'énergie ou les deux d'après vos valeurs maximales |
| **Vie** | Vous vivez sur la vie. Flacons de vie à 60 %, flacons de mana à 40 %. |
| **Vie Basse** | Vous gardez la vie basse exprès |
| **Vie et Bouclier d'énergie** | Vous comptez sur les deux |
| **Bouclier d'énergie (Inoculation du Chaos)** | Vous vivez sur le bouclier d'énergie |
| **Batterie surnaturelle** | Vos compétences dépensent du bouclier d'énergie |
| **L'Esprit dépasse la Matière** | Les dégâts touchent d'abord votre mana : les flacons de mana partent donc plus tôt, à 50 % |
| **Feu de la vertu** | Aucun flacon qui éteindrait votre feu n'est pressé |

Un nouveau choix prend effet après que vous appuyez sur **Configurer automatiquement**.

<a name="autopot-rules"></a>

### Changer la règle d'un flacon

Cliquez sur la tuile du flacon.

- **Utiliser ce Flacon** active ou désactive ce flacon. La règle reste.
- **Touche** vient des réglages du jeu. Si le jeu utilise un bouton de souris ou une combinaison de touches, AutoPot ne peut pas l'actionner : assignez une touche simple dans le jeu et choisissez la même ici.
- **Utiliser quand l'une de ces conditions est vraie** : une seule condition vraie suffit. **Ajouter une condition** propose des seuils de vie, de mana et de bouclier d'énergie, les dégâts subis, de mauvais effets comme **Gel** ou **Saignement**, les ennemis proches, le mouvement, un minuteur, les charges et d'autres flacons.
- **Mais seulement si tout ceci est vrai** : des conditions supplémentaires qui doivent toutes être remplies.
- **Avancé** : **Utilisations à garder pour vous**, **Délai minimal entre utilisations**, **Utiliser pendant le soin d'un autre**.
- **Pour tous les Flacons : délai minimal** : la pause entre deux appuis quelconques.

Certains flacons uniques peuvent vous tuer au mauvais moment. AutoPot les marque **Dangereux** et les laisse désactivés tant que vous n'appuyez pas sur **Autoriser**. Les teintures sont affichées mais jamais pressées.

<a name="autopot-tiles"></a>

### Pourquoi un flacon n'est pas pressé

| La tuile dit | Quoi faire |
|---|---|
| **Pas de règle** | Appuyez sur **Configurer automatiquement** ou ajoutez une condition |
| **Pas de touche** | Assignez une touche au flacon dans le jeu, ou choisissez-en une ici |
| **Désactivé** | Cochez **Utiliser ce Flacon** |
| **Autorisation requise** | Le flacon est dangereux. Autorisez-le seulement si vous savez ce qu'il fait. |
| **En pause** | Lisez la ligne en haut : ville, saisie de texte, autre fenêtre, arrivée à l'instant |
| **Peu de Charges**, **En attente**, **Actif**, **Soigne** | Normal. Le flacon n'a pas encore de charges ou n'est pas nécessaire maintenant. |
| **Pas de réaction** | Le jeu n'a pas réagi. Vérifiez que la touche est la même dans le jeu. |
| **Aucun effet** | Pressé deux fois sans effet visible. Il est mis en pause jusqu'à la zone suivante. |
| **Pas de données** | Le programme ne peut pas lire le flacon pour le moment. Entrez dans le jeu et attendez un instant. |

**AutoPot → Journal** montre les 32 derniers appuis et déconnexions avec la raison. **Copier** les copie pour le support.

<a name="auto-disconnect"></a>

### Déconnexion auto

Quand le personnage est sur le point de mourir, AutoPot peut couper la connexion du jeu. Vous arrivez sur l'écran de connexion.

1. Ouvrez **AutoPot → Déconnexion auto**.
2. Activez **Déconnecter automatiquement**. C'est désactivé par défaut et ne fonctionne que tant qu'AutoPot est activé.
3. Cochez les seuils dont vous avez besoin : **Vie sous**, **Vie sous, en points**, **Bouclier d'énergie sous**, **Vie et Bouclier réunis sous**, **Perdu en une seconde**. **Vie sous** est coché au départ, à 25 %. Chacun peut se déclencher seul.
4. **Mais seulement si aucun Flacon de Vie ne peut aider** le fait attendre tant qu'un flacon de vie a encore une utilisation.

Gardez le seuil sous celui de votre flacon d'urgence, pour que le flacon ait sa chance d'abord.

Pour vous déconnecter à la main, définissez une touche dans **Paramétrage → Raccourcis → AutoPot : déconnecter maintenant**. Elle fonctionne même avec AutoPot désactivé, mais seulement tant que le jeu est au premier plan et que vous ne tapez pas de texte. **Test : déconnecter maintenant** vous déconnecte réellement. Les deux sont refusés dans les villes et les repaires.

**Ce qu'il ne peut pas faire**

- Un gros coup peut quand même vous tuer : un coup que le serveur a compté ne peut pas être annulé.
- Avec une mauvaise connexion, le personnage peut rester dans le jeu quelques secondes de plus.
- Vous perdez la zone et il vous faut un portail pour y revenir.
- Cela ne fonctionne pas quand le jeu est connecté en IPv6. Le programme le dit.

Si le trade tournait, il reste arrêté après une déconnexion d'urgence jusqu'à ce que vous appuyiez sur **Reprendre**.

<a name="radar"></a>

## Radar

Le radar dessine le plan de la zone, les monstres, les coffres, les objets de ligue et des itinéraires par-dessus la carte du jeu. Il fait partie de POE1Fixer et nécessite une clé payante, le **Mode Achat** **Mémoire** et un personnage dans le jeu.

- Activer ou désactiver : **Radar → Général → Activer le radar** (activé par défaut). Une touche peut être définie dans **Paramétrage → Raccourcis → Activer/désactiver le radar**.
- **Masquer en ville et dans le repaire** est activé par défaut : il n'y dessine rien.

| Réglage dans **Général** | Ce qu'il fait | Par défaut |
|---|---|---|
| **Dessiner sur la grande carte** | Dessine sur la carte entière | Activé |
| **Dessiner sur la minicarte** | Dessine sur la minicarte dans le coin | Activé |
| **Afficher le terrain praticable** | Le plan de la zone ; **Style** vaut **Contour** ou **Rempli** | Activé, **Contour** |
| **Tracer les itinéraires** | Itinéraires à pied vers les choses dont le chemin est activé ; **Itinéraires maximum** limite leur nombre | Activé, 6 |
| **Afficher les points d'intérêt** | Marque les boss, les rencontres et les sorties qui correspondent à vos cibles | Activé |
| **Masquer les monstres non ciblables**, **Masquer les monstres sans vie**, **Masquer les monstres de Légion inactifs** | Garde la carte propre | Activé |
| **N'afficher que les monstres près de vous** | Masque les monstres plus loin que le rayon indiqué à côté | Désactivé |

**Panneau autonome** est une fenêtre de carte séparée du radar. Par défaut, elle apparaît **Quand la carte est indisponible** ; choisissez **Toujours** ou **Désactivé** pour changer cela.

Si les icônes se placent à côté de celles du jeu, ouvrez **Avancé : calibration de la carte** et changez l'échelle ou la position. **Réinitialiser la calibration** revient aux valeurs de départ.

<a name="radar-icons"></a>

### Icônes

**Radar → Icônes** a une ligne pour chaque genre d'objet : les monstres par rareté, les coffres, les mécaniques de ligue, les PNJ, les joueurs, les objets de quête, les sorties et plus.

- **Afficher** active ou désactive le genre.
- **Icône**, **Taille** et **Couleur** changent son apparence.
- **Étiquette** écrit le nom à côté.
- **Itinéraire** trace un chemin vers les plus proches.

**Utiliser les icônes du jeu** (activé par défaut) dessine les mécaniques de ligue et les objets de quête avec les images du jeu. Décochez pour utiliser les icônes du tableau. **Définir toutes les tailles à** avec **Appliquer à tous** change toutes les tailles d'un coup.

<a name="radar-targets"></a>

### Cibles

Une cible marque une chose précise : un monstre, un objet ou une partie de la carte.

1. Ouvrez **Radar → Cibles** près de la chose que vous voulez marquer.
2. Trouvez-la dans la liste « À proximité » et appuyez sur +. Vous pouvez aussi appuyer sur + au-dessus et taper vous-même le **Motif de chemin**.
3. Donnez-lui un nom, une icône et une couleur. Cochez **Tracer un itinéraire** pour avoir un chemin vers elle.
4. Sous **S'applique dans**, choisissez **Toutes les zones**, **Zone actuelle** ou une autre zone.

**Ignorer (masquer au lieu de marquer)** masque la chose. Décochez **Activée** pour désactiver une cible sans la supprimer.

<a name="quest-guide"></a>

### Guide de quêtes

Le guide de quêtes vous conduit à travers la campagne avec des itinéraires sur la carte : rouge vers l'histoire, jaune vers les objectifs secondaires utiles (points de compétence passive, épreuves du Labyrinthe), gris vers ceux que vous pouvez sauter.

- Activer ou désactiver : **Radar → Guide de quêtes → Activer le guide de quêtes** (activé par défaut). Le radar doit être activé.
- **Afficher les objectifs secondaires utiles** est activé, **Afficher les objectifs facultatifs** est désactivé par défaut.
- **Ignorer ce que le journal de quêtes indique comme fait** lit le journal de quêtes du jeu et laisse de côté les objectifs terminés.
- **Deviner les sorties inexplorées** trace des itinéraires en pointillés vers les sorties inconnues jusqu'à ce que la bonne soit trouvée.
- **Encadrer les quêtes dans la liste du jeu** encadre les quêtes à droite de l'écran dans les mêmes couleurs. **Afficher l'ordre** les numérote.
- **Chemins du guide au maximum** vaut 3 par défaut.

La progression est conservée pour chaque personnage. Si le guide montre la mauvaise étape, utilisez **Étape précédente** et **Étape suivante**. Pour revenir avant un objectif que vous avez déjà terminé, décochez d'abord **Ignorer ce que le journal de quêtes indique comme fait**. **Réinitialiser la progression de ce personnage** recommence. **Oublier les sorties apprises** efface les sorties mémorisées.

<a name="radar-status"></a>

### Le radar n'affiche rien

Ouvrez **Radar → État** et lisez les lignes **Radar**, **Terrain** et **Carte du jeu**.

| Ce qu'il dit | Quoi faire |
|---|---|
| "not reading (switched off)" (ne lit pas : désactivé) | Cochez **Activer le radar** |
| "not reading (not in game)" (ne lit pas : pas en jeu) | Entrez dans le jeu avec un personnage |
| "not reading (WGC buy mode reads no game memory)" (ne lit pas : le mode WGC ne lit pas la mémoire du jeu) | Réglez **Mode Achat** sur **Mémoire** |
| "paused while a trade runs" (en pause pendant un trade) | Attendez la fin de l'achat ou du dépôt |
| "not available for this game version" (indisponible pour cette version du jeu) | Attendez une mise à jour de POE1Fixer. Le radar utilise son propre panneau en attendant. |
| "area data not recognised (game patched?)" (données de zone non reconnues, jeu patché ?) | Attendez une mise à jour de POE1Fixer |
| Tout est lu, mais vous ne voyez rien | Vous êtes peut-être dans une ville ou un repaire avec **Masquer en ville et dans le repaire** activé, ou les deux options de carte sont désactivées |

<a name="smoother"></a>

## Lissage

Lissage (Smoother) modifie des fichiers du jeu sur votre disque : moins d'effets, plus de FPS, d'autres couleurs. Modifier les fichiers du jeu est votre propre décision et à vos propres risques. Nous ne promettons pas qu'un patch soit sans danger pour votre compte.

Pour appliquer des patchs :

1. Après une mise à jour du jeu, lancez le jeu une fois, pour que la mise à jour se termine. Puis fermez Path of Exile.
2. Ouvrez **Lissage**. Sous **Fichiers de jeu**, appuyez sur **Dossier...** et choisissez le dossier du jeu, ou sur **Fichier...** et choisissez `Content.ggpk` (jeu autonome) ou `_.index.bin` dans le dossier `Bundles2` (Steam). Le jeu autonome n'a pas de `_.index.bin`.
3. Cochez les patchs. L'engrenage à côté d'un patch ouvre ses options.
4. Appuyez sur **Appliquer les patchs sélectionnés** et attendez qu'il dise **Terminé**. Une sauvegarde est d'abord faite quand les fichiers ne sont pas patchés.
5. Lancez le jeu.

Pour revenir en arrière :

1. Fermez le jeu.
2. Appuyez sur **Annuler les changements**. Cela remet les fichiers d'origine depuis la sauvegarde.

L'application ajoute des patchs et n'en retire jamais. Pour retirer un seul patch, appuyez d'abord sur **Annuler les changements**, puis cochez les patchs que vous voulez garder et appuyez sur **Appliquer les patchs sélectionnés**.

Une mise à jour du jeu peut retirer les patchs. Réappliquez-les alors. Le programme refuse une sauvegarde qui ne correspond pas à la nouvelle version du jeu.

**Supprimer la sauvegarde** supprime l'original enregistré. Sans lui, **Annuler les changements** ne peut pas annuler les patchs : n'appuyez donc pas dessus tant que des patchs sont appliqués.

<a name="smoother-patches"></a>

### Ce que fait chaque patch

| Patch | Effet |
|---|---|
| **Coloration des Mods** | Colore les noms et les modificateurs dans le jeu comme vous le choisissez |
| **Déverrouillage Zoom** | Permet à la caméra de s'éloigner davantage ; le curseur à côté règle jusqu'où |
| **Révélation Carte** | Supprime le brouillard de guerre de la minimap ; son engrenage règle les couleurs |
| **Suppression Effets (Epk)** | Supprime des fichiers d'effets pour moins d'encombrement et plus de FPS |
| **Supprimer Brouillard** | Supprime le brouillard |
| **Suppr. Particules Env.** | Supprime la poussière, la cendre et les autres particules flottantes |
| **Supprimer Ombres** | Désactive les ombres |
| **Supprimer Éclairage** | Rend la lumière plate et uniforme |
| **Supprimer les cadavres** | Les corps morts ne sont pas dessinés |
| **Suppr. Brouillard Delirium** | Supprime le brouillard de Delirium |
| **Supprimer toutes les particules** | Supprime presque toutes les particules |
| **Filtrer Effets Compétences** | Supprime les effets des compétences que vous choisissez |
| **Désactiver Monde 3D (Écran Noir)** | Ne dessine que l'interface, pour les FPS les plus élevés |
| **Afficher la barre de vie** | Les monstres montrent toujours leur barre de vie |

**Coloration des Mods** et **Filtrer Effets Compétences** ont besoin une fois des listes du jeu : appuyez sur **Charger les données du jeu** avec le jeu fermé. Tous les patchs sont désactivés tant que vous ne les cochez pas.

**Désactiver Monde 3D (Écran Noir)** masque plus que ce que vous voulez ? Son engrenage liste les types de fichiers qu'il vide, et tous sont cochés au départ. Décochez `.dds` pour garder les images de l'interface, `.wav` et `.ogg` pour garder le son. Puis appuyez sur **Annuler les changements** et réappliquez.

<a name="smoother-problems"></a>

### Problèmes de Lissage

| Ce que vous voyez | Quoi faire |
|---|---|
| « Le jeu est en cours » | Fermez complètement le jeu et réessayez |
| « Content.ggpk / Bundles2\_.index.bin introuvable dans ce dossier » | Choisissez le dossier où le jeu est installé |
| « Mauvais jeu ? » | Vous avez choisi Path of Exile 2. Choisissez le dossier de Path of Exile 1. |
| Le jeu retélécharge ses fichiers après chaque application | Fermez le jeu, réparez les fichiers du jeu (ci-dessous), lancez le jeu une fois, fermez-le et réappliquez. Si cela continue, réinstallez le jeu. |
| Le filtre d'objets ne se charge pas après **Coloration des Mods** | Le filtre cherche des noms d'objets que vous avez changés. Retirez les objets colorés de **Coloration des Mods** et gardez les couleurs des modificateurs. Appuyez sur **Annuler les changements**, puis réappliquez. |
| Rien n'a changé dans le jeu | Vérifiez que le dossier choisi est le jeu que vous lancez, et que les patchs étaient cochés. Une mise à jour du jeu les retire : réappliquez. |
| « Aucune sauvegarde n'a été créée » | Les fichiers sont déjà patchés. Réparez les fichiers du jeu (ci-dessous), puis appuyez sur **Créer une sauvegarde**. |
| **Annuler les changements** refuse, ou le jeu ne démarre pas | Réparez les fichiers du jeu |

Pour réparer les fichiers du jeu :

- Steam : clic droit sur le jeu, Propriétés, Fichiers installés, Vérifier l'intégrité des fichiers du jeu.
- Epic : utilisez la vérification (Verify) dans le lanceur.
- Jeu autonome : exécutez `PackCheck.exe` depuis le dossier du jeu, puis lancez le jeu pour qu'il répare ce qui a été trouvé.

<a name="limited-user"></a>

## Utilisateur limité

Cet onglet lance Path of Exile sous un compte Windows séparé qui n'a pas accès au dossier de POE1Fixer : le jeu ne peut donc pas analyser vos autres programmes. La page elle-même s'intitule **Utilisateur Limité**. Nous le recommandons si vous utilisez le programme sans échanges. C'est une précaution supplémentaire, pas une promesse, et cela n'aide pas contre un bannissement pour échanges automatiques.

1. Mettez POE1Fixer dans un dossier à lui. Ce ne doit pas être la racine d'un disque, un dossier Windows, le Bureau, Téléchargements ou Documents, et le jeu ne doit pas se trouver dedans.
2. Ouvrez **Utilisateur limité**, appuyez sur **Créer Nouveau** et tapez un **Nom d'utilisateur** et un **Mot de passe** deux fois.
3. Choisissez le compte sous **Sélectionner Utilisateur**.
4. Appuyez sur **Parcourir** et choisissez le fichier du jeu. Pour Steam, choisissez `steam.exe` et quittez d'abord complètement Steam (icône de la zone de notification, Quitter).
5. Appuyez sur **Lancer le Jeu**.

**Sélectionner Utilisateur** ne liste que les comptes créés ici. Votre propre compte Windows n'y est pas : la liste est donc vide au départ.

La ligne **Processus de jeu détecté :** dit si le jeu en cours utilise le compte restreint. La ligne **Dernier lancement :** explique un démarrage raté.

Pour ne plus l'utiliser, lancez le jeu de la manière habituelle. **Supprimer** retire le compte que vous avez choisi ; son dossier de profil reste sur le disque. **Gérer Tout** liste les comptes Windows. Ne supprimez pas des comptes que vous n'avez pas créés.

Si **Lancer le Jeu** dit que le dossier ne convient pas, déplacez POE1Fixer ou le jeu comme le message le demande.

<a name="plugins"></a>

## Plugins

Les plugins ajoutent des fonctions à POE1Fixer. Les plugins de POE2Fixer ne fonctionnent pas ici.

1. Ouvrez **Extensions → Catalogue** et appuyez sur **Installer** sur le plugin voulu. Il démarre tout de suite.
2. Ouvrez **Extensions → Installées**, choisissez-le et configurez-le sous **Réglages de l'extension**.

| Commande | Ce qu'elle fait |
|---|---|
| **Exécuter les extensions** | Active ou désactive tous les plugins |
| **Activer** | Active ou désactive un plugin |
| **Autoriser les entrées** | Laisse le plugin appuyer sur des touches et cliquer dans le jeu. Désactivé tant que vous ne le cochez pas. |
| **Redémarrer** | Redémarre le plugin, aussi après des erreurs répétées |
| « Mettre à jour vers … », **Réparer** | Installe une copie nouvelle ou fraîche ; vos réglages restent |
| **Retirer** | Supprime le plugin ; ses réglages restent |
| **Réanalyser**, **Ouvrir le dossier des extensions** | Pour les plugins que vous mettez vous-même dans le dossier |

Un plugin est un programme d'un autre auteur. N'installez que des plugins d'auteurs en qui vous avez confiance.

Si un plugin ne fonctionne pas, ouvrez son **Journal récent**. « Arrêtée après des erreurs » signifie qu'il a échoué plusieurs fois : appuyez sur **Redémarrer**, puis cherchez une mise à jour.

Pour écrire votre propre plugin, partez du plugin "SDK Example" du catalogue.

<a name="passive-tree-planner"></a>

### Passive Tree Planner

Ce plugin montre un build Path of Building sur l'arbre passif du jeu lui-même.

1. Installez "Passive Tree Planner" depuis **Extensions → Catalogue**.
2. Ouvrez ses **Réglages de l'extension** et la page "Builds". Collez un code d'export Path of Building, un lien de pobb.in, pastebin.com ou poe.ninja, ou un lien d'arbre passif de pathofexile.com. Appuyez sur "Import".
3. Ouvrez l'arbre passif dans le jeu.

Ce que vous voyez : les anneaux verts sont des points à prendre, les nombres donnent l'ordre, les anneaux rouges sont des points à rembourser, les anneaux orange sont des maîtrises avec un autre effet que dans le build.

- Un build avec plusieurs arbres suit votre niveau tant que "Automatic" et "Follow my level" sont activés. Cliquez sur un arbre dans le tableau pour le choisir vous-même.
- Rien n'est dessiné tant que l'arbre passif est fermé.
- Les points des joyaux de grappe ne sont pas affichés. Les points que vous avez prévus mais pas appliqués ne comptent pas.
- "The tree data does not match the game" (les données de l'arbre ne correspondent pas au jeu) après un patch : appuyez sur "Update tree data" sur la page "Status".

Pour le désactiver, décochez **Activer**.

<a name="configuration"></a>

## Paramétrage

Ouvrez **Paramétrage → Général**.

- **Langue** : anglais, allemand, espagnol, français, japonais, coréen, portugais (Brésil), russe ou thaï. Le changement est immédiat.
- **Thème** : les couleurs du programme.
- **Échelle d'interface** : de 80 à 200 %. **Réinitialiser** revient à 100 %.

<a name="hotkeys"></a>

### Raccourcis

Ouvrez **Paramétrage → Raccourcis**.

| Action | Par défaut |
|---|---|
| **Arrêtez tous les échanges** | F12 |
| **Afficher/masquer la fenêtre du programme** | Insert |
| **Activer/désactiver le radar** | non défini |
| **Activer/désactiver AutoPot** | non défini |
| **AutoPot : déconnecter maintenant** | non défini |

Cliquez sur la touche et appuyez sur une nouvelle ; maintenez Ctrl, Maj ou Alt pour une combinaison. Échap annule. La croix à côté de la touche l'efface. Seules les touches du clavier fonctionnent. Une touche fait une seule chose : si vous donnez une touche déjà utilisée à une autre action, la première action la perd.

Les touches fonctionnent partout dans Windows, pas seulement dans le jeu. F12 dans votre navigateur arrête aussi le trade.

Si vous avez effacé la touche de la fenêtre du programme, cliquez sur l'icône de POE1Fixer près de l'horloge Windows : elle affiche de nouveau la fenêtre.

<a name="settings-files"></a>

### Réglages, autre PC, réinitialisation

Tous les réglages et recherches sont dans le dossier `Configs` à côté du programme. Une mise à jour le conserve.

- **Un autre PC ou un nouveau dossier.** Fermez le programme et copiez le dossier `Configs` dans le nouveau dossier du programme. Sur un autre PC, saisissez à nouveau la clé de licence et les cookies : ils sont enregistrés pour un seul PC. Une clé n'est pas liée à un PC, mais elle fonctionne sur un seul PC à la fois.
- **Repartir de zéro.** Fermez le programme et renommez le dossier `Configs`. Le démarrage suivant utilise les réglages par défaut.

N'envoyez jamais ce dossier à qui que ce soit. Il contient votre clé et vos cookies enregistrés.

<a name="updates"></a>

### Mises à jour

- **Paramétrage → Général → Mises à jour → Vérifier les mises à jour** cherche une nouvelle version. Quand il y en a une, la version à droite de la rangée d'onglets devient aussi un bouton.
- Appuyez sur **Mise à jour**, attendez le téléchargement, puis **Installer et redémarrer**. Le programme redémarre ; relancez vos recherches.
- **Rechercher des mises à jour au démarrage** est activé par défaut. Décochez pour désactiver la vérification.
- « Mise à jour requise » signifie que le programme ne peut pas se connecter sans la nouvelle version.

Après une mise à jour, rechargez aussi l'extension du navigateur ; voir [Mettre à jour l'extension](POE1-Trade-Bridge-FR#update).

<a name="help"></a>

## Dépannage

| Problème | Quoi faire |
|---|---|
| Le programme ne démarre pas ou se ferme aussitôt | Voir [Le programme ne démarre pas](#does-not-start) |
| La fenêtre du programme a disparu | Appuyez sur Inser, ou sur la touche que vous avez choisie pour **Afficher/masquer la fenêtre du programme**. Ou cliquez sur l'icône de POE1Fixer près de l'horloge Windows. |
| L'icône de prise est rouge | Lancez le jeu. S'il tourne, cliquez sur l'icône, appuyez sur **Actualiser** et choisissez le processus. |
| L'icône de prise reste jaune | Pointez-la et lisez la raison ; voir [Connexion au jeu](#game-connection) |
| Un onglet est verrouillé ou grisé | Voir [La fenêtre principale](#main-window) |
| Rien n'est acheté | Voir [Rien n'est acheté](#nothing-is-bought) |
| La ligne rouge « Trade arrêté » | Voir [Le trade s'est arrêté tout seul](#trade-stopped) |
| AutoPot n'appuie pas | Voir [Pourquoi un flacon n'est pas pressé](#autopot-tiles) |
| Le radar est vide | Voir [Le radar n'affiche rien](#radar-status) |
| Cela fonctionnait jusqu'à un patch du jeu | Attendez une mise à jour de POE1Fixer. En attendant, le trade peut fonctionner avec le **Mode Achat** **WGC**. |

<a name="does-not-start"></a>

### Le programme ne démarre pas

1. Décompressez toute l'archive dans un nouveau dossier. Le programme ne fonctionne pas depuis l'intérieur de l'archive.
2. Regardez dans l'antivirus, Windows Defender aussi. S'il a supprimé un fichier, ajoutez le dossier du programme à ses exceptions et décompressez à nouveau l'archive. Defender peut se réactiver tout seul.
3. Redémarrez le PC et lancez `POE1Fixer.exe`. Accordez les droits d'administrateur.
4. "could not start its graphics" (impossible de démarrer les graphismes) signifie : mettez à jour le pilote de la carte graphique.

S'il se ferme toujours, indiquez au support votre version de Windows, l'antivirus et le texte exact du message.

<a name="sign-in-problems"></a>

### Problèmes de connexion

| Titre du message | Quoi faire |
|---|---|
| « Aucune clé de licence saisie » | Collez la clé, puis appuyez sur **Payant**. Sans clé, appuyez sur **Gratuit**. |
| « Cette clé de licence n'est pas reconnue » | Copiez à nouveau la clé depuis votre achat, sans espaces |
| « Votre licence a expiré » | Renouvelez-la, ou appuyez sur **Gratuit** |
| « Cette clé de licence est gelée », « Cette clé de licence est bloquée », « Clé désactivée », « Ce PC est bloqué » | Contactez le support |
| « L'horloge de votre PC est erronée » | Dans Windows, ouvrez Date et heure et activez « Régler l'heure automatiquement » |
| « Aucune connexion au serveur » | Votre licence est bonne. Vérifiez Internet, le VPN, le proxy et le pare-feu. |
| « Le serveur n'a pas répondu », « Le serveur n'a pas pu vous connecter », « Le service est temporairement indisponible » | Rien ne cloche avec votre clé. Réessayez dans quelques minutes. |
| « Impossible d'établir une connexion sécurisée », « La connexion n'est pas fiable » | Désactivez pour POE1Fixer l'analyse HTTPS de l'antivirus, un proxy ou un VPN |
| « La version gratuite est désactivée » | Connectez-vous avec une clé, ou réessayez plus tard |
| « Une mise à jour est nécessaire » | Installez la mise à jour proposée |
| « La mise à jour proposée n'a pas pu être vérifiée » | Téléchargez à nouveau POE1Fixer sur [poefixer.trade](https://poefixer.trade/download/latest?product=poe1) |
| « Le serveur et POE1Fixer n'ont pas pu se mettre d'accord » | Réessayez sous peu. Si cela continue, téléchargez la dernière version. |
| "This key is now in use on another computer" (cette clé est maintenant utilisée sur un autre ordinateur) | Une clé fait tourner un seul programme à la fois, POE1Fixer et POE2Fixer confondus. Le démarrage le plus récent ferme le plus ancien. Fermez l'autre programme ou l'autre PC, puis redémarrez. |
| « Impossible de lire l'ID matériel de ce PC » | Fermez le programme, faites un clic droit dessus et choisissez « Exécuter en tant qu'administrateur » |
| « La connexion n'a pas pu démarrer », « La connexion a été refusée » | Réessayez et redémarrez le programme. Si cela continue, envoyez au support le code du message. |

**Réessayez** répète la connexion.

<a name="game-connection"></a>

### Connexion au jeu

| La raison dans l'icône de prise | Quoi faire |
|---|---|
| "this game version is not supported yet" (version du jeu pas encore prise en charge) | Le jeu a été patché. Attendez une mise à jour de POE1Fixer. |
| « Windows a refusé l'accès au processus » | Lancez POE1Fixer en tant qu'administrateur |
| "its modules cannot be read yet" (ses modules ne peuvent pas encore être lus) | Normal pendant quelques secondes au démarrage du jeu |
| "the selected process is not the game" (le processus choisi n'est pas le jeu) | Cliquez sur l'icône et choisissez **Automatique (recommandé)** |
| "the process has exited" (le processus s'est terminé) | Relancez le jeu |

L'icône de prise est verte, mais rien ne s'affiche dans le jeu : mettez le jeu en "Windowed Fullscreen" (plein écran fenêtré) dans ses propres options graphiques. En plein écran exclusif, rien ne peut s'afficher par-dessus.

<a name="nothing-is-bought"></a>

### Rien n'est acheté

Vérifiez dans cet ordre :

1. L'icône de prise est verte et le personnage est dans le jeu.
2. La recherche affiche **Surveillance**. Si elle affiche un temps d'attente, attendez. Si elle est sur **Arrêté**, appuyez sur lecture.
3. Il n'y a pas de ligne rouge « Trade arrêté ». S'il y en a une, corrigez la raison et appuyez sur **Reprendre**. **En pause** nécessite un arrêt puis un nouveau démarrage ; voir [La liste des recherches](#search-list).
4. Ouvrez la recherche dans le navigateur. De nouvelles annonces apparaissent-elles vraiment ? Un objet rare peut ne pas apparaître pendant des heures.
5. L'engrenage de la recherche : les **Filtres de Profit** autorisent la monnaie et le prix.
6. **Échange → Limites de dépenses** : aucune règle n'affiche **ATTEINT**.
7. La monnaie est dans l'inventaire du personnage, pas seulement dans le coffre. Le personnage a de l'or pour les voyages et de la place libre, et joue dans la ligue de la recherche.
8. Le navigateur, ou les cookies, utilisent le même compte que le jeu.
9. Ouvrez les **Journaux d'échange**. **Très demandé**, **Téléport échoué** et **Achat échoué** signifient le plus souvent que d'autres acheteurs ont été plus rapides ; c'est normal pour les objets bon marché et populaires. Aucune entrée du tout signifie que la recherche n'a rien trouvé ou n'est pas connectée.

<a name="trade-stopped"></a>

### Le trade s'est arrêté tout seul

Une ligne rouge « Trade arrêté » nomme la raison. Corrigez-la, puis appuyez sur **Reprendre** à côté.

| Raison | Quoi faire |
|---|---|
| « restriction du compte (niveau de personnage inférieur à 25) » | Faites le trade avec un personnage de niveau 25 ou plus |
| « Réserve pleine » | Libérez de la place, ajoutez des onglets, ou choisissez **Utilisez n'importe quel onglet gratuit** |
| « Le dépôt dans la réserve échoue à répétition » | Vérifiez que le coffre est dans le repaire et que les noms d'onglets de **Cibler les onglets de réserve** existent toujours |
| « Échec de la reconnexion » | Connectez-vous vous-même au jeu |
| « Déconnexion d'urgence » | AutoPot a déconnecté le personnage. Rentrez dans le jeu. |
| « arrêt de sécurité » | Lisez la raison dans les dernières lignes des **Journaux Système** |

Une fenêtre « Mauvais compte » signifie que le navigateur ou les cookies appartiennent à un autre compte que le jeu. Connectez-vous au site de trade avec le même compte et redémarrez les recherches.

<a name="trade-errors"></a>

### Erreurs du site de trade

| Message | Quoi faire |
|---|---|
| « Cookie de session requis », « POESESSID est absent » | Appuyez sur **Ouvrir les paramètres** et saisissez le POESESSID. Voir [Cookies de trade](POE1-Trade-Cookies-FR). |
| « Votre session sur le site de commerce est invalide ou expirée » | Reconnectez-vous au site de trade et copiez un nouveau POESESSID |
| « Attente : …s » sous **État** (limite de débit) | Le site de trade demande une pause. Attendez la fin du temps ; les recherches reprennent toutes seules. Faites tourner moins de recherches à la fois : le site autorise environ 20 recherches en direct par compte, et les recherches ouvertes dans votre navigateur comptent aussi. |
| « La connexion a échoué après 5 tentatives » | La session est probablement terminée. Reconnectez-vous au site de trade, copiez un nouveau POESESSID et appuyez sur lecture. |
| « Impossible d'ajouter », « Non enregistré » | Collez l'adresse d'une recherche du site de trade de Path of Exile 1. Lancez d'abord la recherche là-bas : l'adresse contient alors `/trade/search/`, la ligue et un long code. Un lien de Path of Exile 2 ne convient pas. |
| « Ce lien est incomplet ou endommagé » | Copiez à nouveau l'adresse entière depuis le navigateur et collez-la avec le bouton stylo |
| « Trop long » | Retirez quelques filtres sur le site de trade et copiez de nouveau l'adresse |
| HTTP 403 | Passez la vérification du navigateur du site, puis saisissez de nouveaux cookies |
| HTTP 404 | La recherche ou la ligue n'existe plus. Faites une nouvelle recherche. |
| « Le site d’échange … est inaccessible » | Vérifiez le site dans le navigateur, puis le pare-feu, l'antivirus et le VPN |
| « L'extension de navigateur n'est pas connectée », « Extension Trade Bridge obsolète » | Voir [l'aide de Trade Bridge](POE1-Trade-Bridge-FR#help) |
| « La bibliothèque du client TLS est absente » | L'antivirus a peut-être supprimé un fichier. Décompressez à nouveau POE1Fixer. |

<a name="update-errors"></a>

### Erreurs de mise à jour

| Message | Quoi faire |
|---|---|
| « Impossible d'atteindre le serveur de mise à jour » | Vérifiez la connexion et réessayez |
| « Le téléchargement est corrompu » | Réessayez |
| « Espace disque disponible insuffisant » | Libérez de la place sur le disque |
| « La mise à jour a échoué et la version précédente a été restaurée » | Vous pouvez continuer. Réessayez plus tard, ou téléchargez le programme sur [poefixer.trade](https://poefixer.trade/download/latest?product=poe1). |
| « POE1Fixer.exe n'a pas pu être restauré » | Renommez `POE1Fixer.exe.bak` en `POE1Fixer.exe` |

<a name="ask-for-help"></a>

### Demander de l'aide

Le support répond sur [Discord](https://discord.gg/ysg64jfG62). Écrivez :

- que vous utilisez POE1Fixer, et la version affichée à droite de la rangée d'onglets ;
- ce que vous avez fait, ce que vous attendiez et ce qui s'est passé ;
- le texte exact du message et l'heure du problème.

Pour un achat, ouvrez l'entrée dans les **Journaux d'échange** et envoyez son résultat et ses étapes. Pour tout le reste, ouvrez les **Journaux Système**, appuyez sur **Exporter** peu après le problème et envoyez le fichier quand le support le demande. **Taille du tampon** dit combien de lignes sont conservées.

N'envoyez jamais votre clé de licence, vos mots de passe, vos codes de connexion, votre POESESSID ni d'autres cookies. Masquez-les sur les captures d'écran.

<a name="tradenode"></a>

## TradeNode pour POE1

TradeNode est un service à part avec son propre abonnement. Il fait tourner votre compte Path of Exile 1 pour vous : aucun programme, aucun jeu et aucun ordinateur allumé ne sont nécessaires. Vous le configurez dans un panneau web.

Une clé POE1Fixer n'inclut pas TradeNode, et TradeNode n'inclut pas POE1Fixer. Voir le [guide de TradeNode](TradeNode-FR).

[Retour au sommaire](#contents) · [Toutes les langues](Home) · [Trade Bridge pour POE1Fixer](POE1-Trade-Bridge-FR) · [Cookies de trade pour POE1Fixer](POE1-Trade-Cookies-FR)
