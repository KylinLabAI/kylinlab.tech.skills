---
name: safe-storage-cleanup
version: 1.0.0
display_name: 安全存储清理
display_name_en: Safe Storage Cleanup
description: Recover local disk space by safely finding and cleaning temporary files, caches, logs, trash, developer build artifacts, and package-manager caches on macOS, Windows, or Linux. Use this skill whenever the user says disk, storage, startup disk, C drive, temp files, cache, logs, cleanup, clean useless files, system says storage is almost full, or asks what can be deleted safely to save local storage.
description_zh: 通过安全地查找和清理 macOS、Windows 或 Linux 上的临时文件、缓存、日志、废纸篓、开发者构建产物以及包管理器缓存，释放本地磁盘空间。当用户提到磁盘、存储、启动磁盘、C 盘、临时文件、缓存、日志、清理、清除无用文件、系统提示存储空间不足，或询问哪些内容可以安全删除以节省本地存储时，使用该技能。
description_en: Recover local disk space by safely finding and cleaning temporary files, caches, logs, trash, developer build artifacts, and package-manager caches on macOS, Windows, or Linux. Use this skill whenever the user says disk, storage, startup disk, C drive, temp files, cache, logs, cleanup, clean useless files, system says storage is almost full, or asks what can be deleted safely to save local storage.
compatibility: Requires only shell access and Python 3 for the bundled helper. Supports macOS, Windows, and Linux workflows with dry-run first and explicit apply before deletion.
---

# Storage Cleanup

Recover local storage without silently deleting user data. Favor built-in OS cleanup tools and an allowlisted dry-run scan before removing anything.

## Initialization Contract

If the user asks to initialize, set up, or install tools for this skill, run
`python <skill>/scripts/init.py`.

For normal cleanup requests, do not preflight-check dependencies. Run the
bundled helper directly. If Python is missing at runtime, stop and ask the user
to initialize the skill first with `python <skill>/scripts/init.py`.

## Workflow

1. Identify the host platform and list the targets that will be scanned.

```bash
python3 ./scripts/storage_cleanup.py --list-targets
```

2. Check free space and large categories first using the built-in OS tools. See the per-platform reference doc for the exact tools and commands:
   - [macOS](./references/macos-cleanup.md)
   - [Windows](./references/windows-cleanup.md)
   - [Linux](./references/linux-cleanup.md)

3. On macOS, run the read-only residual audit **before** any cleanup. It finds
   launchd dead references, abnormal jobs, empty-shell plists, helper/daemon
   pairing mismatches, orphan launchd override keys, per-app residual folders
   whose app is no longer installed, **developer caches discovered
   structurally with multi-version analysis** (it flags stale versions per
   group — all-but-latest — as reclamation candidates), a **hidden-usage
   reconciliation** section (local APFS snapshots, purgeable space, Spotlight
   index status, open-deleted files — the sinks that make `df` and `du`
   disagree), and **large stale home dot-directories** whose owning app is
   likely uninstalled (review candidates, e.g. leftover AI IDE data). The
   audit never deletes anything and learns the per-tool details from
   [references/macos-cleanup.md](./references/macos-cleanup.md), not a hardcoded
   tool list.

   ```bash
   python3 ./scripts/macos_audit.py
   python3 ./scripts/macos_audit.py --json   # machine-readable summary
   ```

   Treat the `?` findings as *review* items: the orphan residual folders can be
   reclaimed by the helper's `safe` orphan scans; the launchd/plist findings
   need manual confirmation (see the macOS reference for the exact
   `launchctl bootout` / `disable` / `rm` sequence); the developer-cache
   findings are sized and version-grouped so you can keep the latest version per
   tool and drop the rest; the dot-directory candidates need confirmation that
   the owning app/IDE (and any editor extension) is really gone.

4. Run the bundled helper in dry-run mode. It scans only known temporary/cache/log locations for files older than the age threshold.

```bash
python3 ./scripts/storage_cleanup.py --min-age-days 7
```

On Windows, use `py -3` or `python` instead of `python3` if that is how Python is installed.

5. Review the report with the user. Explain what will be removed, what will regenerate, and what will only be suggested.
6. Delete only after explicit user approval. Use the smallest set of options that matches the approved cleanup.

```bash
python3 ./scripts/storage_cleanup.py --min-age-days 7 --apply
```

7. Recheck free space and report:
   - space before and after;
   - targets cleaned;
   - skipped paths or permission errors;
   - follow-up manual actions if built-in OS cleanup can reclaim more.

## Cleanup Levels

Use conservative levels. Do not jump to broad deletion just because the disk is low.

### Safe Default

Run without extra include flags. This covers user temp folders, user caches, app logs, crash reports, and browser/system cache folders that are safe to regenerate.

Cache cleanup is **app-aware and safe by construction** — it never does a blanket
`rm -rf ~/Library/Caches/*`:

- **Orphan caches** (a cache/container folder whose owning app is no longer
  installed) are removed in full. These can never regenerate, so they are pure
  junk — this is usually the biggest silent reclaim from long-ago uninstalled apps.
- **Caches of still-installed apps** keep only files older than the age threshold
  (default 7 days); recent cache is left so the app doesn't misbehave.
- **Other orphan app-residual folders** are removed in full when the owning app
  is uninstalled and the folder name looks like a bundle id: `~/Library/Caches`,
  `~/Library/Containers`, `~/Library/HTTPStorages`, `~/Library/WebKit`,
  `~/Library/Saved Application State` (`<bundle-id>.savedState`), and
  `~/Library/Group Containers`. Folders of still-installed apps are never
  touched.
- **Logs** keep only entries older than 7 days (`--min-age-days 7` default); the
  helper never deletes recent logs or does `rm -rf ~/Library/Logs/*`.
- **Updater caches** (`~/Library/Caches/*-updater`, `*Updater`, `electron`,
  `electron-builder`, `*.ShipIt`) — pure download staging that self-heals on
  the next update check; children older than the age threshold are removed so
  an in-flight update is never interrupted. The generic orphan scan skips
  these names and hands ownership to this target, so a still-installed app's
  staging dir can never be bulk-removed by mistake.
- Folders whose name can't be matched to an installed app are skipped, not deleted.

```bash
python3 ./scripts/storage_cleanup.py --min-age-days 7
python3 ./scripts/storage_cleanup.py --min-age-days 7 --apply
```

### Developer Caches

Use when the user is a developer or the dry-run shows Xcode, Visual Studio, Gradle, Maven, or Cargo caches are large. Expect first builds or IDE startup to be slower after cleanup.

```bash
python3 ./scripts/storage_cleanup.py --include-developer --min-age-days 7
python3 ./scripts/storage_cleanup.py --include-developer --min-age-days 7 --apply
```

The `developer` profile also includes **wipe-and-rebuild dependency/build
caches** (`~/.gradle/caches`, `~/go/pkg/mod/cache`, `~/.cargo/registry/cache`,
`~/.cargo/registry/src`, `~/Library/Caches/go-build`, `~/.cache/go-build`).
These are removed **wholesale, without an age threshold**, because the cache
store itself regenerates on the next build — only the re-download/rebuild cost
is paid. Installed toolchains (`~/.cargo/bin`, `~/.rustup/toolchains`) and
simulator devices are never touched. Confirm with the user before applying
this profile: the next build will be noticeably slower.

Reports stay readable on machines with many scan roots: empty roots are
collapsed into a single count line, and `--quiet` prints only the summary
totals (JSON output is unaffected and always includes every target row).

```bash
python3 ./scripts/storage_cleanup.py --min-age-days 7 --quiet
```

### Package Caches

Prefer package-manager commands because they understand their own cache layout (see [public-cleanup-guidance.md](./references/public-cleanup-guidance.md)):

```bash
# npm
npm cache verify
npm cache clean --force

# Python pip
python -m pip cache info
python -m pip cache purge

# pnpm and Yarn
pnpm store prune
yarn cache clean

# Conda
conda clean --all --dry-run
conda clean --all --yes

# Homebrew (macOS)
brew cleanup --dry-run
brew cleanup
```

Use the helper's package cache scan only when command-specific cleanup is unavailable or the user approves direct cache deletion.

```bash
python3 ./scripts/storage_cleanup.py --include-package-caches --min-age-days 30
python3 ./scripts/storage_cleanup.py --include-package-caches --min-age-days 30 --apply
```

### App Logs and Caches (per-app under Application Support)

Beyond CodeBuddy, the `safe` profile also scans **every** app directory under
`~/Library/Application Support/*` for the well-known regenerable subfolders —
`Logs`, `logs`, `Cache`, `Caches`, `CrashReport`, `CrashReporter`,
`DiagnosticReports` — and age-expires files inside them (default 7 days). This is
app-aware: only those named subfolders are touched; all other app data (and the
`Data`/user-content trees) is left alone. It never does a blanket `rm -rf` of
Application Support.

```bash
python3 ./scripts/storage_cleanup.py --min-age-days 7
python3 ./scripts/storage_cleanup.py --min-age-days 7 --apply
```

CodeBuddy apps get the same treatment from their dedicated targets (plus their
Electron caches and snapshot-image cache), so they are skipped by the generic
scan to avoid double counting.

### App Logs and Caches (CodeBuddy)

CodeBuddy-related log, crash, and cache folders are covered by the `safe`
profile (no extra flag needed). They are age-limited so recent files survive:

- `~/Library/Application Support/CodeBuddyExtension/Logs` — extension logs (regen each launch).
- `~/Library/Application Support/CodeBuddyExtension/Cache` — extension cache.
- `~/Library/Application Support/CodeBuddy CN/logs` — CN app logs.
- `~/Library/Application Support/CodeBuddy CN/CrashReport` — crash dumps (junk).
- `~/Library/Application Support/CodeBuddy CN/{Cache,CachedData,Code Cache,GPUCache,DawnGraphiteCache,DawnWebGPUCache}` — regenerable Electron caches.

```bash
python3 ./scripts/storage_cleanup.py --min-age-days 7
python3 ./scripts/storage_cleanup.py --min-age-days 7 --apply
```

**User data is excluded by default.** `~/Library/Application Support/CodeBuddyExtension/Data`
holds conversation history and generated artifacts (json/md/py/rs/yml) — treat it
as user data. It is only cleaned when the user explicitly opts in, and even then
only files older than the age threshold are removed:

```bash
python3 ./scripts/storage_cleanup.py --include-app-data --min-age-days 7
python3 ./scripts/storage_cleanup.py --include-app-data --min-age-days 7 --apply
```

The `--include-app-data` run also removes the snapshot screenshot cache
(`Data/*/.../history/*/*/assets`) **wholesale** — these are captured previews,
not conversation content, so age does not matter and every matching folder is
deleted at once.

### Trash Or Recycle Bin

Emptying trash can permanently remove files the user may still expect to recover. Ask explicitly before using this level.

```bash
python3 ./scripts/storage_cleanup.py --include-trash --min-age-days 30
python3 ./scripts/storage_cleanup.py --include-trash --min-age-days 30 --apply
```

For OS-specific trash/recycle handling (Storage Sense on Windows, Trash on macOS/Linux), see the per-platform reference docs.

### Log Folders

Opt-in (`--include-logs`). Scans any per-app folder named `log` or `logs` (all
casings — `log`, `Log`, `logs`, `Logs`) under common user-data roots — e.g.
`%LOCALAPPDATA%\*\logs`, `~/Library/Application Support/*/logs`,
`~/.cache/*/logs` — and keeps only the latest `--log-min-age-days` (default
**3**) of entries; anything older is removed. This is safe: logs regenerate, and
deleting old logs never logs you out or removes user data. Use it to cap log
growth from chatty apps (IDE extensions, dev servers, agents) without touching
caches, temp, or anything else.

```bash
python3 ./scripts/storage_cleanup.py --include-logs
python3 ./scripts/storage_cleanup.py --include-logs --log-min-age-days 3 --apply
```

The `logs` profile has its own shorter default (3 days) so recent debug history
is preserved while stale logs are trimmed. The global `--min-age-days` (default
7) still governs the temp/cache/log targets in the `safe` profile.

For OS-specific trash/recycle handling (Storage Sense on Windows, Trash on macOS/Linux), see the per-platform reference docs.

## Safety Rules

- Always run dry-run first unless the user already gave a precise delete command.
- Never use broad commands such as `rm -rf ~/Library/Caches/*`, `rm -rf ~/Library/*`, `rm -rf %LOCALAPPDATA%`, `rm -rf ~/.cache/*`, `del /s C:\Windows\Temp`, or recursive delete from a drive root.
- macOS cache cleanup is app-aware: only **orphan** cache/container folders (whose app is no longer installed) are removed entirely. Caches of still-installed apps are never bulk-removed — only files older than the age threshold are cleaned.
- Login/session safety: cookies (`~/Library/Cookies`, browser `Application Support`), Keychain (`~/Library/Keychains`), and app sign-in tokens (`~/Library/Application Support`, installed `Containers`) are never touched. Deleting `~/Library/Caches` does **not** log the user out. On a freshly set-up laptop, caches are recent (kept by the 7-day rule) and orphans are rare, so cleanup will not force re-authentication.
- Do not follow symlinks or junctions while cleaning.
- Avoid deleting files modified recently; default to 7 days for OS temp/cache/logs and 30 days for package caches or trash. Logs are limited to 7+ days and recent logs are always kept.
- Treat cloud-synced folders, Downloads, Desktop, Documents, media libraries, virtual machines, databases, Docker volumes, and local Git worktrees as user data.
- For Docker, avoid `--volumes` unless the user confirms containers do not rely on those volumes for data.

## Platform References

Read the matching platform doc for built-in OS tools, safe-to-clean locations, developer and package cache paths, what not to delete, useful commands, and vendor links:

- [macOS cleanup guidance](./references/macos-cleanup.md)
- [Windows cleanup guidance](./references/windows-cleanup.md)
- [Linux cleanup guidance](./references/linux-cleanup.md)
- [Public cleanup guidance](./references/public-cleanup-guidance.md) — cross-platform package-manager commands (npm, pip, pnpm, Yarn, conda, Homebrew) and Docker pruning.
