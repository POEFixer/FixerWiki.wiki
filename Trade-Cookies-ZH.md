# 交易 Cookie

[选择语言](Home) · [使用指南](wiki_zh) · [交易设置](wiki_zh#trade)

Cookie 让 POEFixer 使用你的交易网站登录状态。请从将用于交易的同一个游戏账号复制，并对其值保密。

[选择方式](#setup) · [复制 Cookie](#copy) · [韩服区域](#korean-realm) · [帮助](#help)

<a id="browser-selection"></a>
<a id="setup"></a>
## 选择使用方式

| 使用方式 | 需要输入什么 |
|---|---|
| **浏览器扩展** | 无需复制。在浏览器中登录交易网站即可，参见 [Trade Bridge](Trade-Bridge-ZH)。 |
| **内置 (tls-client)** | 在 **配置 → 交易 → 交易 Cookie** 中输入 **POESESSID** 和 **cf_clearance**。 |
| **远程 TLS 代理程序** | 在同一页面输入 **POESESSID**。此模式不需要 **cf_clearance**。 |
| **TradeNode** | 在网页面板的 **Trade** 中填写该账号的 **POESESSID**，参见 [TradeNode 设置](wiki_zh#tradenode)。 |

<a id="how-to-get-them"></a>
<a id="copy"></a>
## 复制并输入 Cookie

1. 更改桌面端 Cookie 前，请停止正在运行的交易。
2. 使用内置数据源时，在 **浏览器** 中选择 **Google Chrome** 或 **Firefox**，并从本机所选的同一浏览器复制 Cookie。
3. 在浏览器中打开官方 Path of Exile 交易网站，登录并完成浏览器检查。
4. 按 **F12**。Chrome 打开 **Application → Cookies**；Firefox 打开 **Storage → Cookies**。选择交易网站的域名。
5. 找到 **POESESSID**，选择并复制其 **Value**，粘贴到 POEFixer 的 **POESESSID** 栏。只复制值，不要带 Cookie 名称。
6. 使用内置数据源时，对 **cf_clearance** 重复相同操作。
7. 点击输入栏外部。更改会自动保存，可用眼睛按钮查看输入内容。

桌面端 Cookie 表单没有 **Save** 或 **Check cookies** 按钮。如果提示交易进行中导致更改未保存，请停止交易并等待保存确认。

<a id="korean-realm"></a>
## 韩服区域

使用内置数据源时，如果韩服交易网站不接受单独的 POESESSID，请使用 **Full Cookie (Korean realm)**。在浏览器开发者工具中打开 **Network**，选择发往韩服交易网站的请求，将 **Request Headers → Cookie** 复制到该栏。此栏需要完整的请求头值。

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>
## 帮助

| 问题 | 处理方法 |
|---|---|
| 找不到 Trade Cookies 栏目 | 检查数据源。Browser extension 模式通过浏览器登录，因此隐藏该栏目。 |
| 交易网站拒绝会话或显示 **401** | 使用正确账号重新登录，复制新的 POESESSID。 |
| 内置交易显示 **403** 或浏览器检查 | 在所选浏览器打开网站，完成检查并更新 Cookie。 |
| 已输入 Cookie，但无法开始交易 | 检查[交易设置](wiki_zh#trade)和账号状态。Cookie 不会让角色登录游戏。 |

[返回使用指南](wiki_zh) · [Trade Bridge](Trade-Bridge-ZH) · [更多帮助](wiki_zh#help)
