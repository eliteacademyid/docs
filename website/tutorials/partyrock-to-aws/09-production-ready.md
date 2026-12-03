# Step 9 — HTTPS, Custom Domain, and Advanced Features

This section covers upgrades for your app. HTTPS with a private S3 bucket is **required**; the rest are **optional extras**.

> *Last verified: 2026-12.*

---

## 9.1 HTTPS with CloudFront + Private S3 (Required)

**Why this matters:** HTTPS is required, not optional. The S3 bucket must stay **private** (Block Public
Access ON) and be read only by CloudFront through **Origin Access Control (OAC)**.

> ⚠ Use the S3 **REST endpoint** (`BUCKET.s3.ap-southeast-5.amazonaws.com`) as the origin, **not** the
> `s3-website` endpoint. OAC does not work with website endpoints, and a website endpoint needs a public bucket.

The best way is to define this in the SAM template so it is repeatable and not manual console work.
`reference-template.yaml` shows the pieces: a private bucket with Block Public Access, a CloudFront
distribution with an OAC, `ViewerProtocolPolicy: redirect-to-https`, and a bucket policy that allows only that
distribution (`AWS:SourceArn`).

If you must check or fix it by hand:

1. **S3** → your frontend bucket → **Permissions** → confirm **Block all public access** is ON
2. **CloudFront** → your distribution → **Origins** → origin domain is `BUCKET.s3.ap-southeast-5.amazonaws.com`,
   **Origin access** is **Origin access control settings** (not Public)
3. **Behaviors** → **Viewer protocol policy** = **Redirect HTTP to HTTPS**; allowed methods **GET, HEAD**
4. **S3 bucket policy** allows only CloudFront:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontOnly",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::YOUR-ACCOUNT-ID:distribution/YOUR-DISTRIBUTION-ID"
        }
      }
    }
  ]
}
```

Open `https://dXXXX.cloudfront.net`. Direct S3 URLs return Access Denied; this is correct.

### Invalidate the cache after every frontend update

CloudFront caches your files. After you upload a new `index.html`, run:

```bash
aws cloudfront create-invalidation --distribution-id YOUR_DISTRIBUTION_ID --paths "/*"
```

(The reference workflow does this automatically.)

---

## 9.2 Add a Custom Domain (Optional)

Want your app at `www.myapp.com` instead of a long CloudFront URL?

> 💡 You need to own a domain name first. You can buy one from Route 53 (~$12/year),
> Namecheap (~$10/year), or any domain registrar.

### Step 1 — Request an SSL Certificate

1. In the AWS Console, search for **Certificate Manager** and click it
2. Make sure you are in the **us-east-1** region (required for CloudFront certificates)
3. Click **Request a certificate** → **Request a public certificate** → **Next**
4. Enter your domain name (e.g., `www.myapp.com`)
   - To cover both `www.myapp.com` and `myapp.com`, click **Add another name** and add `myapp.com`
5. Select **DNS validation** → **Request**

   > 📸 **Screenshot:** The certificate request form shows a domain name field and
   > "DNS validation" selected.

6. Click on the certificate you just created
7. Click **Create records in Route 53** — this automatically proves you own the domain
8. Wait a few minutes for the status to change to **Issued**

### Step 2 — Attach the domain to CloudFront

9. Go to **CloudFront** → click your distribution → click **Edit**
10. Under **Alternate domain name (CNAME)**, click **Add item** and type your domain
11. Under **Custom SSL certificate**, select the certificate you just created
12. Click **Save changes** and wait 5–10 minutes

### Step 3 — Point your domain to CloudFront

13. In the AWS Console, search for **Route 53** and click it
14. Click **Hosted zones** → click your domain name
15. Click **Create record**
16. **Record name:** `www`
17. **Record type:** A
18. Enable the **Alias** toggle
19. **Route traffic to:** Alias to CloudFront distribution → select your distribution
20. Click **Create records**

    > 📸 **Screenshot:** The new record appears in the hosted zone with type "A"
    > and an alias pointing to your CloudFront distribution.

Your app will be live at `https://www.myapp.com` within 10–30 minutes.

---

## 9.3 Add AWS WAF for Basic Rate Limiting (Optional)

