# 交易 Cookie

[選擇語言](Home) · [使用指南](wiki_zh) · [交易設定](wiki_zh#trade)

Cookie 讓 POEFixer 使用你的交易網站登入狀態。請從將用於交易的同一個遊戲帳號複製，並對其值保密。

[選擇方式](#setup) · [複製 Cookie](#copy) · [群組 POESESSID](#group-poesessid) · [韓服區域](#korean-realm) · [說明](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## 選擇使用方式

| 使用方式 | 需要輸入什麼 |
|---|---|
| **瀏覽器擴充功能** | 無需複製。在瀏覽器中登入交易網站即可，請參閱 [Trade Bridge](Trade-Bridge-ZH)。 |
| **內建 (tls-client)** | 在 **交易 → 設定 → 交易 Cookie** 中輸入 **POESESSID**。**附加 Cookie** 為選填項目。 |
| **遠端 TLS 代理程式** | 在同一頁面輸入 **POESESSID**。Agent 僅使用 POESESSID。 |
| **TradeNode** | 在網頁面板的 **Trade** 中填寫該帳號的 **POESESSID**，請參閱 [TradeNode 設定](wiki_zh#tradenode)。 |

在 **內建 (tls-client)** 和 **遠端 TLS 代理程式** 方式下以及 TradeNode 中，搜尋群組還可以使用專用的 POESESSID，請參閱 [群組 POESESSID](#group-poesessid)。

<a id="how-to-get-them"></a>
<a id="copy"></a>
## 複製並輸入 Cookie

1. 變更桌面端 Cookie 前，請停止正在執行的交易。
2. 使用內建資料來源時，在 **瀏覽器** 中選擇 **Google Chrome** 或 **Firefox**，並從本機所選的同一瀏覽器複製 Cookie。
3. 在瀏覽器中開啟官方 Path of Exile 交易網站，登入並完成瀏覽器檢查。
4. 按 **F12**。Chrome 開啟 **Application → Cookies**；Firefox 開啟 **Storage → Cookies**。選擇交易網站的網域名稱。
5. 找到 **POESESSID**，選擇並複製其 **Value**，貼上到 POEFixer 的 **POESESSID** 欄位。只複製值，不要帶 Cookie 名稱。
6. 如需其他 Cookie，請勾選 **附加 Cookie**，在出現的輸入欄位中填寫，例如 `name=value; name2=value2`。如有需要，也可在此新增 `cf_clearance`。
7. 點擊輸入欄位外部。變更會自動儲存，可用眼睛按鈕檢視輸入內容。

桌面端 Cookie 表單沒有 **Save** 或 **Check cookies** 按鈕。如果提示交易進行中導致變更未儲存，請停止交易並等待儲存確認。

正常使用時無需勾選 **附加 Cookie**：POESESSID 為必填項目，其他 Cookie 為選填。取消勾選會保留已儲存的內容，但不再使用。如果貼上的 Cookie 包含不同的 POESESSID，主 **POESESSID** 欄位的值優先。附加 Cookie 用於應用程式的通用工作階段；設有專用 POESESSID 的群組仍使用各自的工作階段。在 **遠端 TLS 代理程式** 模式下，附加 Cookie 僅用於應用程式自身傳送的請求，Agent 僅使用 POESESSID。

<a id="group-poesessid"></a>
## 群組 POESESSID

搜尋群組可以使用專用的 POESESSID，例如每個群組使用一個不同的交易帳號。此功能適用於 **內建 (tls-client)** 和 **遠端 TLS 代理程式**，以及 TradeNode。**瀏覽器擴充功能** 不使用它：擴充功能一律使用其所在瀏覽器的工作階段。

1. 按照 [複製並輸入 Cookie](#copy) 中的步驟，複製該群組要使用的帳號的 POESESSID。
2. 在 **交易 → 連結** 中按群組的滑桿按鈕（**群組設定**），將值貼上到 **POESESSID** 欄位。點擊輸入欄位外部即可自動儲存。眼睛按鈕可顯示值，橡皮擦（**清除**）可清除值。
3. 群組標題上會出現一個鑰匙圖示。

- 該群組的即時搜尋和物品詳細資料擷取使用其專用 POESESSID。購買一律使用 **交易 Cookie** 中的通用 POESESSID，因此通用值仍然必要。
- 沒有專用 POESESSID 的群組使用通用值。最多 10 個群組可以設定專用 POESESSID。
- 變更後，群組中正在執行的搜尋會在進行中的購買完成後，自動使用新值重新連線。把正在執行的搜尋移到使用不同 POESESSID 的群組時，也會以同樣方式重新連線。
- 如果交易網站拒絕某個群組的專用 POESESSID，只有使用它的搜尋會停止（所有使用該 POESESSID 的群組），這些搜尋所在群組的鑰匙變為紅色，POEFixer 會顯示一則訊息。POESESSID 與通用值相同的群組視為使用通用值。如果在 **組態 → 通知** 中開啟了 **交易已停止**，該訊息還會傳送到 Discord 或 Telegram。複製新的 POESESSID，貼上到 **群組設定** 中，然後重新啟動該群組。
- 韓服區域勾選並填寫 **附加 Cookie** 時，所有搜尋均使用通用 Cookie，群組的輸入欄位會被停用。
- 在 TradeNode 中，群組的齒輪（**Group settings**）裡有同樣的輸入欄位 **POESESSID for this group**。群組標題中的灰色鑰匙表示該群組有專用 POESESSID；紅色鑰匙表示交易網站拒絕了它，該群組的搜尋已停止。面板的 **Notifications** 欄位可透過 Discord、Telegram 或彈出視窗告知此事（**Group POESESSID refused**）。

<a id="korean-realm"></a>
## 韓服區域

使用內建資料來源時，如果韓服交易網站不接受單獨的 POESESSID，請勾選 **附加 Cookie**。在瀏覽器開發人員工具中開啟 **Network**，選擇發往韓服交易網站的請求，將 **Request Headers → Cookie** 的完整值複製到出現的輸入欄位。如果同時填寫了主 **POESESSID** 欄位，其值優先。

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## 說明

| 問題 | 處理方法 |
|---|---|
| 找不到 Trade Cookies 欄位 | 檢查資料來源。Browser extension 模式透過瀏覽器登入，因此隱藏該欄位。 |
| 交易網站拒絕工作階段或顯示 **401** | 使用正確帳號重新登入，複製新的 POESESSID。 |
| 群組的鑰匙是紅色 | 交易網站拒絕了該群組的 POESESSID。複製該群組所用帳號的新 POESESSID，貼上到 **群組設定** 中，然後啟動該群組。請參閱 [群組 POESESSID](#group-poesessid)。 |
| 內建交易顯示 **403** 或瀏覽器檢查 | 在所選瀏覽器開啟網站，完成檢查並更新 Cookie。 |
| 已輸入 Cookie，但無法開始交易 | 檢查[交易設定](wiki_zh#trade)和帳號狀態。Cookie 不會讓角色登入遊戲。 |

[返回使用指南](wiki_zh) · [Trade Bridge](Trade-Bridge-ZH) · [更多說明](wiki_zh#help)
