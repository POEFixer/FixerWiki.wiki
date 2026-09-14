# Handels-Cookies

[Alle Sprachen](Home) · [Benutzerhandbuch](wiki_de) · [Handel einrichten](wiki_de#trade)

Mit Cookies kann POEFixer deine Anmeldung auf der Handelsseite verwenden. Kopiere sie von demselben Spielkonto, mit dem du handeln möchtest. Halte ihre Werte geheim.

[Einrichtung wählen](#setup) · [Cookies kopieren](#copy) · [Koreanischer Realm](#korean-realm) · [Hilfe](#help)

<a id="browser-selection"></a>
<a id="setup"></a>

## Einrichtung wählen

| Deine Einrichtung | Was du eingibst |
|---|---|
| **Browser-Erweiterung** | Kein Kopieren nötig. Melde dich im Browser auf der Handelsseite an. Siehe [Trade Bridge](Trade-Bridge-DE). |
| **Integriert (tls-client)** | **POESESSID** und **cf_clearance** unter **Konfiguration → Handel → Trade-Cookies**. |
| **Remote-TLS-Agent** | **POESESSID** auf derselben Seite. Dieser Modus benötigt kein **cf_clearance**. |
| **TradeNode** | **POESESSID** für dieses Konto im Bereich **Trade** des Webpanels. Siehe [TradeNode einrichten](wiki_de#tradenode). |

<a id="how-to-get-them"></a>
<a id="copy"></a>

## Cookies kopieren und eingeben

1. Stoppe den aktiven Handel, bevor du Cookies im Desktopprogramm änderst.
2. Wähle für die eingebaute Datenquelle **Google Chrome** oder **Firefox** unter **Browser**. Kopiere die Cookies aus genau diesem Browser auf diesem PC.
3. Öffne die offizielle Path-of-Exile-Handelsseite im Browser, melde dich an und schließe eventuelle Browserprüfungen ab.
4. Drücke **F12**. Öffne in Chrome **Application → Cookies**, in Firefox **Storage → Cookies**. Wähle die Domain der Handelsseite.
5. Suche **POESESSID**, markiere ihren **Value** und kopiere ihn. Füge den Wert in das Feld **POESESSID** von POEFixer ein. Kopiere nur den Wert, ohne Cookie-Namen.
6. Wiederhole dies für die eingebaute Datenquelle mit **cf_clearance**.
7. Klicke außerhalb des Felds. Änderungen werden automatisch gespeichert. Mit dem Augensymbol prüfst du die Eingabe.

Das Cookie-Formular im Desktopprogramm hat keine Schaltfläche **Save** oder **Check cookies**. Meldet es, dass eine Änderung wegen laufenden Handels nicht gespeichert wurde, stoppe den Handel und warte auf die Speicherbestätigung.

<a id="korean-realm"></a>

## Koreanischer Realm

Verwende für die eingebaute Datenquelle **Full Cookie (Korean realm)**, wenn die koreanische Handelsseite POESESSID allein ablehnt. Öffne in den Browser-Entwicklertools **Network**, wähle eine Anfrage an die koreanische Handelsseite und kopiere **Request Headers → Cookie** in dieses Feld. Hier gehört der vollständige Headerwert hinein.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>

## Hilfe

| Problem | Lösung |
|---|---|
| Der Bereich Trade Cookies fehlt | Prüfe die Datenquelle. Der Modus Browser extension blendet ihn aus, weil du dich über den Browser anmeldest. |
| Die Handelsseite lehnt die Sitzung ab oder zeigt **401** | Melde dich erneut mit dem richtigen Konto an und kopiere eine neue POESESSID. |
| Eingebauter Handel zeigt **403** oder eine Browserprüfung | Öffne die Seite im gewählten Browser, schließe die Prüfung ab und aktualisiere die Cookies. |
| Cookies sind eingetragen, aber der Handel startet nicht | Prüfe die [Handelseinrichtung](wiki_de#trade) und den Kontostatus. Cookies melden deinen Charakter nicht im Spiel an. |

[Zurück zum Benutzerhandbuch](wiki_de) · [Trade Bridge](Trade-Bridge-DE) · [Weitere Hilfe](wiki_de#help)