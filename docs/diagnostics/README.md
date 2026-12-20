# Gorf Diagnostics

This directory documents the original Program-2 game diagnostics and the separate Midway service equipment used to test Gorf. It is a source-level baseline, not a bench qualification.

## Resident Service Code

Source: [Gorf_Disassembly.asm](../../src/Gorf_Disassembly.asm).

| Entry or reference | Observed operation |
| --- | --- |
| `_CHECKBUTT` | Reads port $10, masks $04 and branches around the diagnostic call when the condition is false. |
| $BCB9 | Native routine entered by the service thread. Fills direct screen RAM $4000–$7FFF using LDIR, checks the pattern and changes palette registers $00/$04 on differences. Starts with $FF and complements the pattern between passes. |
| Following $BCB9 routine | Disables interrupts and sets I to zero; initializes HL to WPRAMSTART ($D000), DE to DEMOMODE ($D001), BC to $0FFF. Writes through the range, with $A5 written to port $5B to enable protected writes. |
| `GOSHOW` | Reads port $10 and tests masks $20 and $10 before dispatching separate screen actions. |
| `CKSM1` | $5A checksum byte in the resident source. The complete ROM-check flow still requires tracing; this constant by itself does not establish coverage. |

The VRAM and static-RAM paths sample port $10 between passes and can exit when the sampled input changes. The static-RAM path touches the full $D000–$DFFF device, including protected bookkeeping. Do not assume that invoking the resident diagnostic preserves scores or other saved state.

The game-side sequence, error-color interpretation and exact screen/action selection remain open. Priority 7 in [RE priorities](../RE_PRIORITY.md) is the existing home for the remaining trace.

## Universal Tester

The original [Gorf service data sheet](https://arcarc.xmission.com/Test%20Equipment/Bally%20Midway%20Universal%20Tester/ds%20gorf.pdf) identifies the following kit:

| Component | Part number |
| --- | --- |
| Program ROM | 0917-00803-4000 |
| Game harness | A917-00030-0014 |
| Overlay | 0917-00901-10XF |
| CCR/audio interface | A084-91549-C917 |
| Video cable | A917-00030-0015 |

The archived GORF.716 is a 2,048-byte fixture EPROM (SHA-256 `92b8d44ad171f8054b58a86a550ccbd94706658df6d5747e784eebc3b12d8dfa`). It resides in the tester, not the game ROM board. Original sources: [Universal Tester archive](https://arcarc.xmission.com/Test%20Equipment/Bally%20Midway%20Universal%20Tester/). Preserve the fixture ROM separately from Program-2 game ROMs.

The dedicated Midway card-rack RAM and Pattern Test boards are another system. Their original test PROMs remain an acquisition target; no fixture ROM substitutes for them. See [Card Rack System Part 1](https://arcarc.xmission.com/PDF_Arcade_Bally_Midway/Midways_Card_Rack_System_Part_1.pdf).

## Qualification

- Record ROM revision, board identifiers, cabinet type (upright/cocktail) and harness provenance.
- Trace service entry, exit and failure paths in MAME before claiming runtime results.
- Measure continuity with the harness disconnected and power off; document connector orientation, keyed pins and ground return before any powered use.
- Record original switch states, video observations and sound/speech results separately from electrical measurements.
- Record dedicated RAM/Pattern PROMs independently if original dumps are acquired.

No new ROM, source patch, harness wiring or hardware execution result is asserted by this document.
