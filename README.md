# Wear NFC Reader

**Languages:** [English](#english) | [简体中文](#简体中文) | [繁體中文](#繁體中文)

---

## English

A Magisk module that puts the NFC controller of a Wear OS device into tag-reader mode. It is a minimal, "final trimmed" build: only two things are changed and everything else is kept exactly as shipped.

### The two changes

1. **Core configuration (`NXP_CORE_CONF`) in all seven chip config files.** The parameter with ID `0x33` (4 bytes) is set to `4B 9F 2D 3E`. To emulate a different UID, simply replace these eight hexadecimal digits with the target value.
2. **Polling mask in `libnfc-nci.conf`.** `POLLING_TECH_MASK=0x01`, so the controller polls NFC Technology A only.

The permission files support the same goal:

- `android.hardware.nfc.xml` declares the `nfc`, `nfc.any`, `nfc.hce` and `nfc.hcef` features.
- `nfc_excluded_core_hardware.xml` is emptied, lifting the WTS restriction on reader mode.

### Coverage

The repository ships configs for several NXP chips and reference designs — `SN100` (MTP and QRD) and `SN220` — across the 19.2 / 24 / 38.4 MHz crystal variants, so the matching file overrides the platform's stock one.

### Tested scope

Tested only on the **OnePlus Watch 2 Global (OPWWE231), Wear OS 5.0, firmware A.190**. Module version v1.9 (versionCode 109). It is published for learning how the mechanism works; please do not use it directly as a production solution.

### Install

Zip the module directory, then in the Magisk app choose **Modules → Install from storage**, select the zip and reboot. Remove the module and reboot to restore the stock NFC configuration.

### License and terms

Licensed under the MIT License — see [LICENSE](LICENSE). Terms: [DISCLAIMER.md](DISCLAIMER.md). For lawful use on your own device and testing only.

---

## 简体中文

一个 Magisk 模块，用于让 Wear OS 设备的 NFC 控制器进入标签读卡器模式。它是“最终精简版”：只做两处改动，其余全部保持出厂状态。

### 两处改动

1. **全部七个芯片配置文件中的核心配置（`NXP_CORE_CONF`）。** ID 为 `0x33` 的参数（4 字节）被设为 `4B 9F 2D 3E`。如需模拟其他 UID，替换这组 8 位十六进制数字即可。
2. **`libnfc-nci.conf` 的轮询掩码。** `POLLING_TECH_MASK=0x01`，控制器仅轮询 NFC Type A 技术。

权限文件配合实现同一目标：

- `android.hardware.nfc.xml` 声明 `nfc`、`nfc.any`、`nfc.hce`、`nfc.hcef` 特性。
- `nfc_excluded_core_hardware.xml` 被清空，解除 WTS 对读卡器模式的限制。

### 覆盖范围

仓库提供多个 NXP 芯片与参考设计的配置——`SN100`（MTP 与 QRD）和 `SN220`——并覆盖 19.2 / 24 / 38.4 MHz 晶振版本，由匹配的文件覆盖平台原厂配置。

### 测试范围

仅在 **OnePlus Watch 2 全球版（OPWWE231）、Wear OS 5.0、固件 A.190** 测试。模块版本 v1.9（versionCode 109）。发布目的仅供学习原理，请勿直接作为生产方案使用。

### 安装

将模块目录打包为 zip，在 Magisk 应用中选择**模块 → 从本地安装**，选中 zip 后重启。删除模块并重启即可恢复出厂 NFC 配置。

### 许可证与条款

采用 MIT 许可证，见 [LICENSE](LICENSE)；使用条款见 [DISCLAIMER.md](DISCLAIMER.md)。仅供在你自己的设备上合法使用及测试。

---

## 繁體中文

一個 Magisk 模組，用於讓 Wear OS 裝置的 NFC 控制器進入標籤讀卡器模式。它是「最終精簡版」：只做兩處變更，其餘全部維持出廠狀態。

### 兩處變更

1. **全部七個晶片設定檔中的核心設定（`NXP_CORE_CONF`）。** ID 為 `0x33` 的參數（4 位元組）被設為 `4B 9F 2D 3E`。如需模擬其他 UID，替換這組 8 位十六進位數字即可。
2. **`libnfc-nci.conf` 的輪詢遮罩。** `POLLING_TECH_MASK=0x01`，控制器僅輪詢 NFC Type A 技術。

權限檔案配合實現同一目標：

- `android.hardware.nfc.xml` 宣告 `nfc`、`nfc.any`、`nfc.hce`、`nfc.hcef` 特性。
- `nfc_excluded_core_hardware.xml` 被清空，解除 WTS 對讀卡器模式的限制。

### 涵蓋範圍

倉庫提供多個 NXP 晶片與參考設計的設定——`SN100`（MTP 與 QRD）和 `SN220`——並涵蓋 19.2 / 24 / 38.4 MHz 晶振版本，由符合的檔案覆蓋平台出廠設定。

### 測試範圍

僅在 **OnePlus Watch 2 全球版（OPWWE231）、Wear OS 5.0、韌體 A.190** 測試。模組版本 v1.9（versionCode 109）。發布目的僅供學習原理，請勿直接作為生產方案使用。

### 安裝

將模組目錄打包為 zip，在 Magisk 應用程式中選擇**模組 → 從本機安裝**，選取 zip 後重新開機。刪除模組並重新開機即可恢復出廠 NFC 設定。

### 授權條款與條件

採用 MIT 授權條款，見 [LICENSE](LICENSE)；使用條款見 [DISCLAIMER.md](DISCLAIMER.md)。僅供在你自己的裝置上合法使用及測試。

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
