# Verification Record — ML-KEM-768 Core v3.2

**Version:** v3.2, 20 December 2026
**Device:** xc7z010clg400-1 (XC7Z010, CLG400, speed grade −1)
**Tools:** Vivado 2026.1 · Icarus Verilog 12 (`iverilog -g2012`)
**Reproduce:** every row below names the exact command that produced it.

This is an evidence ledger, not a changelog. Each row exists to answer one question a buyer will
ask: *"what exactly did you run, and what came out?"* Every claim here is backed by a log or a tool
report. Nothing is estimated.

---

## 1. Functional correctness (V1–V4)

| ID | What it proves | Command | Expected | Observed |
|---|---|---|---|---|
| **V1** | FIPS 203 known-answer test: KeyGen, Encaps, Decaps, and the Decaps rejection path | `vvp sim/tb_kat.vvp` | `ALL PASS`; 188,731 / 221,993 / 317,787 / 317,787 cycles | ✅ ALL PASS |
| **V2** | Full on-chip self-test: KeyGen→Encaps→Decaps, compares `ek` prefix and `ss` | `vvp sim/tb_selftest.vvp` | `SELFTEST: PASS`, `led=1110` | ✅ PASS |
| **V3** | Top level: POR, clock divider, reset synchroniser, UART output | `vvp sim/tb_top.vvp` | prints `ML-KEM-768 SELFTEST: PASS`, `done=1 fail=0` | ✅ PASS |
| **V4** | Unit level: Montgomery, Barrett, bit-pack/unpack, NTT boundaries | `vvp sim/tb_misc.vvp` | `ALL PASS` | ✅ PASS |

V1 proves the design is self-consistent. It does not prove interoperability — see V14.

## 2. Interoperability — NIST ACVP vectors (V14)

| ID | What it proves | Command | Expected | Observed |
|---|---|---|---|---|
| **V14** | Interoperability with the outside world: official NIST ACVP ML-KEM-768 vectors, 10 cases, every field compared byte-by-byte | `python3 tools/acvp_prep.py --n 10 && python3 tools/acvp_check.py --build` | `ACVP RESULT: ALL PASS` (50/50 fields) | ✅ ALL PASS — [raw log](ACVP-run-log.txt) |

Fields compared per case: `ek` (1184 B), `dk` (2400 B), `ct` (1088 B), `ss` from Encaps (32 B),
`ss` from Decaps (32 B). Ten cases × five fields = 50 comparisons, zero mismatches.

Case coverage includes the `decapsulation` VAL cases where `fail=1` is the **required** outcome —
those are the implicit-rejection tests, and they pass by rejecting.

> **This is vector conformance, not CAVP validation.** Formal CAVP certification requires an
> NVLAP-accredited laboratory running the vectors on NIST ACVTS. No such certificate is claimed.

## 3. FPGA implementation (V5–V8)

| ID | What it proves | Expected | Observed |
|---|---|---|---|
| **V5** | Synthesis + implementation completes cleanly | 0 errors, 0 critical warnings | ✅ 0 / 0 (79 warnings, all triaged — §5) |
| **V6** | Post-route static timing at 31.25 MHz | WNS ≥ 0, WHS ≥ 0 | ✅ **WNS +4.594 ns**, **WHS +0.015 ns** (design level; `clk_core` period 32 ns) |
| **V7** | It fits the smallest Zynq | fits | ✅ LUT 7,048 / 17,600 (40%) · FF 3,254 / 35,200 (9%) · BRAM 6 / 60 (10%) · DSP 31 / 80 (39%) |
| **V8** | A bitstream is produced | `.bit` written | ✅ `build/mlkem_zybo_xc7z010.bit` |

Per-clock-group timing, critical paths and utilisation are in the Vivado reports
(`utilization.rpt`, `timing_summary.rpt`, `timing_paths.rpt`).

## 4. Verification without a board (V9)

| ID | What it proves | Command | Expected | Observed |
|---|---|---|---|---|
| **V9** | The synthesised netlist behaves identically to the RTL — i.e. inference of DSP48E1 and RAMB36E1 changed nothing | `source scripts/sim_gate.tcl` | `[gate] PASS` | ✅ **PASS**, `led=1110`, `$finish` at 14,574,360 ns — **the same instant as the RTL simulation**, cycle for cycle |

This is the row that matters most to a buyer who does not want to trust a video of LEDs.
RTL simulation and gate-level simulation terminate at the identical timestamp, which means the
synthesiser did not alter a single cycle of behaviour.

SDF-annotated post-route timing simulation is available but not required: V6 already signs off
setup and hold statically.

## 5. Warnings — triaged, and answerable

| Warning | Where | Why it is acceptable |
|---|---|---|
| `[Synth 8-7137] Set and reset with same priority` ×8 | `pwm_engine` pipeline registers `q_a1b1/q_a0b0/q_a0b1/q_a1b0/zeta_r/q_z/q_s/q_0` | These eight registers are write-only, never reset; their power-up value is irrelevant. Adding a reset would push the fqmul out of the DSP48 P register — a net loss. V9 proves no behavioural difference. |
| Same, ×29 | `mlkem768_selftest`, `ss_enc[3..31]` buffer | Test harness, not part of the licensable core (`mlkem768_core`). |
| `[Synth 8-589] === → ==` | `mlkem768_selftest.sv:167,169` | 1-bit compare, no X values, equivalent. |
| `[Synth 8-6014] Unused sequential element removed` | `barrett.sh_s3_reg`, `mlkem768_core.bp_busy_r_reg/abs_b_reg`, `ek_buf_reg[4..25]` | Dead logic; removal is correct. |

## 6. What a licensee receives

| Stage | Delivered |
|---|---|
| Evaluation (NDA) | This record, the ACVP log, the Vivado reports, the two-page summary, encrypted RTL (IEEE 1735) |
| Licensed | Plain RTL, testbenches, build scripts, `INTEGRATION.md`, full log set |
| Certification lab | All raw logs, version SHA-256, reproduction commands |
