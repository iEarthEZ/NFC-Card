# NFC-Card
My NFC business card.

A simple NFC card made in kicad 10.0

I will be adding some features to it such as, led reacting to different links. Also i want to make it that it will open different links on a phone according to taps per second or something. Also the BOM is not accurate for all countries.

Anyone can modify and customize the base thingy i made to whatever they desire. Download the files or clone the repository and open the .pro file in kicad 10.0 and then you can access the schematic and pcb editor to edit it.

Screenshots of the schematic and pcb is shown below:
<img width="657" height="495" alt="{C847AE60-2F79-44C9-B5F4-4EBBDD12D9A6}" src="https://github.com/user-attachments/assets/19c4731c-8edf-4a8c-9d3b-c372d15e16c4" />

<img width="718" height="391" alt="{64186643-77F3-4E1D-A2A5-A389C0A6D6FA}" src="https://github.com/user-attachments/assets/589117d8-fb0d-439a-9af2-f025a91583df" />

<img width="664" height="347" alt="{ECE07834-7B8F-4D3F-9E59-715C8821668C}" src="https://github.com/user-attachments/assets/70161ee6-804a-48aa-b850-1cb5242cf4c2" />


# Bill of Materials (BOM)

**Project:** NFC Board (KiCad Footprint Assignments)\
**Target Region:** Bangladesh (with LCSC / JLCPCB part references)

| Item | Designator | Qty | Value / Part | Footprint | LCSC / JLCPCB Part # | Notes & Bangladesh Sourcing |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| 1 | `AE1` | 1 | `NFC_Antenna_25x48mm` | `NFC:NFC_Antenna_25x48mm` | *PCB Copper* | Etched on PCB copper layer (13.56 MHz NFC coil antenna, $25 \times 48\text{ mm}$). Alternatively, use a standalone 13.56 MHz NFC antenna/tag from local suppliers or Daraz BD. |
| 2 | `C1` | 1 | `220n` | `Capacitor_SMD:C_0603_1608Metric` | `C83626` / `C344195` | $220\text{ nF}$ ($0.22\ \mu\text{F}$), $50\text{V}$, X7R, 0603 MLCC. Available via LCSC/JLCPCB or 0603 SMD capacitor packs in Bangladesh (consider 0805 if hand-soldering). |
| 3 | `D1` | 1 | `LED` | `LED_SMD:LED_0805_2012Metric` | `C84260` (Green) | 0805 SMD LED (e.g., NationStar `NCD0805G1` green). Check forward voltage ($V_f$) and available local stock in BD. |
| 4 | `R1` | 1 | `47` | `Resistor_SMD:R_0603_1608Metric` | `C4296505` | $47\ \Omega$ ($47\text{R}$), 5%, 0603 SMD resistor. Verify power/current rating for your circuit and check 0603 resistor books/packs locally or order via LCSC/JLCPCB. |
| 5 | `U1` | 1 | `NT3H2111W0FHKH` | `NFC:NXP_SOT902-3_XQFN-8_1.6x1.6mm_P0.5mm` | `C710403` | NXP NTAG I²C plus 1K, XQFN-8 ($1.6 \times 1.6\text{ mm}$, $0.5\text{ mm}$ pitch). Best sourced via JLCPCB PCBA, LCSC, or international distributors shipping to Bangladesh; hot air/reflow recommended for soldering. |
