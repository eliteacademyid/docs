# Step 7 — Run the Deployment

Now we trigger the deployment. GitHub Actions will automatically:
1. Connect to your AWS account
2. Package your Lambda functions
3. Create all the AWS services
4. Upload your website to S3
5. Give you a live URL

This takes about 3–5 minutes.

---

## Before You Start This Step

- [ ] You have completed Step 6 (OIDC role and variables set; Path B: you deploy with `sam deploy`)
- [ ] You are signed in to the AWS Console in a separate browser tab (needed for Steps 7.5 and 7.6)

---

## 7.1 Trigger the Deployment

1. In your GitHub repository, click the **Actions** tab
2. In the left sidebar, click your workflow name (e.g. "Deploy Health Tracker")
3. Click the **Run workflow** button on the right side

   > 📸 **Screenshot:** Right side shows a "Run workflow" dropdown button.
   > Click it, then click the green "Run workflow" button in the popup.

4. Click the green **Run workflow** button in the popup

---

## 7.2 Watch the Deployment Run

1. Refresh the page — a new row appears with a yellow spinning circle
2. Click that row, then click the **deploy** job

   > 📸 **Screenshot:** The job detail page shows steps checking off one by one:
   > ✅ Checkout → ✅ Configure AWS credentials → ✅ Setup SAM CLI →
   > 🔄 SAM Build → ⬜ SAM Deploy → ⬜ Upload frontend → ⬜ Print URLs

3. Wait for all steps to show a green ✅ checkmark

---

## 7.3 What Each Step Does

| Step | What is happening |
|---|---|
| Checkout | Downloads your code files |
| Configure AWS credentials | Connects to your AWS account |
| Setup SAM CLI | Installs the deployment tool |
| SAM Build | Packages your Lambda functions (does not upload) |
| SAM Deploy | Uploads the artifacts and creates Lambda, API Gateway REST API, DynamoDB, the private S3 bucket and CloudFront (OAC) |
| Upload frontend | Copies your website to S3 with the correct API URL, then **invalidates the CloudFront cache** |
| Print URLs | Shows you the live links |

---

## 7.4 If Something Goes Wrong

Click the failed step to expand it and read the error. Common fixes:

| Error message | Fix |
|---|---|
| `Credentials could not be loaded` / `Not authorized to perform sts:AssumeRoleWithWebIdentity` | Check `AWS_ROLE_ARN`, the `permissions: id-token: write` block and that the role trust policy `sub` matches your repo and branch |
| `Access denied` | The deploy role is missing a specific action. Read the error, add only that action to the role policy (do not attach `*FullAccess`) |
| `Model not found` / `AccessDeniedException` on the model | Go back to Step 3: submit the Anthropic use case form and confirm the exact model / inference-profile ARN is in the Lambda policy |
| `Stack already exists` | Fine — the stack may have still deployed successfully |
| `ExpiredToken` | Path B: SSO session expired. Sign in again and rerun `sam deploy` |
| `AccessDenied: iam:CreateRole` | Path B: the sandbox blocks role creation. Ask your coach for an approved role or template variant |
| `CAPABILITY_IAM` error | Ensure deploy.yml has `--capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM` (both flags) |
| `samconfig.toml` version error | Delete `samconfig.toml` — it causes version key errors in CI. All config goes in `deploy.yml`. |
| `No changes to deploy` | Fine — your stack is already up to date |

---

## 7.5 After Deployment — Authentication, Quota and Cost Controls

**What this does:** Your API must not be open to everyone. Be clear about what each control does:

- **Real authentication:** a Cognito user pool, a Lambda authorizer or IAM. This is what decides who may call the API.
- **Usage plan + API key:** a **quota and throttle** tool only. An API key in browser JavaScript is
  **not authentication** and **not cost control**, because anyone can read it from the page.
- **WAF rate limit** (Step 9) and the **AWS Budget** (Step 2.11) limit the damage from abuse.

Ideally all of this is defined in your SAM template (see `reference-template.yaml`). To check or adjust by hand:

### Step 1 — Find your API in API Gateway

1. In the AWS Console search bar, type **API Gateway** and click it
2. Click on your REST API name (e.g. `my-app-api`)

