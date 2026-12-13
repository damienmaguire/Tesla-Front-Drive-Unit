# Front SDU (Model S/X Slave) — Motor-control FAULT HANDLING in the C28x DSP

**Target firmware:** DIS_13-35-1_ModelS_Slave_CFG-33510.hex (TMS320F2812 / C28x)
**Scope:** Functional motor-control protection only — fault detection, PWM shutdown, latching, CAN event reporting. Owned file, read-only. Region 0x3F7FF8–0x3F7FFF skipped. No security/immobiliser content.
**Date:** 12 Dec 2026 (Europe/Dublin)
**Builds on:** SDU_FPGA_FINDINGS.md, SDU_FPGA_REGISTER_MAP.csv, SDU_MCU_PINOUT.md (unchanged by this pass).

**Confidence tags:** [C] confirmed from disassembled code · [I] inferred from code + architecture · [H] hypothesis · [X] TI datasheet/TRM · [O] owner-stated.

**Method:** Ghidra (TMS320C28x:LE:32:f2812) forced-disassembly of targeted ranges + a DP-tracking pass over the flash image (word addresses, EA = (DP<<6)|off6). Scripts in `scripts_fault/`; raw lifts in `scripts_fault/liftranges.out`, `liftranges2.out`, `faultscan.out`. All register names from TI DSP281x headers.

**Addressing note:** Word addresses throughout. EVA base 0x7400 (DP=0x1D0), EVB base 0x7500 (DP=0x1D4), ADC 0x7100, GPIO 0x70C0 (DP=0x1C3), eCAN-A 0x6000 (DP=0x180). Key RAM state lives in page 0x3F80xx (DP 0xFE00/0xFE01) and 0x3F9xxx.

---

## 0. Executive summary (plain language)

The DSP protects the inverter in **software**, not through a hardware trip pin:

1. There is **no hardware PWM trip** (PDPINTA is not armed — see SDU_MCU_PINOUT.md §7). If the firmware wants to kill the gates it does it in software.
2. The **master "gates on/off" switch is COMCONA bit 9 (FCMPOE)** on the C28x Event Manager. Set it and the six PWM pins drive; clear it and they go to high-impedance (gates off). The firmware clears it in its shutdown routine and also parks all three duty compares at 50 %.
3. A separate **software run flag** at RAM 0x3F8038 gates the whole output calculation: when it is 0 the computed duties are forced to zero, so even before FCMPOE is touched the modulator outputs neutral.
4. There is one **explicit software plausibility window** on an Event-Manager timer value, a couple of **debounce/dwell counters** that saturate at 500 counts, and a **fault-latch bit** that, once set, triggers a **CAN/diagnostic event report** (an 8-bit event code) and is then cleared.
5. **Nothing in the DSP reads an FPGA fault/status register.** XINTF Zone 6 is timed and enabled, but no Zone-6 load or store exists in this image (confirmed again here). So whatever protection the FPGA fabric does (desat, hard over-current, deadtime blanking) is **invisible from the DSP side** and cannot be recovered from this firmware.

---

## 1. FPGA Zone-6 status/fault reads — NONE FOUND  [C negative result]

Requirement 1 asked which FPGA Zone-6 registers are read as fault/status words. **Answer: none are, in this image.**

- DP-tracking pass: **no** `MOVW DP` sets DP into the Zone-6 range (DP 0x4000–0x5FFF ⇒ base 0x100000–0x17FFFF). So there are no DP-direct loads/stores to FPGA registers.
- Pointer pass (prior work, re-confirmed): the only `MOVL XARn,#0x1000xx` immediate (0x3DB8EB) is inside a Q-math/IMACL constant sequence, not an FPGA pointer. All other 0x1xxxxx immediates are math constants (see SDU_FPGA_FINDINGS.md §11.2).
- XTIMING6 is still programmed (Zone 6 bus is timed), so CS6 exists, but **no register traffic to it appears**. [C]

**Consequence:** FPGA-side fault detection/latching (e.g. gate-driver desaturation, hard over-current comparators, deadtime blanking) is implemented **only in the Actel fabric** and is **not recoverable from the DSP dump**. A bitstream/structural pass or a bench probe on the CS6 bus would be needed. This is the single biggest open unknown.

---

## 2. PWM shutdown path — on-chip, via COMCONA.FCMPOE  [C]

### 2.1 Master output enable bit
COMCONA (0x7411) bit 9 = **FCMPOE** (Full Compare Output Enable). 1 = PWM1–6 driven; 0 = all six outputs high-impedance (gates off). [X]

