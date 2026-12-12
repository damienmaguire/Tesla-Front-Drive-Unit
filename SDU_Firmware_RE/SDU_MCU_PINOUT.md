# Front SDU MCU pinout — TMS320F2812 (C28x) from DIS_13-35-1 CFG-33510

**Target:** DIS_13-35-1_ModelS_Slave_CFG-33510 (F2812-class)  
**Date:** 12 Dec 2026 (Europe/Dublin)  
**Scope:** Owned firmware only, read-only, functional pinout. Flash 0x3F7FF8–0x3F7FFF skipped.  
**Companion CSV:** `SDU_MCU_PINOUT.csv`

**Confidence:** [C] mux/config bytes in image · [I] inferred from those bytes + known SDU architecture · [H] hypothesis · [X] TI F2812 datasheet/TRM (SPRS174 / SPRU078 / DSP28_Gpio.h)

**Package note:** XINTF Zone 6 is timed in this image, so the part is an **F2812 with external memory** — typically **176-pin LQFP (PGF)** or 179-ball BGA (GHH/ZHH), not the 128-pin F2810/11. Physical pin numbers below are **176-PGF** from SPRS174 [X]. Board net names are inferred, not silkscreen.

**Not this map:** Newer `DIS_17-35` builds are **F2837x** with a different GPIO mux; ignore for this table.

---

## 0. How this was derived (plain language)

The C28x does not ship with a “pinout file”. What it *does* ship with is the **GPIO mux and direction registers**. Each mux bit = “this pad is the on-chip peripheral” vs “plain digital GPIO”. Direction bits say in vs out when the pad is GPIO. From that, plus ADC sequencer channel picks and which clocks are enabled in `PCLKCR`, you can rebuild which pads talk to the FPGA gates, which pad is CAN, which ADC pins are live, and which pads are still mystery discretes.

Register block used (TI `GPIO_MUX_REGS` @ **0x70C0**) [X]:

| Offset | Addr   | Register |
|--------|--------|----------|
| +0x00  | 0x70C0 | GPAMUX   |
| +0x01  | 0x70C1 | GPADIR   |
| +0x04  | 0x70C4 | GPBMUX   |
| +0x05  | 0x70C5 | GPBDIR   |
| +0x0C  | 0x70CC | GPDMUX   |
| +0x0D  | 0x70CD | GPDDIR   |
| +0x10  | 0x70D0 | GPEMUX   |
| +0x11  | 0x70D1 | GPEDIR   |
| +0x14  | 0x70D4 | GPFMUX   |
| +0x15  | 0x70D5 | GPFDIR   |
| +0x18  | 0x70D8 | GPGMUX   |
| +0x19  | 0x70D9 | GPGDIR   |

(Task brief listed slightly different absolute addresses for GPE/GPF; the TI header struct above matches the firmware’s `DP=#01C3` offsets and the Ghidra lift [C].)

### Accumulated mux / DIR after init + peripheral bring-up [C]

| Reg    | Value  | Source |
|--------|--------|--------|
| GPAMUX | 0x00FF | OR #0x00FF @ EVA init 0x3DFAC9 |
| GPADIR | 0x82FF | GPIO init 0x3DE7CD… (bit0 via *XAR) |
| GPBMUX | 0x007E | OR #0x007E @ 0x3DFACB |
| GPBDIR | 0x38C0 | GPIO init |
| GPDMUX | 0x0002 | OR #0x0002 @ 0x3DFAC7 |
| GPDDIR | 0x0062 | GPIO init |
| GPEMUX | 0x0000 | never ORed → all GPIO |
| GPEDIR | 0x0007 | bits 0–2 OUT |
| GPFMUX | 0x35C7 | runtime ORs (SPI+CAN+McBSP) |
| GPFDIR | 0x5F5D | GPIO init (+ bit0 via *XAR) |
| GPGMUX | 0x0000 | SCI-B not muxed |
| GPGDIR | 0x0020 | G5 OUT, G4 IN |

---

## 1. Gate PWM (EVA → FPGA)

EVA is the PWM source (T1PR=0x1D7C, ACTRA=0x0999 = three complementary pairs, COMCONA=0xA400, ~9.94 kHz). Deadtime is **not** on-chip (DBTCONA never written); blanking is fixed in the shared FPGA fabric (see `SDU_FPGA_FINDINGS.md` §11).

