# Trade Cookies

This page is for POE2Fixer, the Path of Exile 2 program, and for TradeNode. For Path of Exile 1, read [Trade cookies for POE1Fixer](POE1-Trade-Cookies).

[All languages](Home) · [User guide](wiki_en) · [Trade setup](wiki_en#trade) · [TradeNode](TradeNode)

Cookies let POEFixer use your trade-site login. Copy them from the same game account you will trade on. Keep their values private.

[Choose your setup](#setup) · [Copy cookies](#copy) · [Group POESESSID](#group-poesessid) · [Korean realm](#korean-realm) · [Help](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## Choose your setup
<!-- kb: Which trade setups need POESESSID: Browser extension none, Built-in, Remote TLS agent and TradeNode yes -->

| Your setup | What to enter |
|---|---|
| **Browser extension** | No copying needed. Sign in to the trade site in your browser. See [Trade Bridge](Trade-Bridge). |
| **Built-in (tls-client)** | **POESESSID**, under **Trade → Settings → Trade Cookies**. **Additional cookies** is optional. |
| **Remote TLS agent** | **POESESSID** on the same page. The agent uses only POESESSID. |
| TradeNode | **POESESSID** for that account in the web panel. See [POESESSID in TradeNode](TradeNode#tradenode-poesessid). |

Search groups can also have their own POESESSID in the **Built-in (tls-client)** and **Remote TLS agent** setups and on TradeNode. See [Group POESESSID](#group-poesessid).

<a id="how-to-get-them"></a>
<a id="copy"></a>
## Copy and enter cookies
<!-- kb: Copy POESESSID from Chrome or Firefox (F12) and paste it in Trade → Settings → Trade Cookies; Additional cookies -->

1. Stop active trading before changing the desktop's cookies.
2. For the built-in data source, select **Google Chrome** or **Firefox** in **Browser**. Copy cookies from that same browser on this PC.
3. Open the official [PoE 2 trade site](https://pathofexile2.com/trade) in the browser, sign in, and complete any browser check.
4. Press F12. In Chrome, open Application → Cookies. In Firefox, open Storage → Cookies. Select `pathofexile2.com`, not another Path of Exile site.
5. Find **POESESSID**, select its **Value**, and copy it. Paste the value into POEFixer's **POESESSID** field. Copy only the value, without the cookie name. You can also paste a whole Cookie line: the program takes the POESESSID out of it. A text without a complete POESESSID is refused, and the stored one stays.
6. If you need other cookies, check **Additional cookies** and enter them in the field that appears, for example `name=value; name2=value2`. You can include `cf_clearance` here if needed.
7. Click outside the field. Changes save automatically. Use the eye button to check what you entered.

The cookie form has no button to save or to check the cookies. If it says **Not saved yet: a trade operation is running. The change is applied as soon as it finishes.**, wait until the trade operation ends or stop trading.

Leave **Additional cookies** unchecked for normal use: POESESSID is required, and extra cookies are optional. Unchecking keeps the saved text but stops using it. If pasted cookies contain a different POESESSID, the main **POESESSID** field takes priority. Extra cookies apply to the application's common session; groups with their own POESESSID keep their own sessions. In **Remote TLS agent** mode, extra cookies apply only to requests the application sends itself; the agent uses only POESESSID.

<a id="group-poesessid"></a>
## Group POESESSID
<!-- kb: A search group with its own POESESSID: set, clear, what uses it, another account and "Invalid query" 400, the red key, limit of 10 groups -->

A search group can use its own POESESSID, for example one trade account per group. This works with **Built-in (tls-client)** and **Remote TLS agent**, and on TradeNode. The **Browser extension** does not use it: it always uses the session of the browser it runs in.

1. Copy the POESESSID of the account you want for that group, as in [Copy and enter cookies](#copy).
2. In **Trade → Links**, press the group's sliders button (**Group settings**) and paste the value into **POESESSID**. Click outside the field; it saves by itself. The eye button shows the value; the eraser (**Clear**) clears it.
3. A key appears in the group's header.

- The group's live searches and listing fetches use its own POESESSID. Purchases always use the common POESESSID from **Trade Cookies**, which stays required.
- With **Memory (User-Mode)**, the group's POESESSID has to be of the account that buys. The group finds the items with its own POESESSID, but the trip to the seller uses the common one. If the group has another account, the trade site refuses the trip with HTTP 400 "Invalid query", and POEFixer stops all trading. Clear the group's POESESSID, so that one account searches and buys. Searching with one account and buying with another works with **Packages (Packet Snipe)**: there the trip goes through the game.
- Groups without their own POESESSID use the common one. At most 10 groups can have their own.
- When you change it, the group's running searches reconnect with the new value by themselves, after a purchase in progress finishes. Moving a running search into a group with a different POESESSID reconnects it the same way.
- If the trade site refuses a group's own POESESSID, only the searches using it stop (every group with that POESESSID), their group's key turns red and POEFixer shows a message. A group whose POESESSID is the same as the common one counts as the common one. With **Trading stopped** turned on in **Configuration → Notifications**, the message also reaches Discord or Telegram. Copy a fresh POESESSID, paste it in **Group settings**, then start the group again.
- For the Korean realm, while **Additional cookies** is checked and filled in, every search uses the common cookies and the group field is disabled.
- On TradeNode, the gear on a group (**Group settings**) has the same field, **POESESSID for this group**. A grey key in the group's header means the group has its own POESESSID; a red key means the trade site refused it and that group's searches were stopped. The panel's **Notifications** section can tell you about it in Discord, Telegram or a pop-up (**A POESESSID was refused**).

<a id="korean-realm"></a>
## Korean realm
<!-- kb: Korean trade site: Additional cookies with the full Cookie header when POESESSID alone is rejected -->

For the built-in data source, check **Additional cookies** if the Korean trade site rejects POESESSID alone. In your browser's developer tools, open Network, select a request to the Korean trade site, and copy the full value of Request Headers → Cookie into the field that appears. If you also fill in the main **POESESSID** field, its value takes priority.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## Help
<!-- kb: POESESSID refused or needed again and again, 401, 403, section missing, red group key, cookies entered but trading does not start -->

| Problem | What to do |
|---|---|
| Trade Cookies section is missing | Check the data source. Browser extension mode hides it because you sign in through the browser. |
| Trade site rejects the session or shows 401 | Sign in again with the correct account and copy a fresh POESESSID. Take it from `pathofexile2.com`, not from another Path of Exile site. Do not sign out in the browser afterwards: that ends the session you copied. |
| A search finds items, but every trip fails with HTTP 400 "Invalid query" | With **Memory (User-Mode)**, look whether the search's group has the POESESSID of another account. If so, clear it in **Group settings**. If not, check that your character is in the league of the search and that the common POESESSID is of the account that plays. See [Group POESESSID](#group-poesessid). |
| I have to enter a new POESESSID again and again | The trade site ends sessions itself, often after game updates. There is no fixed time. Signing out in the browser ends it too, and so does copying it from www.pathofexile.com instead of `pathofexile2.com`. With **Browser extension** there is nothing to copy. |
| "POESESSID refused" although the search shows **Monitoring** | The trade of Path of Exile 2 moved to `pathofexile2.com`: a value from www.pathofexile.com is refused. Copy a fresh one from `pathofexile2.com` into the main field (**Trade Cookies** in the program, the account on TradeNode) and into every group that has its own. In the program purchases always use the main field. |
| Searches stay at **Linking...** | Copy a fresh POESESSID. If that does not help, see [A search stays at Linking](wiki_en#search-does-not-connect). |
| A group's key is red | The trade site refused that group's POESESSID. Copy a fresh one for the account that group uses and paste it in **Group settings**, then start the group. See [Group POESESSID](#group-poesessid). |
| Built-in trading shows 403 or a browser check | Open the site in the selected browser, complete the check, and refresh the cookies. |
| Cookies are entered, but trading cannot start | Check the [trade setup](wiki_en#trade) and account status. Cookies do not sign your character into the game. |

[Back to user guide](wiki_en) · [Trade Bridge](Trade-Bridge) · [More help](wiki_en#help)
