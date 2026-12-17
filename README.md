# Linux 6.18 kernel for the Redmi Note 13 4G (sapphire / sapphiren)

Kernel for the Redmi Note 13 4G (Qualcomm SM6225 "khaje") on **Linux 6.18**: Android Common Kernel `android17-6.18-lts` at **6.18.68** with the SM6225 vendor tree and the sapphire drivers ported to it. The kernel version is `6.18.68-sapphire`, built without root.

The 5.15 kernel is on the [`lineage-23.2-caf`](../../tree/lineage-23.2-caf) branch (open-source 5.15, rebuilt from CodeLinaro) and on [`lineage-23.2`](../../tree/lineage-23.2).

## Layout

| Path | Contents |
|---|---|
| `common` | ACK `android17-6.18-lts` 6.18.68 (`32ad3c73`) plus the CronoXRemix SM6225 changes |
| `soc`, `qcom-modules` | SM6225 vendor drivers and Qualcomm techpacks for 6.18, from [CronoXRemix](https://github.com/SanketRohilla/android_kernel_xiaomi_sm6225_6.18) (tapas/topaz, same SoC) |
| `vendor/sapphire-extra` | sapphire drivers: `qpnp-smb5` charger, `qpnp-qg` fuel gauge, `usbpd`, `qpnp-pdphy`, charge pumps `sc8541`/`bq25960`, `cp_qc30`, `xm_smart_chg`, `pd_policy_manager`, touch `focaltech_ts_i2c`, `lct_tp`, `xiaomi_touch_game`, `miev`, reboot reason, NFC `st21nfc`, vibrator `qpnp-vibrator-ldo`, `spi-msm-geni` |
| `vendor/sapphire-auth` | battery authentication (`battery_auth_class`, `auth_battery`, `ds28e30`/`slg`/`stick` verify) |
| `vendor/sapphire-camera` | sapphire camera-kernel |
| `vendor/sapphire-audio` | audio-kernel with the sapphire speaker amplifiers (`fs1815` x2, `aw87xxx`, `lct_audio_info`) |
| `vendor/sapphire-ipa` | data IPA (`ipa_fmwk`, `gsim`, `ipam`, `ipanetm`, `ipa_clientsm`, `rndisipam`) |
| `ci/scripts` | build system: `build_all_ci.sh` (GKI, soc, techpacks), `build_sapphire_ci.sh` (sapphire modules, `vendor_boot` stage 1, `vendor_dlkm`, AnyKernel3 zip) |
| `ci/sapphire` | sapphire lists and the AnyKernel3 script |
| `docs`, `patches`, `provenance`, `profiles`, `tools`, `kernel-6.18` | documentation and sources of the 6.18 port |

The device tree is the sapphire one (`kernel_xiaomi_sapphire-devicetrees`); 6.18 boots with the same DTB and DTBO as 5.15.

## Status (sapphiren, Lunaris 3.14)

Works: boot, display (120 Hz), touch, USB/ADB, charging, battery level, temperature and authentication, camera, fingerprint and face unlock, audio (both speakers), calls and VoLTE, mobile data, Wi-Fi, Bluetooth, vibration.

## Building

```sh
P=/path/to/prebuilts   # AOSP clang-r584948c, kernel-build-tools (linux_musl-x86), GNU make 4.3
CLANG_BIN=$P/clang-r584948c/bin KBUILD_TOOLS_BIN=$P/kbt/linux_musl-x86/bin MAKE43_BIN=$P/make43/bin \
  bash ci/scripts/build_sapphire_ci.sh
```

Outputs:
- `out-gki/arch/arm64/boot/Image`: the kernel;
- `out-sapphire/stage1_modules.tar.gz`: first-stage modules for `vendor_boot` (`lib/modules`);
- `out-sapphire/vendor_dlkm.img`: `vendor_dlkm` with every module;
- `out-release/*.zip`: AnyKernel3 zip that installs the three on the active slot from recovery.

The toolchain is fetched the same way as `.github/actions/setup-k618` in the CronoXRemix tree: `clang-r584948c` from `platform/prebuilts/clang/host/linux-x86` and `linux_musl-x86` from `kernel/prebuilts/build-tools`, both on the `main-kernel-2026` branch.

## License

GPL-2.0, like the upstream sources it is based on.
