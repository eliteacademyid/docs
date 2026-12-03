# Step 3 — Bedrock Models and Permissions

Amazon Bedrock is the AWS service that runs the AI in your app.
The old **Model access** page is retired. Serverless models are enabled automatically the
first time you use them. Anthropic (Claude) models need a one-time **use case details** form.
Bedrock is pay-per-use; there is no free tier.

> *Last verified: 2026-12.*

---

## Before You Start This Step

- [ ] You have completed Step 2 (account, MFA, Budget)
- [ ] You are signed in to the AWS Console
- [ ] You are in **ap-southeast-5 (Malaysia)** unless your coach says otherwise

---

## 3.1 Open Amazon Bedrock

1. In the AWS Console search bar, type **Bedrock** and click **Amazon Bedrock**
2. If you see a welcome screen, click **Get started**

---

## 3.2 Make Sure You Are in the Right Region

Use **ap-southeast-5 (Malaysia)** for this tutorial. The IAM Identity Center / Kiro sign-in
region stays **ap-southeast-1 (Singapore)**; that is only where you log in.

Sandbox accounts usually allow ap-southeast-5, ap-southeast-1, ap-southeast-3, us-east-1 and
us-west-2. Check with your coach. Other regions are blocked and API calls will fail.

---

## 3.3 Fill In the Anthropic Use Case Form (One Time)

1. In the left sidebar, click **Model catalog**
2. Open an Anthropic model (for example **Claude Haiku 4.5**)
3. If asked, fill in the **use case details** form with a short description of your project
   and submit it. This is needed once per account. Approval is usually quick.
4. There is no "Manage model access" or "Access granted" step any more.

The models used in this tutorial:

| Role | Model ID |
|---|---|
| Default | `global.anthropic.claude-haiku-4-5-20251001-v1:0` |
| Fallback | `global.amazon.nova-2-lite-v1:0` |
| Optional | `global.anthropic.claude-haiku-5-5` (needs per-account enablement) |

> ⚠ **Sandbox restriction:** Opus and Sonnet models may be blocked in sandbox accounts to control
> costs. If you hit Access Denied, use the Haiku model or the Nova fallback.

---

## 3.4 Try the Model in the Bedrock Playground

1. In the left sidebar, click **Playgrounds** → **Chat**
2. Choose the model, type a prompt related to your app and click **Run**
3. If it fails with an access error, re-check the use case form and the sandbox policy

---

## 3.5 Scope the IAM Policy to the Exact Models

**Why this matters:** a policy with `foundation-model/*` or `inference-profile/global.*` lets your
Lambda call any model. Limit it to the exact model and inference-profile ARNs you use.

A `global.` model ID is an inference profile. Allow the profile in your account **and** the
underlying foundation model (in the regions the profile may route to):

```json
{
  "Effect": "Allow",
  "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
  "Resource": [
    "arn:aws:bedrock:ap-southeast-5:YOUR_ACCOUNT_ID:inference-profile/global.anthropic.claude-haiku-4-5-20251001-v1:0",
    "arn:aws:bedrock:*::foundation-model/anthropic.claude-haiku-4-5-20251001-v1:0"
  ]
}
```

Add the exact Nova 2 Lite profile and model ARNs the same way if you use the fallback. Add
`amazon.nova-canvas-v1:0` only if your app generates images.

Best done in the SAM template (see `reference-template.yaml`) so the policy is part of your code and
not edited by hand in the console. Two actions are needed: `InvokeModel` and
`InvokeModelWithResponseStream` (only if you stream).

---

## 3.6 Logs

Open **CloudWatch → Log groups** after the first request. Set a **retention period** (for example 14 days)
on your Lambda log group, or set `RetentionInDays` in the SAM template. A dashboard with Errors and
Invocations widgets is optional.

---

## ✅ Checkpoint

- [ ] Opened Amazon Bedrock in region ap-southeast-5
- [ ] Anthropic use case form submitted; model works in the Playground
- [ ] Lambda IAM policy lists only the exact model / inference-profile ARNs
- [ ] Log retention set
