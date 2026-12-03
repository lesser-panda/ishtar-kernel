# ishtar-kernel

Linux kernel patches and config for the **Xiaomi 13 Ultra** (codename *ishtar*, Snapdragon 8 Gen 2 / SM8550).

This repository holds a patch series on top of upstream **v7.4-rc5** and the tested kernel config. It is packaged
as `kernel-ishtar` by [ishtar-packages](https://github.com/lesser-panda/ishtar-packages), which builds Fedora RPMs
and publishes them as a dnf repository.

## Contents

| Path | What |
|---|---|
| `patches/series`, `patches/*.patch` | the patch series, applied in order with `patch -p1` |
| `config/ishtar.config` | the kernel config the patches were tested with |
| `config/source-commit` | development-tree commit the series was exported from |

## Patches

| # | Subsystem | Origin |
|---|---|---|
| 0001 | dt-bindings: board compatibles, panel, ST FTM5 touchscreen | fuxi port |
| 0002 | arm64 dts: Xiaomi 13 (fuxi) device trees | fuxi port |
| 0003 | arm64 dts: Xiaomi 13 Ultra (ishtar) | this project |
| 0004 | drm/panel: fuxi and ishtar AMOLED panels | fuxi port + this project |
| 0005 | drm/msm: DSI command mode and DP fixes | fuxi port + this project |
| 0006 | input: ST FTM5 touchscreen | fuxi port + this project |
| 0007 | net: IPA v5.5 / QRTR (modem data path) | fuxi port |
| 0008 | wifi: ath12k WCN7850 (rfkill quirk, regulatory) | fuxi port + this project |
| 0009 | ufs: SM8550 fixes | fuxi port |
| 0010 | soc/qcom: SCM, PDR, SMMU, eUSB2 repeater | fuxi port |
| 0011 | mfd: qcom-pm8008 without interrupt line | this project |
| 0012 | misc: fuxi camera power | fuxi port |
| 0013 | ASoC: qcom sc8280xp machine driver for the Xiaomi speakers/mics | fuxi port + this project |
| 0014 | power: qcom_battmgr for the Xiaomi firmware (charge limit, battery authentication, board temperature) | fuxi port + this project |

"fuxi port" is the Xiaomi 13 (fuxi) mainline port by ilovecnxx,
<https://github.com/ilovecnxx/xiaomi13-fuxi-linux-ubuntu26.10-kernel7.3> (commit `0684649`); its kernel changes are
redistributed here under the kernel's GPL-2.0 with that attribution.

The series is generated from the development tree grouped by subsystem (not commit by commit) and is checked to
reproduce that tree exactly.

## Not included

No firmware. The ADSP, GPU and other signed vendor firmware stays on the phone and is used from there at runtime;
nothing proprietary is redistributed. The device tree has no Bluetooth address: each phone's own address has to be
set at runtime.

## Status

Early. Booted from RAM (`fastboot boot`) on one phone: display, touch, GPU, Wi-Fi, Bluetooth, audio, USB-C (incl.
DisplayPort), battery/charging incl. USB PD, sensors. Not yet installed to storage; no camera, modem, NFC,
fingerprint.

## License

GPL-2.0-only, as the Linux kernel (see `LICENSE`).
