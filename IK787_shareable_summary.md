# IK-787 Technical Review Context

Privacy-redacted summary for independent technical review. No serial number, IMEI, MAC address, NVRAM image, or personal file path is included.

## Goal

Create a permanent Android 8.1 system experience inspired by iPhone 18 Pro Max styling, without installing an external launcher. This remains Android; it cannot become iOS.

## Device identity reported by the running system

- Manufacturer: `lkon`
- Model / product / device: `IK-787`
- Board / hardware: `sp7731e_1h10` / `sc7731e_1h10_v1.1.0`
- SoC/platform: Spreadtrum SC7731E
- Android: 8.1.0, 32-bit ARMv7
- Build fingerprint: `lkon/IK-787/IK-787:8.1.0/OPM2.171019.012/25216:user/release-keys`
- Security patch: `2018-04-05`
- Display reported by Android: 720x1612 at 320 dpi
- RAM reported by Android: 950836 kB
- Storage: eMMC

Some properties identify the current software skin as `TC_A200E1_18_PRO_MAX_FP4X2` / `V212TD3`. These strings show the current system is branded with an iPhone-like identity; they do not prove whether this was factory-installed or later modified.

## Current access and boot state

- Android boots and ADB connects.
- ADB shell runs as `uid=2000(shell)`, not root.
- `su` is not present.
- `/proc/cmdline` is not readable by the ADB shell.
- Bootloader reports locked: `ro.boot.flash.locked=1`, `ro.boot.vbmeta.device_state=locked`.
- `sys.oem_unlock_allowed` was observed as both `1` and `0` at different times; the latest read was `0`. Confirm the toggle on-device rather than assuming it is enabled.

## Partition map and backup status

- Device exposes 52 named partitions.
- `boot` maps to `mmcblk0p26`; `recovery` maps to `mmcblk0p3`.
- `/system` and `/vendor` are mounted read-only while Android is running.
- The existing local partition images plus NV archive cover 17 of the 52 named partitions. This is not a complete restore set.
- The NV archive contains `misc`, `miscdata`, and `persist`; it is device-specific and should not be shared or restored to another device.
- A complete full-partition Readback has not been verified. A previous historical session showed progress and a partition-index mismatch; do not treat it as a complete backup.

The current by-name path is:

`/dev/block/platform/soc/soc:ap-ahb/20600000.sdio/by-name`

`/dev/block/by-name` does not exist on this device.

## UnlockTool connection observations

- Windows enumerated Spreadtrum serial interfaces while ADB was connected.
- `COM19` identifies as `SPRD LTE LOG`, Hardware ID `USB\\VID_1782&PID_4012&MI_09`, service `sprdvcom`.
- The current UnlockTool screen showed `Waiting for devices` and an attempt to open `COM11`, which was not present at the time.
- No current successful full Readback is confirmed. No Flash, Format, Erase, or bootloader-unlock operation should be attempted without a verified recovery route.

## Firmware leads checked

- The public IK-787 package found on Needrom is Android 4.4.2 for SC7731 / SP5735C, not this SC7731E Android 8.1 variant: https://www.needrom.com/download/ikon-ik-787/
- A Techno2mk entry describes an Accent Fast7 3G V3 / FAST73G PAC with `sp7731e_1h10` and build `OPM2.171019.012`. It is a different product, not confirmed compatible with IK-787: http://techno2mk.blogspot.com/2020/03/tablet-accent-fast7-3g-v3-spd-android.html
- The old Accent download URL currently returns an HTML page rather than a verified PAC archive.

Matching SoC, board family, or Android build alone is insufficient to establish firmware compatibility. Panel, modem, partition layout, and board revision must also match.

## Recommended safety boundary

Do not flash a firmware for another model. Do not use UnlockTool `Unlock`, `Flash`, `Format`, `Erase`, or `Restore` until an exact recovery package or a complete, verified Readback is available.
