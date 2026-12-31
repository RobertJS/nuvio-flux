<!-- Fork Nuvio: the repository landing page presents Nuvio Flux (a fork of Nuvio Native), not upstream's Plex client; keep in sync with docs/nuvio/README.md. Upstream's original is in git history. -->

# Nuvio Flux

Fast-moving LG webOS fork of [Nuvio Native](https://github.com/Rofocale11/nuvio-native) — built for side-by-side testing, quick fixes, and open feedback.

[Latest release](https://github.com/RobertJS/nuvio-flux/releases) · [Compatibility](docs/nuvio/COMPATIBILITY.md) · [Issues](https://github.com/RobertJS/nuvio-flux/issues) · `GPL-3.0-or-later`

Nuvio Flux is an unofficial, free, open-source Nuvio client for LG webOS televisions. It builds on **Nuvio Native** (itself a fork of **Płyń**, formerly **PlxNative**) as a separate app you can install next to the original to test fixes and small improvements without touching your main setup. Everything runs directly on the TV — no companion server and no PC left running.

## Why Flux?

- **Side-by-side safe.** Uses its own package ID (`com.nuvioflux.app`), so it installs alongside Nuvio Native without overwriting it.
- **Focused on quick iteration.** Starts a clean `0.1.x` line for testing fixes, UI polish, and real-world TV feedback.
- **Upstream-friendly.** Pulls improvements from `Rofocale11/nuvio-native` when ready, while keeping all Flux issues, releases, and Homebrew feed isolated here.
- **Respects addon stream order.** Streams returned by addons such as AIOStreams keep their original array order instead of being re-sorted internally.

> **Early testing notice:** Nuvio Flux is actively maintained for personal testing first and open to anyone who wants to try it. If you hit a problem, open an issue in this repository (not upstream).

## Get started

No rooted TV is required.

1. **Install the app.** Turn on **Developer Mode** on your LG webOS TV, then choose one option:
   - **Homebrew Channel:** go to **Settings → Add repository** and enter
     `https://robertjs.github.io/nuvio-flux/repo.json` (available once GitHub Pages is enabled and a `v*` tag release has been published in this repository).
   - **Direct `.ipk`:** download the latest `.ipk` from [Releases](https://github.com/RobertJS/nuvio-flux/releases) and install it with [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop).
2. **Sign in once.** Open the app and sign in with your Nuvio account. Your addons and profiles sync automatically.
3. **Find something to watch.** Browse Home, search, or open your Watchlist. Pressing a title opens its details first; Play picks a stream, and you can choose another source from the **Streams** menu.

> **Side-by-side install:** Nuvio Flux uses its own package ID (`com.nuvioflux.app`, debug `com.nuvioflux.app.debug`, nightly `com.nuvioflux.app.nightly`), so it installs alongside Nuvio Native (`com.nuvionative.app`) on the same TV without overwriting it.

> **Developer Mode note:** LG's Developer Mode sessions expire periodically. When a session lapses, apps installed through it are removed — renew it, reinstall, and sign in again. Your watch progress lives in your account.

## What it does

- **Your addons, one library.** Movies, series, catalogues, and search from the Stremio/Nuvio addons you already use.
- **Playback without a server.** A pure-Rust BitTorrent engine (`seedpipe`) built into the app streams directly on the TV inside a bounded memory window. The stream picker shows resolution, codec, HDR, size, and bitrate up front.
- **Detail pages with the extras.** Cast and crew, trailers, collections, and person pages, with TMDB metadata and PostersPlus artwork. Skip-intro and skip-credits buttons appear when timings exist for that file.
- **Live TV from your addons.** Channel catalogues from your addons become a Live TV lineup inside the app.
- **Profiles, watchlist, and resume.** Up to six profiles with optional TV PINs, plus Watchlist sync, watch progress, Continue Watching, and Up Next.
- **Playback diagnostics.** Peers, delivery rate, and buffer health in one panel while playing — useful both for troubleshooting and for bug reports.

## Screenshots

Screenshots below are inherited from the upstream Nuvio Native baseline on an LG webOS TV with real addon data. Posters and clips belong to their owners; metadata comes from TMDB and installed addons.

![Nuvio Native home page](docs/nuvio/screenshot/home-page.png)

<table align="center" cellpadding="8" style="width: 1152px; margin: 0 auto;">
<tr>
<td align="center" width="560" style="width: 560px;"><img src="docs/nuvio/screenshot/detail-page.png" width="560" style="width: 560px;" alt="Detail page"><br><strong>Detail page</strong></td>
<td align="center" width="560" style="width: 560px;"><img src="docs/nuvio/screenshot/watchlist.png" width="560" style="width: 560px;" alt="Watchlist"><br><strong>Watchlist</strong></td>
</tr>
<tr>
<td align="center" width="560" style="width: 560px;"><img src="docs/nuvio/screenshot/whos-watching.png" width="560" style="width: 560px;" alt="Profile picker"><br><strong>Profiles</strong></td>
<td align="center" width="560" style="width: 560px;"><img src="docs/nuvio/screenshot/detail-enrichment.png" width="560" style="width: 560px;" alt="Cast and extras"><br><strong>Cast &amp; extras</strong></td>
</tr>
<tr>
<td align="center" width="560" style="width: 560px;"><img src="docs/nuvio/screenshot/settings.png" width="560" style="width: 560px;" alt="Settings"><br><strong>Settings</strong></td>
<td align="center" width="560" style="width: 560px;"><img src="docs/nuvio/screenshot/search.png?v=2" width="560" style="width: 560px;" alt="Search"><br><strong>Search</strong></td>
</tr>
</table>

## Good to know

- **Compatibility.** Startup is checked against a wide webOS firmware matrix in CI, but playback is only verified on televisions where a release has actually been watched. See [Compatibility](docs/nuvio/COMPATIBILITY.md) for the inherited upstream baseline and to track Nuvio Flux test results.
- **Privacy & local data.** Sign-in, addons, profiles, and watch state live in one local store on the TV. There is no separate Nuvio Flux account; the app communicates only with the services and addons you sign into, plus optional update checks against this repository's GitHub Releases.
- **Upstream sync policy.** This fork pulls improvements from `Rofocale11/nuvio-native` as needed and does not push changes or notifications back upstream unless explicitly intended.
- **Best-effort maintenance.** Built and tested openly as a personal fork. Bug reports and test feedback from other LG webOS TVs are welcome in [Issues](https://github.com/RobertJS/nuvio-flux/issues) and [Discussions](https://github.com/RobertJS/nuvio-flux/discussions).

<details>
<summary>Documentation</summary>

Technical documentation:

- [Architecture](docs/nuvio/ARCHITECTURE.md) — components, storage, and identity
- [Playback](docs/nuvio/PLAYBACK.md) — how a stream gets from an addon to the screen
- [Torrent engine](docs/nuvio/TORRENT-ENGINE.md) — budgets and stream resolution
- [TMDB](docs/nuvio/TMDB.md) — where enrichment is used, and where it isn't
- [Homebrew Channel repository](docs/nuvio/HOMEBREW.md) — setting up and publishing `repo.json`
- [Release guide](docs/nuvio/RELEASE.md) — cutting a `.ipk` release in this fork

Pull requests and test reports are welcome. For larger changes, open an issue first to align on scope.

</details>

## Attribution

Nuvio Flux is a fork of [Nuvio Native](https://github.com/Rofocale11/nuvio-native) (© Rofocale11), which is itself a fork of Płyń, formerly PlxNative (`GPL-3.0-or-later`; upstream © Gleb Linnik and contributors).

This product uses the TMDB API but is not endorsed or certified by TMDB. Posters by PostersPlus. Torrent playback is powered by [seedpipe](https://github.com/lieranderl/seedpipe) (Apache-2.0), a pure-Rust BitTorrent engine vendored in this repository; third-party notices ship with each release.

Independent and unofficial; not affiliated with Plex, Inc., LG Electronics Inc., Stremio, or Nuvio.

Upstream lineage: [Nuvio Native](https://github.com/Rofocale11/nuvio-native) · [PlxNative README](https://github.com/plxnative/plx-native/blob/main/README.md).
