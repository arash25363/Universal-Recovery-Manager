
# Universal Recovery Manager — Project Catalog

## Project Metadata

| Field | Value |
|---|---|
| Project Name | Universal Recovery Manager |
| Module ID | `universal_recovery_manager` |
| Version | `1.3.1` |
| Version Code | `131` |
| Creator | Arash |
| Platform | Android |
| License | MIT |
| Repository | https://github.com/arash25363/Universal-Recovery-Manager |
| Release Tag | `v1.3.1` |

## Project Overview

Universal Recovery Manager is an Android root module designed for devices with a dedicated recovery partition.

The project provides a WebUI and shell-based tools for recovery partition detection, backup, image validation, flashing, verification, and diagnostic reporting.

## Root Manager Compatibility

| Root Manager | Installation | WebUI |
|---|---|---|
| KernelSU | Supported | Native module WebUI |
| APatch | Supported | Native module WebUI |
| Magisk | Supported | Through a compatible KSU WebUI host |

### WebUI Host Requirement

The selected WebUI host must provide the following command bridge:

`window.ksu.exec`

On Magisk, WebUI access depends on a compatible host application.

## Release Archive Structure

The following is the expected archive layout for the v1.3.1 release:

```text
UniversalRecoveryManager-v1.3.1.zip
│
├── module.prop
├── customize.sh
├── uninstall.sh
├── action.sh
├── update.json
│
├── README.md
├── CHANGELOG.md
│
├── webroot/
│   ├── index.html
│   ├── app.js
│   └── style.css
│
└── scripts/
    ├── common.sh
    ├── recovery_detect.sh
    ├── recovery_scan.sh
    ├── recovery_backup.sh
    ├── recovery_flash.sh
    ├── reboot_recovery.sh
    ├── storage_list.sh
    ├── device_info.sh
    └── logs.sh
```

## Component Catalog

### Module Files

| File | Responsibility |
|---|---|
| `module.prop` | Module identity, version, author, and update configuration |
| `customize.sh` | Installation logic and root manager detection |
| `uninstall.sh` | Module removal operations |
| `action.sh` | Module action entry point |
| `update.json` | Update metadata |

### WebUI Files

| File | Responsibility |
|---|---|
| `webroot/index.html` | WebUI document structure |
| `webroot/app.js` | WebUI application logic |
| `webroot/style.css` | WebUI styling and layout |

### Shell Scripts

| File | Responsibility |
|---|---|
| `scripts/common.sh` | Shared shell functions |
| `scripts/recovery_detect.sh` | Recovery partition detection |
| `scripts/recovery_scan.sh` | Recovery discovery and reporting |
| `scripts/recovery_backup.sh` | Recovery partition backup |
| `scripts/recovery_flash.sh` | Recovery image flashing |
| `scripts/reboot_recovery.sh` | Reboot into recovery |
| `scripts/storage_list.sh` | Storage source listing |
| `scripts/device_info.sh` | Device information collection |
| `scripts/logs.sh` | Operation log handling |

## Recovery Partition Requirements

The current build expects a dedicated recovery block device at:

```text
/dev/block/platform/bootdevice/by-name/recovery
```

The following layouts are not supported:

- Separate A/B recovery partitions such as `recovery_a` and `recovery_b`.
- Recovery integrated into `boot`.
- Recovery integrated into `vendor_boot`.
- Devices without the expected dedicated recovery partition.

## Main Workflows

### Recovery Detection

- Locate the expected recovery block device.
- Check partition availability.
- Generate discovery information.

### Backup

- Read the recovery partition.
- Save a recovery image to internal storage.
- Report the operation result.

### Image Validation

- Browse available storage sources.
- Select a recovery image.
- Perform image checks.
- Calculate its SHA-256 hash.

### Flashing

- Require explicit user confirmation.
- Write the selected image to the recovery partition.
- Read back the written data.
- Verify the result using SHA-256.

### Logging and Reporting

- Maintain module operation logs.
- Export logs and discovery reports.
- Report operation errors.

## Storage Catalog

| Data | Location |
|---|---|
| Recovery backups | Internal storage `Download/` |
| Exported logs | Internal storage `Download/` |
| Discovery reports | Internal storage `Download/` |
| Module operation data | `/data/adb/universal_recovery_manager/` |

## Update Configuration

The update metadata file is stored in the repository root:

`update.json`

Expected configuration:

| Field | Value |
|---|---|
| Version | `1.3.1` |
| Version Code | `131` |
| Release Tag | `v1.3.1` |
| Package | `UniversalRecoveryManager-v1.3.1.zip` |

The update metadata must point to the exact published release asset.

## Release Asset

Expected release asset:

`UniversalRecoveryManager-v1.3.1.zip`

Release page:

https://github.com/arash25363/Universal-Recovery-Manager/releases/tag/v1.3.1

## Maintenance Rules

- Keep `module.prop` version synchronized with `update.json`.
- Keep `module.prop` version code synchronized with `update.json`.
- Update release URLs whenever a new version is published.
- Keep the archive structure documented accurately.
- Update this catalog whenever files are added, removed, or renamed.
- Keep root documentation and ZIP documentation synchronized.
- Do not document unsupported features as available.
- Do not claim that a test passed unless it was actually executed.
- Do not claim device compatibility without testing on the target device.

## Versioning

The project uses the following version fields:

- `version`: Human-readable release version.
- `versionCode`: Numeric update sequence.
- Git tag: Release identifier.
- ZIP filename: Published module archive name.

Every release must use consistent values across all these locations.
