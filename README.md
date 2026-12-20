# Coasteminder

A coaster that reminds you to drink water. When you set your drink down, it presses a key: it opens **Spotlight** (`Cmd + Space`) on your Mac and types **"KEEP DRINKING"**. I made it so I don't forget to drink water while locking in.

Powered by a **Seeed Studio XIAO RP2040** running **CircuitPython**, with an **MX Cherry switch** under a big 3D printed keycap that acts as the coaster surface.

---

## How it works
- The whole top of the coaster is one big keycap.
- **1 switch** is wired to the XIAO and does the actual press. **3 more switches** aren't connected to anything. They just hold the big keycap level so it presses evenly anywhere you set your cup.
- When the switch is pressed, the XIAO acts like a USB keyboard:
  1. Sends `Cmd + Space` (opens Spotlight)
  2. Waits 1 second
  3. Types `KEEP DRINKING` and presses Enter
- It waits for you to pick the cup up before it can trigger again.

> Made for macOS. On Windows, `Win + Space` switches keyboard layouts instead of opening search, so change the shortcut in `code.py` (for example, to just the Windows key).

---

## Bill of Materials

| # | Item | Qty | Link | Price (USD) |
|---|------|-----|------|-------------|
| 1 | Seeed Studio XIAO RP2040 | 1 | [Seeed Studio](https://www.seeedstudio.com/XIAO-RP2040-v1-0-p-5026.html) | $4 |
| 2 | MX Cherry switches (1 active + 3 stabilizers) | 4 | [Amazon](https://www.amazon.com/dp/B0FYR9X5QH) | $15 |
| 3 | Custom PCB (Gerbers in `PCB/Coasteminder.zip`) | 1 | [JLCPCB](https://jlcpcb.com) | $4 |
| 4 | USB-C cable | 1 | [Amazon](https://www.amazon.com/dp/B01GGKZ2SC) | $10 |
| 5 | PLA filament (case, cover and keycap) | small amount | [Bambu Lab](https://us.store.bambulab.com/products/pla-matte) | ~$20 / spool |
| | **Total (parts)** | | | **~$53** |
| — | 3D printer (tool – I used a Bambu Lab A1 mini) | 1 | [Bambu Lab](https://bambulab.com/en-us/a1-mini) | ~$200 |
| — | Soldering iron + solder (tool) | 1 | — | — |

*Prices are approximate. The BOM is also in [`BOM.csv`](BOM.csv).*

---

## Wiring
The PCB handles all the wiring. For reference:

| XIAO pin | Connects to | Notes |
|----------|-------------|-------|
| **D0** | Switch pin 1 | Input with internal pull-up |
| **D3** | Switch pin 2 | Set as an output held LOW, used as a "custom ground" |

The other 3 switches are only for stability and are **not** wired.

---

## Files
```
CAD/   → Fusion 360 (.f3d), STEP and STL for top, bottom and cover
PCB/   → KiCad project + Gerber zip for ordering
CODE/  → CircuitPython code.py, lib/ and settings
adafruit-circuitpython-seeeduino_xiao_rp2040-en_US-10.2.1.uf2 → CircuitPython firmware
```

---

## Assembly
1. **Order the PCB.** Upload `PCB/Coasteminder.zip` to JLCPCB.
2. **Print** the top, bottom and cover from `CAD/` and the big keycap.
3. **Solder the XIAO** onto the PCB (through-hole).
4. **Solder the active switch** onto the PCB.
5. **Place the PCB** in the bottom part.
6. **Snap the 3 stabilizer switches** into the top plate, then put the top plate over the PCB so the active switch lines up.
7. **Put the cover** around everything. It has a cutout for the USB-C port and keeps spills off the electronics.
8. **Press the keycap** onto all 4 switches.

Assembly video: https://youtube.com/shorts/zYlzpWiB-x4?feature=share

---

## Flashing
1. Hold the **BOOT** button on the XIAO, and while holding it, press **RESET**.
2. A drive called **RPI-RP2** shows up. Drag the `.uf2` file onto it.
3. The board restarts as a drive called **CIRCUITPY**.
4. Delete everything on it and copy in everything from the `CODE` folder, so it looks like this:

<img width="723" height="140" alt="CIRCUITPY drive contents" src="https://github.com/user-attachments/assets/f9543655-7d8b-4031-8fe4-b8eadf1f626f" />

5. Set a drink down and it should type "KEEP DRINKING"!

---

## Images
<img width="699" height="919" alt="Coasteminder" src="https://github.com/user-attachments/assets/17159679-1d29-4fe1-bfe9-87923301300f" />
