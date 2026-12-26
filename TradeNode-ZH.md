# TradeNode 指南

[所有語言](Home) · [Trade Bridge](Trade-Bridge-ZH) · [交易 Cookie](Trade-Cookies-ZH)

本頁介紹 **TradeNode**：它是在我們的伺服器上替你交易、由網頁面板管理的服務。本頁講的不是你電腦上的 POEFixer 程式：那個有自己的[指南](wiki_zh)。

面板是英文介面，所以每個按鈕和訊息都照你在面板上看到的原文寫出。

<a name="contents"></a>

## 目錄

| 我想要… | 開啟 |
|---|---|
| 了解 TradeNode 是什麼、能做什麼 | [什麼是 TradeNode](#tradenode) |
| 從零設定到完成第一筆購買 | [第一次設定](#tradenode-first-setup) |
| 開啟或關閉某個功能 | [開啟或關閉任何功能](#tradenode-switches) |
| 查看我的成果 | [總覽與統計](#tradenode-overview) |
| 新增、啟動、停止或更換遊戲帳號 | [遊戲帳號](#tradenode-accounts) |
| 換帳號時保留我的搜尋 | [匯出和匯入搜尋](#tradenode-import) |
| 知道帳號為什麼掉線 | [自行重新登入](#tradenode-relogin) |
| 讓帳號自動輪流執行 | [排程](#tradenode-schedule) |
| 新增搜尋、群組、過濾條件 | [搜尋與群組](#tradenode-searches) |
| 抓到即時搜尋漏掉的上架物品 | [Search refresh](#tradenode-search-refresh) |
| 把買到的物品存倉、補充通貨、留意金幣 | [自動存倉與金幣](#tradenode-auto-stash) |
| 把買到的物品上架到我的商店、查看我的倉庫 | [商店上架和 Show stash](#tradenode-shop) |
| 下通貨交換訂單 | [通貨交換](#tradenode-exchange) |
| 更快地向遠處的賣家購買 | [速度與 helper](#tradenode-regional) |
| 同時執行更多搜尋 | [額外 IP](#tradenode-ips) |
| 知道某次購買為什麼失敗 | [Trade Logs](#tradenode-logs) |
| 知道為什麼這麼多購買失敗、為什麼晚上更多 | [購買為什麼失敗](#tradenode-why-lost) |
| 知道為什麼搶不到搶手物品 | [搶手物品](#tradenode-popular-items) |
| 知道為什麼沒有用到 helper | [沒有使用 helper](#tradenode-no-helper) |
| 讓交易重新運作 | [交易停止](#tradenode-stopped) |
| 讓帳號啟動起來 | [帳號無法啟動](#tradenode-not-starting) |
| 在 Discord 或 Telegram 收到訊息 | [通知](#tradenode-notifications) |
| 付款、續訂、使用兌換券 | [帳單](#tradenode-subscriptions) |
| 保護我的網站帳號 | [網站帳號安全](#tradenode-security) |
| 聯絡客服、看快速解答 | [更新、客服與常見問題](#tradenode-help) |

<a name="tradenode"></a>

## 什麼是 TradeNode

TradeNode 讓你的遊戲角色在我們的伺服器上保持在線，並替你購買，適用於 Path of Exile 2 和 Path of Exile 1。面板裡稱它們為 **POE2** 和 **POE1**。

- 不需要安裝任何東西，也不需要執行遊戲用戶端。你只需要一個網頁瀏覽器。
- 搜尋啟動之後，你可以關閉面板、關掉電腦。
- POEFixer 程式不必執行，使用 TradeNode 也不需要它。
- 面板網址是 [poefixer.trade](https://poefixer.trade)。

角色不需要在你的電腦上在線。而且絕對不能在線：TradeNode 會自己登入帳號，一個遊戲帳號同一時間只能有一個工作階段使用。

每款遊戲各有自己的訂閱。一份訂閱同時執行一個遊戲帳號。如果兩款遊戲各有訂閱，就可以同時執行一個 POE2 帳號和一個 POE1 帳號。

<a name="tradenode-features"></a>

### TradeNode 能做什麼

以下全部在我們的伺服器上執行。你的電腦可以關機，遊戲可以關閉。

- 登入你的遊戲帳號，讓角色保持在線。
- 監看你在官方交易網站上的即時搜尋，嘗試買下每個新上架物品：角色傳送到賣家那裡、買下物品，然後回家。
- 透過靠近賣家的 [helper](#tradenode-regional) 向遠處的賣家購買（有可用的 helper 時）。
- 把買到的物品放進你自己的倉庫或公會倉庫，保留你保護的背包格子，並往其中補充通貨（[自動存倉](#tradenode-auto-stash)）。
- 金幣低於你的 **Minimum gold** 時停止。
- 每一次嘗試都記在 [Trade Logs](#tradenode-logs) 中，附上結果和原因。
- 讓你儲存的帳號按時間輪流執行（[排程](#tradenode-schedule)）。
- 透過 Discord、Telegram 或面板告訴你購買情況和問題（[通知](#tradenode-notifications)）。
- 僅限 POE2：把買到的物品上架到你的商店，並下[通貨交換](#tradenode-exchange)訂單。

![TradeNode 的 Purchase statistics：總計與各賣家城市的購買數](https://i.imgur.com/Ur6KgT3.png)

TradeNode 無法保證一定買得到：別的買家隨時可能搶先。它沒有消費上限，所以請把價格限制設在搜尋本身。

<a name="tradenode-does-not"></a>

### TradeNode 不做什麼

- 它只做交易。沒有製作、沒有雷達或其他覆蓋層、沒有外掛，也不會替你玩遊戲。那些是你電腦上的 [POE2Fixer](wiki_zh) 和 [POE1Fixer](POE1Fixer) 程式的功能。
- 沒有程式裡那種手動購買。它只買搜尋啟動之後才上架的物品，不買已經在賣的物品。
- 沒有消費上限。
- 沒有代理伺服器設定，你也不能選擇 IP 位址在哪裡。你不需要代理伺服器：帳號是從我們的伺服器登入的，不是從你的網路連線。
- 同一款遊戲的兩個帳號不能同時交易。

<a name="tradenode-games"></a>

### POE2 和 POE1 有什麼不同

| 功能 | POE2 | POE1 |
|---|---|---|
| 搜尋和 POESESSID 使用的交易網站 | pathofexile2.com | www.pathofexile.com |
| **Game realm** | 面板列出的所有伺服器區域；**Texas (US)** 標示為 **Best** | **Texas (US)** |
| 把買到的物品上架到你的商店 | 有 | 沒有 |
| **Show stash** | 有 | 沒有 |
| **Currency Exchange** 區段 | 有 | 沒有 |
| **Force Teleport** | 有 | 面板中有提供時 |
| 可以存放購買物品的倉庫頁 | 你指定的倉庫頁 | 你指定的 Normal、Premium 和 Quad 倉庫頁 |
| 公會倉庫 | 有 | 面板中有提供時 |

為一款遊戲複製的 POESESSID 不能用在另一款遊戲上。

<a name="tradenode-switch-game"></a>

### 在 POE2 和 POE1 之間切換

面板一次只顯示一款遊戲。要更換，請開啟 **Overview**，在 **TradeNode game** 下按 **POE2** 或 **POE1**。頁面標題旁的標籤顯示目前選擇的遊戲。

如果兩款遊戲各有訂閱，這樣就夠了：每款遊戲的帳號各自執行。

一份訂閱同一時間執行一個帳號。要把它移到另一款遊戲：

1. 在執行中的帳號上按 **Stop & release**，等它顯示 **Stopped**。
2. 在 **TradeNode game** 下選擇另一款遊戲。
3. 開啟 **Game accounts**，在那款遊戲的某個帳號上按 **Start**。訂閱會自行切換。

如果面板說先前的帳號正在收尾，請過幾秒後再按一次 **Start**。如果訊息一直出現，參閱[帳號正在收尾](#tradenode-last-work)。

[返回目錄](#contents)

<a name="tradenode-first-setup"></a>

## 第一次設定

你需要：一個網站帳號、一份 TradeNode 訂閱、一個有角色的遊戲帳號、該帳號的 **POESESSID**，以及遊戲中的通貨和金幣。

<a name="tradenode-register"></a>

### 註冊並登入

1. 開啟 [poefixer.trade/account/register](https://poefixer.trade/account/register)。
2. 輸入你的電子郵件地址和至少 10 個字元的密碼，或按 **Continue with Google**。
3. 開啟確認郵件中的連結。連結 24 小時內有效。

在地址確認之前，你無法購買、新增遊戲帳號或啟動帳號。如果沒收到郵件，請查看垃圾郵件匣，然後在面板中按 **Send the link again**。

無法登入：在登入頁面按 **Forgot your password?**。如果開啟了雙重驗證，還需要驗證器應用程式中的代碼或復原碼。

郵件中的連結一小時內有效。透過它設定新密碼時，如果你的電子郵件地址還沒確認，也會一併確認。之前的確認郵件就不再需要了：它的連結會顯示「This link is no longer valid」，可以不用理會。

<a name="tradenode-prepare"></a>

### 準備遊戲帳號

在一般遊戲用戶端中做一次，然後離開遊戲。

1. POE2：自己向 Ange 買一件物品。在手動完成這第一筆購買之前，服務的每一筆購買都會以 **Buy failed** 結束。
2. 把任務物品從背包中拿出來。
3. 把你的搜尋用來付款的通貨放進背包，或放進 TradeNode 可以從中補充的倉庫頁。
4. 備好足夠的金幣。每一次購買都要花金幣。
5. 讓角色停在它自己的藏身處。
6. 離開遊戲。帳號同一時間只能有一個工作階段使用。

面板的 **Overview** 為 POE2 顯示同樣的檢查清單。想要快速購買，也請依照[這些設定](#tradenode-fast-setup)去做。

<a name="tradenode-add-account"></a>

### 新增帳號並啟動

1. 開啟 **Billing**。在 **Subscription** 下按 **Buy 30 days for POE2** 或 **Buy 30 days for POE1**，或[使用兌換券](#tradenode-vouchers)。
2. 在 **Overview** 上，於 **TradeNode game** 下選擇遊戲。
3. 開啟 **Game accounts**。在 **Add a game account** 下，填寫 **Name**（只給你自己看）、**Game account email** 和 **Game account password**。無法透過 Steam 登入：遊戲帳號必須有自己的電子郵件和密碼。
4. 選擇 **Game realm**。POE2 請保持 **Texas (US)**（標示為 **Best**）。美國以外的伺服器區域會讓購買慢得多，面板會要求你確認。
5. 讓 **Save this password so the account can sign itself back in** 保持勾選。否則每次啟動、每次工作階段中斷後，你都得輸入密碼。
6. 按 **Add account**，然後按 **Start**。
7. 如果卡片顯示 **Code needed**，把遊戲寄到郵件中的代碼輸入 **Sign-in code**，按 **Send the code**。
8. 如果顯示 **Character needed**，請按要使用的角色。
9. 等到出現 **Online**。

<a name="tradenode-first-search"></a>

### 新增第一個搜尋

1. 複製同一個遊戲帳號的 **POESESSID**。參閱[如何複製](Trade-Cookies-ZH#copy)。POE2 請從 pathofexile2.com 複製，POE1 從 www.pathofexile.com 複製。在那裡保持登入：登出會讓 POESESSID 失效。
2. 開啟 **Trade**，開啟該帳號，把值貼到其標題列的 **POESESSID** 欄位。點擊欄位以外的地方即儲存。
3. 在交易網站上建立一個條件嚴格、帶價格限制的搜尋，並複製它的網址。
4. 在 **Trade** 中按 **Add a search**（帶加號的放大鏡），把網址貼到 **Live search address**，按 **Save and close**。
5. 檢查 [Auto-stash](#tradenode-auto-stash) 和 **Minimum gold**。新帳號上 Auto-stash 是開啟的，可以使用任何倉庫頁，**Minimum gold** 是 50,000。金幣低於這個數字時帳號會被停止。
6. 按 **Start this search**。顯示 **Monitoring** 就表示它在運作。
7. 第一次嘗試之後，按 **Trade log of this account** 查看結果。

先從一個搜尋開始。購買能順利完成後再增加。

[返回目錄](#contents)

<a name="tradenode-switches"></a>

## 開啟或關閉任何功能

除非表格另有說明，設定都會自動儲存。

| 功能 | 開啟 | 關閉 |
|---|---|---|
| 遊戲帳號 | **Game accounts** → **Start** | **Stop & release** |
| 單一搜尋 | **Trade** → 該行的 **Start this search** | **Stop this search** |
| 某帳號或某群組的所有搜尋 | **Start every search of this account**、**Start every search in this group** | 其中任何一個在執行時，按同一個按鈕 |
| 自行重新登入 | 勾選 **Save this password so the account can sign itself back in**；把 **Attempts after a session drop** 設為大於 0 | 把 **Attempts after a session drop** 設為 0 |
| 排程 | **Game accounts** → **Schedule** → **Manual** 或 **Auto**，**Save schedule** | **Off**，**Save schedule** |
| 通貨過濾 | **Edit this search** → **Enable currency filter** | 取消勾選 |
| 單一搜尋的 Search refresh | **Edit this search** → **Also refresh this search** | 取消勾選 |
| 群組自己的 POESESSID | **Group settings** → **POESESSID for this group** | **Remove this group’s POESESSID** |
| 群組自己的 IP | **Group settings** → **Group IP** → **Auto** 或某個 IP | **Common IP** |
| **Force Teleport** | 在帳號的交易設定中勾選 | 取消勾選 |
| 自動存倉 | **Deposit the backpack into the stash after buying** | 取消勾選 |
| 受保護的格子 | 在 **Protected inventory slots** 下按該格子 | 按較前面的格子，或 **Clear all** |
| 受保護格子中的通貨 | 對格子按右鍵（手機上長按）→ 選擇通貨 → **Apply** | 按右鍵 → **Clear** |
| 金幣不足時停止 | **Minimum gold** 大於 0 | 0 |
| 單一搜尋的商店上架（POE2） | **Edit this search** → **List the bought item in my shop** | 取消勾選 |
| 群組的商店上架（POE2） | **Group settings** → **Shop listing for this group** | 取消勾選 |
| 倉庫視窗（POE2） | 帳號標題列的 **Show stash** | 取消勾選 |
| 通貨交換（POE2） | **Currency Exchange** → **Options** → **The rules run on this account**，且至少開啟一條規則。此方框一開始就是勾選的 | 取消勾選 |
| 只做交換不做交易（POE2） | **Start exchange only** | **Turn trading back on** |
| 你購買的 helper | **Helpers** → **Use this helper for my purchases** | 取消勾選 |
| Super Helper 名額 | **Helpers** → **Use this slot for my purchases** | 取消勾選 |
| 訂閱自動續訂 | **Billing** → **Renew POE2 automatically from my balance**，POE1 同樣操作 | 取消勾選 |
| 額外 IP 自動續訂 | 該 IP 上的 **Auto-renew** | 取消勾選 |
| 某個事件的訊息 | **Notifications** → 在 Discord、Telegram 或彈出視窗欄勾選該事件 | 取消勾選 |
| 面板上的彈出視窗 | **Show pop-ups on this panel** | 取消勾選 |
| 雙重驗證登入 | **Settings** → **Set up authenticator** | **Turn off two-factor** |

訂閱內含的 helper 沒有開關：它們會自行使用。

[返回目錄](#contents)

<a name="tradenode-easy"></a>
<a name="tradenode-overview"></a>

## 總覽與統計

**Overview** 是面板的第一頁。上面有 **TradeNode game** 選擇、你的訂閱狀態、設定檢查清單（POE2）和 **Purchase statistics**。

**Purchase statistics** 涵蓋所選遊戲最近 15 天：嘗試次數、購買次數、失敗次數、成功率、平均時間、你在哪裡購買、購買是經由什麼完成的、你花了多少，以及每天的活動。

計算方式：

- 被略過的上架物品不算嘗試。
- 被另一位 TradeNode 客戶搶先買走的購買，不算你的失敗。
- 你刪除的帳號仍然計入。
- 你用 **Clear Trade Logs** 清除的歷史不計入。

面板會自行更新，你不必重新整理。

選單：**Overview**、**Game accounts**、**Trade**、**Currency Exchange**（POE2）、**Notifications**、**Billing**、**Helpers**、**Settings**、**Changelog**。

[返回目錄](#contents)

<a name="tradenode-accounts"></a>

## 遊戲帳號

每款遊戲最多可以儲存 10 個遊戲帳號。一款遊戲同一時間執行一個帳號，使用它的一個角色。有兩個以上帳號時，面板以方塊顯示；**Runs now** 標示正在執行的那個。

同一款遊戲的兩個帳號永遠不會一起執行，即使有兩份訂閱也一樣。第二份訂閱是給另一款遊戲用的：這樣就能同時執行一個 POE2 帳號和一個 POE1 帳號。

- 再新增一個：再填一次 **Add a game account**。
- 執行另一個：在執行中的帳號上按 **Stop & release**，等出現 **Stopped**，在另一個上按 **Start**。或使用[排程](#tradenode-schedule)。
- 另一個帳號啟動時被拒絕，因為先前的帳號「is finishing its last work」（正在收尾）：10 秒後再按一次 **Start**。兩分鐘後仍被拒絕：在搜尋關閉的狀態下，再啟動一次最後執行的那個帳號，等它 **Online** 後停止，然後啟動你要用的帳號。[逐步說明](#tradenode-last-work)。
- 更換帳號：按 **Stop & release**，然後按 **Delete**。它儲存的登入資料會一併移除。你為這款遊戲新增的下一個帳號，一開始會有它的設定、群組和搜尋的副本，且都是關閉狀態。POESESSID 不會複製：請貼上新帳號的。啟動之前請檢查搜尋的聯盟。
- 兩個帳號都保留並把搜尋帶過去：[匯出再匯入](#tradenode-import)到另一個帳號。
- 換一個角色玩：在執行中的帳號上按 **Choose a different character next time**，然後按 **Stop & release** 再按 **Start**。面板會詢問要使用哪個角色。已停止的帳號，改為在 **Account & session** 中清空 **Character** 欄位。
- 變更名稱、伺服器區域、電子郵件或密碼：停止帳號，開啟 **Account & session**。變更會自動儲存。已儲存的帳號不需要在那裡填寫任何東西：**New game account email** 和 **New password** 永遠顯示為空白，留空就會保留已儲存的內容。只有 **Name** 不能是空的。如果面板顯示「Enter a name of 1–64 characters」，請重新整理頁面，已儲存的名稱就會回來；在那之前 **Start** 會被拒絕。
- 移除已儲存的密碼：停止帳號，按 **Forget the saved password**。之後帳號就無法自行重新登入。

如果 **Stop & release** 沒有反應，或按鈕又跳回原樣，請重新整理頁面再按一次。

<a name="tradenode-last-work"></a>

### 帳號正在收尾

一份訂閱同一時間執行一個帳號，所以它會從一個帳號轉到另一個帳號：在你同一款遊戲的帳號之間，以及一份訂閱同時供兩款遊戲使用時，在 POE2 和 POE1 之間。剛按下 **Stop & release** 之後，面板可能會拒絕下一個帳號的 **Start**：「The account that used your subscription before is finishing its last work.」（先前使用你訂閱的帳號正在收尾。）指的是最後執行的那個帳號，不論是哪一款遊戲。

這種情況持續幾秒是正常的：10 秒後再按一次 **Start**。如果你按 **Stop & release** 時正在進行購買，帳號會先完成那次購買，所以會多花一點時間。

兩分鐘後仍被拒絕：

1. 在 **Trade** 中，於最後執行的那個帳號上按 **Stop every search of this account**。否則帳號一 **Online**，它的搜尋就會再次開始購買。停止帳號 10 分鐘後，搜尋會自動關閉，那時請讓它們保持關閉。如果帳號屬於另一款遊戲，請先選擇那款遊戲：**Overview** → **TradeNode game**。
2. 在 **Game accounts** 中，於該帳號上按 **Start**，等它顯示 **Online**。
3. 按 **Stop & release**，等它顯示 **Stopped**。
4. 在你要用的帳號上按 **Start**。如果訊息再出現一次，10 秒後再按一次 **Start**。

如果仍然沒有用，請寫信給客服，並寫明兩個帳號的名稱。

<a name="tradenode-account-states"></a>

### 帳號狀態

| 狀態 | 代表什麼 | 怎麼做 |
|---|---|---|
| **Stopped** | 帳號沒有在執行。 | 按 **Start**。 |
| **Starting** | 正在登入。通常不到一分鐘。 | 等待。 |
| **Code needed** | 遊戲用電子郵件寄出了代碼。 | 輸入到 **Sign-in code**，按 **Send the code**。 |
| **Character needed** | 遊戲詢問要使用哪個角色。 | 按該角色。清單可能需要幾秒鐘才出現。 |
| **Password needed** | 需要再次輸入密碼，而密碼沒有儲存。 | 輸入後按 **Sign in**。 |
| **Online** | 角色在遊戲中。 | 不用做任何事。可以執行搜尋。 |
| **Failed** | 登入或工作階段失敗。卡片會顯示原因。 | 看原因，檢查電子郵件、密碼和伺服器區域，按 **Stop & release**，然後按 **Start**。 |
| **Blocked** | 它不會自行再試。卡片會顯示原因。 | 排除原因，按 **Stop & release**，然後按 **Start**。 |
| **Out of touch** | 面板與執行該帳號的伺服器失去聯繫。你看到的是最後已知狀態。 | 等待：它會自行恢復。如果一直這樣，請寫信給客服。 |

卡片上的 **Recent activity** 列出發生過的事。**Session** 分頁顯示登入和斷線，**Trade** 顯示購買和停止。關於交易、啟動和停止的紀錄保留 7 天，其他保留 24 小時。**Clear** 只清空你目前所在的分頁。

<a name="tradenode-relogin"></a>

### 自行重新登入

當遊戲工作階段中斷時，帳號會自行重新登入。你不必每次都按 **Start**。偶爾掉線是正常的：遊戲伺服器會結束工作階段，而在賣家那裡行程失敗之後，帳號也可能得重新登入。

帳號卡片（**Game accounts**）上的 **Automatic re-sign-in** 下有兩個設定：

- **Attempts after a session drop**：0 到 20，預設 3。0 表示關閉。如果帳號常常一直離線，請調高。
- **Wait between attempts**：3 到 120 秒，預設 10。

只有儲存了密碼時它才能完全運作。遊戲要求的代碼或角色選擇仍然需要你處理：卡片會顯示，並送出 **Waiting for you** 訊息。

這段期間執行中的搜尋以 **Paused** 等待。如果角色在 10 分鐘內沒有回到遊戲中，搜尋會被關閉，你會收到 **Searches stopped** 訊息。請自己重新啟動它們。在 POE1 上，帳號正在自行重新登入的時間不計入。

它沒有自己回來？開啟卡片上的 **Recent activity** → **Session**，找出原因：

| 原因 | 怎麼做 |
|---|---|
| 所有嘗試次數都用完了。只有在帳號進入遊戲滿一分鐘後，次數才會重新計算。 | 按 **Start**。調高 **Attempts after a session drop**。 |
| **Attempts after a session drop** 是 0 | 設為大於 0，按 **Start**。 |
| 密碼沒有儲存，或需要代碼或角色 | 在卡片上回應。儲存密碼。 |
| 有人登入了這個帳號 | 在那邊離開遊戲，按 **Start**。 |
| 遊戲限制了登入次數 | 等幾分鐘，然後按一次 **Start**。 |
| 訊息表示該區域的地形從未被學習過 | 角色停在服務無法進入的地方。在遊戲用戶端中把它帶到它自己的藏身處，離開遊戲，按 **Start**。 |

如果一再掉線又看不出原因，請把訊息文字和時間寫給客服。

<a name="tradenode-play-yourself"></a>

### 自己玩這個帳號

1. 按 **Stop & release**，等出現 **Stopped**。
2. 去玩遊戲。你的搜尋會以 **Paused** 等待。
3. 離開遊戲，按 **Start**。

如果帳號在 10 分鐘內回到遊戲中，搜尋會繼續。否則它們會被關閉，需要你重新啟動。

如果沒有先停止帳號就登入遊戲，遊戲會結束 TradeNode 的工作階段，進行中的購買可能會丟掉。開啟了排程時，**Stop & release** 只維持到下一個時段開始。

[返回目錄](#contents)

<a name="tradenode-schedule"></a>

## 排程

**Game accounts** 中的 **Schedule** 卡片，每天在設定的時間啟動和停止所選遊戲的帳號。時間以你瀏覽器的時區為準。

1. 選擇模式：**Off**、**Manual** 或 **Auto**。
2. **Manual**：為某個帳號按 **Add a window**，選擇 **From** 和 **To**。一個時段至少 30 分鐘，可以跨越午夜，一個帳號最多 6 個。
3. **Auto**：從 00:00 起，把一天平均分給各帳號。用箭頭調整順序。取消勾選 **Takes part** 可把某個帳號排除在外。
4. 按 **Save schedule**。一分鐘內生效。**Undo changes** 會捨棄你尚未儲存的內容。

帳號必須標示為 **Ready**。如果顯示 **Sign in once first**：儲存它的密碼，手動按 **Start**，輸入代碼，選擇角色，等出現 **Online**，然後停止它。

值得知道：

- **Stop & release** 維持到下一個時段開始。
- 在某個時段中，你無法手動啟動同一款遊戲的另一個帳號。
- 在空檔時手動啟動的帳號，會執行到下一個時段為止。
- 只有一份訂閱時，POE1 和 POE2 的時段不能重疊，而 **Auto** 會佔用一整天。

<a name="tradenode-schedule-failed"></a>

### 排程登入失敗

你會收到 **Scheduled sign-in failed** 訊息。那個時段不會再啟動其他東西。下一個帳號在它自己的時間啟動。

| 原因 | 怎麼做 |
|---|---|
| 沒有儲存密碼 | 在帳號卡片上儲存密碼。 |
| 10 分鐘內沒有上線 | 開啟卡片：可能需要代碼、角色或密碼。帳號會等你回應，直到時段結束。 |
| 登入結束了 | 看卡片上的原因，修正後手動按一次 **Start**。 |
| 訂閱未啟用或已凍結 | 參閱[帳單](#tradenode-subscriptions)。這種原因不會傳送訊息：**Schedule** 卡片會顯示。 |
| 訂閱正被另一款遊戲使用 | 停止另一款遊戲的帳號、把時段錯開，或為這款遊戲加購訂閱。 |
| 前一個帳號還在停止中，或伺服器無法接手 | 時段持續期間，排程會一直嘗試。如果帳號仍然沒上線，請手動按 **Start**。如果一再發生，請寫信給客服。 |

[返回目錄](#contents)

<a name="tradenode-searches"></a>

## 搜尋與群組

這裡的一切都在 **Trade** 中、遊戲帳號的面板裡。按鈕是圖示：把滑鼠指標停在上面可看到名稱。設定會自動儲存。

<a name="tradenode-add-search"></a>

### 新增並啟動搜尋

1. 按 **Add a search**，把網址貼到 **Live search address**。
2. 選填：**Description**（只有你看得到）和 **Group**。
3. 按 **Save and close**，然後按 **Start this search**。

可接受的網址：

| 遊戲 | 網址 |
|---|---|
| POE2 | `https://pathofexile2.com/trade/search/poe2/<league>/<search>` |
| POE1 | `https://www.pathofexile.com/trade/search/<league>/<search>` |

- Path of Exile 2 的交易網站已搬到 pathofexile2.com。從舊網站（www.pathofexile.com/trade2）複製的網址仍可接受，但那裡的 POESESSID 不行：請參閱 [POESESSID](#tradenode-poesessid)。
- 網址中的聯盟必須是你角色所在的聯盟。
- 一款遊戲的搜尋不能加到另一款遊戲的帳號。
- 如果面板表示網址太長，請在交易網站上移除一些過濾條件，再複製新網址。
- 只有當角色是 **Online** 時，搜尋才會啟動。
- **Edit this search** 修改它，**Log for this search** 顯示它的嘗試，**Remove this search** 刪除它。

讓每個搜尋保持精確，並在交易網站上設定價格上限。沒有消費上限。

<a name="tradenode-same-item"></a>

### 兩個搜尋找到同一件物品

它們不會互相干擾，也不會重複購買。一個帳號一次只追一件物品。最先回報該物品的搜尋啟動傳送，其他搜尋回報的同一物品會被忽略。你不必刪除其中任何一個。

當帳號正忙於另一筆購買時出現的物品：

- POE2：只要只過了幾秒，最新的那一件會被保留，帳號一就緒就嘗試。其他的會被略過。
- POE1：會被略過。

所以更少、更精確的搜尋，能讓帳號保持空閒，去買你最想要的物品。

<a name="tradenode-limits"></a>

### 可以有多少搜尋

- 每個 IP 位址同時執行 20 個搜尋，每個 POESESSID 也是 20 個。你的訂閱附一個 IP 位址。
- 要執行更多，一個群組必須同時有[額外 IP](#tradenode-ips) 和自己的 POESESSID。只有其中一個沒有用。
- 一個帳號最多保留 100 個群組。其中最多 10 個可以有自己的 POESESSID。
- 面板在清單下方以「… of … searches」顯示帳號可以保留多少搜尋。已停止的搜尋也算在內。那是可以保留的數量，不是同時執行的數量。你不必填滿它：幾個好的搜尋就夠了。一個帳號最多可以保留 180 個搜尋。如果已經超過，全部都會保留，但要等到少於 180 個時才能加入新的。
- 每位客戶最多可以有 8 個額外 IP。

交易網站本身允許每個 POESESSID 大約 20 個即時搜尋。在你瀏覽器中用同一個 POESESSID 開著的即時搜尋會佔掉其中一個名額：請關掉它。

<a name="tradenode-poesessid"></a>

### POESESSID

帳號標題列中的 POESESSID 必須屬於 TradeNode 登入的同一個遊戲帳號。只複製值：參閱[如何複製](Trade-Cookies-ZH#copy)。

- POE2 請從 pathofexile2.com 複製，POE1 從 www.pathofexile.com 複製。
- Path of Exile 2 的交易已從 www.pathofexile.com 搬到 pathofexile2.com。舊網站的 POESESSID 不再適用於 POE2：搜尋或傳送會以 **POESESSID refused** 結束。請在 pathofexile2.com 登入、複製新的，貼到帳號標題列以及每個有自己值的群組。
- 點擊欄位以外的地方即儲存。眼睛按鈕顯示已儲存的值。清空欄位即移除它。
- 在你複製 POESESSID 的那個瀏覽器中，保持登入交易網站。在那裡登出會讓 POESESSID 失效。
- 如果之後交易網站拒絕它（例如遊戲更新後），請在那裡重新登入並複製新的。

群組可以有自己的 POESESSID，來自另一個交易帳號：開啟 **Group settings**，貼到 **POESESSID for this group**。該群組的即時搜尋使用它。購買一律由已登入的遊戲帳號進行。**Remove this group’s POESESSID** 會清除它；如果會造成搜尋停止，面板會先提出警告。

群組標題上的灰色鑰匙表示它有自己的 POESESSID。紅色鑰匙表示交易網站拒絕了它：貼上新的，再重新啟動該群組。另請參閱[群組 POESESSID](Trade-Cookies-ZH#group-poesessid)。

<a name="tradenode-groups"></a>

### 群組

- **Add a group** 建立一個群組。名稱必須不同。
- **Start every search in this group** 啟動其中所有搜尋。只要有任何一個在執行，同一個按鈕就會停止它們。
- 把搜尋拖到群組標題上即可移入，拖到 **Ungrouped** 上即可移出。抓住群組的拖曳把手可以重新排序。
- **Group settings**（齒輪）包含 **Name**、**POESESSID for this group**、**Group IP**（當你有額外 IP 時）、**Shop listing for this group**（POE2）、**Export group** 和 **Delete group and its searches**。
- 刪除時會再確認一次：**Delete group** 刪除群組及其搜尋，**Keep it** 取消。

<a name="tradenode-currency-filter"></a>

### 通貨過濾

1. 開啟 **Edit this search**，勾選 **Enable currency filter**。第一次使用時，請閱讀警告並按 **I understand**。
2. 為你用來付款的每種通貨按 **+ Add currency**，最多 8 種。
3. 設定 **Min** 和 **Max**。0 表示不限制。兩端都包含在內。
4. 在你要使用的每一列勾選 **Apply**。

以沒有勾選列的通貨標價的物品不會被購買。搜尋仍然會收到那些報價，所以這不能取代交易網站的過濾條件：範圍太廣的搜尋仍可能被 **Rate limited**。

這個過濾條件不會拖慢前往賣家的速度：價格隨報價一起送來，而 TradeNode 本來就會讀取報價。不過，被過濾掉的報價同樣要先讀取，同一帳號的下一個報價在這段時間必須等待。因此請在交易網站的搜尋中也設定價格上限，並把這個過濾條件留作保險。

要關閉它，取消勾選 **Enable currency filter**。

<a name="tradenode-force-teleport"></a>

### Force Teleport

**Force Teleport** 是帳號交易設定中的一個核取方塊。新帳號預設勾選。在 POE1 上只有有提供時才會出現。TradeNode 仍然有這個功能。

- **Off**（關閉）：角色提出一般的傳送請求。如果遊戲回應說另一位買家已經在購買該物品，它會再請求一次並照樣前往。紀錄上會顯示 **Travel requests: 2**。
- **On**（開啟）：它直接要求照樣前往，不先發一般請求。

所以這類物品兩種情況下都會嘗試。這並不會讓物品變成你的：通常是第一位買家拿到它。關掉它也不會讓你拿到更多物品：在我們的資料中看不出差別。

風險由你承擔。POEFixer 程式對同一功能也有警告：它可能導致遊戲帳號被永久封鎖。

<a name="tradenode-search-refresh"></a>

### Search refresh

即時搜尋只有在交易網站通知的那一刻，才會知道有物品上架。使用 Search refresh 時，TradeNode 還會自行重複執行該搜尋，就像你在交易網站上按下 Search 一樣，每隔幾秒到一分鐘一次，並購買剛剛出現的上架物品。

- 這是再看一次，不是更快地看。即時搜尋仍然開著，大多數上架物品仍是它先知道。Search refresh 抓的是它漏掉的那些。
- 只會購買新的上架物品：也就是最近幾分鐘內上架的。開始重新整理時已經上架的物品會被略過。
- 中斷超過 10 分鐘後（等待，或帳號不在遊戲中），它會重新開始。中斷期間上架的物品也會被略過。
- 該搜尋在 20 個執行中的搜尋裡保留原本的名額。Search refresh 不會多佔名額。
- 該搜尋的[通貨過濾](#tradenode-currency-filter)也適用於這些上架物品。

開啟方法：

1. 開啟 **Edit this search**。
2. 勾選 **Also refresh this search**。它會自動儲存。
3. 如果搜尋和帳號已停止，請啟動它們。角色在遊戲中時，Search refresh 才會執行。

每個 IP 位址可以重新整理一個搜尋，因為交易網站限制了搜尋可以重複執行的頻率：

- 未分組的搜尋和沒有自己 IP 的群組使用你訂閱的 IP，所以它們合起來只有一個重新整理的搜尋。
- 每個有自己[額外 IP](#tradenode-ips) 的群組可以再多一個。
- 在同一個 IP 的另一個搜尋上勾選這個開關，Search refresh 就會移到那個搜尋。開關下方的文字會寫出目前使用它的是哪個搜尋。
- TradeNode 會依交易網站公布的限制決定多久檢查一次，並自行放慢。你無法設定這一點。
- 在瀏覽器中用同一個帳號在交易網站上搜尋，會用掉同一份額度。這段期間檢查會變慢。
- 精確的搜尋效果最好：每次檢查只看得到該搜尋最新的 100 件上架物品。

重新整理的搜尋在狀態下方有一個標記。把滑鼠指標停在標記上可看到更多說明。Search refresh 在等待或失敗時，**Also refresh this search** 下方的文字也會寫出原因。

| 標記 | 代表什麼 | 怎麼做 |
|---|---|---|
| 「every 12 s」，綠色 | Search refresh 正在檢查，大約就是這個頻率。標記也會顯示上次檢查、找到多少新的上架物品，以及買到多少。 | 不用做任何事。 |
| 同樣的標記，黃色 | 有其他東西正在交易網站上使用這個 IP 或 POESESSID 的搜尋，例如瀏覽器分頁。檢查會比較慢。 | 關閉使用這個帳號的交易網站分頁。 |
| **Refresh** | 它正在啟動、搜尋已停止，或帳號不在遊戲中。 | 啟動搜尋和帳號。 |
| **Refresh paused** | 帳號目前無法購買。或者交易網站限制了可以開啟多少上架物品，而即時搜尋優先。 | 不用做任何事。它會自行繼續。 |
| **Refresh waits** | 交易網站要求放慢。標記會說明檢查何時繼續。 | 等待。停止再啟動並不會讓它縮短。 |
| **Refresh failed** | Search refresh 無法運作。標記會說明原因。 | 見下方。 |

**Refresh failed**，依標記上的說明處理：

- 交易網站不接受這個搜尋，或連結是舊格式：在交易網站上開啟該連結，在那裡按 Search，再把新網址貼到 **Live search address**。
- 交易網站拒絕了搜尋請求：它會自行再試。如果持續不好，貼上新的 [POESESSID](#tradenode-poesessid)。
- 交易網站沒有回應搜尋請求：它會自行再試。
- 搜尋沒有連線：在[搜尋狀態](#tradenode-search-states)中查看該搜尋的狀態。

同樣的問題會寫在帳號卡片的 **Recent activity** → **Trade** 中，Search refresh 前去購買的每一件新上架物品也會寫在那裡。

無法開啟時，開關會呈灰色。下方的文字會說明原因：

- 「Your trade node needs an update for search refresh」：你帳號所在的伺服器正在更新。請稍後再試。
- 「Search refresh is switched off for now」：我們暫時為所有人關閉了它。你的選擇會保留，之後會再次生效。
- 「Search refresh is not available for Path of Exile 1 yet」：目前只適用於 POE2。

<a name="tradenode-import"></a>

### 匯出和匯入搜尋

搜尋屬於某一個遊戲帳號。要把它們帶到另一個帳號，請在原帳號匯出，在這裡匯入。不必手動一個個新增。

1. 在 **Trade** 中，於舊帳號上按 **Export all groups and searches**。會儲存一個檔案。刪除帳號前請先做這一步。
2. 在新帳號上按 **Import searches**，選擇檔案，按 **Import**。
3. 把新帳號的 POESESSID 貼到它的標題列，再貼到每個有自己 POESESSID 的群組。
4. 檢查聯盟，然後啟動搜尋。

檔案包含群組、搜尋的網址、它們的說明和通貨過濾條件。它不包含 POESESSID、商店上架設定、群組的 IP、Auto-stash 設定或計數器。

- **Export group** 只儲存一個群組。
- **Import searches** 也接受貼上的文字，包括 POEFixer 自己的匯出功能複製的文字。
- 帳號已有的搜尋，以及另一款遊戲的搜尋，會被略過。
- 匯入的搜尋處於停止狀態。請自行啟動。
- 會超出帳號上限的匯入會被拒絕。請少匯入一些。

<a name="tradenode-counters"></a>

### 計數器

每個搜尋、群組和帳號都會計算傳送次數、購買次數和失敗次數。成功率是購買次數除以傳送次數。**Clear this search’s counters** 和 **Clear these totals** 可重設它們：要按兩次。這不影響 Trade Logs。

<a name="tradenode-search-states"></a>

### 搜尋狀態

| 狀態 | 代表什麼 | 怎麼做 |
|---|---|---|
| **Monitoring** | 搜尋已上線，正在等待上架物品。 | 不用做任何事。 |
| **Buying** | 正在進行購買。 | 不用做任何事。 |
| **Connecting** | 正在連線。多個搜尋會依序連線，彼此間隔幾秒。 | 等待。 |
| **Reconnecting** | 交易網站中斷了連線。 | 等待，它會自行重新連線。 |
| **Paused** | 角色不在遊戲中，或剛剛回來。 | 如果你停止了帳號，請啟動它。10 分鐘後搜尋會被關閉。 |
| **Idle** | 搜尋已開啟，但交易被暫停，或角色離開了遊戲。 | 閱讀搜尋上方的橫幅：[交易停止](#tradenode-stopped)。 |
| **Waiting for a free slot** | 交易網站拒絕讓這個 POESESSID 再多一個即時搜尋。 | 關閉瀏覽器分頁和其他程式中使用它的即時搜尋。該搜尋會自行啟動。 |
| **Rate limited** | 交易網站要求放慢。等待時間最長可能約一小時。 | 等待。重新啟動搜尋不會讓它縮短。使用更少、更精確的搜尋。 |
| **POESESSID refused** | 交易網站不接受這個 POESESSID。 | 複製新的，貼到標題列或群組中，重新啟動搜尋。 |
| **No POESESSID** | 帳號和群組都沒有 POESESSID。 | 貼上一個。 |
| **Search not found** | 交易網站找不到這個搜尋，常見於聯盟結束後。 | 在瀏覽器中開啟該網址。重新建立搜尋並貼上新網址。 |
| **Address unavailable** | 群組的 IP 位址目前無法使用。 | 在 **Group settings** 中，把 **Group IP** 設為 **Auto** 或另一個 IP。如果一再發生，請寫信給客服。 |
| **Connection error** | 連線失敗。 | 等待，它會再試。如果持續不好，請寫信給客服。 |
| **Stopped** | 搜尋已關閉。 | 按 **Start this search**。 |

帳號頂端的字樣是總結：**Buying** 表示交易是開啟的，不代表此刻正在進行購買。**Held** 和紅色的 **Stopped** 會有橫幅說明原因。

搜尋顯示 **Monitoring**，但很少有物品進來：在交易網站上把其中一個當作一般搜尋開啟。如果那裡一直出現新物品，表示交易網站只把其中一部分傳給即時搜尋。這種情況偶爾發生，對所有人都一樣。讓搜尋繼續執行即可，它會自行結束。在這種時候，[Search refresh](#tradenode-search-refresh) 會替每個 IP 上的一個搜尋再看一次。

交易網站不時會重新啟動它的即時搜尋，通常是每天 03:00 UTC 左右一次。屆時所有搜尋會同時失去連線，許多會顯示 **Rate limited** 約一小時。它們會自行恢復。換新的 POESESSID 或停止再啟動，並不會讓它縮短。

[返回目錄](#contents)

<a name="tradenode-auto-stash"></a>

## 自動存倉與金幣

這些設定在 **Trade** 中帳號的 **Auto-stash** 區塊。變更會直接套用，不必停止帳號。

新帳號的 Auto-stash 是開啟的：背包超過 10 % 時存倉，沒有指定任何倉庫頁，並選了 **Use any tab with room**。所以在你指定自己的倉庫頁之前，買到的物品可能落在任何一個倉庫頁。如果你之前刪除過這款遊戲的某個帳號，新帳號會改用那個帳號的設定。

<a name="tradenode-stash-setup"></a>

### 開啟自動存倉

1. 勾選 **Deposit the backpack into the stash after buying**。
2. 設定 **Deposit when the backpack is over**，範圍 10 到 80 %。
3. 在 **Deposit into** 下選擇 **Your own stash** 或 **The guild stash**。
4. 在 **Deposit into these stash tabs** 中，依使用順序加入倉庫頁名稱。每個清單最多 20 個名稱。照遊戲中的寫法輸入。
5. 在 **When the target tabs are full** 下選擇 **Stop and tell me** 或 **Use any tab with room**。

角色每次購買後都會回家。存倉在家裡進行。

要關閉它，取消勾選第一個方框。那樣買到的物品會留在背包中，當背包放不下下一件物品時，交易就會停止。

另外兩個設定：

- **Wait between items**：兩次倉庫移動之間 30 到 1000 毫秒，預設 100。請保持 100。它不會拖慢購買本身，但帳號把物品存進倉庫時不會購買任何東西，所以調高會多花時間。調低也省不了多少。
- **Give a purchase this long to confirm**：1 到 60 秒，預設 10。它也限制等待賣家商店開啟的時間，這段時間不會短於 3 秒。Auto-stash 關閉時它同樣適用。如果購買以 `purchase_timeout` 結束，而且展開的列顯示 **Buy attempts** 1 次以上，請調高它。如果商店根本沒有出現，延長時間沒有用。

<a name="tradenode-protected-cells"></a>

### 在背包中保留並補充通貨

受保護的格子永遠不會被存倉。用它們放你的搜尋用來付款的通貨。

1. 在 **Protected inventory slots** 下按一個格子。它和它之前的所有格子（按欄排列）都會受到保護。最多 48 格；右下角的十二格永遠保持空出給購買使用。
2. 在 POE1 上，請先指定補充用的倉庫頁（第 4 步）。
3. 在受保護的格子上按右鍵（手機上長按），從清單中選擇通貨，輸入數量，按 **Apply**。當格子裡少於這個數量時會補充。0 表示：只在它空了的時候補。
4. 在 **Refill protected cells from** 下選擇倉庫，並在 **Refill currency from these tabs** 中指定倉庫頁。

- 黃色：格子在等它的通貨。綠色：通貨已在那裡。
- 背包中同一通貨的其他堆疊會放回補充用的倉庫頁。
- 在它之前、尚未指定通貨的受保護格子，會獲得相同的通貨和數量。如果其中某一格必須不放通貨，請在它上面按右鍵，按 **Clear**。
- 沒有指定通貨的受保護格子不會被動到。任務物品要留著就用這個。任何其他落在那裡的東西也會留著，包括只蓋到一個這種格子的物品。這通常就是買到的物品沒被收起來的原因。所以請為其他所有受保護的格子指定通貨。
- 只要格子裡還有一些通貨，就不會停止交易，即使數量低於你設定的值、而補充用倉庫頁裡已經沒有了。只有當格子空了、而且沒有任何補充用倉庫頁有它的通貨時，交易才會停止。
- 同一視窗中的 **Clear** 移除該格子的通貨。**Clear all** 移除所有格子的保護。

<a name="tradenode-guild"></a>

### 公會倉庫

- 倉庫頁名稱必須完全相符。
- 你的公會階級必須允許把物品放入該倉庫頁，以及為補充而取出。
- 只能放一種物品的倉庫頁（例如通貨頁或精髓頁）不會用於存放。
- 使用 **Use any tab with room** 時，物品絕不會放到你沒指定的公會倉庫頁。指定的倉庫頁滿了之後，會放進你自己的倉庫。
- 放進公會倉庫的操作，服務無法撤回。公會中的其他人可以拿走這些物品。
- POE1：通貨只能從公會的 Currency 倉庫頁補充。如果公會倉庫無法使用，交易會停止；不會改放到你自己的倉庫。公會的選項只有在有提供時才會出現。

<a name="tradenode-poe1-tabs"></a>

### POE1 的倉庫頁

- 購買的物品只會放進 Normal、Premium 和 Quad 倉庫頁。其他種類永遠不使用。
- 使用 **Use any tab with room** 時，先用你其他的 Normal 倉庫頁，再用 Quad 倉庫頁。Premium 倉庫頁只有在你指定它時才會使用。
- 警告：公開倉庫頁會把落在其中的物品按該倉庫頁的價格掛出販售。請把這類倉庫頁設為私人，或選擇 **Stop and tell me**。

在 POE2 上，**Use any tab with room** 可能把物品放進只放一種物品的倉庫頁。如果不想這樣，請選擇 **Stop and tell me**。

<a name="tradenode-gold"></a>

### Minimum gold

同一區塊中的 **Minimum gold** 保護你最後的金幣。預設為 50,000。當餘額低於它時，帳號會被停止，你會收到訊息。

要繼續：在遊戲中為角色取得金幣後按 **Start**，或調低 **Minimum gold** 後按 **Start**。0 表示關閉此功能。

如果餘額顯示為未知，表示服務仍在等待該數值。這不代表金幣是零。

[返回目錄](#contents)

<a name="tradenode-shop"></a>

## 商店上架和 Show stash

兩者只在 POE2 上可用。

<a name="tradenode-shop-listing"></a>

### 把買到的物品上架到我的商店

Ange 必須在你的藏身處。

單一搜尋：開啟 **Edit this search**，勾選 **List the bought item in my shop**，設定價格和通貨，需要的話加入商店分頁名稱，按 **Save and close**。

整個群組：開啟 **Group settings**，使用 **Shop listing for this group**。在 **Apply to these searches** 下取消勾選要排除的搜尋。有自己規則的搜尋使用它自己的。

- 價格是 1 到 99,999,999 的整數。
- 最多可以指定 10 個商店分頁。會依序嘗試，然後是任何其他有空位的商店分頁。
- 如果所有商店分頁都滿了，或上架失敗，物品會放進你的倉庫。
- 遊戲會把上架的物品鎖定幾分鐘。

要停止上架，取消勾選同一個方框。已經上架的物品仍留在商店中。

如果物品沒有上架：檢查 Ange 是否在藏身處、某個商店分頁是否有空位、分頁名稱是否相符。**Notifications** 有 **Item listed in your shop** 和 **Shop listing problems** 這兩個事件。

<a name="tradenode-show-stash"></a>

### Show stash

在帳號標題列勾選 **Show stash**。會開啟一個視窗，內有 **Stash**、**Guild** 和 **Sale**。選一個倉庫頁即可看到裡面有什麼。

只有當角色在自己的藏身處且沒有其他事要做時，倉庫頁才會載入。購買優先，所以可能要等一會兒。你只能查看：無法從面板移動任何東西。取消勾選 **Show stash** 即可關閉。

[返回目錄](#contents)

<a name="tradenode-exchange"></a>

## 通貨交換

**Currency Exchange** 區段（僅限 POE2）依你的規則在遊戲內的通貨交換下訂單、領取成交的部分，並存入倉庫。變更會自動儲存。POEFixer 程式有自己的類似頁面，在[它的指南](wiki_zh#currency-exchange)中說明；兩者不共用設定。

角色必須站在有通貨交換 NPC 的藏身處中。

<a name="tradenode-exchange-rules"></a>

### 建立規則並啟動

1. 在 **Currency Exchange** 中開啟帳號，按 **Add rule**。
2. 選擇類型：**Sell**、**Buy** 或 **Flip**（先買，再用更高的價格賣掉買到的東西）。
3. 選擇物品，以及 **Paid in**（用什麼付款）。
4. 設定 **Amount per order**，需要的話設定 **Limit per day**。0 表示不限制。限額計算的是實際成交的量，當天最後一筆訂單只會用掉剩下的額度。
5. 設定價格：**Market percent** 或 **Exact price**。用百分比時還可以設定 **Lowest price** 和 **Highest price**。
6. Flip 要設定 **Spread, %**。它必須大於 0。這是賣出時最低的加價：市場上漲時會賣得更高。
7. 選填：**Add a time window** 讓規則只在特定時段執行，最多 4 個時段。在時段結束時關閉訂單的規則，在時段最後 15 分鐘（短於一小時的時段則更短）不會下單。
8. 閱讀表單下方的句子：它說明將會下什麼單。按 **Done**。
9. 在 **Options** 中確認 **The rules run on this account** 已勾選。一開始就是勾選的。

一個帳號最多可以有 30 條規則。**Edit** 修改規則，**Remove** 然後 **Remove rule** 刪除它。它下過的訂單仍會列出。

要只執行交換而不買物品，按 **Start exchange only**。它會開啟規則、停止從搜尋購買並啟動帳號。**Turn trading back on** 恢復購買。對搜尋做任何變更也會恢復。

<a name="tradenode-exchange-options"></a>

### 選項

| 選項 | 作用 |
|---|---|
| **The rules run on this account** | 總開關。 |
| **Run together with trade** | 開啟：在兩次購買之間的空檔下單，購買優先。關閉：只有在購買關閉時規則才執行。 |
| **Check the market on a schedule** | 每 1 分鐘到 24 小時讀取一次市場價格，預設 5 分鐘。 |
| **Gold reserve** | 任何訂單都不會讓你的金幣低於它，或低於 **Minimum gold** 加 50,000。預設為 100,000。 |
| **Daily gold limit** | 一天內花在手續費上的金幣上限。0 表示不限制。 |
| **Slots to keep free** | 留給你自己用的訂單欄位。 |
| **Price guard, %** | 比市場差這麼多的訂單不會下。預設 10。 |
| **Relist an order when the market moves** | 預設關閉。關閉訂單後重新下單。關閉訂單會損失它的金幣手續費。 |
| **Also sell currency kept in protected cells** | 允許賣掉你為購買保留的通貨。 |
| **Collect filled orders by itself** | 預設開啟。關閉時：請自己按 **Collect**。Flip 只會賣出已領取的物品。 |
| **Also collect orders placed by hand** | 預設開啟。包含你在遊戲中下的訂單。 |
| **Deposit right after collecting** | 預設關閉：物品等下一次去倉庫時再存。 |
| **Stash tabs, one per line, in order** | 成果放到哪裡。接著是 Auto-stash 的倉庫頁，再來是任何倉庫頁。 |

在 **Orders** 下，**Collect** 領取已成交的部分，**Close** 結束訂單。已關閉訂單的金幣手續費不會退還。你在這裡或遊戲中關閉訂單後，它的規則會等到你編輯它，或把它關閉再開啟，這樣就不會付兩次金幣手續費。

<a name="tradenode-exchange-waiting"></a>

### 交換沒有下單

卡片上的那一行和每條規則上的字樣會說明原因。

| 面板顯示 | 怎麼做 |
|---|---|
| The rules are switched off | 勾選 **The rules run on this account**。 |
| No rule is on | 開啟或新增一條規則。 |
| Run together with trade is off | 勾選 **Run together with trade**，或按 **Start exchange only**。 |
| Waiting for the session | 啟動帳號，等出現 **Online**。 |
| Waiting: not in a hideout | 角色必須在藏身處中。從那裡啟動。 |
| No exchange NPC in the hideout | 在遊戲中把 NPC 放到你的藏身處。那裡一有 NPC，交換所就會繼續。 |
| No free order slot | 領取或關閉一筆訂單，或調低 **Slots to keep free**。 |
| Gold at the reserve | 取得更多金幣，或調低 **Gold reserve** 或 **Minimum gold**。 |
| Daily gold limit reached, Daily limit reached | 等到隔天，或調高上限。 |
| Price too far from the market | 改價格，或改 **Price guard, %**。 |
| This price cannot be listed | 把價格或數量稍微改一下。 |
| No market price yet | 等下一次檢查，或使用 **Exact price**。 |
| Kept for purchases | 通貨在受保護的格子裡。用 **Also sell currency kept in protected cells** 允許。 |
| No room in the backpack, No stash tab has room | 清出背包或倉庫頁的空間。 |
| Paused for a while | 等待，它會自行繼續。 |
| You closed its order | 編輯規則，或把它關閉再開啟，讓它重新下單。 |
| Its order ended outside the exchange | 自己賣掉它買到的物品，再把規則關閉後開啟：它會從購買重新開始。 |
| Waits for your open order on this pair | 關閉或領取那筆訂單，規則就會繼續。 |
| At this amount the sale would ask far more than the spread | 提高每筆訂單的數量。 |
| Waiting for its items to be collected | 在 **Orders** 下按 **Collect**，或勾選 **Collect filled orders by itself**。 |
| Its time window is about to end | 不用做什麼：規則會在下一個時段繼續。 |
| Paused by the service | 通貨交換目前對所有人關閉。等待：你的規則會保留。 |

如果你在兩個瀏覽器視窗中改了規則，面板會詢問要保留哪一個：**Keep mine** 或 **Use the saved rules**。

[返回目錄](#contents)

<a name="tradenode-regional"></a>

## 速度與 helper

一次購買就是與賣家藏身處所在的遊戲伺服器之間的一段簡短對話。當那台伺服器在另一個大陸時，每一步都會花更久。

**helper** 是我們放在某個區域遊戲伺服器附近的伺服器。當賣家很遠時，由最靠近賣家的 helper 進行購買。你不必按任何東西。

- 訂閱內含的 helper 會自行使用，兩款遊戲都適用。
- 如果那一刻內含 helper 的所有名額都滿了，或賣家附近沒有 helper，購買會由主伺服器進行。沒有人有優先權：先到先得。
- 有了 Personal helper，你在所選城市有自己的位置，不必等空位。
- 靠近主伺服器的賣家會直接向他購買。這是正常的，並不比較慢。
- helper 讓購買更快。它無法保證買到：另一位買家仍可能搶先。

你能為速度做的事：

- 讓 **Game realm** 保持在 **Texas (US)**。
- 讓搜尋保持精確，帳號才不會忙著處理你不需要的物品。
- 依照[讓購買最快的設定清單](#tradenode-fast-setup)去做，最重要的是放了通貨的受保護格子和不加入公會。
- 查看 **Trade Logs**：展開某一列可看到每個階段的時間。

<a name="tradenode-fast-setup"></a>

### 讓購買最快的設定

每次購買都是前往賣家再回家的一趟路。遊戲在途中需要載入的東西越少，購買就越快。以下設定是快速購買的必要條件，由最重要排到較不重要。第 1 點和第 2 點最重要。

1. 放了通貨的 **Protected inventory slots**。保護格子，並指定你的搜尋用來付款的通貨：[設定方法](#tradenode-protected-cells)。這樣物品出現時，通貨已經在背包裡。數量請填滿一整疊，不要只填一部分。
2. 不要加入公會。角色不能在公會裡，否則遊戲每趟路都會載入公會倉庫。存放和補充都使用你自己的倉庫。
3. 倉庫分頁越少越好。一個放物品的 Quad 分頁和一個通貨分頁就夠了。
4. 藏身處的 NPC 越少越好。Ange 也不必在那裡：沒有她的藏身處也很好。她同時就是通貨交換 NPC，所以只有使用[商店上架](#tradenode-shop-listing)或[通貨交換](#tradenode-exchange)時才需要她。倉庫必須留著。
5. 好友名單留空，或讓好友越少越好。
6. 角色不要穿戴任何裝備。也不要把裝備留在背包裡：購買需要空間。
7. 使用低等級的角色。等級越低越好。最好是專門為 TradeNode 建立的角色。

<a name="tradenode-helpers"></a>

### 可以購買的 helper

它們在 **Billing** 的 **Optional services** 下，在有提供時出現。面板顯示城市和價格。它們同時服務你的 POE2 和 POE1 帳號。購買前請先新增遊戲帳號。Super Helper 名額還需要有效的訂閱。

- **Personal helper**（**Service 1** 和 **Service 2** 分頁）：在你選擇的城市為你服務，使用只有你的遊戲帳號在用的 IP 位址。每個城市一個。它的 30 天從顯示 **Ready** 時開始。架設可能需要半小時：這是正常的，耐心等待即可。如果無法架設成功，款項會退回你的餘額，一小時後可再試，或卡片會請你寫信給客服。
- **Super Helpers**（**Best speed**）：某城市中一台高速 helper 上的名額。付款後立即開始，效期 30 天。它忙碌時，購買會照一般方式進行。

在那個城市，你的購買會走你買的服務，而不是內含的 helper。

選單中的 **Helpers** 列出你擁有的：

- **Use this helper for my purchases** / **Use this slot for my purchases**：取消勾選即停止使用，勾選即再次使用。大約需要一分鐘。已付費的時間照常計算。
- 如果同一城市有 Personal helper 和 Super Helper 名額，請在那裡選擇使用兩者中的哪一個。
- **Add renewal to basket**：續訂 30 天，加在剩餘時間上。在 **Billing** 中完成付款。
- **Cancel service**（名額則是 **Cancel**）：結束服務。不退款。
- **Renew automatically from my balance**：如果餘額足夠，在到期前 24 小時續訂。

要更換 Personal helper，請開啟 **Billing** → **Optional services**，在同一城市按 **Replace my helper**。新的要付全額。舊的會一直運作到新的就緒為止。舊的不退款。

| 狀態 | 怎麼做 |
|---|---|
| **Awaiting payment** | 在 **Billing** 中完成付款。 |
| **Queued**、**Setting up** | 等待。付費天數尚未開始。 |
| **Ready**、**Active** | 運作中。 |
| **Grace** | 名額的付費時間已結束。它仍可再運作 24 小時。請續訂。 |
| **Expired** | 已不再運作。Personal helper 在短時間內仍可續訂：卡片顯示期限。名額必須重新購買。 |
| **Needs attention** | 寫信給客服。 |
| **Ended**、**Cancelled**、**Deleted** | 已經沒了。需要的話請買新的。 |

如果某項服務無法購買，面板會說明原因：暫停販售、全部售完、你需要有效訂閱，或該城市很快會重新開放。如果沒有任何說明，請詢問客服。

<a name="tradenode-no-helper"></a>

### 某次購買沒有使用 helper

這通常是正常的，不代表 helper 壞了。原因有：

- 購買在角色進入賣家藏身處之前就結束了：物品早已賣掉，或藏身處沒有讓角色進去。這種列顯示破折號，傳送失敗的列顯示 **Node**。這最常發生在很多買家想要的物品上。helper 在這裡改變不了什麼。
- 傳送在賣家門口失敗：展開的列中 **Hideout loading** 顯示 `timeout` 或 `failed`。即使傳送是由 helper 接手的，該列仍顯示 **Node**。
- 賣家靠近主伺服器，或賣家附近沒有 helper。你買的 helper 只服務它自己的城市，不是那個國家的所有城市。
- 那一刻內含 helper 的所有名額都被佔用了。
- 你自己的 helper 被關閉、還在架設中，或正在進行幾分鐘的維護。請看 **Helpers**。
- 賣家在服務還不認識的新遊戲伺服器上。

「每次購買後回家」的開關已經沒有了。每個帳號都這麼做，helper 不需要你做其他任何事。

如果你購買的 helper 所在城市的購買一直顯示 **Node**，即使 helper 是 **Ready** 且使用中，請附上兩三個 **Case** 編號寫信給客服。

[返回目錄](#contents)

<a name="tradenode-ips"></a>

## 額外 IP

額外 IP 讓一個群組可以再多同時執行 20 個搜尋。該群組還需要自己的 POESESSID；沒有的話，這個 IP 什麼也帶不來。它不會讓購買更快。

每個 IP 上還可以有一個 POE2 搜尋使用 [Search refresh](#tradenode-search-refresh)，所以有自己 IP 的群組可以有自己的一個重新整理的搜尋。

在 **Game accounts** 的 **Additional IPs** 下購買。如果面板顯示「The IP address limit has been reached」，代表全部賣完，目前無法購買。沒有人能說什麼時候會再有：請晚點再看。每位客戶最多可以有 8 個額外 IP；訂閱附帶的 IP 不計算在內。

1. 在 **Game accounts** 的 **Additional IPs** 下按 **Buy an IP**。從你的[餘額](#tradenode-balance)扣款。**Billing** → **Optional services** → **Main Node** 賣的是同一樣東西。
2. 等它就緒，通常幾分鐘。付費時間從那時開始。如果無法架設成功，款項會退回你的餘額。
3. 在 **Trade** 中開啟某群組的 **Group settings**。把 **Group IP** 設為 **Auto** 或該 IP。
4. 把該群組自己的 POESESSID 貼到 **POESESSID for this group**。
5. 啟動群組。

IP 屬於你的網站帳號，而不是某一個遊戲帳號。如果你改用同一款遊戲的另一個遊戲帳號，請先啟動那個帳號，再在它的群組中選擇該 IP。

<a name="tradenode-ip-blocks"></a>

### IP 組合

組合中的 IP 與單一 IP 的運作完全相同。只有付款方式不同。有提供時，多個 IP 可以合成一組販售。面板顯示組合大小和價格。組合以整組續訂和取消。其中的 IP 以兩個數字顯示，例如 IP 3.1 和 IP 3.2。每個可以分給不同的群組。

<a name="tradenode-ip-manage"></a>

### 遊戲、續訂和取消

- **Game**：**POE2**、**POE1** 或 **Split**。選 **Split** 時，輸入 20 個搜尋中每款遊戲分到幾個，按 **Save**。面板會說明這項變更會停止哪些搜尋。
- 只有一份訂閱時，IP 服務於你的訂閱目前使用的遊戲。
- **Auto-renew** 在到期前 24 小時從餘額付款。每一期只嘗試一次：如果餘額不足，IP 不會續訂，你會收到通知。請儲值餘額，然後自己按 **Renew**。開關會保持開啟，供下一期使用。
- **Renew** 立即再付一期。新的一期加在剩餘時間上。
- 到期後 IP 還能再運作一小段時間：卡片和期滿通知都會顯示期限。在這段時間內續訂，新的一期從原到期時間起算。之後群組會回到共用 IP，容納不下的搜尋會被停止。
- 在下列情況你會收到訊息：**Auto-renew** 關閉時的到期前幾天（「Additional IP expires soon」）、自動續訂失敗時，以及期滿時。訊息會寄到電子郵件；如果在[通知](#tradenode-notification-events)中為 Discord、Telegram 和面板彈出視窗勾選了 **Billing and service problems**，也會傳送到那裡。
- **Cancel** 立即移除它。不退款。

如果某群組的搜尋因為其 IP 回到帳號而停止：續訂或購買一個 IP，在 **Group IP** 中選擇它，然後啟動群組。

[返回目錄](#contents)

<a name="tradenode-logs"></a>

## Trade Logs：購買為什麼失敗

每一次嘗試都會記下物品、價格、賣家、結果和時間。

- **Trade log of this account** 開啟帳號的所有嘗試，**Log for this search** 開啟某一搜尋的嘗試。
- 在整個帳號的紀錄中，每一列都顯示它來自的群組和搜尋說明。你可以在那裡用 **Stop** 停止該搜尋。
- 可依 **Status** 篩選、變更排序，或依物品、賣家、說明或群組搜尋。時間為 UTC。
- 紀錄保留 15 天。
- 按某一列展開：**Purchase cycle** 顯示每個階段的時間，**Reason** 顯示確切原因，**Case** 是要傳給客服的編號。
- **Clear Trade Logs** 然後 **Confirm clear** 會刪除紀錄和由它們產生的統計。此操作無法復原。

<a name="tradenode-log-status"></a>

### 狀態

| Status | 代表什麼 |
|---|---|
| **Success** | 物品已買到。 |
| **Unknown** | 購買請求已送出，但沒有收到回應。物品可能已經買到。請檢查背包和倉庫。 |
| **In Demand** | 另一位買家已經搶先保留了這件物品。 |
| **Travel failed** | 角色沒有進到賣家的藏身處。最常見的原因是物品已經賣掉。什麼都沒買，也沒有付出任何通貨。[搶手物品](#tradenode-popular-items)常見。 |
| **Buy failed** | 角色到了那裡，但購買沒有完成。 |
| **Skipped hideout** | TradeNode 目前還無法在這位賣家的藏身處購買。不算嘗試。 |
| **Lost to buyer** | 另一位買家搶先了。 |
| **Lost to TradeNode** | 另一位 TradeNode 客戶更快。沒有人有優先權。不算你的失敗。 |
| **Item Gone** | 物品在傳送之前就已賣掉或下架。 |
| **Maintenance**、**Site Busy**、**Rate Limited** | 交易網站沒有回應請求。等待。 |
| **Not In Game**、**Unauthorized**、**Bad Query**、**Blocked** | 交易網站拒絕了請求。請看下面的原因。 |
| **Skipped spend limit** | 不應出現：TradeNode 沒有消費限額。如果看到它，請寫信給客服。 |

物品被其他買家搶走是正常的，尤其是便宜又熱門的物品。這不是你設定的錯。相關數字請看[購買為什麼失敗](#tradenode-why-lost)。

<a name="tradenode-why-lost"></a>

### 購買為什麼失敗，為什麼晚上更多

以下數字來自我們的資料：2026 年 12 月在 Path of Exile 2 上、開啟 **Force Teleport** 的購買。這些數字不是保證。

**大多數失敗是搶輸了。** 大約十次中有六次，遊戲接受了傳送，但物品在角色抵達之前就賣掉了。大約五次中有一次，物品在提出傳送之前就已經賣掉。

**下午和晚上失敗的購買比較多。** 從 2026 年 12 月 19 日起就是這樣，時間落在 11:00 到 21:00 UTC 之間。每天的時段不一樣。

- 從 12 月 21 日起，交易網站在這些時段很晚才送出新的上架物品。平常上架後 1 到 2 秒就會收到。尖峰時有一半晚 5 到 10 秒，有時晚 15 秒以上。
- 12 月 19 日和 20 日則是交易網站和遊戲回應很慢。
- 它同時影響所有帳號和所有搜尋。問題發生在上架物品到達 TradeNode 之前，所以任何設定都改變不了。我們不知道會不會一直這樣。

晚到的代價：

| TradeNode 提出傳送的時間 | 物品已經沒了 |
|---|---|
| 上架後 3 到 4 秒 | 100 次中約 2 次 |
| 上架後 8 到 11 秒 | 100 次中約 20 次 |
| 上架後 15 秒 | 超過一半 |

如果那時物品還在賣，買到的機會和冷門時段一樣好。

**藏身處並不是只讓一位買家進去。** 我們沒有發現任何這種規則的跡象。三次造訪中有兩次，包括尖峰時段，裡面還有兩位以上的其他玩家。一個藏身處大約能容納 30 名玩家。再多遊戲就會顯示已滿：大約每 2,000 次傳送發生一次。

**一件物品只屬於一位買家。** 遊戲會把物品保留給它第一個放進去的買家。開啟 **Force Teleport** 時其他人也可以過去，但通常是第一位拿到。

**誰先到誰決定。** 抵達時裡面沒有別人，10 件中大約買到 9 件。已經有兩位以上的人時，大約 5 次中 1 次；超過十位時幾乎買不到。

**人潮擠爆時藏身處可能進不去。** 非常搶手的物品，賣家的藏身處有時完全不讓角色進去，多半是很多買家同時過去的時候。不會付出任何通貨。任何設定都改變不了。

**你搜什麼最重要：**

| 物品 | 買到的比例 |
|---|---|
| 很少有其他買家要，或大量上架 | 10 次中約 8 次 |
| 非常搶手 | 10 次中 3 到 4 次 |
| 最有名的那些 | 10 次中約 1 次 |
| 價格低於行情一半 | 10 次中約 2 次 |
| 價格接近行情 | 10 次中 4 到 5 次 |

價格高本身並不吃虧。

你可以做的事：

- 準備足夠的通貨。通貨不足是唯一常見又能由你自己解決的原因：大約每 100 次失敗有 5 次，但在少數帳號上是主要原因。這種列顯示 `send_failed`，且 **Buy attempts** 為 1 次以上。請看[受保護格子](#tradenode-protected-cells)。
- 只搜你需要的東西。帳號為了一件物品出門時，下一件就得等著，每多一秒機會就少一點。搜尋多本身不是問題；問題是搜到你不需要的東西。
- 加上比較少人在找的物品搜尋。

沒有用的做法：關閉 **Force Teleport**、馬上再試一次已賣掉的物品（它幾乎不會過一下又回來）、避開遠的賣家（只要傳送被接受，賣家遠並不吃虧）。

<a name="tradenode-log-reasons"></a>

### 原因與處理方法

展開列中的 **Reason** 顯示以下代碼之一。Discord 和 Telegram 的訊息用文字表達同樣的意思。舊版訊息比較短：「The game refused the next step」是 `continue_refused`，「The game refused the trip to the seller」是 `whisper_refused`。

不需要修正：

| Reason | 發生了什麼 |
|---|---|
| `continue_refused`、`item_gone` | 遊戲收到請求時物品已經賣掉了，所以傳送沒有開始。沒有付出任何通貨。馬上再試也沒有用。 |
| `continue_refused`，且 **Travel request** 花了 13.5 秒以上 | 賣家的藏身處沒有及時回應。可能有很多買家同時過去。沒有付出任何通貨。 |
| `sold_before_entry` | 角色還在路上時，另一位買家把物品買走了。沒有付出任何通貨。 |
| `lost_to_other_buyer`、`not_found` | 角色到了賣家的商店，但物品已經被拿走了。沒有付出任何通貨。 |
| `send_failed` 且 **Travel failed**，**Travel request** `ok` | 遊戲接受了傳送，但賣家的藏身處沒有讓角色進去。多半發生在非常搶手的物品上、很多買家同時過去的時候。沒有付出任何通貨。 |
| `send_failed` 且 **Travel failed**，**Travel request** `failed` | 請求沒有送出。沒有付出任何通貨。 |
| `purchase_timeout`，**Buy attempts** 0 次 | 角色在藏身處裡，但商店沒有出現。沒有付出任何通貨。把確認時間調長沒有用。 |
| `unlearned` | 賣家的藏身處是 TradeNode 目前還不認識的。它會隨時間學習新的藏身處。 |

你可以檢查的情況：

| Reason | 成因 | 怎麼做 |
|---|---|---|
| `send_failed` 且 **Buy failed**，**Buy attempts** 1 次以上 | 通貨不夠付這個價格。遊戲沒有把物品賣給你。 | 在補充用倉庫頁和受保護格子中多放這種通貨，或在[通貨過濾](#tradenode-currency-filter)中設定 **Max**。 |
| `send_failed` 且 **Buy failed**，**Buy attempts** 0 次 | 角色到了商店，但在付款前購買被中止：通貨不足、背包沒有空位，或賣家改了上架內容。 | 如果一再發生：檢查通貨和背包。 |
| `failed_after_5_attempts` | 五次購買請求都沒有被接受。 | POE2：在遊戲用戶端中手動向 Ange 買一件物品。檢查通貨、金幣和背包空間。 |
| `purchase_timeout`，**Buy attempts** 1 次以上 | 購買請求已送出，但遊戲沒有及時確認。 | 查看背包。確認有空位。如果你把 **Give a purchase this long to confirm** 調得很短，請調高。 |
| `travel_timeout` | 遊戲沒有及時讓角色進入藏身處。多位買家同時去找同一位賣家，或遊戲伺服器很慢時會發生。 | 搶手物品屬正常現象。如果連便宜、普通物品的傳送也這樣結束，請寫信給客服。 |
| `whisper_refused` | 傳送沒有開始。多半是角色還在忙或正在重新連線，有時是物品已經賣掉了。沒有付出任何通貨。 | 如果持續超過一小時：停止再啟動帳號，還是不行就寫信給客服。 |
| `session_lost` | 購買途中遊戲工作階段結束了。 | 不要在其他地方登入這個帳號。檢查帳號卡片。 |
| `not_in_game` | 交易網站看不到這個帳號在遊戲中。 | POESESSID 必須來自同一個遊戲帳號。重新複製並貼上。帳號必須是 **Online**。 |
| `unauthorized` | 交易網站拒絕了 POESESSID。 | 複製新的並貼上。 |
| `rate_limited` | 短時間內請求太多，所以略過了這一次。 | 不用做任何事。減少搜尋或縮小範圍會有幫助。不要在其他任何地方使用同一個 POESESSID。 |
| `bad_query` | 交易網站不接受該搜尋。 | 在交易網站上開啟它，檢查聯盟，重新新增。 |
| `cancelled_before_send` | 在購買之前停止了：是你或服務停止了搜尋或帳號。什麼都沒買。 | 不用做任何事。 |
| `cancelled_after_send` | 購買請求送出後停止了。 | 檢查背包和倉庫。 |
| `unknown_confirmation`、`unknown_ambiguous` | 購買請求已送出，但結果未知。它不會重送，所以不會重複付款。 | 檢查背包和倉庫。 |
| `ambiguous_duplicate` | 賣家有好幾件相同的物品，無法分辨哪一件才對。什麼都沒買。 | 不用做任何事。 |
| `maintenance`、`site_busy` | 交易網站正在維護或負載過重。 | 等待。 |
| `blocked` | 交易網站拒絕了請求本身。 | 等一會兒。如果持續發生，請寫信給客服。 |

在 POE2 上，某個上架物品付不起之後，帳號會在 5 分鐘內略過同一通貨中該價格或以上的上架物品。設定 **Max** 在你付得起範圍內的[通貨過濾](#tradenode-currency-filter)可以避免這類嘗試。

<a name="tradenode-bought-not-found"></a>

### 紀錄顯示 Success，卻找不到物品

**Success** 表示遊戲已確認物品進入角色的背包，之後 Auto-stash 會把它放進倉庫。尋找方法：

1. 用該帳號的角色登入遊戲並開啟倉庫。
2. 在倉庫的搜尋欄輸入物品名稱，並查看所有倉庫頁。紀錄顯示的是英文名稱：如果你的遊戲是其他語言，物品名稱會不同，請改用它詞綴中的字詞搜尋，或對照紀錄中的圖片尋找。選擇 **Use any tab with room** 時，放不進指定倉庫頁的物品會放到其他倉庫頁。大型物品（例如弓）需要一整塊符合其大小的空位，所以可能和小型物品不在同一個倉庫頁。
3. 也請查看背包；如果你存放到公會倉庫，也要看那裡；如果開啟了 **List the bought item in my shop**，還要看商店分頁。

紀錄列中的 `4 [9, 8]` 是賣家倉庫中的倉庫頁和位置，不是你的。

如果到處都找不到，請不要按 **Clear Trade Logs**。展開該列，把 **Case** 下的編號傳給客服。

<a name="tradenode-log-details"></a>

### 展開列中的各行

| 行 | 意思 |
|---|---|
| **Travel requests** | 向遊戲請求傳送的次數。通常是 1。 |
| **Buy attempts** | 購買請求送出的次數。0：根本沒走到購買這一步，所以沒有付出任何通貨。 |
| **Force teleport** | 該選項是否有勾選。 |
| **Continue sent** | 是否要求遊戲照樣前往。 |
| **Send committed** | 購買請求是否已送往遊戲。 |
| **Seller instance entered** | 角色是否進入了賣家的藏身處。 |
| **Packet / delivery** | 這次嘗試如何結束。失敗傳送上的 `cancelled` 表示它在購買之前就結束了，並不是有人取消了它。 |

兩次傳送請求是正常的，不是兩次購買。你絕不會為此付兩次錢。兩種情況下會出現：

- **Force Teleport** 是關閉的，而遊戲回應說另一位買家已經在購買該物品。帳號接著再請求一次，要求照樣前往。
- POE2：物品太新，遊戲還不認識它。片刻之後會再請求一次。開啟 **Force Teleport** 時也會發生。

<a name="tradenode-popular-items"></a>

### 搶手物品常常搶不到

很多人想要的物品，或價格遠低於行情的物品，在同一秒內會被非常多買家看到。遊戲第一個放進去的人拿到它。所以對這類物品來說，**Travel failed**、**In Demand** 和 **Lost to buyer** 是正常的。在我們的資料中，最有名的物品大約 10 次只成功 1 次，其他非常搶手的物品 10 次中 3 到 4 次，低於行情一半的物品 10 次中約 2 次。

價格高本身並不吃虧。沒有任何設定能讓你穩贏搶手物品。helper 只能讓傳送開始之後的部分更快。

有些日子，尤其是下午和晚上，情況糟得多，儘管你什麼都沒改。不要因此更改設定：請看[購買為什麼失敗，為什麼晚上更多](#tradenode-why-lost)。

要測試一切是否正常，請為一件沒人急著搶的便宜物品新增搜尋。如果買到了，你的帳號就沒問題。如果對這類物品的傳送整天都失敗，請附上幾個 **Case** 編號寫信給客服。

想買到更多，請使用較少人在找的物品搜尋。

<a name="tradenode-no-purchases"></a>

### 完全沒有任何購買

從上到下依序檢查：

1. **Game accounts**：帳號是 **Online**。如果不是，請參閱[帳號無法啟動](#tradenode-not-starting)。
2. **Trade**：搜尋上方沒有橫幅。如果有，請參閱[交易停止](#tradenode-stopped)。
3. 搜尋顯示 **Monitoring**。如果不是，請參閱[搜尋狀態](#tradenode-search-states)。
4. 在交易網站上開啟該搜尋。如果那裡沒有出現新物品，就沒有東西可買：把條件放寬。如果那裡有出現而這裡沒有，請參閱[搜尋狀態](#tradenode-search-states)。
5. 搜尋的聯盟就是角色的聯盟。
6. 如果[通貨過濾](#tradenode-currency-filter)開啟了，賣家要求的通貨有勾選的列。
7. **Trade Logs** 不是空的。那就看上面的原因說明。如果嘗試已經停止，請看下方。
8. 每次購買都失敗：在 POE2 上手動向 Ange 買一件物品，然後檢查通貨和金幣。

**之前有很多嘗試，現在卻完全沒有。** 帳號是 **Online**、沒有橫幅、搜尋顯示 **Monitoring**，但 **Trade Logs** 在 10 到 15 分鐘內完全沒有任何嘗試。這時在該帳號上按 **Stop & release**，等它顯示 **Stopped**，再按 **Start**。更改搜尋或重新貼上 POESESSID 在這裡通常沒有幫助。如果之後仍然沒有嘗試，請寫信給客服，並附上帳號名稱和最後一次嘗試的時間。

如果這些都沒問題，仍然不購買，請附上某次失敗購買的 **Case** 編號寫信給客服。

<a name="tradenode-log-stages"></a>

### 階段、地點和時間

階段有：**Listing fetch**、**Travel request**、**Hideout loading**、**Seller window**、**Buy**。

在賣家城市下方，每一列顯示購買是經由什麼完成的：

| 值 | 意思 |
|---|---|
| **Helper** | 訂閱內含的 helper。 |
| **Your helper** | 你的 Personal helper。 |
| **Your helper slot** | 你的 Super Helper 名額。 |
| **Node** | 執行你帳號的主伺服器。 |
| 破折號 | 嘗試在選定地點之前就結束了。 |

[返回目錄](#contents)

<a name="tradenode-stopped"></a>

## 交易停止：怎麼辦

開啟 **Trade**，閱讀搜尋上方的橫幅。

- 以「Trading stopped」開頭的紅色橫幅來自倉庫。排除原因後按 **Resume**。儲存變更過的 Auto-stash 設定也會讓交易繼續。
- 黃色橫幅表示交易被暫停。原因消失後它會自行結束。
- 帳號本身停止了：請參閱[帳號被停止](#tradenode-account-stopped)。

如果你要進遊戲修正某件事，請先按 **Stop & release**，之後再按 **Start**。如果橫幅還在，按 **Resume**。

<a name="tradenode-stash-stops"></a>

### 倉庫造成的停止

| 橫幅顯示 | 怎麼做 |
|---|---|
| The backpack has no room for the item being bought. | Auto-stash 是關閉的。開啟它，或在遊戲中清出背包後按 **Resume**。 |
| Every target tab is full. | 清出某個目標倉庫頁，或新增另一個倉庫頁名稱。 |
| No stash tab would take the items. | 清出空間可能沒用。檢查指定的倉庫頁是一般倉庫頁，而且你的公會階級可以放入物品。指定其他倉庫頁。 |
| The stash could not be used. | 檢查倉庫頁名稱和受保護的格子，按 **Resume**。 |
| The refill currency ran out. | 把通貨放進補充用倉庫頁，按 **Resume**。 |
| The auto-stash settings cannot be applied. | 橫幅會指出是哪個設定：見下方。 |
| An item was left held on the cursor. | **Resume** 沒有用。按 **Stop & release**，然後按 **Start**。 |
| A stash action had no effect in the game. | 按 **Resume**。如果又停止，按 **Stop & release**，然後按 **Start**。 |
| Auto-stash could not finish in five visits. | 檢查是否有滿的倉庫頁、背包中是否有任務物品，按 **Resume**。 |
| An item in the backpack is unknown to the size table of this build. | 在遊戲中把那件物品移出背包，按 **Resume**。把它的名稱告訴客服。 |
| The stash phase was cancelled. | 按 **Resume**。 |
| The stash phase sent more packets than one visit allows. | 按 **Resume**。如果一再發生，請寫信給客服。 |
| A packet the deposit needs is not known to this build. | 這個你無法修正。寫信給客服。在問題解決前可以關閉 Auto-stash。 |
| No cause was reported. | 按 **Resume**。如果一再發生，按 **Stop & release**，然後按 **Start**。 |

「settings cannot be applied」（設定無法套用）可能的意思：

| 細節 | 怎麼做 |
|---|---|
| No target tab is named（沒有指定任何目標倉庫頁） | 在 **Deposit into these stash tabs** 中新增倉庫頁，或選擇 **Use any tab with room**。 |
| No guild target tab is named（沒有指定任何公會目標倉庫頁） | 在 **Deposit into these guild stash tabs** 中新增一個。 |
| None of the target tab names matches（沒有任何目標倉庫頁名稱相符） | 重新從遊戲中複製倉庫頁名稱。檢查 **Deposit into** 是否選對倉庫。 |
| None of the currency source tab names matches（沒有任何通貨來源倉庫頁名稱相符） | 對 **Refill protected cells from** 及其倉庫頁做同樣檢查。 |
| The protected cells do not fit（受保護的格子與背包不符） | 按 **Clear all**，重新選擇格子。 |

背包中的任務物品可能讓存倉一再停止。在遊戲中把它拿出來，或保護它所在的格子並且不指定通貨。

<a name="tradenode-holds"></a>

### 交易被暫停

| 成因 | 怎麼做 |
|---|---|
| 沒有 POESESSID | 貼到帳號的標題列。 |
| 交易網站拒絕了 POESESSID | 複製新的貼上，重新啟動搜尋。 |
| 沒有任何搜尋開啟 | 啟動一個搜尋。 |
| 交易網站表示帳號沒有登入遊戲 | 等到帳號顯示 **Online**。然後複製這同一個遊戲帳號的 POESESSID 再貼一次，即使值相同也一樣。 |
| 交易網站拒絕了某個搜尋 | 聯盟可能已結束。修正或移除該搜尋，然後按 **Stop & release** 和 **Start**。 |
| 設定無效 | 開啟各搜尋，檢查後重新儲存。 |
| 服務失去了某筆購買的追蹤 | 它會暫停，以免重複付款。通常幾分鐘內就會解除。當帳號卡片表示正在結清某筆購買時，請等待。否則按 **Stop & release**，然後按 **Start**。帳號停止後，標記 `engine_control_lost` 可能還留在卡片上：它不會阻擋任何事，等帳號的搜尋再次執行時就會消失。 |
| 橫幅要求更新某台伺服器或節點 | 這不是你能修的。寫信給客服。 |

<a name="tradenode-account-stopped"></a>

### 帳號被停止

| 訊息或成因 | 怎麼做 |
|---|---|
| 金幣低於 **Minimum gold** | 取得金幣，或調低 **Minimum gold**，然後按 **Start**。 |
| 有人登入了帳號，遊戲工作階段因此結束 | 離開遊戲用戶端，按 **Start**。如果不是你本人，請更改遊戲帳號的密碼。 |
| 登入以錯誤結束 | 看卡片上的內容。參閱[帳號無法啟動](#tradenode-not-starting)。 |
| 沒有及時上線 | 按 **Start**，並盡快回應代碼或角色提示。 |
| 訂閱已結束 | 在 **Billing** 中續訂，按 **Start**。 |
| 被客服停止：**Recent activity** → **Session** 顯示「Stopped by support.」 | 寫信給客服。 |
| 伺服器離線了 | 等待。它會自行回來。 |
| 伺服器更新後要求輸入密碼 | 輸入後按 **Sign in**。儲存密碼即可避免這種情況。 |

<a name="tradenode-searches-stopped"></a>

### 搜尋被關閉

你會收到 **Searches stopped** 訊息，附上以下其中一個原因：

- 角色在 10 分鐘內沒有回到遊戲中。啟動帳號，等出現 **Online**，啟動搜尋。
- 群組自己的 IP 回到了帳號：該 IP 到期或被取消。續訂它，或在 **Group IP** 中選另一個。
- 沒有空位：該 IP 或該 POESESSID 上已經有 20 個搜尋在執行。停止一些，或參閱[額外 IP](#tradenode-ips)。
- 群組的 IP 無法使用。把 **Group IP** 設為 **Auto** 並啟動群組。
- 交易網站拒絕了 POESESSID。貼上新的並啟動它們。

[返回目錄](#contents)

<a name="tradenode-not-starting"></a>

## 帳號無法啟動

當 **Start** 呈灰色或被拒絕時，卡片會說明原因。

| 面板顯示 | 怎麼做 |
|---|---|
| 訂閱已過期，或沒有訂閱 | 在 **Billing** 中購買或續訂。 |
| 訂閱被客服凍結 | 寫信給客服。你的剩餘天數會保留。 |
| 訂閱被客服作廢 | 寫信給客服，或購買新的。 |
| 你的電子郵件地址尚未確認 | 開啟郵件中的連結，或按 **Send the link again**。 |
| 這款遊戲的另一個帳號正在執行 | 在它上面按 **Stop & release**，等出現 **Stopped**。 |
| 另一款遊戲的帳號正在使用訂閱 | 停止那個帳號，或也為這款遊戲購買訂閱。 |
| 你的另一個帳號仍在使用訂閱 | 如果有帳號正在執行，在它上面按 **Stop & release**，等出現 **Stopped**。如果沒有帳號在執行，一分鐘後再按 **Start**。如果訊息一直出現，請照[這些步驟](#tradenode-last-work)做。 |
| 先前使用你訂閱的帳號正在收尾 | 幾秒後再按 **Start**。兩分鐘後仍被拒絕：參閱[帳號正在收尾](#tradenode-last-work)。 |
| 排程把這段時間分給了另一個帳號 | 在它自己的時段或空檔啟動，或把排程設為 **Off**。 |
| 需要密碼 | 輸入並儲存。 |
| 正在為帳號準備位址 | 等約一分鐘，再按 **Start**。 |
| 伺服器正在更新 | 等橫幅顯示的更新結束。 |
| 無法連線到伺服器 | 稍後再試。如果持續發生，請寫信給客服。 |
| 沒有指派伺服器，或沒有可用位址 | 寫信給客服。 |
| 遊戲尚未開放 | 這款遊戲的交易目前關閉，常常是在遊戲更新之後。留意 **Changelog**。 |

<a name="tradenode-signin-fails"></a>

### 登入失敗

1. 閱讀帳號卡片上的原因。
2. 檢查電子郵件和密碼：用它們在一般遊戲用戶端或官方網站登入。然後在這裡停止帳號，開啟 **Account & session**，重新輸入。
3. 只輸入最新的代碼。較舊的代碼不再有效。如果沒收到郵件，檢查垃圾郵件匣，按 **Stop & release**，等一分鐘，再按 **Start**。
4. 帳號必須在你選的遊戲（POE2 或 POE1）中有角色。
5. 檢查 **Game realm**。
6. 在遊戲用戶端中把角色帶到它自己的藏身處，然後離開遊戲。從某些其他地點，服務無法進入遊戲。
7. 遊戲剛更新或遊戲維護期間，沒有人能登入。請等待。
8. 出錯後不要一再按 **Start**。每次嘗試之間等幾分鐘。

如果仍然失敗，請把卡片上的文字寫給客服。絕對不要傳送你的密碼。

[返回目錄](#contents)

<a name="tradenode-notifications"></a>

## 通知

1. 開啟 **Notifications**。
2. 按 **Link Discord** 或 **Link Telegram**，依步驟操作。
3. 為每個管道分別勾選你要的事件。
4. 按 **Send a test**。每分鐘可用一次。

**Unlink** 會中斷某個管道的連結。

訂閱有效期間，在這裡連結 Discord 還會自動在我們的 Discord 伺服器給你 TradeNode 身分組，隨之開放私人的 TradeNode 頻道。不需要任何人手動給你。如果沒有身分組，請確認你加入伺服器用的是這裡連結的同一個 Discord 帳號。如果仍然沒有，請寫信給客服。

<a name="tradenode-notification-events"></a>

### 事件

| 分組 | 事件 |
|---|---|
| 需要你處理 | **Waiting for you**、**Trading stopped**、**A POESESSID was refused**、**Account stopped**、**Searches stopped**、**Scheduled sign-in failed** |
| 連線 | **Session dropped**、**Search rate limited**、**Server problems**、**Server updates** |
| 購買 | **Purchases**、**Failed purchases**、**Purchase summary** |
| 商店（POE2） | **Item listed in your shop**、**Shop listing problems** |
| 通貨交換（POE2） | **Exchange order placed**、**Exchange order filled**、**Exchange: stash tab full**、**Exchange: gold limit**、**Exchange problem**、**Exchange stopped** |
| 服務 | **Updates**、**Service notices**、**Payments and services**、**Billing and service problems** |

以下一開始是關閉的：**Purchases**、**Failed purchases**、**Search rate limited**、**Item listed in your shop**、**Exchange order placed** 和 **Exchange order filled**。如果想要每一項都收到訊息，請勾選。

- **Purchase summary** 依你的選擇每 1、3、5、9、12 或 24 小時傳送一次，且只在有嘗試過東西時傳送。更改間隔並儲存後，會從那一刻重新開始計算：第一份摘要在一個完整的間隔之後傳送，且只涵蓋這段時間。
- **Billing and service problems** 也會通知你：額外 IP 即將到期、它的自動續訂失敗，或它的期限已滿。
- **Message contents** 設定購買訊息包含哪些行及其順序。**Preview** 顯示預覽。
- 要讓某一個搜尋靜音，開啟 **Edit this search**，取消勾選那裡的通知方框。

<a name="tradenode-popups"></a>

### 面板上的彈出視窗和音效

- **Show pop-ups on this panel** 開啟和關閉彈出視窗。面板必須是開著的。
- **Close a pop-up after (seconds)**：0 到 3600。0 表示一直保留到你關閉。
- **Play a sound** 開啟音效。選擇音效和音量。沒有聲音：在頁面任意處點一下，瀏覽器需要這樣。

如果 Discord 或 Telegram 收不到訊息，請檢查訂閱是否有效、管道是否已連結、該事件是否在對應欄勾選，以及 **Send a test** 是否收得到。在 Discord 中，允許來自伺服器的私訊。在 Telegram 中，不要封鎖機器人。

[返回目錄](#contents)

<a name="tradenode-subscriptions"></a>

## 帳單

**Billing** 包含 **Optional services**、**Subscription**、**Balance**、**Licence keys**、**Billing history** 和 **Orders**。付款前可在那裡看到價格。

**Subscription** 有一列給 POE2、一列給 POE1，各有自己的到期日。

- 購買：在該列按 **Buy 30 days for POE2** 或 **Buy 30 days for POE1**，或 **Pay … from balance**。餘額足夠時才有那個按鈕。
- 續訂：按 **Renew POE2 for 30 days** 或 **Renew POE1 for 30 days**。30 天會加在剩餘天數上，所以提早續訂不會損失任何東西，自動續訂開啟時也是如此。額外 IP 和 helper 也一樣。到期後也可以續訂。
- 自動續訂：勾選 **Renew POE2 automatically from my balance**（POE1 同樣）。它在到期前 24 小時付款。如果餘額太低，不會扣款，你會收到一封電子郵件。每期只嘗試一次：儲值後請手動續訂。開關在下一期仍保持開啟。已經結束的訂閱不會自行續訂。
- 被客服凍結：帳號被停止，剩餘天數保留。寫信給客服。

有時新訂閱沒有空位，或第一個 30 天價格較高。**Billing** 會在你付款前告知。訂閱有效期間續訂維持一般價格。如果讓它結束而所有名額都被佔滿，重新開始的費用和新訂閱一樣。所以請及時續訂。

<a name="tradenode-pay"></a>

### 支付訂單

在面板中，你用加密貨幣付款。面板不接受信用卡或金融卡，也不接受 PayPal。在 **Pay with** 中選擇幣種：它列出目前可用的幣種。請在付款單到期前，用同一網路傳送與顯示完全相同的金額。

| 訂單狀態 | 怎麼做 |
|---|---|
| **Awaiting payment** | 付款。**Pay** 或 **Resume payment** 會再次開啟付款單。helper 的訂單可用 **Cancel invoice** 取消。 |
| **Paid** | 完成。 |
| **Under review** | 款項需要人工檢查，例如金額不符。如果持續太久，或想再次匯款之前，請寫信給客服。使用 USDT 時，如果在訂單時限內收到與顯示完全相同的金額，訂單也會自行完成。 |
| **Expired** | 時間已過。不要支付：請建立新訂單。如果你已經匯款，錢不會遺失：請附上訂單編號寫信給客服，客服可以把款項記入這筆訂單。 |
| **Canceled** | 已取消。 |

**用信用卡或金融卡：** 在交易平台 Digiseller、Plati 或 FunPay 之一購買 TradeNode 金鑰，然後在 **Billing** 中[把它當作兌換券兌換](#tradenode-vouchers)。如果在 Digiseller 購買後開啟的頁面顯示 Digiseller 沒有回應，什麼都沒有遺失：幾分鐘後再開啟同一個連結即可。

**試用與退款：** TradeNode 沒有試用期，付款後不退款。如果你不確定，請在付款前先閱讀[什麼是 TradeNode](#tradenode)，並在我們的 Discord 伺服器詢問。

加密貨幣付款需要一些時間由網路確認。在時限最後幾分鐘送出的付款同樣有效：即使在那之前顯示 **Expired**，一旦找到款項，訂單就會自行變成 **Paid**。如果你已付款但訂單沒有變化，請附上訂單編號寫信給客服。

<a name="tradenode-balance"></a>

### 餘額

在 **Balance** 下儲值。面板顯示最小和最大金額。餘額用於支付訂閱、額外 IP、helper 和自動續訂。餘額不能提領為現金。

<a name="tradenode-vouchers"></a>

### 兌換券

一組兌換券金鑰（voucher key）提供你所選遊戲的 30 天 TradeNode。

兌換：把金鑰貼到 **Voucher key**，按 **Redeem voucher**，然後按遊戲的按鈕。

購買：在 **Buy voucher keys** 下選擇數量，每筆訂單 1 到 20 組。付款後在 **Orders** 中按 **Reveal voucher keys**。金鑰只顯示一次，同時也會寄到電子郵件。請妥善保存。

這個按鈕會在訂單頁面和 **Orders** 中保留七天，或直到你按下為止，郵件無法送達時也一樣。如果你還沒有開啟金鑰，郵件也沒收到，例如地址有誤，請附上訂單編號寫信給客服：客服可以把金鑰寄到正確的地址。

- 被拒絕的金鑰不會被用掉。訊息會說明原因：例如目前可能沒有新訂閱的空位。請稍後再試或詢問客服。在所有名額已滿時以較高價格購買的金鑰不需要空位，只需要一個空閒的 IP 位址。如果沒有空閒的 IP，面板會給出同樣的回答：「All places on the server are taken right now」。這時請不要再買金鑰，請聯絡客服。
- **Pending subscription credits**：按 **Apply (+30 days)** 並選擇遊戲。

<a name="tradenode-fixer-keys"></a>

### POEFixer 的授權金鑰

**Licence keys** 販售用於你電腦上 POEFixer 程式的金鑰。它們不是 TradeNode 訂閱，而 TradeNode 訂閱也不是該程式的金鑰。

1. 選擇金鑰種類、數量（1 到 50）和天數（1 到 365）。
2. 按 **Buy keys** 並付款。
3. 你的金鑰在 **Your keys** 下。**Copy** 複製一組。天數從金鑰第一次使用時開始計算。

[返回目錄](#contents)

<a name="tradenode-security"></a>

## 網站帳號安全

開啟 **Settings**。

- **Change password** 會在所有裝置上登出你。如果你用 Google 登入，請按 **Signed in with Google, or forgot your password? Email me a set-password link**，並從郵件中設定密碼。
- **Change email**：輸入新地址，按 **Send confirmation link**。在你開啟連結之前仍沿用舊地址。
- **Signed-in devices** 顯示你在哪些地方已登入。**Sign out everywhere** 結束全部。

要開啟雙重驗證，輸入目前密碼，按 **Set up authenticator**，用驗證器應用程式掃描代碼，輸入它的代碼，按 **Turn on two-factor**。保存十組復原碼：它們只顯示一次，每組只能用一次。然後重新登入。

要關閉它，按 **Turn off two-factor**。**Replace recovery codes** 產生十組新的，舊的失效。

手機遺失：用復原碼登入，然後重新設定。復原碼用完了：寫信給客服並告知你帳號的電子郵件地址。

客服不會有任何人向你索取密碼、登入代碼、復原碼或 POESESSID。不要把它們傳給任何人。

要刪除你的網站帳號及其資料，請寫信給客服。

[返回目錄](#contents)

<a name="tradenode-help"></a>

## 更新、客服與常見問題

面板選單中的 **Changelog** 列出變更內容。同樣的內容也會發布在我們的 Discord 伺服器。

伺服器更新期間，面板會顯示橫幅。交易會暫停。更新結束後，原本在執行的每個帳號都會自行重新啟動並繼續交易。更新期間由你自己停止的帳號會維持停止。沒有儲存密碼的帳號之後可能會要求輸入密碼。

如果按鈕沒有反應，或面板表示頁面已過時，請重新整理頁面再按一次。

客服：我們的 [Discord 伺服器](https://discord.gg/ysg64jfG62)。面板中凡是要你寫信給客服的地方，都會顯示目前的聯絡方式。

請附上：哪款遊戲、面板中的帳號名稱、訊息或橫幅的文字，以及購買的 **Case** 編號或訂單編號。絕對不要傳送密碼、代碼、voucher key 或 POESESSID。

<a name="tradenode-faq"></a>

### 常見問題

*我的電腦必須開著嗎？* 不用。電腦關機時 TradeNode 照樣運作。搜尋開始執行後就可以關閉面板。

*我的角色必須在我的電腦上在線嗎？* 不用。請離開遊戲：TradeNode 會自己登入帳號。

*哪個 Game realm 最好？* **Texas (US)**。面板中標示為 **Best**。這些伺服器區域是遊戲的登入伺服器。對 TradeNode 來說，離你家近的區域並不重要，因為你的電腦完全不參與。

*交易時我可以玩遊戲嗎？* 不能用同一個遊戲帳號。先按 **Stop & release**，或用另一個帳號玩。

*它會買已經上架的物品嗎？* 不會。搜尋只買你啟動它之後才上架的物品。

*Search refresh 會買得更快嗎？* 不會。它會重複執行每個 IP 上的一個搜尋，抓到即時搜尋漏掉的上架物品：參閱 [Search refresh](#tradenode-search-refresh)。

*兩個帳號可以同時交易嗎？* 每款遊戲各一個，且每款遊戲各需一份訂閱。同一款遊戲的兩個帳號要輪流，即使有兩份訂閱也一樣：參閱[排程](#tradenode-schedule)。

*有消費限額嗎？* 沒有。請在搜尋中設定價格上限，並使用[通貨過濾](#tradenode-currency-filter)。

*為什麼買了一件我不想要的物品？* 它符合你的某個搜尋。在 **Trade Logs** 中展開它的那一列，看看是哪一個，並把那個搜尋的條件收緊。

*為什麼買到的物品不在我的倉庫裡？* 先檢查背包：只有當背包超過你設定的百分比時才會開始存倉。蓋到沒有指定通貨的[受保護格子](#tradenode-protected-cells)的物品會留在那裡。然後檢查其他倉庫頁，POE2 上若開啟了上架，也檢查商店。

*我需要 POEFixer 金鑰嗎？* 不用。TradeNode 有自己的訂閱。

*它也會製作或打地圖嗎？* 不會。TradeNode 只做交易：它購買、使用倉庫，在 POE2 上還會上架物品和使用通貨交換。

*這件物品是哪個搜尋買的？* **Trade Logs** 中它的那一列會顯示群組和搜尋說明。

*遊戲更新後它還能運作嗎？* 在服務為新版本做好準備之前，它可能會暫停。**Changelog** 和我們的 Discord 伺服器會說明何時恢復。

*我可以用信用卡或金融卡付款嗎？* 面板不行，但在交易平台 Digiseller、Plati 和 FunPay 可以：參閱[支付訂單](#tradenode-pay)。

*有試用或退款嗎？* 沒有。TradeNode 沒有試用期，付款後不退款。

*對我的遊戲帳號安全嗎？* 不，沒有人能保證。自動交易的風險比我們程式的其他功能更高。TradeNode 替你操作帳號，而遊戲的使用條款限制自動化遊玩。自行交易的遊戲帳號確實會被封鎖。不要使用你承受不起失去的帳號。決定權在你。

[返回目錄](#contents)
