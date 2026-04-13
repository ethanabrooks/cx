# cx

`cx` opens or deletes a Codex session inside a dedicated git worktree and tmux
session.

## Behavior

- If the provided session id or thread name already exists, `cx` resumes it.
- If it does not exist, `cx` creates a new Codex session using that name.
- The tmux session name matches the worktree name.
- The worktree name defaults to a slug derived from the Codex thread name.
- `cx delete` / `cx rm` kills the tmux session and removes the git worktree.
- `cx delete` leaves the git branch and Codex history alone, so rerunning the
  same name recreates the worktree and resumes the existing conversation.
- Worktree deletion is conservative by default and refuses dirty worktrees
  unless `--force` is passed.
- `cx delete` refuses to run from inside tmux at all. Run it from a normal
  shell outside tmux.
- `cx` no longer `exec`s into tmux, so detaching or deleting a session does not
  replace or kill the shell you launched it from.

## Examples

```bash
cx handoff
cx --last
cx "Fix tool cache key collisions"
cx --last --worktree-name tool-cache-fix
cx delete handoff
cx rm --last
cx delete handoff --force
```
