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
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/google.list,🔍 谷歌服务
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/google-voice.list,🇺🇲 美国
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/ban-ad.list,🛑 广告拦截
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/ban-program-ad.list,🍃 应用净化
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/apple-intelligence.list,✨ 人工智能
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/sling.list,💫 American streaming
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/bbc.list,📺 BBC
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/abema.list,🇯🇵 日本
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/dazn.list,🥊 DAZN
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/tiktok.list,🎵 Tiktok
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/microsoft.list,Ⓜ️ 微软服务
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/apple-proxy.list,🇺🇲 美国
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/apple.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/google-drive.list,🤖️ 谷歌云盘
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/twitter.list,🐦 Twitter
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/telegram.list,📲 电报信息
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/paypal.list,💳 贝宝支付
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/steam-cn.list,🎯 全球直连
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/steam.list,🎮 游戏平台
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/playstation.list,🎮 游戏平台
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/netease-music.list,🎵 网易云音乐
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/china-media.list,🌏 国内媒体
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/proxy-gfw.list,🔰 节点选择
RULE-SET,https://raw.githubusercontent.com/chenqiannice/surge-rules/main/china-direct.list,🎯 全球直连
```

`boccn-direct.list` 只有内地中国银行相关后缀，建议挂 `DIRECT`，并写在 `hk-banks.list` 前面，避免内地中行 App 风控。

`apple-proxy.list` 需写在 `apple.list` 前面：Apple TV+、Apple News、Apple Intelligence 走代理，`apple.list`（地图、App Store、iCloud 等）挂 `DIRECT`。

## 文件

- `ibkr.list`：盈透证券（Interactive Brokers）。TWS / IB Gateway 的行情和交易除 HTTPS 外还会使用 TCP 4000 / 4001，域名规则覆盖不到这些端口，如需完整走代理请使用透明代理或 SOCKS，不要只开 HTTP 代理。
- `hk-banks.list`：香港银行，包括中银香港、汇丰、恒生、众安、汇立、蚂蚁银行（香港）/ AlipayHK，以及渣打、花旗香港、东亚、星展香港、Mox、Livi、平安数字银行等。Pay+、汇丰证券+ / Reward+、恒生投资快没有独立主域，已被对应银行后缀覆盖。
- `boccn-direct.list`：内地中国银行，建议直连。
- `schwab.list`：嘉信理财（Charles Schwab），含区域站、自有 CDN、thinkorswim、仍在使用的 TD Ameritrade 官方域，以及更名后的 DAFgiving360。thinkorswim 桌面端除 HTTPS 外还会走 WebSocket（如 `*.schwabcloud.com`），域名已收入；如使用透明代理，需放行 WSS，不能只开 HTTP 代理。
- `ai.list`：Grok / xAI（含 Grok Bot）、Gemini / Google AI、ChatGPT / OpenAI、Claude / Anthropic、Meta Muse / Meta AI 共 5 个平台，148 条。Grok / Gemini 部分故意不收录过宽根域，例如 google.com、googleapis.com、x.com、accounts.google.com；Meta Muse / Meta AI 规则已从 `muse.list` 整合进来。Grok Bot 域名见官方文档 `docs.grok.com/grok-bot/proxies`（cursor.sh、cursor.com、cursorvm.com、cursor-cdn.com、cursorapi.com）。
- `muse.list`：Meta Muse / Meta AI，含 Muse 核心域、云端 VM 网关、用户内容、Meta 账号登录与共用 CDN。已整合进 `ai.list`。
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
- `google.list`：Google 通用服务（搜索、Gmail、Voice、Drive、Maps、Play、Photos、账号与 CDN 等），已整合 Google Voice 与 Google Drive。建议放在 `ai.list`（Gemini）和 `youtube.list` 之后、`proxy-gfw.list` 之前。
- `google-voice.list`：Google Voice，含 voice.google.com、telephony.goog、Voice API / 实时信令主机、STUN，以及账号登录 accounts.google.com、oauth2.googleapis.com 和推送 mtalk.google.com。建议指向固定的美国节点，并放在 google-drive.list 与通用代理规则之前。accounts.google.com、clients6.google.com、mtalk.google.com 也是其他 Google 服务共用的主机。
- `ban-ad.list`：常见广告关键字与广告联盟。
- `ban-program-ad.list`：常用应用的去广告规则。
- `apple-intelligence.list`：Apple Intelligence、Siri 与搜索相关域名。
- `sling.list`：Sling TV。
- `bbc.list`：BBC 与 BBC iPlayer。
- `abema.list`：Abema。
- `dazn.list`：DAZN。
- `tiktok.list`：TikTok。其中 snssdk.com 也用于抖音，如需抖音直连，请把 douyin-direct.list 放在本规则集之前。
- `microsoft.list`：微软服务，合并了 OneDrive、Microsoft 与 Bing。
- `apple-proxy.list`：Apple TV+、Apple News 与 Apple Intelligence，28 条。需写在 `apple.list` 前面并走代理；与挂 `DIRECT` 的 `apple.list` 搭配使用。
- `apple.list`：苹果全套服务，已整合通用 Apple 规则与域名集、Apple TV+、Apple News 及 Apple Intelligence，一条 RULE-SET 即可覆盖。拆分时建议挂 `DIRECT`，并放在 `apple-proxy.list` 之后。
- `google-drive.list`：Google Drive 与 Google Docs。含 www.googleapis.com 与 googleusercontent.com，会命中其他 Google 服务的部分 API 与图片流量，建议放在 Google 专项规则之后。
- `twitter.list`：Twitter / X。
- `telegram.list`：Telegram，含域名与 IP 段。
- `paypal.list`：PayPal。
- `steam-cn.list`：Steam 国内下载与蒸汽平台，建议直连，并放在 steam.list 之前。
- `steam.list`：Steam。
- `playstation.list`：PlayStation。
- `netease-music.list`：网易云音乐。
- `china-media.list`：国内媒体，合并了哔哩哔哩、爱奇艺、优酷、腾讯视频等与人人影视。
- `proxy-gfw.list`：通用代理列表。
- `china-direct.list`：国内直连，合并了 ChinaMax 域名、下载工具、白名单与 Google 中国相关域名，已去重。建议配合 `GEOIP,CN,DIRECT` 使用，并放在 proxy-gfw.list 之后。
- `soul.sgmodule`：Soul 去广告模块，只拦截广告。启用前需信任 MITM 证书并开启 HTTPS 解密。安装地址：https://raw.githubusercontent.com/chenqiannice/surge-rules/main/soul.sgmodule

规则格式为 Surge `RULE-SET` 可用的 `DOMAIN-SUFFIX` / `DOMAIN` / `DOMAIN-KEYWORD` / `USER-AGENT` / `PROCESS-NAME` 等，Quantumult 等客户端也可按同样后缀引用 raw 地址，策略同样在本地配置里指定。
