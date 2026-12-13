# SDU / MCU Firmware Reverse-Engineering Notes

Reverse-engineering notes for the **stock Tesla small/front drive unit (SDU)** control
electronics, produced to support this open-source replacement-controller project.

Source: owned Tesla MCU update package (`2019.12.1.1.mcu1`), plaintext drive-inverter
firmware image `DIS_13-35-1_ModelS_Slave_CFG-33510` (C28x) and its companion FPGA
bitstream. Read-only static analysis of owned files only. No immobiliser / security
material is included or addressed — this is strictly the motor-control nuts and bolts.

## Contents

| File | What it is |
|------|-----------|
| `SDU_FPGA_FINDINGS.md` | Full write-up: FPGA role (fixed deadtime, gate protection, current decode), PWM generation, current/angle paths, FPGA/DSP split. Front & rear FPGA bitstreams proven byte-identical. |
| `SDU_FPGA_REGISTER_MAP.csv` | Peripheral/register map observed in the firmware. |
| `SDU_MCU_PINOUT.md` | C28x (TMS320F2812-class) pinout derived from the firmware's GPIO mux + peripheral config, grouped by subsystem, with 176-PGF pin numbers where known. |
| `SDU_MCU_PINOUT.csv` | 67-signal pinout table. |
| `SDU_FAULT_HANDLING.md` | DSP-side fault handling: software PWM kill (COMCONA FCMPOE clear + 50 % park), run/enable flag, duty clamp, plausibility window, fault latch and report-and-clear, debounce counters, and what is not recoverable from the DSP (FPGA-fabric protection, runtime-selected limits). |
| `SDU_FAULT_REGISTERS.csv` | Address/register/threshold table backing the fault-handling write-up. |

## Confidence labels used throughout

- **[C]** confirmed from bytes in the image
- **[I]** inferred from those bytes + known architecture
- **[H]** hypothesis
- **[X]** from the TI datasheet/TRM (SPRS174 / SPRU078)

Key hardware facts (stock SDU): PWM is generated on-chip by the C28x Event Manager
(EVA, ~9.94 kHz, 3 complementary pairs); deadtime is **fixed in the FPGA fabric**, not
DSP-programmable; front current sensing is analog (Melexis MLX → on-chip ADC), rear uses
a 1-bit delta-sigma sensor decoded in the FPGA; the FPGA sits on the C28x external
interface (XINTF Zone 6) and handles gate protection. The DSP has no armed hardware
PWM trip pin (PDPINTA unused); its own shutdown path is software.
