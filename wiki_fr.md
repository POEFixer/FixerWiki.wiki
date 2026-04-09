[← Home](Home)

---

# POEFixer Wiki

Bienvenue dans la documentation de POEFixer. Vous trouverez ci-dessous une description des fonctionnalites du programme, organisee par onglets de l'interface.

---

## 1. Statut

L'onglet **Statut** affiche les informations relatives a votre licence et a votre connexion, et gere les mises a jour de l'application.

### Licence et connexion

- **Etat de la connexion :** Indique si vous etes connecte au serveur POEFixer (vert = connecte, rouge = deconnecte).
- **Informations de licence :** Affiche le niveau de votre licence actuelle et sa date d'expiration.
- **Version :** Affiche la version actuelle de l'application.

### Mises a jour

Lorsqu'une nouvelle version est disponible, l'onglet Statut vous en informe avec les details de la version et le journal des modifications.

- **[Telecharger la mise a jour]** — Telecharge le fichier de mise a jour avec une barre de progression indiquant le pourcentage, la vitesse et le temps restant estime.
- **[Appliquer la mise a jour]** — Une fois le telechargement termine, applique la mise a jour. Le fichier est verifie via un hachage SHA256 avant application pour garantir son integrite.
- **[Ouvrir le dossier]** — Ouvre le dossier contenant le fichier de mise a jour telecharge.
- **Mises a jour obligatoires :** Si votre version est inferieure a la version minimale requise, l'application vous demandera de mettre a jour avant de pouvoir continuer.

### Messages du serveur

Le serveur peut envoyer des annonces importantes (maintenance, avertissements, etc.) qui apparaissent sous forme de boite de dialogue modale avec un titre, un message et un bouton de fermeture.
---

## 2. Connexion (Navigateur d'echange)

L'onglet **Connexion** est le point de depart de votre experience d'echange. Il integre un navigateur web complet directement dans l'application, vous permettant d'interagir avec le site officiel d'echange de Path of Exile sans quitter l'outil.

### Fonctionnalites principales

#### Navigateur web integre

Propulse par **WebView2**, le navigateur integre offre une experience transparente identique a l'utilisation de Chrome ou Edge.

- **Gestion de session :** L'application capture automatiquement vos cookies de session. Cela est essentiel pour que l'onglet **Echange** puisse se connecter a l'API WebSocket officielle et recevoir les mises a jour en direct.
- **Support des modes de jeu :** Detecte et prend en charge automatiquement les sites d'echange de Path of Exile 1 et Path of Exile 2 en fonction de vos parametres.
- **Navigation :** Comprend une barre d'adresse pour la saisie manuelle d'URL et un bouton **Accueil** pour revenir rapidement a la page principale de recherche d'echange.

#### Ajout de filtres d'echange

Une fois que vous avez configure une recherche sur le site officiel (par exemple, "Headhunter" avec des statistiques specifiques), vous pouvez l'ajouter au systeme de surveillance de l'application.

1. **Configurer la recherche :** Utilisez le navigateur pour definir vos filtres sur le site d'echange.
2. **Cliquer sur "Ajouter" :** Appuyez sur le grand bouton **Ajouter** en haut de l'onglet.
3. **Validation :** L'outil verifie si l'URL est valide et correspond a votre mode de jeu actuel (PoE 1 vs PoE 2).
4. **Confirmation :** Une boite de dialogue apparait, vous permettant de nommer la recherche avant qu'elle ne commence a etre surveillee dans l'onglet **Echange**.

> **Remarque :** Si vous voyez une erreur "WebView2 manquant", l'application vous fournira un lien pour telecharger l'environnement d'execution necessaire aupres de Microsoft.

---

## 3. Echange

L'onglet **Echange** est le centre de commande pour la surveillance du marche en temps reel. Il utilise l'API WebSocket officielle de Path of Exile pour recevoir des notifications instantanees sur les nouvelles mises en vente correspondant a vos criteres de recherche.

### Apercu de l'interface

La vue principale affiche une liste de toutes vos connexions de recherche d'echange actives.

![Trade Tab](images/trade_tab_main.png)

#### Colonnes de la liste de connexions

1.  **Statut :**
    -   **Vert :** Connecte et a l'ecoute de nouveaux objets.
    -   **Orange :** Connexion en cours...
    -   **Rouge :** Deconnecte.
    -   **Limite de debit :** Si vous etes limite par l'API, un compte a rebours apparaitra ici indiquant quand vous pourrez vous reconnecter.
2.  **Nom :** Le nom de votre recherche (par exemple, "Headhunter").
    -   **Clic :** Ouvre l'URL de recherche dans votre navigateur web par defaut.
    -   **Info-bulle :** Survolez pour voir l'URL complete.
3.  **Statistiques :**
    -   **Icone de poignee de main :** Nombre d'objets trouves dans cette session.
    -   **Icone de coche :** Nombre de messages de chuchotement envoyes avec succes.
    -   **Icone X :** Nombre de tentatives de chuchotement echouees.
    -   **Icone eclair :** Pourcentage d'utilisation de la limite de depenses (code par couleur : vert < 75 %, jaune >= 75 %, rouge >= 100 %).
4.  **Actions :**
    -   **Bouton Lecture/Arret :** Demarrer ou arreter manuellement la recherche en direct pour cette connexion specifique.
    -   **Panier d'achat :** Ouvre le menu **Achat manuel** pour acheter des objets en masse a partir de cette recherche.
    -   **Stylo (Modifier) :** Modifier le nom ou l'URL de la connexion.
    -   **Engrenage (Parametres) :** Ouvre la fenetre detaillee de **Parametres et journaux** pour cette connexion.
    -   **Presse-papiers (Journaux) :** Ouvre les journaux d'echange pour cette connexion specifique.
    -   **Corbeille (Supprimer) :** Supprimer definitivement cette connexion de recherche.

### Modes d'echange

Le systeme prend en charge deux modes d'achat d'objets :

#### Recherche en direct active

Notifications WebSocket en temps reel depuis le site d'echange. Lorsqu'un objet correspondant a vos filtres est mis en vente, le systeme automatiquement :
1. Envoie un message de chuchotement au vendeur.
2. Se rend au repaire du vendeur (mode Scanner memoire).
3. Accepte l'echange lorsque l'interface d'echange apparait.
4. Verifie que l'objet a ete recu via la comparaison d'instantanes d'inventaire.

#### Achat manuel

Achat en masse declenche par l'utilisateur a partir d'une URL de recherche. Cliquez sur l'icone **Panier d'achat** sur n'importe quelle connexion pour :
- **Acheter N objets** — Acheter un nombre specifique d'objets.
- **Tout acheter** — Acheter tous les objets disponibles dans les resultats de recherche.

> **Remarque :** La recherche en direct active et l'achat manuel sont mutuellement exclusifs — vous ne pouvez pas les executer simultanement sur la meme connexion. Si vous essayez, une fenetre modale d'avertissement expliquera le conflit.

### Controles globaux

En bas de l'onglet, vous trouverez les controles globaux :

-   **Tout connecter :** Connecte sequentiellement toutes les recherches activees. Un petit delai est ajoute entre les connexions pour eviter de declencher les limites de debit de l'API.
-   **Tout deconnecter :** Arrete immediatement toutes les recherches actives.
-   **Ajouter un lien :** Ajouter manuellement une URL de recherche d'echange si vous preferez ne pas utiliser le navigateur de l'onglet **Connexion**.
-   **Tous les journaux d'echange :** Ouvre une fenetre modale affichant l'historique des echanges pour toutes les connexions.

### Rangement automatique (mode Scanner memoire uniquement)

Lorsque le **Scanner memoire** est active, le systeme d'echange prend en charge la gestion automatique de l'inventaire pendant les echanges.

- **Activer le rangement automatique :** Case a cocher pour activer le depot automatique dans la reserve pendant les flux d'echange.
- **Seuil d'inventaire :** Lorsque le taux de remplissage de votre inventaire depasse ce pourcentage (10-80 %), le systeme se teleportera automatiquement dans votre repaire et deposera les objets dans la reserve avant de continuer les achats.
- **Emplacements proteges :** Vous pouvez marquer des emplacements d'inventaire specifiques comme proteges — les objets dans ces emplacements ne seront jamais deplaces vers la reserve.

#### Fonctionnement du rangement automatique

1. Avant chaque achat, le systeme prend un instantane de l'inventaire et verifie le taux de remplissage.
2. Si le taux de remplissage depasse le seuil, le systeme se teleporte dans votre repaire.
3. Il se dirige vers la reserve, l'ouvre et Ctrl+clic tous les objets non proteges dans la reserve.
4. Une fois le depot dans la reserve termine, il reprend les echanges.

#### Parametres du rangement automatique (dans l'onglet Parametres)

| Parametre | Plage | Par defaut | Description |
|-----------|-------|------------|-------------|
| Seuil d'inventaire pour la reserve | 10-80 % | 50 % | Pourcentage de remplissage declenchant le depot en reserve |
| Tentatives de clic sur la reserve | 1-20 | 5 | Nombre maximal de tentatives d'ouverture de la reserve |
| Clics max de transfert d'objets | 5-200 | 145 | Nombre maximal de Ctrl+clic avant abandon |
| Delai de transfert d'objet | 30-1000 ms | 100 ms | Delai apres chaque Ctrl+clic |
| Delai de verification d'ouverture de reserve | 50-2000 ms | 200 ms | Delai apres avoir clique sur la reserve |
| Touche de deplacement | Touche virtuelle | T (0x54) | Touche utilisee pour marcher vers la reserve |
| Distance du curseur de marche | 100-800 px | 400 px | Pixels devant le joueur pour le curseur de marche |
| Emplacements d'inventaire proteges | Masque binaire 12x5 | 0 | Masque de protection par bit par emplacement |

> **Securite :** Un raccourci d'arret interrompt immediatement toutes les operations de reserve. Le blocage des entrees est toujours libere de maniere sure. Chaque Ctrl+clic verifie que l'interface de la reserve est toujours ouverte.

### Parametres et journaux de connexion

Cliquer sur l'icone **Engrenage** de n'importe quelle connexion ouvre une fenetre modale detaillee.
#### 1. Parametres generaux

-   **Reconnexion automatique :** Si active, l'outil tentera automatiquement de se reconnecter si la connexion est interrompue.
-   **Activer les notifications :** Affiche une notification contextuelle en jeu lorsqu'un nouvel objet est trouve.
-   **Delai de chuchotement multi-objets :** Ajoute un delai configurable (en millisecondes) entre les messages de chuchotement. Ceci est crucial pour les recherches a haut volume afin d'eviter d'etre signale pour spam.

#### 2. Filtres de devises

Filtrez les notifications entrantes en fonction du prix de mise en vente. Cela vous permet d'ignorer les mises en vente trop bon marche ou trop cheres sans modifier les filtres du site web.

