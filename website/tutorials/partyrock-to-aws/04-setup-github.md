# Step 4 — Set Up GitHub

GitHub is a website where developers store code. We will use it as the
"launch button" for your app — every time you push code to GitHub,
it automatically deploys to AWS for you.

You do not need to understand code to use GitHub for this tutorial.

---

## Before You Start This Step

- [ ] You have completed Step 3 (Bedrock models confirmed)
- [ ] You have the deploy role ARN from Step 2.8 (Path A)

> 💡 **Coming up in Step 6:** you will add two repository **variables** (`AWS_REGION`, `AWS_ROLE_ARN`).
> There are no access keys or secrets to store: GitHub Actions signs in to AWS with OIDC.

---

## 4.1 Create a GitHub Account

1. Go to [github.com](https://github.com)
2. Click **Sign up**
3. Enter your email address
4. Create a password
5. Choose a username (this will be public)
6. Verify your email address
7. On the plan selection screen, choose **Free**

---

## 4.2 Create a New Repository

A "repository" (or "repo") is like a folder on GitHub that holds your app's files.

1. After signing in, click the **+** icon in the top right corner
2. Click **New repository**

   > 📸 **Screenshot:** Top right of GitHub shows a "+" icon. Clicking it
   > shows a dropdown with "New repository" as the first option.

3. Fill in the form:
   - **Repository name:** `my-partyrock-app` (or any name you like)
   - **Description:** `My AI app sliced from PartyRock` (optional)
   - **Visibility:** Select **Private**. Never commit API keys or Bearer keys. (Private repos include free Actions minutes on the Free plan.)
   - Check **Add a README file**

4. Click **Create repository**

   > 📸 **Screenshot:** The new repository page shows a green "Create repository"
   > button at the bottom of the form.

---

## 4.3 Understand the Repository Structure

After creating the repo, you will see a page with:
- A file called `README.md`
- Tabs at the top: Code, Issues, Pull requests, Actions, Settings

   > 📸 **Screenshot:** Repository page shows the file list with README.md,
   > and tabs across the top including "Settings" on the far right.

We will use:
- **Code** tab — to upload files
- **Actions** tab — to watch deployments run
- **Settings** tab — to add the role ARN and region variables

---

## ✅ Checkpoint

Before moving on, you should have:
- [ ] GitHub account created
- [ ] New repository created
- [ ] You can see the repository page with the tabs at the top
