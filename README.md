# Surge 分流规则

本仓库只包含匹配规则，不写策略名。在 Surge 配置里用 `RULE-SET` 自行指定策略。

## 用法

在配置的 `[Rule]` 段按需添加，把最后的策略名改成你自己的：

```ini
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/ibkr.list,📈 Interactive Brokers
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/boccn-direct.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/hk-banks.list,🇭🇰 Banking
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/schwab.list,📈 Charles Schwab
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/ai.list,🤖 AI
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/disney-espn.list,🎬 Disney+
```

`boccn-direct.list` 只有内地中国银行相关后缀，建议挂 `DIRECT`，并写在 `hk-banks.list` 前面，避免内地中行 App 风控。

## 文件

- `ibkr.list`：盈透证券（Interactive Brokers）。TWS / IB Gateway 的行情和交易除 HTTPS 外还会使用 TCP 4000 / 4001，域名规则覆盖不到这些端口，如需完整走代理请使用透明代理或 SOCKS，不要只开 HTTP 代理。
- `hk-banks.list`：香港银行，包括中银香港、汇丰、恒生、众安、汇立、蚂蚁银行（香港）/ AlipayHK，以及渣打、花旗香港、东亚、星展香港、Mox、Livi、平安数字银行等。Pay+、汇丰证券+ / Reward+、恒生投资快没有独立主域，已被对应银行后缀覆盖。
- `boccn-direct.list`：内地中国银行，建议直连。
- `schwab.list`：嘉信理财（Charles Schwab），含区域站、自有 CDN、thinkorswim、仍在使用的 TD Ameritrade 官方域，以及更名后的 DAFgiving360。thinkorswim 桌面端除 HTTPS 外还会走 WebSocket（如 `*.schwabcloud.com`），域名已收入；如使用透明代理，需放行 WSS，不能只开 HTTP 代理。
- `ai.list`：Grok / xAI、Gemini / Google AI、ChatGPT / OpenAI、Claude / Anthropic 的第一方及已核实工具主机。故意不收录过宽根域，例如 google.com、googleapis.com、x.com、accounts.google.com。
- `disney-espn.list`：Disney+ 与 ESPN+（含 ESPN Select / Unlimited），含 BAMTech / Disney Streaming 共用平台与区域 disneyplus.* 域名。不收录整个 disney.com、go.com；印度 Hotstar 未收入。

规则格式为 Surge `RULE-SET` 可用的 `DOMAIN-SUFFIX` / `DOMAIN` / `DOMAIN-KEYWORD`，Quantumult 等客户端也可按同样后缀引用 raw 地址，策略同样在本地配置里指定。
