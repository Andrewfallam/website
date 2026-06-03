# Website Infrastructure Skeleton — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up a live website with a real git-push-to-deploy pipeline (GitHub → Cloudflare Pages) before committing to any specific website idea.

**Architecture:** A local git repo holds a minimal static `index.html`. Pushing to a GitHub repo triggers Cloudflare Pages to build and publish the site to a global CDN with free SSL at a `*.pages.dev` URL. No backend, database, or framework — those are added later if an idea calls for them.

**Tech Stack:** git, GitHub CLI (`gh`), Homebrew, plain HTML, Cloudflare Pages. (Node.js intentionally deferred.)

**Audience note:** The user is a beginner who wants step-by-step guidance. Steps marked **🖱️ BROWSER (user)** must be done by the user in a web browser — Claude cannot click for them. Steps marked **⌨️ TERMINAL** are shell commands. Interactive logins should be run by the user via the `! <command>` prompt prefix so output lands in the session.

---

### Task 1: Install GitHub CLI and configure git identity

**Files:** none (system tooling + global git config)

- [ ] **Step 1: Install the GitHub CLI** ⌨️ TERMINAL

```bash
brew install gh
```

Expected: Homebrew downloads and installs `gh`. Finishes with a `🍺` summary line. (If already installed, brew says so — that's fine.)

- [ ] **Step 2: Verify gh installed**

```bash
gh --version
```

Expected: prints something like `gh version 2.x.x`.

- [ ] **Step 3: Set your git name and email** ⌨️ TERMINAL

Replace the name with what you want shown on your commits (your real name or a nickname is fine). Email is already known.

```bash
git config --global user.name "Drew"
git config --global user.email "andrewconnectt@gmail.com"
git config --global init.defaultBranch main
```

Expected: no output (silence means success).

- [ ] **Step 4: Verify git config**

```bash
git config --global --list
```

Expected: output includes `user.name=Drew`, `user.email=andrewconnectt@gmail.com`, and `init.defaultbranch=main`.

---

### Task 2: Create your GitHub account

**Files:** none (browser account creation)

- [ ] **Step 1: Sign up for GitHub** 🖱️ BROWSER (user)

1. Go to **https://github.com/signup**
2. Enter email: `andrewconnectt@gmail.com`
3. Create a password and pick a **username** (this becomes part of your URLs — pick something you like; lowercase, no spaces).
4. Complete the verification puzzle and submit.

- [ ] **Step 2: Verify your email** 🖱️ BROWSER (user)

1. Open the email from GitHub.
2. Enter the verification code GitHub asks for.

Expected: you land on your logged-in GitHub home page.

- [ ] **Step 3: Note your username**

Write down your GitHub username — you'll see it in the URL `https://github.com/<your-username>`. We'll use it shortly.

---

### Task 3: Authenticate the GitHub CLI (this also creates your SSH key)

**Files:** none (creates `~/.ssh/` key + GitHub auth token)

- [ ] **Step 1: Log in to GitHub from the terminal** ⌨️ TERMINAL (interactive — run via `! gh auth login`)

Run:

```bash
gh auth login
```

Answer the prompts exactly like this (use arrow keys + Enter):

1. *What account?* → **GitHub.com**
2. *Preferred protocol?* → **SSH**
3. *Generate a new SSH key?* → **Yes** (press Enter to accept the default file, leave passphrase empty by pressing Enter)
4. *Title for the SSH key?* → press Enter to accept the default
5. *How to authenticate?* → **Login with a web browser**
6. Copy the one-time code it shows, press Enter — a browser opens. Paste the code and click **Authorize**.

Expected: terminal ends with `✓ Logged in as <your-username>`.

- [ ] **Step 2: Verify authentication**

```bash
gh auth status
```

Expected: shows `✓ Logged in to github.com account <your-username>` and `✓ Git operations protocol: ssh`.

---

### Task 4: Create the placeholder site and make your first commit

**Files:**
- Create: `/Users/drew/Desktop/Claude/Website/index.html`
- Create: `/Users/drew/Desktop/Claude/Website/.gitignore`
- (Already present: `docs/superpowers/specs/...` and `docs/superpowers/plans/...` — these get committed too.)

- [ ] **Step 1: Create the placeholder page** ⌨️ TERMINAL

Create `/Users/drew/Desktop/Claude/Website/index.html` with this exact content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Coming soon</title>
  <style>
    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: -apple-system, system-ui, sans-serif;
      background: #0f172a;
      color: #e2e8f0;
    }
    .card { text-align: center; }
    h1 { font-size: 2.5rem; margin: 0 0 0.5rem; }
    p { color: #94a3b8; margin: 0; }
  </style>
</head>
<body>
  <div class="card">
    <h1>🚧 Coming soon</h1>
    <p>Something is being built here.</p>
  </div>
</body>
</html>
```

- [ ] **Step 2: Create a .gitignore** ⌨️ TERMINAL

Create `/Users/drew/Desktop/Claude/Website/.gitignore` with this content (keeps macOS clutter out of the repo):

```gitignore
.DS_Store
node_modules/
```

- [ ] **Step 3: Initialize the git repository** ⌨️ TERMINAL

```bash
cd /Users/drew/Desktop/Claude/Website && git init
```

Expected: `Initialized empty Git repository in /Users/drew/Desktop/Claude/Website/.git/`

- [ ] **Step 4: Stage and commit everything** ⌨️ TERMINAL

```bash
cd /Users/drew/Desktop/Claude/Website && git add -A && git commit -m "Initial commit: placeholder site + design docs"
```

Expected: a commit summary listing `index.html`, `.gitignore`, and the two `docs/...` markdown files.

- [ ] **Step 5: Verify the commit**

```bash
cd /Users/drew/Desktop/Claude/Website && git log --oneline && git branch --show-current
```

Expected: one commit line with your message, and the branch name `main`.

---

### Task 5: Publish the repo to GitHub

**Files:** none (creates remote repo + pushes)

- [ ] **Step 1: Create the GitHub repo and push** ⌨️ TERMINAL

This creates a repo named `website` on GitHub, links it as `origin`, and pushes your commit:

```bash
cd /Users/drew/Desktop/Claude/Website && gh repo create website --public --source=. --remote=origin --push
```

Expected: ends with `✓ Created repository <your-username>/website on GitHub` and push output ending in `branch 'main' set up to track 'origin/main'`.

- [ ] **Step 2: Verify it's on GitHub** ⌨️ TERMINAL

```bash
cd /Users/drew/Desktop/Claude/Website && git remote -v && gh repo view --web
```

Expected: `origin` points at `github.com:<your-username>/website`, and a browser opens showing your repo with `index.html` listed.

---

### Task 6: Connect Cloudflare Pages and deploy

**Files:** none (browser dashboard setup)

- [ ] **Step 1: Create a Cloudflare account** 🖱️ BROWSER (user)

1. Go to **https://dash.cloudflare.com/sign-up**
2. Sign up with `andrewconnectt@gmail.com` and a password.
3. Verify your email via the link Cloudflare sends.

- [ ] **Step 2: Start a new Pages project** 🖱️ BROWSER (user)

1. In the Cloudflare dashboard left sidebar, click **Workers & Pages**.
2. Click **Create**, then the **Pages** tab, then **Connect to Git**.
3. Click **Connect GitHub** and authorize Cloudflare. When asked which repos, choose **Only select repositories → `website`** (or "All repositories"), then **Install & Authorize**.

- [ ] **Step 3: Select the repo and set build settings** 🖱️ BROWSER (user)

1. Back in Cloudflare, select the **`website`** repository, click **Begin setup**.
2. Set these build settings:
   - **Project name:** `website` (this becomes your URL — you can change it)
   - **Production branch:** `main`
   - **Framework preset:** `None`
   - **Build command:** leave **empty**
   - **Build output directory:** `/`
3. Click **Save and Deploy**.

- [ ] **Step 4: Wait for the first deploy** 🖱️ BROWSER (user)

Expected: a build log runs for ~30–60 seconds and finishes with **Success**. Cloudflare shows a link like `https://website-xyz.pages.dev` (or `https://website.pages.dev`).

- [ ] **Step 5: Verify the live site** 🖱️ BROWSER (user)

1. Click your `*.pages.dev` link.
2. Expected: a dark page reading **🚧 Coming soon / Something is being built here.**
3. Note the padlock 🔒 in the address bar — that's the free SSL working.

Write down your live URL. This is your website's permanent free address.

---

### Task 7: Verify the magic conveyor belt (Definition of Done)

This proves the whole pipeline: a local edit → push → auto-deploys live.

**Files:** Modify `/Users/drew/Desktop/Claude/Website/index.html`

- [ ] **Step 1: Make a visible change** ⌨️ TERMINAL

In `/Users/drew/Desktop/Claude/Website/index.html`, change the line:

```html
    <p>Something is being built here.</p>
```

to:

```html
    <p>The pipeline works. 🎉</p>
```

- [ ] **Step 2: Commit and push the change** ⌨️ TERMINAL

```bash
cd /Users/drew/Desktop/Claude/Website && git add index.html && git commit -m "Test deploy pipeline" && git push
```

Expected: push output ends with `main -> main`.

- [ ] **Step 3: Watch it auto-deploy** 🖱️ BROWSER (user)

1. In Cloudflare → **Workers & Pages → website → Deployments**, you'll see a new deployment appear and run automatically (you did not click deploy — the push triggered it).
2. Wait ~1 minute for it to reach **Success**.

- [ ] **Step 4: Verify the change is live** 🖱️ BROWSER (user)

1. Refresh your `*.pages.dev` URL (use Cmd+Shift+R for a hard refresh).
2. Expected: the page now reads **The pipeline works. 🎉**

✅ **When you see that, the infrastructure skeleton is complete.** You have a live site and a professional deploy pipeline. Any future idea gets built into this repo and ships the same way: edit → commit → push → live.

---

## Self-Review (against the spec)

**Spec coverage:**
- Local tooling (gh, git config, SSH key) → Tasks 1 & 3 ✅
- GitHub account + repo → Tasks 2 & 5 ✅
- Minimal placeholder `index.html` → Task 4 ✅
- Cloudflare account + Pages project → Task 6 ✅
- Live `.pages.dev` URL → Task 6 Step 5 ✅
- Verification loop (edit → push → live in ~1 min) → Task 7 ✅
- Out-of-scope items (custom domain, framework/Node, backend, DB) → not included, as intended ✅
- Spec's note that the design doc gets committed during implementation → Task 4 Step 4 commits the `docs/` folder ✅

**Placeholder scan:** No TBD/TODO. The only user-specific value is the git `user.name` (Task 1 Step 3) and GitHub username (chosen in Task 2), both explicitly flagged — these are personal data, not plan gaps.

**Consistency:** Repo name `website` used consistently in Tasks 5 and 6. Branch `main` set in Task 1, created in Task 4, referenced in Tasks 5–7. `index.html` path identical across Tasks 4 and 7.
