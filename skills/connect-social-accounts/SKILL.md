---
name: connect-social-accounts
description: Connect a social media account or channel to PostEverywhere. Use when the user wants to add Instagram, TikTok, YouTube, LinkedIn, Facebook, X, Threads, Pinterest, Google Business Profile, Bluesky, Telegram, Discord or WordPress, or when a post can't go out because no account is connected.
---

# Connect social accounts

Accounts connect in one of two ways, depending on the platform.

## Sign-in platforms

Instagram, Facebook, LinkedIn, X, YouTube, TikTok, Threads, Pinterest and Google Business Profile (`google_business`) connect through the platform's own sign-in.

1. Call `create_connect_link` with the `platform`.
2. Give the user the link. It works for about 10 minutes, in any browser.
3. Tell them what the platform will ask for:
   - **Instagram:** a Business or Creator account. A personal account can't be connected for posting.
   - **Facebook:** a Facebook Page they manage. Tick every Page and permission on Facebook's screen.
   - **YouTube:** a YouTube channel on the Google account, and every YouTube permission ticked on Google's screen.
   - **TikTok:** allow every permission on TikTok's screen.
   - **Google Business Profile:** sign in with the Google account that owns or manages the business. If it manages several businesses, they choose which ones to add. Each business becomes its own account.
4. After they finish, call `list_accounts` to confirm the account appears.

## Platforms that use a key or token

Bluesky, Telegram, Discord and WordPress connect in the PostEverywhere app, not in the conversation. Never ask the user for a password, app password, bot token or webhook link, and never accept one in the chat.

1. Send the user to the Accounts page in the PostEverywhere app and tell them to click Add Account on the platform.
2. Tell them what the app will ask for, so they can get it ready:
   - **Bluesky:** their handle and an app password from Bluesky Settings, App Passwords. Never the main password.
   - **Telegram:** a bot token from @BotFather, and the channel. The bot must be an admin of the channel.
   - **Discord:** a webhook link from Server Settings, Integrations, Webhooks.
   - **WordPress** (self-hosted, WordPress 5.6 or newer): the site address, the username and an application password from Users, Profile, Application Passwords. Never the login password.
3. After they finish, call `list_accounts` to confirm the account appears.

## When an account stops working

Call `create_reconnect_link` with the `account_id` and give the user the link. For Bluesky, Telegram, Discord and WordPress, send them to the Accounts page in the PostEverywhere app to reconnect the account there.

## Plan limits

Each plan includes a number of accounts. If connecting fails because the limit is reached, tell the user plainly. They can remove an account they no longer use, or change their plan in the PostEverywhere app.
