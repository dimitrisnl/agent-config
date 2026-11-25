# Session worktrees

- Use the main checkout for implementation by default. Check for staged, unstaged, and untracked changes before editing. If there are pending changes, ask the user whether to create a separate worktree or stash the changes and continue in the main checkout. Wait for their choice before proceeding.
- If the user explicitly selects another checkout or resumes work in an existing feature worktree, check its branch and existing changes before editing. Ask if unsure which checkout to use. Do not share a writable checkout with another active coding session.
- Preserve existing changes. Do not move, stash, or overwrite existing work without approval.
- Keep edits, tests, and development servers pointed at the selected checkout.
- Read-only review, research, and scouting do not need a separate worktree.
- When feature work in a separate worktree is complete and pushed, suggest removing that worktree. Check for uncommitted or unpushed work and ask before removing it; never remove it automatically.
