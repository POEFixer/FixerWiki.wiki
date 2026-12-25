# POE1Fixer user guide

This guide is for POE1Fixer, the program for Path of Exile 1. For Path of Exile 2 open the [POE2Fixer guide](wiki_en): several keys, tabs and menu paths differ.

[All languages](Home) · [Trade Bridge for POE1Fixer](POE1-Trade-Bridge) · [Trade cookies for POE1Fixer](POE1-Trade-Cookies) · [TradeNode](TradeNode)

<a name="contents"></a>

| I want to… | Open |
|---|---|
| Install the program and sign in | [Quick start](#quick-start) |
| Find and buy items | [Trading](#trade) |
| Choose how an item is bought | [Buy settings](#buy-settings) |
| Put bought items into the stash | [Auto-Stash](#auto-stash) |
| Limit what is spent, see what was bought | [Spend Limits and Trade Logs](#limits-and-logs) |
| Return to the game after a disconnect | [AFK recovery](#afk-recovery) |
| Get messages in the game, Discord or Telegram | [Notifications](#notifications) |
| Use flasks automatically | [AutoPot](#autopot) |
| See the map, routes and campaign guide | [Radar](#radar) |
| Change how the game looks | [Smoother](#smoother) |
| Start the game under another Windows account | [Limited User](#limited-user) |
| Add plugins | [Plugins](#plugins) |
| Change language, keys, size or update | [Configuration](#configuration) |
| Fix a problem | [Troubleshooting](#help) |
| Trade with the computer off | [TradeNode for POE1](#tradenode) |

The names in bold are buttons, tabs or sections to look for in the program.

<a name="quick-start"></a>

## Quick start
<!-- kb: Get POE1Fixer, sign in with Paid or Free, connect it to the game, first steps -->

1. Download POE1Fixer from [poefixer.trade](https://poefixer.trade) ([direct link](https://poefixer.trade/download/latest?product=poe1)). The same page offers POE2Fixer: they are two separate programs, and neither can be switched to the other game. One license key works in both, but only in one of them at a time.
2. Unpack the whole archive into a folder of its own, not into the root of a drive, the Windows folder or the game folder. Do not start the program from inside the archive.
3. Start `POE1Fixer.exe`. Windows asks for administrator rights; allow them.
4. Choose the **Language** on the sign-in card. The program takes it from Windows the first time.
5. Paste your key into **License key** and press **Paid**. Without a key press **Free**. The key is remembered for the next start.
6. If an update is offered, install it.
7. Start Path of Exile, best in Windowed Fullscreen, and enter the game with a character.
8. Look at the plug icon at the right end of the tab row. Green means the program is connected to the game.
9. Press Insert to hide or show the program window.

Before the first automatic purchase remember the stop key: F12 stops all trading at once.

If the sign-in is refused, see [Sign-in problems](#sign-in-problems). If the program does not start at all, see [The program does not start](#does-not-start).

<a name="main-window"></a>

### The main window
<!-- kb: Tabs in order, plug icon, version chip, Join Discord, what a locked or grey tab means -->

The tabs are, from left to right: **Trade**, **AutoPot**, **Radar**, **Plugins**, **Configuration**, **Smoother**, **Limited User**, Debug, **System Logs**. Debug is for the developers; open it only when support asks.

At the right end of the row:

- The license sign: how much time your key has left, **Lifetime** for a key without an end, or **Free**.
- The version, for example `v54`. When an update is available it turns into an update button.
- **Join Discord**. With a paid key it links your Discord account and opens our server; see [Discord and Telegram](#discord-telegram).
- The plug icon. Green: in the game (with **Buy mode** **WGC**: the game was found). Yellow: connecting, no character in the game yet, or a problem. Red: the game was not found. Point at it to read the reason.

If several game windows are open, click the plug icon and choose one under **Game process**. **Auto (recommended)** lets the program choose, **Refresh** reads the list again.

A locked tab says why it is locked:

| What the tab says | What it means |
|---|---|
| "paid feature" | The tab is not part of your current access. Sign in with a key that includes it, then restart POE1Fixer. |
| "no connection to the server" | The list of your features has not arrived yet. The tab opens by itself when it does. After more than a minute check the internet connection and restart POE1Fixer. |

Which tabs need a key: see [Free and paid](#free-and-paid).

Some tabs are grey while **Buy mode** is **WGC**; see [Memory or WGC](#buy-mode).

<a name="free-and-paid"></a>

### Free and paid
<!-- kb: What is free, what needs a paid key: Trade and Radar paid; Smoother, AutoPot, plugins free; which key to buy for Path of Exile 1 -->

| Part of POE1Fixer | What it needs |
|---|---|
| **Trade** (all automatic buying), **Radar** (with the quest guide), messages in Discord and Telegram | A paid key |
| **Smoother**, **AutoPot**, **Plugins** (every plugin of the catalog), **Limited User**, **Configuration**, **System Logs** | Nothing. Press **Free** at the sign-in. |

- There is no special key for Path of Exile 1. The ordinary key of POE2Fixer opens POE1Fixer too, so you need only one.
- A key with packet trade works as well, but adds nothing here: trading with the game closed exists only in POE2Fixer.
- A key is not tied to one PC. It runs one program at a time.

If this ever changes, a locked tab says so after the sign-in.

<a name="not-included"></a>

### What POE1Fixer does not have
<!-- kb: Not in POE1Fixer: switch to PoE 2, skill or macro keys, item prices, AutoCraft, atlas, trading with the game closed, proxy, Linux -->

- No switch between the games. Path of Exile 2 needs the separate program POE2Fixer.
- No keys for skills: no custom hotkeys, no macros, and no plugin for it. [AutoPot](#autopot) presses flasks only.
- No item prices in the game, no crafting, no Atlas tools, no automatic Currency Exchange, no pickup of loot.
- No buying with the game closed. For that there is [TradeNode](#tradenode).
- No proxy setting.
- No version for Linux, macOS, Steam Deck or consoles. POE1Fixer is a Windows program, and the game has to run on the same PC.

The [plugin catalog](#plugins) is small. What is in it now you see in **Plugins → Catalog**.

<a name="trade"></a>

## Trading
<!-- kb: What POE1Fixer trading does and what must be ready before the first search -->

POE1Fixer watches searches of the official trade site and buys what they find. It travels to the seller's hideout, buys the item in the shop window and can return home. The game must be running on this computer, with a character in it. Trading needs a paid key.

What must be ready:

- A source of trade-site data: the browser extension ([Trade Bridge](POE1-Trade-Bridge)) or cookies ([Trade cookies](POE1-Trade-Cookies)).
- The browser or the cookies belong to the same account that is in the game.
- The character is level 25 or higher. The trade site refuses lower ones.
- The character plays in the league of the search.
- The currency is in the character's inventory. Currency in the stash does not count. [Currency restock](#currency-restock) can refill it from the stash.
- The character has enough gold for the trips and free inventory space.

Do not use your main account for this: automatic trading always carries a risk of a ban.

<a name="first-search"></a>

### Start your first search
<!-- kb: Step by step: connect the trade site, copy a search link, Track URL, press play -->

1. Set up [Trade Bridge](POE1-Trade-Bridge) or [Trade cookies](POE1-Trade-Cookies).
2. Open the official trade site `https://www.pathofexile.com/trade` in your browser and sign in.
3. Choose the league, the item filters and a price you agree to pay. Run the search.
4. Copy the whole address from the browser's address bar. It does not have to end with `/live`.
5. In POE1Fixer open **Trade → Trade Links** and press the + button above the list. Paste the address, type a label and press **Track URL**.
6. Press the play button of the search.
7. Wait until **State** shows **Monitoring**. New listings that match are now bought by themselves.

Start with one narrow search. Add more when it works.

To stop one search press its stop button. To stop everything press F12.

<a name="live-or-manual"></a>

### Live Search or Manual Buy
<!-- kb: Play button watches new listings; the cart buys existing ones, also in bulk (all maps or gems of one seller); not both together -->

| | How to start | What it does |
|---|---|---|
| Live Search | The play button of a search | Waits for new listings and buys them |
| **Manual Buy** | The shopping cart of a search | Buys from the listings that already exist |

**Manual Buy** opens **Manual Buy Setup**. Type a number under **Quantity Limit (0 = No Limit):** and press **Buy Specific Amount**, or press **Buy ALL Listed**. **Buy ALL Listed** can buy many items, so check the price in the search first. Several items of one seller can be bought in one visit. Press the cart again to cancel.

With the source **Built-in (tls-client)** several manual buys wait in a queue. With **Browser extension** start the next one when the first has ended.

The two do not run together. "Cannot Start Manual Buy" means: stop the live searches first. "Cannot Start Live Search" means: let the manual buy finish or cancel it.

POE1Fixer makes one purchase at a time. Listings that appear while it is buying or depositing are skipped.

<a name="search-list"></a>

### The search list
<!-- kb: Every column, state and button of Trade Links, moving and removing a search -->

| Button of a search | What it does |
|---|---|
| Play / stop | Starts or stops the live search |
| Shopping cart | **Manual Buy** |
| Pen | **Edit Note and URL**: change the label, the address or the group |
| Gear | **Search Configuration**: price filters and other settings of this search |
| Clipboard | Trade logs of this search |
| Trash | Removes the search after **Yes, Remove** |

Click the name of a search to open it in the browser. Right-click the name and use **Move to group** to move it.

**State** shows **Monitoring** (it works), **Linking...** (connecting), **Paused**, **Stopped**, **Manual Buy**, or a waiting time when the trade site asks for a pause. The search goes on by itself after that time.

**Paused** stays when a spend limit was reached, or, with **Built-in (tls-client)**, when the trade site refused the search, for example because the character plays in another league. Fix the reason, press the button of the search to stop it, then press play.

If a search stays on **Linking...**: with **Browser extension** open its pinned tab, sign in, pass the browser check and [update the extension](POE1-Trade-Bridge#update). With **Built-in (tls-client)** enter a fresh POESESSID.

**Performance** counts what this search did: trips to sellers, items bought, failed attempts, items that were in demand, and how much of a spend limit is used. Point at a number to read its name. **Purchase time** shows how long the last purchase took; point at it for the stages.

The play button is grey while the game is not found. **Manual Buy** is also blocked while the red "Trade stopped" line is shown; see [Trading stopped by itself](#trade-stopped).

<a name="trade-groups"></a>

### Groups
<!-- kb: Create, rename, start and stop a group of searches in POE1Fixer -->

1. Press the folder button above the list, type a **Group name** and press **Create**.
2. Add searches with the + on the group's header, or right-click a search name and choose **Move to group**.
3. The header's buttons start or stop every search of the group. The pen renames the group.

Searches without a group stand under **Ungrouped** at the end. A group without a search is gone after a restart of the program. There is no button that starts all groups at once, and POE1Fixer has no export or import of searches.

<a name="price-filters"></a>

### Price filters and other settings of a search
<!-- kb: Search Configuration: Profit Filters, Auto-Reconnect, notification, whisper delay -->

The gear of a search opens **Search Configuration**. Changes are saved at once; **Save & Close** closes the window.

| Setting | On | Off |
|---|---|---|
| **Profit Filters** | Tick a currency and set **Min** and **Max**. Only listings in a ticked currency and inside its range are bought. 0 in **Max** means no upper limit. | Untick every currency: any price is bought |
| **Auto-Reconnect** | The search connects again by itself after a break, up to 5 tries in a row | It stays stopped |
| **Enable Notification** | You are told about hits of this search. The Discord and Telegram message about a purchase follows this box too. | No messages for this search |
| **Enable Whisper Delay** | **Manual Buy** waits **Delay (ms):** (1 to 10000, at first 500) after each bought item. Only with the source **Built-in (tls-client)**. | No pause |

A currency that is not in the list cannot be ticked. As soon as one currency is ticked, prices in all others are skipped.

The price written in the search on the trade site always applies as well. If a search finds items but never buys, look at **Profit Filters** first.

<a name="data-source"></a>

### Trade data source
<!-- kb: Browser extension, Built-in (tls-client) or Remote TLS agent on an own Linux server: what each needs; no proxy setting -->

**Trade → Settings → Trade data source → Source** decides how POE1Fixer talks to the trade site.

| Source | What it needs | Guide |
|---|---|---|
| **Browser extension** (the default) | Your browser stays open, with the extension and a signed-in trade site | [Trade Bridge](POE1-Trade-Bridge) |
| **Built-in (tls-client)** | The POESESSID cookie; no browser is needed while trading | [Trade cookies](POE1-Trade-Cookies) |
| **Remote TLS agent** | Your own Linux host and the POESESSID cookie | [Remote agent](POE1-Trade-Bridge#remote-agent) |

Changing the source stops the running searches. Start them again afterwards.

POE1Fixer has no proxy setting. With **Remote TLS agent** the searches run on your own Linux host instead; the game still uses the connection of your PC.

With every source POE1Fixer and the game stay open on your computer. To trade with the computer off, see [TradeNode](#tradenode).

<a name="buy-settings"></a>

## Buy settings
<!-- kb: Where the buy settings are; the mouse moves and the game comes to the front at a purchase: can I use the PC meanwhile? -->

Open **Trade → Settings** and find **In-game auto-buy**. These settings apply to every search.

When the seller's shop opens, POE1Fixer finds the item and clicks it in the game window. It uses your real mouse and keyboard: the pointer moves, and the game window comes to the front, also when it was minimized. There is no mode that buys without the mouse.

- While the searches only wait, you can use other windows on the PC.
- During a purchase or a deposit leave the mouse and keyboard alone.
- F12 stops the purchase that is running.

<a name="buy-mode"></a>

### Memory or WGC
<!-- kb: Buy mode: Memory is the default; WGC works from the screen and turns other tabs off -->

| **Buy mode** | How it finds the item | When to choose it |
|---|---|---|
| **Memory** (the default) | Reads the shop from the game and clicks the exact cell | Normally. It is the fastest and most reliable mode. |
| **WGC** | Looks for the highlighted item on the screen | When the program does not support the new game version yet |

**WGC** needs the game in Windowed or Borderless mode. While it is on, POE1Fixer does not read the game, so **AutoPot**, **Radar**, Debug, **Spend Limits**, **Auto-Stash** and AFK recovery are not available. Switch back to **Memory** to use them.

<a name="shop-open"></a>

### When the shop does not open
<!-- kb: Open the shop myself, waiting time, Purchase Items text, Click interval -->

These settings work in **Memory** mode only.

- **Open the shop myself** (on by default). If the shop does not open after the trip, the character walks to Faustus in the seller's hideout and chooses "Purchase Items". It is tried once per purchase. Untick it to switch it off.
- **Wait before trying**: how long to wait for the shop first, 1000 to 15000 ms, default 3000. A higher value helps when your loading screens are long.
- **"Purchase Items" text**: leave it empty. The program knows the wording in the game's languages. Fill it in only when the log says that no row matched; copy the row the log shows.
- **Click interval**: the pause between repeated clicks, 1 to 300 ms, default 15. A lower value repeats a lost click sooner. The first click is never delayed.

<a name="return-home"></a>

### Return to the hideout
<!-- kb: Return to hideout after a trade trip: on by default, sends /hideout -->

**Return to hideout after a trade trip (/hideout)** is on by default. After every trip, also when the item was already sold, the character goes back to your hideout. Untick it to stay in the seller's hideout.

<a name="in-demand"></a>

### Item is in demand
<!-- kb: Repeat the whisper when another buyer was first; off by default -->

The trade site may answer that an item is in demand: another buyer was first.

**Item is in demand - whisper again** (under **Whisper / teleport**, off by default) sends the same request once more in that case, like pressing the site's own "Teleport anyway?" button. Tick it to switch it on. The item can still be sold before you arrive.

<a name="force-teleport"></a>

### Force teleport
<!-- kb: Force teleport (continue=true): what it does, the program's ban warning, how to turn it off -->

**Force teleport (continue=true)** asks the site to teleport you even when another buyer was first.

The program marks it "VERY HIGH BAN RISK" and warns of a "very high chance of a permanent, unrecoverable account ban". It advises using **Item is in demand - whisper again** instead. The decision and the risk are yours.

- On: tick it, read the warning, press **Yes, I accept the ban risk**.
- Off: untick it.
- It is never saved. After every start of POE1Fixer it is off.

<a name="auto-stash"></a>

## Auto-Stash
<!-- kb: Deposit bought items into the own or the guild stash: on, off, threshold, target tabs, tab not found, stash affinity -->

Auto-Stash puts bought items into your own stash or the guild stash when the inventory fills up. It works with live searches and with **Manual Buy**. It needs **Buy mode** **Memory** and a stash in your hideout.

It is on by default: **Trade → Settings → Auto-Stash → Auto-stash bought items**. Untick it to switch it off. The settings below are shown only while it is on. It cannot be switched on while a search or a manual buy runs; stop trading first.

1. **Inventory threshold %**: how full the inventory must be before a deposit, 10 to 80, default 50.
2. **Protected slots (never stashed)**: left-click the cells whose items must stay with you. The more cells you protect, the higher the lowest possible threshold. **Clear all** removes the marks.
3. **Dump to**: **Own stash** or **Guild stash**.
4. **Target stash tabs**: type the exact name of a tab and press **Add**. The tabs are used from top to bottom; the arrows change the order. With no tab in the list a normal tab with free space is used. A special tab, for example the one for currency, is used only when you name it.
5. **When all target tabs are full**: **Use any free tab** (the default) or **Stop and notify**. The second one stops trading until you make room and press **Resume**.

If a tab in the list was renamed, change its name here too.

You have more tabs than fit into the row above the stash? Open the game's list of all tabs at the right side of the stash window and leave it open: the program finds the tabs there by name. A tab whose button or row is out of sight is skipped. Move it to the front. This holds for **Currency restock** too.

There is no setting that ignores the affinities of the game. If items land in another tab than you chose, remove the affinity from that tab in the game.

For the guild stash, place it in your hideout and check that your guild rank may put items into the tab.

There is no plugin or button that moves items between your own stash and the guild stash.

<a name="currency-restock"></a>

### Currency restock
<!-- kb: Keep currency in the inventory: bind it to protected cells and refill from stash tabs; restock does not work, tab not found -->

POE1Fixer can refill the currency you pay with. **Auto-stash bought items** must be on, and the game must run in English: the program looks for the English names of the currency.

1. Under **Protected slots (never stashed)** left-click a cell to protect it.
2. Right-click the protected cell and choose a currency under **Assign currency**. Bind as many cells as you need stacks.
3. Under **Currency restock** choose **Take from**: **Own stash** or **Guild stash**.
4. Add the names of the tabs that hold the currency under **Source tabs (in order)**. The special currency tab works too. Without a name here nothing is refilled.

The refill starts when every cell bound to a currency is empty, and puts one stack into each cell. To switch it off for a cell, right-click it and choose **Clear assignment**.

"Currency restock failed" means that the currency was not found or not taken. Check the tab names, that the tabs still hold this currency, that the list of all tabs is open in the stash window, and the language of the game. When the stash has none left, the program tries again after 5 minutes.

<a name="stash-advanced"></a>

### Advanced timing
<!-- kb: Auto-Stash Advanced: transfer delay, open delay, retries, maximum clicks -->

**Advanced…** holds four values. Change them only when items stay behind or the game is slow.

| Value | Range | Default |
|---|---|---|
| **Item transfer delay (ms)** | 30-1000 | 80 |
| **Stash open verify delay (ms)** | 50-2000 | 200 |
| **Move-click retries** | 1-20 | 5 |
| **Max transfer clicks per dump** | 10-500 | 80 |

If items are left in the inventory, raise **Item transfer delay (ms)** first.

<a name="limits-and-logs"></a>

## Spend Limits and Trade Logs
<!-- kb: Two tools of the Trade tab: a cap on spending, and the history of attempts -->

**Spend Limits** stops buying when a sum is spent. **Trade Logs** shows every attempt and its result.

<a name="spend-limits"></a>

### Spend Limits
<!-- kb: Add, edit, reset or delete a limit per currency; the Gold rule; REACHED -->

It needs **Buy mode** **Memory**.

1. Open **Trade → Spend Limits** and press **Add Limit**.
2. Choose the **Currency** and type the **Limit Amount**.
3. Under **Apply to Links** tick the searches it counts for. None ticked means all of them.
4. Press **Save**.

The box at the start of a row switches the rule on and off. The other buttons edit it, reset its progress or delete it. **Reset All** resets every rule.

An item that would take the sum over the limit is not bought, and its search is paused. So a search can stop before the rule shows **REACHED**.

To go on: reset the rule or raise its limit. Then stop the paused search and press play.

Good to know:

- Each rule counts one currency. Chaos and divine are not added together.
- The count is not saved. It starts at zero after every start of POE1Fixer.

A rule for **Gold** counts every loss of in-game gold. Trips to sellers cost gold, so this rule protects your reserve.

<a name="trade-logs"></a>

### Trade Logs
<!-- kb: Open the logs, filter by status, meaning of each status, statistics, clearing -->

The clipboard button above the searches opens all logs. The clipboard button of a search opens only its own.

| Status | What happened |
|---|---|
| **Success** | The item was bought |
| **In Demand** | Another buyer was first. Shown with the source **Built-in (tls-client)**. |
| **Teleport Fail** | The trip was refused. With **Browser extension** or **Remote TLS agent** it means that another buyer was first. |
| **Buy Failed** | The character arrived but the purchase did not happen, often because the item was already gone |

Open an entry to see the item, the price and how long each stage took. You can search, sort and filter by status. The statistics page has **Overview**, **Session**, **By Day** and **By URL**.

**Clear** deletes for good. Clearing the statistics also deletes the log entries they are counted from.

<a name="afk-recovery"></a>

## AFK recovery
<!-- kb: Return to the game after a logout, a hung loading screen or a crash; on and off -->

**Trade → Settings → AFK Recovery** brings the character back so that trading can go on. It works only while a search or a manual buy runs, and needs **Buy mode** **Memory**.

| Setting | What it does | Default |
|---|---|---|
| **Auto log in** | When the game falls back to the login screen, presses Log In and Play again | On |
| **Hung-load disconnect timeout (s)** | A loading screen longer than this counts as hung; the program disconnects and signs in again. 10 to 300 s. | 120 |
| **Restart the game after a crash** | Starts the game again when it closes or crashes while trading. Works together with **Auto log in**. | On |
| **Game path** | Where the game is. It fills in by itself while the game runs. **Browse...** sets it by hand; clear the field to return to automatic. | Automatic |

Untick **Auto log in** when you want to leave the game to yourself.

The game must remember your login details, because POE1Fixer does not type the account password. It finds the Log In and Play buttons only when the game runs in English or Russian. In another game language untick **Auto log in**: the program then waits until you have signed in, and trading goes on. If the login fails again and again, trading stops with "Re-login failed"; sign in to the game yourself and press **Resume**.

<a name="notifications"></a>

## Notifications
<!-- kb: Pop-ups in the game or in Windows: on, off, place, sound, what they show -->

Open **Trade → Notification**. The right side sets the messages on this computer.

- On or off: **Enable notifications**.
- **Show notifications in**: **Automatic (game or Windows)** shows them in the game while the game is in front and as Windows notifications otherwise. You can also fix one of the two: **Game overlay** or **Windows notification**.
- **Show notifications at**: a corner, or **Custom (dragged)**. Tick **Show test notification** and drag the sample to the place you want.
- **Play a sound** and **Notification sound**: untick the first one for silence.
- **What to display**: **Item icon**, **Price**, **Seller name**, **Item mods**.
- **Display time**: 3 to 30 seconds.

<a name="discord-telegram"></a>

### Discord and Telegram
<!-- kb: Link Discord or Telegram in POE1Fixer, choose events, get the Legend role, unlink -->

These messages need a paid license.

To link Discord:

1. Press **Join Discord** at the right end of the tab row. Or open **Trade → Notification → Remote notifications (Discord & Telegram)** and press **Link** beside **Discord**.
2. The browser opens. Confirm the access in Discord.
3. Return to the program: the row now shows your Discord name.

This also gives you the Legend role on our Discord server. With the free version **Join Discord** only opens the invitation.

If the browser says "This Link Was Already Used or Has Expired", the last page was loaded a second time, or more than ten minutes passed before you confirmed. If the program shows your Discord account, everything is done. Otherwise press **Join Discord** again. If it says "Too Many Attempts", wait 15 minutes first.

To link Telegram:

1. Press **Link** beside **Telegram** in the same place.
2. The Telegram bot opens. Press Start in it.

Then choose the messages:

| Event | When |
|---|---|
| **Item purchased** | A purchase is confirmed |
| **Auto-stash started (inventory full)** | A deposit begins. Off by default. |
| **Purchases stopped** | Buying stopped by itself |
| **Re-logged into the game** | AFK recovery signed in again |
| **Trade-site rate limit** | The trade site asked for a pause |
| **Periodic summary** | A digest at the interval of **Summary every**, 15 to 360 minutes |

**Test** sends a test message; it works once Discord or Telegram is linked. **Unlink** switches the service off for this key.

With **Buy mode** **WGC** only the messages about rate limits, a wrong account and updates are sent.

<a name="autopot"></a>

## AutoPot
<!-- kb: Automatic flasks by rules such as life below a limit: set up, on, off; it presses no skills (Steelskin, guard skills) -->

AutoPot presses your flasks by rules, for example when life falls below a limit. It is free. It presses flasks only: no skills such as Steelskin, and POE1Fixer has no plugin or other function for skills either. It is off by default and needs **Buy mode** **Memory**.

1. Enter the game with your character.
2. Open **AutoPot → Flasks**. Choose your **Build**, or leave **Detect from my character**.
3. Press **Configure automatically**. AutoPot reads your belt and sets a rule for each flask.
4. Look at the tiles. Click a flask to change its rule.
5. Turn on the switch at the top. It then says **AutoPot is on**.

To switch it off, use the same switch. You can set a key for it: **Configuration → Hotkeys → Toggle AutoPot**. The key works while the game or the program is in front.

Each character has its own rules. After you change flasks press **Configure automatically** again; it asks before it replaces rules you changed by hand.

AutoPot presses nothing in towns and hideouts, while you type, while the game window is not in front, and right after you enter an area. The line at the top always says what it is waiting for.

<a name="autopot-builds"></a>

### Build presets
<!-- kb: Which Build preset to choose: Life, Low Life, energy shield, Mind over Matter and others -->

| **Build** | For whom |
|---|---|
| **Detect from my character** | Picks life, energy shield or both from your maximum values |
| **Life** | You live on life. Life flasks at 60 %, mana flasks at 40 %. |
| **Low Life** | You keep life low on purpose |
| **Life and energy shield** | You rely on both |
| **Energy shield (Chaos Inoculation)** | You live on energy shield |
| **Eldritch Battery** | Your skills spend energy shield |
| **Mind over Matter** | Damage hits your mana first, so mana flasks go earlier, at 50 % |
| **Righteous Fire** | No flask is pressed that would put your fire out |

A new choice works after you press **Configure automatically**.

<a name="autopot-rules"></a>

### Change the rule of one flask
<!-- kb: Conditions of a flask, its key, Advanced values, dangerous flasks, tinctures -->

Click the flask's tile.

- **Use this flask** switches this flask on or off. The rule stays.
- **Key** comes from the game settings. If the game uses a mouse button or a key combination, AutoPot cannot press it: bind a plain key in the game and pick the same one here.
- **Press it when any of these is true**: one true condition is enough. **Add condition** offers life, mana and energy shield limits, damage taken, bad effects such as **Frozen** or **Bleeding**, enemies nearby, movement, a timer, charges and other flasks.
- **But only while all of these are true**: extra conditions that must all hold.
- **Advanced**: **Uses to keep for yourself**, **Minimum time between uses**, **Press while another is healing**.
- **For all flasks: shortest gap**: the pause between any two presses.

Some unique flasks can kill you at the wrong moment. AutoPot marks them **Dangerous** and leaves them off until you press **Allow it**. Tinctures are shown but never pressed.

<a name="autopot-tiles"></a>

### Why a flask is not pressed
<!-- kb: AutoPot tile states: No rule, No key, On hold, Low charges, No effect and what to do -->

| The tile says | What to do |
|---|---|
| **No rule** | Press **Configure automatically** or add a condition |
| **No key** | Bind a key for the flask in the game, or pick one here |
| **Off** | Tick **Use this flask** |
| **Needs permission** | The flask is dangerous. Allow it only if you know what it does. |
| **On hold** | Read the line at the top: town, typing, another window, just arrived |
| **Low charges**, **Waiting**, **Running**, **Healing** | Normal. The flask has no charges yet or is not needed now. |
| **No response** | The game did not react. Check that the key is the same in the game. |
| **No effect** | Pressed twice without a visible effect. It is paused until the next area. |
| **No reading** | The program cannot read the flask now. Enter the game and wait a moment. |

**AutoPot → Log** shows the last 32 presses and disconnects with the reason. **Copy** copies them for support.

<a name="auto-disconnect"></a>

### Auto-disconnect
<!-- kb: Emergency disconnect: how to turn it on, its limits, the panic key, the test button -->

When the character is about to die, AutoPot can cut the game's connection. You land at the login screen.

1. Open **AutoPot → Auto-disconnect**.
2. Turn on **Disconnect automatically**. It is off by default and works only while AutoPot is on.
3. Tick the limits you need: **Life under**, **Life under, in points**, **Energy shield under**, **Life and shield together under**, **Lost within one second**. **Life under** is ticked at first, at 25 %. Each one can fire alone.
4. **But only when no life flask can help** makes it wait while a life flask has a use left.

Keep the limit below that of your emergency flask, so that the flask gets its chance first.

To disconnect by hand, set a key in **Configuration → Hotkeys → AutoPot: disconnect now**. It works even with AutoPot off, but only while the game is in front and you are not typing. **Test: disconnect now** really disconnects you. Both are refused in towns and hideouts.

**What it cannot do**

- One big hit can still kill you: a hit the server has counted cannot be undone.
- With a bad connection the character can stay in the game a few seconds longer.
- You lose the area and need a portal back.
- It does not work when the game is connected over IPv6. The program says so.

If trading was running, it stays stopped after an emergency disconnect until you press **Resume**.

<a name="radar"></a>

## Radar
<!-- kb: Turn the radar on and off, where it draws, terrain, paths, standalone panel -->

The radar draws the area's layout, monsters, chests, league objects and routes over the game map. It is part of POE1Fixer and needs a paid key, **Buy mode** **Memory** and a character in the game.

- On or off: **Radar → General → Enable radar** (on by default). A key can be set in **Configuration → Hotkeys → Toggle radar**.
- **Hide in town and hideout** is on by default: it draws nothing there.

| Setting in **General** | What it does | Default |
|---|---|---|
| **Draw on the large map** | Draws on the full map | On |
| **Draw on the minimap** | Draws on the corner minimap | On |
| **Show walkable terrain** | The layout of the area; **Style** is **Outline** or **Filled** | On, **Outline** |
| **Draw paths** | Walking routes to things that have a path switched on; **Maximum paths** limits their number | On, 6 |
| **Show points of interest** | Marks bosses, encounters and exits that match your targets | On |
| **Hide untargetable monsters**, **Hide monsters with no life**, **Hide Legion monsters out of play** | Keeps the map clean | On |
| **Only draw monsters near you** | Hides monsters farther than the radius beside it | Off |

**Standalone panel** is a separate map window of the radar. By default it appears **When the map is unavailable**; choose **Always** or **Off** to change that.

If the icons stand beside the game's own ones, open **Advanced: map calibration** and change the scale or the position. **Reset calibration** returns to the start values.

<a name="radar-icons"></a>

### Icons
<!-- kb: Show or hide each kind of object, change its icon, size, colour, label and path -->

**Radar → Icons** has one row for every kind of object: monsters by rarity, chests, league mechanics, NPCs, players, quest objects, exits and more.

- **Show** switches the kind on or off.
- **Icon**, **Size** and **Colour** change its look.
- **Label** writes the name beside it.
- **Path** draws a route to the nearest ones.

**Use the game's own icons** (on by default) draws league mechanics and quest objects with the game's pictures. Untick it to use the icons from the table. **Set every size to** with **Apply to all** changes all sizes at once.

<a name="radar-targets"></a>

### Targets
<!-- kb: Mark or hide a particular object: pick it from Nearby, Ignore, add a path -->

A target marks one particular thing: a monster, an object or a part of the map.

1. Open **Radar → Targets** near the thing you want to mark.
2. Find it in the "Nearby" list and press +. You can also press + above and type the **Path pattern** yourself.
3. Give it a name, an icon and a colour. Tick **Draw a path** for a route to it.
4. Under **Applies in** choose **Every area**, **Current area** or another area.

**Ignore (hide instead of mark)** hides the thing. Untick **Enabled** to switch a target off without deleting it.

<a name="quest-guide"></a>

### Quest guide
<!-- kb: Campaign routes: colours, on and off, correct the step by hand, reset progress -->

The quest guide leads you through the campaign with routes on the map: red to the story, yellow to useful side objectives (passive skill points, Labyrinth trials), gray to ones you can skip.

- On or off: **Radar → Quest guide → Enable the quest guide** (on by default). The radar must be on.
- **Show useful side objectives** is on, **Show skippable objectives** is off by default.
- **Skip what the quest log shows as done** reads the game's quest log and leaves out finished objectives.
- **Guess unexplored exits** draws dashed routes to unknown exits until the right one is found.
- **Frame quests in the game's list** frames the quests on the right of the screen in the same colours. **Show the order** numbers them.
- **Maximum guide paths** is 3 by default.

The progress is kept for each character. If the guide shows the wrong step, use **Previous step** and **Next step**. To go back past an objective you have already finished, untick **Skip what the quest log shows as done** first. **Reset progress for this character** starts again. **Forget learned exits** clears the exits it remembered.

<a name="radar-status"></a>

### The radar shows nothing
<!-- kb: Read Radar Status: not reading, WGC, map not available, terrain not recognised -->

Open **Radar → Status** and read the lines **Radar**, **Terrain** and **Game map**.

| What it says | What to do |
|---|---|
| "not reading (switched off)" | Tick **Enable radar** |
| "not reading (not in game)" | Enter the game with a character |
| "not reading (WGC buy mode reads no game memory)" | Set **Buy mode** to **Memory** |
| "paused while a trade runs" | Wait until the purchase or deposit ends |
| "not available for this game version" | Wait for an update of POE1Fixer. The radar uses its own panel until then. |
| "area data not recognised (game patched?)" | Wait for an update of POE1Fixer |
| Everything is read, but you see nothing | You may be in a town or hideout with **Hide in town and hideout** on, or both map options are off |

<a name="smoother"></a>

## Smoother
<!-- kb: Change game files for more FPS or a cleaner view: apply, revert, what must be true -->

Smoother changes files of the game on your disk: fewer effects, more FPS, other colours. Changing game files is your own decision and your own risk. We do not promise that any patch is safe for your account.

To apply patches:

1. After a game update start the game once, so that the update finishes. Then close Path of Exile.
2. Open **Smoother**. Under **Game files** press **Folder...** and choose the game's folder, or **File...** and choose `Content.ggpk` (standalone game) or `_.index.bin` in the folder `Bundles2` (Steam). The standalone game has no `_.index.bin`.
3. Tick the patches. The gear beside a patch opens its options.
4. Press **Apply Selected Patches** and wait until it says **Done**. A backup is made first when the files are unpatched.
5. Start the game.

To go back:

1. Close the game.
2. Press **Revert Changes**. It returns the original files from the backup.

Applying adds patches and never removes one. To drop a single patch press **Revert Changes** first, then tick the patches you want to keep and press **Apply Selected Patches**.

A game update can remove the patches. Apply them again then. The program refuses a backup that does not fit the new version of the game.

**Delete backup** removes the saved original. Without it **Revert Changes** cannot undo patches, so do not press it while patches are applied.

<a name="smoother-patches"></a>

### What each patch does
<!-- kb: The 14 Smoother patches: zoom, map reveal, fog, corpses, black screen (interface or sound gone), effects of skills -->

| Patch | Effect |
|---|---|
| **Mod Coloring** | Colours names and modifiers in the game as you choose |
| **Zoom Unlock** | Lets the camera move farther away; the slider beside it sets how far |
| **Map Reveal** | Removes the fog of war from the minimap; its gear sets the colours |
| **Effect Removal (Epk)** | Removes effect files for less clutter and more FPS |
| **Remove Fog** | Removes fog |
| **Remove Env. Particles** | Removes dust, ash and other floating particles |
| **Remove Shadows** | Switches shadows off |
| **Remove Lighting** | Makes the light flat and even |
| **Remove Corpses** | Dead bodies are not drawn |
| **Remove Delirium Fog** | Removes the fog of Delirium |
| **Remove All Particles** | Removes almost all particles |
| **Filter Skill Effects** | Removes the effects of the skills you choose |
| **3D World Disable (Black Screen)** | Draws only the interface, for the highest FPS |
| **Show HP Bar** | Monsters always show their life bar |

**Mod Coloring** and **Filter Skill Effects** need the game's lists once: press **Load game data** with the game closed. All patches are off until you tick them.

**3D World Disable (Black Screen)** hides more than you want? Its gear lists the file types it empties, and all of them are ticked at first. Untick `.dds` to keep the pictures of the interface, `.wav` and `.ogg` to keep the sound. Then press **Revert Changes** and apply again.

<a name="smoother-problems"></a>

### Smoother problems
<!-- kb: Game is running, no backup, revert refused, game does not start: how to repair -->

| What you see | What to do |
|---|---|
| "Game is running" | Close the game completely and try again |
| "Content.ggpk / Bundles2\_.index.bin not found in that folder" | Choose the folder where the game is installed |
| "Wrong game?" | You chose Path of Exile 2. Choose the Path of Exile 1 folder. |
| The game downloads its files again after every apply | Close the game, repair the game files (below), start the game once, close it and apply again. If it goes on, install the game again. |
| The item filter does not load after **Mod Coloring** | The filter looks for item names that you have changed. Remove the coloured items from **Mod Coloring** and keep the colours of modifiers. Press **Revert Changes**, then apply again. |
| Nothing changed in the game | Check that the chosen folder is the game you start, and that the patches were ticked. A game update removes them: apply again. |
| "No backup was made" | The files are already patched. Repair the game files (below), then press **Create backup**. |
| **Revert Changes** refuses, or the game does not start | Repair the game files |

To repair the game files:

- Steam: right-click the game, Properties, Installed Files, Verify integrity of game files.
- Epic: use Verify in the launcher.
- Standalone game: run `PackCheck.exe` from the game's folder, then start the game so that it repairs what was found.

<a name="limited-user"></a>

## Limited User
<!-- kb: Start the game under a separate Windows account: create a user, launch, delete -->

This tab starts Path of Exile under a separate Windows account that has no access to POE1Fixer's folder, so the game cannot scan your other programs. The page itself is titled **Restricted User**. We recommend it if you use the program without trading. It is an extra precaution, not a promise, and it does not help against a ban for automatic trading.

1. Put POE1Fixer into a folder of its own. It must not be the root of a drive, a Windows folder, Desktop, Downloads or Documents, and the game must not be inside it.
2. Open **Limited User**, press **Create New** and type a **Username** and a **Password** twice.
3. Choose the account under **Select User**.
4. Press **Browse** and choose the game's file. For Steam choose `steam.exe` and first exit Steam completely (tray icon, Exit).
5. Press **Launch Game**.

**Select User** lists only the accounts created here. Your own Windows account is not in it, so the list is empty at first.

The line **Detected game process:** says whether the running game uses the restricted account. The line **Last launch:** explains a failed start.

To stop using it, start the game in the usual way. **Delete** removes the account you chose; its profile folder stays on the disk. **Manage All** lists the Windows accounts. Do not delete accounts you did not create.

If **Launch Game** says that the folder is not suitable, move POE1Fixer or the game as the message asks.

<a name="plugins"></a>

## Plugins
<!-- kb: Install, enable, allow input, update, restart and remove a POE1Fixer plugin -->

Plugins add functions to POE1Fixer. Plugins of POE2Fixer do not work here.

1. Open **Plugins → Catalog** and press **Install** on the plugin you want. It starts at once.
2. Open **Plugins → Installed**, choose it and set it up under **Plugin settings**.

| Control | What it does |
|---|---|
| **Run plugins** | Switches all plugins on or off |
| **Enable** | Switches one plugin on or off |
| **Allow input** | Lets the plugin press keys and click in the game. Off until you tick it. |
| **Restart** | Starts the plugin again, also after repeated errors |
| "Update to …", **Repair** | Installs a new or a fresh copy; your settings stay |
| **Remove** | Deletes the plugin; its settings stay |
| **Rescan**, **Open plugins folder** | For plugins you put into the folder yourself |

A plugin is a program by another author. Install only plugins from authors you trust.

If a plugin does not work, open its **Recent log**. "Stopped after errors" means it failed several times: press **Restart**, then look for an update.

To write your own plugin, start from the "SDK Example" plugin in the catalog.

<a name="passive-tree-planner"></a>

### Passive Tree Planner
<!-- kb: Plugin that shows a Path of Building build on the game's passive tree: import and use -->

This plugin shows a Path of Building build on the game's own passive tree.

1. Install "Passive Tree Planner" from **Plugins → Catalog**.
2. Open its **Plugin settings** and the "Builds" page. Paste a Path of Building export code, a link from pobb.in, pastebin.com or poe.ninja, or a passive tree link from pathofexile.com. Press "Import".
3. Open the passive tree in the game.

What you see: green rings are points to take, the numbers give the order, red rings are points to refund, orange rings are masteries with another effect than in the build.

- A build with several trees follows your level while "Automatic" and "Follow my level" are on. Click a tree in the table to choose it yourself.
- Nothing is drawn while the passive tree is closed.
- Cluster jewel points are not shown. Points you planned but have not applied do not count.
- "The tree data does not match the game" after a patch: press "Update tree data" on the "Status" page.

To switch it off, untick **Enable**.

<a name="configuration"></a>

## Configuration
<!-- kb: Language, theme, interface size: Configuration, General -->

Open **Configuration → General**.

- **Language**: English, German, Spanish, French, Japanese, Korean, Portuguese (Brazil), Russian or Thai. It works at once.
- **Theme**: the colours of the program.
- **Interface scale**: 80 to 200 %. **Reset** returns to 100 %.

<a name="hotkeys"></a>

### Hotkeys
<!-- kb: Default keys of POE1Fixer (F12 stop, Insert menu) and how to change or clear them -->

Open **Configuration → Hotkeys**.

| Action | Default |
|---|---|
| **Stop all trades** | F12 |
| **Show/hide program window** | Insert |
| **Toggle radar** | not set |
| **Toggle AutoPot** | not set |
| **AutoPot: disconnect now** | not set |

Click the key and press a new one; hold Ctrl, Shift or Alt for a combination. Esc cancels. The cross beside the key clears it. Only keyboard keys work. One key does one thing: if you give a used key to another action, the first action loses it.

The keys work everywhere in Windows, not only in the game. F12 in your browser stops trading too.

If you cleared the key of the program window, click the POE1Fixer icon near the Windows clock: it shows the window again.

<a name="settings-files"></a>

### Settings, another PC, reset
<!-- kb: Where POE1Fixer keeps settings and searches, how to move them to another PC or reset them -->

All settings and searches are in the folder `Configs` beside the program. An update keeps it.

- **Another PC or a new folder.** Close the program and copy the folder `Configs` into the new program folder. On another PC enter the license key and the cookies again: they are saved for one PC only. A key is not tied to a PC, but it runs on one PC at a time.
- **Start from zero.** Close the program and rename the folder `Configs`. The next start uses the default settings.

Never send this folder to anyone. It holds your saved key and cookies.

<a name="updates"></a>

### Updates
<!-- kb: Check for updates, install, switch the check on startup off, failed update -->

- **Configuration → General → Updates → Check for updates** looks for a new version. When there is one, the version at the right end of the tab row becomes a button as well.
- Press **Update**, wait for the download, then **Install and restart**. The program restarts; start your searches again.
- **Check for updates on startup** is on by default. Untick it to switch the check off.
- "Update Required" means that the program cannot sign in without the new version.

After an update reload the browser extension too; see [Update the extension](POE1-Trade-Bridge#update).

<a name="help"></a>

## Troubleshooting
<!-- kb: First checks when something in POE1Fixer does not work -->

| Problem | What to do |
|---|---|
| The program does not start or closes at once | See [The program does not start](#does-not-start) |
| The program window is gone | Press Insert, or the key you chose for **Show/hide program window**. Or click the POE1Fixer icon near the Windows clock. |
| The plug icon is red | Start the game. If it runs, click the icon, press **Refresh** and choose the process. |
| The plug icon stays yellow | Point at it and read the reason; see [Connection to the game](#game-connection) |
| A tab is locked or grey | See [The main window](#main-window) |
| Nothing is bought | See [Nothing is bought](#nothing-is-bought) |
| The red line "Trade stopped" | See [Trading stopped by itself](#trade-stopped) |
| AutoPot does not press | See [Why a flask is not pressed](#autopot-tiles) |
| The radar is empty | See [The radar shows nothing](#radar-status) |
| It worked until a game patch | Wait for an update of POE1Fixer. Trading may work in the meantime with **Buy mode** **WGC**. |

<a name="does-not-start"></a>

### The program does not start
<!-- kb: POE1Fixer does not open, closes at once or is deleted by the antivirus: clean install steps -->

1. Unpack the whole archive into a new folder. The program does not work from inside the archive.
2. Look into the antivirus, Windows Defender too. If it removed a file, add the program folder to its exceptions and unpack the archive again. Defender can switch itself on again.
3. Restart the PC and start `POE1Fixer.exe`. Allow the administrator rights.
4. "could not start its graphics" means: update the driver of the graphics card.

If it still closes, tell support your Windows version, the antivirus and the exact text of the message.

<a name="sign-in-problems"></a>

### Sign-in problems
<!-- kb: Every refusal of the sign-in window by its title, and what to do -->

| Title of the message | What to do |
|---|---|
| "No license key entered" | Paste the key, then press **Paid**. Without a key press **Free**. |
| "This license key is not recognised" | Copy the key again from your purchase, without spaces |
| "Your license has expired" | Renew it, or press **Free** |
| "This license key is frozen", "This license key is blocked", "Key disabled", "This PC is blocked" | Contact support |
| "Your PC clock is wrong" | In Windows open Date & time and turn on "Set time automatically" |
| "No connection to the server" | Your license is fine. Check the internet, VPN, proxy and firewall. |
| "The server did not reply", "The server could not sign you in", "Service is temporarily down" | Nothing is wrong with your key. Try again in a few minutes. |
| "Could not set up a secure connection", "The connection is not trustworthy" | Switch off HTTPS scanning in the antivirus, a proxy or a VPN for POE1Fixer |
| "Free version is switched off" | Sign in with a key, or try later |
| "An update is required" | Install the offered update |
| "The offered update could not be verified" | Download POE1Fixer again from [poefixer.trade](https://poefixer.trade/download/latest?product=poe1) |
| "The server and POE1Fixer could not agree" | Try again shortly. If it goes on, download the latest version. |
| "This key is now in use on another computer" | One key runs one program at a time, POE1Fixer and POE2Fixer together. The newest start closes the older one. Close the other program or the other PC, then start again. |
| "Could not read this PC's hardware ID" | Close the program, right-click it and choose "Run as administrator" |
| "Sign-in could not be started", "Sign-in was refused" | Try again and restart the program. If it goes on, send support the code from the message. |

**Try again** repeats the sign-in.

<a name="game-connection"></a>

### Connection to the game
<!-- kb: The game is found but POE1Fixer cannot connect: the reason in the plug icon -->

| The reason in the plug icon | What to do |
|---|---|
| "this game version is not supported yet" | The game was patched. Wait for an update of POE1Fixer. |
| "Windows denied access to it" | Start POE1Fixer as administrator |
| "its modules cannot be read yet" | Normal for a few seconds while the game starts |
| "the selected process is not the game" | Click the icon and choose **Auto (recommended)** |
| "the process has exited" | Start the game again |

The plug icon is green, but nothing is shown in the game: set the game to "Windowed Fullscreen" in its own graphics options. In exclusive fullscreen nothing can be drawn over it.

<a name="nothing-is-bought"></a>

### Nothing is bought
<!-- kb: Ordered checklist for POE1Fixer when a search runs but no item is bought -->

Check in this order:

1. The plug icon is green and the character stands in the game.
2. The search shows **Monitoring**. If it shows a waiting time, wait. If it is **Stopped**, press play.
3. There is no red "Trade stopped" line. If there is, fix the reason and press **Resume**. **Paused** needs a stop and a new start; see [The search list](#search-list).
4. Open the search in the browser. Do new listings really appear? A rare item can stay away for hours.
5. The gear of the search: **Profit Filters** allow the currency and the price.
6. **Trade → Spend Limits**: no rule shows **REACHED**.
7. The currency is in the character's inventory, not only in the stash. The character has gold for trips and free space, and plays in the league of the search.
8. The browser, or the cookies, use the same account as the game.
9. Open **Trade Logs**. **In Demand**, **Teleport Fail** and **Buy Failed** mostly mean that other buyers were faster; that is normal for cheap and popular items. No entries at all mean that the search found nothing or is not connected.

<a name="trade-stopped"></a>

### Trading stopped by itself
<!-- kb: The red Trade stopped line: each reason, how to fix it, then Resume -->

A red line "Trade stopped" names the reason. Fix it, then press **Resume** beside it.

| Reason | What to do |
|---|---|
| "account restriction (character level below 25)" | Trade with a character of level 25 or higher |
| "Stash full" | Free up space, add tabs, or choose **Use any free tab** |
| "Stash dump keeps failing" | Check that the stash stands in the hideout, and that the tab names in **Target stash tabs** still exist |
| "Re-login failed" | Sign in to the game yourself |
| "Emergency disconnect" | AutoPot disconnected the character. Enter the game again. |
| "safety stop" | Read the last lines of **System Logs** for the reason |

A window "Wrong account" means that the browser or the cookies belong to another account than the game. Sign in to the trade site with the same account and start the searches again.

<a name="trade-errors"></a>

### Trade-site errors
<!-- kb: Session cookie, rate limit, lost connection, damaged link, HTTP 403 and 404 in POE1Fixer -->

| Message | What to do |
|---|---|
| "Session cookie required", "POESESSID is missing" | Press **Open Settings** and enter POESESSID. See [Trade cookies](POE1-Trade-Cookies). |
| "Your trade-site session is invalid or expired" | Sign in to the trade site again and copy a fresh POESESSID |
| "Wait: …s" under **State** (rate limit) | The trade site asks for a pause. Wait until the time runs out; the searches go on by themselves. Run fewer searches at once: the site allows about 20 live searches per account, and searches open in your browser count too. |
| "Connection failed after 5 attempts" | The session has probably ended. Sign in to the trade site again, copy a fresh POESESSID and press play. |
| "Could not add", "Not saved" | Paste the address of a search on the Path of Exile 1 trade site. Run the search there first: then the address holds `/trade/search/`, the league and a long code. A link of Path of Exile 2 does not fit. |
| "This link is incomplete or damaged" | Copy the whole address from the browser again and paste it with the pen button |
| "Too long" | Remove some filters on the trade site and copy the address again |
| HTTP 403 | Pass the site's browser check, then enter fresh cookies |
| HTTP 404 | The search or the league no longer exists. Make a new search. |
| "The trade site … could not be reached" | Check the site in the browser, then the firewall, antivirus and VPN |
| "Browser extension is not connected", "Trade Bridge extension outdated" | See [Trade Bridge help](POE1-Trade-Bridge#help) |
| "The TLS client library is missing" | The antivirus may have removed a file. Unpack POE1Fixer again. |

<a name="update-errors"></a>

### Update errors
<!-- kb: Messages of a failed POE1Fixer update and how to recover the program -->

| Message | What to do |
|---|---|
| "Could not reach the update server" | Check the connection and try again |
| "The download is corrupted" | Try again |
| "Not enough free disk space" | Free up space on the disk |
| "The update failed and the previous version was restored" | You can go on. Try later, or download the program from [poefixer.trade](https://poefixer.trade/download/latest?product=poe1). |
| "POE1Fixer.exe could not be restored" | Rename `POE1Fixer.exe.bak` to `POE1Fixer.exe` |

<a name="ask-for-help"></a>

### Ask for help
<!-- kb: What to send support about a POE1Fixer problem and what never to send -->

Support answers on [Discord](https://discord.gg/ysg64jfG62). Write:

- that you use POE1Fixer, and the version from the right end of the tab row;
- what you did, what you expected and what happened;
- the exact text of the message and the time of the problem.

For a purchase, open the entry in **Trade Logs** and send its result and its stages. For everything else open **System Logs**, press **Export** soon after the problem and send the file when support asks for it. **Buffer size** says how many lines are kept.

Never send your license key, passwords, sign-in codes, POESESSID or other cookies. Hide them in screenshots.

<a name="tradenode"></a>

## TradeNode for POE1
<!-- kb: Hosted trading for Path of Exile 1 without the program and with the computer off -->

TradeNode is a separate service with its own subscription. It runs your Path of Exile 1 account for you: no program, no game and no running computer are needed. You set it up in a web panel.

A POE1Fixer key does not include TradeNode, and TradeNode does not include POE1Fixer. See the [TradeNode guide](TradeNode).

[Back to contents](#contents) · [All languages](Home) · [Trade Bridge for POE1Fixer](POE1-Trade-Bridge) · [Trade cookies for POE1Fixer](POE1-Trade-Cookies)
