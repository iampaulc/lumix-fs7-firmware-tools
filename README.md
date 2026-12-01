# Panasonic Lumix DMC-FS7 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (5 785 functions / 247 455 lines of C)** for the **Panasonic Lumix DMC-FS7** (Venus Engine (MN103S / AM33), uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip (same master key across 18 verified Lumix models).
  - MD5 verified (`@0x040`): `38d850c5f82582c1884be2a4f5a8f33b`.
  - Roundtrip verified: `SHA-256 = 613efe9a15a4f826e52f3a7dfc7c2e4d460bd604e0894dad1cf5f7e426c2f0dc`.
- **Full C Decompilation Included (`decompiled/fs7_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x55be0000`** (`mn10300:LE:32:default`).
  - **5 785 functions** decompiled (**99.97% clean**, **247 455 lines of C**, ~5.97 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 11 Partitions Extracted (`decrypted_partitions/`)**.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/fs7_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x55be0000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 11 extracted partitions + `partitions.json` |
| `FS7__110.bin` / `FS7__110_DECRYPTED.bin` | Official & decrypted v1.10 firmware images |
| `FS7_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files, RAW/AVCHD & OSD targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info FS7__110.bin
node lumix_fw_tool.mjs decrypt FS7__110.bin FS7__110_DECRYPTED.bin
node lumix_fw_tool.mjs scan FS7__110_DECRYPTED.bin
node lumix_fw_tool.mjs unpack FS7__110_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack FS7__110_DECRYPTED.bin decrypted_partitions FS7_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt FS7_MOD_DEC.bin FS7_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin fs7_program.elf auto
```
