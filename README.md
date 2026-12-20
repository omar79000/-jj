# Phicomm K2 — OpenWrt Sysupgrade Builder

Builds official OpenWrt 25.12.6 ImageBuilder sysupgrade images for Phicomm K2 (PSG1218), with the original Tecsmart Quick Setup LuCI files staged into the root filesystem.

## Build outputs

- `layout-v22.4`: older K2 flash layout.
- `layout-v22.5`: newer K2 flash layout.

Each GitHub Actions artifact contains a sysupgrade image, SHA-256 checksum, and build information. The workflow enforces the upstream profile image-size limit.

## Included application

The original Tecsmart Quick Setup payload is sourced from `omar79000/pot-yy` at commit `96e7938564c87547862da7e4429dd3c69ad055df` and stored under `assets/`. It includes the LuCI view, menu entry, rpcd ACL, and privileged shell backend. The image build adds `luci-base`, `rpcd`, and `rpcd-mod-file` runtime packages.

**Compatibility warning:** the source application was extracted from OpenWrt 25.12.4 on ramips/mt7621. It is being carried into a ramips/mt7620 K2 image without functional rewrites. Static shell syntax and file-presence checks run during CI, but K2 runtime behavior, ACL compatibility, Mesh/WDS operation, and network reconfiguration have not been device-tested. AP/Mesh/WDS actions can rewrite existing wireless/network configuration, disable firewall/DHCP services, and reboot. Test only on a recoverable spare router after backing up settings.

## Run the build

Open **Actions → Build Phicomm K2 Sysupgrade → Run workflow**.

## Installation warning

These are **sysupgrade** images for an already-running compatible OpenWrt installation, not factory images. The K2 v22.4 and v22.5 layouts differ. Do not choose a file based only on the model name; confirm the correct layout first. Keep a configuration backup and a recovery method available.

## Not included / not claimed

No U-Boot replacement, flash repartitioning, wireless-driver modification, switch-driver modification, or proven stability fix is included. Those require separate source-level work and hardware testing. The power adapter must not be changed to 15V unless the exact board input rating explicitly permits it.
