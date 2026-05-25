[← Home](Home)

---

# Cookies de trading

POE2Fixer a besoin de deux cookies de votre session navigateur `pathofexile.com` pour effectuer des requêtes de trading en votre nom :

- `POESESSID` — votre jeton de session connecté.
- `cf_clearance` — cookie d'autorisation anti-bot Cloudflare.

Ils sont saisis manuellement dans **Configuration → Settings → Trade Cookies**. Les valeurs sont chiffrées au repos (Windows DPAPI, liées à la machine) et conservées en mémoire dans un `SecureString` qui s'efface lui-même à la fermeture de l'application.

## Comment les obtenir

1. Ouvrez `https://www.pathofexile.com` dans votre navigateur habituel (Chrome, Edge ou Firefox) et connectez-vous. Effectuez la vérification Cloudflare si elle apparaît.
2. Appuyez sur **F12** pour ouvrir les DevTools.
3. Allez dans l'onglet **Application** (Chrome / Edge) ou **Storage** (Firefox) → **Cookies** → sélectionnez `pathofexile.com`.
4. Trouvez la ligne `POESESSID`, double-cliquez sur sa **Valeur**, appuyez sur **Ctrl+C**.

   *(Screenshot : DevTools affichant POESESSID en surbrillance)*
5. Dans POE2Fixer, cliquez sur le bouton 📋 **Paste** à côté de *POESESSID* dans les Settings.
6. Répétez pour `cf_clearance`.

## Quand actualiser

- `POESESSID` expire lorsque vous vous déconnectez de pathofexile.com dans votre navigateur, ou après quelques semaines d'inactivité. Si le trading cesse de fonctionner avec HTTP 401, actualisez les deux cookies.
- `cf_clearance` expire après ~1 heure d'inutilisation, ou chaque fois que Cloudflare décide de vous re-challenger. Si le trading retourne HTTP 403, actualisez `cf_clearance`.

## Pourquoi pas de navigateur intégré ?

Les versions précédentes utilisaient un Microsoft Edge WebView2 intégré pour récupérer ces cookies automatiquement. Cela ajoutait ~250 Mo de runtime, dépendait d'un runtime WebView2 installé séparément et compliquait la compatibilité anti-triche. La saisie manuelle est une configuration unique ; les valeurs sont stockées chiffrées et ne quittent jamais votre machine.

## Sécurité

- Stocké comme un seul blob DPAPI : `Configs/general/cookies.dat`. Le fichier est illisible sur toute autre machine.
- Le fichier `config.json` ne contient **pas** de cookies (ils sont séparés pour éviter la fuite via une config en clair).
- L'interface des paramètres ne permet pas de copier les valeurs en retour — l'affichage masqué utilise un label non-copiable, pas un champ de texte. Le bouton de révélation affiche la valeur sur place pour vérification uniquement.


---

[← Home](Home)
