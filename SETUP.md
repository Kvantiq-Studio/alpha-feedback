# Setup — Bootstrapping the alpha-feedback repo

Concrete commands to bring this repo from local staging into a live, configured GitHub repository with project board.

**Prerequisites:**
- `gh` CLI installed and authenticated (`gh auth status` confirms login)
- You have admin access to your target GitHub org (likely `kvantiq-studio`)
- You're inside this directory: `C:/Synapse/_alpha-feedback-repo/`

## 1. Verify gh auth

```bash
gh auth status
```

If not logged in: `gh auth login --web --scopes repo,project,read:org`

## 2. Create the public repo

```bash
gh repo create kvantiq-studio/alpha-feedback \
  --public \
  --description "Public alpha feedback channel for Kvantiq Studio. Bug reports, friction logs, feature requests, and weekly check-ins from alpha testers." \
  --homepage "https://kvantiq.studio" \
  --add-readme=false
```

Replace `kvantiq-studio` with your actual org slug if different.

## 3. Initialize the local copy as the source

```bash
git init
git branch -M main
git add .
git commit -m "chore: bootstrap alpha-feedback repo with templates and docs"
git remote add origin https://github.com/kvantiq-studio/alpha-feedback.git
git push -u origin main
```

## 4. Create the Project v2 board

```bash
gh project create \
  --owner kvantiq-studio \
  --title "Alpha v0.1 Tester Feedback"
```

This returns a project number (e.g., `#3`). Note it for the next step.

## 5. Add custom fields to the project

```bash
# Replace PROJECT_NUMBER with the number from step 4

gh project field-create PROJECT_NUMBER \
  --owner kvantiq-studio \
  --name "Severity" \
  --data-type "SINGLE_SELECT" \
  --single-select-options "Critical,Major,Minor,Friction-blocker,Friction-annoyance,Friction-noticed"

gh project field-create PROJECT_NUMBER \
  --owner kvantiq-studio \
  --name "Surface" \
  --data-type "SINGLE_SELECT" \
  --single-select-options "Web-Auth,Web-Browse,Web-Submit,Web-Leaderboard,CLI,Docs,Other"

gh project field-create PROJECT_NUMBER \
  --owner kvantiq-studio \
  --name "Tester" \
  --data-type "TEXT"

gh project field-create PROJECT_NUMBER \
  --owner kvantiq-studio \
  --name "Week" \
  --data-type "NUMBER"

gh project field-create PROJECT_NUMBER \
  --owner kvantiq-studio \
  --name "Beta-bound" \
  --data-type "TEXT"
```

(GitHub's CLI doesn't yet support boolean field types; `Beta-bound` uses TEXT with values `yes` / `no`.)

## 6. Update the Status field options

The default `Status` field has `Todo / In Progress / Done`. We want `Triage / Acknowledged / Beta-bound / Won't-do / Done`. Currently this requires the GitHub web UI — open the project, edit the Status field, and add/rename options.

Roadmap: when the GraphQL `mutation { updateProjectV2SingleSelectField }` is exposed via `gh`, this becomes scriptable.

## 7. Link the repo to the project

```bash
gh project link PROJECT_NUMBER \
  --owner kvantiq-studio \
  --repo kvantiq-studio/alpha-feedback
```

## 8. Enable auto-add-issues workflow

In the project's web UI:
- Settings → Workflows → "Auto-add to project"
- Set filter: `is:issue,is:open repo:kvantiq-studio/alpha-feedback`
- Enable

## 9. Pin the onboarding checklist template

The `ONBOARDING-CHECKLIST-TEMPLATE.md` in this repo isn't itself the per-tester pinned issue — it's the template you'll customize per tester. Workflow:

1. When a new tester is approved, copy the markdown body
2. Open a new issue: `[Onboarding] @their-handle`
3. Paste the template, replacing `@your-handle` placeholder
4. Pin the issue in the repo (Issue page → top right ⋯ → Pin issue)
5. Tag it with `type/onboarding` label

## 10. Verify

```bash
# Open the repo in browser
gh repo view kvantiq-studio/alpha-feedback --web

# Open the project
gh project view PROJECT_NUMBER --owner kvantiq-studio --web
```

Confirm:
- All 4 issue templates appear in the "New issue" picker
- The `Slack` and `Documentation` contact links appear in the picker
- The project board has the right columns and custom fields
- Auto-add-issues is enabled

## Optional: bootstrap script

Wrap steps 2-8 in `scripts/bootstrap.sh` once you've validated the manual run. Don't write the script before you've done it manually once — the GraphQL surfaces shift and the manual run surfaces real friction the script will need to handle.
