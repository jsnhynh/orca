# ORCA

ORCA is a RISC-V processor I designed in SystemVerilog. It fetches two instructions at a time, runs them out of order, and boots Linux on a Kria KV260 FPGA board at 200 MHz. It implements RV32IMA with Zicsr, Zifencei, Zba, Zbb and the draft packed SIMD (P) extension.

| CoreMark/MHz | Instructions per cycle | Clock | Size |
|---:|---:|---:|---:|
| 6.47 | 1.60 | 200 MHz | 39,721 LUTs |

All four are from the same build on the board. In simulation, with the same compiler and without its extra bit instructions, it does 17% more CoreMark work per cycle than NaxRiscv and 34% more than BOOM.

**How it works, with diagrams: https://jsnhynh.github.io/orca/**

## Run it

With a KV260 on USB and `xsdb` (Vivado or Vitis 2026.1) installed:

```
python3 src/run.py linux
```

`coremark` and `act` (the 88 RISC-V architecture tests) work the same way.

## What is here

| Folder | Contents |
|---|---|
| `docs/` | the built site |
| `diagrams/` | draw.io and SVG diagrams |
| `results/` | board logs and Vivado reports |
| `src/` | the KV260 kit: the script, the bitstream, the images and the software sources |

The RTL is private, because the source repository still holds coursework RTL and infrastructure I'm not allowed to publish. All rights reserved; the files may be used to build and run the kit (see `NOTICE.md`).