-   **Support PoE 1 / PoE 2 :** La liste des devises s'ajuste automatiquement en fonction du mode de jeu selectionne.
-   **Min/Max :** Definissez des quantites minimales et maximales pour des devises specifiques (par exemple, notifier uniquement pour les objets mis en vente entre 100 et 150 Orbes du Chaos).

#### 3. Journaux d'echange

Sur le cote droit de la fenetre de parametres, vous pouvez voir l'historique des objets trouves par cette recherche specifique.

![Trade Logs](images/trade_logs.png)

-   **Carte d'objet :** Affiche l'icone de l'objet, son nom et son prix de mise en vente.
-   **Informations du vendeur :** Affiche le nom du joueur et depuis combien de temps l'objet a ete mis en vente.
-   **Modificateurs :** Liste les modificateurs explicites de l'objet.
-   **Indicateurs de statut :**
    -   **Voyage :** Indique si le repaire du vendeur a ete visite avec succes.
    -   **Achat :** Indique si le message d'echange a ete copie/envoye avec succes.
-   **Filtrage :** Filtrer par statut (En attente, Succes, Echoue), plage de dates, URL de recherche ou recherche textuelle.
-   **Statistiques :** Des statistiques par jour, par URL de recherche et par session sont disponibles.

---

## 4. Limite de depenses

L'onglet **Limite de depenses** vous permet de definir des plafonds de depenses en devises pour vos recherches d'echange. Cela empeche les depenses excessives en arretant automatiquement les achats lorsque vos limites definies sont atteintes.

### Apercu

Les limites de depenses sont basees sur des regles : vous definissez combien d'une devise specifique vous etes pret a depenser, et le systeme suit votre progression en temps reel. Les regles peuvent s'appliquer a toutes les connexions d'echange ou a des connexions specifiques.

![Spend Limit](images/spend_limit_tab.png)

### Creation d'une regle

Cliquez sur le bouton vert **[+ Ajouter une limite]** pour ouvrir la boite de dialogue de creation de regle :

1. **Devise :** Selectionnez parmi 8 devises prises en charge — Orbe divin, Orbe exalte, Orbe du Chaos, Orbe royal, Orbe de Vaal, Orbe d'alchimie, Orbe d'annulation, Miroir de Kalandra.
2. **Montant limite :** Definissez la quantite maximale que vous souhaitez depenser.
3. **Selection de liens :** Choisissez a quelles connexions d'echange cette regle s'applique :
   - Ne rien selectionner = s'applique a **toutes les connexions** (regle globale).
   - Selectionner des connexions specifiques = s'applique uniquement a celles-ci.
4. Cliquez sur **[Enregistrer]** pour activer la regle.

### Tableau des regles

L'interface principale affiche toutes vos regles dans un tableau a 6 colonnes :

| Colonne | Description |
|---------|-------------|
| **Activer** | Case a cocher pour activer/desactiver la regle sans la supprimer |
| **Devise** | Icone et nom de la devise suivie |
| **Limite** | Montant maximal autorise |
| **Progression** | Barre de progression visuelle + texte "depense / limite (pourcentage %)". Couleurs : vert (< 75 %), jaune (>= 75 %), rouge (>= 100 %). Affiche un badge **ATTEINT** lorsque la limite est atteinte |
| **Applique a** | Affiche "Tous les liens" ou des badges en forme de pilule pour les connexions specifiques |
| **Actions** | Boutons Modifier (crayon), Reinitialiser le compteur (rotation), Supprimer (corbeille) |

### Fonctionnement

