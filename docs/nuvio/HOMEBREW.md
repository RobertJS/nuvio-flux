# Homebrew Channel repository

Nuvio Flux publishes its own Homebrew Channel repository so a TV can find and update builds from
this fork without a direct `.ipk` install. It is an **unofficial** repository maintained in this
fork (`RobertJS/nuvio-flux`): it is not in the default webosbrew catalogue and is not connected to
upstream `Rofocale11/nuvio-native`'s feed.

## Status & setup prerequisites

The feed is published from this repository's GitHub Pages site at:

`https://robertjs.github.io/nuvio-flux/repo.json`

Before the feed goes live on a fork:

1. In GitHub repository **Settings → Pages**, set **Source** to **GitHub Actions**.
2. In **Settings → Secrets and variables → Actions**, add the `TMDB_API_KEY` repository secret so
   `build-ipk.yml` can build a release package.
3. Publish a tagged release (`v*`) matching `pkg/appinfo.json`, `ipkroot/ctl/control`, and
   `rust-modules/Cargo.toml` — or run `build-ipk.yml` manually first to test building a `.ipk`
   artifact without creating a release.

Until Pages is enabled and a release deployment succeeds, install directly from
[Releases](https://github.com/RobertJS/nuvio-flux/releases) with
[webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop).
No custom domain is used: the upstream `site/CNAME` (`plxnative.com`) is removed, and the feed
workflow never stages it.

## Install from the TV

1. Open **Homebrew Channel → Settings → Add repository** and enter
   `https://robertjs.github.io/nuvio-flux/repo.json`.
2. Go back to **Browse**, open **Nuvio Flux** and choose **Install**.
3. Sign in with your Nuvio account in the app so it can import addons and profiles and sync
   watch progress.

No root access is needed: the app runs jailed under Developer Mode. Developer Mode sessions
expire, and apps installed through them are removed when that happens — renew the session or
reinstall.

> **Side-by-side install:** Nuvio Flux uses its own package ID (`com.nuvioflux.app`), so it installs
> alongside Nuvio Native (`com.nuvionative.app`) on the same TV without replacing it.

## How it is produced

- `.github/workflows/build-ipk.yml` runs `webosbrew-gen-manifest` for every tagged release and
  attaches `com.nuvioflux.app.manifest.json` beside the `.ipk` and `ipk.sha256`.
- `.github/workflows/homebrew-repo.yml` reads the newest release after it is published, validates
  the manifest against its IPK (id, version, SHA256, size, root requirement), and writes
  `repo.json`, the manifest, a short description page, and an index into the Pages artifact. Both
  workflows derive URLs dynamically from `${{ github.repository }}` (`RobertJS/nuvio-flux`).
- `ci/nuvio_homebrew.py` is the generator and validator. `python3 ci/nuvio_homebrew.py --selftest`
  is a `make check` gate. Homebrew Channel verifies the SHA256 on the television; a manifest that
  disagrees with its IPK is refused here rather than served.
- NOTE on triggering: a `release: published` event does NOT fire for a release created by
  `build-ipk.yml`, because GitHub never starts a workflow from an event caused by `GITHUB_TOKEN`.
  The feed is therefore chained on `workflow_run`: it runs when `build-ipk` completes successfully
  on a `v*` tag push. There is no `push` trigger: editing this workflow, `ci/nuvio_homebrew.py`,
  `ci/dependencies.json`, or `ci/check-python-steps.txt` does not rebuild the feed — only a
  successful `v*` `build-ipk` run or a manual dispatch does. Manual re-run (and checking
  `https://robertjs.github.io/nuvio-flux/com.nuvioflux.app.manifest.json` serves the new version
  with matching sha256):
  `gh workflow run homebrew-repo.yml -R RobertJS/nuvio-flux`.
