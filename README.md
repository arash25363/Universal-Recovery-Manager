
# Universal Recovery Manager

<p align="center">
  <strong>Android Recovery Partition Management</strong><br>
  Backup · Image Validation · Flashing · SHA-256 Verification
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.3-blue?style=flat-square" alt="Version 1.3">
  <img src="https://img.shields.io/badge/Platform-Android-green?style=flat-square" alt="Android">
  <img src="https://img.shields.io/badge/Root-KernelSU%20%7C%20APatch%20%7C%20Magisk-orange?style=flat-square" alt="Root compatibility">
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square" alt="MIT License">
</p>

Universal Recovery Manager is an Android root module for devices with a dedicated recovery partition.

It provides a WebUI for recovery detection, partition backup, image browsing, image validation, flashing, and SHA-256 read-back verification.

## Features

- **Recovery Detection:** Detects the dedicated recovery partition.
- **Partition Backup:** Creates byte-for-byte recovery partition backups.
- **Image Browser:** Browses images from internal storage, SD cards, and USB storage.
- **Image Validation:** Checks selected images and calculates SHA-256 hashes.
- **Partition Flashing:** Requires explicit confirmation before writing.
- **Read-back Verification:** Verifies written data using SHA-256.
- **Logs and Reports:** Provides operation logs and recovery discovery reports.
- **Recovery Reboot:** Provides an option to reboot into recovery.

## Compatibility

| Root Manager | Installation | WebUI |
|---|---|---|
| KernelSU | Supported | Native module WebUI |
| APatch | Supported | Native module WebUI |
| Magisk | Supported | Through the KSU WebUI app |

### Magisk WebUI

On Magisk, install the module normally and open it through the KSU WebUI app.

The selected WebUI host must expose the `window.ksu.exec` command bridge. WebUI availability therefore depends on the host application.

## Requirements

This build expects a readable, dedicated recovery block device at:

```text
/dev/block/platform/bootdevice/by-name/recovery
```

The following layouts are not supported by this build:

- A/B devices using separate `recovery_a` and `recovery_b` partitions.
- Devices with recovery integrated into `boot`.
- Devices with recovery integrated into `vendor_boot`.
- Devices without a dedicated recovery partition at the expected path.

## Installation

1. Download `UniversalRecoveryManager-v1.3.zip` from the [Releases](https://github.com/arash25363/Universal-Recovery-Manager/releases) page.
2. Open KernelSU, APatch, or Magisk.
3. Install the ZIP as a module.
4. Reboot your device.
5. Open Universal Recovery Manager through a compatible WebUI host.

For Magisk, use the KSU WebUI app.

## Backup

1. Open the Backup section.
2. Select the detected recovery partition.
3. Start the backup operation.
4. Find the generated image in the internal storage `Download` folder.

## Flashing a Recovery Image

1. Select the storage source.
2. Browse for a recovery image.
3. Select the image and review the validation results.
4. Complete the confirmation steps.
5. Start the flashing operation.
6. Allow the module to perform SHA-256 read-back verification.

Do not interrupt a partition write operation.

## Storage Locations

| Data | Location |
|---|---|
| Recovery backups | Internal storage `Download/` |
| Exported logs | Internal storage `Download/` |
| Discovery reports | Internal storage `Download/` |
| Module operation log | `/data/adb/universal_recovery_manager/` |

## Manual Recovery Scan

Run the following command from a root shell:

```sh
su -c "sh /data/adb/modules/universal_recovery_manager/scripts/recovery_scan.sh --report"
```

## Project Information

- **Project:** Universal Recovery Manager
- **Creator:** Arash
- **License:** MIT
- **Repository:** https://github.com/arash25363/Universal-Recovery-Manager
- **Latest Release:** https://github.com/arash25363/Universal-Recovery-Manager/releases/tag/v1.3

## Disclaimer

This module performs operations on the recovery partition. Verify that the selected image is intended for your device and that the detected partition is correct before flashing.
