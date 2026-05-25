[← Home](Home)

---

# 交易 Cookies

POE2Fixer 需要从您的 `pathofexile.com` 浏览器会话中获取两个 cookies,以代表您进行交易请求:

- `POESESSID` — 您已登录的会话令牌。
- `cf_clearance` — Cloudflare 反机器人放行 cookie。

它们在 **Configuration → Settings → Trade Cookies** 中手动输入。值在存储时加密(Windows DPAPI,绑定到机器),并保存在内存的 `SecureString` 中,该字符串在应用程序退出时会自行清除。

## 如何获取

1. 在常用浏览器(Chrome、Edge 或 Firefox)中打开 `https://www.pathofexile.com` 并登录。如果出现 Cloudflare 检查,请完成验证。
2. 按 **F12** 打开 DevTools。
3. 转到 **Application** 标签(Chrome / Edge)或 **Storage** 标签(Firefox)→ **Cookies** → 选择 `pathofexile.com`。
4. 找到 `POESESSID` 行,双击其 **Value**,按 **Ctrl+C**。

   *(Screenshot: DevTools 显示高亮的 POESESSID)*
5. 在 POE2Fixer 中,点击 Settings 中 *POESESSID* 旁边的 📋 **Paste** 按钮。
6. 对 `cf_clearance` 重复此操作。

## 何时刷新

- `POESESSID` 在您从浏览器的 pathofexile.com 注销时过期,或在几周不活跃后过期。如果交易因 HTTP 401 而停止工作,请刷新两个 cookies。
- `cf_clearance` 在未使用约 1 小时后过期,或在 Cloudflare 决定重新挑战您时过期。如果交易返回 HTTP 403,请刷新 `cf_clearance`。

## 为什么没有嵌入式浏览器?

以前的版本使用嵌入式 Microsoft Edge WebView2 自动抓取这些 cookies。这会增加约 250 MB 的运行时,依赖于单独安装的 WebView2 Runtime,并使反作弊兼容性复杂化。手动输入是一次性设置;值以加密形式存储,永远不会离开您的机器。

## 安全性

- 存储为单个 DPAPI blob:`Configs/general/cookies.dat`。该文件在任何其他机器上都不可读。
- `config.json` 文件**不**包含 cookies(它们是分开的,以避免通过明文配置泄漏)。
- 设置 UI 不允许将值复制出来 — 掩码显示使用不可复制的标签,而不是文本输入框。显示按钮只在原位置显示该值以便验证。


---

[← Home](Home)
