# Guide d’utilisation de POEFixer

[Toutes les langues](Home) · [Trade Bridge](Trade-Bridge-FR) · [Cookies de commerce](Trade-Cookies-FR)

Choisissez ce que vous voulez faire. Vous n’avez pas besoin de lire tout le guide.

<a name="contents"></a>

| Je veux… | Ouvrir |
|---|---|
| Configurer POEFixer | [Démarrage rapide](#quick-start) |
| Trouver et acheter des objets | [Commerce](#trade) |
| Commercer avec le jeu fermé | [Packages](#packages) |
| Commercer avec mon ordinateur éteint | [TradeNode](#tradenode) |
| Échanger des monnaies automatiquement | [Marché d'échange](#currency-exchange) |
| Voir les cartes, itinéraires et récompenses | [Cartes et affichages](#maps) |
| Configurer les flacons ou la fabrication | [Automatisation](#automation) |
| Ajouter des plugins pour le butin, les prix et plus | [Plugins](#plugins) |
| Modifier les prix, la langue ou les alertes | [Réglages](#settings) |
| Résoudre un problème | [Dépannage](#help) |

Ce guide concerne Path of Exile 2. Certaines fonctions nécessitent une licence particulière. Les noms en **gras** désignent les boutons ou rubriques à chercher dans l’application.

<a name="quick-start"></a>

## Démarrage rapide

1. Ouvrez POEFixer et installez la mise à jour proposée. Tant qu’une mise à jour est disponible, la version à l’extrémité droite de la rangée d’onglets devient un bouton de mise à jour.
2. Après votre connexion, POEFixer télécharge les données du jeu dont il a besoin. Le premier démarrage les télécharge une fois ; un bandeau au-dessus des onglets montre la progression ([Données du jeu](#game-data)).
3. Ouvrez **Paramètres → Paramètres** pour choisir la langue du programme et régler la taille de l’interface. POEFixer détecte lui-même la langue du jeu ([Langue du programme et du jeu](#languages)).
4. Pour les cartes, les barres de vie et les autres affichages en jeu, lancez PoE 2 et entrez en jeu avec votre personnage.
5. Appuyez sur **Insert** pour afficher ou masquer le menu de POEFixer, sauf si vous avez changé cette touche.
6. Activez la fonction souhaitée. Commencez avec les réglages par défaut et ne modifiez que ce dont vous avez besoin.

Pour le commerce, choisissez la configuration qui vous convient :

| Configuration | Que faut-il laisser ouvert ? | Guide |
|---|---|---|
| Commerce par la fenêtre du jeu | POEFixer et le jeu | [Commerce](#trade) |
| Packages | POEFixer ; aussi le navigateur avec Trade Bridge | [Packages](#packages) |
| TradeNode hébergé | Le service continue après la fermeture du panneau et l’arrêt de votre ordinateur | [TradeNode](#tradenode) |

Avant de lancer des achats automatiques, ouvrez **Raccourcis** et attribuez une touche pour arrêter le commerce. Aucune touche d’arrêt du commerce n’est définie par défaut.

<a name="trade"></a>
<a name="3-trade"></a>
<a name="2-trade"></a>
<a name="2-trade-cookies"></a>
<a name="1-login-trade-browser"></a>

## Commerce

Deux réglages de commerce se trouvent dans **Échange → Paramètres** :

- **Méthode de scan** détermine comment les achats sont effectués. Choisissez **Mémoire (Mode Utilisateur)** pour commercer avec PoE 2 ouvert, ou **Paquets (Snipe par paquets)** avec le jeu fermé.
- **Source des données de trade** établit la connexion au site de commerce. **Extension de navigateur** utilise [Trade Bridge](Trade-Bridge-FR). **Intégré (tls-client)** utilise les [cookies de commerce](Trade-Cookies-FR).

L’option **Agent TLS distant** se connecte au site par un agent configuré séparément. Ce n’est pas le service TradeNode hébergé.

### Lancer votre première recherche

1. Configurez [Trade Bridge](Trade-Bridge-FR) ou les [cookies de commerce](Trade-Cookies-FR).
2. Ouvrez le [site de commerce officiel de PoE 2](https://www.pathofexile.com/trade2/) dans votre navigateur. Connectez-vous au compte avec lequel vous allez commercer.
3. Sélectionnez la bonne ligue. Définissez les filtres d’objets et un prix que vous acceptez de payer, puis lancez la recherche.
4. Copiez l’adresse complète de la recherche depuis le navigateur.
5. Dans POEFixer, ouvrez **Échange → Liens** et cliquez sur **+** au-dessus des recherches. Collez l’adresse, donnez un nom clair à la recherche et cliquez sur **Suivre URL**.
6. Vérifiez que votre personnage possède des monnaies, assez d’or et de la place pour les achats.
7. Lancez cette recherche avec son bouton de lecture. Vérifiez son état et **Journaux d'échange**.

Commencez par une recherche précise. Ajoutez-en d’autres après avoir vérifié la première.

### Live Search ou Manual Buy

- **Live Search** surveille les nouvelles annonces correspondant à votre recherche.
- **Achat manuel** achète parmi les résultats déjà disponibles. Cliquez sur le panier à côté d’une recherche, puis choisissez un nombre d’objets ou **Acheter TOUT ce qui est listé**.

Les deux options peuvent acheter automatiquement une fois lancées. **Acheter TOUT ce qui est listé** peut acheter beaucoup d’objets : vérifiez d’abord la recherche et vos monnaies disponibles.

Arrêtez une recherche avec son bouton d’arrêt. Chaque groupe a ses boutons de démarrage et d’arrêt ; voir [Groupes, ordre, export et import](#trade-groups). Arrêtez les recherches en direct avant Manual Buy ; laissez Manual Buy se terminer avant de les relancer.

Ouvrez les réglages d’une recherche pour modifier ses [filtres de monnaies](#currency-filters) et ses options d’achat. Ses journaux montrent ses résultats ; le bouton de presse-papiers au-dessus des recherches ouvre l’historique regroupé.

<a name="currency-filters"></a>

### Filtres de monnaies

Le bouton en forme d’engrenage d’une recherche ouvre **Config Recherche**. Ses **Filtres de Profit** comptent une ligne par devise :

1. Cliquez sur **Ajouter une devise**, puis choisissez la devise dans la liste de la ligne. La liste montre chaque devise dans laquelle le jeu affiche des prix, avec son icône. Une devise déjà utilisée par une autre ligne n’est pas proposée.
2. Réglez **Min** et **Max** : le prix le plus bas et le plus haut que vous payez dans cette devise. 0 signifie sans limite.
3. Cochez **Appliquer** pour utiliser la ligne. Le bouton × supprime la ligne.

Tant qu’une ligne est cochée, la recherche n’achète que les objets dont le prix est dans une devise cochée et dans les limites de cette ligne. Sans ligne cochée, elle achète à n’importe quel prix. Une recherche peut avoir jusqu’à 8 lignes de devises.

<a name="trade-groups"></a>

### Groupes, ordre, export et import

- Créez un groupe avec le bouton dossier avec un plus au-dessus des recherches. Un nouveau groupe s’ajoute à la fin et garde sa place ; un groupe sans recherche reste jusqu’à ce que vous le supprimiez.
- Faites glisser une recherche par la poignée à points devant son nom : déposez-la sur une autre recherche pour la placer à cet endroit, ou sur l’en-tête d’un groupe pour la mettre dans ce groupe, même s’il est replié ou vide. Pour retirer une recherche de son groupe, déposez-la sur l’en-tête **Non groupé** à la fin ; si aucune recherche n’est hors groupe, une bande prévue pour cela y apparaît pendant le glisser. Faites glisser un groupe par la poignée devant son en-tête pour changer l’ordre des groupes. L’ordre est enregistré.
- Le bouton à curseurs d’un groupe (**Paramètres du groupe**) le renomme, le copie dans le presse-papiers avec **Exporter le groupe** ou le supprime avec **Supprimer le groupe et ses recherches** : cliquez deux fois sur ce bouton ; après le premier clic, il indique combien de recherches seront supprimées. Les recherches du groupe en cours d’exécution sont d’abord arrêtées. Un nom déjà utilisé par un autre groupe est refusé. Avec **Intégré (tls-client)** et **Agent TLS distant**, **Paramètres du groupe** contient aussi la **POESESSID** propre au groupe ; consultez [POESESSID d’un groupe](Trade-Cookies-FR#group-poesessid). Avec plusieurs agents TLS distants, **Paramètres du groupe** choisit aussi l’**Agent** du groupe ; consultez [Plusieurs agents](Trade-Bridge-FR#several-agents). Avec **Intégré (tls-client)**, **Se connecter via** dans **Paramètres du groupe** choisit une adresse de ce PC pour les recherches en direct et le chargement des annonces du groupe (utile avec plusieurs connexions réseau ou une seconde IP) ; les achats utilisent toujours la connexion habituelle. Si cette adresse disparaît, les recherches du groupe s’arrêtent et affichent **Adresse absente** au lieu d’utiliser une autre adresse.
- Le bouton d’export au-dessus des recherches (**Exporter tous les groupes et recherches**) copie tous les groupes et recherches dans le presse-papiers. Le bouton d’import (**Importer des recherches**) ouvre une fenêtre : collez-y ce texte (Ctrl+V ou **Coller depuis le presse-papiers**), vérifiez l’aperçu des groupes, des recherches à ajouter et des entrées ignorées, puis cliquez sur **Importer**.
- L’import complète ce que vous avez : un groupe du même nom reçoit les nouvelles recherches, les nouveaux groupes s’ajoutent à la fin, et les recherches que vous avez déjà ainsi que les adresses qui ne sont pas des recherches du site de commerce de PoE 2 sont ignorées. Les recherches importées ne sont pas démarrées. La POESESSID, l’état d’exécution et les statistiques ne font jamais partie du texte. Le panneau TradeNode importe le même texte, mais seulement ses adresses www.pathofexile.com. La fenêtre d’import prend du texte collé : pour reprendre un fichier enregistré par le panneau TradeNode, ouvrez-le dans un éditeur de texte et copiez son texte.
- Faites un clic droit sur le nom d’une recherche et choisissez un groupe sous **Déplacer vers le groupe** pour la déplacer sans la faire glisser.

<a name="auto-stash"></a>

### Ranger automatiquement les achats

Ouvrez les réglages Auto-Stash dans **Échange → Paramètres**.

1. Activez **Auto-Stash**.
2. Dans **Déposer dans**, choisissez votre réserve personnelle ou celle de guilde.
3. Ajoutez les noms des onglets de destination dans l’ordre souhaité.
4. Choisissez le taux de remplissage de l’inventaire qui déclenche le dépôt.
5. Marquez les cases d’inventaire à conserver. Les objets des cases protégées ne sont pas déposés.
6. Pour réapprovisionner les monnaies, choisissez **Réapprovisionner la devise depuis**, ajoutez les onglets sources et définissez les cases de monnaies.
7. Choisissez quoi faire quand les onglets de destination sont pleins : arrêter ou utiliser un autre onglet adapté.

Le dépôt et le réapprovisionnement peuvent utiliser des réserves différentes. Chacune possède sa liste d’onglets. Ces choix fonctionnent aussi dans Packages.

Les quatre colonnes de droite de l’inventaire sont réservées aux nouveaux achats. Vous pouvez protéger jusqu’à 40 cases à gauche. Le pourcentage de remplissage s’applique à l’espace restant pour les achats.

Pour le commerce par la fenêtre du jeu, gardez la réserve choisie accessible dans votre repaire. Si vous utilisez celle de guilde, placez-la aussi dans le repaire. Si le dépôt s’arrête, vérifiez les noms des onglets, la place libre et l’accès à la réserve.

<a name="spend-limit"></a>
<a name="4-spend-limit"></a>

### Limiter les dépenses

Ouvrez **Échange → Limite de dépenses**.

Créez une règle, choisissez la monnaie et la limite, puis appliquez-la aux recherches concernées. Vérifiez le total actuel de la règle avant de démarrer. Ne réinitialisez le compteur que si vous voulez recommencer à compter.

Un achat déjà en cours peut se terminer avant qu’une recherche se mette en pause à sa limite. Définissez aussi le filtre de prix de chaque recherche et prévoyez une marge pour cet achat.

[Retour au sommaire](#contents)

<a name="currency-exchange"></a>

### Commercer au marché d'échange

Ouvrez **Échange → Marché d'échange**. POEFixer place seul des ordres d'achat et de vente au marché d'échange du jeu, entre deux achats ou de façon autonome, récupère ce qui est terminé et le range au coffre.

Le marché d'échange fonctionne en Memory et en Packages. En Memory il clique dans la vraie fenêtre du marché : il attend donc que le personnage soit dans un repaire, que le jeu soit la fenêtre active et que vous n'ayez pas touché la souris ni le clavier depuis 10 secondes, et il s'efface devant tout achat ; la page indique ce qu'il attend. Une clé Standard voit la page verrouillée quand Packages est choisi. Le personnage doit être dans un repaire avec un PNJ d'échange.

1. Ouvrez **Règles** et appuyez sur **Ajouter une règle**. Choisissez **Vente**, **Achat** ou **Revente**, l'objet, sa contrepartie et la quantité.
2. Fixez le prix : **Prix exact** ou **Pourcentage du marché**. Une revente achète d'abord, puis vend ce qu'elle a reçu avec l'écart choisi.
3. Facultatif : limitez la quantité par jour et, sous **Quand**, ajoutez des plages horaires avec leurs jours et heures. Une plage peut avoir son propre prix.
4. La ligne sous l'éditeur montre l'ordre que la règle placera, ou ce qui ne va pas. Appuyez sur **Enregistrer**.
5. Avec **Démarrer avec le commerce**, le marché tourne quand le commerce tourne, tant qu’une règle est active. Appuyez sur **Démarrer sans commerce** pour le lancer seul.

**Options** regroupe la vérification du marché (toutes les 5 minutes par défaut), la réserve d'or et la limite quotidienne, les emplacements gardés libres, la récupération et la liste des onglets de coffre. Les ordres ne font jamais passer l'or sous votre réserve ni sous le minimum de commerce plus 50 000. Un onglet plein déclenche une notification et le suivant prend le relais. Avec peu de place, le marché récupère en plusieurs passages et ne touche pas aux cases protégées.

**Ordres** montre chaque ordre avec son exécution et un bouton Fermer ou Récupérer. Fermer perd les frais en or. **Planning** montre la semaine d'un coup d'œil et **Historique** montre les événements avec les totaux du jour et de la semaine. Pour choisir quels événements vous notifient, ouvrez **Paramètres → Notifications**.

[Retour au sommaire](#contents)

<a name="packages"></a>

## Packages : commercer avec le jeu fermé

Packages connecte votre personnage depuis POEFixer. Vous pouvez fermer le jeu, mais **POEFixer doit rester ouvert**. Avec Trade Bridge, laissez aussi le navigateur ouvert.

### Se connecter

1. Arrêtez les recherches actives et ouvrez **Échange → Paramètres**.
2. Sélectionnez **Paquets (Snipe par paquets)** comme méthode de scan.
3. Renseignez **E-mail du compte** et **Mot de passe**. Utilisez le même compte de jeu que sur le site de commerce.
4. Choisissez **Se souvenir sur cet ordinateur** si vous souhaitez conserver les identifiants pour plus tard.
5. Cliquez sur **Se connecter**. Si demandé, saisissez le code reçu par e-mail et cliquez sur **Valider**.
6. Choisissez votre personnage avec **Jouer** si la liste apparaît.
7. Attendez **personnage en ligne - prêt à échanger**, puis lancez une recherche dans **Échange → Liens**.

La connexion au site de commerce reste nécessaire. Se connecter à Packages ne remplace ni [Trade Bridge](Trade-Bridge-FR) ni les [cookies de commerce](Trade-Cookies-FR).

Une seule session de jeu peut utiliser le compte à la fois. Avant de jouer avec ce compte dans le client normal, arrêtez le commerce et déconnectez Packages avec **Déconnecter**.

### Maintenir le commerce actif

- **Reconnexion automatique** peut reconnecter le personnage après une coupure. Une demande de code par e-mail ou de choix du personnage nécessite toujours votre intervention.
- **Renouveler l'instance du refuge (après la connexion et toutes les heures)** (sous **Reconnexion automatique**, activé par défaut) : après chaque connexion, le personnage passe une fois dans une nouvelle instance de son propre refuge avant tout achat, pour que les achats partent d’un serveur de jeu proche de la passerelle de connexion. Ensuite, toutes les heures, tant que le personnage attend dans son propre refuge, il passe à nouveau dans une nouvelle copie du refuge, jusqu’à ce que la copie soit sur un autre serveur de jeu (10 essais au maximum). Le renouvellement horaire attend un moment calme et ne renvoie jamais le personnage chez lui pour cela. Les recherches en direct sont en pause et les achats attendent quelques secondes pendant ce temps. Un personnage connecté hors de son refuge reste où il est.
- **Or minimum** arrête et déconnecte Packet Trade quand l’or est insuffisant. Récupérez de l’or avec le personnage avant de vous reconnecter.
- **Waiting for gold balance** signifie que POEFixer attend le solde actuel. Patientez ; cela ne veut pas dire que vous n’avez plus d’or.
- **Auto-Stash** et le réapprovisionnement en monnaies fonctionnent sans fenêtre de jeu. Configurez-les comme indiqué [plus haut](#auto-stash).
- Si **Auto-Stash** est désactivé, Packet Trade s’arrête quand l’inventaire n’a pas de place pour l’objet en cours d’achat. Cet objet n’est pas acheté et aucune monnaie n’est dépensée pour lui. POEFixer affiche la notification **Pas de place pour l'objet : trade arrêté** ; si l’événement **Échange arrêté** est activé, Discord ou Telegram vous préviennent aussi. Libérez de la place dans l’inventaire en jeu (ou activez **Auto-Stash**), puis cliquez sur **Reprendre** dans **Échange → Liens**.
- Si la zone d’un vendeur n’est pas encore prise en charge, l’achat peut être ignoré. Consultez le journal de l’objet et essayez d’autres annonces.

L’état en ligne indique que le personnage est connecté. Le journal d’achat indique si l’objet a réellement été acheté.

<a name="tradenode"></a>

## TradeNode : commercer avec votre ordinateur éteint

TradeNode est le service de commerce hébergé. Vous le gérez dans le panneau web ; POEFixer n’a pas besoin de tourner sur votre ordinateur.

### Configurer un compte

1. Ouvrez **Billing** dans le panneau et cliquez sur **Buy 30 days**, ou utilisez un code d’abonnement. Un compte du panneau a un seul abonnement et un seul compte de jeu.
2. Ouvrez **Game accounts → Add a game account**.
3. Entrez un nom, l’adresse e-mail et le mot de passe du compte de jeu. Dans **Server**, choisissez la région de connexion du jeu.
4. Cliquez sur **Add account**. L’abonnement est associé automatiquement au compte de jeu.
5. Cliquez sur **Start**. Répondez aux éventuelles demandes de code par e-mail ou de choix du personnage.
6. Ouvrez **Trade** et sélectionnez ce compte.
7. Collez la **POESESSID** de ce compte dans son champ, puis cliquez ailleurs pour enregistrer. Consultez la [procédure de copie](Trade-Cookies-FR#copy).
8. Utilisez le bouton loupe avec un plus (**Add a search**) pour ajouter une recherche de la bonne ligue. Commencez par une seule, puis ouvrez **Trade Logs** avec le bouton document (**Trade log of this account**).

Pour prolonger, cliquez sur **Renew for 30 days** dans **Billing** ou utilisez un code : chaque fois, 30 jours sont ajoutés, même après l’expiration de l’abonnement. Pour passer à un autre compte de jeu, cliquez sur **Stop & release** sur l’ancien, puis supprimez-le et ajoutez le nouveau ; l’abonnement passe au nouveau compte.

Si le support gèle votre abonnement, **Billing** et le compte de jeu indiquent qu’il est gelé par le support. Tant qu’il est gelé, le compte de jeu reste arrêté et ne peut pas être démarré. Les jours restants sont conservés et recommencent à s’écouler dès que le support le dégèle. Vous pouvez toujours renouveler un abonnement gelé ; les 30 jours s’ajoutent aux jours conservés.

Les réglages s’enregistrent automatiquement. Utilisez le bouton dossier avec un plus (**Add a group**) pour organiser les recherches ; chaque compte de jeu accepte jusqu’à 100 recherches.

Faites glisser une recherche ou un groupe par sa poignée pour changer l’ordre, ou déposez une recherche sur l’en-tête d’un autre groupe pour l’y déplacer ; une poignée qui a le focus se déplace aussi avec les flèches haut et bas du clavier. Déposez une recherche sur **Ungrouped** pour la retirer de son groupe ; si aucune recherche n’est hors groupe, une bande prévue pour cela apparaît à la fin pendant le glisser. L’ordre est enregistré. La roue dentée d’un groupe (**Group settings**) contient son nom, sa propre POESESSID (**POESESSID for this group** : les recherches en direct et le chargement des annonces du groupe l’utilisent, les achats utilisent la POESESSID du compte ; jusqu’à 10 groupes), **Export group** et **Delete group and its searches** ; la suppression demande une confirmation qui indique combien de recherches partent et que celles en cours s’arrêtent, et **Keep it** l’annule. Une clé grise dans l’en-tête d’un groupe signale sa propre POESESSID ; une clé rouge signifie que le site de commerce l’a refusée : les recherches de ce groupe ont été arrêtées, collez donc une nouvelle POESESSID et relancez le groupe. Consultez [POESESSID d’un groupe](Trade-Cookies-FR#group-poesessid). **Export group** et le bouton flèche vers le bas (**Export all groups and searches**) enregistrent un fichier que vous pouvez importer sur n’importe quel compte, ou dont vous pouvez coller le texte dans l’import de POEFixer ; le bouton flèche vers le haut (**Import searches**) ajoute des recherches depuis un tel fichier ou depuis un texte collé. Les recherches que le compte possède déjà sont ignorées, les recherches importées restent arrêtées, et un import qui dépasserait 100 recherches ou 100 groupes est refusé. La POESESSID ne fait jamais partie de l’export.

Les boutons de **Trade** sont des icônes ; survolez-en un pour voir son nom. Le bouton lecture à côté du compte ou d’un groupe (**Start every search of this account** / **Start every search in this group**) lance toutes ses recherches ; tant que l’une d’elles tourne, il devient un bouton stop qui les arrête. Chaque ligne de recherche comporte lecture/stop, un crayon (**Edit this search**), un document (**Log for this search**) et une corbeille (**Remove this search**). La roue dentée d’un groupe ouvre ses paramètres. La corbeille des compteurs (**Clear these totals** / **Clear this search’s counters**) les remet à zéro ; cliquez deux fois pour confirmer.

Configurez Auto-Stash, le réapprovisionnement, les cases protégées et la protection liée à l’or dans les réglages de commerce du compte. Gardez assez de monnaies et d’or pour les recherches activées. Si **Auto-stash** est désactivé, le commerce s’arrête quand l’inventaire n’a pas de place pour l’objet en cours d’achat ; libérez de la place en jeu puis cliquez sur **Resume**, ou activez **Auto-stash** (l’enregistrement de la modification relance le commerce).

Vous pouvez fermer le panneau après la configuration. Pour jouer vous-même avec le même compte, sélectionnez d’abord **Stop & release**. Vos recherches en direct restent alors connectées et affichent **Paused** ; elles reprennent aussitôt quand vous cliquez sur **Start** et que le service a de nouveau le compte en jeu. Il en va de même pendant que le service reconnecte le compte de lui-même après une coupure de la session de jeu. Si le service n’a pas de nouveau le compte en jeu dans les 10 minutes, les recherches sont désactivées et vous recevez une notification **Searches stopped** ; relancez-les ensuite vous-même.

Si le panneau indique que le compte attend son affectation ou n’est pas prêt, suivez le message ou contactez l’assistance. Le serveur de commerce vous est attribué.

<a name="maps"></a>

## Cartes et affichages

Ces fonctions s’utilisent avec PoE 2 ouvert. Activez seulement les informations que vous voulez voir.

<a name="radar"></a>
<a name="7-radar-poe-2"></a>

### Superposition de la carte : trouver des éléments sur la carte

1. Ouvrez **Radar** et activez-le.
2. Choisissez les monstres, coffres, sorties et autres objets à afficher.
3. Réglez la taille des icônes, les libellés et les couleurs.
4. Utilisez **Objets** pour trouver un objet ou ajouter un itinéraire vers lui.

Vous pouvez afficher les chemins praticables et enregistrer des filtres d’objets. Ajoutez une salle comme destination depuis la carte si vous voulez un itinéraire vers une salle plutôt que vers un seul objet.

Dans **Feux follets d'Azmeri**, choisissez les marqueurs de feux follets souhaités. Les options du Wildwood peuvent afficher la lumière restante, les feux follets qui la rechargent, les bombes lumineuses et les chemins vers ces aides. Pour déplacer la jauge de lumière, ouvrez le menu POEFixer et faites-la glisser. La roue dentée de la jauge permet aussi de la verrouiller ou de la sortir du jeu ([Organiser les fenêtres d’information](#info-windows)).

<a name="expedition"></a>

### Expedition : planifier les explosifs et comparer les récompenses

Ouvrez **Radar → Grand Expedition**.

- **Paramètres du planificateur** permet de choisir les priorités et les éléments à éviter. Examinez l’itinéraire proposé avant de placer les explosifs.
- **Récompenses** liste les récompenses découvertes et leur valeur estimée. Choisissez la rencontre actuelle ou toutes les récompenses découvertes.
- Une fenêtre de récompenses séparée est facultative. Utilisez-la pour garder la liste à côté du jeu plutôt que dans le menu.

Le total compte une récompense choisie ou la meilleure disponible par monolithe, sans additionner toutes les possibilités. Un prix inconnu n’est pas une récompense sans valeur. Les entrées déjà vues peuvent rester affichées lorsque vous vous éloignez.

Sur les cartes normales, **Rayon des cibles sur les cartes normales** définit la distance à laquelle le planificateur cherche des cibles. Augmentez-la si vos cibles manquent ; réduisez-la si le chemin inclut une expédition voisine. Cela ne modifie pas les Grand Expeditions.

**En attente du nombre de charges de l'expédition** signifie que le planificateur attend des informations du jeu. Attendez que la rencontre soit prête avant d’utiliser l’itinéraire.

<a name="atlas"></a>
<a name="11-atlas"></a>

### Atlas : choisir votre prochaine carte

Activez **Superposition de l'Atlas**, puis ouvrez l’atlas du monde à l’appareil cartographique. La superposition fonctionne aussi dans une carte pendant que le Grand Miroir du Délire choisit une carte.

Dans l’onglet **Recherche**, saisissez un nom de carte, un contenu comme Breach ou un modificateur ; séparez-en plusieurs par des virgules. Chaque résultat reçoit une ligne depuis le centre de l’écran, et les résultats hors écran sont épinglés à son bord.

- Choisissez **Itinéraire via les cartes** pour voir le chemin à travers l’atlas révélé. Le nombre à côté de la destination indique combien de cartes terminer avant qu’elle devienne accessible.
- **Limite de distance** ignore les résultats dans les régions éloignées.
- **Rechercher aussi dans les propriétés de carte** trouve les contenus et les modificateurs, par exemple avec la recherche en anglais `All Verisium Remnants` ou `Area contains +3 Verisium Remnants`.
- Gardez les recherches fréquentes dans **Recherches sauvegardées** et activez ou désactivez chacune. Chacune s’affiche dans sa propre couleur et peut avoir des **Réglages d'affichage propres**.

Dans l’onglet **Affichage**, l’**Aperçu** montre vos étiquettes de carte telles qu’elles apparaissent en jeu. Réglez **Taille générale**, les couleurs des étiquettes, **Masquer les cartes terminées** et **Masquer les cartes encore inaccessibles**. **Vue du brouillard de guerre** affiche les cartes encore dans le brouillard à l’intérieur de l’écran, avec leurs connexions. **Lignes de disponibilité** colore chaque connexion selon que la carte est accessible maintenant ou non.

Dans l’onglet **Icônes et biomes**, choisissez où apparaissent les icônes de contenu et quels types de contenu s’affichent ; survolez une icône sur l’atlas pour voir sa description. Les bordures de biome colorent chaque étiquette selon le biome de sa carte.

Dans l’onglet **Surbrillances**, survolez un navire d’Uncharted Waters pour mettre en surbrillance les cartes que sa cartographie ouvre. Maintenez **Ctrl**, ou votre **Touche d'épinglage**, pour garder la surbrillance en déplaçant la souris. Pendant que le Grand Miroir choisit une carte, chaque cible valide brille. Le tableau des rumeurs des îles apparaît au survol ; Ctrl+Alt le déplace et l’épingle.

Dans l’onglet **Groupes de cartes**, les étiquettes des cartes d’un groupe prennent ses couleurs. Sur l’atlas, faites Ctrl + clic gauche sur l’étiquette d’une carte pour placer la carte dans un groupe ou une recherche sauvegardée. **Utiliser comme recherche sauvegardée** transforme un groupe en recherche sauvegardée.

Si chaque étiquette est décalée de son icône de carte de la même distance, décalez la superposition dans l’onglet **Avancé**.

<a name="health-bars"></a>
<a name="10-healthbars"></a>

### HealthBars : rendre la vie plus visible

Activez **Afficher les barres de vie**. L’**Aperçu** en haut dessine chaque groupe exactement comme en jeu ; cliquez sur une barre d’exemple pour modifier son groupe.

Dans l’onglet **Apparence**, choisissez un groupe : **Normaux**, **Magiques**, **Rares**, **Uniques**, **Sbires**, **Groupe** ou **Vous**. Pour chaque groupe, choisissez les lignes à afficher (**Vie**, **Bouclier d'énergie** et **Mana** pour votre propre personnage), la taille, les **Segments**, le **Texte** au-dessus de la barre et les couleurs. **Uniquement si blessé** garde les grands packs lisibles : les monstres intacts n’affichent rien. **Cadre de rareté** entoure la barre de la couleur de rareté, tandis que la vie reste rouge.

Formats de texte : **Pourcentage** (`72%`), **Court** (vie plus bouclier d’énergie, `8.30K`) et **Actuel / maximum** (`7500/10000`, chaque ressource dans sa propre couleur). Pour votre personnage, le maximum est la capacité après réservation, et les valeurs supérieures restent visibles, par exemple `7500/5000`.

Dans l’onglet **Comportement**, choisissez où les barres apparaissent (**En ville**, **Au refuge**), comment elles bougent (**Mouvement fluide**, **Traînée de dégâts**, **Apparition en fondu**), l’**Échelle des barres** globale et la **Taille du texte**, ainsi que la marque **Abattage (Culling Strike)**. La marque n’apparaît que sur les barres ennemies, aux seuils du jeu de 30 / 20 / 10 / 5 %, sauf si vous augmentez les valeurs pour votre build.

Dans l’onglet **Monstres masqués**, ajoutez une partie d’un chemin de métadonnées, ou cliquez sur un monstre dans la liste des monstres proches, pour retirer de l’écran les barres de ce type. Votre propre barre n’est jamais masquée.

Si l’écran est encombré, activez **Uniquement si blessé** pour davantage de groupes avant de réduire la taille de toutes les barres.

<a name="automation"></a>

## Automatisation

Configurez une action à la fois et vérifiez-la en jeu avant d’en ajouter d’autres.

<a name="auto-pot"></a>
<a name="6-autopot-poe-2"></a>

### AutoPot : utiliser une touche quand une ressource est basse

1. Ouvrez **AutoPot** et activez **Activer AutoPot**.
2. Activez la ressource à surveiller : **Vie**, **Mana**, **Bouclier** ou **Ward**.
3. Réglez son seuil **Déclencheur**.
4. Cliquez sur **Définir la touche** et choisissez la touche de flacon ou d’action utilisée en jeu.
5. Réglez **Délai de répétition** pour que l’action ne se répète pas plus souvent que souhaité.

Chaque ressource a ses propres réglages. Sans touche attribuée, sa valeur est seulement affichée. Faites un clic droit sur une touche attribuée pour l’effacer.

**Déconnexion auto** est une action facultative distincte. Activez-la seulement si vous voulez déconnecter le compte au seuil choisi.

Pour les boutons de manette, connectez une manette prise en charge par le jeu et activez le mode manette. Gardez le jeu au premier plan. Dans AutoPot ou Hotkeys, choisissez le bouton dans la liste des boutons de manette ; la capture habituelle des touches du clavier et des boutons Xbox reste disponible. Les équivalents Xbox et PlayStation sont affichés ensemble. Une deuxième manette est inutile. La prise en charge native dépend des versions du programme et du jeu.

La saisie manette devient active lorsque AutoPot ou Hotkeys fonctionne avec une affectation de manette activée. Son état apparaît dans AutoPot et, si des touches de manette sont configurées, dans Hotkeys. Les pressions répétées ont un intervalle minimal de 200 ms ; les intervalles plus courts sont limités à cette valeur.

<a name="hotkeys"></a>
<a name="12-hotkeys-custom-hotkeys"></a>

### Hotkeys : attribuer des actions à une touche

Ouvrez **Raccourcis**, ajoutez un groupe, puis un raccourci avec ses actions. Choisissez une exécution unique, pendant le maintien de la touche ou par bascule. Testez une action simple avant de créer une séquence plus longue.

Réglages par défaut utiles :

| Action | Touche |
|---|---|
| Afficher ou masquer le menu POEFixer | Insert |
| Arrêter le commerce ou mettre les recherches en direct en pause | Attribuez votre propre touche |
| Sélectionner un objet pour AutoCraft | Ctrl+Alt en survolant l’objet |
| Arrêter AutoCraft | Esc |
| Afficher ou masquer Runeshape | Attribuez votre propre touche |

Les touches peuvent être modifiées dans les réglages. Ctrl+Alt sert aussi sur les écrans de l’Atlas : utilisez-le sur le bon écran.

<a name="auto-craft"></a>
<a name="9-autocraft"></a>

### AutoCraft : arrêter quand l’objet correspond

1. Activez **AutoCraft** et ouvrez votre inventaire.
2. Survolez l’objet et appuyez sur **Ctrl+Alt**.
3. Choisissez la monnaie de fabrication et fixez une limite de consommation.
4. Ajoutez les modificateurs souhaités, avec leurs valeurs minimales ou leurs paliers.
5. Vérifiez les cibles, puis cliquez sur **DÉMARRER LA FABRICATION**. Appuyez sur **Esc** pour arrêter.

La recherche de modificateurs accepte aussi le texte des modificateurs et les noms d’affixes dans la langue de votre jeu ; la liste affiche alors les modificateurs dans cette langue, avec le texte anglais dans l’infobulle.

Placez les alternatives dans le même groupe. Chaque groupe activé doit être satisfait.

Par exemple, placez la vie dans un groupe et plusieurs résistances acceptables dans un autre. L’objet doit avoir de la vie et au moins une de ces résistances.

Enregistrez vos configurations récurrentes en modèles.

<a name="smoother"></a>
<a name="8-smoother"></a>

### Smoother : réduire les effets visuels

Fermez le jeu avant de modifier ses fichiers. Ouvrez **Smoother**, sélectionnez l’installation du jeu et les effets ou correctifs à modifier.

Cliquez sur **Appliquer les patchs sélectionnés** et attendez le résultat. Utilisez **Annuler les changements** pour restaurer la sauvegarde.

Commencez par une petite sélection et vérifiez le résultat. Conservez une sauvegarde lorsqu’elle est proposée. Après une mise à jour du jeu, vérifiez la compatibilité avant de réappliquer les changements.

Les outils de couleurs, d’effets de compétences et d’écran noir sont facultatifs. Des changements visuels plus importants peuvent aussi masquer des éléments que vous souhaitez voir.

<a name="launcher"></a>
<a name="15-launcher-limited-user"></a>

### Launcher : lancer le jeu avec un autre utilisateur Windows

Utilisez cette fonction seulement si vous souhaitez un utilisateur Windows distinct pour le jeu.

Dans **Utilisateur limité**, choisissez ou créez l’utilisateur Windows, sélectionnez l’exécutable du jeu et cliquez sur **Lancer le Jeu**. Pour une installation Steam, sélectionnez **steam.exe**.

Un utilisateur Windows est différent de votre compte Path of Exile.

<a name="plugins"></a>
<a name="18-plugins"></a>

## Plugins

Les plugins ajoutent des outils facultatifs à POEFixer. Vous les installez, les mettez à jour et les supprimez dans **Plugins → Gestionnaire de plugins**, le premier onglet sous **Plugins**. Chaque plugin installé a son propre onglet à côté.

<a name="plugin-manager"></a>

### Installer et mettre à jour des plugins

1. Ouvrez **Plugins → Gestionnaire de plugins**.
2. Dans **Disponibles**, appuyez sur **Installer** à côté du plugin voulu. Il est téléchargé, vérifié et activé.
3. Ouvrez l’onglet du plugin et choisissez ce qu’il affiche. **Activé** en haut de l’onglet active ou désactive le plugin.

Les plugins affichent leur texte dans la langue du programme que vous choisissez dans **Paramètres → Paramètres**.

Quand des mises à jour existent, **Mises à jour** en haut du Gestionnaire de plugins indique leur nombre. Appuyez sur **Tout mettre à jour** pour toutes les installer, ou sur **Mettre à jour** à côté d’un plugin dans **Installés**. Dans l’onglet d’un plugin, sa version s’affiche à droite de **Activé** ; quand une version plus récente existe, le bouton **Mettre à jour vers v…** apparaît à cet endroit.

Une mise à jour recharge le plugin sur place. Ses réglages et son état activé/désactivé sont conservés. **Supprimer** désactive un plugin et efface son dossier, réglages compris.

**Vérifier maintenant** cherche aussitôt les mises à jour. Dans **Paramètres** du Gestionnaire de plugins, choisissez si POEFixer vérifie au démarrage, à quelle fréquence il vérifie pendant qu’il tourne et si les mises à jour s’installent automatiquement.

Pour changer l’ordre des onglets des plugins, faites glisser un plugin dans **Installés** par la poignée à gauche de son nom et déposez-le à l’endroit voulu : les onglets suivent la liste. Un clic sur le nom d’un plugin ouvre sa page sur GitHub.

### Après la mise à jour vers POEFixer 364

Les versions de plugins compilées pour d’anciennes versions de POEFixer ne sont plus chargées. Leur onglet affiche **Obsolète** et le Gestionnaire de plugins les marque **À mettre à jour**. Appuyez une fois sur **Tout mettre à jour** dans le Gestionnaire de plugins. Les réglages de vos plugins sont conservés.

<a name="plugins-from-github"></a>

### Plugins d’autres auteurs

1. Ouvrez **Plugins → Gestionnaire de plugins → Ajouter depuis GitHub**.
2. Collez l’adresse du dépôt GitHub de l’auteur et appuyez sur **Ajouter**.

Le plugin est installé et ses mises à jour sont vérifiées avec celles des autres. Le dépôt apparaît dans **Vos sources**. POEFixer ne vérifie pas les plugins d’autres auteurs : n’ajoutez que des plugins d’auteurs en qui vous avez confiance.

<a name="farm-counter"></a>

### Farm Counter : suivre vos sessions de farm

Farm Counter affiche le butin par carte et par session, la valeur estimée, les ennemis tués, l’or et l’XP.

- Utilisez **Statistics** pour consulter les parcours et sessions, dont les modificateurs de cartes et le butin.
- Réglez **Visible item rows** pour raccourcir la liste à l’écran. Les piles les plus précieuses apparaissent d’abord ; les lignes masquées restent comptées dans les totaux et l’historique.
- Ajoutez un prix personnalisé si l’estimation d’un objet n’est pas utile.
- Activez l’affichage compact d’XP pour voir le niveau, l’XP par heure et celle de la carte actuelle.
- **Reset XP measurement** recommence la mesure d’XP par heure. L’XP de la carte actuelle, le butin et l’historique de farm sont conservés.

Les pénalités de mort réduisent l’XP nette. Les chronomètres s’arrêtent avec le menu de pause en solo, et le temps actif de farm se met en pause après un séjour au repaire. Revenir dans la même carte reprend son parcours.

Les compteurs de Hiveblood et de balises d’Atziri sont aussi disponibles dans les réglages d’affichage.

<a name="ninja-pricer"></a>

### Ninja Pricer : voir les prix estimés

Choisissez la ligue et le fournisseur dans **Paramètres → Paramètres → Prix**, puis activez les emplacements souhaités dans Ninja Pricer.

Les prix peuvent apparaître sur les objets au sol, dans l’inventaire ou la réserve, sur les récompenses de Ritual et les choix de Runeshape. Une fenêtre Runeshape séparée permet de comparer les récompenses à côté du jeu.

Choisissez une monnaie d’affichage et une valeur minimale pour alléger l’écran. Le minimum porte sur la pile ou la récompense entière. Chaque monnaie d’affichage a son propre minimum ; **0** le désactive.

Les objets de la monnaie choisie pour l’affichage n’ont pas d’étiquette de prix. Par exemple, choisir Divine masque les étiquettes des Divine Orbs.

Les prix sont des estimations. Vérifiez l’objet et les annonces actuelles avant une décision coûteuse.

<a name="plugin-list"></a>

### Plugins disponibles

| Plugin | À quoi il sert |
|---|---|
| Amanamu Void Alert | Marque les monstres de l’abîme d’Amanamu (Lightless Well) d’un anneau, d’une étiquette et d’une flèche en bord d’écran ; la couleur indique si le monstre est encore dans son nuage de vide |
| Auto My Aim | Place le curseur sur le meilleur monstre proche tant que vous maintenez une touche ou après un basculement, pour que les compétences le visent ; tient compte de la ligne de vue, de la rareté et de la priorité de vie |
| Belt Toggle On Buff | Rééquipe automatiquement votre ceinture (ouvre l’inventaire, deux clics, le referme) quand un monstre Walker meurt près de vous ou qu’un nouveau buff de modificateur volé apparaît |
| Buff Overlay | Affiche les buffs et états de compétences choisis sous forme d’icônes, de charges, de temps restant ou de texte personnalisé n’importe où à l’écran, avec un aperçu en direct et un placement par glisser |
| Example Plugin | Une référence pour les développeurs de plugins ; inutile pour jouer normalement |
| Farm Counter | Enregistre les cartes : valeur du butin, durée, ennemis tués, or et XP par heure, avec l’historique ([détails](#farm-counter)) |
| Foretold Rewards | Affiche les récompenses chiffrées que le Rite of the Nameless peut offrir sur chaque carte de l’Atlas, pour planifier un itinéraire ; survolez une carte révélée et appuyez sur Ctrl+Alt pour choisir un départ |
| GGPK Explorer | Un outil avancé pour parcourir et extraire les fichiers du jeu ; inutile pour jouer normalement |
| Get Back My Zoom | Rétablit un dézoom de caméra bien plus large, retire le brouillard de l’Atlas, révèle toute la carte et agrandit le rayon de lumière ; annulé quand il est désactivé |
| Ground Effects | Dessine des cercles colorés à leur taille réelle sur les effets au sol dangereux : sol électrisé, glacé ou enflammé, nuages caustiques et vos propres règles |
| Ninja Pricer | Affiche les prix sur les objets au sol, dans l’inventaire et la réserve, dans la boutique de Ritual et sur les récompenses de Runeshape ([détails](#ninja-pricer)) |
| Pick My Loot | Ramasse les objets au sol que vous cochez, ou tout ce qui dépasse un prix choisi, du plus proche au plus loin, avec les prix de POEFixer ; se met en pause quand un panneau est ouvert, près d’ennemis, en ville et dans le menu |
| Quick Stash | Déplace en un clic les objets du sac vers la réserve, la fenêtre de marchand ou d’échange ouverte, et prend des objets dans la réserve grâce à la recherche du jeu |
| Radar | Un affichage de carte séparé et plus simple : monstres, PNJ, coffres, sorties et zone praticable ; les réglages principaux de la carte sont dans l’onglet **Radar** |
| Ritual Helper | Met en évidence les récompenses de Ritual voulues dans la fenêtre Favours, affiche leurs prix et les reporte toutes en un clic |
| Sekhema Helper | Évalue chaque salle de l’Épreuve des Sekhemas, propose le meilleur chemin vers le boss et le marque sur la carte ; il ne termine pas l’Épreuve à votre place |
| Skill DPS | Affiche le DPS calculé par le jeu pour chaque compétence sur les icônes de la barre de compétences, plus une liste déplaçable facultative de toutes les compétences évaluées, sbires compris |
| Tablet Helper | Met en évidence les tablettes de Précurseur dans l’inventaire, la réserve, la réserve de guilde et les fenêtres de marchand, colorées par type et filtrées par bonus, valeurs et utilisations restantes |
| Waystone Helper | Marque les pierres de passage de l’inventaire et de la réserve avec des badges de nombre d’affixes, de statistiques de carte et de groupes d’affixes, des bordures colorées selon vos règles et un détail au survol |

Les plugins peuvent changer d’une version à l’autre. L’onglet de chaque plugin explique ses propres réglages.

<a name="settings"></a>
<a name="5-settings"></a>
<a name="1-status"></a>

## Réglages, mises à jour et notifications

Utilisez **Paramètres → Paramètres** pour la langue, le thème et la taille de l’interface. Si plusieurs instances du jeu sont ouvertes, **Sélection manuelle du processus** permet de choisir celle utilisée par POEFixer.

Certains réglages de commerce sont verrouillés pendant des recherches ou des achats actifs. Arrêtez-les avant de changer le compte, la ligue, la méthode de scan ou la connexion de commerce.

La version de POEFixer est affichée à l’extrémité droite de la rangée d’onglets. Survolez-la pour voir quelle version vous utilisez : **Version gratuite**, **Version payante** ou **Version payante + commerce par paquets**. Avec une clé payante, l’infobulle indique aussi le temps restant de la clé.

Lorsqu’une mise à jour est disponible, POEFixer ouvre la fenêtre de mise à jour. Cliquez sur **Update**, attendez le téléchargement, puis cliquez sur **Launch New Version**. Si vous avez fermé la fenêtre, la version à l’extrémité droite de la rangée d’onglets est devenue un bouton de mise à jour jaune : cliquez dessus pour rouvrir la fenêtre. Suivez les messages demandant une mise à jour avant de continuer.

<a name="languages"></a>

### Langue du programme et du jeu

POEFixer propose les dix langues de Path of Exile 2 : anglais, portugais brésilien, russe, thaï, allemand, français, espagnol, japonais, coréen et chinois traditionnel. Choisissez la langue du programme sous **Paramètres → Paramètres → Langue et apparence**. Si vous utilisiez auparavant l’ukrainien ou le chinois simplifié, POEFixer est passé au russe ou au chinois traditionnel et vous l’a signalé une fois.

**Ajouter une autre langue.** Appuyez sur le bouton rond **+** à côté du sélecteur de langue, choisissez la langue et l’usage de la traduction (le programme ou un plugin), puis déposez votre fichier de traduction sur le formulaire ou cliquez pour le choisir. Le fichier est un fichier JSON avec les mêmes clés que le fichier anglais, et le formulaire indique où trouver ce fichier. POEFixer vérifie chaque texte avant tout enregistrement et liste ce qui manque ou ce qui est erroné. Ces textes restent en anglais, et la langue est ajoutée à la fin de la liste. La police est choisie automatiquement, ou vous pouvez en choisir une installée dans Windows. Les langues écrites de droite à gauche et les écritures aux lettres liées, comme l’arabe ou l’hindi, peuvent être ajoutées mais ne s’affichent pas correctement.

**Langue du jeu** est la langue dans laquelle votre jeu s’exécute. Les textes du jeu que POEFixer affiche, comme les noms de buffs, le contenu de l’Atlas, les noms de compétences et de modificateurs, l’utilisent. **Automatique** la détecte à partir du jeu, et la ligne en dessous indique ce qui a été trouvé, par exemple **Détectée : Français (d'après le fichier de paramètres du jeu)**. Ne choisissez une langue vous-même que si la détection est incorrecte. Les deux langues peuvent différer : les menus de POEFixer suivent la langue du programme, et les textes du jeu suivent la langue du jeu.

<a name="game-data"></a>

### Données du jeu

Après votre connexion, POEFixer télécharge les données du jeu dont ses fonctions ont besoin : icônes de carte et de buffs, données de l’Atlas et de Runeshape, listes de modificateurs et descriptions des statistiques, textes du jeu dans la langue de votre jeu et données de compatibilité de l’onglet Affichage. Le premier démarrage télécharge tout une fois ; les démarrages suivants ne vérifient que les changements. Chaque téléchargement est vérifié avant d’être installé.

Un bandeau au-dessus des onglets affiche **Vérification des données du jeu…**, puis **Téléchargement des données du jeu** avec les parties, la taille et la vitesse, puis **Installation des données du jeu…**, et disparaît à la fin. Quand les données du jeu changent plus tard, par exemple après un patch du jeu, POEFixer les télécharge et les applique pendant qu’il tourne, sans mise à jour du programme ni redémarrage.

Tant que ses données ne sont pas arrivées, une fonction affiche **En attente des données du jeu**. Si le téléchargement échoue, le bandeau indique **Impossible de télécharger les données du jeu** avec la raison et un bouton **Réessayer** :

- **aucune connexion au serveur** : vérifiez votre connexion internet, votre pare-feu ou votre VPN, puis appuyez sur **Réessayer**.
- **la vérification des données téléchargées a échoué** : rien n’a été installé ; appuyez sur **Réessayer**.
- **impossible d'écrire les fichiers** : vérifiez l’espace disque libre et que le dossier de POEFixer est accessible en écriture.
- **le serveur a répondu par une erreur** : POEFixer réessaie automatiquement.

<a name="mtx-changer"></a>

### Essayer les MTX localement

Ouvrez **Affichage → MTX Changer** et activez **Activer** ; survolez le **?** à côté pour une courte explication. Ouvrez un MTX dans la boutique du jeu et appuyez sur **EQUIP** pour appliquer son aperçu local. La ligne sous l’interrupteur indique l’état, par exemple **Prêt — utilisez EQUIP dans le jeu**, **En attente des données du jeu** jusqu’à l’arrivée de ses [données du jeu](#game-data), ou **Indisponible pour cette version du jeu** si la version du jeu n’est pas prise en charge. Le Cursor Pack n’a pas de bouton **EQUIP** : choisissez plutôt ses curseurs dans la liste **Curseur**. Ce choix est temporaire, et **Curseur du jeu** rétablit le curseur choisi dans le jeu. Désactivez l’option pour retrouver l’apparence précédente. Cela n’achète aucun cosmétique et n’en ajoute pas à votre compte.

<a name="effect-removal"></a>

### Masquer les effets visuels

Ouvrez **Affichage → Masquer les effets**. Sous **Effets à masquer**, cochez les effets que vous ne voulez pas voir, puis activez **Activer**. **Compétences actuelles** liste les compétences de votre personnage et de ses créatures actuellement chargées ; **Tous les effets** liste chaque effet par catégorie, avec **Rechercher** et un tri par les en-têtes de colonne. Les deux listes partagent une seule sélection. **Tout sélectionner** et **Tout désélectionner** s’appliquent aux résultats affichés avec la recherche et les filtres actuels ; **Effacer la sélection** décoche tout. Les effets ne sont masqués que sur votre écran et les fichiers du jeu ne sont pas modifiés ; un effet partagé par plusieurs compétences est masqué pour tous les personnages. Votre sélection est conservée tant que l’option est désactivée. La ligne sous l’interrupteur indique l’état, par exemple **Prêt**, **Masquage des effets actif**, **En attente des données du jeu** ou **Indisponible pour cette version du jeu**.

<a name="game-graphics"></a>

### Réduire les graphismes du jeu

Ouvrez **Affichage → Jeu**. Sous **Préréglage de qualité**, le curseur propose six modes, de **Original** à **Sans image**, qui masque le monde et l'interface du jeu ; tout mode autre que **Original** active **Activer la réduction graphique**. Sous **Monde**, **Éclairage et écran** et **Interface**, vous pouvez aussi choisir séparément : masquer le monde ou seulement les particules, traînées, décalcomanies ou le terrain, figer les ombres, désactiver les effets d'écran ou l’anticrénelage SMAA, ou masquer l'interface du jeu. Désactivez **Activer la réduction graphique** pour retrouver les graphismes d’origine ; vos choix sont conservés. POEFixer reste visible ; **Rétablir l'original** désactive la réduction et efface les choix de cet onglet. Les paramètres Windows restent inchangés. Le gain de FPS dépend du matériel et de la scène.

<a name="game-text-editor"></a>

### Modifier les textes du jeu

Ouvrez **Affichage → Éditeur de texte**, entre **Jeu** et **Autres**, et activez **Activer les modifications**. Choisissez une catégorie comme **Tous les textes**, **Modificateurs**, **Objets**, **Compétences**, **Interface**, **Quêtes et dialogues** ou **Monde**, puis trouvez un texte avec **Rechercher un texte du jeu**, ou utilisez **Ajouter un texte exact** pour le saisir exactement comme le jeu l’affiche. Sélectionnez-le et réglez **Couleur du texte**, **Gras**, **Italique**, **Souligné**, **Ajustement de taille**, **Police** ou **Couleur du contour**, ou saisissez une nouvelle formulation dans **Remplacer le texte** ; conservez les marqueurs numériques tels que `{0}` là où l’original en contient. **Aperçu** montre le contenu et la couleur ; la police, la taille et la mise en page du jeu peuvent différer. Appuyez sur **Appliquer** pour utiliser vos modifications ; **Annuler le brouillon** abandonne les modifications que vous n’avez pas encore appliquées.

Une modification s’applique partout où le même texte apparaît. **Vos modifications** liste ce que vous avez changé : **Réinitialiser ce texte** supprime une modification et **Tout réinitialiser** les supprime toutes. La liste de textes suit la langue du jeu, et une modification faite dans une langue du jeu s’applique aussi au même texte dans une autre langue ; une modification sans équivalent dans cette langue est suspendue. Les changements n’affectent que ce que vous voyez ; les fichiers du jeu ne sont pas modifiés.

<a name="game-others"></a>

### Autres réglages du jeu

Ouvrez **Affichage → Autres**, juste après **Éditeur de texte**. Les options sont regroupées sous **Delirium**, **Atlas**, **Monstres**, **Carte de la zone**, **Météo** et **Ramassage automatique**. Les interrupteurs visuels ci-dessous sont désactivés par défaut et n’agissent que dans le jeu ; les paramètres Windows restent inchangés.

- **Supprimer le brouillard de Delirium** masque le brouillard pendant Delirium.
- **Couper la musique de Delirium** coupe uniquement la musique de Delirium. Les autres musiques et effets sonores restent audibles.
- **Supprimer le brouillard de l’Atlas** masque le brouillard de l’Atlas tout en gardant les nœuds de la carte et l’interface visibles.
- **Afficher les barres de vie de tous les monstres** affiche les barres de vie des monstres vivants, y compris les alliés et les invocations, en conservant les règles de visibilité du jeu et la distinction entre alliés et ennemis.
- **Révéler la carte de la zone** — Les zones inexplorées apparaissent plus sombres. La limite bleue indique toujours les endroits déjà explorés.
- **Retirer les effets météo** masque la pluie, la neige et les effets météo atmosphériques. Le brouillard de Delirium a sa propre option.

Ces options sont indépendantes des sélections dans **Masquer les effets** et du préréglage graphique de **Jeu**. Désactivez une option pour que cet onglet cesse de l’appliquer, ou utilisez **Tout réinitialiser** pour restaurer les réglages par défaut de cet onglet. Les réglages des autres onglets sont conservés.

<a name="auto-loot"></a>

#### Ramassage automatique

Activez **Ramasser les objets automatiquement** dans **Affichage → Autres → Ramassage automatique** ; cette fonction est désactivée par défaut. Le **Rayon de ramassage** va de **1–200** cases de la grille du jeu, avec une valeur par défaut de **100**. Les objets masqués par le filtre de butin ne sont jamais ramassés, même si **Alt** affiche leurs étiquettes.

**Ignorer les objets que j’ai jetés** est activé par défaut. Cette option protège les nouveaux objets jetés par votre personnage que POEFixer observe après sa connexion au jeu. Les objets déjà au sol peuvent toujours être ramassés. Si des objets du même type ne peuvent pas être distingués ou si le suivi manque d’informations, les objets incertains restent au sol tant que cette option est active.

Attribuez une touche dans **Raccourcis → Raccourcis système**. Aucune touche n’est attribuée par défaut ; elle fonctionne uniquement en jeu avec le menu de POEFixer fermé.

**Tentatives de ramassage** définit la limite par objet de **1–20**, avec une valeur par défaut de **3**. Si ce nombre de tentatives est envoyé et que l’objet reste au sol, un message d’inventaire plein apparaît en jeu pendant **5 secondes**. Cet objet est ignoré dans la zone actuelle ; les autres continuent d’être ramassés. Le ramassage peut faire déplacer votre personnage vers l’objet.

Appuyez sur **Configurer l’avis** pour garder un aperçu visible tant que le menu de POEFixer est ouvert. Faites glisser le message pour le déplacer et utilisez son engrenage pour modifier son apparence ; ces réglages sont enregistrés. Choisissez **Fermer** dans l’engrenage ou fermez le menu de POEFixer pour masquer l’aperçu. Cela ne désactive pas le ramassage automatique ; les messages ordinaires durent toujours **5 secondes**.

<a name="separate-menu-window"></a>

### Garder le menu dans sa propre fenêtre

**Paramètres → Paramètres → Menu dans une fenêtre séparée** est activé par défaut : le menu s’affiche dans une fenêtre normale en dehors du jeu, par exemple sur un second écran. Le radar, les barres de vie, les superpositions des plugins et les autres affichages en jeu continuent de s’afficher par-dessus le jeu de façon indépendante.

- Déplacez et redimensionnez la fenêtre du menu comme n’importe quelle autre fenêtre. POEFixer retient l’endroit où vous l’avez placée.
- La touche de menu et l’icône de la zone de notification affichent et masquent la fenêtre du menu. La réduire la masque dans la zone de notification.
- Pour déplacer une fenêtre de superposition, comme la jauge de lumière du Wildwood ou les barres de signes vitaux, cliquez d’abord dans la fenêtre du menu, puis faites glisser la fenêtre de superposition. Un clic dans le jeu y met fin. Pour la placer en dehors du jeu, utilisez sa roue dentée ([Organiser les fenêtres d’information](#info-windows)).
- Avec **Toujours au premier plan**, la fenêtre du menu reste au-dessus des autres fenêtres. Pendant que POEFixer clique lui-même dans le jeu (commerce, connexion automatique), une fenêtre de menu placée au-dessus du jeu est masquée, puis revient ensuite.
- Un plugin conçu pour une ancienne version de POEFixer met sa partie en jeu (sa superposition et tout ce qu’il fait dans le jeu) en pause dans ce mode, jusqu’à sa mise à jour dans le **Gestionnaire de plugins**.

Désactivez l’option pour remettre le menu dans la superposition du jeu.

<a name="info-windows"></a>

### Organiser les fenêtres d’information

Les fenêtres qui affichent des informations ont une roue dentée : le compteur de FPS, la jauge de lumière du Wildwood, les fenêtres des runes et des récompenses d’Expedition, les barres de signes vitaux et les fenêtres des plugins à jour, comme Runeshape, Farm Counter ou Skill DPS. La roue dentée se trouve dans la barre de titre de la fenêtre, ou dans son coin supérieur droit quand vous pointez une fenêtre sans barre de titre. En jeu, elle apparaît tant que vous pouvez cliquer sur la fenêtre, pour la plupart tant que le menu POEFixer est ouvert.

Cliquez sur la roue dentée pour :

- **Verrouiller la fenêtre** : la fenêtre ne peut plus être déplacée ni redimensionnée tant que vous ne la déverrouillez pas.
- **Mode overlay du jeu** : activé par défaut. Désactivez-le pour sortir la fenêtre du jeu. Elle reste alors au premier plan n’importe où sur vos écrans, par exemple sur un second écran, garde le même aspect qu’en jeu, et vous pouvez la faire glisser à tout moment. Réactivez-le pour remettre la fenêtre dans le jeu.
- **Réinitialiser la position** : remet la fenêtre à son emplacement par défaut.
- **Fermer** : masque la fenêtre. Réaffichez-la avec son option d’affichage dans le menu.

Chaque fenêtre mémorise sa position séparément en jeu et en dehors du jeu, même après un redémarrage.

<a name="prices"></a>

### Choisir les bons prix

Ouvrez **Paramètres → Paramètres → Prix**.

1. Choisissez la ligue dans laquelle vous jouez.
2. Choisissez **poe.ninja** ou **poe2scout**.
3. Vérifiez la ligue et la source chargées dans la ligne d’état.

Les prix s’actualisent automatiquement. Si l’état indique des données en cache ou indisponibles, les estimations peuvent être anciennes ou manquantes. Choisissez une ligue actuelle lorsqu’une ancienne n’est plus disponible.

<a name="notifications"></a>
<a name="13-notifications"></a>

### Recevoir des alertes

Ouvrez **Paramètres → Notifications**.

Choisissez vos alertes sur le bureau. Si votre licence permet les notifications à distance, connectez Discord ou Telegram avec les boutons de cette rubrique. Envoyez une notification de test, puis activez les événements souhaités.

<a name="help"></a>

## Dépannage

| Problème | Que faire |
|---|---|
| Le menu POEFixer n’apparaît pas | Appuyez sur Insert ou sur votre touche de menu. |
| Une fonction est verrouillée | Vérifiez que votre licence est active et inclut cette fonction. |
| La superposition de la carte, les barres de vie ou un plugin n’affichent rien | Entrez en jeu avec votre personnage dans PoE 2, activez la fonction et vérifiez l’instance sélectionnée. Packages seul ne fournit pas les affichages dans la fenêtre du jeu. |
| Une fonction affiche **En attente des données du jeu** | Attendez que le bandeau au-dessus des onglets ait terminé après votre connexion. S’il affiche une erreur, suivez sa raison et appuyez sur **Réessayer** ([Données du jeu](#game-data)). |
| Les textes du jeu sont dans la mauvaise langue | Vérifiez **Langue du jeu** dans **Paramètres → Paramètres** ([Langue du programme et du jeu](#languages)). |
| Un réglage ne peut pas être changé | Arrêtez les recherches et achats actifs, puis réessayez. |
| Trade Bridge est déconnecté ou pas prêt | Gardez le navigateur et POEFixer ouverts, connectez-vous au site et consultez le [guide Bridge](Trade-Bridge-FR#help). |
| Le commerce signale une session invalide ou un accès refusé | Reconnectez-vous au site. Si vous utilisez des cookies, [copiez des valeurs récentes](Trade-Cookies-FR). |
| Une recherche affiche un compte à rebours de limitation | Attendez la fin. Des reconnexions répétées ne suppriment pas la limite. |
| Aucun objet n’est acheté | Vérifiez ligue, filtres de prix et de monnaies, disponibilité du personnage, monnaies, or, place dans l’inventaire et Trade Logs. |
| Packages demande un code ou un personnage | Répondez dans Échange → Paramètres. |
| Packages s’arrête faute d’or | Récupérez de l’or avec le personnage, puis reconnectez-vous. |
| Pas de place pour l'objet : trade arrêté | Libérez de la place dans l’inventaire en jeu (ou activez Auto-Stash), puis cliquez sur **Reprendre** dans **Échange → Liens**. |
| Auto-Stash s’arrête | Vérifiez les noms des onglets de destination, la place libre, les cases protégées et l’accès à la réserve choisie. |
| Les prix semblent incorrects | Vérifiez la ligue et la source chargée dans [Prix](#prices), et si la valeur concerne un objet ou toute la pile. |

<a name="logs"></a>
<a name="16-logs"></a>
<a name="17-debug-poe-2"></a>

### Demander de l’aide

Pour un problème d’achat, ouvrez **Journaux d'échange** et trouvez l’objet concerné. Pour un problème lié à l’application, ouvrez **Journaux Système** et cherchez le message à l’heure de l’incident.

Envoyez à l’assistance :

- Votre version de POEFixer.
- La fonction et le mode utilisés.
- Ce que vous avez essayé et ce qui s’est passé.
- L’heure du problème et le message d’erreur visible.

Masquez mots de passe, clés de licence et valeurs des cookies dans les captures ou le texte copié. Ouvrez **Débogage** seulement si l’assistance vous demande des informations qui s’y trouvent.

[Retour au sommaire](#contents) · [Toutes les langues](Home) · [Trade Bridge](Trade-Bridge-FR) · [Cookies de commerce](Trade-Cookies-FR)
