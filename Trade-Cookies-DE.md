# Handels-Cookies

[Alle Sprachen](Home) · [Benutzerhandbuch](wiki_de) · [Handel einrichten](wiki_de#trade)

Mit Cookies kann POEFixer deine Anmeldung auf der Handelsseite verwenden. Kopiere sie von demselben Spielkonto, mit dem du handeln möchtest. Halte ihre Werte geheim.

[Einrichtung wählen](#setup) · [Cookies kopieren](#copy) · [POESESSID einer Gruppe](#group-poesessid) · [Koreanischer Realm](#korean-realm) · [Hilfe](#help)

<a id="browser-selection"></a>
<a id="setup"></a>

## Einrichtung wählen

| Deine Einrichtung | Was du eingibst |
|---|---|
| **Browser-Erweiterung** | Kein Kopieren nötig. Melde dich im Browser auf der Handelsseite an. Siehe [Trade Bridge](Trade-Bridge-DE). |
| **Integriert (tls-client)** | **POESESSID** unter **Handel → Einstellungen → Trade-Cookies**. **Zusätzliche Cookies** ist optional. |
| **Remote-TLS-Agent** | **POESESSID** auf derselben Seite. Der Agent verwendet nur POESESSID. |
| **TradeNode** | **POESESSID** für dieses Konto im Bereich **Trade** des Webpanels. Siehe [TradeNode einrichten](wiki_de#tradenode). |

Suchgruppen können in den Einrichtungen **Integriert (tls-client)** und **Remote-TLS-Agent** sowie bei TradeNode auch eine eigene POESESSID haben. Siehe [POESESSID einer Gruppe](#group-poesessid).

<a id="how-to-get-them"></a>
<a id="copy"></a>

## Cookies kopieren und eingeben

1. Stoppe den aktiven Handel, bevor du Cookies in der Desktopanwendung änderst.
2. Wähle für die eingebaute Datenquelle **Google Chrome** oder **Firefox** unter **Browser**. Kopiere die Cookies aus genau diesem Browser auf diesem PC.
3. Öffne die offizielle Path-of-Exile-Handelsseite im Browser, melde dich an und schließe eventuelle Browserprüfungen ab.
4. Drücke **F12**. Öffne in Chrome **Application → Cookies**, in Firefox **Storage → Cookies**. Wähle die Domain der Handelsseite.
5. Suche **POESESSID**, markiere ihren **Value** und kopiere ihn. Füge den Wert in das Feld **POESESSID** von POEFixer ein. Kopiere nur den Wert, ohne Cookie-Namen.
6. Aktiviere bei Bedarf **Zusätzliche Cookies** und gib die Cookies im angezeigten Feld ein, zum Beispiel `name=value; name2=value2`. Bei Bedarf kannst du hier auch `cf_clearance` eintragen.
7. Klicke außerhalb des Felds. Änderungen werden automatisch gespeichert. Mit dem Augensymbol prüfst du die Eingabe.

Das Cookie-Formular in der Desktopanwendung hat keine Schaltfläche **Save** oder **Check cookies**. Meldet es, dass eine Änderung wegen laufenden Handels nicht gespeichert wurde, stoppe den Handel und warte auf die Speicherbestätigung.

Lass **Zusätzliche Cookies** normalerweise ausgeschaltet: POESESSID ist erforderlich, weitere Cookies sind optional. Beim Ausschalten bleibt der Text gespeichert, wird aber nicht verwendet. Enthalten eingefügte Cookies eine andere POESESSID, hat das Hauptfeld **POESESSID** Vorrang. Zusätzliche Cookies gelten für die gemeinsame Sitzung der Anwendung; Gruppen mit eigener POESESSID behalten ihre eigenen Sitzungen. Im Modus **Remote-TLS-Agent** gelten zusätzliche Cookies nur für Anfragen der Anwendung selbst; der Agent verwendet nur POESESSID.

<a id="group-poesessid"></a>

## POESESSID einer Gruppe

Eine Suchgruppe kann ihre eigene POESESSID verwenden, zum Beispiel ein eigenes Handelskonto pro Gruppe. Das funktioniert mit **Integriert (tls-client)** und **Remote-TLS-Agent** sowie bei TradeNode. Die **Browser-Erweiterung** verwendet sie nicht: Sie arbeitet immer mit der Sitzung des Browsers, in dem sie läuft.

1. Kopiere die POESESSID des Kontos, das diese Gruppe verwenden soll, wie unter [Cookies kopieren und eingeben](#copy) beschrieben.
2. Klicke in **Handel → Links** auf die Schieberegler-Schaltfläche der Gruppe (**Gruppeneinstellungen**) und füge den Wert in **POESESSID** ein. Klicke außerhalb des Felds; der Wert wird von selbst gespeichert. Das Augensymbol zeigt den Wert, der Radiergummi (**Leeren**) löscht ihn.
3. In der Kopfzeile der Gruppe erscheint ein Schlüssel.

- Live-Suchen und Angebotsabrufe der Gruppe verwenden ihre eigene POESESSID. Käufe verwenden immer die gemeinsame POESESSID aus **Trade-Cookies**, die deshalb weiterhin nötig ist.
- Gruppen ohne eigene POESESSID verwenden die gemeinsame. Höchstens 10 Gruppen können eine eigene haben.
- Wenn du sie änderst, verbinden sich die laufenden Suchen der Gruppe von selbst mit dem neuen Wert neu, sobald ein laufender Kauf abgeschlossen ist. Eine laufende Suche, die du in eine Gruppe mit einer anderen POESESSID verschiebst, verbindet sich ebenso neu.
- Lehnt die Handelsseite die eigene POESESSID einer Gruppe ab, stoppen nur die Suchen, die sie verwenden (in jeder Gruppe mit dieser POESESSID), der Schlüssel ihrer Gruppe wird rot und POEFixer zeigt eine Meldung. Eine Gruppe, deren POESESSID mit der gemeinsamen übereinstimmt, zählt als die gemeinsame. Ist **Handel gestoppt** unter **Konfiguration → Benachrichtigungen** eingeschaltet, geht die Meldung auch an Discord oder Telegram. Kopiere eine frische POESESSID, füge sie in den **Gruppeneinstellungen** ein und starte die Gruppe dann erneut.
- Im koreanischen Realm verwenden alle Suchen die gemeinsamen Cookies und das Gruppenfeld ist deaktiviert, solange **Zusätzliche Cookies** aktiviert und ausgefüllt ist.
- Bei TradeNode hat das Zahnrad einer Gruppe (**Group settings**) dasselbe Feld, **POESESSID for this group**. Ein grauer Schlüssel in der Kopfzeile der Gruppe bedeutet, dass die Gruppe eine eigene POESESSID hat; ein roter, dass die Handelsseite sie abgelehnt hat und die Suchen dieser Gruppe gestoppt wurden. Der Bereich **Notifications** des Panels kann dich darüber per Discord, Telegram oder Pop-up informieren (**Group POESESSID refused**).

<a id="korean-realm"></a>

## Koreanischer Realm

Aktiviere bei der eingebauten Datenquelle **Zusätzliche Cookies**, wenn die koreanische Handelsseite POESESSID allein ablehnt. Öffne in den Browser-Entwicklertools **Network**, wähle eine Anfrage an die koreanische Handelsseite und kopiere den vollständigen Wert von **Request Headers → Cookie** in das angezeigte Feld. Wenn du auch das Hauptfeld **POESESSID** ausfüllst, hat dessen Wert Vorrang.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>

## Hilfe

| Problem | Lösung |
|---|---|
| Der Bereich Trade Cookies fehlt | Prüfe die Datenquelle. Der Modus Browser extension blendet ihn aus, weil du dich über den Browser anmeldest. |
| Die Handelsseite lehnt die Sitzung ab oder zeigt **401** | Melde dich erneut mit dem richtigen Konto an und kopiere eine neue POESESSID. |
| Der Schlüssel einer Gruppe ist rot | Die Handelsseite hat die POESESSID dieser Gruppe abgelehnt. Kopiere eine frische für das Konto, das diese Gruppe verwendet, füge sie in den **Gruppeneinstellungen** ein und starte die Gruppe. Siehe [POESESSID einer Gruppe](#group-poesessid). |
| Eingebauter Handel zeigt **403** oder eine Browserprüfung | Öffne die Seite im gewählten Browser, schließe die Prüfung ab und aktualisiere die Cookies. |
| Cookies sind eingetragen, aber der Handel startet nicht | Prüfe die [Handelseinrichtung](wiki_de#trade) und den Kontostatus. Cookies melden deinen Charakter nicht im Spiel an. |

[Zurück zum Benutzerhandbuch](wiki_de) · [Trade Bridge](Trade-Bridge-DE) · [Weitere Hilfe](wiki_de#help)