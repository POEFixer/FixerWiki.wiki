# Trade Bridge（瀏覽器擴充功能）

[選擇語言](Home) · [使用指南](wiki_zh) · [交易設定](wiki_zh#trade)

免費的 Trade Bridge 擴充功能使用瀏覽器中的交易網站登入狀態尋找物品並聯絡賣家，購買由 POEFixer 處理。請讓 POEFixer 和瀏覽器在同一台電腦上保持執行。

搜尋、購買設定和日誌都在 POEFixer 中管理。**瀏覽器擴充功能** 模式無需複製 Cookie。授權必須包含你要使用的交易功能。

[安裝](#install) · [連線](#connect) · [購買物品](#use) · [遠端 Agent](#remote-agent) · [說明](#help)

<a id="1-how-it-works"></a>
<a id="2-install-the-extension"></a>
<a id="install"></a>
## 安裝擴充功能

選擇對應瀏覽器的步驟。擴充功能已包含在 POEFixer 中。

<a id="chrome--edge"></a>
<a id="chrome-edge"></a>
### Chrome 或 Edge

1. 在 POEFixer 中開啟 **交易 → 設定**，在 **交易資料來源** 下選擇 **瀏覽器擴充功能**。
2. 點擊 **輔助安裝…**。它會準備兩個擴充功能資料夾並開啟本指南。
3. 在成功提示的 **Chrome / Edge** 下，點擊顯示的資料夾路徑旁的 **Copy**。Chrome 或 Edge 請使用此資料夾。
4. 在 Chrome 中開啟 `chrome://extensions`，或在 Edge 中開啟 `edge://extensions`。
5. 啟用 **Developer mode**。
6. 點擊 **Load unpacked**，貼上剛複製的路徑並選擇該資料夾。

手動安裝時，解壓縮 POEFixer 資料夾中的 `Resources\extension\poefixer-extension-chrome.zip`。在第 5 步選擇解壓縮後包含 `manifest.json` 的資料夾。

POEFixer 更新後，請再次點擊 **輔助安裝…** 以準備新資料夾。 POEFixer 更新後，請開啟瀏覽器擴充功能頁面，點擊 Trade Bridge 的 **Reload**。如果透過 ZIP 安裝，請先解壓縮新版檔案。

<a id="firefox"></a>
### Firefox

手動安裝時，解壓縮 POEFixer 資料夾中的 `Resources\extension\poefixer-extension-firefox.zip`。

1. 在 POEFixer 中開啟 **交易 → 設定**，在 **交易資料來源** 下選擇 **瀏覽器擴充功能**。
2. 點擊 **輔助安裝…**。它會準備兩個擴充功能資料夾並開啟本指南。
3. 在成功提示的 **Firefox** 下，點擊顯示的資料夾路徑旁的 **Copy**。
4. 在 Firefox 中開啟 `about:debugging#/runtime/this-firefox`。
5. 點擊 **Load Temporary Add-on…**，選擇已複製的 Firefox 資料夾中的 `manifest.json`。
6. Firefox 重新啟動後需重複此操作，因為暫時附加元件不會保留安裝狀態。

Firefox 永久安裝需要 Mozilla 簽署的附加元件。隨附 ZIP 請使用上述暫時安裝步驟。

POEFixer 更新後，請再次點擊 **輔助安裝…**，複製新的 **Firefox** 路徑，選擇其中的 `manifest.json`，然後點擊 Trade Bridge 的 **Reload**。Firefox 重新啟動後也請重複此操作。
<a id="then-connect"></a>
<a id="connect"></a>
## 連線 POEFixer

1. 將 **交易 → 設定 → 交易資料來源** 保持為 **瀏覽器擴充功能**。
2. 記下 **Port**，預設是 **47362**。如果橋接已停止，點擊 **啟動橋接**。
3. 在瀏覽器中開啟擴充功能彈出視窗，輸入相同的 **Port** 並點擊 **Save**。
4. 確認彈出視窗顯示 **Host: connected**。
5. 在該瀏覽器的官方交易網站登入要用於交易的帳號。

使用 **Memory** 時，遊戲必須保持執行。[Packages](wiki_zh#packages) 則透過 POEFixer 登入，遊戲用戶端可以關閉。

<a id="3-use-it"></a>
<a id="use"></a>
## 尋找並購買物品

1. 在官方交易網站為正確的遊戲和聯盟建立搜尋，設定願意支付的價格，再複製搜尋 URL。
2. 在 POEFixer 中開啟 **交易 → 連結**，點擊搜尋上方的 **+**。貼上網址，輸入名稱，再按 **追蹤 URL**。
3. 檢查該搜尋的通貨篩選和[支出限額](wiki_zh#spend-limit)。
4. 按搜尋的 **Play** 按鈕開始購買符合條件的新上架物品。按 **Stop** 停止該搜尋。

擴充功能會為每個執行中的搜尋開啟一個固定的背景分頁。請保持這些分頁開啟並維持登入。無需在瀏覽器裡手動啟動 Live Search。可在 POEFixer 中查看搜尋狀態，確認是否就緒。

如果交易網站在某個固定分頁中顯示瀏覽器檢查，POEFixer 會把該搜尋的狀態設為 **Cloudflare** 並彈出通知，擴充功能圖示也會顯示 **!**。請在瀏覽器中開啟該固定分頁並完成檢查；之後該搜尋會自行連線。

要購買已有上架物品，先停止即時搜尋，再點擊該搜尋的**購物車**。選擇數量或 **購買所有列出的物品**。Manual Buy 與即時搜尋不能同時執行。結果可在 **交易日誌** 中查看。

<a id="packages-multi-item-seller-batches"></a>
購買選項在 **交易 → 設定** 中設定，使用相同的 [Auto-Stash](wiki_zh#auto-stash) 設定。Packages 模式下，一次拜訪可能從同一賣家購買多件符合條件的物品。再次購買同一物品前，請先確認任何 **Unknown** 結果。

<a id="remote-agent"></a>
## 選用：Remote TLS agent

這是面向自有 Linux 主機使用者的獨立資料來源。電腦上的 POEFixer 必須保持執行。想在電腦關機後交易，請參見 [TradeNode](wiki_zh#tradenode)。

1. 在 **交易 → 設定** 中選擇 **遠端 TLS 代理程式**，在 Linux 主機上按此處顯示的安裝說明操作。
2. 在 **遠端 TLS 代理程式** 下，於 **代理程式位址** 中輸入主機。使用 `host` 或 `host:port` 格式，預設連接埠為 **47362**。主機和代管商的防火牆都必須允許存取該連接埠。
3. 按 **產生**，複製 **配對碼**，將完整代碼貼到安裝指令碼的配對提示中。
4. 在同頁的 **交易 Cookie** 下輸入 **POESESSID**。參見[交易 Cookie](Trade-Cookies-ZH)。
5. 點擊 **啟動橋接**，等待顯示 **代理程式已連線**。

<a id="several-agents"></a>
### 多個 Agent

POEFixer 可以使用多個 Agent，每台 Linux 主機一個。按 **新增代理程式**，然後按第 2、3 步為新 Agent 設定它自己的位址和配對碼。每個搜尋群組在其 **群組設定** 的 **代理程式** 中選擇所用的 Agent；未歸群組的搜尋和未做選擇的群組在 **預設代理程式** 上執行。

- 一個搜尋只在一個 Agent 上執行。如果同一個搜尋位於兩個使用不同 Agent 的群組中，第二個副本會顯示 **重複搜尋**，且不會執行。
- 多個 Agent 同時找到物品時，POEFixer 透過第一個 Agent 購買；其他 Agent 會等到該次購買結束。
- Agent 離線時，其搜尋會顯示 **代理程式無法使用**，不會被轉移到其他 Agent。

變更位址或配對金鑰後會自動生效：只有該 Agent 會重新連線。新的配對金鑰也需要在主機上用 `pfx pair` 輸入。POEFixer 提示 Agent 過期時，請在該主機上執行 `sudo pfx update`。一個 Agent 同一時間只能服務一個 POEFixer 執行個體。Remote TLS agent 不支援韓服區域。

<a id="5-troubleshooting"></a>
<a id="help"></a>
## 說明

| 現象 | 處理方式 |
|---|---|
| **Host: disconnected** | 保持 POEFixer 開啟，啟動橋接，並確保應用程式與擴充功能彈出視窗的 Port 一致。 |
| 擴充功能已連線，但無法購買 | 檢查帳號和遊戲狀態，以及 POEFixer 中的提示。Packages 需要完成登入和角色選擇。 |
| 搜尋始終未就緒 | 開啟該搜尋的固定分頁，確認交易網站已登入，並完成瀏覽器檢查。 |
| 狀態為 **Cloudflare** | 在瀏覽器中開啟該搜尋的固定分頁並完成檢查。之後該搜尋會自行連線。 |
| 瀏覽器擴充功能過舊 | 更新 POEFixer，然後重新載入擴充功能。 |
| 連接埠已被佔用 | 在 POEFixer 和彈出視窗中選擇另一個 Port，然後重新啟動橋接。 |
| Agent 無法連線 | 檢查位址、服務和兩側防火牆。配對被拒絕時，在主機上輸入新的配對碼。 |

[返回使用指南](wiki_zh) · [交易 Cookie](Trade-Cookies-ZH) · [更多說明](wiki_zh#help)
