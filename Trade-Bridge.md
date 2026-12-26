# Trade Bridge (Browser Extension)

This page is for POE2Fixer, the Path of Exile 2 program. For Path of Exile 1, read [Trade Bridge for POE1Fixer](POE1-Trade-Bridge).

[All languages](Home) · [User guide](wiki_en) · [Trade setup](wiki_en#trade) · [TradeNode](TradeNode)

The free Trade Bridge extension uses your browser's trade-site login to find items and contact sellers. POEFixer handles purchases. Keep POEFixer and the browser running on the same computer.

You manage searches, buying settings, and logs in POEFixer. You do not need to copy cookies for **Browser extension** mode. Your license must include the trading features you use.

[Install](#install) · [Connect](#connect) · [Buy items](#use) · [Remote agent](#remote-agent) · [Help](#help)

<a id="1-how-it-works"></a>
<a id="2-install-the-extension"></a>
<a id="install"></a>
## Install the extension
<!-- kb: Install Trade Bridge, the browser extension that comes with POE2Fixer -->

Choose the instructions for your browser. The extension is included with POEFixer. It is not in the Chrome Web Store or the Firefox add-on store. Chrome, Edge and Firefox are supported.

<a id="install-by-hand"></a>
### The button does nothing: install it by hand
<!-- kb: Cannot install the browser extension, Assisted install does nothing or fails: unzip it from Resources\extension and load it yourself -->

**Assisted install…** stands in **Trade → Settings** beside **Trade data source**, and only while **Browser extension** is chosen there. It does not install anything by itself: it prepares the folders and opens this guide. The last steps you do in the browser. It takes a moment. If it fails, the extension you already have stays as it was.

If nothing happens or it reports an error, you do not need the button:

1. Open the POEFixer folder, then `Resources\extension`.
2. Unzip `poefixer-extension-chrome.zip` for Chrome or Edge, `poefixer-extension-firefox.zip` for Firefox. Unzip it into a folder that you will keep: the browser loads the extension from there.
3. Chrome or Edge: open `chrome://extensions` or `edge://extensions`, turn on **Developer mode**, click **Load unpacked** and choose the unzipped folder with the file `manifest.json`.
4. Firefox: follow [these steps](#firefox) from step 4 on.

If the ZIP files are missing, unpack the whole POEFixer download again into a normal folder.

<a id="chrome--edge"></a>
<a id="chrome-edge"></a>
### Chrome or Edge
<!-- kb: Install Trade Bridge in Chrome or Edge with Assisted install, Developer mode, Load unpacked; update it -->

1. In POEFixer, open **Trade → Settings** and choose **Browser extension** under **Trade data source**.
2. Click **Assisted install…**. It prepares both extension folders and opens this guide.
3. In the success message, under **Chrome / Edge**, click **Copy** next to the displayed folder path. Use that folder for Chrome or Edge.
4. Open `chrome://extensions` in Chrome or `edge://extensions` in Edge.
5. Turn on **Developer mode**.
6. Click **Load unpacked**. Paste the copied folder path and select that folder.

For manual installation, unzip `Resources\extension\poefixer-extension-chrome.zip` from your POEFixer folder. At step 6, select the extracted folder containing `manifest.json`.

After a POEFixer update that brings a new extension, install it again: click **Assisted install…** to stage fresh folders, then open the browser's extension page and click **Reload** on Trade Bridge. POEFixer refuses an older extension and says so. If you installed from a ZIP, extract the new copy first.

<a id="firefox"></a>
### Firefox
<!-- kb: Install Trade Bridge in Firefox as a temporary add-on, again after each Firefox restart; update it -->

For manual installation, unzip `Resources\extension\poefixer-extension-firefox.zip` from your POEFixer folder.

1. In POEFixer, open **Trade → Settings** and choose **Browser extension** under **Trade data source**.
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
<!-- kb: Connect the extension: Start bridge, the same Port 47362 in both, Host: connected, sign in to the trade site -->

1. Keep **Trade → Settings → Trade data source** set to **Browser extension**.
2. Note the **Port**. The default is **47362**. If the bridge is stopped, click **Start bridge**. To change the port, stop the bridge first. The number must be from 1024 to 65535.
3. Open the extension popup in your browser. Enter the same **Port** and click **Save**.
4. Check that the popup says **Host: connected**. If it does not, the bridge is stopped or the ports differ.
5. Sign in to the official trade site in that browser with the account you will trade on.

For **Memory (User-Mode)**, keep the game running and stand in your hideout or a town: searches pause in maps. For [Packages](wiki_en#packages), sign in through POEFixer; the game client can stay closed.

<a id="3-use-it"></a>
<a id="use"></a>
## Find and buy items
<!-- kb: Buy with Trade Bridge: Track URL, play button, pinned tabs, Cloudflare check with Show tab, Manual Buy -->

1. Create a search on the official trade site for the correct game and league. Set a price you are willing to pay, then copy the search URL.
2. Open **Trade → Links** in POEFixer and click **+** above the searches. Paste the address, enter a name and press **Track URL**.
3. Check the link's currency filters and your [spend limits](wiki_en#spend-limit).
4. Press the link's play button to start buying matching new listings. Press it again to stop that search.

The extension opens a pinned background tab for each active search. Keep those tabs open and stay signed in. You do not need to start Live Search manually in the browser. Check the search's status in POEFixer to see when it is ready. You can sign in on such a tab: the extension does not interrupt you.

If the trade site shows a browser check in one of those pinned tabs, POEFixer sets that search's status to **Cloudflare**, shows a notification, and the extension icon shows **!**. Press **Show tab** in the notice, or in the extension popup, to open that tab. Complete the check there; the search then connects by itself.

To buy existing listings, stop live searches and click the link's shopping cart. Enter an item count and press **Buy Specific Amount**, or press **Buy ALL Listed**. Manual Buy and live searches cannot run together. Review the results in **Trade Logs**. A Manual Buy ends when POEFixer closes or loses the connection to the browser: start it again. If it bought nothing, the log of the search says why.

With **Memory (User-Mode)**, a Manual Buy of 10 makes about 12 requests to the trade site. The extension does not slow them down in advance, not even with **Enable Rate Limiting** on. **Buy ALL Listed**, or a count of 0, searches again and again until you cancel it. If you often meet the limit of the site, see [how to need fewer requests](wiki_en#live-search-and-manual-buy).

<a id="packages-multi-item-seller-batches"></a>

Keep buying options in **Trade → Settings**. The same [Auto-Stash](wiki_en#auto-stash) settings apply. In Packages mode, several matching items from one seller may be bought during one visit. Check any result shown as **Unknown** before trying to buy that item again.

<a id="remote-agent"></a>
## Optional: Remote TLS agent
<!-- kb: Remote TLS agent on your own Linux host: Agent address, IPv6, Pairing code, POESESSID, Connected -->

This is a separate data source for users with their own Linux host. The agent only talks to the trade site for you. It is not the program and does not buy: POEFixer must remain running on your PC. For trading while your PC is off, see [TradeNode](TradeNode). You do not need an agent to trade.

1. Choose **Remote TLS agent** in **Trade → Settings**. Follow the installer instructions displayed there on your Linux host.
2. Under **Remote TLS agents**, enter the host in **Agent address**. Use `host` or `host:port`; the default port is **47362**. That port must be reachable through the host and hosting provider's firewalls. Write an IPv6 address with a port as `[address]:port`.
3. Press **Generate**, copy the **Pairing code**, and paste that complete code into the installer's pairing prompt.
4. Enter your **POESESSID** under **Trade Cookies** on the same page. See [Trade Cookies](Trade-Cookies).
5. Click **Start bridge** and wait until the agent in the list shows **Connected**.

<a id="several-agents"></a>
### Several agents
<!-- kb: Several Remote TLS agents: Add agent, Default agent, agent per group, Agent unavailable, outdated agent, Remove -->

POEFixer can use several agents, one per Linux host. Press **Add agent**, then give the new agent its own address and pairing code as in steps 2 and 3. Each search group picks its agent under **Agent** in its **Group settings**; ungrouped searches and groups without a choice run on the **Default agent**.

- A search runs on one agent only. If the same search is in two groups with different agents, the second copy shows **Duplicate search** and does not run.
- When several agents find an item at the same moment, POEFixer buys from the first one; the others wait until that purchase ends.
- If an agent is offline, its searches show **Agent unavailable**. They are not moved to another agent.
- **Remove** deletes an agent: press it twice.

A changed address or pairing key applies by itself: only that agent reconnects. A new pairing key also needs to be entered on the host with `pfx pair`. When POEFixer says an agent is outdated, run `sudo pfx update` on that host. One agent serves one POEFixer instance at a time. The Remote TLS agent does not support the Korean realm.

<a id="5-troubleshooting"></a>
<a id="help"></a>
## Help
<!-- kb: Trade Bridge problems: Host disconnected, search not ready, Cloudflare, outdated extension, port in use, agent refused or taken over -->

| What you see | What to do |
|---|---|
| **Host: disconnected** | Keep POEFixer open, start the bridge, and match the Port in the app and popup. |
| Extension connected, but buying is unavailable | Check your account/game state and the message in POEFixer. For Packages, finish sign-in and character selection. |
| A search does not become ready, or stays at **Linking...** | Open its pinned tab and check that the trade site is signed in. Complete any browser check. If you have just updated POEFixer, update the extension too. If a live search does not work in the browser either, the trade site has a problem: try again later. |
| Status **Cloudflare** | Press **Show tab** in the notice or in the extension popup, or open that search's pinned tab yourself, and complete the check. The search then connects by itself. |
| **Trade Bridge extension outdated** | Buying is off until you update the extension. Press **Assisted install…** in **Trade → Settings**, then open the browser's extension page and click **Reload** on Trade Bridge ([Chrome or Edge](#chrome-edge), [Firefox](#firefox)). The present version of the extension is 1.5.3; the browser shows the version on its extensions page. |
| **Extension newer than client — update POEFixer** | [Update POEFixer](wiki_en#updates). |
| **Browser extension is not connected** | Start the browser and check that the extension is switched on there. If it was never installed, press **Assisted install…**. |
| Port is already in use | Stop the bridge, choose another Port in POEFixer and the popup, then start the bridge again. |
| Agent cannot connect | Check its address, service, and both firewalls. If pairing is refused, enter a fresh pairing code on the host. |
| **Remote agent not ready**: every remote agent is switched off | Tick **Enabled** for one of them in **Trade → Settings**. |
| The agent shows **Taken over** | Another copy of POEFixer uses this agent now. Press **Reconnect** to take it back. POEFixer does not do it by itself. |
| The agent shows **Refused** | The agent on the host is of the wrong kind or version. Install or update it there, then press **Reconnect**. |

[Back to user guide](wiki_en) · [Trade Cookies](Trade-Cookies) · [More help](wiki_en#help)
