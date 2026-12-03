# Step 6 — Connect GitHub Actions to AWS (OIDC)

GitHub needs permission to deploy to your AWS account. We do **not** store AWS access keys.
GitHub Actions requests a short-lived token (OpenID Connect) and assumes the least-privilege
role you created in Step 2.8.

> 🔒 No long-lived keys, no `*FullAccess` policies. Keep the repository **private** and never commit
> API keys, Bearer keys or sandbox credentials.

---

## Before You Start This Step

- [ ] You have completed Step 5 (files uploaded to your private repository)
- [ ] You have the **role ARN** from Step 2.8 (Path A)

---

## Which path are you on?

| | Path A — Personal Account | Path B — Sandbox (ISB) |
|---|---|---|
| Deploys with | GitHub Actions + OIDC role | `sam deploy` from Kiro / CloudShell with SSO credentials |
| GitHub secrets | None | None. Do not store sandbox credentials in GitHub |
| GitHub variables | `AWS_REGION`, `AWS_ROLE_ARN` | Not needed |

Path B users: skip to Step 7 and follow the sandbox guide (`02b-sandbox-environment.md`).

---

## 6.1 Open Repository Settings

1. In your GitHub repository, click **Settings**
2. Left sidebar → **Secrets and variables** → **Actions**
3. Click the **Variables** tab

---

## 6.2 Add Two Variables (Path A)

Click **New repository variable** for each:

| Variable Name | Value |
|---|---|
| `AWS_REGION` | `ap-southeast-5` |
| `AWS_ROLE_ARN` | The role ARN from Step 2.8, e.g. `arn:aws:iam::123456789012:role/partyrock-deploy` |

Neither value is sensitive, so variables are fine.

---

## 6.3 Check the Workflow

Your `.github/workflows/deploy.yml` must contain:

```yaml
permissions:
  id-token: write   # needed for OIDC
  contents: read

steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: ${{ vars.AWS_ROLE_ARN }}
      aws-region: ${{ vars.AWS_REGION }}
```

A complete example is in `reference-deploy.yml.txt`. If the workflow has `aws-access-key-id` lines,
replace them with the block above.

---

## 6.4 About the API Key

If your template creates an API Gateway **usage plan and API key**, that key only enforces a
**quota**. An API key placed in browser JavaScript is **not authentication** and **not cost control**,
because anyone can read it. Real protection is a Cognito user pool, a Lambda authorizer or IAM, plus a
WAF rate limit and your AWS Budget. API keys must be 20–128 alphanumeric characters if you set the value yourself;
letting API Gateway generate it is simpler. Never commit the key to the repository.

---

## ✅ Checkpoint

**Path A:**
- [ ] `AWS_REGION` variable set to `ap-southeast-5`
- [ ] `AWS_ROLE_ARN` variable set
- [ ] Workflow uses `role-to-assume` and has `permissions: id-token: write`
- [ ] No access keys anywhere in GitHub

**Path B (sandbox):**
- [ ] Nothing stored in GitHub; deployment is done with `sam deploy` (see sandbox guide)
