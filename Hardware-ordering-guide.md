# Ordering
PCBA (printed circuit board assembly) has to be ordered through a vendor to manufacture the board and assemble parts. It's recommended to use a turnkey manufacturer that does both board fabrication and assembly.

JLC PCB is commonly used for quick-turn prototyping, and was used for the 2026 prototype production run: https://jlcpcb.com/

JLC's online ordering tool will help walk you through what files and specifications they need.
If you are not familiar with PCBA ordering, make sure to seek out help and external tutorials to avoid mistakes.

Files needed:
1. Gerber files (defines the printed circuit board itself)
2. NC drill files (defines drill location and size)
3. BOM file (defines part numbers and information)
4. Pick and place file (defines part location on board for machine assembly)

Finally, you'll need to define board specification and stackup. The stackup is the specification of layers and thickness of material in the printed circuit board. Recommended to follow what was done before without doing RF calculations to figure out the best option:
https://github.com/wisp/wisp6-hardware/releases#release-V2.1

# BOM
When ordering additional quantity with no design changes, the most common problem is BOM items being out of stock of unavailable, end of life (EOL), etc. You will need to find replacments for those parts with similar specifications. Parts in the RF design need to be carefully selected to match specifications of the old parts.

In some cases, a compatible part that physically fits on the existing design won't exist, and you'll need to make a hardware design modification to fit the new part.