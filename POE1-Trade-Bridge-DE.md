# Trade Bridge für POE1Fixer (Browser-Erweiterung)

Diese Seite gilt für POE1Fixer, das Programm für Path of Exile 1. Für Path of Exile 2 lies [Trade Bridge für POE2Fixer](Trade-Bridge-DE): Die Installation ist dort anders.

[Alle Sprachen](Home) · [POE1Fixer-Anleitung](POE1Fixer-DE) · [Handels-Cookies für POE1Fixer](POE1-Trade-Cookies-DE)

Trade Bridge ist eine kostenlose Browser-Erweiterung. Sie nutzt die Handelsseite, bei der du angemeldet bist, findet die Gegenstände und gibt sie an POE1Fixer weiter, das sie im Spiel kauft. Du kopierst keine Cookies. Der Browser, POE1Fixer und das Spiel laufen auf demselben Computer.

Die Erweiterung heißt "POEFixer Trade Bridge". Eine Erweiterung bedient beide Programme.

[Installieren](#install) · [Verbinden](#connect) · [Benutzen](#use) · [Aktualisieren](#update) · [Remote-Agent](#remote-agent) · [Hilfe](#help)

<a id="install"></a>
## Erweiterung installieren

Die Erweiterung liegt POE1Fixer bei, im Ordner `Resources\extension` neben dem Programm. Du lädst sie von Hand; POE1Fixer hat keinen Installationsknopf. Erwähnt eine Meldung des Programms "Assisted install", folge stattdessen dieser Seite.

<a id="chrome-edge"></a>
### Chrome oder Edge

1. Öffne `chrome://extensions` in Chrome oder `edge://extensions` in Edge.
2. Schalte den "Entwicklermodus" (Developer mode) ein.
3. Klicke auf "Entpackte Erweiterung laden" (Load unpacked).
4. Wähle den Ordner `Resources\extension\chrome` in deinem POE1Fixer-Ordner. Er enthält die Datei `manifest.json`.
5. "POEFixer Trade Bridge" erscheint in der Liste. Lass sie eingeschaltet.

Gibt es keinen Ordner `chrome`, entpacke `poefixer-extension-chrome.zip` aus `Resources\extension` in einen neuen Ordner und wähle diesen. Lösche den Ordner danach nicht: Der Browser liest die Erweiterung von dort.

<a id="firefox"></a>
### Firefox

Du brauchst Firefox 128 oder neuer.

1. Entpacke `poefixer-extension-firefox.zip` aus `Resources\extension` in einen neuen Ordner.
2. Öffne `about:debugging#/runtime/this-firefox`.
3. Klicke auf "Temporäres Add-on laden…" (Load Temporary Add-on…) und wähle `manifest.json` in diesem Ordner.

Firefox entfernt temporäre Add-ons beim Schließen. Wiederhole die Schritte 2 und 3 nach jedem Start von Firefox.

<a id="connect"></a>
## Mit POE1Fixer verbinden

1. Öffne in POE1Fixer **Handel → Einstellungen**. Stelle unter **Handelsdatenquelle** die **Quelle** auf **Browser-Erweiterung**. Das ist die Voreinstellung.
2. Sieh dir den **Port** an. Voreingestellt ist 47362.
3. In der Zeile **Brücke** muss auf dem Knopf **Brücke stoppen** stehen: Die Brücke startet von selbst mit dem Programm. Steht dort **Brücke starten**, klicke darauf.
4. Melde dich im Browser auf `https://www.pathofexile.com/trade` mit dem Konto an, auf dem du spielst.
5. Klicke auf das Symbol der Erweiterung. Dort muss "Host: connected" stehen. Weicht der Port dort ab, trage denselben Port ein und klicke auf "Save".
6. POE1Fixer zeigt jetzt **Erweiterung verbunden**.

Zum Trennen klicke auf **Brücke stoppen**.

POE1Fixer und POE2Fixer: Ein Lizenzschlüssel kann immer nur eines von beiden gleichzeitig ausführen, schließe also POE2Fixer, bevor du POE1Fixer startest. Beide verwenden zunächst Port 47362, und nur ein Programm kann einen Port belegen. Betreibst du beide mit zwei Schlüsseln, gib einem Programm einen anderen Port und verwende für diesen Port einen zweiten Browser oder ein zweites Browserprofil: Die Erweiterung verbindet sich nur mit einem Port.

Nach einer Portänderung klicke auf **Brücke stoppen** und **Brücke starten**. Erlaubt sind Ports von 1024 bis 65535.

<a id="use"></a>
## Gegenstände finden und kaufen

1. Erstelle auf der Handelsseite eine Suche und kopiere ihre Adresse.
2. Öffne in POE1Fixer **Handel → Handelslinks**, klicke auf +, füge die Adresse ein und klicke auf **URL verfolgen**.
3. Klicke auf den Play-Knopf der Suche. Der Status wird **Überwachung**.

Die Erweiterung öffnet für jede laufende Suche einen angehefteten Tab. Lass diese Tabs offen. Die Live-Suche musst du auf der Seite nicht selbst starten.

Manchmal fragt die Handelsseite in einem angehefteten Tab "Verify you are human". Das Symbol der Erweiterung zeigt dann "!". Öffne diesen Tab und bestehe die Prüfung; die Suche verbindet sich von selbst. Bei mehreren Suchen reicht meist eine bestandene Prüfung: Die Erweiterung lädt die anderen Tabs neu. Der Knopf "Show tab" im Fenster der Erweiterung öffnet den richtigen Tab.

Preisfilter, **Manueller Kauf**, Limits und Protokolle sind in der [POE1Fixer-Anleitung](POE1Fixer-DE#trade) beschrieben.

<a id="update"></a>
## Erweiterung aktualisieren

Nach einem Update von POE1Fixer führt der Browser noch die alte Erweiterung aus. Bis du sie aktualisierst, kann das Kaufen mit der Meldung **Erweiterung veraltet — aktualisiere sie** abgeschaltet sein.

- Chrome oder Edge: Öffne die Erweiterungsseite und klicke auf den Neu-laden-Knopf von Trade Bridge. Hast du selbst eine ZIP-Datei entpackt, entpacke zuerst die neue in denselben Ordner.
- Firefox: Entpacke die neue ZIP-Datei und lade `manifest.json` erneut.

"Extension newer than client" bedeutet das Gegenteil: Aktualisiere POE1Fixer.

<a id="turn-off"></a>
## Ausschalten

- Für eine Weile: Klicke unter **Handel → Einstellungen** auf **Brücke stoppen**.
- Zum Handeln ohne Browser: Stelle die **Quelle** auf **Integriert (tls-client)** und trage [Cookies](POE1-Trade-Cookies-DE) ein. Laufende Suchen stoppen, wenn du die Quelle änderst.
- Für immer: Entferne die Erweiterung auf der Erweiterungsseite des Browsers.

<a id="remote-agent"></a>
## Optional: Remote-TLS-Agent

Diese Quelle ist für Nutzer mit einem eigenen Linux-Host: 64 Bit (x86-64), mit Administratorrechten (root). Die Suchen laufen dort; POE1Fixer und das Spiel bleiben auf deinem Computer geöffnet. Das ist nicht [TradeNode](TradeNode-DE).

1. Stelle unter **Handel → Einstellungen** die **Quelle** auf **Remote-TLS-Agent**.
2. Kopiere den Befehl aus **Auf dem Host installieren** und führe ihn auf deinem Linux-Host aus.
3. Trage den Host in **Agent-Adresse** ein: `host` oder `host:port`. Ohne Portangabe ist es 47362. Dieser Port muss auf dem Host und im Hosting-Panel für eingehende Verbindungen offen sein.
4. Jetzt erscheint der **Pairing-Code**. Klicke daneben auf **Kopieren** und füge ihn auf dem Host ein, wenn der Installer danach fragt. Meldet das Programm, dass es noch keinen Kopplungsschlüssel gibt, klicke zuerst auf **Generieren**.
5. Trage auf derselben Seite unter **Trade-Cookies** die **POESESSID (erforderlich)** ein. Siehe [Handels-Cookies](POE1-Trade-Cookies-DE).
6. Wird der Knopf **Brücke neu starten** angezeigt, klicke darauf. Klicke dann auf **Brücke starten** und warte auf **Agent verbunden**.

**Generieren** erzeugt einen neuen Kopplungsschlüssel, und der alte Pairing-Code funktioniert nicht mehr. Gib den neuen Code auf dem Host mit `sudo pfx pair` ein. `pfx status` zeigt, ob der Agent läuft, `sudo pfx update` aktualisiert ihn, `sudo pfx uninstall` entfernt ihn.

POE1Fixer verwendet einen Agenten, und ein Agent bedient immer nur ein Programm. Hat ein anderes Programm ihn übernommen, klicke auf **Neu verbinden**.

Um ihn nicht mehr zu verwenden, wähle eine andere **Quelle**.

<a id="help"></a>
## Hilfe

| Was du siehst | Was zu tun ist |
|---|---|
| "Browser extension is not connected" | Öffne den Browser, prüfe, ob die Erweiterung eingeschaltet ist, klicke auf **Brücke starten** und vergleiche den Port an beiden Stellen |
| **Warte auf Erweiterung…** bleibt stehen | Der Browser ist geschlossen, die Erweiterung ist aus oder ihr Port ist ein anderer |
| **Gestoppt** bleibt nach **Brücke starten** stehen | Ein anderes Programm belegt den Port, meist POE2Fixer. Schließe es oder ändere den Port an beiden Stellen. |
| "Host: disconnected" in der Erweiterung | POE1Fixer ist geschlossen oder die Brücke ist gestoppt |
| **Erweiterung veraltet — aktualisiere sie** | [Aktualisiere die Erweiterung](#update) |
| **Einstellungen geändert – starten Sie die Bridge neu, um sie anzuwenden** | Klicke auf **Brücke stoppen**, dann auf **Brücke starten** |
| "Extension newer than client" | Kaufen funktioniert weiterhin. Aktualisiere POE1Fixer, sobald du kannst. |
| Eine Suche bleibt bei **Verbinde...** | Öffne ihren angehefteten Tab. Melde dich an und bestehe die Browserprüfung. Hilft das nicht, [aktualisiere die Erweiterung](#update). |
| "Wrong account" | Der Browser ist mit einem anderen Konto angemeldet als das Spiel. Wechsle es und starte die Suchen neu. |
| Es verbindet sich, aber es wird nichts gekauft | Siehe [Es wird nichts gekauft](POE1Fixer-DE#nothing-is-bought) |
| "Remote agent not ready" | Prüfe die Adresse, den offenen Port und `pfx status` auf dem Host |
| Der Agent hat den Kopplungsschlüssel abgelehnt | Kopiere einen frischen **Pairing-Code** und gib ihn auf dem Host mit `sudo pfx pair` ein |
| "Der Remote-Agent ist veraltet" | Führe auf dem Host `sudo pfx update` aus |
| "Another POEFixer instance took over this agent" | Klicke auf **Neu verbinden**. Ein Agent bedient immer nur ein Programm. |

[Zurück zur POE1Fixer-Anleitung](POE1Fixer-DE) · [Handels-Cookies für POE1Fixer](POE1-Trade-Cookies-DE)