| Address | Instruction | Effect | Conf |
|---|---|---|---|
| 0x3DFB06 | `MOV @0x11,#0xA400` | init: CENABLE=1, **FCMPOE=0** → outputs start **disabled** at boot | [C] |
| 0x3D8A9E | `OR @0x11,#0x200` | **ENABLE** outputs (set FCMPOE) | [C] |
| 0x3E0714 | `OR @0x11,#0x200` | **ENABLE** outputs (second enable context) | [C] |
| 0x3E2E96 | `AND @0x11,#0xFDFF` | **SHUTDOWN** outputs (clear FCMPOE → hi-Z) | [C] |

### 2.2 The shutdown routine (≈0x3E2E94)  [C]
```
3e2e94: MOVW DP,#0x1d0        ; EVA base 0x7400
3e2e96: AND  @0x11,#0xFDFF    ; COMCONA: clear FCMPOE  -> PWM1..6 HI-Z (gates off)
3e2e98: MOV  @0x17,#0x0EBE    ; CMPR1 = 0x0EBE  (= T1PR/2, 50% duty = neutral)
3e2e9a: MOV  @0x18,#0x0EBE    ; CMPR2 = 0x0EBE
3e2e9c: MOV  @0x19,#0x0EBE    ; CMPR3 = 0x0EBE
3e2e9e: MOVW DP,#0xFE00
3e2ea0: MOV  @0x38,#0         ; clear RUN flag 0x3F8038 = 0
3e2ea1..3: MOV @...,#0        ; clear 0x3F804E
```
So a shutdown = **disable compare outputs + park duties at 50 % + clear the software run flag**. Safe/neutral state. [C]

### 2.3 Enable sequence  [C]
Both enable sites set FCMPOE then immediately set the run flag:
```
3d8a9e: OR @0x11,#0x200      ; COMCONA FCMPOE = 1
3d8aa6: MOVB @0x38,#0x1      ; RUN flag 0x3F8038 = 1
```
(same pattern at 0x3E0714 → 0x3E071D). Ordering is **enable-outputs-then-set-flag**; no explicit delay instruction between them. [C]

### 2.4 Software gating of the modulator by the run flag  [C]
Independently of FCMPOE, the output-compute routine checks the run flag and forces zero when not running:
```
3d8dc0: MOV AL,@0x38         ; read RUN flag 0x3F8038
3d8dc1: SB  ...,NEQ          ; if !=0 (running) compute duties
3d8dc2: (else) XAR2/XAR0/XAR7 = 0  -> outputs forced to 0
```
A second enable-gated path at 0x3E0FF1 does the same, with a 500-count dwell (`CMP @0x3,#0x1F4`). [C]

### 2.5 Duty clamp before the compares  [C]/[I]
Before writing CMPR1/2/3 the routine at 0x3D8460 **saturates each duty to the PWM period** T1PR (0x1D7C = 7548):
```
3d848b: CMP @0x17,#0x1D7C ...      ; compare against T1PR
3d8491: MOVL XAR5,#0x1D7C          ; clamp high to 0x1D7C
3d8499: MOVL XAR5,#0x1D7B          ; (or 0x1D7B)
... repeated for the other two legs ...
3d84cf: MOV *+XAR4[0x17/18/19],ARx ; write CMPR1/2/3 (0x7417/18/19)
```
This is PWM-saturation, not a protection trip, but it bounds the modulator. It also decides what to shadow based on FCMPOE:
```
3d84e5: TBIT *+XAR4[0x11],#0x9     ; test COMCONA FCMPOE
3d84e6: SB ...,TC                  ; if enabled -> store real duties to shadow 0x3F8040
3d84e7..ee: else store 0x08000000  ; neutral shadow when outputs disabled
```

**Context:** This output stage runs inside the control work dispatched from the T1-overflow ISR (see §6), i.e. the **ISR/control context**, not background. [I]

---

## 3. Software protection thresholds  [C values / [I],[H] units]

