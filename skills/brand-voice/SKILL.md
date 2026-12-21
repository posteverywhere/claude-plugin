---
name: brand-voice
description: Learn how the user writes on social media and write a short voice guide from their own posts in PostEverywhere. Use when the user says posts don't sound like them, asks Claude to "write like me" or "match my brand voice", or wants a style guide for their social accounts.
---

# Brand voice

Read the user's own published posts, describe how they write, and use that description for every post you write after.

## Steps

1. **Check the Brand Kit first.** Call `get_brand`. If the workspace already has a voice, rules or banned words there, start from them and say so.
2. **Collect their posts.** Call `list_posts_advanced` with `status: "published"`, `sort: "published_at"`, `order: "desc"` and `limit: 50`. If the user writes differently per platform, add `platform` (for example `"linkedin"`) and do one pass per platform.
3. **Check there is enough.** Fewer than about 10 posts is a thin sample. Say so, and ask the user for a few more examples they like, or a link to their website or newsletter to read.
4. **Describe the voice.** Write a guide of no more than 10 short lines. Cover:
   - Tone (for example: warm, direct, dry humour).
   - Sentence length and structure.
   - Point of view ("I", "we", or no person).
   - How posts open and how they end (question, call to action, link).
   - Emoji and hashtag use: how many, and where.
   - Words and phrases they use often, and words they never use.
   - Formatting: line breaks, lists, capital letters.
   - Differences between platforms, if any.
5. **Show examples.** Quote two or three of their posts that show the voice best.
6. **Confirm.** Ask the user to correct anything that is wrong. Update the guide until they agree.
7. **Use it.** Apply the guide to every post you write in this conversation, including with the other PostEverywhere skills.
8. **Keep it.** The connector can read the Brand Kit but can't save to it. Tell the user they can paste the guide into the voice part of their Brand Kit at app.posteverywhere.ai/brand, so `get_brand` returns it next time. They can also save it as a project instruction or a saved note.

## Be careful

- Describe what the posts actually do. Don't invent a voice the posts don't show.
- The guide is about style. Don't copy their old posts as new ones.
