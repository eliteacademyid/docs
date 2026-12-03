# From PartyRock to Real App — Complete Tutorial

## What You Will Learn

You built a cool AI app on AWS PartyRock. Now you want to share it as a real website
that anyone can visit — not just people with a PartyRock account.

This tutorial walks you through every single step, with no coding experience required.
By the end, your app will be live on the internet, powered by real AWS services,
protected with real authentication (Cognito or a Lambda authorizer), a usage plan for quota, an AWS Budget alert, and served over HTTPS only.

---

## What Is Actually Happening

PartyRock is like a sandbox. It lets you build AI apps quickly, but:
- Users need a PartyRock account to use your app
- You cannot customize the look and feel
- You cannot connect it to your own domain
- AWS owns the infrastructure, not you

When we "slice" your PartyRock app, we are rebuilding the same AI logic using
real AWS services that you own and control.

```
BEFORE (PartyRock)                    AFTER (Your Real App)
─────────────────────                 ──────────────────────
PartyRock platform          →         Your own website (S3 + CloudFront)
PartyRock widgets           →         Web page with forms
PartyRock AI calls          →         AWS Lambda functions behind API Gateway (REST API)
Amazon Bedrock (hidden)     →         Amazon Bedrock (yours, scoped)
No custom domain            →         Your own URL + HTTPS
No cost controls            →         AWS Budget + usage plan + WAF rate limit
```

---

## Architecture Overview

```
User's Browser
      |  HTTPS only (HTTP redirects to HTTPS)
      v
CloudFront (CDN + HTTPS, Origin Access Control)
      |
      v
S3 Bucket (private, Block Public Access ON; index.html)
      |  fetch() calls with a Cognito / authorizer token
      v
API Gateway REST API (usage plan for quota, WAF rate limit)
      |
      v
Lambda (Python, execution role scoped to exact model ARNs)
      |
      +-- text-generation widgets  -->  Bedrock (Claude Haiku 4.5)
      +-- chatbot widgets          -->  Bedrock (Claude Haiku 4.5) + DynamoDB history (TTL)
      +-- image-generation widgets -->  Bedrock (Nova Canvas)

Supporting services:
  DynamoDB    -->  Chat session history (chatbot apps)
  CloudWatch  -->  Logs (set a retention period)
  AWS Budgets -->  Spend alert (required)
  IAM Role    -->  Scoped to the exact model / inference-profile ARNs you use
```

> 💡 **Region:** this tutorial uses **ap-southeast-5 (Malaysia)**. Lambda Function URLs are
> not available there, so the app uses an API Gateway **REST API** + Lambda. The IAM Identity
> Center / Kiro login region stays **ap-southeast-1 (Singapore)**; that is only the sign-in region.
> The REST API integration timeout is 29 seconds by default (it can be raised on request).
> *Last verified: 2026-12.*

---

## Choose Your Path

### Path A — Personal AWS Account
Create your own AWS account. Full control, permanent deployment, low cost at personal scale (Bedrock is pay-per-use, no free tier).
Requires a credit card for sign-up.

### Path B — AWS Lab / Sandbox Environment
Using AWS Skill Builder, Vocareum, AWS Academy, or an event/workshop sandbox?
No account creation needed — credentials are provided for you.
App works during the lab session only.
See `02b-sandbox-environment.md` for the sandbox-specific steps.

---

## The 6 AWS Services You Will Use

| Service | What it does | Plain English |
|---|---|---|
| Amazon Bedrock | Runs the AI (Claude Haiku 4.5) | The brain |
| AWS Lambda | Runs your code (Python) | The worker |
| API Gateway (REST API) | Connects website to Lambda | The door |
| Amazon S3 | Hosts your website files | The shelf |
| CloudFront | Delivers your site over HTTPS | The secure courier |
| GitHub Actions | Deploys everything automatically | The robot helper |

---

## Realistic Time Estimates

