# Trade Bridge (Browser-Erweiterung)

Diese Seite gilt für POE2Fixer, das Programm für Path of Exile 2. Für Path of Exile 1 lies [Trade Bridge für POE1Fixer](POE1-Trade-Bridge-DE).

[Alle Sprachen](Home) · [Benutzerhandbuch](wiki_de) · [Handel einrichten](wiki_de#trade) · [TradeNode](TradeNode-DE)

Die kostenlose Erweiterung Trade Bridge nutzt die Anmeldung deines Browsers auf der Handelsseite, um Gegenstände zu finden und Verkäufer anzuschreiben. Die Käufe führt POEFixer aus. Lass POEFixer und den Browser auf demselben Computer laufen.

Suchen, Kaufeinstellungen und Protokolle verwaltest du in POEFixer. Im Modus **Browser-Erweiterung** musst du keine Cookies kopieren. Deine Lizenz muss die Handelsfunktionen enthalten, die du nutzt.

[Installieren](#install) · [Verbinden](#connect) · [Gegenstände kaufen](#use) · [Remote-Agent](#remote-agent) · [Hilfe](#help)

<a id="1-how-it-works"></a>
<a id="2-install-the-extension"></a>
<a id="install"></a>
## Erweiterung installieren

Wähle die Anleitung für deinen Browser. Die Erweiterung liegt POEFixer bei. Sie ist weder im Chrome Web Store noch im Add-on-Store von Firefox. Unterstützt werden Chrome, Edge und Firefox.

<a id="install-by-hand"></a>
### Der Knopf tut nichts: von Hand installieren

**Installationshilfe…** steht unter **Handel → Einstellungen** neben **Handelsdatenquelle**, und nur, solange dort **Browser-Erweiterung** gewählt ist. Der Knopf installiert selbst nichts: Er bereitet die Ordner vor und öffnet diese Anleitung. Die letzten Schritte machst du im Browser. Das dauert einen Moment. Schlägt es fehl, bleibt die Erweiterung, die du schon hast, wie sie war.

Wenn nichts passiert oder ein Fehler gemeldet wird, brauchst du den Knopf nicht:

1. Öffne den POEFixer-Ordner und darin `Resources\extension`.
2. Entpacke `poefixer-extension-chrome.zip` für Chrome oder Edge, `poefixer-extension-firefox.zip` für Firefox. Entpacke in einen Ordner, den du behältst: Der Browser lädt die Erweiterung von dort.
3. Chrome oder Edge: Öffne `chrome://extensions` oder `edge://extensions`, schalte den **Entwicklermodus** (Developer mode) ein, klicke auf **Entpackte Erweiterung laden** (Load unpacked) und wähle den entpackten Ordner mit der Datei `manifest.json`.
4. Firefox: Folge [diesen Schritten](#firefox) ab Schritt 4.

Fehlen die ZIP-Dateien, entpacke den ganzen POEFixer-Download noch einmal in einen normalen Ordner.

<a id="chrome--edge"></a>
<a id="chrome-edge"></a>
### Chrome oder Edge

1. Öffne in POEFixer **Handel → Einstellungen** und wähle unter **Handelsdatenquelle** die **Browser-Erweiterung**.
2. Klicke auf **Installationshilfe…**. Damit werden beide Erweiterungsordner vorbereitet, und diese Anleitung öffnet sich.
3. Klicke in der Erfolgsmeldung unter **Chrome / Edge** neben dem angezeigten Ordnerpfad auf **Kopieren**. Nimm diesen Ordner für Chrome oder Edge.
4. Öffne `chrome://extensions` in Chrome oder `edge://extensions` in Edge.
5. Schalte den **Entwicklermodus** (Developer mode) ein.
6. Klicke auf **Entpackte Erweiterung laden** (Load unpacked). Füge den kopierten Ordnerpfad ein und wähle diesen Ordner.

Für die Installation von Hand entpacke `Resources\extension\poefixer-extension-chrome.zip` aus deinem POEFixer-Ordner. Wähle in Schritt 6 den entpackten Ordner, der `manifest.json` enthält.

Installiere die Erweiterung nach einem Update von POEFixer, das eine neue mitbringt, noch einmal: Klicke auf **Installationshilfe…**, um frische Ordner bereitzustellen, öffne dann die Erweiterungsseite des Browsers und klicke bei Trade Bridge auf **Neu laden** (Reload). Eine ältere Erweiterung lehnt POEFixer ab und sagt es. Hast du aus einer ZIP-Datei installiert, entpacke zuerst die neue Fassung.

<a id="firefox"></a>
### Firefox

Für die Installation von Hand entpacke `Resources\extension\poefixer-extension-firefox.zip` aus deinem POEFixer-Ordner.

1. Öffne in POEFixer **Handel → Einstellungen** und wähle unter **Handelsdatenquelle** die **Browser-Erweiterung**.
2. Klicke auf **Installationshilfe…**. Damit werden beide Erweiterungsordner vorbereitet, und diese Anleitung öffnet sich.
3. Klicke in der Erfolgsmeldung unter **Firefox** neben dem angezeigten Ordnerpfad auf **Kopieren**.
4. Öffne `about:debugging#/runtime/this-firefox` in Firefox.
5. Klicke auf **Temporäres Add-on laden…** (Load Temporary Add-on…) und wähle `manifest.json` im kopierten Firefox-Ordner.
6. Wiederhole das nach jedem Neustart von Firefox; temporäre Add-ons bleiben nicht installiert.

Für eine dauerhafte Installation in Firefox braucht es ein von Mozilla signiertes Add-on. Für die mitgelieferte ZIP-Datei gelten die obigen Schritte zur temporären Installation.

Klicke nach einem Update von POEFixer erneut auf **Installationshilfe…**, kopiere den neuen **Firefox**-Pfad, wähle dessen `manifest.json` aus und klicke dann bei Trade Bridge auf **Neu laden** (Reload). Wiederhole das nach jedem Neustart von Firefox.

<a id="then-connect"></a>
<a id="connect"></a>
## Mit POEFixer verbinden

1. Lass **Handel → Einstellungen → Handelsdatenquelle** auf **Browser-Erweiterung** stehen.
2. Merke dir den **Port**. Voreingestellt ist **47362**. Ist die Brücke gestoppt, klicke auf **Brücke starten**. Um den Port zu ändern, stoppe zuerst die Brücke. Die Zahl muss zwischen 1024 und 65535 liegen.
3. Öffne im Browser das Popup der Erweiterung. Trage denselben **Port** ein und klicke auf **Save**.
4. Prüfe, ob das Popup **Host: connected** anzeigt. Wenn nicht, ist die Brücke gestoppt oder die Ports sind verschieden.
5. Melde dich in diesem Browser auf der offiziellen Handelsseite mit dem Konto an, mit dem du handeln wirst.

Bei **Speicher (User-Mode)** muss das Spiel laufen und du musst in deinem Versteck oder in einer Stadt stehen: In Karten pausieren die Suchen. Für [Packages](wiki_de#packages) meldest du dich über POEFixer an; der Spielclient kann geschlossen bleiben.

<a id="3-use-it"></a>
<a id="use"></a>
## Gegenstände finden und kaufen

1. Erstelle auf der offiziellen Handelsseite eine Suche für das richtige Spiel und die richtige Liga. Setze einen Preis, den du zu zahlen bereit bist, und kopiere die Adresse der Suche.
2. Öffne in POEFixer **Handel → Links** und klicke auf **+** über den Suchen. Füge die Adresse ein, gib einen Namen ein und klicke auf **URL verfolgen**.
3. Prüfe die Währungsfilter des Links und deine [Ausgabelimits](wiki_de#spend-limit).
4. Klicke auf den Play-Knopf des Links, um passende neue Angebote zu kaufen. Ein weiterer Klick stoppt die Suche.

Die Erweiterung öffnet für jede aktive Suche einen angehefteten Tab im Hintergrund. Lass diese Tabs offen und bleib angemeldet. Die Live-Suche musst du im Browser nicht selbst starten. Ob eine Suche bereit ist, siehst du an ihrem Status in POEFixer. Du kannst dich auf einem solchen Tab auch anmelden: Die Erweiterung stört dich dabei nicht.

Zeigt die Handelsseite in einem dieser angehefteten Tabs eine Browserprüfung, setzt POEFixer den Status dieser Suche auf **Cloudflare**, zeigt eine Benachrichtigung, und das Symbol der Erweiterung zeigt **!**. Klicke in der Meldung oder im Popup der Erweiterung auf **Tab anzeigen** (im Popup: **Show tab**), um diesen Tab zu öffnen. Schließe die Prüfung dort ab; danach verbindet sich die Suche von selbst.

Um vorhandene Angebote zu kaufen, stoppe die Live-Suchen und klicke auf den Einkaufswagen des Links. Gib eine Anzahl ein und klicke auf **Bestimmte Menge kaufen**, oder klicke auf **ALLE Gelisteten kaufen**. Manueller Kauf und Live-Suchen können nicht gleichzeitig laufen. Die Ergebnisse siehst du unter **Handelsprotokolle**. Ein manueller Kauf endet, wenn POEFixer sich schließt oder die Verbindung zum Browser verliert: Starte ihn dann neu. Hat er nichts gekauft, steht der Grund im Protokoll der Suche.

Bei **Speicher (User-Mode)** stellt ein manueller Kauf von 10 Gegenständen etwa 12 Anfragen an die Handelsseite. Die Erweiterung bremst sie nicht im Voraus, auch nicht, wenn **Ratenbegrenzung aktivieren** an ist. **ALLE Gelisteten kaufen** oder die Anzahl 0 sucht immer wieder neu, bis du abbrichst. Stößt du oft an die Grenze der Seite, siehe [wie du mit weniger Anfragen auskommst](wiki_de#live-search-and-manual-buy).

<a id="packages-multi-item-seller-batches"></a>

Die Kaufoptionen bleiben unter **Handel → Einstellungen**. Es gelten dieselben [Auto-Stash](wiki_de#auto-stash)-Einstellungen. Im Modus Packages können bei einem Besuch mehrere passende Gegenstände desselben Verkäufers gekauft werden. Prüfe jedes Ergebnis, das als **Unknown** (unbekannt) angezeigt wird, bevor du versuchst, diesen Gegenstand noch einmal zu kaufen.

<a id="remote-agent"></a>
## Optional: Remote-TLS-Agent

Das ist eine eigene Datenquelle für Nutzer mit einem eigenen Linux-Host. Der Agent spricht nur für dich mit der Handelsseite. Er ist nicht das Programm und kauft nicht: POEFixer muss auf deinem PC weiterlaufen. Für den Handel bei ausgeschaltetem PC siehe [TradeNode](TradeNode-DE). Zum Handeln brauchst du keinen Agenten.

1. Wähle unter **Handel → Einstellungen** den **Remote-TLS-Agent**. Folge auf deinem Linux-Host den Installationsanweisungen, die dort angezeigt werden.
2. Trage unter **Remote-TLS-Agenten** den Host in **Agent-Adresse** ein. Verwende `host` oder `host:port`; der Standardport ist **47362**. Dieser Port muss durch die Firewalls des Hosts und des Hostinganbieters erreichbar sein. Eine IPv6-Adresse mit Port schreibst du als `[address]:port`.
3. Klicke auf **Generieren**, kopiere den **Pairing-Code** und füge diesen vollständigen Code bei der Kopplungsabfrage des Installers ein.
4. Trage auf derselben Seite unter **Trade-Cookies** deine **POESESSID** ein. Siehe [Handels-Cookies](Trade-Cookies-DE).
5. Klicke auf **Brücke starten** und warte, bis der Agent in der Liste **Verbunden** zeigt.

<a id="several-agents"></a>
### Mehrere Agenten

POEFixer kann mehrere Agenten verwenden, einen pro Linux-Host. Klicke auf **Agent hinzufügen** und gib dem neuen Agenten wie in Schritt 2 und 3 eine eigene Adresse und einen eigenen Pairing-Code. Jede Suchgruppe wählt ihren Agenten unter **Agent** in ihren **Gruppeneinstellungen**; Suchen ohne Gruppe und Gruppen ohne Auswahl laufen auf dem **Standard-Agent**.

- Eine Suche läuft nur auf einem Agenten. Steht dieselbe Suche in zwei Gruppen mit verschiedenen Agenten, zeigt die zweite Kopie **Doppelte Suche** und läuft nicht.
- Finden mehrere Agenten im selben Moment einen Gegenstand, kauft POEFixer beim ersten; die anderen warten, bis dieser Kauf beendet ist.
- Ist ein Agent offline, zeigen seine Suchen **Agent nicht bereit**. Sie werden nicht auf einen anderen Agenten verschoben.
- **Entfernen** löscht einen Agenten: Klicke zweimal darauf.

Eine geänderte Adresse oder ein geänderter Kopplungsschlüssel wird von selbst übernommen: Nur dieser Agent verbindet sich neu. Einen neuen Kopplungsschlüssel musst du außerdem auf dem Host mit `pfx pair` eingeben. Meldet POEFixer, dass ein Agent veraltet ist, führe auf diesem Host `sudo pfx update` aus. Ein Agent bedient immer nur eine POEFixer-Instanz. Der Remote-TLS-Agent unterstützt den koreanischen Realm nicht.

<a id="5-troubleshooting"></a>
<a id="help"></a>
## Hilfe

| Was du siehst | Was zu tun ist |
|---|---|
| **Host: disconnected** | Lass POEFixer offen, starte die Brücke und stelle im Programm und im Popup denselben Port ein. |
| Erweiterung verbunden, aber Kaufen nicht möglich | Prüfe den Zustand von Konto und Spiel und die Meldung in POEFixer. Bei Packages schließe Anmeldung und Charakterauswahl ab. |
| Eine Suche wird nicht bereit oder bleibt bei **Verbinde...** | Öffne ihren angehefteten Tab und prüfe, ob du auf der Handelsseite angemeldet bist. Schließe eine eventuelle Browserprüfung ab. Hast du gerade POEFixer aktualisiert, aktualisiere auch die Erweiterung. Funktioniert eine Live-Suche auch im Browser nicht, hat die Handelsseite ein Problem: Versuche es später noch einmal. |
| Status **Cloudflare** | Klicke in der Meldung oder im Popup der Erweiterung auf **Tab anzeigen** (im Popup: **Show tab**), oder öffne den angehefteten Tab dieser Suche selbst, und schließe die Prüfung ab. Danach verbindet sich die Suche von selbst. |
| **Trade Bridge-Erweiterung veraltet** | Kaufen ist aus, bis du die Erweiterung aktualisierst. Klicke unter **Handel → Einstellungen** auf **Installationshilfe…**, öffne dann die Erweiterungsseite des Browsers und klicke bei Trade Bridge auf **Neu laden** (Reload) ([Chrome oder Edge](#chrome-edge), [Firefox](#firefox)). Die jetzige Version der Erweiterung ist 1.5.3; der Browser zeigt die Version auf seiner Erweiterungsseite. |
| **Erweiterung neuer als Client — aktualisiere POEFixer** | [Aktualisiere POEFixer](wiki_de#updates). |
| **Browser-Erweiterung ist nicht verbunden** | Starte den Browser und prüfe, ob die Erweiterung dort eingeschaltet ist. War sie nie installiert, klicke auf **Installationshilfe…**. |
| Port wird bereits benutzt | Stoppe die Brücke, wähle in POEFixer und im Popup einen anderen Port und starte die Brücke dann wieder. |
| Agent kann nicht verbinden | Prüfe seine Adresse, den Dienst und beide Firewalls. Wird die Kopplung abgelehnt, gib auf dem Host einen frischen Pairing-Code ein. |
| **Remote-Agent nicht bereit**: Alle Remote-Agenten sind ausgeschaltet | Hake bei einem davon unter **Handel → Einstellungen** **Aktiviert** an. |
| Der Agent zeigt **Übernommen** | Eine andere Kopie von POEFixer verwendet diesen Agenten jetzt. Klicke auf **Neu verbinden**, um ihn zurückzuholen. POEFixer tut das nicht von selbst. |
| Der Agent zeigt **Abgelehnt** | Der Agent auf dem Host hat die falsche Art oder Version. Installiere oder aktualisiere ihn dort und klicke dann auf **Neu verbinden**. |

[Zurück zum Benutzerhandbuch](wiki_de) · [Handels-Cookies](Trade-Cookies-DE) · [Weitere Hilfe](wiki_de#help)
