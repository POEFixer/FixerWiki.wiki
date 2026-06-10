[← Home](Home)

---

# Cookies de trading

POE2Fixer a besoin de deux cookies de votre session navigateur `pathofexile.com` pour effectuer des requêtes de trading en votre nom :

- `POESESSID` — votre jeton de session connecté.
- `cf_clearance` — cookie d'autorisation anti-bot Cloudflare.

Ils sont saisis manuellement dans **Configuration → Settings → Trade Cookies**. Les valeurs sont chiffrées au repos (Windows DPAPI, liées à la machine) et conservées en mémoire dans un `SecureString` qui s'efface lui-même à la fermeture de l'application.

## Sélection du navigateur

Les requêtes de trading se font passer pour un vrai navigateur, et `cf_clearance` ne fonctionne qu'avec le navigateur exact qui l'a émis. **Google Chrome ou Firefox doit être installé** — choisissez-en un dans le sélecteur *Browser* en haut de la section Trade Cookies et copiez toujours les cookies depuis ce même navigateur sur ce PC. POE2Fixer adapte automatiquement son identité de trading à la version installée du navigateur sélectionné (les cookies d'un autre navigateur, par exemple Edge, ne passeront pas la vérification du site de trade).

## Comment les obtenir

1. Installez Google Chrome ou Firefox et sélectionnez le même navigateur dans le sélecteur *Browser*.
2. Ouvrez `https://www.pathofexile.com/trade2/` dans ce navigateur et connectez-vous. Effectuez la vérification Cloudflare si elle apparaît.
3. Appuyez sur **F12** pour ouvrir les DevTools → onglet **Application** (Chrome) ou onglet **Stockage** (Firefox) → **Cookies** → sélectionnez `pathofexile.com`.
4. Trouvez la ligne `POESESSID`, double-cliquez sur sa **Valeur**, appuyez sur **Ctrl+C**.

   *(Screenshot : DevTools affichant POESESSID en surbrillance)*
5. Dans POE2Fixer, cliquez sur le bouton 📋 **Paste** à côté de *POESESSID* dans les Settings.
6. Répétez pour `cf_clearance`, puis appuyez sur **Vérifier les cookies**.

## Vérification des cookies

Le bouton **Vérifier les cookies** charge le site de trade avec vos cookies et vérifie si un `POETOKEN` est émis :

- **POETOKEN reçu** — les cookies passent entièrement la vérification du site de trade ; tout est prêt.
- **POETOKEN non reçu** — vous pouvez tout de même continuer (le token est optionnel et le trading fonctionne sans lui), mais si le trading dysfonctionne, collez des cookies frais depuis le navigateur sélectionné et vérifiez à nouveau.

## Quand actualiser

- `POESESSID` expire lorsque vous vous déconnectez de pathofexile.com dans votre navigateur, ou après quelques semaines d'inactivité. Si le trading cesse de fonctionner avec HTTP 401, actualisez les deux cookies.
- `cf_clearance` expire après ~1 heure d'inutilisation, ou chaque fois que Cloudflare décide de vous re-challenger. Si le trading retourne HTTP 403, actualisez `cf_clearance`.

## Sécurité

- Stocké comme un seul blob DPAPI : `Configs/general/cookies.dat`. Le fichier est illisible sur toute autre machine.
- Le fichier `config.json` ne contient **pas** de cookies (ils sont séparés pour éviter la fuite via une config en clair).
- L'interface des paramètres ne permet pas de copier les valeurs en retour — l'affichage masqué utilise un label non-copiable, pas un champ de texte. Le bouton de révélation affiche la valeur sur place pour vérification uniquement.


---

[← Home](Home)