| C28x signal | Mux | 176-PGF pin [X] | Inferred board use | Conf |
|-------------|-----|-----------------|--------------------|------|
| PWM1 (GPIOA0) | PERIPH | 92 | Phase A high gate command → FPGA | [C]+[I] |
| PWM2 (GPIOA1) | PERIPH | 93 | Phase A low (complementary) → FPGA | [C]+[I] |
| PWM3 (GPIOA2) | PERIPH | 94 | Phase B high → FPGA | [C]+[I] |
| PWM4 (GPIOA3) | PERIPH | 95 | Phase B low → FPGA | [C]+[I] |
| PWM5 (GPIOA4) | PERIPH | 98 | Phase C high → FPGA | [C]+[I] |
| PWM6 (GPIOA5) | PERIPH | 101 | Phase C low → FPGA | [C]+[I] |
| T1PWM (GPIOA6) | PERIPH | *(A6; see datasheet)* | EVA timer1 PWM (often sync/aux) | [C] |
| T2PWM (GPIOA7) | PERIPH | *(A7)* | EVA timer2 PWM | [C] |

**EVB PWM also muxed** (GPBMUX=0x007E → PWM8–12 + T3PWM). PWM7 (B0) stays GPIO. These six EVB outputs are **configured as peripheral** but the motor-gate path already explained by EVA’s three pairs — treat EVB as spare/aux PWM or unused fabric inputs until a board probe says otherwise [C]+[H].

| C28x signal | Mux | 176-PGF [X] | Inferred use | Conf |
|-------------|-----|-------------|--------------|------|
| PWM7 (GPIOB0) | GPIO | 45 | Discrete; DIR=IN (GPBDIR bit0=0) | [C] |
| PWM8 (GPIOB1) | PERIPH | 46 | EVB PWM (aux / unused?) | [C]+[H] |
| PWM9 (GPIOB2) | PERIPH | 47 | EVB PWM | [C]+[H] |
| PWM10 (GPIOB3) | PERIPH | 48 | EVB PWM | [C]+[H] |
| PWM11 (GPIOB4) | PERIPH | 49 | EVB PWM | [C]+[H] |
| PWM12 (GPIOB5) | PERIPH | 50 | EVB PWM | [C]+[H] |
| T3PWM (GPIOB6) | PERIPH | *(B6)* | EVB timer3 PWM | [C]+[H] |
| T4PWM (GPIOB7) | GPIO | *(B7)* | GPIO; DIR=OUT (bit7) | [C] |

---

## 2. Position / capture / QEP

`CAPCONA=0x30FC` is written [C], **but** GPAMUX bits 8–10 stay **0** → CAP1/2/3 pads remain **GPIO**, not QEP/CAP peripheral [C]. So on-chip QEP on A8–A10 is **not** the rotor path in this build.

| C28x signal | Mux | DIR | 176-PGF [X] | Inferred use | Conf |
|-------------|-----|-----|-------------|--------------|------|
| CAP1_QEP1 (GPIOA8) | GPIO | IN | 106 | Discrete input (not QEP) | [C] |
| CAP2_QEP2 (GPIOA9) | GPIO | OUT | 107 | Discrete output | [C] |
| CAP3_QEPI1 (GPIOA10) | GPIO | IN | 109 | Discrete input | [C] |
| TDIRA (GPIOA11) | GPIO | IN | 116 | GPIO in | [C] |
| TCLKINA (GPIOA12) | GPIO | IN | 117 | GPIO in | [C] |

**Angle path (revised):** With SPI + McBSP live on Port F and CAP pins as GPIO, rotor angle is much more likely via **SPI or McBSP to an RDC / resolver-digital converter** (or FPGA angle word over XINTF) than via on-chip QEP [I]. CAPCONA may still tick a timebase used elsewhere [H].

---

## 3. ADC — current / voltage / temperature

Front SDU digitises **analog Melexis MLX** Hall current on the **C28x 12-bit ADC** [O]+[C]. ADCIN pins are dedicated (not GPIO-muxed) [X].

### Sequencer config [C]

