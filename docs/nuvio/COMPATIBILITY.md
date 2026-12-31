# Nuvio Flux compatibility

Compatibility record for this fork (`RobertJS/nuvio-flux`). Upstream's `docs/compatibility.md`
describes Plex sign-in and Plex Media Server playback on Płyń builds and does not apply here.

## Verified on Nuvio Flux

| Television | Firmware | Build | What was done |
|---|---|---|---|
| LG 55UN71006LB (2020) | webOS 5.6.2 (firmware `04.64.00`) | Published `com.nuvioflux.app_0.1.2_arm.ipk` (`FLAVOR=stable RELEASE=1`), installed via Homebrew Channel, 2026-12-31 | Maintainer installed side by side with Nuvio Native, updated via Homebrew Channel, signed in via Nuvio QR code, confirmed AIOStreams stream order is preserved, and confirmed Nuvio Flux icons, splash screen, and branding updated properly. |

One television moves one line. Reports from other sets can be submitted via
[Discussions](https://github.com/RobertJS/nuvio-flux/discussions/new?category=compatibility).

## Inherited upstream baseline (`Rofocale11/nuvio-native`)

The rows below were recorded in upstream Nuvio Native before this fork branched. They are kept as
reference only and do not represent tests of Nuvio Flux-specific builds:

| Television | Firmware | Build | What was done |
|---|---|---|---|
| LG 45UR7500PSC (board `K8LPN_DVB`) | webOS TV Lite release 10.3.1 (`ponytail-papikonda`) | Locally built `com.nuvionative.app_0.10.0_arm.ipk` with `FLAVOR=stable RELEASE=1`, 2026-11-29 | The owner installed the package with Dev Manager, ran it, and reported the test good. The event log shows `features=release`, the bundled FFmpeg libraries binding, the in-process engine 0.1.5 starting, a Direct Play decision and a playing item, trailer DASH pairs served to the end, and Home/detail loops. |
| LG 45UR7500PSC (board `K8LPN_DVB`) | webOS TV Lite release 10.3.1 (`ponytail-papikonda`) | Published `com.nuvionative.app_0.1.5_arm.ipk`, installed from upstream's Homebrew Channel feed, 2026-12-14 | The owner installed the published v0.1.5 through the Homebrew Channel and played. The set's event log records `install: id=com.nuvionative.app … features=release`, a trailer pair resolved through the Node decipher (1080p and 2160p), `decision: … -> DIRECT PLAY`, and `route=player` at 55–59 fps with `dropped=0` in the sampled loop lines; the crash log holds only its image header, no report. |

One television moves one line. Nothing here is a claim about any other set, generation or board.

## What is not established

- No other firmware has been tested with a Nuvio Native release build.
- The Actions firmware load matrix grades whether the process starts and all symbols resolve. It is
  not a playback verdict, and it does not move a compatibility line.
- Frame rate, text rasterization and video-plane composition need the television and are not
  graded by the host simulator.
- Account writes, durability reboots and cross-device sync are not part of this record.

The evidence for the verified row is in `docs/nuvio/release-audits/v0.1.0.md` and the unpinned
behaviors are listed under `doc.behaviors_with_no_host_scenario` in `tests/nuvio-fork-scenes.json`.
