<p align="center">
  <img src="assets/logo.png" width="96" height="96" alt="Scrollhound">
</p>

<h1 align="center">Scrollhound</h1>

<p align="center">
  Social listening for your AI agent. Claude, ChatGPT and other AI tools read Reddit, X, YouTube, TikTok,
  Instagram, LinkedIn, Threads, Bluesky, Facebook, Pinterest, Hacker News and more in full, and quote what
  they read with a link on every quote.
</p>

<p align="center">
  <a href="https://scrollhound.com">Website</a> ·
  <a href="https://scrollhound.com/docs/">Docs</a> ·
  <a href="https://scrollhound.com/recipes/">Recipes</a> ·
  <a href="https://scrollhound.com/pricing/">Pricing</a>
</p>

---

**Who it's for.** If you make, sell and market something yourself (an app, a shop, a course or a service), Scrollhound is social listening for your AI agent: it reads the comments, transcripts and ad libraries on 17 platforms in Claude, ChatGPT and other agents, and quotes every source with a link. Unlike listening dashboards and browser agents, it works inside the chat you already use, reads the whole thread, and never posts.

This repository holds what you need to add Scrollhound to an AI app: the connector details, the
Claude plugin and the research skills. Scrollhound itself is a hosted service; there is no server
code to run here.

## What it reads

| Platform | What your AI gets |
| --- | --- |
| Reddit | Subreddits with their rules, posting requirements and wikis, top and new posts, post and comment search, subreddit search, and posts with their comment trees |
| X | Posts, threads, replies, quotes, Articles, a creator's posts, mentions of an account, search and trends |
| YouTube | Videos with full transcripts, comments, channel uploads, Shorts and Posts tabs, trending Shorts and search |
| TikTok | Videos with transcripts, comments, a creator's videos, followers by country, trending videos, sounds, hashtags, search and the ad library |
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

Accounts can also be found by name on Instagram, TikTok and X.

Every item comes back with its link, so answers can be checked and cited. Scrollhound only reads:
it never posts, likes, follows or messages anyone, and it never asks for your social media
passwords.

## Connect it

One link works everywhere:

```text
https://api.scrollhound.com/mcp
```

Sign in with your email and a one-time code when your app asks. A new account starts with 50
free credits that never expire, no card needed.

| App | How |
| --- | --- |
| Claude (web, desktop, Cowork) | Customize → Connectors → + Add → Add custom connector, paste the link. [Steps](https://scrollhound.com/docs/mcp/claude-ai/) |
| ChatGPT | Plugins → + → Add custom MCP server, paste the link, choose OAuth. [Steps](https://scrollhound.com/docs/mcp/chatgpt/) |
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
present the result with quotes and links. They work with the connector or with the
[`scrollhound` CLI](https://www.npmjs.com/package/scrollhound).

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
| [Weekly niche brief](skills/scrollhound-weekly-brief/SKILL.md) | The week in a niche across Reddit, X and YouTube, with sources |
| [LinkedIn teardown](skills/scrollhound-linkedin-teardown/SKILL.md) | Which posts land for a company or creator, and the ads a company runs |
| [Creator shortlist](skills/scrollhound-creator-shortlist/SKILL.md) | Creators in a niche compared on followers, recent views and fit |
| [Competitor channel teardown](skills/scrollhound-competitor-teardown/SKILL.md) | What a YouTube channel's breakout videos have in common |
| [Trending in my niche](skills/scrollhound-trending-in-my-niche/SKILL.md) | What's trending on TikTok, Reels and Shorts in a niche, with the hooks |
| [Short-form video teardown](skills/scrollhound-short-form-teardown/SKILL.md) | Hooks, structure and length of a creator's best TikToks or Reels |
| [Hook research](skills/scrollhound-hook-research/SKILL.md) | A creator's best opening lines on X or YouTube, by hook type |
| [Outlier hunt](skills/scrollhound-outlier-hunt/SKILL.md) | The videos that beat their own channel's median, how they open, and what they share |

**Install them**

- **Claude Code and Cowork:** install the plugin above.
- **Claude (web and desktop):** zip a skill's folder and upload it in Claude's skills settings,
  with the Scrollhound connector added.
- **Terminal agents:** `npm i -g scrollhound`, then `scrollhound skill install` (add `--openclaw` for
  OpenClaw).

## Pricing

50 free credits that never expire, no card. After that, 500 credits cost $10, paid once, or a plan starts
at $29 a month for 750 credits and 5 names checked every day. Prices include any tax. See [scrollhound.com/pricing](https://scrollhound.com/pricing/).

## Privacy and support

- Privacy notice: [scrollhound.com/privacy](https://scrollhound.com/privacy/)
- Terms: [scrollhound.com/terms](https://scrollhound.com/terms/)
- Support: [hello@scrollhound.com](mailto:hello@scrollhound.com)

## License

The files in this repository (skills, manifests and docs) are under the [MIT License](LICENSE).
The Scrollhound service is provided under its [terms of service](https://scrollhound.com/terms/).
Scrollhound is a product of Doddle Software Limited.