| Register | Addr | Value | Decode |
|----------|------|-------|--------|
| ADCTRL1 | 0x7100 | 0x0100 (after reset pulse 0x4000) | ADC bring-up |
| ADCTRL2 | 0x7101 | 0x0910 | SEQ / SOC setup |
| ADCTRL3 | 0x7102 | 0x0033 | ADCCLK / power |
| ADCMAXCONV | 0x7103 | **0x3610** | MAX_CONV1=0 (1 conv SEQ1); MAX_CONV2 field=1; high bits 0x3600 unusual — reported raw |
| ADCCHSELSEQ1 | 0x7104 | **never written** | stays **0** → CONV00–03 = **CH0 (ADCINA0)** |
| ADCCHSELSEQ2 | 0x7105 | **0x7542** | CONV04=**CH2**, CONV05=**CH4**, CONV06=**CH5**, CONV07=**CH7** |

SOC trigger: **GPDMUX bit1 = T2CTRIP_SOCA** as peripheral → EVA can start ADC on timer compare/period [C].

### Channel → signal map

| ADC pin | CH# | In sequencer? | Inferred board signal | Conf |
|---------|-----|---------------|----------------------|------|
| ADCINA0 | 0 | SEQ1 default + RESULT0 read | Likely one of: phase current / Vdc / temp | [C]+[H] |
| ADCINA1 | 1 | not in CHSELSEQ2 | Unused or rare path | [H] |
| ADCINA2 | 2 | SEQ2 CONV04 | **Likely phase current (MLX)** | [C]+[I] |
| ADCINA3 | 3 | — | Unknown | [H] |
| ADCINA4 | 4 | SEQ2 CONV05 | **Likely phase current (MLX)** | [C]+[I] |
| ADCINA5 | 5 | SEQ2 CONV06 | **Likely phase current (MLX) or Vdc** | [C]+[I] |
| ADCINA6 | 6 | — | Unknown | [H] |
| ADCINA7 | 7 | SEQ2 CONV07 | **Likely Vdc or temperature** | [C]+[I] |
| ADCINB0–B7 | 8–15 | SEQ3/4 not written (reset 0) | No strong CHSEL evidence; RESULT8–15 *are* read in code — may be cascaded repeats of CH0 or later runtime reconfig **not yet closed** | [C]+[H] |

**176-PGF ADC pins [X]:** A0=174 … A7=167; B0=2 … B7=9.

**Honest gap:** We know **which** A-side channels are selected (0,2,4,5,7). We do **not** yet have a firmware symbol that names “Ia/Ib/Ic/Vdc/Temp” per channel — assignment above is by typical inverter practice + owner MLX note [H]/[I].

RESULT registers touched with `DP=#01C4`: RESULT0,2,3,4,5,7,8,9,10,12,13,14,15 [C].

---

## 4. FPGA bus — XINTF Zone 6

XINTF control/data/address pins on F2812 are **dedicated** when the interface is enabled (not in GPxMUX) [X]. Firmware programs **XTIMING6** and uses Zone 6 (CS6) for FPGA register traffic [C] (see findings §3).

| C28x signal | Role | 176-PGF [X] | Board use | Conf |
|-------------|------|-------------|-----------|------|
| XZCS6AND7 | Chip select Zone 6/7 | 133 | FPGA CS | [C]+[X] |
| XRD | Read strobe | 42 | FPGA OE/RD | [C]+[X] |
| XWE | Write enable | 84 | FPGA WE | [C]+[X] |
| XREADY | Ext ready | 161 | FPGA wait / ready | [C]+[X] |
| XA[0:17] | Address | *(datasheet)* | FPGA register address | [C]+[X] |
| XD[0:15] | Data | *(datasheet)* | FPGA data bus | [C]+[X] |
| XR/W etc. | Bus ctrl | *(datasheet)* | as required by Zone6 timing | [X] |

---

## 5. eCAN / SPI / McBSP / SCI

`GPFMUX = 0x35C7` [C] (built from peripheral init ORs @ 0x3DA69E, 0x3E0C54, 0x3E2A31…):

```
bits 0,1,2,6,7,8,10,12,13 = 1
→ SPISIMOA, SPISOMIA, SPICLKA, CANTXA, CANRXA, MCLKXA, MFSXA, MDXA, MDRA
```

