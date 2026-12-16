---
name: scrollhound-find-customers
description: "Find people asking for what the user sells: recent public posts and comments on Reddit, X, Threads, LinkedIn and Hacker News from people who want a product like theirs, ask for a recommendation or are leaving a competitor, with the exact words and a link to each. Use when the user wants to find customers, leads, first users or buyers, asks who is looking for something like their product, or where to join a conversation. Uses Scrollhound."
metadata:
  scrollhound-version: "1.6.0"
---

# Find people asking for what you sell

Finds recent public posts where someone asks for something like the user's product, or says why
they're leaving a competitor, so the user can answer the ones where they can really help.

Use the **Scrollhound connector** tools when they're available (Claude, ChatGPT, Cursor and
other AI apps), or the **`scrollhound` CLI** in a terminal. Each step names both.

## What you need

- **What they sell and the problem it solves**, in a customer's words ("get paid on time", not
  "invoicing platform"). Ask if it isn't clear.
- **One to three competitors**, or what people use now (a spreadsheet counts).

## Steps

1. **Write 3 searches** the way people ask: the problem ("how do you chase late invoices"), a
   request ("looking for an invoicing app") and a switch ("alternative to <competitor>").
2. **Search Reddit comments and posts** from the past month.
   - Connector: `search_mentions` with `q`, `platforms: ["reddit"]`, `in: "comments"`,
     `within: "month"`, then without `in`
   - CLI: `scrollhound reddit search "<search>" --in comments --time month`, then without `--in`
3. **Search X**, newest first. Add `-filter:links` when the results are mostly ads.
   - Connector: `search_mentions` with `q`, `platforms: ["x"]`, `within: "month"`, `sort: "new"`
   - CLI: `scrollhound x search "<search>" --since 30d --sort latest`
4. **Search where else these people are**: Threads for consumers and creators, LinkedIn for
   business buyers, Hacker News (free) for people in tech. Pick one or two.
   - Connector: `search_mentions` with `platforms` set to `["threads"]`, `["linkedin"]` or
     `["hackernews"]`
   - CLI: `scrollhound threads search`, `scrollhound linkedin search`, `scrollhound hn search`
5. **Open the best 3 to 5** to see whether the question is still open and what was suggested.
   - Connector: `get_post` with `url` and `comments: 50` · CLI: `scrollhound reddit post <url> --comments 50`
6. **Keep the real ones.** Leave out sellers, ads, old posts, questions already answered, and
   people whose need the product doesn't meet.

## What to deliver

A table, strongest first:

| What they asked, in their words | Where and when | Why it fits | Link |
| --- | --- | --- | --- |

Then: what people suggest instead and what's wrong with it, the searches that found the most, and
the communities worth watching. If few people are asking, say so plainly: that is a finding too.

If the user wants to reply, check the subreddit's rules first (`get_community` · CLI
`scrollhound reddit sub <name>`), then draft an answer that helps on its own and says it's their
product. One reply per conversation, written for that person, never a pasted message.

## Rules

- **Public posts only.** Link to the post. Don't look for emails or contact details, or build a
  profile of a person.
- **Quote, don't paraphrase.** Use people's exact words in quotation marks, and put the link after
  every quote so the user can open the source.
- **Say what you read.** End with how many posts, comments, videos or transcripts you actually
  read, and the date range. If a thread was cut off (`shown N of M comments`), say so.
- **Never invent.** No made-up quotes, numbers or trends. If what you read doesn't support a
  point, say that instead.
- **Stay in scope.** Every request counts against the user's Scrollhound credits. Stick to the amounts in these
  steps unless the user asks for more, and re-use what you already read in this conversation.
- **Read only.** Scrollhound never posts, likes, follows or messages anyone. If the user wants to
  reply or post, write the draft for them to publish themselves.

## Example request

> I sell a meal planning app for families. Find people asking for something like it this month.
