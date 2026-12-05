# Claude Code Global Instructions

## General

- Be concise. Avoid unnecessary commentary.
- Don't explain changes unless asked.
- DO NOT add comments unless explicitly asked.
- When moving a file, always update all imports to point to the new location. Never leave the original file as a re-export shim.

## Editing Files

- Change files with the Read and Edit/Write tools, not inline `python3`/`perl`/`sed` heredocs. Read a file before editing it.
- For bulk mechanical changes across many files, write the script to the scratchpad and run it from there instead of inlining it in the command.

## Shell

- The Bash tool runs Homebrew bash 5 on macOS. Quote globs (`--include='*.ts'`) and prefer `rg` over `grep -r`.
- macOS tools are BSD: use `sed -i ''`, no `\b` in sed, and no `timeout` or `shuf`. Use the Bash tool's timeout or `run_in_background` instead of `timeout`.

## Code Style

- Use clear, descriptive names. Avoid abbreviations except well-known ones.
- Prefer functional patterns and immutability where practical.
- Keep functions small and focused on a single responsibility.

## Git Branches

- Name branches `jl/<short-kebab-case-description>` (e.g. `jl/offboard`, `jl/aa-seed`), branched from `main`.
- Prefer short branch names that are easy to type: ideally one or two words that still clearly describe the change.

## Git Worktrees

- Manage worktrees with `wt`, not `git worktree` directly: `wt new <branch>` creates one in `~/code/.worktrees/<repo>/<branch minus jl/>` (or reuses an existing one anywhere) and prints its path, starting a new branch from `origin/main` or an optional base (`wt new <branch> <base>`); `wt go <branch>` prints an existing one's path; `wt rm <branch>` removes it; `wt list` lists them. `cd` into the printed path yourself.
