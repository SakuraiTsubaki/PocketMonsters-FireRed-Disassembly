# FireRed DoSoftReset disassembly

The existing Japanese reconstruction remains the origin reference. All 8 cataloged releases (Japanese, English, German, French, Italian, Spanish) disable IME, stop sound VSync and the scanline effect, disable DMA channels 1 through 3, and invoke SoftReset. Observed variants: no-rtc-preserve-sio.

RTC-family builds call `SiiRtcProtect` and reset with mask `0xFF`; FireRed/LeafGreen builds omit RTC protection and preserve SIO registers with mask `0xDF`. Per-release maps retain ranges, hashes, ordered call targets, hardware writes, and raw-free CFGs. No ROM instructions or binaries are published.

Naming and behavior are corroborated by pret/pokefirered at 037335f4c725d7c9aecdac87066f2002b4bd7e14, src/main.c.
