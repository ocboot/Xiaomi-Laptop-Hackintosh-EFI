# Xiaomi Laptop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-11-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Xiaomi Laptop** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Xiaomi Air 12.5 2017 TM1607** | - | - | macOS | [Download 7z](https://github.com/ocboot/Xiaomi-Laptop-Hackintosh-EFI/releases/download/latest/Xiaomi-Air-12.5-2017-TM1607-EFI.7z) · [Details](https://ocboot.com/xiaomi-air-125-2017-tm1607-efi/) |
| **Xiaomi Air 13.3 (TM1613)** | - | - | macOS | [Download 7z](https://github.com/ocboot/Xiaomi-Laptop-Hackintosh-EFI/releases/download/latest/Xiaomi-Air-13.3-TM1613-EFI.7z) · [Details](https://ocboot.com/xiaomi-air-133-tm1613-efi/) |
| **Xiaomi Air 13.3 TM1703 TM1604** | - | - | macOS | [Download 7z](https://github.com/ocboot/Xiaomi-Laptop-Hackintosh-EFI/releases/download/latest/Xiaomi-Air-13.3-TM1703-TM1604-EFI.7z) · [Details](https://ocboot.com/xiaomi-air-133-tm1703-tm1604-efi/) |
| **Xiaomi Mi Gaming Laptop 1 TM1705** | - | - | macOS | [Download 7z](https://github.com/ocboot/Xiaomi-Laptop-Hackintosh-EFI/releases/download/latest/Xiaomi-Mi-Gaming-Laptop-1-TM1705-EFI.7z) · [Details](https://ocboot.com/xiaomi-mi-gaming-laptop-1-tm1705-efi/) |
| **Xiaomi Mi Gaming Laptop 2 TM1801** | - | - | macOS | [Download 7z](https://github.com/ocboot/Xiaomi-Laptop-Hackintosh-EFI/releases/download/latest/Xiaomi-Mi-Gaming-Laptop-2-TM1801-EFI.7z) · [Details](https://ocboot.com/xiaomi-mi-gaming-laptop-2-tm1801-efi/) |
| **Xiaomi Pro 15 2020 TM1905** | - | - | macOS | [Download 7z](https://github.com/ocboot/Xiaomi-Laptop-Hackintosh-EFI/releases/download/latest/Xiaomi-Pro-15-2020-TM1905-EFI.7z) · [Details](https://ocboot.com/xiaomi-pro-15-2020-tm1905-efi/) |
| **Xiaomi RedmiBook 13 (TM1921) / 14 (TM1901)** | - | - | macOS | [Download 7z](https://github.com/ocboot/Xiaomi-Laptop-Hackintosh-EFI/releases/download/latest/Xiaomi-RedmiBook-13-TM1921-14-TM1901-EFI.7z) · [Details](https://ocboot.com/xiaomi-redmibook-13-tm1921-14-tm1901-efi/) |
| **Xiaomi RedmiBook 14 (TM1814)** | - | - | macOS | [Download 7z](https://github.com/ocboot/Xiaomi-Laptop-Hackintosh-EFI/releases/download/latest/Xiaomi-RedmiBook-14-TM1814-EFI.7z) · [Details](https://ocboot.com/xiaomi-redmibook-14tm1814-efi/) |
| **Xiaomi RedmiBook 14 II TM2001 RedmiBook 16 TM2003** | - | - | macOS | [Download 7z](https://github.com/ocboot/Xiaomi-Laptop-Hackintosh-EFI/releases/download/latest/Xiaomi-RedmiBook-14-II-TM2001-RedmiBook-16-TM2003-EFI.7z) · [Details](https://ocboot.com/xiaomi-redmibook-14-ii-tm2001-redmibook-16-tm2003-efi/) |
| **Xiaomi RedmiBook Air 13 TM1947** | - | - | macOS | [Download 7z](https://github.com/ocboot/Xiaomi-Laptop-Hackintosh-EFI/releases/download/latest/Xiaomi-RedmiBook-Air-13-TM1947-EFI.7z) · [Details](https://ocboot.com/xiaomi-redmibook-air-13-tm1947-efi/) |
| **Xiaomi Ruby 15.6 TM1709** | - | - | macOS | [Download 7z](https://github.com/ocboot/Xiaomi-Laptop-Hackintosh-EFI/releases/download/latest/Xiaomi-Ruby-15.6-TM1709-EFI.7z) · [Details](https://ocboot.com/xiaomi-ruby-156-tm1709-efi/) |

## Model Notes & BIOS Settings

### Xiaomi Air 12.5 2017 TM1607

Known Issues:
1. Shutdown may fail and reboot instead; shut down from Windows or hold the power button for 6 seconds to force power off.
2. Trackpad does not work.
3. Audio stops working after rebooting from Windows into macOS; shut down completely and cold-boot directly into macOS.
4. Monterey 12 is recommended.

### Xiaomi Air 13.3 TM1703 TM1604

Supports Xiaomi Mi Notebook Air 13.3 2018 i5-8250U / i7-8550U (TM1703), Air 13 2017 i5-7200U (TM1604), and Air 13 2019 MX250 (TM1703).

Theoretically supports Sequoia and Tahoe as well—feel free to test.

### Xiaomi Mi Gaming Laptop 1 TM1705

Xiaomi Mi Gaming Laptop 1 (TM1705, 7th Gen Kaby Lake platform, i5-7300HQ + GTX 1050 Ti) Hackintosh, verified on both Monterey 12.5 and Ventura 13.6.5.

Notes: Use USB Type-C for external display output; HDMI does not work.

### Xiaomi Mi Gaming Laptop 2 TM1801

Xiaomi Mi Gaming Laptop 2 (TM1801, 8th Gen Coffee Lake-H platform, i7-8750H + GTX 1060) Hackintosh, verified on Sonoma 14.7.1.

Notes: There is also a 7th Gen TM1701 variant whose EFI is not interchangeable—make sure to download the right one. Sequoia can be installed, but Intel Wi-Fi kext support is not yet mature there, so Sonoma 14 is recommended.

### Xiaomi Pro 15 2020 TM1905

Xiaomi Mi Notebook Pro 15 2020 (TM1905, i7-10510U + MX250) Hackintosh, verified on Sonoma 14.7.1.

SMBIOS/model identification is somewhat specific and generally applies only to the TM1905 model number. Important reminder: Avoid using Intel SSDs for macOS on this machine.

### Xiaomi RedmiBook 13 (TM1921) / 14 (TM1901)

RedmiBook 13 (TM1921, i5-10210U + MX250) Hackintosh. Hardware is nearly identical to the RedmiBook 14; verified on both Monterey 12.6.3 and Sonoma 14.7.5.

Notes:
1. Do not install Ventura—it has too many issues.
2. Common RedmiBook issue: internal speakers have no sound; audio only works through the headphone jack.

RedmiBook 14 (TM1901, 10th Gen Comet Lake-U platform, i5-10210U + MX250) Hackintosh, verified on Monterey 12.6.3.

### Xiaomi RedmiBook 14 (TM1814)

First-gen RedmiBook 14 (i7-8565U + MX250) Hackintosh, verified on Big Sur 11.6.5.

Known Issues:
1. Cannot install Monterey—keyboard and mouse stop working after a reboot or shutdown.
2. Internal speakers have no sound; audio only works via headphones (a common RedmiBook issue).

### Xiaomi RedmiBook 14 II TM2001 RedmiBook 16 TM2003

Xiaomi RedmiBook 14 II (model TM2001, Ice Lake architecture), verified on Sequoia 15.4.1.

### Xiaomi Ruby 15.6 TM1709

Xiaomi Mi Notebook Ruby 15.6 (TM1709, i5-8250U + MX110) Hackintosh (note: not the Mi Notebook Pro 15.6). Ventura 13 is the recommended maximum.

Notes:
1. Under Ventura, Wi-Fi works (USB Wi-Fi adapter); Bluetooth is untested.
2. External display will not show output on first plug-in—unplug and replug it once to get a signal.
3. Set the internal display refresh rate to 48Hz; set external display resolution to 1080p or lower at 30Hz maximum.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Xiaomi-Laptop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
