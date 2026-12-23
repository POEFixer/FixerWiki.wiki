# Trade cookies for POE1Fixer

This page is for POE1Fixer, the program for Path of Exile 1. For Path of Exile 2 read [Trade Cookies for POE2Fixer](Trade-Cookies): the form and the trade site there are different.

[All languages](Home) · [POE1Fixer guide](POE1Fixer) · [Trade Bridge for POE1Fixer](POE1-Trade-Bridge)

Cookies let POE1Fixer use your sign-in on the trade site. Treat them like a password: never send them to anyone, not even to support.

[Do I need them](#when) · [Copy](#copy) · [Check](#check) · [Korean realm](#korean-realm) · [Help](#help)

<a id="when"></a>
## Do I need cookies?
<!-- kb: Which POE1Fixer data source needs POESESSID and which needs no cookies -->

| **Trade → Settings → Source** | Cookies |
|---|---|
| **Browser extension** (the default) | None. The section is hidden. Sign in to the trade site in the browser. |
| **Built-in (tls-client)** | POESESSID |
| **Remote TLS agent** | POESESSID |

<a id="copy"></a>
## Copy and enter POESESSID
<!-- kb: Get POESESSID from Chrome or Firefox and save it in POE1Fixer, step by step -->

1. Stop your searches. F12, which opens the browser's tools below, is also the stop key of POE1Fixer.
2. In POE1Fixer open **Trade → Settings** and find **Trade Cookies**. If it is missing, set **Source** to **Built-in (tls-client)**.
3. Under **Browser** choose Google Chrome or Firefox: the browser you copy from.
4. In that browser open `https://www.pathofexile.com/trade` and sign in with the account you play on.
5. Press F12. In Chrome open "Application", then "Cookies". In Firefox open "Storage", then "Cookies". Choose `pathofexile.com`.
6. Find `POESESSID` and copy its value, without the name.
7. Paste it into **POESESSID (required)**. **Show value** shows what you entered.
8. Press **Save**.

**cf_clearance (optional)** is only needed when the site keeps answering with a browser check. It works only together with the browser it came from, so choose that browser under **Browser**. With **Remote TLS agent** the field is not shown: it is not needed there.

**Identity in use** is only information. You cannot change it.

To remove the cookies, clear the fields and press **Save**. Do not sign out on the trade site afterwards: that makes the POESESSID invalid. Closing the browser is fine.

The cookies are saved for this PC and this Windows account only. On another PC enter them again.

<a id="check"></a>
## Check the cookies
<!-- kb: What each answer of the Check cookies button means -->

Press **Check cookies**. It saves the fields and asks the trade site.

| Answer | What it means |
|---|---|
| "POETOKEN received — cookies are valid" | Everything is fine |
| "Session confirmed" | Everything is fine (Korean realm) |
| "POETOKEN not received" | You can go on. If trading does not work, copy fresh cookies. |
| "Session is invalid or expired" | Sign in to the trade site again and copy a fresh POESESSID |
| "Enter POESESSID first." | The field is empty |

<a id="korean-realm"></a>
## Korean realm
<!-- kb: Full Cookie field for the Kakao realm in POE1Fixer when POESESSID alone gives 401 -->

This is only for accounts of the Korean realm. Try POESESSID alone first. If the live search answers 401:

1. Open `https://poe.kakaogames.com/trade` in the browser and sign in.
2. Press F12, open "Network" and choose any request to that site.
3. Under "Request Headers" copy the whole value of "Cookie".
4. Paste it into **Full Cookie (Korean realm)** and press **Save**.

For all other realms leave this field empty.

<a id="help"></a>
## Help
<!-- kb: POE1Fixer cookie problems: missing section, expired session, 403, wrong account -->

| Problem | What to do |
|---|---|
| There is no **Trade Cookies** section | **Source** is **Browser extension**. It needs no cookies. |
| "Session cookie required" | Enter POESESSID and press **Save** |
| A search stays on **Linking...**, or stops with an expired session | Sign in to the trade site again and copy a fresh POESESSID. A sign-out or a new sign-in can end the old session. |
| HTTP 403 | Pass the site's browser check in the chosen browser, then copy fresh values, **cf_clearance (optional)** included |
| "Wrong account" | The cookies belong to another account than the game. Copy them from the right one. |
| The cookies are fine, but nothing is bought | See [Nothing is bought](POE1Fixer#nothing-is-bought) |
| You sent your POESESSID to somebody | Sign out on the trade site at once, sign in again and enter the new value |

[Back to the POE1Fixer guide](POE1Fixer) · [Trade Bridge for POE1Fixer](POE1-Trade-Bridge)
