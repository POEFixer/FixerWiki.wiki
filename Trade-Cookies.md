# Trade Cookies

[All languages](Home) · [User guide](wiki_en) · [Trade setup](wiki_en#trade)

Cookies let POEFixer use your trade-site login. Copy them from the same game account you will trade on. Keep their values private.

[Choose your setup](#setup) · [Copy cookies](#copy) · [Korean realm](#korean-realm) · [Help](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## Choose your setup

| Your setup | What to enter |
|---|---|
| **Browser extension** | No copying needed. Sign in to the trade site in your browser. See [Trade Bridge](Trade-Bridge). |
| **Built-in (tls-client)** | **POESESSID** and **cf_clearance**, under **Configuration → Trade → Trade Cookies**. |
| **Remote TLS agent** | **POESESSID** on the same page. This mode does not need **cf_clearance**. |
| **TradeNode** | **POESESSID** for that account in the web panel's **Trade** section. See [TradeNode setup](wiki_en#tradenode). |

<a id="how-to-get-them"></a>
<a id="copy"></a>
## Copy and enter cookies

1. Stop active trading before changing the desktop's cookies.
2. For the built-in data source, select **Google Chrome** or **Firefox** in **Browser**. Copy cookies from that same browser on this PC.
3. Open the official Path of Exile trade site in the browser, sign in, and complete any browser check.
4. Press **F12**. In Chrome, open **Application → Cookies**. In Firefox, open **Storage → Cookies**. Select the trade site's domain.
5. Find **POESESSID**, select its **Value**, and copy it. Paste the value into POEFixer's **POESESSID** field. Copy only the value, without the cookie name.
6. For the built-in data source, repeat for **cf_clearance**.
7. Click outside the field. Changes save automatically. Use the eye button to check what you entered.

There is no **Save** or **Check cookies** button in the desktop cookie form. If it says a change has not been saved because trading is active, stop trading and wait for the saved confirmation.

<a id="korean-realm"></a>
## Korean realm

For the built-in data source, use **Full Cookie (Korean realm)** if the Korean trade site rejects POESESSID alone. In your browser's developer tools, open **Network**, select a request to the Korean trade site, and copy **Request Headers → Cookie** into that field. This field takes the full header value.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## Help

| Problem | What to do |
|---|---|
| Trade Cookies section is missing | Check the data source. Browser extension mode hides it because you sign in through the browser. |
| Trade site rejects the session or shows **401** | Sign in again with the correct account and copy a fresh POESESSID. |
| Built-in trading shows **403** or a browser check | Open the site in the selected browser, complete the check, and refresh the cookies. |
| Cookies are entered, but trading cannot start | Check the [trade setup](wiki_en#trade) and account status. Cookies do not sign your character into the game. |

[Back to user guide](wiki_en) · [Trade Bridge](Trade-Bridge) · [More help](wiki_en#help)
