# TradeNode guide

[All languages](Home) · [Trade Bridge](Trade-Bridge) · [Trade cookies](Trade-Cookies)

This page is about **TradeNode**, the service that trades for you on our servers and is managed in the web panel. It is not about the POEFixer program on your PC: that has its own [guide](wiki_en).

The panel is in English, so every button and message is written here exactly as you see it there.

<a name="contents"></a>

## Contents
<!-- kb: List of the chapters of the TradeNode guide. -->

| I want to… | Open |
|---|---|
| Know what TradeNode is and does | [What TradeNode is](#tradenode) |
| Set it up from nothing to the first purchase | [First setup](#tradenode-first-setup) |
| Turn a function on or off | [Turn any function on or off](#tradenode-switches) |
| Read my results | [Overview and statistics](#tradenode-overview) |
| Add, start, stop or replace a game account | [Game accounts](#tradenode-accounts) |
| Keep my searches when I change the account | [Export and import searches](#tradenode-import) |
| Know why the account dropped | [Signing back in by itself](#tradenode-relogin) |
| Let accounts take turns by themselves | [Schedule](#tradenode-schedule) |
| Add searches, groups, filters | [Searches and groups](#tradenode-searches) |
| Catch listings the live search missed | [Search refresh](#tradenode-search-refresh) |
| Put purchases into the stash, refill currency, watch gold | [Auto-stash and gold](#tradenode-auto-stash) |
| List purchases in my shop, look into my stash | [Shop listing and Show stash](#tradenode-shop) |
| Place Currency Exchange orders | [Currency Exchange](#tradenode-exchange) |
| Buy faster from distant sellers | [Speed and helpers](#tradenode-regional) |
| Run more searches at once | [Additional IPs](#tradenode-ips) |
| Know why a purchase failed | [Trade Logs](#tradenode-logs) |
| Know why so many purchases fail, and why more in the evening | [Why purchases fail](#tradenode-why-lost) |
| Know why wanted items are lost | [Wanted items](#tradenode-popular-items) |
| Know why no helper was used | [Without a helper](#tradenode-no-helper) |
| Get trading going again | [Trading stopped](#tradenode-stopped) |
| Get the account to start | [The account does not start](#tradenode-not-starting) |
| Get messages in Discord or Telegram | [Notifications](#tradenode-notifications) |
| Pay, renew, redeem a voucher | [Billing](#tradenode-subscriptions) |
| Protect my web account | [Web account security](#tradenode-security) |
| Contact support, read quick answers | [Updates, support and questions](#tradenode-help) |

<a name="tradenode"></a>

## What TradeNode is
<!-- kb: TradeNode buys from your live searches on our servers for POE2 and POE1, with your computer off; managed in the web panel. -->

TradeNode keeps your game character online on our servers and buys for you, for Path of Exile 2 and Path of Exile 1. The panel calls them **POE2** and **POE1**.

- There is nothing to install and no game client to run. You need a web browser.
- After your searches are started you can close the panel and turn the computer off.
- The POEFixer program does not have to run, and you do not need it to use TradeNode.
- The panel is at [poefixer.trade](https://poefixer.trade).

The character does not have to be online on your PC. It must not be: TradeNode signs the account in itself, and only one session can use a game account at a time.

Each game has its own subscription. A subscription runs one game account at a time. With a subscription for each game, one POE2 and one POE1 account run at the same time.

<a name="tradenode-features"></a>

### What TradeNode does
<!-- kb: TradeNode functions, all with the computer off: live searches, buying, Auto-stash, helpers, logs, schedule, notifications, exchange, shop. -->

All of this runs on our servers. Your computer can be off and the game closed.

- Signs your game account in and keeps the character online.
- Watches your live searches from the official trade site and tries to buy each new listing: the character travels to the seller, buys the item and goes home.
- Buys from distant sellers through a [helper](#tradenode-regional) near them, where one is available.
- Puts purchases into your own stash or the guild stash, keeps the backpack cells you protect and refills currency into them ([Auto-stash](#tradenode-auto-stash)).
- Stops when gold falls below your **Minimum gold**.
- Writes down every attempt in [Trade Logs](#tradenode-logs), with the result and the reason.
- Lets your saved accounts take turns by the clock ([Schedule](#tradenode-schedule)).
- Tells you about purchases and problems in Discord, Telegram or on the panel ([Notifications](#tradenode-notifications)).
- POE2 only: lists purchases in your shop and places [Currency Exchange](#tradenode-exchange) orders.

![TradeNode Purchase statistics with totals and purchases by seller city](https://i.imgur.com/Ur6KgT3.png)

TradeNode cannot promise a purchase: another buyer can always be first. It has no spending cap, so set your price limits in the searches themselves.

<a name="tradenode-does-not"></a>

### What TradeNode does not do
<!-- kb: What TradeNode does not have: crafting, radar, playing maps, Manual Buy, spending cap, proxy field, two accounts of one game. -->

- It only trades. There is no crafting, no radar or other overlay, no plugins, and it does not play the game for you. Those are functions of the [POE2Fixer](wiki_en) and [POE1Fixer](POE1Fixer) programs on your PC.
- There is no Manual Buy as in the programs. It buys only what is listed after a search was started, not what is already for sale.
- There is no spending cap.
- There is no proxy setting, and you cannot choose where an IP address is. You do not need a proxy: the account signs in from our servers, not from your connection.
- Two accounts of the same game cannot trade at the same time.

<a name="tradenode-games"></a>

### How POE2 and POE1 differ
<!-- kb: Differences between POE2 and POE1 on TradeNode: realms, trade site, shop listing, Show stash, exchange, stash tabs. -->

| Feature | POE2 | POE1 |
|---|---|---|
| Trade site for searches and POESESSID | pathofexile2.com | www.pathofexile.com |
| **Game realm** | Every realm the panel lists; **Texas (US)** is marked **Best** | **Texas (US)** |
| Listing bought items in your shop | Yes | No |
| **Show stash** | Yes | No |
| **Currency Exchange** section | Yes | No |
| **Force Teleport** | Yes | When it is offered in the panel |
| Stash tabs that can take purchases | The tabs you name | The Normal, Premium and Quad tabs you name |
| Guild stash | Yes | When it is offered in the panel |

A POESESSID copied for one game does not work for the other.

<a name="tradenode-switch-game"></a>

### Switch between POE2 and POE1
<!-- kb: How to change the game shown in the panel and move one subscription to the other game. -->

The panel shows one game at a time. To change it, open **Overview** and press **POE2** or **POE1** under **TradeNode game**. The badge next to the page title shows the chosen game.

With a subscription for each game, that is all: each game's account runs on its own.

One subscription runs one account at a time. To move it to the other game:

1. Press **Stop & release** on the running account and wait until it shows **Stopped**.
2. Choose the other game under **TradeNode game**.
3. Open **Game accounts** and press **Start** on an account of that game. The subscription switches by itself.

If the panel says that the account before it is finishing its last work, press **Start** again a few seconds later. If the message stays, see [An account is finishing its last work](#tradenode-last-work).

[Back to contents](#contents)

<a name="tradenode-first-setup"></a>

## First setup
<!-- kb: What you need and the steps from registering at poefixer.trade to the first TradeNode purchase. -->

You need: a web account, a TradeNode subscription, a game account with a character, that account's **POESESSID**, and currency and gold in the game.

<a name="tradenode-register"></a>

### Register and sign in
<!-- kb: Create the web account, confirm the email address, sign in, recover the password. -->

1. Open [poefixer.trade/account/register](https://poefixer.trade/account/register).
2. Enter your email address and a password of at least 10 characters, or press **Continue with Google**.
3. Open the link in the confirmation e-mail. It works for 24 hours.

Until the address is confirmed you cannot buy, add a game account or start one. If the e-mail did not come, look in the spam folder, then press **Send the link again** in the panel.

Cannot sign in: press **Forgot your password?** on the sign-in page. If two-factor authentication is on, you also need the code from your authenticator app or a recovery code.

The e-mail brings a link that works for one hour. Choosing a new password through it also confirms your email address, if it was not confirmed yet. You then no longer need the older confirmation e-mail: its link says "This link is no longer valid", and you can ignore that.

<a name="tradenode-prepare"></a>

### Prepare the game account
<!-- kb: What to do in the game once before TradeNode can buy: Ange, backpack, currency, gold, hideout. -->

Do this once in the normal game client, then leave the game.

1. POE2: buy one item from Ange yourself. Until that first purchase is made by hand, every purchase of the service ends as **Buy failed**.
2. Take quest items out of the backpack.
3. Put the currency your searches pay with into the backpack, or into a stash tab that TradeNode can refill it from.
4. Have enough gold. Every purchase costs gold.
5. Leave the character in its own hideout.
6. Leave the game. Only one session can use the account at a time.

The panel's **Overview** shows the same checklist for POE2. For fast purchases, also follow [these settings](#tradenode-fast-setup).

<a name="tradenode-add-account"></a>

### Add the account and start it
<!-- kb: Buy a subscription, add a game account, press Start, answer the code and character prompts. -->

1. Open **Billing**. Under **Subscription**, press **Buy 30 days for POE2** or **Buy 30 days for POE1**, or [redeem a voucher](#tradenode-vouchers).
2. On the **Overview**, choose the game under **TradeNode game**.
3. Open **Game accounts**. Under **Add a game account**, fill in **Name** (only for you), **Game account email** and **Game account password**. Signing in through Steam is not possible: the game account needs its own email and password.
4. Choose the **Game realm**. For POE2, keep **Texas (US)**, marked **Best**. A realm outside the USA makes purchases much slower, and the panel asks you to confirm it.
5. Leave **Save this password so the account can sign itself back in** ticked. Without it you type the password at every start and after every lost session.
6. Press **Add account**, then **Start**.
7. If the card shows **Code needed**, type the code the game e-mailed into **Sign-in code** and press **Send the code**.
8. If it shows **Character needed**, press the character to play.
9. Wait for **Online**.

<a name="tradenode-first-search"></a>

### Add the first search
<!-- kb: Paste the POESESSID, add a live search address, start it and check the first purchase. -->

1. Copy the **POESESSID** of the same game account. See [how to copy it](Trade-Cookies#copy). For POE2 copy it from pathofexile2.com, for POE1 from www.pathofexile.com. Stay signed in there: signing out makes the POESESSID useless.
2. Open **Trade**, open the account and paste the value into **POESESSID** in its header. Click outside the field to save.
3. On the trade site, build a narrow search with a price limit and copy its address.
4. In **Trade**, press **Add a search** (the magnifier with a plus), paste the address into **Live search address** and press **Save and close**.
5. Check [Auto-stash](#tradenode-auto-stash) and **Minimum gold**. On a new account Auto-stash is on and may use any stash tab, and **Minimum gold** is 50,000. With less gold the account is stopped.
6. Press **Start this search**. It works when it shows **Monitoring**.
7. After the first attempt, press **Trade log of this account** and read the result.

Start with one search. Add more when purchases go through.

[Back to contents](#contents)

<a name="tradenode-switches"></a>

## Turn any function on or off
<!-- kb: Table of every TradeNode switch: where it is, how to turn it on, how to turn it off. -->

Settings save by themselves unless the table says otherwise.

| Function | Turn on | Turn off |
|---|---|---|
| A game account | **Game accounts** → **Start** | **Stop & release** |
| One search | **Trade** → **Start this search** on its row | **Stop this search** |
| All searches of an account or a group | **Start every search of this account**, **Start every search in this group** | The same button while any of them runs |
| Sign back in by itself | Tick **Save this password so the account can sign itself back in**; set **Attempts after a session drop** above 0 | Set **Attempts after a session drop** to 0 |
| Schedule | **Game accounts** → **Schedule** → **Manual** or **Auto**, **Save schedule** | **Off**, **Save schedule** |
| Currency filter | **Edit this search** → **Enable currency filter** | Untick it |
| Search refresh of one search | **Edit this search** → **Also refresh this search** | Untick it |
| Own POESESSID of a group | **Group settings** → **POESESSID for this group** | **Remove this group’s POESESSID** |
| Own IP of a group | **Group settings** → **Group IP** → **Auto** or an IP | **Common IP** |
| **Force Teleport** | Tick it in the account's trade settings | Untick it |
| Auto-stash | **Deposit the backpack into the stash after buying** | Untick it |
| A protected cell | Press the cell under **Protected inventory slots** | Press an earlier cell, or **Clear all** |
| Currency in a protected cell | Right-click the cell (hold it on a phone) → choose the currency → **Apply** | Right-click → **Clear** |
| Stop at low gold | **Minimum gold** above 0 | 0 |
| Shop listing of one search (POE2) | **Edit this search** → **List the bought item in my shop** | Untick it |
| Shop listing of a group (POE2) | **Group settings** → **Shop listing for this group** | Untick it |
| Stash window (POE2) | **Show stash** in the account header | Untick it |
| Currency Exchange (POE2) | **Currency Exchange** → **Options** → **The rules run on this account**, and at least one rule on. The box is ticked at first | Untick it |
| Exchange without trading (POE2) | **Start exchange only** | **Turn trading back on** |
| A helper you bought | **Helpers** → **Use this helper for my purchases** | Untick it |
| A Super Helper slot | **Helpers** → **Use this slot for my purchases** | Untick it |
| Automatic renewal of a subscription | **Billing** → **Renew POE2 automatically from my balance**, the same for POE1 | Untick it |
| Automatic renewal of an additional IP | **Auto-renew** on the IP | Untick it |
| Messages about an event | **Notifications** → tick the event in the Discord, Telegram or pop-up column | Untick it |
| Pop-ups on the panel | **Show pop-ups on this panel** | Untick it |
| Two-factor sign-in | **Settings** → **Set up authenticator** | **Turn off two-factor** |

The helpers included in your subscription have no switch: they are used by themselves.

[Back to contents](#contents)

<a name="tradenode-easy"></a>
<a name="tradenode-overview"></a>

## Overview and statistics
<!-- kb: What the Overview page shows: game choice, checklist, Purchase statistics for 15 days, and how the numbers are counted. -->

**Overview** is the first page of the panel. It holds the **TradeNode game** choice, the state of your subscription, the setup checklist (POE2) and **Purchase statistics**.

**Purchase statistics** covers the last 15 days of the chosen game: attempts, purchases, failures, success rate, average time, where you buy, what the purchases went through, what you spent and activity by day.

How it counts:

- Listings that were skipped are not attempts.
- A purchase that another TradeNode customer made first is not counted as your failure.
- Accounts you deleted are still included.
- History you cleared with **Clear Trade Logs** is not counted.

The panel updates by itself. You do not have to reload it.

The menu: **Overview**, **Game accounts**, **Trade**, **Currency Exchange** (POE2), **Notifications**, **Billing**, **Helpers**, **Settings**, **Changelog**.

[Back to contents](#contents)

<a name="tradenode-accounts"></a>

## Game accounts
<!-- kb: How many accounts and characters: 10 accounts per game, one runs at a time, two of one game never together; add, start, stop, replace, take searches along. -->

You can save up to 10 game accounts for each game. One account of a game runs at a time, with one of its characters. With two or more, the panel shows tiles; **Runs now** marks the running one.

Two accounts of the same game never run together, also not with two subscriptions. A second subscription is for the other game: then one POE2 and one POE1 account run at the same time.

- Add another: fill in **Add a game account** again.
- Run another: press **Stop & release** on the running one, wait for **Stopped**, press **Start** on the other. Or use the [Schedule](#tradenode-schedule).
- The other one is refused because the account before it "is finishing its last work": press **Start** again after 10 seconds. Still refused after two minutes: start the account that ran last once more, with its searches off, stop it when it is **Online**, then start the one you want. [Step by step](#tradenode-last-work).
- Replace one: press **Stop & release**, then **Delete**. Its saved sign-in data is removed with it. The next account you add for this game starts with a copy of its settings, groups and searches, switched off. The POESESSID is not copied: paste the one of the new account. Check the league of the searches before you start them.
- Keep both accounts and take the searches along: [export them and import them](#tradenode-import) into the other account.
- Play another character: press **Choose a different character next time** on the running account, then **Stop & release** and **Start**. The panel asks which character to use. On a stopped account, empty the **Character** field in **Account & session** instead.
- Change the name, realm, email or password: stop the account and open **Account & session**. Changes save by themselves. A saved account needs nothing filled in there: **New game account email** and **New password** are always shown empty, and empty keeps the saved ones. Only **Name** may not be empty. If the panel says "Enter a name of 1–64 characters", reload the page and the saved name is back; until then **Start** is refused.
- Remove the saved password: stop the account and press **Forget the saved password**. After that the account cannot sign itself back in.

If **Stop & release** does nothing, or the button jumps back, reload the page and press it again.

<a name="tradenode-last-work"></a>

### An account is finishing its last work
<!-- kb: Start is refused: "The account that used your subscription before is finishing its last work". Several accounts of one game, or both games; if it stays. -->

One subscription runs one account at a time, so it passes from account to account: between your accounts of one game, and between POE2 and POE1 when one subscription serves both. Right after **Stop & release** the panel can refuse **Start** on the next account: "The account that used your subscription before is finishing its last work." It means the account that ran last, of whichever game.

This is normal for a few seconds: press **Start** again after 10 seconds. If a purchase was running when you pressed **Stop & release**, the account finishes it first, and it takes a little longer.

Still refused after two minutes:

1. In **Trade**, on the account that ran last, press **Stop every search of this account**. Otherwise its searches start buying again as soon as it is **Online**. 10 minutes after you stopped the account they switch off by themselves: leave them off then. If the account belongs to the other game, choose that game first: **Overview** → **TradeNode game**.
2. In **Game accounts**, press **Start** on that account and wait until it shows **Online**.
3. Press **Stop & release** and wait until it shows **Stopped**.
4. Press **Start** on the account you want. If the message comes once more, press **Start** again after 10 seconds.

If that does not help, write to support and name both accounts.

<a name="tradenode-account-states"></a>

### Account states
<!-- kb: What each account state means (Stopped, Starting, Code needed, Online, Failed, Blocked, Out of touch) and what to do. -->

| State | What it means | What to do |
|---|---|---|
| **Stopped** | The account is not running. | Press **Start**. |
| **Starting** | It is signing in. Usually under a minute. | Wait. |
| **Code needed** | The game e-mailed a code. | Enter it in **Sign-in code**, press **Send the code**. |
| **Character needed** | The game asks which character to play. | Press the character. The list may take a few seconds. |
| **Password needed** | The password is needed again and is not saved. | Enter it and press **Sign in**. |
| **Online** | The character is in the game. | Nothing. Searches can run. |
| **Failed** | The sign-in or the session failed. The card shows the reason. | Read the reason, check the email, password and realm, press **Stop & release**, then **Start**. |
| **Blocked** | It will not try again by itself. The card shows the reason. | Fix the reason, press **Stop & release**, then **Start**. |
| **Out of touch** | The panel lost contact with the server that runs the account. You see the last known state. | Wait: it comes back by itself. If it lasts, write to support. |

**Recent activity** on the card lists what happened. The **Session** tab shows sign-ins and disconnects, **Trade** shows purchases and stops. Notes about trading, starts and stops stay for 7 days, others for 24 hours. **Clear** empties only the tab you are on.

<a name="tradenode-relogin"></a>

### Signing back in by itself
<!-- kb: The account drops, crashes or goes offline: Automatic re-sign-in, attempts, wait, saved password, why it did not reconnect. -->

When the game session drops, the account signs itself back in. You do not have to press **Start** each time. Now and then a drop is normal: the game's servers end sessions, and after a trip that failed at the seller the account may have to sign in again too.

Two settings on the account's card in **Game accounts**, under **Automatic re-sign-in**:

- **Attempts after a session drop**: 0 to 20, 3 at first. 0 turns it off. If the account often stays offline, raise it.
- **Wait between attempts**: 3 to 120 seconds, 10 at first.

It works fully only with a saved password. A code or a character choice asked by the game still needs you: the card shows it and a **Waiting for you** message is sent.

Running searches wait as **Paused** meanwhile. If the character is not back in the game within 10 minutes, the searches are switched off and you get a **Searches stopped** message. Start them again yourself. On POE1 the time in which the account is signing itself back in does not count.

It did not come back by itself? Open **Recent activity** → **Session** on the card and look for the reason:

| Reason | What to do |
|---|---|
| All attempts were used up. The count starts again only after the account has been in the game for a minute. | Press **Start**. Raise **Attempts after a session drop**. |
| **Attempts after a session drop** is 0 | Set it above 0, press **Start**. |
| The password is not saved, or a code or a character is needed | Answer on the card. Save the password. |
| Somebody signed in to the account | Leave the game there, press **Start**. |
| The game limits sign-ins | Wait a few minutes, then press **Start** once. |
| The text says that the area's terrain was never learned | The character stands in a place the service cannot enter. In the game client, take it to its own hideout, leave the game, press **Start**. |

If it drops again and again for no reason you can see, write to support with the text and the time.

<a name="tradenode-play-yourself"></a>

### Play the account yourself
<!-- kb: How to take the game account for playing and give it back to TradeNode. -->

1. Press **Stop & release** and wait for **Stopped**.
2. Play. Your searches wait as **Paused**.
3. Leave the game and press **Start**.

If the account is back in the game within 10 minutes, the searches go on. Otherwise they are switched off and you start them again.

If you sign in to the game without stopping the account first, the game ends the TradeNode session, and a purchase in progress can be lost. With a schedule on, **Stop & release** holds only until the next window starts.

[Back to contents](#contents)

<a name="tradenode-schedule"></a>

## Schedule
<!-- kb: Sign accounts in and stop them at set times every day: Off, Manual, Auto; limits, badges, what happens on failure. -->

The **Schedule** card in **Game accounts** starts and stops your accounts of the chosen game at set times, every day. Times are in your browser's time zone.

1. Choose the mode: **Off**, **Manual** or **Auto**.
2. **Manual**: press **Add a window** for an account and choose **From** and **To**. A window lasts at least 30 minutes, may pass midnight, and an account can have up to 6.
3. **Auto**: the day is split evenly between the accounts, from 00:00. Change the order with the arrows. Untick **Takes part** to leave an account out.
4. Press **Save schedule**. It takes effect within a minute. **Undo changes** drops what you have not saved.

An account must be marked **Ready**. If it shows **Sign in once first**: save its password, press **Start** by hand, enter the code, choose the character, wait for **Online**, then stop it.

Good to know:

- **Stop & release** holds until the next window starts.
- During a window you cannot start another account of the same game by hand.
- An account started by hand in free time runs until the next window.
- With one subscription, POE1 and POE2 windows cannot overlap, and **Auto** takes the whole day.

<a name="tradenode-schedule-failed"></a>

### A scheduled sign-in failed
<!-- kb: Reasons for "Scheduled sign-in failed" and what to do for each. -->

You get the message **Scheduled sign-in failed**. Nothing else starts in that window. The next account starts at its own time.

| Reason | What to do |
|---|---|
| No saved password | Save the password on the account's card. |
| Not online within 10 minutes | Open the card: a code, a character or a password may be needed. The account waits for your answer until the window ends. |
| The sign-in ended | Read the reason on the card, fix it and press **Start** by hand once. |
| The subscription is not active or is frozen | See [Billing](#tradenode-subscriptions). For this reason no message is sent: the **Schedule** card shows it. |
| The subscription is used by the other game | Stop the other game's account, move the windows apart, or add a subscription for this game. |
| The previous account was still stopping, or the server could not take it | The schedule keeps trying while the window lasts. If the account still does not come online, press **Start** by hand. If it repeats, write to support. |

[Back to contents](#contents)

<a name="tradenode-searches"></a>

## Searches and groups
<!-- kb: Add, start, group, filter, move, export and import live searches in the TradeNode Trade section. -->

Everything here is in **Trade**, in the panel of the game account. Buttons are icons: hold the pointer over one to see its name. Settings save by themselves.

<a name="tradenode-add-search"></a>

### Add and start a search
<!-- kb: Which addresses are accepted, how to add, start, edit and remove a search. -->

1. Press **Add a search** and paste the address into **Live search address**.
2. Optional: **Description** (only you see it) and **Group**.
3. Press **Save and close**, then **Start this search**.

Accepted addresses:

| Game | Address |
|---|---|
| POE2 | `https://pathofexile2.com/trade/search/poe2/<league>/<search>` |
| POE1 | `https://www.pathofexile.com/trade/search/<league>/<search>` |

- The trade site of Path of Exile 2 has moved to pathofexile2.com. An address copied from the old one (www.pathofexile.com/trade2) is still accepted, but a POESESSID from there is not: see [POESESSID](#tradenode-poesessid).
- The league in the address must be the league of your character.
- A search of one game cannot be added to an account of the other.
- If the panel says the address is too long, remove some filters on the trade site and copy the new address.
- A search starts only while the character is **Online**.
- **Edit this search** changes it, **Log for this search** shows its attempts, **Remove this search** deletes it.

Keep each search narrow and set the price limit on the trade site. There is no spending cap.

<a name="tradenode-same-item"></a>

### Two searches find the same item
<!-- kb: The same item in two searches or groups: no double purchase, no second trip; what happens to items that appear during a purchase. -->

They do not disturb each other, and nothing is bought twice. An account goes for one item at a time. The search that reports the item first starts the trip, and the same item from another search is ignored. You do not have to delete one of them.

An item that appears while the account is busy with another purchase:

- POE2: the newest one is kept and tried as soon as the account is ready again, if only a few seconds have passed. The others are skipped.
- POE1: it is skipped.

So fewer, narrower searches leave the account free for the items you want most.

<a name="tradenode-limits"></a>

### How many searches
<!-- kb: Limits: 20 running searches per IP and per POESESSID, 180 saved per account, 8 additional IPs, 10 groups with an own POESESSID, 100 groups. -->

- 20 searches run at once on each IP address, and 20 with each POESESSID. Your subscription brings one IP address.
- To run more, a group needs both an [additional IP](#tradenode-ips) and its own POESESSID. One without the other does not help.
- An account keeps up to 100 groups. Up to 10 of them can have their own POESESSID.
- The panel shows how many searches the account can keep, as "… of … searches", under the list. Stopped searches count too. It is the number you can keep, not the number that runs at once. You do not have to fill it: a few good searches are enough. An account can keep up to 180 searches. An account that has more keeps them all, but you can add a new one only when fewer than 180 are left.
- One customer can have up to 8 additional IPs.

The trade site itself allows about 20 live searches for each POESESSID. A live search open in your browser with the same POESESSID takes one of these places: close it.

<a name="tradenode-poesessid"></a>

### POESESSID
<!-- kb: Paste or replace the POESESSID; POE2 needs the one of pathofexile2.com, not pathofexile.com; POESESSID refused; group key, red key. -->

The POESESSID in the account's header must belong to the same game account that TradeNode signs in. Copy only the value: see [how to copy it](Trade-Cookies#copy).

- For POE2 copy it from pathofexile2.com, for POE1 from www.pathofexile.com.
- The trade of Path of Exile 2 moved from www.pathofexile.com to pathofexile2.com. A POESESSID of the old site does not work for POE2 any more: searches or trips end as **POESESSID refused**. Sign in on pathofexile2.com, copy a new one, and paste it into the account's header and into every group that has its own.
- Click outside the field to save. The eye button shows the saved value. Clearing the field removes it.
- Stay signed in on the trade site in the browser you copied it from. Signing out there ends the POESESSID.
- If the trade site refuses it later, for example after a game update, sign in there again and copy a new one.

A group can have its own POESESSID, from another trade account: open **Group settings** and paste it into **POESESSID for this group**. The group's live searches use it. Purchases are always made by the game account that is signed in. **Remove this group’s POESESSID** clears it; the panel warns first if searches would stop.

A grey key in the group's header means it has its own POESESSID. A red key means the trade site refused it: paste a fresh one and start the group again. See also [Group POESESSID](Trade-Cookies#group-poesessid).

<a name="tradenode-groups"></a>

### Groups
<!-- kb: Create, name, reorder, start, stop and delete search groups; what Group settings holds. -->

- **Add a group** creates one. Names must differ.
- **Start every search in this group** starts all its searches. While any runs, the same button stops them.
- Drag a search onto a group's header to move it, or onto **Ungrouped** to take it out. Drag a group by its grip to reorder.
- **Group settings** (the gear) holds **Name**, **POESESSID for this group**, **Group IP** when you have an additional IP, **Shop listing for this group** (POE2), **Export group** and **Delete group and its searches**.
- Deleting asks once more: **Delete group** deletes the group with its searches, **Keep it** cancels.

<a name="tradenode-currency-filter"></a>

### Currency filter
<!-- kb: Buy only for chosen currencies and price ranges: Enable currency filter, Min, Max, Apply. -->

1. Open **Edit this search** and tick **Enable currency filter**. The first time, read the warning and press **I understand**.
2. Press **+ Add currency** for each currency you pay with, up to 8.
3. Set **Min** and **Max**. 0 means no limit. Both ends are included.
4. Tick **Apply** on each row you want to use.

An item priced in a currency without a ticked row is not bought. The search still receives those offers, so this does not replace the filters of the trade site: a search that is too wide can still be **Rate limited**.

The filter does not slow the trip to the seller: the price comes with the offer, which TradeNode reads in any case. An offer that the filter refuses still takes the time of that read, though, and the next offer of the same account waits meanwhile. So set your price limit in the search on the trade site as well, and keep this filter as a safeguard.

To turn it off, untick **Enable currency filter**.

<a name="tradenode-force-teleport"></a>

### Force Teleport
<!-- kb: What Force Teleport does when on and off, whether it still works on TradeNode, two travel requests, the ban risk. -->

**Force Teleport** is a checkbox in the account's trade settings. A new account has it ticked. On POE1 it appears only when it is offered. TradeNode still has this function.

- **Off**: the character asks for an ordinary trip. If the game answers that another buyer is already buying the item, it asks once more and goes anyway. The log then shows **Travel requests: 2**.
- **On**: it asks to go anyway at once, without the ordinary request.

So such items are tried in both cases. It does not make the item yours: the first buyer usually has it. Turning it off does not get you more items either: in our data we saw no difference.

The risk is yours. The POEFixer program warns about the same function: it can lead to a permanent ban of the game account.

<a name="tradenode-search-refresh"></a>

### Search refresh
<!-- kb: Search refresh: one search per IP is also repeated by TradeNode to catch listings the live search missed; how to turn it on, its marks, its limits. -->

A live search hears a listing only at the moment the trade site announces it. With search refresh TradeNode also repeats the search by itself, as if you pressed Search on the trade site, every few seconds to a minute, and buys the listings that have just appeared.

- It is a second look, not a faster one. The live search stays on and still hears most listings first. Refresh catches the ones it missed.
- Only new listings are bought: those listed in the last few minutes. What was already listed when refreshing started is skipped.
- After a break of more than 10 minutes (a wait, or the account out of the game) it starts again. What was listed during the break is skipped too.
- The search keeps its place among the 20 running searches. Refresh takes no extra place.
- The [currency filter](#tradenode-currency-filter) of the search applies to these listings too.

Turn it on:

1. Open **Edit this search**.
2. Tick **Also refresh this search**. It saves by itself.
3. Start the search and the account, if they are stopped. Refresh runs while the character is in the game.

One search on each IP address can be refreshed, because the trade site limits how often a search may be repeated:

- Ungrouped searches and groups without their own IP use the IP of your subscription, so they have one refreshed search between them.
- Each group with its own [additional IP](#tradenode-ips) can have one more.
- Ticking the switch on another search of the same IP moves refresh to it. The line under the switch names the search that has it now.
- TradeNode chooses how often to check from the limits the trade site states, and slows down by itself. You cannot set this.
- Searching the trade site in your browser with the same account uses the same allowance. The checks get slower while you do.
- A narrow search works best: each check sees only the 100 newest listings of the search.

A refreshed search has a mark under its state. Hold the pointer over the mark to read more. When refresh waits or fails, the line under **Also refresh this search** says why too.

| Mark | What it means | What to do |
|---|---|---|
| "every 12 s", green | Refresh is checking, about that often. The mark also shows the last check, how many new listings were found and how many were bought. | Nothing. |
| The same, yellow | Something else is using the searches of this IP or POESESSID on the trade site, for example a browser tab. The checks are slower. | Close trade site tabs that use this account. |
| **Refresh** | It is starting, the search is stopped, or the account is out of the game. | Start the search and the account. |
| **Refresh paused** | The account cannot buy right now. Or the trade site limits how many listings can be opened, and the live search goes first. | Nothing. It continues by itself. |
| **Refresh waits** | The trade site asked to slow down. The mark says when the checks continue. | Wait. Stopping and starting does not make it shorter. |
| **Refresh failed** | Refresh is not working. The mark says why. | See below. |

**Refresh failed**, by what the mark says:

- The trade site did not accept this search, or the link is in an old format: open the link on the trade site, press Search there, and paste the new address into **Live search address**.
- The trade site refused the search request: it retries by itself. If it lasts, paste a fresh [POESESSID](#tradenode-poesessid).
- The trade site is not answering search requests: it retries by itself.
- The search is not connected: look at the state of the search in [Search states](#tradenode-search-states).

The same problems are written to **Recent activity** → **Trade** on the card of the account, and so is each new listing it goes to buy.

The switch is grey when it cannot be turned on. The line under it says why:

- "Your trade node needs an update for search refresh": the server of your account is being updated. Try again later.
- "Search refresh is switched off for now": we have turned it off for everybody for a while. Your choice is kept and works again afterwards.
- "Search refresh is not available for Path of Exile 1 yet": it works for POE2 only for now.

<a name="tradenode-import"></a>

### Export and import searches
<!-- kb: Keep your searches (links) when you change the game account, or bring them from POEFixer; what the file holds and what it does not. -->

Searches belong to one game account. To take them to another one, export them there and import them here. You do not have to add them by hand.

1. In **Trade**, on the old account, press **Export all groups and searches**. A file is saved. Do this before you delete an account.
2. On the new account press **Import searches**, choose the file and press **Import**.
3. Paste the POESESSID of the new account into its header, and again into each group that had its own.
4. Check the leagues, then start the searches.

The file holds the groups, the addresses of the searches, their descriptions and their currency filters. It does not hold a POESESSID, the shop listing, the IP of a group, the Auto-stash settings or the counters.

- **Export group** saves one group only.
- **Import searches** also takes pasted text, including the text that POEFixer's own export copies.
- Searches the account already has, and searches of the other game, are skipped.
- Imported searches are stopped. Start them yourself.
- An import that would go over the account's limits is refused. Import fewer.

<a name="tradenode-counters"></a>

### Counters
<!-- kb: What travel, bought, failed and success rate mean on a search row, and how to reset them. -->

Each search, group and account counts trips, purchases and failures. The success rate is purchases divided by trips. **Clear this search’s counters** and **Clear these totals** reset them: press twice. This does not touch Trade Logs.

<a name="tradenode-search-states"></a>

### Search states
<!-- kb: What each live search state means (Paused, Idle, Monitoring, Rate limited, POESESSID refused...) and what to do. -->

| State | What it means | What to do |
|---|---|---|
| **Monitoring** | The search is live and waits for listings. | Nothing. |
| **Buying** | A purchase is running. | Nothing. |
| **Connecting** | It is connecting. Several searches connect one after another, a few seconds apart. | Wait. |
| **Reconnecting** | The trade site dropped the connection. | Wait, it reconnects by itself. |
| **Paused** | The character is not in the game, or is just returning. | Start the account if you stopped it. After 10 minutes the search is switched off. |
| **Idle** | The search is on, but trading is held or the character is out of the game. | Read the banner above the searches: [Trading stopped](#tradenode-stopped). |
| **Waiting for a free slot** | The trade site refused one more live search with this POESESSID. | Close live searches with it in browser tabs and other programs. The search starts by itself. |
| **Rate limited** | The trade site asked to slow down. The wait can last up to about an hour. | Wait. Restarting the searches does not make it shorter. Use fewer and narrower searches. |
| **POESESSID refused** | The trade site did not accept the POESESSID. | Copy a fresh one, paste it in the header or in the group, start the search again. |
| **No POESESSID** | Neither the account nor the group has one. | Paste it. |
| **Search not found** | The trade site does not know this search, often after a league ended. | Open the address in your browser. Make the search again and paste the new address. |
| **Address unavailable** | The group's IP address cannot be used now. | In **Group settings**, set **Group IP** to **Auto** or another IP. If it repeats, write to support. |
| **Connection error** | The connection failed. | Wait, it tries again. If it lasts, write to support. |
| **Stopped** | The search is off. | Press **Start this search**. |

The word at the top of the account sums it up: **Buying** means that trading is on, not that a purchase runs at this moment. **Held** and a red **Stopped** have a banner that says why.

The searches show **Monitoring**, but few items come: open one of them on the trade site as an ordinary search. If new items appear there all the time, the trade site is passing on only a part of them to live searches. This happens at times, to everybody. Leave the searches running, it ends by itself. [Search refresh](#tradenode-search-refresh) gives one search on each IP a second look at such times.

The trade site restarts its live searches from time to time, often once a day around 03:00 UTC. Then all searches lose the connection together, and many show **Rate limited** for about an hour. They come back by themselves. A new POESESSID, or stopping and starting, does not make it shorter.

[Back to contents](#contents)

<a name="tradenode-auto-stash"></a>

## Auto-stash and gold
<!-- kb: Put purchases into the stash by itself, protect cells, refill currency, use the guild stash, stop at low gold. -->

These settings are in the account's **Auto-stash** block in **Trade**. A change applies without stopping the account.

A new account starts with Auto-stash on: it deposits when the backpack is over 10 %, no tab is named, and **Use any tab with room** is chosen. So purchases can land in any of your tabs until you name yours. If you deleted an account of this game before, the new one has the settings of that account instead.

<a name="tradenode-stash-setup"></a>

### Turn Auto-stash on
<!-- kb: Set up the deposit: the tick, backpack percent, target tabs, full tabs; best value for Wait between items; Give a purchase this long to confirm. -->

1. Tick **Deposit the backpack into the stash after buying**.
2. Set **Deposit when the backpack is over**, from 10 to 80 %.
3. Under **Deposit into**, choose **Your own stash** or **The guild stash**.
4. Add the tab names, in the order to use them, in **Deposit into these stash tabs**. Up to 20 names in each list. Type them as in the game.
5. Under **When the target tabs are full**, choose **Stop and tell me** or **Use any tab with room**.

The character goes home after every purchase. The deposit happens there.

To turn it off, untick the first box. Bought items then stay in the backpack, and trading stops when it has no room for the next item.

Two more settings:

- **Wait between items**: 30 to 1000 ms between two stash moves, 100 at first. Leave it at 100. It does not slow the purchase itself, but nothing is bought while the account puts items away, so a higher value costs time. A lower one saves very little.
- **Give a purchase this long to confirm**: 1 to 60 seconds, 10 at first. It also limits the wait for the seller's shop to open, which is never shorter than 3 seconds. It applies with Auto-stash off too. If purchases end as `purchase_timeout` and the opened row shows **Buy attempts** 1 or more, raise it. When no shop appeared, a longer time does not help.

<a name="tradenode-protected-cells"></a>

### Keep and refill currency in the backpack
<!-- kb: Protected cells: keep and refill currency, choose refill tabs, why an item stays in the backpack, what happens when a refill tab is empty. -->

Protected cells are never deposited. Use them for the currency your searches pay with.

1. Under **Protected inventory slots**, press a cell. It and all cells before it are protected, column by column. Up to 48 cells; twelve cells at the lower right always stay free for purchases.
2. On POE1, first name the refill tabs (step 4).
3. Right-click a protected cell (on a phone, hold it), choose the currency from the list, enter the amount and press **Apply**. The cell is refilled when it holds less than this amount. 0 means: only when it is empty.
4. Under **Refill protected cells from**, choose the stash, and name the tabs in **Refill currency from these tabs**.

- Yellow: the cell waits for its currency. Green: the currency is there.
- Other stacks of the same currency in the backpack go back to the refill tab.
- The protected cells before it that have no currency yet get the same currency and amount. If one of them has to stay without a currency, right-click it and press **Clear**.
- A protected cell without a currency is left alone. Use this for a quest item that has to stay. Anything else that lands there stays too, also an item that covers only one such cell. That is the usual reason why a bought item is not put away. So give all other protected cells a currency.
- A cell that still holds some currency never stops trading, also when it is below your amount and the refill tabs have no more. Trading stops only when a cell is empty and no refill tab holds its currency.
- **Clear** in the same window removes the currency from the cell. **Clear all** removes the protection of all cells.

<a name="tradenode-guild"></a>

### Guild stash
<!-- kb: Rules for depositing into and refilling from the guild stash on POE2 and POE1. -->

- Tab names must match exactly.
- Your guild rank must allow adding items to the tab, and taking them for a refill.
- Tabs that take only one kind of item, such as currency or essence tabs, are not used for deposits.
- With **Use any tab with room**, items never go to a guild tab you did not name. When the named tabs are full they go to your own stash.
- A deposit into the guild stash cannot be undone by the service. Others in the guild can take the items.
- POE1: currency is refilled only from a guild Currency tab. If the guild stash cannot be used, trading stops; nothing goes to your own stash instead. The guild choices appear only when they are offered.

<a name="tradenode-poe1-tabs"></a>

### Stash tabs on POE1
<!-- kb: Which POE1 tab types take purchases, and the risk of public Quad and Premium tabs. -->

- Purchases go only into Normal, Premium and Quad tabs. Other kinds are never used.
- With **Use any tab with room**, your other Normal tabs are used first, then Quad tabs. A Premium tab is used only when you name it.
- Warning: a public tab puts what lands in it up for sale at that tab's price. Make such tabs private, or choose **Stop and tell me**.

On POE2, **Use any tab with room** can put an item into a tab for one kind of item. If you do not want that, choose **Stop and tell me**.

<a name="tradenode-gold"></a>

### Minimum gold
<!-- kb: The account stops when gold falls below Minimum gold; how to continue and how to turn it off. -->

**Minimum gold** in the same block protects your last gold. It is 50,000 at first. When the balance falls below it, the account is stopped and you get a message.

To continue: get gold on the character in the game and press **Start**, or lower **Minimum gold** and press **Start**. 0 turns it off.

If the balance is shown as unknown, the service is still waiting for it. This does not mean the gold is zero.

[Back to contents](#contents)

<a name="tradenode-shop"></a>

## Shop listing and Show stash
<!-- kb: POE2 only: list bought items in your shop at a fixed price, and look into Stash, Guild and Sale tabs from the panel. -->

Both work on POE2 only.

<a name="tradenode-shop-listing"></a>

### List what is bought in my shop
<!-- kb: Turn shop listing on for one search or a group: price, currency, up to 10 shop tabs, Ange in the hideout. -->

Ange must be in your hideout.

For one search: open **Edit this search**, tick **List the bought item in my shop**, set the price and its currency, add shop tab names if you want, press **Save and close**.

For a group: open **Group settings** and use **Shop listing for this group**. Under **Apply to these searches** untick the searches to leave out. A search with its own rule uses its own.

- The price is a whole number from 1 to 99,999,999.
- You can name up to 10 shop tabs. They are tried in order, then any other shop tab with room.
- If every shop tab is full or the listing fails, the item goes to your stash.
- The game locks a listed item for a few minutes.

To stop listing, untick the same box. Items already listed stay in the shop.

If items are not listed: check that Ange is in the hideout, that a shop tab has room, and that the tab names match. **Notifications** has the events **Item listed in your shop** and **Shop listing problems**.

<a name="tradenode-show-stash"></a>

### Show stash
<!-- kb: Look into the stash, guild stash and shop tabs from the panel; when it can load. -->

Tick **Show stash** in the account's header. A window opens with **Stash**, **Guild** and **Sale**. Choose a tab to see what is in it.

A tab loads only while the character is in its hideout and has nothing else to do. A purchase goes first, so it can take a while. You can only look: nothing can be moved from the panel. Untick **Show stash** to close it.

[Back to contents](#contents)

<a name="tradenode-exchange"></a>

## Currency Exchange
<!-- kb: POE2 only: rules that place, relist and collect orders on the in-game Currency Exchange. -->

The **Currency Exchange** section (POE2 only) places orders on the in-game Currency Exchange by your rules, collects what is filled and puts it into the stash. Changes save by themselves. The POEFixer program has a similar page of its own, described [in its guide](wiki_en#currency-exchange); the two do not share settings.

The character must stand in a hideout that has an NPC with the Currency Exchange.

<a name="tradenode-exchange-rules"></a>

### Make a rule and start
<!-- kb: Add a Sell, Buy or Flip rule, set the price and amount, and run it with trade or alone. -->

1. Open the account in **Currency Exchange** and press **Add rule**.
2. Choose the kind: **Sell**, **Buy**, or **Flip** (buy, then sell what arrived at a higher price).
3. Choose the item and what it is **Paid in**.
4. Set **Amount per order** and, if you want, **Limit per day**. 0 is no limit. The limit counts what was traded, and the last order of the day is only as large as what is left.
5. Set the price: **Market percent** or **Exact price**. With a percent you can also set **Lowest price** and **Highest price**.
6. For a Flip set **Spread, %**. It must be above 0. It is the least the sale asks: when the market has risen, it asks more.
7. Optional: **Add a time window** to run the rule only at certain hours, up to 4 windows. A rule that closes its order at the end of a window places nothing in the last 15 minutes of it (less in a window shorter than an hour).
8. Read the sentence under the form: it says what will be placed. Press **Done**.
9. Check in **Options** that **The rules run on this account** is ticked. It is at first.

An account can have up to 30 rules. **Edit** changes a rule, **Remove** and then **Remove rule** deletes it. Orders it placed stay listed.

To run the exchange without buying items, press **Start exchange only**. It turns the rules on, stops buying from searches and starts the account. **Turn trading back on** brings the buying back. Any change to your searches does it too.

<a name="tradenode-exchange-options"></a>

### Options
<!-- kb: Every option of the Currency Exchange section: gold reserve, market check, relisting, collecting, stash tabs. -->

| Option | What it does |
|---|---|
| **The rules run on this account** | The main switch. |
| **Run together with trade** | On: orders are placed in the gaps between purchases, and a purchase goes first. Off: rules run only while buying is off. |
| **Check the market on a schedule** | Reads market prices every 1 minute to 24 hours, 5 minutes at first. |
| **Gold reserve** | No order takes your gold below it, or below **Minimum gold** plus 50,000. It is 100,000 at first. |
| **Daily gold limit** | The most gold spent on fees in a day. 0 is no limit. |
| **Slots to keep free** | Order slots left for you. |
| **Price guard, %** | An order this much worse than the market is not placed. 10 at first. |
| **Relist an order when the market moves** | Off at first. Closes and places an order again. Closing an order loses its gold fee. |
| **Also sell currency kept in protected cells** | Allows selling the currency you keep for purchases. |
| **Collect filled orders by itself** | On at first. Off: press **Collect** yourself. A Flip sells only what was collected. |
| **Also collect orders placed by hand** | On at first. Includes the orders you placed in the game. |
| **Deposit right after collecting** | Off at first: items wait for the next stash visit. |
| **Stash tabs, one per line, in order** | Where the results go. Then the Auto-stash tabs, then any tab. |

Under **Orders**, **Collect** takes what is filled and **Close** ends an order. The gold fee of a closed order is not returned. The rule of an order you close, here or in the game, waits until you edit the rule or switch it off and on, so that no second gold fee is paid.

<a name="tradenode-exchange-waiting"></a>

### The exchange does not place orders
<!-- kb: What the exchange status words mean (No free order slot, Gold at the reserve, No exchange NPC...) and what to do. -->

The line on the card and the word on each rule say why.

| The panel says | What to do |
|---|---|
| The rules are switched off | Tick **The rules run on this account**. |
| No rule is on | Turn on or add a rule. |
| Run together with trade is off | Tick **Run together with trade**, or press **Start exchange only**. |
| Waiting for the session | Start the account and wait for **Online**. |
| Waiting: not in a hideout | The character must be in a hideout. Start it from there. |
| No exchange NPC in the hideout | Place the NPC in your hideout in the game. The exchange goes on as soon as one stands there. |
| No free order slot | Collect or close an order, or lower **Slots to keep free**. |
| Gold at the reserve | Get more gold, or lower **Gold reserve** or **Minimum gold**. |
| Daily gold limit reached, Daily limit reached | Wait for the next day or raise the limit. |
| Price too far from the market | Change the price, or **Price guard, %**. |
| This price cannot be listed | Change the price or the amount a little. |
| No market price yet | Wait for the next check, or use **Exact price**. |
| Kept for purchases | The currency is in protected cells. Allow it with **Also sell currency kept in protected cells**. |
| No room in the backpack, No stash tab has room | Free space in the backpack or the stash tabs. |
| Paused for a while | Wait, it goes on by itself. |
| You closed its order | Edit the rule, or switch it off and on, to let it place again. |
| Its order ended outside the exchange | Sell what it bought yourself, then switch the rule off and on: it starts again with a buy. |
| Waits for your open order on this pair | Close or collect that order, and the rule goes on. |
| At this amount the sale would ask far more than the spread | Buy more per order. |
| Waiting for its items to be collected | Press **Collect** under **Orders**, or tick **Collect filled orders by itself**. |
| Its time window is about to end | Nothing: the rule goes on in its next window. |
| Paused by the service | The exchange is off for everybody for now. Wait: your rules are kept. |

If you changed the rules in two browser windows, the panel asks which to keep: **Keep mine** or **Use the saved rules**.

[Back to contents](#contents)

<a name="tradenode-regional"></a>

## Speed and helpers
<!-- kb: What helpers do, when one is used and when the main server buys, who gets a place, what you can do to buy faster. -->

A purchase is a short talk with the game server where the seller's hideout is. When that server is on another continent, every step takes longer.

A **helper** is one of our servers placed near the game servers of a region. When the seller is far away, the helper nearest to the seller makes the purchase. You do not have to press anything.

- Helpers included in your subscription are used by themselves, on both games.
- When all places of the included helper are taken at that moment, or none is near the seller, the purchase is made from the main server. Nobody has priority: who comes first gets the place.
- With a Personal helper you have your own place in the city you chose and do not wait for a free one.
- A seller close to the main server is bought from directly. That is normal and not slower.
- A helper makes a purchase faster. It cannot guarantee it: another buyer can still be first.

What you can do for speed:

- Keep the **Game realm** at **Texas (US)**.
- Keep searches narrow, so the account is not busy with items you do not need.
- Follow the [checklist for the fastest purchases](#tradenode-fast-setup), first of all protected cells with currency and no guild.
- Look at **Trade Logs**: open a row to see the time of every stage.

<a name="tradenode-fast-setup"></a>

### Settings for the fastest purchases
<!-- kb: How to buy faster, slow purchases, most important first: protected cells with currency, no guild, few stash tabs, NPCs, friends, no equipment, low level. -->

Every purchase is a trip to the seller and back home. The less the game has to load on the way, the faster the purchase. These settings are required for fast purchases, the most important first. Points 1 and 2 matter most.

1. **Protected inventory slots** with currency. Protect cells and pin the currency your searches pay with: [how to do it](#tradenode-protected-cells). The currency is then already in the backpack when an item appears. As the amount, enter a full stack, not a part of one.
2. No guild. The character must not be in a guild, otherwise the game loads the guild's stash on every trip. Deposit into and refill from your own stash.
3. As few stash tabs as possible. One Quad tab for the items and one Currency tab for the currency are enough.
4. As few NPCs in the hideout as possible. Ange does not have to be there either: a hideout without her is good too. She is also the NPC with the Currency Exchange, so you need her only for [shop listing](#tradenode-shop-listing) or [the exchange](#tradenode-exchange). The stash has to stay.
5. An empty friends list, or as few friends as possible.
6. No equipment on the character. Do not leave it in the backpack either: purchases need the room.
7. A low-level character. The lower the level, the better. Best is a separate character made only for TradeNode.

<a name="tradenode-helpers"></a>

### Helpers you can buy
<!-- kb: Buy a Personal helper or Super Helper slot; setting up takes half an hour; switch off, renew, replace, cancel; status words. -->

They are in **Billing** under **Optional services**, when they are offered. The panel shows the cities and the price. They serve your POE2 and POE1 accounts alike. Add a game account before you buy one. A Super Helper slot also needs an active subscription.

- **Personal helper** (tabs **Service 1** and **Service 2**): serves you in the city you choose, from an IP address only your game accounts use. One for each city. Its 30 days start when it shows **Ready**. Setting it up can take half an hour: that is normal, just wait. If it cannot be set up, the price goes back to your balance and you can try again an hour later, or the card asks you to write to support.
- **Super Helpers** (**Best speed**): a slot on a fast helper in a city. It starts when it is paid and lasts 30 days. When it is busy, the purchase is made the usual way.

In that city your purchases go through what you bought instead of the included helper.

**Helpers** in the menu lists what you have:

- **Use this helper for my purchases** / **Use this slot for my purchases**: untick to stop using it, tick to use it again. It takes about a minute. The paid time keeps running.
- With a Personal helper and a Super Helper slot in one city, choose there which of the two is used.
- **Add renewal to basket**: renews it for 30 days, added to the time that is left. Finish the payment in **Billing**.
- **Cancel service**, for a slot **Cancel**: ends it. Nothing is refunded.
- **Renew automatically from my balance**: renews 24 hours before the end if the balance is enough.

To replace a Personal helper, open **Billing** → **Optional services** and press **Replace my helper** at the same city. The new one costs the full price. The old one works until the new one is ready. Nothing is refunded for the old one.

| Status | What to do |
|---|---|
| **Awaiting payment** | Finish the payment in **Billing**. |
| **Queued**, **Setting up** | Wait. The paid days have not started. |
| **Ready**, **Active** | It works. |
| **Grace** | The paid time of a slot is over. It still works for 24 hours. Renew it. |
| **Expired** | It no longer works. A Personal helper can still be renewed for a short time: the card shows until when. A slot has to be bought again. |
| **Needs attention** | Write to support. |
| **Ended**, **Cancelled**, **Deleted** | It is gone. Buy a new one if you need it. |

If a service cannot be bought, the panel says why: sales are paused, everything is sold, you need an active subscription, or the city opens again soon. If nothing is said, ask support.

<a name="tradenode-no-helper"></a>

### A purchase did not use a helper
<!-- kb: "Do helpers work at all?" Why Trade Logs show Node or a dash: seller close, other city, no free place, failed trip, helper off. -->

This is often normal and does not mean that helpers are broken. Reasons:

- The purchase ended before the character was in the seller's hideout: the item was already sold, or the hideout did not let the character in. Such a row shows a dash, or **Node** on a failed trip. This happens most with items that many buyers want. A helper changes nothing there.
- The trip failed at the seller's door: **Hideout loading** in the opened row says `timeout` or `failed`. The row then shows **Node** even if a helper had taken the trip.
- The seller is close to the main server, or no helper is near the seller. A helper you bought is for its own city, not for every city of that country.
- All places of the included helper were taken at that moment.
- Your own helper is switched off, still being set up, or under maintenance for a few minutes. Look in **Helpers**.
- The seller is on a new game server that the service does not know yet.

There is no switch for "go home after every purchase" any more. Every account does it, and helpers need nothing else from you.

If purchases in the city of a helper you bought keep showing **Node**, although the helper is **Ready** and in use, write to support with two or three **Case** numbers.

[Back to contents](#contents)

<a name="tradenode-ips"></a>

## Additional IPs
<!-- kb: Where to buy an additional IP, what it brings (20 more searches with an own POESESSID), sold out, use it for another account. -->

An additional IP lets 20 more searches of one group run at once. The group also needs its own POESESSID; without one the IP brings nothing. It does not make purchases faster.

One POE2 search on each IP can also use [search refresh](#tradenode-search-refresh), so a group with its own IP can have a refreshed search of its own.

You buy it in **Game accounts**, under **Additional IPs**. If the panel says "The IP address limit has been reached", all are sold and none can be bought now. Nobody can say when one is free again: look later. One customer can have at most 8 additional IPs; the IP that comes with the subscription does not count.

1. In **Game accounts**, under **Additional IPs**, press **Buy an IP**. It is paid from your [balance](#tradenode-balance). **Billing** → **Optional services** → **Main Node** sells the same.
2. Wait until it is ready, usually a few minutes. Its paid time starts then. If it cannot be set up, the price returns to your balance.
3. In **Trade**, open the **Group settings** of a group. Set **Group IP** to **Auto** or to that IP.
4. Paste the group's own POESESSID into **POESESSID for this group**.
5. Start the group.

The IPs belong to your web account, not to one game account. If you change to another game account of the same game, start that account first, then choose the IP in its groups.

<a name="tradenode-ip-blocks"></a>

### Blocks of IPs
<!-- kb: Several additional IPs bought together: the same as single ones, renewed and cancelled as a whole. -->

An IP of a block works exactly like a single one. Only the payment differs. Several IPs can be sold together as one block, when it is offered. The panel shows the sizes and the price. A block is renewed and cancelled as a whole. Its IPs are shown with two numbers, for example IP 3.1 and IP 3.2. Each can go to another group.

<a name="tradenode-ip-manage"></a>

### Game, renewal and cancelling
<!-- kb: Choose the game of an IP, Split it, Auto-renew and a low balance, Renew, Cancel, expiry messages, what happens when it ends. -->

- **Game**: **POE2**, **POE1** or **Split**. With **Split**, enter how many of the 20 searches each game gets and press **Save**. The panel says which searches the change stops.
- With one subscription, the IP serves the game your subscription is used for.
- **Auto-renew** pays from the balance 24 hours before the end. It is tried once for each term: if the balance is too low, the IP is not renewed and you are told. Top up and press **Renew** yourself. The switch stays on for the next term.
- **Renew** pays one more term now. It is added to the time that is left.
- After the end the IP works a little longer: the card and the message about the end of the term show until when. If you renew in that time, the new term counts from the old end. After it the group goes back to the common IP, and searches that do not fit there are stopped.
- You get a message a few days before the end if **Auto-renew** is off ("Additional IP expires soon"), when an automatic renewal failed, and when the term has ended. It comes by e-mail, and also to Discord, Telegram and the panel pop-ups if **Billing and service problems** is ticked for them in [Notifications](#tradenode-notification-events).
- **Cancel** removes it at once. Nothing is refunded.

If a group's searches stopped with the reason that its IP went back to the account: renew or buy an IP, choose it in **Group IP**, and start the group.

[Back to contents](#contents)

<a name="tradenode-logs"></a>

## Trade Logs: why a purchase failed
<!-- kb: Open Trade Logs, filter the attempts, read status, reason and stages of one purchase. -->

Every attempt is written down with the item, price, seller, result and time.

- **Trade log of this account** opens all attempts of the account, **Log for this search** those of one search.
- In the log of the whole account every row shows the group and the description of the search it came from. You can stop that search there with **Stop**.
- Filter by **Status**, change the sorting, or search by item, seller, description or group. Times are in UTC.
- Records are kept for 15 days.
- Press a row to open it: **Purchase cycle** shows the time of each stage, **Reason** the exact cause, and **Case** the number to send to support.
- **Clear Trade Logs**, then **Confirm clear**, deletes the records and the statistics made from them. It cannot be undone.

<a name="tradenode-log-status"></a>

### Statuses
<!-- kb: What each Trade Logs status means: Success, Unknown, In Demand, Buy failed, Travel failed, skipped, Lost to buyer. -->

| Status | What it means |
|---|---|
| **Success** | The item was bought. |
| **Unknown** | The buy was sent, but the answer did not come. The item may have been bought. Check the backpack and the stash. |
| **In Demand** | Another buyer had already secured the item. |
| **Travel failed** | The character did not get into the seller's hideout. Most often the item was already sold. Nothing was bought and nothing was paid. Common with [wanted items](#tradenode-popular-items). |
| **Buy failed** | The character was there, but the purchase did not happen. |
| **Skipped hideout** | TradeNode cannot buy in this seller's hideout yet. Not counted as an attempt. |
| **Lost to buyer** | Another buyer was first. |
| **Lost to TradeNode** | Another TradeNode customer was faster. Nobody has priority. Not counted as your failure. |
| **Item Gone** | The item was sold or taken off sale before the trip. |
| **Maintenance**, **Site Busy**, **Rate Limited** | The trade site did not answer the request. Wait. |
| **Not In Game**, **Unauthorized**, **Bad Query**, **Blocked** | The trade site refused the request. See the reasons below. |
| **Skipped spend limit** | Not expected: TradeNode has no spending limit. If you see it, write to support. |

Losing items to other buyers is normal, most of all with cheap and popular ones. It is not a fault of your settings. The numbers are in [Why purchases fail](#tradenode-why-lost).

<a name="tradenode-why-lost"></a>

### Why purchases fail, and why more in the evening
<!-- kb: "Travel failed" again and again, "why do I lose items", far more in the evening, "only one buyer in the hideout": the true reasons. -->

The numbers are from our data: purchases on Path of Exile 2 in December 2026 with **Force Teleport** on. They are not a promise.

**Most losses are lost races.** In about six of ten the game accepted the trip, but the item was sold before the character arrived. In about one of five it was sold before the trip was even asked for.

**In the afternoon and evening more purchases fail.** This has been so since 19 December 2026, somewhere between 11:00 and 21:00 UTC. The hours differ from day to day.

- Since 21 December the trade site sends new listings late at these hours. Normally they come 1 to 2 seconds after they were listed. At peak half of them come 5 to 10 seconds late, sometimes 15 or more.
- On 19 and 20 December the trade site and the game answered slowly instead.
- It hits all accounts and all searches at the same time. It arises before the listing reaches TradeNode, so no setting changes it. We do not know whether it stays.

What the lateness costs:

| When TradeNode asks for the trip | The item is already gone |
|---|---|
| 3 to 4 seconds after the listing | in about 2 of 100 attempts |
| 8 to 11 seconds after it | in about 20 of 100 |
| 15 seconds after it | in more than half |

If the item is still for sale at that moment, the chance is as good as in quiet hours.

**A hideout is not limited to one buyer.** We found no sign of such a rule. In two of three visits, at peak too, two or more other players were there. A hideout takes about 30 players. Then the game says that it is full: that happened about once in 2,000 trips.

**One item belongs to one buyer.** The game reserves an item for the first buyer it lets in. With **Force Teleport** the others may come too, but the first one usually has it.

**Who is there first decides.** When nobody else was there on arrival, about 9 of 10 items were bought. With two or more others it was about 1 in 5, with more than ten almost none.

**A rush can keep a hideout shut.** For very wanted items the seller's hideout sometimes does not let the character in at all, mostly when many buyers go there at once. Nothing is paid. No setting changes it.

**What you search for matters most:**

| Item | Bought |
|---|---|
| Few other buyers go for it, or it is listed in large numbers | about 8 of 10 |
| Very wanted | 3 to 4 of 10 |
| The most famous ones | about 1 of 10 |
| Priced below half the usual price | about 2 of 10 |
| Priced near the usual price | 4 to 5 of 10 |

A high price by itself is no handicap.

What you can do:

- Have enough currency. Too little is the one frequent cause you can fix: about 5 of 100 failures, but in a few accounts the main one. Such a row shows `send_failed` and **Buy attempts** 1 or more. See [protected cells](#tradenode-protected-cells).
- Search only for what you need. While the account is away for one item, the next one waits, and every second lowers its chance. Many searches are no problem by themselves; finds you do not need are.
- Add searches for items that fewer people look for.

What does not help: turning **Force Teleport** off, trying a sold item again at once (it almost never comes back a moment later), or avoiding far sellers (once the trip is accepted, a far seller is no disadvantage).

<a name="tradenode-log-reasons"></a>

### Reasons and what to do
<!-- kb: Every reason code of a failed purchase (send_failed, continue_refused, whisper_refused, travel_timeout...) and its message: cause, remedy. -->

**Reason** in an opened row shows one of these codes. Messages in Discord and Telegram say the same in words. Older messages were shorter: "The game refused the next step" is `continue_refused`, and "The game refused the trip to the seller" is `whisper_refused`.

Nothing to fix:

| Reason | What happened |
|---|---|
| `continue_refused`, `item_gone` | The item was already sold when the game got the request, so the trip did not start. Nothing was paid. Trying again at once does not help. |
| `continue_refused`, and **Travel request** took 13.5 seconds or more | The seller's hideout did not answer in time. Many buyers may have gone there at once. Nothing was paid. |
| `sold_before_entry` | Another buyer bought the item while the character was on the way. Nothing was paid. |
| `lost_to_other_buyer`, `not_found` | The character was at the seller's shop, but the item was already taken. Nothing was paid. |
| `send_failed` with **Travel failed**, **Travel request** `ok` | The game accepted the trip, but the seller's hideout did not let the character in. This happens mostly with very wanted items, when many buyers go there at once. Nothing was paid. |
| `send_failed` with **Travel failed**, **Travel request** `failed` | The request could not be sent. Nothing was paid. |
| `purchase_timeout`, **Buy attempts** 0 | The character was in the hideout, but no shop appeared. Nothing was paid. A longer time to confirm does not help. |
| `unlearned` | The seller's hideout is one TradeNode does not know yet. It learns new ones over time. |

Something you can check:

| Reason | Cause | What to do |
|---|---|---|
| `send_failed` with **Buy failed**, **Buy attempts** 1 or more | There was not enough currency for the price. The game did not sell the item. | Put more of that currency into the refill tab and the protected cells, or set a **Max** in the [currency filter](#tradenode-currency-filter). |
| `send_failed` with **Buy failed**, **Buy attempts** 0 | The character was at the shop, but the purchase was stopped before paying: not enough currency, no room in the backpack, or the seller had changed the listing. | If it repeats: check currency and backpack. |
| `failed_after_5_attempts` | Five buy requests were not accepted. | POE2: buy one item from Ange by hand in the game client. Check currency, gold and backpack room. |
| `purchase_timeout`, **Buy attempts** 1 or more | The purchase was sent, but the game did not confirm it in time. | Look in the backpack. Make sure it has room. Raise **Give a purchase this long to confirm** if you made it short. |
| `travel_timeout` | The game did not let the character into the hideout in time. It happens when many buyers go to the same seller, or when the game's servers are slow. | Normal for wanted items. If trips to cheap, ordinary items end so too, write to support. |
| `whisper_refused` | The trip did not start. Most often the character was still busy or reconnecting, sometimes the item was already sold. Nothing was paid. | If it goes on for more than an hour: stop and start the account, then write to support. |
| `session_lost` | The game session ended during the purchase. | Do not sign in to this account elsewhere. Check the account's card. |
| `not_in_game` | The trade site does not see this account in the game. | The POESESSID must be from the same game account. Copy it again and paste it. The account must be **Online**. |
| `unauthorized` | The trade site refused the POESESSID. | Copy a fresh one and paste it. |
| `rate_limited` | Too many requests in a short time, so this one was skipped. | Nothing. Fewer or narrower searches help. Do not use the same POESESSID anywhere else. |
| `bad_query` | The trade site did not accept the search. | Open it on the trade site, check the league, add it again. |
| `cancelled_before_send` | Stopped before the buy: you or the service stopped the search or the account. Nothing was bought. | Nothing. |
| `cancelled_after_send` | Stopped after the buy was sent. | Check the backpack and the stash. |
| `unknown_confirmation`, `unknown_ambiguous` | The buy was sent, the result is not known. It is not repeated, so nothing is paid twice. | Check the backpack and the stash. |
| `ambiguous_duplicate` | The seller had several identical items and the right one could not be told apart. Nothing was bought. | Nothing. |
| `maintenance`, `site_busy` | The trade site is under maintenance or overloaded. | Wait. |
| `blocked` | The trade site refused the request itself. | Wait a while. If it goes on, write to support. |

After a listing could not be paid, on POE2 the account skips listings at that price or above in the same currency for 5 minutes. A [currency filter](#tradenode-currency-filter) with a **Max** you can pay prevents such attempts.

<a name="tradenode-bought-not-found"></a>

### The log says Success, but the item is not there
<!-- kb: Trade Logs says Success or bought, but the item is not in the stash or the backpack; what "4 [9, 8]" in a row of the log means -->

**Success** means that the game confirmed the item in the character's backpack. Auto-stash then puts it into the stash. To find it:

1. Sign in to the game with the character of that account and open the stash.
2. Type the item's name into the search of the stash and go through all tabs. The log shows the English name: if your game runs in another language, the item is called differently there, so search for a word of its stats or look for the picture from the log. With **Use any tab with room** an item that does not fit into your named tabs goes into another one. A big item, for example a bow, needs a free place of its full size, so it can lie in another tab than your small items.
3. Look into the backpack too, into the guild stash if you deposit there, and into your shop tabs if **List the bought item in my shop** is on.

`4 [9, 8]` in a row of the log is the tab and the place in the seller's stash, not in yours.

If the item is nowhere, do not press **Clear Trade Logs**. Open the row and send support the number under **Case**.

<a name="tradenode-log-details"></a>

### Lines in an opened row
<!-- kb: Travel requests 2, Buy attempts, Continue sent, Send committed, Packet / delivery: what the lines of an opened Trade Logs row mean. -->

| Line | Meaning |
|---|---|
| **Travel requests** | How often the game was asked for the trip. 1 is usual. |
| **Buy attempts** | How often the buy was sent. 0: it never came to buying, so nothing was paid. |
| **Force teleport** | Whether the option was ticked. |
| **Continue sent** | Whether the game was asked to go anyway. |
| **Send committed** | Whether the buy left for the game. |
| **Seller instance entered** | Whether the character was in the seller's hideout. |
| **Packet / delivery** | How the attempt ended. `cancelled` on a failed trip means that it ended before the buy, not that somebody cancelled it. |

Two travel requests are normal and are not two purchases. You never pay twice for them. They come up in two cases:

- **Force Teleport** is off and the game answered that another buyer is already buying the item. Then the account asks once more to go anyway.
- POE2: the item was so new that the game did not know it yet. Then it is asked once more a moment later. This happens with **Force Teleport** on too.

<a name="tradenode-popular-items"></a>

### Wanted items are often lost
<!-- kb: Many Travel failed on famous or expensive items and on items far below their usual price: what is normal, how to test that buying works. -->

An item that many people want, or one far below its usual price, is seen by a great many buyers in the same second. It goes to the first one the game lets in. So **Travel failed**, **In Demand** and **Lost to buyer** are normal for such items. In our data about 1 of 10 purchases of the most famous items worked, 3 to 4 of 10 of other very wanted ones, and about 2 of 10 of items below half their usual price.

A high price by itself is no handicap. No setting wins the race for a wanted item. A helper can only make the part after the trip begins faster.

On some days, and most of all in the afternoon and evening, it is much worse, although you changed nothing. Do not change your settings because of it: see [Why purchases fail, and why more in the evening](#tradenode-why-lost).

To test that everything works, add a search for a cheap item that nobody hurries for. If it is bought, your account is fine. If trips to such items fail too, all day, write to support with some **Case** numbers.

To buy more, use searches for items that fewer people look for.

<a name="tradenode-no-purchases"></a>

### There are no purchases at all
<!-- kb: TradeNode buys nothing: checklist (POESESSID, currency, first purchase); Online and Monitoring, but no attempts in Trade Logs any more: stop and start -->

Go through this list from the top:

1. **Game accounts**: the account is **Online**. If not, see [The account does not start](#tradenode-not-starting).
2. **Trade**: there is no banner above the searches. If there is, see [Trading stopped](#tradenode-stopped).
3. The search shows **Monitoring**. If not, see [Search states](#tradenode-search-states).
4. Open the search on the trade site. If no new items appear there, there is nothing to buy: make it wider. If they do appear there but not here, see [Search states](#tradenode-search-states).
5. The league of the search is the league of the character.
6. The [currency filter](#tradenode-currency-filter), if it is on, has a ticked row for the currency sellers ask.
7. **Trade Logs** are not empty. Then read the reasons above. If the attempts have stopped, see below.
8. Every purchase fails: on POE2 buy one item from Ange by hand, then check currency and gold.

**There were many attempts, and now there are none.** The account is **Online**, there is no banner and the searches show **Monitoring**, but **Trade Logs** has had no attempt at all for 10 to 15 minutes. Then press **Stop & release** on the account, wait for **Stopped** and press **Start**. Changing the searches or pasting the POESESSID again usually does not help here. If no attempts come after that either, write to support; name the account and the time of the last attempt.

If all this is right and it still does not buy, write to support with the **Case** number of a failed purchase.

<a name="tradenode-log-stages"></a>

### Stages, places and times
<!-- kb: What the stages of Purchase cycle and the "Went through" values (Helper, Your helper, Node) mean. -->

The stages: **Listing fetch**, **Travel request**, **Hideout loading**, **Seller window**, **Buy**.

Under the seller's city a row shows what the purchase went through:

| Value | Meaning |
|---|---|
| **Helper** | A helper included in your subscription. |
| **Your helper** | Your Personal helper. |
| **Your helper slot** | Your Super Helper slot. |
| **Node** | The main server that runs your account. |
| A dash | The attempt ended before a place was chosen. |

[Back to contents](#contents)

<a name="tradenode-stopped"></a>

## Trading stopped: what to do
<!-- kb: The banner in Trade says why trading stopped or is held; how Resume works and where each cause is explained. -->

Open **Trade** and read the banner above the searches.

- A red banner that begins with "Trading stopped" comes from the stash. Fix the cause and press **Resume**. Saving a changed Auto-stash setting also continues trading.
- A yellow banner means trading is held. It ends by itself when the cause is gone.
- The account itself is stopped: see [The account was stopped](#tradenode-account-stopped).

If you go into the game to fix something, press **Stop & release** first and **Start** after. If the banner is still there, press **Resume**.

<a name="tradenode-stash-stops"></a>

### Stops from the stash
<!-- kb: Each "Trading stopped" banner about the stash or backpack (tabs full, no room, refill currency ran out...) and its remedy. -->

| The banner says | What to do |
|---|---|
| The backpack has no room for the item being bought. | Auto-stash is off. Turn it on, or free the backpack in the game and press **Resume**. |
| Every target tab is full. | Free a target tab, or add another tab name. |
| No stash tab would take the items. | Freeing space may not help. Check that the named tabs are ordinary tabs, and that your guild rank may add items. Name other tabs. |
| The stash could not be used. | Check the tab names and the protected cells, press **Resume**. |
| The refill currency ran out. | Put the currency into a refill tab, press **Resume**. |
| The auto-stash settings cannot be applied. | The banner names the setting: see below. |
| An item was left held on the cursor. | **Resume** does not help. Press **Stop & release**, then **Start**. |
| A stash action had no effect in the game. | Press **Resume**. If it stops again, press **Stop & release**, then **Start**. |
| Auto-stash could not finish in five visits. | Check for full tabs and quest items in the backpack, press **Resume**. |
| An item in the backpack is unknown to the size table of this build. | Move that item out of the backpack in the game, press **Resume**. Tell support its name. |
| The stash phase was cancelled. | Press **Resume**. |
| The stash phase sent more packets than one visit allows. | Press **Resume**. If it repeats, write to support. |
| A packet the deposit needs is not known to this build. | You cannot fix this one. Write to support. You can turn Auto-stash off until it is solved. |
| No cause was reported. | Press **Resume**. If it repeats, press **Stop & release**, then **Start**. |

What "settings cannot be applied" can mean:

| Detail | What to do |
|---|---|
| No target tab is named | Add a tab in **Deposit into these stash tabs**, or choose **Use any tab with room**. |
| No guild target tab is named | Add a tab in **Deposit into these guild stash tabs**. |
| None of the target tab names matches | Copy the tab names from the game again. Check that the right stash is chosen in **Deposit into**. |
| None of the currency source tab names matches | The same for **Refill protected cells from** and its tabs. |
| The protected cells do not fit | Press **Clear all** and choose the cells again. |

A quest item in the backpack can stop the deposit again and again. Take it out in the game, or protect its cell and give it no currency.

<a name="tradenode-holds"></a>

### Trading is held
<!-- kb: Yellow banner causes: POESESSID missing or refused, no search on, account not seen in game, league expired; what to do. -->

| Cause | What to do |
|---|---|
| No POESESSID | Paste it in the account's header. |
| The trade site refused the POESESSID | Copy a fresh one, paste it, start the searches again. |
| No search is on | Start a search. |
| The trade site says the account is not signed in to the game | Wait until the account is **Online**. Then copy the POESESSID of this same game account and paste it again, even if it is the same value. |
| The trade site rejected a search | The league may have ended. Fix or remove the search, then press **Stop & release** and **Start**. |
| The settings are not valid | Open the searches, check them and save again. |
| The service lost track of a purchase | It holds so that nothing is paid twice. It usually clears within minutes. While the account's card says a purchase is being settled, wait. Otherwise press **Stop & release**, then **Start**. On a stopped account the mark `engine_control_lost` can stay on the card: it blocks nothing and goes when its searches run again. |
| The banner asks for an update of a server or a node | Not yours to fix. Write to support. |

<a name="tradenode-account-stopped"></a>

### The account was stopped
<!-- kb: Why the service stopped a game account (gold, sign-in ended, subscription ended, support) and how to continue. -->

| Message or cause | What to do |
|---|---|
| Gold fell below **Minimum gold** | Get gold, or lower **Minimum gold**, then press **Start**. |
| The game session ended because someone signed in to the account | Leave the game client, press **Start**. If it was not you, change the game account's password. |
| The sign-in ended with an error | Read it on the card. See [The account does not start](#tradenode-not-starting). |
| It did not come online in time | Press **Start** and answer the code or character prompt soon. |
| The subscription ended | Renew it in **Billing**, press **Start**. |
| Stopped by support: **Recent activity** → **Session** says "Stopped by support." | Write to support. |
| The server went offline | Wait. It comes back by itself. |
| It asks for the password after a server update | Enter it and press **Sign in**. Save the password to avoid this. |

<a name="tradenode-searches-stopped"></a>

### Searches were switched off
<!-- kb: Reasons for the "Searches stopped" message and how to start the searches again. -->

You get the message **Searches stopped** with one of these reasons:

- The character was not back in the game within 10 minutes. Start the account, wait for **Online**, start the searches.
- The group's own IP went back to the account: the IP ended or was cancelled. Renew it or choose another in **Group IP**.
- There was no room: 20 searches already run on that IP or with that POESESSID. Stop some, or see [Additional IPs](#tradenode-ips).
- The group's IP could not be used. Set **Group IP** to **Auto** and start the group.
- The trade site refused the POESESSID. Paste a fresh one and start them.

[Back to contents](#contents)

<a name="tradenode-not-starting"></a>

## The account does not start
<!-- kb: Reasons why Start is grey or refused, and why a sign-in fails, with what to do for each. -->

When **Start** is grey or refused, the card says why.

| The panel says | What to do |
|---|---|
| The subscription expired, or there is none | Buy or renew it in **Billing**. |
| The subscription is frozen by support | Write to support. Your remaining days are kept. |
| The subscription was annulled by support | Write to support, or buy a new one. |
| Your email address is not confirmed | Open the link in the e-mail, or press **Send the link again**. |
| Another account of this game is running | Press **Stop & release** on it and wait for **Stopped**. |
| The other game's account uses the subscription | Stop that account, or buy a subscription for this game too. |
| Another of your accounts is still using your subscription | If one is running, press **Stop & release** on it and wait for **Stopped**. If none is running, press **Start** again in a minute. If the message stays, follow [these steps](#tradenode-last-work). |
| The account that used your subscription before is finishing its last work | Press **Start** again in a few seconds. Still refused after two minutes: see [An account is finishing its last work](#tradenode-last-work). |
| The schedule gives this time to another account | Start it in its own window or in free time, or turn the schedule **Off**. |
| A password is required | Enter it, and save it. |
| An address is being prepared for the account | Wait about a minute, press **Start** again. |
| The servers are being updated | Wait for the end of the update shown in the banner. |
| The server cannot be reached | Try again in a moment. If it lasts, write to support. |
| No server is assigned, or no address is free | Write to support. |
| The game is not available yet | Trading for this game is off for now, often after a game update. Watch the **Changelog**. |

<a name="tradenode-signin-fails"></a>

### The sign-in fails
<!-- kb: Wrong password, code not accepted, wrong realm, no character, game maintenance: what to check when sign-in fails. -->

1. Read the reason on the account's card.
2. Check the email and the password: sign in with them in the normal game client or on the official site. Then stop the account here, open **Account & session** and type them again.
3. Enter the newest code only. An older one no longer works. If no e-mail came, check the spam folder, press **Stop & release**, wait a minute and press **Start**.
4. The account must have a character in the game you chose, POE2 or POE1.
5. Check the **Game realm**.
6. In the game client, take the character to its own hideout, then leave the game. From some other places the service cannot enter the game.
7. Right after a game update or during game maintenance nobody can sign in. Wait.
8. Do not press **Start** again and again after an error. Wait a few minutes between tries.

If it still fails, write to support with the text from the card. Never send your password.

[Back to contents](#contents)

<a name="tradenode-notifications"></a>

## Notifications
<!-- kb: Link Discord (it also gives the TradeNode role) or Telegram, choose events, send a test. -->

1. Open **Notifications**.
2. Press **Link Discord** or **Link Telegram** and follow the steps.
3. Tick the events you want, for each channel separately.
4. Press **Send a test**. It works once a minute.

**Unlink** disconnects a channel.

While your subscription is active, linking Discord here also gives you the TradeNode role on our Discord server by itself, and with it the private TradeNode channel. Nobody has to give it to you. If the role is missing, check that you joined the server with the same Discord account that is linked here. If it still does not come, write to support.

<a name="tradenode-notification-events"></a>

### Events
<!-- kb: List of notification events and which are off at first. -->

| Group | Events |
|---|---|
| Needs you | **Waiting for you**, **Trading stopped**, **A POESESSID was refused**, **Account stopped**, **Searches stopped**, **Scheduled sign-in failed** |
| Connection | **Session dropped**, **Search rate limited**, **Server problems**, **Server updates** |
| Purchases | **Purchases**, **Failed purchases**, **Purchase summary** |
| Shop (POE2) | **Item listed in your shop**, **Shop listing problems** |
| Currency Exchange (POE2) | **Exchange order placed**, **Exchange order filled**, **Exchange: stash tab full**, **Exchange: gold limit**, **Exchange problem**, **Exchange stopped** |
| Service | **Updates**, **Service notices**, **Payments and services**, **Billing and service problems** |

At first these are off: **Purchases**, **Failed purchases**, **Search rate limited**, **Item listed in your shop**, **Exchange order placed** and **Exchange order filled**. Tick them if you want a message for each.

- **Purchase summary** comes every 1, 3, 5, 9, 12 or 24 hours, as you choose, and only when something was attempted. When you change the interval and save, it starts again from that moment: the first summary comes one full interval later and covers only that time.
- **Billing and service problems** also tells you that an additional IP expires soon, that its automatic renewal failed, or that its term has ended.
- **Message contents** sets which lines a purchase message has and their order. **Preview** shows it.
- To mute one search, open **Edit this search** and untick the notification box there.

<a name="tradenode-popups"></a>

### Pop-ups and sound on the panel
<!-- kb: Turn panel pop-ups and sound on or off, how long a pop-up stays, why there is no sound. -->

- **Show pop-ups on this panel** turns them on and off. The panel must be open.
- **Close a pop-up after (seconds)**: 0 to 3600. 0 keeps it until you close it.
- **Play a sound** turns the sound on. Choose the sound and the volume. No sound: click anywhere on the page once, browsers need this.

If no messages come to Discord or Telegram, check that your subscription is active, the channel is linked, the event is ticked in its column, and **Send a test** arrives. In Discord, allow direct messages from the server. In Telegram, do not block the bot.

[Back to contents](#contents)

<a name="tradenode-subscriptions"></a>

## Billing
<!-- kb: Buy or renew a subscription: renewing early adds 30 days, automatic renewal, balance too low, frozen, no free place. -->

**Billing** holds **Optional services**, **Subscription**, **Balance**, **Licence keys**, **Billing history** and **Orders**. Prices are shown there before you pay.

**Subscription** has a row for POE2 and a row for POE1, each with its own end date.

- Buy: press **Buy 30 days for POE2** or **Buy 30 days for POE1**, or **Pay … from balance** in the row. That button is there when your balance is enough.
- Renew: press **Renew POE2 for 30 days** or **Renew POE1 for 30 days**. The 30 days are added to what is left, so you lose nothing by renewing early, also with automatic renewal on. The same holds for additional IPs and helpers. You can also renew after the end.
- Renew by itself: tick **Renew POE2 automatically from my balance** (the same for POE1). It pays 24 hours before the end. If the balance is too low, nothing is charged and you get an e-mail. It is tried once for each period: after a top-up, renew by hand. The switch stays on for the next period. A subscription that has already ended is not renewed by itself.
- Frozen by support: the account is stopped and the remaining days are kept. Write to support.

At times there is no free place for a new subscription, or the first 30 days cost more. **Billing** says so before you pay. Renewing keeps the usual price while your subscription is active. If you let it end and all places are taken, starting it again costs as much as a new one. So renew in time.

<a name="tradenode-pay"></a>

### Pay an order
<!-- kb: Pay with crypto or by bank card, no trial, no refund, order statuses, resume or cancel an invoice, paid but not counted or expired. -->

In the panel you pay with cryptocurrency. It takes no bank cards and no PayPal. Choose the coin in **Pay with**: it lists the coins you can use now. Send exactly the amount shown, in the same network, before the invoice ends.

| Order status | What to do |
|---|---|
| **Awaiting payment** | Pay it. **Pay** or **Resume payment** opens the invoice again. For helpers, **Cancel invoice** cancels it. |
| **Paid** | Done. |
| **Under review** | The payment has to be checked by hand, for example because the amount differs. Write to support if it lasts, and before you send anything again. With USDT the order also completes by itself if exactly the amount shown arrives before its time ends. |
| **Expired** | The time ran out. Do not pay it: make a new order. If you already sent the money, it is not lost: write to support with the order number, support can credit it to this order. |
| **Canceled** | It was cancelled. |

**With a bank card:** buy a TradeNode key on one of the marketplaces Digiseller, Plati or FunPay, then [redeem it as a voucher](#tradenode-vouchers) in **Billing**. If the page that opens after a purchase on Digiseller says that Digiseller is not responding, nothing is lost: open the same link again in a few minutes.

**Trial and refunds:** TradeNode has no trial period, and payments are not refunded. If you are not sure, read [what TradeNode does](#tradenode) first and ask in our Discord server before you pay.

A crypto payment needs some time to be confirmed by the network. A payment sent in the last minutes of the order's time counts too: the order changes to **Paid** by itself once the payment is found, even if it reads **Expired** until then. If you paid and the order does not change, write to support with the order number.

<a name="tradenode-balance"></a>

### Balance
<!-- kb: Top up the balance, what it pays for, limits shown in the panel; it is not paid out. -->

Top up under **Balance**. The panel shows the smallest and largest amount. The balance pays for subscriptions, additional IPs, helpers and automatic renewals. It is not paid out as money.

<a name="tradenode-vouchers"></a>

### Vouchers
<!-- kb: Buy and reveal voucher keys, the e-mail with keys did not come, redeem for POE2 or POE1, pending credits, refused: all places taken, higher price. -->

A voucher key gives 30 days of TradeNode for the game you choose.

To redeem: paste the key into **Voucher key**, press **Redeem voucher**, then press the button of the game.

To buy: under **Buy voucher keys** choose how many, 1 to 20 in one order. After payment press **Reveal voucher keys** in **Orders**. They are shown once and also sent by e-mail. Keep them.

The button stays for seven days or until you press it, on the order page and in **Orders**, also when the e-mail could not be delivered. If you have not opened the keys and the e-mail did not come, for example because the address was wrong, write to support with the order number: support can send them to the right address.

- A refused key is not used up. The message says why: for example, there may be no place for a new subscription now. Try later or ask support. A key bought at the higher price, while all places were taken, needs no free place, only a free IP address. If none is free, the panel gives the same answer, "All places on the server are taken right now". Do not buy another key then, write to support.
- **Pending subscription credits**: press **Apply (+30 days)** and choose the game.

<a name="tradenode-fixer-keys"></a>

### Licence keys for POEFixer
<!-- kb: Buy keys for the POEFixer PC program in the TradeNode panel; they are not a TradeNode subscription. -->

**Licence keys** sells keys for the POEFixer program on your PC. They are not a TradeNode subscription, and a TradeNode subscription is not a key for the program.

1. Choose the kind of key, how many (1 to 50) and for how many days (1 to 365).
2. Press **Buy keys** and pay.
3. Your keys are under **Your keys**. **Copy** copies one. The days start when the key is first used.

[Back to contents](#contents)

<a name="tradenode-security"></a>

## Web account security
<!-- kb: Change password or email, two-factor authentication, recovery codes, signed-in devices. -->

Open **Settings**.

- **Change password** signs you out on all devices. If you sign in with Google, press **Signed in with Google, or forgot your password? Email me a set-password link** and choose a password from the e-mail.
- **Change email**: enter the new address and press **Send confirmation link**. The old address stays until you open the link.
- **Signed-in devices** shows where you are signed in. **Sign out everywhere** ends all of them.

To turn two-factor on, enter your current password, press **Set up authenticator**, scan the code with an authenticator app, enter its code and press **Turn on two-factor**. Save the ten recovery codes: they are shown once, and each works once. Then sign in again.

To turn it off, press **Turn off two-factor**. **Replace recovery codes** makes ten new ones and ends the old ones.

Lost the phone: sign in with a recovery code, then set it up again. No recovery codes left: write to support and name the e-mail address of your account.

Nobody from support asks for your password, sign-in code, recovery codes or POESESSID. Do not send them to anyone.

To have your web account and its data deleted, write to support.

[Back to contents](#contents)

<a name="tradenode-help"></a>

## Updates, support and questions
<!-- kb: Where TradeNode changes are listed, what happens during a server update, how to contact support and what to send. -->

**Changelog** in the panel menu lists what changed. The same is posted on our Discord server.

During a server update the panel shows a banner. Trading pauses. After the update every account that was running starts again and goes on trading by itself. An account you stopped yourself during the update stays stopped. An account without a saved password may ask for it afterwards.

If a button does nothing, or the panel says that the page is out of date, reload the page and press it again.

Support: our [Discord server](https://discord.gg/ysg64jfG62). The panel shows the current contacts wherever it asks you to write to support.

Send: which game, the name of the account in the panel, the text of the message or banner, and the **Case** number of the purchase or the order number. Never send passwords, codes, voucher keys or POESESSID.

<a name="tradenode-faq"></a>

### Common questions
<!-- kb: Short answers: computer off, character online on my PC, two accounts, spending limit, POEFixer key, bank card, trial, refund, is it safe. -->

*Must my computer be on?* No. TradeNode works with your computer off. Close the panel when the searches run.

*Must my character be online on my PC?* No. Leave the game: TradeNode signs the account in itself.

*Which Game realm is best?* **Texas (US)**. It is marked **Best** in the panel. The realms are login servers of the game. For TradeNode the realm near your home does not matter, because your computer takes no part.

*Can I play while it trades?* Not on the same game account. Press **Stop & release** first, or play on another account.

*Does it buy items that are already listed?* No. A search buys only what is listed after you started it.

*Does search refresh buy faster?* No. It repeats one search on each IP to catch listings the live search missed: see [Search refresh](#tradenode-search-refresh).

*Can two accounts trade at once?* One of each game, with a subscription for each game. Two accounts of the same game take turns, also with two subscriptions: see [Schedule](#tradenode-schedule).

*Is there a spending limit?* No. Set price limits in the searches and use the [currency filter](#tradenode-currency-filter).

*Why was an item bought that I did not want?* It matched one of your searches. Open its row in **Trade Logs** to see which one, and make that search narrower.

*Why is a bought item not in my stash?* Check the backpack first: the deposit starts only when the backpack is over your percent. An item that covers a [protected cell](#tradenode-protected-cells) without a currency stays there. Then check the other tabs, and on POE2 the shop if listing is on.

*Do I need a POEFixer key?* No. TradeNode has its own subscription.

*Does it also craft, or play maps?* No. TradeNode only trades: it buys, uses the stash and, on POE2, lists items and uses the Currency Exchange.

*Which search bought this item?* Its row in **Trade Logs** names the group and the description of the search.

*Does it work after a game update?* It can pause until the service is ready for the new version. The **Changelog** and our Discord server say when.

*Can I pay with a bank card?* Not in the panel, but on the marketplaces Digiseller, Plati and FunPay: see [Pay an order](#tradenode-pay).

*Is there a trial, or a refund?* No. TradeNode has no trial period, and payments are not refunded.

*Is it safe for my game account?* No, nobody can promise that. Automatic trading is riskier than the other functions of our programs. TradeNode plays the account for you, and the game's terms of use restrict automated play. Game accounts that trade by themselves do get banned. Do not use an account you cannot afford to lose. The decision is yours.

[Back to contents](#contents)
