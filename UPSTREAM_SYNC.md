# Keeping this fork in sync with upstream

This repository is a fork of [Moonfin-Client/Roku](https://github.com/Moonfin-Client/Roku).
The fork's work lives on the `streamarr-fork` branch (the default branch). `master`
tracks upstream and carries no fork changes.

The fork is laid out so that an upstream merge touches as little fork code as
possible: fork logic lives in fork-owned files, and upstream files only carry
thin hooks into them.

## Where the fork's code lives

Fork-owned (upstream never has these files, so they never conflict):

| Path | What it is |
| --- | --- |
| `source/streamarr/*.bs` | Fork logic pulled out of upstream `source/` files. `<name>Fork.bs` belongs to `source/.../<name>.bs` and is imported by it (same namespace where the upstream file uses one). |
| `components/streamarr/hooks/*.bs` | Fork logic pulled out of upstream components. `<Component>Fork.bs` is imported by `<Component>.bs`, so it runs in that component's scope (`m` is the component). |
| `components/streamarr/StreamarrTask.*` | Streamarr backend calls. |
| `components/indie/*` | Indiearr (YouTube) catalogue and task. An Indiearr title opens on the stock detail screen (`source/streamarr/indieDetailOpen.bs`, filled in by `source/streamarr/indieDetailFork.bs`). |
| `source/utils/streamarr.bs`, `source/utils/indiearr.bs`, `source/utils/virtualWatched.bs` | Fork helpers: Streamarr/Indiearr clients and synced watched marks for seasons the library doesn't hold. |
| `images/youtube-network-tile.png`, `source/static/whatsNew/3.1.*.md` | Fork assets and release notes. |
| `test/virtual-watched.bs` | Fork test. |
| `UPSTREAM_SYNC.md` | This file. |

Hooks in upstream-owned files: every one is marked with a `streamarr-fork`
comment. List them all with:

```sh
git grep -n "streamarr-fork" -- ':!source/streamarr' ':!components/streamarr'
```

A hook is one of:

- an `import "pkg:/.../<name>Fork.bs"` line under the file's imports,
- a one-line call into a fork function (`if stageForkKeyEvent(key, press) then return true`),
- a small inline change that can't be moved (a changed default, label, constant or
  condition), with the marker on the line or just above it.

Files that can't hold a comment, so they carry unmarked fork changes:

- `settings/settings.json`: the Streamarr/Indiearr address settings, the New
  Movies/New Series row toggles, and `seerr.enabled` defaulting to `true`.
- `manifest` and `package.json`: the fork's version number (see below).

## Syncing with upstream

One-time setup in a clone:

```sh
git remote add upstream https://github.com/Moonfin-Client/Roku.git
```

Each sync:

```sh
git fetch origin
git fetch upstream
git switch -c sync/upstream-YYYY-MM-DD origin/streamarr-fork
git merge upstream/master
```

Always merge; never rebase `streamarr-fork` onto upstream, and never squash the
merge. Keeping upstream's commits as ancestors is what lets the next sync only
bring in what is new.

### Resolving conflicts

Conflicts land only in upstream files that carry hooks. For each one:

1. Take upstream's version of the file (`git checkout --theirs <file>` is a good
   start when the hunk is large).
2. Put the fork's hooks back: compare against `git show origin/streamarr-fork:<file>`
   and re-add each `streamarr-fork` line or block in the same place.
3. If upstream renamed or moved the function a hook sat in, move the hook with
   it. The fork function it calls does not change.
4. If upstream now does what a fork hook did, drop the hook and, if nothing else
   calls it, the fork function.

Things to check after a merge:

- Fork-owned files call upstream functions directly. If upstream renamed or
  removed one, `npm run lint` reports it as `Cannot find function`.
- `test/server-compatibility.mjs` is upstream's test harness with two fork
  lines (marked `streamarr-fork`) that add `source/streamarr/themeChromeFork.bs`
  and `source/streamarr/settingsSyncFork.bs`, because the harness concatenates
  `themeChrome.bs` and `settingsSync.bs` functions that call into them. Keep
  those lines when upstream edits the harness.
- New upstream detail screens that import `seerrDetailHost.bs` must declare the
  `holdMenuChanged` and `holdMenuSelectSeason` interface functions (see the
  comment above the hold menu in `source/streamarr/seerrDetailHostFork.bs`).

### Verify

```sh
npm ci
npm run lint
node test/server-compatibility.mjs
node test/details-extras-starter.mjs
node test/media-bar-looks.mjs
npm run build
```

`npm test` runs the three tests in order and stops at the first failure.
Compare against the same commands on `streamarr-fork` before the merge: a sync
should not add failures. Known failure at the time of writing:
`server-compatibility` reports "inks its picked chip" for two themes, because
the fork's readable-ink rule (`themeChrome.ContrastInk`) changes the picked chip's
ink that upstream's test expects.

Then sideload the build (`out/Moonfin_Roku_v*.zip`) on a Roku and smoke test:
Home rows, a Seerr title's Play and Add to library, hold OK on a season, and a
YouTube (Indiearr) title.

### Version and release notes

The fork numbers its builds above upstream's (3.4.x while upstream is 3.1.x).
After a sync, bump `build_version` in `manifest` and `version` in `package.json`
together, and keep the fork's number when upstream changes its own. Add a
`source/static/whatsNew/<version>.md` note when the build changes what viewers
see.

### Open the pull request

Push the branch and open a pull request into `streamarr-fork`. Merge it with a
merge commit (not squash or rebase) so upstream's history stays an ancestor.
