# Next Achievement Actions

This file contains the exact next issues and PR content to unlock the remaining GitHub badges.

## Target badges
- `Pair Extraordinaire`
- `Open Sourcerer`
- `Galaxy Brain`
- `Starstruck`
- `Community Helper`
- `Prolific Public Contributor`
- `Dependabot-related achievements`

## 1. Pair Extraordinaire

### Issue
**Title:** Good first issue: add co-author contribution guide

**Body:**
- Summary: Add a `Co-authored-by` workflow example to `CONTRIBUTING.md` and update the PR template with co-author guidance.
- Acceptance criteria:
  - `CONTRIBUTING.md` includes a section explaining how to use `Co-authored-by:` trailers.
  - `.github/PULL_REQUEST_TEMPLATE.md` includes a checklist item for co-authored PRs.
  - The change is reviewed and merged with a co-author.

### PR
**Title:** feat: add co-author contribution guide for Pair Extraordinaire

**Description:**
- Adds a `Co-authored-by` section to `.github/CONTRIBUTING.md`.
- Updates `.github/PULL_REQUEST_TEMPLATE.md` with a co-author checklist item.
- This is an achievement-focused collaboration example.

**Commit message:**
`feat: add co-author contribution guide and PR checklist`

**Co-authored-by:**
`Co-authored-by: <Collaborator Name> <collaborator@example.com>`

## 2. Open Sourcerer

### Action plan
- Pick 5 active public repositories with open issues.
- Fork them and submit one small PR each.
- Use high-value changes such as docs improvements, typo fixes, or small bugfixes.
- Track PRs in `ACHIEVEMENT_TASKS.md`.

### Example issue content for your own repo
**Title:** Good first issue: improve open-source contribution tracking

**Body:**
- Summary: Add a progress section to `ACHIEVEMENT_TASKS.md` listing the 10 target external repos.
- Acceptance criteria:
  - `ACHIEVEMENT_TASKS.md` includes 10 external repo targets.
  - Each target has a link and `status: plan`.

### PR
**Title:** docs: add external repo contribution tracker for Open Sourcerer

**Description:**
- Adds a list of 10 community repo targets to `ACHIEVEMENT_TASKS.md`.
- Provides a status field for each repo.

**Commit message:**
`docs: track Open Sourcerer external contribution targets`

## 3. Galaxy Brain

### Issue
**Title:** Good first issue: add GitHub Actions automation for achievement hub

**Body:**
- Summary: Add a GitHub Actions workflow that verifies repository structure and checks achievement files.
- Acceptance criteria:
  - `.github/workflows/achievement-ci.yml` exists and runs on PR.
  - The workflow checks for `README.md`, `GITHUB_ACHIEVEMENTS_PLAN.md`, and issue templates.
  - The workflow file is documented in `README.md`.

### PR
**Title:** feat: add achievement CI workflow for Galaxy Brain

**Description:**
- Adds an automated GitHub Actions workflow for achievement file validation.
- Documents the workflow in `README.md`.

**Commit message:**
`feat: add GitHub Actions workflow for achievement automation`

## 4. Starstruck

### Issue
**Title:** Good first issue: publish a star-worthy achievement starter project

**Body:**
- Summary: Create a small, useful repository or library and add strong README content to earn the first star.
- Acceptance criteria:
  - The repo has a clear purpose, value proposition, and description.
  - The README includes installation, usage, and contribution guidance.
  - The project is shared in one community channel without spam.

### PR
**Title:** docs: add Starstruck-ready project README and starter content

**Description:**
- Adds a polished README to `Git-Learning` or a new repo starter template.
- Ensures the repo is easy to discover and valuable to visitors.

**Commit message:**
`docs: add Starstruck project README and starter content`

## 5. Community Helper

### Action plan
- Find 5 issues in active open-source repos where you can add help.
- Post respectful answers or suggestions.
- Track each interaction and follow up.

### Example discussion post
**Title:** GitHub achievement strategy: help open-source contributors ethically

**Body:**
- Explain that you are working to unlock community-focused GitHub achievements.
- Share your process and ask for feedback on where help is most needed.
- Offer to review one issue or improve one doc in return.

## 6. Prolific Public Contributor

### Action plan
- Merge 10 public PRs within 30 days.
- Prioritize high-quality small contributions to keep the pace sustainable.
- Use `ACHIEVEMENT_TASKS.md` to mark progress.

### Example PR message
**Title:** fix: improve documentation in external repo for public contribution pace

**Description:**
- Fixes a small documentation issue in a third-party repo.
- Keeps the contribution lightweight while preserving quality.

## 7. Dependabot-related achievements

### Issue
**Title:** Good first issue: verify Dependabot configuration and add dependency manifest

**Body:**
- Summary: Confirm `.github/dependabot.yml` and add a dependency file such as `package.json` or `requirements.txt`.
- Acceptance criteria:
  - `.github/dependabot.yml` is configured correctly.
  - The repo contains at least one dependency manifest file.
  - Dependabot opens a PR within 7 days.

### PR
**Title:** chore: add dependency manifest for Dependabot and verify config

**Description:**
- Adds a sample `package.json` or `requirements.txt` so Dependabot can open update PRs.
- Confirms Dependabot configuration in `.github/dependabot.yml`.

**Commit message:**
`chore: add dependency manifest for Dependabot`

## Suggested next concrete actions
1. Create issue: `Good first issue: add co-author contribution guide`
2. Create issue: `Good first issue: add GitHub Actions automation for achievement hub`
3. Create issue: `Good first issue: verify Dependabot config and add dependency manifest`

## Command templates
```bash
git checkout achievement-plan
git add NEXT_ACHIEVEMENT_ACTIONS.md
git commit -m "docs: add next achievement actions and issue/PR guidance"
git push origin achievement-plan
```
