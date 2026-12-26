# POE2Fixer Benutzerhandbuch

Diese Anleitung gilt für POE2Fixer, das Windows-Programm für Path of Exile 2. In seinen eigenen Menüs nennt sich das Programm POEFixer. Das Programm für Path of Exile 1 ist ein eigener Download mit [eigener Anleitung](POE1Fixer-DE).

[Alle Sprachen](Home) · [Trade Bridge](Trade-Bridge-DE) · [Handels-Cookies](Trade-Cookies-DE) · [TradeNode](TradeNode-DE)

Such dir aus, was du tun willst. Du musst nicht die ganze Anleitung lesen.

<a name="contents"></a>

| Ich möchte … | Öffne |
|---|---|
| Herunterladen, anmelden, Kostenlos oder Bezahlt wählen | [Erste Schritte](#get-the-program) |
| Eine Meldung bei der Anmeldung beheben | [Probleme bei der Anmeldung](#sign-in-problems) |
| Mich im Menü zurechtfinden | [Das Menü](#menu) |
| Gegenstände finden und kaufen | [Handeln](#trade), [erste Suche](#first-search), [alle Handelseinstellungen](#trade-settings) |
| Bei geschlossenem Spiel handeln | [Packages](#packages) |
| In PoE 2 oder PoE 1 bei ausgeschaltetem Computer handeln | [TradeNode](#tradenode) |
| Automatisch mit Währung handeln | [Währungsmarkt](#currency-exchange) |
| Karte, Routen und Belohnungen sehen | [Radar](#radar), [Kampagnenführer](#campaign-guide), [Expedition](#expedition), [Runeshapes](#runeshapes), [Atlas](#atlas) |
| Den Vaal-Tempel planen | [Tempel](#temple) <!-- since 425 --> |
| Lebensbalken und Buffs sehen | [Lebensbalken](#health-bars), [Buff-Symbole](#buff-icons) |
| Fläschchen, Hotkeys und Crafting benutzen | [AutoPot](#auto-pot), [Schnelltasten](#hotkeys), [AutoCraft](#auto-craft) |
| Das Aussehen des Spiels ändern | [Smoother](#smoother), [Effekte ausblenden](#effect-removal), [Spielgrafik](#game-graphics), [Weitere Darstellung im Spiel](#game-others) |
| Plugins hinzufügen | [Plugins](#plugins), [Liste der Plugins](#plugin-list) |
| Sprache, Geschwindigkeit, Preise oder Benachrichtigungen ändern | [Einstellungen](#settings), [Preise](#prices), [Benachrichtigungen](#notifications) |
| Ein Problem lösen oder um Hilfe bitten | [Fehlersuche](#help), [Protokolle und Support](#logs) |

Die Namen in **Fettdruck** sind Knöpfe, Kästchen und Seiten, wie das Programm sie auf Deutsch anzeigt.

<a name="quick-start"></a>

## Schnellstart

1. [Lade POE2Fixer herunter und starte es](#get-the-program), dann [melde dich an](#sign-in), mit deinem Schlüssel oder als **Kostenlos**.
2. Installiere ein angebotenes Update. Solange eines verfügbar ist, ist die Version am rechten Ende der oberen Leiste ein Update-Knopf.
3. Warte, bis die Spieldaten angekommen sind. Beim ersten Start werden sie einmal heruntergeladen; ein Streifen über den Tabs zeigt den Fortschritt ([Spieldaten](#game-data)).
4. Öffne **Konfiguration → Einstellungen**, um die Sprache des Programms und die Textgröße zu wählen. POEFixer erkennt die Sprache des Spiels selbst ([Sprache von Programm und Spiel](#languages)).
5. Für Karte, Lebensbalken und andere Funktionen, die im Spiel angezeigt werden, starte PoE 2 und betritt das Spiel mit deinem Charakter. Stelle das Spiel in seinen eigenen Grafikoptionen auf Fenster-Vollbild (windowed fullscreen).
6. Drücke **Einfg** (Insert), um das Menü ein- oder auszublenden, sofern du die Taste nicht geändert hast.
7. Schalte die Funktion ein, die du brauchst. Fang mit ihren Standardeinstellungen an und ändere nur, was du ändern willst.

Wähle zum Handeln das Setup, das zu dir passt:

| Setup | Was muss offen bleiben? | Anleitung |
|---|---|---|
| Handeln über das Spielfenster | POEFixer und das Spiel | [Handeln](#trade) |
| Packages | POEFixer; auch der Browser, wenn du Trade Bridge benutzt | [Packages](#packages) |
| Gehosteter TradeNode (PoE 2 und PoE 1) | Nichts: Der Dienst kauft weiter, nachdem du das Panel geschlossen und deinen Computer ausgeschaltet hast | [TradeNode](TradeNode-DE) |

Bevor du automatische Käufe startest, öffne **Schnelltasten** und lege eine Taste für **Handel stoppen** fest. Standardmäßig ist keine Taste belegt.

<a name="get-the-program"></a>

## Das Programm holen

1. Lade POE2Fixer [von unserer Website](https://poefixer.trade/download/latest?product=poe2) herunter. Öffnet sich die Website bei dir nicht, nimm es [von GitHub](https://github.com/POEFixer/PoeFixer/releases/latest/download/PoeFixer.zip). Für Path of Exile 1 gibt es ein eigenes Programm, [POE1Fixer](https://poefixer.trade/download/latest?product=poe1).
2. Lege das Programm in einen eigenen Ordner, an einen Ort, an dem Windows es Dateien schreiben lässt. Seine Einstellungen, Protokolle und heruntergeladenen Daten bleiben in diesem Ordner.
3. Starte das Programm und stimme zu, wenn Windows nach Administratorrechten fragt. Ohne sie startet POEFixer nicht.
4. [Melde dich an](#sign-in).

Hast du das Programm als Archiv bekommen, entpacke es zuerst. Starte es nicht aus dem Archiv heraus: Dort könnte es seine Einstellungen nicht behalten.

POE2Fixer ist ein Programm für Windows. Es gibt keine Version für Linux, macOS oder Handys.

<a name="does-not-start"></a>

### Das Programm startet nicht, schließt sich sofort oder wird gelöscht

Gehe diese Schritte der Reihe nach durch. Versuche nach jedem, das Programm neu zu starten.

1. Entpacke das ganze Archiv in einen normalen Ordner und starte das Programm dort. Eine Meldung, dass `Resources\language\en.json` fehlt oder beschädigt ist, hat dieselbe Ursache: Das Programm wurde aus dem Archiv heraus gestartet, oder in seinem Ordner `Resources` fehlen Dateien.
2. Windows Defender oder ein anderes Antivirenprogramm hat die Datei gelöscht oder blockiert sie: Füge den Programmordner zu den Ausnahmen hinzu und lade das Programm dann neu von [poefixer.trade](https://poefixer.trade/download/latest?product=poe2) ([GitHub](https://github.com/POEFixer/PoeFixer/releases/latest/download/PoeFixer.zip)) herunter. Der Defender kann sich nach einem Neustart oder einem Windows-Update wieder selbst einschalten.
3. Installiere das Microsoft Visual C++ Redistributable (x64) von microsoft.com und starte den Computer neu.
4. Lege einen frischen Download in einen neuen, leeren Ordner und starte ihn dort, ohne deine alten Einstellungen.
5. Eine Meldung sagt, dass schon eine andere Kopie läuft: siehe [unten](#second-copy).
6. Eine Meldung sagt, dass das Programm einen Ordner nicht anlegen kann: Verschiebe den ganzen Programmordner an einen normalen Ort, zum Beispiel `C:\POEFixer`, oder erlaube das Programm in der Windows-Sicherheit unter „Überwachter Ordnerzugriff“.
7. Eine Meldung sagt, dass Windows einen nötigen Schritt verweigert hat, und zeigt einen Code: Starte den PC neu, füge den Programmordner zu den Ausnahmen deines Antivirenprogramms hinzu und lade das Programm dann in einen neuen Ordner herunter. Bleibt es dabei, schicke den Code an den Support.
8. Eine Meldung nennt Direct3D 11: Aktualisiere den Grafiktreiber und starte den PC neu. Versagt nur die Grafikkarte, startet das Programm trotzdem, und der Prozessor zeichnet das Overlay. Passiert das bei jedem Start, stelle **Overlay zeichnen mit** unter **Konfiguration → Einstellungen** auf **Prozessor**.

Schließt es sich immer noch, schreibe dem Support: deine Windows-Version, die Programmversion, ob ein Antivirenprogramm an ist, und den genauen Fehlertext. Liegt im Ordner `CrashReports` neben dem Programm eine neue Datei, sag das dazu.

<a name="game-not-found"></a>

### Das Programm findet das Spiel nicht

POE2Fixer findet nur Path of Exile 2. Steam, Epic und der eigenständige Client funktionieren alle. Dafür braucht es keinen Schlüssel.

1. Starte Path of Exile 2. Läuft Path of Exile 1, schließe es: Dieses Programm kann es nicht benutzen, und es gibt keinen Schalter dafür. [POE1Fixer](POE1Fixer-DE) ist ein eigener Download.
2. Stell das Spiel in seinen Grafikoptionen auf "Windowed Fullscreen" (Fenster-Vollbild). Im exklusiven Vollbild kann nichts über das Spiel gezeichnet werden, und es sieht aus, als wäre das Programm nicht verbunden.
3. Nimm unter **Konfiguration → Einstellungen** den Haken bei **Spiel nicht suchen** weg.
4. Zwei oder mehr Spielfenster sind offen: Das Programm arbeitet mit dem, das oben liegt, wenn es sich verbindet, und bleibt dabei, bis dieses Spiel geschlossen wird. Willst du selbst wählen, schalte **Manuelle Prozessauswahl** ein und wähle das Spiel unter **Prozess:**.
5. Starte POEFixer neu, während das Spiel läuft.

<a name="second-copy"></a>

### Zwei Kopien oder „läuft bereits“

Ein Ordner führt eine Kopie des Programms aus. Startest du es noch einmal, sagt eine Meldung, dass aus diesem Ordner schon eine andere Kopie läuft. Hast du das Programm gerade erst geschlossen, wartet ein neuer Start bis zu 15 Sekunden, bis die alte Kopie fertig ist.

- Du siehst die erste Kopie nicht: Suche ihr Symbol neben der Windows-Uhr und klicke darauf.
- Die erste Kopie hängt oder hat sich nicht geschlossen: Beende POEFixer im Windows Task-Manager oder starte Windows neu. Starte es dann erneut.
- Du willst zwei Kopien: Lege die zweite in einen eigenen Ordner und starte sie dort.

Ein bezahlter Schlüssel läuft immer nur in einer Kopie, auch auf zwei Computern. Meldest du dich mit demselben Schlüssel in einer zweiten Kopie an, zeigt die erste eine Meldung und schließt sich. Für zwei bezahlte Kopien gleichzeitig brauchst du zwei Schlüssel. Kostenlose Kopien haben diese Grenze nicht.

<a name="reset-settings"></a>

### Alle Einstellungen oder einen Teil zurücksetzen, oder das Programm entfernen

Einen Knopf zum Zurücksetzen gibt es im Programm nicht. Ist nur die Taste des Menüs falsch, siehe [Die Menütaste](#menu-key).

Alles, was POEFixer behält, liegt in seinem eigenen Ordner. Die Einstellungen liegen dort im Ordner `Configs`.

So fängst du mit den Standardeinstellungen neu an:

1. Schließe POEFixer.
2. Benenne den Ordner `Configs` um, zum Beispiel in `Configs_old`. Damit werden deine Suchen, Hotkeys, Craft-Vorlagen, die gespeicherte Anmeldung von Packages und alle anderen Einstellungen des Programms zurückgesetzt. Plugins und deine Radar-Ziele behalten ihre Einstellungen.
3. Starte POEFixer. Willst du deine alten Einstellungen zurück, schließe es und gib dem alten Ordner wieder seinen Namen.

Um nur einen Teil zurückzusetzen, tu dasselbe mit einem Ordner innerhalb von `Configs`:

| Ordner in `Configs` | Was auf die Standardwerte zurückgeht |
|---|---|
| `radar` | Radar, Liga-Mechaniken, Expeditionsplaner, Buff-Symbole |
| `atlas` | Atlas mit seinen Suchen und Kartengruppen |
| `temple` | Tempel: deine Pläne, deine von Hand eingetragenen Tempel und die gezählten Schließungen <!-- since 425 --> |
| `health_bar` | Lebensbalken |
| `auto_pot` | AutoPot |
| `auto_craft` | AutoCraft mit seinen Vorlagen und dem Verlauf |
| `trade` | Suchen, Gruppen, Handelsprotokolle und die Regeln des Währungsmarkts |
| `prices` | Preisliga, Preisquelle und deine eigenen Preise |
| `general` | Sprache, Aussehen, Hotkeys, alles unter **Handel → Einstellungen**, Ausgabelimits, Cookies, die Anmeldung von Packages, Darstellung |

Exportiere zuerst deine Suchen, wenn du `trade` zurücksetzt ([wie](#trade-groups)).

Ist eine Einstellungsdatei beschädigt oder enthält sie einen falschen Wert, geht nur das auf den Standard zurück, was sich nicht lesen lässt. Die Datei, wie sie war, behält das Programm daneben mit der Endung `.rejected`.

Für einen ganz frischen Start lade das Programm neu in einen neuen, leeren Ordner herunter.

So entfernst du das Programm:

1. Hast du [Smoother](#smoother) benutzt, schließe das Spiel und klicke zuerst auf **Änderungen rückgängig machen**. Hast du die Sicherung nicht mehr, lass Steam oder den Spiel-Launcher die Spieldateien reparieren.
2. Schließe POEFixer und lösche seinen Ordner.

<a name="sign-in"></a>

## Anmelden

Das Programm öffnet sich mit dem Anmeldefenster.

- Mit Schlüssel: Füge ihn unter **Lizenzschlüssel eingeben:** ein und klicke auf **Bezahlt** oder drücke die Eingabetaste.
- Ohne Schlüssel: Klicke auf **Kostenlos**.

Der Schlüssel wird gemerkt, nachdem er einmal funktioniert hat, und das Feld ist beim nächsten Start schon ausgefüllt. Klickst du bei leerem Feld auf **Bezahlt**, öffnet sich ein Fenster mit **Authentifizierungsfehler**: Schließe es und gib dann den Schlüssel ein oder klicke auf **Kostenlos**.

**Sprache**, **Design** und **Schriftgröße** kannst du auch in diesem Fenster ändern. Die Zahl unten rechts ist die Programmversion; der Support fragt vielleicht danach.

Erscheint statt des Menüs eine Meldung, siehe [Probleme bei der Anmeldung](#sign-in-problems).

<a name="free-and-paid"></a>

## Kostenlos, bezahlt und Paket-Handel

**Kostenlos**, ohne Schlüssel:

- AutoPot, eigene Hotkeys, AutoCraft, Atlas, Lebensbalken, Smoother
- Darstellung: MTX-Vorschau, Effekte ausblenden, Grafik, Text und automatisches Aufheben
- Plugins: Alle Plugins des Katalogs lassen sich kostenlos installieren
- Eingeschränkter Benutzer, Preise, Einstellungen und Pop-up-Benachrichtigungen am PC
- Tempel: der Planer für den Vaal-Tempel und seine nächsten Züge <!-- since 425 -->

Ein bezahlter Schlüssel ist nötig für:

- Handel: Live-Suche, Manueller Kauf, Auto-Einlagern und Währungsmarkt
- Radar mit allem in seinem Tab: das Karten-Overlay, der Kampagnenführer, die Liga-Mechaniken, der Expeditionsplaner, Buff-Symbole, die Irrlichter und das Licht des Wildwood
- Benachrichtigungen in Telegram und Discord

Es gibt zwei Arten von Schlüsseln:

| Schlüssel | Was er öffnet |
|---|---|
| Der gewöhnliche Schlüssel | Alles aus beiden Listen oben. Handeln geht, solange das Spiel auf deinem PC geöffnet ist. |
| Der Schlüssel mit Paket-Handel | Alles aus dem gewöhnlichen Schlüssel und [Packages](#packages): Handeln bei geschlossenem Spiel. |

Du brauchst nur einen davon. Der Schlüssel mit Paket-Handel enthält den gewöhnlichen, kaufe also nie beide. Jeder Preis auf der Kaufseite ist der ganze Preis dieses Schlüssels: Es kommt nichts hinzu.

Um Paket-Handel zu einem gewöhnlichen Schlüssel hinzuzufügen: Melde dich damit an, öffne **Handel → Einstellungen**, wähle unter **Scanmethode** **Pakete (Paket-Snipe)** und klicke auf **Paket-Handel freischalten**. Die Seite, die sich öffnet, zeigt den Preis für die Tage, die dein Schlüssel noch hat. Sagt sie, dass es eine unbezahlte Upgrade-Bestellung gibt, liegt der Zahlungslink in deiner E-Mail.

- Wo du kaufst: auf poefixer.trade mit Kryptowährung. Mit Bankkarte: auf den Marktplätzen Digiseller, Plati und FunPay oder bei einem Reseller auf unserem Discord-Server.
- Ein Schlüssel funktioniert in POE2Fixer und in POE1Fixer. Paket-Handel gehört nur zu POE2Fixer. [TradeNode](TradeNode-DE) ist ein eigenes Abonnement; kein Schlüssel enthält es.
- Ein Schlüssel ist nicht an einen Computer gebunden: Du kannst dich damit auch auf einem anderen PC anmelden. Er läuft immer nur in einer Kopie des Programms.
- Die Zeit eines Schlüssels beginnt, wenn du ihn zum ersten Mal benutzt, nicht wenn du ihn kaufst.
- Um zu sehen, was du hast, halte die Maus über die Version am rechten Ende der oberen Leiste: **Kostenlose Version**, **Kostenpflichtige Version** oder **Kostenpflichtige Version + Paket-Handel**. Mit Schlüssel zeigt sie auch die Restzeit.

Eine Seite, die du nicht benutzen kannst, zeigt ein Schloss und den Grund:

| Meldung | Was zu tun ist |
|---|---|
| **Lizenzschlüssel erforderlich** | Klicke auf **Schlüssel kaufen** oder melde dich mit dem Schlüssel an, den du hast. |
| **Der Paket-Handel ist ein separates Abonnement** | Klicke auf **Paket-Handel freischalten**. Es öffnet sich eine Seite mit dem Preis für die Tage, die dein Schlüssel noch hat. |
| **Warten auf den Server** | Lass POEFixer offen. Die Seite kommt von selbst zurück. |
| **Vorübergehend nicht verfügbar** | Die Funktion ist im Moment abgeschaltet. Versuche es später noch einmal; unter **Discord beitreten** stehen die Neuigkeiten. |

Welche Funktionen kostenlos sind, kann sich ändern. Weichen diese Liste und ein Schloss im Programm voneinander ab, gilt das Schloss.

<a name="what-it-does-not-do"></a>

### Was das Programm nicht tut

Es gibt keine Funktion, weder kostenlos noch bezahlt, die die Kampagne spielt, einen Charakter levelt, Karten räumt oder von selbst farmt. Du spielst; das Programm zeigt Dinge an, drückt Tasten nach deinen Regeln, craftet und handelt.

Am nächsten kommt dem: Das Plugin [Follow Bot](#follow-bot) lässt einen zweiten Charakter dir folgen, der [Kampagnenführer](#campaign-guide) zeigt den Weg durch die Akte, und [automatisches Aufheben](#auto-loot) sammelt Gegenstände auf.

<a name="sign-in-problems"></a>

## Probleme bei der Anmeldung

Das Fenster nennt das Problem und listet auf, was du versuchen kannst. Unten zeigt es einen Fehlercode und die Uhrzeit. Manche Fenster haben einen Knopf **Log kopieren**, der beides kopiert: Schicke diesen Text an den Support. Gibt es keinen solchen Knopf, schicke einen Screenshot des Fensters. Sende deinen Schlüssel nie in einen öffentlichen Kanal.

| Meldung | Was zu tun ist |
|---|---|
| **Systemuhr ist nicht synchron** | Klicke auf **Zeiteinstellungen öffnen** und wähle Jetzt synchronisieren. Schalte das automatische Einstellen der Uhrzeit und der Zeitzone ein. Kommt es wieder, prüfe, ob der Windows-Dienst W32Time läuft. |
| **Ungültiger Lizenzschlüssel** | Prüfe den Schlüssel auf Tippfehler. Ohne Schlüssel klicke auf **Kostenlos**. |
| **Abonnement abgelaufen** | Klicke auf **Verlängern** oder melde dich mit **Kostenlos** an. |
| **Lizenzschlüssel eingefroren** | Der Schlüssel ist pausiert. Klicke auf **Support kontaktieren**. |
| **Schlüssel vom Administrator deaktiviert** | Klicke auf **Support kontaktieren** und frage, warum. |
| **Lizenzschlüssel gebannt**, **Gerät gebannt** | Lies den Grund im Fenster. Klicke auf **Support kontaktieren** und füge den Text aus **Log kopieren** hinzu. |
| **Server nicht erreichbar** | Prüfe die Internetverbindung. Schalte VPN oder Proxy aus. Füge POEFixer zu den Ausnahmen deines Antivirenprogramms und deiner Firewall hinzu. Ein Firmennetzwerk kann die Verbindung blockieren. Warte ein paar Minuten und klicke auf **Jetzt wiederholen**. Schlägt es nur mit deiner Internetverbindung fehl, blockiert dein Anbieter sie vielleicht: siehe unter der Tabelle. |
| **Verdächtige Serverantwort** | Schalte VPN oder Proxy aus und die Option deines Antivirenprogramms, die verschlüsselten (HTTPS-)Verkehr prüft. Bleibt es, installiere POEFixer neu von der offiziellen Seite. |
| **Protokoll-Inkompatibilität** | Aktualisiere POEFixer. Hast du die neueste Version, ist der Server vielleicht in Wartung: Versuche es später. |
| **Abruf der Hardware-ID fehlgeschlagen** | Starte POEFixer als Administrator. Starte den PC neu und dann das Programm noch einmal. Kommt der Fehler wieder, starte den Windows-Dienst „Windows-Verwaltungsinstrumentation“ (Windows Management Instrumentation). |
| **Interner kryptografischer Fehler** | Starte Windows neu. Prüfe, ob der Windows-Dienst CNG Key Isolation läuft. Bleibt es, installiere POEFixer neu. |
| **Der Dienst ist gerade pausiert** | Warte eine Weile und versuche es dann erneut. Auf unserem Discord-Server steht, wann es weitergeht. |
| **Die kostenlose Version ist gerade abgeschaltet** | Melde dich mit einem Schlüssel an oder versuche es später noch einmal. |
| **Authentifizierungsfehler** | Prüfe die Internetverbindung und versuche es in ein paar Minuten erneut. Bleibt es, schicke dem Support das Protokoll. |

**Server nicht erreichbar**, obwohl das Internet funktioniert: Manche Internetanbieter blockieren die Verbindung. Versuche es dann andersherum:

- Schalte ein VPN ein oder nutze eine andere Verbindung, zum Beispiel die deines Handys.
- Benutzt du ein Programm gegen solche Blockaden, schalte es aus, starte POEFixer und melde dich an, dann schalte es wieder ein.

**POEFixer hat sich beim letzten Mal selbst beendet** beim Start heißt, dass das Programm die Verbindung verloren hat und sie nicht wiederherstellen konnte, oder dass der Server die Wiederherstellung abgelehnt hat, zum Beispiel weil der Schlüssel abgelaufen war. Bist du jetzt angemeldet, ist es vorbei. Passiert es oft, prüfe die Internetverbindung. **Der Server hat POEFixer beim letzten Mal beendet** nennt den Grund, zum Beispiel dass dein Schlüssel in einer anderen Kopie gestartet wurde, und was zu tun ist.

<a name="menu"></a>

## Das Menü

Halte die Maus über die Symbole der oberen Leiste, um die Namen zu sehen. Die Leiste zeigt Bilder ohne Text. Von links nach rechts:

| Tab | Was darin ist |
|---|---|
| **Handel** | [Suchen](#trade), [Handelseinstellungen](#trade-settings), [Ausgabelimits](#spend-limit), [Währungsmarkt](#currency-exchange) |
| **Konfiguration** | [Einstellungen](#settings) und [Benachrichtigungen](#notifications) |
| **AutoPot** | [Fläschchen und Vitalwerte](#auto-pot) |
| **Radar** | [Das Karten-Overlay](#radar) |
| **Smoother** | [Patches von Spieldateien](#smoother) |
| **Darstellung** | [MTX-Vorschau](#mtx-changer), [Effekte](#effect-removal), [Grafik](#game-graphics), [Text](#game-text-editor), [weitere Darstellung und automatisches Aufheben](#game-others) |
| **AutoCraft** | [Crafting](#auto-craft) |
| **Lebensbalken** | [Lebensbalken](#health-bars) |
| **Atlas** | [Atlas-Overlay](#atlas) |
| **Tempel** | [Planer für den Vaal-Tempel](#temple) <!-- since 425 --> |
| **Schnelltasten** | [System- und eigene Hotkeys](#hotkeys) |
| **Eingeschränkter Benutzer** | [Das Spiel als anderer Windows-Benutzer starten](#launcher) |
| **Plugins** | [Plugins](#plugins) |
| **Debug** | Nur, wenn der Support darum bittet |
| **Systemprotokolle** | [Meldungen des Programms](#logs) |

Am rechten Ende stehen die Version und **Discord beitreten**. Ist ein Update verfügbar, ist die Version ein gelber Knopf. Liegt das Menü im Spiel-Overlay, sind dort auch **Minimieren** und **Anwendung schließen**; das separate Menüfenster hat stattdessen die üblichen Windows-Knöpfe.

Das Menüfenster zu schließen beendet POEFixer. Um es nur auszublenden, drücke Einfg (Insert) oder minimiere es. Das Symbol neben der Windows-Uhr zeigt es wieder an.

Diese Anleitung schreibt einen Weg durch das Menü so: **Radar → Objekte**: zuerst das Symbol in der oberen Leiste, dann die Seite darin.

<a name="trade"></a>
<a name="3-trade"></a>
<a name="2-trade"></a>
<a name="2-trade-cookies"></a>
<a name="1-login-trade-browser"></a>

## Handeln

Zum Handeln brauchst du einen bezahlten Schlüssel. Der Tab **Handel** hat vier Seiten: **Links** (deine Suchen), **Einstellungen**, **Ausgabelimit** und **Währungsmarkt**.

Wähle zuerst zwei Dinge unter **Handel → Einstellungen**:

- **Scanmethode** legt fest, wie Käufe abgewickelt werden. Wähle **Speicher (User-Mode)** zum Handeln bei geöffnetem PoE 2 oder **Pakete (Paket-Snipe)** zum Handeln bei geschlossenem Spiel. Packages braucht einen Schlüssel mit Paket-Handel.
- **Handelsdatenquelle** legt fest, wie POEFixer die Handelswebsite überwacht, siehe unten.

<a name="trade-data-source"></a>

### Browser-Erweiterung oder Integriert (tls-client)?

Alle drei tun dasselbe: Sie überwachen deine Suchen und fordern die Reise zum Verkäufer an. Der Kauf selbst hängt von der **Scanmethode** ab, nicht von dieser Wahl.

| Handelsdatenquelle | Wie sie funktioniert | Was du brauchst |
|---|---|---|
| **Browser-Erweiterung** | Die Suchen laufen in deinem eigenen Browser, der auf der Handelsseite angemeldet ist | Installiere [Trade Bridge](Trade-Bridge-DE). Der Browser bleibt offen. Keine Cookies zu kopieren. |
| **Integriert (tls-client)** | POEFixer spricht selbst mit der Handelsseite. Kein Browser nötig | Kopiere deine [POESESSID](Trade-Cookies-DE). Kopiere eine neue, wenn die Handelsseite die Sitzung beendet. |
| **Remote-TLS-Agent** | Dasselbe von einem eigenen Linux-Server aus | Einen Server, [den Agenten](Trade-Bridge-DE#remote-agent) darauf und deine POESESSID. POEFixer bleibt auf deinem PC geöffnet. |

Verbindet sich eine davon nicht, wähle unter **Handelsdatenquelle** eine andere und starte die Suchen wieder. Laufen noch Suchen oder warten sie auf eine neue Verbindung, fragt das Programm zuerst: **Alle trennen & anwenden** stoppt sie und ändert die Einstellung. Genauso fragt es, wenn du die **Scanmethode** oder den Browser änderst. Keine der drei schützt ein Konto vor einem Bann.

Der **Remote-TLS-Agent** ist nicht der gehostete Dienst [TradeNode](TradeNode-DE).

<a name="first-search"></a>

### Starte deine erste Suche

Gekauft wird erst, wenn du auf den Play-Knopf einer Suche klickst. Das Speichern der Einstellungen startet nichts.

1. Richte [Trade Bridge](Trade-Bridge-DE) oder [Handels-Cookies](Trade-Cookies-DE) ein.
2. Öffne die offizielle [PoE-2-Handelsseite](https://pathofexile2.com/trade) in deinem Browser. Melde dich mit dem Konto an, mit dem du handeln wirst.
3. Wähle die richtige Liga. Setze die Gegenstandsfilter und einen Preis, den du zu zahlen bereit bist, und führe die Suche aus.
4. Kopiere die vollständige Adresse der Suche aus dem Browser.
5. Öffne in POEFixer **Handel → Links** und klicke auf **+** über den Suchen. Füge die Adresse ein, gib der Suche einen klaren Namen und klicke auf **URL verfolgen**. Kann POEFixer sie nicht hinzufügen, kopiere die ganze Adresse der Suchseite noch einmal. Sie muss nicht mit `/live` enden. Alte Adressen von Path-of-Exile-2-Suchen auf pathofexile.com werden von selbst auf die neue Seite geändert; Suchen für Path of Exile 1 werden nicht angenommen.
6. Lege die Währung für die Käufe in das Inventar deines Charakters. Verlass dich nicht auf Währung, die in der Truhe liegt. Habe auch genug Gold und freien Platz. POEFixer kann [die Währung nachfüllen](#currency-refill).
   Hat dieser Charakter noch nie bei Ange gekauft, kaufe zuerst von Hand im Spiel einen Gegenstand bei ihr. Ohne das können alle Käufe fehlschlagen.
7. Steh bei **Speicher (User-Mode)** in deinem Versteck oder in einer Stadt. Solange du in einer Karte bist, pausieren die Suchen.
8. Starte diese Suche mit ihrem Play-Knopf. Prüfe ihren Status und die **Handelsprotokolle**.

Dein Charakter muss mindestens Stufe 25 haben: Niedrigere lehnt die Handelsseite ab.

Beginne mit einer eng gefassten Suche. Füge weitere hinzu, nachdem du die erste geprüft hast. Die Handelsseite erlaubt etwa 20 Live-Suchen gleichzeitig pro Konto; eine Suche über dieser Zahl verbindet sich nicht. Im Browser geöffnete Suchen zählen mit. Kein Schlüssel hebt diese Grenze auf.

Der höchste Preis, den du zahlen willst, gehört in die Suche auf der Handelsseite, in die [Währungsfilter](#currency-filters) der Suche in POEFixer oder in beides. Ein [Ausgabelimit](#spend-limit) ist etwas anderes: Es begrenzt die Summe aller Käufe.

![Handel → Links mit einer Suchgruppe und ihren Suchen](https://i.imgur.com/Rpub8NK.png)

<a name="live-search-and-manual-buy"></a>

### Live-Suche oder Manueller Kauf

- Die Live-Suche wartet auf neu eingestellte Gegenstände, die zu deiner Suche passen.
- **Manueller Kauf** kauft aus den schon vorhandenen Ergebnissen. Benutze den Einkaufswagen neben einer Suche, gib dann eine Anzahl ein und klicke auf **Bestimmte Menge kaufen**, oder klicke auf **ALLE Gelisteten kaufen**. Die Anzahl sagt, wie viele Angebote der Kauf höchstens versucht; ein Angebot, das schon weg ist, zählt mit.

Beide Möglichkeiten können nach dem Start automatisch kaufen. **ALLE Gelisteten kaufen** kann viele Gegenstände kaufen, prüfe also zuerst die Suche und die verfügbare Währung.

Stoppe eine Suche mit ihrem Stopp-Knopf. Jede Gruppe hat eigene Start- und Stopp-Knöpfe; siehe [Gruppen, Reihenfolge, Export und Import](#trade-groups). Stoppe die Live-Suchen, bevor du Manueller Kauf benutzt; lass den manuellen Kauf fertig werden, bevor du die Live-Suchen wieder startest.

Startest du einen zweiten manuellen Kauf, während einer läuft, wartet er und beginnt nach dem ersten von selbst. Brichst du einen manuellen Kauf ab, während der Charakter beim Verkäufer ist, geht er nach Hause, wenn **Auto-Versteck (/hideout)** an ist. Die Taste für **Handel stoppen** hält alles sofort an, auch einen laufenden Kauf und den Heimweg.

**Manueller Kauf und die Grenze der Handelsseite.** Die Handelsseite begrenzt, wie viele Anfragen dein Konto stellen darf. Mit **Speicher (User-Mode)** und **Browser-Erweiterung** stellt ein manueller Kauf von 10 Gegenständen etwa 12: eine für die Suche, eine zum Lesen der Angebote und eine für jeden Verkäufer. Mit **Pakete (Paket-Snipe)** sind es etwa 2. So stößt du seltener an die Grenze:

- Gib in der Suche auf der Handelsseite einen sinnvollen Mindest- und Höchstpreis an. Der manuelle Kauf beginnt mit den billigsten Angeboten, und abgelehnte (verkauft oder begehrt) verbrauchen am schnellsten Anfragen, weil sofort der nächste Verkäufer angefragt wird.
- Mach einen Durchlauf mit 10 statt mehrerer kurzer: Jeder Start sucht neu.
- Suchen, die du von Hand auf der Seite machst, zählen mit, andere Handelsprogramme auf demselben Konto auch.
- **Flüsterverzögerung aktivieren** in den [Optionen der Suche](#search-settings) bremst den Kauf, aber nur nach einem besuchten Verkäufer, nicht nach einer Ablehnung.
- Mit **Browser-Erweiterung** sucht **ALLE Gelisteten kaufen** oder die Anzahl 0 immer wieder neu, bis du abbrichst.

Ist die Grenze erreicht, brich nicht ab und starte nicht neu: Der manuelle Kauf wartet so lange, wie die Seite sagt, und läuft meist von selbst weiter.

Geht etwas Ernstes schief, stoppt POEFixer alles Kaufen und zeigt **Handel gestoppt**: siehe [die Gründe](#trade-stopped).

Öffne die Einstellungen einer Suche, um ihre [Währungsfilter](#currency-filters) und [anderen Optionen](#search-settings) anzupassen. Öffne ihre Protokolle, um die Ergebnisse dieser Suche zu sehen, oder nutze den Klemmbrett-Knopf über den Suchen für den gesamten Verlauf.

![Handelsprotokolle mit jedem Kaufversuch und seinem Ergebnis](https://i.imgur.com/pF9GILJ.png)

<a name="search-status"></a>

### Was der Status einer Suche bedeutet

| Status | Bedeutung |
|---|---|
| **Überwachung** | Die Suche ist verbunden und wartet auf neue Angebote. Sie findet Gegenstände, reist aber nicht? Siehe [unten](#trade-teleport-limit). |
| **Verbinde...** | Sie verbindet sich gerade oder wartet nach einem Abbruch auf den nächsten Versuch. Bleibt es dabei, siehe [unten](#search-does-not-connect). |
| Wartet, mit einer Anzahl Minuten | Mit **Browser-Erweiterung**: Die Verbindungen dieser Stunde sind aufgebraucht, die Handelsseite hat für dein Konto eine Pause verlangt, oder die letzten Verbindungen sind fehlgeschlagen. Die Suche verbindet sich von selbst. Fahre mit der Maus über den Status: Dort steht, was davon zutrifft und was zu tun ist. Stoppe und starte die Suchen inzwischen nicht: Das verbraucht weitere Verbindungen. Siehe [unten](#search-does-not-connect). <!-- since 423 --> |
| **Pausiert** | Sie ist verbunden, kauft aber gerade nicht: Zum Beispiel bist du in einer Karte (bei **Speicher (User-Mode)**), das Konto ist nicht angemeldet (bei Packages), du hast die Pause-Taste gedrückt, oder ein Ausgabelimit ist erreicht. |
| **Gestoppt** | Sie ist aus. Klicke auf ihren Start-Knopf, um sie zu starten. Kann sie nicht starten, sagt ein Fenster, warum und was zu tun ist. |
| **Manueller Kauf** | Sie kauft aus den schon vorhandenen Angeboten. |
| Wait: mit einer Anzahl Sekunden | Die Handelsseite hat gebeten zu warten. Sie läuft von selbst weiter. |
| **Cloudflare** | Die Handelsseite will eine Browserprüfung. Öffne die Seite oder den angehefteten Tab der Suche und schließe sie ab. |
| **Update nötig** | Die Gruppe hat unter **Verbinden über** eine Adresse gewählt, und eine Datei deines Programmordners ist dafür zu alt. Aktualisiere POEFixer, oder setze **Verbinden über** zurück auf **Automatisch** und starte die Suche neu. |
| **Doppelte Suche** | Dieselbe Suche läuft schon in einer anderen Gruppe, auf einem anderen Agenten. |
| **Agent nicht bereit** | Der [Remote-Agent](Trade-Bridge-DE#several-agents) dieser Suche ist offline, hat den Pairing-Code abgelehnt oder ist veraltet. Die Suche startet von selbst, wenn der Agent wieder da ist. |
| **Adresse fehlt** | Die unter **Verbinden über** gewählte Adresse ist weg. Siehe [Gruppen](#trade-groups). |
| **Suche abgelehnt** von der Seite | Mit **Browser-Erweiterung**: Die Handelsseite hat diese Suche dreimal direkt nach dem Verbinden geschlossen, daher hat POEFixer sie gestoppt. Jeder Versuch verbraucht auch Verbindungen deiner anderen Suchen. Erstelle die Suche auf der Handelsseite auf Englisch neu, prüfe, ob ihre Liga noch läuft, trag den neuen Link ein und starte die Suche. |
| **Nicht englisch** | Der Link nennt einen Gegenstand in einer anderen Sprache, und POEFixer hat den englischen Namen nicht gefunden. Siehe [unten](#search-link-language). |

Die Zeile zählt außerdem, wie oft die Suche gereist ist, gekauft hat und gescheitert ist; halte die Maus über eine Zahl, um zu sehen, was sie bedeutet. Die **Handelsprotokolle** nennen den Grund für jeden Kauf.

Wenn POEFixer über den Suchen **Die Erweiterung ist in zwei Browsern aktiv. Schalten Sie sie in einem davon aus.** meldet: Die beiden Browser nehmen sich gegenseitig die Verbindung weg, und die Suchen brechen immer wieder ab. Öffne in einem der Browser die Erweiterungsseite und schalte Trade Bridge dort aus.

<a name="trade-teleport-limit"></a>

### Suchen finden Gegenstände, aber es gibt keinen Teleport

Mit **Speicher (User-Mode)** und **Integriert (tls-client)** kann eine Suche **Überwachung** zeigen und Gegenstände finden, während der Charakter nicht reist. Dann ist die Grenze der Handelsseite für Teleport-Anfragen fast erreicht, und POEFixer wartet (**Ratenbegrenzung aktivieren**). Das Programm zeigt dafür keine Zahl. Du siehst es nur im Tab **Systemprotokolle**, in Zeilen mit `the trade site's rate limit is at 90 %`.

- **Was zählt:** jede Anfrage für einen Teleport zu einem Verkäufer, auch eine abgelehnte, und die Teleports, die du selbst auf der Handelsseite anklickst. Das Finden von Gegenständen zählt bei dieser Grenze nicht mit.
- **Wie viel:** Die Handelsseite zählt pro Konto. Im Dezember 2026 erlaubte sie 15 Anfragen in einer Minute, 75 in 10 Minuten und 300 in einer Stunde. Sie kann diese Zahlen ändern.
- **Wie lange POEFixer wartet:** meist bis zu 10 Minuten, und bis zu etwa einer Stunde, wenn die Grenze für die Stunde erreicht ist. Es geht von selbst weiter.
- **Was nicht hilft:** die Suchen zu stoppen oder eine neue IP-Adresse. Auch ein Neustart setzt die Grenze nicht zurück. Dauert das Warten länger als eine halbe Stunde, kann ein einziger Neustart trotzdem helfen, weil POEFixer dann die Handelsseite neu fragt. Starte nicht oft neu: Jeder Start verbindet alle Suchen neu, und für das Verbinden gibt es eine eigene Grenze.

So stößt du seltener an die Grenze:

1. Schalte **Gegenstand ist gefragt, trotzdem teleportieren!** unter **Handel → Einstellungen → Teleport** aus. Ein Gegenstand, den gerade schon jemand anders kauft, kostet dann eine Anfrage statt zwei.
2. Sieh unter **Handelsprotokolle** nach, welche Suchen am häufigsten scheitern, und fasse sie enger oder schalte sie aus.
3. Bleib im Durchschnitt bei etwa 4 Versuchen pro Minute, für alle Suchen zusammen.

<a name="search-does-not-connect"></a>

### Eine Suche bleibt bei Verbinde...

1. Öffne die Handelsseite in deinem Browser und starte dort eine Live-Suche. Funktioniert sie auch dort nicht, hat die Handelsseite ein Problem, und alle haben es. Das passiert oft am Abend und nach Spielupdates. POEFixer kann daran nichts ändern: Warte und versuche es später.
2. Bei **Integriert (tls-client)** oder **Remote-TLS-Agent**: Melde dich erneut auf der Handelsseite an und [kopiere eine frische POESESSID](Trade-Cookies-DE#copy).
3. Bei **Browser-Erweiterung**: Aktualisiere die Erweiterung nach jedem Update von POEFixer ([wie](Trade-Bridge-DE#install)) und lass ihre angehefteten Tabs offen.
4. Stoppe einige Suchen, wenn etwa 20 davon laufen, auch die im Browser geöffneten.
5. Eine Suche einer beendeten Liga funktioniert nicht. Erstelle sie neu für die Liga, die du spielst.
6. Stoppe und starte die Suche nicht immer wieder. Das Programm verbindet sich von selbst; nach Fehlschlägen versucht es das in Abständen von bis zu 5 Minuten erneut. Solange die Handelsseite dich warten lässt, verbindet sich keine Suche. Die Wartezeit kann Minuten dauern, manchmal bis zu einer Stunde. Neu zu starten verkürzt sie nicht. Startet die Handelsseite neu, oft einmal am Tag gegen 03:00 UTC, wartet **Integriert (tls-client)** etwa 20 Minuten und verbindet sich dann von selbst.
7. Verbindet sie sich immer noch nicht, [schicke dem Support das Protokoll](#logs).

Der Browser-Tab, den die Erweiterung geöffnet hat, zeigt `Failed to load search state. The search is no longer valid.` Die Seite konnte die Suche für dein Konto nicht öffnen. Ein neuer Link hilft selten. Meistens ist dieser Browser nicht mehr bei pathofexile2.com angemeldet, obwohl das Suchen dort noch geht: Für eine Suche brauchst du keine Anmeldung, zum Öffnen einer gespeicherten Suche und für die Live-Suche schon. Eine Anmeldung auf der alten Seite pathofexile.com zählt nicht.

Zu Stoßzeiten, meist am Abend, kann dieselbe rote Meldung auch bedeuten, dass die Handelsseite überlastet ist. Dann drück in diesem Tab F5, mit Pausen von etwa 20 Sekunden, bis sich die Suche öffnet. Öffnet sie sich trotzdem nicht, geh diese Schritte durch:

1. Öffne im selben Browser pathofexile2.com, melde dich ab und wieder an.
2. Teste es auf der Seite: Mach irgendeine Suche und drück F5. Öffnet sich die Suche wieder ohne die rote Meldung, starte dort eine Live-Suche mit dem Knopf der Seite.
3. Klappt beides, schließ den Tab, den POEFixer geöffnet hat, stoppe die Suche in POEFixer und starte sie neu.
4. Kommt die rote Meldung nach F5 wieder, versuch es ohne VPN und mit ausgeschalteten anderen Erweiterungen. Geht nur diese eine Suche nicht, erstelle sie neu: Sie ist für eine beendete Liga, oder der Link ist beschädigt.

Mit **Browser-Erweiterung** öffnet sich der Tab der Suche normal, aber das Programm bleibt bei **Verbinde...**: Die Erweiterung verbindet sich nur etwa 15- bis 18-mal pro Stunde, alle Suchen zusammen, damit die Handelsseite dein Konto nicht begrenzt. Häufiges Starten und Stoppen oder eine Suche, die sich nicht verbinden kann, brauchen das auf. Dann wartet sie, bis zu einer Stunde, und verbindet sich von selbst. Für einen Neuanfang schließ den Browser einmal ganz, mit allen Fenstern, öffne ihn wieder und starte die Suchen nacheinander.

Seit Version 423 zeigt das Programm, wie lange noch: Bei der Suche steht dann „Wartet“ mit den restlichen Minuten statt **Verbinde...**. <!-- since 423 -->

<a name="search-link-language"></a>

### Ein Suchlink von der Seite in einer anderen Sprache

Ab POEFixer 422 kannst du einen Link der Handelsseite in jeder ihrer Sprachen verwenden. Das Programm macht aus den Gegenstandsnamen darin von selbst die englischen, wenn du den Link hinzufügst, änderst oder importierst, und auch in den schon gespeicherten Suchen. Dann meldet es zum Beispiel: `Der Link war auf Russisch. POEFixer verwendet seine englische Form.` Name, Gruppe und Einstellungen der Suche bleiben.

Manchmal geht das nicht: Das Programm kennt den Namen nicht, oder mehrere Gegenstände heißen in dieser Sprache gleich. Dann sagt es das über den Suchen, und die Suche zeigt **Nicht englisch**. Erstelle den Link mit den Schritten unten neu. Auch Wörter, die du selbst in die Suche getippt hast, werden nicht übersetzt: Schreib sie auf Englisch.

In POEFixer 421 und älter verbindet sich eine Suche nicht, die auf der Handelsseite in einer anderen Sprache als Englisch erstellt wurde. Du siehst es am Link: Nach `pathofexile2.com` steht ein kurzes Kürzel wie `/ru/`, `/de/` oder `/br/`. Die Suche bleibt bei **Verbinde...**, und ihr Browser-Tab zeigt `Failed to load search state. The search is no longer valid.` Im Link steht der Name des Gegenstands in dieser Sprache, das Programm öffnet ihn aber auf der englischen Seite, die den Namen nicht kennt.

1. Öffne `https://pathofexile2.com/trade`, ohne so ein Kürzel in der Adresse.
2. Wähle denselben Gegenstand mit seinem englischen Namen und stell dieselben Filter ein.
3. Füg den neuen Link ins Programm ein und lösch die alte Suche.

Lösch sie auf jeden Fall: Eine Suche, die sich nicht verbinden kann, verbraucht auch die Versuche deiner anderen Suchen, höchstens etwa 15 pro Stunde. Ist deshalb eine andere Suche stehen geblieben, verbindet sie sich innerhalb der Stunde von selbst wieder.

<a name="trade-results"></a>

### Warum ein Gegenstand nicht gekauft wurde

Die meisten fehlgeschlagenen Käufe sind normal: Ein anderer Käufer war schneller. Die **Handelsprotokolle** nennen das Ergebnis.

- Der Charakter reist nicht, obwohl ein Gegenstand gefunden wurde: Ein anderer Käufer hat im selben Moment gedrückt. Das Ergebnis ist **Begehrt**, **Artikel verkauft** oder **Teleport fehlgeschlagen**. Von Hand wäre es dasselbe.
- Der Charakter reist, kauft aber ab und zu nicht: Der Gegenstand war weg. Nichts zu beheben.
- Der Charakter reist und kauft nie: siehe [unten](#travels-but-does-not-buy).

| Ergebnis | Bedeutung |
|---|---|
| **Erfolg** | Der Gegenstand wurde gekauft. |
| **Kauf fehlgeschlagen** | Der Charakter kam an, aber der Gegenstand wurde nicht gekauft. Meist war er schon weg. |
| **Teleport fehlgeschlagen** | Der Charakter kam nicht beim Verkäufer an. Meist war der Gegenstand schon verkauft. Öffne den Eintrag: Er zeigt die Antwort. Das ist häufig bei begehrten Gegenständen und bei solchen weit unter dem üblichen Preis. Keine Einstellung ändert das. Bei Packages kann es auch heißen, dass die Spielsitzung verloren ging, während das Programm auf den Verkäufer wartete: Der Eintrag sagt es, und das Programm meldet sich von selbst wieder an. |
| **Begehrt** | Ein anderer Käufer kauft diesen Gegenstand gerade, oder der Verkäufer hat dich nicht eingeladen. Bei **Speicher (User-Mode)** fragt **Gegenstand ist gefragt, trotzdem teleportieren!** noch einmal nach ([Teleport-Einstellungen](#trade-teleport)). |
| **An anderen Käufer verloren** | Du bist gereist, aber der Gegenstand wurde vor deinem Kauf verkauft. |
| **Artikel verkauft** | Das Angebot wurde verkauft oder entfernt, bevor du reisen konntest. |
| **Nicht im Spiel** | Die Handelsseite sagt, dein Konto sei nicht im Spiel. Melde dich auf der Handelsseite mit dem Konto an, auf dem dein Charakter ist. Das Kaufen stoppt, bis du auf **Fortsetzen** klickst. |
| **Reise abgelehnt** | Die Handelsseite hat die Reise zum Verkäufer abgelehnt, nicht die Suche. Prüfe, ob die Gruppe der Suche die [POESESSID eines anderen Kontos](Trade-Cookies-DE#group-poesessid) hat und ob dein Charakter in der Liga der Suche ist. Klicke dann auf **Fortsetzen**. <!-- since 422 --> |
| „Ungültige Anfrage“ (Version 421 und älter) | Die Handelsseite hat die Reise zum Verkäufer mit HTTP 400 "Invalid query" abgelehnt. Das Programm spricht von der Suche, aber wenn die Suche verbunden ist und Gegenstände findet, sind ihr Link und ihre Liga meist in Ordnung. Prüfe mit **Speicher (User-Mode)**, ob die Gruppe der Suche die [POESESSID eines anderen Kontos](Trade-Cookies-DE#group-poesessid) hat. Klicke dann auf **Fortsetzen**. |
| **Anfragelimit** | Die Handelsseite hat gebeten zu warten. Sie läuft von selbst weiter. Je mehr Anfragen du schickst, desto länger lässt die Seite dich warten: von Sekunden bis zu einer halben Stunde. Lass weniger Suchen laufen. |
| **Nicht autorisiert** | Die Handelsseite hat deine Anmeldung nicht angenommen. [Kopiere eine frische POESESSID](Trade-Cookies-DE#copy) oder melde dich im Browser erneut an. |
| **Blockiert** | Die Handelsseite hat die Anfrage abgelehnt, oft weil sie eine Browserprüfung will. |
| **Wartung**, **Seite überlastet** | Die Handelsseite ist nicht erreichbar oder überlastet. Versuche es später. |
| **Versteck nicht gelernt** | Nur Packages: Diese Art von Versteck wird noch nicht unterstützt, deshalb wurde der Gegenstand übersprungen. |
| **Skipped: Spend Limit** (übersprungen: Ausgabelimit) | Dein [Ausgabelimit](#spend-limit) wäre überschritten worden. |
| **Unbekannt** | Der Kauf wurde abgeschickt, aber sein Ergebnis ist nicht sicher. Sieh in dein Inventar, bevor du denselben Gegenstand noch einmal kaufst. |

<a name="travels-but-does-not-buy"></a>

### Er reist jedes Mal, kauft aber nie

1. Lege die Währung in dein **Inventar**, nicht in die Truhe. Das ist der häufigste Grund. Lass POEFixer sie [nachfüllen](#currency-refill).
2. Prüfe das Gold und den freien Platz im Inventar. Handeln kostet auch Gold.
3. Hat dieser Charakter noch nie bei Ange gekauft, kaufe einmal von Hand einen Gegenstand bei ihr.
4. Sieh bei **Speicher (User-Mode)** unter **Handel → Einstellungen** nach: **Auto-Klick aktivieren** und **STRG beim Klicken halten** müssen an sein. Stelle das Spiel auf Fenster-Vollbild (windowed fullscreen) und berühre die Maus nicht, während er kauft.
5. Zwei Spielfenster sind offen: POEFixer arbeitet mit dem, das oben lag, als er sich verbunden hat. Schließe das andere oder wähle das richtige mit **Manuelle Prozessauswahl** unter **Konfiguration → Einstellungen**.
6. Teste mit einem billigen, häufigen Gegenstand, auf den es niemand eilig hat. Wird er gekauft, funktioniert alles, und du verlierst nur gegen schnellere Käufer.

Wird auch der billige Gegenstand nicht gekauft, [schicke dem Support das Protokoll](#logs) dieses Kaufs.

<a name="win-more-items"></a>

### Wie du mehr Gegenstände gewinnst

Viele Käufer und Bots wollen denselben billigen Gegenstand in derselben Sekunde. Niemand kann einen Anteil gewonnener Gegenstände versprechen, und keine Einstellung gewinnt alle. Das hilft:

- Halte die Währung mit [geschützten Feldern und Nachfüllen](#currency-refill) im Inventar, damit kein Kauf scheitert, weil sie fehlt.
- Suche nach Gegenständen, die weniger Leute beobachten. Ein sehr beliebter Gegenstand weit unter seinem Preis ist der schwierigste und oft nur ein Köder.
- Fasse die Suchen eng. Eine Suche, die alles findet, beschäftigt den Charakter mit schlechten Gegenständen, während ein guter vorbeigeht.
- Schalte bei **Speicher (User-Mode)** **Gegenstand ist gefragt, trotzdem teleportieren!** ein ([was es tut](#trade-teleport)).
- Bei **Speicher (User-Mode)** muss dein PC das Versteck des Verkäufers laden und die Maus bewegen. [Packages](#packages) braucht beides nicht, dafür aber einen Schlüssel mit Paket-Handel.
- Wähle bei Packages das [Gateway](#packages-sign-in), das dir am nächsten ist.
- Ein [Remote-TLS-Agent](Trade-Bridge-DE#remote-agent) auf einem eigenen Server kann neue Angebote früher bringen, wenn deine eigene Verbindung zur Handelsseite langsam ist. Der Kauf im Versteck des Verkäufers wird dadurch nicht schneller.
- Lass nicht viele Suchen gleichzeitig laufen: Die Handelsseite lässt dich dann warten.

<a name="trade-stopped"></a>

### Handel gestoppt: die Gründe

POEFixer hat zur Sicherheit alles Kaufen gestoppt. Die Zeile unter **Handel → Links** nennt den Grund. Behebe ihn und klicke dann auf **Fortsetzen**. Kommt derselbe Grund wieder, ist er noch nicht behoben.

| Die Zeile sagt | Was zu tun ist |
|---|---|
| Die Truhe ist voll, oder kein Tab würde die Gegenstände nehmen | Schaffe Platz oder füge unter Ziel-Truhen-Tabs einen weiteren Tab hinzu. Prüfe die Namen der Tabs. |
| Die Währung zum Nachfüllen ist ausgegangen | Lege diese Währung in den Quell-Tab. |
| Die Einstellungen für Auto-Einlagern lassen sich nicht anwenden | Nenne unter Ziel-Truhen-Tabs mindestens einen Tab, genau so geschrieben wie im Spiel. Bei **Speicher (User-Mode)** müssen die Tabs außerdem im sichtbaren Teil der Tab-Liste stehen: Schiebe sie in der Truhe weiter nach oben. |
| Der Rucksack hat keinen Platz und Auto-Einlagern ist aus | Schaffe Platz im Inventar oder schalte **Auto-Einlagern** ein. |
| Die Sitzung der Handelsseite gehört zu einem anderen Konto, oder das Spiel läuft nicht | Melde dich auf der Handelsseite mit dem Konto an, das spielt, und betritt das Spiel. |
| Die Handelsseite hat die Reise zum Verkäufer abgelehnt | Lösche mit **Speicher (User-Mode)** die POESESSID der Gruppe dieser Suche, wenn sie zu [einem anderen Konto](Trade-Cookies-DE#group-poesessid) gehört. Prüfe, ob dein Charakter in der Liga der Suche ist. Bleibt die Suche nach **Fortsetzen** auf **Pausiert**, stoppe sie und starte sie erneut. <!-- since 422 --> |
| Die Handelsseite hat die Suchanfrage abgelehnt (Version 421 und älter) | Es geht um die Reise zum Verkäufer. Wenn die Suche verbunden ist und Gegenstände findet, sind ihr Link und ihre Liga meist in Ordnung. Lösche mit **Speicher (User-Mode)** die POESESSID der Gruppe dieser Suche, wenn sie zu [einem anderen Konto](Trade-Cookies-DE#group-poesessid) gehört. Bleibt die Suche nach **Fortsetzen** auf **Pausiert**, stoppe sie und starte sie erneut. |
| Gold unter dem Minimum | Besorge Gold und melde dich dann erneut bei Packages an. |
| Ein Gegenstand hängt am Cursor, oder ein störender Gegenstand steckt im Währungsfeld | Räume den Gegenstand im Spiel weg. |
| Die automatische Neuanmeldung ist immer wieder fehlgeschlagen | Starte das Spiel und betritt es mit deinem Charakter. |
| Notfalltrennung durch AutoPot | Betritt das Spiel, wenn es sicher ist. |
| Der Spielprozess wurde gewechselt | Du hast ein anderes Spielfenster gewählt. Klicke auf **Fortsetzen**. |

Bei jedem anderen Text [schicke dem Support das Protokoll](#logs).

<a name="currency-filters"></a>

### Währungsfilter

Der Zahnrad-Knopf einer Suche öffnet die **Suchkonfiguration**. Ihre **Gewinnfilter** haben eine Zeile pro Währung:

1. Klicke auf **Währung hinzufügen** und wähle dann die Währung in der Liste der Zeile. Die Liste zeigt jede Währung, in der das Spiel Gegenstände bepreist, mit ihrem Symbol. Eine Währung, die schon eine andere Zeile benutzt, wird nicht angeboten.
2. Setze **Min** und **Max**: den niedrigsten und höchsten Preis in dieser Währung, den du zahlen willst. 0 heißt keine Grenze.
3. Hake **Anwenden** an, um die Zeile zu benutzen. Der Knopf × entfernt die Zeile.

Solange eine Zeile angehakt ist, kauft die Suche nur Gegenstände, deren Preis in einer angehakten Währung innerhalb des Bereichs dieser Zeile liegt. Ist keine Zeile angehakt, kauft sie zu jedem Preis. Eine Suche kann bis zu 8 Währungszeilen haben.

Die Reise zum Verkäufer verlangsamt der Filter nicht: Der Preis kommt mit dem Angebot, und das liest das Programm in jedem Fall. Aber auch ein Angebot, das der Filter ablehnt, muss erst gelesen werden. Setz deine Preisgrenze deshalb auch in der Suche auf der Handelsseite.

![Fenster Suchkonfiguration mit den Gewinnfiltern](https://i.imgur.com/FVWuORs.png)

<a name="search-settings"></a>

### Optionen einer Suche

Der Zahnrad-Knopf einer Suche öffnet die **Suchkonfiguration**. Außer den Währungsfiltern hat sie:

- **Auto-Wiederverbindung**: Die Suche verbindet sich von selbst wieder, wenn ihre Verbindung zur Handelsseite abbricht, egal wie lange der Ausfall dauert. Ist das bei **Integriert (tls-client)** aus, endet die Suche, wenn ihre Verbindung abbricht.
- **Benachrichtigung aktivieren**: ein Pop-up für diese Suche. Bei **Speicher (User-Mode)** kommt es, wenn die Suche einen Gegenstand findet, zu dem gereist wird; bei **Pakete (Paket-Snipe)** erst, nachdem ein Kauf bestätigt ist. Die Pop-ups brauchen außerdem **Desktop-Benachrichtigungen aktivieren** unter [Benachrichtigungen](#notifications).
- **Flüsterverzögerung aktivieren** und **Verzögerung (ms):** (1-10000, standardmäßig aus): wie lange nach den Gegenständen eines Verkäufers gewartet wird, bevor die nächsten bearbeitet werden. Der manuelle Kauf benutzt sie auch. Nach einer abgelehnten Reise wird nicht gewartet; bei **Pakete (Paket-Snipe)** nur nach einem gekauften Gegenstand.

Klicke auf **Speichern & Schließen**. Ein Zahnrad neben den **Gruppeneinstellungen** ist etwas anderes: Es gehört zur [Gruppe](#trade-groups). Ein anderer Link für eine laufende Suche gilt sofort: Die Suche verbindet sich damit neu.

<a name="trade-groups"></a>

### Gruppen, Reihenfolge, Export und Import

- Erstelle eine Gruppe mit dem Knopf Ordner-mit-Plus über den Suchen. Eine neue Gruppe wird am Ende angefügt und behält ihren Platz; eine Gruppe ohne Suchen bleibt, bis du sie löschst.
- Ziehe eine Suche am gepunkteten Griff vor ihrem Namen: Lege sie auf eine andere Suche, um sie dorthin zu setzen, oder auf die Kopfzeile einer Gruppe, um sie in diese Gruppe zu verschieben, auch wenn die Gruppe zugeklappt oder leer ist. Um eine Suche aus ihrer Gruppe zu nehmen, lege sie auf die Kopfzeile **Nicht gruppiert** am Ende; ist keine Suche ohne Gruppe, erscheint dort beim Ziehen ein Streifen dafür. Ziehe eine Gruppe am Griff vor ihrem Namen, um die Reihenfolge der Gruppen zu ändern. Die Reihenfolge wird gespeichert.
- Der Regler-Knopf einer Gruppe (**Gruppeneinstellungen**) benennt sie um, kopiert sie mit **Gruppe exportieren** in die Zwischenablage oder entfernt sie mit **Gruppe und ihre Suchen löschen**: Drücke diesen Knopf zweimal; nach dem ersten Druck zeigt er, wie viele Suchen gelöscht werden. Laufende Suchen der Gruppe werden vorher gestoppt. Ein Name, den schon eine andere Gruppe hat, wird abgelehnt. In den Setups **Integriert (tls-client)** und **Remote-TLS-Agent** enthalten die **Gruppeneinstellungen** auch die eigene **POESESSID** der Gruppe; siehe [Gruppen-POESESSID](Trade-Cookies-DE#group-poesessid). Mit **Speicher (User-Mode)** muss es die POESESSID des Kontos sein, das kauft. Bei mehreren Remote TLS agents wählt man in den **Gruppeneinstellungen** auch den **Agent** der Gruppe; siehe [Mehrere Agenten](Trade-Bridge-DE#several-agents). Im Setup **Integriert (tls-client)** wählt **Verbinden über** in den **Gruppeneinstellungen** eine Adresse dieses PCs für die Live-Suchen und Angebotsabrufe der Gruppe (nützlich mit mehreren Netzwerkverbindungen oder einer zweiten IP); Käufe nutzen immer die übliche Verbindung. Verschwindet diese Adresse, stoppen die Suchen der Gruppe und zeigen **Adresse fehlt**, statt eine andere Adresse zu benutzen.
- Der Export-Knopf über den Suchen (**Alle Gruppen und Suchen exportieren**) kopiert jede Gruppe und Suche in die Zwischenablage. Der Import-Knopf (**Suchen importieren**) öffnet ein Feld: Füge dort einen solchen Text ein (Strg+V oder **Aus der Zwischenablage einfügen**), prüfe die Vorschau der Gruppen, der hinzuzufügenden Suchen und der übersprungenen Einträge und klicke dann auf **Importieren**.
- Das Importieren fügt zu dem hinzu, was du hast: Eine Gruppe mit demselben Namen bekommt die neuen Suchen, neue Gruppen kommen ans Ende, und Suchen, die du schon hast, oder Adressen, die keine PoE-2-Handelssuchen sind, werden übersprungen. Importierte Suchen werden nicht gestartet. POESESSID, Laufzustand und Statistik sind nie Teil des Textes. Das TradeNode-Panel importiert denselben Text, aber nur seine Adressen von pathofexile2.com (ältere von www.pathofexile.com werden auch angenommen). Das Import-Feld nimmt eingefügten Text: Um eine vom TradeNode-Panel gespeicherte Datei einzulesen, öffne sie in einem Texteditor und kopiere ihren Text.
- Klicke mit rechts auf den Namen einer Suche und wähle unter **In die Gruppe verschieben** eine Gruppe, um sie ohne Ziehen zu verschieben.

<a name="auto-stash"></a>

### Käufe automatisch wegräumen

Zum Kaufen brauchst du das nicht. Ist es aus, kauft der Charakter und geht nach Hause, bis das Inventar voll ist.

1. Öffne **Handel → Einstellungen** und schalte **Auto-Einlagern** ein. Es ist standardmäßig aus. Stoppe zuerst deine Suchen: Solange sie laufen, lässt es sich nicht ändern.
2. Wähle unter **Einlagern in** deine eigene Truhe oder die Gildentruhe.
3. Füge unter Ziel-Truhen-Tabs die Namen der Tabs in der Reihenfolge hinzu, in der sie benutzt werden sollen. Nenne immer mindestens einen: Bei leerer Liste stoppt Packages den Handel, sofern nicht **Beliebigen freien 12x12/24x24-Tab nutzen** gewählt ist, und für die Gildentruhe braucht es immer einen Namen.
4. **Einlagern wenn Inventar >** legt fest, wie voll das Inventar werden darf, bevor der Charakter zur Truhe geht (standardmäßig 70 %). Geschützte Felder werden nicht mitgezählt.
5. Klicke unter Geschützte Inventarplätze die Felder an, die behalten werden müssen. Gegenstände in geschützten Feldern werden nie eingelagert.
6. Um auch Währung nachzufüllen, siehe [Währung nachfüllen](#currency-refill).
7. Wähle unter **Wenn Ziel-Tabs voll sind:** **Handel stoppen & benachrichtigen** oder **Beliebigen freien 12x12/24x24-Tab nutzen**.

Zum Ausschalten nimm den Haken bei **Auto-Einlagern** weg.

Einlagern und Nachfüllen können verschiedene Truhen benutzen, und jede Truhe hat ihre eigene Tab-Liste. Einige Felder rechts im Inventar bleiben immer für neue Käufe frei und lassen sich nicht schützen. Bis Version 427 sind das die vier rechtesten Spalten, du kannst also bis zu 40 Felder schützen. Bei vielen geschützten Feldern findet ein großer Gegenstand vielleicht keinen Platz, und POEFixer sagt es.

![Handel → Einstellungen mit Auto-Einlagern, geschützten Inventarplätzen und dem Auffüllen von Währung](https://i.imgur.com/GdIktzq.png)

Es funktioniert in beiden Scanmethoden. Was beim Handeln über das Spielfenster zutreffen muss:

- Die Truhe steht in deinem Versteck und ist erreichbar. Für die Gildentruhe stelle sie auch dort auf.
- Die Tab-Liste der Truhe ist sichtbar, und deine Ziel-Tabs liegen nicht in Ordnern. Sie müssen in ihrem sichtbaren Teil stehen. Findet sich dort keiner der genannten Tabs, wird nichts verschoben und der Handel hält mit einer Meldung an, außer **Beliebigen freien 12x12/24x24-Tab nutzen** ist gewählt.
- **Bewegungstaste:** (standardmäßig T) ist die Taste, mit der du dich im Spiel bewegst, und die Steuerungsart des Spiels ist Click to Move. Stelle im Spiel „Eingabemethode“ auf „Klicken, um zu bewegen“ (Click to Move): [so geht es](#click-to-move). Es muss eine Taste der Tastatur sein: Bewegst du dich im Spiel mit einer Maustaste, lege im Spiel eine zweite Taste fürs Bewegen fest.

Ein Tab gilt bei **Truhe-Füllschwelle** als voll (standardmäßig 90 %). Bei Packages steht sie auf derselben Seite. Bei **Speicher (User-Mode)** liegt sie hinter **Erweiterte Einstellungen...**, zusammen mit Zeiten für langsame Verbindungen, zum Beispiel **Stash-Öffnungsverzögerung (ms)**. Lass diese Werte, wie sie sind, sofern das Einlagern nicht fehlschlägt.

Stoppt ein Einlagern, prüfe die Tab-Namen, den freien Platz und den Zugang zu dieser Truhe.

<a name="click-to-move"></a>

### Das Spiel auf „Klicken, um zu bewegen“ (Click to Move) stellen

Überall, wo POEFixer deinen Charakter bewegt, muss im Spiel selbst „Klicken, um zu bewegen“ (Click to Move) eingestellt sein. Das gilt für den Weg zur Truhe ([Auto-Stash](#auto-stash) und [Währung nachfüllen](#currency-refill) mit **Speicher (User-Mode)**), zum NPC des [Währungsmarkts](#currency-exchange) und für [Follow Bot](#follow-bot). Mit „WASD“ bleibt der Charakter stehen, und die Truhe oder der Markt öffnet sich nicht.

1. Öffne im Spiel „Optionen“ → „Eingabe“.
2. Stelle „Eingabemethode“ auf „Klicken, um zu bewegen“.
3. Schließe die Optionen und starte die Funktion erneut.

Der Handel mit **Pakete (Paket-Snipe)** braucht das nicht: Dort wird im Spielfenster nichts angeklickt.

<a name="currency-refill"></a>

### Währung aus der Truhe nachfüllen

POEFixer kann Währung im Inventar halten und neue Stapel aus der Truhe nehmen. Für ein Feld, das du nicht eingerichtet hast, nimmt er nie Währung.

1. Schalte unter **Handel → Einstellungen** **Auto-Einlagern** ein.
2. Klicke unter Geschützte Inventarplätze auf ein Feld. Es wird grün: Es ist geschützt.
3. Klicke mit rechts auf dieses Feld und wähle die Währung. Für eine, die nicht in der Liste steht, nutze **Andere Währung** und tippe ihren genauen englischen Namen ein.
4. Lege bei **Pakete (Paket-Snipe)** im Fenster unter **Währungsstapel-Menge** fest, unter welcher Anzahl der Stapel aufgefüllt wird. 0 füllt das Feld nur, wenn es leer ist.
5. Wähle unter **Währung auffüllen aus** **Eigene Truhe** oder **Gildentruhe**.
6. Tippe unter Währungsquell-Tabs den Namen des Tabs ein, der die Währung enthält, und klicke auf **Hinzufügen**. Der Währungs-Tab funktioniert auch. Ohne Quell-Tab wird nichts nachgefüllt.

Wann nachgefüllt wird:

- Bei **Speicher (User-Mode)**: wenn alle Felder einer Währung leer sind. Ein Feld, das noch eine einzelne Kugel enthält, genügt, um zu warten.
- Bei Packages: wenn ein Feld leer ist oder weniger als die eingestellte Menge enthält.

Wird nicht nachgefüllt, prüfe:

- Der Name des Tabs ist genau wie im Spiel geschrieben, und er steht in der Liste der richtigen Truhe. Deine eigene Truhe und die Gildentruhe haben getrennte Listen.
- Der Quell-Tab enthält diese Währung wirklich. Wenn nicht, bekommst du **Währung nicht in der Truhe gefunden**, oder der Handel stoppt, weil die Währung ausgegangen ist.
- Bei **Speicher (User-Mode)** ist die Liste aller Tabs an der Seite der Truhe offen und der Quell-Tab liegt nicht in einem Ordner.
- Ist die Gildentruhe die Quelle, erlaubt dein Gildenrang, Gegenstände aus diesem Tab zu nehmen. Bei Packages wird ein Tab, der nichts hergibt, einige Besuche lang ausgelassen: Ändere den Rang oder nenne einen anderen Tab.

<a name="spend-limit"></a>
<a name="4-spend-limit"></a>

### Ausgaben begrenzen

1. Öffne **Handel → Ausgabelimit** und klicke auf **Limit hinzufügen**.
2. Wähle die **Währung** und den **Limitbetrag**. Der Betrag muss über 0 liegen.
3. Hake unter **Auf Links anwenden** die Suchen an. Ist keine angehakt, gilt das Limit für alle.
4. Klicke auf **Speichern**.

**Fortschritt** zeigt, wie viel ausgegeben wurde. Würde ein Kauf das Limit übersteigen, wird die Suche pausiert, und ein voller Zähler zeigt **ERREICHT**. Um weiterzumachen, setze das Limit zurück oder erhöhe es, stoppe dann die Suche und starte sie neu. Die Knöpfe in einer Zeile bearbeiten dieses Limit, setzen es zurück oder löschen es; **Alle zurücksetzen** setzt jeden Zähler auf null. Die Zähler beginnen auch nach einem Neustart von POEFixer bei null. Änderst du die Währung eines Limits, beginnt sein Zähler wieder bei null. **Limits pro Link** zeigt für jede Suche das Limit, das sie zuerst anhält, und die übrigen in Klammern.

Gut zu wissen:

- Ein Limit zählt nur eine Währung. Bei einem Limit für Exalted Orbs wird ein Gegenstand für Divine Orbs trotzdem gekauft. Füge für jede Währung, die du dabeihast, ein Limit hinzu.
- Es ist kein Höchstpreis für einen einzelnen Gegenstand. Dafür nutze die [Währungsfilter](#currency-filters) der Suche.
- Bei **Speicher (User-Mode)** und bei Manueller Kauf wird der Gegenstand, der das Limit übersteigen würde, nicht gekauft. Bei Packages kann ein letzter Gegenstand das Limit übersteigen, bevor die Suche pausiert: Lass dafür Spielraum.

[Zurück zum Inhalt](#contents)

<a name="currency-exchange"></a>

### Am Währungsmarkt handeln

Öffne **Handel → Währungsmarkt**. POEFixer erteilt von selbst Kauf- und Verkaufsaufträge an der Currency Exchange im Spiel, zwischen Käufen oder für sich allein, holt Erledigtes ab und legt es in die Truhe.

Der Währungsmarkt funktioniert in Speicher und in Packages. Im Speicher-Modus klickt er das echte Börsenfenster an, deshalb wartet er, bis der Charakter in einem Versteck steht, das Spiel das aktive Fenster ist und du Maus und Tastatur 10 Sekunden nicht berührt hast, und er tritt für jeden Kauf zur Seite; die Seite sagt, worauf er wartet. Bei einem Schlüssel ohne Paket-Handel ist die Seite gesperrt, solange Packages gewählt ist. Der Charakter muss in einem Versteck mit einem NPC der Currency Exchange sein. Stelle im Spiel „Eingabemethode“ auf „Klicken, um zu bewegen“ (Click to Move): [so geht es](#click-to-move). Im Speicher-Modus muss das Spiel außerdem auf Maus und Tastatur stehen, nicht auf der Controller-Oberfläche.

1. Öffne **Regeln** und klicke auf **Regel hinzufügen**. Wähle **Verkauf**, **Kauf** oder **Flip**, den Gegenstand, wofür du ihn handelst, und die Menge.
2. Setze den Preis: **Fester Preis** oder **Prozent vom Markt**. Ein Flip kauft zuerst und verkauft dann, was er erhalten hat, mit der Spanne, die du festlegst. Der Spread ist das Mindeste, was er aufschlägt: Ist der Markt gestiegen, verlangt er mehr.
3. Freiwillig: **Pro Tag** begrenzt, wie viel die Regel an einem Tag handelt; der letzte Auftrag des Tages ist nur so groß wie der Rest. Füge unter **Wann** Zeitfenster mit ihren Tagen und Stunden hinzu. Ein Fenster kann seinen eigenen Preis haben, und bei einem Preis nach dem Markt auch einen eigenen niedrigsten und höchsten Preis. Eine Regel, die ihren Auftrag am Ende eines Fensters schließt, platziert in dessen letzten 15 Minuten (bei Fenstern unter einer Stunde weniger) nichts mehr.
4. Die Zeile unter dem Editor zeigt den Auftrag, den die Regel aufgeben wird, oder was daran falsch ist. Klicke auf **Speichern**.
5. Mit eingeschaltetem **Zusammen mit dem Handel starten** läuft der Währungsmarkt immer, wenn der Handel läuft, solange eine Regel an ist. Klicke auf **Ohne Handel starten**, um ihn allein laufen zu lassen.

Es kann 30 Regeln geben, mit je bis zu 4 Zeitfenstern.

Die Seite **Optionen**:

- **Markt prüfen** liest die Marktpreise für Regeln mit **Prozent vom Markt**, standardmäßig alle 5 Minuten (**Intervall, Minuten**).
- **Goldreserve** (standardmäßig 100.000) und **Tägliches Goldlimit** halten Gold zurück. **Plätze frei halten** lässt Auftragsplätze für dich frei.
- **Währung aus geschützten Feldern ausgeben**: Aus, dann wartet eine Regel, deren Währung in einem geschützten Feld liegt, solange der Handel läuft.
- **Bei Marktbewegung neu listen** schließt einen Auftrag und gibt ihn zum neuen Preis neu auf; bei jedem Schließen geht die Goldgebühr des Auftrags verloren. **Marktbewegung, %** und **Neulistungen pro Tag** begrenzen das.
- **Erfüllte Aufträge automatisch abholen** holt erledigte Aufträge ins Inventar. **Auch von Hand platzierte Aufträge** holt auch deine eigenen Aufträge ab. Ein Flip braucht das automatische Abholen: Er verkauft nur, was abgeholt wurde.
- **Direkt nach dem Abholen einlagern** beendet jede Abholung mit einem Besuch der Truhe; Käufe warten solange. Darunter steht die Liste der Truhen-Tabs.

Aufträge bringen dein Gold nie unter deine Reserve oder das Handelsminimum plus 50.000. Ein voller Truhen-Tab löst eine Benachrichtigung aus, und der nächste Tab übernimmt. Bei wenig freiem Platz holt der Währungsmarkt in mehreren Fahrten ab und lässt geschützte Felder in Ruhe.

**Aufträge** zeigt jeden Auftrag mit seinem Fortschritt und einem Knopf zum Schließen oder Abholen; **Alle abholen** holt jeden erledigten ab. Beim Schließen eines Auftrags verfällt seine Goldgebühr. **Zeitplan** zeigt die Woche auf einen Blick, und **Verlauf** zeigt, was passiert ist, mit den Summen von heute und der Woche. Um zu wählen, welche Ereignisse des Währungsmarkts dich benachrichtigen, öffne **Konfiguration → Benachrichtigungen**.

Solange der Währungsmarkt wartet, nennt die Seite den Grund und oft die Zeit des nächsten Versuchs. Ein kurzer Verbindungsabbruch, ein langsamer Markt oder ein verfehlter Klick verlangt nichts von dir: Es geht von selbst weiter. In diesen Fällen kannst du etwas tun:

| Die Seite oder die Regel sagt | Was zu tun ist |
|---|---|
| **Du hast ihren Auftrag geschlossen** | Du hast den Auftrag hier oder im Spiel geschlossen. Er wird nicht noch einmal platziert, weil das die Goldgebühr ein zweites Mal kosten würde. Bearbeite die Regel oder schalte sie aus und wieder ein, dann geht es weiter. |
| **Ende ihres Auftrags unbekannt** | Der Auftrag wurde außerhalb des Programms geschlossen oder abgeholt. Verkaufe selbst, was er gekauft hat, und schalte die Regel dann aus und wieder ein: Sie beginnt neu mit einem Kauf. |
| **Mehr pro Auftrag kaufen** | Die Menge ist so klein, dass der Verkauf weit mehr als deinen Spread verlangen müsste. Erhöhe die Menge. |
| **Ihre Gegenstände sind nicht abgeholt** | Hole sie unter **Aufträge** ab oder schalte **Erfüllte Aufträge automatisch abholen** ein. |
| **Wartet auf deinen offenen Auftrag für dieses Paar** | Schließe diesen Auftrag oder hole ihn ab. |
| **Ihr Zeitfenster endet gleich** | Nichts: Die Regel macht in ihrem nächsten Fenster weiter. |
| **Kein Markt-NPC im Versteck** | Stelle den NPC in deinem Versteck auf. Danach geht es von selbst weiter. |
| Die Statusdatei konnte nicht gespeichert werden | Schaffe freien Speicherplatz und prüfe, dass der Programmordner nicht schreibgeschützt ist und dein Antivirenprogramm POEFixer nicht blockiert. Es geht von selbst weiter. |
| Der Währungsmarkt hat wegen eines Fehlers im Programm angehalten | Klicke noch einmal auf **Start**. Hält er wieder an, [schicke das Protokoll](#logs). |

<a name="trade-settings"></a>

### Alle Einstellungen unter Handel → Einstellungen

**Handel → Einstellungen** öffnet sich mit jeder Lizenz. Manche Einstellungen sind gesperrt, während eine Suche oder ein Kauf läuft: Stoppe zuerst.

| Gruppe | Was sie tut | Mehr |
|---|---|---|
| **Scanmethode** | **Speicher (User-Mode)** oder **Pakete (Paket-Snipe)** | [Handeln](#trade), [Packages](#packages) |
| **Auto-Einlagern** | Legt Käufe in die Truhe und füllt Währung nach | [Auto-Stash](#auto-stash) |
| **Handelsdatenquelle** | Wie POEFixer die Handelsseite erreicht | [Trade Bridge](Trade-Bridge-DE), [Handels-Cookies](Trade-Cookies-DE) |
| **Automatisierungssteuerung** | Wie beim Verkäufer gekauft wird | unten |
| **Teleport** | Was passiert, wenn jemand anderes den Gegenstand kauft | [Teleport-Einstellungen](#trade-teleport) |
| **AFK-Wiederherstellung**, **Automatische Neuverbindung** | Was nach einer Trennung passiert | [Nach einer Trennung zurückkommen](#trade-recovery) |

**Automatisierungssteuerung** bei **Speicher (User-Mode)**:

- **Auto-Klick aktivieren** (standardmäßig an): POEFixer klickt den Gegenstand für dich an. Aus, warnt er dich nur und bewegt nie die Maus; du reist und klickst selbst. Ein Gegenstand gilt dann nur als gekauft, wenn du ihn im Spiel mit Strg anklickst.
- **Klickanzahl** (1-10, standardmäßig 5): die meisten Klicks für einen Kauf. Er hört auf, sobald der Gegenstand in deinem Inventar ist. Bei mehreren Gegenständen eines Verkäufers gilt jeder erst als gekauft, wenn er in deinem Rucksack angekommen ist.
- **Such-Timeout (Sek)** (1-60, standardmäßig 11): wie lange im Versteck des Verkäufers nach dem Gegenstand gesucht wird. Der Ladebildschirm zählt nicht mit.
- **STRG beim Klicken halten** (standardmäßig an): Lass es an. Ohne das wird nichts gekauft.

In beiden Scanmethoden:

- **Ratenbegrenzung aktivieren** (standardmäßig an): POEFixer pausiert, bevor die Anfragegrenze der Handelsseite erreicht ist. Aus, kann die Seite deine Adresse eine Weile sperren. Mit **Browser-Erweiterung** bremst das nichts im Voraus, aber eine Wartezeit, die die Handelsseite nennt, hält alle Suchen und den manuellen Kauf an, bis sie vorbei ist, egal was du hier einstellst. So brauchst du weniger Anfragen: [Manueller Kauf](#live-search-and-manual-buy), [Live-Suche](#trade-teleport-limit).
- **Auto-Versteck (/hideout)** (standardmäßig an): Der Charakter kehrt nach den Käufen in dein Versteck zurück. Aus, geht er trotzdem nach Hause, wenn [Auto-Stash](#auto-stash) Platz schaffen muss.

**Paketkauf** bei **Pakete (Paket-Snipe)**:

- **Kaufzeit beim Verkäufer** (3-60 Sekunden, standardmäßig 10): wie lange ein Kauf dauern darf, nachdem der Charakter das Versteck des Verkäufers betreten hat. Ist der Gegenstand schon weg, beendet das den Besuch sofort.

<a name="trade-teleport"></a>

### Teleport-Einstellungen

**Teleport erzwingen** gibt es bei **Speicher (User-Mode)** nicht mehr: Die Handelsseite nimmt eine erzwungene erste Anfrage nicht mehr an. Nutze dort stattdessen **Gegenstand ist gefragt, trotzdem teleportieren!**. **Teleport erzwingen** gibt es weiterhin bei **Pakete (Paket-Snipe)**.

Diese Einstellungen stehen unter **Handel → Einstellungen → Teleport**. Sie zählen, wenn ein anderer Käufer denselben Gegenstand schon kauft. Welche du siehst, hängt von der Scanmethode ab.

**Gegenstand ist gefragt, trotzdem teleportieren!** (nur Speicher (User-Mode), standardmäßig aus): Antwortet die Handelsseite, dass der Gegenstand gefragt ist, schickt POEFixer die Anfrage noch einmal, so als würdest du auf der Seite "Teleport anyway?" drücken. Der andere Käufer kann trotzdem schneller sein.

**Teleport erzwingen** (nur Pakete (Paket-Snipe), standardmäßig aus):

- Aus: Zuerst wird eine gewöhnliche Reiseanfrage geschickt. Nur wenn das Spiel antwortet, dass ein anderer Käufer den Gegenstand schon kauft, schickt das Programm sie noch einmal, diesmal erzwungen.
- An: Die erzwungene Anfrage wird sofort geschickt.

Wenn du den Haken setzt, zeigt das Programm diese Warnung und bittet dich, auf **Trotzdem aktivieren** oder **Abbrechen** zu klicken:

> SEHR HOHES SPERRRISIKO! Erzwungenes Teleportieren kann zu einer dauerhaften Kontosperre ohne Wiederherstellungsmöglichkeit führen. Nutzung auf eigene Gefahr. Eine erfolgreiche Reise garantiert nicht, dass der Gegenstand noch verfügbar ist.

Zum Ausschalten leere das Kästchen. Das wirkt sofort. Die Wahl bleibt nach einem Neustart erhalten.

<a name="trade-recovery"></a>

### Nach einer Trennung zurückkommen

**AFK-Wiederherstellung** wird bei **Speicher (User-Mode)** angezeigt. Sie wirkt, während der Handel läuft.

- **Automatischer Login** (standardmäßig an): Nach einem Rauswurf in die Lobby oder bei einem hängenden Ladebildschirm klickt POEFixer im Spiel auf Log In und Play und handelt weiter. Aus, pausiert der Handel, bis du dich selbst angemeldet hast. Ein minimiertes Spiel wird dafür wieder nach vorne geholt.
- **Timeout für Trennung bei hängendem Ladebildschirm** (10-300 Sekunden, standardmäßig 120): wie lange ein Ladebildschirm stehen darf, bevor POEFixer das Spiel trennt und sich neu anmeldet. Ein zu niedriger Wert unterbricht langsame, aber gesunde Ladevorgänge.

Schließt sich das Spiel, pausiert der Handel, und ein wartender manueller Kauf wird abgebrochen. Hat dich die **Auto-Trennen**-Funktion von AutoPot in die Lobby gesetzt, meldet sich POEFixer nicht neu an: Der Handel stoppt, bis du auf **Fortsetzen** klickst.

**Automatische Neuverbindung** wird bei **Pakete (Paket-Snipe)** angezeigt.

- **Automatisch neu verbinden** (standardmäßig an): Bricht die Kontositzung ab, meldet sich POEFixer neu an und handelt weiter.
- **Versuche pro Ausfall** (1-10, standardmäßig 3), **Wartezeit vor jedem Versuch** (3-120 Sekunden, standardmäßig 10).
- **Schritt-Timeout**: wie lange ein Schritt der Anmeldung dauern darf. Erhöhe ihn bei langsamer Verbindung.
- **Versteck-Instanz erneuern (nach der Anmeldung und stündlich)**: siehe [Den Handel am Laufen halten](#packages-keep-running).

[Zurück zum Inhalt](#contents)

<a name="packages"></a>

## Packages: Handeln bei geschlossenem Spiel

Packages meldet deinen Charakter aus POEFixer heraus an. Du kannst das Spiel schließen, und es muss auf diesem Computer nicht einmal installiert sein, aber POEFixer muss weiterlaufen. Benutzt du Trade Bridge, lass auch den Browser offen.

Es braucht einen Schlüssel mit Paket-Handel. Ohne ihn steht statt der Anmeldung ein Schloss mit **Paket-Handel freischalten** ([Lizenzen](#free-and-paid)).

<a name="packages-questions"></a>

### Packages: ein zweites Konto, ein Server, was andere sehen

- **Kann ich währenddessen auf demselben Computer ein anderes Konto spielen?** Ja. Starte das Spiel und melde dich mit dem anderen Konto an. Nur das handelnde Konto darf nicht gleichzeitig im Spiel sein: Meldest du es dort an, endet die Handelssitzung.
- **Können zwei Konten gleichzeitig mit Packages handeln?** Nicht in einer Kopie des Programms. Du brauchst eine zweite Kopie in einem eigenen Ordner und einen zweiten Schlüssel mit Paket-Handel.
- **Läuft es auf einem gemieteten Server (VPS)?** Ja, auf einem mit Windows. Das Spiel muss dort nicht installiert sein. Schalte unter **Konfiguration → Einstellungen** **Spiel nicht suchen** ein.
- **Kann mein Computer aus sein?** Nein, POEFixer muss laufen. Handeln bei ausgeschaltetem Computer ist [TradeNode](TradeNode-DE), ein eigenes Abonnement.
- **Kann ich mich über Steam anmelden?** Nein. Packages braucht die E-Mail und das Passwort des Spielkontos.
- **Die Sitzung endete, und die Meldung sagt, die Geländesignatur des Gebiets "has never been learned". Was jetzt?** Der Charakter steht an einem Ort, den das Programm nicht betreten kann. Starte das Spiel normal, bring den Charakter in sein eigenes Versteck, verlasse das Spiel und melde dich unter **Pakete (Paket-Snipe)** neu an.
- **Wo ist mein Charakter?** Er ist online und wartet in seinem Versteck. Er reist zu den Verkäufern und kommt zurück. Es gibt kein Spielfenster zum Zusehen; die **Handelsprotokolle** zeigen, was er tut.
- **Ist es sicher?** Keine Art des automatischen Handelns ist vor einem Bann sicher, auch diese nicht. Benutze kein Konto, dessen Verlust du dir nicht leisten kannst.

<a name="packages-sign-in"></a>

### Bei Packages anmelden

1. Stoppe die laufenden Suchen und öffne **Handel → Einstellungen**.
2. Wähle **Pakete (Paket-Snipe)** als Scanmethode.
3. Gib **Konto-E-Mail** und **Passwort** ein. Nimm das Spielkonto, das zu deiner Anmeldung auf der Handelsseite passt. Lass **Charakter** leer, um später aus einer Liste zu wählen.
4. Hake **Auf diesem Rechner merken** an, wenn POEFixer die Angaben behalten soll. Sie werden verschlüsselt auf diesem PC gespeichert; ohne Haken wird nichts gespeichert.
5. Klicke auf **Anmelden**. Wirst du danach gefragt, gib den per E-Mail geschickten Code unter **Code** ein und klicke auf **Senden**. Der Code hat 10 Zeichen, 0-9 und a-f. Wird einer abgelehnt, kommt ein neuer per E-Mail: Gib den neuesten ein.
6. Erscheint die Charakterliste, wähle deinen Charakter mit **Spielen**.
7. Warte auf **Charakter online - bereit zum Handeln** und starte dann eine Suche unter **Handel → Links**.

Deine Verbindung zur Handelsseite wird weiterhin gebraucht. Die Anmeldung bei Packages ersetzt weder [Trade Bridge](Trade-Bridge-DE) noch die [Handels-Cookies](Trade-Cookies-DE).

Nur eine Spielsitzung kann das Konto gleichzeitig nutzen. Bevor du dieses Konto im normalen Spielclient spielst, stoppe den Handel und klicke auf **Trennen**.

Wird die Anmeldung abgelehnt, zeigt die Zeile „sign-in refused“ mit einer Nummer und dem Grund. E-Mail oder Passwort wurden nicht angenommen: Gib beides noch einmal ein. Das Spiel wurde aktualisiert: Mit deinem Konto ist alles in Ordnung, aktualisiere POEFixer oder versuche es später.

Der Knopf **Einstellungen** neben **Trennen** öffnet die Liste der Gateways, der Spielserver, die die Anmeldung nutzen kann. Je näher dir das Gateway ist, desto besser. **Aus Client-Protokoll lernen** fügt die Gateways hinzu, die dein Spiel benutzt hat; der Spielpfad muss zuerst unter **Eingeschränkter Benutzer** eingestellt sein. Ist das Konto angemeldet, während du ein anderes Gateway wählst, fragt POEFixer zuerst, trennt dann und meldet sich über das neue neu an. Deine Wahl bleibt nach einem Neustart erhalten.

<a name="packages-keep-running"></a>

### Den Handel am Laufen halten

- **Automatisch neu verbinden** unter **Automatische Neuverbindung** meldet sich nach einer verlorenen Verbindung neu an ([Details](#trade-recovery)). Eine Abfrage nach einem E-Mail-Code oder Charakter braucht weiterhin deine Aufmerksamkeit.
- **Versteck-Instanz erneuern (nach der Anmeldung und stündlich)** (unter **Automatische Neuverbindung**, standardmäßig an): Nach jeder Anmeldung zieht der Charakter einmal in eine neue Instanz seines eigenen Verstecks um, bevor etwas gekauft wird, damit Käufe von einem Spielserver nahe dem Anmelde-Gateway starten. Danach zieht er einmal pro Stunde, während er in seinem eigenen Versteck wartet, wieder in eine neue Kopie des Verstecks, bis die Kopie auf einem anderen Spielserver liegt (höchstens 10 Versuche). Die stündliche Erneuerung wartet auf einen ruhigen Moment und schickt den Charakter nie eigens dafür nach Hause. Die Live-Suchen pausieren, und Käufe warten solange ein paar Sekunden. Ein Charakter, der sich außerhalb seines Verstecks anmeldet, bleibt, wo er ist.
- **Mindestgold** (standardmäßig 50.000) stoppt und trennt den Paket-Handel, wenn das Gold des Charakters darunter liegt. Das Feld wird unter **Handel → Einstellungen** angezeigt, solange **Auto-Einlagern** an ist. Fülle das Gold des Charakters auf, bevor du dich neu anmeldest.
- Eine Zeile über das Warten auf den Goldstand heißt, dass POEFixer auf den aktuellen Stand wartet. Lass das abschließen; es heißt nicht, dass das Gold null ist.
- [Auto-Stash](#auto-stash) und das Nachfüllen von Währung funktionieren ohne Spielfenster. Mit eingeschaltetem **Auto-Versteck (/hideout)** geht der Charakter nach einem Kauf nach Hause, und der Besuch der Truhe folgt; ist es aus, geht er nur nach Hause, wenn das Inventar geleert werden muss.
- Ist **Auto-Einlagern** aus, stoppt der Paket-Handel, wenn das Inventar keinen Platz für den Gegenstand hat, der gekauft wird. Dieser Gegenstand wird nicht gekauft, und es wird keine Währung dafür ausgegeben. POEFixer zeigt die Desktop-Benachrichtigung **Kein Platz für den Gegenstand: Handel gestoppt**; ist das Ereignis **Handel gestoppt** eingeschaltet, informieren dich auch Discord oder Telegram. Schaffe im Spiel Platz im Inventar (oder schalte **Auto-Einlagern** ein) und klicke dann unter **Handel → Links** auf **Fortsetzen**.
- Wird das Versteck eines Verkäufers noch nicht unterstützt, wird dieser Kauf übersprungen, und das Protokoll sagt **Versteck nicht gelernt**. Andere Angebote sind nicht betroffen.

Online zu sein zeigt, dass der Charakter verbunden ist. Das Kaufprotokoll zeigt, ob ein Gegenstand wirklich gekauft wurde.

<a name="tradenode"></a>
<a name="tradenode-features"></a>
<a name="tradenode-regional"></a>
<a name="tradenode-easy"></a>
<a name="tradenode-subscriptions"></a>
<a name="tradenode-accounts"></a>
<a name="tradenode-schedule"></a>
<a name="tradenode-ips"></a>

## TradeNode: Handeln bei ausgeschaltetem Computer

TradeNode ist ein gehosteter Dienst für Path of Exile 2 und Path of Exile 1. Er kauft weiter, während dein Computer aus ist, und du steuerst ihn in einem Web-Panel. POEFixer muss nicht laufen.

Alles darüber steht auf einer eigenen Seite, [TradeNode](TradeNode-DE):

- [Was er tut](TradeNode-DE#tradenode-features), [Ersteinrichtung](TradeNode-DE#tradenode-first-setup) und [Abonnements](TradeNode-DE#tradenode-subscriptions)
- [Spielkonten](TradeNode-DE#tradenode-accounts), [Zeitplan](TradeNode-DE#tradenode-schedule), [Helfer in der Nähe der Verkäufer](TradeNode-DE#tradenode-regional) und [zusätzliche IPs](TradeNode-DE#tradenode-ips)
- [Benachrichtigungen](TradeNode-DE#tradenode-notifications) und [Hilfe](TradeNode-DE#tradenode-help)

Du kannst Suchen mit [Export und Import](#trade-groups) von **Handel → Links** ins Panel und zurück bringen.

[Zurück zum Inhalt](#contents)

<a name="maps"></a>

## Karten und Overlays

Diese Funktionen brauchen PoE 2, das auf diesem PC läuft, mit deinem Charakter im Spiel. Schalte nur die Informationen ein, die du sehen willst.

<a name="radar"></a>
<a name="7-radar-poe-2"></a>

### Radar: Dinge auf der Karte finden

Der Tab **Radar** braucht einen bezahlten Schlüssel. Das gilt für alle seine Seiten: den Kampagnenführer, die Liga-Mechaniken, die Irrlichter des Wildwood, die Buff-Symbole, den Expeditionsplaner und die Runeshape-Gewichte. Er funktioniert mit Maus und Tastatur und mit einem Controller.

1. Öffne **Radar** und schalte **Radar-Overlay aktivieren** ein. Nimm den Haken weg, um das Radar auszublenden.
2. Betritt ein Gebiet. In Städten und Verstecken ist das Radar ausgeblendet, sofern du das nicht in den [Allgemeinen Einstellungen](#radar-general) änderst.
3. Wähle die Symbole für Monster, Truhen und Ausgänge in der [Symbolverwaltung](#radar-icons).
4. Nutze [Objekte](#radar-objects), um ein Ziel und eine Route dorthin hinzuzufügen.

![Karten-Overlay im Spiel mit Routen, dem begehbaren Bereich und Objekten](https://i.imgur.com/fts7rV9.jpeg)

Die anderen Seiten sind **Kampagne** ([Führer durch die Akte](#campaign-guide)), **Grand Expedition** ([Planer](#expedition)) und **RuneShape** ([Gewichte und Routen](#runeshapes)).

<a name="radar-limits"></a>

### Was das Radar aus der Ferne nicht zeigen kann

**Abysses, Strongboxes und Essences: nein.** Es gibt kein Symbol, keinen Pfeil und keinen Pfad dorthin, bevor du in die Nähe kommst. Der Spielserver schickt sie erst dann, deshalb zeigt sie keine Einstellung und kein bezahlter Schlüssel früher.

**Supplies, Breach, Monolith und Waygate: ja.** Ihr Ort ist bekannt, sobald du eine Endgame-Karte betrittst, und das Radar zeichnet zu jedem von ihnen einen Pfad. **Monolith** ist hier der Steinkreis dieser Liga, nicht der Kristall, der eine Essence enthält. Siehe [Symbole und Liga-Mechaniken](#radar-icons).

Das Radar kann nur zeigen, was das Spiel schon an deinen PC geschickt hat. Dasselbe gilt für alles andere, das erst erscheint, wenn du hingehst.

Bekannte Punkte einer Karte und Räume lassen sich sofort anzeigen: Füge sie unter [Objekte](#radar-objects) mit **POI von Karte hinzufügen** oder **Raum von Karte hinzufügen** hinzu. Findest du etwas in einer Liste nicht, sieh in der anderen nach.

<a name="radar-general"></a>

### Allgemeine Radar-Einstellungen

Öffne **Radar → Allgemeine Einstellungen**.

| Einstellung | Was sie tut | Standard |
|---|---|---|
| **Terrain-Overlay (Maphack)** | Zeichnet den begehbaren Boden des Gebiets auf die Spielkarte, auch dort, wo du noch nicht warst. Farbe und Randstärke wählst du neben dem Kästchen | an |
| **Zeichenradius riesiger Karten** | Zeichnet in sehr großen Gebieten, etwa auf den Ebenen der Sekhema-Prüfung, nur so weit um dich herum. 0 zeichnet die ganze Karte und kann FPS kosten | 2100 |
| **In Städten/Verstecken ausblenden** | Kein Radar in Städten und Verstecken | an |
| **Bei Pause ausblenden** | Kein Radar, solange das Spielmenü offen ist | an |
| **Entfernte Entitäten ausblenden** | Blendet Objekte aus, die weiter als etwa anderthalb Bildschirme entfernt sind | aus |
| **Spielernamen zeichnen** | Schreibt die Namen anderer Spieler hin | aus |
| **Spiel-Zoom** | Schiebt die Kamera weiter hinaus, als das Spiel erlaubt. Setze den Haken und dann den Faktor von 1.0 (die Grenze des Spiels) bis 10.0 | aus |

Zum Ausschalten leere das Kästchen. **Terrain-Overlay (Maphack)** zeigt mehr von der Karte als das Spiel, und **Spiel-Zoom** ändert einen Wert im laufenden Spiel. Das Programm zeigt dafür keine eigene Warnung. Das ist kein Versprechen, dass sie für dein Konto sicher sind: Nutze sie auf eigenes Risiko.

Sagt ein Hinweis, dass der Spiel-Zoom pausiert ist, konnte POEFixer die Daten der aktuellen Spielversion nicht prüfen. Er kommt von selbst zurück, nachdem die Daten aktualisiert wurden.

<a name="radar-objects"></a>

### Objekte, interessante Orte und Routen

Öffne **Radar → Objekte**.

- **PathFinder aktivieren** (standardmäßig an) zeichnet Routen zu deinen Zielen. **Mehrfarbig** gibt jeder Route ihre eigene Farbe.
- **Interessante Orte (POI)** zeigt Beschriftungen wichtiger Orte. **Text-Hintergrund** macht sie leichter lesbar.

So fügst du ein Ziel hinzu:

1. Betritt das Gebiet. Für ein Objekt oder einen interessanten Ort öffne auch die Spielkarte.
2. Klicke auf **POI von Karte hinzufügen**, **Entität von Karte hinzufügen** oder **Raum von Karte hinzufügen** und wähle das Ziel auf der Karte. Ein Raumziel führt zu einem Raum statt zu einem einzelnen Objekt.
3. Stelle im Fenster den Namen, die Farbe, **Pfad zeichnen** und **Als Symbol anzeigen** ein. **Pfad immer anzeigen** behält die Route, nachdem du das Ziel erreicht hast. **Anzahl:** ist, wie viele du erwartest; 0 zeigt alle. Ohne das endet die Route dort, auch wenn du auf dieselbe Karte zurückkommst.
4. Klicke auf **Speichern**. Ein Ziel braucht einen Pfad und eine Gebiets-ID, oder `*` für jedes Gebiet; was fehlt, sagt das Fenster in Rot.

**Zu viele Pfade, oder du willst nur einige, zum Beispiel nur Bosse und Expeditionen:**

- Leere das Kästchen eines Ziels, das du nicht brauchst. Das Programm bringt viele Ziele mit, etwa Bosse und Ausgänge.
- Um den Marker zu behalten und nur seinen Pfad loszuwerden, klicke auf den Bearbeiten-Knopf des Ziels und nimm den Haken bei **Pfad zeichnen** weg.
- Supplies, Ritual, Breach, Monolith und Waygate stehen nicht in dieser Liste: Klicke auf ihr Zahnrad unter [Symbolverwaltung → Liga-Mechaniken](#radar-icons).
- Um gar keine Pfade zu haben, nimm den Haken bei **PathFinder aktivieren** weg.

Deine Ziele stehen unter **Endgame**, **Akte (Level < 65)** und **Raumziele (Endgame)** oder **Raumziele (Level < 65)**. Jede Zeile hat ein Kästchen zum Abschalten, einen Knopf zum Bearbeiten und einen zum Entfernen. Ziele unter **Ignorieren** werden nie gezeichnet.

Du kannst die drei Knöpfe zum Hinzufügen unter **Schnelltasten → System-Hotkeys** auf Tasten legen. Diese Tasten wirken, solange das Spiel oder POEFixer vorne ist und du nicht in ein Feld tippst.

![Radar → Objekte mit Einstellungen für Pfade, interessante Orte und Objektfilter](https://i.imgur.com/StyMbBp.png)

<a name="radar-icons"></a>

### Symbole, Liga-Mechaniken und versteckte Monster

Öffne **Radar → Symbolverwaltung**. Klicke auf ein Symbol, um ein anderes Bild zu wählen. Die Zahl daneben ist seine Größe auf dem Radar; 0 blendet es aus. **Größe für alle Symbole** mit **Anwenden** gibt jedem Symbol dieselbe Größe, auch denen, die jetzt auf 0 stehen.

**Liga-Mechaniken.** Ja, das Radar zeigt den Weg zur Supplies-Truhe und zu Ritual, Breach, Monolith und Waygate. Symbol und Pfad sind standardmäßig an. Sie erscheinen auf Endgame-Karten (Gebietsstufe 65 und höher), nicht in der Kampagne. So änderst du eine davon:

1. Öffne **Symbolverwaltung → Liga-Mechaniken** und klicke auf das Zahnrad ihrer Zeile.
2. **Auf dem Radar anzeigen** schaltet Symbol und Pfad ein oder aus.
3. **Pfad dorthin zeichnen** schaltet nur den Pfad ein oder aus. Seine Farbe steht daneben.
4. **Pfad bis zum Abschluss behalten**: Aus, endet der Pfad, sobald du nahe gekommen bist.

Ist der Block **Liga-Mechaniken** nicht da, ist dein Programm alt: Aktualisiere es. Eine geöffnete Supplies-Truhe und ein geschlossener Breach verschwinden von der Karte. Ein erledigtes Ritual, Monolith oder Waygate behält ein inaktives Symbol und verliert seinen Pfad.

Manche Monster verstecken sich unter der Erde, bis du nahe kommst. Das Radar zeigt auch ihre Symbole. Um einen Monstertyp erst zu sehen, nachdem er herausgekommen ist, öffne unter **Symbolverwaltung → Basis-Symbole** das Zahnrad dieses Typs und nimm den Haken bei **Unter der Erde verborgene Monster anzeigen** weg. Die Symbolgröße des Typs gilt weiterhin: 0 blendet ihn aus.

**Wildwood.** Die Irrlichter gehören zum Radar, deshalb brauchen sie einen bezahlten Schlüssel. Wähle unter **Azmeri-Irrlichter** die Irrlicht-Markierungen, die du brauchst. Die Wildwood-Optionen können das verbleibende Licht, Brennstoff-Irrlichter, Lichtbomben und Routen zu den Helfern anzeigen. **Irrlicht-Ansammlungen anzeigen**, **Route zu Brennstoff-Irrlichtern und Lichtbomben** und **Brennstoffanzeige im Wildwood anzeigen** schalten jeden Teil ein oder aus. Um die Lichtanzeige zu verschieben, öffne das POEFixer-Menü und ziehe sie. Über ihren Zahnrad-Knopf kannst du sie auch sperren oder aus dem Spiel herausnehmen ([Informationsfenster anordnen](#info-windows)).

<a name="buff-icons"></a>

### Buff-Symbole über dir und den Monstern

POEFixer kann die aktiven Buffs und Debuffs von Charakteren und Monstern als Reihe von Symbolen anzeigen: auf dem Radar über dem Symbol, im Spiel über dem Lebensbalken. Ein Symbol kann auch die Anzahl der Stapel zeigen, zum Beispiel eines Debuffs, den du auf einen Boss gelegt hast. Es gehört zum Tab **Radar**, braucht also einen bezahlten Schlüssel, und ist standardmäßig aus. Für deine eigenen Buffs gibt es auch das kostenlose Plugin Buff Overlay.

1. Öffne **Radar → Symbolverwaltung** und schalte **Buff-Symbole aktivieren** ein.
2. Klicke unter **Basis-Symbole** auf das Zahnrad neben einem Typ, zum Beispiel seltene Monster.
3. Hake **Anzeigen** in der Spalte Radar, in der Spalte Spiel oder in beiden an. Ein Typ ohne Haken zeigt nichts.
4. Wähle den Stil **Timer**, hake **Wert** an, um zu sehen, was der Buff gewährt, und stelle die **Symbolgröße** ein.
5. Hake darunter unter **Buffs** und **Debuffs** die anzuzeigenden Buffs an. **Alle an** und **Alle aus** wirken auf die Buffs, die die Suche gefunden hat. **Ausgeblendet** enthält Buffs, die das Spiel selbst nie anzeigt.

**Buff-Namen anzeigen** schreibt den Namen über jedes Symbol. Schalte es ein, um herauszufinden, welchen du abwählen willst. **Max. Symbole auf dem Radar** und **Max. Symbole im Spiel** (1-16) begrenzen die Reihe; der Rest wird zu +N. **Buff-Lese-Radius** (20-400) ist, wie weit von dir Buffs gelesen werden; deine eigenen werden immer gelesen.

Um es zu beenden, schalte **Buff-Symbole aktivieren** aus. Deine Auswahl bleibt erhalten.

<a name="campaign-guide"></a>

### Kampagnenführer: was in den Akten zu tun ist

Der Kampagnenführer zeigt Ausgänge, Gebietsbosse und Questziele der Akte auf der Karte, mit einem Pfad zum nächsten Schritt. Er gehört zum Tab **Radar** und braucht einen bezahlten Schlüssel. Du brauchst dafür kein Plugin. Er zeigt nur den Weg: Er spielt die Kampagne nicht für dich.

Er zeichnet, wohin die Geschichte als Nächstes führt, was eine dauerhafte Belohnung gibt und wohin jeder Ausgang führt. Er liest den Questfortschritt deines Charakters aus dem Spiel, deshalb verschwinden erledigte Schritte.

1. Schalte **Radar-Overlay aktivieren** ein.
2. Öffne **Radar → Kampagne**. **Kampagnenführer anzeigen** ist standardmäßig an.
3. Schalte unter **Akte** die gewünschten Akte ein. Akt 5 und 6 sind standardmäßig an. Akt 1-4 sind aus, weil die älteren Akt-Ziele unter **Radar → Objekte** sie abdecken.
4. Wähle unter **Was das Radar zeigt** die Arten von Zielen.

| Einstellung | Was sie tut |
|---|---|
| **Questfortschritt verwenden** | An: Erledigte Schritte sind ausgeblendet, der nächste Schritt hat eine Nummer. Aus: Alles im Gebiet wird gezeigt |
| **Hauptgeschichte (immer angezeigt)** | Der nächste Schritt der Geschichte und sein Ausgang. Klicke auf die Farbe, um sie zu ändern |
| **Dauerhafte Belohnungen** | Passive Punkte und Waffenset-Punkte, Geist, Widerstände, Leben, Talisman-Plätze |
| **Nützlich** | Gebietsbosse, Freischaltungen für Crafting und Händler |
| **Optional** | Nebenobjekte und Truhen ohne bleibende Belohnung (standardmäßig aus) |
| **Zielnamen auf der Karte** | Schreibt den Kurznamen des Ziels und seine Belohnung hin |
| **Zielgebiete an Gebietsübergängen** | Schreibt hin, wohin ein sichtbarer Ausgang führt |
| **Namen der übrigen Ausgänge** | Benennt auch Ausgänge, die du gerade nicht brauchst; zu ihnen wird keine Route gezeichnet |
| **Infofenster mit den nächsten Schritten** | Ein kleines Fenster mit dem nächsten Questschritt, auch in Städten. Verschiebe es, während das Menü offen ist |

**Dieses Gebiet** listet die Ziele des Gebiets auf, in dem du bist. *noch nicht gefunden* heißt, dass der Ort erscheint, wenn du näher kommst.

**Alter Akt-Helfer (meine Ziele)** schaltet deine eigenen Akt-Ziele aus **Radar → Objekte** in jedem Gebiet ein oder aus. Wo der Kampagnenführer angezeigt wird, ersetzt er sie; hake **auch in Gebieten, in denen der Kampagnenführer angezeigt wird** an, um beide zu sehen.

Um den Führer zu beenden, schalte **Kampagnenführer anzeigen** aus. Sagt die Seite, dass der Questfortschritt für diese Spielversion nicht verfügbar ist, werden die Routen trotzdem gezeichnet, und nichts wird ausgeblendet.

<a name="runeshapes"></a>

### Runeshapes: Gewichte, Routen und Preise

Das Radar zeigt Runeshapes mit ihren Runen, der besten Belohnung und ihrem Preis. Öffne **Radar → RuneShape**, um sie nach den Runen zu bewerten, die dir gefallen:

- **Gewichte auf der Karte anzeigen** schreibt neben jeden Runeshape das Gewicht der besten Runenkombination: Grün ist gut, Rot ist schlecht.
- **Pfad zum besten Runeshape** zeichnet eine Route zu dem mit dem höchsten Gewicht. Wenn du ihn erreichst, führt die Route zum nächstbesten weiter.
- **Mindestgewicht**: Keine Route, wenn der beste unter diesem Wert liegt. -100 heißt immer.
- **Glühende Runen anzeigen** markiert einen Monolithen, der auf einem glühenden Sockel eine Rune aus deiner Liste hat oder bekommen kann. Füge eine Rune mit **+ Rune hinzufügen...** hinzu.

Alle vier beginnen ausgeschaltet oder auf "immer". Stelle das Gewicht jeder Rune in der Liste auf derselben Seite ein.

Für das Aussehen der Kartenbeschriftung klicke auf das Zahnrad von Runeshape in **Radar → Symbolverwaltung**. Dort wählst du, was die Beschriftung zeigt (**Runen (Sockel)**, **Belohnung**, **Farbe**, **Preis**), die **Preiswährung** und die Taste für **Runeshape anzeigen/ausblenden**. Unter **Eigene Preise** kannst du einer Belohnung ohne Preis einen geben; ein automatisch gefundener Preis hat immer Vorrang. Eine Belohnung übernimmt nie den Preis einer anderen Stufe oder eines Gegenstands mit ähnlichem Namen.

<a name="expedition"></a>

### Expedition: Sprengladungen planen und Belohnungen vergleichen

Der Expeditionshelfer ist kein Plugin. Er ist im Programm: **Radar → Grand Expedition**, und er braucht wie das übrige Radar einen bezahlten Schlüssel. Die Standardeinstellungen funktionieren; ändere die Gewichte später, wenn dein Build unter einer bestimmten Rune leidet.

Öffne **Radar → Grand Expedition**. **Expeditionsplaner aktivieren** schaltet den Planer ein oder aus (standardmäßig an). **Runen-Overlay anzeigen** ist ein Fenster mit den Runen, die die Monster auf der geplanten Route bekommen. Es zeigt auch die Remnants, die eine Öl- oder Fassexplosion erfasst.

- Unter **Planereinstellungen** wählst du Prioritäten und Dinge, die vermieden werden sollen. Lies die vorgeschlagene Route, bevor du Sprengladungen setzt. **Auto (aus dem Spiel)** liest Explosionsradius und Entfernung aus der Karte; lass es an.
- **Belohnungen** listet entdeckte Belohnungen und ihren geschätzten Wert auf. Wähle die aktuelle Begegnung oder alle entdeckten Belohnungen.
- **Belohnungsübersicht** schaltet die Belohnungsliste ein oder aus. **Separates Fenster** zeigt die Liste neben dem Spiel statt nur im Menü.

![Expeditionsplaner im Spiel mit nummerierten Sprengladungen und dem Runen-Overlay](https://i.imgur.com/lpN8hA7.jpeg)

Die Belohnungssumme zählt eine gewählte oder die beste verfügbare Belohnung pro Monolith, nicht alle möglichen Wahlen zusammen. Ein unbekannter Preis ist keine Belohnung mit Wert null. Früher gesehene Einträge können aufgelistet bleiben, wenn du weggehst.

Auf normalen Karten bestimmt **Zielradius auf normalen Karten**, wie weit der Planer nach Zielen sucht. Erhöhe ihn, wenn deine eigenen Ziele fehlen; verringere ihn, wenn die Route eine benachbarte Expedition einschließt. Grand Expeditions ändert das nicht.

**Teure Belohnungen priorisieren** macht einen Remnant, dessen Belohnung mindestens **Teuer ab** wert ist, zu einem festen Halt der Route. **Größtes Pack zuletzt** verschiebt die größte Monstergruppe ans Ende der Route. Unter **Gewichte: Truhen/Tresore/Sonstiges** und **Relikt-Gewichte** ignoriert 0 ein Ziel, und 100 geht immer dorthin; ein Relikt mit einem schlechten Modifikator kann unter 0 gesetzt werden, um es zu meiden. Die Eigenschaften der Relikte stehen in der Sprache des Spiels da.

**Runengewichte** legen fest, was jede Rune auf dem Remnant wert ist, der sie hinzufügt. **Übertragungsgewichte** legen fest, was eine leuchtende Rune auf jedem späteren Remnant wert ist, zu dem die Kette sie trägt. Gib einer Rune ein hohes Übertragungsgewicht, und der Planer setzt ihren Remnant früh in die Kette, sodass die Rune jeden Remnant danach verstärkt. Eine Rune ohne eigenes Übertragungsgewicht folgt ihrem Runengewicht, und ihr Schieberegler ist abgedunkelt; klicke mit rechts auf einen Regler, damit er wieder folgt.

Ein goldener Rahmen in der Liste der Runenkombinationen im Spiel markiert die Kombination, mit der die geplante Route bei diesem Remnant rechnet: eine Zeile, solange der Remnant auf der Route oder im Kreis eines schon gelegten Sprengsatzes liegt. Ausgewählt wird sie nach **Runengewichte** und **Übertragungsgewichte**. Mit **Teure Belohnungen priorisieren** (von Anfang an eingeschaltet) kommt eine Kombination, deren Belohnung mindestens **Teuer ab** wert ist, zuerst; darunter richtet sich der Rahmen nicht nach dem Preis. Du kannst eine andere Zeile wählen, dann plant der Planer mit ihr. Schaltest du **Expeditionsplaner aktivieren** aus, verschwindet der Rahmen zusammen mit der Route. Grüne und rote Zahlen neben den Zeilen sind etwas anderes: Das Plugin [Ninja Pricer](#ninja-pricer) schreibt dort das gesamte Runengewicht hin, aus den getrennten Gewichten unter **Radar → RuneShape**.

![Radar → Grand Expedition → Planereinstellungen](https://i.imgur.com/QV1C1lX.png)

**Warte auf die Sprengladungsanzahl der Expedition** heißt, dass der Planer auf Spielinformationen wartet. Warte, bis die Begegnung bereit ist, bevor du die Route benutzt.

Eine Sprengladung auf dem markierten Punkt startet keine neue Berechnung: Die Route geht zum nächsten Punkt weiter. Die Route wird neu berechnet, wenn du eine Ladung abseits davon setzt oder eine Platzierung rückgängig machst (sie ist ausgeblendet, bis die neue Route bereit ist), und wenn beim Gehen neue Ziele in Sicht kommen. In diesem Fall zeigt das Runenfenster **Plan veraltet**, dann **Route wird berechnet...**, und die alte Route bleibt auf dem Bildschirm, bis die neue sie ersetzt.

<a name="atlas"></a>
<a name="11-atlas"></a>

### Atlas: die nächste Karte wählen

Das Atlas-Overlay funktioniert in der kostenlosen Version. Du brauchst keine besondere Konfiguration: Schalte es ein und nutze die Standardeinstellungen. Wonach du suchst, hängt davon ab, was du farmst.

Öffne **Atlas** und schalte **Atlas-Overlay** ein, dann öffne den Weltatlas am Kartengerät und schließe das Inventar: Das Overlay blendet sich aus, solange das Inventar offen ist. Es gibt keine Taste, die das Overlay ein- und ausschaltet.

**Zeige nur die Karten, die du willst.** Tippe sie in die Suche auf der Seite **Suchen** ein. Solange etwas in der Suche steht, haben nur die gefundenen Karten eine Kartenbeschriftung; alle anderen verlieren ihren Namen. Leere das Feld und schalte die gespeicherten Suchen aus, um wieder jede Karte zu sehen. (Bei eingeschalteter **Nebel-des-Krieges-Ansicht** behalten die Karten im Nebel ihre Beschriftung.) Um einigen Karten einen eigenen Namen oder eine eigene Farbe zu geben, nutze eine [Kartengruppe](#atlas-display); eine Karte selbst lässt sich nicht umbenennen. Das Overlay funktioniert auch in einer Karte, während der Grand Mirror of Delirium eine Karte wählt.

![Atlas-Overlay auf dem Weltatlas](https://i.imgur.com/6yS0rVn.jpeg)

Tippe unter **Suchen** einen Kartennamen, einen Inhalt wie Breach oder einen Modifikator ein; trenne mehrere mit Kommas. Jeder Treffer bekommt eine Linie von der Bildschirmmitte, und Treffer außerhalb des Bildschirms werden an seinem Rand festgehalten.

- Wähle **Route durch Karten**, um den Weg durch den aufgedeckten Atlas zu sehen. Die Zahl neben dem Ziel zeigt, wie viele Karten du abschließen musst, bevor es verfügbar wird. Solange eine Route noch nicht bekannt ist oder eine Karte nicht erreicht werden kann, hat der Treffer seine Karte, aber keine Linie. Ein weit entfernter Treffer hängt nur am Rand, solange ein Teil seiner Route auf dem Bildschirm ist.
- **Entfernungslimit** ignoriert Treffer in weit entfernten Regionen.
- Setze einen Begriff in Anführungszeichen, um nur genau diesen Namen zu finden, Groß- und Kleinschreibung eingeschlossen: `"Headhunter"` findet die Belohnung Headhunter des Spielerverstecks, aber nicht den Modifikator Headhunters. Ohne Anführungszeichen passt jeder Teil eines Namens, egal ob groß oder klein geschrieben.
- **Auch in Karteneigenschaften suchen** findet Inhalte und Modifikatoren, zum Beispiel die englische Suche `All Verisium Remnants` oder `Area contains +3 Verisium Remnants`. Es findet auch ein Spielerversteck nach seiner Belohnung, zum Beispiel `Divine Orb`, in der Sprache des Spiels oder auf Englisch; die Belohnung wird als Beschriftung über dem Kärtchen dieses Verstecks angezeigt, und sein Tooltip nennt die englische Belohnung, wenn das Spiel sie in einer anderen Sprache schreibt. Es findet auch einen Rekrutierungsaußenposten nach den Truppen, die er anbietet, zum Beispiel `Spined Necromancer`, in der Sprache des Spiels oder auf Englisch. Die Truppen werden als Beschriftung über dem Kärtchen des Außenpostens angezeigt; sind sie rekrutierbar, beginnt die Beschriftung mit ihrer Anzahl, zum Beispiel `27x Subdued Behemoth`, und Veteran- oder Elite-Truppen zeigen ihren Rang nach dem Namen. Bis ein Außenposten betreten werden kann, sagt das Spiel nicht, wie viele Truppen er hat, und die Beschriftung zeigt keine Zahl. Ein Außenposten, an dem das Spiel 0 Truppen zeigt, wird über sie nicht gefunden, und seine Beschriftung beginnt mit `0x`: Seine Truppen wurden alle rekrutiert, oder ein Turm mit einer einzigartigen Tafel hat die Karten um ihn geöffnet.
- Die Kästchen darunter wählen, was durchsucht wird: **Belohnungen der Spielerverstecke**, **Truppen der Außenposten**, **Inhalte und Modifikatoren**, **Insel-Gerüchte** und **Biome**. Schalte **Kartennamen** aus, um Karten nur nach ihren Eigenschaften zu finden. Während **Truppen der Außenposten** an ist, findet ein Wort eines Truppennamens, zum Beispiel `Karui`, die Außenposten, die diese Truppen anbieten, aber keine Armee-Schlachtkarten und keine Karten nach ihrem Biom. Tippe mehr vom Namen, um diese zu finden, zum Beispiel `Karui castle`.
- Halte häufige Suchen unter **Gespeicherte Suchen** fest und schalte jede ein oder aus. Jede zeichnet in ihrer eigenen Farbe und kann **Eigene Anzeigeeinstellungen** haben. Die Reihenfolge ist die Priorität: Eine Karte, die mehrere Suchen finden, nimmt Farbe und Linieneinstellungen der höchsten, und das Suchfeld kommt immer zuerst. Ziehe eine Suche am Griff links in ihrer Zeile, um sie zu verschieben.

Wenn eine Einstellung Karten ausblendet, die deine Suche findet, sagt das eine Zeile unter dem Suchfeld, zum Beispiel *12 Karten gefunden, 8 davon sind durch „Abgeschlossene Karten ausblenden“ verborgen*. Drücke **Anzeigen**, um auszuschalten, was die Zeile nennt: eine Einstellung oder beide. Die Zeile erscheint nur, solange der Atlas offen ist. <!-- since 423 -->

![Tab Suchen des Atlas-Overlays](https://i.imgur.com/mArESoU.png)

<a name="atlas-hideouts"></a>

### Spielerverstecke finden und was die Suche übersieht

**Spielerverstecke im Nebel des Krieges: nein.** Sie lassen sich nicht mehr anzeigen oder suchen, und ihre Belohnungen auch nicht. Das Spiel (GGG) hat das endgültig abgestellt. Es ist kein Fehler von POEFixer, und keine Einstellung bringt es zurück. Du musst den Atlas dort zuerst aufdecken.

**Spielerverstecke im offenen Teil des Atlas: ja.** Öffne **Atlas → Suchen** und tippe:

- `"Player Hideout"` in Anführungszeichen, um alle zu finden, in der Sprache deines Spiels, wenn es nicht Englisch ist. Das Wort `hideout` allein findet auch die Karten, die du selbst als Versteck beanspruchen kannst, und die Karten mit dem Player Hideout Modifier, und die stören;
- oder die Belohnung in Anführungszeichen, zum Beispiel `"Headhunter"`. Mehrere trennst du mit Kommas: `"Mageblood", "Headhunter", "Mirror of Kalandra"`. In Anführungszeichen findet die Suche nur diese Belohnung. Ohne sie findet `Headhunter` auch jede Karte mit dem Modifikator Headhunters, und diese Karten stören. **Auch in Karteneigenschaften suchen** und **Belohnungen der Spielerverstecke** müssen angehakt sein; sie sind es von Anfang an. Die Belohnung steht über dem Kärtchen des Verstecks.

Wird eine erwartete Karte nicht gefunden:

- Das Spiel lädt den Atlas in Teilen, nur um die Stelle herum, die du ansiehst. Scrolle einmal schnell über den ganzen Atlas: Die Suche findet die Karten, die das Spiel geladen hat. Weit weg kann es einen Moment dauern, bis die Namen erscheinen.
- Du siehst eine Nebelwand oder nur einen kleinen Teil des Atlas, auch mit entferntem Nebel: Das Spiel selbst zeigt die Karten nur bis zu einer bestimmten Entfernung von deinen offenen Karten. POEFixer kann das nicht ändern. Spiele Karten in dieser Richtung.
- Tippe die Belohnung auf Englisch oder in der Sprache deines Spiels. In Anführungszeichen muss sie genau wie im Spiel geschrieben sein, auch mit den Großbuchstaben: `"headhunter"` findet nichts. Die Anzahl spielt keine Rolle: `"Divine Orb"` findet auch 10x Divine Orb.

**Einstellungen, die ein Player Hideout** oder eine andere Karte auf dem offenen Teil des Atlas verbergen können:

- **Noch nicht betretbare Karten ausblenden** (Anzeige, anfangs aus): blendet jede Karte aus, neben der keine abgeschlossene Karte liegt, auch wenn die Suche sie findet. Ein Player Hideout, das du noch nicht erreicht hast, ist so eine Karte. Schalte es aus.
- **Abgeschlossene Karten ausblenden** (Anzeige, anfangs an): blendet die Karten aus, die du schon abgeschlossen hast, auch vor der Suche. Schalte es aus.
- Sieh dir die Zeile unter dem Suchfeld an: Sie sagt, wie viele der gefundenen Karten diese beiden Einstellungen ausblenden. **Anzeigen** schaltet die genannte Einstellung aus, oder beide. Eine abgeschlossene Karte, die du noch betreten kannst, wird vor einer Suche nicht verborgen. <!-- since 423 -->
- **Entfernungslimit** (Suche): lässt unter seinem höchsten Wert ferne Karten aus.
- **Kartennamen** (Suche): Ohne dieses Häkchen findet `"Player Hideout"` nichts. Ohne **Auch in Karteneigenschaften suchen** oder **Belohnungen der Spielerverstecke** findet die Belohnung nichts.
- Eine eingeschaltete gespeicherte Suche: Solange irgendeine Suche an ist, haben nur die Karten ein Kärtchen, die eine der Suchen findet.
- **Nebel-des-Krieges-Ansicht** (Anzeige): Solange sie an ist, hat eine Karte auf dem offenen Teil nur dann ein Kärtchen, wenn eine Suche sie findet.
- **Linie zu jedem Treffer zeichnen** (Suche): Ohne sie zeigt nichts auf ein gefundenes Versteck außerhalb des Bildschirms; du siehst es erst, wenn du dorthin scrollst.
- **Belohnung des Spielerverstecks** auf **Icons und Biome** ausgeblendet: Nur die Beschriftung mit der Belohnung verschwindet, das Kärtchen bleibt.

Um Karten einer Art eine eigene Farbe zu geben, lege sie in eine [Kartengruppe](#atlas-display).

<a name="atlas-castles"></a>

### Burgen auf dem Atlas finden

Öffne **Atlas → Suche** und tippe den Namen der Burg: `Burg der Karui`, `Burg der Maraketh` oder `Burg der Ezomyten`, in einem englischen Spiel `Karui Castle`, `Maraketh Castle` oder `Ezomyte Castle`. Das Wort `burg` (`castle`) allein findet die Burgen aller Fraktionen.

Die Karten der Region um eine Burg tragen ihren Namen als Biom, deshalb findet die Suche auch sie, oft Dutzende. So siehst du nur die Burgen:

1. Entferne unter **Auch in Karteneigenschaften suchen** den Haken bei **Biome**. Lass **Kartennamen** angehakt.
2. Tippe den Namen so, wie dein Spiel ihn schreibt.

Nichts gefunden? Scrolle einmal schnell über den ganzen Atlas: Das Spiel lädt die Karten nur rund um die Stelle, die du ansiehst. Setze den Haken bei **Biome** wieder, wenn du Karten nach ihrem Biom suchst.

<a name="atlas-display"></a>

### Atlas: Anzeige, Icons, Hervorhebungen und Kartengruppen

Unter **Anzeige** zeigt die **Vorschau** deine Kartenbeschriftungen so, wie sie im Spiel aussehen. Stelle **Gesamtgröße** und die Farben der Kärtchen ein, dazu **Abgeschlossene Karten ausblenden** und **Noch nicht betretbare Karten ausblenden**. **Nebel-des-Krieges-Ansicht** zeigt die noch im Nebel liegenden Karten innerhalb des Bildschirms mit ihren Verbindungen. **Verfügbarkeitslinien** färben jede Verbindung danach, ob die Karte jetzt betreten werden kann. Das Spiel markiert einen Außenposten als abgeschlossen, sobald du seine Truppen rekrutierst, deshalb blendet **Abgeschlossene Karten ausblenden** ihn auch aus.

Eine abgeschlossene Karte, die du noch betreten kannst, auch eine gescheiterte Zitadelle, bleibt sichtbar, solange eine Suche sie findet, obwohl **Abgeschlossene Karten ausblenden** an ist. Eine abgeschlossene Karte, die du nicht mehr betreten kannst, bleibt verborgen. <!-- since 423 -->

![Tab Anzeige des Atlas-Overlays mit der Vorschau der Kartenbeschriftungen](https://i.imgur.com/0ZhoXMe.png)

Unter **Icons und Biome** wählst du, wo Inhalts-Icons erscheinen und welche Inhaltsarten angezeigt werden (die Beschriftung **Truppen des Rekrutierungsaußenpostens** ist eine davon); halte die Maus über ein Icon im Atlas, um seine Beschreibung zu sehen. Die Biom-Ränder färben jedes Kärtchen nach dem Biom seiner Karte.

![Tab Icons und Biome des Atlas-Overlays](https://i.imgur.com/zfNvUlu.png)

Unter **Hervorhebungen** hältst du die Maus über ein Schiff der Uncharted Waters, um die Karten hervorzuheben, die sein Kartieren öffnet. Halte **Strg** oder deine **Anheft-Taste**, um die Hervorhebung zu behalten, während du die Maus bewegst. Während der Grand Mirror eine Karte wählt, leuchtet jedes gültige Ziel. Die Tabelle der Insel-Gerüchte erscheint beim Darüberfahren; Strg+Alt verschiebt sie und heftet sie an. Ein Gerücht liest sich, wie das Spiel es in deiner Spielsprache schreibt (ein englisches Spiel zeigt die eigene englische Zeile des Overlays), seine Aktivität in der Sprache des Programms; die Suche findet beides und auch die englischen Wörter.

![Mit Strg angeheftete Hervorhebung eines Schiffs der Uncharted Waters mit der Tabelle der Insel-Gerüchte](https://i.imgur.com/kFXvcf0.png)

Unter **Kartengruppen** nehmen die Kärtchen der Karten einer Gruppe deren Farben an. Die Namen einer Gruppe passen nicht nur auf Kartennamen, sondern auch auf die Belohnung eines Spielerverstecks, die Truppen eines Rekrutierungsaußenpostens und auf Inhalte, Modifikatoren und das Insel-Gerücht einer Karte. Im Atlas legst du mit Strg + Linksklick auf ein Kärtchen die Karte in eine Gruppe oder eine gespeicherte Suche. **Als gespeicherte Suche verwenden** macht aus einer Gruppe eine gespeicherte Suche.

<a name="atlas-advanced"></a>

### Atlas: Position, Controller und Zoom

Öffne **Atlas → Erweitert**.

- **Versatz X** und **Versatz Y** verschieben das ganze Overlay. Nutze sie nur, wenn jedes Kärtchen um denselben Betrag neben seinem Kartensymbol sitzt.
- **Controller-Layout erzwingen**: Hake es nur an, wenn das Overlay den Atlas nicht findet, während du mit einem Gamepad spielst.
- **Zoom aktivieren** zoomt den Atlas weiter heraus, als das Spiel erlaubt. Es ist standardmäßig aus. Das Programm zeigt diese Warnung und verlangt **Ich verstehe, aktivieren**:

> Der Atlas-Zoom funktioniert, indem er einen Aufruf in den Spielprozess einschleust (ein kurzlebiger Remote-Thread, der die spieleigene Zoom-Funktion ausführt). Genau nach solchen Aktionen suchen Anti-Cheat-Systeme, daher birgt die Nutzung ein echtes Risiko der Erkennung und eines Banns. Nutze sie selten und auf eigene Gefahr. Im Zweifel lass sie aus.

Um ihn nicht mehr zu nutzen, nimm den Haken bei **Zoom aktivieren** weg. **Alles zurücksetzen** oben im Tab stellt die Standardeinstellungen des Atlas wieder her.

<a name="atlas-report"></a>

### Der Atlas zeigt nichts: einen Atlas-Bericht schicken

Zeigt das Overlay in deinem Atlas nichts, prüfe zuerst:

1. **Atlas-Overlay** ist an, dein Charakter ist im Spiel, und das Inventar ist geschlossen.
2. Das Suchfeld ist leer und die gespeicherten Suchen sind aus: Eine Suche, die nichts findet, blendet jedes Kärtchen aus.
3. Hatte das Spiel gerade ein Update? Warte, bis POEFixer seine neuen Spieldaten hat, oder installiere sein Update.
4. Starte POEFixer neu.

Zeigt es immer noch nichts, klicke oben im Tab auf **Atlas-Bericht** und öffne den Atlas am Kartengerät; klicke auf **Der Atlas ist jetzt offen**, wenn der Bericht nicht von selbst startet. Eine Textdatei wird im Ordner `Logs\Atlas` gespeichert, und **Ordner öffnen** zeigt sie. Schicke diese Datei an den Support. Sie beschreibt das Programm, das Spiel und deine Atlas-Einstellungen und enthält keinen Lizenzschlüssel und keine Konto- oder Charakterdaten.

<a name="temple"></a>

### Tempel: den Vaal-Tempel planen und den nächsten Zug sehen
<!-- since 425 -->

Der Tab **Tempel** hilft dir, den Vaal-Tempel von Atziri (Fate of the Vaal) zu bauen. Er liest deinen Tempel, die angebotenen Karten und deine Medaillons aus dem Spiel, vergleicht sie mit einem Plan und sagt dir, welche Karte wohin gehört und warum. Er liest und zeigt nur an: Die Karten setzt du selbst.

1. Öffne **Tempel** und dort die Seite **Pläne**. Wähle einen Plan und klicke auf **Diesem Plan folgen**. Für den ersten Tempel nimm *Boss-Rush* (am einfachsten) oder *Schmiedering*.
2. Geh im Spiel zu den Vaal-Ruinen und klicke einmal auf die Tempelkonsole. Erst dann lädt das Spiel den Tempel. Davor bittet dich der Tab, sie zu öffnen, oder er zeigt den letzten Tempel des Charakters, den du spielst. Nach einem neuen Gebiet machst du das noch einmal.
3. Öffne die Seite **Assistent**. Die Nummern im Raster und unter **Nächste Züge** geben an, in welcher Reihenfolge du die Karten setzt; die Zeilen unter jedem Zug sagen, warum. Eine Karte, die unter **Besser nicht setzen** steht, bringt gerade nichts.

Ein Feld heißt nach einem Buchstaben und einer Zahl: E9 ist der Eingang, E1 das Feld vor Atziri. Im Raster heißt Blau: noch zu bauen. Rot heißt: Ein Raum von dir ist dem Plan im Weg. Ein weißer Pfeil heißt: Der Raum braucht ein höheres Level. Eine Karte **Weg** wird mit ihren offenen Seiten gezeichnet, weil nur die richtige Form passt.

**Kristalle** oben im Tab sagt, wie viele du hast, von höchstens 60. Das Programm liest die Zahl, wenn du die Tempelkonsole öffnest, während dieser Tab offen ist; auf Atlas-Karten kann sie deshalb veraltet sein. Nimm dort [Farm Counter](#farm-counter-crystals).

**Du hast schon einen Tempel?** Du musst nichts abreißen. Auf der Seite **Pläne** sagt die grüne Zeile jedes Plans, wie viele deiner Räume er nutzen kann. Sind Räume oder der Architekt im Weg, bietet der **Assistent** **Plan an meinen Tempel anpassen** an: Er speichert eine Kopie des Plans, die deine Räume behält und die Route um sie herumführt, und sagt, was das kostet. Würde ein Plan andersherum deutlich mehr von deinen Räumen nutzen, bietet er **Plan spiegeln** an. Pläne mit einer Baureihenfolge gehen von selbst zur nächsten Etappe weiter.

**Du willst nur die kürzeste Route?** Klicke auf der Seite **Pläne** unter **Aus deinem Tempel** auf **Route zu Atziri** oder **Route zum Architekten**: Das Programm macht einen Plan mit möglichst wenigen neuen Wegen durch deinen Tempel.

**Wenn der Tempel schließt**, fallen einige Räume und Wege weg. Wie viele, verrät das Spiel nicht, deshalb sind die Zahlen Schätzungen; nach drei eigenen Schließungen rechnet das Programm mit dem, was es in deinem Tempel gezählt hat. Räume am Ende einer Kette trifft es zuerst. **Gefährdetes markieren** zeigt im Raster, was wegfallen kann. Häng billige Pufferräume als Sackgassen an: Sie können statt der Räume wegfallen, die du willst. Willst du einen Boss töten, wähle dort **Nach einem Boss**, dann rechnen die Züge mit dem größeren Verlust. Nach einer Schließung nennt der Tab die Felder, die du verloren hast. Fällt ein Raum oder Weg weg, an dem andere hängen, bleibt an seiner Stelle ein **vorläufiger Weg** mit gestricheltem Rahmen. Ein Raum kann daneben stehen, aber keine Wegkarte lässt sich anschließen.

**Medaillons.** Die Liste sagt bei jedem Medaillon, das du hast, ob du es einsetzen sollst, und bei welchem Raum, oder ob du es aufheben sollst. Bietet die Konsole des Architekten Eingeschränkte Räume an, stehen die drei besten mit ihren Feldern in der Liste. Welche Schatzkammern du bevorzugst, wählst du auf der Seite **Räume**; diese Wahl zählt auch mit Plan.

**Ein Layout aus einem Video oder Guide.** Kopiere den Link, öffne **Pläne** und klicke auf **Einfügen**. Es funktionieren die Links von sulozor.github.io, poe2way.com, exiledb.com, ninthskygames.com und ex3ma1.github.io, und auch eine Nachricht, die so einen Link enthält. **Link kopieren** macht aus deinem eigenen Plan so einen Link. Auf der Seite **Editor** kannst du einen Plan zeichnen oder die Kopie eines Plans ändern. Hast du danach einen anderen Plan angeklickt, zeigt **Importiertes Layout** wieder das eingefügte.

**Kein Plan oder nicht im Spiel?** Ohne Plan richten sich die Züge nach den Räumen, die du auf der Seite **Räume** mit „Daumen hoch“ markierst. Kann das Programm den Tempel nicht lesen, klicke auf **Von Hand eintragen** und zeichne ihn im **Editor**; wähle danach auf der Seite **Assistent** die Karten, die dir angeboten werden. Öffnest du die Tempelkonsole das nächste Mal, ersetzt der Tempel aus dem Spiel den markierten.

**Über dem Spiel:** Hake auf der Seite **Assistent** die Option **Nächste Züge über dem Spiel anzeigen** an. Dann zeigt ein kleines Fenster das Raster und die nummerierten Züge, solange du Karten zu setzen hast. Hast du Atlas-Passiven des Tempels genommen, hake sie unter **Tempel → Einstellungen** an.

<a name="health-bars"></a>
<a name="10-healthbars"></a>

### Lebensbalken: Leben leichter sehen

Öffne **Lebensbalken** und schalte **Lebensbalken anzeigen** ein; nimm den Haken weg, um sie auszublenden. Die **Vorschau** oben zeichnet jede Gruppe genau so, wie sie im Spiel aussieht; klicke auf einen Beispielbalken, um seine Gruppe zu bearbeiten.

![Lebensbalken und Buff-Symbole über Monstern im Spiel](https://i.imgur.com/bsrMHeB.png)

Wähle unter **Aussehen** eine Gruppe: **Normal**, **Magisch**, **Selten**, **Einzigartig**, **Diener**, **Gruppe** oder **Du**. Wähle für jede Gruppe die anzuzeigenden Zeilen (**Leben**, **Energieschild** und **Mana** für deinen eigenen Charakter), die Größe, die **Segmente**, den **Text** über dem Balken und die Farben. **Nur bei Schaden** hält große Gruppen lesbar: Unberührte Monster zeichnen nichts. **Seltenheitsrahmen** umrandet den Balken in der Seltenheitsfarbe, während das Leben rot bleibt.

Textformate: **Prozent** (`72%`), **Kurz** (Leben plus Energieschild, `8.30K`) und **Aktuell / Maximum** (`7500/10000`, jede Ressource in ihrer eigenen Farbe). Bei deinem Charakter ist das Maximum die Kapazität nach Reservierung, und Werte darüber bleiben sichtbar, etwa `7500/5000`.

![Tab Aussehen der Lebensbalken mit gewählter Gruppe Selten](https://i.imgur.com/U3L0Jbd.png)

Unter **Verhalten** wählst du, wo Balken erscheinen (**In Städten**, **In Verstecken**), wie sie sich bewegen (**Flüssige Bewegung**, **Schadensspur**, **Ein- und ausblenden**), die allgemeine **Balkenskalierung** und **Textgröße** und die Markierung **Gnadenschlag (Culling Strike)**. Die Markierung wird nur auf Gegnerbalken gezeichnet, bei den 30 / 20 / 10 / 5 % des Spiels, sofern du die Zahlen nicht an deinen Build anpasst.

![Tab Verhalten der Lebensbalken](https://i.imgur.com/jOpwQGh.png)

Unter **Ausgeblendete Monster** fügst du einen Teil eines Metadatenpfads hinzu oder klickst in der Liste der Monster in der Nähe auf eines, um die Balken dieser Art vom Bildschirm zu nehmen. Dein eigener Balken wird nie ausgeblendet.

Ist der Bildschirm überfüllt, schalte **Nur bei Schaden** für mehr Gruppen ein, bevor du die Größe jedes Balkens verringerst.

<a name="automation"></a>

## Automatisierung

Richte eine Aktion nach der anderen ein und prüfe sie im Spiel, bevor du weitere hinzufügst.

<a name="auto-pot"></a>
<a name="6-autopot-poe-2"></a>

### AutoPot: eine Taste drücken, wenn ein Vitalwert niedrig ist

AutoPot funktioniert in der kostenlosen Version.

1. Öffne **AutoPot** und schalte **AutoPot aktivieren** ein.
2. Aktiviere den Vitalwert, den du überwachen willst: **Leben**, **Mana**, **Energieschild** oder **Ward**.
3. Stelle seinen **Auslöser** ein.
4. Klicke auf **Taste setzen** und wähle die Fläschchen- oder Aktionstaste, die du im Spiel benutzt.
5. Stelle die **Wiederholungsverzögerung** ein, damit die Aktion nicht öfter wiederholt wird, als du willst.

Jeder Vitalwert hat eigene Einstellungen. Anfangs drückt Leben die Taste 1 und Mana die Taste 2 bei 50 %; Energieschild hat keine Taste, und Ward ist aus. Ohne zugewiesene Taste zeigt ein Vitalwert nur seinen Wert. Klicke mit rechts auf eine Belegung, um sie zu löschen.

**Auto-Trennen** ist eine eigene, freiwillige Aktion mit eigenem Grenzwert. Unter **Aktion** wählst du, was sie tut:

- **Trennen** schließt die Verbindung des Spiels sofort, und du landest in der Lobby. Es funktioniert auch mit dem Spielfenster im Hintergrund und bei offenem Spielmenü (in einer Gruppe läuft das Spiel hinter dem Menü weiter). Lässt Windows die Verbindung nicht schließen, gehen die Tränke weiter, und das Trennen wird erneut versucht.
- **Pause (Esc)** drückt Esc, um das Spielmenü zu öffnen, im Tastatur- wie im Controller-Modus. Es drückt einmal pro Einbruch; war ein Fenster oder der Chat offen, drückt es noch einmal, höchstens dreimal (ist die Taste einer Regel ein Controller-Knopf, kann eine Wiederholung Start drücken). Solange du Strg, Alt oder die Windows-Taste hältst, wartet es, weil Esc mit ihnen an Windows geht. Schließt du das Menü selbst, drückt es nicht erneut, bis der Vitalwert ein paar Punkte über seiner Schwelle ist oder du das Gebiet wechselst. Das Spiel pausiert wirklich nur, wenn du allein spielst; in einer Gruppe öffnet sich das Menü, aber das Spiel läuft weiter. Lass das Spielfenster im Vordergrund.

**AutoPot drückt nicht:**

- Lies den Status auf der Seite: Er nennt, worauf AutoPot wartet, zum Beispiel auf das Spiel oder auf die Daten deines Charakters. **Aktuelle Vitalwerte** zeigt dein echtes Leben und Mana, auch bevor AutoPot eingeschaltet ist.
- Er wartet in Städten und Verstecken und bei offenem Spielmenü. Teste ihn auf einer Karte.
- Das Spielfenster muss im Vordergrund sein.
- Er kennt nur, wie viel Leben, Mana, Energieschild oder Ward übrig ist, in Prozent. Braucht dein Build eine andere Regel, zum Beispiel einen Buff oder eine Monsteranzahl, lege einen [eigenen Hotkey](#hotkey-conditions) an.

**Controller (Xbox, DualSense, DualShock).** Alle funktionieren, die PlayStation-Controller seit Version 412: Aktualisiere POEFixer, wenn deiner älter ist. Ein virtueller Xbox-Controller ist nicht nötig.

1. Verbinde den Controller und stelle das Spiel in den Controller-Modus.
2. Klicke unter **AutoPot** auf den Controller-Knopf neben der Taste und wähle den Knopf aus der Liste. Die Namen von Xbox und PlayStation werden zusammen angezeigt. (Ein Druck auf einen Xbox-Controller wird auch mit **Taste setzen** erkannt; bei einem PlayStation-Controller nutze die Liste.)
3. Lass das Spielfenster im Vordergrund und sieh auf derselben Seite auf **Eingabegerät**: Dort steht, ob der Controller bereit ist, und wenn nicht, was fehlt. In den [Schnelltasten](#hotkeys) wählst du Knöpfe genauso.

Die Controller-Ausgabe wird aktiv, wenn AutoPot oder Schnelltasten mit einer eingeschalteten Controller-Belegung läuft. Wiederholte Controller-Drücke haben einen Zyklus von mindestens 200 ms; kürzere Abstände laufen mit dieser Grenze.

<a name="vitals-overlay"></a>

### Dein Leben, Mana und Energieschild auf dem Bildschirm

1. Öffne **AutoPot** und schalte **AutoPot aktivieren** ein.
2. Aktiviere die Vitalwerte, die du sehen willst. Lass **Taste setzen** bei einem Vitalwert leer, der nur angezeigt werden soll.
3. Hake unter **Vitalwerte-Overlay** **Im Spiel anzeigen** an.
4. Wähle unter **Anzeigemodus** einen der sieben Stile, zum Beispiel **Horizontale Balken** oder **Kreisindikatoren**, und die **Skalierung**. **Numerische Werte** zeigt 1500/3000 statt Prozent.

Um es zu verschieben, öffne das Menü und ziehe es im Spiel. Zum Ausblenden nimm den Haken bei **Im Spiel anzeigen** weg.

<a name="hotkeys"></a>
<a name="12-hotkeys-custom-hotkeys"></a>

### Schnelltasten: Aktionen auf eine Taste legen

**System-Hotkeys** sind die Tasten des Programms selbst. Klicke auf eine und drücke die neue Taste; der Knopf daneben löscht sie. Es kann auch ein Controller-Knopf sein; ein PlayStation-Controller geht hier nur, wenn Windows ihn als Xbox-Controller sieht, zum Beispiel über Steam Input. Ein Klick woanders beendet die Auswahl und behält die alte Taste.

![Tab Schnelltasten mit einer Hotkey-Gruppe und den System-Hotkeys](https://i.imgur.com/xfeQR7o.png)

| Hotkey | Was er tut | Standard |
|---|---|---|
| **Menü anzeigen/ausblenden** | Zeigt oder versteckt das Menü. Die linke Maustaste kann dafür nicht benutzt werden | Einfg (Insert) |
| **Handel stoppen** | Stoppt jede Suche und den manuellen Kauf, auch einen laufenden Kauf und den Heimweg | keine |
| **Live-Suche pausieren** | Pausiert die laufenden Suchen; erneut drücken, um weiterzumachen | keine |
| **Runeshape anzeigen/ausblenden** | Runeshapes auf dem Radar | keine |
| **Automatisches Aufheben umschalten** | [Automatisches Aufheben](#auto-loot), nur während du bei geschlossenem Menü spielst | keine |
| **Entität von Karte hinzufügen**, **POI von Karte hinzufügen**, **Raum von Karte hinzufügen** | Fügt ein [Radar-Ziel](#radar-objects) hinzu | keine |

[AutoCraft](#auto-craft) benutzt Strg+Alt, um einen Gegenstand zu wählen, und Esc, um zu stoppen. Strg+Alt hat auch auf Atlas-Bildschirmen Aktionen, benutze es also auf dem richtigen Bildschirm.

Es gibt keine Taste zum Starten von AutoCraft, für das Radar oder für das Atlas-Overlay.

<a name="menu-key"></a>

### Die Menütaste funktioniert nicht, oder du hast eine falsche gesetzt

Kommst du noch ins Menü (zum Beispiel über das POEFixer-Symbol neben der Windows-Uhr): Öffne **Schnelltasten**, klicke auf die Taste bei **Menü anzeigen/ausblenden** und drücke Einfg (Insert).

Wenn nicht, setze die Taste in der Einstellungsdatei zurück:

1. Schließe POEFixer.
2. Öffne im POEFixer-Ordner `Configs\general\config.json` mit dem Editor (Notepad).
3. Suche `"hotkeyMenuToggle"` und ändere seine Zahl auf `45`. Das ist die Einfg-Taste. Lass das Komma am Zeilenende stehen. Ist `"hotkeyMenuToggleMod"` darunter nicht 0, setze es auf `0`: Das ist Strg, Umschalt oder Alt, die zusätzlich gehalten werden muss.
4. Speichere die Datei und starte POEFixer.

Hattest du die linke Maustaste gesetzt: Die aktuelle Version lehnt sie ab und geht beim nächsten Start zurück auf Einfg. Aktualisiere POEFixer, wenn deiner älter ist.

<a name="hotkey-conditions"></a>

### Eigene Hotkeys: Bedingungen, Kombos und Makros

Ein eigener Hotkey drückt für dich eine Taste deines Spiels, zum Beispiel für eine Fertigkeit oder ein Fläschchen. Die Taste, die du darauf setzt, ist die Taste, die POEFixer **drückt**, nicht eine, die du drückst, um ihn zu starten. Er arbeitet von selbst, solange seine Bedingungen erfüllt sind.

1. Öffne **Schnelltasten**. Klicke unter **Benutzerdefinierte Hotkeys** auf **Gruppe hinzufügen**, dann auf den Plus-Knopf der Gruppe.
2. Setze die Taste der Fertigkeit, zum Beispiel Q.
3. Klicke auf **Aktion** und füge **Wiederholen** hinzu. Es drückt die Taste immer wieder; der Schieberegler daneben ist die Zeit zwischen zwei Drücken.
4. Klicke für jede Bedingung erneut auf **Aktion**: **Leben**, **Mana**, **Energieschild**, **Ladungen**, **Buff/Debuff** oder **Monsteranzahl**.

**Müssen alle Bedingungen zutreffen?** Mit **Wiederholen**: ja, alle (UND). Ohne **Wiederholen**: nein, jede Bedingung drückt die Taste für sich, eine genügt also. Löst dein Hotkey aus, obwohl eine Bedingung nicht erfüllt ist, fehlt **Wiederholen**. Innerhalb einer Bedingung **Buff/Debuff** mit mehreren Zeilen entscheidet **Übereinstimmung**: **ALL** oder **ANY**.

**Ein Fläschchen benutzen, wenn es voll ist.** Setze die Taste, die dieses Fläschchen im Spiel hat, füge **Wiederholen** und die Bedingung **Fläschchenfüllungen** hinzu und wähle **Lebensfläschchen** oder **Manafläschchen** und **Voll**. Das passt zu einem Fläschchen, das jedes Mal getrunken werden soll, wenn es sein Maximum erreicht, zum Beispiel Wiege des Blutes. **Füllungen** und **Prozent** vergleichen stattdessen mit einer Anzahl von Füllungen oder mit einem Anteil am Maximum. Die Zeile unter der Bedingung zeigt, wie viele Füllungen das Fläschchen gerade hat. <!-- since 425 -->

Beispiel: Drücke Q, wenn der Energieschild unter 70 % liegt und ein Buff fehlt. Taste Q, **Wiederholen**, **Energieschild** unter 70 und **Buff/Debuff** mit dem Namen des Buffs und einem Haken bei **NOT**.

**Der Name eines Buffs:** Es ist der interne Name des Spiels, nicht der, den du im Spiel siehst. Um ihn zu finden, installiere das kostenlose Plugin Buff Overlay, klicke unter **What to watch** (Was beobachtet werden soll) auf **Pick** (Auswählen), während der Buff auf dir ist, und kopiere den Namen. Namen mit der alten Endung `_79` funktionieren noch.

**Kombos.** **Kette (Chain)** drückt die Taste eines zweiten Hotkeys nach der ersten, mit einer Verzögerung, die du einstellst. Füge dem ersten Hotkey **Kette (Chain)** hinzu und wähle den zweiten in der Liste. **Auslösemodus** sagt, was sie startet: Die Liste steht bei **Danach drücken:**. Hat ein Hotkey mehrere Ketten, laufen alle.

| Auslösemodus | Die zweite Taste wird gedrückt, nachdem |
|---|---|
| **Nur Programm** (Standard) | POEFixer die erste Taste gedrückt hat |
| **Benutzertastendruck** | du die erste Taste selbst gedrückt hast |
| **Beide** | eines von beiden passiert ist |

Die zweite Taste wird nur angetippt, nicht gehalten. Sie arbeitet nicht mehr von selbst, nur über die Kette. Eine Kombo wie "eine Fertigkeit halten und im richtigen Moment loslassen" (zum Beispiel ein perfekter Snipe) lässt sich damit also nicht bauen, und es gibt dafür keine fertige Konfiguration.

**Was die Bedingungen nicht sehen:**

- Buffs und Debuffs von Monstern. **Buff/Debuff** sieht nur auf deinen eigenen Charakter; **Monsteranzahl** zählt nur Monster in deiner Nähe nach Seltenheit.
- Fenster des Spiels wie den Tempel oder den Armee-Bildschirm: Ein Hotkey läuft dort weiter. Leere das Kästchen seiner Gruppe, solange du sie benutzt.
- Die Menge an Rage. Rage ist kein Buff, deshalb hat **Buff/Debuff** keinen Namen dafür, und Buff Overlay listet es nicht auf. Nutze für Blood Rage **Wiederholen** und **Monsteranzahl**, wie im [nächsten Abschnitt](#hotkey-skill-ready). Die Taste wird dann gedrückt, sobald das Spiel den Skill zulässt, auch mit sehr wenig Rage. <!-- until 428 -->

Zwei weitere Aktionen: **Halten** hält die Taste für eine eingestellte Zeit gedrückt, immer wieder; allein wartet es nicht auf Bedingungen. **Mausbewegung** bewegt den Mauszeiger zu einem Monster, einer Truhe, einem Schrein oder einem anderen Ziel. Dabei müssen alle Bedingungen daneben zutreffen, und es nimmt nur Ziele auf dem Bildschirm. Bei Truhen nimmt **Alle** jede Truhe und **Tresor** jede Art von Tresor.

**Fokus** beschränkt einen Hotkey darauf, dass das Spielfenster im Vordergrund ist, **Im Spiel** auf aktives Spielen, und **Sichere Zone** schaltet ihn in Städten und Verstecken ab. Alle drei sind anfangs an, teste also auf einer Karte. Es kann 30 Hotkeys mit je bis zu 10 Aktionen geben. Das Kästchen einer Gruppe schaltet die ganze Gruppe ein oder aus. Eigene Hotkeys tun nichts, solange das Menü offen ist. **Im Spiel** hält einen Hotkey auch zurück, solange das eigene Menü des Spiels offen ist.

<a name="hotkey-skill-ready"></a>

### Einen Skill drücken, sobald er bereit ist

Eine Bedingung „der Skill ist bereit“ gibt es nicht: Ein Hotkey sieht weder die Abklingzeit eines Skills noch seinen Ruhm (Glory). Du brauchst dafür auch keinen Timer. Das Spiel setzt einen Skill nicht ein, der nicht bereit ist. Lass den Hotkey also oft drücken, dann kommt der Skill mit dem ersten Druck, sobald er bereit ist:

1. Setze die Taste, die der Skill im Spiel hat, und füge **Wiederholen** mit etwa 500 ms hinzu.
2. Füge **Buff/Debuff** hinzu, wenn der Skill dir einen Buff gibt: Tippe seinen Namen, setze den Haken bei **NOT** und entferne ihn bei **Anzahl**. Dann wird die Taste nicht gedrückt, solange der Buff auf dir liegt.
3. Füge **Monsteranzahl** hinzu und wähle `>` und 0, damit ohne Monster in der Nähe nichts gedrückt wird.

Mit **Wiederholen** müssen alle Bedingungen zutreffen. Stören die Tastendrücke, erhöhe die Zeit von **Wiederholen**.

Beispiel Schrei der Ahnen (Ancestral Cry): Er verbraucht Ruhm, den du durch Entzünden von Gegnern bekommst, deshalb passt kein Timer. Der Name seines Buffs ist `ancestral_cry`.

<a name="auto-craft"></a>
<a name="9-autocraft"></a>

### AutoCraft: aufhören, wenn der Gegenstand passt

AutoCraft benutzt eine Art von Währung, zum Beispiel die Chaos Orb, immer wieder auf einem Gegenstand, bis er die Modifikatoren hat, die du willst. Es funktioniert in der kostenlosen Version. Es gehört zu POE2Fixer; TradeNode und POE1Fixer haben es nicht.

- Es braucht immer mindestens einen gewünschten Modifikator: Ohne einen bleibt **Craft starten** aus. Du kannst es also nicht nur dazu benutzen, Wegsteine zu verderben, oder eine Währung auf Gegenstände anzuwenden, ohne nach etwas zu suchen.
- Ein Craft benutzt eine Währung. Er wechselt nicht von selbst von einer Kugel zur nächsten.
- Bewegt sich die Maus nicht? Das ist normal, wenn Gegenstand und Währung beide in deinem Inventar sind. Sieh auf den Gegenstand: Seine Modifikatoren ändern sich. Die Maus bewegt sich nur bei einem Craft in der Truhe.

1. Öffne **AutoCraft**, schalte **AutoCraft aktivieren** ein und öffne im Spiel dein Inventar oder deine Truhe.
2. Halte die Maus über den Gegenstand und drücke einmal Strg+Alt. Um mehrere Gegenstände in einem Durchlauf zu craften, drücke Strg+Alt über jedem; über einem schon gewählten Gegenstand nimmt es ihn wieder heraus. Schließt du das Craft-Fenster, wird die Liste geleert. Linkes Strg mit der rechten Alt-Taste (AltGr) zählt nicht.
   Lass den Gegenstand in seinem Feld, bis der Craft endet: Das Programm merkt sich das Feld und folgt einem verschobenen Gegenstand nicht.
3. Wähle die Crafting-Währung und setze ein **Limit** für ihren Verbrauch. Eine neue Vorlage hört nach 10 auf; erhöhe die Zahl für einen längeren Craft. Bei mehreren Gegenständen gilt das Limit für jeden Gegenstand. Eine Vorlage ohne Währung, etwa eine neue, nimmt die Chaos Orb, wenn es dort eine gibt, wo der Craft seine Währung nimmt (**Nehmen aus**, standardmäßig dein Inventar). Jeder Craft beginnt mit dem vollen Limit, und mehr als das Limit wird nie verbraucht.
4. Tippe unter **Gewünschte Modifikatoren** einen Teil des Textes eines Modifikators ein und füge die benötigten Modifikatoren hinzu. Jeder verlangt eine Stufe ("T1+" heißt diese Stufe oder eine bessere für diese Art von Gegenstand) oder Werte, die du eingibst. Gib Werte so ein, wie das Spiel sie zeigt, zum Beispiel 30 für 30 Lebensregeneration pro Sekunde.
5. Ordne die Bedingungen an, lies **Der Craft endet, sobald der Gegenstand Folgendes hat** und klicke auf **Craft starten**. Zum Stoppen drücke Esc oder Strg+Alt.

Eine Stufe, die auf der Basis des Gegenstands nicht rollen kann, ist in der Liste grau: Ein Waystone (Tier 15) zum Beispiel bekommt nur T2. Ein Modifikator, den diese Basis gar nie bekommt, etwa Ausweichen auf einer Körperrüstung nur mit Rüstung, steht mit einer Markierung am Ende der Liste.

Solange das Craft-Fenster offen ist, hat jeder gewählte Gegenstand im Spiel einen farbigen Rahmen: Hellblau wartet, Orange wird gerade gecraftet, Grün hat die Modifikatoren, Rot wurde ohne sie beendet. Ein gelber Rahmen markiert nur den Gegenstand unter deiner Maus; er heißt nicht, dass der Gegenstand gewählt ist.

Bei mehreren Gegenständen nimmt der Craft sie der Reihe nach mit derselben Währung und denselben Bedingungen und geht zum nächsten weiter, wenn ein Gegenstand fertig ist, sein Limit erreicht oder die Modifikatoren nicht bekommen kann. Die Liste **Gegenstände** im Craft-Fenster zeigt, wie es um jeden steht. Der nächste Gegenstand, den du nach einem Craft wählst, beginnt eine neue Liste ohne die Gegenstände, mit denen der Craft fertig ist.

Gegenstände können in deinem Inventar und in verschiedenen Truhen-Tabs liegen. **Nehmen aus** legt fest, woher die Währung kommt: aus deinem Inventar (Standard) oder einem Truhen-Tab. Öffne die Truhe einmal, damit ihre Tabs in der Liste erscheinen. Der Craft öffnet die Tabs selbst, aber nicht die Seiten innerhalb eines Tabs, etwa die eines Karten-Tabs: Öffne die Seite mit den Gegenständen, bevor du startest. Liegt ein Gegenstand in einem anderen Tab als die Währung, werden zuerst Stapel der Währung in dein Inventar verschoben: Halte dort ein Feld frei. Was übrig bleibt, bleibt in deinem Inventar.

Ein Craft, der in der Truhe arbeitet, benutzt deine Maus. Lass die Truhe offen und das Spielfenster im Vordergrund und lass die Maus in Ruhe, bis der Craft endet; ein kleiner Streifen oben am Bildschirm zeigt den Fortschritt. Esc oder Strg+Alt stoppt ihn.

Ein Craft hält von selbst an, wenn POEFixer das Spiel für einen Kauf, einen Gang zur Truhe oder den Login braucht. Starte ihn danach wieder.

Die Modifikator-Suche nimmt auch Modifikatortext und Affix-Namen in der Sprache deines Spiels an; die Liste zeigt die Modifikatoren dann in dieser Sprache, mit dem englischen Text im Tooltip. Hybrid-Modifikatoren, die mehrere Werte auf einmal geben, stehen in derselben Liste.

<a name="auto-craft-conditions"></a>

### AutoCraft: Bedingungen kombinieren

So wirken die hinzugefügten Modifikatoren zusammen:

- **ODER**: Einträge, die getrennt stehen, sind Alternativen. Jeder von ihnen beendet den Craft.
- **UND**: Ziehe einen Modifikator auf einen anderen, um sie zu einem Satz zu verbinden. Der Gegenstand muss jeden Modifikator des Satzes haben. Ein Satz kann mehr als zwei enthalten.
- **UND EINER VON**: ein Modifikator, der zusammen mit irgendeinem Modifikator eines Satzes kommen muss. Ziehe ihn auf den gestrichelten Streifen unter dem Satz. Er kann mit mehreren Sätzen gepaart werden.

Klicke auf eine Markierung, um sie zu ändern; **Rückgängig** nimmt deine letzte Änderung zurück. Der Stift-Knopf ändert Stufe oder Werte eines Modifikators.

Verbinde zum Beispiel Leben und Feuerwiderstand zu einem Satz und paare dann Geist mit diesem Satz. Der Craft endet bei Leben mit Feuerwiderstand, bei Geist mit Leben oder bei Geist mit Feuerwiderstand.

**Der Craft endet, sobald der Gegenstand Folgendes hat** listet jede Variante auf, die den Craft beendet. Kann eine Variante auf diesem Gegenstand mit dieser Währung nie eintreten, sagt die Liste, warum: Eine Chaos Orb zum Beispiel ersetzt einen Modifikator durch einen anderen, ein Gegenstand mit einem Modifikator bekommt also nie zwei. Ist keine Variante möglich, ist **Craft starten** ausgeschaltet; bei mehreren Gegenständen übergeht der Craft einen solchen Gegenstand.

Vorlagen aus früheren Versionen werden umgewandelt. Eine, die sich nicht genau umwandeln lässt, öffnet sich mit ausgeschalteten Modifikatoren und einem Hinweis: Prüfe sie und schalte ein, was du brauchst.

<a name="auto-craft-settings"></a>

### AutoCraft: Geschwindigkeit, Vorlagen und Verlauf

**Einstellungen**:

- **Klickgeschwindigkeit** (-10 bis +10): 0 ist etwa eine halbe Sekunde pro Klick, +10 etwa 50 ms, -10 etwa 3 Sekunden. Senke sie, wenn Klicks verloren gehen.
- **Reroll-Wartezeit (ms)** (standardmäßig 800): wie lange auf die neuen Modifikatoren gewartet wird. Lass sie auf 800; das passt für die meisten Verbindungen, und es gibt keinen anderen besten Wert. Erhöhe sie nur, wenn AutoCraft erneut klickt, bevor das Spiel sie anzeigt. Ein niedrigerer Wert macht den Craft nicht schneller: Er macht weiter, sobald sich die Modifikatoren geändert haben.
- **Standardlimit** (standardmäßig 10): das **Limit**, mit dem eine neue Vorlage beginnt.
- **Währung erneut aufnehmen, wenn sie am Cursor ausgeht**: An, nimmt der Craft mehr von derselben Währung aus deinem Inventar und macht weiter.

**Vorlagen** bewahren wiederkehrende Einstellungen. Hake Vorlagen an und klicke auf **In die Zwischenablage kopieren** oder **In Datei speichern**, um sie zu teilen. Um welche einzulesen, wähle die Quelle, klicke auf **Vorlagen anzeigen**, hake die gewünschten an und klicke auf **Markierte importieren**. Nichts von deinen wird ersetzt.

**Verlauf** zeigt deine letzten 1000 abgeschlossenen Crafts, die verbrauchte Währung und den durchschnittlichen Aufwand pro Treffer. **Verlauf löschen** leert ihn.

<a name="auto-craft-problems"></a>

### AutoCraft startet nicht oder hört früh auf

| Was du siehst | Was zu tun ist |
|---|---|
| Strg+Alt öffnet nichts | Schalte **AutoCraft aktivieren** ein, öffne im Spiel dein Inventar oder deine Truhe und halte die Maus über den Gegenstand. |
| Die Maus bewegt sich nicht | Normal, wenn Gegenstand und Währung im Inventar sind. Sieh, ob sich die Modifikatoren des Gegenstands ändern. |
| **Der Gegenstand ist nicht mehr an seinem Platz. Wähle ihn erneut mit Ctrl+Alt.** Im Protokoll: Target item not found | Der Gegenstand liegt nicht mehr in dem Feld, in dem du ihn gewählt hast, oder das Programm kann ihn dort nicht lesen; ein roter Rahmen markiert dieses Feld. Lege den Gegenstand in ein freies Feld, auch wenn er am Mauszeiger hängt, und lass ihn dort. Schließe das Craft-Fenster: Das löscht die alte Auswahl. Halte dann die Maus über den Gegenstand und drücke einmal Strg+Alt: Ein zweiter Druck nimmt ihn wieder heraus. Neben seinem Namen oben im Fenster müssen seine Seltenheit und seine Gegenstandsstufe stehen. |
| Die Suche findet keine Modifikatoren | Schreibe den Modifikator auf Englisch oder in der Sprache deines Spiels, und nur einen Teil davon. Prüfe **Spielsprache** unter **Konfiguration → Einstellungen**. |
| **Craft starten** bleibt aus: **Füge mindestens einen Modifikator hinzu.** | AutoCraft braucht etwas, wonach es suchen kann. Es kann keine Währung ohne gewünschten Modifikator benutzen. |
| Die Währung ist ausgegangen | Die Währung muss dort liegen, wo **Nehmen aus** sagt: standardmäßig in deinem Inventar, nicht in der Truhe. Lege mehr dorthin oder wähle den Truhen-Tab. |
| Limit erreicht, nichts gefunden | Erhöhe **Limit** und starte erneut. |
| Die Modifikatoren des Gegenstands ändern sich nicht | Diese Währung lässt sich auf diesem Gegenstand nicht benutzen, oder ein Klick ging verloren. Senke **Klickgeschwindigkeit** und erhöhe **Reroll-Wartezeit (ms)**. |
| **Craft starten** lässt sich nicht drücken | Lies **Der Craft endet, sobald der Gegenstand Folgendes hat**: Dort steht, warum die Modifikatoren auf diesem Gegenstand nicht zusammenkommen können. |
| Er hört bei einem Modifikator auf, den du nicht wolltest | Einträge, die getrennt stehen, sind Alternativen: Jeder von ihnen beendet den Craft. Verbinde die Modifikatoren mit [UND](#auto-craft-conditions). |
| Die Truhe ist geschlossen | Öffne die Truhe im Spiel und starte erneut. |
| Der Craft hat angehalten, weil das Programm das Spiel für einen Kauf oder eine andere automatische Aktion brauchte | Starte ihn wieder, wenn sie vorbei ist. |
| **Craft starten** bleibt aus: Das Programm kauft oder verschiebt gerade Gegenstände im Spiel | Warte, bis das vorbei ist. |

Probiere neue Bedingungen zuerst an einem billigen Gegenstand aus.

<a name="not-available"></a>

### Was POE2Fixer nicht kann

Kunden suchen oft nach diesen Dingen. Es gibt sie nicht, weder in der kostenlosen noch in der bezahlten Version und auch nicht als Plugin im Plugin-Manager:

- einen Bot, der von selbst Karten räumt, die Kampagne spielt oder Bosse bekämpft. [Follow Bot](#follow-bot) folgt nur einem anderen Spieler;
- Hilfe für den Armee-Bildschirm;
- eine Warnung, wenn ein Gruppenmitglied zu weit weg ist;
- einen Tastendruck im perfekten Moment einer Fertigkeit wie Snipe;
- einen Controller für zwei Charaktere;
- andere Namen für die Karten des Atlas oder eine Lebensbalken-Farbe für ein bestimmtes Monster.

Plugins anderer Autoren können mehr: siehe [Plugins anderer Autoren](#plugins-from-github). Ideen sind im Discord-Kanal für Fehlerberichte und Ideen willkommen.

<a name="camera-zoom"></a>

### Die Kamera herauszoomen

| Wo | Wie | Braucht einen Schlüssel |
|---|---|---|
| Plugin Get Back My Zoom | Installiere es im Plugin-Manager und hake den Zoom auf seinem Tab an. Benutze dann das Mausrad. Wirkt im laufenden Spiel | nein |
| **Smoother** | Hake **Zoom entsperren** an, stelle **Kameradistanz:** ein, schließe das Spiel und klicke auf **Ausgewählte Patches anwenden** | nein |
| **Radar → Allgemeine Einstellungen** | Hake **Spiel-Zoom** an und setze den Faktor. Wirkt im laufenden Spiel | ja |

Benutze immer nur eines davon. Je weiter die Kamera, desto niedriger deine FPS. Tut der Zoom direkt nach einem Spielupdate nichts, warte auf das Update von POEFixer oder des Plugins. Bei keinem der drei wird versprochen, dass es für dein Konto sicher ist: Nutze sie auf eigenes Risiko. Der Zoom des Atlas ist eine andere Einstellung: [Atlas → Erweitert](#atlas-advanced).

<a name="smoother-or-visuals"></a>

### Smoother oder Darstellung: welches davon

Beide ändern das Aussehen des Spiels, und beide funktionieren in der kostenlosen Version.

| | **Smoother** | **Darstellung** |
|---|---|---|
| Wie es funktioniert | Ändert die Spieldateien, bevor du das Spiel startest. Danach muss POEFixer nicht einmal laufen | Wirkt im laufenden Spiel, während POEFixer läuft. Die Spieldateien bleiben, wie sie sind |
| Etwas ändern | Spiel schließen, patchen, Spiel starten | Ein Kästchen anhaken: Du siehst es sofort |
| Nach einem Spielupdate | Patches erneut anwenden | Kann nicht verfügbar sein, bis POEFixer die neue Spielversion unterstützt |
| Am besten für | Mehr FPS | Ausprobieren, einzelne Effekte ausblenden, beim Spielen ändern |

**Mehr FPS:** Nimm Smoother. Er nimmt mehr weg und spart deinem PC mehr Arbeit.

**Beides zusammen: ja.** Das ist in Ordnung und kann noch weiter helfen. Schalte nicht dasselbe in beiden ein (zum Beispiel den Delirium-Nebel): Es bringt nichts zusätzlich.

**FPS nach Smoother schlechter geworden?** Sieh zuerst auf **Zoom entsperren**: Eine weit entfernte Kamera hat viel mehr zu zeichnen. Stelle **Kameradistanz:** niedriger oder lass diesen Patch weg: Klicke auf **Änderungen rückgängig machen** und wende die anderen erneut an.

<a name="smoother"></a>
<a name="8-smoother"></a>

### Smoother: die Spieldateien patchen

Smoother verändert Dateien des installierten Spiels, zum Beispiel um Effekte für mehr FPS zu entfernen. Er funktioniert in der kostenlosen Version. Die Seiten von **Darstellung** lassen die Dateien in Ruhe ([der Unterschied](#smoother-or-visuals)). Das Programm zeigt hier keine Warnung zu deinem Konto. Das ist kein Versprechen, dass geänderte Dateien sicher sind: Nutze die Patches auf eigenes Risiko.

So wendest du Patches an:

1. Schließe das Spiel.
2. Öffne **Smoother**. Klicke unter **GGPK / Spieldateipfad:** auf **Datei auswählen...** und wähle die Spieldatei. Bei Steam ist es `Bundles2\_.index.bin` im Ordner des Spiels; beim eigenständigen Client ist es `Content.ggpk`.
3. Wenn das Programm fragt, kannst du auf **Daten laden** klicken: Das lädt die Fertigkeitenliste für **Zauber filtern**. Die anderen Patches gehen auch ohne sie.
4. Hake die Patches an. Halte die Maus über einen, um zu lesen, was er tut. Fange mit wenigen an.
5. Klicke auf **Ausgewählte Patches anwenden** und warte auf **Patchen erfolgreich**. Starte dann das Spiel. Ist für einen angehakten Patch nichts ausgewählt, sagt das Ergebnis, dass er ausgelassen wurde.

![Tab Smoother mit der Liste der Patches](https://i.imgur.com/SOmlD4a.png)

| Patch | Was er tut |
|---|---|
| **Mod-Färbung** | Färbt Modifikatoren nach deiner Liste (**Farben anpassen**) |
| **Zoom entsperren** | Lässt die Kamera weiter herausfahren (**Kameradistanz:**) |
| **Karte aufdecken** | Entfernt den Nebel des Krieges von der Minimap; **Farben...** ändert ihre Farben |
| **Effektentfernung (Epk)**, **Fertigkeitseffekte filtern** | Entfernt Effektdateien oder nur die Effekte der Fertigkeiten, die unter **Zauber filtern** gewählt sind |
| **Atlas-Nebel entfernen**, **Nebel entfernen**, **Delirium-Nebel entfernen**, **Regen entfernen**, **Wolken entfernen**, **Env. Partikel entfernen** | Entfernt diesen Nebel, dieses Wetter oder diesen Staub |
| **Schatten entfernen**, **Beleuchtung entfernen** | Schaltet Schatten ab oder macht das Licht flach |
| **3D-Welt deaktivieren (Black Screen)** | Zeigt nur die Oberfläche; die Optionen stehen unter **Schwarzer Bildschirm** |
| **HP-Leiste anzeigen** | Lebensbalken der Monster sind immer sichtbar |

**Den Effekt einer Fertigkeit entfernen, zum Beispiel einen Twister:** Klicke auf **Zauber filtern**, suche die Fertigkeit mit ihrem Namen in der Sprache deines Spiels und hake sie an. Schließe dieses Fenster mit dem X, hake den Patch **Fertigkeitseffekte filtern** an und klicke auf **Ausgewählte Patches anwenden**. Brennender Boden und andere Effekte, die zu keiner Fertigkeit gehören, stehen nicht in dieser Liste: Nutze [Effekte ausblenden](#burning-ground). **MTX anzeigen** zeigt in der Liste auch die Shop-Varianten der Fertigkeiten.

**Schwarzer Bildschirm, aber die Oberfläche ist auch weg?** Klicke auf **Schwarzer Bildschirm** und nimm den Haken bei `.dds` weg: Das sind die Bilder der Oberfläche. Nimm den Haken bei `.wav` und `.ogg` weg, um den Ton zu behalten. Klicke dann auf **Änderungen rückgängig machen** und wende erneut an.

Um alles rückgängig zu machen, schließe das Spiel und klicke auf **Änderungen rückgängig machen**. Damit kommt die Sicherung zurück, die vor dem ersten Patch angelegt wurde. Es entfernt auch die Modifikator-Texte, die du unter **Farben anpassen** bearbeitet hast.

**Änderungen rückgängig machen** lehnt eine Sicherung ab, die beschädigt ist, selbst Patches enthält oder von einer anderen Spielversion stammt. Das Fenster sagt, was davon zutrifft, und die Spieldateien bleiben, wie sie sind. Repariere das Spiel in Steam oder seinem Launcher und klicke dann auf **Backup löschen**.

Um einen einzelnen Patch wegzunehmen, reicht es nicht, sein Kästchen zu leeren: Er bleibt in den Spieldateien. Klicke auf **Änderungen rückgängig machen**, hake nur die gewünschten Patches an und klicke erneut auf **Ausgewählte Patches anwenden**.

Vorsicht mit **Backup löschen**: Es löscht diese Sicherung, und **Änderungen rückgängig machen** hat danach nichts wiederherzustellen. Eine neue Sicherung entsteht nur aus Spieldateien ohne Patches. Sind deine gepatcht, lass zuerst Steam oder den Launcher das Spiel reparieren.

Lass nach einem Spielupdate den Launcher oder Steam das Update abschließen und wende dann deine Patches erneut an. Das Programm legt von selbst eine neue Sicherung an, **Backup löschen** brauchst du dafür nicht. Startet das Spiel nach dem Patchen nicht, klicke auf **Änderungen rückgängig machen** oder lass den Launcher oder Steam die Spieldateien reparieren.

<a name="smoother-problems"></a>

### Smoother: Patchen schlägt fehl, hängt oder ändert nichts

Schließe zuerst das Spiel vollständig und starte dann das Patchen erneut. Das ist die übliche Lösung: Das Spiel sperrt seine Dateien, während es läuft. Zeigt das Fenster einen Grund, kopiert ihn **Protokoll kopieren** für den Support.

- Es hängt beim Anlegen der Sicherung: Schließe das Spiel (sieh auch im Task-Manager nach), starte bei Bedarf den PC neu und starte das Patchen erneut. Die Sicherung selbst ist klein und braucht nur einen Moment, warte also nicht lange.
- `Cannot find bundle`: Das Spiel ist noch offen. Schließe es und wende erneut an.
- `Read range out of bounds`: Die Spieldateien sind beschädigt oder passen nicht zusammen. Lass Steam oder den Launcher das Spiel reparieren, klicke auf **Backup löschen**, dann auf **Daten laden** und wende erneut an.
- Windows lässt POEFixer nicht in den Spielordner schreiben: Das Antivirenprogramm schützt diesen Ordner vielleicht. Erlaube POEFixer dort.
- Das Laufwerk ist fast voll: Lass auf dem Laufwerk des Spiels etwa 200 MB frei. Schlägt das Patchen fehl oder wird es unterbrochen, bleibt das Spiel, wie es war.
- Die Meldung `Invalid GGPK file: first record is not GGPKRecord` heißt, dass die gewählte Datei nicht die `Content.ggpk` des Spiels ist oder dass die Datei beschädigt ist. Wähle die richtige Datei. Ist es die richtige, lass den Launcher das Spiel reparieren.
- Das Patchen war erfolgreich, aber das Spiel sieht gleich aus: Prüfe unter **GGPK / Spieldateipfad:**, ob es die Datei des Spiels ist, das du startest. PCs mit Steam und dem eigenständigen Spiel oder mit beiden Path-of-Exile-Spielen haben mehrere.

<a name="launcher"></a>
<a name="15-launcher-limited-user"></a>

### Eingeschränkter Benutzer: das Spiel als anderer Windows-Benutzer starten

Wir empfehlen das, wenn du POEFixer ohne Handel nutzt, zum Beispiel für Radar, Atlas oder AutoPot: Das Spiel läuft dann als eigener Windows-Benutzer und kann deine anderen Programme nicht durchsuchen. Es ist eine zusätzliche Vorsichtsmaßnahme, kein Versprechen, und gegen einen Bann wegen automatischen Handels hilft es nicht. Ein Windows-Benutzer ist etwas anderes als dein Path-of-Exile-Konto.

1. Öffne **Eingeschränkter Benutzer** in der oberen Leiste. Die Seite trägt die Überschrift **Eingeschränkter Benutzer**.
2. Wähle unter **Benutzer auswählen** einen Windows-Benutzer oder klicke auf **Neu erstellen** und lege Namen und Passwort fest.
3. Wähle unter **Spielpfad:** die ausführbare Datei des Spiels. Bei einer Steam-Installation wähle steam.exe.
4. Klicke auf **Spiel starten**.

Während Windows einen Benutzer erstellt oder löscht, die Liste liest oder das Spiel startet, zeigt die Seite eine Zeile dazu, und ihre Knöpfe warten; der Rest von POEFixer arbeitet weiter. Der erste Start eines neuen Benutzers kann eine Minute oder länger dauern, während Windows sein Profil vorbereitet.

Lässt sich ein Benutzer nicht anlegen oder das Spiel nicht starten, sagt das Fenster, warum und was zu tun ist. Oft ist es eines davon: Das Spiel liegt in einem persönlichen Ordner wie Desktop oder Dokumente, den der neue Benutzer nicht öffnen kann; das Passwort erfüllt die Regeln von Windows nicht; oder POEFixer liegt auf einem Laufwerk ohne NTFS.

**Löschen** entfernt den gewählten Benutzer. **Alle verwalten** listet die Windows-Benutzer dieses PCs auf, und **Löschen** dort entfernt das Windows-Konto endgültig, mit all seinen Dateien. Lösche keinen Benutzer, den du nicht kennst.

<a name="plugins"></a>
<a name="18-plugins"></a>

## Plugins

Plugins geben POEFixer zusätzliche Werkzeuge. Du installierst, aktualisierst und entfernst sie unter **Plugins → Plugin-Manager**, dem ersten Tab unter **Plugins**. Jedes installierte Plugin bekommt daneben einen eigenen Tab.

**Alle Plugins des Plugin-Managers sind kostenlos.** Sie funktionieren in der kostenlosen Version, ohne Schlüssel, und es gibt für sie nichts zu kaufen. Du brauchst keines davon, um POEFixer zu benutzen: Installiere nur die, die du willst.

Suchst du ein älteres Plugin? Das Runeshape-Fenster gehört zu [Ninja Pricer](#ninja-pricer). Das Zählen von Kills und Hiveblood gehört zu [Farm Counter](#farm-counter). Der Expeditionshelfer und der Kampagnenführer sind keine Plugins: Sie sind im Tab **Radar**.

<a name="plugin-manager"></a>

### Plugins installieren und aktualisieren

1. Öffne **Plugins → Plugin-Manager**.
2. Klicke unter **Verfügbar** bei dem gewünschten Plugin auf **Installieren**. Es wird heruntergeladen, geprüft und eingeschaltet.
3. Öffne den eigenen Tab des Plugins und wähle, was es anzeigt. **Aktiviert** oben im Tab schaltet das Plugin ein oder aus.

Um ein Plugin zu finden, tippe einen Teil seines Namens oder seiner Beschreibung in das Suchfeld über **Installiert** ein. **Installiert** und **Verfügbar** zeigen dann nur die passenden Plugins; der Knopf × am Ende des Feldes zeigt wieder alle.

Plugins zeigen ihren Text in der Programmsprache, die du unter **Konfiguration → Einstellungen** wählst.

Gibt es Updates, zeigt **Updates** oben im Plugin-Manager, wie viele. Klicke auf **Alle aktualisieren**, um jedes Update zu installieren, oder auf **Aktualisieren** neben einem Plugin unter **Installiert**. Im eigenen Tab eines Plugins steht seine Version rechts von **Aktiviert**; gibt es eine neuere, erscheint dort der Knopf **Auf v… aktualisieren**.

Ein Update lädt das Plugin an Ort und Stelle neu. Seine Einstellungen und sein Ein/Aus-Zustand bleiben erhalten. **Entfernen** schaltet ein Plugin ab und löscht seinen Ordner samt Einstellungen. Schlägt ein Update fehl, arbeitet die vorhandene Version weiter. **Entfernen** geht auch bei einem Plugin, das nicht geladen wurde.

**Jetzt prüfen** sucht sofort nach Updates. Unter **Einstellungen** im Plugin-Manager wählst du, ob POEFixer beim Start prüft, wie oft während er läuft, und ob Updates automatisch installiert werden.

Jede Prüfung, jeder Download, jede Installation und jeder Fehler des Plugin-Managers wird in die **Systemprotokolle** geschrieben, in Zeilen, die mit `[Plugins]` beginnen.

Um die Reihenfolge der Plugin-Tabs zu ändern, ziehe ein Plugin unter **Installiert** am Griff links neben seinem Namen und lege es an die gewünschte Stelle: Die Tabs folgen der Liste. Klicke auf den Namen eines Plugins, um seine Seite auf GitHub zu öffnen.

<a name="plugin-problems"></a>

### Wenn ein Plugin pausiert, gestoppt oder nicht geladen wird

Verursacht ein Plugin ein Problem, stoppt POEFixer es, und eine Zeile unter dem Namen des Plugins, in seinem Tab und unter **Installiert**, sagt, warum und was zu tun ist. Deine Wahl, das Plugin zu nutzen, bleibt in jedem Fall erhalten:

- Es bremst das Overlay: Es pausiert für 30 Sekunden und startet dann von selbst neu; seine Einstellungen bleiben verfügbar. Nach drei Pausen in 10 Minuten bleibt es aus, bis du in seinem Tab auf **Wieder einschalten** klickst oder POEFixer neu startest. Schalte die Optionen des Plugins aus, die du nicht brauchst.
- POEFixer hat sich geschlossen, während das Plugin geladen wurde: Das Plugin wird beim nächsten Start übersprungen. Installiere sein Update, wenn der Plugin-Manager eines anbietet (ein aktualisiertes Plugin lädt von selbst). Hat sich POEFixer aus einem anderen Grund geschlossen, klicke auf **Erneut laden**.
- Es hat POEFixer zum Absturz oder Einfrieren gebracht: Beim ersten Mal siehst du nur einen Hinweis. Passiert es innerhalb von 7 Tagen erneut, startet POEFixer ohne das Plugin: Aktualisiere es, oder klicke auf **Wieder einschalten**, um es jetzt zu starten. Hattest du das Plugin ausgeschaltet, siehst du keinen Hinweis, und es zeigt stattdessen **Erneut laden**: Das Plugin lädt und bleibt aus.
- Es wurde für eine andere Plugin-Schnittstelle gemacht: Es wird nicht geladen. Aktualisiere es im Plugin-Manager; das Update lädt beim nächsten Start.
- Ein Update verlangt einen Neustart: Starte POEFixer neu, um die neue Version zu benutzen.

Kommt das Problem immer wieder und gibt es kein Update, sag es dem Autor des Plugins oder schalte das Plugin in seinem Tab aus.

<a name="plugins-364"></a>

### Nach dem Update auf POEFixer 364

Plugin-Versionen, die für ältere POEFixer-Versionen gebaut wurden, werden nicht mehr geladen. Ihre Tabs zeigen **Veraltet**, und der Plugin-Manager markiert sie mit **Update nötig**. Klicke im Plugin-Manager einmal auf **Alle aktualisieren**. Deine Plugin-Einstellungen bleiben erhalten.

<a name="plugins-from-github"></a>

### Plugins anderer Autoren

1. Öffne **Plugins → Plugin-Manager → Von GitHub hinzufügen**.
2. Füge die Adresse des GitHub-Repositorys des Autors ein und klicke auf **Hinzufügen**.

Das Plugin wird installiert und zusammen mit den anderen auf Updates geprüft. Das Repository erscheint unter **Deine Quellen**. POEFixer prüft keine Plugins anderer Autoren: Füge nur Plugins von Autoren hinzu, denen du vertraust.

<a name="farm-counter"></a>

### Farm Counter: dein Farmen verfolgen

Farm Counter zeigt Beute von Karte und Sitzung, geschätzten Wert, Kills, Gold und XP.

- Nutze **Statistics** (Statistik), um Läufe und Sitzungen samt Kartenmodifikatoren und Beute anzusehen.
- Wähle **Visible item rows** (Sichtbare Gegenstandszeilen), um die Liste auf dem Bildschirm zu kürzen. Die wertvollsten Stapel stehen zuerst; ausgeblendete Zeilen zählen in Summen und Verlauf trotzdem mit.
- Gib einem Gegenstand ohne brauchbare Schätzung einen eigenen Preis.
- Schalte die kompakte XP-Anzeige ein, um Stufe, XP pro Stunde und XP der aktuellen Karte zu sehen.
- **Reset XP measurement** (XP-Messung zurücksetzen) startet die Messung der XP pro Stunde neu. XP der aktuellen Karte, Beute und Farm-Verlauf bleiben erhalten.
- `--` statt eines Betrags heißt, dass es noch keine Preisdaten gibt.

![Einstellungs-Tab von Farm Counter](https://i.imgur.com/s2aMu84.png)

Todesstrafen verringern die Netto-XP. Die Zeitmesser pausieren mit dem Pausenmenü des Solospiels, und die aktive Farmzeit pausiert nach einem Aufenthalt im Versteck. Kehrst du zur selben Karte zurück, läuft ihr Durchlauf weiter.

Gegenstände, die du zwischen Rucksack und Truhe verschiebst, der eigenen oder der Gildentruhe, zählen in keiner Richtung als Beute, auch wenn die Truhe im Gebiet selbst steht, wie in The Burning Monolith (Der Brennende Monolith) oder im Simulacrum. Die Vaal Ruins (Vaal-Ruinen) vor Atziris Tempel und das Monastery of the Keepers (Kloster der Hüter) zählen nicht als Karten. Dafür brauchst du Plugin-Version 1.1.3 oder neuer.

Das Fenster zeigt auch dein Hiveblood und deine [Tempel-Kristalle](#farm-counter-crystals). Beides ist nach der Installation an; die Optionen dafür stehen auf den eigenen Tabs des Plugins, **Hiveblood** (Schwarmblut) und **Atziri**.

<a name="farm-counter-crystals"></a>

### Farm Counter: wie viele Tempel-Kristalle du hast

Das kostenlose Plugin Farm Counter zeigt, wie viele Kristalle für den Vaal-Tempel du hast. Das Spiel nennt sie Energised Crystals (Energiegeladene Kristalle); du bekommst sie von Vaal Beacons (Vaal-Leuchtfeuern). Das Plugin nennt sie **Atziri Beacons** (Atziris Leuchtfeuer).

1. Öffne **Plugins → Plugin-Manager** und klicke neben Farm Counter auf **Installieren**. Nach der Installation ist der Zähler an.
2. Geh auf eine Karte und sieh auf das Zählerfenster; anfangs steht es nahe der linken oberen Ecke. Die Zeile mit dem orangefarbenen Edelstein zeigt deine Kristalle. „17 / 60 (+2)“ heißt, dass du 17 hast und 2 davon auf dieser Karte bekommen hast.

Das Plugin sucht die Zahl auf Karten, nicht in einer Stadt oder im Versteck; dort kann sie deshalb fehlen. Auf einer Karte kann es etwa eine halbe Minute dauern, bis die Zeile erscheint. Das Fenster verschwindet, solange deine Maus darüber ist.

**Du siehst die Zeile nicht?** Öffne **Plugins** und den Tab Farm Counter. **Aktiviert** oben im Tab muss angehakt sein. Prüfe dann:

- **Settings** (Einstellungen): **Show the counter window** (Zählerfenster anzeigen) ist angehakt.
- **Atziri**: **Show Atziri Beacons overlay** (Overlay für Atziris Leuchtfeuer anzeigen) ist angehakt, **Show as separate window** (Als separates Fenster anzeigen) nicht. Das separate Fenster ist nur ein Balken ohne die Zahl.
- **Atziri**, unter **Live** (Aktuell), während du auf einer Karte bist: „Current: 17 / 60“ (Aktuell: 17 / 60) heißt, dass es funktioniert. „Beacon counter not visible yet“ (Leuchtfeuer-Zähler noch nicht sichtbar) heißt, dass die Zahl noch nicht gefunden ist. Lade ein Vaal Beacon auf und warte eine halbe Minute; das kann helfen. Ändert sich der Text nicht, während du auf einer Karte bist, schicke dem Support einen Screenshot des Tabs **Atziri**.

<a name="farm-counter-beacon-sound"></a>

### Farm Counter: den Ton nach einem Vaal Beacon ein- oder ausschalten

Der kurze Piepton auf einer Karte, nachdem du ein Vaal Beacon (Vaal-Leuchtfeuer) abgeschlossen hast, kommt vom Plugin Farm Counter, nicht vom Spiel. Er ertönt jedes Mal, wenn dein Zähler der Atziri-Leuchtfeuer steigt.

Ab Plugin-Version 1.1.6 ist der Ton nach der Installation des Plugins ausgeschaltet. Das Update ändert deine Einstellung nicht: War der Ton vorher eingeschaltet, bleibt er an, bis du ihn ausschaltest.

1. Öffne **Plugins** und den Tab Farm Counter.
2. Öffne auf diesem Tab **Atziri**.
3. Entferne den Haken bei **Sound on beacon gain** (Ton bei neuem Leuchtfeuer), um den Ton auszuschalten, oder setze ihn, um den Ton einzuschalten.

Um den Ton zu behalten, aber leiser zu stellen, lass den Haken gesetzt und verringere **Volume** (Lautstärke) darunter; **Test** spielt den Ton ab. Beides erscheint nur, solange der Haken gesetzt ist. Der Leuchtfeuer-Zähler arbeitet ohne Ton genauso weiter.

<a name="ninja-pricer"></a>

### Ninja Pricer: geschätzte Preise sehen

Preise im Spiel kommen von diesem kostenlosen Plugin. Ohne es siehst du keine.

1. Öffne **Plugins → Plugin-Manager** und klicke neben Ninja Pricer auf **Installieren**.
2. Öffne auf seinem Tab **Overlay Toggles** (Overlay-Schalter) und hake an, wo Preise stehen sollen: **Show prices on dropped items** (Preise auf Gegenständen am Boden anzeigen), **Show prices in inventory** (Preise im Inventar anzeigen), **Show prices in stash** (Preise in der Truhe anzeigen), **Ritual**, **NPC shops** (NPC-Läden), **Reward chests** (Belohnungstruhen), **Runeshape**.
3. Wähle deine Liga unter **Konfiguration → Einstellungen → Preise**.

**Ein Gegenstand hat keinen Preis:**

- Der Mindestpreis unter **Display Settings** (Anzeigeeinstellungen) blendet billige Gegenstände aus. Setze ihn auf **0**, um alle zu sehen.
- Nur Gegenstände, die die Preisquelle führt, haben einen Preis: Währung und ähnliche Materialien, einzigartige Gegenstände, ungeschliffene Gemmen und Abstammungs-Unterstützungsgemmen. Gewöhnliche Fertigkeitsgemmen und seltene Gegenstände mit eigenen Modifikatoren haben keinen.
- Einzigartige Belohnungen im Ritual haben jetzt Preise. Zeigen deine nichts, aktualisiere POEFixer und klicke im Plugin-Manager auf **Alle aktualisieren**.

**Nicht möglich:** eine Gesamtsumme für das ganze Inventar oder die Truhe. Das Plugin bepreist jeden Gegenstand für sich.

Ein eigenes Runeshape-Fenster vergleicht Belohnungen neben dem Spiel. **Runeshape window** (Runeshape-Fenster) unter **Overlay Toggles** schaltet es ein oder aus. In einem Gebiet ohne Runeshapes hat es nichts zu zeigen.

Eine Belohnungstruhe ist eine Truhe, die ein Fenster mit Gegenständen öffnet, etwa War Spoils, aus dem du einen nimmst. Preise dort brauchen POEFixer 415 oder neuer und Ninja Pricer 1.1.0 oder neuer; schalte sie mit **Reward chests** auf dem Tab **Overlay Toggles** des Plugins um.

Wähle eine Anzeigewährung und einen Mindestwert, um die Anzeige übersichtlicher zu machen. Der Mindestwert gilt für den Wert des ganzen Stapels oder der Belohnung. Jede Anzeigewährung hat ihren eigenen Mindestwert; **0** schaltet ihn ab.

Die Währung, die du für die Anzeige benutzt, hat auf ihren eigenen Gegenständen keine Preisbeschriftung. Wählst du zum Beispiel Divine, sind die Beschriftungen auf Divine Orbs ausgeblendet.

Preise sind Schätzungen. Prüfe den Gegenstand und die aktuellen Handelsangebote, bevor du eine teure Entscheidung triffst.

<a name="foretold-rewards"></a>

### Foretold Rewards: den Rite of the Nameless planen

1. Installiere das Plugin. **Show window** (Fenster anzeigen) auf seinem Tab ist anfangs an. Hast du das Fenster geschlossen, hake es wieder an: Das Plugin merkt es sich.
2. Öffne im Spiel den Atlas und wende den Head of the King an, sodass die violette Linie des Rite angezeigt wird. Erst dann erscheint das Fenster.
3. Klicke auf **Find best path** (Beste Route finden), um die 100 wertvollsten Routen zu sehen, die beste zuerst. Oder halte die Maus über eine Karte und drücke Strg+Alt, um sie zum Start der Route zu machen; Esc löst sie wieder.
4. Um nach einer Belohnung zu suchen, tippe ihren Namen in das Suchfeld und klicke auf **Search** (Suchen).
5. Wähle die Karten im Spiel in der Reihenfolge der Route. Das Plugin wählt sie nicht für dich.

**Es findet keine Routen, oder der Knopf tut nichts:** Warte, bis es meldet, dass die Preise geladen sind, scrolle den Atlas ein wenig nach allen Seiten, damit das Spiel ihn lädt, und klicke erneut auf **Find best path**. Sieh auf der Seite **Exclusions** (Ausschlüsse) nach, ob du Karten oder Biome ausgeschlossen hast. Hattest du mit Strg+Alt eine Karte zum Start gemacht, löse sie mit Esc.

**Warum nur 100 Routen?** **Find best path** prüft jede Route, die es auf dem geladenen Teil des Atlas bauen kann, und zeigt dann die 100 wertvollsten. Nach den Schätzungen des Plugins ist keine weggelassene Route mehr wert als die letzte in der Liste. Keine Einstellung ändert die 100. **Search** ist anders: Es zeigt die Routen mit der Belohnung, die du eingetippt hast, nicht nur die besten 100, und kann deshalb mehr zeigen. Nutze es auch für Belohnungen ohne Preis, etwa „+25% Tribute“ (Tribut +25%): Bei **Find best path** zählen sie als 0.

**Billige Routen ausblenden:** Es gibt keine Einstellung für einen Mindestwert. Die Routen stehen von der besten zur schlechtesten, die billigen sind also am Ende.

Eine Route enthält nur Karten, die das Spiel dich wählen lässt. Nennt das Plugin eine Zahl mit „branch(es) stop at the edge of the loaded atlas“ (Zweige enden am Rand des geladenen Atlas), zoome heraus und plane neu. Das sind abgeschnittene Wege, weniger ist also besser. Die Werte sind Schätzungen; ein sehr seltener einzigartiger Gegenstand hat einen Platzhalterwert. Den ersten Rite eines Charakters plant das Plugin nicht. Enden Zweige auch bei ganz herausgezoomtem Atlas am Rand, führen sie zu Karten jenseits des erkundeten Teils, und die können nicht auf einer Route liegen.

<a name="ritual-helper"></a>

### Ritual Helper: die gewünschten Belohnungen aufbewahren

1. Hake auf dem Tab des Plugins die gewünschten Gegenstände an oder stelle einen **Minimum value** (Mindestwert) ein, damit teure Belohnungen von selbst ausgewählt werden.
2. Öffne im Spiel das Favours-Fenster. Die gewählten Belohnungen bekommen einen Rahmen.
3. Schließe das POEFixer-Menü und klicke im Fenster auf den Knopf DEFER (AUFBEWAHREN).

**Eine Taste statt des Knopfs: ja.** Setze unter **Clicking** (Klicken) auf dem Tab des Plugins **Defer hotkey** (Hotkey), zum Beispiel eine Funktionstaste oder eine Seitentaste der Maus. Sie wirkt, solange das Favours-Fenster offen ist. Siehst du diese Einstellung nicht, aktualisiere das Plugin.

**Der Knopf wirkt erst beim zweiten Druck, oder das Plugin sagt, dass der Aufbewahrungsmodus (Defer) aus ist oder dass das Spiel den Fokus verloren hat:** Das war ein Fehler älterer Versionen und ist seit 1.6.7 behoben. Klicke im Plugin-Manager auf **Alle aktualisieren**.

**Die Sanduhr wurde nicht gefunden:** Aktualisiere zuerst das Plugin. Bleibt die Meldung, schalte den Aufbewahrungsmodus im Spiel von Hand ein und drücke dann DEFER oder deine Taste.

**Das Plugin sagt, dass nichts oder nur ein Teil aufbewahrt wurde:** Die übrigen Belohnungen hat das Spiel abgelehnt. Dir fehlt Tribut, die Grenze für aufbewahrte Gegenstände ist erreicht, oder ein Gegenstand ist zu billig, um ihn noch einmal aufzubewahren. Bei zu wenig Tribut kommen die wertvollsten Belohnungen zuerst.

Es stoppt, wenn du mit rechts klickst, Esc drückst, die Maus bewegst, das POEFixer-Menü öffnest oder wenn das Spiel den Fokus verliert.

<a name="plugin-list"></a>

### Verfügbare Plugins

Alle sind kostenlos.

| Plugin | Wobei es hilft |
|---|---|
| Amanamu Void Alert | Markiert Amanamu-Monster (Lightless Well) im Abyss mit einem Ring, einer Beschriftung und einem Pfeil am Rand; die Farbe zeigt, ob das Monster noch in seiner Leerenwolke ist |
| Auto My Aim | Bewegt den Mauszeiger auf das beste Monster in deiner Nähe, während du eine Taste hältst oder nach einem Umschalten, damit Fertigkeiten darauf wirken; nutzt Sichtlinie, Seltenheit und Lebenspriorität. Es zielt nur: Deine Fertigkeiten drückst du weiterhin selbst. Er pausiert, solange das Escape-Menü oder der passive Baum offen ist |
| Belt Toggle On Buff | Zieht deinen Gürtel von selbst aus und wieder an (zum Beispiel einen Headhunter, um einen gestohlenen Flicker- oder Walker-Buff loszuwerden), wenn in deiner Nähe ein Walker-Monster stirbt oder ein neuer Buff mit gestohlenem Modifikator erscheint |
| Buff Overlay | Zeigt ausgewählte Buffs und Fertigkeitszustände als Symbole, Ladungen, Restzeit oder eigenen Text an beliebiger Stelle auf dem Bildschirm, mit Live-Vorschau und Platzieren durch Ziehen |
| Build Planner | Zeigt einen Path-of-Building-Build im Spiel: die nächsten Punkte im Passivbaum, den Gegenstand des Builds, wenn du die Maus über einen Ausrüstungsplatz hältst, und die Fertigkeiten des Builds mit ihren Unterstützungsgemmen; füge einen Build-Link (pobb.in, poe.ninja, Maxroll oder Mobalytics) oder einen Path-of-Building-Code ein, und die Hinweise erscheinen sofort. Build-Dateien des spieleigenen Build Planner lädt es nicht. Die Hinweise an der Ausrüstung brauchen Maus und Tastatur, keinen Controller |
| Example Plugin | Eine Referenz für Plugin-Entwickler; für das normale Spielen nicht nötig |
| Farm Counter | Zeichnet Kartenläufe auf: Beutewert, Kartenzeit, Kills, Gold und XP pro Stunde, mit Verlauf ([Details](#farm-counter)) |
| Follow Bot | Lässt deinen zweiten Charakter einem Anführer folgen, den du benennst, um Wände herum und durch Übergänge und Portale; kann auch Fertigkeiten benutzen, Beute aufheben und die Truhe benutzen ([Details](#follow-bot)) |
| Foretold Rewards | Zeigt die bepreisten Belohnungen, die der Rite of the Nameless auf jeder Atlaskarte anbieten kann, damit du eine Route planen kannst ([Details](#foretold-rewards)) |
| GGPK Explorer | Ein Werkzeug für Fortgeschrittene, das die Inhaltsdateien des Spiels durchsucht und extrahiert; für das normale Spielen nicht nötig |
| Get Back My Zoom | Stellt ein viel weiteres Herauszoomen der Kamera wieder her, entfernt den Atlasnebel, deckt die ganze Karte auf und vergrößert den Lichtradius; beim Ausschalten rückgängig gemacht |
| Ground Effects | Zeichnet farbige Kreise in echter Größe auf gefährliche Bodeneffekte: geschockten, unterkühlten und entzündeten Boden, ätzende Wolken und eigene Regeln |
| Ninja Pricer | Zeigt Preise auf fallen gelassenen Gegenständen, Gegenständen in Inventar und Truhe, im Ritual-Laden, in NPC-Läden, in Belohnungstruhen und auf Runeshape-Belohnungen ([Details](#ninja-pricer)) |
| Pick My Loot | Hebt die angehakten Bodengegenstände oder alles über einem eingestellten Preis auf, die nächsten zuerst, mit den Preisen von POEFixer; pausiert bei offenen Fenstern, in der Nähe von Gegnern, in der Stadt und im Menü |
| Quick Stash | Nimmt jeden Gegenstand, den das Suchfeld der Truhe hervorhebt, in dein Inventar: Tippe in das Feld und drücke den Knopf **TAKE** darüber. Legt mit **Transfer** auch deinen ganzen Rucksack in die offene Truhe, das Händler- oder Handelsfenster. Beides sind Knöpfe auf dem Bildschirm; dafür gibt es keine Taste |
| Radar | Eine separate, einfachere Kartenanzeige für Monster, NPCs, Truhen, Ausgänge und die begehbare Karte; die Haupteinstellungen der Karte stehen im Tab **Radar** |
| Ritual Helper | Hebt die gewünschten Ritual-Belohnungen im Favours-Fenster hervor, zeigt ihre Preise und bewahrt sie alle mit einem Klick oder einer Taste auf ([Details](#ritual-helper)) |
| Sekhema Helper | Bewertet jeden Raum der Sekhema-Prüfung, schlägt die beste Route zum Boss vor und markiert sie auf der Karte; die Prüfung schafft er nicht für dich |
| Skill DPS | Zeigt den DPS-Wert des Spiels für jede Fertigkeit auf den Symbolen deiner Fertigkeitsleiste, dazu eine optionale verschiebbare Liste aller ausgewerteten Fertigkeiten, Diener eingeschlossen |
| Tablet Helper | Hebt Precursor Tablets in Inventar, Truhe, Gildentruhe und Händlerfenstern hervor, gefärbt nach Art und gefiltert nach Boni, Rollwerten und verbleibenden Nutzungen |
| Tablet Reforge | Nimmt die gewählten Precursor Tablets aus der Truhe, schmiedet sie zu je drei an der Bank des Forgemasters neu und legt die Ergebnisse zurück ([Details](#tablet-reforge)) |
| Waystone Helper | Markiert Wegsteine in Inventar und Truhe mit Abzeichen für Affixzahl, Kartenwerte und Affixgruppen, farbigen Rahmen nach eigenen Regeln und einer Aufschlüsselung beim Darüberfahren |
| Where Are You Going | Zeichnet Ringe auf den Boden um seltene und einzigartige Monster, nach Seltenheit gefärbt; optionale Linien zeigen, wohin jedes geht |

<table>
<tr><td align="center" valign="top"><b>Buff Overlay</b><br><a href="https://i.imgur.com/Q5siU9Q.png"><img src="https://i.imgur.com/Q5siU9Q.png" alt="Tab des Plugins Buff Overlay" width="420"></a></td><td align="center" valign="top"><b>Build Planner</b><br><a href="https://i.imgur.com/Plc3ib2.png"><img src="https://i.imgur.com/Plc3ib2.png" alt="Tab des Plugins Build Planner" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ground Effects</b><br><a href="https://i.imgur.com/vP7hqTA.png"><img src="https://i.imgur.com/vP7hqTA.png" alt="Tab des Plugins Ground Effects" width="420"></a></td><td align="center" valign="top"><b>Pick My Loot</b><br><a href="https://i.imgur.com/v5AWXdG.png"><img src="https://i.imgur.com/v5AWXdG.png" alt="Tab des Plugins Pick My Loot" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ritual Helper</b><br><a href="https://i.imgur.com/R05Gdjw.png"><img src="https://i.imgur.com/R05Gdjw.png" alt="Tab des Plugins Ritual Helper" width="420"></a></td><td align="center" valign="top"><b>Sekhema Helper</b><br><a href="https://i.imgur.com/mB121Wf.png"><img src="https://i.imgur.com/mB121Wf.png" alt="Tab des Plugins Sekhema Helper" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Skill DPS</b><br><a href="https://i.imgur.com/yVfwf4y.png"><img src="https://i.imgur.com/yVfwf4y.png" alt="Tab des Plugins Skill DPS" width="420"></a></td><td align="center" valign="top"><b>Tablet Helper</b><br><a href="https://i.imgur.com/xGzzM6t.png"><img src="https://i.imgur.com/xGzzM6t.png" alt="Tab des Plugins Tablet Helper" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Waystone Helper</b><br><a href="https://i.imgur.com/e4FYdJc.png"><img src="https://i.imgur.com/e4FYdJc.png" alt="Tab des Plugins Waystone Helper" width="420"></a></td><td></td></tr>
</table>

Plugins können sich von Version zu Version ändern. Der Tab jedes Plugins erklärt seine Einstellungen selbst.

<a name="follow-bot"></a>

### Follow Bot: ein zweiter Charakter, der folgt

Follow Bot bewegt deinen zweiten Charakter mit echten Tastatur- und Mauseingaben. Er handelt nur, während das Spielfenster im Vordergrund und das POEFixer-Menü geschlossen ist. Benutze ihn im Rahmen der Spielregeln.

**Zwei Charaktere auf einem PC: nein.** Nur das Fenster im Vordergrund bekommt die Eingaben, der Folgende kann also nicht im Hintergrund neben deinem eigenen Spiel laufen. Er braucht einen zweiten PC oder eine virtuelle Maschine mit eigener Kopie des Spiels und von POEFixer.

**Funktioniert er jetzt?** Ja. Version 1.0.7 des Plugins hat die Fehler behoben, die mit Version 1.0 des Spiels gekommen sind. Hast du eine ältere, klicke im Plugin-Manager auf **Alle aktualisieren**. Eines kann er noch nicht: eine Boss-Arena betreten, deren Tor sich hinter dem Anführer geschlossen hat.

1. Klicke im Spiel auf einen freien Platz der Fertigkeitsleiste und wähle in der Liste Nur bewegen (Move only). Mit der Taste dieses Platzes läuft der Charakter jetzt. Der Bot erwartet T: Gib dem Platz also diese Taste unter Optionen → Eingabe, oder nimm eine andere Taste, die sonst nichts tut.
2. Installiere Follow Bot, schalte ihn ein und öffne seinen Tab. Gib unter **General** (Allgemein) den Charakternamen des Anführers ein und stelle die Taste dieses Platzes als Move-Taste ein.
3. Stell dich in die Nähe des Anführers und drücke F8, um zu starten oder zu stoppen. Die Pause-Taste stoppt jede Aktion sofort.

Deine eigene Maus- oder Tastatureingabe im Spiel pausiert ihn kurz. Steht er still, sagt sein Statusfenster warum. Reisen des Anführers per Wegpunkt oder Checkpoint kann er nicht folgen. Beute, Fertigkeiten, Truhe und Wiederbeleben haben eigene Seiten im Tab. Eine Maustaste oder Taste, die du hältst, zählt, solange du sie hältst.

<a name="tablet-reforge"></a>

### Tablet Reforge: Tablets in einem Zug neu schmieden

1. Stell dich in deinem Versteck so hin, dass Truhe und die Bank des Forgemasters zu sehen sind. Schließe das Inventar und alle anderen Spielfenster.
2. Leere deinen Rucksack von allem, was du bei dir behalten willst: Wenn der Durchlauf die Ergebnisse zurückbringt, legt er jeden Gegenstand deines Rucksacks in die Truhe.
3. Wähle auf dem Tab des Plugins die Tablet-Kategorien und die Modifikatoren, die behalten werden sollen.
4. Klicke auf **Start automatic cycle** (Automatischen Zyklus starten). Lass die Maus in Ruhe, bis er endet. Liegt das Menü von POEFixer im Spiel-Overlay, schließe es vor dem Start; ein eigenes Menüfenster wird von selbst minimiert.

Esc stoppt ihn jederzeit. Geweihte Tablets werden nie genommen. Stoppt er von selbst, nennt die Statuszeile den Grund; nimm vor einem neuen Start die Tablets, die noch in der Bank liegen, heraus.

<a name="settings"></a>
<a name="5-settings"></a>
<a name="1-status"></a>

## Einstellungen, Updates und Benachrichtigungen

**Konfiguration** hat zwei Seiten: **Einstellungen** und [Benachrichtigungen](#notifications).

![Konfiguration → Einstellungen mit Sprache, Aussehen, Leistung und Preisen](https://i.imgur.com/y8VzOCZ.png)

Die Einstellungen des Handelns stehen unter [Handel → Einstellungen](#trade-settings).

<a name="general-settings"></a>

### Allgemeine und Leistungseinstellungen

Alle diese stehen unter **Konfiguration → Einstellungen**.

| Einstellung | Was sie tut | Standard |
|---|---|---|
| **Spiel nicht suchen** | POEFixer sucht nie nach dem Spiel. Für PCs, die nur mit [Packages](#packages) handeln | aus |
| **Manuelle Prozessauswahl** | Du wählst das Spiel selbst in der Liste. Aus, nimmt POEFixer das Spielfenster, das oben liegt, wenn er sich verbindet | aus |
| **Oberflächen-FPS** | Wie oft Menü und Overlay gezeichnet werden, 30-240 | 60 |
| **Spielabfrage Hz** | Wie oft das Spiel gelesen wird. Höher reagiert schneller, niedriger braucht weniger Prozessorzeit | 60 |
| **Overlay zeichnen mit** | **Automatisch**, **Grafikkarte** oder **Prozessor** ([Hänger im Kampf](#help)). Wirkt nach einem Neustart | **Automatisch** |
| **GPU-Priorität für das Overlay** | Windows zeichnet das Overlay zuerst, wenn das Spiel die ganze Grafikkarte nutzt. Manche Treiber werden damit instabil. Wirkt nach einem Neustart | aus |
| **FPS-Overlay anzeigen** | Ein kleines Fenster mit FPS und Abfragerate | aus |
| **Immer im Vordergrund** | Hält das Overlay sichtbar, wenn ein anderes Fenster vor dem Spiel liegt | aus |
| **Menü in separatem Fenster** | Das Menü ist ein eigenes Fenster ([mehr](#separate-menu-window)) | an |
| **Streamer-Modus** | Verbirgt die Fenster und Benachrichtigungen von POEFixer vor Aufnahme- und Übertragungsprogrammen wie OBS oder Discord. Du siehst sie weiterhin | aus |
| **Design** | Acht Farbdesigns | **Mitternacht** |
| **Schriftgröße** | Größe aller Texte im Menü | 1.0 |

<a name="updates"></a>

### Updates des Programms

Ist ein Update verfügbar, öffnet POEFixer ein Fenster mit den Änderungen. **Später** verschiebt ein Update, das nicht erforderlich ist.

1. Klicke auf **Aktualisieren** und warte auf den Download.
2. Klicke auf **Neue Version starten**. POEFixer speichert deine Einstellungen, schließt sich und öffnet sich in der neuen Version wieder.

Die alte Programmdatei wird mit der Endung .bak neben der neuen aufbewahrt. Hast du das Fenster geschlossen, klicke auf die gelbe Version am rechten Ende der oberen Leiste, um es wieder zu öffnen.

Bei **Update erforderlich** gibt es kein Überspringen: Diese Version kann nicht mehr benutzt werden. Schlägt der Download fehl, sagt das Fenster warum; klicke auf **Erneut versuchen**. Schlägt er erneut fehl, prüfe die Internetverbindung, den freien Speicherplatz und dein Antivirenprogramm, oder lade das Programm von [poefixer.trade](https://poefixer.trade/download/latest?product=poe2) ([GitHub](https://github.com/POEFixer/PoeFixer/releases/latest/download/PoeFixer.zip)) herunter.

<a name="languages"></a>

### Programm- und Spielsprache

POEFixer bietet die zehn Sprachen von Path of Exile 2: Englisch, brasilianisches Portugiesisch, Russisch, Thai, Deutsch, Französisch, Spanisch, Japanisch, Koreanisch und traditionelles Chinesisch. Wähle die Programmsprache unter **Konfiguration → Einstellungen → Sprache & Darstellung**. Hattest du vorher Ukrainisch oder vereinfachtes Chinesisch, hat POEFixer auf Russisch oder traditionelles Chinesisch umgestellt und es dir einmal gesagt.

**Eine Meldung sagt, dass `Resources\language\en.json` fehlt oder beschädigt ist:** Das Programm findet seine Textdateien nicht. Es wurde aus dem Archiv heraus gestartet, oder nur die .exe wurde kopiert. Entpacke das ganze Archiv in einen normalen Ordner und starte POEFixer dort. Verschwindet die Datei wieder, füge diesen Ordner zu den Ausnahmen deines Antivirenprogramms hinzu.

**Fragezeichen statt Buchstaben:** Wähle unter **Sprache** Englisch und stelle **Spielsprache** auf die Sprache, in der dein Spiel wirklich läuft. Starte dann POEFixer neu.

Um eine weitere Sprache hinzuzufügen, klicke auf den runden Knopf **+** neben der Sprachauswahl, wähle die Sprache und wofür die Übersetzung ist (das Programm oder ein Plugin), dann ziehe deine Übersetzungsdatei auf das Formular oder klicke, um sie auszuwählen. Die Datei ist eine JSON-Datei mit denselben Schlüsseln wie die englische, und das Formular zeigt, wo diese Datei liegt. POEFixer prüft jeden Text, bevor etwas gespeichert wird, und listet auf, was fehlt oder falsch ist. Diese Texte bleiben auf Englisch, und die Sprache wird ans Ende der Liste gesetzt. Die Schrift wird automatisch gewählt, oder du wählst eine in Windows installierte. Sprachen, die von rechts nach links geschrieben werden, und Schriften mit verbundenen Buchstaben wie Arabisch oder Hindi lassen sich hinzufügen, werden aber nicht richtig dargestellt.

**Spielsprache** ist die Sprache, in der dein Spiel läuft. Spieltext, den POEFixer anzeigt, etwa Buff-Namen, Atlas-Inhalte, Fertigkeits- und Modifikatornamen, benutzt sie. **Automatisch** erkennt sie aus dem Spiel, und die Zeile darunter zeigt, was gefunden wurde, zum Beispiel *Detected: English (from the game's settings file)*. Wähle selbst eine Sprache nur, wenn die Erkennung falsch ist. Die beiden Sprachen dürfen verschieden sein: Die Menüs von POEFixer folgen der Programmsprache, der Spieltext der Spielsprache.

<a name="game-data"></a>

### Spieldaten

Nach der Anmeldung lädt POEFixer die Spieldaten herunter, die seine Funktionen brauchen: Karten- und Buff-Symbole, Atlas- und Runeshape-Daten, Modifikatorlisten und Wertbeschreibungen, Spieltext in deiner Spielsprache und die Kompatibilitätsdaten für Darstellung. Beim ersten Start wird alles einmal heruntergeladen; spätere Starts prüfen nur auf Änderungen. Jeder Download wird vor der Installation geprüft.

Ein Streifen über den Tabs zeigt **Spieldaten werden geprüft…**, dann **Spieldaten werden heruntergeladen** mit Teilen, Größe und Geschwindigkeit, dann **Spieldaten werden installiert…** und verschwindet, wenn er fertig ist. Ändern sich die Spieldaten später, zum Beispiel nach einem Spiel-Patch, lädt POEFixer sie herunter und wendet sie im laufenden Betrieb an, ohne Programmupdate oder Neustart.

Bis seine Daten ankommen, zeigt eine Funktion **Warten auf Spieldaten**. Schlägt der Download fehl, sagt der Streifen **Spieldaten konnten nicht heruntergeladen werden** mit dem Grund und einem Knopf **Erneut versuchen**:

- keine Verbindung zum Server: Prüfe Internetverbindung, Firewall oder VPN und klicke dann auf **Erneut versuchen**.
- die heruntergeladenen Daten haben die Prüfung nicht bestanden: Es wurde nichts installiert; klicke auf **Erneut versuchen**.
- die Dateien konnten nicht geschrieben werden: Prüfe den freien Speicherplatz, ob in den Ordner von POEFixer geschrieben werden kann und ob dein Antivirenprogramm POEFixer blockiert.
- der Server hat mit einem Fehler geantwortet: POEFixer versucht es von selbst erneut.

<a name="mtx-changer"></a>

### MTX lokal ansehen

Öffne **Darstellung → MTX Changer** und schalte **Aktivieren** ein; halte die Maus über das **?** daneben für eine kurze Erklärung. Öffne im Laden des Spiels einen MTX und drücke EQUIP, um seine lokale Vorschau anzuwenden. Die Zeile unter dem Schalter zeigt den Zustand, zum Beispiel **Bereit — EQUIP im Spiel verwenden**, **Warten auf Spieldaten**, bis seine [Spieldaten](#game-data) ankommen, oder **Für diese Spielversion nicht verfügbar**, wenn die Spielversion nicht unterstützt wird. Das Mauszeiger-Paket hat keinen EQUIP-Knopf: Wähle seine Mauszeiger stattdessen in der Liste **Mauszeiger**. Diese Wahl ist vorübergehend, und **Mauszeiger des Spiels** kehrt zum im Spiel gewählten Mauszeiger zurück. Schalte die Option aus, um das frühere Aussehen wiederherzustellen. Das kauft keine Kosmetik und fügt deinem Konto keine hinzu.

Klappt eine Vorschau nicht, sagt die Zeile unter dem Schalter, was hilft: zum Beispiel das Spiel neu starten, das MTX im Shop noch einmal öffnen und auf EQUIP klicken, oder eine andere Kopie von POE2Fixer schließen, die in diesem Spiel schon MTX zeigt.

**„MTX-Vorschauen funktionieren erst nach einem Neustart des Spiels wieder. Starte das Spiel neu.“** Meist steckt im laufenden Spiel noch eine Änderung aus einem früheren Lauf von POEFixer oder von einem anderen Tool. Den Schalter aus- und wieder einzuschalten, hilft nicht.

1. Schließe das Spiel ganz. Sieh im Task-Manager nach, ob es wirklich weg ist.
2. Schließe andere Kopien von POEFixer und andere Tools, die das Spiel verändern oder etwas darüber zeichnen.
3. Starte das Spiel wieder und betritt es mit deinem Charakter.

Bleibt die Zeile, halte die Maus darüber und schicke dem Support einen Screenshot mit dem Code im Tooltip, zusammen mit dem [Protokoll](#logs).

<a name="effect-removal"></a>

### Visuelle Effekte entfernen

Öffne **Darstellung → Effekte ausblenden**. Hake unter **Auszublendende Effekte** die Effekte an, die du nicht sehen willst, und schalte dann **Aktivieren** ein. **Aktuelle Fertigkeiten** listet die Fertigkeiten deines Charakters und seiner gerade geladenen Kreaturen auf; **Alle Effekte** listet jeden Effekt nach Kategorie auf, mit **Suche** und Sortierung über die Spaltenköpfe. Beide Listen teilen sich eine Auswahl. **Alle auswählen** und **Alle abwählen** gelten für die mit aktueller Suche und Filtern gezeigten Ergebnisse; **Auswahl aufheben** nimmt alle Haken weg. Effekte werden nur auf deinem Bildschirm ausgeblendet, und Spieldateien werden nicht geändert; ein Effekt, den mehrere Fertigkeiten teilen, ist für jeden Charakter ausgeblendet. Deine Auswahl bleibt erhalten, während die Option aus ist. Die Zeile unter dem Schalter zeigt den Zustand, etwa **Bereit**, **Effekte werden ausgeblendet**, **Warten auf Spieldaten** oder **Für diese Spielversion nicht verfügbar**. Ausgewählte Effekte, die es in dieser Spielversion nicht gibt, bleiben gespeichert und werden in einem Hinweis gezählt; die übrigen bleiben ausgeblendet.

![Darstellung → Effekte ausblenden mit der Liste der Effekte](https://i.imgur.com/iMyacOf.png)

<a name="burning-ground"></a>

### Brennenden Boden, Explosionen oder einen störenden Effekt entfernen

**Brennender Boden: ja.** Er lässt sich ausblenden, auch in der kostenlosen Version. Das Feuer auf dem Boden ist ein eigener Effekt. Die Fertigkeit auszublenden, die ihn entzündet (Oil Grenade, Flameblast), entfernt ihn nicht.

1. Öffne **Darstellung → Effekte ausblenden → Alle Effekte**.
2. Tippe `grd_burning` in die Suche. Der übliche brennende Boden ist der Eintrag, der auf `grd_zones/grd_burning01.ao` endet. Hake ihn an.
3. Schalte **Aktivieren** ein.
4. Bleibt etwas Feuer, hake die anderen Ergebnisse einzeln an. Eine Fertigkeit mit einem Laden-Effekt (MTX) hat ihr eigenes Feuer: Ihr Eintrag hat die Kategorie **Kosmetik**.

Vorsicht: Auch der brennende Boden von Monstern und Karten kann unsichtbar werden, und er tut trotzdem weh. Das kostenlose Plugin Ground Effects zeichnet stattdessen einen Kreis um gefährlichen Boden.

**Jeder andere Effekt, zum Beispiel ein Twister oder die Explosion einer Fertigkeit:**

1. Benutze die Fertigkeit, öffne dann **Aktuelle Fertigkeiten** und hake sie an. Oder suche ihren englischen Namen unter **Alle Effekte**.
2. Bleibt ein Teil des Effekts, ist er unter einem anderen Namen gespeichert: Hake verwandte Ergebnisse nacheinander an, bis er weg ist.

**Leichen von Monstern:** Es gibt keinen Schalter, der sie ausblendet.

Sagt die Zeile unter dem Schalter **Für diese Spielversion nicht verfügbar**, warte auf ein Update von POEFixer. In [Smoother](#smoother) lassen sich nur Effekte von Fertigkeiten einzeln wählen.

<a name="game-graphics"></a>

### Spielgrafik reduzieren

Öffne **Darstellung → Spiel**. Unter **Qualitätsvorgabe** bietet der Schieberegler sechs Modi, von **Original** bis **Ohne Bild**, was die Spielwelt und die Spieloberfläche ausblendet; jeder andere Modus als **Original** schaltet **Grafikreduzierung aktivieren** ein. Unter **Welt**, **Licht und Bildschirm** und **Oberfläche** kannst du auch einzeln wählen: die Welt oder nur ihre Partikel, Schweife, Abziehbilder oder das Gelände ausblenden, Schattenaktualisierungen einfrieren, Bildschirmeffekte oder SMAA-Kantenglättung abschalten oder die Spieloberfläche ausblenden. Schalte **Grafikreduzierung aktivieren** aus, um die ursprüngliche Grafik zu sehen; deine Wahl bleibt erhalten. POEFixer bleibt sichtbar; **Original wiederherstellen** schaltet die Reduzierung aus und löscht die Wahl dieses Tabs. Die Windows-Einstellungen sind nicht betroffen. Der FPS-Gewinn hängt von deiner Hardware und der Szene ab.

![Darstellung → Spiel mit der Qualitätsvorgabe und den Grafikoptionen](https://i.imgur.com/5W5Juiq.png)

**„Grafikreduzierung konnte nicht angewendet werden.“** POEFixer konnte seine Änderung nicht in das laufende Spiel einbringen. Deine Wahl auf diesem Tab ist nicht die Ursache. Verschwindet die Zeile nach ein paar Sekunden, ist alles in Ordnung. Bleibt sie:

1. Schließe das Spiel ganz. Sieh im Task-Manager nach, ob es wirklich weg ist.
2. Schließe andere Kopien von POEFixer und andere Tools, die das Spiel verändern oder etwas darüber zeichnen.
3. Starte das Spiel wieder und betritt es mit deinem Charakter. Die Zeile sollte zu **Grafikreduzierung ist aktiv.** wechseln.

Bleibt sie immer noch, halte die Maus über die Zeile: Der Tooltip zeigt einen Code. Schicke dem Support einen Screenshot mit diesem Code, denn im Protokoll steht er nicht. Nenne auch dein Antivirenprogramm, deine Overlays und deine Spiel-Tools.

<a name="game-text-editor"></a>

### Spieltext bearbeiten

Öffne **Darstellung → Texteditor**, zwischen **Spiel** und **Sonstiges**, und schalte **Textänderungen aktivieren** ein. Wähle eine Kategorie wie **Alle Texte**, **Modifikatoren**, **Gegenstände**, **Fertigkeiten**, **Oberfläche**, **Quests & Dialoge** oder **Spielwelt** und finde dann einen Text mit **Spieltext suchen**, oder nutze **Exakten Text hinzufügen**, um ihn genau so einzugeben, wie das Spiel ihn zeigt. Wähle ihn aus und stelle **Textfarbe**, **Fett**, **Kursiv**, **Unterstrichen**, **Größenänderung**, **Schriftart** oder **Konturfarbe** ein, oder tippe einen neuen Wortlaut in **Text ersetzen**; behalte Zahlen-Platzhalter wie `{0}`, wo das Original sie hat. **Vorschau** zeigt Inhalt und Farbe; Schrift, Größe und Anordnung des Spiels können abweichen. Klicke auf **Anwenden**, um deine Änderungen zu nutzen; **Entwurf verwerfen** verwirft noch nicht angewendete Änderungen. Die Suche achtet nicht auf Groß- und Kleinschreibung. Die Texte werden geladen, wenn du die Seite öffnest, das dauert einen Moment.

Eine Änderung gilt überall, wo derselbe Text vorkommt. **Deine Änderungen** listet auf, was du geändert hast: **Diesen Text zurücksetzen** entfernt eine Änderung und **Alles zurücksetzen** alle. Die Textliste folgt der Spielsprache, und eine Änderung, die du in einer Spielsprache gemacht hast, gilt auch für denselben Text in einer anderen; eine Änderung ohne Gegenstück dort ist pausiert. Änderungen betreffen nur das, was du siehst; Spieldateien werden nicht geändert.

![Darstellung → Texteditor mit der Suche im Spieltext](https://i.imgur.com/3UeiBXQ.png)

<a name="game-others"></a>

### Weitere Spiel-Darstellungen

Öffne **Darstellung → Sonstiges**, direkt nach **Texteditor**. Die Optionen sind unter **Delirium**, **Atlas**, **Monster**, **Gebietskarte**, **Wetter**, **Automatisches Aufheben** und **Spielkennung** gruppiert. Die Darstellungs-Schalter darunter sind standardmäßig aus und betreffen nur das Spiel; die Windows-Einstellungen bleiben unverändert.

- **Delirium-Nebel entfernen** blendet den Nebel während Delirium aus. Bleibt der Nebel: Prüfe, ob dieses Kästchen angehakt ist und dein POEFixer aktuell ist. Nach einem Spielupdate kann dieser Tab aus sein, bis POEFixer die neue Spielversion unterstützt. Der andere Weg ist der Patch **Delirium-Nebel entfernen** in [Smoother](#smoother).
- **Delirium-Musik stummschalten** schaltet nur die Delirium-Musik stumm. Andere Musik und Soundeffekte laufen weiter.
- **Atlasnebel entfernen** blendet den Atlasnebel aus, während Kartenknoten und Oberfläche sichtbar bleiben. Er zeigt nicht den ganzen Atlas: Das Spiel schickt die Karten nur bis zu einer bestimmten Entfernung ([mehr](#atlas-hideouts)).
- **Alle Monster-Lebensbalken anzeigen** zeigt Balken für lebende Monster, auch Verbündete und Beschworene, und behält dabei die Sichtbarkeitsregeln des Spiels und die Unterscheidung von Verbündetem und Gegner.
- **Gebietskarte aufdecken** zeigt die ganze Karte des Gebiets. Unerkundete Bereiche erscheinen dunkler. Die blaue Grenze zeigt weiterhin, wo du schon warst.
- **Wettereffekte entfernen** blendet Regen, Schnee und atmosphärische Wettereffekte aus. Der Delirium-Nebel hat eine eigene Option.

Diese Optionen sind unabhängig von der Auswahl unter **Effekte ausblenden** und der Grafikvorgabe unter **Spiel**. Schalte einzelne Optionen aus, damit sie nicht mehr von diesem Tab aus wirken, oder nutze **Standard wiederherstellen**, um die Standardwerte dieses Tabs zurückzuholen. Deine Einstellungen in den anderen Tabs bleiben erhalten. Lassen sich die gespeicherten Einstellungen dieser Seite nicht lesen, ist alles aus, bis du auf **Standard wiederherstellen** klickst.

<a name="auto-loot"></a>

### Automatisches Aufheben: Gegenstände selbst aufsammeln

Schalte **Gegenstände automatisch aufheben** unter **Darstellung → Sonstiges → Automatisches Aufheben** ein; es ist standardmäßig aus. **Aufheberadius** wird in Rasterzellen des Spiels gemessen, von 1–200, standardmäßig **100**. Von deinem Beutefilter ausgeblendete Gegenstände werden nie aufgehoben, auch wenn **Alt** ihre Beschriftungen anzeigt.

Die nächsten drei Einstellungen liegen hinter **Weitere Einstellungen**.

**Selbst fallen gelassene Gegenstände ignorieren** ist standardmäßig an. Es schützt neue Drops deines Charakters, die POEFixer nach dem Verbinden mit dem Spiel beobachtet. Gegenstände, die beim Beginn der Erfassung schon am Boden liegen, können trotzdem aufgehoben werden. Lassen sich passende Gegenstände nicht unterscheiden, oder fehlen der Erfassung Informationen, bleiben unsichere Gegenstände liegen, solange diese Option an ist.

Wähle unter **Schnelltasten → System-Hotkeys** eine Umschalttaste. Standardmäßig ist keine zugewiesen; das Umschalten wirkt nur beim Spielen mit geschlossenem POEFixer-Menü.

**Aufhebeversuche** legt das Limit pro Gegenstand von 1–20 fest, standardmäßig **3**. Werden so viele Versuche geschickt und der Gegenstand liegt noch am Boden, erscheint im Spiel für 5 Sekunden ein Hinweis, dass das Inventar voll ist. Dieser Gegenstand wird für das aktuelle Gebiet übersprungen; das Aufheben geht mit anderen Gegenständen weiter. Beim Aufheben eines Gegenstands kann dein Charakter auf ihn zulaufen.

Klicke auf **Mitteilung anpassen**, um eine Vorschau sichtbar zu halten, während das POEFixer-Menü offen ist. Ziehe die Mitteilung, um sie zu verschieben, und ändere ihr Aussehen über ihr Zahnrad; diese Einstellungen werden gespeichert. Wähle im Zahnradmenü **Schließen** oder schließe das POEFixer-Menü, um die Vorschau auszublenden. Das Schließen der Vorschau schaltet das automatische Aufheben nicht aus; gewöhnliche Hinweise dauern weiterhin 5 Sekunden.

Um das automatische Aufheben zu beenden, nimm den Haken bei **Gegenstände automatisch aufheben** weg oder drücke deine Umschalttaste.

<a name="game-identifier"></a>

### Spielkennung: eine zufällige Hardware-ID

**Darstellung → Sonstiges → Spielkennung → Zufällige Hardware-ID verwenden** ist standardmäßig aus. An, liest das Spiel einen zufälligen Wert statt der Hardware-ID dieses PCs. Mit deinem POEFixer-Schlüssel hat das nichts zu tun.

- Der Wert wird einmal erzeugt und gespeichert. Er bleibt gleich, bis du auf **Neu erzeugen** klickst.
- Ein neuer Wert wird benutzt, wenn das Spiel seine ID das nächste Mal liest, zum Beispiel bei der nächsten Anmeldung.
- **Kopieren** kopiert den gespeicherten Wert.
- Schaltest du die Option aus, kommt der ursprüngliche Wert zurück.

**Oft funktioniert sie nicht.** Sie muss zur genauen Version des Spiels passen, und wir aktualisieren sie seltener als den Rest des Programms. Nach den meisten Spiel-Updates passt sie deshalb nicht. Verlass dich nicht darauf.

POEFixer verspricht nichts darüber, was das für ein Spielkonto bewirkt. Nutze es auf eigenes Risiko.

<a name="separate-menu-window"></a>

### Das Menü in einem eigenen Fenster lassen

**Konfiguration → Einstellungen → Menü in separatem Fenster** ist standardmäßig an: Das Menü ist ein normales Fenster außerhalb des Spiels, zum Beispiel auf einem zweiten Monitor. Radar, Lebensbalken, Plugin-Overlays und die anderen Overlays im Spiel zeichnen weiterhin von selbst über dem Spiel.

- Verschiebe und vergrößere das Menüfenster wie jedes andere Fenster. POEFixer merkt sich, wohin du es gelegt hast. Es öffnet sich immer auf einem angeschlossenen Monitor.
- Die Menütaste und das Tray-Symbol zeigen und verstecken das Menüfenster. Minimieren versteckt es in den Tray. Schließen beendet POEFixer.
- Um ein Overlay-Fenster zu verschieben, etwa die Lichtanzeige des Wildwood oder die Vitalwert-Balken, klicke zuerst ins Menüfenster und ziehe dann das Overlay-Fenster. Ein Klick ins Spiel beendet das. Um es außerhalb des Spiels zu platzieren, nutze seinen Zahnrad-Knopf ([Informationsfenster anordnen](#info-windows)).
- Mit **Immer im Vordergrund** bleibt das Menüfenster über anderen Fenstern. Während POEFixer selbst ins Spiel klickt (Handel, automatischer Login), wird ein über dem Spiel liegendes Menüfenster versteckt und kommt danach zurück.
- Ein Plugin, das für ein älteres POEFixer gebaut wurde, pausiert in diesem Modus seinen Teil im Spiel (sein Overlay und was es im Spiel tut), bis du es im **Plugin-Manager** aktualisierst.

Schalte die Option aus, um das Menü wieder im Spiel-Overlay zu haben.

<a name="info-windows"></a>

### Informationsfenster anordnen

Fenster, die Informationen zeigen, haben einen Zahnrad-Knopf: der FPS-Zähler, die Lichtanzeige des Wildwood, die Runen- und Belohnungsfenster der Expedition, die Vitalwert-Balken und die Fenster aktualisierter Plugins wie Runeshape, Farm Counter oder Skill DPS. Das Zahnrad sitzt in der Titelleiste des Fensters oder, bei einem Fenster ohne eine, in der oberen rechten Ecke, wenn du darauf zeigst. Im Spiel ist es sichtbar, solange du das Fenster anklicken kannst, bei den meisten also bei offenem POEFixer-Menü.

Klicke auf das Zahnrad, um:

- **Fenster fixieren**: Das Fenster lässt sich nicht mehr verschieben oder vergrößern, bis du es entsperrst.
- **Spiel-Overlay-Modus**: standardmäßig an. Schalte ihn aus, um das Fenster aus dem Spiel zu nehmen. Es bleibt dann überall auf deinen Bildschirmen oben, zum Beispiel auf einem zweiten Monitor, sieht aus wie im Spiel, und du kannst es jederzeit ziehen. Schalte ihn wieder ein, um das Fenster ins Spiel zurückzusetzen.
- **Position zurücksetzen**: das Fenster wieder an seine Standardstelle setzen.
- **Schließen**: das Fenster ausblenden. Schalte es mit seiner Anzeige-Option im Menü wieder ein.

Jedes Fenster merkt sich seine Position im Spiel und außerhalb getrennt, auch nach einem Neustart.

<a name="prices"></a>

### Die richtigen Preise wählen

Öffne **Konfiguration → Einstellungen → Preise**.

1. Wähle unter **Preisliga** die Liga, die du wirklich spielst.
2. Wähle unter **Bevorzugte Preisquelle** **poe.ninja** oder **poe2scout**. Antwortet sie nicht, versucht POEFixer die andere für dieselbe Liga.
3. Sieh in der Statuszeile nach, welche Liga und Quelle gerade geladen sind.

**Preise sind falsch oder alt, oder der Status nennt eine andere Quelle als die gewählte:** Dein PC erreicht die Preisquelle nicht, deshalb nutzt POEFixer die andere Quelle oder die zuletzt vorhandenen Preise. Prüfe zuerst die Liga und starte dann POEFixer neu. Bleibt es so, schalte ein VPN ein oder nutze eine andere Internetverbindung.

Diese Preise werden überall benutzt: in Ninja Pricer, Ritual Helper, Farm Counter, Foretold Rewards und im Radar.

Preise werden automatisch aktualisiert, und die Ligaliste auch: Beendete Ligen verschwinden, neue erscheinen. Endet eine Liga, die das Programm für dich ausgewählt hat, wechselt es zur neuen Liga derselben Art (eine HC-Liga zur neuen HC-Liga), und eine Zeile unter dem Status nennt beide. Eine Liga, die du selbst gewählt hast, bleibt ausgewählt und wird als nicht verfügbar angezeigt, wenn sie endet: Wähle eine aktuelle. Sagt der Status zwischengespeichert oder nicht verfügbar, können die Schätzungen alt sein oder fehlen.

<a name="notifications"></a>
<a name="13-notifications"></a>

### Benachrichtigungen erhalten

Öffne **Konfiguration → Benachrichtigungen**.

Desktop-Benachrichtigungen sind Pop-ups auf diesem PC, auch über dem Spiel:

- **Desktop-Benachrichtigungen aktivieren** (standardmäßig an) schaltet sie ein oder aus.
- **Position** und **Anzeigedauer (Sek)** (3-30, Standard 10) legen fest, wo und wie lange sie erscheinen; **Ton aktivieren** fügt einen Ton hinzu.
- **Item-Icon anzeigen**, **Preis anzeigen**, **Verkäufer anzeigen** und **Item-Mods anzeigen** wählen, was eine Kaufbenachrichtigung enthält. Mit **Browser-Erweiterung** gibt es kein Bild des Gegenstands.
- **Test-Benachrichtigung** zeigt jetzt eine an.
- Ein Klick auf eine Benachrichtigung öffnet POEFixer. Während das Programm selbst im Spiel klickt, lassen Benachrichtigungen Klicks durch.

Jede Suche hat in ihren [Einstellungen](#search-settings) ihr eigenes Kästchen **Benachrichtigung aktivieren**.

Telegram- und Discord-Benachrichtigungen brauchen eine bezahlte Lizenz:

1. Klicke auf **Discord verknüpfen** oder **Telegram verknüpfen** und folge den Schritten.
2. Hake die gewünschten Ereignisse an: **Spielprobleme beim Handeln**, **Inventar voll**, **Truhe-Tab voll**, **Update verfügbar**, **Ausgabelimit erreicht**, **Währung nicht in der Truhe gefunden**, **Handel gestoppt** und die des [Währungsmarkts](#currency-exchange).
3. Klicke auf **Test**.

Nachrichten, die während einer Unterbrechung der Verbindung zu unserem Server entstehen, kommen später an. Kann Windows deinen Browser für die Verknüpfung nicht öffnen, kopiert das Programm den Link: Füge ihn selbst in einen Browser ein.

Sagt der Browser "This Link Was Already Used or Has Expired", wurde die letzte Seite ein zweites Mal geladen, oder bis zur Bestätigung sind mehr als zehn Minuten vergangen. Zeigt das Programm dein Discord-Konto, ist alles erledigt. Sonst klicke noch einmal auf **Discord verknüpfen**. Steht dort "Too Many Attempts", warte vorher 15 Minuten.

Du bekommst in Discord private Nachrichten, die du nicht willst, zum Beispiel bei jeder neuen Version? Nimm hier den Haken bei diesem Ereignis weg, bei neuen Versionen ist es **Update verfügbar**; das wird sofort gespeichert und gilt für Discord und Telegram. Klicke dafür nicht auf **Discord trennen**: Die Rolle Legend und die Farbe des Namens kommen vom verknüpften Discord und dem bezahlten Schlüssel, nicht von den Nachrichten. Das Programm zeigt weiterhin sein eigenes Update-Fenster. Die Haken und die Telegram-Verknüpfung gehören zum Schlüssel. Verknüpfe bei einem neuen Schlüssel dasselbe Discord mit ihm: Die Haken werden dann von deinem früheren Schlüssel übernommen, Telegram auch, wenn du den neuen Schlüssel auf demselben PC benutzt. Auf einem anderen PC, oder auf einem, auf dem auch ein Schlüssel mit einem anderen Discord benutzt wurde, verknüpfe Telegram neu.

![Konfiguration → Benachrichtigungen mit Desktop-Meldungen, Discord, Telegram und Ereignissen](https://i.imgur.com/H4RFiGK.png)

<a name="help"></a>

## Fehlerbehebung

| Problem | Was zu tun ist |
|---|---|
| Ich sehe das POEFixer-Menü nicht | Drücke Einfg (Insert) oder deine gewählte Menütaste. Oder klicke auf das POEFixer-Symbol neben der Windows-Uhr. |
| Das Programm startet nicht, schließt sofort oder wurde gelöscht | Siehe [Das Programm startet nicht](#does-not-start). |
| POEFixer findet das Spiel nicht | Siehe [Das Programm findet das Spiel nicht](#game-not-found). |
| POEFixer sagt, dass bereits eine andere Kopie läuft | Siehe [Zwei Kopien](#second-copy). |
| Meine Einstellungen sind nach einem Neustart weg | Entpacke das Programm in einen normalen Ordner, in dem Windows es Dateien schreiben lässt, und starte es dort. |
| Ich kann mich nicht anmelden | Siehe [Probleme bei der Anmeldung](#sign-in-problems). |
| Eine Funktion ist gesperrt | Die Seite sagt warum. Siehe [Kostenlos, bezahlt und Paket-Handel](#free-and-paid). |
| Das Karten-Overlay, die Lebensbalken oder ein Plugin zeigen nichts | Geh mit deinem Charakter in PoE 2 ins Spiel, schalte die Funktion ein und prüfe, ob **Spiel nicht suchen** unter **Konfiguration → Einstellungen** aus ist. Bei mehreren Spielfenstern wähle das richtige unter **Manuelle Prozessauswahl**. Zeigt sich weiterhin nichts, starte POEFixer neu. Packages allein liefert die Overlays des Spielfensters nicht. |
| Ein Overlay funktioniert nach einem Spielupdate nicht mehr | Warte: Es kommt nach neuen [Spieldaten](#game-data) oder einem Update von POEFixer zurück. Lass POEFixer offen oder starte es später erneut. |
| Ein Overlay eines Plugins ist falsch oder fehlt | Klicke unter **Plugins → Plugin-Manager** auf **Alle aktualisieren**. |
| Das Radar zeigt keine Abysses oder Strongboxes | Siehe [Was das Radar nicht zeigen kann](#radar-limits). |
| Die Atlas-Suche übersieht eine Karte oder ein Spielerversteck | Siehe [Spielerverstecke finden](#atlas-hideouts). |
| POEFixer braucht viel Prozessorleistung, oder das Spiel läuft langsamer | Senke **Oberflächen-FPS** und **Spielabfrage Hz** unter **Konfiguration → Einstellungen** und schalte nicht benötigte Overlays und Plugins aus. Für mehr FPS im Spiel siehe [Smoother](#smoother) und [Spielgrafik](#game-graphics). |
| Das Overlay oder das Menü selbst ist langsam, weit unter **Oberflächen-FPS** | **Oberflächen-FPS** ist nur eine Obergrenze. Schalte Plugins einzeln aus und beobachte **FPS-Overlay anzeigen**: Eines davon kann die Ursache sein. Versuche dann die andere Wahl unter **Overlay zeichnen mit** und starte neu. |
| Gegenstände werden von selbst aufgehoben | Schalte das [automatische Aufheben](#auto-loot) unter **Darstellung → Sonstiges** oder das Plugin Pick My Loot aus. |
| Das Overlay friert in schweren Kämpfen für ein paar Sekunden ein | Öffne **Konfiguration → Einstellungen**, stelle **Overlay zeichnen mit** auf **Prozessor** und starte POEFixer neu. Willst du lieber bei der Grafikkarte bleiben, schalte stattdessen **GPU-Priorität für das Overlay** ein; manche Grafiktreiber werden damit instabil. |
| POEFixer startet neu und sagt, dass der Grafiktreiber nicht mehr reagiert | Mit **Overlay zeichnen mit** auf **Automatisch** startet es einmal neu, und der Prozessor zeichnet das Overlay die nächsten 7 Tage. Startet es immer wieder neu, wähle **Prozessor** unter **Konfiguration → Einstellungen** und starte POEFixer neu. Aktualisiere auch den Grafiktreiber. |
| Ein Hinweis sagt, dass das Lesen des Spielspeichers pausiert ist oder wartet | Lass POEFixer offen: Es macht weiter, wenn der Server antwortet. Nach einem Spiel-Patch hat der Server vielleicht noch keine Daten für die neue Version, und Radar, Lebensbalken, AutoPot und das Handeln über das Spielfenster warten darauf. Verlangt der Hinweis ein Update, aktualisiere POEFixer. |
| Eine Funktion zeigt **Warten auf Spieldaten** | Warte nach der Anmeldung, bis der Streifen über den Tabs fertig ist. Zeigt er einen Fehler, folge dessen Grund und klicke auf **Erneut versuchen** ([Spieldaten](#game-data)). |
| Spieltext ist in der falschen Sprache | Prüfe **Spielsprache** unter **Konfiguration → Einstellungen** ([Programm- und Spielsprache](#languages)). |
| Eine Einstellung lässt sich nicht ändern | Stoppe laufende Suchen und Käufe und versuche es erneut. |
| Trade Bridge ist getrennt oder nicht bereit | Lass Browser und POEFixer offen, melde dich auf der Handelsseite an und lies die [Bridge-Anleitung](Trade-Bridge-DE#help). |
| Handel sagt, die Sitzung ist ungültig oder der Zugriff verweigert | Melde dich erneut auf der Handelsseite an. Bei Cookies [kopiere frische Werte](Trade-Cookies-DE). |
| Eine Suche bleibt bei **Verbinde...** | Siehe [Eine Suche bleibt bei Verbinde...](#search-does-not-connect). |
| **Verbindungsfehler** beim Start einer Suche | Das Fenster nennt den Grund und was zu tun ist. Meist hat die Handelsseite deine Sitzung nicht angenommen: Melde dich auf der Seite an und kopiere eine [frische POESESSID](Trade-Cookies-DE#copy). Es kann auch sein, dass es die Suche oder Liga nicht mehr gibt, die Seite ausgefallen ist oder ein Netzwerk sie blockiert. |
| **Cookies erforderlich** | Gib **POESESSID** unter **Handel → Einstellungen** ein ([wie](Trade-Cookies-DE)). |
| Eine Suche zeigt einen Countdown wegen der Ratenbegrenzung oder **Ratenlimit überschritten** | Warte, bis er abgelaufen ist. Wiederholtes neu Verbinden hebt das Limit nicht auf. Lass **Ratenbegrenzung aktivieren** unter **Handel → Einstellungen** an. Ein Limit pausiert nur die Suchen, für die es gilt; mit **Browser-Erweiterung** pausiert es alle. |
| Der Charakter reist, aber nichts wird gekauft | Lege die Währung in dein Inventar, nicht in die Truhe. Geh dann [Er reist jedes Mal, kauft aber nie](#travels-but-does-not-buy) durch. Oft war ein anderer Käufer schneller: siehe [Warum ein Gegenstand nicht gekauft wurde](#trade-results). |
| Es werden keine Gegenstände gekauft | Mit **Speicher (User-Mode)** stell dich in dein Versteck oder eine Stadt: In Karten pausieren die Suchen. Prüfe Liga, Preis- und Währungsfilter der Suche, die Bereitschaft des Charakters, Währung, Gold, Platz im Inventar und die Handelsprotokolle. |
| Packages fragt nach einem Code oder Charakter | Beantworte die Abfrage unter **Handel → Einstellungen**. |
| Packages stoppt wegen zu wenig Gold | Fülle das Gold des Charakters auf und melde dich erneut an. |
| Kein Platz für den Gegenstand: Handel gestoppt | Schaffe im Spiel Platz im Inventar (oder schalte **Auto-Einlagern** ein) und klicke dann unter **Handel → Links** auf **Fortsetzen**. |
| Eine Meldung sagt, dass der Kaufverlauf beschädigt ist oder sich nicht öffnen ließ | Der Handel läuft weiter. Eine beschädigte Datei bleibt als `trade_logs.db.corrupt` in `Configs\trade`, und ein neuer Verlauf beginnt. Ließ sie sich nicht öffnen: Schließe Programme, die sie benutzen, prüfe den freien Speicherplatz und dein Antivirenprogramm und starte POEFixer neu. |
| Auto-Stash stoppt | Prüfe die Namen der Ziel-Tabs, den freien Platz, geschützte Felder und den Zugriff auf die gewählte Truhe. |
| Preise wirken falsch | Prüfe Liga und geladene Quelle unter [Preise](#prices) und ob der Wert pro Stück oder für den ganzen Stapel gilt. |

<a name="logs"></a>
<a name="16-logs"></a>
<a name="17-debug-poe-2"></a>

### Protokolle und um Hilfe bitten

Bei einem Kaufproblem öffne **Handel → Links**, dann die Protokolle der Suche, und finde den Gegenstand. Ein Eintrag zeigt, was passiert ist und wie lange jeder Schritt gedauert hat. Das Suchfeld findet Gegenstände nach Name, Basistyp oder Verkäufer. **Löschen** auf den Statistikseiten löscht die Handelsprotokolle selbst, weil die Statistik aus ihnen berechnet wird.

![Geöffneter Eintrag der Handelsprotokolle mit den Schritten des Kaufablaufs und den Modifikatoren des Gegenstands](https://i.imgur.com/7BAxg09.png)

Bei einem Problem des Programms öffne **Systemprotokolle**, das letzte Symbol der oberen Leiste:

- Tippe in das Suchfeld, um eine Meldung zu finden.
- **Info**, **Warn**, **Feh** und **Dbg** zeigen oder verbergen Meldungen nach Wichtigkeit. Der Knopf **Kategoriefilter** wählt den Teil des Programms.
- Klicke mit rechts auf die Liste und wähle **Alle kopieren**, um das ganze Protokoll zu kopieren, oder **Zeile kopieren** für eine Meldung.
- **In Datei speichern** schreibt die gerade gezeigten Meldungen in eine Datei im Ordner `Logs` und öffnet diesen Ordner.
- **Gefilterte löschen** löscht nur die gerade gezeigten Meldungen, **Alle löschen** alle.
- **Fenster ablösen** lässt das Protokoll sichtbar, während du andere Tabs nutzt.

Die Liste ist bei jedem Start des Programms leer, speichere sie also, bevor du POEFixer schließt.

Schicke dem Support:

1. Die Programmversion (rechtes Ende der oberen Leiste).
2. Die Funktion und beim Handeln die Scanmethode und die Handelsdatenquelle.
3. Was du getan hast, was du erwartet hast und was passiert ist.
4. Die Zeit des Problems und den genauen Text der Meldung, am besten als Screenshot.
5. Das Protokoll, bald nach dem Problem kopiert oder gespeichert.

Bei einem Problem bei der Anmeldung schicke den Text aus **Log kopieren** oder einen Screenshot des Fehlerfensters. Für den Atlas schicke einen [Atlas-Bericht](#atlas-report).

Klicke auf **Discord beitreten** am rechten Ende der oberen Leiste, um den Support zu erreichen. Sende nie dein Passwort, deinen Lizenzschlüssel oder Cookie-Werte, und verdecke sie in Screenshots. Öffne **Debug** nur, wenn der Support danach fragt.

[Zurück zum Inhalt](#contents) · [Alle Sprachen](Home) · [Trade Bridge](Trade-Bridge-DE) · [Handels-Cookies](Trade-Cookies-DE) · [TradeNode](TradeNode-DE)
