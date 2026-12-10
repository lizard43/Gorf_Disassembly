# Gorf — Development Remnants

v20261209-0001

## Scope and status

Partial checkpoint in the 11-title DNA TERSE production-ROM rescan. The default branch currently contains roms/sc01.bin but not the referenced roms/original/gorf.zip. The original Program 1 and Program 2 ROM sets will be supplied separately. No fresh production-ROM binary scan or independent ROM hash verification has yet been performed. The WB reconstructed five-mission image is not a substitute: research/gorf-recovery/mame-bank-comparison.json reports zero matching banks against either MAME set.

## Program 2 reference inventory

| ROM | CPU address | CRC32 |
|---|---|---|
| gorf-a.bin | $0000 | 5B348321 |
| gorf-b.bin | $1000 | 62D6DE77 |
| gorf-c.bin | $2000 | 1D3BC9C9 |
| gorf-d.bin | $3000 | 70046E56 |
| gorf-e.bin | $8000 | 2D456EB5 |
| gorf-f.bin | $9000 | F7E4E155 |
| gorf-g.bin | $A000 | 4E2BD9B9 |
| gorf-h.bin | $B000 | FE7B863D |

Do not concatenate across the video RAM hole as though it were mapped ROM. Scan each contiguous region and physical device boundaries.

## Existing source evidence

The end of src/Gorf_Disassembly.asm contains DB "GORF",0,"DNA",0 followed by 02 24 81 4A 46 FF. The packed decimal date is consistent with February 24, 1981; ASCII JF is associated in the source with Jamie Fenton. Verify these against original binaries, and compare Program 1. The source identifies a diagnostic display consumer of the game/company identification. CKSM1 is a named $5A byte; its checksum algorithm and per-device sums remain to be checked.

Gorf uses 16-bit direct-threaded execution cells, unlike Space Zap and Extra Bases byte-indexed dispatch. Initial SP=$D2C0, IX=$D340, BC=$BFB1. Native continuation JP (IY).

## Pattern Board vocabulary

Block 37 names PBLINADRL=$78, PBLINADRH=$79, PBSTAT=$7A, PBXMOD/PBAREADRL=$7B, PBAREADRH=$7C, PBXWIDE=$7D, PBYHIGH=$7E. Mode bits 0–5: PBDIR, PBEXP, PBCONS, PBFLUSH, PBFLIP, PBFLOP. Use original names where appropriate.

## Original 1979 archive correspondence

Space Zap PR #3 (https://github.com/lizard43/Space_Zap_Disassembly/pull/3) identifies exact matches against WB research/gorf-recovery/gorf-original.dnaimg, including FBEXP3 (140 bytes, disk $437C5), sin-table (62 bytes, disk $4812A), correl native body (28 bytes, disk $42746), and native DO machinery (25 bytes, disk $0E23). These are archive-to-Space-Zap correlations, not yet validated against Gorf production ROMs.

## Resume

Verify all supplied sets against MAME hashes, scan plain and high-bit text, editor screens, compiler signatures, dictionary headers and isolated threads, exact archive correlations and shared assets. Compare metadata and unmapped/unreferenced regions across revisions. Separate original archival evidence from modern WB reconstructions. No executable or build modifications in this checkpoint.
