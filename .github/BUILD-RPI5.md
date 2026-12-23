# Fork notes: RPi5 builds of LibreELEC 13 + Kodi 22 on GitHub Actions

Fork branch `main` (the default) = `upstream/master` (the LE 13 nightly line) plus the commits below.
The fork's previous `master` is kept as `le12`; LE 12.2 work is on `libreelec-12.2`.



| Change | Where |
|---|---|
| Cached RPi5 build workflow | `.github/workflows/build-rpi5.yml` |
| Kodi patch: don't force `derived_merge=off` on MySQL 8.0+ (same results; "recently added" episode queries ~4× faster on MySQL 8.4) | `packages/mediacenter/kodi/patches/9001-mysql-keep-derived_merge-on-MySQL-8.patch` |
| nano downloads from `ftp.gnu.org` (same tarball): `www.nano-editor.org` times out from GitHub runners and LE's mirror lacks 9.3 | `packages/tools/nano/package.mk` |
| libinput downloads the `.tar.gz`: GitLab sometimes sends gzip data under the `.tar.bz2` name (checksum mismatch) and LE's mirror lacks 1.33.1 | `packages/wayland/libinput/package.mk` |

Kodi is otherwise **stock** (whatever upstream LE pins). The `<cacheslowqueries>` change lives on AMoo-Miki/xbmc branch
`Piers-cacheslowqueries` (22.0rc2-Piers + 1 commit) and is parked: first check whether stale listings still happen
with the cache on. To try it, run the workflow with `kodi_ref=Piers-cacheslowqueries`, or point
`packages/mediacenter/kodi/package.mk` at it as described in "Updating Kodi" below. LE's 32 Kodi patches for RPi5
apply cleanly to RC2.

The old 12.x commits were not carried over:
* `edid-decode` is no longer its own package; upstream now builds it as part of `v4l-utils`.
* Upstream already has a newer `kmscube`.
* The `MemAvailable`→`MemFree` WSL2 hack isn't needed on Actions.


## Running a build

* Push to `main`, click **Actions → Build RPi5 → Run workflow**, or run `gh workflow run build-rpi5.yml`.
  A push that only changes `*.md` files (or an empty commit) does not trigger a build.
* Optional inputs:
  * `kodi_ref` (plus `kodi_repo`, default `AMoo-Miki/xbmc`): build another Kodi branch, tag or sha
    without editing `package.mk`, e.g. a newer rebase of your branch.
  * `ignore_ccache`: start with an empty ccache.
* **First run will likely time out at about 5 h.** That's expected: ccache and sources are still saved.
  Click **Re-run jobs**. Later runs mostly hit the cache.
* Output: an artifact `LibreELEC-RPi5-<sha>` with the `.img.gz` (to flash) and the `.tar` (to update).
  To update, copy the `.tar` to `\\<pi>\Update` and reboot.

## Updating Kodi (if you switch to the fork)

1. Push `Piers-cacheslowqueries` (or a rebase of it) to AMoo-Miki/xbmc.
2. In `packages/mediacenter/kodi/package.mk`, set `PKG_URL` to `https://github.com/AMoo-Miki/xbmc/archive/${PKG_VERSION}.tar.gz`. Set `PKG_VERSION` in `packages/mediacenter/kodi/package.mk` to the new full sha and set `PKG_SHA256=""`.
   The build log prints the checksum it calculates; paste that into `PKG_SHA256`.

## Keeping up with upstream LE nightlies

```sh
git fetch upstream
git rebase upstream/master main
git push --force-with-lease origin main
```

If upstream LE moves Kodi forward and its Kodi patches stop applying on your branch, rebase
`Piers-cacheslowqueries` onto the Kodi hash upstream pins (it is in the comment in `package.mk`).

## Using `<cacheslowqueries>`

`/storage/.kodi/userdata/advancedsettings.xml`:

```xml
<advancedsettings>
  <videolibrary><cacheslowqueries>false</cacheslowqueries></videolibrary>
  <musiclibrary><cacheslowqueries>false</cacheslowqueries></musiclibrary>
</advancedsettings>
```

With the setting off, the Videos and Music windows don't use `special://temp/archive_cache` at all:
nothing is read from it and nothing is written to it. This covers the whole window, including file
and source views, not only library nodes. Kodi clears that cache on startup, and advancedsettings
changes need a restart anyway.
