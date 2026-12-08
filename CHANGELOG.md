
# Changelog

All notable changes to Universal Recovery Manager are documented here.

## [1.3] - 2026-12-08

### Added
- Added Magisk installation support.
- Enabled WebUI access on Magisk through the KSU WebUI app.

### Changed
- Improved root manager detection during installation.
- Removed root-manager-specific WebUI blocking.
- WebUI availability now depends on whether the selected host provides the required `window.ksu.exec` bridge.
- Updated module metadata and version information.

### Preserved
- Recovery partition detection.
- Recovery image backup.
- Image browsing and validation.
- Explicit confirmation before flashing.
- SHA-256 read-back verification.
- Operation logs and discovery reports.

## [1.2.1]

### Improved
- Improved storage handling.
- Refined recovery image validation.
- Improved the WebUI workflow.

## [1.1.1]

### Improved
- Reduced glass blur intensity.
- Removed blur from small tiles and icons.
- Deferred rendering of off-screen list items.
- Reduced image list page size.
- Improved touch and scrolling responsiveness.

## [1.1]

### Added
- Initial public release.
- Liquid Glass WebUI.
- Recovery detection and compatibility checks.
- Recovery backup and flashing.
- SHA-256 verification.
- Diagnostic logging and report export.
