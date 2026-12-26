# Changelog

## [3.2.0]

### Changed

- Updated to upstream MicroG-RE 8.0.0, keeping the MicroG 24 branding and the `app.revanced.android.gms` package name
- Updater: Check for updates using `microg-release.json` from the MicroG-24 repository
- Updater: Offer the GitHub releases page when an in-app update fails

### Fixed

- Auth: Trust spoofed Google package metadata in GServices and Phenotype
- Auth: Do not crash when the auth proxy client is dead
- Phenotype: Notify changes on MicroG's own provider authority
- Phenotype: Avoid long timeouts and wakelocks when Google is unreachable
- Check-in: Start the foreground service before queuing check-in intents
- Settings: Survive the end of the settings process while reading a setting
- Updater: Fix a crash when the app is minimized during a download
- Maps: Fix stale layer access, polyline ordering, solid lines and camera gestures

### Removed

- Morphe token services, the Morphe token API and `libpot.so`, which forks are not permitted to use

[3.2.0]: ../../releases/tag/3.2.0
## [3.1.0]

### Fixed

- UI: Bring every screen onto the Material 3 Expressive theme and fix dynamic/monochrome palette issues
- UI: Stack About links vertically when labels do not fit to prevent mid-word wrapping and clipping
- UI: Polish settings transitions, Self-Check, and row ripples
- Auth: Fix API calls for refreshing phenotypes (experimental flags)
- Auth: Stop writing security tokens, master tokens, and session credentials to logs
- Backup: Keep account master tokens and device registration tokens out of cloud backups
- Fake-signature: Optimize package size by keeping Huawei signature list only in the Huawei flavor

### Other

- Updated translations from Crowdin

[7.5.0]: ../../releases/tag/7.5.0
## [3.0.0]

### Added

- Updated to the latest upstream GmsCore release
- Google Cast sessions support and receiver targeting
- Match receiver applications by universal app id

### Fixed

- Auth: Fix failure when requesting confirmation for auth token request
- Auth: Claim Play services' identity for Google Prompt requests
- UI: Support dark mode for remaining screens
- UI: Follow the wallpaper palette on Android 12+
- Games: Play Games screens follow dark mode
- Updater: Keep the no-icon download on the release channel
- Network: Added network timeouts and improved network request handling

[3.0.0]: ../../releases/tag/v3.0.0
## [2.0.0]

