# How I Built a Daily Substack Digest with Claude Code

## The Starting Prompt

> I'm subscribed to a bunch of Substacks. Is there a tool you can build me that compiles a daily summary of every new Substack that's come out so I can decide which one to read?

---

## The Design Conversation

### Choosing the Data Source

Claude Code first asked how I receive my Substacks — email, app, or RSS. I said **email (Gmail)**. It then asked if there was a way to pull subscriptions directly from my Substack account to avoid spam/junk folder issues. I liked that idea and shared my Substack profile URL.

After checking my profile, Claude found that Substack doesn't expose your full subscription list publicly — only one was visible. So we pivoted to **RSS feeds**, which every Substack author has at `https://author.substack.com/feed`. This turned out to be the better approach anyway: no Gmail IMAP access needed, no spam folder issues, simpler and more reliable.

### Gathering My 66 Subscriptions

Since auto-scraping my Substack profile wasn't possible, I took **4 screenshots** of my subscriptions page from substack.com/settings and pasted them in. Claude Code read all 66 newsletter names from the images.

It then spent several rounds of web searches resolving each newsletter name to its actual Substack URL (e.g., "Noahpinion" → `noahpinion.substack.com`, "The Curiosity Chronicle" → `sahilbloom.substack.com`). It resolved 57 automatically and asked me about 9 ambiguous ones. I provided 3 URLs it couldn't find and told it to drop the other 6, landing at **59 feeds**.

### Summary Format

Claude offered four options:
- **A) One-liner per post** — title + one sentence
- **B) Short paragraph per post** — 3-4 sentences summarizing the key argument
- **C) Ranked list** — Claude ranks by interest level
- **D) Grouped by theme** — clustered by topic

I chose **B) Short paragraph** — enough to decide whether to read the full post without spoiling it.

### Delivery Method

Options were email, markdown file, or both. I chose **email digest** — same approach as my existing AI Productivity Tracker.

### Scheduling

Claude suggested **8:30 AM** to arrive right after my 8:00 AM productivity tracker email. Two back-to-back morning digests.

### Paid vs. Free Treatment

Claude asked if my 2 paid subscriptions (Economic Forces, The Free Press) should get special treatment. I said **treat all equally**.

---

## What Claude Code Built

### Architecture

A single Python script (`digest.py`) that:

1. **Loads 59 RSS feeds** from a `feeds.json` config file
2. **Fetches all feeds in parallel** using 15 threads (`ThreadPoolExecutor`) — takes ~10 seconds instead of ~60
3. **Filters to last 24 hours** — only new posts since the last run
4. **Deduplicates** against a `seen_items.json` tracking file
5. **Sends all new posts to Claude** (Sonnet) in one API call for 3-4 sentence summaries
6. **Compiles an HTML email** with summaries + clickable links to each post
7. **Sends via Gmail SMTP** using the same credentials as my productivity tracker

### Scheduling

Runs daily at 8:30 AM via macOS `launchd` (not cron — launchd is more reliable on Mac, persists across reboots).

### Project Structure

```
~/substack-digest/
├── digest.py                          # Main script (195 lines)
├── feeds.json                         # All 59 feed URLs
├── requirements.txt                   # 3 dependencies
├── .env                               # API keys & email config
├── .env.example                       # Template
├── setup.sh                           # One-command install
├── com.aimas.substack-digest.plist    # macOS scheduler
├── seen_items.json                    # Dedup tracking (auto-generated)
└── logs/
    ├── digest.log                     # Output logs
    └── digest.error.log               # Error logs
```

### Dependencies

Just 3 packages:
- `anthropic` — Claude API
- `feedparser` — RSS parsing
- `python-dotenv` — Load credentials from `.env`

Everything else is Python standard library (threading, email, json, etc.).

---

## Information You Need

| Item | Where to Get It |
|------|----------------|
| Anthropic API key | [console.anthropic.com](https://console.anthropic.com) |
| Gmail App Password | Google Account → Security → 2-Step Verification → App Passwords |
| Your Substack URLs | Screenshots of your subscriptions page, or search Gmail for `from:substack.com` |

---

## First Run

The first test run found **11 new posts** in the last 24 hours from: Blacklisted, The Curiosity Chronicle, DeLong's Grasping Reality, AI as Normal Technology, AI Supremacy, Free Systems, Exponential View (2 posts), Phillips's Newsletter, Open Questions, and Noahpinion.

Claude summarized all 11 and the email arrived within seconds.

---

## My Morning Briefing

| Time | Digest |
|------|--------|
| 8:00 AM | **AI Productivity Tracker** — academic papers & economic data on AI's impact |
| 8:30 AM | **Substack Digest** — summaries of new posts from 59 newsletters |

Both built with Claude Code. Total time from idea to working daily email: one conversation.
