# Panasonic Lumix DMC-FS7 - Reverse Engineering & Modding Blueprint

## 1. Hardware & Encryption Summary

- **Camera**: Panasonic Lumix DMC-FS7
- **SoC / CPU**: Venus Engine (MN103S / AM33) (`mn10300:LE:32:default`)
- **RTOS**: uITRON
- **Firmware**: `FS7__110.bin` (v1.10, `6489600` bytes / `0x630600`)
- **UPD Mode 2 Integrity**:
  - MD5 (`@0x040..0x04F`): `38d850c5f82582c1884be2a4f5a8f33b` (100% verified)
  - Bit-for-bit roundtrip SHA-256: `613efe9a15a4f826e52f3a7dfc7c2e4d460bd604e0894dad1cf5f7e426c2f0dc`
- **SDRAM Load Address (VMA)**: `0x55be0000`
- **Ghidra 12.2 C Decompilation**: **5 785 functions** (**99.97% clean**, 247 455 lines, 5.97 MB) in `decompiled/fs7_program_all.c`

---

## 2. Partition Table (11 Partitions)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x2c0000` (2816 KB) | `0x00010000` |
| `02` | `storage` | `0x2c4600` | `0x0` (0 KB) | `0x00320000` |
| `03` | `eep_ow_a` | `0x2c4600` | `0x2000` (8 KB) | `0x00320000` |
| `04` | `eep_ow_b` | `0x2c6600` | `0x2000` (8 KB) | `0x00324000` |
| `05` | `eep_adj` | `0x2c8600` | `0x3000` (12 KB) | `0x00328000` |
| `06` | `eep_fix` | `0x2cb600` | `0x5000` (20 KB) | `0x0032b000` |
| `07` | `history` | `0x2d0600` | `0x10000` (64 KB) | `0x00330000` |
| `08` | `osdover` | `0x2e0600` | `0x180000` (1536 KB) | `0x00340000` |
| `09` | `osddata` | `0x460600` | `0x180000` (1536 KB) | `0x004c0000` |
| `10` | `frame_pack` | `0x5e0600` | `0x50000` (320 KB) | `0x00bd0000` |

---

## 3. Automated Firmware X-Ray (`lumix_fw_tool.mjs scan`)

```text
=== LUMIX FIRMWARE X-RAY: FS7 v1.10 ===
Partitions: 11
Program VMA (detected): 0x55be0000
Free Code Cave (0xFF) : 0x235e34..0x2bffff (552.4 KB)
  DMC-          -> 0xff10:"DMC-FS7"
  .upd          -> 0x1e3b9b:"A:\\FS7e.upd", 0x1e3ba6:"A:\\FS7.upd"
  .AHX          -> 0x1ef928:"U\\FS7.AHX", 0x1ef932:"\\FS7E.AHX"
  FIRMWARE.BIN  -> 0x207b5d:"B:\\FIRMWARE.BIN", 0x207b6d:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x207b3f:"B:\\ROMDATA.BIN", 0x207b4e:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x207933:"B:\\SETUP.ADJ", 0x207941:"A:\\SETUP.ADJ", 0x207b23:"UB:\\SETUP.ADJ"
  .RW2          -> 0x207c1c:".RW2", 0x208f5b:".RW2"
  .RAW          -> 0x207c16:".RAW", 0x208f61:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0x961cc
```
