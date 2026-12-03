# From PartyRock to Local App — Static HTML

## What This Is

A single HTML file that calls your deployed API endpoints.
No Python, no server, no installation. Just open the file in a browser.

```
Browser (index.html on your computer)
      │  fetch() + auth token (never a hard-coded key)
      ▼
Your API Gateway (already deployed)
      │
      ▼
Lambda → Bedrock (Claude AI)
```

---

## Prerequisites

- [ ] Backend already deployed (from the main tutorial Steps 1–7), in ap-southeast-5
- [ ] Your API URL (from the stack outputs or the Print URLs step)
- [ ] A way to sign in (Cognito user or your authorizer token). Do not paste long-lived keys into the HTML

---

## 2 Steps

| # | Step | Time |
|---|---|---|
| 1 | Generate — Kiro builds your index.html | 10 min |
| 2 | Run — Open the file in your browser | 1 min |

**Total: ~10 minutes.**

---

## Cost

Running the file locally is free. Your deployed backend is pay-per-use (Bedrock has no free tier), so keep your AWS Budget. *Last verified: 2026-12.*
