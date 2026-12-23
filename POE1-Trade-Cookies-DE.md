# Handels-Cookies für POE1Fixer

Diese Seite gilt für POE1Fixer, das Programm für Path of Exile 1. Für Path of Exile 2 lies [Handels-Cookies für POE2Fixer](Trade-Cookies-DE): Das Formular und die Handelsseite sind dort anders.

[Alle Sprachen](Home) · [POE1Fixer-Anleitung](POE1Fixer-DE) · [Trade Bridge für POE1Fixer](POE1-Trade-Bridge-DE)

Mit Cookies nutzt POE1Fixer deine Anmeldung auf der Handelsseite. Behandle sie wie ein Passwort: Schicke sie nie an jemanden, auch nicht an den Support.

[Brauche ich sie](#when) · [Kopieren](#copy) · [Prüfen](#check) · [Koreanischer Realm](#korean-realm) · [Hilfe](#help)

<a id="when"></a>
## Brauche ich Cookies?

| **Handel → Einstellungen → Quelle** | Cookies |
|---|---|
| **Browser-Erweiterung** (Voreinstellung) | Keine. Der Bereich ist ausgeblendet. Melde dich im Browser auf der Handelsseite an. |
| **Integriert (tls-client)** | POESESSID |
| **Remote-TLS-Agent** | POESESSID |

<a id="copy"></a>
## POESESSID kopieren und eintragen

1. Stoppe deine Suchen. F12, das unten die Werkzeuge des Browsers öffnet, ist auch die Stopp-Taste von POE1Fixer.
2. Öffne in POE1Fixer **Handel → Einstellungen** und suche **Trade-Cookies**. Fehlt der Bereich, stelle die **Quelle** auf **Integriert (tls-client)**.
3. Wähle unter **Browser** Google Chrome oder Firefox: den Browser, aus dem du kopierst.
4. Öffne in diesem Browser `https://www.pathofexile.com/trade` und melde dich mit dem Konto an, auf dem du spielst.
5. Drücke F12. In Chrome öffne "Application" (deutsch: "Anwendung"), dann "Cookies". In Firefox öffne "Storage" (deutsch: "Web-Speicher"), dann "Cookies". Wähle `pathofexile.com`.
6. Suche `POESESSID` und kopiere ihren Wert, ohne den Namen.
7. Füge ihn bei **POESESSID (erforderlich)** ein. **Wert anzeigen** zeigt, was du eingetragen hast.
8. Klicke auf **Speichern**.

**cf_clearance (optional, nicht erforderlich)** brauchst du nur, wenn die Seite immer wieder mit einer Browserprüfung antwortet. Es funktioniert nur zusammen mit dem Browser, aus dem es stammt, wähle also diesen Browser unter **Browser**. Bei **Remote-TLS-Agent** wird das Feld nicht angezeigt: Dort wird es nicht gebraucht.

**Verwendete Identität** ist nur eine Information. Du kannst sie nicht ändern.

Um die Cookies zu entfernen, leere die Felder und klicke auf **Speichern**. Melde dich danach nicht auf der Handelsseite ab: Dadurch wird die POESESSID ungültig. Den Browser zu schließen ist unbedenklich.

Die Cookies werden nur für diesen PC und dieses Windows-Konto gespeichert. Auf einem anderen PC trägst du sie neu ein.

<a id="check"></a>
## Cookies prüfen

Klicke auf **Cookies prüfen**. Das speichert die Felder und fragt die Handelsseite.

| Antwort | Was sie bedeutet |
|---|---|
| "POETOKEN received — cookies are valid" | Alles in Ordnung |
| "Session confirmed" | Alles in Ordnung (koreanischer Realm) |
| "POETOKEN not received" | Du kannst weitermachen. Funktioniert der Handel nicht, kopiere frische Cookies. |
| "Session is invalid or expired" | Melde dich noch einmal auf der Handelsseite an und kopiere eine frische POESESSID |
| "Enter POESESSID first." | Das Feld ist leer |

<a id="korean-realm"></a>
## Koreanischer Realm

Das betrifft nur Konten des koreanischen Realms. Versuche es zuerst nur mit der POESESSID. Antwortet die Live-Suche mit 401:

1. Öffne `https://poe.kakaogames.com/trade` im Browser und melde dich an.
2. Drücke F12, öffne "Network" (Netzwerk) und wähle eine beliebige Anfrage an diese Seite.
3. Kopiere unter "Request Headers" den gesamten Wert von "Cookie".
4. Füge ihn bei **Full Cookie (Korean realm)** ein und klicke auf **Speichern**.

Bei allen anderen Realms lass dieses Feld leer.

<a id="help"></a>
## Hilfe

| Problem | Was zu tun ist |
|---|---|
| Es gibt keinen Bereich **Trade-Cookies** | Die **Quelle** ist **Browser-Erweiterung**. Sie braucht keine Cookies. |
| "Session cookie required" | Trage die POESESSID ein und klicke auf **Speichern** |
| Eine Suche bleibt bei **Verbinde...** oder stoppt mit abgelaufener Sitzung | Melde dich noch einmal auf der Handelsseite an und kopiere eine frische POESESSID. Eine Abmeldung oder eine neue Anmeldung kann die alte Sitzung beenden. |
| HTTP 403 | Bestehe die Browserprüfung der Seite im gewählten Browser und kopiere dann frische Werte, **cf_clearance (optional, nicht erforderlich)** eingeschlossen |
| "Wrong account" | Die Cookies gehören zu einem anderen Konto als das Spiel. Kopiere sie vom richtigen. |
| Die Cookies sind in Ordnung, aber es wird nichts gekauft | Siehe [Es wird nichts gekauft](POE1Fixer-DE#nothing-is-bought) |
| Du hast deine POESESSID an jemanden geschickt | Melde dich sofort auf der Handelsseite ab, melde dich neu an und trage den neuen Wert ein |

[Zurück zur POE1Fixer-Anleitung](POE1Fixer-DE) · [Trade Bridge für POE1Fixer](POE1-Trade-Bridge-DE)
