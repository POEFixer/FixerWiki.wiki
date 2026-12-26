# Guide de TradeNode

[Toutes les langues](Home) · [Trade Bridge](Trade-Bridge-FR) · [Cookies de trade](Trade-Cookies-FR)

Cette page porte sur **TradeNode**, le service qui fait du trade pour vous sur nos serveurs et se gère dans le panneau web. Elle ne porte pas sur le programme POEFixer sur votre PC : celui-ci a son propre [guide](wiki_fr).

Le panneau est en anglais : chaque bouton et message est donc écrit ici exactement comme vous le voyez là-bas.

<a name="contents"></a>

## Sommaire

| Je veux… | Ouvrir |
|---|---|
| Savoir ce qu'est TradeNode et ce qu'il fait | [Ce qu'est TradeNode](#tradenode) |
| Tout configurer, de rien jusqu'au premier achat | [Première configuration](#tradenode-first-setup) |
| Activer ou désactiver une fonction | [Activer ou désactiver n'importe quelle fonction](#tradenode-switches) |
| Lire mes résultats | [Vue d'ensemble et statistiques](#tradenode-overview) |
| Ajouter, démarrer, arrêter ou remplacer un compte de jeu | [Comptes de jeu](#tradenode-accounts) |
| Garder mes recherches quand je change de compte | [Exporter et importer des recherches](#tradenode-import) |
| Savoir pourquoi le compte s'est déconnecté | [Reconnexion automatique](#tradenode-relogin) |
| Laisser les comptes se relayer tout seuls | [Planning](#tradenode-schedule) |
| Ajouter des recherches, des groupes, des filtres | [Recherches et groupes](#tradenode-searches) |
| Attraper les annonces que la recherche en direct a manquées | [Search refresh](#tradenode-search-refresh) |
| Ranger les achats dans le coffre, réapprovisionner la monnaie, surveiller l'or | [Rangement automatique et or](#tradenode-auto-stash) |
| Mettre les achats en vente dans ma boutique, regarder dans mon coffre | [Mise en boutique et Show stash](#tradenode-shop) |
| Placer des ordres au marché d'échange de monnaies | [Currency Exchange](#tradenode-exchange) |
| Acheter plus vite chez des vendeurs éloignés | [Vitesse et assistants](#tradenode-regional) |
| Faire tourner plus de recherches à la fois | [IP supplémentaires](#tradenode-ips) |
| Savoir pourquoi un achat a échoué | [Trade Logs](#tradenode-logs) |
| Savoir pourquoi tant d'achats échouent, et encore plus le soir | [Pourquoi les achats échouent](#tradenode-why-lost) |
| Savoir pourquoi les objets recherchés sont perdus | [Objets recherchés](#tradenode-popular-items) |
| Savoir pourquoi aucun assistant n'a été utilisé | [Sans assistant](#tradenode-no-helper) |
| Relancer le trade | [Trade arrêté](#tradenode-stopped) |
| Faire démarrer le compte | [Le compte ne démarre pas](#tradenode-not-starting) |
| Recevoir des messages sur Discord ou Telegram | [Notifications](#tradenode-notifications) |
| Payer, renouveler, utiliser un bon | [Facturation](#tradenode-subscriptions) |
| Protéger mon compte web | [Sécurité du compte web](#tradenode-security) |
| Contacter le support, lire des réponses rapides | [Mises à jour, support et questions](#tradenode-help) |

<a name="tradenode"></a>

## Ce qu'est TradeNode

TradeNode garde le personnage de votre compte de jeu en ligne sur nos serveurs et achète pour vous, pour Path of Exile 2 et Path of Exile 1. Le panneau les appelle **POE2** et **POE1**.

- Il n'y a rien à installer et aucun client de jeu à faire tourner. Il vous faut un navigateur web.
- Une fois vos recherches démarrées, vous pouvez fermer le panneau et éteindre l'ordinateur.
- Le programme POEFixer n'a pas besoin de fonctionner, et vous n'en avez pas besoin pour utiliser TradeNode.
- Le panneau est sur [poefixer.trade](https://poefixer.trade).

Le personnage n'a pas besoin d'être en ligne sur votre PC. Il ne doit pas l'être : TradeNode connecte lui-même le compte, et une seule session peut utiliser un compte de jeu à la fois.

Chaque jeu a son propre abonnement. Un abonnement fait tourner un compte de jeu à la fois. Avec un abonnement pour chaque jeu, un compte POE2 et un compte POE1 tournent en même temps.

<a name="tradenode-features"></a>

### Ce que fait TradeNode

Tout cela tourne sur nos serveurs. Votre ordinateur peut être éteint et le jeu fermé.

- Connecte votre compte de jeu et garde le personnage en ligne.
- Surveille vos recherches en direct du site de trade officiel et essaie d'acheter chaque nouvelle annonce : le personnage voyage chez le vendeur, achète l'objet et rentre chez lui.
- Achète chez des vendeurs éloignés par un [assistant](#tradenode-regional) proche d'eux, quand il y en a un.
- Range les achats dans votre coffre ou dans le coffre de guilde, conserve les cases du sac que vous protégez et y réapprovisionne la monnaie ([Rangement automatique](#tradenode-auto-stash)).
- S'arrête quand l'or descend sous votre **Minimum gold**.
- Note chaque essai dans les [Trade Logs](#tradenode-logs), avec le résultat et la raison.
- Fait se relayer vos comptes enregistrés selon l'heure ([Planning](#tradenode-schedule)).
- Vous informe des achats et des problèmes sur Discord, Telegram ou dans le panneau ([Notifications](#tradenode-notifications)).
- POE2 seulement : met les achats en vente dans votre boutique et place des ordres sur le [Currency Exchange](#tradenode-exchange).

![Statistiques d'achat de TradeNode : totaux et achats par ville du vendeur](https://i.imgur.com/Ur6KgT3.png)

TradeNode ne peut pas promettre un achat : un autre acheteur peut toujours être le premier. Il n'a pas de plafond de dépenses : fixez donc vos limites de prix dans les recherches elles-mêmes.

<a name="tradenode-does-not"></a>

### Ce que TradeNode ne fait pas

- Il ne fait que du trade. Il n'y a ni craft, ni radar ou autre overlay, ni plugins, et il ne joue pas à votre place. Ce sont des fonctions des programmes [POE2Fixer](wiki_fr) et [POE1Fixer](POE1Fixer-FR) sur votre PC.
- Il n'y a pas d'achat manuel (Manual Buy) comme dans les programmes. Il n'achète que ce qui est mis en vente après le démarrage d'une recherche, pas ce qui est déjà à vendre.
- Il n'y a pas de plafond de dépenses.
- Il n'y a pas de réglage de proxy, et vous ne pouvez pas choisir où se trouve une adresse IP. Vous n'avez pas besoin d'un proxy : le compte se connecte depuis nos serveurs, pas depuis votre connexion.
- Deux comptes d'un même jeu ne peuvent pas faire du trade en même temps.

<a name="tradenode-games"></a>

### En quoi POE2 et POE1 diffèrent

| Fonction | POE2 | POE1 |
|---|---|---|
| Site de trade pour les recherches et le POESESSID | pathofexile2.com | www.pathofexile.com |
| **Game realm** | Tous les royaumes que liste le panneau ; **Texas (US)** est marqué **Best** | **Texas (US)** |
| Mise en vente des objets achetés dans votre boutique | Oui | Non |
| **Show stash** | Oui | Non |
| Section **Currency Exchange** | Oui | Non |
| **Force Teleport** | Oui | Quand il est proposé dans le panneau |
| Onglets du coffre pouvant recevoir des achats | Les onglets que vous nommez | Les onglets Normal, Premium et Quad que vous nommez |
| Coffre de guilde | Oui | Quand il est proposé dans le panneau |

Un POESESSID copié pour un jeu ne fonctionne pas pour l'autre.

<a name="tradenode-switch-game"></a>

### Passer de POE2 à POE1

Le panneau montre un jeu à la fois. Pour en changer, ouvrez **Overview** et appuyez sur **POE2** ou **POE1** sous **TradeNode game**. Le badge à côté du titre de la page montre le jeu choisi.

Avec un abonnement pour chaque jeu, c'est tout : le compte de chaque jeu tourne de son côté.

Un abonnement fait tourner un compte à la fois. Pour le passer à l'autre jeu :

1. Appuyez sur **Stop & release** sur le compte en cours et attendez qu'il affiche **Stopped**.
2. Choisissez l'autre jeu sous **TradeNode game**.
3. Ouvrez **Game accounts** et appuyez sur **Start** sur un compte de ce jeu. L'abonnement bascule tout seul.

Si le panneau dit que le compte précédent termine son dernier travail, appuyez à nouveau sur **Start** quelques secondes plus tard. Si le message reste, voir [Un compte termine son dernier travail](#tradenode-last-work).

[Retour au sommaire](#contents)

<a name="tradenode-first-setup"></a>

## Première configuration

Il vous faut : un compte web, un abonnement TradeNode, un compte de jeu avec un personnage, le **POESESSID** de ce compte, et de la monnaie et de l'or dans le jeu.

<a name="tradenode-register"></a>

### S'inscrire et se connecter

1. Ouvrez [poefixer.trade/account/register](https://poefixer.trade/account/register).
2. Saisissez votre adresse e-mail et un mot de passe d'au moins 10 caractères, ou appuyez sur **Continue with Google**.
3. Ouvrez le lien dans l'e-mail de confirmation. Il est valable 24 heures.

Tant que l'adresse n'est pas confirmée, vous ne pouvez ni acheter, ni ajouter un compte de jeu, ni en démarrer un. Si l'e-mail n'est pas arrivé, regardez dans le dossier des spams, puis appuyez sur **Send the link again** dans le panneau.

Impossible de vous connecter : appuyez sur **Forgot your password?** sur la page de connexion. Si l'authentification à deux facteurs est activée, il vous faut aussi le code de votre application d'authentification ou un code de secours.

L'e-mail contient un lien valable une heure. Choisir un nouveau mot de passe avec ce lien confirme aussi votre adresse e-mail, si elle ne l'était pas encore. L'ancien e-mail de confirmation ne sert alors plus : son lien affiche « This link is no longer valid », et vous pouvez l'ignorer.

<a name="tradenode-prepare"></a>

### Préparer le compte de jeu

Faites ceci une fois dans le client normal du jeu, puis quittez le jeu.

1. POE2 : achetez vous-même un objet à Ange. Tant que ce premier achat n'est pas fait à la main, chaque achat du service finit en **Buy failed**.
2. Sortez les objets de quête du sac.
3. Mettez la monnaie avec laquelle vos recherches paient dans le sac, ou dans un onglet du coffre d'où TradeNode peut la réapprovisionner.
4. Ayez assez d'or. Chaque achat coûte de l'or.
5. Laissez le personnage dans son propre repaire.
6. Quittez le jeu. Une seule session peut utiliser le compte à la fois.

La page **Overview** du panneau montre la même liste de vérification pour POE2. Pour des achats rapides, suivez aussi [ces réglages](#tradenode-fast-setup).

<a name="tradenode-add-account"></a>

### Ajouter le compte et le démarrer

1. Ouvrez **Billing**. Sous **Subscription**, appuyez sur **Buy 30 days for POE2** ou **Buy 30 days for POE1**, ou [utilisez un bon](#tradenode-vouchers).
2. Sur **Overview**, choisissez le jeu sous **TradeNode game**.
3. Ouvrez **Game accounts**. Sous **Add a game account**, remplissez **Name** (pour vous seulement), **Game account email** et **Game account password**. La connexion par Steam n'est pas possible : le compte de jeu doit avoir son propre e-mail et son propre mot de passe.
4. Choisissez le **Game realm**. Pour POE2, gardez **Texas (US)**, marqué **Best**. Un royaume hors des États-Unis rend les achats beaucoup plus lents, et le panneau vous demande de le confirmer.
5. Laissez coché **Save this password so the account can sign itself back in**. Sans cela, vous tapez le mot de passe à chaque démarrage et après chaque session perdue.
6. Appuyez sur **Add account**, puis **Start**.
7. Si la carte affiche **Code needed**, tapez dans **Sign-in code** le code que le jeu a envoyé par e-mail et appuyez sur **Send the code**.
8. Si elle affiche **Character needed**, appuyez sur le personnage à jouer.
9. Attendez **Online**.

<a name="tradenode-first-search"></a>

### Ajouter la première recherche

1. Copiez le **POESESSID** du même compte de jeu. Voir [comment le copier](Trade-Cookies-FR#copy). Pour POE2, copiez-le depuis pathofexile2.com, pour POE1 depuis www.pathofexile.com. Restez connecté là-bas : la déconnexion rend le POESESSID inutilisable.
2. Ouvrez **Trade**, ouvrez le compte et collez la valeur dans **POESESSID** dans son en-tête. Cliquez hors du champ pour enregistrer.
3. Sur le site de trade, construisez une recherche précise avec une limite de prix et copiez son adresse.
4. Dans **Trade**, appuyez sur **Add a search** (la loupe avec un plus), collez l'adresse dans **Live search address** et appuyez sur **Save and close**.
5. Vérifiez le [rangement automatique](#tradenode-auto-stash) et **Minimum gold**. Sur un nouveau compte, le rangement automatique est activé et peut utiliser n'importe quel onglet du coffre, et **Minimum gold** vaut 50 000. Avec moins d'or, le compte est arrêté.
6. Appuyez sur **Start this search**. Elle fonctionne quand elle affiche **Monitoring**.
7. Après le premier essai, appuyez sur **Trade log of this account** et lisez le résultat.

Commencez avec une seule recherche. Ajoutez-en d'autres quand les achats aboutissent.

[Retour au sommaire](#contents)

<a name="tradenode-switches"></a>

## Activer ou désactiver n'importe quelle fonction

Les réglages s'enregistrent tout seuls, sauf indication contraire dans le tableau.

| Fonction | Activer | Désactiver |
|---|---|---|
| Un compte de jeu | **Game accounts** → **Start** | **Stop & release** |
| Une recherche | **Trade** → **Start this search** sur sa ligne | **Stop this search** |
| Toutes les recherches d'un compte ou d'un groupe | **Start every search of this account**, **Start every search in this group** | Le même bouton tant que l'une d'elles tourne |
| Reconnexion automatique | Cocher **Save this password so the account can sign itself back in** ; mettre **Attempts after a session drop** au-dessus de 0 | Mettre **Attempts after a session drop** à 0 |
| Planning | **Game accounts** → **Schedule** → **Manual** ou **Auto**, **Save schedule** | **Off**, **Save schedule** |
| Filtre de monnaie | **Edit this search** → **Enable currency filter** | Le décocher |
| Search refresh d'une recherche | **Edit this search** → **Also refresh this search** | Le décocher |
| POESESSID propre d'un groupe | **Group settings** → **POESESSID for this group** | **Remove this group’s POESESSID** |
| IP propre d'un groupe | **Group settings** → **Group IP** → **Auto** ou une IP | **Common IP** |
| **Force Teleport** | Le cocher dans les réglages de trade du compte | Le décocher |
| Rangement automatique | **Deposit the backpack into the stash after buying** | Le décocher |
| Une case protégée | Appuyer sur la case sous **Protected inventory slots** | Appuyer sur une case précédente, ou **Clear all** |
| Monnaie dans une case protégée | Clic droit sur la case (appui long sur téléphone) → choisir la monnaie → **Apply** | Clic droit → **Clear** |
| Arrêt quand l'or est bas | **Minimum gold** au-dessus de 0 | 0 |
| Mise en boutique d'une recherche (POE2) | **Edit this search** → **List the bought item in my shop** | Le décocher |
| Mise en boutique d'un groupe (POE2) | **Group settings** → **Shop listing for this group** | Le décocher |
| Fenêtre du coffre (POE2) | **Show stash** dans l'en-tête du compte | Le décocher |
| Currency Exchange (POE2) | **Currency Exchange** → **Options** → **The rules run on this account**, et au moins une règle activée. La case est cochée au départ | La décocher |
| Marché sans trade (POE2) | **Start exchange only** | **Turn trading back on** |
| Un assistant que vous avez acheté | **Helpers** → **Use this helper for my purchases** | Le décocher |
| Un emplacement Super Helper | **Helpers** → **Use this slot for my purchases** | Le décocher |
| Renouvellement automatique d'un abonnement | **Billing** → **Renew POE2 automatically from my balance**, de même pour POE1 | Le décocher |
| Renouvellement automatique d'une IP supplémentaire | **Auto-renew** sur l'IP | Le décocher |
| Messages à propos d'un événement | **Notifications** → cocher l'événement dans la colonne Discord, Telegram ou notification contextuelle | Le décocher |
| Notifications contextuelles dans le panneau | **Show pop-ups on this panel** | Le décocher |
| Connexion à deux facteurs | **Settings** → **Set up authenticator** | **Turn off two-factor** |

Les assistants inclus dans votre abonnement n'ont pas d'interrupteur : ils sont utilisés tout seuls.

[Retour au sommaire](#contents)

<a name="tradenode-easy"></a>
<a name="tradenode-overview"></a>

## Vue d'ensemble et statistiques

**Overview** est la première page du panneau. Elle contient le choix **TradeNode game**, l'état de votre abonnement, la liste de vérification de la configuration (POE2) et **Purchase statistics**.

**Purchase statistics** couvre les 15 derniers jours du jeu choisi : essais, achats, échecs, taux de réussite, temps moyen, où vous achetez, par quoi les achats sont passés, ce que vous avez dépensé et l'activité par jour.

Comment il compte :

- Les annonces ignorées ne sont pas des essais.
- Un achat qu'un autre client de TradeNode a fait en premier n'est pas compté comme un échec de votre part.
- Les comptes que vous avez supprimés sont toujours inclus.
- L'historique effacé avec **Clear Trade Logs** n'est pas compté.

Le panneau se met à jour tout seul. Vous n'avez pas à le recharger.

Le menu : **Overview**, **Game accounts**, **Trade**, **Currency Exchange** (POE2), **Notifications**, **Billing**, **Helpers**, **Settings**, **Changelog**.

[Retour au sommaire](#contents)

<a name="tradenode-accounts"></a>

## Comptes de jeu

Vous pouvez enregistrer jusqu'à 10 comptes de jeu pour chaque jeu. Un seul compte d'un jeu tourne à la fois, avec l'un de ses personnages. À partir de deux, le panneau affiche des tuiles ; **Runs now** marque celui qui tourne.

Deux comptes d'un même jeu ne tournent jamais ensemble, même avec deux abonnements. Un second abonnement sert à l'autre jeu : alors un compte POE2 et un compte POE1 tournent en même temps.

- En ajouter un autre : remplissez à nouveau **Add a game account**.
- En faire tourner un autre : appuyez sur **Stop & release** sur celui qui tourne, attendez **Stopped**, appuyez sur **Start** sur l'autre. Ou utilisez le [Planning](#tradenode-schedule).
- L'autre est refusé parce que le compte précédent "is finishing its last work" (termine son dernier travail) : appuyez à nouveau sur **Start** après 10 secondes. Toujours refusé après deux minutes : démarrez encore une fois le compte qui a tourné en dernier, avec ses recherches désactivées, arrêtez-le quand il est **Online**, puis démarrez celui que vous voulez. [Pas à pas](#tradenode-last-work).
- En remplacer un : appuyez sur **Stop & release**, puis **Delete**. Ses données de connexion enregistrées sont supprimées avec lui. Le compte suivant que vous ajoutez pour ce jeu démarre avec une copie de ses réglages, groupes et recherches, désactivés. Le POESESSID n'est pas copié : collez celui du nouveau compte. Vérifiez la ligue des recherches avant de les démarrer.
- Garder les deux comptes et emporter les recherches : [exportez-les et importez-les](#tradenode-import) dans l'autre compte.
- Jouer un autre personnage : appuyez sur **Choose a different character next time** sur le compte en cours, puis **Stop & release** et **Start**. Le panneau demande quel personnage utiliser. Sur un compte arrêté, videz à la place le champ **Character** dans **Account & session**.
- Changer le nom, le royaume, l'e-mail ou le mot de passe : arrêtez le compte et ouvrez **Account & session**. Les changements s'enregistrent tout seuls. Pour un compte enregistré, vous n'avez rien à y remplir : **New game account email** et **New password** sont toujours affichés vides, et un champ vide garde la valeur enregistrée. Seul **Name** ne doit pas être vide. Si le panneau dit "Enter a name of 1–64 characters" (saisissez un nom de 1 à 64 caractères), rechargez la page et le nom enregistré revient ; d'ici là, **Start** est refusé.
- Supprimer le mot de passe enregistré : arrêtez le compte et appuyez sur **Forget the saved password**. Après cela, le compte ne peut plus se reconnecter tout seul.

Si **Stop & release** ne fait rien, ou que le bouton revient, rechargez la page et appuyez à nouveau.

<a name="tradenode-last-work"></a>

### Un compte termine son dernier travail

Un abonnement fait tourner un compte à la fois, il passe donc d'un compte à l'autre : entre vos comptes d'un même jeu, et entre POE2 et POE1 quand un seul abonnement sert aux deux. Juste après **Stop & release**, le panneau peut refuser **Start** sur le compte suivant : "The account that used your subscription before is finishing its last work." (Le compte qui utilisait votre abonnement avant termine son dernier travail.) Il s'agit du compte qui a tourné en dernier, quel que soit son jeu.

C'est normal pendant quelques secondes : appuyez à nouveau sur **Start** après 10 secondes. Si un achat était en cours quand vous avez appuyé sur **Stop & release**, le compte le termine d'abord, et cela prend un peu plus de temps.

Toujours refusé après deux minutes :

1. Dans **Trade**, sur le compte qui a tourné en dernier, appuyez sur **Stop every search of this account**. Sinon, ses recherches recommencent à acheter dès qu'il est **Online**. 10 minutes après l'arrêt, elles se désactivent d'elles-mêmes : laissez-les alors désactivées. Si le compte est de l'autre jeu, choisissez d'abord ce jeu : **Overview** → **TradeNode game**.
2. Dans **Game accounts**, appuyez sur **Start** sur ce compte et attendez qu'il affiche **Online**.
3. Appuyez sur **Stop & release** et attendez qu'il affiche **Stopped**.
4. Appuyez sur **Start** sur le compte que vous voulez. Si le message apparaît encore une fois, appuyez à nouveau sur **Start** après 10 secondes.

Si cela n'aide pas, écrivez au support en nommant les deux comptes.

<a name="tradenode-account-states"></a>

### États d'un compte

| État | Ce que cela signifie | Quoi faire |
|---|---|---|
| **Stopped** | Le compte ne tourne pas. | Appuyez sur **Start**. |
| **Starting** | Il se connecte. En général moins d'une minute. | Attendez. |
| **Code needed** | Le jeu a envoyé un code par e-mail. | Saisissez-le dans **Sign-in code**, appuyez sur **Send the code**. |
| **Character needed** | Le jeu demande quel personnage jouer. | Appuyez sur le personnage. La liste peut mettre quelques secondes. |
| **Password needed** | Le mot de passe est à nouveau nécessaire et n'est pas enregistré. | Saisissez-le et appuyez sur **Sign in**. |
| **Online** | Le personnage est dans le jeu. | Rien. Les recherches peuvent tourner. |
| **Failed** | La connexion ou la session a échoué. La carte affiche la raison. | Lisez la raison, vérifiez l'e-mail, le mot de passe et le royaume, appuyez sur **Stop & release**, puis **Start**. |
| **Blocked** | Il ne réessaiera pas tout seul. La carte affiche la raison. | Corrigez la raison, appuyez sur **Stop & release**, puis **Start**. |
| **Out of touch** | Le panneau a perdu le contact avec le serveur qui fait tourner le compte. Vous voyez le dernier état connu. | Attendez : il revient tout seul. Si cela dure, écrivez au support. |

**Recent activity** sur la carte liste ce qui s'est passé. L'onglet **Session** montre les connexions et déconnexions, **Trade** les achats et les arrêts. Les notes sur le trade, les démarrages et les arrêts restent 7 jours, les autres 24 heures. **Clear** ne vide que l'onglet où vous êtes.

<a name="tradenode-relogin"></a>

### Reconnexion automatique

Quand la session de jeu tombe, le compte se reconnecte tout seul. Vous n'avez pas à appuyer sur **Start** à chaque fois. Une coupure de temps en temps est normale : les serveurs du jeu mettent fin à des sessions, et après un voyage qui a échoué chez le vendeur, le compte peut aussi devoir se reconnecter.

Deux réglages sur la carte du compte dans **Game accounts**, sous **Automatic re-sign-in** :

- **Attempts after a session drop** : de 0 à 20, 3 au départ. 0 le désactive. Si le compte reste souvent hors ligne, augmentez-le.
- **Wait between attempts** : de 3 à 120 secondes, 10 au départ.

Cela ne fonctionne pleinement qu'avec un mot de passe enregistré. Un code ou un choix de personnage demandé par le jeu a encore besoin de vous : la carte l'indique et un message **Waiting for you** est envoyé.

Pendant ce temps, les recherches en cours attendent en **Paused**. Si le personnage n'est pas revenu dans le jeu en 10 minutes, les recherches sont désactivées et vous recevez un message **Searches stopped**. Redémarrez-les vous-même. Sur POE1, le temps pendant lequel le compte se reconnecte ne compte pas.

Il n'est pas revenu tout seul ? Ouvrez **Recent activity** → **Session** sur la carte et cherchez la raison :

| Raison | Quoi faire |
|---|---|
| Tous les essais ont été utilisés. Le décompte ne repart qu'après que le compte a été dans le jeu pendant une minute. | Appuyez sur **Start**. Augmentez **Attempts after a session drop**. |
| **Attempts after a session drop** vaut 0 | Mettez-le au-dessus de 0, appuyez sur **Start**. |
| Le mot de passe n'est pas enregistré, ou un code ou un personnage est nécessaire | Répondez sur la carte. Enregistrez le mot de passe. |
| Quelqu'un s'est connecté au compte | Quittez le jeu là-bas, appuyez sur **Start**. |
| Le jeu limite les connexions | Attendez quelques minutes, puis appuyez une fois sur **Start**. |
| Le texte dit que le terrain de la zone n'a jamais été appris | Le personnage se trouve dans un endroit où le service ne peut pas entrer. Dans le client du jeu, amenez-le dans son propre repaire, quittez le jeu, appuyez sur **Start**. |

S'il tombe encore et encore sans raison visible, écrivez au support avec le texte et l'heure.

<a name="tradenode-play-yourself"></a>

### Jouer le compte vous-même

1. Appuyez sur **Stop & release** et attendez **Stopped**.
2. Jouez. Vos recherches attendent en **Paused**.
3. Quittez le jeu et appuyez sur **Start**.

Si le compte est de retour dans le jeu en moins de 10 minutes, les recherches continuent. Sinon, elles sont désactivées et vous les redémarrez.

Si vous vous connectez au jeu sans arrêter d'abord le compte, le jeu met fin à la session TradeNode, et un achat en cours peut être perdu. Avec un planning activé, **Stop & release** ne tient que jusqu'au début de la plage suivante.

[Retour au sommaire](#contents)

<a name="tradenode-schedule"></a>

## Planning

La carte **Schedule** dans **Game accounts** démarre et arrête vos comptes du jeu choisi à des heures fixes, chaque jour. Les heures sont dans le fuseau horaire de votre navigateur.

1. Choisissez le mode : **Off**, **Manual** ou **Auto**.
2. **Manual** : appuyez sur **Add a window** pour un compte et choisissez **From** et **To**. Une plage dure au moins 30 minutes, peut passer minuit, et un compte peut en avoir jusqu'à 6.
3. **Auto** : la journée est partagée à parts égales entre les comptes, à partir de 00:00. Changez l'ordre avec les flèches. Décochez **Takes part** pour écarter un compte.
4. Appuyez sur **Save schedule**. Il prend effet en moins d'une minute. **Undo changes** abandonne ce que vous n'avez pas enregistré.

Un compte doit être marqué **Ready**. S'il affiche **Sign in once first** : enregistrez son mot de passe, appuyez sur **Start** à la main, saisissez le code, choisissez le personnage, attendez **Online**, puis arrêtez-le.

Bon à savoir :

- **Stop & release** tient jusqu'au début de la plage suivante.
- Pendant une plage, vous ne pouvez pas démarrer à la main un autre compte du même jeu.
- Un compte démarré à la main pendant un temps libre tourne jusqu'à la plage suivante.
- Avec un seul abonnement, les plages POE1 et POE2 ne peuvent pas se chevaucher, et **Auto** prend toute la journée.

<a name="tradenode-schedule-failed"></a>

### Une connexion planifiée a échoué

Vous recevez le message **Scheduled sign-in failed**. Rien d'autre ne démarre pendant cette plage. Le compte suivant démarre à son heure.

| Raison | Quoi faire |
|---|---|
| Pas de mot de passe enregistré | Enregistrez le mot de passe sur la carte du compte. |
| Pas en ligne en moins de 10 minutes | Ouvrez la carte : un code, un personnage ou un mot de passe est peut-être nécessaire. Le compte attend votre réponse jusqu'à la fin de la plage. |
| La connexion s'est terminée | Lisez la raison sur la carte, corrigez-la et appuyez une fois sur **Start** à la main. |
| L'abonnement n'est pas actif ou est gelé | Voir [Facturation](#tradenode-subscriptions). Pour cette raison, aucun message n'est envoyé : la carte **Schedule** l'indique. |
| L'abonnement est utilisé par l'autre jeu | Arrêtez le compte de l'autre jeu, séparez les plages, ou ajoutez un abonnement pour ce jeu. |
| Le compte précédent était encore en train de s'arrêter, ou le serveur ne pouvait pas le prendre | Le planning continue d'essayer tant que la plage dure. Si le compte n'arrive toujours pas en ligne, appuyez sur **Start** à la main. Si cela se répète, écrivez au support. |

[Retour au sommaire](#contents)

<a name="tradenode-searches"></a>

## Recherches et groupes

Tout ici est dans **Trade**, dans le panneau du compte de jeu. Les boutons sont des icônes : gardez le pointeur sur l'une pour voir son nom. Les réglages s'enregistrent tout seuls.

<a name="tradenode-add-search"></a>

### Ajouter et démarrer une recherche

1. Appuyez sur **Add a search** et collez l'adresse dans **Live search address**.
2. Facultatif : **Description** (vous seul la voyez) et **Group**.
3. Appuyez sur **Save and close**, puis **Start this search**.

Adresses acceptées :

| Jeu | Adresse |
|---|---|
| POE2 | `https://pathofexile2.com/trade/search/poe2/<league>/<search>` |
| POE1 | `https://www.pathofexile.com/trade/search/<league>/<search>` |

- Le site de trade de Path of Exile 2 a déménagé sur pathofexile2.com. Une adresse copiée de l'ancien (www.pathofexile.com/trade2) est toujours acceptée, mais un POESESSID de là-bas ne l'est pas : voir [POESESSID](#tradenode-poesessid).
- La ligue dans l'adresse doit être la ligue de votre personnage.
- Une recherche d'un jeu ne peut pas être ajoutée à un compte de l'autre.
- Si le panneau dit que l'adresse est trop longue, retirez quelques filtres sur le site de trade et copiez la nouvelle adresse.
- Une recherche ne démarre que tant que le personnage est **Online**.
- **Edit this search** la modifie, **Log for this search** montre ses essais, **Remove this search** la supprime.

Gardez chaque recherche précise et fixez la limite de prix sur le site de trade. Il n'y a pas de plafond de dépenses.

<a name="tradenode-same-item"></a>

### Deux recherches trouvent le même objet

Elles ne se gênent pas, et rien n'est acheté deux fois. Un compte s'occupe d'un objet à la fois. La recherche qui signale l'objet en premier lance le voyage, et le même objet venant d'une autre recherche est ignoré. Vous n'avez pas à en supprimer une.

Un objet qui apparaît pendant que le compte est occupé par un autre achat :

- POE2 : le plus récent est gardé et essayé dès que le compte est de nouveau prêt, si seulement quelques secondes ont passé. Les autres sont ignorés.
- POE1 : il est ignoré.

Des recherches moins nombreuses et plus précises laissent donc le compte libre pour les objets que vous voulez le plus.

<a name="tradenode-limits"></a>

### Combien de recherches

- 20 recherches tournent à la fois sur chaque adresse IP, et 20 avec chaque POESESSID. Votre abonnement apporte une adresse IP.
- Pour en faire tourner plus, un groupe a besoin à la fois d'une [IP supplémentaire](#tradenode-ips) et de son propre POESESSID. L'un sans l'autre ne sert à rien.
- Un compte conserve jusqu'à 100 groupes. Jusqu'à 10 d'entre eux peuvent avoir leur propre POESESSID.
- Le panneau montre combien de recherches le compte peut conserver, sous la forme « … of … searches », sous la liste. Les recherches arrêtées comptent aussi. C'est le nombre que vous pouvez conserver, pas celui qui tourne à la fois. Vous n'avez pas à le remplir : quelques bonnes recherches suffisent. Un compte peut conserver jusqu'à 180 recherches. S'il en a déjà plus, il les garde toutes, mais vous ne pouvez en ajouter une nouvelle que lorsqu'il en reste moins de 180.
- Un client peut avoir jusqu'à 8 IP supplémentaires.

Le site de trade lui-même autorise environ 20 recherches en direct par POESESSID. Une recherche en direct ouverte dans votre navigateur avec le même POESESSID prend l'une de ces places : fermez-la.

<a name="tradenode-poesessid"></a>

### POESESSID

Le POESESSID dans l'en-tête du compte doit appartenir au même compte de jeu que celui que TradeNode connecte. Copiez seulement la valeur : voir [comment la copier](Trade-Cookies-FR#copy).

- Pour POE2, copiez-le depuis pathofexile2.com, pour POE1 depuis www.pathofexile.com.
- Le trade de Path of Exile 2 a déménagé de www.pathofexile.com vers pathofexile2.com. Un POESESSID de l'ancien site ne fonctionne plus pour POE2 : les recherches ou les voyages finissent en **POESESSID refused**. Connectez-vous sur pathofexile2.com, copiez-en un nouveau et collez-le dans l'en-tête du compte et dans chaque groupe qui a le sien.
- Cliquez hors du champ pour enregistrer. Le bouton en forme d'œil montre la valeur enregistrée. Vider le champ la supprime.
- Restez connecté au site de trade dans le navigateur d'où vous l'avez copié. Vous y déconnecter met fin au POESESSID.
- Si le site de trade le refuse plus tard, par exemple après une mise à jour du jeu, reconnectez-vous là-bas et copiez-en un nouveau.

Un groupe peut avoir son propre POESESSID, venant d'un autre compte de trade : ouvrez **Group settings** et collez-le dans **POESESSID for this group**. Les recherches en direct du groupe l'utilisent. Les achats sont toujours faits par le compte de jeu connecté. **Remove this group’s POESESSID** l'efface ; le panneau avertit d'abord si des recherches devaient s'arrêter.

Une clé grise dans l'en-tête du groupe signifie qu'il a son propre POESESSID. Une clé rouge signifie que le site de trade l'a refusé : collez-en un nouveau et redémarrez le groupe. Voir aussi [POESESSID de groupe](Trade-Cookies-FR#group-poesessid).

<a name="tradenode-groups"></a>

### Groupes

- **Add a group** en crée un. Les noms doivent être différents.
- **Start every search in this group** démarre toutes ses recherches. Tant que l'une tourne, le même bouton les arrête.
- Faites glisser une recherche sur l'en-tête d'un groupe pour l'y déplacer, ou sur **Ungrouped** pour l'en sortir. Faites glisser un groupe par sa poignée pour changer l'ordre.
- **Group settings** (l'engrenage) contient **Name**, **POESESSID for this group**, **Group IP** quand vous avez une IP supplémentaire, **Shop listing for this group** (POE2), **Export group** et **Delete group and its searches**.
- La suppression demande une confirmation : **Delete group** supprime le groupe avec ses recherches, **Keep it** annule.

<a name="tradenode-currency-filter"></a>

### Filtre de monnaie

1. Ouvrez **Edit this search** et cochez **Enable currency filter**. La première fois, lisez l'avertissement et appuyez sur **I understand**.
2. Appuyez sur **+ Add currency** pour chaque monnaie avec laquelle vous payez, jusqu'à 8.
3. Réglez **Min** et **Max**. 0 signifie aucune limite. Les deux bornes sont incluses.
4. Cochez **Apply** sur chaque ligne que vous voulez utiliser.

Un objet dont le prix est dans une monnaie sans ligne cochée n'est pas acheté. La recherche reçoit quand même ces offres : cela ne remplace donc pas les filtres du site de trade. Une recherche trop large peut toujours être **Rate limited**.

Le filtre ne ralentit pas le trajet vers le vendeur : le prix arrive avec l'offre, que TradeNode lit de toute façon. Mais une offre refusée par le filtre doit quand même être lue, et l'offre suivante du même compte attend pendant ce temps. Fixez donc aussi votre limite de prix dans la recherche sur le site de trade, et gardez ce filtre comme sécurité.

Pour le désactiver, décochez **Enable currency filter**.

<a name="tradenode-force-teleport"></a>

### Force Teleport

**Force Teleport** est une case dans les réglages de trade du compte. Elle est cochée sur un nouveau compte. Sur POE1, elle n'apparaît que quand elle est proposée. TradeNode a toujours cette fonction.

- **Désactivé** : le personnage demande un voyage ordinaire. Si le jeu répond qu'un autre acheteur est déjà en train d'acheter l'objet, il redemande une fois et y va quand même. Le journal affiche alors **Travel requests: 2**.
- **Activé** : il demande tout de suite à y aller quand même, sans la demande ordinaire.

De tels objets sont donc essayés dans les deux cas. Cela ne fait pas de l'objet le vôtre : c'est en général le premier acheteur qui l'a. La désactiver ne vous donne pas plus d'objets non plus : dans nos données, nous n'avons vu aucune différence.

Le risque est pour vous. Le programme POEFixer avertit à propos de la même fonction : elle peut conduire à un bannissement définitif du compte de jeu.

<a name="tradenode-search-refresh"></a>

### Search refresh

Une recherche en direct n'apprend l'existence d'une annonce qu'au moment où le site de trade la signale. Avec Search refresh, TradeNode répète aussi la recherche tout seul, comme si vous appuyiez sur Search sur le site de trade, toutes les quelques secondes et jusqu'à une fois par minute, et achète les annonces qui viennent d'apparaître.

- C'est un second regard, pas un regard plus rapide. La recherche en direct reste activée et apprend toujours la plupart des annonces en premier. Search refresh attrape celles qu'elle a manquées.
- Seules les nouvelles annonces sont achetées : celles mises en vente dans les dernières minutes. Ce qui était déjà en vente au début de l'actualisation est ignoré.
- Après une interruption de plus de 10 minutes (une attente, ou le compte hors du jeu), il recommence à zéro. Ce qui a été mis en vente pendant l'interruption est ignoré aussi.
- La recherche garde sa place parmi les 20 recherches qui tournent. Search refresh ne prend pas de place en plus.
- Le [filtre de monnaie](#tradenode-currency-filter) de la recherche s'applique aussi à ces annonces.

Pour l'activer :

1. Ouvrez **Edit this search**.
2. Cochez **Also refresh this search**. Cela s'enregistre tout seul.
3. Démarrez la recherche et le compte, s'ils sont arrêtés. Search refresh tourne tant que le personnage est dans le jeu.

Une seule recherche peut être actualisée sur chaque adresse IP, car le site de trade limite la fréquence à laquelle une recherche peut être répétée :

- Les recherches sans groupe et les groupes sans IP propre utilisent l'IP de votre abonnement : ils ont donc une seule recherche actualisée pour eux tous.
- Chaque groupe avec sa propre [IP supplémentaire](#tradenode-ips) peut en avoir une de plus.
- Cocher l'interrupteur sur une autre recherche de la même IP y déplace Search refresh. La ligne sous l'interrupteur nomme la recherche qui l'a en ce moment.
- TradeNode choisit la fréquence des vérifications d'après les limites qu'indique le site de trade, et ralentit tout seul. Vous ne pouvez pas la régler.
- Chercher sur le site de trade dans votre navigateur avec le même compte consomme le même quota. Les vérifications ralentissent pendant ce temps.
- Une recherche précise fonctionne le mieux : chaque vérification ne voit que les 100 annonces les plus récentes de la recherche.

Une recherche actualisée porte une étiquette sous son état. Gardez le pointeur sur l'étiquette pour en lire plus. Quand Search refresh attend ou échoue, la ligne sous **Also refresh this search** dit aussi pourquoi.

| Étiquette | Ce que cela signifie | Quoi faire |
|---|---|---|
| "every 12 s" (toutes les 12 s), verte | Search refresh vérifie, à peu près à ce rythme. L'étiquette montre aussi la dernière vérification, combien de nouvelles annonces ont été trouvées et combien ont été achetées. | Rien. |
| La même, jaune | Autre chose utilise les recherches de cette IP ou de ce POESESSID sur le site de trade, par exemple un onglet du navigateur. Les vérifications sont plus lentes. | Fermez les onglets du site de trade qui utilisent ce compte. |
| **Refresh** | Il démarre, la recherche est arrêtée, ou le compte est hors du jeu. | Démarrez la recherche et le compte. |
| **Refresh paused** | Le compte ne peut pas acheter pour le moment. Ou le site de trade limite le nombre d'annonces qu'on peut ouvrir, et la recherche en direct passe d'abord. | Rien. Il reprend tout seul. |
| **Refresh waits** | Le site de trade a demandé de ralentir. L'étiquette dit quand les vérifications reprennent. | Attendez. Arrêter et démarrer ne raccourcit rien. |
| **Refresh failed** | Search refresh ne fonctionne pas. L'étiquette dit pourquoi. | Voir ci-dessous. |

**Refresh failed**, selon ce que dit l'étiquette :

- Le site de trade n'a pas accepté cette recherche, ou le lien est dans un ancien format : ouvrez le lien sur le site de trade, appuyez là-bas sur Search et collez la nouvelle adresse dans **Live search address**.
- Le site de trade a refusé la demande de recherche : il réessaie tout seul. Si cela dure, collez un nouveau [POESESSID](#tradenode-poesessid).
- Le site de trade ne répond pas aux demandes de recherche : il réessaie tout seul.
- La recherche n'est pas connectée : regardez l'état de la recherche dans [États d'une recherche](#tradenode-search-states).

Les mêmes problèmes sont notés dans **Recent activity** → **Trade** sur la carte du compte, de même que chaque nouvelle annonce que Search refresh va acheter.

L'interrupteur est grisé quand il ne peut pas être activé. La ligne en dessous dit pourquoi :

- "Your trade node needs an update for search refresh" (votre nœud de trade a besoin d'une mise à jour) : le serveur de votre compte est en cours de mise à jour. Réessayez plus tard.
- "Search refresh is switched off for now" (Search refresh est désactivé pour l'instant) : nous l'avons désactivé pour tout le monde pendant un moment. Votre choix est conservé et s'applique de nouveau ensuite.
- "Search refresh is not available for Path of Exile 1 yet" (Search refresh n'est pas encore disponible pour Path of Exile 1) : il ne fonctionne que pour POE2 pour l'instant.

<a name="tradenode-import"></a>

### Exporter et importer des recherches

Les recherches appartiennent à un compte de jeu. Pour les emporter vers un autre, exportez-les là et importez-les ici. Vous n'avez pas à les ajouter à la main.

1. Dans **Trade**, sur l'ancien compte, appuyez sur **Export all groups and searches**. Un fichier est enregistré. Faites-le avant de supprimer un compte.
2. Sur le nouveau compte, appuyez sur **Import searches**, choisissez le fichier et appuyez sur **Import**.
3. Collez le POESESSID du nouveau compte dans son en-tête, et de nouveau dans chaque groupe qui avait le sien.
4. Vérifiez les ligues, puis démarrez les recherches.

Le fichier contient les groupes, les adresses des recherches, leurs descriptions et leurs filtres de monnaie. Il ne contient ni POESESSID, ni mise en boutique, ni IP d'un groupe, ni réglages de rangement automatique, ni compteurs.

- **Export group** enregistre un seul groupe.
- **Import searches** prend aussi du texte collé, y compris le texte que copie l'export de POEFixer.
- Les recherches que le compte a déjà, et les recherches de l'autre jeu, sont ignorées.
- Les recherches importées sont arrêtées. Démarrez-les vous-même.
- Un import qui dépasserait les limites du compte est refusé. Importez-en moins.

<a name="tradenode-counters"></a>

### Compteurs

Chaque recherche, groupe et compte compte les voyages, les achats et les échecs. Le taux de réussite est le nombre d'achats divisé par le nombre de voyages. **Clear this search’s counters** et **Clear these totals** les remettent à zéro : appuyez deux fois. Cela ne touche pas aux Trade Logs.

<a name="tradenode-search-states"></a>

### États d'une recherche

| État | Ce que cela signifie | Quoi faire |
|---|---|---|
| **Monitoring** | La recherche est en direct et attend des annonces. | Rien. |
| **Buying** | Un achat est en cours. | Rien. |
| **Connecting** | Elle se connecte. Plusieurs recherches se connectent l'une après l'autre, à quelques secondes d'intervalle. | Attendez. |
| **Reconnecting** | Le site de trade a coupé la connexion. | Attendez, elle se reconnecte toute seule. |
| **Paused** | Le personnage n'est pas dans le jeu, ou est en train de revenir. | Démarrez le compte si vous l'avez arrêté. Au bout de 10 minutes, la recherche est désactivée. |
| **Idle** | La recherche est activée, mais le trade est suspendu ou le personnage est hors du jeu. | Lisez le bandeau au-dessus des recherches : [Trade arrêté](#tradenode-stopped). |
| **Waiting for a free slot** | Le site de trade a refusé une recherche en direct de plus avec ce POESESSID. | Fermez les recherches en direct avec lui dans les onglets du navigateur et les autres programmes. La recherche démarre toute seule. |
| **Rate limited** | Le site de trade a demandé de ralentir. L'attente peut durer jusqu'à environ une heure. | Attendez. Redémarrer les recherches ne la raccourcit pas. Utilisez des recherches moins nombreuses et plus précises. |
| **POESESSID refused** | Le site de trade n'a pas accepté le POESESSID. | Copiez-en un nouveau, collez-le dans l'en-tête ou dans le groupe, redémarrez la recherche. |
| **No POESESSID** | Ni le compte ni le groupe n'en a. | Collez-le. |
| **Search not found** | Le site de trade ne connaît pas cette recherche, souvent après la fin d'une ligue. | Ouvrez l'adresse dans votre navigateur. Refaites la recherche et collez la nouvelle adresse. |
| **Address unavailable** | L'adresse IP du groupe ne peut pas être utilisée pour le moment. | Dans **Group settings**, mettez **Group IP** sur **Auto** ou sur une autre IP. Si cela se répète, écrivez au support. |
| **Connection error** | La connexion a échoué. | Attendez, elle réessaie. Si cela dure, écrivez au support. |
| **Stopped** | La recherche est désactivée. | Appuyez sur **Start this search**. |

Le mot en haut du compte le résume : **Buying** signifie que le trade est activé, pas qu'un achat est en cours à cet instant. **Held** et un **Stopped** rouge ont un bandeau qui dit pourquoi.

Les recherches affichent **Monitoring**, mais peu d'objets arrivent : ouvrez l'une d'elles sur le site de trade comme une recherche ordinaire. Si de nouveaux objets y apparaissent sans cesse, le site de trade n'en transmet qu'une partie aux recherches en direct. Cela arrive parfois, à tout le monde. Laissez les recherches tourner, cela s'arrête tout seul. Dans ces moments, [Search refresh](#tradenode-search-refresh) donne un second regard à une recherche sur chaque IP.

Le site de trade redémarre ses recherches en direct de temps en temps, souvent une fois par jour vers 03:00 UTC. Toutes les recherches perdent alors la connexion en même temps, et beaucoup affichent **Rate limited** pendant environ une heure. Elles reviennent toutes seules. Un nouveau POESESSID, ou un arrêt suivi d'un démarrage, ne raccourcit rien.

[Retour au sommaire](#contents)

<a name="tradenode-auto-stash"></a>

## Rangement automatique et or

Ces réglages sont dans le bloc **Auto-stash** du compte dans **Trade**. Un changement s'applique sans arrêter le compte.

Un nouveau compte démarre avec le rangement automatique activé : il dépose quand le sac est rempli à plus de 10 %, aucun onglet n'est nommé, et **Use any tab with room** est choisi. Les achats peuvent donc arriver dans n'importe lequel de vos onglets tant que vous n'avez pas nommé les vôtres. Si vous avez supprimé auparavant un compte de ce jeu, le nouveau a plutôt les réglages de ce compte.

<a name="tradenode-stash-setup"></a>

### Activer le rangement automatique

1. Cochez **Deposit the backpack into the stash after buying**.
2. Réglez **Deposit when the backpack is over**, de 10 à 80 %.
3. Sous **Deposit into**, choisissez **Your own stash** ou **The guild stash**.
4. Ajoutez les noms des onglets, dans l'ordre d'utilisation, dans **Deposit into these stash tabs**. Jusqu'à 20 noms dans chaque liste. Tapez-les comme dans le jeu.
5. Sous **When the target tabs are full**, choisissez **Stop and tell me** ou **Use any tab with room**.

Le personnage rentre chez lui après chaque achat. Le dépôt se fait là.

Pour le désactiver, décochez la première case. Les objets achetés restent alors dans le sac, et le trade s'arrête quand il n'a plus de place pour l'objet suivant.

Deux autres réglages :

- **Wait between items** : de 30 à 1000 ms entre deux déplacements vers le coffre, 100 au départ. Laissez 100. Ce réglage ne ralentit pas l'achat lui-même, mais rien n'est acheté pendant que le compte range des objets : une valeur plus élevée coûte donc du temps. Une valeur plus basse n'en fait gagner que très peu.
- **Give a purchase this long to confirm** : de 1 à 60 secondes, 10 au départ. Il limite aussi l'attente de l'ouverture de la boutique du vendeur, qui n'est jamais inférieure à 3 secondes. Il s'applique aussi avec le rangement automatique désactivé. Si des achats finissent en `purchase_timeout` et que la ligne ouverte affiche **Buy attempts** 1 ou plus, augmentez-le. Quand aucune boutique n'est apparue, un délai plus long n'aide pas.

<a name="tradenode-protected-cells"></a>

### Garder et réapprovisionner la monnaie dans le sac

Les cases protégées ne sont jamais déposées. Utilisez-les pour la monnaie avec laquelle vos recherches paient.

1. Sous **Protected inventory slots**, appuyez sur une case. Elle et toutes les cases avant elle sont protégées, colonne par colonne. Jusqu'à 48 cases ; douze cases en bas à droite restent toujours libres pour les achats.
2. Sur POE1, nommez d'abord les onglets de réapprovisionnement (étape 4).
3. Faites un clic droit sur une case protégée (sur téléphone, un appui long), choisissez la monnaie dans la liste, saisissez la quantité et appuyez sur **Apply**. La case est réapprovisionnée quand elle contient moins que cette quantité. 0 signifie : seulement quand elle est vide.
4. Sous **Refill protected cells from**, choisissez le coffre, et nommez les onglets dans **Refill currency from these tabs**.

- Jaune : la case attend sa monnaie. Vert : la monnaie est là.
- Les autres piles de la même monnaie dans le sac retournent dans l'onglet de réapprovisionnement.
- Les cases protégées avant elle qui n'ont pas encore de monnaie reçoivent la même monnaie et la même quantité. Si l'une d'elles doit rester sans monnaie, faites un clic droit dessus et appuyez sur **Clear**.
- Une case protégée sans monnaie est laissée tranquille. Utilisez cela pour un objet de quête qui doit rester. Tout ce qui y arrive reste aussi, y compris un objet qui ne couvre qu'une seule case de ce genre. C'est la raison habituelle pour laquelle un objet acheté n'est pas rangé. Donnez donc une monnaie à toutes les autres cases protégées.
- Une case qui contient encore un peu de monnaie n'arrête jamais le trade, même si elle est sous votre quantité et que les onglets de réapprovisionnement n'en ont plus. Le trade ne s'arrête que quand une case est vide et qu'aucun onglet de réapprovisionnement ne contient sa monnaie.
- **Clear** dans la même fenêtre retire la monnaie de la case. **Clear all** retire la protection de toutes les cases.

<a name="tradenode-guild"></a>

### Coffre de guilde

- Les noms des onglets doivent correspondre exactement.
- Votre rang de guilde doit permettre d'ajouter des objets dans l'onglet, et d'en prendre pour un réapprovisionnement.
- Les onglets qui n'acceptent qu'un seul genre d'objet, comme les onglets de monnaie ou d'essences, ne sont pas utilisés pour les dépôts.
- Avec **Use any tab with room**, les objets ne vont jamais dans un onglet de guilde que vous n'avez pas nommé. Quand les onglets nommés sont pleins, ils vont dans votre propre coffre.
- Un dépôt dans le coffre de guilde ne peut pas être annulé par le service. D'autres membres de la guilde peuvent prendre les objets.
- POE1 : la monnaie n'est réapprovisionnée qu'à partir d'un onglet Currency (monnaie) de guilde. Si le coffre de guilde ne peut pas être utilisé, le trade s'arrête ; rien ne va à la place dans votre propre coffre. Les choix de guilde n'apparaissent que quand ils sont proposés.

<a name="tradenode-poe1-tabs"></a>

### Onglets du coffre sur POE1

- Les achats ne vont que dans des onglets Normal, Premium et Quad. Les autres genres ne sont jamais utilisés.
- Avec **Use any tab with room**, vos autres onglets Normal sont utilisés d'abord, puis les onglets Quad. Un onglet Premium n'est utilisé que si vous le nommez.
- Avertissement : un onglet public met en vente ce qui y arrive au prix de cet onglet. Rendez de tels onglets privés, ou choisissez **Stop and tell me**.

Sur POE2, **Use any tab with room** peut mettre un objet dans un onglet réservé à un genre d'objet. Si vous ne le voulez pas, choisissez **Stop and tell me**.

<a name="tradenode-gold"></a>

### Or minimum

**Minimum gold** dans le même bloc protège votre dernier or. Il vaut 50 000 au départ. Quand le solde descend en dessous, le compte est arrêté et vous recevez un message.

Pour continuer : procurez de l'or au personnage dans le jeu et appuyez sur **Start**, ou baissez **Minimum gold** et appuyez sur **Start**. 0 le désactive.

Si le solde est affiché comme inconnu, le service l'attend encore. Cela ne signifie pas que l'or est à zéro.

[Retour au sommaire](#contents)

<a name="tradenode-shop"></a>

## Mise en boutique et Show stash

Les deux ne fonctionnent que sur POE2.

<a name="tradenode-shop-listing"></a>

### Mettre ce qui est acheté en vente dans ma boutique

Ange doit être dans votre repaire.

Pour une recherche : ouvrez **Edit this search**, cochez **List the bought item in my shop**, fixez le prix et sa monnaie, ajoutez des noms d'onglets de boutique si vous voulez, appuyez sur **Save and close**.

Pour un groupe : ouvrez **Group settings** et utilisez **Shop listing for this group**. Sous **Apply to these searches**, décochez les recherches à laisser de côté. Une recherche avec sa propre règle utilise la sienne.

- Le prix est un nombre entier de 1 à 99 999 999.
- Vous pouvez nommer jusqu'à 10 onglets de boutique. Ils sont essayés dans l'ordre, puis n'importe quel autre onglet de boutique avec de la place.
- Si tous les onglets de boutique sont pleins ou si la mise en vente échoue, l'objet va dans votre coffre.
- Le jeu verrouille un objet mis en vente pendant quelques minutes.

Pour arrêter la mise en vente, décochez la même case. Les objets déjà mis en vente restent dans la boutique.

Si les objets ne sont pas mis en vente : vérifiez qu'Ange est dans le repaire, qu'un onglet de boutique a de la place et que les noms des onglets correspondent. **Notifications** a les événements **Item listed in your shop** et **Shop listing problems**.

<a name="tradenode-show-stash"></a>

### Show stash

Cochez **Show stash** dans l'en-tête du compte. Une fenêtre s'ouvre avec **Stash**, **Guild** et **Sale**. Choisissez un onglet pour voir ce qu'il contient.

Un onglet ne se charge que quand le personnage est dans son repaire et n'a rien d'autre à faire. Un achat passe en premier : cela peut donc prendre un moment. Vous pouvez seulement regarder : rien ne peut être déplacé depuis le panneau. Décochez **Show stash** pour fermer la fenêtre.

[Retour au sommaire](#contents)

<a name="tradenode-exchange"></a>

## Currency Exchange

La section **Currency Exchange** (POE2 seulement) place des ordres au marché d'échange de monnaies du jeu selon vos règles, récupère ce qui est rempli et le range dans le coffre. Les changements s'enregistrent tout seuls. Le programme POEFixer a sa propre page semblable, décrite [dans son guide](wiki_fr#currency-exchange) ; les deux ne partagent pas leurs réglages.

Le personnage doit se trouver dans un repaire qui a un PNJ avec le marché d'échange de monnaies.

<a name="tradenode-exchange-rules"></a>

### Créer une règle et démarrer

1. Ouvrez le compte dans **Currency Exchange** et appuyez sur **Add rule**.
2. Choisissez le genre : **Sell** (vendre), **Buy** (acheter) ou **Flip** (acheter, puis revendre plus cher ce qui est arrivé).
3. Choisissez l'objet et ce avec quoi il est payé (**Paid in**).
4. Réglez **Amount per order** et, si vous voulez, **Limit per day**. 0 signifie aucune limite. La limite compte ce qui a été échangé, et le dernier ordre du jour ne prend que ce qui reste.
5. Fixez le prix : **Market percent** ou **Exact price**. Avec un pourcentage, vous pouvez aussi définir **Lowest price** et **Highest price**.
6. Pour un Flip, réglez **Spread, %**. Il doit être supérieur à 0. C'est le minimum que la vente demande : si le marché a monté, elle demande plus.
7. Facultatif : **Add a time window** pour ne faire tourner la règle qu'à certaines heures, jusqu'à 4 plages. Une règle qui ferme son ordre à la fin d'une plage ne place plus rien pendant ses 15 dernières minutes (moins si la plage dure moins d'une heure).
8. Lisez la phrase sous le formulaire : elle dit ce qui sera placé. Appuyez sur **Done**.
9. Vérifiez dans **Options** que **The rules run on this account** est coché. Il l'est au départ.

Un compte peut avoir jusqu'à 30 règles. **Edit** modifie une règle, **Remove** puis **Remove rule** la supprime. Les ordres qu'elle a placés restent listés.

Pour faire tourner le marché sans acheter d'objets, appuyez sur **Start exchange only**. Cela active les règles, arrête les achats issus des recherches et démarre le compte. **Turn trading back on** remet les achats. Tout changement dans vos recherches le fait aussi.

<a name="tradenode-exchange-options"></a>

### Options

| Option | Ce qu'elle fait |
|---|---|
| **The rules run on this account** | L'interrupteur principal. |
| **Run together with trade** | Activé : les ordres sont placés dans les intervalles entre les achats, et un achat passe en premier. Désactivé : les règles ne tournent que quand l'achat est arrêté. |
| **Check the market on a schedule** | Lit les prix du marché toutes les 1 minute à 24 heures, 5 minutes au départ. |
| **Gold reserve** | Aucun ordre ne fait descendre votre or en dessous, ni en dessous de **Minimum gold** plus 50 000. Il vaut 100 000 au départ. |
| **Daily gold limit** | Le maximum d'or dépensé en frais en un jour. 0 signifie aucune limite. |
| **Slots to keep free** | Emplacements d'ordre laissés pour vous. |
| **Price guard, %** | Un ordre à ce point moins bon que le marché n'est pas placé. 10 au départ. |
| **Relist an order when the market moves** | Désactivé au départ. Ferme un ordre et le replace. Fermer un ordre fait perdre ses frais en or. |
| **Also sell currency kept in protected cells** | Permet de vendre la monnaie que vous gardez pour les achats. |
| **Collect filled orders by itself** | Activé au départ. Désactivé : appuyez vous-même sur **Collect**. Un Flip ne vend que ce qui a été récupéré. |
| **Also collect orders placed by hand** | Activé au départ. Inclut les ordres que vous avez placés dans le jeu. |
| **Deposit right after collecting** | Désactivé au départ : les objets attendent le prochain passage au coffre. |
| **Stash tabs, one per line, in order** | Où vont les résultats. Ensuite les onglets du rangement automatique, puis n'importe quel onglet. |

Sous **Orders**, **Collect** prend ce qui est rempli et **Close** met fin à un ordre. Les frais en or d'un ordre fermé ne sont pas rendus. La règle d'un ordre que vous fermez, ici ou dans le jeu, attend que vous la modifiiez ou que vous la désactiviez puis réactiviez, pour ne pas payer les frais en or deux fois.

<a name="tradenode-exchange-waiting"></a>

### Le marché ne place pas d'ordres

La ligne sur la carte et le mot sur chaque règle disent pourquoi.

| Le panneau dit | Quoi faire |
|---|---|
| The rules are switched off | Cochez **The rules run on this account**. |
| No rule is on | Activez ou ajoutez une règle. |
| Run together with trade is off | Cochez **Run together with trade**, ou appuyez sur **Start exchange only**. |
| Waiting for the session | Démarrez le compte et attendez **Online**. |
| Waiting: not in a hideout | Le personnage doit être dans un repaire. Démarrez-le depuis là. |
| No exchange NPC in the hideout | Placez le PNJ dans votre repaire dans le jeu. Le marché reprend dès qu'il y en a un. |
| No free order slot | Récupérez ou fermez un ordre, ou baissez **Slots to keep free**. |
| Gold at the reserve | Procurez-vous plus d'or, ou baissez **Gold reserve** ou **Minimum gold**. |
| Daily gold limit reached, Daily limit reached | Attendez le jour suivant ou relevez la limite. |
| Price too far from the market | Changez le prix, ou **Price guard, %**. |
| This price cannot be listed | Changez un peu le prix ou la quantité. |
| No market price yet | Attendez la prochaine vérification, ou utilisez **Exact price**. |
| Kept for purchases | La monnaie est dans des cases protégées. Autorisez-la avec **Also sell currency kept in protected cells**. |
| No room in the backpack, No stash tab has room | Libérez de la place dans le sac ou les onglets du coffre. |
| Paused for a while | Attendez, cela reprend tout seul. |
| You closed its order | Modifiez la règle, ou désactivez-la puis réactivez-la, pour qu'elle place à nouveau. |
| Its order ended outside the exchange | Vendez vous-même ce qu'il a acheté, puis désactivez et réactivez la règle : elle recommence par un achat. |
| Waits for your open order on this pair | Fermez ou récupérez cet ordre, et la règle reprend. |
| At this amount the sale would ask far more than the spread | Achetez plus par ordre. |
| Waiting for its items to be collected | Appuyez sur **Collect** sous **Orders**, ou cochez **Collect filled orders by itself**. |
| Its time window is about to end | Rien : la règle reprend à sa prochaine plage. |
| Paused by the service | Le marché est désactivé pour tout le monde pour le moment. Attendez : vos règles sont conservées. |

Si vous avez modifié les règles dans deux fenêtres de navigateur, le panneau demande laquelle garder : **Keep mine** ou **Use the saved rules**.

[Retour au sommaire](#contents)

<a name="tradenode-regional"></a>

## Vitesse et assistants

Un achat est un court échange avec le serveur de jeu où se trouve le repaire du vendeur. Quand ce serveur est sur un autre continent, chaque étape prend plus de temps.

Un **assistant** (helper) est l'un de nos serveurs placé près des serveurs de jeu d'une région. Quand le vendeur est loin, l'assistant le plus proche du vendeur fait l'achat. Vous n'avez rien à activer.

- Les assistants inclus dans votre abonnement sont utilisés tout seuls, sur les deux jeux.
- Quand toutes les places de l'assistant inclus sont prises à ce moment-là, ou qu'aucun n'est près du vendeur, l'achat se fait depuis le serveur principal. Personne n'a la priorité : le premier arrivé prend la place.
- Avec un Personal helper, vous avez votre propre place dans la ville que vous avez choisie et vous n'attendez pas qu'une place se libère.
- Chez un vendeur proche du serveur principal, l'achat se fait directement. C'est normal et ce n'est pas plus lent.
- Un assistant rend un achat plus rapide. Il ne peut pas le garantir : un autre acheteur peut toujours être le premier.

Ce que vous pouvez faire pour la vitesse :

- Gardez le **Game realm** sur **Texas (US)**.
- Gardez des recherches précises, pour que le compte ne soit pas occupé par des objets dont vous n'avez pas besoin.
- Suivez la [liste des réglages pour les achats les plus rapides](#tradenode-fast-setup), avant tout des cases protégées avec de la monnaie et pas de guilde.
- Regardez les **Trade Logs** : ouvrez une ligne pour voir le temps de chaque étape.

<a name="tradenode-fast-setup"></a>

### Réglages pour les achats les plus rapides

Chaque achat est un trajet chez le vendeur, puis un retour à la maison. Moins le jeu a de choses à charger en route, plus l'achat est rapide. Ces réglages sont obligatoires pour des achats rapides, du plus important au moins important. Les points 1 et 2 comptent le plus.

1. **Protected inventory slots** avec de la monnaie. Protégez des cases et attribuez-leur la monnaie avec laquelle vos recherches paient : [comment faire](#tradenode-protected-cells). La monnaie est alors déjà dans le sac quand un objet apparaît. Comme quantité, indiquez une pile entière, pas une partie.
2. Pas de guilde. Le personnage ne doit pas être dans une guilde, sinon le jeu charge le coffre de guilde à chaque trajet. Déposez dans votre propre coffre et réapprovisionnez depuis celui-ci.
3. Le moins d'onglets de coffre possible. Un onglet Quad pour les objets et un onglet de monnaie suffisent.
4. Le moins de PNJ possible dans le repaire. Ange n'a pas besoin d'y être non plus : un repaire sans elle convient aussi très bien. C'est aussi elle, le PNJ du marché d'échange de monnaies ; vous n'avez donc besoin d'elle que pour la [mise en vente dans la boutique](#tradenode-shop-listing) ou [l'échange](#tradenode-exchange). Le coffre doit rester.
5. Une liste d'amis vide, ou le moins d'amis possible.
6. Aucun équipement sur le personnage. Ne le laissez pas non plus dans le sac : les achats ont besoin de la place.
7. Un personnage de bas niveau. Plus le niveau est bas, mieux c'est. L'idéal est un personnage à part, créé seulement pour TradeNode.

<a name="tradenode-helpers"></a>

### Les assistants que vous pouvez acheter

Ils sont dans **Billing** sous **Optional services**, quand ils sont proposés. Le panneau montre les villes et le prix. Ils servent vos comptes POE2 comme POE1. Ajoutez un compte de jeu avant d'en acheter un. Un emplacement Super Helper nécessite aussi un abonnement actif.

- **Personal helper** (onglets **Service 1** et **Service 2**) : vous sert dans la ville que vous choisissez, depuis une adresse IP que seuls vos comptes de jeu utilisent. Un par ville. Ses 30 jours commencent quand il affiche **Ready**. Sa mise en place peut prendre une demi-heure : c'est normal, attendez. S'il ne peut pas être mis en place, le prix retourne sur votre solde et vous pouvez réessayer une heure plus tard, ou la carte vous demande d'écrire au support.
- **Super Helpers** (**Best speed**) : un emplacement sur un assistant rapide dans une ville. Il commence quand il est payé et dure 30 jours. Quand il est occupé, l'achat se fait de la manière habituelle.

Dans cette ville, vos achats passent par ce que vous avez acheté au lieu de l'assistant inclus.

**Helpers** dans le menu liste ce que vous avez :

- **Use this helper for my purchases** / **Use this slot for my purchases** : décochez pour cesser de l'utiliser, cochez pour l'utiliser à nouveau. Cela prend environ une minute. Le temps payé continue de courir.
- Avec un Personal helper et un emplacement Super Helper dans une même ville, choisissez là lequel des deux est utilisé.
- **Add renewal to basket** : le renouvelle pour 30 jours, ajoutés au temps restant. Terminez le paiement dans **Billing**.
- **Cancel service**, pour un emplacement **Cancel** : y met fin. Rien n'est remboursé.
- **Renew automatically from my balance** : renouvelle 24 heures avant la fin si le solde suffit.

Pour remplacer un Personal helper, ouvrez **Billing** → **Optional services** et appuyez sur **Replace my helper** dans la même ville. Le nouveau coûte le prix entier. L'ancien fonctionne jusqu'à ce que le nouveau soit prêt. Rien n'est remboursé pour l'ancien.

| Statut | Quoi faire |
|---|---|
| **Awaiting payment** | Terminez le paiement dans **Billing**. |
| **Queued**, **Setting up** | Attendez. Les jours payés n'ont pas commencé. |
| **Ready**, **Active** | Il fonctionne. |
| **Grace** | Le temps payé d'un emplacement est écoulé. Il fonctionne encore 24 heures. Renouvelez-le. |
| **Expired** | Il ne fonctionne plus. Un Personal helper peut encore être renouvelé pendant un court moment : la carte indique jusqu'à quand. Un emplacement doit être racheté. |
| **Needs attention** | Écrivez au support. |
| **Ended**, **Cancelled**, **Deleted** | Il n'existe plus. Achetez-en un nouveau si vous en avez besoin. |

Si un service ne peut pas être acheté, le panneau dit pourquoi : les ventes sont en pause, tout est vendu, il vous faut un abonnement actif, ou la ville rouvre bientôt. Si rien n'est indiqué, demandez au support.

<a name="tradenode-no-helper"></a>

### Un achat n'a pas utilisé d'assistant

C'est souvent normal et cela ne signifie pas que les assistants sont en panne. Raisons :

- L'achat s'est terminé avant que le personnage soit dans le repaire du vendeur : l'objet était déjà vendu, ou le repaire n'a pas laissé entrer le personnage. Une telle ligne affiche un tiret, ou **Node** sur un voyage raté. Cela arrive surtout avec les objets que beaucoup d'acheteurs veulent. Un assistant n'y change rien.
- Le voyage a échoué à la porte du vendeur : **Hideout loading** dans la ligne ouverte dit `timeout` ou `failed`. La ligne affiche alors **Node** même si un assistant avait pris le voyage.
- Le vendeur est proche du serveur principal, ou aucun assistant n'est près du vendeur. Un assistant que vous avez acheté sert sa propre ville, pas toutes les villes de ce pays.
- Toutes les places de l'assistant inclus étaient prises à ce moment-là.
- Votre propre assistant est désactivé, encore en cours de mise en place, ou en maintenance pour quelques minutes. Regardez dans **Helpers**.
- Le vendeur est sur un nouveau serveur de jeu que le service ne connaît pas encore.

Il n'y a plus d'interrupteur « rentrer après chaque achat ». Chaque compte le fait, et les assistants n'ont besoin de rien d'autre de votre part.

Si les achats dans la ville d'un assistant que vous avez acheté continuent d'afficher **Node**, alors que l'assistant est **Ready** et en service, écrivez au support avec deux ou trois numéros de **Case**.

[Retour au sommaire](#contents)

<a name="tradenode-ips"></a>

## IP supplémentaires

Une IP supplémentaire permet de faire tourner 20 recherches de plus d'un groupe à la fois. Le groupe a aussi besoin de son propre POESESSID ; sans lui, l'IP n'apporte rien. Elle ne rend pas les achats plus rapides.

Une recherche POE2 sur chaque IP peut aussi utiliser [Search refresh](#tradenode-search-refresh) : un groupe avec sa propre IP peut donc avoir sa propre recherche actualisée.

Vous l'achetez dans **Game accounts**, sous **Additional IPs**. Si le panneau dit "The IP address limit has been reached" (la limite d'adresses IP est atteinte), toutes sont vendues et aucune ne peut être achetée pour le moment. Personne ne peut dire quand une sera de nouveau libre : regardez plus tard. Un client peut avoir au maximum 8 IP supplémentaires ; l'IP comprise dans l'abonnement ne compte pas.

1. Dans **Game accounts**, sous **Additional IPs**, appuyez sur **Buy an IP**. Elle est payée avec votre [solde](#tradenode-balance). **Billing** → **Optional services** → **Main Node** vend la même chose.
2. Attendez qu'elle soit prête, en général quelques minutes. Son temps payé commence alors. Si elle ne peut pas être mise en place, le prix retourne sur votre solde.
3. Dans **Trade**, ouvrez les **Group settings** d'un groupe. Mettez **Group IP** sur **Auto** ou sur cette IP.
4. Collez le POESESSID propre du groupe dans **POESESSID for this group**.
5. Démarrez le groupe.

Les IP appartiennent à votre compte web, pas à un compte de jeu. Si vous changez pour un autre compte de jeu du même jeu, démarrez d'abord ce compte, puis choisissez l'IP dans ses groupes.

<a name="tradenode-ip-blocks"></a>

### Blocs d'IP

Une IP d'un bloc fonctionne exactement comme une IP seule. Seul le paiement diffère. Plusieurs IP peuvent être vendues ensemble en un bloc, quand il est proposé. Le panneau montre les tailles et le prix. Un bloc est renouvelé et annulé en entier. Ses IP sont affichées avec deux nombres, par exemple IP 3.1 et IP 3.2. Chacune peut aller à un autre groupe.

<a name="tradenode-ip-manage"></a>

### Jeu, renouvellement et annulation

- **Game** : **POE2**, **POE1** ou **Split**. Avec **Split**, saisissez combien des 20 recherches chaque jeu reçoit et appuyez sur **Save**. Le panneau dit quelles recherches le changement arrête.
- Avec un seul abonnement, l'IP sert le jeu pour lequel votre abonnement est utilisé.
- **Auto-renew** paie avec le solde 24 heures avant la fin. C'est essayé une seule fois par période : si le solde est trop bas, l'IP n'est pas renouvelée et vous êtes prévenu. Rechargez le solde et appuyez vous-même sur **Renew**. L'interrupteur reste activé pour la période suivante.
- **Renew** paie une période de plus maintenant. Elle est ajoutée au temps restant.
- Après la fin, l'IP fonctionne encore un peu : la carte et le message sur la fin de la période indiquent jusqu'à quand. Si vous renouvelez pendant ce temps, la nouvelle période compte à partir de l'ancienne fin. Après, le groupe revient à l'IP commune, et les recherches qui n'y tiennent pas sont arrêtées.
- Vous recevez un message quelques jours avant la fin si **Auto-renew** est désactivé (« Additional IP expires soon »), quand un renouvellement automatique a échoué et quand la période est terminée. Il arrive par e-mail, et aussi sur Discord, Telegram et dans les pop-ups du panneau si **Billing and service problems** y est coché dans les [notifications](#tradenode-notification-events).
- **Cancel** la supprime tout de suite. Rien n'est remboursé.

Si les recherches d'un groupe se sont arrêtées avec la raison que son IP est retournée au compte : renouvelez ou achetez une IP, choisissez-la dans **Group IP**, et démarrez le groupe.

[Retour au sommaire](#contents)

<a name="tradenode-logs"></a>

## Trade Logs : pourquoi un achat a échoué

Chaque essai est noté avec l'objet, le prix, le vendeur, le résultat et l'heure.

- **Trade log of this account** ouvre tous les essais du compte, **Log for this search** ceux d'une recherche.
- Dans le journal du compte entier, chaque ligne montre le groupe et la description de la recherche d'où elle vient. Vous pouvez y arrêter cette recherche avec **Stop**.
- Filtrez par **Status**, changez le tri, ou cherchez par objet, vendeur, description ou groupe. Les heures sont en UTC.
- Les enregistrements sont conservés 15 jours.
- Appuyez sur une ligne pour l'ouvrir : **Purchase cycle** montre le temps de chaque étape, **Reason** la cause exacte, et **Case** le numéro à envoyer au support.
- **Clear Trade Logs**, puis **Confirm clear**, supprime les enregistrements et les statistiques qui en sont tirées. C'est irréversible.

<a name="tradenode-log-status"></a>

### Statuts

| Statut | Ce que cela signifie |
|---|---|
| **Success** | L'objet a été acheté. |
| **Unknown** | L'achat a été envoyé, mais la réponse n'est pas venue. L'objet a peut-être été acheté. Vérifiez le sac et le coffre. |
| **In Demand** | Un autre acheteur avait déjà réservé l'objet. |
| **Travel failed** | Le personnage n'est pas entré dans le repaire du vendeur. Le plus souvent, l'objet était déjà vendu. Rien n'a été acheté et rien n'a été payé. Fréquent avec les [objets recherchés](#tradenode-popular-items). |
| **Buy failed** | Le personnage était là, mais l'achat n'a pas eu lieu. |
| **Skipped hideout** | TradeNode ne peut pas encore acheter dans le repaire de ce vendeur. Non compté comme un essai. |
| **Lost to buyer** | Un autre acheteur a été le premier. |
| **Lost to TradeNode** | Un autre client de TradeNode a été plus rapide. Personne n'a la priorité. Non compté comme un échec de votre part. |
| **Item Gone** | L'objet a été vendu ou retiré de la vente avant le voyage. |
| **Maintenance**, **Site Busy**, **Rate Limited** | Le site de trade n'a pas répondu à la requête. Attendez. |
| **Not In Game**, **Unauthorized**, **Bad Query**, **Blocked** | Le site de trade a refusé la requête. Voir les raisons ci-dessous. |
| **Skipped spend limit** | Non prévu : TradeNode n'a pas de limite de dépenses. Si vous le voyez, écrivez au support. |

Perdre des objets face à d'autres acheteurs est normal, surtout avec les objets bon marché et populaires. Ce n'est pas un défaut de vos réglages. Les chiffres sont dans [Pourquoi les achats échouent](#tradenode-why-lost).

<a name="tradenode-why-lost"></a>

### Pourquoi les achats échouent, et plus encore le soir

Les chiffres viennent de nos données : des achats sur Path of Exile 2 en décembre 2026 avec **Force Teleport** activé. Ce n'est pas une promesse.

**La plupart des échecs sont des courses perdues.** Dans environ six cas sur dix, le jeu a accepté le voyage, mais l'objet a été vendu avant l'arrivée du personnage. Dans environ un cas sur cinq, il était vendu avant même que le voyage soit demandé.

**L'après-midi et le soir, plus d'achats échouent.** C'est ainsi depuis le 19 décembre 2026, quelque part entre 11:00 et 21:00 UTC. Les heures changent d'un jour à l'autre.

- Depuis le 21 décembre, à ces heures-là, le site de trade envoie les nouvelles annonces en retard. Normalement, elles arrivent 1 à 2 secondes après la mise en vente. Aux heures de pointe, la moitié arrive avec 5 à 10 secondes de retard, parfois 15 ou plus.
- Les 19 et 20 décembre, c'étaient plutôt le site de trade et le jeu qui répondaient lentement.
- Cela touche tous les comptes et toutes les recherches en même temps. Le retard se produit avant que l'annonce arrive à TradeNode, donc aucun réglage n'y change rien. Nous ne savons pas si cela va durer.

Ce que coûte ce retard :

| Quand TradeNode demande le voyage | L'objet est déjà parti |
|---|---|
| 3 à 4 secondes après l'annonce | dans environ 2 essais sur 100 |
| 8 à 11 secondes après | dans environ 20 sur 100 |
| 15 secondes après | dans plus de la moitié |

Si l'objet est encore en vente à ce moment-là, les chances sont aussi bonnes qu'aux heures calmes.

**Un repaire n'est pas limité à un seul acheteur.** Nous n'avons trouvé aucune trace d'une telle règle. Dans deux visites sur trois, aux heures de pointe aussi, deux autres joueurs ou plus étaient là. Un repaire accueille environ 30 joueurs. Au-delà, le jeu dit qu'il est plein : c'est arrivé environ une fois sur 2000 voyages.

**Un objet revient à un seul acheteur.** Le jeu réserve l'objet au premier acheteur qu'il laisse entrer. Avec **Force Teleport**, les autres peuvent venir aussi, mais c'est en général le premier qui l'a.

**Le premier sur place l'emporte.** Quand personne d'autre n'était là à l'arrivée, environ 9 objets sur 10 ont été achetés. Avec deux autres joueurs ou plus, environ 1 sur 5, avec plus de dix presque aucun.

**La foule peut laisser un repaire fermé.** Pour des objets très recherchés, le repaire du vendeur ne laisse parfois pas du tout entrer le personnage, surtout quand beaucoup d'acheteurs y vont en même temps. Rien n'est payé. Aucun réglage n'y change rien.

**Ce que vous cherchez compte le plus :**

| Objet | Acheté |
|---|---|
| Peu d'autres acheteurs le visent, ou il est en vente en grand nombre | environ 8 sur 10 |
| Très recherché | 3 à 4 sur 10 |
| Les plus célèbres | environ 1 sur 10 |
| Affiché à moins de la moitié du prix habituel | environ 2 sur 10 |
| Affiché près du prix habituel | 4 à 5 sur 10 |

Un prix élevé n'est pas un handicap en soi.

Ce que vous pouvez faire :

- Ayez assez de monnaie. En manquer est la seule cause fréquente que vous pouvez corriger : environ 5 échecs sur 100, mais la cause principale sur quelques comptes. Une telle ligne affiche `send_failed` et **Buy attempts** 1 ou plus. Voir les [cases protégées](#tradenode-protected-cells).
- Ne cherchez que ce qu'il vous faut. Pendant que le compte est parti pour un objet, le suivant attend, et chaque seconde réduit ses chances. Avoir beaucoup de recherches n'est pas un problème en soi ; trouver des objets dont vous n'avez pas besoin, si.
- Ajoutez des recherches d'objets que moins de gens visent.

Ce qui n'aide pas : désactiver **Force Teleport**, réessayer tout de suite un objet vendu (il ne revient presque jamais un instant plus tard) ou éviter les vendeurs éloignés (une fois le voyage accepté, la distance n'est pas un handicap).

<a name="tradenode-log-reasons"></a>

### Raisons et quoi faire

**Reason** dans une ligne ouverte montre l'un de ces codes. Les messages dans Discord et Telegram disent la même chose en mots (en anglais). Les anciens messages étaient plus courts : "The game refused the next step" est `continue_refused` et "The game refused the trip to the seller" est `whisper_refused`.

Rien à corriger :

| Raison | Ce qui s'est passé |
|---|---|
| `continue_refused`, `item_gone` | L'objet était déjà vendu quand le jeu a reçu la demande, le voyage n'a donc pas commencé. Rien n'a été payé. Réessayer tout de suite n'aide pas. |
| `continue_refused`, et **Travel request** a duré 13,5 secondes ou plus | Le repaire du vendeur n'a pas répondu à temps. Beaucoup d'acheteurs y sont peut-être allés en même temps. Rien n'a été payé. |
| `sold_before_entry` | Un autre acheteur a acheté l'objet pendant que le personnage était en route. Rien n'a été payé. |
| `lost_to_other_buyer`, `not_found` | Le personnage était à la boutique du vendeur, mais l'objet était déjà pris. Rien n'a été payé. |
| `send_failed` avec **Travel failed**, **Travel request** `ok` | Le jeu a accepté le voyage, mais le repaire du vendeur n'a pas laissé entrer le personnage. Cela arrive surtout avec des objets très recherchés, quand beaucoup d'acheteurs y vont en même temps. Rien n'a été payé. |
| `send_failed` avec **Travel failed**, **Travel request** `failed` | La demande n'a pas pu être envoyée. Rien n'a été payé. |
| `purchase_timeout`, **Buy attempts** 0 | Le personnage était dans le repaire, mais aucune boutique n'est apparue. Rien n'a été payé. Un délai de confirmation plus long n'aide pas. |
| `unlearned` | Le repaire du vendeur est un de ceux que TradeNode ne connaît pas encore. Il en apprend de nouveaux avec le temps. |

Quelque chose que vous pouvez vérifier :

| Raison | Cause | Quoi faire |
|---|---|---|
| `send_failed` avec **Buy failed**, **Buy attempts** 1 ou plus | Il n'y avait pas assez de monnaie pour le prix. Le jeu n'a pas vendu l'objet. | Mettez plus de cette monnaie dans l'onglet de réapprovisionnement et les cases protégées, ou fixez un **Max** dans le [filtre de monnaie](#tradenode-currency-filter). |
| `send_failed` avec **Buy failed**, **Buy attempts** 0 | Le personnage était à la boutique, mais l'achat a été arrêté avant le paiement : pas assez de monnaie, pas de place dans le sac, ou le vendeur avait modifié l'annonce. | Si cela se répète : vérifiez la monnaie et le sac. |
| `failed_after_5_attempts` | Cinq demandes d'achat n'ont pas été acceptées. | POE2 : achetez à la main un objet à Ange dans le client du jeu. Vérifiez la monnaie, l'or et la place dans le sac. |
| `purchase_timeout`, **Buy attempts** 1 ou plus | L'achat a été envoyé, mais le jeu ne l'a pas confirmé à temps. | Regardez dans le sac. Vérifiez qu'il y reste de la place. Augmentez **Give a purchase this long to confirm** si vous l'avez raccourci. |
| `travel_timeout` | Le jeu n'a pas laissé le personnage entrer dans le repaire à temps. Cela arrive quand beaucoup d'acheteurs vont chez le même vendeur, ou quand les serveurs du jeu sont lents. | Normal pour les objets recherchés. Si les voyages vers des objets ordinaires et bon marché finissent aussi ainsi, écrivez au support. |
| `whisper_refused` | Le voyage n'a pas commencé. Le plus souvent, le personnage était encore occupé ou en train de se reconnecter, parfois l'objet était déjà vendu. Rien n'a été payé. | Si cela dure plus d'une heure : arrêtez et redémarrez le compte, puis écrivez au support. |
| `session_lost` | La session de jeu s'est terminée pendant l'achat. | Ne vous connectez pas ailleurs à ce compte. Vérifiez la carte du compte. |
| `not_in_game` | Le site de trade ne voit pas ce compte dans le jeu. | Le POESESSID doit venir du même compte de jeu. Copiez-le à nouveau et collez-le. Le compte doit être **Online**. |
| `unauthorized` | Le site de trade a refusé le POESESSID. | Copiez-en un nouveau et collez-le. |
| `rate_limited` | Trop de requêtes en peu de temps, celle-ci a donc été ignorée. | Rien. Des recherches moins nombreuses ou plus précises aident. N'utilisez le même POESESSID nulle part ailleurs. |
| `bad_query` | Le site de trade n'a pas accepté la recherche. | Ouvrez-la sur le site de trade, vérifiez la ligue, ajoutez-la à nouveau. |
| `cancelled_before_send` | Arrêté avant l'achat : vous ou le service avez arrêté la recherche ou le compte. Rien n'a été acheté. | Rien. |
| `cancelled_after_send` | Arrêté après l'envoi de l'achat. | Vérifiez le sac et le coffre. |
| `unknown_confirmation`, `unknown_ambiguous` | L'achat a été envoyé, le résultat n'est pas connu. Il n'est pas répété, rien n'est donc payé deux fois. | Vérifiez le sac et le coffre. |
| `ambiguous_duplicate` | Le vendeur avait plusieurs objets identiques et il n'était pas possible de distinguer le bon. Rien n'a été acheté. | Rien. |
| `maintenance`, `site_busy` | Le site de trade est en maintenance ou surchargé. | Attendez. |
| `blocked` | Le site de trade a refusé la requête elle-même. | Attendez un moment. Si cela continue, écrivez au support. |

Après qu'une annonce n'a pas pu être payée, sur POE2 le compte ignore pendant 5 minutes les annonces à ce prix ou plus dans la même monnaie. Un [filtre de monnaie](#tradenode-currency-filter) avec un **Max** que vous pouvez payer évite de tels essais.

<a name="tradenode-bought-not-found"></a>

### Le journal indique Success, mais l'objet est introuvable

**Success** signifie que le jeu a confirmé l'objet dans le sac du personnage. Le rangement automatique le met ensuite dans le coffre. Pour le trouver :

1. Connectez-vous au jeu avec le personnage de ce compte et ouvrez le coffre.
2. Tapez le nom de l'objet dans la recherche du coffre et parcourez tous les onglets. Le journal affiche le nom anglais : si votre jeu est dans une autre langue, l'objet y porte un autre nom. Cherchez alors un mot de ses propriétés, ou repérez l'image du journal. Avec **Use any tab with room**, un objet qui ne tient pas dans vos onglets indiqués va dans un autre. Un grand objet, par exemple un arc, a besoin d'une place libre de toute sa taille : il peut donc se trouver dans un autre onglet que vos petits objets.
3. Regardez aussi dans le sac, dans le coffre de guilde si vous y déposez vos achats, et dans les onglets de votre boutique si **List the bought item in my shop** est activé.

`4 [9, 8]` dans une ligne du journal est l'onglet et la place dans le coffre du vendeur, pas dans le vôtre.

Si l'objet n'est nulle part, n'appuyez pas sur **Clear Trade Logs**. Ouvrez la ligne et envoyez au support le numéro sous **Case**.

<a name="tradenode-log-details"></a>

### Les lignes d'une ligne ouverte

| Ligne | Signification |
|---|---|
| **Travel requests** | Combien de fois le voyage a été demandé au jeu. 1 est habituel. |
| **Buy attempts** | Combien de fois l'achat a été envoyé. 0 : on n'en est jamais arrivé à l'achat, rien n'a donc été payé. |
| **Force teleport** | Si l'option était cochée. |
| **Continue sent** | Si l'on a demandé au jeu d'y aller quand même. |
| **Send committed** | Si l'achat est parti vers le jeu. |
| **Seller instance entered** | Si le personnage était dans le repaire du vendeur. |
| **Packet / delivery** | Comment l'essai s'est terminé. `cancelled` sur un voyage raté signifie qu'il s'est terminé avant l'achat, pas que quelqu'un l'a annulé. |

Deux demandes de voyage sont normales et ne sont pas deux achats. Vous ne payez jamais deux fois pour elles. Elles arrivent dans deux cas :

- **Force Teleport** est désactivé et le jeu a répondu qu'un autre acheteur est déjà en train d'acheter l'objet. Le compte redemande alors une fois à y aller quand même.
- POE2 : l'objet était si récent que le jeu ne le connaissait pas encore. Le voyage est alors redemandé une fois un instant plus tard. Cela arrive aussi avec **Force Teleport** activé.

<a name="tradenode-popular-items"></a>

### Les objets recherchés sont souvent perdus

Un objet que beaucoup de gens veulent, ou un objet bien en dessous de son prix habituel, est vu par un très grand nombre d'acheteurs dans la même seconde. Il va au premier que le jeu laisse entrer. **Travel failed**, **In Demand** et **Lost to buyer** sont donc normaux pour de tels objets. Dans nos données, environ 1 achat sur 10 a réussi pour les objets les plus célèbres, 3 à 4 sur 10 pour les autres objets très recherchés, et environ 2 sur 10 pour les objets à moins de la moitié de leur prix habituel.

Un prix élevé n'est pas un handicap en soi. Aucun réglage ne fait gagner la course pour un objet recherché. Un assistant ne peut accélérer que la partie qui suit le début du voyage.

Certains jours, et surtout l'après-midi et le soir, c'est bien pire, alors que vous n'avez rien changé. Ne changez pas vos réglages à cause de cela : voir [Pourquoi les achats échouent, et plus encore le soir](#tradenode-why-lost).

Pour tester que tout marche, ajoutez une recherche pour un objet bon marché que personne ne se presse d'acheter. S'il est acheté, votre compte va bien. Si les voyages vers de tels objets échouent aussi, toute la journée, écrivez au support avec quelques numéros de **Case**.

Pour acheter plus, utilisez des recherches d'objets que moins de gens cherchent.

<a name="tradenode-no-purchases"></a>

### Il n'y a aucun achat

Parcourez cette liste depuis le début :

1. **Game accounts** : le compte est **Online**. Sinon, voir [Le compte ne démarre pas](#tradenode-not-starting).
2. **Trade** : il n'y a pas de bandeau au-dessus des recherches. S'il y en a un, voir [Trade arrêté](#tradenode-stopped).
3. La recherche affiche **Monitoring**. Sinon, voir [États d'une recherche](#tradenode-search-states).
4. Ouvrez la recherche sur le site de trade. Si aucun nouvel objet n'y apparaît, il n'y a rien à acheter : élargissez-la. S'ils y apparaissent mais pas ici, voir [États d'une recherche](#tradenode-search-states).
5. La ligue de la recherche est la ligue du personnage.
6. Le [filtre de monnaie](#tradenode-currency-filter), s'il est activé, a une ligne cochée pour la monnaie que les vendeurs demandent.
7. Les **Trade Logs** ne sont pas vides. Lisez alors les raisons ci-dessus. Si les essais se sont arrêtés, voir ci-dessous.
8. Chaque achat échoue : sur POE2, achetez un objet à Ange à la main, puis vérifiez la monnaie et l'or.

**Il y avait beaucoup d'essais, et maintenant il n'y en a plus.** Le compte est **Online**, il n'y a pas de bandeau et les recherches affichent **Monitoring**, mais les **Trade Logs** n'ont montré aucun nouvel essai depuis 10 à 15 minutes. Appuyez alors sur **Stop & release** sur le compte, attendez **Stopped** et appuyez sur **Start**. Modifier les recherches ou coller à nouveau le POESESSID n'aide généralement pas ici. Si aucun essai n'arrive après cela non plus, écrivez au support ; indiquez le compte et l'heure du dernier essai.

Si tout cela est correct et qu'il n'achète toujours pas, écrivez au support avec le numéro de **Case** d'un achat raté.

<a name="tradenode-log-stages"></a>

### Étapes, lieux et temps

Les étapes : **Listing fetch**, **Travel request**, **Hideout loading**, **Seller window**, **Buy**.

Sous la ville du vendeur, une ligne montre par quoi l'achat est passé :

| Valeur | Signification |
|---|---|
| **Helper** | Un assistant inclus dans votre abonnement. |
| **Your helper** | Votre Personal helper. |
| **Your helper slot** | Votre emplacement Super Helper. |
| **Node** | Le serveur principal qui fait tourner votre compte. |
| Un tiret | L'essai s'est terminé avant qu'un lieu soit choisi. |

[Retour au sommaire](#contents)

<a name="tradenode-stopped"></a>

## Trade arrêté : quoi faire

Ouvrez **Trade** et lisez le bandeau au-dessus des recherches.

- Un bandeau rouge qui commence par "Trading stopped" (trade arrêté) vient du coffre. Corrigez la cause et appuyez sur **Resume**. Enregistrer un réglage de rangement automatique modifié relance aussi le trade.
- Un bandeau jaune signifie que le trade est suspendu. Il reprend tout seul quand la cause a disparu.
- Le compte lui-même est arrêté : voir [Le compte a été arrêté](#tradenode-account-stopped).

Si vous allez dans le jeu pour corriger quelque chose, appuyez d'abord sur **Stop & release** et ensuite sur **Start**. Si le bandeau est toujours là, appuyez sur **Resume**.

<a name="tradenode-stash-stops"></a>

### Arrêts venant du coffre

| Le bandeau dit | Quoi faire |
|---|---|
| The backpack has no room for the item being bought. (le sac n'a pas de place pour l'objet acheté) | Le rangement automatique est désactivé. Activez-le, ou libérez le sac dans le jeu et appuyez sur **Resume**. |
| Every target tab is full. (tous les onglets cibles sont pleins) | Libérez un onglet cible, ou ajoutez le nom d'un autre onglet. |
| No stash tab would take the items. (aucun onglet du coffre n'a accepté les objets) | Libérer de la place peut ne pas aider. Vérifiez que les onglets nommés sont des onglets ordinaires et que votre rang de guilde permet d'ajouter des objets. Nommez d'autres onglets. |
| The stash could not be used. (le coffre n'a pas pu être utilisé) | Vérifiez les noms des onglets et les cases protégées, appuyez sur **Resume**. |
| The refill currency ran out. (la monnaie de réapprovisionnement est épuisée) | Mettez la monnaie dans un onglet de réapprovisionnement, appuyez sur **Resume**. |
| The auto-stash settings cannot be applied. (les réglages du rangement automatique ne peuvent pas être appliqués) | Le bandeau nomme le réglage : voir ci-dessous. |
| An item was left held on the cursor. (un objet est resté sur le curseur) | **Resume** n'aide pas. Appuyez sur **Stop & release**, puis sur **Start**. |
| A stash action had no effect in the game. (une action sur le coffre n'a eu aucun effet dans le jeu) | Appuyez sur **Resume**. Si cela s'arrête de nouveau, appuyez sur **Stop & release**, puis sur **Start**. |
| Auto-stash could not finish in five visits. (le rangement automatique n'a pas pu finir en cinq passages) | Vérifiez s'il y a des onglets pleins et des objets de quête dans le sac, appuyez sur **Resume**. |
| An item in the backpack is unknown to the size table of this build. (cette version ne connaît pas la taille d'un objet du sac) | Sortez cet objet du sac dans le jeu, appuyez sur **Resume**. Donnez son nom au support. |
| The stash phase was cancelled. (le passage au coffre a été annulé) | Appuyez sur **Resume**. |
| The stash phase sent more packets than one visit allows. (le passage au coffre a envoyé plus de paquets qu'une visite n'en permet) | Appuyez sur **Resume**. Si cela se répète, écrivez au support. |
| A packet the deposit needs is not known to this build. (cette version ne connaît pas un paquet nécessaire au dépôt) | Vous ne pouvez pas corriger celui-ci. Écrivez au support. Vous pouvez désactiver le rangement automatique jusqu'à ce que ce soit résolu. |
| No cause was reported. (aucune cause n'a été signalée) | Appuyez sur **Resume**. Si cela se répète, appuyez sur **Stop & release**, puis sur **Start**. |

Ce que « settings cannot be applied » (les réglages ne peuvent pas être appliqués) peut signifier :

| Détail | Quoi faire |
|---|---|
| No target tab is named (aucun onglet cible n'est nommé) | Ajoutez un onglet dans **Deposit into these stash tabs**, ou choisissez **Use any tab with room**. |
| No guild target tab is named (aucun onglet cible de guilde n'est nommé) | Ajoutez un onglet dans **Deposit into these guild stash tabs**. |
| None of the target tab names matches (aucun nom d'onglet cible ne correspond) | Recopiez les noms des onglets depuis le jeu. Vérifiez que le bon coffre est choisi dans **Deposit into**. |
| None of the currency source tab names matches (aucun nom d'onglet source de monnaie ne correspond) | La même chose pour **Refill protected cells from** et ses onglets. |
| The protected cells do not fit (les cases protégées ne conviennent pas) | Appuyez sur **Clear all** et choisissez à nouveau les cases. |

Un objet de quête dans le sac peut arrêter le dépôt encore et encore. Sortez-le dans le jeu, ou protégez sa case et ne lui donnez pas de monnaie.

<a name="tradenode-holds"></a>

### Le trade est suspendu

| Cause | Quoi faire |
|---|---|
| Pas de POESESSID | Collez-le dans l'en-tête du compte. |
| Le site de trade a refusé le POESESSID | Copiez-en un nouveau, collez-le, redémarrez les recherches. |
| Aucune recherche n'est activée | Démarrez une recherche. |
| Le site de trade dit que le compte n'est pas connecté au jeu | Attendez que le compte soit **Online**. Puis copiez le POESESSID de ce même compte de jeu et collez-le à nouveau, même si c'est la même valeur. |
| Le site de trade a rejeté une recherche | La ligue est peut-être terminée. Corrigez ou supprimez la recherche, puis appuyez sur **Stop & release** et **Start**. |
| Les réglages ne sont pas valides | Ouvrez les recherches, vérifiez-les et enregistrez à nouveau. |
| Le service a perdu le suivi d'un achat | Il suspend le trade pour que rien ne soit payé deux fois. Cela se règle en général en quelques minutes. Tant que la carte du compte dit qu'un achat est encore en cours de vérification, attendez. Sinon, appuyez sur **Stop & release**, puis sur **Start**. Sur un compte arrêté, la marque `engine_control_lost` peut rester sur la carte : elle ne bloque rien et disparaît quand les recherches du compte tournent à nouveau. |
| Le bandeau demande la mise à jour d'un serveur ou d'un nœud | Ce n'est pas à vous de le corriger. Écrivez au support. |

<a name="tradenode-account-stopped"></a>

### Le compte a été arrêté

| Message ou cause | Quoi faire |
|---|---|
| L'or est descendu sous **Minimum gold** | Procurez-vous de l'or, ou baissez **Minimum gold**, puis appuyez sur **Start**. |
| La session de jeu s'est terminée parce que quelqu'un s'est connecté au compte | Quittez le client du jeu, appuyez sur **Start**. Si ce n'était pas vous, changez le mot de passe du compte de jeu. |
| La connexion s'est terminée par une erreur | Lisez-la sur la carte. Voir [Le compte ne démarre pas](#tradenode-not-starting). |
| Il n'est pas arrivé en ligne à temps | Appuyez sur **Start** et répondez rapidement à la demande de code ou de personnage. |
| L'abonnement a pris fin | Renouvelez-le dans **Billing**, appuyez sur **Start**. |
| Arrêté par le support : **Recent activity** → **Session** affiche « Stopped by support. » | Écrivez au support. |
| Le serveur est passé hors ligne | Attendez. Il revient tout seul. |
| Il demande le mot de passe après une mise à jour du serveur | Saisissez-le et appuyez sur **Sign in**. Enregistrez le mot de passe pour éviter cela. |

<a name="tradenode-searches-stopped"></a>

### Les recherches ont été désactivées

Vous recevez le message **Searches stopped** avec l'une de ces raisons :

- Le personnage n'était pas de retour dans le jeu en 10 minutes. Démarrez le compte, attendez **Online**, démarrez les recherches.
- L'IP propre du groupe est retournée au compte : l'IP a pris fin ou a été annulée. Renouvelez-la ou choisissez-en une autre dans **Group IP**.
- Il n'y avait pas de place : 20 recherches tournent déjà sur cette IP ou avec ce POESESSID. Arrêtez-en quelques-unes, ou voyez [IP supplémentaires](#tradenode-ips).
- L'IP du groupe n'a pas pu être utilisée. Mettez **Group IP** sur **Auto** et démarrez le groupe.
- Le site de trade a refusé le POESESSID. Collez-en un nouveau et démarrez-les.

[Retour au sommaire](#contents)

<a name="tradenode-not-starting"></a>

## Le compte ne démarre pas

Quand **Start** est grisé ou refusé, la carte dit pourquoi.

| Le panneau dit | Quoi faire |
|---|---|
| L'abonnement a expiré, ou il n'y en a pas | Achetez-le ou renouvelez-le dans **Billing**. |
| L'abonnement est gelé par le support | Écrivez au support. Vos jours restants sont conservés. |
| L'abonnement a été annulé par le support | Écrivez au support, ou achetez-en un nouveau. |
| Votre adresse e-mail n'est pas confirmée | Ouvrez le lien dans l'e-mail, ou appuyez sur **Send the link again**. |
| Un autre compte de ce jeu tourne | Appuyez sur **Stop & release** sur lui et attendez **Stopped**. |
| Le compte de l'autre jeu utilise l'abonnement | Arrêtez ce compte, ou achetez aussi un abonnement pour ce jeu. |
| Un autre de vos comptes utilise encore votre abonnement | Si l'un d'eux tourne, appuyez sur **Stop & release** sur lui et attendez **Stopped**. Si aucun ne tourne, appuyez à nouveau sur **Start** dans une minute. Si le message reste, suivez [ces étapes](#tradenode-last-work). |
| Le compte qui utilisait votre abonnement avant termine son dernier travail | Appuyez à nouveau sur **Start** dans quelques secondes. Toujours refusé après deux minutes : voir [Un compte termine son dernier travail](#tradenode-last-work). |
| Le planning donne ce créneau à un autre compte | Démarrez-le dans sa propre plage ou pendant un temps libre, ou mettez le planning sur **Off**. |
| Un mot de passe est nécessaire | Saisissez-le, et enregistrez-le. |
| Une adresse est en cours de préparation pour le compte | Attendez environ une minute, appuyez à nouveau sur **Start**. |
| Les serveurs sont en cours de mise à jour | Attendez la fin de la mise à jour indiquée dans le bandeau. |
| Le serveur ne peut pas être joint | Réessayez dans un instant. Si cela dure, écrivez au support. |
| Aucun serveur n'est attribué, ou aucune adresse n'est libre | Écrivez au support. |
| Le jeu n'est pas encore disponible | Le trade pour ce jeu est désactivé pour le moment, souvent après une mise à jour du jeu. Surveillez le **Changelog**. |

<a name="tradenode-signin-fails"></a>

### La connexion échoue

1. Lisez la raison sur la carte du compte.
2. Vérifiez l'e-mail et le mot de passe : connectez-vous avec eux dans le client normal du jeu ou sur le site officiel. Puis arrêtez le compte ici, ouvrez **Account & session** et tapez-les à nouveau.
3. Saisissez uniquement le code le plus récent. Un plus ancien ne fonctionne plus. Si aucun e-mail n'est arrivé, regardez dans le dossier des spams, appuyez sur **Stop & release**, attendez une minute et appuyez sur **Start**.
4. Le compte doit avoir un personnage dans le jeu que vous avez choisi, POE2 ou POE1.
5. Vérifiez le **Game realm**.
6. Dans le client du jeu, amenez le personnage dans son propre repaire, puis quittez le jeu. Depuis certains autres endroits, le service ne peut pas entrer dans le jeu.
7. Juste après une mise à jour du jeu ou pendant une maintenance du jeu, personne ne peut se connecter. Attendez.
8. N'appuyez pas sur **Start** encore et encore après une erreur. Attendez quelques minutes entre les essais.

Si cela échoue toujours, écrivez au support avec le texte de la carte. N'envoyez jamais votre mot de passe.

[Retour au sommaire](#contents)

<a name="tradenode-notifications"></a>

## Notifications

1. Ouvrez **Notifications**.
2. Appuyez sur **Link Discord** ou **Link Telegram** et suivez les étapes.
3. Cochez les événements que vous voulez, pour chaque canal séparément.
4. Appuyez sur **Send a test**. Cela fonctionne une fois par minute.

**Unlink** déconnecte un canal.

Tant que votre abonnement est actif, lier Discord ici vous donne aussi tout seul le rôle TradeNode sur notre serveur Discord, et avec lui le salon privé TradeNode. Personne n'a à vous le donner. Si le rôle manque, vérifiez que vous avez rejoint le serveur avec le même compte Discord que celui lié ici. S'il n'arrive toujours pas, écrivez au support.

<a name="tradenode-notification-events"></a>

### Événements

| Groupe | Événements |
|---|---|
| Demandent votre attention | **Waiting for you**, **Trading stopped**, **A POESESSID was refused**, **Account stopped**, **Searches stopped**, **Scheduled sign-in failed** |
| Connexion | **Session dropped**, **Search rate limited**, **Server problems**, **Server updates** |
| Achats | **Purchases**, **Failed purchases**, **Purchase summary** |
| Boutique (POE2) | **Item listed in your shop**, **Shop listing problems** |
| Currency Exchange (POE2) | **Exchange order placed**, **Exchange order filled**, **Exchange: stash tab full**, **Exchange: gold limit**, **Exchange problem**, **Exchange stopped** |
| Service | **Updates**, **Service notices**, **Payments and services**, **Billing and service problems** |

Au départ, ceux-ci sont désactivés : **Purchases**, **Failed purchases**, **Search rate limited**, **Item listed in your shop**, **Exchange order placed** et **Exchange order filled**. Cochez-les si vous voulez un message pour chacun.

- **Purchase summary** arrive toutes les 1, 3, 5, 9, 12 ou 24 heures, au choix, et seulement quand quelque chose a été essayé. Si vous changez l'intervalle et enregistrez, il recommence à partir de ce moment : le premier récapitulatif arrive un intervalle complet plus tard et ne couvre que cette période.
- **Billing and service problems** vous dit aussi qu'une IP supplémentaire se termine bientôt, que son renouvellement automatique a échoué ou que sa période est terminée.
- **Message contents** définit quelles lignes contient un message d'achat et leur ordre. **Preview** le montre.
- Pour rendre une recherche muette, ouvrez **Edit this search** et décochez la case de notification à cet endroit.

<a name="tradenode-popups"></a>

### Notifications contextuelles et son dans le panneau

- **Show pop-ups on this panel** les active et les désactive. Le panneau doit être ouvert.
- **Close a pop-up after (seconds)** : de 0 à 3600. 0 la garde jusqu'à ce que vous la fermiez.
- **Play a sound** active le son. Choisissez le son et le volume. Pas de son : cliquez une fois n'importe où sur la page, les navigateurs en ont besoin.

Si aucun message n'arrive sur Discord ou Telegram, vérifiez que votre abonnement est actif, que le canal est lié, que l'événement est coché dans sa colonne et que **Send a test** arrive. Dans Discord, autorisez les messages privés venant du serveur. Dans Telegram, ne bloquez pas le bot.

[Retour au sommaire](#contents)

<a name="tradenode-subscriptions"></a>

## Facturation

**Billing** contient **Optional services**, **Subscription**, **Balance**, **Licence keys**, **Billing history** et **Orders**. Les prix y sont affichés avant que vous payiez.

**Subscription** a une ligne pour POE2 et une ligne pour POE1, chacune avec sa propre date de fin.

- Acheter : appuyez sur **Buy 30 days for POE2** ou **Buy 30 days for POE1**, ou sur **Pay … from balance** dans la ligne. Ce bouton est là quand votre solde suffit.
- Renouveler : appuyez sur **Renew POE2 for 30 days** ou **Renew POE1 for 30 days**. Les 30 jours sont ajoutés à ce qui reste, vous ne perdez donc rien en renouvelant tôt, même avec le renouvellement automatique activé. Il en va de même pour les IP supplémentaires et les assistants. Vous pouvez aussi renouveler après la fin.
- Renouvellement tout seul : cochez **Renew POE2 automatically from my balance** (de même pour POE1). Il paie 24 heures avant la fin. Si le solde est trop bas, rien n'est débité et vous recevez un e-mail. Un seul essai est fait pour chaque période : après une recharge, renouvelez à la main. L'interrupteur reste activé pour la période suivante. Un abonnement déjà terminé n'est pas renouvelé tout seul.
- Gelé par le support : le compte est arrêté et les jours restants sont conservés. Écrivez au support.

Par moments, il n'y a pas de place libre pour un nouvel abonnement, ou les 30 premiers jours coûtent plus cher. **Billing** le dit avant que vous payiez. Le renouvellement garde le prix habituel tant que votre abonnement est actif. Si vous le laissez se terminer et que toutes les places sont prises, le redémarrer coûte autant qu'un nouveau. Renouvelez donc à temps.

<a name="tradenode-pay"></a>

### Payer une commande

Dans le panneau, vous payez en cryptomonnaie. Il n'accepte ni carte bancaire ni PayPal. Choisissez la monnaie dans **Pay with** : la liste montre celles que vous pouvez utiliser en ce moment. Envoyez exactement le montant affiché, sur le même réseau, avant la fin de la facture.

| État de la commande | Quoi faire |
|---|---|
| **Awaiting payment** | Payez-la. **Pay** ou **Resume payment** rouvre la facture. Pour les assistants, **Cancel invoice** l'annule. |
| **Paid** | C'est fait. |
| **Under review** | Le paiement doit être vérifié à la main, par exemple parce que le montant diffère. Écrivez au support si cela dure, et avant de renvoyer quoi que ce soit. En USDT, la commande se termine aussi toute seule si le montant exact affiché arrive avant la fin de son délai. |
| **Expired** | Le temps est écoulé. Ne la payez pas : faites une nouvelle commande. Si vous avez déjà envoyé l'argent, il n'est pas perdu : écrivez au support avec le numéro de commande, il peut le créditer à cette commande. |
| **Canceled** | Elle a été annulée. |

**Par carte bancaire :** achetez une clé TradeNode sur l'une des places de marché Digiseller, Plati ou FunPay, puis [utilisez-la comme bon](#tradenode-vouchers) dans **Billing**. Si la page qui s'ouvre après un achat sur Digiseller dit que Digiseller ne répond pas, rien n'est perdu : rouvrez le même lien dans quelques minutes.

**Essai et remboursements :** TradeNode n'a pas de période d'essai, et les paiements ne sont pas remboursés. Si vous n'êtes pas sûr, lisez d'abord [ce que fait TradeNode](#tradenode) et posez vos questions sur notre serveur Discord avant de payer.

Un paiement en crypto a besoin d'un peu de temps pour être confirmé par le réseau. Un paiement envoyé dans les dernières minutes du délai compte aussi : la commande passe toute seule à **Paid** dès que le paiement est trouvé, même si elle affiche **Expired** d'ici là. Si vous avez payé et que la commande ne change pas, écrivez au support avec le numéro de commande.

<a name="tradenode-balance"></a>

### Solde

Rechargez sous **Balance**. Le panneau montre le montant minimal et maximal. Le solde paie les abonnements, les IP supplémentaires, les assistants et les renouvellements automatiques. Il n'est pas reversé en argent.

<a name="tradenode-vouchers"></a>

### Bons

Une clé de bon donne 30 jours de TradeNode pour le jeu que vous choisissez.

Pour l'utiliser : collez la clé dans **Voucher key**, appuyez sur **Redeem voucher**, puis appuyez sur le bouton du jeu.

Pour en acheter : sous **Buy voucher keys**, choisissez combien, de 1 à 20 en une commande. Après le paiement, appuyez sur **Reveal voucher keys** dans **Orders**. Elles sont montrées une seule fois et aussi envoyées par e-mail. Gardez-les.

Le bouton reste sept jours ou jusqu'à ce que vous appuyiez dessus, sur la page de la commande et dans **Orders**, même si l'e-mail n'a pas pu être remis. Si vous n'avez pas ouvert les clés et que l'e-mail n'est pas arrivé, par exemple parce que l'adresse était fausse, écrivez au support avec le numéro de commande : il peut les envoyer à la bonne adresse.

- Une clé refusée n'est pas consommée. Le message dit pourquoi : par exemple, il peut ne pas y avoir de place pour un nouvel abonnement en ce moment. Essayez plus tard ou demandez au support. Une clé achetée au prix plus élevé, quand toutes les places étaient prises, n'a pas besoin d'une place libre, seulement d'une adresse IP libre. S'il n'y en a pas, le panneau donne la même réponse : « All places on the server are taken right now ». N'achetez alors pas d'autre clé, écrivez au support.
- **Pending subscription credits** (crédits d'abonnement en attente) : appuyez sur **Apply (+30 days)** et choisissez le jeu.

<a name="tradenode-fixer-keys"></a>

### Clés de licence pour POEFixer

**Licence keys** vend des clés pour le programme POEFixer sur votre PC. Elles ne sont pas un abonnement TradeNode, et un abonnement TradeNode n'est pas une clé pour le programme.

1. Choisissez le genre de clé, combien (de 1 à 50) et pour combien de jours (de 1 à 365).
2. Appuyez sur **Buy keys** et payez.
3. Vos clés sont sous **Your keys**. **Copy** en copie une. Les jours commencent quand la clé est utilisée pour la première fois.

[Retour au sommaire](#contents)

<a name="tradenode-security"></a>

## Sécurité du compte web

Ouvrez **Settings**.

- **Change password** vous déconnecte sur tous les appareils. Si vous vous connectez avec Google, appuyez sur **Signed in with Google, or forgot your password? Email me a set-password link** et choisissez un mot de passe depuis l'e-mail.
- **Change email** : saisissez la nouvelle adresse et appuyez sur **Send confirmation link**. L'ancienne adresse reste jusqu'à ce que vous ouvriez le lien.
- **Signed-in devices** montre où vous êtes connecté. **Sign out everywhere** met fin à toutes ces connexions.

Pour activer l'authentification à deux facteurs, saisissez votre mot de passe actuel, appuyez sur **Set up authenticator**, scannez le code avec une application d'authentification, saisissez son code et appuyez sur **Turn on two-factor**. Enregistrez les dix codes de secours : ils sont montrés une seule fois, et chacun ne fonctionne qu'une fois. Puis reconnectez-vous.

Pour la désactiver, appuyez sur **Turn off two-factor**. **Replace recovery codes** en crée dix nouveaux et met fin aux anciens.

Téléphone perdu : connectez-vous avec un code de secours, puis configurez-la à nouveau. Plus de codes de secours : écrivez au support et donnez l'adresse e-mail de votre compte.

Personne du support ne demande votre mot de passe, code de connexion, codes de secours ou POESESSID. Ne les envoyez à personne.

Pour faire supprimer votre compte web et ses données, écrivez au support.

[Retour au sommaire](#contents)

<a name="tradenode-help"></a>

## Mises à jour, support et questions

**Changelog** dans le menu du panneau liste ce qui a changé. La même chose est publiée sur notre serveur Discord.

Pendant une mise à jour du serveur, le panneau affiche un bandeau. Le trade se met en pause. Après la mise à jour, chaque compte qui tournait redémarre et reprend le trade tout seul. Un compte que vous avez arrêté vous-même pendant la mise à jour reste arrêté. Un compte sans mot de passe enregistré peut le demander ensuite.

Si un bouton ne fait rien, ou que le panneau dit que la page n'est plus à jour, rechargez la page et appuyez à nouveau.

Support : notre [serveur Discord](https://discord.gg/ysg64jfG62). Le panneau affiche les contacts actuels partout où il vous demande d'écrire au support.

Envoyez : quel jeu, le nom du compte dans le panneau, le texte du message ou du bandeau, et le numéro de **Case** de l'achat ou le numéro de commande. N'envoyez jamais de mots de passe, de codes, de clés de bon ou de POESESSID.

<a name="tradenode-faq"></a>

### Questions fréquentes

*Mon ordinateur doit-il être allumé ?* Non. TradeNode fonctionne avec votre ordinateur éteint. Fermez le panneau quand les recherches tournent.

*Mon personnage doit-il être en ligne sur mon PC ?* Non. Quittez le jeu : TradeNode connecte lui-même le compte.

*Quel Game realm est le meilleur ?* **Texas (US)**. Il est marqué **Best** dans le panneau. Les royaumes sont les serveurs de connexion du jeu. Pour TradeNode, le royaume proche de chez vous n'a pas d'importance, car votre ordinateur n'intervient pas.

*Puis-je jouer pendant qu'il fait du trade ?* Pas sur le même compte de jeu. Appuyez d'abord sur **Stop & release**, ou jouez sur un autre compte.

*Achète-t-il des objets déjà en vente ?* Non. Une recherche n'achète que ce qui est mis en vente après que vous l'avez démarrée.

*Search refresh achète-t-il plus vite ?* Non. Il répète une recherche sur chaque IP pour attraper les annonces que la recherche en direct a manquées : voir [Search refresh](#tradenode-search-refresh).

*Deux comptes peuvent-ils faire du trade en même temps ?* Un de chaque jeu, avec un abonnement pour chaque jeu. Deux comptes du même jeu se relaient, même avec deux abonnements : voir [Planning](#tradenode-schedule).

*Y a-t-il une limite de dépenses ?* Non. Fixez des limites de prix dans les recherches et utilisez le [filtre de monnaie](#tradenode-currency-filter).

*Pourquoi un objet que je ne voulais pas a-t-il été acheté ?* Il correspondait à l'une de vos recherches. Ouvrez sa ligne dans **Trade Logs** pour voir laquelle, et rendez cette recherche plus précise.

*Pourquoi un objet acheté n'est-il pas dans mon coffre ?* Vérifiez d'abord le sac : le dépôt ne commence que quand le sac dépasse votre pourcentage. Un objet qui couvre une [case protégée](#tradenode-protected-cells) sans monnaie y reste. Vérifiez ensuite les autres onglets, et sur POE2 la boutique si la mise en vente est activée.

*Me faut-il une clé POEFixer ?* Non. TradeNode a son propre abonnement.

*Fait-il aussi du craft, ou joue-t-il des cartes ?* Non. TradeNode ne fait que du trade : il achète, utilise le coffre et, sur POE2, met des objets en vente et utilise le marché d'échange de monnaies.

*Quelle recherche a acheté cet objet ?* Sa ligne dans **Trade Logs** nomme le groupe et la description de la recherche.

*Fonctionne-t-il après une mise à jour du jeu ?* Il peut se mettre en pause jusqu'à ce que le service soit prêt pour la nouvelle version. Le **Changelog** et notre serveur Discord disent quand.

*Puis-je payer par carte bancaire ?* Pas dans le panneau, mais sur les places de marché Digiseller, Plati et FunPay : voir [Payer une commande](#tradenode-pay).

*Y a-t-il un essai ou un remboursement ?* Non. TradeNode n'a pas de période d'essai, et les paiements ne sont pas remboursés.

*Est-ce sans danger pour mon compte de jeu ?* Non, personne ne peut le promettre. Le trade automatique est plus risqué que les autres fonctions de nos programmes. TradeNode joue le compte à votre place, et les conditions d'utilisation du jeu limitent le jeu automatisé. Des comptes de jeu qui font du trade tout seuls sont bel et bien bannis. N'utilisez pas un compte que vous ne pouvez pas vous permettre de perdre. La décision vous appartient.

[Retour au sommaire](#contents)
