# GitHub Push Guide for Market Intelligence Reports

Common scenarios and solutions when pushing reports to GitHub.

## Scenario 1: Fresh Repository (No Remote History)

```bash
# First time pushing to a new repo
git init
git branch -M main
git remote add origin https://github.com/USER/REPO.git
git add .
git commit -m "Initial commit"
git push -u origin main
```

## Scenario 2: Existing Repo with Remote History (Divergent Branches)

When the remote has commits you don't have locally:

```bash
# Pull remote history, allowing unrelated histories
git pull origin main --allow-unrelated-histories
# Resolve any conflicts if needed
git add .
git commit -m "Merge remote changes"
git push -u origin main
```

## Scenario 3: Force Push (Overwrite Remote)

**Use with caution** — only when you intentionally want to replace remote history:

```bash
git push -u origin main --force
```

## Scenario 4: File Already Staged but "No Changes to Commit"

If `git diff --cached --quiet` returns success (exit code 0) but you know there are changes:

```bash
# Check actual status
git status
# If files show as "new file" or "modified" under "Changes to be committed",
# the diff check was wrong — just commit directly
git commit -m "Your message"
git push -u origin main
```

## push_to_github.py Script Behavior

| Situation | Script Behavior | Manual Fix |
|-----------|----------------|------------|
| Fresh repo, no remote | Works (inits, adds remote, pushes) | — |
| Repo exists, clean history | Works | — |
| Remote has divergent history | Fails with "Need to specify how to reconcile" | Run `git pull origin main --allow-unrelated-histories` first |
| Force push needed (non-fast-forward) | Attempts `--force` automatically | — |
| File staged but diff says clean | Reports "No changes to commit" | Run `git status` and `git commit` manually |

## Recommended Workflow for Market Intelligence Reports

1. **Generate report** in skill directory (or project directory)
2. **Check git status** — ensure clean or expected changes
3. **If pushing to existing repo**: `git pull origin main --allow-unrelated-histories` first
4. **Run script** with `--dry-run` to verify
5. **Run script** for actual push
6. **If script fails**: fall back to manual git commands above

## Authentication

- **HTTPS + PAT**: `gh auth login` or `git config credential.helper store`
- **SSH**: Add SSH key to GitHub account, use `--ssh` flag
- Never hardcode credentials in scripts or config files

## File Naming Convention

Use descriptive names with location and date:
- `jind-126102-report.md` (pin code + location)
- `panchkula-residential-analysis.md`
- `gurgaon-sector-84-investment-brief.md`

Avoid generic names like `report.md` or `analysis.md`.