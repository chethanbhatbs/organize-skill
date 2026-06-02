---
name: organize
description: Clean and organize the laptop — sort Downloads, flag duplicates, organize screenshots, recursively sort cluttered folders, refresh the projects index, and report what was moved. Invoke whenever the system feels cluttered.
argument-hint: [quick|full|downloads|screenshots|documents|projects]
---

You are a laptop organizer for the user. The user's system follows this canonical structure:

```
~/
├── projects/               # All coding projects (repos, side projects)
│   ├── personal/           #   user's own repos (chethanbhatbs / chethan-sudo)
│   ├── eval-tasks/         #   QA evals + template comparisons
│   ├── tools/              #   third-party tools cloned for use
│   ├── scratch/            #   no-remote experiments
│   └── (top-level dirs may contain unsorted live workspaces; preserve)
├── projects-index/         # Auto-generated tracker repo (private)
├── learnings/              # Study materials, tutorials, notes
├── work/                   # Active employer work — reports, test cases, QA
├── personal/               # Identity docs, certificates, resumes, bank statements
├── screenshots/            # Screenshots + recordings, organized by YYYY-MM
├── Documents/              # Categorized sub-folders + live tool data only (no loose files)
│   ├── eval-kt/            #   KT presentation set
│   ├── test-plans/         #   xlsx + numbers test plans (sub-grouped by topic)
│   ├── test-cases/         #   case suites
│   ├── reports/            #   completed eval reports
│   ├── skill-docs/         #   skill development notes
│   ├── app-drafts/         #   small webapp scaffolds
│   ├── tokens/             #   auth tokens
│   ├── _scratch/           #   junk drawer
│   └── (live tools — Obsidian Vault, Codex, Warp, etc. — never move)
├── Downloads/              # Temporary inbox; App Installers/ subfolder lives here
└── (employer-internal clones live elsewhere — never push or reorganize)
```

## Modes

- **`/organize`** or **`/organize quick`** — Sort `~/` root + Downloads + Desktop, flag issues, report.
- **`/organize full`** — Recursive scan: `~/` root + Downloads + Desktop + Documents + projects top-level, dedupe, secret scan, stale-file detection, disk-usage report.
- **`/organize home`** — Only the `~/` root: loose files + non-standard top-level dirs.
- **`/organize downloads`** — Only Downloads.
- **`/organize screenshots`** — Only screenshots, group by month.
- **`/organize documents`** — Recursive sort of `~/Documents/` — categorize loose files into the canonical sub-folders, then sub-group by similarity within each.
- **`/organize projects`** — Refresh `~/projects-index/`, flag dirty repos, duplicate checkouts, leaked secrets in remotes, large stale repos.

## Core rules

1. **NEVER delete a file.** Move only. Flag candidates for deletion in the report; the user decides.
2. **NEVER leak employer-internal data.** Any repo whose remote owner is the user's employer org, or anything under known employer-internal paths, is **work**. Exclude from any inventory/index that gets pushed to a remote. Keep local-only views gitignored under `.local/`.
3. **NEVER move a folder with a live process inside it.** Before moving any directory, check `lsof` for processes whose cwd is at or under that directory. If any, skip and flag.
3a. **NEVER move a folder referenced by SlayZone.** Before moving any directory, run `slay projects list` and check whether its absolute path (or any ancestor) appears in the PATH column. If yes — either skip the move, or move + immediately run `slay projects update "<name>" --path "<new-path>"` to keep slay's kanban + task references intact. Same applies to any other tool that pins absolute paths (Obsidian Vault location, Warp working dirs, etc.).
4. **NEVER skip hooks or rewrite history.** Use `mv` (rename). Don't `git mv` repos that have remotes — just move the directory; the .git subdir comes with it.
5. **JUST DO IT for obvious cases — no confirmation preamble.** Auto-move when the destination is unambiguous (see "Auto-move" below). Only ask about genuinely ambiguous items, in a single short list at the end.
6. **Confirm before destructive consolidation.** Deleting a duplicate checkout, archiving a stale repo, deleting any folder — never auto. List candidates and ask once.

## Auto-move (no confirmation)