### 3.1 Event-Manager timer plausibility window  [C]
At the end of the output routine (0x3D84FD):
```
3d84fd: MOVW DP,#0x1d0
3d84ff: MOV  AL,@0x5          ; read EVA T2CNT (0x7405)
3d8500: CMP  AL,#0x2AF        ; 0x2AF = 687
3d8502: SB   ...,LO           ; if below -> fault
3d8503: CMP  AL,#0x15D8       ; 0x15D8 = 5592
3d8505: SB   ...,LOS          ; if <= upper -> OK
3d8506: OR   @0xf,#0x2        ; FAULTFLAGS (0x3F804F) bit1 = 1  (LATCH)
3d850a: MOV  @0xd,AL          ; latch the offending value at 0x3F804D
3d850d: OR   @0xf,#0x1        ; FAULTFLAGS bit0 = 1 ("updated/valid")
```
- **Raw window:** value must lie in **[0x2AF, 0x15D8] = [687, 5592]**; outside → latch fault bit1. [C]
- **What the value is:** EVA Timer-2 count (T2CNT). T2 is the capture/time-base associated with CAPCONA (0x30FC); the window is therefore a **plausibility check on a captured timing/position value** (e.g. a resolver/position period or an edge interval). [I]
- **Engineering units:** cannot be pinned without the capture-source scaling; if T2 runs at HSPCLK-derived rate this is a period/interval window, not a current/voltage. Treat units as **unknown** [H].

### 3.2 No literal ADC-result thresholds found  [C negative / open]
No simple `CMP ADCRESULTx,#const` (phase current / DC-bus / temperature vs a constant) exists in the statically-reachable code. Current/voltage/temperature limit tests, if present, live in the **dynamically-dispatched control handler** (function pointer at 0x3F9AC4, see §6) and/or are expressed as Q-math limit compares (`CMPL ACC,@var`) against calibration RAM rather than literals. **Open.** [I]

### 3.3 PWM-period clamp constant
0x1D7C (7548) = T1PR; used only as the duty saturation limit (§2.5), not a protection trip. [C]

---

## 4. Fault latching, debounce / dwell counters, report-and-clear  [C]

### 4.1 Fault-flag word — 0x3F804F (FAULTFLAGS)  [C]
| Bit | Set at | Cleared at | Meaning |
|---|---|---|---|
| 0 | 0x3D850D `OR @0xf,#1` | — | "result updated / valid" strobe [I] |
| 1 | 0x3D8508 `OR @0xf,#2` | 0x3E2CAF `AND @0xf,#0xFFFD` | **latched plausibility fault** (§3.1) [C] |

Latched value stored at 0x3F804D; a counter at 0x3F804C. [C]

### 4.2 Fault report-and-clear routine (0x3E2C9E)  [C]
```
3e2c9f: TBIT @0xf,#0x1        ; FAULTFLAGS bit1 latched?
3e2ca0: SB   ...,NTC          ; no -> return
3e2ca1: MOVW DP,#0xFE10 ...   ; build event payload
3e2ca9: MOVB AL,#0x62         ; event/fault CODE = 0x62
3e2caa: MOV  AH,@0xd          ; + latched value (0x3F804D)
3e2cab: LCR  0x3DF5C2         ; -> event reporter (see §5)
3e2caf: AND  @0xf,#0xFFFD     ; clear fault latch bit1
3e2cb1: MOV  @0xc,#0          ; clear counter 0x3F804C
```
So the state cycle is **detect (set bit1) → report (code 0x62 + value) → clear bit1**. Clearing is unconditional after the report, i.e. a **latched-until-serviced** fault with automatic clear once reported (not a hard lockout). [C]/[I]

### 4.3 Debounce / dwell counters (saturate at 500 = 0x1F4)  [C]
- 0x3DF824 block: `INC @0x0` then `CMP @0x0,#0x1F4`; on reaching 500 it latches a flag (`MOVB @0x1,#1`), resets the counter, and calls actions (LCR 0x3E24D4, LCR 0x3E2D48). RAM base 0x3F9180. A classic **debounce → latch → act**. [C]/[I]
- 0x3E2F6A block: `CMP @0x28,#0x1F4`; `SB …,HIS` (saturate at 500) else `INC`. A **dwell/settle counter** capped at 500 ISR ticks. [C]/[I]
- 0x3E0FF3: `CMP @0x3,#0x1F4` in the enable-gated output path — another 500-count dwell before acting. [C]

These 500-count limits are **loop/tick counts** (≈ dwell time at the ISR rate), not engineering thresholds. [I]

### 4.4 Retry / auto-restart
No explicit retry-with-backoff or auto-restart counter was isolated. Re-enable happens by the normal enable path (§2.3) when the higher-level state machine commands it; the fault latch self-clears after reporting (§4.2). A dedicated fault state machine beyond the per-event latch bits is **not visible statically** (command/state dispatch is function-pointer driven — §6). [I]

---

## 5. Fault / event reporting  [C]/[I]

