# PostEverywhere for Claude

**Your social media, run from a conversation.**

Tell Claude what you want to share. It writes a version that suits each platform, shows you every draft, and publishes or schedules the ones you approve, on 13 platforms at once. Then it tells you what worked, so the next post is better.

No copying between tabs. No rewriting the same caption five times. Nothing goes live without your say-so.

**Works with:** Instagram, TikTok, YouTube, LinkedIn, Facebook, X, Threads, Pinterest, Bluesky, Telegram, Discord, WordPress and [Google Business Profile](https://posteverywhere.ai/google-business-profile).

## Try saying

- "Announce our new opening hours everywhere, tomorrow at 9am."
- "Turn this blog post into a week of posts for Instagram, Threads and LinkedIn."
- "Plan next month's content around our spring sale."
- "Post this video as a TikTok, a Reel and a YouTube Short, with a different caption for each."
- "Which posts did best last month, and what should I do more of?"
- "Why didn't my TikTok go out? Fix it."

## What you can do

**Post everywhere, properly.** One idea becomes a post shaped for each platform: the right length, format, title and hashtags. Schedule it, add it to your posting queue, or publish it now.

**Fill your calendar in one sitting.** Plan a week or a month of posts, map out a product launch, or bring back your best past posts.

**Get more from what you already made.** Turn an article, a transcript or your notes into a set of posts, an X thread, an X Article or a WordPress blog post.

**Sound like yourself.** Claude reads your Brand Kit and your past posts, and writes in your voice.

**Know what is working.** Ask for your best posts, your best times to post, or a short weekly report ready to paste into an email.

**Stay in control.** Send drafts for approval, keep each client's accounts apart, and find and fix any post that failed.

## Getting started

1. Add PostEverywhere from the plugin directory in Claude.
2. Sign in to PostEverywhere when Claude asks. There is no API key to copy.
3. Say what you want to post.

You need a PostEverywhere account with a plan or an active free trial. [Start at PostEverywhere](https://posteverywhere.ai). If a social account isn't connected yet, Claude gives you a link to connect it.

## Skills

| Skill | What it does |
|---|---|
| `schedule-social-posts` | Writes a post for each platform's rules, shows you a draft, and schedules or publishes it after you confirm |
| `plan-content-calendar` | Plans a week or month of posts around a goal and creates them as drafts for review |
| `repurpose-content` | Turns a blog post, article, transcript or notes into a set of posts for each platform |
| `cross-post-video` | Posts one video to TikTok, Instagram Reels, YouTube Shorts, LinkedIn and Facebook Reels, with a caption for each |
| `launch-announcement` | Plans a launch, event or offer as a multi-day campaign: teaser, launch day, reminder and last call |
| `write-x-thread-or-article` | Writes an X thread or a long-form X Article (X Premium) |
| `write-blog-post` | Writes a WordPress blog post with a title, tags, categories and images, as a draft or live |
| `brand-voice` | Learns how you write from your published posts and writes a short voice guide for you to confirm |
| `review-post-performance` | Summarises how your posts performed and suggests what to try next |
| `weekly-report` | Writes a short weekly or monthly report, ready to paste into an email |
| `recycle-top-posts` | Finds your best past posts and schedules fresh versions of them, spaced out |
| `fix-failed-posts` | Finds posts that failed, explains why, fixes the cause and retries |
| `approval-workflow` | Saves posts as drafts for review, makes the changes asked for, and schedules them after approval |
| `agency-clients` | Keeps each client's accounts and posts apart, and confirms the client before every action |
| `connect-social-accounts` | Connects a new social account or reconnects one that stopped working |

## What the connector's tools can do

The plugin connects Claude to PostEverywhere's own server. Some of its tools only read. Others change things in your PostEverywhere account or on your social accounts. In plain words, the tools can:

- **Publish and send.** Publish a post now, schedule it, or save it as a draft, on any platform listed above (`create_post`, `bulk_create_posts`, `schedule_post`, `update_post`, `approve_post`). Retry a post that failed, which publishes it again (`retry_failed_post`, `retry_failed_posts`).
- **Change.** Edit a post or a campaign (`update_post`, `update_campaign`), make a campaign (`create_campaign`), or send a post waiting for review back to its author with a note (`request_post_changes`).
- **Delete.** Delete a post, a file from your media library, a campaign or a webhook (`delete_post`, `delete_media`, `delete_campaign`, `delete_webhook`). Deleting a post in PostEverywhere does not remove a post that is already live on a social platform.
- **Send data to an address you give.** A webhook sends a short message about your posts (for example "published" or "failed") to a web address you choose (`create_webhook`, `update_webhook`, `test_webhook`).
- **Change access.** Make a link for you to connect or reconnect a social account yourself, on the platform's own sign-in page (`create_connect_link`, `create_reconnect_link`). Bluesky, Telegram, Discord and WordPress connect in the PostEverywhere app. The connector never asks for or takes a password, app password or token.
- **Use AI credits.** Write a caption with AI, which uses credits from your PostEverywhere plan (`generate_caption`).
- **Add files.** Upload a file, or a file from a web link, to your media library (`create_media_upload`, `complete_media_upload`, `upload_media_from_url`).

The tools cannot take payments, change your PostEverywhere plan or billing, or delete your account. The skills tell Claude to show you the posts, accounts and times, and to ask you to confirm, before it publishes, schedules, retries or deletes anything.

## Data and privacy

The plugin contains only written instructions (skills) and the address of the PostEverywhere connector. It runs no code on your computer.

When you use it, Claude sends the text, links and media you ask to post, and your requests to list or change posts, to PostEverywhere over an encrypted connection, signed in as you. PostEverywhere publishes to the social platforms you choose, only when you ask. Read the [privacy policy](https://posteverywhere.ai/privacy) and the [terms](https://posteverywhere.ai/terms).

## Support

Read the [PostEverywhere documentation](https://posteverywhere.ai/docs), or write to us from the Support button in the app.
