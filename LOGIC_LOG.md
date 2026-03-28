# Logic Log - Lead Sniper (GitHub Star Tracker)

## Workflow Overview

An automated n8n workflow that monitors GitHub stargazers and identifies high-value leads for sales outreach.

---

## Workflow Nodes

| Node | Purpose |
|------|---------|
| Schedule Trigger | Polls every 15 minutes |
| Fetch Stargazers | Gets recent stars from `tiangolo/fastapi` |
| Deduplicate Stars | Extracts unique usernames |
| Enrich GitHub Profile | Fetches full user details |
| High-Value Lead Filter | Filters: followers > 100 OR repos > 50 |
| Generate Sales Pitch | Groq AI generates personalized pitch |
| Build Slack Message | Formats lead data with tier classification |
| Send to Slack | Posts to Slack webhook |

---

## GitHub API Rate Limit Handling

### 1. Authentication Header (Environment Variable)
```
Authorization: Bearer {{ $env.GITHUB_TOKEN }}
```
- Using a **Personal Access Token (PAT)** increases rate limit from 60 to **5,000 requests/hour**
- Token stored in n8n environment variable `GITHUB_TOKEN` (not hardcoded)

### 2. Polling Interval
```json
"minutesInterval": 15
```
- Workflow runs every **15 minutes** instead of continuous polling
- This prevents hitting rate limits while still catching new stars promptly

### 3. Pagination Control
```
?per_page=5&page=1
```
- Only fetching **5 stargazers per run** to minimize API calls
- Reduces unnecessary requests for users already processed

### 4. User-Agent Header
```
User-Agent: lead-sniper-n8n
```
- Custom User-Agent header as required by GitHub API
- Prevents requests from being blocked

### 5. Early Filtering
```javascript
if (followers > 100 || repos > 50) {
  return [{ json: profile }];
}
return [];
```
- Non-qualifying users are filtered out **before** calling the AI API
- Saves both GitHub API calls and AI API costs

---

## AI Integration (Groq)

### Model
- `llama-3.1-8b-instant` - Fast inference for real-time lead processing

### Prompt
```
You are a sharp, concise B2B sales development representative.
Given a GitHub user's bio and company, write exactly ONE sentence
explaining why we should reach out to them and what value we can offer.
Be specific, not generic. Keep it under 30 words.
```

### Input Data
- Name, Company, Bio, Public Repos, Followers, Location

---

## Lead Tier Classification

| Tier | Criteria |
|------|----------|
| TIER 1 | followers > 1,000 |
| TIER 2 | followers > 500 |
| QUALIFIED | followers > 100 OR repos > 50 |

---

## Slack Output Format

```
🔥 TIER 1 — John Doe just starred the repo!
Company: Acme Inc  |  Location: San Francisco
Followers: 2,500  |  Repos: 85
Bio: Full-stack developer passionate about open source
GitHub: https://github.com/johndoe
🤖 Pitch: With 85 repos and a passion for open source, John could benefit from our developer tools to streamline his workflow.
```

---

---

## Environment Variables Required

Set these in n8n Settings > Environment Variables:

| Variable | Description |
|----------|-------------|
| `GITHUB_TOKEN` | GitHub Personal Access Token (PAT) |
| `GROQ_API_KEY` | Groq API key for AI pitch generation |
| `SLACK_WEBHOOK_URL` | Slack incoming webhook URL |

**Example `.env` for n8n:**
```
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxx
GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxx
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/xxx/xxx/xxx
```

---

## Summary

The workflow handles GitHub API rate limits through:
1. **Authenticated requests** (5,000 req/hr vs 60)
2. **15-minute polling interval** (prevents hammering)
3. **Limited pagination** (5 users per run)
4. **Early filtering** (reduces downstream API calls)
5. **Custom User-Agent** (prevents blocking)
