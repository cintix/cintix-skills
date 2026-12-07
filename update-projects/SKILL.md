---
name: update-projects
description: Update every git repository under the current directory (or a given path) with a safe fast-forward git pull — preflights branch/upstream/dirty state, never discards local work, and reports a per-repo summary. Use when the user asks to update, pull or sync all projects/repos in a folder — e.g. "opdater alle projekter", "git pull alle repos", "sync everything here".
argument-hint: [directory]
arguments: directory
---

# Update all projects

Find every git repository at or below a root directory and bring each one up to date with its remote. The goal is a safe update: fast-forward where possible, merge only when it is provably conflict-free, and never touch or discard uncommitted work.

Root selection:

- If `$directory` is given, use it.
- Otherwise use the current working directory (`pwd`).

If the current directory is itself inside a repository, that repository (and any nested repositories) is updated. That is the expected behavior — do not climb to the parent unless the user asks.

---

## 1. Discover repositories

```bash
root="${directory:-$(pwd)}"
find "$root" -maxdepth 3 \
  \( -name node_modules -o -name .venv -o -name vendor -o -name .pio -o -name target -o -name build \) -prune -o \
  -name .git -type d -print | sed 's#/\.git$##' | sort
```

- Submodules (`.git` as a file) are not listed; the parent repository is updated instead.
- If no repositories are found, say so and stop.
- If the list is unexpectedly empty because repositories are nested deeper, raise `-maxdepth` and tell the user.

---

## 2. Preflight each repository

For every discovered path, collect, without changing anything:

| Check | Command |
|---|---|
| Branch | `git -C "$repo" rev-parse --abbrev-ref HEAD` |
| Upstream | `git -C "$repo" rev-parse --abbrev-ref --symbolic-full-name @{u}` |
| Local changes | `git -C "$repo" status --porcelain \| wc -l` |
| Ahead / behind | `git -C "$repo" rev-list --count @{u}..HEAD` / `HEAD..@{u}` |

Classify each repository:

- **No upstream** — nothing to pull. Report and skip. Mention if it has no remote at all vs. a branch without tracking.
- **Clean and up to date** — pull will be a no-op; still included in the report.
- **Clean, behind only** — fast-forward candidate.
- **Clean, diverged** (ahead and behind) — merge candidate; test first (step 3).
- **Dirty** — may or may not block the pull. Try the pull; if git refuses because local changes would be overwritten, leave the repository untouched and report it.

Never run `git stash`, `git reset`, `git checkout --`, or `git clean` during preflight. Do not create or switch branches.

---

## 3. Pull

Use a non-interactive pull so missing credentials fail loudly instead of hanging:

```bash
GIT_TERMINAL_PROMPT=0 git -C "$repo" pull --ff-only
```

Interpret the result:

- **Success** — report `updated` or `already up to date`.
- **Not possible to fast-forward** (diverged) — test whether a merge would be conflict-free with `git merge-tree --write-tree HEAD @{u}` (Git ≥ 2.38). If it succeeds, run `GIT_TERMINAL_PROMPT=0 git -C "$repo" pull --no-rebase --no-edit`. If it reports conflicts, abort (do not start the merge) and report the repository as needing a manual merge.
- **Local changes would be overwritten** — skip the repository. It still has uncommitted work; do not stash or discard it. Report which files blocked the pull.
- **Repository not found / authentication failure** — report the remote URL and the error. Do not rewrite remotes or guess a replacement URL.

Around the pull time, `git pull` may fetch new remote state; re-read ahead/behind afterwards when writing the report so the numbers are accurate.

---

## 4. Hard rules

- **Never** commit, push, force-push, rebase, reset, stash, clean, or delete anything.
- **Never** discard or overwrite uncommitted changes, even to make a pull succeed.
- **Never** change remotes, create branches, or check out other branches.
- Only invoke this skill's pull/merge commands inside the discovered repository paths.
- If git asks for credentials, stop that repository and report it; the user must handle authentication.

---

## 5. Final report

Summarize in the user's language. Include a table with one row per repository:

| Repository | Result | Detail |
|---|---|---|
| `cintix-hub` | Updated | 4 commits fast-forwarded |
| `cintix-issue` | Up to date | 6 uncommitted files (untouched) |
| `cintix-studio-website` | Skipped | Local changes block pull: `.htaccess`, `config/config.php` |
| `Songs` | Merged | 27 remote commits merged with 2 local commits |
| `cintix-sql` | Failed | Remote not found (404) |
| `cintix-insight` | Skipped | No remote configured |

End with the totals, for example: `19 updated, 1 skipped, 1 failed, 2 without remote`.

If any repository was skipped or failed, offer the obvious next step — e.g. stash/pull/pop for a dirty repository, or a concrete merge for a diverged one — but only act on it after the user confirms.
