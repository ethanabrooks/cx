# cx

`cx` opens a Codex session inside a dedicated git worktree and tmux session.

## Behavior

- If the provided session id or thread name already exists, `cx` resumes it.
- If it does not exist, `cx` creates a new Codex session using that name.
- The tmux session name matches the worktree name.
- The worktree name defaults to a slug derived from the Codex thread name.

## Examples

```bash
cx handoff
cx --last
cx "Fix tool cache key collisions"
cx --last --worktree-name tool-cache-fix
```
