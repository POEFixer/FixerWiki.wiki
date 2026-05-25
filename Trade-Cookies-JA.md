[← Home](Home)

---

# Trade Cookies

POE2Fixerは、あなたに代わって取引リクエストを行うために、`pathofexile.com`ブラウザセッションから2つのCookieを必要とします:

- `POESESSID` — ログイン済みセッショントークン。
- `cf_clearance` — Cloudflareアンチボットクリアランスクッキー。

これらは**Configuration → Settings → Trade Cookies**で手動入力します。値は保存時に暗号化され(Windows DPAPI、マシン依存)、アプリ終了時に自動的にクリアされる`SecureString`内のメモリに保持されます。

## 入手方法

1. 通常のブラウザ(Chrome、Edge、またはFirefox)で`https://www.pathofexile.com`を開き、ログインします。Cloudflareチェックが表示された場合は完了してください。
2. **F12**を押してDevToolsを開きます。
3. **Application**タブ(Chrome / Edge)または**Storage**タブ(Firefox)→ **Cookies** → `pathofexile.com`を選択します。
4. `POESESSID`行を見つけ、その**Value**をダブルクリックし、**Ctrl+C**を押します。

   *(Screenshot: POESESSIDがハイライトされたDevTools)*
5. POE2Fixerで、Settingsの*POESESSID*の横にある📋 **Paste**ボタンをクリックします。
6. `cf_clearance`について繰り返します。

## いつ更新するか

- `POESESSID`はブラウザでpathofexile.comからログアウトしたとき、または数週間の非アクティブ後に期限切れになります。取引がHTTP 401で動作しなくなった場合、両方のCookieを更新してください。
- `cf_clearance`は約1時間の未使用後、またはCloudflareが再チャレンジを決定したときに期限切れになります。取引がHTTP 403を返した場合、`cf_clearance`を更新してください。

## なぜ組み込みブラウザがないのか?

以前のバージョンでは、これらのCookieを自動的に取得するために組み込みのMicrosoft Edge WebView2を使用していました。これにより~250 MBのランタイムが追加され、別途インストールされたWebView2 Runtimeに依存し、アンチチート互換性を複雑にしていました。手動入力は一度限りのセットアップです。値は暗号化されて保存され、マシンから出ることはありません。

## セキュリティ

- 単一のDPAPI blobとして保存: `Configs/general/cookies.dat`。ファイルは他のマシンでは読めません。
- `config.json`ファイルにはCookieは**含まれません**(プレーンテキスト設定経由のリークを避けるため別ファイル)。
- 設定UIでは値をコピーバックすることはできません — マスクされた表示は、テキスト入力ではなくコピー不可のラベルを使用します。表示ボタンは確認のためだけにその場で値を表示します。


---

[← Home](Home)
