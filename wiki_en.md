# POEFixer user guide

[All languages](Home) · [Trade Bridge](Trade-Bridge) · [Trade cookies](Trade-Cookies)

Choose what you want to do. You do not need to read the whole guide.

<a name="contents"></a>

| I want to… | Open |
|---|---|
| Set up POEFixer | [Quick start](#quick-start) |
| Find and buy items | [Trading](#trade) |
| Trade with the game closed | [Packages](#packages) |
| Trade with my computer off | [TradeNode](#tradenode) |
| See maps, routes and rewards | [Maps and overlays](#maps) |
| Set up flasks or crafting | [Automation](#automation) |
| Add plugins for loot, prices and more | [Plugins](#plugins) |
| Change prices, language or alerts | [Settings](#settings) |
| Fix a problem | [Troubleshooting](#help) |

This guide is for Path of Exile 2. Some features require a particular license. The names in **bold** are buttons or sections to look for in the application.

<a name="quick-start"></a>

## Quick start

1. Open POEFixer. Check the license time in the top status bar and install an offered update.
2. Open **Configuration → Settings** to choose your language and adjust the interface size.
3. For maps, health bars and other features shown in game, start PoE 2 and enter your character.
4. Press **Insert** to show or hide the POEFixer menu, unless you have changed that key.
5. Turn on the feature you need. Start with its default settings and adjust only what you want to change.

For trading, choose the setup that fits you:

| Setup | What needs to stay open? | Guide |
|---|---|---|
| Trading through the game window | POEFixer and the game | [Trading](#trade) |
| Packages | POEFixer; also the browser if using Trade Bridge | [Packages](#packages) |
| Hosted TradeNode | The service runs after you close the panel and turn off your computer | [TradeNode](#tradenode) |

Before starting automatic purchases, open **Hotkeys** and assign a key to stop trading. The trade stop key is not assigned by default.

<a name="trade"></a>
<a name="3-trade"></a>
<a name="2-trade"></a>
<a name="2-trade-cookies"></a>
<a name="1-login-trade-browser"></a>

## Trading

Trading has two settings in **Configuration → Trade**:

- **Scan Method** decides how purchases are handled. Choose **Memory (User-Mode)** for trading with PoE 2 open, or **Packages (Packet Snipe)** for trading with the game closed.
- **Trade data source** connects to the trade website. **Browser extension** uses [Trade Bridge](Trade-Bridge). **Built-in (tls-client)** uses [trade cookies](Trade-Cookies).

The optional **Remote TLS agent** connects to the trade website through a separately configured agent. It is not the hosted TradeNode service.

### Start your first search

1. Set up [Trade Bridge](Trade-Bridge) or [trade cookies](Trade-Cookies).
2. Open the official [PoE 2 trade site](https://www.pathofexile.com/trade2/) in your browser. Sign in to the account you will trade with.
3. Select the correct league. Set the item filters and a price you are willing to pay, then run the search.
4. Copy the full search address from the browser.
5. In POEFixer, open **Trade Links** and click **+** above the searches. Paste the address, give the search a clear name and press **Track URL**.
6. Make sure your character has currency, enough gold and room for purchases.
7. Start that search with its play button. Check its status and **Trade Logs**.

Start with one narrow search. Add more after you have checked the first one.

### Live Search or Manual Buy

- **Live Search** watches for newly listed items that match your search.
- **Manual Buy** buys from the results already available. Use the shopping cart beside a search, then choose an item count or **Buy ALL Listed**.

Both options can make purchases automatically once started. **Buy ALL Listed** can buy many items, so check the search and available currency first.

Stop a search with its stop button. Each group has its own start and stop buttons; see [Groups, order, export and import](#trade-groups). Stop live searches before using Manual Buy; let Manual Buy finish before starting live searches again.

Open a search's settings to adjust its [currency filters](#currency-filters) and buying options. Open its logs to see that search's results, or use the clipboard button above the searches for the combined history.

<a name="currency-filters"></a>

### Currency filters

A search's gear button opens **Search Configuration**. Its **Profit Filters** hold one row per currency:

1. Click **Add currency**, then pick the currency in the row's list. The list shows every currency the game prices items in, with its icon. A currency another row already uses is not offered.
2. Set **Min** and **Max**: the lowest and highest price in that currency you will pay. 0 means no limit.
3. Tick **Apply** to use the row. The × button removes the row.

While any row is ticked, the search buys only items priced in a ticked currency within that row's range. With no row ticked, it buys at any price. A search can have up to 8 currency rows.

<a name="trade-groups"></a>

### Groups, order, export and import

- Create a group with the folder-with-plus button above the searches. A new group is added at the end and keeps its place; a group with no searches stays until you delete it.
- Drag a search by the dotted grip before its name: drop it on another search to place it there, or on a group's header to move it into that group, also when the group is folded or empty. To take a search out of its group, drop it on the **Ungrouped** header at the end; if no search is ungrouped, a strip for this appears there while you drag. Drag a group by the grip before its header to change the order of the groups. The order is saved.
- A group's sliders button (**Group settings**) renames it, copies it to the clipboard with **Export group**, or removes it with **Delete group and its searches**: press that button twice; after the first press it shows how many searches will be deleted. Running searches in the group are stopped first. A name another group already has is refused. In the **Built-in (tls-client)** and **Remote TLS agent** setups, **Group settings** also holds the group's own **POESESSID**; see [Group POESESSID](Trade-Cookies#group-poesessid). With several Remote TLS agents, **Group settings** also picks the group's **Agent**; see [Several agents](Trade-Bridge#several-agents). In the **Built-in (tls-client)** setup, **Connect through** in **Group settings** picks an address of this PC for the group's live searches and listing fetches (useful with several network connections or a second IP); purchases always use the usual connection. If that address goes away, the group's searches stop and show **Address unavailable** instead of using another address.
- The export button above the searches (**Export all groups and searches**) copies every group and search to the clipboard. The import button (**Import searches**) opens a box: paste such text there (Ctrl+V or **Paste from clipboard**), check the preview of groups, searches to add and skipped entries, then press **Import**.
- Importing adds to what you have: a group with the same name gets the new searches, new groups go to the end, and searches you already have or addresses that are not PoE 2 trade searches are skipped. Imported searches are not started. POESESSID, running state and statistics are never part of the text. The TradeNode panel imports the same text, but only its www.pathofexile.com addresses. The import box takes pasted text: to bring in a file saved by the TradeNode panel, open it in a text editor and copy its text.
- Right-click a search name and pick a group under **Move to group** to move it without dragging.

<a name="auto-stash"></a>

### Put purchases away automatically

Open the Auto-Stash settings in **Configuration → Trade**.

1. Enable **Auto-Stash**.
2. Choose **Deposit into**: your own stash or the guild stash.
3. Add the destination tab names in the order you want them used.
4. Choose how full the inventory should be before items are deposited.
5. Mark inventory cells that must be kept. Items in protected cells are not deposited.
6. If you want currency refilled, choose **Refill currency from**, add its source tabs and set the currency cells.
7. Choose what happens when the destination tabs are full: stop, or use another suitable tab.

Deposit and refill can use different stashes. Each stash has its own tab list. These choices also work in Packages.

The rightmost four inventory columns are reserved for new purchases. You can protect up to 40 cells on the left. The fullness percentage applies to the space left for purchases.

For trading through the game window, keep the chosen stash accessible in your hideout. If using the guild stash, place it there too. If a deposit stops, check the tab names, free space and access to that stash.

<a name="spend-limit"></a>
<a name="4-spend-limit"></a>

### Limit spending

Open **Configuration → Trade Spend Limit**.

Create a rule, choose the currency and limit, and apply it to the searches you want to control. Check the rule's current total before starting. Use its reset control only when you want to start counting again.

A purchase already in progress may finish before a search pauses at its limit. Set each search's price filter as well and leave room for that purchase.

[Back to contents](#contents)

<a name="packages"></a>

## Packages: trade with the game closed

Packages signs your character in from POEFixer. You can close the game, but **POEFixer must keep running**. If you use Trade Bridge, keep the browser open too.

### Sign in

1. Stop active searches and open **Configuration → Trade**.
2. Select **Packages (Packet Snipe)** as the scan method.
3. Enter **Account email** and **Password**. Use the game account that matches your trade-site sign-in.
4. Choose **Remember on this machine** if you want the details remembered for later use.
5. Press **Sign in**. If asked, enter the emailed code and press **Submit**.
6. Choose your character with **Enter** if the character list appears.
7. Wait for **character online - ready to trade**, then start one search in **Trade Links**.

Your trade website connection is still needed. Signing in to Packages does not replace [Trade Bridge](Trade-Bridge) or [trade cookies](Trade-Cookies).

Only one game session can use the account at a time. Before playing that account in the normal game client, stop trading and **Disconnect** Packages.

### Keep trading running

- **Auto Reconnect** can sign in again after a lost connection. An email-code or character prompt still needs your attention.
- **Refresh the hideout instance (after sign-in and hourly)** (under **Auto Reconnect**, on by default): after every sign-in the character moves once into a new instance of its own hideout before anything is bought, so purchases start from a game server near the sign-in gateway. Then, once an hour while the character waits in its own hideout, it moves into a new copy of the hideout again, until the copy is on a different game server (at most 10 tries). The hourly refresh waits for a quiet moment and never sends the character home for it. Live searches pause and purchases wait a few seconds meanwhile. A character that signs in outside its hideout stays where it is.
- **Minimum gold** stops and disconnects Packet Trade when gold is too low. Refill the character's gold before signing in again.
- **Waiting for gold balance** means POEFixer is waiting for the current balance. Let it finish; it does not mean the gold is zero.
- **Auto-Stash** and currency refill work without the game window. Set them up as described [above](#auto-stash).
- With **Auto-Stash** off, Packet Trade stops when the inventory has no room for the item being bought. That item is not bought and no currency is spent on it. POEFixer shows the desktop notification **No room for the item: trading stopped**; if the **Trading stopped** event is on, Discord or Telegram tell you too. Free up inventory space in game (or turn on **Auto-Stash**), then press **Resume** in **Trade Links**.
- If a seller's area is not supported yet, that purchase may be skipped. Check the item's log and try other listings.

Being online shows that the character is connected. The purchase log shows whether an item was actually bought.

<a name="tradenode"></a>

## TradeNode: trade with your computer off

TradeNode is the hosted trading service. You manage it in the web panel; your desktop POEFixer does not need to be running.

### Set up an account

1. Open **Billing** in the panel and press **Buy 30 days**, or redeem a voucher. One panel account holds one subscription and one game account.
2. Open **Game accounts → Add a game account**.
3. Enter a name, the game's account email and password. Choose **Server**, which is the game's login region.
4. Press **Add account**. Your subscription is attached to the game account automatically.
5. Press **Start**. Complete any emailed-code or character-selection prompt.
6. Open **Trade** and select this account.
7. Paste that account's **POESESSID** into its field, then click outside it to save. See [how to copy it](Trade-Cookies#copy).
8. Press the magnifier-with-plus button (**Add a search**) to add a search from the correct league. Start with one search, then open **Trade Logs** with the document button (**Trade log of this account**).

To extend, press **Renew for 30 days** in **Billing** or redeem a voucher: each adds 30 days, also after the subscription has expired. To switch to a different game account, press **Stop & release** on the old one, then delete it and add the new one; the subscription moves to it.

If support freezes your subscription, **Billing** and the game account show that it is frozen by support. While it is frozen, the game account stays stopped and cannot be started. Your remaining days are kept and count again once support unfreezes it. You can still renew a frozen subscription; the 30 days are added to the days kept.

Settings save automatically. Press the folder-with-plus button (**Add a group**) to organize searches; each game account supports up to 100 searches.

Drag a search or a group by its grip to reorder it, or drop a search on another group's header to move it there; a focused grip also moves with the Up and Down arrow keys. Drop a search on **Ungrouped** to take it out of its group; if no search is ungrouped, a strip for this appears at the end while you drag. The order is saved. A group's gear (**Group settings**) holds its name, its own POESESSID (**POESESSID for this group**: the group's live searches and listing fetches use it, purchases use the account's POESESSID; up to 10 groups), **Export group** and **Delete group and its searches**; the delete asks once more, says how many searches go and that running ones stop, and **Keep it** cancels. A grey key in a group's header marks its own POESESSID; a red key means the trade site refused it: that group's searches were stopped, so paste a fresh one and start the group again. See [Group POESESSID](Trade-Cookies#group-poesessid). **Export group** and the download button (**Export all groups and searches**) save a file you can import on any account, or whose text you can paste into POEFixer's import; the upload button (**Import searches**) adds searches from such a file or from pasted text. Searches the account already has are skipped, imported searches are stopped, and an import that would go over 100 searches or 100 groups is refused. POESESSID is never part of the export.

The buttons in **Trade** are icons; hover over one to see its name. The play button beside the account or a group (**Start every search of this account** / **Start every search in this group**) starts all searches in it; while any of them runs, it becomes a stop button that stops them. Each search row has play/stop, a pencil (**Edit this search**), a document (**Log for this search**) and a trash can (**Remove this search**). A group's gear opens its settings. The trash can for counters (**Clear these totals** / **Clear this search’s counters**) resets them; press it twice to confirm.

Configure Auto-Stash, currency refill, protected cells and gold protection in the account's trade settings. Keep enough currency and gold available for the searches you enable. With **Auto-stash** off, trading stops when the backpack has no room for the item being bought; make room in game, then press **Resume**, or turn **Auto-stash** on (saving the change resumes trading).

You can close the panel after setup. To use the same account in the game yourself, select **Stop & release** first. Your live searches then stay connected and show **Paused**; they carry on at once when you press **Start** and the service has the account back in the game. The same happens while the service signs the account back in by itself after its game session dropped. If the service does not have the account back in the game within 10 minutes, the searches are switched off and you get a **Searches stopped** notice; start them again yourself.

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

You can show walkable paths and save object filters. Add a room target from the map when you want a route to a room rather than a single object.

Under **Azmeri Wisps**, choose the wisp markers you need. The Wildwood options can show remaining light, fuel wisps, light bombs and routes to the helpers. To move the light display, open the POEFixer menu and drag it. Its gear button can also lock it or take it out of the game ([Arrange information windows](#info-windows)).

<a name="expedition"></a>

### Expedition: plan explosives and compare rewards

Open **Radar → Grand Expedition**.

- **Planner settings** lets you choose priorities and things to avoid. Read the suggested route before placing explosives.
- **Rewards** lists discovered rewards and their estimated value. Choose the current encounter or all discovered rewards.
- A separate reward window is optional. Use it if you want the list beside the game instead of inside the menu.

The reward total uses one chosen or best available reward per monolith, not every possible choice added together. An unknown price is not a zero-value reward. Previously seen entries may remain listed when you move away.

On normal maps, **Target radius on normal maps** controls how far the planner looks for targets. Increase it if your own targets are missing; reduce it if the route includes a nearby expedition. It does not change Grand Expeditions.

**Waiting for expedition charge count** means the planner is waiting for game information. Wait until the encounter is ready before using the route.

<a name="atlas"></a>
<a name="11-atlas"></a>

### Atlas: choose your next map

Turn on **Atlas overlay**, then open the World atlas at the map device. The overlay also works inside a map while the Grand Mirror of Delirium chooses a map.

On **Search**, type a map name, a content such as Breach, or a modifier; separate several with commas. Every match gets a line from the screen centre, and matches off the screen are pinned to its edge.

- Choose **Route through maps** to see the path through the revealed atlas. The number beside the target shows how many maps you must complete before it becomes available.
- **Distance limit** ignores matches in far regions.
- **Also search map properties** finds content and modifiers, for example the English query `All Verisium Remnants` or `Area contains +3 Verisium Remnants`.
- Keep frequent searches under **Saved searches** and switch each on or off. Each draws in its own colour and can have **Own display settings**.

On **Display**, the **Preview** shows your map cards as they look in game. Set **Overall size**, the card colours, **Hide completed maps** and **Hide maps you cannot enter yet**. **Fog of War view** shows the maps still in the fog within the screen, with their connections. **Availability lines** colour each connection by whether the map can be entered now.

On **Icons and biomes**, choose where content icons appear and which content types show; hover an icon on the atlas for its description. Biome borders colour each card by its map's biome.

On **Highlights**, hover an Uncharted Waters ship to highlight the maps its charting opens. Hold **Ctrl**, or your **Pin key**, to keep the highlight while you move the mouse. While the Grand Mirror chooses a map, every valid target glows. The island-rumours table appears on hover; Ctrl+Alt moves it and pins it.

On **Map groups**, the cards of a group's maps take its colours. On the atlas, Ctrl + left click a map card to put the map in a group or a saved search. **Use as saved search** turns a group into a saved search.

If every card sits off its map icon by the same amount, shift the overlay on **Advanced**.

<a name="health-bars"></a>
<a name="10-healthbars"></a>

### HealthBars: make health easier to see

Turn on **Show health bars**. The **Preview** at the top draws every group exactly as it looks in game; click a sample bar to edit its group.

On **Appearance**, pick a group: **Normal**, **Magic**, **Rare**, **Unique**, **Minions**, **Party** or **You**. For each group choose the rows to show (**Life**, **Energy shield**, and **Mana** for your own character), the size, the **Segments**, the **Text** above the bar and the colours. **Only when damaged** keeps big packs readable: untouched monsters draw nothing. **Rarity frame** outlines the bar in the rarity colour while life stays red.

Text formats: **Percent** (`72%`), **Short** (life plus energy shield, `8.30K`) and **Current / maximum** (`7500/10000`, each resource in its own colour). For your character, the maximum is the capacity after reservation, and values above it stay visible, such as `7500/5000`.

On **Behaviour**, choose where bars appear (**In towns**, **In hideouts**), how they move (**Smooth movement**, **Damage trail**, **Fade in and out**), the overall **Bar scale** and **Text size**, and the **Culling Strike** mark. The mark is drawn on enemy bars only, at the game's 30 / 20 / 10 / 5 % unless you raise the numbers to match your build.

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

**Auto-disconnect** is a separate optional action. Enable it only if you want the account disconnected at the chosen threshold.

For controller buttons, connect an Xbox-compatible controller and use controller mode in the game. Keep the game window in front and assign the same button in AutoPot. You do not need to select a second controller.

Controller output becomes active when AutoPot or Hotkeys is running with an enabled controller binding. Its status appears in AutoPot and, for configured controller hotkeys, in Hotkeys. Repeated controller presses have a minimum 200 ms cycle; shorter intervals run at this limit.

<a name="hotkeys"></a>
<a name="12-hotkeys-custom-hotkeys"></a>

### Hotkeys: put actions on a key

Open **Hotkeys**, add a group, then add a hotkey and its actions. Choose whether it runs once, while held or as a toggle. Test a simple action before building a longer sequence.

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

1. Enable **AutoCraft** and open your inventory.
2. Hover the item and press **Ctrl+Alt**.
3. Choose the crafting currency and set a limit on its use.
4. Add the modifiers you want, including their minimum values or tiers.
5. Check the targets, then press **START CRAFT**. Press **Esc** to stop.

Put alternatives in the same group. Every enabled group must be satisfied.

For example, put Life in one group and several acceptable resistances in another. The item must have Life and at least one of those resistances.

Save repeated setups as templates.

<a name="smoother"></a>
<a name="8-smoother"></a>

### Smoother: reduce visual effects

Close the game before applying file changes. Open **Smoother**, select the game installation and choose the effects or patches you want to change.

Click **Apply Selected Patches** and wait for the result. Use **Revert Changes** to restore the backup.

Start with a small selection and check the result. Keep a backup when offered. After a game update, check compatibility before applying the changes again.

The color, spell-effect and black-screen tools are optional. Stronger visual changes can also hide things you want to see.

<a name="launcher"></a>
<a name="15-launcher-limited-user"></a>

### Launcher: run the game as another Windows user

Use this only if you want a separate Windows user for the game.

In **Limited User**, choose or create the Windows user, select the game's executable and press **Launch Game**. For a Steam installation, select **steam.exe**.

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

When updates exist, **Updates** at the top of the Plugin Manager shows how many. Press **Update all** to install every update, or **Update** next to one plugin in **Installed**. In a plugin's own tab, its version is shown on the right of **Enabled**; when a newer version exists, the **Update to v…** button appears there.

An update reloads the plugin in place. Its settings and on/off state are kept. **Remove** turns a plugin off and deletes its folder, including its settings.

**Check now** looks for updates at once. Under **Settings** in the Plugin Manager, choose whether POEFixer checks on startup, how often it checks while it runs, and whether updates are installed automatically.

To change the order of the plugin tabs, drag a plugin in **Installed** by the handle on the left of its name and drop it where it should go: the tabs follow the list. Click a plugin's name to open its page on GitHub.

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

Death penalties reduce net XP. Timers pause with the solo game's pause menu, and active farming time pauses after a stay in the hideout. Returning to the same map continues its run.

Hiveblood and Atziri beacon counters are also available in the overlay settings.

<a name="ninja-pricer"></a>

### Ninja Pricer: see estimated prices

Choose the league and provider in **Configuration → Settings → Prices**, then enable the locations you need in Ninja Pricer.

Prices can appear on ground items, inventory and stash items, Ritual rewards and Runeshape choices. A separate Runeshape window is available if you want to compare rewards beside the game.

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
| Example Plugin | A reference for plugin developers; not needed for normal play |
| Farm Counter | Records map runs: loot value, map time, kills, gold and XP per hour, with history ([details](#farm-counter)) |
| Foretold Rewards | Shows the priced rewards the Rite of the Nameless can offer on each Atlas map, so you can plan a route; hover a revealed map and press Ctrl+Alt to choose a start |
| GGPK Explorer | An advanced tool that browses and extracts the game's content files; not needed for normal play |
| Get Back My Zoom | Restores a much further camera zoom-out, removes Atlas fog, reveals the whole map and enlarges the light radius; undone when switched off |
| Ground Effects | Draws coloured circles at their real size on dangerous ground effects: shocked, chilled and ignited ground, caustic clouds and your own rules |
| Ninja Pricer | Shows prices on dropped items, inventory and stash items, in the Ritual shop and on Runeshape rewards ([details](#ninja-pricer)) |
| Pick My Loot | Picks up the ground items you tick, or anything above a price you set, nearest first, using POEFixer prices; pauses on open panels, near enemies, in town and in the menu |
| Quick Stash | Moves items from your backpack into the open stash, vendor or trade window in one click, and takes items from the stash by the game's own item search |
| Radar | A separate, simpler map display of monsters, NPCs, chests, exits and the walkable map; the main map settings are in the **Radar** tab |
| Ritual Helper | Highlights the Ritual rewards you want in the Favours window, shows their prices and defers them all in one click |
| Sekhema Helper | Scores every Trial of the Sekhemas room, suggests the best route to the boss and marks it on the map; it does not complete the Trial for you |
| Skill DPS | Shows the game's own DPS for each skill on your skill-bar icons, plus an optional movable list of every evaluated skill, minions included |
| Tablet Helper | Highlights Precursor Tablets in your inventory, stash, guild stash and merchant windows, coloured by type and filtered by bonuses, roll values and uses left |
| Waystone Helper | Marks waystones in your inventory and stash with affix-count, map-stat and affix-group badges, coloured borders by your own rules, and a breakdown on hover |

Plugins can change between versions. Each plugin's tab explains its own settings.

<a name="settings"></a>
<a name="5-settings"></a>
<a name="1-status"></a>

## Settings, updates and notifications

Use **Configuration → Settings** for language, theme and interface size. If several game instances are open, **Manual process selection** lets you choose the one POEFixer uses.

Some trade settings are locked while searches or purchases are active. Stop them before changing the account, league, scan method or trade connection.

When an update is available, click its version notice in the top bar. Press **Update**, wait for the download, then press **Launch New Version**. Follow any message asking you to update before continuing.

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

Prices refresh automatically. If the status says cached or unavailable, the estimates may be old or missing. Choose a current league when an old one is no longer available.

<a name="notifications"></a>
<a name="13-notifications"></a>

### Receive alerts

Open **Configuration → Notifications**.

Choose which desktop alerts you want. If remote notifications are available with your license, connect Discord or Telegram using the buttons in that section. Send a test notification, then enable the events you care about.

<a name="help"></a>

## Troubleshooting

| Problem | What to do |
|---|---|
| I cannot see the POEFixer menu | Press Insert, or your chosen menu key. |
| A feature is locked | Check that your license is active and includes this feature. |
| The map overlay, health bars or a plugin show nothing | Enter your character in PoE 2, enable the feature and check the selected game instance. Packages alone does not provide the game-window overlays. |
| A setting cannot be changed | Stop active searches and purchases, then try again. |
| Trade Bridge is disconnected or not ready | Keep the browser and POEFixer open, sign in to the trade site, and check the [Bridge guide](Trade-Bridge#help). |
| Trade says the session is invalid or access is denied | Sign in to the trade site again. If using cookies, [copy fresh values](Trade-Cookies). |
| A search shows a rate-limit countdown | Wait for it to finish. Repeatedly reconnecting will not remove the limit. |
| No items are being bought | Check the search's league, price and currency filters, character readiness, currency, gold, inventory space and Trade Logs. |
| Packages asks for a code or character | Complete the prompt in Configuration → Trade. |
| Packages stops for low gold | Refill the character's gold, then sign in again. |
| No room for the item: trading stopped | Free up inventory space in game (or turn on Auto-Stash), then press **Resume** in **Trade Links**. |
| Auto-Stash stops | Check destination tab names, free space, protected cells and access to the chosen stash. |
| Prices look wrong | Check the league and loaded source under [Prices](#prices), and whether the value is per item or for the whole stack. |

<a name="logs"></a>
<a name="16-logs"></a>
<a name="17-debug-poe-2"></a>

### Ask for help

For a purchase problem, open **Trade Logs** and find the affected item. For an application problem, open **System Logs** and look for the message around the time it happened.

Send support:

- Your POEFixer version.
- The feature and mode you were using.
- What you tried and what happened.
- The time of the problem and the visible error message.

Hide passwords, license keys and cookie values in screenshots or copied text. Open **Debug** only if support asks for information from it.

[Back to contents](#contents) · [All languages](Home) · [Trade Bridge](Trade-Bridge) · [Trade cookies](Trade-Cookies)
