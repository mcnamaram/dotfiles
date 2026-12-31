---
name: git-refresh-all-repos
description: Run devrefresh — iterate all git repos under ~/dev, co default branch, pull, dm --force each; log repo, pull status, branches that couldn't delete.
category: devops
---

# git-refresh-all-repos

Run a full refresh workflow on all git repositories under a directory (defaults to ~/dev):

1. Auto-cd to the target directory
2. Detect the default branch (origin/HEAD → main → master → current)
3. Checkout the default branch (skip if already on it or if worktree is dirty)
4. Pull + submodule update
5. Run `dm --force` to prune gone branches
6. Log results: repo name, pull status, branches that couldn't be deleted

## Usage

```bash
devrefresh [dev_dir]
```

- `dev_dir` defaults to `$HOME/dev`
- Runs on all subdirectories containing `.git`

## How it works

- Skips repos with no commits yet (fresh init)
- Uses `git symbolic-ref --short refs/remotes/origin/HEAD` to find default branch
- Falls back to `main` → `master` → current branch
- `git co <default>` skips if already on branch or if dirty
- `git p` = `!git pull; git submodule update --recursive --remote`
- `git dm --force` prunes branches without commits using unique-commit guard
- Logs per-repo banner with colored status indicators

## Dependencies

- `devrefresh` function defined in `~/.dotfiles/system/.function_dev`
- `dm` alias points to `~/.dotfiles/system/.dm-force.sh`
- `gitp` alias = `git p` = `!git pull; git submodule update --recursive --remote`

## Examples

```bash
# Refresh ~/dev (default)
devrefresh

# Refresh a specific folder
devrefresh /path/to/my-projects
```

## Notes

- Works on macOS and Linux
- Uses ANSI colors for terminal output (works in most shells)
- Safe to run on repos with uncommitted changes (skips checkout if dirty)
- No destructive operations without confirmation
- Logs show which branches were pruned (or why not)