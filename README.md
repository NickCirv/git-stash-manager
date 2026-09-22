![git-stash-manager — Nicholas Ashkar repository collection](assets/nicholas-ashkar/banner.png)

# git-stash-manager

Browse Git stashes and manage them from a terminal interface.


<a id="usage"></a>

## What it does

Provides list, show, apply, drop and push operations, with a two-pane diff preview and branch creation in the TUI. See the pinned [implementation](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/index.js).


<a id="install"></a>

## Quickstart

Node requirement from the inspected manifest: **`>=20`**. Requires Git and a local repository with the relevant history. Commands are source-inspected, not executed in this review.

The following example is **source-inspected, not executed**. It uses a pinned checkout; npm package publication is not assumed. Replace project paths or provide the stated input fixtures before running it.

```bash
git clone https://github.com/NickCirv/git-stash-manager.git
cd git-stash-manager
git checkout 3446ce2208adb1127e531d4ec01e740d63ab7207
npm install --ignore-scripts
node index.js list
```

Dependencies are installed with lifecycle scripts disabled in this recipe. Read the package scripts before enabling any lifecycle step required by your environment.

## Usage and reference

`git-stash-manager` | `gsm` are the executable names declared by the package. [Command reference](docs/REFERENCE.md) covers source-backed options and entry points.

## Limits and operational notes

apply changes the worktree and may conflict; drop removes a stash reference. The default invocation starts a TUI rather than a read-only batch report. Review stash content before changing it.

## Development

No runtime checks were executed for this documentation review. The committed smoke test checks entrypoint JavaScript syntax; it does not exercise the command behavior.

| Script | Declared command |
| --- | --- |
| `test` | `node --test` |

Work from the pinned source, keep changes focused, and reproduce the affected behavior with a small fixture before proposing a change. Existing contribution and security policies remain authoritative where present.

## Research and status

[Research record](docs/RESEARCH.md) identifies the inspected revision, source evidence, documentation disposition and verification gaps. Static inspection supports the descriptions here; runtime behavior, dependency installation and current hosted services remain unverified.

## License and author

[License](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/LICENSE)

[Nicholas Ashkar](https://nicholashkar.com) · Applied AI, systems and consulting.
