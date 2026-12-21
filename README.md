# PostEverywhere for Claude

Write, schedule and publish social media posts from a conversation with Claude. PostEverywhere posts to Instagram, TikTok, YouTube, LinkedIn, Facebook, X, Threads, Pinterest, Bluesky, Telegram, Discord, WordPress and [Google Business Profile](https://posteverywhere.ai/google-business-profile) from one place, and shows you how your posts performed.

## What you can ask Claude

- "Post this announcement to LinkedIn and X tomorrow at 9am."
- "Turn this blog post into a week of posts for Instagram, Threads and Bluesky."
- "What did I post last week, and which post did best?"
- "Why didn't my TikTok post go out? Fix it."
- "Connect my YouTube channel."

## What's included

**The PostEverywhere connector** (`https://mcp.posteverywhere.ai/claude`) gives Claude tools to list your workspaces and accounts, create and schedule posts, upload media, find music for Instagram Reels, manage campaigns, approvals and webhooks, read your Brand Kit, read analytics and account insights, find the best times to post, and retry failed posts. You sign in to your PostEverywhere account the first time you use it. No API key, nothing to install.

**Skills** that teach Claude how to use those tools well:

| Skill | What it does |
|---|---|
| `schedule-social-posts` | Writes a post for each platform's rules, shows you a draft, and schedules or publishes it after you confirm |
| `plan-content-calendar` | Plans a week or month of posts around a goal and creates them as drafts for review |
| `review-post-performance` | Summarises how your posts performed and suggests what to try next |
| `fix-failed-posts` | Finds posts that failed, explains why, fixes the cause and retries |
| `connect-social-accounts` | Connects a new social account or reconnects one that stopped working |
| `repurpose-content` | Turns a blog post, article, transcript or notes into a set of posts for each platform |
| `brand-voice` | Learns how you write from your published posts and writes a short voice guide for you to confirm |
| `launch-announcement` | Plans a launch, event or offer as a multi-day campaign: teaser, launch day, reminder and last call |
| `cross-post-video` | Posts one video to TikTok, Instagram Reels, YouTube Shorts, LinkedIn and Facebook Reels, with a caption for each |
| `recycle-top-posts` | Finds your best past posts and schedules fresh versions of them, spaced out |
| `approval-workflow` | Saves posts as drafts for review, makes the changes asked for, and schedules them after approval |
| `weekly-report` | Writes a short weekly or monthly report, ready to paste into an email |
| `agency-clients` | Keeps each client's accounts and posts apart, and confirms the client before every action |
| `write-x-thread-or-article` | Writes an X thread or a long-form X Article (X Premium) |
| `write-blog-post` | Writes a WordPress blog post with a title, tags, categories and images, as a draft or live |

Claude always shows you a post before it goes live. Nothing is published to your accounts unless you ask for it.

## What the connector's tools can do

Some tools only read. Others change things in your PostEverywhere account or on your social accounts. In plain words, the tools can:

- **Publish and send.** Publish a post now, schedule it, or send it as a draft to Instagram, TikTok, YouTube, LinkedIn, Facebook, X, Threads, Pinterest, Bluesky, Telegram, Discord, WordPress and Google Business Profile (`create_post`, `bulk_create_posts`, `schedule_post`, `update_post`, `approve_post`). Retry a post that failed, which publishes it again (`retry_failed_post`, `retry_failed_posts`).
- **Change.** Edit a post or a campaign (`update_post`, `update_campaign`), make a campaign (`create_campaign`), or send a post waiting for review back to its author with a note (`request_post_changes`).
- **Delete.** Delete a post, a file from your media library, a campaign or a webhook (`delete_post`, `delete_media`, `delete_campaign`, `delete_webhook`). Deleting a post in PostEverywhere does not remove a post that is already live on a social platform.
- **Send data to an address you give.** A webhook sends a short message about your posts (for example "published" or "failed") to a web address you choose (`create_webhook`, `update_webhook`, `test_webhook`).
- **Change access.** Connect a Bluesky, Telegram, Discord or WordPress account with the app password, bot token or webhook link you give (never your main password) (`connect_credential_account`), or make a link for you to connect or reconnect an account yourself (`create_connect_link`, `create_reconnect_link`).
- **Use AI credits.** Make an image or a caption with AI, which uses credits from your PostEverywhere plan (`generate_image`, `generate_caption`).
- **Add files.** Upload a file or a file from a web link to your media library (`create_media_upload`, `complete_media_upload`, `upload_media_from_url`).

The tools cannot take payments, change your PostEverywhere plan or billing, or delete your account. The skills tell Claude to show you the posts, accounts and times, and to ask you to confirm, before it publishes, schedules, retries or deletes anything.

## Install

- **Claude (claude.ai, desktop, mobile, Cowork):** Customize > Plugins > Add > Add marketplace, then enter `posteverywhere/claude-plugin`.
- **Claude Code:** `/plugin marketplace add posteverywhere/claude-plugin`, then `/plugin install posteverywhere@posteverywhere`.
- **Cursor:** install PostEverywhere from the Cursor Marketplace, or add this repository as a plugin.
- **Gemini CLI:** `gemini extensions install https://github.com/posteverywhere/claude-plugin`.
- **Other agents that read Agent Skills** (Codex, GitHub Copilot and more): `npx skills add posteverywhere/claude-plugin`.

The first time you use it, sign in to PostEverywhere to connect.

## Requirements

- A PostEverywhere account with a plan or an active free trial. Start at [posteverywhere.ai](https://posteverywhere.ai).
- The social accounts you want to post to, connected in PostEverywhere. Claude can give you a link to connect them.

## Data and privacy

The plugin contains only instructions (skills) and the address of the PostEverywhere connector. It runs no code on your computer.

When you use it, Claude sends the text, links and media you ask to post, and your requests to list or change posts, to PostEverywhere at `mcp.posteverywhere.ai`, over HTTPS, signed in as you. PostEverywhere publishes to the social platforms you choose, only when you ask. Read the [privacy policy](https://posteverywhere.ai/privacy) and [terms](https://posteverywhere.ai/terms).

## Support

Email support@posteverywhere.ai, or read the documentation at [posteverywhere.ai/docs](https://posteverywhere.ai/docs).

## License

MIT. See [LICENSE](LICENSE).
