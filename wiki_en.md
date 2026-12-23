# POEFixer user guide

[All languages](Home) · [Trade Bridge](Trade-Bridge) · [Trade cookies](Trade-Cookies)

Choose what you want to do. You do not need to read the whole guide.

<a name="contents"></a>

| I want to… | Open |
|---|---|
| Set up POEFixer | [Quick start](#quick-start) |
| Find and buy items | [Trading](#trade) |
| Trade with the game closed | [Packages](#packages) |
| Trade in PoE 2 or PoE 1 with my computer off | [TradeNode](#tradenode) |
| Trade currency automatically | [Currency Exchange](#currency-exchange) |
| See maps, routes and rewards | [Maps and overlays](#maps) |
| Set up flasks or crafting | [Automation](#automation) |
| Add plugins for loot, prices and more | [Plugins](#plugins) |
| Change prices, language or alerts | [Settings](#settings) |
| Fix a problem | [Troubleshooting](#help) |

This guide is for Path of Exile 2; the hosted [TradeNode](#tradenode) service also runs Path of Exile 1 accounts. Some features require a particular license. The names in **bold** are buttons or sections to look for in the application.

<a name="quick-start"></a>

## Quick start

1. Open POEFixer and install an offered update. While one is available, the version at the right end of the tab row is an update button.
2. After you sign in, POEFixer downloads the game data it needs. The first start downloads it once; a strip above the tabs shows the progress ([Game data](#game-data)).
3. Open **Configuration → Settings** to choose the program language and adjust the interface size. POEFixer detects the game's language by itself ([Program and game language](#languages)).
4. For maps, health bars and other features shown in game, start PoE 2 and enter your character.
5. Press **Insert** to show or hide the POEFixer menu, unless you have changed that key.
6. Turn on the feature you need. Start with its default settings and adjust only what you want to change.

For trading, choose the setup that fits you:

| Setup | What needs to stay open? | Guide |
|---|---|---|
| Trading through the game window | POEFixer and the game | [Trading](#trade) |
| Packages | POEFixer; also the browser if using Trade Bridge | [Packages](#packages) |
| Hosted TradeNode (PoE 2 and PoE 1) | Nothing: the service keeps buying after you close the panel and turn off your computer | [TradeNode](#tradenode) |

Before starting automatic purchases, open **Hotkeys** and assign a key to stop trading. The trade stop key is not assigned by default.

<a name="trade"></a>
<a name="3-trade"></a>
<a name="2-trade"></a>
<a name="2-trade-cookies"></a>
<a name="1-login-trade-browser"></a>

## Trading

Trading has two settings in **Trade → Settings**:

- **Scan Method** decides how purchases are handled. Choose **Memory (User-Mode)** for trading with PoE 2 open, or **Packages (Packet Snipe)** for trading with the game closed.
- **Trade data source** connects to the trade website. **Browser extension** uses [Trade Bridge](Trade-Bridge). **Built-in (tls-client)** uses [trade cookies](Trade-Cookies).

The optional **Remote TLS agent** connects to the trade website through a separately configured agent. It is not the hosted TradeNode service.

### Start your first search

1. Set up [Trade Bridge](Trade-Bridge) or [trade cookies](Trade-Cookies).
2. Open the official [PoE 2 trade site](https://pathofexile2.com/trade) in your browser. Sign in to the account you will trade with.
3. Select the correct league. Set the item filters and a price you are willing to pay, then run the search.
4. Copy the full search address from the browser.
5. In POEFixer, open **Trade → Links** and click **+** above the searches. Paste the address, give the search a clear name and press **Track URL**.
6. Make sure your character has currency, enough gold and room for purchases.
7. Start that search with its play button. Check its status and **Trade Logs**.

Start with one narrow search. Add more after you have checked the first one.

![Trade → Links with a search group and its searches](https://i.imgur.com/Rpub8NK.png)

### Live Search or Manual Buy

- **Live Search** watches for newly listed items that match your search.
- **Manual Buy** buys from the results already available. Use the shopping cart beside a search, then choose an item count or **Buy ALL Listed**.

Both options can make purchases automatically once started. **Buy ALL Listed** can buy many items, so check the search and available currency first.

Stop a search with its stop button. Each group has its own start and stop buttons; see [Groups, order, export and import](#trade-groups). Stop live searches before using Manual Buy; let Manual Buy finish before starting live searches again.

Open a search's settings to adjust its [currency filters](#currency-filters) and buying options. Open its logs to see that search's results, or use the clipboard button above the searches for the combined history.

![Trade Logs with each purchase attempt and its result](https://i.imgur.com/pF9GILJ.png)

<a name="currency-filters"></a>

### Currency filters

A search's gear button opens **Search Configuration**. Its **Profit Filters** hold one row per currency:

1. Click **Add currency**, then pick the currency in the row's list. The list shows every currency the game prices items in, with its icon. A currency another row already uses is not offered.
2. Set **Min** and **Max**: the lowest and highest price in that currency you will pay. 0 means no limit.
3. Tick **Apply** to use the row. The × button removes the row.

While any row is ticked, the search buys only items priced in a ticked currency within that row's range. With no row ticked, it buys at any price. A search can have up to 8 currency rows.

![Search Configuration window with Profit Filters](https://i.imgur.com/FVWuORs.png)

<a name="trade-groups"></a>

### Groups, order, export and import

- Create a group with the folder-with-plus button above the searches. A new group is added at the end and keeps its place; a group with no searches stays until you delete it.
- Drag a search by the dotted grip before its name: drop it on another search to place it there, or on a group's header to move it into that group, also when the group is folded or empty. To take a search out of its group, drop it on the **Ungrouped** header at the end; if no search is ungrouped, a strip for this appears there while you drag. Drag a group by the grip before its header to change the order of the groups. The order is saved.
- A group's sliders button (**Group settings**) renames it, copies it to the clipboard with **Export group**, or removes it with **Delete group and its searches**: press that button twice; after the first press it shows how many searches will be deleted. Running searches in the group are stopped first. A name another group already has is refused. In the **Built-in (tls-client)** and **Remote TLS agent** setups, **Group settings** also holds the group's own **POESESSID**; see [Group POESESSID](Trade-Cookies#group-poesessid). With several Remote TLS agents, **Group settings** also picks the group's **Agent**; see [Several agents](Trade-Bridge#several-agents). In the **Built-in (tls-client)** setup, **Connect through** in **Group settings** picks an address of this PC for the group's live searches and listing fetches (useful with several network connections or a second IP); purchases always use the usual connection. If that address goes away, the group's searches stop and show **Address unavailable** instead of using another address.
- The export button above the searches (**Export all groups and searches**) copies every group and search to the clipboard. The import button (**Import searches**) opens a box: paste such text there (Ctrl+V or **Paste from clipboard**), check the preview of groups, searches to add and skipped entries, then press **Import**.
- Importing adds to what you have: a group with the same name gets the new searches, new groups go to the end, and searches you already have or addresses that are not PoE 2 trade searches are skipped. Imported searches are not started. POESESSID, running state and statistics are never part of the text. The TradeNode panel imports the same text, but only its pathofexile2.com addresses (older www.pathofexile.com ones are accepted too). The import box takes pasted text: to bring in a file saved by the TradeNode panel, open it in a text editor and copy its text.
- Right-click a search name and pick a group under **Move to group** to move it without dragging.

<a name="auto-stash"></a>

### Put purchases away automatically

Open the Auto-Stash settings in **Trade → Settings**.

1. Enable **Auto-Stash**.
2. Choose **Deposit into**: your own stash or the guild stash.
3. Add the destination tab names in the order you want them used.
4. Choose how full the inventory should be before items are deposited.
5. Mark inventory cells that must be kept. Items in protected cells are not deposited.
6. If you want currency refilled, choose **Refill currency from**, add its source tabs and set the currency cells.
7. Choose what happens when the destination tabs are full: stop, or use another suitable tab.

Deposit and refill can use different stashes. Each stash has its own tab list. These choices also work in Packages.

The rightmost four inventory columns are reserved for new purchases. You can protect up to 40 cells on the left. The fullness percentage applies to the space left for purchases.

![Trade → Settings with Auto-Stash, protected inventory cells and currency refill](https://i.imgur.com/GdIktzq.png)

For trading through the game window, keep the chosen stash accessible in your hideout. If using the guild stash, place it there too. If a deposit stops, check the tab names, free space and access to that stash.

<a name="spend-limit"></a>
<a name="4-spend-limit"></a>

### Limit spending

Open **Trade → Spend Limit**.

Create a rule, choose the currency and limit, and apply it to the searches you want to control. Check the rule's current total before starting. Use its reset control only when you want to start counting again.

A purchase already in progress may finish before a search pauses at its limit. Set each search's price filter as well and leave room for that purchase.

[Back to contents](#contents)

<a name="currency-exchange"></a>

### Trade on the Currency Exchange

Open **Trade → Currency Exchange**. POEFixer places buy and sell orders on the in-game Currency Exchange by itself, between purchases or on its own, collects what finished and puts it in the stash.

Currency Exchange works in Memory and in Packages. In Memory it clicks the real exchange window, so it waits until the character stands in a hideout, the game is the active window and you have not touched the mouse or keyboard for 10 seconds, and it steps aside for any purchase; the page says what it is waiting for. A Standard key sees the page locked while Packages is selected. The character must be in a hideout with a Currency Exchange NPC.

1. Open **Rules** and press **Add rule**. Choose **Sell**, **Buy** or **Flip**, the item, what you trade it for and the amount.
2. Set the price: an **Exact price**, or a **Percent of market**. A Flip buys first and then sells what it received, with the spread you set.
3. Optional: limit the amount per day, and under **When** add time windows with their days and hours. A window can have its own price.
4. The line under the editor shows the order the rule will place, or what is wrong with it. Press **Save**.
5. With **Start together with trade** on, the exchange runs whenever trade runs, as long as a rule is on. Press **Start without trade** to run it alone.

**Options** holds the market check (every 5 minutes by default), the gold reserve and daily gold limit, reserved order slots, collecting and the list of stash tabs. Orders never take gold below your reserve or the trade minimum plus 50,000. A full stash tab gives a notification and the next tab takes over. With little free room the exchange collects in several trips and leaves protected cells alone.

**Orders** shows every order with its fill and a Close or Collect button. Closing an order forfeits its gold fee. **Schedule** shows the week at a glance, and **History** shows what happened with today's and the week's totals. To choose which exchange events notify you, open **Configuration → Notifications**.

[Back to contents](#contents)

<a name="packages"></a>

## Packages: trade with the game closed

Packages signs your character in from POEFixer. You can close the game, but **POEFixer must keep running**. If you use Trade Bridge, keep the browser open too.

### Sign in

1. Stop active searches and open **Trade → Settings**.
2. Select **Packages (Packet Snipe)** as the scan method.
3. Enter **Account email** and **Password**. Use the game account that matches your trade-site sign-in.
4. Choose **Remember on this machine** if you want the details remembered for later use.
5. Press **Sign in**. If asked, enter the emailed code and press **Submit**.
6. Choose your character with **Enter** if the character list appears.
7. Wait for **character online - ready to trade**, then start one search in **Trade → Links**.

Your trade website connection is still needed. Signing in to Packages does not replace [Trade Bridge](Trade-Bridge) or [trade cookies](Trade-Cookies).

Only one game session can use the account at a time. Before playing that account in the normal game client, stop trading and **Disconnect** Packages.

### Keep trading running

- **Auto Reconnect** can sign in again after a lost connection. An email-code or character prompt still needs your attention.
- **Refresh the hideout instance (after sign-in and hourly)** (under **Auto Reconnect**, on by default): after every sign-in the character moves once into a new instance of its own hideout before anything is bought, so purchases start from a game server near the sign-in gateway. Then, once an hour while the character waits in its own hideout, it moves into a new copy of the hideout again, until the copy is on a different game server (at most 10 tries). The hourly refresh waits for a quiet moment and never sends the character home for it. Live searches pause and purchases wait a few seconds meanwhile. A character that signs in outside its hideout stays where it is.
- **Minimum gold** stops and disconnects Packet Trade when gold is too low. Refill the character's gold before signing in again.
- **Waiting for gold balance** means POEFixer is waiting for the current balance. Let it finish; it does not mean the gold is zero.
- **Auto-Stash** and currency refill work without the game window. Set them up as described [above](#auto-stash).
- With **Auto-Stash** off, Packet Trade stops when the inventory has no room for the item being bought. That item is not bought and no currency is spent on it. POEFixer shows the desktop notification **No room for the item: trading stopped**; if the **Trading stopped** event is on, Discord or Telegram tell you too. Free up inventory space in game (or turn on **Auto-Stash**), then press **Resume** in **Trade → Links**.
- If a seller's area is not supported yet, that purchase may be skipped. Check the item's log and try other listings.

Being online shows that the character is connected. The purchase log shows whether an item was actually bought.

<a name="tradenode"></a>

## TradeNode: trade with your computer off

TradeNode keeps buying for you on our servers, for Path of Exile 2 and Path of Exile 1 (called **POE2** and **POE1** in the panel and below). On both games, purchases from distant sellers are made through a regional server near the seller where one is available, so they are very fast ([how it works](#tradenode-regional)). You manage everything in the web panel, from any web browser. There is nothing to install and no game client to run: once your searches are started, you can close the panel and turn off your computer. Your desktop POEFixer does not need to be running either.

<a name="tradenode-features"></a>

### What TradeNode does

- Signs your game account in on our servers and keeps the character online.
- Watches your live searches from the official trade site and tries to buy each new listing as soon as it appears: the character travels to the seller and buys the item by itself.
- Buys from distant sellers through a regional server close to them, where one is available, so the purchase reaches the seller much sooner ([how it works](#tradenode-regional)).
- Keeps up to 180 searches per game account, in up to 100 named groups; 20 searches run at once on each IP address and with each POESESSID, and more with [additional IPs](#tradenode-ips) you buy and group POESESSIDs. A group can use its own POESESSID, and a search can have a currency filter.
- Puts purchases away with **Auto-stash**: it deposits them into the stash tabs you name, in your own stash or the guild stash, keeps the backpack cells you protect and refills currency into them.
- Can use **Force Teleport** to reach the seller even when another buyer is already buying the item.
- Works with the optional services you buy in **Billing** (personal helpers, Super Helper slots and additional IPs) on both games.
- Stops trading when the gold falls below your **Minimum gold**.
- Records every purchase attempt in **Trade Logs**, with the item, price, seller, result and the time of each stage, kept for 15 days.
- Sums up your purchases of the selected game over the last 15 days in **Purchase statistics** on the **Overview**: totals, where you buy, what your purchases went through, your personal helpers and Super Helper slots, what you spent and your activity by day.
- Tells you about purchases, failed purchases, sign-in prompts, scheduled sign-ins that failed and stops in Discord, Telegram or a pop-up on the panel.
- Signs the account back in by itself after a dropped session, when its password is saved.
- Lets your saved accounts of a game take turns by themselves at the daily times you set ([Schedule](#tradenode-schedule)).

![TradeNode Purchase statistics with totals and purchases by seller city](https://i.imgur.com/Ur6KgT3.png)

Each game has its own subscription, and you can save up to 10 game accounts for each game ([subscriptions](#tradenode-subscriptions)). One subscription runs one game account at a time, of either game; with a subscription for each game, one POE2 and one POE1 account run at the same time.

Where the two games differ:

| Feature | POE2 | POE1 |
|---|---|---|
| **Game realm** | Every realm the panel lists; **Texas (US)** is marked **Best** | **Texas (US)** |
| Listing bought items in your shop | Yes | No |
| **Show stash** viewer | Yes | No |
| **Currency Exchange** section | Yes | No |

<a name="tradenode-regional"></a>

### Very fast purchases from distant sellers

Purchase speed is TradeNode's first priority. Currency Exchange orders and **Show stash** requests run in the gaps between purchases, and a purchase goes first.

Buying an item is a short exchange with the game server that hosts the seller's hideout: the travel request, loading the hideout, opening the seller's window and the buy. Each step waits for that game server to answer. When the seller plays on a game server on another continent, every step takes longer, and a buyer closer to that server can get there first.

TradeNode handles this for you, on both games. Besides your account's own server, TradeNode runs regional servers in other parts of the world. When the seller's game server is far away and a regional server near it is free, TradeNode makes the purchase from there, close to the seller, so it usually reaches the seller much sooner. You press nothing and choose nothing, and it is included in your subscription.

- Each shared regional server makes several purchases at the same moment, in each game. When all its places are busy, or no regional server is near the seller, the purchase is made the usual way, from your account's own server.
- A seller close to your account's own server is bought from directly. A purchase from a game server TradeNode has not seen before may be made directly the first time; TradeNode learns that server, and later purchases from it can use a regional server.
- An interrupted regional purchase whose outcome is uncertain is not repeated automatically, so the same item is not bought twice by accident.
- When the account signs in inside its hideout, the character usually first moves into a new copy of that hideout in the game realm it signed in to, so purchases start from a game server near that realm.

For the fastest purchases:

- Keep the **Game realm** at **Texas (US)**, marked **Best**. The panel asks you to confirm a realm outside the USA, because purchase speed decreases significantly there.

To see how a purchase went, open **Trade Logs**. Each row shows the seller's city with its flag, or a dash when it is not known. Under it is what the purchase went through: **Helper** (a shared regional server), **Your helper**, **Your helper slot** (your Super Helper slot) or **Node** (the server your account runs on), with that server's city and flag when they are known. A dash there means the attempt ended before a place of purchase was chosen. Each row shows the total time; open a row to see the time of every stage under **Purchase cycle**. Each search also shows its average purchase time. To add the helper's city and the seller's city to purchase messages, tick **Helper region** and **Purchase region** under **Notifications → Message contents**.

**Billing** starts with **Optional services**, followed by **Subscription**, **Balance**, **Licence keys**, **Billing history** and **Orders**. **Trade** reminds you that you can buy more helpers there, and its **?** explains what helpers do. **Optional services** offers these services for POE2 and POE1 accounts on the tabs **Main Node**, **Service 1**, **Service 2** and **Super Helpers**, and lists the locations currently offered:

- **Service 1** and **Service 2**: a **Personal helper** in a city you choose; these two tabs sell nothing else. It follows your accounts' actual placements and may help with distant sellers; in its city your purchases go through it instead of the shared regional servers, in both games, while it is switched on. Performance varies and does not guarantee a purchase. Its 30-day term starts when it is ready. To replace a helper, buy a new one in the same city with **Replace my helper**: the new helper is set up and checked first, and only then is the old one removed. You pay the full price of the new helper, nothing is refunded for the time left on the old one, and if the new helper cannot be set up, the old one stays.
- **Super Helpers** (marked **Best speed**): a paid slot on a fast shared helper in a city, in addition to the regional servers in your subscription, while slots are on sale. It serves your POE2 and POE1 accounts alike, starts when paid and lasts 30 days. When the shared helper is busy, purchases go the usual way.
- **Main Node**: additional IPs on the shared server. Each additional IP is yours alone and lets 20 more searches run at the same time in a search group that also has its own POESESSID ([Additional IPs](#tradenode-ips)).

**Helpers**, in the panel menu, shows the personal helpers and Super Helper slots you hold and their setup status. They serve your POE2 and POE1 accounts alike, beside the shared regional servers included in the subscription. An additional IP serves the game you set for it.

Each personal helper and each Super Helper slot has a switch there: **Use this helper for my purchases** (**Use this slot for my purchases** on a slot). Untick it to stop using that helper for a while: your purchases in its city are then made the way they are without it, through a shared regional server where there is one, and its paid time keeps running. Tick it again at any time; a change takes about a minute. To compare, open **Trade Logs**: a purchase made through your helper reads **Your helper**, a purchase made through a shared regional server reads **Helper**, and each row shows its time.

<a name="tradenode-easy"></a>

### Easy to use

- **Nothing to install.** Open the panel in any web browser. TradeNode keeps buying with your computer off.
- **Guided sign-in.** When the game emails a code, the panel asks for it; when the game asks for a character, the panel lists your characters to pick from.
- **Placed for you.** TradeNode chooses the server your account runs on; the account card shows its region.
- **Saves by itself.** Trade, Auto-stash and (POE2) Currency Exchange settings save automatically, and Auto-stash changes apply without stopping and starting the account. Only adding, removing and clearing wait for your press.
- **Live panel.** Account states, search states and counters update as things happen, each with a short reason. **Recent activity** in **Game accounts** lists what happened, with **Session**, **Trade** and **System** tabs.
- **Bring your searches.** **Import searches** takes the text that POEFixer's **Export all groups and searches** copies (POE2 searches), or a file exported from the panel.
- **Signs itself back in.** With the password saved, the account signs itself back in after a dropped session; **Automatic re-sign-in** on the account card sets how many attempts it makes and how long it waits between them.
- **Notifications.** Discord, Telegram or a pop-up on the panel, with the message lines you choose and a **Purchase summary** every few hours.
- **See what changed.** **Changelog**, the last item of the panel menu, lists what changed in the service. TradeNode updates are also posted in the changelog channel of our Discord server.
- **Play yourself when you want.** Press **Stop & release** to take the game account; your live searches wait as **Paused**. Press **Start** when you are done: if TradeNode has the account back in the game within 10 minutes, they carry on; otherwise they are switched off and you start them again.
- **Both games.** With a subscription for each game, a POE2 and a POE1 account run at the same time. With one subscription, press **Stop & release**, choose the other game under **TradeNode game** and press **Start**; the subscription switches over by itself.

### Set up an account

1. In the panel, open **Billing**. Under **Subscription**, press **Buy 30 days for POE2** or **Buy 30 days for POE1** in the row of your game, or redeem a voucher under **Redeem a voucher** ([how](#tradenode-subscriptions)). If you have topped up your **Balance** and it covers the price, you can press **Pay … from balance** in that row instead.
2. On the **Overview**, under **TradeNode game**, press **POE2** or **POE1**. The badge next to the page title shows the selected game; **Game accounts** and **Trade** then show that game's account.
3. Open **Game accounts**. Under **Add a game account**, enter a **Name**, the **Game account email** and the **Game account password**.
4. Choose the **Game realm**, the game's login gateway; the server your account runs on is assigned for you. For POE2, **Texas (US)** is marked **Best**; a realm outside the USA asks you to confirm, because purchase speed decreases significantly there. For POE1 the only realm is **Texas (US)**.
5. Below **Add account**, leave **Save this password so the account can sign itself back in** ticked. Without it, you type the password at every **Start** and whenever the account is signed out (after a restart on our side, a crash or a lost session).
6. Press **Add account**. Nothing starts until you press **Start**.
7. Press **Start**. If the account shows **Code needed**, enter the emailed code in **Sign-in code** and press **Send the code**. If it shows **Character needed**, press the character to play. If it shows **Password needed**, enter the password and press **Sign in**. Wait for **Online**.
8. Open **Trade**. The account's panel opens by itself; if it is folded, click the account's name. Paste that account's **POESESSID** into its field in the header, then click outside it to save. See [how to copy it](Trade-Cookies#copy).
9. On POE2, read the setup checklist on the **Overview** before you add searches. On POE1, check that each search is narrow and that the game account is not trading anywhere else.
10. Press the magnifier-with-plus button (**Add a search**) and paste a live search address from the correct league: a PoE 2 trade search for a POE2 account, a PoE 1 trade search for a POE1 account. Long addresses of searches with many filters are accepted; if the panel says one is too long, remove some filters on the trade site and paste the new address. Start with one search, then open **Trade Logs** with the document button (**Trade log of this account**).

TradeNode has no spending cap: set narrow currency and price filters on the trade site.

**Start** stays greyed out while the subscription is not active, and the card says why. To pick another character later, press **Choose a different character next time** on the running account; the next start asks again.

<a name="tradenode-subscriptions"></a>

### Subscriptions for POE2 and POE1

Each game has its own subscription. In **Billing**, the **Subscription** card has a row for **POE2** and a row for **POE1**, each with its own end date, **Buy 30 days for …** or **Renew … for 30 days**, **Pay … from balance** and **Renew … automatically from my balance**.

- With a subscription for each game, one POE2 and one POE1 game account run at the same time.
- One subscription serves either game, one at a time. Starting an account of the other game, after the running one has stopped, switches the subscription to that game (see Switch between POE2 and POE1 below); **Billing** then shows it in that game's row.

One subscription gives you one place on our server, for either game. A second subscription, for the other game, lets both games run at the same time: it takes no second place and comes with an IP address of its own ([Additional IPs](#tradenode-ips)). When every place on the server is taken, a new customer can still start a subscription, at a higher price for its first 30 days; renewing it afterwards costs the usual price. Voucher keys bought while every place is taken cost that higher price too, and each of them can start a new subscription. A key bought at the usual price can extend a running subscription, but cannot start a new one while every place is taken: a refused key is not used, so you can keep it and redeem it later. While you hold a subscription, you can always renew it at the usual price, and you can add the second one while an IP address is free for it. **Billing** shows the price before you pay, and says so when a subscription cannot be started.

To redeem a voucher key:

1. Paste the key into **Voucher key** under **Redeem a voucher** and press **Redeem voucher**.
2. Under **Which game is this voucher for?**, press the button of the game. Each button says what it does, for example **Extend POE2 until …** or **Activate POE1**. Nothing else is asked; **Cancel** takes you back to the key.

A pending subscription credit (**Apply (+30 days)**) asks for its game the same way.

To extend, press **Renew POE2 for 30 days** or **Renew POE1 for 30 days** in that game's row, or redeem a voucher for that game: each adds 30 days, also after the subscription has expired. Tick **Renew POE2 automatically from my balance** (or the same switch in the POE1 row) to renew that subscription from your balance 24 hours before it ends; a subscription that has already ended is renewed only by hand.

If support freezes a subscription, its row in **Billing** and the game account show that it is frozen by support. While it is frozen, the game account stays stopped and cannot be started. Your remaining days are kept and count again once support unfreezes it. You can still renew a frozen subscription; the 30 days are added to the days kept.

### Switch between POE2 and POE1

With a subscription for each game there is nothing to switch: each game's account runs on its own. One subscription runs one game account at a time; to move it to the other game:

1. Press **Stop & release** on the running account and wait until it shows **Stopped**.
2. On the **Overview**, choose the other game under **TradeNode game**. The panel reloads for that game.
3. Open **Game accounts** and press **Start** on an account of that game; if it has none yet, add one first as in Set up an account above. The subscription switches to that game by itself. If the panel says your other game account is finishing its last work, press **Start** again a few seconds later.

<a name="tradenode-accounts"></a>

### Several game accounts

You can save up to 10 game accounts for each game. One account of a game runs at a time.

- To add another account, fill in **Add a game account** in **Game accounts** again; the card stays while you can add more and says how many are saved.
- With two or more accounts, **Game accounts** shows them as tiles; press one to open its card. **Runs now** marks the one that runs.
- To run another account of the same game, press **Stop & release** on the running one, wait until it shows **Stopped**, then press **Start** on the other, or let the [Schedule](#tradenode-schedule) do it.
- Sign each new account in once by hand: press **Start** and enter the code the game emails to it. Only then can a schedule sign it in on its own.
- To replace an account, press **Stop & release** on it, then **Delete** it. An account you add after a deletion starts with a copy of the deleted one's settings and its live searches, switched off: check their league, remove the ones you no longer want, then start the ones you keep.

<a name="tradenode-schedule"></a>

### Schedule: accounts take turns by themselves

The **Schedule** card in **Game accounts** signs your accounts of the selected game in and stops them by themselves at the times you set, every day. Times are in your browser's time zone, which the card names.

1. Choose the **Mode**: **Off** (nothing is started or stopped for you), **Manual** or **Auto**.
2. In **Manual**, each account has its own windows: press **Add a window** and choose **From** and **To**. A window lasts at least 30 minutes, an account holds up to 6, and a window may pass midnight (it then ends the next day). Times another account's window holds are shown as taken. The rest of the day is free time, when nothing is started.
3. In **Auto**, the day is split evenly between the accounts, in their order, from 00:00. Change the order with the arrows; untick **Takes part** to leave an account out.
4. Press **Save schedule**. A saved change takes effect within a minute.

How it runs:

- When a window begins, the service stops the account whose window ended, then starts the window's account.
- With one subscription, your POE1 and POE2 windows cannot overlap, and an **Auto** schedule takes the whole day. With a subscription for each game they may overlap.
- If an account cannot sign in at its time, you are notified (**Scheduled sign-in failed** in **Notifications**), nothing else starts in that window, and the next account starts at its own time. If the game asks for the emailed code, a character or the password, you are notified too; answer on the account's card before its window ends.
- A **Stop & release** you press holds until the next window starts. While a window runs, another account of this game cannot be started by hand; an account you start by hand in free time runs until the next window.
- A schedule signs in only an account marked **Ready**. For an account marked **Sign in once first**, save its password, press **Start** by hand, enter the emailed code, choose its character, wait for **Online** and stop it; the card lists the steps left.

### Searches and groups

Settings save automatically. Press the folder-with-plus button (**Add a group**) to organize searches. Each game account keeps up to 180 searches in up to 100 groups, and 20 searches run at once on each IP address and with each POESESSID; the **▶ n/20** counter in a group's header shows how many searches run on its IP address, and adds **POESESSID n/20** when the group's POESESSID runs more.

The pencil (**Edit this search**) holds **Enable currency filter**, the address, a **Description** only you see, the **Group**, and whether to notify you about this search's purchases. The currency filter takes up to 8 currencies, each with **Min** and **Max**; tick **Apply** to use a row. A listing priced in a currency without a ticked row is not bought; 0 means no limit, and prices include both bounds. The currency filter is an extra filter, not a replacement for the trade site's own filters: set your currency and price limits on the trade site first. When you turn it on, the panel warns that it still receives and fetches the search's offers, so too many offers can trigger rate limits; press **I understand** to go on.

Drag a search or a group by its grip to reorder it, or drop a search on another group's header to move it there; a focused grip also moves with the Up and Down arrow keys. Drop a search on **Ungrouped** to take it out of its group; if no search is ungrouped, a strip for this appears at the end while you drag. The order is saved. A group's gear (**Group settings**) holds its name, its own POESESSID (**POESESSID for this group**: the group's live searches and listing fetches use it; up to 10 groups; without an account POESESSID, only groups with their own can run), **Export group** and **Delete group and its searches**; the delete asks once more, says how many searches go and that running ones stop, and **Keep it** cancels. A grey key in a group's header marks its own POESESSID; a red key means the trade site refused it: that group's searches were stopped, so paste a fresh one and start the group again. See [Group POESESSID](Trade-Cookies#group-poesessid). **Export group** and the download button (**Export all groups and searches**) save a file you can import on any account, or whose text you can paste into POEFixer's import; the upload button (**Import searches**) adds searches from such a file or from pasted text. Searches the account already has and addresses of the other game are skipped, imported searches are stopped, and an import that would go over 180 searches or 100 groups is refused. POESESSID is never part of the export.

The buttons in **Trade** are icons; hover over one to see its name. The play button beside the account or a group (**Start every search of this account** / **Start every search in this group**) starts all searches in it; while any of them runs, it becomes a stop button that stops them. Each search row has play/stop, a pencil (**Edit this search**), a document (**Log for this search**) and a trash can (**Remove this search**). A group's gear opens its settings. The trash can for counters (**Clear these totals** / **Clear this search’s counters**) resets them; press it twice to confirm.

On both games:

- **More running searches.** Give the group an [additional IP](#tradenode-ips) under **Group IP** in **Group settings** (**Auto** assigns an available one), and its own POESESSID: the account's POESESSID runs at most 20 searches for Ungrouped and every group without its own, whatever IP they use.
- **Force Teleport**, in the account's trade settings, asks the game to take the character to the seller even when another buyer is already buying the item.

POE2 only:

- **Shop listing.** **List the bought item in my shop** (in **Edit this search**) or **Shop listing for this group** (in **Group settings**) lists what is bought at your price, in the shop tabs you name (up to 10): after the purchase the character goes home, opens Ange's shop and lists the item. Ange must be in your hideout. If every shop tab is full or listing fails, the item goes to your stash.
- Tick **Show stash** in the account header to open a window with your **Stash**, **Guild** and **Sale** tabs; choose a tab to see what is in it while the character is idle in its hideout.

<a name="tradenode-ips"></a>

### Additional IPs

Every subscription has its own IP, used by no other customer: your running account's searches use it, 20 at once. No IP is shared out for free: a search group gets an IP of its own only from an additional IP you buy.

1. Open **Game accounts**, and under **Additional IPs** press **Buy an IP**; it is paid from your balance. With a subscription for each game, press **Buy an IP for POE2** or **Buy an IP for POE1**: the IP belongs to that game. It is usually ready within minutes, and its term starts then. **Billing** sells the same IPs on the **Main Node** tab of **Optional services**.
2. A search group whose **Group IP** (in **Group settings**) is **Auto** takes it by itself once it is ready; to give it to a particular group, choose it there (**IP 1**, **IP 2** …). Give that group its own POESESSID as well: 20 searches run at once with each POESESSID. **Free IPs** in the account header shows how many IPs a group can still take.

In the list of your IPs, **Game** sets which game an IP serves; you can change it at any time:

- **POE2** or **POE1**: all 20 searches of the IP serve that game.
- **Split**: enter how many searches serve each game (1 to 19 each, 20 together at most), then press **Save**. Before you save, the panel says which searches a change stops.
- With one subscription, every additional IP serves the game the subscription is switched to; the game set here applies once you have a subscription for each game.

**Auto-renew** pays the next term from your balance 24 hours before the IP ends; **Renew** pays one more term now. An expired IP keeps working for a short grace period. **Cancel** removes it at once and refunds nothing. An additional IP works on the **Main Node**, the shared server.

### Auto-stash and gold

Set these up in the account's **Auto-stash** block in **Trade**, from top to bottom:

1. Tick **Deposit the backpack into the stash after buying**.
2. Set **Deposit when the backpack is over**.
3. Under **Protected inventory slots**, press a cell to protect it and the cells before it. Up to 48 cells can be protected; twelve cells at the lower right stay free for purchased items. Right-click a protected cell to pin a currency and its top-up amount: yellow means it waits for that currency, green confirms it is in that cell. On a phone or tablet, hold a finger on the protected cell instead of right-clicking.
4. Set **Minimum gold**: trading stops below this amount. The block also shows the account's gold.
5. If you pinned a currency, name the tabs it is refilled from in **Refill currency from these tabs**.
6. Name the tabs to deposit into in **Deposit into these stash tabs**.
7. Choose **When the target tabs are full**: **Stop and tell me** or **Use any tab with room**.

On both games you choose, under **Deposit into** and **Refill protected cells from**, **Your own stash** or **The guild stash**, and name the tabs to use. On POE1, currency is refilled from a guild Currency tab your guild rank may take from; if the guild stash cannot be used (no guild, or your rank may not add or take), trading stops with a message saying why, and nothing goes to your own stash instead. On both games the character goes home after every purchase. On POE1, name at least one tab to deposit into (or choose **Use any tab with room**) and, before you pin a currency, the tabs it is refilled from. Changes apply without stopping and starting the account (**When changes apply**).

Keep enough currency and gold available for the searches you enable. With **Auto-stash** off, trading stops when the backpack has no room for the item being bought; make room in game, then press **Resume**, or turn **Auto-stash** on (saving the change resumes trading). Other stash stops also show a banner with what to do and a **Resume** button.

### Play the account yourself

You can close the panel after setup. To use the same account in the game yourself, select **Stop & release** first. Your live searches then stay connected and show **Paused**; they carry on at once when you press **Start** and the service has the account back in the game. The same happens while the service signs the account back in by itself after its game session dropped. If the service does not have the account back in the game within 10 minutes, the searches are switched off and you get a **Searches stopped** notice; start them again yourself. With a [schedule](#tradenode-schedule) on, your **Stop & release** holds until the next window starts.

If the panel says the account is waiting for placement or is not ready, follow its message or contact support. The trading server is assigned for you.

<a name="maps"></a>

## Maps and overlays

These features are used with PoE 2 running. Enable only the information you want to see.

<a name="radar"></a>
<a name="7-radar-poe-2"></a>

### Map overlay: find things on the map

1. Open **Radar** and enable it.
2. Choose the monsters, chests, exits and other objects you want shown.
3. Adjust icon size, labels and colors.
4. Use **Objects** to find an object or add a route to it.

![Map overlay in game with routes, the walkable area and objects](https://i.imgur.com/fts7rV9.jpeg)

You can show walkable paths and save object filters. Add a room target from the map when you want a route to a room rather than a single object.

![Radar → Objects with path, point-of-interest and object filter settings](https://i.imgur.com/StyMbBp.png)

Under **Icon Management → League mechanics**, choose what the radar marks on endgame maps: Supplies, Ritual, Breach, Monolith and Waygate. The gear of a row opens its settings: whether it is shown, the path to it and the path color. An opened Supplies chest and a closed Breach leave the map. A finished Ritual, Monolith or Waygate keeps an inactive icon and loses its path.

Some monsters hide underground until you come near. The radar shows their icons too. To see a monster type only after it comes out, open the gear of that type in **Icon Management → Base Icons** and clear **Show monsters hidden underground**. The icon size of the type still applies: 0 hides it.

Under **Azmeri Wisps**, choose the wisp markers you need. The Wildwood options can show remaining light, fuel wisps, light bombs and routes to the helpers. To move the light display, open the POEFixer menu and drag it. Its gear button can also lock it or take it out of the game ([Arrange information windows](#info-windows)).

<a name="expedition"></a>

### Expedition: plan explosives and compare rewards

Open **Radar → Grand Expedition**.

- **Planner settings** lets you choose priorities and things to avoid. Read the suggested route before placing explosives.
- **Rewards** lists discovered rewards and their estimated value. Choose the current encounter or all discovered rewards.
- A separate reward window is optional. Use it if you want the list beside the game instead of inside the menu.

![Expedition planner in game with numbered explosives and the rune overlay](https://i.imgur.com/lpN8hA7.jpeg)

The reward total uses one chosen or best available reward per monolith, not every possible choice added together. An unknown price is not a zero-value reward. Previously seen entries may remain listed when you move away.

On normal maps, **Target radius on normal maps** controls how far the planner looks for targets. Increase it if your own targets are missing; reduce it if the route includes a nearby expedition. It does not change Grand Expeditions.

**Rune weights** set what each rune is worth on the Remnant that adds it. **Transfer weights** set what a glowing rune is worth on every later Remnant the chain carries it to. Give a rune a high transfer weight and the planner puts its Remnant early in the chain, so the rune strengthens every Remnant after it. A rune without a transfer weight of its own follows its rune weight, and its slider is dimmed; right-click a slider to make it follow again.

![Radar → Grand Expedition → Planner settings](https://i.imgur.com/QV1C1lX.png)

**Waiting for expedition charge count** means the planner is waiting for game information. Wait until the encounter is ready before using the route.

An explosive placed on the marked point does not start a new calculation: the route moves on to the next point. The route is calculated again when you place an explosive away from it or undo a placement (it is hidden until the new route is ready), and when new targets come into view as you walk. In that case the rune window shows **plan outdated**, then **computing route...**, and the old route stays on screen until the new one replaces it.

<a name="atlas"></a>
<a name="11-atlas"></a>

### Atlas: choose your next map

Turn on **Atlas overlay**, then open the World atlas at the map device. The overlay also works inside a map while the Grand Mirror of Delirium chooses a map.

![Atlas overlay on the World atlas](https://i.imgur.com/6yS0rVn.jpeg)

On **Search**, type a map name, a content such as Breach, or a modifier; separate several with commas. Every match gets a line from the screen centre, and matches off the screen are pinned to its edge.

- Choose **Route through maps** to see the path through the revealed atlas. The number beside the target shows how many maps you must complete before it becomes available.
- **Distance limit** ignores matches in far regions.
- Put a term in quotes to find only that exact name, letter case included: `"Headhunter"` finds the Player Hideout reward Headhunter but not the modifier Headhunters. Without quotes, any part of a name matches in any letter case.
- **Also search map properties** finds content and modifiers, for example the English query `All Verisium Remnants` or `Area contains +3 Verisium Remnants`. It also finds a Player Hideout by its reward, for example `Divine Orb`, in the game's language or in English; the reward is shown as a label above that hideout's card, and its tooltip names the English reward when the game writes it in another language. It also finds a Recruitment Outpost by the troops it offers, for example `Spined Necromancer`, in the game's language or in English. The troops are shown as a label above the outpost's card; while they are ready to recruit, the label starts with their number, for example `27x Subdued Behemoth`, and Veteran or Elite troops show their rank after the name. Until an outpost can be entered, the game does not say how many troops it has, and the label shows no number. An outpost where the game shows 0 troops is not found by them, and its label starts with `0x`: its troops were all recruited, or a tower with a unique tablet opened the maps around it.
- The boxes under it choose what is searched: **Player Hideout rewards**, **Outpost recruits**, **Content and modifiers**, **Island rumours** and **Biomes**. Switch off **Map names** to find maps only by their properties. While **Outpost recruits** is on, a word of a troop's name, for example `Karui`, finds the outposts that offer those troops, but no army battle maps and no maps by their biome. Type more of the name to find those, for example `Karui castle`.
- Keep frequent searches under **Saved searches** and switch each on or off. Each draws in its own colour and can have **Own display settings**. The order is the priority: a map that several searches find takes the colour and line settings of the highest one, and the search box always comes first. Drag a search by the handle at the left of its row to move it.

![Atlas overlay Search tab](https://i.imgur.com/mArESoU.png)

On **Display**, the **Preview** shows your map cards as they look in game. Set **Overall size**, the card colours, **Hide completed maps** and **Hide maps you cannot enter yet**. **Fog of War view** shows the maps still in the fog within the screen, with their connections. **Availability lines** colour each connection by whether the map can be entered now. The game marks an outpost completed once you recruit its troops, so **Hide completed maps** hides it too.

![Atlas overlay Display tab with the Preview of map cards](https://i.imgur.com/0ZhoXMe.png)

On **Icons and biomes**, choose where content icons appear and which content types show (the **Recruitment Outpost troops** label is one of them); hover an icon on the atlas for its description. Biome borders colour each card by its map's biome.

![Atlas overlay Icons and biomes tab](https://i.imgur.com/zfNvUlu.png)

On **Highlights**, hover an Uncharted Waters ship to highlight the maps its charting opens. Hold **Ctrl**, or your **Pin key**, to keep the highlight while you move the mouse. While the Grand Mirror chooses a map, every valid target glows. The island-rumours table appears on hover; Ctrl+Alt moves it and pins it. A rumour reads as the game writes it in your game language (an English game shows the overlay's own English line), its activity in the program's language; the search finds both, and the English words too.

![Uncharted Waters ship highlight pinned with Ctrl, with the island-rumours table](https://i.imgur.com/kFXvcf0.png)

On **Map groups**, the cards of a group's maps take its colours. A group's names match not only map names but also a Player Hideout's reward, a Recruitment Outpost's troops, and a map's content, modifiers and island rumour. On the atlas, Ctrl + left click a map card to put the map in a group or a saved search. **Use as saved search** turns a group into a saved search.

If every card sits off its map icon by the same amount, shift the overlay on **Advanced**.

If the overlay shows nothing on your atlas, press **Atlas report** at the top of the tab and open the Atlas at the map device; press **The Atlas is open now** if the report does not start by itself. A text file is saved in the `Logs\Atlas` folder, and **Open folder** shows it. Send that file to support. It describes the program, the game and your Atlas settings and holds no license key, account or character data.

<a name="health-bars"></a>
<a name="10-healthbars"></a>

### HealthBars: make health easier to see

Turn on **Show health bars**. The **Preview** at the top draws every group exactly as it looks in game; click a sample bar to edit its group.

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

Set up one action at a time and check it in game before adding more.

<a name="auto-pot"></a>
<a name="6-autopot-poe-2"></a>

### AutoPot: use a key when a vital is low

1. Open **AutoPot** and turn on **Enable AutoPot**.
2. Enable the vital you want to monitor: **Life**, **Mana**, **Shield** or **Ward**.
3. Set its **Trigger** level.
4. Press **Set key** and choose the flask or action key you use in game.
5. Set **Repeat delay** so the action is not repeated more often than you want.

Each vital has its own settings. With no key assigned, it only displays the value. Right-click a binding to clear it.

**Auto-disconnect** is a separate optional action with its own level. Under **Action** choose what it does:

- **Disconnect** closes the game's connection at once and you land in the lobby. It also works with the game window in the background and while the game menu is open (in a party the game runs on behind the menu).
- **Pause (Esc)** presses Esc to open the game menu, in keyboard and controller mode alike. It presses once per dip; if a panel or the chat was open, it presses again, at most three times (when a rule's key is a controller button, a repeat may press Start). While you hold Ctrl, Alt or the Windows key it waits, because Esc with them goes to Windows. Once you close the menu yourself, it does not press again until the vital is a few points above its level or you change area. The game truly pauses only when you play alone; in a party the menu opens but the game runs on. Keep the game window in front.

For controller buttons, connect a controller supported by the game and use controller mode. Keep the game window in front. In AutoPot or Hotkeys, choose the matching button from the controller button picker; existing keyboard and Xbox button capture still works. Xbox and PlayStation equivalents are shown together. You do not need to select a second controller. Native controller availability depends on the program and game build.

Controller output becomes active when AutoPot or Hotkeys is running with an enabled controller binding. Its status appears in AutoPot and, for configured controller hotkeys, in Hotkeys. Repeated controller presses have a minimum 200 ms cycle; shorter intervals run at this limit.

<a name="hotkeys"></a>
<a name="12-hotkeys-custom-hotkeys"></a>

### Hotkeys: put actions on a key

Open **Hotkeys**, add a group, then add a hotkey and its actions. Choose whether it runs once, while held or as a toggle. Test a simple action before building a longer sequence.

![Hotkeys tab with a hotkey group and System Hotkeys](https://i.imgur.com/xfeQR7o.png)

Useful defaults:

| Action | Key |
|---|---|
| Show or hide the POEFixer menu | Insert |
| Stop trading or pause live searches | Assign your own key |
| Select an item for AutoCraft | Ctrl+Alt while hovering the item |
| Stop AutoCraft | Esc |
| Show or hide Runeshape | Assign your own key |

Keys can change in settings. Ctrl+Alt also has actions on Atlas screens, so use it in the correct screen.

<a name="auto-craft"></a>
<a name="9-autocraft"></a>

### AutoCraft: stop when the item matches

1. Open **AutoCraft**, turn on **Enable AutoCraft** and open your inventory or stash in the game.
2. Hover the item and press **Ctrl+Alt**. To craft several items in one run, press **Ctrl+Alt** over each of them; over a picked item it takes that item out again.
3. Choose the crafting currency and set a **Limit** on its use. With several items, the limit is for each item. A template with no currency yet, such as a new one, takes the Chaos Orb when there is one where the craft takes its currency from (**Take from**, your inventory by default).
4. Under **Modifiers you want**, type part of a modifier's text and add the modifiers you need. Each one asks for a tier ("T1+" means this tier or a better one for this type of item) or for values you enter. A tier that cannot roll on the item's base is grey in the list: a Waystone (Tier 15), for example, only gets T2. A modifier this base never gets at all, such as evasion on a body armour with armour only, is at the end of the list with a mark.
5. Arrange the conditions, read **The craft ends when the item has**, then press **Start Crafting**. Press **Esc** or **Ctrl+Alt** to stop.

**Several items.** Picked items have a coloured frame in the game: blue is waiting, orange is being crafted, green has the modifiers, red ended without them. The craft takes the items in turn with the same currency and conditions, and goes on to the next one when an item is done, reaches its limit or cannot get the modifiers. The **Items** list in the craft window shows how each one stands. The next item you pick after a craft starts a new list, without the items the craft is done with.

**Items and currency in the stash.** Items can lie in your inventory and in different stash tabs. **Take from** sets where the currency comes from: your inventory (the default) or a stash tab. Open the stash once so that its tabs appear in the list. The craft opens the tabs itself, but not the pages inside a tab, such as those of a map tab: open the page with the items before you start. When an item lies in another tab than the currency, stacks of the currency are first moved into your inventory: keep a cell free there. What is left stays in your inventory.

A craft that works in the stash uses your mouse. Keep the stash open and the game window in front, and leave the mouse alone until the craft ends; a small strip at the top of the screen shows the progress. **Esc** or **Ctrl+Alt** stops it.

The modifier search also accepts modifier text and affix names in your game's language; the list then shows the modifiers in that language, with the English text in the tooltip. Hybrid modifiers, which give several stats at once, are in the same list.

How the modifiers you add work together:

- **OR**: entries that stand apart are alternatives. Any one of them ends the craft.
- **AND**: drag one modifier onto another to bind them into a set. The item must have every modifier of the set. A set can hold more than two.
- **AND ANY OF**: a modifier that must come together with any one modifier of a set. Drag it onto the dashed strip under the set. It can be paired with several sets.

Click a tag to change it; **Undo** takes back your last change. The pencil button changes a modifier's tier or values.

For example, bind Life and Fire Resistance into a set, then pair Spirit with that set. The craft ends on Life with Fire Resistance, on Spirit with Life, or on Spirit with Fire Resistance.

**The craft ends when the item has** lists every variant that ends the craft. When a variant can never happen on this item with this currency, the list says why: for example, a Chaos Orb replaces one modifier with another, so an item with one modifier never gets two. When no variant is possible, **Start Crafting** is disabled; with several items, the craft passes over such an item.

Templates made in earlier versions are converted. One that cannot be converted exactly opens with its modifiers switched off and a notice: check them and switch on what you need.

Open the **History** tab of AutoCraft to see your finished crafts, the currency they used and the average amount spent per find.

Save repeated setups as templates; the **Templates** tab exports and imports them.

<a name="smoother"></a>
<a name="8-smoother"></a>

### Smoother: reduce visual effects

Close the game before applying file changes. Open **Smoother**, select the game installation and choose the effects or patches you want to change.

Click **Apply Selected Patches** and wait for the result. Use **Revert Changes** to restore the backup.

![Smoother tab with the list of patches](https://i.imgur.com/SOmlD4a.png)

Start with a small selection and check the result. Keep a backup when offered. After a game update, check compatibility before applying the changes again.

The color, spell-effect and black-screen tools are optional. Stronger visual changes can also hide things you want to see.

<a name="launcher"></a>
<a name="15-launcher-limited-user"></a>

### Launcher: run the game as another Windows user

Use this only if you want a separate Windows user for the game.

In **Limited User**, choose or create the Windows user, select the game's executable and press **Launch Game**. For a Steam installation, select **steam.exe**.

While Windows creates or deletes a user, reads the list of users or starts the game, the tab shows one line saying what it is doing and its buttons wait; the rest of POEFixer keeps working. The first start of a new user can take a minute or more while Windows prepares its profile.

A Windows user is different from your Path of Exile account.

<a name="plugins"></a>
<a name="18-plugins"></a>

## Plugins

Plugins add optional tools to POEFixer. You install, update and remove them in **Plugins → Plugin Manager**, the first tab under **Plugins**. Each installed plugin gets its own tab next to it.

<a name="plugin-manager"></a>

### Install and update plugins

1. Open **Plugins → Plugin Manager**.
2. In **Available**, press **Install** next to the plugin you want. It is downloaded, checked and turned on.
3. Open the plugin's own tab and choose what it shows. **Enabled** at the top of the tab turns the plugin on or off.

To find a plugin, type part of its name or description in the search field above **Installed**. **Installed** and **Available** then show only the plugins that match; the × button at the end of the field shows all of them again.

Plugins show their text in the program language you choose in **Configuration → Settings**.

When updates exist, **Updates** at the top of the Plugin Manager shows how many. Press **Update all** to install every update, or **Update** next to one plugin in **Installed**. In a plugin's own tab, its version is shown on the right of **Enabled**; when a newer version exists, the **Update to v…** button appears there.

An update reloads the plugin in place. Its settings and on/off state are kept. **Remove** turns a plugin off and deletes its folder, including its settings.

**Check now** looks for updates at once. Under **Settings** in the Plugin Manager, choose whether POEFixer checks on startup, how often it checks while it runs, and whether updates are installed automatically.

Every check, download, installation and error of the Plugin Manager is written to **System Logs**, in lines that start with `[Plugins]`.

To change the order of the plugin tabs, drag a plugin in **Installed** by the handle on the left of its name and drop it where it should go: the tabs follow the list. Click a plugin's name to open its page on GitHub.

If a plugin causes a problem, POEFixer stops it, and a line under the plugin's name, in its tab and in **Installed**, says why and what to do. Your choice to use the plugin is kept in every case:

- **It slows the overlay down:** it pauses for 30 seconds and then starts again by itself; its settings stay available. After three pauses in 10 minutes it stays off until you press **Turn on again** in its tab or restart POEFixer. Turn off the options of the plugin that you do not need.
- **POEFixer closed while the plugin was loading:** the plugin is skipped at the next start. Install its update if the Plugin Manager offers one (an updated plugin loads by itself). If POEFixer closed for another reason, press **Load again**.
- **It crashed or froze POEFixer:** the first time you only see a notice. If it happens again within 7 days, POEFixer starts without the plugin: update it, or press **Turn on again** to start it now. If you had turned the plugin off, you see no notice, and it shows **Load again** instead: the plugin loads and stays off.
- **It was made for another plugin interface:** it is not loaded. Update it in the Plugin Manager; the update loads at the next start.
- **An update asks for a restart:** restart POEFixer to use the new version.

If the problem keeps coming back and there is no update, tell the plugin's author or turn the plugin off in its tab.

### After updating to POEFixer 364

Plugin builds made for older POEFixer versions are no longer loaded. Their tabs show **Outdated**, and the Plugin Manager marks them **Needs update**. Press **Update all** once in the Plugin Manager. Your plugin settings are kept.

<a name="plugins-from-github"></a>

### Plugins from other authors

1. Open **Plugins → Plugin Manager → Add from GitHub**.
2. Paste the address of the author's GitHub repository and press **Add**.

The plugin is installed and checked for updates together with the others. The repository appears in **Your sources**. POEFixer does not check plugins from other authors: add only plugins from authors you trust.

<a name="farm-counter"></a>

### Farm Counter: track your farming

Farm Counter shows map and session loot, estimated value, kills, gold and XP.

- Use **Statistics** to review runs and sessions, including map modifiers and loot.
- Choose **Visible item rows** to shorten the on-screen list. The most valuable stacks appear first; hidden rows still count in totals and history.
- Add a custom price for an item that has no useful estimate.
- Enable the compact XP display to see level, XP per hour and XP from the current map.
- **Reset XP measurement** restarts the XP-per-hour measurement. It keeps current-map XP, loot and farming history.

![Farm Counter settings tab](https://i.imgur.com/s2aMu84.png)

Death penalties reduce net XP. Timers pause with the solo game's pause menu, and active farming time pauses after a stay in the hideout. Returning to the same map continues its run.

Hiveblood and Atziri beacon counters are also available in the overlay settings.

<a name="ninja-pricer"></a>

### Ninja Pricer: see estimated prices

Choose the league and provider in **Configuration → Settings → Prices**, then enable the locations you need in Ninja Pricer.

Prices can appear on ground items, inventory and stash items, Ritual rewards, NPC shops, reward chests and Runeshape choices. A separate Runeshape window is available if you want to compare rewards beside the game.

A reward chest is a chest that opens a window of items, such as War Spoils, where you take one of them. Prices there need POEFixer 415 or later and Ninja Pricer 1.1.0 or later; switch them with **Reward chests** on the plugin's **Overlay Toggles** tab.

Choose a display currency and minimum value to reduce clutter. The minimum uses the whole stack or reward value. Each display currency has its own minimum; **0** turns that minimum off.

The currency you use for display has no price label on its own items. For example, choosing Divine hides labels on Divine Orbs.

Prices are estimates. Check the item and current trade listings before making an expensive decision.

<a name="plugin-list"></a>

### Available plugins

| Plugin | What it helps with |
|---|---|
| Amanamu Void Alert | Marks Amanamu (Lightless Well) abyss monsters with a ring, a label and an edge arrow; the colour shows whether the monster is still in its void cloud |
| Auto My Aim | Moves the cursor onto the best monster near you while you hold a key or after a toggle, so skills cast at it; uses line of sight, rarity and life priority |
| Belt Toggle On Buff | Re-equips your belt automatically (opens the inventory, two clicks, closes it) when a Walker monster dies near you or a new stolen-modifier buff appears |
| Buff Overlay | Shows chosen buffs and skill states as icons, charges, time left or your own text anywhere on screen, with a live preview and drag-to-place |
| Build Planner | Shows a Path of Building build in the game: the next points on the passive tree, the build's item when you hover an equipment slot, and the build's skills with their support gems; paste a build link or code and the hints appear at once |
| Example Plugin | A reference for plugin developers; not needed for normal play |
| Farm Counter | Records map runs: loot value, map time, kills, gold and XP per hour, with history ([details](#farm-counter)) |
| Foretold Rewards | Shows the priced rewards the Rite of the Nameless can offer on each Atlas map, so you can plan a route; hover a revealed map and press Ctrl+Alt to choose a start |
| GGPK Explorer | An advanced tool that browses and extracts the game's content files; not needed for normal play |
| Get Back My Zoom | Restores a much further camera zoom-out, removes Atlas fog, reveals the whole map and enlarges the light radius; undone when switched off |
| Ground Effects | Draws coloured circles at their real size on dangerous ground effects: shocked, chilled and ignited ground, caustic clouds and your own rules |
| Ninja Pricer | Shows prices on dropped items, inventory and stash items, in the Ritual shop, in NPC shops, in reward chests and on Runeshape rewards ([details](#ninja-pricer)) |
| Pick My Loot | Picks up the ground items you tick, or anything above a price you set, nearest first, using POEFixer prices; pauses on open panels, near enemies, in town and in the menu |
| Quick Stash | Moves items from your backpack into the open stash, vendor or trade window in one click, and takes items from the stash by the game's own item search |
| Radar | A separate, simpler map display of monsters, NPCs, chests, exits and the walkable map; the main map settings are in the **Radar** tab |
| Ritual Helper | Highlights the Ritual rewards you want in the Favours window, shows their prices and defers them all in one click |
| Sekhema Helper | Scores every Trial of the Sekhemas room, suggests the best route to the boss and marks it on the map; it does not complete the Trial for you |
| Skill DPS | Shows the game's own DPS for each skill on your skill-bar icons, plus an optional movable list of every evaluated skill, minions included |
| Tablet Helper | Highlights Precursor Tablets in your inventory, stash, guild stash and merchant windows, coloured by type and filtered by bonuses, roll values and uses left |
| Waystone Helper | Marks waystones in your inventory and stash with affix-count, map-stat and affix-group badges, coloured borders by your own rules, and a breakdown on hover |

<table>
<tr><td align="center" valign="top"><b>Buff Overlay</b><br><a href="https://i.imgur.com/Q5siU9Q.png"><img src="https://i.imgur.com/Q5siU9Q.png" alt="Buff Overlay plugin tab" width="420"></a></td><td align="center" valign="top"><b>Build Planner</b><br><a href="https://i.imgur.com/Plc3ib2.png"><img src="https://i.imgur.com/Plc3ib2.png" alt="Build Planner plugin tab" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ground Effects</b><br><a href="https://i.imgur.com/vP7hqTA.png"><img src="https://i.imgur.com/vP7hqTA.png" alt="Ground Effects plugin tab" width="420"></a></td><td align="center" valign="top"><b>Pick My Loot</b><br><a href="https://i.imgur.com/v5AWXdG.png"><img src="https://i.imgur.com/v5AWXdG.png" alt="Pick My Loot plugin tab" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ritual Helper</b><br><a href="https://i.imgur.com/R05Gdjw.png"><img src="https://i.imgur.com/R05Gdjw.png" alt="Ritual Helper plugin tab" width="420"></a></td><td align="center" valign="top"><b>Sekhema Helper</b><br><a href="https://i.imgur.com/mB121Wf.png"><img src="https://i.imgur.com/mB121Wf.png" alt="Sekhema Helper plugin tab" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Skill DPS</b><br><a href="https://i.imgur.com/yVfwf4y.png"><img src="https://i.imgur.com/yVfwf4y.png" alt="Skill DPS plugin tab" width="420"></a></td><td align="center" valign="top"><b>Tablet Helper</b><br><a href="https://i.imgur.com/xGzzM6t.png"><img src="https://i.imgur.com/xGzzM6t.png" alt="Tablet Helper plugin tab" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Waystone Helper</b><br><a href="https://i.imgur.com/e4FYdJc.png"><img src="https://i.imgur.com/e4FYdJc.png" alt="Waystone Helper plugin tab" width="420"></a></td><td></td></tr>
</table>

Plugins can change between versions. Each plugin's tab explains its own settings.

<a name="settings"></a>
<a name="5-settings"></a>
<a name="1-status"></a>

## Settings, updates and notifications

Use **Configuration → Settings** for language, theme and interface size. If several game instances are open, **Manual process selection** lets you choose the one POEFixer uses.

![Configuration → Settings with language, appearance, performance and prices](https://i.imgur.com/y8VzOCZ.png)

Some trade settings are locked while searches or purchases are active. Stop them before changing the account, league, scan method or trade connection.

The POEFixer version is shown at the right end of the tab row. Hover it to see which version you use: **Free version**, **Paid version** or **Paid version + packet trade**. With a paid key the tooltip also shows how much time the key has left.

When an update is available, POEFixer opens the update window. Press **Update**, wait for the download, then press **Launch New Version**. If you closed the window, the version at the right end of the tab row is now a yellow update button: click it to open the window again. Follow any message asking you to update before continuing.

<a name="languages"></a>

### Program and game language

POEFixer offers the ten languages of Path of Exile 2: English, Brazilian Portuguese, Russian, Thai, German, French, Spanish, Japanese, Korean and Traditional Chinese. Choose the program language under **Configuration → Settings → Language & Appearance**. If you used Ukrainian or Simplified Chinese before, POEFixer switched to Russian or Traditional Chinese and told you once.

**Adding another language.** Press the round **+** button beside the language selector, choose the language and what the translation is for (the program or one plugin), then drop your translation file on the form or click to choose it. The file is a JSON file with the same keys as the English one, and the form shows where to find that file. POEFixer checks every text before anything is saved and lists what is missing or wrong. Those texts stay in English, and the language is added to the end of the list. The font is chosen automatically, or you can pick one installed in Windows. Languages written right to left, and scripts with joined letters such as Arabic or Hindi, can be added but do not display correctly.

**Game language** is the language your game runs in. Game text that POEFixer shows, such as buff names, Atlas content, skill and modifier names, uses it. **Automatic** detects it from the game, and the line below shows what was found, for example **Detected: English (from the game's settings file)**. Choose a language yourself only if the detection is wrong. The two languages may differ: POEFixer's menus follow the program language, and game text follows the game language.

<a name="game-data"></a>

### Game data

After you sign in, POEFixer downloads the game data its features need: map and buff icons, Atlas and Runeshape data, modifier lists and stat descriptions, game text in your game's language and the Visuals compatibility data. The first start downloads everything once; later starts only check for changes. Every download is verified before it is installed.

A strip above the tabs shows **Checking game data…**, then **Downloading game data** with the parts, size and speed, then **Installing game data…**, and disappears when it is done. When the game data changes later, for example after a game patch, POEFixer downloads and applies it while it runs, without a program update or restart.

Until its data arrives, a feature shows **Waiting for game data**. If the download fails, the strip says **Game data could not be downloaded** with the reason and a **Retry** button:

- **no connection to the server**: check your internet connection, firewall or VPN, then press **Retry**.
- **the downloaded data failed verification**: nothing was installed; press **Retry**.
- **the files could not be written**: check the free disk space and that POEFixer's folder can be written to.
- **the server answered with an error**: POEFixer tries again by itself.

<a name="mtx-changer"></a>

### Preview MTX locally

Open **Visuals → MTX Changer** and turn on **Enable**; hover the **?** next to it for a short explanation. Open an MTX in the game's shop and press **EQUIP** to apply its local preview. The line under the switch shows the state, for example **Ready — use EQUIP in the game**, **Waiting for game data** until its [game data](#game-data) arrives, or **Unavailable for this game version** when the game version is not supported. The Cursor Pack has no **EQUIP** button: choose its cursors in the **Cursor** list instead. This choice is temporary, and **Game cursor** returns to the cursor selected in the game. Turn the option off to restore the previous appearance. This does not purchase cosmetics or add them to your account.

<a name="effect-removal"></a>

### Remove visual effects

Open **Visuals → Effect Removal**. Under **Effects to hide**, tick the effects you do not want to see, then turn on **Enable**. **Current Skills** lists the skills of your character and its currently loaded creatures; **All Effects** lists every effect by category, with **Search** and sorting by the column headers. Both lists share one selection. **Select all** and **Deselect all** apply to the results shown with the current search and filters; **Clear selections** unticks everything. Effects are hidden on your screen only and game files are not changed; an effect that several skills share is hidden for every character. Your selection is kept while the option is off. The line under the switch shows the state, such as **Ready**, **Effect removal active**, **Waiting for game data** or **Unavailable for this game version**.

![Visuals → Effect Removal with the list of effects](https://i.imgur.com/iMyacOf.png)

<a name="game-graphics"></a>

### Reduce game graphics

Open **Visuals → Game**. Under **Quality preset**, the slider offers six modes, from **Original** to **No image**, which hides the world and game interface; any mode other than **Original** turns on **Enable graphics reduction**. Under **World**, **Lighting and screen** and **Interface** you can also choose individually: hide the world or only its particles, trails, decals or terrain, freeze shadow updates, disable screen effects or SMAA anti-aliasing, or hide the game UI. Turn off **Enable graphics reduction** to see the original graphics; your choices are kept. POEFixer remains visible; **Restore original** turns the reduction off and clears this tab's choices. Windows settings are unaffected. FPS gains depend on your hardware and the scene.

![Visuals → Game with the Quality preset and graphics options](https://i.imgur.com/5W5Juiq.png)

<a name="game-text-editor"></a>

### Edit game text

Open **Visuals → Text Editor**, between **Game** and **Others**, and turn on **Enable text edits**. Choose a category such as **All Text**, **Modifiers**, **Items**, **Skills**, **Interface**, **Quests & Dialogue** or **World**, then find a text with **Search game text**, or use **Add exact text** to enter it exactly as the game shows it. Select it and set **Text color**, **Bold**, **Italic**, **Underline**, **Size adjustment**, **Font** or **Outline color**, or type new wording in **Replace text**; keep number placeholders such as `{0}` where the original has them. **Preview** shows the content and color; the game's font, size and layout may differ. Press **Apply** to use your changes; **Revert draft** drops changes you have not applied yet.

An edit applies everywhere the same text appears. **Your edits** lists what you changed: **Reset this text** removes one edit and **Reset all** removes them all. The text list follows the game language, and an edit you made in one game language also applies to the same text in another; an edit with no counterpart there is paused. Changes affect only what you see; game files are not changed.

![Visuals → Text Editor with the game text search](https://i.imgur.com/3UeiBXQ.png)

<a name="game-others"></a>

### Other game visuals

Open **Visuals → Others**, immediately after **Text Editor**. The options are grouped under **Delirium**, **Atlas**, **Monsters**, **Area map**, **Weather** and **Auto loot**. The visual switches below are off by default and affect only the game; Windows settings are unchanged.

- **Remove Delirium fog** hides the fog during Delirium.
- **Mute Delirium music** mutes only Delirium music. Other music and sound effects keep playing.
- **Remove Atlas fog** hides Atlas fog while keeping map nodes and the interface visible.
- **Show all monster health bars** shows bars for living monsters, including allies and summons, while keeping the game's visibility rules and ally/enemy distinction.
- **Reveal area map** — Unexplored areas appear dimmer. The blue boundary still shows where you have explored.
- **Remove weather effects** hides rain, snow and atmospheric weather effects. Delirium fog has its own option.

These options are independent of **Effect Removal** selections and the **Game** graphics preset. Turn individual options off to stop applying them from this tab, or use **Restore defaults** to restore this tab's defaults. Your settings in the other tabs are preserved.

<a name="auto-loot"></a>

#### Auto loot

Turn on **Pick up items automatically** in **Visuals → Others → Auto loot**; it is off by default. **Pickup radius** is measured in game grid cells, from **1–200**, with a default of **100**. Items hidden by your loot filter are never picked up, even when **Alt** displays their labels.

**Ignore items I dropped** is on by default. It protects new drops from your character that POEFixer observes after connecting to the game. Items already on the ground when tracking starts can still be picked up. If matching items cannot be distinguished, or tracking misses information, uncertain items are left alone while this option is on.

Choose a toggle key in **Hotkeys → System hotkeys**. No key is assigned by default; the toggle works only during gameplay with the POEFixer menu closed.

**Pickup attempts** sets the limit per item from **1–20**, with a default of **3**. If that many attempts are sent and the item remains on the ground, an inventory-full notice appears in the game for **5 seconds**. That item is skipped for the current area; pickup continues for other items. Picking up an item may make your character move toward it.

Press **Configure notification** to keep a preview visible while the POEFixer menu is open. Drag the message to move it and use its gear to change its appearance; these settings are saved. Choose **Close** in the gear menu or close the POEFixer menu to hide the preview. Closing the preview does not turn off auto loot; ordinary notices still last **5 seconds**.

<a name="separate-menu-window"></a>

### Keep the menu in its own window

**Configuration → Settings → Separate menu window** is on by default: the menu is a normal window outside the game, for example on a second monitor. The radar, health bars, plugin overlays and the other in-game overlays keep drawing over the game on their own.

- Move and resize the menu window like any other window. POEFixer remembers where you put it.
- The menu hotkey and the tray icon show and hide the menu window. Minimizing it hides it to the tray.
- To move an overlay window, such as the Wildwood light display or the vitals bars, click into the menu window first and then drag the overlay window. Clicking the game ends this. To place it outside the game, use its gear button ([Arrange information windows](#info-windows)).
- With **Always on top**, the menu window stays above other windows. While POEFixer itself clicks in the game (trading, automatic login), a menu window lying over the game is hidden and comes back afterwards.
- A plugin built for an older POEFixer pauses its in-game part (its overlay and what it does in the game) in this mode until you update it in the **Plugin Manager**.

Turn the option off to have the menu inside the game overlay again.

<a name="info-windows"></a>

### Arrange information windows

Windows that show information have a gear button: the FPS counter, the Wildwood light display, the Expedition rune and reward windows, the vitals bars, and the windows of updated plugins such as Runeshape, Farm Counter or Skill DPS. The gear sits in the window's title bar, or in its top-right corner when you point at a window without one. In the game it shows while you can click the window, for most of them while the POEFixer menu is open.

Click the gear to:

- **Lock window**: the window can no longer be moved or resized until you unlock it.
- **Game overlay mode**: on by default. Turn it off to take the window out of the game. It then stays on top anywhere on your screens, for example on a second monitor, looks the same as in the game, and you can drag it at any time. Turn it on again to put the window back into the game.
- **Reset position**: put the window back at its default place.
- **Close**: hide the window. Turn it on again with its show option in the menu.

Each window remembers its position separately in the game and outside it, also after a restart.

<a name="prices"></a>

### Pick the right prices

Open **Configuration → Settings → Prices**.

1. Choose the league you actually play.
2. Choose **poe.ninja** or **poe2scout**.
3. Check the status line for the league and source currently loaded.

Prices refresh automatically, and so does the league list: ended leagues leave it and new ones appear. When a league the program picked for you ends, it moves to the new league of the same kind (an HC league to the new HC league), and a line under the status names both. A league you chose yourself stays selected and is shown as unavailable when it ends: choose a current one. If the status says cached or unavailable, the estimates may be old or missing.

<a name="notifications"></a>
<a name="13-notifications"></a>

### Receive alerts

Open **Configuration → Notifications**.

Choose which desktop alerts you want. If remote notifications are available with your license, connect Discord or Telegram using the buttons in that section. Send a test notification, then enable the events you care about.

![Configuration → Notifications with desktop alerts, Discord, Telegram and events](https://i.imgur.com/H4RFiGK.png)

<a name="help"></a>

## Troubleshooting

| Problem | What to do |
|---|---|
| I cannot see the POEFixer menu | Press Insert, or your chosen menu key. |
| A feature is locked | Check that your license is active and includes this feature. |
| The map overlay, health bars or a plugin show nothing | Enter your character in PoE 2, enable the feature and check the selected game instance. Packages alone does not provide the game-window overlays. |
| The overlay freezes for a few seconds in heavy fights | Open **Configuration → Settings** and set **Draw the overlay with** to **Processor**, then restart POEFixer. If you prefer to keep the graphics card, turn on **GPU priority for the overlay** instead; some graphics drivers become unstable with it. |
| POEFixer restarts and says the graphics driver stopped responding | With **Draw the overlay with** on **Automatic** it restarts once, and the processor draws the overlay for the next 7 days. If it keeps restarting, choose **Processor** in **Configuration → Settings** and restart POEFixer. Update the graphics driver too. |
| A feature shows **Waiting for game data** | Wait until the strip above the tabs has finished after you sign in. If it shows an error, follow its reason and press **Retry** ([Game data](#game-data)). |
| Game text is in the wrong language | Check **Game language** in **Configuration → Settings** ([Program and game language](#languages)). |
| A setting cannot be changed | Stop active searches and purchases, then try again. |
| Trade Bridge is disconnected or not ready | Keep the browser and POEFixer open, sign in to the trade site, and check the [Bridge guide](Trade-Bridge#help). |
| Trade says the session is invalid or access is denied | Sign in to the trade site again. If using cookies, [copy fresh values](Trade-Cookies). |
| A search shows a rate-limit countdown | Wait for it to finish. Repeatedly reconnecting will not remove the limit. |
| No items are being bought | Check the search's league, price and currency filters, character readiness, currency, gold, inventory space and Trade Logs. |
| Packages asks for a code or character | Complete the prompt in Trade → Settings. |
| Packages stops for low gold | Refill the character's gold, then sign in again. |
| No room for the item: trading stopped | Free up inventory space in game (or turn on Auto-Stash), then press **Resume** in **Trade → Links**. |
| Auto-Stash stops | Check destination tab names, free space, protected cells and access to the chosen stash. |
| Prices look wrong | Check the league and loaded source under [Prices](#prices), and whether the value is per item or for the whole stack. |

<a name="logs"></a>
<a name="16-logs"></a>
<a name="17-debug-poe-2"></a>

### Ask for help

For a purchase problem, open **Trade Logs** and find the affected item. For an application problem, open **System Logs** and look for the message around the time it happened.

![Trade Logs entry opened to show the purchase cycle stages and item modifiers](https://i.imgur.com/7BAxg09.png)

Send support:

- Your POEFixer version.
- The feature and mode you were using.
- What you tried and what happened.
- The time of the problem and the visible error message.

Hide passwords, license keys and cookie values in screenshots or copied text. Open **Debug** only if support asks for information from it.

[Back to contents](#contents) · [All languages](Home) · [Trade Bridge](Trade-Bridge) · [Trade cookies](Trade-Cookies)