**What is WAF?** Web Application Firewall. It sits in front of your API and blocks
suspicious traffic before it reaches your Lambda functions.

The most useful basic rule is **rate limiting** — if someone sends more than 100 requests
per minute from the same IP address, WAF blocks them automatically.

> 💡 WAF is not free: a web ACL is about $5/month, plus about $1/month per rule and a per-request charge.
> Optional for a personal app, recommended if you share the app publicly. Prices last verified 2026-12.

### Step 1 — Open AWS WAF

1. In the AWS Console search bar, type **WAF** and click **AWS WAF & Shield**
2. Click **Create web ACL**

### Step 2 — Configure the web ACL

3. **Resource type:** Regional resources (API Gateway, etc.)
4. **Region:** Asia Pacific (Malaysia) ap-southeast-5
5. **Name:** `my-app-waf`
6. Click **Next**

### Step 3 — Add a rate limiting rule

7. Click **Add rules** → **Add managed rule groups**
8. Expand **Free rule groups** → enable **AWSManagedRulesCommonRuleSet**
9. Click **Add rules** → **Next**
10. Click **Add rules** → **Add my own rules and rule groups** → **Rule builder**
11. **Name:** `rate-limit-rule`
12. **Type:** Rate-based rule
13. **Rate limit:** `100` (requests per evaluation window per IP; pick a value that fits your users)
14. **Action:** Block
15. Click **Add rule** → **Next** through remaining screens → **Create web ACL**

### Step 4 — Attach WAF to your API Gateway

16. In the AWS Console, go to **API Gateway** → your API → **Stages** → `prod`
17. Click the **Web Application Firewall (WAF)** tab
18. Select your `my-app-waf` web ACL from the dropdown
19. Click **Save Changes**

    > 📸 **Screenshot:** The WAF tab on the API stage shows a dropdown. Select your
    > web ACL and click Save Changes.

---

## 9.4 Add Chat Session Persistence with DynamoDB (For Chatbot Apps)

**Who needs this:** If your app has a chatbot widget — where users have a back-and-forth
conversation with the AI — this section is for you. Without session persistence, the AI
forgets the entire conversation every time the user sends a new message.

> 💡 If your app does not have a chatbot widget, skip this section.

### Step 1 — Create a DynamoDB table

1. In the AWS Console search bar, type **DynamoDB** and click it
2. Click **Create table**
3. Fill in:
   - **Table name:** `my-app-chat-sessions`
   - **Partition key:** `session_id` (type: String)
4. Leave all other settings as default → **Create table**
5. Wait about 30 seconds for the table status to show **Active**
6. Open the table → **Additional settings** → **Time to live (TTL)** → **Enable**, attribute name `expires_at`.
   TTL does not work until it is enabled on the table. Expired items are deleted within about 48 hours, not
   exactly 24 hours, so your code must also filter out items where `expires_at` is in the past.

   > 📸 **Screenshot:** The DynamoDB create table form shows fields for table name
   > and partition key. Fill them in and click Create table.

### Step 2 — Ask Kiro to update your Lambda function

6. Open Kiro and share your chatbot Lambda function
7. Ask: *"Update this Lambda function to store and retrieve conversation history
   from a DynamoDB table called my-app-chat-sessions. Each session should be identified
   by a session_id that the frontend generates and sends with each request.
   Add a TTL attribute (expires_at, epoch seconds) so old sessions expire."*

8. Kiro updates the Lambda to:
   - Accept a `session_id` in the request
   - Look up previous messages from DynamoDB
   - Include them in the prompt to Claude
   - Save the updated conversation back to DynamoDB

### Step 3 — Give Lambda permission to use DynamoDB

9. In the AWS Console, go to **IAM** → **Roles**
10. Find your Lambda execution role (search for your app name)
11. Click **Add permissions** → **Attach policies**
12. Do **not** attach `AmazonDynamoDBFullAccess`. Add an inline policy that allows only `dynamodb:GetItem`,
    `PutItem`, `UpdateItem` on your one table's ARN. Better: define the table and this policy in the SAM template.

### Step 4 — Update the frontend to send a session ID

