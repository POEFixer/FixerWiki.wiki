# Handels-Cookies

Diese Seite gilt für POE2Fixer, das Programm für Path of Exile 2, und für TradeNode. Für Path of Exile 1 lies [Handels-Cookies für POE1Fixer](POE1-Trade-Cookies-DE).

[Alle Sprachen](Home) · [Benutzerhandbuch](wiki_de) · [Handel einrichten](wiki_de#trade) · [TradeNode](TradeNode-DE)

Mit Cookies nutzt POEFixer deine Anmeldung auf der Handelsseite. Kopiere sie von demselben Spielkonto, mit dem du handeln wirst. Halte ihre Werte geheim.

[Setup wählen](#setup) · [Cookies kopieren](#copy) · [Gruppen-POESESSID](#group-poesessid) · [Koreanischer Realm](#korean-realm) · [Hilfe](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## Wähle dein Setup

| Dein Setup | Was du einträgst |
|---|---|
| **Browser-Erweiterung** | Nichts zu kopieren. Melde dich im Browser auf der Handelsseite an. Siehe [Trade Bridge](Trade-Bridge-DE). |
| **Integriert (tls-client)** | **POESESSID** unter **Handel → Einstellungen → Trade-Cookies**. **Zusätzliche Cookies** ist freiwillig. |
| **Remote-TLS-Agent** | **POESESSID** auf derselben Seite. Der Agent verwendet nur die POESESSID. |
| TradeNode | **POESESSID** für dieses Konto im Web-Panel. Siehe [POESESSID in TradeNode](TradeNode-DE#tradenode-poesessid). |

Auch Suchgruppen können eine eigene POESESSID haben, in den Setups **Integriert (tls-client)** und **Remote-TLS-Agent** sowie in TradeNode. Siehe [Gruppen-POESESSID](#group-poesessid).

<a id="how-to-get-them"></a>
<a id="copy"></a>
## Cookies kopieren und eintragen

1. Stoppe den laufenden Handel, bevor du die Cookies im Programm änderst.
2. Bei der integrierten Datenquelle wähle unter **Browser** **Google Chrome** oder **Firefox**. Kopiere die Cookies aus demselben Browser auf diesem PC.
3. Öffne im Browser die offizielle [PoE-2-Handelsseite](https://pathofexile2.com/trade), melde dich an und schließe eine eventuelle Browserprüfung ab.
4. Drücke F12. In Chrome öffnest du Application → Cookies (deutsch: Anwendung → Cookies). In Firefox öffnest du Storage → Cookies (deutsch: Web-Speicher → Cookies). Wähle `pathofexile2.com`, keine andere Path-of-Exile-Seite.
5. Suche **POESESSID**, markiere ihren **Wert** (Value) und kopiere ihn. Füge den Wert in POEFixer in das Feld **POESESSID** ein. Kopiere nur den Wert, ohne den Namen des Cookies. Du kannst auch eine ganze Cookie-Zeile einfügen: Das Programm nimmt die POESESSID daraus. Ein Text ohne vollständige POESESSID wird abgelehnt, und die gespeicherte bleibt.
6. Brauchst du weitere Cookies, setze den Haken bei **Zusätzliche Cookies** und trage sie in das erscheinende Feld ein, zum Beispiel `name=value; name2=value2`. Hier kannst du bei Bedarf auch `cf_clearance` angeben.
7. Klicke außerhalb des Feldes. Änderungen werden automatisch gespeichert. Mit dem Augen-Knopf prüfst du, was du eingetragen hast.

Das Cookie-Formular hat keinen Knopf zum Speichern oder zum Prüfen der Cookies. Steht dort **Noch nicht gespeichert: Ein Handelsvorgang läuft. Die Änderung wird angewendet, sobald er beendet ist.**, warte, bis der Handelsvorgang endet, oder stoppe den Handel.

Lass **Zusätzliche Cookies** im normalen Betrieb abgewählt: Die POESESSID ist erforderlich, weitere Cookies sind freiwillig. Beim Abwählen bleibt der gespeicherte Text erhalten, wird aber nicht mehr verwendet. Enthalten die eingefügten Cookies eine andere POESESSID, hat das Hauptfeld **POESESSID** Vorrang. Zusätzliche Cookies gelten für die gemeinsame Sitzung des Programms; Gruppen mit eigener POESESSID behalten ihre eigenen Sitzungen. Im Modus **Remote-TLS-Agent** gelten zusätzliche Cookies nur für Anfragen, die das Programm selbst schickt; der Agent verwendet nur die POESESSID.

<a id="group-poesessid"></a>
## Gruppen-POESESSID

Eine Suchgruppe kann ihre eigene POESESSID verwenden, zum Beispiel ein Handelskonto je Gruppe. Das geht mit **Integriert (tls-client)** und **Remote-TLS-Agent** sowie in TradeNode. Die **Browser-Erweiterung** nutzt sie nicht: Sie verwendet immer die Sitzung des Browsers, in dem sie läuft.

1. Kopiere die POESESSID des Kontos, das du für diese Gruppe willst, wie unter [Cookies kopieren und eintragen](#copy).
2. Klicke unter **Handel → Links** auf den Regler-Knopf der Gruppe (**Gruppeneinstellungen**) und füge den Wert bei **POESESSID** ein. Klicke außerhalb des Feldes; es speichert von selbst. Der Augen-Knopf zeigt den Wert; der Radiergummi (**Löschen**) leert ihn.
3. In der Kopfzeile der Gruppe erscheint ein Schlüssel.

- Die Live-Suchen und Angebotsabrufe der Gruppe verwenden ihre eigene POESESSID. Käufe verwenden immer die gemeinsame POESESSID aus **Trade-Cookies**; sie bleibt erforderlich.
- Mit **Speicher (User-Mode)** muss die POESESSID der Gruppe zu dem Konto gehören, das kauft. Die Gruppe findet die Gegenstände mit ihrer eigenen POESESSID, die Reise zum Verkäufer läuft aber über die gemeinsame. Hat die Gruppe ein anderes Konto, lehnt die Handelsseite die Reise mit HTTP 400 "Invalid query" ab, und POEFixer stoppt den gesamten Handel. Lösche die POESESSID der Gruppe, damit ein Konto sucht und kauft. Mit einem Konto suchen und mit einem anderen kaufen geht mit **Pakete (Paket-Snipe)**: Dort läuft die Reise über das Spiel.
- Gruppen ohne eigene POESESSID verwenden die gemeinsame. Höchstens 10 Gruppen können eine eigene haben.
- Wenn du sie änderst, verbinden sich die laufenden Suchen der Gruppe von selbst mit dem neuen Wert neu, nachdem ein laufender Kauf beendet ist. Verschiebst du eine laufende Suche in eine Gruppe mit anderer POESESSID, verbindet sie sich ebenso neu.
- Lehnt die Handelsseite die eigene POESESSID einer Gruppe ab, stoppen nur die Suchen, die sie verwenden (jede Gruppe mit dieser POESESSID), der Schlüssel ihrer Gruppe wird rot, und POEFixer zeigt eine Meldung. Eine Gruppe, deren POESESSID mit der gemeinsamen übereinstimmt, zählt als gemeinsame. Ist **Handel gestoppt** unter **Konfiguration → Benachrichtigungen** eingeschaltet, erreicht die Meldung auch Discord oder Telegram. Kopiere eine frische POESESSID, füge sie in den **Gruppeneinstellungen** ein und starte die Gruppe erneut.
- Für den koreanischen Realm verwendet, solange **Zusätzliche Cookies** angehakt und ausgefüllt ist, jede Suche die gemeinsamen Cookies, und das Gruppenfeld ist deaktiviert.
- In TradeNode hat das Zahnrad an einer Gruppe (**Group settings**) dasselbe Feld, **POESESSID for this group**. Ein grauer Schlüssel in der Kopfzeile der Gruppe bedeutet, dass die Gruppe eine eigene POESESSID hat; ein roter Schlüssel bedeutet, dass die Handelsseite sie abgelehnt hat und die Suchen dieser Gruppe gestoppt wurden. Der Bereich **Notifications** des Panels kann dich darüber per Discord, Telegram oder Pop-up informieren (**A POESESSID was refused**).

<a id="korean-realm"></a>
## Koreanischer Realm

Bei der integrierten Datenquelle setze den Haken bei **Zusätzliche Cookies**, wenn die koreanische Handelsseite die POESESSID allein ablehnt. Öffne in den Entwicklerwerkzeugen deines Browsers Network (Netzwerk), wähle eine Anfrage an die koreanische Handelsseite und kopiere den vollständigen Wert von Request Headers → Cookie in das erscheinende Feld. Füllst du auch das Hauptfeld **POESESSID** aus, hat dessen Wert Vorrang.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## Hilfe

| Problem | Was zu tun ist |
|---|---|
| Der Bereich Trade-Cookies fehlt | Prüfe die Datenquelle. Im Modus Browser-Erweiterung ist er ausgeblendet, weil du dich über den Browser anmeldest. |
| Die Handelsseite lehnt die Sitzung ab oder zeigt 401 | Melde dich noch einmal mit dem richtigen Konto an und kopiere eine frische POESESSID. Nimm sie von `pathofexile2.com`, nicht von einer anderen Path-of-Exile-Seite. Melde dich danach im Browser nicht ab: Das beendet die Sitzung, die du kopiert hast. |
| Eine Suche findet Gegenstände, aber jede Reise scheitert mit HTTP 400 "Invalid query" | Sieh mit **Speicher (User-Mode)** nach, ob die Gruppe der Suche die POESESSID eines anderen Kontos hat. Wenn ja, lösche sie in den **Gruppeneinstellungen**. Wenn nicht, prüfe, ob dein Charakter in der Liga der Suche ist und die gemeinsame POESESSID zu dem Konto gehört, das spielt. Siehe [Gruppen-POESESSID](#group-poesessid). |
| Ich muss immer wieder eine neue POESESSID eintragen | Die Handelsseite beendet Sitzungen selbst, oft nach Spielupdates. Eine feste Zeit gibt es nicht. Auch das Abmelden im Browser beendet sie, und ebenso, wenn du sie von www.pathofexile.com statt von `pathofexile2.com` kopierst. Mit der **Browser-Erweiterung** gibt es nichts zu kopieren. |
| "POESESSID refused", obwohl die Suche **Überwachung** anzeigt | Der Handel von Path of Exile 2 ist auf `pathofexile2.com` umgezogen: Ein Wert von www.pathofexile.com wird abgelehnt. Kopiere einen frischen von `pathofexile2.com` in das Hauptfeld (**Trade-Cookies** im Programm, das Konto in TradeNode) und in jede Gruppe, die eine eigene hat. Im Programm verwenden Käufe immer das Hauptfeld. |
| Suchen bleiben bei **Verbinde...** | Kopiere eine frische POESESSID. Hilft das nicht, siehe [Eine Suche bleibt bei Verbinde...](wiki_de#search-does-not-connect). |
| Der Schlüssel einer Gruppe ist rot | Die Handelsseite hat die POESESSID dieser Gruppe abgelehnt. Kopiere eine frische für das Konto, das diese Gruppe verwendet, füge sie in den **Gruppeneinstellungen** ein und starte dann die Gruppe. Siehe [Gruppen-POESESSID](#group-poesessid). |
| Der integrierte Handel zeigt 403 oder eine Browserprüfung | Öffne die Seite im gewählten Browser, schließe die Prüfung ab und erneuere die Cookies. |
| Cookies sind eingetragen, aber der Handel startet nicht | Prüfe die [Handelseinrichtung](wiki_de#trade) und den Kontostatus. Cookies melden deinen Charakter nicht im Spiel an. |

[Zurück zum Benutzerhandbuch](wiki_de) · [Trade Bridge](Trade-Bridge-DE) · [Weitere Hilfe](wiki_de#help)
