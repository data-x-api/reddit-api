# Reddit 数据接口（Reddit API）：帖子搜索、评论、社区、用户、热门

**Reddit API · Reddit search · Reddit comments · subreddit posts**

这个仓库是 [DataXAPI](https://dataxapi.com/zh/?ref=gh-reddit-api) 的Reddit接口说明和能直接跑的脚本：13 个接口，一把 Key，按次付费，$0.0008 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：试用最多 333 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-reddit-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-reddit-api) · [接进 AI（MCP）](#接进-aimcp) · [English](#english)

最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 全部 13 个接口

### 内容

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [Reddit 帖子评论](https://dataxapi.com/zh/apis/reddit/posts/comments/list/?ref=gh-reddit-api) | 按帖子编号或链接取一页 Reddit 评论：正文、评论者、得分、回复数、发布时间，含前几层回复。 | $0.002 一次 | `reddit.posts.comments.list` |
| [Reddit 帖子详情](https://dataxapi.com/zh/apis/reddit/posts/get/?ref=gh-reddit-api) | 按帖子编号或链接取一条 Reddit 帖子：标题、正文、作者、所在社区、得分、评论数。 | $0.002 一次 | `reddit.posts.get` |
| [Reddit 帖子搜索](https://dataxapi.com/zh/apis/reddit/posts/search/?ref=gh-reddit-api) | 按搜索词取一页 Reddit 帖子，可按相关、最新或最高分排，可限定发布时间。 | $0.002 一次 | `reddit.posts.search` |
| [Reddit 热门帖子](https://dataxapi.com/zh/apis/reddit/posts/trending/?ref=gh-reddit-api) | 取一页 Reddit 全站热门帖子（Popular）：标题、正文、作者、所在社区、得分、评论数。 | $0.002 一次 | `reddit.posts.trending` |
| [Reddit 视频字幕](https://dataxapi.com/zh/apis/reddit/posts/transcript/get/?ref=gh-reddit-api) | 按帖子编号或链接取 Reddit 帖子里的视频说的话：平台为它自己托管的视频生成的字幕，全文和带时间的分段。 | $0.002 一次 | `reddit.posts.transcript.get` |

### 社区

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [Reddit 社区帖子](https://dataxapi.com/zh/apis/reddit/subreddits/posts/list/?ref=gh-reddit-api) | 按社区名取一页该 Reddit 社区的帖子，可按热门、最新或最高分排。最高分默认是最近一天里的，用 window 可改成最近一周、一个月、一年或历来最高。 | $0.002 一次 | `reddit.subreddits.posts.list` |
| [Reddit 社区资料](https://dataxapi.com/zh/apis/reddit/subreddits/get/?ref=gh-reddit-api) | 按社区名取 Reddit 社区的资料：简介、成员数、最近一周的活跃用户数和发帖评论数、创建时间。 | $0.002 一次 | `reddit.subreddits.get` |
| [Reddit 社区内搜索](https://dataxapi.com/zh/apis/reddit/subreddits/posts/search/?ref=gh-reddit-api) | 在一个 Reddit 社区里按搜索词找帖子，按相关度或最新排：标题、作者、得分、评论数、发布时间、链接。通常一页 7 条，可往后翻。 | $0.0008 一次 | `reddit.subreddits.posts.search` |

### 热榜和趋势

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [Reddit 趋势搜索词](https://dataxapi.com/zh/apis/reddit/trends/list/?ref=gh-reddit-api) | 取 Reddit 当天的趋势搜索词，按平台给出的先后排名次。 | $0.002 一次 | `reddit.trends.list` |

### 账号

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [Reddit 用户资料](https://dataxapi.com/zh/apis/reddit/users/get/?ref=gh-reddit-api) | 按用户名取 Reddit 用户的公开资料：显示名、简介、注册时间、Karma、发帖数和评论数。 | $0.002 一次 | `reddit.users.get` |
| [Reddit 用户帖子](https://dataxapi.com/zh/apis/reddit/users/posts/list/?ref=gh-reddit-api) | 按用户名取一页该 Reddit 用户发布的帖子，从最新的开始。 | $0.002 一次 | `reddit.users.posts.list` |
| [Reddit 用户活跃社区](https://dataxapi.com/zh/apis/reddit/users/subreddits/list/?ref=gh-reddit-api) | 按用户名取这个 Reddit 用户活跃的社区：社区名、成员数、图标，一次给全（录到过一次 215 个）。 | $0.002 一次 | `reddit.users.subreddits.list` |
| [Reddit 用户评论](https://dataxapi.com/zh/apis/reddit/users/comments/list/?ref=gh-reddit-api) | 按用户名取一页这个 Reddit 用户发过的评论，按最新或最高分排：正文、发布时间、得分，和它所在帖子的编号。一页 100 条，可往后翻。 | $0.002 一次 | `reddit.users.comments.list` |

## 真实返回长什么样

**Reddit 帖子搜索**（`reddit.posts.search`，参数 `{"query":"saturn rings"}`），录下的真实返回，个人信息换成了 …：

```json
{
  "data": {
    "items": [
      {
        "id": "…",
        "url": "https://example.com/…",
        "type": "image",
        "title": "…",
        "text": null,
        "lang": "en",
        "published_at": "2024-11-22T01:25:15.633Z",
        "author": {
          "id": "…",
          "username": "…",
          "avatar_url": "https://example.com/…"
        },
        "metrics": {
          "comments": 213
        },
        "images": [
          "https://example.com/…"
        ],
        "is_pinned": false
      }
    ]
  },
  "page": {
    "next_cursor": "example-cursor-1",
    "cursor_expires_at": "2026-10-12T19:43:12.000Z",
    "has_more": true,
    "returned": 7
  }
}
```

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 快速开始

1. [拿一把 Key](https://dataxapi.com/zh/signin/?button=gh-reddit-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
curl -G "https://api.dataxapi.com/v1/reddit/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=saturn rings'
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 'saturn rings'` |

## 接进 AI（MCP）

Claude Code：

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

接上以后直接用中文问，比如“帮我看看这个关键词最近一个月在抖音上的热度”。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

**要不要平台账号、Cookie 或扫码？**

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

**调用出错扣钱吗？**

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

**数据有多新？**

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

**怎么翻页？**

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## English

The Reddit API from DataXAPI searches Reddit posts by keyword and reads comment threads, subreddits, user profiles and what is popular or trending as JSON. There are 13 endpoints from $0.0008 a call, and you need no Reddit account or OAuth app. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-reddit-api) (free trial of up to 333 calls, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-reddit-api) · [Prices](https://dataxapi.com/prices.json?ref=gh-reddit-api)

### All 13 endpoints

#### Posts

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Reddit post comments](https://dataxapi.com/apis/reddit/posts/comments/list/?ref=gh-reddit-api) | Get a page of comments on a Reddit post by ID or link: text, commenter, score, reply count, time posted, with the first levels of replies. | $0.002 a call | `reddit.posts.comments.list` |
| [Reddit post detail](https://dataxapi.com/apis/reddit/posts/get/?ref=gh-reddit-api) | Get one Reddit post by ID or link: title, text, author, community, score, comment count. | $0.002 a call | `reddit.posts.get` |
| [Reddit post search](https://dataxapi.com/apis/reddit/posts/search/?ref=gh-reddit-api) | Get a page of Reddit posts matching a search, by relevance, newest or top score, optionally within a period. | $0.002 a call | `reddit.posts.search` |
| [Reddit popular posts](https://dataxapi.com/apis/reddit/posts/trending/?ref=gh-reddit-api) | Get a page of the posts on Reddit's Popular feed: title, text, author, community, score, comment count. | $0.002 a call | `reddit.posts.trending` |
| [Reddit video transcript](https://dataxapi.com/apis/reddit/posts/transcript/get/?ref=gh-reddit-api) | Get what is said in the video of a Reddit post by ID or link: the captions Reddit makes for a video it hosts, as the whole text and timed segments. | $0.002 a call | `reddit.posts.transcript.get` |

#### Subreddits

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Reddit community posts](https://dataxapi.com/apis/reddit/subreddits/posts/list/?ref=gh-reddit-api) | Get a page of the posts of a Reddit community by its name, hot, newest or top score first. Top score is of the last day unless window asks for the last week, month or year, or all time. | $0.002 a call | `reddit.subreddits.posts.list` |
| [Reddit community profile](https://dataxapi.com/apis/reddit/subreddits/get/?ref=gh-reddit-api) | Get a Reddit community by its name: description, members, users active and contributions made in the last week, when it was created. | $0.002 a call | `reddit.subreddits.get` |
| [Reddit community search](https://dataxapi.com/apis/reddit/subreddits/posts/search/?ref=gh-reddit-api) | Search the posts of one Reddit community by keyword, by relevance or newest first: title, author, score, comment count, time posted, link. Usually 7 a page, with more pages behind a cursor. | $0.0008 a call | `reddit.subreddits.posts.search` |

#### Accounts

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Reddit user profile](https://dataxapi.com/apis/reddit/users/get/?ref=gh-reddit-api) | Get a Reddit user's public profile by username: display name, bio, when it was created, karma, post and comment counts. | $0.002 a call | `reddit.users.get` |
| [Reddit user posts](https://dataxapi.com/apis/reddit/users/posts/list/?ref=gh-reddit-api) | Get a page of the posts a Reddit user has made, newest first. | $0.002 a call | `reddit.users.posts.list` |
| [Reddit user active communities](https://dataxapi.com/apis/reddit/users/subreddits/list/?ref=gh-reddit-api) | Get the communities a Reddit user is active in by username: each one's name, members and icon, all in one page (215 of them were recorded for one account). | $0.002 a call | `reddit.users.subreddits.list` |
| [Reddit user comments](https://dataxapi.com/apis/reddit/users/comments/list/?ref=gh-reddit-api) | Get a page of the comments a Reddit user has made, by username, newest or top score first: text, time, score and the ID of the post each is under. 100 a page, with more pages behind a cursor. | $0.002 a call | `reddit.users.comments.list` |

#### Trends and hot lists

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Reddit trending searches](https://dataxapi.com/apis/reddit/trends/list/?ref=gh-reddit-api) | Get the searches trending on Reddit today, ranked in the order the platform lists them. | $0.002 a call | `reddit.trends.list` |

### Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-reddit-api), then:

```bash
export DATAXAPI_API_KEY=dx_...
curl -G "https://api.dataxapi.com/v1/reddit/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=saturn rings'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # reads DATAXAPI_API_KEY
result = dx.reddit.posts.search(query="saturn rings")
print(result["data"])
```

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

### Use it in Claude, Cursor or ChatGPT (MCP)

Claude Code:

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor, in `~/.cursor/mcp.json`:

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

ChatGPT and Claude on the web or desktop: add a custom connector with the address `https://api.dataxapi.com/mcp` and sign in to DataXAPI when asked. No key to paste.

Then ask in plain words, for example: "What do people on Reddit say about standing desks under $300? Quote the posts you use." Your AI can look up endpoints and prices free before it spends anything.

### Questions

**Do I need a Reddit account or app?**

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

**Am I charged when a call fails?**

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

**How do I get the next page?**

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

**How is this different from the official Reddit API?**

Reddit's Data API takes a registered OAuth app, and [its terms](https://redditinc.com/policies/data-api-terms) ask for a separate agreement for commercial use, with no public price. DataXAPI needs one key, and a page of search results is $0.002.

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 f0fd0221c62c6da0、价格版本 149；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-reddit-api) 为准。</sub>
