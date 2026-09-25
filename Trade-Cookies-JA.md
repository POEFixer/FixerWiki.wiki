# 取引用 Cookie

[言語を選ぶ](Home) · [利用ガイド](wiki_ja) · [取引の設定](wiki_ja#trade)

Cookie を使うと、POEFixer が取引サイトへのログインを利用できます。取引に使うものと同じゲームアカウントからコピーしてください。値は他人に見せないでください。

[接続方法を選ぶ](#setup) · [Cookie をコピー](#copy) · [グループの POESESSID](#group-poesessid) · [韓国レルム](#korean-realm) · [ヘルプ](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## 接続方法を選ぶ

| 接続方法 | 入力するもの |
|---|---|
| **ブラウザ拡張機能** | コピーは不要です。ブラウザーで取引サイトにログインします。[Trade Bridge](Trade-Bridge-JA) を参照してください。 |
| **組み込み (tls-client)** | **構成 → トレード → トレード用クッキー** に **POESESSID** と **cf_clearance** を入力します。 |
| **リモート TLS エージェント** | 同じページに **POESESSID** を入力します。このモードでは **cf_clearance** は不要です。 |
| **TradeNode** | Web パネルの **Trade** に、そのアカウントの **POESESSID** を入力します。[TradeNode の設定](wiki_ja#tradenode)を参照してください。 |

**組み込み (tls-client)** と **リモート TLS エージェント**、および TradeNode では、検索グループごとに専用の POESESSID を設定することもできます。[グループの POESESSID](#group-poesessid) を参照してください。

<a id="how-to-get-them"></a>
<a id="copy"></a>
## Cookie をコピーして入力する

1. デスクトップの Cookie を変更する前に、実行中の取引を停止します。
2. 内蔵データソースの場合、**ブラウザ** で **Google Chrome** または **Firefox** を選びます。このパソコンの、選んだブラウザーから Cookie をコピーしてください。
3. ブラウザーで公式の Path of Exile 取引サイトを開いてログインし、ブラウザーの確認が表示されたら完了します。
4. **F12** を押します。Chrome は **Application → Cookies**、Firefox は **Storage → Cookies** を開き、取引サイトのドメインを選びます。
5. **POESESSID** を探して **Value** を選び、コピーします。POEFixer の **POESESSID** 欄に値を貼り付けます。Cookie の名前は含めず、値だけをコピーしてください。
6. 内蔵データソースでは **cf_clearance** も同様にコピーします。
7. 入力欄の外をクリックします。変更は自動保存されます。目のボタンで入力内容を確認できます。

デスクトップの Cookie 入力欄には **Save** や **Check cookies** ボタンはありません。取引中のため保存されていないと表示されたら、取引を停止し、保存の確認が出るまで待ってください。

<a id="group-poesessid"></a>
## グループの POESESSID

検索グループには専用の POESESSID を使わせることができます。たとえば、グループごとに別の取引アカウントを使えます。これは **組み込み (tls-client)** と **リモート TLS エージェント**、および TradeNode で使えます。**ブラウザ拡張機能** はこれを使いません。拡張機能は常に、自身が動作しているブラウザーのセッションを使います。

1. そのグループで使うアカウントの POESESSID を、[Cookie をコピーして入力する](#copy) と同じ手順でコピーします。
2. **取引リンク** で、グループのスライダーボタン（**グループ設定**）を押し、**POESESSID** に値を貼り付けます。入力欄の外をクリックすると自動で保存されます。目のボタンで値を表示し、消しゴム（**クリア**）で値を消せます。
3. グループのヘッダーに鍵のアイコンが表示されます。

- グループのライブ検索と出品情報の取得には、専用の POESESSID が使われます。購入には常に **トレード用クッキー** の共通 POESESSID が使われるため、共通の値も引き続き必要です。
- 専用の POESESSID がないグループは共通の値を使います。専用の POESESSID を設定できるのは最大 10 グループです。
- 値を変更すると、グループの実行中の検索は、進行中の購入が終わってから新しい値で自動的に再接続します。実行中の検索を別の POESESSID を持つグループへ移した場合も、同じように再接続します。
- 取引サイトがグループ専用の POESESSID を拒否すると、それを使う検索だけが停止し（その POESESSID を持つすべてのグループ）、その検索のグループの鍵が赤くなり、POEFixer にメッセージが表示されます。POESESSID が共通の値と同じグループは、共通の値として扱われます。**構成 → 通知** で **トレード停止** をオンにしていれば、Discord や Telegram にもメッセージが届きます。新しい POESESSID をコピーして **グループ設定** に貼り付け、グループを再度開始してください。
- **Full Cookie (Korean realm)** が設定されている間は、すべての検索がその Cookie を使い、グループの入力欄は無効になります。
- TradeNode では、グループの歯車（**Group settings**）に同じ入力欄 **POESESSID for this group** があります。グループのヘッダーの灰色の鍵はそのグループに専用の POESESSID があることを、赤い鍵は取引サイトがそれを拒否し、そのグループの検索が停止したことを示します。パネルの **Notifications** では、これを Discord、Telegram、またはポップアップで知らせるように設定できます（**Group POESESSID refused**）。

<a id="korean-realm"></a>
## 韓国レルム

内蔵データソースで、韓国の取引サイトが POESESSID だけでは受け付けない場合は **Full Cookie (Korean realm)** を使います。ブラウザーの開発者ツールで **Network** を開き、韓国の取引サイトへのリクエストを選んで、**Request Headers → Cookie** をその欄にコピーします。この欄にはヘッダーの値全体を入力します。

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## ヘルプ

| 問題 | 対処方法 |
|---|---|
| Trade Cookies の項目がない | データソースを確認します。Browser extension モードはブラウザーからログインするため、この項目が隠れます。 |
| 取引サイトでセッションが拒否される、または **401** が表示される | 正しいアカウントでログインし直し、新しい POESESSID をコピーしてください。 |
| グループの鍵が赤い | 取引サイトがそのグループの POESESSID を拒否しました。そのグループが使うアカウントの新しい POESESSID をコピーして **グループ設定** に貼り付け、グループを開始してください。[グループの POESESSID](#group-poesessid) を参照してください。 |
| 内蔵の取引で **403** やブラウザー確認が出る | 選択したブラウザーでサイトを開いて確認を完了し、Cookie を更新してください。 |
| Cookie は入力したが取引を開始できない | [取引の設定](wiki_ja#trade)とアカウントの状態を確認します。Cookie だけではキャラクターはゲームにログインしません。 |

[利用ガイドに戻る](wiki_ja) · [Trade Bridge](Trade-Bridge-JA) · [その他のヘルプ](wiki_ja#help)
