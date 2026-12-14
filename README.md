# Spur40

> Production files for a custom 40% mechanical keyboard with a left XT column and magnetic blocker.

![Spur40 Keyboard Preview](assets/preview.jpg)

## Overview
This repository contains ready-to-manufacture production files (Gerbers, BOM/CPL, STEP/DXF) to build your own **Spur40**. Source CAD and KiCad project files are not included.

## Specifications
* **Layout:** 40% with left XT column (split spacebars only)
* **Mount:** Gasket mount
* **Typing Angle:** 5.7°
* **Case Material:** CNC Anodized Aluminum (hidden screws design)
* **Plate Material:** FR4 (1.5 mm)
* **Blocker:** Removable magnetic blocker (Brass / Wood / Polycarbonate)
* **PCB:** Custom RP2040-based hotswap PCB (Gateron v2 sockets are preferred)

## Repository Structure
* [`/case`](case/) — Production 3D models (STEP) and drawings for CNC machining, DXF files for plate/foam cutting, and blocker files.
* [`/pcb`](pcb/) — Production Gerber files, BOM, and CPL for PCB manufacturing and assembly (PCBA). Board schematics file is included as well.

## Bill of Materials (Hardware)
* **Screws:** 6x DIN 7991 M2x6 mm
* **Magnets:** 4x 3x2mm neodymium magnets
* **Gaskets:** 8x PORON gaskets, 2x4x6 mm
* **Plate foam:** 3.5 mm PORON foam, laser cutting
* **Bumpons / Feet:** 4x 4 mm wide, 1.5 mm thick, 30 mm long; rounded, flat
* **Stabilizers:** PCB-mount, 2x 2u (spacebars only)

## Manufacturing & Assembly Notes
* **Case & Plate:** All case dimensions include 0.2 mm tolerances, if not stated otherwise in the drawings.
* **Magnets Warning:** Double-check magnet polarity before gluing them into the case and the removable blocker — once glued, they are extremely difficult to remove.
* **PCB Assembly:** Should be done at the factory, if you are not comfortable with stencils and heat guns. In order to flash a freshly built board, connect it to the computer, and it will appear as a USB drive. Then simply copy the .uf2 file, and the board will restart automatically. To reflash a PCB, either double tap the solder jumper pads below the MCU twice with tweezers, or hold the ESC key while plugging in the USB cable.

## Firmware
* **Pre-compiled VIAL Firmware:** [file](paprikman_spur40_vial.uf2), see the [vial.rocks](https://vial.rocks) website for online keyboard configuration.
* **Note on Sleep/Wakeup:** The firmware contains a custom watchdog code in order to prevent the RP2040 chip from getting suspended if the host drops some SoF frames. This is intended to stop the board from getting irresponsive after waking the PC with a keystroke. This is most likely to happen if you're using Windows 11 with S3 sleep mode available only, and/or a USB hub. **If you do not need/trust this firmware, you should build your own using the schematics for the MCU pinout reference.**

## Usage & Terms
These files are provided free of charge. I kindly ask that you use them for personal, non-commercial builds only, and refrain from commercial production, distribution, or sale of kits or PCBs based on these files.

For private group buys, simply reference this repository or its author — no special permission is required.

**Disclaimer:** All files are provided "as is", without warranty of any kind. You are solely responsible for correctly reading, verifying, and interpreting the provided files. The author holds no responsibility or liability for any errors, manufacturing defects, or losses resulting from incorrect ordering or assembly.


---
*Originally showcased on [r/MechanicalKeyboards](https://www.reddit.com/r/MechanicalKeyboards/comments/1ygp7ac/spur_40_custom_project_with_gmk_taiga/).*
