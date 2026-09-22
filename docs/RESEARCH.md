# git-stash-manager — research record

## Revision and scope

- Repository: [NickCirv/git-stash-manager](https://github.com/NickCirv/git-stash-manager)
- Commit: `3446ce2208adb1127e531d4ec01e740d63ab7207`
- Tree: `dc6897270d682196aae5429243b05575d271b838`
- Captured: 6 of 6 eligible text files (all eligible text files).
- Recursive tree truncated: `False`.
- Runtime verification: **unverified**; no repository code, installation or test command was executed.

The captured file inventory is broader than the semantic review. Authoring inspected package metadata, entrypoint/argument handling and implementation paths relevant to the claims below, plus test declarations. This is documentation research, not a line-by-line security audit. Generated/binary artifacts, lockfiles and file types outside the acquisition filter were not inspected.

## Claim and evidence

| Claim | Pinned evidence | Status |
| --- | --- | --- |
| Runtime requirement and executable mapping | [package.json](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/package.json) | verified in manifest; installation unverified |
| Browse Git stashes and manage them from a terminal interface. | [implementation](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/index.js) | partially verified by static implementation review |
| Operational limits and side effects | [implementation](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/index.js) and source map in [reference](REFERENCE.md) | partially verified; runtime unverified |
| Test command definition | [package.json](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/package.json) | verified as a declaration only |

## Findings carried into the rewrite

apply changes the worktree and may conflict; drop removes a stash reference. The default invocation starts a TUI rather than a read-only batch report. Review stash content before changing it.

No runtime checks were executed for this documentation review. The committed smoke test checks entrypoint JavaScript syntax; it does not exercise the command behavior.

## Documentation inventory and disposition

| Existing document | Disposition |
| --- | --- |
| [README.md](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/README.md) | Rewritten overview; historical copy remains at this pinned URL. |

New supporting documents: `docs/REFERENCE.md` and `docs/RESEARCH.md`. No original source or protected legal/security file was changed.

## Protected-file evidence

- `LICENSE` SHA-256 `68729cab364d82364078b08d8580ccfa51dc69c81a7d64e8d8d47a1da6c9349d`.

## Remaining verification

Clean installation, useful-command execution, malformed input, side-effect boundaries, platform compatibility and end-to-end tests remain unverified. Package-registry availability and live API destinations were not checked. No performance, customer-adoption, compliance or production-readiness claim is made.

## Captured evidence index

- [LICENSE](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/LICENSE) · blob `05b804beeec7d1a6c933d087387ba4adf6463d93`.
- [README.md](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/README.md) · blob `662e430d7dc08ac802548cf8a41cc1e5e204e196`.
- [package.json](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/package.json) · blob `6bfb6a68b2d7d52b4bc2c0c957dc1c617ab1cecf`.
- [.github/workflows/ci.yml](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/.github/workflows/ci.yml) · blob `44515034a394670de44454a7a1bd2c7ef0c9836e`.
- [index.js](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/index.js) · blob `bebdc84251c38a6df7121ecff26b1ecdcd6e4ca4`.
- [test/smoke.test.js](https://github.com/NickCirv/git-stash-manager/blob/3446ce2208adb1127e531d4ec01e740d63ab7207/test/smoke.test.js) · blob `42b17878c6bb27b0cb7662526abe7ae2ae846ec2`.

## Tree files outside the captured text set

These paths were mapped but their contents were not acquired in this research pass:

- `banner.svg`
