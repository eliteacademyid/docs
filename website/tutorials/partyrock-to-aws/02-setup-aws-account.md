# Step 2 — Set Up Your AWS Account

AWS (Amazon Web Services) is the cloud platform that will host your app.
You need an account to use it.

> ⚠ **Cost note:** Amazon Bedrock is pay-per-use and has no free tier. For a low-traffic personal app expect cents to a few dollars per month, but only if you create a Budget first (Step 2.11). New-account credit offers change; check the current AWS offer.

---

## 2.1 Create an AWS Account

1. Go to [aws.amazon.com](https://aws.amazon.com)
2. Click the orange **"Create an AWS Account"** button in the top right

   > 📸 **Screenshot:** Orange button top-right of the homepage that says "Create an AWS Account"

3. Enter your **email address** and choose an **AWS account name** (e.g. "my-ai-apps")
4. Click **Verify email address**, enter the code from your email, click **Verify**
5. Create a **root user password** — make it strong and save it somewhere safe
6. Click **Continue**

---

## 2.2 Choose Account Type

1. Select **Personal** account type
2. Fill in your name, phone number, and address
3. Click **Continue**

---

## 2.3 Add Payment Information

1. Enter your credit card details
2. AWS will charge $1 temporarily to verify the card — this is refunded
3. Click **Verify and Continue**

---

## 2.4 Verify Your Phone Number

1. Choose **Text message (SMS)**, enter your phone number, click **Send SMS**
2. Enter the 4-digit code you receive, click **Continue**

---

## 2.5 Choose a Support Plan

1. Select the **Free** support plan (the console now offers Free or Paid plans)
2. Click **Complete sign up**

---

## 2.6 Sign In to the AWS Console

1. Go to [console.aws.amazon.com](https://console.aws.amazon.com)
2. Click **Root user**, enter your email and password
3. You are now in the **AWS Management Console**

   > 📸 **Screenshot:** The AWS Console homepage shows a search bar at the top and a grid of service icons.

---

## 2.7 Secure the Root User (MFA)

1. Click your account name (top right) → **Security credentials**
2. Under **Multi-factor authentication (MFA)** → **Assign MFA device** and follow the prompts
3. Do not create access keys for the root user

---

## 2.8 Create a Least-Privilege Deploy Role for GitHub Actions (OIDC)

We do **not** create an IAM user with long-lived access keys, and we do not attach
`IAMFullAccess`, `AmazonS3FullAccess` or `AmazonBedrockFullAccess`. GitHub Actions signs in
with a short-lived token (OpenID Connect) and assumes a role that you scope to this one app.

1. IAM → **Identity providers** → **Add provider** → **OpenID Connect**
   - Provider URL: `https://token.actions.githubusercontent.com`
   - Audience: `sts.amazonaws.com`
2. IAM → **Roles** → **Create role** → **Web identity** → choose that provider
   - Restrict the trust policy `sub` condition to your repository, e.g.
     `repo:YOUR_GITHUB_USER/YOUR_REPO:ref:refs/heads/main`
3. Attach a customer-managed policy that allows only what the SAM stack needs
   (CloudFormation for this stack name, Lambda, API Gateway, DynamoDB, S3 and CloudFront for
   this app's resources, IAM role actions limited to this stack's roles). Ask Kiro to draft it,
   then review it yourself. Never attach `*FullAccess` policies.
4. Copy the role ARN. You will use it in Step 6.

A reference workflow is in `reference-deploy.yml.txt` and a reference template in `reference-template.yaml`.

> 💡 **Sandbox (ISB) users:** you usually cannot create IAM roles or identity providers in a
> sandbox account. Skip this step and deploy with `sam deploy` from Kiro or CloudShell using
> your SSO credentials (see the redeploy guide). Do not put sandbox credentials in GitHub secrets.

---

## 2.9 Do Not Create Access Keys

There is nothing to save in this step. With OIDC there is no access key ID or secret access key.
If you ever created one by mistake, delete it in IAM → Users → Security credentials.

---

## 2.10 SAM Deployment Artifacts

`sam deploy --resolve-s3` (or `sam deploy --guided`) creates and manages the artifact bucket
for you in the same region as the stack (**ap-southeast-5**). You do not need to create one by hand.
Note that `sam deploy` (not `sam build`) is the command that uploads artifacts.

---

## 2.10b Set API Gateway Throttling Limits

**What this does in plain English:** Throttling is like a bouncer at a door — it limits how many
requests can hit your app per second. Without it, a sudden spike in traffic (or someone
accidentally hammering your app in a loop) could run up your AWS bill.

We define these values in the SAM template (usage plan) and set them in Step 7.5. For now, note these target values:

- **Rate limit:** 10 requests per second
- **Burst limit:** 20 requests (short spikes allowed up to this number)

> 💡 For a personal app with a handful of users, 10 requests/second is generous.
>
> ⚠ A usage plan and API key only limit **quota**. An API key placed in browser JavaScript is
> **not authentication** and **not cost control**: anyone can read it. Protect the API with a Cognito
> user pool, a Lambda authorizer or IAM, and add a WAF rate limit and an AWS Budget (next step).

---

## 2.11 Create an AWS Budget (Required)

1. Search for **Billing and Cost Management** → **Budgets** → **Create budget**
2. Choose **Customized (advanced)** → **Cost budget** → monthly, amount **$5–10**
3. Add an email alert at 80% of actual spend and one at 100% forecasted
4. Create the budget before you deploy anything

---

## 2.12 Plan for Lambda Concurrency Limits

**What this does in plain English:** Lambda runs your backend code. "Concurrency" means how many
copies can run at the same time. By default AWS allows up to 1,000 — which sounds great,
but if something goes wrong you could accidentally use all 1,000 and get a large bill.

Setting a **reserved concurrency** of 5 per function caps your costs safely.
For a personal app, 5 simultaneous users is more than enough.

We will set this up in Step 7.5 after deployment.

> 💡 Think of it like setting a maximum on a water tap. You can always turn it up later
> if your app grows, but starting low keeps things safe and affordable.

---

## 2.13 Region

Use **ap-southeast-5 (Malaysia)** for this tutorial. Check the top-right corner of the console.
The IAM Identity Center / Kiro sign-in region stays **ap-southeast-1**; that is only where you log in.

| Setting | Value |
|---|---|
| Stack and app region | `ap-southeast-5` |
| `AWS_REGION` GitHub variable | `ap-southeast-5` |

*Last verified: 2026-12.*

---

## ✅ Checkpoint

Before moving on, you should have:
- [ ] AWS account created and verified
- [ ] Signed in to the AWS Console
- [ ] MFA enabled on the root user
- [ ] $5–10 AWS Budget with email alert created
- [ ] OIDC provider and least-privilege deploy role created (Path A), role ARN saved
- [ ] No access keys created
- [ ] Noted throttling and concurrency values for Step 7
- [ ] Region set to `ap-southeast-5`
