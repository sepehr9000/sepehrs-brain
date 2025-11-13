---
description: Auto commit, push, and create PR
---

Automatically create a PR with all current changes:

1. Run `git status` and `git diff` to see all changes
2. Add all changes: `git add .`
3. Create a commit with a clear message describing what changed
4. Push to remote with `-u` flag if needed
5. Create a PR using `gh pr create` with this format:

## Summary
- Concise bullets of what changed
- Focus on impact

## Changes
- Key files/features modified

## Testing
- How to test
- Edge cases to verify

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Keep the PR title and description professional and concise.
