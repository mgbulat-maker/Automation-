# Automation-

Workspace for automation projects.

## Status

This repository has just been set up. There is no code yet.

## Getting started

```bash
git clone https://github.com/mgbulat-maker/Automation-.git
cd Automation-
```

## Contributing

Work happens on feature branches. Open a pull request to merge into `main`.

## Protection

This repository is public and shared by several AI tools (see `CLAUDE.md` and `AGENTS.md`).
Two layers keep it safe:

1. **Rules files and `.gitignore`.** Each tool works only on its own branch, and common secret files are ignored.
2. **Secret scan (GitHub Actions).** `.github/workflows/secret-scan.yml` runs
   [gitleaks](https://github.com/gitleaks/gitleaks) on every push and every pull request.
   It scans the full git history and fails the **Secret scan / gitleaks** check if it finds a
   password, API key, token or private key. Findings are redacted in the log.

If the scan fails, do not merge. Rotate (revoke and replace) the leaked credential first:
removing it from the code is not enough, because it stays in git history.

### Branch protection for `main` (the owner applies these)

AI tools are not allowed to change repository settings, so the owner sets these by hand.

First, make `main` the default branch: **Settings → General → Default branch → `main`**.

Then go to **Settings → Rules → Rulesets → New ruleset → New branch ruleset**:

| Setting | Value |
|---------|-------|
| Ruleset name | `protect-main` |
| Enforcement status | **Active** |
| Bypass list | Leave empty (or add only yourself, as an emergency escape hatch) |
| Target branches | **Add target → Include by pattern →** `main` |
| Restrict deletions | On |
| Block force pushes | On |
| Require linear history | Optional |
| Require a pull request before merging | On |
| ↳ Required approvals | `1` if you have a second account or collaborator, otherwise `0` (the PR is still required) |
| ↳ Dismiss stale approvals when new commits are pushed | On |
| ↳ Require conversation resolution before merging | On |
| Require status checks to pass | On |
| ↳ Require branches to be up to date before merging | On |
| ↳ Status checks | Add **`gitleaks`** (it appears in the list after the workflow has run once) |

Optionally add a second ruleset that applies **Restrict deletions** and **Block force pushes**
to `claude-code`, `claude` and `codex`, so no tool can wipe another tool's branch.

Also recommended, under **Settings → Code security**:

- **Secret scanning**: On (free for public repositories).
- **Push protection**: On. GitHub then blocks pushes that contain known secret formats before they land.
- **Dependabot alerts**: On, once there is code with dependencies.

Under **Settings → Actions → General → Workflow permissions**, choose
**Read repository contents and packages permissions**, and leave
**Allow GitHub Actions to create and approve pull requests** off.
