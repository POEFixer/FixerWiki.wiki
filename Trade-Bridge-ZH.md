# Trade Bridge（瀏覽器擴充功能）

本頁適用於 Path of Exile 2 的程式 POE2Fixer。Path of Exile 1 請參閱 [POE1Fixer 的 Trade Bridge](POE1-Trade-Bridge)。

[所有語言](Home) · [使用指南](wiki_zh) · [交易設定](wiki_zh#trade) · [TradeNode](TradeNode-ZH)

免費的 Trade Bridge 擴充功能使用你瀏覽器中的交易網站登入狀態來尋找物品並聯絡賣家。購買由 POEFixer 處理。請讓 POEFixer 和瀏覽器在同一台電腦上保持執行。

搜尋、購買設定和日誌都在 POEFixer 中管理。**瀏覽器擴充功能**模式不需要複製 Cookie。你的授權必須包含你要使用的交易功能。

[安裝](#install) · [連線](#connect) · [購買物品](#use) · [遠端代理程式](#remote-agent) · [說明](#help)

<a id="1-how-it-works"></a>
<a id="2-install-the-extension"></a>
<a id="install"></a>
## 安裝擴充功能

請依你的瀏覽器選擇步驟。擴充功能隨 POEFixer 附上。它不在 Chrome 線上應用程式商店，也不在 Firefox 附加元件商店。支援 Chrome、Edge 和 Firefox。

<a id="install-by-hand"></a>
### 按鈕沒有反應：手動安裝

**輔助安裝…**位於**交易 → 設定**中，在**交易資料來源**旁邊，而且只有在那裡選了**瀏覽器擴充功能**時才會出現。它本身不會安裝任何東西：它只準備資料夾並開啟本指南。最後幾個步驟要你在瀏覽器裡完成。

如果按下去沒有反應或回報錯誤，你其實不需要這個按鈕：

1. 開啟 POEFixer 資料夾，再開啟 `Resources\extension`。
2. Chrome 或 Edge 請解壓縮 `poefixer-extension-chrome.zip`，Firefox 請解壓縮 `poefixer-extension-firefox.zip`。解壓縮到一個你會保留的資料夾：瀏覽器就是從那裡載入擴充功能。
3. Chrome 或 Edge：開啟 `chrome://extensions` 或 `edge://extensions`，開啟 **Developer mode**，點擊 **Load unpacked**，選擇解壓縮後含有 `manifest.json` 檔案的資料夾。
4. Firefox：依[這些步驟](#firefox)從第 4 步開始操作。

如果找不到 ZIP 檔案，請把整個 POEFixer 下載檔重新解壓縮到一個一般資料夾。

<a id="chrome--edge"></a>
<a id="chrome-edge"></a>
### Chrome 或 Edge

1. 在 POEFixer 中開啟**交易 → 設定**，在**交易資料來源**下選擇**瀏覽器擴充功能**。
2. 點擊**輔助安裝…**。它會準備兩個擴充功能資料夾並開啟本指南。
3. 在成功訊息中的 **Chrome / Edge** 下，點擊所顯示資料夾路徑旁的**複製**。Chrome 或 Edge 請使用這個資料夾。
4. 在 Chrome 中開啟 `chrome://extensions`，或在 Edge 中開啟 `edge://extensions`。
5. 開啟 **Developer mode**。
6. 點擊 **Load unpacked**。貼上剛複製的資料夾路徑，並選取該資料夾。

手動安裝時，請解壓縮 POEFixer 資料夾中的 `Resources\extension\poefixer-extension-chrome.zip`。在第 6 步選取解壓縮後含有 `manifest.json` 的資料夾。

POEFixer 更新後，請再點一次**輔助安裝…**以準備新的資料夾，然後開啟瀏覽器的擴充功能頁面，點擊 Trade Bridge 上的 **Reload**。如果你是用 ZIP 安裝的，請先解壓縮新版本。

<a id="firefox"></a>
### Firefox

手動安裝時，請解壓縮 POEFixer 資料夾中的 `Resources\extension\poefixer-extension-firefox.zip`。

1. 在 POEFixer 中開啟**交易 → 設定**，在**交易資料來源**下選擇**瀏覽器擴充功能**。
2. 點擊**輔助安裝…**。它會準備兩個擴充功能資料夾並開啟本指南。
3. 在成功訊息中的 **Firefox** 下，點擊所顯示資料夾路徑旁的**複製**。
4. 在 Firefox 中開啟 `about:debugging#/runtime/this-firefox`。
5. 點擊 **Load Temporary Add-on…**，在複製的 Firefox 資料夾中選取 `manifest.json`。
6. Firefox 重新啟動後要再做一次；暫時性附加元件不會一直保持安裝。

要在 Firefox 永久安裝，需要經過 Mozilla 簽署的附加元件。隨附的 ZIP 使用上面的暫時安裝步驟。

POEFixer 更新後，請再點一次**輔助安裝…**，複製新的 **Firefox** 路徑，選取其中的 `manifest.json`，然後點擊 Trade Bridge 的 **Reload**。Firefox 重新啟動後也要重複一次。

<a id="then-connect"></a>
<a id="connect"></a>
## 連線到 POEFixer

1. 讓**交易 → 設定 → 交易資料來源**保持為**瀏覽器擴充功能**。
2. 記下 **Port**。預設是 **47362**。如果橋接已停止，請點擊**啟動橋接**。
3. 在瀏覽器中開啟擴充功能的彈出視窗。輸入相同的 **Port** 並點擊 **Save**。
4. 確認彈出視窗顯示 **Host: connected**。如果沒有，代表橋接已停止，或兩邊的連接埠不同。
5. 在該瀏覽器中，用你要交易的帳號登入官方交易網站。

使用**記憶體 (使用者模式)**時，請讓遊戲保持執行，並讓角色待在藏身處或城鎮：在地圖中搜尋會暫停。使用[封包模式](wiki_zh#packages)時，請透過 POEFixer 登入；遊戲用戶端可以保持關閉。

<a id="3-use-it"></a>
<a id="use"></a>
## 尋找並購買物品

1. 在官方交易網站上為正確的遊戲和聯盟建立搜尋。設定你願意支付的價格，然後複製搜尋網址。
2. 在 POEFixer 中開啟**交易 → 連結**，點擊搜尋上方的 **+**。貼上網址，輸入名稱，再按**追蹤 URL**。
3. 檢查該連結的通貨過濾條件和你的[消費限額](wiki_zh#spend-limit)。
4. 按該連結的播放按鈕，開始購買符合條件的新上架物品。再按一次即停止該搜尋。

擴充功能會為每個執行中的搜尋開啟一個固定的背景分頁。請讓這些分頁保持開啟，並保持登入。你不需要在瀏覽器裡手動啟動 Live Search。請在 POEFixer 中查看搜尋的狀態，確認它是否就緒。

如果交易網站在某個固定分頁中顯示瀏覽器檢查，POEFixer 會把該搜尋的狀態設為 **Cloudflare**、顯示通知，擴充功能圖示也會顯示 **!**。請在通知中或擴充功能彈出視窗中按**顯示分頁**，開啟那個分頁。在那裡完成檢查；之後該搜尋會自行連線。

要購買已經上架的物品，請先停止即時搜尋，再點擊該連結的購物車。輸入物品數量並按**購買特定數量**，或按**購買所有列出的物品**。手動購買和即時搜尋不能同時執行。結果請在**交易日誌**中查看。

<a id="packages-multi-item-seller-batches"></a>

購買選項放在**交易 → 設定**中。同樣的[自動存倉](wiki_zh#auto-stash)設定也適用。在封包模式下，同一位賣家的多件符合條件的物品，可能會在一次拜訪中一起買下。任何顯示為 **Unknown** 的結果，請先確認清楚，再嘗試重新購買該物品。

<a id="remote-agent"></a>
## 選用：遠端 TLS 代理程式

這是另一種資料來源，給自己有 Linux 主機的使用者。代理程式只負責替你和交易網站通訊。它不是本程式，也不會購買：POEFixer 必須在你的電腦上保持執行。如果想在電腦關機時交易，請參閱 [TradeNode](TradeNode-ZH)。交易並不需要代理程式。

1. 在**交易 → 設定**中選擇**遠端 TLS 代理程式**。在你的 Linux 主機上依照那裡顯示的安裝說明操作。
2. 在**遠端 TLS 代理程式**下的**代理程式位址**中輸入主機。使用 `host` 或 `host:port`；預設連接埠是 **47362**。該連接埠必須能通過主機和主機商的防火牆。
3. 按**產生**，複製**配對碼**，把完整的代碼貼到安裝程式的配對提示中。
4. 在同一頁的**交易 Cookie** 下輸入你的 **POESESSID**。請參閱[交易 Cookie](Trade-Cookies-ZH)。
5. 點擊**啟動橋接**，等到出現**代理程式已連線**。

<a id="several-agents"></a>
### 多個代理程式

POEFixer 可以使用多個代理程式，每台 Linux 主機一個。按**新增代理程式**，然後像第 2、3 步那樣，給新代理程式設定它自己的位址和配對碼。每個搜尋群組在其**群組設定**的**代理程式**下選擇要用的代理程式；未歸群組的搜尋和沒有做選擇的群組，會在**預設代理程式**上執行。

- 一個搜尋只會在一個代理程式上執行。如果同一個搜尋放在兩個使用不同代理程式的群組中，第二份會顯示**重複搜尋**，且不會執行。
- 多個代理程式同時找到物品時，POEFixer 向第一個購買；其他的會等到那次購買結束。
- 代理程式離線時，它的搜尋會顯示**代理程式無法使用**。這些搜尋不會移到其他代理程式。
- **移除**會刪除代理程式：要按兩次。

變更位址或配對金鑰後會自動套用：只有該代理程式會重新連線。新的配對金鑰也需要在主機上用 `pfx pair` 輸入。當 POEFixer 表示某個代理程式版本過舊時，請在該主機上執行 `sudo pfx update`。一個代理程式同一時間只服務一個 POEFixer 執行個體。遠端 TLS 代理程式不支援韓服。

<a id="5-troubleshooting"></a>
<a id="help"></a>
## 說明

| 你看到什麼 | 怎麼做 |
|---|---|
| **Host: disconnected** | 讓 POEFixer 保持開啟，啟動橋接，並讓程式和彈出視窗中的 Port 一致。 |
| 擴充功能已連線，但無法購買 | 檢查你的帳號／遊戲狀態和 POEFixer 中的訊息。封包模式需要完成登入和角色選擇。 |
| 搜尋一直沒有就緒，或停在**連線中...** | 開啟它的固定分頁，確認交易網站已登入。完成任何瀏覽器檢查。如果你剛更新了 POEFixer，也要更新擴充功能。如果即時搜尋在瀏覽器裡也無法運作，那是交易網站有問題：稍後再試。 |
| 狀態為 **Cloudflare** | 在通知中或擴充功能彈出視窗中按**顯示分頁**，或自己開啟該搜尋的固定分頁，然後完成檢查。之後搜尋會自行連線。 |
| **Trade Bridge 擴充功能已過時** | 在更新擴充功能之前，購買功能是關閉的。在**交易 → 設定**中按**輔助安裝…**，然後開啟瀏覽器的擴充功能頁面，點擊 Trade Bridge 上的 **Reload**（[Chrome 或 Edge](#chrome-edge)、[Firefox](#firefox)）。 |
| **擴充功能版本高於用戶端 — 請更新 POEFixer** | [更新 POEFixer](wiki_zh#updates)。 |
| **瀏覽器擴充功能未連線** | 啟動瀏覽器，確認擴充功能在裡面是啟用的。如果從未安裝過，請按**輔助安裝…**。 |
| 連接埠已被占用 | 在 POEFixer 和彈出視窗中改用另一個 Port，然後重新啟動橋接。 |
| 代理程式無法連線 | 檢查它的位址、服務和兩端的防火牆。如果配對被拒絕，請在主機上輸入新的配對碼。 |
| 代理程式顯示**已被接管** | 現在有另一份 POEFixer 在使用這個代理程式。按**重新連線**把它拿回來。POEFixer 不會自己這麼做。 |
| 代理程式顯示**已拒絕** | 主機上的代理程式類型或版本不對。請在那裡安裝或更新，然後按**重新連線**。 |

[返回使用指南](wiki_zh) · [交易 Cookie](Trade-Cookies-ZH) · [更多說明](wiki_zh#help)
