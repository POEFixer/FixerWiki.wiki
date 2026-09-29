# Trade Bridge (Browser-Erweiterung)

[Alle Sprachen](Home) · [Benutzerhandbuch](wiki_de) · [Handel einrichten](wiki_de#trade)

Die kostenlose Erweiterung Trade Bridge nutzt die Anmeldung deines Browsers auf der Handelsseite, um Gegenstände zu finden und Verkäufer zu kontaktieren. POEFixer führt die Käufe aus. Lasse POEFixer und den Browser auf demselben Computer laufen.

Suchen, Kaufoptionen und Protokolle verwaltest du in POEFixer. Im Modus **Browser-Erweiterung** musst du keine Cookies kopieren. Deine Lizenz muss die verwendeten Handelsfunktionen enthalten.

[Installieren](#install) · [Verbinden](#connect) · [Gegenstände kaufen](#use) · [Remote-Agent](#remote-agent) · [Hilfe](#help)

<a id="1-how-it-works"></a>
<a id="2-install-the-extension"></a>
<a id="install"></a>

## Erweiterung installieren

Wähle die Anleitung für deinen Browser. Die Erweiterung wird mit POEFixer mitgeliefert.

<a id="chrome--edge"></a>
<a id="chrome-edge"></a>

### Chrome oder Edge

1. Öffne in POEFixer **Konfiguration → Handel** und wähle **Browser-Erweiterung** unter **Handelsdatenquelle**.
2. Klicke auf **Installationshilfe…**. Dadurch werden beide Erweiterungsordner vorbereitet und diese Anleitung geöffnet.
3. Klicke in der Erfolgsmeldung unter **Chrome / Edge** neben dem angezeigten Ordnerpfad auf **Copy**. Verwende diesen Ordner für Chrome oder Edge.
4. Öffne `chrome://extensions` in Chrome oder `edge://extensions` in Edge.
5. Aktiviere **Developer mode**.
6. Klicke auf **Load unpacked**. Füge den kopierten Ordnerpfad ein und wähle diesen Ordner.

Entpacke für die manuelle Installation `Resources\extension\poefixer-extension-chrome.zip` aus deinem POEFixer-Ordner. Wähle in Schritt 5 den entpackten Ordner mit der Datei `manifest.json`.

Klicke nach einem POEFixer-Update erneut auf **Installationshilfe…**, um frische Ordner bereitzustellen, öffne dann die Erweiterungsseite des Browsers und klicke bei Trade Bridge auf **Reload**. Hast du aus einer ZIP-Datei installiert, entpacke vorher die neue Version.

<a id="firefox"></a>

Entpacke `Resources\extension\poefixer-extension-firefox.zip` aus deinem POEFixer-Ordner.

### Firefox

Für eine manuelle Installation

1. Öffne in POEFixer **Konfiguration → Handel** und wähle **Browser-Erweiterung** unter **Handelsdatenquelle**.
2. Klicke auf **Installationshilfe…**. Dadurch werden beide Erweiterungsordner vorbereitet und diese Anleitung geöffnet.
3. Klicke in der Erfolgsmeldung unter **Firefox** neben dem angezeigten Ordnerpfad auf **Copy**.
4. Öffne `about:debugging#/runtime/this-firefox` in Firefox.
5. Klicke auf **Load Temporary Add-on…** und wähle `manifest.json` im kopierten Firefox-Ordner.
6. Wiederhole dies nach einem Firefox-Neustart; temporäre Add-ons bleiben nicht installiert.

Eine dauerhafte Firefox-Installation erfordert ein von Mozilla signiertes Add-on. Für die mitgelieferte ZIP-Datei gelten die obigen Schritte zur temporären Installation.

Klicke nach einem POEFixer-Update erneut auf **Installationshilfe…**, kopiere den neuen **Firefox**-Pfad, wähle dessen `manifest.json` aus und klicke anschließend bei Trade Bridge auf **Reload**. Wiederhole dies nach jedem Firefox-Neustart.
<a id="then-connect"></a>
<a id="connect"></a>

## Mit POEFixer verbinden

1. Lasse **Konfiguration → Handel → Handelsdatenquelle** auf **Browser-Erweiterung** eingestellt.
2. Merke dir den **Port**. Standard ist **47362**. Ist die Bridge gestoppt, klicke auf **Brücke starten**.
3. Öffne das Erweiterungs-Popup im Browser. Trage denselben **Port** ein und klicke auf **Save**.
4. Prüfe, ob das Popup **Host: connected** anzeigt.
5. Melde dich in diesem Browser auf der offiziellen Handelsseite mit dem Konto an, mit dem du handeln möchtest.

Lasse für **Memory** oder **WGC** das Spiel laufen. Melde dich für [Packages](wiki_de#packages) über POEFixer an; der Spielclient kann geschlossen bleiben.

<a id="3-use-it"></a>
<a id="use"></a>

## Gegenstände finden und kaufen

1. Erstelle auf der offiziellen Handelsseite eine Suche für das richtige Spiel und die richtige Liga. Setze einen Preis, den du bezahlen möchtest, und kopiere die Such-URL.
2. Öffne **Handelslinks** in POEFixer und klicke auf **+** oberhalb der Suchen. Füge die Adresse ein, gib einen Namen an und klicke auf **URL verfolgen**.
3. Prüfe die Währungsfilter der Suche und deine [Ausgabenlimits](wiki_de#spend-limit).
4. Klicke auf **Play** bei der Suche, um passende neue Angebote zu kaufen. Mit **Stop** hältst du die Suche an.

Die Erweiterung öffnet für jede aktive Suche einen angehefteten Hintergrund-Tab. Lasse diese Tabs geöffnet und bleibe angemeldet. Du musst Live Search im Browser nicht von Hand starten. Prüfe den Suchstatus in POEFixer, um zu sehen, wann die Suche bereit ist.

Zeigt die Handelsseite in einem dieser angehefteten Tabs eine Browserprüfung, setzt POEFixer den Status dieser Suche auf **Cloudflare**, benachrichtigt dich, und das Symbol der Erweiterung zeigt **!**. Öffne diesen angehefteten Tab im Browser und schließe die Prüfung ab; die Suche verbindet sich danach von selbst.

Stoppe für vorhandene Angebote die Live-Suchen und klicke auf den **Einkaufswagen** der Suche. Wähle eine Stückzahl oder **ALLE Gelisteten kaufen**. Manual Buy und Live-Suchen können nicht gleichzeitig laufen. Prüfe die Ergebnisse unter **Handelsprotokolle**.

<a id="packages-multi-item-seller-batches"></a>
Kaufoptionen stellst du unter **Konfiguration → Handel** ein. Es gelten dieselben [Auto-Stash](wiki_de#auto-stash)-Einstellungen. In Packages können mehrere passende Gegenstände eines Verkäufers bei einem Besuch gekauft werden. Prüfe ein Ergebnis mit **Unknown**, bevor du denselben Gegenstand erneut zu kaufen versuchst.

<a id="remote-agent"></a>

## Optional: Remote TLS agent

Dies ist eine separate Datenquelle für Nutzer mit einem eigenen Linux-Host. POEFixer muss auf deinem PC weiterlaufen. Für den Handel bei ausgeschaltetem PC siehe [TradeNode](wiki_de#tradenode).

1. Wähle **Remote-TLS-Agent** unter **Konfiguration → Handel**. Führe die dort angezeigten Installationsanweisungen auf deinem Linux-Host aus.
2. Trage unter **Remote-TLS-Agenten** den Host in **Agent-Adresse** ein. Verwende `host` oder `host:port`; Standardport ist **47362**. Der Port muss durch die Firewalls des Hosts und Hostinganbieters erreichbar sein.
3. Klicke auf **Generieren**, kopiere den **Pairing-Code** und füge den vollständigen Code in die Kopplungsabfrage des Installers ein.
4. Trage deine **POESESSID** unter **Trade-Cookies** auf derselben Seite ein. Siehe [Handels-Cookies](Trade-Cookies-DE).
5. Klicke auf **Brücke starten** und warte auf **Agent verbunden**.

<a id="several-agents"></a>

### Mehrere Agenten

POEFixer kann mehrere Agenten verwenden, einen pro Linux-Host. Klicke auf **Agent hinzufügen** und gib dem neuen Agenten wie in Schritt 2 und 3 eine eigene Adresse und einen eigenen Pairing-Code. Jede Suchgruppe wählt ihren Agenten unter **Agent** in ihren **Gruppeneinstellungen**; Suchen ohne Gruppe und Gruppen ohne Auswahl laufen auf dem **Standard-Agent**.

- Eine Suche läuft nur auf einem Agenten. Steht dieselbe Suche in zwei Gruppen mit verschiedenen Agenten, zeigt die zweite Kopie **Doppelte Suche** und läuft nicht.
- Finden mehrere Agenten im selben Moment einen Gegenstand, kauft POEFixer über den ersten; die anderen warten, bis dieser Kauf beendet ist.
- Ist ein Agent offline, zeigen seine Suchen **Agent nicht bereit**. Sie werden nicht auf einen anderen Agenten verschoben.

Eine geänderte Adresse oder ein geänderter Kopplungsschlüssel wird von selbst übernommen: Nur dieser Agent verbindet sich neu. Einen neuen Kopplungsschlüssel musst du auch mit `pfx pair` auf dem Host eingeben. Meldet POEFixer einen veralteten Agenten, führe auf diesem Host `sudo pfx update` aus. Ein Agent bedient jeweils eine POEFixer-Instanz. Der Remote TLS agent unterstützt den koreanischen Realm nicht.

<a id="5-troubleshooting"></a>
<a id="help"></a>

## Hilfe

| Anzeige | Lösung |
|---|---|
| **Host: disconnected** | Lasse POEFixer geöffnet, starte die Bridge und stelle in der Anwendung und im Popup denselben Port ein. |
| Erweiterung verbunden, aber Kaufen nicht verfügbar | Prüfe den Konto-/Spielstatus und die Meldung in POEFixer. Schließe bei Packages Anmeldung und Charakterauswahl ab. |
| Eine Suche wird nicht bereit | Öffne ihren angehefteten Tab und prüfe die Anmeldung auf der Handelsseite. Schließe eventuelle Browserprüfungen ab. |
| Status **Cloudflare** | Öffne den angehefteten Tab dieser Suche im Browser und schließe die Prüfung ab. Die Suche verbindet sich danach von selbst. |
| Browser-Erweiterung ist veraltet | Aktualisiere POEFixer und lade danach die Erweiterung neu. |
| Port wird bereits verwendet | Wähle in POEFixer und im Popup einen anderen Port und starte die Bridge neu. |
| Agent kann nicht verbinden | Prüfe Adresse, Dienst und beide Firewalls. Wird die Kopplung abgelehnt, gib einen neuen Kopplungscode auf dem Host ein. |

[Zurück zum Benutzerhandbuch](wiki_de) · [Handels-Cookies](Trade-Cookies-DE) · [Weitere Hilfe](wiki_de#help)
