# ML-KEM-768 Hardware Core — Evidence Package

Public proof-of-work repository for an independent ML-KEM-768 (FIPS 203, k=3) RTL implementation
targeting XC7Z010-class FPGAs and ASIC porting.

**This repository contains no RTL.** The source is proprietary and available to licensees under NDA.

## What is here

| Path | Content |
|---|---|
| `index.html` | Landing page (GitHub Pages) — numbers, verification status, scope |
| `MLKEM768-OnePager.pdf` | Two-page technical summary, no client name |
| `ACVP-run-log.txt` | Raw log of the 10-case NIST ACVP vector run |
| `verification-record.md` | Verification record V1–V14 |

## Verified numbers

- 7,048 LUT6 / 3,254 FF / 6 BRAM36 / 31 DSP48 on `xc7z010clg400-1` (40% / 9% / 10% / 39%)
- WNS +4.594 ns, WHS +0.015 ns at 31.25 MHz, post-route, slow corner
- KeyGen 188,731 / Encaps 221,993 / Decaps 317,787 cycles — rejection path identical
- ACVP 10 cases × 5 fields = 50/50 PASS, bit-exact

Vector conformance run by the author. **Not** a CAVP certificate — that requires an
NVLAP-accredited laboratory on NIST ACVTS.

## Licence

Documents and logs: free to read and share.
RTL, testbenches, golden model: proprietary, written licence only.
