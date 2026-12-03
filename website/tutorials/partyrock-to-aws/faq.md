# FAQ — Frequently Asked Questions

---

## Getting Started

**Q: Do I need to know how to code?**
No. This tutorial is designed for non-technical users. You use Kiro (an AI assistant)
to generate all the code, and GitHub's web interface to upload it. No coding required.

**Q: How long does this take?**
About 2 hours for the full tutorial. Redeploying to a new sandbox takes about 20–30 minutes, and the local version about 10 minutes.

**Q: How much does it cost?**
Bedrock is pay-per-use and has no free tier. For a personal app with low traffic (under 100 requests/day) expect cents per month; at 1,000 requests/day roughly $1–3/month (rough estimate, depends on model and prompt size; check current pricing). If you add WAF, a web ACL is about $5/month plus about $1/month per rule and a per-request charge. Create a $5–10 AWS Budget first (Step 2.11). Last verified: 2026-12.

**Q: What if I already have an AWS account?**
Great — skip Step 2.1–2.6 and go straight to Step 2.7 (MFA, Budget and the OIDC deploy role).

**Q: Can I use this with any PartyRock app?**
Yes. The tutorial is generic — it works for any PartyRock app with any combination
of widget types.

**Q: Can I use a different frontend framework (React, Vue) instead of plain HTML?**
Yes, but it requires more setup. The tutorial uses plain HTML/CSS/JS because it works
without any build tools and deploys directly to S3. If you want React or Vue, ask Kiro:
*"Convert my index.html to a React app and update the deploy workflow to run npm build
before uploading to S3."* This adds a build step to the GitHub Actions workflow.

---

## AWS Account

**Q: Why do I need a credit card if it's free?**
AWS requires a credit card to verify your identity and prevent abuse. Bedrock is billed per use, so set the AWS Budget in Step 2.11 to get an email if charges appear.

**Q: What is the AWS free tier?**
The AWS free tier and new-account credit offers have changed over time and do not cover Bedrock. Check the current offer on the AWS Free Tier page and do not assume your app is free.

**Q: Do I need an AWS access key for GitHub?**
No. This tutorial uses GitHub Actions OIDC with a least-privilege role (Step 2.8, Step 6), so there are no access keys. If you ever created one, delete it in IAM → Security credentials.

---

## Deployment

**Q: My deployment failed. What do I do?**
1. Click on the failed step in GitHub Actions to see the error message
2. Check the troubleshooting table in Step 7.4
3. Copy the error message and paste it into Kiro — it will help diagnose the problem

**Q: The deployment says "No changes to deploy." Is that an error?**
No — it means your app is already up to date. This is fine.

**Q: How long does deployment take?**
About 3–5 minutes for the first deployment (CloudFront can take a few more minutes). Updates are usually faster.

**Q: Can I deploy from my phone?**
Yes — GitHub's mobile website works for triggering deployments. You cannot upload files
from a phone easily, but you can trigger a re-run of an existing workflow.

**Q: My app deployed but the URL shows an error. What do I do?**
1. Check that the method authorization (Cognito / authorizer) and CORS settings are correct (Step 7.5)
2. Check CloudWatch logs (Step 8.6) for error messages
3. Make sure the Anthropic use case form is submitted and the model ARN is in the Lambda policy (Step 3)
4. After a frontend update, invalidate the CloudFront cache

---

## The App

**Q: The first request is slower. Is something wrong?**
No — this is called a "cold start." For Python it is usually under 1–2 seconds, longer with big dependencies. The model itself also takes a few seconds to answer.

**Q: My AI output shows symbols like `**bold**` instead of formatted text.**
You need to add markdown rendering. Follow Step 5.8 to add marked.js to your frontend.

**Q: The copy button doesn't work.**
Copy buttons require HTTPS. Use the CloudFront URL (Step 9.1).

**Q: My app works on desktop but not on mobile.**
The keyboard may be covering your input fields. Ask Kiro to add a CSS fix:
*"Add a CSS fix to my index.html so the keyboard does not cover input fields on mobile"*

