# Coasteminder

A coaster that reminds me to drink water. When a cup is set down, it opens Spotlight on my Mac (`Cmd + Space`) and types "KEEP DRINKING". I made it because I kept forgetting to drink water while working.

It uses a Seeed Studio XIAO RP2040 running CircuitPython, with an MX switch under one large 3D printed keycap that doubles as the coaster surface.

## How it works

- The top of the coaster is one oversized keycap sitting on four MX switches.
- One switch is wired to the XIAO. The other three are not connected and only keep the keycap level, so it presses evenly wherever the cup is placed.
- When the switch is pressed, the XIAO acts as a USB keyboard: it sends `Cmd + Space`, waits one second, then types `KEEP DRINKING` and presses Enter.
- It waits for the cup to be lifted before it can trigger again.

This is written for macOS. On Windows, `Win + Space` changes the keyboard layout instead of opening search, so the shortcut in `code.py` would need to change.

## Bill of Materials

| Item | Qty | Source | Price (USD) |
|------|-----|--------|-------------|
| Seeed Studio XIAO RP2040 | 1 | [Seeed Studio](https://www.seeedstudio.com/XIAO-RP2040-v1-0-p-5026.html) | $3.99 |
| MX switches (1 active, 3 stabilizing) | 4 | [Amazon](https://www.amazon.com/dp/B0FYR9X5QH) | $15 |
| Custom PCB (Gerbers in `PCB/Coasteminder.zip`) | 1 | [JLCPCB](https://jlcpcb.com) | $4 |
| USB-C cable | 1 | [Amazon](https://www.amazon.com/dp/B01GGKZ2SC) | $10 |
| PLA filament (case, cover and keycap) | small amount | [Bambu Lab](https://us.store.bambulab.com/products/pla-matte) | ~$20 / spool |
| **Total** | | | **~$53** |

Tools used: Bambu Lab A1 mini ([link](https://bambulab.com/en-us/a1-mini)) and a soldering iron. The BOM is also in [`BOM.csv`](BOM.csv).

## Wiring

The PCB handles all of the wiring:

| XIAO pin | Connects to | Notes |
|----------|-------------|-------|
| D0 | Switch pin 1 | Input with internal pull-up |
| D3 | Switch pin 2 | Output held low, used as ground |

Schematic:

<img width="650" alt="Coasteminder schematic" src="https://cdn.hackclub.com/019f90e1-98ce-7261-9284-5b75ba0bebf4/Screenshot%202026-07-22%20at%2011.39.47%E2%80%AFAM.png" />

PCB:

<img width="300" alt="Coasteminder PCB routing" src="https://cdn.hackclub.com/019f90e1-8bdb-762e-9d86-7546c99a6e10/Screenshot%202026-07-22%20at%2011.45.46%E2%80%AFAM.png" /> <img width="450" alt="Coasteminder PCB with components" src="https://cdn.hackclub.com/019f90e1-8310-74d5-ae8e-906f8758b675/Screenshot%202026-07-22%20at%2011.46.00%E2%80%AFAM.png" />

## 3D model

Inside, with the PCB, XIAO and all four switches in place:

<img width="500" alt="Coasteminder internals" src="https://cdn.hackclub.com/019f90e3-38e5-7324-a0ec-adb120b94bc2/Screenshot%202026-07-23%20at%202.30.21%E2%80%AFPM.png" />

Cross-section of the full assembly:

<img width="500" alt="Coasteminder cross-section" src="https://cdn.hackclub.com/019f9134-1a0e-7283-bb39-d9de89fdeb7b/Screenshot%202026-07-23%20at%203.57.14%E2%80%AFPM.png" />

## Files

- `CAD/` - Fusion 360 file plus STEP and STL for the top, bottom and cover
- `PCB/` - KiCad project and Gerber zip
- `CODE/` - `code.py`, libraries and settings for the CIRCUITPY drive
- `adafruit-circuitpython-seeeduino_xiao_rp2040-en_US-10.2.1.uf2` - CircuitPython firmware

## Assembly

1. Order the PCB by uploading `PCB/Coasteminder.zip` to JLCPCB.
2. Print the top, bottom, cover and keycap.
3. Solder the XIAO and the active switch to the PCB.
4. Place the PCB in the bottom piece.
5. Snap the three stabilizing switches into the top plate and set it over the PCB so the active switch lines up.
6. Fit the cover around everything. It has a cutout for the USB-C port and keeps spills away from the electronics.
7. Press the keycap onto all four switches.

Assembly video: https://youtube.com/shorts/zYlzpWiB-x4?feature=share

## Flashing

1. Hold BOOT on the XIAO and press RESET. A drive called RPI-RP2 appears.
2. Drag the `.uf2` file onto it. The board restarts as CIRCUITPY.
3. Delete everything on CIRCUITPY and copy in the contents of the `CODE` folder:

<img width="723" height="140" alt="CIRCUITPY drive contents" src="https://github.com/user-attachments/assets/f9543655-7d8b-4031-8fe4-b8eadf1f626f" />

## Images

<img width="699" height="919" alt="Coasteminder" src="https://github.com/user-attachments/assets/17159679-1d29-4fe1-bfe9-87923301300f" />
