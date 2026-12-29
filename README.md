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
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/muse.list,🤖 Muse
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/disney-espn.list,🎬 Disney+
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/netflix.list,📺 Netflix
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/youtube.list,📺 YouTube
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/primevideo.list,📺 Prime Video
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/max.list,📺 Max
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/appletv.list,📺 Apple TV+
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/hulu.list,📺 Hulu
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/paramount.list,📺 Paramount+
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/peacock.list,📺 Peacock
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/stan.list,📺 Stan
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/spotify.list,💿 Spotify
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/immersive-translate.list,🌐 Immersive Translate
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/usmart.list,🇭🇰 香港
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/douyin-direct.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/us-tv.list,💫 American streaming
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/nba.list,🏀 NBA
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/clubhouse.list,📻 Clubhouse
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/tidal.list,🇺🇲 美国
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/apple-news.list,🇺🇲 美国
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/dropbox.list,📦 Dropbox
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/speedtest.list,✈️ Speedtest
```

`boccn-direct.list` 只有内地中国银行相关后缀，建议挂 `DIRECT`，并写在 `hk-banks.list` 前面，避免内地中行 App 风控。

## 文件

- `ibkr.list`：盈透证券（Interactive Brokers）。TWS / IB Gateway 的行情和交易除 HTTPS 外还会使用 TCP 4000 / 4001，域名规则覆盖不到这些端口，如需完整走代理请使用透明代理或 SOCKS，不要只开 HTTP 代理。
- `hk-banks.list`：香港银行，包括中银香港、汇丰、恒生、众安、汇立、蚂蚁银行（香港）/ AlipayHK，以及渣打、花旗香港、东亚、星展香港、Mox、Livi、平安数字银行等。Pay+、汇丰证券+ / Reward+、恒生投资快没有独立主域，已被对应银行后缀覆盖。
- `boccn-direct.list`：内地中国银行，建议直连。
- `schwab.list`：嘉信理财（Charles Schwab），含区域站、自有 CDN、thinkorswim、仍在使用的 TD Ameritrade 官方域，以及更名后的 DAFgiving360。thinkorswim 桌面端除 HTTPS 外还会走 WebSocket（如 `*.schwabcloud.com`），域名已收入；如使用透明代理，需放行 WSS，不能只开 HTTP 代理。
- `ai.list`：Grok / xAI、Gemini / Google AI、ChatGPT / OpenAI、Claude / Anthropic 的第一方及已核实工具主机。故意不收录过宽根域，例如 google.com、googleapis.com、x.com、accounts.google.com。
- `disney-espn.list`：Disney+ 与 ESPN+（含 ESPN Select / Unlimited），含 BAMTech / Disney Streaming 共用平台与区域 disneyplus.* 域名。不收录整个 disney.com、go.com；印度 Hotstar 未收入。
- `netflix.list`：Netflix，含 Open Connect 自有域以及官方测速站 fast.com，还有 Tudum 等品牌站。
- `youtube.list`：YouTube / YouTube Music / YouTube Premium。播放需要 `googlevideo.com`；用 `DOMAIN-KEYWORD,youtube` 覆盖各区域站（如 youtube.co.uk）。不收录 google.com、googleapis.com、gstatic.com。
- `primevideo.list`：Amazon Prime Video。不收录整个 amazon.com；包含 aiv/pv 自有 CDN，以及海报图主机 `m.media-amazon.com`。
- `max.list`：Max / HBO Max，含 discomax、warnermediacdn，以及仍在使用的 HBO Go 亚洲 / 北欧官方域。
- `appletv.list`：Apple TV+。只收 `tv.apple.com` 及已核实的播放 / UTS / HLS 精确主机，不收录整个 apple.com、mzstatic.com。
- `hulu.list`：Hulu（美国）与 Hulu 日本；只收 Hulu 专用的 BAMTech 播放主机，不收录整个 bamgrid.com。
- `paramount.list`：Paramount+，含 pplusstatic 与 CBS Interactive 流媒体平台域。
- `peacock.list`：Peacock，主要覆盖 peacocktv.com 与 NBCUniversal OTT 平台 nbcuott.com。
- `spotify.list`：Spotify，含 scdn / spotifycdn 自有 CDN，以及 Spotify 专用的 Akamai / Fastly 主机。
- `usmart.list`：盈立证券（uSMART），含区域站与专用云存储主机。
- `douyin-direct.list`：字节跳动 / 抖音，建议直连。
- `us-tv.list`：ABC、CBS / Showtime / Pluto TV、FOX、NBC 与 Fubo，以及 Hulu 的少量补充域名。Hulu、Paramount+、Peacock 的主要域名分别见对应规则集。
- `nba.list`：NBA，含直播 CDN 与相关服务主机。
- `clubhouse.list`：Clubhouse，含应用、API 与 IP 段。
- `tidal.list`：TIDAL 音乐。
- `apple-news.list`：Apple News，建议放在通用 Apple 规则之前。
- `dropbox.list`：Dropbox，含文件存储与分享域名。
- `speedtest.list`：Speedtest，含 Ookla 与 speed.cloudflare.com。

规则格式为 Surge `RULE-SET` 可用的 `DOMAIN-SUFFIX` / `DOMAIN` / `DOMAIN-KEYWORD`，Quantumult 等客户端也可按同样后缀引用 raw 地址，策略同样在本地配置里指定。