**Q: Bedrock returned an empty response (no error, just blank).**
Check the `stopReason` in the Bedrock response (and your Lambda logs). `max_tokens` means the answer was cut off: raise `max_tokens`. `content_filtered` or a guardrail intervention means a safety filter blocked it: rephrase the prompt. Other causes are an empty prompt or an unexpected response shape in your code.

**Q: How do I change what the AI says?**
Edit the prompt in your Lambda function file. See Step 10.1 for how to update and redeploy.

---

## Security

**Q: Is my app secure?**
After completing Steps 7.5 (authentication and usage plan) and 9.1 (CloudFront), your app has:
- Real authentication (Cognito, Lambda authorizer or IAM); an API key alone is not authentication
- HTTPS (encrypted connection) with a private S3 bucket
- Input length limits (prevents abuse)
- Scoped IAM permissions (Lambda can only call your specific model)

For a personal app, this is solid. For a public app with many users, also add WAF (Step 9.3).

**Q: Can someone find my API key and abuse my app?**
Yes, if you put one in your frontend JavaScript: anyone can read it from the page source. An API key in browser code is not authentication and not cost control. Use real authentication, add WAF rate limiting (Step 9.3) and keep the AWS Budget.

**Q: Someone is spamming my app and running up my bill. What do I do?**
1. Immediately set the usage plan quota/throttle very low, or temporarily remove the API stage / disable the authorizer route
2. Add WAF rate limiting (Step 9.3) before re-enabling
3. Check your Budget and Cost Explorer; if charges are high, contact AWS Support

---

## Sandbox / Lab Environments

**Q: My sandbox lease expired and the app is gone. What do I do?**
When a lease expires the account is cleaned and resources are deleted (a Frozen lease is blocked or limited but not yet cleaned). Start a new lease and redeploy with `sam deploy` (about 20–30 minutes).

**Q: Can I make the app permanent from a sandbox?**
No — the sandbox account is cleaned at expiry (Lambda itself uses its execution role, not your temporary credentials). To make the app
permanent, you need a personal AWS account (Path A).

**Q: My lab doesn't have Claude. What model can I use?**
The Model access page is retired. Models turn on at first use; Anthropic models need the one-time use case form (Bedrock → Model catalog). Use `global.anthropic.claude-haiku-4-5-20251001-v1:0`, or the fallback `global.amazon.nova-2-lite-v1:0`, and update the model ID and IAM ARNs.

**Q: What if my PartyRock app uses a model that's not available in my region?**
Some Bedrock models are only available in certain AWS regions. If you get a "model not found"
error, check the [Bedrock model availability page](https://docs.aws.amazon.com/bedrock/latest/userguide/models-regions.html)
to see which regions support your model. You may need to change your `AWS_REGION` variable
to a region where the model is available (for sandboxes, one of ap-southeast-5, ap-southeast-1, ap-southeast-3, us-east-1, us-west-2; check with your coach).

---

## Costs and Billing

**Q: I got an unexpected AWS bill. What happened?**
The most common causes:
1. You left a billable resource running (e.g. an EC2 instance, NAT Gateway, WAF web ACL)
2. Your app received much more traffic than expected
3. You have multiple stacks deployed (staging + production)

Go to AWS Console → Billing → Cost Explorer to see which service is charging you.

**Q: How do I stop all charges immediately?**
Empty the frontend S3 bucket, then delete your CloudFormation stack (Step 11.1). This removes Lambda, API Gateway, CloudFront, DynamoDB and S3.

**Q: What is the free tier limit for Bedrock?**
Bedrock does not have a free tier: every API call costs money. At personal-app scale (a few hundred requests/month) the cost is typically under $1.

---

## Still Stuck?

1. Copy the exact error message and paste it into Kiro — describe what step you were on
2. Check the CloudWatch logs for your Lambda function (Step 8.6)
3. Re-read the troubleshooting table in Step 7.4
4. Check the AWS Service Health Dashboard at [status.aws.amazon.com](https://status.aws.amazon.com)
   to see if there is an AWS outage
