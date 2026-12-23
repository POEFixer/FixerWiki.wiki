# POEFixer – Benutzerhandbuch

[Alle Sprachen](Home) · [Trade Bridge](Trade-Bridge-DE) · [Handels-Cookies](Trade-Cookies-DE)

Wähle aus, was du tun möchtest. Du musst nicht das ganze Handbuch lesen.

<a name="contents"></a>

| Ich möchte… | Öffnen |
|---|---|
| POEFixer einrichten | [Schnellstart](#quick-start) |
| Gegenstände finden und kaufen | [Handel](#trade) |
| Bei geschlossenem Spiel handeln | [Packages](#packages) |
| In PoE 2 oder PoE 1 bei ausgeschaltetem PC handeln | [TradeNode](#tradenode) |
| Währung automatisch handeln | [Währungsmarkt](#currency-exchange) |
| Karten, Routen und Belohnungen sehen | [Karten und Overlays](#maps) |
| Fläschchen oder Herstellung einrichten | [Automatisierung](#automation) |
| Plugins für Beute, Preise und mehr hinzufügen | [Plugins](#plugins) |
| Preise, Sprache oder Meldungen ändern | [Einstellungen](#settings) |
| Ein Problem lösen | [Fehlerbehebung](#help) |

Dieses Handbuch gilt für Path of Exile 2; der gehostete Dienst [TradeNode](#tradenode) betreibt auch Konten für Path of Exile 1. Manche Funktionen benötigen eine bestimmte Lizenz. **Fett** gedruckte Namen bezeichnen Schaltflächen oder Bereiche in der Anwendung.

<a name="quick-start"></a>

## Schnellstart

1. Öffne POEFixer und installiere ein angebotenes Update. Solange eines verfügbar ist, ist die Version am rechten Ende der Tab-Leiste eine Update-Schaltfläche.
2. Nach der Anmeldung lädt POEFixer die Spieldaten herunter, die es braucht. Beim ersten Start geschieht das einmal; ein Streifen über den Tabs zeigt den Fortschritt ([Spieldaten](#game-data)).
3. Öffne **Konfiguration → Einstellungen**, um die Programmsprache und die Größe der Oberfläche einzustellen. POEFixer erkennt die Sprache des Spiels selbst ([Programm- und Spielsprache](#languages)).
4. Starte PoE 2 und betrete das Spiel mit deinem Charakter, um Karten, Lebensbalken und andere Anzeigen im Spiel zu nutzen.
5. Drücke **Insert**, um das POEFixer-Menü ein- oder auszublenden, sofern du die Taste nicht geändert hast.
6. Aktiviere die gewünschte Funktion. Beginne mit den Standardeinstellungen und passe nur das an, was du ändern möchtest.

Wähle für den Handel die passende Einrichtung:

| Einrichtung | Was muss geöffnet bleiben? | Anleitung |
|---|---|---|
| Handel über das Spielfenster | POEFixer und das Spiel | [Handel](#trade) |
| Packages | POEFixer; bei Trade Bridge auch der Browser | [Packages](#packages) |
| Gehosteter TradeNode (PoE 2 und PoE 1) | Nichts: Der Dienst kauft weiter, auch wenn du das Panel schließt und den PC ausschaltest | [TradeNode](#tradenode) |

Öffne vor automatischen Käufen **Schnelltasten** und weise eine Taste zum Stoppen des Handels zu. Standardmäßig ist dafür keine Taste festgelegt.

<a name="trade"></a>
<a name="3-trade"></a>
<a name="2-trade"></a>
<a name="2-trade-cookies"></a>
<a name="1-login-trade-browser"></a>

## Handel

Unter **Handel → Einstellungen** gibt es zwei Einstellungen für den Handel:

- **Scanmethode** bestimmt, wie Käufe ausgeführt werden. Wähle **Speicher (User-Mode)** für den Handel mit geöffnetem PoE 2 oder **Pakete (Paket-Snipe)** bei geschlossenem Spiel.
- **Handelsdatenquelle** stellt die Verbindung zur Handelsseite her. **Browser-Erweiterung** verwendet [Trade Bridge](Trade-Bridge-DE). **Integriert (tls-client)** verwendet [Handels-Cookies](Trade-Cookies-DE).

Der optionale **Remote-TLS-Agent** verbindet sich über einen separat eingerichteten Agenten mit der Handelsseite. Er ist nicht der gehostete TradeNode-Dienst.

### Die erste Suche starten

1. Richte [Trade Bridge](Trade-Bridge-DE) oder [Handels-Cookies](Trade-Cookies-DE) ein.
2. Öffne die offizielle [PoE-2-Handelsseite](https://pathofexile2.com/trade) im Browser. Melde dich mit dem Konto an, mit dem du handeln möchtest.
3. Wähle die richtige Liga. Lege Gegenstandsfilter und einen Preis fest, den du bezahlen möchtest, und führe die Suche aus.
4. Kopiere die vollständige Suchadresse aus dem Browser.
5. Öffne in POEFixer **Handel → Links** und klicke auf **+** oberhalb der Suchen. Füge die Adresse ein, gib der Suche einen eindeutigen Namen und klicke auf **URL verfolgen**.
6. Stelle sicher, dass dein Charakter Währung, genug Gold und Platz für Käufe hat.
7. Starte die Suche mit ihrer Wiedergabetaste. Prüfe ihren Status und **Handelsprotokolle**.

Beginne mit einer eng eingegrenzten Suche. Füge weitere hinzu, nachdem du die erste überprüft hast.

![Handel → Links mit einer Suchgruppe und ihren Suchen](https://i.imgur.com/Rpub8NK.png)

### Live Search oder Manual Buy

- **Live Search** überwacht neu eingestellte Angebote, die deiner Suche entsprechen.
- **Manueller Kauf** kauft aus bereits vorhandenen Ergebnissen. Klicke auf den Einkaufswagen neben einer Suche und wähle eine Stückzahl oder **ALLE Gelisteten kaufen**.

Beide Optionen können nach dem Start automatisch kaufen. **ALLE Gelisteten kaufen** kann viele Gegenstände kaufen. Prüfe deshalb zuerst die Suche und die verfügbare Währung.

Mit der Stopptaste hältst du eine Suche an. Jede Gruppe hat eigene Start- und Stopptasten; siehe [Gruppen, Reihenfolge, Export und Import](#trade-groups). Stoppe Live-Suchen vor Manual Buy und lasse Manual Buy abschließen, bevor du wieder Live-Suchen startest.

Öffne die Einstellungen einer Suche, um [Währungsfilter](#currency-filters) und Kaufoptionen anzupassen. Ihre Protokolle zeigen die Ergebnisse dieser Suche; die Zwischenablage-Schaltfläche oberhalb der Suchen öffnet den gemeinsamen Verlauf.

![Handelsprotokolle mit jedem Kaufversuch und seinem Ergebnis](https://i.imgur.com/pF9GILJ.png)

<a name="currency-filters"></a>

### Währungsfilter

Die Zahnrad-Schaltfläche einer Suche öffnet **Suchkonfiguration**. Unter **Gewinnfilter** steht je Währung eine Zeile:

1. Klicke auf **Währung hinzufügen** und wähle die Währung in der Liste der Zeile. Die Liste zeigt jede Währung, in der das Spiel Preise angibt, mit ihrem Symbol. Eine Währung, die bereits eine andere Zeile verwendet, wird nicht angeboten.
2. Lege **Min** und **Max** fest: den niedrigsten und höchsten Preis in dieser Währung, den du zahlst. 0 bedeutet keine Grenze.
3. Hake **Anwenden** an, damit die Zeile gilt. Die Schaltfläche × entfernt die Zeile.

Solange eine Zeile angehakt ist, kauft die Suche nur Gegenstände mit einem Preis in einer angehakten Währung innerhalb des Bereichs dieser Zeile. Ist keine Zeile angehakt, kauft sie zu jedem Preis. Eine Suche hat bis zu 8 Währungszeilen.

![Fenster Suchkonfiguration mit dem Bereich Gewinnfilter](https://i.imgur.com/FVWuORs.png)

<a name="trade-groups"></a>

### Gruppen, Reihenfolge, Export und Import

- Eine Gruppe erstellst du mit der Schaltfläche Ordner mit Plus oberhalb der Suchen. Eine neue Gruppe kommt ans Ende und behält ihren Platz; eine Gruppe ohne Suchen bleibt, bis du sie löschst.
- Ziehe eine Suche am gepunkteten Griff vor ihrem Namen: Lege sie auf einer anderen Suche ab, um sie an deren Stelle zu setzen, oder auf der Kopfzeile einer Gruppe, um sie in diese Gruppe zu verschieben, auch wenn die Gruppe eingeklappt oder leer ist. Um eine Suche aus ihrer Gruppe zu nehmen, lege sie auf der Kopfzeile **Nicht gruppiert** am Ende ab; ist keine Suche ungruppiert, erscheint dort während des Ziehens ein Streifen dafür. Ziehe eine Gruppe am Griff vor ihrer Kopfzeile, um die Reihenfolge der Gruppen zu ändern. Die Reihenfolge wird gespeichert.
- Die Schieberegler-Schaltfläche einer Gruppe (**Gruppeneinstellungen**) benennt sie um, kopiert sie mit **Gruppe exportieren** in die Zwischenablage oder entfernt sie mit **Gruppe und ihre Suchen löschen**: Klicke diese Schaltfläche zweimal; nach dem ersten Klick zeigt sie, wie viele Suchen gelöscht werden. Laufende Suchen der Gruppe werden zuerst gestoppt. Ein Name, den schon eine andere Gruppe hat, wird abgelehnt. In den Einrichtungen **Integriert (tls-client)** und **Remote-TLS-Agent** enthalten die **Gruppeneinstellungen** auch die eigene **POESESSID** der Gruppe; siehe [POESESSID einer Gruppe](Trade-Cookies-DE#group-poesessid). Bei mehreren Remote-TLS-Agenten wählst du in den **Gruppeneinstellungen** auch den **Agent** der Gruppe; siehe [Mehrere Agenten](Trade-Bridge-DE#several-agents). In der Einrichtung **Integriert (tls-client)** wählt **Verbinden über** in den **Gruppeneinstellungen** eine Adresse dieses PCs für die Live-Suchen und Angebotsabrufe der Gruppe (nützlich bei mehreren Netzwerkverbindungen oder einer zweiten IP); Käufe verwenden immer die übliche Verbindung. Fällt diese Adresse weg, stoppen die Suchen der Gruppe und zeigen **Adresse fehlt**, statt eine andere Adresse zu verwenden.
- Die Export-Schaltfläche oberhalb der Suchen (**Alle Gruppen und Suchen exportieren**) kopiert alle Gruppen und Suchen in die Zwischenablage. Die Import-Schaltfläche (**Suchen importieren**) öffnet ein Fenster: Füge dort solchen Text ein (Ctrl+V oder **Aus der Zwischenablage einfügen**), prüfe die Vorschau mit Gruppen, hinzuzufügenden Suchen und übersprungenen Einträgen und klicke dann auf **Importieren**.
- Ein Import ergänzt, was du hast: Eine Gruppe mit demselben Namen erhält die neuen Suchen, neue Gruppen kommen ans Ende, und Suchen, die du schon hast, sowie Adressen, die keine Suchen der PoE-2-Handelsseite sind, werden übersprungen. Importierte Suchen werden nicht gestartet. POESESSID, Laufstatus und Statistiken sind nie Teil des Textes. Das TradeNode-Panel importiert denselben Text, aber nur seine Adressen auf pathofexile2.com (ältere Adressen auf www.pathofexile.com werden ebenfalls angenommen). Das Importfenster nimmt eingefügten Text an: Um eine vom TradeNode-Panel gespeicherte Datei zu übernehmen, öffne sie in einem Texteditor und kopiere ihren Text.
- Klicke mit der rechten Maustaste auf den Namen einer Suche und wähle unter **In die Gruppe verschieben** eine Gruppe, um sie ohne Ziehen zu verschieben.

<a name="auto-stash"></a>

### Käufe automatisch einlagern

Öffne die Auto-Stash-Einstellungen unter **Handel → Einstellungen**.

1. Aktiviere **Auto-Stash**.
2. Wähle unter **Einlagern in** deine eigene Truhe oder die Gildentruhe.
3. Trage die Namen der Zielfächer in der gewünschten Reihenfolge ein.
4. Lege fest, wie voll das Inventar sein soll, bevor Gegenstände eingelagert werden.
5. Markiere Inventarfelder, deren Inhalt bleiben muss. Gegenstände in geschützten Feldern werden nicht eingelagert.
6. Wähle zum Auffüllen von Währung **Währung auffüllen aus**, füge die Quellfächer hinzu und lege die Währungsfelder fest.
7. Wähle, was bei vollen Zielfächern geschieht: stoppen oder ein anderes geeignetes Fach verwenden.

Einlagern und Auffüllen können verschiedene Truhen verwenden. Jede Truhe hat eine eigene Fächerliste. Diese Auswahlmöglichkeiten funktionieren auch in Packages.

Die vier rechten Inventarspalten sind für neue Käufe reserviert. Links kannst du bis zu 40 Felder schützen. Der Füllstand bezieht sich auf den verbleibenden Platz für Käufe.

![Handel → Einstellungen mit Auto-Stash, geschützten Inventarfeldern und dem Auffüllen von Währung](https://i.imgur.com/GdIktzq.png)

Beim Handel über das Spielfenster muss die gewählte Truhe in deinem Versteck erreichbar sein. Stelle bei Nutzung der Gildentruhe auch diese dort auf. Wenn das Einlagern stoppt, prüfe Fachnamen, freien Platz und den Zugang zur Truhe.

<a name="spend-limit"></a>
<a name="4-spend-limit"></a>

### Ausgaben begrenzen

Öffne **Handel → Ausgabelimit**.

Erstelle eine Regel, wähle Währung und Limit und ordne sie den gewünschten Suchen zu. Prüfe vor dem Start den aktuellen Gesamtbetrag der Regel. Setze den Zähler nur zurück, wenn die Zählung neu beginnen soll.

Ein bereits laufender Kauf kann noch abgeschlossen werden, bevor eine Suche an ihrem Limit pausiert. Setze deshalb auch den Preisfilter jeder Suche und plane Spielraum für diesen Kauf ein.

[Zurück zum Inhalt](#contents)

<a name="currency-exchange"></a>

### Handeln auf dem Währungsmarkt

Öffne **Handel → Währungsmarkt**. POEFixer platziert Kauf- und Verkaufsaufträge auf dem Währungsmarkt im Spiel selbst, zwischen Käufen oder eigenständig, holt Erledigtes ab und legt es in die Truhe.

Der Währungsmarkt läuft in Memory und in Packages. In Memory klickt er das echte Marktfenster, darum wartet er, bis der Charakter in einem Versteck steht, das Spiel das aktive Fenster ist und du Maus und Tastatur 10 Sekunden nicht berührt hast, und er weicht jedem Kauf; die Seite sagt, worauf er wartet. Ein Standard-Schlüssel sieht die Seite gesperrt, solange Packages gewählt ist. Der Charakter muss in einem Versteck mit Währungsmarkt-NPC sein.

1. Öffne **Regeln** und drücke **Regel hinzufügen**. Wähle **Verkauf**, **Kauf** oder **Flip**, den Gegenstand, den Gegenwert und die Menge.
2. Lege den Preis fest: **Fester Preis** oder **Prozent vom Markt**. Ein Flip kauft zuerst und verkauft dann das Erhaltene mit deinem Spread.
3. Optional: Begrenze die Menge pro Tag und füge unter **Wann** Zeitfenster mit Tagen und Uhrzeiten hinzu. Ein Fenster kann einen eigenen Preis haben.
4. Die Zeile unter dem Editor zeigt den Auftrag der Regel oder was daran falsch ist. Drücke **Speichern**.
5. Mit **Zusammen mit dem Handel starten** läuft der Markt, solange der Handel läuft und eine Regel aktiv ist. Drücke **Ohne Handel starten**, um ihn allein laufen zu lassen.

**Optionen** enthält die Marktprüfung (standardmäßig alle 5 Minuten), Goldreserve und Tageslimit, freie Plätze, das Abholen und die Liste der Truhe-Tabs. Aufträge nehmen nie Gold unter deine Reserve oder das Handelsminimum plus 50.000. Ein voller Tab löst eine Benachrichtigung aus, und der nächste übernimmt. Bei wenig Platz holt der Markt in mehreren Gängen ab und lässt geschützte Felder in Ruhe.

**Aufträge** zeigt jeden Auftrag mit Erfüllung und einer Schaltfläche zum Schließen oder Abholen. Beim Schließen verfällt die Goldgebühr. **Zeitplan** zeigt die Woche auf einen Blick, **Verlauf** zeigt die Ereignisse mit den Summen für heute und die Woche. Welche Ereignisse dich benachrichtigen, wählst du unter **Konfiguration → Benachrichtigungen**.

[Zurück zum Inhalt](#contents)

<a name="packages"></a>

## Packages: bei geschlossenem Spiel handeln

Packages meldet deinen Charakter über POEFixer an. Du kannst das Spiel schließen, aber **POEFixer muss weiterlaufen**. Bei Trade Bridge muss auch der Browser geöffnet bleiben.

### Anmelden

1. Stoppe aktive Suchen und öffne **Handel → Einstellungen**.
2. Wähle **Pakete (Paket-Snipe)** als Scanmethode.
3. Trage **Konto-E-Mail** und **Passwort** ein. Verwende dasselbe Spielkonto wie auf der Handelsseite.
4. Wähle **Auf diesem Rechner merken**, wenn die Daten für spätere Anmeldungen gespeichert werden sollen.
5. Klicke auf **Anmelden**. Gib bei Aufforderung den per E-Mail erhaltenen Code ein und klicke auf **Senden**.
6. Wähle deinen Charakter mit **Spielen**, falls die Charakterliste erscheint.
7. Warte auf **Charakter online - bereit zum Handeln** und starte dann eine Suche unter **Handel → Links**.

Die Verbindung zur Handelsseite wird weiterhin benötigt. Die Anmeldung bei Packages ersetzt weder [Trade Bridge](Trade-Bridge-DE) noch [Handels-Cookies](Trade-Cookies-DE).

Das Konto kann immer nur eine Spielsitzung verwenden. Bevor du es im normalen Spielclient spielst, stoppe den Handel und trenne Packages mit **Trennen**.

### Den Handel weiterlaufen lassen

- **Automatische Neuverbindung** kann nach einem Verbindungsabbruch erneut anmelden. Eine Aufforderung zum E-Mail-Code oder zur Charakterauswahl musst du weiterhin selbst bearbeiten.
- **Versteck-Instanz erneuern (nach der Anmeldung und stündlich)** (unter **Automatische Neuverbindung**, standardmäßig eingeschaltet): Nach jeder Anmeldung wechselt der Charakter einmal in eine neue Instanz seines eigenen Verstecks, bevor etwas gekauft wird, sodass Käufe von einem Spielserver nahe dem Anmelde-Gateway starten. Danach wechselt er einmal pro Stunde, während er in seinem eigenen Versteck wartet, erneut in eine neue Kopie des Verstecks, bis die Kopie auf einem anderen Spielserver liegt (höchstens 10 Versuche). Die stündliche Erneuerung wartet auf einen ruhigen Moment und schickt den Charakter dafür nie nach Hause. Live-Suchen pausieren und Käufe warten währenddessen einige Sekunden. Ein Charakter, der außerhalb seines Verstecks angemeldet wird, bleibt, wo er ist.
- **Mindestgold** stoppt und trennt Packet Trade, wenn zu wenig Gold vorhanden ist. Fülle das Gold deines Charakters vor der nächsten Anmeldung auf.
- **Waiting for gold balance** bedeutet, dass POEFixer auf den aktuellen Goldbestand wartet. Warte ab; es bedeutet nicht, dass du kein Gold hast.
- **Auto-Stash** und das Auffüllen von Währung funktionieren ohne Spielfenster. Richte sie wie [oben beschrieben](#auto-stash) ein.
- Ist **Auto-Stash** aus, stoppt Packet Trade, wenn im Inventar kein Platz für den zu kaufenden Gegenstand ist. Dieser Gegenstand wird nicht gekauft, und dafür wird keine Währung ausgegeben. POEFixer zeigt die Desktopmeldung **Kein Platz für den Gegenstand: Handel gestoppt**; ist das Ereignis **Handel gestoppt** aktiv, melden es auch Discord oder Telegram. Schaffe im Spiel Platz im Inventar (oder schalte **Auto-Stash** ein) und drücke dann **Fortsetzen** unter **Handel → Links**.
- Wird das Gebiet eines Verkäufers noch nicht unterstützt, kann der Kauf übersprungen werden. Prüfe das Gegenstandsprotokoll und versuche andere Angebote.

„Online“ bedeutet, dass der Charakter verbunden ist. Ob ein Gegenstand tatsächlich gekauft wurde, zeigt das Kaufprotokoll.

<a name="tradenode"></a>

## TradeNode: bei ausgeschaltetem PC handeln

TradeNode kauft auf unseren Servern für dich ein, für Path of Exile 2 und Path of Exile 1 (im Panel und im Folgenden **POE2** und **POE1** genannt). In beiden Spielen laufen Käufe bei weit entfernten Verkäufern über einen regionalen Server in der Nähe des Verkäufers, wo einer verfügbar ist, und sind dadurch sehr schnell ([so funktioniert es](#tradenode-regional)). Du verwaltest alles im Webpanel, in jedem beliebigen Webbrowser. Es gibt nichts zu installieren und keinen Spielclient, der laufen muss: Sobald deine Suchen gestartet sind, kannst du das Panel schließen und den PC ausschalten. Auch POEFixer auf deinem PC muss dafür nicht laufen.

<a name="tradenode-features"></a>

### Was TradeNode macht

- Meldet dein Spielkonto auf unseren Servern an und hält den Charakter online.
- Überwacht deine Live-Suchen von der offiziellen Handelsseite und versucht, jedes neue Angebot zu kaufen, sobald es erscheint: Der Charakter reist zum Verkäufer und kauft den Gegenstand selbstständig.
- Kauft bei weit entfernten Verkäufern über einen regionalen Server in ihrer Nähe, wo einer verfügbar ist, sodass der Kauf den Verkäufer viel früher erreicht ([so funktioniert es](#tradenode-regional)).
- Speichert bis zu 180 Suchen pro Spielkonto in bis zu 100 benannten Gruppen; pro IP-Adresse und pro POESESSID laufen 20 Suchen gleichzeitig, mit [zusätzlichen IPs](#tradenode-ips), die du kaufst, und eigenen POESESSIDs der Gruppen mehr. Eine Gruppe kann ihre eigene POESESSID verwenden, und eine Suche kann einen Währungsfilter haben.
- Räumt Käufe mit **Auto-stash** weg: Gekauftes kommt in die Truhenfächer, die du angibst, in deiner eigenen Truhe oder der Gildentruhe; die Inventarfelder, die du schützt, bleiben unangetastet, und in ihnen wird Währung aufgefüllt.
- Kann mit **Force Teleport** zum Verkäufer gelangen, auch wenn bereits ein anderer Käufer den Gegenstand kauft.
- Funktioniert in beiden Spielen mit den optionalen Diensten, die du in **Billing** kaufst (persönliche Helfer, Super-Helper-Plätze und zusätzliche IPs).
- Stoppt den Handel, wenn das Gold unter dein **Minimum gold** fällt.
- Hält jeden Kaufversuch in **Trade Logs** fest, mit Gegenstand, Preis, Verkäufer, Ergebnis und der Dauer jeder Phase, und bewahrt ihn 15 Tage auf.
- Fasst deine Käufe im gewählten Spiel der letzten 15 Tage in **Purchase statistics** auf der Seite **Overview** zusammen: Gesamtzahlen, wo du kaufst, worüber deine Käufe liefen, deine persönlichen Helfer und Super-Helper-Plätze, was du ausgegeben hast und deine Aktivität nach Tagen.
- Benachrichtigt dich über Käufe, fehlgeschlagene Käufe, Anmeldeabfragen, fehlgeschlagene geplante Anmeldungen und Stopps per Discord, Telegram oder als Pop-up im Panel.
- Meldet das Konto nach einer abgebrochenen Sitzung von selbst wieder an, wenn sein Passwort gespeichert ist.
- Lässt deine gespeicherten Konten eines Spiels zu den täglichen Zeiten, die du festlegst, von selbst abwechseln ([Zeitplan](#tradenode-schedule)).

![Purchase statistics in TradeNode mit Gesamtzahlen und Käufen nach Stadt des Verkäufers](https://i.imgur.com/Ur6KgT3.png)

Jedes Spiel hat sein eigenes Abonnement, und für jedes Spiel kannst du bis zu 10 Spielkonten speichern ([Abonnements](#tradenode-subscriptions)). Ein Abonnement betreibt jeweils ein Spielkonto, aus einem der beiden Spiele; mit einem Abonnement für jedes Spiel laufen ein POE2- und ein POE1-Konto gleichzeitig.

So unterscheiden sich die beiden Spiele:

| Funktion | POE2 | POE1 |
|---|---|---|
| **Game realm** | Jeder Realm, den das Panel auflistet; **Texas (US)** ist als **Best** markiert | **Texas (US)** |
| Gekaufte Gegenstände in deinem Shop einstellen | Ja | Nein |
| Truhenansicht **Show stash** | Ja | Nein |
| Bereich **Currency Exchange** | Ja | Nein |

<a name="tradenode-regional"></a>

### Sehr schnelle Käufe bei weit entfernten Verkäufern

Kaufgeschwindigkeit hat bei TradeNode oberste Priorität. Aufträge auf dem Währungsmarkt und Abfragen von **Show stash** laufen in den Pausen zwischen Käufen, und ein Kauf geht vor.

Einen Gegenstand zu kaufen ist ein kurzer Austausch mit dem Spielserver, auf dem das Versteck des Verkäufers liegt: die Reiseanfrage, das Laden des Verstecks, das Öffnen des Verkäuferfensters und der Kauf. Jeder Schritt wartet auf die Antwort dieses Spielservers. Spielt der Verkäufer auf einem Spielserver auf einem anderen Kontinent, dauert jeder Schritt länger, und ein Käufer, der näher an diesem Server ist, kann zuerst dort sein.

TradeNode übernimmt das für dich, in beiden Spielen. Neben dem eigenen Server deines Kontos betreibt TradeNode regionale Server in anderen Teilen der Welt. Ist der Spielserver des Verkäufers weit entfernt und ein regionaler Server in seiner Nähe frei, kauft TradeNode von dort aus, nahe beim Verkäufer, sodass der Kauf den Verkäufer meist viel früher erreicht. Du musst nichts drücken und nichts auswählen, und es ist in deinem Abonnement enthalten.

- Jeder gemeinsam genutzte regionale Server tätigt in jedem Spiel mehrere Käufe gleichzeitig. Sind alle seine Plätze belegt oder gibt es keinen regionalen Server in der Nähe des Verkäufers, wird auf dem üblichen Weg gekauft, vom eigenen Server deines Kontos aus.
- Bei einem Verkäufer nahe dem eigenen Server deines Kontos wird direkt gekauft. Ein Kauf von einem Spielserver, den TradeNode noch nicht kennt, kann beim ersten Mal direkt erfolgen; TradeNode lernt diesen Server kennen, und spätere Käufe von dort können einen regionalen Server nutzen.
- Ein unterbrochener regionaler Kauf mit ungewissem Ausgang wird nicht automatisch wiederholt, damit derselbe Gegenstand nicht versehentlich zweimal gekauft wird.
- Meldet sich das Konto in seinem Versteck an, wechselt der Charakter meist zuerst in eine neue Kopie dieses Verstecks in dem Realm, bei dem sich das Konto angemeldet hat, sodass Käufe von einem Spielserver nahe diesem Realm starten.

Für die schnellsten Käufe:

- Lass den **Game realm** auf **Texas (US)**, das als **Best** markiert ist. Für einen Realm außerhalb der USA verlangt das Panel eine Bestätigung, weil die Kaufgeschwindigkeit dort deutlich sinkt.

Wie ein Kauf gelaufen ist, siehst du in **Trade Logs**. Jede Zeile zeigt die Stadt des Verkäufers mit ihrer Flagge oder einen Strich, wenn sie nicht bekannt ist. Darunter steht, worüber der Kauf lief: **Helper** (ein gemeinsam genutzter regionaler Server), **Your helper** (dein Helfer), **Your helper slot** (dein Super-Helper-Platz) oder **Node** (der Server, auf dem dein Konto läuft), mit Stadt und Flagge dieses Servers, wenn sie bekannt sind. Ein Strich bedeutet dort, dass der Versuch endete, bevor ein Ort für den Kauf gewählt war. Jede Zeile zeigt die Gesamtzeit; öffne eine Zeile, um unter **Purchase cycle** die Zeit jeder Phase zu sehen. Jede Suche zeigt außerdem ihre durchschnittliche Kaufzeit. Um die Stadt des Helfers und die Stadt des Verkäufers in Kaufnachrichten aufzunehmen, hake **Helper region** und **Purchase region** unter **Notifications → Message contents** an.

**Billing** beginnt mit **Optional services**, danach folgen **Subscription**, **Balance**, **Licence keys**, **Billing history** und **Orders**. **Trade** erinnert dich daran, dass du dort weitere Helfer kaufen kannst, und sein **?** erklärt, was Helfer tun. **Optional services** bietet diese Dienste für POE2- und POE1-Konten in den Tabs **Main Node**, **Service 1**, **Service 2** und **Super Helpers** an und listet die derzeit angebotenen Standorte auf:

- **Service 1** und **Service 2**: ein **Personal helper** in einer Stadt deiner Wahl; diese beiden Tabs verkaufen nichts anderes. Er richtet sich nach den tatsächlichen Zuweisungen deiner Konten und kann bei weit entfernten Verkäufern helfen; in seiner Stadt laufen deine Käufe in beiden Spielen über ihn statt über die gemeinsam genutzten regionalen Server, solange er eingeschaltet ist. Die Leistung schwankt und garantiert keinen Kauf. Seine Laufzeit von 30 Tagen beginnt, sobald er bereit ist. Um einen Helfer zu ersetzen, kaufe in derselben Stadt mit **Replace my helper** einen neuen: Der neue Helfer wird zuerst eingerichtet und geprüft, erst danach wird der alte entfernt. Du zahlst den vollen Preis des neuen Helfers, für die restliche Zeit des alten wird nichts erstattet, und lässt sich der neue Helfer nicht einrichten, bleibt der alte bestehen.
- **Super Helpers** (als **Best speed** markiert): ein bezahlter Platz auf einem schnellen gemeinsam genutzten Helfer in einer Stadt, zusätzlich zu den regionalen Servern in deinem Abonnement, solange Plätze angeboten werden. Er ist gleichermaßen für deine POE2- und POE1-Konten da, beginnt mit der Zahlung und läuft 30 Tage. Ist der gemeinsame Helfer ausgelastet, wird auf dem üblichen Weg gekauft.
- **Main Node**: zusätzliche IPs auf dem gemeinsam genutzten Server. Jede zusätzliche IP gehört dir allein und lässt 20 weitere Suchen gleichzeitig laufen, in einer Suchgruppe, die auch ihre eigene POESESSID hat ([Zusätzliche IPs](#tradenode-ips)).

**Helpers** im Panel-Menü zeigt die persönlichen Helfer und Super-Helper-Plätze, die du hast, und wie weit ihre Einrichtung ist. Sie sind gleichermaßen für deine POE2- und POE1-Konten da, neben den gemeinsam genutzten regionalen Servern, die im Abonnement enthalten sind. Eine zusätzliche IP dient dem Spiel, das du für sie festlegst.

Jeder persönliche Helfer und jeder Super-Helper-Platz hat dort einen Schalter: **Use this helper for my purchases** (bei einem Platz **Use this slot for my purchases**). Nimm den Haken heraus, um diesen Helfer eine Weile nicht zu nutzen: Deine Käufe in seiner Stadt laufen dann so wie ohne ihn, über einen gemeinsam genutzten regionalen Server, wo es einen gibt, und seine bezahlte Laufzeit läuft weiter. Setze den Haken jederzeit wieder; eine Änderung dauert etwa eine Minute. Zum Vergleichen öffne **Trade Logs**: Ein Kauf über deinen Helfer steht dort als **Your helper**, ein Kauf über einen gemeinsam genutzten regionalen Server als **Helper**, und jede Zeile zeigt ihre Zeit.

<a name="tradenode-easy"></a>

### Einfach zu bedienen

- **Nichts zu installieren.** Öffne das Panel in einem beliebigen Webbrowser. TradeNode kauft weiter, während dein PC ausgeschaltet ist.
- **Geführte Anmeldung.** Schickt das Spiel einen Code per E-Mail, fragt das Panel danach; verlangt das Spiel einen Charakter, listet das Panel deine Charaktere zur Auswahl auf.
- **Für dich platziert.** TradeNode wählt den Server, auf dem dein Konto läuft; die Kontokarte zeigt seine Region.
- **Speichert von selbst.** Die Einstellungen in Trade, Auto-stash und (bei POE2) Currency Exchange werden automatisch gespeichert, und Änderungen an Auto-stash gelten, ohne dass du das Konto stoppen und neu starten musst. Nur Hinzufügen, Entfernen und Zurücksetzen warten auf deinen Klick.
- **Live-Panel.** Kontostatus, Suchstatus und Zähler aktualisieren sich, sobald etwas passiert, jeweils mit einem kurzen Grund. **Recent activity** in **Game accounts** listet auf, was passiert ist, mit den Tabs **Session**, **Trade** und **System**.
- **Bring deine Suchen mit.** **Import searches** übernimmt den Text, den **Alle Gruppen und Suchen exportieren** in POEFixer kopiert (POE2-Suchen), oder eine aus dem Panel exportierte Datei.
- **Meldet sich selbst wieder an.** Mit gespeichertem Passwort meldet sich das Konto nach einer abgebrochenen Sitzung von selbst wieder an; **Automatic re-sign-in** auf der Kontokarte legt fest, wie viele Versuche es macht und wie lange es dazwischen wartet.
- **Benachrichtigungen.** Discord, Telegram oder ein Pop-up im Panel, mit den Nachrichtenzeilen deiner Wahl und einer **Purchase summary** alle paar Stunden.
- **Sieh, was sich geändert hat.** **Changelog**, der letzte Punkt im Menü des Panels, listet auf, was sich am Dienst geändert hat. TradeNode-Updates werden außerdem im Changelog-Kanal unseres Discord-Servers veröffentlicht.
- **Spiel selbst, wann du willst.** Drücke **Stop & release**, um das Spielkonto zu übernehmen; deine Live-Suchen warten als **Paused**. Drücke **Start**, wenn du fertig bist: Hat TradeNode das Konto innerhalb von 10 Minuten wieder im Spiel, laufen sie weiter; sonst werden sie ausgeschaltet, und du startest sie erneut.
- **Beide Spiele.** Mit einem Abonnement für jedes Spiel laufen ein POE2- und ein POE1-Konto gleichzeitig. Mit einem einzelnen Abonnement drücke **Stop & release**, wähle unter **TradeNode game** das andere Spiel und drücke **Start**; das Abonnement wechselt von selbst mit.

### Ein Konto einrichten

1. Öffne im Panel **Billing**. Drücke unter **Subscription** in der Zeile deines Spiels **Buy 30 days for POE2** oder **Buy 30 days for POE1**, oder löse unter **Redeem a voucher** einen Gutschein ein ([so geht es](#tradenode-subscriptions)). Hast du dein Guthaben (**Balance**) aufgeladen und deckt es den Preis, kannst du stattdessen in derselben Zeile **Pay … from balance** drücken.
2. Drücke auf der Seite **Overview** unter **TradeNode game** auf **POE2** oder **POE1**. Das Abzeichen neben dem Seitentitel zeigt das gewählte Spiel; **Game accounts** und **Trade** zeigen dann das Konto dieses Spiels.
3. Öffne **Game accounts**. Trage unter **Add a game account** einen **Name**, die **Game account email** und das **Game account password** ein.
4. Wähle den **Game realm**, das Anmelde-Gateway des Spiels; der Server, auf dem dein Konto läuft, wird dir zugewiesen. Bei POE2 ist **Texas (US)** als **Best** markiert; ein Realm außerhalb der USA verlangt eine Bestätigung, weil die Kaufgeschwindigkeit dort deutlich sinkt. Bei POE1 gibt es nur den Realm **Texas (US)**.
5. Lass unterhalb von **Add account** das Häkchen bei **Save this password so the account can sign itself back in** gesetzt. Ohne es gibst du das Passwort bei jedem **Start** ein und immer dann, wenn das Konto abgemeldet wurde (nach einem Neustart auf unserer Seite, einem Absturz oder einer verlorenen Sitzung).
6. Drücke **Add account**. Es startet nichts, bevor du **Start** drückst.
7. Drücke **Start**. Zeigt das Konto **Code needed**, gib den per E-Mail erhaltenen Code in **Sign-in code** ein und drücke **Send the code**. Zeigt es **Character needed**, drücke auf den Charakter, mit dem gespielt werden soll. Zeigt es **Password needed**, gib das Passwort ein und drücke **Sign in**. Warte auf **Online**.
8. Öffne **Trade**. Der Bereich des Kontos öffnet sich von selbst; ist er eingeklappt, klicke auf den Namen des Kontos. Füge die **POESESSID** dieses Kontos in ihr Feld in der Kopfzeile ein und klicke dann außerhalb des Felds, um zu speichern. Siehe [Kopieranleitung](Trade-Cookies-DE#copy).
9. Lies bei POE2 die Einrichtungs-Checkliste auf der Seite **Overview**, bevor du Suchen hinzufügst. Prüfe bei POE1, dass jede Suche eng eingegrenzt ist und das Spielkonto nirgendwo sonst handelt.
10. Drücke die Schaltfläche Lupe mit Plus (**Add a search**) und füge die Adresse einer Live-Suche aus der richtigen Liga ein: eine Suche der PoE-2-Handelsseite für ein POE2-Konto, eine Suche der PoE-1-Handelsseite für ein POE1-Konto. Lange Adressen von Suchen mit vielen Filtern werden angenommen; meldet das Panel, dass eine zu lang ist, entferne auf der Handelsseite einige Filter und füge die neue Adresse ein. Beginne mit einer Suche und öffne dann **Trade Logs** mit der Dokument-Schaltfläche (**Trade log of this account**).

TradeNode hat keine Ausgabengrenze: Setze auf der Handelsseite enge Währungs- und Preisfilter.

**Start** bleibt ausgegraut, solange das Abonnement nicht aktiv ist, und die Karte nennt den Grund. Um später einen anderen Charakter zu wählen, drücke beim laufenden Konto **Choose a different character next time**; beim nächsten Start wird erneut gefragt.

<a name="tradenode-subscriptions"></a>

### Abonnements für POE2 und POE1

Jedes Spiel hat sein eigenes Abonnement. In **Billing** hat die Karte **Subscription** eine Zeile für **POE2** und eine für **POE1**, jede mit eigenem Enddatum, **Buy 30 days for …** oder **Renew … for 30 days**, **Pay … from balance** und **Renew … automatically from my balance**.

- Mit einem Abonnement für jedes Spiel laufen ein POE2- und ein POE1-Spielkonto gleichzeitig.
- Ein einzelnes Abonnement dient beiden Spielen, aber jeweils nur einem. Startest du ein Konto des anderen Spiels, nachdem das laufende gestoppt ist, wechselt das Abonnement zu diesem Spiel (siehe „Zwischen POE2 und POE1 wechseln“ unten); **Billing** zeigt es danach in der Zeile dieses Spiels.

Ein Abonnement gibt dir einen Platz auf unserem Server, für eines der beiden Spiele. Ein zweites Abonnement für das andere Spiel lässt beide Spiele gleichzeitig laufen: Es braucht keinen zweiten Platz und bringt eine eigene IP-Adresse mit ([Zusätzliche IPs](#tradenode-ips)). Sind alle Plätze auf dem Server belegt, kann ein neuer Kunde trotzdem ein Abonnement starten, zu einem höheren Preis für die ersten 30 Tage; danach kostet die Verlängerung den üblichen Preis. Gutschein-Schlüssel, die gekauft werden, während alle Plätze belegt sind, kosten ebenfalls diesen höheren Preis, und jeder davon kann ein neues Abonnement starten. Ein Schlüssel zum üblichen Preis kann ein laufendes Abonnement verlängern, aber kein neues starten, solange alle Plätze belegt sind: Ein abgelehnter Schlüssel wird nicht verbraucht, du kannst ihn also behalten und später einlösen. Solange du ein Abonnement hast, kannst du es jederzeit zum üblichen Preis verlängern, und das zweite kannst du hinzufügen, solange dafür eine IP-Adresse frei ist. **Billing** zeigt dir den Preis vor der Zahlung und sagt dir, wenn ein Abonnement nicht gestartet werden kann.

So löst du einen Gutschein ein:

1. Füge den Schlüssel unter **Redeem a voucher** in **Voucher key** ein und drücke **Redeem voucher**.
2. Drücke unter **Which game is this voucher for?** die Schaltfläche des Spiels. Jede Schaltfläche sagt, was sie bewirkt, zum Beispiel **Extend POE2 until …** oder **Activate POE1**. Mehr wird nicht gefragt; **Cancel** führt zurück zum Schlüssel.

Eine ausstehende Abonnement-Gutschrift (**Apply (+30 days)**) fragt auf dieselbe Weise nach ihrem Spiel.

Zum Verlängern drücke in der Zeile des Spiels **Renew POE2 for 30 days** oder **Renew POE1 for 30 days** oder löse einen Gutschein für dieses Spiel ein: Jedes Mal kommen 30 Tage hinzu, auch wenn das Abonnement bereits abgelaufen ist. Hake **Renew POE2 automatically from my balance** an (oder denselben Schalter in der Zeile POE1), um dieses Abonnement 24 Stunden vor seinem Ablauf aus deinem Guthaben zu verlängern; ein bereits abgelaufenes Abonnement wird nur von Hand verlängert.

Wenn der Support ein Abonnement einfriert, zeigen seine Zeile in **Billing** und das Spielkonto an, dass es vom Support eingefroren ist. Solange es eingefroren ist, bleibt das Spielkonto gestoppt und lässt sich nicht starten. Deine verbleibenden Tage bleiben erhalten und laufen wieder, sobald der Support es auftaut. Ein eingefrorenes Abonnement kannst du trotzdem verlängern; die 30 Tage kommen zu den erhaltenen Tagen hinzu.

### Zwischen POE2 und POE1 wechseln

Mit einem Abonnement für jedes Spiel gibt es nichts zu wechseln: Das Konto jedes Spiels läuft für sich. Ein einzelnes Abonnement betreibt jeweils ein Spielkonto; so wechselst du es zum anderen Spiel:

1. Drücke beim laufenden Konto **Stop & release** und warte, bis es **Stopped** zeigt.
2. Wähle auf der Seite **Overview** unter **TradeNode game** das andere Spiel. Das Panel lädt für dieses Spiel neu.
3. Öffne **Game accounts** und drücke **Start** bei einem Konto dieses Spiels; hast du für dieses Spiel noch keines, füge zuerst eines hinzu, wie oben unter „Ein Konto einrichten“ beschrieben. Das Abonnement wechselt von selbst zu diesem Spiel. Meldet das Panel, dass dein anderes Spielkonto seine letzte Arbeit abschließt, drücke einige Sekunden später erneut **Start**.

<a name="tradenode-accounts"></a>

### Mehrere Spielkonten

Für jedes Spiel kannst du bis zu 10 Spielkonten speichern. Von den Konten eines Spiels läuft jeweils eines.

- Um ein weiteres Konto hinzuzufügen, fülle in **Game accounts** erneut **Add a game account** aus; die Karte bleibt sichtbar, solange du weitere hinzufügen kannst, und zeigt, wie viele gespeichert sind.
- Ab zwei Konten zeigt **Game accounts** sie als Kacheln; drücke eine, um ihre Karte zu öffnen. **Runs now** markiert das laufende.
- Um ein anderes Konto desselben Spiels laufen zu lassen, drücke beim laufenden **Stop & release**, warte, bis es **Stopped** zeigt, und drücke dann beim anderen **Start** – oder überlasse das dem [Zeitplan](#tradenode-schedule).
- Melde jedes neue Konto einmal von Hand an: Drücke **Start** und gib den Code ein, den das Spiel an dieses Konto mailt. Erst danach kann ein Zeitplan es selbst anmelden.
- Um ein Konto zu ersetzen, drücke dort **Stop & release** und lösche es dann mit **Delete**. Ein Konto, das du nach einer Löschung hinzufügst, beginnt mit einer Kopie der Einstellungen des gelöschten und mit dessen Live-Suchen, die ausgeschaltet sind: Prüfe ihre Liga, entferne die, die du nicht mehr brauchst, und starte dann die, die du behältst.

<a name="tradenode-schedule"></a>

### Zeitplan: Konten wechseln sich von selbst ab

Die Karte **Schedule** in **Game accounts** meldet deine Konten des gewählten Spiels jeden Tag zu den Zeiten, die du festlegst, von selbst an und stoppt sie. Die Zeiten gelten in der Zeitzone deines Browsers; die Karte nennt sie.

1. Wähle den **Mode**: **Off** (nichts wird für dich gestartet oder gestoppt), **Manual** oder **Auto**.
2. In **Manual** hat jedes Konto eigene Fenster: Drücke **Add a window** und wähle **From** und **To**. Ein Fenster dauert mindestens 30 Minuten, ein Konto hat bis zu 6, und ein Fenster darf über Mitternacht gehen (es endet dann am nächsten Tag). Zeiten, die das Fenster eines anderen Kontos belegt, sind als belegt markiert. Der Rest des Tages ist freie Zeit, in der nichts gestartet wird.
3. In **Auto** wird der Tag ab 00:00 gleichmäßig auf die Konten verteilt, in ihrer Reihenfolge. Ändere die Reihenfolge mit den Pfeilen; entferne den Haken bei **Takes part**, um ein Konto auszulassen.
4. Drücke **Save schedule**. Eine gespeicherte Änderung wirkt innerhalb einer Minute.

So läuft es ab:

- Beginnt ein Fenster, stoppt der Dienst das Konto, dessen Fenster geendet hat, und startet dann das Konto des neuen Fensters.
- Mit einem einzelnen Abonnement dürfen sich deine Fenster für POE1 und POE2 nicht überschneiden, und ein Zeitplan in **Auto** belegt den ganzen Tag. Mit einem Abonnement für jedes Spiel dürfen sie sich überschneiden.
- Kann sich ein Konto zu seiner Zeit nicht anmelden, wirst du benachrichtigt (**Scheduled sign-in failed** in **Notifications**), in diesem Fenster startet nichts anderes mehr, und das nächste Konto startet zu seiner eigenen Zeit. Fragt das Spiel nach dem per E-Mail gesendeten Code, einem Charakter oder dem Passwort, wirst du ebenfalls benachrichtigt; antworte auf der Karte des Kontos, bevor sein Fenster endet.
- Ein **Stop & release**, das du drückst, gilt bis zum Beginn des nächsten Fensters. Während ein Fenster läuft, lässt sich kein anderes Konto dieses Spiels von Hand starten; ein Konto, das du in freier Zeit von Hand startest, läuft bis zum nächsten Fenster.
- Ein Zeitplan meldet nur ein Konto an, das als **Ready** markiert ist. Bei einem Konto mit **Sign in once first** speichere sein Passwort, drücke von Hand **Start**, gib den per E-Mail gesendeten Code ein, wähle seinen Charakter, warte auf **Online** und stoppe es; die Karte zeigt, welche Schritte noch fehlen.

### Suchen und Gruppen

Einstellungen werden automatisch gespeichert. Mit der Schaltfläche Ordner mit Plus (**Add a group**) ordnest du Suchen in Gruppen. Jedes Spielkonto speichert bis zu 180 Suchen in bis zu 100 Gruppen, und pro IP-Adresse und pro POESESSID laufen 20 Suchen gleichzeitig; der Zähler **▶ n/20** in der Kopfzeile einer Gruppe zeigt, wie viele Suchen auf ihrer IP-Adresse laufen, und ergänzt **POESESSID n/20**, wenn auf der POESESSID der Gruppe mehr laufen.

Der Stift (**Edit this search**) enthält **Enable currency filter**, die Adresse, eine **Description**, die nur du siehst, die **Group** und die Wahl, ob du über Käufe dieser Suche benachrichtigt wirst. Der Währungsfilter nimmt bis zu 8 Währungen auf, jede mit **Min** und **Max**; hake **Apply** an, damit eine Zeile gilt. Ein Angebot mit einem Preis in einer Währung ohne angehakte Zeile wird nicht gekauft; 0 bedeutet keine Grenze, und beide Grenzen gehören zum Bereich. Der Währungsfilter ist ein zusätzlicher Filter, kein Ersatz für die Filter der Handelsseite: Lege deine Währungs- und Preisgrenzen zuerst auf der Handelsseite fest. Wenn du ihn einschaltest, warnt das Panel, dass es die Angebote der Suche trotzdem empfängt und abruft, sodass zu viele Angebote Rate-Limits auslösen können; drücke **I understand**, um fortzufahren.

Ziehe eine Suche oder eine Gruppe an ihrem Griff, um sie umzusortieren, oder lege eine Suche auf der Kopfzeile einer anderen Gruppe ab, um sie dorthin zu verschieben; ein fokussierter Griff lässt sich auch mit den Pfeiltasten nach oben und unten bewegen. Lege eine Suche auf **Ungrouped** ab, um sie aus ihrer Gruppe zu nehmen; ist keine Suche ungruppiert, erscheint dafür während des Ziehens am Ende ein Streifen. Die Reihenfolge wird gespeichert. Das Zahnrad einer Gruppe (**Group settings**) enthält ihren Namen, ihre eigene POESESSID (**POESESSID for this group**: Live-Suchen und Angebotsabrufe der Gruppe verwenden sie; bis zu 10 Gruppen; ohne POESESSID des Kontos können nur Gruppen mit einer eigenen laufen), **Export group** und **Delete group and its searches**; das Löschen fragt noch einmal nach, nennt die Zahl der Suchen und dass laufende gestoppt werden, und **Keep it** bricht ab. Ein grauer Schlüssel in der Kopfzeile einer Gruppe kennzeichnet ihre eigene POESESSID; ein roter bedeutet, dass die Handelsseite sie abgelehnt hat: Die Suchen dieser Gruppe wurden gestoppt, also füge eine frische ein und starte die Gruppe erneut. Siehe [POESESSID einer Gruppe](Trade-Cookies-DE#group-poesessid). **Export group** und die Schaltfläche mit dem Pfeil nach unten (**Export all groups and searches**) speichern eine Datei, die du auf jedem Konto importieren oder deren Text du in den Import von POEFixer einfügen kannst; die Schaltfläche mit dem Pfeil nach oben (**Import searches**) fügt Suchen aus einer solchen Datei oder aus eingefügtem Text hinzu. Suchen, die das Konto schon hat, und Adressen des anderen Spiels werden übersprungen, importierte Suchen bleiben gestoppt, und ein Import, der über 180 Suchen oder 100 Gruppen hinausginge, wird abgelehnt. Die POESESSID ist nie Teil des Exports.

Die Schaltflächen in **Trade** sind Symbole; fahre mit der Maus darüber, um ihren Namen zu sehen. Die Play-Schaltfläche neben dem Konto oder einer Gruppe (**Start every search of this account** / **Start every search in this group**) startet alle Suchen darin; solange eine davon läuft, wird sie zur Stopp-Schaltfläche, die sie anhält. Jede Suchzeile hat Start/Stopp, einen Stift (**Edit this search**), ein Dokument (**Log for this search**) und einen Papierkorb (**Remove this search**). Das Zahnrad einer Gruppe öffnet ihre Einstellungen. Der Papierkorb bei den Zählern (**Clear these totals** / **Clear this search’s counters**) setzt sie zurück; klicke zum Bestätigen zweimal.

In beiden Spielen:

- **Mehr laufende Suchen.** Gib der Gruppe in **Group settings** unter **Group IP** eine [zusätzliche IP](#tradenode-ips) (**Auto** weist eine verfügbare zu) und ihre eigene POESESSID: Die POESESSID des Kontos führt für Ungrouped und jede Gruppe ohne eigene POESESSID zusammen höchstens 20 Suchen aus, egal über welche IP.
- **Force Teleport** in den Handelseinstellungen des Kontos bittet das Spiel, den Charakter zum Verkäufer zu bringen, auch wenn bereits ein anderer Käufer den Gegenstand kauft.

Nur bei POE2:

- **Angebot im Shop.** **List the bought item in my shop** (in **Edit this search**) oder **Shop listing for this group** (in **Group settings**) stellt Gekauftes zu deinem Preis in die Shop-Fächer, die du angibst (bis zu 10): Nach dem Kauf geht der Charakter nach Hause, öffnet Anges Shop und stellt den Gegenstand ein. Ange muss in deinem Versteck sein. Sind alle Shop-Fächer voll oder schlägt das Einstellen fehl, kommt der Gegenstand in deine Truhe.
- Hake **Show stash** in der Kopfzeile des Kontos an, um ein Fenster mit deinen Tabs **Stash**, **Guild** und **Sale** zu öffnen; wähle einen Tab, um zu sehen, was darin liegt, während der Charakter untätig in seinem Versteck steht.

<a name="tradenode-ips"></a>

### Zusätzliche IPs

Jedes Abonnement hat seine eigene IP, die kein anderer Kunde nutzt: Die Suchen deines laufenden Kontos verwenden sie, 20 gleichzeitig. Kostenlos wird keine IP vergeben: Eine eigene IP bekommt eine Suchgruppe nur aus einer zusätzlichen IP, die du kaufst.

1. Öffne **Game accounts** und drücke unter **Additional IPs** auf **Buy an IP**; bezahlt wird aus deinem Guthaben. Mit einem Abonnement für jedes Spiel drückst du **Buy an IP for POE2** oder **Buy an IP for POE1**: Die IP gehört dann diesem Spiel. Meist ist sie innerhalb weniger Minuten bereit, und ab dann läuft ihre Laufzeit. **Billing** verkauft dieselben IPs im Tab **Main Node** unter **Optional services**.
2. Eine Suchgruppe, deren **Group IP** (in **Group settings**) auf **Auto** steht, nimmt sie von selbst, sobald sie bereit ist; um sie einer bestimmten Gruppe zu geben, wähle sie dort (**IP 1**, **IP 2** …). Gib dieser Gruppe auch ihre eigene POESESSID: Mit jeder POESESSID laufen 20 Suchen gleichzeitig. **Free IPs** in der Kopfzeile des Kontos zeigt, wie viele IPs eine Gruppe noch nehmen kann.

In der Liste deiner IPs legt **Game** fest, welchem Spiel eine IP dient; du kannst das jederzeit ändern:

- **POE2** oder **POE1**: Alle 20 Suchen der IP dienen diesem Spiel.
- **Split**: Gib an, wie viele Suchen jedem Spiel dienen (je 1 bis 19, zusammen höchstens 20), und drücke **Save**. Vor dem Speichern sagt das Panel, welche Suchen eine Änderung stoppt.
- Mit einem einzelnen Abonnement dient jede zusätzliche IP dem Spiel, zu dem das Abonnement gewechselt ist; das hier gewählte Spiel gilt, sobald du ein Abonnement für jedes Spiel hast.

**Auto-renew** bezahlt die nächste Laufzeit 24 Stunden vor dem Ende der IP aus deinem Guthaben; **Renew** bezahlt sofort eine weitere Laufzeit. Eine abgelaufene IP funktioniert noch eine kurze Kulanzzeit weiter. **Cancel** entfernt sie sofort, ohne Erstattung. Eine zusätzliche IP funktioniert auf dem **Main Node**, dem gemeinsam genutzten Server.

### Auto-stash und Gold

Richte das im Block **Auto-stash** des Kontos in **Trade** ein, von oben nach unten:

1. Hake **Deposit the backpack into the stash after buying** an.
2. Lege **Deposit when the backpack is over** fest.
3. Klicke unter **Protected inventory slots** auf ein Feld, um es und die Felder davor zu schützen. Bis zu 48 Felder lassen sich schützen; zwölf Felder unten rechts bleiben für gekaufte Gegenstände frei. Klicke mit der rechten Maustaste auf ein geschütztes Feld, um ihm eine Währung und ihre Auffüllmenge zuzuweisen: Gelb bedeutet, dass es auf diese Währung wartet, Grün bestätigt, dass sie in diesem Feld liegt. Auf einem Telefon oder Tablet hältst du stattdessen den Finger auf dem geschützten Feld.
4. Lege **Minimum gold** fest: Unter diesem Betrag stoppt der Handel. Der Block zeigt auch das Gold des Kontos.
5. Hast du eine Währung zugewiesen, gib unter **Refill currency from these tabs** die Fächer an, aus denen sie aufgefüllt wird.
6. Gib unter **Deposit into these stash tabs** die Fächer an, in die eingelagert wird.
7. Wähle unter **When the target tabs are full** zwischen **Stop and tell me** und **Use any tab with room**.

In beiden Spielen wählst du unter **Deposit into** und **Refill protected cells from** zwischen **Your own stash** und **The guild stash** und gibst die Fächer an, die verwendet werden. Bei POE1 wird Währung aus einem Währungsfach der Gildentruhe aufgefüllt, aus dem dein Gildenrang entnehmen darf; lässt sich die Gildentruhe nicht verwenden (keine Gilde, oder dein Rang darf nichts einlagern oder entnehmen), stoppt der Handel mit einer Meldung, die den Grund nennt, und es kommt stattdessen nichts in deine eigene Truhe. In beiden Spielen geht der Charakter nach jedem Kauf nach Hause. Bei POE1 gib mindestens ein Fach zum Einlagern an (oder wähle **Use any tab with room**) und, bevor du eine Währung zuweist, die Fächer, aus denen sie aufgefüllt wird. Änderungen gelten, ohne dass du das Konto stoppen und neu starten musst (**When changes apply**).

Halte genug Währung und Gold für die aktivierten Suchen bereit. Ist **Auto-stash** aus, stoppt der Handel, wenn im Inventar kein Platz für den zu kaufenden Gegenstand ist; schaffe im Spiel Platz und drücke dann **Resume**, oder schalte **Auto-stash** ein (das Speichern der Änderung setzt den Handel fort). Andere Stopps beim Einlagern zeigen ebenfalls ein Banner mit den nötigen Schritten und einer Schaltfläche **Resume**.

### Das Konto selbst spielen

Nach der Einrichtung kannst du das Panel schließen. Wähle zuerst **Stop & release**, wenn du dasselbe Konto selbst im Spiel verwenden möchtest. Deine Live-Suchen bleiben dann verbunden und zeigen **Paused**; sie laufen sofort weiter, wenn du **Start** drückst und der Dienst das Konto wieder im Spiel hat. Dasselbe geschieht, während der Dienst das Konto nach einer abgebrochenen Spielsitzung von selbst wieder anmeldet. Hat der Dienst das Konto nicht innerhalb von 10 Minuten wieder im Spiel, werden die Suchen ausgeschaltet und du erhältst eine Benachrichtigung **Searches stopped**; starte sie danach selbst wieder. Ist ein [Zeitplan](#tradenode-schedule) eingeschaltet, gilt dein **Stop & release** bis zum Beginn des nächsten Fensters.

Meldet das Panel, dass das Konto auf Zuweisung wartet oder nicht bereit ist, folge der Meldung oder kontaktiere den Support. Der Handelsserver wird dir zugewiesen.

<a name="maps"></a>

## Karten und Overlays

Diese Funktionen benötigen ein laufendes PoE 2. Aktiviere nur die Informationen, die du sehen möchtest.

<a name="radar"></a>
<a name="7-radar-poe-2"></a>

### Karten-Overlay: Dinge auf der Karte finden

1. Öffne **Radar** und aktiviere es.
2. Wähle die Monster, Truhen, Ausgänge und anderen Objekte, die angezeigt werden sollen.
3. Passe Symbolgrößen, Beschriftungen und Farben an.
4. Verwende **Objekte**, um ein Objekt zu finden oder eine Route dorthin hinzuzufügen.

![Karten-Overlay im Spiel mit Routen, begehbarer Fläche und Objekten](https://i.imgur.com/fts7rV9.jpeg)

Du kannst begehbare Wege anzeigen und Objektfilter speichern. Füge auf der Karte ein Raumziel hinzu, wenn du zu einem Raum statt zu einem einzelnen Objekt geführt werden möchtest.

![Radar → Objekte mit Einstellungen für Wegfindung, interessante Orte und Objektfilter](https://i.imgur.com/StyMbBp.png)

Unter **Symbolverwaltung → Liga-Mechaniken** wählen Sie, was das Radar auf Endgame-Karten markiert: Supplies, Ritual, Breach, Monolith und Waygate. Das Zahnrad einer Zeile öffnet ihre Einstellungen: ob sie angezeigt wird, den Pfad dorthin und die Pfadfarbe. Eine geöffnete Supplies-Truhe und ein geschlossener Breach verschwinden von der Karte. Ein abgeschlossenes Ritual, ein Monolith oder ein Waygate behält ein inaktives Symbol und verliert den Pfad.

Manche Monster verbergen sich unter der Erde, bis Sie sich nähern. Das Radar zeigt auch ihre Symbole. Wenn Sie einen Monstertyp erst sehen möchten, nachdem er herausgekommen ist, öffnen Sie das Zahnrad dieses Typs unter **Symbolverwaltung → Basis-Symbole** und deaktivieren Sie **Unter der Erde verborgene Monster anzeigen**. Die Symbolgröße des Typs gilt weiterhin: 0 blendet ihn aus.

Wähle unter **Azmeri-Irrlichter** die gewünschten Irrlichtmarkierungen. Die Wildwood-Optionen können verbleibendes Licht, lichtauffüllende Irrlichter, Lichtbomben und Wege zu diesen Hilfen anzeigen. Öffne das POEFixer-Menü und ziehe die Lichtanzeige, um sie zu verschieben. Über ihr Zahnrad kannst du sie auch fixieren oder aus dem Spiel nehmen ([Informationsfenster anordnen](#info-windows)).

<a name="expedition"></a>

### Expedition: Sprengladungen planen und Belohnungen vergleichen

Öffne **Radar → Grand Expedition**.

- Unter **Planereinstellungen** wählst du Prioritäten und Dinge, die vermieden werden sollen. Prüfe die vorgeschlagene Route, bevor du Sprengladungen platzierst.
- **Belohnungen** listet entdeckte Belohnungen und ihren geschätzten Wert auf. Wähle die aktuelle Begegnung oder alle entdeckten Belohnungen.
- Ein eigenes Belohnungsfenster ist optional. Nutze es, wenn du die Liste neben dem Spiel statt im Menü sehen möchtest.

![Expedition-Planer im Spiel mit nummerierten Sprengladungen und Runen-Overlay](https://i.imgur.com/lpN8hA7.jpeg)

Der Gesamtwert zählt pro Monolith eine gewählte oder die beste verfügbare Belohnung, nicht alle möglichen Alternativen zusammen. Ein unbekannter Preis bedeutet nicht, dass eine Belohnung wertlos ist. Früher gesehene Einträge können beim Entfernen weiterhin aufgelistet bleiben.

Auf normalen Karten bestimmt **Zielradius auf normalen Karten**, wie weit der Planer nach Zielen sucht. Erhöhe den Wert, wenn eigene Ziele fehlen; verringere ihn, wenn die Route eine benachbarte Expedition einbezieht. Grand Expeditions werden dadurch nicht verändert.

**Runengewichte** legen fest, was jede Rune auf dem Remnant wert ist, das sie hinzufügt. **Übertragungsgewichte** legen fest, was eine leuchtende Rune auf jedem späteren Remnant wert ist, zu dem die Kette sie mitnimmt. Gib einer Rune ein hohes Übertragungsgewicht, und der Planer setzt ihr Remnant früh in die Kette, sodass die Rune jedes Remnant danach verstärkt. Eine Rune ohne eigenes Übertragungsgewicht folgt ihrem Runengewicht, und ihr Regler ist abgedunkelt; mit einem Rechtsklick auf den Regler folgt sie wieder.

![Radar → Grand Expedition → Planereinstellungen](https://i.imgur.com/QV1C1lX.png)

**Warte auf die Sprengladungsanzahl der Expedition** bedeutet, dass der Planer auf Spieldaten wartet. Nutze die Route erst, wenn die Begegnung bereit ist.

Eine Sprengladung, die du auf den markierten Punkt setzt, löst keine neue Berechnung aus: Die Route geht einfach zum nächsten Punkt weiter. Neu berechnet wird die Route, wenn du eine Sprengladung abseits davon platzierst oder eine Platzierung rückgängig machst (sie wird ausgeblendet, bis die neue Route fertig ist), und wenn unterwegs neue Ziele in Sicht kommen. Dann zeigt das Runenfenster **Plan veraltet**, danach **Route wird berechnet...**, und die alte Route bleibt sichtbar, bis die neue sie ersetzt.

<a name="atlas"></a>
<a name="11-atlas"></a>

### Atlas: die nächste Karte wählen

Aktiviere **Atlas-Overlay** und öffne dann den Weltatlas an der Kartenvorrichtung. Das Overlay funktioniert auch innerhalb einer Karte, während der Große Spiegel des Deliriums eine Karte auswählt.

![Atlas-Overlay auf dem Weltatlas](https://i.imgur.com/6yS0rVn.jpeg)

Gib unter **Suche** einen Kartennamen, einen Inhalt wie Breach oder einen Modifikator ein; trenne mehrere durch Kommas. Jeder Treffer erhält eine Linie von der Bildschirmmitte, und Treffer außerhalb des Bildschirms werden an dessen Rand angeheftet.

- Wähle **Route durch Karten**, um den Weg durch den aufgedeckten Atlas zu sehen. Die Zahl neben dem Ziel gibt an, wie viele Karten du abschließen musst, bevor es verfügbar wird.
- **Entfernungslimit** ignoriert Treffer in weit entfernten Regionen.
- Setze einen Begriff in Anführungszeichen, um nur genau diesen Namen zu finden, auch in Groß- und Kleinschreibung: `"Headhunter"` findet die Belohnung Headhunter eines Spielerverstecks, aber nicht den Modifikator Headhunters. Ohne Anführungszeichen passt jeder Teil eines Namens, unabhängig von Groß- und Kleinschreibung.
- **Auch in Karteneigenschaften suchen** findet Inhalte und Modifikatoren, etwa mit der englischen Suchanfrage `All Verisium Remnants` oder `Area contains +3 Verisium Remnants`. Die Option findet außerdem ein Spielerversteck über dessen Belohnung, zum Beispiel `Divine Orb`, in der Sprache des Spiels oder auf Englisch; die Belohnung steht als Beschriftung über der Kachel dieses Verstecks, und ihr Tooltip nennt die englische Belohnung, wenn das Spiel sie in einer anderen Sprache schreibt. Außerdem findet sie einen Rekrutierungsaußenposten über die Truppen, die er anbietet, zum Beispiel `Stachelbewehrter Totenbeschwörer`, in der Sprache des Spiels oder auf Englisch. Die Truppen stehen als Beschriftung über der Kachel des Außenpostens; solange sie zum Anheuern bereitstehen, beginnt die Beschriftung mit ihrer Anzahl, zum Beispiel `27x Gebändigter Behemoth`, und Veteranen- und Elite-Truppen tragen ihren Rang hinter dem Namen. Solange ein Außenposten nicht betreten werden kann, verrät das Spiel nicht, wie viele Truppen er hat, und die Beschriftung zeigt keine Zahl. Ein Außenposten, bei dem das Spiel 0 Truppen anzeigt, wird über sie nicht gefunden, und seine Beschriftung beginnt mit `0x`: Seine Truppen wurden alle angeheuert, oder ein Turm mit einer einzigartigen Tafel hat die Karten um ihn herum geöffnet.
- Die Kästchen darunter legen fest, was durchsucht wird: **Belohnungen der Spielerverstecke**, **Truppen der Außenposten**, **Inhalte und Modifikatoren**, **Insel-Gerüchte** und **Biome**. Schalte **Kartennamen** aus, um Karten nur über ihre Eigenschaften zu finden. Solange **Truppen der Außenposten** eingeschaltet ist, findet ein Wort aus einem Truppennamen, zum Beispiel `Karui`, die Außenposten mit diesen Truppen, aber keine Karten mit Armeeschlachten und keine Karten über ihr Biom. Gib für diese mehr vom Namen ein, zum Beispiel `Burg der Karui`.
- Lege häufige Suchen unter **Gespeicherte Suchen** ab und schalte jede einzeln ein oder aus. Jede zeichnet in ihrer eigenen Farbe und kann **Eigene Anzeigeeinstellungen** haben. Die Reihenfolge ist die Priorität: Eine Karte, die mehrere Suchen finden, übernimmt Farbe und Linieneinstellungen der obersten davon, und das Suchfeld steht immer an erster Stelle. Ziehe eine Suche am Griff links in ihrer Zeile, um sie zu verschieben.

![Atlas-Overlay, Tab Suche](https://i.imgur.com/mArESoU.png)

Unter **Anzeige** zeigt die **Vorschau** deine Kartenkacheln so, wie sie im Spiel aussehen. Lege **Gesamtgröße**, die Kachelfarben, **Abgeschlossene Karten ausblenden** und **Noch nicht betretbare Karten ausblenden** fest. **Nebel-des-Krieges-Ansicht** zeigt die Karten, die innerhalb des Bildschirms noch im Nebel liegen, mit ihren Verbindungen. **Verfügbarkeitslinien** färben jede Verbindung danach, ob die Karte jetzt betreten werden kann. Sobald du die Truppen eines Außenpostens anheuerst, markiert das Spiel ihn als abgeschlossen, daher blendet **Abgeschlossene Karten ausblenden** ihn ebenfalls aus.

![Atlas-Overlay, Tab Anzeige mit der Vorschau der Kartenkacheln](https://i.imgur.com/0ZhoXMe.png)

Wähle unter **Icons und Biome**, wo Inhalts-Icons erscheinen und welche Inhaltstypen angezeigt werden (die Beschriftung **Truppen des Rekrutierungsaußenpostens** ist einer davon); fahre mit der Maus über ein Icon im Atlas, um seine Beschreibung zu sehen. Biomrahmen färben jede Kachel nach dem Biom ihrer Karte.

![Atlas-Overlay, Tab Icons und Biome](https://i.imgur.com/zfNvUlu.png)

Fahre unter **Hervorhebungen** mit der Maus über ein Uncharted-Waters-Schiff, um die Karten hervorzuheben, die seine Kartierung öffnet. Halte **Ctrl** oder deine **Anheft-Taste**, um die Hervorhebung beim Bewegen der Maus beizubehalten. Während der Große Spiegel eine Karte auswählt, leuchtet jedes gültige Ziel. Die Tabelle mit Inselgerüchten erscheint beim Überfahren; Ctrl+Alt verschiebt sie und heftet sie an. Ein Gerücht steht so da, wie das Spiel es in seiner Sprache schreibt (ein englisches Spiel zeigt die eigene englische Zeile des Overlays), die Aktivität in der Sprache des Programms; die Suche findet beides und auch den englischen Text.

![Mit Ctrl angeheftete Hervorhebung eines Uncharted-Waters-Schiffs mit der Tabelle der Inselgerüchte](https://i.imgur.com/kFXvcf0.png)

Unter **Kartengruppen** übernehmen die Kacheln der Karten einer Gruppe deren Farben. Die Namen einer Gruppe treffen nicht nur auf Kartennamen zu, sondern auch auf die Belohnung eines Spielerverstecks, die Truppen eines Rekrutierungsaußenpostens sowie Inhalte, Modifikatoren und das Insel-Gerücht einer Karte. Mache im Atlas Ctrl + Linksklick auf eine Kartenkachel, um die Karte einer Gruppe oder einer gespeicherten Suche hinzuzufügen. **Als gespeicherte Suche verwenden** macht aus einer Gruppe eine gespeicherte Suche.

Wenn jede Kachel um denselben Betrag neben ihrem Karten-Icon sitzt, verschiebe das Overlay unter **Erweitert**.

Wenn das Overlay auf deinem Atlas nichts zeigt, klicke oben im Tab auf **Atlas-Bericht** und öffne den Atlas an der Kartenvorrichtung; beginnt der Bericht nicht von selbst, klicke auf **Der Atlas ist jetzt offen**. Im Ordner `Logs\Atlas` wird eine Textdatei gespeichert, **Ordner öffnen** zeigt sie. Sende diese Datei an den Support. Sie beschreibt das Programm, das Spiel und deine Atlas-Einstellungen und enthält keinen Lizenzschlüssel und keine Konto- oder Charakterdaten.

<a name="health-bars"></a>
<a name="10-healthbars"></a>

### HealthBars: Leben besser sichtbar machen

Aktiviere **Lebensbalken anzeigen**. Die **Vorschau** oben zeigt jede Gruppe genau so, wie sie im Spiel aussieht; klicke auf einen Beispielbalken, um seine Gruppe zu bearbeiten.

![Lebensbalken und Buff-Symbole über Monstern im Spiel](https://i.imgur.com/bsrMHeB.png)

Wähle unter **Aussehen** eine Gruppe: **Normal**, **Magisch**, **Selten**, **Einzigartig**, **Diener**, **Gruppe** oder **Du**. Lege für jede Gruppe die angezeigten Zeilen fest (**Leben**, **Energieschild** und **Mana** für deinen eigenen Charakter), dazu die Größe, die **Segmente**, den **Text** über dem Balken und die Farben. **Nur bei Schaden** hält große Monsterpacks lesbar: Unberührte Monster zeigen nichts an. **Seltenheitsrahmen** umrandet den Balken in der Seltenheitsfarbe, während das Leben rot bleibt.

Textformate: **Prozent** (`72%`), **Kurz** (Leben plus Energieschild, `8.30K`) und **Aktuell / Maximum** (`7500/10000`, jede Ressource in ihrer eigenen Farbe). Für deinen Charakter ist das Maximum die Kapazität nach Reservierung, und Werte darüber bleiben sichtbar, etwa `7500/5000`.

![HealthBars, Tab Aussehen mit ausgewählter Gruppe Selten](https://i.imgur.com/U3L0Jbd.png)

Wähle unter **Verhalten**, wo Balken erscheinen (**In Städten**, **In Verstecken**), wie sie sich bewegen (**Flüssige Bewegung**, **Schadensspur**, **Ein- und ausblenden**), die gesamte **Balkenskalierung** und **Textgröße** sowie die Markierung für **Gnadenschlag (Culling Strike)**. Die Markierung erscheint nur auf Gegnerbalken, bei den Spielschwellen 30 / 20 / 10 / 5 %, außer du erhöhst die Zahlen passend zu deinem Build.

![HealthBars, Tab Verhalten](https://i.imgur.com/jOpwQGh.png)

Füge unter **Ausgeblendete Monster** einen Teil eines Metadatenpfads hinzu oder klicke auf ein Monster in der Liste naher Monster, um die Balken dieser Art vom Bildschirm zu entfernen. Dein eigener Balken wird nie ausgeblendet.

Ist der Bildschirm überfüllt, aktiviere **Nur bei Schaden** für weitere Gruppen, bevor du alle Balken verkleinerst.

<a name="automation"></a>

## Automatisierung

Richte jeweils eine Aktion ein und prüfe sie im Spiel, bevor du weitere hinzufügst.

<a name="auto-pot"></a>
<a name="6-autopot-poe-2"></a>

### AutoPot: bei niedrigem Wert eine Taste auslösen

1. Öffne **AutoPot** und aktiviere **AutoPot aktivieren**.
2. Aktiviere den zu überwachenden Wert: **Leben**, **Mana**, **Energieschild** oder **Ward**.
3. Lege den **Auslöser**-Schwellwert fest.
4. Klicke auf **Taste setzen** und wähle die Fläschchen- oder Aktionstaste, die du im Spiel verwendest.
5. Stelle **Wiederholungsverzögerung** so ein, dass die Aktion nicht öfter als gewünscht wiederholt wird.

Jeder Wert hat eigene Einstellungen. Ohne zugewiesene Taste wird er nur angezeigt. Ein Rechtsklick auf die Tastenbelegung löscht sie.

**Auto-Trennen** ist eine eigene optionale Aktion mit eigener Schwelle. Wähle unter **Aktion**, was sie tut:

- **Trennen** beendet sofort die Verbindung des Spiels, du landest in der Lobby. Das funktioniert auch, wenn das Spielfenster im Hintergrund oder das Spielmenü offen ist (in einer Gruppe läuft das Spiel hinter dem Menü weiter).
- **Pause (Esc)** drückt Esc, um das Spielmenü zu öffnen, in der Tastatur- wie in der Controller-Steuerung. Ein Druck pro Absinken; war ein Fenster oder der Chat offen, drückt es erneut, höchstens dreimal (ist die Taste einer Regel eine Controller-Taste, kann eine Wiederholung Start drücken). Solange du Strg, Alt oder die Windows-Taste hältst, wartet es, denn Esc mit ihnen geht an Windows. Schließt du das Menü selbst, drückt es erst wieder, wenn der Wert ein paar Punkte über der Schwelle liegt oder du das Gebiet wechselst. Das Spiel pausiert nur wirklich, wenn du allein spielst; in einer Gruppe öffnet sich das Menü, aber das Spiel läuft weiter. Halte das Spielfenster im Vordergrund.

Verbinde für Controller-Tasten einen vom Spiel unterstützten Controller und aktiviere den Controller-Modus. Halte das Spielfenster im Vordergrund. Wähle in AutoPot oder Hotkeys die passende Taste aus der Controller-Tastenauswahl; die bisherige Erfassung von Tastatur- und Xbox-Tasten bleibt verfügbar. Entsprechende Xbox- und PlayStation-Tasten werden gemeinsam angezeigt. Ein zweiter Controller ist nicht nötig. Native Controller-Unterstützung hängt von der Programm- und Spielversion ab.

Die Controller-Eingabe wird aktiv, wenn AutoPot oder Hotkeys mit einer aktivierten Controller-Belegung läuft. Der Status erscheint in AutoPot und bei eingerichteten Controller-Tasten auch in Hotkeys. Wiederholte Controller-Tastendrücke haben einen Mindestabstand von 200 ms; kürzere Intervalle werden auf diese Grenze begrenzt.

<a name="hotkeys"></a>
<a name="12-hotkeys-custom-hotkeys"></a>

### Hotkeys: Aktionen einer Taste zuweisen

Öffne **Schnelltasten**, füge eine Gruppe und danach eine Tastenkombination mit ihren Aktionen hinzu. Wähle, ob sie einmalig, beim Gedrückthalten oder als Umschalter ausgeführt wird. Teste eine einfache Aktion, bevor du längere Abläufe erstellst.

![Tab Schnelltasten mit einer Gruppe von Tastenkombinationen und dem Bereich System-Hotkeys](https://i.imgur.com/xfeQR7o.png)

Nützliche Standardbelegungen:

| Aktion | Taste |
|---|---|
| POEFixer-Menü ein- oder ausblenden | Insert |
| Handel stoppen oder Live-Suchen pausieren | Eigene Taste zuweisen |
| Gegenstand für AutoCraft auswählen | Ctrl+Alt mit der Maus über dem Gegenstand |
| AutoCraft stoppen | Esc |
| Runeshape ein- oder ausblenden | Eigene Taste zuweisen |

Tasten können in den Einstellungen geändert werden. Ctrl+Alt hat auch auf Atlas-Bildschirmen Funktionen; verwende die Kombination daher im richtigen Bildschirm.

<a name="auto-craft"></a>
<a name="9-autocraft"></a>

### AutoCraft: stoppen, wenn der Gegenstand passt

1. Öffne **AutoCraft**, schalte **AutoCraft aktivieren** ein und öffne im Spiel dein Inventar oder deine Truhe.
2. Fahre mit der Maus über den Gegenstand und drücke **Ctrl+Alt**. Um mehrere Gegenstände in einem Durchgang zu craften, drücke **Ctrl+Alt** über jedem von ihnen; über einem schon gewählten Gegenstand nimmt es ihn wieder heraus.
3. Wähle die Währung für den Craft und setze ein **Limit** für ihren Verbrauch. Bei mehreren Gegenständen gilt das Limit für jeden einzelnen. Eine Vorlage, die noch keine Währung hat, etwa eine neue, nimmt die Chaossphäre, wenn dort eine liegt, wo der Craft seine Währung hernimmt (**Nehmen aus**, standardmäßig dein Inventar).
4. Gib unter **Gewünschte Modifikatoren** einen Teil des Modifikatortexts ein und füge die Modifikatoren hinzu, die du brauchst. Für jeden legst du ein Level fest („T1+“ heißt: dieses Level oder ein besseres für diesen Gegenstandstyp) oder gibst Werte ein. Ein Level, das auf dem Basistyp des Gegenstands nicht vorkommt, ist in der Liste grau: Ein Wegstein (Level 15) bekommt zum Beispiel nur T2. Ein Modifikator, der auf diesem Basistyp gar nicht vorkommt, etwa Ausweichwert auf einer reinen Rüstungs-Körperrüstung, steht mit einem Symbol am Ende der Liste.
5. Ordne die Bedingungen an, prüfe sie unter **Der Craft endet, sobald der Gegenstand Folgendes hat** und klicke dann auf **Craft starten**. Mit **Esc** oder **Ctrl+Alt** stoppst du.

**Mehrere Gegenstände.** Gewählte Gegenstände haben im Spiel einen farbigen Rahmen: Blau wartet, Orange wird gerade gecraftet, Grün hat die Modifikatoren, Rot wurde ohne sie beendet. Der Craft nimmt die Gegenstände der Reihe nach, mit derselben Währung und denselben Bedingungen, und geht zum nächsten über, wenn ein Gegenstand fertig ist, sein Limit erreicht oder die Modifikatoren nicht bekommen kann. Die Liste **Gegenstände** im Craft-Fenster zeigt, wie es um jeden steht. Der nächste Gegenstand, den du nach einem Craft wählst, beginnt eine neue Liste ohne die Gegenstände, mit denen der Craft fertig ist.

**Gegenstände und Währung in der Truhe.** Gegenstände können in deinem Inventar und in verschiedenen Truhe-Tabs liegen. **Nehmen aus** legt fest, woher die Währung kommt: aus deinem Inventar (Standard) oder aus einem Truhe-Tab. Öffne die Truhe einmal, damit ihre Tabs in der Liste erscheinen. Die Tabs öffnet der Craft selbst, nicht aber die Seiten innerhalb eines Tabs, etwa eines Karten-Tabs: Öffne die Seite mit den Gegenständen vor dem Start. Liegt ein Gegenstand in einem anderen Tab als die Währung, werden zuerst Stapel der Währung in dein Inventar verschoben: Halte dort ein Feld frei. Was übrig ist, bleibt in deinem Inventar.

Ein Craft, der in der Truhe arbeitet, benutzt deine Maus. Lass die Truhe offen und das Spielfenster im Vordergrund und rühre die Maus nicht an, bis der Craft endet; ein kleiner Streifen oben auf dem Bildschirm zeigt den Fortschritt. **Esc** oder **Ctrl+Alt** stoppt den Craft.

Die Modifikatorsuche versteht auch Modifikatortexte und Affixnamen in der Sprache deines Spiels; die Liste zeigt die Modifikatoren dann in dieser Sprache und den englischen Text im Tooltip. Hybrid-Modifikatoren, die mehrere Werte auf einmal geben, stehen in derselben Liste.

So wirken die hinzugefügten Modifikatoren zusammen:

- **ODER**: Einträge, die einzeln stehen, sind Alternativen. Jeder davon beendet den Craft.
- **UND**: Ziehe einen Modifikator auf einen anderen, um sie zu einem Bündel zu verbinden. Der Gegenstand muss jeden Modifikator des Bündels haben. Ein Bündel kann mehr als zwei enthalten.
- **UND EINER VON**: ein Modifikator, der zusammen mit einem beliebigen Modifikator eines Bündels vorkommen muss. Ziehe ihn auf den gestrichelten Streifen unter dem Bündel. Er lässt sich mit mehreren Bündeln koppeln.

Klicke auf ein Tag, um es zu ändern; **Rückgängig** nimmt deine letzte Änderung zurück. Die Stift-Schaltfläche ändert das Level oder die Werte eines Modifikators.

Verbinde zum Beispiel Leben und Feuerwiderstand zu einem Bündel und kopple dann Geist an dieses Bündel. Der Craft endet bei Leben mit Feuerwiderstand, bei Geist mit Leben oder bei Geist mit Feuerwiderstand.

**Der Craft endet, sobald der Gegenstand Folgendes hat** listet jede Variante auf, die den Craft beendet. Kann eine Variante auf diesem Gegenstand mit dieser Währung nie eintreten, nennt die Liste den Grund: Eine Chaossphäre ersetzt zum Beispiel einen Modifikator durch einen anderen, deshalb bekommt ein Gegenstand mit einem Modifikator nie zwei. Ist keine Variante möglich, lässt sich **Craft starten** nicht anklicken; bei mehreren Gegenständen überspringt der Craft einen solchen Gegenstand.

Vorlagen aus früheren Versionen werden umgewandelt. Eine Vorlage, die sich nicht genau umwandeln lässt, öffnet sich mit ausgeschalteten Modifikatoren und einem Hinweis: Prüfe sie und schalte ein, was du brauchst.

Auf dem Tab **Verlauf** von AutoCraft siehst du deine abgeschlossenen Crafts, die verbrauchte Währung und den durchschnittlichen Verbrauch pro Fund.

Speichere Einstellungen, die du oft brauchst, als Vorlagen; auf dem Tab **Vorlagen** exportierst und importierst du sie.

<a name="smoother"></a>
<a name="8-smoother"></a>

### Smoother: visuelle Effekte reduzieren

Schließe das Spiel, bevor du Dateien änderst. Öffne **Smoother**, wähle die Spielinstallation und die Effekte oder Patches, die du ändern möchtest.

Klicke auf **Ausgewählte Patches anwenden** und warte auf das Ergebnis. Mit **Änderungen rückgängig machen** stellst du die Sicherung wieder her.

![Tab Smoother mit der Liste der Patches](https://i.imgur.com/SOmlD4a.png)

Beginne mit einer kleinen Auswahl und prüfe das Ergebnis. Behalte eine Sicherung, wenn sie angeboten wird. Prüfe nach einem Spielupdate die Kompatibilität, bevor du Änderungen erneut anwendest.

Die Werkzeuge für Farben, Fertigkeitseffekte und schwarzen Bildschirm sind optional. Stärkere visuelle Änderungen können auch Dinge ausblenden, die du sehen möchtest.

<a name="launcher"></a>
<a name="15-launcher-limited-user"></a>

### Launcher: das Spiel als anderer Windows-Benutzer starten

Nutze dies nur, wenn du einen eigenen Windows-Benutzer für das Spiel möchtest.

Wähle oder erstelle in **Eingeschränkter Benutzer** den Windows-Benutzer, wähle die ausführbare Datei des Spiels und klicke auf **Spiel starten**. Wähle bei einer Steam-Installation **steam.exe**.

Während Windows einen Benutzer erstellt oder löscht, die Benutzerliste liest oder das Spiel startet, zeigt der Tab in einer Zeile, was gerade passiert, und seine Schaltflächen warten; der Rest von POEFixer arbeitet weiter. Der erste Start eines neuen Benutzers kann eine Minute oder länger dauern, während Windows sein Profil vorbereitet.

Ein Windows-Benutzer ist etwas anderes als dein Path-of-Exile-Konto.

<a name="plugins"></a>
<a name="18-plugins"></a>

## Plugins

Plugins ergänzen POEFixer um optionale Werkzeuge. Du installierst, aktualisierst und entfernst sie unter **Plugins → Plugin-Manager**, dem ersten Tab unter **Plugins**. Jedes installierte Plugin bekommt daneben einen eigenen Tab.

<a name="plugin-manager"></a>

### Plugins installieren und aktualisieren

1. Öffne **Plugins → Plugin-Manager**.
2. Drücke unter **Verfügbar** neben dem gewünschten Plugin auf **Installieren**. Es wird heruntergeladen, geprüft und eingeschaltet.
3. Öffne den Tab des Plugins und lege fest, was es anzeigt. **Aktiviert** oben im Tab schaltet das Plugin ein oder aus.

Um ein Plugin zu finden, tippe einen Teil seines Namens oder seiner Beschreibung in das Suchfeld über **Installiert**. **Installiert** und **Verfügbar** zeigen dann nur passende Plugins; die Schaltfläche × am Ende des Felds zeigt wieder alle.

Plugins zeigen ihre Texte in der Programmsprache an, die du unter **Konfiguration → Einstellungen** wählst.

Gibt es Updates, zeigt **Updates** oben im Plugin-Manager ihre Anzahl. Drücke **Alle aktualisieren**, um alle zu installieren, oder **Aktualisieren** neben einem Plugin unter **Installiert**. Im Tab eines Plugins steht seine Version rechts neben **Aktiviert**; gibt es eine neuere Version, erscheint dort die Schaltfläche **Auf v… aktualisieren**.

Ein Update lädt das Plugin an Ort und Stelle neu. Seine Einstellungen und sein Ein/Aus-Zustand bleiben erhalten. **Entfernen** schaltet ein Plugin aus und löscht seinen Ordner samt Einstellungen.

**Jetzt prüfen** sucht sofort nach Updates. Unter **Einstellungen** im Plugin-Manager legst du fest, ob POEFixer beim Start prüft, wie oft es während der Laufzeit prüft und ob Updates automatisch installiert werden.

Jede Prüfung, jeder Download, jede Installation und jeder Fehler des Plugin-Managers wird in **Systemprotokolle** festgehalten, in Zeilen, die mit `[Plugins]` beginnen.

Um die Reihenfolge der Plugin-Tabs zu ändern, ziehe ein Plugin unter **Installiert** am Griff links neben seinem Namen und lasse es dort los, wo es hin soll: Die Tabs folgen der Liste. Ein Klick auf den Namen eines Plugins öffnet dessen Seite auf GitHub.

Macht ein Plugin Probleme, hält POEFixer es an, und eine Zeile unter dem Namen des Plugins, in seinem Tab und unter **Installiert**, sagt, warum und was zu tun ist. Deine Wahl, das Plugin zu nutzen, bleibt dabei immer erhalten:

- **Es verlangsamt das Overlay:** Es pausiert 30 Sekunden und startet dann von selbst wieder; seine Einstellungen bleiben erreichbar. Nach drei Pausen in 10 Minuten bleibt es aus, bis du in seinem Tab **Wieder einschalten** drückst oder POEFixer neu startest. Schalte die Optionen des Plugins aus, die du nicht brauchst.
- **POEFixer wurde geschlossen, während das Plugin geladen wurde:** Beim nächsten Start wird das Plugin übersprungen. Installiere sein Update, wenn der Plugin-Manager eines anbietet (ein aktualisiertes Plugin lädt von selbst). Wurde POEFixer aus einem anderen Grund geschlossen, drücke **Erneut laden**.
- **Es hat POEFixer abstürzen oder einfrieren lassen:** Beim ersten Mal siehst du nur einen Hinweis. Passiert es innerhalb von 7 Tagen erneut, startet POEFixer ohne das Plugin: Aktualisiere es oder drücke **Wieder einschalten**, um es sofort zu starten. Hast du das Plugin ausgeschaltet, erscheint kein Hinweis, und dort steht stattdessen **Erneut laden**: Das Plugin wird geladen und bleibt ausgeschaltet.
- **Es wurde für eine andere Plugin-Schnittstelle gebaut:** Es wird nicht geladen. Aktualisiere es im Plugin-Manager; das Update lädt beim nächsten Start.
- **Ein Update verlangt einen Neustart:** Starte POEFixer neu, um die neue Version zu nutzen.

Kommt das Problem immer wieder und gibt es kein Update, sag dem Autor des Plugins Bescheid oder schalte das Plugin in seinem Tab aus.

### Nach dem Update auf POEFixer 364

Plugin-Builds für ältere POEFixer-Versionen werden nicht mehr geladen. Ihre Tabs zeigen **Veraltet**, und der Plugin-Manager markiert sie mit **Update nötig**. Drücke im Plugin-Manager einmal **Alle aktualisieren**. Deine Plugin-Einstellungen bleiben erhalten.

<a name="plugins-from-github"></a>

### Plugins anderer Autoren

1. Öffne **Plugins → Plugin-Manager → Von GitHub hinzufügen**.
2. Füge die Adresse des GitHub-Repositorys des Autors ein und drücke **Hinzufügen**.

Das Plugin wird installiert und zusammen mit den anderen auf Updates geprüft. Das Repository erscheint unter **Deine Quellen**. POEFixer prüft Plugins anderer Autoren nicht: Füge nur Plugins von Autoren hinzu, denen du vertraust.

<a name="farm-counter"></a>

### Farm Counter: deine Farmrunden verfolgen

Farm Counter zeigt Karten- und Sitzungsbeute, geschätzten Wert, getötete Gegner, Gold und EP.

- Prüfe unter **Statistics** Runden und Sitzungen einschließlich Kartenmodifikatoren und Beute.
- Mit **Visible item rows** verkürzt du die Liste auf dem Bildschirm. Die wertvollsten Stapel erscheinen zuerst; ausgeblendete Zeilen zählen weiterhin zu Gesamtwerten und Verlauf.
- Lege einen eigenen Preis fest, wenn für einen Gegenstand keine brauchbare Schätzung vorliegt.
- Aktiviere die kompakte EP-Anzeige für Stufe, EP pro Stunde und EP der aktuellen Karte.
- **Reset XP measurement** startet die EP-pro-Stunde-Messung neu. EP der aktuellen Karte, Beute und Farmverlauf bleiben erhalten.

![Tab mit den Einstellungen von Farm Counter](https://i.imgur.com/s2aMu84.png)

Todesstrafen verringern die Netto-EP. Zeitmesser pausieren mit dem Pausenmenü im Solospiel; die aktive Farmzeit pausiert nach einem Aufenthalt im Versteck. Bei Rückkehr in dieselbe Karte wird die Runde fortgesetzt.

Zähler für Hiveblood und Atziri-Leuchtfeuer sind ebenfalls in den Overlay-Einstellungen verfügbar.

<a name="ninja-pricer"></a>

### Ninja Pricer: geschätzte Preise sehen

Wähle Liga und Anbieter unter **Konfiguration → Einstellungen → Preise** und aktiviere anschließend die gewünschten Anzeigeorte in Ninja Pricer.

Preise können bei Boden-, Inventar- und Truhengegenständen, Ritualbelohnungen, in NPC-Läden, in Belohnungstruhen und bei Runeshape-Auswahlen erscheinen. Ein separates Runeshape-Fenster erlaubt den Vergleich von Belohnungen neben dem Spiel.

Eine Belohnungstruhe ist eine Truhe, die ein Fenster mit Gegenständen öffnet, aus dem du einen davon nimmst. Preise dort brauchen POEFixer 415 oder neuer und Ninja Pricer 1.1.0 oder neuer; der Schalter ist **Belohnungstruhen** im Tab **Overlay-Schalter** des Plugins.

Wähle Anzeigewährung und Mindestwert, um die Anzeige zu vereinfachen. Der Mindestwert gilt für den gesamten Stapel oder die gesamte Belohnung. Jede Anzeigewährung hat einen eigenen Mindestwert; **0** schaltet ihn aus.

Die Anzeigewährung erhält bei ihren eigenen Gegenständen keine Preisanzeige. Wenn du beispielsweise Divine wählst, werden Preise auf Divine Orbs ausgeblendet.

Preise sind Schätzungen. Prüfe den Gegenstand und aktuelle Handelsangebote vor einer teuren Entscheidung.

<a name="plugin-list"></a>

### Verfügbare Plugins

| Plugin | Wobei es hilft |
|---|---|
| Amanamu Void Alert | Markiert Abyss-Monster von Amanamu (Lightless Well) mit Ring, Beschriftung und Randpfeil; die Farbe zeigt, ob das Monster noch in seiner Leerenwolke ist |
| Auto My Aim | Bewegt den Mauszeiger auf das beste Monster in deiner Nähe, solange du eine Taste hältst oder nach dem Umschalten, damit Fertigkeiten es treffen; berücksichtigt Sichtlinie, Seltenheit und Lebenspriorität |
| Belt Toggle On Buff | Legt deinen Gürtel automatisch neu an (Inventar öffnen, zwei Klicks, schließen), wenn in deiner Nähe ein Walker-Monster stirbt oder ein neuer Buff eines gestohlenen Modifikators erscheint |
| Buff Overlay | Zeigt gewählte Buffs und Fertigkeitszustände als Symbole, Ladungen, Restzeit oder eigenen Text an beliebiger Stelle des Bildschirms, mit Live-Vorschau und Platzieren per Ziehen |
| Build Planner | Zeigt einen Build aus Path of Building im Spiel: die nächsten Punkte im Fertigkeitenbaum, den Gegenstand des Builds beim Zeigen auf einen Ausrüstungsplatz und die Fertigkeiten des Builds mit ihren Unterstützungsgemmen; Link oder Code eines Builds einfügen, und die Hinweise erscheinen sofort |
| Example Plugin | Eine Referenz für Plugin-Entwickler; für das normale Spielen nicht nötig |
| Farm Counter | Zeichnet Kartenrunden auf: Beutewert, Kartenzeit, Kills, Gold und EP pro Stunde, mit Verlauf ([Details](#farm-counter)) |
| Foretold Rewards | Zeigt die bepreisten Belohnungen, die der Rite of the Nameless auf jeder Atlaskarte bieten kann, damit du eine Route planst; fahre über eine aufgedeckte Karte und drücke Ctrl+Alt, um einen Start zu wählen |
| GGPK Explorer | Ein Werkzeug für Fortgeschrittene zum Durchsuchen und Entpacken der Spieldateien; für das normale Spielen nicht nötig |
| Get Back My Zoom | Stellt ein viel weiteres Herauszoomen der Kamera wieder her, entfernt den Atlasnebel, deckt die ganze Karte auf und vergrößert den Lichtradius; beim Ausschalten rückgängig gemacht |
| Ground Effects | Zeichnet farbige Kreise in echter Größe auf gefährliche Bodeneffekte: schockenden, kühlenden und brennenden Boden, ätzende Wolken und eigene Regeln |
| Ninja Pricer | Zeigt Preise auf Bodengegenständen, Inventar- und Truhengegenständen, im Ritual-Shop, in NPC-Läden, in Belohnungstruhen und auf Runeshape-Belohnungen ([Details](#ninja-pricer)) |
| Pick My Loot | Hebt die angehakten Bodengegenstände oder alles über einem festgelegten Preis auf, die nächsten zuerst, mit den Preisen von POEFixer; pausiert bei offenen Fenstern, Gegnern in der Nähe, in der Stadt und im Menü |
| Quick Stash | Verschiebt Gegenstände mit einem Klick aus dem Rucksack in die offene Truhe, das Händler- oder Handelsfenster und nimmt Gegenstände über die spieleigene Suche aus der Truhe |
| Radar | Eine separate, einfachere Kartenanzeige mit Monstern, NPCs, Truhen, Übergängen und begehbarer Fläche; die Haupteinstellungen der Karte findest du im Tab **Radar** |
| Ritual Helper | Hebt die gewünschten Ritualbelohnungen im Favours-Fenster hervor, zeigt ihre Preise und stellt sie alle mit einem Klick zurück |
| Sekhema Helper | Bewertet jeden Raum der Prüfung der Sekhemas, schlägt den besten Weg zum Boss vor und markiert ihn auf der Karte; die Prüfung absolviert es nicht für dich |
| Skill DPS | Zeigt den spieleigenen DPS-Wert jeder Fertigkeit auf den Symbolen der Fertigkeitsleiste, dazu optional eine verschiebbare Liste aller berechneten Fertigkeiten, Diener eingeschlossen |
| Tablet Helper | Hebt Vorläufer-Tafeln in Inventar, Truhe, Gildentruhe und Händlerfenstern hervor, gefärbt nach Typ und gefiltert nach Boni, Rollwerten und verbleibenden Nutzungen |
| Waystone Helper | Markiert Wegsteine in Inventar und Truhe mit Abzeichen für Affixanzahl, Kartenwerte und Affixgruppen, farbigen Rahmen nach eigenen Regeln und einer Aufschlüsselung beim Darüberfahren |

<table>
<tr><td align="center" valign="top"><b>Buff Overlay</b><br><a href="https://i.imgur.com/Q5siU9Q.png"><img src="https://i.imgur.com/Q5siU9Q.png" alt="Plugin-Tab Buff Overlay" width="420"></a></td><td align="center" valign="top"><b>Build Planner</b><br><a href="https://i.imgur.com/Plc3ib2.png"><img src="https://i.imgur.com/Plc3ib2.png" alt="Plugin-Tab Build Planner" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ground Effects</b><br><a href="https://i.imgur.com/vP7hqTA.png"><img src="https://i.imgur.com/vP7hqTA.png" alt="Plugin-Tab Ground Effects" width="420"></a></td><td align="center" valign="top"><b>Pick My Loot</b><br><a href="https://i.imgur.com/v5AWXdG.png"><img src="https://i.imgur.com/v5AWXdG.png" alt="Plugin-Tab Pick My Loot" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ritual Helper</b><br><a href="https://i.imgur.com/R05Gdjw.png"><img src="https://i.imgur.com/R05Gdjw.png" alt="Plugin-Tab Ritual Helper" width="420"></a></td><td align="center" valign="top"><b>Sekhema Helper</b><br><a href="https://i.imgur.com/mB121Wf.png"><img src="https://i.imgur.com/mB121Wf.png" alt="Plugin-Tab Sekhema Helper" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Skill DPS</b><br><a href="https://i.imgur.com/yVfwf4y.png"><img src="https://i.imgur.com/yVfwf4y.png" alt="Plugin-Tab Skill DPS" width="420"></a></td><td align="center" valign="top"><b>Tablet Helper</b><br><a href="https://i.imgur.com/xGzzM6t.png"><img src="https://i.imgur.com/xGzzM6t.png" alt="Plugin-Tab Tablet Helper" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Waystone Helper</b><br><a href="https://i.imgur.com/e4FYdJc.png"><img src="https://i.imgur.com/e4FYdJc.png" alt="Plugin-Tab Waystone Helper" width="420"></a></td><td></td></tr>
</table>

Plugins können sich von Version zu Version ändern. Der Tab jedes Plugins erklärt seine eigenen Einstellungen.

<a name="settings"></a>
<a name="5-settings"></a>
<a name="1-status"></a>

## Einstellungen, Updates und Benachrichtigungen

Unter **Konfiguration → Einstellungen** stellst du Sprache, Design und Oberflächengröße ein. Bei mehreren geöffneten Spielinstanzen kannst du mit **Manuelle Prozessauswahl** die von POEFixer verwendete auswählen.

![Konfiguration → Einstellungen mit Sprache, Darstellung, Leistung und Preisen](https://i.imgur.com/y8VzOCZ.png)

Einige Handelseinstellungen sind während aktiver Suchen oder Käufe gesperrt. Stoppe diese, bevor du Konto, Liga, Scanmethode oder Handelsverbindung änderst.

Die POEFixer-Version steht am rechten Ende der Tab-Leiste. Fahre mit der Maus darüber, um zu sehen, welche Version du nutzt: **Kostenlose Version**, **Kostenpflichtige Version** oder **Kostenpflichtige Version + Paket-Handel**. Mit einem kostenpflichtigen Schlüssel zeigt der Tooltip auch, wie lange der Schlüssel noch gültig ist.

Ist ein Update verfügbar, öffnet POEFixer das Update-Fenster. Klicke auf **Update**, warte auf den Download und klicke danach auf **Launch New Version**. Hast du das Fenster geschlossen, ist die Version am rechten Ende der Tab-Leiste jetzt eine gelbe Update-Schaltfläche: Klicke darauf, um das Fenster wieder zu öffnen. Folge Meldungen, die vor dem Fortfahren ein Update verlangen.

<a name="languages"></a>

### Programm- und Spielsprache

POEFixer bietet die zehn Sprachen von Path of Exile 2: Englisch, brasilianisches Portugiesisch, Russisch, Thailändisch, Deutsch, Französisch, Spanisch, Japanisch, Koreanisch und traditionelles Chinesisch. Wähle die Programmsprache unter **Konfiguration → Einstellungen → Sprache & Darstellung**. Wenn du bisher Ukrainisch oder vereinfachtes Chinesisch genutzt hast, hat POEFixer auf Russisch beziehungsweise traditionelles Chinesisch umgestellt und dich einmal darauf hingewiesen.

**Eine weitere Sprache hinzufügen.** Drücke die runde Schaltfläche **+** neben der Sprachauswahl, wähle die Sprache und wofür die Übersetzung gedacht ist (das Programm oder ein Plugin) und ziehe dann deine Übersetzungsdatei auf das Formular oder klicke, um sie auszuwählen. Die Datei ist eine JSON-Datei mit denselben Schlüsseln wie die englische, und das Formular zeigt, wo du diese Datei findest. POEFixer prüft jeden Text, bevor etwas gespeichert wird, und listet auf, was fehlt oder falsch ist. Diese Texte bleiben auf Englisch, und die Sprache wird am Ende der Liste hinzugefügt. Die Schriftart wird automatisch gewählt, oder du wählst eine in Windows installierte. Sprachen, die von rechts nach links geschrieben werden, und Schriften mit verbundenen Buchstaben wie Arabisch oder Hindi lassen sich hinzufügen, werden aber nicht korrekt dargestellt.

**Spielsprache** ist die Sprache, in der dein Spiel läuft. Spieltexte, die POEFixer anzeigt, etwa Buff-Namen, Atlas-Inhalte sowie Fertigkeits- und Modifikatornamen, verwenden sie. **Automatisch** erkennt sie anhand des Spiels, und die Zeile darunter zeigt, was gefunden wurde, zum Beispiel **Erkannt: Deutsch (aus der Einstellungsdatei des Spiels)**. Wähle eine Sprache nur selbst, wenn die Erkennung falsch liegt. Die beiden Sprachen können sich unterscheiden: Die Menüs von POEFixer folgen der Programmsprache, Spieltexte der Spielsprache.

<a name="game-data"></a>

### Spieldaten

Nach der Anmeldung lädt POEFixer die Spieldaten herunter, die seine Funktionen benötigen: Karten- und Buff-Symbole, Atlas- und Runeshape-Daten, Modifikatorlisten und Stat-Beschreibungen, Spieltexte in der Sprache deines Spiels und die Kompatibilitätsdaten für die Darstellung. Beim ersten Start wird alles einmal heruntergeladen; spätere Starts prüfen nur auf Änderungen. Jeder Download wird vor der Installation geprüft.

Ein Streifen über den Tabs zeigt **Spieldaten werden geprüft…**, dann **Spieldaten werden heruntergeladen** mit den Teilen, der Größe und der Geschwindigkeit, dann **Spieldaten werden installiert…** und verschwindet, wenn alles fertig ist. Ändern sich die Spieldaten später, zum Beispiel nach einem Spielpatch, lädt und übernimmt POEFixer sie während des Betriebs, ohne Programmupdate oder Neustart.

Bis seine Daten eintreffen, zeigt eine Funktion **Warten auf Spieldaten**. Schlägt der Download fehl, steht im Streifen **Spieldaten konnten nicht heruntergeladen werden** mit dem Grund und einer Schaltfläche **Erneut versuchen**:

- **keine Verbindung zum Server**: Prüfe Internetverbindung, Firewall oder VPN und drücke dann **Erneut versuchen**.
- **die heruntergeladenen Daten haben die Prüfung nicht bestanden**: Es wurde nichts installiert; drücke **Erneut versuchen**.
- **die Dateien konnten nicht geschrieben werden**: Prüfe den freien Speicherplatz und ob in den Ordner von POEFixer geschrieben werden kann.
- **der Server hat mit einem Fehler geantwortet**: POEFixer versucht es von selbst erneut.

<a name="mtx-changer"></a>

### MTX lokal ausprobieren

Öffne **Darstellung → MTX Changer** und aktiviere **Aktivieren**; fahre mit der Maus über das **?** daneben, um eine kurze Erklärung zu sehen. Öffne einen MTX im Shop des Spiels und drücke **EQUIP**, um die lokale Vorschau anzuwenden. Die Zeile unter dem Schalter zeigt den Zustand, zum Beispiel **Bereit — EQUIP im Spiel verwenden**, **Warten auf Spieldaten**, bis die [Spieldaten](#game-data) eintreffen, oder **Für diese Spielversion nicht verfügbar**, wenn die Spielversion nicht unterstützt wird. Das Cursor Pack hat keine **EQUIP**-Schaltfläche: Wähle seine Mauszeiger stattdessen in der Liste **Mauszeiger**. Diese Wahl ist vorübergehend, und **Mauszeiger des Spiels** stellt den im Spiel gewählten Mauszeiger wieder her. Deaktiviere die Option, um das vorherige Aussehen wiederherzustellen. Dadurch werden keine kosmetischen Gegenstände gekauft oder deinem Konto hinzugefügt.

<a name="effect-removal"></a>

### Visuelle Effekte ausblenden

Öffne **Darstellung → Effekte ausblenden**. Hake unter **Auszublendende Effekte** die Effekte an, die du nicht sehen möchtest, und schalte dann **Aktivieren** ein. **Aktuelle Fertigkeiten** listet die Fertigkeiten deines Charakters und seiner aktuell geladenen Kreaturen; **Alle Effekte** listet jeden Effekt nach Kategorie, mit **Suchen** und Sortierung über die Spaltenköpfe. Beide Listen teilen sich eine Auswahl. **Alle auswählen** und **Alle abwählen** gelten für die Ergebnisse, die mit der aktuellen Suche und den Filtern angezeigt werden; **Auswahl aufheben** entfernt jeden Haken. Effekte werden nur auf deinem Bildschirm ausgeblendet, Spieldateien werden nicht verändert; ein Effekt, den mehrere Fertigkeiten teilen, wird für jeden Charakter ausgeblendet. Deine Auswahl bleibt erhalten, solange die Option ausgeschaltet ist. Die Zeile unter dem Schalter zeigt den Zustand, etwa **Bereit**, **Effekte werden ausgeblendet**, **Warten auf Spieldaten** oder **Für diese Spielversion nicht verfügbar**.

![Darstellung → Effekte ausblenden mit der Liste der Effekte](https://i.imgur.com/iMyacOf.png)

<a name="game-graphics"></a>

### Spielgrafik reduzieren

Öffne **Darstellung → Spiel**. Unter **Qualitätsvorgabe** bietet der Regler sechs Modi von **Original** bis **Ohne Bild**, das Welt und Spieloberfläche ausblendet; jeder Modus außer **Original** schaltet **Grafikreduzierung aktivieren** ein. Unter **Spielwelt**, **Licht und Bildschirm** und **Oberfläche** wählst du außerdem einzeln: die Spielwelt oder nur Partikel, Spuren, Dekals oder Gelände ausblenden, Schattenaktualisierungen einfrieren, Bildschirmeffekte oder SMAA-Kantenglättung abschalten oder die Spieloberfläche ausblenden. Schalte **Grafikreduzierung aktivieren** aus, um die Originalgrafik zu sehen; deine Auswahl bleibt erhalten. POEFixer bleibt sichtbar; **Original wiederherstellen** schaltet die Reduzierung aus und setzt die Auswahl dieses Reiters zurück. Windows-Einstellungen bleiben unverändert. Der FPS-Gewinn hängt von Hardware und Szene ab.

![Darstellung → Spiel mit Qualitätsvorgabe und Grafikoptionen](https://i.imgur.com/5W5Juiq.png)

<a name="game-text-editor"></a>

### Spieltext bearbeiten

Öffne **Darstellung → Texteditor**, zwischen **Spiel** und **Sonstiges**, und schalte **Textänderungen aktivieren** ein. Wähle eine Kategorie wie **Alle Texte**, **Modifikatoren**, **Gegenstände**, **Fertigkeiten**, **Oberfläche**, **Quests & Dialoge** oder **Welt**, suche dann einen Text mit **Spieltext suchen** oder gib mit **Exakten Text hinzufügen** einen Text genau so ein, wie das Spiel ihn zeigt. Wähle ihn aus und lege **Textfarbe**, **Fett**, **Kursiv**, **Unterstrichen**, **Größenänderung**, **Schriftart** oder **Konturfarbe** fest oder gib unter **Text ersetzen** eine neue Formulierung ein; behalte Zahlenplatzhalter wie `{0}` dort bei, wo das Original sie hat. **Vorschau** zeigt Inhalt und Farbe; Schriftart, Größe und Layout des Spiels können abweichen. Drücke **Anwenden**, um deine Änderungen zu übernehmen; **Entwurf verwerfen** verwirft Änderungen, die du noch nicht angewendet hast.

Eine Änderung gilt überall, wo derselbe Text erscheint. **Deine Änderungen** listet auf, was du geändert hast: **Diesen Text zurücksetzen** entfernt eine Änderung, **Alles zurücksetzen** entfernt alle. Die Textliste folgt der Spielsprache, und eine Änderung, die du in einer Spielsprache gemacht hast, gilt auch für denselben Text in einer anderen; eine Änderung ohne Entsprechung dort ist pausiert. Änderungen betreffen nur, was du siehst; Spieldateien werden nicht verändert.

![Darstellung → Texteditor mit der Spieltextsuche](https://i.imgur.com/3UeiBXQ.png)

<a name="game-others"></a>

### Weitere Spieleinstellungen

Öffne **Darstellung → Sonstiges**, direkt nach **Texteditor**. Die Optionen sind in **Delirium**, **Atlas**, **Monster**, **Gebietskarte**, **Wetter** und **Automatisches Aufheben** gruppiert. Die unten aufgeführten Darstellungsschalter sind standardmäßig ausgeschaltet und wirken nur im Spiel; Windows-Einstellungen bleiben unverändert.

- **Delirium-Nebel entfernen** blendet den Nebel während Delirium aus.
- **Delirium-Musik stummschalten** schaltet nur die Delirium-Musik stumm. Andere Musik und Soundeffekte werden weiter abgespielt.
- **Atlasnebel entfernen** blendet den Atlasnebel aus. Kartenknoten und Benutzeroberfläche bleiben sichtbar.
- **Alle Monster-Lebensbalken anzeigen** zeigt Lebensbalken lebender Monster, einschließlich Verbündeter und beschworener Wesen. Die Sichtbarkeitsregeln des Spiels und die Unterscheidung zwischen Freund und Feind bleiben erhalten.
- **Gebietskarte aufdecken** — Unerkundete Bereiche werden dunkler angezeigt. Die blaue Grenze zeigt weiterhin, welche Bereiche du bereits erkundet hast.
- **Wettereffekte entfernen** blendet Regen, Schnee und atmosphärische Wettereffekte aus. Delirium-Nebel hat eine eigene Option.

Diese Optionen sind unabhängig von der Auswahl unter **Effekte ausblenden** und der Grafikvoreinstellung unter **Spiel**. Schalte einzelne Optionen aus, damit dieser Reiter sie nicht mehr anwendet, oder wähle **Standard wiederherstellen**, um diesen Reiter zurückzusetzen. Die Einstellungen der anderen Reiter bleiben erhalten.

<a name="auto-loot"></a>

#### Automatisches Aufheben

Aktiviere **Gegenstände automatisch aufheben** unter **Darstellung → Sonstiges → Automatisches Aufheben**; die Funktion ist standardmäßig aus. Der **Aufheberadius** beträgt **1–200** Felder des Spielrasters, standardmäßig **100**. Vom Beutefilter ausgeblendete Gegenstände werden nie aufgehoben, auch wenn **Alt** ihre Beschriftungen einblendet.

**Selbst fallen gelassene Gegenstände ignorieren** ist standardmäßig an. Geschützt werden neue Gegenstände, deren Fallenlassen durch deinen Charakter POEFixer nach der Verbindung mit dem Spiel beobachtet. Bereits am Boden liegende Gegenstände können weiterhin aufgehoben werden. Lassen sich gleichartige Gegenstände nicht unterscheiden oder fehlen Beobachtungen, bleiben unsichere Gegenstände liegen, solange diese Option aktiv ist.

Lege eine Umschalttaste unter **Tastenkürzel → System-Tastenkürzel** fest. Standardmäßig ist keine Taste zugewiesen. Sie funktioniert nur während des Spielens bei geschlossenem POEFixer-Menü.

**Aufhebeversuche** legt das Limit pro Gegenstand auf **1–20** fest, standardmäßig **3**. Bleibt der Gegenstand nach dieser Anzahl gesendeter Versuche liegen, erscheint im Spiel **5 Sekunden** lang eine Meldung über das volle Inventar. Dieser Gegenstand wird im aktuellen Gebiet übersprungen; andere werden weiter aufgehoben. Beim Aufheben kann sich dein Charakter auf den Gegenstand zubewegen.

Drücke **Mitteilung anpassen**, um eine Vorschau anzuzeigen, solange das POEFixer-Menü geöffnet ist. Ziehe die Meldung an die gewünschte Position und ändere ihr Aussehen über das Zahnrad; diese Einstellungen werden gespeichert. Wähle dort **Schließen** oder schließe das POEFixer-Menü, um die Vorschau auszublenden. Dadurch wird automatisches Aufheben nicht ausgeschaltet; normale Meldungen bleiben **5 Sekunden** sichtbar.

<a name="separate-menu-window"></a>

### Das Menü in einem eigenen Fenster anzeigen

**Konfiguration → Einstellungen → Menü in separatem Fenster** ist standardmäßig aktiviert: Das Menü erscheint in einem normalen Fenster außerhalb des Spiels, zum Beispiel auf einem zweiten Monitor. Radar, Lebensbalken, Plugin-Overlays und die übrigen Ingame-Overlays werden weiterhin eigenständig über dem Spiel gezeichnet.

- Verschiebe das Menüfenster und ändere seine Größe wie jedes andere Fenster. POEFixer merkt sich, wo du es platziert hast.
- Die Menütaste und das Symbol im Infobereich blenden das Menüfenster ein und aus. Minimierst du es, wird es im Infobereich versteckt.
- Um ein Overlay-Fenster zu verschieben, etwa die Wildwood-Lichtanzeige oder die Vitalwerte-Balken, klicke zuerst in das Menüfenster und ziehe dann das Overlay-Fenster. Ein Klick ins Spiel beendet das. Um es außerhalb des Spiels zu platzieren, nutze sein Zahnrad ([Informationsfenster anordnen](#info-windows)).
- Mit **Immer im Vordergrund** bleibt das Menüfenster über anderen Fenstern. Während POEFixer selbst im Spiel klickt (Handel, automatische Anmeldung), wird ein Menüfenster über dem Spiel ausgeblendet und danach wieder angezeigt.
- Ein Plugin, das für ein älteres POEFixer gebaut wurde, pausiert in diesem Modus seinen Ingame-Teil (sein Overlay und alles, was es im Spiel tut), bis du es im **Plugin-Manager** aktualisierst.

Deaktiviere die Option, um das Menü wieder im Spiel-Overlay anzuzeigen.

<a name="info-windows"></a>

### Informationsfenster anordnen

Fenster, die Informationen anzeigen, haben ein Zahnrad: der FPS-Zähler, die Wildwood-Lichtanzeige, die Expedition-Fenster für Runen und Belohnungen, die Vitalwerte-Balken und die Fenster aktualisierter Plugins wie Runeshape, Farm Counter oder Skill DPS. Das Zahnrad sitzt in der Titelleiste des Fensters, bei einem Fenster ohne Titelleiste in der oberen rechten Ecke, sobald du mit der Maus darauf zeigst. Im Spiel erscheint es, solange du das Fenster anklicken kannst, bei den meisten also, solange das POEFixer-Menü geöffnet ist.

Klicke auf das Zahnrad, um:

- **Fenster fixieren**: Das Fenster lässt sich nicht mehr verschieben oder in der Größe ändern, bis du es wieder löst.
- **Spiel-Overlay-Modus**: standardmäßig an. Schalte ihn aus, um das Fenster aus dem Spiel zu nehmen. Es bleibt dann überall auf deinen Bildschirmen im Vordergrund, zum Beispiel auf einem zweiten Monitor, sieht aus wie im Spiel und lässt sich jederzeit ziehen. Schalte ihn wieder ein, um das Fenster zurück ins Spiel zu holen.
- **Position zurücksetzen**: Setzt das Fenster an seine Standardposition zurück.
- **Schließen**: Blendet das Fenster aus. Mit seiner Anzeigeoption im Menü blendest du es wieder ein.

Jedes Fenster merkt sich seine Position im Spiel und außerhalb getrennt, auch nach einem Neustart.

<a name="prices"></a>

### Die richtigen Preise wählen

Öffne **Konfiguration → Einstellungen → Preise**.

1. Wähle die Liga, in der du tatsächlich spielst.
2. Wähle **poe.ninja** oder **poe2scout**.
3. Prüfe in der Statuszeile die aktuell geladene Liga und Quelle.

Preise und die Ligaliste werden automatisch aktualisiert: Beendete Ligen verschwinden, neue erscheinen. Endet eine Liga, die das Programm für dich gewählt hat, wechselt es zur neuen Liga derselben Art (eine HC-Liga zur neuen HC-Liga), und eine Zeile unter dem Status nennt beide. Eine selbst gewählte Liga bleibt ausgewählt und wird nach ihrem Ende als nicht verfügbar angezeigt: Wähle dann eine aktuelle. Zeigt der Status zwischengespeicherte oder nicht verfügbare Daten an, können Schätzungen veraltet sein oder fehlen.

<a name="notifications"></a>
<a name="13-notifications"></a>

### Benachrichtigungen erhalten

Öffne **Konfiguration → Benachrichtigungen**.

Wähle die gewünschten Desktopmeldungen. Sind Fernbenachrichtigungen in deiner Lizenz enthalten, verbinde Discord oder Telegram über die Schaltflächen dort. Sende eine Testbenachrichtigung und aktiviere anschließend die gewünschten Ereignisse.

![Konfiguration → Benachrichtigungen mit Desktopmeldungen, Discord, Telegram und Ereignissen](https://i.imgur.com/H4RFiGK.png)

<a name="help"></a>

## Fehlerbehebung

| Problem | Lösung |
|---|---|
| Das POEFixer-Menü ist nicht sichtbar | Drücke Insert oder deine gewählte Menütaste. |
| Eine Funktion ist gesperrt | Prüfe, ob deine Lizenz aktiv ist und diese Funktion enthält. |
| Das Karten-Overlay, die Lebensbalken oder ein Plugin zeigen nichts | Betrete PoE 2 mit deinem Charakter, aktiviere die Funktion und prüfe die gewählte Spielinstanz. Packages allein liefert keine Overlays im Spielfenster. |
| Das Overlay friert in heftigen Kämpfen einige Sekunden ein | Öffne **Konfiguration → Einstellungen** und stelle **Overlay zeichnen mit** auf **Prozessor**, dann starte POEFixer neu. Wenn du die Grafikkarte behalten möchtest, schalte stattdessen **GPU-Priorität für das Overlay** ein; manche Grafiktreiber werden damit instabil. |
| POEFixer startet neu und meldet, dass der Grafiktreiber nicht mehr reagiert hat | Steht **Overlay zeichnen mit** auf **Automatisch**, startet es einmal neu und der Prozessor zeichnet das Overlay die nächsten 7 Tage. Wenn es weiter neu startet, wähle **Prozessor** unter **Konfiguration → Einstellungen** und starte POEFixer neu. Aktualisiere auch den Grafiktreiber. |
| Eine Funktion zeigt **Warten auf Spieldaten** | Warte, bis der Streifen über den Tabs nach der Anmeldung fertig ist. Zeigt er einen Fehler, folge seinem Grund und drücke **Erneut versuchen** ([Spieldaten](#game-data)). |
| Spieltexte erscheinen in der falschen Sprache | Prüfe **Spielsprache** unter **Konfiguration → Einstellungen** ([Programm- und Spielsprache](#languages)). |
| Eine Einstellung lässt sich nicht ändern | Stoppe aktive Suchen und Käufe und versuche es erneut. |
| Trade Bridge ist getrennt oder nicht bereit | Lasse Browser und POEFixer geöffnet, melde dich auf der Handelsseite an und prüfe die [Bridge-Anleitung](Trade-Bridge-DE#help). |
| Der Handel meldet eine ungültige Sitzung oder verweigerten Zugriff | Melde dich erneut auf der Handelsseite an. Bei Cookies [kopiere neue Werte](Trade-Cookies-DE). |
| Eine Suche zeigt einen Countdown wegen Anfragelimits | Warte auf das Ende. Wiederholtes Neuverbinden hebt das Limit nicht auf. |
| Es werden keine Gegenstände gekauft | Prüfe Liga, Preis- und Währungsfilter, Charakterbereitschaft, Währung, Gold, Inventarplatz und Trade Logs. |
| Packages fragt nach Code oder Charakter | Bearbeite die Abfrage unter Handel → Einstellungen. |
| Packages stoppt wegen wenig Gold | Fülle das Gold deines Charakters auf und melde dich erneut an. |
| Kein Platz für den Gegenstand: Handel gestoppt | Schaffe im Spiel Platz im Inventar (oder schalte Auto-Stash ein) und drücke dann **Fortsetzen** unter **Handel → Links**. |
| Auto-Stash stoppt | Prüfe Zielfachnamen, freien Platz, geschützte Felder und den Zugang zur gewählten Truhe. |
| Preise wirken falsch | Prüfe Liga und geladene Quelle unter [Preise](#prices) sowie, ob der Wert pro Gegenstand oder für den ganzen Stapel gilt. |

<a name="logs"></a>
<a name="16-logs"></a>
<a name="17-debug-poe-2"></a>

### Hilfe anfordern

Öffne bei einem Kaufproblem **Handelsprotokolle** und suche den betroffenen Gegenstand. Öffne bei einem Problem mit der Anwendung **Systemprotokolle** und suche die Meldung zum betreffenden Zeitpunkt.

![Handelsprotokolle: aufgeklappter Eintrag mit den Phasen des Kaufzyklus und den Modifikatoren des Gegenstands](https://i.imgur.com/7BAxg09.png)

Sende dem Support:

- Deine POEFixer-Version.
- Die verwendete Funktion und den Modus.
- Was du versucht hast und was passiert ist.
- Den Zeitpunkt des Problems und die sichtbare Fehlermeldung.

Blende Passwörter, Lizenzschlüssel und Cookie-Werte in Bildschirmfotos oder kopiertem Text aus. Öffne **Debug** nur, wenn der Support Informationen daraus anfordert.

[Zurück zum Inhalt](#contents) · [Alle Sprachen](Home) · [Trade Bridge](Trade-Bridge-DE) · [Handels-Cookies](Trade-Cookies-DE)
