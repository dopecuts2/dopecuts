# Notes for Claude sessions

## Stale `claude/dopecuts-online-continue-e0ro7u` branch

The local working copy of this branch was reset onto `main` and had a single
commit cherry-picked onto it to resolve a merge conflict with PR #56 (phone
number update, merged into `main`). That left the remote branch under this
same name holding an older, now-superseded commit history that the local
copy no longer builds on, so a plain `git push` is rejected as
non-fast-forward.

This is expected and intentional, not a problem to fix. All real work that
was ever on this branch has already been merged into `main`:
- PR #53 — reschedule/cancel 403 fix
- PR #56 — business phone number update

Syncing the stale remote branch would need a force-push, which this
environment's permission system blocks by default. The user explicitly
approved leaving it alone (2026-11-29) since nothing of value lives there
that isn't already in `main`. Don't force-push to "fix" this unless the
user asks again.
