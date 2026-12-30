# FineTune Nightly

This is an automated community-nightly prerelease based on upstream FineTune.

## Verification

- CI build and unit tests must pass for the pushed commit before this release is created.
- The version and tag identify the exact source commit used for this package.
- Rerunning CI for the same commit does not create a duplicate release.
- Hardware-specific audio behavior is not automatically certified by CI.

## Audio routing and mixer fixes

- Keep the AirPlay output selected in Control Center, including when macOS reports it before refreshing the device list. Remove temporary AirPlay session IDs from saved output priorities.
- Route active apps back to a reconnected audio interface and apply lower software gain before switching.
- Read software gain once per volume or mute change instead of once per app.
- Skip audio processes owned by other login accounts and hide blank MediaRemoteUIService entries on macOS 27.
- Keep dropdowns inside the visible screen area when space permits.

Thanks to the contributors of upstream [#478](https://github.com/ronitsingh10/FineTune/pull/478), [#504](https://github.com/ronitsingh10/FineTune/pull/504) (AirPlay routing only), [#503](https://github.com/ronitsingh10/FineTune/pull/503), [#519](https://github.com/ronitsingh10/FineTune/pull/519) (gain lookups only), [#511](https://github.com/ronitsingh10/FineTune/pull/511), [#518](https://github.com/ronitsingh10/FineTune/pull/518) and [#494](https://github.com/ronitsingh10/FineTune/pull/494).

## Earlier fixes

- ISO 226 threshold exponent correction
- Volume editor commit-on-focus-loss fix
- Biquad mid-buffer NaN protection
- Crossfade promotion silence-race fix
- Electron/nested-helper merge and all-channel peak detection
- Public CoreAudio idle-sleep participation fix for silent Process Taps

## Signing and installation

This prerelease is ad-hoc signed and not notarized. macOS Gatekeeper may require
manual approval before first launch. It must not be presented as a production
release.

The app uses the temporary identity `io.github.kkkkeybird.FineTune.nightly` and
the `finetune-nightly://` URL scheme so it can coexist with the upstream app.
Sparkle automatic update checks are disabled because updates are managed by Homebrew.
