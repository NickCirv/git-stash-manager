# git-stash-manager — command reference

[Overview](../README.md) · [Research record](RESEARCH.md)

Describes revision `3446ce2208adb1127e531d4ec01e740d63ab7207`. Commands are source-inspected; no execution results are asserted.

## Workflow

Provides list, show, apply, drop and push operations, with a two-pane diff preview and branch creation in the TUI.

Requires Git and a local repository with the relevant history. Commands are source-inspected, not executed in this review.

```bash
node index.js list
```

## Commands and controls

| Control | Behavior in the inspected implementation |
| --- | --- |
| `list` | List stash records |
| `show N` | Inspect a stash diff |
| `apply N` | Apply a stash to the worktree |
| `drop N` | Delete a stash reference |
| `push --message TEXT` | Save current changes as a stash |

## Interpretation and side effects

apply changes the worktree and may conflict; drop removes a stash reference. The default invocation starts a TUI rather than a read-only batch report. Review stash content before changing it.

## Implementation reference

- [package.json](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/package.json)
- [index.js](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/index.js)
- [test/smoke.test.js](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/test/smoke.test.js)
