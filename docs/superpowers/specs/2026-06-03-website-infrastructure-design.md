# Website Infrastructure Skeleton — Design

**Date:** 2026-06-03
**Status:** Approved (design); pending implementation plan

## Goal

Stand up a real, professional website deploy pipeline and a live URL **before** committing to any particular website idea. The result is an idea-agnostic "skeleton" the user can build any kind of site into later, with the hard infrastructure plumbing already proven to work.

## Context & Constraints

- **User experience level:** Beginner. Wants to learn and be guided step-by-step.
- **Budget:** Free tiers only. No paid services required to complete this work.
- **Existing tooling on the Mac:** `git` ✅, Homebrew ✅. Missing: Node.js/npm, GitHub CLI (`gh`), SSH key.
- **Accounts:** No GitHub account yet, no Cloudflare account yet.
- **Chosen host:** Cloudflare Pages (most generous free tier; backend, database, file storage, and at-cost domains all available later under one roof).

## Architecture

```
Your Mac                    GitHub                      Cloudflare
┌──────────────┐  git push  ┌──────────────┐  webhook   ┌──────────────────┐
│ project repo │──────────▶ │ remote repo  │──────────▶ │ Pages: builds &  │
│ (HTML files) │            │ (source of   │            │ deploys to global│
│              │            │  truth)      │            │ CDN + free SSL   │
└──────────────┘            └──────────────┘            └──────────────────┘
                                                                  │
                                                          https://<name>.pages.dev
```

Every `git push` triggers Cloudflare Pages to rebuild and republish the site to a global CDN with free SSL, within roughly a minute. This git-push-to-deploy loop is the core of the modern web workflow and the primary thing this project gets right first.

## Components

1. **Local tooling**
   - Install GitHub CLI (`gh`) via Homebrew.
   - Configure git identity (`user.name`, `user.email` → andrewconnectt@gmail.com).
   - Generate an SSH key for secure pushes to GitHub.
   - Node.js/npm intentionally deferred (not needed for a static HTML page).

2. **GitHub account + repository**
   - Create the user's GitHub account.
   - Create a repository to hold the site source (source of truth + deploy trigger).

3. **Minimal placeholder site**
   - A single clean `index.html` reading "🚧 Coming soon".
   - No framework, no build step — deploys instantly and keeps the focus on the pipeline.

4. **Cloudflare account + Pages project**
   - Create the Cloudflare account.
   - Connect a Pages project to the GitHub repo and deploy.

5. **Live URL**
   - A free `https://<name>.pages.dev` address that auto-redeploys on every push.

## Out of Scope (YAGNI — deferred until actually needed)

- ❌ Custom domain (start on the free `.pages.dev` subdomain; buy a domain later).
- ❌ Framework / Node.js build step (add when an idea calls for it).
- ❌ Backend / serverless functions.
- ❌ Database, authentication, file storage.

These are deliberately deferred. Cloudflare's ecosystem allows each to be added incrementally without rework.

## Verification / Definition of Done

The skeleton is complete when the user can, with their own eyes, confirm the full loop:

1. Edit `index.html` locally.
2. Run `git push`.
3. See the change appear at the live `.pages.dev` URL within ~1 minute.

When that round-trip succeeds, the infrastructure is proven and ready for any future website idea to be built into it.

## Next Step

Proceed to the `writing-plans` skill to produce a detailed, beginner-friendly, click-by-click implementation plan covering tooling install, account creation, repo setup, placeholder page, Cloudflare connection, and the final verification test.
