# TradeNode-Anleitung

[Alle Sprachen](Home) · [Trade Bridge](Trade-Bridge-DE) · [Handels-Cookies](Trade-Cookies-DE)

Diese Seite handelt von **TradeNode**, dem Dienst, der auf unseren Servern für dich handelt und im Web-Panel verwaltet wird. Es geht nicht um das Programm POEFixer auf deinem PC: Dafür gibt es eine eigene [Anleitung](wiki_de).

Das Panel ist auf Englisch, deshalb steht jeder Knopf und jede Meldung hier genau so, wie du sie dort siehst.

<a name="contents"></a>

## Inhalt

| Ich möchte … | Öffne |
|---|---|
| Wissen, was TradeNode ist und tut | [Was TradeNode ist](#tradenode) |
| Alles von null bis zum ersten Kauf einrichten | [Ersteinrichtung](#tradenode-first-setup) |
| Eine Funktion ein- oder ausschalten | [Jede Funktion ein- oder ausschalten](#tradenode-switches) |
| Meine Ergebnisse lesen | [Übersicht und Statistik](#tradenode-overview) |
| Ein Spielkonto hinzufügen, starten, stoppen oder ersetzen | [Spielkonten](#tradenode-accounts) |
| Meine Suchen behalten, wenn ich das Konto wechsle | [Suchen exportieren und importieren](#tradenode-import) |
| Wissen, warum das Konto herausgeflogen ist | [Von selbst wieder anmelden](#tradenode-relogin) |
| Konten sich selbst abwechseln lassen | [Zeitplan](#tradenode-schedule) |
| Suchen, Gruppen, Filter hinzufügen | [Suchen und Gruppen](#tradenode-searches) |
| Angebote erwischen, die die Live-Suche verpasst hat | [Search refresh](#tradenode-search-refresh) |
| Käufe in die Truhe legen, Währung nachfüllen, Gold im Blick behalten | [Auto-Stash und Gold](#tradenode-auto-stash) |
| Käufe in meinem Shop anbieten, in meine Truhe schauen | [Shop-Angebote und Show stash](#tradenode-shop) |
| Aufträge an der Currency Exchange erteilen | [Currency Exchange](#tradenode-exchange) |
| Bei weit entfernten Verkäufern schneller kaufen | [Geschwindigkeit und Helfer](#tradenode-regional) |
| Mehr Suchen gleichzeitig laufen lassen | [Zusätzliche IPs](#tradenode-ips) |
| Wissen, warum ein Kauf gescheitert ist | [Trade Logs](#tradenode-logs) |
| Wissen, warum so viele Käufe scheitern und abends noch mehr | [Warum Käufe scheitern](#tradenode-why-lost) |
| Wissen, warum begehrte Gegenstände verloren gehen | [Begehrte Gegenstände](#tradenode-popular-items) |
| Wissen, warum kein Helfer genutzt wurde | [Ohne Helfer](#tradenode-no-helper) |
| Den Handel wieder in Gang bringen | [Der Handel wurde gestoppt](#tradenode-stopped) |
| Das Konto zum Starten bringen | [Das Konto startet nicht](#tradenode-not-starting) |
| Meldungen in Discord oder Telegram bekommen | [Benachrichtigungen](#tradenode-notifications) |
| Bezahlen, verlängern, einen Voucher einlösen | [Abrechnung](#tradenode-subscriptions) |
| Mein Web-Konto schützen | [Sicherheit des Web-Kontos](#tradenode-security) |
| Den Support erreichen, schnelle Antworten lesen | [Updates, Support und Fragen](#tradenode-help) |

<a name="tradenode"></a>

## Was TradeNode ist

TradeNode hält deinen Spielcharakter auf unseren Servern online und kauft für dich, für Path of Exile 2 und Path of Exile 1. Das Panel nennt sie **POE2** und **POE1**.

- Du musst nichts installieren und keinen Spielclient laufen lassen. Du brauchst einen Webbrowser.
- Sind deine Suchen gestartet, kannst du das Panel schließen und den Computer ausschalten.
- Das Programm POEFixer muss nicht laufen, und du brauchst es nicht, um TradeNode zu nutzen.
- Das Panel findest du unter [poefixer.trade](https://poefixer.trade).

Der Charakter muss auf deinem PC nicht online sein. Er darf es nicht sein: TradeNode meldet das Konto selbst an, und ein Spielkonto kann immer nur eine Sitzung nutzen.

Jedes Spiel hat sein eigenes Abonnement. Ein Abonnement führt ein Spielkonto gleichzeitig aus. Mit je einem Abonnement für beide Spiele laufen ein POE2- und ein POE1-Konto gleichzeitig.

<a name="tradenode-features"></a>

### Was TradeNode tut

All das läuft auf unseren Servern. Dein Computer kann aus und das Spiel geschlossen sein.

- Meldet dein Spielkonto an und hält den Charakter online.
- Überwacht deine Live-Suchen der offiziellen Handelsseite und versucht, jedes neue Angebot zu kaufen: Der Charakter reist zum Verkäufer, kauft den Gegenstand und geht nach Hause.
- Kauft bei weit entfernten Verkäufern über einen [Helfer](#tradenode-regional) in ihrer Nähe, wo einer verfügbar ist.
- Legt Käufe in deine eigene Truhe oder die Gildentruhe, lässt die von dir geschützten Rucksackfelder in Ruhe und füllt Währung darin nach ([Auto-Stash](#tradenode-auto-stash)).
- Stoppt, wenn das Gold unter dein **Minimum gold** fällt.
- Schreibt jeden Versuch in die [Trade Logs](#tradenode-logs), mit Ergebnis und Grund.
- Lässt deine gespeicherten Konten sich nach der Uhr abwechseln ([Zeitplan](#tradenode-schedule)).
- Informiert dich über Käufe und Probleme in Discord, Telegram oder im Panel ([Benachrichtigungen](#tradenode-notifications)).
- Nur POE2: bietet Käufe in deinem Shop an und erteilt Aufträge an der [Currency Exchange](#tradenode-exchange).

![Kaufstatistik von TradeNode mit Summen und Käufen nach Stadt des Verkäufers](https://i.imgur.com/Ur6KgT3.png)

TradeNode kann keinen Kauf versprechen: Ein anderer Käufer kann immer schneller sein. Es gibt keine Ausgabengrenze, lege deine Preisgrenzen also in den Suchen selbst fest.

<a name="tradenode-does-not"></a>

### Was TradeNode nicht tut

- Es handelt nur. Es gibt kein Crafting, kein Radar und kein anderes Overlay, keine Plugins, und es spielt das Spiel nicht für dich. Das sind Funktionen der Programme [POE2Fixer](wiki_de) und [POE1Fixer](POE1Fixer-DE) auf deinem PC.
- Es gibt keinen Manual Buy wie in den Programmen. Es kauft nur, was nach dem Start einer Suche eingestellt wird, nicht was schon zum Verkauf steht.
- Es gibt keine Ausgabengrenze.
- Es gibt keine Proxy-Einstellung, und du kannst nicht wählen, wo sich eine IP-Adresse befindet. Du brauchst keinen Proxy: Das Konto meldet sich von unseren Servern aus an, nicht über deine Verbindung.
- Zwei Konten desselben Spiels können nicht gleichzeitig handeln.

<a name="tradenode-games"></a>

### Wie sich POE2 und POE1 unterscheiden

| Funktion | POE2 | POE1 |
|---|---|---|
| Handelsseite für Suchen und POESESSID | pathofexile2.com | www.pathofexile.com |
| **Game realm** | Jeder Realm, den das Panel auflistet; **Texas (US)** ist mit **Best** markiert | **Texas (US)** |
| Gekaufte Gegenstände in deinem Shop anbieten | Ja | Nein |
| **Show stash** | Ja | Nein |
| Bereich **Currency Exchange** | Ja | Nein |
| **Force Teleport** | Ja | Wenn es im Panel angeboten wird |
| Truhen-Tabs, die Käufe aufnehmen können | Die Tabs, die du nennst | Die Normal-, Premium- und Quad-Tabs, die du nennst |
| Gildentruhe | Ja | Wenn sie im Panel angeboten wird |

Eine für ein Spiel kopierte POESESSID funktioniert nicht für das andere.

<a name="tradenode-switch-game"></a>

### Zwischen POE2 und POE1 wechseln

Das Panel zeigt immer nur ein Spiel. Um es zu wechseln, öffne **Overview** und klicke unter **TradeNode game** auf **POE2** oder **POE1**. Das Kennzeichen neben dem Seitentitel zeigt das gewählte Spiel.

Mit je einem Abonnement für beide Spiele war das alles: Das Konto jedes Spiels läuft für sich.

Ein Abonnement führt immer nur ein Konto aus. Um es auf das andere Spiel zu verlegen:

1. Klicke beim laufenden Konto auf **Stop & release** und warte, bis **Stopped** angezeigt wird.
2. Wähle unter **TradeNode game** das andere Spiel.
3. Öffne **Game accounts** und klicke bei einem Konto dieses Spiels auf **Start**. Das Abonnement wechselt von selbst.

Meldet das Panel, dass das Konto davor noch seine letzte Arbeit beendet, klicke ein paar Sekunden später noch einmal auf **Start**. Bleibt die Meldung, siehe [Ein Konto beendet noch seine letzte Arbeit](#tradenode-last-work).

[Zurück zum Inhalt](#contents)

<a name="tradenode-first-setup"></a>

## Ersteinrichtung

Du brauchst: ein Web-Konto, ein TradeNode-Abonnement, ein Spielkonto mit einem Charakter, die **POESESSID** dieses Kontos sowie Währung und Gold im Spiel.

<a name="tradenode-register"></a>

### Registrieren und anmelden

1. Öffne [poefixer.trade/account/register](https://poefixer.trade/account/register).
2. Gib deine E-Mail-Adresse und ein Passwort mit mindestens 10 Zeichen ein, oder klicke auf **Continue with Google**.
3. Öffne den Link in der Bestätigungs-E-Mail. Er gilt 24 Stunden.

Solange die Adresse nicht bestätigt ist, kannst du nicht kaufen, kein Spielkonto hinzufügen und keines starten. Kam die E-Mail nicht an, sieh im Spam-Ordner nach und klicke dann im Panel auf **Send the link again**.

Anmeldung klappt nicht: Klicke auf der Anmeldeseite auf **Forgot your password?**. Ist die Zwei-Faktor-Authentifizierung an, brauchst du auch den Code aus deiner Authenticator-App oder einen Wiederherstellungscode.

Die E-Mail bringt einen Link, der eine Stunde gilt. Wählst du darüber ein neues Passwort, ist damit auch deine E-Mail-Adresse bestätigt, falls sie es noch nicht war. Die ältere Bestätigungs-E-Mail brauchst du dann nicht mehr: Ihr Link meldet "This link is no longer valid", und das kannst du ignorieren.

<a name="tradenode-prepare"></a>

### Das Spielkonto vorbereiten

Erledige das einmal im normalen Spielclient und verlasse dann das Spiel.

1. POE2: Kaufe selbst einen Gegenstand bei Ange. Solange dieser erste Kauf nicht von Hand gemacht ist, endet jeder Kauf des Dienstes als **Buy failed**.
2. Nimm Questgegenstände aus dem Rucksack.
3. Lege die Währung, mit der deine Suchen bezahlen, in den Rucksack oder in einen Truhen-Tab, aus dem TradeNode nachfüllen kann.
4. Habe genug Gold. Jeder Kauf kostet Gold.
5. Lass den Charakter in seinem eigenen Versteck.
6. Verlasse das Spiel. Das Konto kann immer nur eine Sitzung nutzen.

Dieselbe Checkliste zeigt für POE2 auch die **Overview** des Panels. Für schnelle Käufe befolge auch [diese Einstellungen](#tradenode-fast-setup).

<a name="tradenode-add-account"></a>

### Das Konto hinzufügen und starten

1. Öffne **Billing**. Klicke unter **Subscription** auf **Buy 30 days for POE2** oder **Buy 30 days for POE1**, oder [löse einen Voucher ein](#tradenode-vouchers).
2. Wähle auf der **Overview** unter **TradeNode game** das Spiel.
3. Öffne **Game accounts**. Fülle unter **Add a game account** die Felder **Name** (nur für dich), **Game account email** und **Game account password** aus. Eine Anmeldung über Steam ist nicht möglich: Das Spielkonto braucht eine eigene E-Mail-Adresse und ein eigenes Passwort.
4. Wähle den **Game realm**. Behalte für POE2 **Texas (US)**, mit **Best** markiert. Ein Realm außerhalb der USA macht Käufe viel langsamer, und das Panel bittet dich, das zu bestätigen.
5. Lass **Save this password so the account can sign itself back in** angehakt. Ohne das musst du das Passwort bei jedem Start und nach jeder verlorenen Sitzung eintippen.
6. Klicke auf **Add account**, dann auf **Start**.
7. Zeigt die Karte **Code needed**, tippe den Code, den das Spiel per E-Mail geschickt hat, in **Sign-in code** ein und klicke auf **Send the code**.
8. Zeigt sie **Character needed**, klicke auf den Charakter, der spielen soll.
9. Warte auf **Online**.

<a name="tradenode-first-search"></a>

### Die erste Suche hinzufügen

1. Kopiere die **POESESSID** desselben Spielkontos. Siehe [wie man sie kopiert](Trade-Cookies-DE#copy). Für POE2 kopiere sie von pathofexile2.com, für POE1 von www.pathofexile.com. Bleib dort angemeldet: Eine Abmeldung macht die POESESSID unbrauchbar.
2. Öffne **Trade**, öffne das Konto und füge den Wert in seiner Kopfzeile bei **POESESSID** ein. Klicke außerhalb des Feldes, um zu speichern.
3. Erstelle auf der Handelsseite eine eng gefasste Suche mit einer Preisgrenze und kopiere ihre Adresse.
4. Klicke in **Trade** auf **Add a search** (die Lupe mit Plus), füge die Adresse in **Live search address** ein und klicke auf **Save and close**.
5. Prüfe [Auto-Stash](#tradenode-auto-stash) und **Minimum gold**. Bei einem neuen Konto ist Auto-stash an und darf jeden Truhen-Tab benutzen, und **Minimum gold** ist 50.000. Mit weniger Gold wird das Konto gestoppt.
6. Klicke auf **Start this search**. Sie funktioniert, wenn **Monitoring** angezeigt wird.
7. Klicke nach dem ersten Versuch auf **Trade log of this account** und lies das Ergebnis.

Beginne mit einer Suche. Füge weitere hinzu, wenn Käufe durchgehen.

[Zurück zum Inhalt](#contents)

<a name="tradenode-switches"></a>

## Jede Funktion ein- oder ausschalten

Einstellungen speichern sich von selbst, sofern die Tabelle nichts anderes sagt.

| Funktion | Einschalten | Ausschalten |
|---|---|---|
| Ein Spielkonto | **Game accounts** → **Start** | **Stop & release** |
| Eine Suche | **Trade** → **Start this search** in ihrer Zeile | **Stop this search** |
| Alle Suchen eines Kontos oder einer Gruppe | **Start every search of this account**, **Start every search in this group** | Derselbe Knopf, solange eine davon läuft |
| Von selbst wieder anmelden | **Save this password so the account can sign itself back in** anhaken; **Attempts after a session drop** über 0 setzen | **Attempts after a session drop** auf 0 setzen |
| Zeitplan | **Game accounts** → **Schedule** → **Manual** oder **Auto**, **Save schedule** | **Off**, **Save schedule** |
| Währungsfilter | **Edit this search** → **Enable currency filter** | Haken entfernen |
| Search refresh einer Suche | **Edit this search** → **Also refresh this search** | Haken entfernen |
| Eigene POESESSID einer Gruppe | **Group settings** → **POESESSID for this group** | **Remove this group’s POESESSID** |
| Eigene IP einer Gruppe | **Group settings** → **Group IP** → **Auto** oder eine IP | **Common IP** |
| **Force Teleport** | In den Handelseinstellungen des Kontos anhaken | Haken entfernen |
| Auto-Stash | **Deposit the backpack into the stash after buying** | Haken entfernen |
| Ein geschütztes Feld | Das Feld unter **Protected inventory slots** anklicken | Ein früheres Feld anklicken, oder **Clear all** |
| Währung in einem geschützten Feld | Rechtsklick auf das Feld (auf dem Handy gedrückt halten) → Währung wählen → **Apply** | Rechtsklick → **Clear** |
| Bei wenig Gold stoppen | **Minimum gold** über 0 | 0 |
| Shop-Angebot einer Suche (POE2) | **Edit this search** → **List the bought item in my shop** | Haken entfernen |
| Shop-Angebot einer Gruppe (POE2) | **Group settings** → **Shop listing for this group** | Haken entfernen |
| Truhenfenster (POE2) | **Show stash** in der Kopfzeile des Kontos | Haken entfernen |
| Currency Exchange (POE2) | **Currency Exchange** → **Options** → **The rules run on this account**, und mindestens eine Regel an. Das Kästchen ist anfangs angehakt | Haken entfernen |
| Exchange ohne Handel (POE2) | **Start exchange only** | **Turn trading back on** |
| Ein Helfer, den du gekauft hast | **Helpers** → **Use this helper for my purchases** | Haken entfernen |
| Ein Super-Helper-Platz | **Helpers** → **Use this slot for my purchases** | Haken entfernen |
| Automatische Verlängerung eines Abonnements | **Billing** → **Renew POE2 automatically from my balance**, ebenso für POE1 | Haken entfernen |
| Automatische Verlängerung einer zusätzlichen IP | **Auto-renew** bei der IP | Haken entfernen |
| Meldungen zu einem Ereignis | **Notifications** → das Ereignis in der Spalte Discord, Telegram oder Pop-up anhaken | Haken entfernen |
| Pop-ups im Panel | **Show pop-ups on this panel** | Haken entfernen |
| Zwei-Faktor-Anmeldung | **Settings** → **Set up authenticator** | **Turn off two-factor** |

Die in deinem Abonnement enthaltenen Helfer haben keinen Schalter: Sie werden von selbst genutzt.

[Zurück zum Inhalt](#contents)

<a name="tradenode-easy"></a>
<a name="tradenode-overview"></a>

## Übersicht und Statistik

**Overview** ist die erste Seite des Panels. Sie enthält die Wahl **TradeNode game**, den Stand deines Abonnements, die Einrichtungs-Checkliste (POE2) und **Purchase statistics**.

**Purchase statistics** deckt die letzten 15 Tage des gewählten Spiels ab: Versuche, Käufe, Fehlschläge, Erfolgsquote, durchschnittliche Zeit, wo du kaufst, worüber die Käufe liefen, was du ausgegeben hast und die Aktivität nach Tagen.

So wird gezählt:

- Übersprungene Angebote sind keine Versuche.
- Ein Kauf, den ein anderer TradeNode-Kunde zuerst gemacht hat, zählt nicht als dein Fehlschlag.
- Gelöschte Konten sind noch enthalten.
- Verlauf, den du mit **Clear Trade Logs** gelöscht hast, wird nicht gezählt.

Das Panel aktualisiert sich von selbst. Du musst es nicht neu laden.

Das Menü: **Overview**, **Game accounts**, **Trade**, **Currency Exchange** (POE2), **Notifications**, **Billing**, **Helpers**, **Settings**, **Changelog**.

[Zurück zum Inhalt](#contents)

<a name="tradenode-accounts"></a>

## Spielkonten

Du kannst bis zu 10 Spielkonten pro Spiel speichern. Ein Konto eines Spiels läuft gleichzeitig, mit einem seiner Charaktere. Bei zwei oder mehr zeigt das Panel Kacheln; **Runs now** markiert das laufende.

Zwei Konten desselben Spiels laufen nie zusammen, auch nicht mit zwei Abonnements. Ein zweites Abonnement ist für das andere Spiel: Dann laufen ein POE2- und ein POE1-Konto gleichzeitig.

- Ein weiteres hinzufügen: Fülle **Add a game account** noch einmal aus.
- Ein anderes laufen lassen: Klicke beim laufenden auf **Stop & release**, warte auf **Stopped**, klicke beim anderen auf **Start**. Oder nutze den [Zeitplan](#tradenode-schedule).
- Das andere wird abgelehnt, weil das Konto davor noch seine letzte Arbeit beendet ("is finishing its last work"): Klicke nach 10 Sekunden noch einmal auf **Start**. Wird es nach zwei Minuten immer noch abgelehnt: Starte das Konto, das zuletzt lief, noch einmal mit ausgeschalteten Suchen, stoppe es, sobald es **Online** ist, und starte dann das gewünschte. [Schritt für Schritt](#tradenode-last-work).
- Eines ersetzen: Klicke auf **Stop & release**, dann auf **Delete**. Seine gespeicherten Anmeldedaten werden mit ihm entfernt. Das nächste Konto, das du für dieses Spiel hinzufügst, beginnt mit einer Kopie seiner Einstellungen, Gruppen und Suchen, ausgeschaltet. Die POESESSID wird nicht kopiert: Füge die des neuen Kontos ein. Prüfe die Liga der Suchen, bevor du sie startest.
- Beide Konten behalten und die Suchen mitnehmen: [Exportiere und importiere sie](#tradenode-import) in das andere Konto.
- Einen anderen Charakter spielen: Klicke beim laufenden Konto auf **Choose a different character next time**, dann auf **Stop & release** und **Start**. Das Panel fragt, welchen Charakter es nehmen soll. Bei einem gestoppten Konto leere stattdessen das Feld **Character** unter **Account & session**.
- Name, Realm, E-Mail oder Passwort ändern: Stoppe das Konto und öffne **Account & session**. Änderungen speichern sich von selbst. Bei einem gespeicherten Konto musst du dort nichts ausfüllen: **New game account email** und **New password** werden immer leer angezeigt. Bleiben sie leer, gelten die gespeicherten Daten weiter. Nur **Name** darf nicht leer sein. Meldet das Panel "Enter a name of 1–64 characters", lade die Seite neu, dann ist der gespeicherte Name wieder da; bis dahin wird **Start** abgelehnt.
- Das gespeicherte Passwort entfernen: Stoppe das Konto und klicke auf **Forget the saved password**. Danach kann sich das Konto nicht mehr von selbst wieder anmelden.

Tut **Stop & release** nichts oder springt der Knopf zurück, lade die Seite neu und klicke noch einmal.

<a name="tradenode-last-work"></a>

### Ein Konto beendet noch seine letzte Arbeit

Ein Abonnement führt immer nur ein Konto aus und wandert deshalb von Konto zu Konto: zwischen deinen Konten eines Spiels, und zwischen POE2 und POE1, wenn ein Abonnement für beide Spiele gilt. Direkt nach **Stop & release** kann das Panel **Start** beim nächsten Konto ablehnen: "The account that used your subscription before is finishing its last work." (Das Konto, das dein Abonnement vorher genutzt hat, beendet noch seine letzte Arbeit.) Gemeint ist das Konto, das zuletzt lief, egal für welches Spiel.

Für ein paar Sekunden ist das normal: Klicke nach 10 Sekunden noch einmal auf **Start**. Lief gerade ein Kauf, als du auf **Stop & release** geklickt hast, führt das Konto ihn erst zu Ende, und es dauert etwas länger.

Wird es nach zwei Minuten immer noch abgelehnt:

1. Klicke in **Trade** bei dem Konto, das zuletzt lief, auf **Stop every search of this account**. Sonst kaufen seine Suchen wieder, sobald es **Online** ist. 10 Minuten nach dem Stopp sind sie von selbst aus: Lass sie dann aus. Gehört das Konto zum anderen Spiel, wähle zuerst dieses Spiel: **Overview** → **TradeNode game**.
2. Klicke in **Game accounts** bei diesem Konto auf **Start** und warte, bis **Online** angezeigt wird.
3. Klicke auf **Stop & release** und warte, bis **Stopped** angezeigt wird.
4. Klicke bei dem Konto, das du willst, auf **Start**. Kommt die Meldung noch einmal, klicke nach 10 Sekunden erneut auf **Start**.

Hilft das nicht, schreibe dem Support und nenne beide Konten.

<a name="tradenode-account-states"></a>

### Zustände eines Kontos

| Zustand | Was er bedeutet | Was zu tun ist |
|---|---|---|
| **Stopped** | Das Konto läuft nicht. | Klicke auf **Start**. |
| **Starting** | Es meldet sich an. Meist unter einer Minute. | Warte. |
| **Code needed** | Das Spiel hat einen Code per E-Mail geschickt. | Gib ihn in **Sign-in code** ein, klicke auf **Send the code**. |
| **Character needed** | Das Spiel fragt, welcher Charakter spielen soll. | Klicke auf den Charakter. Die Liste braucht manchmal ein paar Sekunden. |
| **Password needed** | Das Passwort wird wieder gebraucht und ist nicht gespeichert. | Gib es ein und klicke auf **Sign in**. |
| **Online** | Der Charakter ist im Spiel. | Nichts. Suchen können laufen. |
| **Failed** | Die Anmeldung oder die Sitzung ist gescheitert. Die Karte zeigt den Grund. | Lies den Grund, prüfe E-Mail, Passwort und Realm, klicke auf **Stop & release**, dann auf **Start**. |
| **Blocked** | Es versucht es nicht von selbst erneut. Die Karte zeigt den Grund. | Behebe den Grund, klicke auf **Stop & release**, dann auf **Start**. |
| **Out of touch** | Das Panel hat den Kontakt zum Server verloren, der das Konto führt. Du siehst den letzten bekannten Zustand. | Warte: Es kommt von selbst zurück. Dauert es an, schreibe dem Support. |

**Recent activity** auf der Karte listet auf, was passiert ist. Der Tab **Session** zeigt Anmeldungen und Trennungen, **Trade** zeigt Käufe und Stopps. Notizen über Handel, Starts und Stopps bleiben 7 Tage, andere 24 Stunden. **Clear** leert nur den Tab, auf dem du bist.

<a name="tradenode-relogin"></a>

### Von selbst wieder anmelden

Bricht die Spielsitzung ab, meldet sich das Konto von selbst wieder an. Du musst nicht jedes Mal auf **Start** klicken. Ein Abbruch hin und wieder ist normal: Die Spielserver beenden Sitzungen, und nach einer beim Verkäufer gescheiterten Reise muss sich das Konto manchmal ebenfalls neu anmelden.

Zwei Einstellungen auf der Karte des Kontos unter **Game accounts**, bei **Automatic re-sign-in**:

- **Attempts after a session drop**: 0 bis 20, anfangs 3. 0 schaltet es aus. Bleibt das Konto oft offline, erhöhe den Wert.
- **Wait between attempts**: 3 bis 120 Sekunden, anfangs 10.

Voll funktioniert es nur mit gespeichertem Passwort. Ein Code oder eine Charakterwahl, die das Spiel verlangt, braucht weiterhin dich: Die Karte zeigt es, und eine Meldung **Waiting for you** wird geschickt.

Laufende Suchen warten solange als **Paused**. Ist der Charakter nicht innerhalb von 10 Minuten wieder im Spiel, werden die Suchen ausgeschaltet, und du bekommst eine Meldung **Searches stopped**. Starte sie selbst neu. Bei POE1 zählt die Zeit, in der sich das Konto wieder anmeldet, nicht mit.

Es ist nicht von selbst zurückgekommen? Öffne auf der Karte **Recent activity** → **Session** und suche den Grund:

| Grund | Was zu tun ist |
|---|---|
| Alle Versuche waren aufgebraucht. Die Zählung beginnt erst wieder, wenn das Konto eine Minute im Spiel war. | Klicke auf **Start**. Erhöhe **Attempts after a session drop**. |
| **Attempts after a session drop** ist 0 | Setze es über 0, klicke auf **Start**. |
| Das Passwort ist nicht gespeichert, oder ein Code oder ein Charakter wird gebraucht | Antworte auf der Karte. Speichere das Passwort. |
| Jemand hat sich in das Konto eingeloggt | Verlasse dort das Spiel, klicke auf **Start**. |
| Das Spiel begrenzt Anmeldungen | Warte ein paar Minuten, dann klicke einmal auf **Start**. |
| Der Text sagt, dass das Gelände des Gebiets nie gelernt wurde | Der Charakter steht an einem Ort, den der Dienst nicht betreten kann. Bringe ihn im Spielclient in sein eigenes Versteck, verlasse das Spiel, klicke auf **Start**. |

Bricht es immer wieder ohne erkennbaren Grund ab, schreibe dem Support mit dem Text und der Uhrzeit.

<a name="tradenode-play-yourself"></a>

### Das Konto selbst spielen

1. Klicke auf **Stop & release** und warte auf **Stopped**.
2. Spiele. Deine Suchen warten als **Paused**.
3. Verlasse das Spiel und klicke auf **Start**.

Ist das Konto innerhalb von 10 Minuten wieder im Spiel, laufen die Suchen weiter. Sonst werden sie ausgeschaltet, und du startest sie neu.

Meldest du dich im Spiel an, ohne das Konto vorher zu stoppen, beendet das Spiel die TradeNode-Sitzung, und ein laufender Kauf kann verloren gehen. Mit eingeschaltetem Zeitplan gilt **Stop & release** nur bis zum Beginn des nächsten Zeitfensters.

[Zurück zum Inhalt](#contents)

<a name="tradenode-schedule"></a>

## Zeitplan

Die Karte **Schedule** unter **Game accounts** startet und stoppt deine Konten des gewählten Spiels jeden Tag zu festen Zeiten. Die Zeiten sind in der Zeitzone deines Browsers.

1. Wähle den Modus: **Off**, **Manual** oder **Auto**.
2. **Manual**: Klicke bei einem Konto auf **Add a window** und wähle **From** und **To**. Ein Zeitfenster dauert mindestens 30 Minuten, darf über Mitternacht gehen, und ein Konto kann bis zu 6 haben.
3. **Auto**: Der Tag wird gleichmäßig auf die Konten verteilt, ab 00:00. Ändere die Reihenfolge mit den Pfeilen. Nimm den Haken bei **Takes part** weg, um ein Konto auszulassen.
4. Klicke auf **Save schedule**. Er wirkt innerhalb einer Minute. **Undo changes** verwirft, was du nicht gespeichert hast.

Ein Konto muss als **Ready** markiert sein. Zeigt es **Sign in once first**: Speichere sein Passwort, klicke von Hand auf **Start**, gib den Code ein, wähle den Charakter, warte auf **Online** und stoppe es dann.

Gut zu wissen:

- **Stop & release** gilt bis zum Beginn des nächsten Zeitfensters.
- Während eines Zeitfensters kannst du kein anderes Konto desselben Spiels von Hand starten.
- Ein in freier Zeit von Hand gestartetes Konto läuft bis zum nächsten Zeitfenster.
- Mit einem Abonnement dürfen sich POE1- und POE2-Zeitfenster nicht überschneiden, und **Auto** belegt den ganzen Tag.

<a name="tradenode-schedule-failed"></a>

### Eine geplante Anmeldung ist gescheitert

Du bekommst die Meldung **Scheduled sign-in failed**. In diesem Zeitfenster startet nichts anderes. Das nächste Konto startet zu seiner eigenen Zeit.

| Grund | Was zu tun ist |
|---|---|
| Kein gespeichertes Passwort | Speichere das Passwort auf der Karte des Kontos. |
| Nicht innerhalb von 10 Minuten online | Öffne die Karte: Vielleicht werden ein Code, ein Charakter oder ein Passwort gebraucht. Das Konto wartet bis zum Ende des Zeitfensters auf deine Antwort. |
| Die Anmeldung ist beendet worden | Lies den Grund auf der Karte, behebe ihn und klicke einmal von Hand auf **Start**. |
| Das Abonnement ist nicht aktiv oder eingefroren | Siehe [Abrechnung](#tradenode-subscriptions). Aus diesem Grund wird keine Meldung geschickt: Die Karte **Schedule** zeigt es. |
| Das Abonnement wird vom anderen Spiel benutzt | Stoppe das Konto des anderen Spiels, schiebe die Zeitfenster auseinander oder kaufe ein Abonnement für dieses Spiel dazu. |
| Das vorherige Konto wurde noch gestoppt, oder der Server konnte es nicht annehmen | Der Zeitplan versucht es weiter, solange das Zeitfenster läuft. Kommt das Konto immer noch nicht online, klicke von Hand auf **Start**. Wiederholt es sich, schreibe dem Support. |

[Zurück zum Inhalt](#contents)

<a name="tradenode-searches"></a>

## Suchen und Gruppen

Hier findet alles in **Trade** statt, im Bereich des Spielkontos. Die Knöpfe sind Symbole: Halte den Mauszeiger über eines, um seinen Namen zu sehen. Einstellungen speichern sich von selbst.

<a name="tradenode-add-search"></a>

### Eine Suche hinzufügen und starten

1. Klicke auf **Add a search** und füge die Adresse in **Live search address** ein.
2. Freiwillig: **Description** (nur du siehst sie) und **Group**.
3. Klicke auf **Save and close**, dann auf **Start this search**.

Akzeptierte Adressen:

| Spiel | Adresse |
|---|---|
| POE2 | `https://pathofexile2.com/trade/search/poe2/<league>/<search>` |
| POE1 | `https://www.pathofexile.com/trade/search/<league>/<search>` |

- Die Handelsseite von Path of Exile 2 ist nach pathofexile2.com umgezogen. Eine von der alten Seite (www.pathofexile.com/trade2) kopierte Adresse wird noch akzeptiert, eine POESESSID von dort aber nicht: siehe [POESESSID](#tradenode-poesessid).
- Die Liga in der Adresse muss die Liga deines Charakters sein.
- Eine Suche eines Spiels kann nicht zu einem Konto des anderen hinzugefügt werden.
- Meldet das Panel, die Adresse sei zu lang, entferne auf der Handelsseite einige Filter und kopiere die neue Adresse.
- Eine Suche startet nur, während der Charakter **Online** ist.
- **Edit this search** ändert sie, **Log for this search** zeigt ihre Versuche, **Remove this search** löscht sie.

Halte jede Suche eng und setze die Preisgrenze auf der Handelsseite. Es gibt keine Ausgabengrenze.

<a name="tradenode-same-item"></a>

### Zwei Suchen finden denselben Gegenstand

Sie stören sich nicht, und nichts wird zweimal gekauft. Ein Konto geht immer nur einem Gegenstand nach. Die Suche, die den Gegenstand zuerst meldet, startet die Reise, und derselbe Gegenstand aus einer anderen Suche wird ignoriert. Du musst keine der beiden löschen.

Ein Gegenstand, der erscheint, während das Konto mit einem anderen Kauf beschäftigt ist:

- POE2: Der neueste wird vorgemerkt und versucht, sobald das Konto wieder bereit ist, wenn erst ein paar Sekunden vergangen sind. Die anderen werden übersprungen.
- POE1: Er wird übersprungen.

Weniger und enger gefasste Suchen lassen das Konto also für die Gegenstände frei, die du am meisten willst.

<a name="tradenode-limits"></a>

### Wie viele Suchen

- 20 Suchen laufen gleichzeitig auf jeder IP-Adresse und 20 mit jeder POESESSID. Dein Abonnement bringt eine IP-Adresse mit.
- Um mehr laufen zu lassen, braucht eine Gruppe sowohl eine [zusätzliche IP](#tradenode-ips) als auch eine eigene POESESSID. Eines ohne das andere hilft nicht.
- Ein Konto behält bis zu 100 Gruppen. Bis zu 10 davon können eine eigene POESESSID haben.
- Das Panel zeigt unter der Liste als "… of … searches", wie viele Suchen das Konto behalten kann. Gestoppte Suchen zählen mit. Es ist die Zahl, die du behalten kannst, nicht die Zahl, die gleichzeitig läuft. Du musst sie nicht ausschöpfen: Ein paar gute Suchen reichen. Ein Konto kann bis zu 180 Suchen behalten. Hat es schon mehr, bleiben alle erhalten, aber eine neue kannst du erst hinzufügen, wenn weniger als 180 übrig sind.
- Ein Kunde kann bis zu 8 zusätzliche IPs haben.

Die Handelsseite selbst erlaubt etwa 20 Live-Suchen pro POESESSID. Eine in deinem Browser mit derselben POESESSID geöffnete Live-Suche belegt einen dieser Plätze: Schließe sie.

<a name="tradenode-poesessid"></a>

### POESESSID

Die POESESSID in der Kopfzeile des Kontos muss zu demselben Spielkonto gehören, das TradeNode anmeldet. Kopiere nur den Wert: siehe [wie man sie kopiert](Trade-Cookies-DE#copy).

- Für POE2 kopiere sie von pathofexile2.com, für POE1 von www.pathofexile.com.
- Der Handel von Path of Exile 2 ist von www.pathofexile.com nach pathofexile2.com umgezogen. Eine POESESSID der alten Seite funktioniert für POE2 nicht mehr: Suchen oder Reisen enden als **POESESSID refused**. Melde dich auf pathofexile2.com an, kopiere eine neue und füge sie in die Kopfzeile des Kontos und in jede Gruppe ein, die eine eigene hat.
- Klicke außerhalb des Feldes, um zu speichern. Der Augen-Knopf zeigt den gespeicherten Wert. Leeren des Feldes entfernt ihn.
- Bleib in dem Browser, aus dem du sie kopiert hast, auf der Handelsseite angemeldet. Eine Abmeldung dort beendet die POESESSID.
- Lehnt die Handelsseite sie später ab, zum Beispiel nach einem Spielupdate, melde dich dort noch einmal an und kopiere eine neue.

Eine Gruppe kann eine eigene POESESSID von einem anderen Handelskonto haben: Öffne **Group settings** und füge sie bei **POESESSID for this group** ein. Die Live-Suchen der Gruppe benutzen sie. Käufe macht immer das angemeldete Spielkonto. **Remove this group’s POESESSID** löscht sie; das Panel warnt vorher, wenn dadurch Suchen stoppen würden.

Ein grauer Schlüssel in der Kopfzeile der Gruppe bedeutet, dass sie eine eigene POESESSID hat. Ein roter Schlüssel bedeutet, dass die Handelsseite sie abgelehnt hat: Füge eine frische ein und starte die Gruppe erneut. Siehe auch [Gruppen-POESESSID](Trade-Cookies-DE#group-poesessid).

<a name="tradenode-groups"></a>

### Gruppen

- **Add a group** erstellt eine. Die Namen müssen verschieden sein.
- **Start every search in this group** startet alle ihre Suchen. Solange eine läuft, stoppt derselbe Knopf sie.
- Ziehe eine Suche auf die Kopfzeile einer Gruppe, um sie zu verschieben, oder auf **Ungrouped**, um sie herauszunehmen. Ziehe eine Gruppe an ihrem Griff, um die Reihenfolge zu ändern.
- **Group settings** (das Zahnrad) enthält **Name**, **POESESSID for this group**, **Group IP**, wenn du eine zusätzliche IP hast, **Shop listing for this group** (POE2), **Export group** und **Delete group and its searches**.
- Beim Löschen wird noch einmal gefragt: **Delete group** löscht die Gruppe mit ihren Suchen, **Keep it** bricht ab.

<a name="tradenode-currency-filter"></a>

### Währungsfilter

1. Öffne **Edit this search** und hake **Enable currency filter** an. Lies beim ersten Mal die Warnung und klicke auf **I understand**.
2. Klicke für jede Währung, mit der du bezahlst, auf **+ Add currency**, bis zu 8.
3. Setze **Min** und **Max**. 0 heißt keine Grenze. Beide Enden gehören dazu.
4. Hake **Apply** in jeder Zeile an, die du benutzen willst.

Ein Gegenstand, dessen Preis in einer Währung ohne angehakte Zeile steht, wird nicht gekauft. Die Suche bekommt diese Angebote trotzdem, der Filter ersetzt also nicht die Filter der Handelsseite: Eine zu weit gefasste Suche kann trotzdem **Rate limited** werden.

Die Reise zum Verkäufer verlangsamt der Filter nicht: Der Preis kommt mit dem Angebot, und das liest TradeNode in jedem Fall. Aber auch ein Angebot, das der Filter ablehnt, muss erst gelesen werden, und das nächste Angebot desselben Accounts wartet so lange. Setz deine Preisgrenze deshalb auch in der Suche auf der Handelsseite und behalte diesen Filter als Absicherung.

Zum Ausschalten nimm den Haken bei **Enable currency filter** weg.

<a name="tradenode-force-teleport"></a>

### Force Teleport

**Force Teleport** ist ein Kästchen in den Handelseinstellungen des Kontos. Bei einem neuen Konto ist es angehakt. Bei POE1 erscheint es nur, wenn es angeboten wird. TradeNode hat diese Funktion weiterhin.

- **Aus**: Der Charakter bittet um eine gewöhnliche Reise. Antwortet das Spiel, dass ein anderer Käufer den Gegenstand gerade kauft, fragt er noch einmal und geht trotzdem. Das Protokoll zeigt dann **Travel requests: 2**.
- **An**: Er bittet sofort darum, trotzdem zu gehen, ohne die gewöhnliche Anfrage.

Solche Gegenstände werden also in beiden Fällen versucht. Der Gegenstand gehört dir damit nicht: Meist bekommt ihn der erste Käufer. Die Funktion auszuschalten bringt dir auch nicht mehr Gegenstände: In unseren Daten haben wir keinen Unterschied gesehen.

Das Risiko liegt bei dir. Das Programm POEFixer warnt vor derselben Funktion: Sie kann zu einem dauerhaften Bann des Spielkontos führen.

<a name="tradenode-search-refresh"></a>

### Search refresh

Eine Live-Suche erfährt von einem Angebot nur in dem Moment, in dem die Handelsseite es meldet. Mit Search refresh wiederholt TradeNode die Suche außerdem von selbst, als würdest du auf der Handelsseite auf Search klicken, alle paar Sekunden bis einmal pro Minute, und kauft die Angebote, die gerade erst erschienen sind.

- Es ist ein zweiter Blick, kein schnellerer. Die Live-Suche bleibt an und erfährt von den meisten Angeboten weiterhin zuerst. Search refresh erwischt die, die sie verpasst hat.
- Gekauft werden nur neue Angebote: solche, die in den letzten Minuten eingestellt wurden. Was beim Beginn des Auffrischens schon eingestellt war, wird übersprungen.
- Nach einer Unterbrechung von mehr als 10 Minuten (eine Wartezeit, oder das Konto war nicht im Spiel) beginnt es von vorn. Was während der Unterbrechung eingestellt wurde, wird ebenfalls übersprungen.
- Die Suche behält ihren Platz unter den 20 laufenden Suchen. Search refresh belegt keinen zusätzlichen Platz.
- Der [Währungsfilter](#tradenode-currency-filter) der Suche gilt auch für diese Angebote.

So schaltest du es ein:

1. Öffne **Edit this search**.
2. Hake **Also refresh this search** an. Das speichert sich von selbst.
3. Starte die Suche und das Konto, falls sie gestoppt sind. Search refresh läuft, während der Charakter im Spiel ist.

Auf jeder IP-Adresse kann eine Suche aufgefrischt werden, weil die Handelsseite begrenzt, wie oft eine Suche wiederholt werden darf:

- Suchen ohne Gruppe und Gruppen ohne eigene IP nutzen die IP deines Abonnements, sie haben also zusammen eine aufgefrischte Suche.
- Jede Gruppe mit einer eigenen [zusätzlichen IP](#tradenode-ips) kann eine weitere haben.
- Hakst du den Schalter bei einer anderen Suche derselben IP an, wandert Search refresh zu ihr. Die Zeile unter dem Schalter nennt die Suche, die es gerade hat.
- Wie oft geprüft wird, wählt TradeNode nach den Grenzen, die die Handelsseite angibt, und wird von selbst langsamer. Einstellen kannst du das nicht.
- Suchst du in deinem Browser mit demselben Konto auf der Handelsseite, zählt das auf dasselbe Kontingent. Die Prüfungen werden währenddessen langsamer.
- Eine enge Suche funktioniert am besten: Jede Prüfung sieht nur die 100 neuesten Angebote der Suche.

Eine aufgefrischte Suche hat unter ihrem Zustand eine Markierung. Halte den Mauszeiger über die Markierung, um mehr zu lesen. Wenn Search refresh wartet oder nicht funktioniert, nennt auch die Zeile unter **Also refresh this search** den Grund.

| Markierung | Was sie bedeutet | Was zu tun ist |
|---|---|---|
| "every 12 s", grün | Search refresh prüft, ungefähr so oft. Die Markierung zeigt auch die letzte Prüfung, wie viele neue Angebote gefunden und wie viele gekauft wurden. | Nichts. |
| Dieselbe, gelb | Etwas anderes verbraucht die Suchen dieser IP oder POESESSID auf der Handelsseite, zum Beispiel ein Browser-Tab. Die Prüfungen sind langsamer. | Schließe Tabs der Handelsseite, die dieses Konto benutzen. |
| **Refresh** | Es startet gerade, die Suche ist gestoppt, oder das Konto ist nicht im Spiel. | Starte die Suche und das Konto. |
| **Refresh paused** | Das Konto kann gerade nicht kaufen. Oder die Handelsseite begrenzt, wie viele Angebote geöffnet werden können, und die Live-Suche geht vor. | Nichts. Es läuft von selbst weiter. |
| **Refresh waits** | Die Handelsseite hat gebeten, langsamer zu machen. Die Markierung sagt, wann die Prüfungen weitergehen. | Warte. Stoppen und Starten verkürzt es nicht. |
| **Refresh failed** | Search refresh funktioniert nicht. Die Markierung sagt, warum. | Siehe unten. |

**Refresh failed**, je nachdem, was die Markierung sagt:

- Die Handelsseite hat diese Suche nicht angenommen, oder der Link hat ein altes Format: Öffne den Link auf der Handelsseite, klicke dort auf Search und füge die neue Adresse in **Live search address** ein.
- Die Handelsseite hat die Suchanfrage abgelehnt: Es versucht es von selbst erneut. Dauert es an, füge eine frische [POESESSID](#tradenode-poesessid) ein.
- Die Handelsseite antwortet nicht auf Suchanfragen: Es versucht es von selbst erneut.
- Die Suche ist nicht verbunden: Sieh dir den Zustand der Suche unter [Zustände einer Suche](#tradenode-search-states) an.

Dieselben Probleme stehen in **Recent activity** → **Trade** auf der Karte des Kontos, ebenso jedes neue Angebot, das Search refresh zu kaufen versucht.

Der Schalter ist grau, wenn er sich nicht einschalten lässt. Die Zeile darunter sagt, warum:

- "Your trade node needs an update for search refresh": Der Server deines Kontos wird gerade aktualisiert. Versuche es später erneut.
- "Search refresh is switched off for now": Wir haben es für eine Weile für alle ausgeschaltet. Deine Auswahl bleibt erhalten und wirkt danach wieder.
- "Search refresh is not available for Path of Exile 1 yet": Es funktioniert vorerst nur für POE2.

<a name="tradenode-import"></a>

### Suchen exportieren und importieren

Suchen gehören zu einem Spielkonto. Um sie zu einem anderen mitzunehmen, exportiere sie dort und importiere sie hier. Du musst sie nicht von Hand hinzufügen.

1. Klicke in **Trade** beim alten Konto auf **Export all groups and searches**. Eine Datei wird gespeichert. Tu das, bevor du ein Konto löschst.
2. Klicke beim neuen Konto auf **Import searches**, wähle die Datei und klicke auf **Import**.
3. Füge die POESESSID des neuen Kontos in seine Kopfzeile ein und noch einmal in jede Gruppe, die eine eigene hatte.
4. Prüfe die Ligen und starte dann die Suchen.

Die Datei enthält die Gruppen, die Adressen der Suchen, ihre Beschreibungen und ihre Währungsfilter. Sie enthält keine POESESSID, keine Shop-Angebote, keine IP einer Gruppe, keine Auto-Stash-Einstellungen und keine Zähler.

- **Export group** speichert nur eine Gruppe.
- **Import searches** nimmt auch eingefügten Text an, einschließlich des Textes, den der Export von POEFixer selbst kopiert.
- Suchen, die das Konto schon hat, und Suchen des anderen Spiels werden übersprungen.
- Importierte Suchen sind gestoppt. Starte sie selbst.
- Ein Import, der über die Grenzen des Kontos ginge, wird abgelehnt. Importiere weniger.

<a name="tradenode-counters"></a>

### Zähler

Jede Suche, Gruppe und jedes Konto zählt Reisen, Käufe und Fehlschläge. Die Erfolgsquote ist Käufe geteilt durch Reisen. **Clear this search’s counters** und **Clear these totals** setzen sie zurück: zweimal klicken. Die Trade Logs werden davon nicht berührt.

<a name="tradenode-search-states"></a>

### Zustände einer Suche

| Zustand | Was er bedeutet | Was zu tun ist |
|---|---|---|
| **Monitoring** | Die Suche ist live und wartet auf Angebote. | Nichts. |
| **Buying** | Ein Kauf läuft. | Nichts. |
| **Connecting** | Sie verbindet sich. Mehrere Suchen verbinden sich nacheinander, im Abstand von ein paar Sekunden. | Warte. |
| **Reconnecting** | Die Handelsseite hat die Verbindung getrennt. | Warte, sie verbindet sich von selbst neu. |
| **Paused** | Der Charakter ist nicht im Spiel oder kehrt gerade zurück. | Starte das Konto, falls du es gestoppt hast. Nach 10 Minuten wird die Suche ausgeschaltet. |
| **Idle** | Die Suche ist an, aber der Handel ist angehalten oder der Charakter ist nicht im Spiel. | Lies das Banner über den Suchen: [Der Handel wurde gestoppt](#tradenode-stopped). |
| **Waiting for a free slot** | Die Handelsseite hat eine weitere Live-Suche mit dieser POESESSID abgelehnt. | Schließe Live-Suchen mit ihr in Browser-Tabs und anderen Programmen. Die Suche startet von selbst. |
| **Rate limited** | Die Handelsseite hat gebeten, langsamer zu machen. Die Wartezeit kann bis zu etwa einer Stunde dauern. | Warte. Die Suchen neu zu starten, verkürzt sie nicht. Nutze weniger und enger gefasste Suchen. |
| **POESESSID refused** | Die Handelsseite hat die POESESSID nicht angenommen. | Kopiere eine frische, füge sie in die Kopfzeile oder in die Gruppe ein und starte die Suche erneut. |
| **No POESESSID** | Weder das Konto noch die Gruppe hat eine. | Füge sie ein. |
| **Search not found** | Die Handelsseite kennt diese Suche nicht, oft nach dem Ende einer Liga. | Öffne die Adresse in deinem Browser. Erstelle die Suche neu und füge die neue Adresse ein. |
| **Address unavailable** | Die IP-Adresse der Gruppe kann gerade nicht benutzt werden. | Setze in **Group settings** die **Group IP** auf **Auto** oder eine andere IP. Wiederholt es sich, schreibe dem Support. |
| **Connection error** | Die Verbindung ist fehlgeschlagen. | Warte, sie versucht es erneut. Dauert es an, schreibe dem Support. |
| **Stopped** | Die Suche ist aus. | Klicke auf **Start this search**. |

Das Wort oben am Konto fasst es zusammen: **Buying** heißt, dass der Handel an ist, nicht dass gerade ein Kauf läuft. **Held** und ein rotes **Stopped** haben ein Banner, das sagt, warum.

Die Suchen zeigen **Monitoring**, aber es kommen wenige Gegenstände: Öffne eine davon auf der Handelsseite als gewöhnliche Suche. Erscheinen dort ständig neue Gegenstände, gibt die Handelsseite nur einen Teil davon an Live-Suchen weiter. Das passiert zeitweise, bei allen. Lass die Suchen laufen, es hört von selbst auf. [Search refresh](#tradenode-search-refresh) gibt in solchen Zeiten einer Suche je IP einen zweiten Blick.

Die Handelsseite startet ihre Live-Suchen von Zeit zu Zeit neu, oft einmal am Tag gegen 03:00 UTC. Dann verlieren alle Suchen gemeinsam die Verbindung, und viele zeigen etwa eine Stunde lang **Rate limited**. Sie kommen von selbst zurück. Eine neue POESESSID oder Stoppen und Starten verkürzt das nicht.

[Zurück zum Inhalt](#contents)

<a name="tradenode-auto-stash"></a>

## Auto-Stash und Gold

Diese Einstellungen stehen im Block **Auto-stash** des Kontos in **Trade**. Eine Änderung gilt, ohne das Konto zu stoppen.

Ein neues Konto beginnt mit eingeschaltetem Auto-stash: Er lagert ein, wenn der Rucksack über 10 % voll ist, kein Tab ist genannt, und **Use any tab with room** ist gewählt. Käufe können also in jedem deiner Tabs landen, bis du deine nennst. Hast du schon einmal ein Konto dieses Spiels gelöscht, hat das neue stattdessen die Einstellungen jenes Kontos.

<a name="tradenode-stash-setup"></a>

### Auto-Stash einschalten

1. Hake **Deposit the backpack into the stash after buying** an.
2. Setze **Deposit when the backpack is over**, von 10 bis 80 %.
3. Wähle unter **Deposit into** **Your own stash** oder **The guild stash**.
4. Trage die Tab-Namen in **Deposit into these stash tabs** ein, in der Reihenfolge ihrer Verwendung. Bis zu 20 Namen in jeder Liste. Tippe sie wie im Spiel.
5. Wähle unter **When the target tabs are full** **Stop and tell me** oder **Use any tab with room**.

Der Charakter geht nach jedem Kauf nach Hause. Dort findet das Einlagern statt.

Zum Ausschalten nimm den Haken beim ersten Kästchen weg. Gekaufte Gegenstände bleiben dann im Rucksack, und der Handel stoppt, wenn er keinen Platz für den nächsten Gegenstand hat.

Zwei weitere Einstellungen:

- **Wait between items**: 30 bis 1000 ms zwischen zwei Bewegungen in der Truhe, anfangs 100. Lass es bei 100. Den Kauf selbst verlangsamt es nicht, aber solange das Konto Gegenstände einlagert, wird nichts gekauft. Ein höherer Wert kostet also Zeit. Ein niedrigerer spart sehr wenig.
- **Give a purchase this long to confirm**: 1 bis 60 Sekunden, anfangs 10. Er begrenzt auch die Wartezeit darauf, dass sich der Laden des Verkäufers öffnet, die nie kürzer als 3 Sekunden ist. Er gilt auch bei ausgeschaltetem Auto-stash. Enden Käufe als `purchase_timeout` und zeigt die geöffnete Zeile **Buy attempts** 1 oder mehr, erhöhe ihn. Erschien kein Laden, hilft eine längere Zeit nicht.

<a name="tradenode-protected-cells"></a>

### Währung im Rucksack behalten und nachfüllen

Geschützte Felder werden nie eingelagert. Nutze sie für die Währung, mit der deine Suchen bezahlen.

1. Klicke unter **Protected inventory slots** auf ein Feld. Dieses und alle Felder davor sind geschützt, Spalte für Spalte. Bis zu 48 Felder; zwölf Felder unten rechts bleiben immer für Käufe frei.
2. Bei POE1 nenne zuerst die Nachfüll-Tabs (Schritt 4).
3. Klicke mit rechts auf ein geschütztes Feld (auf dem Handy gedrückt halten), wähle die Währung aus der Liste, gib die Menge ein und klicke auf **Apply**. Das Feld wird nachgefüllt, wenn es weniger als diese Menge enthält. 0 heißt: nur wenn es leer ist.
4. Wähle unter **Refill protected cells from** die Truhe und nenne die Tabs in **Refill currency from these tabs**.

- Gelb: Das Feld wartet auf seine Währung. Grün: Die Währung ist da.
- Andere Stapel derselben Währung im Rucksack gehen zurück in den Nachfüll-Tab.
- Die geschützten Felder davor, die noch keine Währung haben, bekommen dieselbe Währung und Menge. Soll eines davon ohne Währung bleiben, klicke mit rechts darauf und dann auf **Clear**.
- Ein geschütztes Feld ohne Währung wird in Ruhe gelassen. Nutze das für einen Questgegenstand, der bleiben muss. Alles andere, was dort landet, bleibt ebenfalls, auch ein Gegenstand, der nur ein solches Feld überdeckt. Das ist der übliche Grund, warum ein gekaufter Gegenstand nicht weggeräumt wird. Gib also allen anderen geschützten Feldern eine Währung.
- Ein Feld, das noch etwas Währung enthält, stoppt nie den Handel, auch wenn es unter deiner Menge liegt und die Nachfüll-Tabs nichts mehr haben. Der Handel stoppt nur, wenn ein Feld leer ist und kein Nachfüll-Tab seine Währung enthält.
- **Clear** im selben Fenster entfernt die Währung vom Feld. **Clear all** hebt den Schutz aller Felder auf.

<a name="tradenode-guild"></a>

### Gildentruhe

- Die Tab-Namen müssen genau übereinstimmen.
- Dein Gildenrang muss das Hinzufügen von Gegenständen in den Tab erlauben und zum Nachfüllen auch das Entnehmen.
- Tabs, die nur eine Art von Gegenstand aufnehmen, etwa Währungs- oder Essenz-Tabs, werden nicht zum Einlagern benutzt.
- Mit **Use any tab with room** gehen Gegenstände nie in einen Gilden-Tab, den du nicht genannt hast. Sind die genannten Tabs voll, gehen sie in deine eigene Truhe.
- Ein Einlagern in die Gildentruhe kann der Dienst nicht rückgängig machen. Andere in der Gilde können die Gegenstände nehmen.
- POE1: Währung wird nur aus einem Währungs-Tab der Gilde nachgefüllt. Kann die Gildentruhe nicht benutzt werden, stoppt der Handel; nichts geht stattdessen in deine eigene Truhe. Die Gilden-Auswahl erscheint nur, wenn sie angeboten wird.

<a name="tradenode-poe1-tabs"></a>

### Truhen-Tabs bei POE1

- Käufe gehen nur in Normal-, Premium- und Quad-Tabs. Andere Arten werden nie benutzt.
- Mit **Use any tab with room** werden zuerst deine anderen Normal-Tabs benutzt, dann Quad-Tabs. Ein Premium-Tab wird nur benutzt, wenn du ihn nennst.
- Warnung: Ein öffentlicher Tab stellt, was darin landet, zum Preis dieses Tabs zum Verkauf. Mach solche Tabs privat oder wähle **Stop and tell me**.

Bei POE2 kann **Use any tab with room** einen Gegenstand in einen Tab für eine Art von Gegenständen legen. Willst du das nicht, wähle **Stop and tell me**.

<a name="tradenode-gold"></a>

### Mindestgold

**Minimum gold** im selben Block schützt dein letztes Gold. Anfangs ist es 50.000. Fällt der Stand darunter, wird das Konto gestoppt, und du bekommst eine Meldung.

Zum Weitermachen: Besorge dem Charakter im Spiel Gold und klicke auf **Start**, oder senke **Minimum gold** und klicke auf **Start**. 0 schaltet es aus.

Wird der Stand als unbekannt angezeigt, wartet der Dienst noch darauf. Das heißt nicht, dass das Gold null ist.

[Zurück zum Inhalt](#contents)

<a name="tradenode-shop"></a>

## Shop-Angebote und Show stash

Beides funktioniert nur bei POE2.

<a name="tradenode-shop-listing"></a>

### Das Gekaufte in meinem Shop anbieten

Ange muss in deinem Versteck sein.

Für eine Suche: Öffne **Edit this search**, hake **List the bought item in my shop** an, setze den Preis und seine Währung, füge bei Wunsch Namen von Shop-Tabs hinzu und klicke auf **Save and close**.

Für eine Gruppe: Öffne **Group settings** und nutze **Shop listing for this group**. Nimm unter **Apply to these searches** den Haken bei den Suchen weg, die ausgelassen werden sollen. Eine Suche mit eigener Regel benutzt ihre eigene.

- Der Preis ist eine ganze Zahl von 1 bis 99.999.999.
- Du kannst bis zu 10 Shop-Tabs nennen. Sie werden der Reihe nach versucht, dann jeder andere Shop-Tab mit Platz.
- Sind alle Shop-Tabs voll oder scheitert das Einstellen, geht der Gegenstand in deine Truhe.
- Das Spiel sperrt einen eingestellten Gegenstand für ein paar Minuten.

Um das Anbieten zu beenden, nimm den Haken beim selben Kästchen weg. Schon eingestellte Gegenstände bleiben im Shop.

Werden Gegenstände nicht eingestellt: Prüfe, ob Ange im Versteck ist, ein Shop-Tab Platz hat und die Tab-Namen stimmen. **Notifications** hat die Ereignisse **Item listed in your shop** und **Shop listing problems**.

<a name="tradenode-show-stash"></a>

### Show stash

Hake **Show stash** in der Kopfzeile des Kontos an. Es öffnet sich ein Fenster mit **Stash**, **Guild** und **Sale**. Wähle einen Tab, um zu sehen, was darin ist.

Ein Tab lädt nur, während der Charakter in seinem Versteck ist und nichts anderes zu tun hat. Ein Kauf hat Vorrang, es kann also eine Weile dauern. Du kannst nur schauen: Aus dem Panel heraus lässt sich nichts verschieben. Nimm den Haken bei **Show stash** weg, um das Fenster zu schließen.

[Zurück zum Inhalt](#contents)

<a name="tradenode-exchange"></a>

## Currency Exchange

Der Bereich **Currency Exchange** (nur POE2) erteilt nach deinen Regeln Aufträge an der Currency Exchange im Spiel, holt ab, was ausgeführt wurde, und legt es in die Truhe. Änderungen speichern sich von selbst. Das Programm POEFixer hat eine ähnliche eigene Seite, beschrieben [in seiner Anleitung](wiki_de#currency-exchange); die beiden teilen keine Einstellungen.

Der Charakter muss in einem Versteck stehen, das einen NPC mit der Currency Exchange hat.

<a name="tradenode-exchange-rules"></a>

### Eine Regel erstellen und starten

1. Öffne das Konto in **Currency Exchange** und klicke auf **Add rule**.
2. Wähle die Art: **Sell**, **Buy** oder **Flip** (kaufen, dann das Angekommene zu einem höheren Preis verkaufen).
3. Wähle den Gegenstand und womit er bezahlt wird (**Paid in**).
4. Setze **Amount per order** und, wenn du willst, **Limit per day**. 0 ist keine Grenze. Das Limit zählt, was gehandelt wurde, und der letzte Auftrag des Tages ist nur so groß wie der Rest.
5. Setze den Preis: **Market percent** oder **Exact price**. Bei einem Prozentwert kannst du auch **Lowest price** und **Highest price** setzen.
6. Bei einem Flip setze **Spread, %**. Er muss über 0 liegen. Das ist das Mindeste, was der Verkauf aufschlägt: Ist der Markt gestiegen, verlangt er mehr.
7. Freiwillig: **Add a time window**, um die Regel nur zu bestimmten Stunden laufen zu lassen, bis zu 4 Zeitfenster. Eine Regel, die ihren Auftrag am Ende eines Fensters schließt, platziert in dessen letzten 15 Minuten (bei Fenstern unter einer Stunde weniger) nichts mehr.
8. Lies den Satz unter dem Formular: Er sagt, was aufgegeben wird. Klicke auf **Done**.
9. Prüfe in **Options**, ob **The rules run on this account** angehakt ist. Anfangs ist es das.

Ein Konto kann bis zu 30 Regeln haben. **Edit** ändert eine Regel, **Remove** und dann **Remove rule** löscht sie. Von ihr erteilte Aufträge bleiben aufgelistet.

Um die Exchange laufen zu lassen, ohne Gegenstände zu kaufen, klicke auf **Start exchange only**. Das schaltet die Regeln ein, stoppt das Kaufen aus Suchen und startet das Konto. **Turn trading back on** bringt das Kaufen zurück. Jede Änderung an deinen Suchen tut das ebenfalls.

<a name="tradenode-exchange-options"></a>

### Optionen

| Option | Was sie tut |
|---|---|
| **The rules run on this account** | Der Hauptschalter. |
| **Run together with trade** | An: Aufträge werden in den Lücken zwischen Käufen erteilt, und ein Kauf hat Vorrang. Aus: Die Regeln laufen nur, während das Kaufen aus ist. |
| **Check the market on a schedule** | Liest die Marktpreise alle 1 Minute bis 24 Stunden, anfangs alle 5 Minuten. |
| **Gold reserve** | Kein Auftrag bringt dein Gold darunter oder unter **Minimum gold** plus 50.000. Anfangs ist es 100.000. |
| **Daily gold limit** | Das meiste Gold, das an einem Tag für Gebühren ausgegeben wird. 0 ist keine Grenze. |
| **Slots to keep free** | Auftragsplätze, die für dich frei bleiben. |
| **Price guard, %** | Ein Auftrag, der um so viel schlechter als der Markt ist, wird nicht erteilt. Anfangs 10. |
| **Relist an order when the market moves** | Anfangs aus. Schließt und erteilt einen Auftrag neu. Beim Schließen eines Auftrags geht seine Goldgebühr verloren. |
| **Also sell currency kept in protected cells** | Erlaubt, die Währung zu verkaufen, die du für Käufe aufbewahrst. |
| **Collect filled orders by itself** | Anfangs an. Aus: Klicke selbst auf **Collect**. Ein Flip verkauft nur, was abgeholt wurde. |
| **Also collect orders placed by hand** | Anfangs an. Schließt die Aufträge ein, die du im Spiel erteilt hast. |
| **Deposit right after collecting** | Anfangs aus: Die Gegenstände warten auf den nächsten Besuch der Truhe. |
| **Stash tabs, one per line, in order** | Wohin die Ergebnisse gehen. Danach die Tabs von Auto-stash, dann irgendein Tab. |

Unter **Orders** holt **Collect** ab, was ausgeführt ist, und **Close** beendet einen Auftrag. Die Goldgebühr eines geschlossenen Auftrags wird nicht zurückerstattet. Schließt du einen Auftrag hier oder im Spiel, wartet seine Regel, bis du sie bearbeitest oder aus- und wieder einschaltest, damit die Goldgebühr nicht zweimal anfällt.

<a name="tradenode-exchange-waiting"></a>

### Die Exchange erteilt keine Aufträge

Die Zeile auf der Karte und das Wort an jeder Regel sagen, warum.

| Das Panel sagt | Was zu tun ist |
|---|---|
| The rules are switched off | Hake **The rules run on this account** an. |
| No rule is on | Schalte eine Regel ein oder füge eine hinzu. |
| Run together with trade is off | Hake **Run together with trade** an oder klicke auf **Start exchange only**. |
| Waiting for the session | Starte das Konto und warte auf **Online**. |
| Waiting: not in a hideout | Der Charakter muss in einem Versteck sein. Starte ihn von dort. |
| No exchange NPC in the hideout | Stelle den NPC im Spiel in deinem Versteck auf. Der Währungsmarkt läuft weiter, sobald dort einer steht. |
| No free order slot | Hole einen Auftrag ab oder schließe ihn, oder senke **Slots to keep free**. |
| Gold at the reserve | Besorge mehr Gold oder senke **Gold reserve** oder **Minimum gold**. |
| Daily gold limit reached, Daily limit reached | Warte auf den nächsten Tag oder erhöhe die Grenze. |
| Price too far from the market | Ändere den Preis oder **Price guard, %**. |
| This price cannot be listed | Ändere Preis oder Menge ein wenig. |
| No market price yet | Warte auf die nächste Prüfung oder nutze **Exact price**. |
| Kept for purchases | Die Währung liegt in geschützten Feldern. Erlaube es mit **Also sell currency kept in protected cells**. |
| No room in the backpack, No stash tab has room | Schaffe Platz im Rucksack oder in den Truhen-Tabs. |
| Paused for a while | Warte, es geht von selbst weiter. |
| You closed its order | Bearbeite die Regel oder schalte sie aus und wieder ein, damit sie wieder platziert. |
| Its order ended outside the exchange | Verkaufe selbst, was er gekauft hat, und schalte die Regel dann aus und wieder ein: Sie beginnt neu mit einem Kauf. |
| Waits for your open order on this pair | Schließe diesen Auftrag oder hole ihn ab, dann geht die Regel weiter. |
| At this amount the sale would ask far more than the spread | Kaufe mehr pro Auftrag. |
| Waiting for its items to be collected | Klicke unter **Orders** auf **Collect** oder hake **Collect filled orders by itself** an. |
| Its time window is about to end | Nichts: Die Regel macht in ihrem nächsten Fenster weiter. |
| Paused by the service | Die Exchange ist im Moment für alle aus. Warte: Deine Regeln bleiben erhalten. |

Hast du die Regeln in zwei Browserfenstern geändert, fragt das Panel, welche es behalten soll: **Keep mine** oder **Use the saved rules**.

[Zurück zum Inhalt](#contents)

<a name="tradenode-regional"></a>

## Geschwindigkeit und Helfer

Ein Kauf ist ein kurzes Gespräch mit dem Spielserver, auf dem das Versteck des Verkäufers liegt. Steht dieser Server auf einem anderen Kontinent, dauert jeder Schritt länger.

Ein **Helfer** ist einer unserer Server, der nahe den Spielservern einer Region steht. Ist der Verkäufer weit weg, macht der dem Verkäufer nächstgelegene Helfer den Kauf. Du musst nichts anklicken.

- In deinem Abonnement enthaltene Helfer werden von selbst genutzt, bei beiden Spielen.
- Sind in dem Moment alle Plätze des enthaltenen Helfers belegt oder ist keiner beim Verkäufer, wird der Kauf vom Hauptserver gemacht. Niemand hat Vorrang: Wer zuerst kommt, bekommt den Platz.
- Mit einem Personal helper hast du deinen eigenen Platz in der gewählten Stadt und wartest nicht auf einen freien.
- Bei einem Verkäufer nahe am Hauptserver wird direkt gekauft. Das ist normal und nicht langsamer.
- Ein Helfer macht einen Kauf schneller. Garantieren kann er ihn nicht: Ein anderer Käufer kann trotzdem schneller sein.

Was du für die Geschwindigkeit tun kannst:

- Lass den **Game realm** auf **Texas (US)**.
- Halte die Suchen eng, damit das Konto nicht mit Gegenständen beschäftigt ist, die du nicht brauchst.
- Befolge die [Checkliste für die schnellsten Käufe](#tradenode-fast-setup), vor allem geschützte Felder mit Währung und keine Gilde.
- Sieh in die **Trade Logs**: Öffne eine Zeile, um die Zeit jedes Schritts zu sehen.

<a name="tradenode-fast-setup"></a>

### Einstellungen für die schnellsten Käufe

Jeder Kauf ist eine Reise zum Verkäufer und zurück nach Hause. Je weniger das Spiel unterwegs laden muss, desto schneller ist der Kauf. Diese Einstellungen sind für schnelle Käufe Pflicht, die wichtigsten zuerst. Punkt 1 und 2 zählen am meisten.

1. **Protected inventory slots** mit Währung. Schütze Felder und lege die Währung fest, mit der deine Suchen bezahlen: [so geht es](#tradenode-protected-cells). Dann liegt die Währung schon im Rucksack, wenn ein Gegenstand erscheint. Gib als Menge einen vollen Stapel an, nicht nur einen Teil.
2. Keine Gilde. Der Charakter darf in keiner Gilde sein, sonst lädt das Spiel bei jeder Reise die Gildentruhe. Lagere in deiner eigenen Truhe ein und fülle von dort nach.
3. So wenige Truhenfächer wie möglich. Ein Quad-Fach für die Gegenstände und ein Währungsfach reichen.
4. So wenige NPCs im Versteck wie möglich. Auch Ange muss nicht dort sein: Ein Versteck ohne sie ist ebenso gut. Sie ist auch der NPC mit der Currency Exchange, du brauchst sie also nur für das [Anbieten im Laden](#tradenode-shop-listing) oder [die Börse](#tradenode-exchange). Die Truhe muss bleiben.
5. Eine leere Freundesliste oder so wenige Freunde wie möglich.
6. Keine Ausrüstung am Charakter. Lass sie auch nicht im Rucksack: Die Käufe brauchen den Platz.
7. Ein Charakter mit niedriger Stufe. Je niedriger, desto besser. Am besten ist ein eigener Charakter nur für TradeNode.

<a name="tradenode-helpers"></a>

### Helfer, die du kaufen kannst

Sie stehen in **Billing** unter **Optional services**, wenn sie angeboten werden. Das Panel zeigt die Städte und den Preis. Sie dienen deinen POE2- und POE1-Konten gleichermaßen. Füge ein Spielkonto hinzu, bevor du einen kaufst. Ein Super-Helper-Platz braucht außerdem ein aktives Abonnement.

- **Personal helper** (Tabs **Service 1** und **Service 2**): dient dir in der gewählten Stadt, von einer IP-Adresse aus, die nur deine Spielkonten benutzen. Einer pro Stadt. Seine 30 Tage beginnen, wenn er **Ready** zeigt. Die Einrichtung kann eine halbe Stunde dauern: Das ist normal, warte einfach. Lässt er sich nicht einrichten, geht der Preis auf dein Guthaben zurück, und du kannst es eine Stunde später erneut versuchen, oder die Karte bittet dich, dem Support zu schreiben.
- **Super Helpers** (**Best speed**): ein Platz auf einem schnellen Helfer in einer Stadt. Er beginnt, wenn er bezahlt ist, und läuft 30 Tage. Ist er beschäftigt, läuft der Kauf auf dem üblichen Weg.

In dieser Stadt gehen deine Käufe statt über den enthaltenen Helfer über das, was du gekauft hast.

**Helpers** im Menü listet auf, was du hast:

- **Use this helper for my purchases** / **Use this slot for my purchases**: Haken weg, um ihn nicht mehr zu nutzen, Haken setzen, um ihn wieder zu nutzen. Es dauert etwa eine Minute. Die bezahlte Zeit läuft weiter.
- Hast du in einer Stadt einen Personal helper und einen Super-Helper-Platz, wähle dort, welcher der beiden benutzt wird.
- **Add renewal to basket**: verlängert um 30 Tage, die zur Restzeit hinzukommen. Schließe die Zahlung in **Billing** ab.
- **Cancel service**, bei einem Platz **Cancel**: beendet ihn. Nichts wird erstattet.
- **Renew automatically from my balance**: verlängert 24 Stunden vor Ablauf, wenn das Guthaben reicht.

Um einen Personal helper zu ersetzen, öffne **Billing** → **Optional services** und klicke in derselben Stadt auf **Replace my helper**. Der neue kostet den vollen Preis. Der alte arbeitet, bis der neue bereit ist. Für den alten wird nichts erstattet.

| Status | Was zu tun ist |
|---|---|
| **Awaiting payment** | Schließe die Zahlung in **Billing** ab. |
| **Queued**, **Setting up** | Warte. Die bezahlten Tage haben noch nicht begonnen. |
| **Ready**, **Active** | Er arbeitet. |
| **Grace** | Die bezahlte Zeit eines Platzes ist vorbei. Er arbeitet noch 24 Stunden. Verlängere ihn. |
| **Expired** | Er arbeitet nicht mehr. Ein Personal helper kann noch kurze Zeit verlängert werden: Die Karte zeigt, bis wann. Ein Platz muss neu gekauft werden. |
| **Needs attention** | Schreibe dem Support. |
| **Ended**, **Cancelled**, **Deleted** | Er ist weg. Kaufe einen neuen, wenn du ihn brauchst. |

Lässt sich ein Dienst nicht kaufen, sagt das Panel, warum: Der Verkauf ist pausiert, alles ist verkauft, du brauchst ein aktives Abonnement, oder die Stadt öffnet bald wieder. Steht nichts dort, frage den Support.

<a name="tradenode-no-helper"></a>

### Ein Kauf hat keinen Helfer genutzt

Das ist oft normal und heißt nicht, dass Helfer kaputt sind. Gründe:

- Der Kauf endete, bevor der Charakter im Versteck des Verkäufers war: Der Gegenstand war schon verkauft, oder das Versteck hat den Charakter nicht hineingelassen. Eine solche Zeile zeigt einen Strich, oder **Node** bei einer gescheiterten Reise. Das passiert am häufigsten bei Gegenständen, die viele Käufer wollen. Ein Helfer ändert daran nichts.
- Die Reise scheiterte an der Tür des Verkäufers: **Hideout loading** in der geöffneten Zeile sagt `timeout` oder `failed`. Die Zeile zeigt dann **Node**, auch wenn ein Helfer die Reise übernommen hatte.
- Der Verkäufer ist nahe am Hauptserver, oder kein Helfer ist beim Verkäufer. Ein gekaufter Helfer gilt für seine eigene Stadt, nicht für jede Stadt jenes Landes.
- In dem Moment waren alle Plätze des enthaltenen Helfers belegt.
- Dein eigener Helfer ist ausgeschaltet, wird noch eingerichtet oder ist für ein paar Minuten in Wartung. Sieh unter **Helpers** nach.
- Der Verkäufer ist auf einem neuen Spielserver, den der Dienst noch nicht kennt.

Den Schalter für "nach jedem Kauf nach Hause gehen" gibt es nicht mehr. Jedes Konto tut das, und Helfer brauchen sonst nichts von dir.

Zeigen Käufe in der Stadt eines gekauften Helfers weiter **Node**, obwohl der Helfer **Ready** ist und benutzt wird, schreibe dem Support mit zwei oder drei **Case**-Nummern.

[Zurück zum Inhalt](#contents)

<a name="tradenode-ips"></a>

## Zusätzliche IPs

Mit einer zusätzlichen IP laufen 20 weitere Suchen einer Gruppe gleichzeitig. Die Gruppe braucht außerdem eine eigene POESESSID; ohne sie bringt die IP nichts. Käufe macht sie nicht schneller.

Eine POE2-Suche je IP kann außerdem [Search refresh](#tradenode-search-refresh) nutzen, eine Gruppe mit eigener IP kann also eine eigene aufgefrischte Suche haben.

Du kaufst sie unter **Game accounts** bei **Additional IPs**. Sagt das Panel "The IP address limit has been reached", sind alle verkauft, und jetzt kann keine gekauft werden. Niemand kann sagen, wann wieder eine frei wird: Sieh später nach. Ein Kunde kann höchstens 8 zusätzliche IPs haben; die IP, die zum Abonnement gehört, zählt nicht mit.

1. Klicke unter **Game accounts** bei **Additional IPs** auf **Buy an IP**. Sie wird von deinem [Guthaben](#tradenode-balance) bezahlt. **Billing** → **Optional services** → **Main Node** verkauft dasselbe.
2. Warte, bis sie bereit ist, meist ein paar Minuten. Dann beginnt ihre bezahlte Zeit. Lässt sie sich nicht einrichten, geht der Preis auf dein Guthaben zurück.
3. Öffne in **Trade** die **Group settings** einer Gruppe. Setze **Group IP** auf **Auto** oder auf diese IP.
4. Füge die eigene POESESSID der Gruppe bei **POESESSID for this group** ein.
5. Starte die Gruppe.

Die IPs gehören zu deinem Web-Konto, nicht zu einem Spielkonto. Wechselst du zu einem anderen Spielkonto desselben Spiels, starte zuerst dieses Konto und wähle dann die IP in seinen Gruppen.

<a name="tradenode-ip-blocks"></a>

### IP-Blöcke

Eine IP aus einem Block funktioniert genau wie eine einzelne. Nur die Zahlung ist anders. Mehrere IPs können zusammen als ein Block verkauft werden, wenn das angeboten wird. Das Panel zeigt die Größen und den Preis. Ein Block wird als Ganzes verlängert und gekündigt. Seine IPs werden mit zwei Nummern angezeigt, zum Beispiel IP 3.1 und IP 3.2. Jede kann zu einer anderen Gruppe gehen.

<a name="tradenode-ip-manage"></a>

### Spiel, Verlängerung und Kündigung

- **Game**: **POE2**, **POE1** oder **Split**. Gib bei **Split** ein, wie viele der 20 Suchen jedes Spiel bekommt, und klicke auf **Save**. Das Panel sagt, welche Suchen die Änderung stoppt.
- Mit einem Abonnement dient die IP dem Spiel, für das dein Abonnement benutzt wird.
- **Auto-renew** bezahlt 24 Stunden vor Ablauf aus dem Guthaben. Es wird pro Laufzeit einmal versucht: Reicht das Guthaben nicht, wird die IP nicht verlängert, und du bekommst eine Nachricht. Lade das Guthaben auf und klicke selbst auf **Renew**. Der Schalter bleibt für die nächste Laufzeit an.
- **Renew** bezahlt jetzt eine weitere Laufzeit. Sie kommt zur Restzeit hinzu.
- Nach dem Ende arbeitet die IP noch ein wenig weiter: Die Karte und die Nachricht über das Ende der Laufzeit zeigen, bis wann. Verlängerst du in dieser Zeit, zählt die neue Laufzeit ab dem alten Ende. Danach geht die Gruppe zur gemeinsamen IP zurück, und Suchen, die dort nicht hineinpassen, werden gestoppt.
- Du bekommst eine Nachricht einige Tage vor dem Ende, wenn **Auto-renew** aus ist ("Additional IP expires soon"), wenn eine automatische Verlängerung nicht geklappt hat und wenn die Laufzeit zu Ende ist. Sie kommt per E-Mail und auch zu Discord, Telegram und in die Pop-ups des Panels, wenn **Billing and service problems** dort unter [Benachrichtigungen](#tradenode-notification-events) angehakt ist.
- **Cancel** entfernt sie sofort. Nichts wird erstattet.

Sind die Suchen einer Gruppe mit dem Grund gestoppt, dass ihre IP an das Konto zurückging: Verlängere oder kaufe eine IP, wähle sie bei **Group IP** und starte die Gruppe.

[Zurück zum Inhalt](#contents)

<a name="tradenode-logs"></a>

## Trade Logs: warum ein Kauf gescheitert ist

Jeder Versuch wird mit Gegenstand, Preis, Verkäufer, Ergebnis und Zeit festgehalten.

- **Trade log of this account** öffnet alle Versuche des Kontos, **Log for this search** die einer Suche.
- Im Protokoll des ganzen Kontos zeigt jede Zeile die Gruppe und die Beschreibung der Suche, aus der sie kommt. Du kannst diese Suche dort mit **Stop** anhalten.
- Filtere nach **Status**, ändere die Sortierung oder suche nach Gegenstand, Verkäufer, Beschreibung oder Gruppe. Die Zeiten sind in UTC.
- Einträge werden 15 Tage aufbewahrt.
- Klicke auf eine Zeile, um sie zu öffnen: **Purchase cycle** zeigt die Zeit jedes Schritts, **Reason** die genaue Ursache und **Case** die Nummer für den Support.
- **Clear Trade Logs**, dann **Confirm clear**, löscht die Einträge und die daraus erstellte Statistik. Das lässt sich nicht rückgängig machen.

<a name="tradenode-log-status"></a>

### Status

| Status | Was er bedeutet |
|---|---|
| **Success** | Der Gegenstand wurde gekauft. |
| **Unknown** | Der Kauf wurde gesendet, aber die Antwort kam nicht. Der Gegenstand kann gekauft sein. Prüfe Rucksack und Truhe. |
| **In Demand** | Ein anderer Käufer hatte sich den Gegenstand schon gesichert. |
| **Travel failed** | Der Charakter ist nicht ins Versteck des Verkäufers gekommen. Meist war der Gegenstand schon verkauft. Nichts wurde gekauft und nichts bezahlt. Häufig bei [begehrten Gegenständen](#tradenode-popular-items). |
| **Buy failed** | Der Charakter war dort, aber der Kauf fand nicht statt. |
| **Skipped hideout** | TradeNode kann in diesem Versteck noch nicht kaufen. Zählt nicht als Versuch. |
| **Lost to buyer** | Ein anderer Käufer war schneller. |
| **Lost to TradeNode** | Ein anderer TradeNode-Kunde war schneller. Niemand hat Vorrang. Zählt nicht als dein Fehlschlag. |
| **Item Gone** | Der Gegenstand wurde vor der Reise verkauft oder aus dem Verkauf genommen. |
| **Maintenance**, **Site Busy**, **Rate Limited** | Die Handelsseite hat die Anfrage nicht beantwortet. Warte. |
| **Not In Game**, **Unauthorized**, **Bad Query**, **Blocked** | Die Handelsseite hat die Anfrage abgelehnt. Siehe die Gründe unten. |
| **Skipped spend limit** | Nicht zu erwarten: TradeNode hat kein Ausgabelimit. Siehst du es, schreibe dem Support. |

Gegenstände an andere Käufer zu verlieren ist normal, vor allem bei billigen und beliebten. Das liegt nicht an deinen Einstellungen. Die Zahlen stehen unter [Warum Käufe scheitern](#tradenode-why-lost).

<a name="tradenode-why-lost"></a>

### Warum Käufe scheitern, und abends noch öfter

Die Zahlen stammen aus unseren Daten: Käufe in Path of Exile 2 im Dezember 2026 mit eingeschaltetem **Force Teleport**. Sie sind kein Versprechen.

**Meistens verliert man einfach das Rennen.** In etwa sechs von zehn Fällen nahm das Spiel die Reise an, aber der Gegenstand wurde verkauft, bevor der Charakter ankam. In etwa einem von fünf war er schon verkauft, bevor überhaupt nach der Reise gefragt wurde.

**Nachmittags und abends scheitern mehr Käufe.** Das ist seit dem 19. Dezember 2026 so, irgendwann zwischen 11:00 und 21:00 UTC. Die Stunden sind von Tag zu Tag verschieden.

- Seit dem 21. Dezember schickt die Handelsseite in diesen Stunden neue Angebote verspätet. Normalerweise kommen sie 1 bis 2 Sekunden nach dem Einstellen. Zur Stoßzeit kommt die Hälfte 5 bis 10 Sekunden zu spät, manchmal 15 oder mehr.
- Am 19. und 20. Dezember haben stattdessen die Handelsseite und das Spiel langsam geantwortet.
- Es trifft alle Konten und alle Suchen gleichzeitig. Die Verspätung entsteht, bevor das Angebot bei TradeNode ankommt, deshalb ändert keine Einstellung etwas daran. Ob es so bleibt, wissen wir nicht.

Was die Verspätung kostet:

| Wann TradeNode um die Reise bittet | Der Gegenstand ist schon weg |
|---|---|
| 3 bis 4 Sekunden nach dem Angebot | bei etwa 2 von 100 Versuchen |
| 8 bis 11 Sekunden danach | bei etwa 20 von 100 |
| 15 Sekunden danach | bei mehr als der Hälfte |

Ist der Gegenstand in dem Moment noch zu haben, stehen die Chancen so gut wie in ruhigen Stunden.

**Ein Versteck ist nicht auf einen Käufer begrenzt.** Wir haben keine Spur einer solchen Regel gefunden. Bei zwei von drei Besuchen, auch zur Stoßzeit, waren zwei oder mehr andere Spieler da. In ein Versteck passen etwa 30 Spieler. Dann meldet das Spiel, dass es voll ist: Das kam etwa einmal in 2000 Reisen vor.

**Ein Gegenstand geht an einen Käufer.** Das Spiel reserviert einen Gegenstand für den ersten Käufer, den es hineinlässt. Mit **Force Teleport** können auch die anderen kommen, aber meist bekommt ihn der erste.

**Wer zuerst da ist, entscheidet.** War bei der Ankunft niemand sonst da, wurden etwa 9 von 10 Gegenständen gekauft. Bei zwei oder mehr anderen etwa 1 von 5, bei mehr als zehn fast keiner.

**Bei großem Andrang kann ein Versteck zubleiben.** Bei sehr begehrten Gegenständen lässt das Versteck des Verkäufers den Charakter manchmal gar nicht hinein, meist wenn viele Käufer gleichzeitig hingehen. Bezahlt wird nichts. Keine Einstellung ändert das.

**Am meisten kommt es darauf an, wonach du suchst:**

| Gegenstand | Gekauft |
|---|---|
| Wenige andere Käufer wollen ihn, oder er wird in großen Mengen angeboten | etwa 8 von 10 |
| Sehr begehrt | 3 bis 4 von 10 |
| Die berühmtesten | etwa 1 von 10 |
| Unter dem halben üblichen Preis | etwa 2 von 10 |
| Nahe am üblichen Preis | 4 bis 5 von 10 |

Ein hoher Preis allein ist kein Nachteil.

Was du tun kannst:

- Hab genug Währung dabei. Zu wenig davon ist die einzige häufige Ursache, die du selbst beheben kannst: etwa 5 von 100 Fehlschlägen, bei einigen Konten aber die Hauptursache. Eine solche Zeile zeigt `send_failed` und **Buy attempts** 1 oder mehr. Siehe [geschützte Felder](#tradenode-protected-cells).
- Such nur, was du brauchst. Solange das Konto wegen eines Gegenstands unterwegs ist, wartet der nächste, und jede Sekunde senkt seine Chance. Viele Suchen sind an sich kein Problem, Funde, die du nicht brauchst, schon.
- Füge Suchen nach Gegenständen hinzu, hinter denen weniger Leute her sind.

Was nicht hilft: **Force Teleport** ausschalten, einen verkauften Gegenstand sofort noch einmal versuchen (er kommt fast nie einen Moment später zurück) oder weit entfernte Verkäufer meiden (ist die Reise erst angenommen, ist die Entfernung kein Nachteil).

<a name="tradenode-log-reasons"></a>

### Gründe und was zu tun ist

**Reason** in einer geöffneten Zeile zeigt einen dieser Codes. Meldungen in Discord und Telegram sagen dasselbe in Worten. Ältere Meldungen waren kürzer: "The game refused the next step" ist `continue_refused` und "The game refused the trip to the seller" ist `whisper_refused`.

Nichts zu beheben:

| Grund | Was passiert ist |
|---|---|
| `continue_refused`, `item_gone` | Der Gegenstand war schon verkauft, als das Spiel die Anfrage bekam, also begann die Reise nicht. Nichts wurde bezahlt. Es gleich noch einmal zu versuchen, hilft nicht. |
| `continue_refused`, und **Travel request** dauerte 13,5 Sekunden oder länger | Das Versteck des Verkäufers hat nicht rechtzeitig geantwortet. Vielleicht sind viele Käufer gleichzeitig hingegangen. Nichts wurde bezahlt. |
| `sold_before_entry` | Ein anderer Käufer hat den Gegenstand gekauft, während der Charakter unterwegs war. Nichts wurde bezahlt. |
| `lost_to_other_buyer`, `not_found` | Der Charakter war beim Laden des Verkäufers, aber der Gegenstand war schon weg. Nichts wurde bezahlt. |
| `send_failed` mit **Travel failed**, **Travel request** `ok` | Das Spiel hat die Reise angenommen, aber das Versteck des Verkäufers hat den Charakter nicht hineingelassen. Das passiert meist bei sehr begehrten Gegenständen, wenn viele Käufer gleichzeitig hingehen. Nichts wurde bezahlt. |
| `send_failed` mit **Travel failed**, **Travel request** `failed` | Die Anfrage konnte nicht gesendet werden. Nichts wurde bezahlt. |
| `purchase_timeout`, **Buy attempts** 0 | Der Charakter war im Versteck, aber es erschien kein Laden. Nichts wurde bezahlt. Eine längere Zeit für die Bestätigung hilft nicht. |
| `unlearned` | Das Versteck des Verkäufers ist eines, das TradeNode noch nicht kennt. Mit der Zeit lernt es neue. |

Etwas, das du prüfen kannst:

| Grund | Ursache | Was zu tun ist |
|---|---|---|
| `send_failed` mit **Buy failed**, **Buy attempts** 1 oder mehr | Für den Preis war nicht genug Währung da. Das Spiel hat den Gegenstand nicht verkauft. | Lege mehr von dieser Währung in den Nachfüll-Tab und die geschützten Felder, oder setze ein **Max** im [Währungsfilter](#tradenode-currency-filter). |
| `send_failed` mit **Buy failed**, **Buy attempts** 0 | Der Charakter war beim Laden, aber der Kauf wurde vor dem Bezahlen gestoppt: nicht genug Währung, kein Platz im Rucksack, oder der Verkäufer hatte das Angebot geändert. | Wiederholt sich das: Prüfe Währung und Rucksack. |
| `failed_after_5_attempts` | Fünf Kaufanfragen wurden nicht angenommen. | POE2: Kaufe im Spielclient von Hand einen Gegenstand bei Ange. Prüfe Währung, Gold und Platz im Rucksack. |
| `purchase_timeout`, **Buy attempts** 1 oder mehr | Der Kauf wurde gesendet, aber das Spiel hat ihn nicht rechtzeitig bestätigt. | Schau in den Rucksack. Achte darauf, dass darin Platz ist. Erhöhe **Give a purchase this long to confirm**, falls du ihn kurz gesetzt hast. |
| `travel_timeout` | Das Spiel hat den Charakter nicht rechtzeitig ins Versteck gelassen. Das passiert, wenn viele Käufer zum selben Verkäufer gehen oder die Spielserver langsam sind. | Bei begehrten Gegenständen normal. Enden auch Reisen zu billigen, gewöhnlichen Gegenständen so, schreibe dem Support. |
| `whisper_refused` | Die Reise begann nicht. Meist war der Charakter noch beschäftigt oder verband sich neu, manchmal war der Gegenstand schon verkauft. Nichts wurde bezahlt. | Hält das länger als eine Stunde an: Stoppe und starte das Konto, dann schreibe dem Support. |
| `session_lost` | Die Spielsitzung endete während des Kaufs. | Melde dich mit diesem Konto nirgendwo anders an. Prüfe die Karte des Kontos. |
| `not_in_game` | Die Handelsseite sieht dieses Konto nicht im Spiel. | Die POESESSID muss vom selben Spielkonto stammen. Kopiere sie erneut und füge sie ein. Das Konto muss **Online** sein. |
| `unauthorized` | Die Handelsseite hat die POESESSID abgelehnt. | Kopiere eine frische und füge sie ein. |
| `rate_limited` | Zu viele Anfragen in kurzer Zeit, deshalb wurde diese übersprungen. | Nichts. Weniger oder enger gefasste Suchen helfen. Verwende dieselbe POESESSID nirgendwo sonst. |
| `bad_query` | Die Handelsseite hat die Suche nicht angenommen. | Öffne sie auf der Handelsseite, prüfe die Liga, füge sie neu hinzu. |
| `cancelled_before_send` | Vor dem Kauf gestoppt: Du oder der Dienst hat die Suche oder das Konto gestoppt. Nichts wurde gekauft. | Nichts. |
| `cancelled_after_send` | Gestoppt, nachdem der Kauf gesendet war. | Prüfe Rucksack und Truhe. |
| `unknown_confirmation`, `unknown_ambiguous` | Der Kauf wurde gesendet, das Ergebnis ist nicht bekannt. Er wird nicht wiederholt, damit nichts zweimal bezahlt wird. | Prüfe Rucksack und Truhe. |
| `ambiguous_duplicate` | Der Verkäufer hatte mehrere identische Gegenstände, und der richtige ließ sich nicht unterscheiden. Nichts wurde gekauft. | Nichts. |
| `maintenance`, `site_busy` | Die Handelsseite ist in Wartung oder überlastet. | Warte. |
| `blocked` | Die Handelsseite hat die Anfrage selbst abgelehnt. | Warte eine Weile. Hält es an, schreibe dem Support. |

Konnte ein Angebot nicht bezahlt werden, überspringt das Konto bei POE2 fünf Minuten lang Angebote zu diesem Preis oder darüber in derselben Währung. Ein [Währungsfilter](#tradenode-currency-filter) mit einem **Max**, das du bezahlen kannst, verhindert solche Versuche.

<a name="tradenode-bought-not-found"></a>

### Im Protokoll steht Success, aber der Gegenstand fehlt

**Success** heißt, dass das Spiel den Gegenstand im Rucksack des Charakters bestätigt hat. Danach legt Auto-stash ihn in die Truhe. So findest du ihn:

1. Melde dich im Spiel mit dem Charakter dieses Kontos an und öffne die Truhe.
2. Gib den Namen des Gegenstands in die Suche der Truhe ein und geh alle Tabs durch. Das Protokoll zeigt den englischen Namen: Läuft dein Spiel in einer anderen Sprache, heißt der Gegenstand dort anders. Suche dann nach einem Wort aus seinen Eigenschaften oder nach dem Bild aus dem Protokoll. Mit **Use any tab with room** kommt ein Gegenstand, der nicht in deine genannten Tabs passt, in einen anderen. Ein großer Gegenstand, zum Beispiel ein Bogen, braucht einen freien Platz in voller Größe und kann deshalb in einem anderen Tab liegen als deine kleinen.
3. Sieh auch im Rucksack nach, in der Gildentruhe, falls du dort einlagerst, und in den Tabs deines Shops, falls **List the bought item in my shop** an ist.

`4 [9, 8]` in einer Zeile des Protokolls sind der Tab und der Platz in der Truhe des Verkäufers, nicht in deiner.

Wenn der Gegenstand nirgends ist, drücke nicht **Clear Trade Logs**. Öffne die Zeile und schick dem Support die Nummer unter **Case**.

<a name="tradenode-log-details"></a>

### Zeilen in einer geöffneten Reihe

| Zeile | Bedeutung |
|---|---|
| **Travel requests** | Wie oft das Spiel um die Reise gebeten wurde. 1 ist üblich. |
| **Buy attempts** | Wie oft der Kauf gesendet wurde. 0: Es kam nie zum Kauf, also wurde nichts bezahlt. |
| **Force teleport** | Ob die Option angehakt war. |
| **Continue sent** | Ob das Spiel gebeten wurde, trotzdem zu gehen. |
| **Send committed** | Ob der Kauf an das Spiel abgeschickt wurde. |
| **Seller instance entered** | Ob der Charakter im Versteck des Verkäufers war. |
| **Packet / delivery** | Wie der Versuch endete. `cancelled` bei einer gescheiterten Reise heißt, dass er vor dem Kauf endete, nicht dass jemand ihn abgebrochen hat. |

Zwei Reiseanfragen sind normal und sind keine zwei Käufe. Du bezahlt dafür nie zweimal. Sie kommen in zwei Fällen vor:

- **Force Teleport** ist aus, und das Spiel antwortete, dass ein anderer Käufer den Gegenstand schon kauft. Dann fragt das Konto noch einmal, um trotzdem zu gehen.
- POE2: Der Gegenstand war so neu, dass das Spiel ihn noch nicht kannte. Dann wird einen Moment später noch einmal gefragt. Das passiert auch mit eingeschaltetem **Force Teleport**.

<a name="tradenode-popular-items"></a>

### Begehrte Gegenstände gehen oft verloren

Einen Gegenstand, den viele wollen, oder einen weit unter dem üblichen Preis sehen in derselben Sekunde sehr viele Käufer. Er geht an den ersten, den das Spiel hineinlässt. Darum sind **Travel failed**, **In Demand** und **Lost to buyer** bei solchen Gegenständen normal. In unseren Daten klappte bei den berühmtesten Gegenständen etwa 1 von 10 Käufen, bei anderen sehr begehrten 3 bis 4 von 10 und bei Gegenständen unter dem halben üblichen Preis etwa 2 von 10.

Ein hoher Preis allein ist kein Nachteil. Keine Einstellung gewinnt das Rennen um einen begehrten Gegenstand. Ein Helfer kann nur den Teil nach Beginn der Reise schneller machen.

An manchen Tagen, vor allem nachmittags und abends, ist es viel schlimmer, obwohl du nichts geändert hast. Ändere deswegen nicht deine Einstellungen: siehe [Warum Käufe scheitern, und abends noch öfter](#tradenode-why-lost).

Um zu testen, ob alles funktioniert, füge eine Suche nach einem billigen Gegenstand hinzu, auf den es niemand eilig hat. Wird er gekauft, ist dein Konto in Ordnung. Scheitern auch Reisen zu solchen Gegenständen den ganzen Tag, schreibe dem Support mit einigen **Case**-Nummern.

Um mehr zu kaufen, nutze Suchen nach Gegenständen, nach denen weniger Leute suchen.

<a name="tradenode-no-purchases"></a>

### Es gibt gar keine Käufe

Gehe diese Liste von oben durch:

1. **Game accounts**: Das Konto ist **Online**. Wenn nicht, siehe [Das Konto startet nicht](#tradenode-not-starting).
2. **Trade**: Über den Suchen ist kein Banner. Ist eines da, siehe [Der Handel wurde gestoppt](#tradenode-stopped).
3. Die Suche zeigt **Monitoring**. Wenn nicht, siehe [Zustände einer Suche](#tradenode-search-states).
4. Öffne die Suche auf der Handelsseite. Erscheinen dort keine neuen Gegenstände, gibt es nichts zu kaufen: Fasse sie weiter. Erscheinen sie dort, aber hier nicht, siehe [Zustände einer Suche](#tradenode-search-states).
5. Die Liga der Suche ist die Liga des Charakters.
6. Der [Währungsfilter](#tradenode-currency-filter) hat, falls er an ist, eine angehakte Zeile für die Währung, die Verkäufer verlangen.
7. Die **Trade Logs** sind nicht leer. Dann lies die Gründe oben. Kommen keine Versuche mehr, siehe unten.
8. Jeder Kauf scheitert: Kaufe bei POE2 von Hand einen Gegenstand bei Ange und prüfe dann Währung und Gold.

**Es gab viele Versuche, und jetzt gibt es keine mehr.** Das Konto ist **Online**, es ist kein Banner da und die Suchen zeigen **Monitoring**, aber in den **Trade Logs** steht seit 10 bis 15 Minuten kein einziger neuer Versuch. Klicke dann beim Konto auf **Stop & release**, warte auf **Stopped** und klicke auf **Start**. Die Suchen zu ändern oder die POESESSID noch einmal einzufügen, hilft hier meist nicht. Kommen auch danach keine Versuche, schreibe dem Support; nenne das Konto und die Uhrzeit des letzten Versuchs.

Stimmt all das und es wird trotzdem nicht gekauft, schreibe dem Support mit der **Case**-Nummer eines gescheiterten Kaufs.

<a name="tradenode-log-stages"></a>

### Schritte, Orte und Zeiten

Die Schritte: **Listing fetch**, **Travel request**, **Hideout loading**, **Seller window**, **Buy**.

Unter der Stadt des Verkäufers zeigt eine Zeile, worüber der Kauf lief:

| Wert | Bedeutung |
|---|---|
| **Helper** | Ein in deinem Abonnement enthaltener Helfer. |
| **Your helper** | Dein Personal helper. |
| **Your helper slot** | Dein Super-Helper-Platz. |
| **Node** | Der Hauptserver, der dein Konto führt. |
| Ein Strich | Der Versuch endete, bevor ein Ort gewählt war. |

[Zurück zum Inhalt](#contents)

<a name="tradenode-stopped"></a>

## Der Handel wurde gestoppt: was zu tun ist

Öffne **Trade** und lies das Banner über den Suchen.

- Ein rotes Banner, das mit "Trading stopped" beginnt, kommt von der Truhe. Behebe die Ursache und klicke auf **Resume**. Auch das Speichern einer geänderten Auto-stash-Einstellung setzt den Handel fort.
- Ein gelbes Banner bedeutet, dass der Handel angehalten ist. Er läuft von selbst weiter, wenn die Ursache verschwunden ist.
- Das Konto selbst ist gestoppt: siehe [Das Konto wurde gestoppt](#tradenode-account-stopped).

Gehst du ins Spiel, um etwas zu beheben, klicke vorher auf **Stop & release** und danach auf **Start**. Ist das Banner noch da, klicke auf **Resume**.

<a name="tradenode-stash-stops"></a>

### Stopps durch die Truhe

| Das Banner sagt | Was zu tun ist |
|---|---|
| The backpack has no room for the item being bought. (Der Rucksack hat keinen Platz für den Gegenstand, der gekauft wird) | Auto-stash ist aus. Schalte ihn ein oder schaffe im Spiel Platz im Rucksack und klicke auf **Resume**. |
| Every target tab is full. (Alle Ziel-Tabs sind voll) | Schaffe Platz in einem Ziel-Tab oder nenne einen weiteren Tab. |
| No stash tab would take the items. (Kein Truhen-Tab hat die Gegenstände angenommen) | Platz zu schaffen hilft vielleicht nicht. Prüfe, ob die genannten Tabs gewöhnliche Tabs sind und ob dein Gildenrang Gegenstände hinzufügen darf. Nenne andere Tabs. |
| The stash could not be used. (Die Truhe konnte nicht benutzt werden) | Prüfe die Tab-Namen und die geschützten Felder, klicke auf **Resume**. |
| The refill currency ran out. (Die Währung zum Nachfüllen ist ausgegangen) | Lege die Währung in einen Nachfüll-Tab, klicke auf **Resume**. |
| The auto-stash settings cannot be applied. (Die Auto-Stash-Einstellungen lassen sich nicht anwenden) | Das Banner nennt die Einstellung: siehe unten. |
| An item was left held on the cursor. (Ein Gegenstand hängt noch am Cursor) | **Resume** hilft nicht. Klicke auf **Stop & release**, dann auf **Start**. |
| A stash action had no effect in the game. (Eine Aktion an der Truhe hatte im Spiel keine Wirkung) | Klicke auf **Resume**. Stoppt es wieder, klicke auf **Stop & release**, dann auf **Start**. |
| Auto-stash could not finish in five visits. (Auto-Stash wurde in fünf Besuchen nicht fertig) | Prüfe auf volle Tabs und Questgegenstände im Rucksack, klicke auf **Resume**. |
| An item in the backpack is unknown to the size table of this build. (Diese Version kennt die Größe eines Gegenstands im Rucksack nicht) | Nimm diesen Gegenstand im Spiel aus dem Rucksack, klicke auf **Resume**. Nenne dem Support seinen Namen. |
| The stash phase was cancelled. (Der Besuch der Truhe wurde abgebrochen) | Klicke auf **Resume**. |
| The stash phase sent more packets than one visit allows. (Beim Besuch der Truhe wurden mehr Pakete gesendet, als ein Besuch erlaubt) | Klicke auf **Resume**. Wiederholt es sich, schreibe dem Support. |
| A packet the deposit needs is not known to this build. (Diese Version kennt ein Paket nicht, das zum Einlagern nötig ist) | Das kannst du nicht beheben. Schreibe dem Support. Du kannst Auto-stash ausschalten, bis es gelöst ist. |
| No cause was reported. (Es wurde keine Ursache gemeldet) | Klicke auf **Resume**. Wiederholt es sich, klicke auf **Stop & release**, dann auf **Start**. |

Was "settings cannot be applied" bedeuten kann:

| Detail | Was zu tun ist |
|---|---|
| No target tab is named (kein Ziel-Tab ist genannt) | Füge einen Tab in **Deposit into these stash tabs** hinzu oder wähle **Use any tab with room**. |
| No guild target tab is named (kein Ziel-Tab der Gilde ist genannt) | Füge einen Tab in **Deposit into these guild stash tabs** hinzu. |
| None of the target tab names matches (keiner der Namen der Ziel-Tabs passt) | Übernimm die Tab-Namen noch einmal aus dem Spiel. Prüfe, ob in **Deposit into** die richtige Truhe gewählt ist. |
| None of the currency source tab names matches (keiner der Namen der Quell-Tabs für Währung passt) | Dasselbe für **Refill protected cells from** und seine Tabs. |
| The protected cells do not fit (die geschützten Felder passen nicht) | Klicke auf **Clear all** und wähle die Felder neu. |

Ein Questgegenstand im Rucksack kann das Einlagern immer wieder stoppen. Nimm ihn im Spiel heraus oder schütze sein Feld und gib ihm keine Währung.

<a name="tradenode-holds"></a>

### Der Handel ist angehalten

| Ursache | Was zu tun ist |
|---|---|
| Keine POESESSID | Füge sie in die Kopfzeile des Kontos ein. |
| Die Handelsseite hat die POESESSID abgelehnt | Kopiere eine frische, füge sie ein, starte die Suchen neu. |
| Keine Suche ist an | Starte eine Suche. |
| Die Handelsseite sagt, das Konto sei nicht im Spiel angemeldet | Warte, bis das Konto **Online** ist. Kopiere dann die POESESSID desselben Spielkontos und füge sie neu ein, auch wenn es derselbe Wert ist. |
| Die Handelsseite hat eine Suche abgelehnt | Vielleicht ist die Liga beendet. Korrigiere oder entferne die Suche, dann klicke auf **Stop & release** und **Start**. |
| Die Einstellungen sind ungültig | Öffne die Suchen, prüfe sie und speichere erneut. |
| Der Dienst hat den Überblick über einen Kauf verloren | Er hält an, damit nichts zweimal bezahlt wird. Meist klärt es sich innerhalb von Minuten. Solange die Karte des Kontos sagt, dass ein Kauf noch geklärt wird, warte. Sonst klicke auf **Stop & release**, dann auf **Start**. Bei einem gestoppten Konto kann die Markierung `engine_control_lost` auf der Karte stehen bleiben: Sie blockiert nichts und verschwindet, wenn seine Suchen wieder laufen. |
| Das Banner verlangt ein Update eines Servers oder einer Node | Das kannst du nicht beheben. Schreibe dem Support. |

<a name="tradenode-account-stopped"></a>

### Das Konto wurde gestoppt

| Meldung oder Ursache | Was zu tun ist |
|---|---|
| Das Gold ist unter **Minimum gold** gefallen | Besorge Gold oder senke **Minimum gold**, dann klicke auf **Start**. |
| Die Spielsitzung endete, weil sich jemand in das Konto eingeloggt hat | Verlasse den Spielclient, klicke auf **Start**. Warst du es nicht, ändere das Passwort des Spielkontos. |
| Die Anmeldung endete mit einem Fehler | Lies ihn auf der Karte. Siehe [Das Konto startet nicht](#tradenode-not-starting). |
| Es kam nicht rechtzeitig online | Klicke auf **Start** und beantworte die Code- oder Charakterabfrage bald. |
| Das Abonnement ist abgelaufen | Verlängere es in **Billing**, klicke auf **Start**. |
| Vom Support gestoppt: **Recent activity** → **Session** meldet "Stopped by support." | Schreibe dem Support. |
| Der Server ging offline | Warte. Er kommt von selbst zurück. |
| Nach einem Server-Update wird das Passwort verlangt | Gib es ein und klicke auf **Sign in**. Speichere das Passwort, um das zu vermeiden. |

<a name="tradenode-searches-stopped"></a>

### Suchen wurden ausgeschaltet

Du bekommst die Meldung **Searches stopped** mit einem dieser Gründe:

- Der Charakter war nicht innerhalb von 10 Minuten wieder im Spiel. Starte das Konto, warte auf **Online**, starte die Suchen.
- Die eigene IP der Gruppe ging an das Konto zurück: Die IP ist abgelaufen oder wurde gekündigt. Verlängere sie oder wähle bei **Group IP** eine andere.
- Es war kein Platz: Auf dieser IP oder mit dieser POESESSID laufen schon 20 Suchen. Stoppe einige, oder siehe [Zusätzliche IPs](#tradenode-ips).
- Die IP der Gruppe konnte nicht benutzt werden. Setze **Group IP** auf **Auto** und starte die Gruppe.
- Die Handelsseite hat die POESESSID abgelehnt. Füge eine frische ein und starte sie.

[Zurück zum Inhalt](#contents)

<a name="tradenode-not-starting"></a>

## Das Konto startet nicht

Ist **Start** grau oder wird es abgelehnt, sagt die Karte, warum.

| Das Panel sagt | Was zu tun ist |
|---|---|
| Das Abonnement ist abgelaufen, oder es gibt keines | Kaufe oder verlängere es in **Billing**. |
| Das Abonnement ist vom Support eingefroren | Schreibe dem Support. Deine restlichen Tage bleiben erhalten. |
| Das Abonnement wurde vom Support annulliert | Schreibe dem Support oder kaufe ein neues. |
| Deine E-Mail-Adresse ist nicht bestätigt | Öffne den Link in der E-Mail oder klicke auf **Send the link again**. |
| Ein anderes Konto dieses Spiels läuft | Klicke dort auf **Stop & release** und warte auf **Stopped**. |
| Das Konto des anderen Spiels nutzt das Abonnement | Stoppe jenes Konto oder kaufe auch für dieses Spiel ein Abonnement. |
| Ein anderes deiner Konten nutzt dein Abonnement noch | Läuft eines, klicke dort auf **Stop & release** und warte auf **Stopped**. Läuft keines, klicke in einer Minute noch einmal auf **Start**. Bleibt die Meldung, folge [diesen Schritten](#tradenode-last-work). |
| Das Konto, das dein Abonnement vorher genutzt hat, beendet noch seine letzte Arbeit | Klicke in ein paar Sekunden noch einmal auf **Start**. Wird es nach zwei Minuten immer noch abgelehnt, siehe [Ein Konto beendet noch seine letzte Arbeit](#tradenode-last-work). |
| Der Zeitplan gibt diese Zeit einem anderen Konto | Starte es in seinem eigenen Zeitfenster oder in freier Zeit, oder stelle den Zeitplan auf **Off**. |
| Ein Passwort ist erforderlich | Gib es ein und speichere es. |
| Für das Konto wird eine Adresse vorbereitet | Warte etwa eine Minute, klicke noch einmal auf **Start**. |
| Die Server werden aktualisiert | Warte auf das Ende des im Banner gezeigten Updates. |
| Der Server ist nicht erreichbar | Versuche es gleich noch einmal. Dauert es an, schreibe dem Support. |
| Kein Server ist zugewiesen, oder keine Adresse ist frei | Schreibe dem Support. |
| Das Spiel ist noch nicht verfügbar | Der Handel für dieses Spiel ist im Moment aus, oft nach einem Spielupdate. Achte auf den **Changelog**. |

<a name="tradenode-signin-fails"></a>

### Die Anmeldung scheitert

1. Lies den Grund auf der Karte des Kontos.
2. Prüfe E-Mail und Passwort: Melde dich damit im normalen Spielclient oder auf der offiziellen Seite an. Stoppe dann das Konto hier, öffne **Account & session** und tippe beides neu ein.
3. Gib nur den neuesten Code ein. Ein älterer funktioniert nicht mehr. Kam keine E-Mail an, sieh im Spam-Ordner nach, klicke auf **Stop & release**, warte eine Minute und klicke auf **Start**.
4. Das Konto muss im gewählten Spiel, POE2 oder POE1, einen Charakter haben.
5. Prüfe den **Game realm**.
6. Bringe den Charakter im Spielclient in sein eigenes Versteck und verlasse dann das Spiel. Von manchen anderen Orten aus kann der Dienst das Spiel nicht betreten.
7. Direkt nach einem Spielupdate oder während einer Wartung des Spiels kann sich niemand anmelden. Warte.
8. Klicke nach einem Fehler nicht immer wieder auf **Start**. Warte zwischen den Versuchen ein paar Minuten.

Scheitert es weiter, schreibe dem Support mit dem Text von der Karte. Schicke niemals dein Passwort.

[Zurück zum Inhalt](#contents)

<a name="tradenode-notifications"></a>

## Benachrichtigungen

1. Öffne **Notifications**.
2. Klicke auf **Link Discord** oder **Link Telegram** und folge den Schritten.
3. Hake die gewünschten Ereignisse an, für jeden Kanal einzeln.
4. Klicke auf **Send a test**. Das geht einmal pro Minute.

**Unlink** trennt einen Kanal.

Solange dein Abonnement aktiv ist, bekommst du durch das Verknüpfen von Discord hier auch von selbst die Rolle TradeNode auf unserem Discord-Server und damit den privaten TradeNode-Kanal. Niemand muss sie dir geben. Fehlt die Rolle, prüfe, ob du dem Server mit demselben Discord-Konto beigetreten bist, das hier verknüpft ist. Kommt sie dann immer noch nicht, schreibe dem Support.

<a name="tradenode-notification-events"></a>

### Ereignisse

| Gruppe | Ereignisse |
|---|---|
| Braucht dich | **Waiting for you**, **Trading stopped**, **A POESESSID was refused**, **Account stopped**, **Searches stopped**, **Scheduled sign-in failed** |
| Verbindung | **Session dropped**, **Search rate limited**, **Server problems**, **Server updates** |
| Käufe | **Purchases**, **Failed purchases**, **Purchase summary** |
| Shop (POE2) | **Item listed in your shop**, **Shop listing problems** |
| Currency Exchange (POE2) | **Exchange order placed**, **Exchange order filled**, **Exchange: stash tab full**, **Exchange: gold limit**, **Exchange problem**, **Exchange stopped** |
| Dienst | **Updates**, **Service notices**, **Payments and services**, **Billing and service problems** |

Anfangs sind diese aus: **Purchases**, **Failed purchases**, **Search rate limited**, **Item listed in your shop**, **Exchange order placed** und **Exchange order filled**. Hake sie an, wenn du für jedes eine Meldung willst.

- **Purchase summary** kommt alle 1, 3, 5, 9, 12 oder 24 Stunden, nach deiner Wahl, und nur, wenn etwas versucht wurde. Änderst du das Intervall und speicherst, beginnt es ab diesem Moment neu: Die erste Zusammenfassung kommt ein volles Intervall später und umfasst nur diese Zeit.
- **Billing and service problems** meldet auch, dass eine zusätzliche IP bald abläuft, dass ihre automatische Verlängerung nicht geklappt hat oder dass ihre Laufzeit zu Ende ist.
- **Message contents** legt fest, welche Zeilen eine Kaufmeldung hat und in welcher Reihenfolge. **Preview** zeigt sie.
- Um eine Suche stumm zu schalten, öffne **Edit this search** und nimm dort den Haken beim Benachrichtigungs-Kästchen weg.

<a name="tradenode-popups"></a>

### Pop-ups und Ton im Panel

- **Show pop-ups on this panel** schaltet sie ein und aus. Das Panel muss geöffnet sein.
- **Close a pop-up after (seconds)**: 0 bis 3600. 0 lässt es stehen, bis du es schließt.
- **Play a sound** schaltet den Ton ein. Wähle Ton und Lautstärke. Kein Ton: Klicke einmal irgendwo auf die Seite, Browser brauchen das.

Kommen keine Meldungen in Discord oder Telegram an, prüfe, ob dein Abonnement aktiv ist, der Kanal verknüpft ist, das Ereignis in seiner Spalte angehakt ist und **Send a test** ankommt. Erlaube in Discord Direktnachrichten vom Server. Blockiere in Telegram den Bot nicht.

[Zurück zum Inhalt](#contents)

<a name="tradenode-subscriptions"></a>

## Abrechnung

**Billing** enthält **Optional services**, **Subscription**, **Balance**, **Licence keys**, **Billing history** und **Orders**. Die Preise werden dort angezeigt, bevor du bezahlst.

**Subscription** hat eine Zeile für POE2 und eine für POE1, jede mit eigenem Enddatum.

- Kaufen: Klicke auf **Buy 30 days for POE2** oder **Buy 30 days for POE1**, oder auf **Pay … from balance** in der Zeile. Dieser Knopf ist da, wenn dein Guthaben reicht.
- Verlängern: Klicke auf **Renew POE2 for 30 days** oder **Renew POE1 for 30 days**. Die 30 Tage kommen zur Restzeit hinzu, durch frühes Verlängern verlierst du also nichts, auch bei eingeschalteter automatischer Verlängerung. Dasselbe gilt für zusätzliche IPs und Helfer. Du kannst auch nach dem Ende verlängern.
- Von selbst verlängern: Hake **Renew POE2 automatically from my balance** an (ebenso für POE1). Es wird 24 Stunden vor Ablauf bezahlt. Ist das Guthaben zu niedrig, wird nichts abgebucht, und du bekommst eine E-Mail. Versucht wird es einmal je Laufzeit: Nach einer Aufladung verlängere von Hand. Der Schalter bleibt für die nächste Laufzeit an. Ein schon abgelaufenes Abonnement wird nicht von selbst verlängert.
- Vom Support eingefroren: Das Konto ist gestoppt, und die restlichen Tage bleiben erhalten. Schreibe dem Support.

Zeitweise gibt es keinen freien Platz für ein neues Abonnement, oder die ersten 30 Tage kosten mehr. **Billing** sagt das, bevor du bezahlst. Die Verlängerung behält den üblichen Preis, solange dein Abonnement aktiv ist. Lässt du es auslaufen und sind alle Plätze belegt, kostet der erneute Start so viel wie ein neues. Verlängere also rechtzeitig.

<a name="tradenode-pay"></a>

### Eine Bestellung bezahlen

Im Panel bezahlst du mit Kryptowährung. Es nimmt keine Bankkarten und kein PayPal. Wähle die Münze bei **Pay with**: Dort stehen die Münzen, die du gerade nutzen kannst. Sende genau den angezeigten Betrag im selben Netzwerk, bevor die Rechnung abläuft.

| Status der Bestellung | Was zu tun ist |
|---|---|
| **Awaiting payment** | Bezahle sie. **Pay** oder **Resume payment** öffnet die Rechnung erneut. Bei Helfern storniert **Cancel invoice** sie. |
| **Paid** | Erledigt. |
| **Under review** | Die Zahlung muss von Hand geprüft werden, zum Beispiel weil der Betrag abweicht. Schreibe dem Support, wenn es andauert und bevor du noch einmal etwas sendest. Bei USDT schließt sich die Bestellung auch von selbst ab, wenn vor Ablauf ihrer Zeit genau der angezeigte Betrag eintrifft. |
| **Expired** | Die Zeit ist abgelaufen. Bezahle sie nicht: Erstelle eine neue Bestellung. Hast du das Geld schon gesendet, ist es nicht verloren: Schreibe dem Support mit der Bestellnummer, er kann es dieser Bestellung gutschreiben. |
| **Canceled** | Sie wurde storniert. |

**Mit Bankkarte:** Kaufe einen TradeNode-Schlüssel auf einem der Marktplätze Digiseller, Plati oder FunPay und [löse ihn dann als Voucher ein](#tradenode-vouchers), unter **Billing**. Sagt die Seite, die sich nach einem Kauf auf Digiseller öffnet, dass Digiseller nicht antwortet, ist nichts verloren: Öffne denselben Link in ein paar Minuten noch einmal.

**Testzeitraum und Rückerstattung:** TradeNode hat keinen Testzeitraum, und Zahlungen werden nicht erstattet. Bist du nicht sicher, lies zuerst, [was TradeNode tut](#tradenode), und frage auf unserem Discord-Server, bevor du bezahlst.

Eine Krypto-Zahlung braucht einige Zeit, bis das Netzwerk sie bestätigt. Auch eine Zahlung in den letzten Minuten der Zeit zählt: Die Bestellung wechselt von selbst auf **Paid**, sobald die Zahlung gefunden ist, auch wenn bis dahin **Expired** dasteht. Hast du bezahlt und die Bestellung ändert sich nicht, schreibe dem Support mit der Bestellnummer.

<a name="tradenode-balance"></a>

### Guthaben

Lade unter **Balance** auf. Das Panel zeigt den kleinsten und den größten Betrag. Das Guthaben bezahlt Abonnements, zusätzliche IPs, Helfer und automatische Verlängerungen. Es wird nicht als Geld ausgezahlt.

<a name="tradenode-vouchers"></a>

### Voucher

Ein Voucher-Schlüssel gibt 30 Tage TradeNode für das Spiel, das du wählst.

Zum Einlösen: Füge den Schlüssel in **Voucher key** ein, klicke auf **Redeem voucher** und dann auf den Knopf des Spiels.

Zum Kaufen: Wähle unter **Buy voucher keys**, wie viele, 1 bis 20 in einer Bestellung. Klicke nach der Zahlung in **Orders** auf **Reveal voucher keys**. Sie werden einmal angezeigt und auch per E-Mail geschickt. Bewahre sie auf.

Der Knopf bleibt sieben Tage oder bis du ihn drückst, auf der Bestellseite und in **Orders**, auch wenn die E-Mail nicht zugestellt werden konnte. Hast du die Schlüssel nicht geöffnet und kam die E-Mail nicht an, zum Beispiel weil die Adresse falsch war, schreibe dem Support mit der Bestellnummer: Er kann sie an die richtige Adresse schicken.

- Ein abgelehnter Schlüssel ist nicht verbraucht. Die Meldung sagt, warum: Zum Beispiel kann gerade kein Platz für ein neues Abonnement frei sein. Versuche es später oder frage den Support. Ein Schlüssel, der zum höheren Preis gekauft wurde, als alle Plätze belegt waren, braucht keinen freien Platz, nur eine freie IP-Adresse. Ist keine frei, gibt das Panel dieselbe Antwort: "All places on the server are taken right now". Kaufe dann keinen weiteren Schlüssel, sondern schreibe dem Support.
- **Pending subscription credits**: Klicke auf **Apply (+30 days)** und wähle das Spiel.

<a name="tradenode-fixer-keys"></a>

### Lizenzschlüssel für POEFixer

**Licence keys** verkauft Schlüssel für das Programm POEFixer auf deinem PC. Sie sind kein TradeNode-Abonnement, und ein TradeNode-Abonnement ist kein Schlüssel für das Programm.

1. Wähle die Art des Schlüssels, wie viele (1 bis 50) und für wie viele Tage (1 bis 365).
2. Klicke auf **Buy keys** und bezahle.
3. Deine Schlüssel stehen unter **Your keys**. **Copy** kopiert einen. Die Tage beginnen, wenn der Schlüssel zum ersten Mal benutzt wird.

[Zurück zum Inhalt](#contents)

<a name="tradenode-security"></a>

## Sicherheit des Web-Kontos

Öffne **Settings**.

- **Change password** meldet dich auf allen Geräten ab. Meldest du dich mit Google an, klicke auf **Signed in with Google, or forgot your password? Email me a set-password link** und wähle aus der E-Mail heraus ein Passwort.
- **Change email**: Gib die neue Adresse ein und klicke auf **Send confirmation link**. Die alte Adresse bleibt, bis du den Link öffnest.
- **Signed-in devices** zeigt, wo du angemeldet bist. **Sign out everywhere** beendet alle.

Um die Zwei-Faktor-Anmeldung einzuschalten, gib dein aktuelles Passwort ein, klicke auf **Set up authenticator**, scanne den Code mit einer Authenticator-App, gib ihren Code ein und klicke auf **Turn on two-factor**. Speichere die zehn Wiederherstellungscodes: Sie werden einmal angezeigt, und jeder funktioniert einmal. Melde dich dann erneut an.

Zum Ausschalten klicke auf **Turn off two-factor**. **Replace recovery codes** erzeugt zehn neue und macht die alten ungültig.

Handy verloren: Melde dich mit einem Wiederherstellungscode an und richte es neu ein. Keine Wiederherstellungscodes mehr: Schreibe dem Support und nenne die E-Mail-Adresse deines Kontos.

Niemand vom Support fragt nach deinem Passwort, Anmeldecode, deinen Wiederherstellungscodes oder deiner POESESSID. Schicke sie an niemanden.

Um dein Web-Konto und seine Daten löschen zu lassen, schreibe dem Support.

[Zurück zum Inhalt](#contents)

<a name="tradenode-help"></a>

## Updates, Support und Fragen

**Changelog** im Menü des Panels listet auf, was sich geändert hat. Dasselbe wird auf unserem Discord-Server veröffentlicht.

Während eines Server-Updates zeigt das Panel ein Banner. Der Handel pausiert. Nach dem Update startet jedes Konto, das lief, von selbst wieder und handelt weiter. Ein Konto, das du während des Updates selbst gestoppt hast, bleibt gestoppt. Ein Konto ohne gespeichertes Passwort fragt danach vielleicht nach dem Passwort.

Tut ein Knopf nichts oder sagt das Panel, die Seite sei veraltet, lade die Seite neu und klicke noch einmal.

Support: unser [Discord-Server](https://discord.gg/ysg64jfG62). Das Panel zeigt überall, wo es dich bittet, dem Support zu schreiben, die aktuellen Kontakte.

Schicke mit: welches Spiel, den Namen des Kontos im Panel, den Text der Meldung oder des Banners und die **Case**-Nummer des Kaufs oder die Bestellnummer. Schicke niemals Passwörter, Codes, Voucher-Schlüssel oder die POESESSID.

<a name="tradenode-faq"></a>

### Häufige Fragen

*Muss mein Computer an sein?* Nein. TradeNode arbeitet bei ausgeschaltetem Computer. Schließe das Panel, wenn die Suchen laufen.

*Muss mein Charakter auf meinem PC online sein?* Nein. Verlasse das Spiel: TradeNode meldet das Konto selbst an.

*Welcher Game realm ist am besten?* **Texas (US)**. Er ist im Panel mit **Best** markiert. Die Realms sind Anmeldeserver des Spiels. Für TradeNode spielt der Realm in deiner Nähe keine Rolle, weil dein Computer nicht beteiligt ist.

*Kann ich spielen, während es handelt?* Nicht auf demselben Spielkonto. Klicke vorher auf **Stop & release** oder spiele auf einem anderen Konto.

*Kauft es Gegenstände, die schon eingestellt sind?* Nein. Eine Suche kauft nur, was eingestellt wird, nachdem du sie gestartet hast.

*Kauft Search refresh schneller?* Nein. Es wiederholt eine Suche je IP, um Angebote zu erwischen, die die Live-Suche verpasst hat: siehe [Search refresh](#tradenode-search-refresh).

*Können zwei Konten gleichzeitig handeln?* Je eines pro Spiel, mit einem Abonnement für jedes Spiel. Zwei Konten desselben Spiels wechseln sich ab, auch mit zwei Abonnements: siehe [Zeitplan](#tradenode-schedule).

*Gibt es ein Ausgabelimit?* Nein. Setze Preisgrenzen in den Suchen und nutze den [Währungsfilter](#tradenode-currency-filter).

*Warum wurde ein Gegenstand gekauft, den ich nicht wollte?* Er passte zu einer deiner Suchen. Öffne seine Zeile in den **Trade Logs**, um zu sehen, zu welcher, und fasse diese Suche enger.

*Warum ist ein gekaufter Gegenstand nicht in meiner Truhe?* Prüfe zuerst den Rucksack: Das Einlagern beginnt erst, wenn der Rucksack über deinem Prozentwert liegt. Ein Gegenstand, der ein [geschütztes Feld](#tradenode-protected-cells) ohne Währung überdeckt, bleibt dort. Prüfe dann die anderen Tabs und bei POE2 den Shop, falls das Anbieten eingeschaltet ist.

*Brauche ich einen POEFixer-Schlüssel?* Nein. TradeNode hat ein eigenes Abonnement.

*Craftet es auch oder spielt es Karten?* Nein. TradeNode handelt nur: Es kauft, nutzt die Truhe und bietet bei POE2 Gegenstände an und nutzt die Currency Exchange.

*Welche Suche hat diesen Gegenstand gekauft?* Seine Zeile in den **Trade Logs** nennt die Gruppe und die Beschreibung der Suche.

*Funktioniert es nach einem Spielupdate?* Es kann pausieren, bis der Dienst für die neue Version bereit ist. Der **Changelog** und unser Discord-Server sagen, wann.

*Kann ich mit Bankkarte bezahlen?* Nicht im Panel, aber auf den Marktplätzen Digiseller, Plati und FunPay: siehe [Eine Bestellung bezahlen](#tradenode-pay).

*Gibt es einen Testzeitraum oder eine Rückerstattung?* Nein. TradeNode hat keinen Testzeitraum, und Zahlungen werden nicht erstattet.

*Ist es sicher für mein Spielkonto?* Nein, das kann niemand versprechen. Automatisches Handeln ist riskanter als die anderen Funktionen unserer Programme. TradeNode spielt das Konto für dich, und die Nutzungsbedingungen des Spiels schränken automatisiertes Spielen ein. Spielkonten, die von selbst handeln, werden gebannt. Benutze kein Konto, dessen Verlust du dir nicht leisten kannst. Die Entscheidung liegt bei dir.

[Zurück zum Inhalt](#contents)
