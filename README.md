# ORCA

ORCA is a two-wide out-of-order RV32IMA SoC with the packed SIMD (P) extension, written in SystemVerilog. It runs at 200 MHz on a Kria KV260 and boots a no-MMU Linux kernel. On CoreMark it does 6.30 per MHz on the board, 17% more per clock than NaxRiscv and 34% more than BOOM with the same compiler and tuning.

**Everything is on the site: https://jsnhynh.github.io/orca/**

## This repository

| Folder | Contents |
|---|---|
| `docs/` | the built site |
| `diagrams/` | draw.io and SVG diagrams |
| `results/` | board logs (architecture tests, CoreMark, a Linux boot) and Vivado reports for the full SoC |
| `src/` | the KV260 kit: `run.py`, the prebuilt bitstream and images, and the software sources |

Quick start, with a KV260 on USB and `xsdb` installed:

```
python3 src/run.py linux
```

The RTL is private, because the source repository still holds coursework RTL and infrastructure I'm not allowed to publish. All rights reserved; the files may be used to build and run the kit (see `NOTICE.md`).
