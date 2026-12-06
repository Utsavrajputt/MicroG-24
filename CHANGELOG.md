# Changelog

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

