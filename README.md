# cleanroom (the `organize` skill) — Claude Code Skill

Recursively sort, categorize, and track everything on your Mac. Organize Downloads + Desktop + Documents + projects. Refresh a private projects-index. Flag leaked tokens, duplicate checkouts, dirty repos, stale-and-large folders. Auto-move the obvious; ask once about the ambiguous.

## Why

Your laptop accumulates clutter — Downloads fills with installers and test plans, Documents drifts into a flat mess of HTML reports and numbers files, projects scatter across `~/`, `~/work/`, `~/tasks/`. Manual cleanup is unsatisfying and never finishes. This skill knows the canonical structure and just does the work.

## What it does (vs. the previous version)

| Capability | This version |
|---|---|
| Sort Downloads + screenshots by month | ✓ |
| Sub-group inside `~/Documents/` (depth-2 categories) | ✓ new |
| Refresh a private `projects-index` repo (sanitized public + full local view) | ✓ new |
| Detect leaked GitHub PATs in remote URLs and flag for rotation | ✓ new |
| Detect duplicate git checkouts (same remote in multiple places) | ✓ new |
| Detect running dev servers via `lsof` and refuse to move their folders | ✓ new |
| Never include employer-internal repos in any pushed inventory | ✓ new |
| Modes: `quick` / `full` / `downloads` / `screenshots` / `documents` / `projects` | ✓ |
| One short ambiguity prompt at the end — never blocks on confirmation upfront | ✓ |

## Folder map it assumes

```
~/
├── projects/{personal, eval-tasks, tools, scratch}/
├── projects-index/         (private GitHub repo, auto-refreshed)
├── learnings/
├── work/
├── personal/
├── screenshots/YYYY-MM/
├── Documents/{eval-kt, test-plans, test-cases, reports, skill-docs, app-drafts, tokens, _scratch}/
├── Downloads/{App Installers/, …}/
└── (employer-internal repo clones — read-only for this skill)
```

If your map differs, edit `SKILL.md` after install.

## Prerequisites

- [Claude Code](https://claude.ai/claude-code) CLI
- macOS (`lsof`, `mdutil`, `mv` used)
- GitHub CLI (`gh`) — only needed if you want `/organize projects` to refresh the projects-index repo

## Installation

```bash
gh repo clone chethanbhatbs/cleanroom-skill ~/.claude/skills/organize
```

Then in any Claude Code session:

```
/organize           # quick — Downloads + Desktop + report
/organize full      # everything — Documents recursively sorted, projects-index refreshed
/organize projects  # only scan + refresh the projects-index
/organize documents # only re-sort ~/Documents/
```

## What runs on `/organize full`

1. Scans Downloads, Desktop, screenshots (parallel `ls`).
2. Auto-moves the obvious (installers, screenshots, personal docs, work files).
3. Recursively sorts `~/Documents/` — places loose files into the canonical sub-folders, then sub-groups by similarity inside each.
4. Walks every git repo under `~/`, classifies by remote owner, detects duplicates / leaked tokens / running services.
5. Refreshes `~/projects-index/` if present (two views: sanitized public + local-only full picture).
6. Prints the Organization Report + asks once about anything genuinely ambiguous.

## Privacy

The skill maintains a hard wall around employer-internal repos:

- Anything classified as an employer-internal repo (its remote owner = employer GitHub org) or living under known employer-internal paths is **never** included in any inventory that gets pushed to a remote.
- The full picture lives in `~/projects-index/.local/` which is gitignored.
- After generating any public file, the skill greps it for known employer strings and refuses to push if any are found.

## Configuration

Edit `~/.claude/skills/organize/SKILL.md` to customize:

- The personal-doc filename patterns (Aadhar, PAN, bank statements, etc.)
- The work-file patterns (test_cases, _Eval_, _Report, …)
- The folder map if your `~/` layout differs
- The "live tools" list (folders never to move — Obsidian Vault, Codex, etc.)
- Your employer's GitHub org name in the classification logic (so it gets the employer/never-leak treatment)

## Non-goals

- The skill does **not** revoke leaked PATs on GitHub — only the user can. It flags + rewrites the local remote URL; the token remains valid until you delete it at `github.com/settings/tokens`.
- The skill does **not** create the GitHub repo for `projects-index` on first run. Do this once: `gh repo create chethanbhatbs/projects-index --private` and add the origin. Subsequent runs just push.
- The skill does **not** touch repos with live dev servers. Stop the server first if you want it reorganized.

## License

MIT (see `LICENSE`).
