# POE1Fixer Benutzerhandbuch

Diese Anleitung gilt für POE1Fixer, das Programm für Path of Exile 1. Für Path of Exile 2 öffne die [POE2Fixer-Anleitung](wiki_de): Mehrere Tasten, Tabs und Menüpfade sind anders.

[Alle Sprachen](Home) · [Trade Bridge für POE1Fixer](POE1-Trade-Bridge-DE) · [Handels-Cookies für POE1Fixer](POE1-Trade-Cookies-DE) · [TradeNode](TradeNode-DE)

<a name="contents"></a>

| Ich möchte … | Öffne |
|---|---|
| Das Programm installieren und mich anmelden | [Schnellstart](#quick-start) |
| Gegenstände finden und kaufen | [Handeln](#trade) |
| Wählen, wie ein Gegenstand gekauft wird | [Kaufeinstellungen](#buy-settings) |
| Gekaufte Gegenstände in die Truhe legen | [Auto-Stash](#auto-stash) |
| Ausgaben begrenzen, sehen, was gekauft wurde | [Ausgabelimits und Handelsprotokolle](#limits-and-logs) |
| Nach einer Trennung zurück ins Spiel | [AFK-Wiederherstellung](#afk-recovery) |
| Meldungen im Spiel, in Discord oder Telegram bekommen | [Benachrichtigungen](#notifications) |
| Fläschchen automatisch benutzen | [AutoPot](#autopot) |
| Karte, Routen und Kampagnenführer sehen | [Radar](#radar) |
| Das Aussehen des Spiels ändern | [Glättung](#smoother) |
| Das Spiel unter einem anderen Windows-Konto starten | [Eingeschränkter Benutzer](#limited-user) |
| Plugins hinzufügen | [Plugins](#plugins) |
| Sprache, Tasten, Größe ändern oder aktualisieren | [Konfiguration](#configuration) |
| Ein Problem lösen | [Fehlersuche](#help) |
| Bei ausgeschaltetem Computer handeln | [TradeNode für POE1](#tradenode) |

Die fett gedruckten Namen sind Knöpfe, Tabs oder Bereiche, nach denen du im Programm suchst.

<a name="quick-start"></a>

## Schnellstart

1. Lade POE1Fixer von [poefixer.trade](https://poefixer.trade) ([Direktlink](https://poefixer.trade/download/latest?product=poe1)) herunter. Dieselbe Seite bietet auch POE2Fixer an: Das sind zwei getrennte Programme, und keines von beiden lässt sich auf das andere Spiel umschalten. Ein Lizenzschlüssel funktioniert in beiden, aber immer nur in einem gleichzeitig.
2. Entpacke das ganze Archiv in einen eigenen Ordner, nicht in das Stammverzeichnis eines Laufwerks, in den Windows-Ordner oder in den Spielordner. Starte das Programm nicht aus dem Archiv heraus.
3. Starte `POE1Fixer.exe`. Windows fragt nach Administratorrechten; erlaube sie.
4. Wähle auf der Anmeldekarte die **Sprache**. Beim ersten Mal übernimmt das Programm sie von Windows.
5. Füge deinen Schlüssel bei **Lizenzschlüssel** ein und klicke auf **Bezahlt**. Ohne Schlüssel klicke auf **Kostenlos**. Der Schlüssel wird für den nächsten Start gemerkt.
6. Wird ein Update angeboten, installiere es.
7. Starte Path of Exile, am besten im Fenster-Vollbild (Windowed Fullscreen), und betritt das Spiel mit einem Charakter.
8. Sieh dir das Stecker-Symbol am rechten Ende der Tab-Leiste an. Grün heißt, das Programm ist mit dem Spiel verbunden.
9. Drücke Einfg (Insert), um das Programmfenster ein- oder auszublenden.

Merke dir vor dem ersten automatischen Kauf die Stopp-Taste: F12 stoppt sofort jeden Handel.

Wird die Anmeldung abgelehnt, siehe [Probleme bei der Anmeldung](#sign-in-problems). Startet das Programm gar nicht, siehe [Das Programm startet nicht](#does-not-start).

<a name="main-window"></a>

### Das Hauptfenster

Die Tabs sind von links nach rechts: **Handel**, **AutoPot**, **Radar**, **Plugins**, **Konfiguration**, **Glättung**, **Eingeschränkter Benutzer**, Debug, **Systemprotokolle**. Debug ist für die Entwickler; öffne es nur, wenn der Support darum bittet.

Am rechten Ende der Leiste:

- Das Lizenzzeichen: wie viel Zeit dein Schlüssel noch hat, **Lebenszeit** bei einem Schlüssel ohne Ende, oder **Kostenlos**.
- Die Version, zum Beispiel `v54`. Ist ein Update verfügbar, wird daraus ein Update-Knopf.
- **Discord beitreten**. Mit einem bezahlten Schlüssel verknüpft er dein Discord-Konto und öffnet unseren Server; siehe [Discord und Telegram](#discord-telegram).
- Das Stecker-Symbol. Grün: im Spiel (bei **Kaufmodus** **WGC**: das Spiel wurde gefunden). Gelb: Verbindung wird aufgebaut, noch kein Charakter im Spiel oder ein Problem. Rot: Das Spiel wurde nicht gefunden. Halte die Maus darauf, um den Grund zu lesen.

Sind mehrere Spielfenster offen, klicke auf das Stecker-Symbol und wähle eines unter **Spielablauf**. **Automatisch (empfohlen)** lässt das Programm wählen, **Aktualisieren** liest die Liste neu ein.

Ein gesperrter Tab sagt, warum er gesperrt ist:

| Was der Tab sagt | Was es bedeutet |
|---|---|
| "kostenpflichtige Funktion" | Der Tab gehört nicht zu deinem derzeitigen Zugang. Melde dich mit einem Schlüssel an, der ihn enthält, und starte POE1Fixer neu. |
| "keine Verbindung zum Server" | Die Liste deiner Funktionen ist noch nicht angekommen. Der Tab öffnet sich von selbst, sobald sie da ist. Nach mehr als einer Minute prüfe die Internetverbindung und starte POE1Fixer neu. |

Welche Tabs einen Schlüssel brauchen: siehe [Kostenlos und bezahlt](#free-and-paid).

Manche Tabs sind grau, solange der **Kaufmodus** **WGC** ist; siehe [Erinnerung oder WGC](#buy-mode).

<a name="free-and-paid"></a>

### Kostenlos und bezahlt

| Teil von POE1Fixer | Was er braucht |
|---|---|
| **Handel** (das gesamte automatische Kaufen), **Radar** (mit dem Quest-Führer), Meldungen in Discord und Telegram | Einen bezahlten Schlüssel |
| **Glättung**, **AutoPot**, **Plugins** (jedes Plugin des Katalogs), **Eingeschränkter Benutzer**, **Konfiguration**, **Systemprotokolle** | Nichts. Klicke bei der Anmeldung auf **Kostenlos**. |

- Es gibt keinen besonderen Schlüssel für Path of Exile 1. Der gewöhnliche Schlüssel von POE2Fixer öffnet auch POE1Fixer, du brauchst also nur einen.
- Ein Schlüssel mit Paket-Handel funktioniert auch, bringt hier aber nichts zusätzlich: Handeln bei geschlossenem Spiel gibt es nur in POE2Fixer.
- Ein Schlüssel ist nicht an einen PC gebunden. Er führt immer nur ein Programm gleichzeitig aus.

Sollte sich das einmal ändern, sagt es ein gesperrter Tab nach der Anmeldung.

<a name="not-included"></a>

### Was POE1Fixer nicht hat

- Kein Umschalten zwischen den Spielen. Path of Exile 2 braucht das eigene Programm POE2Fixer.
- Keine Tasten für Fertigkeiten: keine eigenen Hotkeys, keine Makros und kein Plugin dafür. [AutoPot](#autopot) drückt nur Fläschchen.
- Keine Gegenstandspreise im Spiel, kein Crafting, keine Atlas-Werkzeuge, kein automatischer Währungstausch, kein Aufheben von Beute.
- Kein Kaufen bei geschlossenem Spiel. Dafür gibt es [TradeNode](#tradenode).
- Keine Proxy-Einstellung.
- Keine Version für Linux, macOS, Steam Deck oder Konsolen. POE1Fixer ist ein Windows-Programm, und das Spiel muss auf demselben PC laufen.

Der [Plugin-Katalog](#plugins) ist klein. Was derzeit darin ist, siehst du unter **Plugins → Katalog**.

<a name="trade"></a>

## Handeln

POE1Fixer überwacht Suchen der offiziellen Handelsseite und kauft, was sie finden. Er reist zum Versteck des Verkäufers, kauft den Gegenstand im Ladenfenster und kann nach Hause zurückkehren. Das Spiel muss auf diesem Computer laufen, mit einem Charakter darin. Zum Handeln brauchst du einen bezahlten Schlüssel.

Was bereit sein muss:

- Eine Quelle für die Daten der Handelsseite: die Browser-Erweiterung ([Trade Bridge](POE1-Trade-Bridge-DE)) oder Cookies ([Handels-Cookies](POE1-Trade-Cookies-DE)).
- Der Browser oder die Cookies gehören zu demselben Konto, das im Spiel ist.
- Der Charakter ist Stufe 25 oder höher. Die Handelsseite lehnt niedrigere ab.
- Der Charakter spielt in der Liga der Suche.
- Die Währung liegt im Inventar des Charakters. Währung in der Truhe zählt nicht. Die [Währungsauffüllung](#currency-restock) kann aus der Truhe nachfüllen.
- Der Charakter hat genug Gold für die Reisen und freien Platz im Inventar.

Benutze dafür nicht dein Hauptkonto: Automatisches Handeln birgt immer das Risiko eines Banns.

<a name="first-search"></a>

### Starte deine erste Suche

1. Richte [Trade Bridge](POE1-Trade-Bridge-DE) oder [Handels-Cookies](POE1-Trade-Cookies-DE) ein.
2. Öffne die offizielle Handelsseite `https://www.pathofexile.com/trade` in deinem Browser und melde dich an.
3. Wähle die Liga, die Gegenstandsfilter und einen Preis, den du zu zahlen bereit bist. Führe die Suche aus.
4. Kopiere die ganze Adresse aus der Adresszeile des Browsers. Sie muss nicht mit `/live` enden.
5. Öffne in POE1Fixer **Handel → Handelslinks** und klicke auf den Knopf + über der Liste. Füge die Adresse ein, tippe eine Beschriftung und klicke auf **URL verfolgen**.
6. Klicke auf den Play-Knopf der Suche.
7. Warte, bis **Zustand** **Überwachung** zeigt. Neue passende Angebote werden jetzt von selbst gekauft.

Beginne mit einer eng gefassten Suche. Füge weitere hinzu, wenn sie funktioniert.

Um eine Suche zu stoppen, klicke auf ihren Stopp-Knopf. Um alles zu stoppen, drücke F12.

<a name="live-or-manual"></a>

### Live-Suche oder Manueller Kauf

| | Wie man startet | Was es tut |
|---|---|---|
| Live-Suche | Der Play-Knopf einer Suche | Wartet auf neue Angebote und kauft sie |
| **Manueller Kauf** | Der Einkaufswagen einer Suche | Kauft aus den Angeboten, die schon bestehen |

**Manueller Kauf** öffnet **Manuelle Kauf-Einrichtung**. Tippe eine Zahl bei **Mengenlimit (0 = Kein Limit):** ein und klicke auf **Bestimmte Menge kaufen**, oder klicke auf **ALLE Gelisteten kaufen**. **ALLE Gelisteten kaufen** kann viele Gegenstände kaufen, prüfe also vorher den Preis in der Suche. Mehrere Gegenstände eines Verkäufers können bei einem Besuch gekauft werden. Klicke erneut auf den Einkaufswagen, um abzubrechen.

Mit der Quelle **Integriert (tls-client)** warten mehrere manuelle Käufe in einer Warteschlange. Mit **Browser-Erweiterung** starte den nächsten erst, wenn der erste beendet ist.

Beides läuft nicht zusammen. "Manual Buy kann nicht gestartet werden" heißt: Stoppe zuerst die Live-Suchen. "Live-Suche kann nicht gestartet werden" heißt: Lass den manuellen Kauf fertig werden oder brich ihn ab.

POE1Fixer macht immer nur einen Kauf gleichzeitig. Angebote, die erscheinen, während er kauft oder einlagert, werden übersprungen.

<a name="search-list"></a>

### Die Suchliste

| Knopf einer Suche | Was er tut |
|---|---|
| Play / Stopp | Startet oder stoppt die Live-Suche |
| Einkaufswagen | **Manueller Kauf** |
| Stift | **Notiz und URL bearbeiten**: Beschriftung, Adresse oder Gruppe ändern |
| Zahnrad | **Suchkonfiguration**: Preisfilter und andere Einstellungen dieser Suche |
| Klemmbrett | Handelsprotokolle dieser Suche |
| Papierkorb | Entfernt die Suche nach **Ja, entfernen** |

Klicke auf den Namen einer Suche, um sie im Browser zu öffnen. Klicke mit rechts auf den Namen und nutze **In die Gruppe verschieben**, um sie zu verschieben.

**Zustand** zeigt **Überwachung** (sie funktioniert), **Verbinde...** (Verbindung wird aufgebaut), **Pausiert**, **Gestoppt**, **Manueller Kauf** oder eine Wartezeit, wenn die Handelsseite um eine Pause bittet. Die Suche läuft nach dieser Zeit von selbst weiter.

**Pausiert** bleibt stehen, wenn ein Ausgabelimit erreicht wurde oder, bei **Integriert (tls-client)**, wenn die Handelsseite die Suche abgelehnt hat, zum Beispiel weil der Charakter in einer anderen Liga spielt. Behebe den Grund, klicke auf den Knopf der Suche, um sie zu stoppen, und dann auf Play.

Bleibt eine Suche bei **Verbinde...**: Öffne bei **Browser-Erweiterung** ihren angehefteten Tab, melde dich an, bestehe die Browserprüfung und [aktualisiere die Erweiterung](POE1-Trade-Bridge-DE#update). Trage bei **Integriert (tls-client)** eine frische POESESSID ein.

**Leistung** zählt, was diese Suche getan hat: Reisen zu Verkäufern, gekaufte Gegenstände, fehlgeschlagene Versuche, Gegenstände, die begehrt waren, und wie viel eines Ausgabelimits verbraucht ist. Halte die Maus auf eine Zahl, um ihren Namen zu lesen. **Kaufzeit** zeigt, wie lange der letzte Kauf gedauert hat; halte die Maus darauf, um die einzelnen Schritte zu sehen.

Der Play-Knopf ist grau, solange das Spiel nicht gefunden wird. **Manueller Kauf** ist außerdem gesperrt, solange die rote Zeile "Handel gestoppt" angezeigt wird; siehe [Der Handel hat von selbst gestoppt](#trade-stopped).

<a name="trade-groups"></a>

### Gruppen

1. Klicke auf den Ordner-Knopf über der Liste, tippe einen **Gruppenname** ein und klicke auf **Erstellen**.
2. Füge Suchen mit dem + in der Kopfzeile der Gruppe hinzu, oder klicke mit rechts auf den Namen einer Suche und wähle **In die Gruppe verschieben**.
3. Die Knöpfe der Kopfzeile starten oder stoppen jede Suche der Gruppe. Der Stift benennt die Gruppe um.

Suchen ohne Gruppe stehen am Ende unter **Nicht gruppiert**. Eine Gruppe ohne Suche ist nach einem Neustart des Programms verschwunden. Es gibt keinen Knopf, der alle Gruppen auf einmal startet, und POE1Fixer kann Suchen weder exportieren noch importieren.

<a name="price-filters"></a>

### Preisfilter und andere Einstellungen einer Suche

Das Zahnrad einer Suche öffnet die **Suchkonfiguration**. Änderungen werden sofort gespeichert; **Speichern & Schließen** schließt das Fenster.

| Einstellung | An | Aus |
|---|---|---|
| **Gewinnfilter** | Hake eine Währung an und setze **Min** und **Max**. Nur Angebote in einer angehakten Währung und innerhalb ihres Bereichs werden gekauft. 0 bei **Max** heißt keine Obergrenze. | Alle Währungen abwählen: Jeder Preis wird gekauft |
| **Auto-Wiederverbindung** | Die Suche verbindet sich nach einer Unterbrechung von selbst neu, bis zu 5 Versuche nacheinander | Sie bleibt gestoppt |
| **Benachrichtigung aktivieren** | Du wirst über Treffer dieser Suche informiert. Die Discord- und Telegram-Nachricht über einen Kauf richtet sich ebenfalls nach diesem Kästchen. | Keine Meldungen für diese Suche |
| **Flüsterverzögerung aktivieren** | **Manueller Kauf** wartet nach jedem gekauften Gegenstand **Verzögerung (ms):** (1 bis 10000, zunächst 500). Nur mit der Quelle **Integriert (tls-client)**. | Keine Pause |

Eine Währung, die nicht in der Liste steht, kann nicht angehakt werden. Sobald eine Währung angehakt ist, werden Preise in allen anderen übersprungen.

Der Preis, der in der Suche auf der Handelsseite steht, gilt immer zusätzlich. Findet eine Suche Gegenstände, kauft aber nie, sieh zuerst unter **Gewinnfilter** nach.

<a name="data-source"></a>

### Handelsdatenquelle

**Handel → Einstellungen → Handelsdatenquelle → Quelle** legt fest, wie POE1Fixer mit der Handelsseite spricht.

| Quelle | Was sie braucht | Anleitung |
|---|---|---|
| **Browser-Erweiterung** (Voreinstellung) | Dein Browser bleibt offen, mit der Erweiterung und angemeldet auf der Handelsseite | [Trade Bridge](POE1-Trade-Bridge-DE) |
| **Integriert (tls-client)** | Das POESESSID-Cookie; beim Handeln ist kein Browser nötig | [Handels-Cookies](POE1-Trade-Cookies-DE) |
| **Remote-TLS-Agent** | Dein eigener Linux-Host und das POESESSID-Cookie | [Remote-Agent](POE1-Trade-Bridge-DE#remote-agent) |

Ein Wechsel der Quelle stoppt die laufenden Suchen. Starte sie danach neu.

POE1Fixer hat keine Proxy-Einstellung. Mit **Remote-TLS-Agent** laufen die Suchen stattdessen auf deinem eigenen Linux-Host; das Spiel nutzt weiterhin die Verbindung deines PCs.

Bei jeder Quelle bleiben POE1Fixer und das Spiel auf deinem Computer geöffnet. Zum Handeln bei ausgeschaltetem Computer siehe [TradeNode](#tradenode).

<a name="buy-settings"></a>

## Kaufeinstellungen

Öffne **Handel → Einstellungen** und suche **Automatischer Kauf im Spiel**. Diese Einstellungen gelten für jede Suche.

Wenn sich der Laden des Verkäufers öffnet, findet POE1Fixer den Gegenstand und klickt ihn im Spielfenster an. Er benutzt deine echte Maus und Tastatur: Der Mauszeiger bewegt sich, und das Spielfenster kommt nach vorn, auch wenn es minimiert war. Es gibt keinen Modus, der ohne die Maus kauft.

- Solange die Suchen nur warten, kannst du andere Fenster auf dem PC benutzen.
- Während eines Kaufs oder Einlagerns lass Maus und Tastatur in Ruhe.
- F12 stoppt den laufenden Kauf.

<a name="buy-mode"></a>

### Erinnerung oder WGC

| **Kaufmodus** | Wie er den Gegenstand findet | Wann man ihn wählt |
|---|---|---|
| **Erinnerung** (Memory, Voreinstellung) | Liest den Laden aus dem Spiel und klickt die genaue Zelle an | Normalerweise. Es ist der schnellste und zuverlässigste Modus. |
| **WGC** | Sucht den hervorgehobenen Gegenstand auf dem Bildschirm | Wenn das Programm die neue Spielversion noch nicht unterstützt |

**WGC** braucht das Spiel im Modus Windowed oder Borderless. Solange er eingeschaltet ist, liest POE1Fixer das Spiel nicht, daher sind **AutoPot**, **Radar**, Debug, **Ausgabelimits**, **Automatisches Verstecken** (Auto-Stash) und die AFK-Wiederherstellung nicht verfügbar. Schalte zurück auf **Erinnerung**, um sie zu nutzen.

<a name="shop-open"></a>

### Wenn sich der Laden nicht öffnet

Diese Einstellungen wirken nur im Modus **Erinnerung**.

- **Shop selbst öffnen** (standardmäßig an). Öffnet sich der Laden nach der Reise nicht, läuft der Charakter zu Faustus im Versteck des Verkäufers und wählt "Purchase Items" (Gegenstände kaufen). Das wird einmal pro Kauf versucht. Nimm den Haken weg, um es abzuschalten.
- **Wartezeit vor dem Versuch**: wie lange zuerst auf den Laden gewartet wird, 1000 bis 15000 ms, voreingestellt 3000. Ein höherer Wert hilft, wenn deine Ladebildschirme lang sind.
- **Text „Gegenstände kaufen“** ("Purchase Items"): Lass ihn leer. Das Programm kennt die Formulierung in den Sprachen des Spiels. Fülle ihn nur aus, wenn im Protokoll steht, dass keine Zeile gepasst hat; kopiere die Zeile, die das Protokoll zeigt.
- **Klicken Sie auf Intervall**: die Pause zwischen wiederholten Klicks, 1 bis 300 ms, voreingestellt 15. Ein niedrigerer Wert wiederholt einen verlorenen Klick früher. Der erste Klick wird nie verzögert.

<a name="return-home"></a>

### Zurück ins Versteck

**Rückkehr zum Versteck nach einer Handelsreise (/hideout)** ist standardmäßig an. Nach jeder Reise, auch wenn der Gegenstand schon verkauft war, kehrt der Charakter in dein Versteck zurück. Nimm den Haken weg, um im Versteck des Verkäufers zu bleiben.

<a name="in-demand"></a>

### Gegenstand ist begehrt

Die Handelsseite kann antworten, dass ein Gegenstand begehrt ist: Ein anderer Käufer war schneller.

**Artikel ist gefragt – flüstern Sie noch einmal** (unter **Flüstern / teleportieren**, standardmäßig aus) schickt in diesem Fall dieselbe Anfrage noch einmal, so als würdest du auf der Seite selbst den Knopf "Teleport anyway?" drücken. Setze den Haken, um es einzuschalten. Der Gegenstand kann trotzdem verkauft sein, bevor du ankommst.

<a name="force-teleport"></a>

### Teleport erzwingen

**Teleport erzwingen (continue=true)** bittet die Seite, dich auch dann zu teleportieren, wenn ein anderer Käufer schneller war.

Das Programm kennzeichnet dies mit "SEHR HOHES VERBOTRISIKO" und warnt vor einer "sehr hohen Wahrscheinlichkeit einer dauerhaften, unwiederbringlichen Kontosperrung" (also eines Kontobanns, der sich nicht rückgängig machen lässt). Es rät, stattdessen **Artikel ist gefragt – flüstern Sie noch einmal** zu verwenden. Die Entscheidung und das Risiko liegen bei dir.

- An: Haken setzen, die Warnung lesen, auf **Ja, ich akzeptiere das Verbotsrisiko** klicken.
- Aus: Haken entfernen.
- Die Einstellung wird nie gespeichert. Nach jedem Start von POE1Fixer ist sie aus.

<a name="auto-stash"></a>

## Auto-Stash

Auto-Stash legt gekaufte Gegenstände in deine eigene Truhe oder die Gildentruhe, wenn sich das Inventar füllt. Es funktioniert mit Live-Suchen und mit **Manueller Kauf**. Es braucht den **Kaufmodus** **Erinnerung** und eine Truhe in deinem Versteck.

Es ist standardmäßig an: **Handel → Einstellungen → Automatisches Verstecken → Gekaufte Artikel automatisch verstauen**. Nimm den Haken weg, um es abzuschalten. Die folgenden Einstellungen werden nur angezeigt, solange es an ist. Es lässt sich nicht einschalten, während eine Suche oder ein manueller Kauf läuft; stoppe zuerst den Handel.

1. **Inventarschwelle %**: wie voll das Inventar sein muss, bevor eingelagert wird, 10 bis 80, voreingestellt 50.
2. **Geschützte Steckplätze (nie verstaut)**: Klicke mit links auf die Zellen, deren Gegenstände bei dir bleiben müssen. Je mehr Zellen du schützt, desto höher ist die niedrigste mögliche Schwelle. **Alles löschen** entfernt die Markierungen.
3. **Dump zu**: **Eigener Vorrat** oder **Gildenversteck**.
4. **Ziel-Stash-Tabs**: Tippe den genauen Namen eines Tabs ein und klicke auf **Hinzufügen**. Die Tabs werden von oben nach unten benutzt; die Pfeile ändern die Reihenfolge. Steht kein Tab in der Liste, wird ein normaler Tab mit freiem Platz benutzt. Ein Spezial-Tab, zum Beispiel der für Währung, wird nur benutzt, wenn du ihn nennst.
5. **Wenn alle Zielregisterkarten voll sind**: **Benutzen Sie einen beliebigen freien Tab** (Voreinstellung) oder **Anhalten und benachrichtigen**. Die zweite Wahl stoppt den Handel, bis du Platz schaffst und auf **Fortsetzen** klickst.

Wurde ein Tab in der Liste umbenannt, ändere seinen Namen auch hier.

Du hast mehr Tabs, als in die Reihe über der Truhe passen? Öffne die Liste aller Tabs des Spiels rechts am Truhenfenster und lass sie offen: Das Programm findet die Tabs dort nach Namen. Ein Tab, dessen Knopf oder Zeile nicht sichtbar ist, wird übersprungen. Schiebe ihn nach vorn. Das gilt auch für die **Währungsauffüllung**.

Es gibt keine Einstellung, die die Affinitäten des Spiels ignoriert. Landen Gegenstände in einem anderen Tab als gewählt, entferne im Spiel die Affinität dieses Tabs.

Für die Gildentruhe stelle sie in deinem Versteck auf und prüfe, ob dein Gildenrang Gegenstände in den Tab legen darf.

Es gibt kein Plugin und keinen Knopf, der Gegenstände zwischen deiner eigenen Truhe und der Gildentruhe verschiebt.

<a name="currency-restock"></a>

### Währungsauffüllung

POE1Fixer kann die Währung, mit der du bezahlst, nachfüllen. **Gekaufte Artikel automatisch verstauen** muss an sein, und das Spiel muss auf Englisch laufen: Das Programm sucht nach den englischen Namen der Währungen.

1. Klicke unter **Geschützte Steckplätze (nie verstaut)** mit links auf eine Zelle, um sie zu schützen.
2. Klicke mit rechts auf die geschützte Zelle und wähle unter **Währung zuweisen** eine Währung. Binde so viele Zellen, wie du Stapel brauchst.
3. Wähle unter **Währungsauffüllung** bei **Nehmen Sie ab**: **Eigener Vorrat** oder **Gildenversteck**.
4. Trage unter **Quellenregisterkarten (in der Reihenfolge)** die Namen der Tabs ein, die die Währung enthalten. Auch der Spezial-Tab für Währung funktioniert. Ohne einen Namen hier wird nichts nachgefüllt.

Das Nachfüllen beginnt, wenn jede an eine Währung gebundene Zelle leer ist, und legt in jede Zelle einen Stapel. Um es für eine Zelle abzuschalten, klicke mit rechts darauf und wähle **Klare Zuordnung**.

"Währungsauffüllung fehlgeschlagen" heißt, dass die Währung nicht gefunden oder nicht genommen wurde. Prüfe die Tab-Namen, ob die Tabs diese Währung noch enthalten, ob die Liste aller Tabs im Truhenfenster offen ist, und die Sprache des Spiels. Hat die Truhe nichts mehr, versucht das Programm es nach 5 Minuten erneut.

<a name="stash-advanced"></a>

### Erweiterte Zeiteinstellungen

**Erweitert…** enthält vier Werte. Ändere sie nur, wenn Gegenstände liegen bleiben oder das Spiel langsam ist.

| Wert | Bereich | Voreinstellung |
|---|---|---|
| **Artikelübertragungsverzögerung (ms)** | 30-1000 | 80 |
| **Stash-Öffnungsüberprüfungsverzögerung (ms)** | 50-2000 | 200 |
| **Wiederholungsversuche durch Bewegen und Klicken** | 1-20 | 5 |
| **Maximale Übertragungsklicks pro Dump** | 10-500 | 80 |

Bleiben Gegenstände im Inventar, erhöhe zuerst die **Artikelübertragungsverzögerung (ms)**.

<a name="limits-and-logs"></a>

## Ausgabelimits und Handelsprotokolle

**Ausgabelimits** stoppen das Kaufen, wenn eine Summe ausgegeben ist. **Handelsprotokolle** zeigt jeden Versuch und sein Ergebnis.

<a name="spend-limits"></a>

### Ausgabelimits

Dafür ist der **Kaufmodus** **Erinnerung** nötig.

1. Öffne **Handel → Ausgabelimits** und klicke auf **Limit hinzufügen**.
2. Wähle die **Währung** und tippe den **Limitbetrag** ein.
3. Hake unter **Auf Links anwenden** die Suchen an, für die es zählt. Ist keine angehakt, gilt es für alle.
4. Klicke auf **Speichern**.

Das Kästchen am Anfang einer Zeile schaltet die Regel ein und aus. Die anderen Knöpfe bearbeiten sie, setzen ihren Fortschritt zurück oder löschen sie. **Alle zurücksetzen** setzt jede Regel zurück.

Ein Gegenstand, mit dem die Summe das Limit übersteigen würde, wird nicht gekauft, und seine Suche wird pausiert. Eine Suche kann also stoppen, bevor die Regel **ERREICHT** zeigt.

Um weiterzumachen: Setze die Regel zurück oder erhöhe ihr Limit. Stoppe dann die pausierte Suche und klicke auf Play.

Gut zu wissen:

- Jede Regel zählt eine Währung. Chaos und Divine werden nicht zusammengerechnet.
- Der Zählerstand wird nicht gespeichert. Er beginnt nach jedem Start von POE1Fixer bei null.

Eine Regel für **Gold** zählt jeden Verlust von Gold im Spiel. Reisen zu Verkäufern kosten Gold, daher schützt diese Regel deine Reserve.

<a name="trade-logs"></a>

### Handelsprotokolle

Der Klemmbrett-Knopf über den Suchen öffnet alle Protokolle. Der Klemmbrett-Knopf einer Suche öffnet nur ihre eigenen.

| Status | Was passiert ist |
|---|---|
| **Erfolg** | Der Gegenstand wurde gekauft |
| **Begehrt** | Ein anderer Käufer war schneller. Wird mit der Quelle **Integriert (tls-client)** angezeigt. |
| **Teleport fehlg.** | Die Reise wurde abgelehnt. Bei **Browser-Erweiterung** oder **Remote-TLS-Agent** heißt es, dass ein anderer Käufer schneller war. |
| **Kauf fehlgeschlagen** | Der Charakter kam an, aber der Kauf fand nicht statt, oft weil der Gegenstand schon weg war |

Öffne einen Eintrag, um den Gegenstand, den Preis und die Dauer jedes Schritts zu sehen. Du kannst suchen, sortieren und nach Status filtern. Die Statistikseite hat **Übersicht**, **Sitzung**, **Nach Tag** und **Nach URL**.

**Löschen** löscht endgültig. Das Löschen der Statistik löscht auch die Protokolleinträge, aus denen sie berechnet wird.

<a name="afk-recovery"></a>

## AFK-Wiederherstellung

**Handel → Einstellungen → AFK-Wiederherstellung** bringt den Charakter zurück, damit der Handel weitergehen kann. Sie wirkt nur, während eine Suche oder ein manueller Kauf läuft, und braucht den **Kaufmodus** **Erinnerung**.

| Einstellung | Was sie tut | Voreinstellung |
|---|---|---|
| **Automatische Anmeldung** | Fällt das Spiel auf den Anmeldebildschirm zurück, klickt sie erneut auf Log In und Play | An |
| **Zeitüberschreitung bei Verbindungstrennung bei hängender Last (s)** | Ein Ladebildschirm, der länger dauert, gilt als hängend; das Programm trennt und meldet sich neu an. 10 bis 300 s. | 120 |
| **Starten Sie das Spiel nach einem Absturz neu** | Startet das Spiel neu, wenn es sich beim Handeln schließt oder abstürzt. Wirkt zusammen mit **Automatische Anmeldung**. | An |
| **Spielpfad** | Wo das Spiel liegt. Er füllt sich von selbst, während das Spiel läuft. **Durchsuchen...** setzt ihn von Hand; leere das Feld, um zur Automatik zurückzukehren. | Automatisch |

Nimm den Haken bei **Automatische Anmeldung** weg, wenn du das Spiel für dich behalten willst.

Das Spiel muss deine Anmeldedaten gespeichert haben, denn POE1Fixer tippt das Kontopasswort nicht ein. Er findet die Knöpfe Log In und Play nur, wenn das Spiel auf Englisch oder Russisch läuft. Bei einer anderen Spielsprache nimm den Haken bei **Automatische Anmeldung** weg: Das Programm wartet dann, bis du dich angemeldet hast, und der Handel läuft weiter. Schlägt die Anmeldung immer wieder fehl, stoppt der Handel mit "Die erneute Anmeldung ist fehlgeschlagen"; melde dich selbst im Spiel an und klicke auf **Fortsetzen**.

<a name="notifications"></a>

## Benachrichtigungen

Öffne **Handel → Benachrichtigung**. Die rechte Seite regelt die Meldungen auf diesem Computer.

- An oder aus: **Benachrichtigungen aktivieren**.
- **Benachrichtigungen anzeigen in**: **Automatisch (Spiel oder Windows)** zeigt sie im Spiel, solange das Spiel im Vordergrund ist, und sonst als Windows-Benachrichtigungen. Du kannst auch eines der beiden festlegen: **Spiel-Overlay** oder **Windows-Benachrichtigung**.
- **Benachrichtigungen anzeigen unter**: eine Ecke oder **Benutzerdefiniert (gezogen)**. Hake **Testbenachrichtigung anzeigen** an und ziehe das Muster an die gewünschte Stelle.
- **Spielen Sie einen Ton ab** und **Benachrichtigungston**: Nimm beim ersten den Haken weg, wenn es still sein soll.
- **Was angezeigt werden soll**: **Artikelsymbol**, **Preis**, **Name des Verkäufers**, **Artikelmodifikationen**.
- **Anzeigezeit**: 3 bis 30 Sekunden.

<a name="discord-telegram"></a>

### Discord und Telegram

Diese Meldungen brauchen eine bezahlte Lizenz.

Um Discord zu verknüpfen:

1. Klicke am rechten Ende der Tab-Leiste auf **Discord beitreten**. Oder öffne **Handel → Benachrichtigung → Fernbenachrichtigungen (Discord & Telegram)** und klicke neben **Discord** auf **Verknüpfen**.
2. Der Browser öffnet sich. Bestätige den Zugriff in Discord.
3. Kehre zum Programm zurück: Die Zeile zeigt jetzt deinen Discord-Namen.

Damit bekommst du auch die Rolle Legend auf unserem Discord-Server. Bei der kostenlosen Version öffnet **Discord beitreten** nur die Einladung.

Sagt der Browser "This Link Was Already Used or Has Expired", wurde die letzte Seite ein zweites Mal geladen, oder bis zur Bestätigung sind mehr als zehn Minuten vergangen. Zeigt das Programm dein Discord-Konto, ist alles erledigt. Sonst klicke noch einmal auf **Discord beitreten**. Steht dort "Too Many Attempts", warte vorher 15 Minuten.

Um Telegram zu verknüpfen:

1. Klicke an derselben Stelle neben **Telegram** auf **Verknüpfen**.
2. Der Telegram-Bot öffnet sich. Klicke darin auf Start.

Wähle dann die Meldungen:

| Ereignis | Wann |
|---|---|
| **Artikel gekauft** | Ein Kauf ist bestätigt |
| **Auto-Stash gestartet (Inventar voll)** | Ein Einlagern beginnt. Standardmäßig aus. |
| **Die Käufe wurden gestoppt** | Das Kaufen hat von selbst gestoppt |
| **Neu im Spiel angemeldet** | Die AFK-Wiederherstellung hat sich neu angemeldet |
| **Tariflimit für Handelsstandorte** | Die Handelsseite hat um eine Pause gebeten |
| **Periodische Zusammenfassung** | Eine Zusammenfassung im Abstand von **Zusammenfassung alle**, 15 bis 360 Minuten |

**Test** schickt eine Testnachricht; das geht, sobald Discord oder Telegram verknüpft ist. **Trennen** schaltet den Dienst für diesen Schlüssel ab.

Beim **Kaufmodus** **WGC** werden nur die Meldungen über Ratenlimits, ein falsches Konto und Updates geschickt.

<a name="autopot"></a>

## AutoPot

AutoPot drückt deine Fläschchen nach Regeln, zum Beispiel wenn das Leben unter einen Grenzwert fällt. Es ist kostenlos. Es drückt nur Fläschchen: keine Fertigkeiten wie Steelskin, und POE1Fixer hat auch kein Plugin und keine andere Funktion für Fertigkeiten. Es ist standardmäßig aus und braucht den **Kaufmodus** **Erinnerung**.

1. Betritt das Spiel mit deinem Charakter.
2. Öffne **AutoPot → Fläschchen**. Wähle deinen **Build** oder lass **Am Charakter erkennen** stehen.
3. Klicke auf **Automatisch einrichten**. AutoPot liest deinen Gürtel und setzt für jedes Fläschchen eine Regel.
4. Sieh dir die Kacheln an. Klicke auf ein Fläschchen, um seine Regel zu ändern.
5. Schalte oben den Schalter ein. Dann steht dort **AutoPot ist an**.

Zum Ausschalten benutzt du denselben Schalter. Du kannst eine Taste dafür festlegen: **Konfiguration → Schnelltasten → AutoPot umschalten**. Die Taste wirkt, solange das Spiel oder das Programm im Vordergrund ist.

Jeder Charakter hat eigene Regeln. Nachdem du Fläschchen gewechselt hast, klicke erneut auf **Automatisch einrichten**; vor dem Ersetzen von Regeln, die du von Hand geändert hast, wird nachgefragt.

AutoPot drückt nichts in Städten und Verstecken, während du tippst, während das Spielfenster nicht im Vordergrund ist und direkt nachdem du ein Gebiet betreten hast. Die Zeile oben sagt immer, worauf er wartet.

<a name="autopot-builds"></a>

### Build-Voreinstellungen

| **Build** | Für wen |
|---|---|
| **Am Charakter erkennen** | Wählt Leben, Energieschild oder beides nach deinen Höchstwerten |
| **Leben** | Du lebst vom Leben. Lebensfläschchen bei 60 %, Manafläschchen bei 40 %. |
| **Niedriges Leben** | Du hältst dein Leben absichtlich niedrig |
| **Leben und Energieschild** | Du verlässt dich auf beides |
| **Energieschild (Chaos-Impfung)** | Du lebst vom Energieschild |
| **Unheimlicher Transformator** | Deine Fertigkeiten verbrauchen Energieschild |
| **Geist über Materie** | Schaden trifft zuerst dein Mana, daher kommen Manafläschchen früher, bei 50 % |
| **Sühnendes Feuer** | Es wird kein Fläschchen gedrückt, das dein Feuer löschen würde |

Eine neue Wahl wirkt, nachdem du auf **Automatisch einrichten** geklickt hast.

<a name="autopot-rules"></a>

### Die Regel eines Fläschchens ändern

Klicke auf die Kachel des Fläschchens.

- **Dieses Fläschchen benutzen** schaltet das Fläschchen ein oder aus. Die Regel bleibt.
- **Taste** kommt aus den Spieleinstellungen. Benutzt das Spiel eine Maustaste oder eine Tastenkombination, kann AutoPot sie nicht drücken: Belege im Spiel eine einfache Taste und wähle hier dieselbe.
- **Drücken, wenn eines davon zutrifft**: Eine erfüllte Bedingung genügt. **Bedingung hinzufügen** bietet Grenzen für Leben, Mana und Energieschild, erlittenen Schaden, schädliche Effekte wie **Einfrierung** oder **Bluten**, Gegner in der Nähe, Bewegung, einen Timer, Füllungen und andere Fläschchen.
- **Aber nur, solange all das zutrifft**: zusätzliche Bedingungen, die alle erfüllt sein müssen.
- **Erweitert**: **Nutzungen für Sie selbst behalten**, **Mindestzeit zwischen Nutzungen**, **Drücken, während ein anderes heilt**.
- **Für alle Fläschchen: kürzester Abstand**: die Pause zwischen zwei beliebigen Tastendrücken.

Manche einzigartigen Fläschchen können dich im falschen Moment töten. AutoPot markiert sie als **Gefährlich** und lässt sie aus, bis du auf **Erlauben** klickst. Tinkturen werden angezeigt, aber nie gedrückt.

<a name="autopot-tiles"></a>

### Warum ein Fläschchen nicht gedrückt wird

| Die Kachel sagt | Was zu tun ist |
|---|---|
| **Keine Regel** | Klicke auf **Automatisch einrichten** oder füge eine Bedingung hinzu |
| **Keine Taste** | Belege im Spiel eine Taste für das Fläschchen oder wähle hier eine |
| **Aus** | Hake **Dieses Fläschchen benutzen** an |
| **Braucht Erlaubnis** | Das Fläschchen ist gefährlich. Erlaube es nur, wenn du weißt, was es tut. |
| **Angehalten** | Lies die Zeile oben: Stadt, Tippen, anderes Fenster, gerade angekommen |
| **Zu wenig Füllungen**, **Wartet**, **Läuft**, **Heilt** | Normal. Das Fläschchen hat noch keine Füllungen oder wird gerade nicht gebraucht. |
| **Keine Reaktion** | Das Spiel hat nicht reagiert. Prüfe, ob im Spiel dieselbe Taste belegt ist. |
| **Keine Wirkung** | Zweimal ohne sichtbare Wirkung gedrückt. Es pausiert bis zum nächsten Gebiet. |
| **Keine Daten** | Das Programm kann das Fläschchen gerade nicht lesen. Betritt das Spiel und warte einen Moment. |

**AutoPot → Protokoll** zeigt die letzten 32 Tastendrücke und Trennungen mit dem Grund. **Kopieren** kopiert sie für den Support.

<a name="auto-disconnect"></a>

### Auto-Trennung

Wenn der Charakter im Begriff ist zu sterben, kann AutoPot die Verbindung des Spiels kappen. Du landest auf dem Anmeldebildschirm.

1. Öffne **AutoPot → Auto-Trennung**.
2. Schalte **Automatisch trennen** ein. Es ist standardmäßig aus und wirkt nur, solange AutoPot an ist.
3. Hake die Grenzen an, die du brauchst: **Leben unter**, **Leben unter, in Punkten**, **Energieschild unter**, **Leben und Schild zusammen unter**, **Innerhalb einer Sekunde verloren**. **Leben unter** ist zunächst angehakt, bei 25 %. Jede kann allein auslösen.
4. **Aber nur, wenn kein Lebensfläschchen helfen kann** lässt es warten, solange ein Lebensfläschchen noch eine Nutzung hat.

Halte die Grenze unter der deines Notfall-Fläschchens, damit das Fläschchen zuerst seine Chance bekommt.

Um von Hand zu trennen, lege eine Taste unter **Konfiguration → Schnelltasten → AutoPot: jetzt trennen** fest. Sie wirkt auch bei ausgeschaltetem AutoPot, aber nur, solange das Spiel im Vordergrund ist und du nicht tippst. **Test: jetzt trennen** trennt dich wirklich. Beides wird in Städten und Verstecken abgelehnt.

**Was es nicht kann**

- Ein großer Treffer kann dich trotzdem töten: Ein Treffer, den der Server gezählt hat, lässt sich nicht rückgängig machen.
- Bei schlechter Verbindung kann der Charakter ein paar Sekunden länger im Spiel bleiben.
- Du verlierst das Gebiet und brauchst ein Portal zurück.
- Es funktioniert nicht, wenn das Spiel über IPv6 verbunden ist. Das Programm sagt es dann.

Lief der Handel, bleibt er nach einer Notfalltrennung gestoppt, bis du auf **Fortsetzen** klickst.

<a name="radar"></a>

## Radar

Das Radar zeichnet den Aufbau des Gebiets, Monster, Truhen, Liga-Objekte und Routen über die Spielkarte. Es gehört zu POE1Fixer und braucht einen bezahlten Schlüssel, den **Kaufmodus** **Erinnerung** und einen Charakter im Spiel.

- An oder aus: **Radar → Allgemein → Radar aktivieren** (standardmäßig an). Eine Taste kannst du unter **Konfiguration → Schnelltasten → Radar umschalten** festlegen.
- **In Stadt und Versteck ausblenden** ist standardmäßig an: Dort wird nichts gezeichnet.

| Einstellung unter **Allgemein** | Was sie tut | Voreinstellung |
|---|---|---|
| **Auf der großen Karte zeichnen** | Zeichnet auf der ganzen Karte | An |
| **Auf der Minimap zeichnen** | Zeichnet auf der Minimap in der Ecke | An |
| **Begehbares Gelände anzeigen** | Der Aufbau des Gebiets; **Stil** ist **Umriss** oder **Gefüllt** | An, **Umriss** |
| **Routen zeichnen** | Laufwege zu Dingen, für die eine Route eingeschaltet ist; **Maximale Routen** begrenzt ihre Anzahl | An, 6 |
| **Orientierungspunkte anzeigen** | Markiert Bosse, Begegnungen und Ausgänge, die zu deinen Zielen passen | An |
| **Nicht anvisierbare Monster ausblenden**, **Monster ohne Leben ausblenden**, **Inaktive Legion-Monster ausblenden** | Hält die Karte sauber | An |
| **Nur Monster in Ihrer Nähe zeichnen** | Blendet Monster aus, die weiter weg sind als der Radius daneben | Aus |

**Eigenständiges Panel** ist ein separates Kartenfenster des Radars. Standardmäßig erscheint es **Wenn die Karte nicht verfügbar ist**; wähle **Immer** oder **Aus**, um das zu ändern.

Stehen die Symbole neben denen des Spiels, öffne **Erweitert: Kartenkalibrierung** und ändere den Maßstab oder die Position. **Kalibrierung zurücksetzen** stellt die Ausgangswerte wieder her.

<a name="radar-icons"></a>

### Symbole

**Radar → Symbole** hat für jede Art von Objekt eine Zeile: Monster nach Seltenheit, Truhen, Liga-Mechaniken, NPCs, Spieler, Questobjekte, Ausgänge und mehr.

- **Anzeigen** schaltet die Art ein oder aus.
- **Symbol**, **Größe** und **Farbe** ändern ihr Aussehen.
- **Beschriftung** schreibt den Namen daneben.
- **Route** zeichnet einen Weg zu den nächstgelegenen.

**Eigene Symbole des Spiels verwenden** (standardmäßig an) zeichnet Liga-Mechaniken und Questobjekte mit den Bildern des Spiels. Nimm den Haken weg, um die Symbole aus der Tabelle zu verwenden. **Alle Größen setzen auf** mit **Auf alle anwenden** ändert alle Größen auf einmal.

<a name="radar-targets"></a>

### Ziele

Ein Ziel markiert eine bestimmte Sache: ein Monster, ein Objekt oder einen Teil der Karte.

1. Öffne **Radar → Ziele** in der Nähe der Sache, die du markieren willst.
2. Suche sie in der Liste "Umgebung" und klicke auf +. Du kannst auch oben auf + klicken und das **Pfadmuster** selbst eintippen.
3. Gib ihm einen Namen, ein Symbol und eine Farbe. Hake **Eine Route zeichnen** an, wenn du einen Weg dorthin willst.
4. Wähle unter **Gilt in** **Jedes Gebiet**, **Aktuelles Gebiet** oder ein anderes Gebiet.

**Ignorieren (ausblenden statt markieren)** blendet die Sache aus. Nimm den Haken bei **Aktiviert** weg, um ein Ziel abzuschalten, ohne es zu löschen.

<a name="quest-guide"></a>

### Quest-Führer

Der Quest-Führer leitet dich mit Routen auf der Karte durch die Kampagne: rot zur Story, gelb zu lohnenden Nebenzielen (passive Fertigkeitspunkte, Labyrinth-Prüfungen), grau zu solchen, die du überspringen kannst.

- An oder aus: **Radar → Quest-Führer → Quest-Führer aktivieren** (standardmäßig an). Das Radar muss an sein.
- **Lohnende Nebenziele anzeigen** ist an, **Verzichtbare Ziele anzeigen** ist standardmäßig aus.
- **Erledigtes laut Quest-Log überspringen** liest das Questlog des Spiels und lässt abgeschlossene Ziele weg.
- **Unerforschte Ausgänge raten** zeichnet gestrichelte Routen zu unbekannten Ausgängen, bis der richtige gefunden ist.
- **Quests in der Spielliste einrahmen** rahmt die Quests rechts auf dem Bildschirm in denselben Farben ein. **Reihenfolge anzeigen** nummeriert sie.
- **Maximale Führer-Wege** ist standardmäßig 3.

Der Fortschritt wird für jeden Charakter gemerkt. Zeigt der Führer den falschen Schritt, nutze **Vorheriger Schritt** und **Nächster Schritt**. Um hinter ein Ziel zurückzugehen, das du schon erledigt hast, nimm zuerst den Haken bei **Erledigtes laut Quest-Log überspringen** weg. **Fortschritt dieses Charakters zurücksetzen** beginnt von vorn. **Gelernte Ausgänge vergessen** löscht die gemerkten Ausgänge.

<a name="radar-status"></a>

### Das Radar zeigt nichts

Öffne **Radar → Status** und lies die Zeilen **Radar**, **Gelände** und **Spielkarte**.

| Was dort steht | Was zu tun ist |
|---|---|
| "liest nicht (ausgeschaltet)" | Hake **Radar aktivieren** an |
| "liest nicht (nicht im Spiel)" | Betritt das Spiel mit einem Charakter |
| "liest nicht (WGC-Kaufmodus liest keinen Spielspeicher)" | Stelle den **Kaufmodus** auf **Erinnerung** |
| "pausiert, solange ein Handel läuft" | Warte, bis der Kauf oder das Einlagern endet |
| "für diese Spielversion nicht verfügbar" | Warte auf ein Update von POE1Fixer. Bis dahin benutzt das Radar sein eigenes Panel. |
| "Gebietsdaten nicht erkannt (Spiel gepatcht?)" | Warte auf ein Update von POE1Fixer |
| Alles wird gelesen, aber du siehst nichts | Du bist vielleicht in einer Stadt oder einem Versteck, während **In Stadt und Versteck ausblenden** an ist, oder beide Kartenoptionen sind aus |

<a name="smoother"></a>

## Glättung

Die **Glättung** (Smoother) verändert Dateien des Spiels auf deiner Festplatte: weniger Effekte, mehr FPS, andere Farben. Spieldateien zu verändern ist deine eigene Entscheidung und dein eigenes Risiko. Wir versprechen nicht, dass irgendein Patch für dein Konto sicher ist.

So wendest du Patches an:

1. Starte das Spiel nach einem Spielupdate einmal, damit das Update abgeschlossen wird. Schließe dann Path of Exile.
2. Öffne die **Glättung**. Klicke unter **Spieldateien** auf **Ordner...** und wähle den Ordner des Spiels, oder auf **Datei...** und wähle `Content.ggpk` (eigenständiges Spiel) oder `_.index.bin` im Ordner `Bundles2` (Steam). Das eigenständige Spiel hat keine `_.index.bin`.
3. Hake die Patches an. Das Zahnrad neben einem Patch öffnet seine Optionen.
4. Klicke auf **Ausgewählte Patches anwenden** und warte, bis **Erledigt** erscheint. Sind die Dateien ungepatcht, wird zuerst eine Sicherung angelegt.
5. Starte das Spiel.

So gehst du zurück:

1. Schließe das Spiel.
2. Klicke auf **Änderungen rückgängig machen**. Damit werden die Originaldateien aus der Sicherung zurückgeholt.

Beim Anwenden kommen Patches hinzu, es wird nie einer entfernt. Um einen einzelnen Patch loszuwerden, klicke zuerst auf **Änderungen rückgängig machen**, hake dann die Patches an, die du behalten willst, und klicke auf **Ausgewählte Patches anwenden**.

Ein Spielupdate kann die Patches entfernen. Wende sie dann erneut an. Das Programm lehnt eine Sicherung ab, die nicht zur neuen Version des Spiels passt.

**Sicherung löschen** entfernt das gespeicherte Original. Ohne sie kann **Änderungen rückgängig machen** die Patches nicht zurücknehmen, klicke also nicht darauf, solange Patches angewendet sind.

<a name="smoother-patches"></a>

### Was die einzelnen Patches tun

| Patch | Wirkung |
|---|---|
| **Mod-Färbung** | Färbt Namen und Modifikatoren im Spiel nach deiner Wahl |
| **Zoom entsperren** | Lässt die Kamera weiter wegfahren; der Schieberegler daneben legt fest, wie weit |
| **Karte aufdecken** | Entfernt den Nebel des Krieges von der Minimap; sein Zahnrad stellt die Farben ein |
| **Effektentfernung (Epk)** | Entfernt Effektdateien für weniger Durcheinander und mehr FPS |
| **Nebel entfernen** | Entfernt Nebel |
| **Env. Partikel entfernen** | Entfernt Staub, Asche und andere schwebende Partikel |
| **Schatten entfernen** | Schaltet Schatten ab |
| **Beleuchtung entfernen** | Macht das Licht flach und gleichmäßig |
| **Leichen entfernen** | Leichen werden nicht gezeichnet |
| **Delirium-Nebel entfernen** | Entfernt den Nebel des Deliriums |
| **Alle Partikel entfernen** | Entfernt fast alle Partikel |
| **Fertigkeitseffekte filtern** | Entfernt die Effekte der Fertigkeiten, die du wählst |
| **3D-Welt deaktivieren (Black Screen)** | Zeichnet nur die Oberfläche, für die höchsten FPS |
| **HP-Leiste anzeigen** | Monster zeigen immer ihre Lebensleiste |

**Mod-Färbung** und **Fertigkeitseffekte filtern** brauchen einmal die Listen des Spiels: Klicke bei geschlossenem Spiel auf **Spieldaten laden**. Alle Patches sind aus, bis du sie anhakst.

**3D-Welt deaktivieren (Black Screen)** blendet mehr aus, als du willst? Sein Zahnrad listet die Dateitypen auf, die er leert, und zunächst sind alle angehakt. Nimm den Haken bei `.dds` weg, um die Bilder der Oberfläche zu behalten, bei `.wav` und `.ogg`, um den Ton zu behalten. Klicke dann auf **Änderungen rückgängig machen** und wende erneut an.

<a name="smoother-problems"></a>

### Probleme mit der Glättung

| Was du siehst | Was zu tun ist |
|---|---|
| "Das Spiel läuft" | Schließe das Spiel vollständig und versuche es erneut |
| "Content.ggpk / Bundles2\_.index.bin wurde in diesem Ordner nicht gefunden" | Wähle den Ordner, in dem das Spiel installiert ist |
| "Falsches Spiel?" | Du hast Path of Exile 2 gewählt. Wähle den Ordner von Path of Exile 1. |
| Das Spiel lädt nach jedem Anwenden seine Dateien neu herunter | Schließe das Spiel, repariere die Spieldateien (unten), starte das Spiel einmal, schließe es und wende erneut an. Geht es so weiter, installiere das Spiel neu. |
| Nach **Mod-Färbung** lädt der Item-Filter nicht | Der Filter sucht nach Gegenstandsnamen, die du geändert hast. Entferne die gefärbten Gegenstände aus **Mod-Färbung** und behalte die Farben der Modifikatoren. Klicke auf **Änderungen rückgängig machen** und wende erneut an. |
| Im Spiel hat sich nichts geändert | Prüfe, ob der gewählte Ordner das Spiel ist, das du startest, und ob die Patches angehakt waren. Ein Spielupdate entfernt sie: Wende erneut an. |
| "Es wurde keine Sicherung erstellt" | Die Dateien sind bereits gepatcht. Repariere die Spieldateien (unten) und klicke dann auf **Backup erstellen**. |
| **Änderungen rückgängig machen** verweigert, oder das Spiel startet nicht | Repariere die Spieldateien |

So reparierst du die Spieldateien:

- Steam: Rechtsklick auf das Spiel, Eigenschaften, Installierte Dateien, Spieldateien auf Fehler überprüfen.
- Epic: Nutze „Überprüfen" (Verify) im Launcher.
- Eigenständiges Spiel: Führe `PackCheck.exe` aus dem Spielordner aus und starte dann das Spiel, damit es das Gefundene repariert.

<a name="limited-user"></a>

## Eingeschränkter Benutzer

Dieser Tab startet Path of Exile unter einem eigenen Windows-Konto, das keinen Zugriff auf den Ordner von POE1Fixer hat. So kann das Spiel deine anderen Programme nicht durchsuchen. Die Seite selbst heißt **Eingeschränkter Benutzer**. Wir empfehlen ihn, wenn du das Programm ohne Handel nutzt. Es ist eine zusätzliche Vorsichtsmaßnahme, kein Versprechen, und gegen einen Bann wegen automatischen Handels hilft es nicht.

1. Lege POE1Fixer in einen eigenen Ordner. Er darf nicht das Stammverzeichnis eines Laufwerks, ein Windows-Ordner, Desktop, Downloads oder Dokumente sein, und das Spiel darf nicht darin liegen.
2. Öffne **Eingeschränkter Benutzer**, klicke auf **Neu erstellen** und tippe einen **Benutzername** und zweimal ein **Passwort** ein.
3. Wähle das Konto unter **Benutzer auswählen**.
4. Klicke auf **Durchsuchen** und wähle die Datei des Spiels. Bei Steam wähle `steam.exe` und beende zuerst Steam vollständig (Symbol im Infobereich, Beenden).
5. Klicke auf **Spiel starten**.

**Benutzer auswählen** listet nur die hier erstellten Konten auf. Dein eigenes Windows-Konto ist nicht darin, die Liste ist also zunächst leer.

Die Zeile **Erkannter Spielprozess:** sagt, ob das laufende Spiel das eingeschränkte Konto benutzt. Die Zeile **Letzter Start:** erklärt einen fehlgeschlagenen Start.

Um ihn nicht mehr zu nutzen, starte das Spiel auf die gewohnte Weise. **Löschen** entfernt das gewählte Konto; sein Profilordner bleibt auf der Festplatte. **Alle verwalten** listet die Windows-Konten auf. Lösche keine Konten, die du nicht erstellt hast.

Sagt **Spiel starten**, dass der Ordner nicht geeignet ist, verschiebe POE1Fixer oder das Spiel, wie es die Meldung verlangt.

<a name="plugins"></a>

## Plugins

Plugins fügen POE1Fixer Funktionen hinzu. Plugins von POE2Fixer funktionieren hier nicht.

1. Öffne **Plugins → Katalog** und klicke bei dem gewünschten Plugin auf **Installieren**. Es startet sofort.
2. Öffne **Plugins → Installiert**, wähle es aus und richte es unter **Plugin-Einstellungen** ein.

| Steuerelement | Was es tut |
|---|---|
| **Plugins ausführen** | Schaltet alle Plugins ein oder aus |
| **Aktivieren** | Schaltet ein Plugin ein oder aus |
| **Eingaben erlauben** | Lässt das Plugin im Spiel Tasten drücken und klicken. Aus, bis du den Haken setzt. |
| **Neu starten** | Startet das Plugin erneut, auch nach wiederholten Fehlern |
| "Auf … aktualisieren", **Reparieren** | Installiert eine neue oder frische Kopie; deine Einstellungen bleiben erhalten |
| **Entfernen** | Löscht das Plugin; seine Einstellungen bleiben erhalten |
| **Neu einlesen**, **Plugin-Ordner öffnen** | Für Plugins, die du selbst in den Ordner gelegt hast |

Ein Plugin ist ein Programm eines anderen Autors. Installiere nur Plugins von Autoren, denen du vertraust.

Funktioniert ein Plugin nicht, öffne bei ihm **Letzte Logeinträge**. "Nach Fehlern gestoppt" heißt, dass es mehrmals fehlgeschlagen ist: Klicke auf **Neu starten** und sieh dann nach einem Update.

Um ein eigenes Plugin zu schreiben, fange beim Plugin "SDK Example" im Katalog an.

<a name="passive-tree-planner"></a>

### Passive Tree Planner

Dieses Plugin zeigt einen Path-of-Building-Build auf dem passiven Fertigkeitenbaum des Spiels.

1. Installiere "Passive Tree Planner" unter **Plugins → Katalog**.
2. Öffne seine **Plugin-Einstellungen** und die Seite "Builds". Füge einen Exportcode aus Path of Building, einen Link von pobb.in, pastebin.com oder poe.ninja oder einen Link zum passiven Baum von pathofexile.com ein. Klicke auf "Import".
3. Öffne im Spiel den passiven Fertigkeitenbaum.

Was du siehst: Grüne Ringe sind Punkte, die du nehmen sollst, die Zahlen geben die Reihenfolge an, rote Ringe sind Punkte, die du zurücksetzen sollst, orange Ringe sind Meisterschaften mit einem anderen Effekt als im Build.

- Ein Build mit mehreren Bäumen folgt deiner Stufe, solange "Automatic" und "Follow my level" an sind. Klicke in der Tabelle auf einen Baum, um ihn selbst zu wählen.
- Solange der passive Baum geschlossen ist, wird nichts gezeichnet.
- Punkte der Cluster-Juwelen werden nicht angezeigt. Punkte, die du geplant, aber nicht übernommen hast, zählen nicht.
- "The tree data does not match the game" nach einem Patch: Klicke auf der Seite "Status" auf "Update tree data".

Zum Abschalten nimm den Haken bei **Aktivieren** weg.

<a name="configuration"></a>

## Konfiguration

Öffne **Konfiguration → Allgemein**.

- **Sprache**: Englisch, Deutsch, Spanisch, Französisch, Japanisch, Koreanisch, Portugiesisch (Brasilien), Russisch oder Thai. Sie wirkt sofort.
- **Design**: die Farben des Programms.
- **Schnittstellenskala**: 80 bis 200 %. **Zurücksetzen** stellt 100 % wieder her.

<a name="hotkeys"></a>

### Schnelltasten

Öffne **Konfiguration → Schnelltasten**.

| Aktion | Voreinstellung |
|---|---|
| **Stoppen Sie alle Trades** | F12 |
| **Programmfenster ein-/ausblenden** | Einfg (Insert) |
| **Radar umschalten** | nicht belegt |
| **AutoPot umschalten** | nicht belegt |
| **AutoPot: jetzt trennen** | nicht belegt |

Klicke auf die Taste und drücke eine neue; halte Strg, Umschalt oder Alt für eine Kombination. Esc bricht ab. Das Kreuz neben der Taste leert sie. Es funktionieren nur Tastaturtasten. Eine Taste tut nur eines: Gibst du eine belegte Taste einer anderen Aktion, verliert die erste sie.

Die Tasten wirken überall in Windows, nicht nur im Spiel. F12 in deinem Browser stoppt also auch den Handel.

Hast du die Taste für das Programmfenster gelöscht, klicke auf das POE1Fixer-Symbol neben der Windows-Uhr: Es zeigt das Fenster wieder an.

<a name="settings-files"></a>

### Einstellungen, anderer PC, Zurücksetzen

Alle Einstellungen und Suchen liegen im Ordner `Configs` neben dem Programm. Ein Update behält ihn.

- **Anderer PC oder ein neuer Ordner.** Schließe das Programm und kopiere den Ordner `Configs` in den neuen Programmordner. Auf einem anderen PC trage den Lizenzschlüssel und die Cookies neu ein: Sie werden nur für einen PC gespeichert. Ein Schlüssel ist nicht an einen PC gebunden, läuft aber immer nur auf einem PC gleichzeitig.
- **Bei null anfangen.** Schließe das Programm und benenne den Ordner `Configs` um. Beim nächsten Start gelten die Standardeinstellungen.

Schicke diesen Ordner nie an jemanden. Er enthält deinen gespeicherten Schlüssel und deine Cookies.

<a name="updates"></a>

### Aktualisierungen

- **Konfiguration → Allgemein → Aktualisierungen → Suchen Sie nach Updates** sucht nach einer neuen Version. Gibt es eine, wird auch die Version am rechten Ende der Tab-Leiste zu einem Knopf.
- Klicke auf **Aktualisieren**, warte auf den Download und dann auf **Installieren und neu starten**. Das Programm startet neu; starte deine Suchen erneut.
- **Suchen Sie beim Start nach Updates** ist standardmäßig an. Nimm den Haken weg, um die Prüfung abzuschalten.
- "Aktualisierung erforderlich" heißt, dass das Programm sich ohne die neue Version nicht anmelden kann.

Lade nach einem Update auch die Browser-Erweiterung neu; siehe [Erweiterung aktualisieren](POE1-Trade-Bridge-DE#update).

<a name="help"></a>

## Fehlersuche

| Problem | Was zu tun ist |
|---|---|
| Das Programm startet nicht oder schließt sich sofort | Siehe [Das Programm startet nicht](#does-not-start) |
| Das Programmfenster ist weg | Drücke Einfg (Insert) oder die Taste, die du für **Programmfenster ein-/ausblenden** gewählt hast. Oder klicke auf das POE1Fixer-Symbol neben der Windows-Uhr. |
| Das Stecker-Symbol ist rot | Starte das Spiel. Läuft es, klicke auf das Symbol, klicke auf **Aktualisieren** und wähle den Prozess. |
| Das Stecker-Symbol bleibt gelb | Halte die Maus darauf und lies den Grund; siehe [Verbindung zum Spiel](#game-connection) |
| Ein Tab ist gesperrt oder grau | Siehe [Das Hauptfenster](#main-window) |
| Es wird nichts gekauft | Siehe [Es wird nichts gekauft](#nothing-is-bought) |
| Die rote Zeile "Handel gestoppt" | Siehe [Der Handel hat von selbst gestoppt](#trade-stopped) |
| AutoPot drückt nicht | Siehe [Warum ein Fläschchen nicht gedrückt wird](#autopot-tiles) |
| Das Radar ist leer | Siehe [Das Radar zeigt nichts](#radar-status) |
| Es lief, bis ein Spielpatch kam | Warte auf ein Update von POE1Fixer. Der Handel kann in der Zwischenzeit mit dem **Kaufmodus** **WGC** funktionieren. |

<a name="does-not-start"></a>

### Das Programm startet nicht

1. Entpacke das ganze Archiv in einen neuen Ordner. Aus dem Archiv heraus funktioniert das Programm nicht.
2. Sieh im Antivirenprogramm nach, auch im Windows Defender. Hat es eine Datei entfernt, füge den Programmordner zu seinen Ausnahmen hinzu und entpacke das Archiv erneut. Der Defender kann sich wieder von selbst einschalten.
3. Starte den PC neu und dann `POE1Fixer.exe`. Erlaube die Administratorrechte.
4. "could not start its graphics" heißt: Aktualisiere den Treiber der Grafikkarte.

Schließt es sich immer noch, nenne dem Support deine Windows-Version, das Antivirenprogramm und den genauen Wortlaut der Meldung.

<a name="sign-in-problems"></a>

### Probleme bei der Anmeldung

| Titel der Meldung | Was zu tun ist |
|---|---|
| "Kein Lizenzschlüssel eingegeben" | Füge den Schlüssel ein und klicke auf **Bezahlt**. Ohne Schlüssel klicke auf **Kostenlos**. |
| "Dieser Lizenzschlüssel wird nicht erkannt" | Kopiere den Schlüssel noch einmal aus deinem Kauf, ohne Leerzeichen |
| "Ihre Lizenz ist abgelaufen" | Verlängere sie oder klicke auf **Kostenlos** |
| "Dieser Lizenzschlüssel ist eingefroren", "Dieser Lizenzschlüssel ist gesperrt", "Schlüssel deaktiviert", "Dieser PC ist blockiert" | Wende dich an den Support |
| "Ihre PC-Uhr ist falsch" | Öffne in Windows Datum und Uhrzeit und schalte "Uhrzeit automatisch festlegen" ein |
| "Keine Verbindung zum Server" | Deine Lizenz ist in Ordnung. Prüfe Internet, VPN, Proxy und Firewall. |
| "Der Server hat nicht geantwortet", "Der Server konnte Sie nicht anmelden", "Der Dienst ist vorübergehend nicht verfügbar" | Mit deinem Schlüssel ist alles in Ordnung. Versuche es in ein paar Minuten erneut. |
| "Es konnte keine sichere Verbindung hergestellt werden", "Die Verbindung ist nicht vertrauenswürdig" | Schalte das HTTPS-Scannen im Antivirenprogramm, einen Proxy oder ein VPN für POE1Fixer aus |
| "Die kostenlose Version ist ausgeschaltet" | Melde dich mit einem Schlüssel an oder versuche es später |
| "Ein Update ist erforderlich" | Installiere das angebotene Update |
| "Das angebotene Update konnte nicht verifiziert werden" | Lade POE1Fixer neu von [poefixer.trade](https://poefixer.trade/download/latest?product=poe1) herunter |
| "Der Server und POE1Fixer konnten sich nicht einigen" | Versuche es gleich noch einmal. Geht es so weiter, lade die neueste Version herunter. |
| "This key is now in use on another computer" (dieser Schlüssel wird jetzt auf einem anderen Computer benutzt) | Ein Schlüssel führt immer nur ein Programm gleichzeitig aus, POE1Fixer und POE2Fixer zusammengenommen. Der neueste Start schließt den älteren. Schließe das andere Programm oder den anderen PC und starte erneut. |
| "Die Hardware-ID dieses PCs konnte nicht gelesen werden" | Schließe das Programm, klicke mit rechts darauf und wähle "Als Administrator ausführen" |
| "Die Anmeldung konnte nicht gestartet werden", "Die Anmeldung wurde abgelehnt" | Versuche es erneut und starte das Programm neu. Geht es so weiter, schicke dem Support den Code aus der Meldung. |

**Versuchen Sie es erneut** wiederholt die Anmeldung.

<a name="game-connection"></a>

### Verbindung zum Spiel

| Der Grund im Stecker-Symbol | Was zu tun ist |
|---|---|
| "diese Spielversion wird noch nicht unterstützt" | Das Spiel wurde gepatcht. Warte auf ein Update von POE1Fixer. |
| "Windows hat den Zugriff auf den Prozess verweigert" | Starte POE1Fixer als Administrator |
| "seine Module können noch nicht gelesen werden" | Beim Start des Spiels für ein paar Sekunden normal |
| "der ausgewählte Prozess ist nicht das Spiel" | Klicke auf das Symbol und wähle **Automatisch (empfohlen)** |
| "der Prozess wurde beendet" | Starte das Spiel neu |

Das Stecker-Symbol ist grün, aber im Spiel ist nichts zu sehen: Stell das Spiel in seinen Grafikoptionen auf "Windowed Fullscreen" (Fenster-Vollbild). Im exklusiven Vollbild kann nichts darüber gezeichnet werden.

<a name="nothing-is-bought"></a>

### Es wird nichts gekauft

Prüfe in dieser Reihenfolge:

1. Das Stecker-Symbol ist grün und der Charakter steht im Spiel.
2. Die Suche zeigt **Überwachung**. Zeigt sie eine Wartezeit, warte. Ist sie **Gestoppt**, klicke auf Play.
3. Es gibt keine rote Zeile "Handel gestoppt". Gibt es eine, behebe den Grund und klicke auf **Fortsetzen**. **Pausiert** braucht einen Stopp und einen neuen Start; siehe [Die Suchliste](#search-list).
4. Öffne die Suche im Browser. Erscheinen wirklich neue Angebote? Ein seltener Gegenstand kann stundenlang ausbleiben.
5. Das Zahnrad der Suche: Die **Gewinnfilter** lassen die Währung und den Preis zu.
6. **Handel → Ausgabelimits**: Keine Regel zeigt **ERREICHT**.
7. Die Währung liegt im Inventar des Charakters, nicht nur in der Truhe. Der Charakter hat Gold für die Reisen und freien Platz und spielt in der Liga der Suche.
8. Der Browser oder die Cookies verwenden dasselbe Konto wie das Spiel.
9. Öffne die **Handelsprotokolle**. **Begehrt**, **Teleport fehlg.** und **Kauf fehlgeschlagen** bedeuten meist, dass andere Käufer schneller waren; das ist bei billigen und beliebten Gegenständen normal. Gar keine Einträge heißen, dass die Suche nichts gefunden hat oder nicht verbunden ist.

<a name="trade-stopped"></a>

### Der Handel hat von selbst gestoppt

Eine rote Zeile "Handel gestoppt" nennt den Grund. Behebe ihn und klicke dann daneben auf **Fortsetzen**.

| Grund | Was zu tun ist |
|---|---|
| "Konto-Einschränkung (Charakterstufe unter 25)" | Handle mit einem Charakter der Stufe 25 oder höher |
| "Vorrat voll" | Schaffe Platz, füge Tabs hinzu oder wähle **Benutzen Sie einen beliebigen freien Tab** |
| "Ablegen in den Vorrat schlägt wiederholt fehl" | Prüfe, ob die Truhe im Versteck steht und ob es die Tab-Namen unter **Ziel-Stash-Tabs** noch gibt |
| "Erneute Anmeldung fehlgeschlagen" | Melde dich selbst im Spiel an |
| "Notfalltrennung" | AutoPot hat den Charakter getrennt. Betritt das Spiel erneut. |
| "Sicherheitsstopp" | Lies die letzten Zeilen der **Systemprotokolle** für den Grund |

Ein Fenster "Falsches Konto" bedeutet, dass der Browser oder die Cookies zu einem anderen Konto gehören als das Spiel. Melde dich auf der Handelsseite mit demselben Konto an und starte die Suchen neu.

<a name="trade-errors"></a>

### Fehler der Handelsseite

| Meldung | Was zu tun ist |
|---|---|
| "Sitzungscookie erforderlich", "POESESSID fehlt" | Klicke auf **Einstellungen öffnen** und trage die POESESSID ein. Siehe [Handels-Cookies](POE1-Trade-Cookies-DE). |
| "Ihre Sitzung auf der Handelsseite ist ungültig oder abgelaufen" | Melde dich erneut auf der Handelsseite an und kopiere eine frische POESESSID |
| "Warten: …s" unter **Zustand** (Ratenlimit) | Die Handelsseite bittet um eine Pause. Warte, bis die Zeit abläuft; die Suchen laufen von selbst weiter. Führe weniger Suchen gleichzeitig aus: Die Seite erlaubt etwa 20 Live-Suchen pro Konto, und im Browser geöffnete Suchen zählen mit. |
| "Die Verbindung ist nach 5 Versuchen fehlgeschlagen" | Die Sitzung ist vermutlich beendet. Melde dich erneut auf der Handelsseite an, kopiere eine frische POESESSID und klicke auf Play. |
| "Konnte nicht hinzugefügt werden", "Nicht gespeichert" | Füge die Adresse einer Suche auf der Handelsseite von Path of Exile 1 ein. Führe die Suche dort zuerst aus: Dann enthält die Adresse `/trade/search/`, die Liga und einen langen Code. Ein Link von Path of Exile 2 passt nicht. |
| "Dieser Link ist unvollständig oder beschädigt" | Kopiere die ganze Adresse erneut aus dem Browser und füge sie mit dem Stift-Knopf ein |
| "Zu lang" | Entferne auf der Handelsseite einige Filter und kopiere die Adresse erneut |
| HTTP 403 | Bestehe die Browserprüfung der Seite und trage dann frische Cookies ein |
| HTTP 404 | Die Suche oder die Liga gibt es nicht mehr. Erstelle eine neue Suche. |
| "Die Handelsseite unter … war nicht erreichbar" | Prüfe die Seite im Browser, dann Firewall, Antivirenprogramm und VPN |
| "Browser-Erweiterung ist nicht verbunden", "Trade Bridge-Erweiterung veraltet" | Siehe [Hilfe zu Trade Bridge](POE1-Trade-Bridge-DE#help) |
| "Die TLS-Clientbibliothek fehlt" | Das Antivirenprogramm hat vielleicht eine Datei entfernt. Entpacke POE1Fixer erneut. |

<a name="update-errors"></a>

### Fehler beim Aktualisieren

| Meldung | Was zu tun ist |
|---|---|
| "Der Update-Server konnte nicht erreicht werden" | Prüfe die Verbindung und versuche es erneut |
| "Der Download ist beschädigt" | Versuche es erneut |
| "Nicht genügend freier Speicherplatz" | Schaffe Platz auf der Festplatte |
| "Das Update ist fehlgeschlagen und die vorherige Version wurde wiederhergestellt" | Du kannst weitermachen. Versuche es später oder lade das Programm von [poefixer.trade](https://poefixer.trade/download/latest?product=poe1) herunter. |
| "POE1Fixer.exe konnte nicht wiederhergestellt werden" | Benenne `POE1Fixer.exe.bak` in `POE1Fixer.exe` um |

<a name="ask-for-help"></a>

### Um Hilfe bitten

Der Support antwortet auf [Discord](https://discord.gg/ysg64jfG62). Schreibe:

- dass du POE1Fixer verwendest, und die Version vom rechten Ende der Tab-Leiste;
- was du getan hast, was du erwartet hast und was passiert ist;
- den genauen Wortlaut der Meldung und die Uhrzeit des Problems.

Bei einem Kauf öffne den Eintrag unter **Handelsprotokolle** und schicke sein Ergebnis und seine Schritte. Für alles andere öffne die **Systemprotokolle**, klicke kurz nach dem Problem auf **Exportieren** und schicke die Datei, wenn der Support danach fragt. **Puffergröße** sagt, wie viele Zeilen behalten werden.

Schicke niemals deinen Lizenzschlüssel, Passwörter, Anmeldecodes, die POESESSID oder andere Cookies. Verdecke sie in Screenshots.

<a name="tradenode"></a>

## TradeNode für POE1

TradeNode ist ein eigener Dienst mit eigenem Abonnement. Er führt dein Path-of-Exile-1-Konto für dich: Es braucht kein Programm, kein Spiel und keinen laufenden Computer. Du richtest ihn in einem Web-Panel ein.

Ein POE1Fixer-Schlüssel enthält TradeNode nicht, und TradeNode enthält POE1Fixer nicht. Siehe die [TradeNode-Anleitung](TradeNode-DE).

[Zurück zum Inhalt](#contents) · [Alle Sprachen](Home) · [Trade Bridge für POE1Fixer](POE1-Trade-Bridge-DE) · [Handels-Cookies für POE1Fixer](POE1-Trade-Cookies-DE)
