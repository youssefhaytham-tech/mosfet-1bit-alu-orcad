# 1-Bit ALU from MOSFETs (OrCAD + PSpice)

A 1-bit ALU built only from CMOS gate blocks (NOT, NAND, AND, OR, XOR, 3AND) in OrCAD Capture and simulated in PSpice. A decoder driven by S1 and S0 selects XOR, AND or OR.

| S1 S0 | Operation |
|---  |     ---|
| 0 0 | ADD    |
| 0 1 | AND    |
| 1 0 | OR     |
| 1 1 | Unused |

## Files
- schematic pages: OrCAD project
- MOSFET models (add as an Include file in the simulation profile)

## Simulation
- Sources: VPULSE 0 to 5 V (B 2u period, A 4u, S0 8u, S1 16u)
- Run time: 16u, max step 10n

Video: https://www.youtube.com/watch?v=1V1huPkJ9dQ
