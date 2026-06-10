[← Home](Home)

---

# Trade Cookies

POE2Fixer benötigt zwei Cookies aus Ihrer `pathofexile.com`-Browsersitzung, um Handelsanfragen in Ihrem Namen zu stellen:

- `POESESSID` — Ihr eingeloggter Sitzungstoken.
- `cf_clearance` — Cloudflare-Anti-Bot-Clearance-Cookie.

Diese werden manuell in **Configuration → Settings → Trade Cookies** eingegeben. Die Werte werden bei Speicherung verschlüsselt (Windows DPAPI, maschinengebunden) und im Speicher in einem `SecureString` gehalten, der sich beim Beenden der App selbst löscht.

## Browser-Auswahl

Handelsanfragen geben sich als echter Browser aus, und `cf_clearance` funktioniert nur zusammen mit genau dem Browser, der es ausgestellt hat. **Google Chrome oder Firefox muss installiert sein** — wählen Sie einen davon im *Browser*-Selektor oben im Bereich Trade Cookies aus und kopieren Sie die Cookies immer aus genau diesem Browser auf diesem PC. POE2Fixer gleicht seine Handelsidentität automatisch an die installierte Version des ausgewählten Browsers an (Cookies aus einem anderen Browser, z. B. Edge, bestehen die Prüfung der Handelsseite nicht).

## So bekommen Sie sie

1. Installieren Sie Google Chrome oder Firefox und wählen Sie denselben Browser im *Browser*-Selektor aus.
2. Öffnen Sie `https://www.pathofexile.com/trade2/` in diesem Browser und melden Sie sich an. Schließen Sie die Cloudflare-Prüfung ab, falls sie erscheint.
3. Drücken Sie **F12**, um DevTools zu öffnen → Tab **Application** (Chrome) oder Tab **Storage** (Firefox) → **Cookies** → wählen Sie `pathofexile.com`.
4. Finden Sie die Zeile `POESESSID`, doppelklicken Sie auf den **Wert** und drücken Sie **Strg+C**.

   *(Screenshot: DevTools mit hervorgehobenem POESESSID)*
5. In POE2Fixer klicken Sie auf die 📋 **Paste**-Schaltfläche neben *POESESSID* in den Einstellungen.
6. Wiederholen Sie dies für `cf_clearance` und drücken Sie dann **Cookies prüfen**.

## Cookies prüfen

Die Schaltfläche **Cookies prüfen** lädt die Handelsseite mit Ihren Cookies und prüft, ob ein `POETOKEN` ausgestellt wird:

- **POETOKEN erhalten** — die Cookies bestehen die Prüfung der Handelsseite vollständig; Sie können loslegen.
- **POETOKEN nicht erhalten** — Sie können trotzdem fortfahren (der Token ist optional und der Handel funktioniert auch ohne ihn), aber wenn der Handel Probleme macht, fügen Sie frische Cookies aus dem ausgewählten Browser ein und prüfen Sie erneut.

## Wann aktualisieren

- `POESESSID` läuft ab, wenn Sie sich auf pathofexile.com in Ihrem Browser abmelden oder nach einigen Wochen Inaktivität. Wenn der Handel mit HTTP 401 nicht mehr funktioniert, aktualisieren Sie beide Cookies.
- `cf_clearance` läuft nach ~1 Stunde Nichtbenutzung ab oder wann immer Cloudflare beschließt, Sie erneut zu prüfen. Wenn der Handel HTTP 403 zurückgibt, aktualisieren Sie `cf_clearance`.

## Sicherheit

- Gespeichert als einzelner DPAPI-Blob: `Configs/general/cookies.dat`. Die Datei ist auf keiner anderen Maschine lesbar.
- Die `config.json`-Datei enthält **keine** Cookies (sie sind getrennt, um ein Leak über Klartext-Config zu vermeiden).
- Die Einstellungs-UI erlaubt es nicht, Werte zurückzukopieren — die maskierte Anzeige verwendet ein nicht kopierbares Label, kein Texteingabefeld. Die Anzeigen-Schaltfläche zeigt den Wert nur zur Verifizierung an Ort und Stelle.


---

[← Home](Home)
