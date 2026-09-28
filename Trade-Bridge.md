# Trade Bridge (Browser Extension)

[All languages](Home) · [User guide](wiki_en) · [Trade setup](wiki_en#trade)

The free Trade Bridge extension uses your browser's trade-site login to find items and contact sellers. POEFixer handles purchases. Keep POEFixer and the browser running on the same computer.

You manage searches, buying settings, and logs in POEFixer. You do not need to copy cookies for **Browser extension** mode. Your license must include the trading features you use.

[Install](#install) · [Connect](#connect) · [Buy items](#use) · [Remote agent](#remote-agent) · [Help](#help)

<a id="1-how-it-works"></a>
<a id="2-install-the-extension"></a>
<a id="install"></a>
## Install the extension

Choose the instructions for your browser. The extension is included with POEFixer.

<a id="chrome--edge"></a>
<a id="chrome-edge"></a>
### Chrome or Edge

1. In POEFixer, open **Configuration → Trade** and choose **Browser extension** under **Trade data source**.
2. Click **Assisted install…**. It prepares both extension folders and opens this guide.
3. In the success message, under **Chrome / Edge**, click **Copy** next to the displayed folder path. Use that folder for Chrome or Edge.
4. Open `chrome://extensions` in Chrome or `edge://extensions` in Edge.
5. Turn on **Developer mode**.
6. Click **Load unpacked**. Paste the copied folder path and select that folder.

For manual installation, unzip `Resources\extension\poefixer-extension-chrome.zip` from your POEFixer folder. At step 5, select the extracted folder containing `manifest.json`.

After a POEFixer update, click **Assisted install…** again to stage fresh folders, then open the browser's extension page and click **Reload** on Trade Bridge. If you installed from a ZIP, extract the new copy first.

<a id="firefox"></a>
### Firefox

For manual installation, unzip `Resources\extension\poefixer-extension-firefox.zip` from your POEFixer folder.

1. In POEFixer, open **Configuration → Trade** and choose **Browser extension** under **Trade data source**.
2. Click **Assisted install…**. It prepares both extension folders and opens this guide.
3. In the success message, under **Firefox**, click **Copy** next to the displayed folder path.
4. Open `about:debugging#/runtime/this-firefox` in Firefox.
5. Click **Load Temporary Add-on…** and select `manifest.json` in the copied Firefox folder.
6. Repeat after restarting Firefox; temporary add-ons do not remain installed.

A permanent Firefox installation requires a Mozilla-signed add-on. The bundled ZIP uses the temporary installation steps above.

After a POEFixer update, click **Assisted install…** again, copy the new **Firefox** path, select its `manifest.json`, and then click **Reload** for Trade Bridge. Repeat after restarting Firefox.
<a id="then-connect"></a>
<a id="connect"></a>
## Connect to POEFixer

1. Keep **Configuration → Trade → Trade data source** set to **Browser extension**.
2. Note the **Port**. The default is **47362**. If the bridge is stopped, click **Start bridge**.
3. Open the extension popup in your browser. Enter the same **Port** and click **Save**.
4. Check that the popup says **Host: connected**.
5. Sign in to the official trade site in that browser with the account you will trade on.

For **Memory** or **WGC**, keep the game running. For [Packages](wiki_en#packages), sign in through POEFixer; the game client can stay closed.

<a id="3-use-it"></a>
<a id="use"></a>
## Find and buy items

1. Create a search on the official trade site for the correct game and league. Set a price you are willing to pay, then copy the search URL.
2. Open **Trade Links** in POEFixer and click **+** above the searches. Paste the address, enter a name and press **Track URL**.
3. Check the link's currency filters and your [spend limits](wiki_en#spend-limit).
4. Press the link's **Play** button to start buying matching new listings. Press **Stop** to stop that search.

The extension opens a pinned background tab for each active search. Keep those tabs open and stay signed in. You do not need to start Live Search manually in the browser. Check the search's status in POEFixer to see when it is ready.

If the trade site shows a browser check in one of those pinned tabs, POEFixer sets that search's status to **Cloudflare**, shows a notification, and the extension icon shows **!**. Open that pinned tab in your browser and complete the check; the search then connects by itself.

To buy existing listings, stop live searches and click the link's **shopping cart**. Choose an item count or **Buy ALL Listed**. Manual Buy and live searches cannot run together. Review the results in **Trade Logs**.

<a id="packages-multi-item-seller-batches"></a>
Keep buying options in **Configuration → Trade**. The same [Auto-Stash](wiki_en#auto-stash) settings apply. In Packages mode, several matching items from one seller may be bought during one visit. Check any **Unknown** result before trying to buy that item again.

<a id="remote-agent"></a>
## Optional: Remote TLS agent

This is a separate data source for users with their own Linux host. POEFixer must remain running on your PC. For trading while your PC is off, see [TradeNode](wiki_en#tradenode).

1. Choose **Remote TLS agent** in **Configuration → Trade**. Follow the installer instructions displayed there on your Linux host.
2. Under **Remote TLS agents**, enter the host in **Agent address**. Use `host` or `host:port`; the default port is **47362**. That port must be reachable through the host and hosting provider's firewalls.
3. Press **Generate**, copy the **Pairing code**, and paste that complete code into the installer's pairing prompt.
4. Enter your **POESESSID** under **Trade Cookies** on the same page. See [Trade Cookies](Trade-Cookies).
5. Click **Start bridge** and wait for **Agent connected**.

<a id="several-agents"></a>
### Several agents

POEFixer can use several agents, one per Linux host. Press **Add agent**, then give the new agent its own address and pairing code as in steps 2 and 3. Each search group picks its agent under **Agent** in its **Group settings**; ungrouped searches and groups without a choice run on the **Default agent**.

- A search runs on one agent only. If the same search is in two groups with different agents, the second copy shows **Duplicate search** and does not run.
- When several agents find an item at the same moment, POEFixer buys from the first one; the others wait until that purchase ends.
- If an agent is offline, its searches show **Agent unavailable**. They are not moved to another agent.

A changed address or pairing key applies by itself: only that agent reconnects. A new pairing key also needs to be entered on the host with `pfx pair`. When POEFixer says an agent is outdated, run `sudo pfx update` on that host. One agent serves one POEFixer instance at a time. The Remote TLS agent does not support the Korean realm.

<a id="5-troubleshooting"></a>
<a id="help"></a>
## Help

| What you see | What to do |
|---|---|
| **Host: disconnected** | Keep POEFixer open, start the bridge, and match the Port in the app and popup. |
| Extension connected, but buying is unavailable | Check your account/game state and the message in POEFixer. For Packages, finish sign-in and character selection. |
| A search does not become ready | Open its pinned tab and check that the trade site is signed in. Complete any browser check. |
| Status **Cloudflare** | Open that search's pinned tab in your browser and complete the check. The search then connects by itself. |
| Browser extension is outdated | Update POEFixer, then reload the extension. |
| Port is already in use | Choose another Port in POEFixer and the popup, then restart the bridge. |
| Agent cannot connect | Check its address, service, and both firewalls. If pairing is refused, enter a fresh pairing code on the host. |

[Back to user guide](wiki_en) · [Trade Cookies](Trade-Cookies) · [More help](wiki_en#help)