### 5.1 Event-code reporter — function 0x3DF5C2  [C]
Called with an 8-bit code in AL and a value in AH. Observed call sites / codes:
| Caller | Code (AL) | Context |
|---|---|---|
| 0x3E2CAB | **0x62** | plausibility-window fault (§4.2) + latched value |
| 0x3E2F05 | **0x58** | another event (state-machine branch) |

A related variant 0x3DF95E is called from the CAN command dispatcher. These 8-bit codes are the firmware's **fault/event IDs**; 0x58 and 0x62 are confirmed, the full table is not enumerated here. [C]/[I]

### 5.2 CAN path  [C]/[H]
eCAN-A is active (control 0x6000, DP=0x180). TX uses **mailbox RAM at 0x6100**; multiple TX builders populate it (0x3DB394, 0x3DF2A7, 0x3E0235, 0x3E0298, 0x3E0E86 …) and RX processors read it (0x3DA6F4, 0x3DF300 …). Init at 0x3DA6AA sets bit timing (CANBTC-area writes 0x0013/0x0152) and mailbox config. [C]

**The exact CAN message ID and byte layout that carries fault code 0x62/0x58 is not closed** — the reporter (0x3DF5C2) feeds an internal queue that the CAN TX builders later serialise, so code→CAN-ID mapping needs further tracing. [H] (open).

---

## 6. ISR structure and dispatch (where fault logic runs)  [C]/[I]

T1-overflow ISR (PIE slot 14 / INT2.7) at **0x3E5AC0**:
```
3e5ac0: CLRC AMODE; push XAR0
3e5ac6: ADDL *(0x3F9ACA),ACC    ; software tick++
3e5aca..cf: read 0x3F9C97 masked 0xC004, conditional
3e5adc: LCR 0x3E5BAC             ; optional sub-task
3e5ae5: MOVL XAR7,*(0x3F9AC4)    ; load control function pointer
3e5ae7: LB  *XAR7                ; dispatch control work (dynamic)
```
- **ISR_STATUS word 0x3F9C97** is polled all through the handler tree (13 read sites, 0x3E558F … 0x3E5BCE), tested with masks **0xC001 / 0xC004 / 0xC008** (bits 15 & 14 always, plus one of 0/2/3). Bits 15/14 behave as master run/fault gating; the low bits select sub-handlers. [C] structure, [I] meaning.
- The actual current-control + any current/voltage/temperature limit tests run in the **function pointed to by 0x3F9AC4**, which is set at runtime, so its body is **not statically resolvable** from the flash image. This is why §3.2 thresholds are not visible. [C]/[I]

---

## 7. GPIO inputs polled as fault lines  [C]/[I]

- **No hardware PWM trip:** PDPINTA path not armed (GPDMUX bit0 = GPIO; EVAIMRA PDPINT not unmasked). Confirmed consistent with SDU_MCU_PINOUT.md §7. The only PWM kill is the software FCMPOE clear (§2). [C]
- The output routine reads EVA **T2CNT** (0x7405) as the plausibility input (§3.1) — that is the one "fault input" clearly polled. [C]
- Discrete GPIO data-register **reads** that gate the control were not isolated as fault inputs; most GPIO traffic in this image is **output** sets/clears (enable/LED/contactor-type lines, GPGCLEAR/GPFSET writes). Any discrete FAULT_IN on a GPIO pad is **not identified** from code alone — cross-ref the pinout's "unknown discretes" (SDU_MCU_PINOUT.md §6) with a schematic. [I]

---

## 8. What is NOT recoverable from the DSP side

1. **All FPGA-fabric protection** (over-current/desat comparators, gate blanking, deadtime, any latch the FPGA owns) — no DSP Zone-6 access exists. Needs bitstream/structural analysis or a bench probe on the CS6 bus. **Biggest unknown.** [C]
2. **Current / DC-bus / temperature limit values** — live in the runtime-dispatched control handler (ptr 0x3F9AC4), not in static flash. [I]
3. **Full fault-code table and the CAN ID/bytes** that carry each code — reporter 0x3DF5C2 feeds an internal queue; only codes 0x58 and 0x62 are confirmed here. [H]
4. **Engineering units** of the [687, 5592] T2CNT window — depends on the capture source scaling. [H]

---

## 9. Artefacts (this pass, all in /workspace/tesla_sx_ice/ian/)
- `SDU_FAULT_HANDLING.md` (this file)
- `SDU_FAULT_REGISTERS.csv` (register/threshold/address table)
- `scripts_fault/FaultScan.java`, `LiftRanges.java`, `LiftRanges2.java` (Ghidra), raw output `scripts_fault/*.out`
