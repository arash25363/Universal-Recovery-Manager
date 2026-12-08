Universal Recovery Manager — Project Catalog

Project Metadata

Field| Value
Project Name| Universal Recovery Manager
Module ID| "universal_recovery_manager"
Current Version| "1.3"
Version Code| "130"
Creator| Arash
Platform| Android
License| MIT
Repository| https://github.com/arash25363/Universal-Recovery-Manager
Latest Release| https://github.com/arash25363/Universal-Recovery-Manager/releases/tag/v1.3

Purpose

Universal Recovery Manager is an Android root module designed to manage devices with a dedicated recovery partition.

Its main functions include recovery partition detection, image backup, image validation, flashing, SHA-256 verification, logging, and rebooting into recovery.

Root Manager Compatibility

Root Manager| Module Installation| WebUI
KernelSU| Supported| Native module WebUI
APatch| Supported| Native module WebUI
Magisk| Supported| KSU WebUI app

The WebUI requires a host that exposes the "window.ksu.exec" command bridge.

Module Archive Structure

The following catalog describes the contents of the v1.3 release ZIP.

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
    ├── recovery_reboot.sh
    ├── storage_list.sh
    ├── device_info.sh
    └── logs.sh

Component Catalog

Module Metadata and Lifecycle

File| Purpose
"module.prop"| Module identity, version, author, and update configuration
"customize.sh"| Installation logic and root manager detection
"uninstall.sh"| Module removal script
"action.sh"| Module action entry point
"update.json"| Update metadata for supported update clients

WebUI

File| Purpose
"webroot/index.html"| WebUI document structure
"webroot/app.js"| WebUI application logic
"webroot/style.css"| WebUI styling

Scripts

File| Purpose
"scripts/common.sh"| Shared shell functions
"scripts/recovery_detect.sh"| Recovery partition detection
"scripts/recovery_scan.sh"| Recovery discovery and reporting
"scripts/recovery_backup.sh"| Recovery partition backup
"scripts/recovery_flash.sh"| Recovery image flashing
"scripts/recovery_reboot.sh"| Reboot into recovery
"scripts/storage_list.sh"| Storage source listing
"scripts/device_info.sh"| Device information
"scripts/logs.sh"| Operation log handling

Recovery Partition Requirements

The current build expects this dedicated recovery partition path:

/dev/block/platform/bootdevice/by-name/recovery

Unsupported layouts include:

- Separate A/B recovery partitions.
- Recovery integrated into "boot".
- Recovery integrated into "vendor_boot".
- Devices without the expected dedicated recovery partition.

Main Workflows

Detection

- Locate the expected recovery block device.
- Check whether the partition is available.
- Generate discovery information.

Backup

- Read the recovery partition.
- Save a recovery image to internal storage.

Image Validation

- Select an image from available storage.
- Perform image checks.
- Calculate SHA-256.

Flashing

- Require explicit user confirmation.
- Write the selected image to the recovery partition.
- Read back the written data.
- Verify the result using SHA-256.

Logging

- Maintain module operation logs.
- Export logs and discovery reports.

Storage Catalog

Data| Location
Backups| Internal storage "Download/"
Exported logs| Internal storage "Download/"
Discovery reports| Internal storage "Download/"
Operation log| "/data/adb/universal_recovery_manager/"

Update Configuration

The update metadata is maintained in the repository root:

"update.json"

Current release configuration:

- Version: "1.3"
- Version code: "130"
- Release tag: "v1.3"
- Package: "UniversalRecoveryManager-v1.3.zip"

Release Asset

The v1.3 release package is published at:

https://github.com/arash25363/Universal-Recovery-Manager/releases/download/v1.3/UniversalRecoveryManager-v1.3.zip

Maintenance Notes

- Keep "module.prop" version and version code synchronized with "update.json".
- Update the release asset URL whenever a new version is published.
- Keep the README compatibility information aligned with actual WebUI host requirements.
- Add new scripts and WebUI files to this catalog when the archive structure changes.
- Do not document a feature as tested unless it has actually been tested.
