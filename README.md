# Sendhour for Hermes Agent and OpenClaw

Schedule and draft social media posts on TikTok, YouTube, Instagram, Threads, Bluesky, X and LinkedIn from your agent. Find public posts going viral in your niche, make photo slideshows, and read how your posts did.

This package is configuration only: `plugin.json`, `mcp.json` and one skill. It adds Sendhour's hosted MCP server, `https://sendhour.com/mcp` (Streamable HTTP), to your agent. There is no local code.

## Install

Hermes Agent:

```bash
hermes plugins install sendhour
hermes mcp login sendhour
```

OpenClaw:

```bash
openclaw mcp add sendhour --url https://sendhour.com/mcp --transport streamable-http --auth oauth
openclaw mcp login sendhour
```

Sign-in opens Sendhour in your browser (OAuth with PKCE and dynamic client registration). You pick what the agent may do:

- **Read only**: accounts, analytics, viral search and drafts are read, nothing is changed.
- **Drafts only**: the agent makes drafts and slideshows; nothing publishes until you approve it in Sendhour.
- **Full posting**: the agent can also schedule posts.

Your agent stores and refreshes the token. No API key or secret goes into your config.

## What it can do

- List your connected TikTok, YouTube, Instagram, Threads, Bluesky, X and LinkedIn accounts.
- `search_viral`: public TikTok posts and YouTube Shorts getting far more views than their account usually does in your niche, with notes on why the top ones worked.
- Make a photo slideshow from your words, a topic or your own photos, then edit one slide at a time.
- Write a draft you check in Sendhour, or schedule a post for a time you pick; change or cancel it before it publishes.
- Show how your accounts and posts did over the last 7, 30 or 90 days.
- List festivals and important days coming up in your countries, to plan posts around them.

Every tool, with whether it reads, writes or is a sensitive write, is listed in [TOOLS.md](TOOLS.md).

## Example prompts

- "Show me my connected social accounts in Sendhour."
- "What is going viral in my niche on TikTok this week?"
- "Make a five-slide slideshow about morning routines and save it as a draft for my TikTok."
- "How did my posts do over the last 30 days?"

## Disclosure

- Hosted-only connector. Every tool call goes to `sendhour.com`.
- Tools can publish posts to your social accounts (with full posting), change scheduled posts, and change your Sendhour workspace (apps, account groups, notes). The package marks the server `untrusted` for Hermes, so it asks before each tool call.
- Sign-in uses OAuth; your agent stores and refreshes the token. This package stores no credentials and never asks for an API key.
- Some tools use credits on your Sendhour plan (for example AI images in slideshows).
- The tool set is served by the remote server at runtime and is not covered by the pinned commit.
- Privacy policy: https://sendhour.com/privacy · Terms: https://sendhour.com/terms · Support: https://sendhour.com/support

Sendhour needs a Sendhour account (https://sendhour.com).
