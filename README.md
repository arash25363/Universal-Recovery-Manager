
# Universal Recovery Manager

<p align="center">
  <strong>Android Recovery Partition Management</strong><br>
  Backup · Image Validation · Flashing · SHA-256 Verification
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.3.1-blue?style=flat-square" alt="Version 1.3.1">
  <img src="https://img.shields.io/badge/Platform-Android-green?style=flat-square" alt="Android">
  <img src="https://img.shields.io/badge/Root-KernelSU%20%7C%20APatch%20%7C%20Magisk-orange?style=flat-square" alt="Root compatibility">
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square" alt="MIT License">
</p>

Universal Recovery Manager is an Android root module for devices with a dedicated recovery partition.

It provides a WebUI for recovery detection, partition backup, image browsing, image validation, flashing, and SHA-256 read-back verification.

## Features

- **Recovery Detection:** Detects the dedicated recovery partition.
- **Partition Backup:** Creates recovery partition image backups.
- **Image Browser:** Browses supported storage locations.
- **Image Validation:** Checks selected recovery images before flashing.
- **SHA-256:** Calculates image hashes and verifies written data.
- **Controlled Flashing:** Requires explicit confirmation before partition writes.
- **Operation Logs:** Records module operations and diagnostic information.
- **Discovery Reports:** Exports recovery discovery information.
- **Recovery Reboot:** Provides an option to reboot into recovery.

## Compatibility

| Root Manager | Installation | WebUI |
|---|---|---|
| KernelSU | Supported | Native module WebUI |
| APatch | Supported | Native module WebUI |
| Magisk | Supported | Through the KSU WebUI app |

### WebUI Requirements

The selected WebUI host must expose the `window.ksu.exec` command bridge.

For Magisk installations, use a compatible WebUI host such as the KSU WebUI app.

WebUI availability depends on the selected host application and its command bridge implementation.

## Requirements

This build expects a dedicated recovery block device at:

```text
/dev/block/platform/bootdevice/by-name/recovery
```

The following layouts are not supported by this build:

- A/B devices using separate `recovery_a` and `recovery_b` partitions.
- Devices with recovery integrated into `boot`.
- Devices with recovery integrated into `vendor_boot`.
- Devices without a dedicated recovery partition at the expected path.

## Installation

1. Download `UniversalRecoveryManager-v1.3.1.zip` from the Releases page.
2. Open KernelSU, APatch, or Magisk.
3. Install the ZIP as a module.
4. Reboot your device.
5. Open Universal Recovery Manager through a compatible WebUI host.

For Magisk, use the KSU WebUI app.

## Backup

1. Open the Backup section.
2. Select the detected recovery partition.
3. Start the backup operation.
4. Locate the generated image in the internal storage Download folder.

Always keep a copy of important recovery images in a separate location.

## Image Validation

1. Open the image browser.
2. Select the storage source.
3. Choose the recovery image.
4. Review the validation information and SHA-256 hash.
5. Continue only if the image is appropriate for your device.

## Flashing

1. Select the storage source.
2. Browse for a recovery image.
3. Select the image.
4. Review the validation results.
5. Complete the confirmation steps.
6. Start the flashing operation.
7. Allow the module to complete read-back verification.

Do not interrupt a partition write operation.

A successful write should not be treated as verified until the read-back verification has completed successfully.

## Storage Locations

| Data | Location |
|---|---|
| Recovery backups | Internal storage `Download/` |
| Exported logs | Internal storage `Download/` |
| Discovery reports | Internal storage `Download/` |
| Module operation data | `/data/adb/universal_recovery_manager/` |

## Manual Recovery Scan

Run the following command from a root shell:

```sh
su -c "sh /data/adb/modules/universal_recovery_manager/scripts/recovery_scan.sh --report"
```

## Project Information

- **Project:** Universal Recovery Manager
- **Creator:** Arash
- **Version:** 1.3.1
- **Version Code:** 131
- **License:** MIT
- **Repository:** https://github.com/arash25363/Universal-Recovery-Manager
- **Releases:** https://github.com/arash25363/Universal-Recovery-Manager/releases
- **Latest Release:** https://github.com/arash25363/Universal-Recovery-Manager/releases/tag/v1.3.1

## Disclaimer

This module performs operations on the recovery partition.

Always verify the selected image, device compatibility, and detected partition before flashing.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).



urm-verify-7f3k