- Le systeme suit chaque devise depensee via les flux d'echange **Recherche en direct active** et **Achat manuel**.
- Lorsque la limite d'une regle est atteinte et que la regle est activee, les achats ulterieurs utilisant cette devise sont bloques.
- Les regles utilisent un suivi independant par devise — vous pouvez avoir des limites separees pour les Orbes divins et les Orbes du Chaos simultanement.
- Les regles desactivees sont visuellement attenuees (45 % d'opacite) et n'appliquent pas de limites.

### Panneau de resume

Sous le tableau des regles, un resume sous forme de cartes affiche les depenses agregees par connexion :
- Une carte par connexion plus une carte "Globale".
- Chaque carte affiche les depenses totales ventilees par devise avec des icones.

### Controles

- **[+ Ajouter une limite]** — Creer une nouvelle regle.
- **[Reinitialiser tout]** — Reinitialiser tous les compteurs de depenses a zero (les regles sont conservees).
- **[Reinitialiser]** par regle — Reinitialiser uniquement le compteur de cette regle.

---

## 5. Parametres

L'onglet **Parametres** est le centre de controle pour configurer le comportement global de l'application, l'integration au jeu et les preferences de l'interface utilisateur.

### Selection du jeu

- **Path of Exile 2 / Path of Exile 1 :** Selectionnez le mode de jeu auquel vous jouez actuellement. Cela ajuste les URL de recherche d'echange, la logique de detection de fenetre et la compatibilite du scanner.
- **Ligue :** Choisissez votre ligue actuelle (par exemple, Standard, Hardcore ou les ligues temporaires) dans le menu deroulant pour vous assurer que les recherches d'echange ciblent la bonne economie.

> **Remarque :** Les parametres Client de jeu, Ligue, Client HTTP et Methode de scan sont verrouilles lorsque des connexions d'echange ou des bots sont en cours d'execution. Vous verrez une fenetre modale expliquant quelles connexions doivent etre deconnectees avant de pouvoir modifier ces parametres. Deconnectez d'abord, puis modifiez le parametre.

### Type de scanner

Choisissez comment l'application lit les donnees du client de jeu.

- **WGC (Windows Graphics Capture) :**
  -   **Description :** Capture la fenetre du jeu visuellement meme lorsqu'elle est en arriere-plan. Recommande pour PoE 1 ou si le Scanner memoire n'est pas disponible.
  -   **Densite des coins :** Ajuste le seuil d'analyse des images (parametre avance).
  -   **Utiliser la fenetre entiere :** Lorsque active, analyse la fenetre de jeu entiere. Si desactive, vous pouvez definir manuellement une zone specifique de l'ecran a analyser (utile pour les moniteurs ultra-larges ou les configurations specifiques).
  -   **Selectionner la zone :** Outil interactif pour dessiner le rectangle d'analyse sur votre ecran.
- **Scanner memoire (PoE 2 uniquement) :**
  -   **Description :** Lit directement la memoire du jeu pour identifier les objets et les entites. C'est generalement plus rapide et plus precis pour PoE 2, mais necessite que le jeu soit dans un etat compatible.

### Client HTTP

Choisissez le backend HTTP pour les requetes d'echange :

- **WebView2 (par defaut) :** HTTP base sur un navigateur qui partage les cookies et les sessions avec le navigateur integre. Fonctionne directement.
- **TLS-Client DLL :** Un backend HTTP alternatif pour une meilleure compatibilite avec les connexions au site d'echange. Lorsqu'il est active, vous pouvez configurer :
  - **Type de navigateur :** Aleatoire, Chrome ou Firefox — determine le profil d'empreinte TLS.
  - Le profil selectionne (User-Agent, en-tetes Sec-Ch-Ua) est persiste entre les sessions.

> **Conseil :** Si vous rencontrez des problemes de connexion avec WebView2, essayez de passer au TLS-Client.

### Parametres de clic

Configurez la facon dont l'application interagit avec les entrees de souris du jeu, principalement pour les echanges automatises ou la gestion de l'inventaire.

- **Activer le clic automatique :** Interrupteur principal pour autoriser l'application a effectuer des clics de souris.
- **Nombre de clics :** Nombre de clics a effectuer par action (s'il n'y a pas de devise dans l'inventaire, l'objet peut ne pas etre achete du premier coup).
- **Intervalle de clic :** Delai (en millisecondes) entre les clics.
- **Delai d'attente du scan :** Duree maximale (en secondes) pendant laquelle le scanner tentera de trouver un objet avant d'abandonner.
- **Maintenir Ctrl :** Maintient automatiquement la touche `Ctrl` pendant les clics (utile pour deplacer rapidement des objets entre l'inventaire et la reserve).
- **Retour du curseur :** Remet le curseur de la souris a sa position d'origine apres avoir effectue une action de clic.
- **Bloquer les entrees :** Bloque temporairement les entrees de souris de l'utilisateur pendant que l'application effectue une action automatisee pour eviter les interferences.
- **Activer la limite de debit :** Limite la frequence des actions pour eviter d'etre signale par les serveurs de jeu.
- **Echange rapide :** Optimise les parametres pour des interactions d'echange rapides.
- **Clic de souris rapide :** Reduit le delai d'entree pour les evenements souris bas/haut.

### Avance

- **Retour au repaire :** Tente automatiquement de taper `/hideout` dans le chat apres certaines actions (si configure).
- **Mode streamer :** Masque l'overlay et les fenetres de l'application des logiciels de streaming (comme OBS) afin que les spectateurs ne voient que le jeu.

### Theme et apparence

- **Theme :** Choisissez parmi 8 themes visuels pour l'ensemble de l'application :
  - **Sombre** — Theme sombre par defaut avec un contraste subtil.
  - **Clair** — Theme clair pour les environnements bien eclaires.
  - **Bleu** — Theme sombre avec des couleurs d'accentuation bleues.
  - **Minuit** — Theme tres sombre avec une luminosite minimale.
  - **Emerald** — Theme sombre avec des couleurs d'accent vertes.
  - **Rose** — Theme sombre avec des couleurs d'accent roses.
  - **Nord** — Theme sombre inspire de la palette Nord.
  - **Sunset** — Theme sombre chaleureux avec des accents orange/ambre.
- **Echelle de police :** Ajustez la taille globale du texte (0,8x a 1,5x) pour une meilleure lisibilite sur les ecrans haute resolution.

### Langue et interface

- **Langue :** Changez la langue de l'interface de l'application (par exemple, anglais, russe, coreen, etc.). 11 langues sont prises en charge.
- Toutes les chaines liees au theme sont localisees dans toutes les langues prises en charge.

![Settings Tab](images/settings_tab.png)

---

## 6. AutoPot [PoE 2]

L'onglet **AutoPot** fournit une utilisation automatisee des flacons et des fonctionnalites utilitaires specifiquement pour Path of Exile 2. Il comprend un systeme complet de gestion de la sante (HP), du bouclier d'energie (ES) et du mana (MP) de votre personnage grace a des actions automatisees et des overlays visuels.

### Fonctionnalites principales

#### 1. Peripherique d'entree et etat du pilote

Le systeme repose sur une manette virtuelle pour simuler les entrees en toute securite.

- **Pilote ViGEmBus :** Verifie si le pilote ViGEmBus requis est installe et fournit un lien de telechargement s'il est manquant.
- **Detection de la manette :** Detecte automatiquement les manettes physiques (Gamepad) et les manettes virtuelles.
- **Avertissements de securite :** Avertit si vous avez lie des touches de manette mais qu'aucune manette n'est detectee.

#### 2. Overlay des statistiques vitales (HUD)

Un overlay visuel personnalisable qui affiche vos HP, ES et MP actuels par-dessus le jeu.

- **Modes d'affichage :** Choisissez parmi 7 styles differents :
  - *Barres horizontales* (Apparence classique)
  - *Barres verticales* (Vue laterale compacte)
  - *Texte en pourcentage* (Affichage textuel simple)
  - *Cercles* (Indicateurs en anneau)
  - *Blocs compacts* (Carres minimalistes)
  - *Points minimaux* (Points discrets)
  - *Panneau de verre* (Fond transparent)
- **Personnalisation :**
  - **Echelle :** Ajustez la taille de l'overlay (0,5x a 3,0x).
  - **Visibilite :** Affichez ou masquez independamment les barres HP, ES et MP.
  - **Valeurs numeriques :** Basculez entre pourcentage et nombres absolus.
  - **Deplacable :** Lorsque le menu est ouvert, un "Indice de deplacement" apparait, vous permettant de deplacer l'overlay n'importe ou sur l'ecran.

#### 3. Modes d'automatisation

Selectionnez la logique qui correspond le mieux a votre build de personnage :

- **Vie :** Surveille les HP uniquement.
- **Bouclier d'energie (ES) :** Surveille l'ES uniquement.
- **Vie + ES :** Surveille les deux.
- **Mind Over Matter (MOM) :** Surveille le MP (souvent utilise pour l'attenuation des degats).
- **MOM + Vie :** Surveille le MP et les HP.
- **MOM + ES :** Surveille le MP et l'ES.
- **Tout :** Surveille les HP, l'ES et le MP simultanement.

#### 4. Configuration des seuils

Controle precis du moment ou les potions sont utilisees.

- **Curseurs :** Definissez le pourcentage de seuil (1-100 %) pour les HP, l'ES et le MP. Lorsque les valeurs descendent en dessous de ce niveau, la touche correspondante est declenchee.
- **Visibilite intelligente :** Seuls les curseurs pertinents pour votre **Mode** selectionne sont affiches pour garder l'interface propre.

#### 5. Deconnexion automatique (Chicken)

Une fonctionnalite de securite pour se deconnecter automatiquement si vos statistiques vitales tombent a un niveau critique.

- **Declencheurs independants :** Bascules d'activation et seuils independants pour les HP, l'ES et le MP.
- **Indicateurs visuels :** Les seuils sont visualises sur l'overlay des statistiques vitales sous forme de lignes pointillees ou de marqueurs, montrant exactement quand la deconnexion se declenchera.

#### 6. Raccourcis clavier et delais

Configurez les touches a appuyer pour chaque action.

- **Touche 1 :** Generalement utilisee pour la sante (HP) ou le bouclier d'energie (ES) selon le mode selectionne.
- **Touche 2 :** Generalement utilisee pour le mana (MP) ou comme declencheur de flacon secondaire.
- **Touche 3 :** Touche dediee au bouclier d'energie (ES), disponible exclusivement en mode "Tout".
- **Types d'entree :** Prend en charge les touches de clavier et les boutons de manette.
- **Delais :** Definissez un temps de recharge (en millisecondes) pour chaque touche afin d'eviter de declencher les actions trop rapidement.

![AutoPot Tab](images/autopot_tab.png)
---

## 7. Radar [PoE 2]

Un assistant visuel avance et un systeme d'overlay de carte concu specifiquement pour Path of Exile 2. Il aide a la navigation, au suivi des entites et au filtrage.

### Fonctionnalites principales

#### 1. Parametres generaux

Personnalisez le comportement principal du radar.

- **Afficher la carte praticable :** Active/desactive la visualisation du maillage de navigation du jeu (terrain praticable). Utile pour voir les chemins valides dans les zones sombres.
  - **Couleur :** Personnalisez la couleur de l'overlay de carte.
  - **Epaisseur de bordure :** Ajustez l'epaisseur du contour des bordures de carte.
- **Correction de carte :** Active un mode de correction pour les problemes d'alignement de carte.
- **Logique de visibilite :**
  - **Masquer en ville/repaire :** Desactive automatiquement le radar dans les zones sures pour reduire l'encombrement.
  - **Masquer en arriere-plan :** Masque l'overlay lorsque la fenetre du jeu n'est pas au premier plan (alt-tab).
  - **Masquer en pause :** Masque l'overlay lorsque le jeu est en pause.
  - **Masquer hors de la bulle reseau :** Masque les entites qui sont en dehors de la portee de mise a jour du serveur pour eviter les entites "fantomes" (donnees obsoletes).
- **Afficher les noms des joueurs :** Active/desactive l'affichage des noms au-dessus des joueurs.

![Radar Walkable Map](images/radar_walkable_map.png)
#### 2. Icones

Personnalisez la representation visuelle des entites sur le radar.

- **Groupes :** Les entites sont classees en groupes (Base, Ligue, Breche, Delirium, Expedition, etc.).
- **Personnalisation :** Pour chaque groupe, vous pouvez attribuer des icones specifiques et ajuster leur taille. Cela vous permet de differencier un monstre normal, un boss ou une mecanique de ligue specifique d'un coup d'oeil.

![Radar Icons](images/radar_icons.png)

#### 3. Eclaireur de chemin

Un outil de navigation puissant qui dessine des lignes/chemins vers des cibles specifiques.

- **Activer l'eclaireur de chemin :** Active/desactive le systeme de dessin de chemin.
- **Multicolore :** Randomise les couleurs des chemins pour une meilleure distinction entre plusieurs cibles.
- **POI importants :** Active l'affichage des "Points d'interet" (comme les objectifs de quete ou les points de passage) avec des fonds de texte optionnels.
- **Gestion des cibles :**
  - **Ajouter une cible :** Ajouter manuellement une cible par nom.
  - **Ajouter depuis la carte :** Entrer en mode interactif pour cliquer sur un objet du radar et l'ajouter comme cible.
  - **Ajouter en global/zone :** Choisir si la cible doit etre suivie dans toutes les zones (Global) ou uniquement dans la zone actuelle (Zone).
- **Zones ignorees :** Vous pouvez desactiver l'eclaireur de chemin dans des zones specifiques pour eviter l'encombrement.

![Path Finder In-Game](images/radar_pathfinder_ingame.png)
#### 4. Filtres (Gestion des entites)

Affinez quelles entites sont affichees sur le radar et comment elles sont presentees.

- **Ajouter des entites a proximite :** Une liste deroulante qui analyse la memoire actuelle a la recherche d'entites valides pres du joueur (Monstres, Coffres, PNJ, etc.). Selectionnez une entite et cliquez sur "Ajouter" pour creer instantanement un filtre pour celle-ci.
- **Saisie manuelle :** Pour les utilisateurs avances, permet d'ajouter des filtres en tapant manuellement le chemin des metadonnees.
- **Mode edition :** Cliquez sur le bouton "E" a cote de n'importe quel filtre pour ouvrir l'editeur detaille :
  - **Nom :** Definir un nom d'affichage personnalise.
  - **Couleur :** Choisir une couleur de texte personnalisee.
  - **Icone :** Activer/desactiver l'affichage de l'icone, choisir une icone specifique et ajuster sa taille.
  - **Dessiner le chemin :** Bascule specifique pour dessiner un chemin vers cette entite (si l'eclaireur de chemin est active).
  - **Ignorer :** Masquer completement cette entite du radar.

![Filters](images/radar_filters.png)
---

## 8. Optimiseur

L'onglet **Optimiseur** est un outil complet concu pour optimiser les performances du jeu et personnaliser les elements visuels. Il fonctionne en modifiant les fichiers de donnees du jeu (`.ggpk` ou similaire) pour desactiver ou modifier des fonctionnalites graphiques specifiques.

### Fonctionnalites principales

#### Selection du jeu et configuration

- **Version du jeu :** Prise en charge de Path of Exile 1 et Path of Exile 2.
- **Configuration du chemin :** Vous devez specifier le chemin vers le fichier `Content.ggpk` du jeu (ou le repertoire `Bundles2` pour PoE 2). L'outil inclut un explorateur de fichiers et une validation pour garantir que le bon chemin est selectionne.
- **Systeme de sauvegarde :**
  - **Creer une sauvegarde :** Cree automatiquement des sauvegardes des fichiers originaux avant d'appliquer des correctifs.
  - **Tout restaurer :** Un seul bouton pour annuler toutes les modifications et restaurer le jeu dans son etat d'origine.
  - **Effacer la sauvegarde :** Supprime les sauvegardes et les hachages stockes (utile si vous souhaitez repartir de zero).
  - **Mises a jour du jeu :** Detecte automatiquement si le jeu a ete mis a jour et vous invite a creer une nouvelle sauvegarde pour eviter la corruption.

#### Correctifs de performance

Activez/desactivez des correctifs individuels pour desactiver des effets graphiques specifiques. Cela peut augmenter significativement les FPS sur les systemes moins puissants.

- **Brouillard / Brouillard d'Atlas :** Supprime les effets de brouillard des cartes et de l'Atlas.
- **Ombres et lumieres :** Desactive les ombres dynamiques et les calculs d'eclairage.
- **Particules :** Supprime les particules environnementales (pluie, poussiere) et les effets de particules generaux.
- **Cadavres :** Empeche le rendu des cadavres (PoE 1 uniquement).
- **Delirium :** Supprime le brouillard visuel et l'overlay associes a la ligue Delirium.
- **Suppression des EPK :** Supprime les paquets d'effets pour des visuels plus nets.
- **Camera :** Active les limites de zoom etendues de la camera (configurable via un curseur).

![Patches](images/smoother_patches.png)

#### Outils de personnalisation avancee

##### 1. Modifications de couleurs

Personnalisez les couleurs du texte des modificateurs et statistiques des objets.

- **Rechercher et ajouter :** Recherchez des statistiques specifiques (par exemple, "Degats physiques") et attribuez-leur une couleur personnalisee.
- **Predefinis :** Inclut des predefinis par defaut pour les modifications dangereuses (Reflexion, Pas de regeneration) ou les objets de valeur.
- **Exporter/Importer :** Partagez vos configurations de couleurs avec d'autres via des fichiers JSON.
- **Modifier les descriptions :** Vous pouvez meme reecrire la description textuelle des modifications pour plus de clarte.

![Color Mods](images/smoother_color_mods.png)

##### 2. Effets de sorts

Un editeur puissant base sur une arborescence pour desactiver des effets de sorts specifiques.

- **Vue en arborescence :** Parcourez tous les effets du jeu organises par categorie.
- **Desactivation selective :** Desactivez les effets pour des competences specifiques (par exemple, "Decharge", "Tir de tornade") pour reduire l'encombrement visuel sans tout supprimer.
- **Recherche :** Trouvez rapidement des effets par nom.

![Spell Effects](images/smoother_spell_effects.png)

##### 3. Ecran noir (Mode performance)

Un mode d'optimisation extreme qui supprime les textures et les shaders, rendant le monde du jeu principalement noir tout en gardant les elements de jeu essentiels visibles.

- **Extensions de fichiers :** Choisissez quels types de fichiers ignorer (par exemple, textures `.dds`, sons `.wav`).
- **Blocs d'animation :** Desactivez des categories d'animation specifiques comme les effets de particules, les lumieres ou les evenements de vent.
- **Parametres SkinMesh :**
  - **Liste d'ignorance :** Selectionnez des modeles 3D specifiques (metadonnees) a garder visibles meme en mode ecran noir. C'est crucial pour garder votre personnage, certains boss ou des mecaniques importantes visibles.
  - **Analyse :** L'outil analyse les fichiers du jeu pour construire une liste complete des modeles disponibles que vous pouvez activer/desactiver.

![Black Screen Result](images/smoother_black_screen_result.png)
---

## 9. AutoCraft

L'onglet **AutoCraft** fournit un outil d'automatisation puissant pour fabriquer des objets en utilisant du spam de devises (par exemple, Orbe du Chaos) jusqu'a ce que des modificateurs specifiques soient obtenus.

### Apercu

AutoCraft fonctionne en appliquant automatiquement une devise selectionnee a un objet de maniere repetee. Apres chaque application, il analyse les modificateurs de l'objet pour verifier s'ils correspondent a vos criteres souhaites. Si une correspondance est trouvee, le processus s'arrete immediatement.

### Pour commencer

Allez dans l'onglet Optimiseur -> Specifiez le chemin vers le fichier .ggpk -> Cliquez sur Charger les donnees (c'est tres important ! car nous devons obtenir les informations de modification depuis le client de jeu)

1. **Activer le module :** Allez dans l'onglet **AutoCraft** dans la fenetre principale de POEFixer et cochez la case **"Activer AutoCraft"**.
2. **Activation en jeu :**
   - Basculez vers la fenetre du jeu.
   - Survolez avec votre curseur de souris l'objet que vous souhaitez fabriquer dans votre inventaire.
   - Appuyez sur **`Ctrl + Alt`**.
   - Cela ouvrira la fenetre de l'**overlay AutoCraft**.

### Description de l'interface (L'overlay)

Le processus de fabrication est entierement gere via la fenetre d'overlay en jeu.

![AutoCraft](images/autocraft_overlay.png)

- **Objet cible :** Affiche le nom de l'objet actuellement selectionne pour la fabrication.
- **Devise :** Un menu deroulant pour selectionner le type de devise que vous souhaitez utiliser (par exemple, Orbe du Chaos, Orbe d'alteration). L'outil detecte automatiquement les devises disponibles dans votre inventaire.
- **Limite :** Une fonctionnalite de securite qui definit le nombre maximal de devises a utiliser. La valeur par defaut est 10. Le bot s'arretera si cette limite est atteinte, empechant la perte accidentelle de toute votre devise.
- **Recherche de modifications :**
  - Tapez dans ce champ pour rechercher des modificateurs specifiques (par exemple, "vie maximale", "resistance").
  - Une liste de modifications correspondantes apparaitra ci-dessous. Cliquez sur une modification pour la selectionner en vue de la configuration.
- **Configuration de la modification :**
  - Une fois qu'une modification est selectionnee, vous pouvez definir des valeurs minimales pour ses statistiques (par exemple, si vous voulez au moins "+80 a la vie maximale", definissez la valeur a 80).
  - Cliquez sur le bouton **"+ Ajouter"** pour l'ajouter a votre liste de cibles.
- **Liste des modifications cibles :**
  - Affiche tous les criteres que vous recherchez.
  - **Logique :** Le systeme utilise la logique **"OU"**. Cela signifie que si *une seule modification* de cette liste est trouvee sur l'objet avec les valeurs requises, le processus de fabrication s'arretera comme un "Succes".
  - Utilisez les boutons "Modifier" ou "X" (Supprimer) pour gerer vos cibles.

### Processus de fabrication

1. **Preparation :** Assurez-vous d'avoir suffisamment de la devise selectionnee dans votre inventaire.
2. **Demarrage :** Cliquez sur le bouton vert **"DEMARRER LA FABRICATION"** dans l'overlay.
3. **Execution :**
   - Le bot fera automatiquement un clic droit sur la devise.
   - Il maintiendra **Maj** pour activer l'application en masse.
   - Il fera un clic gauche sur l'objet cible pour appliquer la devise.
   - Apres chaque clic, il lit instantanement les nouveaux modificateurs de l'objet.
4. **Arret :**
   - **Succes :** Une modification correspondante est trouvee.
   - **Limite atteinte :** La limite de devise configuree est atteinte.
   - **Arret manuel :** Vous cliquez sur le bouton "ARRETER".
   - **Arret d'urgence :** Appuyez sur le raccourci d'arret d'urgence (par defaut : Echap).
   - **Erreur :** Si l'objet ou la devise est deplace/perdu.

> **Avertissement :** Le bot simule des clics de souris. Ne deplacez pas votre souris et n'utilisez pas le clavier pendant que le processus de fabrication est en cours (sauf pour appuyer sur le raccourci d'arret d'urgence ou cliquer sur Arreter dans l'interface).

### Parametres

Le module AutoCraft dispose de parametres configurables :

- **Chronometrage :**
  - Delai de clic (1-1000 ms, par defaut : 130 ms) — delai entre les clics de fabrication.
  - Duree du clic (1-200 ms, par defaut : 24 ms) — duree de maintien d'un clic.
  - Delai avant clic (1-500 ms, par defaut : 60 ms) — delai avant chaque clic.
  - Delai apres clic droit (1-1000 ms, par defaut : 100 ms) — delai apres le clic droit sur la devise.
  - Tentatives maximales sans changement (1-10, par defaut : 3) — tentatives si les modifications ne changent pas.
- **Comportement :**
  - Devise maximale par defaut (1-1000, par defaut : 10) — devise maximale a utiliser par session.
  - Arreter a la premiere correspondance — s'arreter a la premiere modification reussie.
  - Selection automatique de la devise — selectionner automatiquement la bonne devise.
  - Verifier les modifications a chaque clic — verifier les changements de modification apres chaque application.
- **Securite :**
  - Touche d'arret d'urgence (par defaut : Echap) — arrete instantanement le processus de fabrication.
- **Journal de fabrication :** Basculer l'affichage d'un journal d'historique de fabrication defilable (50 entrees maximum par defaut).

### Custom Craft (Editeur de noeuds)

Le sous-onglet **Custom Craft** dans AutoCraft fournit un editeur visuel de graphes de noeuds (similaire aux Blueprints d'Unreal Engine) pour creer des flux d'artisanat automatises complexes.

#### Demarrage

1. Allez dans l'onglet **AutoCraft** et selectionnez le sous-onglet **Custom Craft**.
2. Cliquez sur **[+ New Config]** pour creer une nouvelle configuration.
3. Glissez des noeuds depuis le menu contextuel (clic droit sur le canevas).
4. Connectez les noeuds en tirant des pins de sortie vers les pins d'entree.
5. Cliquez sur **[Run]** pour executer le graphe.

#### Interface de l'editeur

- **Canevas :** Glisser pour panoramiquer, defiler pour zoomer. Clic droit pour le menu de creation de noeuds.
- **Barre d'outils :** Nouveau/Sauvegarder/Charger/Importer/Exporter, Executer/Arreter.
- **Onglets de configuration :** Plusieurs configurations ouvertes simultanement.
- **Panneau de proprietes :** Barre laterale droite avec les parametres du noeud selectionne.
- **Annuler/Retablir :** Ctrl+Z / Ctrl+Y (jusqu'a 50 etapes).
- **Sauvegarde automatique :** Les configurations modifiees sont sauvegardees apres 2 secondes d'inactivite.

#### Types de pins

| Pin | Couleur | Forme | Description |
|-----|---------|-------|-------------|
| Exec | Blanc | Triangle | Flux d'execution |
| Bool | Rouge | Cercle | Valeurs Vrai/Faux |
| Int | Vert | Cercle | Nombres entiers |
| Float | Vert citron | Cercle | Nombres decimaux |
| String | Orange | Cercle | Valeurs textuelles |
| Item | Violet | Losange | References d'objets |
| Inventory | Cyan | Losange | References d'inventaire |
| Entity | Jaune | Losange | References d'entites |

#### Noeuds disponibles (29 au total)

**Controle de flux (6) :** Start, Branch (If), WhileLoop, ForLoop, Delay, Log.

**Stash & Inventaire (5) :** OpenStash, SwitchStashTab, TakeItemFromStash, CloseStash, CheckCursor.

**Inspection d'objets (5) :** GetItemMods, GetModAtIndex, HasMod (Any/Minimum/Maximum/Exact), GetItemRarity, GetItemBaseName.

**Artisanat (3) :** FindItemInInventory (avec selecteur visuel), FindCurrency, UseCurrencyOnItem (prend en charge l'artisanat inter-onglets).

**Comparaison & Logique (5) :** CompareInt, CompareString, AND, OR, NOT.

**Variables (2) :** SetVariable, GetVariable.

**Utilitaires (2) :** Comment, Reroute.

#### Artisanat inter-onglets

Custom Craft prend en charge l'artisanat lorsque la devise et l'objet cible se trouvent dans differents onglets de stash.

#### Modeles

Un modele integre **Chaos Orb Reroll** est inclus comme point de depart.

#### Stockage des configurations

Les configurations sont sauvegardees en JSON dans `Configs/custom_craft/`. Import/Export possible.

---

## 10. Barres de sante

L'onglet **Barres de sante** offre un systeme d'overlay hautement personnalisable qui affiche les barres de sante (HP) et de bouclier d'energie (ES) directement au-dessus des entites dans le monde du jeu. Cette aide visuelle vous aide a identifier rapidement les cibles prioritaires, a surveiller votre propre statut et a executer des mecaniques comme la Frappe d'execution avec precision.

### Parametres globaux

Ces parametres s'appliquent a l'ensemble du systeme de barres de sante ou definissent les valeurs par defaut.

- **Activer les barres de sante :** Active ou desactive l'ensemble de la fonctionnalite.
- **Afficher en ville / Afficher dans le repaire :** Choisissez d'afficher ou non les barres de sante lorsque vous etes dans des zones sures comme les villes ou votre repaire.
- **Interpoler la position :** Lisse le mouvement des barres de sante pour correspondre au mouvement de l'entite.
  - **Taux d'interpolation :** Ajuste la vitesse de lissage (en millisecondes). Des valeurs plus basses sont plus reactives, tandis que des valeurs plus elevees sont plus fluides.
- **Decalage en hauteur :** Ajuste globalement la position verticale de toutes les barres de sante par rapport au modele de l'entite (utile si les barres flottent trop haut ou penetrent dans le modele).
- **Seuils de Frappe d'execution :**
  - Definissez le pourcentage de HP auquel la barre change de couleur pour indiquer que le monstre est dans la portee de la Frappe d'execution.
  - Configurable separement pour les monstres **Blancs**, **Magiques**, **Rares** et **Uniques**.

![HealthBars Global](images/healthbars_global.png)

### Groupes d'entites

Vous pouvez configurer independamment les barres de sante pour differents types d'entites. Cela vous permet, par exemple, d'avoir de grandes barres distinctes pour les boss uniques tout en gardant les barres des monstres blancs subtiles ou masquees.

**Groupes pris en charge :**

- **Monstres blancs :** Ennemis normaux.
- **Monstres magiques :** Ennemis bleus.
- **Monstres rares :** Ennemis jaunes.
- **Monstres uniques :** Boss et ennemis uniques.
- **Monstres amicaux :** Serviteurs et PNJ allies.
- **Joueur :** Votre personnage et les autres joueurs.

### Configuration par groupe

Chaque groupe a sa propre section repliable avec les options suivantes :

#### Visibilite et elements

- **Activer le groupe :** Active/desactive les barres de sante pour ce groupe specifique.
- **Afficher la barre de sante :** Affiche la barre HP principale.
- **Afficher la barre ES :** Affiche la barre de bouclier d'energie (empilee au-dessus de la barre HP).
- **Afficher la Frappe d'execution :** Change la couleur de la barre HP lorsque la cible est en dessous du seuil de Frappe d'execution defini.
- **Afficher le texte :** Affiche la valeur numerique des HP (par exemple, "1,5M", "100K").
  - **Afficher le fond du texte :** Ajoute un cadre d'arriere-plan derriere le texte pour une meilleure lisibilite.

#### Couleurs

Personnalisez l'apparence visuelle avec un selecteur de couleurs complet (supporte la transparence) :

- **Couleur de sante :** Couleur de la barre HP.
- **Couleur ES :** Couleur de la barre de bouclier d'energie.
- **Couleur d'arriere-plan :** Couleur d'arriere-plan de la partie vide des barres.
- **Couleur du texte :** Couleur du texte numerique.
- **Fond du texte :** Couleur du cadre d'arriere-plan du texte.

#### Dimensions et disposition

- **Echelle (Largeur/Hauteur) :** Ajuste la taille de la barre de sante.
- **Decalage (X/Y) :** Affinez la position de la barre par rapport a l'entite (decalage en pixels).
- **Graduations :** Ajoute des reperes verticaux a la barre pour aider a estimer les pourcentages de HP.
- **Epaisseur de bordure :** Ajuste l'epaisseur du contour noir autour des barres.
- **Espacement des barres :** Definit l'espacement vertical entre la barre HP et la barre ES.

![HealthBars In-Game](images/healthbars_ingame.png)
---

## 11. Atlas

L'onglet **Atlas** fournit un overlay complet pour l'Atlas en jeu, offrant une visualisation amelioree, un eclairage de chemin et des outils de gestion pour rationaliser votre strategie de cartographie. Il vous aide a suivre la progression, a trouver des cartes specifiques et a planifier votre itineraire a travers l'Atlas.

### Fonctionnalites principales

#### 1. Overlay interactif

La fonctionnalite principale est un overlay hautement personnalisable qui se dessine directement sur l'ecran de l'Atlas en jeu.

- **Activer l'overlay :** Active/desactive l'ensemble du systeme d'overlay Atlas.
- **Masquer quand non focalise :** Masque automatiquement l'overlay lorsque la fenetre du jeu n'est pas au premier plan pour economiser les ressources et l'espace ecran.
- **Mode manette :** Navigation optimisee et ajustements d'affichage pour les joueurs utilisant une manette.

![Atlas Overlay](images/atlas_overlay.png)

#### 2. Recherche et navigation

Localisez facilement des cartes specifiques ou planifiez votre chemin de progression.

- **Rechercher des cartes :** Une barre de recherche dediee vous permet de taper un nom de carte (correspondances partielles prises en charge). L'overlay mettra en surbrillance les cartes correspondantes.
- **Eclairage visuel de chemin (Dessiner des lignes) :**
  - **Lignes de route :** Dessine des lignes de connexion entre les noeuds pour visualiser les chemins.
  - **Epaisseur du chemin :** Epaisseur ajustable pour une meilleure visibilite.
  - **Lignes de recherche :** Dessine des lignes depuis votre position actuelle/noeud de depart vers les cartes correspondant a votre requete de recherche.
  - **Lignes de citadelle/tour :** Dessine des lignes vers des objectifs importants comme les citadelles ou les tours.
  - **Curseurs de portee :** Configurez la distance maximale pour dessiner ces lignes afin d'eviter d'encombrer l'ecran.

#### 3. Personnalisation de l'affichage

Filtrez ce qui est affiche pour vous concentrer sur vos objectifs actuels.

- **Masquer les completees :** Masque les cartes que vous avez deja completees (objectif bonus rempli).
- **Masquer les inaccessibles :** Masque les cartes que vous ne pouvez pas actuellement atteindre ou executer.
- **Systeme de grille :**
  - **Afficher la grille :** Superpose une grille sur l'Atlas pour une estimation plus facile des coordonnees.
  - **Ignorer les completees :** Supprime les cellules de grille pour les zones completees.
  - **Couleur personnalisee :** Couleurs de lignes de grille entierement personnalisables.

#### 4. Ameliorations visuelles

Personnalisez l'apparence de l'overlay selon vos preferences.

- **Badges de carte :** Affiche des icones ou des badges textuels sur les cartes indiquant leur palier, biome ou proprietes specifiques.
- **Bordures de biome :** Dessine une bordure coloree autour des cartes appartenant a des biomes specifiques.
  - **Epaisseur :** Epaisseur de bordure ajustable.
- **Couleurs et echelle :**
  - **Couleurs d'arriere-plan/police :** Definissez les couleurs par defaut globales pour les elements de l'overlay.
  - **Multiplicateur d'echelle :** Ajustez la taille des elements de l'overlay (texte, icones) par rapport a l'interface du jeu.
  - **Ajustement de l'ancrage :** Affinez l'alignement de l'overlay s'il ne correspond pas parfaitement a la fenetre du jeu.

#### 5. Gestion des biomes et du contenu

Controle detaille de la mise en valeur de mecaniques de jeu et de regions specifiques.

- **Parametres de biome :** Activez/desactivez la visibilite et personnalisez les couleurs de bordure pour chaque biome specifique.
- **Parametres de contenu :**
  - **Badges :** Configurez les mises en surbrillance pour des types de contenu specifiques (par exemple, Breche, Delirium, Expedition, Rituel) associes aux cartes.
  - **Remplacements :** Pour chaque type de contenu, vous pouvez definir des couleurs d'arriere-plan et de police personnalisees pour les faire ressortir.

#### 6. Groupes de cartes

Creez des collections personnalisees de cartes pour suivre des strategies specifiques (par exemple, "Farming", "Rush de boss").

- **Groupes personnalises :** Creez des groupes de cartes nommes.
- **Organisation :** Reordonnez les groupes, supprimez-les ou renommez-les.
- **Style :** Attribuez des couleurs d'arriere-plan et de police uniques a chaque groupe pour une identification visuelle rapide sur l'Atlas.
- **Gestion :** Ajoutez ou supprimez facilement des cartes d'un groupe par nom.

![Map Groups](images/atlas_map_groups.png)

---

## 12. Raccourcis (Raccourcis personnalises)

L'onglet **Raccourcis** est un systeme d'automatisation et de macros puissant qui vous permet de creer des comportements complexes, des scripts de visee automatique et des declencheurs bases sur des reactions. Il est divise en deux sections principales : **Raccourcis personnalises** et **Raccourcis systeme**.

### Raccourcis personnalises

Cette section vous permet de definir vos propres macros. Vous pouvez les organiser en groupes, definir des conditions specifiques et enchainer plusieurs actions.

#### Groupes

- **Ajouter un groupe :** Creez un nouveau dossier pour organiser vos raccourcis (par exemple, "Combat", "Buffs").
- **Activer/Desactiver :** Activez ou desactivez des groupes entiers d'un seul coup.
- **Renommer :** Double-cliquez sur le nom d'un groupe pour le renommer.

#### Configuration des raccourcis

Chaque raccourci se compose d'une identite, d'une touche de declenchement/sortie, de conditions globales et d'une liste d'actions.

1.  **Identite :**
    -   **Active :** Activer/desactiver les raccourcis individuellement.
    -   **Nom :** Double-cliquez pour renommer (par exemple, "Auto Pot", "Visee auto").
    -   **ID :** Un numero unique (par exemple, #1) utilise pour le chainage de macros.

2.  **Conditions globales :**
    -   **Focus :** Si coche, le raccourci ne fonctionne que lorsque la fenetre du jeu est au premier plan (empeche les declenchements accidentels en alt-tab).
    -   **Zone sure :** Si coche, le raccourci est desactive dans les villes et les repaires (empeche le gaspillage de ressources).

3.  **Touche de sortie (Declencheur) :**
    -   Cliquez sur le bouton pour attribuer une touche (clavier, souris ou manette).
    -   **Fonction :** C'est la touche que le programme simulera en appuyant lorsque les actions sont executees. Elle peut egalement servir de declencheur manuel pour les actions "Chaine".
    -   **Modificateurs :** Prend en charge Ctrl, Maj, Alt et Gamepad LT.

#### Actions

Vous pouvez ajouter plusieurs actions a un seul raccourci. Elles s'executent en sequence ou en boucle selon leurs parametres.

-   **Repetition :**
    -   Appuie simplement sur la touche de sortie de maniere repetee.
    -   **Infini :** S'execute indefiniment tant que le raccourci est actif.
    -   **Compteur :** S'execute un nombre specifique de fois.
    -   **Intervalle :** Temps (ms) entre les appuis.

-   **Chaine (Lier les raccourcis) :**
    -   Declenche un *autre* raccourci par son ID.
    -   **Mode de declenchement :**
        -   *Programme uniquement :* Se declenche uniquement si ce raccourci a ete declenche automatiquement.
        -   *Utilisateur uniquement :* Se declenche uniquement si VOUS avez physiquement appuye sur la touche.
        -   *Toujours :* Se declenche dans les deux cas.
    -   **Delai :** Temps d'attente avant de declencher le raccourci suivant.

-   **Statistiques vitales (Sante / Bouclier d'energie / Mana) :**
    -   Declenche l'appui de touche lorsque vos HP/ES/Mana satisfont une condition (par exemple, `< 50 %`).
    -   Utile pour Auto-Pot, deconnexion automatique ou competences de panique.

-   **Buffs / Charges :**
    -   **Verifier les charges :** Se declenche en fonction du nombre de charges de Pouvoir/Frenesie/Endurance/Esprit.
    -   **Verifier le buff :** Se declenche si un nom de buff specifique est present/absent ou a un certain nombre de cumuls/temps restant.
    -   **Baton charge :** Verification specifique pour "charged_staff_stack".

-   **Nombre de monstres :**
    -   Se declenche lorsqu'un certain nombre de monstres (avec des filtres de rarete optionnels) se trouvent dans un rayon specifique.
    -   Utile pour utiliser automatiquement des competences de zone lorsque vous etes entoure.

-   **Maintien :**
    -   Maintient la touche de sortie enfoncee pendant une duree specifiee (ms).

-   **DeplacementSouris (Visee automatique) :**
    -   L'action la plus avancee. Elle trouve une cible, deplace le curseur de la souris vers elle et (optionnellement) appuie sur la touche.
    -   **Types de cibles :**
        -   **Monstre :** Filtrer par rarete (Normal/Magique/Rare/Unique).
        -   **Coffre :** Filtrer par type (Boite forte, Expedition, Breche, etc.).
        -   **Joueur/PNJ :** Selectionner des noms specifiques de la zone actuelle.
        -   **Personnalise :** Cibler n'importe quelle entite par son chemin de metadonnees.
    -   **Parametres :**
        -   **Rayon :** Distance maximale de recherche des cibles.
        -   **Temps de maintien :** Duree de suivi de la cible.
        -   **Mode debug :** Dessine un cercle rouge (rayon) et un texte blanc (metadonnees de l'entite) dans l'overlay.
        -   **Analyser tout :** Ignore les filtres standards et cible tout (pour les tests).

### Raccourcis systeme

Raccourcis globaux integres pour controler l'application.

- **Basculer le menu :** Afficher/Masquer le menu de l'overlay. Prend en charge les modificateurs (Aucun, Ctrl, Maj, Alt).
- **Arreter l'echange :** Arret d'urgence pour l'automatisation des echanges. Prend en charge les modificateurs.
- **Mettre en pause la recherche en direct :** Mettre en pause toutes les notifications de recherche en direct. Prend en charge les modificateurs.
- **Raccourci du bot :** Demarrer/arreter le bot.
- **Radar - Ajouter depuis la carte :** Ajoute l'entite sous votre curseur a la liste de filtres du radar.
- **Radar - Ajouter un POI :** Ajoute un point d'interet a l'emplacement du curseur.

![Hotkeys](images/hotkeys_custom.png)
---

## 13. Notifications

L'onglet **Notifications** configure comment et ou vous recevez des alertes concernant les evenements d'echange et l'activite du jeu. Il prend en charge trois canaux de notification : notifications de bureau, messages Discord et messages Telegram.

### Notifications de bureau

Notifications toast systeme Windows qui apparaissent sur votre ecran.

- **Activer les notifications de bureau :** Interrupteur principal.
- **Position :** Choisissez ou les notifications apparaissent — Haut-Droite, Haut-Gauche, Bas-Droite, Bas-Gauche.
- **Duree d'affichage :** Duree pendant laquelle la notification reste visible (3-30 secondes).
- **Activer le son :** Joue un effet sonore lorsqu'une notification apparait.
- **Options d'affichage :**
  - **Afficher l'icone :** Affiche l'image de l'icone de l'objet.
  - **Afficher le prix :** Affiche le prix et la devise de mise en vente.
  - **Afficher le vendeur :** Affiche le nom du compte du vendeur.
  - **Afficher les modifications :** Liste les modificateurs explicites de l'objet.
- **[Tester la notification]** — Envoie un exemple de notification pour previsualiser vos parametres actuels.

![Notification Popup](images/notification_popup.png)
### Notifications a distance (Fonctionnalite payante)

Recevez des notifications sur votre telephone ou bureau via Discord ou Telegram lorsque vous etes loin du jeu.

> **Remarque :** Les notifications a distance necessitent un niveau de licence payant.

#### Integration Discord

- **Indicateur de statut :** Affiche "Lie" (vert) ou "Non lie" (jaune).
- **[Lier Discord]** — Ouvre un flux OAuth2 pour connecter votre compte Discord. Vous recevrez les notifications d'echange sous forme de messages prives Discord depuis le bot POEFixer.
- **[Delier]** — Supprime la connexion Discord.

#### Integration Telegram

- **Indicateur de statut :** Affiche "Lie" (vert) ou "Non lie" (jaune).
- **[Lier Telegram]** — Initie le processus de liaison via le bot Telegram POEFixer. Suivez le lien profond pour demarrer une conversation avec le bot.
- **[Delier]** — Supprime la connexion Telegram.

#### Tester les notifications a distance

- **[Envoyer un test]** — Envoie une notification de test a tous les services lies. A un temps de recharge de 30 secondes entre les tests (affiche un compte a rebours).

### Notifications d'evenements

Configurez quels evenements du jeu declenchent des notifications a distance (Discord/Telegram) :

| Evenement | Description |
|-----------|-------------|
| **Detection de probleme de jeu** | Alerte en cas de plantage ou deconnexion du jeu |
| **Inventaire plein** | Alerte lorsque l'inventaire du joueur atteint sa capacite |
| **Reserve pleine** | Alerte lorsqu'un onglet de la reserve atteint sa capacite |
| **Mise a jour disponible** | Alerte lorsqu'une nouvelle version de POEFixer est publiee |
| **Limite de depenses atteinte** | Alerte lorsqu'une limite de depenses en devise est atteinte |
| **Currency Not Found** | Alerte lorsque le systeme ne trouve pas une devise specifiee |

Chaque evenement a une case a cocher de bascule independante.

![Notifications Tab](images/notifications_tab.png)

---

## 14. Bot suiveur

L'onglet **Bot suiveur** permet a votre personnage de suivre automatiquement un autre joueur ou une entite. C'est particulierement utile pour jouer avec un personnage de soutien (Aurabot) ou pour le double-boxing.

### Fonctionnalites principales

#### 1. Controle general

- **Mode bot :** Selectionnez entre **Bot suiveur** et **Bot nettoyage de carte** dans le menu deroulant en haut.
- **Activer le bot suiveur :** Interrupteur principal pour demarrer/arreter le bot.
- **Indicateur de statut :** Affiche l'etat actuel du bot (par exemple, *Suivi en cours*, *En attente de cible*, *Bloque*) avec un code couleur pour une verification rapide du statut.

#### 2. Parametres de cible

Configurez qui suivre et a quelle distance rester.

- **Nom de la cible :** Entrez manuellement le nom du joueur/personnage a suivre.
- **Choisir un joueur :** Une liste deroulante affichant les joueurs a proximite. Selectionnez-en un pour remplir automatiquement le nom de la cible.
- **Distance d'arret :** La distance a laquelle le bot cessera de se deplacer vers la cible (par defaut : 80 unites).

#### 3. Parametres de deplacement

Affinez la facon dont le bot se deplace et interagit avec le jeu.

- **Touche de deplacement :** Attribuez la touche utilisee pour le deplacement (generalement votre touche "Forcer le deplacement" en jeu). Cliquez sur le bouton et appuyez sur la touche souhaitee pour la lier.
- **Distance de clic en avant :** A quelle distance devant la position actuelle le bot doit essayer de cliquer (1,0-80,0 unites de grille).
- **Intervalle de clic :** Temps (en ms) entre les clics de deplacement (16-500 ms).
- **Intervalle de mise a jour :** Frequence d'execution de la logique du bot (8-200 ms).
- **Intervalle de recalcul du chemin :** Frequence de recalcul de l'itineraire vers la cible par l'algorithme de recherche de chemin (50-2000 ms).
- **Retour du curseur :** Si active, remet le curseur de la souris a sa position d'origine apres un clic de deplacement.
- **Necessiter le focus :** Si active, le bot ne se deplace que lorsque la fenetre du jeu est au premier plan.
- **Desactiver en ville :** Met automatiquement le bot en pause en ville ou dans le repaire.

#### 4. Mouvement de souris humain

Rend le mouvement de la souris naturel au lieu de teleporter le curseur.

- **Activer le mouvement de souris humain :** Basculer le mouvement realiste du curseur.
- **Vitesse :** Multiplicateur de vitesse de mouvement (0,3-3,0).
- **Courbure :** Degre de courbure du chemin de la souris (0,0-3,0).
- **Tremblement :** Simulation naturelle de tremblement de la main (0,0-3,0).
- **Depassement :** A quel point le curseur depasse la cible (0,0-0,5).

#### 5. Roulade d'esquive

- **Touche de roulade d'esquive :** Touche a appuyer pour la roulade d'esquive (par defaut : Espace).
- **Roulade quand bloque :** Effectue automatiquement une roulade d'esquive lorsque le bot est bloque.
- **Temps de recharge de la roulade d'esquive :** Temps minimum entre les roulades d'esquive (500-30000 ms).

#### 6. Parametres anti-blocage

Mecanismes pour gerer les situations ou le bot est bloque.

- **Delai de blocage :** Duree (en ms) d'attente sans mouvement reussi avant de declarer "Bloque" (1000-10000 ms).
- **Tentatives de recuperation maximales :** Nombre de tentatives de deblocage avant d'abandonner (1-10).

#### 7. Integration du lanceur de jeu

Si le jeu n'est pas en cours d'execution, le bot peut automatiquement :
1. Lancer le processus du jeu.
2. Attendre l'ecran de connexion et cliquer sur "Se connecter".
3. Attendre la selection du personnage et cliquer sur "Jouer".
4. Attendre le chargement du jeu, puis demarrer le bot.

Configurez le champ **Chemin du jeu** pour pointer vers l'executable de votre jeu pour cette fonctionnalite.

#### 8. Parametres de debug

Outils visuels pour diagnostiquer la recherche de chemin et la logique.

- **Overlay de debug :** Active le dessin d'informations de debug a l'ecran.
- **Afficher le chemin :** Dessine le chemin calcule vers la cible.
- **Afficher les points de passage :** Met en surbrillance les points specifiques sur lesquels le bot clique.
- **Afficher le rayon d'arret :** Visualise le cercle autour de la cible ou le bot s'arretera.

---

## 15. Bot nettoyage de carte

Le **Bot nettoyage de carte** est un bot de cartographie entierement autonome qui explore les zones, combat les monstres, ouvre les coffres et ramasse les objets. Il est accessible depuis l'onglet **Bot** en selectionnant "Bot nettoyage de carte" dans le menu deroulant du mode bot.

### Fonctionnement

Le bot nettoyage de carte utilise un algorithme d'exploration base sur la couverture :
1. Il divise la carte en une grille de cellules.
2. Il visite systematiquement les cellules non visitees, en priorisant les zones proches.
3. Lorsque des monstres sont detectes, il passe en mode combat.
4. Lorsque des coffres sont trouves, il les ouvre.
5. Lorsque des objets tombent, il les ramasse.
6. Il continue jusqu'a ce que le seuil de couverture soit atteint ou que vous l'arretiez.

### Deplacement et exploration

Tous les parametres de deplacement de la section Bot suiveur s'appliquent (touche de deplacement, distance de clic en avant, souris humaine, etc.). Parametres supplementaires specifiques au nettoyage de carte :

- **Seuil de couverture :** Pourcentage d'exploration cible avant de considerer la carte comme "terminee" (50-100 %, par defaut : 95 %).
- **Rayon d'exploration :** Distance a laquelle le bot cherche des cellules inexplorees (5-30 unites de grille).
- **Taille de cellule de couverture :** Taille de chaque cellule de grille pour le suivi de couverture (2-8 unites de grille).

### Parametres de combat

- **Activer le combat :** Basculer le combat automatique contre les monstres.
- **Rayon de combat :** Distance a laquelle le bot detecte et engage les monstres (100-1000 pixels).
- **Temps de combat maximal :** Duree maximale passee a combattre avant de continuer (1000-30000 ms). Empeche de rester bloque sur des ennemis imbattables.

### Anti-encerclement

Une fonctionnalite de securite pour eviter d'etre entoure par trop de monstres.

- **Activer l'evitement d'encerclement :** Basculer la mecanique de fuite.
- **Nombre minimum de monstres :** Nombre de monstres a proximite declenchant la fuite (1-20).
- **Rayon de detection :** Distance a laquelle verifier les monstres environnants (50-1000 pixels).

### Interaction avec les coffres

- **Ouvrir les coffres :** Activer l'ouverture automatique des coffres.
- **Filtres de type de coffre :** Basculer les types de coffres a ouvrir :
  - Normal, Magique, Rare, Boite forte, Expedition, Breche.
- **Rayon de detection des coffres :** Distance a laquelle chercher les coffres (100-800 pixels).
- **Rayon de clic sur les coffres :** Distance maximale pour cliquer sur un coffre (50-300 pixels).
- **Delai d'ouverture du coffre :** Temps d'attente apres avoir clique sur un coffre (50-2000 ms).
- **Tentatives maximales sur un coffre :** Nombre de tentatives d'ouverture d'un coffre avant d'abandonner (1-10).

### Ramassage d'objets

- **Activer le ramassage d'objets :** Basculer la collecte automatique du butin.
- **Rayon de ramassage :** Distance a laquelle chercher les objets (50-3000 pixels).
- **Tentatives maximales de ramassage :** Nombre de tentatives de ramassage d'un objet (1-20).
- **Temps d'attente d'animation :** Duree d'attente pour l'animation de ramassage (100-3000 ms).

### Etats du bot

Le bot nettoyage de carte alterne automatiquement entre ces etats :

| Etat | Description |
|------|-------------|
| **Exploration** | Deplacement vers des zones de carte non visitees |
| **Combat** | Combat des monstres detectes |
| **Ouverture de coffre** | Interaction avec un coffre a proximite |
| **Ramassage d'objet** | Collecte du butin au sol |
| **Retour a l'itineraire** | Retour au chemin d'exploration apres combat/butin |
| **Bloque** | Mode de recuperation — tentative de deblocage |
| **Termine** | Seuil de couverture atteint |

### Overlay de debug

L'overlay de debug du bot nettoyage de carte affiche des informations supplementaires :
- **Afficher le chemin** — L'itineraire d'exploration prevu.
- **Afficher le panneau** — Panneau de debug avec l'etat actuel, le % de couverture, le nombre d'entites sur liste noire.
- **Filtres de type d'entite** — Filtrer quels types d'entites apparaissent en debug : Monstre, PNJ, Coffre, Joueur, Sanctuaire, Objet, Transition, Delirium, Autre.
- **Details de l'entite** — Selectionnez n'importe quelle entite pour voir son ID, son chemin, son type, son sous-type, ses HP/ES, sa position et ses donnees de composants.

---

## 16. Lanceur (Utilisateur limite)

L'onglet **Lanceur** fournit un environnement securise et isole pour executer le jeu. Il vous permet de creer et gerer des "Utilisateurs limites" — des comptes Windows avec des permissions restreintes — et de lancer le jeu dans ces contextes utilisateur specifiques. C'est particulierement utile pour la securite (bac a sable) et pour executer plusieurs instances du jeu avec des configurations/permissions separees.

### Fonctionnalites principales

#### Gestion des utilisateurs

Le coeur de cet onglet est la gestion des comptes utilisateur Windows restreints.

- **Selection de l'utilisateur :** Un menu deroulant vous permet de choisir quel compte d'utilisateur limite utiliser pour lancer le jeu.
- **Creer un nouvel utilisateur :** Cliquez sur le bouton **"Creer nouveau"** pour ouvrir une boite de dialogue ou vous pouvez definir un nouveau nom d'utilisateur et un mot de passe. Cela cree un vrai compte utilisateur Windows sur votre systeme avec des privileges limites.
- **Supprimer l'utilisateur :** Supprimer l'utilisateur limite actuellement selectionne de votre systeme.
- **Gerer tous les utilisateurs :** Voir une liste de tous les utilisateurs du systeme. **Attention :** Cela vous permet de supprimer *n'importe quel* utilisateur, donc utilisez cette fonction avec precaution.
#### Configuration du jeu

- **Chemin du jeu :** Specifiez le chemin complet vers l'executable de votre jeu (par exemple, `PathofExile.exe` ou `PathofExile_x64.exe`).
- **Parcourir :** Utilisez le bouton **"..."** pour ouvrir un explorateur de fichiers et selectionner le fichier executable.

#### Lancement

- **Lancer le jeu :** Le grand bouton en bas demarre le jeu en utilisant les identifiants de l'utilisateur limite selectionne. L'application gere le processus complexe de connexion de l'utilisateur en arriere-plan et demarre le processus de maniere securisee.

### Fonctionnalite detaillee

1.  **Isolation :** En executant le jeu en tant qu'utilisateur different, le processus du jeu est isole des fichiers de votre utilisateur principal et des autres processus en cours d'execution.
2.  **Sauvegarde de la configuration :** Le lanceur sauvegarde automatiquement le chemin du jeu selectionne et les preferences utilisateur, pour que vous n'ayez pas a les re-entrer a chaque fois.
3.  **Securite :** Les mots de passe et les identifiants sont geres de maniere securisee par le backend de l'application.

---

## 17. Journaux

L'onglet **Journaux** est un visualiseur puissant d'evenements systeme qui vous permet de surveiller l'etat interne de l'application, de diagnostiquer les problemes et de suivre les actions automatisees en temps reel. Il offre des outils de filtrage et de gestion etendus pour garder les informations pertinentes et lisibles.

### Apercu de l'interface

L'interface est divisee en quatre zones principales : la barre de controle, les filtres de categorie, la liste des journaux et la barre de statut.
### 1. Barre de controle (Haut)

Situee en haut de l'onglet, cette barre fournit un acces rapide aux filtres globaux et a la gestion de la fenetre.

- **Recherche :** Un filtre textuel en temps reel. Tapez ici pour filtrer instantanement les journaux par contenu de message ou horodatage.
- **Filtres de niveau :** Boutons bascule pour afficher/masquer les journaux selon leur severite :
  - **Info :** Messages d'information generaux (bleu).
  - **Avertissement :** Problemes potentiels ou alertes importantes (jaune).
  - **Erreur :** Defaillances critiques ou erreurs (rouge).
  - **Debug :** Informations d'etat internes approfondies (gris, disponible uniquement dans les versions Debug).
- **Bascule de filtre de categorie :** Cliquez sur l'icone de filtre pour developper/reduire le panneau de selection de categorie detaillee.
- **Detacher/Attacher la fenetre :** Deplace l'onglet Journaux dans une fenetre flottante separee. C'est utile pour garder les journaux visibles sur un second moniteur tout en utilisant d'autres onglets dans l'application principale.
- **Enregistrer dans un fichier :** Exporte l'historique des journaux actuels dans un fichier texte dans le repertoire `logs/`. Utile pour le partage avec les developpeurs pour le support.

### 2. Filtres de categorie (Repliable)

Lorsqu'elle est developpee, cette section permet un controle precis sur les modules qui generent des journaux.

- **Categories :** Vous pouvez activer ou desactiver les journaux pour des fonctionnalites specifiques comme **Echange**, **Radar**, **AutoPot**, **AutoCraft**, **Raccourcis**, **Bot**, etc.
- **Sous-groupes d'echange :** La categorie **Echange** est divisee en sous-groupes pour un debug precis :
  - *Connexion :* Statut de la connexion au site d'echange.
  - *Achat :* Actions d'achat et operations de presse-papiers.
  - *WebSocket :* Evenements du flux de donnees en direct.
  - *Limite de debit :* Avertissements concernant les limites de debit de l'API.
  - *Icone :* Statut de chargement des icones d'objets.
- **Sous-groupes de bot :** La categorie **Bot** a des sous-groupes :
  - *Parametres :* Modifications de la configuration du bot.
  - *Competence :* Utilisation des competences et temps de recharge.
  - *Monstre :* Detection de monstres et combat.
  - *Objets :* Interaction avec les coffres.
  - *Items :* Evenements de ramassage d'objets.
- **Tout / Aucun :** Boutons rapides pour activer ou desactiver toutes les categories d'un coup.
### 3. Liste des journaux (Centre)

La zone principale affiche l'historique chronologique des evenements.

- **Format :** Chaque entree affiche l'horodatage, l'icone de niveau, l'icone de categorie et le message.
- **Menu contextuel :** Faites un clic droit sur n'importe quelle entree de journal pour acceder aux options de copie :
  - **Copier la ligne :** Copier la ligne de journal selectionnee dans le presse-papiers.
  - **Copier les visibles :** Copier uniquement les journaux actuellement filtres.
  - **Copier tout :** Copier l'integralite de l'historique des journaux.
- **Defilement automatique :** La liste defile automatiquement vers la derniere entree sauf si vous remontez manuellement pour inspecter les journaux plus anciens.

### 4. Barre de statut (Bas)

Affiche les statistiques et les outils de maintenance.

- **Compteurs :** Affiche le nombre "Total" de journaux en memoire et le nombre "Affiche" en fonction des filtres actuels.
- **Tout effacer :** Supprime definitivement toutes les entrees de journal de la memoire.
- **Effacer les filtres :** Supprime uniquement les journaux actuellement visibles (passant les filtres actifs).

---

## 18. Debug [PoE 2]

L'onglet **Debug** fournit des outils d'inspection de bas niveau pour examiner les structures de la memoire du jeu en temps reel. Il est principalement concu pour les developpeurs de plugins et les utilisateurs avances qui ont besoin de comprendre les donnees des entites, les valeurs des composants et la hierarchie des elements UI.

### 1. Performance

Surveillance des performances en temps reel :
- **Timing des images :** Compteur FPS, millisecondes totales par image.
- **Decomposition du thread de travail :** Timing par etape pour UpdateGameData, UpdateEntities, UpdateInventories, etc.
- **Statut du PathFinder :** Etat d'initialisation, dimensions de la grille, nombre de chemins en cache.
- **Performance des plugins :** Temps de rendu UI/parametres par plugin.

### 2. Joueur

Inspection de l'etat actuel du joueur :
- **Statistiques vitales :** HP, ES, MP — valeurs actuelles, maximales et en pourcentage.
- **Liste des buffs :** Tableau defilable de tous les buffs actifs avec nom, charges, temps restant, duree totale, emplacement de flacon, efficacite et ID de l'entite source.
- **Position :** Position sur la grille, position dans le monde, hauteur du terrain.
- **Cache des composants :** Adresses de tous les composants du joueur.

### 3. Liste des entites

Un tableau filtrable affichant toutes les entites actuellement chargees dans le jeu.

- **Colonnes :** ID de l'entite, adresse, chemin des metadonnees, type, sous-type, etat, rarete, zone (InnerCircle/OuterCircle/Far).
- **Filtres de type :** Filtrez rapidement par type d'entite — Monstres, Coffres, PNJ, Joueurs, Objets, Sanctuaires, Transitions de zone, Marqueurs d'expedition, Vestiges d'expedition, etc.
- **Filtre de distance :** Curseur pour afficher uniquement les entites dans une portee specifique (0-5000 unites de grille).
- **Recherche :** Recherche textuelle par chemin de metadonnees.
- **Affichage du nombre :** Affiche le nombre total d'entites et le nombre filtre.

### 4. Surveillance des entites (Inspecteur de composants)

Cliquez sur une entite dans la liste pour la "surveiller". Le thread de travail de l'application lira alors les donnees detaillees des composants pour cette entite a chaque image.

**Composants disponibles :**
- **Life :** Statistiques vitales Sante/BouclierEnergie/Mana (chacune avec Actuel, Total, Regeneration, ReserveFixe, ReservePourcentage).
- **Render :** Position dans le monde (X/Y/Z), position sur la grille, hauteur du terrain, limites du modele (X/Y/Z).
- **Positioned :** Valeur de reaction, indicateur IsFriendly.
- **Targetable :** Indicateurs IsTargetable, IsHighlightable, IsTargettedByPlayer, HiddenFromPlayer, MeetsQuestState.
- **Animated :** Chemin de l'animation actuelle, ID de l'animation.
- **Stats :** CurrentWeaponIndex, IsShapeshifted, dictionnaires de statistiques pour les objets et les buffs (ID stat -> valeur).
- **Actor :** AnimationId, AnimationName, liste des competences actives (avec Nom, UseStage, CastType, Cooldown, CanBeUsed), DeployedCounts.
- **Buffs :** Tous les buffs actifs avec nom, charges, temps restant, duree totale, emplacement de flacon, efficacite, ID de l'entite source.
- **Tous les composants :** Affiche une liste complete de toutes les paires nom->adresse de composants, meme pour les composants sans analyse dediee.

### 5. Explorateur de composants

Sous-onglet dedie a l'inspection des composants des objets de jeu. Le jeu utilise 21 classes de composants, dont 8 ont une analyse complete dans l'interface de debogage.
- **Composants analyses (8) :** Life, Render, Positioned, Targetable, Animated, Stats, Actor, Buffs.
- **Composants supplementaires (13) :** Base, Charges, Chest, DiesAfterTime, MinimapIcon, Mods, NPC, Player, Shrine, Stack, StateMachine, Transitionable, TriggerableBlockage.
- **Distance Filter :** Selecteur de plage 0-5000 unites de grille.

### 6. Debug d'inventaire

Inspectez le systeme d'inventaire du jeu en detail.

- **ServerData :** Affiche l'adresse du composant ServerData.
- **Liste d'inventaire :** Affiche tous les inventaires du joueur (ID, adresse, nom).
- **Surveillance d'inventaire :** Selectionnez un inventaire a inspecter :
  - **Grille des emplacements :** Representation visuelle des emplacements occupes/vides.
  - **Liste d'objets :** Tous les objets avec leur chemin de metadonnees, rarete, position d'emplacement.
  - **Modifications d'objet :** Decomposition complete des modifications (Implicite, Explicite, Enchantement, Hellscape) avec valeurs.

### 7. Explorateur UI

Naviguez dans la hierarchie de l'arborescence des elements UI du jeu.

- **Racine UI du jeu :** Inspectez les elements sous la racine UI en jeu (panneaux, menus, boutons).
- **Racine UI de niveau superieur :** Accedez a la racine UI de niveau superieur pour les ecrans de connexion/chargement.
- **Navigation dans l'arborescence :** Developpez/reduisez les elements UI pour voir les enfants, les adresses et les proprietes.
- **Recherche :** Filtrez les elements par nom/chemin.
- **GameCullValue :** Affiche pour les calculs d'echelle UI.

---

## 19. Plugins

L'onglet **Plugins** gere les plugins DLL C++ natifs qui etendent les fonctionnalites de POEFixer. Les plugins peuvent afficher des overlays, acceder aux donnees du jeu et s'integrer de maniere transparente avec l'interface existante.

### Gestion des plugins

- **Liste des plugins :** Affiche tous les plugins decouverts dans le repertoire `Plugins/`.
- **Activer/Desactiver :** Basculer les plugins individuels. L'etat est sauvegarde entre les sessions.
- **Parametres par plugin :** Chaque plugin active peut afficher sa propre section de parametres directement dans l'onglet Plugins.
- **Verification de la version SDK :** L'hote valide la compatibilite de la version SDK du plugin au chargement. Version SDK actuelle : **4**.

### Plugins disponibles

#### Compteur de kills

Un overlay complet de suivi des kills/coffres/morts avec des statistiques persistantes.

![KillCount](images/killcount_overlay.png)

- **Suivi des kills de monstres :** Compte les monstres tues par rarete (Normal, Magique, Rare, Unique, Inconnu) en utilisant la detection par disparition — surveille les entites dans les zones InnerCircle (~60 unites) et OuterCircle (~120 unites).
- **Suivi des coffres :** Compte les coffres ouverts par type (Magique, Rare, Expedition, Breche, Boite forte) en detectant les transitions d'etat (ferme -> ouvert).
- **Compteur de morts :** Suit les morts du joueur en surveillant les transitions de HP.
- **Compteurs par carte :** Reinitialisation automatique en entrant dans une nouvelle zone. Les anciens compteurs restent visibles jusqu'au premier kill dans la nouvelle zone.
- **Totaux a vie :** Statistiques persistantes stockees dans une base de donnees SQLite3 (`Plugins/KillCount/data/killcount.db`). Suit l'historique de session par zone (nom, hash, niveau, horodatages, tous les compteurs).
- **Overlay :**
  - Deplacable lorsque le menu du programme est actif (l'indication "Deplacer pour repositionner" apparait).
  - Non interactif et sans barre de titre lorsque le menu est masque.
  - Opacite configurable (0-100 %).
  - Barre d'onglets pour basculer entre les vues Carte et Total (les deux peuvent etre activees simultanement).
  - Sections codees par couleur : en-tetes orange (Monstres), bleu clair (Coffres), rouge (Morts).
- **Atlas d'icones :** Affiche les icones de types d'entites a partir de la feuille de sprites partagee `Resources/radar/icons.png` avec des icones de secours pour toutes les categories.
- **Parametres :** Configurez les compteurs a afficher (5 types de monstres + 5 types de coffres + morts), opacite, mode d'overlay, boutons de reinitialisation pour les statistiques de carte/a vie.

![KillCount Settings](images/killcount_settings.png)

#### Ninja Pricer

Un overlay de prix d'objets en temps reel qui recupere les prix depuis **poe2scout** (par defaut) et **poe.ninja**, les affichant sur les objets au sol, dans l'inventaire et dans les onglets de la reserve.
- **Double source de prix :**
  - **poe2scout** — Source de donnees par defaut avec une couverture complete de PoE 2.
  - **poe.ninja** — Source de donnees alternative/complementaire.
  - Vous pouvez selectionner votre source preferee dans les parametres du plugin.
- **Integration de l'API d'echange :** Recupere les prix dans 15 categories de devises : Currency, Fragments, Abyssal Bones, Uncut Gems, Essences, Soul Cores, Idols, Runes, Ritual Omens, Expedition, Delirium, Breach, Lineage Support Gems, Reliquary Keys (poe2scout uniquement), Incursion (poe2scout uniquement). Prend egalement en charge 7 categories d'objets uniques (poe2scout uniquement) : Accessories, Armour, Flasks, Jewels, Maps, Weapons, Sanctum Research.
- **Trois emplacements d'affichage :**
  - **Objets au sol :** Affiche les prix sur les objets au sol dans le monde du jeu. Detecte les quantites empilees (par exemple, "2x Orbe divin" -> prix double). Position configurable : Haut, Bas, Gauche, Droite de l'etiquette de l'objet.
  - **Inventaire :** Affiche les prix sur les objets dans la grille d'inventaire du joueur. Taille de police adaptative pour les petites cellules. Position configurable : coins de chaque cellule.
  - **Onglets de reserve :** Affiche les prix sur les objets dans l'onglet de reserve actuellement ouvert. Detection automatique de l'interface de reserve et de l'index de l'onglet actif.
- **Affichage des prix :**
  - Trois modes de devise : Divin (D), Exalte (E), Chaos (C).
  - Code par couleur : or (>= 1 Divin), blanc (>= 0,1 Divin), gris (< 0,1 Divin).
  - Taille de texte ajustable (0,5x a 2,0x).
- **Rafraichissement automatique :** Thread en arriere-plan qui recupere les prix toutes les 5-60 minutes (configurable). Bouton de rafraichissement manuel disponible. Cache JSON local pour une solution de secours hors ligne.
- **Detection de ligue :** Recupere la liste des ligues actuelles depuis l'API poe2scout.com. Ligues de secours : Fate of the Vaal, HC Fate of the Vaal, Standard, Hardcore.
- **Controles de visibilite :**
  - Masquer lorsque le jeu n'est pas au premier plan.
  - Raccourci de masquage (maintenir pour masquer temporairement l'overlay).
  - Bascules par categorie individuelles (activer/desactiver chaque categorie de prix).
- **Parametres :** Selecteur de ligue, selection de la source de donnees, mode de devise, echelle de texte, position d'affichage par emplacement, intervalle de rafraichissement, bascules de categorie, raccourci de masquage.

![NinjaPricer In-Game](images/ninjapricer_ingame.png)
![NinjaPricer Settings](images/ninjapricer_settings.png)

#### Plugin d'exemple

Une implementation de reference demontrant toutes les fonctionnalites du Plugin SDK :

- **Inspecteur de buffs :** Liste les buffs du joueur avec filtrage et barres de progression.
- **Explorateur d'entites :** Liste de debug des entites avec mecanisme de surveillance, arborescences de composants.
- **Inspecteur d'inventaire :** Visualiseur ServerData, selecteur d'inventaire, grille d'emplacements, modifications d'objets.
- **Visualiseur memoire :** Visualiseur de dump hexadecimal, demo `Read<T>`, scanner de motifs.
- **Explorateur UI :** Navigateur complet de l'arborescence des elements UI avec recherche et mise en surbrillance.

### Creation de plugins

Consultez le [Guide de developpement de plugins](../PluginDevelopmentGuide.md) pour des instructions detaillees sur la creation de vos propres plugins, incluant :
- Configuration du projet et du build
- Implementation de l'interface IPlugin
- Reference de l'API PluginContext (v1-v4)
- Structures de donnees et enumerations
- Recettes et modeles courants
- Modele d'overlay deplacable
- Guide de depannage


---

[← Home](Home)