| C28x signal | Mux | DIR (if GPIO) | 176-PGF [X] | Inferred use | Conf |
|-------------|-----|---------------|-------------|--------------|------|
| SPISIMOA (F0) | PERIPH | — | 40 | SPI MOSI (RDC / peripheral / flash?) | [C]+[I] |
| SPISOMIA (F1) | PERIPH | — | 41 | SPI MISO | [C]+[I] |
| SPICLKA (F2) | PERIPH | — | 34 | SPI CLK | [C]+[I] |
| SPISTEA (F3) | **GPIO** | OUT (DIR bit3) | 35 | **Software chip-select** (STE not muxed; AND #~bit3) | [C]+[I] |
| SCITXDA (F4) | GPIO | OUT | 155 | Discrete out (SCI-A off) | [C] |
| SCIRXDA (F5) | GPIO | IN | 157 | Discrete in | [C] |
| CANTXA (F6) | PERIPH | — | 87 | Vehicle / internal CAN TX | [C]+[I] |
| CANRXA (F7) | PERIPH | — | 89 | CAN RX | [C]+[I] |
| MCLKXA (F8) | PERIPH | — | 28 | McBSP TX clock | [C]+[I] |
| MCLKRA (F9) | GPIO | OUT | 25 | GPIO (McBSP RX clk off) | [C] |
| MFSXA (F10) | PERIPH | — | 26 | McBSP TX frame sync | [C]+[I] |
| MFSRA (F11) | GPIO | OUT | 29 | GPIO | [C] |
| MDXA (F12) | PERIPH | — | 22 | McBSP TX data | [C]+[I] |
| MDRA (F13) | PERIPH | — | 20 | McBSP RX data | [C]+[I] |
| XF (F14) | GPIO | OUT | *(F14)* | GPIO / XF | [C] |
| SCITXDB (G4) | GPIO | IN | 90 | SCI-B off | [C] |
| SCIRXDB (G5) | GPIO | OUT | 91 | Discrete out | [C] |

`PCLKCR` enables EVA, EVB, ADC, SPI, eCAN, McBSP in the bring-up path [C].

---

## 6. Discrete GPIO (unknown purpose — honest list)

Pads that stay GPIO with no peripheral name. Function **not** identified from mux alone; needs cross-ref to read/write sites or a schematic.

### Port A leftovers

| Signal | DIR | 176-PGF | Notes | Conf |
|--------|-----|---------|-------|------|
| GPIOA8 | IN | 106 | was CAP1 | [C] |
| GPIOA9 | OUT | 107 | was CAP2 | [C] |
| GPIOA10 | IN | 109 | was CAP3 | [C] |
| GPIOA11 | IN | 116 | was TDIRA | [C] |
| GPIOA12 | IN | 117 | was TCLKINA | [C] |
| GPIOA13 | IN | 122 | was C1TRIP | [C] |
| GPIOA14 | IN | 123 | was C2TRIP | [C] |
| GPIOA15 | OUT | 124 | was C3TRIP; cleared once at init via GPACLEAR | [C] |

### Port B

| Signal | DIR | Notes | Conf |
|--------|-----|-------|------|
| GPIOB0 | IN | PWM7 unused as PWM | [C] |
| GPIOB7 | OUT | T4PWM as GPIO | [C] |
| GPIOB8–10 | IN (DIR bits clear in 0x38C0) | CAP4–6 as GPIO | [C] |
| GPIOB11 | OUT | TDIRB; also cleared via GPBCLEAR at init | [C] |
| GPIOB12 | OUT | TCLKINB; cleared via @0x26 GPBCLEAR | [C] |
| GPIOB13 | OUT | C4TRIP; cleared via GPBCLEAR | [C] |
| GPIOB14–15 | IN | trip pins as GPIO in | [C] |

GPBDIR=0x38C0 = bits 6,7,11,12,13 OUT [C].

### Port D

| Signal | Mux | DIR | Notes | Conf |
|--------|-----|-----|-------|------|
| GPIOD0 (T1CTRIP_PDPA) | **GPIO** | IN | PDPINTA *mux path* not selected | [C] |
| GPIOD1 (T2CTRIP_SOCA) | **PERIPH** | (n/a) | ADC SOC from EVA | [C] |
| GPIOD5 (T3CTRIP_PDPB) | GPIO | OUT | discrete out | [C] |
| GPIOD6 (T4CTRIP_SOCB) | GPIO | OUT | discrete out | [C] |

### Port E — external interrupt pins used as GPIO outs

| Signal | Mux | DIR | 176-PGF [X] | Notes | Conf |
|--------|-----|-----|-------------|-------|------|
| GPIOE0 (XINT1_XBIO) | GPIO | OUT | 149 | Not XINT1 peripheral | [C] |
| GPIOE1 (XINT2_ADCSOC) | GPIO | OUT | 151 | Not XINT2 | [C] |
| GPIOE2 (XNMI_XINT13) | GPIO | OUT | 150 | Not NMI mux | [C] |

Likely enable / inhibit / contactor / LED / FPGA GPIO — **purpose unknown** [H].

---

## 7. Trips / PDPINTA — does the FPGA fault the DSP?

| Item | Evidence | Conf |
|------|----------|------|
| `OR IER,#0x1` @ 0x3DF03A | CPU INT1 group enabled (PIE group that includes **PDPINTA**) | [C] |
| PIE PDPINTA vector | Still **default** handler 0x3E5C22 in the table we inspected | [C] |
| GPDMUX bit0 (T1CTRIP_PDPA) | **0** = GPIO, not peripheral trip mux | [C] |
| Dedicated `PDPINTA` / `T1CTRIP_PDPINTA` pin | Exists on F2812 (datasheet Group-2 pin) [X] | [X] |
| Hardware behaviour | On F281x, PDPINTA can **asynchronously force PWM outputs off** even without a custom ISR | [X] |

**Conclusion:** Firmware **arms** the INT1/PDPINTA path at the IER level [C]. The GPIOD0 mux alternate is **not** used [C]. Whether the **FPGA’s fault line is wired to the dedicated PDPINTA pin** is the natural board-level answer [H] — consistent with “FPGA signals faults to DSP” but **not proven from mux bits alone**. A continuity check PDPINTA ↔ FPGA fault GPIO closes it [H].

COMCONA=0xA400 does **not** by itself document PDPINT enable fields clearly enough to claim more [H].

---

## 8. Subsystem summary diagram (logical)

```
                 ┌─────────────── TMS320F2812 ───────────────┐
  MLX Ia/Ib/Ic → │ ADCINA2/4/5/(7)  (CHSELSEQ2)              │
  Vdc / temp  → │ ADCINA0 / A7 (hyp)                         │
                 │                                            │
  resolver?   → │ SPI (F0-F2) + SW CS (F3)  and/or            │
              → │ McBSP (F8,F10,F12,F13)                      │
                 │                                            │
  vehicle CAN ↔ │ CANTXA/CANRXA (F6/F7)                       │
                 │                                            │
  FPGA regs   ↔ │ XINTF Zone6 (XA/XD/XZCS6/XRD/XWE/XREADY)   │
                 │                                            │
  gate cmds   → │ PWM1-6 (A0-A5) ──► FPGA ──► gate drives    │
                 │ T1PWM/T2PWM also muxed                     │
                 │                                            │
  fault?      → │ PDPINTA (dedicated) ── PWM trip [H]         │
                 │ GPIO E0/E1/E2, D5/D6, many A/B = discretes │
                 └────────────────────────────────────────────┘
```

---

## 9. Open items

1. Exact **Ia/Ib/Ic/Vdc/Temp** ↔ ADCINAx assignment (need ISR scaling constants or schematic).
2. Purpose of **EVB PWM8–12** (wired or dangling).
3. Which discrete GPIOs are **enable / precharge / contactor / FAULT_IN**.
4. Confirm **PDPINTA** net to FPGA with a meter.
5. Whether angle is **SPI**, **McBSP**, or **Zone6** — CAP-as-GPIO rules out on-chip QEP for this image [C].

---

## 10. Artefacts

- `/workspace/tesla_sx_ice/ian/SDU_MCU_PINOUT.md` (this file)
- `/workspace/tesla_sx_ice/ian/SDU_MCU_PINOUT.csv`
- Evidence: `ghidra_out/lift_gpio.log`, `sdu_33510.pkl`, TI SPRS174 / DSP28_Gpio.h
