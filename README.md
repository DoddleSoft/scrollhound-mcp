<p align="center">
  <img src="assets/logo.png" width="96" height="96" alt="Scrollhound">
</p>

<h1 align="center">Scrollhound</h1>

<p align="center">
  Social listening for one-person businesses. Ask Claude or ChatGPT what buyers want,
  why they switch and how they describe competitors. Check each quote at its source.
</p>

<p align="center">
  <a href="https://scrollhound.com">Website</a> ·
  <a href="https://scrollhound.com/docs/">Docs</a> ·
  <a href="https://scrollhound.com/recipes/">Recipes</a> ·
  <a href="https://scrollhound.com/pricing/">Pricing</a>
</p>

---

## Gemini CLI extension

[Scrollhound Audience Research](https://github.com/DoddleSoft/scrollhound-mcp/releases/latest) is the limited edition for Gemini CLI. Search YouTube comments, find public GitHub issues and browse Hacker News stories. Each result links to the original.

```sh
gemini extensions install https://github.com/DoddleSoft/scrollhound-mcp
```

Restart Gemini CLI and run `/mcp auth scrollhound` if prompted. Look for **Scrollhound Audience Research** on the consent screen. Start with “List five recent Ask HN stories with discussion links.” This check uses no Scrollhound credits. A nonempty page of comments or issues normally takes one credit.

This extension uses `https://api.scrollhound.com/audience` and cannot post, save, track or trigger a top-up. The full connector, skills and wider source coverage described below are separate. Choose just one connection named Scrollhound.

## Start with a customer question

> Why do people switch away from my competitor? Show me the reasons that come up more than once, with links to the original comments.

Use `search_mentions` to find conversations and `get_post` to check the full context. For community
rules and recurring topics, use `get_community`. Use `compare_topics` to compare brands. Choose
sources such as Reddit or YouTube when the question calls for them. To check whether buyers actually switched, ask for first-hand accounts on X with `search_mentions` and `platforms: ["x"]`. Check each linked post before counting it as a switch.

The full connector covers 17 platforms, including [X](https://scrollhound.com/platforms/x/), plus four public ad libraries. You can search up to six sources per
`search_mentions` call. Coverage varies by source. For example, use a public Facebook group link with
`get_community` to see its posts.
The Claude plugin includes the hosted connector and research skills. The skills use the connector directly.
Scrollhound never posts, likes, follows or contacts anyone. Daily monitoring starts only on request.

## What it reads

| Platform | What your AI gets |
| --- | --- |
| Reddit | Subreddits with their rules, posting requirements and wikis, top and new posts, post and comment search, subreddit search, and posts with their comment trees |
| X (Twitter) | Search public posts, check profiles and timelines, and open threads, replies and quotes |
| YouTube | Videos with full transcripts, comments, channel uploads, Shorts, trending Shorts and search |
| TikTok | Videos with transcripts, comments, a creator's videos, trending videos, sounds, hashtags, search and the ad library |
| Instagram | Posts and Reels with transcripts, comments, a creator's posts, Reels and tagged posts, trending Reels, sounds, hashtags and search |
| LinkedIn | Posts, profiles, company pages, post search and the Ad Library |
| Threads | Posts, profiles and search |
| Bluesky | Posts, profiles and search |
| Facebook | Public pages and groups: posts, reels, comments and transcripts, plus the Meta ad library |
| Pinterest | Pins, boards and search |
| Google | The Google ad library |
| Hacker News | Stories, comment trees and search |
| TikTok Shop | Products, and what customers wrote in their reviews |
| GitHub, Lemmy and Rumble | Issues, posts and videos with their comments, and search |
| Mastodon and Telegram | Posts with a hashtag, and public channels |
| The rest of the web | Google results for news, blogs, forums and review sites: a title, a link and a short description |

Accounts can also be found by name on Instagram and TikTok.

Every item comes back with its link, so answers can be checked and cited. Scrollhound only reads:
it never posts, likes, follows or messages anyone, and it never asks for your social media
passwords.

## Connect it

One link works everywhere:

```text
https://api.scrollhound.com/mcp
```

Sign in with Google or an email code. Ask your assistant to use `get_usage` to confirm the
connection without spending credits. A new account starts with 50 free credits that never expire.
No card required.

| App | How |
| --- | --- |
| Claude (web, desktop, Cowork) | Open Connectors, add a custom connector and paste the server URL. [Steps](https://scrollhound.com/docs/mcp/claude-ai/) |
| ChatGPT | Add a custom MCP server, paste the URL and choose OAuth. [Steps](https://scrollhound.com/docs/mcp/chatgpt/) |
| Claude Code | `claude mcp add --transport http scrollhound https://api.scrollhound.com/mcp`, or install the plugin below |
| Cursor, VS Code, Codex, Gemini CLI | [Setup guides](https://scrollhound.com/docs/) |
| Grok, Perplexity, Le Chat, Muse, Manus, n8n | [Setup guides](https://scrollhound.com/docs/mcp/agent-apps/) |
| OpenClaw, Cline, Zed, Warp, goose and other agents | [Setup guides](https://scrollhound.com/docs/mcp/agent-harnesses/) |

## Claude plugin

The plugin adds the connector and the research skills to Claude Code and Cowork in one step:

```bash
claude plugin marketplace add DoddleSoft/scrollhound-mcp
claude plugin install scrollhound@scrollhound
```

To get new versions by themselves, run `/plugin`, open **Marketplaces**, choose Scrollhound and turn on
auto-update. Or update by hand with `claude plugin update scrollhound@scrollhound`. From version 1.4.0 the CLI
[keeps itself up to date](https://scrollhound.com/docs/getting-started/install/#updating).

## Research skills

Skills teach your AI how to do a research job well: which sources to read, how much, and how to
present the result with quotes and links. The skills in this repository use the Scrollhound connector.
The separate [CLI package](https://www.npmjs.com/package/scrollhound) includes terminal instructions.

| Skill | What it does |
| --- | --- |
| [Find people asking for what you sell](skills/scrollhound-find-customers/SKILL.md) | People who want a product like yours or are leaving a competitor, with links |
| [Voice of customer](skills/scrollhound-voice-of-customer/SKILL.md) | Pains and wants from Reddit comments and threads, as a table of pain, exact quote and link |
| [Brand mentions digest](skills/scrollhound-brand-mentions/SKILL.md) | What people said about a brand this week: complaints, praise, questions |
| [Halo strategy](skills/scrollhound-halo-strategy/SKILL.md) | A market's pains, fears and desires in its own words, from Reddit, YouTube and TikTok comments |
| [Mine the comments](skills/scrollhound-comment-mining/SKILL.md) | Questions, objections and reusable phrases from a comment section |
| [Competitor ads](skills/scrollhound-competitor-ads/SKILL.md) | A company's Meta, TikTok, Google and LinkedIn ads, by offer and call to action |
| [Ad swipe file](skills/scrollhound-ad-swipe-file/SKILL.md) | Competitors' longest-running ads across the four ad libraries, the proven ones first |
| [Monthly messages review](skills/scrollhound-messages-review/SKILL.md) | This month's objections, questions and trending angles, and what competitors' ads say now |
| [Awareness map](skills/scrollhound-awareness-map/SKILL.md) | Competitors' ads sorted by stage of awareness: which stage is crowded and which is open |
| [Check a subreddit before you post](skills/scrollhound-subreddit-check/SKILL.md) | The rules, posting requirements and wiki, what gets traction, and a check of your draft |
| [Weekly niche brief](skills/scrollhound-weekly-brief/SKILL.md) | The week in a niche across Reddit and YouTube, with sources |
| [LinkedIn teardown](skills/scrollhound-linkedin-teardown/SKILL.md) | Which posts land for a company or creator, and the ads a company runs |
| [Creator shortlist](skills/scrollhound-creator-shortlist/SKILL.md) | Creators in a niche compared on followers, recent views and fit |
| [Competitor channel teardown](skills/scrollhound-competitor-teardown/SKILL.md) | What a YouTube channel's breakout videos have in common |
| [Trending in my niche](skills/scrollhound-trending-in-my-niche/SKILL.md) | What's trending on TikTok, Reels and Shorts in a niche, with the hooks |
| [Short-form video teardown](skills/scrollhound-short-form-teardown/SKILL.md) | Hooks, structure and length of a creator's best TikToks or Reels |
| [Hook research](skills/scrollhound-hook-research/SKILL.md) | A creator's best opening lines on YouTube, by hook type |
| [Outlier hunt](skills/scrollhound-outlier-hunt/SKILL.md) | The videos that beat their own channel's median, how they open, and what they share |

**Install them**

- **Claude Code and Cowork:** install the plugin above.
- **Claude (web and desktop):** zip a skill's folder and upload it in Claude's skills settings,
  with the Scrollhound connector added.
- **Terminal agents:** `npm i -g scrollhound`, then `scrollhound skill install` (add `--openclaw` for
  OpenClaw).

## Pricing

50 free credits that never expire, no card. For subscribers and eligible older accounts, 500 credits cost $10. Plans start
at $29 a month for 750 credits and 5 names checked every day. Prices include any tax. See [scrollhound.com/pricing](https://scrollhound.com/pricing/).

## Privacy and support

- Privacy notice: [scrollhound.com/privacy](https://scrollhound.com/privacy/)
- Terms: [scrollhound.com/terms](https://scrollhound.com/terms/)
- Support: [hello@scrollhound.com](mailto:hello@scrollhound.com)

## License

The files in this repository (skills, manifests and docs) are under the [MIT License](LICENSE).
The Scrollhound service is provided under its [terms of service](https://scrollhound.com/terms/).
Scrollhound is a product of Doddle Software Limited.
