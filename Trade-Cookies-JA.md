[← Home](Home)

---

# Trade Cookies

POE2Fixerは、あなたに代わって取引リクエストを行うために、`pathofexile.com`ブラウザセッションから2つのCookieを必要とします:

- `POESESSID` — ログイン済みセッショントークン。
- `cf_clearance` — Cloudflareアンチボットクリアランスクッキー。

これらは**Configuration → Settings → Trade Cookies**で手動入力します。値は保存時に暗号化され(Windows DPAPI、マシン依存)、アプリ終了時に自動的にクリアされる`SecureString`内のメモリに保持されます。

## ブラウザの選択

取引リクエストは実際のブラウザになりすまし、`cf_clearance`はそれを発行したブラウザとまったく同じものでのみ機能します。**Google ChromeまたはFirefoxがインストールされている必要があります** — Trade Cookiesセクション上部の*Browser*セレクターで1つを選び、常にこのPCの同じブラウザからCookieをコピーしてください。POE2Fixerは取引アイデンティティを選択したブラウザのインストール済みバージョンに自動的に合わせます(他のブラウザ、例えばEdgeのCookieは取引サイトのチェックを通過しません)。

## 入手方法

1. Google ChromeまたはFirefoxをインストールし、*Browser*セレクターで同じブラウザを選択します。
2. そのブラウザで`https://www.pathofexile.com/trade2/`を開き、ログインします。Cloudflareチェックが表示された場合は完了してください。
3. **F12**を押してDevToolsを開きます → **Application**タブ(Chrome)または**Storage**タブ(Firefox)→ **Cookies** → `pathofexile.com`を選択します。
4. `POESESSID`行を見つけ、その**Value**をダブルクリックし、**Ctrl+C**を押します。

   *(Screenshot: POESESSIDがハイライトされたDevTools)*
5. POE2Fixerで、Settingsの*POESESSID*の横にある📋 **Paste**ボタンをクリックします。
6. `cf_clearance`について繰り返し、その後**クッキーを確認**を押します。

## クッキーの確認

**クッキーを確認**ボタンは、あなたのCookieで取引サイトを読み込み、`POETOKEN`が発行されるかどうかをチェックします:

- **POETOKEN取得** — Cookieは取引サイトのチェックを完全に通過しています。準備完了です。
- **POETOKEN未取得** — それでも続行できます(トークンは任意で、取引はそれなしでも機能します)が、取引が不調な場合は、選択したブラウザから新しいCookieを貼り付けて再度確認してください。

## いつ更新するか

- `POESESSID`はブラウザでpathofexile.comからログアウトしたとき、または数週間の非アクティブ後に期限切れになります。取引がHTTP 401で動作しなくなった場合、両方のCookieを更新してください。
- `cf_clearance`は約1時間の未使用後、またはCloudflareが再チャレンジを決定したときに期限切れになります。取引がHTTP 403を返した場合、`cf_clearance`を更新してください。

## セキュリティ

- 単一のDPAPI blobとして保存: `Configs/general/cookies.dat`。ファイルは他のマシンでは読めません。
- `config.json`ファイルにはCookieは**含まれません**(プレーンテキスト設定経由のリークを避けるため別ファイル)。
- 設定UIでは値をコピーバックすることはできません — マスクされた表示は、テキスト入力ではなくコピー不可のラベルを使用します。表示ボタンは確認のためだけにその場で値を表示します。


---

[← Home](Home)
