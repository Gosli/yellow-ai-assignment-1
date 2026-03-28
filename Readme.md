# Assignment 1: The "Lead Sniper"

**Tools:** n8n.io (Desktop/Cloud) or Yellow.ai, GitHub API, Slack/Discord Webhooks

## Background

Assume the GitHub API (`https://api.github.com/users/{username}`) returns a JSON object structured like the one below. Your logic must be able to parse this to decide if the user is a **'High-Value Lead'**.

```json
{
  "login": "octocat",
  "id": 1,
  "node_id": "MDQ6VXNlcjE=",
  "avatar_url": "https://github.com/images/error/octocat_happy.gif",
  "name": "monalisa octocat",
  "company": "GitHub",
  "blog": "https://github.com/blog",
  "location": "San Francisco",
  "email": "octocat@github.com",
  "bio": "Design and build all the things. Interested in Open Source and AI.",
  "public_repos": 52,
  "public_gists": 4,
  "followers": 120,
  "following": 20,
  "created_at": "2008-01-14T04:33:35Z",
  "updated_at": "2024-03-20T10:00:00Z"
}
```

## The Mission

Build an automated **"High-Value Lead"** tracker. We want to know when someone influential (many followers) stars a specific GitHub repository.

## The Workflow

1. **Trigger:** Use a Polling node or a Webhook to monitor "Stargazers" for a popular repo (e.g., `n8n-io/n8n` or `tiangolo/fastapi`).

2. **Enrichment:** For every new star, fetch the user's full profile using the GitHub `/users/{username}` endpoint.

3. **The Logic (Filter):**
   - If the user has **> 100 followers** OR **> 50 public repos**, proceed.
   - Otherwise, stop the flow.

4. **The AI Piece:** Use an AI/LLM node to analyze the user's "Bio" and "Company" fields. Generate a 1-sentence **"Sales Pitch"** on why we should reach out to them.

5. **Output:** Send a formatted message to a Slack or Discord channel with the user's name, bio, and the AI's pitch.

## Submission Requirements

- The workflow JSON file.
- A screenshot of a successful message in Slack/Discord.
- A short **"Logic Log"**: Describe how you handled GitHub's API rate limits (e.g., did you use a delay or a specific header?).
- Demo Recording