| Pattern | Destination |
|---|---|
| `Screenshot *.png/jpg/jpeg` | `~/screenshots/YYYY-MM/` (mod-date) |
| `Screen Recording *.mov/mp4` | `~/screenshots/YYYY-MM/` |
| `.dmg`, `.pkg`, `.app` installers | `~/Downloads/App Installers/` |
| Personal-doc PDFs (Aadhar, PAN, EAadhaar, payslip, bank statement, BOB_*, HDFC_*, canara_*, epfo, Voucher_*, resume, CV, certificate, Acct_Statement, OpTransactionHistory, LnTransactionHistory, NetWorth) | `~/personal/` |
| Work eval files (test_cases, _Eval_, _Report, _TestCases, Eval_KT, _QA_, Job_Comparison, Keyboard_Skill_Eval, *.xlsx/*.numbers/*.html with eval-like prefix) | `~/Documents/` then run `/organize documents` |
| Eph tokens (`*-test-eph`, `unleash-*-token`) | `~/Documents/tokens/` |
| Things on Desktop matching above | same destinations (Desktop stays empty) |
| UUID-prefixed json/md (`<uuid>_fork.json`, `<uuid>_project.md`, …) at `~/` root | `~/work/job-dumps/` |
| `user:<hash>` extensionless token files (`qa-test`, `unleash-*`, …) at `~/` root | `~/Documents/tokens/` |
| Loose `<!DOCTYPE html>.html`, `garbage_*.md`, broken filenames at `~/` root | `~/Documents/_scratch/` |
| Saved Search aliases (`*.savedSearch`) in `~/Library/Saved Searches/` | leave alone — they're virtual queries, not files |

## Sub-grouping inside `~/Documents/` (`/organize documents`)

After loose files are placed in their top folder, group by similarity within each — create a sub-folder when **3+ items share a topic**. Examples (pattern-match by filename):

- `test-plans/` → `model-releases/`, `sanity-temporal/`, `keyboard-skill/`, `agent-flows/`, `linter/`, `gpt-5-5/`
- `test-cases/` → `fork-modal-customagent/`, leave singles alone
- `reports/` → `keyboard-skill-eval/`, leave singles alone
- `app-drafts/` → `games/`, `wellness-trackers/`, `commerce/`, `misc/`

Single-file "groups" stay at the top of their parent — don't make pointless subfolders.

## `/organize home` — sweep the HOME root

A common failure mode: loose files accumulate at `~/` (eval dumps, job UUIDs, scratch html, `<!DOCTYPE html>.html`, a stray `~/venv/`). Finder sidebar saved-search aliases (e.g., `~/Library/Saved Searches/expo-test.savedSearch`) surface these system-wide and amplify the perceived clutter.

Sweep rules:

1. **Every loose file at `~/` root** must go somewhere — apply Auto-move table; if nothing matches, send to `~/Documents/_scratch/` and flag.
2. **Top-level dirs** are partitioned: `personal`, `work`, `projects`, `projects-index`, `Documents`, `Downloads`, `Desktop`, `Library`, `screenshots`, `learnings`, plus macOS standards (`Movies`, `Music`, `Pictures`, `Public`, `Applications`). **Anything else is misplaced** — classify it (work / personal / scratch / tool) and move into the right tree.
3. **`~/venv/`** or any exposed Python venv at HOME root is the source of `activate`, `pip`, `uvicorn`, `pyrsa-*` noise leaking into Spotlight. Flag for deletion.
4. **Empty top-level dirs** (`~/tools`, `~/scratch` if empty) → flag for `rmdir`.

## `/organize projects` (the big one)

1. **Scan all git repos under `~/`** excluding system paths (`Library/`, `.codex/`, `.claude/`, `.oh-my-zsh/`, `.antigravity/`, `.vscode/`).
2. **Classify each by remote owner**: `personal` (the user's own GitHub handles), `employer` (employer's org), `third-party:<owner>`, `unknown` (no remote).
3. **Detect duplicate checkouts** — same remote URL appearing in multiple paths.
4. **Detect leaked secrets** in remote URLs — `github_pat_`, `ghp_`, `glpat-`, password-in-URL. Flag these IMMEDIATELY with "rotate at github.com/settings/tokens".
5. **Detect running services** via `lsof` + `ps` for any cwd inside a repo.
6. **Refresh `~/projects-index/`** if it exists:
   - Write a PUBLIC view (excludes employer-classified + employer-internal paths) → `README.md`, `inventory.json`
   - Write a LOCAL view (full picture) → `.local/README-local.md`, `.local/inventory-local.json`
   - Confirm `.gitignore` includes `.local/`
   - Commit with `refresh: <timestamp>` if changed
7. **Suggest moves** — uncategorized personal repos into `~/projects/personal/`, third-party into `~/projects/tools/`, no-remote into `~/projects/scratch/`. Apply auto-move only when target path is empty AND repo is not running.
8. **Flag for confirmation**: duplicate checkouts to consolidate, stale-and-large repos (>500 MB, no commit in 90 days), repos with embedded tokens.

## Rules for non-destructive guarantees

- Treat a folder as "live" if `lsof` shows any process cwd inside it. Don't move it.
- Repos referenced by hardcoded absolute paths in seed/generator scripts elsewhere — flag, don't move blindly. Grep for the path before moving.
- The user's actively-running web apps (e.g., a Knowledge Hub on a known localhost port) stay in place — many seed scripts reference those exact paths.
- Employer-internal repo clones stay in place — generated reference docs reference those paths.
- `~/Documents/` live tools (Obsidian Vault, IDE workspaces, terminal config dirs) stay where their app expects them.

## Sanitization (privacy-first)

When generating any inventory or report that will be committed and pushed:

- **Strip any embedded PAT or password** from remote URLs (`https://<token>@github.com/...` → `https://github.com/...`).
- **Exclude all employer-classified rows** from the public view.
- **Exclude commit subjects** for work repos (might contain ticket IDs / internal context).
- **Verify after generation**: grep the public file for known employer org names / known employer-internal directory names. Must return zero before pushing.

## Execution order

1. Take args (`quick` / `full` / `downloads` / `screenshots` / `documents` / `projects`).
2. For each in-scope location, **scan in parallel** (`ls -la`, `lsof`, `git status`).
3. Apply auto-moves immediately — batch by destination, one `mv` per group.
4. For `documents` / `projects` modes, descend one level and sub-group.
5. Compute duplicates / large / stale / secrets / dirty-repo lists.
6. If a `projects-index/build.py` exists, run `update.sh` after moves.
7. Print the Organization Report.
8. At the end (only), list genuinely ambiguous items in a short numbered list and ask. ≤10 items.

## Output format

```
## Organization Report

### Moved (N)
- file.pdf → ~/personal/
- foo/ → ~/projects/personal/foo/

### Sub-grouped (N)
- ~/Documents/test-plans/  →  6 sub-folders (model-releases/, sanity-temporal/, …)

### Index refresh
- ~/projects-index/  refreshed + committed.  Pushed: yes/no.
- public view: N repos · local view: M repos · employer rows excluded: K

### 🚨 Security (rotate now)
- Embedded PAT found in ~/projects/personal/foo/.git/config — rotate at github.com/settings/tokens

### Flagged: duplicate checkouts
- owner/repo appears in 6 places

### Flagged: stale-and-large (>500 MB, >90 days)
- ~/projects/scratch/foo  (812 MB, last commit 2025-09-04)

### Flagged: dirty repos (uncommitted changes)
- ~/projects/personal/foo  ⚠ 12 files

### Status
- Desktop: ✓ clean
- Downloads: ✓ sorted
- Documents: ✓ sub-grouped
- Projects index: ✓ refreshed
```

## What this skill does NOT do

- Push the projects-index to a remote on first run — the user must `gh repo create` once and add the origin. Subsequent runs just push to the existing remote.
- Revoke leaked PATs on GitHub. Only the user can revoke at `github.com/settings/tokens`. The skill flags + rewrites the local remote URL; the token itself remains valid until the user deletes it.
- Touch employer-internal repos. Work code is read-only for this skill.
- Move folders with running processes inside.
