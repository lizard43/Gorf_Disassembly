# DNA Design Reference — Gorf

Reusable design techniques recovered from the original implementation. Original locations identify the mechanism; reuse notes describe applications for new development. Detailed implementation remains in the linked reference.

| ID | Pattern | Original implementation | Reuse | Reference |
| --- | --- | --- | --- | --- |
| GF-D01 | Direct-threaded execution | `DSPATCH`, `TERSE_COLON_ENTRY`, `_RETURN` | TERSE runtime with distinct parameter/control stacks and native primitive continuation. | [Source / reference](../docs/TERSE_ARCHITECTURE.md) |
| GF-D02 | Inline operand widths | `_LIT`, `_LITbyte`, `_ARRAY`, `_BARRAY` | Compact literal encoding and operand-aware ROM tooling. | [Source / reference](../docs/TERSE_ARCHITECTURE.md#inline-operands) |
| GF-D03 | Hardware-assisted pixel transfer | Magic ports `$0C/$19`; pattern board `$78–$7E` | Native drawing words that encapsulate hardware transfer setup. | [Source / reference](../README.md#function-generator-and-video-hardware) |

See the [DNA Design Reference index](https://github.com/astrocadester/astrocadester/blob/main/dna-design-reference.md) for related implementations. Add established discoveries here with stable IDs, source locations, reusable applications and hardware or runtime preconditions.
