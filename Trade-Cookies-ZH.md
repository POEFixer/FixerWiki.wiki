# 交易 Cookie

本頁適用於 Path of Exile 2 的程式 POE2Fixer，以及 TradeNode。Path of Exile 1 請參閱 [POE1Fixer 的交易 Cookie](POE1-Trade-Cookies)。

[所有語言](Home) · [使用指南](wiki_zh) · [交易設定](wiki_zh#trade) · [TradeNode](TradeNode-ZH)

Cookie 讓 POEFixer 使用你的交易網站登入狀態。請從你要用來交易的同一個遊戲帳號複製。Cookie 的值請保密。

[選擇你的使用方式](#setup) · [複製 Cookie](#copy) · [群組 POESESSID](#group-poesessid) · [韓服](#korean-realm) · [說明](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## 選擇你的使用方式

| 你的使用方式 | 要輸入什麼 |
|---|---|
| **瀏覽器擴充功能** | 不需要複製。在瀏覽器中登入交易網站即可。請參閱 [Trade Bridge](Trade-Bridge-ZH)。 |
| **內建 (tls-client)** | **POESESSID**，在**交易 → 設定 → 交易 Cookie** 下。**附加 Cookie** 為選填。 |
| **遠端 TLS 代理程式** | 在同一頁輸入 **POESESSID**。代理程式只使用 POESESSID。 |
| TradeNode | 在網頁面板中為該帳號輸入 **POESESSID**。請參閱 [TradeNode 中的 POESESSID](TradeNode-ZH#tradenode-poesessid)。 |

在**內建 (tls-client)** 和**遠端 TLS 代理程式**兩種方式下以及在 TradeNode 上，搜尋群組也可以使用自己的 POESESSID。請參閱[群組 POESESSID](#group-poesessid)。

<a id="how-to-get-them"></a>
<a id="copy"></a>
## 複製並輸入 Cookie

1. 變更桌面程式的 Cookie 前，請先停止進行中的交易。
2. 使用內建資料來源時，在**瀏覽器**中選擇 **Google Chrome** 或 **Firefox**。請從本機上這同一個瀏覽器複製 Cookie。
3. 在瀏覽器中開啟官方的 [PoE 2 交易網站](https://pathofexile2.com/trade)，登入，並完成任何瀏覽器檢查。
4. 按 F12。Chrome 中開啟 Application → Cookies。Firefox 中開啟 Storage → Cookies。選擇 `pathofexile2.com`，不要選其他 Path of Exile 網站。
5. 找到 **POESESSID**，選取它的 **Value** 並複製。把值貼到 POEFixer 的 **POESESSID** 欄位。只複製值，不要包含 Cookie 名稱。你也可以貼上整行 Cookie：程式會從中取出 POESESSID。沒有完整 POESESSID 的文字會被拒絕，並保留已儲存的值。
6. 如果還需要其他 Cookie，請勾選**附加 Cookie**，在出現的欄位中輸入，例如 `name=value; name2=value2`。需要時也可以把 `cf_clearance` 放在這裡。
7. 點擊欄位以外的地方。變更會自動儲存。用眼睛按鈕檢查你輸入的內容。

Cookie 表單沒有儲存或檢查 Cookie 的按鈕。如果顯示**尚未儲存：有交易操作正在進行。操作結束後將立即套用變更。**，請等交易操作結束，或停止交易。

平常使用請不要勾選**附加 Cookie**：POESESSID 是必填的，其他 Cookie 是選填的。取消勾選會保留已儲存的文字，但不再使用它。如果貼上的 Cookie 中含有不同的 POESESSID，以主要的 **POESESSID** 欄位為準。附加 Cookie 套用於程式的共用工作階段；擁有自己 POESESSID 的群組保留各自的工作階段。在**遠端 TLS 代理程式**模式下，附加 Cookie 只套用於程式自己送出的請求；代理程式只使用 POESESSID。

<a id="group-poesessid"></a>
## 群組 POESESSID

搜尋群組可以使用自己的 POESESSID，例如每個群組用一個交易帳號。這適用於**內建 (tls-client)** 和**遠端 TLS 代理程式**，以及 TradeNode。**瀏覽器擴充功能**不使用它：它一律使用自己所在瀏覽器的工作階段。

1. 依照[複製並輸入 Cookie](#copy)，複製你要給該群組使用的帳號的 POESESSID。
2. 在**交易 → 連結**中按群組的滑桿按鈕（**群組設定**），把值貼到 **POESESSID**。點擊欄位以外的地方，它會自動儲存。眼睛按鈕顯示值；橡皮擦（**清除**）清除值。
3. 群組標題上會出現一把鑰匙。

- 該群組的即時搜尋和物品資料擷取使用它自己的 POESESSID。購買一律使用**交易 Cookie** 中的共用 POESESSID，因此共用的那個仍然必填。
- 使用**記憶體 (使用者模式)**時，群組的 POESESSID 必須屬於負責購買的帳號。群組用自己的 POESESSID 找到物品，但前往賣家的傳送使用通用的 POESESSID。如果群組用的是其他帳號，交易網站會以 HTTP 400 "Invalid query" 拒絕傳送，POEFixer 會停止所有交易。請清除群組的 POESESSID，讓同一個帳號搜尋和購買。用一個帳號搜尋、用另一個帳號購買，在**封包 (封包狙擊)**下可行：那時傳送是透過遊戲進行的。
- 沒有自己 POESESSID 的群組使用共用的那個。最多 10 個群組可以有自己的。
- 變更它時，該群組執行中的搜尋會在進行中的購買完成後，自動用新值重新連線。把執行中的搜尋移到 POESESSID 不同的群組，也會以同樣方式重新連線。
- 如果交易網站拒絕某個群組自己的 POESESSID，只有使用它的搜尋會停止（使用該 POESESSID 的所有群組），這些群組的鑰匙會變紅，POEFixer 會顯示訊息。POESESSID 與共用值相同的群組，視同使用共用值。如果在**組態 → 通知**中開啟了**交易已停止**，訊息也會送到 Discord 或 Telegram。請複製新的 POESESSID，貼到**群組設定**中，然後重新啟動該群組。
- 在韓服上，當**附加 Cookie** 已勾選並填寫時，所有搜尋都使用共用 Cookie，群組欄位會停用。
- 在 TradeNode 上，群組上的齒輪（**Group settings**）有同樣的欄位 **POESESSID for this group**。群組標題上的灰色鑰匙表示該群組有自己的 POESESSID；紅色鑰匙表示交易網站拒絕了它，該群組的搜尋已停止。面板的 **Notifications** 區段可以透過 Discord、Telegram 或彈出視窗通知你（**A POESESSID was refused**）。

<a id="korean-realm"></a>
## 韓服

使用內建資料來源時，如果韓服交易網站不接受單獨的 POESESSID，請勾選**附加 Cookie**。在瀏覽器的開發人員工具中開啟 Network，選取一個發往韓服交易網站的請求，把 Request Headers → Cookie 的完整值複製到出現的欄位。如果主要的 **POESESSID** 欄位也有填寫，以它的值為準。

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## 說明

| 問題 | 怎麼做 |
|---|---|
| 找不到交易 Cookie 區段 | 檢查資料來源。瀏覽器擴充功能模式會隱藏它，因為你是透過瀏覽器登入。 |
| 交易網站拒絕工作階段或顯示 401 | 用正確的帳號重新登入，並複製新的 POESESSID。要從 `pathofexile2.com` 複製，不要從其他 Path of Exile 網站。之後不要在瀏覽器中登出：那會結束你複製的工作階段。 |
| 搜尋找得到物品，但每次傳送都以 HTTP 400 "Invalid query" 失敗 | 使用**記憶體 (使用者模式)**時，請檢查該搜尋的群組是否有其他帳號的 POESESSID。如果有，在**群組設定**中清除它。如果沒有，請檢查你的角色是否在該搜尋的聯盟，以及通用的 POESESSID 是否屬於你正在玩的帳號。請參閱[群組 POESESSID](#group-poesessid)。 |
| 我得一再輸入新的 POESESSID | 交易網站會自行結束工作階段，常常是在遊戲更新之後。沒有固定時間。在瀏覽器中登出也會結束它，從 www.pathofexile.com 而不是 `pathofexile2.com` 複製也一樣。使用**瀏覽器擴充功能**就沒有東西要複製。 |
| 搜尋顯示**監控中**，卻出現「POESESSID refused」 | Path of Exile 2 的交易已搬到 `pathofexile2.com`：來自 www.pathofexile.com 的值會被拒絕。請從 `pathofexile2.com` 複製新的值，填入主要欄位（程式中的**交易 Cookie**，TradeNode 上的帳號），以及每個有自己值的群組。程式中的購買一律使用主要欄位。 |
| 搜尋停在**連線中...** | 複製新的 POESESSID。如果還是不行，請參閱[搜尋停在連線中](wiki_zh#search-does-not-connect)。 |
| 群組的鑰匙是紅色 | 交易網站拒絕了該群組的 POESESSID。為該群組使用的帳號複製新的值，貼到**群組設定**中，然後啟動該群組。請參閱[群組 POESESSID](#group-poesessid)。 |
| 內建交易顯示 403 或瀏覽器檢查 | 在所選的瀏覽器中開啟網站，完成檢查，並更新 Cookie。 |
| 已輸入 Cookie，但無法開始交易 | 檢查[交易設定](wiki_zh#trade)和帳號狀態。Cookie 不會讓你的角色登入遊戲。 |

[返回使用指南](wiki_zh) · [Trade Bridge](Trade-Bridge-ZH) · [更多說明](wiki_zh#help)
