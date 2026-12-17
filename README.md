# Plant Footing Designer

An interactive web tool for **limit-state design of isolated square footings** under axial column loads, as used under pipe-rack columns and equipment pedestals in process plants.

Change any input and every design check, the plan and section drawings, the bar bending schedule and the quantities update instantly.

**Codes:** IS 456:2000 · SP 16 · IS 2502 (BBS)
**Tech:** HTML · CSS · JavaScript (no frameworks, runs entirely in the browser) · MS Excel

> Design aid for learning, not for construction.

## Features
- **Inputs:** column load, column size, safe bearing capacity, founding depth, concrete and steel grade, bar diameter, clear cover
- **Design checks per IS 456:** footing size from service loads, bending at the column face, two-way (punching) shear, one-way shear, area of steel with minimum-steel and spacing limits, development length, and a soil-pressure re-check with real self-weight
- **One-way shear fix options:** deepen the slab or add steel to raise τc
- **Live drawings:** plan and section A–A
- **Bar bending schedule and quantities** (concrete, steel, PCC) per footing
- **Load presets** for a pipe-rack column, pump pedestal and heavy rack bent
- **Theory notes and interview questions** for each design step

## Example
900 kN column (400 mm square), SBC 200 kN/m², M25 / Fe500 → **2.25 m × 2.25 m × 520 mm** footing, governed by one-way shear.

## Run it
Open `index.html` in any browser. No install or server needed.

## Excel version
`excel/Footing_Design_IS456.xlsx` does the same design in a spreadsheet, with sheets for the design, depth trials, BBS & BOQ, and the IS 456 tables used.
