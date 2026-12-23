# Trade Bridge for POE1Fixer (browser extension)

This page is for POE1Fixer, the program for Path of Exile 1. For Path of Exile 2 read [Trade Bridge for POE2Fixer](Trade-Bridge): the installation there is different.

[All languages](Home) · [POE1Fixer guide](POE1Fixer) · [Trade cookies for POE1Fixer](POE1-Trade-Cookies)

Trade Bridge is a free browser extension. It uses the trade site you are signed in to, finds the items and passes them to POE1Fixer, which buys them in the game. You do not copy any cookies. The browser, POE1Fixer and the game run on the same computer.

The extension is called "POEFixer Trade Bridge". One extension serves both programs.

[Install](#install) · [Connect](#connect) · [Use](#use) · [Update](#update) · [Remote agent](#remote-agent) · [Help](#help)

<a id="install"></a>
## Install the extension
<!-- kb: Install Trade Bridge for POE1Fixer by hand in Chrome, Edge or Firefox -->

The extension comes with POE1Fixer, in the folder `Resources\extension` beside the program. You load it by hand; POE1Fixer has no install button. If a message of the program mentions "Assisted install", follow this page instead.

<a id="chrome-edge"></a>
### Chrome or Edge
<!-- kb: Load the unpacked extension folder in Chrome or Edge, step by step -->

1. Open `chrome://extensions` in Chrome or `edge://extensions` in Edge.
2. Turn on "Developer mode".
3. Press "Load unpacked".
4. Choose the folder `Resources\extension\chrome` inside your POE1Fixer folder. It holds the file `manifest.json`.
5. "POEFixer Trade Bridge" appears in the list. Keep it switched on.

If there is no `chrome` folder, unpack `poefixer-extension-chrome.zip` from `Resources\extension` into a new folder and choose that one. Do not delete the folder afterwards: the browser reads the extension from it.

<a id="firefox"></a>
### Firefox
<!-- kb: Load the temporary add-on in Firefox; it must be repeated after each restart -->

You need Firefox 128 or newer.

1. Unpack `poefixer-extension-firefox.zip` from `Resources\extension` into a new folder.
2. Open `about:debugging#/runtime/this-firefox`.
3. Press "Load Temporary Add-on…" and choose `manifest.json` in that folder.

Firefox removes temporary add-ons when it closes. Repeat steps 2 and 3 after every start of Firefox.

<a id="connect"></a>
## Connect to POE1Fixer
<!-- kb: Source, Port and Start bridge in POE1Fixer, then check the extension window -->

1. In POE1Fixer open **Trade → Settings**. Under **Trade data source** set **Source** to **Browser extension**. This is the default.
2. Look at **Port**. The default is 47362.
3. In the row **Bridge** the button must say **Stop bridge**: the bridge starts by itself with the program. If it says **Start bridge**, press it.
4. In the browser sign in to `https://www.pathofexile.com/trade` with the account you play on.
5. Click the extension's icon. It must say "Host: connected". If the port there differs, type the same port and press "Save".
6. POE1Fixer now says **Extension connected**.

To disconnect, press **Stop bridge**.

POE1Fixer and POE2Fixer: one license key runs only one of them at a time, so close POE2Fixer before you start POE1Fixer. Both use port 47362 at first, and only one program can hold a port. If you run both with two keys, give one program another port and use a second browser or browser profile with that port: the extension connects to one port only.

After you change the port press **Stop bridge** and **Start bridge**. Ports from 1024 to 65535 are allowed.

<a id="use"></a>
## Find and buy items
<!-- kb: Add a search, start it, keep the pinned tab open, pass the browser check -->

1. Make a search on the trade site and copy its address.
2. In POE1Fixer open **Trade → Trade Links**, press +, paste the address and press **Track URL**.
3. Press the play button of the search. The state becomes **Monitoring**.

The extension opens one pinned tab for each running search. Leave these tabs open. You do not need to start the live search on the site yourself.

Sometimes the trade site asks "Verify you are human" in a pinned tab. The extension's icon then shows "!". Open that tab and pass the check; the search connects by itself. With several searches one passed check is usually enough: the extension reloads the other tabs. The "Show tab" button in the extension's window opens the right tab.

Price filters, **Manual Buy**, limits and logs are described in the [POE1Fixer guide](POE1Fixer#trade).

<a id="update"></a>
## Update the extension
<!-- kb: After a POE1Fixer update reload the extension; what Extension outdated means -->

After an update of POE1Fixer the browser still runs the old extension. Until you update it, buying can be switched off with the message **Extension outdated — update it**.

- Chrome or Edge: open the extensions page and press the reload button of Trade Bridge. If you unpacked a ZIP yourself, unpack the new one into the same folder first.
- Firefox: unpack the new ZIP and load `manifest.json` again.

"Extension newer than client" means the opposite: update POE1Fixer.

<a id="turn-off"></a>
## Turn it off
<!-- kb: Stop using the extension with POE1Fixer or switch to cookies -->

- For a while: press **Stop bridge** in **Trade → Settings**.
- To trade without a browser: set **Source** to **Built-in (tls-client)** and enter [cookies](POE1-Trade-Cookies). Running searches stop when you change the source.
- For good: remove the extension on the browser's extensions page.

<a id="remote-agent"></a>
## Optional: Remote TLS agent
<!-- kb: Run POE1Fixer's searches from your own Linux host: install, pairing code, start -->

This source is for users who have their own Linux host: 64-bit (x86-64), with administrator (root) rights. The searches run there; POE1Fixer and the game stay open on your computer. It is not [TradeNode](TradeNode).

1. In **Trade → Settings** set **Source** to **Remote TLS agent**.
2. Copy the command from **Install on the host** and run it on your Linux host.
3. Type the host into **Agent address**: `host` or `host:port`. Without a port it is 47362. That port must be open for incoming connections on the host and in the hosting panel.
4. Now the **Pairing code** appears. Press **Copy** beside it and paste it on the host when the installer asks. If the program says that there is no pairing key yet, press **Generate** first.
5. Enter **POESESSID (required)** under **Trade Cookies** on the same page. See [Trade cookies](POE1-Trade-Cookies).
6. If the button **Restart bridge to apply** is shown, press it. Then press **Start bridge** and wait for **Agent connected**.

**Generate** makes a new pairing key, and the old pairing code stops working. Enter the new code on the host with `sudo pfx pair`. `pfx status` shows whether the agent runs, `sudo pfx update` updates it, `sudo pfx uninstall` removes it.

POE1Fixer uses one agent, and one agent serves one program at a time. If another program took it over, press **Reconnect**.

To stop using it, choose another **Source**.

<a id="help"></a>
## Help
<!-- kb: Trade Bridge problems with POE1Fixer: not connected, outdated, wrong account, agent -->

| What you see | What to do |
|---|---|
| "Browser extension is not connected" | Open the browser, check that the extension is on, press **Start bridge**, compare the port in both places |
| **Waiting for extension…** stays | The browser is closed, the extension is off, or its port differs |
| **Stopped** stays after **Start bridge** | Another program holds the port, usually POE2Fixer. Close it, or change the port in both places. |
| "Host: disconnected" in the extension | POE1Fixer is closed or the bridge is stopped |
| **Extension outdated — update it** | [Update the extension](#update) |
| **settings changed — restart the bridge to apply** | Press **Stop bridge**, then **Start bridge** |
| "Extension newer than client" | Buying still works. Update POE1Fixer when you can. |
| A search stays on **Linking...** | Open its pinned tab. Sign in and pass the browser check. If that does not help, [update the extension](#update). |
| "Wrong account" | The browser is signed in to another account than the game. Change it and start the searches again. |
| It connects, but nothing is bought | See [Nothing is bought](POE1Fixer#nothing-is-bought) |
| "Remote agent not ready" | Check the address, the open port and `pfx status` on the host |
| The agent refused the pairing key | Copy a fresh **Pairing code** and enter it on the host with `sudo pfx pair` |
| "The remote agent is out of date" | Run `sudo pfx update` on the host |
| "Another POEFixer instance took over this agent" | Press **Reconnect**. One agent serves one program at a time. |

[Back to the POE1Fixer guide](POE1Fixer) · [Trade cookies for POE1Fixer](POE1-Trade-Cookies)