| # | Section | Realistic Time | Notes |
|---|---|---|---|
| 0 | App Planner — generate your Kiro prompt | 15 min | Do this first |
| 1 | Read your PartyRock app widgets | 10 min | |
| 2 | Set up your AWS account | 20 min | Path A only |
| 2b | Sandbox environment guide | 20 min | Path B only |
| 3 | Bedrock models + use case form, tighten IAM | 25 min | |
| 4 | Create a GitHub account and repository | 10 min | |
| 5 | Upload code + security + UX improvements | 25 min | |
| 6 | Set up GitHub Actions OIDC (no long-lived keys) | 15 min | Path B: deploy with `sam deploy` instead |
| 7 | Deploy + usage plan + log retention | 25 min | |
| 8 | Visit, test, and monitor your live app | 20 min | |
| 9 | CloudFront hardening, custom domain, WAF, advanced features | 20–45 min | HTTPS is required |
| 10 | Update your app after it's live | 5 min | |
| 11 | Delete your app (cleanup) | 5 min | Optional |

Total estimated time: **~2 hours** for the full tutorial (redeploy to a new sandbox: ~20–30 min; local version: ~10 min)

---

## Realistic Cost Estimate

| Usage level | Monthly cost |
|---|---|
| Personal app, <100 requests/day | Cents per month (Bedrock is pay-per-use) |
| Small audience, ~1,000 requests/day | ~$1–3/month |
| Medium audience, ~10,000 requests/day | ~$10–20/month |
| High traffic, ~100,000 requests/day | ~$80–150/month |

The main cost driver is Bedrock (pay-per-token; the figures above are rough estimates, check current model pricing).
Lambda, API Gateway, and S3 are small at personal-app scale. If you add WAF: web ACL ≈ $5/month + $1/month per rule + per-request charges.

> ⚠️ **Required:** create a $5–10 AWS Budget with an email alert (Step 2.11) before deploying anything. *Last verified: 2026-12.*

---

## Before You Start

You need:
- [ ] A PartyRock app you want to convert
- [ ] An email address (for GitHub account)
- [ ] A web browser (Chrome or Firefox recommended)
- [ ] **Path A only:** A credit card (Bedrock is pay-per-use; set a Budget)
- [ ] **Path B only:** Access to your lab/sandbox environment credentials panel

---

## Quick Reference — What Each Step Covers

**Step 0 — App Planner:** Fill in your PartyRock app details → get a ready-to-paste Kiro prompt and spec plan. Do this before writing any code.

**Step 1 — Read Widgets:** Open each widget's edit panel in PartyRock and write down the exact settings. These become your Lambda prompts.

**Step 2 — AWS Account:** Create account, enable MFA, create a Budget, create a least-privilege deploy role (OIDC). Plan throttling and concurrency limits.

**Step 3 — Bedrock + IAM + Monitoring:** Confirm models (auto-enabled on first use; Anthropic needs the one-time use case form), scope IAM to the exact model ARNs.

**Step 4 — GitHub:** Create account and repository.

**Step 5 — Upload + Harden:** Upload files, add input protection, requirements.txt, favicon, markdown rendering (sanitized with DOMPurify), character counters.

**Step 6 — Credentials:** Configure GitHub Actions OIDC (role to assume, no access keys). Keep the app repo **private** and never commit keys.

**Step 7 — Deploy + Protect:** Run deployment, usage plan (quota only, not authentication), Lambda concurrency, log retention, optional staging.

**Step 8 — Test + Monitor:** Test all features, check logs, check the Budget, understand slow responses.

**Step 9 — Production-Ready:** Harden CloudFront (S3 REST origin + OAC, HTTPS redirect), optional custom domain, WAF rate limit, DynamoDB chat persistence with TTL, large file uploads.

**Step 10 — Update Your App:** How to make changes and redeploy after your app is live.

**Step 11 — Delete Your App:** How to cleanly remove all AWS resources when you no longer need the app.
