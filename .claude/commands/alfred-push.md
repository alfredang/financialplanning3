---
description: Security-scan, then push to GitHub with README, About section, GitHub Pages deploy and CI/CD
argument-hint: <github-repo e.g. owner/repo or https://github.com/owner/repo> [public|private]
allowed-tools: Bash, PowerShell, Read, Write, Edit, Glob, Grep
---

# alfred-push

Publish this project to GitHub, end to end.

**Repo info from the user:** `$ARGUMENTS`

If `$ARGUMENTS` is empty, ask the user for the GitHub repo (`owner/repo` or full URL) and whether it should be public or private. Don't guess. Default visibility is **public**, because free GitHub Pages needs a public repo.

Do the steps in the order below. The security scan comes **first**: nothing goes to the internet until it passes. Stop and report if any step fails. Don't skip a step without saying so.

---

## Step 0: Preflight

1. Check that `git` and `gh` are installed, and run `gh auth status`. If `gh` is not signed in, tell the user to run `gh auth login` and stop.
2. Parse the repo info into `OWNER` and `REPO`. Accept `owner/repo`, `https://github.com/owner/repo(.git)` or `git@github.com:owner/repo.git`.
3. If the folder is not a git repo, run `git init -b main`.
4. Run `git status` and `git remote -v`. If `origin` already points to a **different** repo, ask before changing it.
5. Read `CLAUDE.md` (if present) and the project files to learn what the project is and how it builds. You need this for the README, About text and Pages workflow.

## Step 1: Security scan (blocking)

Make sure nothing sensitive gets uploaded. Scan **everything that would be pushed**: tracked files, untracked files that are not ignored, and **git history** (`git log -p --all`) if the repo already has commits.

1. **Secret scanners, if available.** Run `gitleaks detect --source . --verbose` (and `gitleaks detect --log-opts="--all"` for history) or `trufflehog filesystem .`. If neither is installed, do the manual scan below. Don't install tools without asking.
2. **Manual pattern scan** with Grep across the files to be pushed (case-insensitive where it makes sense):
   - Private keys: `-----BEGIN (RSA |EC |OPENSSH |DSA |PGP )?PRIVATE KEY`
   - Cloud keys: `AKIA[0-9A-Z]{16}`, `AIza[0-9A-Za-z_-]{35}`, `xox[baprs]-`, `ghp_`, `gho_`, `github_pat_`, `sk-[A-Za-z0-9]{20,}`, `sk-ant-`, `hf_[A-Za-z0-9]{30,}`, `SG\.`, `sk_live_`, `rk_live_`
   - Generic: `(api[_-]?key|secret|token|passw(or)?d|client[_-]?secret|auth)\s*[:=]\s*['"][^'"]{8,}`
   - Connection strings: `(postgres|mysql|mongodb(\+srv)?|redis|amqp)://[^ ]*:[^ ]*@`
   - JWTs: `eyJ[A-Za-z0-9_-]{10,}\.eyJ`
3. **Sensitive files.** Flag any of these if they would be pushed: `.env*` (except `.env.example`), `*.pem`, `*.key`, `*.p12`, `*.pfx`, `id_rsa*`, `*.keystore`, `credentials*.json`, `service-account*.json`, `.npmrc`/`.pypirc` with tokens, `.claude/settings.local.json`, `*.sqlite`/`*.db` dumps, `.playwright-mcp/`, `node_modules/`, large binaries (> 50 MB).
4. **Personal data.** Look for real email addresses, phone numbers, home addresses, NRIC/SSN-style IDs or client data that should not be public. Placeholder or business-contact details the site is meant to show are fine, but list them so the user can confirm.
5. **`.gitignore`.** Create or update it to cover what you found plus common junk: `.env`, `.env.*`, `!.env.example`, `*.pem`, `*.key`, `node_modules/`, `.DS_Store`, `Thumbs.db`, `.playwright-mcp/`, `.claude/settings.local.json`, `__pycache__/`, `*.log`.
6. **Results:**
   - **Clean:** say so briefly and continue.
   - **Found in working files:** stop. Show each finding (file, line, the matched type, never the full secret value). Fix by moving secrets to env vars / ignored files, or ask the user. Re-scan before going on.
   - **Found in git history:** stop. Tell the user the secret must be **rotated** and the history rewritten (e.g. `git filter-repo`). Don't rewrite history or force-push without explicit approval.

## Step 2: README

