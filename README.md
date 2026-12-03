# mclmm-cli

Lightweight macOS cleaner. Single zsh script, **zero dependencies**.

Inspired by [mac-cleaner-cli](https://github.com/guhcostan/mac-cleaner-cli), rewritten as one self-contained zsh file (no Node).

## Install

### Homebrew (recommended)

```bash
brew install mantrandev/homebrew-tap/mclmm
```

Homebrew 6+ asks you to trust a third-party tap on first install — run
`brew trust mantrandev/tap` if prompted. Update later with:

```bash
brew update && brew upgrade mclmm
```

### Manual (symlink the script)

```bash
ln -sf "$PWD/mclmm" /usr/local/bin/mclmm   # or anywhere on $PATH
```

### Prefixed commands

> The Homebrew install creates these automatically. Only needed for a manual install.

Every subcommand is also callable as `mclmm-<subcommand>` (git-style argv[0] dispatch).
The `mclmm-` prefix avoids name collisions with other packages on `$PATH`.

```bash
for s in storage scan xcode cache tmp js android clean app-list uninstall; do
  ln -sf "$PWD/mclmm" "/usr/local/bin/mclmm-$s"
done
```

Then `mclmm-scan`, `mclmm-clean --dry-run`, `mclmm-uninstall Slack` all work,
identical to `mclmm scan`, `mclmm clean --dry-run`, `mclmm uninstall Slack`.

## Commands

| Command | What it does |
|---|---|
| `mclmm storage` | Disk usage + 12 biggest folders in `$HOME` |
| `mclmm scan` | Reclaimable space per category, nested paths de-duplicated. Deletes nothing. Writes an HTML report and opens it when run in a terminal |
| `mclmm xcode` | Pick DerivedData and `.build` per project (`ORPHAN` pre-selected, `ACTIVE` = written within 7 days, `MCLMM_BUILD_IDLE_DAYS`); clear Archives, Products, sim caches, excess DeviceSupport, unavailable simulators, simulator runtimes unused for 30+ days (`MCLMM_RUNTIME_UNUSED_DAYS`) |
| `mclmm cache` | Clear user caches, logs, package-manager caches (npm/npx/pnpm/bun/yarn/pip/expo), VS Code / code-server caches, then Trash |
| `mclmm tmp` | Clear `/private/tmp` and `$TMPDIR` entries you own that have no file written in 3 days (`MCLMM_TMP_IDLE_DAYS`) and no open socket |
| `mclmm js` | Pick project `node_modules` one directory at a time; clear JS build output (`.next`, `.expo`, `.turbo`, `.vite`), JS toolchain caches, old nvm Node versions (keeps the one in use and the nvm `default`) and the nvm download cache |
| `mclmm android` | Pick Unity projects to clear `Library`/`Temp`/`Logs`/`Build(s)` one at a time; clear Gradle `build`/`.gradle`/`.cxx`, stray `.apk`/`.aab`, Gradle & Unity caches, AVDs |
| `mclmm clean` | `cache` + `xcode` — never touches `node_modules` |
| `mclmm app-list` | List all apps in `/Applications` sorted by size |
| `mclmm uninstall <app>` | Remove an app **and** its caches, prefs, containers, group containers, login items |
| `mclmm config list` | Show extra cache paths (read from `~/.config/mclmm/paths.conf`) |
| `mclmm config add <path-or-glob>` | Add an extra path/glob to clean alongside the defaults |
| `mclmm config remove <path-or-glob>` | Remove an extra path |
| `mclmm schedule` | Interactive menu — install a launchd job (task, frequency, day, hour) |
| `mclmm schedule list` | List installed mclmm launchd jobs and load status |
| `mclmm schedule remove` | Pick and remove a previously installed schedule |

## Scheduling on CI / runner hosts

Set up an unattended weekly cleanup with `mclmm schedule`. The menu walks through:

1. **Task** — `clean` (default), `cache`, `xcode`, or `tmp`
2. **Frequency** — `weekly` (default) or `daily`
3. **Day** (weekly only) — `Sun` (default) … `Sat`
4. **Hour** — `0`–`23`, default `3`

Output: a launchd plist at `~/Library/LaunchAgents/com.mclmm.<task>.plist` invoking `mclmm <task> -y`. Logs go to `~/Library/Logs/mclmm/<task>.log`. The job is loaded immediately.

Typical CI-runner bootstrap:

```bash
mclmm config add '/Users/gitlab-runner/builds/*/*/DerivedData'
mclmm config add '/Users/gitlab-runner/builds/*/*/.swiftpm'
mclmm schedule              # pick: clean / weekly / Sun / 03:00
```

Inspect or undo:

```bash
mclmm schedule list
mclmm schedule remove
tail -f ~/Library/Logs/mclmm/clean.log
```

## HTML report

`mclmm scan` writes a self-contained HTML report to `~/.config/mclmm/reports/scan-<date>-<time>.html` and keeps the newest 20. `latest.html` points to the newest one. The browser opens only when `scan` runs in a terminal, so agents, pipes and launchd just get the path.

The report splits what it found into three groups, each with the command to run:

- **Clean now** — caches, idle temp files, orphaned build output.
- **Review** — idle builds, simulators, Archives, JS projects.
- **In use** — build output written in the last 7 days (`MCLMM_BUILD_IDLE_DAYS`).

It needs no network and deletes nothing. Paths show `~` instead of your home folder, but project folder names are visible, so check a report before sharing it.

## Extra cache paths

For CI/runner hosts whose build caches live outside the macOS defaults, add them once:

```bash
mclmm config add '/Users/gitlab-runner/builds/*/*/DerivedData'
mclmm config add '/Users/gitlab-runner/builds/*/*/.swiftpm'
mclmm config add '/Users/gitlab-runner/builds/*/*/vendor/bundle'
```

Globs are zsh-expanded at scan/clean time. `mclmm scan`, `mclmm cache`, and `mclmm clean` automatically include them. Config lives at `~/.config/mclmm/paths.conf` (one path per line, `#` for comments).

## Flags

| Flag | Effect |
|---|---|
| `--dry-run` | Show what would be removed, delete nothing |
| `-y`, `--yes` | Skip confirmation prompts |
| `-a`, `--all` | Skip the pickers: list every item with its size, ask once, then remove all of it. With `-y`, no question. `node_modules` is never included |
| `--trash` | Move to `~/.Trash` instead of permanent delete |
| `--system` | Also touch `/Library/Caches` (prompts for sudo) |
| `--no-report` | `scan`: do not write the HTML report |
| `--no-open` | `scan`: write the HTML report but do not open it |
| `-h`, `--help` | Help |

## Safety

- **`scan`/`storage` never delete anything.** `scan` only writes its report (see below).
- Every destructive command shows total size and asks before deleting; combine with `--dry-run` first.
- `--trash` makes deletions recoverable from Finder.
- System caches require explicit `--system` + sudo; never touched otherwise.
- `xcode` and `android` skip cleanup while `xcodebuild`, `swift-build`, `swift-frontend` or a Gradle wrapper build is running. Xcode quits only after you select something to remove.
- With `-y` or from a schedule, `xcode` removes only `ORPHAN` and idle build output, and never touches Archives or simulator content.
- `~/.cache/codex-runtimes` and `~/Library/Caches/org.swift.swiftpm` are always kept.
- The build scan skips `.claude/worktrees`, so `.build` folders inside agent worktrees are not listed. `scan` lists those worktree folders but never cleans them, because they can hold uncommitted work.

## Releasing

Cut a new version and update the Homebrew tap in one step:

```bash
./release.sh 1.1.0
```

It bumps `VERSION`, commits, tags `v1.1.0`, pushes, computes the tarball
`sha256`, and updates the formula in [`mantrandev/homebrew-tap`](https://github.com/mantrandev/homebrew-tap).
Afterwards, any machine updates with `brew update && brew upgrade mclmm`.

## Beyond the reference project

Additions over mac-cleaner-cli: smart-scan with nested-path de-dup (accurate totals), package-manager cache cleanup, full app-residue uninstall keyed by bundle id, `--trash` recoverable mode, `--dry-run`.
