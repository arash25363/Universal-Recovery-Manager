Universal Recovery Manager

<p align="center">
  **A universal recovery partition management module for KernelSU**
  <br>
  <sub>Liquid Glass WebUI · Backup · Flash · Verification · Recovery</sub>
</p><p align="center">
  <img src="https://img.shields.io/badge/Version-1.1-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-Android-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Root-KernelSU-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge" />
</p>---

Overview

Universal Recovery Manager is a standalone KernelSU module designed to manage devices with a dedicated recovery partition.

It provides a modern Liquid Glass WebUI for recovery detection, image backups, partition flashing, integrity verification, and diagnostic logging.

Features

Feature| Description
Dashboard| Device information and recovery partition status
Detection| Recovery partition discovery and compatibility checks
Backup| Byte-for-byte recovery image backup
Flash| Image selection with multiple confirmation stages
Verification| SHA-256 comparison after flashing
Logs| Diagnostic logs and report exports
Reboot| Direct reboot into recovery

Compatibility

Universal Recovery Manager 1.1 requires a dedicated recovery partition at:

/dev/block/platform/bootdevice/by-name/recovery

The path must exist and point to a readable block device.

Unsupported partition layouts:

- A/B recovery ("recovery_a" / "recovery_b")
- Recovery integrated into "boot"
- Recovery integrated into "vendor_boot"
- Devices without a dedicated recovery partition

If compatibility checks fail, installation is stopped and a discovery report is saved to the internal Download folder.

Installation

1. Open KernelSU.
2. Navigate to Modules → Install from storage.
3. Select "UniversalRecoveryManager-v1.1.zip".
4. Reboot your device.
5. Open the module WebUI.

Flashing Workflow

<ol>
  <li>Select a storage source: Internal Storage, SD Card, or USB Storage.</li>
  <li>Locate an image ending in <code>.img</code>.</li>
  <li>Select the image and review the checks.</li>
  <li>Press <strong>Confirm Flash</strong>.</li>
  <li>Complete the final confirmation by checking the box and typing <code>FLASH</code>.</li>
  <li>The written partition is read back and verified using SHA-256.</li>
</ol>Storage & Data

- Backups, reports, and exported logs are saved in the internal Download folder.
- Existing backups require separate confirmation before replacement.
- Source image files are never modified.
- Discovery scans do not inspect personal files, SD cards, or USB storage.
- Flash image selection can search mounted SD cards and USB storage when selected.

Manual Recovery Scan

Run the following command with root access:

su -c "sh /data/adb/modules/universal_recovery_manager/scripts/recovery_scan.sh --report"

Project Structure

Universal-Recovery-Manager/
├── module.prop
├── customize.sh
├── uninstall.sh
├── update.json
├── LICENSE
├── scripts/
│   ├── common.sh
│   ├── storage_list.sh
│   ├── device_info.sh
│   ├── recovery_detect.sh
│   ├── recovery_scan.sh
│   ├── recovery_backup.sh
│   ├── recovery_flash.sh
│   ├── reboot_recovery.sh
│   └── logs.sh
└── webroot/
    ├── index.html
    ├── style.css
    └── app.js

Updates

The module uses "update.json" from the repository's "main" branch.

Update availability depends on the module manager supporting the "updateJson" field in "module.prop".

The download URL requires a GitHub Release tagged "v1.1" with the asset named:

"UniversalRecoveryManager-v1.1.zip"

Uninstallation

Uninstalling removes the module and its internal log.

Backups, discovery reports, and exported logs in the Download folder are preserved.

---

Project Information

Creator & Project Owner: Arash
GitHub: "@arash25363" (https://github.com/arash25363)
Repository: "Universal Recovery Manager" (https://github.com/arash25363/Universal-Recovery-Manager)
License: MIT