Create `README.md`, or update it if one exists (keep the user's own sections and wording, and fix anything out of date). Include:

- Project title and a one-line description
- Live site link: `https://OWNER.github.io/REPO/` (lowercase owner)
- Deploy status badge: `![Deploy](https://github.com/OWNER/REPO/actions/workflows/deploy.yml/badge.svg)`
- Features / what the project does
- Tech stack
- Project structure (short)
- How to run locally
- How to customise / configure (key settings, e.g. `EDIT ME` markers or config objects if the project has them)
- Deployment (GitHub Actions → GitHub Pages, triggered on push to `main`)
- License line, only if a LICENSE file exists or the user asks for one

Keep it accurate to the actual code. Don't invent features.

## Step 3: CI/CD via GitHub Actions

Create or update `.github/workflows/deploy.yml` so that every push to `main` (plus manual `workflow_dispatch`) builds and deploys to GitHub Pages.

- Use the official Pages actions: `actions/checkout@v4`, `actions/configure-pages@v5`, `actions/upload-pages-artifact@v3`, `actions/deploy-pages@v4`.
- Permissions: `contents: read`, `pages: write`, `id-token: write`. Concurrency group `pages`.
- **Static site with no build:** copy only the files the site needs into `_site/` and upload that, so repo files like `CLAUDE.md`, `.claude/` or `.github/` are not published.
- **Project with a build step** (`package.json` etc.): add setup (e.g. `actions/setup-node@v4` with cache), `npm ci`, any existing lint/test scripts, then build, and upload the build output folder. Set the base path to `/REPO/` if the framework needs it.
- If a valid workflow already exists, keep it and only fix what is wrong.

## Step 4: Commit and push

1. `git add` the relevant files. Check `git status` and confirm no file flagged in Step 1 is staged.
2. Commit with a clear message, ending with the attribution lines the session requires.
3. If the remote repo doesn't exist, create it: `gh repo create OWNER/REPO --public --source=. --remote=origin` (or `--private` if the user asked). Otherwise add or set `origin` to `https://github.com/OWNER/REPO.git`.
4. `git push -u origin main`. Never force-push without explicit approval. If the push is rejected because the remote has commits, stop and ask (pull/rebase vs. other).

## Step 5: Enable GitHub Pages (source: GitHub Actions)

```bash
gh api -X POST repos/OWNER/REPO/pages -f build_type=workflow \
  || gh api -X PUT repos/OWNER/REPO/pages -f build_type=workflow
```

Then trigger or watch the deploy:

```bash
gh run list --workflow=deploy.yml --limit 1
gh run watch <run-id> --exit-status
```

If the first run failed only because Pages wasn't enabled yet, re-run it with `gh workflow run deploy.yml` (or `gh run rerun <run-id>`) and watch again. Get the live URL with `gh api repos/OWNER/REPO/pages --jq .html_url`.

## Step 6: GitHub About section (with the Pages link)

Set the description, website and topics in one go:

```bash
gh repo edit OWNER/REPO \
  --description "<one-line description, max ~350 chars>" \
  --homepage "https://OWNER.github.io/REPO/" \
  --add-topic <topic1> --add-topic <topic2> ...
```

- Description: what the project is, in plain words.
- Homepage: the GitHub Pages URL from Step 5.
- Topics: 4–8 lowercase, hyphenated, relevant tags (e.g. `static-site`, `html`, `css`, `javascript`, `github-pages`, plus domain tags).

Verify with `gh repo view OWNER/REPO --json description,homepageUrl,repositoryTopics`.

## Step 7: Screenshot of the live site → README

Once the live site returns `200` (`curl -sI https://OWNER.github.io/REPO/`), capture it and show it in the README.

1. With the Playwright MCP tools: `browser_resize` to 1440×900, then `browser_navigate` to `https://OWNER.github.io/REPO/`.
2. Make sure scroll-reveal / lazy content is visible before the capture. For example, `browser_evaluate` `() => document.querySelectorAll('.reveal').forEach(e => e.classList.add('visible'))` (adapt to the project's own reveal class), and wait briefly for fonts and images.
3. `browser_take_screenshot` with `fullPage: true` and `filename: "screenshots/live-site.png"`. Read the image back and check that it shows the real page (no blank sections, cookie banners or error pages).
4. Close the browser and delete any `.playwright-mcp/` folder.
5. Add or refresh a `## Screenshot` section in `README.md` near the top: `![Screenshot of the live site](screenshots/live-site.png)`, and list `screenshots/` in the project structure.
6. Commit (`Add live site screenshot to README`, with the attribution lines) and `git push`. The Pages workflow should upload only the site files, so the screenshot appears in the README, not on the site.
7. If the user also wants the screenshot in a document (e.g. a `.docx` answer box), insert it there with `python-docx`, sized to fit the page, and render the document to check it. Don't commit that document unless asked.

If Playwright MCP isn't available, say so and skip this step. Don't install anything without asking.

## Step 8: Verify and report

1. Check the live site responds: `curl -sI https://OWNER.github.io/REPO/` should return `200` (allow a minute or two after the first deploy).
2. Run a final quick secret scan on what is now on the remote (`git ls-files` content) to confirm nothing sensitive went up.
3. Report to the user, briefly:
   - Repo URL
   - Live site URL
   - Actions run status
   - About section values set
   - Screenshot added to the README (path), or why it was skipped
   - Security scan result (clean, or what was fixed / still needs action)
   - Anything skipped or needing their attention
