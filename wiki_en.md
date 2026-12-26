# POE2Fixer user guide

This guide is for POE2Fixer, the Windows program for Path of Exile 2. In its own menus the program calls itself POEFixer. The Path of Exile 1 program is a separate download with [its own guide](POE1Fixer).

[All languages](Home) · [Trade Bridge](Trade-Bridge) · [Trade cookies](Trade-Cookies) · [TradeNode](TradeNode)

Choose what you want to do. You do not need to read the whole guide.

<a name="contents"></a>

| I want to… | Open |
|---|---|
| Download, sign in, choose Free or Paid | [Getting started](#get-the-program) |
| Fix a sign-in message | [Sign-in problems](#sign-in-problems) |
| Find my way in the menu | [The menu](#menu) |
| Find and buy items | [Trading](#trade), [first search](#first-search), [all trade settings](#trade-settings) |
| Trade with the game closed | [Packages](#packages) |
| Trade in PoE 2 or PoE 1 with my computer off | [TradeNode](#tradenode) |
| Trade currency automatically | [Currency Exchange](#currency-exchange) |
| See the map, routes and rewards | [Radar](#radar), [Campaign guide](#campaign-guide), [Expedition](#expedition), [Runeshapes](#runeshapes), [Atlas](#atlas) |
| Plan the Vaal Temple | [Temple](#temple) <!-- since 425 --> |
| See health bars and buffs | [Health bars](#health-bars), [Buff icons](#buff-icons) |
| Use flasks, hotkeys and crafting | [AutoPot](#auto-pot), [Hotkeys](#hotkeys), [AutoCraft](#auto-craft) |
| Change how the game looks | [Smoother](#smoother), [Effect Removal](#effect-removal), [Game graphics](#game-graphics), [Other game visuals](#game-others) |
| Add plugins | [Plugins](#plugins), [list of plugins](#plugin-list) |
| Change language, speed, prices or alerts | [Settings](#settings), [Prices](#prices), [Notifications](#notifications) |
| Fix a problem or ask for help | [Troubleshooting](#help), [Logs and support](#logs) |

The names in **bold** are buttons, boxes and pages as the program shows them in English.

<a name="quick-start"></a>

## Quick start
<!-- kb: First steps: update, sign in, wait for game data, show the menu with Insert, choose a trading setup -->

1. [Download and start POE2Fixer](#get-the-program), then [sign in](#sign-in) with your key or as **Free**.
2. Install an offered update. While one is available, the version at the right end of the top row is an update button.
3. Wait until the game data has arrived. The first start downloads it once; a strip above the tabs shows the progress ([Game data](#game-data)).
4. Open **Configuration → Settings** to choose the program language and the size of the text. POEFixer detects the game's language by itself ([Program and game language](#languages)).
5. For the map, health bars and other features shown in the game, start PoE 2 and enter your character. Set the game to windowed fullscreen in its own graphics options.
6. Press **Insert** to show or hide the menu, unless you have changed that key.
7. Turn on the feature you need. Start with its default settings and change only what you want to change.

For trading, choose the setup that fits you:

| Setup | What needs to stay open? | Guide |
|---|---|---|
| Trading through the game window | POEFixer and the game | [Trading](#trade) |
| Packages | POEFixer; also the browser if you use Trade Bridge | [Packages](#packages) |
| Hosted TradeNode (PoE 2 and PoE 1) | Nothing: the service keeps buying after you close the panel and turn off your computer | [TradeNode](TradeNode) |

Before you start automatic purchases, open **Hotkeys** and set a key for **Stop Trade Operations**. No key is set by default.

<a name="get-the-program"></a>

## Get the program
<!-- kb: Where to download POE2Fixer, how to start it, and that a second copy needs its own folder -->

1. Download POE2Fixer [from our website](https://poefixer.trade/download/latest?product=poe2). If the website does not open for you, take it [from GitHub](https://github.com/POEFixer/PoeFixer/releases/latest/download/PoeFixer.zip). For Path of Exile 1 there is a separate program, [POE1Fixer](https://poefixer.trade/download/latest?product=poe1).
2. Put the program in a folder of its own, where Windows lets it write files. Its settings, logs and downloaded data are kept in that folder.
3. Start the program and agree when Windows asks for administrator rights. POEFixer does not start without them.
4. [Sign in](#sign-in).

If you got the program in an archive, unpack it first. Do not start it from inside the archive: it could not keep its settings there.

POE2Fixer is a program for Windows. There is no version for Linux, macOS or phones.

<a name="does-not-start"></a>

### The program does not start, closes at once or is deleted
<!-- kb: Program won't open, crashes after Free or Paid, Windows Defender deletes it as a virus; messages about en.json, a folder, a code, Direct3D 11 -->

Go through these steps in order. After each one try to start the program again.

1. Unpack the whole archive into a normal folder and start the program there. A message that `Resources\language\en.json` is missing or damaged has the same cause: the program was started from inside the archive, or files of its folder `Resources` are missing.
2. Windows Defender or another antivirus deleted the file or stops it: add the program's folder to the exceptions, then download the program again from [poefixer.trade](https://poefixer.trade/download/latest?product=poe2) ([GitHub](https://github.com/POEFixer/PoeFixer/releases/latest/download/PoeFixer.zip)). Defender can turn itself on again after a restart or a Windows update.
3. Install the Microsoft Visual C++ Redistributable (x64) from microsoft.com and restart the computer.
4. Put a fresh download into a new, empty folder and start it there, without your old settings.
5. A message says that another copy is running: see [below](#second-copy).
6. A message says that the program cannot create a folder: move the whole program folder to a normal place, for example `C:\POEFixer`, or allow the program in Windows Security under "Controlled folder access".
7. A message says that Windows refused a step and shows a code: restart the PC, add the program's folder to the exceptions of your antivirus, then download the program again into a new folder. If it stays, send the code to support.
8. A message speaks of Direct3D 11: update the graphics driver and restart the PC. If only the graphics card fails, the program starts all the same and the processor draws the overlay. If that happens at every start, set **Draw the overlay with** to **Processor** in **Configuration → Settings**.

If it still closes, write to support: your Windows version, the program version, whether an antivirus is on, and the exact error text. If the folder `CrashReports` beside the program holds a new file, say so.

<a name="game-not-found"></a>

### The program does not find the game
<!-- kb: Fixer does not connect to the game, only searches for it, nothing shown in the game; window mode Windowed Fullscreen; PoE 1 runs instead of PoE 2 -->

POE2Fixer finds only Path of Exile 2. Steam, Epic and the standalone client all work. No key is needed for it.

1. Start Path of Exile 2. If Path of Exile 1 is running, close it: this program cannot use it, and there is no switch for it. [POE1Fixer](POE1Fixer) is a separate download.
2. Set the game to "Windowed Fullscreen" in its own graphics options. In exclusive fullscreen nothing can be drawn over the game, and it looks as if the program were not connected.
3. In **Configuration → Settings**, clear **Don't search for the game**.
4. Two or more game windows are open: the program works with the one that is on top when it connects, and keeps to it until that game closes. To choose yourself, turn on **Manual process selection** and pick the game under **Process:**.
5. Restart POEFixer while the game is running.

<a name="second-copy"></a>

### Two copies, or "already running"
<!-- kb: Another copy is already running from this folder: end the old one in Task Manager; one folder and one paid key run one copy -->

One folder runs one copy of the program. When you start it again, a message says that another copy is already running from this folder. If you have only just closed the program, a new start waits up to 15 seconds for the old copy to finish.

- You do not see the first copy: look for its icon beside the Windows clock and click it.
- The first copy hangs or did not close: end POEFixer in the Windows Task Manager, or restart Windows. Then start it again.
- You want two copies: put the second one in a folder of its own and start it there.

A paid key runs in one copy at a time, also on two computers. If you sign in with the same key in a second copy, the first one shows a message and closes. For two paid copies at the same time you need two keys. Free copies have no such limit.

<a name="reset-settings"></a>

### Reset all settings or one part, or remove the program
<!-- kb: Reset settings: everything or only radar, atlas, trade; a feature broke after a change; delete POEFixer from the PC -->

There is no reset button in the program. If only the key of the menu is wrong, see [The menu key](#menu-key).

Everything POEFixer keeps is in its own folder. The settings are in the folder `Configs` there.

To start over with the default settings:

1. Close POEFixer.
2. Rename the folder `Configs`, for example to `Configs_old`. This resets your searches, hotkeys, craft templates, the saved sign-in of Packages and all other settings of the program. Plugins and your radar targets keep their settings.
3. Start POEFixer. If you want your old settings back, close it and give the old folder its name again.

To reset only one part, do the same with one folder inside `Configs`:

| Folder in `Configs` | What goes back to the defaults |
|---|---|
| `radar` | Radar, league mechanics, expedition planner, buff icons |
| `atlas` | Atlas with its searches and map groups |
| `temple` | Temple: your plans, your marked temples and the counted closes <!-- since 425 --> |
| `health_bar` | Health bars |
| `auto_pot` | AutoPot |
| `auto_craft` | AutoCraft with its templates and history |
| `trade` | Searches, groups, Trade Logs and the rules of the Currency Exchange |
| `prices` | Price league, price source and your own prices |
| `general` | Language, looks, hotkeys, all of **Trade → Settings**, spend limits, cookies, the sign-in of Packages, Visuals |

Export your searches first if you reset `trade` ([how](#trade-groups)).

If a settings file is damaged or holds a wrong value, only the part that cannot be read goes back to its default. The program keeps the file as it was beside it, with the ending `.rejected`.

For a completely fresh start, download the program again into a new, empty folder.

To remove the program:

1. If you used [Smoother](#smoother), close the game and press **Revert Changes** first. If you no longer have the backup, let Steam or the game launcher repair the game files.
2. Close POEFixer and delete its folder.

<a name="sign-in"></a>

## Sign in
<!-- kb: The sign-in window: Paid with a licence key, Free without one, language, theme, text size -->

The program opens with the sign-in window.

- With a key: paste it under **Enter License Key:** and press **Paid** or the Enter key.
- Without a key: press **Free**.

The key is remembered after it has worked once, and the field is filled in at the next start. If you press **Paid** with an empty field, a window with **Authentication error** opens: close it, then enter the key or press **Free**.

**Language**, **Theme** and **Font Scale** can be changed in this window too. The number in the lower right corner is the program version; support may ask for it.

If a message appears instead of the menu, see [Sign-in problems](#sign-in-problems).

<a name="free-and-paid"></a>

## Free, paid and packet trade
<!-- kb: What is free, what needs a paid key; ordinary key or packet trade, which to buy; when the days of a key start; upgrade; time left; locks -->

**Free**, without a key:

- AutoPot, custom hotkeys, AutoCraft, Atlas, Health Bars, Smoother
- Visuals: MTX preview, effect removal, graphics, text and auto loot
- Plugins: all plugins of the catalog are free to install
- Limited User, prices, settings and pop-up notifications on the PC
- Temple: the planner of the Vaal Temple and its next moves <!-- since 425 -->

A paid key is needed for:

- Trade: Live Search, Manual Buy, Auto-Stash and Currency Exchange
- Radar with everything in its tab: the map overlay, the campaign guide, league mechanics, the expedition planner, buff icons, the wisps and light of the Wildwood
- Notifications in Telegram and Discord

There are two kinds of keys:

| Key | What it opens |
|---|---|
| The ordinary key | Everything in both lists above. Trading works while the game is open on your PC. |
| The key with packet trade | Everything of the ordinary key, and [Packages](#packages): trading with the game closed. |

You need only one of them. The key with packet trade includes the ordinary one, so never buy both. Each price on the buy page is the whole price of that key: nothing is added to it.

To add packet trade to an ordinary key: sign in with it, open **Trade → Settings**, choose **Packages (Packet Snipe)** under **Scan Method** and press **Unlock packet trade**. The page that opens shows the price for the days your key still has. If it says that an unpaid upgrade order exists, the payment link is in your e-mail.

- Where to buy: on poefixer.trade with cryptocurrency. With a bank card: on the marketplaces Digiseller, Plati and FunPay, or from a Reseller on our Discord server.
- One key works in POE2Fixer and in POE1Fixer. Packet trade is part of POE2Fixer only. [TradeNode](TradeNode) is a separate subscription; no key includes it.
- A key is not tied to one computer: you can sign in with it on another PC. It runs in one copy of the program at a time.
- The time of a key starts when you use it for the first time, not when you buy it.
- To see what you have, hover the version at the right end of the top row: **Free version**, **Paid version** or **Paid version + packet trade**. With a key it also shows the time left.

A page you cannot use shows a lock and the reason:

| Message | What to do |
|---|---|
| **Licence key required** | Press **Buy a key**, or sign in with the key you have. |
| **Packet trade is a separate subscription** | Press **Unlock packet trade**. It opens a page with the price for the days your key still has. |
| **Waiting for the server** | Keep POEFixer open. The page comes back by itself. |
| **Temporarily unavailable** | The feature is switched off for now. Try again later; **Join Discord** has the news. |

Which features are free can change. If this list and a lock in the program differ, the lock is right.

<a name="what-it-does-not-do"></a>

### What the program does not do
<!-- kb: No bot that plays the campaign, levels a character, clears maps or farms by itself; what comes closest -->

There is no function, free or paid, that plays the campaign, levels a character, clears maps or farms by itself. You play; the program shows things, presses keys by your rules, crafts and trades.

What comes closest: the plugin [Follow Bot](#follow-bot) lets a second character follow you, the [campaign guide](#campaign-guide) shows the way through the acts, and [auto loot](#auto-loot) picks up items.

<a name="sign-in-problems"></a>

## Sign-in problems
<!-- kb: Every sign-in error message of the program with its fix: clock, banned, invalid, expired, frozen, disabled key, no connection, VPN, WMI -->

The window names the problem and lists what to try. At its bottom it shows an error code and the time. Some windows have a **Copy log** button, which copies them: send that text to support. If there is no such button, send a screenshot of the window. Never send your key in a public channel.

| Message | What to do |
|---|---|
| **System clock is out of sync** | Press **Open Time Settings** and choose Sync now. Turn on setting the time and the time zone automatically. If it comes back, check that the Windows service W32Time runs. |
| **Invalid license key** | Check the key for typing mistakes. Without a key, press **Free**. |
| **Subscription expired** | Press **Renew**, or sign in with **Free**. |
| **License key frozen** | The key is paused. Press **Contact support**. |
| **Key disabled by administrator** | Press **Contact support** and ask why. |
| **License key banned**, **Device banned** | Read the reason in the window. Press **Contact support** and add the text from **Copy log**. |
| **Cannot reach server** | Check the internet connection. Turn off the VPN or proxy. Add POEFixer to the exceptions of your antivirus and firewall. A company network can block the connection. Wait a few minutes and press **Retry now**. If it fails only on your internet connection, your provider may block it: see below the table. |
| **Suspicious server response** | Turn off the VPN or proxy, and the option of your antivirus that checks encrypted (HTTPS) traffic. If it stays, install POEFixer again from the official site. |
| **Protocol mismatch** | Update POEFixer. If you have the newest version, the server may be under maintenance: try later. |
| **Hardware ID lookup failed** | Start POEFixer as administrator. Restart the PC and start it again. If it comes back, start the Windows service "Windows Management Instrumentation". |
| **Internal cryptographic error** | Restart Windows. Check that the Windows service CNG Key Isolation runs. If it stays, install POEFixer again. |
| **The service is paused right now** | Wait a while, then try again. Our Discord server says when it is back. |
| **The free version is switched off right now** | Sign in with a key, or try again later. |
| **Authentication error** | Check the internet connection and try again in a few minutes. If it stays, send the log to support. |

**Cannot reach server** although the internet works: some internet providers block the connection. Then try it the other way round:

- Turn a VPN on, or use another connection, for example the one of your phone.
- If you use a program against such blocking, turn it off, start POEFixer and sign in, then turn it on again.

**POEFixer closed itself last time** at the start means that the program lost its connection and could not restore it, or that the server refused to restore it, for example because the key had ended. If you are signed in now, it has passed. If it happens often, check the internet connection. **The server closed POEFixer last time** names the reason, for example that your key was started in another copy, and what to do.

<a name="menu"></a>

## The menu
<!-- kb: The top row shows icons only; hover them to see the names. Order of the tabs and the buttons at the right end -->

Hover the icons of the top row to see the names. The row shows pictures without text. From left to right:

| Tab | What is in it |
|---|---|
| **Trade** | [Searches](#trade), [trade settings](#trade-settings), [spend limits](#spend-limit), [Currency Exchange](#currency-exchange) |
| **Configuration** | [Settings](#settings) and [Notifications](#notifications) |
| **AutoPot** | [Flasks and vitals](#auto-pot) |
| **Radar** | [The map overlay](#radar) |
| **Smoother** | [Patches of game files](#smoother) |
| **Visuals** | [MTX preview](#mtx-changer), [effects](#effect-removal), [graphics](#game-graphics), [text](#game-text-editor), [other visuals and auto loot](#game-others) |
| **AutoCraft** | [Crafting](#auto-craft) |
| **Health Bars** | [Health bars](#health-bars) |
| **Atlas** | [Atlas overlay](#atlas) |
| **Temple** | [Planner of the Vaal Temple](#temple) <!-- since 425 --> |
| **Hotkeys** | [System and custom hotkeys](#hotkeys) |
| **Limited User** | [Start the game as another Windows user](#launcher) |
| **Plugins** | [Plugins](#plugins) |
| **Debug** | Only when support asks for it |
| **System Logs** | [Messages of the program](#logs) |

At the right end are the version and **Join Discord**. When an update is available, the version is a yellow button. When the menu is inside the game overlay, **Minimize** and **Close Application** are there too; the separate menu window has the usual Windows buttons instead.

Closing the menu window ends POEFixer. To only hide it, press Insert or minimize it. The icon beside the Windows clock shows it again.

This guide writes a way through the menu as **Radar → Objects**: first the icon in the top row, then the page inside it.

<a name="trade"></a>
<a name="3-trade"></a>
<a name="2-trade"></a>
<a name="2-trade-cookies"></a>
<a name="1-login-trade-browser"></a>

## Trading
<!-- kb: Trading overview: Memory or Packages scan method, the trade data source, and the pages of the Trade tab -->

Trading needs a paid key. The **Trade** tab has four pages: **Links** (your searches), **Settings**, **Spend Limit** and **Currency Exchange**.

Choose two things in **Trade → Settings** first:

- **Scan Method** decides how purchases are handled. Choose **Memory (User-Mode)** for trading with PoE 2 open, or **Packages (Packet Snipe)** for trading with the game closed. Packages needs a key with packet trade.
- **Trade data source** decides how POEFixer watches the trade website, see below.

<a name="trade-data-source"></a>

### Browser extension or Built-in (tls-client)?
<!-- kb: Difference between the browser extension, tls-client and Remote TLS agent: what each needs, which one to take, switch when one fails -->

All three do the same job: they watch your searches and ask for the trip to the seller. The purchase itself depends on **Scan Method**, not on this choice.

| Trade data source | How it works | What you need |
|---|---|---|
| **Browser extension** | The searches run in your own browser, signed in to the trade site | Install [Trade Bridge](Trade-Bridge). The browser stays open. No cookies to copy. |
| **Built-in (tls-client)** | POEFixer talks to the trade site itself. No browser is needed | Copy your [POESESSID](Trade-Cookies). Copy a new one when the trade site ends the session. |
| **Remote TLS agent** | The same from a Linux server of your own | A server, [the agent](Trade-Bridge#remote-agent) on it and your POESESSID. POEFixer stays open on your PC. |

If one of them does not connect, choose another one under **Trade data source** and start the searches again. If searches still run or wait to reconnect, the program asks first: **Disconnect All & Apply** stops them and changes the setting. It asks the same when you change **Scan Method** or the browser. None of the three protects an account from a ban.

The **Remote TLS agent** is not the hosted [TradeNode](TradeNode) service.

<a name="first-search"></a>

### Start your first search
<!-- kb: How to set up and start auto trade (auto buy, live search): copy the search address, + in Trade → Links, Track URL, play button -->

Nothing is bought until you press the play button of a search. Saving the settings does not start it.

1. Set up [Trade Bridge](Trade-Bridge) or [trade cookies](Trade-Cookies).
2. Open the official [PoE 2 trade site](https://pathofexile2.com/trade) in your browser. Sign in to the account you will trade with.
3. Select the correct league. Set the item filters and a price you are willing to pay, then run the search.
4. Copy the full search address from the browser.
5. In POEFixer, open **Trade → Links** and click **+** above the searches. Paste the address, give the search a clear name and press **Track URL**. If POEFixer cannot add it, copy the whole address of the search page again. It does not have to end with `/live`. Old addresses of Path of Exile 2 searches on pathofexile.com are changed to the new site by themselves; searches for Path of Exile 1 are not accepted.
6. Put the currency for the purchases into your character's inventory. Do not count on currency that lies in the stash. Also have enough gold and free room. POEFixer can [refill the currency](#currency-refill) for you.
   If this character has never bought from Ange, buy one item from her by hand in the game first. Without that all purchases can fail.
7. With **Memory (User-Mode)**, stand in your hideout or in a town. Searches are paused while you are in a map.
8. Start that search with its play button. Check its status and **Trade Logs**.

Your character must be at least level 25: the trade site refuses lower ones.

Start with one narrow search. Add more after you have checked the first one. The trade site allows about 20 live searches at a time for one account; a search above that number does not connect. Searches open in your browser count too. No key raises this limit.

The highest price you want to pay belongs into the search on the trade site, into the [currency filters](#currency-filters) of the search in POEFixer, or both. A [spend limit](#spend-limit) is something else: it limits the sum of all purchases.

![Trade → Links with a search group and its searches](https://i.imgur.com/Rpub8NK.png)

<a name="live-search-and-manual-buy"></a>

### Live Search or Manual Buy
<!-- kb: Live Search buys new, Manual Buy listed items; start, stop, Buy ALL Listed; Manual Buy meets the rate limit: how many requests it makes, how to need fewer -->

- Live Search watches for newly listed items that match your search.
- **Manual Buy** buys from the results already available. Use the shopping cart beside a search, then enter an item count and press **Buy Specific Amount**, or press **Buy ALL Listed**. The count is how many listings it tries at most; a listing that is already gone counts too.

Both options can make purchases automatically once started. **Buy ALL Listed** can buy many items, so check the search and available currency first.

Stop a search with its stop button. Each group has its own start and stop buttons; see [Groups, order, export and import](#trade-groups). Stop live searches before using Manual Buy; let Manual Buy finish before starting live searches again.

If you start a second **Manual Buy** while one runs, it waits and starts by itself after the first. If you cancel a Manual Buy while the character is at the seller, it goes home when **Auto-Hideout (/hideout)** is on. The key for **Stop Trade Operations** stops everything at once, also a purchase under way and the trip home.

**Manual Buy and the limit of the trade site.** The trade site limits how many requests your account may make. With **Memory (User-Mode)** and **Browser extension**, a Manual Buy of 10 makes about 12: one to search, one to read the listings and one for each seller. With **Packages (Packet Snipe)** it is about 2. To meet the limit less often:

- Set a sensible lowest and highest price in the search on the trade site. Manual Buy starts with the cheapest listings, and refused ones (sold or in demand) use up requests fastest, because the next seller is asked at once.
- Make one run of 10 instead of several short ones: each start searches again.
- Searches you make by hand on the site count too, and so do other trade tools on the same account.
- **Enable Whisper Delay** in the [options of the search](#search-settings) slows it down, but only after a visited seller, not after a refused one.
- With **Browser extension**, **Buy ALL Listed** or a count of 0 searches again and again until you cancel it.

If the limit is reached, do not cancel and start again: Manual Buy waits as long as the site says and usually goes on by itself.

When something serious goes wrong, POEFixer stops all buying and shows **Trade stopped**: see [the reasons](#trade-stopped).

Open a search's settings to adjust its [currency filters](#currency-filters) and [other options](#search-settings). Open its logs to see that search's results, or use the clipboard button above the searches for the combined history.

![Trade Logs with each purchase attempt and its result](https://i.imgur.com/pF9GILJ.png)

<a name="search-status"></a>

### What the status of a search means
<!-- kb: Status words of a search in Trade → Links: Monitoring, Paused, Stopped, Linking, Wait, Cloudflare, Duplicate search and more -->

| Status | Meaning |
|---|---|
| **Monitoring** | The search is connected and waits for new listings. It finds items but does not travel? See [below](#trade-teleport-limit). |
| **Linking...** | It is connecting, or it waits before the next try after a drop. If it stays like this, see [below](#search-does-not-connect). |
| Waiting, with a number of minutes | With **Browser extension**: the connections of this hour are used up, the trade site asked your account to pause, or the last connections failed. The search connects by itself. Hover the status to see which of these it is and what to do. Do not stop and start searches meanwhile: that uses up more connections. See [below](#search-does-not-connect). <!-- since 423 --> |
| **Paused** | It is connected but does not buy now: for example you are in a map (with **Memory (User-Mode)**), the account is not signed in (with Packages), you pressed the pause key, or a spend limit is reached. |
| **Stopped** | It is off. Press its play button to start it. If it cannot start, a window says why and what to do. |
| **Manual Buy** | It is buying from the listings that are already there. |
| Wait: with a number of seconds | The trade site asked to wait. It goes on by itself. |
| **Cloudflare** | The trade site wants a browser check. Open the site or the search's pinned tab and complete it. |
| **Update needed** | The group has an address chosen under **Connect through**, and a file of your program folder is too old for that. Update POEFixer, or set **Connect through** back to **Automatic** and start the search again. |
| **Duplicate search** | The same search already runs in another group, on another agent. |
| **Agent unavailable** | The [remote agent](Trade-Bridge#several-agents) of this search is offline, refused the pairing key or is outdated. The search starts by itself when the agent is back. |
| **Address unavailable** | The address chosen under **Connect through** is gone. See [groups](#trade-groups). |
| **Search refused** by the site | With **Browser extension**: the trade site closed this search right after it connected, three times, so POEFixer stopped it. Each attempt also uses up the connections of your other searches. Make the search again on the trade site in English, check that its league is still open, put the new link in and start the search. <!-- since 422 --> |
| **Not in English** | The link names an item in another language, and POEFixer could not find its English name. See [below](#search-link-language). <!-- since 422 --> |

The row also counts how many times the search travelled, bought and failed; hover a number to see what it means. **Trade Logs** gives the reason for each purchase.

If POEFixer says **The extension is active in two browsers. Turn it off in one of them.** above the searches: the two browsers take the connection from each other, and the searches keep dropping. Open the extensions page in one of the browsers and switch Trade Bridge off there. <!-- since 422 -->

<a name="trade-teleport-limit"></a>

### Searches find items, but there is no teleport
<!-- kb: Live Search is Monitoring and finds items but does not teleport; log line "rate limit is at 90 %": how big the limit is, how long it lasts, restart, new IP -->

With **Memory (User-Mode)** and **Built-in (tls-client)** a search can show **Monitoring** and find items while the character does not travel. The trade site's limit on teleport requests is then almost used up, and POEFixer waits (**Enable Rate Limiting**). The program shows no number for it. You see it only in the **System Logs** tab, in lines with `the trade site's rate limit is at 90 %`.

- **What counts:** every request to teleport to a seller, also a refused one, and the teleports you press on the trade site yourself. Finding items does not use up this limit.
- **How much:** the trade site counts per account. In December 2026 it allowed 15 requests in a minute, 75 in 10 minutes and 300 in an hour. It can change these numbers.
- **How long it waits:** usually up to 10 minutes, and up to about an hour when the hourly limit is used up. It goes on by itself.
- **What does not help:** stopping the searches, or a new IP address. A restart does not free the limit either. If the wait is longer than half an hour, one restart can still help, because POEFixer then asks the trade site again. Do not restart often: every start connects all searches again, and connecting has a limit of its own.

To reach the limit less often:

1. Turn off **Item is in demand, teleport anyway!** in **Trade → Settings → Teleport**. An item that somebody else is already buying then costs one request instead of two.
2. Look in **Trade Logs** which searches fail most, and narrow them or switch them off.
3. Stay at about 4 attempts a minute on average, all searches together.

<a name="search-does-not-connect"></a>

### A search stays at Linking
<!-- kb: Search stays at Linking, tab says "Failed to load search state. The search is no longer valid"; is live search down right now; finds nothing -->

1. Open the trade site in your browser and start a live search there. If it does not work there either, the trade site has a problem, and everybody has it. It happens often in the evening and after game updates. POEFixer cannot change that: wait and try again later.
2. With **Built-in (tls-client)** or **Remote TLS agent**: sign in to the trade site again and [copy a fresh POESESSID](Trade-Cookies#copy).
3. With **Browser extension**: update the extension after every update of POEFixer ([how](Trade-Bridge#install)), and keep its pinned tabs open.
4. Stop some searches if about 20 of them run, also those open in your browser.
5. A search of a league that has ended does not work. Make it again for the league you play.
6. Do not press stop and start again and again. The program connects by itself; after failures it tries again at intervals of up to 5 minutes. While the trade site makes you wait, no search connects. The wait can take minutes, sometimes up to an hour. Starting again does not shorten it. When the trade site restarts, often once a day around 03:00 UTC, **Built-in (tls-client)** waits about 20 minutes and then connects by itself.
7. If it still does not connect, [send the log to support](#logs).

The browser tab that the extension opened says `Failed to load search state. The search is no longer valid.`: the site could not open the search for your account. A new link seldom helps. Most often this browser is not signed in to pathofexile2.com any more, although searching there still works: a search needs no login, but opening a saved search and live search do. A login on the old site pathofexile.com does not count.

In busy hours, mostly in the evening, the same red message can also mean that the trade site is overloaded. Then press F5 in that tab, with pauses of about 20 seconds, until the search opens. If it still does not open, go through these steps:

1. In the same browser, open pathofexile2.com, log out and log in again.
2. Test it on the site: make any search and press F5. If the search opens again without the red message, start a live search there with the site's own button.
3. If both work, close the tab that POEFixer opened, stop the search in POEFixer and start it again.
4. If the red message comes back after F5, try without a VPN and with the other extensions turned off. If only this one search fails, make it again: it is for a league that has ended, or the link is damaged.

With **Browser extension**, the tab of the search opens well, but the program stays at **Linking...**: the extension connects only about 15 to 18 times an hour, all searches together, so that the trade site does not limit your account. Many starts and stops, or a search that cannot connect, use that up. Then it waits, up to an hour, and connects by itself. To begin anew, close the browser completely once, with all its windows, open it again and start the searches one by one.

Since version 423 the program shows how long: the search then says "Waiting" with the minutes that are left instead of **Linking...**. <!-- since 423 -->

<a name="search-link-language"></a>

### A search link from the site in another language
<!-- kb: Link with /ru/, /de/, /br/ in it: search stays at Linking, tab says "Failed to load search state. The search is no longer valid" -->

<!-- since 422 -->
From POEFixer 422 on, you can use a link from the trade site in any of its languages. The program turns the item names in it into English by itself when you add, change or import the link, and also in the searches you have already saved. It then says, for example: `The link was in Russian. POEFixer uses its English form.` Name, group and settings of the search stay.

Sometimes it cannot do that: it does not know the name, or several items have the same name in that language. Then it says so above the searches, and the search shows **Not in English**. Make the link again with the steps below. Words that you typed into the search yourself are not translated either: write them in English.
<!-- /since -->

In POEFixer 421 and older, a search made on the trade site in another language than English does not connect. You see it in the link: after `pathofexile2.com` there is a short label such as `/ru/`, `/de/` or `/br/`. The search stays at **Linking...**, and its browser tab says `Failed to load search state. The search is no longer valid.` The link holds the item's name in that language, but the program opens it on the English site, which does not know the name.

1. Open `https://pathofexile2.com/trade`, without such a label in the address.
2. Choose the same item by its English name and set the same filters.
3. Put the new link into the program and delete the old search.

Delete it in any case: a search that cannot connect also uses up the attempts of your other searches, at most about 15 an hour. If another search stopped because of that, it connects again by itself within the hour.

<a name="trade-results"></a>

### Why an item was not bought
<!-- kb: It does not teleport, or teleports and does not buy: Buy Failed, Failed teleport, In Demand, Item Gone and every other result in Trade Logs -->

Most failed purchases are normal: another buyer was faster. **Trade Logs** names the result.

- The character does not travel although an item was found: another buyer pressed at the same moment. The result is **In Demand**, **Item Gone** or **Failed teleport**. By hand it would be the same.
- The character travels but does not buy now and then: the item was gone. Nothing to fix.
- The character travels and never buys: see [below](#travels-but-does-not-buy).

| Result | Meaning |
|---|---|
| **Success** | The item was bought. |
| **Buy Failed** | The character arrived, but the item was not bought. Usually it was already gone. |
| **Failed teleport** | The character did not get to the seller. Most often the item was already sold. Open the entry: it shows the answer. It is common with wanted items and with items far below their usual price. No setting changes that. With Packages it can also mean that the game session was lost while the program waited for the seller: the entry says so, and the program signs in again by itself. |
| **In Demand** | Another buyer is already buying this item, or the seller did not invite you. With **Memory (User-Mode)**, **Item is in demand, teleport anyway!** asks once more ([Teleport settings](#trade-teleport)). |
| **Lost to Another Buyer** | You travelled, but the item was sold before your purchase. |
| **Item Gone** | The listing was sold or removed before you could travel. |
| **Not In Game** | The trade site says that your account is not in the game. Sign in to the trade site with the account your character is on. Buying stops until you press **Resume**. |
| **Trip Refused** | The trade site refused the trip to the seller, not the search. Look whether the search's group has the [POESESSID of another account](Trade-Cookies#group-poesessid), and whether your character is in the league of the search. Then press **Resume**. <!-- since 422 --> |
| "Bad Query" (version 421 and older) | The trade site refused the trip to the seller with HTTP 400 "Invalid query". The program speaks of the search, but when the search is connected and finds items, its link and league are usually fine. With **Memory (User-Mode)**, look whether the search's group has the [POESESSID of another account](Trade-Cookies#group-poesessid). Then press **Resume**. |
| **Rate Limited** | The trade site asked to wait. It goes on by itself. The more requests you send, the longer the site makes you wait: from seconds to half an hour. Run fewer searches. |
| **Unauthorized** | The trade site did not accept your login. [Copy a fresh POESESSID](Trade-Cookies#copy), or sign in again in the browser. |
| **Blocked** | The trade site refused the request, often because it wants a browser check. |
| **Maintenance**, **Site Busy** | The trade site is down or overloaded. Try again later. |
| **Hideout Not Learned** | Packages only: this kind of hideout is not supported yet, so the item was skipped. |
| **Skipped: Spend Limit** | Your [spend limit](#spend-limit) would have been exceeded. |
| **Unknown** | The purchase was sent, but its result is not certain. Look into your inventory before you buy the same item again. |

<a name="travels-but-does-not-buy"></a>

### It travels every time but never buys
<!-- kb: Bot teleports to the hideout, stands there, clicks nothing or into the air and leaves without the item: currency, gold, clicks, wrong window -->

1. Put the currency into your **inventory**, not into the stash. This is the most common reason. Let POEFixer [refill it](#currency-refill).
2. Check the gold and the free room in the inventory. Trading costs gold too.
3. If this character has never bought from Ange, buy one item from her by hand once.
4. With **Memory (User-Mode)**, look at **Trade → Settings**: **Enable Auto-Click** and **Hold CTRL on Click** must be on. Set the game to windowed fullscreen and do not touch the mouse while it buys.
5. Two game windows are open: POEFixer works with the one that was on top when it connected. Close the other one, or choose the right one with **Manual process selection** in **Configuration → Settings**.
6. Test with a cheap, common item that nobody hurries for. If it is bought, everything works and you only lose to faster buyers.

If the cheap item is not bought either, [send the log](#logs) of that purchase to support.

<a name="win-more-items"></a>

### How to win more items
<!-- kb: Better chance against other bots, only a few of many attempts succeed, bot too slow: what you can change and what nobody can promise -->

Many buyers and bots want the same cheap item in the same second. Nobody can promise a share of won items, and no setting wins all of them. This helps:

- Keep the currency in the inventory with [protected cells and refill](#currency-refill), so that no purchase fails for lack of it.
- Look for items that fewer people watch. A very popular item far below its price is the hardest one, and often only bait.
- Make the searches narrow. A search that finds everything keeps the character busy with bad items while a good one passes.
- With **Memory (User-Mode)**, turn on **Item is in demand, teleport anyway!** ([what it does](#trade-teleport)).
- With **Memory (User-Mode)**, your PC has to load the seller's hideout and move the mouse. [Packages](#packages) needs neither, but it needs a key with packet trade.
- With Packages, choose the [gateway](#packages-sign-in) closest to you.
- A [Remote TLS agent](Trade-Bridge#remote-agent) on a server of your own can bring new listings sooner if your own connection to the trade site is slow. The purchase in the seller's hideout does not get faster by it.
- Do not run many searches at once: the trade site then makes you wait.

<a name="trade-stopped"></a>

### Trade stopped: the reasons
<!-- kb: Red line Trade stopped in Trade → Links, Resume: Invalid query 400, stash full, currency ran out, wrong account, gold, auto-stash settings -->

POEFixer stopped all buying for safety. The line in **Trade → Links** names the reason. Fix it, then press **Resume**. If the same reason comes back, it is not fixed yet.

| The line says | What to do |
|---|---|
| The stash is full, or no stash tab would take the items | Make room, or add another tab under Target Stash Tabs. Check the names of the tabs. |
| The refill currency ran out | Put that currency into the source tab. |
| Auto-stash settings cannot be applied | Name at least one tab under Target Stash Tabs, exactly as it is written in the game. With **Memory (User-Mode)** the tabs must also stand in the visible part of the tab list: move them further up in the stash. |
| The backpack has no room and Auto-Stash is off | Free up the inventory, or turn on **Auto-Stash Inventory**. |
| The trade site session is on a different account, or the game is not running | Sign in to the trade site with the account that plays, and enter the game. |
| The trade site refused the trip to the seller | With **Memory (User-Mode)**, clear the POESESSID of the search's group if it is of [another account](Trade-Cookies#group-poesessid). Check that your character is in the league of the search. If the search stays **Paused** after **Resume**, stop it and start it again. <!-- since 422 --> |
| The trade site rejected the search query (version 421 and older) | This is about the trip to the seller. If the search is connected and finds items, its link and league are usually fine. With **Memory (User-Mode)**, clear the POESESSID of the search's group if it is of [another account](Trade-Cookies#group-poesessid). If the search stays **Paused** after **Resume**, stop it and start it again. |
| Gold below minimum | Get gold, then sign in to Packages again. |
| An item was left held on the cursor, or a conflicting item is stuck in the currency slot | Put the item away in the game. |
| Automatic re-login kept failing | Start the game and enter your character. |
| AutoPot emergency disconnect | Enter the game when it is safe. |
| The game process switched | You chose another game window. Press **Resume**. |

For any other text, [send the log](#logs) to support.

<a name="currency-filters"></a>

### Currency filters
<!-- kb: Profit Filters of a search: limit the price per currency, Min and Max, Apply, up to 8 rows -->

A search's gear button opens **Search Configuration**. Its **Profit Filters** hold one row per currency:

1. Click **Add currency**, then pick the currency in the row's list. The list shows every currency the game prices items in, with its icon. A currency another row already uses is not offered.
2. Set **Min** and **Max**: the lowest and highest price in that currency you will pay. 0 means no limit.
3. Tick **Apply** to use the row. The × button removes the row.

While any row is ticked, the search buys only items priced in a ticked currency within that row's range. With no row ticked, it buys at any price. A search can have up to 8 currency rows.

The filter does not slow the trip to the seller: the price comes with the offer, which the program reads in any case. An offer that the filter refuses still has to be read first, though, so set your price limit in the search on the trade site as well.

![Search Configuration window with Profit Filters](https://i.imgur.com/FVWuORs.png)

<a name="search-settings"></a>

### Options of one search
<!-- kb: Search Configuration of one search: Auto-Reconnect, Enable Notification, Whisper Delay -->

The gear button of a search opens **Search Configuration**. Besides the currency filters it has:

- **Auto-Reconnect**: the search connects again by itself when its connection to the trade site drops, however long the outage lasts. With **Built-in (tls-client)** and this off, the search ends when its connection drops.
- **Enable Notification**: a pop-up for this search. With **Memory (User-Mode)** it comes when the search finds an item to travel to; with **Packages (Packet Snipe)** only after a purchase is confirmed. The pop-ups also need **Enable Desktop Notifications** in [Notifications](#notifications).
- **Enable Whisper Delay** and **Delay (ms):** (1-10000, off by default): how long to wait after the items of one seller before the next ones are handled. Manual Buy uses it too. There is no wait after a refused trip; with **Packages (Packet Snipe)** there is one only after a bought item.

Press **Save & Close**. A gear next to **Group settings** is something else: it belongs to the [group](#trade-groups). Another link for a search that runs takes effect at once: the search reconnects on it.

<a name="trade-groups"></a>

### Groups, order, export and import
<!-- kb: Search groups in Trade → Links: create, move, rename, delete, export and import searches, address per group -->

- Create a group with the folder-with-plus button above the searches. A new group is added at the end and keeps its place; a group with no searches stays until you delete it.
- Drag a search by the dotted grip before its name: drop it on another search to place it there, or on a group's header to move it into that group, also when the group is folded or empty. To take a search out of its group, drop it on the **Ungrouped** header at the end; if no search is ungrouped, a strip for this appears there while you drag. Drag a group by the grip before its header to change the order of the groups. The order is saved.
- A group's sliders button (**Group settings**) renames it, copies it to the clipboard with **Export group**, or removes it with **Delete group and its searches**: press that button twice; after the first press it shows how many searches will be deleted. Running searches in the group are stopped first. A name another group already has is refused. In the **Built-in (tls-client)** and **Remote TLS agent** setups, **Group settings** also holds the group's own **POESESSID**; see [Group POESESSID](Trade-Cookies#group-poesessid). With **Memory (User-Mode)** it has to be the POESESSID of the account that buys. With several Remote TLS agents, **Group settings** also picks the group's **Agent**; see [Several agents](Trade-Bridge#several-agents). In the **Built-in (tls-client)** setup, **Connect through** in **Group settings** picks an address of this PC for the group's live searches and listing fetches (useful with several network connections or a second IP); purchases always use the usual connection. If that address goes away, the group's searches stop and show **Address unavailable** instead of using another address.
- The export button above the searches (**Export all groups and searches**) copies every group and search to the clipboard. The import button (**Import searches**) opens a box: paste such text there (Ctrl+V or **Paste from clipboard**), check the preview of groups, searches to add and skipped entries, then press **Import**.
- Importing adds to what you have: a group with the same name gets the new searches, new groups go to the end, and searches you already have or addresses that are not PoE 2 trade searches are skipped. Imported searches are not started. POESESSID, running state and statistics are never part of the text. The TradeNode panel imports the same text, but only its pathofexile2.com addresses (older www.pathofexile.com ones are accepted too). The import box takes pasted text: to bring in a file saved by the TradeNode panel, open it in a text editor and copy its text.
- Right-click a search name and pick a group under **Move to group** to move it without dragging.

<a name="auto-stash"></a>

### Put purchases away automatically
<!-- kb: Auto-Stash: put bought items into your own or the guild stash, choose tabs, protected cells, full tabs, why it does not deposit -->

You do not need this to buy. With it off, the character buys and goes home until the inventory is full.

1. Open **Trade → Settings** and turn on **Auto-Stash Inventory**. It is off by default. Stop your searches first: it cannot be changed while they run.
2. Under **Deposit into**, choose your own stash or the guild stash.
3. Under Target Stash Tabs, add the names of the tabs in the order you want them used. Always name at least one: with an empty list, Packages stops trading unless **Use any free 12x12/24x24 tab** is chosen, and for the guild stash it always needs a name.
4. **Stash when inventory >** sets how full the inventory may get before the character goes to the stash (70 % by default). Protected cells are not counted.
5. Under Protected Inventory Slots, click the cells that must be kept. Items in protected cells are never deposited.
6. To have currency refilled too, see [Refill currency](#currency-refill).
7. Under **When target tabs full:**, choose **Stop trading & notify** or **Use any free 12x12/24x24 tab**.

To turn it off, clear **Auto-Stash Inventory**.

Deposit and refill can use different stashes, and each stash has its own tab list. Some cells at the right of the inventory always stay free for new purchases and cannot be protected. Up to version 427 these are the rightmost four columns, so you can protect up to 40 cells. With many protected cells a large item may find no room, and POEFixer says so.

![Trade → Settings with Auto-Stash, protected inventory cells and currency refill](https://i.imgur.com/GdIktzq.png)

It works in both scan methods. What must be true for trading through the game window:

- The stash stands in your hideout and can be reached. For the guild stash, place it there too.
- The stash's tab list is visible, and your target tabs are not inside folders. They have to stand in its visible part. If none of the tabs you named is found there, nothing is moved and trading stops with a notice, unless **Use any free 12x12/24x24 tab** is chosen.
- **Move Key:** (T by default) is the key you use in the game for moving, and the game's control type is Click to Move. In the game, set "Input Method" to "Click to Move": [how](#click-to-move). It must be a keyboard key: if the game moves on a mouse button, bind a second key to Move in the game.

A tab counts as full at **Stash Full Threshold** (90 % by default). With Packages it stands on the same page. With **Memory (User-Mode)** it is behind **Advanced Settings...**, together with timing for slow connections, for example **Stash Open Delay (ms)**. Leave these as they are unless deposits fail.

If a deposit stops, check the tab names, the free space and the access to that stash.

<a name="click-to-move"></a>

### Set the game to Click to Move
<!-- kb: Character does not walk to the stash, the exchange NPC or the leader: in the game Options, Input, Input Method = Click to Move, not WASD -->

Whenever POEFixer moves your character, the game itself has to be set to "Click to Move". This goes for the way to the stash ([Auto-Stash](#auto-stash) and [currency refill](#currency-refill) with **Memory (User-Mode)**), to the NPC of the [Currency Exchange](#currency-exchange), and for [Follow Bot](#follow-bot). With "WASD" the character stays where it is, and the stash or the exchange does not open.

1. In the game open "Options" → "Input".
2. Set "Input Method" to "Click to Move".
3. Close the options and start the function again.

Trading with **Packages (Packet Snipe)** does not need it: there nothing is clicked in the game window.

<a name="currency-refill"></a>

### Refill currency from the stash
<!-- kb: Currency restock: keep Divine, Exalted or Chaos Orbs in protected inventory cells and refill them from stash tabs; why it does not refill -->

POEFixer can keep currency in the inventory and take new stacks from the stash. It never takes currency for a cell you have not set up.

1. In **Trade → Settings** turn on **Auto-Stash Inventory**.
2. Under Protected Inventory Slots, click a cell. It turns green: it is protected.
3. Right-click that cell and choose the currency. For one that is not in the list, use **Other currency** and type its exact English name.
4. With **Packages (Packet Snipe)**, set in the window **Currency stack amount** below which number the stack is topped up. 0 fills the cell only when it is empty.
5. Under **Refill currency from**, choose **Own Stash** or **Guild Stash**.
6. Under Currency Source Tabs, type the name of the tab that holds the currency and press **Add**. The Currency tab works too. Without a source tab nothing is refilled.

When it refills:

- With **Memory (User-Mode)**: when all cells of one currency are empty. One cell that still holds a single orb is enough to wait.
- With Packages: when a cell is empty or holds less than the amount you set.

If it does not refill, check:

- The name of the tab is written exactly as in the game, and it stands in the list of the right stash. Your own stash and the guild stash have separate lists.
- The source tab really holds this currency. If not, you get **Currency not found in stash**, or trading stops because the currency ran out.
- With **Memory (User-Mode)**, the list of all tabs is open at the side of the stash and the source tab is not inside a folder.
- With the guild stash as the source, your guild rank allows taking items from that tab. With Packages, a tab that gives nothing is left out for some visits: fix the rank or name another tab.

<a name="spend-limit"></a>
<a name="4-spend-limit"></a>

### Limit spending
<!-- kb: Trade → Spend Limit: stop a search after it has spent a set amount of one currency, reset the counter -->

1. Open **Trade → Spend Limit** and press **Add Limit**.
2. Choose the **Currency** and the **Limit Amount**. The amount must be above 0.
3. Under **Apply to Links**, tick the searches. With none ticked, the limit applies to all of them.
4. Press **Save**.

**Progress** shows how much has been spent. When a purchase would go over the limit, the search is paused, and a full counter shows **REACHED**. To go on, reset or raise the limit, then stop the search and start it again. The buttons in a row edit, reset or delete that limit; **Reset All** sets every counter to zero. The counters also start at zero after a restart of POEFixer. If you change the currency of a limit, its counter starts at zero again. **Limits per Link** shows for each search the limit that stops it first, and the others in brackets.

Good to know:

- A limit counts one currency only. With a limit for Exalted Orbs, an item for Divine Orbs is still bought. Add a limit for each currency you carry.
- It is not a highest price for one item. For that, use the [currency filters](#currency-filters) of the search.
- With **Memory (User-Mode)** and in Manual Buy, the item that would go over the limit is not bought. With Packages, one last item can go over the limit before the search pauses: leave room for it.

[Back to contents](#contents)

<a name="currency-exchange"></a>

### Trade on the Currency Exchange
<!-- kb: Currency Exchange: automatic buy, sell and flip orders, rules, market check, gold reserve, relisting, collecting -->

Open **Trade → Currency Exchange**. POEFixer places buy and sell orders on the in-game Currency Exchange by itself, between purchases or on its own, collects what finished and puts it in the stash.

Currency Exchange works in Memory and in Packages. In Memory it clicks the real exchange window, so it waits until the character stands in a hideout, the game is the active window and you have not touched the mouse or keyboard for 10 seconds, and it steps aside for any purchase; the page says what it is waiting for. With a key without packet trade the page is locked while Packages is selected. The character must be in a hideout with a Currency Exchange NPC. In the game, set "Input Method" to "Click to Move": [how](#click-to-move). In Memory the game must also use mouse and keyboard, not the controller interface.

1. Open **Rules** and press **Add rule**. Choose **Sell**, **Buy** or **Flip**, the item, what you trade it for and the amount.
2. Set the price: an **Exact price**, or a **Percent of market**. A Flip buys first and then sells what it received, with the spread you set. The spread is the least it asks: when the market has risen, it asks more.
3. Optional: **Per day** limits how much the rule trades in a day; the last order of the day is only as large as what is left. Under **When** add time windows with their days and hours. A window can have its own price, and with a price from the market also its own lowest and highest price. A rule that closes its order at the end of a window places nothing in the last 15 minutes of it (less in a window shorter than an hour).
4. The line under the editor shows the order the rule will place, or what is wrong with it. Press **Save**.
5. With **Start together with trade** on, the exchange runs whenever trade runs, as long as a rule is on. Press **Start without trade** to run it alone.

There can be 30 rules, with up to 4 time windows each.

The page **Options**:

- **Check the market** reads market prices for rules with **Percent of market**, every 5 minutes by default (**Interval, minutes**).
- **Gold reserve** (100,000 by default) and **Daily gold limit** hold back gold. **Slots kept free** leaves order slots for you.
- **Spend currency from protected cells**: off, a rule whose currency lies in a protected cell waits while trade runs.
- **Relist when the market moves** closes an order and places it again at the new price; every close loses the order's gold fee. **Market move, %** and **Relists per day** limit it.
- **Collect finished orders automatically** brings finished orders into the inventory. **Include orders placed by hand** collects your own orders too. A Flip needs automatic collecting: it sells only what was collected.
- **Deposit right after collecting** ends each collection with a stash visit; purchases wait meanwhile. Below it is the list of stash tabs.

Orders never take gold below your reserve or the trade minimum plus 50,000. A full stash tab gives a notification and the next tab takes over. With little free room the exchange collects in several trips and leaves protected cells alone.

**Orders** shows every order with its fill and a Close or Collect button; **Collect all** collects every finished one. Closing an order forfeits its gold fee. **Schedule** shows the week at a glance, and **History** shows what happened with today's and the week's totals. To choose which exchange events notify you, open **Configuration → Notifications**.

While the exchange waits, the page names the cause and often the time of the next try. A short loss of the connection, a slow market or a missed click needs nothing from you: it goes on by itself. In these cases you can do something:

| The page or the rule says | What to do |
|---|---|
| **You closed its order** | You closed the order here or in the game. It is not placed again, because that costs the gold fee a second time. Edit the rule, or switch it off and on, and it goes on. |
| **Its order ended unseen** | The order was closed or collected outside the exchange. Sell what it bought yourself, then switch the rule off and on: it starts again with a buy. |
| **Buy more per order** | The amount is so small that the sale could only ask far more than your spread. Raise the amount. |
| **Its items wait to be collected** | Collect them on **Orders**, or turn on **Collect finished orders automatically**. |
| **Waits for your open order on this pair** | Close or collect that order. |
| **Its time window is about to end** | Nothing: the rule goes on in its next window. |
| **No exchange NPC in the hideout** | Place the NPC in your hideout. The exchange then goes on by itself. |
| The state file could not be saved | Free some disk space, check that the program's folder is not read-only and that your antivirus does not block POEFixer. It goes on by itself. |
| The exchange stopped because of an error in the program | Press **Start** again. If it stops again, [send the log](#logs). |

<a name="trade-settings"></a>

### All settings of Trade → Settings
<!-- kb: Reference of Trade → Settings: auto-click, click count, search timeout, rate limiting, auto-hideout, purchase time at seller, defaults -->

**Trade → Settings** opens with every licence. Some settings are locked while a search or a purchase runs: stop it first.

| Group | What it does | More |
|---|---|---|
| **Scan Method** | **Memory (User-Mode)** or **Packages (Packet Snipe)** | [Trading](#trade), [Packages](#packages) |
| **Auto-Stash Inventory** | Puts purchases into the stash and refills currency | [Auto-Stash](#auto-stash) |
| **Trade data source** | How POEFixer reaches the trade site | [Trade Bridge](Trade-Bridge), [Trade cookies](Trade-Cookies) |
| **Automation Controls** | How it buys at the seller | below |
| **Teleport** | What happens when somebody else is buying the item | [Teleport settings](#trade-teleport) |
| **AFK Recovery**, **Auto Reconnect** | What happens after a disconnect | [Come back after a disconnect](#trade-recovery) |

**Automation Controls** with **Memory (User-Mode)**:

- **Enable Auto-Click** (on by default): POEFixer clicks the item for you. Off, it only alerts you and never moves the mouse; you travel and click yourself. An item then counts as bought only if you Ctrl+click it in the game.
- **Click Count** (1-10, default 5): the most clicks for one purchase. It stops as soon as the item is in your inventory. With several items from one seller, each counts as bought only when it has arrived in your backpack.
- **Search Timeout (sec)** (1-60, default 11): how long to look for the item in the seller's hideout. The loading screen does not count.
- **Hold CTRL on Click** (on by default): leave it on. Without it nothing is bought.

In both scan methods:

- **Enable Rate Limiting** (on by default): POEFixer pauses before the trade site's request limit is reached. Off, the site may block your address for a while. With **Browser extension** it does not slow anything down in advance; there, a waiting time that the trade site names stops all searches and Manual Buy until it is over, whatever you set here. How to need fewer requests: [Manual Buy](#live-search-and-manual-buy), [Live Search](#trade-teleport-limit).
- **Auto-Hideout (/hideout)** (on by default): the character returns to your hideout after the purchases. Off, it still goes home when [Auto-Stash](#auto-stash) has to make room.

**Packet Purchase** with **Packages (Packet Snipe)**:

- **Purchase time at seller** (3-60 seconds, default 10): how long one purchase may take after the character has entered the seller's hideout. An item that is already gone ends the visit at once.

<a name="trade-teleport"></a>

### Teleport settings
<!-- kb: Force teleport is gone or does not work any more: Item is in demand, teleport anyway! in Memory; Force teleport in Packages, ban warning -->

**Force teleport** no longer exists with **Memory (User-Mode)**: the trade site does not accept a forced first request any more. Use **Item is in demand, teleport anyway!** there instead. **Force teleport** is still there with **Packages (Packet Snipe)**.

These settings are in **Trade → Settings → Teleport**. They matter when another buyer is already buying the same item. Which one you see depends on the scan method.

**Item is in demand, teleport anyway!** (Memory (User-Mode) only, off by default): when the trade site answers that the item is in demand, POEFixer sends the request once more, like pressing "Teleport anyway?" on the site. The other buyer can still be faster.

**Force teleport** (Packages (Packet Snipe) only, off by default):

- Off: an ordinary travel request is sent first. Only if the game answers that another buyer is already buying the item, the program sends it once more, this time forced.
- On: the forced request is sent at once.

When you tick it, the program shows this warning and asks you to press **Enable anyway** or **Cancel**:

> VERY HIGH BAN RISK! Force teleport can result in a permanent account ban with no possibility of recovery. Use at your own risk. Successful travel does not guarantee that the item will still be available.

To turn it off, clear the box. That works at once. The choice is kept after a restart.

<a name="trade-recovery"></a>

### Come back after a disconnect
<!-- kb: AFK Recovery with Auto Log In for Memory, Auto Reconnect for Packages: what they do, defaults, how to turn off -->

**AFK Recovery** is shown with **Memory (User-Mode)**. It works while trading runs.

- **Auto Log In** (on by default): after a kick to the lobby or a loading screen that hangs, POEFixer presses Log In and Play in the game and goes on trading. Off, trading pauses until you have logged in yourself. A minimised game is brought back to the front for it.
- **Hung-load disconnect timeout** (10-300 seconds, default 120): how long a loading screen may stay before POEFixer disconnects the game and logs in again. A value that is too low breaks slow but healthy loads.

If the game closes, trading pauses, and a queued Manual Buy is cancelled. If AutoPot's **Auto-disconnect** put you in the lobby, POEFixer does not log in again: trading stops until you press **Resume**.

**Auto Reconnect** is shown with **Packages (Packet Snipe)**.

- **Reconnect automatically** (on by default): when the account session drops, POEFixer signs in again and goes on trading.
- **Attempts per outage** (1-10, default 3), **Wait before each attempt** (3-120 seconds, default 10).
- **Step timeout**: how long one step of the sign-in may take. Raise it on a slow connection.
- **Refresh the hideout instance (after sign-in and hourly)**: see [Keep trading running](#packages-keep-running).

[Back to contents](#contents)

<a name="packages"></a>

## Packages: trade with the game closed
<!-- kb: Packages (packet trade): POEFixer signs the character in itself and buys while the game is closed -->

Packages signs your character in from POEFixer. You can close the game, and it does not even have to be installed on that computer, but POEFixer must keep running. If you use Trade Bridge, keep the browser open too.

It needs a key with packet trade. Without one, the sign-in is replaced by a lock with **Unlock packet trade** ([licences](#free-and-paid)).

<a name="packages-questions"></a>

### Packages: a second account, a server, what others see
<!-- kb: Packet trade: play another account on the same PC, VPS without the game installed, Steam sign-in, session ended "never learned", what my character does -->

- **Can I play another account on the same computer meanwhile?** Yes. Start the game and sign in with the other account. Only the account that trades must not be in the game at the same time: signing it in there ends the trading session.
- **Can two accounts trade with Packages at once?** Not in one copy of the program. You need a second copy in its own folder and a second key with packet trade.
- **Does it run on a rented server (VPS)?** Yes, on one with Windows. The game does not have to be installed there. Turn on **Don't search for the game** in **Configuration → Settings**.
- **Can my computer be off?** No, POEFixer must run. Trading with the computer off is [TradeNode](TradeNode), a separate subscription.
- **Can I sign in through Steam?** No. Packages needs the e-mail and the password of the game account.
- **The session ended and the message says the terrain signature of the area "has never been learned". What now?** The character stands in a place the program cannot enter. Start the game normally, take the character to its own hideout, leave the game and sign in again under **Packages (Packet Snipe)**.
- **Where is my character?** It is online and waits in its hideout. It travels to the sellers and comes back. There is no game window to watch; **Trade Logs** shows what it does.
- **Is it safe?** No way of automatic trading is safe from a ban, this one included. Do not use an account you cannot afford to lose.

<a name="packages-sign-in"></a>

### Sign in to Packages
<!-- kb: Sign the game account in: Account email, Password, emailed Code, character, Remember on this machine, Disconnect, gateway -->

1. Stop active searches and open **Trade → Settings**.
2. Select **Packages (Packet Snipe)** as the scan method.
3. Enter **Account email** and **Password**. Use the game account that matches your trade-site sign-in. Leave **Character** empty to choose from a list later.
4. Tick **Remember on this machine** if POEFixer should keep the details. They are stored encrypted on this PC; without the tick nothing is stored.
5. Press **Sign in**. If asked, enter the emailed code under **Code** and press **Submit**. The code has 10 characters, 0-9 and a-f. If one is refused, a new one is emailed: enter the newest.
6. Choose your character with **Enter** if the character list appears.
7. Wait for **character online - ready to trade**, then start one search in **Trade → Links**.

Your trade website connection is still needed. Signing in to Packages does not replace [Trade Bridge](Trade-Bridge) or [trade cookies](Trade-Cookies).

Only one game session can use the account at a time. Before playing that account in the normal game client, stop trading and press **Disconnect**.

If the sign-in is refused, the line says "sign-in refused" with a number and the reason. The email or the password was not accepted: enter both again. The game was updated: your account is fine, update POEFixer or try again later.

The button **Settings** beside **Disconnect** opens the list of gateways, the game servers the sign-in can use. The closer the gateway is to you, the better. **Learn from client log** adds the gateways your game has used; the game path must be set in **Limited User** first. If the account is signed in when you choose another gateway, POEFixer asks first, then disconnects and signs in again through the new one. Your choice is kept after a restart.

<a name="packages-keep-running"></a>

### Keep trading running
<!-- kb: Packages in daily use: session ended, reconnect, hideout refresh, minimum gold, no room for the item, being online is not a purchase -->

- **Reconnect automatically**, under **Auto Reconnect**, signs in again after a lost connection ([details](#trade-recovery)). An email-code or character prompt still needs your attention.
- **Refresh the hideout instance (after sign-in and hourly)** (under **Auto Reconnect**, on by default): after every sign-in the character moves once into a new instance of its own hideout before anything is bought, so purchases start from a game server near the sign-in gateway. Then, once an hour while the character waits in its own hideout, it moves into a new copy of the hideout again, until the copy is on a different game server (at most 10 tries). The hourly refresh waits for a quiet moment and never sends the character home for it. Live searches pause and purchases wait a few seconds meanwhile. A character that signs in outside its hideout stays where it is.
- **Minimum gold** (50,000 by default) stops and disconnects Packet Trade when the character's gold is below it. The field is shown in **Trade → Settings** while **Auto-Stash Inventory** is on. Refill the character's gold before signing in again.
- A line about waiting for the gold balance means POEFixer is waiting for the current balance. Let it finish; it does not mean the gold is zero.
- [Auto-Stash](#auto-stash) and currency refill work without the game window. With **Auto-Hideout (/hideout)** on, the character goes home after a purchase and the stash visit follows; with it off, it goes home only when the inventory has to be emptied.
- With **Auto-Stash Inventory** off, Packet Trade stops when the inventory has no room for the item being bought. That item is not bought and no currency is spent on it. POEFixer shows the desktop notification **No room for the item: trading stopped**; if the **Trading stopped** event is on, Discord or Telegram tell you too. Free up inventory space in game (or turn on **Auto-Stash Inventory**), then press **Resume** in **Trade → Links**.
- If a seller's hideout is not supported yet, that purchase is skipped and the log says **Hideout Not Learned**. Other listings are not affected.

Being online shows that the character is connected. The purchase log shows whether an item was actually bought.

<a name="tradenode"></a>
<a name="tradenode-features"></a>
<a name="tradenode-regional"></a>
<a name="tradenode-easy"></a>
<a name="tradenode-subscriptions"></a>
<a name="tradenode-accounts"></a>
<a name="tradenode-schedule"></a>
<a name="tradenode-ips"></a>

## TradeNode: trade with your computer off
<!-- kb: TradeNode is a separate hosted service for PoE 2 and PoE 1 with its own guide page -->

TradeNode is a hosted service for Path of Exile 2 and Path of Exile 1. It keeps buying while your computer is off, and you control it in a web panel. POEFixer does not have to run.

Everything about it is on its own page, [TradeNode](TradeNode):

- [What it does](TradeNode#tradenode-features), [first setup](TradeNode#tradenode-first-setup) and [subscriptions](TradeNode#tradenode-subscriptions)
- [Game accounts](TradeNode#tradenode-accounts), [schedule](TradeNode#tradenode-schedule), [helpers near sellers](TradeNode#tradenode-regional) and [additional IPs](TradeNode#tradenode-ips)
- [Notifications](TradeNode#tradenode-notifications) and [help](TradeNode#tradenode-help)

You can move searches from **Trade → Links** to the panel and back with [export and import](#trade-groups).

[Back to contents](#contents)

<a name="maps"></a>

## Maps and overlays
<!-- kb: Radar, Expedition, Runeshapes, Campaign guide, Atlas and health bars: overlays over the running game -->

These features need PoE 2 running on this PC with your character in the game. Enable only the information you want to see.

<a name="radar"></a>
<a name="7-radar-poe-2"></a>

### Radar: find things on the map
<!-- kb: Radar (map hack, minimap overlay) needs a paid key, with everything in its tab: campaign guide, league mechanics, wisps, expedition; on and off -->

The **Radar** tab needs a paid key. That covers all of its pages: the campaign guide, league mechanics, the Wildwood wisps, buff icons, the Expedition planner and the Runeshape weights. It works with mouse and keyboard and with a controller.

1. Open **Radar** and turn on **Enable Radar Overlay**. Clear it to hide the radar.
2. Enter an area. In towns and hideouts the radar is hidden unless you change that in [General Settings](#radar-general).
3. Choose the icons for monsters, chests and exits in [Icon Management](#radar-icons).
4. Use [Objects](#radar-objects) to add a target and a route to it.

![Map overlay in game with routes, the walkable area and objects](https://i.imgur.com/fts7rV9.jpeg)

The other pages are **Campaign** ([guide through the acts](#campaign-guide)), **Grand Expedition** ([planner](#expedition)) and **RuneShape** ([weights and routes](#runeshapes)).

<a name="radar-limits"></a>

### What the radar cannot show from far away
<!-- kb: Abysses, strongboxes and essences cannot be shown from the start of a map; Supplies, Breach, Monolith and Waygate can -->

**Abysses, strongboxes and essences: no.** There is no icon, arrow or path to them before you come near. The game server sends them only then, so no setting and no paid key shows them earlier.

**Supplies, Breach, Monolith and Waygate: yes.** Their place is known as soon as you enter an endgame map, and the radar draws a path to each of them. **Monolith** here is the circle of stones of this league, not the crystal that holds an essence. See [Icons and league mechanics](#radar-icons).

The radar can show only what the game has already sent to your PC. The same goes for anything else that appears only when you walk up to it.

Known points of a map and rooms can be shown at once: add them with **Add POI from Map** or **Add Room from Map** in [Objects](#radar-objects). If you do not find a thing in one list, look in the other.

<a name="radar-general"></a>

### Radar general settings
<!-- kb: Radar General Settings: Terrain Overlay (Maphack), draw radius, hide in towns, on pause, distant entities, player names, In Game Zoom -->

Open **Radar → General Settings**.

| Setting | What it does | Default |
|---|---|---|
| **Terrain Overlay (Maphack)** | Draws the walkable ground of the area on the game map, also where you have not been. Choose its colour and border thickness beside the box | on |
| **Huge map draw radius** | On very large areas, such as Sekhema trial floors, draws only this far around you. 0 draws the whole map and can cost FPS | 2100 |
| **Hide in Towns/Hideouts** | No radar in towns and hideouts | on |
| **Hide on Pause** | No radar while the game menu is open | on |
| **Hide Distant Entities** | Hides objects farther than about one and a half screens | off |
| **Draw Player Names** | Writes the names of other players | off |
| **In Game Zoom** | Moves the camera farther out than the game allows. Tick the box, then set the factor from 1.0 (the game's limit) to 10.0 | off |

To turn one off, clear its box. **Terrain Overlay (Maphack)** shows more of the map than the game shows, and **In Game Zoom** changes a value inside the running game. The program shows no separate warning for them. That is not a promise that they are safe for your account: use them at your own risk.

If a notice says that In Game Zoom is paused, POEFixer could not check the data of the current game version. It comes back by itself after the data is updated.

<a name="radar-objects"></a>

### Objects, points of interest and routes
<!-- kb: Radar → Objects: PathFinder, points of interest, adding entities, POI and rooms from the map, editing and ignoring targets -->

Open **Radar → Objects**.

- **Enable PathFinder** (on by default) draws routes to your targets. **Multicolor** gives each route its own colour.
- **Points of Interest (POI)** shows labels of important places. **Text Background** makes them easier to read.

To add a target:

1. Enter the area. For an object or a point of interest, open the game map too.
2. Press **Add POI from Map**, **Add Entity from Map** or **Add Room from Map** and choose the target on the map. A room target leads to a room instead of a single object.
3. In the window, set the name, the colour, **Draw Path** and **Show as Icon**. **Always show path** keeps the route after you have reached the target. **Count:** is how many you expect; 0 shows all. Without it the route ends there, also when you come back to the same map.
4. Press **Save**. A target needs a path and an area id, or `*` for every area; the window says in red what is missing.

**Too many paths, or only some of them wanted, for example only bosses and expeditions:**

- Clear the box of a target you do not need. The program comes with many targets, such as bosses and exits.
- To keep the marker and lose only its path, press the edit button of the target and clear **Draw Path**.
- Supplies, Ritual, Breach, Monolith and Waygate are not in this list: press their gear in [Icon Management → League mechanics](#radar-icons).
- To have no paths at all, clear **Enable PathFinder**.

Your targets are listed under **Endgame**, **Acts (Level < 65)** and **Room Targets Endgame** or **Room Targets (Level < 65)**. Each row has a box to turn it off, a button to edit it and one to remove it. Targets under **Ignore** are never drawn.

You can put the three Add buttons on keys in **Hotkeys → System Hotkeys**. These keys work while the game or POEFixer is in front and you are not typing into a field.

![Radar → Objects with path, point-of-interest and object filter settings](https://i.imgur.com/StyMbBp.png)

<a name="radar-icons"></a>

### Icons, league mechanics and hidden monsters
<!-- kb: Icons on the map: path to the Supplies chest, Breach, Ritual, Monolith, Waygate; icon size; buried monsters; Wildwood wisps -->

Open **Radar → Icon Management**. Click an icon to choose another picture. The number beside it is its size on the radar; 0 hides it. **Size for all icons** with **Apply** gives every icon the same size, also those now at 0.

**League mechanics.** Yes, the radar shows the way to the Supplies chest, and to Ritual, Breach, Monolith and Waygate. Icon and path are on by default. They appear on endgame maps (area level 65 and above), not in the campaign. To change one of them:

1. Open **Icon Management → League mechanics** and press the gear of its row.
2. **Show on the radar** turns the icon and the path on or off.
3. **Draw a path to it** turns only the path on or off. Its colour is beside it.
4. **Keep the path until it is finished**: off, the path ends once you have come close.

If the block **League mechanics** is not there, your program is old: update it. An opened Supplies chest and a closed Breach leave the map. A finished Ritual, Monolith or Waygate keeps an inactive icon and loses its path.

Some monsters hide underground until you come near. The radar shows their icons too. To see a monster type only after it comes out, open the gear of that type in **Icon Management → Base Icons** and clear **Show monsters hidden underground**. The icon size of the type still applies: 0 hides it.

**Wildwood.** The wisps are part of the radar, so they need a paid key. Under **Azmeri Wisps**, choose the wisp markers you need. The Wildwood options can show remaining light, fuel wisps, light bombs and routes to the helpers. **Show wisp deposits**, **Route to fuel wisps and light bombs** and **Show fuel gauge in the Wildwood** turn each part on or off. To move the light display, open the POEFixer menu and drag it. Its gear button can also lock it or take it out of the game ([Arrange information windows](#info-windows)).

<a name="buff-icons"></a>

### Buff icons over you and monsters
<!-- kb: See buffs, debuffs and their stacks on monsters and bosses (decay, curses) and on you: Radar → Icon Management → Enable buff icons; paid key -->

POEFixer can show the active buffs and debuffs of characters and monsters as a row of icons: on the radar above the icon, in the game above the health bar. An icon can also show the number of stacks, for example of a debuff you put on a boss. It is part of the **Radar** tab, so it needs a paid key, and it is off by default. For your own buffs there is also the free plugin Buff Overlay.

1. Open **Radar → Icon Management** and turn on **Enable buff icons**.
2. Under **Base Icons**, press the gear beside a type, for example rare monsters.
3. Tick **Show** in the Radar column, the Game column or both. A type without a tick shows nothing.
4. Choose the **Timer** style, tick **Value** to see what the buff grants, and set the **Icon size**.
5. Below, tick the buffs to show under **Buffs** and **Debuffs**. **All on** and **All off** work on the buffs the search has found. **Hidden** holds buffs the game itself never shows.

**Show buff names** writes the name above each icon. Turn it on to find out which one to untick. **Max icons on radar** and **Max icons in game** (1-16) limit the row; the rest becomes +N. **Buff read radius** (20-400) is how far from you buffs are read; your own are always read.

To stop it, turn off **Enable buff icons**. Your choices are kept.

<a name="campaign-guide"></a>

### Campaign guide: what to do in the acts
<!-- kb: Exits, bosses, quests and permanent rewards on the campaign map (acts 1-6), with paths; part of the Radar, needs a paid key; no plugin needed -->

The campaign guide shows exits, area bosses and quest goals of the acts on the map, with a path to the next step. It is part of the **Radar** tab and needs a paid key. You do not need a plugin for it. It only shows the way: it does not play the campaign for you.

It draws where the story goes next, what gives a permanent reward and where each exit leads. It reads your character's quest progress from the game, so finished steps disappear.

1. Turn on **Enable Radar Overlay**.
2. Open **Radar → Campaign**. **Show the campaign guide** is on by default.
3. Under **Acts**, turn on the acts you want. Acts 5 and 6 are on by default. Acts 1-4 are off, because the older act targets in **Radar → Objects** cover them.
4. Under **What the radar shows**, choose the kinds of goals.

| Setting | What it does |
|---|---|
| **Use quest progress** | On: finished steps are hidden, the next step has a number. Off: everything in the area is shown |
| **Main story (always shown)** | The next story step and its exit. Click the colour to change it |
| **Permanent rewards** | Passive and weapon set points, Spirit, resistances, life, charm slots |
| **Useful** | Area bosses, crafting and vendor unlocks |
| **Optional** | Side objects and chests without a lasting reward (off by default) |
| **Goal names on the map** | Writes the goal's short name and its reward |
| **Destination names on area transitions** | Writes where a visible exit leads |
| **Names of the other exits** | Also names exits you do not need now; no route is drawn to them |
| **Info window with the next steps** | A small window with the next quest step, also in towns. Move it while the menu is open |

**This area** lists the goals of the area you are in. *Not located yet* means the place appears when you come closer.

**Old act helper (my targets)** turns your own act targets from **Radar → Objects** on or off in every area. Where the campaign guide is shown, it replaces them; tick **also in areas where the campaign guide is shown** to see both.

To stop the guide, turn off **Show the campaign guide**. If the page says that quest progress is not available for this game version, routes are still drawn and nothing is hidden.

<a name="runeshapes"></a>

### Runeshapes: weights, routes and prices
<!-- kb: Radar → RuneShape: weights on the map, path to the best Runeshape, glow runes, price currency, show/hide key, custom prices -->

The radar shows Runeshapes with their runes, the best reward and its price. Open **Radar → RuneShape** to rate them by the runes you like:

- **Show weights on map** writes the weight of the best rune combination beside each Runeshape: green is good, red is bad.
- **Path to best Runeshape** draws a route to the one with the highest weight. When you reach it, the route goes on to the next best.
- **Minimum weight**: no route when the best one is below this value. -100 means always.
- **Show glow runes** marks a monolith that has, or can get, a rune from your list on a glowing socket. Add a rune with **+ Add rune...**.

All four start off or at "always". Set the weight of each rune in the list on the same page.

For the look of the map tag, press the gear of Runeshape in **Radar → Icon Management**. There you choose what the tag shows (**Runes (sockets)**, **Reward**, **Color**, **Price**), the **Price currency** and the key for **Show/Hide Runeshape**. On **Custom Prices** you can give a price to a reward that has none; a price found automatically always comes first. A reward never takes the price of another tier or of an item with a similar name.

<a name="expedition"></a>

### Expedition: plan explosives and compare rewards
<!-- kb: Expedition helper: explosives, best route, gold frame in the combinations list, rune and relic weights, reward prices; Radar tab (paid key), not a plugin -->

The Expedition helper is not a plugin. It is in the program: **Radar → Grand Expedition**, and it needs a paid key like the rest of the radar. The default settings work; change the weights later if your build suffers from a certain rune.

Open **Radar → Grand Expedition**. **Enable Expedition planner** turns the planner on or off (on by default). **Show rune overlay** is a window with the runes the monsters will get on the planned route. It also lists the Remnants that an oil or barrel explosion takes.

- **Planner settings** lets you choose priorities and things to avoid. Read the suggested route before placing explosives. **Auto (from game)** reads the blast radius and distance from the map; leave it on.
- **Rewards** lists discovered rewards and their estimated value. Choose the current encounter or all discovered rewards.
- **Reward browser** turns the rewards list on or off. **Floating window** shows the list beside the game instead of only inside the menu.

![Expedition planner in game with numbered explosives and the rune overlay](https://i.imgur.com/lpN8hA7.jpeg)

The reward total uses one chosen or best available reward per monolith, not every possible choice added together. An unknown price is not a zero-value reward. Previously seen entries may remain listed when you move away.

On normal maps, **Target radius on normal maps** controls how far the planner looks for targets. Increase it if your own targets are missing; reduce it if the route includes a nearby expedition. It does not change Grand Expeditions.

**Prioritize expensive rewards** makes a Remnant whose reward is worth at least **Expensive from** a fixed stop of the route. **Biggest pack last** moves the largest group of monsters to the end of the route. Under **Chests/Strongboxes/Other weights** and **Relic weights**, 0 ignores a target and 100 always goes for it; a relic with a bad modifier can be set below 0 to avoid it. The modifiers of the relics are named in the language of the game.

**Rune weights** set what each rune is worth on the Remnant that adds it. **Transfer weights** set what a glowing rune is worth on every later Remnant the chain carries it to. Give a rune a high transfer weight and the planner puts its Remnant early in the chain, so the rune strengthens every Remnant after it. A rune without a transfer weight of its own follows its rune weight, and its slider is dimmed; right-click a slider to make it follow again.

A gold frame in the game's Runeshape Combinations list marks the combination the planned route counts on for this Remnant: one row, while the Remnant is on the route or inside the circle of a placed explosive. It is chosen by **Rune weights** and **Transfer weights**. With **Prioritize expensive rewards** (on from the start) a combination whose reward is worth at least **Expensive from** goes first; below that the frame does not follow the price. You can pick another row, and the planner then plans with it. Turning off **Enable Expedition planner** removes the frame together with the route. Green and red numbers beside the rows are something else: the [Ninja Pricer](#ninja-pricer) plugin writes the total rune weight there, from the separate weights in **Radar → RuneShape**.

![Radar → Grand Expedition → Planner settings](https://i.imgur.com/QV1C1lX.png)

**Waiting for expedition charge count** means the planner is waiting for game information. Wait until the encounter is ready before using the route.

An explosive placed on the marked point does not start a new calculation: the route moves on to the next point. The route is calculated again when you place an explosive away from it or undo a placement (it is hidden until the new route is ready), and when new targets come into view as you walk. In that case the rune window shows **plan outdated**, then **computing route...**, and the old route stays on screen until the new one replaces it.

<a name="atlas"></a>
<a name="11-atlas"></a>

### Atlas: choose your next map
<!-- kb: Atlas overlay (free): turn it on, show only the maps you want, search content, rewards and troops, routes, saved searches, which settings to use -->

The Atlas overlay works in the free version. You need no special configuration: turn it on and use the default settings. What to search for depends on what you farm.

Open **Atlas** and turn on **Atlas overlay**, then open the World atlas at the map device and close the inventory: the overlay hides while the inventory is open. There is no hotkey that turns the overlay on and off.

**Show only the maps you want.** Type them into the search on the **Search** page. While something is in the search, only the maps it finds have a card; all others lose their name. Clear the field and turn off the saved searches to see every map again. (With **Fog of War view** on, the maps in the fog keep their cards.) To give some maps a name or colour of your own, use a [map group](#atlas-display); a map itself cannot be renamed. The overlay also works inside a map while the Grand Mirror of Delirium chooses a map.

![Atlas overlay on the World atlas](https://i.imgur.com/6yS0rVn.jpeg)

On **Search**, type a map name, a content such as Breach, or a modifier; separate several with commas. Every match gets a line from the screen centre, and matches off the screen are pinned to its edge.

- Choose **Route through maps** to see the path through the revealed atlas. The number beside the target shows how many maps you must complete before it becomes available. While a route is not known yet, or a map cannot be reached, the match has its card but no line. A far match is pinned to the edge only while a part of its route is on the screen.
- **Distance limit** ignores matches in far regions.
- Put a term in quotes to find only that exact name, letter case included: `"Headhunter"` finds the Player Hideout reward Headhunter but not the modifier Headhunters. Without quotes, any part of a name matches in any letter case.
- **Also search map properties** finds content and modifiers, for example the English query `All Verisium Remnants` or `Area contains +3 Verisium Remnants`. It also finds a Player Hideout by its reward, for example `Divine Orb`, in the game's language or in English; the reward is shown as a label above that hideout's card, and its tooltip names the English reward when the game writes it in another language. It also finds a Recruitment Outpost by the troops it offers, for example `Spined Necromancer`, in the game's language or in English. The troops are shown as a label above the outpost's card; while they are ready to recruit, the label starts with their number, for example `27x Subdued Behemoth`, and Veteran or Elite troops show their rank after the name. Until an outpost can be entered, the game does not say how many troops it has, and the label shows no number. An outpost where the game shows 0 troops is not found by them, and its label starts with `0x`: its troops were all recruited, or a tower with a unique tablet opened the maps around it.
- The boxes under it choose what is searched: **Player Hideout rewards**, **Outpost recruits**, **Content and modifiers**, **Island rumours** and **Biomes**. Switch off **Map names** to find maps only by their properties. While **Outpost recruits** is on, a word of a troop's name, for example `Karui`, finds the outposts that offer those troops, but no army battle maps and no maps by their biome. Type more of the name to find those, for example `Karui castle`.
- Keep frequent searches under **Saved searches** and switch each on or off. Each draws in its own colour and can have **Own display settings**. The order is the priority: a map that several searches find takes the colour and line settings of the highest one, and the search box always comes first. Drag a search by the handle at the left of its row to move it.

If a setting hides maps that your search finds, a line under the search field says so, for example *Found 12 maps, 8 of them are hidden by Hide completed maps*. Press **Show them** to turn off what the line names, one setting or both. The line shows only while the Atlas is open. <!-- since 423 -->

![Atlas overlay Search tab](https://i.imgur.com/mArESoU.png)

<a name="atlas-hideouts"></a>

### Find Player Hideouts and what the search misses
<!-- kb: Player Hideouts (Mageblood, Headhunter, Divine rewards): not in the fog any more, how to find open ones, why the search misses maps, Atlas fog wall -->

**Player Hideouts in the fog of war: no.** They cannot be shown or searched any more, and neither can their rewards. The game (GGG) closed this, for good. It is not a bug of POEFixer and no setting brings it back. You have to uncover the Atlas there first.

**Player Hideouts on the open part of the Atlas: yes.** Open **Atlas → Search** and type:

- `"Player Hideout"`, in quotes, to find all of them, in the language of your game if it is not English. The word `hideout` alone also finds the maps you can claim as a hideout of your own and the maps with the Player Hideout Modifier, and those get in the way;
- or the reward in quotes, for example `"Headhunter"`. Separate several with commas: `"Mageblood", "Headhunter", "Mirror of Kalandra"`. In quotes the search finds only this reward. Without quotes, `Headhunter` also finds every map with the modifier Headhunters, and those maps get in the way. **Also search map properties** and **Player Hideout rewards** must be ticked; they are from the start. The reward stands above the card of the hideout.

If a map you expect is not found:

- The game loads the Atlas in parts, only around the place you look at. Scroll once quickly over the whole Atlas: the search finds the maps the game has loaded. Far away it can take a moment until the names appear.
- You see a wall of fog, or only a small part of the Atlas, also with the fog removed: the game itself shows the maps only up to a certain distance from your open maps. POEFixer cannot change that. Play maps in that direction.
- Type the reward in English or in the language of your game. In quotes it must be written exactly as in the game, capital letters included: `"headhunter"` finds nothing. The amount does not matter: `"Divine Orb"` also finds 10x Divine Orb.

**Settings that can hide a Player Hideout**, or another map, on the open part of the Atlas:

- **Hide maps you cannot enter yet** (Display, off from the start): hides every map without a completed map next to it, also when the search finds it. A Player Hideout you have not reached yet is such a map. Turn it off.
- **Hide completed maps** (Display, on from the start): hides the maps you have already completed, also from the search. Turn it off.
- Look at the line under the search field: it says how many of the found maps these two settings hide. **Show them** turns off the one the line names, or both. A completed map you can still enter is not hidden from a search. <!-- since 423 -->
- **Distance limit** (Search): below its highest value it leaves out far maps.
- **Map names** (Search): without this tick `"Player Hideout"` finds nothing. Without **Also search map properties** or **Player Hideout rewards** the reward finds nothing.
- A saved search that is switched on: while any search is on, only the maps that one of the searches finds have a card.
- **Fog of War view** (Display): while it is on, a map on the open part has a card only when a search finds it.
- **Draw a line to every match** (Search): without it nothing points to a found hideout outside the screen; you see it only when you scroll there.
- **Player Hideout reward** hidden on **Icons and biomes**: only the label with the reward goes, the card stays.

To give maps of one kind their own colour, put them in a [map group](#atlas-display).

<a name="atlas-castles"></a>

### Find castles on the Atlas
<!-- kb: Find the castles of a faction (Karui, Maraketh, Ezomyte Castle) on the Atlas, and only the castles: untick Biomes -->

Open **Atlas → Search** and type the name of the castle: `Karui Castle`, `Maraketh Castle` or `Ezomyte Castle`. The word `castle` alone finds the castles of all factions.

The maps of the region around a castle have its name as their biome, so the search finds them too, often dozens. To see only the castles:

1. Under **Also search map properties**, untick **Biomes**. Leave **Map names** ticked.
2. Type the name as your game writes it, for example `Замок маракетов` in a Russian game.

Nothing found? Scroll once quickly over the whole Atlas: the game loads its maps only around the place you look at. Tick **Biomes** again when you look for maps by their biome.

<a name="atlas-display"></a>

### Atlas: display, icons, highlights and map groups
<!-- kb: Atlas pages Display, Icons and biomes, Highlights and Map groups: map cards, hiding completed maps, fog of war, colours -->

On **Display**, the **Preview** shows your map cards as they look in game. Set **Overall size**, the card colours, **Hide completed maps** and **Hide maps you cannot enter yet**. **Fog of War view** shows the maps still in the fog within the screen, with their connections. **Availability lines** colour each connection by whether the map can be entered now. The game marks an outpost completed once you recruit its troops, so **Hide completed maps** hides it too.

A completed map that you can still enter, a failed citadel too, stays visible while a search finds it, although **Hide completed maps** is on. A completed map that you can no longer enter stays hidden. <!-- since 423 -->

![Atlas overlay Display tab with the Preview of map cards](https://i.imgur.com/0ZhoXMe.png)

On **Icons and biomes**, choose where content icons appear and which content types show (the **Recruitment Outpost troops** label is one of them); hover an icon on the atlas for its description. Biome borders colour each card by its map's biome.

![Atlas overlay Icons and biomes tab](https://i.imgur.com/zfNvUlu.png)

On **Highlights**, hover an Uncharted Waters ship to highlight the maps its charting opens. Hold **Ctrl**, or your **Pin key**, to keep the highlight while you move the mouse. While the Grand Mirror chooses a map, every valid target glows. The island-rumours table appears on hover; Ctrl+Alt moves it and pins it. A rumour reads as the game writes it in your game language (an English game shows the overlay's own English line), its activity in the program's language; the search finds both, and the English words too.

![Uncharted Waters ship highlight pinned with Ctrl, with the island-rumours table](https://i.imgur.com/kFXvcf0.png)

On **Map groups**, the cards of a group's maps take its colours. A group's names match not only map names but also a Player Hideout's reward, a Recruitment Outpost's troops, and a map's content, modifiers and island rumour. On the atlas, Ctrl + left click a map card to put the map in a group or a saved search. **Use as saved search** turns a group into a saved search.

<a name="atlas-advanced"></a>

### Atlas: position, controller and zoom
<!-- kb: Atlas → Advanced: Shift X and Y, Force the controller layout, Atlas zoom with the program's ban-risk warning -->

Open **Atlas → Advanced**.

- **Shift X** and **Shift Y** move the whole overlay. Use them only if every card sits off its map icon by the same amount.
- **Force the controller layout**: tick it only if the overlay does not find the atlas while you play with a gamepad.
- **Enable zoom** zooms the atlas farther out than the game allows. It is off by default. The program shows this warning and asks for **I understand, enable**:

> Atlas zoom works by injecting a call into the game process (a short-lived remote thread that runs the game's own zoom function). This is exactly the kind of action anti-cheat systems look for, so using it carries a real risk of detection and a ban. Use it rarely and at your own risk. If unsure, leave it off.

To stop using it, clear **Enable zoom**. **Reset all** at the top of the tab restores the default Atlas settings.

<a name="atlas-report"></a>

### Atlas shows nothing: send an Atlas report
<!-- kb: The Atlas overlay does not work or shows nothing: inventory, search, game patch; then make an Atlas report and send it to support -->

If the overlay shows nothing on your atlas, check first:

1. **Atlas overlay** is on, your character is in the game, and the inventory is closed.
2. The search field is empty and the saved searches are off: a search that finds nothing hides every card.
3. The game had an update just now? Wait until POEFixer has its new game data, or install its update.
4. Restart POEFixer.

If it still shows nothing, press **Atlas report** at the top of the tab and open the Atlas at the map device; press **The Atlas is open now** if the report does not start by itself. A text file is saved in the `Logs\Atlas` folder, and **Open folder** shows it. Send that file to support. It describes the program, the game and your Atlas settings and holds no license key, account or character data.

<a name="temple"></a>

### Temple: plan the Vaal Temple and see the next move
<!-- kb: Temple tab (free): layouts of the Vaal Temple, where to place each card, what falls when it closes, medallions, import of planner links -->
<!-- since 425 -->

The **Temple** tab helps you build the Vaal Temple of Atziri (Fate of the Vaal). It reads your temple, the cards on offer and your medallions from the game, compares them with a plan and tells you which card goes where, and why. It only reads and shows: you place the cards yourself.

1. Open **Temple** and its page **Plans**. Choose a plan and press **Follow this plan**. For a first temple take *Boss rush* (the easiest) or *Smithy ring*.
2. In the game go to the Vaal Ruins and click the Temple Console once. The game loads the temple only then, so before that the tab asks you to open it, or shows the last temple of the character you play. Do the same after a new area.
3. Open the page **Assistant**. The numbers on the board and in **Next moves** are the order in which to place the cards; the lines under each move say why. A card named under **Better left out** gains nothing now.

A cell is named by a letter and a digit: E9 is the entrance, E1 the cell before Atziri. On the board blue means still to be built, red means that a room of yours stands in the way of the plan, and a white arrow that a room needs a higher tier. A **Path** card is drawn with its open sides, because only the right shape fits.

**Crystals** at the top of the tab is how many you hold, out of 60; the program reads it when you open the Temple Console with this tab open, so on maps the number can be old. For maps use [Farm Counter](#farm-counter-crystals).

**You already have a temple?** Nothing has to be torn down. On **Plans** the green line of each plan says how many of your rooms it can use. When rooms or the Architect are in the way, the **Assistant** offers **Change the plan to fit my temple**: it saves a copy of the plan that keeps your rooms and leads the road around them, and says what that costs. When a plan would use clearly more of your rooms the other way round, it offers **Mirror the plan**. Plans with an order of building go on to the next stage by themselves.

**Only want the shortest road?** On **Plans**, under **From your temple**, press **Road to Atziri** or **Road to the Architect**: the program makes a plan with the fewest new paths through the temple you have.

**When the temple closes** some rooms and paths fall. The game does not publish how many, so the numbers are estimates; after three of your own closes the program uses what it counted in your temple. Rooms at the end of a chain go first. **Mark what can fall** shows them on the board. Attach cheap spare rooms as dead ends: they can fall instead of the rooms you want. If you are going to kill a boss, choose **After a boss** there, and the moves count on the greater loss. After a close the tab names the cells you lost. When a room or path falls that others hang on, a **temporary path** is left in its place, drawn with a broken frame. A room can stand beside it, but no path card can be joined to it.

**Medallions.** The list says for each medallion you hold whether to use it, and on which room, or to keep it. When the Architect's console offers Restricted Rooms, the three best are listed with their cells. Which vaults you prefer you choose on **Rooms**; that choice counts with a plan too.

**A layout from a video or a guide.** Copy its link, open **Plans** and press **Paste**. The links of sulozor.github.io, poe2way.com, exiledb.com, ninthskygames.com and ex3ma1.github.io work, and so does a message that contains one. **Copy link** makes such a link from your own plan. On **Editor** you can draw a plan or change a copy of one. After a click on another plan, **Imported layout** shows the pasted one again.

**No plan, or not at the game?** Without a plan the moves follow the rooms you mark with a thumb up on **Rooms**. When the program cannot read the temple, press **Mark by hand** and draw it on **Editor**; then choose the cards you are offered on **Assistant**. The next time you open the Temple Console, the temple from the game takes the place of the marked one.

**Over the game:** tick **Show the next moves over the game** on **Assistant**. A small window then shows the board and the numbered moves while you have cards to place. If you took Atlas passives of the temple, tick them under **Temple → Settings**.

<a name="health-bars"></a>
<a name="10-healthbars"></a>

### Health Bars: make health easier to see
<!-- kb: Health bars (free) over monsters, party and you: turn on or off, groups, text, culling mark, hide bars of one monster kind -->

Open **Health Bars** and turn on **Show health bars**; clear it to hide them. The **Preview** at the top draws every group exactly as it looks in game; click a sample bar to edit its group.

![Health bars and buff icons over monsters in game](https://i.imgur.com/bsrMHeB.png)

On **Appearance**, pick a group: **Normal**, **Magic**, **Rare**, **Unique**, **Minions**, **Party** or **You**. For each group choose the rows to show (**Life**, **Energy shield**, and **Mana** for your own character), the size, the **Segments**, the **Text** above the bar and the colours. **Only when damaged** keeps big packs readable: untouched monsters draw nothing. **Rarity frame** outlines the bar in the rarity colour while life stays red.

Text formats: **Percent** (`72%`), **Short** (life plus energy shield, `8.30K`) and **Current / maximum** (`7500/10000`, each resource in its own colour). For your character, the maximum is the capacity after reservation, and values above it stay visible, such as `7500/5000`.

![HealthBars Appearance tab with the Rare group selected](https://i.imgur.com/U3L0Jbd.png)

On **Behaviour**, choose where bars appear (**In towns**, **In hideouts**), how they move (**Smooth movement**, **Damage trail**, **Fade in and out**), the overall **Bar scale** and **Text size**, and the **Culling Strike** mark. The mark is drawn on enemy bars only, at the game's 30 / 20 / 10 / 5 % unless you raise the numbers to match your build.

![HealthBars Behaviour tab](https://i.imgur.com/jOpwQGh.png)

On **Hidden monsters**, add part of a metadata path, or click a monster in the nearby list, to take that kind's bars off the screen. Your own bar is never hidden.

If the screen is crowded, turn on **Only when damaged** for more groups before reducing every bar's size.

<a name="automation"></a>

## Automation
<!-- kb: AutoPot, hotkeys, AutoCraft, Smoother and the Windows user launcher -->

Set up one action at a time and check it in game before adding more.

<a name="auto-pot"></a>
<a name="6-autopot-poe-2"></a>

### AutoPot: use a key when a vital is low
<!-- kb: AutoPot (free): press a flask key when life, mana, shield or ward is low; Auto-disconnect; why it does not press; DualSense and other controllers -->

AutoPot works in the free version.

1. Open **AutoPot** and turn on **Enable AutoPot**.
2. Enable the vital you want to monitor: **Life**, **Mana**, **Shield** or **Ward**.
3. Set its **Trigger** level.
4. Press **Set key** and choose the flask or action key you use in game.
5. Set **Repeat delay** so the action is not repeated more often than you want.

Each vital has its own settings. At first, Life presses key 1 and Mana presses key 2 at 50 %; Shield has no key and Ward is off. With no key assigned, a vital only displays its value. Right-click a binding to clear it.

**Auto-disconnect** is a separate optional action with its own level. Under **Action** choose what it does:

- **Disconnect** closes the game's connection at once and you land in the lobby. It also works with the game window in the background and while the game menu is open (in a party the game runs on behind the menu). If Windows does not let the connection be closed, the potions go on and the disconnect is tried again.
- **Pause (Esc)** presses Esc to open the game menu, in keyboard and controller mode alike. It presses once per dip; if a panel or the chat was open, it presses again, at most three times (when a rule's key is a controller button, a repeat may press Start). While you hold Ctrl, Alt or the Windows key it waits, because Esc with them goes to Windows. Once you close the menu yourself, it does not press again until the vital is a few points above its level or you change area. The game truly pauses only when you play alone; in a party the menu opens but the game runs on. Keep the game window in front.

**AutoPot does not press:**

- Read the status on the page: it names what AutoPot waits for, for example the game or the data of your character. **Current Vitals** shows your real life and mana, also before AutoPot is turned on.
- It waits in towns and hideouts, and while the game menu is open. Test it on a map.
- The game window must be in front.
- It knows only how much life, mana, shield or ward is left, in percent. If your build needs another rule, for example a buff or a number of monsters, make a [custom hotkey](#hotkey-conditions).

**Controller (Xbox, DualSense, DualShock).** All of them work, the PlayStation ones since version 412: update POEFixer if yours is older. No virtual Xbox controller is needed.

1. Connect the controller and switch the game to controller mode.
2. In **AutoPot**, press the controller button beside the key and choose the button from the list. Xbox and PlayStation names are shown together. (A press on an Xbox controller is recognised with **Set key** too; for a PlayStation controller, use the list.)
3. Keep the game window in front and look at **Input Device** on the same page: it says whether the controller is ready and, if not, what is missing. In [Hotkeys](#hotkeys) you choose buttons the same way.

Controller output becomes active when AutoPot or Hotkeys is running with an enabled controller binding. Repeated controller presses have a minimum 200 ms cycle; shorter intervals run at this limit.

<a name="vitals-overlay"></a>

### Your life, mana and shield on the screen
<!-- kb: Vitals Overlay in AutoPot: show life, energy shield and mana in the game, seven styles, size, numbers, moving it -->

1. Open **AutoPot** and turn on **Enable AutoPot**.
2. Enable the vitals you want to see. Leave **Set key** empty for a vital that should only be shown.
3. Under **Vitals Overlay**, tick **Show in game**.
4. Choose one of the seven styles under **Display Mode**, for example **Horizontal Bars** or **Circular Indicators**, and the **Overlay Size**. **Show numeric values** shows 1500/3000 instead of percent.

To move it, open the menu and drag it in the game. To hide it, clear **Show in game**.

<a name="hotkeys"></a>
<a name="12-hotkeys-custom-hotkeys"></a>

### Hotkeys: put actions on a key
<!-- kb: Keys of the program itself (menu, stop trade, pause, auto loot, radar targets) and their defaults; what has no hotkey -->

**System Hotkeys** are the keys of the program itself. Click one and press the new key; the button beside it clears it. It can be a controller button too; a PlayStation controller works here only when Windows sees it as an Xbox one, for example through Steam Input. A click elsewhere ends the choice and keeps the old key.

![Hotkeys tab with a hotkey group and System Hotkeys](https://i.imgur.com/xfeQR7o.png)

| Hotkey | What it does | Default |
|---|---|---|
| **Show/Hide Menu** | Shows or hides the menu. The left mouse button cannot be used for it | Insert |
| **Stop Trade Operations** | Stops every search and Manual Buy, also a purchase under way and the trip home | none |
| **Pause Live Search** | Pauses the running searches; press again to go on | none |
| **Show/Hide Runeshape** | Runeshapes on the radar | none |
| **Toggle auto loot** | [Auto loot](#auto-loot), only while you play with the menu closed | none |
| **Add Entity from Map**, **Add POI from Map**, **Add Room from Map** | Adds a [radar target](#radar-objects) | none |

[AutoCraft](#auto-craft) uses Ctrl+Alt to pick an item and Esc to stop. Ctrl+Alt also has actions on Atlas screens, so use it in the correct screen.

There is no hotkey for starting AutoCraft, for the radar or for the Atlas overlay.

<a name="menu-key"></a>

### The menu key does not work, or you set a wrong one
<!-- kb: Show/Hide Menu bound to a wrong key, mouse button or forgotten: get Insert back in the menu or in config.json -->

If you can still reach the menu (for example with the POEFixer icon beside the Windows clock): open **Hotkeys**, click the key at **Show/Hide Menu** and press Insert.

If you cannot, put the key back in the settings file:

1. Close POEFixer.
2. In the POEFixer folder, open `Configs\general\config.json` with Notepad.
3. Find `"hotkeyMenuToggle"` and change its number to `45`. That is the Insert key. Leave the comma at the end of the line. If `"hotkeyMenuToggleMod"` below it is not 0, set it to `0`: it is Ctrl, Shift or Alt that has to be held too.
4. Save the file and start POEFixer.

If you had set the left mouse button: the present version refuses it and goes back to Insert at the next start. Update POEFixer if yours is older.

<a name="hotkey-conditions"></a>

### Custom hotkeys: conditions, combos and macros
<!-- kb: Press a skill key by itself when life, shield, a buff or monsters match; do all conditions have to match; Chain and Trigger Mode; key combos -->

A custom hotkey presses a key of your game for you, for example a skill or a flask. The key you set on it is the key POEFixer **presses**, not a key that you press to start it. It works by itself as long as its conditions are met.

1. Open **Hotkeys**. Under **Custom Hotkeys**, press **Add Group**, then the plus button of the group.
2. Set the key of the skill, for example Q.
3. Press **Action** and add **Repeat**. It presses the key again and again; the slider beside it is the time between two presses.
4. Press **Action** again for each condition: **Health**, **Mana**, **Energy Shield**, **Charges**, **Buff/Debuff** or **Monster Count**.

**Do all conditions have to match?** With **Repeat**: yes, all of them (AND). Without **Repeat**: no, each condition presses the key on its own, so one is enough. If your hotkey fires although one condition is not met, **Repeat** is missing. Inside one **Buff/Debuff** condition with several rows, **Match** decides: **ALL** or **ANY**.

**Press a flask when it is full.** Set the key this flask has in the game, add **Repeat** and the condition **Flask Charges**, and choose **Life flask** or **Mana flask** and **Full**. Use it for a flask that should be drunk every time it reaches its maximum, for example Cradle of Blood. **Charges** and **Percent** compare with a number of charges or a share of the maximum instead. The line under the condition shows how many charges the flask holds now. <!-- since 425 -->

Example: press Q when the energy shield is below 70 % and a buff is missing. Key Q, **Repeat**, **Energy Shield** below 70, and **Buff/Debuff** with the name of the buff and a tick at **NOT**.

**The name of a buff:** it is the game's internal name, not the one you see in the game. To find it, install the free plugin Buff Overlay, press **Pick** under **What to watch** while the buff is on you, and copy the name. Names with the old ending `_79` still work.

**Combos.** **Chain** presses the key of a second hotkey after the first one, with a delay that you set. Add **Chain** to the first hotkey and choose the second one in the list. **Trigger Mode** says what starts it: The list stands at **Then press:**. Several chains on one hotkey all run.

| Trigger Mode | The second key is pressed after |
|---|---|
| **Program Only** (default) | POEFixer has pressed the first key |
| **User Key Press** | you have pressed the first key yourself |
| **Both** | either of them |

The second key is only tapped, not held. It no longer works by itself, only through the chain. So a combo such as "hold a skill and let go at the right moment" (for example a perfect Snipe) cannot be made with it, and there is no ready configuration for it.

**What the conditions cannot see:**

- Buffs and debuffs of monsters. **Buff/Debuff** looks only at your own character; **Monster Count** only counts monsters near you by rarity.
- Windows of the game such as the Temple or the army screen: a hotkey goes on there. Clear the box of its group while you use them.
- The amount of Rage. Rage is not a buff, so **Buff/Debuff** has no name for it and Buff Overlay does not list it. For Blood Rage use **Repeat** and **Monster Count**, as in [the next section](#hotkey-skill-ready). The key is then pressed as soon as the game allows the skill, also with very little Rage. <!-- until 428 -->

Two more actions: **Hold** keeps the key down for a set time, over and over; on its own it does not wait for conditions. **Mouse move** moves the cursor to a monster, a chest, a shrine or another target. With it, all conditions beside it must match, and it takes only targets on the screen. For chests, **Any** takes every chest and **Strongbox** every kind of strongbox.

**Focus** limits a hotkey to when the game window is in front, **InGame** to active play, and **Safe Zone** switches it off in towns and hideouts. All three are on at first, so test on a map. There can be 30 hotkeys with up to 10 actions each. The box of a group turns the whole group on or off. Custom hotkeys do nothing while the menu is open. **InGame** also holds a hotkey back while the game's own menu is open.

<a name="hotkey-skill-ready"></a>

### Press a skill as soon as it is ready
<!-- kb: Use a skill when it is ready, off cooldown or has enough Glory (warcry, Ancestral Cry, Blood Rage): no such condition, how to do it with Repeat -->

There is no condition "the skill is ready": a hotkey does not see the cooldown of a skill or its Glory. You do not need a timer for it either. The game does not use a skill that is not ready, so let the hotkey press often, and the skill comes with the first press after it is ready:

1. Set the key the skill has in the game and add **Repeat** with about 500 ms.
2. Add **Buff/Debuff** when the skill gives you a buff: type its name, tick **NOT** and untick **Count**. Then the key is not pressed while the buff is on you.
3. Add **Monster Count**, choose `>` and 0, so that nothing is pressed without monsters near you.

With **Repeat** all conditions have to match. If the presses get in the way, raise the time of **Repeat**.

Example Ancestral Cry: it spends Glory, which you gain by igniting enemies, so a timer does not fit it. The name of its buff is `ancestral_cry`.

<a name="auto-craft"></a>
<a name="9-autocraft"></a>

### AutoCraft: stop when the item matches
<!-- kb: AutoCraft (free): roll one or several items with an orb until they have the modifiers you want; what it cannot do; the mouse does not move; frame colours -->

AutoCraft uses one kind of currency, for example the Chaos Orb, on an item again and again until the item has the modifiers you want. It works in the free version. It is part of POE2Fixer; TradeNode and POE1Fixer do not have it.

- It always needs at least one wanted modifier: without one, **Start Crafting** stays off. So you cannot use it only to corrupt waystones, or to put a currency on items without looking for something.
- One craft uses one currency. It does not switch from one orb to the next by itself.
- The mouse does not move? That is normal when the item and the currency are both in your inventory. Look at the item: its modifiers change. The mouse moves only for a craft in the stash.

1. Open **AutoCraft**, turn on **Enable AutoCraft** and open your inventory or stash in the game.
2. Hover the item and press Ctrl+Alt once. To craft several items in one run, press Ctrl+Alt over each of them; over a picked item it takes that item out again. Closing the craft window clears the list. Left Ctrl with the right Alt key (AltGr) does not count.
   Leave the item in its cell until the craft ends: the program remembers the cell and does not follow an item you move.
3. Choose the crafting currency and set a **Limit** on its use. A new template stops after 10; raise the number for a longer craft. With several items, the limit is for each item. A template with no currency yet, such as a new one, takes the Chaos Orb when there is one where the craft takes its currency from (**Take from**, your inventory by default). Every craft starts with the full limit, and never more than the limit is used.
4. Under **Modifiers you want**, type part of a modifier's text and add the modifiers you need. Each one asks for a tier ("T1+" means this tier or a better one for this type of item) or for values you enter. Type values as the game shows them, for example 30 for 30 Life Regeneration per second.
5. Arrange the conditions, read **The craft ends when the item has**, then press **Start Crafting**. Press Esc or Ctrl+Alt to stop.

A tier that cannot roll on the item's base is grey in the list: a Waystone (Tier 15), for example, only gets T2. A modifier this base never gets at all, such as evasion on a body armour with armour only, is at the end of the list with a mark.

While the craft window is open, each picked item has a coloured frame in the game: light blue is waiting, orange is being crafted, green has the modifiers, red ended without them. A yellow frame only marks the item under your mouse; it does not mean that the item is picked.

With several items, the craft takes them in turn with the same currency and conditions, and goes on to the next one when an item is done, reaches its limit or cannot get the modifiers. The **Items** list in the craft window shows how each one stands. The next item you pick after a craft starts a new list, without the items the craft is done with.

Items can lie in your inventory and in different stash tabs. **Take from** sets where the currency comes from: your inventory (the default) or a stash tab. Open the stash once so that its tabs appear in the list. The craft opens the tabs itself, but not the pages inside a tab, such as those of a map tab: open the page with the items before you start. When an item lies in another tab than the currency, stacks of the currency are first moved into your inventory: keep a cell free there. What is left stays in your inventory.

A craft that works in the stash uses your mouse. Keep the stash open and the game window in front, and leave the mouse alone until the craft ends; a small strip at the top of the screen shows the progress. Esc or Ctrl+Alt stops it.

A craft stops by itself when POEFixer needs the game for a purchase, a trip to the stash or the login. Start it again afterwards.

The modifier search also accepts modifier text and affix names in your game's language; the list then shows the modifiers in that language, with the English text in the tooltip. Hybrid modifiers, which give several stats at once, are in the same list.

<a name="auto-craft-conditions"></a>

### AutoCraft: combine conditions
<!-- kb: AutoCraft conditions OR, AND, AND ANY OF, the list of variants that end the craft, impossible conditions -->

How the modifiers you add work together:

- **OR**: entries that stand apart are alternatives. Any one of them ends the craft.
- **AND**: drag one modifier onto another to bind them into a set. The item must have every modifier of the set. A set can hold more than two.
- **AND ANY OF**: a modifier that must come together with any one modifier of a set. Drag it onto the dashed strip under the set. It can be paired with several sets.

Click a tag to change it; **Undo** takes back your last change. The pencil button changes a modifier's tier or values.

For example, bind Life and Fire Resistance into a set, then pair Spirit with that set. The craft ends on Life with Fire Resistance, on Spirit with Life, or on Spirit with Fire Resistance.

**The craft ends when the item has** lists every variant that ends the craft. When a variant can never happen on this item with this currency, the list says why: for example, a Chaos Orb replaces one modifier with another, so an item with one modifier never gets two. When no variant is possible, **Start Crafting** is disabled; with several items, the craft passes over such an item.

Templates made in earlier versions are converted. One that cannot be converted exactly opens with its modifiers switched off and a notice: check them and switch on what you need.

<a name="auto-craft-settings"></a>

### AutoCraft: speed, templates and history
<!-- kb: AutoCraft Settings (Click speed, Reroll wait, Default limit), Templates export and import, History -->

**Settings**:

- **Click speed** (-10 to +10): 0 is about half a second per click, +10 about 50 ms, -10 about 3 seconds. Lower it if clicks are missed.
- **Reroll wait (ms)** (800 by default): how long to wait for the new modifiers. Leave it at 800; that fits most connections and there is no other best value. Raise it only if AutoCraft clicks again before the game shows them. A lower value does not make the craft faster: it goes on as soon as the modifiers have changed.
- **Default limit** (10 by default): the **Limit** a new template starts with.
- **Pick up the currency again when it runs out on the cursor**: on, the craft takes more of the same currency from your inventory and goes on.

**Templates** keep repeated setups. Tick templates and press **Copy to clipboard** or **Save to file** to share them. To bring some in, choose the source, press **Show templates**, tick the ones you want and press **Import selected**. Nothing of yours is replaced.

**History** shows your last 1000 finished crafts, the currency they used and the average amount spent per find. **Clear history** empties it.

<a name="auto-craft-problems"></a>

### AutoCraft does not start or stops early
<!-- kb: AutoCraft messages: item is not in its slot (Target item not found), currency ran out, limit reached, modifiers do not change, stash closed; Start disabled -->

| What you see | What to do |
|---|---|
| Ctrl+Alt opens nothing | Turn on **Enable AutoCraft**, open your inventory or stash in the game and hover the item. |
| The mouse does not move | Normal when item and currency are in the inventory. See whether the item's modifiers change. |
| **The item is not in its slot. Select it again with Ctrl+Alt.** In the log: Target item not found | The item is no longer in the cell where you picked it, or the program cannot read it there; a red frame marks that cell. Put the item into a free cell, also when it hangs on the mouse cursor, and leave it there. Close the craft window, which clears the old pick. Then hover the item and press Ctrl+Alt once: a second press takes it out again. Beside its name at the top of the window you must see its rarity and item level. |
| The search finds no modifiers | Write the modifier in English or in the language of your game, and only a part of it. Check **Game language** in **Configuration → Settings**. |
| **Start Crafting** stays off: **Add at least one modifier.** | AutoCraft needs something to look for. It cannot use a currency without a wanted modifier. |
| The currency ran out | The currency must lie where **Take from** says: in your inventory by default, not in the stash. Put more there or choose the stash tab. |
| Limit reached, nothing found | Raise **Limit** and start again. |
| The item's modifiers do not change | This currency cannot be used on this item, or a click was missed. Lower **Click speed** and raise **Reroll wait (ms)**. |
| **Start Crafting** cannot be pressed | Read **The craft ends when the item has**: it says why the modifiers cannot come together on this item. |
| It stops on a modifier you did not want | Entries that stand apart are alternatives: any one of them ends the craft. Bind the modifiers with [AND](#auto-craft-conditions). |
| The stash is closed | Open the stash in the game and start again. |
| The craft stopped because the program needed the game for a purchase or another automatic action | Start it again when that is over. |
| **Start Crafting** stays off: the program is buying or moving items in the game | Wait until that is over. |

Try new conditions on a cheap item first.

<a name="not-available"></a>

### What POE2Fixer cannot do
<!-- kb: There is no map bot, campaign bot, boss bot, army screen helper, coop for one controller, party distance warning, snipe timing, renaming of maps -->

Customers often look for these. They do not exist, neither in the free nor in the paid version, and not as a plugin in the Plugin Manager:

- a bot that clears maps, plays the campaign or fights bosses by itself. [Follow Bot](#follow-bot) only follows another player;
- help for the army screen;
- a warning when a party member is too far away;
- a key press at the perfect moment of a skill such as Snipe;
- one controller for two characters;
- other names for the maps of the Atlas, or one health bar colour for one certain monster.

Plugins of other authors may do more: see [Plugins from other authors](#plugins-from-github). Ideas are welcome in the Discord channel for bug reports and ideas.

<a name="camera-zoom"></a>

### Zoom the camera out
<!-- kb: Three ways to zoom out the game camera: Smoother (free), the plugin Get Back My Zoom (free), Radar In Game Zoom (paid key); Atlas zoom -->

| Where | How | Needs a key |
|---|---|---|
| Plugin Get Back My Zoom | Install it in the Plugin Manager and tick the zoom on its tab. Then use the mouse wheel. Works in the running game | no |
| **Smoother** | Tick **Zoom Unlock**, set **Camera Distance:**, close the game and press **Apply Selected Patches** | no |
| **Radar → General Settings** | Tick **In Game Zoom** and set the factor. Works in the running game | yes |

Use only one of them at a time. The farther the camera, the lower your FPS. If the zoom does nothing right after a game update, wait for the update of POEFixer or of the plugin. None of the three is promised to be safe for your account: use them at your own risk. The zoom of the Atlas is a different setting: [Atlas → Advanced](#atlas-advanced).

<a name="smoother-or-visuals"></a>

### Smoother or Visuals: which one to use
<!-- kb: Difference between Smoother and the Visuals tab, which is better for FPS, using both together, black screen, one effect such as a twister -->

Both change how the game looks, and both work in the free version.

| | **Smoother** | **Visuals** |
|---|---|---|
| How it works | Changes the game files before you start the game. After that POEFixer does not even have to run | Works in the running game while POEFixer runs. The game files stay as they are |
| Changing something | Close the game, patch, start the game | Tick a box: you see it at once |
| After a game update | Apply the patches again | Can be unavailable until POEFixer supports the new game version |
| Best for | More FPS | Trying things out, hiding single effects, changing it while you play |

**More FPS:** use Smoother. It takes more away and saves more work for your PC.

**Both together: yes.** That is fine and can help further. Do not switch on the same thing in both (for example the Delirium fog): it brings nothing extra.

**FPS got worse after Smoother?** Look at **Zoom Unlock** first: a camera that is far away has much more to draw. Set **Camera Distance:** lower or leave this patch out: press **Revert Changes**, then apply the others again.

<a name="smoother"></a>
<a name="8-smoother"></a>

### Smoother: patch the game files
<!-- kb: Smoother patches game files: choose the file, Apply Selected Patches, Revert Changes and why it refuses, after a game update, what Clear Backup deletes -->

Smoother changes files of the installed game, for example to remove effects for more FPS. It works in the free version. The pages of **Visuals** leave the files alone ([the difference](#smoother-or-visuals)). The program shows no warning about your account here. That is not a promise that changed files are safe: use the patches at your own risk.

To apply patches:

1. Close the game.
2. Open **Smoother**. Under **GGPK / Game File Path:**, press **Select File...** and choose the game file. For Steam it is `Bundles2\_.index.bin` in the game's folder; for the standalone client it is `Content.ggpk`.
3. When asked, you can press **Load Data**: it loads the skill list for **Filter Spells**. The other patches work without it.
4. Tick the patches. Hover one to read what it does. Start with a few.
5. Press **Apply Selected Patches** and wait for **Patching Successful**. Then start the game. If a ticked patch has nothing chosen for it, the result says that it was left out.

![Smoother tab with the list of patches](https://i.imgur.com/SOmlD4a.png)

| Patch | What it does |
|---|---|
| **Mod Coloring** | Colours modifiers by your list (**Customize Colors**) |
| **Zoom Unlock** | Lets the camera go farther out (**Camera Distance:**) |
| **Map Reveal** | Removes the fog of war from the minimap; **Colors...** changes its colours |
| **Effect Removal (Epk)**, **Filter Skill Effects** | Removes effect files, or only the effects of skills chosen in **Filter Spells** |
| **Remove Atlas Fog**, **Remove Fog**, **Remove Delirium Fog**, **Remove Rain**, **Remove Clouds**, **Remove Env. Particles** | Removes that fog, weather or dust |
| **Remove Shadows**, **Remove Lighting** | Turns off shadows, or makes the light flat |
| **3D World Disable (Black Screen)** | Shows only the interface; the options are under **Black Screen** |
| **Show HP Bar** | Monster health bars are always visible |

**Remove one skill effect, for example a twister:** press **Filter Spells**, search the skill by its name in the language of your game and tick it. Close that window with the X, tick the patch **Filter Skill Effects** and press **Apply Selected Patches**. Burning ground and other effects that belong to no skill are not in this list: use [Effect Removal](#burning-ground). **Show MTX** in the list also shows the shop variants of the skills.

**Black screen, but the interface is gone too?** Press **Black Screen** and untick `.dds`: these are the pictures of the interface. Untick `.wav` and `.ogg` to keep the sound. Then press **Revert Changes** and apply again.

To undo everything, close the game and press **Revert Changes**. It puts back the backup that was made before the first patch. It also removes the modifier texts you edited under **Customize Colors**.

**Revert Changes** refuses a backup that is damaged, that itself holds patches or that is of another game version. The window says which it is, and the game files stay as they are. Repair the game in Steam or its launcher, then press **Clear Backup**.

To take away a single patch, clearing its box is not enough: it stays in the game files. Press **Revert Changes**, tick only the patches you want and press **Apply Selected Patches** again.

Take care with **Clear Backup**: it deletes that backup, and **Revert Changes** has nothing to restore afterwards. A new backup is made only from game files without patches. If yours are patched, let Steam or the launcher repair the game first.

After a game update, let the launcher or Steam finish it, then apply your patches again. The program makes a new backup by itself, so you do not need **Clear Backup** for that. If the game does not start after patching, press **Revert Changes**, or let the launcher or Steam repair the game files.

<a name="smoother-problems"></a>

### Smoother: patching fails, hangs or changes nothing
<!-- kb: Smoother errors: stuck at backup, cannot find bundle, read range out of bounds, invalid GGPK, game looks the same, game does not start -->

Close the game completely first, then start the patching again. This is the usual cure: the game keeps its files locked while it runs. If the window shows a reason, **Copy Log** copies it for support.

- It hangs at making the backup: close the game (look in the Task Manager too), restart the PC if needed, and start the patching again. The backup itself is small and needs only a moment, so do not wait for long.
- `Cannot find bundle`: the game is still open. Close it and apply again.
- `Read range out of bounds`: the game files are damaged or do not fit together. Let Steam or the launcher repair the game, press **Clear Backup**, then **Load Data** and apply again.
- Windows does not let POEFixer write to the game's folder: the antivirus may protect that folder. Allow POEFixer there.
- The drive is almost full: leave about 200 MB free on the drive of the game. A patching that fails or is interrupted leaves the game as it was.
- The message `Invalid GGPK file: first record is not GGPKRecord` means that the chosen file is not the game's `Content.ggpk`, or that the file is damaged. Choose the right file. If it is the right one, let the launcher repair the game.
- Patching was successful but the game looks the same: check under **GGPK / Game File Path:** that it is the file of the game you start. PCs with Steam and the standalone game, or with both Path of Exile games, have several.

<a name="launcher"></a>
<a name="15-launcher-limited-user"></a>

### Limited User: run the game as another Windows user
<!-- kb: Limited User tab (heading Restricted User): create a Windows user, choose the game file, Launch Game, what Manage All deletes -->

We recommend it if you use POEFixer without trading, for example for the radar, the Atlas or AutoPot: the game then runs as a separate Windows user and cannot scan your other programs. It is an extra precaution, not a promise, and it does not help against a ban for automatic trading. A Windows user is different from your Path of Exile account.

1. Open **Limited User** in the top row. The page is headed **Restricted User**.
2. Under **Select User**, choose a Windows user, or press **Create New** and set its name and password.
3. Under **Game Path:**, select the game's executable. For a Steam installation, select steam.exe.
4. Press **Launch Game**.

While Windows creates or deletes a user, reads the list or starts the game, the page shows one line about it and its buttons wait; the rest of POEFixer keeps working. The first start of a new user can take a minute or more while Windows prepares its profile.

If creating a user or starting the game fails, the window says why and what to do. Often it is one of these: the game lies in a personal folder such as Desktop or Documents, which the new user cannot open; the password does not meet the rules of Windows; or POEFixer is on a disk that is not NTFS.

**Delete** removes the selected user. **Manage All** lists the Windows users of this PC, and **Delete** there removes the Windows account for good, with all its files. Do not delete a user you do not know.

<a name="plugins"></a>
<a name="18-plugins"></a>

## Plugins
<!-- kb: Plugins are free and work without a key; what they are and where to install them; which old plugins are now part of others -->

Plugins add optional tools to POEFixer. You install, update and remove them in **Plugins → Plugin Manager**, the first tab under **Plugins**. Each installed plugin gets its own tab next to it.

**All plugins of the Plugin Manager are free.** They work in the free version, without a key, and there is nothing to buy for them. You need none of them to use POEFixer: install only those you want.

Looking for an older plugin? The Runeshape window is part of [Ninja Pricer](#ninja-pricer). Counting kills and Hiveblood is part of [Farm Counter](#farm-counter). The Expedition helper and the campaign guide are not plugins: they are in the **Radar** tab.

<a name="plugin-manager"></a>

### Install and update plugins
<!-- kb: Plugin Manager: install, turn on and off, update, remove, order of the tabs -->

1. Open **Plugins → Plugin Manager**.
2. In **Available**, press **Install** next to the plugin you want. It is downloaded, checked and turned on.
3. Open the plugin's own tab and choose what it shows. **Enabled** at the top of the tab turns the plugin on or off.

To find a plugin, type part of its name or description in the search field above **Installed**. **Installed** and **Available** then show only the plugins that match; the × button at the end of the field shows all of them again.

Plugins show their text in the program language you choose in **Configuration → Settings**.

When updates exist, **Updates** at the top of the Plugin Manager shows how many. Press **Update all** to install every update, or **Update** next to one plugin in **Installed**. In a plugin's own tab, its version is shown on the right of **Enabled**; when a newer version exists, the **Update to v…** button appears there.

An update reloads the plugin in place. Its settings and on/off state are kept. **Remove** turns a plugin off and deletes its folder, including its settings. If an update fails, the version you have goes on working. **Remove** also works for a plugin that did not load.

**Check now** looks for updates at once. Under **Settings** in the Plugin Manager, choose whether POEFixer checks on startup, how often it checks while it runs, and whether updates are installed automatically.

Every check, download, installation and error of the Plugin Manager is written to **System Logs**, in lines that start with `[Plugins]`.

To change the order of the plugin tabs, drag a plugin in **Installed** by the handle on the left of its name and drop it where it should go: the tabs follow the list. Click a plugin's name to open its page on GitHub.

<a name="plugin-problems"></a>

### When a plugin is paused, stopped or not loaded
<!-- kb: Messages about a slow, crashed, outdated or incompatible plugin and what to do: Turn on again, Load again, update, restart -->

If a plugin causes a problem, POEFixer stops it, and a line under the plugin's name, in its tab and in **Installed**, says why and what to do. Your choice to use the plugin is kept in every case:

- It slows the overlay down: it pauses for 30 seconds and then starts again by itself; its settings stay available. After three pauses in 10 minutes it stays off until you press **Turn on again** in its tab or restart POEFixer. Turn off the options of the plugin that you do not need.
- POEFixer closed while the plugin was loading: the plugin is skipped at the next start. Install its update if the Plugin Manager offers one (an updated plugin loads by itself). If POEFixer closed for another reason, press **Load again**.
- It crashed or froze POEFixer: the first time you only see a notice. If it happens again within 7 days, POEFixer starts without the plugin: update it, or press **Turn on again** to start it now. If you had turned the plugin off, you see no notice, and it shows **Load again** instead: the plugin loads and stays off.
- It was made for another plugin interface: it is not loaded. Update it in the Plugin Manager; the update loads at the next start.
- An update asks for a restart: restart POEFixer to use the new version.

If the problem keeps coming back and there is no update, tell the plugin's author or turn the plugin off in its tab.

<a name="plugins-364"></a>

### After updating to POEFixer 364
<!-- kb: Old plugins show Outdated or Needs update after POEFixer 364: press Update all once -->

Plugin builds made for older POEFixer versions are no longer loaded. Their tabs show **Outdated**, and the Plugin Manager marks them **Needs update**. Press **Update all** once in the Plugin Manager. Your plugin settings are kept.

<a name="plugins-from-github"></a>

### Plugins from other authors
<!-- kb: Add from GitHub: install a plugin from its author, only from people you trust -->

1. Open **Plugins → Plugin Manager → Add from GitHub**.
2. Paste the address of the author's GitHub repository and press **Add**.

The plugin is installed and checked for updates together with the others. The repository appears in **Your sources**. POEFixer does not check plugins from other authors: add only plugins from authors you trust.

<a name="farm-counter"></a>

### Farm Counter: track your farming
<!-- kb: Farm Counter plugin: map and session loot, value, kills, gold, Hiveblood, XP per hour, custom prices -->

Farm Counter shows map and session loot, estimated value, kills, gold and XP.

- Use **Statistics** to review runs and sessions, including map modifiers and loot.
- Choose **Visible item rows** to shorten the on-screen list. The most valuable stacks appear first; hidden rows still count in totals and history.
- Add a custom price for an item that has no useful estimate.
- Enable the compact XP display to see level, XP per hour and XP from the current map.
- **Reset XP measurement** restarts the XP-per-hour measurement. It keeps current-map XP, loot and farming history.
- `--` instead of an amount means that there is no price data yet.

![Farm Counter settings tab](https://i.imgur.com/s2aMu84.png)

Death penalties reduce net XP. Timers pause with the solo game's pause menu, and active farming time pauses after a stay in the hideout. Returning to the same map continues its run.

Items you move between the backpack and a stash, your own or the guild's, do not count as loot in either direction, even where the stash stands inside the area, as in The Burning Monolith or the Simulacrum. The Vaal Ruins in front of Atziri's Temple and the Monastery of the Keepers are not counted as maps. This needs plugin version 1.1.3 or newer.

The window also shows your Hiveblood and your [Temple crystals](#farm-counter-crystals). Both are on after installing; their options are on the plugin's own tabs **Hiveblood** and **Atziri**.

<a name="farm-counter-crystals"></a>

### Farm Counter: how many Temple crystals you have
<!-- kb: How many Temple crystals do I have? The free plugin Farm Counter shows the Energised Crystals from Vaal Beacons as N / 60 on maps -->

The free plugin Farm Counter shows how many crystals for the Vaal Temple you hold. The game calls them Energised Crystals, and you get them from Vaal Beacons. The plugin calls them **Atziri Beacons**.

1. Open **Plugins → Plugin Manager** and press **Install** next to Farm Counter. The counter is on after installing.
2. Go to a map and look at the counter window, at first near the upper left corner. The line with the orange gem is your crystals. "17 / 60 (+2)" means that you hold 17 and got 2 of them on this map.

The plugin looks for the number on maps, not in a town or hideout, so there it can be missing. On a map it can take about half a minute until the line appears. The window hides while your mouse is over it.

**You do not see the line?** Open **Plugins** and the Farm Counter tab. **Enabled** at its top must be ticked. Then check:

- **Settings**: **Show the counter window** is ticked.
- **Atziri**: **Show Atziri Beacons overlay** is ticked and **Show as separate window** is not. The separate window is only a bar without the number.
- **Atziri**, under **Live**, while you are on a map: "Current: 17 / 60" means that it works. "Beacon counter not visible yet" means that the number is not found yet. Energise a Vaal Beacon and wait half a minute; that can help. If the text does not change while you are on a map, send support a screenshot of the **Atziri** tab.

<a name="farm-counter-beacon-sound"></a>

### Farm Counter: turn the sound after a Vaal Beacon on or off
<!-- kb: Beep or sound on a map after you complete a Vaal Beacon (Vaal circle): it is Farm Counter; turn it off, on or lower it on the plugin's Atziri tab -->

The short beep on a map after you complete a Vaal Beacon comes from the Farm Counter plugin, not from the game. It plays each time your count of Atziri beacons goes up.

From plugin version 1.1.6 on, the sound is off when you install the plugin. The update does not change your own setting: if the sound was on before, it stays on until you turn it off.

1. Open **Plugins** and the Farm Counter tab.
2. In that tab, open **Atziri**.
3. Untick **Sound on beacon gain** to turn the sound off, or tick it to turn it on.

To keep the sound but make it quieter, leave it ticked and lower **Volume** below it; **Test** plays the sound. Both appear only while the box is ticked. The beacon counter works the same without the sound.

<a name="ninja-pricer"></a>

### Ninja Pricer: see estimated prices
<!-- kb: Show item prices in the game: free plugin for ground, inventory, stash, Ritual, shops, chests, Runeshapes; why a price is missing or not shown -->

Prices in the game come from this free plugin. Without it you see none.

1. Open **Plugins → Plugin Manager** and press **Install** next to Ninja Pricer.
2. On its tab, open **Overlay Toggles** and tick where prices should stand: **Show prices on dropped items**, **Show prices in inventory**, **Show prices in stash**, **Ritual**, **NPC shops**, **Reward chests**, **Runeshape**.
3. Choose your league in **Configuration → Settings → Prices**.

**An item has no price:**

- The minimum price on **Display Settings** hides cheap items. Set it to **0** to see all.
- Only items that the price source lists have a price: currency and similar materials, uniques, uncut gems and lineage support gems. Ordinary skill gems and rare items with their own modifiers have none.
- Unique rewards in the Ritual have prices now. If yours show nothing, update POEFixer and press **Update all** in the Plugin Manager.

**Not possible:** one total for the whole inventory or the stash. The plugin prices every item for itself.

A separate Runeshape window compares rewards beside the game. **Runeshape window** on **Overlay Toggles** turns it on or off. In an area without Runeshapes it has nothing to show.

A reward chest is a chest that opens a window of items, such as War Spoils, where you take one of them. Prices there need POEFixer 415 or later and Ninja Pricer 1.1.0 or later; switch them with **Reward chests** on the plugin's **Overlay Toggles** tab.

Choose a display currency and minimum value to reduce clutter. The minimum uses the whole stack or reward value. Each display currency has its own minimum; **0** turns that minimum off.

The currency you use for display has no price label on its own items. For example, choosing Divine hides labels on Divine Orbs.

Prices are estimates. Check the item and current trade listings before making an expensive decision.

<a name="foretold-rewards"></a>

### Foretold Rewards: plan the Rite of the Nameless
<!-- kb: Foretold Rewards plugin (free): Head of the King, best Ritual route on the Atlas, Find best path, why only 100 routes, no routes found, hide cheap ones -->

1. Install the plugin. **Show window** in its tab is on at first. If you closed the window, tick it again: the plugin remembers it.
2. In the game, open the Atlas and apply the Head of the King, so that the purple line of the Rite is shown. The window appears only then.
3. Press **Find best path** to see the 100 most valuable routes, best first. Or hover a map and press Ctrl+Alt to make it the start of the route; Esc releases it.
4. To look for one reward, type its name in the search field and press **Search**.
5. Pick the maps in the game in the order of the route. The plugin does not pick them for you.

**It finds no routes, or the button does nothing:** wait until it says that the prices are loaded, scroll the Atlas a little to all sides so that the game loads it, and press **Find best path** again. On the page **Exclusions**, look whether you have excluded maps or biomes. If you had made a map the start with Ctrl+Alt, release it with Esc.

**Why only 100 routes?** **Find best path** checks every route it can build on the loaded part of the Atlas and then lists the 100 most valuable ones. By the plugin's estimates no route left out is worth more than the last one in the list. No setting changes the 100. **Search** is different: it lists the routes with the reward you typed, not only the best 100, so it can show more. Use it also for rewards without a price, such as "+25% Tribute": they count as 0 in **Find best path**.

**Hide cheap routes:** there is no setting for a minimum value. The routes stand from best to worst, so the cheap ones are at the end.

A route holds only maps the game lets you choose. If the plugin says that a number of "branch(es) stop at the edge of the loaded atlas", zoom out and plan again. These are paths that were cut off, so fewer is better. The values are estimates; a very rare unique has a placeholder value. The plugin does not plan the first Rite of a character. If branches still stop at the edge with the Atlas zoomed out fully, they lead to maps beyond the explored part, which cannot be on a route.

<a name="ritual-helper"></a>

### Ritual Helper: defer the rewards you want
<!-- kb: Ritual Helper plugin (free): prices and DEFER for Ritual rewards, its hotkey, hourglass not found, game lost focus, button works only the second time -->

1. In the plugin's tab, tick the items you want, or set a **Minimum value** so that expensive rewards are chosen by themselves.
2. In the game, open the Favours window. The chosen rewards get a frame.
3. Close the POEFixer menu and press the DEFER button on the window.

**A hotkey instead of the button: yes.** Set **Defer hotkey** under **Clicking** in the plugin's tab, for example a function key or a side button of the mouse. It works while the Favours window is open. If you do not see this setting, update the plugin.

**The button works only at the second press, or the plugin says that defer mode is off or that the game lost focus:** this was a fault of older versions and is fixed since 1.6.7. Press **Update all** in the Plugin Manager.

**The hourglass was not found:** update the plugin first. If the message stays, switch the defer mode on in the game by hand, then press DEFER or your hotkey.

**It says that nothing or only a part was deferred:** the game refused the other rewards. You do not have enough Tribute, you have reached the limit of deferred items, or an item is too cheap to defer again. With too little Tribute the most valuable rewards are deferred first.

It stops when you right-click, press Esc, move the mouse, open the POEFixer menu or when the game loses focus.

<a name="plugin-list"></a>

### Available plugins
<!-- kb: All plugins and what each is for: take items from the stash, auto aim, pick up loot, belt swap, builds, tablets, waystones, ground effects -->

All of them are free.

| Plugin | What it helps with |
|---|---|
| Amanamu Void Alert | Marks Amanamu (Lightless Well) abyss monsters with a ring, a label and an edge arrow; the colour shows whether the monster is still in its void cloud |
| Auto My Aim | Moves the cursor onto the best monster near you while you hold a key or after a toggle, so skills cast at it; uses line of sight, rarity and life priority. It only aims: you still press your skills. It pauses while the Escape menu or the passive tree is open |
| Belt Toggle On Buff | Takes your belt off and puts it back on by itself (for example a Headhunter, to get rid of a stolen flicker or walker buff) when a Walker monster dies near you or a new stolen-modifier buff appears |
| Buff Overlay | Shows chosen buffs and skill states as icons, charges, time left or your own text anywhere on screen, with a live preview and drag-to-place |
| Build Planner | Shows a Path of Building build in the game: the next points on the passive tree, the build's item when you hover an equipment slot, and the build's skills with their support gems; paste a build link (pobb.in, poe.ninja, Maxroll or Mobalytics) or a Path of Building code and the hints appear at once. It does not load build files of the game's own Build Planner. The hints on the equipment need mouse and keyboard, not a controller |
| Example Plugin | A reference for plugin developers; not needed for normal play |
| Farm Counter | Records map runs: loot value, map time, kills, gold and XP per hour, with history ([details](#farm-counter)) |
| Follow Bot | Lets your second character follow a leader you name, around walls and through transitions and portals; can also use skills, pick up loot and use the stash ([details](#follow-bot)) |
| Foretold Rewards | Shows the priced rewards the Rite of the Nameless can offer on each Atlas map, so you can plan a route ([details](#foretold-rewards)) |
| GGPK Explorer | An advanced tool that browses and extracts the game's content files; not needed for normal play |
| Get Back My Zoom | Restores a much further camera zoom-out, removes Atlas fog, reveals the whole map and enlarges the light radius; undone when switched off |
| Ground Effects | Draws coloured circles at their real size on dangerous ground effects: shocked, chilled and ignited ground, caustic clouds and your own rules |
| Ninja Pricer | Shows prices on dropped items, inventory and stash items, in the Ritual shop, in NPC shops, in reward chests and on Runeshape rewards ([details](#ninja-pricer)) |
| Pick My Loot | Picks up the ground items you tick, or anything above a price you set, nearest first, using POEFixer prices; pauses on open panels, near enemies, in town and in the menu |
| Quick Stash | Takes every item that the search box of the stash highlights into your inventory: type in the box and press the **TAKE** button above it. Also puts your whole backpack into the open stash, vendor or trade window with **Transfer**. Both are buttons on the screen; there is no hotkey for them |
| Radar | A separate, simpler map display of monsters, NPCs, chests, exits and the walkable map; the main map settings are in the **Radar** tab |
| Ritual Helper | Highlights the Ritual rewards you want in the Favours window, shows their prices and defers them all in one click or with a hotkey ([details](#ritual-helper)) |
| Sekhema Helper | Scores every Trial of the Sekhemas room, suggests the best route to the boss and marks it on the map; it does not complete the Trial for you |
| Skill DPS | Shows the game's own DPS for each skill on your skill-bar icons, plus an optional movable list of every evaluated skill, minions included |
| Tablet Helper | Highlights Precursor Tablets in your inventory, stash, guild stash and merchant windows, coloured by type and filtered by bonuses, roll values and uses left |
| Tablet Reforge | Takes Precursor Tablets you chose out of the stash, reforges them three at a time at the Forgemaster's Bench and puts the results back ([details](#tablet-reforge)) |
| Waystone Helper | Marks waystones in your inventory and stash with affix-count, map-stat and affix-group badges, coloured borders by your own rules, and a breakdown on hover |
| Where Are You Going | Draws rings on the ground around rare and unique monsters, coloured by rarity; optional lines show where each one is going |

<table>
<tr><td align="center" valign="top"><b>Buff Overlay</b><br><a href="https://i.imgur.com/Q5siU9Q.png"><img src="https://i.imgur.com/Q5siU9Q.png" alt="Buff Overlay plugin tab" width="420"></a></td><td align="center" valign="top"><b>Build Planner</b><br><a href="https://i.imgur.com/Plc3ib2.png"><img src="https://i.imgur.com/Plc3ib2.png" alt="Build Planner plugin tab" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ground Effects</b><br><a href="https://i.imgur.com/vP7hqTA.png"><img src="https://i.imgur.com/vP7hqTA.png" alt="Ground Effects plugin tab" width="420"></a></td><td align="center" valign="top"><b>Pick My Loot</b><br><a href="https://i.imgur.com/v5AWXdG.png"><img src="https://i.imgur.com/v5AWXdG.png" alt="Pick My Loot plugin tab" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ritual Helper</b><br><a href="https://i.imgur.com/R05Gdjw.png"><img src="https://i.imgur.com/R05Gdjw.png" alt="Ritual Helper plugin tab" width="420"></a></td><td align="center" valign="top"><b>Sekhema Helper</b><br><a href="https://i.imgur.com/mB121Wf.png"><img src="https://i.imgur.com/mB121Wf.png" alt="Sekhema Helper plugin tab" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Skill DPS</b><br><a href="https://i.imgur.com/yVfwf4y.png"><img src="https://i.imgur.com/yVfwf4y.png" alt="Skill DPS plugin tab" width="420"></a></td><td align="center" valign="top"><b>Tablet Helper</b><br><a href="https://i.imgur.com/xGzzM6t.png"><img src="https://i.imgur.com/xGzzM6t.png" alt="Tablet Helper plugin tab" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Waystone Helper</b><br><a href="https://i.imgur.com/e4FYdJc.png"><img src="https://i.imgur.com/e4FYdJc.png" alt="Waystone Helper plugin tab" width="420"></a></td><td></td></tr>
</table>

Plugins can change between versions. Each plugin's tab explains its own settings.

<a name="follow-bot"></a>

### Follow Bot: a second character that follows
<!-- kb: Follow Bot plugin (free): second character follows a leader; needs its own PC or virtual machine, does it work now, setup, F8, why it stands still -->

Follow Bot moves your second character with real keyboard and mouse input. It acts only while the game window is in front and the POEFixer menu is closed. Use it within the game's rules.

**Two characters on one PC: no.** Only the window in front gets the input, so the follower cannot run in the background beside your own game. It needs a second PC or a virtual machine with its own copy of the game and of POEFixer.

**Does it work now?** Yes. Version 1.0.7 of the plugin repaired the faults that came with version 1.0 of the game. If you have an older one, press **Update all** in the Plugin Manager. One thing it cannot do yet: enter a boss arena whose gate has closed behind the leader.

1. In the game, click a free slot of the skill bar and choose Move only in the list. The key of that slot now walks. The bot expects T, so give the slot this key under Options → Input, or use another key that does nothing else.
2. Install and turn on Follow Bot, then open its tab. On **General**, enter the leader's character name and set the key of that slot as the Move key.
3. Stand near the leader and press F8 to start or stop. The Pause key stops every action at once.

Your own mouse or keyboard input in the game pauses it for a moment. When it stands still, its status window says why. Waypoint and checkpoint travel of the leader cannot be followed. Loot, skills, the stash and respawning have their own pages in the tab. A button or key you hold counts for as long as you hold it.

<a name="tablet-reforge"></a>

### Tablet Reforge: reforge tablets in one go
<!-- kb: Tablet Reforge plugin: Start automatic cycle, what to prepare, it empties your whole bag, how to stop -->

1. Stand in your hideout with the stash and the Forgemaster's Bench in view. Close the inventory and all other game panels.
2. Empty your bag of everything you want to keep on you: when the cycle returns the results, it puts every item of your bag into the stash.
3. In the plugin's tab, choose the tablet categories and the modifiers to keep.
4. Press **Start automatic cycle**. Leave the mouse alone until it ends. If the POEFixer menu is inside the game overlay, close it before you start; a separate menu window is minimized by itself.

Esc stops it at any time. Sanctified tablets are never taken. If it stops by itself, the status line names the reason; take any tablets left in the bench before you start again.

<a name="settings"></a>
<a name="5-settings"></a>
<a name="1-status"></a>

## Settings, updates and notifications
<!-- kb: Configuration tab: settings, updates, languages, prices and notifications -->

**Configuration** has two pages: **Settings** and [Notifications](#notifications).

![Configuration → Settings with language, appearance, performance and prices](https://i.imgur.com/y8VzOCZ.png)

Settings of trading are in [Trade → Settings](#trade-settings).

<a name="general-settings"></a>

### General and performance settings
<!-- kb: Configuration → Settings: game process, FPS, poll rate, overlay renderer, FPS overlay, Always on top, Streamer Mode, theme, Font Scale -->

All of these are in **Configuration → Settings**.

| Setting | What it does | Default |
|---|---|---|
| **Don't search for the game** | POEFixer never looks for the game. For PCs that only trade with [Packages](#packages) | off |
| **Manual process selection** | You choose the game in the list yourself. Off, POEFixer takes the game window that is on top when it connects | off |
| **GUI FPS** | How often the menu and the overlay are drawn, 30-240 | 60 |
| **Game data poll Hz** | How often the game is read. Higher reacts faster, lower uses less processor time | 60 |
| **Draw the overlay with** | **Automatic**, **Graphics card** or **Processor** ([freezes in fights](#help)). Works after a restart | **Automatic** |
| **GPU priority for the overlay** | Windows draws the overlay first when the game uses the whole graphics card. Some drivers become unstable with it. Works after a restart | off |
| **Show FPS overlay** | A small window with the FPS and the poll rate | off |
| **Always on top** | Keeps the overlay visible when another window is in front of the game | off |
| **Separate menu window** | The menu is a window of its own ([more](#separate-menu-window)) | on |
| **Streamer Mode** | Hides POEFixer's windows and notifications from recording and sharing programs such as OBS or Discord. You still see them | off |
| **Theme** | Eight colour themes | **Midnight** |
| **Font Scale** | Size of all text in the menu | 1.0 |

<a name="updates"></a>

### Updates of the program
<!-- kb: How to install a program update, optional and required updates, what to do when the download fails -->

When an update is available, POEFixer opens a window with the changes. **Later** puts off an update that is not required.

1. Press **Update** and wait for the download.
2. Press **Launch New Version**. POEFixer saves your settings, closes and opens again in the new version.

The old program file is kept beside the new one with the ending .bak. If you closed the window, click the yellow version at the right end of the top row to open it again.

With **Update Required** there is no way to skip: that version can no longer be used. If the download fails, the window says why; press **Retry**. If it fails again, check the internet connection, the free disk space and your antivirus, or download the program from [poefixer.trade](https://poefixer.trade/download/latest?product=poe2) ([GitHub](https://github.com/POEFixer/PoeFixer/releases/latest/download/PoeFixer.zip)).

<a name="languages"></a>

### Program and game language
<!-- kb: Change the language; en.json missing or damaged, question marks instead of text; game language; add a translation of your own -->

POEFixer offers the ten languages of Path of Exile 2: English, Brazilian Portuguese, Russian, Thai, German, French, Spanish, Japanese, Korean and Traditional Chinese. Choose the program language under **Configuration → Settings → Language & Appearance**. If you used Ukrainian or Simplified Chinese before, POEFixer switched to Russian or Traditional Chinese and told you once.

**A message says that `Resources\language\en.json` is missing or damaged:** the program does not find its text files. It was started from inside the archive, or only the .exe was copied. Unpack the whole archive into a normal folder and start POEFixer there. If the file disappears again, add that folder to the exceptions of your antivirus.

**Question marks instead of letters:** choose English under **Language**, and set **Game language** to the language your game really runs in. Then restart POEFixer.

To add another language, press the round **+** button beside the language selector, choose the language and what the translation is for (the program or one plugin), then drop your translation file on the form or click to choose it. The file is a JSON file with the same keys as the English one, and the form shows where to find that file. POEFixer checks every text before anything is saved and lists what is missing or wrong. Those texts stay in English, and the language is added to the end of the list. The font is chosen automatically, or you can pick one installed in Windows. Languages written right to left, and scripts with joined letters such as Arabic or Hindi, can be added but do not display correctly.

**Game language** is the language your game runs in. Game text that POEFixer shows, such as buff names, Atlas content, skill and modifier names, uses it. **Automatic** detects it from the game, and the line below shows what was found, for example *Detected: English (from the game's settings file)*. Choose a language yourself only if the detection is wrong. The two languages may differ: POEFixer's menus follow the program language, and game text follows the game language.

<a name="game-data"></a>

### Game data
<!-- kb: Game data download after sign-in, the strip above the tabs, Waiting for game data, download errors and Retry -->

After you sign in, POEFixer downloads the game data its features need: map and buff icons, Atlas and Runeshape data, modifier lists and stat descriptions, game text in your game's language and the Visuals compatibility data. The first start downloads everything once; later starts only check for changes. Every download is verified before it is installed.

A strip above the tabs shows **Checking game data…**, then **Downloading game data** with the parts, size and speed, then **Installing game data…**, and disappears when it is done. When the game data changes later, for example after a game patch, POEFixer downloads and applies it while it runs, without a program update or restart.

Until its data arrives, a feature shows **Waiting for game data**. If the download fails, the strip says **Game data could not be downloaded** with the reason and a **Retry** button:

- no connection to the server: check your internet connection, firewall or VPN, then press **Retry**.
- the downloaded data failed verification: nothing was installed; press **Retry**.
- the files could not be written: check the free disk space, that POEFixer's folder can be written to and that your antivirus does not block POEFixer.
- the server answered with an error: POEFixer tries again by itself.

<a name="mtx-changer"></a>

### Preview MTX locally
<!-- kb: Visuals → MTX Changer: see shop cosmetics on your screen only, nothing is bought; "MTX previews cannot work in this run of the game" -->

Open **Visuals → MTX Changer** and turn on **Enable**; hover the **?** next to it for a short explanation. Open an MTX in the game's shop and press EQUIP to apply its local preview. The line under the switch shows the state, for example **Ready — use EQUIP in the game**, **Waiting for game data** until its [game data](#game-data) arrives, or **Unavailable for this game version** when the game version is not supported. The Cursor Pack has no EQUIP button: choose its cursors in the **Cursor** list instead. This choice is temporary, and **Game cursor** returns to the cursor selected in the game. Turn the option off to restore the previous appearance. This does not purchase cosmetics or add them to your account.

If a preview does not work, the line under the switch says what helps: for example restart the game, open the MTX in the shop again and press EQUIP, or close another copy of POE2Fixer that already previews MTX in this game.

**"MTX previews cannot work in this run of the game. Restart the game."** Usually the running game still holds a change from an earlier run of POEFixer or from another tool. Turning the switch off and on does not help.

1. Close the game completely. Check in the Task Manager that it is gone.
2. Close other copies of POEFixer and other tools that change the game or draw over it.
3. Start the game again and enter it with your character.

If the line stays, hover it and send support a screenshot with the code in the tooltip, together with the [log](#logs).

<a name="effect-removal"></a>

### Remove visual effects
<!-- kb: Visuals → Effect Removal (free): hide the skill effects you choose in the running game, on your screen only, without changing game files -->

Open **Visuals → Effect Removal**. Under **Effects to hide**, tick the effects you do not want to see, then turn on **Enable**. **Current Skills** lists the skills of your character and its currently loaded creatures; **All Effects** lists every effect by category, with **Search** and sorting by the column headers. Both lists share one selection. **Select all** and **Deselect all** apply to the results shown with the current search and filters; **Clear selections** unticks everything. Effects are hidden on your screen only and game files are not changed; an effect that several skills share is hidden for every character. Your selection is kept while the option is off. The line under the switch shows the state, such as **Ready**, **Effect removal active**, **Waiting for game data** or **Unavailable for this game version**. Chosen effects that this version of the game does not have stay saved and are counted in a note; the others stay hidden.

![Visuals → Effect Removal with the list of effects](https://i.imgur.com/iMyacOf.png)

<a name="burning-ground"></a>

### Remove burning ground, explosions or one annoying effect
<!-- kb: Burning or ignited ground (oil grenade, flameblast), a twister, an explosion: hide it in Effect Removal; corpses cannot be hidden; free -->

**Burning ground: yes.** It can be hidden, also in the free version. The fire on the ground is an effect of its own. Hiding the skill that lights it (Oil Grenade, Flameblast) does not remove it.

1. Open **Visuals → Effect Removal → All Effects**.
2. Type `grd_burning` in the search. The common burning ground is the entry that ends in `grd_zones/grd_burning01.ao`. Tick it.
3. Turn on **Enable**.
4. If some fire stays, tick the other results one by one. A skill with a shop effect (MTX) has its own fire: its entry has the category **Cosmetics**.

Take care: burning ground of monsters and maps can become invisible too, and it still hurts. The free plugin Ground Effects draws a circle around dangerous ground instead.

**Any other effect, for example a twister or the explosion of a skill:**

1. Use the skill, then open **Current Skills** and tick it. Or search its English name in **All Effects**.
2. If a part of the effect stays, it is stored under another name: tick related results one after the other until it is gone.

**Corpses of monsters:** there is no switch that hides them.

If the line under the switch says **Unavailable for this game version**, wait for an update of POEFixer. In [Smoother](#smoother) only effects of skills can be chosen one by one.

<a name="game-graphics"></a>

### Reduce game graphics
<!-- kb: Visuals → Game: quality presets and switches for more FPS, Restore original; "Graphics reduction could not be applied." -->

Open **Visuals → Game**. Under **Quality preset**, the slider offers six modes, from **Original** to **No image**, which hides the world and game interface; any mode other than **Original** turns on **Enable graphics reduction**. Under **World**, **Lighting and screen** and **Interface** you can also choose individually: hide the world or only its particles, trails, decals or terrain, freeze shadow updates, disable screen effects or SMAA anti-aliasing, or hide the game UI. Turn off **Enable graphics reduction** to see the original graphics; your choices are kept. POEFixer remains visible; **Restore original** turns the reduction off and clears this tab's choices. Windows settings are unaffected. FPS gains depend on your hardware and the scene.

![Visuals → Game with the Quality preset and graphics options](https://i.imgur.com/5W5Juiq.png)

**"Graphics reduction could not be applied."** POEFixer could not put its change into the running game. Your choices on this tab are not the cause. If the line goes away after a few seconds, all is well. If it stays:

1. Close the game completely. Check in the Task Manager that it is gone.
2. Close other copies of POEFixer and other tools that change the game or draw over it.
3. Start the game again and enter it with your character. The line should change to **Graphics reduction is active.**

If it still stays, hover the line: the tooltip shows a code. Send support a screenshot with that code, because the log does not hold it. Also name your antivirus, overlays and game tools.

<a name="game-text-editor"></a>

### Edit game text
<!-- kb: Visuals → Text Editor: change colour, size, font or wording of game text on your screen -->

Open **Visuals → Text Editor**, between **Game** and **Others**, and turn on **Enable text edits**. Choose a category such as **All Text**, **Modifiers**, **Items**, **Skills**, **Interface**, **Quests & Dialogue** or **World**, then find a text with **Search game text**, or use **Add exact text** to enter it exactly as the game shows it. Select it and set **Text color**, **Bold**, **Italic**, **Underline**, **Size adjustment**, **Font** or **Outline color**, or type new wording in **Replace text**; keep number placeholders such as `{0}` where the original has them. **Preview** shows the content and color; the game's font, size and layout may differ. Press **Apply** to use your changes; **Revert draft** drops changes you have not applied yet. The search ignores capital letters. The texts are loaded when you open the page, which takes a moment.

An edit applies everywhere the same text appears. **Your edits** lists what you changed: **Reset this text** removes one edit and **Reset all** removes them all. The text list follows the game language, and an edit you made in one game language also applies to the same text in another; an edit with no counterpart there is paused. Changes affect only what you see; game files are not changed.

![Visuals → Text Editor with the game text search](https://i.imgur.com/3UeiBXQ.png)

<a name="game-others"></a>

### Other game visuals
<!-- kb: Visuals → Others: Delirium fog and music, Atlas fog, monster health bars, area map, weather -->

Open **Visuals → Others**, immediately after **Text Editor**. The options are grouped under **Delirium**, **Atlas**, **Monsters**, **Area map**, **Weather**, **Auto loot** and **Game identifier**. The visual switches below are off by default and affect only the game; Windows settings are unchanged.

- **Remove Delirium fog** hides the fog during Delirium. If the fog stays: check that this box is ticked and that your POEFixer is up to date. After a game update this tab can be off until POEFixer supports the new game version. The other way is the patch **Remove Delirium Fog** in [Smoother](#smoother).
- **Mute Delirium music** mutes only Delirium music. Other music and sound effects keep playing.
- **Remove Atlas fog** hides Atlas fog while keeping map nodes and the interface visible. It does not show the whole Atlas: the game sends the maps only up to a certain distance ([more](#atlas-hideouts)).
- **Show all monster health bars** shows bars for living monsters, including allies and summons, while keeping the game's visibility rules and ally/enemy distinction.
- **Reveal area map** shows the whole map of the area. Unexplored areas appear dimmer. The blue boundary still shows where you have explored.
- **Remove weather effects** hides rain, snow and atmospheric weather effects. Delirium fog has its own option.

These options are independent of **Effect Removal** selections and the **Game** graphics preset. Turn individual options off to stop applying them from this tab, or use **Restore defaults** to restore this tab's defaults. Your settings in the other tabs are preserved. If the saved settings of this page cannot be read, every option is off until you press **Restore defaults**.

<a name="auto-loot"></a>

### Auto loot: pick up items automatically
<!-- kb: Auto loot: pick up items shown by your loot filter, radius, attempts, ignore dropped items, notification -->

Turn on **Pick up items automatically** in **Visuals → Others → Auto loot**; it is off by default. **Pickup radius** is measured in game grid cells, from 1–200, with a default of **100**. Items hidden by your loot filter are never picked up, even when **Alt** displays their labels.

The next three settings are behind **More settings**.

**Ignore items I dropped** is on by default. It protects new drops from your character that POEFixer observes after connecting to the game. Items already on the ground when tracking starts can still be picked up. If matching items cannot be distinguished, or tracking misses information, uncertain items are left alone while this option is on.

Choose a toggle key in **Hotkeys → System hotkeys**. No key is assigned by default; the toggle works only during gameplay with the POEFixer menu closed.

**Pickup attempts** sets the limit per item from 1–20, with a default of **3**. If that many attempts are sent and the item remains on the ground, an inventory-full notice appears in the game for 5 seconds. That item is skipped for the current area; pickup continues for other items. Picking up an item may make your character move toward it.

Press **Configure notification** to keep a preview visible while the POEFixer menu is open. Drag the message to move it and use its gear to change its appearance; these settings are saved. Choose **Close** in the gear menu or close the POEFixer menu to hide the preview. Closing the preview does not turn off auto loot; ordinary notices still last 5 seconds.

To stop auto loot, clear **Pick up items automatically** or press your toggle key.

<a name="game-identifier"></a>

### Game identifier: a random hardware ID
<!-- kb: Visuals → Others → Use a random hardware ID: what it changes for the game, Regenerate, Copy, how to turn it off -->

**Visuals → Others → Game identifier → Use a random hardware ID** is off by default. On, the game reads a random value instead of the hardware ID of this PC. It has nothing to do with your POEFixer key.

- The value is made once and saved. It stays the same until you press **Regenerate**.
- A new value is used the next time the game reads its ID, for example at the next login.
- **Copy** copies the saved value.
- Turning the option off restores the original value.

**It often does not work.** It has to fit the exact version of the game, and we update it less often than the rest of the program, so after most game updates it does not fit. Do not count on it.

POEFixer makes no promise about what this does for a game account. Use it at your own risk.

<a name="separate-menu-window"></a>

### Keep the menu in its own window
<!-- kb: Separate menu window: menu outside the game, on a second monitor; how to put it back into the overlay -->

**Configuration → Settings → Separate menu window** is on by default: the menu is a normal window outside the game, for example on a second monitor. The radar, health bars, plugin overlays and the other in-game overlays keep drawing over the game on their own.

- Move and resize the menu window like any other window. POEFixer remembers where you put it. It always opens on a connected monitor.
- The menu hotkey and the tray icon show and hide the menu window. Minimizing it hides it to the tray. Closing it ends POEFixer.
- To move an overlay window, such as the Wildwood light display or the vitals bars, click into the menu window first and then drag the overlay window. Clicking the game ends this. To place it outside the game, use its gear button ([Arrange information windows](#info-windows)).
- With **Always on top**, the menu window stays above other windows. While POEFixer itself clicks in the game (trading, automatic login), a menu window lying over the game is hidden and comes back afterwards.
- A plugin built for an older POEFixer pauses its in-game part (its overlay and what it does in the game) in this mode until you update it in the **Plugin Manager**.

Turn the option off to have the menu inside the game overlay again.

<a name="info-windows"></a>

### Arrange information windows
<!-- kb: Gear button of overlay windows: lock, take out of the game, reset position, close -->

Windows that show information have a gear button: the FPS counter, the Wildwood light display, the Expedition rune and reward windows, the vitals bars, and the windows of updated plugins such as Runeshape, Farm Counter or Skill DPS. The gear sits in the window's title bar, or in its top-right corner when you point at a window without one. In the game it shows while you can click the window, for most of them while the POEFixer menu is open.

Click the gear to:

- **Lock window**: the window can no longer be moved or resized until you unlock it.
- **Game overlay mode**: on by default. Turn it off to take the window out of the game. It then stays on top anywhere on your screens, for example on a second monitor, looks the same as in the game, and you can drag it at any time. Turn it on again to put the window back into the game.
- **Reset position**: put the window back at its default place.
- **Close**: hide the window. Turn it on again with its show option in the menu.

Each window remembers its position separately in the game and outside it, also after a restart.

<a name="prices"></a>

### Pick the right prices
<!-- kb: Wrong or old prices (divine, exalted), another source than chosen: price league, poe.ninja or poe2scout, VPN; ended leagues -->

Open **Configuration → Settings → Prices**.

1. Under **Price league**, choose the league you actually play.
2. Under **Preferred price source**, choose **poe.ninja** or **poe2scout**. If it does not answer, POEFixer tries the other one for the same league.
3. Check the status line for the league and source currently loaded.

**Prices are wrong or old, or the status names another source than the one you chose:** your PC cannot reach the price source, so POEFixer uses the other source or the last prices it has. Check the league first, then restart POEFixer. If it stays, turn on a VPN or use another internet connection.

These prices are used everywhere: in Ninja Pricer, Ritual Helper, Farm Counter, Foretold Rewards and on the radar.

Prices refresh automatically, and so does the league list: ended leagues leave it and new ones appear. When a league the program picked for you ends, it moves to the new league of the same kind (an HC league to the new HC league), and a line under the status names both. A league you chose yourself stays selected and is shown as unavailable when it ends: choose a current one. If the status says cached or unavailable, the estimates may be old or missing.

<a name="notifications"></a>
<a name="13-notifications"></a>

### Receive alerts
<!-- kb: Configuration → Notifications: desktop pop-ups, link Discord and Telegram, events, stop private messages about new versions, test button -->

Open **Configuration → Notifications**.

Desktop alerts are pop-ups on this PC, also over the game:

- **Enable Desktop Notifications** (on by default) turns them on or off.
- **Position** and **Display Time (sec)** (3-30, default 10) set where and how long they show; **Enable Sound** adds a sound.
- **Show Item Icon**, **Show Price**, **Show Seller Name** and **Show Item Mods** choose what a purchase alert contains. With **Browser extension** there is no item picture.
- **Test Notification** shows one now.
- A click on a notification opens POEFixer. While the program itself clicks in the game, notifications let clicks through.

Each search has its own **Enable Notification** box in its [settings](#search-settings).

Telegram and Discord alerts need a paid licence:

1. Press **Link Discord** or **Link Telegram** and follow the steps.
2. Tick the events you want: **Game problems during trade**, **Inventory full**, **Stash tab full**, **Update available**, **Spend limit reached**, **Currency not found in stash**, **Trading stopped**, and those of the [Currency Exchange](#currency-exchange).
3. Press **Test**.

Messages raised while the connection to our server is down arrive afterwards. If Windows cannot open your browser for the link, the program copies the link: paste it into a browser yourself.

If the browser says "This Link Was Already Used or Has Expired", the last page was loaded a second time, or more than ten minutes passed before you confirmed. If the program shows your Discord account, everything is done. Otherwise press **Link Discord** again. If it says "Too Many Attempts", wait 15 minutes first.

You get private messages in Discord that you do not want, for example at every new version? Untick that event here, **Update available** for new versions; it is saved at once and counts for Discord and Telegram. Do not press **Unlink Discord** for it: the Legend role and its name colour come from the linked Discord and the paid key, not from the messages. The program still shows its own update window. The boxes and the Telegram link belong to the key. With a new key, link the same Discord to it: the boxes come along from your former key, and Telegram too when you use the new key on the same PC. On another PC, or on one where a key with a different Discord was used too, link Telegram again.

![Configuration → Notifications with desktop alerts, Discord, Telegram and events](https://i.imgur.com/H4RFiGK.png)

<a name="help"></a>

## Troubleshooting
<!-- kb: Common problems and fixes: menu, locked feature, nothing shown, freezes, nothing is bought, stash, prices -->

| Problem | What to do |
|---|---|
| I cannot see the POEFixer menu | Press Insert, or your chosen menu key. Or click the POEFixer icon beside the Windows clock. |
| The program does not start, closes at once or was deleted | See [The program does not start](#does-not-start). |
| POEFixer does not find the game | See [The program does not find the game](#game-not-found). |
| POEFixer says that another copy is already running | See [Two copies](#second-copy). |
| My settings are gone after a restart | Unpack the program into a normal folder where Windows lets it write files, and start it there. |
| I cannot sign in | See [Sign-in problems](#sign-in-problems). |
| A feature is locked | The page says why. See [Free, paid and packet trade](#free-and-paid). |
| The map overlay, health bars or a plugin show nothing | Enter your character in PoE 2, turn the feature on and check that **Don't search for the game** is off in **Configuration → Settings**. With several game windows, choose the right one under **Manual process selection**. If it still shows nothing, restart POEFixer. Packages alone does not provide the game-window overlays. |
| An overlay stopped working after a game update | Wait: it comes back after new [game data](#game-data) or an update of POEFixer. Keep POEFixer open or start it again later. |
| An overlay of a plugin is wrong or missing | Press **Update all** in **Plugins → Plugin Manager**. |
| The radar does not show Abysses or strongboxes | See [What the radar cannot show](#radar-limits). |
| The Atlas search misses a map or a Player Hideout | See [Find Player Hideouts](#atlas-hideouts). |
| POEFixer uses much processor power, or the game runs slower | Lower **GUI FPS** and **Game data poll Hz** in **Configuration → Settings**, and turn off overlays and plugins you do not need. For more FPS in the game, see [Smoother](#smoother) and [Game graphics](#game-graphics). |
| The overlay or the menu itself is slow, far below **GUI FPS** | **GUI FPS** is only an upper limit. Turn off plugins one by one and watch **Show FPS overlay**: one of them can be the cause. Then try the other choice in **Draw the overlay with** and restart. |
| Items are picked up by themselves | Turn off [auto loot](#auto-loot) in **Visuals → Others**, or the plugin Pick My Loot. |
| The overlay freezes for a few seconds in heavy fights | Open **Configuration → Settings** and set **Draw the overlay with** to **Processor**, then restart POEFixer. If you prefer to keep the graphics card, turn on **GPU priority for the overlay** instead; some graphics drivers become unstable with it. |
| POEFixer restarts and says the graphics driver stopped responding | With **Draw the overlay with** on **Automatic** it restarts once, and the processor draws the overlay for the next 7 days. If it keeps restarting, choose **Processor** in **Configuration → Settings** and restart POEFixer. Update the graphics driver too. |
| A notice says that game memory reading is paused or waiting | Keep POEFixer open: it goes on when the server answers. After a game patch, the server may not have the data for the new version yet, and the radar, health bars, AutoPot and trading through the game window wait for it. If the notice asks for an update, update POEFixer. |
| A feature shows **Waiting for game data** | Wait until the strip above the tabs has finished after you sign in. If it shows an error, follow its reason and press **Retry** ([Game data](#game-data)). |
| Game text is in the wrong language | Check **Game language** in **Configuration → Settings** ([Program and game language](#languages)). |
| A setting cannot be changed | Stop active searches and purchases, then try again. |
| Trade Bridge is disconnected or not ready | Keep the browser and POEFixer open, sign in to the trade site, and check the [Bridge guide](Trade-Bridge#help). |
| Trade says the session is invalid or access is denied | Sign in to the trade site again. If using cookies, [copy fresh values](Trade-Cookies). |
| A search stays at **Linking...** | See [A search stays at Linking](#search-does-not-connect). |
| **Connection Failure** when a search starts | The window names the cause and what to do. Most often the trade site did not accept your session: sign in on the site and copy a [fresh POESESSID](Trade-Cookies#copy). It can also be a search or league that is gone, a site that is down, or a network that blocks it. |
| **Cookies required** | Enter **POESESSID** in **Trade → Settings** ([how](Trade-Cookies)). |
| A search shows a rate-limit countdown, or **Rate Limit Exceeded** | Wait for it to finish. Repeatedly reconnecting will not remove the limit. Keep **Enable Rate Limiting** on in **Trade → Settings**. A limit pauses only the searches it applies to; with **Browser extension** it pauses all of them. |
| The character travels but nothing is bought | Put the currency into your inventory, not into the stash. Then go through [It travels every time but never buys](#travels-but-does-not-buy). Often another buyer was faster: see [Why an item was not bought](#trade-results). |
| No items are being bought | With **Memory (User-Mode)**, stand in your hideout or a town: searches pause in maps. Check the search's league, price and currency filters, character readiness, currency, gold, inventory space and Trade Logs. |
| Packages asks for a code or character | Complete the prompt in **Trade → Settings**. |
| Packages stops for low gold | Refill the character's gold, then sign in again. |
| No room for the item: trading stopped | Free up inventory space in game (or turn on **Auto-Stash Inventory**), then press **Resume** in **Trade → Links**. |
| A message says that the purchase history is damaged or could not be opened | Trading goes on. A damaged file is kept as `trade_logs.db.corrupt` in `Configs\trade`, and a new history starts. If the file could not be opened: close programs that use it, check the free disk space and your antivirus, then start POEFixer again. |
| Auto-Stash stops | Check destination tab names, free space, protected cells and access to the chosen stash. |
| Prices look wrong | Check the league and loaded source under [Prices](#prices), and whether the value is per item or for the whole stack. |

<a name="logs"></a>
<a name="16-logs"></a>
<a name="17-debug-poe-2"></a>

### Logs and asking for help
<!-- kb: Trade Logs and System Logs: search, filter, copy or save the log, and what to send to support -->

For a purchase problem, open **Trade → Links**, then the logs of the search, and find the item. An entry shows what happened and how long each step took. The search field finds items by name, base type or seller. **Clear** on the statistics pages deletes the trade logs themselves, because the statistics are counted from them.

![Trade Logs entry opened to show the purchase cycle stages and item modifiers](https://i.imgur.com/7BAxg09.png)

For a problem of the program, open **System Logs**, the last icon of the top row:

- Type in the search field to find a message.
- **Info**, **Warn**, **Err** and **Dbg** show or hide messages by importance. The button **Category filters** chooses the part of the program.
- Right-click the list and choose **Copy all** to copy the whole log, or **Copy this line** for one message.
- **Save logs to file** writes the messages now shown to a file in the `Logs` folder and opens that folder.
- **Clear Filtered** deletes only the messages now shown, **Clear All** deletes all.
- **Detach to separate window** keeps the log in view while you use other tabs.

The list starts empty at each start of the program, so save it before you close POEFixer.

Send support:

1. The program version (right end of the top row).
2. The feature and, for trading, the scan method and the trade data source.
3. What you did, what you expected and what happened.
4. The time of the problem and the exact text of the message, best as a screenshot.
5. The log, copied or saved soon after the problem.

For a sign-in problem, send the text from **Copy log**, or a screenshot of the error window. For the Atlas, send an [Atlas report](#atlas-report).

Press **Join Discord** at the right end of the top row to reach support. Never send your password, your license key or cookie values, and hide them in screenshots. Open **Debug** only if support asks for it.

[Back to contents](#contents) · [All languages](Home) · [Trade Bridge](Trade-Bridge) · [Trade cookies](Trade-Cookies) · [TradeNode](TradeNode)