### Step 2 — Check the Usage Plan

3. In the left sidebar, click **Usage plans** and open your plan
4. Confirm throttling **Rate 10**, **Burst 20** and a monthly **Quota** (for example 10,000 requests)
5. Confirm your stage (`prod`) is attached

### Step 3 — Make sure the API is not open

6. Open a method → **Method request** and confirm **Authorization** is set to your Cognito authorizer,
   Lambda authorizer or IAM (not `NONE`)
7. Redeploy the stage after any change

> ⚠ Do not paste the API key into a public repository. If you use an API key for quota, let API Gateway
> generate it, and treat it as public information.
> The integration timeout for a REST API is 29 seconds by default. Do not raise the Lambda timeout past that.

### Step 7 — Set Lambda Reserved Concurrency

22. In the AWS Console, search for **Lambda** and click it
23. Click on your first Lambda function
24. Click the **Configuration** tab → **Concurrency**
25. Click **Edit** → select **Reserve concurrency** → enter `5`
26. Click **Save**
27. Repeat for each Lambda function in your app

    > 📸 **Screenshot:** The Concurrency settings page shows "Reserve concurrency" selected
    > with value 5. Click Save.

    > 💡 This caps each function at 5 simultaneous executions — more than enough for a
    > personal app, and it prevents runaway costs if something goes wrong.

---

## 7.6 Log Retention and Optional Alarms

1. In **CloudWatch → Log groups**, open each Lambda log group and set **Retention** to 14 days
   (or set `RetentionInDays` in the SAM template)
2. Optional: create an alarm on Lambda **Errors** greater than 5, with an SNS email topic. Confirm the
   subscription email. An alarm on API Gateway **5XXError** works the same way

Your Budget from Step 2.11 is the required cost alert; alarms are an optional extra.

---

## 7.7 Set Up a Staging Environment (Optional)

**What is a staging environment?** A second copy of your app for testing changes before
they go live. You test on staging first, then deploy to production when confident.

### How it works

Your deployment creates a CloudFormation "stack" — a named collection of all your AWS resources.
To add staging, you deploy with a different stack name.

### Step 1 — Add a staging workflow

1. In your GitHub repository, navigate to `.github/workflows/`
2. Click **Add file** → **Create new file**
3. Name it: `deploy-staging.yml`
4. Copy the contents of your existing `deploy.yml` file and paste it in
5. Find the stack name line:
   ```yaml
   --stack-name my-partyrock-app
   ```
   Change it to:
   ```yaml
   --stack-name my-partyrock-app-staging
   ```
6. Also change the frontend S3 bucket name to something like `my-app-frontend-staging`
7. Commit the new file

   > 💡 Now you have two workflows: one for staging, one for production.
   > Trigger them independently from the Actions tab.

### Step 2 — What to do if a deployment breaks things

If you deploy a change and something breaks, CloudFormation automatically rolls back —
it undoes all the changes and returns your app to the last working state.

You do not need to do anything. You will see the stack status change to `ROLLBACK_COMPLETE`
in the CloudFormation console.

1. In the AWS Console, search for **CloudFormation**
2. Click on your stack name
3. The **Status** column shows the current state

   > 📸 **Screenshot:** The CloudFormation stacks list shows your stack with status
   > "UPDATE_COMPLETE" (green) or "ROLLBACK_COMPLETE" (red).

   > 💡 If you see `ROLLBACK_COMPLETE`, your app is back to the previous working version.
   > Fix the issue in your code, then redeploy.

---

## ✅ Checkpoint

Before moving on, you should have:
- [ ] Deployment triggered from the Actions tab
- [ ] All steps show green ✅ checkmarks
- [ ] No red ✗ errors
- [ ] API Gateway usage plan (rate 10, burst 20, monthly quota) attached to the stage
- [ ] Methods require real authorization (Cognito / authorizer / IAM), not just an API key
- [ ] Lambda reserved concurrency set to 5 per function
- [ ] Log retention set on Lambda log groups
- [ ] (Optional) CloudWatch alarms for Lambda errors and API 5xx
- [ ] (Optional) Staging workflow created
