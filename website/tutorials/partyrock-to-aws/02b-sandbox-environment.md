# Deploying in an AWS Sandbox (Innovation Sandbox on AWS)

This guide is for users working in a **temporary sandbox account** (for example an
Innovation Sandbox on AWS "lease") and who do not need their own AWS account.

> *Last verified: 2026-12. Check environment-specific details with your coach or sandbox admin.*

---

## How Sandbox Environments Work

When you start a lease, the platform:
1. Gives you a temporary AWS account and sign-in through IAM Identity Center (SSO)
2. Restricts what services, regions and actions you can use, and sets a budget and time limit
3. Cleans the account when the lease ends

### Lease states (Innovation Sandbox)

| State | What it means |
|---|---|
| **Active** | Account is usable. |
| **Frozen** | Budget or time limit was hit. Access is blocked or limited. Resources may still exist until the account is cleaned. |
| **Expired** | The account is cleaned and **all resources are deleted**. |

> ⚠ Your app stops working at expiry because **the account is wiped**, not because Lambda
> uses temporary credentials. Lambda always runs with its own **execution role**. To keep an
> app permanently, use a personal AWS account.

---

## What Is Different From a Personal Account

| | Personal Account | Sandbox |
|---|---|---|
| Account creation | Required | Not needed |
| App stays live | Permanently | Only until the lease expires |
| IAM roles / OIDC provider | You can create them | Usually blocked |
| Deployment | GitHub Actions with OIDC | `sam deploy` from Kiro or CloudShell with SSO credentials |
| Regions | Any | Limited set (typically ap-southeast-5, ap-southeast-1, ap-southeast-3, us-east-1, us-west-2; check with your coach) |
| Bedrock models | Any you enable | Subject to the sandbox policy |

> There is **no `LabRole`** in Innovation Sandbox. `LabRole` belongs to Vocareum / AWS Academy labs.
> If you are in one of those labs, the account may block IAM role creation; ask your instructor.

---

## Step 1 — Sign In and Pick the Region

1. Open your sandbox portal and start or open your lease, then choose the AWS access portal
2. Use **ap-southeast-5 (Malaysia)** unless your coach says otherwise. The IAM Identity Center
   login region (**ap-southeast-1**) is only the sign-in region, not where the app runs.

---

## Step 2 — Check Bedrock Models

The old **Model access** page is retired. Serverless models turn on automatically the first time
you use them.

1. Open **Amazon Bedrock → Model catalog**
2. Anthropic models need the one-time **use case details** form. Fill it in once per account, then wait a minute
3. Default: `global.anthropic.claude-haiku-4-5-20251001-v1:0`. Fallback: `global.amazon.nova-2-lite-v1:0`
4. Optional: Claude Haiku 5.5 (`global.anthropic.claude-haiku-5-5`), if enabled for your account

If a model is not allowed by the sandbox policy, use the fallback. Do not rely on Claude Instant,
Titan Text Express or Claude 3 models; they are legacy and may be unavailable.

---

## Step 3 — Deploy With `sam deploy`

Do **not** store sandbox credentials in GitHub secrets. They are short-lived and the pattern is fragile.

1. In Kiro or AWS CloudShell, sign in with SSO and confirm with `aws sts get-caller-identity`
2. From your project folder:
   ```bash
   sam build
   sam deploy --guided --region ap-southeast-5 --resolve-s3 --capabilities CAPABILITY_IAM
   ```
   `sam build` only packages. `sam deploy` uploads the artifacts and creates the stack.
3. If the sandbox blocks IAM role creation (`AccessDenied: iam:CreateRole`), ask your coach which
   pre-approved role your Lambda may use and pass it as a parameter. Do not guess a role name.
4. The SAM template creates the S3 bucket (private, Block Public Access on), CloudFront with
   Origin Access Control, the REST API and Lambda. See `reference-template.yaml`.

---

## Step 4 — Visit Your Live App

Open the CloudFront HTTPS URL from the stack outputs. HTTP redirects to HTTPS.
After you change the frontend, upload it to the bucket and **invalidate the CloudFront cache**.

---

## Step 5 — Optional: Session Expiry Warning

Ask Kiro to add a banner that counts down to your lease end time (shown in your sandbox portal).
Set the duration to match your lease.

---

## Sandbox-Specific Errors and Fixes

| Error | Fix |
|---|---|
| `ExpiredToken` / `ExpiredTokenException` | SSO session expired. Sign in again. |
| `AccessDenied: iam:CreateRole` | Ask your coach for an approved role, or a template variant that does not create roles. |
| `AccessDenied: bedrock:InvokeModel` | The model or inference profile is not allowed. Use the fallback model. |
| Model needs use case details | Fill the form in Bedrock → Model catalog. |
| `BucketAlreadyExists` | Let SAM name the bucket, or add random characters. |
| Region not allowed | Use one of the allowed regions listed by your coach. |

---

## Teardown

When the lease expires the account is cleaned and everything is deleted. To remove the app earlier:

1. Empty the frontend S3 bucket first (a bucket with objects cannot be deleted by CloudFormation)
2. `sam delete --stack-name my-partyrock-app --region ap-southeast-5`
3. Delete leftover CloudWatch log groups if you wish

---

## ✅ Checkpoint

- [ ] Signed in with SSO; region ap-southeast-5 selected
- [ ] Bedrock use case form completed; model confirmed
- [ ] Stack deployed with `sam deploy` (no keys stored in GitHub)
- [ ] CloudFront HTTPS URL tested
- [ ] (Optional) Expiry banner added
- [ ] (Optional) Stack deleted when done
