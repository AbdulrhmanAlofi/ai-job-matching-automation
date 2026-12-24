# AI Job-Matching Automation (Make + Gemini + Google Sheets)

## Overview
A semi-automated job-search pipeline I built to collect, deduplicate, and score job postings against my profile, so I spend my time applying to the right roles instead of scanning alerts. The system collects and evaluates; I review and apply myself.

## Problem
Job alerts arrive daily from multiple channels (LinkedIn alerts, Telegram job channels). Manually reading, filtering, and tracking them is slow, duplicates are common, and good matches get buried under senior or irrelevant roles.

## Architecture
**Scenario 1 — LinkedIn alerts (running daily)**
`Gmail Search (jobalerts-noreply@linkedin.com) → Google Sheets Search Rows (dedupe by Email_ID) → Filter (new emails only) → Google Gemini (extract + match score + reason) → Parse JSON → Google Sheets Add Row (Status = New)`

**Scenario 2 — Telegram channel (paused)**
`RSS feed of a public Telegram jobs channel → Gemini (is_job classification) → Parse JSON → Filter → Add Row`
Paused when the RSS bridge moved to a paid plan; evaluating a free HTTP-based source.

## Data model (Google Sheets "Jobs")
`ID, Job_Title, Company, Location, Source, Job_URL, Apply_Email, Match_Score, Match_Reason, Cover_Letter, Status, Applied_Date, Follow_Up_Date, Email_ID, Telegram_ID`
369 postings collected and scored (match scores 3–9) at last count.

## Engineering challenges solved
- **Deduplication:** search-before-insert with a filter on bundle count, keyed by message ID.
- **Structured LLM output:** Gemini returns JSON; added a Parse JSON step with a defined data structure after raw JSON leaked into every cell.
- **Token limits:** thinking tokens truncated the JSON; raised max output tokens.
- **Transient API errors:** retry handler on Gemini (3 attempts, 15-minute intervals) for 503s, with incomplete-execution storage enabled.
- **Scheduling/cost control:** a schedule that reverted to every 15 minutes drained the free-tier credits (1,000/month); fixed to daily runs and capped email batch size.
- **OAuth scopes:** resolved Google 403s by reconnecting with full permissions.
- **Source limitations:** Telegram bots cannot read public channels they do not own; pivoted to an RSS bridge, then paused when it paywalled rather than paying for a personal tool.

## Design decisions
- **Semi-automated by choice:** no auto-apply bot — that would violate LinkedIn's terms and risk the account. Automation handles collection and scoring; the human applies.
- **Free-tier stack:** Make free plan + Gemini (AI Studio) instead of paid OpenAI, accepting tighter credit limits and designing around them.

## Results
- 369 jobs collected, deduplicated, and scored in one tracker.
- Daily hands-off intake from LinkedIn alerts.
- Clear shortlist by match score for focused applications.

## Next improvements
- Job-level deduplication (company + title + city) instead of email-level.
- Pre-filter by title keywords before calling the LLM to save credits.
- Track fields for career track, required experience, and salary.
- Free Telegram source via HTTP polling of the public channel preview.

## Tools
Make.com · Google Gemini · Gmail · Google Sheets · RSS · JSON · prompt engineering
