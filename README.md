# elementary OS Patches

Personal patches for elementary OS packages — bug fixes and improvements that
bother me enough to maintain them locally.

> **Note:** Patches in this repo are AI-assisted and reviewed/tested by me.
> elementary OS does not accept AI contributions upstream, so these live here
> for anyone who finds them useful.

## Packages

| Package | Patches | Description |
|---------|---------|-------------|
| [io.elementary.notifications](pkgs/io.elementary.notifications/) | [series](pkgs/io.elementary.notifications/series) | <ul><li>Fix bubbles that never appear, or appear as a rectangle of stale screen content. The carousel's initial `scroll_to` is a no-op until the widget has an allocation, which a toplevel lacks at map time, so the bubble can stay on the blank placeholder page — leaving the window unpainted, and `page_changed` reading it as a swipe-to-dismiss. Re-assert `scroll_to` from a tick callback until it lands, and only trust a page mismatch as a dismissal once the overlay page has actually been reached. ([#10](https://github.com/svandragt/elementaryos-patches/issues/10), [#13](https://github.com/svandragt/elementaryos-patches/issues/13))</li><li>Keep the 5 most recent bubbles on screen instead of auto-hiding after 4s; only evict the oldest once a 6th arrives. Urgent notifications are never evicted. ([#14](https://github.com/svandragt/elementaryos-patches/issues/14))</li></ul><br>Focus stealing is handled compositor-side by gala's `fix-notification-focus-steal-x11.patch`, not here. |
| [gala](pkgs/gala/) | [series](pkgs/gala/series) | <ul><li>Stop crash loop from unbalanced `WorkspaceManager.thaw_remove` when a workspace is added outside a swipe gesture ([#2](https://github.com/svandragt/elementaryos-patches/issues/2))</li><li>Prevent focus-stealing on attention demand ([#3](https://github.com/svandragt/elementaryos-patches/issues/3))</li><li>Never let notification bubbles hold keyboard focus on X11 (mutter's focus-on-map races the daemon's user-time hint — bounce focus back to the MRU window) ([#12](https://github.com/svandragt/elementaryos-patches/issues/12))</li><li>Fix the title-bar right-click menu opening as an empty bubble. Gala exported the menu object from its name-acquired callback, so the name appeared on the bus a moment before the object did; a client that built its `GDBusMenuModel` in that gap had its subscription refused and GLib never retried, leaving the menu empty for the life of the daemon. Export the model and action group before owning the name, and watch the name daemon-side so a gala restart rebuilds the menu ([#22](https://github.com/svandragt/elementaryos-patches/issues/22))</li><li>Stop the crash loop on gala startup: `x11_set_window_pass_through` dereferenced a null shape-rectangle list for a shell window whose X window was already gone, and `thaw_remove` aborted on an unmatched thaw from the workspace-added jump path ([#23](https://github.com/svandragt/elementaryos-patches/issues/23))</li><li>Stop gala segfaulting on exit, which made the unit fail and ended the whole session (e.g. on `ep restart gala`): `BackgroundContainer`'s destructor looked up the monitor manager through the backend, but mutter frees the backend before gala's actors are destroyed. The destructor is removed; Vala's signal connection already disconnects on dispose ([#25](https://github.com/svandragt/elementaryos-patches/issues/25))</li><li>Stop gala aborting on exit, which also failed the unit and ended the session: mutter asserts that no X11 pointer barriers remain when it frees the backend, but the hot corners kept theirs because mutter never releases the gala plugin. Remove the hot corners when the display emits `closing` ([#26](https://github.com/svandragt/elementaryos-patches/issues/26))</li></ul> |
| [io.elementary.terminal](pkgs/io.elementary.terminal/) | [series](pkgs/io.elementary.terminal/series) | <ul><li>Restore double-click on empty tab bar to open a new tab (GTK4 regression) ([#6](https://github.com/svandragt/elementaryos-patches/issues/6))</li><li>Open OSC 8 hyperlinks on ctrl-click ([#7](https://github.com/svandragt/elementaryos-patches/issues/7))</li><li>Add "Set Title…" to the tab context menu</li></ul> |
| [pantheon-files](pkgs/pantheon-files/) | [series](pkgs/pantheon-files/series) | Double-click on empty tab bar opens a new tab (matches terminal behavior) ([#8](https://github.com/svandragt/elementaryos-patches/issues/8)) |
| [appcenter](pkgs/appcenter/) | [series](pkgs/appcenter/series) | Don't show AppCenter in the dock with a "0" badge when there are no pending updates ([#1](https://github.com/svandragt/elementaryos-patches/issues/1)) |
| [plank](pkgs/plank/) | [series](pkgs/plank/series) | Stop a left-edge dock from shifting inward by its own width after resume from standby (and on monitor/resolution changes). The Ubuntu positioning patch uses the monitor workarea for non-GNOME desktops, which already has Plank's own reserved strut subtracted — self-referential, and re-triggered whenever the WM re-broadcasts a monitor change. Treat Pantheon like GNOME and use the full monitor geometry. ([#17](https://github.com/svandragt/elementaryos-patches/issues/17)) |
| [slingshot-launcher](pkgs/slingshot-launcher/) | [series](pkgs/slingshot-launcher/series) | Show the selected search result in the Applications Menu. The row highlight only styled `modelbutton:focus`, but the auto-selected first result has `:selected` without `:focus` while you type in the search bar — so it stayed invisible until you arrowed into the list. Style `:selected` too, so the result Enter will launch is always highlighted. ([#19](https://github.com/svandragt/elementaryos-patches/issues/19)) |
| [xdg-desktop-portal-pantheon](pkgs/xdg-desktop-portal-pantheon/) | [series](pkgs/xdg-desktop-portal-pantheon/series) | <ul><li>Close the screen-share picker when the app closes its session. Slack starts several ScreenCast sessions per share and closes most of them while their pickers are still open; the portal left those pickers on screen, and Share in one of them failed.</li><li>Let screen recorders record the pointer track (METADATA cursor mode). Backport of upstream 8.3.0.</li></ul> |

Target: elementary OS 8 (Ubuntu 24.04 / noble).

## Tools

| Tool | Description |
|------|-------------|
| [crash-dashboard](crash-dashboard/) | Sentry-style POC crash dashboard: single Go binary that collects crashes from `coredumpctl` and Apport, groups them into issues with stack traces, and serves a localhost web UI. Also runs as a minimal MCP server (`-mcp`) so an AI assistant can list, inspect, and resolve reported crashes. See its [README](crash-dashboard/README.md). |

Patch series live under `pkgs/`; `scripts/` and `crash-dashboard/` are
tooling, not patch series.

## Install a patched package (end users)

If you just want a patched build of one of these packages on your own machine —
no contributing, no patch authoring — this is the short path.

### 1. Prerequisites (one time)

```bash
sudo apt install quilt git build-essential devscripts
```

`apt source` and `apt build-dep` need a `deb-src` line for the elementary
archive enabled in `/etc/apt/sources.list` (or a file in
`/etc/apt/sources.list.d/`). Then refresh:

```bash
sudo apt update
```

### 2. Clone and run

```bash
git clone https://github.com/svandragt/elementary-patches.git
cd elementary-patches
chmod +x ep scripts/*.sh
cat quiltrc >> ~/.quiltrc        # one time

./ep apply io.elementary.notifications       # fetch source + apply patches
./ep build io.elementary.notifications --install
```

`--install` runs `sudo dpkg -i` on the freshly built `.deb`. The unpatched
upstream package will be replaced; remove it later with
`sudo apt install --reinstall io.elementary.notifications` to revert.

A new gala build goes live with `./ep restart gala`, which restarts its systemd
user unit in place; windows survive. Don't use `gala --replace` — the unit
restarts itself alongside the manual process and the session fails.

### Reverting

```bash
sudo apt install --reinstall io.elementary.notifications
```

That pulls the unpatched upstream version back from the archive.

## Contributor workflow

The end-user steps above already get you a working dev environment. From there:

### Full command reference

```
ep apply   <package>              Fetch source and apply all patches
ep new     <package> <desc>       Create a new patch (--local for an untracked patch)
ep edit    <package> <file>       Add a file to current patch and open editor
ep refresh <package>              Refresh top patch after editing
ep refresh <package> --rebase     Rebase all patches onto new upstream version
ep build   <package> [--install]  Build package, optionally install it
ep restart <package>              Restart the package's systemd user service (gala)
ep rebuild <package>|--all        Fetch latest source, re-apply patches, build and install
                                  (--no-install to only build, --force to ignore the
                                  up-to-date check)
ep status  [package]              Show patch status
```

### Adding a new patch

```bash
./ep apply   <package>                       # make sure source is ready
./ep new     <package> "fix crash on startup" # create the patch
./ep edit    <package> path/to/file.vala     # add file to patch and open in $EDITOR
./ep refresh <package>                        # finalise the patch
git add pkgs/<package>/
git commit -m "<package>: fix crash on startup"
```

### Updating after a new upstream release

The one-command path — rebuilds every patched package against whatever the
archive currently ships:

```bash
./ep rebuild --all
```

Per package it fetches the latest source, re-extracts it pristine, re-applies
the series (auto-refreshing patches that land with offsets/fuzz), updates
`VERIFIED`, builds and installs. Pass `--no-install` to only build.

Builds can take a while, so each successful rebuild+install stamps
`$WORK_DIR/.ep-built-<package>` with the source version and a hash of the
patch series. While both are unchanged the package is reported as up to date
and skipped — so `ep rebuild --all` is cheap to re-run. Pass `--force` to
rebuild anyway. (The installed version can't be used for this check: a locally
built `.deb` has the same version as the stock archive package.)

A patch that fails outright skips that package and the summary lists it for a
manual rebase:

```bash
./ep refresh io.elementary.notifications --rebase
# Fix any failures (quilt will stop and tell you)
git add pkgs/io.elementary.notifications/
git commit -m "io.elementary.notifications: rebase patches onto 8.x"
```

After a `rebuild` that refreshed patches, review and commit the changed
`.patch` files the same way.

### Local, untracked patches

`ep new <package> <desc> --local` creates the patch under `pkgs/<package>/local/`
instead of `pkgs/<package>/`. That directory is gitignored — for patches you
want built and installed locally but never committed (work in progress,
or changes too speculative/personal for the tracked series). `ep apply`,
`ep rebuild`, and `ep refresh --rebase` all apply the tracked series first,
then `local/` on top, so local patches build on the committed ones.
`ep edit`/`ep refresh` right after `ep new --local` write back to `local/`
automatically. `ep status` lists local patches separately when present.

### Verified-against version

Each package directory contains (or will contain after the next refresh) a
`VERIFIED` file recording the upstream version the patch series was last
refreshed against. It's a breadcrumb, not a lock — `ep apply` still pulls
whatever `apt source` currently ships, but it warns when that version differs
from the recorded one so you know to eyeball the result. `ep refresh` rewrites
`VERIFIED` on success.

To record `VERIFIED` for every package whose patches already apply cleanly
against the current archive, run the one-shot
`./scripts/backfill-verified.sh` (optionally pass package names to limit it).

### Environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `WORK_DIR` | `~/src` | Where source packages are fetched |
| `EDITOR` | `nano` | Editor used by `ep edit` |

## Why not upstream?

These patches were written with AI assistance. elementary OS (and many projects)
don't accept AI-generated contributions due to code review and licensing concerns.
If a patch ever gets rewritten by a human and passes review, it could go upstream.
Permission is hereby granted to integrate the patches upstream.

## Licence

This repo is **GPL-3.0** — same as the upstream packages it patches
(io.elementary.notifications is GPL-3.0). Patch files are derivative works of
the upstream source they apply to and inherit that licence; the wrapper
tooling (`ep`, `scripts/`) is licensed under GPL-3.0 too for simplicity.

See [LICENSE](LICENSE) for the full text.
