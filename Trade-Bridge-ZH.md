# Trade Bridge（浏览器扩展）

[选择语言](Home) · [使用指南](wiki_zh) · [交易设置](wiki_zh#trade)

免费的 Trade Bridge 扩展使用浏览器中的交易网站登录状态查找物品并联系卖家，购买由 POEFixer 处理。请让 POEFixer 和浏览器在同一台电脑上保持运行。

搜索、购买设置和日志都在 POEFixer 中管理。**浏览器扩展** 模式无需复制 Cookie。许可证必须包含你要使用的交易功能。

[安装](#install) · [连接](#connect) · [购买物品](#use) · [远程 Agent](#remote-agent) · [帮助](#help)

<a id="1-how-it-works"></a>
<a id="2-install-the-extension"></a>
<a id="install"></a>
## 安装扩展

选择对应浏览器的步骤。扩展已包含在 POEFixer 中。

<a id="chrome--edge"></a>
<a id="chrome-edge"></a>
### Chrome 或 Edge

1. 在 POEFixer 中打开 **配置 → 交易**，在 **交易数据源** 下选择 **浏览器扩展**。
2. 点击 **辅助安装…**。它会准备两个扩展文件夹并打开本指南。
3. 在成功提示的 **Chrome / Edge** 下，点击显示的文件夹路径旁的 **Copy**。Chrome 或 Edge 请使用此文件夹。
4. 在 Chrome 中打开 `chrome://extensions`，或在 Edge 中打开 `edge://extensions`。
5. 启用 **Developer mode**。
6. 点击 **Load unpacked**，粘贴刚复制的路径并选择该文件夹。

手动安装时，解压 POEFixer 文件夹中的 `Resources\extension\poefixer-extension-chrome.zip`。在第 5 步选择解压后包含 `manifest.json` 的文件夹。

POEFixer 更新后，请再次点击 **辅助安装…** 以准备新文件夹。 POEFixer 更新后，请打开浏览器扩展页面，点击 Trade Bridge 的 **Reload**。如果通过 ZIP 安装，请先解压新版文件。

<a id="firefox"></a>
### Firefox

手动安装时，解压 POEFixer 文件夹中的 `Resources\extension\poefixer-extension-firefox.zip`。

1. 在 POEFixer 中打开 **配置 → 交易**，在 **交易数据源** 下选择 **浏览器扩展**。
2. 点击 **辅助安装…**。它会准备两个扩展文件夹并打开本指南。
3. 在成功提示的 **Firefox** 下，点击显示的文件夹路径旁的 **Copy**。
4. 在 Firefox 中打开 `about:debugging#/runtime/this-firefox`。
5. 点击 **Load Temporary Add-on…**，选择已复制的 Firefox 文件夹中的 `manifest.json`。
6. Firefox 重启后需重复此操作，因为临时附加组件不会保留安装状态。

Firefox 永久安装需要 Mozilla 签名的附加组件。随附 ZIP 请使用上述临时安装步骤。

POEFixer 更新后，请再次点击 **辅助安装…**，复制新的 **Firefox** 路径，选择其中的 `manifest.json`，然后点击 Trade Bridge 的 **Reload**。Firefox 重启后也请重复此操作。
<a id="then-connect"></a>
<a id="connect"></a>
## 连接 POEFixer

1. 将 **配置 → 交易 → 交易数据源** 保持为 **浏览器扩展**。
2. 记下 **Port**，默认是 **47362**。如果桥接已停止，点击 **启动桥接**。
3. 在浏览器中打开扩展弹窗，输入相同的 **Port** 并点击 **Save**。
4. 确认弹窗显示 **Host: connected**。
5. 在该浏览器的官方交易网站登录要用于交易的账号。

使用 **Memory** 或 **WGC** 时，游戏必须保持运行。[Packages](wiki_zh#packages) 则通过 POEFixer 登录，游戏客户端可以关闭。

<a id="3-use-it"></a>
<a id="use"></a>
## 查找并购买物品

1. 在官方交易网站为正确的游戏和赛季创建搜索，设置愿意支付的价格，再复制搜索 URL。
2. 在 POEFixer 中打开 **交易链接**，点击搜索上方的 **+**。粘贴地址，输入名称，再按 **追踪 URL**。
3. 检查该搜索的通货筛选和[支出限额](wiki_zh#spend-limit)。
4. 按搜索的 **Play** 按钮开始购买符合条件的新上架物品。按 **Stop** 停止该搜索。

扩展会为每个运行中的搜索打开一个固定的后台标签页。请保持这些标签页打开并维持登录。无需在浏览器里手动启动 Live Search。可在 POEFixer 中查看搜索状态，确认是否就绪。

如果交易网站在某个固定标签页中显示浏览器检查，POEFixer 会把该搜索的状态设为 **Cloudflare** 并弹出通知，扩展图标也会显示 **!**。请在浏览器中打开该固定标签页并完成检查；之后该搜索会自行连接。

要购买已有上架物品，先停止实时搜索，再点击该搜索的**购物车**。选择数量或 **购买所有列出的物品**。Manual Buy 与实时搜索不能同时运行。结果可在 **交易日志** 中查看。

<a id="packages-multi-item-seller-batches"></a>
购买选项在 **配置 → 交易** 中设置，使用相同的 [Auto-Stash](wiki_zh#auto-stash) 设置。Packages 模式下，一次拜访可能从同一卖家购买多件符合条件的物品。再次购买同一物品前，请先确认任何 **Unknown** 结果。

<a id="remote-agent"></a>
## 可选：Remote TLS agent

这是面向自有 Linux 主机用户的独立数据源。电脑上的 POEFixer 必须保持运行。想在电脑关机后交易，请参见 [TradeNode](wiki_zh#tradenode)。

1. 在 **配置 → 交易** 中选择 **远程 TLS 代理程序**，在 Linux 主机上按此处显示的安装说明操作。
2. 在 **远程 TLS 代理程序** 下，于 **代理程序地址** 中输入主机。使用 `host` 或 `host:port` 格式，默认端口为 **47362**。主机和托管商的防火墙都必须允许访问该端口。
3. 按 **生成**，复制 **配对码**，将完整代码粘贴到安装脚本的配对提示中。
4. 在同页的 **交易 Cookie** 下输入 **POESESSID**。参见[交易 Cookie](Trade-Cookies-ZH)。
5. 点击 **启动桥接**，等待显示 **代理程序已连接**。

<a id="several-agents"></a>
### 多个 Agent

POEFixer 可以使用多个 Agent，每台 Linux 主机一个。按 **添加代理程序**，然后按第 2、3 步为新 Agent 设置它自己的地址和配对码。每个搜索分组在其 **分组设置** 的 **代理程序** 中选择所用的 Agent；未分组的搜索和未做选择的分组在 **默认代理程序** 上运行。

- 一个搜索只在一个 Agent 上运行。如果同一个搜索位于两个使用不同 Agent 的分组中，第二个副本会显示 **重复搜索**，且不会运行。
- 多个 Agent 同时找到物品时，POEFixer 通过第一个 Agent 购买；其他 Agent 会等到该次购买结束。
- Agent 离线时，其搜索会显示 **代理程序不可用**，不会被转移到其他 Agent。

更改地址或配对密钥后会自动生效：只有该 Agent 会重新连接。新的配对密钥也需要在主机上用 `pfx pair` 输入。POEFixer 提示 Agent 过期时，请在该主机上运行 `sudo pfx update`。一个 Agent 同一时间只能服务一个 POEFixer 实例。Remote TLS agent 不支持韩服区域。

<a id="5-troubleshooting"></a>
<a id="help"></a>
## 帮助

| 现象 | 处理方法 |
|---|---|
| **Host: disconnected** | 保持 POEFixer 打开，启动桥接，并确保应用与扩展弹窗的 Port 一致。 |
| 扩展已连接，但无法购买 | 检查账号和游戏状态，以及 POEFixer 中的提示。Packages 需要完成登录和角色选择。 |
| 搜索始终未就绪 | 打开该搜索的固定标签页，确认交易网站已登录，并完成浏览器检查。 |
| 状态为 **Cloudflare** | 在浏览器中打开该搜索的固定标签页并完成检查。之后该搜索会自行连接。 |
| 浏览器扩展过旧 | 更新 POEFixer，然后重新加载扩展。 |
| 端口已被占用 | 在 POEFixer 和弹窗中选择另一个 Port，然后重启桥接。 |
| Agent 无法连接 | 检查地址、服务和两侧防火墙。配对被拒绝时，在主机上输入新的配对代码。 |

[返回使用指南](wiki_zh) · [交易 Cookie](Trade-Cookies-ZH) · [更多帮助](wiki_zh#help)
