# GitHub Project v2 spec — Alpha v0.1 Tester Feedback

This document specifies the GitHub Project (v2) board that backs the alpha-feedback workflow. Once the repo is live, create the project per this spec — or run `bash scripts/bootstrap-project.sh` from `SETUP.md`.

## Board

- **Owner:** `kvantiq-studio` org
- **Title:** `Alpha v0.1 Tester Feedback`
- **Visibility:** Public (matches the repo)
- **README:** Brief description pointing back to this repo

## Columns (Status field values)

| Status | Meaning | Auto-rules |
|---|---|---|
| `Triage` | New issue, not yet read by Rune | Auto-add: any new issue in this repo |
| `Acknowledged` | Read and understood; not yet decided | Manual move on triage Monday |
| `Beta-bound` | Will be addressed before beta milestone | Manual move during triage |
| `Won't-do` | Decided against; closing comment explains rationale | Auto-close issue when moved here |
| `Done` | Shipped / fixed / merged | Auto-move when issue closed via PR |

## Custom fields

| Field | Type | Values / Description |
|---|---|---|
| `Severity` | Single-select | Critical / Major / Minor / Friction-blocker / Friction-annoyance / Friction-noticed |
| `Surface` | Single-select | Web-Auth / Web-Browse / Web-Submit / Web-Leaderboard / CLI / Docs / Other |
| `Tester` | Text | Their GitHub handle (auto-filled from issue author) |
| `Week` | Number | Alpha week the issue was filed (1, 2, 3...) |
| `Beta-bound` | Boolean | True if scheduled for beta milestone fixes |

## Views

1. **Triage backlog** — filter `Status: Triage`, sort by created date asc. Used Monday mornings.
2. **By tester** — group by `Tester`, sort within group by created date desc. Used to scan one tester's full record.
3. **By surface** — group by `Surface`. Used to spot clusters (e.g., "five bugs all in CLI").
4. **Beta-bound roadmap** — filter `Beta-bound: true`. Used as the beta milestone scope.
5. **Public-facing** — public link, hides internal triage notes. Shareable with stakeholders.

## Automations

- **New issue → Triage column.** Built-in automation; enabled by default.
- **Issue closed via PR → Done column.** Built-in automation; enable in project settings.
- **Won't-do column → close issue.** Custom workflow (GitHub Actions) — see `scripts/wontdo-close.yml` (to be added).

## Triage Monday ritual

Every Monday at a fixed time:

1. Open the **Triage backlog** view
2. Walk every issue in the column
3. Read the issue, decide: Acknowledged / Beta-bound / Won't-do / Done (already-fixed)
4. Move card, set Severity + Surface fields, leave a one-line comment on the issue ("Got it, queued for beta" / "Won't do because X" / "Already shipped in #abc")
5. Aim for ≤30 minutes total. If it takes longer, the alpha pool is too big or something's wrong with templates.

The 30-minute weekly cap is the forcing function: if triage gets bloated, it forces template improvements upstream rather than letting backlog rot.
