# Reddit 数据 API · 不用申请应用：搜帖子、读评论串、社区最热、用户发言

简体中文 | [English](README.md)

不用注册 Reddit 应用，用代码或 AI 搜 Reddit 帖子，读完整评论串，取一个社区的最新和历来最高分帖子，看一个用户发过什么。13 个接口，一把 [DataXAPI](https://dataxapi.com/zh/?ref=gh-reddit-api) Key 都能调，按次付费，$0.0008 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：注册送 $0.10 试用，在这里最多 125 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-reddit-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-reddit-api) · [一条命令接进 AI](#让-ai-直接用一条命令接好)。最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 能用来做什么

| 想做的事 | 用哪个接口 | 价格 | 教程 |
|---|---|---|---|
| 按关键词搜帖子 | [`reddit.posts.search`](https://dataxapi.com/zh/apis/reddit/posts/search/?ref=gh-reddit-api) | $0.002 一次 |  |
| 读一个帖子下的评论 | [`reddit.posts.comments.list`](https://dataxapi.com/zh/apis/reddit/posts/comments/list/?ref=gh-reddit-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/reddit-thread-export) |
| 取一个社区的帖子，可按最高分排 | [`reddit.subreddits.posts.list`](https://dataxapi.com/zh/apis/reddit/subreddits/posts/list/?ref=gh-reddit-api) | $0.002 一次 |  |
| 在一个社区里搜 | [`reddit.subreddits.posts.search`](https://dataxapi.com/zh/apis/reddit/subreddits/posts/search/?ref=gh-reddit-api) | $0.0008 一次 |  |
| 看一个用户发过的帖子 | [`reddit.users.posts.list`](https://dataxapi.com/zh/apis/reddit/users/posts/list/?ref=gh-reddit-api) | $0.002 一次 |  |
| 看现在的趋势搜索词 | [`reddit.trends.list`](https://dataxapi.com/zh/apis/reddit/trends/list/?ref=gh-reddit-api) | $0.002 一次 |  |

## 让 AI 直接用：一条命令接好

WorkBuddy、Claude Code、Codex、Cursor 都能这样接。[先注册](https://dataxapi.com/zh/signin/?button=gh-reddit-api)（免费试用，不用绑卡），电脑装好 Node.js 20 以上，把要接的客户端打开过一次再退出，然后在终端运行：

```bash
npx -y dataxapi@latest connect
```

核对浏览器里的验证码，点同意就接好了，不用复制 Key。它先备份原来的配置，只加 DataXAPI 这一项；想撤销，末尾加 `--undo`。重开客户端，直接说：

> 看看 Reddit 上怎么评价 300 美元以下的升降桌，引用你用到的帖子

查接口和价格免费，可以让它先报价再取。别的客户端看[手动配置](#接进-aimcp)。

## 快速开始

1. [注册拿 Key](https://dataxapi.com/zh/signin/?button=gh-reddit-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
# Reddit 帖子搜索：$0.002 一次
curl -G "https://api.dataxapi.com/v1/reddit/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=saturn rings'
```

用 Python 是这样：

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.reddit.posts.search(query="saturn rings")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 'saturn rings'` |

## 真实返回长什么样

2026-12-25 真跑的一次 Reddit 帖子搜索（`reddit.posts.search`，`query=standing desk under $300`），返回 28 条，花了 $0.002。其中几条：

| 内容 | 发布 | 评论 |
|---|---|---:|
| Budget standing desk under $400 | 2026-11-01 | 9 |
| Looking for a budget standing desk. | 2026-05-09 | 23 |
| New to WFH — got a standing desk, but my dining chair is wrecking my bac… | 2026-12-17 | 8 |
| $2,000 budget and somehow I still can’t pick a standing desk. Which shou… | 2026-11-22 | 12 |
| Good standing desk for around $300 | 2025-05-07 | 6 |

每条带的字段：`id`、`url`、`type`、`title`、`text`、`published_at`、`author.id`、`author.username`、`metrics.comments`、`images`。

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 全部 13 个接口

| 类别 | 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|---|
| 内容 | [Reddit 帖子搜索](https://dataxapi.com/zh/apis/reddit/posts/search/?ref=gh-reddit-api) | 按搜索词取一页 Reddit 帖子，可按相关、最新或最高分排，可限定发布时间。 | $0.002 一次 | `reddit.posts.search` |
| 内容 | [Reddit 帖子评论](https://dataxapi.com/zh/apis/reddit/posts/comments/list/?ref=gh-reddit-api) | 按帖子编号或链接取一页 Reddit 评论：正文、评论者、得分、回复数、发布时间，含前几层回复。 | $0.002 一次 | `reddit.posts.comments.list` |
| 内容 | [Reddit 帖子详情](https://dataxapi.com/zh/apis/reddit/posts/get/?ref=gh-reddit-api) | 按帖子编号或链接取一条 Reddit 帖子：标题、正文、作者、所在社区、得分、评论数。 | $0.002 一次 | `reddit.posts.get` |
| 内容 | [Reddit 热门帖子](https://dataxapi.com/zh/apis/reddit/posts/trending/?ref=gh-reddit-api) | 取一页 Reddit 全站热门帖子（Popular）：标题、正文、作者、所在社区、得分、评论数。 | $0.002 一次 | `reddit.posts.trending` |
| 内容 | [Reddit 视频字幕](https://dataxapi.com/zh/apis/reddit/posts/transcript/get/?ref=gh-reddit-api) | 按帖子编号或链接取 Reddit 帖子里的视频说的话：平台为它自己托管的视频生成的字幕，全文和带时间的分段。 | $0.002 一次 | `reddit.posts.transcript.get` |
| 社区 | [Reddit 社区帖子](https://dataxapi.com/zh/apis/reddit/subreddits/posts/list/?ref=gh-reddit-api) | 按社区名取一页该 Reddit 社区的帖子，可按热门、最新或最高分排。最高分默认是最近一天里的，用 window 可改成最近一周、一个月、一年或历来最高。 | $0.002 一次 | `reddit.subreddits.posts.list` |
| 社区 | [Reddit 社区内搜索](https://dataxapi.com/zh/apis/reddit/subreddits/posts/search/?ref=gh-reddit-api) | 在一个 Reddit 社区里按搜索词找帖子，按相关度或最新排：标题、作者、得分、评论数、发布时间、链接。通常一页 7 条，可往后翻。 | $0.0008 一次 | `reddit.subreddits.posts.search` |
| 社区 | [Reddit 社区资料](https://dataxapi.com/zh/apis/reddit/subreddits/get/?ref=gh-reddit-api) | 按社区名取 Reddit 社区的资料：简介、成员数、最近一周的活跃用户数和发帖评论数、创建时间。 | $0.002 一次 | `reddit.subreddits.get` |
| 账号 | [Reddit 用户帖子](https://dataxapi.com/zh/apis/reddit/users/posts/list/?ref=gh-reddit-api) | 按用户名取一页该 Reddit 用户发布的帖子，从最新的开始。 | $0.002 一次 | `reddit.users.posts.list` |
| 账号 | [Reddit 用户资料](https://dataxapi.com/zh/apis/reddit/users/get/?ref=gh-reddit-api) | 按用户名取 Reddit 用户的公开资料：显示名、简介、注册时间、Karma、发帖数和评论数。 | $0.002 一次 | `reddit.users.get` |
| 账号 | [Reddit 用户活跃社区](https://dataxapi.com/zh/apis/reddit/users/subreddits/list/?ref=gh-reddit-api) | 按用户名取这个 Reddit 用户活跃的社区：社区名、成员数、图标，一次给全（录到过一次 215 个）。 | $0.002 一次 | `reddit.users.subreddits.list` |
| 账号 | [Reddit 用户评论](https://dataxapi.com/zh/apis/reddit/users/comments/list/?ref=gh-reddit-api) | 按用户名取一页这个 Reddit 用户发过的评论，按最新或最高分排：正文、发布时间、得分，和它所在帖子的编号。一页 100 条，可往后翻。 | $0.002 一次 | `reddit.users.comments.list` |
| 热榜和趋势 | [Reddit 趋势搜索词](https://dataxapi.com/zh/apis/reddit/trends/list/?ref=gh-reddit-api) | 取 Reddit 当天的趋势搜索词，按平台给出的先后排名次。 | $0.002 一次 | `reddit.trends.list` |

## 接进 AI（MCP）

一条命令接好的办法在[上面](#让-ai-直接用一条命令接好)。要自己配，先拿 Key。Claude Code：

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "dataxapi": {
      "url": "https://api.dataxapi.com/mcp",
      "headers": {
        "Authorization": "Bearer dx_..."
      }
    }
  }
}
```

接上以后直接用中文问，比如：看看 Reddit 上怎么评价 300 美元以下的升降桌，引用你用到的帖子。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

### Reddit 的帖子和评论怎么批量抓取：不写代码的做法、脚本和价格

先按社区或关键词拿到帖子，再用帖子编号翻它的评论。用 DataXAPI 做，1,000 条社区帖子约 $0.08，1,000 条评论约 $0.25，不用 Reddit 账号，也不用申请官方接口；可以让 AI 助手直接出表，也可以用下面的脚本。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/reddit-posts-comments-bulk/?ref=gh-reddit-api

### GummySearch 的 Reddit 产品已关停，Reddit 研究现在用什么

GummySearch 的 Reddit 产品已在 2025-11-30 关停，终身版用户的最后使用期限是 2026-11-30（据其官网，2026-12-02 核对）。要接着做，可以用 DataXAPI 读 Reddit 的公开帖子和评论，让你自己的 AI 来分析，一次 $0.002 起。DataXAPI 有十几个Reddit接口，一次 $0.0008 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/gummysearch-alternative-reddit/?ref=gh-reddit-api

### 怎么用 API 取一个 Reddit 社区历来或今年最高分的帖子？

1 次调用一页 25 条：reddit.subreddits.posts.list 传社区名、sort=popular，再用 window 选时间段：all 历来、365d 最近一年、30d、7d、24h（默认），$0.002 一页，每条带得分、赞成比例、评论数和链接。DataXAPI 有十几个Reddit接口，一次 $0.0008 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/reddit-top-posts-all-time/?ref=gh-reddit-api

### 要不要平台账号、Cookie 或扫码？

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

### 调用出错扣钱吗？

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

### 数据有多新？

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

### 怎么翻页？

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## 相关仓库

- [social-media-export](https://github.com/data-x-api/social-media-export)：按关键词批量导出 15 个平台的帖子和评论，存成 CSV、JSON，断了接着取
- [social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天盯同行账号和关键词，日报推到飞书、企业微信、钉钉
- 其他平台的接口：[抖音](https://github.com/data-x-api/douyin-api)、[小红书](https://github.com/data-x-api/xiaohongshu-api)、[公众号和微信](https://github.com/data-x-api/wechat-api)、[视频号](https://github.com/data-x-api/wechat-channels-api)、[微博](https://github.com/data-x-api/weibo-api)、[B站](https://github.com/data-x-api/bilibili-api)、[知乎](https://github.com/data-x-api/zhihu-api)、[快手](https://github.com/data-x-api/kuaishou-api)、[AI 回答](https://github.com/data-x-api/ai-answers-api)、[电商](https://github.com/data-x-api/ecommerce-data-api)、[TikTok](https://github.com/data-x-api/tiktok-api)、[X（推特）](https://github.com/data-x-api/x-twitter-api)、[YouTube](https://github.com/data-x-api/youtube-api)、[Instagram](https://github.com/data-x-api/instagram-api)、[广告库](https://github.com/data-x-api/ad-library-api)
- [全部教程和问答](https://github.com/data-x-api/dataxapi/tree/main/docs/zh)

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 9194569bbaff070c、价格版本 191；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-reddit-api) 为准。</sub>
