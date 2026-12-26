# Yoo — personal WHOOP companion

Yoo is the personal iPhone-focused build of this repository. It is based on the upstream NOOP project and retains its local Bluetooth connection to a WHOOP strap.

## Current build identity

- iOS Home Screen name: **Yoo**
- iOS bundle identifier namespace: `com.yoo.health.*`
- Minimum iOS version: 17
- Hardware target: WHOOP 5.0 (must be verified on a physical strap before calling the build production-ready)
- Data path intended for normal strap use: WHOOP strap → Bluetooth LE → iPhone-local storage and calculations.

## Privacy requirements for this fork

The goal is to keep strap data on the iPhone and avoid a WHOOP account, WHOOP cloud API, or paid service. This is not yet a claim that every optional feature is offline. In particular:

- Do not enable an AI provider that sends prompts or health summaries to an external service.
- Do not configure optional third-party cloud imports.
- Review update checks and any other outbound requests before describing the app as fully offline.
- Verify network behaviour with traffic inspection during pairing, sync, normal use, and background operation.
- Verify whether local databases and backups are encrypted before making an encryption claim.

The normal BLE data path and optional features must be audited separately. This fork's build workflow does not add secrets, API keys, or a backend.

## Build

A GitHub Actions workflow builds an unsigned iOS IPA on Apple's macOS runner and uploads it as a short-lived workflow artifact. The IPA is not App Store signed. Installation on a personal iPhone requires a sideloading app such as AltStore or SideStore to sign it with the owner's Apple ID. Free Apple ID provisioning generally expires after seven days and needs refreshing.

The build artifact is not an endorsement that WHOOP 5.0 pairing works on every firmware revision. Pairing, reconnection, backfill, live heart rate, and background restoration still require testing on the actual device.

## Upstream attribution and license

Yoo is a rebrand/personal fork, not an independent rewrite. Preserve upstream attribution and the repository's PolyForm Noncommercial 1.0.0 license. This fork must not be used commercially unless the rights holder grants the necessary permission.
