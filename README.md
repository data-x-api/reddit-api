# Reddit API without an OAuth app: search posts, read comment threads, subreddits, users and trends

English | [简体中文](README.zh-CN.md)

The Reddit API from DataXAPI searches Reddit posts by keyword and reads comment threads, subreddits, user profiles and what is popular or trending as JSON. There are 13 endpoints from $0.0008 a call, and you need no Reddit account or OAuth app. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-reddit-api) ($0.10 of free trial credit, up to 125 calls here, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-reddit-api) · [Prices](https://dataxapi.com/pricing/?ref=gh-reddit-api) · [Connect your AI in one command](#let-your-ai-use-it-one-command)

## What you can do

| Task | Endpoint | Price | Guide |
|---|---|---|---|
| Search posts by keyword | [`reddit.posts.search`](https://dataxapi.com/apis/reddit/posts/search/?ref=gh-reddit-api) | $0.002 a call |  |
| Read the comments of a thread | [`reddit.posts.comments.list`](https://dataxapi.com/apis/reddit/posts/comments/list/?ref=gh-reddit-api) | $0.002 a call | [Read](https://github.com/data-x-api/reddit-thread-export) |
| Posts of a subreddit, new, hot or top | [`reddit.subreddits.posts.list`](https://dataxapi.com/apis/reddit/subreddits/posts/list/?ref=gh-reddit-api) | $0.002 a call |  |
| Search inside a subreddit | [`reddit.subreddits.posts.search`](https://dataxapi.com/apis/reddit/subreddits/posts/search/?ref=gh-reddit-api) | $0.0008 a call |  |
| What a user posted | [`reddit.users.posts.list`](https://dataxapi.com/apis/reddit/users/posts/list/?ref=gh-reddit-api) | $0.002 a call |  |
| What is trending | [`reddit.trends.list`](https://dataxapi.com/apis/reddit/trends/list/?ref=gh-reddit-api) | $0.002 a call |  |

## Let your AI use it: one command

Works for Claude Code, Codex, Cursor and WorkBuddy. [Sign up](https://dataxapi.com/signin/?button=gh-reddit-api) (free trial, no card), install Node.js 20 or later, open the client once and quit it, then run:

```bash
npx -y dataxapi@latest connect
```

Check the code in your browser and approve. There is no key to copy. It backs up your config and adds only the DataXAPI entry; add `--undo` to remove it. Open the client again and ask:

> What do people on Reddit say about standing desks under $300? Quote the posts you use.

Looking up endpoints and prices is free, so you can have it quote first. For other clients, see [manual setup](#use-it-in-claude-cursor-or-chatgpt-mcp).

## No code: export free on the site

Open the page, paste a link and save the CSV. **No sign-up**, free, with a daily limit:

- [Reddit comment export](https://dataxapi.com/tools/reddit-comment-export/?ref=gh-reddit-api): the first 100

To export while you browse, use the [browser extension](https://dataxapi.com/tools/browser-extension/?ref=gh-reddit-api): one click saves comments, posts and search results to Excel, pay per use past the free part.

## Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-reddit-api), put it in `DATAXAPI_API_KEY`, then:

```bash
# Reddit post search: $0.002 a call
curl -G "https://api.dataxapi.com/v1/reddit/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=saturn rings'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.reddit.posts.search(query="saturn rings")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

Or run the script in `examples/`: Python 3.9 or later and nothing else. It tells you the cost first and makes the calls only when you add `--yes`.

| Script | What it does | Command |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | Takes a few pages and saves them as CSV | `cd examples && python3 quickstart.py 'saturn rings' --english` |

## What you get

A real call of 2026-12-25, `reddit.posts.search` with `query=standing desk under $300`: 28 items for $0.002. Some of them:

| Content | Published | Comments |
|---|---|---:|
| Budget standing desk under $400 | 2026-11-01 | 9 |
| Looking for a budget standing desk. | 2026-05-09 | 23 |
| New to WFH — got a standing desk, but my dining chair is wrecking my bac… | 2026-12-17 | 8 |
| $2,000 budget and somehow I still can’t pick a standing desk. Which shou… | 2026-11-22 | 12 |
| Good standing desk for around $300 | 2025-05-07 | 6 |

Fields of each item: `id`, `url`, `type`, `title`, `text`, `published_at`, `author.id`, `author.username`, `metrics.comments`, `images`.

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

## All 13 endpoints

| Group | Endpoint | What you get | Price | ID |
|---|---|---|---|---|
| Posts | [Reddit post search](https://dataxapi.com/apis/reddit/posts/search/?ref=gh-reddit-api) | Get a page of Reddit posts matching a search, by relevance, newest or top score, optionally within a period. | $0.002 a call | `reddit.posts.search` |
| Posts | [Reddit post comments](https://dataxapi.com/apis/reddit/posts/comments/list/?ref=gh-reddit-api) | Get a page of comments on a Reddit post by ID or link: text, commenter, score, reply count, time posted, with the first levels of replies. | $0.002 a call | `reddit.posts.comments.list` |
| Posts | [Reddit post detail](https://dataxapi.com/apis/reddit/posts/get/?ref=gh-reddit-api) | Get one Reddit post by ID or link: title, text, author, community, score, comment count. | $0.002 a call | `reddit.posts.get` |
| Posts | [Reddit popular posts](https://dataxapi.com/apis/reddit/posts/trending/?ref=gh-reddit-api) | Get a page of the posts on Reddit's Popular feed: title, text, author, community, score, comment count. | $0.002 a call | `reddit.posts.trending` |
| Posts | [Reddit video transcript](https://dataxapi.com/apis/reddit/posts/transcript/get/?ref=gh-reddit-api) | Get what is said in the video of a Reddit post by ID or link: the captions Reddit makes for a video it hosts, as the whole text and timed segments. | $0.002 a call | `reddit.posts.transcript.get` |
| Subreddits | [Reddit community posts](https://dataxapi.com/apis/reddit/subreddits/posts/list/?ref=gh-reddit-api) | Get a page of the posts of a Reddit community by its name, hot, newest or top score first. Top score is of the last day unless window asks for the last week, month or year, or all time. | $0.002 a call | `reddit.subreddits.posts.list` |
| Subreddits | [Reddit community search](https://dataxapi.com/apis/reddit/subreddits/posts/search/?ref=gh-reddit-api) | Search the posts of one Reddit community by keyword, by relevance or newest first: title, author, score, comment count, time posted, link. Usually 7 a page, with more pages behind a cursor. | $0.0008 a call | `reddit.subreddits.posts.search` |
| Subreddits | [Reddit community profile](https://dataxapi.com/apis/reddit/subreddits/get/?ref=gh-reddit-api) | Get a Reddit community by its name: description, members, users active and contributions made in the last week, when it was created. | $0.002 a call | `reddit.subreddits.get` |
| Accounts | [Reddit user posts](https://dataxapi.com/apis/reddit/users/posts/list/?ref=gh-reddit-api) | Get a page of the posts a Reddit user has made, newest first. | $0.002 a call | `reddit.users.posts.list` |
| Accounts | [Reddit user profile](https://dataxapi.com/apis/reddit/users/get/?ref=gh-reddit-api) | Get a Reddit user's public profile by username: display name, bio, when it was created, karma, post and comment counts. | $0.002 a call | `reddit.users.get` |
| Accounts | [Reddit user active communities](https://dataxapi.com/apis/reddit/users/subreddits/list/?ref=gh-reddit-api) | Get the communities a Reddit user is active in by username: each one's name, members and icon, all in one page (215 of them were recorded for one account). | $0.002 a call | `reddit.users.subreddits.list` |
| Accounts | [Reddit user comments](https://dataxapi.com/apis/reddit/users/comments/list/?ref=gh-reddit-api) | Get a page of the comments a Reddit user has made, by username, newest or top score first: text, time, score and the ID of the post each is under. 100 a page, with more pages behind a cursor. | $0.002 a call | `reddit.users.comments.list` |
| Trends and hot lists | [Reddit trending searches](https://dataxapi.com/apis/reddit/trends/list/?ref=gh-reddit-api) | Get the searches trending on Reddit today, ranked in the order the platform lists them. | $0.002 a call | `reddit.trends.list` |

## Use it in Claude, Cursor or ChatGPT (MCP)

The one-command way is [above](#let-your-ai-use-it-one-command). To set it up by hand, get a key first. Claude Code:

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

## Questions

### Do I need a Reddit account or app?

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

### How is this different from the official Reddit API?

Reddit's Data API takes a registered OAuth app, and [its terms](https://redditinc.com/policies/data-api-terms) ask for a separate agreement for commercial use, with no public price. DataXAPI needs one key, and a page of search results is $0.002.

### GummySearch for Reddit has closed: what to use for Reddit research now

GummySearch for Reddit closed on 2025-11-30, and its last lifetime-deal access ended on 2026-11-30 (its site, checked 2026-12-02). To go on, you can read Reddit's public posts and comments with DataXAPI and have your own AI do the analysis, from $0.002 a call. DataXAPI reads Reddit with 10+ endpoints, from $0.0008 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/gummysearch-alternative-reddit/?ref=gh-reddit-api

### How to get a subreddit's top posts of all time or this year via API

1 call, 25 posts a page: reddit.subreddits.posts.list with the subreddit, sort=popular and a window: all, 365d, 30d, 7d or 24h (the default), at $0.002 a page, each post with its score, upvote ratio, comments and link. DataXAPI reads Reddit with 10+ endpoints, from $0.0008 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/reddit-top-posts-all-time/?ref=gh-reddit-api

### Social media data APIs for X, TikTok, Instagram, YouTube and Reddit: price per 1,000 posts across services

1,000 posts or videos from each of the five platforms come to $0.05 (a YouTube search) up to $0.168 (an Instagram account's posts) with DataXAPI, on one key, paid by the call with no subscription. Four examples on Apify’s free plan cost $1.15 to $4.00 per 1,000, Bright Data $1.5. The platforms' own APIs: X charges $5 per 1,000; YouTube is free within a daily quota; TikTok's, Instagram's and Reddit's take a review or are closed to commercial use (each read on its own pages on 2026-12-27). The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/social-media-data-api-price-per-1000-posts/?ref=gh-reddit-api

### Am I charged when a call fails?

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

### How do I get the next page?

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

## Related repositories

- [social-media-export](https://github.com/data-x-api/social-media-export): export posts and comments from 15 platforms by keyword to CSV and JSON
- [social-media-monitor](https://github.com/data-x-api/social-media-monitor): watch accounts and keywords every day, reports to Slack or Discord
- Other platforms: [Douyin](https://github.com/data-x-api/douyin-api), [Xiaohongshu (RedNote)](https://github.com/data-x-api/xiaohongshu-api), [WeChat](https://github.com/data-x-api/wechat-api), [WeChat Channels](https://github.com/data-x-api/wechat-channels-api), [Weibo](https://github.com/data-x-api/weibo-api), [Bilibili](https://github.com/data-x-api/bilibili-api), [Zhihu](https://github.com/data-x-api/zhihu-api), [Kuaishou](https://github.com/data-x-api/kuaishou-api), [AI answers](https://github.com/data-x-api/ai-answers-api), [E-commerce](https://github.com/data-x-api/ecommerce-data-api), [TikTok](https://github.com/data-x-api/tiktok-api), [X (Twitter)](https://github.com/data-x-api/x-twitter-api), [YouTube](https://github.com/data-x-api/youtube-api), [Instagram](https://github.com/data-x-api/instagram-api), [Ad libraries](https://github.com/data-x-api/ad-library-api)
- [Guides and every endpoint's page](https://github.com/data-x-api/dataxapi)

## License

MIT

<sub>Endpoints and prices from the DataXAPI catalog d47997e3f68b38b0, price book 197; [dataxapi.com/apis](https://dataxapi.com/apis/?ref=gh-reddit-api) has the current ones.</sub>
