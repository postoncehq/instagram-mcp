<p align="center"><img src=".github/cover.png" alt="Instagram MCP server for Claude, ChatGPT, Cursor and Codex" width="100%"></p>

# Instagram MCP Server

Instagram MCP server for Claude, ChatGPT, Cursor and Codex. Your AI agent can write, publish and schedule Instagram photo posts, carousels and Reels on your Business or Creator account through Instagram's official API. There's no scraping, no browser automation and no Instagram developer app to set up.

It runs on [PostOnce](https://postonce.to?utm_source=github&utm_campaign=instagram-mcp)'s hosted MCP server and comes with Instagram skills for captions, carousels, Reel scripts, bios, hashtags and content calendars, so your agent knows what works on Instagram before it posts.

**[Start free for 7 days, no card →](https://postonce.to?utm_source=github&utm_campaign=instagram-mcp)** ![Used by thousands of creators](https://img.shields.io/endpoint?url=https%3A%2F%2Fpostonce.to%2Fapi%2Fpublic-stats%2Fbadge&style=flat-square)

[![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude?utm_source=github&utm_campaign=instagram-mcp) [![ChatGPT](https://img.shields.io/badge/ChatGPT-10A37F?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/chatgpt?utm_source=github&utm_campaign=instagram-mcp) [![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude-code?utm_source=github&utm_campaign=instagram-mcp) [![Codex](https://img.shields.io/badge/Codex-000000?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/codex?utm_source=github&utm_campaign=instagram-mcp) [![Cursor](https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logoColor=white&logo=cursor)](https://postonce.to/integrations/cursor?utm_source=github&utm_campaign=instagram-mcp) [![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-8E75B2?style=for-the-badge&logoColor=white&logo=googlegemini)](https://postonce.to/integrations/gemini?utm_source=github&utm_campaign=instagram-mcp) [![Grok](https://img.shields.io/badge/Grok-000000?style=for-the-badge&logoColor=white&logo=x)](https://postonce.to/integrations/grok?utm_source=github&utm_campaign=instagram-mcp) [![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logoColor=white&logo=n8n)](https://postonce.to/integrations/n8n?utm_source=github&utm_campaign=instagram-mcp) [![Make](https://img.shields.io/badge/Make-6D00CC?style=for-the-badge&logoColor=white&logo=make)](https://postonce.to/integrations/make?utm_source=github&utm_campaign=instagram-mcp) [![Zapier](https://img.shields.io/badge/Zapier-FF4F00?style=for-the-badge&logoColor=white&logo=zapier)](https://postonce.to/integrations/zapier?utm_source=github&utm_campaign=instagram-mcp) [![Any MCP client](https://img.shields.io/badge/Any_MCP_client-1D4ED8?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/mcp?utm_source=github&utm_campaign=instagram-mcp)

```
You:    Turn these 6 photos from the launch into a carousel with a caption
        and post it Friday at noon.
Claude: Wrote the caption with the instagram-caption-generator skill: hook on
        line one, 4 hashtags at the end. Scheduled on PostOnce for Fri 12:00 PM
        on @acme. Alt text for each photo is below; add it in the app once
        the post is live.
```

Full setup guide with examples: [postonce.to/mcp/instagram](https://postonce.to/mcp/instagram?utm_source=github&utm_campaign=instagram-mcp)

## What hosted PostOnce handles for you

| | |
| --- | --- |
| Approved platform apps | No developer app or platform review on your side. Connect your accounts and post. |
| Official APIs | Every post goes through each platform's official API. No scraping, no browser automation. |
| Retries | Temporary platform errors retry on their own, without posting twice. |
| Status per platform | Each post shows its status and live link on every platform. |

## What you can do

| Ask your agent to | How it works |
| --- | --- |
| Publish a photo post now | `create_post` with one image on your connected Instagram account |
| Post a carousel (2 to 10 photos or videos, mixed) | `create_upload_url`, upload each file, then `create_post` with `media` in order |
| Post a Reel (3 seconds to 15 minutes) with a custom cover | `create_post` with one video; `thumbnail_url` sets the cover |
| Post a Story (one image or one video) | `platform_options: {"publish_as_story": true}` |
| Post a Trial Reel, shown to non-followers first | `platform_options: {"publish_as_trial_reel": true}`, if Instagram offers Trial Reels on your account |
| Invite up to 3 collaborators | `platform_options: {"collaborators": ["username"]}` |
| Schedule any of these for later | `create_post` with `publish_at` |
| Label a post as AI-generated | `platform_options: {"ai_generated": true}` |
| Save a draft to finish later | `create_draft` |
| Check whether a post went out, and get its URL | `get_post` |
| Change or cancel a scheduled post | `update_post`, `cancel_post` |
| See views, likes, comments, shares and saves for your posts | `get_analytics`, `get_post_analytics` |
| Post the same thing to Instagram and other platforms | Add more targets to `create_post` (TikTok, YouTube, Facebook, LinkedIn, X, Threads, Pinterest, Bluesky) |

Captions go up to 2,200 characters. Images are published as JPEG, up to 8 MB, between 4:5 portrait and 1.91:1 landscape.

Not supported: text-only posts, user tags, location, alt text, first comments, reading or replying to comments, DMs, and editing or deleting posts that are already live. This server publishes; it doesn't browse Instagram for you.

## What the server's tools can do

The hosted PostOnce MCP server (`https://postonce.to/mcp`) has tools that change things on your accounts. Your agent uses them only when you ask:

- **Publish and schedule:** `create_post` and `publish_post` publish a post now or at a scheduled time on the social accounts you choose.
- **Change or cancel:** `update_post` changes a scheduled post, `cancel_post` cancels it before it goes out, and `update_draft` edits a saved draft.
- **Automate:** `create_workflow`, `update_workflow` and `delete_workflow` set up, change and delete automatic crossposting rules.
- **Change access:** `delete_account` disconnects a social account from PostOnce and clears its saved sign-in. Posts already published stay on the platform.

The other tools only read: accounts, posts, drafts, media and analytics. The server can't send direct messages, make payments or delete posts that are already live on a platform.

## Setup (about a minute)

You need a [PostOnce account](https://postonce.to?utm_source=github&utm_campaign=instagram-mcp) (free for 7 days, no card) with your Instagram Business or Creator account connected. Personal accounts can't publish through Instagram's API; switching to a professional account is free in the Instagram app.

**Claude (claude.ai and desktop) and ChatGPT:** add a custom connector with the URL below and sign in with PostOnce. No API key.

```
https://postonce.to/mcp
```

Step-by-step: [Claude](https://postonce.to/integrations/claude?utm_source=github&utm_campaign=instagram-mcp) · [ChatGPT](https://postonce.to/integrations/chatgpt?utm_source=github&utm_campaign=instagram-mcp)

**Claude Code:** install the plugin. It adds the MCP connection and the skills together, and the first time it connects your browser opens to sign in with PostOnce. No API key.

**Cursor:** install the plugin, then click **Connect** next to `postonce` in Cursor's MCP settings and sign in with PostOnce. No API key.

**Codex:** install the plugin, then run `codex mcp login postonce` and sign in with PostOnce in the browser. No API key.

```bash
# Claude Code
claude plugin marketplace add postoncehq/plugins
claude plugin install instagram-mcp@postoncehq
```

Step-by-step: [Claude Code](https://postonce.to/integrations/claude-code?utm_source=github&utm_campaign=instagram-mcp) · [Codex](https://postonce.to/integrations/codex?utm_source=github&utm_campaign=instagram-mcp) · [Cursor](https://postonce.to/integrations/cursor?utm_source=github&utm_campaign=instagram-mcp)

**Any other MCP client:** point it at `https://postonce.to/mcp` (Streamable HTTP) and sign in with PostOnce when it asks. Clients without OAuth can send the header `Authorization: Bearer <your PostOnce API key>` instead (API keys are in [PostOnce preferences](https://postonce.to/dashboard/preferences?utm_source=github&utm_campaign=instagram-mcp) and need a paid plan).

## Skills included

| Skill | What it does |
| --- | --- |
| [`instagram-caption-generator`](skills/instagram-caption-generator/SKILL.md) | Writes feed, Reel and carousel captions: a first line that earns the "more" tap, a clear CTA, 3 to 5 hashtags, and alt text for you to add in the app. |
| [`instagram-carousel-maker`](skills/instagram-carousel-maker/SKILL.md) | Plans and builds a 2 to 10 slide carousel at 1080×1350, with the caption, ready to upload and post. |
| [`instagram-reel-script`](skills/instagram-reel-script/SKILL.md) | Writes a Reel script: hook options, beats, on-screen text, cover text and the caption. |
| [`instagram-bio-generator`](skills/instagram-bio-generator/SKILL.md) | Writes 150-character bio options and a searchable name field for you to paste into Instagram. |
| [`instagram-hashtag-generator`](skills/instagram-hashtag-generator/SKILL.md) | Picks a small set of specific hashtags for one post, instead of a wall of 30. |
| [`instagram-content-calendar`](skills/instagram-content-calendar/SKILL.md) | Plans 1 to 4 weeks of posts, carousels and Reels from your goals or a source you want to repurpose, then schedules them. |
| [`postonce`](skills/postonce/SKILL.md) | Publishing workflow: pick the right account, upload media, schedule, and confirm the post actually went live. |

## FAQ

**Does Instagram have an official MCP server?**
Not for posting. As of November 2026, Meta's official MCP servers cover ads, developer tools and WhatsApp Business. With this server, PostOnce publishes your Instagram posts through Instagram's official posting API. You connect your account once with Instagram's own login.

**Can Claude post to Instagram?**
Yes, once it's connected to an MCP server that can publish, like this one. Claude writes the caption, uploads your photos or video, then calls `create_post`.

**Is it safe for my Instagram account?**
Yes. Posts go through Instagram's official posting API with the permissions you grant when you connect. There's no scraping and no browser session, and you can revoke access any time.

**Can it post Reels and carousels?**
Yes. One video publishes as a Reel (3 seconds to 15 minutes, up to 1 GB), and you can set its cover image. Carousels take 2 to 10 photos or videos, mixed; carousel videos must be 3 to 60 seconds.

**Can it post Instagram Stories?**
Yes. Ask for a Story with one image or one video. Stickers, links and music can't be added.

**Do I need an Instagram developer app or API approval?**
No. PostOnce holds the Instagram API access; you just connect your Business or Creator account.

**Is it free?**
The skills and this repo are free and MIT-licensed. Publishing runs through a PostOnce account, which you can try free for 7 days without entering a card. After that, see [pricing](https://postonce.to/pricing?utm_source=github&utm_campaign=instagram-mcp).

## Data and privacy

- The posts, captions and media you ask your agent to publish are sent to PostOnce and on to the platforms you choose. Nothing is published without a request from you.
- Media files you upload go straight to PostOnce's file storage through a short-lived signed upload link, then publish from there. Uploaded media is publicly reachable so the platforms can fetch it.
- PostOnce stores your posts, media and connected account names so it can schedule them and show your publishing history. You can disconnect accounts and revoke access at any time in [PostOnce preferences](https://postonce.to/dashboard/preferences?utm_source=github&utm_campaign=instagram-mcp).
- The skills themselves run in your agent and send nothing anywhere else.

Full details: [privacy policy](https://postonce.to/privacy-policy?utm_source=github&utm_campaign=instagram-mcp) · [terms](https://postonce.to/tos?utm_source=github&utm_campaign=instagram-mcp).

## Other platforms

The same connection posts everywhere PostOnce supports. Platform repos with their own skills:
[LinkedIn MCP](https://github.com/postoncehq/linkedin-mcp) · [TikTok MCP](https://github.com/postoncehq/tiktok-mcp) · [YouTube MCP](https://github.com/postoncehq/youtube-mcp) · [Facebook MCP](https://github.com/postoncehq/facebook-mcp) · [X (Twitter) MCP](https://github.com/postoncehq/x-mcp) · [Threads MCP](https://github.com/postoncehq/threads-mcp) · [Bluesky MCP](https://github.com/postoncehq/bluesky-mcp) · [Pinterest MCP](https://github.com/postoncehq/pinterest-mcp)

## License

MIT. See [LICENSE](LICENSE).
