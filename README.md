# fujifilm-x100f-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X100F** (`FPUPDATE.DAT`, v2.18).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X100F** |
| **Processor** | Unknown |
| **Firmware File** | `FPUPDATE.DAT` (v2.18, 53.54 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `c0d4c31985aaf793e060924fbfdfbd7cf205a27986cda43c1806688e01523f89` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x23025c.bin` | `0x23025c` | 32-bit | `0xb51000` | `0xcd3438` | 1 | `decompiled/stream_00_0x23025c.c.gz` |
| `stream_01_0x42025c.bin` | `0x42025c` | 32-bit | `0x135c000` | `0x1362d58` | 1 | `decompiled/stream_01_0x42025c.c.gz` |

## Usage

Inspect or unpack your own official `FPUPDATE.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FPUPDATE.DAT
node open-camera-firmware.mjs unpack FPUPDATE.DAT unpacked/
```
