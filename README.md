Universal Recovery Manager

<p align="center">
  <strong>A dedicated recovery partition manager for KernelSU</strong>
  <br>
  <sub>Liquid Glass WebUI · Backup · Flash · SHA-256 Verification</sub>
</p><p align="center">
  <img src="https://img.shields.io/badge/Version-1.1.1-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Platform-Android-green?style=flat-square" />
  <img src="https://img.shields.io/badge/Root-KernelSU-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square" />
</p>---

Overview

Universal Recovery Manager is a standalone KernelSU module designed to manage devices with a dedicated recovery partition.

It provides a modern Liquid Glass WebUI for recovery detection, image backups, partition flashing, integrity verification, and diagnostic logging.

Features

- Dashboard — Device information and recovery partition status.
- Recovery Detection — Partition discovery and compatibility checks.
- Backup — Byte-for-byte recovery image backups.
- Flash — Image selection with multiple confirmation stages.
- SHA-256 Verification — Read-back verification after flashing.
- Logs — Diagnostic logs and report exports.
- Reboot — Direct reboot into recovery.
- Optimized WebUI — Reduced visual blur and improved list rendering.

Compatibility

Requires a dedicated recovery partition at:

"/dev/block/platform/bootdevice/by-name/recovery"

The path must exist and point to a readable block device.

The following layouts are not supported:

- A/B recovery ("recovery_a" / "recovery_b")
- Recovery integrated into "boot"
- Recovery integrated into "vendor_boot"
- Devices without a dedicated recovery partition

If compatibility checks fail, installation is stopped and a discovery report is saved to the internal Download folder.

Installation

1. Open KernelSU.
2. Go to Modules → Install from storage.
3. Select "UniversalRecoveryManager-v1.1.1.zip".
4. Reboot your device.
5. Open the module WebUI.

Flashing

1. Select Internal Storage, SD Card, or USB Storage.
2. Find an image ending in ".img".
3. Select the image and review the checks.
4. Press Confirm Flash.
5. Check the confirmation box and type "FLASH".
6. The written partition is read back and verified using SHA-256.

Storage

- Backups, reports, and exported logs are saved in the internal Download folder.
- Existing backups require separate confirmation before replacement.
- Source image files are never modified.
- Discovery scans do not inspect personal files, SD cards, or USB storage.
- Flash image selection can search mounted SD cards and USB storage.

Manual Scan

su -c "sh /data/adb/modules/universal_recovery_manager/scripts/recovery_scan.sh --report"

Updates

The module uses "update.json" hosted on the repository's "main" branch.

Update availability depends on the module manager supporting the "updateJson" field in "module.prop".

The download URL requires a GitHub Release tagged "v1.1.1" with the asset named "UniversalRecoveryManager-v1.1.1.zip".

Uninstallation

Uninstalling removes the module and its internal log.

Backups, discovery reports, and exported logs in the Download folder are preserved.

---

<p align="center">
  <strong>Created and maintained by Arash</strong>
  <br>
  <a href="https://github.com/arash25363">GitHub Profile</a> ·
  <a href="https://github.com/arash25363/Universal-Recovery-Manager">Repository</a>
</p><p align="center">
  Licensed under the MIT License.
</p>
