# Phicomm K2 — OpenWrt Sysupgrade Builder

This repository builds sysupgrade images for Phicomm K2 (PSG1218) using the official OpenWrt 25.12.6 ImageBuilder.

## Build outputs

The GitHub Actions workflow builds two separately labelled images:

- `layout-v22.4` — for devices using the older factory flash layout.
- `layout-v22.5` — for devices using the newer factory flash layout.

Each image is published as a GitHub Actions Artifact with a SHA-256 checksum and build information.

## Run the build

Open **Actions → Build Phicomm K2 Sysupgrade → Run workflow**.

## Important installation warning

**Do not install an image based only on the router model name.** The K2 v22.4 and v22.5 firmware layouts differ. Confirm the installed device's partition/layout compatibility before selecting an image.

These are sysupgrade images, not factory images. They are intended for upgrading a compatible, already-running OpenWrt installation. Keep a recovery method and configuration backup available.

## Scope

This is an initial reproducible baseline build. It does not yet modify U-Boot, flash partitions, wireless/switch drivers, or claim to fix wireless/switch stability. Those require source-level changes and hardware testing. The Tecsmart Quick Setup application is not included in this baseline build yet.
