Universal Recovery Manager

Version 1.1 · Creator & Project Owner: Arash

A standalone KernelSU module featuring a Liquid Glass WebUI for backing up, flashing, and rebooting into a dedicated recovery partition.

Repository: "arash25363/Universal-Recovery-Manager" (https://github.com/arash25363/Universal-Recovery-Manager)

Features

- Recovery Detection: Checks for a dedicated recovery partition before installation.
- Device Information: Displays device details and recovery partition status.
- Partition Discovery: Scans for recovery-related partitions and generates reports.
- Backup: Creates byte-for-byte recovery image backups.
- Flash: Selects ".img" files from available storage with multiple confirmation steps.
- SHA-256 Verification: Reads back the written partition and compares it with the source image.
- Logs: Displays and exports diagnostic logs.
- Recovery Reboot: Provides a direct reboot option.

Compatibility

Universal Recovery Manager 1.1 supports devices with a dedicated recovery partition at:

"/dev/block/platform/bootdevice/by-name/recovery"

The path must exist and point to a readable block device.

The following layouts are not supported:

- A/B recovery partitions ("recovery_a" / "recovery_b").
- Recovery embedded in "boot".
- Recovery embedded in "vendor_boot".
- Devices without a dedicated recovery partition.

If the compatibility check fails, installation is stopped and a discovery report is saved to the internal Download folder.

Installation

1. Install the module ZIP through KernelSU → Modules → Install from storage.
2. Reboot your device.
3. Open the module WebUI.

Storage Behavior

- Home discovery does not inspect personal files, SD cards, or USB storage.
- Flash image selection can search the selected storage, including mounted SD cards and USB storage.
- Backups, reports, and exported logs are saved in the internal Download folder.
- Existing backups are not overwritten without separate confirmation.
- Source image files are never modified.

Manual Scan

su -c "sh /data/adb/modules/universal_recovery_manager/scripts/recovery_scan.sh --report"

Project Structure

Universal-Recovery-Manager/
├── module.prop
├── customize.sh
├── uninstall.sh
├── update.json
├── LICENSE
├── README.md
├── scripts/
└── webroot/

Updates

The module uses "update.json" from the repository's "main" branch.

The update URL points to the GitHub Release asset:

"UniversalRecoveryManager-v1.1.zip"

The "v1.1" release must exist and contain that exact asset filename for the download link to work.

Uninstallation

Uninstalling removes the module and its internal log.

Backups, discovery reports, and exported logs stored in the Download folder are preserved.

License

This project is licensed under the MIT License. See "LICENSE" (LICENSE).
