[Ig Post Reel Comment Bot](https://apify.com/mikolabs/ig-post-reel-comment-bot?fpr=data)

# 🚀 IG Post & Reel Comment Bot

A smart Instagram automation tool that posts comments on multiple Instagram posts and reels using your logged-in session cookies. Built for scalable engagement with human-like behavior, customizable messages, and bulk processing.

---

## ✨ Features

- Comment on multiple Instagram posts & reels in a single run
- Secure login using Instagram session cookies
- Dynamic comment templates with random variations
- Human-like typing with delays and natural pauses
- Sequential processing to mimic real user behavior
- Automatic retries for failed attempts
- Detailed dataset output for every processed URL

---

## 🧠 What It Does

This Actor automates Instagram commenting by:

- Accepting multiple post or reel URLs
- Opening a logged-in session using your cookies
- Generating randomized comment messages
- Typing comments with human-like delays
- Posting comments one by one
- Saving structured results for each URL

---

## 📥 Input

The Actor requires the following fields:

### Required Fields

- **`postUrls`**

Add one or more Instagram post or reel URLs.

The Actor processes them sequentially.
- **`commentMessage`**

The comment to post on each URL.

Supports random variations using `{}` and `|`.

Example:

```
Hey {hi|hello}, how are you {doing|feeling} today?
```

Possible outputs:

Hey hi, how are you doing today?

Hey hello, how are you feeling today?

cookies
Instagram session cookies from a logged-in browser.

👉 You can export cookies using tools like:
Export Cookie JSON File (Chrome extension)

---

⚙️ Advanced Settings

Field	Default	Description

navigationTimeoutSecs	45	Maximum page load time
slowdownMaxMs	1800	Human delay between actions
typingDelayMaxMs	140	Typing speed simulation
maxRetries	2	Retry attempts on failure

---

📝 Example Input

{
"postUrls": [
{ "url": "[https://www.instagram.com/p/DWSH3tDDMTO/](https://www.instagram.com/p/DWSH3tDDMTO/)" },
{ "url": "[https://www.instagram.com/reels/DUp5DscClpv/](https://www.instagram.com/reels/DUp5DscClpv/)" }
],
"commentMessage": "{Haha|Hahaha}, is that true?",
"cookies": [
{
"name": "sessionid",
"value": "your-session-cookie",
"domain": ".instagram.com",
"path": "/",
"httpOnly": true,
"secure": true
}
],
"navigationTimeoutSecs": 45,
"slowdownMaxMs": 1800,
"typingDelayMaxMs": 140,
"maxRetries": 2
}

---

🎲 Random Comment Variations

Use {option1|option2} syntax to generate dynamic comments.

Example

{Nice|Awesome}, love this!

Output Examples

Nice, love this!

Awesome, love this!

---

📊 Output

Each processed URL generates one dataset item with:

status

success

postUrl

contentType

commentMessage

resolvedCommentMessage

commentSubmitted

attemptsUsed

cookiesLoaded

finalUrl

error (if any)

timestamp

---

🚀 How To Use

1. Open the Actor in Apify
2. Add Instagram post/reel URLs in postUrls
3. Enter your comment template in commentMessage
4. Paste your Instagram cookies in cookies
5. (Optional) Adjust settings in Advanced tab
6. Start the run
7. Review results in the dataset

---

💡 Use Cases

Automate Instagram engagement

Comment on multiple reels efficiently

Run marketing campaigns with reusable templates

Save time on repetitive social media tasks

Generate varied comments automatically

---

⚠️ Important Usage Guidelines

Use responsibly to avoid Instagram restrictions.

Best Practices

Keep delays natural (≥ 1800 ms recommended)

Avoid posting too many comments quickly

Use valid and fresh session cookies

Do not aggressively reduce delay settings

Avoid spam-like behavior

⚠️ Improper usage may lead to:

Rate limits

Temporary action blocks

Login challenges

Account restrictions

---

🔐 Notes

Works with Instagram posts and reels only

Does not support direct messages (DMs)

Requires an active logged-in session

Runs headless on Apify cloud

---

🔍 SEO Keywords

instagram comment bot, instagram automation tool, auto comment instagram posts, instagram reels bot, bulk instagram commenting, social media automation, apify instagram bot, instagram engagement tool

---

💬 Summary

IG Post & Reel Comment Bot helps you automate Instagram commenting in a scalable and natural way. With smart randomization and human-like interaction, it enables efficient engagement without compromising authenticity.

---