# Guide d'utilisation de POE2Fixer

Ce guide concerne POE2Fixer, le programme Windows pour Path of Exile 2. Dans ses propres menus, le programme s'appelle POEFixer. Le programme pour Path of Exile 1 se télécharge à part et a [son propre guide](POE1Fixer-FR).

[Toutes les langues](Home) · [Trade Bridge](Trade-Bridge-FR) · [Cookies de trade](Trade-Cookies-FR) · [TradeNode](TradeNode-FR)

Choisissez ce que vous voulez faire. Vous n'avez pas besoin de lire tout le guide.

<a name="contents"></a>

| Je veux… | Ouvrir |
|---|---|
| Télécharger, me connecter, choisir Gratuit ou Payant | [Pour commencer](#get-the-program) |
| Régler un message à la connexion | [Problèmes de connexion](#sign-in-problems) |
| Me repérer dans le menu | [Le menu](#menu) |
| Trouver et acheter des objets | [Trade](#trade), [première recherche](#first-search), [tous les réglages de trade](#trade-settings) |
| Faire du trade avec le jeu fermé | [Packages](#packages) |
| Faire du trade dans PoE 2 ou PoE 1 avec mon ordinateur éteint | [TradeNode](#tradenode) |
| Échanger de la monnaie automatiquement | [Marché d'échange](#currency-exchange) |
| Voir la carte, les itinéraires et les récompenses | [Radar](#radar), [Guide de campagne](#campaign-guide), [Expedition](#expedition), [Runeshapes](#runeshapes), [Atlas](#atlas) |
| Planifier le Temple vaal | [Temple](#temple) <!-- since 425 --> |
| Voir les barres de vie et les buffs | [Barres de vie](#health-bars), [Icônes de buff](#buff-icons) |
| Utiliser les flacons, les raccourcis et le craft | [AutoPot](#auto-pot), [Raccourcis](#hotkeys), [AutoCraft](#auto-craft) |
| Changer l'apparence du jeu | [Smoother](#smoother), [Masquer les effets](#effect-removal), [Graphismes du jeu](#game-graphics), [Autres effets visuels](#game-others) |
| Ajouter des plugins | [Plugins](#plugins), [liste des plugins](#plugin-list) |
| Changer la langue, la vitesse, les prix ou les alertes | [Paramètres](#settings), [Prix](#prices), [Notifications](#notifications) |
| Régler un problème ou demander de l'aide | [Dépannage](#help), [Journaux et support](#logs) |

Les noms en **gras** sont les boutons, les cases et les pages, tels que le programme les affiche en français.

<a name="quick-start"></a>

## Démarrage rapide

1. [Téléchargez et lancez POE2Fixer](#get-the-program), puis [connectez-vous](#sign-in) avec votre clé ou en mode **Gratuit**.
2. Installez la mise à jour si elle vous est proposée. Tant qu'il y en a une, le numéro de version à droite de la rangée du haut est un bouton de mise à jour.
3. Attendez que les données du jeu soient arrivées. Le premier démarrage les télécharge une fois ; une bande au-dessus des onglets montre la progression ([Données du jeu](#game-data)).
4. Ouvrez **Paramètres → Paramètres** pour choisir la langue du programme et la taille du texte. POEFixer détecte tout seul la langue du jeu ([Langue du programme et du jeu](#languages)).
5. Pour la carte, les barres de vie et les autres fonctions affichées dans le jeu, lancez PoE 2 et entrez avec votre personnage. Réglez le jeu en plein écran fenêtré dans ses propres options graphiques.
6. Appuyez sur **Insert** (Inser) pour afficher ou masquer le menu, sauf si vous avez changé cette touche.
7. Activez la fonction dont vous avez besoin. Commencez avec ses réglages par défaut et ne changez que ce que vous voulez changer.

Pour le trade, choisissez la configuration qui vous convient :

| Configuration | Qu'est-ce qui doit rester ouvert ? | Guide |
|---|---|---|
| Trade par la fenêtre du jeu | POEFixer et le jeu | [Trade](#trade) |
| Packages | POEFixer ; le navigateur aussi si vous utilisez Trade Bridge | [Packages](#packages) |
| TradeNode hébergé (PoE 2 et PoE 1) | Rien : le service continue d'acheter après que vous avez fermé le panneau et éteint votre ordinateur | [TradeNode](TradeNode-FR) |

Avant de démarrer des achats automatiques, ouvrez **Raccourcis** et définissez une touche pour **Arrêter Commerce**. Aucune touche n'est définie par défaut.

<a name="get-the-program"></a>

## Obtenir le programme

1. Téléchargez POE2Fixer [depuis notre site](https://poefixer.trade/download/latest?product=poe2). Si le site ne s'ouvre pas chez vous, prenez-le [sur GitHub](https://github.com/POEFixer/PoeFixer/releases/latest/download/PoeFixer.zip). Pour Path of Exile 1, il y a un programme à part, [POE1Fixer](https://poefixer.trade/download/latest?product=poe1).
2. Mettez le programme dans un dossier à lui, où Windows le laisse écrire des fichiers. Ses réglages, ses journaux et les données téléchargées sont conservés dans ce dossier.
3. Lancez le programme et acceptez quand Windows demande les droits d'administrateur. POEFixer ne démarre pas sans eux.
4. [Connectez-vous](#sign-in).

Si vous avez reçu le programme dans une archive, décompressez-la d'abord. Ne le lancez pas depuis l'intérieur de l'archive : il ne pourrait pas y conserver ses réglages.

POE2Fixer est un programme pour Windows. Il n'existe pas de version pour Linux, macOS ou les téléphones.

<a name="does-not-start"></a>

### Le programme ne démarre pas, se ferme aussitôt ou est supprimé

Suivez ces étapes dans l'ordre. Après chacune, essayez de relancer le programme.

1. Décompressez toute l'archive dans un dossier normal et lancez le programme depuis ce dossier. Un message disant que `Resources\language\en.json` est absent ou endommagé a la même cause : le programme a été lancé depuis l'intérieur de l'archive, ou il manque des fichiers dans son dossier `Resources`.
2. Windows Defender ou un autre antivirus a supprimé le fichier ou le bloque : ajoutez le dossier du programme aux exceptions, puis téléchargez à nouveau le programme depuis [poefixer.trade](https://poefixer.trade/download/latest?product=poe2) ([GitHub](https://github.com/POEFixer/PoeFixer/releases/latest/download/PoeFixer.zip)). Defender peut se réactiver tout seul après un redémarrage ou une mise à jour de Windows.
3. Installez le Microsoft Visual C++ Redistributable (x64) depuis microsoft.com et redémarrez l'ordinateur.
4. Mettez un nouveau téléchargement dans un dossier neuf et vide, et lancez-le là, sans vos anciens réglages.
5. Un message dit qu'une autre copie est en cours d'exécution : voir [ci-dessous](#second-copy).
6. Un message dit que le programme ne peut pas créer un dossier : déplacez tout le dossier du programme vers un endroit normal, par exemple `C:\POEFixer`, ou autorisez le programme dans Sécurité Windows sous « Dispositif d'accès contrôlé aux dossiers ».
7. Un message dit que Windows a refusé une étape nécessaire et affiche un code : redémarrez le PC, ajoutez le dossier du programme aux exceptions de votre antivirus, puis téléchargez à nouveau le programme dans un nouveau dossier. Si cela persiste, envoyez le code au support.
8. Un message parle de Direct3D 11 : mettez à jour le pilote graphique et redémarrez le PC. Si seule la carte graphique échoue, le programme démarre quand même et c'est le processeur qui affiche l'overlay. Si cela arrive à chaque démarrage, réglez **Afficher l'overlay avec** sur **Processeur** dans **Paramètres → Paramètres**.

S'il se ferme toujours, écrivez au support : votre version de Windows, la version du programme, si un antivirus est actif, et le texte exact de l'erreur. Si le dossier `CrashReports` à côté du programme contient un nouveau fichier, dites-le.

<a name="game-not-found"></a>

### Le programme ne trouve pas le jeu

POE2Fixer ne trouve que Path of Exile 2. Steam, Epic et le client autonome fonctionnent tous. Aucune clé n'est nécessaire pour cela.

1. Lancez Path of Exile 2. Si Path of Exile 1 est en cours d'exécution, fermez-le : ce programme ne peut pas l'utiliser, et il n'y a pas de bouton pour changer cela. [POE1Fixer](POE1Fixer-FR) se télécharge à part.
2. Mettez le jeu en "Windowed Fullscreen" (plein écran fenêtré) dans ses propres options graphiques. En plein écran exclusif, rien ne peut s'afficher par-dessus le jeu, et on dirait que le programme n'est pas connecté.
3. Dans **Paramètres → Paramètres**, décochez **Ne pas chercher le jeu**.
4. Deux fenêtres du jeu ou plus sont ouvertes : le programme travaille avec celle qui est au premier plan quand il se connecte, et la garde jusqu'à ce que ce jeu se ferme. Pour choisir vous-même, activez **Sélection manuelle du processus** et choisissez le jeu sous **Processus :**.
5. Redémarrez POEFixer pendant que le jeu est lancé.

<a name="second-copy"></a>

### Deux copies, ou « déjà en cours d'exécution »

Un dossier fait tourner une seule copie du programme. Quand vous le relancez, un message dit qu'une autre copie tourne déjà depuis ce dossier. Si vous venez de fermer le programme, un nouveau démarrage attend jusqu'à 15 secondes que l'ancienne copie se termine.

- Vous ne voyez pas la première copie : cherchez son icône près de l'horloge Windows et cliquez dessus.
- La première copie est figée ou ne s'est pas fermée : mettez fin à POEFixer dans le Gestionnaire des tâches Windows, ou redémarrez Windows. Puis relancez-le.
- Vous voulez deux copies : mettez la seconde dans un dossier à elle et lancez-la de là.

Une clé payante fonctionne dans une seule copie à la fois, y compris sur deux ordinateurs. Si vous vous connectez avec la même clé dans une seconde copie, la première affiche un message et se ferme. Pour avoir deux copies payantes en même temps, il vous faut deux clés. Les copies gratuites n'ont pas cette limite.

<a name="reset-settings"></a>

### Réinitialiser tous les réglages ou une partie, ou supprimer le programme

Il n'y a pas de bouton de réinitialisation dans le programme. Si seule la touche du menu est fausse, voir [La touche du menu](#menu-key).

Tout ce que POEFixer conserve est dans son propre dossier. Les réglages sont dans le sous-dossier `Configs`.

Pour repartir avec les réglages par défaut :

1. Fermez POEFixer.
2. Renommez le dossier `Configs`, par exemple en `Configs_old`. Cela réinitialise vos recherches, raccourcis, modèles de craft, la connexion enregistrée de Packages et tous les autres réglages du programme. Les plugins et vos cibles du radar gardent leurs réglages.
3. Lancez POEFixer. Si vous voulez retrouver vos anciens réglages, fermez-le et redonnez à l'ancien dossier son nom.

Pour ne réinitialiser qu'une partie, faites la même chose avec un seul dossier à l'intérieur de `Configs` :

| Dossier dans `Configs` | Ce qui revient aux valeurs par défaut |
|---|---|
| `radar` | Radar, mécaniques de ligue, planificateur d'expédition, icônes de buff |
| `atlas` | Atlas avec ses recherches et ses groupes de cartes |
| `temple` | Temple : vos plans, vos temples notés à la main et les fermetures comptées <!-- since 425 --> |
| `health_bar` | Barres de vie |
| `auto_pot` | AutoPot |
| `auto_craft` | AutoCraft avec ses modèles et son historique |
| `trade` | Recherches, groupes, Journaux d'échange et les règles du Marché d'échange |
| `prices` | Ligue des prix, source des prix et vos propres prix |
| `general` | Langue, apparence, raccourcis, tout **Échange → Paramètres**, limites de dépenses, cookies, la connexion de Packages, Affichage |

Exportez d'abord vos recherches si vous réinitialisez `trade` ([comment](#trade-groups)).

Si un fichier de réglages est endommagé ou contient une valeur incorrecte, seul ce qui ne peut pas être lu revient à sa valeur par défaut. Le programme garde le fichier tel qu'il était à côté, avec la terminaison `.rejected`.

Pour repartir complètement de zéro, téléchargez à nouveau le programme dans un dossier neuf et vide.

Pour supprimer le programme :

1. Si vous avez utilisé [Smoother](#smoother), fermez le jeu et appuyez d'abord sur **Annuler les changements**. Si vous n'avez plus la sauvegarde, laissez Steam ou le lanceur du jeu réparer les fichiers du jeu.
2. Fermez POEFixer et supprimez son dossier.

<a name="sign-in"></a>

## Connexion

Le programme s'ouvre sur la fenêtre de connexion.

- Avec une clé : collez-la sous **Saisir la clé de licence :** et appuyez sur **Payant** ou sur la touche Entrée.
- Sans clé : appuyez sur **Gratuit**.

La clé est mémorisée dès qu'elle a fonctionné une fois, et le champ est rempli au démarrage suivant. Si vous appuyez sur **Payant** avec un champ vide, une fenêtre **Erreur d'authentification** s'ouvre : fermez-la, puis saisissez la clé ou appuyez sur **Gratuit**.

**Langue**, **Thème** et **Taille de police** peuvent aussi être changés dans cette fenêtre. Le nombre dans le coin inférieur droit est la version du programme ; le support peut vous le demander.

Si un message apparaît à la place du menu, voir [Problèmes de connexion](#sign-in-problems).

<a name="free-and-paid"></a>

## Gratuit, payant et commerce par paquets

**Gratuit**, sans clé :

- AutoPot, raccourcis personnalisés, AutoCraft, Atlas, Barres de vie, Smoother
- Affichage : aperçu MTX, masquage des effets, graphismes, texte et ramassage automatique
- Plugins : tous les plugins du catalogue s'installent gratuitement
- Utilisateur limité, prix, réglages et notifications contextuelles sur le PC
- Temple : le planificateur du Temple vaal et ses prochains coups <!-- since 425 -->

Une clé payante est nécessaire pour :

- Échange : recherche en direct (Live Search), Achat manuel, Rangement automatique et Marché d'échange
- Radar avec tout ce qui est dans son onglet : la superposition de carte, le guide de campagne, les mécaniques de ligue, le planificateur d'expédition, les icônes de buff, les feux follets et la lumière du Wildwood
- Notifications sur Telegram et Discord

Il existe deux sortes de clés :

| Clé | Ce qu'elle ouvre |
|---|---|
| La clé ordinaire | Tout ce qui est dans les deux listes ci-dessus. Le trade fonctionne tant que le jeu est ouvert sur votre PC. |
| La clé avec commerce par paquets | Tout ce qu'ouvre la clé ordinaire, plus [Packages](#packages) : le trade avec le jeu fermé. |

Il ne vous en faut qu'une. La clé avec commerce par paquets inclut la clé ordinaire : n'achetez donc jamais les deux. Chaque prix sur la page d'achat est le prix complet de cette clé : rien n'y est ajouté.

Pour ajouter le commerce par paquets à une clé ordinaire : connectez-vous avec elle, ouvrez **Échange → Paramètres**, choisissez **Paquets (Snipe par paquets)** sous **Méthode de scan** et appuyez sur **Débloquer le commerce par paquets**. La page qui s'ouvre affiche le prix pour les jours qu'il reste à votre clé. Si elle indique qu'une commande de mise à niveau impayée existe, le lien de paiement est dans votre e-mail.

- Où acheter : sur poefixer.trade en cryptomonnaie. Par carte bancaire : sur les places de marché Digiseller, Plati et FunPay, ou auprès d'un revendeur (Reseller) sur notre serveur Discord.
- Une clé fonctionne dans POE2Fixer et dans POE1Fixer. Le commerce par paquets fait partie de POE2Fixer uniquement. [TradeNode](TradeNode-FR) est un abonnement à part ; aucune clé ne l'inclut.
- Une clé n'est pas liée à un ordinateur : vous pouvez vous connecter avec elle sur un autre PC. Elle fonctionne dans une seule copie du programme à la fois.
- La durée d'une clé commence quand vous l'utilisez pour la première fois, pas quand vous l'achetez.
- Pour voir ce que vous avez, survolez la version à droite de la rangée du haut : **Version gratuite**, **Version payante** ou **Version payante + commerce par paquets**. Avec une clé, le temps restant est aussi affiché.

Une page que vous ne pouvez pas utiliser affiche un cadenas et la raison :

| Message | Quoi faire |
|---|---|
| **Clé de licence requise** | Appuyez sur **Acheter une clé**, ou connectez-vous avec la clé que vous avez. |
| **Le commerce par paquets est un abonnement séparé** | Appuyez sur **Débloquer le commerce par paquets**. Une page s'ouvre avec le prix pour les jours qu'il reste à votre clé. |
| **En attente du serveur** | Laissez POEFixer ouvert. La page revient toute seule. |
| **Temporairement indisponible** | La fonction est désactivée pour le moment. Réessayez plus tard ; **Rejoindre Discord** donne les nouvelles. |

La liste des fonctions gratuites peut changer. Si cette liste et un cadenas dans le programme ne concordent pas, c'est le cadenas qui a raison.

<a name="what-it-does-not-do"></a>

### Ce que le programme ne fait pas

Il n'y a aucune fonction, gratuite ou payante, qui joue la campagne, fait monter un personnage de niveau, nettoie des cartes ou farme toute seule. C'est vous qui jouez ; le programme affiche des informations, appuie sur des touches selon vos règles, fait du craft et du trade.

Ce qui s'en approche le plus : le plugin [Follow Bot](#follow-bot) permet à un second personnage de vous suivre, le [guide de campagne](#campaign-guide) montre le chemin à travers les actes, et le [ramassage automatique](#auto-loot) ramasse les objets.

<a name="sign-in-problems"></a>

## Problèmes de connexion

La fenêtre nomme le problème et liste ce qu'il faut essayer. En bas, elle affiche un code d'erreur et l'heure. Certaines fenêtres ont un bouton **Copier le journal** qui les copie : envoyez ce texte au support. S'il n'y a pas ce bouton, envoyez une capture d'écran de la fenêtre. N'envoyez jamais votre clé dans un salon public.

| Message | Quoi faire |
|---|---|
| **L'horloge système est désynchronisée** | Appuyez sur **Ouvrir les paramètres d'heure** et choisissez Synchroniser maintenant. Activez le réglage automatique de l'heure et du fuseau horaire. Si le message revient, vérifiez que le service Windows W32Time fonctionne. |
| **Clé de licence invalide** | Vérifiez que la clé ne contient pas de faute de frappe. Sans clé, appuyez sur **Gratuit**. |
| **Abonnement expiré** | Appuyez sur **Renouveler**, ou connectez-vous avec **Gratuit**. |
| **Clé de licence gelée** | La clé est en pause. Appuyez sur **Contacter le support**. |
| **Clé désactivée par l'administrateur** | Appuyez sur **Contacter le support** et demandez pourquoi. |
| **Clé de licence bannie**, **Appareil banni** | Lisez la raison dans la fenêtre. Appuyez sur **Contacter le support** et joignez le texte de **Copier le journal**. |
| **Impossible de joindre le serveur** | Vérifiez la connexion Internet. Coupez le VPN ou le proxy. Ajoutez POEFixer aux exceptions de votre antivirus et de votre pare-feu. Un réseau d'entreprise peut bloquer la connexion. Attendez quelques minutes et appuyez sur **Réessayer maintenant**. Si cela échoue uniquement avec votre connexion Internet, votre fournisseur la bloque peut-être : voir sous le tableau. |
| **Réponse suspecte du serveur** | Coupez le VPN ou le proxy, et l'option de votre antivirus qui analyse le trafic chiffré (HTTPS). Si cela continue, réinstallez POEFixer depuis le site officiel. |
| **Incompatibilité de protocole** | Mettez POEFixer à jour. Si vous avez la version la plus récente, le serveur est peut-être en maintenance : réessayez plus tard. |
| **Échec de la récupération du HWID** | Lancez POEFixer en tant qu'administrateur. Redémarrez le PC et relancez le programme. Si l'erreur revient, démarrez le service Windows « Infrastructure de gestion Windows » (Windows Management Instrumentation). |
| **Erreur cryptographique interne** | Redémarrez Windows. Vérifiez que le service Windows CNG Key Isolation fonctionne. Si cela continue, réinstallez POEFixer. |
| **Le service est en pause pour le moment** | Attendez un peu, puis réessayez. Notre serveur Discord indique quand il est de retour. |
| **La version gratuite est désactivée pour le moment** | Connectez-vous avec une clé, ou réessayez plus tard. |
| **Erreur d'authentification** | Vérifiez la connexion Internet et réessayez dans quelques minutes. Si cela continue, envoyez le journal au support. |

**Impossible de joindre le serveur** alors qu'Internet fonctionne : certains fournisseurs d'accès bloquent la connexion. Essayez alors dans l'autre sens :

- Activez un VPN, ou utilisez une autre connexion, par exemple celle de votre téléphone.
- Si vous utilisez un programme contre ce type de blocage, désactivez-le, lancez POEFixer et connectez-vous, puis réactivez-le.

**POEFixer s'est fermé tout seul la dernière fois** au démarrage signifie que le programme a perdu sa connexion et n'a pas pu la rétablir, ou que le serveur a refusé de la rétablir, par exemple parce que la clé avait expiré. Si vous êtes connecté maintenant, c'est passé. Si cela arrive souvent, vérifiez la connexion Internet. **Le serveur a fermé POEFixer la dernière fois** donne la raison, par exemple que votre clé a été lancée dans une autre copie, et ce qu'il faut faire.

<a name="menu"></a>

## Le menu

Survolez les icônes de la rangée du haut pour voir leurs noms. La rangée montre des images sans texte. De gauche à droite :

| Onglet | Ce qu'il contient |
|---|---|
| **Échange** | [Recherches](#trade), [réglages de trade](#trade-settings), [limites de dépenses](#spend-limit), [Marché d'échange](#currency-exchange) |
| **Paramètres** | [Paramètres](#settings) et [Notifications](#notifications) |
| **AutoPot** | [Flacons et vitaux](#auto-pot) |
| **Radar** | [La superposition de carte](#radar) |
| **Smoother** | [Correctifs des fichiers du jeu](#smoother) |
| **Affichage** | [Aperçu MTX](#mtx-changer), [effets](#effect-removal), [graphismes](#game-graphics), [texte](#game-text-editor), [autres effets visuels et ramassage automatique](#game-others) |
| **AutoCraft** | [Craft](#auto-craft) |
| **Barres de vie** | [Barres de vie](#health-bars) |
| **Atlas** | [Superposition de l'Atlas](#atlas) |
| **Temple** | [Planificateur du Temple vaal](#temple) <!-- since 425 --> |
| **Raccourcis** | [Raccourcis système et personnalisés](#hotkeys) |
| **Utilisateur limité** | [Lancer le jeu sous un autre utilisateur Windows](#launcher) |
| **Plugins** | [Plugins](#plugins) |
| **Débogage** | Seulement quand le support le demande |
| **Journaux Système** | [Messages du programme](#logs) |

À droite se trouvent la version et **Rejoindre Discord**. Quand une mise à jour est disponible, la version est un bouton jaune. Quand le menu est dans la superposition du jeu, **Réduire** et **Fermer l'application** y sont aussi ; la fenêtre de menu séparée a à la place les boutons habituels de Windows.

Fermer la fenêtre du menu arrête POEFixer. Pour seulement la masquer, appuyez sur Inser ou réduisez-la. L'icône près de l'horloge Windows la fait réapparaître.

Ce guide écrit un chemin dans le menu sous la forme **Radar → Objets** : d'abord l'icône de la rangée du haut, puis la page à l'intérieur.

<a name="trade"></a>
<a name="3-trade"></a>
<a name="2-trade"></a>
<a name="2-trade-cookies"></a>
<a name="1-login-trade-browser"></a>

## Trade

Le trade nécessite une clé payante. L'onglet **Échange** a quatre pages : **Liens** (vos recherches), **Paramètres**, **Limite de dépenses** et **Marché d'échange**.

Choisissez d'abord deux choses dans **Échange → Paramètres** :

- **Méthode de scan** détermine comment les achats sont effectués. Choisissez **Mémoire (Mode Utilisateur)** pour faire du trade avec PoE 2 ouvert, ou **Paquets (Snipe par paquets)** pour le faire avec le jeu fermé. Packages nécessite une clé avec commerce par paquets.
- **Source des données de trade** détermine comment POEFixer surveille le site de trade, voir ci-dessous.

<a name="trade-data-source"></a>

### Extension de navigateur ou Intégré (tls-client) ?

Les trois font le même travail : elles surveillent vos recherches et demandent le voyage jusqu'au vendeur. L'achat lui-même dépend de la **Méthode de scan**, pas de ce choix.

| Source des données de trade | Comment ça marche | Ce qu'il vous faut |
|---|---|---|
| **Extension de navigateur** | Les recherches tournent dans votre propre navigateur, connecté au site de trade | Installer [Trade Bridge](Trade-Bridge-FR). Le navigateur reste ouvert. Aucun cookie à copier. |
| **Intégré (tls-client)** | POEFixer parle lui-même au site de trade. Aucun navigateur n'est nécessaire | Copiez votre [POESESSID](Trade-Cookies-FR). Copiez-en un nouveau quand le site de trade met fin à la session. |
| **Agent TLS distant** | La même chose depuis un serveur Linux à vous | Un serveur, [l'agent](Trade-Bridge-FR#remote-agent) installé dessus et votre POESESSID. POEFixer reste ouvert sur votre PC. |

Si l'une d'elles ne se connecte pas, choisissez-en une autre sous **Source des données de trade** et relancez les recherches. Si des recherches tournent encore ou attendent de se reconnecter, le programme demande d'abord : **Tout déconnecter et appliquer** les arrête et change le réglage. Il demande de même quand vous changez la **Méthode de scan** ou le navigateur. Aucune des trois ne protège un compte d'un bannissement.

L'**Agent TLS distant** n'est pas le service hébergé [TradeNode](TradeNode-FR).

<a name="first-search"></a>

### Démarrer votre première recherche

Rien n'est acheté tant que vous n'appuyez pas sur le bouton de lecture d'une recherche. Enregistrer les réglages ne la démarre pas.

1. Installez [Trade Bridge](Trade-Bridge-FR) ou configurez les [cookies de trade](Trade-Cookies-FR).
2. Ouvrez le [site de trade officiel de PoE 2](https://pathofexile2.com/trade) dans votre navigateur. Connectez-vous au compte avec lequel vous ferez du trade.
3. Sélectionnez la bonne ligue. Réglez les filtres d'objet et un prix que vous êtes prêt à payer, puis lancez la recherche.
4. Copiez l'adresse complète de la recherche depuis le navigateur.
5. Dans POEFixer, ouvrez **Échange → Liens** et cliquez sur **+** au-dessus des recherches. Collez l'adresse, donnez à la recherche un nom clair et appuyez sur **Suivre URL**. Si POEFixer ne peut pas l'ajouter, copiez à nouveau l'adresse entière de la page de recherche. Elle n'a pas besoin de se terminer par `/live`. Les anciennes adresses de recherches Path of Exile 2 sur pathofexile.com sont converties d'elles-mêmes vers le nouveau site ; les recherches pour Path of Exile 1 ne sont pas acceptées.
6. Mettez la monnaie nécessaire aux achats dans l'inventaire de votre personnage. Ne comptez pas sur la monnaie qui se trouve dans le coffre. Ayez aussi assez d'or et de la place libre. POEFixer peut [réapprovisionner la monnaie](#currency-refill) pour vous.
   Si ce personnage n'a jamais rien acheté à Ange, achetez-lui d'abord un objet à la main dans le jeu. Sans cela, tous les achats peuvent échouer.
7. Avec **Mémoire (Mode Utilisateur)**, restez dans votre repaire ou dans une ville. Les recherches sont en pause pendant que vous êtes dans une carte.
8. Démarrez cette recherche avec son bouton de lecture. Vérifiez son état et les **Journaux d'échange**.

Votre personnage doit être au moins au niveau 25 : le site de trade refuse les niveaux inférieurs.

Commencez avec une seule recherche précise. Ajoutez-en d'autres après avoir vérifié la première. Le site de trade autorise environ 20 recherches en direct à la fois pour un compte ; une recherche au-delà de ce nombre ne se connecte pas. Les recherches ouvertes dans votre navigateur comptent aussi. Aucune clé ne relève cette limite.

Le prix le plus élevé que vous voulez payer doit figurer dans la recherche sur le site de trade, dans les [filtres de monnaie](#currency-filters) de la recherche dans POEFixer, ou dans les deux. Une [limite de dépenses](#spend-limit) est autre chose : elle limite la somme de tous les achats.

![Échange → Liens avec un groupe de recherches et ses recherches](https://i.imgur.com/Rpub8NK.png)

<a name="live-search-and-manual-buy"></a>

### Recherche en direct ou Achat manuel

- La recherche en direct (Live Search) guette les objets nouvellement mis en vente qui correspondent à votre recherche.
- **Achat manuel** achète parmi les résultats déjà disponibles. Utilisez le chariot à côté d'une recherche, puis saisissez un nombre d'objets et appuyez sur **Acheter une quantité spécifique**, ou appuyez sur **Acheter TOUT ce qui est listé**. Le nombre indique combien d'annonces l'achat essaie au plus ; une annonce déjà partie compte aussi.

Les deux options peuvent faire des achats automatiquement une fois démarrées. **Acheter TOUT ce qui est listé** peut acheter beaucoup d'objets : vérifiez donc d'abord la recherche et la monnaie disponible.

Arrêtez une recherche avec son bouton d'arrêt. Chaque groupe a ses propres boutons de démarrage et d'arrêt ; voir [Groupes, ordre, export et import](#trade-groups). Arrêtez les recherches en direct avant d'utiliser Achat manuel ; laissez Achat manuel se terminer avant de relancer les recherches en direct.

Si vous lancez un deuxième achat manuel pendant qu'un autre tourne, il attend et démarre tout seul après le premier. Si vous annulez un achat manuel alors que le personnage est chez le vendeur, il rentre chez lui quand **Retour refuge (/hideout)** est activé. La touche **Arrêter Commerce** arrête tout d'un coup, y compris un achat en cours et le retour.

**L'achat manuel et la limite du site de trade.** Le site de trade limite le nombre de requêtes que votre compte peut faire. Avec **Mémoire (Mode Utilisateur)** et **Extension de navigateur**, un achat manuel de 10 objets en fait environ 12 : une pour chercher, une pour lire les annonces et une pour chaque vendeur. Avec **Paquets (Snipe par paquets)**, c'est environ 2. Pour atteindre la limite moins souvent :

- Fixez un prix minimal et un prix maximal raisonnables dans la recherche sur le site de trade. L'achat manuel commence par les annonces les moins chères, et les refus (objet vendu ou très demandé) consomment les requêtes le plus vite, car la demande au vendeur suivant part aussitôt.
- Faites un seul achat de 10 au lieu de plusieurs petits : chaque démarrage refait la recherche.
- Les recherches que vous faites à la main sur le site comptent aussi, tout comme les autres outils de trade sur le même compte.
- **Activer le délai de chuchotement** dans les [options de la recherche](#search-settings) ralentit l'achat, mais seulement après un vendeur visité, pas après un refus.
- Avec **Extension de navigateur**, **Acheter TOUT ce qui est listé** ou un nombre de 0 relance la recherche sans cesse jusqu'à ce que vous annuliez l'achat.

Si la limite est atteinte, n'annulez pas pour recommencer : l'achat manuel attend aussi longtemps que le site le demande et reprend en général tout seul.

Quand quelque chose de grave se passe, POEFixer arrête tous les achats et affiche **Trade arrêté** : voir [les raisons](#trade-stopped).

Ouvrez les réglages d'une recherche pour ajuster ses [filtres de monnaie](#currency-filters) et ses [autres options](#search-settings). Ouvrez ses journaux pour voir les résultats de cette recherche, ou utilisez le bouton presse-papiers au-dessus des recherches pour l'historique combiné.

![Journaux d'échange avec chaque tentative d'achat et son résultat](https://i.imgur.com/pF9GILJ.png)

<a name="search-status"></a>

### Ce que signifie l'état d'une recherche

| État | Signification |
|---|---|
| **Surveillance** | La recherche est connectée et attend de nouvelles annonces. Elle trouve des objets mais ne voyage pas ? Voir [ci-dessous](#trade-teleport-limit). |
| **Liaison...** | Elle se connecte, ou elle attend l'essai suivant après une coupure. Si cela dure, voir [ci-dessous](#search-does-not-connect). |
| Attente, avec un nombre de minutes | Avec **Extension de navigateur** : les connexions de cette heure sont épuisées, le site de trade a demandé une pause à votre compte, ou les dernières connexions ont échoué. La recherche se connecte toute seule. Survolez le statut pour voir laquelle de ces raisons est en cause et quoi faire. En attendant, n'arrêtez pas et ne relancez pas les recherches : cela consomme d'autres connexions. Voir [ci-dessous](#search-does-not-connect). <!-- since 423 --> |
| **En pause** | Elle est connectée mais n'achète pas pour l'instant : par exemple vous êtes dans une carte (avec **Mémoire (Mode Utilisateur)**), le compte n'est pas connecté (avec Packages), vous avez appuyé sur la touche de pause, ou une limite de dépenses est atteinte. |
| **Arrêté** | Elle est arrêtée. Appuyez sur son bouton de lecture pour la démarrer. Si elle ne peut pas démarrer, une fenêtre dit pourquoi et que faire. |
| **Achat manuel** | Elle achète parmi les annonces déjà présentes. |
| Wait: suivi d'un nombre de secondes | Le site de trade a demandé d'attendre. Elle reprend toute seule. |
| **Cloudflare** | Le site de trade veut une vérification du navigateur. Ouvrez le site ou l'onglet épinglé de la recherche et effectuez-la. |
| **Mise à jour requise** | Le groupe a une adresse choisie sous **Se connecter via**, et un fichier du dossier de votre programme est trop ancien pour cela. Mettez POEFixer à jour, ou remettez **Se connecter via** sur **Automatique** et redémarrez la recherche. |
| **Doublon** | La même recherche tourne déjà dans un autre groupe, sur un autre agent. |
| **Agent non prêt** | L'[agent distant](Trade-Bridge-FR#several-agents) de cette recherche est hors ligne, a refusé la clé d'appairage ou est périmé. La recherche démarre d'elle-même quand l'agent revient. |
| **Adresse absente** | L'adresse choisie sous **Se connecter via** a disparu. Voir les [groupes](#trade-groups). |
| **Recherche refusée** par le site | Avec **Extension de navigateur** : le site d'échange a fermé cette recherche trois fois juste après sa connexion, POEFixer l'a donc arrêtée. Chaque essai consomme aussi les connexions de vos autres recherches. Refaites la recherche en anglais sur le site d'échange, vérifiez que sa ligue est toujours en cours, mettez le nouveau lien et démarrez la recherche. |
| **Pas en anglais** | Le lien contient le nom d'un objet dans une autre langue, et POEFixer n'a pas trouvé son nom anglais. Voir [ci-dessous](#search-link-language). |

La ligne compte aussi combien de fois la recherche a voyagé, acheté et échoué ; survolez un nombre pour voir ce qu'il signifie. Les **Journaux d'échange** donnent la raison pour chaque achat.

Si POEFixer affiche **L'extension est active dans deux navigateurs. Désactivez-la dans l'un des deux.** au-dessus des recherches : les deux navigateurs se prennent la connexion l'un à l'autre, et les recherches se coupent sans arrêt. Ouvrez la page des extensions dans l'un des navigateurs et désactivez-y Trade Bridge.

<a name="trade-teleport-limit"></a>

### Les recherches trouvent des objets, mais il n'y a pas de téléportation

Avec **Mémoire (Mode Utilisateur)** et **Intégré (tls-client)**, une recherche peut afficher **Surveillance** et trouver des objets alors que le personnage ne voyage pas. La limite du site de trade pour les requêtes de téléportation est alors presque atteinte, et POEFixer attend (**Activer la limitation de débit**). Le programme n'affiche aucun nombre pour cela. Vous ne le voyez que dans l'onglet **Journaux Système**, dans les lignes avec `the trade site's rate limit is at 90 %`.

- **Ce qui compte :** chaque requête de téléportation vers un vendeur, même refusée, et les téléportations que vous demandez vous-même sur le site de trade. Trouver des objets ne compte pas dans cette limite.
- **Combien :** le site de trade applique la limite par compte. En décembre 2026, il autorisait 15 requêtes en une minute, 75 en 10 minutes et 300 en une heure. Il peut changer ces nombres.
- **Combien de temps POEFixer attend :** en général jusqu'à 10 minutes, et jusqu'à une heure environ quand la limite pour une heure est atteinte. Il reprend tout seul.
- **Ce qui n'aide pas :** arrêter les recherches, ou une nouvelle adresse IP. Un redémarrage ne remet pas non plus la limite à zéro. Si l'attente dépasse une demi-heure, un seul redémarrage peut quand même aider, car POEFixer interroge alors de nouveau le site de trade. Ne redémarrez pas souvent : chaque démarrage reconnecte toutes les recherches, et les connexions ont leur propre limite.

Pour atteindre la limite moins souvent :

1. Désactivez **L'objet est demandé, se téléporter quand même !** dans **Échange → Paramètres → Téléportation**. Un objet que quelqu'un d'autre est déjà en train d'acheter coûte alors une requête au lieu de deux.
2. Regardez dans les **Journaux d'échange** quelles recherches échouent le plus, et rendez-les plus précises ou désactivez-les.
3. Restez à environ 4 essais par minute en moyenne, toutes recherches confondues.

<a name="search-does-not-connect"></a>

### Une recherche reste sur Liaison

1. Ouvrez le site de trade dans votre navigateur et lancez-y une recherche en direct. Si elle n'y fonctionne pas non plus, le site de trade a un problème, et tout le monde l'a. Cela arrive souvent le soir et après les mises à jour du jeu. POEFixer ne peut rien y changer : attendez et réessayez plus tard.
2. Avec **Intégré (tls-client)** ou **Agent TLS distant** : reconnectez-vous au site de trade et [copiez un nouveau POESESSID](Trade-Cookies-FR#copy).
3. Avec **Extension de navigateur** : mettez l'extension à jour après chaque mise à jour de POEFixer ([comment](Trade-Bridge-FR#install)), et laissez ses onglets épinglés ouverts.
4. Arrêtez quelques recherches s'il y en a environ 20 en cours, y compris celles ouvertes dans votre navigateur.
5. Une recherche d'une ligue terminée ne fonctionne pas. Refaites-la pour la ligue dans laquelle vous jouez.
6. N'arrêtez pas et ne relancez pas la recherche sans arrêt. Le programme se connecte tout seul ; après des échecs, il réessaie à des intervalles allant jusqu'à 5 minutes. Tant que le site de trade vous fait attendre, aucune recherche ne se connecte. L'attente peut durer des minutes, parfois jusqu'à une heure. Relancer ne la raccourcit pas. Quand le site de trade redémarre, souvent une fois par jour vers 03:00 UTC, **Intégré (tls-client)** attend environ 20 minutes, puis se connecte tout seul.
7. Si elle ne se connecte toujours pas, [envoyez le journal au support](#logs).

L'onglet que l'extension a ouvert affiche `Failed to load search state. The search is no longer valid.` Le site n'a pas pu ouvrir la recherche pour votre compte. Un nouveau lien aide rarement. Le plus souvent, ce navigateur n'est plus connecté à pathofexile2.com, même si les recherches y marchent encore : une recherche ne demande pas de connexion, mais ouvrir une recherche enregistrée et la recherche en direct, si. Une connexion sur l'ancien site pathofexile.com ne compte pas.

Aux heures de pointe, surtout le soir, le même message rouge peut aussi signifier que le site de trade est surchargé. Appuyez alors sur F5 dans cet onglet, avec des pauses d'environ 20 secondes, jusqu'à ce que la recherche s'ouvre. Si elle ne s'ouvre toujours pas, suivez ces étapes :

1. Dans le même navigateur, ouvrez pathofexile2.com, déconnectez-vous et reconnectez-vous.
2. Testez sur le site : faites une recherche et appuyez sur F5. Si la recherche s'ouvre à nouveau sans le message rouge, lancez-y une recherche en direct avec le bouton du site.
3. Si les deux marchent, fermez l'onglet que POEFixer a ouvert, arrêtez la recherche dans POEFixer et relancez-la.
4. Si le message rouge revient après F5, essayez sans VPN et avec les autres extensions désactivées. Si seule cette recherche échoue, refaites-la : elle est pour une ligue terminée, ou le lien est abîmé.

Avec **Extension de navigateur**, l'onglet de la recherche s'ouvre bien, mais le programme reste sur **Liaison...** : l'extension ne se connecte qu'environ 15 à 18 fois par heure, toutes les recherches ensemble, pour que le site d'échange ne limite pas votre compte. Des démarrages et arrêts fréquents, ou une recherche qui n'arrive pas à se connecter, épuisent ce nombre. Elle attend alors, jusqu'à une heure, et se connecte toute seule. Pour repartir à zéro, fermez une fois le navigateur complètement, avec toutes ses fenêtres, rouvrez-le et lancez les recherches une par une.

Depuis la version 423, le programme montre combien de temps il reste : la recherche affiche alors « Attente » et les minutes restantes au lieu de **Liaison...**. <!-- since 423 -->

<a name="search-link-language"></a>

### Un lien de recherche du site dans une autre langue

À partir de POEFixer 422, vous pouvez utiliser un lien du site d'échange dans n'importe laquelle de ses langues. Le programme met lui-même les noms d'objets du lien en anglais quand vous l'ajoutez, le modifiez ou l'importez, et aussi dans les recherches déjà enregistrées. Il affiche alors par exemple : `Le lien était en russe. POEFixer utilise sa version anglaise.` Le nom, le groupe et les réglages de la recherche restent.

Parfois, il ne le peut pas : il ne connaît pas le nom, ou plusieurs objets portent le même nom dans cette langue. Il le dit alors au-dessus des recherches, et la recherche affiche **Pas en anglais**. Refaites le lien avec les étapes ci-dessous. Les mots que vous avez tapés vous-même dans la recherche ne sont pas traduits non plus : écrivez-les en anglais.

Dans POEFixer 421 et les versions plus anciennes, une recherche faite sur le site d'échange dans une autre langue que l'anglais ne se connecte pas. Le lien le montre : après `pathofexile2.com` se trouve une courte étiquette comme `/ru/`, `/de/` ou `/br/`. La recherche reste sur **Liaison...** et son onglet affiche `Failed to load search state. The search is no longer valid.` Le lien contient le nom de l'objet dans cette langue, mais le programme l'ouvre sur le site anglais, qui ne connaît pas ce nom.

1. Ouvrez `https://pathofexile2.com/trade`, sans étiquette de ce type dans l'adresse.
2. Choisissez le même objet par son nom anglais et réglez les mêmes filtres.
3. Mettez le nouveau lien dans le programme et supprimez l'ancienne recherche.

Supprimez-la dans tous les cas : une recherche qui n'arrive pas à se connecter consomme aussi les essais des autres, environ 15 par heure au plus. Si une autre recherche s'est arrêtée pour cette raison, elle se reconnecte seule dans l'heure.

<a name="trade-results"></a>

### Pourquoi un objet n'a pas été acheté

La plupart des achats manqués sont normaux : un autre acheteur a été plus rapide. Les **Journaux d'échange** donnent le résultat.

- Le personnage ne voyage pas alors qu'un objet a été trouvé : un autre acheteur a cliqué au même instant. Le résultat est **Très demandé**, **Objet vendu** ou **Téléportation échouée**. À la main, ce serait la même chose.
- Le personnage voyage mais n'achète pas de temps en temps : l'objet n'était plus là. Rien à corriger.
- Le personnage voyage et n'achète jamais : voir [ci-dessous](#travels-but-does-not-buy).

| Résultat | Signification |
|---|---|
| **Succès** | L'objet a été acheté. |
| **Achat échoué** | Le personnage est arrivé, mais l'objet n'a pas été acheté. En général, il était déjà parti. |
| **Téléportation échouée** | Le personnage n'est pas arrivé chez le vendeur. Le plus souvent, l'objet était déjà vendu. Ouvrez l'entrée : elle montre la réponse. C'est fréquent avec les objets recherchés et ceux bien en dessous de leur prix habituel. Aucun réglage n'y change rien. Avec Packages, cela peut aussi vouloir dire que la session de jeu a été perdue pendant que le programme attendait le vendeur : l'entrée le dit, et le programme se reconnecte tout seul. |
| **Très demandé** | Un autre acheteur est déjà en train d'acheter cet objet, ou le vendeur ne vous a pas invité. Avec **Mémoire (Mode Utilisateur)**, **L'objet est demandé, se téléporter quand même !** redemande une fois ([Réglages de téléportation](#trade-teleport)). |
| **Perdu face à un autre acheteur** | Vous avez voyagé, mais l'objet a été vendu avant votre achat. |
| **Objet vendu** | L'annonce a été vendue ou retirée avant que vous puissiez voyager. |
| **Hors jeu** | Le site de trade dit que votre compte n'est pas en jeu. Connectez-vous au site de trade avec le compte sur lequel se trouve votre personnage. Les achats s'arrêtent jusqu'à ce que vous appuyiez sur **Reprendre**. |
| **Voyage refusé** | Le site de trade a refusé le voyage vers le vendeur, pas la recherche. Regardez si le groupe de la recherche a le [POESESSID d'un autre compte](Trade-Cookies-FR#group-poesessid), et si votre personnage est dans la ligue de la recherche. Appuyez ensuite sur **Reprendre**. <!-- since 422 --> |
| « Requête invalide » (version 421 et antérieures) | Le site de trade a refusé le voyage vers le vendeur avec HTTP 400 "Invalid query". Le programme parle de la recherche, mais quand elle est connectée et trouve des objets, son lien et sa ligue sont en général corrects. Avec **Mémoire (Mode Utilisateur)**, regardez si le groupe de la recherche a le [POESESSID d'un autre compte](Trade-Cookies-FR#group-poesessid). Appuyez ensuite sur **Reprendre**. |
| **Trop de requêtes** | Le site de trade a demandé d'attendre. La recherche reprend toute seule. Plus vous envoyez de requêtes, plus le site vous fait attendre : de quelques secondes à une demi-heure. Faites tourner moins de recherches. |
| **Non autorisé** | Le site de trade n'a pas accepté votre connexion. [Copiez un nouveau POESESSID](Trade-Cookies-FR#copy), ou reconnectez-vous dans le navigateur. |
| **Bloqué** | Le site de trade a refusé la requête, souvent parce qu'il veut une vérification du navigateur. |
| **Maintenance**, **Site occupé** | Le site de trade est hors service ou surchargé. Réessayez plus tard. |
| **Refuge non appris** | Packages uniquement : ce type de repaire n'est pas encore pris en charge, l'objet a donc été ignoré. |
| **Skipped: Spend Limit** (ignoré : limite de dépenses) | Votre [limite de dépenses](#spend-limit) aurait été dépassée. |
| **Inconnu** | L'achat a été envoyé, mais son résultat n'est pas certain. Regardez dans votre inventaire avant de racheter le même objet. |

<a name="travels-but-does-not-buy"></a>

### Il voyage à chaque fois mais n'achète jamais

1. Mettez la monnaie dans votre **inventaire**, pas dans le coffre. C'est la raison la plus fréquente. Laissez POEFixer [la réapprovisionner](#currency-refill).
2. Vérifiez l'or et la place libre dans l'inventaire. Le trade coûte aussi de l'or.
3. Si ce personnage n'a jamais rien acheté à Ange, achetez-lui un objet à la main une fois.
4. Avec **Mémoire (Mode Utilisateur)**, regardez **Échange → Paramètres** : **Activer l'auto-clic** et **Maintenir CTRL au clic** doivent être activés. Réglez le jeu en plein écran fenêtré et ne touchez pas à la souris pendant qu'il achète.
5. Deux fenêtres du jeu sont ouvertes : POEFixer travaille avec celle qui était au premier plan quand il s'est connecté. Fermez l'autre, ou choisissez la bonne avec **Sélection manuelle du processus** dans **Paramètres → Paramètres**.
6. Faites un test avec un objet courant et bon marché que personne ne se presse d'acheter. S'il est acheté, tout fonctionne et vous ne perdez que face à des acheteurs plus rapides.

Si l'objet bon marché n'est pas acheté non plus, [envoyez le journal](#logs) de cet achat au support.

<a name="win-more-items"></a>

### Comment remporter plus d'objets

Beaucoup d'acheteurs et de bots veulent le même objet bon marché à la même seconde. Personne ne peut promettre une part d'objets remportés, et aucun réglage ne les remporte tous. Voici ce qui aide :

- Gardez la monnaie dans l'inventaire avec des [cases protégées et le réapprovisionnement](#currency-refill), pour qu'aucun achat n'échoue par manque de monnaie.
- Cherchez des objets que moins de gens surveillent. Un objet très populaire bien en dessous de son prix est le plus difficile à obtenir, et souvent ce n'est qu'un appât.
- Faites des recherches précises. Une recherche qui trouve tout occupe le personnage avec de mauvais objets pendant qu'un bon lui échappe.
- Avec **Mémoire (Mode Utilisateur)**, activez **L'objet est demandé, se téléporter quand même !** ([ce que cela fait](#trade-teleport)).
- Avec **Mémoire (Mode Utilisateur)**, votre PC doit charger le repaire du vendeur et déplacer la souris. [Packages](#packages) n'a besoin ni de l'un ni de l'autre, mais il faut une clé avec commerce par paquets.
- Avec Packages, choisissez la [passerelle](#packages-sign-in) la plus proche de vous.
- Un [Agent TLS distant](Trade-Bridge-FR#remote-agent) sur un serveur à vous peut apporter les nouvelles annonces plus tôt si votre propre connexion au site de trade est lente. L'achat dans le repaire du vendeur n'en devient pas plus rapide.
- Ne lancez pas beaucoup de recherches à la fois : le site de trade vous ferait alors attendre.

<a name="trade-stopped"></a>

### Trade arrêté : les raisons

POEFixer a arrêté tous les achats par sécurité. La ligne dans **Échange → Liens** nomme la raison. Corrigez-la, puis appuyez sur **Reprendre**. Si la même raison revient, elle n'est pas encore corrigée.

| La ligne dit | Quoi faire |
|---|---|
| Le coffre est plein, ou aucun onglet du coffre ne veut recevoir les objets | Faites de la place, ou ajoutez un autre onglet sous Onglets de coffre cibles. Vérifiez les noms des onglets. |
| La monnaie de réapprovisionnement est épuisée | Mettez cette monnaie dans l'onglet source. |
| Les réglages de rangement automatique ne peuvent pas être appliqués | Indiquez au moins un onglet sous Onglets de coffre cibles, écrit exactement comme dans le jeu. Avec **Mémoire (Mode Utilisateur)**, les onglets doivent aussi se trouver dans la partie visible de la liste : placez-les plus haut dans le coffre. |
| Le sac n'a plus de place et le rangement automatique est désactivé | Libérez de la place dans l'inventaire, ou activez **Rangement automatique**. |
| La session du site de trade est sur un autre compte, ou le jeu n'est pas lancé | Connectez-vous au site de trade avec le compte qui joue, et entrez dans le jeu. |
| Le site de trade a refusé le voyage vers le vendeur | Avec **Mémoire (Mode Utilisateur)**, effacez le POESESSID du groupe de la recherche s'il est celui d'[un autre compte](Trade-Cookies-FR#group-poesessid). Vérifiez que votre personnage est dans la ligue de la recherche. Si la recherche reste sur **En pause** après **Reprendre**, arrêtez-la et relancez-la. <!-- since 422 --> |
| Le site de trade a rejeté la recherche (version 421 et antérieures) | Il s'agit du voyage vers le vendeur. Si la recherche est connectée et trouve des objets, son lien et sa ligue sont en général corrects. Avec **Mémoire (Mode Utilisateur)**, effacez le POESESSID du groupe de la recherche s'il est celui d'[un autre compte](Trade-Cookies-FR#group-poesessid). Si la recherche reste sur **En pause** après **Reprendre**, arrêtez-la et relancez-la. |
| Or sous le minimum | Procurez-vous de l'or, puis reconnectez-vous à Packages. |
| Un objet est resté tenu sur le curseur, ou un objet en conflit est coincé dans l'emplacement de monnaie | Rangez l'objet dans le jeu. |
| La reconnexion automatique a échoué à répétition | Lancez le jeu et entrez avec votre personnage. |
| Déconnexion d'urgence d'AutoPot | Entrez dans le jeu quand c'est sans danger. |
| Le processus du jeu a changé | Vous avez choisi une autre fenêtre du jeu. Appuyez sur **Reprendre**. |

Pour tout autre texte, [envoyez le journal](#logs) au support.

<a name="currency-filters"></a>

### Filtres de monnaie

Le bouton en forme d'engrenage d'une recherche ouvre **Config Recherche**. Ses **Filtres de Profit** contiennent une ligne par monnaie :

1. Cliquez sur **Ajouter une devise**, puis choisissez la monnaie dans la liste de la ligne. La liste montre toutes les monnaies dans lesquelles le jeu chiffre les objets, avec leur icône. Une monnaie déjà utilisée par une autre ligne n'est pas proposée.
2. Réglez **Min** et **Max** : le prix le plus bas et le plus haut que vous paierez dans cette monnaie. 0 signifie aucune limite.
3. Cochez **Appliquer** pour utiliser la ligne. Le bouton × supprime la ligne.

Tant qu'au moins une ligne est cochée, la recherche n'achète que les objets dont le prix est dans une monnaie cochée et dans la fourchette de cette ligne. Sans ligne cochée, elle achète à n'importe quel prix. Une recherche peut avoir jusqu'à 8 lignes de monnaie.

Le filtre ne ralentit pas le trajet vers le vendeur : le prix arrive avec l'offre, que le programme lit de toute façon. Mais une offre refusée par le filtre doit quand même être lue d'abord : fixez donc aussi votre limite de prix dans la recherche sur le site d'échange.

![Fenêtre Config Recherche avec les Filtres de Profit](https://i.imgur.com/FVWuORs.png)

<a name="search-settings"></a>

### Options d'une recherche

Le bouton en forme d'engrenage d'une recherche ouvre **Config Recherche**. En plus des filtres de monnaie, elle contient :

- **Auto-Reconnexion** : la recherche se reconnecte toute seule quand sa connexion au site de trade tombe, quelle que soit la durée de la panne. Avec **Intégré (tls-client)** et ce réglage désactivé, la recherche s'arrête quand sa connexion tombe.
- **Activer les notifications** : une notification contextuelle pour cette recherche. Avec **Mémoire (Mode Utilisateur)**, elle apparaît quand la recherche trouve un objet vers lequel voyager ; avec **Paquets (Snipe par paquets)**, seulement après la confirmation d'un achat. Les notifications nécessitent aussi **Activer les notifications de bureau** dans [Notifications](#notifications).
- **Activer le délai de chuchotement** et **Délai (ms) :** (1-10000, désactivé par défaut) : combien de temps attendre après les objets d'un vendeur avant de traiter les suivants. L'achat manuel l'utilise aussi. Il n'y a pas d'attente après un voyage refusé ; avec **Paquets (Snipe par paquets)**, il n'y en a une qu'après un objet acheté.

Appuyez sur **Enregistrer & Fermer**. L'engrenage à côté de **Paramètres du groupe** est autre chose : il appartient au [groupe](#trade-groups). Un autre lien pour une recherche en marche prend effet tout de suite : la recherche se reconnecte avec lui.

<a name="trade-groups"></a>

### Groupes, ordre, export et import

- Créez un groupe avec le bouton dossier-avec-plus au-dessus des recherches. Un nouveau groupe est ajouté à la fin et garde sa place ; un groupe sans recherches reste jusqu'à ce que vous le supprimiez.
- Faites glisser une recherche par la poignée en pointillés devant son nom : déposez-la sur une autre recherche pour la placer là, ou sur l'en-tête d'un groupe pour la déplacer dans ce groupe, même si le groupe est replié ou vide. Pour sortir une recherche de son groupe, déposez-la sur l'en-tête **Non groupé** à la fin ; si aucune recherche n'est sans groupe, une bande prévue pour cela apparaît à cet endroit pendant que vous faites glisser. Faites glisser un groupe par la poignée devant son en-tête pour changer l'ordre des groupes. L'ordre est enregistré.
- Le bouton à curseurs d'un groupe (**Paramètres du groupe**) permet de le renommer, de le copier dans le presse-papiers avec **Exporter le groupe**, ou de le supprimer avec **Supprimer le groupe et ses recherches** : appuyez deux fois sur ce bouton ; après le premier appui, il indique combien de recherches seront supprimées. Les recherches en cours du groupe sont d'abord arrêtées. Un nom déjà porté par un autre groupe est refusé. Dans les configurations **Intégré (tls-client)** et **Agent TLS distant**, **Paramètres du groupe** contient aussi le **POESESSID** propre au groupe ; voir [POESESSID de groupe](Trade-Cookies-FR#group-poesessid). Avec **Mémoire (Mode Utilisateur)**, ce doit être le POESESSID du compte qui achète. Avec plusieurs Agents TLS distants, **Paramètres du groupe** choisit aussi l'**Agent** du groupe ; voir [Plusieurs agents](Trade-Bridge-FR#several-agents). Dans la configuration **Intégré (tls-client)**, **Se connecter via** dans **Paramètres du groupe** choisit une adresse de ce PC pour les recherches en direct et la récupération des annonces du groupe (utile avec plusieurs connexions réseau ou une deuxième IP) ; les achats utilisent toujours la connexion habituelle. Si cette adresse disparaît, les recherches du groupe s'arrêtent et affichent **Adresse absente** au lieu d'utiliser une autre adresse.
- Le bouton d'export au-dessus des recherches (**Exporter tous les groupes et recherches**) copie tous les groupes et toutes les recherches dans le presse-papiers. Le bouton d'import (**Importer des recherches**) ouvre un cadre : collez-y ce texte (Ctrl+V ou **Coller depuis le presse-papiers**), vérifiez l'aperçu des groupes, des recherches à ajouter et des entrées ignorées, puis appuyez sur **Importer**.
- L'import s'ajoute à ce que vous avez : un groupe de même nom reçoit les nouvelles recherches, les nouveaux groupes vont à la fin, et les recherches que vous avez déjà ou les adresses qui ne sont pas des recherches de trade PoE 2 sont ignorées. Les recherches importées ne sont pas démarrées. Le POESESSID, l'état de fonctionnement et les statistiques ne font jamais partie du texte. Le panneau TradeNode importe le même texte, mais seulement ses adresses pathofexile2.com (les anciennes adresses www.pathofexile.com sont aussi acceptées). Le cadre d'import prend du texte collé : pour reprendre un fichier enregistré par le panneau TradeNode, ouvrez-le dans un éditeur de texte et copiez son contenu.
- Faites un clic droit sur le nom d'une recherche et choisissez un groupe sous **Déplacer vers le groupe** pour la déplacer sans la faire glisser.

<a name="auto-stash"></a>

### Ranger les achats automatiquement

Vous n'avez pas besoin de cela pour acheter. Quand c'est désactivé, le personnage achète et rentre chez lui jusqu'à ce que l'inventaire soit plein.

1. Ouvrez **Échange → Paramètres** et activez **Rangement automatique**. Il est désactivé par défaut. Arrêtez d'abord vos recherches : il ne peut pas être modifié pendant qu'elles tournent.
2. Sous **Déposer dans**, choisissez votre propre coffre ou le coffre de guilde.
3. Sous Onglets de coffre cibles, ajoutez les noms des onglets dans l'ordre où vous voulez qu'ils soient utilisés. Indiquez toujours au moins un onglet : avec une liste vide, Packages arrête le trade sauf si **Utiliser n'importe quel onglet 12x12/24x24 libre** est choisi, et pour le coffre de guilde il faut toujours un nom.
4. **Stocker quand inventaire >** règle à quel point l'inventaire peut se remplir avant que le personnage aille au coffre (70 % par défaut). Les cases protégées ne sont pas comptées.
5. Sous Emplacements d'inventaire protégés, cliquez sur les cases qui doivent être conservées. Les objets des cases protégées ne sont jamais déposés.
6. Pour que la monnaie soit aussi réapprovisionnée, voir [Réapprovisionner la monnaie](#currency-refill).
7. Sous **Lorsque les onglets cibles sont pleins :**, choisissez **Arrêter le trading et notifier** ou **Utiliser n'importe quel onglet 12x12/24x24 libre**.

Pour le désactiver, décochez **Rangement automatique**.

Le dépôt et le réapprovisionnement peuvent utiliser des coffres différents, et chaque coffre a sa propre liste d'onglets. Certaines cases à droite de l'inventaire restent toujours libres pour les nouveaux achats et ne peuvent pas être protégées. Jusqu'à la version 427 incluse, ce sont les quatre colonnes de droite : vous pouvez donc protéger jusqu'à 40 cases. Avec beaucoup de cases protégées, un grand objet peut ne pas trouver de place, et POEFixer le dit.

![Échange → Paramètres avec le rangement automatique, les cases d'inventaire protégées et le réapprovisionnement de la monnaie](https://i.imgur.com/GdIktzq.png)

Cela fonctionne avec les deux méthodes de scan. Ce qui doit être vrai pour le trade par la fenêtre du jeu :

- Le coffre est posé dans votre repaire et peut être atteint. Pour le coffre de guilde, placez-le aussi là.
- La liste des onglets du coffre est visible, et vos onglets cibles ne sont pas à l'intérieur de dossiers. Ils doivent se trouver dans sa partie visible. Si aucun des onglets indiqués n'y est trouvé, rien n'est déplacé et le trade s'arrête avec un avis, sauf si **Utiliser n'importe quel onglet 12x12/24x24 libre** est choisi.
- **Touche de déplacement :** (T par défaut) est la touche que vous utilisez dans le jeu pour vous déplacer, et le type de contrôle du jeu est « Click to Move » (cliquer pour se déplacer). Dans le jeu, réglez « Mode de contrôle » sur « Cliquer pour se déplacer » (Click to Move) : [comment faire](#click-to-move). Ce doit être une touche du clavier : si vous vous déplacez dans le jeu avec un bouton de la souris, attribuez-y dans le jeu une deuxième touche.

Un onglet compte comme plein au **Seuil de coffre plein** (90 % par défaut). Avec Packages, il est sur la même page. Avec **Mémoire (Mode Utilisateur)**, il se trouve derrière **Paramètres avancés...**, avec les délais pour les connexions lentes, par exemple **Délai d'ouverture coffre (ms)**. Laissez-les tels quels sauf si les dépôts échouent.

Si un dépôt s'arrête, vérifiez les noms des onglets, la place libre et l'accès à ce coffre.

<a name="click-to-move"></a>

### Régler le jeu sur « Cliquer pour se déplacer » (Click to Move)

Partout où POEFixer déplace votre personnage, le jeu lui-même doit être réglé sur « Cliquer pour se déplacer » (Click to Move). Cela vaut pour le trajet vers le coffre ([Auto-Stash](#auto-stash) et [recharge de devises](#currency-refill) avec **Mémoire (Mode Utilisateur)**), vers le PNJ du [marché d'échange](#currency-exchange), et pour [Follow Bot](#follow-bot). Avec « Touches ZQSD » (WASD), le personnage reste sur place, et le coffre ou le marché ne s'ouvre pas.

1. Dans le jeu, ouvrez « Options » → « Contrôles ».
2. Réglez « Mode de contrôle » sur « Cliquer pour se déplacer ».
3. Fermez les options et relancez la fonction.

Le commerce avec **Paquets (Snipe par paquets)** n'en a pas besoin : rien n'y est cliqué dans la fenêtre du jeu.

<a name="currency-refill"></a>

### Réapprovisionner la monnaie depuis le coffre

POEFixer peut garder de la monnaie dans l'inventaire et prendre de nouvelles piles dans le coffre. Il ne prend jamais de monnaie pour une case que vous n'avez pas configurée.

1. Dans **Échange → Paramètres**, activez **Rangement automatique**.
2. Sous Emplacements d'inventaire protégés, cliquez sur une case. Elle devient verte : elle est protégée.
3. Faites un clic droit sur cette case et choisissez la monnaie. Pour une monnaie absente de la liste, utilisez **Autre monnaie** et saisissez son nom anglais exact.
4. Avec **Paquets (Snipe par paquets)**, indiquez dans la fenêtre **Quantité de monnaie** en dessous de quel nombre la pile est complétée. 0 ne remplit la case que lorsqu'elle est vide.
5. Sous **Réapprovisionner la devise depuis**, choisissez **Coffre personnel** ou **Coffre de guilde**.
6. Sous Onglets sources de devises, saisissez le nom de l'onglet qui contient la monnaie et appuyez sur **Ajouter**. L'onglet Currency (monnaie) fonctionne aussi. Sans onglet source, rien n'est réapprovisionné.

Quand le réapprovisionnement a lieu :

- Avec **Mémoire (Mode Utilisateur)** : quand toutes les cases d'une monnaie sont vides. Une seule case contenant encore un seul orbe suffit pour qu'il attende.
- Avec Packages : quand une case est vide ou contient moins que la quantité que vous avez réglée.

S'il ne réapprovisionne pas, vérifiez :

- Le nom de l'onglet est écrit exactement comme dans le jeu, et il figure dans la liste du bon coffre. Votre coffre et le coffre de guilde ont des listes séparées.
- L'onglet source contient vraiment cette monnaie. Sinon, vous obtenez **Devise introuvable dans le coffre**, ou le trade s'arrête parce que la monnaie est épuisée.
- Avec **Mémoire (Mode Utilisateur)**, la liste de tous les onglets est ouverte sur le côté du coffre et l'onglet source n'est pas à l'intérieur d'un dossier.
- Si le coffre de guilde est la source, votre rang de guilde permet de prendre des objets dans cet onglet. Avec Packages, un onglet qui ne donne rien est laissé de côté pendant quelques visites : corrigez le rang ou indiquez un autre onglet.

<a name="spend-limit"></a>
<a name="4-spend-limit"></a>

### Limiter les dépenses

1. Ouvrez **Échange → Limite de dépenses** et appuyez sur **Ajouter une limite**.
2. Choisissez la **Devise** et le **Montant de la limite**. Le montant doit être supérieur à 0.
3. Sous **Appliquer aux liens**, cochez les recherches. Si aucune n'est cochée, la limite s'applique à toutes.
4. Appuyez sur **Enregistrer**.

**Progression** montre combien a été dépensé. Quand un achat dépasserait la limite, la recherche est mise en pause, et un compteur plein affiche **ATTEINT**. Pour continuer, réinitialisez ou augmentez la limite, puis arrêtez la recherche et redémarrez-la. Les boutons d'une ligne modifient, réinitialisent ou suppriment cette limite ; **Tout réinitialiser** remet tous les compteurs à zéro. Les compteurs repartent aussi de zéro après un redémarrage de POEFixer. Si vous changez la monnaie d'une limite, son compteur repart de zéro. **Limites par lien** montre pour chaque recherche la limite qui l'arrête en premier, et les autres entre parenthèses.

Bon à savoir :

- Une limite ne compte qu'une seule monnaie. Avec une limite pour les Orbes exaltés, un objet vendu contre des Orbes divins est quand même acheté. Ajoutez une limite pour chaque monnaie que vous portez.
- Ce n'est pas un prix maximal pour un objet. Pour cela, utilisez les [filtres de monnaie](#currency-filters) de la recherche.
- Avec **Mémoire (Mode Utilisateur)** et en Achat manuel, l'objet qui dépasserait la limite n'est pas acheté. Avec Packages, un dernier objet peut dépasser la limite avant que la recherche ne se mette en pause : prévoyez de la marge.

[Retour au sommaire](#contents)

<a name="currency-exchange"></a>

### Échanger au Marché d'échange

Ouvrez **Échange → Marché d'échange**. POEFixer place tout seul des ordres d'achat et de vente au marché d'échange de monnaies du jeu (Currency Exchange), entre les achats ou à part, récupère ce qui est terminé et le range dans le coffre.

Le Marché d'échange fonctionne avec Mémoire et avec Packages. En Mémoire, il clique dans la vraie fenêtre du marché : il attend donc que le personnage soit dans un repaire, que le jeu soit la fenêtre active et que vous n'ayez pas touché la souris ni le clavier depuis 10 secondes, et il cède la place à tout achat ; la page dit ce qu'il attend. Avec une clé sans commerce par paquets, la page est verrouillée tant que Packages est sélectionné. Le personnage doit être dans un repaire avec un PNJ du marché d'échange. Dans le jeu, réglez « Mode de contrôle » sur « Cliquer pour se déplacer » (Click to Move) : [comment faire](#click-to-move). En mode Mémoire, le jeu doit aussi utiliser la souris et le clavier, pas l'interface manette.

1. Ouvrez **Règles** et appuyez sur **Ajouter une règle**. Choisissez **Vente**, **Achat** ou **Revente**, l'objet, ce contre quoi vous l'échangez et la quantité.
2. Fixez le prix : un **Prix exact**, ou un **Pourcentage du marché**. Une règle de Revente achète d'abord, puis vend ce qu'elle a reçu, avec la marge que vous fixez. L'écart est le minimum demandé : si le marché a monté, il demande plus.
3. Facultatif : **Par jour** limite ce que la règle échange en une journée ; le dernier ordre du jour ne prend que ce qui reste. Sous **Quand**, ajoutez des plages horaires avec leurs jours et heures. Une plage peut avoir son propre prix et, avec un prix tiré du marché, aussi ses propres prix minimum et maximum. Une règle qui ferme son ordre à la fin d'une plage ne place plus rien pendant ses 15 dernières minutes (moins si la plage dure moins d'une heure).
4. La ligne sous l'éditeur montre l'ordre que la règle va placer, ou ce qui ne va pas. Appuyez sur **Enregistrer**.
5. Avec **Démarrer avec le commerce** activé, le marché tourne chaque fois que le trade tourne, tant qu'une règle est active. Appuyez sur **Démarrer sans commerce** pour le faire tourner seul.

Il peut y avoir 30 règles, avec jusqu'à 4 plages horaires chacune.

La page **Options** :

- **Vérifier le marché** lit les prix du marché pour les règles en **Pourcentage du marché**, toutes les 5 minutes par défaut (**Intervalle, minutes**).
- **Réserve d'or** (100 000 par défaut) et **Limite quotidienne en or** retiennent de l'or. **Emplacements gardés libres** vous laisse des emplacements d'ordre.
- **Dépenser la monnaie des cases protégées** : désactivé, une règle dont la monnaie se trouve dans une case protégée attend pendant que le trade tourne.
- **Replacer quand le marché bouge** ferme un ordre et le replace au nouveau prix ; chaque fermeture fait perdre les frais en or de l'ordre. **Mouvement du marché, %** et **Replacements par jour** le limitent.
- **Récupérer automatiquement les ordres terminés** amène les ordres terminés dans l'inventaire. **Inclure les ordres placés à la main** récupère aussi vos propres ordres. Un Flip a besoin de la récupération automatique : il ne vend que ce qui a été récupéré.
- **Déposer juste après la récupération** termine chaque récupération par un passage au coffre ; les achats attendent pendant ce temps. En dessous se trouve la liste des onglets du coffre.

Les ordres ne font jamais descendre l'or sous votre réserve, ni sous le minimum de trade plus 50 000. Un onglet de coffre plein déclenche une notification et l'onglet suivant prend le relais. Avec peu de place libre, le marché récupère en plusieurs voyages et ne touche pas aux cases protégées.

**Ordres** montre chaque ordre avec son remplissage et un bouton Close ou Collect ; **Tout récupérer** récupère tous les ordres terminés. Fermer un ordre fait perdre ses frais en or. **Planning** montre la semaine d'un coup d'œil, et **Historique** montre ce qui s'est passé avec les totaux du jour et de la semaine. Pour choisir quels événements du marché vous avertissent, ouvrez **Paramètres → Notifications**.

Pendant que le marché attend, la page dit pourquoi et souvent quand aura lieu l'essai suivant. Une courte perte de connexion, un marché lent ou un clic manqué ne vous demandent rien : cela reprend tout seul. Dans ces cas-ci, vous pouvez agir :

| La page ou la règle dit | Que faire |
|---|---|
| **Vous avez fermé son ordre** | Vous avez fermé l'ordre ici ou dans le jeu. Il n'est pas placé à nouveau, car cela coûterait les frais en or une seconde fois. Modifiez la règle, ou désactivez-la puis réactivez-la, et elle reprend. |
| **Fin de son ordre inconnue** | L'ordre a été fermé ou récupéré en dehors du programme. Vendez vous-même ce qu'il a acheté, puis désactivez et réactivez la règle : elle recommence par un achat. |
| **Achetez plus par ordre** | La quantité est si petite que la vente devrait demander bien plus que votre écart. Augmentez la quantité. |
| **Ses objets attendent d'être récupérés** | Récupérez-les sous **Ordres**, ou activez **Récupérer automatiquement les ordres terminés**. |
| **Attend votre ordre ouvert sur cette paire** | Fermez ou récupérez cet ordre. |
| **Sa plage horaire se termine** | Rien : la règle reprend à sa prochaine plage. |
| **Pas de PNJ d'échange au repaire** | Placez ce PNJ dans votre repaire. Ensuite, cela reprend tout seul. |
| Le fichier d'état n'a pas pu être enregistré | Libérez de l'espace disque, vérifiez que le dossier du programme n'est pas en lecture seule et que votre antivirus ne bloque pas POEFixer. Cela reprend tout seul. |
| Le marché s'est arrêté à cause d'une erreur dans le programme | Appuyez à nouveau sur **Démarrer**. S'il s'arrête encore, [envoyez le journal](#logs). |

<a name="trade-settings"></a>

### Tous les réglages d'Échange → Paramètres

**Échange → Paramètres** s'ouvre avec toutes les licences. Certains réglages sont verrouillés pendant qu'une recherche ou un achat est en cours : arrêtez-le d'abord.

| Groupe | Ce qu'il fait | Plus |
|---|---|---|
| **Méthode de scan** | **Mémoire (Mode Utilisateur)** ou **Paquets (Snipe par paquets)** | [Trade](#trade), [Packages](#packages) |
| **Rangement automatique** | Range les achats dans le coffre et réapprovisionne la monnaie | [Rangement automatique](#auto-stash) |
| **Source des données de trade** | Comment POEFixer accède au site de trade | [Trade Bridge](Trade-Bridge-FR), [Cookies de trade](Trade-Cookies-FR) |
| **Contrôles d'automatisation** | Comment il achète chez le vendeur | ci-dessous |
| **Téléportation** | Ce qui se passe quand quelqu'un d'autre est en train d'acheter l'objet | [Réglages de téléportation](#trade-teleport) |
| **Récupération AFK**, **Reconnexion automatique** | Ce qui se passe après une déconnexion | [Revenir après une déconnexion](#trade-recovery) |

**Contrôles d'automatisation** avec **Mémoire (Mode Utilisateur)** :

- **Activer l'auto-clic** (activé par défaut) : POEFixer clique sur l'objet pour vous. Désactivé, il se contente de vous alerter et ne bouge jamais la souris ; vous voyagez et cliquez vous-même. Un objet n'est alors compté comme acheté que si vous faites Ctrl+clic dessus dans le jeu.
- **Nombre de clics** (1-10, 5 par défaut) : le nombre maximal de clics pour un achat. Il s'arrête dès que l'objet est dans votre inventaire. Avec plusieurs objets d'un même vendeur, chacun n'est compté comme acheté qu'une fois arrivé dans votre sac.
- **Délai de recherche (sec)** (1-60, 11 par défaut) : combien de temps chercher l'objet dans le repaire du vendeur. L'écran de chargement ne compte pas.
- **Maintenir CTRL au clic** (activé par défaut) : laissez-le activé. Sans lui, rien n'est acheté.

Avec les deux méthodes de scan :

- **Activer la limitation de débit** (activé par défaut) : POEFixer fait une pause avant que la limite de requêtes du site de trade soit atteinte. Désactivé, le site peut bloquer votre adresse pendant un moment. Avec **Extension de navigateur**, ce réglage ne ralentit rien à l'avance, mais un temps d'attente indiqué par le site de trade arrête toutes les recherches et l'achat manuel jusqu'à sa fin, quel que soit votre réglage ici. Comment faire moins de requêtes : [Achat manuel](#live-search-and-manual-buy), [Recherche en direct](#trade-teleport-limit).
- **Retour refuge (/hideout)** (activé par défaut) : le personnage revient dans votre repaire après les achats. Désactivé, il rentre quand même quand le [rangement automatique](#auto-stash) doit faire de la place.

**Achat par paquets** avec **Paquets (Snipe par paquets)** :

- **Temps d’achat chez le vendeur** (3-60 secondes, 10 par défaut) : combien de temps un achat peut durer après que le personnage est entré dans le repaire du vendeur. Un objet déjà parti met fin à la visite tout de suite.

<a name="trade-teleport"></a>

### Réglages de téléportation

**Forcer la téléportation** n'existe plus avec **Mémoire (Mode Utilisateur)** : le site de trade n'accepte plus de première requête forcée. Utilisez-y **L'objet est demandé, se téléporter quand même !** à la place. **Forcer la téléportation** existe toujours avec **Paquets (Snipe par paquets)**.

Ces réglages sont dans **Échange → Paramètres → Téléportation**. Ils comptent quand un autre acheteur est déjà en train d'acheter le même objet. Celui que vous voyez dépend de la méthode de scan.

**L'objet est demandé, se téléporter quand même !** (Mémoire (Mode Utilisateur) uniquement, désactivé par défaut) : quand le site de trade répond que l'objet est demandé, POEFixer envoie la requête une fois de plus, comme si vous appuyiez sur « Teleport anyway? » (se téléporter quand même ?) sur le site. L'autre acheteur peut toujours être plus rapide.

**Forcer la téléportation** (Paquets (Snipe par paquets) uniquement, désactivé par défaut) :

- Désactivé : une demande de voyage ordinaire est d'abord envoyée. Seulement si le jeu répond qu'un autre acheteur est déjà en train d'acheter l'objet, le programme l'envoie une fois de plus, cette fois forcée.
- Activé : la demande forcée est envoyée tout de suite.

Quand vous cochez la case, le programme affiche cet avertissement et vous demande d'appuyer sur **Activer quand même** ou **Annuler** :

> RISQUE DE BANNISSEMENT TRÈS ÉLEVÉ ! Forcer la téléportation peut entraîner un bannissement permanent du compte sans possibilité de récupération. À utiliser à vos risques et périls. Un voyage réussi ne garantit pas que l’objet sera encore disponible.

Pour la désactiver, décochez la case. Cela prend effet tout de suite. Le choix est conservé après un redémarrage.

<a name="trade-recovery"></a>

### Revenir après une déconnexion

**Récupération AFK** s'affiche avec **Mémoire (Mode Utilisateur)**. Elle fonctionne pendant que le trade tourne.

- **Connexion automatique** (activée par défaut) : après une expulsion vers le lobby ou un écran de chargement qui reste bloqué, POEFixer appuie sur Log In et Play dans le jeu et continue le trade. Désactivée, le trade se met en pause jusqu'à ce que vous vous soyez reconnecté vous-même. Un jeu réduit est pour cela remis au premier plan.
- **Délai de déconnexion sur chargement bloqué** (10-300 secondes, 120 par défaut) : combien de temps un écran de chargement peut durer avant que POEFixer déconnecte le jeu et se reconnecte. Une valeur trop basse interrompt des chargements lents mais normaux.

Si le jeu se ferme, le trade se met en pause, et un Achat manuel en file d'attente est annulé. Si la **Déconnexion auto** d'AutoPot vous a renvoyé au lobby, POEFixer ne se reconnecte pas : le trade s'arrête jusqu'à ce que vous appuyiez sur **Reprendre**.

**Reconnexion automatique** s'affiche avec **Paquets (Snipe par paquets)**.

- **Se reconnecter automatiquement** (activé par défaut) : quand la session du compte tombe, POEFixer se reconnecte et continue le trade.
- **Tentatives par coupure** (1-10, 3 par défaut), **Attente avant chaque tentative** (3-120 secondes, 10 par défaut).
- **Délai par étape** : combien de temps une étape de la connexion peut durer. Augmentez-le sur une connexion lente.
- **Renouveler l'instance du refuge (après la connexion et toutes les heures)** : voir [Garder le trade en marche](#packages-keep-running).

[Retour au sommaire](#contents)

<a name="packages"></a>

## Packages : faire du trade avec le jeu fermé

Packages connecte votre personnage depuis POEFixer. Vous pouvez fermer le jeu, qui n'a même pas besoin d'être installé sur cet ordinateur, mais POEFixer doit rester en marche. Si vous utilisez Trade Bridge, laissez aussi le navigateur ouvert.

Il faut une clé avec commerce par paquets. Sans elle, la connexion est remplacée par un cadenas avec **Débloquer le commerce par paquets** ([licences](#free-and-paid)).

<a name="packages-questions"></a>

### Packages : un second compte, un serveur, ce que les autres voient

- **Puis-je jouer un autre compte sur le même ordinateur pendant ce temps ?** Oui. Lancez le jeu et connectez-vous avec l'autre compte. Seul le compte qui fait le trade ne doit pas être dans le jeu en même temps : le connecter là met fin à la session de trade.
- **Deux comptes peuvent-ils faire du trade avec Packages en même temps ?** Pas dans une seule copie du programme. Il vous faut une seconde copie dans son propre dossier et une seconde clé avec commerce par paquets.
- **Est-ce que cela fonctionne sur un serveur loué (VPS) ?** Oui, sur un serveur Windows. Le jeu n'a pas besoin d'y être installé. Activez **Ne pas chercher le jeu** dans **Paramètres → Paramètres**.
- **Mon ordinateur peut-il être éteint ?** Non, POEFixer doit fonctionner. Le trade avec l'ordinateur éteint, c'est [TradeNode](TradeNode-FR), un abonnement à part.
- **Puis-je me connecter par Steam ?** Non. Packages a besoin de l'e-mail et du mot de passe du compte de jeu.
- **La session s'est terminée et le message dit que la signature de terrain de la zone « has never been learned » (n'a jamais été apprise). Que faire ?** Le personnage se trouve dans un endroit où le programme ne peut pas entrer. Lancez le jeu normalement, amenez le personnage dans son propre repaire, quittez le jeu et reconnectez-vous sous **Paquets (Snipe par paquets)**.
- **Où est mon personnage ?** Il est en ligne et attend dans son repaire. Il voyage chez les vendeurs et revient. Il n'y a pas de fenêtre de jeu à regarder ; les **Journaux d'échange** montrent ce qu'il fait.
- **Est-ce sans danger ?** Aucune manière de faire du trade automatique n'est à l'abri d'un bannissement, celle-ci comprise. N'utilisez pas un compte que vous ne pouvez pas vous permettre de perdre.

<a name="packages-sign-in"></a>

### Se connecter à Packages

1. Arrêtez les recherches actives et ouvrez **Échange → Paramètres**.
2. Sélectionnez **Paquets (Snipe par paquets)** comme méthode de scan.
3. Saisissez **E-mail du compte** et **Mot de passe**. Utilisez le compte de jeu qui correspond à votre connexion au site de trade. Laissez **Personnage** vide pour en choisir un plus tard dans une liste.
4. Cochez **Se souvenir sur cet ordinateur** si POEFixer doit conserver ces informations. Elles sont stockées chiffrées sur ce PC ; sans la coche, rien n'est stocké.
5. Appuyez sur **Se connecter**. Si on vous le demande, saisissez le code reçu par e-mail sous **Code** et appuyez sur **Valider**. Le code a 10 caractères, 0-9 et a-f. Si un code est refusé, un nouveau est envoyé par e-mail : saisissez le plus récent.
6. Choisissez votre personnage avec **Jouer** si la liste des personnages apparaît.
7. Attendez **personnage en ligne - prêt à échanger**, puis démarrez une recherche dans **Échange → Liens**.

Votre connexion au site de trade reste nécessaire. La connexion à Packages ne remplace pas [Trade Bridge](Trade-Bridge-FR) ni les [cookies de trade](Trade-Cookies-FR).

Une seule session de jeu peut utiliser le compte à la fois. Avant de jouer ce compte dans le client normal du jeu, arrêtez le trade et appuyez sur **Déconnexion**.

Si la connexion est refusée, la ligne affiche « sign-in refused » avec un numéro et la raison. L'e-mail ou le mot de passe n'a pas été accepté : saisissez les deux à nouveau. Le jeu a été mis à jour : votre compte n'a rien, mettez POEFixer à jour ou réessayez plus tard.

Le bouton **Paramètres** à côté de **Déconnexion** ouvre la liste des passerelles, les serveurs de jeu que la connexion peut utiliser. Plus la passerelle est proche de vous, mieux c'est. **Apprendre du journal du client** ajoute les passerelles que votre jeu a utilisées ; le chemin du jeu doit d'abord être défini dans **Utilisateur limité**. Si le compte est connecté quand vous choisissez une autre passerelle, POEFixer demande d'abord confirmation, puis se déconnecte et se reconnecte par la nouvelle. Votre choix est conservé après un redémarrage.

<a name="packages-keep-running"></a>

### Garder le trade en marche

- **Se reconnecter automatiquement**, sous **Reconnexion automatique**, reconnecte après une connexion perdue ([détails](#trade-recovery)). Une demande de code par e-mail ou de personnage requiert toujours votre attention.
- **Renouveler l'instance du refuge (après la connexion et toutes les heures)** (sous **Reconnexion automatique**, activé par défaut) : après chaque connexion, le personnage passe une fois dans une nouvelle instance de son propre repaire avant tout achat, pour que les achats partent d'un serveur de jeu proche de la passerelle de connexion. Ensuite, une fois par heure, pendant que le personnage attend dans son propre repaire, il passe à nouveau dans une nouvelle copie du repaire, jusqu'à ce que la copie soit sur un autre serveur de jeu (10 essais au maximum). Le renouvellement horaire attend un moment calme et ne renvoie jamais le personnage chez lui pour cela. Pendant ce temps, les recherches en direct se mettent en pause et les achats attendent quelques secondes. Un personnage qui se connecte hors de son repaire reste là où il est.
- **Or minimum** (50 000 par défaut) arrête et déconnecte le trade par paquets quand l'or du personnage passe en dessous. Le champ s'affiche dans **Échange → Paramètres** tant que **Rangement automatique** est activé. Rechargez l'or du personnage avant de vous reconnecter.
- Une ligne indiquant qu'on attend le solde d'or signifie que POEFixer attend le solde actuel. Laissez-le finir ; cela ne veut pas dire que l'or est à zéro.
- Le [rangement automatique](#auto-stash) et le réapprovisionnement de la monnaie fonctionnent sans la fenêtre du jeu. Avec **Retour refuge (/hideout)** activé, le personnage rentre après un achat et le passage au coffre suit ; désactivé, il ne rentre que quand l'inventaire doit être vidé.
- Avec **Rangement automatique** désactivé, le trade par paquets s'arrête quand l'inventaire n'a pas de place pour l'objet acheté. Cet objet n'est pas acheté et aucune monnaie n'est dépensée pour lui. POEFixer affiche la notification de bureau **Pas de place pour l'objet : trade arrêté** ; si l'événement **Échanges arrêtés** est activé, Discord ou Telegram vous préviennent aussi. Libérez de la place dans l'inventaire en jeu (ou activez **Rangement automatique**), puis appuyez sur **Reprendre** dans **Échange → Liens**.
- Si le repaire d'un vendeur n'est pas encore pris en charge, cet achat est ignoré et le journal dit **Refuge non appris**. Les autres annonces ne sont pas touchées.

Être en ligne montre que le personnage est connecté. Le journal des achats montre si un objet a réellement été acheté.

<a name="tradenode"></a>
<a name="tradenode-features"></a>
<a name="tradenode-regional"></a>
<a name="tradenode-easy"></a>
<a name="tradenode-subscriptions"></a>
<a name="tradenode-accounts"></a>
<a name="tradenode-schedule"></a>
<a name="tradenode-ips"></a>

## TradeNode : faire du trade avec l'ordinateur éteint

TradeNode est un service hébergé pour Path of Exile 2 et Path of Exile 1. Il continue d'acheter pendant que votre ordinateur est éteint, et vous le pilotez depuis un panneau web. POEFixer n'a pas besoin de fonctionner.

Tout ce qui le concerne est sur sa propre page, [TradeNode](TradeNode-FR) :

- [Ce qu'il fait](TradeNode-FR#tradenode-features), [première configuration](TradeNode-FR#tradenode-first-setup) et [abonnements](TradeNode-FR#tradenode-subscriptions)
- [Comptes de jeu](TradeNode-FR#tradenode-accounts), [planning](TradeNode-FR#tradenode-schedule), [assistants près des vendeurs](TradeNode-FR#tradenode-regional) et [IP supplémentaires](TradeNode-FR#tradenode-ips)
- [Notifications](TradeNode-FR#tradenode-notifications) et [aide](TradeNode-FR#tradenode-help)

Vous pouvez déplacer les recherches de **Échange → Liens** vers le panneau et inversement avec l'[export et l'import](#trade-groups).

[Retour au sommaire](#contents)

<a name="maps"></a>

## Cartes et superpositions

Ces fonctions nécessitent que PoE 2 tourne sur ce PC avec votre personnage dans le jeu. N'activez que les informations que vous voulez voir.

<a name="radar"></a>
<a name="7-radar-poe-2"></a>

### Radar : trouver des choses sur la carte

L'onglet **Radar** nécessite une clé payante. Cela couvre toutes ses pages : le guide de campagne, les mécaniques de ligue, les feux follets du Wildwood, les icônes de buff, le planificateur Expedition et les poids des Runeshapes. Il fonctionne avec la souris et le clavier comme avec une manette.

1. Ouvrez **Radar** et activez **Activer la superposition Radar**. Décochez pour masquer le radar.
2. Entrez dans une zone. Dans les villes et les repaires, le radar est masqué, sauf si vous changez cela dans les [Paramètres Généraux](#radar-general).
3. Choisissez les icônes des monstres, des coffres et des sorties dans la [Gestion des Icônes](#radar-icons).
4. Utilisez [Objets](#radar-objects) pour ajouter une cible et un itinéraire vers elle.

![Superposition de carte en jeu avec les itinéraires, la zone praticable et les objets](https://i.imgur.com/fts7rV9.jpeg)

Les autres pages sont **Campagne** ([guide à travers les actes](#campaign-guide)), **Grand Expedition** ([planificateur](#expedition)) et **RuneShape** ([poids et itinéraires](#runeshapes)).

<a name="radar-limits"></a>

### Ce que le radar ne peut pas montrer de loin

**Abysses, coffres-forts et essences : non.** Il n'y a ni icône, ni flèche, ni chemin vers eux avant que vous vous en approchiez. Le serveur du jeu ne les envoie qu'à ce moment-là : aucun réglage ni aucune clé payante ne les montre plus tôt.

**Supplies (provisions), Breach (brèche), Monolithe et Waygate (portail) : oui.** Leur emplacement est connu dès que vous entrez dans une carte de fin de jeu, et le radar trace un chemin vers chacun d'eux. **Monolithe** désigne ici le cercle de pierres de cette ligue, pas le cristal qui contient une essence. Voir [Icônes et mécaniques de ligue](#radar-icons).

Le radar ne peut montrer que ce que le jeu a déjà envoyé à votre PC. Il en va de même pour tout ce qui n'apparaît que quand vous vous approchez.

Les points connus d'une carte et les salles peuvent être affichés tout de suite : ajoutez-les avec **Ajout POI depuis Carte** ou **Ajouter une salle depuis la Carte** dans [Objets](#radar-objects). Si vous ne trouvez pas quelque chose dans une liste, cherchez dans l'autre.

<a name="radar-general"></a>

### Réglages généraux du radar

Ouvrez **Radar → Paramètres Généraux**.

| Réglage | Ce qu'il fait | Par défaut |
|---|---|---|
| **Superposition Terrain (Maphack)** | Dessine le sol praticable de la zone sur la carte du jeu, même là où vous n'êtes pas allé. Choisissez sa couleur et l'épaisseur du contour à côté de la case | activé |
| **Rayon de rendu des cartes immenses** | Sur les très grandes zones, comme les étages des épreuves des Sekhemas, ne dessine que jusqu'à cette distance autour de vous. 0 dessine toute la carte et peut coûter des FPS | 2100 |
| **Masquer en Villes/Refuges** | Pas de radar dans les villes et les repaires | activé |
| **Masquer en Pause** | Pas de radar pendant que le menu du jeu est ouvert | activé |
| **Masquer Entités Lointaines** | Masque les objets éloignés de plus d'environ un écran et demi | désactivé |
| **Dessiner Noms Joueurs** | Écrit les noms des autres joueurs | désactivé |
| **Zoom en jeu** | Éloigne la caméra plus que le jeu ne le permet. Cochez la case, puis réglez le facteur de 1.0 (la limite du jeu) à 10.0 | désactivé |

Pour en désactiver un, décochez sa case. **Superposition Terrain (Maphack)** montre davantage de la carte que le jeu n'en montre, et **Zoom en jeu** modifie une valeur à l'intérieur du jeu en cours. Le programme n'affiche pas d'avertissement distinct pour eux. Cela n'est pas une promesse qu'ils sont sans danger pour votre compte : utilisez-les à vos risques et périls.

Si un avis indique que le zoom en jeu est en pause, POEFixer n'a pas pu vérifier les données de la version actuelle du jeu. Il revient tout seul après la mise à jour des données.

<a name="radar-objects"></a>

### Objets, points d'intérêt et itinéraires

Ouvrez **Radar → Objets**.

- **Activer PathFinder** (activé par défaut) trace des itinéraires vers vos cibles. **Multicolore** donne à chaque itinéraire sa propre couleur.
- **Points d'intérêt (POI)** affiche les noms des lieux importants. **Arrière-plan Texte** les rend plus faciles à lire.

Pour ajouter une cible :

1. Entrez dans la zone. Pour un objet ou un point d'intérêt, ouvrez aussi la carte du jeu.
2. Appuyez sur **Ajout POI depuis Carte**, **Ajout Entité depuis Carte** ou **Ajouter une salle depuis la Carte** et choisissez la cible sur la carte. Une cible de salle mène à une salle plutôt qu'à un objet précis.
3. Dans la fenêtre, réglez le nom, la couleur, **Dessiner le chemin** et **Afficher comme icône**. **Toujours afficher le chemin** garde l'itinéraire après que vous avez atteint la cible. **Nombre :** est le nombre que vous attendez ; 0 les montre toutes. Sans cela, le trajet s'arrête là, aussi quand vous revenez sur la même carte.
4. Appuyez sur **Enregistrer**. Une cible a besoin d'un chemin et d'un identifiant de zone, ou de `*` pour toutes les zones ; la fenêtre dit en rouge ce qui manque.

**Trop de chemins, ou vous n'en voulez que certains, par exemple seulement les boss et les expéditions :**

- Décochez la case d'une cible dont vous n'avez pas besoin. Le programme est fourni avec de nombreuses cibles, comme les boss et les sorties.
- Pour garder le marqueur et ne perdre que son chemin, appuyez sur le bouton de modification de la cible et décochez **Dessiner le chemin**.
- Supplies, Rituel, Breach, Monolithe et Waygate ne sont pas dans cette liste : appuyez sur leur engrenage dans [Gestion des Icônes → Mécaniques de ligue](#radar-icons).
- Pour n'avoir aucun chemin, décochez **Activer PathFinder**.

Vos cibles sont listées sous **Fin de jeu**, **Actes (Niveau < 65)** et **Cibles de Salle (Fin de jeu)** ou **Cibles de Salle (Niveau < 65)**. Chaque ligne a une case pour la désactiver, un bouton pour la modifier et un pour la supprimer. Les cibles sous **Ignorer** ne sont jamais dessinées.

Vous pouvez mettre les trois boutons d'ajout sur des touches dans **Raccourcis → Raccourcis système**. Ces touches agissent tant que le jeu ou POEFixer est au premier plan et que vous n'écrivez pas dans un champ.

![Radar → Objets avec les réglages de chemins, de points d'intérêt et de filtres d'objets](https://i.imgur.com/StyMbBp.png)

<a name="radar-icons"></a>

### Icônes, mécaniques de ligue et monstres cachés

Ouvrez **Radar → Gestion des Icônes**. Cliquez sur une icône pour choisir une autre image. Le nombre à côté est sa taille sur le radar ; 0 la masque. **Taille pour toutes les icônes** avec **Appliquer** donne à chaque icône la même taille, y compris celles qui sont à 0.

**Mécaniques de ligue.** Oui, le radar montre le chemin vers le coffre de Supplies, et vers Rituel, Breach, Monolithe et Waygate. L'icône et le chemin sont activés par défaut. Ils apparaissent sur les cartes de fin de jeu (niveau de zone 65 et plus), pas dans la campagne. Pour modifier l'un d'eux :

1. Ouvrez **Gestion des Icônes → Mécaniques de ligue** et appuyez sur l'engrenage de sa ligne.
2. **Afficher sur le radar** active ou désactive l'icône et le chemin.
3. **Tracer un chemin** active ou désactive seulement le chemin. Sa couleur est à côté.
4. **Garder le chemin jusqu'à la fin** : désactivé, le chemin disparaît dès que vous vous êtes approché.

Si le bloc **Mécaniques de ligue** n'est pas là, votre programme est ancien : mettez-le à jour. Un coffre de Supplies ouvert et une Breach fermée quittent la carte. Un Rituel, un Monolithe ou un Waygate terminé garde une icône inactive et perd son chemin.

Certains monstres se cachent sous terre jusqu'à ce que vous vous approchiez. Le radar montre aussi leurs icônes. Pour ne voir un type de monstre qu'après sa sortie, ouvrez l'engrenage de ce type dans **Gestion des Icônes → Icônes de base** et décochez **Afficher les monstres cachés sous terre**. La taille d'icône du type s'applique toujours : 0 le masque.

**Wildwood.** Les feux follets font partie du radar : ils nécessitent donc une clé payante. Sous **Feux follets d'Azmeri**, choisissez les marqueurs de feux follets dont vous avez besoin. Les options du Wildwood peuvent montrer la lumière restante, les feux follets de combustible, les bombes lumineuses et les itinéraires vers les aides. **Afficher les amas de feux follets**, **Itinéraire vers les feux follets de combustible et les bombes lumineuses** et **Afficher la jauge de combustible dans le Wildwood** activent ou désactivent chaque partie. Pour déplacer l'affichage de la lumière, ouvrez le menu POEFixer et faites-le glisser. Son bouton en forme d'engrenage permet aussi de le verrouiller ou de le sortir du jeu ([Disposer les fenêtres d'information](#info-windows)).

<a name="buff-icons"></a>

### Icônes de buff sur vous et les monstres

POEFixer peut afficher les buffs et les débuffs actifs des personnages et des monstres sous forme d'une rangée d'icônes : sur le radar au-dessus de l'icône, dans le jeu au-dessus de la barre de vie. Une icône peut aussi montrer le nombre de charges, par exemple d'un débuff que vous avez posé sur un boss. Cela fait partie de l'onglet **Radar** : il faut donc une clé payante, et c'est désactivé par défaut. Pour vos propres buffs, il y a aussi le plugin gratuit Buff Overlay.

1. Ouvrez **Radar → Gestion des Icônes** et activez **Activer les icônes de buff**.
2. Sous **Icônes de base**, appuyez sur l'engrenage à côté d'un type, par exemple les monstres rares.
3. Cochez **Afficher** dans la colonne Radar, la colonne Jeu ou les deux. Un type sans coche n'affiche rien.
4. Choisissez le style du **Minuteur**, cochez **Valeur** pour voir ce que le buff accorde, et réglez la **Taille de l'icône**.
5. En dessous, cochez les buffs à afficher sous **Buffs** et **Debuffs**. **Tout activer** et **Tout désactiver** agissent sur les buffs trouvés par la recherche. **Masqués** contient les buffs que le jeu lui-même n'affiche jamais.

**Afficher les noms des buffs** écrit le nom au-dessus de chaque icône. Activez-le pour savoir lequel décocher. **Icônes max sur le radar** et **Icônes max en jeu** (1-16) limitent la rangée ; le reste devient +N. **Rayon de lecture des buffs** (20-400) indique jusqu'à quelle distance de vous les buffs sont lus ; les vôtres sont toujours lus.

Pour arrêter, désactivez **Activer les icônes de buff**. Vos choix sont conservés.

<a name="campaign-guide"></a>

### Guide de campagne : quoi faire dans les actes

Le guide de campagne montre sur la carte les sorties, les boss de zone et les objectifs de quête des actes, avec un chemin vers l'étape suivante. Il fait partie de l'onglet **Radar** et nécessite une clé payante. Vous n'avez pas besoin d'un plugin pour cela. Il ne fait que montrer le chemin : il ne joue pas la campagne à votre place.

Il dessine où l'histoire continue, ce qui donne une récompense permanente et où mène chaque sortie. Il lit dans le jeu la progression des quêtes de votre personnage : les étapes terminées disparaissent donc.

1. Activez **Activer la superposition Radar**.
2. Ouvrez **Radar → Campagne**. **Afficher le guide de campagne** est activé par défaut.
3. Sous **Actes**, activez les actes voulus. Les actes 5 et 6 sont activés par défaut. Les actes 1 à 4 sont désactivés, parce que les anciennes cibles d'actes de **Radar → Objets** les couvrent.
4. Sous **Ce que montre le radar**, choisissez les types d'objectifs.

| Réglage | Ce qu'il fait |
|---|---|
| **Utiliser la progression des quêtes** | Activé : les étapes terminées sont masquées, l'étape suivante a un numéro. Désactivé : tout ce qui est dans la zone est affiché |
| **Histoire principale (toujours affichée)** | La prochaine étape de l'histoire et sa sortie. Cliquez sur la couleur pour la changer |
| **Récompenses permanentes** | Points de passif et d'ensemble d'armes, Esprit, résistances, vie, emplacements de charme |
| **Utile** | Boss de zone, déblocage de l'artisanat et des vendeurs |
| **Facultatif** | Objets secondaires et coffres sans récompense durable (désactivé par défaut) |
| **Noms des objectifs sur la carte** | Écrit le nom court de l'objectif et sa récompense |
| **Destinations des transitions de zone** | Écrit où mène une sortie visible |
| **Noms des autres sorties** | Nomme aussi les sorties dont vous n'avez pas besoin pour le moment ; aucun itinéraire n'est tracé vers elles |
| **Fenêtre d'info avec les prochaines étapes** | Une petite fenêtre avec la prochaine étape de quête, même en ville. Déplacez-la pendant que le menu est ouvert |

**Cette zone** liste les objectifs de la zone où vous êtes. *Not located yet* (pas encore localisé) signifie que l'endroit apparaîtra quand vous vous approcherez.

**Ancien assistant d'actes (mes cibles)** active ou désactive dans toutes les zones vos propres cibles d'actes de **Radar → Objets**. Là où le guide de campagne est affiché, il les remplace ; cochez **aussi dans les zones où le guide de campagne est affiché** pour voir les deux.

Pour arrêter le guide, désactivez **Afficher le guide de campagne**. Si la page dit que la progression des quêtes n'est pas disponible pour cette version du jeu, les itinéraires sont quand même tracés et rien n'est masqué.

<a name="runeshapes"></a>

### Runeshapes : poids, itinéraires et prix

Le radar montre les Runeshapes avec leurs runes, la meilleure récompense et son prix. Ouvrez **Radar → RuneShape** pour les noter selon les runes que vous aimez :

- **Afficher les poids sur la carte** écrit le poids de la meilleure combinaison de runes à côté de chaque Runeshape : vert, c'est bon ; rouge, c'est mauvais.
- **Chemin vers le meilleur Runeshape** trace un itinéraire vers celui qui a le poids le plus élevé. Quand vous l'atteignez, l'itinéraire continue vers le suivant.
- **Poids minimum** : pas d'itinéraire quand le meilleur est sous cette valeur. -100 signifie toujours.
- **Afficher les runes lumineuses** marque un monolithe qui a, ou peut obtenir, une rune de votre liste sur un emplacement lumineux. Ajoutez une rune avec **+ Ajouter une rune...**.

Les quatre sont désactivés ou réglés sur « toujours » au départ. Réglez le poids de chaque rune dans la liste de la même page.

Pour l'apparence de l'étiquette sur la carte, appuyez sur l'engrenage de Runeshape dans **Radar → Gestion des Icônes**. Vous y choisissez ce que l'étiquette affiche (**Runes (emplacements)**, **Récompense**, **Couleur**, **Prix**), la **Devise du prix** et la touche pour **Afficher/Masquer Runeshape**. Sur **Prix personnalisés**, vous pouvez donner un prix à une récompense qui n'en a pas ; un prix trouvé automatiquement passe toujours en premier. Une récompense ne prend jamais le prix d'un autre palier ni d'un objet au nom proche.

<a name="expedition"></a>

### Expedition : planifier les explosifs et comparer les récompenses

L'assistant Expedition n'est pas un plugin. Il est dans le programme : **Radar → Grand Expedition**, et il nécessite une clé payante comme le reste du radar. Les réglages par défaut conviennent ; changez les poids plus tard si votre build souffre d'une certaine rune.

Ouvrez **Radar → Grand Expedition**. **Activer le planificateur Expedition** active ou désactive le planificateur (activé par défaut). **Afficher l'overlay des runes** est une fenêtre avec les runes que les monstres recevront sur l'itinéraire prévu. Elle liste aussi les Remnants que prend l'explosion du pétrole ou d'un baril.

- **Paramètres du planificateur** permet de choisir les priorités et ce qu'il faut éviter. Lisez l'itinéraire proposé avant de poser les explosifs. **Auto (depuis le jeu)** lit sur la carte le rayon d'explosion et la distance ; laissez-le activé.
- **Récompenses** liste les récompenses découvertes et leur valeur estimée. Choisissez la rencontre actuelle ou toutes les récompenses découvertes.
- **Explorateur de récompenses** active ou désactive la liste des récompenses. **Fenêtre flottante** affiche la liste à côté du jeu au lieu de seulement dans le menu.

![Planificateur Expedition en jeu avec les explosifs numérotés et l'overlay des runes](https://i.imgur.com/lpN8hA7.jpeg)

Le total des récompenses utilise une seule récompense choisie, ou la meilleure disponible, par monolithe, et non tous les choix possibles additionnés. Un prix inconnu n'est pas une récompense sans valeur. Des entrées vues auparavant peuvent rester listées quand vous vous éloignez.

Sur les cartes normales, **Rayon des cibles sur les cartes normales** détermine jusqu'à quelle distance le planificateur cherche des cibles. Augmentez-le s'il manque des cibles à vous ; réduisez-le si l'itinéraire inclut une expédition voisine. Il ne change rien aux Grand Expeditions.

**Prioriser les récompenses chères** fait d'un Remnant dont la récompense vaut au moins **Chère à partir de** une étape fixe de l'itinéraire. **Plus gros groupe en dernier** place le plus grand groupe de monstres à la fin de l'itinéraire. Sous **Poids : coffres/coffres-forts/autres** et **Poids des reliques**, 0 ignore une cible et 100 va toujours la chercher ; une relique avec un mauvais modificateur peut être réglée sous 0 pour l'éviter. Les propriétés des reliques sont écrites dans la langue du jeu.

**Poids des runes** fixe la valeur de chaque rune sur le Remnant qui l'ajoute. **Poids de transfert** fixe la valeur d'une rune lumineuse sur chaque Remnant suivant auquel la chaîne la transmet. Donnez à une rune un poids de transfert élevé et le planificateur place son Remnant tôt dans la chaîne, pour que la rune renforce chaque Remnant après lui. Une rune sans poids de transfert propre suit son poids de rune, et son curseur est grisé ; faites un clic droit sur un curseur pour qu'il suive à nouveau.

Un cadre doré dans la liste des combinaisons de runes du jeu marque la combinaison sur laquelle compte le trajet prévu pour ce Remnant : une seule ligne, tant que le Remnant est sur le trajet ou dans le cercle d'un explosif déjà posé. Elle est choisie d'après **Poids des runes** et **Poids de transfert**. Avec **Prioriser les récompenses chères** (activé dès le départ), une combinaison dont la récompense vaut au moins **Chère à partir de** passe en premier ; en dessous, le cadre ne suit pas le prix. Vous pouvez choisir une autre ligne, et le planificateur calcule alors avec elle. Désactiver **Activer le planificateur Expedition** retire le cadre en même temps que le trajet. Les nombres verts et rouges à côté des lignes sont autre chose : le plugin [Ninja Pricer](#ninja-pricer) y écrit le poids total des runes, d'après les poids séparés de **Radar → RuneShape**.

![Radar → Grand Expedition → Planner settings](https://i.imgur.com/QV1C1lX.png)

**En attente du nombre de charges de l'expédition** signifie que le planificateur attend des informations du jeu. Attendez que la rencontre soit prête avant d'utiliser l'itinéraire.

Un explosif posé sur le point marqué ne déclenche pas un nouveau calcul : l'itinéraire passe au point suivant. L'itinéraire est recalculé quand vous posez un explosif ailleurs ou annulez une pose (il est masqué jusqu'à ce que le nouveau soit prêt), et quand de nouvelles cibles apparaissent pendant que vous marchez. Dans ce cas, la fenêtre des runes affiche **plan obsolète**, puis **calcul de la route...**, et l'ancien itinéraire reste à l'écran jusqu'à ce que le nouveau le remplace.

<a name="atlas"></a>
<a name="11-atlas"></a>

### Atlas : choisir votre prochaine carte

La superposition de l'Atlas fonctionne dans la version gratuite. Aucune configuration spéciale n'est nécessaire : activez-la et utilisez les réglages par défaut. Ce qu'il faut rechercher dépend de ce que vous farmez.

Ouvrez **Atlas** et activez **Superposition de l'Atlas**, puis ouvrez l'atlas du monde au dispositif cartographique et fermez l'inventaire : la superposition se masque tant que l'inventaire est ouvert. Il n'y a pas de raccourci pour activer et désactiver la superposition.

**N'afficher que les cartes voulues.** Tapez-les dans la recherche de la page **Recherche**. Tant qu'il y a quelque chose dans la recherche, seules les cartes qu'elle trouve ont une étiquette ; toutes les autres perdent leur nom. Videz le champ et désactivez les recherches sauvegardées pour revoir toutes les cartes. (Avec **Vue du brouillard de guerre** activée, les cartes dans le brouillard gardent leurs étiquettes.) Pour donner à certaines cartes un nom ou une couleur à vous, utilisez un [groupe de cartes](#atlas-display) ; une carte elle-même ne peut pas être renommée. La superposition fonctionne aussi dans une carte pendant que le Grand miroir du Délire fait choisir une carte.

![Superposition de l'Atlas sur l'atlas du monde](https://i.imgur.com/6yS0rVn.jpeg)

Sur **Recherche**, saisissez un nom de carte, un contenu comme Breach, ou un modificateur ; séparez-en plusieurs par des virgules. Chaque résultat reçoit une ligne depuis le centre de l'écran, et les résultats hors écran sont épinglés sur son bord.

- Choisissez **Itinéraire via les cartes** pour voir le chemin à travers l'atlas révélé. Le nombre à côté de la cible indique combien de cartes vous devez terminer avant qu'elle soit accessible. Tant qu'un trajet n'est pas encore connu, ou si une carte ne peut pas être atteinte, le résultat a sa fiche mais pas de ligne. Un résultat lointain n'est épinglé au bord que tant qu'une partie de son trajet est à l'écran.
- **Limite de distance** ignore les résultats dans les régions éloignées.
- Mettez un terme entre guillemets pour ne trouver que ce nom exact, majuscules et minuscules comprises : `"Headhunter"` trouve la récompense de repaire de joueur Headhunter mais pas le modificateur Headhunters. Sans guillemets, n'importe quelle partie d'un nom correspond, quelle que soit la casse.
- **Rechercher aussi dans les propriétés de carte** trouve le contenu et les modificateurs, par exemple la requête anglaise `All Verisium Remnants` ou `Area contains +3 Verisium Remnants`. Elle trouve aussi un repaire de joueur par sa récompense, par exemple `Divine Orb`, dans la langue du jeu ou en anglais ; la récompense est affichée sur une étiquette au-dessus de celle du repaire, et son infobulle donne la récompense en anglais quand le jeu l'écrit dans une autre langue. Elle trouve aussi un avant-poste de recrutement par les troupes qu'il propose, par exemple `Spined Necromancer`, dans la langue du jeu ou en anglais. Les troupes sont affichées sur une étiquette au-dessus de celle de l'avant-poste ; tant qu'elles sont prêtes à être recrutées, l'étiquette commence par leur nombre, par exemple `27x Subdued Behemoth`, et les troupes Veteran ou Elite affichent leur rang après le nom. Tant qu'on ne peut pas entrer dans un avant-poste, le jeu ne dit pas combien de troupes il a, et l'étiquette n'affiche aucun nombre. Un avant-poste où le jeu affiche 0 troupe n'est pas trouvé par elles, et son étiquette commence par `0x` : ses troupes ont toutes été recrutées, ou une tour avec une tablette unique a ouvert les cartes autour de lui.
- Les cases en dessous choisissent ce qui est recherché : **Récompenses des Repaires de joueur**, **Troupes des avant-postes**, **Contenu et modificateurs**, **Rumeurs d'îles** et **Biomes**. Désactivez **Noms de cartes** pour trouver les cartes uniquement par leurs propriétés. Tant que **Troupes des avant-postes** est activé, un mot du nom d'une troupe, par exemple `Karui`, trouve les avant-postes qui proposent ces troupes, mais pas de cartes de bataille d'armées ni de cartes par leur biome. Tapez une plus grande partie du nom pour trouver celles-ci, par exemple `Karui castle`.
- Gardez vos recherches fréquentes sous **Recherches sauvegardées** et activez ou désactivez chacune. Chacune dessine dans sa propre couleur et peut avoir ses **Réglages d'affichage propres**. L'ordre fait la priorité : une carte trouvée par plusieurs recherches prend la couleur et les réglages de ligne de la plus haute, et le champ de recherche passe toujours en premier. Faites glisser une recherche par la poignée à gauche de sa ligne pour la déplacer.

Si un réglage masque des cartes que votre recherche trouve, une ligne sous le champ de recherche le dit, par exemple *12 cartes trouvées, dont 8 masquées par « Masquer les cartes terminées »*. Appuyez sur **Les afficher** pour désactiver ce que la ligne nomme : un réglage ou les deux. La ligne n'apparaît que lorsque l'Atlas est ouvert. <!-- since 423 -->

![Onglet Recherche de la superposition de l'Atlas](https://i.imgur.com/mArESoU.png)

<a name="atlas-hideouts"></a>

### Trouver les repaires de joueur et ce que la recherche manque

**Les repaires de joueur dans le brouillard de guerre : non.** On ne peut plus les afficher ni les rechercher, pas plus que leurs récompenses. Le jeu (GGG) a fermé cela, définitivement. Ce n'est pas un bogue de POEFixer et aucun réglage ne le fait revenir. Vous devez d'abord y découvrir l'Atlas.

**Les repaires de joueur dans la partie ouverte de l'Atlas : oui.** Ouvrez **Atlas → Recherche** et tapez :

- `"Player Hideout"`, entre guillemets, pour les trouver tous, dans la langue de votre jeu si ce n'est pas l'anglais. Le mot `hideout` seul trouve aussi les cartes que vous pouvez prendre comme votre propre repaire et celles qui ont le Player Hideout Modifier, et ces cartes gênent ;
- ou la récompense entre guillemets, par exemple `"Headhunter"`. Séparez-en plusieurs par des virgules : `"Mageblood", "Headhunter", "Mirror of Kalandra"`. Entre guillemets, la recherche ne trouve que cette récompense. Sans guillemets, `Headhunter` trouve aussi toutes les cartes qui ont le modificateur Headhunters, et ces cartes gênent. **Rechercher aussi dans les propriétés de carte** et **Récompenses des Repaires de joueur** doivent être cochés ; ils le sont dès le départ. La récompense se trouve au-dessus de l'étiquette du repaire.

Si une carte que vous attendez n'est pas trouvée :

- Le jeu charge l'Atlas par parties, seulement autour de l'endroit que vous regardez. Faites défiler une fois rapidement tout l'Atlas : la recherche trouve les cartes que le jeu a chargées. Au loin, il peut falloir un moment avant que les noms apparaissent.
- Vous voyez un mur de brouillard, ou seulement une petite partie de l'Atlas, même avec le brouillard supprimé : le jeu lui-même ne montre les cartes que jusqu'à une certaine distance de vos cartes ouvertes. POEFixer ne peut pas changer cela. Jouez des cartes dans cette direction.
- Tapez la récompense en anglais ou dans la langue de votre jeu. Entre guillemets, elle doit être écrite exactement comme dans le jeu, majuscules comprises : `"headhunter"` ne trouve rien. La quantité n'a pas d'importance : `"Divine Orb"` trouve aussi 10x Divine Orb.

**Réglages qui peuvent masquer un Player Hideout**, ou une autre carte, sur la partie ouverte de l'Atlas :

- **Masquer les cartes encore inaccessibles** (Affichage, désactivé au départ) : masque chaque carte sans carte terminée à côté d'elle, même quand la recherche la trouve. Un Player Hideout que vous n'avez pas encore atteint est une telle carte. Désactivez ce réglage.
- **Masquer les cartes terminées** (Affichage, activé au départ) : masque les cartes que vous avez déjà terminées, aussi pour la recherche. Désactivez ce réglage.
- Regardez la ligne sous le champ de recherche : elle dit combien de cartes trouvées ces deux réglages masquent. **Les afficher** désactive celui que la ligne nomme, ou les deux. Une carte terminée où vous pouvez encore entrer n'est pas masquée à la recherche. <!-- since 423 -->
- **Limite de distance** (Recherche) : en dessous de sa valeur maximale, elle laisse de côté les cartes lointaines.
- **Noms de cartes** (Recherche) : sans cette coche, `"Player Hideout"` ne trouve rien. Sans **Rechercher aussi dans les propriétés de carte** ou **Récompenses des Repaires de joueur**, la récompense ne trouve rien.
- Une recherche sauvegardée activée : tant qu'une recherche est active, seules les cartes trouvées par l'une des recherches ont une étiquette.
- **Vue du brouillard de guerre** (Affichage) : tant qu'elle est activée, une carte de la partie ouverte n'a une étiquette que si une recherche la trouve.
- **Tracer une ligne vers chaque résultat** (Recherche) : sans cela, rien n'indique un repaire trouvé hors de l'écran ; vous ne le voyez qu'en faisant défiler jusqu'à lui.
- **Récompense du Repaire de joueur** masquée sur **Icônes et biomes** : seule l'inscription de la récompense disparaît, l'étiquette reste.

Pour donner aux cartes d'un même genre leur propre couleur, mettez-les dans un [groupe de cartes](#atlas-display).

<a name="atlas-castles"></a>

### Trouver les châteaux sur l'Atlas

Ouvrez **Atlas → Recherche** et tapez le nom du château : `Château karui`, `Château maraketh` ou `Château ézomyte`, dans un jeu en anglais `Karui Castle`, `Maraketh Castle` ou `Ezomyte Castle`. Le mot `château` (`castle`) seul trouve les châteaux de toutes les factions.

Les cartes de la région autour d'un château portent son nom comme biome ; la recherche les trouve donc aussi, souvent par dizaines. Pour ne voir que les châteaux :

1. Sous **Rechercher aussi dans les propriétés de carte**, décochez **Biomes**. Laissez **Noms de cartes** coché.
2. Tapez le nom tel que votre jeu l'écrit.

Rien trouvé ? Faites défiler une fois rapidement tout l'Atlas : le jeu ne charge les cartes qu'autour de l'endroit que vous regardez. Recochez **Biomes** quand vous cherchez des cartes par leur biome.

<a name="atlas-display"></a>

### Atlas : affichage, icônes, surbrillances et groupes de cartes

Sur **Affichage**, l'**Aperçu** montre vos étiquettes de carte telles qu'elles apparaissent en jeu. Réglez la **Taille générale**, les couleurs des étiquettes, **Masquer les cartes terminées** et **Masquer les cartes encore inaccessibles**. **Vue du brouillard de guerre** montre les cartes encore dans le brouillard à l'écran, avec leurs connexions. **Lignes de disponibilité** colorent chaque connexion selon que la carte est accessible maintenant ou non. Le jeu marque un avant-poste comme terminé une fois que vous avez recruté ses troupes : **Masquer les cartes terminées** le masque donc aussi.

Une carte terminée où vous pouvez encore entrer, y compris une citadelle échouée, reste visible tant qu'une recherche la trouve, même si **Masquer les cartes terminées** est activé. Une carte terminée où vous ne pouvez plus entrer reste masquée. <!-- since 423 -->

![Onglet Affichage de la superposition de l'Atlas avec l'Aperçu des étiquettes de carte](https://i.imgur.com/0ZhoXMe.png)

Sur **Icônes et biomes**, choisissez où les icônes de contenu apparaissent et quels types de contenu s'affichent (l'étiquette **Troupes de l'Avant-poste de Recrutement** en fait partie) ; survolez une icône sur l'atlas pour voir sa description. Les bordures de biome colorent chaque étiquette selon le biome de sa carte.

![Onglet Icônes et biomes de la superposition de l'Atlas](https://i.imgur.com/zfNvUlu.png)

Sur **Surbrillances**, survolez un navire des Eaux inexplorées pour mettre en surbrillance les cartes que son exploration ouvre. Maintenez **Ctrl**, ou votre **Touche d'épinglage**, pour garder la surbrillance pendant que vous déplacez la souris. Pendant que le Grand miroir fait choisir une carte, chaque cible valide brille. Le tableau des rumeurs d'îles apparaît au survol ; Ctrl+Alt le déplace et l'épingle. Une rumeur se lit comme le jeu l'écrit dans la langue de votre jeu (un jeu en anglais affiche la ligne anglaise propre à la superposition), son activité dans la langue du programme ; la recherche trouve les deux, et aussi les mots anglais.

![Surbrillance d'un navire des Eaux inexplorées épinglée avec Ctrl, avec le tableau des rumeurs d'îles](https://i.imgur.com/kFXvcf0.png)

Sur **Groupes de cartes**, les étiquettes des cartes d'un groupe prennent ses couleurs. Les noms d'un groupe correspondent non seulement aux noms de cartes mais aussi à la récompense d'un repaire de joueur, aux troupes d'un avant-poste de recrutement, et au contenu, aux modificateurs et à la rumeur d'île d'une carte. Sur l'atlas, faites Ctrl + clic gauche sur une étiquette de carte pour mettre la carte dans un groupe ou une recherche sauvegardée. **Utiliser comme recherche sauvegardée** transforme un groupe en recherche sauvegardée.

<a name="atlas-advanced"></a>

### Atlas : position, manette et zoom

Ouvrez **Atlas → Avancé**.

- **Décalage X** et **Décalage Y** déplacent toute la superposition. Utilisez-les seulement si chaque étiquette est décalée de son icône de carte de la même distance.
- **Forcer la disposition manette** : ne le cochez que si la superposition ne trouve pas l'atlas quand vous jouez à la manette.
- **Activer le zoom** dézoome l'atlas plus loin que le jeu ne le permet. Il est désactivé par défaut. Le programme affiche cet avertissement et demande **Je comprends, activer** :

> Le zoom de l'Atlas fonctionne en injectant un appel dans le processus du jeu (un fil d'exécution distant de courte durée qui exécute la propre fonction de zoom du jeu). C'est exactement le genre d'action que les systèmes anti-triche recherchent : l'utiliser comporte donc un risque réel de détection et de bannissement. Utilisez-le rarement et à vos risques et périls. En cas de doute, laissez-le désactivé.

Pour ne plus l'utiliser, décochez **Activer le zoom**. **Tout réinitialiser** en haut de l'onglet rétablit les réglages par défaut de l'Atlas.

<a name="atlas-report"></a>

### L'Atlas n'affiche rien : envoyer un rapport de l'Atlas

Si la superposition n'affiche rien sur votre atlas, vérifiez d'abord :

1. **Superposition de l'Atlas** est activée, votre personnage est dans le jeu et l'inventaire est fermé.
2. Le champ de recherche est vide et les recherches sauvegardées sont désactivées : une recherche qui ne trouve rien masque toutes les étiquettes.
3. Le jeu vient d'avoir une mise à jour ? Attendez que POEFixer ait ses nouvelles données du jeu, ou installez sa mise à jour.
4. Redémarrez POEFixer.

Si elle n'affiche toujours rien, appuyez sur **Rapport de l'Atlas** en haut de l'onglet et ouvrez l'Atlas au dispositif cartographique ; appuyez sur **L'Atlas est ouvert** si le rapport ne démarre pas tout seul. Un fichier texte est enregistré dans le dossier `Logs\Atlas`, et **Ouvrir le dossier** le montre. Envoyez ce fichier au support. Il décrit le programme, le jeu et vos réglages d'Atlas et ne contient ni clé de licence, ni données de compte ou de personnage.

<a name="temple"></a>

### Temple : planifier le Temple vaal et voir le prochain coup
<!-- since 425 -->

L'onglet **Temple** vous aide à construire le Temple vaal d'Atziri (Fate of the Vaal). Il lit dans le jeu votre temple, les cartes proposées et vos médaillons, les compare à un plan et vous dit quelle carte va où, et pourquoi. Il ne fait que lire et afficher : c'est vous qui placez les cartes.

1. Ouvrez **Temple**, puis sa page **Plans**. Choisissez un plan et appuyez sur **Suivre ce plan**. Pour un premier temple, prenez *Rush boss* (le plus facile) ou *Anneau de forges*.
2. Dans le jeu, allez aux Ruines vaal et cliquez une fois sur la Console du Temple. Le jeu ne charge le temple qu'à ce moment-là : avant cela, l'onglet vous demande de l'ouvrir, ou montre le dernier temple du personnage que vous jouez. Recommencez après un changement de zone.
3. Ouvrez la page **Assistant**. Les numéros sur la grille et dans **Prochains coups** donnent l'ordre dans lequel placer les cartes ; les lignes sous chaque coup disent pourquoi. Une carte citée sous **Mieux vaut ne pas placer** n'apporte rien pour l'instant.

Une case est désignée par une lettre et un chiffre : E9 est l'entrée, E1 la case devant Atziri. Sur la grille, le bleu veut dire « à construire », le rouge qu'une de vos salles gêne le plan, et une flèche blanche qu'une salle a besoin d'un palier plus élevé. Une carte **Chemin** est dessinée avec ses côtés ouverts, car seule la bonne forme convient.

**Cristaux** en haut de l'onglet indique combien vous en avez, sur 60. Le programme lit ce nombre quand vous ouvrez la Console du Temple avec cet onglet ouvert ; pendant que vous jouez les cartes de l'Atlas, il peut donc être ancien. Pour ces cartes, utilisez [Farm Counter](#farm-counter-crystals).

**Vous avez déjà un temple ?** Inutile de démolir quoi que ce soit. Sur la page **Plans**, la ligne verte de chaque plan dit combien de vos salles il peut reprendre. Quand des salles ou l'Architecte gênent, l'**Assistant** propose **Adapter le plan à mon temple** : il enregistre une copie du plan qui garde vos salles et fait passer la route autour d'elles, et il dit ce que cela coûte. Quand un plan reprendrait nettement plus de vos salles dans l'autre sens, il propose **Mettre en miroir**. Les plans qui ont un ordre de construction passent tout seuls à l'étape suivante.

**Vous voulez seulement la route la plus courte ?** Sur la page **Plans**, sous **À partir de votre temple**, appuyez sur **Route vers Atziri** ou **Route vers l'Architecte** : le programme crée un plan avec le moins possible de nouveaux chemins à travers votre temple.

**Quand le temple ferme**, des salles et des chemins disparaissent. Le jeu ne dit pas combien, les chiffres sont donc des estimations ; après trois de vos propres fermetures, le programme utilise ce qu'il a compté dans votre temple. Les salles en bout de chaîne partent en premier. **Marquer les risques** les montre sur la grille. Accrochez des salles tampons bon marché en cul-de-sac : elles peuvent disparaître à la place des salles que vous voulez. Si vous comptez tuer un boss, choisissez-y **Après un boss** : les coups tiennent alors compte de la perte plus grande. Après une fermeture, l'onglet indique les cases que vous avez perdues. Quand disparaît une salle ou un chemin auquel d'autres sont accrochés, un **chemin provisoire** reste à sa place, au cadre en pointillés. Une salle peut se poser à côté, mais aucune carte de chemin ne s'y raccorde.

**Médaillons.** Pour chaque médaillon que vous avez, la liste dit s'il faut l'utiliser, et sur quelle salle, ou le garder. Quand la console de l'Architecte propose des Salles restreintes, les trois meilleures sont listées avec leurs cases. Vous choisissez les chambres fortes que vous préférez sur la page **Salles** ; ce choix compte aussi avec un plan.

**Un agencement tiré d'une vidéo ou d'un guide.** Copiez son lien, ouvrez **Plans** et appuyez sur **Coller**. Les liens de sulozor.github.io, poe2way.com, exiledb.com, ninthskygames.com et ex3ma1.github.io fonctionnent, tout comme un message qui en contient un. **Copier le lien** crée un lien de ce genre à partir de votre propre plan. Sur la page **Éditeur**, vous pouvez dessiner un plan ou modifier la copie d'un plan. Après un clic sur un autre plan, **Agencement importé** montre à nouveau celui que vous avez collé.

**Pas de plan, ou pas en jeu ?** Sans plan, les coups suivent les salles que vous marquez d'un pouce levé sur la page **Salles**. Quand le programme ne peut pas lire le temple, appuyez sur **Noter à la main** et dessinez-le dans l'**Éditeur** ; choisissez ensuite sur la page **Assistant** les cartes qu'on vous propose. La prochaine fois que vous ouvrez la Console du Temple, le temple du jeu remplace celui que vous avez marqué.

**Par-dessus le jeu :** sur la page **Assistant**, cochez **Afficher les prochains coups par-dessus le jeu**. Une petite fenêtre montre alors la grille et les coups numérotés tant que vous avez des cartes à placer. Si vous avez pris des passifs d'Atlas du temple, cochez-les sous **Temple → Paramètres**.

<a name="health-bars"></a>
<a name="10-healthbars"></a>

### Barres de vie : mieux voir la santé

Ouvrez **Barres de vie** et activez **Afficher les barres de vie** ; décochez pour les masquer. L'**Aperçu** en haut dessine chaque groupe exactement comme il apparaît en jeu ; cliquez sur une barre d'exemple pour modifier son groupe.

![Barres de vie et icônes de buff au-dessus des monstres en jeu](https://i.imgur.com/bsrMHeB.png)

Sur **Apparence**, choisissez un groupe : **Normaux**, **Magiques**, **Rares**, **Uniques**, **Sbires**, **Groupe** ou **Vous**. Pour chaque groupe, choisissez les lignes à afficher (**Vie**, **Bouclier d'énergie**, et **Mana** pour votre propre personnage), la taille, les **Segments**, le **Texte** au-dessus de la barre et les couleurs. **Uniquement si blessé** garde les gros packs lisibles : les monstres intacts ne dessinent rien. **Cadre de rareté** entoure la barre de la couleur de rareté tandis que la vie reste rouge.

Formats de texte : **Pourcentage** (`72%`), **Court** (vie plus bouclier d'énergie, `8.30K`) et **Actuel / maximum** (`7500/10000`, chaque ressource dans sa couleur). Pour votre personnage, le maximum est la capacité après réservation, et les valeurs au-dessus restent visibles, comme `7500/5000`.

![Onglet Apparence des Barres de vie avec le groupe Rares sélectionné](https://i.imgur.com/U3L0Jbd.png)

Sur **Comportement**, choisissez où les barres apparaissent (**En ville**, **Au refuge**), comment elles bougent (**Mouvement fluide**, **Traînée de dégâts**, **Apparition en fondu**), l'**Échelle des barres** et la **Taille du texte** globales, et la marque d'**Abattage (Culling Strike)**. La marque n'est dessinée que sur les barres ennemies, aux 30 / 20 / 10 / 5 % du jeu, sauf si vous relevez les nombres pour correspondre à votre build.

![Onglet Comportement des Barres de vie](https://i.imgur.com/jOpwQGh.png)

Sur **Monstres masqués**, ajoutez une partie d'un chemin de métadonnées, ou cliquez sur un monstre dans la liste des environs, pour retirer de l'écran les barres de ce genre. Votre propre barre n'est jamais masquée.

Si l'écran est encombré, activez **Uniquement si blessé** pour davantage de groupes avant de réduire la taille de toutes les barres.

<a name="automation"></a>

## Automatisation

Configurez une action à la fois et vérifiez-la en jeu avant d'en ajouter d'autres.

<a name="auto-pot"></a>
<a name="6-autopot-poe-2"></a>

### AutoPot : appuyer sur une touche quand une ressource est basse

AutoPot fonctionne dans la version gratuite.

1. Ouvrez **AutoPot** et activez **Activer AutoPot**.
2. Activez la ressource que vous voulez surveiller : **Vie**, **Mana**, **Bouclier** ou **Ward**.
3. Réglez son niveau de **Déclencheur**.
4. Appuyez sur **Définir la touche** et choisissez la touche de flacon ou d'action que vous utilisez en jeu.
5. Réglez le **Délai de répétition** pour que l'action ne soit pas répétée plus souvent que vous ne le voulez.

Chaque ressource a ses propres réglages. Au départ, Vie appuie sur la touche 1 et Mana sur la touche 2 à 50 % ; Bouclier n'a pas de touche et Ward est désactivé. Sans touche assignée, une ressource ne fait qu'afficher sa valeur. Faites un clic droit sur une assignation pour l'effacer.

La **Déconnexion auto** est une action distincte et facultative avec son propre niveau. Sous **Action**, choisissez ce qu'elle fait :

- **Déconnexion** ferme tout de suite la connexion du jeu et vous arrivez au lobby. Elle fonctionne aussi avec la fenêtre du jeu à l'arrière-plan et pendant que le menu du jeu est ouvert (en groupe, le jeu continue derrière le menu). Si Windows ne laisse pas fermer la connexion, les potions continuent et la déconnexion est tentée à nouveau.
- **Pause (Échap)** appuie sur Échap pour ouvrir le menu du jeu, au clavier comme à la manette. Elle appuie une fois par chute ; si un panneau ou le chat était ouvert, elle appuie de nouveau, trois fois au maximum (quand la touche d'une règle est un bouton de manette, une répétition peut appuyer sur Start). Tant que vous maintenez Ctrl, Alt ou la touche Windows, elle attend, parce qu'Échap avec elles est envoyé à Windows. Une fois que vous avez fermé le menu vous-même, elle n'appuie plus tant que la ressource n'est pas remontée de quelques points au-dessus de son niveau ou que vous n'avez pas changé de zone. Le jeu ne se met vraiment en pause que quand vous jouez seul ; en groupe, le menu s'ouvre mais le jeu continue. Gardez la fenêtre du jeu au premier plan.

**AutoPot n'appuie pas :**

- Lisez l'état sur la page : il dit ce qu'AutoPot attend, par exemple le jeu ou les données de votre personnage. **Signes vitaux actuels** montre votre vie et votre mana réels, même avant qu'AutoPot soit activé.
- Il attend dans les villes et les repaires, et pendant que le menu du jeu est ouvert. Testez-le sur une carte.
- La fenêtre du jeu doit être au premier plan.
- Il sait seulement combien il reste de vie, de mana, de bouclier ou de ward, en pourcentage. Si votre build a besoin d'une autre règle, par exemple un buff ou un nombre de monstres, faites un [raccourci personnalisé](#hotkey-conditions).

**Manette (Xbox, DualSense, DualShock).** Toutes fonctionnent, celles de PlayStation depuis la version 412 : mettez POEFixer à jour si la vôtre est plus ancienne. Aucune manette Xbox virtuelle n'est nécessaire.

1. Branchez la manette et passez le jeu en mode manette.
2. Dans **AutoPot**, appuyez sur le bouton de manette à côté de la touche et choisissez le bouton dans la liste. Les noms Xbox et PlayStation sont affichés ensemble. (Un appui sur une manette Xbox est aussi reconnu avec **Définir la touche** ; pour une manette PlayStation, utilisez la liste.)
3. Gardez la fenêtre du jeu au premier plan et regardez **Périphérique d'entrée** sur la même page : il indique si la manette est prête et, sinon, ce qui manque. Dans [Raccourcis](#hotkeys), vous choisissez les boutons de la même façon.

La sortie manette devient active quand AutoPot ou les Raccourcis tournent avec une assignation de manette activée. Les appuis répétés sur la manette ont un cycle minimal de 200 ms ; les intervalles plus courts fonctionnent à cette limite.

<a name="vitals-overlay"></a>

### Votre vie, votre mana et votre bouclier à l'écran

1. Ouvrez **AutoPot** et activez **Activer AutoPot**.
2. Activez les ressources que vous voulez voir. Laissez **Définir la touche** vide pour une ressource qui doit seulement être affichée.
3. Sous **Overlay Vitaux**, cochez **Afficher en jeu**.
4. Choisissez l'un des sept styles sous **Mode d'affichage**, par exemple **Barres horizontales** ou **Indicateurs circulaires**, et l'**Échelle**. **Valeurs numériques** affiche 1500/3000 au lieu d'un pourcentage.

Pour le déplacer, ouvrez le menu et faites-le glisser dans le jeu. Pour le masquer, décochez **Afficher en jeu**.

<a name="hotkeys"></a>
<a name="12-hotkeys-custom-hotkeys"></a>

### Raccourcis : mettre des actions sur une touche

Les **Raccourcis système** sont les touches du programme lui-même. Cliquez sur l'une et appuyez sur la nouvelle touche ; le bouton à côté l'efface. Cela peut aussi être un bouton de manette ; une manette PlayStation ne marche ici que si Windows la voit comme une manette Xbox, par exemple via Steam Input. Un clic ailleurs met fin au choix et garde l'ancienne touche.

![Onglet Raccourcis avec un groupe de raccourcis et les Raccourcis système](https://i.imgur.com/xfeQR7o.png)

| Raccourci | Ce qu'il fait | Par défaut |
|---|---|---|
| **Afficher/Masquer Menu** | Affiche ou masque le menu. Le bouton gauche de la souris ne peut pas être utilisé pour cela | Insert |
| **Arrêter Commerce** | Arrête toutes les recherches et l'achat manuel, y compris un achat en cours et le retour | aucune |
| **Pause Live Search** | Met en pause les recherches en cours ; appuyez de nouveau pour continuer | aucune |
| **Afficher/Masquer Runeshape** | Les Runeshapes sur le radar | aucune |
| **Activer/désactiver le ramassage** | [Ramassage automatique](#auto-loot), seulement pendant que vous jouez avec le menu fermé | aucune |
| **Ajout Entité depuis Carte**, **Ajout POI depuis Carte**, **Ajouter une salle depuis la Carte** | Ajoute une [cible de radar](#radar-objects) | aucune |

[AutoCraft](#auto-craft) utilise Ctrl+Alt pour choisir un objet et Échap pour s'arrêter. Ctrl+Alt a aussi des actions sur les écrans de l'Atlas : utilisez-le donc sur le bon écran.

Il n'y a pas de raccourci pour démarrer AutoCraft, ni pour le radar, ni pour la superposition de l'Atlas.

<a name="menu-key"></a>

### La touche du menu ne fonctionne pas, ou vous en avez défini une mauvaise

Si vous pouvez encore accéder au menu (par exemple avec l'icône de POEFixer près de l'horloge Windows) : ouvrez **Raccourcis**, cliquez sur la touche de **Afficher/Masquer Menu** et appuyez sur Inser.

Sinon, remettez la touche dans le fichier de réglages :

1. Fermez POEFixer.
2. Dans le dossier de POEFixer, ouvrez `Configs\general\config.json` avec le Bloc-notes.
3. Trouvez `"hotkeyMenuToggle"` et remplacez son nombre par `45`. C'est la touche Inser. Laissez la virgule à la fin de la ligne. Si `"hotkeyMenuToggleMod"` en dessous n'est pas à 0, mettez-le à `0` : c'est Ctrl, Maj ou Alt qui doit être tenu en plus.
4. Enregistrez le fichier et lancez POEFixer.

Si vous aviez défini le bouton gauche de la souris : la version actuelle le refuse et revient à Inser au démarrage suivant. Mettez POEFixer à jour si le vôtre est plus ancien.

<a name="hotkey-conditions"></a>

### Raccourcis personnalisés : conditions, combos et macros

Un raccourci personnalisé appuie pour vous sur une touche de votre jeu, par exemple une compétence ou un flacon. La touche que vous y réglez est la touche que POEFixer **presse**, pas une touche que vous pressez pour le démarrer. Il fonctionne tout seul tant que ses conditions sont remplies.

1. Ouvrez **Raccourcis**. Sous **Raccourcis personnalisés**, appuyez sur **Ajouter un groupe**, puis sur le bouton plus du groupe.
2. Réglez la touche de la compétence, par exemple Q.
3. Appuyez sur **Ajouter action** et ajoutez **Répéter**. Il appuie sur la touche encore et encore ; le curseur à côté est le temps entre deux appuis.
4. Appuyez de nouveau sur **Ajouter action** pour chaque condition : **Vie**, **Mana**, **Bouclier d'énergie**, **Charges d'énergie**, **Buff/Debuff** ou **Nombre de monstres**.

**Toutes les conditions doivent-elles être remplies ?** Avec **Répéter** : oui, toutes (ET). Sans **Répéter** : non, chaque condition appuie sur la touche de son côté, une seule suffit donc. Si votre raccourci se déclenche alors qu'une condition n'est pas remplie, il manque **Répéter**. Dans une condition **Buff/Debuff** à plusieurs lignes, **Correspondance** décide : **ALL** (toutes) ou **ANY** (au moins une).

**Boire un flacon quand il est plein.** Réglez la touche que ce flacon a dans le jeu, ajoutez **Répéter** et la condition **Charges de flacon**, puis choisissez **Flacon de vie** ou **Flacon de mana**, et **Plein**. Servez-vous-en pour un flacon à boire chaque fois qu'il atteint son maximum, par exemple Berceau de Sang. **Charges** et **Pourcentage** comparent plutôt avec un nombre de charges ou une part du maximum. La ligne sous la condition indique combien de charges le flacon contient en ce moment. <!-- since 425 -->

Exemple : appuyer sur Q quand le bouclier d'énergie est sous 70 % et qu'un buff manque. Touche Q, **Répéter**, **Bouclier d'énergie** sous 70, et **Buff/Debuff** avec le nom du buff et une coche à **NOT** (non).

**Le nom d'un buff :** c'est le nom interne du jeu, pas celui que vous voyez dans le jeu. Pour le trouver, installez le plugin gratuit Buff Overlay, appuyez sur **Pick** (Choisir) sous **What to watch** (Quoi surveiller) pendant que le buff est sur vous, et copiez le nom. Les noms avec l'ancienne terminaison `_79` fonctionnent toujours.

**Combos.** **Chaîne (Chain)** appuie sur la touche d'un second raccourci après le premier, avec un délai que vous réglez. Ajoutez **Chaîne (Chain)** au premier raccourci et choisissez le second dans la liste. Le **Mode de déclenchement** dit ce qui la lance : La liste se trouve à côté de **Puis appuyer :**. Si un raccourci a plusieurs chaînes, toutes s'exécutent.

| Mode de déclenchement | La seconde touche est pressée après que |
|---|---|
| **Programme seulement** (par défaut) | POEFixer a pressé la première touche |
| **Pression touche utilisateur** | vous avez pressé vous-même la première touche |
| **Les deux** | l'un ou l'autre |

La seconde touche est seulement tapée, pas maintenue. Ce raccourci ne fonctionne plus tout seul, seulement par la chaîne. Une combo du type « maintenir une compétence et relâcher au bon moment » (par exemple un Snipe parfait) ne peut donc pas être faite ainsi, et il n'y a pas de configuration toute prête pour cela.

**Ce que les conditions ne voient pas :**

- Les buffs et débuffs des monstres. **Buff/Debuff** ne regarde que votre propre personnage ; **Nombre de monstres** ne fait que compter les monstres près de vous par rareté.
- Les fenêtres du jeu comme l'écran du Temple ou de l'armée : un raccourci continue d'y agir. Décochez la case de son groupe pendant que vous les utilisez.
- La quantité de Rage. La Rage n'est pas un buff : **Buff/Debuff** n'a donc pas de nom pour elle, et Buff Overlay ne la montre pas dans sa liste. Pour Blood Rage, utilisez **Répéter** et **Nombre de monstres**, comme dans [la section suivante](#hotkey-skill-ready). La touche est alors pressée dès que le jeu permet la compétence, même avec très peu de Rage. <!-- until 428 -->

Deux autres actions : **Maintenir** garde la touche enfoncée pendant un temps réglé, encore et encore ; seule, elle n'attend pas de conditions. **Déplacement souris** déplace le curseur vers un monstre, un coffre, un autel ou une autre cible. Avec elle, toutes les conditions à côté doivent être remplies, et seules les cibles à l'écran sont prises. Pour les coffres, **Tous** prend chaque coffre et **Coffre-fort** tous les types de coffres-forts.

**Focalisation** limite un raccourci aux moments où la fenêtre du jeu est au premier plan, **En jeu** au jeu actif, et **Zone sûre** le désactive dans les villes et les repaires. Les trois sont activés au départ : testez donc sur une carte. Il peut y avoir 30 raccourcis avec jusqu'à 10 actions chacun. La case d'un groupe active ou désactive tout le groupe. Les raccourcis personnalisés ne font rien pendant que le menu est ouvert. **En jeu** retient aussi un raccourci tant que le menu du jeu lui-même est ouvert.

<a name="hotkey-skill-ready"></a>

### Appuyer sur une compétence dès qu'elle est prête

Il n'y a pas de condition « la compétence est prête » : un raccourci ne voit ni le temps de recharge d'une compétence ni sa Gloire (Glory). Vous n'avez pas non plus besoin d'un minuteur. Le jeu n'utilise pas une compétence qui n'est pas prête ; laissez donc le raccourci appuyer souvent, et la compétence part au premier appui dès qu'elle est prête :

1. Définissez la touche de la compétence dans le jeu et ajoutez **Répéter** avec environ 500 ms.
2. Ajoutez **Buff/Debuff** si la compétence vous donne un buff : tapez son nom, cochez **NOT** et décochez **Nombre**. La touche n'est alors pas pressée tant que le buff est sur vous.
3. Ajoutez **Nombre de monstres**, choisissez `>` et 0, pour que rien ne soit pressé sans monstres près de vous.

Avec **Répéter**, toutes les conditions doivent être remplies. Si les appuis gênent, augmentez le temps de **Répéter**.

Exemple, Cri ancestral (Ancestral Cry) : il dépense de la Gloire, que vous gagnez en embrasant des ennemis, donc un minuteur ne lui convient pas. Le nom de son buff est `ancestral_cry`.

<a name="auto-craft"></a>
<a name="9-autocraft"></a>

### AutoCraft : s'arrêter quand l'objet correspond

AutoCraft utilise un type de monnaie, par exemple l'Orbe du chaos, sur un objet encore et encore jusqu'à ce que l'objet ait les modificateurs que vous voulez. Il fonctionne dans la version gratuite. Il fait partie de POE2Fixer ; TradeNode et POE1Fixer ne l'ont pas.

- Il lui faut toujours au moins un modificateur voulu : sans cela, **Lancer le craft** reste désactivé. Vous ne pouvez donc pas l'utiliser seulement pour corrompre des pierres de route, ni pour appliquer une monnaie sur des objets sans chercher quelque chose.
- Un craft utilise une seule monnaie. Il ne passe pas tout seul d'un orbe au suivant.
- La souris ne bouge pas ? C'est normal quand l'objet et la monnaie sont tous deux dans votre inventaire. Regardez l'objet : ses modificateurs changent. La souris ne bouge que pour un craft dans le coffre.

1. Ouvrez **AutoCraft**, activez **Activer AutoCraft** et ouvrez votre inventaire ou votre coffre dans le jeu.
2. Survolez l'objet et appuyez une fois sur Ctrl+Alt. Pour crafter plusieurs objets en une fois, appuyez sur Ctrl+Alt sur chacun ; sur un objet déjà choisi, cela le retire. Fermer la fenêtre de craft vide la liste. Ctrl gauche avec la touche Alt droite (AltGr) ne compte pas.
   Laissez l'objet dans sa case jusqu'à la fin du craft : le programme retient la case et ne suit pas un objet que vous déplacez.
3. Choisissez la monnaie de craft et réglez une **Limite** à son utilisation. Un nouveau modèle s'arrête après 10 ; augmentez le nombre pour un craft plus long. Avec plusieurs objets, la limite vaut pour chaque objet. Un modèle sans monnaie encore, comme un nouveau, prend l'Orbe du chaos quand il y en a un là où le craft prend sa monnaie (**Prendre dans**, votre inventaire par défaut). Chaque craft commence avec la limite entière, et jamais plus que la limite n'est utilisé.
4. Sous **Modificateurs voulus**, tapez une partie du texte d'un modificateur et ajoutez ceux dont vous avez besoin. Chacun demande un palier (« T1+ » signifie ce palier ou un meilleur pour ce type d'objet) ou des valeurs que vous saisissez. Saisissez les valeurs comme le jeu les affiche, par exemple 30 pour 30 de régénération de vie par seconde.
5. Arrangez les conditions, lisez **Le craft se termine quand l'objet a**, puis appuyez sur **Lancer le craft**. Appuyez sur Échap ou Ctrl+Alt pour arrêter.

Un palier qui ne peut pas apparaître sur la base de l'objet est grisé dans la liste : une pierre de route (palier 15), par exemple, n'obtient que T2. Un modificateur que cette base n'obtient jamais, comme l'évasion sur une armure de corps à armure seule, est à la fin de la liste avec une marque.

Tant que la fenêtre de craft est ouverte, chaque objet choisi a un cadre de couleur dans le jeu : bleu clair, il attend ; orange, il est en cours de craft ; vert, il a les modificateurs ; rouge, il a fini sans eux. Un cadre jaune marque seulement l'objet sous votre souris ; il ne veut pas dire que l'objet est choisi.

Avec plusieurs objets, le craft les prend à tour de rôle avec la même monnaie et les mêmes conditions, et passe au suivant quand un objet est fini, atteint sa limite ou ne peut pas obtenir les modificateurs. La liste **Objets** dans la fenêtre de craft montre où en est chacun. Le prochain objet que vous choisissez après un craft commence une nouvelle liste, sans les objets dont le craft a fini.

Les objets peuvent se trouver dans votre inventaire et dans différents onglets du coffre. **Prendre dans** définit d'où vient la monnaie : votre inventaire (par défaut) ou un onglet du coffre. Ouvrez le coffre une fois pour que ses onglets apparaissent dans la liste. Le craft ouvre lui-même les onglets, mais pas les pages à l'intérieur d'un onglet, comme celles d'un onglet de cartes : ouvrez la page avec les objets avant de démarrer. Quand un objet se trouve dans un autre onglet que la monnaie, des piles de la monnaie sont d'abord déplacées dans votre inventaire : gardez-y une case libre. Ce qui reste demeure dans votre inventaire.

Un craft qui travaille dans le coffre utilise votre souris. Gardez le coffre ouvert et la fenêtre du jeu au premier plan, et ne touchez pas à la souris jusqu'à la fin du craft ; une petite bande en haut de l'écran montre la progression. Échap ou Ctrl+Alt l'arrête.

Un craft s'arrête tout seul quand POEFixer a besoin du jeu pour un achat, un passage au coffre ou la connexion. Relancez-le ensuite.

La recherche de modificateurs accepte aussi le texte des modificateurs et les noms d'affixes dans la langue de votre jeu ; la liste affiche alors les modificateurs dans cette langue, avec le texte anglais dans l'infobulle. Les modificateurs hybrides, qui donnent plusieurs statistiques à la fois, sont dans la même liste.

<a name="auto-craft-conditions"></a>

### AutoCraft : combiner les conditions

Comment les modificateurs que vous ajoutez fonctionnent ensemble :

- **OU** : des entrées séparées sont des alternatives. N'importe laquelle termine le craft.
- **ET** : faites glisser un modificateur sur un autre pour les lier en un ensemble. L'objet doit avoir tous les modificateurs de l'ensemble. Un ensemble peut en contenir plus de deux.
- **ET L'UN DE** : un modificateur qui doit venir avec n'importe lequel des modificateurs d'un ensemble. Faites-le glisser sur la bande en pointillés sous l'ensemble. Il peut être associé à plusieurs ensembles.

Cliquez sur une étiquette pour la modifier ; **Annuler** défait votre dernier changement. Le bouton crayon change le palier ou les valeurs d'un modificateur.

Par exemple, liez Vie et Résistance au feu en un ensemble, puis associez Esprit à cet ensemble. Le craft se termine sur Vie avec Résistance au feu, sur Esprit avec Vie, ou sur Esprit avec Résistance au feu.

**Le craft se termine quand l'objet a** liste toutes les variantes qui terminent le craft. Quand une variante ne peut jamais se produire sur cet objet avec cette monnaie, la liste dit pourquoi : par exemple, un Orbe du chaos remplace un modificateur par un autre, donc un objet à un seul modificateur n'en a jamais deux. Quand aucune variante n'est possible, **Lancer le craft** est désactivé ; avec plusieurs objets, le craft passe par-dessus un tel objet.

Les modèles faits dans les versions précédentes sont convertis. Celui qui ne peut pas être converti exactement s'ouvre avec ses modificateurs désactivés et un avis : vérifiez-les et réactivez ce qu'il vous faut.

<a name="auto-craft-settings"></a>

### AutoCraft : vitesse, modèles et historique

**Paramètres** :

- **Vitesse de clic** (-10 à +10) : 0 correspond à environ une demi-seconde par clic, +10 à environ 50 ms, -10 à environ 3 secondes. Baissez-la si des clics sont ratés.
- **Délai de reroll (ms)** (800 par défaut) : combien de temps attendre les nouveaux modificateurs. Laissez 800 ; cela convient à la plupart des connexions et il n'y a pas d'autre valeur idéale. Ne l'augmentez que si AutoCraft clique à nouveau avant que le jeu les affiche. Une valeur plus basse ne rend pas le craft plus rapide : il continue dès que les modificateurs ont changé.
- **Limite par défaut** (10 par défaut) : la **Limite** avec laquelle un nouveau modèle commence.
- **Reprendre l'objet monétaire quand il est épuisé sur le curseur** : activé, le craft reprend la même monnaie dans votre inventaire et continue.

Les **Modèles** gardent les configurations répétées. Cochez des modèles et appuyez sur **Copier dans le presse-papiers** ou **Enregistrer le fichier** pour les partager. Pour en importer, choisissez la source, appuyez sur **Afficher les modèles**, cochez ceux que vous voulez et appuyez sur **Importer la sélection**. Rien de ce que vous avez n'est remplacé.

**Historique** montre vos 1000 derniers crafts terminés, la monnaie qu'ils ont utilisée et la quantité moyenne dépensée par réussite. **Effacer l’historique** le vide.

<a name="auto-craft-problems"></a>

### AutoCraft ne démarre pas ou s'arrête trop tôt

| Ce que vous voyez | Quoi faire |
|---|---|
| Ctrl+Alt n'ouvre rien | Activez **Activer AutoCraft**, ouvrez votre inventaire ou votre coffre dans le jeu et survolez l'objet. |
| La souris ne bouge pas | Normal quand l'objet et la monnaie sont dans l'inventaire. Regardez si les modificateurs de l'objet changent. |
| **L'objet n'est plus à sa place. Sélectionnez-le à nouveau avec Ctrl+Alt.** Dans le journal : Target item not found | L'objet n'est plus dans la case où vous l'avez choisi, ou le programme ne peut pas l'y lire ; un cadre rouge marque cette case. Mettez l'objet dans une case libre, même s'il est accroché au curseur de la souris, et laissez-le là. Fermez la fenêtre de craft, ce qui efface l'ancien choix. Survolez ensuite l'objet et appuyez une fois sur Ctrl+Alt : un deuxième appui le retire. À côté de son nom, en haut de la fenêtre, vous devez voir sa rareté et son niveau d'objet. |
| La recherche ne trouve aucun modificateur | Écrivez le modificateur en anglais ou dans la langue de votre jeu, et seulement une partie. Vérifiez **Langue du jeu** dans **Paramètres → Paramètres**. |
| **Lancer le craft** reste désactivé : **Ajoutez au moins un modificateur.** | AutoCraft a besoin de quelque chose à chercher. Il ne peut pas utiliser une monnaie sans modificateur voulu. |
| La monnaie est épuisée | La monnaie doit se trouver là où **Prendre dans** l'indique : dans votre inventaire par défaut, pas dans le coffre. Mettez-en davantage ou choisissez l'onglet du coffre. |
| Limite atteinte, rien trouvé | Augmentez la **Limite** et relancez. |
| Les modificateurs de l'objet ne changent pas | Cette monnaie ne peut pas être utilisée sur cet objet, ou un clic a été raté. Baissez la **Vitesse de clic** et augmentez le **Délai de reroll (ms)**. |
| On ne peut pas appuyer sur **Lancer le craft** | Lisez **Le craft se termine quand l'objet a** : la liste dit pourquoi les modificateurs ne peuvent pas se réunir sur cet objet. |
| Il s'arrête sur un modificateur que vous ne vouliez pas | Des entrées séparées sont des alternatives : n'importe laquelle termine le craft. Liez les modificateurs avec [ET](#auto-craft-conditions). |
| Le coffre est fermé | Ouvrez le coffre dans le jeu et relancez. |
| Le craft s'est arrêté parce que le programme avait besoin du jeu pour un achat ou une autre action automatique | Relancez-le quand c'est terminé. |
| **Lancer le craft** reste désactivé : le programme achète ou déplace des objets dans le jeu | Attendez que ce soit terminé. |

Essayez d'abord de nouvelles conditions sur un objet bon marché.

<a name="not-available"></a>

### Ce que POE2Fixer ne sait pas faire

Les clients cherchent souvent ces fonctions. Elles n'existent pas, ni dans la version gratuite ni dans la version payante, ni comme plugin du Gestionnaire de plugins :

- un bot qui nettoie les cartes, joue la campagne ou combat les boss tout seul. [Follow Bot](#follow-bot) ne fait que suivre un autre joueur ;
- une aide pour l'écran de l'armée ;
- un avertissement quand un membre du groupe est trop loin ;
- un appui sur une touche au moment parfait d'une compétence comme Snipe ;
- une seule manette pour deux personnages ;
- d'autres noms pour les cartes de l'Atlas, ou une couleur de barre de vie pour un monstre précis.

Les plugins d'autres auteurs en font peut-être davantage : voir [Plugins d'autres auteurs](#plugins-from-github). Les idées sont les bienvenues dans le salon Discord pour les rapports de bogues et les idées.

<a name="camera-zoom"></a>

### Dézoomer la caméra

| Où | Comment | Clé nécessaire |
|---|---|---|
| Plugin Get Back My Zoom | Installez-le dans le Gestionnaire de plugins et cochez le zoom dans son onglet. Puis utilisez la molette de la souris. Fonctionne dans le jeu en cours | non |
| **Smoother** | Cochez **Déverrouillage Zoom**, réglez **Distance Caméra :**, fermez le jeu et appuyez sur **Appliquer les patchs sélectionnés** | non |
| **Radar → Paramètres Généraux** | Cochez **Zoom en jeu** et réglez le facteur. Fonctionne dans le jeu en cours | oui |

N'en utilisez qu'un à la fois. Plus la caméra est loin, plus vos FPS sont bas. Si le zoom ne fait rien juste après une mise à jour du jeu, attendez la mise à jour de POEFixer ou du plugin. Aucun des trois n'est garanti sans danger pour votre compte : utilisez-les à vos risques et périls. Le zoom de l'Atlas est un réglage différent : [Atlas → Avancé](#atlas-advanced).

<a name="smoother-or-visuals"></a>

### Smoother ou Affichage : lequel utiliser

Les deux changent l'apparence du jeu, et les deux fonctionnent dans la version gratuite.

| | **Smoother** | **Affichage** |
|---|---|---|
| Comment ça marche | Modifie les fichiers du jeu avant que vous le lanciez. Ensuite, POEFixer n'a même pas besoin de fonctionner | Fonctionne dans le jeu en cours tant que POEFixer tourne. Les fichiers du jeu restent tels quels |
| Changer quelque chose | Fermer le jeu, appliquer le patch, lancer le jeu | Cocher une case : vous le voyez tout de suite |
| Après une mise à jour du jeu | Réappliquer les patchs | Peut être indisponible tant que POEFixer ne prend pas en charge la nouvelle version du jeu |
| Idéal pour | Plus de FPS | Essayer des choses, masquer des effets précis, changer pendant que vous jouez |

**Plus de FPS :** utilisez Smoother. Il enlève davantage et épargne plus de travail à votre PC.

**Les deux ensemble : oui.** C'est possible et cela peut aider encore. N'activez pas la même chose dans les deux (par exemple le brouillard de Delirium) : cela n'apporte rien de plus.

**Les FPS ont empiré après Smoother ?** Regardez d'abord **Déverrouillage Zoom** : une caméra très éloignée a beaucoup plus à dessiner. Baissez **Distance Caméra :** ou retirez ce patch : appuyez sur **Annuler les changements**, puis réappliquez les autres.

<a name="smoother"></a>
<a name="8-smoother"></a>

### Smoother : patcher les fichiers du jeu

Smoother modifie des fichiers du jeu installé, par exemple pour supprimer des effets et gagner des FPS. Il fonctionne dans la version gratuite. Les pages d'**Affichage** ne touchent pas aux fichiers ([la différence](#smoother-or-visuals)). Le programme n'affiche ici aucun avertissement concernant votre compte. Cela n'est pas une promesse que des fichiers modifiés sont sans danger : utilisez les patchs à vos risques et périls.

Pour appliquer des patchs :

1. Fermez le jeu.
2. Ouvrez **Smoother**. Sous **Chemin fichier GGPK / Jeu :**, appuyez sur **Sélectionner fichier...** et choisissez le fichier du jeu. Pour Steam, c'est `Bundles2\_.index.bin` dans le dossier du jeu ; pour le client autonome, c'est `Content.ggpk`.
3. Quand le programme le demande, vous pouvez appuyer sur **Charger Données** : cela charge la liste des compétences pour **Filtrer Sorts**. Les autres patchs marchent sans elle.
4. Cochez les patchs. Survolez-en un pour lire ce qu'il fait. Commencez par quelques-uns.
5. Appuyez sur **Appliquer les patchs sélectionnés** et attendez **Patch réussi**. Puis lancez le jeu. Si rien n'est choisi pour un patch coché, le résultat dit qu'il a été laissé de côté.

![Onglet Smoother avec la liste des patchs](https://i.imgur.com/SOmlD4a.png)

| Patch | Ce qu'il fait |
|---|---|
| **Coloration des Mods** | Colore les modificateurs selon votre liste (**Personnaliser Couleurs**) |
| **Déverrouillage Zoom** | Permet à la caméra de s'éloigner davantage (**Distance Caméra :**) |
| **Révélation Carte** | Supprime le brouillard de guerre de la minimap ; **Couleurs...** change ses couleurs |
| **Suppression Effets (Epk)**, **Filtrer Effets Compétences** | Supprime des fichiers d'effets, ou seulement les effets des compétences choisies dans **Filtrer Sorts** |
| **Supprimer Brouillard Atlas**, **Supprimer Brouillard**, **Suppr. Brouillard Delirium**, **Supprimer Pluie**, **Supprimer Nuages**, **Suppr. Particules Env.** | Supprime ce brouillard, cette météo ou cette poussière |
| **Supprimer Ombres**, **Supprimer Éclairage** | Désactive les ombres, ou rend la lumière plate |
| **Désactiver Monde 3D (Écran Noir)** | N'affiche que l'interface ; les options sont sous **Écran Noir** |
| **Afficher la barre de vie** | Les barres de vie des monstres sont toujours visibles |

**Supprimer l'effet d'une seule compétence, par exemple une tornade :** appuyez sur **Filtrer Sorts**, cherchez la compétence par son nom dans la langue de votre jeu et cochez-la. Fermez cette fenêtre avec la croix, cochez le patch **Filtrer Effets Compétences** et appuyez sur **Appliquer les patchs sélectionnés**. Le sol en feu et les autres effets qui n'appartiennent à aucune compétence ne sont pas dans cette liste : utilisez [Masquer les effets](#burning-ground). **Afficher les MTX** montre aussi dans la liste les variantes de la boutique.

**Écran noir, mais l'interface a disparu aussi ?** Appuyez sur **Écran Noir** et décochez `.dds` : ce sont les images de l'interface. Décochez `.wav` et `.ogg` pour garder le son. Puis appuyez sur **Annuler les changements** et réappliquez.

Pour tout annuler, fermez le jeu et appuyez sur **Annuler les changements**. Cela remet la sauvegarde faite avant le premier patch. Cela supprime aussi les textes de modificateurs que vous avez édités sous **Personnaliser Couleurs**.

**Annuler les changements** refuse une sauvegarde endommagée, qui contient elle-même des patchs ou qui vient d'une autre version du jeu. La fenêtre dit de quel cas il s'agit, et les fichiers du jeu restent tels quels. Réparez le jeu dans Steam ou son lanceur, puis appuyez sur **Effacer la sauvegarde**.

Pour retirer un seul patch, décocher sa case ne suffit pas : il reste dans les fichiers du jeu. Appuyez sur **Annuler les changements**, cochez uniquement les patchs que vous voulez et appuyez à nouveau sur **Appliquer les patchs sélectionnés**.

Faites attention avec **Effacer la sauvegarde** : ce bouton supprime la sauvegarde, et **Annuler les changements** n'a ensuite plus rien à restaurer. Une nouvelle sauvegarde n'est faite qu'à partir de fichiers du jeu sans patchs. Si les vôtres sont patchés, laissez d'abord Steam ou le lanceur réparer le jeu.

Après une mise à jour du jeu, laissez le lanceur ou Steam la terminer, puis réappliquez vos patchs. Le programme fait tout seul une nouvelle sauvegarde : vous n'avez pas besoin de **Effacer la sauvegarde** pour cela. Si le jeu ne démarre pas après le patch, appuyez sur **Annuler les changements**, ou laissez le lanceur ou Steam réparer les fichiers du jeu.

<a name="smoother-problems"></a>

### Smoother : le patch échoue, se bloque ou ne change rien

Fermez d'abord complètement le jeu, puis relancez le patch. C'est le remède habituel : le jeu garde ses fichiers verrouillés tant qu'il tourne. Si la fenêtre affiche une raison, **Copier le journal** la copie pour le support.

- Il se bloque au moment de la sauvegarde : fermez le jeu (regardez aussi dans le Gestionnaire des tâches), redémarrez le PC si nécessaire et relancez le patch. La sauvegarde elle-même est petite et ne prend qu'un instant : n'attendez donc pas longtemps.
- `Cannot find bundle` : le jeu est encore ouvert. Fermez-le et réappliquez.
- `Read range out of bounds` : les fichiers du jeu sont endommagés ou ne vont pas ensemble. Laissez Steam ou le lanceur réparer le jeu, appuyez sur **Effacer la sauvegarde**, puis **Charger Données** et réappliquez.
- Windows ne laisse pas POEFixer écrire dans le dossier du jeu : l'antivirus protège peut-être ce dossier. Autorisez-y POEFixer.
- Le disque est presque plein : gardez environ 200 Mo libres sur le disque du jeu. Si l'application des patchs échoue ou est interrompue, le jeu reste tel qu'il était.
- Le message `Invalid GGPK file: first record is not GGPKRecord` signifie que le fichier choisi n'est pas le `Content.ggpk` du jeu, ou que le fichier est endommagé. Choisissez le bon fichier. Si c'est le bon, laissez le lanceur réparer le jeu.
- Le patch a réussi mais le jeu a le même aspect : vérifiez sous **Chemin fichier GGPK / Jeu :** qu'il s'agit du fichier du jeu que vous lancez. Les PC avec le jeu Steam et le jeu autonome, ou avec les deux Path of Exile, en ont plusieurs.

<a name="launcher"></a>
<a name="15-launcher-limited-user"></a>

### Utilisateur limité : lancer le jeu sous un autre utilisateur Windows

Nous le recommandons si vous utilisez POEFixer sans échanges, par exemple pour le radar, l'Atlas ou AutoPot : le jeu tourne alors sous un utilisateur Windows séparé et ne peut pas analyser vos autres programmes. C'est une précaution supplémentaire, pas une promesse, et cela n'aide pas contre un bannissement pour échanges automatiques. Un utilisateur Windows est différent de votre compte Path of Exile.

1. Ouvrez **Utilisateur limité** dans la rangée du haut. La page s'intitule **Utilisateur Limité**.
2. Sous **Sélectionner Utilisateur**, choisissez un utilisateur Windows, ou appuyez sur **Créer Nouveau** et définissez son nom et son mot de passe.
3. Sous **Chemin du Jeu:**, sélectionnez l'exécutable du jeu. Pour une installation Steam, sélectionnez steam.exe.
4. Appuyez sur **Lancer le Jeu**.

Pendant que Windows crée ou supprime un utilisateur, lit la liste ou lance le jeu, la page affiche une ligne à ce sujet et ses boutons attendent ; le reste de POEFixer continue de fonctionner. Le premier démarrage d'un nouvel utilisateur peut prendre une minute ou plus, le temps que Windows prépare son profil.

Si la création d'un utilisateur ou le lancement du jeu échoue, la fenêtre dit pourquoi et que faire. C'est souvent l'un de ces cas : le jeu est dans un dossier personnel comme Bureau ou Documents, que le nouvel utilisateur ne peut pas ouvrir ; le mot de passe ne respecte pas les règles de Windows ; ou POEFixer est sur un disque qui n'est pas en NTFS.

**Supprimer** retire l'utilisateur sélectionné. **Gérer Tout** liste les utilisateurs Windows de ce PC, et **Supprimer** à cet endroit supprime définitivement le compte Windows, avec tous ses fichiers. Ne supprimez pas un utilisateur que vous ne connaissez pas.

<a name="plugins"></a>
<a name="18-plugins"></a>

## Plugins

Les plugins ajoutent des outils facultatifs à POEFixer. Vous les installez, les mettez à jour et les supprimez dans **Plugins → Gestionnaire de plugins**, le premier onglet sous **Plugins**. Chaque plugin installé a son propre onglet à côté.

**Tous les plugins du Gestionnaire de plugins sont gratuits.** Ils fonctionnent dans la version gratuite, sans clé, et il n'y a rien à acheter pour eux. Vous n'avez besoin d'aucun d'eux pour utiliser POEFixer : n'installez que ceux que vous voulez.

Vous cherchez un ancien plugin ? La fenêtre Runeshape fait partie de [Ninja Pricer](#ninja-pricer). Le comptage des monstres tués et du Hiveblood fait partie de [Farm Counter](#farm-counter). L'assistant Expedition et le guide de campagne ne sont pas des plugins : ils sont dans l'onglet **Radar**.

<a name="plugin-manager"></a>

### Installer et mettre à jour les plugins

1. Ouvrez **Plugins → Gestionnaire de plugins**.
2. Dans **Disponibles**, appuyez sur **Installer** à côté du plugin voulu. Il est téléchargé, vérifié et activé.
3. Ouvrez l'onglet du plugin et choisissez ce qu'il affiche. **Activé** en haut de l'onglet active ou désactive le plugin.

Pour trouver un plugin, tapez une partie de son nom ou de sa description dans le champ de recherche au-dessus de **Installés**. **Installés** et **Disponibles** ne montrent alors que les plugins correspondants ; le bouton × à la fin du champ les affiche à nouveau tous.

Les plugins affichent leur texte dans la langue du programme que vous choisissez dans **Paramètres → Paramètres**.

Quand des mises à jour existent, **Mises à jour** en haut du Gestionnaire de plugins en indique le nombre. Appuyez sur **Tout mettre à jour** pour installer toutes les mises à jour, ou sur **Mettre à jour** à côté d'un plugin dans **Installés**. Dans l'onglet d'un plugin, sa version est affichée à droite de **Activé** ; quand une version plus récente existe, le bouton **Mettre à jour vers v…** apparaît à cet endroit.

Une mise à jour recharge le plugin sur place. Ses réglages et son état activé/désactivé sont conservés. **Supprimer** désactive un plugin et supprime son dossier, réglages compris. Si une mise à jour échoue, la version que vous avez continue de fonctionner. **Supprimer** marche aussi pour un plugin qui ne s'est pas chargé.

**Vérifier maintenant** cherche les mises à jour tout de suite. Sous **Paramètres** dans le Gestionnaire de plugins, choisissez si POEFixer vérifie au démarrage, à quelle fréquence il vérifie pendant qu'il tourne et si les mises à jour sont installées automatiquement.

Chaque vérification, téléchargement, installation et erreur du Gestionnaire de plugins est écrit dans les **Journaux Système**, sur des lignes commençant par `[Plugins]`.

Pour changer l'ordre des onglets de plugins, faites glisser un plugin dans **Installés** par la poignée à gauche de son nom et déposez-le où il doit aller : les onglets suivent la liste. Cliquez sur le nom d'un plugin pour ouvrir sa page sur GitHub.

<a name="plugin-problems"></a>

### Quand un plugin est en pause, arrêté ou non chargé

Si un plugin pose un problème, POEFixer l'arrête, et une ligne sous le nom du plugin, dans son onglet et dans **Installés**, dit pourquoi et quoi faire. Votre choix d'utiliser le plugin est conservé dans tous les cas :

- Il ralentit l'overlay : il se met en pause pendant 30 secondes puis redémarre tout seul ; ses réglages restent disponibles. Après trois pauses en 10 minutes, il reste désactivé jusqu'à ce que vous appuyiez sur **Réactiver** dans son onglet ou redémarriez POEFixer. Désactivez les options du plugin dont vous n'avez pas besoin.
- POEFixer s'est fermé pendant le chargement du plugin : le plugin est ignoré au démarrage suivant. Installez sa mise à jour si le Gestionnaire de plugins en propose une (un plugin mis à jour se charge tout seul). Si POEFixer s'est fermé pour une autre raison, appuyez sur **Charger à nouveau**.
- Il a fait planter ou figer POEFixer : la première fois, vous ne voyez qu'un avis. Si cela se reproduit dans les 7 jours, POEFixer démarre sans le plugin : mettez-le à jour, ou appuyez sur **Réactiver** pour le démarrer maintenant. Si vous aviez désactivé le plugin, vous ne voyez aucun avis, et il affiche **Charger à nouveau** à la place : le plugin se charge et reste désactivé.
- Il a été fait pour une autre interface de plugins : il n'est pas chargé. Mettez-le à jour dans le Gestionnaire de plugins ; la mise à jour se charge au démarrage suivant.
- Une mise à jour demande un redémarrage : redémarrez POEFixer pour utiliser la nouvelle version.

Si le problème revient sans cesse et qu'il n'y a pas de mise à jour, prévenez l'auteur du plugin ou désactivez le plugin dans son onglet.

<a name="plugins-364"></a>

### Après la mise à jour vers POEFixer 364

Les versions de plugins faites pour d'anciennes versions de POEFixer ne sont plus chargées. Leurs onglets affichent **Obsolète**, et le Gestionnaire de plugins les marque **À mettre à jour**. Appuyez une fois sur **Tout mettre à jour** dans le Gestionnaire de plugins. Les réglages de vos plugins sont conservés.

<a name="plugins-from-github"></a>

### Plugins d'autres auteurs

1. Ouvrez **Plugins → Gestionnaire de plugins → Ajouter depuis GitHub**.
2. Collez l'adresse du dépôt GitHub de l'auteur et appuyez sur **Ajouter**.

Le plugin est installé et ses mises à jour sont vérifiées avec les autres. Le dépôt apparaît dans **Vos sources**. POEFixer ne vérifie pas les plugins d'autres auteurs : n'ajoutez que des plugins d'auteurs en qui vous avez confiance.

<a name="farm-counter"></a>

### Farm Counter : suivre votre farm

Farm Counter montre le butin des cartes et des sessions, sa valeur estimée, les monstres tués, l'or et l'XP.

- Utilisez **Statistics** (Statistiques) pour revoir les runs et les sessions, avec les modificateurs de carte et le butin.
- Choisissez **Visible item rows** (Lignes d'objets visibles) pour raccourcir la liste à l'écran. Les piles les plus précieuses apparaissent en premier ; les lignes masquées comptent toujours dans les totaux et l'historique.
- Ajoutez un prix personnalisé pour un objet qui n'a pas d'estimation utile.
- Activez l'affichage compact de l'XP pour voir le niveau, l'XP par heure et l'XP de la carte actuelle.
- **Reset XP measurement** (Réinitialiser la mesure de l'XP) redémarre la mesure de l'XP par heure. Elle conserve l'XP de la carte actuelle, le butin et l'historique de farm.
- `--` à la place d'un montant veut dire qu'il n'y a pas encore de données de prix.

![Onglet des réglages de Farm Counter](https://i.imgur.com/s2aMu84.png)

Les pénalités de mort réduisent l'XP nette. Les chronomètres se mettent en pause avec le menu de pause du jeu en solo, et le temps de farm actif se met en pause après un séjour dans le repaire. Revenir dans la même carte poursuit son run.

Les objets que vous déplacez entre le sac et un coffre, le vôtre ou celui de la guilde, ne comptent pas comme butin, dans un sens comme dans l'autre, même quand le coffre se trouve dans la zone, comme dans The Burning Monolith (Le Monolithe ardent) ou le Simulacre. Les Vaal Ruins (Ruines vaal) devant le Temple d'Atziri et le Monastery of the Keepers (Monastère des Gardiens) ne comptent pas comme des cartes. Il faut la version 1.1.3 du plugin ou une version plus récente.

La fenêtre montre aussi votre Hiveblood et vos [cristaux du Temple](#farm-counter-crystals). Les deux sont activés dès l'installation ; leurs options se trouvent dans les onglets du plugin lui-même, **Hiveblood** (Sang de Ruchené) et **Atziri**.

<a name="farm-counter-crystals"></a>

### Farm Counter : combien de cristaux du Temple vous avez

Le plugin gratuit Farm Counter montre combien de cristaux vous avez pour le Temple vaal. Le jeu les appelle Energised Crystals (Cristaux énergisés), et vous les obtenez avec les Vaal Beacons (balises vaal). Le plugin les appelle **Atziri Beacons** (Balises d'Atziri).

1. Ouvrez **Plugins → Gestionnaire de plugins** et appuyez sur **Installer** à côté de Farm Counter. Le compteur est activé dès l'installation.
2. Allez dans une carte et regardez la fenêtre du compteur, placée au départ près du coin supérieur gauche. La ligne avec la gemme orange indique vos cristaux. « 17 / 60 (+2) » veut dire que vous en avez 17 et que vous en avez obtenu 2 dans cette carte.

Le plugin cherche ce nombre dans les cartes, pas dans une ville ni dans un repaire : il peut donc y manquer. Dans une carte, la ligne peut mettre environ une demi-minute à apparaître. La fenêtre se cache tant que votre souris est dessus.

**Vous ne voyez pas la ligne ?** Ouvrez **Plugins**, puis l'onglet Farm Counter. **Activé** en haut de l'onglet doit être coché. Vérifiez ensuite :

- **Settings** (Paramètres) : **Show the counter window** (Afficher la fenêtre du compteur) est coché.
- **Atziri** : **Show Atziri Beacons overlay** (Afficher l'overlay des balises d'Atziri) est coché et **Show as separate window** (Afficher dans une fenêtre séparée) ne l'est pas. La fenêtre séparée n'est qu'une barre sans le nombre.
- **Atziri**, sous **Live** (En direct), pendant que vous êtes dans une carte : « Current: 17 / 60 » (Actuel : 17 / 60) veut dire que cela fonctionne. « Beacon counter not visible yet » (Compteur de balises pas encore visible) veut dire que le nombre n'est pas encore trouvé. Chargez une Vaal Beacon et attendez une demi-minute ; cela peut aider. Si le texte ne change pas pendant que vous êtes dans une carte, envoyez au support une capture d'écran de l'onglet **Atziri**.

<a name="farm-counter-beacon-sound"></a>

### Farm Counter : activer ou couper le son après une Vaal Beacon

Le petit bip que vous entendez sur une carte après avoir terminé une Vaal Beacon (balise vaal) vient du plugin Farm Counter, pas du jeu. Il retentit chaque fois que votre compteur de balises d'Atziri augmente.

À partir de la version 1.1.6 du plugin, le son est désactivé à l'installation. La mise à jour ne change pas votre réglage : si le son était activé, il le reste jusqu'à ce que vous le coupiez.

1. Ouvrez **Plugins**, puis l'onglet Farm Counter.
2. Dans cet onglet, ouvrez **Atziri**.
3. Décochez la case **Sound on beacon gain** (Son lors d'un gain de balise) pour couper le son, ou cochez-la pour l'activer.

Pour garder le son mais le rendre moins fort, laissez la case cochée et baissez **Volume** juste en dessous ; **Test** (Tester) joue le son. Les deux n'apparaissent que lorsque la case est cochée. Le compteur de balises fonctionne de la même façon sans le son.

<a name="ninja-pricer"></a>

### Ninja Pricer : voir les prix estimés

Les prix dans le jeu viennent de ce plugin gratuit. Sans lui, vous n'en voyez aucun.

1. Ouvrez **Plugins → Gestionnaire de plugins** et appuyez sur **Installer** à côté de Ninja Pricer.
2. Dans son onglet, ouvrez **Overlay Toggles** (Overlays) et cochez où les prix doivent s'afficher : **Show prices on dropped items** (Afficher les prix sur les objets au sol), **Show prices in inventory** (Afficher les prix dans l'inventaire), **Show prices in stash** (Afficher les prix dans la réserve), **Ritual** (Rituel), **NPC shops** (Boutiques des PNJ), **Reward chests** (Coffres de récompense), **Runeshape**.
3. Choisissez votre ligue dans **Paramètres → Paramètres → Prix**.

**Un objet n'a pas de prix :**

- Le prix minimal de **Display Settings** (Affichage) masque les objets bon marché. Mettez-le à **0** pour tout voir.
- Seuls les objets que la source de prix répertorie ont un prix : la monnaie et les matériaux similaires, les uniques, les gemmes non taillées et les gemmes de soutien de lignée. Les gemmes de compétence ordinaires et les objets rares avec leurs propres modificateurs n'en ont pas.
- Les récompenses uniques du Rituel ont désormais des prix. Si les vôtres n'affichent rien, mettez POEFixer à jour et appuyez sur **Tout mettre à jour** dans le Gestionnaire de plugins.

**Impossible :** un total pour tout l'inventaire ou le coffre. Le plugin chiffre chaque objet séparément.

Une fenêtre Runeshape distincte compare les récompenses à côté du jeu. **Runeshape window** (Fenêtre Runeshape) dans **Overlay Toggles** l'active ou la désactive. Dans une zone sans Runeshapes, elle n'a rien à montrer.

Un coffre de récompense est un coffre qui ouvre une fenêtre d'objets, comme War Spoils, où vous en prenez un. Les prix y nécessitent POEFixer 415 ou plus récent et Ninja Pricer 1.1.0 ou plus récent ; activez-les avec **Reward chests** dans l'onglet **Overlay Toggles** du plugin.

Choisissez une devise d'affichage et une valeur minimale pour réduire l'encombrement. Le minimum s'applique à la valeur de la pile ou de la récompense entière. Chaque devise d'affichage a son propre minimum ; **0** désactive ce minimum.

La monnaie que vous utilisez pour l'affichage n'a pas d'étiquette de prix sur ses propres objets. Par exemple, choisir Divine masque les étiquettes sur les Orbes divins.

Les prix sont des estimations. Vérifiez l'objet et les annonces actuelles avant de prendre une décision coûteuse.

<a name="foretold-rewards"></a>

### Foretold Rewards : planifier le Rite of the Nameless

1. Installez le plugin. **Show window** (Afficher la fenêtre) dans son onglet est activé au départ. Si vous avez fermé la fenêtre, cochez-le à nouveau : le plugin s'en souvient.
2. Dans le jeu, ouvrez l'Atlas et appliquez la Head of the King, pour que la ligne violette du Rite soit affichée. La fenêtre n'apparaît qu'alors.
3. Appuyez sur **Find best path** (Trouver le meilleur chemin) pour voir les 100 itinéraires les plus précieux, le meilleur en premier. Ou survolez une carte et appuyez sur Ctrl+Alt pour en faire le départ de l'itinéraire ; Échap la libère.
4. Pour chercher une récompense précise, tapez son nom dans le champ de recherche et appuyez sur **Search** (Rechercher).
5. Choisissez les cartes dans le jeu dans l'ordre de l'itinéraire. Le plugin ne les choisit pas pour vous.

**Il ne trouve aucun itinéraire, ou le bouton ne fait rien :** attendez qu'il dise que les prix sont chargés, faites défiler un peu l'Atlas de tous les côtés pour que le jeu le charge, et appuyez de nouveau sur **Find best path**. Sur la page **Exclusions**, regardez si vous avez exclu des cartes ou des biomes. Si vous aviez fait d'une carte le départ avec Ctrl+Alt, libérez-la avec Échap.

**Pourquoi seulement 100 itinéraires ?** **Find best path** vérifie chaque itinéraire qu'il peut construire sur la partie chargée de l'Atlas, puis affiche les 100 plus précieux. D'après les estimations du plugin, aucun itinéraire laissé de côté ne vaut plus que le dernier de la liste. Aucun réglage ne change ce nombre de 100. **Search** fonctionne autrement : il liste les itinéraires qui ont la récompense que vous avez tapée, pas seulement les 100 meilleurs, et peut donc en montrer plus. Utilisez-le aussi pour les récompenses sans prix, comme « +25% Tribute » (Tribut +25%) : elles comptent pour 0 dans **Find best path**.

**Masquer les itinéraires peu rentables :** il n'y a pas de réglage de valeur minimale. Les itinéraires vont du meilleur au pire : les moins rentables sont donc à la fin.

Un itinéraire ne contient que des cartes que le jeu vous laisse choisir. Si le plugin affiche un nombre avec « branch(es) stop at the edge of the loaded atlas » (branches s'arrêtent au bord de l'atlas chargé), dézoomez et planifiez à nouveau. Ce sont des chemins coupés : moins il y en a, mieux c'est. Les valeurs sont des estimations ; un unique très rare a une valeur de substitution. Le plugin ne planifie pas le premier Rite d'un personnage. Si des branches s'arrêtent encore au bord avec l'atlas entièrement dézoomé, elles mènent à des cartes au-delà de la partie explorée, qui ne peuvent pas être sur un itinéraire.

<a name="ritual-helper"></a>

### Ritual Helper : différer les récompenses voulues

1. Dans l'onglet du plugin, cochez les objets voulus, ou réglez une **Minimum value** (Valeur minimale) pour que les récompenses chères soient choisies d'elles-mêmes.
2. Dans le jeu, ouvrez la fenêtre Favours (faveurs). Les récompenses choisies reçoivent un cadre.
3. Fermez le menu POEFixer et appuyez sur le bouton DEFER (DIFFÉRER) de la fenêtre.

**Un raccourci au lieu du bouton : oui.** Réglez **Defer hotkey** (Raccourci) sous **Clicking** (Clics) dans l'onglet du plugin, par exemple une touche de fonction ou un bouton latéral de la souris. Il fonctionne tant que la fenêtre Favours est ouverte. Si vous ne voyez pas ce réglage, mettez le plugin à jour.

**Le bouton ne fonctionne qu'au deuxième appui, ou le plugin dit que le mode différé (defer) est désactivé ou que le jeu a perdu le focus :** c'était un défaut d'anciennes versions, corrigé depuis la 1.6.7. Appuyez sur **Tout mettre à jour** dans le Gestionnaire de plugins.

**Le sablier n'a pas été trouvé :** mettez d'abord le plugin à jour. Si le message reste, activez le mode différé (defer) à la main dans le jeu, puis appuyez sur DEFER ou sur votre raccourci.

**Le plugin dit que rien ou seulement une partie a été différée :** le jeu a refusé les autres récompenses. Vous n'avez pas assez de Tribut, la limite d'objets différés est atteinte, ou un objet est trop bon marché pour être différé encore une fois. Quand le Tribut manque, les récompenses les plus chères sont différées en premier.

Il s'arrête quand vous faites un clic droit, appuyez sur Échap, déplacez la souris, ouvrez le menu POEFixer ou quand le jeu perd le focus.

<a name="plugin-list"></a>

### Plugins disponibles

Ils sont tous gratuits.

| Plugin | À quoi il aide |
|---|---|
| Amanamu Void Alert | Marque les monstres des abysses d'Amanamu (Lightless Well) avec un anneau, une étiquette et une flèche au bord de l'écran ; la couleur montre si le monstre est encore dans son nuage du vide |
| Auto My Aim | Déplace le curseur sur le meilleur monstre près de vous pendant que vous maintenez une touche ou après une bascule, pour que les compétences le visent ; tient compte de la ligne de vue, de la rareté et d'une priorité selon la vie. Il ne fait que viser : c'est toujours vous qui pressez vos compétences. Il se met en pause quand le menu Échap ou l'arbre passif est ouvert |
| Belt Toggle On Buff | Retire votre ceinture et la remet toute seule (par exemple un Headhunter, pour vous débarrasser d'un buff volé de scintillement ou de marcheur) quand un monstre Walker meurt près de vous ou qu'un nouveau buff de modificateur volé apparaît |
| Buff Overlay | Montre les buffs et les états de compétences choisis sous forme d'icônes, de charges, de temps restant ou de votre propre texte, n'importe où à l'écran, avec un aperçu en direct et un placement par glisser-déposer |
| Build Planner | Montre dans le jeu un build Path of Building : les prochains points de l'arbre passif, l'objet du build quand vous survolez un emplacement d'équipement, et les compétences du build avec leurs gemmes de soutien ; collez un lien de build (pobb.in, poe.ninja, Maxroll ou Mobalytics) ou un code Path of Building et les indications apparaissent tout de suite. Il ne charge pas les fichiers de build du Build Planner du jeu lui-même. Les indications sur l'équipement demandent la souris et le clavier, pas une manette |
| Example Plugin | Une référence pour les développeurs de plugins ; inutile pour jouer normalement |
| Farm Counter | Enregistre les runs de cartes : valeur du butin, temps par carte, monstres tués, or et XP par heure, avec historique ([détails](#farm-counter)) |
| Follow Bot | Permet à votre second personnage de suivre un meneur que vous nommez, en contournant les murs et à travers les transitions et les portails ; peut aussi utiliser des compétences, ramasser le butin et utiliser le coffre ([détails](#follow-bot)) |
| Foretold Rewards | Montre les récompenses chiffrées que le Rite of the Nameless peut offrir sur chaque carte de l'Atlas, pour planifier un itinéraire ([détails](#foretold-rewards)) |
| GGPK Explorer | Un outil avancé qui parcourt et extrait les fichiers de contenu du jeu ; inutile pour jouer normalement |
| Get Back My Zoom | Rétablit un dézoom de caméra bien plus grand, supprime le brouillard de l'Atlas, révèle toute la carte et agrandit le rayon de lumière ; annulé quand on le désactive |
| Ground Effects | Dessine des cercles colorés à leur taille réelle sur les effets de sol dangereux : sol électrifié, gelé et enflammé, nuages caustiques et vos propres règles |
| Ninja Pricer | Affiche les prix sur les objets au sol, ceux de l'inventaire et du coffre, dans la boutique du Rituel, chez les PNJ marchands, dans les coffres de récompense et sur les récompenses Runeshape ([détails](#ninja-pricer)) |
| Pick My Loot | Ramasse les objets au sol que vous cochez, ou tout ce qui dépasse un prix que vous fixez, le plus proche d'abord, avec les prix de POEFixer ; se met en pause quand des panneaux sont ouverts, près d'ennemis, en ville et dans le menu |
| Quick Stash | Prend dans votre inventaire chaque objet que le champ de recherche du coffre met en surbrillance : tapez dans le champ et appuyez sur le bouton **TAKE** au-dessus. Il met aussi tout votre sac dans le coffre, chez le marchand ou dans la fenêtre d'échange ouverts avec **Transfer**. Les deux sont des boutons à l'écran ; il n'y a pas de raccourci pour eux |
| Radar | Un affichage de carte séparé et plus simple des monstres, PNJ, coffres, sorties et de la zone praticable ; les réglages de la carte principale sont dans l'onglet **Radar** |
| Ritual Helper | Met en surbrillance dans la fenêtre Favours les récompenses du Rituel que vous voulez, affiche leurs prix et les diffère toutes en un clic ou avec un raccourci ([détails](#ritual-helper)) |
| Sekhema Helper | Note chaque salle de l'épreuve des Sekhemas, propose le meilleur itinéraire vers le boss et le marque sur la carte ; il ne termine pas l'épreuve à votre place |
| Skill DPS | Montre sur les icônes de votre barre de compétences le DPS calculé par le jeu pour chaque compétence, plus une liste déplaçable facultative de toutes les compétences évaluées, serviteurs compris |
| Tablet Helper | Met en surbrillance les tablettes précurseurs dans votre inventaire, votre coffre, le coffre de guilde et les fenêtres de marchand, colorées par type et filtrées par bonus, valeurs de tirage et utilisations restantes |
| Tablet Reforge | Sort du coffre les tablettes précurseurs que vous avez choisies, les reforge trois par trois à l'établi du Forgemaster et remet les résultats ([détails](#tablet-reforge)) |
| Waystone Helper | Marque les pierres de route dans votre inventaire et votre coffre avec des badges de nombre d'affixes, de statistiques de carte et de groupes d'affixes, des bordures colorées selon vos règles et un détail au survol |
| Where Are You Going | Dessine des anneaux au sol autour des monstres rares et uniques, colorés selon la rareté ; des lignes facultatives montrent où chacun se dirige |

<table>
<tr><td align="center" valign="top"><b>Buff Overlay</b><br><a href="https://i.imgur.com/Q5siU9Q.png"><img src="https://i.imgur.com/Q5siU9Q.png" alt="Onglet du plugin Buff Overlay" width="420"></a></td><td align="center" valign="top"><b>Build Planner</b><br><a href="https://i.imgur.com/Plc3ib2.png"><img src="https://i.imgur.com/Plc3ib2.png" alt="Onglet du plugin Build Planner" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ground Effects</b><br><a href="https://i.imgur.com/vP7hqTA.png"><img src="https://i.imgur.com/vP7hqTA.png" alt="Onglet du plugin Ground Effects" width="420"></a></td><td align="center" valign="top"><b>Pick My Loot</b><br><a href="https://i.imgur.com/v5AWXdG.png"><img src="https://i.imgur.com/v5AWXdG.png" alt="Onglet du plugin Pick My Loot" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ritual Helper</b><br><a href="https://i.imgur.com/R05Gdjw.png"><img src="https://i.imgur.com/R05Gdjw.png" alt="Onglet du plugin Ritual Helper" width="420"></a></td><td align="center" valign="top"><b>Sekhema Helper</b><br><a href="https://i.imgur.com/mB121Wf.png"><img src="https://i.imgur.com/mB121Wf.png" alt="Onglet du plugin Sekhema Helper" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Skill DPS</b><br><a href="https://i.imgur.com/yVfwf4y.png"><img src="https://i.imgur.com/yVfwf4y.png" alt="Onglet du plugin Skill DPS" width="420"></a></td><td align="center" valign="top"><b>Tablet Helper</b><br><a href="https://i.imgur.com/xGzzM6t.png"><img src="https://i.imgur.com/xGzzM6t.png" alt="Onglet du plugin Tablet Helper" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Waystone Helper</b><br><a href="https://i.imgur.com/e4FYdJc.png"><img src="https://i.imgur.com/e4FYdJc.png" alt="Onglet du plugin Waystone Helper" width="420"></a></td><td></td></tr>
</table>

Les plugins peuvent changer d'une version à l'autre. L'onglet de chaque plugin explique ses propres réglages.

<a name="follow-bot"></a>

### Follow Bot : un second personnage qui suit

Follow Bot déplace votre second personnage avec de vraies entrées clavier et souris. Il n'agit que tant que la fenêtre du jeu est au premier plan et que le menu POEFixer est fermé. Utilisez-le dans le respect des règles du jeu.

**Deux personnages sur un seul PC : non.** Seule la fenêtre au premier plan reçoit les entrées : le suiveur ne peut donc pas tourner à l'arrière-plan à côté de votre propre jeu. Il lui faut un second PC ou une machine virtuelle avec sa propre copie du jeu et de POEFixer.

**Fonctionne-t-il en ce moment ?** Oui. La version 1.0.7 du plugin a réparé les défauts apparus avec la version 1.0 du jeu. Si vous en avez une plus ancienne, appuyez sur **Tout mettre à jour** dans le Gestionnaire de plugins. Une chose qu'il ne sait pas encore faire : entrer dans une arène de boss dont la porte s'est refermée derrière le meneur.

1. Dans le jeu, cliquez sur un emplacement libre de la barre de compétences et choisissez « Déplacement forcé » (Move only) dans la liste. La touche de cet emplacement sert maintenant à marcher. Le bot attend T : donnez donc cette touche à l'emplacement dans Options → Input, ou utilisez une autre touche qui ne fait rien d'autre.
2. Installez et activez Follow Bot, puis ouvrez son onglet. Sur **General** (Général), saisissez le nom du personnage meneur et réglez la touche de cet emplacement comme touche Move.
3. Placez-vous près du meneur et appuyez sur F8 pour démarrer ou arrêter. La touche Pause arrête toute action immédiatement.

Vos propres entrées souris ou clavier dans le jeu le mettent en pause un instant. Quand il reste immobile, sa fenêtre d'état dit pourquoi. Les voyages du meneur par point de passage ou point de contrôle ne peuvent pas être suivis. Le butin, les compétences, le coffre et la réapparition ont leurs propres pages dans l'onglet. Un bouton ou une touche que vous maintenez compte aussi longtemps que vous le maintenez.

<a name="tablet-reforge"></a>

### Tablet Reforge : reforger des tablettes d'un seul coup

1. Placez-vous dans votre repaire avec le coffre et l'établi du Forgemaster en vue. Fermez l'inventaire et tous les autres panneaux du jeu.
2. Videz votre sac de tout ce que vous voulez garder sur vous : quand le cycle rapporte les résultats, il met chaque objet de votre sac dans le coffre.
3. Dans l'onglet du plugin, choisissez les catégories de tablettes et les modificateurs à conserver.
4. Appuyez sur **Start automatic cycle** (Lancer le cycle automatique). Ne touchez pas à la souris jusqu'à la fin. Si le menu de POEFixer est dans l'overlay du jeu, fermez-le avant de lancer ; une fenêtre de menu séparée est réduite toute seule.

Échap l'arrête à tout moment. Les tablettes sanctifiées ne sont jamais prises. S'il s'arrête tout seul, la ligne d'état nomme la raison ; reprenez les tablettes restées dans l'établi avant de recommencer.

<a name="settings"></a>
<a name="5-settings"></a>
<a name="1-status"></a>

## Paramètres, mises à jour et notifications

**Paramètres** a deux pages : **Paramètres** et [Notifications](#notifications).

![Paramètres → Paramètres avec la langue, l’apparence, les performances et les prix](https://i.imgur.com/y8VzOCZ.png)

Les réglages du trade sont dans [Échange → Paramètres](#trade-settings).

<a name="general-settings"></a>

### Réglages généraux et de performance

Tous se trouvent dans **Paramètres → Paramètres**.

| Réglage | Ce qu'il fait | Par défaut |
|---|---|---|
| **Ne pas chercher le jeu** | POEFixer ne cherche jamais le jeu. Pour les PC qui ne font du trade qu'avec [Packages](#packages) | désactivé |
| **Sélection manuelle du processus** | Vous choisissez vous-même le jeu dans la liste. Désactivé, POEFixer prend la fenêtre du jeu qui est au premier plan quand il se connecte | désactivé |
| **FPS de l'interface** | À quelle fréquence le menu et l'overlay sont dessinés, 30-240 | 60 |
| **Fréquence d'interrogation du jeu** | À quelle fréquence le jeu est lu. Plus haut réagit plus vite, plus bas utilise moins de temps processeur | 60 |
| **Afficher l'overlay avec** | **Automatique**, **Carte graphique** ou **Processeur** ([blocages en combat](#help)). Prend effet après un redémarrage | **Automatique** |
| **Priorité GPU pour l'overlay** | Windows dessine l'overlay en premier quand le jeu utilise toute la carte graphique. Certains pilotes deviennent instables avec. Prend effet après un redémarrage | désactivé |
| **Afficher l'overlay FPS** | Une petite fenêtre avec les FPS et la fréquence d'interrogation | désactivé |
| **Toujours au premier plan** | Garde l'overlay visible quand une autre fenêtre est devant le jeu | désactivé |
| **Menu dans une fenêtre séparée** | Le menu est une fenêtre à part ([plus](#separate-menu-window)) | activé |
| **Mode Streamer** | Cache les fenêtres et les notifications de POEFixer aux programmes d'enregistrement et de partage comme OBS ou Discord. Vous les voyez toujours | désactivé |
| **Thème** | Huit thèmes de couleurs | **Minuit** |
| **Taille de police** | Taille de tout le texte du menu | 1.0 |

<a name="updates"></a>

### Mises à jour du programme

Quand une mise à jour est disponible, POEFixer ouvre une fenêtre avec les changements. **Plus tard** repousse une mise à jour qui n'est pas obligatoire.

1. Appuyez sur **Mettre à jour** et attendez le téléchargement.
2. Appuyez sur **Lancer la nouvelle version**. POEFixer enregistre vos réglages, se ferme et se rouvre dans la nouvelle version.

L'ancien fichier du programme est conservé à côté du nouveau avec la terminaison .bak. Si vous avez fermé la fenêtre, cliquez sur la version jaune à droite de la rangée du haut pour la rouvrir.

Avec **Mise à jour obligatoire**, il n'y a pas moyen de passer : cette version ne peut plus être utilisée. Si le téléchargement échoue, la fenêtre dit pourquoi ; appuyez sur **Réessayer**. S'il échoue à nouveau, vérifiez la connexion Internet, l'espace disque libre et votre antivirus, ou téléchargez le programme depuis [poefixer.trade](https://poefixer.trade/download/latest?product=poe2) ([GitHub](https://github.com/POEFixer/PoeFixer/releases/latest/download/PoeFixer.zip)).

<a name="languages"></a>

### Langue du programme et du jeu

POEFixer propose les dix langues de Path of Exile 2 : anglais, portugais du Brésil, russe, thaï, allemand, français, espagnol, japonais, coréen et chinois traditionnel. Choisissez la langue du programme sous **Paramètres → Paramètres → Langue et apparence**. Si vous utilisiez auparavant l'ukrainien ou le chinois simplifié, POEFixer est passé au russe ou au chinois traditionnel et vous l'a dit une fois.

**Un message dit que `Resources\language\en.json` est absent ou endommagé :** le programme ne trouve pas ses fichiers de texte. Il a été lancé depuis l'intérieur de l'archive, ou seul le .exe a été copié. Décompressez toute l'archive dans un dossier normal et lancez POEFixer depuis ce dossier. Si le fichier disparaît à nouveau, ajoutez ce dossier aux exceptions de votre antivirus.

**Des points d'interrogation à la place des lettres :** choisissez l'anglais sous **Langue**, et réglez **Langue du jeu** sur la langue dans laquelle votre jeu tourne réellement. Puis redémarrez POEFixer.

Pour ajouter une autre langue, appuyez sur le bouton rond **+** à côté du sélecteur de langue, choisissez la langue et ce que vise la traduction (le programme ou un plugin), puis déposez votre fichier de traduction sur le formulaire ou cliquez pour le choisir. C'est un fichier JSON avec les mêmes clés que le fichier anglais, et le formulaire indique où trouver ce fichier. POEFixer vérifie chaque texte avant de rien enregistrer et liste ce qui manque ou est faux. Ces textes restent en anglais, et la langue est ajoutée à la fin de la liste. La police est choisie automatiquement, ou vous pouvez en prendre une installée dans Windows. Les langues écrites de droite à gauche, et les écritures à lettres liées comme l'arabe ou l'hindi, peuvent être ajoutées mais ne s'affichent pas correctement.

**Langue du jeu** est la langue dans laquelle tourne votre jeu. Le texte du jeu que POEFixer affiche, comme les noms de buffs, le contenu de l'Atlas, les noms de compétences et de modificateurs, l'utilise. **Automatique** la détecte à partir du jeu, et la ligne en dessous montre ce qui a été trouvé, par exemple *Detected: English (from the game's settings file)*. Ne choisissez une langue vous-même que si la détection est fausse. Les deux langues peuvent différer : les menus de POEFixer suivent la langue du programme, et le texte du jeu suit la langue du jeu.

<a name="game-data"></a>

### Données du jeu

Après votre connexion, POEFixer télécharge les données du jeu dont ses fonctions ont besoin : icônes de carte et de buff, données de l'Atlas et des Runeshapes, listes de modificateurs et descriptions de statistiques, texte du jeu dans la langue de votre jeu et données de compatibilité d'Affichage. Le premier démarrage télécharge tout une fois ; les démarrages suivants ne vérifient que les changements. Chaque téléchargement est vérifié avant d'être installé.

Une bande au-dessus des onglets affiche **Vérification des données du jeu…**, puis **Téléchargement des données du jeu** avec les parties, la taille et la vitesse, puis **Installation des données du jeu…**, et disparaît quand c'est terminé. Quand les données du jeu changent plus tard, par exemple après un patch du jeu, POEFixer les télécharge et les applique pendant qu'il tourne, sans mise à jour du programme ni redémarrage.

Tant que ses données ne sont pas arrivées, une fonction affiche **En attente des données du jeu**. Si le téléchargement échoue, la bande dit **Impossible de télécharger les données du jeu** avec la raison et un bouton **Réessayer** :

- pas de connexion au serveur : vérifiez votre connexion Internet, votre pare-feu ou votre VPN, puis appuyez sur **Réessayer**.
- les données téléchargées n'ont pas passé la vérification : rien n'a été installé ; appuyez sur **Réessayer**.
- les fichiers n'ont pas pu être écrits : vérifiez l'espace disque libre, que le dossier de POEFixer est accessible en écriture et que votre antivirus ne bloque pas POEFixer.
- le serveur a répondu par une erreur : POEFixer réessaie tout seul.

<a name="mtx-changer"></a>

### Prévisualiser des MTX en local

Ouvrez **Affichage → MTX Changer** et activez **Activer** ; survolez le **?** à côté pour une courte explication. Ouvrez un MTX dans la boutique du jeu et appuyez sur EQUIP pour appliquer son aperçu local. La ligne sous l'interrupteur montre l'état, par exemple **Prêt — utilisez EQUIP dans le jeu**, **En attente des données du jeu** tant que ses [données du jeu](#game-data) ne sont pas arrivées, ou **Indisponible pour cette version du jeu** quand la version du jeu n'est pas prise en charge. Le Cursor Pack n'a pas de bouton EQUIP : choisissez plutôt ses curseurs dans la liste **Curseur**. Ce choix est temporaire, et **Curseur du jeu** revient au curseur sélectionné dans le jeu. Désactivez l'option pour retrouver l'apparence précédente. Cela n'achète pas de cosmétiques et n'en ajoute pas à votre compte.

Si un aperçu ne marche pas, la ligne sous l'interrupteur dit ce qui aide : par exemple redémarrer le jeu, rouvrir le MTX dans la boutique et appuyer sur EQUIP, ou fermer une autre copie de POE2Fixer qui affiche déjà des MTX dans ce jeu.

**« Les aperçus de MTX ne fonctionneront plus avant le redémarrage du jeu. Redémarrez le jeu. »** En général, le jeu en cours garde encore une modification d'un lancement précédent de POEFixer ou d'un autre outil. Désactiver puis réactiver l'interrupteur n'aide pas.

1. Fermez complètement le jeu. Vérifiez dans le Gestionnaire des tâches qu'il n'y est plus.
2. Fermez les autres copies de POEFixer et les autres outils qui modifient le jeu ou dessinent par-dessus.
3. Relancez le jeu et entrez-y avec votre personnage.

Si la ligne reste, survolez-la et envoyez au support une capture d'écran avec le code de l'infobulle, ainsi que le [journal](#logs).

<a name="effect-removal"></a>

### Supprimer des effets visuels

Ouvrez **Affichage → Masquer les effets**. Sous **Effets à masquer**, cochez les effets que vous ne voulez pas voir, puis activez **Activer**. **Compétences actuelles** liste les compétences de votre personnage et de ses créatures chargées ; **Tous les effets** liste chaque effet par catégorie, avec **Rechercher** et un tri par les en-têtes de colonnes. Les deux listes partagent une même sélection. **Tout sélectionner** et **Tout désélectionner** s'appliquent aux résultats affichés avec la recherche et les filtres actuels ; **Effacer la sélection** décoche tout. Les effets sont masqués sur votre écran seulement et les fichiers du jeu ne sont pas modifiés ; un effet que plusieurs compétences partagent est masqué pour tous les personnages. Votre sélection est conservée tant que l'option est désactivée. La ligne sous l'interrupteur montre l'état, comme **Prêt**, **Masquage des effets actif**, **En attente des données du jeu** ou **Indisponible pour cette version du jeu**. Les effets choisis qui n'existent pas dans cette version du jeu restent enregistrés et sont comptés dans une note ; les autres restent masqués.

![Affichage → Masquer les effets avec la liste des effets](https://i.imgur.com/iMyacOf.png)

<a name="burning-ground"></a>

### Supprimer le sol en feu, les explosions ou un effet gênant

**Sol en feu : oui.** Il peut être masqué, même dans la version gratuite. Le feu au sol est un effet à part. Masquer la compétence qui l'allume (Oil Grenade, Flameblast) ne le supprime pas.

1. Ouvrez **Affichage → Masquer les effets → Tous les effets**.
2. Tapez `grd_burning` dans la recherche. Le sol en feu courant est l'entrée qui se termine par `grd_zones/grd_burning01.ao`. Cochez-la.
3. Activez **Activer**.
4. S'il reste du feu, cochez les autres résultats un par un. Une compétence avec un effet de boutique (MTX) a son propre feu : son entrée a la catégorie **Cosmétiques**.

Faites attention : le sol en feu des monstres et des cartes peut aussi devenir invisible, et il fait toujours mal. Le plugin gratuit Ground Effects dessine à la place un cercle autour du sol dangereux.

**Tout autre effet, par exemple une tornade ou l'explosion d'une compétence :**

1. Utilisez la compétence, puis ouvrez **Compétences actuelles** et cochez-la. Ou cherchez son nom anglais dans **Tous les effets**.
2. Si une partie de l'effet reste, elle est enregistrée sous un autre nom : cochez les résultats apparentés l'un après l'autre jusqu'à ce qu'elle disparaisse.

**Cadavres de monstres :** aucun interrupteur ne les masque.

Si la ligne sous l'interrupteur dit **Indisponible pour cette version du jeu**, attendez une mise à jour de POEFixer. Dans [Smoother](#smoother), seuls les effets de compétences peuvent être choisis un par un.

<a name="game-graphics"></a>

### Réduire les graphismes du jeu

Ouvrez **Affichage → Jeu**. Sous **Préréglage de qualité**, le curseur propose six modes, d'**Original** à **Sans image**, qui masque le monde et l'interface du jeu ; tout mode autre qu'**Original** active **Activer la réduction graphique**. Sous **Monde**, **Éclairage et écran** et **Interface**, vous pouvez aussi choisir individuellement : masquer le monde ou seulement ses particules, traînées, décalcomanies ou terrain, figer les mises à jour des ombres, désactiver les effets d'écran ou l'anticrénelage SMAA, ou masquer l'interface du jeu. Désactivez **Activer la réduction graphique** pour revoir les graphismes d'origine ; vos choix sont conservés. POEFixer reste visible ; **Rétablir l'original** désactive la réduction et efface les choix de cet onglet. Les réglages de Windows ne sont pas touchés. Les gains de FPS dépendent de votre matériel et de la scène.

![Affichage → Jeu avec le Préréglage de qualité et les options graphiques](https://i.imgur.com/5W5Juiq.png)

**« La réduction graphique n'a pas pu être appliquée. »** POEFixer n'a pas pu placer sa modification dans le jeu en cours. Vos choix dans cet onglet n'en sont pas la cause. Si la ligne disparaît après quelques secondes, tout va bien. Si elle reste :

1. Fermez complètement le jeu. Vérifiez dans le Gestionnaire des tâches qu'il n'y est plus.
2. Fermez les autres copies de POEFixer et les autres outils qui modifient le jeu ou dessinent par-dessus.
3. Relancez le jeu et entrez-y avec votre personnage. La ligne devrait passer à **La réduction graphique est active.**

Si elle reste encore, survolez-la : l'infobulle montre un code. Envoyez au support une capture d'écran avec ce code, car le journal ne le contient pas. Indiquez aussi votre antivirus, vos overlays et vos outils de jeu.

<a name="game-text-editor"></a>

### Modifier le texte du jeu

Ouvrez **Affichage → Éditeur de texte**, entre **Jeu** et **Autres**, et activez **Activer les modifications**. Choisissez une catégorie comme **Tous les textes**, **Modificateurs**, **Objets**, **Compétences**, **Interface**, **Quêtes et dialogues** ou **Monde**, puis trouvez un texte avec **Rechercher un texte du jeu**, ou utilisez **Ajouter un texte exact** pour le saisir exactement comme le jeu l'affiche. Sélectionnez-le et réglez **Couleur du texte**, **Gras**, **Italique**, **Souligné**, **Ajustement de taille**, **Police** ou **Couleur du contour**, ou tapez une nouvelle formulation dans **Remplacer le texte** ; gardez les emplacements de nombres comme `{0}` là où l'original en a. **Aperçu** montre le contenu et la couleur ; la police, la taille et la disposition du jeu peuvent différer. Appuyez sur **Appliquer** pour utiliser vos changements ; **Annuler le brouillon** abandonne les changements non appliqués. La recherche ne tient pas compte des majuscules. Les textes sont chargés quand vous ouvrez la page, ce qui prend un moment.

Une modification s'applique partout où le même texte apparaît. **Vos modifications** liste ce que vous avez changé : **Réinitialiser ce texte** retire une modification et **Tout réinitialiser** les retire toutes. La liste des textes suit la langue du jeu, et une modification faite dans une langue du jeu s'applique aussi au même texte dans une autre ; une modification sans équivalent dans celle-ci est mise en pause. Les changements ne touchent que ce que vous voyez ; les fichiers du jeu ne sont pas modifiés.

![Affichage → Éditeur de texte avec la recherche de texte du jeu](https://i.imgur.com/3UeiBXQ.png)

<a name="game-others"></a>

### Autres effets visuels du jeu

Ouvrez **Affichage → Autres**, juste après **Éditeur de texte**. Les options sont groupées sous **Delirium**, **Atlas**, **Monstres**, **Carte de la zone**, **Météo**, **Ramassage automatique** et **Identifiant du jeu**. Les interrupteurs visuels ci-dessous sont désactivés par défaut et ne touchent que le jeu ; les réglages de Windows ne changent pas.

- **Supprimer le brouillard de Delirium** masque le brouillard pendant le Delirium. Si le brouillard reste : vérifiez que cette case est cochée et que votre POEFixer est à jour. Après une mise à jour du jeu, cet onglet peut être désactivé jusqu'à ce que POEFixer prenne en charge la nouvelle version du jeu. L'autre moyen est le patch **Suppr. Brouillard Delirium** de [Smoother](#smoother).
- **Couper la musique de Delirium** ne coupe que la musique de Delirium. Les autres musiques et les effets sonores continuent.
- **Supprimer le brouillard de l’Atlas** masque le brouillard de l'Atlas en gardant les nœuds de cartes et l'interface visibles. Cela ne montre pas tout l'Atlas : le jeu n'envoie les cartes que jusqu'à une certaine distance ([plus](#atlas-hideouts)).
- **Afficher les barres de vie de tous les monstres** montre des barres pour les monstres vivants, y compris les alliés et les invocations, en conservant les règles de visibilité du jeu et la distinction allié/ennemi.
- **Révéler la carte de la zone** montre toute la carte de la zone. Les zones inexplorées apparaissent plus sombres. La limite bleue montre toujours où vous avez exploré.
- **Retirer les effets météo** masque la pluie, la neige et les effets météo atmosphériques. Le brouillard de Delirium a sa propre option.

Ces options sont indépendantes des sélections de **Masquer les effets** et du préréglage graphique **Jeu**. Désactivez des options une par une pour ne plus les appliquer depuis cet onglet, ou utilisez **Tout réinitialiser** pour rétablir les valeurs par défaut de cet onglet. Vos réglages des autres onglets sont conservés. Si les réglages enregistrés de cette page ne peuvent pas être lus, toutes les options sont désactivées jusqu'à ce que vous appuyiez sur **Tout réinitialiser**.

<a name="auto-loot"></a>

### Ramassage automatique : ramasser les objets automatiquement

Activez **Ramasser les objets automatiquement** dans **Affichage → Autres → Ramassage automatique** ; c'est désactivé par défaut. Le **Rayon de ramassage** se mesure en cases de la grille du jeu, de 1 à 200, avec **100** par défaut. Les objets masqués par votre filtre de butin ne sont jamais ramassés, même quand **Alt** affiche leurs étiquettes.

Les trois réglages suivants sont derrière **Autres réglages**.

**Ignorer les objets que j’ai jetés** est activé par défaut. Il protège les nouveaux objets lâchés par votre personnage que POEFixer observe après s'être connecté au jeu. Les objets déjà au sol quand le suivi commence peuvent quand même être ramassés. Si des objets identiques ne peuvent pas être distingués, ou si le suivi manque d'informations, les objets incertains sont laissés tranquilles tant que cette option est activée.

Choisissez une touche de bascule dans **Raccourcis → Raccourcis système**. Aucune touche n'est assignée par défaut ; la bascule ne fonctionne que pendant le jeu, avec le menu POEFixer fermé.

**Tentatives de ramassage** fixe la limite par objet, de 1 à 20, avec **3** par défaut. Si ce nombre de tentatives est envoyé et que l'objet reste au sol, un avis d'inventaire plein apparaît dans le jeu pendant 5 secondes. Cet objet est ignoré pour la zone actuelle ; le ramassage continue pour les autres objets. Ramasser un objet peut faire avancer votre personnage vers lui.

Appuyez sur **Configurer l’avis** pour garder un aperçu visible tant que le menu POEFixer est ouvert. Faites glisser le message pour le déplacer et utilisez son engrenage pour changer son apparence ; ces réglages sont enregistrés. Choisissez **Fermer** dans le menu de l'engrenage ou fermez le menu POEFixer pour masquer l'aperçu. Fermer l'aperçu ne désactive pas le ramassage automatique ; les avis ordinaires durent toujours 5 secondes.

Pour arrêter le ramassage automatique, décochez **Ramasser les objets automatiquement** ou appuyez sur votre touche de bascule.

<a name="game-identifier"></a>

### Identifiant du jeu : un ID matériel aléatoire

**Affichage → Autres → Identifiant du jeu → Utiliser un ID matériel aléatoire** est désactivé par défaut. Activé, le jeu lit une valeur aléatoire au lieu de l'ID matériel de ce PC. Cela n'a rien à voir avec votre clé POEFixer.

- La valeur est créée une fois et enregistrée. Elle reste la même jusqu'à ce que vous appuyiez sur **Régénérer**.
- Une nouvelle valeur est utilisée la prochaine fois que le jeu lit son ID, par exemple à la prochaine connexion.
- **Copier** copie la valeur enregistrée.
- Désactiver l'option rétablit la valeur d'origine.

**Souvent, elle ne marche pas.** Elle doit correspondre à la version exacte du jeu, et nous la mettons à jour moins souvent que le reste du programme : après la plupart des mises à jour du jeu, elle ne correspond plus. Ne comptez pas dessus.

POEFixer ne promet rien sur ce que cela fait pour un compte de jeu. Utilisez-le à vos risques et périls.

<a name="separate-menu-window"></a>

### Garder le menu dans sa propre fenêtre

**Paramètres → Paramètres → Menu dans une fenêtre séparée** est activé par défaut : le menu est une fenêtre normale hors du jeu, par exemple sur un second écran. Le radar, les barres de vie, les overlays de plugins et les autres overlays en jeu continuent de se dessiner par-dessus le jeu de leur côté.

- Déplacez et redimensionnez la fenêtre du menu comme n'importe quelle fenêtre. POEFixer se souvient de l'endroit où vous l'avez mise. Elle s'ouvre toujours sur un écran branché.
- La touche du menu et l'icône de la zone de notification affichent et masquent la fenêtre du menu. La réduire la masque dans la zone de notification. La fermer arrête POEFixer.
- Pour déplacer une fenêtre d'overlay, comme l'affichage de la lumière du Wildwood ou les barres de vitaux, cliquez d'abord dans la fenêtre du menu, puis faites glisser la fenêtre d'overlay. Cliquer sur le jeu met fin à cela. Pour la placer hors du jeu, utilisez son bouton engrenage ([Disposer les fenêtres d'information](#info-windows)).
- Avec **Toujours au premier plan**, la fenêtre du menu reste au-dessus des autres fenêtres. Pendant que POEFixer lui-même clique dans le jeu (trade, connexion automatique), une fenêtre de menu posée sur le jeu est masquée puis revient.
- Un plugin conçu pour un ancien POEFixer met en pause sa partie en jeu (son overlay et ce qu'il fait dans le jeu) dans ce mode jusqu'à ce que vous le mettiez à jour dans le **Gestionnaire de plugins**.

Désactivez l'option pour avoir à nouveau le menu dans l'overlay du jeu.

<a name="info-windows"></a>

### Disposer les fenêtres d'information

Les fenêtres qui affichent des informations ont un bouton engrenage : le compteur de FPS, l'affichage de la lumière du Wildwood, les fenêtres de runes et de récompenses d'Expedition, les barres de vitaux et les fenêtres des plugins mis à jour comme Runeshape, Farm Counter ou Skill DPS. L'engrenage se trouve dans la barre de titre de la fenêtre, ou dans son coin supérieur droit quand vous pointez une fenêtre sans barre de titre. Dans le jeu, il apparaît tant que vous pouvez cliquer sur la fenêtre, pour la plupart d'entre elles tant que le menu POEFixer est ouvert.

Cliquez sur l'engrenage pour :

- **Verrouiller la fenêtre** : la fenêtre ne peut plus être déplacée ni redimensionnée tant que vous ne la déverrouillez pas.
- **Mode overlay du jeu** : activé par défaut. Désactivez-le pour sortir la fenêtre du jeu. Elle reste alors au premier plan n'importe où sur vos écrans, par exemple sur un second écran, a le même aspect que dans le jeu, et vous pouvez la faire glisser à tout moment. Réactivez-le pour remettre la fenêtre dans le jeu.
- **Réinitialiser la position** : remettre la fenêtre à son emplacement par défaut.
- **Fermer** : masquer la fenêtre. Réaffichez-la avec son option d'affichage dans le menu.

Chaque fenêtre mémorise séparément sa position dans le jeu et hors du jeu, même après un redémarrage.

<a name="prices"></a>

### Choisir les bons prix

Ouvrez **Paramètres → Paramètres → Prix**.

1. Sous **Ligue des prix**, choisissez la ligue dans laquelle vous jouez réellement.
2. Sous **Source de prix préférée**, choisissez **poe.ninja** ou **poe2scout**. Si elle ne répond pas, POEFixer essaie l'autre pour la même ligue.
3. Vérifiez la ligne d'état pour la ligue et la source actuellement chargées.

**Les prix sont faux ou anciens, ou l'état nomme une autre source que celle que vous avez choisie :** votre PC n'arrive pas à joindre la source de prix : POEFixer utilise donc l'autre source ou les derniers prix qu'il a. Vérifiez d'abord la ligue, puis redémarrez POEFixer. Si cela continue, activez un VPN ou utilisez une autre connexion Internet.

Ces prix sont utilisés partout : dans Ninja Pricer, Ritual Helper, Farm Counter, Foretold Rewards et sur le radar.

Les prix s'actualisent automatiquement, et la liste des ligues aussi : les ligues terminées en sortent et les nouvelles apparaissent. Quand une ligue que le programme avait choisie pour vous se termine, il passe à la nouvelle ligue du même type (une ligue HC à la nouvelle ligue HC), et une ligne sous l'état nomme les deux. Une ligue que vous avez choisie vous-même reste sélectionnée et apparaît comme indisponible quand elle se termine : choisissez-en une actuelle. Si l'état dit en cache ou indisponible, les estimations peuvent être anciennes ou absentes.

<a name="notifications"></a>
<a name="13-notifications"></a>

### Recevoir des alertes

Ouvrez **Paramètres → Notifications**.

Les alertes de bureau sont des notifications contextuelles sur ce PC, aussi par-dessus le jeu :

- **Activer les notifications de bureau** (activé par défaut) les active ou les désactive.
- **Emplacement** et **Temps d'affichage (sec)** (3-30, 10 par défaut) règlent où et combien de temps elles s'affichent ; **Activer le son** ajoute un son.
- **Afficher l'icône de l'objet**, **Afficher le prix**, **Afficher le vendeur** et **Afficher les mods de l'objet** choisissent ce que contient une alerte d'achat. Avec **Extension de navigateur**, il n'y a pas d'image de l'objet.
- **Notification de test** en affiche une maintenant.
- Un clic sur une notification ouvre POEFixer. Pendant que le programme clique lui-même dans le jeu, les notifications laissent passer les clics.

Chaque recherche a sa propre case **Activer les notifications** dans ses [réglages](#search-settings).

Les alertes Telegram et Discord nécessitent une licence payante :

1. Appuyez sur **Lier Discord** ou **Lier Telegram** et suivez les étapes.
2. Cochez les événements voulus : **Problèmes de jeu pendant l'échange**, **Inventaire plein**, **Onglet de coffre plein**, **Mise à jour disponible**, **Limite de dépenses atteinte**, **Devise introuvable dans le coffre**, **Échanges arrêtés**, et ceux du [Marché d'échange](#currency-exchange).
3. Appuyez sur **Tester**.

Les messages créés pendant une coupure de la connexion à notre serveur arrivent ensuite. Si Windows ne peut pas ouvrir votre navigateur pour la liaison, le programme copie le lien : collez-le vous-même dans un navigateur.

Si le navigateur affiche « This Link Was Already Used or Has Expired », la dernière page a été chargée une deuxième fois, ou plus de dix minutes se sont écoulées avant votre confirmation. Si le programme affiche votre compte Discord, tout est fait. Sinon, appuyez à nouveau sur **Lier Discord**. S'il affiche « Too Many Attempts », attendez d'abord 15 minutes.

Vous recevez sur Discord des messages privés dont vous ne voulez pas, par exemple à chaque nouvelle version ? Décochez cet événement ici, **Mise à jour disponible** pour les nouvelles versions ; c'est enregistré aussitôt et vaut pour Discord et Telegram. N'appuyez pas sur **Dissocier Discord** pour cela : le rôle Legend et la couleur du nom viennent du Discord lié et de la clé payante, pas des messages. Le programme affiche toujours sa propre fenêtre de mise à jour. Les cases et le Telegram lié appartiennent à la clé. Avec une nouvelle clé, liez-y le même Discord : les cases sont reprises de votre ancienne clé, et Telegram aussi si vous utilisez la nouvelle clé sur le même PC. Sur un autre PC, ou sur un PC où une clé avec un autre Discord a aussi été utilisée, liez Telegram à nouveau.

![Paramètres → Notifications avec les alertes de bureau, Discord, Telegram et les événements](https://i.imgur.com/H4RFiGK.png)

<a name="help"></a>

## Dépannage

| Problème | Quoi faire |
|---|---|
| Je ne vois pas le menu POEFixer | Appuyez sur Inser, ou sur la touche de menu que vous avez choisie. Ou cliquez sur l'icône de POEFixer près de l'horloge Windows. |
| Le programme ne démarre pas, se ferme aussitôt ou a été supprimé | Voir [Le programme ne démarre pas](#does-not-start). |
| POEFixer ne trouve pas le jeu | Voir [Le programme ne trouve pas le jeu](#game-not-found). |
| POEFixer dit qu'une autre copie est déjà en cours d'exécution | Voir [Deux copies](#second-copy). |
| Mes réglages ont disparu après un redémarrage | Décompressez le programme dans un dossier normal où Windows le laisse écrire des fichiers, et lancez-le de là. |
| Je n'arrive pas à me connecter | Voir [Problèmes de connexion](#sign-in-problems). |
| Une fonction est verrouillée | La page dit pourquoi. Voir [Gratuit, payant et commerce par paquets](#free-and-paid). |
| La superposition de carte, les barres de vie ou un plugin n'affichent rien | Entrez avec votre personnage dans PoE 2, activez la fonction et vérifiez que **Ne pas chercher le jeu** est désactivé dans **Paramètres → Paramètres**. Avec plusieurs fenêtres du jeu, choisissez la bonne sous **Sélection manuelle du processus**. Si rien ne s'affiche toujours, redémarrez POEFixer. Packages seul ne fournit pas les overlays dans la fenêtre du jeu. |
| Un overlay a cessé de fonctionner après une mise à jour du jeu | Attendez : il revient avec de nouvelles [données du jeu](#game-data) ou une mise à jour de POEFixer. Laissez POEFixer ouvert ou relancez-le plus tard. |
| Un overlay d'un plugin est faux ou absent | Appuyez sur **Tout mettre à jour** dans **Plugins → Gestionnaire de plugins**. |
| Le radar ne montre pas les Abysses ni les coffres-forts | Voir [Ce que le radar ne peut pas montrer](#radar-limits). |
| La recherche de l'Atlas manque une carte ou un repaire de joueur | Voir [Trouver les repaires de joueur](#atlas-hideouts). |
| POEFixer utilise beaucoup de puissance du processeur, ou le jeu tourne plus lentement | Baissez **FPS de l'interface** et **Fréquence d'interrogation du jeu** dans **Paramètres → Paramètres**, et désactivez les overlays et plugins dont vous n'avez pas besoin. Pour plus de FPS dans le jeu, voir [Smoother](#smoother) et [Graphismes du jeu](#game-graphics). |
| L'overlay ou le menu lui-même est lent, bien en dessous de **FPS de l'interface** | **FPS de l'interface** n'est qu'une limite supérieure. Désactivez les plugins un par un et observez **Afficher l'overlay FPS** : l'un d'eux peut en être la cause. Essayez ensuite l'autre choix dans **Afficher l'overlay avec** et redémarrez. |
| Des objets sont ramassés tout seuls | Désactivez le [ramassage automatique](#auto-loot) dans **Affichage → Autres**, ou le plugin Pick My Loot. |
| L'overlay se fige quelques secondes dans les gros combats | Ouvrez **Paramètres → Paramètres** et réglez **Afficher l'overlay avec** sur **Processeur**, puis redémarrez POEFixer. Si vous préférez garder la carte graphique, activez plutôt **Priorité GPU pour l'overlay** ; certains pilotes graphiques deviennent instables avec. |
| POEFixer redémarre et dit que le pilote graphique a cessé de répondre | Avec **Afficher l'overlay avec** sur **Automatique**, il redémarre une fois, et le processeur dessine l'overlay pendant les 7 jours suivants. S'il continue à redémarrer, choisissez **Processeur** dans **Paramètres → Paramètres** et redémarrez POEFixer. Mettez aussi le pilote graphique à jour. |
| Un avis dit que la lecture de la mémoire du jeu est en pause ou en attente | Laissez POEFixer ouvert : elle reprend quand le serveur répond. Après un patch du jeu, le serveur n'a peut-être pas encore les données pour la nouvelle version, et le radar, les barres de vie, AutoPot et le trade par la fenêtre du jeu les attendent. Si l'avis demande une mise à jour, mettez POEFixer à jour. |
| Une fonction affiche **En attente des données du jeu** | Attendez que la bande au-dessus des onglets ait fini après votre connexion. Si elle affiche une erreur, suivez sa raison et appuyez sur **Réessayer** ([Données du jeu](#game-data)). |
| Le texte du jeu est dans la mauvaise langue | Vérifiez **Langue du jeu** dans **Paramètres → Paramètres** ([Langue du programme et du jeu](#languages)). |
| Un réglage ne peut pas être modifié | Arrêtez les recherches et les achats en cours, puis réessayez. |
| Trade Bridge est déconnecté ou pas prêt | Laissez le navigateur et POEFixer ouverts, connectez-vous au site de trade et consultez le [guide du Bridge](Trade-Bridge-FR#help). |
| Le trade dit que la session n'est pas valide ou que l'accès est refusé | Reconnectez-vous au site de trade. Si vous utilisez des cookies, [copiez de nouvelles valeurs](Trade-Cookies-FR). |
| Une recherche reste sur **Liaison...** | Voir [Une recherche reste sur Liaison](#search-does-not-connect). |
| **Échec de connexion** au démarrage d'une recherche | La fenêtre dit la raison et ce qu'il faut faire. Le plus souvent, le site de trade n'a pas accepté votre session : connectez-vous sur le site et copiez un [POESESSID récent](Trade-Cookies-FR#copy). Il se peut aussi que la recherche ou la ligue n'existe plus, que le site soit en panne ou qu'un réseau le bloque. |
| **Cookies requis** | Saisissez le **POESESSID** dans **Échange → Paramètres** ([comment](Trade-Cookies-FR)). |
| Une recherche affiche un compte à rebours de limite de débit, ou **Limite de débit dépassée** | Attendez qu'il se termine. Se reconnecter à répétition ne retire pas la limite. Laissez **Activer la limitation de débit** activé dans **Échange → Paramètres**. Une limite ne met en pause que les recherches concernées ; avec **Extension de navigateur**, elle les met toutes en pause. |
| Le personnage voyage mais rien n'est acheté | Mettez la monnaie dans votre inventaire, pas dans le coffre. Puis suivez [Il voyage à chaque fois mais n'achète jamais](#travels-but-does-not-buy). Souvent, un autre acheteur a été plus rapide : voir [Pourquoi un objet n'a pas été acheté](#trade-results). |
| Aucun objet n'est acheté | Avec **Mémoire (Mode Utilisateur)**, restez dans votre repaire ou une ville : les recherches se mettent en pause dans les cartes. Vérifiez la ligue de la recherche, les filtres de prix et de monnaie, la disponibilité du personnage, la monnaie, l'or, la place dans l'inventaire et les Journaux d'échange. |
| Packages demande un code ou un personnage | Répondez à la demande dans **Échange → Paramètres**. |
| Packages s'arrête à cause d'un or trop bas | Rechargez l'or du personnage, puis reconnectez-vous. |
| Pas de place pour l'objet : trade arrêté | Libérez de la place dans l'inventaire en jeu (ou activez **Rangement automatique**), puis appuyez sur **Reprendre** dans **Échange → Liens**. |
| Un message dit que l'historique des achats est endommagé ou n'a pas pu être ouvert | Le trade continue. Un fichier endommagé est gardé sous le nom `trade_logs.db.corrupt` dans `Configs\trade`, et un nouvel historique commence. S'il n'a pas pu être ouvert : fermez les programmes qui l'utilisent, vérifiez l'espace disque libre et votre antivirus, puis redémarrez POEFixer. |
| Le rangement automatique s'arrête | Vérifiez les noms des onglets de destination, la place libre, les cases protégées et l'accès au coffre choisi. |
| Les prix semblent faux | Vérifiez la ligue et la source chargée sous [Prix](#prices), et si la valeur est par objet ou pour toute la pile. |

<a name="logs"></a>
<a name="16-logs"></a>
<a name="17-debug-poe-2"></a>

### Journaux et demande d'aide

Pour un problème d'achat, ouvrez **Échange → Liens**, puis les journaux de la recherche, et trouvez l'objet. Une entrée montre ce qui s'est passé et combien de temps chaque étape a pris. Le champ de recherche trouve les objets par nom, type de base ou vendeur. **Effacer** sur les pages de statistiques supprime les journaux eux-mêmes, car les statistiques sont calculées à partir d'eux.

![Entrée des Journaux d'échange ouverte avec les étapes du cycle d'achat et les modificateurs de l'objet](https://i.imgur.com/7BAxg09.png)

Pour un problème du programme, ouvrez les **Journaux Système**, la dernière icône de la rangée du haut :

- Tapez dans le champ de recherche pour trouver un message.
- **Info**, **Att**, **Err** et **Déb** affichent ou masquent les messages selon leur importance. Le bouton **Filtres de catégorie** choisit la partie du programme.
- Faites un clic droit sur la liste et choisissez **Tout copier** pour copier tout le journal, ou **Copier la ligne** pour un seul message.
- **Enregistrer dans un fichier** écrit les messages actuellement affichés dans un fichier du dossier `Logs` et ouvre ce dossier.
- **Effacer filtrés** ne supprime que les messages actuellement affichés, **Tout effacer** les supprime tous.
- **Détacher la fenêtre** garde le journal visible pendant que vous utilisez d'autres onglets.

La liste est vide à chaque démarrage du programme : enregistrez-la donc avant de fermer POEFixer.

Envoyez au support :

1. La version du programme (à droite de la rangée du haut).
2. La fonction et, pour le trade, la méthode de scan et la source des données de trade.
3. Ce que vous avez fait, ce que vous attendiez et ce qui s'est passé.
4. L'heure du problème et le texte exact du message, de préférence en capture d'écran.
5. Le journal, copié ou enregistré peu après le problème.

Pour un problème de connexion, envoyez le texte de **Copier le journal**, ou une capture d'écran de la fenêtre d'erreur. Pour l'Atlas, envoyez un [rapport de l'Atlas](#atlas-report).

Appuyez sur **Rejoindre Discord** à droite de la rangée du haut pour joindre le support. N'envoyez jamais votre mot de passe, votre clé de licence ni les valeurs de vos cookies, et masquez-les sur les captures d'écran. N'ouvrez **Débogage** que si le support le demande.

[Retour au sommaire](#contents) · [Toutes les langues](Home) · [Trade Bridge](Trade-Bridge-FR) · [Cookies de trade](Trade-Cookies-FR) · [TradeNode](TradeNode-FR)
