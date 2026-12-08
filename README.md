Universal Recovery Manager

<p align="center">
  <strong>Recovery Partition Management for Android</strong><br>
  Backup · Flash · SHA-256 Verification · WebUI
</p><p align="center">
  <img src="https://img.shields.io/badge/Version-1.3-blue?style=flat-square">
  <img src="https://img.shields.io/badge/Platform-Android-green?style=flat-square">
  <img src="https://img.shields.io/badge/Root-KernelSU%20%7C%20APatch%20%7C%20Magisk-orange?style=flat-square">
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square">
</p>Overview

Universal Recovery Manager is an Android root module for managing devices with a dedicated recovery partition.

It provides a Liquid Glass WebUI for recovery detection, partition backups, image validation, flashing, and SHA-256 verification.

Features

- Recovery Detection — Detects and checks the dedicated recovery partition.
- Partition Backup — Creates byte-for-byte recovery image backups.
- Image Browser — Browses internal, SD card, and USB storage.
- Image Validation — Checks selected images and calculates SHA-256.
- Partition Flashing — Uses explicit confirmation before writing.
- Read-back Verification — Verifies the written partition using SHA-256.
- Logs & Reports — Provides operation logs and recovery discovery reports.
- Recovery Reboot — Reboots directly into recovery.

Compatibility

Root Manager| Installation| WebUI
KernelSU| Supported| Native WebUI
APatch| Supported| Native WebUI
Magisk| Supported| KSU WebUI app

For Magisk, open the module through the KSU WebUI app. The WebUI host must expose the "window.ksu.exec" command bridge.

Requirements

A dedicated, readable recovery block device at:

/dev/block/platform/bootdevice/by-name/recovery

The following partition layouts are not supported:

- A/B recovery ("recovery_a" / "recovery_b")
- Recovery integrated into "boot"
- Recovery integrated into "vendor_boot"
- Devices without a dedicated recovery partition

Installation

1. Download the latest release ZIP.
2. Open your root manager.
3. Install the ZIP as a module.
4. Reboot your device.
5. Open Universal Recovery Manager WebUI.

For Magisk, launch the module using the KSU WebUI app.

Backup & Flash

Backup

1. Open the Backup section.
2. Select the available recovery partition.
3. Start the backup.
4. Find the generated image in the internal Download folder.

Flash

1. Select the storage source.
2. Browse for a recovery image.
3. Select the image and review validation results.
4. Complete the confirmation steps.
5. The written partition is read back and checked using SHA-256.

Storage

- Backups, exported logs, and discovery reports are stored in the internal Download folder.
- The module operation log is stored in:

/data/adb/universal_recovery_manager/

- Source image files are not modified by the flashing workflow.

Manual Recovery Scan

su -c "sh /data/adb/modules/universal_recovery_manager/scripts/recovery_scan.sh --report"

Project

Creator: Arash
Repository: https://github.com/arash25363/Universal-Recovery-Manager