13. Open Kiro and share your `index.html`
14. Ask: *"Update my frontend to generate a unique session_id when the page loads
    and include it in every API request to the chat endpoint. Also add a Clear Chat
    button that resets the session."*

15. Redeploy by pushing your changes to GitHub

---

## 9.5 Large File Uploads via Presigned S3 URL (For Apps with File Upload)

**Who needs this:** If your app lets users upload files larger than about 4MB.

**How file uploads work by default:** The App Planner generates code that reads the file in the browser using the FileReader API, converts it to base64, and sends it directly in the POST request body to your API. This works for the vast majority of files:

| File type | Typical size | Works directly? |
|---|---|---|
| Photos (JPG/PNG) | 1–4MB | ✅ yes (resize larger photos) |
| PDFs | up to ~4MB | ✅ yes; larger → presigned URL |
| DOCX / PPTX | up to ~4MB | ✅ yes; larger → presigned URL |
| CSV / JSON | usually small | ✅ yes |
| Large video / raw files | 4MB+ | ❌ use presigned URL |

The Lambda payload limit is 6MB. Base64 encoding adds ~33% overhead, so original files up to about 4MB work without any changes. (API Gateway REST API also limits payloads to 10MB.)

**When you need presigned URLs:** Only if users might upload files larger than about 4MB. In that case, instead of sending the file through Lambda, the frontend gets a temporary upload link and uploads directly to S3.

> 💡 If your app only handles documents, images, and typical office files, skip this section.

### How presigned URLs work

1. User selects a file in the browser
2. Frontend asks your Lambda for a "presigned URL" — a temporary upload link
3. Lambda generates the URL and returns it (tiny, fast request)
4. Frontend uploads the file directly to S3 using that URL (bypasses Lambda entirely)
5. Lambda then processes the file from S3

### Ask Kiro to add this

1. Open Kiro and share your `infra/template.yaml` and your file-handling Lambda function
2. Ask: *"Add a presigned URL upload endpoint to my app. I need a Lambda function that
   generates a presigned S3 PUT URL, and update the frontend to use it for file uploads
   larger than 4MB. Store uploaded files in a new S3 bucket called my-app-uploads."*

3. Kiro will:
   - Add a new Lambda function that generates presigned URLs
   - Add a new API Gateway route (e.g. `/get-upload-url`)
   - Create a new S3 bucket for uploaded files
   - Update the frontend to use the presigned URL for large file uploads

4. Give Lambda permission to generate presigned URLs:
   - In IAM → your Lambda role → Add permissions
   - Add a policy that allows `s3:PutObject` on your uploads bucket

---

## 9.6 Staging Environment Setup

**What is a staging environment?** A second copy of your app for testing changes before
they go live. You test on staging first, then deploy to production when confident.

> 💡 If you already set this up in Step 7.7, you are done. This section is for anyone
> who skipped it and wants to add it now.

### How to create a staging environment

1. In your GitHub repository, navigate to `.github/workflows/`
2. Click **Add file** → **Create new file**
3. Name it: `deploy-staging.yml`
4. Copy the contents of `deploy.yml` into it
5. Change the stack name from `my-partyrock-app` to `my-partyrock-app-staging`
6. Change the frontend S3 bucket name to `my-app-frontend-staging`
7. Commit the file

### How to use staging

- To deploy to staging: Actions → select `deploy-staging.yml` → Run workflow
- To deploy to production: Actions → select `deploy.yml` → Run workflow
- The staging URL will be different from the production URL — check the Print URLs step

> 💡 A common workflow: make a change → deploy to staging → test it → deploy to production.
> This way your users never see broken changes.

---

## ✅ Checkpoint

Pick the sections that apply to your app:

**Recommended for everyone:**
- [ ] CloudFront (S3 REST origin + OAC, Block Public Access ON, HTTP redirects to HTTPS) working
- [ ] CloudFront cache invalidated after frontend updates

**Optional extras:**
- [ ] Custom domain connected via Route 53 and ACM
- [ ] AWS WAF web ACL created and attached to API Gateway
- [ ] DynamoDB chat sessions table created with TTL enabled (chatbot apps only)
- [ ] Presigned URL upload endpoint added (large file upload apps only)
- [ ] Staging environment workflow created
