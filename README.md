# ENGG*4550 — VLSI Digital Design

VLSI design coursework for **ENGG\*4550 VLSI Digital Design** (University of Guelph): a bottom-up
digital datapath built from custom **1-bit cells** up to an **8-bit** design, with schematic capture,
functional verification, and timing/delay analysis.

## What's here

Built bottom-up and verified at each level:

| Block | Schematic | Test | Delay |
|---|---|---|---|
| Full adder | 1-bit & 8-bit | `8BITFATEST` | `8bitFA_Delay` |
| Multiplexer | 1-bit & 8-bit | `8BITMUXTEST` | `8bitMUX_Delay` |
| Register | 1-bit & 8-bit | `8BITREGTEST` | `8bitREG_Delay` |
| **Top level** | `TOP_LEVEL_SCHEMATIC` | `TOPLEVELTEST` | `Top_LEVEL_Delay` |

- `images/` — schematics, functional test waveforms, and delay/timing results for every block
- `ENGG4550_Report.pdf` — the written report

## Tools

Cadence Virtuoso (schematic capture and simulation).

---
B.Eng., University of Guelph
