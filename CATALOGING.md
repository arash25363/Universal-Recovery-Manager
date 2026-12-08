
# Universal Recovery Manager — Project Catalog

## Project Metadata

| Field | Value |
|---|---|
| Project Name | Universal Recovery Manager |
| Module ID | `universal_recovery_manager` |
| Version | `1.3` |
| Version Code | `130` |
| Creator | Arash |
| Platform | Android |
| License | MIT |
| Repository | [GitHub](https://github.com/arash25363/Universal-Recovery-Manager) |
| Latest Release | [v1.3](https://github.com/arash25363/Universal-Recovery-Manager/releases/tag/v1.3) |

## Purpose

Universal Recovery Manager is an Android root module designed for devices with a dedicated recovery partition.

Its main functions include:

- Recovery partition detection.
- Recovery image backup.
- Image browsing and validation.
- Recovery image flashing.
- SHA-256 verification.
- Operation logging and report export.
- Rebooting into recovery.

## Root Manager Compatibility

| Root Manager | Installation | WebUI |
|---|---|---|
| KernelSU | Supported | Native module WebUI |
| APatch | Supported | Native module WebUI |
| Magisk | Supported | Through the KSU WebUI app |

The WebUI host must expose the `window.ksu.exec` command bridge.

On Magisk, WebUI access depends on using a compatible host application, such as the KSU WebUI app.

## Release Archive Structure

The following structure describes the Universal Recovery Manager v1.3 release archive.

```text
UniversalRecoveryManager-v1.3.zip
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

| File | Purpose |
|---|---|
| `module.prop` | Module identity, version, author, and update configuration |
| `customize.sh` | Installation logic and root manager detection |
| `uninstall.sh` | Module removal script |
| `action.sh` | Module action entry point |
| `update.json` | Update metadata |

### WebUI Files

| File | Purpose |
|---|---|
| `webroot/index.html` | WebUI document structure |
| `webroot/app.js` | WebUI application logic |
| `webroot/style.css` | WebUI styling |

### Script Files

| File | Purpose |
|---|---|
| `scripts/common.sh` | Shared shell functions |
| `scripts/recovery_detect.sh` | Recovery partition detection |
| `scripts/recovery_scan.sh` | Recovery discovery and reporting |
| `scripts/recovery_backup.sh` | Recovery partition backup |
| `scripts/recovery_flash.sh` | Recovery image flashing |
| `scripts/reboot_recovery.sh` | Reboot into recovery |
| `scripts/storage_list.sh` | Storage source listing |
| `scripts/device_info.sh` | Device information |
| `scripts/logs.sh` | Operation log handling |

## Recovery Partition Requirements

The current build expects a dedicated recovery block device at:

```text
/dev/block/platform/bootdevice/by-name/recovery
```

The following layouts are not supported by this build:

- Devices using separate A/B recovery partitions.
- Devices with recovery integrated into `boot`.
- Devices with recovery integrated into `vendor_boot`.
- Devices without a dedicated recovery partition at the expected path.

## Main Workflows

### Recovery Detection

- Locate the expected recovery block device.
- Check partition availability.
- Generate discovery information.

### Backup

- Read the recovery partition.
- Save a recovery image to internal storage.

### Image Validation

- Select an image from available storage.
- Perform image checks.
- Calculate its SHA-256 hash.

### Flashing

- Require explicit user confirmation.
- Write the selected image to the recovery partition.
- Read back the written data.
- Verify the result using SHA-256.

### Logging

- Maintain module operation logs.
- Export logs and discovery reports.

## Storage Catalog

| Data | Location |
|---|---|
| Recovery backups | Internal storage `Download/` |
| Exported logs | Internal storage `Download/` |
| Discovery reports | Internal storage `Download/` |
| Operation log | `/data/adb/universal_recovery_manager/` |

## Update Configuration

Update metadata is stored in the repository root:

`update.json`

Current configuration:

| Field | Value |
|---|---|
| Version | `1.3` |
| Version Code | `130` |
| Release Tag | `v1.3` |
| Package | `UniversalRecoveryManager-v1.3.zip` |

## Release Asset

[Download UniversalRecoveryManager-v1.3.zip](https://github.com/arash25363/Universal-Recovery-Manager/releases/download/v1.3/UniversalRecoveryManager-v1.3.zip)

## Maintenance Notes

- Keep `module.prop` version and version code synchronized with `update.json`.
- Update the release asset URL when publishing a new version.
- Keep compatibility documentation aligned with actual WebUI host requirements.
- Update this catalog whenever the archive structure changes.
- Do not claim that a feature has been tested unless it has actually been tested.
- 
