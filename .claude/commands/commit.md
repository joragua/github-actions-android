Commit and push all staged/unstaged changes using a conventional commit message, then push to the remote.

## Steps

1. Run `git status` and `git diff` to understand what changed.
2. Stage all relevant changes with `git add` (prefer specific files over `-A`; never stage `.env` or credential files).
3. Draft a conventional commit message:
   - Format: `<type>(<optional scope>): <short description>`
   - Allowed types for this repo: `feat`, `fix`, `docs`, `build`, `refactor`, `test`, `chore`, `ci`
   - The description must be lowercase and not end with a period
   - If the change is breaking, append `!` after the type/scope and add a `BREAKING CHANGE:` footer
   - Body and footers are optional; add them only when the why is non-obvious
4. Show the proposed commit message to the user and ask for confirmation before committing.
5. On confirmation, create the commit using a heredoc to preserve formatting, always including a co-author trailer for the Claude model currently in use (e.g. `Claude Sonnet 4.6`, `Claude Opus 4.8`, etc.):
   ```
   git commit -m "$(cat <<'EOF'
   <type>(<scope>): <description>

   Co-Authored-By: Claude <model-name> <noreply@anthropic.com>
   EOF
   )"
   ```
6. After a successful commit, ask the user whether to push. If yes, run `git push`.
7. If the push is rejected (non-fast-forward), report it and stop — do not force-push.

## Conventional commit type reference

| Type       | When to use |
|------------|-------------|
| `feat`     | New workflow or new capability added to an existing workflow |
| `fix`      | Corrects a broken step, wrong action version, or incorrect configuration |
| `docs`     | README or CLAUDE.md changes only |
| `build`    | Action version bumps, dependency changes |
| `ci`       | Changes to `.github/workflows/` repo-internal workflows |
| `refactor` | Restructuring without functional change |
| `test`     | Changes to test-related workflow steps |
| `chore`    | Housekeeping that doesn't fit another type |
