![Xiaomi HyperOS 1.0.8.0 — Redmi Note 6 Pro (tulip)](assets/banner.jpg)

# HyperOS 1.0.8.0 | Android 14 (4.19 Dynamic Retrofit)

Ported **HyperOS 1.0.8.0** running **Android 14** on **Linux 4.19** with **Retrofit Dynamic Partitions** for **Redmi Note 6 Pro (`tulip`)**.

## Build Info

| Field | Details |
| :--- | :--- |
| **ROM Version** | HyperOS 1.0.8.0 |
| **Android Version** | Android 14 (U) |
| **Kernel** | Linux 4.19 |
| **Partition Layout** | Retrofit Dynamic Partitions (stock layout preserved) |
| **Target Device** | Redmi Note 6 Pro (`tulip`) |
| **Build Date** | 23 Dec 2026 |
| **Maintainer** | **Laxus** |
| **Base ROM Porter** | **Sundram (GOAT)** |

## Fixes & Changelog

- **Performance & Smoothness:** Capped `dex2oat` threads at `4`, sorted SurfaceFlinger timings, fixed heap sizes, and tweaked the idle timer—lag and stutter are gone.
- **Thermals:** Raised thermal thresholds so the device stops throttling prematurely.
- **Init & Device Flags:** Added missing `rc` imports and updated `tulip.xml` to run the flagship feature flags.
- **SELinux Labels Restored (Bootloop Fix):** Missing SELinux labels on the rebuilt images were causing the bootloop. Extracted all labels from the original images and restored them across the modified trees (`7301` on `system`, `2201` on `vendor`, `12` on `odm`), then rebuilt with `mke2fs` to preserve xattrs. Verified `init` → `init_exec`, `vendor/build.prop` → `vendor_file`, and `odm/build.prop` → `vendor_configs_file`.
- **Transfer Lists Fixed:** Converted Windows `CRLF` line endings to Unix `LF`—recovery was reading `"4\r"` instead of `"4"`.
- **Stock Layout Preserved:** No partition or layout changes—`super_dummy`, `dynamic_partitions_op_list`, and `flash_super_dummy` remain completely original.

## Flashing Instructions

> **Warning:** Back up your data before switching partition layouts or clean-flashing.

1. Make sure you are on a **Retrofit Dynamic Partitions** recovery built for `tulip` (`4.19`).
2. Wipe **Dalvik / ART Cache**, **Cache**, **System**, **Vendor**, and **Data** (Format Data if coming from an encrypted ROM or another base).
3. Flash the ROM `.zip`.
4. Reboot to system and give the first boot a few minutes to settle.

*Download the flashable package and `SHA256SUMS.txt` from the **Releases** tab. If split `.7z.001` / `.7z.002` parts are provided, keep all parts in the same folder and extract `.7z.001` first to rebuild the flashable `.zip`, then verify against `SHA256SUMS.txt`.*

## Known Bugs

- No bugs found so far. If you run into any issue, open an issue with steps to reproduce and a logcat.

## Credits & Special Thanks

- **Base ROM Porter:** **Sundram** — absolute GOAT for the base port.
- **Maintainer:** **Laxus**
