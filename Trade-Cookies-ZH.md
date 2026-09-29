# 交易 Cookie

[选择语言](Home) · [使用指南](wiki_zh) · [交易设置](wiki_zh#trade)

Cookie 让 POEFixer 使用你的交易网站登录状态。请从将用于交易的同一个游戏账号复制，并对其值保密。

[选择方式](#setup) · [复制 Cookie](#copy) · [分组 POESESSID](#group-poesessid) · [韩服区域](#korean-realm) · [帮助](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## 选择使用方式

| 使用方式 | 需要输入什么 |
|---|---|
| **浏览器扩展** | 无需复制。在浏览器中登录交易网站即可，参见 [Trade Bridge](Trade-Bridge-ZH)。 |
| **内置 (tls-client)** | 在 **配置 → 交易 → 交易 Cookie** 中输入 **POESESSID**。**附加 Cookie** 为可选项。 |
| **远程 TLS 代理程序** | 在同一页面输入 **POESESSID**。Agent 仅使用 POESESSID。 |
| **TradeNode** | 在网页面板的 **Trade** 中填写该账号的 **POESESSID**，参见 [TradeNode 设置](wiki_zh#tradenode)。 |

在 **内置 (tls-client)** 和 **远程 TLS 代理程序** 方式下以及 TradeNode 中，搜索分组还可以使用专用的 POESESSID，参见 [分组 POESESSID](#group-poesessid)。

<a id="how-to-get-them"></a>
<a id="copy"></a>
## 复制并输入 Cookie

1. 更改桌面端 Cookie 前，请停止正在运行的交易。
2. 使用内置数据源时，在 **浏览器** 中选择 **Google Chrome** 或 **Firefox**，并从本机所选的同一浏览器复制 Cookie。
3. 在浏览器中打开官方 Path of Exile 交易网站，登录并完成浏览器检查。
4. 按 **F12**。Chrome 打开 **Application → Cookies**；Firefox 打开 **Storage → Cookies**。选择交易网站的域名。
5. 找到 **POESESSID**，选择并复制其 **Value**，粘贴到 POEFixer 的 **POESESSID** 栏。只复制值，不要带 Cookie 名称。
6. 如需其他 Cookie，请勾选 **附加 Cookie**，在出现的输入栏中填写，例如 `name=value; name2=value2`。如有需要，也可在此添加 `cf_clearance`。
7. 点击输入栏外部。更改会自动保存，可用眼睛按钮查看输入内容。

桌面端 Cookie 表单没有 **Save** 或 **Check cookies** 按钮。如果提示交易进行中导致更改未保存，请停止交易并等待保存确认。

正常使用时无需勾选 **附加 Cookie**：POESESSID 为必填项，其他 Cookie 可选。取消勾选会保留已保存的内容，但不再使用。如果粘贴的 Cookie 包含不同的 POESESSID，主 **POESESSID** 栏的值优先。附加 Cookie 用于应用的通用会话；设有专用 POESESSID 的分组仍使用各自的会话。在 **远程 TLS 代理程序** 模式下，附加 Cookie 仅用于应用自身发送的请求，Agent 仅使用 POESESSID。

<a id="group-poesessid"></a>
## 分组 POESESSID

搜索分组可以使用专用的 POESESSID，例如每个分组使用一个不同的交易账号。此功能适用于 **内置 (tls-client)** 和 **远程 TLS 代理程序**，以及 TradeNode。**浏览器扩展** 不使用它：扩展始终使用其所在浏览器的会话。

1. 按照 [复制并输入 Cookie](#copy) 中的步骤，复制该分组要使用的账号的 POESESSID。
2. 在 **交易链接** 中按分组的滑块按钮（**分组设置**），将值粘贴到 **POESESSID** 栏。点击输入栏外部即可自动保存。眼睛按钮可显示值，橡皮擦（**清除**）可清除值。
3. 分组标题上会出现一个钥匙图标。

- 该分组的实时搜索和物品详情获取使用其专用 POESESSID。购买始终使用 **交易 Cookie** 中的通用 POESESSID，因此通用值仍然必需。
- 没有专用 POESESSID 的分组使用通用值。最多 10 个分组可以设置专用 POESESSID。
- 更改后，分组中正在运行的搜索会在进行中的购买完成后，自动使用新值重新连接。把正在运行的搜索移到使用不同 POESESSID 的分组时，也会以同样方式重新连接。
- 如果交易网站拒绝某个分组的专用 POESESSID，只有使用它的搜索会停止（所有使用该 POESESSID 的分组），这些搜索所在分组的钥匙变为红色，POEFixer 会显示一条消息。POESESSID 与通用值相同的分组视为使用通用值。如果在 **配置 → 通知** 中开启了 **交易已停止**，该消息还会发送到 Discord 或 Telegram。复制新的 POESESSID，粘贴到 **分组设置** 中，然后重新启动该分组。
- 韩服区域勾选并填写 **附加 Cookie** 时，所有搜索均使用通用 Cookie，分组的输入栏会被禁用。
- 在 TradeNode 中，分组的齿轮（**Group settings**）里有同样的输入栏 **POESESSID for this group**。分组标题中的灰色钥匙表示该分组有专用 POESESSID；红色钥匙表示交易网站拒绝了它，该分组的搜索已停止。面板的 **Notifications** 栏目可通过 Discord、Telegram 或弹窗告知此事（**Group POESESSID refused**）。

<a id="korean-realm"></a>
## 韩服区域

使用内置数据源时，如果韩服交易网站不接受单独的 POESESSID，请勾选 **附加 Cookie**。在浏览器开发者工具中打开 **Network**，选择发往韩服交易网站的请求，将 **Request Headers → Cookie** 的完整值复制到出现的输入栏。如果同时填写了主 **POESESSID** 栏，其值优先。

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## 帮助

| 问题 | 处理方法 |
|---|---|
| 找不到 Trade Cookies 栏目 | 检查数据源。Browser extension 模式通过浏览器登录，因此隐藏该栏目。 |
| 交易网站拒绝会话或显示 **401** | 使用正确账号重新登录，复制新的 POESESSID。 |
| 分组的钥匙是红色 | 交易网站拒绝了该分组的 POESESSID。复制该分组所用账号的新 POESESSID，粘贴到 **分组设置** 中，然后启动该分组。参见 [分组 POESESSID](#group-poesessid)。 |
| 内置交易显示 **403** 或浏览器检查 | 在所选浏览器打开网站，完成检查并更新 Cookie。 |
| 已输入 Cookie，但无法开始交易 | 检查[交易设置](wiki_zh#trade)和账号状态。Cookie 不会让角色登录游戏。 |

[返回使用指南](wiki_zh) · [Trade Bridge](Trade-Bridge-ZH) · [更多帮助](wiki_zh#help)
