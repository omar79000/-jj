# Phicomm K2 — Complete OpenWrt Firmware

This branch builds integrated OpenWrt 25.12.6 sysupgrade images for Phicomm K2 (PSG1218), including LuCI and the original Tecsmart Quick Setup payload.

## Included features

- Tecsmart Quick Setup original payload: AP, PPPoE and WDS are the intended modes.
- LuCI and rpcd runtime.
- Explicit PPPoE client packages: `ppp` and `ppp-mod-pppoe`.
- MT76x2 Wi-Fi driver package required by the upstream K2 profile.
- Final-image checks for the application, PPPoE runtime and Wi-Fi driver package.

The original application source is preserved from `omar79000/pot-yy` at commit `96e7938564c87547862da7e4429dd3c69ad055df`. No functional rewrite of the original runtime payload is claimed in this build.

## Two hardware layouts

OpenWrt defines two distinct flash layouts, so the build produces two separate artifacts:

- `layout-v22.4`: v22.4 or older; firmware partition starts at 0x50000; maximum image size 7872 KiB.
- `layout-v22.5`: v22.5 or newer; permanent_config occupies 0x50000..0x9ffff and firmware starts at 0xa0000; maximum image size 7552 KiB.

These are not interchangeable. Confirm the board revision/layout before installing. Both are sysupgrade images, not factory images.

## Build

Open **Actions → Build Phicomm K2 Complete Firmware** and run the workflow, or push a change to this branch. Each artifact contains the sysupgrade image, SHA-256 checksum and build information. Firmware binaries are not committed to Git.

## Important compatibility and service notes

The source application originated in OpenWrt 25.12.4 on ramips/mt7621. It is being carried into OpenWrt 25.12.6 on ramips/mt7620. Static syntax and final-image checks do not establish that its network reconfiguration works correctly on a K2.

The app's AP/WDS path can rewrite wireless/network configuration, remove WAN sections, and stop firewall/DHCP services. Its PPPoE path writes WAN credentials and assumes a suitable WAN device/topology. PPPoE client packages are now included explicitly.

Firewall/NAT is intentionally retained at this stage: removing it without an alternative would break routed Internet sharing for clients behind a PPPoE-connected K2. Local dnsmasq/odhcpd and core logging will be minimized only after the final AP/PPPoE service design and package dependencies are validated.

No U-Boot replacement, flash repartitioning, EEPROM/calibration modification, wireless-driver replacement, switch-driver replacement, or proven stability fix is included. See [ENGINEERING-PLAN.md](ENGINEERING-PLAN.md) for the design and hardware validation gate.

**Do not install on a production router as a first test.** Use a recoverable spare device with a verified recovery method and a configuration backup.

The CI verifier inspects the unpacked final root filesystem directly (kernel module, PPPoE plugin, wpad binary and Tecsmart files); it does not assume an APK database is shipped in the read-only image.

## Wireless stability backport under evaluation

The branch includes a targeted five-line MT76 NAPI scheduling backport for the exact mt76 source revision used by OpenWrt 25.12.6. CI compiles the patched core module with the matching ramips/mt7620 SDK and overlays that module into both images. This addresses a documented CPU-contention failure mechanism seen on related MT7620A + MT7612E hardware; it is not a promise that all Wi-Fi freezes are fixed. Hardware stress and soak tests remain mandatory. Details and source references are in [ENGINEERING-PLAN.md](ENGINEERING-PLAN.md).

The MT76 patch job restores the exact OpenWrt `package/kernel/mt76` recipe from the `v25.12.6` source tag into the stripped SDK before compiling the matching kernel module.
