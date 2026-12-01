# HP Slim Pavilion Desktop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP Slim Pavilion Desktop** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP Slim 290** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Slim-Pavilion-Desktop-Hackintosh-EFI/releases/download/latest/HP-Slim-290-EFI.7z) · [Details](https://ocboot.com/hp-slim-290-efi/) |
| **HP Slimline 270** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Slim-Pavilion-Desktop-Hackintosh-EFI/releases/download/latest/HP-Slimline-270-EFI.7z) · [Details](https://ocboot.com/hp-slimline-270-efi/) |

## Model Notes & BIOS Settings

### HP Slim 290

HP Slim Desktop 290-p0xxx (UHD 630 iGPU-only), supports dual-booting macOS and Windows.

Using direct HDMI output, the iGPU, audio, Ethernet, and USB ports are all fully working. Runs smoothly and reliably for daily workloads such as video editing.

### HP Slimline 270

For HP Slimline Desktop PC 270-p0xx and Pavilion Desktop PC 570-p0xx (7th Gen HD 630 iGPU). Only supports direct HDMI output without adapters.

Also likely compatible with same-platform models such as HP 280 G3 / 282 G3 / 288 G3 (MT or SFF).

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-Slim-Pavilion-Desktop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
