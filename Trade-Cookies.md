# Trade Cookies

[All languages](Home) · [User guide](wiki_en) · [Trade setup](wiki_en#trade)

Cookies let POEFixer use your trade-site login. Copy them from the same game account you will trade on. Keep their values private.

[Choose your setup](#setup) · [Copy cookies](#copy) · [Group POESESSID](#group-poesessid) · [Korean realm](#korean-realm) · [Help](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## Choose your setup

| Your setup | What to enter |
|---|---|
| **Browser extension** | No copying needed. Sign in to the trade site in your browser. See [Trade Bridge](Trade-Bridge). |
| **Built-in (tls-client)** | **POESESSID**, under **Configuration → Trade → Trade Cookies**. **Additional cookies** is optional. |
| **Remote TLS agent** | **POESESSID** on the same page. The agent uses only POESESSID. |
| **TradeNode** | **POESESSID** for that account in the web panel's **Trade** section. See [TradeNode setup](wiki_en#tradenode). |

Search groups can also have their own POESESSID in the **Built-in (tls-client)** and **Remote TLS agent** setups and on TradeNode. See [Group POESESSID](#group-poesessid).

<a id="how-to-get-them"></a>
<a id="copy"></a>
## Copy and enter cookies

1. Stop active trading before changing the desktop's cookies.
2. For the built-in data source, select **Google Chrome** or **Firefox** in **Browser**. Copy cookies from that same browser on this PC.
3. Open the official Path of Exile trade site in the browser, sign in, and complete any browser check.
4. Press **F12**. In Chrome, open **Application → Cookies**. In Firefox, open **Storage → Cookies**. Select the trade site's domain.
5. Find **POESESSID**, select its **Value**, and copy it. Paste the value into POEFixer's **POESESSID** field. Copy only the value, without the cookie name.
6. If you need other cookies, check **Additional cookies** and enter them in the field that appears, for example `name=value; name2=value2`. You can include `cf_clearance` here if needed.
7. Click outside the field. Changes save automatically. Use the eye button to check what you entered.

There is no **Save** or **Check cookies** button in the desktop cookie form. If it says a change has not been saved because trading is active, stop trading and wait for the saved confirmation.

Leave **Additional cookies** unchecked for normal use: POESESSID is required, and extra cookies are optional. Unchecking keeps the saved text but stops using it. If pasted cookies contain a different POESESSID, the main **POESESSID** field takes priority. Extra cookies apply to the application's common session; groups with their own POESESSID keep their own sessions. In **Remote TLS agent** mode, extra cookies apply only to requests the application sends itself; the agent uses only POESESSID.

<a id="group-poesessid"></a>
## Group POESESSID

A search group can use its own POESESSID, for example one trade account per group. This works with **Built-in (tls-client)** and **Remote TLS agent**, and on TradeNode. The **Browser extension** does not use it: it always uses the session of the browser it runs in.

1. Copy the POESESSID of the account you want for that group, as in [Copy and enter cookies](#copy).
2. In **Trade Links**, press the group's sliders button (**Group settings**) and paste the value into **POESESSID**. Click outside the field; it saves by itself. The eye button shows the value; the eraser (**Clear**) clears it.
3. A key appears in the group's header.

- The group's live searches and listing fetches use its own POESESSID. Purchases always use the common POESESSID from **Trade Cookies**, which stays required.
- Groups without their own POESESSID use the common one. At most 10 groups can have their own.
- When you change it, the group's running searches reconnect with the new value by themselves, after a purchase in progress finishes. Moving a running search into a group with a different POESESSID reconnects it the same way.
- If the trade site refuses a group's own POESESSID, only the searches using it stop (every group with that POESESSID), their group's key turns red and POEFixer shows a message. A group whose POESESSID is the same as the common one counts as the common one. With **Trading stopped** turned on in **Configuration → Notifications**, the message also reaches Discord or Telegram. Copy a fresh POESESSID, paste it in **Group settings**, then start the group again.
- For the Korean realm, while **Additional cookies** is checked and filled in, every search uses the common cookies and the group field is disabled.
- On TradeNode, the gear on a group (**Group settings**) has the same field, **POESESSID for this group**. A grey key in the group's header means the group has its own POESESSID; a red key means the trade site refused it and that group's searches were stopped. The panel's **Notifications** section can tell you about it in Discord, Telegram or a pop-up (**Group POESESSID refused**).

<a id="korean-realm"></a>
## Korean realm

For the built-in data source, check **Additional cookies** if the Korean trade site rejects POESESSID alone. In your browser's developer tools, open **Network**, select a request to the Korean trade site, and copy the full **Request Headers → Cookie** value into the field that appears. If you also fill in the main **POESESSID** field, its value takes priority.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## Help

| Problem | What to do |
|---|---|
| Trade Cookies section is missing | Check the data source. Browser extension mode hides it because you sign in through the browser. |
| Trade site rejects the session or shows **401** | Sign in again with the correct account and copy a fresh POESESSID. |
| A group's key is red | The trade site refused that group's POESESSID. Copy a fresh one for the account that group uses and paste it in **Group settings**, then start the group. See [Group POESESSID](#group-poesessid). |
| Built-in trading shows **403** or a browser check | Open the site in the selected browser, complete the check, and refresh the cookies. |
| Cookies are entered, but trading cannot start | Check the [trade setup](wiki_en#trade) and account status. Cookies do not sign your character into the game. |

[Back to user guide](wiki_en) · [Trade Bridge](Trade-Bridge) · [More help](wiki_en#help)
