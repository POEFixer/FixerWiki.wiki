# 取引用 Cookie

このページは Path of Exile 2 用のプログラム POE2Fixer と、TradeNode 向けです。Path of Exile 1 の場合は [POE1Fixer の取引用 Cookie](POE1-Trade-Cookies-JA) をお読みください。

[言語を選ぶ](Home) · [利用ガイド](wiki_ja) · [取引の設定](wiki_ja#trade) · [TradeNode](TradeNode-JA)

Cookie を使うと、POEFixer があなたの取引サイトへのログインを利用できます。取引に使うものと同じゲームアカウントからコピーしてください。値は他人に見せないでください。

[接続方法を選ぶ](#setup) · [Cookie をコピー](#copy) · [グループの POESESSID](#group-poesessid) · [韓国レルム](#korean-realm) · [ヘルプ](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## 接続方法を選ぶ

| 接続方法 | 入力するもの |
|---|---|
| **ブラウザ拡張機能** | コピーは不要です。ブラウザーで取引サイトにログインします。[Trade Bridge](Trade-Bridge-JA) を参照してください。 |
| **組み込み (tls-client)** | **トレード → 設定 → トレード用クッキー** の **POESESSID**。**追加 Cookie** は任意です。 |
| **リモート TLS エージェント** | 同じページの **POESESSID**。エージェントが使うのは POESESSID だけです。 |
| TradeNode | そのアカウントの **POESESSID** を Web パネルに入力します。[TradeNode の POESESSID](TradeNode-JA#tradenode-poesessid) を参照してください。 |

**組み込み (tls-client)** と **リモート TLS エージェント** の構成、および TradeNode では、検索グループごとに専用の POESESSID を持つこともできます。[グループの POESESSID](#group-poesessid) を参照してください。

<a id="how-to-get-them"></a>
<a id="copy"></a>
## Cookie をコピーして入力する

1. デスクトップ版の Cookie を変更する前に、実行中の取引を停止します。
2. 内蔵データソースの場合は、**ブラウザ** で **Google Chrome** または **Firefox** を選びます。このパソコンの、その同じブラウザーから Cookie をコピーしてください。
3. ブラウザーで公式の [PoE 2 取引サイト](https://pathofexile2.com/trade)を開いてログインし、ブラウザーの確認が表示されたら完了します。
4. F12 を押します。Chrome は Application → Cookies、Firefox は Storage → Cookies を開きます。`pathofexile2.com` を選んでください。別の Path of Exile のサイトではありません。
5. **POESESSID** を探して **Value** を選び、コピーします。その値を POEFixer の **POESESSID** 欄に貼り付けます。Cookie の名前は含めず、値だけをコピーしてください。
6. ほかの Cookie が必要な場合は、**追加 Cookie** にチェックを入れ、表示される欄に `name=value; name2=value2` のように入力します。必要であれば、ここに `cf_clearance` も含められます。
7. 欄の外をクリックします。変更は自動的に保存されます。目のボタンで、入力した内容を確認できます。

Cookie の入力欄には、保存ボタンも確認ボタンもありません。**未保存: 取引処理が実行中です。処理が終了しだい変更が適用されます。** と表示された場合は、取引処理が終わるまで待つか、取引を停止してください。

通常の使い方では **追加 Cookie** はチェックを外したままにします。POESESSID は必須で、追加の Cookie は任意です。チェックを外すと、保存した文字列は残りますが使われなくなります。貼り付けた Cookie に別の POESESSID が含まれている場合は、メインの **POESESSID** 欄が優先されます。追加の Cookie はアプリケーションの共通セッションに適用され、独自の POESESSID を持つグループはそれぞれのセッションを使い続けます。**リモート TLS エージェント** モードでは、追加の Cookie はアプリケーション自身が送るリクエストにだけ適用され、エージェントは POESESSID だけを使います。

<a id="group-poesessid"></a>
## グループの POESESSID

検索グループは専用の POESESSID を使えます。たとえば、グループごとに別の取引アカウントを使う場合です。これは **組み込み (tls-client)** と **リモート TLS エージェント**、および TradeNode で使えます。**ブラウザ拡張機能** はこれを使いません。常に、拡張機能が動いているブラウザーのセッションを使います。

1. [Cookie をコピーして入力する](#copy)と同じ方法で、そのグループに使いたいアカウントの POESESSID をコピーします。
2. **トレード → リンク** で、グループのスライダーボタン（**グループ設定**）を押し、**POESESSID** に値を貼り付けます。欄の外をクリックすると自動的に保存されます。目のボタンは値を表示し、消しゴム（**クリア**）は値を消去します。
3. グループの見出しに鍵のアイコンが表示されます。

- グループのライブ検索と出品の取得には、そのグループの POESESSID が使われます。購入には常に **トレード用クッキー** の共通の POESESSID が使われ、こちらは引き続き必須です。
- 独自の POESESSID がないグループは、共通のものを使います。独自のものを持てるグループは最大 10 個です。
- 値を変更すると、グループで実行中の検索は、進行中の購入が終わってから、新しい値で自動的に再接続します。実行中の検索を、別の POESESSID を持つグループに移した場合も、同じように再接続します。
- 取引サイトがグループ独自の POESESSID を拒否した場合、それを使う検索だけが停止し（同じ POESESSID を持つすべてのグループ）、そのグループの鍵が赤くなり、POEFixer がメッセージを表示します。POESESSID が共通のものと同じグループは、共通のものとして扱われます。**構成 → 通知** で **取引を停止しました** をオンにしておくと、このメッセージは Discord や Telegram にも届きます。新しい POESESSID をコピーして **グループ設定** に貼り付けてから、グループをもう一度開始してください。
- 韓国レルムでは、**追加 Cookie** にチェックが入っていて内容が入力されている間、すべての検索が共通の Cookie を使い、グループの欄は無効になります。
- TradeNode では、グループの歯車（**Group settings**）に同じ欄 **POESESSID for this group** があります。グループ見出しの灰色の鍵は、そのグループが独自の POESESSID を持っていることを示します。赤い鍵は、取引サイトがそれを拒否して、そのグループの検索が停止されたことを示します。パネルの **Notifications** セクションで、Discord、Telegram、ポップアップに知らせてもらえます（**A POESESSID was refused**）。

<a id="korean-realm"></a>
## 韓国レルム

内蔵データソースで、韓国の取引サイトが POESESSID だけでは受け付けない場合は、**追加 Cookie** にチェックを入れてください。ブラウザーの開発者ツールで Network を開き、韓国の取引サイトへのリクエストを選び、Request Headers → Cookie の値全体をコピーして、表示される欄に貼り付けます。メインの **POESESSID** 欄にも入力した場合は、そちらの値が優先されます。

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## ヘルプ

| 問題 | 対処方法 |
|---|---|
| Trade Cookies のセクションがない | データソースを確認してください。ブラウザー拡張機能モードでは、ブラウザーでログインするため、このセクションは表示されません。 |
| 取引サイトがセッションを拒否する、または 401 が表示される | 正しいアカウントでログインし直し、新しい POESESSID をコピーしてください。別の Path of Exile のサイトではなく、`pathofexile2.com` から取得します。その後、ブラウザーでログアウトしないでください。ログアウトすると、コピーしたセッションが終了します。 |
| 新しい POESESSID を何度も入力しなければならない | 取引サイトは、多くの場合ゲームのアップデート後に、自分でセッションを終了します。決まった時間はありません。ブラウザーでログアウトしても終了します。`pathofexile2.com` ではなく www.pathofexile.com からコピーした場合も同じです。**ブラウザ拡張機能** なら、コピーするものはありません。 |
| 検索に **監視中** と表示されているのに「POESESSID refused」になる | Path of Exile 2 の取引は `pathofexile2.com` に移りました。www.pathofexile.com の値は拒否されます。`pathofexile2.com` から新しい値をコピーして、メインの欄（プログラムでは **トレード用クッキー**、TradeNode ではアカウント）と、独自の値を持つすべてのグループに入力してください。プログラムでは、購入には常にメインの欄が使われます。 |
| 検索が **リンク中...** のまま | 新しい POESESSID をコピーしてください。それでも直らない場合は、[検索が Linking のまま](wiki_ja#search-does-not-connect)を参照してください。 |
| グループの鍵が赤い | 取引サイトがそのグループの POESESSID を拒否しました。そのグループが使うアカウントの新しい値をコピーして **グループ設定** に貼り付け、グループを開始してください。[グループの POESESSID](#group-poesessid) を参照してください。 |
| 内蔵の取引で 403 やブラウザーの確認が表示される | 選んだブラウザーでサイトを開き、確認を完了してから、Cookie を取り直してください。 |
| Cookie を入力したのに取引を開始できない | [取引の設定](wiki_ja#trade)とアカウントの状態を確認してください。Cookie でキャラクターがゲームにログインすることはありません。 |

[利用ガイドに戻る](wiki_ja) · [Trade Bridge](Trade-Bridge-JA) · [その他のヘルプ](wiki_ja#help)
