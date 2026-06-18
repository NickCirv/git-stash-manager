<div align="center">

# git-stash-manager

**Explore, preview, and act on every git stash — without leaving your terminal**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?labelColor=0B0A09)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen?labelColor=0B0A09)](package.json)
[![Node >=18](https://img.shields.io/badge/node-%3E%3D18-blue?labelColor=0B0A09)](package.json)

</div>

## Install

```bash
npx github:NickCirv/git-stash-manager
```

Or install globally for the `gsm` shorthand:

```bash
npm install -g github:NickCirv/git-stash-manager
```

## Usage

```bash
gsm              # launch interactive TUI
gsm list         # list all stashes (non-interactive)
gsm show 0       # print diff for stash@{0}
gsm apply 2      # apply stash@{2} (keep it)
gsm drop 1       # drop stash@{1}
gsm push -m "WIP: auth refactor"   # create a new stash
```

```
╭─ Stashes ────────────────────────────╮╭─ Preview: stash@{0} ─────────────────────────╮
│ [0] main    2f  wip: auth refactor   ││ diff --git a/src/auth.ts b/src/auth.ts        │
│ [1] feat    5f  wip: dashboard UI    ││ @@ -14,7 +14,12 @@ export class AuthService {  │
│ [2] main    1f  quick fix attempt    ││ -  async login(user: string) {                 │
│                                      ││ +  async login(user: string, opts = {}) {      │
╰──────────────────────────────────────╯╰────────────────────────────────────────────────╯
 ↑↓  navigate   p  preview   a  apply   d  drop   s  save   b  branch   ?  help   q  quit
```

| Key | Action |
|-----|--------|
| `↑` / `↓` / `j` / `k` | Navigate stash list |
| `PgUp` / `PgDn` | Scroll diff preview |
| `a` | Apply selected stash (keep it) |
| `d` | Drop selected stash (with confirmation) |
| `s` | Save new stash (prompts for message) |
| `b` | Apply stash to a new branch |
| `?` | Toggle help overlay |
| `q` | Quit |

## What it does

`git-stash-manager` is a full-screen split-pane TUI for git stashes built entirely on Node.js built-ins. The left pane lists every stash with its branch, file count, and age; the right pane shows a colorized diff that scrolls independently. All mutating actions (apply, drop, save, branch-out) are also available as plain subcommands for scripting. No external dependencies — nothing to audit, nothing to break.

---
<sub>Zero dependencies · Node ≥18 · MIT · by <a href="https://github.com/NickCirv">NickCirv</a></sub>
